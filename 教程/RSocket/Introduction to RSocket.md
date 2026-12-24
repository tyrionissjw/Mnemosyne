---
title: "Introduction to RSocket"
source: "6342d95aa786604e.txt"
author: ""
tags:
  - Java/网络协议
  - 响应式编程
  - 分布式通信
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 747
---

# Introduction to RSocket

> [!abstract] 全文主线
> 一篇 RSocket 入门文，走完"是什么 → 怎么引 → 怎么起服务 → 四种交互模型"：
> **② `2.` 它是什么**（**二进制、点对点**通信协议，用于分布式系统；是 **HTTP 的替代方案**）→ **③ `3.` Maven 依赖** → **④ `4.` Server Setup**（自定义 `RSocketImpl` 处理请求）→ **④ `4.` Interaction Models**（`4.1` Request/Response、`4.2` Fire-and-Forget、`4.3` Request/Stream）。
> 一句话记忆：**RSocket 用二进制点对点协议替代 HTTP，并提供四种交互模型；核心载体是 `Payload`（数据 + 元数据），核心类型是 `Mono`/`Flux`（**响应式编程**）。**

> [!info] 原文结构说明
> 语料保留了编号 `2 / 3 / 4 / 4.1 / 4.2 / 4.3`，**①（概述）缺失，且 `4` 出现两次**（`4. Server Setup` 与 `4. Interaction Models`）。
> 本笔记**如实保留原编号、不擅自重编号**，重复处显式标注；`4.4 Request/Channel`（请求/通道）原文未列出，仅在补充中说明。
> 各节示例代码在抽取中丢失，按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 2 | What is RSocket? | 二进制、点对点协议；HTTP 的替代方案 |
| 3 | Maven Dependencies | 引入 `rsocket-core` / `rsocket-transport-netty` |
| 4 | Server Setup | 自定义 `RSocketImpl` 处理请求 |
| 4 | Interaction Models | 交互模型总览 |
| 4.1 | Request/Response | 一请求一响应 |
| 4.2 | Fire-and-Forget | 发了不等响应 |
| 4.3 | Request/Stream | 一请求多响应 |

---

### 2 What is RSocket?

> [!note] 原文要点（原样保留）
> **RSocket 是一个二进制、点对点通信协议，用于分布式系统。它提供了其他协议（如 HTTP）的替代方案。**

| 特征 | 说明 |
|---|---|
| **二进制（binary）** | 线路上是二进制帧，不是 HTTP 那样的文本报文 → 更紧凑、解析更快 |
| **点对点（point-to-point）** | 连接是**两端对等**的，双方都可发起请求（**对称**，不像 HTTP 有严格 client/server 之分） |
| 用途 | 用于**分布式系统** |
| 定位 | 提供**其他协议（如 HTTP）的替代方案** |

> [!note] 核心考点：与 HTTP 的关键区别
> | 维度 | HTTP | RSocket |
> |---|---|---|
> | 报文格式 | **文本**（header 文本行） | **二进制帧** |
> | 角色 | 严格 client → server | **对等**，双方均可发起请求 |
> | 交互模型 | 只有请求/响应 | **四种**（见 4） |
> | 连接复用 | HTTP/1.1 有限，HTTP/2 才多路复用 | 天生**多路复用**（一条连接上多条逻辑流） |
> | 流控 | 靠 TCP | **应用层流控**（类似 Reactive Streams 的 request(n)） |
> | 传输层 | 通常 TCP | TCP / WebSocket / Aeron / HTTP/2 均可承载 |

> [!tip] 复习建议
> 记住 RSocket 的"**三个反 HTTP 之处**"：**① 二进制**；**② 对等**（服务端可以回调客户端）；**③ 四种交互模型 + 应用层背压**。
> 这三点就是它存在的理由。

