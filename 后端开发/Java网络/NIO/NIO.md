---
title: "Java NIO 与 Netty 源码分析笔记"
source: "NIO.docx"
author: ""
tags:
  - 后端开发
  - Java
  - 网络编程
  - NIO
  - Netty
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 2836
---

# Java NIO 与 Netty 源码分析笔记

> [!abstract] 全文主线
> 一份**个人学习笔记**，从三条线推进：**Buffer（缓冲区）→ Channel（通道）→ Selector 多路复用**，然后对比传统 BIO，最后落到 **[[Netty]] 的 Reactor 线程模型源码骨架**。
> 全篇最值钱的是最后那部分——**"为什么多线程改造 NIO 会炸"** 的分析，以及 Boss/Worker 的职责切分。前面的 Buffer/Channel 是大纲式的，需要配合 JDK 文档复习。

> [!tip] 复习建议
> 前半部分（第 1-3 章）是**提纲**，原文只给了结构没给细节，本笔记补充了必要展开（已标注"补充"）。后半部分的**四个坑**（客户端断开、wakeup、多线程 accept 冲突、为什么用任务队列）才是这份笔记的核心资产，务必吃透。

---

## 第 1 章 简介

> [!note] 一句话定位 NIO
> NIO（New I/O）相对传统 BIO 的核心改变：**从"一个连接一个线程"变成"一个线程管多个连接"**，靠的是 `Selector` 的多路复用。

---

## 第 2 章 缓冲区

> [!tip] 章节定位
> `Buffer` 是 NIO 的数据容器。这一章是**大纲式记录**，复习时要重点掌握四个指针的关系式。

### 数据缓冲区基础

> [!note] 补充：Buffer 的本质
> `Buffer` 是**定长**的内存块，所有读写都发生在 `[position, limit)` 这段区间里。它不像 `Stream` 那样"读完就没了"，而是可以**反复读写同一块内存**，靠移动 `position` 来控制读写位置。这是它能支持非阻塞 I/O 的基础——一次没读完，下次接着在原地继续。

### 缓冲区分类

> [!note] 补充：按数据类型划分
> `ByteBuffer`、`CharBuffer`、`IntBuffer`、`LongBuffer`、`FloatBuffer`、`DoubleBuffer`、`ShortBuffer`。
> **网络编程里几乎只用 `ByteBuffer`**，因为 Socket 传输的最小单位就是字节。

### 缓冲区操作

#### 创建缓冲区

> [!note] 补充：两种创建方式
> | 方式 | 代码 | 内存位置 |
> |---|---|---|
> | 堆内分配 | `ByteBuffer.allocate(1024)` | JVM 堆，受 GC 管理 |
> | 直接内存 | `ByteBuffer.allocateDirect(1024)` | 堆外本机内存 |
>
> **直接内存的好处**：网络/文件 I/O 时**少一次从堆到本地内存的拷贝**。代价是分配与回收成本更高、不受 GC 直接管理。**Netty 默认的池化直接内存正是走这条路。**

#### 复制缓冲区

> [!warning] wrap 出来的是"视图"不是"副本"（这是原文特别强调的点）
> **用 `wrap()` 包装数组时，缓冲区和原数组共享同一份数据——改缓冲区，数组也跟着变；反之亦然。**
>
> ```java
> byte[] arr = {1, 2, 3};
> ByteBuffer buf = ByteBuffer.wrap(arr);
> buf.put(0, (byte) 99);   // arr[0] 也变成 99
> ```
>
> 记忆方法：**`wrap` = 给数组套一层 Buffer 外壳，壳和内容是同一个东西**。如果需要真正独立的副本，要先 `allocate` 再 `put`，或用 `duplicate()` / `slice()` 明确语义（它们同样是共享数据的视图）。

#### 其他操作

> [!warning] 四个核心属性的不变式（必须背）
> ```
> 0 <= 标记(mark) <= 位置(position) <= 限制(limit) <= 容量(capacity)
> ```
> | 属性 | 含义 |
> |---|---|
> | **capacity** | 缓冲区总容量，创建后固定不变 |
> | **limit** | 当前可读/可写的上界（写模式下 = capacity，读模式下 = 已写入数据量） |
> | **position** | 下一个要读/写的下标 |
> | **mark** | 通过 `mark()` 打的临时书签，`reset()` 可回到此处 |
>
> **易错点**：试图写超过 `limit` 或读超过 `limit` 都会抛异常。四个量的大小关系是自洽性检查的基础，画一条数轴记最牢。

