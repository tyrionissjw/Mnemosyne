---
title: "Apache Meecrowave"
source: "ea4ec99ea8660ada.txt"
author: ""
tags:
  - Java/微服务框架
  - JAX-RS
  - CDI
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 666
---

# Building a Microservice with Apache Meecrowave

> [!abstract] 全文主线
> 一篇"用 Apache Meecrowave 搭微服务"的实操文，按顺序走完六步：
> **① `1.` 它是什么**（轻量级微服务框架，与 CDI / JAX-RS / JSON API 集成良好，**免去部署 Tomcat/GlassFish/WildFly 这类重型应用服务器**）→ **② `2.` Maven 依赖** → **③ `3.` 启服务**（`new Meecrowave().bake()`，支持热重载；自定义配置用 `Builder`）→ **④ `4.` REST 端点**（JAX-RS）→ **⑤ `5.` 单元测试**（OkHttp 客户端 + `MonoMeecrowave.Runner`）→ **⑥ `6.` 依赖注入**（CDI scope + `@Inject`）→ **⑦ `7.` 打包**（产出 `meecrowave-meecrowave-distribution.zip`）。
> 一句话记忆：**Meecrowave = 把 Tomcat + CDI + JAX-RS + JSON 塞进一个轻量 jar，"烤（bake）"一下就能跑。**

> [!info] 原文结构说明
> 语料保留了全部小节编号（`1 / 2 / 3 / 4 / 5 / 6 / 7`）与要点文字，但 **`2.` 的依赖文本、`7.` ② 的 zip 内容清单及各节示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；缺失内容按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 轻量级微服务框架；集成 CDI / JAX-RS / JSON API；免部署重型应用服务器 |
| 2 | Maven Dependency | 引入 `org.apache.meecrowave:meecrowave-core` |
| 3 | Starting a Simple Server | `new Meecrowave().bake()`；支持代码热重载；自定义配置用 Builder |
| 4 | REST Endpoints | 用 JAX-RS 创建 REST 端点 |
| 5 | Unit Testing | OkHttp 作客户端；`@RunWith(MonoMeecrowave.Runner.class)` + `@ConfigurationInject` |
| 6 | Dependency Injection | 给依赖类加特定 **scope**；用 `javax.inject.Inject` 注入 |
| 7 | Packaging the Application | 打包生成 `meecrowave-meecrowave-distribution.zip` |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **Meecrowave 是一个轻量级的微服务框架，和 CDI、JAX-RS、JSON API 集成很好。它还消除了部署诸如 Tomcat、Glassfish、WildFly 等重型应用服务器的麻烦。**

| 要素 | 说明 |
|---|---|
| 定位 | **轻量级的微服务框架（lightweight microservice framework）** |
| 集成良好 | **CDI**、**JAX-RS**、**JSON API** |
| 核心卖点 | **消除部署重型应用服务器的麻烦** |

**它替你免掉的是什么**（原文点名的三个"重型"服务器）：

| 传统做法 | Meecrowave 做法 |
|---|---|
| 写 war → 安装 Tomcat / GlassFish / WildFly → 部署 → 启动 | **直接 `main()` 里 `bake()`**，内嵌容器启动 |
| 服务器与应用的生命周期分离 | **应用即服务器**，一个 jar 搞定 |
| 启动慢、占用大 | 轻量、启动快 |

> [!note] 核心考点：三个集成点
> | 技术 | 在 Meecrowave 中的角色 |
> |---|---|
> | **CDI**（Contexts and Dependency Injection，JSR 365） | **依赖注入**容器（本文第 6 节） |
> | **JAX-RS**（JSR 370） | **REST 端点**定义标准（本文第 4 节） |
> | **JSON API**（JSON-P / JSON-B） | **JSON 序列化/反序列化** |

> [!tip] 复习建议
> Meecrowave 出自 **Apache TomEE / OpenWebBeans** 团队（底层用 **Tomcat + OpenWebBeans(CDI) + CXF(JAX-RS) + Johnzon(JSON)**）。
> 它的定位是"**TomEE 的轻量自包含版**"：把 Java EE 的几个关键规范打包成一个可嵌入的小运行时，而不是一个应用服务器。

