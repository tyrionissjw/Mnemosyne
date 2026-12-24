---
title: "chapter5_1：NIO Selector 回显服务器（4 个源文件合集）"
source: "45b1e068804af26c.txt; 3f6e5a7fdc3e079b.txt; 44c6ddbac7764631.txt; 104648eb6cee5c49.txt"
author: ""
tags:
  - 后端开发
  - Java
  - NIO
  - Selector
  - Socket
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 15948
---

# chapter5_1：NIO Selector 回显服务器（4 个源文件合集）

> [!abstract] 全文主线
> 包 `com.sjw.socket.chapter5_1` 下的 **4 个源文件**，构成一个**完整可运行的 NIO 单线程回显（Echo）服务器 + 非阻塞客户端**。核心目标写在该目录注释里：
> **「使用信道和选择器实现一个回显服务器，并且不使用多线程和忙等。」**
>
> 主线三步：**① 为什么必须 NIO（5.1）→ ② 用 `Selector` 避免忙等（`TCPServerSelector`，含 5.6.1 注册 / 5.6.2 选取识别 / 5.6.3 信道附件）→ ③ 把协议细节从通用服务器里剥离（`TCPProtocol` 接口 + `EchoSelectorProtocol` 实现）**。

**成员概览（4 个，全部覆盖）**

| # | 源文件 | 字符数 | 角色 | 本笔记中的位置 |
|---|---|---|---|---|
| 1 | `EchoSelectorProtocol.java` | 2338 | **协议细节实现**：`handleAccept` / `handleRead` / `handleWrite` | 篇一 |
| 2 | `TCPEchoClientNonblocking.java` | 5687 | **非阻塞客户端** + 5.1 为什么需要 NIO 的长篇讲义 + `SocketChannel` API 清单 | 篇二 |
| 3 | `TCPProtocol.java` | 560 | **协议接口**（3 个方法），解耦通用服务器与具体协议 | 篇三 |
| 4 | `TCPServerSelector.java` | 7363 | **通用服务器主循环** + `Selector` 全 API 讲义（5.6.1 / 5.6.2 / 5.6.3） | 篇四 |

> [!note] NIO 包结构（篇二开篇）
> NIO 主要包括两方面：
> - **`java.nio.channels`** 包 → 介绍 **`Selector` 和 `Channel`** 抽象；
> - **`java.nio`** 包 → 介绍 **`Buffer`** 抽象。

> [!warning] 原文笔误一览（照实标注，勿照抄）
> - `isConnectabale()` → 应为 **`isConnectable()`**
> - `key.readOps()` → 应为 **`key.readyOps()`**
> - `conenct` → 应为 **`connect`**；`Selecor` → 应为 **`Selector`**；`改建` → 应为 **该键**；`准本好` → 应为 **准备好**
> - 注释表格中 `boolean isWritable` 漏了参数括号，应为 **`boolean isWritable()`**
> - 「将其注册到想要监控的信道上(**通过 channel 方法注册**)」—— 实际是调用**信道的 `register()`** 方法，`channel()` 是 `SelectionKey` 上取信道的方法，原文表述有误
> - `EchoSelectorProtocol` 中注释写「阻塞读」「阻塞写」，但该信道已 `configureBlocking(false)`，**实际不会阻塞**，见篇一 warning

---

## 篇一 EchoSelectorProtocol.java —— 协议细节实现

> [!tip] 本篇定位
> `TCPProtocol` 的实现类，把「接到连接怎么办、读到数据怎么办、可写时怎么办」三个回调写全。是理解**附件（attachment）驱动状态机**的关键。

**类结构**

```java
// 协议细节的实现
public class EchoSelectorProtocol implements TCPProtocol {
    // 每个实例都包含了将要为每个客户端信道创建的缓冲区大小
    private int bufSize;

    public EchoSelectorProtocol(int bufSize) {
        this.bufSize = bufSize;
    }
    // handleAccept / handleRead / handleWrite
}
```

- `bufSize`：**为每个客户端信道创建的缓冲区大小**，由构造器传入（服务端用 `BUFSIZE = 36`）。

### 1.1 handleAccept(SelectionKey key)

```java
public void handleAccept(SelectionKey key) throws IOException {
    SocketChannel clntChan = ((ServerSocketChannel) key.channel()).accept();
    clntChan.configureBlocking(false);
    clntChan.register(key.selector(), SelectionKey.OP_READ, ByteBuffer.allocate(bufSize));
}
```

| 步骤 | API | 说明 |
|---|---|---|
| 1 | `key.channel()` | 返回**注册时用来创建的 Channel**；此处已知是 `ServerSocketChannel`，故**向下转型** |
| 2 | `accept()` | 为**传入的连接**返回一个 **`SocketChannel`** |
| 3 | `clntChan.configureBlocking(false)` | 新接收的客户端信道设为**非阻塞**（只有非阻塞信道才能注册选择器） |
| 4 | `key.selector()` | 通过 `SelectionKey` 的 `selector()` 方法**返回其对应的 Selector** —— 这样就不必把 selector 传来传去 |
| 5 | `register(sel, OP_READ, ByteBuffer.allocate(bufSize))` | 注册 **OP_READ** 兴趣集，并把 **新建的 `ByteBuffer` 作为附件**与返回的 `SelectionKey` 关联 |

