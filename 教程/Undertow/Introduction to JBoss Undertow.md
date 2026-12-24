---
title: "Introduction to JBoss Undertow"
source: "edddce7398be65e8.txt"
author: ""
tags:
  - Java/Web服务器
  - NIO
  - WebSocket
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 779
---

# Introduction to JBoss Undertow

> [!abstract] 全文主线
> 一篇 Undertow 入门文，按"是什么 → 为什么选它 → 怎么用 → 与 Spring Boot 集成"展开：
> **① `1.` 轻量级高性能 web server**，通过 **NIO** 支持**阻塞与非阻塞 API**，由 Java 编写，可**嵌入式**用于任何 JVM 应用 → **② `2.` Why Undertow?** → **③ `3.` Using Undertow**（需 `maven-shade-plugin` 打可运行 jar；`3.2` Simple Server、`3.3` Secure Access、`3.4` Web Socket、`3.5` File Server）→ **④ `4.` Spring Boot Plugin**（把 Boot 默认容器换成 Undertow）。
> 一句话记忆：**Undertow = 可嵌入的高性能 NIO Web 服务器；核心抽象是 `HttpHandler`（一个 `exchange` 进、一个 `exchange` 出）。**

> [!info] 原文结构说明
> 语料保留了编号 `1 / 2 / 3 / 3.2 / 3.3 / 3.4 / 3.5 / 4`，**`3.1` 缺失**（编号直接从 `3` 跳到 `3.2`，疑为抽取丢失）。
> 本笔记**如实保留原编号、不补 `3.1`**；各节示例代码在抽取中丢失，按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 轻量级高性能 web server；NIO 支持阻塞/非阻塞；Java 编写，可嵌入 |
| 2 | Why Undertow? | 选型理由 |
| 3 | Using Undertow | 上手；需 `maven-shade-plugin` |
| 3.2 | Simple Server | 绑 8080；lambda 作 handler；`HttpHandler` 可定制（加响应头） |
| 3.3 | Secure Access | `IdentityManager` + realm + `AuthenticationMode.PRO_ACTIVE` |
| 3.4 | Web Socket | 用 `WebSocketHttpExchange` API 创建 WebSocket |
| 3.5 | File Server | 起一个展示目录内容的 web server |
| 4 | Spring Boot Plugin | 替换 Boot 默认容器 |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **Undertow 是一个轻量级高性能的 web server。它支持阻塞和非阻塞 API，通过 NIO。因为是由 Java 写的，它可以以嵌入式的方式用于任何 JVM-Based 的应用。**

| 特征 | 说明 |
|---|---|
| 定位 | **轻量级、高性能的 web server** |
| I/O 模型 | 通过 **[[NIO]]** 支持**阻塞和非阻塞 API** |
| 实现语言 | **Java** |
| 使用方式 | **可以嵌入式（embedded）用于任何 JVM-Based 的应用** |

> [!note] 核心考点：四要素
> 1. **轻量 + 高性能** —— Undertow 以极小的内存占用和很高的吞吐著称。
> 2. **NIO + 阻塞/非阻塞双 API** —— 既提供简单的阻塞式用法，也提供高性能的非阻塞（回调/异步）用法。
> 3. **Java 编写** —— 天然跨平台、可嵌入 JVM 应用。
> 4. **嵌入式** —— 不需要独立部署，像库一样 `new Undertow.builder()...build().start()`。

**"阻塞与非阻塞"分别怎么用**：

| 模式 | 典型场景 | 做法 |
|---|---|---|
| **阻塞（blocking）** | 传统 Servlet、JDBC 同步查询 | handler 里直接阻塞等待（Undertow 会把它调度到**阻塞任务线程池**） |
| **非阻塞（non-blocking）** | 高并发、长连接、异步 I/O | 用 `exchange.dispatch()` / `AsyncSender`，或把阻塞调用显式 `BlockingHttpExchange` 化 |

