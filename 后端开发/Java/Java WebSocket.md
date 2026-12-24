---
title: Java WebSocket
source: "ecb1639a1b51b0b0.txt; 934ff171569a9ac4.txt; c08927e8b8c3312b.txt; d87c74b9e9330e3f.txt; 7ddf60c9779a6fcb.txt; 698c5e84ea5844e9.txt"
author: ""
tags:
  - 后端开发
  - Java
  - WebSocket
  - 网络通信
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 24628
---

# Java WebSocket

> [!abstract] 全文主线
> 本合集围绕 Java WebSocket 端点模型展开：从长轮询的成本与 WebSocket 全双工连接切入，依次梳理端点生命周期、文本/二进制消息、`Session` 与端点配置、高级编码解码，以及 URI 路径映射。复习时应把 `Endpoint`、`Session`、`MessageHandler`、`RemoteEndpoint`、`Encoder/Decoder` 和路径参数串成一条完整调用链。

> [!note] 六章覆盖范围
> 第 1 章基本原理；第 2 章生命周期；第 3 章消息通信基础；第 4 章配置与 `Session`；第 5 章高级消息处理；第 6 章路径映射。合集按 6 份语料逐章增量整理。

---

## 第1章 Java WebSocket 基本原理

> [!abstract] 本章主线
> 对比轮询、HTTP Keep-Alive 与 **WebSocket**，掌握注解式端点和编程式端点的最小组成、部署发现机制、HTTP Upgrade 握手及每连接一个端点实例的运行模型。

### 长轮询

- 需求是让服务器在用户没有持续交互时主动更新页面数据。
- 固定周期整页刷新会重复下载未变化数据；轮询还会反复建立请求上下文，网络延迟和服务器开销都高。
- 用 JavaScript 保持长生命周期 HTTP 连接虽减少部分重连，但客户端仍可能周期性重新打开连接，并不能消除“服务器没有新数据也要发起请求”的浪费。
- Comet、AJAX 封装了轮询/长连接技巧，却仍受两点约束：HTTP 对简单消息而言头部与上下文昂贵；是否有新数据都可能触发连接或请求。

> [!warning] 易错点
> HTTP Keep-Alive 只是复用底层连接，不等于服务器与客户端获得 WebSocket 式的双向消息通道；“连接保持”也不等于“无需轮询”。

### WebSocket 的引入

- 连接只在建立时交换较完整的上下文；连接建立后，双方以很少的标识信息发送消息。
- 服务端仅在有数据时推送，客户端也可随时发送；同一连接上的两个方向可以同时工作。
- 关键收益是将“每条消息都重新建立 HTTP 请求上下文”改为“一次握手、持续通信”。

### WebSocket 协议介绍

> [!note] 核心定义
> **WebSocket协议** 允许两个对等端在**单一 TCP 连接**上进行**全双工、消息化通信**。常见组合是浏览器与 Web 服务器，但协议并不限定端点类型。

| 方案 | 通信方向 | 连接/上下文成本 | 服务端主动推送 |
|---|---|---|---|
| 周期轮询 | 客户端发起 | 每轮都付出请求成本 | 否，只能等下次轮询 |
| HTTP 长连接/Comet | 主要由客户端维持请求 | 仍有 HTTP 语义与重连成本 | 可模拟 |
| WebSocket | 全双工 | 一次握手后复用 TCP | 是 |

### 1.1 创建第一个 WebSocket 应用

端点的最小目标是“收一条文本消息，再把它发回客户端”。Java WebSocket API 提供注解式和编程式两种组件模型。

#### 1.1.1 创建 WebSocket 端点

注解式 POJO 只需两个关键注解：

```java
@ServerEndpoint("/echo")
public class EchoServer {
    @OnMessage
    public String echo(String message) {
        return message;
    }
}
```

| 注解 | 位置 | 作用 | 必要参数 |
|---|---|---|---|
| `@ServerEndpoint` | 类 | 将普通 POJO 声明为服务器端点 | 相对 URI，例如 `/echo` |
| `@OnMessage` | 方法 | 将方法注册为入站消息处理器 | 原文未给出额外参数 |

- `/echo` 相对于 Web 应用上下文根解析。
- `@OnMessage` 方法由容器在文本消息到达时调用。

> [!warning] 语料完整性
> 原文只描述了 Echo 示例，实际代码块未被抽取；上面的代码仅按原文明确给出的类名、注解和回显行为重建最小形态，不代表原文逐字代码。

#### 1.1.2 部署端点

1. 编译 `EchoServer` 并打入 WAR。
2. Web 容器扫描 WAR 中的 WebSocket 端点。
3. 容器完成注册、路径绑定和端点部署。
4. 客户端随后可通过应用上下文根下的 `/echo` 建立连接。

> [!note] 部署约定
> 没有自定义 `ServerApplicationConfig` 时，容器自动部署扫描到的全部注解式端点。

#### 1.1.3 创建 WebSocket 客户端

原文标题误写为 **`1.1,3`**，此处按编号语义记为 `1.1.3`。客户端示例流程为：

1. 用户点击按钮。
2. 客户端连接 `EchoServer`。
3. 发送消息并显示回显结果。
4. 主动断开连接。

> [!warning] 语料缺失
> 本节没有抽取出 HTML/JavaScript 客户端代码，无法核对浏览器端构造函数、事件回调和具体 URL，故不补造。

### 1.2 WebSocket 端点

- 部署时，容器扫描 WAR，发现 `@ServerEndpoint` 标注类并注册相对 URI。
- 客户端请求 URI 与 `/echo` 匹配时，容器为该连接创建一个 `EchoServer` 实例。
- 每个新客户端连接对应一个新的端点实例；实例为后续该连接上的对话服务。
- 端点是 Java WebSocket API 的组件中心，应用至少有一个端点参与。
- 两种定义方式：
  - 注解式：POJO + `@ServerEndpoint`、`@OnMessage`。
  - 编程式：继承抽象类 `Endpoint`。

| 维度 | 注解式端点 | 编程式端点 |
|---|---|---|
| 类型约束 | 普通 POJO | `extends Endpoint` |
| 打开回调 | 注解驱动（后续章节展开） | 实现 `onOpen()` |
| 消息处理 | 容器生成并管理 `MessageHandler` | 代码显式创建并注册 `MessageHandler` |
| 部署路径 | `@ServerEndpoint("/path")` | `ServerEndpointConfig` 指定 |

### 1.3 编程式端点

继承 `Endpoint` 后必须实现 `onOpen()`。连接建立时，容器把代表连接的 `Session` 与端点配置 `EndpointConfig` 传入；实现通常在这里注册消息处理器。

```java
public class ProgrammaticEchoServer extends Endpoint {
    @Override
    public void onOpen(Session session, EndpointConfig config) {
        session.addMessageHandler(new MessageHandler.Whole<String>() {
            @Override
            public void onMessage(String text) {
                try {
                    session.getBasicRemote().sendText(text);
                } catch (IOException e) {
                    // 原文仅说明 sendText 会抛出底层连接异常，未给出处理代码
                }
            }
        });
    }
}
```

> [!warning] 语料完整性
> 原文没有抽取出完整实现代码；此代码按文中明确列出的 API 调用关系重建，用于表达 `onOpen → addMessageHandler → getBasicRemote → sendText`，异常处理细节以实际 API 版本为准。

#### 1.3.1 Java WebSocket API 基础对象

