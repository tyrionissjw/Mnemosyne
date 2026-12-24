---
title: "Introduction to Bootique"
source: "b32774dc9892b149.txt"
author: ""
tags:
  - Java/微服务框架
  - 依赖注入
  - JAX-RS
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 776
---

# Introduction to Bootique

> [!abstract] 全文主线
> 一篇 Bootique 入门文，按"是什么 → 引依赖 → 启动 → 模块 → REST → 配置 → 日志"七步展开：
> **① `1.` 无容器的 JVM 框架**，基于**内嵌 Jetty**，支持 REST / JAX-RS → **② `2.` Maven 依赖 + 打包插件（构建可运行 jar）** → **③ `3.` 启动应用**（必须带 `-s` / `--server` 才能起在默认端口 8080）→ **④ `4.` Modules**（Guice 依赖管理；`4.1` Guice Module / `4.2` `BQModuleProvider` 自动加载）→ **⑤ `5.` REST Endpoint**（需自定义 `JerseyModule` 挂载）→ **⑥ `6.` Configuration**（YAML + 启动指定）→ **⑦ `7.` Logging**（`BootLogger` 接口 + `config.yaml`）。
> 一句话记忆：**Bootique = 无容器 + 内嵌 Jetty + Guice 模块化 + YAML 配置；一切皆模块，启动靠 `-s`。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 4 / 4.1 / 4.2 / 5 / 6 / 7`）与要点文字，但**各节代码与 YAML 内容在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；缺失内容按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（尤其 `3.` 的报错现象）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 无容器的 JVM 框架；内嵌 **Jetty**；支持 REST / JAX-RS |
| 2 | Maven Dependencies | 依赖 + **构建可运行 jar 的插件** |
| 3 | Starting an Application | 启动方式；**不带 `-s`/`--server` 会报错** |
| 4 | Modules | 应用由模块组成；用 **Google Guice** 做依赖管理 |
| 4.1 | Guice Module | 直接在代码里 map 模块 |
| 4.2 | `BQModuleProvider`（auto-loading） | 靠 `META-INF/services` 文件自动加载 |
| 5 | REST Endpoint | 需定义 `JerseyModule` 把端点挂到 Bootique 的 Jersey 实例 |
| 6 | Configuration | **YAML**；启动时指定配置文件 |
| 7 | Logging | `BootLogger` 接口可覆盖；用 `config.yaml` 配置 |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **无容器的 JVM 框架，用于创建下一代可扩展的微服务，它基于内嵌的 Jetty 服务器创建，支持 REST / JAX-RS。**

| 要素 | 说明 |
|---|---|
| **无容器（container-less）** | **不需要外部应用服务器**（Tomcat / WildFly / GlassFish），应用自带运行时 |
| 技术栈 | **JVM**（Java / Kotlin 均可） |
| 目标 | 创建**下一代可扩展的微服务（next-generation scalable microservices）** |
| 服务器 | 基于**内嵌的 Jetty 服务器** |
| 支持 | **REST / JAX-RS** |

> [!note] 核心考点：三句话定位
> 1. **无容器** —— 与 Meecrowave、Spring Boot 一样的自包含思路。
> 2. **内嵌 Jetty** —— 与 Meecrowave（内嵌 Tomcat）形成对照；Jetty 更轻。
> 3. **可扩展** —— 靠**模块化**（第 4 节）：每个 service 就是一个模块，功能按需拼装。

> [!tip] 复习建议
> Bootique 的核心设计哲学是"**模块化优先 + 配置驱动**"：
> 应用 = 一组模块的组合；模块用 **Google Guice** 组装；行为由 **YAML** 决定。
> 这与 Spring Boot 的"自动配置 + 约定"思路不同——Bootique **更显式、更轻、更少魔法**。

> [!warning] 易错点
> "无容器"**不等于**"没有 HTTP 服务器"——服务器（Jetty）是**内嵌**在应用里的，只是**不用外部部署**。
> 另外 "支持 REST / JAX-RS" 意味着 REST 端点用 **JAX-RS 注解**（`@Path`、`@GET`），由内嵌的 **Jersey** 提供实现。

---

### 2 Maven Dependencies

> [!note] 原文要点（原样保留）
> **为了构建一个可运行 jar，使用如下插件。**（依赖与插件文本在抽取中丢失）

> [!note] 补充：Maven 依赖
> ```xml
> <dependencyManagement>
>     <dependencies>
>         <dependency>
>             <groupId>io.bootique.bom</groupId>
>             <artifactId>bootique-bom</artifactId>
>             <version>3.0</version>
>             <type>pom</type>
>             <scope>import</scope>
>         </dependency>
>     </dependencies>
> </dependencyManagement>
>
> <dependencies>
>     <!-- 核心运行时 -->
>     <dependency>
>         <groupId>io.bootique</groupId>
>         <artifactId>bootique</artifactId>
>     </dependency>
>     <!-- JAX-RS / Jersey 支持（第 5 节需要） -->
>     <dependency>
>         <groupId>io.bootique.jersey</groupId>
>         <artifactId>bootique-jersey</artifactId>
>     </dependency>
>     <!-- 内嵌 Jetty -->
>     <dependency>
>         <groupId>io.bootique.jetty</groupId>
>         <artifactId>bootique-jetty</artifactId>
>     </dependency>
> </dependencies>
> ```
> **版本由 BOM（`bootique-bom`）统一管理**，各子依赖**不写 version**——这是 Bootique 的推荐做法。

> [!note] 补充：构建可运行 jar 的插件（原文明确要求）
> ```xml
> <build>
>     <plugins>
>         <plugin>
>             <groupId>io.bootique.tools</groupId>
>             <artifactId>bootique-maven-plugin</artifactId>
>             <version>3.0</version>
>             <extensions>true</extensions>     <!-- 注意：必须开 extensions -->
>         </plugin>
>     </plugins>
> </build>
> ```
> | 要点 | 说明 |
> |---|---|
> | 插件 | **`bootique-maven-plugin`** |
> | 作用 | **构建一个可运行 jar**（把依赖与启动器打进一个包） |
> | 关键配置 | **`<extensions>true</extensions>`** —— 让它接管打包生命周期 |
> | 执行命令 | `mvn package` |

> [!warning] 易错点
> ① 直接用 `maven-jar-plugin` 打出来的 jar **缺依赖**，运行报 `NoClassDefFoundError`。必须用 `bootique-maven-plugin` 或 shade 类插件。
> ② 各 Bootique 模块版本**必须来自同一 BOM**，混版本会出现 Guice 绑定冲突。

---

### 3 Starting an Application

> [!note] 原文要点（原样保留，逐条）
> **下面的代码是启动一个 Bootique application 的方法。**
> **上述代码运行后会报错如下，是因为需要加入 `-s` 或者 `--server` 参数才可以启动在默认端口 8080 上。**

```java
// 补充：启动一个 Bootique 应用的标准写法
public class Application implements BQApplication {     // 或 implements Runnable
    public static void main(String[] args) {
        Bootique.app(args)                              // 传入命令行参数
                .autoLoadModules()                      // 自动加载模块（见 4.2）
                .module(ApplicationModule.class)        // 显式注册模块（见 4.1）
                .exec()
                .exit();
    }
}
```

```java
// 更简洁的常见写法
public class Application {
    public static void main(String[] args) {
        Bootique.app(args)
                .autoLoadModules()
                .exec();
    }
}
```

**启动命令与报错现象**（原文明确记录的现象）：

```bash
# ❌ 不带参数：运行后报错
java -jar target/myapp-1.0.jar

