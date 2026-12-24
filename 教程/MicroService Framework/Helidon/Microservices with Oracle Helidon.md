---
title: "Microservices with Oracle Helidon"
source: "177137551cc7212a.txt"
author: ""
tags:
  - Java/微服务
  - Java/Web框架
  - 微服务/配置与安全
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1466
---

# Microservices with Oracle Helidon

> [!abstract] 全文主线
> 一篇 **Helidon**（Oracle 的 Java 微服务框架）入门教程，主线是**"选型 → 起服务 → 配配置 → 写路由 → 加安全"**：
> **认识两种编程模型（`Helidon SE` / `Helidon MP`） → `WebServer` + [[Netty]] 依赖 → `Config` API → `Routing` API → Security（HTTP Basic）**。
> 一句话定位：Helidon 微服务**本质就是一个普通 **Java SE** 应用**，`main()` 起来一个轻量 HTTP 服务器，**不需要外部应用服务器**。

> [!warning] 语料说明
> 语料为纯文本大纲，**所有代码块（`pom.xml`、`application.properties`、路由与安全示例）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / 配置项，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!tip] 复习建议
> 三个必背点：**① `Helidon SE`（响应式、轻量）vs `Helidon MP`（MicroProfile 标准、Java EE 可移植）的取舍；② `WebServer` 是 SPI，必须引 Netty 实现，否则报错；③ Config 的默认加载顺序四件套 + 环境变量/系统属性可覆盖默认行为**。

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 1 | 概述 | Java 微服务框架 |
| 2 | Programming Model | Helidon SE / Helidon MP |
| 3.1 | Setting up the WebServer | `WebServer.create`、随机端口、SPI、`NettyWebServer` |
| 3.2 | The Config API | `application.properties`、`Config.get()`、yaml/conf/json 顺序、环境变量覆盖、git/etcd、自定义源 |
| 3.3 | The Routing API | `RequestPredicate`、匹配条件、`Service`、`register()`、JSON |
| 3.4 | Security | HTTP Basic、`Security` 实例、编程式/配置式、`application.yml` |

---

## 1. 概述

- **Helidon 是一个 Java 微服务框架**（由 Oracle 开发）。

> [!note] 补充：同期竞品坐标（原文只给定位，便于横向复习）
> | 框架 | 特点 |
> |---|---|
> | **Helidon** | Oracle 出品，**双模型（SE / MP）**，轻量、起步快 |
> | [[Spring Boot]] / Spring Cloud | 生态最全 |
> | Quarkus | 面向 GraalVM 原生镜像，启动极快 |
> | Micronaut | 编译期 DI，低内存 |
> | **Vert.x** | 底层响应式内核（Helidon SE 早期版本亦构建于其类之上） |

## 2. Programming Model

原文要点：

1. **目前，框架支持两种编程模型用于微服务：`Helidon SE` 和 `Helidon MP`**。
2. **`Helidon SE` 被设计为一个微服务框架，可支持 responsive/reactive 编程模型**。
3. **`Helidon MP` 是一个 Eclipse MicroProfile 运行时**，它**允许 Java EE 以 portable（可移植）的方式运行微服务**。
4. **Helidon 微服务是一个 Java SE 应用，它可以启动一个简单的 HTTP 服务器**。

> [!note] 核心考点：SE vs MP 的取舍（必背）
> | 维度 | **Helidon SE** | **Helidon MP** |
> |---|---|---|
> | 定位 | 微服务框架，**支持响应式编程模型** | **Eclipse MicroProfile 运行时** |
> | 风格 | 函数式 / 显式路由（见 3.3 `Routing` API） | **声明式注解**（JAX-RS `@Path`、CDI `@Inject`、MP Config 等） |
> | 适用人群 | 想完全掌控、追求轻量与响应式的人 | **来自 Java EE / Jakarta EE 背景**、需要**可移植性**的团队 |
> | 迁移成本 | 较高（要手写路由） | **低**（已有 JAX-RS/CDI 技能可直接迁移） |
> | 依赖体量 | 更小 | 更大（含 MicroProfile 栈） |
>
> 判据一句话：**团队熟 Java EE → MP；追求轻量/响应式控制力 → SE。**

> [!note] 关键结论
> "Java SE 应用"这几个字很关键：**没有 `web.xml`、没有 WAR、没有外部容器**，`main()` 直接 `run`；这也解释了 3.1 为什么要在 `main()` 里 `WebServer.create(...)`，以及为什么"缺少运行时实现"会直接报错（没有容器替你补依赖）。