| 对象/API | 精确职责 |
|---|---|
| `Session` | 当前已打开 WebSocket 连接的视图；每个客户端连接有唯一实例 |
| `Session.getBasicRemote()` | 取得对端的同步发送入口 |
| `RemoteEndpoint` | 对话另一端的抽象，可把消息发回客户端 |
| `RemoteEndpoint.Basic` | 同步发送消息，例如 `sendText()` |
| `RemoteEndpoint.Async` | 异步发送消息 |
| `EndpointConfig` | 容器用于配置端点的信息 |
| `MessageHandler` | 编程式端点注册入站消息兴趣的接口 |
| `MessageHandler.Whole<String>` | 整体接收文本消息，要求实现 `onMessage(String text)` |
| `Session.addMessageHandler(...)` | 把处理器挂到当前连接 |

`onOpen()` 的操作链：

1. 创建 `MessageHandler` 实现。
2. 选择文本/二进制消息及整体/分片处理方式。
3. 调用 `Session.addMessageHandler()` 注册。
4. 消息到达时，容器回调 `onMessage()`。
5. 通过 `RemoteEndpoint.Basic.sendText()` 同步回发；底层连接失败时抛出异常。

**部署编程式端点：**实现 `ServerApplicationConfig` 的两个筛选方法。

- 注解式筛选方法接收扫描到的全部 `@ServerEndpoint` 类集合，返回真正要部署的子集。
- 编程式筛选方法接收所有 `Endpoint` 子类集合，返回 `ServerEndpointConfig` 集合。
- 每个 `ServerEndpointConfig` 绑定“端点实现类 + 部署路径”。

```java
ServerEndpointConfig config = ServerEndpointConfig.Builder
        .create(ProgrammaticEchoServer.class, "/echo")
        .build();
```

> [!warning] 原文笔误
> 原文出现 `ServcrEndpoint`、`GetEndpointConfigurations()`、`RemoteEndpont,Basic` 等拼写；应结合 Java WebSocket API 识别为 `ServerEndpoint`、端点配置筛选方法和 `RemoteEndpoint.Basic`，不要直接复制错误标识符。

### 1.4 深入 Echo 示例

#### 1.4.1 部署阶段

- WAR 不含 `ServerApplicationConfig`：自动部署全部注解式端点。
- WAR 含其实现：容器只实例化该配置类一次，并查询方法决定要部署的注解式和编程式端点集合。
- 确定候选集合后，容器继续做配置/编程错误检查；通常只部署完整通过检查的应用。
- 错误发现和报告时机依具体 WebSocket 实现的架构而异。

#### 1.4.2 接收第一个连接

1. 客户端发起 HTTP Upgrade 握手。
2. 服务器确认目标 URI 已注册端点。
3. 服务端返回 Upgrade 响应，并给出安全标识供客户端校验响应与请求匹配。
4. 双方协商子协议，例如 `chat`。
5. 双方可协商扩展；原文示例列出 `compress`（压缩）与 `mux`（多路复用）。
6. 握手成功后，为该客户端创建端点实例并进入持续消息通信。

| 握手信息 | 用途 |
|---|---|
| `Upgrade` | 表示服务器同意把 HTTP 连接升级为 WebSocket |
| 安全标识响应 | 让客户端验证响应对应自己发出的握手请求 |
| 子协议 `chat` | 从客户端候选协议中选择应用层协议 |
| 扩展 `compress` / `mux` | 协商压缩、多路复用能力 |

> [!warning] 版本边界
> 原文只描述了报头含义，没有给出完整请求/响应报文；同时 `mux` 属于语料中的示例扩展，不能据此假定当前部署容器一定支持。

#### 1.4.3 WebSocket 消息通信

- WebSocket 在 TCP 上定义最小化帧协议。
- 不同帧表达打开、关闭等生命周期事件，以及文本、二进制消息传输。
- 两个独立客户端会得到两个端点实例，各自关联独立的 `Session` 和 `RemoteEndpoint`。
- 注解式端点中，容器生成并管理底层 `MessageHandler`；开发者只声明回调，无需创建、注册或持有处理器对象。

> [!note] 记忆锚点
> 编程式模型显式组装 `Endpoint + Session + MessageHandler + RemoteEndpoint`；注解式模型把处理器注册细节交给容器，但每连接端点实例、独立 Session 的核心语义不变。

## 第2章 Java WebSocket 生命周期

> [!abstract] 本章主线
> 协议层用控制帧和数据帧维持长生命周期连接；API 层把运行过程抽象成 `open → message/error → close`。注解式端点用 `@OnOpen`、`@OnMessage`、`@OnError`、`@OnClose` 声明回调，编程式端点则在 `Endpoint.onOpen()` 中注册 `MessageHandler`。

### 2.1 WebSocket 协议

WebSocket 不再采用短暂的 HTTP 请求/响应生命周期，而是在客户端与服务器之间建立长时间存活的专用 TCP 连接。连接建立后，协议以帧描述传输目的。

| 帧大类 | 具体类型 | 用途 |
|---|---|---|
| 控制帧 | Close | 通知对端发送者准备关闭连接 |
| 控制帧 | Ping / Pong | 连接健康性检测 |
| 数据帧 | Text | 携带文本应用数据 |
| 数据帧 | Binary | 携带二进制数据，例如图像 |
| 数据帧 | partial frame | 一个完整消息的片段，可组成分片序列 |

- 分片适合发送特别大的消息，或消息仍在生成、无法一次准备完成的场景。
- 原文强调协议**不规定 WebSocket 消息大小**；实际可处理上限由实现、配置和资源共同决定。

> [!warning] 易错点
> “协议不定义消息大小”不等于实现可无限接收。端点可能因入站消息超过实现能力而触发错误，应用仍需配置并约束消息上限。

### 2.2 Java WebSocket 生命周期

1. **打开通知**：连接建立，且先于其他端点事件。
2. **消息交换**：双方收到打开通知后，可按应用协议决定发送数量、时机、顺序和内容。
3. **错误处理**：端点业务处理或 WebSocket 实现都可能报错。
4. **关闭协商**：任意一端都可发起关闭，WebSocket 实现通知对端连接即将结束。

| 错误结果 | 连接状态 | 应用能力 |
|---|---|---|
| 致命错误 | 连接关闭 | 不能继续传递消息 |
| 非致命错误 | 可保持连接 | 端点自行决定是否继续收发 |

> [!note] 生命周期边界
> 有效消息事件只能发生在打开事件之后、关闭事件之前；关闭可以由任意一端主动发起。

### 2.3 Java WebSocket API 中的 WebSocket 生命周期

四类事件及其时序：

```text
建立连接
  → open（必须最先）
  → message（0..n 次）/ error（0..n 次，可能致命）
  → close（连接进入关闭过程）
```

| 事件 | 触发条件 | 允许阶段 |
|---|---|---|
| 打开 | 新连接建立 | 任何其他事件之前 |
| 消息 | 收到对端消息 | open 之后、close 之前 |
| 错误 | 连接、实现或端点处理出错 | 对话期间 |
| 关闭 | 任意一端发起关闭 | 生命周期末尾 |

#### 2.3.1 注解式端点事件处理

- 服务器端类：`@ServerEndpoint`。
- 客户端类：`@ClientEndpoint`。
- 方法级生命周期注解：`@OnOpen`、`@OnMessage`、`@OnError`、`@OnClose`。

