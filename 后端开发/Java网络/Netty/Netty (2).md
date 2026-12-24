---
title: "Netty 权威指南"
source: 'Netty'
author: "李林锋"
tags:
  - 后端开发
  - Netty
  - 网络编程
  - NIO
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 89687
---

# Netty 权威指南

> [!abstract] 全局主线
> 本书的一条主线是：**从"能跑起来的 Demo"走到"能进生产的协议栈"**。
> - **应用篇（第 3~14 章）**：先用一个 TimeServer/TimeClient 建立对 `[[EventLoopGroup]]` + `ServerBootstrap`/`Bootstrap` 的手感；紧接着就撞上 **TCP 粘包拆包**，于是引出 Netty 的四种帧解码器（`LineBasedFrameDecoder` / `DelimiterBasedFrameDecoder` / `FixedLengthFrameDecoder` / `LengthFieldBasedFrameDecoder`）；再往上走是**序列化选型**（Java 原生 / Protobuf / Marshalling / MessagePack），然后是 **HTTP / WebSocket / UDP / 文件传输**四类场景，最后收束到一个完整的**私有协议栈**实战。
> - **原理篇（第 15~19 章）**：拆开 Netty 的四个核心抽象——`[[ByteBuf]]`、`Channel`+`Unsafe`、`[[ChannelPipeline]]`+`ChannelHandler`、`[[EventLoop]]`+`EventLoopGroup`、`Future`+`Promise`。
> - **架构篇（第 21 章）**：把前面所有零件装回去，回答"Netty 为什么快"——**Reactor 线程模型 + 无锁化串行设计 + 零拷贝 + 内存池**。
>
> 复习时抓三句话：① **Pipeline 是责任链，入站从头、出站从尾**；② **ByteBuf 靠引用计数，谁最后用谁 release**；③ **一个 Channel 绑定一个 EventLoop，全程单线程，所以 Handler 里不用加锁**。

> [!tip] 本书定位与复习策略
> 这是一本"源码 + 实战"型的书，第 15~19 章是内核，值得反复看；第 3~14 章是场景模板，面试与落地时直接照抄骨架。建议复习顺序：**15（ByteBuf）→ 17（Pipeline）→ 18（EventLoop）→ 19（Future）→ 16（Channel/Unsafe）→ 21（架构）**，再用 4/5（编解码）、14（私有协议）做收口。

## 目录概览

| 篇 | 章 | 主题 | 关键词 |
|---|---|---|---|
| 应用篇 | 第 3 章 | Netty 入门应用 | `ServerBootstrap`、`Bootstrap`、`ChannelInitializer`、Time 服务 |
| 应用篇 | 第 4 章 | TCP 粘包/拆包问题的解决之道 | `LineBasedFrameDecoder`、`LengthFieldBasedFrameDecoder` |
| 应用篇 | 第 5 章 | 分隔符和定长解码器的应用 | `DelimiterBasedFrameDecoder`、`FixedLengthFrameDecoder` |
| 应用篇 | 第 7 章 | Java 序列化 | `ObjectEncoder`/`ObjectDecoder`、`Serializable` |
| 应用篇 | 第 8 章 | Google Protobuf 编解码 | `ProtobufVarint32FrameDecoder`、`ProtobufEncoder` |
| 应用篇 | 第 10 章 | Netty HTTP 服务端开发 | `FullHttpRequest`、`ChunkedWriteHandler`、`FileRegion` |
| 应用篇 | 第 11 章 | WebSocket 协议开发 | `WebSocketServerProtocolHandler`、握手 |
| 应用篇 | 第 12 章 | UDP 协议开发 | `NioDatagramChannel`、`DatagramPacket` |
| 应用篇 | 第 13 章 | Netty 文件传输 | `ChunkedFile`、`FileRegion` 零拷贝 |
| 应用篇 | 第 14 章 | 私有协议栈开发 | Netty 协议栈、心跳、重连、链路关闭 |
| 原理篇 | 第 15 章 | ByteBuf 和相关辅助类 | readerIndex/writerIndex、池化、引用计数 |
| 原理篇 | 第 16 章 | Channel 和 Unsafe | `AbstractChannel`、`NioUnsafe`、`unsafe()` |
| 原理篇 | 第 17 章 | ChannelPipeline 和 ChannelHandler | 入站/出站、`@Sharable`、生命周期 |
| 原理篇 | 第 18 章 | EventLoop 和 EventLoopGroup | Reactor 模型、`ioRatio`、任务队列 |
| 原理篇 | 第 19 章 | Future 和 Promise | `ChannelFuture`、`ChannelPromise`、`sync()`/`addListener()` |
| 架构篇 | 第 21 章 | Netty 架构剖析 | 无锁化、零拷贝、内存池 |

---

## 应用篇：从 Demo 到协议栈

### 第 3 章 Netty 入门应用

> [!abstract] 本章主线
> 用一个**"查询时间"（Time）服务**打通 Netty 的骨架：服务端 `TimeServer`（`NioEventLoopGroup` × 2 + `ServerBootstrap` + `NioServerSocketChannel`），客户端 `TimeClient`（`NioEventLoopGroup` × 1 + `Bootstrap` + `NioSocketChannel`）。本章最重要的不是业务，而是**记住这两段骨架代码**——后面 12 章全部是往它的 `ChannelPipeline` 里插不同的 Handler。

> [!info] 原文完整性说明
> 本次语料中第 3 章**只包含 3.2、3.3 两节**（3.1 开发环境/3.4 运行打包等小节未出现在语料中），此处如实标注，不补写。

#### 3.2 Netty 服务端开发

**服务端启动五步（骨架代码，必须手敲一遍）**

```java
public class TimeServer {
    public void bind(int port) throws Exception {
        /*
         * 1. 配置服务端的 NIO 线程组：
         *    NioEventLoopGroup 就是 Reactor 线程组，内含一组 NIO 线程，专门处理网络事件。
         *    这里创建两个：
         *      bossGroup   —— 负责接收客户端连接（accept）
         *      workerGroup —— 负责 SocketChannel 的网络读写（read/write）
         */
        EventLoopGroup bossGroup = new NioEventLoopGroup();
        EventLoopGroup workerGroup = new NioEventLoopGroup();
        try {
            // 2. ServerBootstrap：NIO 服务端的启动辅助类（门面/装配器）
            ServerBootstrap b = new ServerBootstrap();
            /*
             * 3. 装配参数：
             *    group(boss, worker)  —— 把两个线程组传进去
             *    channel(...)         —— 指定 Channel 类型，等价于 JDK 的 ServerSocketChannel
             *    option(...)          —— 配置 NioServerSocketChannel 的 TCP 参数
             *    childHandler(...)    —— 绑定 I/O 事件处理类，等价于 Reactor 模式中的 Handler
             */
            b.group(bossGroup, workerGroup)
                .channel(NioServerSocketChannel.class)
                .option(ChannelOption.SO_BACKLOG, 1024)   // 等待 accept 的队列长度
                .childHandler(new ChildChannelHandler());  // 注意：是 childHandler，作用于已接入的客户端连接
            /*
             * 4. 绑定端口并同步等待成功；ChannelFuture 类似 JDK 的 Future，用于异步操作的通知回调，
             *    sync() = 同步阻塞等待绑定完成
             */
            ChannelFuture f = b.bind(port).sync();
            // 5. 等待服务端监听端口关闭；sync() 阻塞，链路关闭后 main 才退出
            f.channel().closeFuture().sync();
        } finally {
            // 优雅退出，释放线程池资源
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }

    // ChildChannelHandler：为每条新接入的连接初始化它的 ChannelPipeline
    private class ChildChannelHandler extends ChannelInitializer<SocketChannel> {
        @Override
        protected void initChannel(SocketChannel arg0) throws Exception {
            arg0.pipeline().addLast(new TimeServerHandler());
        }
    }

    public static void main(String[] args) throws Exception {
        int port = 8080;   // 默认端口，可被 args[0] 覆盖；解析失败则用默认值
        if (args != null && args.length > 0) {
            try {
                port = Integer.valueOf(args[0]);
            } catch (NumberFormatException e) {
                // 采用默认值
            }
        }
        new TimeServer().bind(port);
    }
}
```

> [!note] `ServerBootstrap` 的四个装配方法与作用对象
> | 方法 | 作用对象 | 语义 |
> |---|---|---|
> | `group(boss, worker)` | 父 Channel + 子 Channel | 父用于 accept，子用于 read/write |
> | `channel(Class)` | 父 Channel | `NioServerSocketChannel` / `EpollServerSocketChannel` / `OioServerSocketChannel` |
> | `option(key, value)` | **父 Channel**（监听套接字） | `SO_BACKLOG`、`SO_REUSEADDR` |
> | `childOption(key, value)` | **子 Channel**（客户端连接） | `TCP_NODELAY`、`SO_KEEPALIVE`、`SO_SNDBUF/RCVBUF` |
> | `handler(...)` | 父 Channel 的 Pipeline | 处理 accept 相关事件（用得少） |
> | `childHandler(...)` | 子 Channel 的 Pipeline | **业务 Handler 都装在这里** |
>
> 一句话记忆：**凡是 `child` 前缀的，作用对象都是"被 accept 出来的那条客户端连接"**。

**服务端业务 Handler**

```java
/** 继承 ChannelHandlerAdapter，用于对网络事件进行读写 */
public class TimeServerHandler extends ChannelHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        // 转成 Netty 的 ByteBuf（类似 JDK 的 ByteBuffer）
        ByteBuf buf = (ByteBuf) msg;
        // readableBytes() 获取缓冲区可读字节数，据此创建 byte 数组
        byte[] req = new byte[buf.readableBytes()];
        // readBytes() 把缓冲区字节复制到新建的 byte 数组中
        buf.readBytes(req);
        String body = new String(req, "UTF-8");
        System.out.println("The time server receive order : " + body);
        String currentTime = "QUERY TIME ORDER".equalsIgnoreCase(body)
                ? new java.util.Date(System.currentTimeMillis()).toString()
                : "BAD ORDER";                       // 非法指令返回 BAD ORDER
        ByteBuf resp = Unpooled.copiedBuffer(currentTime.getBytes());
        // 异步发送应答消息给客户端（只是放入发送缓冲数组，尚未真正写出）
        ctx.write(resp);
    }

    @Override
    public void channelReadComplete(ChannelHandlerContext ctx) throws Exception {
        /*
         * flush() 的作用：把消息发送队列中的消息真正写入 SocketChannel 发给对方。
         * 从性能考虑，为了防止频繁唤醒 Selector 进行消息发送，Netty 的 write() 并不直接写入
         * SocketChannel，而只是把待发送消息放到发送缓冲数组中，再由 flush() 一次性刷出。
         */
        ctx.flush();
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        // 发生异常时关闭 ChannelHandlerContext，释放资源
        ctx.close();
    }
}
```

> [!warning] 易错点：`write()` 不等于发送成功
> `ctx.write(msg)` **只把消息放进发送缓冲数组**，不刷到 Socket；必须 `ctx.flush()`（或直接用 `writeAndFlush`）。
> 典型坑：只调 `write()` 然后方法返回，客户端永远收不到响应；或者每条消息都 write+flush，导致频繁唤醒 `Selector`、系统调用暴涨。正确做法是**批量 write，最后统一 flush**（即本章 `channelRead` 写、`channelReadComplete` 刷的写法）。

#### 3.3 Netty 客户端开发

```java
public class TimeClient {
    public void connect(int port, String host) throws Exception {
        // 配置客户端 NIO 线程组（客户端只需要一个 group）
        EventLoopGroup group = new NioEventLoopGroup();
        try {
            Bootstrap b = new Bootstrap();   // 客户端启动辅助类
            b.group(group)
             .channel(NioSocketChannel.class)
             .option(ChannelOption.TCP_NODELAY, true)   // 关闭 Nagle 算法，小报文立即发送
             // 初始化时把 ChannelHandler 设置到 ChannelPipeline，用于处理网络 I/O 事件
             .handler(new ChannelInitializer<SocketChannel>() {
                 @Override
                 public void initChannel(SocketChannel ch) throws Exception {
                     ch.pipeline().addLast(new TimeClientHandler());
                 }
             });
            // 发起异步连接操作，sync() 同步等待连接成功
            ChannelFuture f = b.connect(host, port).sync();
            // 等待客户端链路关闭
            f.channel().closeFuture().sync();
        } finally {
            // 优雅退出，释放 NIO 线程组
            group.shutdownGracefully();
        }
    }

    public static void main(String[] args) throws Exception {
        int port = 8080;
        if (args != null && args.length > 0) {
            try {
                port = Integer.valueOf(args[0]);
            } catch (NumberFormatException e) {
                // 采用默认值
            }
        }
        new TimeClient().connect(port, "127.0.0.1");
    }
}

public class TimeClientHandler extends ChannelHandlerAdapter {
    private static final Logger logger =
            Logger.getLogger(TimeClientHandler.class.getName());
    private final ByteBuf firstMessage;

    public TimeClientHandler() {
        byte[] req = "QUERY TIME ORDER".getBytes();
        firstMessage = Unpooled.buffer(req.length);   // 在构造期就准备好首帧请求
        firstMessage.writeBytes(req);
    }

    /*
     * 客户端与服务端 TCP 链路建立成功后，Netty 的 NIO 线程会回调 channelActive()，
     * 在这里发送查询时间的指令：writeAndFlush = write 到缓冲数组 + 立即刷出
     */
    @Override
    public void channelActive(ChannelHandlerContext ctx) {
        ctx.writeAndFlush(firstMessage);
    }

    // 服务端返回应答消息时回调
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        ByteBuf buf = (ByteBuf) msg;
        byte[] req = new byte[buf.readableBytes()];
        buf.readBytes(req);
        String body = new String(req, "UTF-8");
        System.out.println("Now is : " + body);
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        // 释放资源
        logger.warning("Unexpected exception from downstream : " + cause.getMessage());
        ctx.close();
    }
}
```

> [!note] 服务端 vs 客户端骨架对比（必背）
> | 对比项 | 服务端 `ServerBootstrap` | 客户端 `Bootstrap` |
> |---|---|---|
> | 线程组 | 2 个：`bossGroup` + `workerGroup` | 1 个：`group` |
> | 启动方法 | `bind(port).sync()` | `connect(host, port).sync()` |
> | Channel 类型 | `NioServerSocketChannel` | `NioSocketChannel` |
> | Handler 装配方法 | `childHandler(...)`（还有 `handler()`） | `handler(...)`（无 child） |
> | TCP 参数 | `option(SO_BACKLOG, 1024)` | `option(TCP_NODELAY, true)` |
> | 典型收尾 | `closeFuture().sync()` + `shutdownGracefully()` | 同 |

> [!note] `ChannelHandlerAdapter` 的三个回调时机
> 1. `channelActive` —— **TCP 链路建立成功后**触发（客户端常在此发首帧请求）；
> 2. `channelRead` —— 收到对端数据触发，参数 `msg` 就是上一个 Handler 传下来的对象（无解码器时是 `[[ByteBuf]]`）；
> 3. `channelReadComplete` —— 本次读事件处理完触发，习惯在此统一 `flush()`；
> 4. `exceptionCaught` —— 异常时触发，**必须处理**（至少 `ctx.close()`），否则异常沿 Pipeline 一路抛到尾，Netty 只会打 WARN 日志，连接可能悬着不关。

> [!question] 第 3 章自测
> 1. 为什么服务端要建两个 `NioEventLoopGroup`？只用一个行不行？
> 2. `option()` 和 `childOption()` 的区别是什么？`TCP_NODELAY` 该用哪个设？
> 3. `ctx.write()` 之后数据一定发到对端了吗？为什么 Netty 要这么设计？
> 4. 客户端为什么在 `channelActive()` 里发请求，而不是在 `channelRead()` 里？
> 5. 忘记 `shutdownGracefully()` 会怎样？

> [!warning] 本章的隐藏 bug（复习时值得停下来想）
> 这个 Time 服务**没有解码器**，`channelRead` 直接把 `ByteBuf` 当完整报文解析。单次小报文没问题，但报文一旦被**粘包/拆包**，就会解析出错——这正是第 4 章要解决的问题。

---

### 第 4 章 TCP 粘包/拆包问题的解决之道

> [!abstract] 本章主线
> TCP 是**字节流协议**，不理解"消息"边界，因此必须由**上层应用协议**自己划分帧。Netty 的解法是把"划分帧"这件事抽成一个**解码器 Handler**，插在 `[[ChannelPipeline]]` 的最前面，业务 Handler 拿到的就已经是完整的一帧。本章讲透 `LineBasedFrameDecoder` + `StringDecoder` 组合。

> [!info] 原文完整性说明
> 语料中本章包含 **4.1 / 4.1.1 / 4.1.2 / 4.1.3 / 4.3 / 4.3.4**；**4.2（未考虑粘包导致功能异常的演示）、4.3.1~4.3.3（运行与结果分析）未出现在语料中**，如实标注，不补写。

#### 4.1 TCP 粘包/拆包

一个完整的包**可能被 TCP 拆成多个包发送**，也可能**把多个小包封装成一个大数据包发送**——这就是 TCP **粘包拆包** 问题。

##### 4.1.1 TCP 粘包/拆包问题说明

假设客户端分别发送两个数据包 `D1` 和 `D2` 给服务端，由于服务端**一次读取到的字节数是不确定的**，可能存在 4 种情况：

```
Client ------------------------------------- Server

  |D2|        |D1|          ① 分两次读到两个独立数据包（无粘包/拆包）
      |D2|D1|               ② 一次收到两个包粘在一起 —— TCP 粘包
  |D2_2|  |D2_1|D1|         ③ 第一次读到完整 D1 + D2 的一部分，第二次读到 D2 剩余 —— TCP 拆包
  |D2|D1_2|   |D1_1|        ④ 第一次读到 D1 的一部分 D1_1，第二次读到 D1 剩余 D1_2 + 完整 D2
```

| 编号 | 服务端读取情况 | 术语 |
|---|---|---|
| ① | 分两次读到 D1、D2，各自独立 | 正常 |
| ② | 一次读到 D1+D2 粘在一起 | **TCP 粘包** |
| ③ | 第一次读到完整 D1 + D2 部分，第二次读到 D2 剩余 | **TCP 拆包** |
| ④ | 第一次读到 D1 部分（D1_1），第二次读到 D1 剩余（D1_2）+ 完整 D2 | **TCP 拆包** |

> [!note] 第 ⑤ 种情况（容易漏记）
> 如果 **TCP 接收滑窗非常小**，而 `D1`、`D2` 又比较大，服务端可能要**分多次**才能收完 D1 和 D2，期间发生**多次拆包**。

##### 4.1.2 TCP 粘包/拆包发生的原因

| # | 原因 | 说明 |
|---|---|---|
| ① | **程序 `write()` 写入的字节大小 > 套接口发送缓冲区大小** | 一次 write 装不下，只能分批发 |
| ② | **进行 MSS 大小的 TCP 分段** | MSS = TCP 层最大报文段长度，超过就分段 |
| ③ | **以太网帧的 payload 大于 MTU，进行 IP 分片** | MTU = 链路层最大传输单元，超过就在 IP 层分片 |

> [!note] MSS 与 MTU 的关系（复习时补）
> `MSS = MTU - IP 头（20B） - TCP 头（20B）`，以太网 MTU = 1500 → MSS ≈ 1460 字节。所以"应用层以为的一次写"和"网络上真正的一帧"从来不是一回事。

##### 4.1.3 粘包问题解决策略

由于**底层的 TCP 无法理解上层的业务数据**，这个问题只能靠**上层的应用协议栈设计**解决：

| 策略 | 做法 | 对应 Netty 解码器 |
|---|---|---|
| ① 消息定长 | 每个报文固定长度（如 200 字节），不够补空格 | `FixedLengthFrameDecoder` |
| ② 包尾加回车换行符 | 以 `\n` 或 `\r\n` 作为消息结束标识 | `LineBasedFrameDecoder` |
| ③ 特殊分隔符 | 以约定的分隔符作为消息结束标识 | `DelimiterBasedFrameDecoder` |
| ④ 消息头 + 消息体 | 消息头里带**消息总长度**字段，通常用**第一个字段 int32** 表示 | `LengthFieldBasedFrameDecoder` |

> [!tip] 工业界选型直觉
> ② ③ 适合**文本协议**（telnet、Redis 的 RESP、FTP）；④ 是**二进制私有协议的主流做法**（第 14 章私有协议栈用的就是它）；① 最简单但浪费带宽，只在定长场景中用。

#### 4.3 利用 LineBasedFrameDecoder 解决 TCP 粘包问题

为了解决 TCP 粘包/拆包导致的**半包读写**问题，Netty 默认提供了**多种解码器**用于处理半包。

> [!warning] 原文笔误标注
> 原书此处写作 `LineBaseFrameDecoder`（少了一个 `d`），**真实类名是 `LineBasedFrameDecoder`**，下文统一用正确类名。

**服务端改造：在 Pipeline 最前面插入两个解码器**

```java
private class ChildChannelHandler extends ChannelInitializer<SocketChannel> {
    @Override
    protected void initChannel(SocketChannel arg0) throws Exception {
        /** 新增两个解码器：顺序很重要 —— 先分帧，再转字符串 */
        arg0.pipeline().addLast(new LineBasedFrameDecoder(1024)); // 单行最大长度 1024，按 \n / \r\n 切帧
        arg0.pipeline().addLast(new StringDecoder());             // 把 ByteBuf 转成 String
        arg0.pipeline().addLast(new TimeServerHandler());         // 业务 Handler
    }
}
```

**TimeServerHandler 随之简化（不再关心半包）**

```java
public class TimeServerHandler extends ChannelHandlerAdapter {

    private int counter;   // 统计收到的请求条数，用来验证"一帧一条"

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        // msg 就是删除回车换行符之后的请求消息，不需要额外处理读半包问题
        String body = (String) msg;
        System.out.println("The time server receive order : " + body
                + " ; the counter is : " + ++counter);
        String currentTime = "QUERY TIME ORDER".equalsIgnoreCase(body)
                ? new java.util.Date(System.currentTimeMillis()).toString()
                : "BAD ORDER";
        // 应答也必须以换行符结尾，否则对端的 LineBasedFrameDecoder 切不出帧
        currentTime = currentTime + System.getProperty("line.separator");
        ByteBuf resp = Unpooled.copiedBuffer(currentTime.getBytes());
        ctx.writeAndFlush(resp);   // 直接 writeAndFlush，不再拆成 write + flush
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        ctx.close();
    }
}
```

**客户端改造：Pipeline 对称地加同样的两个解码器**

```java
.handler(new ChannelInitializer<SocketChannel>() {
    @Override
    public void initChannel(SocketChannel ch) throws Exception {
        // 与服务端一样，增加这两个解码器
        ch.pipeline().addLast(new LineBasedFrameDecoder(1024));
        ch.pipeline().addLast(new StringDecoder());
        ch.pipeline().addLast(new TimeClientHandler());
    }
});
```

> [!note] 结论
> 对使用者而言，**只需要把 `LineBasedFrameDecoder` 和 `StringDecoder` 加进 Pipeline**，就不会再出现"读半包"或"读多包"问题。

> [!warning] 原文矛盾标注（复习时注意，别照抄）
> 语料中第 4 章客户端代码有两处与改造目标不一致，**属原文/摘录矛盾，此处如实标注**：
> 1. `TimeClientHandler.channelRead()` 里仍是 `ByteBuf buf = (ByteBuf) msg;`，但 Pipeline 里已经加了 `StringDecoder`，实际传下来的 `msg` 是 `String` —— **会抛 `ClassCastException`**。正确写法应为 `String body = (String) msg;`。
> 2. 构造的首帧 `firstMessage = Unpooled.buffer(req.length)` 写入的是 `"QUERY TIME ORDER"`，**没有追加行分隔符**；而对端用 `LineBasedFrameDecoder` 切帧，收不到换行符就一直不输出帧。正确写法应追加 `System.getProperty("line.separator")`。
> 服务端侧则正确地在应答末尾追加了 `line.separator`——两份代码不对称，复习时以**服务端写法为准**。

##### 4.3.4 LineBasedFrameDecoder 和 StringDecoder 原理

| 解码器 | 原理 | 要点 |
|---|---|---|
| `LineBasedFrameDecoder` | **遍历 `ByteBuf` 中的可读字节**，判断是否有 `\n` 或 `\r\n`；如果有，就以此位置为结束位置，从可读索引到结束位置区间的字节组成一行 | ① 以**换行符**为结束标志；② 支持**携带结束符**或**不携带结束符**两种解码方式；③ 支持配置**单行最大长度**；④ **连续读到最大长度仍未发现换行符就抛异常**，并忽略掉之前读到的异常码流 |
| `StringDecoder` | 把接收到的对象**转换成字符串** | 通常紧跟在帧解码器之后 |

> [!warning] `LineBasedFrameDecoder` 的"最大长度"是防护栏，不是缓冲区大小
> `new LineBasedFrameDecoder(1024)` 里的 1024 是**单行最大长度**，而不是缓冲区容量。超过它仍无换行符 → 抛 `TooLongFrameException` 并丢弃已读字节，这是**防止恶意超长行把内存打爆**的关键措施。设得过大等于没设。

> [!info] 建议复习原书图表：4.1.1 节「客户端发送 D1/D2，服务端四种读取情况」示意图
> 一句话概括：该图把"字节流没有消息边界"这一抽象事实画成 ④ 种读取组合；
> 核心结论是**服务端一次 read 到的字节数与发送端一次 write 的次数毫无对应关系**，所以帧边界只能由应用层定义。

> [!question] 第 4 章自测
> 1. 粘包/拆包的三个底层原因分别是什么？MSS 和 MTU 差多少字节？
> 2. 上层四种解决策略各自对应哪个 Netty 解码器？
> 3. `LineBasedFrameDecoder` 遍历什么？支持哪两种解码方式？超长怎么处理？
> 4. 为什么 `StringDecoder` 必须放在帧解码器**后面**？
> 5. 服务端应答为什么要补 `line.separator`？

---

### 第 5 章 分隔符和定长解码器的应用

> [!abstract] 本章主线
> 第 4 章讲了"换行符"这一种特殊分隔符，本章把它推广到**任意分隔符**（`DelimiterBasedFrameDecoder`）与**定长帧**（`FixedLengthFrameDecoder`），用同一个 Echo 服务做演示。要点：**构造参数含义 + 半包缓存拼包机制**。

#### 5.1 DelimiterBasedFrameDecoder 应用开发

用于**自动完成以分隔符作为码流结束标识的消息的解码**。

```java
public class EchoServer {
    public void bind(int port) throws Exception {
        // 配置服务端的 NIO 线程组
        EventLoopGroup bossGroup = new NioEventLoopGroup();
        EventLoopGroup workerGroup = new NioEventLoopGroup();
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
                .channel(NioServerSocketChannel.class)
                .option(ChannelOption.SO_BACKLOG, 100)
                .handler(new LoggingHandler(LogLevel.INFO))   // 父 Channel 的 Handler：打印日志
                .childHandler(new ChannelInitializer<SocketChannel>() {
                    @Override
                    public void initChannel(SocketChannel ch) throws Exception {
                        ByteBuf delimiter = Unpooled.copiedBuffer("$_".getBytes());
                        /*
                         * DelimiterBasedFrameDecoder 构造函数：
                         *   第一个参数 = 单条消息的最大长度；到达该长度仍未找到分隔符，
                         *               就抛出 TooLongFrameException，
                         *               防止由于异常码流丢失分隔符导致内存溢出
                         *   第二个参数 = 分隔符 ByteBuf 对象
                         */
                        ch.pipeline().addLast(new DelimiterBasedFrameDecoder(1024, delimiter));
                        ch.pipeline().addLast(new StringDecoder());
                        ch.pipeline().addLast(new EchoServerHandler());
                    }
                });
            // 绑定端口，同步等待成功
            ChannelFuture f = b.bind(port).sync();
            // 等待服务端监听端口关闭
            f.channel().closeFuture().sync();
        } finally {
            // 优雅退出，释放线程池资源
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}

public class EchoServerHandler extends ChannelHandlerAdapter {
    int counter = 0;

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        // msg 经过解码，得到的是一个完整消息包
        String body = (String) msg;
        System.out.println("This is " + ++counter + " times receive client : [" + body + "]");
        body += "$_";                                        // 回显时把分隔符补回去
        ByteBuf echo = Unpooled.copiedBuffer(body.getBytes());
        ctx.writeAndFlush(echo);
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        cause.printStackTrace();
        ctx.close();   // 发生异常，关闭链路
    }
}
```

客户端类似，**加入 `DelimiterBasedFrameDecoder` 即可**。

> [!note] `DelimiterBasedFrameDecoder` 构造参数小结
> | 参数 | 位置 | 含义 |
> |---|---|---|
> | `maxFrameLength` | 第 1 个（例：1024） | 单条消息最大长度；超限且未找到分隔符 → `TooLongFrameException` |
> | `delimiter`（`ByteBuf...`） | 第 2 个（例：`$_`） | 分隔符，可传**多个**（变长参数），任意一个命中即切帧 |

> [!warning] 原文笔误标注
> 原书正文写"下面的例子使用 **`_$`** 作为分隔符"，但**代码中创建的是 `"$_"`**（`Unpooled.copiedBuffer("$_".getBytes())`），Handler 回显时补的也是 `"$_"`。
> **以代码为准：分隔符是 `$_`**，正文为笔误（顺序写反）。