> [!warning] 易错点
> "点对点"**不是**指"一对一单播"的网络拓扑含义，而是**协议对称**：连接建立后，**服务端也能向客户端发请求**（这对推送、双向流式场景非常关键）。
> 另外 RSocket **不是 HTTP 的完全替代品**——浏览器不支持它，公网/网关场景仍以 HTTP 为主；它更适合**服务间内部通信**。

---

### 3 Maven Dependencies

> [!info] 说明
> 原文仅有 `3. Maven Dependencies` 标题，**依赖文本在抽取中丢失**。以下为复习用补全。

> [!note] 补充：Maven 坐标
> ```xml
> <dependencies>
>     <!-- 核心：协议实现 -->
>     <dependency>
>         <groupId>io.rsocket</groupId>
>         <artifactId>rsocket-core</artifactId>
>         <version>1.1.4</version>
>     </dependency>
>     <!-- 传输层：Netty（TCP / WebSocket） -->
>     <dependency>
>         <groupId>io.rsocket</groupId>
>         <artifactId>rsocket-transport-netty</artifactId>
>         <version>1.1.4</version>
>     </dependency>
> </dependencies>
> ```
> | artifactId | 用途 |
> |---|---|
> | **`rsocket-core`** | 协议核心：`RSocket` 接口、`Payload`、`RSocketFactory` |
> | **`rsocket-transport-netty`** | 基于 [[Netty]] 的传输实现（TCP / WebSocket） |
> | `rsocket-transport-local` | 进程内传输（测试用，可选） |
> | `rsocket-transport-akka` | Akka 传输（可选） |

> [!warning] 易错点
> 只引 `rsocket-core` **无法建立连接**——必须同时引一个 **transport** 实现（通常是 `rsocket-transport-netty`）。
> 症状：编译通过，但 `RSocketFactory.connect().transport(...)` 找不到可用的 `TcpClientTransport`。

---

### 4 Server Setup

> [!note] 原文要点（原样保留）
> **`RSocketImpl` 是自定义用于处理请求。**

```java
// 补充：自定义请求处理器 + 启动服务端
public class RSocketImpl implements RSocket {     // ① 实现 RSocket 接口，处理请求

    @Override
    public Mono<Payload> requestResponse(Payload payload) {
        return Mono.just(DefaultPayload.create("Echo: " + payload.getDataUtf8()));
    }

    @Override
    public Mono<Void> fireAndForget(Payload payload) { ... }

    @Override
    public Flux<Payload> requestStream(Payload payload) { ... }
}
```

```java
// ② 启动服务端
RSocketServer rSocketServer = RSocketFactory.receive()
        .acceptor((setup, sendingSocket) -> Mono.just(new RSocketImpl()))  // 用自定义的 RSocketImpl
        .transport(TcpServerTransport.create("localhost", 7000))
        .start()
        .block();
```

| 要素 | 说明 |
|---|---|
| **`RSocketImpl`** | **自定义的请求处理类**，实现 `RSocket` 接口 |
| 作用 | **处理请求**（每个交互模型对应一个方法） |
| 挂载方式 | 通过 `acceptor((setup, socket) -> Mono.just(new RSocketImpl()))` 交给 server |
| 传输 | `TcpServerTransport.create(host, port)` |
| 启动 | `.start()` 返回 `Mono`，`.block()` 等待 |

> [!note] 核心考点
> 服务端的核心就是**实现 `RSocket` 接口并覆写你要支持的交互模型方法**：
> `requestResponse` / `fireAndForget` / `requestStream` / `requestChannel` / `metadataPush`。
> 客户端调哪个模型，服务端就要有对应实现；**未实现的方法默认返回错误**。

---

### 4 Interaction Models（原文编号与上一节重复，如实保留）

> [!warning] 编号说明
> 原文此处小节编号**同样是 `4`**（上一节 `4. Server Setup` 也是 4），疑为原文或抽取时的编号错误。
> 本笔记**如实保留、不擅自重编号**，仅在此标注，以免复习时误以为漏了一节。