> [!note] 核心考点：为什么这里只注册 OP_READ，不注册 OP_WRITE？
> 原文明确给出原因（**这是 NIO 编程最重要的经验之一**）：
> **「通常不注册写事件，在发送缓冲区未满时，一直是可写的。因此，如注册了写事件，而又不写数据，容易造成 CPU 消耗 100% 的情况。」**
> ⇒ 正确做法是：**默认只关心 READ，等真的有数据要回写时，才临时把 `OP_WRITE` 加进兴趣集**（见 1.2），写完再摘掉（见 1.3）。

### 1.2 handleRead(SelectionKey key)

```java
public void handleRead(SelectionKey key) throws IOException {
    // 根据支持数据读操作，知道这是一个 SocketChannel
    SocketChannel clntChan = (SocketChannel) key.channel();
    // 获取键关联的缓冲区
    ByteBuffer buf = (ByteBuffer) key.attachment();
    // 从信道中读取数据
    long bytesRead = clntChan.read(buf);
    if (bytesRead == -1) {
        clntChan.close();
    } else if (bytesRead > 0) {
        System.out.println("handleRead " + bytesRead);
        key.interestOps(SelectionKey.OP_READ | SelectionKey.OP_WRITE);
    }
}
```

| 分支 | 条件 | 动作 | 原理 |
|---|---|---|---|
| 连接关闭 | `bytesRead == -1` | **`clntChan.close()`** | **read 返回 -1 表示底层连接已经关闭**；关闭信道时，将**从选择器的各种集合中移除与该信道关联的键** |
| 读到数据 | `bytesRead > 0` | `key.interestOps(OP_READ \| OP_WRITE)` | **接收完数据后把键标志为可写**；虽然**仍保持可读操作**，但缓冲区中可能已没有剩余空间 |
| 读到 0 字节 | `bytesRead == 0` | **不动** | 非阻塞 read 无数据时返回 0 |

> [!note] 关键结论
> **「缓冲区中可能已经没有剩余空间」**是必须同时保留 `OP_READ` 的理由：回显协议的写依赖读，读满时先写出去才能继续读。兴趣集是**位图**，`OP_READ | OP_WRITE` 表示同时监听读和写。

### 1.3 handleWrite(SelectionKey key)

```java
public void handleWrite(SelectionKey key) throws IOException {
    ByteBuffer buf = (ByteBuffer) key.attachment();
    // 该方法的作用是使写数据的操作开始消耗由读操作产生的数据
    buf.flip();
    SocketChannel clntChan = (SocketChannel) key.channel();
    clntChan.write(buf);
    System.out.println("handleWrite 1");
    // 如果缓冲区之前接收的数据已经没有剩余，则修改该键关联的操作集，指示只能进行读操作
    if (!buf.hasRemaining()) {
        key.interestOps(SelectionKey.OP_READ);
        System.out.println("handleWrite 2");
    }
    buf.compact();
}
```

**执行顺序（必须按这个顺序理解）**

1. **`buf.flip()`** —— 把附件缓冲区从「写模式（累积读入的数据）」切到「读模式」，**使写操作开始消耗由读操作产生的数据**。
2. **`clntChan.write(buf)`** —— 把数据写出（非阻塞，**不一定一次写完**）。
3. **若 `!buf.hasRemaining()`**（全部写完）⇒ **`key.interestOps(OP_READ)`**，**摘掉写兴趣**，避免 CPU 100%。
4. **`buf.compact()`** —— **压缩缓冲区**：若还有剩余数据，把它**移动到缓冲区前端**，使下次迭代能读入更多数据；**在任何情况下该操作都会重置缓冲区状态，因此缓冲区又变为"可写（接收）"状态。**

> [!note] 核心考点：`compact()` 在这里的双重作用
> - **部分写**（`write` 没发完）时：保留未发完的数据在缓冲区头部，等待下一次 `OP_WRITE`。
> - **写完**时：把缓冲区重置为「position = 0（剩余 0）、limit = capacity」的**接收状态**，供下一次 `read()` 使用。
> ⇒ 这正是「不 `flip()` 回写会出错、不 `compact()` 会丢数据/耗尽空间」的由来。

> [!warning] 原文表述与代码不符（显式标注）
> 代码注释写的是「// 从信道中读取数据，**阻塞读**」和「// **阻塞写**」。但该 `SocketChannel` 在 `handleAccept` 里已 `configureBlocking(false)`，**非阻塞信道上 `read`/`write` 总是立即返回**，不会阻塞。原文这两处注释的用词与代码行为不一致，理解时以**非阻塞语义**为准。

> [!warning] 易错点：`bytesRead == -1` 必须关信道
> 若漏掉这一分支，对端已关闭的连接会持续可读（每次 read 返回 -1），`Selector` 会**不断把它选出来**，造成 **CPU 100% 空转**。

---

## 篇二 TCPEchoClientNonblocking.java —— 5.1 为什么需要 NIO + 非阻塞客户端