> [!warning] 原文笔误
> 语料将 `@OnOpen` 写成 `@0n0pen`（数字 0），并有 `@OnMeSsage` 等大小写错误；Java 标识符区分大小写，正确拼写必须使用上表形式。

#### @OnOpen

`@OnOpen` 标注一个 `public void` 方法。可选参数可以任意排列：

- 一个 `Session`：已建立连接的会话。
- 一个 `EndpointConfig`：端点配置。
- 任意数量由 `@PathParam` 标注的 `String`：握手 URI 匹配得到的路径参数。

```java
@OnOpen
public void onOpen(Session session,
                   EndpointConfig config,
                   @PathParam("room") String room) {
    // 初始化本次会话所需资源
}
```

适合在打开阶段准备会话资源，例如建立后续消息处理要用的数据库连接或初始化上下文。

> [!warning] 资源管理
> 打开数据库连接属于昂贵操作；若在 `@OnOpen` 获取，必须在 `@OnClose` 对称释放，并考虑 `@OnError` 后连接是否仍会进入关闭回调。

#### @OnMessage

回调可按需接收 `Session`、`EndpointConfig`、路径参数和消息体，参数顺序可任意排列。消息体映射如下：

| 消息形态 | 整体接收参数 | 流式/分片选择 |
|---|---|---|
| 文本 | `String` | `Reader`，或消息片段参数对 |
| 二进制 | `ByteBuffer` / `byte[]` | `InputStream`，或消息片段参数对 |
| Pong | `PongMessage` | 原文未给出分片形式 |

- 分片时需用一对参数表达“片段内容 + 是否最后一片”；具体拆分粒度由 WebSocket 实现决定。
- `@OnMessage` 方法若有返回值，容器会立即把返回值作为响应消息发给刚刚那条消息的发送者，适合显式确认。

```java
@OnMessage
public String onText(String message, Session session) {
    return "ACK:" + message;
}
```

> [!warning] 原文笔误与缺失
> 原文把 `java.io.InputStream` 抽取成 `javaJo.InputStream`；分片处理所需参数类型未完整给出，因此这里只保留“片段内容 + 完成标志”的语义，不伪造签名。

#### @OnError

错误回调可接收：

- `Throwable`：错误对象。
- `Session`：发生错误的会话。
- 与握手 URI 关联的 `@PathParam` 参数。

```java
@OnError
public void onError(Session session, Throwable error) {
    // 记录错误并判断是否关闭会话
}
```

原文归纳三类错误：

| 来源 | 原文给出的类型/例子 |
|---|---|
| WebSocket 实现 | 非正常入站消息；原文称此类为 `SessionException` |
| 消息对象解码 | `DecodeException` |
| 端点代码 | 其他生命周期方法抛出的运行时异常 |

> [!warning] 版本核对
> `SessionException` 是原文使用的名称，语料未给出包名和 API 版本；实现时应以项目实际采用的 Java WebSocket API/Jakarta WebSocket 版本为准，不能仅凭该名称导入类型。

不声明 `@OnError` 也能部署，但错误发现与记录将依赖容器实现；生产端点宜显式记录异常、会话标识与关闭原因。

#### @OnClose

关闭回调用于释放连接期间持有的数据库连接、流和其他昂贵资源。可选参数可任意排列：

- `Session`（原文将其描述为“关闭信息”的一部分）。
- `CloseReason`：连接关闭原因。
- 任意握手路径参数。

```java
@OnClose
public void onClose(Session session, CloseReason reason) {
    // 与 @OnOpen 中的资源初始化对称
}
```

> [!note] `CloseReason`
> 它把关闭原因带入应用层，便于区分正常结束与异常断开；原文未列出具体 close code，故不扩写枚举值。

##### 2.3.3 编程式端点生命周期

> [!warning] 编号缺口
> 语料从 `2.3.1` 直接跳到 `2.3.3`，没有提供 `2.3.2` 标题或正文。此处保留原编号，不臆造缺失小节。

###### 生命周期事件

编程式端点通常只需通过覆盖 `Endpoint.onOpen(Session, EndpointConfig)` 直接处理打开事件；其余工作通过会话上的处理器与连接状态完成。

###### 处理消息

- 文本整体消息：实现 `MessageHandler.Whole<String>`。
- 二进制整体消息：实现 `MessageHandler.Whole<ByteBuffer>`。
- 在第一条消息抵达前调用 `Session.addMessageHandler()`；最稳妥的注册点是 `onOpen()`。
- 每个新客户端连接都会实例化一个新端点对象，因此可以把该连接的 `Session` 保存为实例变量。

```java
@Override
public void onOpen(Session session, EndpointConfig config) {
    this.session = session;
    session.addMessageHandler(
        (MessageHandler.Whole<String>) this::handleText
    );
}
```

> [!note] 端点实例串行调用保证
> 原文明确：同一个端点实例不会同时被 WebSocket 实现的多个线程调用；同一客户端连续发送多条消息时，容器逐条调用该端点实例。因此无需为“端点实例本身的并发调用”加锁，但共享到多个端点实例的静态对象、单例服务或外部资源仍不在此保证内。

## 第3章 消息通信基础

> [!abstract] 本章主线
> 发送端统一经 `RemoteEndpoint.Basic/Async` 输出文本、二进制、Ping/Pong 或 Java 对象；接收端由 `@OnMessage` 或 `MessageHandler` 按本地消息类型分派。自定义对象依赖 `Encoder/Decoder`，且端点与编解码器均按连接隔离。

### 3.1 消息通信概述

#### 3.1.1 发送消息

无论注解式还是编程式端点，发送 API 相同：从 `Session` 取得 `RemoteEndpoint.Basic` 或 `RemoteEndpoint.Async`。

```java
RemoteEndpoint.Basic basic = session.getBasicRemote();
RemoteEndpoint.Async async = session.getAsyncRemote();
```

**Ping/Pong：**可用往返耗时评估连接效率。规范允许 Ping/Pong 各携带最多 **125 字节**二进制数据；传入的 `ByteBuffer` 超过 125 字节时抛出 `IllegalArgumentException`。

> [!warning] 原文笔误
> 语料将 `ByteBuffer`、`IllegalArgumentException` 分别写成 `ByteButYer`、`IllcgalArgumentException`，并多次把成员访问点写成逗号；此处已显式纠正。

##### 1. 发送字符串消息

`RemoteEndpoint.Basic` 的文本发送路径：

| 方式 | 典型 API | 完成边界 | 适用场景 |
|---|---|---|---|
| 整体发送 | `sendText(String)` | 方法发送一条完整消息 | 普通短文本 |
| Writer | `getSendWriter()` | 写完并关闭 `Writer` | 流式生成字符 |
| 分片发送 | `sendText(String, boolean isLast)` | 最后一片 `isLast=true` | 大消息、边生成边发送 |

```java
RemoteEndpoint.Basic remote = session.getBasicRemote();
remote.sendText("whole message");
remote.sendText("part-1", false);
remote.sendText("part-2", true);
```

分片允许实现无需等待完整消息准备完毕即可开始传输，从而降低大消息首包延迟。

> [!warning] 语料完整性
> 原文称 Basic API 有三种字符串发送方法，但具体方法签名未被抽取；表中的 API 名称按 Java WebSocket 标准接口补全，项目中仍应以所用 `javax.websocket`/`jakarta.websocket` 版本为准。

##### 2. 发送二进制消息