> [!warning] 易错点
> Meecrowave **不是** Spring Boot 的同类替代品那么简单——它是 **Java EE / Jakarta EE 规范栈**的轻量封装。
> 若你的技术栈基于 Spring（`@RestController`、`@Autowired`），Meecrowave 并不适用；它的注解体系是 **`@Path` + `@Inject`**。

---

### 2 Maven Dependency

> [!info] 说明
> 原文仅有 `2. Maven Dependency` 标题，**依赖文本在抽取中丢失**。以下为复习用补全。

> [!note] 补充：Maven 坐标
> ```xml
> <dependency>
>     <groupId>org.apache.meecrowave</groupId>
>     <artifactId>meecrowave-core</artifactId>
>     <version>1.2.13</version>
> </dependency>
> ```
> | 要素 | 值 |
> |---|---|
> | groupId | `org.apache.meecrowave` |
> | artifactId | **`meecrowave-core`** |
> | 传递依赖 | 内含 **Tomcat**（Servlet 容器）、**OpenWebBeans**（CDI）、**CXF**（JAX-RS）、**Johnzon**（JSON-P/JSON-B） |
>
> 测试期常用附加依赖：
> ```xml
> <!-- 单元测试客户端（本文第 5 节使用） -->
> <dependency>
>     <groupId>com.squareup.okhttp3</groupId>
>     <artifactId>okhttp</artifactId>
>     <version>4.12.0</version>
>     <scope>test</scope>
> </dependency>
> <dependency>
>     <groupId>org.junit.vintage</groupId>
>     <artifactId>junit-vintage-engine</artifactId>
>     <version>5.11.0</version>
>     <scope>test</scope>
> </dependency>
> ```

> [!warning] 易错点
> 引入 `meecrowave-core` 会传递带进**一整套 Java EE API**（Servlet、CDI、JAX-RS、JSON）。
> 若项目中另有其他版本的这些 API（例如显式引了 `javax.servlet-api` 且 scope 不是 `provided`），**极易发生 jar 冲突 / 类加载异常**。
> 对策：让 Meecrowave 统一管理这些依赖，不要额外重复引入。

---

### 3 Starting a Simple Server

> [!note] 原文要点（原样保留）
> ① **创建一个 Meecrowave 实例，并且调用 `bake()` 方法。另外，它支持自动重新加载 code changes。**
> ② **上述方式创建的 server 是默认配置，如果需要自定义配置，使用 builder 创建 Meecrowave 实例。**

#### ① 默认配置启动

```java
// 补充：最简单的启动方式
public class Main {
    public static void main(String[] args) {
        // 创建一个 Meecrowave 实例，并调用 bake()
        try (Meecrowave meecrowave = new Meecrowave()) {
            meecrowave.bake();       // 启动内嵌容器
            // 服务已在默认端口（8080）监听
        }
    }
}
```

| 要素 | 说明 |
|---|---|
| 创建 | `new Meecrowave()` —— **默认配置**（默认 HTTP 端口 **8080**） |
| 启动 | **调用 `bake()` 方法** |
| 附加能力 | **支持自动重新加载 code changes**（热重载：改代码后自动生效，不必重启） |
| 关闭 | `Meecrowave` 实现 `AutoCloseable`，可用 **try-with-resources** |

> [!note] 核心考点："bake"（烤）这个动词
> Meecrowave 的 API 命名走"微波炉"隐喻：**`bake()` = 把服务烤起来（启动）**。
> 全文最该记住的一行代码就是 `new Meecrowave().bake();`。

#### ② 自定义配置（用 Builder）

> [!note] 原文要点
> 默认方式配不了自定义项；**需要自定义配置时，使用 builder 创建 Meecrowave 实例**。

```java
// 补充：用 Builder 自定义配置
Meecrowave.Builder builder = new Meecrowave.Builder();
builder.setHttpPort(8081);                 // 改端口
builder.setHost("0.0.0.0");                // 绑定地址
builder.setWebResourceCached(false);
builder.setJsonpBufferSize(20);
builder.setTomcatScanning(true);
// ... 其他配置项

try (Meecrowave meecrowave = new Meecrowave(builder)) {
    meecrowave.bake();
}
```

| 对比 | 默认方式 | Builder 方式 |
|---|---|---|
| 构造 | `new Meecrowave()` | `new Meecrowave(Meecrowave.Builder)` |
| 配置来源 | **默认配置**（端口 8080 等） | **自定义配置**（`setXxx()` 逐个覆盖） |
| 适用 | 快速演示 / 测试 | 生产、需要改端口/路径/扫描策略等 |