> [!warning] 数值不一致标注
> 本章 `SO_BACKLOG` 用的是 **100**，第 3、4 章用的是 **1024**。这不是矛盾（参数本就随场景定），但复习时别把它记成"固定值"——`SO_BACKLOG` 只是 accept 队列长度的经验取值。

> [!note] 本章多出来的一个小技巧：`LoggingHandler`
> `b.handler(new LoggingHandler(LogLevel.INFO))` 挂在**父 Channel** 上，用来把 accept/读写事件打日志，调试 Pipeline 时非常有用（能看到事件在链上怎么走）。

#### 5.2 FixedLengthFrameDecoder

它是**固定长度解码器**，能够按照**指定的长度**对消息进行自动解码，使用者**不需要再考虑 TCP 的粘包/拆包问题**。

##### 5.2.1 服务器端开发

```java
ServerBootstrap b = new ServerBootstrap();
b.group(bossGroup, workerGroup)
    .channel(NioServerSocketChannel.class)
    .option(ChannelOption.SO_BACKLOG, 100)
    .handler(new LoggingHandler(LogLevel.INFO))
    .childHandler(new ChannelInitializer<SocketChannel>() {
        @Override
        public void initChannel(SocketChannel ch) throws Exception {
            // 按固定长度 20 字节切帧
            ch.pipeline().addLast(new FixedLengthFrameDecoder(20));
            ch.pipeline().addLast(new StringDecoder());
            ch.pipeline().addLast(new EchoServerHandler());
        }
    });

public class EchoServerHandler extends ChannelHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        System.out.println(msg);   // msg 已是解码后的完整的一条（定长 20 字节）字符串
    }
}
```

> [!note] 定长解码器的核心机制
> 利用 `FixedLengthFrameDecoder`，**无论一次接收到多少数据**，它都会按照构造函数中设置的固定长度进行解码；
> **如果是半包消息，`FixedLengthFrameDecoder` 会缓存半包消息并等待下一个包到达后进行拼包，直到读取到一个完整的包**。

> [!warning] 原文摘录瑕疵标注
> 5.2.1 的代码块里仍然保留了上一节的 `ByteBuf delimiter = Unpooled.copiedBuffer("$_".getBytes())` 以及 `DelimiterBasedFrameDecoder` 的构造函数注释，但实际装配的是 `FixedLengthFrameDecoder(20)` —— 这是**复制粘贴残留**，与本节无关，复习时忽略这段残留即可。

> [!note] 四种帧解码器横向对比（第 4 + 5 章合起来看）
> | 解码器 | 切帧依据 | 关键构造参数 | 适用场景 | 不足 |
> |---|---|---|---|---|
> | `LineBasedFrameDecoder` | `\n` / `\r\n` | `maxLength` | 文本行协议（telnet） | 只能是换行符；不支持自定义 |
> | `DelimiterBasedFrameDecoder` | 任意分隔符（可多个） | `maxFrameLength`, `delimiter...` | 文本协议、自定义结束符 | 需**转义**正文里出现的分隔符 |
> | `FixedLengthFrameDecoder` | 固定字节数 | `frameLength`（例 20） | 定长报文 | 不够长要补位，**浪费带宽** |
> | `LengthFieldBasedFrameDecoder` | 头里的长度字段 | `maxFrameLength`, `lengthFieldOffset`, `lengthFieldLength`, `lengthAdjustment`, `initialBytesToStrip` | **二进制私有协议（主流）** | 参数多，需画图算偏移 |

> [!question] 第 5 章自测
> 1. `DelimiterBasedFrameDecoder` 的两个构造参数各是什么含义？超限时抛什么异常？
> 2. 为什么分隔符解码器必须设"单条最大长度"？不设会怎样？
> 3. `FixedLengthFrameDecoder` 遇到半包怎么处理？
> 4. `handler()` 与 `childHandler()` 在本章分别挂了什么？
> 5. 正文说分隔符是 `_$`、代码写 `$_`，以哪个为准？

---

### 第 7 章 Java 序列化

> [!abstract] 本章主线
> 用 Netty 自带的 `ObjectEncoder` / `ObjectDecoder` 完成 **POJO 直通**（业务 Handler 直接收 `SubscribeReq`、直接写 `SubscribeResp`），彻底告别手搓 `ByteBuf`。重点：`ObjectDecoder` 的**最大字节数**与 **`ClassResolvers`** 两个参数。

> [!info] 原文完整性说明
> 语料中本章仅含 **7.1 Netty Java 序列化服务端开发**（含客户端代码），**7.2 及之后小节未出现在语料中**，如实标注，不补写。

#### 7.1 Netty Java 序列化服务端开发

使用 Netty 的 `ObjectEncoder` 和 `ObjectDecoder` 对**订购请求**和**应答消息**进行序列化。

**POJO（必须实现 `Serializable`，并显式声明 `serialVersionUID`）**

```java
public class SubscribeReq implements Serializable {
    /** 默认的序列号 ID */
    private static final long serialVersionUID = 1L;
    private int subReqID;
    private String userName;
    private String productName;
    private String phoneNumber;
    private String address;
    // ... getter/setter
}

public class SubscribeResp implements Serializable {
    /** 默认序列 ID */
    private static final long serialVersionUID = 1L;
    private int subReqID;
    private int respCode;
    private String desc;
    // ... getter/setter
}
```

**服务端：Pipeline = ObjectDecoder → ObjectEncoder → 业务 Handler**

```java
public class SubReqServer {
    public void bind(int port) throws Exception {
        EventLoopGroup bossGroup = new NioEventLoopGroup();
        EventLoopGroup workerGroup = new NioEventLoopGroup();
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
                .channel(NioServerSocketChannel.class)
                .option(ChannelOption.SO_BACKLOG, 100)
                .handler(new LoggingHandler(LogLevel.INFO))
                .childHandler(new ChannelInitializer<SocketChannel>() {
                    @Override
                    public void initChannel(SocketChannel ch) {
                        /*
                         * ObjectDecoder：负责对实现 Serializable 的 POJO 对象进行解码。
                         * 它有多个构造函数，支持不同的 ClassResolvers；
                         * 这里使用 weakCachingConcurrentResolver 创建线程安全的 WeakReferenceMap
                         * 对类加载器进行缓存，支持多线程并发访问，当虚拟机内存不足时会释放缓存中的内存。
                         * 为了防止异常码流和解码错位导致的内存溢出，
                         * 这里把单个对象最大序列化后的字节数组长度设置为 1M。
                         */
                        ch.pipeline().addLast(new ObjectDecoder(1024 * 1024,
                                ClassResolvers.weakCachingConcurrentResolver(
                                        this.getClass().getClassLoader())));
                        /* ObjectEncoder：自动对实现 Serializable 的 POJO 编码 */
                        ch.pipeline().addLast(new ObjectEncoder());
                        ch.pipeline().addLast(new SubReqServerHandler());
                    }
                });
            ChannelFuture f = b.bind(port).sync();
            f.channel().closeFuture().sync();
        } finally {
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}

public class SubReqServerHandler extends ChannelHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        // 接收到的消息已被自动解码为 SubscribeReq
        SubscribeReq req = (SubscribeReq) msg;
        if ("Lilinfeng".equalsIgnoreCase(req.getUserName())) {
            System.out.println("Service accept client subscrib req : [" + req.toString() + "]");
            ctx.writeAndFlush(resp(req.getSubReqID()));   // 直接写 POJO，由 ObjectEncoder 编码
        }
    }

    private SubscribeResp resp(int subReqID) {
        SubscribeResp resp = new SubscribeResp();
        resp.setSubReqID(subReqID);
        resp.setRespCode(0);
        resp.setDesc("Netty book order succeed, 3 days later, sent to the designated address");
        return resp;
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        cause.printStackTrace();
        ctx.close();   // 发生异常，关闭链路
    }
}
```

**客户端：Pipeline 对称，但用的是 `cacheDisabled`**

```java
public class SubReqClient {
    public void connect(int port, String host) throws Exception {
        EventLoopGroup group = new NioEventLoopGroup();
        try {
            Bootstrap b = new Bootstrap();
            b.group(group).channel(NioSocketChannel.class)
                .option(ChannelOption.TCP_NODELAY, true)
                .handler(new ChannelInitializer<SocketChannel>() {
                    @Override
                    public void initChannel(SocketChannel ch) throws Exception {
                        // 客户端用 cacheDisabled：不做类加载器缓存，单个对象上限 1024 字节
                        ch.pipeline().addLast(new ObjectDecoder(1024,
                                ClassResolvers.cacheDisabled(this.getClass().getClassLoader())));
                        ch.pipeline().addLast(new ObjectEncoder());
                        ch.pipeline().addLast(new SubReqClientHandler());
                    }
                });
            ChannelFuture f = b.connect(host, port).sync();
            f.channel().closeFuture().sync();
        } finally {
            group.shutdownGracefully();
        }
    }
}
```

> [!note] `ObjectDecoder` 的两个构造参数
> | 参数 | 示例值 | 作用 |
> |---|---|---|
> | `maxObjectSize` | 服务端 `1024*1024`（1M），客户端 `1024` | **单个对象序列化后的最大字节数**；超限抛异常，防止异常码流 / 解码错位导致**内存溢出** |
> | `ClassResolvers` | `weakCachingConcurrentResolver` / `cacheDisabled` | 决定**如何把字节流里的类名解析成 `Class`**，即类加载器缓存策略 |

> [!note] `ClassResolvers` 三种策略对比
> | 策略 | 语义 | 适用场景 |
> |---|---|---|
> | `weakCachingConcurrentResolver(cl)` | 用**线程安全的 `WeakReferenceMap`** 缓存类加载器；支持多线程并发访问；**JVM 内存不足时释放缓存** | 服务端（并发高、内存敏感）—— 本章服务端选它 |
> | `cacheDisabled(cl)` | **不做缓存**，每次都重新解析 | 客户端 / 类不多的场景 —— 本章客户端选它 |
> | `weakCachingResolver(cl)` | 弱引用缓存（非并发版） | 单线程场景 |

> [!warning] 易错点：服务端与客户端的 `maxObjectSize` 不必一致，但都别设成无限
> 本章服务端 1M、客户端 1024 字节。**这个参数是"防护栏"**：Java 原生序列化在解码时先读长度再分配数组，如果对端伪造一个超大长度，服务端会直接 OOM。生产环境一定要设，并按业务最大报文留余量。

> [!warning] Java 原生序列化的硬伤（本书后续章节给出的选型结论，复习时记住）
> | 问题 | 说明 |
> |---|---|
> | **无法跨语言** | 字节流是 Java 私有格式，异构系统（C++/Go/前端）无法解析 |
> | **码流体积大** | 序列化后含大量类元信息，体积远大于二进制方案 |
> | **性能差** | 反射 + 元信息写入，序列化/反序列化耗时高 |
> | **兼容性脆弱** | 增删字段容易 `InvalidClassException`，靠 `serialVersionUID` 也只是"能连上"而非"能演进" |
>
> 结论：**内部 toy 项目可用，跨语言 / 高性能 / 长期演进的中间件一律换 Protobuf/Marshalling/MessagePack**（见第 8 章）。

> [!question] 第 7 章自测
> 1. `ObjectDecoder` 的两个参数分别防的是什么风险？
> 2. `weakCachingConcurrentResolver` 为什么适合服务端？它靠什么保证内存可回收？
> 3. 为什么本章服务端和客户端用了不同的 `ClassResolvers`？
> 4. POJO 必须满足什么条件才能被 `ObjectEncoder` 编码？

---

### 第 8 章 Google Protobuf 编解码

> [!abstract] 本章主线
> 用 **Protobuf** 替换第 7 章的 Java 原生序列化。Netty 侧的关键认知：**`ProtobufDecoder` 只负责解码，不管半包**，所以 Pipeline 里必须在它前面加一个**帧解码器**（`ProtobufVarint32FrameDecoder`），出站侧对应加 `ProtobufVarint32LengthFieldPrepender`。

#### 8.1 Protobuf 入门

> [!note] Protobuf 的五个优点（原文列举，逐条记住）
> | # | 优点 |
> |---|---|
> | ① | **跨语言** |
> | ② | **编码后消息小**（码流体积小） |
> | ③ | **编解码性能高** |
> | ④ | 支持定义**可选（optional）和必须（required）字段** |
> | ⑤ | **结构化一次，到处使用**：通过代码生成工具自动生成不同语言版本的源代码；甚至可以使用**不同版本的数据结构**进行传递，实现数据结构的**前向兼容** |

##### 8.1.1 Protobuf 开发环境搭建

在 Windows 上使用 **`protoc.exe`** 根据 `.proto` 文件生成 Java 源代码，并在工程中加入 **`protobuf-java-xxx.jar`** 包。

> [!tip] 复习时补的落地步骤
> 1. 写 `.proto`（定义 `message`）→ 2. `protoc --java_out=. xxx.proto` 生成 Java 类 → 3. 工程引入对应版本的 `protobuf-java` → 4. 用生成的 `XxxProto.SubscribeReq.newBuilder()` 构造对象。**生成的类版本必须与 jar 包版本一致**，否则报 `UninitializedMessageException` / 版本不兼容。

##### 8.1.2 Protobuf 编解码开发

根据 `.proto` 生成的 POJO（`SubscribeReqProto`、`SubscribeRespProto`）已加入工程。

```java
public class TestSubscribeReqProto {

    // 编码：POJO 调用 toByteArray() 即可
    private static byte[] encode(SubscribeReqProto.SubscribeReq req) {
        return req.toByteArray();
    }

    // 解码：调用静态方法 parseFrom 将 byte[] 解码为原始对象
    private static SubscribeReqProto.SubscribeReq decode(byte[] body)
            throws InvalidProtocolBufferException {
        return SubscribeReqProto.SubscribeReq.parseFrom(body);
    }

    private static SubscribeReqProto.SubscribeReq createSubscribeReq() {
        /*
         * 通过 SubscribeReqProto.SubscribeReq 的静态方法 newBuilder()
         * 创建 SubscribeReqProto.SubscribeReq 的 builder 实例，
         * 再通过 builder 构造器对 POJO 的属性进行设置。
         */
        SubscribeReqProto.SubscribeReq.Builder builder =
                SubscribeReqProto.SubscribeReq.newBuilder();
        builder.setSubReqID(1);
        builder.setUserName("Lilinfeng");
        builder.setProductName("Netty Book");
        List<String> address = new ArrayList<>();
        address.add("NanJing YuHuaTai");
        address.add("BeiJing LiuLiChang");
        address.add("ShenZhen HongShuLin");
        // 对于集合类型，使用 addAllXXX() 方法将集合对象设置到对应的属性中
        builder.addAllAddress(address);
        return builder.build();
    }
}
```

> [!note] Protobuf 的 API 三板斧
> | 动作 | API |
> |---|---|
> | 构造 | `XxxProto.Msg.newBuilder()` → 逐个 `setXxx()` / 集合用 `addAllXxx()` → `build()` |
> | 编码 | `msg.toByteArray()` |
> | 解码 | `XxxProto.Msg.parseFrom(byte[])`（抛 `InvalidProtocolBufferException`） |

#### 8.2 Netty 的 Protobuf 服务端开发

```java
public class SubReqServer {
    public void bind(int port) throws Exception {
        EventLoopGroup bossGroup = new NioEventLoopGroup();
        EventLoopGroup workerGroup = new NioEventLoopGroup();
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
                .channel(NioServerSocketChannel.class)
                .option(ChannelOption.SO_BACKLOG, 100)
                .handler(new LoggingHandler(LogLevel.INFO))
                .childHandler(new ChannelInitializer<SocketChannel>() {
                    @Override
                    public void initChannel(SocketChannel ch) {
                        // 1) 它主要用于半包处理（Varint32 长度前缀分帧）
                        ch.pipeline().addLast(new ProtobufVarint32FrameDecoder());
                        /*
                         * 2) 添加 ProtobufDecoder 解码器，它的参数是 com.google.protobuf.MessageLite，
                         *    用于告诉 ProtobufDecoder 需要解码的目标类是什么
                         */
                        ch.pipeline().addLast(new ProtobufDecoder(
                                SubscribeReqProto.SubscribeReq.getDefaultInstance()));
                        // 3) 出站：在编码后的字节前追加 Varint32 长度字段
                        ch.pipeline().addLast(new ProtobufVarint32LengthFieldPrepender());
                        // 4) 编码器
                        ch.pipeline().addLast(new ProtobufEncoder());
                        // 5) 业务 Handler
                        ch.pipeline().addLast(new SubReqServerHandler());
                    }
                });
            ChannelFuture f = b.bind(port).sync();
            f.channel().closeFuture().sync();
        } finally {
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}

public class SubReqServerHandler extends ChannelHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        // 自动类型转换：msg 已经是解码好的 Protobuf 对象
        SubscribeReqProto.SubscribeReq req = (SubscribeReqProto.SubscribeReq) msg;
        if ("Lilinfeng".equalsIgnoreCase(req.getUserName())) {
            System.out.println("Service accept client subscribe req : [" + req.toString() + "]");
            ctx.writeAndFlush(resp(req.getSubReqID()));
        }
    }

    private SubscribeRespProto.SubscribeResp resp(int subReqID) {
        SubscribeRespProto.SubscribeResp.Builder builder =
                SubscribeRespProto.SubscribeResp.newBuilder();
        builder.setSubReqID(subReqID);
        builder.setRespCode(0);
        builder.setDesc("Netty book order succeed, 3 days later, sent to the designated address");
        return builder.build();
    }
}
```

> [!note] Protobuf 版 Pipeline 的四个 Handler 与顺序（必背）
> | 顺序 | Handler | 方向 | 职责 |
> |---|---|---|---|
> | 1 | `ProtobufVarint32FrameDecoder` | 入站 | **半包处理**：按 Varint32 长度前缀切帧 |
> | 2 | `ProtobufDecoder(MessageLite 实例)` | 入站 | 把帧解码成目标 Protobuf 对象（靠 `getDefaultInstance()` 告诉它目标类型） |
> | 3 | `ProtobufVarint32LengthFieldPrepender` | 出站 | 在消息前**加长度字段** |
> | 4 | `ProtobufEncoder` | 出站 | 把 Protobuf 对象编码成字节 |

> [!warning] 出站顺序反了会出事
> 出站事件从 Pipeline **尾部往头部**传播，所以 `ProtobufEncoder`（先把对象变字节）必须在 `ProtobufVarint32LengthFieldPrepender`（再给字节加长度）**后面** `addLast`。写反了就会尝试给"对象"加长度前缀 → `ClassCastException` / 编码错乱。

#### 8.3 Netty 的 Protobuf 客户端开发

客户端 **eg：与服务端加入的 Handler 一样**（同样的 4 个 Handler + 业务 Handler）。

#### 8.4 Protobuf 使用的注意事项

> [!warning] 核心注意点（本章最值钱的结论）
> **`ProtobufDecoder` 仅负责解码，不支持半包读。**
> 因此，在 `ProtobufDecoder` **前面一定要有能处理读半包的解码器**。有三种方式可以选择：
> 1. 使用 Netty 提供的 **`ProtobufVarint32FrameDecader`**（正名 `ProtobufVarint32FrameDecoder`），它可以处理半包消息；
> 2. 继承 Netty 提供的通用半包解码器 **`LengthFieldBasedFrameDecoder`**；
> 3. 继承 **`ByteToMessageDecoder`** 类，**自己处理半包消息**。

> [!warning] 原文笔误标注
> - 原文 ① 写作 `ProtobufVarint32FrameDecader`（少 `o`），正确类名为 **`ProtobufVarint32FrameDecoder`**；
> - 原文 ② 写作 `LengthFixedBasedFrameDecoder`，正确类名为 **`LengthFieldBasedFrameDecoder`**；
> - 原文 ③ 结尾"自己处理半包**笑嘻嘻**"语焉不详，结合上下文应为"**自己处理半包消息**"（摘录/OCR 错误），此处按语义标注，不臆造内容。

> [!note] 序列化方案选型对比（综合本书第 7、8 章及相关章节论述；语料未给出具体基准数值，故为定性对比）
> | 方案 | 跨语言 | 码流体积 | 编解码性能 | 前向兼容 | 典型用法 |
> |---|---|---|---|---|---|
> | **Java 原生**（`Serializable` + `ObjectEncoder/Decoder`） | ❌ 仅 Java | 大（含类元信息） | 低（反射） | 弱（靠 `serialVersionUID`） | 内部原型、同构 Java 系统 |
> | **Protobuf** | ✅ 多语言 | **小**（Varint 变长编码） | **高** | **强**（optional 字段 + 版本号兼容） | 跨语言 RPC / 中间件（主流） |
> | **JBoss Marshalling** | ❌ 仅 Java | 中 | 中高（比原生快） | 中 | Java 生态内要"比原生快、又不想写 .proto" |
> | **MessagePack** | ✅ 多语言（JSON 风格二进制） | 小 | 高 | 中 | 跨语言、想要类 JSON 体验 |

> [!question] 第 8 章自测
> 1. Protobuf 的五个优点，能背出几条？
> 2. `ProtobufDecoder` 的构造参数是什么类型？为什么要传它？
> 3. 为什么 `ProtobufDecoder` 前面必须有帧解码器？有哪三种补法？
> 4. 出站侧两个 Handler 的 `addLast` 顺序为什么不能反？
> 5. 集合类型字段用什么方法设值？

---

### 第 10 章 Netty HTTP 服务端开发

> [!abstract] 本章主线
> Netty 是**异步事件驱动**架构，所以基于 NIO TCP 协议栈开发的 **HTTP 协议栈也是异步非阻塞的**。本章用一个**HTTP 文件服务器**串起 HTTP 编解码、请求聚合、Chunked 写、目录列表、重定向、错误处理与 keep-alive 关闭策略。

> [!info] 原文完整性说明
> 语料中本章仅含 **10.2 Netty HTTP 服务端开发 → 10.2.1 HTTP 服务端例程场景描述**（含完整代码）；**10.1（HTTP 协议简介）及 10.2.2 之后的小节未出现在语料中**，如实标注，不补写。

#### 10.2 Netty HTTP 服务端开发

由于 Netty 是异步事件驱动的架构，则基于 NIO TCP 的协议栈开发的 HTTP 协议栈**也是异步非阻塞的**。

##### 10.2.1 HTTP 服务端例程场景描述

**场景**：HTTP 文件服务器。客户端（浏览器）访问文件服务器时做**路径检查**——
- 检查失败 → 返回 **HTTP 403**；
- 检查成功 → 以**链接的方式打开当前文件目录**，每个目录或文件都是**超链接**，可以**递归访问**；
- 如果文件可读 → 可直接在浏览器**打开或保存**。

**服务端启动与 Pipeline 装配**

```java
public class HttpFileServer {

    private static final String DEFAULT_URL = "/src/com/phei/netty/";

    public void run(final int port, final String url) throws Exception {
        EventLoopGroup bossGroup = new NioEventLoopGroup();
        EventLoopGroup workerGroup = new NioEventLoopGroup();
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
             .channel(NioServerSocketChannel.class)
             .childHandler(new ChannelInitializer<SocketChannel>() {
                @Override
                protected void initChannel(SocketChannel ch) throws Exception {
                    // 1. 添加 HTTP 消息解码器
                    ch.pipeline().addLast("http-decoder", new HttpRequestDecoder());
                    /*
                     * 2. 添加 HttpObjectAggregator 解码器，用于将多个消息转换为单一的
                     *    FullHttpRequest 或 FullHttpResponse；
                     *    因为 HTTP 解码器会在每个 HTTP 消息中生成多个消息对象
                     *    （HttpRequest / HttpContent / LastHttpContent ...）
                     */
                    ch.pipeline().addLast("http-aggregator", new HttpObjectAggregator(65536));
                    // 3. 添加 HTTP 编码器，对响应消息编码
                    ch.pipeline().addLast("http-encoder", new HttpResponseEncoder());
                    // 4. 该 Handler 主要作用是支持异步发送大的码流（例如大的文件传输），
                    //    但不占用过多内存，防止 Java 内存溢出
                    ch.pipeline().addLast("http-chunked", new ChunkedWriteHandler());
                    // 5. 自定义 Handler，用于文件服务器的业务逻辑处理
                    ch.pipeline().addLast("fileServerHandler", new HttpFileServerHandler(url));
                }
             });
            ChannelFuture future = b.bind("192.168.1.102", port).sync();
            System.out.println("HTTP文件目录服务器启动，网址是 : "
                    + "http://192.168.1.102:" + port + url);
            future.channel().closeFuture().sync();
        } finally {
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }

    public static void main(String[] args) throws Exception {
        int port = 8080;                 // 默认端口
        if (args.length > 0) {
            try {
                port = Integer.parseInt(args[0]);
            } catch (NumberFormatException e) {
                e.printStackTrace();
            }
        }
        String url = DEFAULT_URL;        // 默认路径 "src/com/phei/netty"
        if (args.length > 1) {
            url = args[1];
        }
        /* 启动时提供端口和路径，默认端口 8080，默认路径 "src/com/phei/netty" */
        new HttpFileServer().run(port, url);
    }
}
```

> [!note] HTTP Pipeline 五件套与顺序
> | # | 名称 | Handler | 作用 |
> |---|---|---|---|
> | 1 | `http-decoder` | `HttpRequestDecoder` | 把字节流解成 `HttpRequest` / `HttpContent` 等**多个**对象 |
> | 2 | `http-aggregator` | `HttpObjectAggregator(65536)` | 把**多个消息对象聚合成单一的 `FullHttpRequest`**（上限 64KB） |
> | 3 | `http-encoder` | `HttpResponseEncoder` | 响应消息编码 |
> | 4 | `http-chunked` | `ChunkedWriteHandler` | **异步发送大码流**（大文件），不占过多内存，防 OOM |
> | 5 | `fileServerHandler` | `HttpFileServerHandler(url)` | 业务逻辑 |
>
> 注意：本章用了**带名字的 `addLast(name, handler)`**，便于后续 `remove/replace`。

**业务 Handler：请求校验链路（一张表看懂返回码怎么定）**

```java
public class HttpFileServerHandler extends SimpleChannelInboundHandler<FullHttpRequest> {
    private final String url;

    public HttpFileServerHandler(String url) {
        this.url = url;
    }

    @Override
    public void messageReceived(ChannelHandlerContext ctx, FullHttpRequest request) throws Exception {
        /* 解码失败，直接构造 HTTP 400 返回 */
        if (!request.getDecoderResult().isSuccess()) {
            sendError(ctx, BAD_REQUEST);          // 400
            return;
        }
        /* 如果不是 GET 请求，直接构造 HTTP 405 返回 */
        if (request.getMethod() != GET) {
            sendError(ctx, METHOD_NOT_ALLOWED);   // 405
            return;
        }
        final String uri = request.getUri();
        final String path = sanitizeUri(uri);
        // 不合法的 URI 返回 403
        if (path == null) {
            sendError(ctx, FORBIDDEN);            // 403
            return;
        }
        File file = new File(path);
        if (file.isHidden() || !file.exists()) {
            sendError(ctx, NOT_FOUND);            // 404
            return;
        }
        if (file.isDirectory()) {
            if (uri.endsWith("/")) {
                sendListing(ctx, file);           // 目录：发目录链接列表给浏览器
            } else {
                sendRedirect(ctx, uri + '/');     // 目录但没以 / 结尾：302 重定向补上 /
            }
            return;
        }
        if (!file.isFile()) {
            sendError(ctx, FORBIDDEN);            // 403
            return;
        }
        // 以随机访问方式打开文件
        RandomAccessFile randomAccessFile = null;
        try {
            randomAccessFile = new RandomAccessFile(file, "r");   // 以只读方式打开
        } catch (FileNotFoundException fnfe) {
            sendError(ctx, NOT_FOUND);
            return;
        }
        long fileLength = randomAccessFile.length();
        // 构造 HTTP 响应（注意：只发响应头，响应体用 ChunkedFile 分块发）
        HttpResponse response = new DefaultHttpResponse(HTTP_1_1, OK);
        setContentLength(response, fileLength);   // 设置 content-length 响应报头
        setContentTypeHeader(response, file);     // 设置 content-type 响应报头
        // 如果是 keep-alive，在响应头中设置 Connection 报头为 KEEP_ALIVE
        if (isKeepAlive(request)) {
            response.headers().set(CONNECTION, HttpHeaders.Values.KEEP_ALIVE);
        }
        ctx.write(response);                      // 发送响应消息（只写头）

        /*
         * ChannelFuture 用于获取当前 I/O 操作的状态，addListener 为特定事件添加监听器，
         * 当事件发生时，会触发监听器执行相应的动作。
         */
        ChannelFuture sendFileFuture;
        // 通过 Netty 的 ChunkedFile 对象直接将文件写入到发送缓冲区中
        sendFileFuture = ctx.write(new ChunkedFile(randomAccessFile, 0, fileLength, 8192),
                                   ctx.newProgressivePromise());
        // 增加 ChannelProgressiveFutureListener，发送成功打印 Transfer complete
        sendFileFuture.addListener(new ChannelProgressiveFutureListener() {
            @Override
            public void operationProgressed(ChannelProgressiveFuture future,
                                            long progress, long total) {
                if (total < 0) {   // total unknown
                    System.err.println("Transfer progress: " + progress);
                } else {
                    System.err.println("Transfer progress: " + progress + " / " + total);
                }
            }

            @Override
            public void operationComplete(ChannelProgressiveFuture future) throws Exception {
                System.out.println("Transfer complete.");
            }
        });
        /*
         * 使用 chunked 编码，最后需要发送一个编码结束的空消息体：
         * 将 LastHttpContent.EMPTY_LAST_CONTENT 发送到缓冲区中，标识消息体已经发送完成；
         * 同时调用 flush 方法将之前在发送缓冲区的消息刷新到 SocketChannel 中发送给对方。
         */
        ChannelFuture lastContentFuture = ctx.writeAndFlush(LastHttpContent.EMPTY_LAST_CONTENT);
        if (!isKeepAlive(request)) {
            // 如果不是 keep-alive，最后一包消息发送完成后，服务端需要主动关闭连接
            lastContentFuture.addListener(ChannelFutureListener.CLOSE);
        }
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        if (ctx.channel().isActive()) {
            sendError(ctx, INTERNAL_SERVER_ERROR);   // 500
        }
    }
    // ... 下面还有 sanitizeUri / sendListing / sendRedirect / sendError / setContentTypeHeader
}
```