> [!tip] 本篇定位
> 类注释是一整篇 **5.1 为什么需要 NIO** 的讲义（a/b/c 三点 + Buffer 优点 + NIO 与老 IO 的效率对比）；`main()` 是**非阻塞客户端**的完整实现，并顺带列出 `SocketChannel` 的创建/连接性测试/读写三组 API。

### 2.1 5.1 为什么需要 NIO

**a. 普通套接字 + 线程的开销问题**

- 普通套接字适合**小系统**，**处理多个客户端不行**，因为需要**大量系统开销**维护**线程创建、切换**。
- 使用**线程池**可以减少部分开销，但对于**生存期较长的多个客户端的协议，线程池限制了同时处理客户端的数量**。
- 例：**即时消息服务器** —— 客户端必须**不停连接服务器接收消息**，因此线程池**限定了同时服务客户端的数量**；若**增大线程池，开销也增大，而不能提升性能**，因为**大部分时间客户端处于闲置状态**。

**b. 无法控制服务优先级/顺序**

- 使用普通套接字**无法对"什么时候哪个线程获得优先服务"进行控制**；
- **不能通过设置线程优先级来处理，因为优先级只是建议**；
- 程序**无法保证某些连接先获得服务，或指定一定的服务顺序**。

**c. 共享状态与锁的困境**

- 必须用**锁机制**做到多个客户端共享信息；由于需要对**状态进行同步访问**，**同时考虑多线程服务器的正确性和高效性就很困难**。
- 这导致一些程序员宁愿继续用**单线程** —— 一个线程处理所有客户端：
  - **不是顺序处理，而是一次全部处理**；
  - 这种服务器**不能为任何客户端提供 I/O 操作的阻塞等待**，必须**排他地使用非阻塞 I/O**（通过**指定调用 socket 方法的最长阻塞时间**）；
  - 但**为 accept 指定超时时间**后，由于只有一个线程处理多个连接 ⇒ **要求不断轮询所有 I/O 源**，这种**"忙等"引入很多开销**：程序员反复循环检查 I/O，却发现**什么都不用做**。

**解法：一次轮询一组客户端**

> 这是 **Channel 和 Selector 抽象的关键**：
> - 一个 **`Channel`** 代表一个**"可轮询的" I/O 目标**（如套接字、文件、设备）；
> - **Channel 能注册一个 `Selector` 实例**，其 **`select()` 方法**允许你询问「**在一组信道中，哪个当前需要服务**」。

**Stream 抽象 vs Buffer 抽象**

| | Stream 抽象 | Buffer 抽象 |
|---|---|---|
| 优点 | **隐藏底层缓冲区的有限性**，提供**能够容纳任意长度数据的容器的假象** | 见下方两条 |
| 缺点 | 要实现这个假象，**要么产生大量内存开销，要么引入大量上下文切换，甚至两者都有**；使用线程时这些开销**隐藏在具体实现中** ⇒ **失去可控性和可预测性，无法调整性能** | 需要程序员自己管理空间 |
| 历史约束 | **Java 使用 socket 时，流是唯一选择** | NIO 引入 |

**Buffer 的两条优点（核心考点）**

1. **与读写缓冲区数据相关联的系统开销暴露给了程序员**。如：想存入数据但空间不足时，**必须采取措施获得空间**（移除一些数据或创建新实例）。这虽然意味着额外工作，但**程序员可以控制它什么时候发生、如何发生，从而权衡选择来降低开销**。
2. **一些 Java 对象的特殊 Buffer 映射操作能够直接操作底层平台的资源**（如操作系统的缓冲区）。这些操作**节省了在不同地址空间中复制数据的开销** —— 这在现代计算机体系结构中是**开销很大**的操作。

> [!note] 这就是为什么把 Channel 设计为使用 Buffer 传递数据
> Buffer 抽象代表一个**有限量的容器** —— 本质是一个**数组**，由**指针**指示在哪存放数据和在哪读取数据。

### 2.2 NIO 比老 IO 效率高的原因（服务器端）

| | NIO | 老 IO（阻塞式） |
|---|---|---|
| 有数据 | 处理 | 处理 |
| **没有数据** | **不处理** —— 见 `TCPServerSelector` 中 `while(keyIter.hasNext())` 之后的代码，对于"没有"的情况 **`if` 直接跳过**（**非阻塞配置**的优势显现；**如果是阻塞配置，则会在一个 if 中阻塞检查**） | **也处理** —— 每个线程有 `while ((recvMsgSize = in.read(receiveBuf)) != -1)`，它会**从流中忙等（不断循环检查输入流中是否有数据）** |
| 获取连接 | `select(timeout)` | `accept` + 循环 |
| 超时 | **`select` 更好地定义超时（不产生异常）** | **老 IO 定义超时会产生异常** |

- 获取连接时（`select(timeout)`）两者效率**几乎一样**，差别在**超时不产生异常**。
- **忙等的方式效率极低、占用 CPU 资源。当每个单线程 CPU 占用 100% 时，它们组成多线程反而使服务器效率更低。**

### 2.3 SocketChannel：创建、连接和关闭

```java
static SocketChannel open(SocketAddress remote)
static SocketChannel open()
boolean isOpen()
boolean connect(SocketAddress remote)
boolean isConnected()
void close()
Socket socket()
```

