---
title: "深入浅出 gRPC（一）入门与服务端原理 /（二）客户端原理 /（三）线程模型 /（四）服务调用 /（六）序列化机制"
source: "b52fec0cf6282cc6.txt"
author: ""
tags:
  - 大数据与云原生
  - gRPC
  - RPC
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 27772
---

# 深入浅出 gRPC（一）入门与服务端原理 /（二）客户端原理 /（三）线程模型 /（四）服务调用 /（六）序列化机制

> [!abstract] 全文主线
> 这是一套连载文章的合集，围绕一句定义展开：**[[gRPC]] 是一个高性能、开源和通用的 [[RPC]] 框架，面向服务端和移动端，基于 **HTTP/2** 设计。**
> 五篇分别回答：
> **①（一）服务端怎么建起来、一个请求进来怎么被路由到你的 Java 方法**（`NettyServer` + 内部注册中心 + **非反射本地调用**）；
> **②（二）客户端怎么连、怎么选地址、**HTTP/2** 连接怎么协商出来**（`h2` / `h2c`、101 协商、三种 Negotiator、两种负载均衡）；
> **③（三）线程怎么分工**（Netty I/O 线程只管协议层，[[gRPC]] 应用线程只管序列化与接口调用，**代价是多次线程切换**）；
> **④（四）服务调用有哪些形式、有哪些认知误区**（同步 / 并行 / 异步；I/O 异步 ≠ 服务异步；HTTP/1.X 为什么不适合内部 RPC）；
> **⑤（六）用什么序列化**（Java 原生 / **Thrift** / **MessagePack** / **Protocol Buffers**，以及 PB 的 IDL 与 gRPC 的 5 步序列化流）。

> [!tip] 必背 10 条硬结论
> 1. **Content-Type 必须是 `application/grpc`**；2. **方法名从 URL 提取，形如 `helloworld.Greeter/SayHello`**；3. 默认端口 **`50051`**；4. **服务端调用是本地 Java 接口调用，非反射（性能更优）**；5. 路由靠 **`registry.lookupMethod(methodName)`**、调用靠 **`UnaryRequestMethod.invoke(request, responseObserver)`**；6. 服务端共享 **`SharedResourceHolder`** 分配 `NioEventLoopGroup`；7. **HTTP/2 版本标识：`h2`（TLS/ALPN，`0x68 0x32`）/ `h2c`（裸 TCP）**；8. **客户端只用一个 `NioEventLoop`（不是一组）**，服务端默认线程数 **CPU 核数 × 2**；9. 三种 Stub：**`xxxBlockingStub` / `xxxFutureStub` / `xxxStub`**；10. **同步调用超时通常设几百毫秒到几秒**。

> [!warning] 语料范围（显式标注）
> 本语料**只有（一）（二）（三）（四）（六）五篇，缺（五）篇**；多篇的**示意图与部分代码本体丢失**（仅剩标题，如「3.2 服务端请求消息反序列化」「3.3 服务端响应消息序列化」「3.4 客户端响应消息反序列化」）。凡缺失处均标注，**不编造代码**。语料**无页码**，故标题只带编号。

---

## 篇一：gRPC 入门及服务端创建和调用原理

> [!abstract] 本篇主线
> **RPC 是什么 → 主流框架分几类 → gRPC 是什么 → 服务端怎么建（Build 模式三过程）→ 一个请求怎么被处理（四个过程）。**

### 1、RPC 入门

#### 1.1 RPC 框架原理

- **RPC 框架的目标就是让远程服务调用更加简单、透明。**
- 它负责屏蔽三件事：**底层的传输方式（TCP 或者 UDP）、序列化方式（XML/Json/二进制）和通信细节。**
- 效果：**服务调用者可以像调用本地接口一样调用远程的服务提供者，而不需要关心底层通信细节和调用过程。**

#### 1.2 业界主流的 RPC 框架

**业界主流的 RPC 框架整体上分为三类：**

| 类别 | 代表 | 说明 |
|---|---|---|
| **支持多语言的 RPC 框架** | **Google 的 gRPC、Apache（Facebook）的 Thrift**（比较成熟） | 语言中立 |
| **只支持特定语言的 RPC 框架** | **新浪微博的 Motan** | 绑定单一语言 |
| **支持服务治理等服务化特性的分布式服务框架** | **阿里的 Dubbo** | **其底层内核仍然是 RPC 框架** |

- 趋势：**随着微服务的发展，基于语言中立性原则构建微服务，逐渐成为一种主流模式。**

#### 1.3 gRPC 简介

- **gRPC 是一个高性能、开源和通用的 RPC 框架，面向服务端和移动端，基于 HTTP/2 设计。**

##### 1.3.1 gRPC 概览

| # | 要点 |
|---|---|
| 1 | **gRPC 是由 Google 开发并开源的一种语言中立的 RPC 框架**；**当前支持 C、Java 和 Go 语言，其中 C 版本支持 C、C++、Node.js、C# 等**。**当前 Java 版本最新 Release 版为 1.5.0**；Git 地址：**`https://github.com/grpc/grpc-java`** |
| 2 | **gRPC 的调用示例**（原文图示缺失） |

> [!warning] 版本时效提示
> 文中"Java 版本最新 Release 1.5.0"是**文章写作时点**的数据，**不等同于今天的最新版本**。复习时按文章口径记，实际选型请另查。

##### 1.3.2 gRPC 特点

| # | 特点 |
|---|---|
| 1 | **语言中立，支持多种语言** |
| 2 | **基于 IDL 文件定义服务，通过 proto3 工具生成指定语言的数据结构、服务端接口以及客户端 Stub** |
| 3 | **通信协议基于标准的 HTTP/2 设计，支持双向流、消息头压缩、单 TCP 的多路复用、服务端推送等特性**；**这些特性使得 gRPC 在移动端设备上更加省电和节省网络流量** |
| 4 | **序列化支持 PB（Protocol Buffer）和 JSON**；**PB 是一种语言无关的高性能序列化框架**；**基于 HTTP/2 + PB，保障了 RPC 调用的高性能** |

### 2、gRPC 服务端创建

#### 2.1 服务端创建业务代码

**服务定义（`helloworld.proto`）：**

```proto
service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}
message HelloRequest {
  string name = 1;
}
message HelloReply {
  string message = 1;
}
```

**服务端创建代码（`HelloWorldServer` 类）：**

```java
private void start() throws IOException {
  /* The port on which the server should run */
  int port = 50051;
  server = ServerBuilder.forPort(port)
      .addService(new GreeterImpl())
      .build()
      .start();
  ...
}
```

**服务端接口实现类（`GreeterImpl`）：**

```java
static class GreeterImpl extends GreeterGrpc.GreeterImplBase {
  @Override
  public void sayHello(HelloRequest req, StreamObserver<HelloReply> responseObserver) {
    HelloReply reply = HelloReply.newBuilder()
        .setMessage("Hello " + req.getName())
        .build();
    responseObserver.onNext(reply);
    responseObserver.onCompleted();
  }
}
```

> [!note] 核心考点（模板化记忆）
> 服务端骨架四件套：**`ServerBuilder.forPort(50051)` → `.addService(实现类)` → `.build()` → `.start()`**；
> 实现类固定套路：**继承 `GreeterGrpc.GreeterImplBase` → 重写方法 → `onNext(响应)` + `onCompleted()`**。

#### 2.2 服务端创建流程

- **gRPC 服务端创建采用 Build 模式，对底层服务绑定、transportServer 和 NettyServer 的创建和实例化做了封装和屏蔽，让服务调用者不用关心 RPC 调用细节。整体上分为三个过程：**

| 过程 | 细节 |
|---|---|
| **① NettyServer 实例创建** | **gRPC 服务端创建首先需要初始化 `NettyServer`，它是 gRPC 基于 Netty 4.1 HTTP/2 协议栈之上封装的 HTTP/2 服务端**。**`NettyServer` 实例由 `NettyServerBuilder` 的 `buildTransportServer` 方法构建**；**构建完成之后监听指定的 Socket 地址，即可实现基于 HTTP/2 协议的请求消息接入** |
| **② 绑定 IDL 定义的服务接口实现类** | **gRPC 与其它一些 RPC 框架的差异点是：服务接口实现类的调用并不是通过动态代理和反射机制，而是通过 proto 工具生成代码**；**在服务端启动时，将服务接口实现类实例注册到 gRPC 内部的服务注册中心上**。**请求消息接入之后，可以根据服务名和方法名，直接调用启动时注册的服务实例，而不需要通过反射的方式进行调用，性能更优** |
| **③ gRPC 服务实例（ServerImpl）构建** | **`ServerImpl` 负责整个 gRPC 服务端消息的调度和处理**；**创建 `ServerImpl` 实例过程中，会对服务端依赖的对象进行初始化**，例如 **Netty 的线程池资源、gRPC 的线程池、内部的服务注册类（`InternalHandlerRegistry`）** 等；**`ServerImpl` 初始化完成之后，就可以调用 `NettyServer` 的 `start` 方法启动 HTTP/2 服务端，接收 gRPC 客户端的服务调用请求** |

> [!warning] 易错点（高频考点）
> **"不是反射、不是动态代理"** —— 这是 gRPC 与很多 RPC 框架的核心差异；**代价是必须先用 protoc 生成代码**，收益是**运行时调用路径更短**。

#### 2.3 服务端 service 调用流程

- **gRPC 的客户端请求消息由 Netty `Http2ConnectionHandler` 接入，由 gRPC 负责将 PB 消息（或者 JSON）反序列化为 POJO 对象，然后通过服务定义查询到该消息对应的接口实例，发起本地 Java 接口调用，调用完成之后，将响应消息序列化为 PB（或者 JSON），通过 HTTP2 Frame 发送给客户端。**

**整个 service 调用可以划分为四个过程：**

```text
1) gRPC 请求消息接入
2) gRPC 消息头和消息体处理
3) 内部的服务路由和调用
4) 响应消息发送
```

##### 2.3.1 gRPC 请求消息接入

- **gRPC 的请求消息由 Netty HTTP/2 协议栈接入，通过 gRPC 注册的 `Http2FrameListener`，将解码成功之后的 HTTP Header 和 HTTP Body 发送到 gRPC 的 `NettyServerHandler` 中，实现基于 HTTP/2 的 RPC 请求消息接入。**

