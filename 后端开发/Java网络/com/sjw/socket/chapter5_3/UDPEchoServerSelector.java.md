---
title: "UDPEchoServerSelector.java"
source: "cf283c291cdf818e.txt"
author: ""
tags:
  - Java网络
  - NIO
  - UDP
  - Selector
  - DatagramChannel
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 3474
---

# UDPEchoServerSelector.java

> [!abstract] 主线
> 一个用 **NIO `Selector` + `DatagramChannel`** 实现的 **UDP 回显服务器**：单线程事件循环，`select(TIMEOUT)` 超时打印 `.`，可读时 `receive()` 收包并把 `interestOps` 切成 `OP_WRITE`，可写分支负责回发。文件顶部有一大段 **`DatagramChannel` API 速查注释**（创建/收发/连接/阻塞与选择器），注释的信息量比代码本身还大。复习要抓住两条线：**① `DatagramChannel` 的 4 组 API 语义；② Selector 事件循环 + `ClientRecord` 附件的写法**。

> [!tip] 定位
> 语料 3474 字符（约一半是 API 注释）。复习目标：① 能默出 `DatagramChannel` 的创建→非阻塞→bind→register 四步；② 能解释 `send()` 为何随机选本地端口、`receive()` 为何会丢数据；③ 能说出 `65507` 这个数字的来历；④ 能指出本文件**未完成的回显逻辑**缺了哪几步。

---

## 1. 这个类是干什么的

| 维度 | 内容 |
|---|---|
| 包 | `com.sjw.socket.chapter5_3` |
| 角色 | **UDP 回显服务端**（`Echo` = 收到什么发回什么） |
| 并发模型 | **单线程 + `Selector` I/O 多路复用**（对比 `chapter3_3` 的一连接一线程） |
| 端口 | `7111` |
| 常量 | `TIMEOUT = 3000`（select 超时 3 秒）、`ECHOMAX = 255`（缓冲区 255 字节） |
| 状态载体 | 内部类 `ClientRecord`（`clientAddr` + `ByteBuffer`），作为 `register` 的 **attachment** |

> [!note] 为什么 UDP 也能用 Selector
> UDP 无连接、单 socket 就能服务所有客户端，看似不需要多路复用；但把**就绪检测交给 `Selector`** 后，可以统一处理超时、多个 channel，并与 TCP 服务器共用同一套事件循环骨架。

---

## 2. DatagramChannel API 速查（原文注释整理）

### 2.1 创建、连接和关闭

| 方法 | 说明 |
|---|---|
| `static DatagramChannel open()` | 创建实例 |
| `boolean isOpen()` | 是否打开 |
| `DatagramChannel socket()` | **返回内部的 `DatagramSocket` 实例** |
| `void close()` | 关闭 |

> [!note] 关键机制
> 「`DatagramChannel` 只是对基本 `DatagramSocket` 的一个**包装**，使用 `socket()` 方法可以直接访问内部的 `DatagramSocket` 实例，这就允许通过调用基本的 `DatagramSocket` 方法进行**绑定、设置套接字选项**等操作。」
> → 这就是为什么代码里写 `channel.socket().bind(new InetSocketAddress(servPort))`：`DatagramChannel` 自身在旧 JDK 中没有直接的 `bind` 语义（JDK 7+ 才有 `channel.bind(...)`）。

### 2.2 发送和接收

| 方法 | 语义 |
|---|---|
| `int send(ByteBuffer buffer, SocketAddress dst)` | 把 buffer 中的数据打成**一个数据报**发往 `dst`，返回发送字节数 |
| `SocketAddress receive(ByteBuffer dst)` | 把收到的数据报存入 `dst`，**返回发送者地址** |