> [!warning] 易错点：阻塞代码必须"声明"
> 在非阻塞的 I/O 线程里**直接执行阻塞操作**（如 JDBC 查询）会**卡死事件循环**，严重影响吞吐。
> Undertow 的规矩是：要么在 blocking handler 里跑（有专门的线程池），要么显式 `exchange.startBlocking()` / `dispatch()` 到工作线程。这是它相对 Tomcat 更"挑剔"的地方。

> [!tip] 复习建议
> Undertow 由 **JBoss / Red Hat** 开发，是 **WildFly（原 JBoss AS）的默认 Web 容器**。
> 它的核心抽象只有一个：**`HttpHandler`** —— `void handleRequest(HttpServerExchange exchange)`。理解这一个对象，就理解了 Undertow 的全部。

---

### 2 Why Undertow?

> [!info] 说明
> 原文仅有 `2. Why Undertow?` 标题，**理由文本在抽取中丢失**。以下为复习用补全。

> [!note] 补充：选择 Undertow 的主要理由
> | 理由 | 说明 |
> |---|---|
> | **轻量** | 核心 jar 很小（约 1MB 量级），内存占用低，启动快 |
> | **高性能** | 基于 **NIO** 事件驱动，吞吐量高；大量基准测试中优于 Tomcat/Jetty |
> | **可嵌入** | 一个 `main()` 就能起服务，无需外部容器 |
> | **阻塞/非阻塞双支持** | 既能写简单的同步代码，也能写高并发异步代码 |
> | **组合式 handler 链** | handler 可自由组合（路由、路径、虚拟主机名、限流…），比 Servlet 容器灵活 |
> | **原生 WebSocket 支持** | 内置 WebSocket 实现（见 3.4） |
> | **HTTP/2 支持** | 内置支持 |
> | **Servlet 兼容** | 也支持部署标准 Servlet（可当 Servlet 容器用） |
> | **被 Spring Boot 支持** | 可作为 Boot 的嵌入式容器（见第 4 节） |

> [!note] 核心考点
> Undertow 与 Tomcat 的关键差异：**Tomcat 以 Servlet 规范为中心**（Servlet → Filter → Listener）；
> **Undertow 以 `HttpHandler` 为中心**，Servlet 只是它可选的一层适配。因此 Undertow **更灵活、更轻**，但生态与"约定"少于 Tomcat。

---

### 3 Using Undertow

> [!note] 原文要点（原样保留）
> **为了构建一个可运行 jar，需要另外加入 `maven-shade-plugin`。**

```xml
<!-- 补充：Undertow 依赖 -->
<dependency>
    <groupId>io.undertow</groupId>
    <artifactId>undertow-core</artifactId>
    <version>2.3.13.Final</version>
</dependency>
<!-- 若要用 Servlet / WebSocket 相关扩展，可选 -->
<dependency>
    <groupId>io.undertow</groupId>
    <artifactId>undertow-servlet</artifactId>
    <version>2.3.13.Final</version>
</dependency>
<dependency>
    <groupId>io.undertow</groupId>
    <artifactId>undertow-websockets-jsr</artifactId>
    <version>2.3.13.Final</version>
</dependency>
```

```xml
<!-- 补充：构建可运行 jar（原文明确要求） -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.5.1</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.example.MyServer</mainClass>   <!-- 指定主类 -->
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

| 要点 | 说明 |
|---|---|
| 为什么需要 shade | Undertow 只是一组 jar，**自带主类的 fat jar 需要自己打** |
| 插件 | **`maven-shade-plugin`** |
| 关键配置 | `ManifestResourceTransformer` 的 **`mainClass`** —— 否则 `java -jar` 报 "no main manifest attribute" |

> [!warning] 易错点
> ① 忘了配 `mainClass` → `java -jar` 报 **"no main manifest attribute"**。
> ② Undertow 的 XNIO 等依赖包含 `META-INF/services` 文件，shade 合并时**必须**用 `ServicesResourceTransformer`，否则运行时报"找不到 XNIO provider"。

#### 3.2 Simple Server

> [!note] 原文要点（原样保留，逐条）
> **将 server 绑定到 8080 端口，同时，使用一个 lambda 表达式作为 handler。**
> **不用 lambda 的方式：`HttpHandler` API 可以用于定制 Undertow 应用根据自己的需求。在如下的例子中，加入 `Content-Type: text/plain` 响应头对每个请求。**

**方式一：lambda 作 handler**

```java
// 补充：绑定 8080 + lambda handler
Undertow server = Undertow.builder()
        .addHttpListener(8080, "localhost")                 // 绑定到 8080 端口
        .setHandler(exchange -> {                            // lambda 表达式作为 handler
            exchange.getResponseHeaders()
                    .put(Headers.CONTENT_TYPE, "text/plain");
            exchange.getResponseSender().send("Hello Undertow");
        })
        .build();