| # | 关键流程解读 |
|---|---|
| 1 | **Netty 4.1 提供了 HTTP/2 底层协议栈，通过 `Http2ConnectionHandler` 及其依赖的其它类库，实现了 HTTP/2 消息的统一接入和处理**。**通过注册 `Http2FrameListener` 监听器，可以回调接收 HTTP/2 协议的消息头、消息体、优先级、Ping、SETTINGS 等**。**gRPC 通过 `FrameListener` 重载 `Http2FrameListener` 的 `onDataRead`、`onHeadersRead` 等方法，将 Netty 的 HTTP/2 消息转发到 gRPC 的 `NettyServerHandler` 中** |
| 2 | **Netty 的 HTTP/2 协议接入仍然是通过 `ChannelHandler` 的 CodeC 机制实现的，它并不影响 NIO 线程模型**。**因此，理论上各种协议、以及同一个协议的多个服务端实例可以共用同一个 NIO 线程池（`NioEventLoopGroup`），也可以独占**。**在实践中，独占模式普遍会存在线程资源占用过载问题，很容易出现句柄等资源泄漏**。**在 gRPC 中，为了避免该问题，默认采用共享池模式创建 `NioEventLoopGroup`：所有的 gRPC 服务端实例，都统一从 `SharedResourceHolder` 分配 `NioEventLoopGroup` 资源，实现 `NioEventLoopGroup` 的共享** |

> [!note] 核心考点
> **gRPC 默认共享 NIO 线程池（通过 `SharedResourceHolder`），目的是避免独占模式下的线程过载与句柄泄漏。**

##### 2.3.2 gRPC 消息头和消息体处理

**消息头处理入口：`NettyServerHandler.onHeadersRead()`，8 步流程（必考）：**

| 步骤 | 内容 |
|---|---|
| **①** | **对 HTTP Header 的 Content-Type 校验，此处必须是 `"application/grpc"`** |
| **②** | **从 HTTP Header 的 URL 中提取接口和方法名** —— 以 `HelloWorldServer` 为例，它的 method 为 **`"helloworld.Greeter/SayHello"`** |
| **③** | **将 Netty 的 HTTP Header 转换成 gRPC 内部的 `Metadata`**；**`Metadata` 内部维护了一个键值对的二维数组 `namesAndValues`，以及一系列的类型转换方法** |
| **④** | **创建 `NettyServerStream` 对象，它持有了 `Sink` 和 `TransportState` 类，负责将消息封装成 `GrpcFrameCommand`，与底层 Netty 进行交互，实现协议消息的处理** |
| **⑤** | **创建 `NettyServerStream` 之后，会触发 `ServerTransportListener` 的 `streamCreated` 方法；在该方法中，主要完成了消息上下文和 gRPC 业务监听器的创建** |
| **⑥** | **gRPC 上下文创建：`CancellableContext` 创建之后，支持超时取消**。**如果 gRPC 客户端请求消息在 Http Header 中携带了 `"grpc-timeout"`，系统在创建 `CancellableContext` 的同时会启动一个延时定时任务，延时周期为超时时间；一旦该定时器成功执行，就会调用 `CancellableContext.CancellationListener` 的 `cancel` 方法，发送 `CancelServerStreamCommand` 指令** |
| **⑦** | **`JumpToApplicationThreadServerStreamListener` 的创建：它是 `ServerImpl` 的内部类，用途是"从 ServerStream 跳转到应用线程中进行服务调用"**；**gRPC 服务端的接口调用主要通过它的 `messageRead` 和 `halfClosed` 方法完成** |
| **⑧** | **将 `NettyServerStream` 的 `TransportState` 缓存到 Netty 的 `Http2Stream` 中**；**当处理请求消息体时，可以根据 `streamId` 获取到 `Http2Stream`，进而根据 `"streamKey"` 还原 `NettyServerStream` 的 `TransportState`，进行后续处理** |

- **消息体处理入口：`NettyServerHandler.onDataRead()`。**

> [!warning] 易错点
> **Content-Type 校验是硬门槛**：不是 `application/grpc` 的请求会被拒掉。这也是抓包时判断"这是不是 gRPC 流量"的第一条依据。

##### 2.3.3 内部的服务路由和调用

**三个步骤：**

| # | 步骤 |
|---|---|
| ① | **将请求消息体反序列化为 Java 的 POJO 对象，即 IDL 中定义的请求参数对象** |
| ② | **根据请求消息头中的方法名到注册中心查询到对应的服务定义信息** |
| ③ | **通过 Java 本地接口调用方式，调用服务端启动时注册的 IDL 接口实现类** |

**关键三步（含具体 API，必考）：**

| 步骤 | 关键实现 |
|---|---|
| **① 解码** | **对 HTTP/2 Body 进行应用层解码，转换成服务端接口的请求参数；解码的关键是调用 `requestMarshaller.parse(input)`，将 PB 码流转换成 Java 对象** |
| **② 路由** | **根据 URL 中的方法名从内部服务注册中心查询到对应的服务实例；路由的关键是调用 `registry.lookupMethod(methodName)` 获取到 `ServerMethodDefinition` 对象** |
| **③ 调用** | **调用服务端接口实现类的指定方法，实现 RPC 调用；与一些 RPC 框架不同的是，此处是 Java 本地接口调用、非反射调用，性能更优；它的实现关键是 `UnaryRequestMethod.invoke(request, responseObserver)` 方法** |

##### 2.3.4 响应消息发送

- **响应消息的发送由 `StreamObserver` 的 `onNext` 触发。**

| 步骤 | 内容 |
|---|---|
| **①** | **分别发送 gRPC HTTP/2 响应消息头和消息体；由 `NettyServerStream` 的 `Sink` 将响应消息封装成 `SendResponseHeadersCommand` 和 `SendGrpcFrameCommand`，加入到 `WriteQueue` 中** |
| **②** | **`WriteQueue` 通过 Netty 的 `NioEventLoop` 线程进行消息处理；`NioEventLoop` 将 `SendResponseHeadersCommand` 和 `SendGrpcFrameCommand` 写入到 Netty 的 Channel 中，进而触发 `DefaultChannelPipeline` 的 `write(Object msg, ChannelPromise promise)` 操作** |
| **③** | **响应消息通过 `ChannelPipeline` 职责链进行调度，触发 `NettyServerHandler` 的 `sendResponseHeaders` 和 `sendGrpcFrame` 方法，调用 `Http2ConnectionEncoder` 的 `writeHeaders` 和 `writeData` 方法，将响应消息通过 Netty 的 HTTP/2 协议栈发送给客户端** |

> [!note] 一图串起名与流
> `onNext` → `Sink` 封装 → `WriteQueue` → `NioEventLoop` → `Channel` → `DefaultChannelPipeline.write` → `NettyServerHandler.sendResponseHeaders/sendGrpcFrame` → `Http2ConnectionEncoder.writeHeaders/writeData` → HTTP/2 协议栈。
> **注意：业务线程调用 `onNext`，但真正写网络的是 Netty 的 I/O 线程（WriteQueue 做了跨线程投递）。**

### 3.3 服务端线程模型

> [!warning] 编号跳跃
> 本篇**直接从 `3.3` 开始**（无 3.1 / 3.2），原文编号即如此。

- **gRPC 的线程由 Netty 线程 + gRPC 应用线程组成。**

#### 3.3.1 Netty Server 线程模型

**工作流程总结（三步）：**

| 步骤 | 内容 |
|---|---|
| **①** | **从主线程池（bossGroup）中随机选择一个 Reactor 线程作为 Acceptor 线程，用于绑定监听端口，接收客户端连接** |
| **②** | **Acceptor 线程接收客户端连接请求之后创建新的 `SocketChannel`，将其注册到主线程池（bossGroup）的其它 Reactor 线程上，由其负责接入认证、握手等操作** |
| **③** | **步骤 2 完成之后，应用层的链路正式建立；将 `SocketChannel` 从主线程池的 Reactor 线程的多路复用器上摘除，重新注册到 Sub 线程池（workerGroup）的线程上，用于处理 I/O 的读写操作** |

#### 3.3.2 gRPC service 线程模型

- **gRPC 服务端调度线程为 `SerializingExecutor`，它实现了 `Executor` 和 `Runnable` 接口。**
- **通过外部传入的 `Executor` 对象，调度和处理 `Runnable`；同时内部又维护了一个任务队列 `ConcurrentLinkedQueue`，通过 `run` 方法循环处理队列中存放的 `Runnable` 对象。**

#### 3.3.3 线程调度和切换策略

| 线程 | 职责 |
|---|---|
| **Netty Server I/O 线程** | **① gRPC 请求消息的读取、响应消息的发送；② HTTP/2 协议消息的编码和解码；③ `NettyServerHandler` 的调度** |
| **gRPC service 线程** | **① 将 gRPC 请求消息（PB 码流）反序列化为接口的请求参数对象；② 将接口响应对象序列化为 PB 码流；③ gRPC 服务端接口实现类调用** |

- 分工原则：**RPC 的线程模型遵循 Netty 的线程分工原则 —— 协议层消息的接收和编解码由 Netty 的 I/O（`NioEventLoop`）线程负责；后续应用层的处理由应用线程负责，防止由于应用处理耗时而阻塞 Netty 的 I/O 线程。**

> [!warning] 核心考点（gRPC 的性能短板）
> **gRPC 线程模型存在的一个缺点：在一次 RPC 调用过程中，做了多次 I/O 线程到应用线程之间的切换；频繁切换会导致性能下降。这也是为什么 gRPC 性能比一些基于私有协议构建的 RPC 框架性能低的一个原因。尽管 gRPC 的性能已经比较优异，但仍有优化空间。**

---

## 篇二：gRPC 客户端创建和调用原理

> [!abstract] 本篇主线
> **为什么选 HTTP/2 → 客户端三行代码 → 调用的七大环节（总体流程 / ManagedChannel / ClientCall / Netty HTTP/2 Client / 连接协商 / 负载均衡 / 消息发送）。**

### 1、gRPC 客户端创建流程

#### 1.1 背景

- **gRPC 是在 HTTP/2 之上实现的 RPC 框架。HTTP/2 是第 7 层（应用层）协议，它运行在 TCP（第 4 层——传输层）协议之上。**
- **相比于传统的 REST/JSON 机制有诸多优点：**

| # | 优点 |
|---|---|
| ① | **基于 HTTP/2 之上的二进制协议（Protobuf 序列化机制）** |
| ② | **一个连接上可以多路复用，并发处理多个请求和响应** |
| ③ | **多种语言的类库实现** |
| ④ | **服务定义文件和自动代码生成（`.proto` 文件和 Protobuf 编译工具）** |