> [!note] 补充：RSocket 的四种交互模型总览
> | 模型 | 请求 | 响应 | 场景 |
> |---|---|---|---|
> | **Request/Response**（4.1） | 1 | 1 | 类 HTTP；取单个结果 |
> | **Fire-and-Forget**（4.2） | 1 | **0** | 日志上报、埋点、通知 |
> | **Request/Stream**（4.3） | 1 | **N** | 订阅行情、拉取分页流 |
> | **Request/Channel**（本文未列） | **N** | **N** | 双向流：聊天、实时协作 |

#### 4.1 Request/Response

> [!note] 原文要点（原样保留，逐条）
> **RSocket 提供一个 request/response 模型，每个 request 收到一个 response。**
> **增加方法在 `RSocketImpl` 中。Payload 是二进制的，它包含消息和元数据。可以将返回值基于 `String` 而非 `Mono<Payload>`。**
> **`requestResponse` 返回一个单独的 response 给每个 request。**
> **客户端使用 `RSocketFactory.connect()` 初始化一个和 server 的 socket 连接。使用 `requestResponse` 发送 payload 到 server。当 `Mono<Payload>` 响应到达时，我们可以使用 `getDataUtf8()` 方法访问响应的字符串内容。**

**服务端**：

```java
// 补充：在 RSocketImpl 中增加 requestResponse 方法
@Override
public Mono<Payload> requestResponse(Payload payload) {
    String request = payload.getDataUtf8();                    // 取请求内容
    // 可以把返回值基于 String 而非 Mono<Payload>（原文要点）
    return Mono.just(DefaultPayload.create("Hello " + request));
}
```

**客户端**：

```java
// 补充：客户端发起 request/response
RSocket socket = RSocketFactory.connect()                     // ① 初始化连接
        .transport(TcpClientTransport.create("localhost", 7000))
        .start()
        .block();

socket.requestResponse(DefaultPayload.create("World"))        // ② 发送 payload
      .map(Payload::getDataUtf8)                              // ③ getDataUtf8() 取字符串
      .doOnNext(System.out::println)
      .block();
```

**`Payload` 结构**（原文要点）：

| 组成 | 说明 |
|---|---|
| **数据（data）** | 消息本体，**二进制** |
| **元数据（metadata）** | 附加信息（路由、鉴权、traceId 等），**也是二进制** |

> [!note] 核心考点（原文明确）
> **`Payload` 是二进制的，它包含消息和元数据。**
> 人读时用 `getDataUtf8()`（把二进制按 UTF-8 解成 `String`）；机器读时用 `getData()`（返回 `ByteBuf`）。
> **"可以将返回值基于 `String` 而非 `Mono<Payload>`"** —— 指在业务层用 `Mono<String>` 表达更自然，通过 `.map(Payload::getDataUtf8)` 转换。

| API | 作用 |
|---|---|
| `DefaultPayload.create(String)` | 由字符串构造 Payload |
| `payload.getDataUtf8()` | **读取响应（或请求）的字符串内容**（原文点名） |
| `payload.getMetadataUtf8()` | 读元数据字符串 |
| `socket.requestResponse(payload)` | 返回 **`Mono<Payload>`**（一个响应） |

> [!warning] 易错点
> `requestResponse` 返回的是 **`Mono`**（0 或 1 个元素）而非 `Flux`。拿到 `Mono` 后**必须订阅**（`.block()` / `.subscribe()`），否则请求根本不会发出——这是 Reactor 新手最常见的"代码没报错但没执行"问题。

#### 4.2 Fire-and-Forget

> [!note] 原文要点（原样保留，逐条）
> **fire-and-forget 模型表示客户端发送请求但没有从服务端的响应。**
> **增加方法在 `RSocketImpl` 中，该方法返回 `Mono<Void>` 表示没有响应。**
> **`dataPublisher` 是 `org.reactivestreams.Publisher` 的实例，它可以让 payload 可以被订阅。**
> **客户端程序**（代码在抽取中丢失）