- **第一个方法**（`open(SocketAddress)`）连接到指定地址，**该方法可能无限阻塞下去**（如地址连不通），和 `Socket` 建立时一样。

**解决的三个步骤（针对无限阻塞）**

1. 使用 **`open()` 无参方法**；
2. 配置为**非阻塞信道**；
3. **再调用 `connect` 指定远程地址** —— 在非阻塞情况下**如果连接已经建立则返回 true**，否则需要**检查套接字是否连接成功的方法**（见 2.4）。

- **`socket()` 方法返回包装的一个 java `Socket` 实例。**

### 2.4 SocketChannel：连接性测试

```java
boolean finishConnect()
boolean isConnected()
boolean isConnectionPending()
```

**非阻塞 SocketChannel 的第三态（核心考点）**

> 对于非阻塞 `SocketChannel`，一旦发起连接，底层套接字**可能既不是已经连接，也不是没有连接，而是"正在连接"**，**并且这种状态可能由于底层工作机制一直保持下去**。

| 方法 | 作用 |
|---|---|
| `finishConnect()` | 检测非阻塞套接字上试图进行的连接的状态；**还可以在阻塞套接字建立连接的过程中阻塞等待，直到连接成功** |
| `isConnectionPending()` | 检测**是否有连接在该信道上发起**；**如果没有，`finishConnect()` 将抛出异常** |

**两种典型用法**

| 用法 | 步骤 |
|---|---|
| 用法一（**先异步、后同步等待**） | 先配**非阻塞** → `connect` 发起连接 → 做完其它工作 → **再配回阻塞** → 调 `finishConnect()` **等待连接建立**（原文注明：**此时 finishConnect 没有返回值**，因为它是检测阻塞的连接状态） |
| 用法二（**保持非阻塞 + 轮询**） | 让信道**保持非阻塞**，**反复调用 `finishConnect()`** 检测连接是否建立（本例客户端采用） |

**示例（本例客户端的实际写法）**

```java
SocketChannel clntChan = SocketChannel.open();
clntChan.configureBlocking(false);

if (!clntChan.connect(new InetSocketAddress(server, servPort))) {
    while (!clntChan.finishConnect()) {
        System.out.println(".");   // 等待连接建立的过程中还可以执行其他任务（忙等，原文承认"非常浪费资源，这里只是为了演示"）
    }
}
```

> [!warning] 易错点
> 原文明确：**「由于该套接字是非阻塞式的，因此对 `connect()` 方法的调用可能会在建立之前返回。对于建立前返回，任何试图收发数据的操作都将抛出 `NotYetConnectedException` 异常」**。
> ⇒ **非阻塞 connect 之后、未完成前，绝不能 read/write**，否则 `NotYetConnectedException`。

> [!warning] 非阻塞信道的通用语义（原文定义）
> **「非阻塞信道中调用一个方法总是立即返回，返回值指示所请求操作完成的程度。」**
> 例：在 `ServerSocketChannel` 调用 `accept()`，**如果有连接请求则返回客户端 `SocketChannel`，否则返回 `null`**。
> 若不配非阻塞，**创建/接收连接或读写数据的 I/O 调用都可能因底层网络慢速、有耗损、网络故障而无限期阻塞**。

### 2.5 SocketChannel：读和写

```java
int  read(ByteBuffer dst)
long read(ByteBuffer[] dsts)
long read(ByteBuffer[] dsts, int offset, int length)
int  write(ByteBuffer dst)
long write(ByteBuffer[] dsts)
long write(ByteBuffer[] dsts, int offset, int length)
```

- 读操作将读取的数据**填入缓冲区所有剩余字节空间中**。
- 另一种形式以 **`ByteBuffer[]`** 为参数，**根据其在数组中的顺序依次填入每个缓冲区的剩余字节** —— 称为**散射式读（Scattering Read）**；原文强调：**散射式读不一定会填满所有缓冲区，这些缓冲区的总空间大小只是一个上限**。写操作同理（**聚集写**）。

### 2.6 客户端主循环

```java
public static void main(String[] args) throws Exception {
    String server = "127.0.0.1";
    byte[] content = "Channel实例代表一个与设备的连接，通过它可进行输入输出操作".getBytes();
    int servPort = 7111;

    SocketChannel clntChan = SocketChannel.open();
    clntChan.configureBlocking(false);

    if (!clntChan.connect(new InetSocketAddress(server, servPort))) {
        while (!clntChan.finishConnect()) {
            System.out.println(".");
        }
    }

    ByteBuffer writeBuff = ByteBuffer.wrap(content);
    ByteBuffer readBuff = ByteBuffer.allocate(content.length);
    int totalBytesRcvd = 0;
    int bytesRcvd;

    // 反复循环直到发送和接收完所有数据
    while (totalBytesRcvd < content.length) {
        if (writeBuff.hasRemaining()) {
            clntChan.write(writeBuff);
        }
        // 对 read() 方法的调用不会阻塞等待，但是当没有数据可读时该方法返回 0
        if ((bytesRcvd = clntChan.read(readBuff)) == -1)
            throw new SocketException("Connect closed prematurely");
        totalBytesRcvd += bytesRcvd;
        System.out.println("!");   // 等待通信完成时程序可以执行其他任务
    }
    System.out.println("Client Received: " + new String(readBuff.array(), 0, totalBytesRcvd));
    clntChan.close();
}
```