- 二进制整体发送使用 `ByteBuffer`。
- 流式发送可通过 `java.io.OutputStream`；**关闭输出流**才表示消息写完并触发发送。
- 分片大小由实现、实现配置和本地网络条件影响：有的实现拆成很多小片，有的拆成少量大片。
- 选择实现前应在真实消息规模与网络条件下做实验，比较吞吐、延迟与内存。

```java
try (OutputStream out = session.getBasicRemote().getSendStream()) {
    out.write(payload);
} // close 标记该消息结束并发送
```

> [!warning] 完成语义
> 获取 `OutputStream` 不等于已经发送完整消息；未关闭流会使实现无法确认消息结束。

##### 3. 发送 Java 对象消息

`RemoteEndpoint.Basic.sendObject(Object)` 的转换规则：

| 入参 | 转换方式 | 实际线上消息 |
|---|---|---|
| Java 基本类型或装箱类型 | 标准字符串转换（原文称调用 `toString()`） | 文本 |
| 自定义对象 `T` + `Encoder.Text<T>` | 调用 `encode(T)` | `encode()` 返回的字符串 |
| 自定义对象 `T` + `Encoder.Binary<T>` | 编码成二进制 | 二进制消息 |
| `Encoder.TextStream<T>` | 写入字符流 | 文本流 |
| `Encoder.BinaryStream<T>` | 写入二进制流 | 二进制流 |

```java
public final class OrderEncoder implements Encoder.Text<Order> {
    @Override
    public String encode(Order order) throws EncodeException {
        return order.toWireText();
    }

    @Override public void init(EndpointConfig config) {}
    @Override public void destroy() {}
}

@ServerEndpoint(value = "/orders", encoders = OrderEncoder.class)
public class OrderEndpoint { }
```

- 每次发送 `T`，实现查找匹配编码器并调用 `encode()`。
- 编码失败抛出 `EncodeException`，并传播给 `sendObject()` 调用方。
- 注解式端点在类级注解的 `encoders` 属性声明编码器。
- 编程式端点构建 `EndpointConfig`/`ServerEndpointConfig` 时配置编码器类。

> [!note] 对象发送链
> `sendObject(T) → 查找 Encoder<T> → encode(T) → 文本/二进制帧 → 对端`。线上传输的不是 Java 对象本体，而是编码器产物。

#### 3.1.2 接收 WebSocket 消息

##### 1. 在注解式端点中接收 WebSocket 消息

最小参数映射：

```java
@OnMessage
public void onText(String text) { }

@OnMessage
public void onBinary(byte[] bytes) { }

@OnMessage
public void onPong(PongMessage pong) { }
```

- 文本最简单用 `String`。
- 二进制最简单用 `byte[]`，也可使用前章提到的 `ByteBuffer`/`InputStream`。
- Pong 用 `javax.websocket.PongMessage`。
- API **没有入站 Ping 回调**：实现必须尽快自动回复 Pong，且 Pong 携带与 Ping 相同的数据。
- 可声明分片回调以逐片接收消息。
- 自定义 Java 对象需部署 `Decoder`。

`Decoder.Text<T>` 的关键顺序：

```text
入站文本
  → willDecode(String) 判断格式是否值得尝试
  → false：跳过该解码器
  → true：decode(String) 转成 T
  → 成功：传给 @OnMessage(T)
  → 失败：DecodeException 交给端点错误处理方法，原消息不再投递
```

| Decoder 子类型 | 输入形态 | 输出 |
|---|---|---|
| `Decoder.Text<T>` | 完整文本 | `T` |
| `Decoder.Binary<T>` | 完整二进制 | `T` |
| `Decoder.TextStream<T>` | 字符流 | `T` |
| `Decoder.BinaryStream<T>` | 二进制流 | `T` |

```java
public final class OrderDecoder implements Decoder.Text<Order> {
    @Override
    public boolean willDecode(String text) {
        return text != null && text.startsWith("ORDER|");
    }

    @Override
    public Order decode(String text) throws DecodeException {
        return Order.fromWireText(text);
    }

    @Override public void init(EndpointConfig config) {}
    @Override public void destroy() {}
}
```

> [!note] `willDecode()` 的价值
> 它先于 `decode()` 执行，可在格式明显不合法时拒绝尝试，避免把本不属于该类型的文本送进转换逻辑。

`@OnMessage` 的返回类型决定立即响应的消息类型：

| 返回类型 | 回复消息 |
|---|---|
| `String` | 文本 |
| `byte[]` / `ByteBuffer` | 二进制 |
| 自定义对象 | 依赖已部署的匹配 Encoder |

###### 多个消息处理方法

每个注解式端点对每种**本地 WebSocket 消息类型**最多只能有一个处理方法：文本、二进制、Pong 各一个。

错误示意：一个方法接收 `String`，另一个接收 `Orange`，而 `OrangeDecoder` 实现 `Decoder.Text<Orange>` 或 `Decoder.TextStream<Orange>`；两者最终都消费文本消息，容器无法唯一分派。

> [!warning] 分派规则
> 限制依据是编码前的本地类型，不是 Java 参数类数量。多个不同 Java 对象类型只要都由文本 Decoder 产生，仍会争用唯一的文本消息槽位。

##### 2. 在编程式端点中接收 WebSocket 消息

1. 在 `onOpen()` 取得当前 `Session`。
2. 创建 `MessageHandler.Whole<T>` 或分片处理器。
3. 调用 `session.addMessageHandler(handler)`。
4. 若要接收 Java 对象，先在部署配置中注册对应 `Decoder`。
5. 生命周期其他时点可交换处理器，但在 `onOpen()` 注册最能避免漏掉首条消息。

每个 `Session`、每种本地消息类型只允许一个 `MessageHandler`；重复注册会抛出 `java.lang.IllegalStateException`。

> [!warning] 原文笔误
> 语料将 `MessageHandler`、`IllegalStateException` 写成 `MessageHandlerr`、`javaJangJllegalStateException`；正确类型如上。

### 3.3 消息通信和线程

> [!warning] 编号缺口
> 语料从 `3.1` 直接跳到 `3.3`，没有提供 `3.2` 标题或内容；保留原编号，不补造。

#### 3.3.1 WebSocket 端点线程和消息通信

Java WebSocket API 给端点三个关键保证：

1. 每个新客户端连接创建一个新的服务器端点实例。
2. 每个端点实例任意时刻最多由一个线程调用。
3. 分片消息按正确顺序交付，片段不会与其他消息交织。

因此，端点实例天然对应唯一 `Session`，形成清晰的单连接串行处理模型。

> [!warning] 保证的范围
> 串行保证针对“同一个端点实例”。多个客户端对应多个实例，它们仍可并行访问共享的 `static` 字段、数据库或单例 Bean；共享状态仍需并发控制。

#### 3.3.2 线程与编码器和解码器的生命周期

- 每个 WebSocket 连接创建独立的 Encoder/Decoder 实例。
- 同一编解码器实例的 `encode()`/`decode()` 同时最多由一个线程访问，无需为该实例自身的并发调用加锁。
- 连接建立后，第一条需要该编解码器处理的消息到达时调用 `init()`。
- 连接关闭时调用 `destroy()`。

```text
建立连接 → 首次需要编解码 → init(config)
         → 多次 encode/decode（串行）
关闭连接 → destroy()
```

> [!note] 生命周期对齐
> 端点、Session、Encoder、Decoder 都围绕一条连接隔离。可把连接级资源放入实例字段，但必须在关闭/`destroy()` 阶段释放。