# ✅ 必须带 -s 或 --server 才能启动（默认端口 8080）
java -jar target/myapp-1.0.jar --server
java -jar target/myapp-1.0.jar -s
```

| 要素 | 说明 |
|---|---|
| 默认端口 | **8080** |
| 必需参数 | **`-s`** 或 **`--server`** |
| 不带的后果 | **运行后报错**（原文明确记载） |
| 原因 | Bootique 是**通用命令行应用框架**：默认不启动 server；`-s`/`--server` 是**显式开启 HTTP 服务**的开关 |

> [!note] 核心考点：为什么必须 `-s`
> Bootique 的应用**不一定是 web 服务**——它也可以是一个纯命令行工具（跑批、迁移脚本）。
> 因此**默认不启 Jetty**；只有显式传 `--server` 才启动内嵌 Jetty 并监听 8080。
> 这是 Bootique 与 Spring Boot（默认就是 web 应用）在设计上的显著差别。

> [!warning] 易错点（原文点名的坑）
> **"运行后会报错，是因为需要加入 `-s` 或者 `--server` 参数"** —— 这是 Bootique **第一号新手错误**。
> 症状与排查：应用启动即退出/报错，**不是端口占用、不是依赖缺失**，而是**没告诉它要起 server**。
> 其他常用启动参数（补充）：`--config=config.yml`（指定配置，见第 6 节）、`--help`。

---

### 4 Modules

> [!note] 原文要点（原样保留）
> **Bootique applications 是由模块组成的，一个模块是一个 java 库。因为它对待每个 service 是一个模块，它使用 Google Guice 做依赖管理。**
> **两种方式加载 module：Guice / Bootique's `BQModuleProvider`。**

| 要点 | 说明 |
|---|---|
| 应用构成 | **Bootique 应用由模块（module）组成** |
| 模块是什么 | **一个 java 库**（一个可复用的功能单元） |
| 设计思想 | **把每个 service 当作一个模块** |
| 依赖管理 | **使用 Google Guice**（不是 Spring，不是 CDI） |
| 加载方式 | **两种**：① Guice Module；② Bootique 的 `BQModuleProvider` |

> [!note] 核心考点
> **模块化 = 可扩展性**：想加一个功能（数据库连接、缓存、指标、REST），就加一个模块依赖。
> 模块之间靠 **Guice 的绑定（`bind()`）与注入（`@Inject`）** 组装——Guice 是 Bootique 的"胶水"。

#### 4.1 Guice Module

> [!info] 说明
> 原文仅有 `4.1. Guice Module` 标题（内容在抽取中丢失）。以下为标准形态补出。

```java
// 补充：方式一 —— 直接在代码里注册 Guice Module
public class MyModule implements Module {          // com.google.inject.Module
    @Override
    public void configure(Binder binder) {
        binder.bind(MyService.class).to(MyServiceImpl.class);
        binder.bind(AnotherService.class).asEagerSingleton();
    }
}