server.start();
```

**方式二：不用 lambda，用 `HttpHandler` 定制**

```java
// 补充：实现 HttpHandler，给每个请求加 Content-Type: text/plain 响应头
public class MyHandler implements HttpHandler {
    @Override
    public void handleRequest(HttpServerExchange exchange) throws Exception {
        exchange.getResponseHeaders()
                .put(Headers.CONTENT_TYPE, "text/plain");    // 对每个请求加入该响应头
        exchange.getResponseSender().send("Hello from HttpHandler");
    }
}

Undertow server = Undertow.builder()
        .addHttpListener(8080, "localhost")
        .setHandler(new MyHandler())
        .build();
server.start();
```

| 要素 | 说明 |
|---|---|
| 绑定端口 | **8080**（`addHttpListener(8080, host)`） |
| handler 形式 ① | **lambda 表达式**（简洁） |
| handler 形式 ② | **实现 `HttpHandler` 接口**（可定制、便于复用与测试） |
| 本例的定制内容 | 对**每个请求**加入 **`Content-Type: text/plain`** 响应头 |
| 响应体发送 | `exchange.getResponseSender().send(...)` |

> [!note] 核心考点：`HttpHandler` 是 Undertow 的唯一核心抽象
> ```java
> public interface HttpHandler {
>     void handleRequest(HttpServerExchange exchange) throws Exception;
> }
> ```
> 一个 `HttpServerExchange`  encapsulates 一次请求-响应交换：`getRequestHeaders()` / `getResponseHeaders()` / `getResponseSender()` / `getRequestPath()` …
> **handler 可以层层组合**（`PathHandler`、`RoutingHandler`、`setRootHandler` 等），这就是 Undertow 替代 Servlet Filter 链的方式。

> [!warning] 易错点
> ① `server.start()` 之后 **main 线程不会阻塞**——如果 main 结束，JVM 里的**非守护线程**（Undertow 的 XNIO worker）仍会保持进程存活，但为稳妥应显式 `server.stop()` 或让线程等待。
> ② 忘了 `setHandler(...)` → 所有请求返回 **404**。

#### 3.3 Secure Access

> [!note] 原文要点（原样保留，逐条）
> **为了实现"只有某些用户拥有有效的 credentials 才能访问服务器"的功能，可使用 identity manager（`IdentityManager`），它用于检测每个请求用户的认证信息。**
> **一旦 identity manager 被创建，我们需要创建一个包含用户凭据的 realm。**
> **`AuthenticationMode.PRO_ACTIVE`（12 行）表示每个请求都必须传递到定义的认证机制去执行任何（操作）。**
> **只需要将 realm 和 identity manager 映射到 server 即可。**
> **Map 创建了两个带有 credentials 用户实例，必须通过这两个用户访问 server。**

```java
// 补充：基于 IdentityManager 的 Basic 认证
// ① Map 创建两个带 credentials 的用户实例
Map<String, char[]> users = new HashMap<>();
users.put("userOne", "passwordOne".toCharArray());
users.put("userTwo", "passwordTwo".toCharArray());

// ② 创建 IdentityManager：用于检测每个请求用户的认证信息
IdentityManager identityManager = new MapIdentityManager(users);