> [!note] 文件服务器的六条判断分支（按代码顺序）
> | 顺序 | 判断 | 结果 |
> |---|---|---|
> | 1 | `!request.getDecoderResult().isSuccess()` | **400 Bad Request** |
> | 2 | `request.getMethod() != GET` | **405 Method Not Allowed** |
> | 3 | `sanitizeUri(uri) == null` | **403 Forbidden** |
> | 4 | `file.isHidden() \|\| !file.exists()` | **404 Not Found** |
> | 5 | `file.isDirectory()` | 以 `/` 结尾 → **发目录列表**；否则 → **302 重定向到 uri + '/'** |
> | 6 | `!file.isFile()` | **403 Forbidden** |

**URI 安全校验 `sanitizeUri`（安全编程范本）**

```java
private static final Pattern INSECURE_URI = Pattern.compile(".*[<>&\"].*");

/* 用于对 URL 进行包装（规范化 + 安全校验） */
private String sanitizeUri(String uri) {
    try {
        uri = URLDecoder.decode(uri, "UTF-8");           // 使用 UTF-8 对 URL 解码
    } catch (UnsupportedEncodingException e) {
        try {
            uri = URLDecoder.decode(uri, "ISO-8859-1");  // 降级解码
        } catch (UnsupportedEncodingException e1) {
            throw new Error();
        }
    }
    // 如果 URI 与允许访问的 URI 一致或是其子目录(文件)，则校验通过，否则返回空
    if (!uri.startsWith(url)) {
        return null;
    }
    if (!uri.startsWith("/")) {
        return null;
    }
    // 将 URL 路径分隔符替换为本操作系统的文件路径分隔符
    uri = uri.replace('/', File.separatorChar);
    // 再次校验合法性：拦截 ".", "./", "../" 等路径穿越与危险字符
    if (uri.contains(File.separator + '.') || uri.contains('.' + File.separator)
            || uri.startsWith(".") || uri.endsWith(".")
            || INSECURE_URI.matcher(uri).matches()) {
        return null;
    }
    // 使用当前工作目录 + URI 构造绝对路径返回
    return System.getProperty("user.dir") + File.separator + uri;
}
```

> [!warning] 安全要点：这是防"目录穿越"的完整套路
> 三步缺一不可：① `startsWith(url)` 限制在允许根目录内；② 把 `/` 换成平台分隔符；③ 正则拦截 `.` `..` 与 `<>&"`。
> 少任何一步，攻击者就能用 `../../etc/passwd` 读到任意文件。**写任何文件服务器都要照抄这段。**

**目录列表 / 重定向 / 错误页**

```java
private static final Pattern ALLOWED_FILE_NAME = Pattern.compile("[A-Za-z0-9][-_A-Za-z0-9\\.]*");

// 构造目录的链接
private static void sendListing(ChannelHandlerContext ctx, File dir) {
    FullHttpResponse response = new DefaultFullHttpResponse(HTTP_1_1, OK);
    response.headers().set(CONTENT_TYPE, "text/html; charset=UTF-8");
    StringBuilder buf = new StringBuilder();
    String dirPath = dir.getPath();
    buf.append("<!DOCTYPE html>\r\n");
    buf.append("<html><head><title>");
    buf.append(dirPath);
    buf.append(" 目录：");
    buf.append("</title></head><body>\r\n");
    buf.append("<h3>");
    buf.append(dirPath).append(" 目录：");
    buf.append("</h3>\r\n");
    buf.append("<ul>");
    buf.append("<li>链接：<a href=\"../\">..</a></li>\r\n");   // 上级目录
    for (File f : dir.listFiles()) {
        if (f.isHidden() || !f.canRead()) {
            continue;                                          // 跳过隐藏/不可读
        }
        String name = f.getName();
        if (!ALLOWED_FILE_NAME.matcher(name).matches()) {
            continue;                                          // 跳过非法文件名
        }
        buf.append("<li>链接：<a href=\"");
        buf.append(name);
        buf.append("\">");
        buf.append(name);
        buf.append("</a></li>\r\n");
    }
    buf.append("</ul></body></html>\r\n");
    ByteBuf buffer = Unpooled.copiedBuffer(buf, CharsetUtil.UTF_8);
    response.content().writeBytes(buffer);   // 将消息存放到 HTTP 应答消息中
    buffer.release();                        // 释放缓冲区（引用计数！）
    // 将响应消息发送到缓冲区并刷新到 SocketChannel 中
    ctx.writeAndFlush(response).addListener(ChannelFutureListener.CLOSE);
}

// 302 重定向
private static void sendRedirect(ChannelHandlerContext ctx, String newUri) {
    FullHttpResponse response = new DefaultFullHttpResponse(HTTP_1_1, FOUND);
    response.headers().set(LOCATION, newUri);
    ctx.writeAndFlush(response).addListener(ChannelFutureListener.CLOSE);
}

// 错误响应
private static void sendError(ChannelHandlerContext ctx, HttpResponseStatus status) {
    FullHttpResponse response = new DefaultFullHttpResponse(HTTP_1_1, status,
            Unpooled.copiedBuffer("Failure: " + status.toString() + "\r\n", CharsetUtil.UTF_8));
    response.headers().set(CONTENT_TYPE, "text/plain; charset=UTF-8");
    ctx.writeAndFlush(response).addListener(ChannelFutureListener.CLOSE);  // 发送后关闭连接
}

// 设置 content-type 响应报头
private static void setContentTypeHeader(HttpResponse response, File file) {
    MimetypesFileTypeMap mimeTypesMap = new MimetypesFileTypeMap();
    response.headers().set(CONTENT_TYPE, mimeTypesMap.getContentType(file.getPath()));
}
```

> [!warning] **引用计数** 陷阱（本章唯一一处手动 release）
> `sendListing` 里 `Unpooled.copiedBuffer(...)` 创建的 `ByteBuf` 被 `writeBytes` 拷进响应后，**必须 `buffer.release()`**。
> 规则：**`Unpooled.copiedBuffer` 创建的对象引用计数为 1，谁创建谁负责释放**；而 `sendError` 里直接把 `ByteBuf` 交给 `DefaultFullHttpResponse` 构造，则由响应对象负责释放，不要再手动 release（重复 release 会抛 `IllegalReferenceCountException`）。

> [!note] `ChunkedFile` 与 `ChunkedWriteHandler` 的分块数值（真实参数，记住）
> `new ChunkedFile(randomAccessFile, 0, fileLength, 8192)` —— 从偏移 0 开始，总长 `fileLength`，**每块 8192 字节（8KB）**。
> `HttpObjectAggregator(65536)` —— 聚合后单个请求最大 **64KB**。
> 二者配合使用：`ChunkedFile` 产生的 `ChunkedInput` 由 `ChunkedWriteHandler` 逐块写出，**不会把整个文件读进内存**，这就是防 OOM 的关键。

> [!warning] chunked 编码必须收尾
> 用 chunked 方式发文件时，**最后一定要发 `LastHttpContent.EMPTY_LAST_CONTENT`** 标识消息体结束，否则浏览器会一直转圈等待。本章在 `ctx.writeAndFlush(LastHttpContent.EMPTY_LAST_CONTENT)` 之后，若非 keep-alive 再挂 `ChannelFutureListener.CLOSE` 主动关连接——**顺序不能反**（先写完再关）。

> [!info] 原文笔误标注
> 语料中存在若干摘录/识别错误，按语义还原如下（**不改变代码含义**）：
> - `ChunckedFile` → 正确类名 **`ChunkedFile`**；
> - "在响应头中**社会自** Connection 报头" → 应为"**设置为**"；
> - "使用 UTF-8 对 URL 进行**贾尔马**" → 应为"**解码**"；
> - "发送后关闭**连接诶**" → 应为"**连接**"。

> [!question] 第 10 章自测
> 1. 为什么 `HttpRequestDecoder` 后面必须跟 `HttpObjectAggregator`？不加会怎样？
> 2. `SimpleChannelInboundHandler<FullHttpRequest>` 与 `ChannelHandlerAdapter` 的区别？回调方法名是什么？
> 3. 文件服务器在哪些分支返回 400/403/404/405？
> 4. `sanitizeUri` 的三层校验分别防什么？
> 5. 为什么大文件要用 `ChunkedFile` + `ChunkedWriteHandler`，而不是一次性写？

---

### 第 11 章 WebSocket 协议开发

> [!abstract] 本章主线
> HTTP 是**请求-响应 + 半双工**，做实时通信只能靠轮询/长轮询，开销大、延迟高。**WebSocket** 的做法是：**先用一次 HTTP 握手（Upgrade）把协议升级成 WebSocket**，之后就是**单一的 TCP 长连接 + 全双工**，服务器可主动推数据。

#### 11.1 HTTP 协议的弊端

| # | 弊端 | 说明 |
|---|---|---|
| 1 | **半双工** | 只能在客户端和服务端**两个方向**上传输，但**不能同时**传输；同一时刻数据只能在一个方向上流动 |
| 2 | **消息冗长繁琐** | 包含消息头、消息体、换行符等，通常采用**文本方式**传输，相比二进制通信协议冗长 |
| 3 | **轮询浪费带宽** | 浏览器不断发 HTTP request，而 header 冗长、**可用数据占比低**，占用太多带宽 |
| 4 | **Comet/长轮询仍有请求开销** | 使用 Ajax 双向通信，但**依然需要发出请求**，且普遍采用长连接，消耗大量服务器带宽 |

> [!note] 背景补充（原文开篇）
> HTTP 模式是**请求-响应模式**：客户端加载一个网页，直到用户点击下一页，什么都不发生。长轮询可以打开指向服务器的 HTTP 连接，服务器会**一直保持连接打开，直到发送响应**。但由于 **HTTP 协议的开销**，这些技术**不适用于低延迟应用**。

#### 11.2 WebSocket 入门

HTML5 定义了 WebSocket 协议，能**更好地节省服务器资源和带宽**并达到**实时通信**。它是一种**双向全双工**通信的网络技术：浏览器和服务器只需要做一个**握手动作**，之后就形成一条**快速通道**，两者可以直接互相传送数据。WebSocket 基于 TCP 双向全双工进行消息传递，**性能提升**。

> [!note] WebSocket 的六个特点（原文列举）
> | # | 特点 |
> |---|---|
> | ① | **单一的 TCP 连接**，采用**全双工**模式通信 |
> | ② | 对**代理、防火墙和路由器透明** |
> | ③ | **无头部信息、Cookie 和身份验证** |
> | ④ | **无安全开销** |
> | ⑤ | 通过 **"ping/pong" 帧保持链路激活** |
> | ⑥ | **服务器可以主动传递消息给客户端**，不再需要客户端轮询 |

##### 11.2.1 WebSocket 背景

它设计出来就是为了**取代 Ajax 轮询和 Comet 技术**，使浏览器拥有 **C/S 架构下桌面系统一样的实时通信能力**。浏览器通过 JavaScript 向服务器发出建立 WebSocket 连接的请求，连接建立后，客户端和服务器端可以通过 TCP 连接**直接交换数据**。因为是 TCP 连接，所以在**数据传输的稳定性**和**数据传输量的大小**方面，比 Ajax 轮询和 Comet 技术有很大提升。

##### 11.2.2 WebSocket 连接建立

为了建立 WebSocket 连接，客户端浏览器首先要向服务器发起一个 **HTTP 请求**。这个请求与通常的 HTTP 请求不同，包含了一些**附加头信息**，其中 **`Upgrade: websocket`** 表明这是一个**申请协议升级**的 HTTP 请求。

**客户端握手请求（原样保留）**

```http
GET /chat HTTP/1.1
Host: server.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: DGsasasfadsdsda=
Origin: http://server.com
Sec-WebSocket-Protocol: chat, superchat
Sec-WebSocket-Version: 1.3
```

**服务端应答（原样保留）**

```http
HTTP/1.1 101 Swtiching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: rew4r342=
Sec-WebSocket-Protocol: chat
```

> [!note] `Sec-WebSocket-Key` → `Sec-WebSocket-Accept` 的生成算法（面试高频）
> 1. 请求头中的 `Sec-WebSocket-Key` 是**随机**的；
> 2. 服务端用这些数字构造出一个 **SHA-1 消息摘要**进行加密；
> 3. 再使用 **BASE-64 编码**；
> 4. 将结果作为 **`Sec-WebSocket-Accept`** 头的值返回给客户端。
>
> 服务端解析这些附加头，生成应答返回，WebSocket 连接就建立起来了；此后双方可通过这个连接通道**自由传递信息**，并且**连接会持续存在，直到某一方主动关闭**。

> [!warning] 原文笔误标注
> 应答状态行原文写作 `HTTP/1.1 101 Swtiching Protocols`，**正确拼写是 `Switching Protocols`**（`Switching` 被误写为 `Swtiching`）。状态码 **101** 表示协议切换，复习时记状态码即可。

##### 11.2.3 WebSocket 生命周期

- 握手成功后，服务端和客户端可以通过 **"messages"** 方式进行通信；
- **一个消息由一个或多个帧组成**；WebSocket 的消息**并不一定对应一个特定网络层的帧**，它**可以被分割成多个帧，或被合并**；
- **帧都有自己的类型**，属于同一个消息的多个帧具有**相同类型**的数据；
- 从广义上讲，数据类型可以是：**文本数据、二进制数据和控制帧**。

##### 11.2.4 WebSocket 连接关闭

| # | 规则 |
|---|---|
| 1 | 为关闭 WebSocket 连接，客户端和服务端需要通过**安全的方法关闭底层 TCP 连接以及 TLS 会话**；如果合适，**丢弃任何可能已经接收的字节**；必要时可通过任何可用的手段关闭连接 |
| 2 | 底层 TCP 连接**正常情况下应首先由服务器关闭**；异常情况下（例如在一个合理的时间周期后没有收到服务器的 TCP close），**客户端可以发起 TCP close**。因此服务器被指示关闭 WebSocket 连接时应**立即发起 TCP Close**；客户端应**等待服务器的 TCP Close** |
| 3 | 握手关闭消息带有**一个状态码和一个可选的关闭原因**，必须按协议要求发送一个 **close 控制帧**；对端接收到关闭控制帧指令时，**需要主动关闭 WebSocket 连接** |

#### 11.3 Netty WebSocket 协议开发

Netty **基于 HTTP 协议栈开发了 WebSocket 协议栈**。

##### 11.3.1 WebSocket 服务端开发

```java
public class WebSocketServer {
    public void run(int port) throws Exception {
        EventLoopGroup bossGroup = new NioEventLoopGroup();
        EventLoopGroup workerGroup = new NioEventLoopGroup();
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
             .channel(NioServerSocketChannel.class)
             .childHandler(new ChannelInitializer<SocketChannel>() {
                @Override
                protected void initChannel(SocketChannel ch) throws Exception {
                    ChannelPipeline pipeline = ch.pipeline();
                    // 1. HttpServerCodec：将请求消息编码/解码为 HTTP 消息（= HttpRequestDecoder + HttpResponseEncoder）
                    pipeline.addLast("http-codec", new HttpServerCodec());
                    // 2. HttpObjectAggregator：将 HTTP 消息的多个部分组成一条完整的 HTTP 消息
                    pipeline.addLast("aggregator", new HttpObjectAggregator(65536));
                    // 3. 支持异步发送大码流（例如大文件传输），不占用过多内存，防止 Java 内存溢出
                    ch.pipeline().addLast("http-chunked", new ChunkedWriteHandler());
                    // 4. WebSocket 服务端业务 Handler：区分 HTTP 握手 与 WebSocket 帧
                    pipeline.addLast("handler", new WebSocketServerHandler());
                }
             });
            Channel ch = b.bind(port).sync().channel();
            System.out.println("Web socket server started at port " + port + '.');
            System.out.println("Open your browser and navigate to http://localhost:" + port + '/');
            ch.closeFuture().sync();
        } finally {
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}
```

**业务 Handler：手工完成握手 + 帧处理**

```java
public class WebSocketServerHandler extends SimpleChannelInboundHandler<Object> {
    private static final Logger logger =
            Logger.getLogger(WebSocketServerHandler.class.getName());

    private WebSocketServerHandshaker handshaker;   // 握手器，保存以便后续 close

    @Override
    public void messageReceived(ChannelHandlerContext ctx, Object msg) throws Exception {
        // 传统的 HTTP 接入（首次握手）
        if (msg instanceof FullHttpRequest) {
            handleHttpRequest(ctx, (FullHttpRequest) msg);
        }
        // WebSocket 接入（握手完成后的帧）
        else if (msg instanceof WebSocketFrame) {
            handleWebSocketFrame(ctx, (WebSocketFrame) msg);
        }
    }

    @Override
    public void channelReadComplete(ChannelHandlerContext ctx) throws Exception {
        ctx.flush();   // 统一刷出
    }

    private void handleHttpRequest(ChannelHandlerContext ctx, FullHttpRequest req) throws Exception {
        // 如果 HTTP 解码失败，或不是 websocket 升级请求，返回 HTTP 400 异常
        if (!req.getDecoderResult().isSuccess()
                || (!"websocket".equals(req.headers().get("Upgrade")))) {
            sendHttpResponse(ctx, req, new DefaultFullHttpResponse(HTTP_1_1, BAD_REQUEST));
            return;
        }
        // 构造握手响应返回（本机测试 URL）
        WebSocketServerHandshakerFactory wsFactory =
                new WebSocketServerHandshakerFactory("ws://localhost:8080/websocket", null, false);
        handshaker = wsFactory.newHandshaker(req);
        if (handshaker == null) {
            // 版本不支持：返回不支持的 WebSocket 版本响应
            WebSocketServerHandshakerFactory.sendUnsupportedWebSocketVersionResponse(ctx.channel());
        } else {
            handshaker.handshake(ctx.channel(), req);   // 真正握手：返回 101 响应
        }
    }

    private void handleWebSocketFrame(ChannelHandlerContext ctx, WebSocketFrame frame) {
        // 判断是否是关闭链路的指令
        if (frame instanceof CloseWebSocketFrame) {
            handshaker.close(ctx.channel(), (CloseWebSocketFrame) frame.retain());
            return;
        }
        // 判断是否是 Ping 消息：回一个 Pong
        if (frame instanceof PingWebSocketFrame) {
            ctx.channel().write(new PongWebSocketFrame(frame.content().retain()));
            return;
        }
        // 本例程仅支持文本消息，不支持二进制消息
        if (!(frame instanceof TextWebSocketFrame)) {
            throw new UnsupportedOperationException(
                    String.format("%s frame types not supported", frame.getClass().getName()));
        }
        // 返回应答消息
        String request = ((TextWebSocketFrame) frame).text();
        if (logger.isLoggable(Level.FINE)) {
            logger.fine(String.format("%s received %s", ctx.channel(), request));
        }
        ctx.channel().write(new TextWebSocketFrame(request
                + " , 欢迎使用Netty WebSocket服务，现在时刻：" + new java.util.Date().toString()));
    }

    private static void sendHttpResponse(ChannelHandlerContext ctx,
                                         FullHttpRequest req, FullHttpResponse res) {
        // 返回应答给客户端；非 200 时填充错误正文
        if (res.getStatus().code() != 200) {
            ByteBuf buf = Unpooled.copiedBuffer(res.getStatus().toString(), CharsetUtil.UTF_8);
            res.content().writeBytes(buf);
            buf.release();                                      // 手动释放
            setContentLength(res, res.content().readableBytes());
        }
        // 如果是非 Keep-Alive，关闭连接
        ChannelFuture f = ctx.channel().writeAndFlush(res);
        if (!isKeepAlive(req) || res.getStatus().code() != 200) {
            f.addListener(ChannelFutureListener.CLOSE);
        }
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        ctx.close();
    }
}
```

> [!note] WebSocket 帧类型与处理动作
> | 帧类型 | 判断 | 处理 |
> |---|---|---|
> | `CloseWebSocketFrame` | `frame instanceof CloseWebSocketFrame` | `handshaker.close(channel, frame.retain())`，关闭链路 |
> | `PingWebSocketFrame` | `frame instanceof PingWebSocketFrame` | 回写 `new PongWebSocketFrame(frame.content().retain())` |
> | `TextWebSocketFrame` | `frame instanceof TextWebSocketFrame` | 业务处理；`frame.text()` 取文本 |
> | 其他（二进制等） | 都不是 | 抛 `UnsupportedOperationException` |

> [!warning] 为什么这里要 `.retain()`
> `SimpleChannelInboundHandler` 在 `messageReceived` 返回后**会自动 release 一次**入站消息。
> 而 `CloseWebSocketFrame` / `PingWebSocketFrame` 的 `content()` 又被**继续交给后续异步写操作**使用，所以必须 `retain()` 把引用计数**加 1**，否则帧内容已被释放，写出时抛 `IllegalReferenceCountException`。
> 这是 **引用计数** 最典型的坑：**跨线程/延后使用的 ByteBuf 必须先 retain**。

> [!info] 补充（语料未含，属 Netty 更高版本的简化写法）
> Netty 后续版本提供 **`WebSocketServerProtocolHandler("/websocket")`**，把它加在 Pipeline 里即可**自动完成握手、握手失败响应、Close/Ping/Pong 处理**，业务 Handler 只需处理 `TextWebSocketFrame`，不必再手工持有 `WebSocketServerHandshaker`。
> 本书此处用的是**手工 `WebSocketServerHandshakerFactory`** 写法，有助于理解握手细节；**生产代码推荐 `WebSocketServerProtocolHandler`**。

**客户端（浏览器 JS，原样保留）**

```javascript
var socket;
if (!window.WebSocket) {
    window.WebSocket = window.MozWebSocket;   // 兼容 Firefox 旧实现
}
if (window.WebSocket) {
    socket = new WebSocket("ws://localhost:80/websocket");
    socket.onmessage = function(event) {          // 收到服务端消息
        var ta = document.getElementById('responseText');
        ta.value = '';
        ta.value = event.data;
    };
    socket.onopen = function(evnt) {              // 连接建立
        var ta = document.getElementById('responseText');
        ta.value = '打开WebScoket服务正常';
    };
    socket.onclose = function(event) {            // 连接关闭
        var ta = document.getElementById('responseText');
        ta.value = '关闭';
    };
} else {
    alert('浏览器不支持WebSocket');
}
function send(message) {
    if (!window.WebSocket) { return; }
    if (socket.readyState == WebSocket.OPEN) {    // 只有 OPEN 状态才能发
        socket.send(message);
    } else {
        alert('WebSocket连接建立失败');
    }
}
```

> [!warning] 原文不一致标注（端口与 URL）
> - 服务端 `WebSocketServerHandshakerFactory` 里写死的是 **`ws://localhost:8080/websocket`**；
> - 而客户端 JS 连的是 **`ws://localhost:80/websocket`**，且服务端启动日志打印的是 `http://localhost:<port>`（port 由入参决定）。
> 三者不一致，**实际部署时必须统一**（握手 URL 的 path 必须与客户端一致，否则握手失败返回 400/403）。此处如实标注，不代为统一。

> [!question] 第 11 章自测
> 1. HTTP 做实时通信的四个弊端？为什么长轮询也不行？
> 2. WebSocket 握手时客户端和服务端各发了哪些关键头？`Sec-WebSocket-Accept` 怎么算出来的？
> 3. 握手成功返回的状态码是多少？
> 4. 关闭连接时，**谁应该先发起 TCP Close**？异常情况下谁兜底？
> 5. `PingWebSocketFrame` 怎么回？为什么 Ping/Pong/Close 帧都要 `retain()`？

---

### 第 12 章 UDP 协议开发

> [!abstract] 本章主线
> UDP 无连接，所以 Netty 侧几乎没有"服务端/客户端"的代码差异：双方都用 `Bootstrap` + `NioDatagramChannel`，消息载体是 `DatagramPacket`。最大的认知差异是**没有"连接建立"这个事件**，因此客户端必须**自己主动发第一包**（本例是广播）。

#### 12.1 UDP 协议简介（原文开篇说明）

> [!note] UDP 三个关键事实
> | # | 事实 |
> |---|---|
> | 1 | UDP 是**用户数据报协议（User Datagram Protocol）**，作用是**将网络数据流量压缩成数据报形式**，提供**面向事务的简单信息传送服务** |
> | 2 | 与 TCP 不同，UDP **直接使用 IP 协议**进行 UDP 数据报的传输 |
> | 3 | UDP **不可靠**——程序**必须自己解决数据包丢失、重复的问题**；适用于**视频、音频**等场景 |

#### 12.2 UDP 服务端开发

```java
public class ChineseProverbServer {
    public void run(int port) throws Exception {
        EventLoopGroup group = new NioEventLoopGroup();
        try {
            Bootstrap b = new Bootstrap();
            /*
             * 注意两点：
             * 1. 创建 Channel 时使用 NioDatagramChannel（而不是 NioServerSocketChannel）
             * 2. 在 option() 中设置 SO_BROADCAST=true 以支持广播
             */
            b.group(group)
             .channel(NioDatagramChannel.class)
             .option(ChannelOption.SO_BROADCAST, true)
             .handler(new ChineseProverbServerHandler());
            b.bind(port).sync().channel().closeFuture().await();   // 注意是 await()
        } finally {
            group.shutdownGracefully();
        }
    }
}
```

> [!note] UDP 与 TCP 在装配上的核心差异
> 相比 TCP，**UDP 不支持客户端和服务端的实际连接**，因此：
> - **不需要**为连接设置 `childHandler`（也就没有 `ChannelInitializer` 那一层）；
> - 对服务端而言，**只需要设置启动辅助类的 `handler()` 即可**；
> - 服务端用 `Bootstrap`（不是 `ServerBootstrap`），线程组通常只要一个。

```java
public class ChineseProverbServerHandler extends SimpleChannelInboundHandler<DatagramPacket> {
    private static final String[] DICTIONARY = {
        "只要功夫深，铁棒磨成针。",
        "旧时王谢堂前燕，飞入寻常百姓家。",
        "洛阳亲友如相问，一片冰心在玉壶。",
        "一寸光阴一寸金，寸金难买寸光阴。",
        "老骥伏枥，志在千里。烈士暮年，壮心不已!"
    };

    private String nextQuote() {
        /*
         * 由于该类存在多线程并发操作的情况，
         * 所以使用 JDK 的 ThreadLocalRandom 安全随机类，而不是普通的 Random
         */
        int quoteId = ThreadLocalRandom.current().nextInt(DICTIONARY.length);
        return DICTIONARY[quoteId];
    }

    /*
     * Netty 对 UDP 进行了封装，
     * 这里的 DatagramPacket 是封装后的 io.netty.channel.socket.DatagramPacket
     */
    @Override
    public void messageReceived(ChannelHandlerContext ctx, DatagramPacket packet) throws Exception {
        // packet.content() 返回的是 ByteBuf
        String req = packet.content().toString(CharsetUtil.UTF_8);
        System.out.println(req);
        if ("谚语字典查询?".equals(req)) {
            /*
             * DatagramPacket 有两个参数：
             *   第一个是要发送的内容（ByteBuf），第二个是目的地址
             */
            ctx.writeAndFlush(new DatagramPacket(
                    Unpooled.copiedBuffer("谚语查询结果: " + nextQuote(), CharsetUtil.UTF_8),
                    packet.sender()));   // 回给发送方
        }
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        ctx.close();
        cause.printStackTrace();
    }
}
```

**UDP 客户端**

```java
public class ChineseProverbClient {
    public void run(int port) throws Exception {
        EventLoopGroup group = new NioEventLoopGroup();
        try {
            Bootstrap b = new Bootstrap();
            b.group(group)
             .channel(NioDatagramChannel.class)
             .option(ChannelOption.SO_BROADCAST, true)
             .handler(new ChineseProverbClientHandler());
            Channel ch = b.bind(0).sync().channel();   // 端口传 0 = 由系统随机分配
            /*
             * 由于不需要和服务器端建立链路，UDP Channel 创建完成后，客户端就要主动发送广播消息；
             * TCP 客户端是在客户端和服务端链路建立成功之后由业务 handler 发送消息
             * ——这就是两者最大的区别。
             * 这里向网段内的所有机器广播 UDP 消息（255.255.255.255）
             */
            ch.writeAndFlush(new DatagramPacket(
                    Unpooled.copiedBuffer("谚语字典查询?", CharsetUtil.UTF_8),
                    new InetSocketAddress("255.255.255.255", port))).sync();
            // 等待 15s 用于服务端的应答消息，然后退出并释放资源
            if (!ch.closeFuture().await(15000)) {
                System.out.println("查询超时!");
            }
        } finally {
            group.shutdownGracefully();
        }
    }
}

public class ChineseProverbClientHandler extends SimpleChannelInboundHandler<DatagramPacket> {
    @Override
    public void messageReceived(ChannelHandlerContext ctx, DatagramPacket msg) throws Exception {
        String response = msg.content().toString(CharsetUtil.UTF_8);
        if (response.startsWith("谚语查询结果: ")) {
            System.out.println(response);
            ctx.close();   // 收到应答后主动关闭
        }
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        ctx.close();
    }
}
```

