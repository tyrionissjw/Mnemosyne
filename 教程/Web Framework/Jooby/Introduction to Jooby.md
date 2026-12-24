---
title: "Introduction to Jooby"
source: "7773f2da32d5a902.txt"
author: ""
tags:
  - Java/Web框架
  - Java/REST
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 1263
---

# Introduction to Jooby

> [!abstract] 全文主线
> 一篇 **Jooby** 微框架上手教程，主线是**搭一个 Web 应用的七个动作**：
> **应用结构 → Maven archetype 建骨架 → 启服务 → 写路由 → 写 MVC 控制器 → 静态文件与表单 → Filter 与 Session**。
> 一句话定位：Jooby = **可扩展的微型 Web 框架**，运行在 **NIO web server** 之上，**默认支持 [[Netty]] / **Jetty** / Undertow** 三种服务器可插拔。
> 它的两个最值得记的特性：**① 请求参数一律表示为 `Mutant` 类型，可自由转换；② Request 接口能把 form 直接绑定成 POJO，无需手工转型。**

> [!warning] 语料说明
> 语料为纯文本大纲，**原文代码块全部丢失**（pom、路由代码、form POJO、filter 实现等均无正文）。
> 补充出来的坐标、代码、API 一律置于 `> [!note] 补充` 块中，不与原文混淆。

> [!tip] 复习建议
> 这篇的 90% 考点集中在 **4.2 的路由参数处理**（`Mutant`、路径参数、"固定前缀" 写法）和 **4.5 的表单绑定**（`enctype` 这个硬性前提）。其余小节记目录即可。

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 1 | 概述 | 微框架、NIO、Netty/Jetty/Undertow |
| 2 | Application Architecture | `public/` 静态资源、`conf/` 配置 |
| 3 | Maven Dependency | Maven archetype |
| 4.1 | Initiating the Server | 内置 server、默认 8080、匿名初始化块 |
| 4.2 | Implementing the Router | `Mutant`、path 参数、前缀映射 |
| 4.3 | Implementing MVC Pattern Controller | `@GET` / `@POST` / `@PUT` / `@DELETE` |
| 4.4 | Handling Static Content | `public` 目录自动映射 |
| 4.5 | Handling Form | 自动绑 POJO、`enctype` |
| 4.6 | Implementing a Filter | 全局 filter（按路径） |
| 4.7 | Session | in-memory / cookie-based、`application.secret` |

---

## 1. 概述

- **Jooby** 是一个**可扩展的微型 Web 框架（micro web framework）**。
- 它**基于 NIO web server**（非阻塞 I/O 的服务器）。
- **默认情况下，Jooby 支持三种服务器：[[Netty]]、**Jetty**、Undertow**。

> [!note] 核心考点
> "基于 NIO" + "服务器可插拔" 是 Jooby 与 [[Spring Boot]]（默认 Tomcat/自研）在形态上的最大区别：**换服务器=换依赖，不改代码**。复习时记住三选一的依赖关系：`jooby-netty` / `jooby-jetty` / `jooby-undersow`。

> [!warning] 易错点
> 至少要**显式引入其中一个服务器依赖**，否则应用没有底层容器，启动即失败；**同时引入多个**也会因运行时选择不明确而出问题。

## 2. Application Architecture

**Jooby 应用的结构**（关键约定优于配置）：

| 目录 | 用途 |
|---|---|
| **`public`** 文件夹 | 放置**静态文件**，如 **css / js / html** 等 |
| **`conf`** 文件夹 | 放置**配置文件** |

> [!note] 关键结论
> 这是典型的**约定式目录布局**：放对位置就能生效，**不需要写一行映射代码**（见 4.4）。
> 常见配套约定还有：`conf/application.conf`（主配置，见 4.7 的 `application.secret`）、`conf/application.conf` 可按 `--`（profile）区分环境。

## 3. Maven Dependency

- Jooby **有一个 Maven archetype**，可**通过它生成程序骨架**。

> [!warning] 原文此处缺失
> 具体的 `archetypeGroupId` / `archetypeArtifactId` / 版本号在抽取中丢失，不做伪造。