## 第4章 配置与 Session

> [!abstract] 本章主线
> `EndpointConfig` 表示端点全部连接共享的配置与公共状态，`Session` 表示单条连接的状态。两者共同解决聊天场景中的“全局聊天室数据”和“单用户会话数据”，并承载编码器、解码器、子协议、扩展、握手与连接管理。

### 4.1 Session 状态和逻辑端点状态

状态应按作用域放置：

| 状态范围 | 存储位置 | 示例 | 并发特征 |
|---|---|---|---|
| 单连接 | `Session.getUserProperties()` 或端点实例字段 | 用户名、当前房间 | 每连接隔离 |
| 全端点共享 | `EndpointConfig.getUserProperties()` | 已登录用户列表 | 多个端点实例共享，需并发安全 |
| 复杂共享逻辑 | 自定义 `ServerEndpointConfig.Configurator` 字段/服务 | 聊天记录 `Transcript` | 配置器可能服务多个连接，需并发安全 |

> [!warning] 状态边界
> 每连接一个端点实例并不保证共享对象安全。放入 `ServerEndpointConfig` 或自定义 Configurator 的集合会被多个连接访问，应选线程安全容器或显式同步。

### 4.2 Chat 示例

多人聊天消息链：

```text
客户端输入消息
  → ChatServer 接收
  → 将“用户名 + 消息”写入共享 Transcript
  → 广播聊天记录更新
  → 所有已连接客户端刷新显示
```

- `Session` 可作为 `@OnOpen`、`@OnMessage`、`@OnError`、`@OnClose` 的可选参数。
- Chat 逻辑拆成多个方法时，可在 `@OnOpen` 标注的 `startChatChannel()` 中把 `Session` 保存为端点实例字段。
- 用户名属于单连接状态，放入该 `Session` 的用户属性 Map。
- 已登录用户列表属于共享状态，放入 `ServerEndpointConfig` 的用户属性 Map。
- 聊天记录由 `Transcript` 表示，保存在 `ChatServerConfigurator` 中。
- `ChatServerConfigurator` 还拦截打开握手的 HTTP 请求/响应，以记录 Header。

```java
@OnOpen
public void startChatChannel(Session session, EndpointConfig config) {
    this.session = session;
    session.getUserProperties().put("username", resolveUsername(session));

    Map<String, Object> shared = config.getUserProperties();
    // 从共享 Map 取得已登录用户列表
}
```

| 共享方案 | 优点 | 适用对象 |
|---|---|---|
| `EndpointConfig.getUserProperties()` | 轻量，不必新建类 | 单一、稳定、只需存取的对象 |
| 扩展 `ServerEndpointConfig.Configurator` | 可封装计算，类型更安全，可拦截握手 | 复杂状态和业务规则 |

> [!warning] 原文笔误
> 语料中的 `@0n0pen`、`@OnCIose`、`ScrverEndpointConfig`、`ServletEndpointConfig.Configurator` 应分别理解为 `@OnOpen`、`@OnClose`、`ServerEndpointConfig`、`ServerEndpointConfig.Configurator`。

### 4.3 配置端点：ClientEndpointConfig 和 ServerEndpointConfig

#### 4.3.1 提供和访问端点配置信息

| 端点 | 配置类型 | 注解式来源 | 编程式构建/部署 |
|---|---|---|---|
| 客户端 | `ClientEndpointConfig` | `@ClientEndpoint` 属性 | `ClientEndpointConfig.Builder`，传给 `WebSocketContainer.connectToServer()` |
| 服务端 | `ServerEndpointConfig` | `@ServerEndpoint` 属性 | `ServerEndpointConfig.Builder`，由 `ServerApplicationConfig` 返回 |

- 容器根据类级注解创建对应配置实例。
- 配置用于部署，也可作为生命周期方法的可选参数。
- 原文明确：端点部署后，所有端点实例共享一个保存配置信息的 `EndpointConfig` 实例。

> [!note] 作用域对照
> `EndpointConfig` 是“逻辑端点级”，`Session` 是“连接级”，服务器端点对象默认也是“连接级”。

#### 4.3.2 配置选项介绍

所有端点配置共有：

| API | 返回内容 |
|---|---|
| `EndpointConfig.getEncoders()` | 编码器类列表 |
| `EndpointConfig.getDecoders()` | 解码器类列表 |
| `EndpointConfig.getUserProperties()` | 开发者自定义属性 `Map<String,Object>` |

**编码器选择：**从列表头部开始，选择第一个能编码待发送对象的 Encoder。若 `Banana` 同时有 `Encoder.Text<Banana>` 和 `Encoder.Binary<Banana>`，最终发送文本还是二进制取决于两者在列表中的顺序。

**解码器选择：**先按本地消息类型（文本/二进制）筛选，再从列表中取第一个 `willDecode()` 返回 `true` 的 Decoder。

> [!warning] 顺序即行为
> 编解码器列表不是无序注册表。多个候选匹配同一 Java 类型或同一本地消息类型时，顺序会直接改变线上编码格式或接收类型。

#### 4.3.3 WebSocket 子协议和 WebSocket 扩展

| 概念 | 标识/作用 | 协商位置 |
|---|---|---|
| **WebSocket子协议** | 字符串名称，定义应用消息格式或编排 | 打开握手 |
| **WebSocket扩展** | 改变或补充数据帧处理，可服务路由、压缩等 | 打开握手 |
| `DEFLATE` | 压缩消息，提高传输效率 | 扩展协商 |
| `MUX` | 原文描述为多个逻辑连接复用一个物理 TCP 连接 | 扩展协商 |

原文提示可查询 IANA 的 WebSocket 子协议注册表；自定义名称不应与已注册名称冲突。

> [!warning] 支持性
> 文档提到 `DEFLATE` 和 `MUX` 只是候选扩展示例；是否可用取决于客户端、服务端和实现共同支持，不能仅配置名称就假定生效。

##### 1. 纯客户端配置属性

| API | 内容 |
|---|---|
| `ClientEndpointConfig.getPreferredSubprotocols()` | 按偏好排列的子协议名称 |
| `ClientEndpointConfig.getExtensions()` | 请求的扩展列表 |
| `ClientEndpointConfig.getConfigurator()` | `ClientEndpointConfig.Configurator` |

客户端 Configurator 可拦截握手：

```java
public class AuthConfigurator extends ClientEndpointConfig.Configurator {
    @Override
    public void beforeRequest(Map<String, List<String>> headers) {
        headers.put("Authorization", List.of("..."));
    }

    @Override
    public void afterResponse(HandshakeResponse response) {
        List<String> cookies = response.getHeaders().get("Set-Cookie");
    }
}
```

- `beforeRequest(...)`：握手请求即将发出时修改 Header，可插入 Cookie 或认证信息。
- `afterResponse(...)`：收到握手响应后检查 Header，可读取 Cookie 或认证要求。
- 未显式提供时，WebSocket 实现使用默认 Configurator。
- 同一个 Configurator 可配置多个客户端端点，让它们共享服务或资源。

> [!warning] 语料完整性
> 原文描述了两个回调但方法签名未抽取；上例按标准 API 名称补全。共享同一 Configurator 中的数据库连接时，必须自行处理并发与生命周期。

##### 2. 纯服务器端配置属性