> [!note] TCP 客户端 vs UDP 客户端：第一包什么时候发？
> | | TCP | UDP |
> |---|---|---|
> | 触发时机 | 链路建立成功 → 回调 `channelActive()` → 发首帧 | 无连接事件 → **`bind()` 完成后立刻自己发** |
> | 典型写法 | 在 Handler 的 `channelActive` 里 `writeAndFlush` | 在 `run()` 里 `ch.writeAndFlush(...)` |
> | 收尾 | `closeFuture().sync()` | `closeFuture().await(15000)` 超时后打印"查询超时!" |

> [!warning] UDP 编程的三个坑
> 1. **必须自己处理丢包/重复**：UDP 不保证可靠，超时（本例 15s）只是示例，生产要自己做**重传 + 去重 + 序号**；
> 2. **广播要开 `SO_BROADCAST`**：`option(ChannelOption.SO_BROADCAST, true)`，否则 `255.255.255.255` 发送失败；
> 3. **报文大小**：UDP 单包受 MTU 限制，超过会在 IP 层分片、丢一片整包废掉，应用层要控包大小。

> [!warning] 原文笔误标注
> 注释里写"packet.content() 返回的是 **ByteBuffer**"，实际 Netty 的 `DatagramPacket.content()` 返回的是 **`ByteBuf`**（`io.netty.buffer.ByteBuf`）。原文此处笔误，复习时按 `ByteBuf` 记。

> [!question] 第 12 章自测
> 1. UDP 服务端为什么可以用 `Bootstrap` 而不是 `ServerBootstrap`？
> 2. 为什么 UDP 不需要 `childHandler`？
> 3. UDP 客户端的第一包在哪发？和 TCP 的根本区别是什么？
> 4. `b.bind(0)` 是什么意思？
> 5. `closeFuture().await(15000)` 返回 false 代表什么？

---

### 第 13 章 Netty 文件传输

> [!abstract] 本章主线
> 文件传输的一般做法是 FTP 或 HTTP；本章演示 **TCP + Socket + File（Netty 的方式）**。核心是 **`DefaultFileRegion` + 零拷贝**：让内核直接把文件内容通过 `FileChannel.transferTo()` 送到 Socket，**不经过 JVM 堆内存**。

> [!info] 原文完整性说明
> 语料中本章仅含 **13.1.4 FileChannel 简介** 与 **13.2 Netty 文件传输开发**（含服务端代码 + telnet 客户端说明）；**13.1~13.1.3、13.3 及之后小节未出现在语料中**，如实标注，不补写。

#### 13.1.4 FileChannel 简介

| # | 要点 |
|---|---|
| 1 | Java NIO 中 `FileChannel` 是一个**连接到文件的通道**，可以通过这个文件通道读写文件 |
| 2 | **JDK 1.7 之前**（NIO 1.0）的 `FileChannel` 是**同步阻塞**的；**JDK 1.7 对 NIO 类库进行了升级**，升级后支持**异步非阻塞的 `AsynchronousFileChannel`** |
| 3 | 使用 `FileChannel` 前**必须通过 `InputStream`、`OutputStream`、`RandomAccessFile` 获取一个 `FileChannel` 实例**，然后通过它的 `read(ByteBuffer)` / `write(ByteBuffer)` 读写 |

> [!note] 为什么 Netty 文件传输要拿到 `FileChannel`
> 因为 **零拷贝** 的 `FileRegion` 底层依赖 **`FileChannel.transferTo()`**（Netty 的 `DefaultFileRegion` 在 NIO 传输下就是走这条路），而 `FileChannel` 只能从 `RandomAccessFile` / 流里拿。所以代码里才有 `new RandomAccessFile(msg, "r")` → `randomAccessFile.getChannel()`。

#### 13.2 Netty 文件传输开发

一般情况都使用 **FTP 或 HTTP** 的方式，也可以通过 **TCP + Socket + File** 的方式（Netty 传输文件的方式）进行文件传输。

```java
public class FileServer {
    public void run(int port) throws Exception {
        EventLoopGroup bossGroup = new NioEventLoopGroup();
        EventLoopGroup workerGroup = new NioEventLoopGroup();
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
             .channel(NioServerSocketChannel.class)
             .option(ChannelOption.SO_BACKLOG, 100)
             .childHandler(new ChannelInitializer<SocketChannel>() {
                public void initChannel(SocketChannel ch) throws Exception {
                    /*
                     * StringEncoder + LineBasedFrameDecoder 组合起来就是文本换行解码器
                     * 顺序：StringEncoder(出站) / LineBasedFrameDecoder + StringDecoder(入站) / 业务
                     */
                    ch.pipeline().addLast(new StringEncoder(CharsetUtil.UTF_8),
                                          new LineBasedFrameDecoder(1024),
                                          new StringDecoder(CharsetUtil.UTF_8),
                                          new FileServerHandler());
                }
             });
            ChannelFuture f = b.bind(port).sync();
            System.out.println("Start file server at port : " + port);
            f.channel().closeFuture().sync();
        } finally {
            // 优雅停机
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}
```

```java
public class FileServerHandler extends SimpleChannelInboundHandler<String> {

    private static final String CR = System.getProperty("line.separator");

    public void messageReceived(ChannelHandlerContext ctx, String msg) throws Exception {
        // msg 是文件路径
        File file = new File(msg);
        if (file.exists()) {
            if (!file.isFile()) {
                ctx.writeAndFlush("Not a file : " + file + CR);
                return;
            }
            ctx.write(file + " " + file.length() + CR);   // 先告诉客户端文件名和长度
            RandomAccessFile randomAccessFile = new RandomAccessFile(msg, "r");
            /*
             * DefaultFileRegion 的三个参数：
             *   FileChannel —— 文件通道
             *   Position    —— 文件操作的指针位置（读取或写入的起始点）
             *   Count       —— 操作的总字节数
             * 构造完成后，使用 write() 发送文件
             */
            FileRegion region = new DefaultFileRegion(randomAccessFile.getChannel(),
                                                      0, randomAccessFile.length());
            ctx.write(region);          // 零拷贝发送
            // 最后写入回车换行符，告诉客户端（控制台）发送完毕
            ctx.writeAndFlush(CR);
            randomAccessFile.close();
        } else {
            ctx.writeAndFlush("File not found: " + file + CR);
        }
    }

    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        ctx.close();
    }
}
```

**客户端**：使用 cmd 的 **`telnet localhost 8080`** 连接到服务端，连接成功后**输入文件路径**，服务端解析文件路径，向客户端返回文件。

> [!note] `DefaultFileRegion` 三参数（必背）
> | 参数 | 含义 | 本章取值 |
> |---|---|---|
> | `FileChannel` | 文件通道 | `randomAccessFile.getChannel()` |
> | `position` | 文件操作的指针位置（读/写的**起始点**） | `0` |
> | `count` | 操作的总字节数 | `randomAccessFile.length()` |

> [!note] 两种 Netty 文件发送方式对比（本章 + 第 10 章合起来看）
> | 方式 | 核心类 | 机制 | 适用场景 |
> |---|---|---|---|
> | **零拷贝** | `FileRegion` / `DefaultFileRegion` | 底层 `FileChannel.transferTo()`，**数据不进 JVM 堆**，内核直接把文件内容送到 Socket | **大文件**、只需要把文件内容原样发出去 |
> | **分块写** | `ChunkedFile` + `ChunkedWriteHandler` | 按块（本例 8192 字节）读入并异步写出，**占用少量内存但仍有拷贝** | 需要在写出过程中做加工（如编码、压缩）；HTTP chunked 场景 |

> [!warning] `FileRegion` 的使用限制
> 1. **只能发文件内容本身**，不能在传输中加工（要加工就用 `ChunkedFile`）；
> 2. **`DefaultFileRegion` 依赖操作系统支持 `sendfile`/`transferTo`**，若底层传输不支持（如某些 OIO / SSL 场景），Netty 会**退化成普通的 Chunked 写**；
> 3. 本章代码在 `ctx.write(region)` 之后**立刻 `randomAccessFile.close()`**——这在真实项目里是**危险的**：`FileRegion` 的写出是异步的，通道可能被提前关闭。生产代码应在 **write 的 `ChannelFuture` 完成监听器里关文件**（原书示例为简化演示，复习时注意这一点）。

> [!info] 补充（语料未含）：HTTP 场景下的 `HttpChunkedInput`
> 在 HTTP 协议栈中，若要用 chunked 方式发文件，Netty 提供 **`HttpChunkedInput`** 把 `ChunkedInput`（如 `ChunkedFile`）包装成 HTTP 分块内容，配合 `ChunkedWriteHandler` 使用；第 10 章的 HTTP 文件服务器示例直接写的是 `ChunkedFile`。语料本章未出现 `HttpChunkedInput`，此处仅作索引，不展开。

> [!question] 第 13 章自测
> 1. `DefaultFileRegion` 的三个参数各是什么？
> 2. 为什么说 `FileRegion` 是零拷贝？数据经过了 JVM 堆吗？
> 3. JDK 1.7 前后 `FileChannel` 的阻塞/异步差异？
> 4. 怎么拿到一个 `FileChannel`？
> 5. `FileRegion` 与 `ChunkedFile` 分别在什么场景下用？

---

### 第 14 章 私有协议栈开发

> [!abstract] 本章主线（全书应用篇的收官之作）
> 把前 13 章的零件全部装起来，造一个**类 HTTP 的应用层私有协议栈**：消息头 + 消息体 → `Marshalling` 序列化 → `LengthFieldBasedFrameDecoder` 解决粘包半包 → 握手认证（IP 白名单 + 重复登录保护）→ 心跳 Ping-Pong → 断连重连 → 消息缓存重发。
> **绝大多数私有协议的传输层都基于 TCP/IP。**

> [!info] 原文完整性说明
> 语料中本章包含：开篇说明、**14.1、14.2、14.2.1~14.2.4、14.2.6~14.2.9、14.2.11、14.3、14.3.1~14.3.4**。
> **14.2.5、14.2.10 以及 14.3.5 之后的小节（如断连重连 Handler、客户端/服务端主程序）未出现在语料中**，如实标注，不补写。

#### 14.1 私有协议介绍

1. **私有协议**是**厂商内部发展采用的标准**。
2. Java 中**分布式跨节点通信的 4 种方式**：
   | # | 方式 | 说明 |
   |---|---|---|
   | ① | **RMI 远程调用** | Java 原生远程方法调用 |
   | ② | **Socket + Java 序列化**跨节点调用 | 自写 Socket + `Serializable` |
   | ③ | **开源 RPC 框架**：Thrift、Apache Avro 等 | 有现成协议栈与代码生成 |
   | ④ | **标准公有协议**：HTTP+XML、RESTful+JSON、Web Service | 通用性好，性能与体积一般 |
3. 跨节点的远程服务调用，除了链路层的物理连接外，还需要**对请求和响应消息进行编解码**；在请求和响应消息本身以外，还需要携带**其他控制和管理类命令**，例如**链路建立的握手请求和响应消息、心跳消息**等。这些功能组合到一起，就形成了**私有协议**。

#### 14.2 Netty 协议栈功能设计

它**基于 TCP/IP 协议栈**，是一个**类 HTTP 协议的应用层协议栈**，相比传统的标准协议栈**更轻巧、更灵活、更省**。

##### 14.2.1 网络拓扑图

- 每个 **Netty 节点（Netty 进程）之间建立长连接**，使用 Netty 协议进行通信；
- **Netty 节点没有客户端和服务端之分**：**谁先发起连接谁就是客户端**，另一方就是服务端；
- 一个 Netty 节点**既可以作为客户端**连接另外的 Netty 节点，**也可以作为服务端**被连接，取决于**业务场景**。

> [!info] 建议复习原书图表：14.2.1 节「Netty 协议栈网络拓扑图」
> 一句话概括：图中所有 Netty 节点两两长连、地位对等；
> 核心结论是**"客户端/服务端"只是相对角色而非固定身份**，因此协议栈两端的能力（握手、心跳、重连）必须**对称实现**。

##### 14.2.2 协议栈功能描述

它承载了业务内部各模块之间的**消息交互和服务调用**，主要功能：

| # | 功能 |
|---|---|
| ① | 基于 Netty 的 **NIO 通信框架**，提供**高性能的异步通信能力** |
| ② | 提供消息的**编解码框架**，可以实现 **POJO 的序列化和反序列化** |
| ③ | 提供**基于 IP 地址的白名单接入认证机制** |
| ④ | **链路的有效性校验机制**（心跳） |
| ⑤ | **链路的断连重连机制** |

##### 14.2.3 通信模型

```
                 ------1. 握手请求-------->
                 <-----2. 握手应答---------
                 ------3. 发送业务消息-----
Netty 客户端      <-----4. 发送心跳消息-----       Netty 服务端
                 ------5. 发送心跳消息-----
                 <-----6. 发送业务消息-----
```

| # | 步骤 |
|---|---|
| ① | Netty 协议栈**客户端发送握手请求消息**，携带**节点 ID** 等有效性身份认证信息 |
| ② | **服务端对握手消息进行合法性校验**：包括**节点 ID 有效性校验、节点重复登录校验、IP 地址合法性校验**；校验通过后返回**登录成功的握手应答消息** |
| ③ | 链路建立后，**客户端发送业务消息** |
| ④ | 链路建立后，**服务端发送心跳消息** |
| ⑤ | 链路建立后，**客户端发送心跳消息** |
| ⑥ | 链路建立后，**服务端发送业务消息** |
| ⑦ | **服务端退出时，服务端关闭连接**；客户端感知对方关闭连接后，**被动关闭客户端连接** |

> [!note] 全双工 + Ping-Pong
> 通信双方链路建立后，双方可进行**全双工通信**，通信方式可采用 **TWO-WAY 或 ONE-WAY**。双方之间的心跳采用 **Ping-Pong 机制**：
> - 链路**处于空闲状态**时，客户端**主动发送 Ping 消息**给服务端；服务端收到 Ping 后**发送应答 Pong** 给客户端；
> - 如果客户端**连续发送 N 条 Ping 都没有收到 Pong**，说明链路**已经挂死或处于异常状态**，客户端**主动关闭连接**，**间隔周期 T 后发起重连**，直到重连成功。

##### 14.2.4 消息定义

Netty 协议栈消息定义包含两个部分：**消息头** + **消息体**。

**Netty 消息定义表**

| 名称 | 类型 | 长度 | 描述 |
|---|---|---|---|
| `header` | `Header` | 变长 | 消息头定义 |
| `body` | `Object` | 变长 | 对于**请求消息**，它是**方法的参数**（作为示例，只支持携带一个参数）；对于**响应消息**，它是**返回值** |

**Netty 协议消息头定义（Header）**

| 名称 | 类型 | 长度(bit) | 描述 |
|---|---|---|---|
| `crcCode` | 整形 int | 32 | Netty 消息的**校验码**，由三部分组成：① **`0xABEF` 固定值**，表明该消息是 Netty 协议消息，**2 个字节**；② **主版本号**：1~255，**1 个字节**；③ **次版本号**：1~255，**1 个字节**。即 `crcCode = 0xABEF + 主版本号 + 次版本号` |
| `length` | 整形 int | 32 | **消息长度，整个消息，包括消息头和消息体** |
| `sessionID` | 长整形 long | 64 | **集群节点内全局唯一**，由**会话 ID 生成器**生成 |
| `type` | Byte | 8 | **0**：业务请求消息；**1**：业务响应消息；**2**：业务 ONE WAY 消息（既是请求又是响应消息）；**3**：握手请求消息；**4**：握手应答消息；**5**：心跳请求消息；**6**：心跳应答消息 |
| `priority` | Byte | 8 | **消息优先级：0~255** |
| `attachment` | `Map<String, Object>` | 变长 | **可选字段**，用于扩展消息头 |

**Netty 协议支持的字段类型**：`boolean`、`byte`、`int` 等**基本类型**，以及 `list`、`array`、`map`、`set` 等**集合类型**。

> [!note] 消息类型枚举（把 type 记成表格，考试直接写）
> | type 值 | 含义 |
> |---|---|
> | 0 | 业务请求消息 |
> | 1 | 业务响应消息 |
> | 2 | 业务 ONE WAY 消息（既是请求又是响应） |
> | 3 | **握手请求** `LOGIN_REQ` |
> | 4 | **握手应答** `LOGIN_RESP` |
> | 5 | **心跳请求** `HEARTBEAT_REQ` |
> | 6 | **心跳应答** `HEARTBEAT_RESP` |

##### 14.2.6 Netty 协议的编解码规范

Netty 协议 `NettyMessage` 的**编码规范**如下（使用 `java.nio.ByteBuffer` 表述；**如果采用其他缓冲区实现，必须与其等价**）：

| # | 字段 | 编码方式 |
|---|---|---|
| 1 | `crcCode` | `ByteBuffer.putInt(int value)` |
| 2 | `length` | `ByteBuffer.putInt(int value)` |
| 3 | `sessionID` | `ByteBuffer.putLong(long value)` |
| 4 | `type` | `ByteBuffer.put(long value)` —— 原文如此，**实际按 1 字节写入**（见下方笔误标注） |
| 5 | `priority` | `ByteBuffer.put(long value)` —— 同上 |
| 6 | `attachment` | 如果 **attachment 长度为 0**，表示没有可选附件，**将长度编码设为 0**：`ByteBuffer.putInt(0)`；如果**大于 0**，说明附件需要编码，具体编码规则如下（原文此处未展开具体规则，见 14.3.2 的代码实现） |

> [!warning] 原文笔误标注
> - 本节标题原文写作"**编结码**规范"，应为"**编解码**规范"；
> - 表中 `type`、`priority` 写作 `ByteBuffer.put(long value)`，但按 14.2.4 定义二者均为 **Byte（8 位）字段**，且 14.3.2 的编码器用的是 `sendBuf.writeByte(...)`。
>   **以代码为准：`type`、`priority` 各占 1 字节。**

##### 14.2.7 链路的建立

1. **客户端说明**：如果 A 节点需要调用 B 节点服务，但 A 和 B 之间**还没有物理链路**，则由**调用方主动发起连接**。考虑到安全，**链路建议需要通过基于 IP 地址或号段的黑白名单安全认证机制**。
2. 客户端与服务端**链路建立成功后，由客户端发送握手请求消息**，握手请求消息定义：
   - ① 消息头的 **`type` 字段值为 3**；
   - ② **可选附件个数为 0**；
   - ③ **消息体为空**；
   - ④ **握手消息的长度为 22 个字节**。

   服务端接收到客户端的握手消息后，**如果 IP 校验通过，返回握手成功应答消息给客户端，应用层链路建立成功**。握手应答消息定义：
   - ① 消息头的 **`type` 字段值为 4**；
   - ② **可选附件个数为 0**；
   - ③ 消息体为 **byte 类型结果：`0` = 认证成功；`-1` = 认证失败**。

> [!note] 关键解析：为什么握手消息正好是 22 字节？
> 按 14.2.4 的头定义加上 attachment 长度字段：
> `crcCode(4) + length(4) + sessionID(8) + type(1) + priority(1) + attachment长度(4) = 22`
> 消息体为空、附件数为 0，所以总长正好 22。**这个数字是验算出来的，不是背的**——理解布局比记数字重要。

##### 14.2.8 链路的关闭

在**正常的业务运行期间**，双方通过**心跳和业务消息**维持链路，**任何一方都不需要主动关闭连接**。但在以下几种情况客户端和服务端**需要关闭连接**：

| # | 场景 |
|---|---|
| ① | 当**对方宕机或重启**时，会主动关闭链路，另一方读取到操作系统的通知信号，得知对方 **RST 链路**（原文写作 REST，见笔误标注），需要关闭连接，**释放自身句柄资源** |
| ② | **消息读写过程中，发生 I/O 异常**，需要主动关闭连接 |
| ③ | **心跳消息读写过程中，发生 I/O 异常**，需要主动关闭连接 |
| ④ | **心跳超时**，需要主动关闭连接 |
| ⑤ | 发生**编码异常等不可恢复异常**，需要主动关闭连接 |

> [!warning] 原文笔误标注
> ① 中"得知对方 **REST** 链路"应为 **RST**（TCP 的 Reset 报文）。

##### 14.2.9 可靠性设计

Netty 协议栈可能运行在**非常恶劣的网络环境**中：网络超时、闪断、对方进程僵死或处理缓慢等情况都可能发生。为保证在这些极端异常场景下**仍能正常工作或自动恢复**，需要进行可靠性设计。

**心跳机制**

> [!note] 为什么要心跳（原文给出的真实动机）
> 在**凌晨等业务低谷期**，如果发生网络闪断、连接被 Hang 住，**由于没有业务消息，应用进程很难发现**；到了白天业务高峰时期，会发生**大量的网络通信失败**，严重的导致**一段时间进程内无法处理业务消息**。
> 解决办法：**在网络空闲时使用心跳机制检测链路的互通性，一旦发现网络故障，立即关闭链路，主动重连**。

具体思路（客户端 & 服务端双向）：

| # | 规则 |
|---|---|
| ① | 当网络**处于空闲状态持续时间达到 T**（连续周期 T 没有读写消息）时，**客户端主动发送 Ping 心跳消息**给服务端 |
| ② | 如果在**下一个周期 T 到来时**，客户端**没有收到**对方发来的 **Pong 心跳消息**，也没有读取到服务端发送的**其他业务消息**，则**心跳失败 +1** |
| ③ | 每当客户端接收到服务端的**业务消息或 Pong 应答消息**，将**心跳失败计数器清 0**；当**连续 N 次**没有接收到 Pong 或业务消息时，**关闭链路**，**间隔 INTERVAL 时间后发起重连** |
| ④ | **服务端**空闲状态持续时间达到 T 后，**心跳失败计数器 +1**；只要接收到客户端的 **Ping 消息或其他业务消息，计数器清 0** |
| ⑤ | 服务端**连续 N 次**没有接收到客户端的 Ping 或业务消息，**关闭链路，释放资源，等待客户端重连** |

> [!warning] 为什么必须是"连续 N 次"而不是"一次失败就断"
> 为了防止**对方短时间内繁忙没有及时返还应答造成的误判**，只有**连续 N 次检测都失败**才认定链路失败。这是所有心跳设计的通用原则（Netty 自带的 `IdleStateHandler` 也是这个思路）。

> [!note] 心跳 I/O 异常的处理
> 当**读或写心跳消息发生 I/O 异常**，说明链路已经中断，此时需要**立即关闭链路**：
> - 如果是**客户端**，需要**重新发起连接**；
> - 如果是**服务端**，需要**清空缓存的半包消息**，**等待客户端重连**。

**重连机制**

1. 为了保证**服务端有充足的时间释放资源**，在**首次断连时客户端需要等待 INTERVAL 时间后再发起重连**，而**不是失败后立即重连**；
2. **重连失败后，需要记录异常信息**，方便后续定位问题。

**重复登录保护**

1. 当客户端**握手成功后，链路处于正常状态下，不允许客户端重复登录**，以防止客户端在异常状态下**反复重连导致句柄资源被耗尽**。服务端接收到握手请求后：**先对 IP 地址做合法性校验**；校验成功后**在缓存中查看客户端是否已经登录**，如已登录则**拒绝重复登录**，**返回错误码 -1**，**同时关闭 TCP 链路**。
2. 客户端收到**握手失败的应答消息**后，**关闭客户端 TCP 链路**，**等待 INTERVAL 时间后再次发起 TCP 连接**，直到认证成功。
3. 为了防止**服务端和客户端对链路理解不一致导致客户端无法握手成功**：当**服务端连续 N 次心跳超时之后，需要重新主动关闭链路，清空该客户端的地址缓存信息**，以保证后续客户端可以重连成功，**防止被重复登录保护机制拒绝掉**。

**消息缓存重发**

1. 无论客户端还是服务端，当发生**链路中断**后，在链路恢复前，**缓存在消息队列中待发送的消息不能丢失**；等链路恢复后，**重新发送这些消息**，保证链路中断期间**消息不丢失**。
2. 考虑到**内存溢出的风险**，建议**消息缓存队列设置上限**；达到上限后，应该**拒绝继续向该队列添加新消息**（原文表述为"而不是达到上限后，应该拒绝继续向该队列添加新消息"，语义为"达到上限后应拒绝"，此处按语义标注）。

> [!warning] 原文笔误标注
> 本节中"服务端**连连续连续** N 次"、"非常**恶略**"、"**跨界点**通信"、"**Sokcet**"、"**主板本号**"、"**OxABEF**"（应为 `0xABEF`）均为原文/摘录笔误，不影响理解，此处统一标注。

##### 14.2.11 可扩展性设计

Netty 协议需要具备**可扩展能力**：业务可以**在消息头中自定义业务域字段**，例如**消息流水号、业务自定义消息头**等。通过 Netty 消息头的**可选附件 `attachment` 字段**进行扩展。

#### 14.3 Netty 协议栈开发

##### 14.3.1 数据结构定义

```java
public final class NettyMessage {
    private Header header;   // 消息头
    private Object body;     // 消息体
    // getter and setter ...
}

// 消息头
public final class Header {
    private int crcCode = 0xabef0101;                     // 默认 0xABEF + 主版本 01 + 次版本 01
    private int length;                                   // 消息长度
    private long sessionID;                               // 会话 ID
    private byte type;                                    // 消息类型（0~6）
    private byte priority;                                // 消息优先级
    private Map<String, Object> attachment = new HashMap<String, Object>();  // 附件（可扩展）
    // getter and setter ...
}
```

> [!note] `crcCode = 0xabef0101` 的含义
> 拆开看：`0xABEF` = 协议魔数（固定值）；`01` = **主版本号 1**；`01` = **次版本号 1**。
> 接收方先校验前 2 个字节是否为 `0xABEF`，就能**快速判断这是不是本协议的码流**（防止端口被其他协议误连）。

##### 14.3.2 消息编解码

分别定义 `NettyMessageEncoder` 和 `NettyMessageDecoder`（原文写作 `NettyMessageDcoder`，为笔误）用于 Netty 消息的编解码。

**编码器：继承 `MessageToByteEncoder<NettyMessage>`**

```java
public final class NettyMessageEncoder extends MessageToByteEncoder<NettyMessage> {

    MarshallingEncoder marshallingEncoder;

    public NettyMessageEncoder() throws IOException {
        this.marshallingEncoder = new MarshallingEncoder();
    }

    @Override
    protected void encode(ChannelHandlerContext ctx, NettyMessage msg, ByteBuf sendBuf) throws Exception {
        if (msg == null || msg.getHeader() == null)
            throw new Exception("The encode message is null");
        // 1) 消息头：按 14.2.6 的编码规范顺序写
        sendBuf.writeInt((msg.getHeader().getCrcCode()));    // 4 字节
        sendBuf.writeInt((msg.getHeader().getLength()));     // 4 字节（先占位，最后回填）
        sendBuf.writeLong((msg.getHeader().getSessionID())); // 8 字节
        sendBuf.writeByte((msg.getHeader().getType()));      // 1 字节
        sendBuf.writeByte((msg.getHeader().getPriority()));  // 1 字节
        sendBuf.writeInt((msg.getHeader().getAttachment().size()));  // 附件个数 4 字节
        // 2) 附件：先写 key 长度 + key 字节，再用 Marshalling 写 value
        String key = null;
        byte[] keyArray = null;
        Object value = null;
        for (Map.Entry<String, Object> param : msg.getHeader().getAttachment().entrySet()) {
            key = param.getKey();
            keyArray = key.getBytes("UTF-8");
            sendBuf.writeInt(keyArray.length);
            sendBuf.writeBytes(keyArray);
            value = param.getValue();
            marshallingEncoder.encode(value, sendBuf);
        }
        key = null; keyArray = null; value = null;   // 置空，帮助 GC
        // 3) 消息体：非空用 Marshalling 编码；为空写 0（占位长度）
        if (msg.getBody() != null) {
            marshallingEncoder.encode(msg.getBody(), sendBuf);
        } else {
            sendBuf.writeInt(0);
        }
        // 4) 回填 length：写在偏移 4 处，值为 "总长度 - 8"
        sendBuf.setInt(4, sendBuf.readableBytes() - 8);
    }
}
```

> [!note] 关键解析：为什么回填的是 `readableBytes() - 8`？
> 因为对端用的是 **`LengthFieldBasedFrameDecoder`**，而它的帧长计算公式是：
> $$\text{frameLength} = \text{lengthFieldValue} + \text{lengthAdjustment} + \text{lengthFieldEndOffset}$$
> 本例 `lengthFieldOffset = 4`、`lengthFieldLength = 4` → `lengthFieldEndOffset = 8`，`lengthAdjustment = 0`。
> 于是解码器算出的帧长 = `length值 + 8`。要让它等于真实总长，编码时就必须写 **`总长 - 8`**。
> **这正是 `setInt(4, ... - 8)` 里那个 8 的来历**——不是笔误，而是与解码器约定好的偏移补偿。

**Marshalling 编码工具类**