// 启动时显式 map 该模块
public static void main(String[] args) {
    Bootique.app(args)
            .module(MyModule.class)      // ← 在代码中 map module
            .exec();
}
```

| 特点 | 说明 |
|---|---|
| 注册位置 | **代码中显式调用 `.module(...)`** |
| 类型 | 标准 `com.google.inject.Module` |
| 优点 | 明确、可控、IDE 可跳转 |
| 缺点 | 每加一个模块都要改 main 方法 |

#### 4.2 BQModuleProvider (auto-loading)

> [!note] 原文要点（原样保留）
> **这个方式的优势是无需在代码中 map module，只需要创建一个文件在 `resources/META-INF/services/io.bootique.BQModuleProvider`，并且将 ModuleProvider 全路径名写入，之后可使用 `@Inject` 注入 module。**

**三步配置**：

| 步骤 | 做法 |
|---|---|
| ① 创建文件 | **`resources/META-INF/services/io.bootique.BQModuleProvider`** |
| ② 写入内容 | **`ModuleProvider` 的全路径名（全限定类名）** |
| ③ 使用 | 之后**可使用 `@Inject` 注入 module** |

```java
// 补充：① 实现 BQModuleProvider
package com.example;

public class MyModuleProvider implements BQModuleProvider {
    @Override
    public BQModule module() {
        return new MyModule();          // 返回实际的 Guice Module
    }

