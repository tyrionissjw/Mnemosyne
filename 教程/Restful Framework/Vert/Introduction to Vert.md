---
title: "Introduction to Vert.x"
source: "66575034c932432d.txt"
author: ""
tags:
  - Java/响应式编程
  - Java/Web框架
  - 微服务
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1254
---

# Introduction to Vert.x

> [!abstract] 全文主线
> 一篇 **Vert.x** 入门速通教程，主线是**一条从"零件"到"可打包应用"的构建路径**：
> **Setup（依赖） → Verticle（执行单元） → Event Bus（通信机制） → Simple Application（部署/启停） → HTTP Server（对外服务） → RESTful WS（Router 路由） → Packaging（打成 fat jar）**。
> 一句话定位：Vert.x = **开源、响应式、多语言**的开发工具，专为创建 **RESTful Web Service** 而生；它的并发模型建立在 **事件驱动** + **Event Bus** + **Verticle** 三件套上。

> [!warning] 语料说明
> 语料为**纯文本大纲**，原文**代码块在抽取中全部丢失**（Maven 坐标、`pom.xml`、`conf.json`、测试用例等均无正文）。
> 凡为便于复习而补出的坐标、代码、API 签名，统一放在 `> [!note] 补充` 块中，与原文区分。

> [!warning] 原文编号异常（按规范原样保留）
> 1. **缺第 1 节**：文档直接从 `2. About Vert.x` 开始，**没有 `1.`**（抽取时丢失，原文情况不明）。
> 2. **编号重复**：`3. Setup` 与 `3. Verticles` **同为编号 3**，原文如此，不做"修正"。

> [!tip] 复习建议
> 这篇真正的考点是**两个模型**：① **Verticle 的生命周期**（`start()` / `stop()`）；② **Event Bus 的异步语义**（发送后立刻返回、结果走 `Future`/callback）。把这两点吃透，后面 HTTP Server 与 Router 只是 API 记忆问题。

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 2 | About Vert.x | 开源、响应式、多语言 |
| 3 | Setup | 依赖配置 |
| 3（重复） | Verticles | `io.vertx.core.Verticle`、`AbstractVerticle` |
| 4 | Event Bus | 消息队列、异步、Future / callback |
| 5 | Simple Vert.x Application | `deployVerticle`、`start()`、`stop()` |
| 6 | HTTP Server | `requestHandler`、`listen`、`AsyncResult` |
| 7 | RESTful WebService | 依赖、`Router` |
| 7.1 | Router and Routes | `RoutingContext`、`response()` |
| 7.2 | Adding Router to Server | `requestHandler(router::accept)` |
| 8 | Packaging Vert.x Application | Maven Shade、`Main-Verticle`、`Main-Class` |

---

## 2. About Vert.x

- **Vert.x** 是一个**开源**、**响应式（reactive）**、**多语言（polyglot）**的开发工具。
- 用途：**用于创建 RESTful Web Service**。

> [!note] 关键结论：三个形容词的含义
> | 特征 | 含义 | 复习落点 |
> |---|---|---|
> | **开源** | 社区驱动，Eclipse 基金会项目 | 依赖坐标 `io.vertx:vertx-core` |
> | **响应式** | **响应式编程** 模型，**事件驱动**、**非阻塞 I/O**、**不靠线程池一人一请求** | 见第 4 节 Event Bus |
> | **多语言** | 同一套内核支持 Java / Kotlin / JavaScript / Groovy / Ruby / Scala 等 JVM 语言 | Verticle 可用不同语言编写并互通 |
>
> 它的并发思路与 [[Netty]] 一脉相承：**用少量线程（Event Loop）处理海量连接**，业务代码不能阻塞线程。

## 3. Setup

> [!warning] 原文此处缺失
> 该小节只有标题，**依赖坐标与 `pom.xml` 内容已丢失**，不做伪造。

