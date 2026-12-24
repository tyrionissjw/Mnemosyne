---
title: "Netty 合集（Netty 体系 + Reactor/Proactor 多路复用）"
source: "9d74b49097254d71.txt; 80146e7189dd2113.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Netty
  - NIO
  - Reactor
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 17944
---

# Netty 合集（Netty 体系 + Reactor/Proactor 多路复用）

> [!abstract] 全文主线
> 两个成员合并成一篇：
> - **成员 1「Netty」**（17296 字符）——一份 **Netty 课程/讲义的标题大纲 + 要点批注**（DOCX 抽取，`<<<H1|...>>>` 为标题标记）。覆盖 **29 个一级主题**：从简介、核心组件（**Channel** / **EventLoop** / **ChannelPipeline**）、为什么不用 JDK NIO、**BIO/NIO/AIO 切换与三种 Reactor**、**TCP 粘包/半包与解码器源码**、**二次编解码与 Protobuf**、**Keepalive 与 Idle**、**Netty 的锁与内存**、**点餐案例端到端实现**、**易错点**、**调优参数**、**诊断与线程模型优化**。
> - **成员 2「Reactor 以及多路复用」**（648 字符）——**Reactor（同步 I/O）vs Proactor（异步 I/O）** 的逐步流程对比。
>
> 一句话总纲：**Netty = 对 JDK NIO 的封装 + Reactor 线程模型的可配置实现 + 一套解决"消息边界/编解码/生命周期/资源释放"的 handler 生态；其性能来自"事件局部串行、整体并行"的无锁设计 + 池化堆外内存。**

**成员概览（2 个，全部覆盖）**

| # | 成员 | 字符数 | 角色 | 本笔记位置 |
|---|---|---|---|---|
| 1 | `Netty`（`9d74b49097254d71`） | 17296 | 29 个 H1 主题的课程大纲与要点 | 篇一 |
| 2 | `Reactor以及多路复用`（`80146e7189dd2113`） | 648 | Reactor vs Proactor 两种多路复用模式 | 篇二 |

> [!warning] 语料性质说明（重要，照实标注）
> 成员 1 是**讲课大纲/笔记**而非完整讲稿：**大量二级、三级标题下没有正文**（只有标题），部分是"看代码/看视频"的提示。本笔记对**有正文的条目完整展开**，对**无正文的条目显式标注「原文此处无正文」**，**不编造内容**。
> 无正文的标题包括但不限于：`架构图`、`Pom`、`从一个简单的例子开始`、`Netty做的更多`、`API更友好更强大`、`隔离变化，屏蔽细节`、`Netty对BIO/NIO/AIO的支持`、`NIO一定优于BIO吗`、`Thread-Per-Connection`、`如何在Netty中使用Reactor`、`换个角度看`、`源码`、`为什么需要keepalive`、`HTTP/应用层Keepalive 差异`、`如何在Netty中开启…`、`同步问题的核心三要素`、`锁的分类`、`Zero-Copy`、`堆外内存`、`对内存分配进行预估`、`空间/速度/可读性/多语言`（编解码选型要点）、`编写网络应用程序的上线前步骤` 等 —— 详见各节标注。

---

## 篇一 Netty（课程大纲与要点）

### 1 Netty 简介

> [!tip] 本章定位
> 介绍 Netty 是什么、特点、以及一个 Echo 例子的结构。

#### 1.1 架构图

> [!warning] 语料缺失
> 原文只有标题 `<<<H2|架构图>>>`，**无正文、无图片内容**（图片未随文本抽取）。

#### 1.2 Pom

> [!warning] 语料缺失
> 原文只有标题，**未给出 Maven 依赖坐标**（后文提到"通过 pom 插件去控制是否编译"，但也未给出具体配置内容）。

#### 1.3 Netty 架构简介

##### 1.3.1 Netty 的特点与 NIO

**① 阻塞 I/O 的问题**

- **阻塞 I/O 需要创建多个线程，每个线程对应一个连接。**
- **客户端在发起调用以后，需要等待服务端处理完成，才能继续后面的操作** ⇒ **线程会出现等待的状态**。

**② NIO 与 Selector（关键论断）**

- **NIO 即 Non-blocking I/O，其中 Selector 机制就是 NIO 的核心。**
- **此时客户端并不用等待 I/O 事件完成，可以继续做接下来的工作。**

> [!note] 核心考点：Selector 不是"真正的异步"
> 原文明确：**「Selector 实现的并不是真正意义上的异步操作。因为 Selector 需要通过线程阻塞的方式监听 I/O 事件变更，只是这种方式没有让客户端等待，是 Selector 在等待 I/O 返回，并且通知客户端去获取数据。」**
> ⇒ 即：**对业务线程非阻塞，但 `select()` 本身是阻塞的** —— 这是 NIO（同步非阻塞）与 AIO（异步非阻塞）的分界。参见篇二 **Reactor**（同步 I/O）vs Proactor（异步 I/O）。

**③ Netty 的四条特点**

- 定位：**Netty 作为 NIO 的实现，适用于服务器/客户端通讯的场景，以及针对于 TCP 协议下的高并发应用。**

| # | 特点 | 说明 |
|---|---|---|
| ① | **对 NIO 进行封装** | **开发者不需要关注 NIO 的底层原理，只需要调用 Netty 组件就能够完成工作** |
| ② | **对网络调用透明** | **从 Socket 建立 TCP 连接到网络异常的处理都做了包装** |
| ③ | **对数据处理灵活** | **Netty 支持多种序列化框架，通过"ChannelHandler"机制，可以自定义"编/解码器"** |
| ④ | **对性能调优友好** | **Netty 提供了线程池模式以及 Buffer 的重用机制（对象池化），不需要构建复杂的多线程模型和操作队列** |

##### 1.3.2 从一个简单的例子开始

###### 服务端代码

> [!warning] 语料缺失
> 原文只有标题与一句引导（"接下来就是服务的启动方法"），**代码未随文本抽取**。

**Echo 例子涉及的三类回调（原文明确）**

- `NettyServer` 启动后监听某端口；**接受到请求就需要处理** —— 在 Netty 中**客户端请求服务端被称为"入站"操作**。
- **当接收到消息时的操作：`channelRead`。**
- **消息读取完成时的方法：`channelReadComplete`。**
- **出现异常时的方法：`exceptionCaught`。**

###### 客户端代码

- **客户端在完成以上操作以后，会与服务端建立连接从而传输数据。**
- **同样在接受到 Channel 中触发的事件时，客户端会触发对应事件的操作。**

> [!warning] 语料缺失
> 客户端代码未随文本抽取。

##### 1.3.3 Netty 核心组件

###### Channel

- **当客户端和服务端连接的时候会建立一个 `Channel`。**
- **这个 `Channel` 可以理解为 Socket 连接，它负责基本的 I/O 操作**，例如：**`bind()`、`connect()`、`read()`、`write()`** 等等。

###### EventLoop 和 EventLoopGroup

| # | 要点 |
|---|---|
| 1 | 有了 Channel 连接服务，信息就可以流动。**服务发出的消息称作"出站"消息，服务接受的消息称作"入站"消息**；**消息的"出站"/"入站"就会产生事件（Event）** ⇒ **需要一个机制去监控和协调事件** |
| 2 | **这个机制（组件）就是 `EventLoop`。** **在 Netty 中每个 Channel 都会被分配到一个 `EventLoop`；一个 `EventLoop` 可以服务于多个 Channel** |
| 3 | **每个 `EventLoop` 会占用一个 Thread，同时这个 Thread 会处理 `EventLoop` 上面发生的所有 I/O 操作和事件（Netty 4.0）** |
| 4 | **`EventLoopGroup` 是用来生成 `EventLoop` 的** —— **例子代码中第一行就 `new` 了 `EventLoopGroup` 对象** |
| 5 | **在异步传输的情况下，一个 `EventLoop` 可以处理多个 Channel 中产生的事件，它主要的工作就是事件的发现以及通知** |
| 6 | **整个过程 `EventLoop` 就是监视器 + 传声筒** |

**第 6 点的完整过程（原文描述）**

> 客户端发送消息到服务端，`EventLoop` 发现以后会告诉服务端："**你去获取消息**"，同时客户端进行其他的工作。当 `EventLoop` 检测到服务端返回的消息，也会通知客户端："**消息返回了，你去取吧**"。客户端再去获取消息。

> [!note] 与 [[Netty In Action]] 的交叉印证
> 第 3 章 3.2：「**一个指定通道的所有 I/O 始终由同一个线程来执行 ⇒ 程序不需要同步**」；3.3：「**很多 Channel 会共享同一个 `EventLoop`**」。本篇第 2 点（每 Channel 分配一个 EventLoop、一个 EventLoop 服务多个 Channel）与之完全一致。

###### ChannelHandler，ChannelPipeline 和 ChannelHandlerContext