    @Override
    public BQModuleMetadata moduleMetadata() {
        return BQModuleMetadata.builder("MyModule")
                .description("我的业务模块")
                .build();
    }
}
```

```
# 补充：② 文件内容（一行一个全限定类名）
# 路径：src/main/resources/META-INF/services/io.bootique.BQModuleProvider
com.example.MyModuleProvider
```

```java
// 补充：③ 启动时开启自动加载，之后即可 @Inject
public static void main(String[] args) {
    Bootique.app(args)
            .autoLoadModules()          // ← 关键：启用自动加载
            .exec();
}
```

| 对比项 | 4.1 Guice Module | 4.2 `BQModuleProvider`（auto-loading） |
|---|---|---|
| 注册位置 | **代码里 `.module(...)`** | **`META-INF/services` 文件** |
| 优势 | 显式可见 | **无需在代码中 map module**（原文明确的优势） |
| 机制 | 手工装配 | **Java SPI（`ServiceLoader`）自动发现** |
| 启用开关 | 不需要 | 需 `.autoLoadModules()` |
| 适用 | 应用自身模块 | **可复用库 / 第三方模块**（加依赖即生效） |

> [!note] 核心考点
> `BQModuleProvider` 走的是标准 **Java SPI 机制**：`META-INF/services/<接口全名>` 文件里写实现类名 → `ServiceLoader` 自动发现。
> 好处是**"加依赖即加功能"**——把模块 jar 放进 classpath，Bootique 自动加载，应用代码零改动。这正是"可扩展微服务"的实现方式。

> [!warning] 易错点
> ① 文件路径与文件名**必须一字不差**：`META-INF/services/io.bootique.BQModuleProvider`（大小写敏感，且**不能**写成 `.txt` 结尾）。
> ② 文件里写的是 **`BQModuleProvider` 实现类的全限定名**，不是 Module 类的名字——写错会静默不加载（**最易踩**）。
> ③ 忘了 `.autoLoadModules()` → SPI 文件配了也不生效。

---

### 5 REST Endpoint

> [!note] 原文要点（原样保留）
> **创建一个 REST endpoint。**
> **为了将 endpoint 映射到 Bootique 自己的 Jersey 实例中，需要定义一个 `JerseyModule`。**

```java
// 补充：① 用 JAX-RS 注解创建 REST endpoint
@Path("/hello")
public class HelloResource {
    @GET
    @Produces(MediaType.APPLICATION_JSON)
    public String hello() {
        return "{\"message\":\"Hello Bootique\"}";
    }
}
```

```java
// 补充：② 定义 JerseyModule，把端点注册进 Bootique 的 Jersey 实例
public class MyJerseyModule implements Module {
    @Override
    public void configure(Binder binder) {
        // 关键：把资源类绑定到 Jersey 的容器中
        JerseyModule.contributeResources(binder).addBinding().to(HelloResource.class);
    }
}
```

| 步骤 | 说明 |
|---|---|
| ① 写端点 | 用 **JAX-RS 注解**（`@Path`、`@GET`、`@Produces`） |
| ② 写 `JerseyModule` | **必须**：通过 `JerseyModule.contributeResources(binder)` 把资源类贡献出去 |
| ③ 注册模块 | 该 Module 通过 4.1 或 4.2 的方式加载 |

> [!note] 核心考点
> **为什么必须自定义 `JerseyModule`？**
> Bootique 持有**自己的 Jersey 实例**（内嵌 Jetty 上跑的 JAX-RS 容器）。你的资源类不会自动被扫描到——必须通过 `JerseyModule.contributeResources(binder)` **显式注册**进这个实例。
> 少了这一步，端点**永远 404**（且启动不报错，最难排查）。

> [!warning] 易错点
> ① 只写 `@Path` 类但没注册 → **404，无报错**。
> ② 忘了 `bootique-jersey` 依赖 → `JerseyModule` 类找不到。
> ③ 忘了 `-s`/`--server` → Jetty 根本没起，端点当然访问不到（与第 3 节联动）。

---

### 6 Configuration

> [!note] 原文要点（原样保留）
> **YAML。**
> **启动时指定配置文件。**

```yaml
# 补充：config.yml 示例
jetty:
  context: /
  connector:
    port: 8080
    host: 0.0.0.0

log:
  level: info
```

```bash
# 补充：启动时指定配置文件
java -jar target/myapp-1.0.jar --server --config=config.yml
```

| 要点 | 说明 |
|---|---|
| 配置格式 | **YAML** |
| 指定方式 | **启动时指定配置文件**（`--config=<path>`） |
| 覆盖方式 | 命令行参数优先于 YAML（Bootique 支持 `--config` 叠加多个文件） |

> [!note] 补充：配置与对象的绑定
> Bootique 支持把 YAML 直接绑定到 POJO（基于 Jackson）：
> ```java
> @BQConfig("配置文件中的根键名")
> public class MyConfig {
>     private int port;
>     public void setPort(int port) { this.port = port; }
>     public int getPort() { return port; }
> }
> ```
> 之后即可 `@Inject` 一个 `MyConfig` 或用它造 service。

> [!warning] 易错点
> YAML **缩进敏感**：用**空格**不要用 Tab；层级错了配置会被静默忽略（不报错但不生效）。

---

### 7 Logging

> [!note] 原文要点（原样保留）
> **该模块使用一个 `BootLogger` interface，可以覆盖并实现。**
> **使用 `config.yaml` 定义日志配置。**

| 要点 | 说明 |
|---|---|
| 日志抽象 | **模块使用 `BootLogger` 接口** |
| 可扩展 | **可以覆盖并实现**（自定义 `BootLogger` 实现替换默认行为） |
| 配置方式 | **使用 `config.yaml` 定义日志配置** |

```yaml
# 补充：config.yaml 中的日志配置
log:
  level: debug
  appender:
    type: file
    file: /var/log/myapp.log