- **此外，gRPC 还提供了很多扩展点，用于对框架进行功能定制和扩展** —— 例如，**通过开放负载均衡接口可以无缝地与第三方组件进行集成对接（Zookeeper、域名解析服务、SLB 服务等）。**

#### 1.2 业务代码示例

**以 helloworld Demo 为例，客户端发起 RPC 调用的代码主要包括三部分：**

| # | 步骤 |
|---|---|
| ① | **根据 hostname 和 port 创建 `ManagedChannelImpl`** |
| ② | **根据 `helloworld.proto` 文件生成的 `GreeterGrpc` 创建客户端 Stub，用来发起 RPC 调用** |
| ③ | **使用客户端 Stub（`GreeterBlockingStub`）发起 RPC 调用，获取响应** |

```java
HelloWorldClient(ManagedChannelBuilder<?> channelBuilder) {
  channel = channelBuilder.build();
  blockingStub = GreeterGrpc.newBlockingStub(channel);   // 同步阻塞
  futureStub   = GreeterGrpc.newFutureStub(channel);     // Future 异步
  stub         = GreeterGrpc.newStub(channel);           // Reactive 异步
}

public void blockingGreet(String name) {
  logger.info("Will try to greet " + name + " ...");
  HelloRequest request = HelloRequest.newBuilder().setName(name).build();
  try {
    HelloReply response = blockingStub.sayHello(request);
    ...
```

#### 1.3 RPC 调用流程

- **gRPC 的客户端调用主要包括四个流程：基于 Netty 的 HTTP/2 客户端创建、客户端负载均衡、请求消息的发送和响应接收处理。**

##### 1.3.1 客户端调用总体流程

> **客户端同步阻塞 RPC 调用阻塞的是调用方线程（通常是业务线程），底层 Transport 的 I/O 线程（Netty 的 `NioEventLoop`）仍然是非阻塞的。**

> [!warning] 易错点（必考）
> **"阻塞"只在业务线程上：同步 Stub 阻塞调用方，但 Netty 的 I/O 线程始终是 NIO 非阻塞的。** 这是"同步调用 ≠ 阻塞 I/O"的出处。

##### 1.3.2 ManagedChannel 创建流程

| # | 要点 |
|---|---|
| 1 | **`ManagedChannel` 是对 Transport 层 `SocketChannel` 的抽象**；**Transport 层负责协议消息的序列化和反序列化，以及协议消息的发送和读取** |
| 2 | **`ManagedChannel` 将处理后的请求和响应传递给与之相关联的 `ClientCall` 进行上层处理**；**同时，`ManagedChannel` 提供了对 Channel 的生命周期管理（链路创建、空闲、关闭等）** |
| 3 | **`ManagedChannel` 提供了接口式的切面 `ClientInterceptor`，它可以拦截 RPC 客户端调用，注入扩展点，以及功能定制，方便框架的使用者对 gRPC 进行功能扩展** |
| 4 | **`ManagedChannel` 实例构造完成之后，即可创建 `ClientCall`，发起 RPC 调用** |

##### 1.3.3 ClientCall 创建流程

- **`ManagedChannelImpl` 发起创建一个新的 `ClientCall` 实例。`ClientCall` 的用途是业务应用层的消息调度和处理。**

```java
call = channel.newCall(unaryMethod, callOptions);
call.start(listener, headers);
call.sendMessage(message);
call.halfClose();
call.request(1);
// wait for listener.onMessage()
```

| # | 要点 |
|---|---|
| ① | **`MethodDescriptor` 存放了需要调用 RPC 服务的接口名、方法名、服务调用的方式（例如 UNARY 类型）以及请求和响应的序列化和反序列化实现类**。**`CallOptions` 则存放了 RPC 调用的其它附加信息，例如超时时间、鉴权信息、消息长度限制和执行客户端调用的线程池等** |
| ② | **设置压缩和解压缩的注册类（`CompressorRegistry` 和 `DecompressorRegistry`），以便可以按照指定的压缩算法对 HTTP/2 消息做压缩和解压缩** |
| 2 | **`ClientCallImpl` 实例创建完成之后，就可以调用 `ClientTransport`，创建 HTTP/2 Client，向 gRPC 服务端发起远程服务调用** |

##### 1.3.4 基于 Netty 的 HTTP/2 Client 创建流程

- **gRPC HTTP/2 协议栈（客户端）的关键实现是 `NettyClientTransport` 和 `NettyClientHandler`。**
- **HTTP/2 Client 创建完成之后，即可由客户端根据协商策略发起 HTTP/2 连接。如果连接创建成功，后续即可复用该 HTTP/2 连接，进行 RPC 调用。**

##### 1.3.5 HTTP/2 连接创建流程

- **HTTP/2 在 TCP 连接之初通过协商的方式进行通信，只有协商成功，才能进行后续的业务层数据发送和接收。**

**版本标识分两类（必考）：**

| 标识 | 含义 | 字节 |
|---|---|---|
| **h2** | **基于 TLS 之上构建的 HTTP/2，即 HTTPS，使用 ALPN** | **`0x68` 与 `0x32`** |
| **h2c** | **直接在 TCP 之上构建的 HTTP/2，即 HTTP** | — |

**HTTP/2 连接创建分两种：通过协商升级协议方式 / 直接连接方式。**

**（A）不知道服务端是否支持 HTTP/2 → 先用 HTTP/1.1 协商：**

```http
GET / HTTP/1.1
Host: 127.0.0.1
Connection: Upgrade, HTTP2-Settings
Upgrade: h2c
HTTP2-Settings: <base64url encoding of HTTP/2 SETTINGS payload>
```

**服务端不支持 → 直接按 HTTP/1.1 响应：**

```http
HTTP/1.1 200 OK
Content-Length: 28
Content-Type: text/css
body...
```

**服务端支持 → 协商成功，返回 101：**

```http
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: h2c

[ HTTP/2 connection...
```

- **101 响应之后，服务端需要发送 SETTINGS 帧作为连接序言；客户端接收到 101 响应之后，也必须发送一个序言作为回应：**

```text
PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n
SETTINGS 帧
```

- **客户端序言发送完成之后，可以不需要等待服务端的 SETTINGS 帧，而直接发送业务请求 Frame。**

**（B）双方已约定使用 HTTP/2 → 免去 101 协商和切换，直接发起连接：**

| # | 规则 |
|---|---|
| ① | **TCP 连接建立之后即可发送序言；否则只能在接收到服务端 101 响应之后发送序言** |
| ② | **针对一个连接，服务端第一个要发送的帧必须是 SETTINGS 帧（连接序言所包含的 SETTINGS 帧可以为空）** |
| ③ | **客户端可以在发送完序言之后发送应用帧数据，不用等待来自服务器端的序言 SETTINGS 帧** |

**gRPC 支持的三种 Protocol Negotiator 策略：**

| 策略 | 场景与做法 |
|---|---|
| **`PlaintextNegotiator`** | **明确服务端支持 HTTP/2，采用 HTTP 直接连接的方式与服务端建立 HTTP/2 连接，省去 101 协议切换过程** |
| **`PlaintextUpgradeNegotiator`** | **不清楚服务端是否支持 HTTP/2，采用 HTTP/1.1 协商模式切换升级到 HTTP/2** |
| **`TlsNegotiator`** | **在 TLS 之上构建 HTTP/2，协商采用 ALPN 扩展协议，以 `"h2"` 作为协议标识符** |

> [!note] 核心考点（握手序）
> **`h2` = TLS + ALPN；`h2c` = 明文；明文又分"直接建（PlaintextNegotiator）"与"101 升级（PlaintextUpgradeNegotiator）"**。序言 `PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n` + SETTINGS 是双方都要发的。

##### 1.3.6 负载均衡策略

**RPC 的负载均衡策略有两大类：**

| 类别 | 说明 |
|---|---|
| **① 服务端负载均衡** | **例如代理模式、外部负载均衡服务** |
| **② 客户端负载均衡** | **内置负载均衡策略和算法，客户端实现** |

**外部负载均衡（代理 LB）模式：**

- **RPC 客户端向负载均衡代理发送请求，负载均衡代理按照指定的路由策略，将请求消息转发到后端可用的服务实例上。**
- **负载均衡代理负责维护后端可用的服务列表；如果发现某个服务不可用，则将其剔除出路由表。**
- **优点：客户端不需要实现负载均衡策略算法，也不需要维护后端的服务列表信息，不直接跟后端的服务进行通信；在做网络安全边界隔离时，非常实用。**

**客户端负载均衡模式：**

- **由客户端内置负载均衡能力，通过静态配置、域名解析服务（例如 DNS 服务）、订阅发布（例如 Zookeeper 服务注册中心）等方式获取 RPC 服务端地址列表，并将地址列表缓存到客户端内存中。**
- **每次 RPC 调用时，根据客户端配置的负载均衡策略，由负载均衡算法从缓存的服务地址列表中选择一个服务实例，发起 RPC 调用。**

**gRPC 的选择与扩展点：**

- **gRPC 默认采用客户端负载均衡策略**；**同时提供了扩展机制 —— 使用者通过自定义实现 `NameResolver` 和 `LoadBalancer`，即可覆盖 gRPC 默认的负载均衡策略，实现自定义路由策略的扩展。**

| 实现类 | 行为 |
|---|---|
| **`PickFirstBalancer`** | **无负载均衡能力；即使有多个服务端地址可用，也只选择第一个地址** |
| **`RoundRobinLoadBalancer`** | **"RoundRobin" 负载均衡策略** |

##### 1.3.7 RPC 请求消息发送流程

- **gRPC 默认基于 Netty HTTP/2 + PB 进行 RPC 调用。**

> [!warning] 语料缺失
> 本小节在原文中**只有标题和一句概述，流程图与步骤说明缺失**，本文不编造。

---

## 篇三：gRPC 线程模型分析

> [!abstract] 本篇主线
> 先用 **RPC 性能三要素（I/O 模型 / 协议 / 线程）** 搭框架，再拆 **服务端与客户端的线程构成**，最后评价 **Netty 串行化设计的优点** 与 **gRPC 的改进空间**。

### 1.3 RPC 性能三原则

> [!warning] 编号跳跃
> 本篇**直接从 `1.3` 开始**（无 1.1 / 1.2），原文编号即如此。

**影响 RPC 框架性能的三个核心要素：**