| # | 要点 |
|---|---|
| 1 | **如果说 `EventLoop` 是事件的通知者，那么 `ChannelHandler` 就是事件的处理者** |
| 2 | **针对出站和入站的事件，有不同的 `ChannelHandler`**：**`ChannelInboundHandler`（入站事件处理器）**、**`ChannelOutboundHandler`（出站事件处理器）** |
| 3 | **每次请求都会触发事件，由 `ChannelHandler` 来处理；这个事件的处理顺序是由 `ChannelPipeline` 来决定的** |
| 4 | **`ChannelPipeline` 和 `ChannelHandler`：前者管理后者的排列顺序；它们之间的关联由 `ChannelHandlerContext` 来表示** |
| 5 | 核心组件图（原文标注，图未抽取） |

**第 3 点的完整表述（核心考点）**

> **`ChannelPipeline` 为 `ChannelHandler` 链提供了容器。当 Channel 被创建的时候，会被 Netty 框架自动分配到 `ChannelPipeline` 上。**
> **`ChannelPipeline` 保证 `ChannelHandler` 按照一定顺序处理事件；当事件触发以后，会将数据通过 `ChannelPipeline` 按照一定的顺序通过 `ChannelHandler`。**
> **`ChannelPipeline` 是负责"排队"的 —— 这里的"排队"是处理事件的顺序。**

**第 4 点的完整表述**

> **`ChannelHandlerContext` 的主要功能是管理 `ChannelHandler` 和 `ChannelPipeline` 的交互。**
> **`ChannelHandlerContext` 参数贯穿 `ChannelPipeline`，将信息传递给每个 `ChannelHandler`。**

> [!warning] 语料缺失
> 「核心组件图」未随文本抽取，无图内容。

### 2 为什么使用 Netty 不使用 JDK NIO

> [!tip] 本章定位
> 三条主线：**Netty 做得更多**、**规避 JDK NIO bug（epoll 空轮询）**、**API 更友好 + 隔离变化**。

#### 2.1 Netty 做的更多

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

#### 2.2 规避 JDK NIO bug

**Bug 成因（原文完整描述，必背）**

> 在**部分 Linux 的 2.6 的 kernel** 中，**`poll` 和 `epoll` 对于突然中断的连接 socket，会对返回的 `eventSet` 事件集合置为 `POLLHUP`，也可能是 `POLLERR`**，`eventSet` 事件集合发生了变化，**这就可能导致 `Selector` 会被唤醒**。
> 这是与操作系统机制有关系的。**JDK 虽然是兼容各个操作系统平台的软件，但很遗憾在 JDK5 和 JDK6 最初的版本中（严格意义上来讲，JDK 部分版本都是），这个问题并没有解决**，而将这个帽子抛给了操作系统方 —— **这也就是这个 bug 最终一直到 2013 年才最终修复的原因，最终影响力太广。**

**Netty 的解决之道（三步，必背）**

| 步骤 | 做法 |
|---|---|
| ① | **对 `Selector` 的 `select` 操作周期进行统计**，**每完成一次空的 `select` 操作进行一次计数** |
| ② | **若在某个周期内连续发生 N 次空轮询，则触发了 epoll 死循环 bug** |
| ③ | **重建 `Selector`**：**判断是否是其他线程发起的重建请求，若不是则将原 `SocketChannel` 从旧的 `Selector` 上去除注册，重新注册到新的 `Selector` 上，并将原来的 `Selector` 关闭** |

> [!note] 关键结论
> 这个 bug 的表现就是经典的 **"epoll 空轮询导致 CPU 100%"**：`select()` 本该阻塞却立即返回 0，循环空转。Netty 的对策是**阈值检测 + 重建 Selector 并迁移所有 Channel**。

#### 2.3 IP_TOS 参数使用时抛出异常

- **当对 TCP 选项配置 `IP_TOS` 时，会抛出异常。**
- 原文标题写的是 **"IT_OPS"**，与正文的 `IP_TOS` 不一致（**原文笔误**）。
- **解决方法：原文未给出**（只有"解决方法"标题，无正文）。

> [!warning] 语料缺失
> 「解决方法」下**无正文**，此处不补写。

#### 2.4 API 更友好更强大

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

#### 2.5 隔离变化，屏蔽细节

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

### 3 Netty 怎么切换三种 I/O 模式

#### 3.1 Netty 对 BIO/NIO/AIO 的支持

> [!warning] 语料缺失
> 原文只有标题，**无正文**（具体类名可参见 [[Netty In Action]] 第 4 章 4.1：NIO 用 `NioEventLoopGroup` + `NioServerSocketChannel`，OIO 用 `OioEventLoopGroup` + `OioServerSocketChannel`）。

#### 3.2 为什么仅支持 NIO 了

> **阻塞意味着等待，等待的话就会占用一个线程；连接数比较高的话会占用太多线程，消耗资源。**

#### 3.3 为什么 Netty 有多种 NIO

- **这里通用的 NIO 实现是指 JDK 的 NIO 实现**；
- **因为自己实现的可以弥补 JDK NIO 的一些缺陷**（如 2.2 的 epoll bug）。

#### 3.4 NIO 一定优于 BIO 吗

> [!warning] 语料缺失
> 原文只有标题，**无正文**。
> 可对照 [[Netty In Action]] 4.4 的选型结论：**高连接数 → NIO；低连接数 + 需要低延迟 + 阻塞时 → OIO（BIO）**。

#### 3.5 源码解析

1. **对于 `EchoServer` 这个 example，可以将下面的部分都换成 OIO(BIO)：切换为 `OioEventLoopGroup`。**

> [!warning] 语料缺失
> 原文此处**未给出具体代码**，只给出上述一句提示。

### 4 Netty 如何支持三种 Reactor

> [!note] 总纲
> **React（Reactor）就是一种开发模式，对应 NIO。**

#### 4.1 Thread-Per-Connection

> [!warning] 语料缺失
> 原文只有标题，**无正文**。（即"一线程一连接"的传统阻塞模型，见 [[chapter5_1]] 5.1 的 a 点。）

#### 4.2 Reactor 模式 V1：单线程

> **即所有的操作 —— 接受连接、处理读写、注册操作等 —— 都是一个线程。**

#### 4.3 Reactor 模式 V2：多线程

> **把 `decode`、`compute`、`encode` 这三个最耗时操作通过多线程实现。**

#### 4.4 Reactor 模式 V3：主从多线程

> **在 V2 的基础上，将 `accept` 操作单独注册到一个 Reactor 中。**

**三种 Reactor 对比表**

| 版本 | 线程结构 | 关键特征 |
|---|---|---|
| **V1 单线程** | 1 个线程 | accept + read/write + 注册全部在同一线程 |
| **V2 多线程** | Reactor 线程 + 业务线程池 | **decode / compute / encode 三个最耗时操作交给多线程** |
| **V3 主从多线程** | mainReactor + subReactor | **在 V2 基础上把 `accept` 单独注册到一个 Reactor** |

> [!note] 与 Netty 的对应（核心考点）
> - **V1** ⇔ 单个 `EventLoopGroup`（`boss` 与 `worker` 共用）。
> - **V3** ⇔ **两个 `EventLoopGroup`**：[[Netty In Action]] 3.3 的「`EventLoopGroup A`（Accept incoming conns）→ `EventLoopGroup B`（Process IO for channels）」，即 **BOSS + WORKER**。
> - 「decode/compute/encode 丢给业务线程池」⇔ 本篇第 26 章「**优化 Netty 线程模型**：不再与 `NioEventLoopGroup` 共享线程，使用独立线程池」。

#### 4.5 如何在 Netty 中使用 Reactor

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

### 5 TCP 粘包、半包 Netty 的支持

> [!tip] 本章定位
> 全篇最硬核的一章：**什么是粘包/半包 → 成因 → 解决思路 → Netty 三种封帧方式 → 解码器源码（数据积累器）→ `LengthFieldBasedFrameDecoder` 四个控制参数**。

#### 5.1 什么是粘包、半包

**例子（必背）**

> **客户端给服务端发送了两条消息 `ABC` 和 `DEF`，服务端这边的接收会有多少种情况呢？**
> - 有可能**一次性收到了所有的消息 `ABCDEF`**；
> - 有可能是**收到了三条消息 `AB`、`CD`、`EF`**。
>
> **一次性收到所有消息 `ABCDEF`，类似于粘包；收到 `AB`、`CD`、`EF`，类似于半包。**

#### 5.2 为什么会出现粘包和半包

**1、粘包的主要原因**

- ① **发送方每次写入数据 < 套接字缓冲区大小**
- ② **接收方读取套接字缓冲区不够及时**

**2、半包的主要原因**

- ① **发送方写入数据 > 套接字缓冲区**
- ② **发送的数据大于协议的 MTU（Maximum Transmission Unit，最大传输单元），必须拆包**

**MTU 解释**

> **由于 TCP/IP 协议是分层的，每层其实都有大小控制，这个控制就是 MTU。**

**3、换个角度看**

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

**4、根本原因（最重要，必背）**

> **根本原因：TCP 是一个流式协议，消息无边界。**
> **UDP 就没有粘包、半包问题 —— 它就像包裹，虽然一次运输多个，但每个包裹都有"界限"，一个个包裹接受。**

> [!note] 关键结论
> 「消息无边界」是根因；**发送/接收缓冲区、MTU 只是触发条件**。⇒ 解决粘包/半包的本质就是**在应用层自己定义消息边界**。