```

```java
// 补充：覆盖 BootLogger
public class MyBootLogger implements BootLogger {
    @Override
    public void trace(Supplier<String> messageSupplier) { /* ... */ }
    @Override
    public void stdout(String message) { /* ... */ }
    @Override
    public void stderr(String message, Throwable th) { /* ... */ }
    // ...
}
```

> [!note] 核心考点
> Bootique 默认走 **`BootLogger`** 这一层薄抽象（而非直接绑定 Logback/SLF4J），使得**启动早期**（日志系统尚未初始化时）也能输出信息，并允许整体替换。
> 日常使用只需在 `config.yaml` 里配 `log:` 节点即可，无需写代码。

> [!warning] 易错点
> `BootLogger` 是 **Bootique 自己的接口**，不是 SLF4J 的 `Logger`。想接 SLF4J/Logback 需引入相应 Bootique 模块（`bootique-logback`），不要误以为默认就是 Logback。

> [!question] 自测
> 1. Bootique 的"无容器"是什么意思？内嵌的是哪个服务器？
> 2. 构建可运行 jar 用什么插件？关键配置是什么？
> 3. 启动时缺什么参数会报错？默认端口是多少？
> 4. 为什么默认不启 server？
> 5. 模块是什么？依赖管理用什么框架？
> 6. 两种加载模块的方式分别是什么？各自的优势？
> 7. `BQModuleProvider` 的 SPI 文件路径是什么？里面写什么？
> 8. REST 端点为什么必须写 `JerseyModule`？
> 9. 配置文件格式是什么？启动时如何指定？
> 10. 日志的抽象接口叫什么？如何自定义？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 类型 | 作用 |
|---|---|
| `Bootique.app(args)` | 启动入口，传入命令行参数 |
| `.module(Class<? extends Module>)` | 显式注册 Guice 模块 |
| `.modules(...)` | 批量注册 |
| **`.autoLoadModules()`** | **启用 SPI 自动加载**（`BQModuleProvider`） |
| `.exec()` | 执行，返回 `BQRuntime` |
| `.exit()` | 带退出码结束 |
| `BQApplication` 接口 | 另一种组织方式（实现 `run(BQRuntime)`） |
| `BQModuleProvider` | SPI 提供者接口：`module()` + `moduleMetadata()` |
| `BQModuleMetadata.builder(name)` | 模块元数据（名称、描述、覆盖规则） |
| `JerseyModule.contributeResources(binder)` | **把 JAX-RS 资源注册进 Bootique 的 Jersey** |
| `JerseyModule.contributeFeatures(binder)` | 注册 JAX-RS feature/provider |
| `@BQConfig("key")` | 把 YAML 节点绑定到 POJO |
| `@Inject` | Guice 注入（`com.google.inject.Inject` 或 `javax.inject.Inject`） |
| `BootLogger` | 日志抽象接口，可覆盖实现 |
| `BQRuntime.getInstance(Class)` | 测试时从运行时取对象 |

**常用命令行参数**：

| 参数 | 作用 |
|---|---|
| **`-s` / `--server`** | **启动 HTTP server**（默认端口 8080）—— 原文点名的必需参数 |
| `--config=<file>` | 指定 YAML 配置（可多次） |
| `--help` | 查看帮助 |
| `--server --config=a.yml --config=b.yml` | 多配置叠加（后者覆盖前者） |

---

### 补充 B 启动流程梳理

> [!note] 补充
> 把第 3-5 节串成一条完整链路。

```mermaid
flowchart TD
    A["main(String[] args)"] --> B["Bootique.app(args)"]
    B --> C["autoLoadModules()<br/>读 META-INF/services/io.bootique.BQModuleProvider"]
    C --> D[".module(...) 显式模块"]
    D --> E{"命令行含 --server ?"}
    E -->|否| F["作为普通命令行应用运行（不启 Jetty）"]
    E -->|是| G["启动内嵌 Jetty:8080"]
    G --> H["初始化 Jersey 实例"]
    H --> I["注册 JerseyModule 贡献的资源"]
    I --> J["服务就绪"]