> [!note] 补充：写读切换必须用 flip()
> ```java
> buf.put(data);      // 写模式，position 前进
> buf.flip();         // 切读模式：limit = position, position = 0
> while (buf.hasRemaining()) buf.get();
> buf.clear();        // 复位：position = 0, limit = capacity（数据还在，只是变成"可覆盖"）
> ```
> **`flip()` 和 `clear()` 是最容易忘的一步**，忘了就会读到空白或写不进去。区别在于 `compact()` 会保留未读完的数据（把剩余部分挪到开头），`clear()` 不管。

---

## 第 3 章 通道

> [!tip] 章节定位
> `Channel` 是连接（文件 / Socket）的抽象。它和 `Buffer` 是配套使用的：**Channel 负责搬运，Buffer 负责装载**。

### 通道基础

> [!note] 补充：为什么 Channel 是双向的
> 传统 `InputStream` / `OutputStream` 是**单向**的；`Channel` 一个对象既能读也能写（双向），这是它能配 `Buffer` 反复读写的前提。

### 通道操作

#### 关闭通道

> [!note] 补充
> `Channel` 实现了 `Closeable`，务必在 `try-with-resources` 里使用。Channel 关闭后，注册在它上面的 `SelectionKey` 会自动失效。

### 文件通道

#### FileChannel 获取

> [!note] 补充：三种获取途径
> ```java
> FileChannel ch = new FileInputStream(f).getChannel();    // 只读
> FileChannel ch = new FileOutputStream(f).getChannel();   // 只写
> FileChannel ch = new RandomAccessFile(f, "rw").getChannel();  // 读写
> // 或 Java 7+ 的 Files.newBytePath(...)
> ```

#### 访问文件

> [!note] 补充：`transferTo` / `transferFrom` 零拷贝
> `FileChannel.transferTo(pos, count, target)` 可以把数据**直接从文件通道传到另一个通道**，减少内核态/用户态之间的拷贝。这是"零拷贝"（`sendfile`）在 Java 里的体现，也是 Kafka 等中间件高性能的原因之一。

### Socket 通道

#### 非阻塞模式

> [!note] 核心开关
> ```java
> channel.configureBlocking(false);   // 切非阻塞，必须与 Selector 配合使用
> ```
> **不配这行的后果**：`read()` / `accept()` 仍然阻塞，Selector 就失去了意义。这是新手写 NIO 最常见的错。

#### ServerSocketChannel

> [!note] 服务端通道
> 对应传统 BIO 的 `ServerSocket`。职责是**监听端口、接受连接**，接受得到的产物是 `SocketChannel`。
> ```java
> ServerSocketChannel ssc = ServerSocketChannel.open();
> ssc.bind(new InetSocketAddress(8080));
> ssc.configureBlocking(false);
> ```

#### SocketChannel

> [!note] 客户端/连接通道
> 对应传统 BIO 的 `Socket`，负责实际的读写数据。

> [!warning] connect() 的两种语义（原文特别强调）
> **传统语义是通过 `Socket` 去 `connect()`，而不是通过 `SocketChannel`**。
>
> 具体差别：
> - **阻塞模式**下 `SocketChannel.connect(addr)` 会一直等到连上或失败
> - **非阻塞模式**下 `connect()` **立即返回**（可能返回 false，表示连接还在进行中），真正的完成要等 `Selector` 上报 `OP_CONNECT` 事件后再用 `finishConnect()` 确认
>
> 如果在非阻塞模式下按 BIO 的习惯去判断"connect 返回了就是连上了"，会得到错误的结论。

---

## 传统 I/O

> [!note] BIO 的三个本质特征
> 1. **两个阻塞点**：`server.accept()` 和 `inputStream.read(bytes)`
> 2. **单线程情况下只能服务一个客户端** —— 一个连接占住线程不放
> 3. 用**线程池**可以同时服务多个客户端，但**非常消耗性能**（线程数是并发上限，上下文切换开销大）

> [!warning] BIO 的真正瓶颈
> 不是"处理"慢，而是**"等"太多**——大部分时间线程阻塞在读等待上，什么都不干却占着资源。这正是 NIO 要解决的问题：把"等"交给 Selector，线程只在**真的有事做**时才醒来。

---

## NIO

> [!abstract] 本节是全篇核心之一
> 四个组件 + 一个必须处理的断连坑 + 一个唤醒手段。

### 特点：单线程连接多个客户端

**四个核心组件**：