| # | 要素 | 说明 |
|---|---|---|
| **①** | **I/O 模型** | **用什么样的通道将数据发送给对方，BIO、NIO 或者 AIO；I/O 模型在很大程度上决定了框架的性能** |
| **②** | **协议** | **采用什么样的通信协议：Rest + JSON，或者基于 TCP 的私有二进制协议；协议的选择不同，性能模型也不同。相比于公有协议，内部私有二进制协议的性能通常可以被设计得更优** |
| **③** | **线程** | **数据报如何读取？读取之后的编解码在哪个线程进行？编解码后的消息如何派发？通信线程模型的不同，对性能的影响也非常大** |
| **④** | 补充 | **在以上三个要素中，线程模型对性能的影响非常大。通过多线程并发编程，可以充分利用多核 CPU 的处理能力，提升系统的处理效率和并发性能；但是如果线程创建或者管理不当，频繁发生线程上下文切换或者锁竞争，反而会影响系统的性能** |

### 2、gRPC 线程模型分析

| 侧 | 线程构成 |
|---|---|
| **服务端线程模型** | **① 服务端监听和客户端接入线程（HTTP/2 Acceptor）；② 网络 I/O 读写线程；③ 服务接口调用线程** |
| **客户端线程模型** | **① 客户端连接线程（HTTP/2 Connector）；② 网络 I/O 读写线程；③ 接口调用线程；④ 响应回调通知线程** |

### 2.1 服务端线程模型

- **gRPC 服务端线程模型整体上可以分为两大类：**

| 类别 | 基础 |
|---|---|
| **网络通信相关的线程模型** | **基于 Netty 4.1 的线程模型实现** |
| **服务接口调用线程模型** | **基于 JDK 线程池实现** |

#### 2.1.1 服务端线程模型概述

- **HTTP/2 服务端创建、HTTP/2 请求消息的接入和响应发送都由 Netty 负责；gRPC 消息的序列化和反序列化、以及应用服务接口的调用由 gRPC 的 `SerializingExecutor` 线程池负责。**

#### 2.1.2 I/O 通信线程模型

- **RPC 的做法是服务端监听线程和 I/O 线程分离的 Reactor 多线程模型。**
- **如果监听到客户端连接，则创建客户端 `SocketChannel` 连接，从 `workerGroup` 中随机选择一个 `NioEventLoop` 线程，将 `SocketChannel` 注册到该线程持有的 `Selector`；然后通过调用 `EventLoopGroup` 的 `next()` 获取一个 `EventLoop`（`NioEventLoop`），用于处理网络 I/O 事件。**

**`NioEventLoop` 的五大职责（必考）：**

| # | 职责 |
|---|---|
| **①** | **作为服务端 Acceptor 线程，负责处理客户端的请求接入** |
| **②** | **作为 I/O 线程，监听网络读操作位，负责从 `SocketChannel` 中读取报文** |
| **③** | **作为 I/O 线程，负责向 `SocketChannel` 写入报文发送给对方；如果发生写半包，会自动注册监听写事件，用于后续继续发送半包数据，直到数据全部发送完成** |
| **④** | **作为定时任务线程，可以执行定时任务，例如链路空闲检测和发送心跳消息等** |
| **⑤** | **作为线程执行器，可以执行普通的任务线程（`Runnable`），处理网络 I/O 操作** |

- 类型说明：**该类继承了 `Runnable` 接口、可执行 task，同时实现了 `ScheduledExecutorService` 接口，这意味着它也可以执行定时任务，以及本身的 I/O 操作功能。**

> [!question] 为什么 `NioEventLoop` 同时支持 I/O 操作和 `Runnable` 执行？
> **为了避免锁竞争。** 例如心跳检测，往往需要周期性地执行；**如果 `NioEventLoop` 不支持定时任务执行，则用户需要自己创建一个类似 `ScheduledExecutorService` 的定时任务线程池或者定时任务线程，周期性地发送心跳。发送心跳需要网络操作，就要跟 I/O 线程所持有的资源进行交互（例如 `Handler`、`ByteBuf`、`NioSocketChannel` 等），这样就会产生锁竞争，需要考虑并发安全问题。**

#### 2.1.3 服务调度线程模型

**gRPC 服务调度线程的主要职责：**

| # | 职责 |
|---|---|
| 1 | **请求消息的反序列化，主要包括：HTTP/2 Header 的反序列化，以及将 PB（Body）反序列化为请求对象** |
| 2 | **服务接口的调用，`method.invoke`（非反射机制）** |
| 3 | **将响应消息封装成 `WriteQueue.QueuedCommand`，写入到 Netty Channel 中；同时，对响应 Header 和 Body 对象做序列化** |

- **服务端调度的核心是 `SerializingExecutor`，它同时实现了 JDK 的 `Executor` 和 `Runnable` 接口 —— 既是一个线程池，同时也是一个 Task。**

### 2.2 客户端线程模型

**gRPC 客户端的线程主要分为三类：**

| # | 类别 |
|---|---|
| 1 | **业务调用线程** |
| 2 | **客户端连接和 I/O 读写线程** |
| 3 | **请求消息业务处理和响应回调线程** |

#### 2.2.1 客户端线程模型概述

| 工作 | 由谁负责 |
|---|---|
| **调用 gRPC 服务端并获取响应；其中请求消息的序列化由该线程负责** | **应用线程** |
| **客户端负载均衡以及 Netty Client 创建** | **`grpc-default-executor` 线程池** |
| **HTTP/2 客户端链路创建、网络 I/O 数据的读写** | **Netty `NioEventLoop` 线程** |
| **响应消息的反序列化** | **`SerializingExecutor`** —— **与服务端不同的是，客户端使用的是 `ThreadlessExecutor`，并非 JDK 线程池** |
| **唤醒应用线程** | **`SerializingExecutor` 通过调用 `responseFuture` 的 `set(value)`，唤醒阻塞的应用线程，完成一次 RPC 调用** |

> [!note] 核心考点
> **客户端的响应反序列化用 `ThreadlessExecutor`（无线程执行器，由调用线程直接跑任务），服务端用 `SerializingExecutor`（有线程池）。** 这是两者最容易被忽略的差异。

#### 2.2.2 I/O 通信线程模型

**第 1 步：由 `grpc-default-executor` 发起客户端连接。**

| # | 要点 |
|---|---|
| ① | **相比于服务端，客户端只需要创建一个 `NioEventLoop`，因为它不需要独立的线程去监听客户端连接，也没必要通过一个单独的客户端线程去连接服务端。Netty 是异步事件驱动的 NIO 框架，它的连接和所有 I/O 操作都是非阻塞的，因此不需要创建单独的连接线程** |
| ② | **客户端使用的 work 线程组并非通常意义的 `EventLoopGroup`，而是一个 `EventLoop`：即 HTTP/2 客户端使用的 work 线程并非一组线程（默认线程数为 CPU 内核 × 2），而是一个 `EventLoop` 线程。一个 `NioEventLoop` 线程可以同时处理多个 HTTP/2 客户端连接，它是多路复用的；对于单个 HTTP/2 客户端，如果默认独占一个 work 线程组，将造成极大的资源浪费，同时也可能会导致句柄溢出（并发启动大量 HTTP/2 客户端）** |

**第 2 步：发起连接操作，判断连接结果。**

- **如果没有连接成功，则监听连接网络操作位 `SelectionKey.OP_CONNECT`。**
- **如果连接成功，则调用 `pipeline().fireChannelActive()` 将监听位修改为 READ。**

**第 3 步：由 `NioEventLoop` 的多路复用器轮询连接操作结果；如果连接成功，重新设置监听位为 READ（`AbstractNioChannel` 类）。**

**第 4 步：由 `NioEventLoop` 线程负责 I/O 读写，同服务端。**

> [!warning] 易错点（数字）
> **服务端 workerGroup 默认线程数 = CPU 核数 × 2；客户端只用一个 `EventLoop`（不是一组）**，因为客户端没有"监听接入"的需求，且一个 EventLoop 可多路复用处理多个连接 —— 独占会浪费资源并可能**句柄溢出**。

#### 2.2.3 客户端调用线程模型

> [!warning] 语料缺失
> 本小节**只有标题，线程交互流程图缺失**，本文不编造。

### 3、线程模型总结

#### 3.1 优点

##### 3.1.1 Netty 线程模型

| # | 要点 |
|---|---|
| 1 | **Netty 4 之后对线程模型进行了优化，通过串行化的设计避免线程竞争：当系统在运行过程中，如果频繁进行线程上下文切换，会带来额外的性能损耗** |
| 2 | **多线程并发执行某个业务流程，业务开发者还需要时刻对线程安全保持警惕（哪些数据可能被并发修改、如何保护），这不仅降低了开发效率，也会带来额外的性能损耗** |
| 3 | **Netty 采用串行化设计理念：从消息的读取、编码以及后续 Handler 的执行，始终都由 I/O 线程 `NioEventLoop` 负责，这意味着整个流程不会进行线程上下文的切换，数据也不会面临被并发修改的风险** |
| 4 | **一个 `NioEventLoop` 组聚合了一个多路复用器 `Selector`，因此可以处理成百上千的客户端连接。Netty 的处理策略是：每当有一个新的客户端接入，则从 `NioEventLoop` 线程组中顺序获取一个可用的 `NioEventLoop`，当到达数组上限之后，重新返回到 0；通过这种方式可以基本保证各个 `NioEventLoop` 的负载均衡。一个客户端连接只注册到一个 `NioEventLoop` 上，这样就避免了多个 I/O 线程去并发操作它** |
| 5 | **Netty 通过串行化设计理念降低了用户的开发难度、提升了处理性能：利用线程组实现多个串行化线程水平并行执行，线程之间并没有交集，既可以充分利用多核提升并行处理能力，同时避免了线程上下文的切换和并发保护带来的额外性能损耗** |
| 6 | **Netty 3 → Netty 4 的改动**：**在 Netty 3 时，upstream 在 I/O 线程里执行，downstream 在业务线程里执行**（从网络读取数据报投递给业务 handler 时，handler 在 I/O 线程里执行；在业务线程中调用 `write`/`writeAndFlush` 向网络发送消息时，handler 在业务线程里执行，直到最后一个 Header handler 将消息写入发送队列，业务线程才返回）。**Netty 4 里，inbound（对应 upstream）和 outbound（对应 downstream）都在 `NioEventLoop`（I/O 线程）中执行**：**当我们在业务线程里通过 `ChannelHandlerContext.write` 发送消息时，Netty 4 先将待发送的消息封装成一个 Task，然后放到 `NioEventLoop` 的任务队列中，由 `NioEventLoop` 线程异步执行；后续所有 handler 的调度和执行，包括消息的发送、I/O 事件的通知，都由 `NioEventLoop` 线程负责处理** |