> [!note] 补充：最小依赖（复习用）
> ```xml
> <dependency>
>     <groupId>io.vertx</groupId>
>     <artifactId>vertx-core</artifactId>
>     <version>4.5.7</version>
> </dependency>
> ```
> 写 REST 服务再加 `vertx-web`（提供 `Router` / `RoutingContext`，见第 7 节）；单元测试加 `vertx-junit5`。

## 3. Verticles（编号重复，原文如此）

- **Verticles 是一部分由 Vert.x 引擎执行的代码片段**（即部署单元）。
- 一个应用**由多个 Verticles 组成**。
- 它们通过 **event（事件）在 Event Bus 之上进行通讯**。
- 为了创建一个 Verticle，**必须继承接口 `io.vertx.core.Verticle`**。

> [!note] 关键结论
> Verticle ≈ Vert.x 世界里的** Actor **：代码 + 私有状态 + 消息入口。多个 Verticle 之间**不共享内存**，只通过 Event Bus 发消息，因此天然规避了大多数 **并发** 竞态。

> [!note] 补充：为什么实际都继承 `AbstractVerticle` 而不是直接实现 `Verticle`
> `io.vertx.core.Verticle` 是**接口**，直接实现需要自己处理生命周期；`AbstractVerticle`（见第 5 节）提供了默认实现与便捷成员：
> | 成员 | 用途 |
> |---|---|
> | `start(Promise<Void>)` / `stop(Promise<Void>)` | 生命周期钩子（异步版） |
> | `vertx` | 所属的 `Vertx` 实例 |
> | `context` | 当前 Verticle 的 `Context` |
> | `config()` | 读取 **`conf.json`** 形式部署配置（第 6 节用到） |
> | `getVertx()` | 获取 Vertx 实例 |

> [!question] 自测
> 两个 Verticle 想协作时，**直接互相调用方法**为什么不行？正确答案应是「它们可能在不同的 Event Loop 线程上，共享可变状态会破坏单线程模型」，必须走 Event Bus。

## 4. Event Bus

原文要点逐条：

| 要点 | 原文含义 |
|---|---|
| 保证响应式 | **Verticle 会保持睡眠/空闲状态，直到接收到一个消息或事件**（非阻塞等待，不占线程） |
| 消息类型 | 可以是**任何类型的对象**，或者**简单字符串** |
| 处理方式 | **理想状态下为异步的**（消息处理不应阻塞发送者） |
| 排队 | 消息**按照队列排列到 Event Bus 上** |
| 控制权 | 消息入队后**控制权立刻回到发送者**，发送者可继续其他任务 |
| 投递 | 之后从队列取出并**投递到 Verticle** |
| 结果 | 响应结果是 **`Future`** 或者 **callback** |

> [!note] 核心考点：Event Bus 的完整时序
> 1. 发送方 `send/publish` → 消息进入 Event Bus 队列；
> 2. **发送方立即返回**（不等结果，这是"响应式"的关键）；
> 3. Event Bus 把消息投递给订阅的 Verticle；
> 4. Verticle 异步处理，**通过 `Future` 或 callback 回传结果**。
>
> 一句话：**"发完就跑，结果回调"**——这就是同步 vs 异步在 Event Bus 上的体现。

> [!note] 补充：三种通信语义（复习速查）
> | 语义 | API | 语义说明 |
> |---|---|---|
> | 点对点 | `vertx.eventBus().send(addr, body)` | **轮询投递**，同一地址多个消费者中**只有一个**收 |
> | 发布订阅 | `vertx.eventBus().publish(addr, body)` | **广播**，所有订阅者都收到 |
> | 请求-响应式 | `request(addr, body, replyHandler)` 或 `send(..., DeliveryOptions).onSuccess()` | 带 `reply(address)` 回调，最接近 RPC |
>
> 补充：跨 JVM/集群时可用 **clustered event bus**；集群内的发送才支持 `publish` 的广播跨节点。