#### 5.3 解决问题的方式：找出消息边界

> **推荐使用"固定长度字段存内容的长度信息"的方式。**

#### 5.4 Netty 对三种常用封帧方式的支持

- **由于前两种方式在编码时很简单**（比如分隔符，那就对消息加入分隔符发送即可），**因此没有特殊的编码类**。
- **而"固定长度字段存内容的长度信息"的方式需要特殊的编码类。**

> [!info] 三种常用封帧方式（结合 5.4 与 [[Netty In Action]] 补充索引）
> 原文只说"前两种方式"而未在正文列出完整清单，结合 Netty 的常用实践为：**① 固定长度（FixedLength）② 分隔符（Delimiter）③ 长度字段（LengthField）**。原文明确：**只有第 ③ 种需要特殊的编码类**（`LengthFieldPrepender` 等）。

#### 5.5 源码

> [!warning] 语料缺失
> `<<<H2|源码>>>` 下**无独立正文**，其内容放在下面三个 H3 中。

##### 5.5.1 解码核心工作流程

**1、继承关系**

> **上面所有的解码器的类都继承自 `io.netty.handler.codec.ByteToMessageDecoder`。**

**2、解码逻辑的入口**

```
io.netty.handler.codec.ByteToMessageDecoder#channelRead
```

- **如果是第一笔数据就直接赋值给数据积累器，否则就进行数据积累。**

**3、调用 `callDecode` 去解码**

```
io.netty.handler.codec.ByteToMessageDecoder#callDecode
```

- **`if (outSize > 0)`：第一次进入的话 `outSize` 肯定是 0，所以不会走 if 逻辑，会进入到 `decodeRemovalReentryProtection` 方法。**

**4、模板方法模式**

```
io.netty.handler.codec.ByteToMessageDecoder#decodeRemovalReentryProtection
```

- **开始调用抽象方法 `decode`，这里使用模板模式。**

**`FixedLengthFrameDecoder` 的实现**

```
io.netty.handler.codec.FixedLengthFrameDecoder#decode(ChannelHandlerContext, ByteBuf, List<Object>)
io.netty.handler.codec.FixedLengthFrameDecoder#decode(ChannelHandlerContext, ByteBuf)
```

- **参数 `in` 是数据积累器中的数据**；
- **`if` 判断是否小于定义的 `frameLength`，如果小于就不去 decode 数据**；
- **否则就可以 decode 数据，但是又可能粘包** ⇒ **因此使用 `ByteBuf.readRetainedSlice` 方法**：
  - **它会返回一个新的截取后的 `ByteBuf`**；
  - **并将原来的累加器读指针后移 `frameLength` 个字节。**

> [!note] 核心考点：`ByteToMessageDecoder` 的四步流水线
> **`channelRead`（累积）→ `callDecode`（循环）→ `decodeRemovalReentryProtection` → 抽象 `decode`（模板方法，子类实现）**
> 累积器的存在使**半包数据留在缓冲里等下一次**，`readRetainedSlice` 使**粘包数据被切成一个个完整帧**。这正是 [[Netty In Action]] 3.5.1 提到的 `ByteToMessageDecoder` 的内部机制。

##### 5.5.2 数据积累器实现

**1、使用数据积累器累加数据**

**2、它的实现类（`io.netty.handler.codec.ByteToMessageDecoder` 内部）**

| 累加器 | 机制 |
|---|---|
| **`MERGE_CUMULATOR`** | **内存拷贝的方式进行数据累计**：**if 条件表示如果不够空间就对数据积累器进行扩容，直接通过 `writeBytes` 追加** |
| **组合累加器（COMPOSITE）** | **使用组合模式**：**第一个 if 仍然是扩容，第二个 if 表示创建 composite bytebuf（如果已经创建了就跳过）；else 里通过 `addComponent()` 将新的 cumulation 组合起来 —— 这就可以避免内存复制** |

**3、默认选择**

> **默认选用第一种（内存复制）的累加器，因为累加器要用于 decode，但是 decode 方式比较多，因此累加器选择比较通用的实现方式，即内存复制方式。**

> [!warning] 易错点
> 性能与通用性的权衡：**`MERGE_CUMULATOR`（内存拷贝）通用但复制开销大；`COMPOSITE_CUMULATOR`（组合，零拷贝）避免复制但结构复杂**。默认取前者是为了兼容各种 `decode` 实现。

##### 5.5.3 三种解码器的控制参数

**1、对于 `LengthFieldBasedFrameDecoder`，最重要的参数是（四个）**

**2、解释（必背）**

| 参数 | 含义 |
|---|---|
| **① `lengthFieldOffset`** | **找长度字段的开始位置**。比如从第 0 个字节开始、第 1 个等等 |
| **② `lengthFieldLength`** | **长度字段的长度** |
| **③ `lengthAdjustment`** | **字段长度的值的调整长度** |
| **④ `initialBytesToStrip`** | **长度字段的值从哪里开始？** 在 decode 的时候，通过该字段**跳过长度字段以及控制符字段，直接到真实的内容**。比如 before code 时，actual content 前有 10 个字节，那么 `initialBytesToStrip` 就设置成 10 |

**`lengthAdjustment` 的三个算例（原文给出，必背）**

设 `lengthFieldOffset + lengthFieldLength` 计算出的值为 **156**：

| `lengthAdjustment` | 最终字段长度 |
|---|---|
| **`4`** | **156 + 4 = 160** |
| **`0`** | **156 + 0 = 156** |
| **`-4`** | **156 - 4 = 152** |

$$\text{实际长度} = (\text{lengthFieldOffset + lengthFieldLength 读出的值}) + \text{lengthAdjustment}$$

> [!warning] 易错点（对应本篇第 20 章"易错点"）
> **`initialBytesToStrip` 不设置时默认为 0 ⇒ decode 结果会把 length 字段当作消息内容一起解析，不会跳过它。**
> 即**最简单的三参数构造器会把 `initialBytesToStrip` 默认为 0**，导致该错误。

### 6 常用"二次"编解码方式

> [!tip] 本章定位
> 一次解码（解决粘包/半包）→ 二次解码（字节 → 对象）。

#### 6.1 为什么需要"二次"编解码

1. **除了使用内置的 Netty 编解码器作为一次解码器外，还需要一层作为二次解码器。**
   - **一次解码器用于解决粘包和半包问题**；
   - **二次解码器可以将字节快速映射为对象，方便使用**；
   - **反之，编码器将对象快速映射为字节。**
2. **继承结构**（原文标注，未抽取图/正文）。
3. **是不是合二为一？不建议。**

> [!warning] 语料缺失
> 「继承结构」图与「不建议合二为一」的理由原文**未给出正文**。

#### 6.2 选择编解码方式的要点

##### 6.2.1 空间大小

- **在做测试的时候需要比较不同数据大小情况，因为不同数据大小情况下，编解码所占空间对比可能完全不一样。**

##### 6.2.2 编解码速度

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

##### 6.2.3 可读性

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

##### 6.2.4 多语言

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

#### 6.3 Google Protobuf 简介和使用

**使用三步**

1. **定义 `proto` 文件**
2. **通过命令行生成代码**
3. **使用代码**

> [!warning] 语料缺失
> 具体 `proto` 内容、命令行与代码**未随文本抽取**。

### 7 Netty 对常用编解码的支持

1. **有如下这些类型编解码器**（原文标注列表，**未抽取**）。
2. **比如模拟的 JDK 序列化方式的编解码器，它比 JDK 序列化的优势是进行了压缩。**
   - **可以看到 `encoder` 方法里使用的 `CompactObjectOutputStream`，它和普通的 JDK 的 `ObjectOutputStream` 不同，是经过压缩的。**

#### 7.1 Netty 支持 protobuf 编解码的例子

**1、pipeline 中的行号含义（原文给出，核心考点）**

> **42 到 48 行就是关于 protobuf 的编解码**：
> - **42 行：一次解码器解码后得到一个 `ByteBuf`**；
> - **43 行：二次解码器得到一个用户对象**；
> - **然后由 48 行的 handler 处理业务逻辑**；
> - **最后，通过 45 行再次一次编码，46 行二次编码，处理粘包、半包问题。**

> [!warning] 原文表述存疑（照实标注）
> 上面的顺序（"45 行一次编码，46 行二次编码"）与出站方向的实际顺序相反 —— **出站时应该是"二次编码（对象→字节）在前、一次编码（加长度字段）在后"**。原文此处行号与描述对应关系可能存在笔误/顺序颠倒，按原文如实记录，不替它圆过去。

**2、`ProtobufVarint32FrameDecoder`**

```
io.netty.handler.codec.protobuf.ProtobufVarint32FrameDecoder
```

- **它是一种类似"固定长度字段存储消息长度"的解码器，但区别是它不是用固定长度字段存储消息长度的，而是一个变量**；
- **当消息长度小的时候，使用的长度字段的字节就少，节约空间。**

**3、`ProtobufVarint32LengthFieldPrepender` 编码器**

```
io.netty.handler.codec.protobuf.ProtobufVarint32LengthFieldPrepender
```