> [!warning] 两个重要限制
> 1. 「`send()` 方法由于**无法指定本地端口**，因此将**随机选择一个本地端口**」—— 所以服务端必须先 `bind()`；同理只发不收的客户端无需 bind。
> 2. 「如果缓冲区的**剩余空间小于数据报的大小，多余数据将被抛弃**」—— UDP 是**消息边界**协议，不像 TCP 会留下半包下次读；**超出部分直接丢弃且不报错**。本文件 `ECHOMAX = 255`，超过 255 字节的回显请求会被**静默截断**。

### 2.3 连接（`connect`）

| 方法 | 说明 |
|---|---|
| `DatagramChannel connect(SocketAddress remote)` | 连接到**固定远程地址** |
| `DatagramChannel disconnect()` | 断开 |
| `boolean isConnected()` | 是否已连接 |
| `int read(ByteBuffer dst)` / `long read(ByteBuffer[] dsts)` / `long read(ByteBuffer[] dsts, int offset, int length)` | 连接后可用 |
| `int write(ByteBuffer src)` / `int write(ByteBuffer[] srcs)` / `int write(ByteBuffer[] srcs, int offset, int length)` | 连接后可用 |

> [!note] 使用 `connect()` 的两个理由（原文）
> 1. 连接后可用 **`read()`/`write()` 替换 `send()`/`receive()`**，且**不需要处理远程地址**。
> 2. 已建立连接的数据报「**可能只接受从指定终端发送来的数据**，因此**不需要测试终端的有效性**」。

> [!warning] UDP 的 "connect" 不是握手
> 原文括号里明确说明：「（测试没有数据包在 `SocketChannel` 上交换，因此**不需要像 SocketChannel 一样等待或测试连接完成**）」。UDP 的 `connect()` 只是**在本地记录对端地址并做过滤**，**不产生任何网络报文**。

> [!warning] 单包上限 65507
> 「能够发送的**最大数据报可以包含 65507 个字节**，试图发送更多的数据将被**无提示地截断**。」
> 推导：IPv4 数据报总长字段 16 位 → 最大 65535 字节；减去 **IP 头 20 字节** 与 **UDP 头 8 字节** = **65535 − 20 − 8 = 65507**。

### 2.4 阻塞行为与选择器

| 方法 | 说明 |
|---|---|
| `SelectableChannel configureBlocking(boolean block)` | 设为非阻塞（**必须在 register 之前**） |
| `boolean isBlocking()` | 查询 |
| `SelectionKey register(Selector sel, int ops)` | 注册感兴趣的事件 |
| `SelectionKey register(Selector sel, int ops, Object attachement)` | 带**附件**注册 |
| `boolean isRegistered()` / `int validOps()` / `SelectionKey keyFor(Selector sel)` | 状态查询 |

> [!note] 与 SocketChannel 的唯一区别（原文）
> 「数据报信道和套接字信道基本一样，唯一区别：**`DatagramChannel` 不能注册连接 I/O 操作**（即 `OP_CONNECT`），不过也不需要这样，因为 **`DatagramChannel` 的 `connect()` 方法本身就是非阻塞的**。」

---

## 3. 主循环逐行解读

```java
public static void main(String[] args) throws Exception {
    int servPort = 7111;

    Selector selector = Selector.open();                          // ① 开选择器

    DatagramChannel channel = DatagramChannel.open();             // ② 开 UDP 信道
    channel.configureBlocking(false);                             // ③ 非阻塞（register 前必须）
    channel.socket().bind(new InetSocketAddress(servPort));       // ④ 借内部 DatagramSocket 绑定端口
    channel.register(selector, SelectionKey.OP_READ, new ClientRecord());  // ⑤ 注册读事件 + 附件

    while (true) {
        if (selector.select(TIMEOUT) == 0) {   // 阻塞最多 3000ms；0 表示超时无事件
            System.out.println(".");           // 打个点表示"我还活着"
            continue;
        }

        Iterator<SelectionKey> keyIter = selector.selectedKeys().iterator();
        while (keyIter.hasNext()) {
            SelectionKey key = keyIter.next();

            if (key.isReadable()) {
                handleRead(key);               // 收包
            }

            if (key.isValid() && key.isWritable()) {
                ;                              // ⚠ 空语句：回显发送逻辑未实现
            }
            keyIter.remove();                  // ★ 必须手动从 selectedKeys 移除
        }
    }
}
```