> [!warning] 易错点
> - 在 Verticle 里写 `Thread.sleep()` / 同步 JDBC / 阻塞 IO，**会把整个 Event Loop 线程堵死**，所有同线程上的 Verticle 全部饿死。正确做法是改用 Vert.x 的异步客户端，或用 **`executeBlocking` / worker verticle** 隔离。
> - 把 Event Bus 当成"同步方法调用"用（发完立刻读字段）是初学者最常见的错误：**写出去的是消息，拿回来的是 Future**。

## 5. Simple Vert.x Application

原文三个动作：

① **创建自定义 Verticle**：继承 **`io.vertx.core.AbstractVerticle`**，并**覆盖 `start()` 方法**。
   - `start()` 方法**会在 Verticle 被部署时被 `Vertx` 实例调用**；
   - 该方法**使用 `Future` 作为参数**，可用于**发现异步部署一个 Verticle 的状态**。

② **部署 Verticle**。

③ **覆盖 `stop()` 方法**，该方法**在关闭 Verticle 时被调用**。

> [!note] 关键结论：生命周期 = `start(Future) → 运行 → stop()`
> | 阶段 | 触发时机 | 约定 |
> |---|---|---|
> | `start(Future startFuture)` | Verticle 被**部署**时，由 Vert.x 调用 | **必须在异步初始化完成后调用 `startFuture.complete()`**，否则部署过程"挂起"（不算部署成功） |
> | 运行期 | 处理 Event Bus 消息 / HTTP 请求 | 不阻塞 Event Loop |
> | `stop(Future stopFuture)` | Verticle **被关闭/撤销部署**时 | 同理需 `complete()`；释放资源、断开连接 |

> [!note] 补充：部署与启动代码
> ```java
> // 自定义 Verticle
> public class MyVerticle extends AbstractVerticle {
>     @Override
>     public void start(Future<Void> startFuture) {
>         // ... 异步初始化（如启动 HTTP server）
>         startFuture.complete();          // 通知部署成功
>     }
>     @Override
>     public void stop(Future<Void> stopFuture) {
>         stopFuture.complete();
>     }
> }
>
> // 部署
> Vertx vertx = Vertx.vertx();
> vertx.deployVerticle(new MyVerticle());
> ```
> 部署的 `Handler<AsyncResult<String>>` 里拿到的 String 就是 **deploymentID**，可用于 `undeploy(deploymentID)`。

## 6. HTTP Server

原文要点：

| 要点 | 说明 |
|---|---|
| 创建 server 并 attach 请求处理器 | 创建 HTTP server，并**挂载一个请求处理器** |
| `requestHandler()` | **每次收到请求时被调用** |
| 绑定端口 | 服务器**绑定到一个端口上** |
| `listen()` 的处理器 | **`AsyncResult<HttpServer>` 处理器被传递给 `listen` 方法** |
| 成功 / 失败 | 处理器中：**成功则调用 `future.complete()`，否则调用 `future.fail()`** |
| 端口来源 | **`config().getInteger()` 表明从配置文件 `conf.json` 读取 HTTP 端口配置** |
| 测试 | 有「测试」与「测试方法 setup」两步 |
| 测试收尾 | **在测试结束时关闭 Vertx 实例** |

> [!note] 核心考点：`listen` 是异步的，"成功与否"只能靠 `AsyncResult` 判断
> `listen` 并不返回服务器对象，而是**把结果塞进回调**：端口被占用时 `AsyncResult.failed()` 为 true，此时**必须 `future.fail(...)` 向上冒泡失败**，否则调用方会误以为部署成功。

> [!note] 补充：完整骨架
> ```java
> @Override
> public void start(Future<Void> future) {
>     vertx.createHttpServer()
>          .requestHandler(req -> req.response()
>                  .putHeader("content-type", "text/plain")
>                  .end("Hello Vert.x!"))
>          .listen(config().getInteger("http.port", 8080),
>              result -> {                       // AsyncResult<HttpServer>
>                  if (result.succeeded()) {
>                      future.complete();        // 成功
>                  } else {
>                      future.fail(result.cause()); // 失败
>                  }
>              });
> }
> ```
> `conf.json` 形如 `{ "http.port": 8080 }`，部署时用 `-conf conf.json` 传入；`config().getInteger(key, default)` 的第二个参数是**缺省值**。