- **该方法就是生成长度字段，它根据不同的消息长度返回不同字节数量去表示长度字段。**

> [!note] 关键结论
> **Varint32 = 变长长度字段**（小消息用 1 字节、大消息用更多字节）⇒ 相比固定长度字段**省空间**，这正是 **Protobuf** 的编码哲学。

### 8 Keepalive 与 Idle 监测

#### 8.1 为什么需要 keepalive

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

#### 8.2 怎么设计 keepalive

**三个核心参数（必背数字）**

> **当启用（默认关闭）keepalive 时，TCP 在连接没有数据通过的 `7200 秒`（2 小时）后发送 keepalive 消息，一共发 `9` 次，每次间隔 `75` 秒。如果没有响应，则连接失效。**
> **上述总的耗时为 `2 小时 11 分钟`。**

$$7200 + 9 \times 75 = 7875\ \text{秒} = 2\ \text{小时}\ 11\ \text{分}\ 15\ \text{秒}$$

| 参数 | 值 |
|---|---|
| 空闲多久开始探测 | **7200 秒**（2 小时） |
| 探测次数 | **9 次** |
| 探测间隔 | **75 秒** |
| 总耗时 | **约 2 小时 11 分钟** |
| 默认状态 | **默认关闭** |

#### 8.3 为什么需要应用层 Keepalive

- **HTTP 的 keepalive 和 TCP 或应用层 KeepAlive 不一样。**

> [!warning] 语料缺失
> 原文只有这一句，**未展开三者差异**。

#### 8.4 Idle 检测是什么

1. **Idle 检测相当于在发送 keepalive 之前检测 Idle 的时间**；
2. **它只负责诊断**，**诊断后做出不同的行为**，**决定 Idle 检测的最终用途**。

> [!note] 关键结论
> **Idle 检测 ≠ keepalive**：Idle 只"发现并报告"（诊断），**具体做什么（发心跳 / 断连接 / 报警）由业务决定**。

#### 8.5 如何在 Netty 中开启 TCP Keepalive 和 Idle 检测

- **开启 Idle 检测**（原文标注，**未给出代码**；具体用法见第 28 章"实现空闲监测"与本笔记 9.2）。

> [!warning] 语料缺失
> TCP keepalive 的开启方式原文**未给出**，只标注了「开启 Idle 检测」。

### 9 KeepAlive 与 Idle 源码解析

#### 9.1 KeepAlive 源码

**1、两种方式设置 keepAlive**

| 方式 | 入口 |
|---|---|
| ① **`io.netty.bootstrap.ServerBootstrap#childOption`** | **`childOptions` 表示和客户端连接的 `SocketChannel`** |
| ② **在读取 channel 数据的方法里设置 `ChannelOption`** | **`io.netty.bootstrap.ServerBootstrap.ServerBootstrapAcceptor#channelRead`** |

**调用链（原文给出）**

```
ServerBootstrap#childOption
  → ServerBootstrapAcceptor#channelRead
    → io.netty.channel.ChannelConfig#setOption（抽象类）
      → io.netty.channel.socket.nio.NioSocketChannel（子类实现）
```

- **如果是 `NioChannelOption`（即在使用 `childOption` 的时候设置的 `ChannelOption` 类型），则调用 `io.netty.channel.socket.nio.NioChannelOption#setOption` —— 调用 JDK 的方法去设置 `setOption`。**
- **如果在使用 `childOption` 时设置的 `ChannelOption` 类型不是 `NioChannelOption` 而是普通 `ChannelOption`，则调用 `super.setOption(option, value)`。**

#### 9.2 Idle 检测源码

- **相关代码在 `IdleStateHandler`。**
- **有内部类 `ReaderIdleTimeoutTask` 和 `WriterIdleTimeoutTask`，分别处理读 idle 和写 idle。**

**`ReaderIdleTimeoutTask`**

> **`nextDelay <= 0` 表示已经超时发生了 Idle，此时给 channel 发送一个事件（504 行）表明发生了 `READ_IDLE`。**
> **否则重新 `new` 一个 `ScheduledFuture` 对象去计算下次 Idle。**

**`WriterIdleTimeoutTask`**

- **与 `ReaderIdleTimeoutTask` 逻辑基本类似。**
- **但区别是 534 行**，该方法的含义是：
  - **对于 `ReadTimeoutHandler` 表示是否发生读 timeout**；
  - **但是 `WriteTimeoutHandler` 是表示是否完成写。**

> [!warning] 易错点
> 读/写两个 Idle 任务的语义**不对称**：**读 idle = "多久没读到数据"**（`READ_IDLE` 事件）；**写 idle = "写操作是否在时限内完成"**（`WriteTimeoutHandler` 判的是"是否完成写"）。两者不要混为一谈。

### 10 Netty 的锁

> [!tip] 本章定位
> Netty 并发设计的五条原则：**减少粒度、减少空间占用、提高并发性、因需而变、能不用则不用**。

#### 10.1 同步问题的核心三要素

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

#### 10.2 锁的分类

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

#### 10.3 Netty - 在意锁的对象和范围 → 减少粒度

> **可以看到没有在方法级别使用锁，而是代码块级别。**

#### 10.4 Netty 注意锁的对象本身大小 → 减少空间占用

**为什么使用两个复杂的类去实现而不是直接使用 `AtomicLong`？**

> **`AtomicLong` 包含对象头信息，占用额外空间，一共 `32` 字节；而 `volatile long` 只占用 `8` 字节，因此可以节约 `24` 字节。**
> **因此它使用 `volatile` primary type + `static` `Atomic*FieldUpdater` 去代替 `AtomicLong` 等原子类型，并且 `FieldUpdater` 是 `static` 的变量，这样才能减少空间大小，否则又会每次创建新对象。**

| 方案 | 占用 |
|---|---|
| **`AtomicLong`** | **32 字节**（含对象头） |
| **`volatile long` + static AtomicLongFieldUpdater** | **8 字节** |
| **节省** | **24 字节** |

#### 10.5 Netty 注意锁的速度 → 提高并发性

1. **通过判断 JDK 版本使用不同实现的原子类。**
2. **看到 `LongAddrCounter()` 的实现，有该注解 `SuppressJava6Requirement`，表示只有 JDK 版本 >= Java 7 才会编译。**
3. **通过 pom 插件去控制是否编译。**

#### 10.6 Netty 根据不同场景选择不同的并发包 → 因需而变

1. **JDK 中的 `LinkedBlockingQueue` 是 MPMC 模式，表示多生产者多消费者；而 Netty 中使用的是 jctools 的 MPSC 模式的队列，表示多生产者单消费者 —— 因为这对应 NIO 模式。**

| 队列 | 模式 | 含义 |
|---|---|---|
| JDK `LinkedBlockingQueue` | **MPMC** | **多生产者多消费者** |
| Netty（jctools） | **MPSC** | **多生产者单消费者** |

#### 10.7 Netty 衡量锁的价值 → 能不用则不用

> **Netty 的所有事件都是"局部串行、但是整体并行"的方式。**

> [!note] 关键结论（本篇最重要的一句话之一）
> **局部串行 + 整体并行 = 无锁**：单个 Channel 上的事件**串行**执行（所以 Channel 内部无需同步），不同 Channel/EventLoop 之间**并行**（所以整体吞吐高）。这与 [[Netty In Action]] 3.2「一个指定通道的所有 I/O 始终由同一个线程执行 ⇒ 不需要同步」完全对应。

### 11 Netty 如何玩转内存使用

#### 11.1 内存使用技巧 – 减少对象本身大小

> **下面这个例子 Netty 把包装类型换成基本类型，然后使用成员变量而不是实例变量进行更新。**

#### 11.2 内存使用技巧 – 对内存分配进行预估

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

#### 11.3 内存使用技巧 – Zero-Copy

> [!warning] 语料缺失
> 原文只有标题，**无正文**。（可参见 [[Netty In Action]] 4.3.1：**"zero-file-copy" 不把数据先复制到 JVM 堆栈，而是直接从内核空间操作**。）

#### 11.4 内存使用技巧 – 堆外内存

> [!warning] 语料缺失
> 原文只有标题，**无正文**。（可参见 [[chapter5_2]]：**`DirectBuffer` 直接在物理内存分配、不占用堆**；以及本篇 13.2 的 `ALLOCATOR` 默认"池化、堆外"。）

#### 11.5 内存使用技巧 – 内存池

> **Apache commons pool 局部共享，互相争用比较明显。因此 Netty 自己实现新的内存池。**

### 12 Netty 代码编译与总览

#### 12.1 Netty 核心包

> **黄色是工具类，绿色是作为传输逻辑的实现（根据不同协调），蓝色部分是针对不同协议的编解码以及 handler。**

> [!warning] 语料缺失
> 分包图未抽取，只有这句颜色说明。

### 13 源码启动服务

#### 13.1 主线

> **Our thread 就是写在 main 方法里的线程；注册之后的内容都放在另一个线程 —— boss thread。**

#### 13.2 源码

**1、在 `EchoServer` 中加入断点。**

**2、并在 `NioEventLoop` 的如下方法加入断点** —— **`NioEventLoop` 是在创建 `NioEventLoopGroup` 中创建的；该断点处的代码是创建了一个 selector。**