| API | 内容/排序 |
|---|---|
| `ServerEndpointConfig.getPath()` | 相对 Web 应用上下文根的端点路径 |
| `getEndpointClass()` | 端点实现类 |
| `getSubprotocols()` | 支持的子协议，优先级从高到低 |
| `getExtensions()` | 支持的扩展，优先级从高到低 |
| `getConfigurator()` | `ServerEndpointConfig.Configurator` |

服务器 Configurator 的四个关键定制点：

| 方法 | 何时调用 | 默认/用途 |
|---|---|---|
| `getNegotiatedSubprotocol(...)` | 握手选择子协议 | 从客户端列表中选第一个服务器也支持的协议 |
| `getNegotiatedExtensions(...)` | 握手选择扩展 | 从已安装扩展与客户端请求扩展的交集选择，尊重请求顺序 |
| `getEndpointInstance(Class<T>)` | 创建端点对象 | 默认每连接返回一个新实例；可重写控制实例数量 |
| `modifyHandshake(...)` | 协议/扩展协商后、响应发出前 | 完整读取请求并修改响应 Header |

调用关系：

```text
握手请求
  → getNegotiatedSubprotocol()
  → getNegotiatedExtensions()
  → 生成握手响应头
  → modifyHandshake()
  → 返回响应
```

> [!warning] 单例端点
> 重写 `getEndpointInstance()` 让一个端点实例服务全部连接，会打破默认“每连接一实例”带来的串行访问假设；此时必须处理多线程并发和 Session 隔离。

### 4.4 WebSocket Session

`EndpointConfig` 表示全部连接共享的配置/规则；`Session` 表示单个连接的公共状态。连接成功时创建 Session，并可通过 `getId()` 获取唯一标识。

> [!warning] 原文笔误
> 原文写 `getID()`；标准 Java 方法命名为 `getId()`。语料在生命周期说明处截断，未提供完整销毁描述。

#### 1. 管理 MessageHandler

编程式端点通过三个 Session 方法管理处理器：

| API | 作用 |
|---|---|
| `addMessageHandler(...)` | 添加处理器 |
| `getMessageHandlers()` | 读取当前处理器集合 |
| `removeMessageHandler(...)` | 删除处理器 |

通常在 `onOpen()` 添加后保持不变；若客户端需求变化，也可在 Session 生命周期中动态替换，但仍必须遵守每种本地消息类型最多一个处理器的限制。

#### 2. 获取 RemoteEndpoint

```java
RemoteEndpoint.Basic basic = session.getBasicRemote();
RemoteEndpoint.Async async = session.getAsyncRemote();
```

- `Basic`：同步发送。
- `Async`：异步发送。
- 二者都代表当前连接的远端，不能拿一个 Session 的 RemoteEndpoint 代替另一个连接发送。

#### 3. 连接属性

Session 保存描述底层连接的属性，其中一部分创建后不可变，另一部分可调整。

> [!warning] 语料缺失
> 本节只保留了上述概述，没有抽取出具体属性名、getter/setter 或默认值；不凭 API 常识补造清单。

#### 4. 路径属性

服务器端点可映射固定 URI 或 URI 模板。示例：

```text
端点模板：/travel/{mode}/{level}
请求 URI：/travel/air/gold
路径参数：mode=air, level=gold
查询字符串：空
请求参数：空
```

若 URI 后包含 `?x=...&y=...`，查询字符串/请求参数才有值；路径参数来自模板中的可变段，不要把二者混淆。

#### 5. Session 管理

| API | 作用 |
|---|---|
| `isOpen()` | 判断 Session 是否仍代表打开连接 |
| `getOpenSessions()` | 列出当前端点的所有打开连接，可用于广播 |
| `close()` | 无附加描述地关闭连接 |
| `close(CloseReason)` | 带关闭原因关闭，并把原因传给对端 |

> [!note] 关闭建议
> 优先传入 `CloseReason`，让对端和本端日志都能区分正常结束、协议错误等原因；原文未列出具体关闭码。

#### 6. 关闭连接

在 `@OnClose` 方法中、Session 变得不可访问前完成清理：

1. 从 `Session.getUserProperties()` 取出连接级应用对象。
2. 读取必要的 Session ID、超时间隔等诊断属性。
3. 释放资源并清除 Session 中保存的状态。
4. 记录 `CloseReason`，不要在关闭后继续调用发送 API。

> [!warning] 清理时机
> 不要把连接级资源的清理拖到 Session 已失效之后；关闭回调是读取会话属性并对称释放 `@OnOpen` 资源的最后稳定时点。

## 第5章 高级消息处理

> [!abstract] 本章主线
> 用 Ping/Pong 检测连接，用 `RemoteEndpoint.Async` 避免发送线程等待，用批处理提高突发吞吐，并通过 Session 缓冲上限防止大消息耗尽内存。异步“发送完成”与业务“对端收到”不是同一保证，可靠交付需应用层 ACK。

### 5.1 检查连接：Ping 和 Pong

Ping/Pong 有三种用途：

1. 临时判断连接是否仍实际可用。
2. 在长时间无业务消息时保持连接活跃，避免空闲超时关闭。
3. 测量 Ping 发出到 Pong 到达的耗时，评估连接健康。

```java
ByteBuffer probe = ByteBuffer.wrap(new byte[] {1, 2, 3});
session.getBasicRemote().sendPing(probe);
```

- Ping 和 Pong 负载都不得超过 **125 字节**。
- 响应某个 Ping 的 Pong 必须带回**完全相同**的二进制数据，应用可据此把响应与探测请求关联。
- 发送经 `RemoteEndpoint.sendPing()`/`sendPong()`。
- 注解式端点用 `@OnMessage` + `PongMessage` 接收 Pong。
- 编程式端点注册 `MessageHandler.Whole<PongMessage>` 到 Session。

```java
session.addMessageHandler(
    (MessageHandler.Whole<PongMessage>) pong -> {
        ByteBuffer echoed = pong.getApplicationData();
        // 与发出时间/探测标识关联，计算 RTT
    }
);
```

> [!warning] 易错点
> API 不暴露入站 Ping 回调，容器负责尽快自动回复；应用监听的是 Pong。Ping/Pong 只能证明协议层探测有响应，不能代替业务请求的处理成功确认。

### 5.2 异步发送 WebSocket 消息

`RemoteEndpoint.Async` 在消息完全传输前返回，提供两种完成通知模型：`Future<Void>` 和 `SendHandler`。

#### 5.2.1 通过 Future 发送 WebSocket 消息

```java
Future<Void> future = session.getAsyncRemote().sendText("payload");
if (!future.isDone()) {
    // 可继续其他工作
}
future.get(); // 阻塞到发送完成；失败时抛 ExecutionException
```

| API | 语义 |
|---|---|
| `Future.isDone()` | 发送任务是否完成 |
| `Future.cancel(...)` | 尚未完成时尝试取消 |
| `Future.get()` | 阻塞等待；失败时抛 `ExecutionException` |

Future 方式有三类发送入口：

- `sendText(String)`：文本。
- `sendBinary(ByteBuffer)`：二进制。
- `sendObject(Object)`：自定义对象，要求配置 Encoder。

对象编码和传输在 API 返回之后执行；Encoder 抛出的异常最终由 `Future.get()` 以 `ExecutionException` 暴露。若调用方从不检查 Future，异步错误就可能被静默忽略。

> [!note] Ping/Pong 例外
> 原文说明没有专门的 Future 形式发送 Ping/Pong；其负载最大只有 125 字节，同步发送影响通常很小。