> [!note] 补充：两种建项目方式（复习用）
> 1. **archetype 脚手架**：`mvn archetype:generate -DarchetypeGroupId=io.jooby -DarchetypeArtifactId=jooby-archetype -DarchetypeVersion=<ver>`，交互式填写 groupId/artifactId 后即生成含 `public/`、`conf/`、`App.java` 的骨架。
> 2. **手写 starter**：依赖核心 `io.jooby:jooby` + 一个服务器（如 `io.jooby:jooby-netty`），适合已有 pom 的项目。
>
> 另有 ** starter 站点**可在线勾选模块导出 zip，本质也是模板生成。

## 4. Building an Application

### 4.1 Initiating the Server

- **启动一个内置 server**（内嵌服务器，无需外部容器）。
- **一旦启动，server 默认端口为 8080**。
- **也可通过在类的匿名初始化块中修改这些配置**。

> [!note] 核心考点：匿名初始化块 = Jooby 的"配置区"
> Jooby 应用的主体形态通常是：
> ```java
> public class App extends Jooby {
>     {                       // ← 匿名（实例）初始化块，所有路由/配置写在这里
>         port(8081);         // 修改默认端口
>     }
>     public static void main(String[] args) {
>         runApp(args, App::new);
>     }
> }
> ```
> **为什么用 `{ ... }` 而不是构造器？** 因为它不是构造器，不受继承/重载限制，写起来像 DSL——这是 Jooby「脚本式路由」风格的来源。面试/复习时抓住"实例初始化块即路由定义区"这一点。

### 4.2 Implementing the Router

原文要点：

1. **创建路由**（包括 **POST 请求路径的路由**）。
2. **默认情况下，所有的请求参数类型转换为 `Mutant`**；**可以通过它将其转换为任何基本类型**。
3. **也可以检查 URL 中的参数**。
4. **映射以固定前缀开头的参数**（例如以 `"uid:"` 开头的参数）。

> [!note] 关键概念：`Mutant` 是什么
> `Mutant`（Jooby 的接口 `Mutable` / 类型 `Mutant`）是 Jooby 对**"尚未确定类型的请求参数"的统一包装**：默认值、路径参数、表单值进来的都是它，再按需转 `int` / `long` / `boolean` 等基本类型。
> 好处：**不需要预先声明类型**，也不需要到处 try-catch 转换异常。

> [!note] 补充：路由编写速查
> ```java
> get("/hello", ctx -> "Hello");
> get("/user", ctx -> "Uid: " + ctx.query("uid").value());
> post("/save", ctx -> { /* 处理提交 */ return ctx.getRequest().getBody(String.class); });
> ```
> 参数相关：
> | 写法 | 含义 |
> |---|---|
> | `ctx.query("name")` | 取查询参数，返回 `Mutant` |
> | `ctx.path("id")` | 取路径参数（URL 中的，如 `/user/:id`） |
> | `.value()` / `.value(String.class)` / `.intValue()` / `.longValue()` / `.booleanValue()` | 从 `Mutant` 转具体类型 |
> | `"uid:" + ctx.query("id").value()` | 原文所谓"以固定前缀开头的参数"映射——给值加 `"uid:"` 前缀 |
>
> **路由 DSL**：`get/post/put/delete/patch(path, handler)`；组合路由可用 `path("/api", () -> { get(...); post(...); })`。

> [!warning] 易错点
> `Mutant` 取值时若参数缺失，走的是**默认值/空值**语义而非立即抛异常；因此**必须做存在性校验**（如 `ctx.query("id").isMissing()` 或给默认值），否则容易把 `null` 带进业务逻辑。

### 4.3 Implementing MVC Pattern Controller

- **处理一个针对 `/hello` URL 的请求**。
- **也可在方法上使用其他注解 `@POST`、`@PUT`、`@DELETE`**（即除默认 GET 外的其余 HTTP 方法注解）。