// ③ 创建 realm（包含用户凭据）
//    AuthenticationMode.PRO_ACTIVE：每个请求都必须先过认证机制
BasicAuthenticationMechanism mechanism =
        new BasicAuthenticationMechanism("MyRealm", new SimpleAccount());

HttpHandler handler = new AuthenticationCallHandler(rootHandler);
handler = new AuthenticationConstraintHandler(handler);
handler = new AuthenticationMechanismsHandler(handler,
              Collections.singletonList(mechanism));
```

| 步骤 | 原文表述 | 说明 |
|---|---|---|
| ① | 使用 **identity manager（`IdentityManager`）** | **检测每个请求用户的认证信息** |
| ② | **创建一个包含用户凭据的 realm** | realm = 认证域（本例名 `MyRealm`） |
| ③ | **`AuthenticationMode.PRO_ACTIVE`** | **每个请求都必须传递到定义的认证机制去执行（认证）** |
| ④ | **只需要将 realm 和 identity manager 映射到 server 即可** | 通过 handler 链挂上去 |
| ⑤ | **Map 创建了两个带有 credentials 的用户实例** | **必须通过这两个用户访问 server** |

**`AuthenticationMode` 取值对照**：

| 模式 | 含义 |
|---|---|
| **`PRO_ACTIVE`** | **主动认证**：**每个请求都必须**先送到认证机制处理（原文使用的模式，代码第 12 行） |
| `CONSTRAINT_DRIVEN` | 约束驱动：只有命中安全约束的请求才认证 |

> [!note] 核心考点
> Undertow 的安全模型是**三个 handler 叠加**：
> `AuthenticationCallHandler` → `AuthenticationConstraintHandler` → `AuthenticationMechanismsHandler`。
> 再配上 `IdentityManager`（**验证用户名密码对不对**）与 **realm**（**认证域/凭据来源**）。
> 原文强调 `PRO_ACTIVE`：**不设约束也强制认证**——这是与"只有受保护资源才认证"的关键区别。

> [!warning] 易错点
> ① 三个 handler 的**包裹顺序不能颠倒**（顺序错了认证不生效，表现为"任何人都能访问"）。
> ② `MapIdentityManager` 的 value 是 **`char[]`** 而非 `String`（安全惯例：用完可清零）。
> ③ Basic 认证**必须走 HTTPS**，否则密码是明文 Base64 传输（本文示例为演示，未启用 TLS）。

#### 3.4 Web Socket

> [!note] 原文要点（原样保留）
> **可使用 `WebSocketHttpExchange` API 创建 web socket。**

```java
// 补充：用 WebSocketHttpExchange 创建 WebSocket 端点
public class MyWebSocketHandler implements WebSocketConnectionCallback {
    @Override
    public void onConnect(WebSocketHttpExchange exchange, WebSocketChannel channel) {
        // 握手成功，channel 可用于收发消息
        channel.getReceiveSetter().set(new AbstractReceiveListener() {
            @Override
            protected void onFullTextMessage(WebSocketChannel channel,
                                             BufferedTextMessage message) {
                // 收到文本消息 → 回显
                WebSockets.sendText("Echo: " + message.getData(), channel, null);
            }
        });
        channel.resumeReceives();
    }
}
```

```java
// 挂载到 server
Undertow server = Undertow.builder()
        .addHttpListener(8080, "localhost")
        .setHandler(Handlers.websocket(new MyWebSocketHandler()))
        .build();