> [!note] 补充：测试三步（原文只给了提纲）
> 1. **Setup**：`@BeforeEach` 里 `vertx = Vertx.vertx();` 并 `deployVerticle`（需 `CompletableFuture`/`CountDownLatch` 等部署完成）；
> 2. **请求**：用 Vert.x 自带的 `WebClient` 或异步 HTTP 客户端发请求，断言响应；
> 3. **Teardown**：`@AfterEach` 里 **`vertx.close()` 关闭 Vertx 实例**——不关会导致 **Event Loop 线程不退出，测试进程挂住**。

> [!warning] 易错点
> 忘了在测试末尾 `vertx.close()` 是最常见故障：**JUnit 5 测试跑完 JVM 不退出**。另外，部署也是异步的，**在 `deployVerticle` 返回后立刻发请求必然失败**。

## 7. RESTful WebService

为了创建一个 **RESTful Web Service**，需要**加入相应依赖**（原文此处依赖坐标缺失）。

### 7.1 Router and Routes

- **为 WS 创建一个 Router**，它**路由 GET 方法**，并**设置处理器为 `getArticles()`**。
- **通过调用 `RoutingContext` 的 `response()` 方法**，并**设置响应头**。

> [!note] 核心考点：`RoutingContext` 是"一次请求的全部上下文"
> 一个 Route（`router.get("/api/articles").handler(this::getArticles)`）挂的处理方法签名是 `void getArticles(RoutingContext rc)`；在方法内部：
> - `rc.response()` → 拿到 `HttpServerResponse` 进行写响应；
> - `rc.request()` → 拿 `HttpServerRequest`（取路径参数、body）；
> - `rc.getBodyAsJson()` / `rc.pathParam("id")` → 常用取值入口。

> [!note] 补充：Router / Route 速查表（原文只描述了 GET）
> | API | 作用 |
> |---|---|
> | `Router.router(vertx)` | 创建 Router |
> | `router.get(path)` / `post` / `put` / `delete` | 定义 REST 方法路由 |
> | `router.route().path("/api/*")` | 通配路由 |
> | `route.handler(Handler<RoutingContext>)` | 绑定处理器 |
> | `rc.response().putHeader(k, v).end(body)` | 设响应头并返回 |
> | `RoutingContext.next()` | 交给下一个匹配路由 |
> | `router.route().failureHandler(...)` | 统一异常处理 |
> | `BodyHandler.create()` | **必须挂载**，否则 `getBodyAsJson()` 拿不到 POST body |

> [!warning] 易错点
> 路由匹配**按注册顺序**执行；把通配路由（`/api/*`）注册在具体路由之前，会**把具体路由全部吃掉**。

### 7.2 Adding Router to Server

- **增加 Router 到 HTTP Server**。
- 加入了 **`requestHandler(router::accept)`** 方法。
- 这个方法**声明 server 会在请求到达时调用 router 的 `accept()` 方法**。
- 之后进行测试。

> [!note] 核心结论：一行代码的"接管"关系
> ```java
> server.requestHandler(router::accept);   // HTTP Server 把请求全权交给 Router
> ```
> Router 之所以能作为 request handler，是因为 **`Router` 实现了 `Handler<HttpServerRequest>`，`accept(...)` 就是它的处理入口**。这也是从"裸 HTTP Server"（第 6 节）升级到"REST WS"（第 7 节）的**唯一改动点**。

> [!warning] 易错点
> 新老版本 API 差异：`router::accept` 是 Vert.x 3.x 的写法；**Vert.x 4.x 起推荐 `server.requestHandler(router)`**，两者等价但方法引用目标不同。看旧文章时不要照抄。