**常用配置项（补充）**：

| 配置方法 | 含义 |
|---|---|
| `setHttpPort(int)` | HTTP 端口（默认 **8080**） |
| `setHttpsPort(int)` | HTTPS 端口 |
| `setHost(String)` | 绑定主机 |
| `setContext` / `setWebXml(String)` | 上下文路径 / web.xml |
| `setTomcatScanning(boolean)` | 是否扫描注解（关闭可加速启动） |
| `setUseShutdownHook(boolean)` | JVM 退出时自动停服务 |
| `setJsonpBufferSize(int)` | JSON 缓冲区大小 |

> [!warning] 易错点
> ① 忘了 `bake()` → 实例建了但**没有任何服务在监听**，客户端连接被拒。
> ② 热重载（自动重新加载 code changes）**依赖 IDE 的编译输出**：代码改动必须先被**编译成 class**，Meecrowave 才能探测到并重载。只改源码不编译不会触发。

---

### 4 REST Endpoints

> [!note] 原文要点（原样保留）
> **使用 JAX-RS 创建 REST Template。**

```java
// 补充：用 JAX-RS 定义 REST 端点
import javax.ws.rs.*;
import javax.ws.rs.core.MediaType;

@Path("/articles")                                   // 资源路径
@ApplicationScoped                                   // CDI scope（呼应第 6 节）
public class ArticleEndpoints {

    @Inject                                          // 依赖注入（第 6 节）
    private ArticleService articleService;

    @GET
    @Path("/{id}")
    @Produces(MediaType.APPLICATION_JSON)
    public Article getById(@PathParam("id") long id) {
        return articleService.findById(id);
    }

    @POST
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    public Article create(Article article) {
        return articleService.save(article);
    }
}
```

| JAX-RS 注解 | 作用 |
|---|---|
| `@Path("/xxx")` | 类上 = 资源基路径；方法上 = 子路径 |
| `@GET` / `@POST` / `@PUT` / `@DELETE` | HTTP 方法 |
| `@Produces(MediaType.APPLICATION_JSON)` | 响应内容类型（**JSON** ← 对应"JSON API 集成良好"） |
| `@Consumes(MediaType.APPLICATION_JSON)` | 请求体类型 |
| `@PathParam("id")` | 路径参数 |
| `@QueryParam("q")` | 查询参数 |

> [!note] 核心考点
> Meecrowave 内置 **Apache CXF** 作为 JAX-RS 实现、**Johnzon** 作为 JSON 实现，因此**无需任何额外配置**，标注 `@Produces(APPLICATION_JSON)` 就能自动把 POJO 转成 JSON。
> 这正是第 1 节"和 JAX-RS、JSON API 集成很好"的落地点。

> [!warning] 易错点
> REST 端点类必须被 CDI 或 JAX-RS **扫描到**（需要 beans.xml 或开启扫描）。
> 类没被注册时表现是 **404**，而非启动报错——排查方向是"扫描包路径"而不是"注解写错"。

---

### 5 Unit Testing

> [!note] 原文要点（原样保留）
> **使用 OKHTTP 作为客户端。**
> **设置 `@RunWith` 标记为 `MonoMeecrowave.Runner.class`，同样使用 `@ConfigurationInject` 注入配置项。**

```java
// 补充：Meecrowave 单元测试的标准形态
@RunWith(MonoMeecrowave.Runner.class)          // ① 用 MonoMeecrowave.Runner 启动内嵌服务
public class ArticleEndpointsTest {

    @ConfigurationInject                        // ② 注入 Meecrowave 的配置项
    private Meecrowave.Builder config;          // 可拿到实际端口等运行时配置

    @Test
    public void whenGetArticle_thenReturnsJson() throws Exception {
        OkHttpClient client = new OkHttpClient();   // ③ 使用 OkHttp 作为客户端

        Request request = new Request.Builder()
                .url("http://localhost:" + config.getHttpPort() + "/articles/1")
                .build();

        try (Response response = client.newCall(request).execute()) {
            assertEquals(200, response.code());
            assertEquals(MediaType.APPLICATION_JSON_VALUE,
                         response.header("Content-Type"));
        }
    }
}
```