```

> [!note] 核心结论
> **Jetty 与 Jersey 都是"按需启用"的**：`--server` 决定 Jetty 起不起，`JerseyModule` 决定端点挂不挂。两处都配对了，REST 才可用。

---

### 补充 C 与同类框架对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 框架 | 容器 | DI | 配置 | 与 Bootique 的关键差异 |
|---|---|---|---|---|
| **Bootique** | **内嵌 Jetty** | **Google Guice** | **YAML** | 无容器、模块化 SPI、显式装配；生态小 |
| Spring Boot | 内嵌 Tomcat/Jetty/Undertow | Spring DI | properties/YAML | **生态最大**，自动配置魔法多 |
| Apache Meecrowave | 内嵌 **Tomcat** | **CDI**（OpenWebBeans） | 代码/配置文件 | Java EE 规范栈 |
| Quarkus | 内嵌 Vert.x/Netty | CDI（Arc） | properties/YAML | 编译期增强，支持原生镜像 |
| Dropwizard | 内嵌 **Jetty** | **无 DI**（手工装配） | YAML | 与 Bootique 最接近（同为 Jetty + YAML），但 Bootique 多了 Guice 与模块化 |

**选型结论**：

1. 喜欢 **Jetty + YAML + Guice**、想要轻量显式装配 → **Bootique**。
2. 需要生态与社区 → **Spring Boot**。
3. 已在 Java EE 规范体系 → **Meecrowave / Quarkus / Helidon**。
4. 熟悉 Dropwizard 但想要 DI 与模块化 → **Bootique 是最自然的下一步**。

> [!warning] Bootique 的现实定位
> Bootique 社区规模远小于 Spring Boot，**资料与 Stack Overflow 答案稀少**。
> 选型时要有"靠读源码/官方文档解决问题"的心理准备。它的优势在于**小而干净**：没有 Spring 的自动配置黑盒，出问题容易定位。

> [!info] 记忆锚点
> 建议自己画一张"Bootique 装配图"：`main → Bootique.app → [SPI 模块 + 显式模块] → Guice Injector → Jetty(:8080) → Jersey → @Path 资源`。
> 核心结论：**Bootique 的一切都是模块，模块靠 Guice 组装，行为靠 YAML 配置，web 能力靠 `--server` 开关——默认它不是 web 应用。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Bootique 的"无容器"指什么？内嵌哪个服务器？
> 2. Bootique 支持什么 REST 标准？由哪个实现提供？
> 3. 版本管理用什么 BOM？
> 4. 构建可运行 jar 的插件叫什么？关键配置是什么？
> 5. 启动时缺哪个参数会报错？默认端口多少？
> 6. 为什么 Bootique 默认不起 server？
> 7. Bootique 应用由什么组成？依赖管理用什么？
> 8. 加载模块的两种方式？方式二的优势？
> 9. `BQModuleProvider` 的 SPI 文件完整路径是什么？
> 10. 该文件里应该写哪个类的全限定名？
> 11. 启用自动加载需要在代码里调什么方法？
> 12. REST 端点如何注册进 Bootique 的 Jersey 实例？
> 13. 端点 404 且启动无报错，最可能的原因是什么？
> 14. 配置文件用什么格式？启动时如何指定？
> 15. 日志的抽象接口叫什么？默认是不是 Logback？
> 16. Bootique 与 Spring Boot 的最大理念差异？
> 17. Bootique 与 Dropwizard 的相似点与差异？

## 相关笔记

- **Bootique**
- [[微服务]]
- **Google Guice**
- [[依赖注入]]
- **Jetty**
- **Jersey**
- **JAX-RS**
- **YAML**
- **Java SPI**
- **ServiceLoader**
- [[Maven]]
- [[REST]]