> [!note] 核心考点（一句话）
> **Netty 4 = "一个连接绑定一个 I/O 线程，读写与 handler 全在这一条线程上串行执行" ⇒ 无锁、无上下文切换。**

##### 3.1.2 gRPC 线程模型

- **消息的序列化和反序列化均由 gRPC 线程负责，而没有在 Netty 的 Handler 中做 CodeC。**

**原因：**

1. **Netty 4 优化了线程模型，所有业务 Handler 都由 Netty 的 I/O 线程负责，通过串行化的方式消除锁竞争；**
2. **但如果大量的 Handler 都在 Netty I/O 线程中执行，一旦某些 Handler 执行比较耗时，则可能会反向影响 I/O 操作的执行；**
3. **像序列化和反序列化操作，都是 CPU 密集型操作，更适合在业务应用线程池中执行，提升并发处理能力。**
4. ⇒ **因此，gRPC 并没有在 I/O 线程中做消息的序列化和反序列化。**

#### 3.2 改进点思考

##### 3.2.1 时间可控的接口调用直接在 I/O 线程上处理

- **gRPC 采用的是网络 I/O 线程和业务调用线程分离的策略，大部分场景下该策略是最优的。**
- **但是，对于那些接口逻辑非常简单、执行时间很短、不需要与外部网元交互、访问数据库和磁盘、也不需要等待其它资源的，则建议接口调用直接在 Netty I/O 线程中执行，不需要再投递到后端的服务线程池。**
- **收益：避免线程上下文切换，同时也消除了线程并发问题。**

> [!tip] 工程落地
> 这条正是"短平快的内存计算型接口"可以直接挂在 I/O 线程上的依据；反之，**所有可能阻塞（DB / 磁盘 / 第三方）的接口都必须投递到业务线程池**，否则会拖垮 I/O 线程。

---

## 篇四：gRPC 服务调用原理

> [!abstract] 本篇主线
> **三种调用方式（同步 / 并行 / 异步）→ 三个认知误区（I/O 异步≠服务异步、服务调用天生同步、异步一定更快）→ Restful API 的性能风险与 HTTP/2 解法 → gRPC 的两种 RPC 调用方式与三种 streaming。**

### 1、常用的服务调用方式

| 方式 | 定义与特点 |
|---|---|
| **① 同步服务调用** | **最常用的服务调用方式，开发比较简单，比较符合编程人员的习惯，代码相对容易维护些** |
| **② 并行服务调用** | **对于无上下文依赖的多个服务，可以一次并行发起多个调用，这样可以有效降低服务调用的时延** |
| **③ 异步服务调用** | **客户端发起服务调用之后，不同步等待响应，而是注册监听器或者回调函数，待接收到响应之后发起异步回调，驱动业务流程继续执行；比较常用的有 Reactive 响应式编程和 JDK 的 Future-Listener 回调机制** |

#### 1.1 同步服务调用

- **同步服务调用是最常用的一种服务调用方式，它的工作原理和使用都非常简单，RPC/微服务框架默认都支持该调用形式。**

**工作原理：**

```text
客户端发起 RPC 调用 → 请求消息路由到 I/O 线程
（无论 I/O 线程是同步还是异步发送消息）
→ 发起调用的业务线程【同步阻塞】，等待服务端应答
→ 由 I/O 线程唤醒同步等待的业务线程，获取应答
→ 业务流程继续执行
```

- **同步服务调用会阻塞调用方的业务线程。为了防止服务端长时间不返回应答消息导致客户端用户线程被挂死，业务线程等待的时候需要设置超时时间。**
- **超时时间的取值需要综合考虑业务端到端的时延控制目标，以及自身的可靠性；超时时间不宜设置过大或者过小，通常在几百毫秒到几秒之间。**

> [!note] 核心考点（数字）
> **同步调用超时的经验区间：几百毫秒 ~ 几秒。**

#### 1.2 并行服务调用

**典型场景（两个，都需要"无上下文依赖"）：**

| # | 场景 |
|---|---|
| ① | **多个服务之间逻辑上不存在上下文依赖关系，执行先后顺序没有严格要求，逻辑上可以被并行执行** |
| ② | **长流程业务，调用多个服务，对时延比较敏感，其中有部分服务逻辑上无上下文关联，可以被并行调用** |

**主要目标：**

| # | 目标 |
|---|---|
| ① | **降低业务 E2E 时延** |
| ② | **提升整个系统的吞吐量** |

```java
ParallelFuture future = ParallelService.invoke(serviceName[], methodName[], args[]);
List<Object> results = future.get(timeout);   // 同步阻塞式获取批量服务调用的响应列表
```

- **采用并行服务调用之后，它的总耗时为并行服务调用中耗时最大的服务的执行时间。**
- **实现策略：通过批量服务调用 + Future 机制，可以实现并行服务调用；由于在调用过程中没有创建新的线程，用户就不需要担心依赖线程上下文的功能发生异常。**

#### 1.3 异步服务调用

- **JDK 原生的 `Future` 主要用于异步操作，它代表了异步操作的执行结果，用户可以通过调用它的 `get` 方法获取结果。如果当前操作没有执行完，`get` 操作将阻塞调用线程。**
- **在实际项目中，往往会扩展 JDK 的 `Future`，提供 Future-Listener 机制，它支持主动获取和被动异步回调通知两种模式，适用于不同的业务场景。**

**异步服务调用相比同步服务调用的两个优点：**

| # | 优点 |
|---|---|
| ① | **化串行为并行，提升服务调用效率，减少业务线程阻塞时间** |
| ② | **化同步为异步，避免业务线程阻塞** |

### 2、服务调用的一些误区和典型问题

- **对于服务调用方式的理解，容易出现各种误区，例如把 I/O 异步与服务调用的异步混淆起来，认为异步服务调用一定性能更高等。**
- **对于内部的 RPC 调用，使用 HTTP/1.0/1.1 协议代替 TCP 私有协议，可能会带来一些潜在的性能风险，需要在开放性、标准性以及性能成本上综合考虑，谨慎选择。**

#### 2.1 理解误区

##### 2.1.1 I/O异步服务就是异步

- **通信框架基于 NIO 实现，并不意味着服务框架就支持异步服务调用了，两者本质上不是同一个层面的事情。**

**在 RPC/微服务框架中引入 NIO 的好处：**

| # | 好处 |
|---|---|
| ① | **所有的 I/O 操作都是非阻塞的，避免有限的 I/O 线程因为网络、对方处理慢等原因被阻塞** |
| ② | **多路复用的 Reactor 线程模型：基于 Linux 的 `epoll` 和 `Selector`，一个 I/O 线程可以并行处理成百上千条链路，解决了传统同步 I/O 通信线程膨胀的问题** |

- **NIO 只解决了通信层面的异步问题，跟服务调用的异步没有必然关系 —— 即便采用传统的 BIO 通信，依然可以实现异步服务调用，只不过通信效率和可靠性比较差而已。**

**汇聚点论证（必考）：**

- **用户发起远程服务调用之后，经历层层业务逻辑处理、消息编码，最终序列化后的消息会被放入到通信框架的消息队列中。业务线程可以选择同步等待，也可以选择直接返回。**
- **通过消息队列的方式实现业务层和通信层的分离是比较成熟、典型的做法；目前主流的 RPC 框架或者 Web 服务器很少直接使用业务线程进行网络读写。**
- **采用 NIO 还是 BIO 对上层业务是不可见的，双方的汇聚点就是消息队列（在 Java 实现中通常就是个 `Queue`）。业务线程将消息放入发送队列，可以选择主动等待或者立即返回，跟通信框架是否是 NIO 没有任何关系。**
- ⇒ **因此不能认为 I/O 异步就代表服务调用也是异步的。**

##### 2.1.2 服务调用天生就是同步的

- **RPC/微服务框架的一个目标就是让用户像调用本地方法一样调用远程服务，而不需要关心服务提供者部署在哪里、以及部署形态（透明化调用）。由于本地方法通常都是同步调用，所以服务调用也应该是同步的。**

**从服务调用形式上看，主要包含 3 种：**

| 形式 | 说明 | 例子 |
|---|---|---|
| **① one way 方式** | **只有请求，没有应答** | **通知消息** |
| **② 请求-响应方式** | **一请求一应答，这种方式比较常用** | — |
| **③ 请求-响应-异步通知方式** | **客户端发送请求之后，服务端接收到就立即返回应答，类似 TCP 的 ACK；业务接口层面的响应通过异步通知的方式告知请求方** | **电商类的支付接口、充值缴费接口** |

**请求-响应-异步通知的流程：**

- **通过流程设计，将执行时间可能较长的服务接口从流程上设计成异步。**
- **通常在服务调用时请求方携带回调的通知地址；服务端接收到请求之后立即返回应答，表示该请求已经被接收处理。**
- **当服务调用真正完成之后，再通过回调地址反向调用服务消费端，将响应通知异步返回。**
- **通过接口层的异步，来实现整个服务调用流程的异步，降低了异步调用的开发难度。**

**关于"请求-响应"能否异步：**

- **one way 方式由于不需要返回应答，因此也很容易被设计成异步：消费者发起远程服务调用之后立即返回，不需要同步阻塞等待应答。**
- **对于请求-响应方式，一般的观点都认为消费者必须等待服务端响应、拿到结果之后才能返回，否则结果从哪里取？从逻辑上看，上述观点没有问题。但实际上，同步阻塞等待应答并非是唯一的技术选择 —— 我们也可以利用 Java 的 Future-Listener 机制来实现异步服务调用。**
- **从业务角度看，它的效果与同步等待等价，但是从技术层面看却是个很大的进步：它可以保证业务线程在不同步阻塞的情况下实现同步等待的效果，服务执行效率更高。**
- ⇒ **接口层面请求-响应式定义与具体的技术实现无关，选择同步还是异步服务调用，取决于技术实现。当然，异步通知类接口从技术实现上做异步更容易些。**

##### 2.1.3 异步服务调用性能更高