| 参数/变量 | 值 | 说明 |
|---|---|---|
| `server` | `127.0.0.1` | 服务端地址 |
| `servPort` | **7111** | 与 `TCPServerSelector` 的 `portArgs` 第一个端口一致 |
| `content` | 中文字符串 `.getBytes()` | 待发送字节 |
| `writeBuff` | `ByteBuffer.wrap(content)` | **包装已有数组** |
| `readBuff` | `ByteBuffer.allocate(content.length)` | 大小 = 待发字节数 |
| 循环条件 | `totalBytesRcvd < content.length` | **直到收满与发送等长的字节** |

> [!note] Buffer 创建方式（原文补充）
> Buffer 是**抽象类**，通过创建子类实现，**每个子类都设计为容纳一种 Java 基本数据类型（`boolean` 除外）**。
> **Buffer 通常不使用构造函数创建，而是通过 `allocate()` 或者 `wrap()` 包装已有数组。**

> [!warning] 易错点
> - **非阻塞 `read()` 无数据时返回 0，不阻塞** ⇒ 本例的 `while` 循环在连接已建立但回显数据未到达时会**疯狂空转**（打印 `!`），是**客户端侧的"忙等"**。原文自己承认这种忙等"非常浪费资源，只是为了演示"。生产客户端应同样用 `Selector`。
> - `read()` 返回 **`-1`** 表示连接被对端关闭 ⇒ 本例抛出 **`SocketException("Connect closed prematurely")`**。
> - 输出用 `new String(readBuff.array(), 0, totalBytesRcvd)` —— **必须用实际收到的字节数 `totalBytesRcvd` 作为长度**，直接用 `array().length` 会带上未填充的 0 字节。

---

## 篇三 TCPProtocol.java —— 协议接口

```java
public interface TCPProtocol {
    void handleAccept(SelectionKey key) throws IOException;
    void handleRead(SelectionKey key) throws IOException;
    void handleWrite(SelectionKey key) throws IOException;
}
```

> [!note] 设计意图（原文）
> - 目标：**使用信道和选择器实现一个回显服务器，并且不使用多线程和忙等**。
> - 为了让**不同协议**能方便地复用这个基本服务模式，**把信道中与具体协议相关的处理各种 I/O 的操作（接收、读、写）分离了出来** —— 即**「使用协议的一般设计模式」**。
> - `TCPProtocol` 定义了**通用 `TCPSelectorServer` 类与特定协议之间的接口**，包含 **3 个方法**，**每个方法代表一种 I/O 形式**。
> - **当有信道准备好 I/O 操作时，服务器只需调用相应方法。**

| 方法 | 触发条件（服务端） |
|---|---|
| `handleAccept` | `key.isAcceptable()` |
| `handleRead` | `key.isReadable()` |
| `handleWrite` | `key.isValid() && key.isWritable()` |

> [!warning] 命名不一致（照实标注）
> 注释里说的是「通用 **`TCPSelectorServer`** 类」，而实际源文件名是 **`TCPServerSelector.java`**（类名 `TCPServerSelector`）。**原文两处名字顺序相反**，指的都是同一个通用服务器类，此处不做统一改写。

---

## 篇四 TCPServerSelector.java —— 通用服务器主循环

> [!tip] 本篇定位
> **全文最核心的一篇**：`Selector` 的完整 API 讲义 + 主循环。包含 **5.6.1 在信道中注册**、**5.6.2 选取和识别准备就绪的信道**、**5.6.3 信道附件**，以及最后的 **Selector 使用步骤 I/II/III**。

### 4.0 为什么需要 Selector

- **`Selector` 类可用于避免非阻塞式客户端中很浪费资源的"忙等"方法。**
- 场景：一个**即时消息服务器**，可能有**上万个客户端**连接，**但任何时刻只有少量（甚至没有）消息需要读写** ⇒ 需要一种方法**阻塞等待，直到至少有一个信道可以进行 I/O 操作，并指出是哪个信道**。
- **一个 `Selector` 实例可以同时检查（如果需要，也可以等待）一组信道的 I/O 状态。选择器是一个多路开关选择器，因为一个选择器能够管理多个信道上的 I/O 操作。**

**整体三步**

1. 创建 `Selector` 实例（静态方法 `open`）；
2. 将其**注册到想要监控的信道上**；
3. 调用 **`select()`** —— **阻塞等待，直到有一个或多个信道准备好了 I/O 操作或等待超时**，**返回可进行 I/O 操作的信道数量**。
   - **在一个单线程中就可以检查多个信道是否准备好 I/O**；
   - **如果经过一段时间后仍没准备好，`select` 返回 0，允许程序继续执行其他任务**。

**常量与监听端口**

```java
private static final int BUFSIZE = 36;    // 传给 EchoSelectorProtocol 的缓冲区大小
private static final int TIMEOUT = 3000;  // select 超时，毫秒

public static void main(String[] args) throws Exception {
    int[] portArgs = new int[]{7111, 8111, 8115};
    ...
}
```