#### 5.2.2 通过 Handler 发送 WebSocket 消息

```java
session.getAsyncRemote().sendText("payload", result -> {
    if (result.isOK()) {
        // 传输成功
    } else {
        Throwable cause = result.getException();
    }
});
```

- 调用时传入消息与 `SendHandler`，方法立即返回。
- 发送完成后，容器调用 `SendHandler.onResult(SendResult)`。
- `SendResult.isOK()` 为 `true` 表示传输成功；为 `false` 时由 `getException()` 取得原因。
- 文本、二进制、自定义对象都有对应的 Handler 重载；自定义对象同样依赖 Encoder。

> [!warning] 原文笔误
> 语料将 `isOK()`/`SendResult` 写成 `isOk()`/`SendResuli`；使用时以实际 API 的方法名 `isOK()` 为准。

#### 5.2.3 何时通过 Future 发送以及何时通过 Handler 发送

| 模式 | 等待/通知线程 | 适合场景 |
|---|---|---|
| Future | 应用线程调用 `get()` 时承担等待；也可轮询 `isDone()` | 现有流程天然需要在后续步骤汇合结果 |
| Handler | WebSocket 实现调度线程回调结果 | 希望应用线程立即返回、事件驱动处理完成状态 |

> [!warning] 伪异步
> 调用 `sendText()` 后立刻执行 `future.get()` 会马上阻塞当前线程；虽然 API 是异步入口，整体控制流仍接近同步。

#### 5.2.4 异步发送超时

通过 `RemoteEndpoint.Async.setSendTimeout(long timeoutMillis)` 设置正数毫秒上限：

```java
session.getAsyncRemote().setSendTimeout(5_000L);
```

| 异步模式 | 超时呈现方式 |
|---|---|
| Handler | `SendResult` 携带 `TimeoutException`，`isOK()==false` |
| Future | `Future.get()` 抛 `ExecutionException`，其原因包装超时 |

> [!note] 配置语义
> 正值表示允许单次消息传输持续的最长时间。原文未说明 `0` 或负值的默认/无限语义，不能据此自行设定解释。

### 5.3 消息批处理

批处理让实现先在连接上收集若干输出消息，达到实现定义的临界条件后再统一写入底层连接，适合短时间大量发送。

```java
RemoteEndpoint.Basic remote = session.getBasicRemote();
remote.setBatchingAllowed(true);
remote.sendText("m1");
remote.sendText("m2");
remote.flushBatch();
```

- `setBatchingAllowed(true)` 启用批处理。
- `flushBatch()` 强制发送尚未下刷的批消息。
- 实现不支持批处理时，启用调用无效果，但应用仍正常运行。

异步批处理的“完成”有两种情况：

1. 当前消息只写入批缓冲且未触发下刷：写入批缓冲即算异步操作完成。
2. 当前消息触发整批下刷：整批（含最后一条）写到底层连接后才算完成。

> [!warning] 完成不等于上网
> `SendHandler` 回调或 `Future.get()` 返回，可能只表示消息进入批缓冲，并不一定已写到底层连接。需要立即发送时必须显式 `flushBatch()`。

### 5.4 缓冲、消息分片和数据帧

若端点选择整体接收，远端的一条消息可能以多个数据帧到达；实现必须缓存全部片段，等最后一片后重组并一次投递。大消息会扩张缓冲区。

**每连接的编程式缓冲上限：**

```java
session.setMaxTextMessageBufferSize(64 * 1024);
session.setMaxBinaryMessageBufferSize(1024 * 1024);
```

- 文本与二进制分别设置。
- 超过上限的入站消息不交付给消息处理器。
- 容器调用端点错误处理方法并关闭连接。
- 关闭码使用 `CloseReason.CloseCodes.TOO_BIG`。

**注解式消息上限：**可在 `@OnMessage` 上声明 `maxMessageSize`，限制传给该处理方法的消息大小。

```java
@OnMessage(maxMessageSize = 65_536)
public void onText(String text) { }
```

| 限制方式 | 粒度 |
|---|---|
| Session 的 text/binary buffer size | 单个连接，可分别控制文本与二进制 |
| `@OnMessage(maxMessageSize=...)` | 端点处理方法，对连接采用统一声明限制 |

> [!warning] 原文类型名
> 语料写 `CloseReason.CloseCode.TOO_BIG`；标准常量通常通过 `CloseReason.CloseCodes.TOO_BIG` 取得，应以项目 API 版本编译结果为准。

### 5.5 保证消息传递

底层发送没有报错，只说明本端发送流程成功，**不能保证接收应用已处理消息**。需要确定业务消息被接收时，应设计应用层回执：

```text
发送：MSG|messageId|payload
接收并处理成功：ACK|messageId
发送方：收到匹配 ACK 后才标记业务交付完成
```

`@OnMessage` 方法返回短字符串，可让容器立即发回确认：

```java
@OnMessage
public String receive(String message) {
    process(message);
    return "ACK";
}
```

> [!warning] ACK 边界
> 返回值只提供方便的响应机制；若要应对重复、超时、重连，应用协议还需消息 ID 和幂等处理。原文只明确提出“设计回执”，没有给出重试算法，故此处不扩写重试策略。

### 5.6 发送消息 API 总结

> [!warning] 语料缺失
> 原文仅保留本节标题，没有抽取出正文表格。以下仅汇总本章已明确出现的 API，不补造缺失条目。

| 能力 | 同步/控制 API | 异步 API |
|---|---|---|
| 文本 | `Basic.sendText(...)`、`getSendWriter()` | `Async.sendText(...): Future<Void>` / `sendText(..., SendHandler)` |
| 二进制 | `Basic.sendBinary(...)`、`getSendStream()` | `Async.sendBinary(...)` 两种完成模式 |
| Java 对象 | `Basic.sendObject(...)` + Encoder | `Async.sendObject(...)` 两种完成模式 |
| Ping/Pong | `sendPing(ByteBuffer)`、`sendPong(ByteBuffer)` | 无专门 Future 形式 |
| 批处理 | `setBatchingAllowed(true)`、`flushBatch()` | 完成点可能是入批或整批下刷 |
| 超时 | — | `Async.setSendTimeout(long)` |

## 第6章 WebSocket 路径映射

> [!abstract] 本章主线
> 服务器端点可采用精确 URI 或一级 URI 模板。容器按路径片段从左到右比较，固定片段优先于变量片段；匹配产生的路径参数可由 `Session` 或 `@PathParam` 读取，查询字符串则使用另一组 Session API。

> [!warning] 编号缺口
> 本份语料从 `6.2` 开始，没有提供 `6.1` 标题或内容；保留原编号，不补造。

### 6.2 WebSocket 路径映射

Java WebSocket API 有两种服务器路径映射：

| 映射 | 示例 | 匹配特点 |
|---|---|---|
| 精确 URI | `/chat/lobby` | 每个片段必须完全相同 |
| URI 模板 | `/chat/{room}` | `{room}` 接收一个简单路径片段 |

#### 6.2.1 精确 URI 映射

- 路径是相对 Web 应用上下文根的 URI。
- 注解式端点在 `@ServerEndpoint("/path")` 中声明。
- 编程式端点在 `ServerEndpointConfig.Builder.create(endpointClass, path)` 中声明，再由 `ServerApplicationConfig` 返回。
- Web 服务器处理的 URI 路径**区分大小写**，因此 `/Chat` 与 `/chat` 是不同映射。