server.start();
```

| 要素 | 说明 |
|---|---|
| 关键 API | **`WebSocketHttpExchange`** |
| 回调接口 | `WebSocketConnectionCallback.onConnect(exchange, channel)` |
| 通道 | `WebSocketChannel` —— 收发消息 |
| 接收消息 | `channel.getReceiveSetter().set(listener)` + `channel.resumeReceives()` |
| 发送消息 | `WebSockets.sendText(...)` |
| 挂载方式 | `Handlers.websocket(callback)` |

> [!note] 核心考点
> `WebSocketHttpExchange` 是**握手阶段**的交换对象：它带有**原始 HTTP 握手请求**的信息（路径、头、查询参数），可在 `onConnect` 里做**鉴权或路由判断**（握手阶段拒绝连接）。
> 连接建立后，真正的双向通信走 `WebSocketChannel`。

> [!warning] 易错点
> 必须调用 **`channel.resumeReceives()`**，否则**收不到任何消息**（Undertow 默认挂起接收，避免握手完成前数据乱入）。

#### 3.5 File Server

> [!note] 原文要点（原样保留）
> **创建一个 web server 用于展示目录内容。**

```java
// 补充：起一个展示目录内容的文件服务器
Undertow server = Undertow.builder()
        .addHttpListener(8080, "localhost")
        .setHandler(Handlers.path()
                .addPrefixPath("/", new DirectoryHandler(Paths.get("/tmp/public"))))
        .build();
server.start();
```

| 要素 | 说明 |
|---|---|
| 用途 | **展示目录内容**（directory listing） |
| 关键类 | `DirectoryHandler`（或 `ResourceHandler` 用于静态资源服务） |
| 挂载 | 用 `Handlers.path().addPrefixPath("/", handler)` 把路径映射到目录 |
| 访问效果 | 浏览器打开 `http://localhost:8080/` 即列出 `/tmp/public` 下的文件 |

> [!warning] 易错点
> 目录服务器会**暴露真实文件系统结构**，生产环境**绝不应**直接对外；仅用于本地调试或内网受控场景。
> 另外要注意**路径穿越**（`../`）风险——不要把它挂在不可信输入控制的路径下。

---

### 4 Spring Boot Plugin

> [!info] 说明
> 原文仅有 `4. Spring Boot Plugin` 标题（内容在抽取中丢失）。以下为复习用补全。

> [!note] 补充：把 Spring Boot 的默认容器换成 Undertow
> ```xml
> <dependencies>
>     <!-- ① 排除默认的 Tomcat -->
>     <dependency>
>         <groupId>org.springframework.boot</groupId>
>         <artifactId>spring-boot-starter-web</artifactId>
>         <exclusions>
>             <exclusion>
>                 <groupId>org.springframework.boot</groupId>
>                 <artifactId>spring-boot-starter-tomcat</artifactId>
>             </exclusion>
>         </exclusions>
>     </dependency>
>     <!-- ② 引入 Undertow starter -->
>     <dependency>
>         <groupId>org.springframework.boot</groupId>
>         <artifactId>spring-boot-starter-undertow</artifactId>
>     </dependency>
> </dependencies>
> ```
> 改完依赖即可——Spring Boot 的**自动配置**会检测到 Undertow 在 classpath 上，自动装配 `UndertowServletWebServerFactory`。

**常用配置**：

```yaml
server:
  undertow:
    io-threads: 4          # I/O 线程数（默认取 CPU 核数）
    worker-threads: 64     # 工作（阻塞任务）线程数
    buffer-size: 1024
    direct-buffers: true   # 使用堆外内存
    accesslog:
      enabled: true
      dir: /var/log
```

> [!note] 核心考点
> 换成 Undertow 的**动机**：更低的内存占用与更高的并发吞吐；代价是与 Tomcat 的**部分配置不通用**（如 `server.tomcat.*` 全部失效，要改成 `server.undertow.*`）。
> `io-threads` 负责 NIO 事件循环（**不能阻塞**），`worker-threads` 负责执行**阻塞任务**（Servlet/JDBC）——这个二分正是第 1 节"阻塞和非阻塞 API"的落地。

> [!warning] 易错点
> 只加 `spring-boot-starter-undertow` 而**忘了排除 Tomcat** → 启动时报"**多个 WebServerFactory**"冲突或仍用 Tomcat。
> 另外，`spring-boot-starter-webflux` 默认用 Netty，**不受** Undertow 替换影响（除非显式改）。