> [!note] 关键结论
> 一个 `Selector` 同时监听 **3 个端口**（7111 / 8111 / 8115）—— 这就是「**单线程管理多个信道**」的直观体现。

### 4.1 Selector：创建和关闭

```java
static Selector open()
boolean isOpen()
void close()
```

- 调用 `Selector` 的 **`open()` 工厂方法**创建选择器实例。
- 选择器状态有**"打开"、"关闭"**；**创建时是"打开的"，并保持该状态直到 `close()` 被调用**。

### 4.2 ServerSocketChannel：创建、连接和关闭

```java
static ServerSocketChannel open()
boolean isOpen()
ServerSocket socket()
SocketChannel accept()
void close()
```

> [!note] 核心考点：怎么绑定端口
> **必须通过调用 `socket()` 方法访问底层的 `ServerSocket` 实例来实现绑定指定的端口、设置套接字选项。**

```java
ServerSocketChannel listnChannel = ServerSocketChannel.open();
listnChannel.socket().bind(new InetSocketAddress(port));   // 通过 socket 获得底层 ServerSocket 并 bind
listnChannel.configureBlocking(false);                      // 只有非阻塞信道才能注册选择器
```

**设置阻塞行为**

```java
SelectableChannel configureBlocking(boolean block);
boolean isBlocking()
```

> **「阻塞式信道除了能和 Buffer 一起使用外，与普通套接字没什么不同。因此总是将信道设置为非阻塞的。」**

### 4.3 5.6.1 在信道中注册

**SelectionKey 与兴趣操作集**

- 每个选择器都有**一组与之关联的信道**，选择器对信道上**"感兴趣的" I/O 操作**进行监听。
- `Selector` 和 `Channel` 之间的关联由**一个 `SelectionKey` 实例**表示。
- **`SelectionKey` 维护了感兴趣的操作类型信息，放在一个 `int` 位图中，它是只有一位设置为 1 的位掩码。**

```java
// SelectionKey：兴趣操作集
static int OP_ACCEPT
static int OP_CONNECT
static int OP_READ
static int OP_WRITE
int interestOps()
SelectionKey interestOps(int ops)
```

| 要点 | 说明 |
|---|---|
| 位图组合 | 通过**按位 OR** 指定一组操作，如读和写 = **`OP_READ \| OP_WRITE`** |
| `interestOps()` | 返回 int 位图，**每一位为 1 指示一个需要监听的操作** |
| `interestOps(int ops)` | 以位图为参数，**指示应该监听信道上的哪些操作** |
| **生效时机** | **任何对 key（信道）所关联的兴趣操作集的改变，都只在下次调用 `select()` 方法后才会生效** |

**注册（SocketChannel / ServerSocketChannel）**

```java
SelectionKey register(Selector sel, int ops)
SelectionKey register(Selector sel, int ops, Object attachment)
int validOps()
boolean isRegistered()
SelectionKey keyFor(Selector sel)
```

| 方法/规则 | 说明 |
|---|---|
| `register(sel, ops)` | 把选择器注册到信道上，`ops` 指示**初始感兴趣操作集**；返回代表该关联的 `SelectionKey` |
| **`validOps()`** | 返回该信道上**有效的 I/O 操作集位图**：`ServerSocketChannel` **只有 accept 是唯一有效操作**；`SocketChannel` 有**读、写、连接**；`DatagramChannel` 有**读、写** |
| **注册次数** | **一个信道可能只与一个选择器注册一次**；后续对 `register()` 的调用只是**简单更新该 key 所关联的兴趣操作集** |
| `isRegistered()` | 检查信道**是否已经注册了任意一个选择器** |
| `keyFor(sel)` | 与**第一次调用 `register()` 返回的是同一个 `SelectionKey` 实例**；若该信道**没有注册给定选择器则返回 `null`** |

**本例注册监听 accept**

```java
listnChannel.register(selector, SelectionKey.OP_ACCEPT);
```

**SelectionKey：获取和取消**

```java
Selector selector()
SelectableChannel channel()
void cancel()
```

- 键关联的 `Selector` 和 `Channel` 分别用 **`selector()`** 和 **`channel()`** 获得。
- **`cancel()` 用于注销该键，并将其放入选择器的注销集中**；**下一次调用 `select()` 时**，这些键将**从该选择器的所有键集中移除**，其关联信道**也将不被监听**（除非重新注册）。

> [!warning] 易错点
> `validOps()` 决定了「能注册什么」：对 `ServerSocketChannel` 注册 `OP_READ` 会抛 `IllegalArgumentException`。**只有 `OP_ACCEPT` 有效。**

### 4.4 5.6.2 选取和识别准备就绪的信道

**Selector：等待信道准备就绪**

```java
int select()
int select(long timeout)
int selectNow()
Selector wakeup()
```

| 方法 | 行为 |
|---|---|
| **`select()`** | **阻塞**，直到**至少一个**注册信道中有感兴趣的操作准备就绪 |
| **`select(long timeout)`** | 带**超时时间**的有参版本；**返回 0 表示超时后仍没有准备好的 I/O 操作** |
| **`selectNow()`** | **非阻塞版本**，**总是立即返回**，没有就绪信道则返回 **0** |
| **`wakeup()`** | 由**另一个线程**调用，使**当前阻塞的 select 方法立即返回（返回值 0）**；**若当前没有阻塞的 select，下一次调用这三种方法中的任何一个都将立即返回** |