| 组件 | 对应 BIO | 职责 |
|---|---|---|
| `ServerSocketChannel` | `ServerSocket` | 服务端监听通道 |
| `SocketChannel` | `Socket` | 连接通道，负责读写 |
| `Selector` | *（无）* | **多路复用器**，一个线程监听多个 Channel 的事件 |
| `SelectionKey` | *（无）* | Channel 注册到 Selector 上的**凭证**，携带"我关心哪些事件" |

> [!info] 建议复习原书图表：NIO 单线程模型图
> 核心结论：**一个 Selector 挂 N 个 Channel**，`select()` 一次把"已就绪"的 Channel 挑出来批量处理。这是从 BIO 的"1 线程 ↔ 1 连接"跃迁到"1 线程 ↔ N 连接"的关键。

### 坑一：关闭客户端报错（read > 0 判断）

> [!warning] 必踩的坑，处理不当会导致**回写异常**或**死循环**
>
> 如果服务端代码**没有** `if (read > 0) {...} else {...}` 这段分支，而是把 if 的逻辑直接展开写：
>
> | 情况 | 后果 |
> |---|---|
> | 保留回写数据的代码 | 客户端断开后，**回写失败导致服务端报错** |
> | 注释掉回写数据的代码 | 客户端断开后，服务端**进入死循环** |
>
> **根因**：客户端断开后 `read()` 会返回 **-1**（表示读不到数据了），若不识别这个信号，`select()` 会认为该 key 一直"可读就绪"，每次循环都立刻返回，形成**空转死循环**（CPU 100%）；而若继续向已关闭的连接回写，则直接抛异常。
>
> **正确写法**：
> ```java
> int read = channel.read(buf);
> if (read > 0) {
>     // 正常处理读到的数据
> } else {
>     // read == -1：对端已关闭
>     key.cancel();
>     channel.close();
> }
> ```
> `read == 0` 在非阻塞下是合法的（本次没数据），一般不需要特殊处理；**`read < 0` 才是断连信号**。

#### `cancel()` 的确切语义（原文的准确描述，值得原文背诵）

> [!note] 三步走
> `cancel()` 的作用是：**永久注销该 `SelectionKey` 的 `OP_xxxx` 兴趣**，并把它放进 **Selector 的 canceled set（已取消键集合）**。
> 然后在**下一次调用 `select()` 时**，这些键才会从选择器的**所有键集**中真正移除，它关联的信道也不再被监听。
>
> ⚠️ **不是立即生效**：调用 `cancel()` 的当下，key 还在集合里，只是打上了取消标记。要等**下一次 `select()`** 才真正清理。这也是为什么不要在 `cancel()` 后立刻假设它已消失。
> （除非之后又重新注册。）

### 坑二：`selector.wakeup()`

> [!note] 用途
> `wakeup()` 能把阻塞中的 `selector.select()` **立即唤醒**。
>
> **典型场景**：主线程想要向 Selector 注册新 Channel，但工作线程正阻塞在 `select()` 上。此时先 `wakeup()` 让它返回，完成注册后再继续 `select()`。
>
> ```java
> selector.wakeup();          // 唤醒阻塞中的 select()
> channel.register(selector, SelectionKey.OP_READ);
> ```
> 这也是 Netty 等框架在跨线程提交任务时的标准手段。

---

## Netty 快速入门

> [!tip] 章节定位
> 从原生 NIO 跳到框架。这一节记录了 Netty 的版本生态、典型 Handler 回调和 Boss/Worker 分工。

### Netty 服务端

**版本谱系**：`netty3.x` / `netty4.x` / `netty5.x`。

> [!note] 应用领域（原文记录）
> 1. **分布式进程通信** —— Hadoop、Dubbo、Akka 等具有分布式功能的框架，其**底层 RPC 通信都基于 Netty 实现**；这些框架当时**通常还在用 netty3.x**
> 2. **游戏服务器开发** —— 较新的游戏服务器部分公司已采用 netty4.x 或 netty5.x

> [!warning] 版本提醒（补充）
> netty5.x 后来被官方**废弃**（未完成即中止），netty4.x 才是长期主线。选型时不要因为"5 更大"就选它。

#### encoder / decoder 的作用

> [!warning] 不配编解码器的后果
> 如果在设置管道工厂时**没有配置 encoder 和 decoder**，那么在 Handler 的 `messageReceived` 方法里就必须自己做类型转换和拆包处理。
>
> 也就是说：**pipeline 里有没有 codec，直接决定了 Handler 拿到的是原始字节还是业务对象**。配了 codec，Handler 才写得干净。

#### SimpleChannelHandler 的三个回调