```java
public class MarshallingEncoder {
    private static final byte[] LENGTH_PLACEHOLDER = new byte[4];   // 4 字节长度占位
    Marshaller marshaller;

    public MarshallingEncoder() throws IOException {
        marshaller = MarshallingCodecFactory.buildMarshalling();
    }

    protected void encode(Object msg, ByteBuf out) throws Exception {
        try {
            int lengthPos = out.writerIndex();      // 记住当前写指针
            out.writeBytes(LENGTH_PLACEHOLDER);     // 先占 4 字节
            ChannelBufferByteOutput output = new ChannelBufferByteOutput(out);
            marshaller.start(output);               // 开始序列化，输出到 ByteBuf
            marshaller.writeObject(msg);
            marshaller.finish();
            // 回填：对象序列化后的长度 = 当前写指针 - 起始位置 - 4（占位本身）
            out.setInt(lengthPos, out.writerIndex() - lengthPos - 4);
        } finally {
            marshaller.close();
        }
    }
}
```

> [!note] "长度前缀 + 对象"是本章编码的统一套路
> 两层长度前缀：
> 1. **外层**：`NettyMessage` 的 `length` 字段（整个消息长度，给 `LengthFieldBasedFrameDecoder` 切帧用）；
> 2. **内层**：Marshalling 编码时先写 4 字节占位，序列化完再回填（**单个对象**的长度，给 `MarshallingDecoder` 的 `slice` 用）。
> 这个"先占位后回填"的写法，避免了为了算长度而先把对象序列化到临时缓冲区的额外拷贝。

**解码器：继承 `LengthFieldBasedFrameDecoder`**

```java
/*
 * 继承 LengthFieldBasedFrameDecoder 解码器，它自动支持 TCP 粘包和半包处理，
 * 只需要给出标识消息长度的字段偏移量和消息长度自身所占字节数，
 * Netty 就能实现对半包自动处理。
 */
public class NettyMessageDecoder extends LengthFieldBasedFrameDecoder {

    MarshallingDecoder marshallingDecoder;

    public NettyMessageDecoder(int maxFrameLength, int lengthFieldOffset, int lengthFieldLength) throws IOException {
        super(maxFrameLength, lengthFieldOffset, lengthFieldLength);
        marshallingDecoder = new MarshallingDecoder();
    }

    @Override
    protected Object decode(ChannelHandlerContext ctx, ByteBuf in) throws Exception {
        // 调用父类的解码方法后，返回的就是整包消息或为空
        ByteBuf frame = (ByteBuf) super.decode(ctx, in);
        // 如果为空说明是半个包消息，直接返回，继续由 I/O 线程读取后续码流
        if (frame == null) {
            return null;
        }
        NettyMessage message = new NettyMessage();
        Header header = new Header();
        header.setCrcCode(frame.readInt());
        header.setLength(frame.readInt());
        header.setSessionID(frame.readLong());
        header.setType(frame.readByte());
        header.setPriority(frame.readByte());

        int size = frame.readInt();          // 附件个数
        if (size > 0) {
            Map<String, Object> attch = new HashMap<String, Object>(size);
            int keySize = 0;
            byte[] keyArray = null;
            String key = null;
            for (int i = 0; i < size; i++) {
                keySize = frame.readInt();
                keyArray = new byte[keySize];
                frame.readBytes(keyArray);
                key = new String(keyArray, "UTF-8");
                attch.put(key, marshallingDecoder.decode(frame));   // value 用 Marshalling 解
            }
            keyArray = null;
            key = null;
            header.setAttachment(attch);
        }
        if (frame.readableBytes() > 4) {     // 还有内容才解消息体（>4 是为了跳过"空体"的 0 占位）
            message.setBody(marshallingDecoder.decode(frame));
        }
        message.setHeader(header);
        return message;
    }
}
```

**Marshalling 解码工具类**

```java
public class MarshallingDecoder {
    private final Unmarshaller unmarshaller;

    public MarshallingDecoder() throws IOException {
        unmarshaller = MarshallingCodecFactory.buildUnMarshalling();
    }

    protected Object decode(ByteBuf in) throws Exception {
        int objectSize = in.readInt();                        // 读出对象长度
        ByteBuf buf = in.slice(in.readerIndex(), objectSize); // 切片：零拷贝视图（不复制字节）
        ByteInput input = new ChannelBufferByteInput(buf);
        try {
            unmarshaller.start(input);
            Object obj = unmarshaller.readObject();
            unmarshaller.finish();
            in.readerIndex(in.readerIndex() + objectSize);    // 手动推进读指针
            return obj;
        } finally {
            unmarshaller.close();
        }
    }
}
```

> [!warning] 三个易错点（本章最硬的地方）
> 1. **`super.decode(ctx, in)` 返回 `null` 必须原样返回 `null`**——那代表**半包**，Netty 会继续累积字节后再次调用。**自己 return 别的东西会破坏父类累积器状态**。
> 2. **`in.slice()` 是共享底层内存的视图**，所以必须紧跟 `in.readerIndex(readerIndex + objectSize)` 推进读指针；**不要**对 slice 做 `release()`（它和父 buffer 共享引用计数）。
> 3. **解码顺序必须与编码顺序严格一致**（crcCode → length → sessionID → type → priority → attachment size → 附件 → body），错一个字节整个流就错位，且**错位后无法自愈**，只能关链路。

##### 14.3.3 握手和安全认证

**① 握手认证的客户端 Handler：通道激活时发起握手**

```java
public class LoginAuthReqHandler extends ChannelHandlerAdapter {

    // 发送握手请求消息：链路激活（TCP 连接建立）时立刻发
    @Override
    public void channelActive(ChannelHandlerContext ctx) throws Exception {
        ctx.writeAndFlush(buildLoginReq());
    }

    // 处理服务端返回的握手应答消息
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        NettyMessage message = (NettyMessage) msg;

        // 如果是握手应答消息，需要判断是否认证成功
        if (message.getHeader() != null
                && message.getHeader().getType() == MessageType.LOGIN_RESP.value()) {
            byte loginResult = (byte) message.getBody();
            if (loginResult != (byte) 0) {
                // 握手失败，关闭连接
                ctx.close();
            } else {
                System.out.println("Login is ok : " + message);
                ctx.fireChannelRead(msg);   // 认证通过，继续向后传播
            }
        } else {   // 如果不是握手应答消息，直接传给后面的 ChannelHandler 处理
            ctx.fireChannelRead(msg);
        }
    }

    private NettyMessage buildLoginReq() {
        NettyMessage message = new NettyMessage();
        Header header = new Header();
        header.setType(MessageType.LOGIN_REQ.value());   // type = 3
        message.setHeader(header);
        return message;
    }

    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        ctx.fireExceptionCaught(cause);   // 继续向后传播异常，由尾部 Handler 处理
    }
}
```

**② 握手认证的服务端 Handler：白名单 + 重复登录保护**

```java
public class LoginAuthRespHandler extends ChannelHandlerAdapter {

    private Map<String, Boolean> nodeCheck = new ConcurrentHashMap<String, Boolean>();  // 已登录节点缓存
    private String[] whitekList = { "127.0.0.1", "192.168.1.104" };                     // IP 白名单

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        NettyMessage message = (NettyMessage) msg;

        // 如果是握手请求消息则处理，其它消息透传
        if (message.getHeader() != null
                && message.getHeader().getType() == MessageType.LOGIN_REQ.value()) {
            // 通过 ChannelHandlerContext 获取客户端地址，进行黑白名单校验
            String nodeIndex = ctx.channel().remoteAddress().toString();
            NettyMessage loginResp = null;
            // 重复登录，拒绝
            if (nodeCheck.containsKey(nodeIndex)) {
                loginResp = buildResponse((byte) -1);
            } else {
                InetSocketAddress address = (InetSocketAddress) ctx.channel().remoteAddress();
                String ip = address.getAddress().getHostAddress();
                boolean isOK = false;
                for (String WIP : whitekList) {
                    if (WIP.equals(ip)) {
                        isOK = true;
                        break;
                    }
                }
                loginResp = isOK ? buildResponse((byte) 0) : buildResponse((byte) -1);
                if (isOK)
                    nodeCheck.put(nodeIndex, true);   // 记录已登录
            }
            System.out.println("The login response is : " + loginResp
                    + " body [" + loginResp.getBody() + "]");
            ctx.writeAndFlush(loginResp);
        } else {
            ctx.fireChannelRead(msg);
        }
    }

    private NettyMessage buildResponse(byte result) {
        NettyMessage message = new NettyMessage();
        Header header = new Header();
        header.setType(MessageType.LOGIN_RESP.value());   // type = 4
        message.setHeader(header);
        message.setBody(result);      // 0 = 成功；-1 = 失败
        return message;
    }

    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        nodeCheck.remove(ctx.channel().remoteAddress().toString());  // 删除缓存，避免残留导致无法重登
        ctx.close();
        ctx.fireExceptionCaught(cause);
    }
}
```

> [!note] 服务端握手三步校验（对应 14.2.7）
> | 步骤 | 代码动作 | 失败结果 |
> |---|---|---|
> | 1. 重复登录校验 | `nodeCheck.containsKey(nodeIndex)` | 返回 `-1` |
> | 2. IP 白名单校验 | 遍历 `whitekList` 比对 `address.getAddress().getHostAddress()` | 返回 `-1` |
> | 3. 记录登录态 | `nodeCheck.put(nodeIndex, true)` | 返回 `0`，链路建立成功 |

> [!warning] `exceptionCaught` 里一定要 `nodeCheck.remove(...)`
> 否则客户端异常断开后缓存里仍留着它的地址，等它重连时会被**重复登录保护**直接拒掉（返回 -1 → 客户端关链 → 再等 INTERVAL 重连 → 又被拒），形成**永远连不上**的死循环。这正是 14.2.9 讲的"防止服务端和客户端对链路理解不一致"。

##### 14.3.4 心跳检测机制

握手成功后，**由客户端主动发送心跳消息**，服务端接收到心跳消息后**返回心跳应答消息**。由于心跳消息的目的是**检测链路的可用性**，因此**不需要携带消息体**。

**客户端心跳**

```java
public class HeartBeatReqHandler extends ChannelHandlerAdapter {

    private volatile ScheduledFuture<?> heartBeat;   // 心跳定时任务句柄，用于取消

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        NettyMessage message = (NettyMessage) msg;
        // 握手成功，主动发送心跳消息
        if (message.getHeader() != null
                && message.getHeader().getType() == MessageType.LOGIN_RESP.value()) {
            // 启动无限循环定时器用于定期发送心跳消息。默认 5000，即每 5 秒发送一条心跳消息
            heartBeat = ctx.executor().scheduleAtFixedRate(
                    new HeartBeatReqHandler.HeartBeatTask(ctx), 0, 5000, TimeUnit.MILLISECONDS);
        }
        // 用于接收服务端发送的心跳应答消息
        else if (message.getHeader() != null
                && message.getHeader().getType() == MessageType.HEARTBEAT_RESP.value()) {
            System.out.println("Client receive server heart beat message : ---> " + message);
        } else {
            ctx.fireChannelRead(msg);
        }
    }

    private class HeartBeatTask implements Runnable {
        private final ChannelHandlerContext ctx;

        public HeartBeatTask(final ChannelHandlerContext ctx) {
            this.ctx = ctx;
        }

        @Override
        public void run() {
            NettyMessage heatBeat = buildHeatBeat();
            System.out.println("Client send heart beat messsage to server : ---> " + heatBeat);
            ctx.writeAndFlush(heatBeat);
        }

        private NettyMessage buildHeatBeat() {
            NettyMessage message = new NettyMessage();
            Header header = new Header();
            header.setType(MessageType.HEARTBEAT_REQ.value());   // type = 5
            message.setHeader(header);
            return message;
        }
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        if (heartBeat != null) {
            heartBeat.cancel(true);   // 异常时取消定时任务，防止线程泄漏
            heartBeat = null;
        }
        ctx.fireExceptionCaught(cause);
    }
}
```

**服务端心跳应答**

```java
public class HeartBeatRespHandler extends ChannelHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        NettyMessage message = (NettyMessage) msg;
        // 返回心跳应答消息
        if (message.getHeader() != null
                && message.getHeader().getType() == MessageType.HEARTBEAT_REQ.value()) {
            System.out.println("Receive client heart beat message : ---> " + message);
            NettyMessage heartBeat = buildHeatBeat();
            System.out.println("Send heart beat response message to client : ---> " + heartBeat);
            ctx.writeAndFlush(heartBeat);
        } else {
            ctx.fireChannelRead(msg);
        }
    }

    private NettyMessage buildHeatBeat() {
        NettyMessage message = new NettyMessage();
        Header header = new Header();
        header.setType(MessageType.HEARTBEAT_RESP.value());   // type = 6
        message.setHeader(header);
        return message;
    }
}
```

> [!note] 心跳实现的三个真实参数
> | 参数 | 取值 | 位置 |
> |---|---|---|
> | 心跳周期 | **5000 毫秒（5 秒）** | `scheduleAtFixedRate(task, 0, 5000, TimeUnit.MILLISECONDS)` |
> | 初始延迟 | **0** | 同上 |
> | 调度器 | **`ctx.executor()`** | 即该 Channel 绑定的 `[[EventLoop]]`，保证心跳也在同一线程串行执行，无需加锁 |

> [!note] 为什么用 `ctx.executor().scheduleAtFixedRate` 而不是新建 `ScheduledExecutorService`
> `ctx.executor()` 返回的就是**该 Channel 绑定的 EventLoop**，它本身就是一个支持定时任务的单线程执行器。这样心跳的 `writeAndFlush` 与普通业务读写**在同一个线程里串行执行**，符合 Netty 的**无锁化串行设计**（第 21 章会展开），也避免了多线程并发写同一个 Channel。

> [!info] 建议复习原书图表：14.2.3 节「Netty 协议栈通信模型图」
> 一句话概括：图中握手 → 业务/心跳双向收发 → 服务端退出客户端被动关闭，标出了 6 个步骤的时序；
> 核心结论是**握手是链路可用的前置条件，心跳是链路存活的持续证明**，二者共同构成私有协议栈的可靠性基石。

> [!question] 第 14 章自测
> 1. Java 分布式跨节点通信有哪 4 种方式？
> 2. 消息头 6 个字段的类型与长度？`type` 的 0~6 分别是什么？
> 3. 握手请求为什么是 22 字节？
> 4. 编码器里 `setInt(4, readableBytes() - 8)` 的 8 从哪来？
> 5. `NettyMessageDecoder` 为什么必须继承 `LengthFieldBasedFrameDecoder`？`super.decode()` 返回 null 时怎么办？
> 6. 重复登录保护为什么要在 `exceptionCaught` 里 remove 缓存？
> 7. 心跳为什么用 `ctx.executor()`？

---

## 原理篇：拆开 Netty 的四个核心抽象

### 第 15 章 ByteBuf 和相关辅助类

> [!abstract] 本章主线
> JDK 的 `ByteBuffer` 只有**一个位置指针**，读写切换必须 `flip()`/`clear()`，且**长度固定不能伸缩**。Netty 的 **ByteBuf** 用**两个指针 `readerIndex` / `writerIndex`** 彻底解决这个问题，并在此之上提供了**动态扩容、mark/reset、查找、派生视图、池化分配**等能力。

> [!info] 原文完整性说明
> 语料中本章包含 **15.1、15.1.1、15.1.2、15.3、15.3.1~15.3.4**；**15.2（ByteBuf 源码剖析 / 读写指针实现）、15.4（引用计数相关）未出现在语料中**，如实标注，不补写。凡涉及 `retain()/release()` 与 `Unpooled` 的内容，均在下方明确标注为"补充"。

#### 15.1 ByteBuf 功能说明

进行数据传输时往往需要使用**缓冲区**；常用的缓冲区是 JDK NIO 类库提供的 `java.nio.Buffer`，它有 **7 个子类**（分别实现除 `boolean` 外的基础类型缓冲区），对于 NIO 编程主要使用 **`ByteBuffer`**。

> [!note] `ByteBuffer` 的三个缺点（Netty 重新造轮子的理由）
> | # | 缺点 |
> |---|---|
> | ① | **`ByteBuffer` 长度固定**，一旦分配**不能动态扩展和收缩** |
> | ② | **`ByteBuffer` 只有一个标识位置的指针 `position`**，读写时需要手工调用 `flip()` 和 `rewind()` 等，使用者必须小心谨慎地处理这些 API，**否则很容易导致处理失败** |
> | ③ | `ByteBuffer` 的 **API 功能有限** |
>
> 为了弥补这些不足，Netty 实现了自己的 `ByteBuf`。

##### 15.1.1 ByteBuf 工作原理

`ByteBuf` 依然是一个 **byte 数组的缓冲区**，基本功能与 JDK 的 `ByteBuffer` 一致。

**JDK `ByteBuffer` 的典型用法（对比用，记住它有多啰嗦）**

```java
ByteBuffer buffer = ByteBuffer.allocate(80);
String value = "xxx";
buffer.put(value.getBytes());
buffer.flip();                              // 将 position 重置为 0，将 limit 重置为原先 position 位置
byte[] vArray = new byte[buffer.remaining()];
buffer.get(vArray);
String decodeValue = new String(vArray);
```

> [!note] `ByteBuf` 的双指针模型（本章第一核心考点）
> `ByteBuf` 通过**两个位置指针**协助缓冲区读写：
> - **读操作使用 `readerIndex`**，**写操作使用 `writerIndex`**；
> - 二者**初始都是 0**；**写入数据 → `writerIndex` 增加**；**读取数据 → `readerIndex` 增加**，但**不会超过 `writerIndex`**；
> - **`0 ~ readerIndex`**：已读区域，被视为 **discard**，调用 `discardReadBytes()` 可释放这部分空间，**等价于 `ByteBuffer` 的 `compact()`**；
> - **`readerIndex ~ writerIndex`**：**可读取区域**，等价于 `ByteBuffer` 中 `position ~ limit` 之间的数据；
> - **`writerIndex ~ capacity`**：**可写区域**，等价于 `ByteBuffer` 中 `limit ~ capacity` 之间的可用空间。

```
读取 M（M < N）个字节之后：

| discardable bytes | readable bytes | writable bytes |
|                   |                |                |
0              M=readerIndex    N=writerIndex      capacity

调用 discardReadBytes() 之后：

| readable bytes    | writable bytes                |
|                   |                               |
0=readerIndex     N-M=writerIndex                capacity
```

> [!note] 关键解析：为什么双指针就不需要 `flip()`
> 由于**写操作不修改 `readerIndex`，读操作不修改 `writerIndex`**，读写之间**不再需要调整位置指针**。这就是 `ByteBuf` 相对 `ByteBuffer` 最本质的改进：**把"模式切换"这个易错动作从 API 里彻底删掉了**。

**`ByteBuf` 如何实现动态扩展？**

JDK `ByteBuffer` 在 `put` 操作前需要**校验剩余空间是否足够**；如果不够，需要**重新申请空间，并将原有 `ByteBuffer` 复制到新创建的 `ByteBuffer` 中，最后释放老的**：

```java
if (this.buffer.remaining() < needSize) {
    int toBeExtSize = needSize > 128 ? needSize : 128;      // 不足 128 就扩 128
    ByteBuffer tmpBuffer = ByteBuffer.allocate(this.buffer.capacity() + toBeExtSize);
    this.buffer.flip();
    tmpBuffer.put(this.buffer);
    this.buffer = tmpBuffer;
}
```

> [!warning] 原文笔误标注
> 上述示例代码中原文写作 `remaning()`、`capcacity()`，正确拼写为 **`remaining()`、`capacity()`**；`this.buffer = tmpBuffer()` 应为 **`this.buffer = tmpBuffer`**（多了括号）。此处按正确形式保留并标注。

> [!note] Netty 的做法
> JDK 的做法要求**每次 `put` 前都要加入这段校验代码**。为了解决这个问题，**`ByteBuf` 的 `write` 操作把这段校验逻辑封装起来，自动扩展**——使用者只管 `writeXXX()`，扩容对调用方透明。

> [!note] 与 NIO `Channel` 的互操作
> 由于 NIO 的 `Channel` 读写参数都是 `ByteBuffer`，因此 Netty 的 `ByteBuf` 接口**必须提供 API 方便地将 `ByteBuf` 转换成 `ByteBuffer`，或将 `ByteBuffer` 包装成 `ByteBuf`**（见 15.1.2 第 10 点 `nioBuffer()`）。

##### 15.1.2 ByteBuf 功能介绍

###### 15.1.2-1 顺序读操作（read）

| 方法名 | 返回值 | 说明 |
|---|---|---|
| `readBoolean` | `boolean` | 从 `readerIndex` 开始获取 boolean 值，`readerIndex` **增加 1** |
| `readInt` | `int` | 从 `readerIndex` 开始获取 int 值，`readerIndex` **增加 4**（原文写成"获取 boolean 值"，系笔误） |
| 各种基本类型… | — | 同理，`readByte/Short/Long/Float/Double/Char` 等各按字节数推进 |
| `readBytes(int length)` | `ByteBuf` | 将当前 ByteBuf 的数据读取到**新创建的 ByteBuf** 中，长度 `length`。成功后返回的新 ByteBuf `readerIndex=0`、`writerIndex=length`。**若 `length` 大于当前可写字节数，抛 `IndexOutOfBoundsException`** |
| `readSlice(int length)` | `ByteBuf` | 返回当前 ByteBuf 新创建的**子区域**；子区域与原 ByteBuf **共享缓冲区**，但**独立维护自己的 `readerIndex`/`writerIndex`**；新区域 `readerIndex=0`、`writerIndex=length`；超长抛异常 |
| `readBytes(ByteBuf dst)` | `ByteBuf` | 读到目标 ByteBuf，**直到目标没有剩余空间可写**；完成后当前 `readerIndex += 读取字节数`；**若目标可写字节数大于当前可读字节数，抛异常** |
| `readBytes(ByteBuf dst, int length)` | `ByteBuf` | 读取 `length` 字节；完成后当前 `readerIndex += length` |
| `readBytes(ByteBuf dst, int dstIndex, int length)` | `ByteBuf` | 指定目标起始索引 |
| `readBytes(byte[] dst)` | `ByteBuf` | 读到目标 byte 数组，长度 `dst.length`；完成后 `readerIndex += dst.length` |
| `readBytes(byte[] dst, int dstIndex, int length)` | `ByteBuf` | 指定数组起始位置与长度 |
| `readBytes(ByteBuffer dst)` | `ByteBuf` | 读到目标 `ByteBuffer`，**直到位置指针到达 `ByteBuffer` 的 limit** |
| `readBytes(OutputStream, int length)` | `ByteBuf` | 读到目标输出流，长度 `length` |
| `readBytes(GatheringByteChannel out, int length)` | `int` | 写入目标 `GatheringByteChannel`，**最大写入 `length` 字节**。由于 `GatheringByteChannel` 是**非阻塞 Channel**，**不能保证一次写完所有字节（存在"写半包"问题）**，因此**实际写入字节数范围为 `[0, length]`**；成功后当前 `readerIndex += 实际写入字节数` |

> [!warning] `readBytes(GatheringByteChannel, length)` 的返回值是 `int` 且可能是 0
> 这是**唯一一个返回实际写入字节数**的 read 系列方法，因为非阻塞 Channel 可能一个字节都写不进去。**不要假设它一定写完 `length`**，必须按返回值推进逻辑（这与 Netty 里所有"写半包"处理思路一致）。

###### 15.1.2-2 顺序写操作（write）

| 方法名 | 返回值 | 说明 |
|---|---|---|
| `writeBoolean(boolean value)` | `ByteBuf` | 写入参数，成功后 **`writerIndex + 1`** |
| `writeXxx(xxx)` | `ByteBuf` | 其他基本类型同理 |
| `writeBytes(ByteBuf src)` | `ByteBuf` | 将 `src` 中**所有可读字节**写入当前 ByteBuf，成功后 `writerIndex += src.readableBytes()`；**若 `src` 可读字节数大于当前可写字节数，抛 `IndexOutOfBoundsException`** |
| `writeBytes(ByteBuf src, int length)` | `ByteBuf` | 写入 `length` 字节 |
| `writeBytes(ByteBuf src, int srcIndex, int length)` | `ByteBuf` | 指定源起始索引 |
| `writeBytes(byte[] src)` | `ByteBuf` | 写入 byte 数组 |
| `writeBytes(byte[] src, int srcIndex, int length)` | `ByteBuf` | 指定起始与长度 |
| `writeBytes(ByteBuffer src)` | `ByteBuf` | 写入 JDK `ByteBuffer` |
| `writeBytes(InputStream in, int length)` | `int` | 从 `InputStream` 写入，**最大写入 `length` 字节**，返回实际写入数 |
| `writeBytes(ScatteringByteChannel in, int length)` | — | 从 `ScatteringByteChannel` 写入 |

###### 15.1.2-3 readerIndex 和 writerIndex

```
+-------------------+-------------------------+---------------+
| discardable bytes | readable bytes(Content) | writable bytes |
+-------------------+-------------------------+---------------+
|                   |                         |               |
0     <=      readerIndex     <=        writerIndex  <=    capacity
```

- Netty 提供**两个指针变量**支持顺序读和写入：`readerIndex`（读取索引）、`writerIndex`（写入索引）；两个指针把缓冲区**分割成三个区域**；
- **`discardable bytes`** 表示**已读过的缓冲区**，可调用 **`discardReadBytes`** 操作来**重用这部分空间，节约内存，防止 `ByteBuf` 动态扩展**；
  典型场景：当 TCP 底层产生**粘包**时，**几百个整包消息被 TCP 粘包后作为一个整包发送**，此时通过 `discardReadBytes` 可以**重用之前已经解码过的缓冲区**。

###### 15.1.2-4 Discardable bytes

> [!warning] `discardReadBytes()` 有代价
> 调用 `discardReadBytes()` 方法**会发生字节数组的内存复制**，所以**频繁调用将会导致性能下降**。
> 它换来的是"不扩容"，因此**只在确认已读区域很大、复用收益明显时才调用**（例如粘包场景累积了大量已解码字节）。

###### 15.1.2-5 clear 操作

`clear()`：**将 `readerIndex` 和 `writerIndex` 恢复为原始值，即都为 0**。

> [!note] 与 JDK 的区别
> JDK `ByteBuffer.clear()` 只是移动 `position/limit`，不擦除数据；Netty `ByteBuf.clear()` 也是**只重置两个索引**——**不会清空内存内容**，所以它是廉价的（无内存复制）。

###### 15.1.2-6 Mark 和 Reset

当对缓冲区进行读操作时，由于某种原因可能需要**对之前的操作进行回滚**（回滚 = 重新设置索引信息）。Netty 的 `ByteBuf` 也有 Mark / Reset 接口；因为 ByteBuf 有**读索引和写索引**，所以它**共有 4 个方法**：

| 方法 | 语义 |
|---|---|
| `markReaderIndex()` | 将当前的 `readerIndex` 备份到 `markedReaderIndex` |
| `resetReaderIndex()` | 将当前的 `readerIndex` 设置为 `markedReaderIndex` |
| `markWriterIndex()`（原文写作 `makrWriterIndex`，笔误） | 将当前的 `writerIndex` 备份到 `markedWriterIndex` |
| `resetWriterIndex()` | 将当前的 `writerIndex` 设置为 `markedWriterIndex` |

> [!tip] mark/reset 的典型用途
> 解码器里"先试着读，读不够就回滚"：`markReaderIndex()` → 尝试 `readInt()` → 发现可读字节不足 → `resetReaderIndex()` → 返回 `null` 等下一包。这正是 `LengthFieldBasedFrameDecoder` 等解码器的内部套路。

> [!warning] 原文编号缺失标注
> 15.1.2 中编号从 **6（Mark 和 Reset）直接跳到 8（查找操作）**，**原文缺 7**。此处如实保留，不臆造第 7 点内容。

###### 15.1.2-8 查找操作

需要查找 `ByteBuf` 中某个字符（例如通过 `"\r\n"`）时，有以下方法：

| 方法 | 说明 |
|---|---|
| `indexOf(int fromIndex, int toIndex, byte value)` | 定位**首次出现 value 的位置**，起始索引 `fromIndex`，终点 `toIndex`；**没找到返回 -1**，否则返回索引 |
| `bytesBefore(byte value)` | 起始索引 `readerIndex`，终点 `writerIndex`；没找到返回 -1，否则返回**第一条满足搜索条件的位置索引** |
| `bytesBefore(int length, byte value)` | 起始 `readerIndex`，终点 `readerIndex + length` |
| `bytesBefore(int index, int length, byte value)` | 指定起始索引与长度 |
| `forEachByte(ByteBufProcessor processor)` | 遍历**当前可读字节数组**，与 `ByteBufProcessor` 设置的条件比对，满足则返回位置索引，否则 **-1** |
| `forEachByteDesc(ByteBufProcessor processor)` | 同 ⑤，但采用**逆序**迭代：从 **`writerIndex - 1`** 开始，直到 `readerIndex` |

> [!note] `ByteBufProcessor` 预定义常量（查找常用值）
> | 常量 | 含义 |
> |---|---|
> | `FIND_NUL` | `NUL (0x00)` |
> | `FIND_CR` | `CR ('\r')` |
> | `FIND_LF` | `LF ('\n')` |
> | `FIND_CRLF` | `CR ('\r')` **或** `LF ('\n')` |
> | `FIND_LINEAR_WHITESPACE` | `' '` 或 `'\t'` |
>
> 这正是 `LineBasedFrameDecoder` / `DelimiterBasedFrameDecoder` 能高效工作的底层支撑。