**3、之后代码会到 `EchoServer` 的如下位置** —— **深入到 `bind` 方法内部会到 `AbstractBootstrap.java` 的 `doBind` 方法**：

- **251 行是创建 channel 并注册，返回值是一个 `ChannelFuture`，表示是一个异步 task。**
- **257 行 `if` 表示 register 的 future 已经完成，则执行 `doBind0()`。**
- **`else` 表示如果 register 的 future 没有完成，则把 279 行的 `doBind0` 操作封装到 future 的 list 里面，等待 register 的完成。**

**4、在 `AbstractBootstrap.initAndRegister` 中**

- **使用泛型 + 反射创建 NIO Server Socket。**
- **在 `init` 方法中，会初始化 `channelOption` 以及属性，然后构建一个 pipeline；然后初始化 `SocketChannel` 即 child。**
- **之后 `ChannelInitializer` 是一个一次性用于初始化的 handler，它负责添加 `ServerBootstrapAcceptor` 这个 handler，它负责对连接初始化。**

**5、回到 `AbstractBootstrap.initAndRegister`。**

> [!warning] 语料缺失
> 第 5 步之后**无正文**；具体行号对应的代码未抽取。

#### 13.3 总结

> **创建 selector，创建 `ServerSocketChannel`，再把创建的 `ServerSocketChannel` 绑定到 selector 上，然后再 `bind`，这样就 active 了，然后再注册 `OP_ACCEPT`，做好连接准备。**

**启动主线（4 步）**

1. 创建 `selector`
2. 创建 `ServerSocketChannel`
3. 把 `ServerSocketChannel` 绑定到 `selector` 上，然后 `bind` ⇒ active
4. 再注册 **`OP_ACCEPT`**，做好连接准备

### 14 编写网络应用程序的基本步骤

1. **如果选择 TCP 协议，要考虑粘包/半包处理。**
2. **上线前步骤**（原文标注，**未给出具体内容**）。

> [!warning] 语料缺失
> 「上线前步骤」**无正文**。

### 15 案例介绍

> [!tip] 本章定位
> 全篇的贯穿案例：**实现一个包含 Server 和 Client 的"点餐"功能**。

#### 15.1 案例与数据结构

1. **案例：实现一个包含 Server 和 Client 的点餐功能。**
2. **数据结构：**

| 字段 | 含义 |
|---|---|
| **`opCode`** | **操作码**；针对该案例有 **`operation`、`order`、`keepalive`** 三种 |
| **`streamId`** | **可以理解为 messageId，唯一的 id** |
| **`length`** | **由于使用 TCP/IP 协议传输，使用 `length` 表示整个消息的长度，去处理粘包/半包** |
| **`Frame`** | **就是整个消息（header + body）** |

**最后一行是协议的 header 设置。**

- **`MessageBody` 有两种：`Operation` 和 `OperationResult`。**

#### 15.2 源码结构

| 组件 | 说明 |
|---|---|
| **Common 的数据结构** | `MessageBody` 有两种：`Operation` 和 `OperationResult` |
| **`MessageHeader`** | 消息头 |
| **`OperationType`** | **用于定义 `opCode` 类型，构造函数有 3 个参数：`opCode` 以及对应的 `operation class` 和 `operationResult class`** |
| **`Message` 对象** | **`MessageBody` 是泛型。`encode()` 方法就是按照传输结构来编码**。**解码器通过 `opCode` 找出具体的 message body 的类，然后反编译** |
| **`RequestMessage` / `ResponseMessage`** | **对 `Message` 对象进行封装** |
| **三种 `Operation` 实现** | （未展开） |

> [!warning] 语料缺失
> 具体类代码未抽取；"三种 Operation 实现"未展开。

### 16 实现服务器端编码

1. **新增包。**
2. **第一个 codec 是为了处理粘包/半包问题的解码器** —— **继承 `LengthFieldBasedFrameDecoder`。**
3. **第二个 codec 是创建一个二次解码器，用于处理 `RequestMessage`** —— **继承自 `MessageToMessageDecoder`，泛型为 Netty 的 `ByteBuf` 而不是 JDK 的。**
   - **调用 `RequestMessage` 的超类的 `decode` 方法将 `ByteBuf` 转换为 `RequestMessage` 对象**；
   - **需要加入到 `out` 中传递出去。**
4. **codec 这种处理并没有做任何处理只是转化，因此需要 handler 类去对 message 处理。**
   - **新建包，这里先考虑 inbound message**；
   - **继承自 `SimpleChannelInboundHandler`，其泛型为 `RequestMessage`**；
   - **13-14 行：获取 `RequestMessage` 的 `messageBody` 以及 `operationResult`**；
   - **16-18 行：构造需要返回的 `ResponseMessage`，其 header 等于 `requestMessage` 的 header**；
   - **20 行：使用 `ctx.writeAndFlush` 发送 `ResponseMessage`。**
5. **发送回去的 `ResponseMessage` 需要使用 Encoder 去编码** —— **处理粘包/半包类继承 `LengthFieldPrepender`。**

> [!note] 关键结论：一次/二次编解码的落地形态
> **入站**：`LengthFieldBasedFrameDecoder`（一次，切帧）→ `MessageToMessageDecoder<ByteBuf>`（二次，字节→`RequestMessage`）→ 业务 handler。
> **出站**：业务 handler `writeAndFlush` 出 `ResponseMessage` → 二次编码器（对象→字节）→ `LengthFieldPrepender`（一次，加长度字段）。

### 17 实现一个服务端

- **由于是服务端，因此 19 行先创建一个 `ServerBootstrap`。**
- **然后 20 行设置 I/O 模式，由于是 Server，因此使用 `NioServerSocketChannel.class`。**
- **第 21 行设置 Reactor 的方式，为 `NioEventLoopGroup()`。**
- **之后通过 `childHandler` 加入上一章创建的编码解码器（23-32 行）**。

> **`childHandler` 的目的是添加 handler，用来监听已经连接的客户端的 Channel 的动作和状态，这个方法只是服务端特有。**
> **而 `handler` 方法是服务端客户端都有，用于监听 Bootstrap 的动作。**

- **最后绑定端口启动。**
- **`sync()` 是阻塞起来；如果 38 行失败，则会在 39 行 `closeFuture()`。**

> [!note] 关键结论：`childHandler` vs `handler`
> | 方法 | 适用 | 作用对象 |
> |---|---|---|
> | **`childHandler`** | **仅服务端** | **已连接的客户端 Channel**（子连接） |
> | **`handler`** | **服务端 + 客户端都有** | **Bootstrap 自身 / 服务端监听 Channel** |

### 18 实现客户端

**1、客户端编解码器**

- **客户端的起点是发送请求，因此先从 `ProtocolEncoder` 开始**；
- **再到 `FrameEncoder` 用于处理粘包/半包**；
- **然后是对服务端的响应做解码**；
- **`FrameDecoder` 用于处理粘包/半包。**

**2、整个流程**

```
请求：ProtocolEncoder → FrameEncoder → server
响应：server → FrameDecoder → ProtocolDecoder
```

> [!warning] 原文笔误
> 原文流程写作「请求是从 **ProtocolEncoderFrameEcoderserver**」「响应 server->**FrameDecoer**->ProtocolDecoder」—— 缺分隔符、`Ecoderserver`/`FrameDecoer` 拼写不全。按语义应为上面的两条链。

**3、创建 `Bootstrap`**

- **设置 I/O 模式，由于是 Client，因此使用 `NioSocketChannel.class`**；
- **第 25 行设置 Reactor 的方式，为 `NioEventLoopGroup()`**；
- **之后使用 `handler` 方法加入编解码器**；
- **最后通过 `bootstrap.connect` 方法连接服务端**。

**4、下面的代码用于发送请求给服务端**

- **需要加入 `channelFuture.sync()`，用于等待客户端真正连接上服务端** —— **因为 `connect` 方法是异步的，因此 `connect` 后直接发送时可能还没连接到服务端。**

> [!warning] 易错点（高频）
> **`connect()` 是异步的**：不加 `sync()` 就拿 channel 写数据，很可能"还没连上就发包"而报错。正确姿势：`ChannelFuture f = b.connect().sync();` 之后再写。

### 19 引入响应分发完善客户端

**1、上述客户端只是发送信息，并没有解析响应。一般解析响应有两种方式：**

> **第一种方式需要等待每个响应完成再发送下面的请求，而第二种不需要 —— 通过给信息传输结构加上唯一的 id（stream id）。**

**2、核心机制**

- **设置 id 到 future 的 map**；
- **在 request 的创建处（创建 future 的同时）把 id 和 future 的关系增加到这个 table 里**；
- **之后通过 `future.get()` 阻塞等待结果**；
- **当响应到来时，即可通过同样的 id 找到对应的 future 拿到结果。**

**3、源码解析（5 步）**