> [!note] 回调职责表
> | 方法 | 触发时机 | 典型用途 |
> |---|---|---|
> | `messageReceived` | 收到消息 | **处理业务逻辑**（接收消息） |
> | `channelConnected` | 新连接建立 | **检测 IP 是否黑名单** |
> | `channelDisconnected` | 连接关闭 | **清理用户缓存数据**等收尾 |
>
> **黑名单拦截的实现**：在 `channelConnected` 里通过 `ctx` 直接 `close()` 掉黑名单 IP 的连接。
>
> ```java
> @Override
> public void channelConnected(ChannelHandlerContext ctx, ChannelStateEvent e) {
>     if (isBlacklisted(ip)) ctx.close();
> }
> ```
> 这是最省事的做法——**在建连那一刻掐掉，不必等到业务层再鉴权**。

#### Boss 与 Worker（线程的职责切分）

> [!note] 核心结论（务必记住）
> **Boss 和 Worker 各自持有一个线程，并且各自分配一个独立的 Selector（对应底层）**。
>
> | 角色 | 职责 |
> |---|---|
> | **Boss** | 负责**监听端口、接受连接** |
> | **Worker** | 负责**读写数据** |
>
> 这就是经典的 **主从 Reactor 多线程模型**：连接建立（accept）与数据读写（read/write）分离到两组线程上，互不阻塞。

### Netty 客户端

> [!note] 客户端要点（原文记录）
> 客户端代码里 49-58 行用于**向服务端写数据**。
> **多次调用 `bootstrap.connect()` 就会产生多个会话（连接）**——这是压测/多路复用测试时最简单的手段。

---

## Netty 源码分析

> [!abstract] 本节是全文最有价值的部分
> 回答了两个问题：**① 为什么不能简单给 NIO 加线程池？ ② Netty 的 Boss/Worker 是怎么落地的？**

### 如何提高 NIO 工作效率

#### 错误做法：给 BIO 那套思路直接搬到 NIO

> [!warning] 重点：多线程改造 NIO 为什么会炸
> BIO 靠线程池提效的做法是：`accept()` 拿到新 socket 后，开一个线程去处理。
> **照搬到 NIO 会直接抛异常**，原文的复现是"启动服务器，客户端一连接就抛异常"。
>
> **根因链条（这段推理很漂亮，建议逐句复述）**：
> 1. 把 `handler(key)` 丢进线程池后，**主线程立刻又回到 `while(true)` 循环**
> 2. 此时线程池里的 `handler(key)` **还没处理完这个 selectedKey**
> 3. 于是 `selector.select()` **会再次返回同一个 key**（它还处于就绪态且未被消费）
> 4. 流程再次走到线程池，再次进入 `handler(key)`
> 5. `handler(key)` 判断这是一个 **accept 事件**，于是**再次调用 `server.accept()`**
> 6. 但**第一次已经调用过 `server.accept()`**了 —— 同一个连接被 accept 两次，**抛出异常**
>
> ```java
> // 错误示范：主线程不等待，selector 重复上报同一 key
> while (true) {
>     selector.select();
>     Set<SelectionKey> keys = selector.selectedKeys();
>     for (SelectionKey key : keys) {
>         executor.submit(() -> handler(key));   // 异步了，但没从 selectedKeys 移除
>     }
>     // 漏了：keys.clear();  ← 致命
> }
> ```
>
> **教训**：NIO 的关键不在"多线程"，而在**事件状态的一致性**。异步化时必须保证每个就绪事件**只被消费一次**，否则同一事件会被重复派发。

#### 正确思路：多 Selector

> [!note] 优化方向（原文给出）
> **一个 NIO 可以有多个 Selector，一个 Selector 可以注册多个 `ServerSocketChannel`。**
>
> 这就是 Netty Boss/Worker 模型的由来：**用多个 Selector 把"接受连接"和"读写数据"两类事件分开**，各自独立 `select()`，互不干扰。
> 同时这也是**规避上面重复 accept 问题**的正道——职责分离后，accept 事件只在 Boss 的 Selector 上出现一次。

### Netty 服务端代码抽象

> [!tip] 类的层次（自底向上理解）
> `AbstractNioSelector` → `NioServerBoss` / `NioServerWorker` → `ServerBootstrap` → `Starter`，中间由 `NioSelectorRunnablePool` 统一管理。

#### Starter 启动类

> [!note] `NioSelectorRunnablePool` **线程池**用于管理 Boss 和 Worker。

#### NioSelectorRunnablePool 线程池

> [!note] 在 `initXxx()` 时会初始化 **Boss 或 Worker 数组**，它们的实现类分别为 `NioServerBoss` / `NioServerWorker`。