**本例主循环开头**

```java
if (selector.select(TIMEOUT) == 0) {
    System.out.println("here");
    continue;
}
```

**Selector：获取键集**

```java
Set<SelectionKey> keys()
Set<SelectionKey> selectedKeys()
```

| 方法 | 说明 | 可修改性 |
|---|---|---|
| **`keys()`** | 返回**当前注册的所有键** | **不可修改**，任何修改行为都会抛异常 |
| **`selectedKeys()`** | 返回**上次调用 `select()` 时被"选中"的、已准备好 I/O 操作的键** | **可修改** |

> [!warning] 最高频易错点：`selectedKeys()` 必须手工清空
> **`select` 方法只会在已有的所选集上添加键，它们不会创建新的键集。**
> ⇒ 因此，**两次调用 `select()` 之间，必须"手工"将其清空**（本例用 `keyIter.remove()`）。
> 否则：**如果不移除每个处理过的键，它就会在下次调用 select 方法时仍然保留在集合中**，导致**对已处理过的键重复处理**。

**就绪操作集（ready set）**

```java
int readyOps()
boolean isAcceptable()
boolean isConnectable()      // 原文写作 isConnectabale()，为笔误
boolean isReadable()
boolean isValid()
boolean isWritable()         // 原文漏了括号
```

**两种等价的检查写法**

```java
(key.readyOps() & SelectionKey.OP_READ) != 0   // 原文写作 key.readOps()，为笔误
// 或者
key.isReadable()
```

**键的失效（核心考点）**

- 选择器的**已选键集中的键**，以及每个键中**准备就绪的操作**，**都是由 `select` 方法决定的**；**随着时间推移，这些信息会过时**（其他线程可能已处理了该 I/O）。
- **键不可能永远存在**：
  - 当**关联的信道或选择器关闭**时，键**失效**；
  - **显式调用 `cancel()`** 也可使键失效；
  - 通过 **`isValid()`** 检查键的有效性；
  - **无效的键将被添加到选择器的注销键集中**，并在**下一次调用任何形式的 `select()` 或 `close()`** 时**从键集中移除**。

### 4.5 5.6.3 信道附件

> [!note] 为什么需要附件
> 当一个信道准备好 I/O 时，**通常还需要额外的信息来处理请求**。原文举了两个例子：
> 1. **回显协议**中，**写数据是由同一信道上的读数据收集来的** —— 在可写之前，**这些数据存放在哪**？
> 2. 若**一个消息一次传来多个字节**，客户端需要**保存已接收的部分消息，直到整个消息接收完成**。
>
> **这两个例子都需要维护「每个信道的状态信息」。**

```java
// SelectionKey：附件
Object attach(Object obj)
Object attachment()
```

| 要点 | 说明 |
|---|---|
| 附件类型 | **数据类型只能是 `Object` 类** |
| 关联时机 | **信道第一次调用 `register()` 时**与之关联（第 3 个参数），**或后来用 `attach()` 直接添加到键上** |
| 读取 | **`SelectionKey.attachment()`** |
| 用途 | **通过附件的形式添加每个信道的状态信息** |

> [!info] 本例中附件的实际用法
> `EchoSelectorProtocol.handleAccept` 里 `clntChan.register(key.selector(), OP_READ, ByteBuffer.allocate(bufSize))` —— **每个客户端信道的 `ByteBuffer` 就是它的附件**，实现「**每连接一个缓冲区**」的 per-channel 状态。
> `handleRead` / `handleWrite` 里都用 `(ByteBuffer) key.attachment()` 取回，配合 `flip()` / `compact()` 维护读写状态机。

### 4.6 主循环完整代码

```java
TCPProtocol protocol = new EchoSelectorProtocol(BUFSIZE);   // 除该行外，其余代码都是与协议无关的通用代码

while (true) {
    if (selector.select(TIMEOUT) == 0) {
        System.out.println("here");
        continue;
    }
    // 包含了每个准备好某一 I/O 操作的信道的 SelectionKey
    Iterator<SelectionKey> keyIter = selector.selectedKeys().iterator();

    while (keyIter.hasNext()) {
        SelectionKey key = keyIter.next();
        // 对于每个键检查其是否准备好 accept 操作
        if (key.isAcceptable()) {
            protocol.handleAccept(key);
        }
        // 对于每个键检查其是否准备好 read 操作
        if (key.isReadable()) {
            protocol.handleRead(key);
        }
        // 对于每个键检查其是否准备好 write 操作
        if (key.isValid() && key.isWritable()) {
            protocol.handleWrite(key);
        }
        keyIter.remove();   // 必须手工从已选键集中移除
    }
}
```

> [!note] 关键结论
> 原文自评：**「除该行（`new EchoSelectorProtocol(BUFSIZE)`）外，其余代码都是与协议无关的通用代码」** —— 这正是 `TCPProtocol` 接口存在的价值：**换协议只需换这一行**。