| 场景 | 异步是否提性能 |
|---|---|
| **I/O 密集型、资源不是瓶颈、大部分时间都在同步等应答** | **会带来巨大的吞吐量提升，资源使用率也可以提高，更加充分地利用硬件资源提升性能** |
| **时延不稳定的接口（依赖第三方服务的响应速度、数据库操作类等）** | **通常也会带来性能提升** |
| **接口调用时延本身都非常小（例如毫秒级）、内存计算型、不依赖第三方服务、内部也没有 I/O 操作** | **异步服务调用并不会提升性能** |

- ⇒ **能否提升性能，主要取决于业务的应用场景。**

#### 2.2 Restful API 的潜在性能风险

**使用 Restful API 的收益：**

| # | 收益 |
|---|---|
| 1 | **API 接口更加规范和标准，可以通过 Swagger API 规范来描述服务接口，并生成客户端和服务端代码** |
| 2 | **Restful API 可读性更好，也更容易维护** |
| 3 | **服务提供者和消费者基于 API 契约，双方可以解耦，不需要在客户端引入 SDK 和类库的直接依赖，未来的独立升级也更方便** |
| 4 | **内外可以使用同一套 API，非常容易开放给外部或者合作伙伴使用，而不是对内和对外维护两套不同协议的 API** |

- **对外开放的 API 使用 Restful 是通用的做法；但是在系统内部（例如商品中心和订单中心），RPC 调用使用 Restful 风格的 API 作为微服务的 API，却可能存在性能风险。**

##### 2.2.1 HTTP1.X 的性能问题

**如果 HTTP 服务器采用同步阻塞 I/O（例如 Tomcat 5.5 之前的 BIO 模型）：**

| 问题 | 表现 |
|---|---|
| **性能问题** | **一连接一线程模型导致服务端的并发接入数和系统吞吐量受到极大限制** |
| **可靠性问题** | **由于 I/O 操作采用同步阻塞模式，当网络拥塞或者通信对端处理缓慢会导致 I/O 线程被挂住，阻塞时间无法预测** |
| **可维护性问题** | **I/O 线程数无法有效控制、资源无法有效共享（多线程并发问题），系统可维护性差** |

- **显然，如果 Restful API 底层使用的 HTTP 协议栈是同步阻塞 I/O，则服务端的处理性能将大打折扣。**

##### 2.2.2 异步非阻塞 I/O 的 HTTP 协议栈

**收益：**

| # | 收益 |
|---|---|
| 1 | **同一个 I/O 线程可以并行处理多个客户端连接，有效降低了 I/O 线程数量，提升了资源调度利用率** |
| 2 | **读写操作都是非阻塞的，不会因为对端处理慢、网络时延大等导致 I/O 线程被阻塞** |

**但是，相比于 TCP 类协议（例如 Thrift），采用了非阻塞 I/O 的 HTTP/1.X 协议仍然存在性能问题：**

| # | 问题 |
|---|---|
| 1 | **由于 HTTP 协议是无状态的，客户端发送请求之后，必须等待接收到服务端响应之后，才能继续发送请求（非 websocket、pipeline 等模式）** |
| 2 | **在某一个时刻，链路上只存在单向的消息流，实际上把 TCP 的双工变成了单工模式。如果服务端响应耗时较大，则单个 HTTP 链路的通信性能严重下降，只能通过不断新建连接来提升 I/O 性能，导致句柄数的增加、I/O 线程的负载加重等** |
| 3 | **① HTTP 客户端超时之后，由于协议是无状态的，客户端无法对请求和响应进行关联，只能关闭链路重连，反复的建链会增加成本开销和时延**（如果客户端选择不关闭链路、继续发送新的请求，服务端可能会把上一条客户端认为超时的响应返回回去，也可能按照 HTTP 协议规范直接关闭链路 —— **无论哪种处理，都会导致链路被关闭**）。**如果采用传统的 RPC 私有协议，请求和响应可以通过消息 ID 或者会话 ID 做关联，某条消息的超时并不需要关闭链路，只需要丢弃该消息重发即可** |
| 4 | **② HTTP 本身包含文本类型的协议消息头，占用一些字节；另外采用 JSON 类文本的序列化方式，报文相比于传统的私有 RPC 协议也大很多，降低了传输性能** |
| 5 | **③ 服务端无法主动推送响应** |

- **如果业务对性能和资源成本要求非常苛刻，在选择使用基于 HTTP/1.X 的 Restful API 代替私有 RPC API（通常是基于 TCP 的二进制私有协议）时就要三思。**

##### 2.2.3 推荐解决方案

- **如果选择 Restful API 作为内部 RPC 或者微服务的接口协议，则建议使用 HTTP/2.0 协议来承载。**
- **它的优点：支持双向流、消息头压缩、单 TCP 的多路复用、服务端推送等特性。**
- **可以有效解决传统 HTTP/1.X 协议遇到的问题，效果与 RPC 的 TCP 私有协议接近。**

### gRPC 服务调用

- **gRPC 的通信协议基于标准的 HTTP/2 设计，主要提供了两种 RPC 调用方式：**

| # | 方式 |
|---|---|
| ① | **普通 RPC 调用方式，即请求-响应模式** |
| ② | **基于 HTTP/2.0 的 streaming 调用方式** |

#### 3.1 普通 RPC 调用

**普通的 RPC 调用提供了三种实现方式：**

| # | 方式 | 实现类 |
|---|---|---|
| ① | **同步阻塞式服务调用** | **通常实现类是 `xxxBlockingStub`（基于 proto 定义生成）** |
| ② | **异步非阻塞调用，基于 Future-Listener 机制** | **通常实现类是 `xxxFutureStub`** |
| ③ | **异步非阻塞调用，基于 Reactive 的响应式编程模式** | **通常实现类是 `xxxStub`** |

##### 3.1.1 同步阻塞式 RPC 调用

- **创建 `GreeterBlockingStub`，然后调用它的 `sayHello`；此时会阻塞调用方线程（例如 main 函数），直到收到服务端响应之后，业务代码继续执行，打印响应日志。**

##### 3.1.2 基于 Future 的异步 RPC 调用

> [!warning] 语料缺失
> 本小节**只有标题**，示例图与说明缺失，本文不编造。

##### 3.1.3 Reactive 风格异步 RPC 调用

- **构造响应 `StreamObserver`，通过响应式编程，处理正常和异常回调。**
- **Reactive 风格的异步调用，相比于 Future 模式，没有任何同步阻塞点 —— 无论是业务线程还是 gRPC 框架的线程都不会同步等待。**

#### 3.2 Streaming 模式服务调用

**基于 HTTP/2.0，gRPC 提供了三种 streaming 模式：**

| # | 模式 |
|---|---|
| ① | **服务端 streaming** |
| ② | **客户端 streaming** |
| ③ | **服务端和客户端双向 streaming** |

##### 3.2.1 服务端 streaming

- **服务端 streaming 模式指客户端 1 个请求、服务端返回 N 个响应，每个响应可以单独返回。**
- **适用场景：客户端发送单个请求，但服务端可能返回的是一个响应列表；服务端不想等到所有的响应列表都组装完成才返回应答给客户端，而是处理完成一个就返回一个响应，直到服务端关闭 stream，通知客户端响应全部发送完成。**

**典型案例：SP 短信群发**

- **不使用 streaming 模式**：必须等全部下发结果都齐了才统一返回（原群发流程）；
- **采用服务端 streaming 模式之后**：**不同用户之间的短信下发和通知是独立的，不需要互相等待**，单个用户的体验更好。

> [!note] 核心考点（本质）
> **服务端 streaming 的本质：如果响应是个列表，且列表中的单个响应比较独立、耗时长短不一，为了防止"快的等慢的"，可以处理完一个就返回一个，不需要等所有都处理完才统一返回。**
> **收益：有效避免客户端"要么在等待、要么需要批量处理响应"的资源使用不均问题，压缩单个响应的时延，端到端提升用户体验（时延敏感型业务）。**

##### 3.2.2 客户端 streaming

- **客户端发送多个请求，服务端返回一个响应**；**多用于汇聚和汇总计算场景。**

##### 3.2.3 双向 streaming

- **客户端发送 N 个请求，服务端返回 N 个或者 M 个响应。**
- **利用该特性，可以充分利用 HTTP/2.0 的多路复用功能：在某个时刻，HTTP/2.0 链路上可以既有请求也有响应，实现了全双工通信（对比单行道和双向车道）。**

#### 3.3 总结

- **gRPC 服务调用支持同步和异步方式，同时也支持普通的 RPC 和 streaming 模式，可以最大程度满足业务的需求。**
- **对于 streaming 模式，可以充分利用 HTTP/2.0 协议的多路复用功能，实现在一条 HTTP 链路上并行双向传输数据，有效解决了 HTTP/1.X 的数据单向传输问题；在大幅减少 HTTP 连接的情况下，充分利用单条链路的性能，可以媲美传统的 RPC 私有长连接协议 —— 更少的链路、更高的性能。**

---

## 篇六：gRPC 序列化机制

> [!abstract] 本篇主线
> **为什么要序列化 → 四种框架横评（Java 原生 / Thrift / MessagePack / PB）→ PB 的 IDL 与代码生成 → gRPC 的序列化流水线（客户端 5 步）。**

### 1、常用的序列化框架

- **当进行远程跨进程服务调用时，需要把被传输的数据结构/对象序列化为字节数组或者 `ByteBuffer`；而当远程服务读取到 `ByteBuffer` 对象或者字节数组时，需要将其反序列化为原始的数据结构/对象。利用序列化框架可以实现上述转换工作。**

#### 1.1 Java 默认的序列化机制

- **Java 序列化从 JDK 1.1 版本就已经提供；它不需要添加额外的类库，只需实现 `java.io.Serializable` 并生成序列 ID 即可。**

**两个缺点：**

| # | 缺点 |
|---|---|
| **缺点 1：无法跨语言（最致命）** | **对于跨进程的服务调用，服务提供者可能会使用 C++ 或者其他语言开发；当我们需要和异构语言进程交互时，Java 序列化就难以胜任。由于 Java 序列化技术是 Java 语言内部的私有协议，其它语言并不支持 —— 事实上，目前几乎所有流行的 Java RPC 通信框架，都没有使用 Java 序列化作为编解码框架，原因就在于它无法跨语言** |
| **缺点 2：效能较低** | **主要体现在：序列化之后的字节数组体积较大，性能较低**。在同等情况下，编码后的字节数组越大，存储时越占空间、硬件成本越高，并且在网络传输时更占带宽、导致系统吞吐量降低。**Java 序列化后的码流偏大一直被业界所诟病，导致它的应用范围受到了很大限制** |