###### 15.1.2-9 Derived buffers（派生缓冲区）

| 方法 | 说明 |
|---|---|
| `duplicate()` | 返回当前 ByteBuf 的**复制对象**，与原 ByteBuf **共享缓冲区内容**，但**各自维护独立索引** |
| `copy()` | 复制一个**新的 ByteBuf**，**内容和索引都独立** |
| `copy(int index, int length)` | 复制指定区间 |
| `slice()` | 返回当前 ByteBuf 的**可读子缓冲区**（`readerIndex` → `writerIndex`），与原对象**共享内容，索引独立** |
| `slice(int index, int length)` | 返回指定区间的子缓冲区 |

> [!warning] `duplicate/slice` vs `copy` —— 决定你会不会踩坑
> | | 是否复制内存 | 索引 | 引用计数 | 典型风险 |
> |---|---|---|---|---|
> | `duplicate()` / `slice()` | ❌ **共享** | 独立 | **与父 buffer 共享** | 父 buffer 被 release 后子视图就废了；子视图改动会影响父 buffer |
> | `copy()` | ✅ **独立拷贝** | 独立 | **独立计数** | 有拷贝开销 |

###### 15.1.2-10 转换成标准的 ByteBuffer

| 方法 | 说明 |
|---|---|
| `ByteBuffer nioBuffer()` | 将当前 ByteBuf 的**可读缓冲区转换成 `ByteBuffer`**；二者**共享同一个缓冲区内容引用**；**对 `ByteBuffer` 的读写操作不会修改原 ByteBuf 的读写索引**；**返回后的 `ByteBuffer` 无法感知原 ByteBuf 的动态扩展操作** |
| `ByteBuffer nioBuffer(int index, int length)` | 将从 `index` 开始、长度 `length` 的缓冲区转换成 `ByteBuffer` |

> [!warning] `nioBuffer()` 的陷阱
> 因为 `ByteBuffer` **无法感知 ByteBuf 的动态扩展**，如果在拿到 `nioBuffer()` 之后又往 ByteBuf 里 `write`（触发扩容），之前的 `ByteBuffer` 就指向旧内存，**读写结果不可预期**。约定：**先写完再转，转完别再写**。

###### 15.1.2-11 随机读写（set 和 get）

| 要点 | 说明 |
|---|---|
| ① | `set`/`get` 方法的参数**都可以加入位置索引**；无论 `get` 或 `set`，**ByteBuf 都会对其索引和长度等进行合法性校验** |
| ② | **`set` 与 `write` 最大的不同：`set` 不支持动态扩展缓冲区**，所以使用者**必须保证当前可写缓冲区的字节数大于需要写入的字节长度**，否则会抛出**数组或缓冲区越界异常** |

> [!note] 一张表记住 read/write/get/set
> | 系列 | 是否移动指针 | 是否支持扩容 |
> |---|---|---|
> | `readXxx()` | ✅ 推进 `readerIndex` | — |
> | `writeXxx()` | ✅ 推进 `writerIndex` | ✅ **自动扩容** |
> | `getXxx(index)` | ❌ 不动指针 | — |
> | `setXxx(index, value)` | ❌ 不动指针 | ❌ **不扩容，越界即抛异常** |

#### 15.2 ByteBuf 的读写指针与源码实现（语料未提供）

> [!warning] 原文缺失标注
> 语料中**没有 15.2 的内容**（本章从 15.1.2 直接跳到 15.3）。按规范**如实标注，不编造**。
> 复习时可自行补：`AbstractByteBuf` 的 `writeBytes`/`readBytes` 实现、`calculateNewCapacity`（扩容阈值 **4MB** 前后策略不同）、`checkNewCapacity` 与 `maxCapacity` 校验，以及 `UnpooledHeapByteBuf` / `UnpooledDirectByteBuf` / `PooledByteBuf` 的差异。

#### 15.3 ByteBuf 相关的辅助类功能介绍

##### 15.3.1 ByteBufHolder

`ByteBufHolder` 是 **ByteBuf 的容器**。由于**不同的协议消息体可以包含不同的字段和功能**，因此需要对 ByteBuf 进行**包装和抽象**，不同子类可以有不同实现。为满足这些定制化需求，Netty 抽象出了 `ByteBufHolder` 对象——它**包含了一个 ByteBuf**，另外还提供**一些其他实用方法**；使用者**继承 `ByteBufHolder` 接口后可以封装自己的实现**。

> [!note] 自带实现举例
> **`DatagramPacket`**（第 12 章 UDP 用过）、**`HttpContent`**（第 10 章 HTTP 用过）都是 `ByteBufHolder` 的实现。这解释了为什么它们都有 `content()` 方法返回 `ByteBuf`。

##### 15.3.2 ByteBufAllocator

`ByteBufAllocator` 是**字节缓冲区分配器**。按照 Netty 的缓冲区实现不同，共有**两种不同的分配器**：**基于内存池的字节缓冲分配器**和**普通的字节缓冲分配器**。

```
ByteBufAllocator
    +---- AbstractByteBufAllocator
                +---- PooledByteBufAllocator      （池化）
                +---- UnpooledByteBufAllocator    （非池化，原文写作 Unpoooled，多了一个 o）
```

| 方法名 | 返回值 | 功能说明 |
|---|---|---|
| `buffer()` | `ByteBuf` | 分配一个字节缓冲区，**缓冲区类型由 `ByteBufAllocator` 的实现类决定** |
| `buffer(int initialCapacity)` | `ByteBuf` | 分配**初始容量**为 `initialCapacity` 的缓冲区 |
| `buffer(int initialCapacity, int maxCapacity)` | `ByteBuf` | 分配初始容量 `initialCapacity`、**最大容量** `maxCapacity` 的缓冲区 |
| `ioBuffer(int initialCapacity, int maxCapacity)` | `ByteBuf` | 分配一个 **direct Buffer**（直接内存）；**direct Buffer 性能更高** |
| `heapBuffer(int initialCapacity, int maxCapacity)` | `ByteBuf` | 分配一个 **heap buffer**（堆内存） |
| `directBuffer(int initialCapacity, int maxCapacity)` | `ByteBuf` | 分配一个 **direct Buffer**（原文写作 `dirctBuffer`，缺 e） |
| `compositeBuffer(int numComponents)` | `CompositeByteBuf` | 分配一个 `CompositeByteBuf`，内存类型由实现类决定 |
| `isDirectBufferPooled()` | `boolean` | 是否使用了**直接内存池** |

> [!note] 堆内 vs 堆外 vs 池化 —— 三维选择
> | 维度 | 选项 | 特点 |
> |---|---|---|
> | 内存位置 | **heap（堆内）** | 分配/回收快，GC 管理；Socket 读写时**多一次到堆外内存的拷贝** |
> | | **direct（堆外）** | **Socket 读写少一次拷贝（性能更高）**；分配/释放成本高，**不受 GC 直接管理**，泄漏风险高 |
> | 分配方式 | **Pooled（池化）** | 复用内存块，**减少分配与 GC 压力**，高并发下的首选 |
> | | **Unpooled（非池化）** | 每次新建，简单但频繁分配有开销 |
>
> Netty 默认（`ByteBufAllocator.DEFAULT`）在支持的环境下走**池化 + 直接内存**，这是"Netty 为什么快"的一环（第 21 章）。

> [!info] 补充（语料未含）：`Unpooled` 工具类
> `io.netty.buffer.Unpooled` 是**非池化 ByteBuf 的工厂 + 工具集**，全书示例大量使用：
> | 方法 | 用途 | 本书出现位置 |
> |---|---|---|
> | `Unpooled.copiedBuffer(byte[]/String/CharSequence, Charset)` | 用给定内容**创建**一个非池化 ByteBuf | 第 3 章响应、第 10 章目录列表 |
> | `Unpooled.buffer(int initialCapacity)` | 创建**空的**非池化 ByteBuf | 第 3 章客户端首帧 |
> | `Unpooled.wrappedBuffer(...)` | 包装已有字节数组（零拷贝视图） | — |
> | `Unpooled.EMPTY_BUFFER` | 空缓冲区常量 | — |
>
> **注意：`Unpooled.copiedBuffer` 创建的对象引用计数为 1**，若最终没有被写出（或没有交给响应对象），必须手动 `release()`。

> [!warning] 补充（语料未含）：引用计数 `retain()` / `release()` —— 这是 Netty 内存管理的第一大坑
> 池化 + 堆外内存不能靠 GC 回收，Netty 用**引用计数**管理 `ByteBuf` 生命周期：
> | API | 语义 |
> |---|---|
> | `refCnt()` | 当前引用计数 |
> | `retain()` | 计数 **+1**（要跨线程/延后使用必须先 retain） |
> | `retain(int increment)` | 计数 +N |
> | `release()` | 计数 **-1**；**降到 0 时释放内存回池** |
> | `release(int decrement)` | 计数 -N |
>
> **四条铁律**：
> 1. **谁最后使用，谁负责 release**；
> 2. `SimpleChannelInboundHandler` 会**自动 release 一次**入站消息 → 若要继续传递（`ctx.fireChannelRead(msg)`）或延后使用，必须 **`retain()`**；
> 3. **不要把 `retain`/`release` 配对错**：多 release 会抛 `IllegalReferenceCountException`，少 release 就是**内存泄漏**；
> 4. Netty 提供 `ResourceLeakDetector`（`io.netty.leakDetection.level`，可设 `SIMPLE`/`ADVANCED`/`PARANOID`）帮助定位泄漏——**压测时开 ADVANCED**。
>
> 本书第 4/5 章示例里 `ByteBuf resp = Unpooled.copiedBuffer(...)` 后被 `writeAndFlush` 写出，由 Netty 负责释放；第 10 章 `sendListing` 则是**手动 release 的正面例子**。

##### 15.3.3 CompositeByteBuf

`CompositeByteBuf` 允许将**多个 ByteBuf 实例组装在一起，形成一个统一的视图**，类似于数据库中**多个表的字段组装到一起用视图展示**。

> [!note] 为什么需要它（原文给出的动机）
> 某个协议 POJO 对象包含两部分：**消息头**和**消息体**，它们都是 ByteBuf 对象。当需要对消息进行编码时需要进行整合。如使用 JDK 默认能力，有以下两种方式：
> 1. **将某个 ByteBuffer 复制到另一个 ByteBuffer 中**（有拷贝开销）；
> 2. **通过 List 或数组等容器**将消息头和消息体放到容器中统一维护和处理（麻烦）。
>
> 上述方法都麻烦，可以用 **`CompositeByteBuf`** 解决。

| 要点 | 说明 |
|---|---|
| 内部结构 | 该类定义了一个 **`Component` 类型的集合**作为实例字段：`private final List<Component> ...`；**`Component` 就是 ByteBuf 的包装实现类**，其中**维护了集合中的位置偏移量信息等** |
| 组装 API | 使用 **`addComponent(ByteBuf buffer)`** 将多个 ByteBuf 实例组装在一起 |

> [!note] 与第 14 章的联系
> `CompositeByteBuf` 正是"消息头 + 消息体不想做内存拷贝就合成一个包"的标准解法——把 header ByteBuf 与 body ByteBuf `addComponent` 进去即可，**避免了一次数组复制**。

##### 15.3.4 ByteBufUtil

提供**静态方法**用于操作 `ByteBuf` 对象。最有用的方法是**对字符串的编码和解码**：

| 方法 | 说明 |
|---|---|
| `encodeString(ByteBufAllocator alloc, CharBuffer src, Charset charset)` | 对需要编码的字符串 `src` 按指定字符集 `charset` 编码，**利用指定的 `ByteBufAllocator` 生成一个新的 ByteBuf** |
| `decodeString(ByteBuffer src, Charset charset)` | 使用指定的 `ByteBuffer` 和 `charset` 对 ByteBuffer 进行解码，获取解码后的字符串 |

> [!info] 建议复习原书图表：15.1.1 节「ByteBuf 三区域划分 / discardReadBytes 前后对比图」
> 一句话概括：图把 `0 ~ readerIndex ~ writerIndex ~ capacity` 三段划分及"回收已读区"后的指针位移画了出来；
> 核心结论是**读写指针分离消除了 `flip()`，而 `discardReadBytes` 换来空间却要付内存复制的代价**。

> [!question] 第 15 章自测
> 1. JDK `ByteBuffer` 的三个缺点？`ByteBuf` 怎么解决第二个？
> 2. `ByteBuf` 三个区域如何划分？`discardReadBytes()` 的代价是什么？
> 3. `readBytes(GatheringByteChannel, length)` 的返回值为什么可能是 0？
> 4. `slice()/duplicate()` 与 `copy()` 的本质区别？
> 5. `nioBuffer()` 之后还能往原 ByteBuf 写吗？为什么？
> 6. `set` 与 `write` 的两个关键区别？
> 7. `PooledByteBufAllocator` 与 `UnpooledByteBufAllocator` 的区别？直接内存(direct)为什么更快？
> 8. mark/reset 有哪 4 个方法？解码器为什么需要它们？

---

### 第 16 章 Channel 和 Unsafe

> [!abstract] 本章主线
> 1. 类似于 JDK 的 NIO Channel，**Netty 提供自己的 `Channel` 及其子类实现**，用于**异步 I/O 操作和其他相关操作**；
> 2. **`Unsafe` 是个内部接口**，**聚合在 Channel 中协助进行网络读写相关的操作**；它被设计为 **Channel 的内部辅助类，不应该被 Netty 框架的上层使用者使用**。

> [!info] 原文完整性说明
> 语料中本章仅含 **16.1 Channel 功能说明 → 16.1.1、16.1.2**；**16.2（Unsafe 功能说明）及之后小节未出现在语料中**，如实标注，不补写。

#### 16.1 Channel 功能说明

`io.netty.channel.Channel` 是 **Netty 网络操作的抽象类**，它**聚合了一组功能**，包括但不限于：网络的**读、写**、**客户端发起连接**、**主动关闭连接**、**链路关闭**、**获取通信双方的网络地址**等；也包含 Netty 框架相关的功能：**获取该 Channel 的 `EventLoop`**、**获取缓冲分配器 `ByteBufAllocator`** 和 **`pipeline()`** 等。

##### 16.1.1 Channel 的工作原理

**为什么不用 JDK NIO 原生的 Channel？三个原因：**

| # | 原因 |
|---|---|
| ① | JDK 的 `SocketChannel` 和 `ServerSocketChannel` **没有统一的 Channel 接口**供业务开发者使用，对用户而言**没有统一的操作视图，使用不方便** |
| ② | JDK 的 `SocketChannel` 和 `ServerSocketChannel` 主要职责就是网络 I/O 操作；由于它们是 **SPI 接口**，由**具体 VM 厂商提供实现**，所以**通过继承 SPI 功能来扩展其功能的开发难度大** |
| ③ | **Netty 的 Channel 需要跟 Netty 的整体功能融合**（Pipeline、EventLoop、ByteBufAllocator…），而 **JDK Channel 都不具备** |

**Netty `Channel` 接口的三个设计理念：**

| # | 理念 |
|---|---|
| ① | 在 Channel 接口层**采用 Facade（门面）模式进行统一封装**，将网络 I/O 操作、网络 I/O 相关的其他操作封装起来，**统一对外提供** |
| ② | **Channel 接口的定义尽量大而全**，为 `SocketChannel` 和 `ServerSocketChannel` **提供统一的视图**；**不同子类实现不同功能，公共功能在抽象父类中实现**，**最大程度**上实现功能和接口的重用 |
| ③ | **具体实现采用聚合而非包含的方式**，将相关的功能**聚合在 Channel 中**，**由 Channel 统一负责分配和调度**，功能的实现**更灵活** |

> [!info] 建议复习原书图表：16.1.1 节「Netty Channel 类继承关系图」
> 一句话概括：图展示了 `AbstractChannel` → `AbstractNioChannel` → `NioSocketChannel`/`NioServerSocketChannel` 的层级；
> 核心结论是**公共逻辑上提到抽象父类、差异逻辑下沉到子类，用聚合（`Unsafe`、`ChannelPipeline`）而非继承来拼装能力**。

##### 16.1.2 Channel 功能介绍

###### 网络 I/O 操作

| 方法 | 说明 |
|---|---|
| `Channel read()` | 从当前 Channel 中**读取数据到第一个 inbound 缓冲区**；如果数据被成功读取，**触发 `ChannelHandler.channelRead(ctx, msg)` 事件**；读取操作 API 调用完成后，**紧接着触发 `channelReadComplete(ctx)`**，这样业务的 ChannelHandler 可以**决定是否需要继续读取数据**；**如果已经有读操作请求被挂起，则后续的读操作会被忽略** |
| `ChannelFuture write(Object msg)` | 请求将当前的 `msg` 通过 `[[ChannelPipeline]]` 写入到目标 Channel。**注意：`write` 操作只是将消息存入消息发送环形数组中，并没有真正被发送，只有调用 `flush` 才会被写入 Channel 发送给对方** |
| `ChannelFuture write(Object msg, ChannelPromise promise)` | 功能与 `write(Object msg)` 相同，但**携带 `ChannelPromise` 参数负责设置写入操作的结果** |
| `ChannelFuture writeAndFlush(Object msg, ChannelPromise promise)` | 与 ③ 类似，不同点是**它会将消息写入 Channel 中发送**，**等价于单独调用 `write` 和 `flush` 的组合** |
| `ChannelFuture writeAndFlush(Object msg)` | 同上 |
| `Channel flush()` | 将之前发送到**环形数组**中的消息**全部写入到目标 Channel** 中，发送给通信对方 |
| `ChannelFuture close(ChannelPromise promise)` | **主动关闭连接**，通过 `ChannelPromise` 设置操作结果并通知；**无论操作是否成功，都可以通过 `ChannelPromise` 获取操作结果**。该操作触发 Pipeline 中所有 `ChannelHandler` 的 **`close(ctx, promise)`** 事件 |
| `ChannelFuture disconnect(ChannelPromise promise)` | 请求**断开与远程通信对端的连接**，使用 `ChannelPromise` 获取结果通知；触发 `ChannelHandler` 的 **`disconnect(ctx, promise)`** 事件 |
| `ChannelFuture connect(SocketAddress remoteAddress)` | 客户端使用指定服务端地址发起连接请求。**如果连接因为应答超时而失败，`ChannelFuture` 中的操作结果就是 `ConnectTimeoutException` 异常；如果连接被拒绝，操作结果是 `ConnectException`**。该方法触发 `ChannelHandler` 的 **`connect(ctx, remoteAddress, promise)`** 事件 |
| `ChannelFuture connect(SocketAddress remoteAddress, SocketAddress localAddress)` | 与上述类似（同时指定本地地址） |
| `ChannelFuture connect(SocketAddress remoteAddress, ChannelPromise promise)` | 与上述类似（携带 Promise） |
| `ChannelFuture bind(SocketAddress localAddress)` | 绑定指定的本地 Socket 地址；触发 `ChannelHandler.`**`bind(ctx, localAddress, promise)`** 事件 |
| `ChannelConfig config()` | 获取当前 Channel 的配置信息，例如 **`CONNECT_TIMEOUT_MILLIS`** |
| `boolean isOpen()` | 判断当前 Channel **是否已经打开** |
| `boolean isRegistered()` | 判断当前 Channel **是否已经注册到 `EventLoop` 上** |
| `boolean isActive()` | 判断当前 Channel **是否已经处于激活状态** |
| `ChannelMetadata metadata()` | 获取当前 Channel 的**元数据**，包括 **TCP 参数配置**等 |

> [!warning] 三个"看起来一样"的状态判断别混
> | 方法 | 含义 | 典型用途 |
> |---|---|---|
> | `isOpen()` | Channel 是否**打开**（未 close） | close 之后 false |
> | `isRegistered()` | 是否已**注册到 EventLoop**（Selector） | 判断能否提交任务 |
> | `isActive()` | 是否**激活**（TCP 已连接 / 服务端已 bind 且监听） | 判断是否可读写 |
>
> 例如：一个 `NioSocketChannel` 在 `connect` 完成前是 `isOpen()==true && isActive()==false`。

> [!warning] `read()` 的"读操作挂起"语义
> 原文强调：**如果已经有读操作请求被挂起，则后续的读操作会被忽略**。这与 Netty 的**自动读/背压**机制（`ChannelConfig.setAutoRead()`）有关——`autoRead=false` 时需要业务显式调用 `read()` 才会继续读，用于**做流量控制/背压**。

###### 其他常用 API

| API | 说明 |
|---|---|
| `eventLoop()` | Channel 需要**注册到 EventLoop 的多路复用器**上用于处理 I/O 事件，通过 `eventLoop()` 可以**获取 Channel 注册的 EventLoop**。**`EventLoop` 本质上就是网络读写事件的 Reactor 线程**；在 Netty 中它不仅用来处理网络事件，**也可以用来执行定时任务和用户自定义 `NioTask` 等任务** |
| `metadata()` | 创建 Socket 时需要指定 TCP 参数（例如**接收和发送 TCP 缓冲区**等）。在 Netty 中，**每个 Channel 对应一个物理连接，每个连接都有自己的 TCP 参数配置**，所以 Channel 会**聚合一个 `ChannelMetadata`** 用来对 TCP 参数提供元数据描述信息，通过该方法获取 |
| `parent()` | **对于服务端 Channel 而言，它的父 Channel 为空**；**对于客户端 Channel，它的父 Channel 就是创建它的 `ServerSocketChannel`** |
| `id()` | 获取 Channel 的**唯一标识**，返回 `ChannelId` 对象 |

> [!note] `ChannelId` 的生成策略（6 个要素，原文列举）
> | # | 要素 |
> |---|---|
> | 1 | **机器的 MAC 地址**（EUI-48 或 EUI-64）等可以代表全局唯一的信息 |
> | 2 | **当前的进程 ID** |
> | 3 | **当前系统时间的毫秒** |
> | 4 | **当前系统时间的纳秒** |
> | 5 | **32 位随机整数** |
> | 6 | **32 位自增的序列号** |
>
> 组合这些要素，保证**跨 JVM、跨机器的 ChannelId 全局唯一**。

> [!warning] 原文笔误标注
> 本章语料中多处拼写错误，按正确形式理解：`ChannelFutrue` → **`ChannelFuture`**；`Chanel` → **`Channel`**；`CONNECT_TIEMOUT_MILLIS` → **`CONNECT_TIMEOUT_MILLIS`**；"执行定时**任何**" → "定时任务"；"**32 为**自增" → "32 位"。

> [!info] 补充索引（语料未含）：`Unsafe`
> 按本章开篇定义：`Unsafe` 是**聚合在 Channel 中的内部接口**，负责**实际的底层网络读写**（`bind`/`connect`/`read`/`write`/`flush`/`close` 的底层实现），并**把 I/O 事件转换成 Pipeline 上的事件**。
> 关键结论：**用户代码永远不要直接调用 `channel.unsafe()`**，它是框架内部（`AbstractChannel` → `AbstractUnsafe` / `NioUnsafe`）使用的。面试常见问题："`Channel.write()` 和 `unsafe.write()` 的区别？"——前者走 **Pipeline**（会被出站 Handler 处理），后者是**真正的底层写**。

> [!question] 第 16 章自测
> 1. Netty 为什么不用 JDK 原生 Channel？三个原因？
> 2. `write()` 和 `flush()` 的分工？`writeAndFlush()` 等价什么？
> 3. `connect()` 超时和被拒绝分别得到什么异常？
> 4. `isOpen()` / `isRegistered()` / `isActive()` 三者区别？
> 5. `parent()` 在服务端 Channel 上返回什么？客户端 Channel 呢？
> 6. `ChannelId` 由哪些要素生成？
> 7. `Unsafe` 是什么？为什么上层用户不该用它？

---

### 第 17 章 ChannelPipeline 和 ChannelHandler

> [!abstract] 本章主线
> Netty 的 `[[ChannelPipeline]]` 和 `ChannelHandler` **类似 Servlet 和 Filter 过滤器**，目的是**方便事件拦截和用户业务逻辑的定制**。
> 一句话记住流向：**入站（inbound）从头到尾，出站（outbound）从尾到头，两端各有一个系统 Handler：`HeadHandler` / `TailHandler`。**

> [!note] 与 Servlet Filter 的类比（原文给出，帮助建立直觉）
> - 过滤器提供一种**面向对象的模块化机制**，把**公共逻辑封装到可插入的组件**中；通过 **`web.xml` 的配置**可以方便添加和删除过滤器，**无须改动任何应用程序**；通过在请求/响应链中使用过滤器，可以对 Servlet/JSP 的核心处理进行**补充而不破坏原有功能**。
> - Netty 的 Channel 过滤器实现原理**与 Servlet Filter 一致**：把 **Channel 的数据管道抽象为 `ChannelPipeline`**，**消息在 ChannelPipeline 中流动和传递**；**ChannelPipeline 持有 I/O 事件拦截器 `ChannelHandler` 的链表**，由 `ChannelHandler` 对 I/O 事件进行拦截和处理。
>
> 因此可以：**新增/删除 `ChannelHandler` 实现不同业务逻辑，不需要修改已有的 `ChannelHandler`，实现对修改封闭、对扩展支持（开闭原则）**。

> [!info] 原文完整性说明
> 语料中本章包含：开篇类比、**17.1、17.1.1~17.1.4、17.2.3、17.2.4、17.3、17.3.2~17.3.7、17.4**。
> **17.2.1、17.2.2、17.3.1 未出现在语料中**，如实标注，不补写。

#### 17.1 ChannelPipeline 功能说明

`ChannelPipeline` 是 **`ChannelHandler` 的容器**，它负责 **`ChannelHandler` 的管理和事件拦截与调度**。

##### 17.1.1 ChannelPipeline 的事件处理

**一个消息被 ChannelPipeline 的 ChannelHandler 链拦截和处理的全过程：**

| 步骤 | 过程 |
|---|---|
| ① | 底层的 `SocketChannel.read()` 方法读取 `ByteBuf`，**触发 `ChannelRead` 事件**，由 I/O 线程 **`NioEventLoop`** 调用 `ChannelPipeline` 的 **`fireChannelRead(Object msg)`** 方法，将消息（`ByteBuf`）传输到 ChannelPipeline 中 |
| ② | 消息**依次被 `HeadHandler`、`ChannelHandler1`、`ChannelHandler2`、…、`TailHandler` 拦截和处理**；在这个过程中，**任何 `ChannelHandler` 都可以中断当前的流程，结束消息的传递** |
| ③ | 调用 `ChannelHandlerContext` 的 `write()` 方法发送消息，**消息从 `TailHandler` 开始，途径 `ChannelHandlerN` … `ChannelHandler1`、`HeadHandler`，最终被添加到消息发送缓冲区中等待刷新和发送**；在此过程中**也可以中断消息的传递**，例如**当编码失败时就需要中断流程，构造异常的 `Future` 返回** |

> [!warning] 方向口诀（最容易记反的地方）
> - **入站**：`Head → Handler1 → Handler2 → … → Tail`（`fireChannelRead` 系列）
> - **出站**：`Tail → … → Handler2 → Handler1 → Head`（`write`/`flush`/`connect`/`bind`/`close` 系列）
> - 所以 `addLast()` 的顺序对**入站**是"先加先执行"，对**出站**是"后加先执行"——**这就是第 8 章 `ProtobufEncoder` 必须加在 `ProtobufVarint32LengthFieldPrepender` 之前的原因**。

**Netty 中的事件分为 inbound 事件和 outbound 事件。**

> [!note] inbound 事件（通常由 **I/O 线程**触发，如 TCP 链路建立、链路关闭、读事件、异常通知等）
> | # | 触发方法 | 事件 |
> |---|---|---|
> | ① | `ChannelHandlerContext.fireChannelRegistered()` | **Channel 注册事件** |
> | ② | `ChannelHandlerContext.fireChannelActive()` | **TCP 链路建立成功，Channel 激活事件** |
> | ③ | `ChannelHandlerContext.fireChannelRead(Object)` | **读事件** |
> | ④ | `ChannelHandlerContext.fireChannelReadComplete()` | **读操作完成通知事件** |
> | ⑤ | `ChannelHandlerContext.fireExceptionCaught(Throwable)` | **异常通知事件** |
> | ⑥ | `ChannelHandlerContext.fireUserEventTriggered(Object)` | **用户自定义事件** |
> | ⑦ | `ChannelHandlerContext.fireChannelWritabilityChanged()` | **Channel 可写状态变化通知事件** |
> | ⑧ | `ChannelHandlerContext.fireChannelInactive()` | **TCP 连接关闭，链路不可用通知事件** |

> [!note] outbound 事件（通常**由用户主动发起**的网络 I/O 操作，如连接、绑定、消息发送等）
> | # | 方法 | 事件 |
> |---|---|---|
> | ① | `ChannelHandlerContext.bind()` | 绑定本地地址事件 |
> | ② | `ChannelHandlerContext.connect()` | 连接服务端事件 |
> | ③ | `ChannelHandlerContext.write()` | 发送事件 |
> | ④ | `ChannelHandlerContext.flush()` | 刷新事件 |
> | ⑤ | `ChannelHandlerContext.read()` | 读事件 |
> | ⑥ | `ChannelHandlerContext.disconnect()` | 断开连接事件 |
> | ⑦ | `ChannelHandlerContext.close()` | 关闭当前 Channel 事件 |

##### 17.1.2 自定义拦截器

`ChannelPipeline` 通过 `ChannelHandler` 接口实现事件的拦截和处理。由于 `ChannelHandler` 中的**事件种类繁多**，不同的 `ChannelHandler` 只需要**关心其中某一个或几个事件**，所以 **ChannelHandler 只需继承 `ChannelHandlerAdapter` 类、覆盖自己关心的方法即可**。

