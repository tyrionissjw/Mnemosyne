---
title: "Netty In Action（第 1 - 4 章）"
source: "701c3f0a692aff4a.txt; a4dad44d4f7ab9f4.txt; 2ecf936d19b378cf.txt; 8ef4aa770a89ac18.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Netty
  - NIO
  - 网络编程
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 16719
---

# Netty In Action（第 1 - 4 章）

> [!abstract] 全文主线
> 《Netty In Action》**前 4 章**的精读笔记，四个成员文件对应四章：
> **第 1 章 介绍**（为什么用 Netty / 功能特性 / 异步设计 / NIO 的问题与 Netty 的解法）→ **第 2 章 入门**（Echo 服务器 + Echo 客户端的完整可运行代码）→ **第 3 章 Netty 核心概念**（**EventLoop** / **Channel** / Bootstrap / **ChannelPipeline** / 编解码器）→ **第 4 章 传输**（切换传输方式 / 传输 API / NIO·OIO·Local·Embedded 四种实现 / 选型）。
>
> 一句话：**Netty 是一个完全基于 NIO 实现的、异步的、事件驱动的 client-server 框架，用 `Bootstrap` 引导、用 `ChannelPipeline` 串起 `ChannelHandler`、用 `EventLoop` 保证单 Channel 单线程无锁，用 `ChannelFuture` + 回调表达异步结果。**

**成员概览（4 个，全部覆盖）**

| 章 | 成员文件 | 字符数 | 核心内容 |
|---|---|---|---|
| 第 1 章 介绍 | `701c3f0a692aff4a.txt` | 1959 | 1.1 / 1.1.2 / 1.2 / 1.2.1 / 1.2.2 / 1.4 / 1.4.1 / 1.4.2 / 1.4.3 |
| 第 2 章 入门 | `a4dad44d4f7ab9f4.txt` | 5406 | 2.2 / 2.3 / 2.3.1 / 2.3.2 / 2.3.3 / 2.4 / 2.4.1 / 2.4.2 |
| 第 3 章 Netty核心概念 | `2ecf936d19b378cf.txt` | 5843 | 3.1 / 3.2 / 3.3 / 3.4 / 3.5 / 3.5.1 / 3.5.2 |
| 第 4 章 传输 | `8ef4aa770a89ac18.txt` | 3511 | 4.1 / 4.2 / 4.3 / 4.3.1 / 4.3.2 / 4.3.3 / 4.3.4 / 4.4 |

> [!note] 全书定位（第 1 章开头）
> 1. **Netty 是一个 NIO client-server（客户端服务器）框架**，可快速开发网络应用（如服务器和客户端协议）。
> 2. Netty 提供了一种**新的方式**开发网络应用 —— 容易使用、有**很强的扩展性**。
> 3. **Netty 提供简单易用的 API，把业务逻辑从网络处理代码中解耦**。
> 4. **Netty 是完全基于 NIO 实现的，所以整个 Netty 都是异步的。**
> 5. **网络应用程序通常需要有较高的可扩展性。**

> [!warning] 语料缺失与原文笔误（照实标注）
> - **1.3 缺失**：第 1 章从 1.2.2 直接跳到 1.4。
> - **2.1 缺失**：第 2 章从开头直接到 2.2。
> - **4.3.4 Embedded transport 只有标题、没有正文**（原文为空），不补写。
> - 第 3 章标题「**道**处理和数据流」应为「**通道**处理和数据流」（原文笔误）。
> - 代码示例中的笔误：`System.out.println(.Write successful.)` / `(.Write error.)` 应为**字符串引号**；`Executors.newChachedThreadPool()` 应为 **`newCachedThreadPool()`**；`future.cause().printStacktrace()` 应为 **`printStackTrace()`**；3.5 中「转发**时间**」应为「转发**事件**」。
> - 第 4 章说 Local 传输「用来在**虚拟机之间**本地通信」「**值**提供 JVM 进程之间的通信」—— 与 4.4 的「**同一个 JVM 内通信**」及 4.3.3「未绑定任何 Socket」口径不一致，见 4.3.3 的 warning。
> - **原文第 1-4 章没有专门讲粘包/拆包章节**，3.5.1 只给出解码器类名；相关机制说明在 3.5.1 中标注为「补充说明」。

---

## 第 1 章 介绍

> [!tip] 本章定位
> 回答三个问题：**Netty 是什么**（异步 NIO 框架）→ **为什么用它**（1.1 抽象层次高 + 1.1.2 五大特性）→ **异步怎么做**（1.2 Callbacks / Futures）→ **NIO 的坑和 Netty 的解法**（1.4）。

### 1.1 为什么使用 Netty？

- **Netty 提供了高层次的抽象来简化 TCP 和 UDP 服务器的编程**，**但你仍然可以使用底层 API**。
- 收益四词：**易于开发、高性能、高稳定性、较强的扩展性**。

### 1.1.2 Netty 的功能非常丰富

Netty 除提供**传输**和**协议**外，在其他各领域都有发展，为开发者提供**一套完整的工具**。五个维度（必背）：

**① Design（设计）**

| 特性 | 说明 |
|---|---|
| 统一的 API | **各种传输类型，阻塞和非阻塞套接字统一的 API** |
| 使用灵活 | — |
| 线程模型 | **简单但功能强大的线程模型** |
| UDP | **无连接的 `DatagramSocket` 支持** |
| 链逻辑 | **链逻辑，易于重用**（即 `ChannelPipeline` 的 handler 链） |

**② Ease of Use（易于使用）**

- 提供**大量的文档和例子**；
- **除了依赖 JDK 1.6+，没有额外的依赖关系**。**某些功能依赖 JDK 1.7+**；**其他特性可能有相关依赖，但都是可选的**。

**③ Performance（性能）**

- 比 **Java APIs** 更好的**吞吐量**和**更低的延迟**；
- 因为**线程池**和**重用**，**所有消耗较少的资源**；
- **尽量减少不必要的内存拷贝**。

**④ Robustness（鲁棒性）**

- 连接**快或慢或超载**都不会导致更多的 **`OutOfMemoryError`**；
- **在高速的网络程序中不会有不公平的 read/write**。

**⑤ Security（安全性）**