| 步骤 | 内容 |
|---|---|
| ① | **创建一个自定义 Future，继承自 Netty 的 `DefaultPromise`** |
| ② | **创建 map** |
| ③ | **创建一个 handler，将请求处理的结果对应到 map** |
| ④ | **在客户端构建时把该 handler 加入 pipeline 中** |
| ⑤ | **发送消息时（55-62 行）去构建 `OperationResultFuture` 和对应的 id，并将其加入到 map 中；发送完成后通过 `get()` 方法阻塞获取响应结果** |

> [!note] 关键结论
> 这是 RPC 客户端的**标准"请求-响应关联"做法**：**`streamId` 作为关联键 + `Map<id, Promise>` + 响应时 `setSuccess` 唤醒阻塞的 `get()`**。[[Netty In Action]] 1.2.2 说「Netty 的 Future 有时需要间隔检查是否完成、有点丑陋」，而这里正是用 **Future + 回调（`DefaultPromise` 可加 listener）** 规避轮询。

### 20 Netty 编码易错点解析

> [!tip] 本章定位
> 六条实战易错点，每条都是真实事故级别。

#### 20.1 `LengthFieldBasedFrameDecoder` 中 `initialBytesToStrip` 未设置

1. **`super` 的最后一个参数即是 `initialBytesToStrip`。**
2. **如果没有设置它，decode 结果是会将 length 字段作为消息内容解析而不会跳过它** —— **`initialBytesToStrip` 就是指明跳过多少字节的 length 字段。**
3. **因此如果 `super` 选择的是最简单的构造器（只有前三个参数），那么也会出现该错误，因为最简单构造器将 `initialBytesToStrip` 默认为 0。**

#### 20.2 ChannelHandler 顺序不正确

- **下面是正确的调用顺序**（原文标注图，**未抽取**）。
- **可以把上面的调用链排成 V 字型**：

> **业务处理 handler 永远都在最下面（V 的底部）；V 字左边是处理请求的 `OrderFrameDecoder` 和 `OrderProtocolDecoder`；右边都是处理响应的 `OrderFrameEncoder` 和 `OrderProtocolEncoder`。**

```
入站：OrderFrameDecoder → OrderProtocolDecoder →  业务Handler
出站：业务Handler → OrderProtocolEncoder → OrderFrameEncoder
```

> [!note] 关键结论
> Handler 顺序口诀：**一次解码 → 二次解码 → 业务**（入站，从 head 往尾）；**业务 → 二次编码 → 一次编码**（出站，反向）。顺序错了就会拿到"带长度字段的脏数据"或"没切帧的原始字节流"。

#### 20.3 ChannelHandler 的共享

1. **39 行的 handler 就是可以共享的，否则每个 `SocketChannel` 都会浪费空间，但是不会出现并发问题。**
2. **如果不可以共享却共享了，就会有并发问题。**

> [!warning] 易错点
> 共享的前提是 **handler 无状态**。有状态 handler 加 `@Sharable` 共享 ⇒ **并发问题**（见第 24 章注解）。

#### 20.4 分配 ByteBuf 时使用错误的方式

1. **分配器应直接使用 `ChannelHandlerContext.alloc().buffer()`，而不是 `ByteBufAllocator.DEFAULT` 等。**

> **因为 `ChannelHandlerContext.alloc()` 就是指在创建 `ServerBootstrap` 启动时指定的 `ByteBuf` 的实现方式；`ServerBootstrap` 改变其实现，那么这里也可以同时改变；如果使用 `ByteBufAllocator.DEFAULT` 就不行了。**

#### 20.5 没有释放 ByteBuf

1. **对于业务类处理的 Handler，它继承了 `SimpleChannelInboundHandler`，它可以帮助自动释放 `ByteBuf`。**
2. **`SimpleChannelInboundHandler#channelRead` —— 在 `finally` 中释放。**

> [!warning] 易错点
> 未继承 `SimpleChannelInboundHandler` 的 handler（如普通 `ChannelInboundHandlerAdapter`）**必须手工 `ReferenceCountUtil.release(msg)` 或 `ByteBuf.release()`**，否则**堆外内存泄漏**。参见 [[Netty In Action]] 2.4.2 的释放责任对比。

#### 20.6 使用 `ChannelHandlerContext.write` 写数据

> **`write` 方法只是将信息加到队列，并不是直接发送出去。正确的方式是使用 `writeAndFlush`。**

### 21 调优参数：调整 system 基础参数

#### 21.1 Linux 系统参数

> [!warning] 语料缺失
> 原文只有标题，**无正文**。

#### 21.2 Netty 支持的系统参数

**1、`SocketChannel` 的参数**

- **前两个参数基本不用调整，Linux 会动态调整。**
- **后面的参数都需要开启，默认关闭。**

**2、`ServerSocketChannel` 的参数**

> [!warning] 语料缺失
> 具体参数名与取值**未随文本抽取**。

#### 21.3 权衡 Netty 核心参数

> [!warning] 语料缺失
> 此处 `<<<H2|权衡Netty核心参数>>>` 下**无正文**（内容与下一章 H1 重复，下一章才有正文）。

### 22 权衡 Netty 核心参数

> [!tip] 本章定位
> 区分**系统参数（SO_ 开头）**与 **Netty 自身参数（非 SO_ 开头）**，并逐条解释 `SO_REUSEADDR`、`SO_LINGER`、`ALLOW_HALF_CLOSURE`。

**1、在设置 `ChannelOption` 时，`SO` 开头的参数都是系统参数，非 `SO` 开头的参数都是 Netty 自身参数。**

**2、ChannelOption 非系统参数**

| 参数 | 说明 |
|---|---|
| **① `WRITE_BUFFER_WATER_MARK`** | **由于写数据时是先写入缓存，如果超过该参数设置值，则写入到缓存会失败，间接防止写数据 OOM。这个是 channel 级别的参数设置，即连接级别的设置，因此默认值比较小** |
| **② `ALLOCATOR`** | **`ByteBuf` 分配器的设置，默认使用 `DEFAULT`，代表池化、堆外的分配器** |

**3、系统参数**

- **`io.netty.native.workdir` / `io.netty.tmpdir`：用于设置临时目录，该目录是为了存放从 jar 中解压的 native 库。**
- **如下参数是通过方法调用设置：**

> **`workgroup.setIoRatio` 是设置处理 I/O 和业务线程的比率 —— 由于都使用 `NioEventLoopGroup` 来设置 I/O 和业务线程，因此需要设置该比率。**

> [!warning] 原文编号重复
> 本章中"3、"出现了两次（一次是系统参数 `io.netty.native.workdir`，一次是 `SO_REUSEADDR`），属原文编号错误，照实保留。

**`SO_REUSEADDR`（含 TIME_WAIT 原理，核心考点）**

- ① **由于 TCP 关闭时的握手协议，在左边 TIME-WAIT 开始的时候，会等待对方通道关闭的消息 `FIN` 到达并且发送 `ACK` 回去，然后进入 `TIME_WAIT` 状态。**
- ② **为什么需要这个状态？** **这个状态是等待对方接收到 `ACK`，因为如果 `ACK` 包丢失，对方会重新发送 `FIN`，这时有这个状态就会重新接收到 `FIN` 并重新发送 `ACK`；否则如果直接 `CLOSE` 了的话，会导致这个 `FIN` 发送到新的连接上。**
- ③ **默认 `TIME_WAIT` 时间是 `60s`，该参数可以缩短该时间为最短 `1s`（协议认为的安全时间）；如果网络环境比较好，可以设置为 `1s`，否则根据环境设置。**

| 项 | 值 |
|---|---|
| 默认 `TIME_WAIT` | **60 秒** |
| 可缩短至 | **最短 1 秒**（协议认为的安全时间） |

**`SO_LINGER`**

- ① **TCP 的三次握手协议，在第一次发送完数据并发送 `FIN` 后，应用层会 `close` 并返回，后面的握手是通过系统异步完成。这种方式不是很完美的关闭；通过 `SO_LINGER` 可以优化为在收到对方 `ACK` 已经收到的情况下，再在应用层 `close` 并返回，这种可靠性更高。**
- ② **但实际应用中，并不会开启该参数，大部分情况下前面那种方式就可以了。**

> [!warning] 原文表述存疑（照实标注）
> 原文此处写的是「**TCP 的三次握手协议**」—— `FIN`/`ACK` 的关闭过程属于**四次挥手**，而非三次握手。属原文术语误用，不做改正性改写。

**`ALLOW_HALF_CLOSURE`**

- **传统 TCP 关闭是双向关闭，但是这个参数可以进行单向关闭。**
- **右边的图即 client 端关闭了向 server 发送数据的通道，但是 server 仍然可以向 client 端发送数据，并且 client 端也可以收到数据。**

### 23 Netty 可视化诊断

1. **首先创建 `MessageHandler`，继承自 `ChannelDuplexHandler`（即支持输入也支持输出）。**
2. **成员变量记录连接数，在创建连接（`channelActive`）和释放连接（`channelInactive`）时增加和减少。**
3. **使用如下 jar 进行可视化输出**（jar 名未抽取）。
4. **在上述统计 `messageHandler` 里使用这个 jar 的 `MetricRegistry`，将统计值注册到该 `MetricRegistry`：**
   - **第一种：使用 console 按周期打印；**
   - **另一种：使用 **JMX**。**