| 要素 | 说明 |
|---|---|
| 测试运行器 | **`@RunWith(MonoMeecrowave.Runner.class)`** |
| 配置注入 | **`@ConfigurationInject`** —— 注入 Meecrowave 的配置项（如真实端口） |
| HTTP 客户端 | **OkHttp**（`OkHttpClient` + `Request` + `newCall().execute()`） |

**两个关键机制**：

| 机制 | 作用 |
|---|---|
| `MonoMeecrowave.Runner` | Meecrowave 提供的 **JUnit Runner**：在测试生命周期内**自动启动/停止一个内嵌 Meecrowave 实例**，无需手写 `bake()` 与 `shutdown()` |
| `@ConfigurationInject` | 把**实际生效的配置**（尤其**动态分配的端口**）注入测试字段，避免硬编码 8080 造成端口冲突 |

> [!warning] 易错点
> ① **不要硬编码端口**：测试并行执行时 8080 常被占用。用 `@ConfigurationInject` 拿真实端口（原文明确要求这样注入）。
> ② `@ConfigurationInject` 是 **Meecrowave 自己的注解**（非 CDI 的 `@Inject`），导错包会静默失效 → 注入字段为 null。
> ③ `MonoMeecrowave.Runner` 面向 **JUnit 4**；JUnit 5 需改用相应的扩展/手动启停。

---

### 6 Dependency Injection

> [!note] 原文要点（原样保留）
> ① **为了注入依赖到某个类，需要给依赖类注解一个特别的 scope。**
> ② **使用注解 `javax.inject.Inject` 注入 `ArticleService` 到 `ArticleEndpoints`。**

#### ① 给依赖类加 scope

```java
// 补充：依赖类必须标注一个 CDI scope，才能被容器管理并注入
import javax.enterprise.context.ApplicationScoped;

@ApplicationScoped                 // ① 特别的 scope：让该类成为 CDI bean
public class ArticleService {
    public Article findById(long id) { /* ... */ }
    public Article save(Article a)  { /* ... */ }
}
```

| 要点 | 说明 |
|---|---|
| 为什么需要 scope | **CDI 只管理"有 scope 的 bean"**。没有 scope 注解的类是普通 POJO，容器**不会**为它建实例，也就**无法注入** |
| 常用 scope | `@ApplicationScoped`（全应用单例）、`@RequestScoped`（每请求一个）、`@Dependent`（随宿主）、`@SessionScoped` |

#### ② 用 @Inject 注入

```java
// 补充：把 ArticleService 注入到 ArticleEndpoints
import javax.inject.Inject;

@Path("/articles")
@ApplicationScoped
public class ArticleEndpoints {

    @Inject                        // ② javax.inject.Inject
    private ArticleService articleService;

    @GET @Path("/{id}")
    public Article getById(@PathParam("id") long id) {
        return articleService.findById(id);
    }
}
```

> [!note] 核心考点
> 依赖注入的两步缺一不可：**① 依赖类标 scope（成为 bean）→ ② 使用方用 `javax.inject.Inject` 注入**。
> 原文明确：注入用的是 **`javax.inject.Inject`**（标准的 JSR 330 注解），**不是** Spring 的 `@Autowired`。

**常用 CDI 注解速查**：

| 注解 | 包 | 用途 |
|---|---|---|
| `@Inject` | `javax.inject` | 注入点 |
| `@ApplicationScoped` | `javax.enterprise.context` | 应用级单例 |
| `@RequestScoped` | `javax.enterprise.context` | 请求作用域 |
| `@Named` | `javax.inject` | 给 bean 命名（EL 中引用） |
| `@Produces` | `javax.enterprise.inject` | 工厂方法，生产 bean |
| `@Qualifier`（自定义） | `javax.inject` | 区分同类型多个实现 |

> [!warning] 易错点
> ① 忘了给 `ArticleService` 加 scope → 注入时抛 `UnsatisfiedResolutionException`（无可用 bean）。这是 CDI 最常见的错误。
> ② 用错 `@Inject` 的包（`com.google.inject.Inject` 或 Spring 的）→ **不会被 CDI 识别**，字段保持 null。
> ③ 字段注入要求类**本身也是 bean**（`ArticleEndpoints` 也要有 scope），否则注入不生效。

---

### 7 Packaging the Application