> [!note] 核心结论：脚本式路由（4.2）与注解式控制器（4.3）是两条平行路线
> | 方式 | 写法 | 适用 |
> |---|---|
> | **动态/脚本路由** | 在初始化块里 `get("/hello", ctx -> ...)` | 小服务、快速原型（**Jooby 的特色**） |
> | **MVC 控制器** | 类 + 方法加 `@GET` / `@POST` / `@PUT` / `@DELETE` 注解 | 结构化、接近 **Spring MVC** 习惯 |
>
> 两种路线**可以在同一个应用里混用**：先 `route(...)`/`use(...)` 挂载控制器类，其余仍用脚本路由。

> [!note] 补充：MVC 控制器形态
> ```java
> public class MyController {
>     @GET("/hello")
>     public String hello() { return "Hello Jooby"; }
>     @POST("/save")
>     public Result save(MyPojo pojo) { ... }
> }
> ```
> 挂载：`use(new MyController());`

### 4.4 Handling Static Content

- **将静态文件放在 `public` 目录下**，server **会通过相应代码自动映射 URL 与它们的关系**。

> [!note] 关键结论：零配置静态资源
> `public/style.css` 自动对应 `GET /style.css`；`public/index.html` 自动对应根路径 `/`。
> 原因是第 2 节的目录约定 + 内建静态处理器（不必手写 `assets("/*", "/public")` 之类的配置，虽然也支持手工指定）。
> 典型还会FTP到 classpath 上的默认欢迎页与 favicon。

> [!warning] 原文缺失
> 原文所述的"自动映射代码"在抽取中丢失；结论（放 `public/` 即可）不受影响。

### 4.5 Handling Form

原文要点：

1. **Jooby 的 `Request` 接口默认可处理任何 form 对象，而无需手动类型转换**。
2. 示例：假设一个关于**员工信息**的 form。
3. 步骤：**定义 POJO → Form（HTML）→ POST 映射**。
4. **注意：在 HTML 请求上，必须将 `enctype` 设置为 `application/x-www-form-urlencoded`，框架才能自动转换请求到 POJO 上**。
5. **也可过滤文件**（即处理时需要区分普通字段与文件）。

> [!note] 核心考点（本节最重要的一条）
> ```html
> <form action="/submit" method="post" enctype="application/x-www-form-urlencoded">
> ```
> **不写这个 `enctype`，自动绑定到 POJO 就会失败**（浏览器一般默认就是它，但显式写是硬性前提；一旦表单带文件上传，enctype 会变成 `multipart/form-data`，行为随之改变）。
> 绑定发生的层面是 **`Request` 接口**——它对 form 的处理结果是直接给出目标类型的对象，**不需要 `request.getParameter()` + 手工 parse**。

> [!note] 补充：表单处理完整链路
> 1. **定义 POJO**（员工信息示例）：字段与表单 `name` 一致，提供无参构造 + setter（或构造器绑定）。
> 2. **写 HTML 表单**：`<form>` 的 `enctype` 必须为 `application/x-www-form-urlencoded`。
> 3. **写 POST 映射**：`post("/submit", ctx -> ctx.form(Employee.class))` 之类，直接得到 POJO 实例。
> 4. **过滤文件**：表单实际是 multipart 时，需要先判断/提取文件字段，再绑定普通字段。

> [!warning] 易错点
> POJO 字段名与表单 `name` **必须一致**（区分大小写），否则绑定后得到全是 null 的"空对象"，而且**不报错**——这类隐性失败很难查。

### 4.6 Implementing a Filter

- **可基于路径定义全局 filter**。
- 两部分：**Filter 实现**、**Handler 实现**。

> [!note] 核心结论
> Jooby 里的 **filter ≈ 在指定（或全部）路径上生效的前置/环绕处理器**，用法与 [[Servlet]] 的 `Filter` 类似，职责是鉴权、日志、跨域等横切逻辑。
> 定义方式：在初始化块里用 `before(path, handler)` / `after(...)` / `decorator(...)` 之类的方式按路径挂载。