#### 1.2 Thrift 序列化框架

| # | 要点 |
|---|---|
| 1 | **Thrift 可以支持多种程序语言**：**C++、Cocoa、Erlang、Haskell、Java、Ocami、Perl、PHP、Python、Ruby 和 Smalltalk** |
| 2 | **它支持数据（对象）序列化和多种类型的 RPC 服务**。**Thrift 适用于静态的数据交换，需要先确定好它的数据结构；当数据结构发生变化时，必须重新编辑 IDL 文件、生成代码和编译 —— 这一点跟其他 IDL 工具相比可以视为 Thrift 的弱项** |
| 3 | **Thrift 适用于搭建大型数据交换及存储的通用工具；对于大型系统中的内部数据传输，相对于 JSON 和 XML 在性能和传输大小上都有明显的优势** |

**Thrift 主要由 5 部分组成：**

| # | 组成 | 职责 |
|---|---|---|
| ① | **语言系统以及 IDL 编译器** | **负责由用户给定的 IDL 文件生成相应语言的接口代码** |
| ② | **`TProtocol`** | **RPC 的协议层，可以选择多种不同的对象序列化方式，如 JSON 和 Binary** |
| ③ | **`TTransport`** | **RPC 的传输层，同样可以选择不同的传输层实现，如 socket、NIO、MemoryBuffer 等** |
| ④ | **`TProcessor`** | **作为协议层和用户提供的服务实现之间的纽带，负责调用服务实现的接口** |
| ⑤ | **`TServer`** | **聚合 `TProtocol`、`TTransport`、`TProcessor` 等对象** |

| # | 要点 |
|---|---|
| 5 | **与之对应的编解码框架就是 `TProtocol`。由于 Thrift 的 RPC 服务调用和编解码框架绑定在一起，所以通常我们使用 Thrift 的时候会采取 RPC 框架的方式；但是，它的 `TProtocol` 编解码框架还是可以以类库的方式独立使用的** |
| 6 | **Thrift 通过 IDL 描述接口和数据结构定义，它支持 8 种 Java 基本类型、Map、Set 和 List，支持可选和必选定义，功能非常强大。因为可以定义数据结构中字段的顺序，所以它也可以支持协议的前向兼容** |
| 7 | **Thrift 支持三种比较典型的编解码方式：① 通用的二进制编解码；② 压缩二进制编解码；③ 优化的可选字段压缩编解码。由于支持二进制压缩编解码，Thrift 的编解码性能表现也相当优异，远远超过 Java 序列化和 RMI 等** |

#### 1.3 MessagePack 序列化框架

| # | 要点 |
|---|---|
| 1 | **MessagePack 是一个高效的二进制序列化框架；它像 JSON 一样支持不同语言间的数据交换，但是它的性能更快，序列化之后的码流也更小** |
| 2 | **MessagePack 提供了对多语言的支持**，官方支持的语言：**Java、Python、Ruby、Haskell、C#、OCaml、Lua、Go、C、C++ 等** |
| 3 | **MessagePack 的 Java API 非常简单；如果使用 MessagePack 进行开发，只需要导入 MessagePack maven 依赖** |

#### 1.4 Protocol Buffers 序列化框架

**当前最新的为 Protocol Buffers v3 版本，它具有如下特点：**

| # | 特点 |
|---|---|
| 1 | **在谷歌内部长期使用，产品成熟度高** |
| 2 | **跨语言、支持多种语言，包括 C++、Java 和 Python** |
| 3 | **编码后的消息更小，更加有利于存储和传输** |
| 4 | **编解码的性能非常高** |
| 5 | **支持不同协议版本的前向兼容** |
| 6 | **支持定义可选和必选字段** |

### 2、Protocol Buffers 介绍

- **区别于 Thrift，Protocol Buffers 是一个可独立使用的序列化框架，它并不与 gRPC 框架绑定 —— 任何需要支持多语言的 RPC 框架都可以选择使用 Protocol Buffers 作为序列化框架。**

**Protocol Buffers 的使用主要包括三步：**

| # | 步骤 |
|---|---|
| 1 | **IDL 文件定义（`*.proto`），包含数据结构定义，以及可选的服务接口定义（gRPC）** |
| 2 | **各种语言的代码生成（含数据结构定义、以及序列化和反序列化接口）** |
| 3 | **使用 Protocol Buffers 的 API 进行序列化和反序列化** |

#### 2.1 支持的数据结构

- **Protocol Buffers 提供了对主流语言的常用数据结构的支持；考虑到跨语言特性，因此对于特定语言的特定数据结构并不提供支持 —— 比较典型的如 Java 的 `Exception` 对象。**

##### 2.1.2 复杂数据类型

| # | 要点 |
|---|---|
| 1 | **通过 `repeated` 关键字，标识该字段可以重复任意次数，等价于数组。Protocol Buffers 支持枚举类型** |
| 2 | **proto3 支持 map 类型的数据结构**，**对于 map 数据类型的约束如下**： |
|  | **① 键、值类型可以是内置的基本类型，也可以是自定义 message 类型** |
|  | **② 不要依赖键值的迭代顺序** |
|  | **③ 不支持 `repeated` 关键字** |
|  | **④ 如果在解析序列化文件的时候出现多个 Key 的情况，那么将会使用最后一个；如果在解析文本文件的时候出现多个 key，那么将会报错** |
| 3 | **如果类型不确定，类似 Java 中的泛型，可以使用 proto3 中的 `Any` 来表示任何类型的数据** |

> [!warning] 易错点
> map 的**迭代顺序不可依赖**；`repeated` **不能**用于修饰 map；解析时重复 Key 的处理方式**二进制（取最后一个）与文本（报错）不同**。

#### 2.2 IDL 文件定义

| # | 要点 |
|---|---|
| 1 | **按照 Protocol Buffers 的语法在 proto 文件中定义 RPC 请求和响应的数据结构** |
| 2 | **`syntax proto3` 表示使用 v3 版本的 Protocol Buffers；v3 和 v2 版本语法上有较多的变更，使用的时候需要特别注意。`java_package` 表示生成代码的存放路径（包路径）** |
| 3 | **通过 `message` 关键字来定义数据结构，数据结构的语法为：数据类型 字段名称 = Tag**（**field 的唯一标识符，在一个 message 层次中是 unique 的；嵌套 message 可以重新开始；用来标识这些 fields 的二进制编码方式，序列化以及解析的时候会用到**） |
| 4 | **message 是支持嵌套的，即 A message 引用 B message 作为自己的 field；它表示的就是对象聚合关系，即 A 对象聚合（引用）了 B 对象** |
| 5 | **对于一些公共的数据结构（例如公共 Header），可以通过单独定义公共数据结构 proto 文件，然后导入的方式使用；导入也支持级联引用 —— 即 a.proto 导入了 b.proto、b.proto 导入了 c.proto，则 a.proto 可以直接使用 c.proto 中定义的 message** |

> [!note] 核心考点（Tag）
> **Tag 在一个 message 层次内必须唯一，是二进制编码的依据，也是前后向兼容的关键**（嵌套 message 里可以重新从 1 开始编号）。

#### 2.3 代码生成

**基于 `.proto` 文件生成代码有两种方式：**

| # | 方式 |
|---|---|
| ① | **单独下载 `protoc` 工具，通过命令行生成代码** |
| ② | **通过 Maven 等构建工具，配置 `protoc` 命令，在打包/构建时生成代码** |

**通过 `protoc` 工具生成代码的流程：**

```text
第一步：对下载的 protoc-2.5.0-win32.zip 进行解压，找到 protoc.exe
第二步：编写 proto 文件，通过执行 protoc 命令，生成代码
（③ 如果使用 Maven 构建生成代码，则需要在 pom.xml 中配置）
```

> [!warning] 版本时效提示
> 文中示例为 `protoc-2.5.0-win32.zip`（写作时点的版本）。**proto3 语法需要 3.x 版本的 protoc，2.5.0 无法编译 proto3** —— 这是原文内部的版本张力，本文照录并标注，**实际使用请以 3.x 为准**。

#### 2.4 序列化和反序列化接口调用

##### 2.4.1 原生用法

- **Protocol Buffers 使用经典的 Build 模式来构建对象。**
- **例如，可以通过 `toByteArray` 将对象直接序列化为字节数组。**
- **反序列化时，Protocol Buffers 提供了多种接口用于将字节数组/输入流转换成原始对象。**

##### 2.4.2 Netty 中使用

- **Netty 提供了对 Protocol Buffers 的支持：在服务端和客户端创建时，只需要将 Protocol Buffers 相关的 CodeC Handler 加入到 `ChannelPipeline` 中即可。**

### gRPC 序列化原理分析

- **gRPC 默认使用 Protocol Buffers 作为 RPC 序列化框架；通过 Protocol Buffers 对消息进行序列化和反序列化，然后通过 Netty 的 HTTP/2，以 Stream 的方式进行数据传输。**

#### 3.1 客户端请求消息序列化

- **客户端通过 Build 模式构造请求消息，然后通过同步/异步方式发起 RPC 调用；gRPC 框架负责客户端请求消息的序列化，以及 HTTP/2 Header 和 Body 的构造，然后通过 Netty 提供的 HTTP/2 协议栈，将 HTTP/2 请求消息发送给服务端。**

##### 3.1.1 数据流图

**请求消息的序列化主要包含 5 个步骤（必考）：**

| 步骤 | 内容 |
|---|---|
| **① 请求消息的构建** | **使用 Protocol Buffers 生成的代码，通过 build 模式对请求消息设值，完成请求消息的初始化** |
| **② 请求消息的序列化** | **使用 Protocol Buffers 的 `Marshaller` 工具类，对于生成的请求对象（继承自 `com.google.protobuf.GeneratedMessageV3`）进行序列化，生成 `ProtoInputStream`** |
| **③ 请求消息的首次封装** | **主要用于创建 `NettyClientStream`、构造 gRPC 的 HTTP/2 消息头等** |
| **④ 请求消息的二次封装** | **将序列化之后的请求消息封装成 `SendGrpcFrameCommand`，通过异步的方式由 Netty 的 NIO 线程执行消息的发送** |
| **⑤ 发送** | **gRPC 的 `NettyClientHandler` 拦截到 write 的请求消息之后，根据 Command 类型判断是业务消息发送，调用 Netty 的 `Http2ConnectionEncoder`；由 Netty 的 HTTP/2 协议栈创建 HTTP/2 Stream，并最终发送给服务端** |