```java
public class MyOutboundHandler extends ChannelHandlerAdapter {
    @Override
    public void close(ChannelHandlerContext ctx, ChannelPromise promise) {
        Object.release();       // 自定义逻辑：释放资源
        ctx.close(promise);     // 继续向后传播 close 事件
    }
}
```

> [!warning] 忘了 `ctx.close(promise)` 事件就断了
> 覆盖 outbound 方法时，**必须继续调用 `ctx.xxx(promise)` 把事件传播下去**，否则链路永远关不掉。同理，覆盖 inbound 方法时必须 `ctx.fireChannelRead(msg)`（第 14 章的 `LoginAuthReqHandler` 就是标准示范）。

##### 17.1.3 构建 pipeline

**用户不需要自己创建 pipeline**——使用 `ServerBootstrap` 或 `Bootstrap` 启动服务端或客户端时，**Netty 会为每个 Channel 连接创建一个独立的 pipeline**。对使用者而言，**只需要把自定义拦截器加入到 pipeline 中即可**。

```java
pipeline = ch.pipeline();
pipeline.addLast("decoder", new MyProtocolDecoder());
pipeline.addLast("encoder", new MyProtocolEncoder());
```

> [!note] 编解码 Handler 的先后顺序（原文强调）
> 类似编解码这样的 `ChannelHandler` **存在先后顺序**。例如 **`MessageToMessageDecoder` 之前往往需要有 `ByteToMessageDecoder` 先把 `ByteBuf` 解码为对象**，然后对对象做**二次解码**得到最终的 POJO 对象。
> 因此 pipeline 支持**在指定位置添加或删除拦截器**：**`addBefore(String baseName, String name, ChannelHandler handler)`**（同理还有 `addAfter`、`addFirst`、`addLast`、`remove`、`replace`）。

##### 17.1.4 ChannelPipeline 的主要特性

| # | 特性 |
|---|---|
| 1 | **`ChannelPipeline` 是线程安全的**：**N 个业务线程可以并发操作 ChannelPipeline 而不存在多线程并发问题**。但是，**`ChannelHandler` 却不是线程安全的**——这意味着尽管 Pipeline 是线程安全的，**用户仍然需要自己保证 `ChannelHandler` 的线程安全问题** |
| 2 | **ChannelPipeline 可以动态添加或删除 `ChannelHandler`**。例如：**在系统高峰期对系统做拥塞保护**，可以**动态将拥塞保护 `ChannelHandler` 添加到当前 Pipeline 中**；高峰期过去后再**动态删除** |

> [!warning] 动态增删的能力来自哪？
> Pipeline 的**链表结构 + 自身线程安全**使它可以在运行时被修改。但要记住：**同一个 Channel 的 Pipeline 只能由它的 `EventLoop` 线程修改才最安全**——跨线程修改请提交任务到 `channel.eventLoop().execute(...)`。

#### 17.2 ChannelPipeline 的事件传播机制

> [!info] 原文完整性说明
> 语料中本大节只提供了 **17.2.3（inbound 事件）与 17.2.4（outbound 事件）**，**17.2.1、17.2.2 未出现**，如实标注。

##### 17.2.3 ChannelPipeline 的 inbound 事件

当某个 I/O 事件发生时（例如**链路建立、链路关闭、读取操作完成**等），都会**产生一个事件**，**事件在 pipeline 中得到传播和处理**，它是**事件处理的总入口**。由于**网络 I/O 相关事件有限**，Netty 对这些事件进行**统一抽象**，Netty 自身和用户的 `ChannelHandler` 会对**感兴趣的事件进行拦截和处理**。

> [!note] 传播套路（两步）
> Pipeline 中以 **`fireXxx` 命名的方法**都是**从 I/O 线程流向用户业务 Handler 的 inbound 事件**，它们的处理步骤类似：
> 1. **调用 `HeadHandler` 对应的 `fireXxx` 方法**；
> 2. **执行事件相关的逻辑操作**。

##### 17.2.4 ChannelPipeline 的 outbound 事件

**由用户线程或代码发起的 I/O 操作称为 outbound 事件**；事实上 **inbound 和 outbound 是 Netty 根据事件在 pipeline 中的流向抽象出来的**。

> [!note] Pipeline 不做真正的 I/O（关键结论）
> **Pipeline 本身并不直接进行 I/O 操作**，真正的 I/O **由 `Channel` 和 `Unsafe` 实现**。Pipeline 只负责**将 I/O 事件通过 `TailHandler` 进行调用和传播，最终调用 `Unsafe` 的 I/O 方法**。
> 以 `connect` 为例：**先调用 `TailHandler` 的 `connect` → 再调用 `HeadHandler` 的 `connect` → 最终 `HeadHandler` 调用 `Unsafe` 的 `connect` 发起真正的连接**。**Pipeline 仅负责事件的调度。**

```
outbound（以 connect / write 为例）:

用户代码 → TailHandler → ... → Handler2 → Handler1 → HeadHandler → Unsafe → 真正的 I/O
```

> [!warning] 原文笔误标注
> 本章多处把 `ChannelPipeline` 写作 `ChannelPipline`、`ChannelHandler` 写作 `ChannelHnadler`、`HeadHandler` 写作 `HeadHaandler`、`fireChannelRegistered` 写作 `fireChannelReigstered`、`fireChannelReadComplete` 写作 `fireChannelReadCompelete`、`pipline()`/`pipline` 写作 `pipeline` 的拼写变体。均为拼写笔误，**正确拼写为 `ChannelPipeline` / `ChannelHandler` / `HeadHandler` / `fireChannelRegistered` / `fireChannelReadComplete` / `pipeline()`**，此处统一标注。

#### 17.3 ChannelHandler 功能说明

它**类似 Servlet 的 Filter 过滤器**，负责**对 I/O 事件或 I/O 操作进行拦截和处理**；它**可以选择性地拦截和处理自己感兴趣的事件，也可以终止事件的传递**。

> [!note] ChannelHandler 接口支持两个注解
> | 注解 | 类型 | 含义 |
> |---|---|---|
> | **`@Sharable`** | **类注解** | 表示**此对象可以在多个 Channel 间共享**（同一个实例被加到多个 Pipeline 里） |
> | **`@Skip`** | **方法注解** | 表示**该方法不会被调用，直接被忽略** |

> [!warning] `@Sharable` 是最常见的面试陷阱
> 1. **没有 `@Sharable` 的 Handler 被加到多个 Channel/Pipeline** → Netty 抛 `ChannelHandlerInvokedException`（"is not a @Sharable handler"）；
> 2. 加了 `@Sharable` 就意味着**这个 Handler 会被多线程并发调用**（不同的 Channel 属于不同的 EventLoop），所以**它内部绝对不能有非线程安全的成员变量**（如第 10 章 `HttpFileServerHandler` 里的 `counter`、第 4 章 `TimeServerHandler` 里的 `counter` 都是**每连接一个实例**才安全）；
> 3. 判断标准：**有状态 → 不要 `@Sharable`；无状态（如 `StringDecoder`、`LoggingHandler`）→ 可以 `@Sharable`**。

> [!info] 补充（语料未详述）：`ChannelHandler` 的生命周期回调顺序
> 语料未展开，按 Netty 通用机制列出，供复习对照：
> | 阶段 | 回调 |
> |---|---|
> | 加入/移除 Pipeline | `handlerAdded(ctx)` / `handlerRemoved(ctx)` |
> | 注册/注销到 EventLoop | `channelRegistered(ctx)` / `channelUnregistered(ctx)` |
> | 链路激活/失活 | `channelActive(ctx)` / `channelInactive(ctx)` |
> | 读 | `channelRead(ctx, msg)` / `channelReadComplete(ctx)` |
> | 可写状态变化 | `channelWritabilityChanged(ctx)` |
> | 异常 | `exceptionCaught(ctx, cause)` |
>
> **典型顺序**：`handlerAdded → channelRegistered → channelActive → channelRead* → channelInactive → channelUnregistered → handlerRemoved`。

##### 17.3.2 ByteToMessageDecoder 功能说明

利用 NIO 进行网络编程时，需要**将读取到的字节数组或字节缓冲区解码为业务可以使用的 POJO 对象**；为了方便**将 `ByteBuf` 解码为 POJO**，Netty 提供了 **`ByteToMessageDecoder`** 工具解码类。

- 用户的解码器**继承 `ByteToMessageDecoder`**，只需实现抽象方法 **`void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out)`** 即可完成 ByteBuf → POJO 的解码；
- **由于 `ByteToMessageDecoder` 并没有考虑 TCP 粘包和组包等场景，读半包需要用户解码器自己负责处理**。正因为如此，**大多数场景不使用该解码器，而是继承另一些更高级的解码器**（如 `LengthFieldBasedFrameDecoder`）**来屏蔽半包处理**。

> [!warning] `decode()` 的 `out` 累加语义（必背，也是最容易被忽略的语义）
> 1. **`out` 是一个 `List<Object>`，每次 `decode` 被调用时往里 `add` 的对象，会被 Netty 逐个作为"一条消息"往后传播**（每个元素触发一次后续 `channelRead`）；
> 2. **一次 `decode` 可以 `add` 多个对象**（例如一次读到 3 个完整包，就 add 3 次），这就是"**累加**"的含义；
> 3. **什么都不 add = 数据还不够（半包）**，Netty 会继续累积字节后再次调用；
> 4. **不要自己清 `out`**，也不要在 `out` 里放 `null`；
> 5. **只要 `in` 还有可读字节且 `out` 有产出，Netty 会循环调用 `decode`**，所以解码器必须正确推进 `in.readerIndex()`，否则会**死循环**。

##### 17.3.3 MessageToMessageDecoder 功能说明

`MessageToMessageDecoder` 实际上是 Netty 的**二次解码器**，它的职责是**将一个对象二次解码为其他对象**。

| 要点 | 说明 |
|---|---|
| 位置 | **它在 `ByteToMessageDecoder` 之后** |
| 典型场景 | **HTTP + XML 协议**：第一次解码把**字节数组解码成 `HttpRequest` 对象**，然后对 `HttpRequest` 消息中的**消息体字符串做二次解码**，把 **XML 格式的字符串解码为 POJO 对象** |
| 为什么要分层 | 如果把二次解码逻辑融合进第一次解码，**可扩展性变差**：需要新增一个解码逻辑就得修改代码。而使用二次解码器，**只需要新增一个 Handler** |
| API | 用户的解码器只需实现 **`void decode(ChannelHandlerContext ctx, I msg, List<Object> out)`**；由于它是**将一个 POJO 解码为另一个 POJO**，所以**一般不会涉及半包处理** |

##### 17.3.4 LengthFieldBasedFrameDecoder 功能说明

TCP **粘包拆包** 导致解码时需要考虑如何处理半包问题。之前 Netty 提供了 `LineBasedFrameDecoder` 和 `DelimiterBasedFrameDecoder`，另外还可以考虑使用 **`LengthFieldBasedFrameDecoder`**。**如果消息是通过长度进行区分，`LengthFieldBasedFrameDecoder` 可以自动处理粘包和半包问题，只需要传入正确的参数。**

> [!note] 四个构造参数（原文列举的"四种参数组合"就是它们的取值变化）
> | 参数 | 含义 |
> |---|---|
> | `lengthFieldOffset` | **长度字段的偏移量**（在消息中的起始位置） |
> | `lengthFieldLength` | **长度字段自身占用的字节数** |
> | `lengthAdjustment` | **长度值的修正量**（长度字段的值是否包含消息头/其他头字段） |
> | `initialBytesToStrip` | **解码后跳过的字节数**（需要丢弃的头部字节） |

**四种典型场景（本节最值钱的部分，务必会算）**

**① 长度字段在最前，头里只有长度字段**

```
lengthFieldOffset  = 0
lengthFieldLength  = 2
lengthAdjustment   = 0
initialBytesToStrip= 2
```
**解码后，字节缓冲区内容只剩下消息体**（因为剥掉了 2 字节长度字段）。

**② 长度字段的值 = 整个消息长度（含头），需要负修正**

```
lengthFieldOffset  = 0
lengthFieldLength  = 2
lengthAdjustment   = -2     // 由于整个消息的长度大于消息体的长度，lengthAdjustment 为负数
initialBytesToStrip= 0
```
大多数应用场景是"长度仅标识消息体长度"（即 ①）；**对于其他协议，长度还包含消息头长度**时，就要用负的 `lengthAdjustment` 修正。

**③ 长度字段位于消息头中间或尾部**

```
lengthFieldOffset  = 2      // header1 长度为 2，因此偏移量是 2
lengthFieldLength  = 3
lengthAdjustment   = 0      // 长度字段仅标识消息体长度
initialBytesToStrip= 0
```
```
解码前： |header1|Length|消息体
解码后： |header1|Length|消息体     （不剥离任何字节）
```

**④ 长度字段夹在两个消息头之间**

```
lengthFieldOffset  = 1      // HDR1 长度为 1
lengthFieldLength  = 2
lengthAdjustment   = 1      // 表示 HDR2 的长度
initialBytesToStrip= 3      // 忽略 HDR1(1) + Length(2)
```
```
解码前： |HDR1|Length|HDR2|消息体
解码后： |HDR2|消息体
```

> [!info] 建议复习原书图表：17.3.4 节「LengthFieldBasedFrameDecoder 四种参数组合的字节布局图」
> 一句话概括：四张小图分别画出"长度字段在头/中间/夹心"以及"长度值是否含头"时的解码前后布局；
> 核心结论是**`lengthAdjustment` 负责修正"长度值到底量的是谁"，`initialBytesToStrip` 负责决定解码后保留什么**——把这两个参数算对，粘包半包就自动解决了。

> [!warning] 与第 14 章的呼应
> 第 14 章的私有协议：长度字段在 **offset=4**（前面是 4 字节 `crcCode`）、长度 **4 字节**（`lengthFieldLength=4`）、`lengthAdjustment=0`、`initialBytesToStrip=0`；
> 而编码器写的是 `总长 - 8`，正好对应 `lengthFieldEndOffset = 4+4 = 8`。**两章对照着看，参数就活了。**

##### 17.3.5 MessageToByteEncoder 功能说明

它负责**将 POJO 对象编码成 `ByteBuf`**。用户的编码器**继承 `MessageToByteEncoder`**，实现 **`void encode(ChannelHandlerContext ctx, I msg, ByteBuf out)`** 接口。

```java
public class IntegerEncoder extends MessageToByteEncoder<Integer> {
    @Override
    public void encode(ChannelHandlerContext ctx, Integer msg, ByteBuf out) throws Exception {
        out.writeInt(msg);
    }
}
```

> [!warning] 原文笔误标注
> 示例代码原文写作 `extends MessageToByteEncode<Integer>`（缺 `r`）且方法签名为 `encode(ChannelHandlerContext ctx, I msg, ByteBuf out)`；**正确类名为 `MessageToByteEncoder`**，泛型参数即消息类型 `I`。

##### 17.3.6 MessageToMessageEncoder

**将一个 POJO 编码为另一个 POJO**。以 **XML + HTTP** 为例，一种实现方式是：**先将 POJO 对象编码成 XML 字符串，再将字符串编码为 HTTP 请求或者应答消息**。**对于复杂协议，可能需要多次编码；为了方便功能扩展，可以通过多个编码器组合实现功能**。

- 需要**继承 `MessageToMessageEncoder`**，实现 **`void encode(ChannelHandlerContext ctx, I msg, List<Object> out)`**。

> [!note] 三个编解码基类对照（把 17.3.2 / 17.3.3 / 17.3.5 / 17.3.6 合成一张表）
> | 基类 | 输入 → 输出 | 抽象方法 | 方向 |
> |---|---|---|---|
> | `ByteToMessageDecoder` | `ByteBuf` → POJO | `decode(ctx, ByteBuf in, List<Object> out)` | 入站（一次解码，需自己处理半包） |
> | `MessageToMessageDecoder` | POJO → POJO | `decode(ctx, I msg, List<Object> out)` | 入站（二次解码） |
> | `MessageToByteEncoder` | POJO → `ByteBuf` | `encode(ctx, I msg, ByteBuf out)` | 出站 |
> | `MessageToMessageEncoder` | POJO → POJO | `encode(ctx, I msg, List<Object> out)` | 出站（一次编码的中间层） |
> | `MessageToMessageCodec`（编解码合一） | 双向 | `encode` + `decode` | 双向 |

##### 17.3.7 LengthFieldPrepender 功能说明

如果协议中**某个字段为长度字段**，Netty 提供了 **`LengthFieldPrepender`** 编码器：它可以**计算待发送消息的二进制字节长度，将长度添加到 `ByteBuf` 缓冲区头**，编码后消息组成为**长度字段 + 原消息**。

| 要点 | 说明 |
|---|---|
| 构造参数 `lengthFieldLength` | 长度字段占用的字节数（示例为 **4**） |
| 构造参数（是否含长度自身） | **设置为 `true` 时，消息长度将包含长度本身占用的字节数** |
| 使用方式 | **无须继承该类，直接使用** |

```java
pipeline.addLast("frameEncode", new LengthFieldPrepender(4, false));
```

> [!note] 与第 8 章的呼应
> 第 8 章 Protobuf 用的 `ProtobufVarint32LengthFieldPrepender` 就是"长度前缀 = Varint32 变长编码"的特化版本；`LengthFieldPrepender(4, false)` 则是**定长 4 字节、不含自身长度**的通用版本。二者必须与对端的 `LengthFieldBasedFrameDecoder` / `ProtobufVarint32FrameDecoder` **参数严格匹配**。

#### 17.4 ChannelHandler 分析

`ChannelHandler` 是 **Netty 框架和用户代码的主要扩展和定制点**。系统 `ChannelHandler` 主要分为三类：

| # | 分类 | 说明 | 举例 |
|---|---|---|---|
| ① | **`ChannelPipeline` 的系统 `ChannelHandler`** | 用于 **I/O 操作和对事件进行预处理**，**对用户不可见** | **`HeadHandler`、`TailHandler`** |
| ② | **编解码 `ChannelHandler`** | 负责字节 ↔ 消息的转换 | `ByteToMessageDecoder`、`MessageToByteEncoder`、各种 FrameDecoder |
| ③ | **其他系统功能 `ChannelHandler`** | 通用能力 | **读写超时 Handler**、**日志 Handler**（`LoggingHandler`）等 |

> [!question] 第 17 章自测
> 1. 入站事件和出站事件各有哪些（至少列 5 个 fire 方法 + 5 个 outbound 方法）？
> 2. `write()` 事件从哪个 Handler 开始走？最终由谁执行真正的 I/O？
> 3. 为什么 `addLast()` 的顺序对入站和出站含义相反？
> 4. `@Sharable` 意味着什么风险？什么样的 Handler 才能标？
> 5. `decode(ctx, in, out)` 里 `out` 的累加语义是什么？一次可以 add 几个？
> 6. `ByteToMessageDecoder` 为什么不处理半包？实际项目该用什么？
> 7. `lengthAdjustment` 什么时候取负数？`initialBytesToStrip` 控制什么？
> 8. Pipeline 线程安全，为什么 Handler 还要自己保证线程安全？

---

### 第 18 章 EventLoop 和 EventLoopGroup

> [!abstract] 本章主线
> 讲清 Netty 的 **Reactor 线程模型**：单线程 → 多线程 → 主从多线程 → Netty 的实现（可通过启动参数在三者间切换）。核心结论是 **Netty 采用串行化设计：一条连接从头到尾只由一个 `NioEventLoop` 负责，因此 Handler 里不需要加锁**。

#### 18.1 Netty 的线程模型

不同的 NIO 框架对 Reactor 模式的实现存在差异，**但本质上还是遵循了 Reactor 的基础线程模型**。

##### 18.1.1 Reactor 单线程模型

**Reactor 单线程模型是指所有的 I/O 操作都在同一个 NIO 线程上完成**。NIO 线程的职责：

| # | 职责 |
|---|---|
| ① | 作为 **NIO 服务端**，**接收客户端 TCP 连接** |
| ② | 作为 **NIO 客户端**，**向服务端发起 TCP 连接** |
| ③ | **读取**通信对端的请求或应答消息 |
| ④ | **向通信对端发送消息请求或者应答消息** |

```
client1 --------->
                   Reactor Thread
                     Dispatcher
client2 --------->  ↑ read  ↓   ↑ write  decode
                    ↑ encode↓   +---------
                Acceptor  Handler1        Handler1
                             Handler2...   Handler2...
```

> [!note] 为什么理论上一个线程够用
> 由于 Reactor 模式使用**异步非阻塞 I/O**，**所有的 I/O 操作都不会导致阻塞**，理论上**一个线程可独立处理所有 I/O 相关操作**。例如：通过 **`Acceptor` 类接收客户端 TCP 连接**，当链路连接成功后，通过 **`Dispatch` 将对应的 `ByteBuf` 派发到指定的 Handler 上进行消息解码**。

> [!warning] 高并发下不适用的三个原因
> | # | 原因 |
> |---|---|
> | ① | 一个 NIO 线程处理**成百上千的链路**，性能无法支撑；**即便 NIO 线程 CPU 利用率 100%，也无法满足海量的编码、解码、读取和发送** |
> | ② | 当 NIO 线程**负载过重后处理速度变慢**，导致**大量客户端连接超时**；**超时之后往往会重发**，**更加重了 NIO 线程负载**，最终导致**大量消息积压和处理超时**（恶性循环） |
> | ③ | **可靠性问题**：**一旦 NIO 线程进入死循环，会导致整个系统通信模块不可用** |
>
> 结论：**小规模场景可用；高并发场景不适用。**

##### 18.1.2 Reactor 多线程模型

```
client1 --------->
                   Reactor Thread
client2 --------->  Acceptor ------ Dispatcher ------> Reactor Thread Pool
                                                       ↑ read  ↓  ↑ write decode
                                                       ↑ encode↓  +---------
                                                       Handler1        Handler1
                                                           Handler2...   Handler2...
```

**Reactor 多线程模型的特点：**

| # | 特点 |
|---|---|
| ① | 有一个**专门的 NIO 线程 —— `Acceptor` 线程**，用于**监听服务端、接收客户端 TCP 连接请求** |
| ② | **网络 I/O 操作（读、写等）由一个 NIO 线程池负责**，线程池中的 NIO 线程负责**消息的读取、解码、编码和发送** |
| ③ | **一个 NIO 线程可以同时处理 N 条链路，但一个链路只对应一个 NIO 线程**，**防止发生并发操作问题** |

> [!warning] ③ 是本章最重要的设计约束
> "**一个链路只对应一个 NIO 线程**" 是 Netty 无锁化的根基：**同一条连接的所有事件串行执行**，因此业务 Handler 里**不需要加锁**。

> [!note] 什么情况下多线程模型也不够？
> 大部分情况下该模型可以满足需求。但当**并发量超大**时，或者**服务端需要对客户端握手进行安全认证，而认证本身非常损耗性能**——这类场景下**单独一个 Acceptor 可能存在性能不足**。为了解决性能问题，产生了第三种模型：**主从 Reactor 多线程模型**。

##### 18.1.3 主从 Reactor 多线程模型

**服务端用于接收客户端连接的不再是一个单独的 NIO 线程，而是一个独立的 NIO 线程池（main reactor thread pool）**。

| 步骤 | 说明 |
|---|---|
| 1 | **`Acceptor` 接收到客户端 TCP 连接请求并处理完成后（可能包含接入认证）**，将新建的 `SocketChannel` **注册到 I/O 线程池（sub reactor thread pool）的某个线程**上 |
| 2 | sub reactor 线程**负责读写和编解码工作** |
| 3 | **Acceptor 线程池仅仅用于客户端的登录、握手和安全认证**；**一旦链路建立成功，就将链路注册到后端 subReactor 线程池的 I/O 线程**，由 I/O 线程负责后续的 I/O 操作 |

> [!info] 建议复习原书图表：18.1.1~18.1.3 节「三种 Reactor 线程模型对比图」
> 一句话概括：三张图的区别在于"**Acceptor 是单线程还是线程池**"以及"**I/O 是单线程还是线程池**"；
> 核心结论是**把耗时的握手/认证从 I/O 线程中剥离出去，就能扛住更高并发**——这正是 `bossGroup` / `workerGroup` 分离的理由。

##### 18.1.4 Netty 的线程模型

**Netty 的线程模型不是一成不变的**：通过**调整不同的启动参数**（如线程池的线程个数、是否共享线程池等），Netty 可以**同时在 Reactor 单线程模型、多线程模型和主从 Reactor 多线程模型之间切换**。

```java
EventLoopGroup bossGroup = new NioEventLoopGroup();     // main reactor
EventLoopGroup workerGroup = new NioEventLoopGroup();   // sub reactor
try {
    ServerBootstrap b = new ServerBootstrap();
    b.group(bossGroup, workerGroup)
     .channel(NioServerSocketChannel.class);   // 原文写作 NioServerSocketChanel，缺 n
    ...
}
```

| # | 要点 |
|---|---|
| ① | 服务端启动时创建了**两个 `NioEventLoopGroup`**，它们实际上是**两个独立的 Reactor 线程池**：一个用于**接收客户端 TCP 连接**，另一个用于**处理 I/O 相关的读写操作**。`EventLoopGroup` 实际就是一个 **`EventLoop` 线程组**，负责管理 `EventLoop` 的申请和释放 |
| ② | **`EventLoopGroup` 管理的线程数可以通过构造函数设置**；**如果没有设置，默认取 `-Dio.netty.eventLoopThreads`；如果该系统参数也没有指定，则为「可用的 CPU 内核数 × 2」** |
| ③ | **`bossGroup` 线程组实际就是 Acceptor 线程池**，负责处理客户端的 TCP 连接请求；**如果系统只有一个服务端端口需要监听，则建议 `bossGroup` 线程数设置为 1** |
| ④ | **客户端只需要创建一个 `EventLoopGroup`**——因为它**不需要独立的线程去监听客户端连接**，也没必要通过单独的客户端线程去连接服务端。**Netty 是异步事件驱动的 NIO 框架，它的连接和所有 I/O 操作都是异步的，因此不需要创建单独的连接线程** |

> [!note] 客户端线程模型（原文总结的四步）
> | 步骤 | 说明 |
> |---|---|
> | a | 由**用户线程**负责初始化客户端资源，**发起连接操作** |
> | b | 如果**连接成功**，将 `SocketChannel` **注册到 I/O 线程组的 `NioEventLoop` 线程中，监听读操作位** |
> | c | 如果**没有立即连接成功**，将 `SocketChannel` **注册到 I/O 线程组的 `NioEventLoop` 线程中，监听连接操作位** |
> | d | **连接成功之后，修改监听位为 READ，但不需要切换线程** |

> [!note] 两类线程池的职责划分
> **Netty 用于接收客户端请求的线程池（bossGroup）职责：**
> 1. **接收客户端 TCP 连接，初始化 Channel 参数**；
> 2. **将链路状态变更事件通知给 `ChannelPipeline`**。
>
> **Netty 处理 I/O 操作的 Reactor 线程池（workerGroup）职责：**
> 1. **异步读取通信对端的数据报，发送读事件到 `ChannelPipeline`**；
> 2. **异步发送消息到通信对端，调用 `ChannelPipeline` 的消息发送接口**；
> 3. **执行系统调用 Task**；
> 4. **执行定时任务 Task**，例如**链路空闲状态监测定时任务**。

> [!note] `NioEventLoop` 设计原理（5 条，本章最硬的一段）
> | # | 要点 |
> |---|---|
> | ① | 系统运行过程中如果**频繁进行线程上下文切换，会带来额外的性能损耗**；多线程并发执行业务流程，开发者还需时刻警惕线程安全（哪些数据可能被并发修改、如何保护）——**既降低开发效率，也带来额外性能损耗** |
> | ② | 为了解决上述问题，**Netty 采用了串行化设计理念**：**从消息的读取、编码以及后续 Handler 的执行，始终都由 I/O 线程 `NioEventLoop` 负责**。这意味着**整个流程不会进行线程上下文切换，数据也不会面临被并发修改的风险** |
> | ③ | **一个 `NioEventLoop` 聚合了一个多路复用器 `Selector`**，因此可以**处理成百上千的客户端连接**。Netty 的策略是：**每当有新客户端接入，就从 `NioEventLoop` 线程组中顺序获取一个可用的 `NioEventLoop`，到达数组上限后重新回到 0**——通过这种**轮询取模**方式**基本保证各 `NioEventLoop` 负载均衡**。**一个客户端连接只注册到一个 `NioEventLoop` 上**，避免了多个 I/O 线程并发操作它 |
> | ④ | **Netty 通过串行化设计理念降低了用户开发难度、提升了处理性能**；**利用线程组实现多个串行化线程水平并行执行，线程之间并没有交集**，既充分利用多核提升并行处理能力，又无需加锁 |
> | ⑤ | **Netty 是个异步高性能的 NIO 框架，它并不是业务运行容器**，因此**它不需要也不应该提供业务容器和业务线程**。合理的设计是：**Netty 只负责提供和管理 NIO 线程，其它的业务层线程模型由用户自己集成**；分层划分清楚，更有利于用户集成和扩展 |

##### 18.1.5 最佳实践