| 步骤 | 要点 |
|---|---|
| ①⑤ | `Selector.open()` 与 `channel.register()` 是 NIO 骨架 |
| ③ | `configureBlocking(false)` **必须早于** `register()`，否则抛 `IllegalBlockingModeException` |
| ④ | `channel.socket().bind(...)` —— 见 §2.1；JDK 7+ 可直接 `channel.bind(...)` |
| ⑤ | 附件 `new ClientRecord()` 保存**该 channel 的状态**（缓冲区 + 客户端地址），避免每轮重建 buffer |
| `select(TIMEOUT)` | 返回就绪 key 数；返回 `0` = 超时。注意 `select` 会**被中断/唤醒**，不能假设返回 >0 就一定有事件 |
| `keyIter.remove()` | **`selectedKeys()` 集合不会自动清空**，不 remove 会重复处理同一个 key |

> [!warning] 易错点：`selectedKeys` 必须手动移除
> 这是 NIO 最经典的错误：忘记 `keyIter.remove()` 会导致下一轮 `select` 又把同样的 key 处理一遍，表现为「同一请求被处理多次」。

---

## 4. `handleRead` 与 `ClientRecord`

```java
public static void handleRead(SelectionKey key) throws IOException {
    DatagramChannel channel = (DatagramChannel) key.channel();
    ClientRecord clntRec = (ClientRecord) key.attachment();   // 取出附件
    clntRec.buffer.clear();                                   // ① 切到"写模式"（position=0, limit=capacity）
    clntRec.clientAddr = channel.receive(clntRec.buffer);     // ② 收包，同时拿到发送方地址
    if (clntRec.clientAddr != null) {                         // ③ 非阻塞下可能收到 null
        key.interestOps(SelectionKey.OP_WRITE);               // ④ 改为关心"可写"，准备回发
    }
}

static class ClientRecord {
    public SocketAddress clientAddr;                          // 最近一次收到的对端地址
    public ByteBuffer buffer = ByteBuffer.allocate(ECHOMAX);  // 255 字节，随 channel 复用
}
```

> [!note] `clear()` 之后为什么能直接 `receive()`
> `receive()` 往 buffer 里**写入**数据，需要 buffer 处于写模式（position=0，limit=capacity）。`clear()` 正是把它复位到写模式 —— 注意 **`clear()` 并不擦除内容**，只是重置指针。

> [!warning] 非阻塞下 `receive()` 可能返回 `null`
> 即使 `OP_READ` 就绪，非阻塞 `receive()` 仍可能返回 `null`（无数据报）。所以必须判 `clientAddr != null` 再切换 `interestOps`。TCP 的 `read()` 在同类情况下返回 `0`。

---

## 5. 未完成的回显逻辑（如实标注）

> [!warning] 本节是**代码缺失**，不是推测
> `if (key.isValid() && key.isWritable()) { ; }` 分支里只有一条**空语句**，所以本程序**只收不发**，并不是一个真正工作的 Echo 服务器。

补全它需要四步：

```java
if (key.isValid() && key.isWritable()) {
    ClientRecord rec = (ClientRecord) key.attachment();
    rec.buffer.flip();                                    // ① 切换到"读模式"（limit=position）
    channel.send(rec.buffer, rec.clientAddr);             // ② 发回给该客户端（未 connect，须带地址）
    // ③ 若没发完（buffer.hasRemaining()），保持 OP_WRITE；否则切回 OP_READ
    key.interestOps(rec.buffer.hasRemaining()
            ? SelectionKey.OP_WRITE : SelectionKey.OP_READ);
}
```