> [!question] 自测
> 1. Undertow 的四个特征是什么？
> 2. 核心抽象接口叫什么？方法签名是什么？
> 3. 打可运行 jar 用什么插件？忘了配 `mainClass` 会怎样？
> 4. 绑定 8080 的方法是什么？
> 5. lambda handler 与 `HttpHandler` 两种写法的关系？
> 6. `IdentityManager` 的作用？realm 的作用？
> 7. `PRO_ACTIVE` 模式意味着什么？
> 8. WebSocket 握手对象叫什么？忘记调用什么会收不到消息？
> 9. 文件服务器用什么 Handler？
> 10. Spring Boot 换 Undertow 的两步？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

**A.1 服务器装配**

| API | 作用 |
|---|---|
| `Undertow.builder()` | 创建构建器 |
| `.addHttpListener(port, host)` | 添加 HTTP 监听（本文绑 **8080**） |
| `.addHttpsListener(port, host, sslContext)` | 添加 HTTPS 监听 |
| `.setHandler(HttpHandler)` | 设置根 handler |
| `.setIoThreads(int)` / `.setWorkerThreads(int)` | I/O 线程 / 工作线程数 |
| `.setBufferSize(int)` / `.setDirectBuffers(boolean)` | 缓冲区配置 |
| `.build()` / `.start()` / `.stop()` | 构建 / 启动 / 停止 |

**A.2 `HttpServerExchange` 常用方法**

| 方法 | 作用 |
|---|---|
| `getRequestHeaders()` / `getResponseHeaders()` | 请求/响应头（`Headers.CONTENT_TYPE` 等常量） |
| `getResponseSender().send(String)` | 发送响应体 |
| `getRequestPath()` / `getQueryString()` / `getRequestMethod()` | 请求信息 |
| `getInputStream()` / `getOutputStream()` | 读写流 |
| `setStatusCode(int)` / `endExchange()` | 设置状态码 / 结束交换 |
| `dispatch(Runnable)` / `startBlocking()` | **切到工作线程执行阻塞代码** |
| `addExchangeCompleteListener(...)` | 交换完成回调 |

**A.3 常用 Handler 组合（`Handlers` 工具类）**

| Handler | 作用 |
|---|---|
| `Handlers.path()` | 路径路由（`.addPrefixPath(...)`） |
| `Handlers.routing()` | REST 风格路由（`get/put/post/delete`） |
| `Handlers.redirect(to)` | 重定向 |
| `Handlers.resource(ResourceManager)` | 静态资源 |
| `Handlers.websocket(callback)` | WebSocket |
| `Handlers.set(...)` / `Handlers.header(...)` | 设置属性 / 响应头 |
| `Handlers.ipAddressAccessControlHandler(...)` | IP 访问控制 |
| `DirectoryHandler` | 目录列表（本文 3.5） |
| `AuthenticationCallHandler` / `AuthenticationConstraintHandler` / `AuthenticationMechanismsHandler` | 安全链（本文 3.3） |

**A.4 安全相关**

| 类型 | 作用 |
|---|---|
| `IdentityManager` | **验证用户凭据**（`verify(account)`） |
| `MapIdentityManager(Map<String,char[]>)` | 基于 Map 的简单实现 |
| `BasicAuthenticationMechanism` | Basic 认证机制 |
| `AuthenticationMode.PRO_ACTIVE` | **每个请求都过认证** |
| `AuthenticationMode.CONSTRAINT_DRIVEN` | 仅受约束请求过认证 |

---

### 补充 B 线程模型（阻塞 vs 非阻塞）

> [!note] 补充
> 对应第 1 节"支持阻塞和非阻塞 API，通过 NIO"，此处具体化。

| 线程池 | 职责 | 是否允许阻塞 |
|---|---|---|
| **I/O 线程**（`io-threads`） | 处理 NIO 事件、读写 socket | ❌ **绝不能阻塞** |
| **工作线程**（`worker-threads`） | 执行阻塞任务（Servlet、JDBC、文件 I/O） | ✅ 可以阻塞 |

**如何把阻塞代码交给工作线程**：

```java
// 方式一：dispatch 到工作线程
if (exchange.isInIoThread()) {
    exchange.dispatch(() -> doBlockingWork(exchange));
    return;
}

// 方式二：在 Servlet 容器里由 undertow-servlet 自动处理
```