#### ServerBootstrap

> [!note] **循环注册 Boss 线程** —— 与前面"一个 NIO 可以有多个 selector"呼应，每个 Boss 一个 Selector。

#### AbstractNioSelector

> [!note] 两条设计意图
> 1. 它是 `NioServerBoss` 和 `NioServerWorker` 的**基类** —— 因为 Boss 和 Worker 有一些**基础功能是类似的**，所以抽象出来复用
> 2. 它的构造函数会调用 `openSelector()`，该方法里执行 `Selector.open()` → **每创建一个实例就新建一个 Selector**，正好对应前面"一个 NIO 可以有多个 selector"的设计

> [!warning] 这里藏着 Boss/Worker 模型的实现关键
> **"一个 Boss/Worker 实例 = 一个线程 = 一个 Selector"**。理解这一点，就能明白为什么 Netty 天然避免了前面那个"重复 accept"问题：accept 只会注册在 Boss 的 Selector 上。

#### NioServerBoss

> [!note] 两个要点
> 1. 继承 `AbstractNioSelector`（**selector 单线程抽象类**）
> 2. 在它的 `process` 里（第 43 行起），会把得到的 channel **注册给一个从线程池获取的 worker** 去执行
>
> ⚠️ **关键细节**：但 `registerNewChannelTask()` 方法**只是给 worker 的任务队列增加任务，而不是直接让其执行**。

> [!warning] 为什么必须走任务队列而不是直接调用？
> 因为 **Selector 的注册操作必须在它自己的线程上完成**（跨线程注册存在可见性与锁竞争问题）。
> Boss 线程不能直接操作 Worker 的 Selector，只能把"注册"这个动作**投递到 Worker 的任务队列**，由 Worker 在自己的事件循环里取出执行。
> 这个设计保证了**每个 Selector 只被自己的线程触碰**——这正是整个模型能线程安全运转的基石。

#### NioServerWorker

> [!note] 同样继承 `AbstractNioSelector`（selector 单线程抽象类），职责是**实际的数据读写**。

> [!info] 建议复习原书图表：Netty Boss/Worker 线程模型图
> 核心结论：**Boss 线程持有独立 Selector 只做 accept，accept 到的 Channel 通过 Worker 的任务队列转交出去**；Worker 线程持有自己的 Selector 负责后续读写。两类 Selector 各自 `select()`，互不干扰，从架构上消除了"同一 accept 事件被重复派发"的可能。

---

## 复习检查清单

> [!question] 自测
> 1. BIO 的**两个阻塞点**分别是什么？为什么线程池方案"非常消耗性能"？
> 2. NIO 四个组件（`ServerSocketChannel` / `SocketChannel` / `Selector` / `SelectionKey`）各自的职责？
> 3. **`0 <= mark <= position <= limit <= capacity`** 这个不变式背出来；四个量各自含义？
> 4. `flip()` 和 `clear()` 分别做什么？忘了调用会怎样？
> 5. `wrap()` 出来的 Buffer 修改了，原数组会变吗？为什么？
> 6. 非阻塞模式下忘了 `configureBlocking(false)` 会怎样？
> 7. **重点**：`SocketChannel.connect()` 在非阻塞模式下的返回语义？与 BIO 的 `Socket.connect()` 有何不同？
> 8. **重点**：客户端断开时如果不判 `read > 0`，为什么会出现"回写报错"或"死循环"两种不同后果？正确的处理代码怎么写？
> 9. **重点**：`SelectionKey.cancel()` 是立即生效吗？它的三步语义是什么？
> 10. `selector.wakeup()` 的用途与典型场景？
> 11. Netty 里 Boss 和 Worker 各自的职责、线程数、Selector 数？
> 12. **重点**：多线程改造原生 NIO 为什么会导致 `accept()` 被调用两次而抛异常？请把六步根因链复述出来。
> 13. **重点**：为什么 `AbstractNioSelector` 的构造函数要 `Selector.open()`？这实现了什么设计意图？
> 14. **重点**：Boss 把 Channel 交给 Worker 时，为什么 `registerNewChannelTask()` **只是加任务而不是直接执行**？
> 15. `SimpleChannelHandler` 的三个回调各自适合做什么事情？黑名单该在哪个回调里拦？

## 相关笔记

- [[NIO]]
- [[Netty]]
- **Buffer**
- **Channel**
- **Selector**
- **多路复用**
- **Reactor**
- **网络编程**
- **零拷贝**
- **线程池**
- [[RPC]]