```text
Build 设值 → Marshaller 序列化 → ProtoInputStream
   → NettyClientStream + HTTP/2 Header（首次封装）
   → SendGrpcFrameCommand（二次封装，异步投递给 NIO 线程）
   → NettyClientHandler → Http2ConnectionEncoder → HTTP/2 Stream → 服务端
```

> [!note] 对称性记忆
> **服务端侧**是 `requestMarshaller.parse(input)` 解出 POJO、**`registry.lookupMethod`** 路由、**`UnaryRequestMethod.invoke`** 调用；**客户端侧**是这 5 步打包外发。两边共用 `SendGrpcFrameCommand` / `GrpcFrameCommand` 这套命令名。

#### 3.2 服务端请求消息反序列化

> [!warning] 语料缺失
> 本小节在原文中**只有标题**，内容缺失（其机制在篇一 2.3.2 / 2.3.3 已有对应描述，可对照复习）。

#### 3.3 服务端响应消息序列化

> [!warning] 语料缺失
> 本小节在原文中**只有标题**，内容缺失（可对照篇一 2.3.4 响应发送流程复习）。

#### 3.4 客户端响应消息反序列化

> [!warning] 语料缺失
> 本小节在原文中**只有标题**，内容缺失（可对照篇三 2.2.1 中"响应消息的反序列化由 `SerializingExecutor`/`ThreadlessExecutor` 负责"复习）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. RPC 框架的目标是什么？它屏蔽了哪三件事？
> 2. 主流 RPC 框架分哪三类？各自的代表？（多语言/特定语言/服务治理型）
> 3. gRPC 的一句话定义？它面向哪些端、基于什么协议？
> 4. gRPC 支持哪些语言？C 版本还额外支持哪些？文中 Java 版本的 Release 是多少？
> 5. gRPC 的四个特点？为什么它在移动端省电省流量？序列化支持哪两种？
> 6. 写出 helloworld.proto 的 service 与两个 message。
> 7. 服务端创建的三行核心代码？默认端口是多少？实现类继承谁、重写哪个方法、如何回响应？
> 8. **服务端创建的三个过程分别是什么？** `NettyServer` 由谁构建？
> 9. **gRPC 与其它 RPC 框架在服务调用方式上的关键差异是什么（反射 or 非反射）？为什么更快？**
> 10. `ServerImpl` 初始化时会初始化哪些依赖对象？
> 11. 服务端 service 调用的四个过程？
> 12. 请求消息接入时，gRPC 注册了什么 Listener？转发到哪个 Handler？
> 13. **为什么 gRPC 默认采用共享池模式创建 `NioEventLoopGroup`？从哪个类分配？独占模式有什么问题？**
> 14. `onHeadersRead` 的 8 个步骤分别是什么？（尤其：Content-Type 必须是什么？method 长什么样？）
> 15. Metadata 内部用什么数据结构存键值对？
> 16. **`grpc-timeout` 是怎么实现超时取消的？（哪个类、哪个指令）**
> 17. `JumpToApplicationThreadServerStreamListener` 是干什么的？主要通过哪两个方法完成调用？
> 18. 内部服务路由和调用的三步 + 三个关键 API 分别是什么？
> 19. **响应发送的三个步骤？`WriteQueue` 由哪个线程处理？最终调用 Netty 的哪两个 write 方法？**
> 20. Netty Server 线程模型的三步（bossGroup / 握手 / 摘除重注册 workerGroup）？
> 21. `SerializingExecutor` 实现了哪两个接口？内部队列是什么？
> 22. **Netty I/O 线程与 gRPC service 线程各自的职责？分工原则是什么？**
> 23. **gRPC 线程模型的缺点是什么？为什么它比部分私有协议框架慢？**
> 24. HTTP/2 是第几层协议？运行在什么之上？相对 REST/JSON 的四个优点？
> 25. 客户端调用的三步代码（三种 Stub 分别怎么创建）？
> 26. 客户端调用的四个流程？
> 27. **同步阻塞调用到底阻塞的是谁？Netty 的 I/O 线程阻塞吗？**
> 28. `ManagedChannel` 抽象了什么？提供哪两类能力（生命周期 / 拦截器叫什么）？
> 29. `ClientCall` 的典型 5 行用法？`MethodDescriptor` 和 `CallOptions` 各存什么？
> 30. 客户端 HTTP/2 协议栈的两个关键实现类？
> 31. **h2 与 h2c 的区别？h2 的字节表示是什么？**
> 32. 协商升级的请求报文长什么样？支持时返回什么？序言内容是什么？
> 33. 已约定 HTTP/2 时的三条规则（谁先发 SETTINGS、客户端要不要等）？
> 34. **gRPC 的三种 Protocol Negotiator 分别用在什么场景？**
> 35. 负载均衡的两大类？代理 LB 的优点？客户端负载均衡怎么获取地址列表（三种途径）？
> 36. **gRPC 默认用哪种负载均衡？扩展点是哪两个接口？两个实现类各是什么行为？**
> 37. RPC 性能的三个核心要素？为什么线程模型影响最大？
> 38. 服务端线程模型的三个组成部分？客户端的四个？
> 39. 服务端线程模型的两大基础（Netty4.1 / JDK 线程池）？
> 40. **`NioEventLoop` 的五大职责？为什么它要同时支持定时任务（锁竞争论证）？**
> 41. 服务调度线程的三大职责？核心类是什么？
> 42. 客户端四类线程的分工？**响应反序列化用的是什么 Executor？与服务端有何不同？**怎么唤醒应用线程？
> 43. **客户端为什么只用一个 `NioEventLoop`？服务端默认线程数是多少？独占会有什么后果？**
> 44. Netty 4 串行化设计解决了什么？Netty 3 与 Netty 4 在 inbound/outbound 上的差别？
> 45. **为什么 gRPC 不在 Netty 的 Handler 里做 CodeC？**
> 46. 什么情况下应该把接口调用直接放在 I/O 线程上？
> 47. 三种常用服务调用方式的定义？
> 48. 同步调用的工作原理？**超时时间一般设多少？**
> 49. 并行调用的适用场景、目标、伪代码、总耗时如何计算？
> 50. 异步调用相比同步的两个优点？Future-Listener 支持哪两种模式？
> 51. **为什么"I/O 异步"不等于"服务异步"？（汇聚点是什么）**
> 52. 服务调用的三种形式？请求-响应-异步通知的流程？
> 53. **异步一定更快吗？三种场景分别说明。**
> 54. Restful API 的四项收益？内部使用有什么风险？
> 55. HTTP/1.X 同步阻塞 I/O 的三个问题？
> 56. **异步非阻塞 I/O 的 HTTP/1.X 为什么仍不如 TCP 私有协议？（双工变单工 + 三个附加问题）**
> 57. 推荐方案是什么？HTTP/2.0 的四个特性？
> 58. gRPC 的两种 RPC 调用方式？普通 RPC 的三种实现与对应 Stub 类名？
> 59. Reactive 风格相比 Future 模式的关键差别？
> 60. **三种 streaming 模式各自的数据流形态（1→N / N→1 / N→N 或 M）？服务端 streaming 的典型案例与本质收益？**
> 61. Java 序列化的两个缺点？为什么主流 Java RPC 框架都不用它？
> 62. Thrift 的 5 个组成部分？三种编解码方式？它的弱项是什么？
> 63. MessagePack 的定位与优势？
> 64. PB v3 的六个特点？**PB 与 gRPC 的关系（是否绑定）？**
> 65. map 类型的四条约束？`repeated` 等价于什么？不确定类型用什么？
> 66. Tag 的作用与唯一性范围？proto 导入支持级联引用是什么意思？
> 67. 代码生成的两种方式？
> 68. **客户端请求消息序列化的 5 个步骤？**
> 69. 本语料缺了哪一篇？哪些小节只有标题？

## 相关笔记

- [[gRPC]]
- [[RPC]]
- **HTTP/2**
- [[Netty]]
- **NioEventLoop**
- **Protocol Buffers**
- **Thrift**
- **MessagePack**
- [[序列化]]
- **Reactor**
- **epoll**
- [[负载均衡]]
- **ManagedChannel**
- **Streaming**
- **异步调用**
- **Future**
- **Swagger**
- [[Dubbo]]
- **Motan**
- **TLS**

---

## 未纳入源文件

> [!warning] 语料覆盖范围说明
> 本笔记依据单一语料 `corpus/b52fec0cf6282cc6.txt`（27772 字符）生成，缺口如下：
> - **只有（一）（二）（三）（四）（六）五篇；缺（五）篇**（篇名与内容均不在语料中）。
> - 篇一：**RPC 入门（1.1~1.3.2）/ 服务端创建（2.1~2.3.4）/ 3.3 服务端线程模型（3.3.1~3.3.3）** —— **直接从 3.3 开始，无 3.1 / 3.2**。
> - 篇二：**1.1 背景 / 1.2 业务代码示例 / 1.3.1~1.3.7** —— 其中 **1.3.7 RPC 请求消息发送流程只有标题，流程图与步骤缺失**。
> - 篇三：**1.3 RPC 性能三原则 / 2.1（2.1.1~2.1.3）/ 2.2（2.2.1~2.2.3）/ 3.1（3.1.1~3.1.2）/ 3.2.1** —— **直接从 1.3 开始，无 1.1 / 1.2**；**2.2.3 只有标题，线程交互流程图缺失**。
> - 篇四：**1.1~1.3 / 2.1.1~2.1.3 / 2.2.1~2.2.3 / 3.1（3.1.1~3.1.3）/ 3.2（3.2.1~3.2.3）/ 3.3** —— **3.1.2 基于 Future 的异步 RPC 调用只有标题**。
> - 篇六：**1.1~1.4 / 2.1 / 2.1.2 / 2.2 / 2.3 / 2.4.1~2.4.2 / 3.1 / 3.1.1** —— **3.2 / 3.3 / 3.4 三个小节均只有标题、内容缺失**。
> - 原文本中的**示意图（调用示例图、服务端线程模型图、数据流图等）在抽取中全部丢失**，本文未编造图示；
> - 版本信息（Java Release 1.5.0、`protoc-2.5.0-win32.zip`）为**文章写作时点**的数据，已在文中标注时效提示；`protoc 2.5.0` 与 `proto3` 之间存在的版本张力亦已标注。
> - 语料**无页码标记**，故所有标题只带原文编号、**不带页码**。