> [!note] 原文要点（原样保留）
> **将应用打包，一旦打包后，会创建一个 `meecrowave-meecrowave-distribution.zip` 文件。**
> ② **zip 文件包括**（清单在抽取中丢失）

```xml
<!-- 补充：Meecrowave Maven 插件 -->
<plugin>
    <groupId>org.apache.meecrowave</groupId>
    <artifactId>meecrowave-maven-plugin</artifactId>
    <version>1.2.13</version>
</plugin>
```

```bash
# 打包
mvn package
# 产出：target/meecrowave-meecrowave-distribution.zip
```

**文件名规律**（原文给出的是 `meecrowave-meecrowave-distribution.zip`）：

| 片段 | 含义 |
|---|---|
| `meecrowave` | 前缀 / artifactId |
| `meecrowave-distribution` | Maven 插件约定的 **distribution** 产物名 |
| `.zip` | 压缩包格式 |

> [!note] 补充：zip 文件通常包括什么（原文 ② 清单丢失，此处为标准内容）
> | 内容 | 说明 |
> |---|---|
> | **应用 jar / classes** | 你编译出的业务代码 |
> | **依赖库（lib/）** | 全部 runtime 依赖 |
> | **Meecrowave 运行时** | Tomcat + OpenWebBeans + CXF + Johnzon 等 |
> | **启动脚本** | `bin/` 下的 `start` / `stop` 脚本（含 Windows 版） |
> | **配置文件** | 端口、日志等默认配置 |
> | **README / LICENSE** | 说明与许可 |

```bash
# 补充：解压后启动
unzip meecrowave-meecrowave-distribution.zip
cd meecrowave-distribution
./bin/start       # 或 bin/start.bat（Windows）
```

> [!note] 核心考点
> 打包的意义：**产出一个自包含（self-contained）的分发包**——目标机器**只需有 JRE**，不需要预装 Tomcat/GlassFish/WildFly。这正是第 1 节"消除部署重型应用服务器的麻烦"的最终兑现。

> [!warning] 易错点
> 打包用的是 **Meecrowave 自己的 Maven 插件**（`meecrowave-maven-plugin`），不是 `maven-assembly-plugin` 或 Spring Boot 的 repackage。用错插件得不到 `*-distribution.zip`。

> [!question] 自测
> 1. Meecrowave 的三个集成技术与一个核心卖点？
> 2. 启动服务的一行核心代码是什么？
> 3. 默认端口是多少？如何自定义？
> 4. 热重载的前提是什么？
> 5. REST 端点用哪套注解？`@Inject` 用哪个包？
> 6. 依赖注入的两个必要步骤？
> 7. 忘了给依赖类加 scope 会报什么错？
> 8. 测试用的 Runner 与配置注入注解分别是什么？
> 9. 为什么不要硬编码端口？
> 10. 打包产物的文件名是什么？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 注解 | 作用 |
|---|---|
| `new Meecrowave()` | 默认配置创建实例 |
| `new Meecrowave(Meecrowave.Builder)` | 自定义配置创建实例 |
| **`meecrowave.bake()`** | **启动服务** |
| `meecrowave.close()` / try-with-resources | 停止服务 |
| `Meecrowave.Builder` | 配置构建器：`setHttpPort`、`setHost`、`setTomcatScanning`、`setUseShutdownHook` … |
| `@RunWith(MonoMeecrowave.Runner.class)` | 测试运行器，自动启停内嵌实例 |
| `@ConfigurationInject` | 注入生效配置（端口等）到测试字段 |
| `@Path` / `@GET` / `@POST` / `@Produces` / `@Consumes` | JAX-RS 端点注解 |
| `@ApplicationScoped` / `@RequestScoped` | CDI scope |
| `javax.inject.Inject` | JSR 330 注入 |
| `meecrowave-maven-plugin` | 打包插件 |

---

### 补充 B 启动流程与组件拼装

> [!note] 补充
> 帮助理解 `bake()` 背后做了什么。

```mermaid
flowchart LR
    A["new Meecrowave(Builder)"] --> B["bake()"]
    B --> C["启动内嵌 Tomcat<br/>（Servlet 容器）"]
    C --> D["初始化 OpenWebBeans<br/>（CDI 容器，扫描 scope 注解）"]
    D --> E["注册 CXF JAX-RS<br/>（扫描 @Path）"]
    E --> F["就绪：监听 httpPort"]
```