## 8. Packaging Vert.x Application

原文要点：

| 要点 | 说明 |
|---|---|
| 打包插件 | 使用 **Maven Shade plugin** |
| `Main-Verticle` | **声明应用的启动点** |
| `Main-Class` | **表示用于创建 Vertx 并部署 Main-Verticle** |

> [!note] 核心考点：两个 manifest 属性的分工
> - **`Main-Verticle`** = Vert.x 约定的配置项，值为**入口 Verticle 的全限定类名**（如 `com.example.MainVerticle`）。运行后由 Vert.x **自动创建 Vertx 实例并部署它**，因此用户代码里不必写 `Vertx.vertx()`。
> - **`Main-Class`** = JAR 规范的标准属性，值为 **`io.vertx.core.Launcher`**（Vert.x 提供的启动器），它负责读 `Main-Verticle` 并部署。
>
> 一切的基础是 **Maven Shade plugin** 把依赖打进一个 **fat jar（uber-jar）**，运行时才有全部类可用。

> [!note] 补充：`pom.xml` 关键片段
> ```xml
> <plugin>
>   <groupId>org.apache.maven.plugins</groupId>
>   <artifactId>maven-shade-plugin</artifactId>
>   <version>3.5.0</version>
>   <executions>
>     <execution>
>       <phase>package</phase>
>       <goals><goal>shade</goal></goals>
>       <configuration>
>         <transformers>
>           <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
>             <manifestEntries>
>               <Main-Class>io.vertx.core.Launcher</Main-Class>
>               <Main-Verticle>com.example.MainVerticle</Main-Verticle>
>             </manifestEntries>
>           </transformer>
>           <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
>         </transformers>
>         <artifactSet/>
>         <outputFile>${project.build.directory}/${project.artifactId}-fat.jar</outputFile>
>       </configuration>
>     </execution>
>   </executions>
> </plugin>
> ```
> 运行：`java -jar target/xxx-fat.jar -conf conf.json`。

> [!warning] 易错点
> 用 Shade 打包 Vert.x 常常会丢 **META-INF/services**（SPI 文件，如事件总线编解码器、JDBC 驱动），必须加 `ServicesResourceTransformer`，否则运行时报 `No message codec` / `No suitable driver` 这类诡异错误。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Vert.x 的三个核心特征是什么？（开源、响应式、多语言）
> 2. Vert.x 的主要用途？（创建 RESTful Web Service）
> 3. 应用的基本组成单位叫什么？它们之间靠什么通信？（Verticle / Event Bus）
> 4. 创建 Verticle 必须继承哪个接口？实际开发中继承哪个抽象类？
> 5. Verticle 在收到消息前处于什么状态？（休眠/空闲，不占线程）
> 6. 消息发送后控制权归谁？（发送者，可继续其他任务）
> 7. 处理结果以什么形式返回？（Future 或 callback）
> 8. `start()` 何时被调用？它的参数有什么用？（部署时被调用；Future 用于上报异步部署状态）
> 9. `stop()` 何时被调用？
> 10. `listen()` 的回调参数类型是什么？成功/失败分别调什么？（`AsyncResult<HttpServer>` / `future.complete()` / `future.fail()`）
> 11. HTTP 端口配置从哪个文件、用什么方法读取？（`conf.json` / `config().getInteger()`）
> 12. 把 Router 挂到 HTTP Server 上的那一行怎么写？它的含义是什么？
> 13. `Main-Class` 和 `Main-Verticle` 分别承担什么职责？
> 14. 打包用什么插件？为什么需要处理 META-INF/services？

## 相关笔记

- **Vert.x**
- **响应式编程**
- **事件驱动**
- [[Netty]]
- **Event Bus**
- **Future**
- **RESTful**
- [[Maven]]
- **异步编程**
- [[微服务]]
- Eclipse Vert.x 与 Spring WebFlux 对比