> [!warning] 易错点：`key.isValid() && key.isWritable()` 的顺序不能反
> `handleAccept`/`handleRead` 里可能 **关闭信道**（`bytesRead == -1` 时 `clntChan.close()`），**信道一关，键立即失效**。所以检查 `isWritable()` 前**必须用 `isValid()` 兜底**，否则会对已失效的键调用 `handleWrite`。

### 4.7 Selector 使用步骤（原文总结，必背）

> **I.** 创建一个 `Selector` 实例
> **II.** 将其**注册到各种信道**，指定每个信道上**感兴趣的 I/O 操作**
> **III.** **重复执行：**
> 1. 调用**一种 `select` 方法**
> 2. **获取选取的键列表**
> 3. **对于已选键集中的每个键**
>    - **a.** 获取信道，并**从键中获取附件**
>    - **b.** 确定准备就绪的操作并执行。**如果是 accept 操作，将接受的信道设置为非阻塞模式，并将其与选择器关联**
>    - **c.** 如果需要，**修改键的感兴趣操作集**
>    - **d.** **从已选键集中移除键**

> [!note] 与 **Reactor** 模式的对应
> 这套「单线程 + `Selector` 轮询 + 事件分发给 handler」的结构，本质上就是 **Reactor 模式**的单线程版：
> `Selector.select()` = **事件多路分离器（demultiplexer）**，`TCPProtocol` 的三个 `handleXxx` = **事件处理器（handler）**，**不使用多线程、不忙等**是该实现的核心诉求。参见 [[Netty]] 的 `EventLoop` / `ChannelPipeline` 设计。

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. 本目录的设计目标原话是什么？（不使用哪两样东西）
> 2. NIO 的两个包各自负责什么抽象？
> 3. 5.1 中"为什么需要 NIO"的三点理由（a/b/c）分别是什么？即时消息服务器的例子说明了什么？
> 4. Stream 抽象的优点与缺点？为什么它会"失去可控性和可预测性"？
> 5. Buffer 的两条优点分别是什么？为什么说跨地址空间复制开销很大？
> 6. NIO 与老 IO 在"没有数据"时的行为差异？各自的忙等代码长什么样？
> 7. `open(SocketAddress)` 为什么会无限阻塞？三步解法是什么？
> 8. 非阻塞 `SocketChannel` 有哪三种连接状态？`finishConnect()` / `isConnectionPending()` 各做什么？没有 pending 连接时调 `finishConnect()` 会怎样？
> 9. 非阻塞 connect 未完成就收发数据会抛什么异常？
> 10. 非阻塞信道的方法调用通用语义是什么？`ServerSocketChannel.accept()` 无连接时返回什么？
> 11. 散射式读的填充规则？为什么总空间只是"上限"？
> 12. 客户端主循环的终止条件是什么？`read()` 返回 0 和 -1 分别意味着什么？
> 13. 客户端输出为什么用 `new String(array(), 0, totalBytesRcvd)` 而不是整个数组？
> 14. `TCPProtocol` 的三个方法分别由什么条件触发？它的设计意图是什么？
> 15. `SelectionKey` 的兴趣操作集是什么数据结构？`OP_READ|OP_WRITE` 怎么组合？修改兴趣集何时生效？
> 16. `validOps()`：三种 Channel 各自有效的操作是什么？
> 17. 一个信道能对同一个选择器注册多次吗？重复 `register()` 的效果是什么？`keyFor()` 返回什么？
> 18. `cancel()` 做了什么？键什么时候才真正从键集移除？
> 19. `select()` / `select(timeout)` / `selectNow()` / `wakeup()` 的行为差异？`wakeup()` 的返回值是多少？
> 20. `keys()` 与 `selectedKeys()` 的区别？哪个可修改？为什么必须手工清空 selectedKeys？
> 21. 检查就绪操作的两种写法？`isValid()` 什么时候会变 false？
> 22. 为什么通常**不注册 OP_WRITE**？注册了会有什么后果？
> 23. `EchoSelectorProtocol.handleAccept` 的四步分别是什么？附件是怎么传进去的？
> 24. `handleRead` 的三个分支（-1 / >0 / ==0）分别怎么处理？为什么改成 `OP_READ|OP_WRITE` 而不是只 `OP_WRITE`？
> 25. `handleWrite` 的顺序为什么是 `flip()` → `write()` → 判断 `hasRemaining` → `interestOps(OP_READ)` → `compact()`？每一步的作用？
> 26. `compact()` 在写完和没写完两种情况下分别起什么作用？
> 27. `bytesRead == -1` 时不关信道会导致什么后果？
> 28. 服务端主循环里 `key.isValid() && key.isWritable()` 的顺序为什么不能反？
> 29. `TCPServerSelector` 监听了哪几个端口？`BUFSIZE`、`TIMEOUT` 各是多少？
> 30. Selector 使用步骤 I/II/III 完整背出来（含 a/b/c/d 四个子步骤）。
> 31. 原文把 `TCPSelectorServer` 与实际类名写反了，实际类名是什么？`isConnectabale`、`key.readOps()` 的正确写法是什么？

## 相关笔记

- [[chapter5_2]]
- [[JavaNIO]]
- **Selector**
- **Channel**
- **Buffer**
- **Reactor**
- [[Netty]]
- [[Netty In Action]]
- **EventLoop**
- **Java 网络编程**