5. **由于该 handler 可以共享，因此加入注解。**
6. **加入到 pipeline 中；因为可以共享，在外部创建实例。**
7. **启动 server 和 2 个 client，可以看到 console 的打印如下**（输出未抽取）。
8. **对于 JMX，打开 JDK 的 `jmc.exe`。**
9. **Netty 中可统计的数据**（列表未抽取）。

> [!warning] 语料缺失
> 第 3 步的 jar 名、第 7 步输出、第 9 步统计项清单**均未抽取**。

### 24 Netty 内存泄漏诊断

1. **忘记调用 `ctx.alloc().buffer()` 的 `release` 方法**（典型泄漏源）。
2. **检测思路**（原文标注，**未展开**）。
3. **内存检测配置**

| 级别 | 说明 |
|---|---|
| **`PARANOID`（最高级别）** | **会对所有样本进行检测** |
| **`SIMPLE`（默认）** | **只会对采样的样本进行检测** |

- **上线前使用 `PARANOID`，上线后恢复 `SIMPLE`，保证内存检测不占用太多资源。**
- **只有 GC 后，才可能检测到。**
- **必须将 log4j 日志级别设置为 `ERROR`，才能看到错误日志。**

> [!warning] 易错点（三条硬约束）
> 1. 泄漏检测**依赖 GC** —— 没 GC 就检测不到。
> 2. **日志级别必须是 `ERROR`** 才能看到泄漏报告（默认 INFO/WARN 会漏掉）。
> 3. **`PARANOID` 只用于上线前**，线上用 `SIMPLE`，否则检测本身开销过大。

### 25 Netty 注解

**1、`@Sharable` 与 `@Skip`**

- **`@Sharable` 表示 handler 是可共享的**：**如果有该注解，不同的客户端 channel 连接进来可以使用同一个 handler 实例，否则不能使用**。
- **如果 handler 某个方法标记为 `@Skip`，那么该 handler 就会被跳过执行。**

**2、JDK6 编译支持**

- **当需要通过 JDK6 去编译 Netty 源码时，maven 插件扫描该注解会将 Netty 中 JDK6 以上的功能排除掉。**
- **Maven 配置：**
  - **`process-classes` 表示是在编译后执行 check；**
  - **`<annotation>` 标签表示使用了 `io.netty.util.internal.SuppressJava6Requirement` 的注解的类就不会参与编译。**

**3、`availableProcessors` 的坑（Docker 场景，核心考点）**

- **当使用 docker 时，用 `Runtime.getRuntime().availableProcessors()` 这个方法获取 CPU 就不准确，因此需要使用配置参数 `io.netty.availableProcessors` 配置 CPU 核数。**
- **但是假如有人仍然使用 `Runtime.getRuntime().availableProcessors()`，就会有隐蔽的错误，因此需要使用一个 maven 插件扫描含有 `availableProcessors` 这样的代码；但是插件也会被 Netty 正确的 `availableProcessors`（如下）扫描出来。因此，使用该注解对 Netty 的 `availableProcessors` 禁用扫描。**
- **其中 `signatures.txt` 如下，表示不要用前者而是后者。**
- **假设把上述代码的 `@SuppressForbidden` 注解去掉，那么就会根据 `signatures.txt` 定义的内容产生警告信息。**

> [!note] 关键结论
> **容器化部署必须显式设置 `-Dio.netty.availableProcessors=<核数>`**，否则 Netty 按宿主机核数创建 EventLoop 线程，造成**线程数远超实际配额**。

### 26 优化 Netty 线程模型

- **使用 `NioEventLoopGroup`；**
- **不再与 `NioEventLoopGroup` 共享线程，使用独立线程池。**

**例子（I/O 密集型模拟）**

- **假设 `OrderServerProcessHandler()` 处理耗时。**
- **为了将所有 connection 共享一个线程池，将线程池创建放在加入 pipeline 外面，然后再在 `addLast` 中使用该线程池。**
- **当有多个客户端连接发送时：**
  - **如果不使用独立的线程池，而使用 `NioEventLoopGroup`，则 Server 的处理速度明显变慢 —— 因为 `NioEventLoopGroup` 使用同一个线程处理不同客户端的连接。**

```java
// 示意（按原文描述还原的写法）
EventExecutorGroup bizGroup = new DefaultEventExecutorGroup(16);   // 在 pipeline 外创建，被所有连接共享
ch.pipeline().addLast(bizGroup, new OrderServerProcessHandler());   // addLast 时指定该线程池
```

> [!warning] 易错点
> 把耗时业务留在 `NioEventLoopGroup` 里 ⇒ **一个 EventLoop 被多个 Channel 共享（章节 1.3.3）** ⇒ **一个耗时 handler 会拖慢同 EventLoop 上的所有连接**。解法就是 **`addLast(EventExecutorGroup, handler)` 把 handler 挪到独立业务线程池**。

### 27 吞吐量与延迟

**1、朴素写法的代价**

> **这种写的方式是每次都直接刷新缓存并发送，这样吞吐量不高，因为每次刷新缓存消耗性能。可以缓存一部分数据再刷新。**

**2、改进方式一**

- **一个读事件可能连续调用 `channelRead` 好多次，这样每次都写入缓存；在读结束时，回调 `channelReadComplete` 才进行刷新缓存。**
- **这种方式的缺点：对异步处理（即业务线程使用独立线程池的情况）无法正确处理。**

**3、改进方式二（推荐）**

> **使用 Netty 自带的 `FlushConsolidationHandler` 可以处理上述问题：**
> - **它可以通过参数 `explicitFlushAfterFlushes` 设置每连续读多少次进行一次 flush；**
> - **也可以通过 `consolidateWhenNoReadInProgress` 设置为 `true` 来处理异步业务线程。**

| 方案 | 机制 | 局限 |
|---|---|---|
| 每次 `writeAndFlush` | 立即刷 | **吞吐量低**（每次 flush 都是系统调用） |
| `channelRead` 攒 + `channelReadComplete` 刷 | 读事件结束时统一刷 | **异步业务线程场景无法正确处理** |
| **`FlushConsolidationHandler`** | **`explicitFlushAfterFlushes`（每 N 次读 flush 一次）+ `consolidateWhenNoReadInProgress`（异步场景）** | **推荐** |

### 28 设置高水位线

1. **经常发生 OOM 的类**（原文标注，**未列出**）。
2. **对应策略**（原文标注，**未展开**）。
3. **在业务逻辑类中，需要写数据前，使用 `channel.isWritable()` 判断是否可写（即判断是否已经超过高水位线）；如果超过，就不写并且存放到别的地方，以后重新发送。**

> [!note] 关键结论（背下来）
> **`channel.isWritable()` 由 `WRITE_BUFFER_WATER_MARK` 控制**（见第 22 章）。**写之前先判可写，不可写就暂存** —— 这是防止"发送速度 > 对端消费速度"导致 OOM 的标准做法。

### 29 实现空闲监测

**1、为 Server 添加 Handler：处理服务器 10s 接受不到 channel 的请求就断掉连接**

- **继承自 `IdleStateHandler`，因为是接受请求，将 `readerIdleTime` 设置为 `10s`；**
- **覆盖它的 `channelIdle` 方法，当 event 是第一次 Idle 事件，则关闭 `ctx`；**
- **添加到 pipeline。**

**2、为 Client 端添加 write Idle check**

- **客户端 5s 不发送数据就发送 keepalive，因此将 `writerIdleTimeSeconds` 设置为 `5`；**
- **上述 handler 会在 idle 时发送事件，`KeepaliveHandler` 就可以捕获，并且用于发送 keepalive 消息，并且它可以设置为 sharable；**
- **修改 pipeline。**
- **由于 keepalive 消息的发送也需要编码，因此需要把 keepalive handler 放到编解码 handler 后面。**

| 端 | 超时设置 | Idle 后的动作 |
|---|---|---|
| **Server** | **`readerIdleTime = 10s`** | **第一次 Idle 事件 ⇒ `ctx.close()` 断连** |
| **Client** | **`writerIdleTimeSeconds = 5`** | **发 keepalive 消息**（`KeepaliveHandler`，可 `@Sharable`） |

> [!warning] 易错点
> **keepalive handler 必须放在编解码 handler 之后**（出站方向：业务 → 编码 → ...），否则它产生的 keepalive 消息**不会被编码**，发出去的是未加长度字段的原始对象。

---

## 篇二 Reactor 以及多路复用（Reactor vs Proactor）

> [!abstract] 本篇主线
> **两种 I/O 多路复用模式的比较**：
> - **Reactor 模式是基于同步 I/O 的**；
> - **Proactor 模式是和异步 I/O 相关的。**

> [!tip] 本篇定位
> 只有两段流程描述，但是把「同步非阻塞」与「真异步」的区别讲得极清楚 —— 对应 Netty 对 NIO（同步）与 AIO（异步）的选择（见篇一 3.2「为什么仅支持 NIO」）。

### 30.1 Reactor 的做法（同步 I/O）

**4 个步骤（原文完整流程，必背）**