> [!warning] 易错点
> 把 Helidon SE 和 MP **混着用**（既写 `Routing` 又写 JAX-RS 注解而不引入 MP 依赖）是最常见的起步错误——**两者是二选一的运行时，不是可选插件**。

## 3. Helidon SE

> [!tip] 本节定位
> Helidon SE 的四个部件：**WebServer（服务器）+ Config（配置）+ Routing（路由）+ Security（安全）**。它们的组合方式在 3.4 最后一句点明：**用 Security 配置去创建 Web Server**。

### 3.1 Setting up the WebServer

原文要点：

1. **可使用两种方式创建一个 web 应用**：
   - **`WebServer.create(serverConfig, routing)`**
   - **`WebServer.create(routing)`** —— **最后一种使用一个随机端口**（即不传 serverConfig 时）。
2. **如果在 `main` 方法中运行上面代码，会报错**。
3. 原因：**`WebServer` 实际上是一个 SPI，需要提供一个运行时实现**；**Helidon 提供 `NettyWebServer` 实现，基于 Netty Core**；**加入 Netty 依赖**。
4. **再次运行成功**。

> [!note] 核心考点（最高频）：为什么要引 Netty 依赖
> `WebServer` **只是一个 SPI 接口**——它定义了"如何起一个服务器"的抽象，**本身不含实现**。真正的实现类是 **`NettyWebServer`**（基于 [[Netty]] Core）。
> 因此：
> - **不引实现依赖 → `main()` 直接报错**（找不到 WebServer 实现）；
> - **引了 `helidon-webserver-netty` → 运行成功**。
>
> 这正是 **SPI**（Service Provider Interface）机制的教科书式案例：接口在 API 模块，实现在 provider 模块，运行时靠 `ServiceLoader` 发现。

> [!note] 补充：坐标与最小程序
> ```xml
> <dependency>
>     <groupId>io.helidon.webserver</groupId>
>     <artifactId>helidon-webserver</artifactId>
> </dependency>
> <!-- 必须：WebServer 的运行时实现 -->
> <dependency>
>     <groupId>io.helidon.webserver</groupId>
>     <artifactId>helidon-webserver-netty</artifactId>
> </dependency>
> ```
> ```java
> public static void main(String[] args) {
>     Routing routing = Routing.builder()
>             .get("/", (req, res) -> res.send("Hello Helidon"))
>             .build();
>     WebServer ws = WebServer.create(routing)          // ① 随机端口
>             .start()
>             .await(Duration.ofSeconds(10));
>     System.out.println("port = " + ws.port());
> }
> ```
> 另一形态：`WebServer.create(serverConfig, routing)` 会按 `ServerConfiguration` 里的端口等配置创建。

> [!warning] 易错点
> - **`WebServer.create(routing)` 用随机端口**：容器化/测试友好，但**本地固定端口调试时记得用 serverConfig 指定**，否则每次端口都变。
> - `start()` 返回的是 `CompletionStage`，**必须等待**（如 `.await(...)`）；不等待的话 `main` 立刻结束，进程退出，服务就没了。

### 3.2 The Config API

原文要点：

1. **`Config` API 提供工具，用于从一个配置源读取配置**。
2. **Helidon SE 提供多种配置源的实现**，**默认是 `helidon-config`**，它**使用一个 `application.properties` 作为默认配置源**。
3. **使用默认 builder 创建并读取配置**。
4. **在 `src/main/resources` 创建 `application.properties` 并包含键值**（内容丢失）。
5. **使用 `Config.get()` 方法读取值**。
6. **默认 builder 使用按如下顺序加载配置文件**：**`application.yaml` → `application.conf` → `application.json` → `application.properties`**。
7. **为了使用 yaml，需要加入相应依赖/属性**。
8. **默认，配置文件中的配置项可被环境变量和 Java 系统属性覆盖**；**可定制 builder 行为让这种覆盖失效**。
9. **除了从 classpath 中读取配置数据，也可以使用两个额外的配置源：git 和 etcd configs**，需要引入 **`helidon-config-git`** 和 **`helidon-config-etcd`**（原文写作 `helidon-git-etcd`，疑为笔误）。
10. **如果上述配置源都无法满足，也可自定义**，例如**从数据库读取配置**。