**服务端**：

```java
// 补充：fire-and-forget 的处理方法返回 Mono<Void>
@Override
public Mono<Void> fireAndForget(Payload payload) {
    System.out.println("Received (no reply): " + payload.getDataUtf8());
    return Mono.empty();        // Mono<Void>：表示没有响应内容
}
```

**客户端**：

```java
// 补充：客户端发起 fire-and-forget
socket.fireAndForget(DefaultPayload.create("log event")).block();
// 没有返回值等待（只有 Mono<Void>，表示"完成信号"）
```

| 要素 | 说明 |
|---|---|
| 语义 | **客户端发送请求，但**没有从服务端的响应** |
| 服务端返回类型 | **`Mono<Void>`** —— 只有"完成/错误"信号，**没有数据** |
| 客户端 API | `socket.fireAndForget(payload)` |

> [!note] 核心考点：`dataPublisher` 与 `Publisher`
> 原文提到 **`dataPublisher` 是 `org.reactivestreams.Publisher` 的实例，它可以让 payload 可以被订阅**。
> 含义：在 fire-and-forget 的**服务端接收侧**，RSocket 把请求体暴露成一个 **`Publisher<Payload>`**（通常命名为 `dataPublisher`）——你可以**订阅它**来消费数据，而不需要立即处理。
> 这样做的好处是**天然支持背压**：消费者按自己的能力 `request(n)` 拉取，不会被瞬间涌入的数据压垮。

| 概念 | 说明 |
|---|---|
| `org.reactivestreams.Publisher` | Reactive Streams 规范的**发布者**接口（RSocket 依赖的标准） |
| "可以被订阅" | 调用 `subscribe(Subscriber)` 后数据才开始流动 |
| 背压 | 订阅者通过 `Subscription.request(n)` 控制速率 |

> [!warning] 易错点
> **fire-and-forget 不保证送达**——它连"完成确认"都不等（虽然底层连接可靠）。
> 需要可靠投递的场景不要用它；它适合**可丢失**的日志、埋点、通知。

#### 4.3 Request/Stream

> [!note] 原文要点（原样保留）
> **在 request/stream 模型下，一个单独的请求可能会收到多个响应。**
> **客户端**（代码在抽取中丢失）

**服务端**：

```java
// 补充：一个请求返回多个响应 → Flux
@Override
public Flux<Payload> requestStream(Payload payload) {
    String q = payload.getDataUtf8();
    return Flux.interval(Duration.ofMillis(500))                 // 每 500ms 推一条
               .map(i -> DefaultPayload.create(q + " #" + i))
               .take(10);                                        // 共 10 条
}
```

**客户端**：

```java
// 补充：客户端接收流
socket.requestStream(DefaultPayload.create("ticker"))
      .map(Payload::getDataUtf8)
      .doOnNext(System.out::println)
      .blockLast();       // 等到流结束
```

| 要素 | 说明 |
|---|---|
| 语义 | **一个单独的请求** → **多个响应** |
| 服务端返回类型 | **`Flux<Payload>`**（不是 `Mono`） |
| 客户端 API | `socket.requestStream(payload)`，返回 `Flux<Payload>` |
| 背压 | 客户端用 `limitRate(n)` / `take(n)` 控制消费速率 |

> [!note] 核心考点：四种模型的返回类型对照
> | 模型 | 服务端返回 | 客户端得到 |
> |---|---|---|
> | Request/Response | `Mono<Payload>` | `Mono<Payload>` |
> | Fire-and-Forget | **`Mono<Void>`** | `Mono<Void>` |
> | Request/Stream | **`Flux<Payload>`** | `Flux<Payload>` |
> | Request/Channel | `Flux<Payload>`（入参也是 `Flux`） | `Flux<Payload>` |
>
> 记忆法：**"0 个响应 → `Mono<Void>`；1 个 → `Mono`；多个 → `Flux`"**。