| # | 实践 | 说明 |
|---|---|---|
| 1 | **创建两个 `NioEventLoopGroup`** | 用于**隔离 NIO Acceptor 和 NIO I/O 线程** |
| 2 | **时间可控的简单业务直接在 I/O 线程上处理** | 如果业务**非常简单、执行时间非常短**，**不需要与外部网元交互、访问数据库和磁盘、不需要等待其它资源**，则建议**直接在业务 `ChannelHandler` 中执行**，**不需要再启业务线程或线程池**。这样**避免线程上下文切换，也不存在线程并发问题** |
| 3 | **复杂和时间不可控的业务投递到后端业务线程池统一处理** | 对此类业务**不建议直接在业务 `ChannelHandler` 中启动线程或线程池**；建议**将不同的业务统一封装成 Task，统一投递到后端的业务线程池中处理**。**不要把 Netty 当作业务容器** |
| 4 | **业务线程避免直接操作 `ChannelHandler`** | I/O 线程和业务线程都可能操作 ChannelHandler，业务通常是多线程模型，会存在多线程操作问题。建议**按 Netty 自身的做法：把操作封装成独立的 Task，由 `NioEventLoop` 统一执行** |

```java
@Override
public void channelRead(ChannelHandlerContext ctx, GoodByMessage msg) {
    if (ctx.executor().inEventLoop()) {     // 当前线程就是该 Channel 的 EventLoop 线程 → 直接执行
        doFlush();
    } else {
        // 封装成 Task 防止多线程并发操作
        ctx.executor().execute(new Runnable() {
            public void run() {
                doFlush();
            }
        });
    }
}
```

> [!tip] 判断要不要"多此一举"
> 原文提醒：**如果你确认并发访问的数据或并发操作是安全的，则无需多此一举**，需根据具体业务场景判断，灵活处理。
> 通用做法：**跨线程写同一个 Channel 时，用 `ctx.executor().inEventLoop()` + `execute()` 兜底**，这是一个几乎零成本的保险。

#### 18.2 NioEventLoop

##### 18.2.1 NioEventLoop 设计原理

**Netty 的 `NioEventLoop` 并不是一个纯粹的 I/O 线程**，它除了负责 I/O 读写之外，还兼顾处理**以下两类任务**：

| 任务类型 | 提交方式 | 存在的理由 |
|---|---|---|
| **① 系统 Task** | 调用 `NioEventLoop` 的 **`execute(Runnable task)`** 方法 | Netty 有很多系统 Task。创建它们的主要原因是：**当 I/O 线程和用户线程同时操作网络资源时，为了防止并发操作导致的锁竞争，将用户线程的操作封装成 Task 放入消息队列中，由 I/O 线程负责执行，这样就实现了局部无锁化** |
| **② 定时任务** | 调用 `NioEventLoop` 的 **`schedule(Runnable command, long delay, TimeUnit unit)`** 方法 | 例如第 14 章的心跳 `scheduleAtFixedRate`、链路空闲监测 |

> [!note] `EventLoop` 的三重身份
> 1. **Reactor 线程**：处理注册在其 `Selector` 上的 Channel 的 I/O 事件；
> 2. **串行执行器**：执行 `execute()` 提交的普通 Task（`[[EventLoop]]` 继承自 `EventExecutor`，本身就是一个单线程线程池）；
> 3. **定时调度器**：执行 `schedule()` / `scheduleAtFixedRate()` 提交的定时任务（第 14 章心跳用的就是 `ctx.executor().scheduleAtFixedRate(...)`）。

> [!info] 补充（语料未含）：`ioRatio` 与任务队列
> 语料本章未提供 18.2.2 之后的小节。按 Netty 通用机制补充两个高频考点：
> | 概念 | 说明 |
> |---|---|
> | **`ioRatio`** | `NioEventLoop.setIoRatio(int)`，取值 **1~100**，表示**在一轮循环里执行 I/O 事件所占的时间比例**，默认 **50**。即：**I/O 用一半时间，剩下一半留给任务队列**；调大 → 更偏向 I/O 吞吐；调小 → 更偏向及时处理 Task |
> | **任务队列** | 每个 `NioEventLoop` 持有一个 **`taskQueue`**（普通任务，`MpscQueue` 多生产者单消费者）+ 一个 **`scheduledTaskQueue`**（定时任务，优先级队列）。**所有提交到该 EventLoop 的任务都在这个单线程里串行执行**，这就是"局部无锁化"的物理实现 |

> [!warning] 千万不要在 `ChannelHandler` 里做阻塞操作
> 因为**一个 `NioEventLoop` 服务成百上千条连接**，且这些连接的所有事件都在**同一个线程里串行执行**。一旦某个 Handler **阻塞 1 秒**（同步查库、同步 HTTP 调用、sleep、等锁），**这个 EventLoop 上的所有连接都会卡 1 秒**。
> 正确做法：把阻塞业务**丢到独立的业务线程池**（18.1.5 第 3 条），**拿到结果后再用 `ctx.executor().execute()` 回到 EventLoop 写响应**。

> [!warning] 原文笔误标注
> 本章 `NioServerSocketChanel` 应为 **`NioServerSocketChannel`**；"**他**负责读写和编解码"应为"**它**"。

> [!question] 第 18 章自测
> 1. Reactor 单线程模型为什么不适用于高并发？三个原因？
> 2. Reactor 多线程模型中 Acceptor 与 I/O 线程池的分工？"一个链路只对应一个 NIO 线程"为什么重要？
> 3. 主从 Reactor 模型解决了什么问题？
> 4. `NioEventLoopGroup` 默认线程数怎么定？bossGroup 建议设多少？
> 5. 客户端为什么只需要一个 `EventLoopGroup`？
> 6. workerGroup 的四项职责？
> 7. `NioEventLoop` 除了 I/O 还处理哪两类任务？各自怎么提交？
> 8. 为什么"串行化设计"能让用户不用加锁？
> 9. 什么时候该把业务丢到后端线程池？跨线程操作 Channel 的正确写法？

---

### 第 19 章 Future 和 Promise

> [!abstract] 本章主线
> **Netty 中所有操作都是异步的**：任何 I/O 调用都会**立即返回**，而不像传统 BIO 那样同步等待完成。异步带来的问题是"**调用者如何获取结果**"——答案是 `ChannelFuture`（**只读**）与 `ChannelPromise`（**可写**）。
> 一句话：**`Future` 负责"看结果"，`Promise` 负责"写结果"；获取结果首选 `addListener`，其次 `sync`，最不推荐 `await`。**

> [!info] 原文完整性说明
> 语料中本章包含 **19.1 Future 功能** 与 **19.3 Promise 功能介绍**；**19.2（ChannelFuture 源码/实现分析）未出现在语料中**，如实标注，不补写。

#### 19.1 Future 功能

1. **`Future` 代表异步操作的结果**。由于 Netty 的 Future **都是与异步 I/O 操作相关的**，因此命名为 **`ChannelFuture`**。
2. 在 Netty 中，**所有操作都是异步的**，意味着**任何 I/O 调用都会立即返回**，而不像传统 BIO 同步等待操作完成。异步操作带来的一个问题：**调用者如何获取异步操作的结果？`ChannelFuture` 用于解决该问题**。

##### ChannelFuture 的两种状态

当开始一个 I/O 操作时，**一个新的 `ChannelFuture` 被创建**，此时处于 **uncompleted 状态**（**非失败、非成功、非取消**，因为此时 I/O 操作还未完成）；**一旦 I/O 操作完成，`ChannelFuture` 被设置为 completed**，它的结果有**三种可能**：

```
                            completed successfully
                            isDone() = true
                            isSuccess() = true
Uncompleted                 ============================
isDone() = false            completed failure
isSuccess() = false ------> isDone() = true
isCancelled() = false       cause() = non-null
cause() = null              ============================
                            completed by cancellation
                            isDone() = true
                            isCancelled() = true
```

| 状态 | `isDone()` | `isSuccess()` | `isCancelled()` | `cause()` |
|---|---|---|---|---|
| **uncompleted** | false | false | false | null |
| **completed successfully** | true | **true** | false | null |
| **completed with failure** | true | false | false | **非 null** |
| **completed by cancellation** | true | false | **true** | — |

> [!note] 取值方式
> 可以通过 `ChannelFuture` 的 **`get()`** 方法（该方法继承自 `java.util.concurrent.Future`）获取结果。

##### 监听器机制（Netty 推荐做法）

**Netty 建议直接通过添加监听器的方式获取 I/O 操作结果，或者进行后续的相关操作。**

| API | 说明 |
|---|---|
| `addListener(GenericFutureListener<? extends Future<? super Void>>)` | 添加单个监听器 |
| `addListeners(GenericFutureListener<? extends Future<? super Void>>...)` | 批量添加 |
| `removeListener(GenericFutureListener<? extends Future<? super Void>>)` | 移除单个监听器 |
| `removeListeners(GenericFutureListener<? extends Future<? super Void>>...)` | 批量移除 |

```java
// GenericFutureListener 接口定义
void operationComplete(F future) throws Exception;
```

- **当 I/O 操作完成，I/O 线程会回调 `ChannelFuture` 中 `GenericFutureListener` 的 `operationComplete` 方法**，并把 **`ChannelFuture` 对象作为方法入参**；
- **如果用户需要做上下文相关的操作，需要将上下文信息保存到对应的 `ChannelFuture` 中**（因为监听器回调只有 future 一个入参）。

> [!note] 为什么推荐 `GenericFutureListener` 而不是 `get()`
> 进行异步 I/O 操作时，**完成的时间是无法预测的**：
> - **不设置超时时间** → 会导致**线程长时间被阻塞，甚至挂死**；
> - **设置超时时间** → **时间又无法精确预测**（设短了误判失败，设长了照样等）。
>
> 因此：**利用异步通知机制回调 `GenericFutureListener` 是性能最优的**。

##### 不要在 ChannelHandler 中调用 `await()`（本章最重要的警告）

> [!warning] 死锁原理
> **不要在 `ChannelHandler` 中调用 `ChannelFuture` 的 `await()` 方法，会导致死锁。**
> 原因：**发起 I/O 操作之后，由 I/O 线程负责异步通知发起 I/O 操作的用户线程**；**如果 I/O 线程和用户线程是同一个线程，就会导致 I/O 线程等待自己通知自己操作完成 → 死锁**。

```java
// ❌ bad code：在 Handler（I/O 线程）里 await，必然死锁
@Override
public void channelRead(ChannelHandlerContext ctx, GoodByMessage msg) {
    ChannelFuture future = ctx.channel().close();
    future.awaitUninterruptibly();     // 等待 I/O 线程完成 —— 但当前线程就是 I/O 线程！
    ...
}

// ✅ good code：用监听器，等 I/O 线程完成后回调
@Override
public void channelRead(ChannelHandlerContext ctx, GoodByMessage msg) {
    ChannelFuture future = ctx.channel().close();
    future.addListener(new ChannelFutureListener() {
        public void operationComplete(ChannelFuture future) {
            ...   // I/O 线程完成后回调，不会阻塞
        }
    });
}
```

##### 两类超时

**异步 I/O 有两类超时：一个是 TCP 层面的 I/O 超时，另一个是业务逻辑层面的操作超时。通常业务超时时间应该大于 I/O 超时时间。**

```java
// ① I/O 超时配置（TCP 层面）：通过 ChannelOption 设置
Bootstrap b = ...
// 配置超时时间
b.option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 10000);   // 10 秒
ChannelFuture f = b.connect(...);
f.awaitUninterruptibly();

// ② ChannelFuture 超时配置（业务/等待层面）：在 await 时指定
Bootstrap b = ...
ChannelFuture f = b.connect(...);
// 配置超时时间
f.awaitUninterruptibly(10, TimeUnit.SECONDS);
```

> [!note] 两种超时的本质差异
> | | ① I/O 超时 | ② Future 等待超时 |
> |---|---|---|
> | 设置位置 | `Bootstrap.option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 10000)` | `future.awaitUninterruptibly(10, TimeUnit.SECONDS)` |
> | 作用对象 | **Netty 内部**：连接建立本身的超时，超时后 Future 被置为 `ConnectTimeoutException` | **调用方**：当前线程最多等 10 秒就往下走 |
> | 典型取值 | 10000 ms | 10 s |
>
> 二者**常常一起用**：I/O 超时保证 Future 最终会有结果，等待超时保证调用线程不会永远卡住。

#### 19.3 Promise 功能介绍

**`Promise` 是可写的 `Future`**：`Future` 自身**并没有写操作的相关接口**，Netty 通过 `Promise` 对 `Future` 进行扩展，**用于设置 I/O 操作的结果**。

> [!note] Promise 的写操作接口（7 个）
> | 方法 | 说明 |
> |---|---|
> | `Promise<V> setFailure(Throwable cause)` | 标识这个 Future **失败**，并**通知所有 Future 上的监听器** |
> | `Promise<V> setSuccess(V result)` | 标识这个 Future **成功**，并通知所有监听器 |
> | `Promise<V> setUncancellable()` | 让这个 Future **无法被取消** |
> | `Promise<V> sync()` | **等待 Future 完成，如果 Future 失败则抛出异常** |
> | `Promise<V> syncUninterruptibly()` | 等待 Future 完成，如果 Future 失败则抛出异常（不响应中断） |
> | `boolean tryFailure(Throwable cause)` | 标识失败并通知监听器；**返回 boolean（若已被设置过则为 false）** |
> | `boolean trySuccess(V result)` | 标识成功并通知监听器；**返回 boolean** |

> [!warning] `setXxx` vs `tryXxx`
> `setSuccess/setFailure` 在**已被设置过结果时会抛异常**；`trySuccess/tryFailure` 则**返回 false 而不抛异常**。
> Netty 内部（源码第 4 段示例）用的是 `tryFailure` —— 因为一个 Promise 可能已被其他路径设置过，用 `try` 系列更安全。

> [!note] Promise 的生命周期（两句话）
> 1. **当 Netty 发起 I/O 操作时，会创建一个新的 Promise 对象**——例如调用 `ChannelHandlerContext` 的 `write(Object object)` 方法时，会**创建一个新的 `ChannelPromise`**；
> 2. **当 I/O 操作发生异常或完成时，设置 Promise 的结果**。

```java
@Override
public void write(Object msg, ChannelPromise promise) {
    if (!isActive()) {                       // 链路未激活
        if (isOpen()) {                      // 还开着但没连上
            promise.tryFailure(NOT_YET_CONNECTED_EXCEPTION);
        } else {                             // 已关闭
            promise.tryFailure(CLOSE_CHANNEL_EXCEPTION);
        }
        ReferenceCountUtil.release(msg);     // 关键：写失败要释放 msg，否则内存泄漏！
    } else {
        outboundBuffer.addMessage(msg, promise);   // 正常：放进发送缓冲队列
    }
}
```

> [!warning] 这段源码暴露的两个要点
> 1. **写失败时必须 `ReferenceCountUtil.release(msg)`**——否则这个 `ByteBuf` 永远不会被释放，**直接内存泄漏**。这是"Netty 内存泄漏最常见来源之一"。
> 2. **`write()` 只是把消息放进 `outboundBuffer`**（发送缓冲队列），并不真正发送；真正发送要等 `flush()`。

> [!note] `sync()` / `await()` / `addListener()` 三者对比（综合 19.1 + 19.3 整理）
> | | `addListener()` | `sync()` | `await()` |
> |---|---|---|---|
> | 是否阻塞调用线程 | ❌ **不阻塞**（回调） | ✅ 阻塞 | ✅ 阻塞 |
> | 失败时是否抛异常 | 不抛（需在回调里判断 `isSuccess()`） | ✅ **抛出失败原因** | ❌ **不抛**（需自己查 `cause()`） |
> | 是否响应中断 | — | 响应中断（抛 `InterruptedException`） | `await()` 响应 / `awaitUninterruptibly()` 不响应 |
> | 在 `ChannelHandler`（I/O 线程）中使用 | ✅ **推荐** | ⚠️ 有死锁风险 | ❌ **禁止，会死锁** |
> | 典型场景 | 业务 Handler 内、异步链路 | `main` 方法里启动/关闭服务（`b.bind(port).sync()`） | 基本不用（Netty 强烈不建议） |

> [!tip] 记忆口诀
> - **`sync()` = await + 自动抛异常**（所以 `f.channel().closeFuture().sync()` 能用来"阻塞 main 直到服务关闭"）；
> - **`await()` = 只等不抛**（失败静默，最容易埋坑）；
> - **`addListener()` = 不阻塞、回调执行**，是 Netty 的**正统用法**。

> [!question] 第 19 章自测
> 1. `ChannelFuture` 有哪两种状态？completed 后结果有几种可能？各自 `isDone/isSuccess/isCancelled/cause` 怎么取值？
> 2. 为什么推荐 `addListener` 而不是 `get()`？
> 3. 为什么在 `ChannelHandler` 里 `await()` 会死锁？死锁的链条是什么？
> 4. I/O 超时和 Future 等待超时分别怎么配？一般谁大谁小？
> 5. `Promise` 与 `Future` 的关系？`setSuccess` 与 `trySuccess` 的区别？
> 6. 写操作失败时源码为什么要 `ReferenceCountUtil.release(msg)`？
> 7. `sync()` 和 `await()` 的核心差别是什么？

---

## 架构篇：把零件装回去

### 第 21 章 Netty 架构剖析

> [!abstract] 本章主线
> Netty 采用**典型的三层网络架构**进行设计和开发：**最上层 Service 层、中间 Pipeline 层、最底层 Reactor 层**。
> 三层各司其职：**Reactor 层管"网络读写与事件触发"，Pipeline 层管"事件的编排与传播"，Service 层管"业务逻辑"**。

> [!info] 原文完整性说明
> 语料中本章仅含 **21.1 Netty 逻辑架构 → 21.1.1 / 21.1.2 / 21.1.3**；**21.2 及之后小节（如架构质量属性、高性能设计等）未出现在语料中**。
> 下方"高性能设计要点"一节明确标注为**补充索引**，不冒充原文。

#### 21.1 Netty 逻辑架构

```
┌─────────────────────────────────────────────────────────┐
│        业务逻辑编排层  Service ChannelHandler             │  ← 业务 Handler / 应用层协议插件
├─────────────────────────────────────────────────────────┤
│        职责链层        ChannelPipeline                    │  ← 事件传播 + 动态编排 + 编解码
├─────────────────────────────────────────────────────────┤
│        Reactor 通信层  NioEventLoop / Channel / ByteBuf   │  ← 网络读写、事件触发
└─────────────────────────────────────────────────────────┘
```

##### 21.1.1 Reactor 通信层

它由**一系列辅助类**完成，包括：

| 组成 | 内容 |
|---|---|
| Reactor 线程 | **`NioEventLoop` 及其父类** |
| Channel | **`NioSocketChannel` / `NioServerSocketChannel` 及其父类** |
| 缓冲区 | **`ByteBuf` 以及由其衍生出来的各种 Buffer** |
| 底层操作 | **`Unsafe` 及其衍生出来的各种内部类** |

**该层的主要职责**：**监听网络的读写和连接操作**，负责**将网络层的数据读写到内存缓冲区中**，然后**触发各种网络事件**（连接创建、连接激活、读事件、写事件等）；**这些事件被触发到 Pipeline 中，由 Pipeline 管理的职责链进行后续处理**。

##### 21.1.2 职责链 ChannelPipeline

- 它负责**事件在职责链中的有序传播**，同时负责**动态编排职责链**；
- 职责链可以**选择监听和处理自己关心的事件**，可以**拦截处理并向后/向前传播事件**；
- **不同的 Handler 节点功能不同**；通常会**开发编解码 Handler 用于将外部的协议消息转换成内部的 POJO 对象**，这样**上层业务只需要关心业务逻辑，不需要感知底层的协议差异和线程模型差异**，**实现了架构层面的分离**。

> [!note] 这一层是"解耦的关键"
> 因为编解码都在 Pipeline 层完成，**Service 层拿到的已经是 POJO**（第 7、8、14 章都是这个套路）。上层业务因此**完全不知道底层是 TCP 还是 UDP、是哪种线程模型**。

##### 21.1.3 业务逻辑编排层（Service ChannelHandler）

**业务逻辑编排层通常有两类：**

| 类别 | 说明 |
|---|---|
| ① **纯粹的业务逻辑编排** | 只做业务处理 |
| ② **其他应用层协议** | 用于**特定协议相关的会话和链路管理**，例如 **CMPP 协议**（中国移动短信协议） |

> [!note] 分层带来的分工（原文结论）
> 通常对于**业务开发者**，**只需要关注职责链的拦截和业务 Handler 的编排**——因为**应用层协议往往"开发一次，到处运行"**。实际上业务开发者**只需要关心服务层的业务逻辑开发**；**应用层协议以插件形式提供，只有协议开发人员需要关注应用层协议插件**。
> **这种分层的架构设计实现了 NIO 框架各层的解耦，便于上层业务协议栈的开发和业务逻辑的定制。**

> [!info] 补充索引（语料未提供 21.2+，据本书前文各章与 Netty 通用机制归纳）——Netty 高性能的五个来源
> | 手段 | 原理 | 本书对应章节 |
> |---|---|---|
> | **Reactor 主从线程模型** | boss/worker 分离，握手与 I/O 分离，一个 EventLoop 服务多连接 | 第 18 章 |
> | **无锁化的串行设计** | 一条连接绑定一个 EventLoop，全流程单线程串行，**Handler 里不用加锁**；跨线程操作用 Task 投递 | 第 18 章 18.1.4 / 18.2.1 |
> | **零拷贝** | ① `FileRegion` / `DefaultFileRegion` 用 `transferTo` 避免内核↔用户态拷贝；② `CompositeByteBuf` 合并多个 Buffer 免拷贝；③ `slice()`/`duplicate()` 共享内存视图而非复制 | 第 13 章 / 15.3.3 |
> | **内存池** | `PooledByteBufAllocator` 复用 `ByteBuf`，减少分配与 GC 压力；配合**引用计数**回收 | 第 15 章 15.3.2 |
> | **高效的并发与数据结构** | 无锁队列（`MpscQueue`）、`FastThreadLocal`、位运算替代取模等 | 第 18 章 |

> [!warning] 三个"高性能"背后的代价（复习时别忘了反面）
> 1. **串行化** → 一个 Handler 阻塞，整条 EventLoop 上所有连接一起卡（所以业务要丢线程池）；
> 2. **内存池 + 堆外** → 不受 GC 直接管理，**必须靠引用计数正确 release**，否则**堆外内存泄漏且难排查**；
> 3. **零拷贝视图（`slice`/`duplicate`）** → 与父 Buffer 共享生命周期，父 Buffer 被释放后视图即失效。

> [!question] 第 21 章自测
> 1. Netty 三层架构从上到下分别是什么？各自职责？
> 2. Reactor 通信层由哪些辅助类组成？它触发哪些事件？
> 3. Pipeline 层为什么能实现"架构层面的分离"？
> 4. 业务逻辑编排层有哪两类 Handler？为什么说"应用层协议开发一次到处运行"？
> 5. 结合全书，说出 Netty 高性能的 3~5 个来源，并各举一个本书出现过的类。

---

## 未纳入源文件

> [!warning] 原目录缺失章节（如实标注，不编造内容）
> 本次合并的语料来自《Netty 权威指南》拆分的 16 个章节文件，**原目录缺少第 1、2、6、9、20 章**，因此本篇笔记**不覆盖**以下章节：

| 缺失章号 | 说明（仅标注，不补写内容） |
|---|---|
| **第 1 章** | 语料中不存在，内容未知 |
| **第 2 章** | 语料中不存在，内容未知 |
| **第 6 章** | 语料中不存在，内容未知 |
| **第 9 章** | 语料中不存在，内容未知 |
| **第 20 章** | 语料中不存在，内容未知 |

> [!note] 已覆盖章节（16 个，全部来自语料）
> **第 3、4、5、7、8、10、11、12、13、14、15、16、17、18、19、21 章**。

> [!note] 章节内部缺失的小节（笔记中已就地标注，此处汇总）
> | 章 | 语料中缺失的小节 |
> |---|---|
> | 第 3 章 | 3.1、3.4 及之后（语料仅含 3.2、3.3） |
> | 第 4 章 | 4.2、4.3.1~4.3.3（语料含 4.1、4.1.1~4.1.3、4.3、4.3.4） |
> | 第 7 章 | 7.2 及之后（语料仅含 7.1） |
> | 第 10 章 | 10.1、10.2.2 及之后（语料仅含 10.2、10.2.1） |
> | 第 13 章 | 13.1~13.1.3、13.3 及之后（语料仅含 13.1.4、13.2） |
> | 第 14 章 | 14.2.5、14.2.10、14.3.5 及之后 |
> | 第 15 章 | 15.2、15.4（语料含 15.1、15.1.1、15.1.2、15.3、15.3.1~15.3.4） |
> | 第 16 章 | 16.2 及之后（语料仅含 16.1、16.1.1、16.1.2） |
> | 第 17 章 | 17.2.1、17.2.2、17.3.1 |
> | 第 18 章 | 18.2.2 及之后（语料含 18.1~18.1.5、18.2、18.2.1） |
> | 第 19 章 | 19.2（语料含 19.1、19.3） |
> | 第 21 章 | 21.2 及之后（语料仅含 21.1、21.1.1~21.1.3） |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关，共 24 条）
> 1. 服务端 `ServerBootstrap` 的装配四件套是什么？`option()` 与 `childOption()`、`handler()` 与 `childHandler()` 分别作用于哪个 Channel？
> 2. 为什么服务端要两个 `NioEventLoopGroup`、客户端只要一个？`bossGroup` 建议设几个线程？
> 3. `ctx.write()` 之后数据发出去了吗？`flush()` 做了什么？为什么要"批量 write、最后统一 flush"？
> 4. `channelActive` / `channelRead` / `channelReadComplete` / `exceptionCaught` 各自的触发时机？
> 5. TCP **粘包拆包** 的 4 种读取情况、3 个底层原因、4 种上层解决策略分别是什么？MSS 与 MTU 差多少字节？
> 6. `LineBasedFrameDecoder` 的遍历规则、最大长度语义、超长行为？
> 7. `DelimiterBasedFrameDecoder` 的两个构造参数？`FixedLengthFrameDecoder` 遇到半包怎么处理？
> 8. `LengthFieldBasedFrameDecoder` 的四个参数怎么算？`lengthAdjustment` 什么时候取负？`initialBytesToStrip` 决定什么？
> 9. 第 14 章私有协议的编码器为什么回填 `总长 - 8`？握手消息为什么正好 22 字节？
> 10. `ProtobufDecoder` 为什么前面必须加帧解码器？三种补法是什么？出站两个 Handler 的顺序为什么不能反？
> 11. `ObjectDecoder` 的两个参数各防什么风险？`weakCachingConcurrentResolver` 与 `cacheDisabled` 怎么选？
> 12. Java 原生序列化 / Protobuf / Marshalling / MessagePack 在跨语言、体积、性能、兼容上的差异？
> 13. HTTP Pipeline 五件套是什么？`HttpObjectAggregator(65536)` 解决了什么问题？chunked 编码为什么必须发 `LastHttpContent.EMPTY_LAST_CONTENT`？
> 14. `sanitizeUri` 的三层校验各防什么攻击？
> 15. WebSocket 握手请求/应答的关键头有哪些？`Sec-WebSocket-Accept` 怎么生成？关闭时谁先发起 TCP Close？
> 16. 为什么 WebSocket 的 Ping/Pong/Close 帧要 `retain()`？
> 17. UDP 与 TCP 在 Netty 装配上的三处差异？UDP 客户端的第一包在哪发？
> 18. `DefaultFileRegion` 的三个参数？`FileRegion`（零拷贝）与 `ChunkedFile` 各自适用什么场景？
> 19. `[[ByteBuf]]` 的三区域划分？`discardReadBytes()` 的代价？`read/write/get/set` 谁移动指针、谁支持扩容？
> 20. `slice()/duplicate()` 与 `copy()` 的区别？`nioBuffer()` 之后还能写吗？
> 21. 池化 vs 非池化、堆内 vs 堆外的取舍？`retain()/release()` 的四条铁律？`SimpleChannelInboundHandler` 什么时候会替你 release？
> 22. 入站事件和出站事件在 Pipeline 上的传播方向？为什么 `addLast` 对两者含义相反？`@Sharable` 的风险？
> 23. `decode(ctx, in, out)` 里 `out` 的累加语义？什么情况下返回 `null`？忘了推进 `readerIndex` 会怎样？
> 24. `EventLoop` 的三重身份？为什么 Handler 里不用加锁？什么时候必须把业务丢到后端线程池？`sync()`/`await()`/`addListener()` 怎么选？

> [!tip] 复习建议（三轮法）
> - **第一轮（骨架）**：第 3 章两段骨架代码 + 第 17 章 Pipeline 流向 + 第 18 章线程模型，形成"请求怎么进来、怎么出去"的完整心智模型。
> - **第二轮（血肉）**：第 4/5 章解码器参数 + 第 15 章 ByteBuf + 第 19 章 Future，把最容易出 bug 的三块啃透。
> - **第三轮（实战）**：第 14 章私有协议栈，能独立写出"握手 + 心跳 + 重连 + 重复登录保护"四件套，就算出师。

---

## 相关笔记

- [[Netty]]
- **ByteBuf**
- **ChannelPipeline**
- **ChannelHandler**
- **EventLoop**
- **EventLoopGroup**
- **ChannelFuture**
- **引用计数**
- **零拷贝**
- **粘包拆包**
- **Protobuf**
- **Reactor 模型**
- [[NIO]]
- **WebSocket**
- [[序列化]]
- **内存池**
- **背压**