> [!note] 核心考点一：默认加载顺序（背下来）
> ```
> application.yaml  >  application.conf  >  application.json  >  application.properties
> ```
> **越靠前优先级越高**——即同名 key 以先加载到的为准。默认的 `helidon-config` 实现支持这四种，文件格式的选择只取决于你加了哪个对应的依赖。

> [!note] 核心考点二：覆盖优先级（容器的关键能力）
> 默认情况下：**环境变量** 和 **Java 系统属性（-Dxxx=yyy）** 可以**覆盖配置文件里的值**。
> 这是云原生应用的标准行为（12-factor 配置），也是 K8s ConfigMap/Secret 注入的基础。
> **可以通过定制 builder 关闭这个覆盖行为**（例如为了审计/安全，要求配置只能来自文件）。

> [!warning] 原文笔误标注
> 原文第 9 条写作 "**`helidon-git-etcd`**"，与 `helidon-config-git` 的命名风格不一致，应为 **`helidon-config-etcd`**。保留原文不作修改。

> [!note] 补充：Config 常用写法
> ```java
> Config config = Config.create();                 // 默认 builder：按上述顺序加载
> String appName  = config.get("app.name").asString().orElse("demo");
> int    appPort  = config.get("server.port").asInt().orElse(8080);
> ```
> - `config.get(key)` 返回 `ConfigValue`，用 `asString()/asInt()/asBoolean()/asList()` 转型，配 `.orElse()` 兜底。
> - **关闭覆盖**（让环境变量/系统属性失效）：用 `Config.builder()` 定制 sources 的顺序与类型，不加入 `EnvironmentVariables` / `SystemProperties` source。
> - **自定义源**：实现 `ConfigSource` 接口并在 builder 里 `withSources(...)` 注册——原文举的例子是**从数据库读配置**。
> - **外部/分布式源**：`helidon-config-git`（配置放 Git 仓库）、`helidon-config-etcd`（配置放 etcd，适合集群共享 + 监听变更）。

> [!question] 自测
> `application.yaml` 里 `server.port=8080`，但你启动时加了 `-Dserver.port=9090`，最终生效的是哪个？（**9090**——系统属性覆盖配置文件；前提是没有关闭覆盖行为。）

### 3.3 The Routing API

原文要点：

1. **`Routing` API 提供一种可以绑定 HTTP request 到 Java 方法的机制**。
2. **使用 `RequestPredicate` 或者匹配条件两种方式完成这种绑定**。
3. **也可通过继承 `Service` 作为 handler**。
4. 示例：**创建一个 model**（`Book`）。
5. **为这个 `Book` 模型创建 REST 服务，通过实现 `Service.update()`**。
6. **为了让 Media Type 作为 JSON，使用 `helidon-webserver-json` 依赖**。
7. **使用 `Routing` builder 的 `register()` 方法绑定根路径 `/books`，第二个参数是实现 `Service` 接口的类**。

> [!note] 核心考点：三种绑定方式的层级
> | 方式 | 写法 | 粒度 |
> |---|---|---|
> | **`RequestPredicate`** | `Routing.builder().get("/books", Handler::method)` 等（底层由谓词表达） | 单个请求模式 |
> | **匹配条件** | 用谓词组合（方法 + 路径 + 内容类型等） | 精确匹配 |
> | **实现 `Service` 接口** | **`class BookService implements Service { update(Routing.Rules rules) {...} }`** | **一组相关路由**（推荐组织 REST 资源） |
>
> 注册：`routingBuilder.register("/books", new BookService())` —— **第一个参数是根路径，第二个是 `Service` 实现类**。
> 在 `update(Routing.Rules rules)` 内部用 `rules.get("/", this::getAll).post("/", this::save)` 之类继续定义子路由。

> [!note] 关键结论：JSON 不是免费的
> 要让返回体走 **JSON media type**，**必须显式加入 `helidon-webserver-json` 依赖**——它提供 JSON 的读写支持（**JSON-P**/Jackson 集成）。忘了加，就得手工拼字符串 + 设 `Content-Type`。

> [!note] 补充：最小 Service 实现
> ```java
> public class BookService implements Service {
>     @Override
>     public void update(Routing.Rules rules) {
>         rules.get("/", this::getAllBooks)
>              .get("/{id}", this::getBook)
>              .post("/", this::saveBook);
>     }
>     private void getAllBooks(ServerRequest req, ServerResponse res) { ... }
>     private void getBook(ServerRequest req, ServerResponse res) {
>         String id = req.path().param("id");
>         res.send(...);
>     }
> }
> ```
> ```xml
> <dependency>
>     <groupId>io.helidon.webserver</groupId>
>     <artifactId>helidon-webserver-json</artifactId>
> </dependency>
> ```