> [!note] 补充：典型写法
> ```java
> {
>     before("/*", ctx -> {          // 全局前置：所有路径
>         ctx.setRequestId(UUID.randomUUID().toString());
>     });
>     before("/admin/*", ctx -> {    // 按路径：仅后台
>         if (ctx.session().get("role").toOptional(String.class).isEmpty()) {
>             throw new UnauthorizedException();
>         }
>     });
> }
> ```
> `Handler` 的实现通常是实现 `Route.Handler` 接口或直接用 lambda；**filter 与 handler 的区别在于注册方式**（`before/after` vs `get/post`）。

### 4.7 Session

原文要点：

1. **Jooby 有两种 session 模式：in-memory 与 cookie-based**。
2. **对于 in-memory**：**可使用任何缓存技术存储 session**，如 **EhCache、Guava、HazelCast、Cassandra、Couchbase、Redis、MongoDB、Memcached**。
3. 示例：**实现基于 Redis 的 session**。
4. **使用相应代码启用 session 管理**。
5. **对于 cookie-based 的 session**：**把上面代码的第 2 行换成 `cookieSession()`**。
6. **如果选择基于 cookie 的方式，必须在 `application.conf` 文件中声明 `application.secret`**（原文给出了写法）。
7. **每个 cookie 会用该 secret key 签名，这个 key 是一组随机数**。

> [!note] 核心考点：两种 Session 的取舍（背这张表）
> | 模式 | 存储位置 | 服务端状态 | 特点 | 适用场景 |
> |---|---|---|---|---|
> | **in-memory** | 服务端（内存 / 缓存集群） | **有状态** | 可存大数据；可选 8 种缓存实现（EhCache、Guava、HazelCast、Cassandra、Couchbase、Redis、MongoDB、Memcached） | 需要水平扩展时用 Redis 等外部缓存 |
> | **cookie-based** | 浏览器 Cookie | **无状态** | **必须用 `application.secret` 签名**；容量受限（Cookie ≤ 4KB） | 轻量session、avoid服务端存储 |
>
> **签名的作用**：客户端改不动 Cookie——改了签名就对不上，服务端会拒绝。**key 必须是随机数**（足够长），泄露等于会话可被伪造。

> [!note] 补充：配置写法
> ```java
> {
>     session(SessionStore.redis(redisClient));   // ① in-memory(外部缓存) 版第 2 行
>     // session(cookieSession());                // ② cookie-based：换成这一行
> }
> ```
> ```hocon
> # conf/application.conf
> application.secret = "<一长串随机字符串>"
> ```
> 注意：**`application.secret` 必须配置，否则 cookie-based session 启动即报错**。

> [!warning] 易错点
> - **别把 `application.secret` 提交进公开仓库**，且不同环境应使用不同值；
> - **重启即失效**是 in-memory（纯内存模式）的典型症状，要持久化需换成 Redis/Mongo 等外部存储；
> - cookie-based 模式下往 session 塞**大对象**会突破 4KB 上限而被丢弃。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Jooby 的定位是什么？默认支持哪三种服务器？
> 2. `public` 目录和 `conf` 目录各放什么？
> 3. 用什么方式快速生成项目骨架？（Maven archetype）
> 4. server 启动后的默认端口是多少？在何处修改配置？
> 5. 所有请求参数默认会被转成什么类型？如何转成基本类型？
> 6. URL 中的参数如何取？"以固定前缀开头"的参数映射指什么？
> 7. MVC 控制器上支持哪些 HTTP 方法注解？
> 8. 静态资源放哪个目录就会被自动映射？
> 9. 表单自动绑定 POJO 的**硬性前提**是什么？（`enctype=application/x-www-form-urlencoded`）
> 10. Jooby 的 Request 接口对 form 的核心优势？
> 11. 两种 Session 模式分别是什么？各自的代表实现有哪些？
> 12. cookie-based session 必须在配置文件里配什么？它的作用是什么？
> 13. 从 in-memory 切到 cookie-based，代码上改哪一行？
> 14. 为什么 `application.secret` 必须是随机数？

## 相关笔记

- **Jooby**
- [[Netty]]
- **Jetty**
- **Undertow**
- [[NIO]]
- **Spring MVC**
- **Session**
- [[Redis]]
- [[Maven]]
- **RESTful**
- [[缓存]]