- **完整的 **SSL**/**TLS** 和 StartTLS 支持**；
- 可以在 **Applet 或 OSGI** 这些**受限制的环境**中运行。

### 1.2 异步设计

- 整个 Netty 的 API **都是异步的**。**异步处理不是新机制**，使用异步 I/O **可以较大程度上提高程序性能**。
- **异步处理提倡更有效地使用资源**：创建一个任务，**当有事件发生时将获得通知并等待事件完成**。
  - 这样**就不会阻塞**，**不管事件完成与否都会及时返回**；
  - **资源利用率更高**，程序可以**利用剩余的资源做其他事情**。
- 实现异步 API 的**两个最常用方法**：**Callbacks（回调）** 与 **Futures**。

### 1.2.1 Callbacks（回调）

1. 回调一般是**异步处理的一种技术**。
2. **回调的问题**：使用**链式调用很多不同的方法**会导致**线性代码**；有些人认为**这种链式调用方法会导致代码难以阅读**。

### 1.2.2 Futures

1. **`Future` 是一个抽象概念，它表示一个值，该值可能在某一点变得可用。** 一个 `Future` **要么获得计算完的结果，要么获得计算失败后的异常**。**Java 在 `java.util.concurrent` 包中附带了 `Future` 接口。**
2. **使用 `Future` 有时感觉很丑陋**，因为**你需要间隔检查 `Future` 是否已完成**；而**使用回调会直接收到返回通知**。
3. **选哪个？没有明确答案。事实上，Netty 两者都使用。**

> [!note] 核心考点
> Netty 的组合拳：**`ChannelFuture` 注册一个 `ChannelFutureListener`** —— 即 **Future + 回调**，既拿到「操作的句柄」又获得「完成时通知」，规避了轮询 `Future.isDone()` 的丑陋写法（第 4 章 4.2 有完整示例）。

### 1.4 NIO 的问题和 Netty 中是如何解决这些问题的

- Java 的 NIO 相对老 IO APIs **有非常大的进步**，但**使用 NIO 是受限制的** —— **这些问题往往是设计的问题**。

### 1.4.1 跨平台和兼容性问题

1. **NIO 是比较底层的 APIs，它依赖于操作系统的 I/O APIs**。Java 实现了统一接口操作 IO，但使用 NIO **经常发现代码在 Linux 上正常运行，在 Windows 上就会出现问题** ⇒ **应该在所有操作系统上测试来支持**。
2. **NIO2 看起来很理想，但是**：**NIO2 只支持 JDK 1.7+**；**NIO2 只支持 TCP 程序，不支持 UDP 程序**。
3. **Netty 的解法**：提供一个**统一的接口**，**同一语义无论在 Java 6 还是 Java 7 环境下都可以运行**，**开发者无需关心底层 APIs** 就能轻松实现相关功能。

### 1.4.2 扩展 ByteBuffer

1. `ByteBuffer` 是一个**数据容器**，但**JDK 没有开放 `ByteBuffer` 实现的源码**；**`ByteBuffer` 的构造函数是私有的，所以它不能被扩展**。
2. **Netty 提供了自己的 `ByteBuffer` 实现**（即 **ByteBuf**）—— **Netty 通过一些简单的 APIs 对 `ByteBuffer` 进行构造、使用和操作，以此来解决 NIO 中的一些限制。**

> [!note] 关键结论（与 [[chapter5_2]] 呼应）
> JDK `ByteBuffer` 的三大痛点正是这里要绕开的：
> ① **定长不可扩展**（容量不足只能新建）；② **构造函数私有、无法继承扩展**；③ **读写模式切换依赖 `flip()`/`clear()`/`compact()` 手工维护 position/limit**（见 [[chapter5_2]] 5.4.4 / 5.4.5）。
> Netty 的 **ByteBuf** 用**独立的 readerIndex / writerIndex 双指针**取代单 position，读写切换无需 `flip()`，并支持**容量自动扩展**与**引用计数**（见 3.5.2 与 2.4.2 的资源释放讨论）。

### 1.4.3 NIO 对缓冲区的聚合和分散操作可能会操作内存泄露

1. **Gather/Scatter（聚集/分散）功能会导致内存泄露**；**Java 7 才解决内存泄露问题**。

> [!warning] 原文表述存疑（照实标注）
> 本节标题写作「可能会**操作**内存泄露」，语义应为「**导致**内存泄露」，属原文笔误。原文只给了这一句结论，**未说明泄露的具体成因与 Java 7 的修复方式**，此处不臆断补充。
> 关联：[[chapter5_1]] 篇二 2.5 讲过散射式读「**不一定会填满所有缓冲区，总空间只是一个上限**」——这正是 Gather/Scatter 使用复杂的体现。

---

## 第 2 章 入门

> [!tip] 本章定位
> 从**图 → 服务器两大部分 → 完整代码 → 客户端完整代码**，跑通一个 Echo（应答）程序。

### 2.2 Netty 客户端和服务器概述

**工作图（原文 ASCII 图，照抄）**

```
Client1<-----Conneciton---->|
                            |
client2<-----Conneciton---->|Server
                            |
client3<-----Conneciton---->|
```

- 服务器**会写数据到客户端**并且**处理多个客户端的并发连接**。
- **从理论上来说，限制程序性能的因素只有系统资源和 JVM。**

> [!note] 关键结论
> 「性能上限只由**系统资源和 JVM** 决定」—— 这是 NIO + 事件驱动相对「一线程一连接」模型的本质优势：连接数不再受线程数限制（对比 [[chapter5_1]] 篇二 5.1 的 a 点）。

### 2.3 编写一个应答服务器

写一个 Netty 服务器主要由**两部分**组成：

| 部分 | 内容 |
|---|---|
| ① **配置服务器功能** | 如**线程、端口** |
| ② **实现服务器处理程序** | 包含**业务逻辑**，决定**当有一个请求连接或接收数据时该做什么** |

### 2.3.1 启动服务器

```java
public class EchoServer {
    private final int port;

    public EchoServer(int port) {
        this.port = port;
    }

    public void start() throws Exception {
        EventLoopGroup group = new NioEventLoopGroup();
        try {
            ServerBootstrap boot = new ServerBootstrap();
            boot.group(group)
                .channel(NioServerSocketChannel.class)
                .localAddress(port)
                .childHandler(new ChannelInitializer<Channel>() {
                    protected void initChannel(Channel ch) throws Exception {
                        ch.pipeline().addLast(new EchoServerHandler());
                    }
                });
            ChannelFuture f = boot.bind().sync();
            System.out.println("Started Listen on " + f.channel().localAddress());
            f.channel().closeFuture().sync();
        } finally {
            group.shutdownGracefully().sync();
        }
    }

    public static void main(String[] args) throws Exception {
        new EchoServer(65535).start();
    }
}
```

**代码逐条解析**

| # | 要点 |
|---|---|
| 1 | 先创建 **`ServerBootstrap`** 对象；因为使用 NIO，指定 **`NioEventLoopGroup`** 来接受和处理新连接；指定通道类型为 **`NioServerSocketChannel`**；设置 **`InetSocketAddress`** 让服务器监听某端口等待客户端连接 |
| 2 | 调用 **`childHandler(...)`** 指定**连接后调用的 `ChannelHandler`**；该方法传 **`ChannelInitializer`** 类型的参数；`ChannelInitializer` 是**抽象类**，所以需实现 **`initChannel`** 方法，这个方法**就是用来设置 ChannelHandler 的** |
| 3 | 最后**绑定服务器等待直到绑定完成**：调用 **`sync()`** 会**阻塞直到服务器完成绑定**；然后**服务器等待通道关闭**，因使用 `sync()`，**关闭操作也会被阻塞**；最后**关闭 `EventLoopGroup` 释放所有资源，包括创建的线程** |
| 4 | 本例使用 **NIO**（目前**最常用**的传输方式），但**可以选择不同的传输实现**，例如 **OIO** 方式传输（见第 4 章 4.1） |
| 5 | **基本步骤**见下方 5 步 |

**启动服务器的 5 个基本步骤**

1. 创建 **`ServerBootstrap`** 实例来引导绑定和启动服务器；
2. 创建 **`NioEventLoopGroup`** 对象来处理事件，如**接受新连接、接收数据、写数据**等；
3. 指定 **`InetSocketAddress`**，服务器监听此端口；
4. 设置 **`childHandler`** 执行所有的连接请求；
5. 都设置完毕，最后调用 **`ServerBootstrap.bind()`** 绑定服务器。

> [!warning] 易错点
> - `boot.bind().sync()`：**`bind()` 立即返回 `ChannelFuture`，`sync()` 才是阻塞等待**。写成 `boot.bind()` 不加 `sync()`，主线程会直接往下走。
> - `f.channel().closeFuture().sync()`：`closeFuture()` 返回的是**该 channel 关闭时才会完成的 Future**，所以这句是「**一直阻塞到服务器通道关闭**」—— 它让 `main` 线程不退出。
> - `group.shutdownGracefully().sync()` 必须放 **`finally`**，否则异常路径下线程组泄漏。

### 2.3.2 实现服务器业务逻辑

- **Netty 使用 futures 和回调概念**，其设计允许你**处理不同的事件类型**。
- 你的 `ChannelHandler` **必须继承 `ChannelInboundHandlerAdapter` 并重写 `channelRead` 方法** —— **这个方法在任何时候都会被调用来接收数据**。

```java
public class EchoServerHandler extends ChannelInboundHandlerAdapter {

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        System.out.println("Server received: " + msg);
        ctx.write(msg);          // 注意：只 write，不 flush
    }

    @Override
    public void channelReadComplete(ChannelHandlerContext ctx) throws Exception {
        ctx.writeAndFlush(Unpooled.EMPTY_BUFFER)
           .addListener(ChannelFutureListener.CLOSE);
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        ctx.close();
    }
}
```

| 方法 | 时机 | 行为 |
|---|---|---|
| `channelRead` | 每次收到数据 | 打印 + **`ctx.write(msg)` 把消息原样写回**（**未 flush**，攒在缓冲区） |
| `channelReadComplete` | **一次读事件处理完成** | **`writeAndFlush(Unpooled.EMPTY_BUFFER)`** 把攒下的写出去，并加监听器 **`ChannelFutureListener.CLOSE`** —— **写完后关闭连接** |
| `exceptionCaught` | 发生异常 | 打印堆栈 + **`ctx.close()`** |

- **Netty 使用多个 Channel Handler 来达到对事件处理的分离**，因为**可以很容易地添加、更新、删除业务逻辑处理 handler**。
- **Handler 很简单，它的每个方法都可以被重写，它的所有方法中只有 `channelRead` 方法是必须要重写的。**

> [!note] 关键结论：`channelRead` + `channelReadComplete` 的分工
> `channelRead` 中只 `write` 不 `flush`，把多次读到的数据攒起来；`channelReadComplete` 中 `writeAndFlush` 一次性刷出。这是 **减少系统调用、提升吞吐** 的标准写法，也是 Netty「尽量减少不必要的内存拷贝/系统调用」特性（1.1.2 Performance）的落地。
> `Unpooled.EMPTY_BUFFER` 是一个**空的 ByteBuf**，用它 `writeAndFlush` 只是为了**触发 flush 并拿到一个 ChannelFuture 来挂 CLOSE 监听器**。

### 2.3.3 捕获异常

- 重写 `ChannelHandler` 的 **`exceptionCaught`** 方法可以捕获服务器的异常。
- 例：**客户端连接服务器后强制关闭** ⇒ 服务器会抛出 **"客户端主机强制关闭错误"**。
- 处理方式：重写 `exceptionCaught`，如**发生异常后关闭 `ChannelHandlerContext`**（`ctx.close()`）。

> [!warning] 易错点
> 若不重写 `exceptionCaught`，异常会沿 `ChannelPipeline` 一路传递到**尾部**并被 Netty 以 warn 日志记录；生产代码**必须重写并关闭连接**，否则连接泄漏。

### 2.4 编写应答程序的客户端

应答程序客户端的四步：

1. **连接服务器**
2. **写数据到服务器**
3. **等待接收服务器返回相同的数据**
4. **关闭连接**

### 2.4.1 引导客户端

```java
public class EchoClient {
    private final String host;
    private final int port;

    public EchoClient(String host, int port) {
        this.host = host;
        this.port = port;
    }

    public void start() throws Exception {
        EventLoopGroup group = new NioEventLoopGroup();
        try {
            Bootstrap b = new Bootstrap();
            b.group(group)
             .channel(NioSocketChannel.class)
             .remoteAddress(new InetSocketAddress(host, port))
             .handler(new ChannelInitializer<SocketChannel>() {
                 @Override
                 protected void initChannel(SocketChannel ch) throws Exception {
                     ch.pipeline().addLast(new EchoClientHandler());
                 }
             });
            ChannelFuture f = b.connect().sync();
            f.channel().closeFuture().sync();
        } finally {
            group.shutdownGracefully().sync();
        }
    }

    public static void main(String[] args) throws Exception {
        new EchoClient("localhost", 20000).start();
    }
}
```

**创建客户端的步骤（原文列举）**

1. 创建 **`Bootstrap`** 对象用来引导启动客户端；
2. 创建 **`EventLoopGroup`** 对象并设置到 `Bootstrap` 中 —— **`EventLoopGroup` 可以理解为是一个线程池**，用来**处理连接、接受数据、发送数据**；
3. 创建 **`InetSocketAddress`** 并设置到 `Bootstrap` 中，指定连接的服务器地址；
4. 添加一个 **`ChannelHandler`**，**客户端成功连接服务器后就会被执行**；
5. 调用 **`Bootstrap.connect()`** 连接服务器；
6. 最后**关闭 `EventLoopGroup`** 释放资源。

**客户端 vs 服务端引导的关键差异**

| 维度 | 客户端 `Bootstrap` | 服务端 `ServerBootstrap` |
|---|---|---|
| 引导类 | `Bootstrap` | `ServerBootstrap` |
| 通道类型 | `NioSocketChannel` | `NioServerSocketChannel` |
| 地址方法 | **`remoteAddress(...)`**（连谁） | **`localAddress(port)`**（监听谁） |
| Handler 方法 | **`handler(...)`**（自己的 pipeline） | **`childHandler(...)`**（每个子连接的 pipeline） |
| 启动动作 | **`connect()`** | **`bind()`** |

> [!warning] 端口号不一致（照实标注）
> 服务端 `main` 用 **`new EchoServer(65535)`**，客户端 `main` 用 **`new EchoClient("localhost", 20000)`** —— **两个示例端口不一致，直接一起跑连不上**。这是原文两个独立示例各自的取值，实际运行需改成同一端口。

### 2.4.2 实现客户端的业务逻辑

```java
public class EchoClientHandler extends SimpleChannelInboundHandler<ByteBuf> {

    @Override
    public void channelActive(ChannelHandlerContext ctx) throws Exception {
        ctx.write(Unpooled.copiedBuffer("Netty rocks!", CharsetUtil.UTF_8));
    }

    @Override
    protected void channelRead0(ChannelHandlerContext ctx, ByteBuf msg) throws Exception {
        System.out.println("Client received: "
            + ByteBufUtil.hexDump(msg.readBytes(msg.readableBytes())));
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        ctx.close();
    }
}
```

**三个回调方法**

| 方法 | 调用时机 |
|---|---|
| **`channelActive()`** | **客户端连接服务器后**被调用 |
| **`channelRead0()`** | **从服务器接收到数据后**调用 |
| **`exceptionCaught()`** | **发生异常时**被调用 |

> [!note] 核心考点（本章最高频面试题）
> **为什么客户端用 `SimpleChannelInboundHandler` 而服务器用 `ChannelInboundHandlerAdapter`？**
>
> | | `ChannelInboundHandlerAdapter` | `SimpleChannelInboundHandler<I>` |
> |---|---|---|
> | 资源释放 | **处理完消息后需要自己负责释放**，即**必须调用 `ByteBuf.release()`** | **会在 `channelRead0` 完成后自动释放消息** |
> | 消息类型 | `Object msg` | **泛型 `<I>`** 指定可处理的消息类型（本例 `<ByteBuf>`） |
>
> **服务器为什么不用 `SimpleChannelInboundHandler`？**
> 因为**服务器要返回相同的消息给客户端**，**在写操作完成之前不能释放读到的消息** —— **写操作是异步的**，而 **`SimpleChannelInboundHandler` 会在 `channelRead0` 返回后立即释放**。
> **一旦写操作完成，Netty 中会自动释放消息。**

> [!warning] 易错点
> `SimpleChannelInboundHandler` 的自动释放意味着：**如果你在 `channelRead0` 里把 `msg` 交给别的线程异步处理，消息可能已被释放** —— 此时必须先 `retain()`。
> 另外 `channelActive` 里只 `ctx.write(...)` **没有 flush**，消息会一直攒着不发（对比服务端在 `channelReadComplete` 里 `writeAndFlush`）—— 这是示例代码的一个隐患，实践中应 `writeAndFlush`。

---

## 第 3 章 Netty 核心概念

> [!tip] 本章定位
> 全篇理论密度最高的一章：**Bootstrap → Channel/EventLoop → ChannelPipeline → 编码器/解码器/业务 Handler**。

### 3.1 Netty Crash Course

1. 一个 Netty 程序**开始于 `Bootstrap` 类** —— 它是 Netty 提供的一个**可以通过简单配置来设置或"引导"程序**的重要类。
2. Netty 中设计了 **Handlers** 来处理特定的 **"event"** 和设置 Netty 中的事件，从而处理**多个协议和数据**。
   - **事件可以描述成一个非常通用的方法**：可以自定义 handler 用来**将 `Object` 转成 `byte[]`** 或**将 `byte[]` 转成 `Object`**；也可以定义 handler **处理抛出的异常**。
3. 编写一个实现 **`ChannelInboundHandler`** 的类 —— 它用来**接收消息**，有消息过来时你决定如何处理。
   - 当程序需要返回消息时可以在 `ChannelInboundHandler` 里 **`write`/`flush` 数据**。
   - **应用程序的业务逻辑都是在 `ChannelInboundHandler` 中处理的，业务逻辑的生命周期在 `ChannelInboundHandler` 中。**
4. 多个 Handlers 怎么配置？—— Netty 提供了 **`ChannelInitializer`** 类用来配置 Handlers。
   - `ChannelInitializer` 是**通过 `ChannelPipeline` 来添加 `ChannelHandler`** 的（如发送和接收消息），**这些 Handlers 将确定发的是什么消息**。
   - **`ChannelInitializer` 自身也是一个 `ChannelHandler`，在添加完其他的 handlers 之后会自动从 `ChannelPipeline` 中删除自己。**
5. **所有的 Netty 程序都是基于 `ChannelPipeline`。**
6. **Netty 中所有的 I/O 操作都是异步执行的**：连接主机默认异步；写入/发送消息同样异步。
   - 也就是说**操作不会直接执行，而是会等一会执行**；你不知道结果是成功还是失败，**但需要检查是否成功的方法或注册监听来通知**。
   - **Netty 使用 `Futures` 和 `ChannelFutures` 达到这种目的**：**`Future` 注册一个监听**，当操作**成功或失败时会通知**；**`ChannelFuture` 封装的是一个操作的相关信息**，**操作被执行时会立刻返回 `ChannelFuture`**。

> [!note] 关键结论
> `ChannelFuture` 是「**先给你一张票据，稍后通知结果**」：调用 `write()`/`connect()`/`bind()` **立即返回 `ChannelFuture`（此时操作可能还没做）**，通过 `addListener()` 或 `sync()` 获得结果。这与 1.2.2 的「Netty 两者（Future + Callback）都使用」完全对应。

### 3.2 Channels, Events and Input/Output (IO)

1. **Netty 是一个非阻塞、事件驱动的网络框架。** Netty **实际是使用多线程处理 I/O 事件**；多线程涉及同步，而同步会影响性能，**Netty 的设计保证程序处理事件不会有同步**。

2. **`EventLoopGroup` 和一个 `Channel` 关联一个单一的 `EventLoop`。**

**结构图（原文 ASCII 图，照抄）**

```
                                EventLoopGroup
                                    ↓
                                    ↓Task EventLoop-n
                                    ↓
                                    ↓                    |<----------
Incoming connection----------------------->Bind EventLoop-n channel|            EventLoop-n Process IO
                                                                   |----------->
```

- **图右边部分是 Netty 应用的内存空间。**
- **当注册一个 Channel 后，Netty 将这个 Channel 绑定到一个 `EventLoop`，在 Channel 的生命周期内总是被绑定到这一个 `EventLoop`。**
- **在 Netty I/O 操作中，你的程序不需要同步，因为一个指定通道的所有 I/O 始终由同一个线程来执行。**

3. **`EventLoopGroup` 包含一个或多个 `EventLoop`，它们之间是 composite（组合）模式。**

> [!note] 核心考点：为什么不需要 `synchronized`
> **一个 Channel ⇔ 一个 EventLoop ⇔ 一个线程（生命周期内不变）** ⇒ 该 Channel 的所有 I/O 与 handler 回调**永远在同一线程上串行执行** ⇒ **无共享、无竞态、无需同步**。
> 反过来说：**不要在 handler 里做阻塞操作**（见 3.5.2），否则会**卡死该 EventLoop 上绑定的所有 Channel**。

> [!warning] 易错点
> 「不需要同步」**只成立于 Channel 内部**。若业务代码把状态放在 handler 之外的静态容器/共享对象里，跨 EventLoop 访问**仍然需要同步**。Netty 保证的是**单 Channel 串行**，不是全局串行。

### 3.3 什么是 Bootstrap？为什么使用它？

1. **"引导"是 Netty 中配置程序的过程**；当你需要**连接客户端或服务器绑定指定端口**时需要使用 bootstrap。
   - **"引导"有两种类型**：用于**客户端**的 **`Bootstrap`**（**也适用于 `DatagramChannel`**）和用于**服务端**的 **`ServerBootstrap`**。
   - **不管程序使用哪种协议，无论创建客户端还是服务器，都需要使用"引导"。**

2. **`Bootstrap` 和 `ServerBootstrap` 之间的差异（两个）**

**差异一（明显）：**
- `ServerBootstrap` **监听在服务器的一个端口**，轮询客户端的 `Bootstrap` 或 `DatagramChannel` 是否连接服务器。
- **通常需要调用 `Bootstrap` 类的 `connect()` 方法**，但**也可以先调用 `bind()` 再调用 `connect()`** 进行连接，**之后使用的 Channel 包含在 `bind()` 返回的 `ChannelFuture` 中**。

**差异二（也许是最重要的）：线程组数量**

| | `Bootstrap`（客户端） | `ServerBootstrap`（服务端） |
|---|---|---|
| EventLoopGroup 数量 | **一个单例 `EventLoopGroup`** | **2 个 `EventLoopGroup`**（原文注：**实际上使用的是相同的实例**） |
| Channel 组 | 1 组 | **2 组** |

**服务端的两组 Channel**

- **第一组**：包含**一个单例 `ServerChannel`**，代表**持有一个绑定了本地端口的 socket**；
- **第二组**：包含**所有的 Channel**，代表**服务器已接受了的连接**。

**结构图（原文 ASCII 图，照抄）**

```
Incoming connection
        ↓
        ↓
        ↓
EventLoopGroup A-------------------Register channel--------->EventLoopGroup B
(Accept incoming conns)                                      (Process IO for channels)
                                                         ↑           ↓
                                    send/write request    ↑           ↓ receives/reads response
                                                         ↑           ↓
                                                        User application code
```

3. **为什么服务端要两个 Group？**

- **`EventLoopGroup A` 唯一的目的就是接受连接然后交给 `EventLoopGroup B`。**
- Netty 可以使用两个不同的 Group，因为**服务器程序需要接受很多客户端连接时，一个 `EventLoopGroup` 将是性能瓶颈**：**事件循环忙于处理连接请求，没有多余资源和空闲来处理业务逻辑**，**最后结果是很多连接请求超时**。
- **若有两个 EventLoops，即使在高负载下，所有的连接也都会被接受**，**因为接受连接的 EventLoop 不与那些已连接的处理共享资源**。

4. **`EventLoopGroup` 和 `EventLoop` 是什么关系？**

- `EventLoopGroup` **可以包含很多个 `EventLoop`**；
- **每个 Channel 绑定一个 `EventLoop` 不会被改变**；
- **因为 `EventLoopGroup` 包含的 `EventLoop` 数量少，很多 Channel 会共享同一个 `EventLoop`**；
- ⇒ **在一个 Channel 上保持 `EventLoop` 繁忙，会禁止其他 Channel 绑定到相同的 `EventLoop`（即会拖慢同组的其它 Channel）**；
- **可以理解为：`EventLoop` 是一个事件循环线程，而 `EventLoopGroup` 是一个事件循环集合。**

> [!warning] 原文表述的自相矛盾（显式标注）
> 3.3 第 2 条括号里写「ServerBootstrap 使用 **2 个 EventLoopGroup（实际上使用的是相同的实例）**」，但紧接着第 3 条又说「**Netty 可以使用两个不同的 Group**」并以两个 Group 举例说明其必要性。
> 两句指向不同场景：**示例 `EchoServer` 里 `boot.group(group)` 只传了一个实例（Netty 内部把它同时用作 parent 和 child）**；而**生产推荐的"BOSS + WORKER"模式是两个不同实例**。**原文未明确区分这两种写法**，此处按原文如实并列，不作统一。

### 3.4 通道处理和数据流

> [!warning] 标题笔误
> 原文写作「**道**处理和数据流」，应为「**通道**处理和数据流」。

1. **Netty 的 `ChannelHandler` 是你的应用程序中处理最多的**；如果使用 Netty，应用将**至少有一个 `ChannelHandler` 参与**。
2. **`ChannelHandler` 的定义**：**一段执行业务逻辑处理数据的代码**，它们**来来往往地通过 `ChannelPipeline`**。**`ChannelInboundHandler` 和 `ChannelOutboundHandler` 都实现 `ChannelHandler` 接口。**
3. **Netty 中有两个方向的数据流**，入站与出站有**明显区别**：

| 方向 | 定义 | Handler |
|---|---|---|
| **出站（outbound）** | 数据**从用户应用程序到远程主机** | `ChannelOutboundHandler` |
| **入站（inbound）** | 数据**从远程主机到用户应用程序** | `ChannelInboundHandler` |

   - 为使数据从一端到达另一端，**一个或多个 `ChannelHandler` 将以某种方式操作数据**；
   - 这些 `ChannelHandler` 在**程序的"引导"阶段被添加到 `ChannelPipeline`**，**并且被添加的顺序将决定处理数据的顺序**。

4. **`ChannelPipeline` 的作用可以理解为用来管理 `ChannelHandler` 的一个容器**：
   - **每个 `ChannelHandler` 处理各自的数据**（如**入站数据只能由 `ChannelInboundHandler` 处理**）；
   - 处理完成后**将转换的数据放到 `ChannelPipeline` 中交给下一个 `ChannelHandler`** 继续处理，**直到最后一个 `ChannelHandler` 处理完成**。

5. **传递方向（核心考点）**

| 事件类型 | 起点 | 传递方向 |
|---|---|---|
| **入站**（消息被读取或任何其他入站事件） | 从 `ChannelPipeline` 的**头部**开始 | 传给**第一个 `ChannelInboundHandler`** |
| **出站**（出站事件或写入） | 从 `ChannelPipeline` 的**尾部**开始 | 传给**最后一个 `ChannelOutboundHandler`**；**当第一个 `ChannelOutboundHandler` 处理完成后会触发一些操作，比如一个写操作** |

6. **在 `ChannelPipeline` 中通过 `ChannelHandlerContext` 调用每一个方法，使事件在 `ChannelHandler` 中传递。**
7. **入站和出站能放在同一个 `ChannelPipeline` 工作吗？** 能 —— **Netty 的设计很巧妙**：**入站和出站 Handler 有不同的实现**，**Netty 能跳过一个不能处理的操作**，所以**在出站事件的情况下，`ChannelInboundHandler` 将被跳过**。
8. **Netty 中发送消息有两种方法**：**直接写入 Channel** 或 **写入 `ChannelHandlerContext` 对象**。区别：

| 写法 | 效果 |
|---|---|
| ① **直接写入 Channel**（`channel.write(...)`） | 处理消息**从 `ChannelPipeline` 的尾部开始** |
| ② **写入 `ChannelHandlerContext`**（`ctx.write(...)`） | 处理消息**从 `ChannelPipeline` 的下一个 handler 开始** |

> [!note] 关键结论（实战含义）
> 在 handler 内部**一律用 `ctx.write()`/`ctx.writeAndFlush()`**：它只经过**当前 handler 之后的**出站 handler，效率更高、语义更精确；用 `channel.write()` 会**从尾部倒着走完整条链**，可能重复经过编码器等 handler。**`ChannelPipeline` 实现了拦截过滤器（Intercepting Filter）模式，可在运行时动态增删 handler**（见 4.2）。

### 3.5 编码器、解码器和业务逻辑：Handlers

1. Netty 提供了一系列的 **"Adapter" 类**，**每个 handler 负责转发事件到 `ChannelPipeline` 的下一个 handler**。
   - 在 `*Adapter` 类（和子类）中**是自动完成的**，因此**只需要在感兴趣的 `*Adapter` 中重写方法**。
   - **Netty 有以下适配器：`ChannelHandlerAdapter`、`ChannelInboundHandlerAdapter`、`ChannelOutboundHandlerAdapter`。**

### 3.5.1 Encoders（编码器）, decoders（解码器）

1. 发送或接收消息后，**Netty 必须将消息数据从一种形式转化为另一种**：
   - **接收消息后**：将消息**从字节码转成 Java 对象**（由**某种解码器**解码）；
   - **发送消息前**：将 **Java 对象转成字节**（由**某些类型的编码器**编码）。

2. **有多种基础类型的编码器和解码器**，用哪种取决于想实现的功能。例如：

| 类名 | 方向 | 作用 |
|---|---|---|
| **`ByteToMessageDecoder`** | 入站（解码） | 字节 → 消息对象 |
| **`MessageToByteEncoder`** | 出站（编码） | 消息对象 → 字节 |
| **`ProtobufEncoder`** | 出站 | Google **Protobuf** 编码 |
| **`ProtobufDecoder`** | 入站 | Google **Protobuf** 解码 |

3. **解码器**则继承 **`ChannelInboundHandlerAdapter` 或 `ChannelInboundHandler`**：
   - **`channelRead` 方法/事件被覆盖** —— 该方法**从入站（inbound）通道读取每个消息**；
   - **重写的 `channelRead` 方法将自动调用每个解码器的 `decode` 方法**，即 **`ChannelHandlerContext.fireChannelRead(Object msg)`**，**传递给 `ChannelPipeline` 中的下一个 `ChannelInboundHandler`**。
4. **编码器**则继承 **`ChannelOutboundHandlerAdapter` 或 `ChannelOutboundHandler`**。

> [!info] 补充：解码器与 TCP 粘包/拆包的关系（原文未展开，属机制说明）
> 原文第 1-4 章**没有专门的粘包/拆包小节**，只给出了上述编解码器类名与 `decode` 的调用链。基于 Netty 的既有设计补充两点便于复习（**非原文内容，标注说明**）：
> - **TCP 是字节流协议，没有消息边界** ⇒ 一次 `channelRead` 拿到的 `ByteBuf` 可能包含**多个逻辑包（粘包）**或**不足一个逻辑包（拆包/半包）**。
> - **`ByteToMessageDecoder` 的价值就在于"累积"**：它会把未解码完的字节**保留在累积缓冲区（cumulation）中**，等待后续字节到达再尝试 `decode`，从而把「字节流」切成「一个个完整消息对象」后才 `fireChannelRead` 向后传递。
> - 常见配套方案（**原文未提及，仅作复习索引**）：`FixedLengthFrameDecoder`（定长）、`LengthFieldBasedFrameDecoder`（长度字段）、`LineBasedFrameDecoder` / `DelimiterBasedFrameDecoder`（分隔符）。

> [!warning] 易错点
> 解码链中**顺序决定一切**：`ChannelHandler` **被添加的顺序决定处理数据的顺序**（3.4 第 3 条）。**帧解码器必须在业务 handler 之前** `addLast`，否则业务 handler 直接收到原始字节流，拿到的就是粘包/半包。

### 3.5.2 业务逻辑（Domain logic）

1. 一般**继承 `SimpleChannelInboundHandler<I>`** —— 自定义一个继承它的 handler 类，**其中 `<I>` 是 handler 可以处理的消息类型**。
   - 通过**重写父类的方法**可以获得一个 **`ChannelHandlerContext` 的引用**：它们**接受一个 `ChannelHandlerContext` 的参数**，你可以**在 class 中当一个属性存储**。
2. 关注的**主要方法**是 **`channelRead0(ChannelHandlerContext ctx, I msg)`**：
   - **每当 Netty 调用这个方法，对象 "I" 是消息**，使用了 **Java 的泛型设计**；
   - **在处理消息时有一点需要注意**：**Netty 中事件处理 I/O 一般有很多线程，程序中尽量不要阻塞 I/O 线程，因为阻塞会降低程序的性能。**

> [!warning] 易错点：不要阻塞 EventLoop
> 「**尽量不要阻塞 I/O 线程**」是 Netty 业务开发的头号纪律。因为**一个 `EventLoop` 被多个 Channel 共享**（3.3 第 4 条），**阻塞一个 Channel 的 handler 会拖慢同 `EventLoop` 上的所有 Channel**。
> 正确做法：**把耗时/阻塞业务（DB、RPC、文件 I/O）丢到独立的业务线程池**，或用 `ctx.executor()` / `DefaultEventExecutorGroup` 隔离；**不要在 `channelRead0` 里 `Thread.sleep()`、`Future.get()` 或同步远程调用。**

---

## 第 4 章 传输

> [!tip] 本章定位
> **传输 = 数据怎么在网络上搬**。核心结论：**不管用哪种传输，传输的方式都一样 —— 都是以字节码传输**；Netty 的价值是**让阻塞 I/O 与非阻塞 I/O 的切换变得容易**。

### 4.0 传输的本质

1. 网络应用程序一个很重要的工作是**传输数据**。**传输数据的过程不一样，取决于使用哪种交通工具（传输实现），但传输的方式是一样的：都是以字节码传输。**
2. **Netty 提供了上层的传输实现接口，使得阻塞 I/O 和非阻塞 I/O 的切换比较容易。**

### 4.1 切换传输方式

**只需要在构建 channel 时使用不同的类即可：**

```java
// 使用 NIO 异步模式
EventLoopGroup group = new NioEventLoopGroup();
ServerBootstrap b = new ServerBootstrap();
b.group(group).channel(NioServerSocketChannel.class).localAddress(new InetSocketAddress(port))
...

// 使用 OIO 阻塞模式
EventLoopGroup group = new OioEventLoopGroup();
ServerBootstrap b = new ServerBootstrap();
b.group(group).channel(OioServerSocketChannel.class).localAddress(new InetSocketAddress(port))
```

| 模式 | EventLoopGroup | ServerSocketChannel |
|---|---|---|
| **NIO（异步）** | `NioEventLoopGroup` | `NioServerSocketChannel` |
| **OIO（阻塞）** | `OioEventLoopGroup` | `OioServerSocketChannel` |

> [!note] 关键结论
> **业务代码（handler）一行都不用改** —— 这就是 1.4.1「统一的接口，同一语义无论 Java 6 还是 Java 7」的具体收益。

### 4.2 传输 API

1. **传输 API 的核心是 `Channel` 接口**，它**用于所有出站的操作**。
2. **每个 Channel 都会分配一个 `ChannelPipeline` 和 `ChannelConfig`。**

| 组件 | 职责 |
|---|---|
| **`ChannelConfig`** | **负责设置并存储配置**，并**允许在运行期间更新它们**。**传输一般有特定的配置设置，只作用于该传输**，没有其他实现 |
| **`ChannelPipeline`** | **容纳了使用的 `ChannelHandler` 实例**，这些 handler 处理通道传递的**"入站"和"出站"数据**。**`ChannelHandler` 的实现允许你改变数据状态和传输数据** |

3. **`ChannelHandler` 可以做下面一些事情**（5 条）：
   - ① 传输数据时，**将数据从一种格式转换到另一种格式**；
   - ② **异常通知**；
   - ③ **`Channel` 变为有效或无效时获得通知**；
   - ④ **`Channel` 被注册或从 `EventLoop` 中注销时获得通知**；
   - ⑤ **通知用户特定事件**。

4. **`ChannelPipeline` 实现了拦截过滤器模式**，**可以在运行时根据需要添加 `ChannelHandler` 实例到 `ChannelPipeline` 或从中删除**。

5. **`Channel` 提供的常用方法**

| 方法 | 返回/作用 |
|---|---|
| **`eventLoop()`** | 返回**分配给 Channel 的 `EventLoop`** |
| **`pipeline()`** | 返回**分配给 Channel 的 `ChannelPipeline`** |
| **`isActive()`** | 返回 **Channel 是否激活**，**已激活说明与远程连接对等** |
| **`localAddress()`** | 返回**已绑定的本地 `SocketAddress`** |
| **`remoteAddress()`** | 返回**已绑定的远程 `SocketAddress`** |
| **`write()`** | **写数据到远程客户端**，**数据通过 `ChannelPipeline` 传输过去** |

6. **写数据到远程已连接客户端**（完整示例，含 `ChannelFutureListener`）：

```java
Channel channel = ...
// Create ByteBuf that holds data to write
ByteBuf buf = Unpooled.copiedBuffer("your data", CharsetUtil.UTF_8);
// Write data
ChannelFuture cf = channel.write(buf);
// Add ChannelFutureListener to get notified after write completes
cf.addListener(new ChannelFutureListener() {
    @Override
    public void operationComplete(ChannelFuture future) {
        // Write operation completes without error
        if (future.isSuccess()) {
            System.out.println("Write successful.");
        } else {
            // Write operation completed but because of error
            System.err.println("Write error.");
            future.cause().printStackTrace();
        }
    }
});
```

7. **`Channel` 是线程安全（thread-safe）的**：

> **它可以被多个不同的线程安全地操作；在多线程环境下，所有的方法都是安全的。**
> 正因为 Channel 是安全的，**我们可以存储对 Channel 的引用**，并在需要时**使用它写入数据到远程已连接的客户端**，**使用多线程也是如此**。

```java
final Channel channel = ...
// Create ByteBuf that holds data to write
final ByteBuf buf = Unpooled.copiedBuffer("your data", CharsetUtil.UTF_8);
// Create Runnable which writes data to channel
Runnable writer = new Runnable() {
    @Override
    public void run() {
        channel.write(buf.duplicate());
    }
};
// Obtain reference to the Executor which uses threads to execute tasks
Executor executor = Executors.newCachedThreadPool();
// write in one thread
executor.execute(writer);
// write in another thread
executor.execute(writer);
```

> [!warning] 原文笔误（照抄时务必修正）
> - `System.out.println(.Write successful.)` 与 `System.err.println(.Write error.)` —— **引号被写成了点号**，应为 `System.out.println("Write successful.")` / `System.err.println("Write error.")`。
> - `Executors.newChachedThreadPool()` —— 应为 **`Executors.newCachedThreadPool()`**（`Cached` 拼写错误）。
> - `future.cause().printStacktrace()` —— 应为 **`printStackTrace()`**（`T` 大写）。

> [!note] 关键结论：`buf.duplicate()` 的用意
> 多线程写同一个 `buf` 时，每个线程写的是 **`duplicate()` 出来的独立视图**（各自独立的 readerIndex/writerIndex），避免多线程争用同一个 **ByteBuf** 的索引。详见 [[chapter5_2]] 5.4.6「`duplicate()` 创建的透视……它们之间相互独立」。

### 4.3 Netty 包含的传输实现

Netty 自带的传输方式（**包名 + 基础 + 机制**）：

| 传输 | 包名 | 基于 | 机制 |
|---|---|---|---|
| **① NIO** | `io.netty.channel.socket.nio` | **`java.nio.channels`** 工具包 | **使用选择器作为基础的方法** |
| **② OIO** | `io.netty.channel.socket.oio` | **`java.net`** 工具包 | **使用阻塞流** |
| **③ Local** | `io.netty.channel.local` | — | **用来在本地通信** |
| **④ Embedded** | `io.netty.channel.embedded` | — | **嵌入传输，允许在没有真正网络的运输中使用 `ChannelHandler`** |

### 4.3.1 NIO - Nonblocking I/O

1. **NIO 传输是目前最常用的方式**，它**通过使用选择器提供了完全异步的方式操作所有的 I/O**。
2. **Netty 中的 NIO 传输是 "zero-file-copy"（零文件复制）**，这种机制**可以让程序速度更快、更高效地从文件系统中传输内容**：
   - **零复制 = 应用程序不会将发送的数据先复制到 JVM 堆栈再进行处理，而是直接从内核空间操作。**

> [!note] 关键结论
> 零拷贝把「磁盘 → 内核缓冲区 → 用户空间（JVM 堆）→ 内核 socket 缓冲区 → 网卡」的多次复制，**省掉了经过 JVM 堆的那一跳**，直接从内核空间操作。这与 1.1.2 的「尽量减少不必要的内存拷贝」是同一条设计主线；也与 1.4.2「Netty 自己的 ByteBuf 实现」互为支撑（ByteBuf 支持堆外直接内存）。

### 4.3.2 OIO - Old blocking I/O

1. **OIO 就是 Java 中提供的 Socket 接口**，**Java 最开始只提供了阻塞的 Socket**，**阻塞会导致程序性能低**。

### 4.3.3 Local - In VM transport

1. **只能在本地的服务器和客户端上使用它们。**
2. **`Local` 未绑定任何 Socket**，**只提供 JVM 内部的通信**。

> [!warning] 原文口径不一致（显式标注）
> 4.3 的表格里写 Local「用来在**虚拟机之间**本地通信」，4.3.3 又写「**值**（应为"只"）提供 **JVM 进程之间**的通信」，而 4.4 的选型表写「**在同一个 JVM 内通信时使用**」。
> **三处表述互相冲突**：「虚拟机之间 / JVM 进程之间」暗示**跨进程**，「同一个 JVM 内」暗示**同进程**。按 `Local` 传输的实际语义（**不绑定 Socket、走 JVM 内的 `LocalChannel`**，见 4.3.3 第 2 条）以及 4.4 的选型，**应为"同一个 JVM 内"**。原文矛盾，此处如实标注，不作圆场。

### 4.3.4 Embedded transport

> [!warning] 语料缺失
> **原文只有标题，正文为空**，未给出内容。其定位见 4.3 表格与 4.4 选型表：**嵌入传输，允许在没有真正网络的运输中使用 `ChannelHandler`；用于测试 `ChannelHandler`。**

### 4.4 每种传输方式在什么时候使用？

原文：「不多加赘述，看下面列表」：

| 传输 | 使用场景 |
|---|---|
| **OIO** | **低连接数**、**需要低延迟**时、**阻塞时**使用 |
| **NIO** | **高连接数**时使用 |
| **Local** | **在同一个 JVM 内通信**时使用 |
| **Embedded** | **测试 `ChannelHandler`** 时使用 |

> [!note] 选型速记
> **连接数**是分水岭：**高连接数 → NIO**（一个线程管成千上万连接）；**低连接数 + 要低延迟 → OIO**（阻塞模型延迟更可控、代码更简单）。
> **Local / Embedded 不碰真实网络**：前者用于 JVM 内服务间通信，后者是**单元测试 ChannelHandler 的利器**（无需起端口）。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Netty 是什么？为什么说「整个 Netty 都是异步的」？理论上限制 Netty 程序性能的因素是什么？
> 2. 1.1.2 的五个维度（Design / Ease of Use / Performance / Robustness / Security）各自包含哪些具体条目？JDK 版本要求是什么？
> 3. 异步 API 的两种实现是什么？各自的缺点？Netty 的选择是什么？
> 4. NIO 的三个问题（1.4.1 / 1.4.2 / 1.4.3）及 Netty 的解法分别是什么？NIO2 的两个限制？
> 5. JDK `ByteBuffer` 为什么不能被扩展？Netty 的替代方案是什么？
> 6. 写 Netty 服务器的"两部分"是什么？启动服务器的 5 个基本步骤？
> 7. `boot.bind().sync()` 中 `bind()` 与 `sync()` 各自的作用？`closeFuture().sync()` 为什么能让 main 不退出？
> 8. `ChannelInitializer` 是什么？它添加完 handler 之后会怎样？
> 9. 服务端 `EchoServerHandler` 中 `channelRead` 只 write、`channelReadComplete` 才 writeAndFlush 的原因？`Unpooled.EMPTY_BUFFER` 的作用？`ChannelFutureListener.CLOSE` 的作用？
> 10. `ChannelInboundHandlerAdapter` 与 `SimpleChannelInboundHandler` 在**资源释放**上的区别？服务器为什么不能用后者？
> 11. 客户端引导的 6 个步骤？`Bootstrap` 与 `ServerBootstrap` 在引导类、通道类型、地址方法、Handler 方法、启动动作上的 5 点差异？
> 12. `EventLoop` / `EventLoopGroup` / `Channel` 三者的绑定关系？为什么 Netty 处理事件不需要同步？
> 13. 一个 `EventLoop` 会被多个 Channel 共享意味着什么风险？
> 14. 服务端为什么推荐两个 `EventLoopGroup`？一个 Group 会导致什么后果（连接超时）？
> 15. 入站 / 出站的定义？各自从 Pipeline 的哪一端开始传递？
> 16. `channel.write()` 与 `ctx.write()` 的区别（从尾部 vs 从下一个 handler）？
> 17. 入站和出站 handler 放在同一个 Pipeline 里为什么能工作（Netty 怎么跳过）？
> 18. Netty 的三个 Adapter 类是什么？"Adapter 自动转发事件"意味着什么？
> 19. 编码/解码各把什么转成什么？`ByteToMessageDecoder` / `MessageToByteEncoder` / `ProtobufEncoder` / `ProtobufDecoder` 分别做什么？
> 20. 解码器重写的是哪个方法？它如何把消息传给下一个 handler（`fireChannelRead`）？
> 21. `channelRead0(ChannelHandlerContext ctx, I msg)` 中泛型 `I` 的含义？业务处理的头号纪律是什么、为什么？
> 22. 切到 OIO 需要改哪两个类？业务 handler 要不要改？
> 23. 每个 Channel 分配哪两个组件？`ChannelConfig` 与 `ChannelPipeline` 各自的职责？
> 24. `ChannelHandler` 能做的 5 件事？
> 25. `Channel` 的 6 个常用方法（eventLoop/pipeline/isActive/localAddress/remoteAddress/write）分别返回什么？
> 26. `Channel` 为什么是线程安全的？多线程写同一个 buf 时为什么用 `buf.duplicate()`？
> 27. `ChannelFuture` + `ChannelFutureListener` 的标准写法（isSuccess / cause / printStackTrace）？
> 28. 四种传输的包名与底层基础？NIO 的选择器、OIO 的阻塞流？
> 29. Netty 的 "zero-file-copy" 具体省掉了哪一跳？
> 30. 四种传输的选型（OIO / NIO / Local / Embedded 各自场景）？
> 31. 原文有哪些编号缺失（1.3 / 2.1 / 4.3.4 正文）？有哪些笔误（`newChachedThreadPool`、`.Write successful.`、printStacktrace、"道处理"）？
> 32. 服务端示例端口与客户端示例端口分别是多少？为什么连不上？

## 相关笔记

- [[Netty]]
- [[JavaNIO]]
- **Selector**
- **Channel**
- **EventLoop**
- **ChannelPipeline**
- **ByteBuf**
- **Reactor**
- [[chapter5_1]]
- [[chapter5_2]]
- **Protobuf**
- **SSL**
- **TLS**