> [!warning] 易错点
> 忘记在 `Routing.builder()` 里 `register()` 这个 Service —— 路由不会被挂载，访问 `/books` 得到 404，而**编译完全正常**。

### 3.4 Security

原文要点：

1. **安全模块**（Helidon Security）。
2. 示例：**使用 HTTP Basic 认证**。
3. **首先，创建一个安全实例**，**可通过编程方式或配置方式**。
4. **编程**方式（代码丢失）。
5. **配置方式：在 `application.yml` 中定义**。
6. **为了加载上述配置**（需要相应 API）。
7. **也可通过使用 Security 配置去创建一个 Web Server**。
8. **测试：加入一些路径去校验**。

> [!note] 核心考点：两种创建 Security 实例的方式

> | 方式 | 载体 | 特点 |
> |---|---|---|
> | **编程式** | Java 代码 builder | 类型安全、可在 IDE 里跳转；改动需重编译 |
> | **配置式** | **`application.yml`** | 运维可改、便于多环境；需"加载配置"的动作把 yml 变成实例 |

> **HTTP Basic 认证**：浏览器/客户端在请求头带 `Authorization: Basic base64(user:pass)`；服务端校验通过才放行。测试时就是在路径上带上凭据去验证"有凭据 200 / 无凭据 401"。

> [!note] 补充：编程式骨架
> ```java
> Security security = Security.builder()
>         .addAuthenticationProvider(HttpBasicAuthProvider.builder()
>                 .addUser("admin", new char[]{'s','e','c','r','e','t'}, Set.of("ADMIN"))
>                 .build())
>         .build();
> ```
> **配置式**（`application.yml`）声明同样的 provider 与用户/角色，再用相应的 API **读取并构造 Security 实例**，最后**用该 Security 配置去创建 WebServer**（这正是原文第 6 句所说）——即 Server 与 Security 的绑定发生在**服务器构建阶段**，而不是在路由里临时判断。

> [!warning] 易错点
> - **HTTP Basic 只在 HTTPS 下才算安全**：凭据只是 base64 编码（**不是加密**），明文传输等于裸奔。
> - 角色/权限要在 Security 里同时定义并检查——只配了认证（authentication）没配授权（authorization），结果是"登录了就能访问一切"。
> - 测试时别忘了用 yml 需配套**对应格式的 config 依赖**（见 3.2：yaml 需要额外依赖，默认只保证 properties）。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Helidon 是什么？由谁主导？（Java 微服务框架 / Oracle）
> 2. 两种编程模型分别是什么？各自的核心定位？
> 3. Helidon MP 是哪套规范的运行时？它的最大价值是什么？
> 4. 为什么说 Helidon 微服务本质上是一个 Java SE 应用？
> 5. 创建 WebServer 有哪两种方式？哪一种使用随机端口？
> 6. 在 `main()` 里直接跑为什么会报错？怎么修复？
> 7. `WebServer` 与 `NettyWebServer` 是什么关系？
> 8. Config 的默认实现及其默认配置文件是什么？
> 9. Config builder 默认按什么顺序加载四种格式的文件？
> 10. 环境变量和系统属性能否覆盖配置项？如何关闭这种覆盖？
> 11. 除 classpath 外还支持哪些外部配置源？各自的 artifact 名？
> 12. 如何自定义配置源？原文举的例子是什么？
> 13. Routing 支持哪两种绑定 HTTP 请求的方式？
> 14. 想让返回体是 JSON，需要加什么依赖？
> 15. 用 Routing builder 注册 Service 的方法签名是什么？（`register(根路径, Service实现类)`）
> 16. 创建 Security 实例的两种方式分别是什么？配置式放在哪个文件？
> 17. HTTP Basic 的凭据是怎么编码的？为什么必须配合 HTTPS？

## 相关笔记

- **Helidon**
- [[微服务]]
- **Eclipse MicroProfile**
- **Java EE**
- **SPI**
- [[Netty]]
- **配置管理**
- **HTTP Basic认证**
- [[etcd]]
- **响应式编程**
- **RESTful**
- [[JSON]]