| 底层组件 | 职责 | 来源 |
|---|---|---|
| **Tomcat** | Servlet 容器 / HTTP 服务 | Apache Tomcat（嵌入） |
| **OpenWebBeans** | **CDI** 实现 | Apache OpenWebBeans |
| **CXF** | **JAX-RS** 实现 | Apache CXF |
| **Johnzon** | **JSON-P / JSON-B** 实现 | Apache Johnzon |

> [!note] 核心结论
> 第 1 节说的"和 CDI、JAX-RS、JSON API 集成很好"，技术上就是 **Meecrowave 预置并配置好了这四个组件**，你拿来即用、无需自己拼装。

---

### 补充 C 与同类框架对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 框架 | 技术栈 | 形态 | 与 Meecrowave 的关键差异 |
|---|---|---|---|
| **Apache Meecrowave** | **Java EE / Jakarta EE**（CDI + JAX-RS + JSON） | 轻量自包含 jar | 规范标准、无 Spring 依赖；生态小 |
| Spring Boot | Spring | fat jar | **生态最大**；注解体系完全不同（`@RestController` / `@Autowired`） |
| Quarkus | Jakarta EE（MicroProfile） | jar / native | 编译期增强、启动极快、支持 GraalVM 原生镜像 |
| Micronaut | 自研 DI | jar / native | 编译期 DI，低内存；非规范标准 |
| Helidon | Jakarta EE（MicroProfile） | jar | Oracle 出品，MicroProfile 实现 |
| Dropwizard | Jersey + Jetty | fat jar | 老牌轻量 REST 框架 |

**选型结论**：

1. 已在 **Java EE / Jakarta EE** 规范体系内，想要轻量自包含部署 → **Meecrowave**。
2. 要生态、要社区、要招人容易 → **Spring Boot**。
3. 要极致启动速度与原生镜像 → **Quarkus / Micronaut**。
4. Meecrowave 的现实定位：**TomEE 生态下的轻量选项**，适合已有 OpenWebBeans/CXF 经验的团队。

> [!warning] 易错点
> 别把 Meecrowave 当成"另一个 Spring Boot"来迁移项目——**注解、DI 容器、配置方式全部不同**，迁移等于重写。

> [!info] 记忆锚点
> 建议自己画一张"从代码到可运行分发包"的流程图：
> `加 meecrowave-core 依赖 → 写 @Path 端点 → 给依赖类加 scope → 用 @Inject 注入 → main 里 bake() → 测试用 MonoMeecrowave.Runner + OkHttp → mvn package 产出 *-distribution.zip`。
> 核心结论：**Meecrowave 的价值是"零应用服务器"——把 Java EE 的关键规范打包成自包含运行时，一行 `bake()` 就能起服务。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Meecrowave 的定位是什么？它免去了什么麻烦？
> 2. 它与哪三项技术集成良好？各自的职责？
> 3. Maven 依赖的 groupId 与 artifactId？
> 4. 引入 `meecrowave-core` 会带来什么冲突风险？
> 5. 启动服务的两个步骤？（创建 + 什么方法）
> 6. 默认 HTTP 端口是多少？怎么改？
> 7. 热重载生效的前提是什么？
> 8. 默认方式与 Builder 方式的适用场景？
> 9. REST 端点用哪些注解？JSON 转换由哪个组件完成？
> 10. 端点返回 404 时，常见的排查方向是什么？
> 11. 单元测试用什么 Runner？有什么好处？
> 12. `@ConfigurationInject` 解决什么问题？
> 13. 为什么测试里用 OkHttp？
> 14. 依赖注入为什么必须给依赖类加 scope？
> 15. `@Inject` 的五个字母来自哪个包？
> 16. 忘了加 scope 会抛什么异常？
> 17. 打包产物的完整文件名是什么？里面通常有什么？
> 18. 打包用的是哪个 Maven 插件？
> 19. Meecrowave 底层由哪四个 Apache 组件拼成？
> 20. Meecrowave 与 Spring Boot 的根本差异？

## 相关笔记

- [[Apache Meecrowave]]
- [[微服务]]
- **JAX-RS**
- **CDI**
- [[依赖注入]]
- **Tomcat**
- [[REST]]
- **OkHttp**
- **JUnit**
- [[单元测试]]
- **JSON-B**
- **Java EE**