> [!warning] 易错点
> ① `requestStream` 返回 **`Flux`**，用 `.block()` 只会拿到**第一个元素**就返回，看起来像"只收到一条"。要等流走完需 **`blockLast()`**。
> ② 无限流不结束 → `blockLast()` 会**永久阻塞**。生产代码应 `take(n)` 或加超时。

> [!question] 自测
> 1. RSocket 的两个核心特征是什么？它替代谁？
> 2. `Payload` 由哪两部分组成？如何取字符串内容？
> 3. 四种交互模型分别对应什么返回类型？
> 4. fire-and-forget 的服务端方法返回什么？含义？
> 5. `dataPublisher` 是什么类型？作用？
> 6. request/stream 下客户端该用 `block()` 还是 `blockLast()`？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

**A.1 服务端**

| API | 作用 |
|---|---|
| `RSocketFactory.receive()` | 创建服务端工厂 |
| `.acceptor((setup, socket) -> Mono.just(new RSocketImpl()))` | 挂上**自定义请求处理器** |
| `.transport(TcpServerTransport.create(host, port))` | 指定传输（TCP） |
| `.start()` | 启动，返回 `Mono<RSocketServer>` |
| `TcpServerTransport.create(port)` / `create(host, port)` | TCP 传输；另有 `WebsocketServerTransport` |

**A.2 客户端**

| API | 作用 |
|---|---|
| `RSocketFactory.connect()` | **初始化一个与 server 的 socket 连接**（原文点名） |
| `.transport(TcpClientTransport.create(host, port))` | 指定传输 |
| `.start()` | 建立连接，返回 `Mono<RSocket>` |
| `socket.requestResponse(payload)` | Request/Response |
| `socket.fireAndForget(payload)` | Fire-and-Forget |
| `socket.requestStream(payload)` | Request/Stream |
| `socket.requestChannel(Publisher<Payload>)` | Request/Channel |
| `socket.metadataPush(payload)` | 元数据推送 |
| `socket.onClose()` | 关闭回调 |

**A.3 Payload**

| API | 作用 |
|---|---|
| `DefaultPayload.create(String data)` | 构造 Payload |
| `DefaultPayload.create(byte[] data, byte[] metadata)` | 带元数据构造 |
| `payload.getDataUtf8()` | **以 UTF-8 读数据**（原文点名） |
| `payload.getMetadataUtf8()` | 读元数据字符串 |
| `payload.getData()` | 读原始 `ByteBuf`（二进制） |
| `payload.sliceData()` / `sliceMetadata()` | 零拷贝切片 |

**A.4 生命周期与配置**

| API | 作用 |
|---|---|
| `socket.dispose()` | 关闭连接 |
| `Mono`/`Flux` 的 `block()` / `blockLast()` | 阻塞取结果（测试用） |
| `Flux.limitRate(n)` | **背压**：限制请求速率 |
| `.timeout(Duration)` | 超时保护 |

---

### 补充 B 帧模型与多路复用

> [!note] 补充
> 帮助理解"二进制协议"到底怎么工作。

| 概念 | 说明 |
|---|---|
| **帧（Frame）** | RSocket 的最小传输单位，二进制 |
| **Stream ID** | 每个逻辑流一个 ID → **一条 TCP 连接上并发多条流**（多路复用） |
| 帧类型 | `SETUP`、`REQUEST_RESPONSE`、`REQUEST_FNF`、`REQUEST_STREAM`、`REQUEST_CHANNEL`、`PAYLOAD`、`ERROR`、`KEEPALIVE`、`LEASE` … |
| **背压** | 接收方通过 `REQUEST_N` 帧告诉发送方"我还能收 n 条" |
| **Lease** | 服务端可发放"租约"，限制客户端在一段时间内的请求数（服务端自我保护） |