```mermaid
flowchart LR
    A["I/O 线程<br/>（NIO 事件循环，绝不阻塞）"] -->|"exchange.dispatch()"| B["工作线程<br/>（可执行阻塞逻辑）"]
```

> [!warning] 易错点（Undertow 最典型的性能陷阱）
> 在 I/O 线程里**直接调用 JDBC / 阻塞 HTTP / Thread.sleep** → 整个事件循环被卡住 → **吞吐断崖式下跌**。
> 判断方法：`exchange.isInIoThread()` 为 `true` 时就**必须** `dispatch()`。

---

### 补充 C 与同类服务器对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 服务器 | 核心抽象 | I/O | 内存/启动 | 与 Undertow 的关键差异 |
|---|---|---|---|---|
| **Undertow** | **`HttpHandler`** | **NIO**，阻塞/非阻塞双 API | **最轻**、启动快 | 组合式 handler，Servlet 只是可选层 |
| Tomcat | Servlet 规范 | NIO / NIO2 / APR | 中等 | **生态最大、最稳**、文档最全 |
| Jetty | Handler + Servlet | NIO | 轻 | 与 Undertow 最接近；嵌入式历史悠久 |
| Netty | `ChannelHandler` | NIO | 极轻 | **不是 Web 服务器**，是网络框架（需自己实现 HTTP 语义） |
| WebFlux（Netty） | 响应式 | NIO | 轻 | 面向响应式编程模型 |

**选型结论**：

1. 需要**极低内存 / 极高并发**且愿意自己拼装 handler → **Undertow**。
2. 要**稳、要生态、要别人能接手** → **Tomcat**（Spring Boot 默认就是它，不是没理由）。
3. 已在用 Spring Boot 且想省内存 → 换 `spring-boot-starter-undertow`（本文第 4 节）。
4. 需要自定义协议或非 HTTP 通信 → **Netty**（Undertow 底层就是 XNIO/NIO，不直接暴露）。

> [!info] 记忆锚点
> 建议自己画一张 Undertow 的请求处理链：
> `socket → I/O 线程(XNIO) → handler 链（安全 → 路由 → 业务）→ 工作线程（阻塞逻辑）→ 响应`。
> 核心结论：**Undertow 的全部灵活性来自"handler 可组合"，全部风险来自"I/O 线程不能被阻塞"。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Undertow 的四个本质特征？
> 2. 它由谁开发？是哪个应用服务器的默认容器？
> 3. 核心抽象接口是什么？方法签名？
> 4. 为什么必须显式 `dispatch()` 阻塞代码？I/O 线程与工作线程的分工？
> 5. 打可运行 jar 用什么插件？忘了 `mainClass` 报什么错？
> 6. shade 时为什么还要配 `ServicesResourceTransformer`？
> 7. 绑定 8080 端口的 API？
> 8. lambda handler 与 `HttpHandler` 实现类的取舍？
> 9. 本例给每个请求加了哪个响应头？
> 10. `IdentityManager` 与 realm 各自职责？
> 11. `AuthenticationMode.PRO_ACTIVE` 的含义？另一种模式是什么？
> 12. 安全链三个 handler 的顺序能颠倒吗？
> 13. `MapIdentityManager` 的 value 为什么用 `char[]`？
> 14. WebSocket 握手对象叫什么？忘记调什么会收不到消息？
> 15. 文件服务器用什么 Handler？有什么安全风险？
> 16. Spring Boot 换 Undertow 需要哪两步？
> 17. `io-threads` 与 `worker-threads` 的区别？
> 18. Undertow 相对 Tomcat 的优劣？

## 相关笔记

- **Undertow**
- [[NIO]]
- **Web服务器**
- **WebSocket**
- **阻塞与非阻塞**
- **Basic认证**
- [[Maven]]
- [[Spring Boot]]
- **Tomcat**
- **Jetty**
- [[Netty]]
- **HTTPS**