| 缺失项 | 后果 |
|---|---|
| 缺 `flip()` | 直接 `send()` 会从 `position`（= 刚收到的字节数）开始发，**发出 0 字节** |
| 缺 `send()` | 根本没回发 |
| 缺 `interestOps` 切回 `OP_READ` | 一直停留在 `OP_WRITE`，UDP 几乎总是可写 → **CPU 空转（busy spin）** |

> [!warning] UDP 的 `OP_WRITE` 与 TCP 不同
> UDP 没有发送缓冲区拥塞概念，`OP_WRITE` **几乎永远就绪**。因此 UDP 服务器通常**不注册 `OP_WRITE`**，收完直接在 `handleRead` 里 `send()` 回去即可。本例用 `interestOps(OP_WRITE)` 更像是在演示「如何切换感兴趣的事件」。

---

## 6. 与同类实现对比

| 实现 | 模型 | 优点 | 缺点 |
|---|---|---|---|
| 本例（UDP + Selector） | 单线程事件循环 | 一个线程搞定所有客户端；统一超时处理 | 回显逻辑缺失；255 字节限制 |
| `chapter3_3` 的 `VoteServerUDP` | 单线程阻塞 `receive()` | 最简单 | 无法同时处理超时/多信道 |
| `chapter3_3` 的 `VoteServerTCP` | 一连接一线程 | 逻辑直观 | 连接数增长 → 线程爆炸 |
| TCP + Selector（`SocketChannel`） | 单线程事件循环 | 高并发 | 需处理半包/粘包 |
| Netty | 封装 NIO | 生产可用 | 引入依赖 |

> [!note] UDP vs TCP 在 NIO 层的差异
> | 维度 | `DatagramChannel` | `SocketChannel` |
> |---|---|---|
> | 是否保留消息边界 | ✅ 一包一次 `receive` | ❌ 字节流，需自己分帧 |
> | 可注册事件 | `OP_READ` / `OP_WRITE` | `OP_READ` / `OP_WRITE` / `OP_CONNECT` / `OP_ACCEPT`（ServerSocket） |
> | `connect()` | 非阻塞，仅本地记录对端 | 需三次握手（非阻塞下由 `OP_CONNECT` + `finishConnect()` 完成） |
> | 超长数据 | 静默截断（65507 / 缓冲区剩余） | 分多次 `read` |

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. `DatagramChannel` 与 `DatagramSocket` 是什么关系？为什么要 `channel.socket().bind(...)`？
> 2. 创建 → 非阻塞 → 绑定 → 注册，这四步的顺序能不能变？为什么？
> 3. `send()` 为什么不能指定本地端口？服务端怎么解决？
> 4. `receive()` 在缓冲区不够大时会怎样？和 TCP 的行为有何不同？
> 5. UDP 单包最大 65507 字节是怎么算出来的？超了会怎样？
> 6. UDP 的 `connect()` 到底做了什么？为什么不产生网络报文？
> 7. 为什么 `DatagramChannel` 不需要注册 `OP_CONNECT`？
> 8. `selector.select(TIMEOUT)` 返回 0 代表什么？返回值的含义是什么？
> 9. 为什么必须调用 `keyIter.remove()`？忘了会怎样？
> 10. `ClientRecord` 作为 attachment 的作用是什么？
> 11. `handleRead` 里为什么先 `clear()`？`clear()` 会不会清空数据？
> 12. 非阻塞 `receive()` 返回 `null` 意味着什么？
> 13. 本文件的 `OP_WRITE` 分支缺了哪几步？缺少 `flip()` 会导致什么？
> 14. UDP 下长期保持 `OP_WRITE` 会有什么问题？

## 相关笔记

- **DatagramChannel**
- **Selector**
- **SelectionKey**
- **ByteBuffer**
- [[NIO]]
- **UDP**
- [[TCP]]
- **Java网络**
- [[chapter3_3]]
- [[chapter4_3]]
- **InetSocketAddress**