> [!note] 核心结论
> RSocket 在**应用层**实现了流控与多路复用，因此**一条连接**就能支撑双向、多流、带背压的通信——这正是它相对 HTTP/1.1 的代差优势（HTTP/2 才补上多路复用，且仍无应用层背压）。

---

### 补充 C 与同类协议对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 协议 | 报文 | 交互模型 | 背压 | 浏览器支持 | 典型场景 |
|---|---|---|---|---|---|
| **RSocket** | **二进制** | **4 种** | ✅ 应用层 | ❌ | **服务间内部通信**、微服务、IoT |
| HTTP/1.1 | 文本 | 请求/响应 | ❌（靠 TCP） | ✅ | Web、开放 API |
| HTTP/2 | **二进制** | 请求/响应 + 服务端推送 | 部分（流控） | ✅ | Web、gRPC 底座 |
| gRPC | 二进制（Protobuf） | 4 种（unary / client / server / bidi streaming） | ✅ | ❌（需 grpc-web） | 微服务 RPC |
| WebSocket | 二进制/文本帧 | **全双工流** | ❌ | ✅ | 实时推送、聊天 |
| MQTT | 二进制 | 发布/订阅 | ❌ | ❌ | IoT、弱网 |

**选型结论**：

1. **对外 / 浏览器 / 开放 API** → HTTP（RSocket **不适用**）。
2. **服务间内部通信、需要双向流与背压** → **RSocket** 或 **gRPC**。
3. 已有 Protobuf 契约、要强 schema 与多语言 → **gRPC**。
4. 只要推送、浏览器也要连 → **WebSocket**。
5. 物联网、海量弱网设备 → **MQTT**。

> [!warning] RSocket 的现实处境
> RSocket 由 Netflix/Facebook 等推动，曾有 Spring 官方支持（Spring Boot RSocket  starter），但**社区热度低于 gRPC**。
> 选型时务必确认团队能接受它的生态规模与排障成本（二进制协议排查比 HTTP 难）。

> [!info] 记忆锚点
> 建议自己画一张"四种交互模型的请求/响应数量图"：
> `1→1（Request/Response）`、`1→0（Fire-and-Forget）`、`1→N（Request/Stream）`、`N→N（Request/Channel）`，并标注各自返回类型 `Mono<Payload>` / `Mono<Void>` / `Flux<Payload>`。
> 核心结论：**返回类型由"响应有几个"决定：0 个用 `Mono<Void>`，1 个用 `Mono`，多个用 `Flux`。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. RSocket 的两个本质特征是什么？它是什么协议的替代方案？
> 2. "点对点"在 RSocket 里指什么？（提示：不是单播）
> 3. 必须引入哪两个 Maven 依赖？只引 core 会怎样？
> 4. 服务端处理请求靠什么类？它实现哪个接口？
> 5. `Payload` 由哪两部分组成？是文本还是二进制？
> 6. 如何读取 Payload 的字符串内容？
> 7. Request/Response 的服务端返回类型？客户端用什么方法调用？
> 8. Fire-and-Forget 的服务端返回类型是什么？为什么是它？
> 9. fire-and-forget 保证送达吗？适合什么场景？
> 10. `dataPublisher` 是什么接口类型？它带来什么好处？
> 11. Request/Stream 的服务端返回类型？一个请求几个响应？
> 12. 客户端接收流时用 `block()` 会怎样？正确做法？
> 13. 四种模型的返回类型速记法是什么？
> 14. RSocket 在应用层提供了什么 HTTP 没有的能力？
> 15. RSocket 能用于浏览器与前端通信吗？为什么？
> 16. 相比 gRPC，RSocket 的优劣？
> 17. 为什么拿到 `Mono`/`Flux` 后必须订阅才真正发请求？

## 相关笔记

- **RSocket**
- **响应式编程**
- **Reactor**
- [[Netty]]
- **背压**
- **多路复用**
- [[gRPC]]
- **WebSocket**
- **网络协议**
- [[微服务]]
- **Reactive Streams**
- [[TCP]]