```java
@ServerEndpoint("/chat/lobby")
public class LobbyEndpoint { }

ServerEndpointConfig config = ServerEndpointConfig.Builder
        .create(LobbyEndpoint.class, "/chat/lobby")
        .build();
```

> [!warning] 语料缺失
> 本节“两个不同的部署”示例未被抽取，无法还原原文的具体类名和路径；这里只保留明确给出的大小写敏感规则。

#### 6.2.2 URI 模板路径

一级 URI 模板用花括号包围简单命名变量：

```text
/travel/{mode}/{level}
```

- 一个模板描述一组结构相同的 URI。
- Java WebSocket API 服务器映射只允许 **level 1 URI template**。
- 变量只能是简单名称，不能包含 `+`、`*`、`/` 等 URI 保留字符。

```text
合法：/travel/{mode}/{level}
非法：语料仅标出“非 level 1 反例”，具体内容缺失
```

> [!warning] 模板边界
> `{mode}` 只占一个路径片段，不能把斜杠包含进变量并期望跨层匹配。

#### 6.2.3 URI 模板匹配相关的 API

两种读取路径变量方式：

```java
Map<String, String> params = session.getPathParameters();
String mode = params.get("mode");
```

```java
@OnOpen
public void open(@PathParam("mode") String mode,
                 @PathParam("level") String level,
                 Session session) { }
```

- `Session.getPathParameters()` 返回“模板变量名 → 实际匹配值”的 Map。
- `@PathParam("name")` 可用于 `@OnOpen`、`@OnMessage`、`@OnError`、`@OnClose` 参数。
- 参数可用 `String`，也可要求自动解码为 `int` 等受支持类型。
- 若无法转换为声明的参数类型，容器无法调用处理方法并产生错误。

**模板等价判定：**只有变量位于 URI path 的相同位置，且所有非变量路径片段都相同，两个模板才等价。等价模板不能部署在同一个 Web 应用中。

```text
/a/{x}/c  与 /a/{y}/c  等价（变量名不同不改变匹配集合）
/a/{x}/c  与 /a/b/{y}  不等价
```

> [!note] 记忆锚点
> 等价性比较的是“固定片段与变量片段的位置模式”，不是变量名。

#### 6.2.4 在运行时访问路径信息

| 信息 | API |
|---|---|
| 端点发布模板 | `ServerEndpointConfig.getPath()` |
| 客户端实际连接 URI | `Session.getRequestURI()` |
| 路径变量 | `Session.getPathParameters()` |

`getPath()` 返回部署配置中的模板，`getRequestURI()` 返回本次客户端真正请求的 URI；排查匹配问题时应同时记录二者。

> [!warning] 语料完整性
> 原文明确给出 `getPath()`，但实际连接 URI 的方法名未被抽取；`getRequestURI()` 按标准 Session API 补全。

#### 6.2.5 查询字符串和请求参数

```java
String raw = session.getQueryString();
Map<String, List<String>> parsed = session.getRequestParameterMap();
```

| 数据 | 示例 URI `/travel/air/gold?seat=A&seat=B` |
|---|---|
| 路径参数 | `mode=air`, `level=gold` |
| 原始查询字符串 | `seat=A&seat=B` |
| 请求参数 Map | `seat → [A, B]` |

- `getQueryString()` 返回 `?` 后的完整原始字符串（不含路径部分）。
- `getRequestParameterMap()` 返回解析后的多值参数结构。
- 无 `?` 时，查询字符串与请求参数为空，但路径参数仍可存在。

> [!warning] 三类路径信息不要混用
> 发布模板、实际请求 URI、查询参数分别来自 `ServerEndpointConfig.getPath()`、`Session.getRequestURI()` 和 Query API；`@PathParam` 只读取 URI 模板变量，不读取 `?key=value`。

#### 6.2.6 匹配优先级

容器把入站 URI 与每个端点路径**从左到右、逐片段比较**；在每个位置上，固定文本精确匹配优先于变量匹配。

原文给出的端点：

```text
Web 应用上下文：transport
Plane：       /{speed}/luxurious
CruiseLiner： /slow/{comfort}
请求：         /slow/luxurious
```

结果选择 `CruiseLiner`，并得到 `comfort=luxurious`；不会选择 `Plane` 并令 `speed=slow`，因为第一个片段上固定值 `slow` 优先于变量 `{speed}`。

> [!warning] 语料缺失
> 本节前一个 `CitrusEndpoint`/`ClementineEndpoint` 示例的具体路径和请求 URI 未抽取，无法重建；上面的 Plane/CruiseLiner 示例按原文保留的映射与结论整理。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 轮询、HTTP 长连接与 WebSocket 在连接上下文和服务端主动推送方面有何差异？
> 2. `@ServerEndpoint` 与 `@OnMessage` 分别标注哪里？相对 URI 如何解析？
> 3. 编程式端点的 `onOpen()` 中如何用 `Session`、`MessageHandler.Whole<String>` 和 `RemoteEndpoint.Basic` 完成回显？
> 4. `ServerApplicationConfig` 如何筛选注解式端点并部署编程式端点？
> 5. 控制帧与数据帧分别有哪些类型？分片为什么对大消息有价值？
> 6. `@OnOpen`、`@OnMessage`、`@OnError`、`@OnClose` 各可接收哪些上下文参数？
> 7. 为什么入站 Ping 没有业务回调？Ping/Pong 的负载上限及回显要求是什么？
> 8. 文本、二进制和 Java 对象分别有哪些同步发送方式？流式发送的完成边界是什么？
> 9. `Encoder.Text<T>` 的 `encode()` 与 `Decoder.Text<T>` 的 `willDecode()/decode()` 调用链是什么？
> 10. 为什么同一端点不能有两个最终消费文本消息的 `@OnMessage` 方法？编程式端点有什么对应限制？
> 11. 每连接一端点实例和“同一实例不被并发调用”的保证，为什么不能自动保证共享状态安全？
> 12. `EndpointConfig` 与 `Session` 分别代表哪个状态作用域？聊天应用的用户名、用户列表、Transcript 应放在哪里？
> 13. 编解码器列表顺序如何改变 `Banana` 的文本/二进制发送结果和解码器选择？
> 14. 客户端与服务端 Configurator 分别能在哪些握手阶段修改什么？
> 15. Future 与 SendHandler 两种异步发送如何暴露错误？发送超时在两种模式下如何呈现？
> 16. 批处理下异步完成为什么不一定代表已写入网络？如何强制下刷？
> 17. Session 缓冲上限与 `@OnMessage(maxMessageSize=...)` 的粒度有何不同？超限如何关闭？
> 18. 为什么无发送异常也不能保证业务接收？应用层 ACK 至少需要表达什么？
> 19. `/a/{x}/c` 与 `/a/{y}/c` 为什么等价？为何不能在同一应用部署？
> 20. `/slow/luxurious` 为什么优先匹配 `/slow/{comfort}` 而非 `/{speed}/luxurious`？

## 相关笔记

- **WebSocket**
- **WebSocket协议**
- **HTTP Upgrade**
- **Java WebSocket API**
- **Session**
- **EndpointConfig**
- **RemoteEndpoint**
- **MessageHandler**
- **Encoder**
- **Decoder**
- **WebSocket子协议**
- **WebSocket扩展**
- **URI模板**
- **应用层确认**