1. **某个事件处理者宣称它对某个 socket 上的读事件很感兴趣。**
2. **事件分离器等着这个事件的发生。**
3. **当事件发生了，事件分离器被唤醒，其负责通知先前那个事件处理者。**
4. **事件处理者收到消息，于是去那个 socket 上读数据了。如果需要，它再次宣称对这个 socket 上的读事件感兴趣，一直重复上面的步骤。**

> [!note] 关键结论：为什么 Reactor 是"同步"
> **第 4 步是分水岭**：**事件处理者自己（同步地）去 socket 上把数据读出来**。数据从内核到用户空间的**搬运由应用线程完成**。
> ⇒ 对应篇一 1.3.1 的判断：**Selector「需要通过线程阻塞的方式监听 IO 事件变更……是 Selector 在等待 IO 返回，并且通知客户端去获取数据」—— 通知的是"可以读了"，不是"已经读好了"。**

### 30.2 Proactor 的做法（真正的异步 I/O）

**5 个步骤（原文完整流程，必背）**

1. **事件处理者直接投递一个读操作（当然，操作系统必须支持这个异步操作）。事件处理者只管发这么个请求，根本不关心这个读取过程，它魂牵梦萦的是这个读操作的完成事件。这个处理者很拽，发个命令就不管具体的事情了，只等着别人（系统）帮他搞定的时候给他回个话。**
2. **事件分离器等着这个读事件的完成（比较下与 Reactor 的不同）。**
3. **当事件分离器默默等待读操作完成的事件到来的同时，操作系统已经在一边开始干活了，它从目标读取数据，放入用户提供的缓存区中，最后通知事件分离器，这个事情我干完了。**
4. **事件分离器通知事件处理者：你吩咐的事情搞定了。**
5. **事件处理者这时会发现想要读的数据已经乖乖地放在他提供的缓存区中了，想怎么处理都行了。如果有需要，事件处理者还像之前一样发起另外一个读操作，和上面的步骤一样。**

### 30.3 两者本质差异对比（核心考点）

| 维度 | **Reactor** | **Proactor** |
|---|---|---|
| I/O 类型 | **同步 I/O** | **异步 I/O** |
| 谁等待 | **事件分离器等待"事件发生"**（可读/可写） | **事件分离器等待"读操作完成"** |
| 数据搬运 | **事件处理者自己调 `read` 从 socket 读到缓冲区** | **操作系统把数据读到用户提供的缓冲区后再通知** |
| 通知语义 | 「**你可以读了**」 | 「**数据已经读好了**」 |
| 步骤数 | **4 步** | **5 步** |
| 所需 OS 支持 | 一般（`select`/`epoll` 即可） | **必须支持真正的异步 I/O**（如 Windows IOCP；Linux 原生 AIO 长期不完善） |

> [!warning] 易错点（与篇一呼应）
> 很多人把 **NIO/Selector 当成"异步"**，篇一 1.3.1 已明确否认：**「Selector 实现的并不是真正意义上的异步操作」**。
> **Netty 用 NIO（Reactor）而不是 AIO（Proactor）**，篇一 3.2 给的理由是**阻塞/等待会占用线程、高并发下消耗资源**；此外 AIO 在 Linux 上的实现成熟度和性能收益也是现实制约（**该点原文未展开，不臆断**）。

---

## 复习检查清单

> [!question] 自测（合上讲稿能答出来才算过关）
> 1. 阻塞 I/O 为什么需要"每连接一线程"？NIO 为什么能省线程？
> 2. **Selector 是不是真正的异步？** 原文给出的理由是什么？
> 3. Netty 的四个特点分别是什么？
> 4. `Channel` 负责哪些基本 I/O 操作？它可类比成什么？
> 5. `EventLoop` 与 `Channel` 的对应关系？一个 `EventLoop` 占几个 Thread？`EventLoopGroup` 的作用？用哪两个词概括 `EventLoop`？
> 6. `ChannelHandler` / `ChannelPipeline` / `ChannelHandlerContext` 三者的分工？谁管顺序、谁管交互？
> 7. 为什么客户端"不用等待 IO 事件完成"但 `select()` 本身是阻塞的？
> 8. JDK NIO 的 epoll bug 成因（Linux 2.6 kernel / POLLHUP / POLLERR / 2013 年才修）？Netty 的三步解决之道？
> 9. 为什么 Netty 后来只支持 NIO？为什么 Netty 有多种 NIO 实现？
> 10. 三种 Reactor 版本各自的特征？V2 把哪三个操作交给多线程？V3 在 V2 基础上做了什么？
> 11. 粘包/半包的例子（ABC + DEF 的两种接收情况）？
> 12. 粘包的两个主要原因？半包的两个主要原因？MTU 是什么？
> 13. **粘包/半包的根本原因是什么？UDP 为什么没有这个问题？**
> 14. 推荐的消息边界方案是什么？为什么只有"长度字段"方式需要特殊编码类？
> 15. `ByteToMessageDecoder` 的解码四步流水线？`FixedLengthFrameDecoder` 处理粘包用的是哪个方法、做了什么？
> 16. 两种数据积累器的机制与默认选择？为什么默认内存拷贝而不是组合？
> 17. `LengthFieldBasedFrameDecoder` 的四个参数？`lengthAdjustment` 为 4 / 0 / -4 时长度分别怎么算？
> 18. 为什么需要"二次"编解码？一次和二次各自解决什么？
> 19. `ProtobufVarint32FrameDecoder` 与"固定长度字段"的区别与优势？`ProtobufVarint32LengthFieldPrepender` 做什么？
> 20. TCP keepalive 的三个核心参数与总耗时？默认是开启还是关闭？
> 21. Idle 检测与 keepalive 的区别？`IdleStateHandler` 的两个内部类？读 idle 与写 idle 的语义差异？
> 22. Netty 减少锁空间的做法：`AtomicLong` 多少字节、`volatile long` 多少字节、省多少？为什么 `FieldUpdater` 要 static？
> 23. JDK `LinkedBlockingQueue` 与 Netty（jctools）队列的模式差异（MPMC vs MPSC）？为什么 MPSC 对应 NIO？
> 24. **"局部串行、整体并行"** 是什么意思？为什么它能免锁？
> 25. Netty 为什么自己实现内存池而不用 commons pool？
> 26. 服务端启动源码主线 4 步（创建 selector → 创建 ServerSocketChannel → 绑定 + bind → 注册 OP_ACCEPT）？
> 27. `AbstractBootstrap#doBind` 中 251 行、257 行、279 行分别在做什么？
> 28. `ChannelInitializer` 的一次性特征？它负责添加哪个 handler？
> 29. 案例的协议头字段：`opCode` / `streamId` / `length` 各自作用？`MessageBody` 有哪两种？
> 30. 服务端两个 codec 各继承什么类、解决什么问题？业务 handler 继承什么、泛型是什么？
> 31. `childHandler` 与 `handler` 的区别（哪个是服务端特有）？
> 32. 客户端为什么必须 `channelFuture.sync()` 才能发数据？
> 33. 响应分发的两种解析方式？`streamId` + map + `DefaultPromise` 的关联机制？
> 34. 六条编码易错点分别是什么（`initialBytesToStrip`、handler 顺序的 V 字型、共享、`ctx.alloc()`、ByteBuf 释放、`write` vs `writeAndFlush`）？
> 35. `WRITE_BUFFER_WATER_MARK` 与 `ALLOCATOR` 各自的作用与默认值含义？
> 36. `SO_REUSEADDR` 与 `TIME_WAIT`：为什么要有 TIME_WAIT？默认多久、可缩到多久？
> 37. `SO_LINGER` 优化了什么？实际中开不开？
> 38. `ALLOW_HALF_CLOSURE` 实现了什么？
> 39. 内存泄漏检测的级别（PARANOID / SIMPLE）、默认级别、上线前后怎么选？检测的两个前提（GC、log4j 级别）？
> 40. `@Sharable` 与 `@Skip` 的作用？docker 下 `availableProcessors` 的问题与解决参数？
> 41. 为什么要给业务 handler 配独立线程池？`addLast(EventExecutorGroup, handler)` 的写法与收益？
> 42. 提升吞吐的三种 flush 策略？`FlushConsolidationHandler` 的两个参数？
> 43. 高水位线的应对：写之前判断什么方法？不可写怎么办？
> 44. 空闲监测：Server 的 `readerIdleTime` 与 Client 的 `writerIdleTimeSeconds` 各是多少、各自做什么？keepalive handler 为什么要放在编解码 handler 之后？
> 45. **Reactor 与 Proactor 各基于什么 I/O？两者的步骤差异与"谁搬运数据"的差异？为什么 Reactor 的通知是"可以读了"而 Proactor 是"读好了"？**
> 46. 本篇标注了哪些"原文无正文"的章节（至少说出 5 个）？哪些是原文笔误（`IT_OPS`、"三次握手"描述挥手、行号顺序、`FrameDecoer`）？

## 相关笔记

- [[Netty In Action]]
- [[JavaNIO]]
- **Selector**
- **Channel**
- **EventLoop**
- **ChannelPipeline**
- **ByteBuf**
- **Reactor**
- **Protobuf**
- [[chapter5_1]]
- [[chapter5_2]]
- **JMX**
- **Java并发**
