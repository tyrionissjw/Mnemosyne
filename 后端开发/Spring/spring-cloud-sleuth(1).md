---
title: Spring Cloud Sleuth
source: "spring-cloud-sleuth(1).pdf"
author: ""
tags:
  - 后端开发
  - Spring
  - Spring Cloud
  - 链路追踪
  - 可观测性
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 92
status: 精读完成
rating: 核心必复习
source_chars: 153701
---

# Spring Cloud Sleuth

> [!abstract] 全文主线
> 这是 **Spring Cloud Sleuth 3.1.x 官方参考文档（92 页，153701 字符）**。主线一句话：**Sleuth 本身不实现追踪后端，它做的是「给 Spring 生态的所有调用点自动埋点 + 在进程内/跨进程传播追踪上下文 + 把 **Span** 报告给 **Zipkin**」这一整套装配工作**，底层 tracer 默认用 **Brave**（OpenZipkin），对外仍兼容 [[OpenTracing]] API。
>
> 全文分六块推进：
> 1. **第 2 章 入门**——用术语表建立心智模型（**Span** / **Trace** / Annotation / Tag / **Baggage** / Exportable），再用一个最小 Spring Boot 应用跑通。
> 2. **第 3 章 API**——`Tracer` / `Span` 的手工用法：`nextSpan()` 创建、`start()` 启动、`tag()` / `annotate()` 打点、`finish()` 结束、`wrap()` 包装异步任务；以及 `@NewSpan` / `@ContinueSpan` / `@SpanTag` 三个注解式埋点。
> 3. **第 4 章 特性**——上下文传播（**B3传播** 等）、**采样**（概率 + 自定义 `Sampler` bean）、**Baggage**（与 **Tag** 的关键区别）、Brave 集成细节、发往 **Zipkin** 的三种 sender、日志集成（`%X{traceId}` 走 **MDC**）、自描述 Span、`/actuator/traces` 端点。
> 4. **第 5 章 How-to**——11 个实操问答：Brave+Zipkin via HTTP/Kafka/RabbitMQ 怎么配、RestTemplate/WebClient 为什么不生效、HTTP 响应头怎么加、客户端/服务端 Span 怎么改名、传播机制怎么换成 W3C / 自定义、怎么实现自己的 `Tracer`。
> 5. **第 6 章 自定义与集成**——30 个被埋点的技术组件（Kafka、**OpenFeign**、**RestTemplate**、**WebClient**、JMS、[[gRPC]]、[[Dubbo]]、[[Redis]]、**R2DBC**、[[MongoDB]]、Quartz、Batch、Security……），每个都给出**开关配置项 + 默认行为 + 手工包装写法**。
> 6. **附录级的两张大表**——`spring.sleuth.*` / `spring.zipkin.*` **全部配置项清单（p67-76）**，以及 **6.31 全部 39 类内置 Span 的命名与 Tag 表（p76-92）**，这是排查「这个 Span 叫什么、带哪些 tag」的字典。

> [!warning] 版本红线（p2，原文 IMPORTANT）
> - **Sleuth 最后一个 minor 版本是 3.1.x**；3.1 分支之后不再有新 minor。
> - **Sleuth 不兼容 Spring Boot 3.x 及以后**，最后一个支持的大版本是 **Spring Boot 2.x**。
> - 核心已迁往 **Micrometer Tracing**，埋点分散到各项目仓库（不再集中在一个仓库）。
> - 迁移请查 Micrometer Tracing migration guide。
> 所以本笔记的全部结论**只适用于 Spring Boot 2.x + Spring Cloud 2021.x（Sleuth 3.1.x）**；Boot 3 项目请按 Micrometer Tracing 的 observation API 重学。

> [!tip] 复习优先级建议
> 1. 必背：2.1.1 术语 + 3.1 Span 生命周期 API + 4.2 采样 + 4.3 Baggage vs Tag + 4.6 日志集成。
> 2. 必会配：`spring.sleuth.sampler.probability`、`spring.zipkin.baseUrl`、`spring.zipkin.sender.type`、`spring.sleuth.baggage.*`。
> 3. 必会排障：5.4 三连问（没采样 / 缺依赖 / 连错地址）；6.2 异步与线程池导致 traceId 丢失。
> 4. 速查：附录配置项表 + 6.31 Span 字典。

## 目录概览

| 章节 | 标题 | 页码 |
|---|---|---|
| 1 | Legal | p3 |
| 2 | Getting Started | p3 |
| 2.1 | Introducing Spring Cloud Sleuth | p3 |
| 2.1.1 | Terminology | p3 |
| 2.2 | Developing Your First Spring Cloud sleuth-based Application | p5 |
| 2.2.1 | Creating the POM | p5 |
| 2.2.2 | Adding Classpath Dependencies | p7 |
| 2.2.3 | Writing the Code | p7 |
| 2.2.4 | Running the Example | p8 |
| 2.3 | Next Steps | p9 |
| 3 | Using Spring Cloud Sleuth | p10 |
| 3.1 | Span Lifecycle with Spring Cloud Sleuth's API | p10 |
| 3.1.1 | Creating and Ending Spans | p10 |
| 3.1.2 | Continuing Spans | p11 |
| 3.1.3 | Creating a Span with an explicit Parent | p12 |
| 3.2 | Naming Spans | p13 |
| 3.2.1 | `@SpanName` Annotation | p13 |
| 3.2.2 | `toString()` Method | p13 |
| 3.3 | Managing Spans with Annotations | p14 |
| 3.3.1 | Creating New Spans | p14 |
| 3.3.2 | Continuing Spans | p15 |
| 3.3.3 | Advanced Tag Setting | p16 |
| 3.4 | What to Read Next | p17 |
| 4 | Spring Cloud Sleuth Features | p17 |
| 4.1 | Context Propagation | p17 |
| 4.2 | Sampling | p18 |
| 4.3 | Baggage | p18 |
| 4.3.1 | Baggage versus Tags | p19 |
| 4.4 | OpenZipkin Brave Tracer Integration | p20 |
| 4.4.1 | Brave Basics | p20 |
| 4.4.2 | Brave Sampling | p20 |
| 4.4.3 | Brave Baggage Java configuration | p21 |
| 4.4.4 | Brave Customizations | p21 |
| 4.4.5 | Brave Messaging | p22 |
| 4.4.6 | Brave Opentracing | p23 |
| 4.5 | Sending Spans to Zipkin | p23 |
| 4.5.1 | Custom service name | p25 |
| 4.5.2 | Host Locator | p25 |
| 4.5.3 | Customization of Reported Spans | p25 |
| 4.5.4 | Overriding the auto-configuration of Zipkin | p26 |
| 4.6 | Log integration | p28 |
| 4.6.1 | JSON Logback with Logstash | p29 |
| 4.7 | Self Documenting Spans | p31 |
| 4.8 | Traces Actuator Endpoint | p32 |
| 4.9 | What to Read Next | p32 |
| 5 | "How-to" Guides | p32 |
| 5.1 | How to Set Up Sleuth with Brave? | p32 |
| 5.2 | How to Set Up Sleuth with Brave & Zipkin via HTTP? | p33 |
| 5.3 | How to Set Up Sleuth with Brave & Zipkin via Messaging? | p34 |
| 5.4 | How to See Spans in an External System? | p38 |
| 5.4.1 | Your Span Is Not Being Sampled | p38 |
| 5.4.2 | Missing Dependency | p38 |
| 5.4.3 | Connection Misconfiguration | p38 |
| 5.5 | How to Make RestTemplate, WebClient, etc. Work? | p38 |
| 5.6 | How to Add Headers to the HTTP Server Response? | p39 |
| 5.7 | How to Customize HTTP Client Spans? | p40 |
| 5.8 | How to Customize HTTP Server Spans? | p41 |
| 5.9 | How to See the Application Name in Logs? | p43 |
| 5.10 | How to Change The Context Propagation Mechanism? | p43 |
| 5.11 | How to Implement My Own Tracer? | p44 |
| 6 | Spring Cloud Sleuth customization | p44 |
| 6.1–6.30 | 各组件集成（Kafka / Async / HTTP / Messaging / OpenFeign / OpenTracing / Quartz / Reactor / Redis / RPC / RxJava / Batch / Security / R2DBC / JDBC / MongoDB / Session / Kotlin / Prometheus …） | p45–p67 |
| — | Common application properties（全配置项附录） | p67–p76 |
| 6.31 | Spring Cloud Sleuth Spans（39 类内置 Span 字典） | p76–p92 |
| 6.31.1–6.31.39 | 每一类 Span 的名称、Tag、默认行为 | p76–p92 |

---

## 篇一 · 入门（第 1–2 章，p3–9）

> [!abstract] 本篇主线
> 先建立 **Dapper 术语体系**（**Span** / **Trace** / Annotation / cs·sr·ss·cr 四事件），再用 **Maven + Spring Boot 2.6.15 + spring-cloud-starter-sleuth** 跑通一个 "Hello World"，亲眼看到日志里自动多出来的 `[appname,traceId,spanId]` 三段式前缀——这就是 Sleuth 生效的最小证据。

### 1. Legal（p3）

| 项 | 内容 |
|---|---|
| 文档版本 | `3.1.11` |
| 版权 | Copyright © 2012-2023 |
| 授权 | 可为自用及分发给他人制作副本，**不得收费**，且每份副本（印刷或电子）**必须包含本版权声明** |

> [!note] 复习点
> 这里出现的 `3.1.11` 是**文档版本**（对应 Sleuth 3.1.x 线），与 pom 里引的 Spring Boot 版本是两回事，别混。

### 2. Getting Started（p3）

本节回答三个问题：**what / how / why**，并手把手搭第一个应用。

#### 2.1 Introducing Spring Cloud Sleuth（p3）

Sleuth 的定位（原文四句，拆成要点）：

| 能力 | 说明 |
|---|---|
| 提供 API | 为 Spring Cloud 提供**分布式追踪解决方案的 API**（不是后端） |
| 默认实现 | 集成 **OpenZipkin Brave** 作为 tracer 实现 |
| 追踪对象 | 既能追踪 **requests**，也能追踪 **messages**（消息） |
| 日志关联 | 能把一次通信**关联到对应的日志条目**（这是 Sleuth 最被低估的价值） |
| 导出可视化 | 把追踪信息 export 到外部系统，**可视化延迟** |
| 兼容性 | 直接支持 **OpenZipkin 兼容系统**（如 **Zipkin**） |

> [!warning] 概念定位易错
> Sleuth **不是** Zipkin 的 Java 客户端，也不是追踪后端。它是**埋点 + 上下文传播 + 装配**层。真正产生/上报 **Span** 的是 **Brave**，真正存储展示的是 **Zipkin**。

#### 2.1.1 Terminology（p3–p5）

> [!note] 术语来源
> 原文明确：**Spring Cloud Sleuth borrows Dapper's terminology**（借用 Google Dapper 论文术语）。所以 **Span**/**Trace**/Annotation 的语义与 Dapper、**Zipkin**、[[OpenTracing]] 基本对齐。

**三个核心术语**

| 术语 | 原文定义（要点） | 复习要点 |
|---|---|---|
| **Span** | **基本工作单元**。发送一次 RPC 是一个新 span，对该 RPC 发回响应也是一个 span | 携带：描述、带时间戳的事件、key-value annotations（即 **tag**）、**引发它的 span 的 ID**（parent id）、**process ID**（通常是 IP 地址）。**有 start / stop，记录计时信息。一旦创建，将来必须在某处 stop** |
| **Trace** | 一组 span 构成的**树状结构** | 例：分布式大数据存储里，一次 **PUT 请求** 形成一个 trace |
| **Annotation / Event** | 用于**记录某个事件在时间上的存在** | 概念上在典型 RPC 场景里标记以下事件，"并不意味着物理上真的会在 span 上设置该事件" |

**四个经典 RPC 事件（Annotation）**

| 缩写 | 全称 | 时机 | 由它可算出什么 |
|---|---|---|---|
| `cs` | **Client Sent** | 客户端发出请求，**标志 span 开始** | — |
| `sr` | **Server Received** | 服务端收到请求并开始处理 | `sr - cs` = **网络延迟** |
| `ss` | **Server Sent** | 服务端处理完成、响应发回客户端 | `ss - sr` = **服务端处理耗时** |
| `cr` | **Client Received** | 客户端成功收到响应，**标志 span 结束** | `cr - cs` = **客户端拿到响应总共耗时** |

> [!info] 建议复习原书图表：p4 «Span and Trace 在系统中的样子»
> 一句话概括：图中每张便签是一种颜色 = 一个 span（**共 7 个 span，A 到 G**），便签上写着 `Trace Id = X / Span Id = D / Client Sent`；
> 核心结论是**同一条 trace（Trace Id = X）下多个 span 可以分属不同服务，靠 Span Id + Parent Span Id 才还原出调用树**。

> [!info] 建议复习原书图表：p5 «span 的父子关系图»
> 一句话概括：图对比了两种写法——`Trace Id = X, Span Id = A（no custom span）`是**继续已有 span**，`Trace Id = X, Span Id = C（custom span）`是**手工创建子 span**；
> 核心结论是**"继续 span" 不产生新 Span Id（仍是 A），"创建子 span" 才产生新 Span Id（C），但两者 Trace Id 都是 X**。这是理解 3.1.2 与 3.1.3 的图。

> [!question] 自测
> 1. `ss - sr` 和 `cr - cs` 分别代表什么耗时？
> 2. 一次 HTTP 调用在客户端和服务端各产生几个 span？它们 Trace Id 相同吗？Span Id 呢？
> 3. 为什么原文强调 cs/sr/ss/cr「并不意味着物理上真的会在 span 上设置该事件」？

#### 2.2 Developing Your First Spring Cloud sleuth-based Application（p5）

这是一个 "Hello World!" Web 应用，用 **Maven** 构建，tracer 实现用 **OpenZipkin Brave**。

> [!tip] 捷径
> 原文给出捷径：去 **start.spring.io**，在依赖搜索框里选 **"Web"** 和 **"Spring Cloud Sleuth"** 两个 starter，即可直接生成可编码的项目骨架。

##### 2.2.1 Creating the POM（p5–p7）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>myproject</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <!-- 使用与之兼容的最新 Spring Boot 版本；可到 https://spring.io/projects/spring-cloud 查兼容矩阵 -->
        <version>$2.6.15</version>
    </parent>
    <!-- Spring Cloud Sleuth 需要 Spring Cloud BOM 来管理版本 -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <!-- 填最新稳定的 Spring Cloud release train 版本，如 2020.0.0 -->
                <version>${release.train.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
    <!-- 如果用的是 GA 正式版，下面两个仓库不需要 -->
    <repositories>
        <repository>
            <id>spring-snapshots</id>
            <url>https://repo.spring.io/snapshot</url>
            <snapshots><enabled>true</enabled></snapshots>
        </repository>
        <repository>
            <id>spring-milestones</id>
            <url>https://repo.spring.io/milestone</url>
        </repository>
    </repositories>
    <pluginRepositories>
        <pluginRepository>
            <id>spring-snapshots</id>
            <url>https://repo.spring.io/snapshot</url>
        </pluginRepository>
        <pluginRepository>
            <id>spring-milestones</id>
            <url>https://repo.spring.io/milestone</url>
        </pluginRepository>
    </pluginRepositories>
</project>
```

> [!warning] 原文笔误（照抄提示）
> 1. POM 中 Spring Boot 版本原文写作 **`<version>$2.6.15</version>`**，多了一个 `$`，正确应为 `2.6.15`。此处**按原文原样保留并显式标注**，不要照着这个错的写。
> 2. `${release.train.version}` 是**占位符**，实战里要替换成真实 release train（Sleuth 3.1.x 对应 **2021.0.x**）。

> [!note] 三个必须记住的 POM 事实
> - Sleuth **必须**配 **Spring Cloud BOM**（`spring-cloud-dependencies`），否则版本无法解析。
> - 示例锁定的 Spring Boot 是 **2.6.15** —— 再次呼应 p2 的「不支持 Boot 3.x」。
> - 验证方式：跑 `mvn package`。此时可忽略 **"jar will be empty - no content was marked for inclusion!"** 警告（因为还没写代码）。

##### 2.2.2 Adding Classpath Dependencies（p7）

在 `parent` 段**紧下面**加 `spring-boot-starter-web`：

```xml
<dependencies>
    <!-- Boot 的 Web 支持 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <!-- Sleuth，内含 Brave tracer 实现 -->
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-sleuth</artifactId>
    </dependency>
</dependencies>
```

> [!note] 关键结论
> **`spring-cloud-starter-sleuth` 这一个依赖就带进了 Brave**。也就是说默认 tracer 不需要额外引包；这也解释了为什么第 5.11 节「实现自己的 Tracer」要把 Brave 排除/替换掉。

##### 2.2.3 Writing the Code（p7–p8）

Maven 默认从 `src/main/java` 编译，创建 `src/main/java/Example.java`：

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.*;
import org.springframework.boot.autoconfigure.*;
import org.springframework.web.bind.annotation.*;

@RestController
@EnableAutoConfiguration
public class Example {
    private static final Logger log = LoggerFactory.getLogger(Example.class);

    @RequestMapping("/")
    String home() {
        log.info("Hello world!");   // 注意：这里没有任何追踪代码
        return "Hello World!";
    }

    public static void main(String[] args) {
        SpringApplication.run(Example.class, args);
    }
}
```

**`@RestController` 和 `@RequestMapping` 注解**（2.2.3 下的无编号小节，p8）

- Spring Boot 装配好 Rest Controller，并把应用绑定到 **Tomcat 端口**。
- **Spring Cloud Sleuth（配 Brave tracer）会自动为 incoming request 提供埋点**——这就是"零侵入"的证据：上面代码里一行追踪相关代码都没有。

##### 2.2.4 Running the Example（p8–p9）

启动命令（原文）：

```bash
# 在项目根目录执行；SPRING_APPLICATION_NAME 决定日志里的应用名
SPRING_APPLICATION_NAME=backend mvn spring-boot:run
```

启动日志（原文片段，含 Spring Boot banner）：

```
$ mvn spring-boot:run
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 ...
....... . . . (log output here)
....... . . .
........ Started Example in 2.222 seconds (JVM running for 6.514)
```

访问 `localhost:8080` 返回 `Hello World!`，日志里应看到：

```
2020-10-21 12:01:16.285  INFO [backend,0b6aaf642574edd3,0b6aaf642574edd3] 289589 ---
[nio-9000-exec-1] Example              : Hello world!
```

> [!note] 核心考点：日志三段式前缀
> `[backend,0b6aaf642574edd3,0b6aaf642574edd3]` 依次对应 **`[应用名, traceId, spanId]`**。
> - **应用名**来自 `SPRING_APPLICATION_NAME` 环境变量（此处是 `backend`）。
> - 本例中 traceId 与 spanId **数值相同**（`0b6aaf642574edd3`），因为这是**链路上的第一个 span（root span）**，Brave 在 root span 上让 spanId = traceId。
> - 这段前缀是 Sleuth 自动注入日志 pattern 的结果（原理见 4.6 节 **MDC** + `logging.pattern.level`）。

> [!warning] 原文不一致（显式标注，不替它圆）
> 1. 原文说"打开浏览器访问 **localhost:8080**"，但同一段日志里线程名是 **`nio-9000-exec-1`**（9000 端口）。二者**不一致**，笔记照原文保留，复习时以"Tomcat 端口由配置决定"理解即可。
> 2. 原文解释该前缀时写作 `[backend,0b6aaf642574edd3,0b6aaf642574edd3.` —— **结尾少了右中括号**，属原文排版笔误。

> [!tip] 替代做法（原文旁注）
> 不想在 handler 里显式打日志，也可以直接把 **DispatcherServlet** 的日志级别开到 DEBUG：
> ```properties
> logging.level.org.springframework.web.servlet.DispatcherServlet=DEBUG
> ```
> 优雅退出：`ctrl-c`。

#### 2.3 Next Steps（p9）

- 任务导向型开发者：去 spring.io 看各场景的 getting started guides；Sleuth 也有专门的 **how-to** 参考文档（= 本篇第 5 章）。
- 顺推下一步：读 **Using Spring Cloud Sleuth**（第 3 章）；急性子可直接跳 **Spring Cloud Sleuth features**（第 4 章）。
- 默认示例工程：**samples**。

---

## 篇二 · 使用 Sleuth API（第 3 章，p10–17）

> [!abstract] 本篇主线
> 讲**手工埋点**的两条路：① 直接用 `Tracer` / `Span` 接口（3.1）；② 用 `@NewSpan` / `@ContinueSpan` / `@SpanTag` 注解（3.3）。外加**命名规范**（3.2）。
> 一句话：**能用注解就别用手写 API** —— 原文给出的三大理由就是"少侵入、少误用生命周期、能配合运行时生成的代理类"。

### 3. Using Spring Cloud Sleuth（p10）

本章覆盖：如何用 Sleuth API 或注解**控制 span 生命周期**，以及一些最佳实践。建议先读完 Getting Started 再进来。

#### 3.1 Span Lifecycle with Spring Cloud Sleuth's API（p10）

| 事实 | 说明 |
|---|---|
| API 位置 | **Spring Cloud Sleuth Core 的 `api` 模块**包含所有需由 tracer 实现的接口 |
| 官方实现 | 项目自带 **OpenZipkin Brave** 实现 |
| 桥接包 | 想看 tracer 如何桥接到 Sleuth API，查 **`org.springframework.cloud.sleuth.brave.bridge`** |
| 可直接用原生 API | "You can also use your tracer implementation's API directly." —— 可以绕过 Sleuth 直接用 Brave 原生 API |

**最常用的两个接口**

| 接口 | 作用 |
|---|---|
| `org.springframework.cloud.sleuth.Tracer` | 用 tracer 可以**创建一个 root span**，用来捕获一次请求的关键路径 |
| `org.springframework.cloud.sleuth.Span` | **单一工作单元**，需要被 start 和 stop，包含计时信息、事件和 tag |

**Span 生命周期的四个动作**

| 动作 | 语义 |
|---|---|
| **start** | 给 span **赋 name**，并记录 **start timestamp** |
| **end** | span 结束（记录结束时间）；**若该 span 被采样**，则可被收集（如发到 **Zipkin**） |
| **continue** | 在**另一个线程**里延续这个 span |
| **create with explicit parent** | 创建新 span 并**显式指定父 span** |

> [!tip] 使用方式
> Sleuth 会**替你创建好 `Tracer` 实例**，直接 **autowire** 注入即可，不要自己 new。

> [!warning] API 命名注意（跨版本最容易混）
> 本文档（3.1.x）用的是 **`span.end()`** 和 **`span.event(...)`**（Brave 风格）。
> 老资料里常见的 **`span.finish()` / `span.annotate(...)`** 是早期 Sleuth（2.x）命名。
> 记结论：**3.1.x 里 `finish()`= `end()`，`annotate()` = `event()`**。同理 `Tracer.withSpan()` 返回 `Tracer.SpanInScope`（try-with-resources 用）。

##### 3.1.1 Creating and Ending Spans（p10–p11）

```java
// 创建 span：如果当前线程里已存在 span，它会成为 newSpan 的父 span
Span newSpan = this.tracer.nextSpan().name("calculateTax");
try (Tracer.SpanInScope ws = this.tracer.withSpan(newSpan.start())) {
    // ...
    // 给 span 打 tag（key-value）
    newSpan.tag("taxValue", taxValue);
    // ...
    // 在 span 上记录一个事件（annotation/event）
    newSpan.event("taxCalculated");
}
finally {
    // 务必结束 span，否则不会被收集并发送到 Zipkin 等追踪系统
    newSpan.end();
}
```

**逐行拆解**

| 步骤 | 代码 | 说明 |
|---|---|---|
| 1 | `tracer.nextSpan()` | 创建 span 实例；**若当前线程已有 span，它自动成为父 span** |
| 2 | `.name("calculateTax")` | 设置 span 名称（命名规范见 3.2） |
| 3 | `newSpan.start()` | 记录 start timestamp |
| 4 | `tracer.withSpan(...)` | 把该 span **放入作用域（scope）**，返回 `SpanInScope`，用 try-with-resources 自动关闭 |
| 5 | `newSpan.tag(k, v)` | 打 tag |
| 6 | `newSpan.event(name)` | 记事件 |
| 7 | `newSpan.end()` | 结束并（若采样）上报 |

> [!warning] 两条原文警告（必背）
> 1. **Always clean after you create a span.** —— 创建的 span 一定要收尾（end）。
> 2. **span 名超过 50 字符会被截断到 50 字符。** 名称必须**明确而具体**；名字过长会导致**延迟问题，有时甚至抛异常**。

> [!question] 自测
> 为什么 `newSpan.end()` 放在 `finally` 而不是 try 块内？（答：即使业务逻辑抛异常也要保证 span 被结束并上报，否则 span 泄漏 / 不上报）

##### 3.1.2 Continuing Spans（p11–p12）

**适用场景**：不想创建新 span，只想**延续**已有 span。原文举例：
- **AOP**：如果在切面被执行之前已经创建了 span，你可能**不想**再建一个。

```java
// 在线程 X 中创建 span
Span spanFromThreadX = this.tracer.nextSpan().name("calculateTax");
try (Tracer.SpanInScope ws = this.tracer.withSpan(spanFromThreadX.start())) {
    executorService.submit(() -> {
        // 把线程 X 的 span 直接传进来使用（不新建）
        Span continuedSpan = spanFromThreadX;
        // ...
        continuedSpan.tag("taxValue", taxValue);   // tag 打在原 span 上
        // ...
        continuedSpan.event("taxCalculated");      // 事件也记在原 span 上
    }).get();
}
finally {
    spanFromThreadX.end();
}
```

> [!note] 核心结论
> "continue" 的本质是**把同一个 span 对象跨线程传引用**，因此**不产生新的 spanId**，tag/event 全部落在原 span 上。
> 这与 3.1.3 的"显式父 span 创建子 span"（**会产生新 spanId**）是两种完全不同的语义——对应 p5 那张父子关系图的左右两半。

> [!warning] 坑点
> 手工跨线程传 span 引用时，**父线程可能在子线程还没执行完就 end 了 span**，导致子线程打的 tag 丢失或时间线异常。所以生产上更推荐用 Sleuth 自动包装的 `TraceRunnable` / `TraceCallable` / `TraceExecutor`（见 6.11、6.2.3），而不是自己传引用。

##### 3.1.3 Creating a Span with an explicit Parent（p12–p13）

**场景**：父 span 在线程 X，你想在线程 Y 里开一个新 span 并**显式指定父 span**。

> [!note] 机制
> 每次调用 `Tracer.nextSpan()` 时，它是**相对于当前 in scope 的 span** 来创建新 span 的。所以做法是：**先把 initialSpan 放进 scope，再调 `nextSpan()`**。

```java
// 假设我们在线程 Y，并从线程 X 收到了 initialSpan；initialSpan 将成为 newSpan 的父
Span newSpan = null;
try (Tracer.SpanInScope ws = this.tracer.withSpan(initialSpan)) {
    newSpan = this.tracer.nextSpan().name("calculateCommission");
    // ...
    newSpan.tag("commissionValue", commissionValue);
    // ...
    newSpan.event("commissionCalculated");
}
finally {
    // 务必结束，否则不上报；注意：在 newSpan 上设置的 tag 和 event 不会出现在父 span 上
    if (newSpan != null) {
        newSpan.end();
    }
}
```

另一种更直接的写法（原文结尾一句）：

```java
// 直接用重载方法显式传父 span
this.tracer.nextSpan(parentSpan);
```

> [!warning] 易错点（两条）
> 1. **创建后必须 finish/end，否则不会上报**（原文明确）。
> 2. **子 span 上的 tag 和 event 不会出现在父 span 上**（原文明确 "The tags and events set on the newSpan will not be present on the parent"）。想让父 span 也有，就必须在父 span 对象上再打一次。

#### 3.2 Naming Spans（p13）

> [!note] 命名原则（核心考点）
> - span 名应当**刻画一个操作名（operation name）**。
> - 名称必须 **low cardinality（低基数）**——**不能包含标识符**（如用户 ID、订单号、UUID）。
> - 高基数名称会拖垮追踪后端的索引。

**自动埋点产生的"人造"名称**（原文列举）

| 场景 | 产生的 span 名 |
|---|---|
| Controller 方法 | `controller-method-name` 形式：方法名 `controllerMethodName` → span 名 `controller-method-name` |
| 异步操作（被包装的 `Callable` / `Runnable`） | `async` |
| 标了 `@Scheduled` 的方法 | **类的 simple name** |

> [!tip] 好消息
> 对**异步处理**，你可以**显式命名**（见 3.2.1 / 3.2.2）。

##### 3.2.1 `@SpanName` Annotation（p13）

```java
@SpanName("calculateTax")          // 显式指定 span 名
class TaxCountingRunnable implements Runnable {
    @Override
    public void run() {
        // perform logic
    }
}
```

使用时用 `TraceRunnable` 包装：

```java
// 用 tracer + spanNamer 包装，span 就会被命名为 calculateTax
Runnable runnable = new TraceRunnable(this.tracer, spanNamer, new TaxCountingRunnable());
Future<?> future = executorService.submit(runnable);
// ... some additional logic ...
future.get();
```

##### 3.2.2 `toString()` Method（p13–p14）

> [!note] 为什么需要这条
> 实践中很少为 `Runnable` / `Callable` 单独建类，通常是**匿名内部类**——而匿名类**没法加注解**。
> 解决办法：**若没有 `@SpanName` 注解，就检查该类是否有自定义的 `toString()` 实现**，有则用其返回值作 span 名。

```java
Runnable runnable = new TraceRunnable(this.tracer, spanNamer, new Runnable() {
    @Override
    public void run() {
        // perform logic
    }

    @Override
    public String toString() {
        return "calculateTax";    // 匿名类无法加 @SpanName，用 toString() 兜底命名
    }
});
Future<?> future = executorService.submit(runnable);
// ... some additional logic ...
future.get();
```

> [!note] 命名优先级（本节可推断）
> `@SpanName` 注解 **>** 自定义 `toString()` **>** 默认（`async` / 类名 / 方法名）。

#### 3.3 Managing Spans with Annotations（p14）

**为什么要用注解管理 span**（原文三条理由，必背）：

| # | 理由 | 解释 |
|---|---|---|
| 1 | **API-agnostic** | 用注解协作 span，**用户代码不必依赖 span api 库**；这样 Sleuth 改核心 API 时对**用户代码冲击更小** |
| 2 | **缩减操作面（reduced surface area）** | 不用注解就得用 span api，而 span api 的**生命周期命令可能被误用**；注解只暴露 **scope / tag / log** 三种能力，可以协作而不会误伤 span 生命周期 |
| 3 | **配合运行时生成的代码** | 像 **Spring Data**、**Feign** 这类库，接口实现是**运行时生成**的，包装这些对象很麻烦；现在可以直接**在接口和接口参数上加注解** |

> [!tip] 结论
> 三条理由合起来的实践建议：**优先注解，其次 API**；尤其对 Feign / Spring Data 这种代理接口，注解几乎是唯一可行方案。

##### 3.3.1 Creating New Spans（p14–p15）

用 **`@NewSpan`** 创建 span，用 **`@SpanTag`** 自动加 tag。

| 写法 | 效果 |
|---|---|
| `@NewSpan void testMethod();` | 不带参数 → 新建 span，**span 名 = 被注解方法的方法名** |
| `@NewSpan("customNameOnTestMethod4") void testMethod4();` | 给 value → span 名 = `customNameOnTestMethod4` |
| `@NewSpan(name = "customNameOnTestMethod5") void testMethod5(@SpanTag("testTag") String param);` | name + tag 可组合 |
| `this.testBean.testMethod5("test");` | 执行时 → tag key = `testTag`，tag value = **参数运行时的值** `test` |

```java
// 方法声明：name 指定 span 名，@SpanTag 把参数值变成 tag
@NewSpan(name = "customNameOnTestMethod5")
void testMethod5(@SpanTag("testTag") String param);

// 方法执行：传入 "test"，于是 span 上出现 tag: testTag=test
this.testBean.testMethod5("test");
```

**`@NewSpan` 可同时放在类（接口）和实现方法上**：

```java
@NewSpan(name = "customNameOnTestMethod3")
@Override
public void testMethod3() {
}
```

> [!note] 覆盖规则（核心考点）
> `@NewSpan` 可以放在 **class** 上，也可以放在 **interface** 上。如果你**重写了接口方法**并给了不同的 `@NewSpan` 值，则 **最具体的那个（most concrete）胜出** —— 上例中最终 span 名是 `customNameOnTestMethod3`。

##### 3.3.2 Continuing Spans（p15–p16）

用 **`@ContinueSpan`** 给**已存在的 span** 加 tag 和 annotation：

```java
// 方法声明：log 参数指定事件名前缀
@ContinueSpan(log = "testMethod11")
void testMethod11(@SpanTag("testTag11") String param);

// 方法执行
this.testBean.testMethod11("test");
this.testBean.testMethod13();
```

执行结果（必背三条）：

| 结果 | 内容 |
|---|---|
| 事件 1 | 创建名为 **`testMethod11.before`** 的日志条目 |
| 事件 2 | 创建名为 **`testMethod11.after`** 的日志条目 |
| 异常时 | 额外创建 **`testMethod11.afterFailure`** 日志条目 |
| Tag | 创建 key = `testTag11`、value = `test` 的 tag |

> [!note] 与 `@NewSpan` 的区别（原文括注）
> "in contrast with the `@NewSpan` annotation, you can also add logs with the `log` parameter." —— **`@ContinueSpan` 独有 `log` 参数**，能自动产出 `.before` / `.after` / `.afterFailure` 三个事件；`@NewSpan` 没有这个参数。

##### 3.3.3 Advanced Tag Setting（p16–p17）

**三种给 span 加 tag 的方式，全部由 `@SpanTag` 注解控制，优先级从高到低**：

| 优先级 | 方式 | 触发条件 |
|---|---|---|
| 1 | **`TagValueResolver` 类型的 bean** + 提供的 name | 指定了 `resolver` 属性 |
| 2 | **表达式求值**（`TagValueExpressionResolver` bean，**默认实现用 SPEL**） | 没给 bean name，但给了 `expression` |
| 3 | **参数的 `toString()` 值** | 以上都没找到 |

> [!warning] SPEL 安全限制（原文 IMPORTANT）
> "You can only reference **properties** from the SPEL expression. **Method execution is not allowed due to security constraints.**"
> 即：**SPEL 表达式里只能引用属性，不允许执行方法**（安全约束）。写 `#{someBean.method()}` 这类是行不通的。

**① Custom Extractor（自定义解析器）**

```java
// 用 resolver 属性指定 TagValueResolver 的实现类
@NewSpan
public void getAnnotationForTagValueResolver(
        @SpanTag(key = "test", resolver = TagValueResolver.class) String test) {
}
```

```java
// 对应的 TagValueResolver bean 实现
@Bean(name = "myCustomTagValueResolver")
public TagValueResolver tagValueResolver() {
    return parameter -> "Value from myCustomTagValueResolver";
}
```

→ 最终 span 上 tag 的值 = **`Value from myCustomTagValueResolver`**。

**② Resolving Expressions for a Value（表达式求值）**

```java
@NewSpan
public void getAnnotationForTagValueExpression(
        @SpanTag(key = "test", expression = "'hello' + ' characters'") String test) {
}
```

- 没有自定义 `TagValueExpressionResolver` 时，走 **SPEL 求值** → tag 值 = **`hello characters`**（注意两个字符串拼接后中间有空格）。
- 想换别的表达式引擎：自己实现 **`TagValueExpressionResolver`** bean。

**③ Using The `toString()` Method**

```java
@NewSpan
public void getAnnotationForArgumentToString(@SpanTag("test") Long param) {
}
```

以 `15` 调用 → span 上 tag 的 **String 值 = `"15"`**。

> [!question] 自测
> 1. `@SpanTag` 同时给了 `resolver` 和 `expression`，谁生效？
> 2. SPEL 表达式里能调用方法吗？为什么？
> 3. `@SpanTag("test")` 什么都没配时，tag 值怎么来的？

#### 3.4 What to Read Next（p17）

理解了 Sleuth 用法和最佳实践后，可继续学**具体特性**（第 4 章），或跳到 how-to。

---

## 篇三 · 核心特性（第 4 章，p17–32）

> [!abstract] 本篇主线
> 第 4 章是整份文档的**心脏**，七块内容按"**传播 → 采样 → Baggage → Brave 集成 → 上报 Zipkin → 日志关联 → 端点**"推进。
> 三条最该记住的结论：
> 1. **采样只影响上报，不影响日志**——`traceId` 无论采样率多少都会出现在日志里。
> 2. **Baggage 默认不会变成 tag**，所以默认**搜不到**；要搜必须先 `tag-fields` 放行。
> 3. **日志关联靠 MDC**（`%X{traceId}` / `%X{spanId}`），Sleuth 是通过改写 `logging.pattern.level` 自动注入的，你一旦自定义该属性就会**覆盖掉**它。

### 4. Spring Cloud Sleuth Features（p17）

本章深入 Sleuth 细节，讲你可能想用和想定制的关键特性。建议先读 Getting Started 和 Using Spring Cloud Sleuth。

#### 4.1 Context Propagation（p17）

| 要点 | 内容 |
|---|---|
| 传播方式 | Trace 通过 **header propagation（请求头传播）** 在服务之间串联 |
| 默认格式 | **B3** |
| 可换格式 | 可以配置**其他 header 格式**，前提是 trace/span ID **与 B3 兼容** |
| 兼容性关键 | **traceId 与 spanId 是小写十六进制（lower-case hex），不是 UUID** |
| 除 ID 之外 | 其他属性（**Baggage**）也可随请求一起传递 |
| Baggage 约束 | **Remote Baggage must be predefined**（远程 baggage 必须预先定义），除此之外是灵活的 |

> [!note] 核心考点：为什么强调 "lower-case hex, not UUID"
> 换传播格式（如 **W3C** `traceparent`）时，ID 的**编码形态**必须能对上 B3：B3 用 **16 或 32 位小写 hex** 表示 64/128-bit ID，而 W3C 也是 hex。若某系统用 **UUID（带连字符、可能大写）**，则**不兼容 B3**，链路会断。这是跨语言/跨框架对接时最常见的断链原因。

**配置传播类型**

```properties
# 值可以是 list，配多个就会同时传播多套 tracing header
spring.sleuth.propagation.type=b3,w3c
```

> [!note] Brave 支持的传播类型（原文明确）
> **AWS、B3、W3C** 三种。

> [!info] 建议复习外部规范：OpenZipkin **B3传播** 头字段
> 一句话概括：B3 用一组 **`X-B3-*` 头** 在 HTTP 上传播 trace 上下文；
> 核心结论是**只需 `TraceId` + `SpanId` 就能接续链路，`Sampled`/`Flags` 决定这一跳是否被采样**。
>
> ⚠️ **出处说明**：本参考文档的 4.1 节**只说了"默认格式是 B3"**，**没有逐项列出头字段名**。下表按 OpenZipkin B3 规范补充，属于**规范知识而非本文档原文**，复习时注意区分。

| B3 头字段 | 含义 | 备注 |
|---|---|---|
| `X-B3-TraceId` | 整条链路的 ID，64 或 128-bit **小写 hex** | 必传 |
| `X-B3-SpanId` | 当前这一跳的 span ID，64-bit 小写 hex | 必传 |
| `X-B3-ParentSpanId` | 父 span 的 ID | **root span 不存在此头** |
| `X-B3-Sampled` | 采样决策：`1`=采样（上报），`0`=不采样 | 不传时由接收方采样器自行决定 |
| `X-B3-Flags` | 调试标志：`1` = debug（强制采样） | 与 `X-B3-Sampled` 二选一语义 |
| `b3`（单头形式） | 压缩写法：`b3={TraceId}-{SpanId}-{Sampling}-{ParentSpanId}` | 文档 p21 提到 **`b3` 头设为 `1` 可强制采样** |

> [!warning] 消息场景的等价物
> 文档 p21 明说：**做 messaging 时，把 `spanFlags` 头设为 `1`** 也能强制采样（HTTP 场景则是 `b3: 1`）。二者是**不同通道下的同一种"强制采样"手段**。

#### 4.2 Sampling（p18）

> [!note] 架构事实
> **Spring Cloud Sleuth 把采样决策下推（push down）给 tracer 实现**（即 Brave）。但有些场景下你**可以在运行时改变采样决策**。

**两类"运行时改决策"的手段**

| 手段 | 配置 / 接口 | 作用 |
|---|---|---|
| 跳过某些 **client span** 的上报 | `spring.sleuth.web.client.skip-pattern` + 路径 pattern | 被匹配的路径**不采样** |
| 自定义判定逻辑 | 提供 `org.springframework.cloud.sleuth.SamplerFunction<org.springframework.cloud.sleuth.http.HttpRequest>` 实现 | 由你定义"某个 `HttpRequest` 何时不该被采样" |

```properties
# 例：跳过这些路径的客户端 span 上报
spring.sleuth.web.client.skip-pattern=/health,/actuator/.*
```

> [!tip] 典型用途
> 健康检查、actuator、静态资源这类**高频低价值**调用，用 `skip-pattern` 屏蔽掉，能显著降低追踪后端压力与成本。

#### 4.3 Baggage（p18–p20）

**定义**（原文拆解）

| 层次 | 说明 |
|---|---|
| 基础 | 分布式追踪靠在**服务内部及跨服务传播字段**把 trace 串起来，最典型是 `traceId` 和 `spanId` |
| 扩展 | 持有这些字段的 context **可以选择性地附带其他字段**，这些字段**无论经过多少服务都必须保持一致** |
| 名字 | 这些额外字段的简单名字就叫 **"**Baggage**"** |

Sleuth 允许你定义：**哪些 baggage 允许存在于 trace context 中**，以及**使用什么 header 名**。

**用 Sleuth API 设置 baggage**（原样保留 + 中文注释）

```java
try (Tracer.SpanInScope ws = this.tracer.withSpan(initialSpan)) {
    // 创建名为 BUSINESS_PROCESS 的 baggage，值为 ALM
    BaggageInScope businessProcess = this.tracer.createBaggage(BUSINESS_PROCESS).set("ALM");
    // 创建名为 COUNTRY_CODE 的 baggage，值为 FO
    BaggageInScope countryCode = this.tracer.createBaggage(COUNTRY_CODE).set("FO");
    try {
        // ... 业务逻辑 ...
    }
}
```

> [!warning] 原文警告（必背）
> **目前对 baggage 的「数量」和「大小」没有任何限制**。但请记住：
> - **太多** baggage → **降低系统吞吐** 或 **增加 RPC 延迟**；
> - **极端情况**下 → 因为**超出传输层 message 或 header 的容量上限**而**直接搞挂应用**。
>
> 实践结论：baggage 只放**真正需要全链路一致的小字段**（如 tenantId、countryCode），**绝不放大对象/长文本**。

**用属性定义 baggage 字段**（无需特殊配置，如名称映射）

| 属性 | 含义 |
|---|---|
| `spring.sleuth.baggage.remote-fields` | **一组 header 名**，表示**接受并传播到远程服务**的 baggage |
| `spring.sleuth.baggage.local-fields` | **一组名字**，只在**本地**传播 |

> [!note] 两个关键规则
> 1. **No prefixing applies with these keys. What you set is literally what is used.** —— **不会加前缀**，你写什么就用什么（不像 tag 常被加 `baggage.` 前缀）。
> 2. 在这两个属性里配的名字，**都会产生一个同名的 Baggage**。

**把 baggage 自动写进 Slf4j 的 MDC**

```properties
# 列出允许进入 MDC 的 local 或 remote key
spring.sleuth.baggage.correlation-fields=country-code
```

效果：把 `country-code` 这个 baggage 的值放进 MDC。

> [!warning] 延迟一跳（最容易踩的坑）
> 原文明确：**该额外字段是"从下一个下游 trace context 开始"才被传播并加入 MDC 的**（"propagated and added to MDC starting with the next downstream trace context"）。
> 也就是说：**当前 span 内设置后，当前 context 的 MDC 里未必马上能看到**。
>
> **想要立刻在当前 trace context 生效**，必须把该字段配置为 **flush on update**：

```java
// ① 配置：声明 BaggageField
@Bean
BaggageField countryCodeField() {
    return BaggageField.create("country-code");
}

// ② 配置：用 MDCScopeDecorator 把它挂到 MDC，并 flushOnUpdate
@Bean
ScopeDecorator mdcScopeDecorator() {
    return MDCScopeDecorator.newBuilder()
            .clear()                                   // 清空已有（避免残留）
            .add(SingleCorrelationField.newBuilder(countryCodeField())
                    .flushOnUpdate()                   // 关键：更新时立刻刷到 MDC
                    .build())
            .build();
}
```

```java
// ③ 业务代码：直接更新值，MDC 立即同步
@Autowired
BaggageField countryCodeField;

countryCodeField.updateValue("new-value");
```

> [!warning] 性能警告（原文）
> **Remember that adding entries to MDC can drastically decrease the performance of your application!**
> 往 **MDC** 里塞东西会**大幅降低应用性能**，只放必要的字段。

**让 baggage 变成 tag（以便能搜）**

```properties
# 列出允许作为 tag 的 baggage key
spring.sleuth.baggage.tag-fields=country-code
```

关闭整个功能：

```properties
spring.sleuth.propagation.tag.enabled=false
```

#### 4.3.1 Baggage versus Tags（p19–p20）

> [!note] 核心对比（必背）
> - **Baggage**：像 trace ID 一样，**附着在 message 或 request 上，通常作为 header** 传播。
> - **Tag**：是**随 Span 一起发送到 **Zipkin** 的 key-value 对**。
> - **Baggage 的值默认不会被加进 span** —— 这意味着**除非你主动 opt-in，否则无法基于 baggage 搜索**。

| 维度 | Baggage | Tag |
|---|---|---|
| 载体 | 随 request/message（**header**）传播 | 随 **Span** 上报 |
| 是否跨服务传播 | ✅ 是（remote-fields 放行后） | ❌ 不传播，只属于当前 span |
| 是否进入 **Zipkin** 可搜索 | ❌ 默认不进（**opt-in** 才行） | ✅ 默认进 |
| 是否可进 **MDC** | 需配 `correlation-fields` | 不直接 |
| 开销 | **每次 RPC 都要带上**，成本高 | 只在 span 上报时带上 |
| 数量限制 | **无限制（危险）** | 随 span 大小 |
| 典型用途 | 全链路需要一致的上下文（tenant、country-code、业务单号） | 描述这一跳发生了什么（http.status_code、error） |

配置示例（p20 原文 YAML）：

```yaml
spring:
  sleuth:
    baggage:
      foo: bar              # 直接设一个 baggage 键值对
      remoteFields:         # 允许跨服务传播的 baggage（同时决定 header 名）
        - country-code
        - x-vcap-request-id
      tagFields:            # 允许同时作为 tag 上报的 baggage（这样才能搜）
        - country-code
```

> [!question] 自测
> 1. `country-code` 只配在 `remoteFields` 没配 `tagFields`，能在 Zipkin 里搜到吗？（答：不能）
> 2. baggage 配了 `correlation-fields` 后，为什么当前 span 的日志里可能看不到？（答：默认从**下一个下游 context** 才生效，需 `flushOnUpdate()`）
> 3. baggage 和 tag 谁会随每次 RPC 传输？（答：baggage）

#### 4.4 OpenZipkin Brave Tracer Integration（p20）

- Sleuth 通过 **`spring-cloud-sleuth-brave` 模块里的 bridge** 与 OpenZipkin Brave tracer 集成。
- 你可以**二选一**在代码里使用：**Sleuth 的 API** 或 **Brave 的 API**（例如 Sleuth 的 `Tracer` 或 Brave 的 `Tracer`）。
- 想直接用 tracer 实现自身的 API，请去读它们（Brave）的文档。

##### 4.4.1 Brave Basics（p20）

**最常用的核心类型**

| 类型 | 用途 |
|---|---|
| `brave.SpanCustomizer` | **修改正在进行中的 span**（改 name、加 tag） |
| `brave.Tracer` | **ad-hoc 地开启新 span** |

**Brave 项目最相关的文档**（原文给出的三个链接主题）

| 主题 | 用途 |
|---|---|
| Brave's core library | 核心库 |
| Baggage (propagated fields) | 传播字段即 baggage |
| HTTP tracing | HTTP 埋点 |

##### 4.4.2 Brave Sampling（p20–p21）

> [!note] 三条采样根本事实（必背）
> 1. **采样只作用于追踪后端**（如 **Zipkin**）。
> 2. **Trace ID 无论采样率多少都会出现在日志里**（"Trace IDs appear in logs regardless of sample rate"）—— 这是 Sleuth 最有价值的特性之一：**日志永远可用于排障，采样只决定"是否上报可视化"**。
> 3. 采样是**防止系统过载**的手段：**一致地追踪一部分请求，而不是全部**（consistently tracing some, but not all）。

| 配置项 | 默认值 / 说明 |
|---|---|
| `spring.sleuth.sampler.rate` | **默认每秒 10 条 trace**；该默认值适用于"我们已知 Sleuth 除了日志之外还被用作别的用途"的场景 |
| >100 | **每秒超过 100 条 trace 要极度谨慎**，可能**压垮 tracing 系统** |

**Java Config 声明式自定义采样器**（原文示例）

```java
@Bean
public Sampler defaultSampler() {
    return Sampler.ALWAYS_SAMPLE;   // 全采样（生产慎用）
}
```

> [!tip] 强制单条请求被采样（调试利器）
> - **HTTP**：把请求头 **`b3` 设为 `1`**；
> - **Messaging**：把 **`spanFlags` 头设为 `1`**。
> 二者都会**无视配置，强制当前请求被采样**。

> [!warning] Refresh Scope 与死锁（难点）
> 默认情况下，**sampler 会与 refresh scope 机制协同工作**：你可以在运行时改采样属性、refresh 应用，改动即生效。
> 但：**"在 sampler 周围创建代理，并从 `@PostConstruct` 方法中过早调用它"，有时会导致死锁。**
> **两种解法**：
> 1. **显式创建 sampler bean**（不要让 Sleuth 用代理包装）；
> 2. 设 **`spring.sleuth.sampler.refresh.enabled=false`** 关闭 refresh scope 支持。
>
> 复习结论：遇到启动期莫名其妙的死锁/挂起，先怀疑 sampler 的 refresh scope 代理 + `@PostConstruct` 过早调用。

##### 4.4.3 Brave Baggage Java configuration（p21）

> [!tip] 何时用 Java Config
> 原文：**如果你要做的事比上面的属性配置更高级，就不要定义属性，改用 `@Bean` 配置**。

| Customizer / 类型 | 作用 |
|---|---|
| `BaggagePropagationCustomizer` | **设置 baggage 字段** |
| `SingleBaggageField` | **控制某个 Baggage 的 header 名** |
| `CorrelationScopeCustomizer` | **设置 **MDC** 字段** |
| `SingleCorrelationField` | **改变某个 Baggage 的 MDC 名**，或控制**更新时是否 flush** |

##### 4.4.4 Brave Customizations（p21–p22）

> [!note] 机制
> `brave.Tracer` 对象**完全由 Sleuth 管理**，所以你几乎不需要干预它。但 Sleuth 支持一批 **Customizer** 类型，让你配置**自动配置或属性没覆盖到**的东西。
> **只要把下列类型定义成 Bean，Sleuth 就会调用它来定制行为。**

| Customizer Bean 类型 | 定制范围 |
|---|---|
| `RpcTracingCustomizer` | **RPC** 的 tagging 与 sampling 策略 |
| `HttpTracingCustomizer` | **HTTP** 的 tagging 与 sampling 策略 |
| `MessagingTracingCustomizer` | **消息**的 tagging 与 sampling 策略 |
| `CurrentTraceContextCustomizer` | 集成 decorator，如 correlation |
| `BaggagePropagationCustomizer` | 在**进程内及通过 header** 传播 baggage 字段 |
| `CorrelationScopeDecoratorCustomizer` | 作用域装饰，如 **MDC（日志）字段关联** |

**Brave Sampling Customizations**（4.4.4 下的无编号小节，p22）

| 需求 | 做法 |
|---|---|
| 需要 **client 采样** | 注册 `brave.sampler.SamplerFunction<HttpRequest>` 类型 bean，**bean 名必须是 `sleuthHttpClientSampler`** |
| 需要 **server 采样** | 同类型 bean，**bean 名 `sleuthHttpServerSampler`** |
| 便利注解 | `@HttpClientSampler` / `@HttpServerSampler`，可用于**注入正确的 bean**，或通过它们的**静态 `NAME` 字段**引用 bean 名 |

参考实现：Brave 仓库 `instrumentation/http#sampling-policy` 有**基于路径的 sampler** 示例。

> [!note] `SkipPatternProvider` 用法
> 如果你想**完全重写 `HttpTracing` bean**，可以用 **`SkipPatternProvider`** 接口**取得"不应被采样"的 URL Pattern**。下面是服务端 `Sampler<HttpRequest>` 里的用法（原文示例）：

```java
@Configuration(proxyBeanMethods = false)
class Config {
  @Bean(name = HttpServerSampler.NAME)                       // 即 "sleuthHttpServerSampler"
  SamplerFunction<HttpRequest> myHttpSampler(SkipPatternProvider provider) {
     Pattern pattern = provider.skipPattern();               // 取出配置的 skip pattern
     return request -> {
         String url = request.path();
         boolean shouldSkip = pattern.matcher(url).matches();
         if (shouldSkip) {
             return false;                                   // 明确不采样
         }
         return null;                                        // 返回 null = 交给全局采样器决定
     };
  }
}
```

> [!warning] 返回值语义
> **返回 `null` ≠ 不采样**，而是**"放弃本次判定、交给全局采样器"**。想强制不采样必须显式 `return false`。这个约定在 Brave 的 `SamplerFunction` 里通用（messaging 也一样）。

##### 4.4.5 Brave Messaging（p22–p23）

- Sleuth **自动配置 `MessagingTracing` bean**，它是 **Kafka 或 JMS 等消息埋点的基础**。

| 需求 | bean 类型 | bean 名 |
|---|---|---|
| producer 采样 | `brave.sampler.SamplerFunction<MessagingRequest>` | **`sleuthProducerSampler`** |
| consumer 采样 | 同上 | **`sleuthConsumerSampler`** |

便利注解：**`@ProducerSampler`** / **`@ConsumerSampler`**（同样有静态 `NAME` 字段）。

**原文示例：每秒采样 100 条 consumer 请求，但 `"alerts"` channel 除外；其他请求用 `Tracing` 组件提供的全局速率**

```java
@Configuration(proxyBeanMethods = false)
class Config {
  @Bean(name = ConsumerSampler.NAME)                          // "sleuthConsumerSampler"
  SamplerFunction<MessagingRequest> myMessagingSampler() {
     return MessagingRuleSampler.newBuilder()
             .putRule(channelNameEquals("alerts"), Sampler.NEVER_SAMPLE)   // alerts 频道永不采样
             .putRule(Matchers.alwaysMatch(), RateLimitingSampler.create(100)) // 其余每秒 100 条
             .build();
  }
}
```

> [!note] 规则匹配顺序
> `MessagingRuleSampler` 按 **putRule 的先后顺序**匹配：`alerts` 先命中走 `NEVER_SAMPLE`，其余落到 `alwaysMatch()` 的限流采样器。**具体规则必须写在 `alwaysMatch()` 之前**，否则永远命中不到。

##### 4.4.6 Brave Opentracing（p23）

> [!note] 与 [[OpenTracing]] 的关系（一句话）
> **Sleuth → Brave 是默认实现；Brave 与 [[OpenTracing]] 之间通过官方 bridge 打通**。
> 做法：把 **`io.opentracing.brave:brave-opentracing`** 加到 classpath，**`OpenTracing` 的 `Tracer` 就会被自动装配**。

| 层 | 组件 |
|---|---|
| 埋点与 Spring 集成 | Spring Cloud Sleuth |
| 默认 tracer 实现 | OpenZipkin **Brave** |
| 厂商中立 API（可选） | OpenTracing（经 `brave-opentracing` bridge 适配到 Brave） |
| 后端 | **Zipkin**（OpenZipkin 兼容系统） |

> [!warning] 别搞反依赖方向
> 是 **Brave 实现在前，OpenTracing 通过 bridge 适配到 Brave**，不是 Brave 实现 OpenTracing。因此在 Sleuth 3.1 里，**直接用 Sleuth/Brave API 是一等公民**，OpenTracing 只是兼容层（且 OpenTracing 已并入 OpenTelemetry）。

#### 4.5 Sending Spans to Zipkin（p23–p25）

> [!note] 接入成本
> **不管选哪种 tracer 实现，只要把 `spring-cloud-sleuth-zipkin` 加到 classpath，就开始向 **Zipkin** 发送 span 了**。可选 **HTTP** 或 **messaging** 两种通道。

**基础配置**

| 配置 | 示例 / 说明 |
|---|---|
| `spring.zipkin.baseUrl` | `https://192.168.99.100:9411/`（**span 关闭时通过 HTTP 异步发送**） |
| 走服务发现 | `spring.zipkin.baseUrl: https://zipkinserver/`（URL 里写 Zipkin 的 **service ID**） |
| 关闭服务发现 | `spring.zipkin.discovery-client-enabled=false` |

```properties
# 直接指定地址
spring.zipkin.baseUrl: https://192.168.99.100:9411/

# 或通过服务发现：URL 里放 Zipkin 的 service ID
spring.zipkin.baseUrl: https://zipkinserver/

# 不想走服务发现就关掉
# spring.zipkin.discovery-client-enabled=false
```

> [!note] 服务发现开启时的行为
> 开启 Discovery Client 后，Sleuth 用 **`LoadBalancerClient`** 去找 Zipkin Server 的 URL，因此**你可以配置负载均衡**。

**选择发送通道（sender type）**

> [!warning] 必考点
> 如果 classpath 上**同时有 `web`、`rabbit`、`activemq`、`kafka`**，你必须**显式挑选**发送方式：给 `spring.zipkin.sender.type` 设 `web`、`rabbit`、`activemq` 或 `kafka`。

```properties
spring.zipkin.sender.type: web
```

| `sender.type` | 通道 |
|---|---|
| `web` | HTTP |
| `rabbit` | RabbitMQ |
| `activemq` | ActiveMQ |
| `kafka` | Kafka |

**HTTP sender 的实现选择**：

| 应用类型 | 使用的 sender |
|---|---|
| **非响应式**应用 | 基于 **RestTemplate** 的 span sender |
| **响应式**应用 | 基于 **WebClient** 的 span sender |

**定制发送用的 RestTemplate**

```java
// 方式一：定制 Sleuth 创建好的 RestTemplate
@Bean
ZipkinRestTemplateCustomizer myZipkinRestTemplateCustomizer() {
    return new ZipkinRestTemplateCustomizer() {
        @Override
        public RestTemplate customizeTemplate(RestTemplate restTemplate) {
            // customize the RestTemplate（如加超时、拦截器）
            return restTemplate;
        }
    };
}

// 方式二：完全接管 RestTemplate 的创建过程
@Bean
ZipkinRestTemplateProvider myZipkinRestTemplateProvider() {
    return MyRestTemplate::new;
}
```

**响应式应用定制 WebClient.Builder**

```java
@Bean
ZipkinWebClientBuilderProvider myZipkinWebClientBuilderProvider() {
    // 自建，或从 Spring 容器里注入一个已有的
    return () -> WebClient.builder();
}
```

**API 路径**

> [!note] 默认值
> 默认 api path 会根据 encoder 版本设为 **`api/v2/spans`** 或 **`api/v1/spans`**。
> 自定义（空值场景设 `""`）：

```properties
spring.zipkin.api-path: v2/path2
```

##### 4.5.1 Custom service name（p25）

| 默认行为 | 覆盖方式 |
|---|---|
| Sleuth 默认假定：发给 Zipkin 的 span，其 **service name = `spring.application.name`** | 用 `spring.zipkin.service.name` 显式覆盖 |

```properties
spring.zipkin.service.name: myService
```

> [!tip] 何时需要
> 同一个应用想**在 Zipkin 里以另一个名字出现**时（如灰度实例、多租户共用代码库、合并多个微服务的视图）。

##### 4.5.2 Host Locator（p25）

> [!warning] 概念澄清（原文自己强调）
> 本节讲的是**从服务发现定义 host**，**不是**"通过服务发现找 Zipkin"（后者是 4.5 里的 `discovery-client-enabled`）。

**默认解析顺序**

1. 从 **server properties** 取 host name 和 port；
2. 若没设置，则**从网络接口（network interfaces）取 host name**。

**改用服务注册中心里的实例地址**：

```properties
spring.zipkin.locator.discovery.enabled: true
```

> [!note] 适用范围
> 该属性**对 HTTP 型和 Stream 型 span 上报都适用**。

##### 4.5.3 Customization of Reported Spans（p25–p26）

**背景**：Sleuth 生成的 span 使用**固定名称**，有些用户想**根据 tag 的值修改名称**。

**跳过上报某些 span（SpanFilter）**

| 属性 | 作用 |
|---|---|
| `spring.sleuth.span-filter.span-name-patterns-to-skip` | **默认的** span 名跳过 pattern |
| `spring.sleuth.span-filter.additional-span-name-patterns-to-skip` | **追加** 跳过 pattern（在已有基础上追加） |
| `spring.sleuth.span-filter.enabled` | 设 `false` **关闭**该功能 |

> [!tip] 实践建议
> 要加自己的跳过规则，**用 `additional-` 那个属性**，不要覆盖 `span-name-patterns-to-skip`（否则会丢掉默认规则）。

**Brave Customization of Reported Spans**（本节内无编号小节，p25–p26）

> [!warning] 适用范围
> 原文标注：**本节仅适用于 Brave tracer**。

做法：实现 **`SpanHandler`**。下面注册两个 `SpanHandler` bean（原文示例）：

```java
@Bean
SpanHandler handlerOne() {
    return new SpanHandler() {
        @Override
        public boolean end(TraceContext traceContext, MutableSpan span, Cause cause) {
            span.name("foo");
            return true; // keep this span（返回 true = 保留该 span，继续上报）
        }
    };
}

@Bean
SpanHandler handlerTwo() {
    return new SpanHandler() {
        @Override
        public boolean end(TraceContext traceContext, MutableSpan span, Cause cause) {
            span.name(span.name() + " bar");
            return true; // keep this span
        }
    };
}
```

> [!note] 执行结果
> 在上报（如发到 Zipkin）**之前**，span 名被依次改成 `foo` → `foo bar`，最终上报的 span 名为 **`foo bar`**。
> 结论：`SpanHandler.end()` 是**上报前的最后一道拦截点**，返回值 `boolean` 表示**是否保留**（返回 `false` 即丢弃，等价于过滤）。

##### 4.5.4 Overriding the auto-configuration of Zipkin（p26–p27）

> [!note] 背景
> **从 2.1.0 版本起**，Spring Cloud Sleuth 支持**同时向多个追踪系统发送 trace**。
> 要让这事成立，**每个追踪系统都需要有一个 `Reporter<Span>` 和一个 `Sender`**。
> 想覆盖默认 bean，**必须给它们指定特定的名字**：
> - **`ZipkinAutoConfiguration.REPORTER_BEAN_NAME`**
> - **`ZipkinAutoConfiguration.SENDER_BEAN_NAME`**

```java
@Configuration(proxyBeanMethods = false)
protected static class MyConfig {
    // 用约定的 bean 名覆盖 Reporter
    @Bean(ZipkinAutoConfiguration.REPORTER_BEAN_NAME)
    Reporter<zipkin2.Span> myReporter(
            @Qualifier(ZipkinAutoConfiguration.SENDER_BEAN_NAME) MySender mySender) {
        return AsyncReporter.create(mySender);
    }

    // 用约定的 bean 名覆盖 Sender
    @Bean(ZipkinAutoConfiguration.SENDER_BEAN_NAME)
    MySender mySender() {
        return new MySender();
    }

    static class MySender extends Sender {
        private boolean spanSent = false;

        boolean isSpanSent() {
            return this.spanSent;
        }

        @Override
        public Encoding encoding() {
            return Encoding.JSON;                 // JSON 编码
        }

        @Override
        public int messageMaxBytes() {
            return Integer.MAX_VALUE;             // 单条消息最大字节数
        }

        @Override
        public int messageSizeInBytes(List<byte[]> encodedSpans) {
            return encoding().listSizeInBytes(encodedSpans);
        }

        @Override
        public Call<Void> sendSpans(List<byte[]> encodedSpans) {
            this.spanSent = true;                 // 真正发送（此处只是标记，测试用）
            return Call.create(null);
        }
    }
}
```

> [!tip] 记忆点
> 自定义 Sender 要实现的四个方法：`encoding()` / `messageMaxBytes()` / `messageSizeInBytes()` / `sendSpans()`；Reporter 通常用 **`AsyncReporter.create(sender)`**（异步、批量），这也是默认行为（p23 说"communication is asynchronous"）。

#### 4.6 Log integration（p28–p29）

> [!note] 核心机制
> Sleuth 用一批变量**配置日志上下文**，包括：
> - **service name**：`%{spring.zipkin.service.name}`，若未设则用 `%{spring.application.name}`
> - **span ID**：`%{spanId}`
> - **trace ID**：`%{traceId}`
>
> 作用：**帮你把日志和分布式 trace 关联起来**，并让你自由选择排障工具。

**排障姿势**（原文描述）

1. 找到任何一条 error 日志；
2. 从消息里**取出 trace ID**；
3. **粘到分布式追踪系统里**，即可可视化整条 trace —— **不管这条请求最终打到了多少个服务**。

**原文示例（两个服务的日志，同一 traceId）**

```
backend.log:  2020-04-09 17:45:40.516 ERROR
[backend,5e8eeec48b08e26882aba313eb08f0a4,dcc1df555b5777b3] 97203 --- [nio-9000-exec-
1] o.s.c.s.i.web.ExceptionLoggingFilter     : Uncaught exception thrown

frontend.log: 2020-04-09 17:45:40.574 ERROR
[frontend,5e8eeec48b08e26882aba313eb08f0a4,82aba313eb08f0a4] 97192 --- [nio-8081-exec-
2] o.s.c.s.i.web.ExceptionLoggingFilter     : Uncaught exception thrown
```

> [!note] 读这段日志（必会）
> - 两条日志的 **traceId 相同**：`5e8eeec48b08e26882aba313eb08f0a4`（**128-bit / 32 位小写 hex**）。
> - **spanId 不同**：`dcc1df555b5777b3`（backend 自己的 span）vs `82aba313eb08f0a4`（frontend 的 span）。
> - 注意 frontend 的 spanId `82aba313eb08f0a4` 恰好是 traceId 的**后 16 位**——说明 **frontend 是 root span（spanId = traceId 的低 64 位）**，backend 是它的子 span。这正是判断"谁是入口服务"的实用技巧。
> - 应用名分别为 `backend` / `frontend`，来自各自的 `spring.application.name`。
> - 类名是 **`o.s.c.s.i.web.ExceptionLoggingFilter`**（Sleuth 自带的异常日志过滤器）。

> [!warning] 关闭方式（原文明说两种）
> 该日志配置是 **Sleuth 自动装配**的，可这样关掉：
> 1. **`spring.sleuth.enabled=false`**（干脆禁用 Sleuth）；
> 2. **自己设置 `logging.pattern.level` 属性** —— 一旦你自定义它，就会**覆盖** Sleuth 的自动配置。

> [!warning] 最经典的坑
> 很多项目为了加自定义日志字段，在 `application.yml` 里写了 `logging.pattern.level`，结果**日志里的 `[appname,traceId,spanId]` 突然消失了**。原因就是上面第 2 条：**你的配置覆盖了 Sleuth 的注入**。
> **正确做法**：把自己的内容**追加**到 Sleuth 的 pattern 上，而不是替换。

> [!info] 建议复习原书图表：p28 «Kibana 中的日志排序»
> 一句话概括：用 Kibana/Splunk 等日志聚合工具按 traceId 把跨服务的事件**按时间排序**展示；
> 核心结论是**只要有 traceId，就能脱离追踪系统、单纯靠日志聚合还原一次调用的先后次序**——这也是"采样不影响日志"的最大价值。

**Logstash Grok 模式（原文）**

```ruby
filter {
  # pattern matching logback pattern
  grok {
    match => { "message" =>
"%{TIMESTAMP_ISO8601:timestamp}\s+%{LOGLEVEL:severity}\s+\[%{DATA:service},%{DATA:trace},%{DATA:span}\]\s+%{DATA:pid}\s+---
\s+\[%{DATA:thread}\]\s+%{DATA:class}\s+:\s+%{GREEDYDATA:rest}" }
  }
  date {
    match => ["timestamp", "ISO8601"]
  }
  mutate {
    remove_field => ["timestamp"]     # 解析完丢掉原始 timestamp 字段
  }
}
```

> [!tip] Cloud Foundry 专用变体（原文旁注）
> 如果日志来自 **Cloud Foundry**，Grok 要在开头多匹配一段 **`(?m)OUT`**：

```ruby
filter {
  # pattern matching logback pattern
  grok {
    match => { "message" =>
"(?m)OUT\s+%{TIMESTAMP_ISO8601:timestamp}\s+%{LOGLEVEL:severity}\s+\[%{DATA:service},%{DATA:trace},%{DATA:span}\]\s+%{DATA:pid}\s+---
\s+\[%{DATA:thread}\]\s+%{DATA:class}\s+:\s+%{GREEDYDATA:rest}" }
  }
  date {
    match => ["timestamp", "ISO8601"]
  }
  mutate {
    remove_field => ["timestamp"]
  }
}
```

**Grok 解析出的字段**（从 pattern 可直接读出）

| 字段 | 来源 |
|---|---|
| `timestamp` | `%{TIMESTAMP_ISO8601}` |
| `severity` | `%{LOGLEVEL}` |
| `service` | 方括号内第 1 段（应用名） |
| `trace` | 方括号内第 2 段（**traceId**） |
| `span` | 方括号内第 3 段（**spanId**） |
| `pid` | 进程号 |
| `thread` | 线程名 |
| `class` | logger 名 |
| `rest` | 剩余消息体（`GREEDYDATA`） |

##### 4.6.1 JSON Logback with Logstash（p29–p31）

**目标**：不想存文本日志，而是存 **Logstash 能直接消费的 JSON**。

**① 依赖设置**（原文用 `groupId:artifactId:version` 简写）

| 步骤 | 内容 |
|---|---|
| 1 | 确保 **Logback** 在 classpath 上：**`ch.qos.logback:logback-core`** |
| 2 | 加 **Logstash Logback encoder**：例如用 4.6 版 → **`net.logstash.logback:logstash-logback-encoder:4.6`** |

**② Logback 配置**（`logback-spring.xml`，原文完整示例）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- 引入 Boot 默认的 logback defaults -->
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <!-- 把 spring.application.name 暴露成 logback 变量 springAppName -->
    <springProperty scope="context" name="springAppName" source="spring.application.name"/>
    <!-- 例：日志输出到项目 build 目录 -->
    <property name="LOG_FILE" value="${BUILD_FOLDER:-build}/${springAppName}"/>
    <!-- 可以覆盖这段以使用自定义 pattern -->
    <property name="CONSOLE_LOG_PATTERN"
              value="%clr(%d{yyyy-MM-dd HH:mm:ss.SSS}){faint}
%clr(${LOG_LEVEL_PATTERN:-%5p}) %clr(${PID:- }){magenta} %clr(---){faint}
%clr([%15.15t]){faint} %clr(%-40.40logger{39}){cyan} %clr(:){faint}
%m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}"/>
    <!-- Appender：输出控制台 -->
    <appender name="console" class="ch.qos.logback.core.ConsoleAppender">
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <!-- 控制台日志的最低级别 -->
            <level>DEBUG</level>
        </filter>
        <encoder>
            <pattern>${CONSOLE_LOG_PATTERN}</pattern>
            <charset>utf8</charset>
        </encoder>
    </appender>
    <!-- Appender：输出到普通文件 -->
    <appender name="flatfile" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_FILE}</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_FILE}.%d{yyyy-MM-dd}.gz</fileNamePattern>
            <maxHistory>7</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>${CONSOLE_LOG_PATTERN}</pattern>
            <charset>utf8</charset>
        </encoder>
    </appender>
    <!-- Appender：以 JSON 格式输出到文件 -->
    <appender name="logstash" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_FILE}.json</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_FILE}.json.%d{yyyy-MM-dd}.gz</fileNamePattern>
            <maxHistory>7</maxHistory>
        </rollingPolicy>
        <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
            <providers>
                <timestamp>
                    <timeZone>UTC</timeZone>
                </timestamp>
                <pattern>
                    <pattern>
                        {
                        "timestamp": "@timestamp",
                        "severity": "%level",
                        "service": "${springAppName:-}",
                        "trace": "%X{traceId:-}",       <!-- 从 MDC 取 traceId -->
                        "span": "%X{spanId:-}",         <!-- 从 MDC 取 spanId -->
                        "pid": "${PID:-}",
                        "thread": "%thread",
                        "class": "%logger{40}",
                        "rest": "%message"
                        }
                    </pattern>
                </pattern>
            </providers>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="console"/>
        <!-- 需要 JSON 日志时取消下面两行注释 -->
        <!--<appender-ref ref="logstash"/>-->
        <!--<appender-ref ref="flatfile"/>-->
    </root>
</configuration>
```

> [!note] 三个关键点（必背）
> 1. **traceId / spanId 是从 **MDC** 里取的**：`"trace": "%X{traceId:-}"`、`"span": "%X{spanId:-}"`。**`%X{key:-}` 是 Logback 语法，表示从 MDC 取值、缺省为空字符串**。这也是 JSON 日志能带上链路信息的唯一原因。
> 2. 该配置把日志以 **JSON 格式写到 `build/${spring.application.name}.json`**；另外两个 appender（console、flatfile）**默认被注释掉**。
> 3. 日志 pattern 与上一节（4.6）展示的相同。

> [!warning] 使用 `logback-spring.xml` 的硬性要求（原文旁注）
> **如果你用自定义的 `logback-spring.xml`，必须把 `spring.application.name` 放在 `bootstrap` 配置文件里，而不是 `application` 配置文件里**，否则你的自定义 logback 文件**读不到这个属性**。
> （后果：日志里的应用名为空 / `${springAppName:-}` 退化成空串。）

#### 4.7 Self Documenting Spans（p31）

> [!note] 核心机制
> 通过 **`DocumentedSpan` 抽象**引入了一种**声明式**表示 span 配置的方式。
> **通过分析 Sleuth 源码，会自动生成一份包含所有 span 特征的附录**（**包括允许的 tag key 和 event 名**）。
> 详见 **Sleuth Spans 附录**（= 本文档 **6.31 节，p76–92**）。

> [!tip] 为什么重要
> 6.31 那 39 张表**不是手写的**，而是从 `DocumentedSpan` 声明里**自动导出**的。因此它是**权威且与代码同步**的字典——排查"这个 span 到底叫什么、能带哪些 tag"时，查 6.31 而不是猜。

#### 4.8 Traces Actuator Endpoint（p32）

| 项 | 内容 |
|---|---|
| 端点 | **`/actuator/traces`**，**存储已完成的 span（finished spans）** |
| 查询方式 1 | **HTTP GET** —— **只取回**已存储的 span 列表 |
| 查询方式 2 | **HTTP POST** —— **取回列表并清空** |
| 队列大小 | **`management.endpoint.traces.queue-size`** |

> [!warning] GET 与 POST 的语义差异（易混）
> - **GET = 只读**（列表保留）；
> - **POST = 读 + 清空**（读一次就没了）。
> 想反复观察就别用 POST。

#### 4.9 What to Read Next（p32）

- 想深入了解本节出现的类 → 直接浏览**源码**。
- 有具体问题 → 看 **how-to 章节**（第 5 章）。
- 已熟悉核心特性 → 继续读 **Spring Cloud Sleuth 的集成**（第 6 章）。

---

## 篇四 · How-to 指南（第 5 章，p32–44）

> [!abstract] 本篇主线
> 11 个高频"怎么做"问题。**最高价值的是 5.4（看不到 span 的三连排查）和 5.5（为什么 RestTemplate 不生效）**——这两个是线上 90% 问题的根因。
> 一句话记住 5.5：**你 `new` 出来的客户端，Sleuth 埋不进去；必须是 Spring bean。**

### 5. "How-to" Guides（p32）

- 本章覆盖"how do I do that…?"类常见问题，**不穷尽**，但覆盖相当多。
- 没覆盖到的：去 **stackoverflow.com**（打 **`spring-cloud-sleuth`** tag）找或提问。
- 欢迎提 PR 补充 how-to。

#### 5.1 How to Set Up Sleuth with Brave?（p32–p33）

**答案：把 Sleuth starter 加到 classpath。**

Maven：

```xml
<dependencyManagement>
     <dependencies>
         <dependency>
             <groupId>org.springframework.cloud</groupId>
             <artifactId>spring-cloud-dependencies</artifactId>
             <version>${release.train-version}</version>
             <type>pom</type>
             <scope>import</scope>
         </dependency>
     </dependencies>
</dependencyManagement>
<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>
```

Gradle：

```groovy
dependencyManagement {
   imports {
       mavenBom "org.springframework.cloud:spring-cloud-dependencies:${releaseTrainVersion}"
   }
}
dependencies {
   implementation "org.springframework.cloud:spring-cloud-starter-sleuth"
}
```

> [!note] 结论
> **`spring-cloud-starter-sleuth` 一个依赖即可**，Brave 随 starter 传递进来，无需额外声明 Brave。

#### 5.2 How to Set Up Sleuth with Brave & Zipkin via HTTP?（p33–p34）

**答案：加 Sleuth starter + Zipkin。**

Maven（在 5.1 基础上多加一个）：

```xml
<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-sleuth-zipkin</artifactId>
</dependency>
```

Gradle：

```groovy
dependencies {
   implementation "org.springframework.cloud:spring-cloud-starter-sleuth"
   implementation "org.springframework.cloud:spring-cloud-sleuth-zipkin"
}
```

> [!note] 依赖名辨析（易错）
> 是 **`spring-cloud-sleuth-zipkin`**（无 `starter` 字样），**不是** `spring-cloud-starter-zipkin`（后者在 3.0.0 已被移除，见 5.4.2）。

#### 5.3 How to Set Up Sleuth with Brave & Zipkin via Messaging?（p34–p37）

**答案：想用 RabbitMQ / Kafka / ActiveMQ 代替 HTTP，就加 `spring-rabbit` / `spring-kafka` / `org.apache.activemq:activemq-client`。**

> [!note] 两个关键默认值
> - **默认 destination name 是 `Zipkin`**。
> - **如果用 Kafka，必须显式加 Kafka 依赖**（原文强调）。

**① Kafka**

Maven 追加：

```xml
<dependency>
   <groupId>org.springframework.kafka</groupId>
   <artifactId>spring-kafka</artifactId>
</dependency>
```

Gradle 追加：

```groovy
implementation "org.springframework.kafka:spring-kafka"
```

配套属性：

```properties
spring.zipkin.sender.type: kafka
```

**② RabbitMQ**

Maven / Gradle 追加 **`org.springframework.amqp:spring-rabbit`**：

```xml
<dependency>
   <groupId>org.springframework.amqp</groupId>
   <artifactId>spring-rabbit</artifactId>
</dependency>
```

```groovy
implementation "org.springframework.amqp:spring-rabbit"
```

**③ ActiveMQ**

Maven / Gradle 追加 **`org.apache.activemq:activemq-client`**：

```xml
<dependency>
   <groupId>org.apache.activemq</groupId>
   <artifactId>activemq-client</artifactId>
</dependency>
```

```groovy
implementation "org.apache.activemq:activemq-client"
```

配套属性：

```properties
spring.zipkin.sender.type: activemq
```

> [!warning] 原文缺失（如实标注）
> 本节对 **Kafka** 和 **ActiveMQ** 都给出了对应的 `spring.zipkin.sender.type`，但**在 RabbitMQ 那一段没有给出该属性的取值**。
> 按 4.5 节的枚举（`web` / `rabbit` / `activemq` / `kafka`），RabbitMQ 应为 **`spring.zipkin.sender.type: rabbit`**，但这是**由 4.5 节推断**的，原文此处缺失。

> [!tip] 三种通道对比（速记）

| 通道 | 依赖 | `spring.zipkin.sender.type` | 默认 destination |
|---|---|---|---|
| HTTP | 无额外依赖（web 在 classpath 即可） | `web` | — |
| Kafka | `spring-kafka` | `kafka` | `Zipkin` |
| RabbitMQ | `spring-rabbit` | `rabbit`（原文未写，由 4.5 推断） | `Zipkin` |
| ActiveMQ | `activemq-client` | `activemq` | `Zipkin` |

#### 5.4 How to See Spans in an External System?（p38）

> [!note] 排查三连（原文列出的三大根因，必背）
> 如果看不到 span 上报到外部系统（如 **Zipkin**），**最可能是**：
> 1. **你的 span 没被采样**；
> 2. **你忘了加上报用的依赖**（如 `spring-cloud-sleuth-zipkin`）；
> 3. **你跟外部系统的连接配错了**。

##### 5.4.1 Your Span Is Not Being Sampled（p38）

**判定方法：看日志里的 exportable 标志位。**

```
2020-10-21 12:01:16.285  INFO [backend,0b6aaf642574edd3,0b6aaf642574edd3,true] 289589
--- [nio-9000-exec-1] Example              : Hello world!
```

> [!note] 四段式日志格式（核心考点）
> `[backend,0b6aaf642574edd3,0b6aaf642574edd3,true]`
> = `[应用名, traceId, spanId, **exportable**]`
> - **第 4 段布尔值为 `true`** → 该 span **正在被采样，应该会被上报**。
> - 若为 `false` → 不采样，不会上报（但 traceId 仍在日志里，见 4.4.2）。
>
> 对比 2.2.4 的三段式 `[backend,traceId,spanId]`：那里的日志**没有第 4 段**，说明当时**未打印 exportable 标志**；本例才是四段式。复习时注意两种形态都存在。

##### 5.4.2 Missing Dependency（p38）

> [!warning] 3.0.0 的破坏性变更（必背）
> - **直到 Sleuth 3.0.0 之前**：`spring-cloud-starter-zipkin` **同时包含** `spring-cloud-starter-sleuth` 和 `spring-cloud-sleuth-zipkin` 两个依赖。
> - **从 3.0.0 起**：**`spring-cloud-starter-zipkin` 被移除**，你必须把它改成 **`spring-cloud-sleuth-zipkin`**。

| 版本 | 该引什么 |
|---|---|
| < 3.0.0 | `spring-cloud-starter-zipkin`（一个顶俩） |
| ≥ 3.0.0 | **`spring-cloud-sleuth-zipkin`**（且需自行保留 `spring-cloud-starter-sleuth`） |

> [!tip] 迁移检查
> 老项目升级到 Sleuth 3.x 后"Zipkin 突然收不到 span"，第一嫌疑就是**依赖名没改**——`spring-cloud-starter-zipkin` 在 3.0.0 已不存在，若构建没报错多半是残留的旧版本缓存。

##### 5.4.3 Connection Misconfiguration（p38）

两个检查点：

1. **远程系统地址是否正确**（如 `spring.zipkin.baseUrl`）；
2. **如果走 broker，broker 连接是否配好**。

#### 5.5 How to Make RestTemplate, WebClient, etc. Work?（p38–p39）

> [!note] 根因二选一（原文）
> 观察到 tracing context 没有被传播，原因只有两个：
> 1. **我们没有对该库做埋点**；
> 2. **我们埋了点，但你把用法配错了**。

| 情况 | 处置 |
|---|---|
| 缺埋点能力 | 去**提 issue**，请求添加该埋点 |
| 配错了 | **确保你用来通信的 client 是 Spring bean** |

> [!warning] 头号坑（必背，原文加粗语义）
> **"If you create the client manually via the `new` operator the instrumentation will not work."**
> 用 `new` 手工创建的客户端，**埋点不会生效**。因为 Sleuth 是**通过 BeanPostProcessor / 自动配置对 bean 做包装**的，`new` 出来的对象不经过 Spring 容器。

✅ **能生效的写法**（`RestTemplate` 是 bean）：

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration(proxyBeanMethods = false)
class MyConfiguration {
    @Bean RestTemplate myRestTemplate() {
        return new RestTemplate();          // 由 Spring 容器创建 → 会被 Sleuth 包装
    }
}

@Service
class MyService {
    private final RestTemplate restTemplate;

    MyService(RestTemplate restTemplate) {  // 构造器注入容器里的 bean
        this.restTemplate = restTemplate;
    }

    String makeACall() {
        return this.restTemplate.getForObject("http://example.com", String.class);
    }
}
```

❌ **不生效的写法**（`new` 出来的）：

```java
@Service
class MyService {
    String makeACall() {
        // 这样不行，因为 RestTemplate 不是 bean
        return new RestTemplate().getForObject("http://example.com", String.class);
    }
}
```

> [!tip] 同类结论可推广
> 该规则对 **RestTemplate、**WebClient**、OpenFeign**、JMS / Kafka 的 `XXXTemplate` 等**一视同仁**：**必须交给 Spring 创建**。想手工建就只能用 Sleuth 的 `wrap()` / `TraceXXX` 包装类（见 6.11）。

#### 5.6 How to Add Headers to the HTTP Server Response?（p39–p40）

**做法：注册一个 filter，设置 server response。**

```java
import org.springframework.cloud.sleuth.Span;
import org.springframework.cloud.sleuth.Tracer;
import javax.servlet.Filter;
import org.springframework.web.server.WebFilter;

@Configuration(proxyBeanMethods = false)
class MyConfig {
        // 非响应式应用的 servlet Filter 示例
        @Bean
        Filter traceIdInResponseFilter(Tracer tracer) {
            return (request, response, chain) -> {
                Span currentSpan = tracer.currentSpan();       // 取当前 span
                if (currentSpan != null) {
                    HttpServletResponse resp = (HttpServletResponse) response;
                    // 把 trace id 放进名为 [mytraceid] 的响应头
                    resp.addHeader("mytraceid", currentSpan.context().traceId());
                }
                chain.doFilter(request, response);
            };
        }
        // 响应式应用的 WebFilter 示例
        @Bean
        WebFilter traceIdInResponseFilter(Tracer tracer) {
            return (exchange, chain) -> {
                Span currentSpan = tracer.currentSpan();
                if (currentSpan != null) {
                    // 把 trace id 放进名为 [mytraceid] 的响应头
                    exchange.getResponse().getHeaders().add("mytraceid",
                        currentSpan.context().traceId());
                }
                return chain.filter(exchange);
            };
        }
}
```

> [!warning] 前置条件（原文警告）
> **你的 span 必须被采样，parser 才会工作**。也就是说你必须**能把 span 导出到 Zipkin** 之类。

> [!warning] 原文代码问题（显式标注）
> 上面两个 `@Bean` 方法在**同一个 `@Configuration` 类里同名**（都叫 `traceIdInResponseFilter`），返回类型却不同（`Filter` / `WebFilter`）。
> 这**在 Java 里无法通过编译（同名同参不同返回类型）**，运行时也会因 bean 名冲突而失败。
> 原文意图应为：**二选一**——非响应式用 `Filter` 版，响应式用 `WebFilter` 版。**不要照抄成一个类里的两个 bean**。

> [!tip] 用途
> 把 traceId 回写给前端/网关，可实现"用户报障时直接给你一个 traceId"的排障闭环。

#### 5.7 How to Customize HTTP Client Spans?（p40–p41）

**做法**：

| 侧 | 要注册的 bean 类型 | bean 名 |
|---|---|---|
| 请求侧（request） | `HttpRequestParser` | **`HttpClientRequestParser.NAME`** |
| 响应侧（response） | `HttpResponseParser` | **`HttpClientResponseParser.NAME`** |

```java
@Configuration(proxyBeanMethods = false)
public static class ClientParserConfiguration {
   // 以 Feign 为例：定制客户端请求 span
   @Bean(name = HttpClientRequestParser.NAME)
   HttpRequestParser myHttpClientRequestParser() {
       return (request, context, span) -> {
           // Span customization
           span.name(request.method());              // 把 span 名改成 HTTP method
           span.tag("ClientRequest", "Tag");
           Object unwrap = request.unwrap();         // 取出底层原生请求对象
           if (unwrap instanceof feign.Request) {
               feign.Request req = (feign.Request) unwrap;
               // Span customization
               span.tag("ClientRequestFeign", req.httpMethod().name());
           }
       };
   }

   // 以 Feign 为例：定制客户端响应 span
   @Bean(name = HttpClientResponseParser.NAME)
   HttpResponseParser myHttpClientResponseParser() {
       return (response, context, span) -> {
           // Span customization
           span.tag("ClientResponse", "Tag");
           Object unwrap = response.unwrap();
           if (unwrap instanceof feign.Response) {
               feign.Response resp = (feign.Response) unwrap;
               // Span customization
               span.tag("ClientResponseFeign", String.valueOf(resp.status()));
           }
       };
   }
}
```

> [!warning] 原文笔误（显式标注）
> 5.7 正文原句为："Register a bean of **`HttpResponseParser`** type whose name is **`HttpClientRequestParser.NAME`**" —— 响应侧却用了**请求侧**的 `NAME`。
> 从下方代码示例可知**正确应为 `HttpClientResponseParser.NAME`**（代码里确实写的是 `HttpClientResponseParser.NAME`）。
> 这是**正文与代码不一致**，以**代码为准**。

> [!note] `unwrap()` 的价值（难点）
> `request.unwrap()` / `response.unwrap()` 能拿到**底层真实对象**（`feign.Request` / `HttpServletRequest` / `feign.Response` / `HttpServletResponse`）。
> 这是**突破 Sleuth 抽象层、按具体客户端类型做差异化定制**的关键手段——同一套 parser 可以兼容 Feign 和原生 Servlet。

#### 5.8 How to Customize HTTP Server Spans?（p41–p42）

| 侧 | bean 类型 | bean 名 |
|---|---|---|
| 请求侧 | `HttpRequestParser` | **`HttpServerRequestParser.NAME`** |
| 响应侧 | `HttpResponseParser` | **`HttpServerResponseParser.NAME`** |

```java
@Configuration(proxyBeanMethods = false)
public static class ServerParserConfiguration {
   @Bean(name = HttpServerRequestParser.NAME)
   HttpRequestParser myHttpRequestParser() {
       return (request, context, span) -> {
           // Span customization
           span.tag("ServerRequest", "Tag");
           Object unwrap = request.unwrap();
           if (unwrap instanceof HttpServletRequest) {
               HttpServletRequest req = (HttpServletRequest) unwrap;
               // Span customization
               span.tag("ServerRequestServlet", req.getMethod());
           }
       };
   }

   @Bean(name = HttpServerResponseParser.NAME)
   HttpResponseParser myHttpResponseParser() {
       return (response, context, span) -> {
           // Span customization
           span.tag("ServerResponse", "Tag");
           Object unwrap = response.unwrap();
           if (unwrap instanceof HttpServletResponse) {
               HttpServletResponse resp = (HttpServletResponse) unwrap;
               // Span customization
               span.tag("ServerResponseServlet", String.valueOf(resp.getStatus()));
           }
       };
   }

   // 顺带把 traceId 写进响应头（与 5.6 相同）
   @Bean
   Filter traceIdInResponseFilter(Tracer tracer) {
       return (request, response, chain) -> {
           Span currentSpan = tracer.currentSpan();
           if (currentSpan != null) {
               HttpServletResponse resp = (HttpServletResponse) response;
               resp.addHeader("mytraceid", currentSpan.context().traceId());
           }
           chain.doFilter(request, response);
       };
   }
}
```

> [!warning] 同样有采样前置条件（p43 原文重申）
> **span 必须被采样，parser 才工作**；即必须能导出到 Zipkin。

> [!note] Client vs Server Parser 命名对照（速记）

| | Client 侧 | Server 侧 |
|---|---|---|
| Request | `HttpClientRequestParser.NAME` | `HttpServerRequestParser.NAME` |
| Response | `HttpClientResponseParser.NAME` | `HttpServerResponseParser.NAME` |

#### 5.9 How to See the Application Name in Logs?（p43）

> [!note] 答案
> 前提：**你没有改过默认日志格式**。
> 做法：**把 `spring.application.name` 配在 `bootstrap.yml`，而不是 `application.yml`。**

> [!tip] 新版本变化（原文旁注）
> 有了**新的 Spring Cloud configuration bootstrap** 之后，**这应该不再需要了**，因为**不再有 Bootstrap Context**。

> [!warning] 与 4.6.1 的呼应
> 4.6.1 也强调了同一件事：用了自定义 `logback-spring.xml`，就必须把 `spring.application.name` 放 **bootstrap** 里，否则 logback 读不到。二者是**同一个根因**：日志初始化早于 `application.yml` 的加载。

#### 5.10 How to Change The Context Propagation Mechanism?（p43–p44）

| 场景 | 做法 |
|---|---|
| 用内置默认 | 设 **`spring.sleuth.propagation.type`**，值**可以是 list**（配多个就传播多套 tracing header） |
| Brave 支持的取值 | **AWS、B3、W3C** |
| 自定义传播 | 把 `spring.sleuth.propagation.type` 设为 **`CUSTOM`**，并**实现自己的 bean（Brave 的 `Propagation.Factory`）** |

**自定义 Propagation 完整示例（原文）**

```java
@Component
class CustomPropagator extends Propagation.Factory implements Propagation<String>
{
    // ① 声明要用的 header key
    @Override
    public List<String> keys() {
        return Arrays.asList("myCustomTraceId", "myCustomSpanId");
    }

    // ② 注入：把 traceContext 写进请求（发出去）
    @Override
    public <R> TraceContext.Injector<R> injector(Setter<R, String> setter) {
        return (traceContext, request) -> {
            setter.put(request, "myCustomTraceId", traceContext.traceIdString());
            setter.put(request, "myCustomSpanId", traceContext.spanIdString());
        };
    }

    // ③ 提取：从请求里读出上下文（收进来）
    @Override
    public <R> TraceContext.Extractor<R> extractor(Getter<R, String> getter) {
        return request ->
            TraceContextOrSamplingFlags.create(TraceContext.newBuilder()
                .traceId(HexCodec.lowerHexToUnsignedLong(getter.get(request, "myCustomTraceId")))
                .spanId(HexCodec.lowerHexToUnsignedLong(getter.get(request, "myCustomSpanId")))
                .build());
    }

    // ④ 工厂方法：返回自己
    @Override
    public Propagation<String> get() {
        return this;
    }
}
```

> [!note] 实现 `Propagation.Factory` 的四要素（拆解）

| 方法 | 职责 | 方向 |
|---|---|---|
| `keys()` | 声明参与传播的 header 名 | — |
| `injector(Setter)` | 用 `setter.put(...)` 把 ID 写进载体 | **出站** |
| `extractor(Getter)` | 用 `getter.get(...)` 从载体读 ID | **入站** |
| `get()` | 返回 `Propagation` 实例（`Factory` 接口要求） | — |

> [!warning] 关键细节
> 转换用了 **`HexCodec.lowerHexToUnsignedLong(...)`** —— 再次印证 4.1 的结论：**ID 在线上是小写 hex 字符串，内存里是 unsigned long**。自定义传播时**必须保持这个编码约定**，否则跨服务解析失败。

> [!question] 自测
> 1. 想同时传播 B3 和 W3C 两套 header，怎么配？
> 2. 自定义传播时，`spring.sleuth.propagation.type` 要设成什么值？
> 3. `injector` 和 `extractor` 分别对应出站还是入站？

#### 5.11 How to Implement My Own Tracer?（p44）

> [!note] 答案要点
> - **Spring Cloud Sleuth API 包含所有需要由 tracer 实现的接口**；
> - 项目自带 **OpenZipkin Brave** 实现；
> - 想知道两个 tracer 是如何桥接到 Sleuth API 的，看 **`org.springframework.cloud.sleuth.brave.bridge`** 模块。

> [!tip] 实践含义
> 想接自研 tracer（如内部 APM），**实现 Sleuth `api` 模块里的接口**（`Tracer` / `Span` / `BaggageManager` 等），并**仿照 `brave.bridge` 写一个 bridge 模块**即可。此时不需要动任何埋点代码——这正是 Sleuth "API 与实现分离"的收益（呼应 3.3 的理由 ①）。

---

## 篇五 · 自定义与组件集成（第 6 章，p44–92）

> [!abstract] 本篇主线
> 第 6 章是**按技术组件组织的开关与用法手册**，共 30 个组件（6.1–6.30）+ 一张配置总表（p67–76）+ 39 类内置 Span 字典（6.31）。
> 每一节的写法都遵循同一模板，务必形成肌肉记忆：
> **① 该能力是否"所有 tracer 实现可用"还是"仅 Brave 可用" → ② 默认做了什么 → ③ 用哪个 `spring.sleuth.xxx.enabled=false` 关掉 → ④ 有没有"必须是 bean"或"必须手写包装"的额外约束。**

### 6. Spring Cloud Sleuth customization（p44）

本章描述如何定制 Sleuth 的各个部分。**span / tag / event 清单见附录**（= 6.31）。

> [!note] "适用范围"标注的含义（贯穿全章）
> 每节开头都有 "This feature is available for **all tracer implementations**" 或 "…for **Brave tracer implementation**"。
> 前者 = 与 tracer 无关（纯 Sleuth API 层）；后者 = **依赖 Brave 特有类**，换成自研 tracer 时**该集成会失效**。下表是全章汇总。

#### 6.1 Apache Kafka（p45）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 做法 | **装饰（decorate）Kafka 客户端**（`KafkaProducer` 和 `KafkaConsumer`），为**每个被生产或被消费的事件创建一个 span** |
| 关闭 | `spring.sleuth.kafka.enabled=false` |

> [!warning] 必须是 bean，且注入类型要"退一层"（原文重点）
> **你必须把 Producer 或 Consumer 注册为 bean**，Sleuth 的自动配置才能装饰它们。
> 而且注入时，**期望的类型必须是 `Producer` 或 `Consumer`，而**不能**是 `KafkaProducer` 之类具体实现类型**——否则拿到的不是被装饰过的代理。

**Reactor 支持**

- 对 **project reactor**，Sleuth 为每个声明的 **`KafkaReceiver<K,V>`** bean 装饰成 **`TracingKafkaReceiver<K,V>`**。
- 效果：**为收到的每个元素创建独立的 publisher，并传播其自身的 tracing context**。
- 与 reactor 埋点配合使用时，**你可以访问到 span 的 context**。
- **如果没有父 context，它会创建一个带全新 trace-id 的子 span。**

```java
@Bean
KafkaReceiver<K, V> reactiveKafkaReceiver(ReceiverOptions<K,V> options) {
    return KafkaReceiver.create(options);
}
```

```java
@Bean
DisposableBean exampleRunningConsumer(KafkaReceiver<String, String> receiver){
    reactor.core.Disposable disposable = receiver.receive()
        // 如需读取 context，可用 deferContextual
        .flatMap(record -> Mono.deferContextual(context -> Mono.just(record)))
        .doOnNext(record -> log.info("I will be coorelated to the child span created with parent context from kafka record"))
        .subscribe(record -> record.receiverOffset().acknowledge());
    return disposable::dispose;
}
```

> [!note] 结论
> Reactor + Kafka 场景下，**每条 record 都会有一个从 kafka record 的父 context 派生的子 span**；日志（`doOnNext` 里）**会自动与该子 span 关联**。

#### 6.2 Asynchronous Communication（p45）

##### 6.2.1 `@Async` Annotated methods（p45–p46）

**适用范围**：所有 tracer 实现。

- Sleuth **埋点 async 相关组件**，使 tracing 信息**在线程之间传递**。
- 关闭：`spring.sleuth.async.enabled=false`。

**`@Async` 方法上，Sleuth 自动修改"已存在的 Span"**，规则如下：

| 情况 | Span 名 |
|---|---|
| 方法标了 `@SpanName` | 取**注解的值** |
| 方法没标 `@SpanName` | 取**被注解方法的方法名** |

- 无论哪种，**该 span 都会被加上"方法的类名"和"方法名"两个 tag**。

> [!warning] 关键陷阱：是"修改"不是"新建"
> 原文明确 "**we automatically modify the existing Span**"。
> 因此：如果你想**保留原 span 的名字**（例如由"接收 HTTP 请求"创建的服务端 span 名），就必须：
> - 用 **`@NewSpan`** 包住这个 `@Async` 方法，**或**
> - **手工创建一个新 span**。
>
> 否则 `@Async` 方法的名字会**覆盖掉**入口 span 的名字——这是"Zipkin 里 span 名看起来不对"的常见原因。

##### 6.2.2 `@Scheduled` Annotated Methods（p46）

**适用范围**：所有 tracer 实现。

- Sleuth **埋点定时任务执行**，让 tracing 信息在线程间传递。
- 关闭：`spring.sleuth.scheduled.enabled=false`。

**`@Scheduled` 方法上，Sleuth 自动创建一个新 span**，特征：

| 特征 | 值 |
|---|---|
| Span 名 | **被注解方法的方法名** |
| Tag | **方法的类名** + **方法名** |

跳过某些 `@Scheduled` 类的 span 创建：

```properties
# 用正则匹配 @Scheduled 标注类的全限定名（fully qualified name）
spring.sleuth.scheduled.skipPattern=com\.example\.MyScheduledClass
```

> [!note] 与 3.2 的呼应
> 3.2 节说"标了 `@Scheduled` 的方法返回**类的 simple name**"，本节说"span 名是**被注解方法的方法名**"。
> 二者表述**不一致**（一个说类名、一个说方法名）。此处**显式标注为原文矛盾**，实战以**实际输出为准**（建议直接看 Zipkin 里的 span 名确认）；`@Scheduled` 场景更常见的是**方法名**。

##### 6.2.3 Executor, ExecutorService, and ScheduledExecutorService（p46–p47）

**适用范围**：所有 tracer 实现。

**Sleuth 提供的三个包装实现**

| 包装类 | 对应原始类型 |
|---|---|
| **`LazyTraceExecutor`** | `Executor` |
| **`TraceableExecutorService`** | `ExecutorService` |
| **`TraceableScheduledExecutorService`** | `ScheduledExecutorService` |

> [!note] 行为
> 这些实现**在每次提交（submitted）、调用（invoked）或调度（scheduled）新任务时创建 span**。

**与 `CompletableFuture` 配合**（原文示例）

```java
CompletableFuture<Long> completableFuture = CompletableFuture.supplyAsync(() -> {
    // perform some logic
    return 1_000_000L;
}, new TraceableExecutorService(beanFactory, executorService,
        // 'calculateTax' 显式给 span 命名 —— 这个参数是可选的
        "calculateTax"));
```

> [!warning] `parallelStream()` 不支持（原文明确）
> **Sleuth 开箱不支持 `parallelStream()`**。
> 想让 tracing 信息穿过 stream，必须**改用上面 `supplyAsync(…)` 的写法**（传入 trace 版的 Executor）。

**排除某些 Executor bean**

```properties
# 提供 bean 名列表，这些实现 Executor 接口的 bean 将不参与 span 创建
spring.sleuth.async.ignored-beans=myExecutor,anotherExecutor
```

关闭整个能力：`spring.sleuth.async.enabled=false`。

**Customization of Executors**（6.2.3 下无编号小节，p47）

```java
@Configuration(proxyBeanMethods = false)
@EnableAutoConfiguration
@EnableAsync
// 加上 infrastructure 角色，确保该 bean 会被自动代理
@Role(BeanDefinition.ROLE_INFRASTRUCTURE)
public static class CustomExecutorConfig extends AsyncConfigurerSupport {
    @Autowired
    BeanFactory beanFactory;

    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        // CUSTOMIZE HERE
        executor.setCorePoolSize(7);
        executor.setMaxPoolSize(42);
        executor.setQueueCapacity(11);
        executor.setThreadNamePrefix("MyExecutor-");
        // DON'T FORGET TO INITIALIZE（别忘了初始化）
        executor.initialize();
        return new LazyTraceExecutor(this.beanFactory, executor);
    }
}
```

> [!tip] 两个易遗漏点
> 1. **`@Role(BeanDefinition.ROLE_INFRASTRUCTURE)`** 必须加在 `@Configuration` 类上，**否则你的配置不会被后置处理（post processed）**。
> 2. `executor.initialize()` **必须手动调用**（自定义 `ThreadPoolTaskExecutor` 时）。

#### 6.3 HTTP Client Integration（p47–p52）

**总开关**：`spring.sleuth.web.client.enabled=false` 可关闭本节全部功能。

##### 6.3.1 Synchronous Rest Template（p48）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 做法 | **注入一个 `RestTemplate` interceptor**，确保 tracing 信息被传给请求 |
| Span 行为 | **每次调用创建一个新 Span，收到响应时关闭** |
| 关闭 | `spring.sleuth.web.client.enabled=false` |

> [!warning] 必须注册为 bean（原文加重）
> **必须把 `RestTemplate` 注册成 bean，interceptor 才会被注入。用 `new` 创建的 `RestTemplate` 实例，埋点不生效。**
> （这与 5.5 的结论完全一致。）

##### 6.3.2 Asynchronous Rest Template（p48–p49）

**适用范围**：所有 tracer 实现。

> [!warning] 2.0.0 的变更
> **从 Sleuth 2.0.0 起，我们不再注册 `AsyncRestTemplate` 类型的 bean。**
> **由你自己创建这个 bean，然后我们才对它做埋点。**

**三个细粒度开关**

| 属性 | 作用 |
|---|---|
| `spring.sleuth.web.async.client.enabled=false` | 关闭 AsyncRestTemplate 相关功能 |
| `spring.sleuth.web.async.client.factory.enabled=false` | 禁用默认的 **`TraceAsyncClientHttpRequestFactoryWrapper`** 的创建 |
| `spring.sleuth.web.async.client.template.enabled=false` | **根本不想创建 `AsyncRestClient`** |

**Multiple Asynchronous Rest Templates**（无编号小节，p48–p49）

```java
@Configuration(proxyBeanMethods = false)
public static class TestConfig {
    @Bean(name = "customAsyncRestTemplate")
    public AsyncRestTemplate traceAsyncRestTemplate() {
        return new AsyncRestTemplate(asyncClientFactory(), clientHttpRequestFactory());
    }

    private ClientHttpRequestFactory clientHttpRequestFactory() {
        ClientHttpRequestFactory clientHttpRequestFactory = new CustomClientHttpRequestFactory();
        // CUSTOMIZE HERE
        return clientHttpRequestFactory;
    }

    private AsyncClientHttpRequestFactory asyncClientFactory() {
        AsyncClientHttpRequestFactory factory = new CustomAsyncClientHttpRequestFactory();
        // CUSTOMIZE HERE
        return factory;
    }
}
```

**Troubleshooting Async Configuration Issues**（无编号小节，p49–p50）

> [!warning] 原理与症状（重点难点）
> Sleuth 用 **Bean Post Processor（BPP）** 修改 executor，因此**你提供的 `Executor` 类型会被改掉，返回类型变成该 executor 的 trace 版本**。
> 这可能抛出如下异常：

```
12:12:49.606 [main] DEBUG
org.springframework.context.annotation.AnnotationConfigApplicationContext - Closing
org.springframework.context.annotation.AnnotationConfigApplicationContext@2401f4c3,
started on Wed Jan 19 12:12:49 GMT 2022
Exception in thread "main"
org.springframework.beans.factory.BeanNotOfRequiredTypeException: Bean named
'exampleConfigurer' is expected to be of type
'com.example.demo.Gh29151Application$Example' but was actually of type
'org.springframework.cloud.sleuth.instrument.async.LazyTraceAsyncCustomizer'
```

> [!note] 根因
> 看到的实际类型是 **`org.springframework.cloud.sleuth.instrument.async.LazyTraceAsyncCustomizer`** —— 即 **Sleuth 的 BPP 把你的 bean 换成了它的 trace 代理**，而调用方按原类型注入，于是抛 `BeanNotOfRequiredTypeException`。

**解法（两步）**

1. **关闭 sleuth async**；
2. **自己用 trace 版本手工包装 executor**。

```properties
spring.sleuth.async.enabled=false
```

```java
@Configuration
@EnableAsync
public class AsyncConfiguration implements AsyncConfigurer {
    private final BeanFactory beanFactory;

    public AsyncConfiguration(BeanFactory beanFactory) {
        this.beanFactory = beanFactory;
    }

    @Override
    @Bean("AsyncTaskExecutor")
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.initialize();
        return new LazyTraceThreadPoolTaskExecutor(beanFactory, executor);
    }
}
```

> [!tip] 排障口诀
> 启动报 `BeanNotOfRequiredTypeException` 且实际类型带 **`LazyTrace...` / `Traceable...`** 前缀 → **一定是 Sleuth 的 BPP 改了 bean 类型** → 走上面两步（关自动 + 手工包装）。

###### WebClient（6.3 下无编号小节，p49–p50）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 做法 | 注入一个 **`ExchangeFilterFunction`** 实现，**创建 span**，并通过 **on-success / on-error 回调**负责关闭客户端 span |
| 关闭 | `spring.sleuth.web.client.enabled=false` |

> [!warning] 必须是 bean
> **必须把 `WebClient` 注册成 bean，埋点才会生效；用 `new` 创建的不生效。**

###### Logbook with WebClient（6.3 下无编号小节，p50–p51）

想让 **Logbook**（`org.zalando:logbook-spring-boot-webflux-autoconfigure`）与 WebClient 一起工作，需要如下配置：

```java
@Configuration
@Import(LogbookWebFluxAutoConfiguration.class)
public class LogbookConfiguration {
    @Bean
    public LogstashLogbackSink logbackSink(final HttpLogFormatter formatter) {
        return new LogstashLogbackSink(formatter);
    }

    @Bean
    public CorrelationId correlationId(final Tracer tracer) {
        return request -> requireNonNull(requireNonNull(tracer.currentSpan())).context().traceId();
    }

    @Bean
    ReactorNettyHttpTracing reactorNettyHttpTracing(final HttpTracing httpTracing) {
        return ReactorNettyHttpTracing.create(httpTracing);
    }

    @Bean
    NettyServerCustomizer nettyServerCustomizer(final Logbook logbook,
            final ReactorNettyHttpTracing reactorNettyHttpTracing) {
        return server -> reactorNettyHttpTracing.decorateHttpServer(
                server.doOnConnection(conn -> conn.addHandlerFirst(new LogbookServerHandler(logbook))));
    }

    @Bean
    WebClient webClient(final Logbook logbook, final ReactorNettyHttpTracing reactorNettyHttpTracing) {
        return WebClient.builder()
                .clientConnector(new ReactorClientHttpConnector(reactorNettyHttpTracing.decorateHttpClient(HttpClient
                        .create().doOnConnected(conn -> conn.addHandlerLast(new LogbookClientHandler(logbook))))))
                .build();
    }
}
```

> [!note] 关键手法
> 用 **`ReactorNettyHttpTracing.decorateHttpClient(...)` / `decorateHttpServer(...)`** 包装 Netty 的 client/server，从而把 **HTTP 日志（Logbook）与 tracing 放在同一条 pipeline** 上；`CorrelationId` 从 **`tracer.currentSpan().context().traceId()`** 取值，使 Logbook 的日志也带上 traceId。

###### Traverson（6.3 下无编号小节，p51–p52）

**适用范围**：所有 tracer 实现。

> [!note] 做法
> 用 Traverson 库时，**把 `RestTemplate` 作为 bean 注入到你的 Traverson 对象里**。
> 因为 **`RestTemplate` 已经被 interceptor 装饰过了**，你就能获得完整的客户端追踪支持。

```java
@Autowired RestTemplate restTemplate;

Traverson traverson = new Traverson(URI.create("https://some/address"),
   MediaType.APPLICATION_JSON,
   MediaType.APPLICATION_JSON_UTF8).setRestOperations(restTemplate);
// use Traverson
```

###### Apache HttpClientBuilder and HttpAsyncClientBuilder（6.3 下无编号小节，p52）

**适用范围**：**仅 Brave** tracer 实现。

- 埋点 **`HttpClientBuilder`** 和 **`HttpAsyncClientBuilder`**，使 tracing context 被注入到发出的请求里。
- 关闭：`spring.sleuth.web.client.enabled=false`。

###### Netty HttpClient（6.3 下无编号小节，p52）

**适用范围**：所有 tracer 实现。

- 埋点 **Netty 的 `HttpClient`**。
- 关闭：`spring.sleuth.web.client.enabled=false`。

> [!warning] 必须是 bean
> **必须把 `HttpClient` 注册为 bean；`new` 出来的不生效。**

###### UserInfoRestTemplateCustomizer（6.3 下无编号小节，p52）

**适用范围**：所有 tracer 实现。

- 埋点 **Spring Security 的 `UserInfoRestTemplateCustomizer`**。
- 关闭：`spring.sleuth.web.client.enabled=false`。

> [!note] 6.3 全节速查表

| 客户端 | 适用范围 | 关闭属性 | 必须是 bean |
|---|---|---|---|
| 同步 `RestTemplate` | 全部 | `spring.sleuth.web.client.enabled` | ✅ |
| `AsyncRestTemplate` | 全部 | `spring.sleuth.web.async.client.enabled` | ✅（且需自建 bean） |
| `WebClient` | 全部 | `spring.sleuth.web.client.enabled` | ✅ |
| Traverson | 全部 | （借 RestTemplate） | ✅ |
| Apache `HttpClientBuilder` / `HttpAsyncClientBuilder` | **仅 Brave** | `spring.sleuth.web.client.enabled` | — |
| Netty `HttpClient` | 全部 | `spring.sleuth.web.client.enabled` | ✅ |
| `UserInfoRestTemplateCustomizer` | 全部 | `spring.sleuth.web.client.enabled` | — |

#### 6.4 HTTP Server Integration（p52–p54）

**总开关**：`spring.sleuth.web.enabled=false` 可关闭本节全部功能。

##### 6.4.1 HTTP Filter（p52–p53）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 做法 | 通过 **`TracingFilter`**，**所有被采样的 incoming request 都会创建一个 Span** |
| 跳过 URI | `spring.sleuth.web.skipPattern` |
| 追加跳过 | `spring.sleuth.web.additionalSkipPattern`（**复用 Sleuth 默认 skip patterns 并追加自己的**） |
| Actuator 自动跳过 | **默认所有 Spring Boot actuator 端点都被自动加入 skip pattern**；要禁用该行为设 `spring.sleuth.web.ignore-auto-configured-skip-patterns=true` |
| Filter 顺序 | `spring.sleuth.web.filter-order` |
| 关闭异常日志 filter | `spring.sleuth.web.exception-throwing-filter-enabled` |

> [!note] `ManagementServerProperties` 的影响
> 如果 classpath 上有 `ManagementServerProperties`，**它的 `contextPath` 值会被追加到你提供的 skip pattern 上**。

> [!tip] 实践建议
> 想加自己的跳过规则，用 **`additionalSkipPattern`**（追加），**不要**直接覆盖 `skipPattern`（会丢掉默认规则，导致 actuator 端点刷爆 Zipkin）。

##### 6.4.2 Async Servlet support（p53）

**适用范围**：所有 tracer 实现。

> [!note] 行为
> 如果你的 controller 返回 **`Callable`** 或 **`WebAsyncTask`**，Spring Cloud Sleuth **继续（continue）已有 span，而不是创建新 span**。

> [!warning] 注意语义
> 这里是 **continue**（沿用原 spanId），与 6.2.1 `@Async` 的 **modify existing span** 又略有不同：`Callable`/`WebAsyncTask` 场景**不改名**，而 `@Async` 会**改名**。

##### 6.4.3 WebFlux support（p53）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 做法 | 通过 **`TraceWebFilter`**，所有被采样的 incoming request 创建 Span |
| **Span 命名** | **`http:` + 请求路径**。例：请求 `/this/that` → span 名 **`http:/this/that`** |
| 跳过 URI | `spring.sleuth.web.skipPattern` |
| 追加跳过 | `spring.sleuth.web.additionalSkipPattern` |
| Filter 顺序 | `spring.sleuth.web.filter-order` |

> [!tip] 性能建议（原文）
> 为在**性能与上下文传播**上取得最佳效果，建议把 **`spring.sleuth.reactor.instrumentation-type` 设为 `MANUAL`**，然后用 **`WebFluxSleuthOperators.withSpanInScope`** 手动在 span 作用域内执行代码：

```java
@GetMapping("/simpleManual")
public Mono<String> simpleManual() {
    return Mono.just("hello").map(String::toUpperCase).doOnEach(WebFluxSleuthOperators
            .withSpanInScope(SignalType.ON_NEXT, signal -> log.info("Hello from simple [{}]", signal.get())));
}
```

##### 6.4.4 Reactor Netty HttpServer（p53–p54）

想在 **Reactor Netty** 上让 **access logs 也被埋点**，需要加依赖 **`io.projectreactor.netty:reactor-netty-http-brave`**（**仅对 Brave Tracer 有效**）并加如下配置：

```java
import brave.http.HttpTracing;
import reactor.netty.http.brave.ReactorNettyHttpTracing;

@Configuration(proxyBeanMethods = false)
class TraceNettyConfig {
    @Bean
    NettyServerCustomizer traceNettyServerCustomizer(ObjectProvider<HttpTracing> tracing) {
        return server -> ReactorNettyHttpTracing.create(tracing.getObject()).decorateHttpServer(server);
    }
}
```

#### 6.5 Messaging（p54–p58）

**总开关**：`spring.sleuth.messaging.enabled=false` 可关闭本节全部功能。

##### 6.5.1 Spring Integration（p54–p55）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 做法 | 与 Spring Integration 集成，**为 publish 和 subscribe 事件创建 span** |
| 关闭 | `spring.sleuth.integration.enabled=false` |
| 白名单 | `spring.sleuth.integration.patterns` —— 显式指定要参与追踪的 channel 名 |
| 默认值 | **除 `hystrixStreamOutput` channel 外，所有 channel 都被包含** |

> [!warning] 重要坑（原文重点）
> **用 Executor 构建 Spring Integration 的 `IntegrationFlow` 时，必须使用 Executor 的"未追踪版本"（untraced version）**。
> 用 **`TraceableExecutorService`** 装饰 Spring Integration 的 Executor Channel 会**导致 span 被不正确地关闭（improperly closed）**。

**自定义 tracing context 如何从 message header 读写**：注册以下类型的 bean 即可

| bean 类型 | 用途 |
|---|---|
| `Propagator.Setter<MessageHeaderAccessor>` | **写** header 到 message |
| `Propagator.Getter<MessageHeaderAccessor>` | **读** header 从 message |

**Spring Integration Customization → Customizing messaging spans**（6.5.1 下无编号小节，p54–p55）

想改默认 span 名和 tag：注册 **`MessageSpanCustomizer`** 类型的 bean；也可以**继承 `DefaultMessageSpanCustomizer`** 来扩展已有行为：

```java
@Component
  class MyMessageSpanCustomizer extends DefaultMessageSpanCustomizer {
     @Override
     public Span customizeHandle(Span spanCustomizer,
             Message<?> message, MessageChannel messageChannel) {
         return super.customizeHandle(spanCustomizer, message, messageChannel)
                 .name("changedHandle")
                 .tag("handleKey", "handleValue")
                 .tag("channelName", channelName(messageChannel));
     }

     @Override
     public Span.Builder customizeSend(Span.Builder builder,
             Message<?> message, MessageChannel messageChannel) {
         return super.customizeSend(builder, message, messageChannel)
                 .name("changedSend")
                 .tag("sendKey", "sendValue")
                 .tag("channelName", channelName(messageChannel));
     }
 }
```

##### 6.5.2 Spring Cloud Function and Spring Cloud Stream（p55–p57）

**适用范围**：所有 tracer 实现。

> [!note] 关键约束（必背）
> Sleuth 能埋点 Spring Cloud Function。**由于 Spring Cloud Stream 使用 Spring Cloud Function，你会自动获得消息埋点。**
> 实现方式是：提供 **`Function` / `Consumer` / `Supplier`，且参数是 `Message`**，例如：
> **`Function<Message<String>, Message<Integer>>`**
> **如果类型不是 `Message`，埋点不会发生。**

**响应式 `Consumer<Flux<Message<?>>>` 必须手工收尾**（原文示例）：

```java
@Bean
   Consumer<Flux<Message<String>>> channel(Tracer tracer) {
       // 响应式 consumer 记得最后要调用 "subscribe()"，
       // 否则会报 "Dispatcher has no subscribers" 错误
       return i -> i
                   .doOnNext(s -> log.info("HELLO"))
                   // 你必须自己结束 span 并清理 tracing context，如下；
                   // 否则会丢失包裹函数执行的那个 span。
                   .doOnNext(s -> {
                       tracer.currentSpan().end();
                       tracer.withSpan(null);
                   })
                   .subscribe();
   }
```

> [!warning] 两个硬性注意
> 1. **响应式 consumer 必须调用 `.subscribe()`**，否则报 **"Dispatcher has no subscribers"**。
> 2. **必须自己 `end()` span 并 `withSpan(null)` 清空 context**，否则**丢掉包裹函数执行的那层 span**。

> [!note] Supplier 的例外
> 要让 Sleuth 支持任何 **`Supplier`**（如 `Supplier<Flux<Message<String>>>`），必须**回退到基于 Spring Integration 的埋点**：设 **`spring.sleuth.integration.enabled=true`**。

关闭 Spring Cloud Stream 集成：**`spring.sleuth.function.enabled=false`**。

**完全掌控响应式消息场景下的 span 生命周期**：关闭 Spring Cloud Stream 集成，并改用 **`MessagingSleuthOperators`** 工具类——它能操作 input/output message，以**延续 tracing context**并在 tracing context 内执行自定义代码。

```java
class SimpleReactiveManualFunction implements Function<Flux<Message<String>>, Flux<Message<String>>> {
    private static final Logger log = LoggerFactory.getLogger(SimpleReactiveFunction.class);
    private final BeanFactory beanFactory;

    SimpleReactiveManualFunction(BeanFactory beanFactory) {
        this.beanFactory = beanFactory;
    }

    @Override
    public Flux<Message<String>> apply(Flux<Message<String>> input) {
        return input.map(message -> (MessagingSleuthOperators.asFunction(this.beanFactory, message))
                .andThen(msg -> MessagingSleuthOperators.withSpanInScope(this.beanFactory, msg, stringMessage -> {
                    log.info("Hello from simple manual [{}]", stringMessage.getPayload());
                    return stringMessage;
                })).andThen(msg -> MessagingSleuthOperators.afterMessageHandled(this.beanFactory, msg, null))
                .andThen(msg -> MessageBuilder.createMessage(msg.getPayload().toUpperCase(), msg.getHeaders()))
                .andThen(msg -> MessagingSleuthOperators.handleOutputMessage(this.beanFactory, msg)).apply(message));
    }
}
```

> [!note] `MessagingSleuthOperators` 四个方法的作用链
> `asFunction`（从 message 建立上下文函数）→ `withSpanInScope`（在 span 作用域内执行业务）→ `afterMessageHandled`（消息处理完成）→ `handleOutputMessage`（处理输出消息）。
> 记住这个类，它是 **MANUAL 模式下手动传播消息链路上下文**的标准工具。

##### 6.5.3 Spring RabbitMq（p57）

**适用范围**：**仅 Brave** tracer 实现。

- 埋点 **`RabbitTemplate`**，使 tracing header 被注入 message。
- 关闭：`spring.sleuth.messaging.rabbit.enabled=false`。

##### 6.5.4 Spring Kafka（p57）

**适用范围**：**仅 Brave** tracer 实现。

- 埋点 Spring Kafka 的 **`ProducerFactory`** 和 **`ConsumerFactory`**，使 tracing header 被注入到它们创建出来的 Producer 和 Consumer。
- 关闭：`spring.sleuth.messaging.kafka.enabled=false`。

##### 6.5.5 Spring Kafka Streams（p58）

**适用范围**：**仅 Brave** tracer 实现。

- 埋点 KafkaStreams 的 **`KafkaClientSupplier`**，使 tracing header 注入 Producer 和 Consumer。
- **`KafkaStreamsTracing` bean** 允许通过额外的 **`TransformerSupplier`** 和 **`ProcessorSupplier`** 方法做进一步埋点。
- 关闭：`spring.sleuth.messaging.kafka.streams.enabled=false`。

##### 6.5.6 Spring JMS（p58）

**适用范围**：**仅 Brave** tracer 实现。

- 埋点 **`JmsTemplate`**，使 tracing header 注入 message。
- 消费端**支持 `@JmsListener` 标注的方法**。
- 关闭：`spring.sleuth.messaging.jms.enabled=false`。

> [!warning] JMS 的能力缺口（原文明确）
> **We don't support baggage propagation for JMS** —— **JMS 不支持 baggage 传播**。
> 即：baggage 在 JMS 链路上**不会自动传递**，需要另想办法（如手工塞进消息体或 header）。

#### 6.6 OpenFeign（p58）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 默认行为 | Sleuth 通过 **`TraceFeignClientAutoConfiguration`** 提供与 Feign 的集成 |
| 全关 | `spring.sleuth.feign.enabled=false`（**关掉后没有任何 Feign 相关埋点**） |
| 只关 BPP | `spring.sleuth.feign.processor.enabled=false` |

> [!note] 两个开关的区别（易混）
> - `spring.sleuth.feign.enabled=false` → **Feign 埋点全部消失**。
> - `spring.sleuth.feign.processor.enabled=false` → **只关掉 `FeignBeanPostProcessor`**：
>   - **你自定义的 Feign 组件不再被埋点**；
>   - **但所有默认埋点仍然存在**。

#### 6.7 OpenTracing（p58）

**适用范围**：所有 tracer 实现。

- **Spring Cloud Sleuth 与 [[OpenTracing]] 兼容**。
- **如果 classpath 上有 OpenTracing，我们会自动注册 OpenTracing 的 `Tracer` bean**。
- 关闭：`spring.sleuth.opentracing.enabled=false`。

> [!note] 与 4.4.6 的关系
> 4.4.6 讲的是**加 `io.opentracing.brave:brave-opentracing` bridge 后自动装配**；本节是**更宽泛的"classpath 上有 OpenTracing 就自动注册 `Tracer` bean"**。二者配合：加 bridge → 有 OT API → 自动注册 bean。

#### 6.8 Quartz（p58）

**适用范围**：所有 tracer 实现。

- 做法：**给 Quartz Scheduler 添加 Job/Trigger listeners** 来埋点 quartz jobs。
- 关闭：`spring.sleuth.quartz.enabled=false`。

#### 6.9 Reactor（p59）

**适用范围**：所有 tracer 实现。

**通过 `spring.sleuth.reactor.instrumentation-type` 设置四种模式**

| 模式 | 行为 | 性能影响 |
|---|---|---|
| **`DECORATE_QUEUES`** | 借助 **Reactor 3.4.3** 的新**队列包装机制**，埋点"Reactor 切换线程"的方式 | **与 `ON_EACH` 功能相当，但性能影响低** |
| **`DECORATE_ON_EACH`** | **包装每一个 Reactor operator** 为 trace 表示 | **大多数情况能传递 context**；**可能导致严重性能下降** |
| **`DECORATE_ON_LAST`** | **只包装最后一个** operator | **部分情况能传递 context**，**访问 MDC context 可能失效**；**中等性能下降** |
| **`MANUAL`** | **以最低侵入方式包装，不传递 tracing context** | **由用户自己传递**（性能最好） |

> [!warning] 默认值与迁移建议（原文重点）
> **当前默认值是 `ON_EACH`，仅为向后兼容（backward compatibility）**。
> 官方**鼓励迁移到 `MANUAL`**，并配合 **`WebFluxSleuthOperators`** 和 **`MessagingSleuthOperators`** 使用，**性能提升可能非常显著（substantial）**。

```java
@GetMapping("/simpleManual")
public Mono<String> simpleManual() {
    return Mono.just("hello").map(String::toUpperCase).doOnEach(WebFluxSleuthOperators
            .withSpanInScope(SignalType.ON_NEXT, signal -> log.info("Hello from simple [{}]", signal.get())));
}
```

关闭 Reactor 支持：`spring.sleuth.reactor.enabled=false`。

> [!warning] 原文命名不一致（显式标注）
> 本节枚举值写作 **`DECORATE_QUEUES` / `DECORATE_ON_EACH` / `DECORATE_ON_LAST` / `MANUAL`**，但紧接着说"**Current default is `ON_EACH`**"，且 6.4.3 也写"set … to **`MANUAL`**"。
> 即**正文用 `ON_EACH` 简称，枚举名带 `DECORATE_` 前缀**。配置时以 **`DECORATE_ON_EACH`** 为准，`ON_EACH` 是口语简称。

> [!question] 自测
> 1. 想让 MDC 在 Reactor 链路里可用，能不能用 `DECORATE_ON_LAST`？（答：**不能保证**，该模式下访问 MDC context "might not work"）
> 2. 追求最高性能该选哪个模式？代价是什么？（答：`MANUAL`，代价是**上下文传递要自己做**）

#### 6.10 Redis（p59–p60）

**适用范围**：所有 tracer 实现。

- 做法：使用 **Lettuce 的 `Tracing` 抽象**。
- **如果 classpath 上有 Brave，我们把 `Tracing` 配置为 `BraveTracing`。**
- 关闭：`spring.sleuth.redis.enabled=false`。

##### 6.10.1 Redis With Legacy Brave Only Support（p59–p60）

想用 **仅 Brave 支持的旧特性**，需设 **`spring.sleuth.redis.legacy.enabled=true`**。

> [!note] 版本界定（原文）
> **这是直到 Spring Cloud Sleuth 3.1.0 版本为止可用的默认机制**（`This is the default mechanism available up till version 3.1.0 of Spring Cloud Sleuth`）。

机制：把 **tracing 属性设置到 Lettuce 的 `ClientResources` 实例**上，从而启用 **Lettuce 内置的 Brave tracing**。

**Sleuth 会提供一个被追踪版本的 `ClientResources` bean**。如果你有自己的实现，**记得用 `ClientResourcesBuilderCustomizer` 流来定制 `ClientResources.Builder`**：

```java
@Bean(destroyMethod = "shutdown")
DefaultClientResources
myLettuceClientResources(ObjectProvider<ClientResourcesBuilderCustomizer> customizer)
{
    DefaultClientResources.Builder builder = DefaultClientResources.builder();
    // setting up the builder manually
    customizer.stream().forEach(c -> c.customize(builder));
    return builder.build();
}
```

> [!warning] 自定义 bean 时的必做项
> 自建 `ClientResources` 时，**必须把 `ClientResourcesBuilderCustomizer` 流逐个 apply 到 builder 上**（上面 `customizer.stream().forEach(...)`），否则 **Sleuth 注入的 tracing 配置会丢失，Redis 链路断掉**。

#### 6.11 Runnable and Callable（p60–p61）

**适用范围**：所有 tracer 实现。

把逻辑包在 `Runnable` / `Callable` 里时，可以**包成它们的 Sleuth 代表类**（Sleuth representative）。

**`Runnable` 版**

```java
Runnable runnable = new Runnable() {
    @Override
    public void run() {
        // do some work
    }

    @Override
    public String toString() {
        return "spanNameFromToStringMethod";   // 兜底命名（见 3.2.2）
    }
};
// 手工创建 TraceRunnable，并显式指定 Span 名为 "calculateTax"
Runnable traceRunnable = new TraceRunnable(this.tracer, spanNamer, runnable, "calculateTax");
```

**`Callable` 版**

```java
Callable<String> callable = new Callable<String>() {
    @Override
    public String call() throws Exception {
        return someLogic();
    }

    @Override
    public String toString() {
        return "spanNameFromToStringMethod";
    }
};
// 手工创建 TraceCallable，并显式指定 Span 名为 "calculateTax"
Callable<String> traceCallable = new TraceCallable<>(tracer, spanNamer, callable, "calculateTax");
```

> [!note] 结论
> 这样能确保**每次执行都创建并关闭一个新 span**。
> 命名优先级：`TraceRunnable`/`TraceCallable` 的**显式 name 参数** > `@SpanName` > `toString()`（见 3.2）。

> [!tip] 与 `wrap()` 的关系
> 除了 `new TraceRunnable(...)` 这种显式构造，Sleuth/Brave 也提供 `wrap()` 风格的便捷方法把 `Runnable`/`Callable` 包成带上下文的版本。**本节给的是"显式构造 + 显式命名"的完整形态**，语义等价：**把当前 span 作为父 span 带进新线程**。

#### 6.12 RPC（p61–p62）

**适用范围**：**仅 Brave** tracer 实现。

- Sleuth **自动配置 `RpcTracing` bean**，它是 **[[gRPC]] 或 [[Dubbo]] 等 RPC 埋点的基础**。

| 需求 | bean 类型 | bean 名 |
|---|---|---|
| RPC client 采样 | `brave.sampler.SamplerFunction<RpcRequest>` | **`sleuthRpcClientSampler`** |
| RPC server 采样 | 同上 | **`sleuthRpcServerSampler`** |

便利注解：**`@RpcClientSampler`** / **`@RpcServerSampler`**（可注入正确 bean，或通过静态 `NAME` 字段引用 bean 名）。

**原文示例：每秒采样 100 个 `"GetUserToken"` 服务端请求；健康检查服务的请求不开新 trace；其他请求用全局采样配置**

```java
@Configuration(proxyBeanMethods = false)
   class Config {
  @Bean(name = RpcServerSampler.NAME)
  SamplerFunction<RpcRequest> myRpcSampler() {
     Matcher<RpcRequest> userAuth = and(serviceEquals("users.UserService"),
                                        methodEquals("GetUserToken"));
     return RpcRuleSampler.newBuilder()
             .putRule(serviceEquals("grpc.health.v1.Health"), Sampler.NEVER_SAMPLE)
             .putRule(userAuth, RateLimitingSampler.create(100))
             .build();
  }
}
```

> [!note] 三条规则读法
> 1. `serviceEquals("grpc.health.v1.Health")` → **`NEVER_SAMPLE`**（gRPC 健康检查不采样）；
> 2. `serviceEquals("users.UserService") AND methodEquals("GetUserToken")` → **`RateLimitingSampler.create(100)`**（每秒 100 条）；
> 3. 其余 → **全局采样配置**。

##### 6.12.1 Dubbo RPC support（p62）

通过**与 Brave 的集成**，Spring Cloud Sleuth 支持 [[Dubbo]]。只需加依赖：

```xml
<dependency>
   <groupId>io.zipkin.brave</groupId>
   <artifactId>brave-instrumentation-dubbo</artifactId>
</dependency>
```

还需要一个 **`dubbo.properties`** 文件，内容：

```properties
dubbo.provider.filter=tracing
dubbo.consumer.filter=tracing
```

> [!warning] RPC 场景 traceId 丢失的头号原因
> [[Dubbo]] 这种 RPC 框架**不走 HTTP header**，链路靠 **filter 机制**传递上下文。
> 上面两行 `dubbo.provider.filter=tracing` / `dubbo.consumer.filter=tracing` **缺一不可**：
> - 少了 **consumer** 端 → **调用方不把 traceId 写进 RPC 附件**；
> - 少了 **provider** 端 → **服务方读不到、自己另起一条新 trace**。
> 表现就是"跨 Dubbo 调用后 traceId 变了/链路断了"。**这是 RPC 异步/跨进程场景下 traceId 丢失的标准排查点。**

> [!note] 6.12 与 4.4.4 的呼应
> 4.4.4 列出 `RpcTracingCustomizer` 用于定制 RPC tagging 与 sampling 策略；6.12 给出**按 `RpcRequest` 的 service/method 做规则采样**的具体写法。两者是"定制器 + 采样器"的搭配。

##### 6.12.2 gRPC（p62–p63）

Spring Cloud Sleuth **通过 Brave tracer 提供对 [[gRPC]] 的埋点**。整体关闭：**`spring.sleuth.grpc.enabled=false`**。

**Variant 1（手动接入）**

> [!warning] 依赖约束（原文重点）
> **gRPC 集成依赖两个外部库**来分别埋点 client 和 server，**两个库都必须在 classpath 上**，埋点才会启用。

Maven：

```xml
       <dependency>
           <groupId>io.github.lognet</groupId>
           <artifactId>grpc-spring-boot-starter</artifactId>
       </dependency>
       <dependency>
           <groupId>io.zipkin.brave</groupId>
           <artifactId>brave-instrumentation-grpc</artifactId>
       </dependency>
```

Gradle：

```groovy
   compile("io.github.lognet:grpc-spring-boot-starter")
   compile("io.zipkin.brave:brave-instrumentation-grpc")
```

**Server Instrumentation**

- Spring Cloud Sleuth **利用 `grpc-spring-boot-starter`，把 Brave 的 gRPC server interceptor 注册到所有标了 `@GRpcService` 的服务上**。

**Client Instrumentation**

> [!note] 为什么客户端麻烦
> gRPC 客户端用 **`ManagedChannelBuilder`** 构造 `ManagedChannel`。
> 而**原生 `ManagedChannelBuilder` 提供的是静态方法**作为构造入口 —— **这个机制在 Spring application context 的影响范围之外**（即 Spring 管不到它，无法自动埋点）。

> [!warning] 解决方式（必背）
> Spring Cloud Sleuth 提供 **`SpringAwareManagedChannelBuilder`**：
> - 它**可以通过 Spring application context 定制并被注入**给 gRPC 客户端；
> - **创建 `ManagedChannel` 实例时必须使用这个 builder**。
>
> Sleuth 会创建 **`TracingManagedChannelBuilderCustomizer`**，由它**把 Brave 的 client interceptor 注入到 `SpringAwareManagedChannelBuilder`**。

**Variant 2（自动接入）**

- **`Grpc Spring Boot Starter` 会自动检测到 Spring Cloud Sleuth 和 Brave 的 gRPC 埋点的存在**，并**自动注册所需的 client 和/或 server 工具**。

> [!tip] 两个 Variant 怎么选
> - **Variant 2**：starter 自动探测，**零配置**，推荐。
> - **Variant 1**：需要自己控制 channel 构建时用 **`SpringAwareManagedChannelBuilder`**，适合自定义 channel 参数的场景。
>
> **坑**：用了 Variant 1 却仍用原生 `ManagedChannelBuilder.forAddress(...)` → **客户端完全不埋点，链路在 gRPC 调用处断掉**。

#### 6.13 RxJava（p63）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 做法 | 注册一个自定义的 **`RxJavaSchedulersHook`**，它**把所有 `Action0` 实例包装成它们的 Sleuth 代表类 `TraceAction`** |
| Hook 行为 | **根据"Action 被调度前是否已有 tracing 在进行"，决定 start 一个新 span 还是 continue 已有 span** |
| 关闭 hook | `spring.sleuth.rxjava.schedulers.hook.enabled=false` |
| 按线程名排除 | `spring.sleuth.rxjava.schedulers.ignoredthreads`（**逗号分隔的正则表达式列表**，匹配线程名，这些线程不创建 span） |

> [!tip] 官方建议（原文旁注）
> **响应式编程 + Sleuth 的推荐方案是使用 Reactor 支持**（即 6.9），而不是 RxJava。

#### 6.14 Spring Cloud CircuitBreaker（p63–p64）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 Spring Cloud CircuitBreaker，Sleuth 会：
  - **把传入的 command `Supplier` 和 fallback `Function` 包装成它们的 trace 表示**；
  - **并且埋点 CircuitBreaker 的响应式实现**。
- 关闭：`spring.sleuth.circuitbreaker.enabled=false`。

#### 6.15 Spring Cloud Config Server（p64）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 Spring Cloud Config Server，**把 `EnvironmentRepository` 包进一个 span**。
- 关闭：`spring.sleuth.config.server.enabled=false`。

#### 6.16 Spring Cloud Deployer（p64）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 Spring Cloud Deployer，**把 `AppDeployer` 包成 trace 表示**。
- **默认会以某个间隔轮询（polling）应用的状态**；可用 **`spring.sleuth.deployer.status-poll-delay`** 修改该默认间隔。
- 关闭：`spring.sleuth.deployer.enabled=false`。

#### 6.17 Spring RSocket（p64）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 Spring RSocket，**包装 inbound 和 outbound 通信，通过 metadata 传播 tracing context**。
- 关闭：`spring.sleuth.rsocket.enabled=false`。

> [!note] 与 HTTP 的区别
> RSocket 是**二进制协议**，没有 HTTP header，所以 context 走 **metadata**。这决定了它**需要专门的埋点**（而不是复用 HTTP 那套 filter）。

#### 6.18 Spring Batch（p64）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 Spring Batch，**包装 `StepBuilderFactory` 和 `JobBuilderFactory` 以传播 tracing context**。
- 关闭：`spring.sleuth.batch.enabled=false`。

#### 6.19 Spring Cloud Task（p64–p65）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 Spring Cloud Task，埋点 **`TaskExecutionListener`**、**`CommandLineRunner`** 和 **`ApplicationRunner`**。
- 关闭：`spring.sleuth.task.enabled=false`。

#### 6.20 Spring Tx（p65）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 Spring Tx，**埋点 `PlatformTransactionManager` 和 `ReactiveTransactionManager`**，**每当新事务被创建时创建一个 span**。
- **技术限制**：**不会埋点继承自 Spring 的 `AbstractPlatformTransactionManager` 的类**（"Due to technical constraints"）。
- 关闭：`spring.sleuth.tx.enabled=false`。

> [!warning] 局限（易忽略）
> 绝大多数现实中的事务管理器（`DataSourceTransactionManager`、`JpaTransactionManager` 等）**都继承自 `AbstractPlatformTransactionManager`**。因此本节能力**覆盖面很有限**——若你发现事务没有 span，先确认它是否命中了这个排除规则。

#### 6.21 Spring Security（p65）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 Spring Security，Sleuth **创建一个 `SecurityContextChangedListener` 实现**，**当（安全）上下文发生变化时，在当前 span 上标注一个 event**。
- 关闭：`spring.sleuth.security.enabled=false`。

> [!note] 用途
> 让你在 trace 里看到"用户认证/登出/权限变更"这些**安全事件的时间点**，排查"为什么这段调用突然变成匿名"很有用。

#### 6.22 R2DBC（p65）

**适用范围**：所有 tracer 实现。

- 若 classpath 上有 **R2DBC Proxy**，Sleuth **埋点 `ConnectionFactory`，使其包含一个自定义的 `ProxyExecutionListener`**。
- 关闭：`spring.sleuth.r2dbc.enabled=false`。

> [!note] 前提
> 需要 **R2DBC Proxy**（不是裸 R2DBC 驱动）。裸 `ConnectionFactory` 无法被代理。

#### 6.23 Spring Vault（p65）

**适用范围**：所有 tracer 实现。

- 埋点 **Spring Vault 用来与 Vault 通信的 `RestTemplate` 或 `WebClient` 实例**。
- 关闭：`spring.sleuth.vault.enabled=false`。

#### 6.24 Spring Tomcat（p65）

**适用范围**：所有 tracer 实现。

- **添加一个被埋点过的 Tomcat `Valve`**，由它 **originate（发起）这个 span**。
- 关闭：`spring.sleuth.web.tomcat.enabled=false`。

> [!note] 与 6.4.1 的关系
> 6.4.1 的 `TracingFilter` 是 **Servlet Filter 层**；本节是更底层的 **Tomcat Valve 层**。Valve 更早介入，可用于捕获 Filter 链之前的时间。

#### 6.25 Spring Data Cassandra（p65）

**适用范围**：所有 tracer 实现。

- 埋点 Cassandra 的 **`CqlSession`** 和 **`ReactiveSession`** 接口，并**提供自己的 `RequestTracker` 实现**。
- 关闭：`spring.sleuth.cassandra.enabled=false`。

#### 6.26 Spring JDBC（p66–p67）

**适用范围**：所有 tracer 实现。**移植自 `spring-boot-datasource-decorator` 项目。**

| 项 | 内容 |
|---|---|
| 做法 | **把 `DataSource` 装饰成 trace 表示** |
| 实际代理交给 | **p6spy** 或 **datasource-proxy**（二选一） |
| **前提** | **必须把它们放到 classpath 上才能使用该特性** |

**P6Spy 依赖**

Maven：

```xml
<dependency>
   <groupId>p6spy</groupId>
   <artifactId>p6spy</artifactId>
   <version>${p6spy.version}</version>
   <scope>runtime</scope>
</dependency>
```

Gradle：

```groovy
runtimeOnly "p6spy:p6spy:${p6spyVersion}"
```

**Datasource Proxy 依赖**

Maven：

```xml
<dependency>
   <groupId>net.ttddyy</groupId>
   <artifactId>datasource-proxy</artifactId>
   <version>${datasource-proxy.version}</version>
   <scope>runtime</scope>
</dependency>
```

Gradle：

```groovy
runtimeOnly "net.ttddyy:datasource-proxy:${datasourceProxyVersion}"
```

> [!tip] 完整配置项在哪
> 原文指引：**全部 p6spy 配置选项**查附录页 **`spring.sleuth.jdbc.p6spy`**；**全部 datasource proxy 配置选项**查 **`spring.sleuth.jdbc.datasource-proxy`**（见本篇"Common application properties"一节）。

**默认行为与开关**

| 库 | 默认 | 开启方式 |
|---|---|---|
| **P6Spy** | **记录参数值（parameter values）默认是关闭的** | `spring.sleuth.jdbc.p6spy.tracing.include-parameter-values=true` |
| **Datasource Proxy** | **记录查询日志默认是关闭的** | 慢查询：`spring.sleuth.jdbc.datasource-proxy.slow-query.enable-logging=true`<br>全部查询：`spring.sleuth.jdbc.datasource-proxy.query.enable-logging=true` |

- 也可以**用 P6Spy 自带的任一配置方式手工配置**（详见 P6Spy Configuration Guide）。
- 关闭 JDBC 埋点：`spring.sleuth.jdbc.enabled=false`。

> [!warning] 生产注意
> 打开 `include-parameter-values` 会把 **SQL 参数值**写进 span/tag —— **可能泄露敏感数据**（手机号、身份证、密码）。生产环境慎开。

#### 6.27 MongoDB（p67）

**适用范围**：所有 tracer 实现。

- **添加 command listeners，把所有 command 包进一个 span**。
- 想要 **socket address 相关的额外 tag**，设：**`spring.sleuth.mongodb.socket-address-span-customizer.enabled=true`**。
- 关闭：`spring.sleuth.mongodb.enabled=false`。

#### 6.28 Spring Session（p67）

**适用范围**：所有 tracer 实现。

- **埋点 Session repositories，把所有操作包进一个 span**。
- 关闭：`spring.sleuth.session.enabled=false`。

#### 6.29 Kotlin Coroutines（p67）

**适用范围**：所有 tracer 实现。

- 添加 Kotlin Coroutines 支持，**允许你通过 `Tracer` bean 获取当前 span**。
- 两种接入方式：
  1. **通过 `Tracer.asContextElement()` 方法执行，把该 bean 传入 Kotlin Coroutine context**；
  2. **若 classpath 上有 Reactor Kotlin Coroutine 集成，Sleuth 会从 Reactor 的 context 里取到它**。
- **在 Kotlin Coroutine 内调用 `currentSpan()` 方法即可获取当前 span。**

> [!note] 记忆点
> 协程不是线程，**ThreadLocal 传不过去**，所以必须显式把 tracer 放进 **CoroutineContext**（`asContextElement()`）。这是"Sleuth 在协程里取不到 span"的标准解法。

#### 6.30 Prometheus Exemplars（p67）

**适用范围**：所有 tracer 实现。

| 项 | 内容 |
|---|---|
| 机制 | **通过 `SpanContextSupplier` 支持 Prometheus Exemplars** |
| 自动装配 | **如果你用 Micrometer，会自动为你配置**；也可以**直接把 `SpanContextSupplier` 注册到 Prometheus** |
| **前置条件** | **必须在 Prometheus 侧显式启用该特性** |
| **格式限制** | **只支持 OpenMetrics 格式** |

> [!warning] 三个必要条件（原文强调）
> 1. Prometheus **侧必须显式开启** exemplars；
> 2. 必须**使用 OpenMetrics 格式**；
> 3. 需要 `SpanContextSupplier`（用 Micrometer 则自动有）。
>
> **Exemplars 的价值**：把 **metrics 与 trace 打通**——在某个指标的采样点上附带 traceId，看到指标异常可直接跳到对应 trace。

---

### 附录 · Common application properties（p67–76）

> [!abstract] 本附录定位
> 可以在 **`application.properties`** / **`application.yml`** 里指定，或作为**命令行开关**。本附录列出**常用的 Spring Cloud Sleuth 属性**及**消费它们的底层类的引用**。
> 复习价值：这是**全量配置字典**。绝大多数 `spring.sleuth.*` 开关默认都是 **`true`**（即默认开启埋点），**关掉才要显式配置**。

> [!info] 原文免责声明（p68）
> **"Property contributions can come from additional jar files on your classpath, so you should not consider this an exhaustive list. Also, you can define your own properties."**
> 即：classpath 上的**其他 jar 也会贡献属性**，所以**这份列表不是穷尽的**；你也可以**自定义属性**。

#### A. 全局与异步（async / 全局开关）

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.enabled` | `true` | （原文未给描述）总开关 |
| `spring.sleuth.async.configurer.enabled` | `true` | 启用默认的 **`AsyncConfigurer`** |
| `spring.sleuth.async.enabled` | `true` | 启用 async 相关组件的埋点，使 tracing 信息**在线程间传递** |
| `spring.sleuth.async.ignored-beans` | （列表） | 应被忽略、**不被包装成 trace 表示**的 `java.util.concurrent.Executor` **bean 名列表** |
| `spring.sleuth.supports-join` | `true` | `true` 表示追踪系统**支持 client 与 server 共享同一个 span ID**（join） |
| `spring.sleuth.trace-id128` | `false` | `true` 时生成 **128-bit trace ID**（默认是 64-bit） |
| `spring.sleuth.tracer.mode` | — | 设置**选择哪个 tracer 实现** |

> [!warning] `trace-id128` 与文档示例的矛盾（显式标注）
> 该属性**默认 `false`（64-bit trace ID）**，但 4.6 的日志示例里 traceId 是 **`5e8eeec48b08e26882aba313eb08f0a4`**（**32 位 hex = 128-bit**），2.2.4 的示例 `0b6aaf642574edd3` 是 16 位（64-bit）。
> 说明**文档示例跨越了不同配置**；实战中**务必显式设置** `spring.sleuth.trace-id128` 并统一全链路，否则**跨服务 ID 长度不一致会导致链路无法拼接**。

#### B. Baggage（p68）

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.baggage.correlation-enabled` | `true` | 启用 **baggage context 与日志 context 的关联** |
| `spring.sleuth.baggage.correlation-fields` | （列表） | **应跨网络传播（propagated over the wire）** 的字段列表 |
| `spring.sleuth.baggage.local-fields` | （列表） | 应**在 JVM 进程内可访问、但不跨网络传播**的字段列表 |
| `spring.sleuth.baggage.remote-fields` | （列表） | **进程内与线上引用同名**的字段。例：`x-vcap-request-id` 会**原样设置（含前缀）** |
| `spring.sleuth.baggage.tag-fields` | （列表） | **应自动变成 tag** 的字段列表 |

> [!note] 三个"字段列表"的语义区分（难点，一表记住）

| 属性 | 进程内可见 | 跨服务传播 | 进 MDC | 变成 tag（可搜） |
|---|---|---|---|---|
| `local-fields` | ✅ | ❌ | 需配 correlation-fields | 需配 tag-fields |
| `remote-fields` | ✅ | ✅ | 需配 correlation-fields | 需配 tag-fields |
| `correlation-fields` | — | — | **✅** | 需配 tag-fields |
| `tag-fields` | — | — | — | **✅** |

> [!warning] 注意 `remote-fields` 的"不加前缀"特性
> 附录描述里特别举例：**`x-vcap-request-id` 会原样设置（as-is including the prefix）** —— 与 4.3 的 "No prefixing applies with these keys" 完全呼应。

#### C. 各组件开关（component toggles，p68–p75）

| Name | Default | 说明 |
|---|---|---|
| `spring.sleuth.batch.enabled` | `true` | Spring Batch 埋点 |
| `spring.sleuth.cassandra.enabled` | `true` | Cassandra 埋点 |
| `spring.sleuth.circuitbreaker.enabled` | `true` | Spring Cloud CircuitBreaker 埋点 |
| `spring.sleuth.config.server.enabled` | `true` | Spring Cloud Config Server 埋点 |
| `spring.sleuth.deployer.enabled` | `true` | Spring Cloud Deployer 埋点 |
| `spring.sleuth.deployer.status-poll-delay` | `500` | 获取已部署应用状态的**默认 poll 延迟** |
| `spring.sleuth.feign.enabled` | `true` | 使用 Feign 时**传播 span 信息** |
| `spring.sleuth.feign.processor.enabled` | `true` | 启用**把 Feign Context 包装成 trace 表示**的后置处理器 |
| `spring.sleuth.function.enabled` | `true` | Spring Cloud Function 及基于它的项目（如 Spring Cloud Stream）的埋点 |
| `spring.sleuth.grpc.enabled` | `true` | 使用 **GRPC** 时传播 span 信息 |
| `spring.sleuth.http.enabled` | `true` | 启用 HTTP 支持 |
| `spring.sleuth.integration.enabled` | `true` | Spring Integration 埋点 |
| `spring.sleuth.integration.patterns` | `[!hystrixStreamOutput*, *, !channel*]` | 用于匹配 channel 名的 pattern 数组；默认=**任何不匹配 Hystrix Stream 与 functional Stream channel 名的 channel** |
| `spring.sleuth.integration.websockets.enabled` | `true` | 启用 **WebSockets** 的追踪 |
| `spring.sleuth.kafka.enabled` | `true` | Apache Kafka 客户端埋点 |
| `spring.sleuth.mongodb.enabled` | `true` | MongoDB 追踪 |
| `spring.sleuth.mongodb.socket-address-span-customizer.enabled` | `false` | 在 Mongo span 上**设置 SocketAddress 信息** |
| `spring.sleuth.opentracing.enabled` | `true` | 启用 [[OpenTracing]] 支持 |
| `spring.sleuth.quartz.enabled` | `true` | Quartz 追踪 |
| `spring.sleuth.r2dbc.enabled` | `true` | R2dbc 埋点 |
| `spring.sleuth.redis.enabled` | `true` | 使用 [[Redis]] 时传播 span 信息 |
| `spring.sleuth.redis.legacy.enabled` | `false` | 启用**仅通过 Brave 工作**的旧版 Redis 追踪 |
| `spring.sleuth.redis.remote-service-name` | `redis` | 远端 Redis 端点的 **service name** |
| `spring.sleuth.rpc.enabled` | `true` | RPC 追踪 |
| `spring.sleuth.rsocket.enabled` | `true` | RSocket 埋点 |
| `spring.sleuth.rxjava.schedulers.hook.enabled` | `true` | 通过 `RxJavaSchedulersHook` 启用 RxJava 支持 |
| `spring.sleuth.rxjava.schedulers.ignoredthreads` | `[HystrixMetricPoller, ^RxComputation.*$]` | **不会创建 span 的线程名**（正则列表） |
| `spring.sleuth.scheduled.enabled` | `true` | `@Scheduled` 的追踪 |
| `spring.sleuth.scheduled.skip-pattern` | — | 应被跳过的**类的全限定名**的 pattern |
| `spring.sleuth.session.enabled` | `true` | Spring Session 埋点 |
| `spring.sleuth.task.enabled` | `true` | Spring Cloud Task 埋点 |
| `spring.sleuth.tx.enabled` | `true` | Spring TX 埋点 |
| `spring.sleuth.vault.enabled` | `true` | Spring Vault 埋点 |

#### D. Messaging（p71–p72）

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.messaging.aspect.enabled` | `false` | 是否启用 **`MessageMapping`** 的包装 |
| `spring.sleuth.messaging.enabled` | **`false`** | 是否打开 messaging |
| `spring.sleuth.messaging.jms.enabled` | `true` | 启用 JMS 追踪 |
| `spring.sleuth.messaging.jms.remote-service-name` | `jms` | JMS 的 **remote service name** |
| `spring.sleuth.messaging.kafka.enabled` | `true` | 启用 Kafka 追踪 |
| `spring.sleuth.messaging.kafka.mapper.enabled` | `true` | 启用 Kafka 的 **`DefaultKafkaHeaderMapper`** 追踪 |
| `spring.sleuth.messaging.kafka.remote-service-name` | `kafka` | Kafka 的 remote service name |
| `spring.sleuth.messaging.kafka.streams.enabled` | **`false`** | 是否打开 Kafka Streams |
| `spring.sleuth.messaging.rabbit.enabled` | `true` | 启用 RabbitMQ 追踪 |
| `spring.sleuth.messaging.rabbit.remote-service-name` | `rabbitmq` | Rabbit 的 remote service name |

> [!warning] 默认值矛盾（显式标注，两处）
> 1. **`spring.sleuth.messaging.enabled` 默认 `false`**，但 6.5 节正文写的是"Features from this section can be disabled by setting the `spring.sleuth.messaging.enabled` property with value equal to **false**"（**暗示默认开启**）。**正文与附录不一致**，以附录 `false` 为准时需**显式开启**。
> 2. **`spring.sleuth.messaging.kafka.streams.enabled` 默认 `false`**，而同族的 jms / kafka / rabbit 都是 `true`。**Kafka Streams 默认不埋点**——这是个很容易踩的"为什么 Kafka Streams 没 span"。

> [!note] remote-service-name 速记
> JMS=**`jms`**、Kafka=**`kafka`**、Rabbit=**`rabbitmq`**、Redis=**`redis`**。这些值会作为 **Zipkin 里对端服务的 service name** 出现。

#### E. JDBC / P6Spy / Datasource Proxy（p69–p71）

**JDBC 通用**

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.jdbc.enabled` | `true` | 启用 JDBC 埋点 |
| `spring.sleuth.jdbc.excluded-data-source-bean-names` | （列表） | **不会被装饰**的 `DataSource` bean 名列表 |
| `spring.sleuth.jdbc.includes` | — | 希望包含**哪些类型的 tracing** |

**datasource-proxy**

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.jdbc.datasource-proxy.enabled` | `true` | 是否启用 datasource-proxy 的 tracing |
| `spring.sleuth.jdbc.datasource-proxy.json-format` | `false` | 查询日志用 **JSON 输出**（见 `ProxyDataSourceBuilder#asJson()`） |
| `spring.sleuth.jdbc.datasource-proxy.logging` | — | 记录查询所用的 **Logging** |
| `spring.sleuth.jdbc.datasource-proxy.multiline` | `true` | 查询日志用**多行输出**（见 `ProxyDataSourceBuilder#multiline()`） |
| `spring.sleuth.jdbc.datasource-proxy.query.enable-logging` | `false` | **记录所有查询**到日志 |
| `spring.sleuth.jdbc.datasource-proxy.query.log-level` | `DEBUG` | 查询 logger 的**级别** |
| `spring.sleuth.jdbc.datasource-proxy.query.logger-name` | — | 查询 logger 的**名字** |
| `spring.sleuth.jdbc.datasource-proxy.slow-query.enable-logging` | `false` | **记录慢查询**到日志 |
| `spring.sleuth.jdbc.datasource-proxy.slow-query.log-level` | `WARN` | 慢查询 logger 的级别 |
| `spring.sleuth.jdbc.datasource-proxy.slow-query.logger-name` | — | 慢查询 logger 的名字 |
| `spring.sleuth.jdbc.datasource-proxy.slow-query.threshold` | `300` | **判定查询为慢查询的"秒"数** |

> [!warning] 疑似原文笔误（显式标注）
> `slow-query.threshold` 默认 **300**，描述却写 "**Number of seconds** to consider query as slow"。
> **300 秒才判定慢查询不符合常理**，实战中该阈值通常是**毫秒**（300ms）。此处**按原文原样保留并标注疑点**，实际使用时以实测为准。

**p6spy**

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.jdbc.p6spy.enabled` | `true` | 是否启用 p6spy tracing |
| `spring.sleuth.jdbc.p6spy.enable-logging` | `false` | 启用 **JDBC 事件**的日志 |
| `spring.sleuth.jdbc.p6spy.custom-appender-class` | — | 使用的 Class 文件（**仅当 `logging=custom`**）；该类必须实现 `com.p6spy.engine.spy.appender.FormattedLogger` |
| `spring.sleuth.jdbc.p6spy.log-file` | `spy.log` | 使用的日志文件名（**仅当 `logging=file`**） |
| `spring.sleuth.jdbc.p6spy.log-filter.pattern` | — | 用**正则**过滤日志消息，只有匹配的才记录 |
| `spring.sleuth.jdbc.p6spy.log-format` | — | 自定义日志格式 |
| `spring.sleuth.jdbc.p6spy.logging` | — | 记录查询所用的 Logging |
| `spring.sleuth.jdbc.p6spy.multiline` | `true` | 启用多行输出 |
| `spring.sleuth.jdbc.p6spy.tracing.include-parameter-values` | `false` | 把**生效的 SQL 串（`?` 被替换成真实值）上报到追踪系统**。<p>**注意：该设置不影响日志消息** |

> [!warning] 与 6.26 正文的呼应
> 6.26 说"P6Spy 默认**关闭**记录参数值，设 `include-parameter-values=true` 开启"；附录确认默认 **`false`**，且**只影响上报给追踪系统的内容，不影响 p6spy 自己的日志消息**。

#### F. Reactor / Propagation / Span Filter（p72–p74）

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.reactor.enabled` | `true` | 为 reactor 启用埋点 |
| `spring.sleuth.reactor.instrumentation-type` | （**空**） | Reactor 埋点模式（`DECORATE_QUEUES` / `DECORATE_ON_EACH` / `DECORATE_ON_LAST` / `MANUAL`） |
| `spring.sleuth.reactor.decorate-on-each` | `true` | **`true`**：装饰**每个** operator —— **性能较差**，但日志**总**含 tracing 条目；**`false`**：只装饰**最后一个** operator —— **性能较好**，但日志**可能不含** tracing 条目。**`@deprecated`**，请改用 `SleuthReactorProperties#instrumentationType` 的显式值 |
| `spring.sleuth.reactor.netty.debug.enabled` | `false` | ⚠️ **谨慎使用，可能导致严重性能问题**。启用 Reactor Netty 的额外埋点 |
| `spring.sleuth.propagation.type` | — | **Tracing context 传播类型**（Brave 支持 `AWS` / `B3` / `W3C`；自定义设 `CUSTOM`） |
| `spring.sleuth.span-filter.enabled` | **`false`** | **打开 Sleuth 默认的 handler 机制**；可能会**忽略某些 span 的导出** |
| `spring.sleuth.span-filter.span-name-patterns-to-skip` | `^catalogWatchTaskScheduler$` | **要忽略的 span 名列表**，它们**不会被发送到外部系统** |
| `spring.sleuth.span-filter.additional-span-name-patterns-to-ignore` | — | 追加的忽略 span 名列表，会 **append 到 `spanNamePatternsToSkip`** |

> [!warning] 两处不一致（显式标注）
> 1. **`span-filter.enabled` 默认 `false`**：4.5.3 说"要**禁用**该功能就设 `spring.sleuth.span-filter.enabled=false`"——**暗示默认开启**；附录却写默认 **`false`**（且描述为"**Will turn on** the default Sleuth handler mechanism"，即 `true` 才是打开）。**正文与附录矛盾**。
>    以附录字面理解：**默认关闭，`true` 才启用过滤**；同时 4.5.3 又默认有 `span-name-patterns-to-skip` 生效。实战以实测为准。
> 2. **属性名不一致**：4.5.3 正文写作 **`spring.sleuth.span-filter.additional-span-name-patterns-to-skip`**，附录写作 **`...additional-span-name-patterns-to-ignore`**（`skip` vs `ignore`）。二者**必有一处笔误**，配置时请**以实际生效的配置元数据（IDE 自动补全）为准**。

> [!note] 默认跳过的 span 名
> 默认忽略 **`^catalogWatchTaskScheduler$`** —— 这是 Spring Cloud 里**定时拉取服务目录**的任务 span，高频且无业务价值，默认过滤掉。

#### G. Sampler（采样，p72–p73）

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.sampler.probability` | — | **应被采样的请求概率**。例：`1.0` = **100%** 请求被采样。**精度只支持整数百分比**（**不支持 0.1%** 这种） |
| `spring.sleuth.sampler.rate` | **`10`** | **每秒速率**。对低流量端点很合适，**提供 surge protection（突发保护）** |
| `spring.sleuth.sampler.refresh.enabled` | `true` | 为 sampler 启用 **refresh scope** |

> [!note] `rate` vs `probability`：原文的完整论证（必背）
> 假设某端点**平时每秒不超过 50 个请求**：
> - 用 **`rate=50`**：突发到 **5000 req/s** 时，**仍然只有 50 条 trace/s**。
> - 用 **`probability=10%`**：同样突发到 5000 req/s，会变成 **500 条 trace/s**，**可能压垮你的存储**。
>
> 结论：**限流型（rate）采样器能在流量突增时自我保护**。
> 旁证：**Amazon X-Ray** 有一个限流采样器叫 **Reservoir**；**Brave** 通过 **`brave.sampler.RateLimitingSampler`** 采取了同样的做法。

> [!warning] 两个采样属性怎么选
> - `probability`：**按百分比**采样。**精度只到整数百分比**（原文明确"no support for 0.1% of the traces"），想配千分之一**做不到**。
> - `rate`：**每秒 N 条**，默认 `10`。**推荐生产使用**（有突发保护）。
> - 二者**不要同时配**；想全采样请用 4.4.2 的 `Sampler.ALWAYS_SAMPLE` bean。

#### H. Web 相关（p74–p75）

| Name | Default | Description |
|---|---|---|
| `spring.sleuth.web.enabled` | `true` | 为 web 应用启用埋点 |
| `spring.sleuth.web.servlet.enabled` | `true` | 启用 servlet 埋点 |
| `spring.sleuth.web.client.enabled` | `true` | 启用注入到 `RestTemplate` 的 interceptor |
| `spring.sleuth.web.client.skip-pattern` | — | **客户端侧**追踪要跳过的 URL pattern |
| `spring.sleuth.web.webclient.enabled` | `true` | 启用 **WebClient** 的追踪埋点 |
| `spring.sleuth.web.tomcat.enabled` | `true` | 启用 **Tomcat** 的追踪埋点 |
| `spring.sleuth.web.filter-order` | `0` | tracing filter 的**注册顺序** |
| `spring.sleuth.web.skip-pattern` | `/api-docs.*\|/swagger.*\|.*\.png\|.*\.css\|.*\.js\|.*\.html\|/favicon.ico\|/hystrix.stream` | 追踪要跳过的 URL pattern |
| `spring.sleuth.web.additional-skip-pattern` | — | 追加的跳过 URL pattern，**append 到 `SleuthWebProperties#skipPattern`** |
| `spring.sleuth.web.ignore-auto-configured-skip-patterns` | `false` | 设为 `true` 则**忽略自动配置的 skip patterns** |

> [!note] 默认 skip-pattern 解读（p74–p75）
> 默认跳过：**Swagger/API 文档**（`/api-docs.*`、`/swagger.*`）、**静态资源**（`.png` / `.css` / `.js` / `.html`）、**`/favicon.ico`**、**`/hystrix.stream`**。
> 即：**文档页和静态资源默认不产生 span**——这正是"为什么 Swagger 页面调用没有 span"的答案。

#### I. Zipkin 相关（p75–p76）

| Name | Default | Description |
|---|---|---|
| `spring.zipkin.enabled` | `true` | 启用**向 Zipkin 发送 span** |
| `spring.zipkin.base-url` | **`http://localhost:9411/`** | **Zipkin query server 实例的 URL**；若 Zipkin 已注册到服务发现，也可填 **service id**（如 `zipkinserver/`） |
| `spring.zipkin.api-path` | — | 追加到 baseUrl 的 **API 路径后缀**；用于 New Relic 等其他监控工具。**trace API 不需要 API path，可设为空白 `""`** |
| `spring.zipkin.sender.type` | — | **发送 span 到 Zipkin 的方式**（`web` / `rabbit` / `activemq` / `kafka`） |
| `spring.zipkin.service.name` | — | 通过 HTTP 发送 span 的**服务名**，用于**在 Zipkin 中显示** |
| `spring.zipkin.discovery-client-enabled` | — | 设为 `false` 则**始终**把 `baseUrl` 当作普通 URL 处理（不通过服务发现解析） |
| `spring.zipkin.locator.discovery.enabled` | `false` | 启用**通过服务发现定位 host name** |
| `spring.zipkin.encoder` | — | 发送到 Zipkin 的 span **编码类型**；若服务端版本较老，设为 **`SpanBytesEncoder#JSON_V1`** |
| `spring.zipkin.compression.enabled` | `false` | 压缩开关 |
| `spring.zipkin.check-timeout` | `1000` | 检查 Zipkin 可用性的**超时（毫秒）** |
| `spring.zipkin.message-timeout` | `1` | **挂起的 span 批量发往 Zipkin 前的超时（秒）** |
| `spring.zipkin.queued-max-spans` | `1000` | **已上报 vs 已发送**之间的**最大积压 span 数** |
| `spring.zipkin.kafka.topic` | `zipkin` | 发送 span 的 **Kafka topic 名** |
| `spring.zipkin.rabbitmq.queue` | `zipkin` | 发送 span 的 **RabbitMQ queue 名** |
| `spring.zipkin.rabbitmq.addresses` | — | 用于发送 span 到 Zipkin 的 **RabbitMQ broker 地址** |
| `spring.zipkin.activemq.queue` | `zipkin` | 发送 span 的 **ActiveMQ queue 名** |
| `spring.zipkin.activemq.message-max-bytes` | `100000` | 通过 ActiveMQ 发送的单条消息**最大字节数** |

> [!note] 默认 destination 名统一为 `zipkin`
> Kafka topic / RabbitMQ queue / ActiveMQ queue **默认值都是 `zipkin`** —— 与 5.3 节"默认 destination name 是 `Zipkin`"一致（大小写不影响，实际以配置为准）。

> [!note] 三个超时/容量参数（易混）

| 参数 | 默认 | 单位 | 含义 |
|---|---|---|---|
| `check-timeout` | `1000` | **毫秒** | 探测 Zipkin 是否可用的超时 |
| `message-timeout` | `1` | **秒** | 批量发送前的等待超时 |
| `queued-max-spans` | `1000` | 条 | 内存队列最大积压（**超过会丢 span**） |

> [!warning] 丢 span 的隐患
> `queued-max-spans=1000` 是**内存队列上限**。应用 span 产生速度长期超过上报速度时，**队列满后会丢弃 span**。表现为"Zipkin 里链路残缺但应用无报错"。调大该值或改用异步 broker（Kafka/Rabbit）可缓解。

#### 6.31 Spring Cloud Sleuth Spans（p76–92）

> [!abstract] 本节是什么
> **Spring Cloud Sleuth 创建的全部 span 的清单**（共 **39 类**，6.31.1–6.31.39）。
> 每条给出：① **描述**；② **Span 名**；③ **所在类的全限定名**（即 4.7 说的 `DocumentedSpan` 声明处）；④ **Tag Keys 表**；⑤ **Event Values 表**。
> **复习价值**：这是"某个 span 叫什么、能带哪些 tag"的**权威字典**——用来核对"为什么我看到的 span 名/标签和预期不一样"。

> [!note] 命名约定（贯穿本节）
> 大量 Span 名写成 **`%s`**，原文统一解释为：**"since it contains `%s`, the name is dynamic and will be resolved at runtime"** —— 名字里含 `%s` 说明**该名称是动态的，会在运行时解析**。
> 同理，tag / event 名里出现 `%s` 也是**运行时解析**（如 `cassandra.node[%s].error` 会把节点信息填进去）。

> [!warning] 前缀规则（本节反复出现）
> 多个 span 明确要求：**"All tags and events must be prefixed with `xxx.` prefix!"**
> 涉及：**`cassandra.`**（6.31.7）、**`jdbc.`**（6.31.17–19）、**`kafka.`**（6.31.20–22）、**`r2dbc.`**（6.31.26）、**`rsocket.`**（6.31.27）、**`session.`**（6.31.34）、**`tx.`**（6.31.38）。
> 自定义 tag 时**必须带上这些前缀**，否则不会被识别。

##### 6.31.1 Annotation New Or Continue Span（p76–p77）

| 项 | 内容 |
|---|---|
| 描述 | 包裹 **`@NewSpan` 或 `@ContinueSpan` 注解**的 span |
| Span 名 | `%s`（动态，运行时解析） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.annotation.SleuthAnnotationSpan` |

**Table 1. Tag Keys**

| Name | Description |
|---|---|
| `class` | 被 Sleuth 注解标注的方法所在的**类名** |
| `method` | 被 Sleuth 注解标注的**方法名** |

**Table 2. Event Values**

| Name | Description |
|---|---|
| `%s.after` | 执行完被 `@ContinueSpan` 或 `@NewSpan` 标注的方法**之后**标注 |
| `%s.afterFailure` | 被标注方法**抛异常后**标注 |
| `%s.before` | 执行被标注方法**之前**标注 |

> [!note] 与 3.3.2 的对应
> 3.3.2 说 `@ContinueSpan(log = "testMethod11")` 会产出 `testMethod11.before` / `.after` / `.afterFailure` —— **正是这里的 `%s` 被替换成 log 参数值**。

##### 6.31.2 Async Annotation Span（p77）

| 项 | 内容 |
|---|---|
| 描述 | 包裹 **`@Async` 注解**的 span。**要么 continue 已有的 span，要么在没有 span 时创建一个新的** |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.async.SleuthAsyncSpan` |

**Table 3. Tag Keys**

| Name | Description |
|---|---|
| `class` | 被 `@Async` 标注的方法所在的类名 |
| `method` | 被 `@Async` 标注的方法名 |

##### 6.31.3 Async Callable Span（p77）

| 项 | 内容 |
|---|---|
| 描述 | **每当需要对一个 `Callable` 做埋点时**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.async.SleuthAsyncSpan` |

> [!note] 无 Tag / Event 表（原文未列出）。

##### 6.31.4 Async Runnable Span（p78）

| 项 | 内容 |
|---|---|
| 描述 | **每当需要对一个 `Runnable` 做埋点时**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.async.SleuthAsyncSpan` |

> [!note] 对应 6.11 的 `TraceRunnable` / `TraceCallable`（同一个 `SleuthAsyncSpan` 类）。

##### 6.31.5 Batch Job Span（p78）

| 项 | 内容 |
|---|---|
| 描述 | 围绕一次 **Job 执行**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.batch.SleuthBatchSpan` |

**Table 4. Tag Keys**

| Name | Description |
|---|---|
| `batch.job.executionId` | Spring Batch execution 的 ID |
| `batch.job.instanceId` | Spring Batch job instance 的 ID |
| `batch.job.name` | Spring Batch job 的名字 |

##### 6.31.6 Batch Step Span（p78）

| 项 | 内容 |
|---|---|
| 描述 | 原文写 "**Span created around a Job execution**" |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.batch.SleuthBatchSpan` |

**Table 5. Tag Keys**

| Name | Description |
|---|---|
| `batch.job.executionId` | Spring Batch execution 的 ID |
| `batch.step.executionId` | Spring Batch execution 的 ID |
| `batch.step.name` | Spring Batch job 的名字（原文如此） |
| `batch.step.type` | Spring Batch job 的类型（原文如此） |

> [!warning] 原文笔误（显式标注）
> 本节标题是 **Batch Step Span**，描述却写成 **"around a Job execution"**（应为 **Step execution**）；
> 且 tag 描述 `batch.step.name` / `batch.step.type` 均写作 "**Spring Batch job**"（应为 **step**）。
> **三处均为复制粘贴错误**，语义上应理解为 **Step 级别**。

##### 6.31.7 Cassandra Span（p78–p79）

| 项 | 内容 |
|---|---|
| 描述 | 围绕 **`CqlSession` 执行**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.cassandra.SleuthCassandraSpan` |
| 前缀要求 | ⚠️ **All tags and events must be prefixed with `cassandra.` prefix!** |

**Table 6. Tag Keys**

| Name | Description |
|---|---|
| `cassandra.cql` | 包含 **Cassandra CQL** 的 tag |
| `cassandra.keyspace` | Cassandra **keyspace** 名 |
| `cassandra.node[%s].error` | 给定节点**发生的错误**（`%s` 运行时解析） |

**Table 7. Event Values**

| Name | Description |
|---|---|
| `cassandra.node.error` | 给定节点**发生错误**时设置 |
| `cassandra.node.success` | session 处理**成功**时设置 |

##### 6.31.8 Circuit Breaker Function Span（p79）

| 项 | 内容 |
|---|---|
| 描述 | 当我们包装**传给 CircuitBreaker 作为 fallback 的 `Function`** 时创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.circuitbreaker.SleuthCircuitBreakerSpan` |

##### 6.31.9 Circuit Breaker Supplier Span（p79）

| 项 | 内容 |
|---|---|
| 描述 | 当我们包装**传给 CircuitBreaker 的 `Supplier`** 时创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.circuitbreaker.SleuthCircuitBreakerSpan` |

> [!note] 与 6.14 的对应
> 6.14 说"把传入的 command **`Supplier`** 和 fallback **`Function`** 包装成 trace 表示" —— 正好对应 6.31.8（Function/fallback）和 6.31.9（Supplier/command）。

##### 6.31.10 Config Span（p79–p80）

| 项 | 内容 |
|---|---|
| 描述 | 围绕 **`EnvironmentRepository`** 创建的 span |
| Span 名 | **`find`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.config.SleuthConfigSpan` |

**Table 8. Tag Keys**

| Name | Description |
|---|---|
| `config.environment.class` | `EnvironmentRepository` 的**实现类** |
| `config.environment.method` | 在 `EnvironmentRepository` 上**执行的方法** |

##### 6.31.11 Deployer Deploy Span（p80）

| 项 | 内容 |
|---|---|
| 描述 | **部署应用时**创建的 span |
| Span 名 | **`deploy`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.deployer.SleuthDeployerSpan` |

**Table 9. Tag Keys**（deployer 系列共用的 9 个基础 tag）

| Name | Description |
|---|---|
| `deployer.app.group` | 被部署应用的 **group** |
| `deployer.app.id` | 被部署应用的 **ID** |
| `deployer.app.name` | 被部署应用的 **name** |
| `deployer.platform.cf.org` | **CloudFoundry org** |
| `deployer.platform.cf.space` | **CloudFoundry space** |
| `deployer.platform.cf.url` | **CloudFoundry API URL** |
| `deployer.platform.k8s.namespace` | **Kubernetes namespace** |
| `deployer.platform.k8s.url` | **Kubernetes API URL** |
| `deployer.platform.name` | 应用被部署到的**平台名** |

**Table 10. Event Values**

| Name | Description |
|---|---|
| `%s` | 当 deployer **改变被部署应用的状态**时（运行时解析） |
| `deployer.start` | 当 deployer **开始部署**应用时 |

##### 6.31.12 Deployer Get Log Span（p80–p81）

| 项 | 内容 |
|---|---|
| 描述 | **请求已部署应用的日志时**创建的 span |
| Span 名 | **`getLog`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.deployer.SleuthDeployerSpan` |

**Table 11. Tag Keys**：与 Table 9 **完全相同**（9 个 deployer 基础 tag）。

**Table 12. Event Values**：与 Table 10 相同（`%s` 状态变更、`deployer.start`）。

##### 6.31.13 Deployer Scale Span（p81–p82）

| 项 | 内容 |
|---|---|
| 描述 | 原文写 "**Span created upon asking for logs of deployed applications**" |
| Span 名 | **`scale`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.deployer.SleuthDeployerSpan` |

**Table 13. Tag Keys**：Table 9 的 9 个 + 以下 2 个

| Name | Description |
|---|---|
| `deployer.scale.count` | **Scale count**（扩缩容数量） |
| `deployer.scale.deploymentId` | Scale 命令的 **deployment id** |

**Table 14. Event Values**：与 Table 10 相同。

> [!warning] 原文笔误（显式标注）
> 描述写成 "upon asking for **logs** of deployed applications"，与 6.31.12（Get Log）**完全重复**，显然是**复制粘贴错误**。
> 结合 Span 名 **`scale`** 与 tag `deployer.scale.*`，正确语义应为 **"扩缩容（scale）应用时"**。

##### 6.31.14 Deployer Statuses Span（p82–p83）

| 项 | 内容 |
|---|---|
| 描述 | **请求已部署应用的状态（复数 statuses）时**创建的 span |
| Span 名 | **`statuses`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.deployer.SleuthDeployerSpan` |

**Table 15. Tag Keys**：与 Table 9 相同（9 个）。
**Table 16. Event Values**：与 Table 10 相同。

##### 6.31.15 Deployer Status Span（p83）

| 项 | 内容 |
|---|---|
| 描述 | **请求单个已部署应用的状态时**创建的 span |
| Span 名 | **`status`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.deployer.SleuthDeployerSpan` |

**Table 17. Tag Keys**：与 Table 9 相同（9 个）。
**Table 18. Event Values**：与 Table 10 相同。

> [!note] `statuses` vs `status`
> 复数 `statuses` = **批量查询多个应用状态**；单数 `status` = **查询单个应用状态**。二者 tag 完全相同，靠 **span 名**区分。

##### 6.31.16 Deployer Undeploy Span（p83–p84）

| 项 | 内容 |
|---|---|
| 描述 | **卸载（undeploy）应用时**创建的 span |
| Span 名 | **`undeploy`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.deployer.SleuthDeployerSpan` |

**Table 19. Tag Keys**：与 Table 9 相同（9 个）。
**Table 20. Event Values**：与 Table 10 相同。

> [!tip] Deployer 六个 span 速记
> `deploy`（部署）/ `getLog`（取日志）/ `scale`（扩缩容）/ `statuses`（批量状态）/ `status`（单个状态）/ `undeploy`（卸载）。
> **tag 全部共用同一套 `deployer.*`**，只有 `scale` 多两个 `deployer.scale.*`。

##### 6.31.17 Jdbc Connection Span（p84）

| 项 | 内容 |
|---|---|
| 描述 | **发生 JDBC 连接时**创建的 span |
| Span 名 | **`connection`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.jdbc.SleuthJdbcSpan` |
| 前缀要求 | ⚠️ **`jdbc.`** 前缀 |

**Table 21. Tag Keys**

| Name | Description |
|---|---|
| `jdbc.datasource.driver` | JDBC datasource **driver** 名 |
| `jdbc.datasource.pool` | JDBC datasource **pool** 名 |

##### 6.31.18 Jdbc Query Span（p84–p85）

| 项 | 内容 |
|---|---|
| 描述 | **执行 JDBC 查询时**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.jdbc.SleuthJdbcSpan` |
| 前缀要求 | ⚠️ **`jdbc.`** 前缀 |

**Table 22. Tag Keys**

| Name | Description |
|---|---|
| `jdbc.query` | **SQL 查询**的值 |
| `jdbc.row-count` | SQL **行数** |

**Table 23. Event Values**

| Name | Description |
|---|---|
| `jdbc.commit` | 事务**提交**时 |
| `jdbc.rollback` | 事务**回滚**时 |

##### 6.31.19 Jdbc Result Set Span（p85）

| 项 | 内容 |
|---|---|
| 描述 | **操作 JDBC result set 时**创建的 span |
| Span 名 | **`result-set`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.jdbc.SleuthJdbcSpan` |
| 前缀要求 | ⚠️ **`jdbc.`** 前缀 |

**Table 24. Tag Keys**：`jdbc.query`（SQL 查询值）、`jdbc.row-count`（SQL 行数）—— 与 Table 22 相同。
**Table 25. Event Values**：`jdbc.commit`、`jdbc.rollback` —— 与 Table 23 相同。

> [!note] JDBC 三个 span 的分工
> `connection`（建连接，看 driver/pool）→ `query`（执行查询，看 SQL 与行数）→ `result-set`（遍历结果集）。
> 排查慢 SQL 时重点看 **`query`** span 的 `jdbc.query` 与 `jdbc.row-count`。

##### 6.31.20 Kafka Consumer Span（p86）

| 项 | 内容 |
|---|---|
| 描述 | 在 **Kafka 消费端**创建的 span |
| Span 名 | **`kafka.consume`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.kafka.SleuthKafkaSpan` |
| 前缀要求 | ⚠️ **`kafka.`** 前缀 |

**Table 26. Tag Keys**

| Name | Description |
|---|---|
| `kafka.offset` | Kafka **offset** 号 |
| `kafka.partition` | Kafka **partition** 号 |
| `kafka.topic` | Kafka **topic** 名 |

##### 6.31.21 Kafka On Message Span（p86）

| 项 | 内容 |
|---|---|
| 描述 | 使用 **`MessageListener`** 时，在 Kafka 消费端创建的 span |
| Span 名 | **`kafka.on-message`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.kafka.SleuthKafkaSpan` |
| 前缀要求 | ⚠️ **`kafka.`** 前缀 |

**Table 27. Tag Keys**：与 Table 26 相同（`kafka.offset` / `kafka.partition` / `kafka.topic`）。

> [!note] `kafka.consume` vs `kafka.on-message`
> - `kafka.consume`：底层 **poll/消费动作**；
> - `kafka.on-message`：使用 **`MessageListener`** 时的**消息处理**。
> 两者都带 offset/partition/topic，靠 span 名区分"拿到消息"和"处理消息"两个阶段。

##### 6.31.22 Kafka Producer Span（p86–p87）

| 项 | 内容 |
|---|---|
| 描述 | 原文写 "**Span created on the Kafka consumer side**" |
| Span 名 | **`kafka.produce`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.kafka.SleuthKafkaSpan` |
| 前缀要求 | ⚠️ **`kafka.`** 前缀 |

**Table 28. Tag Keys**

| Name | Description |
|---|---|
| `kafka.topic` | Kafka **topic** 名 |

> [!warning] 原文笔误（显式标注）
> 标题是 **Producer**，描述却写 **"on the Kafka consumer side"**，与 6.31.20 完全相同 —— **复制粘贴错误**，应为 **producer side**。
> 另注意：**producer span 只有 `kafka.topic` 一个 tag**（没有 offset/partition，因为发送时还没分配）。

##### 6.31.23 Messaging Span（p87）

| 项 | 内容 |
|---|---|
| 描述 | **消息被发送或接收时**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.messaging.SleuthMessagingSpan` |

**Table 29. Tag Keys**

| Name | Description |
|---|---|
| `%s` | **用户通过 customization options 提供的 key**（运行时解析） |
| `channel` | **Spring Integration channel** 的名字 |
| `function.name` | **Spring Cloud Function** 的 function 名 |

##### 6.31.24 Mvc Handler Interceptor Span（p87）

| 项 | 内容 |
|---|---|
| 描述 | 围绕 **`HandlerInterceptor`** 的 span。**会 continue 当前 span 并给它打 tag** |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.web.mvc.SleuthMvcSpan` |

**Table 30. Tag Keys**

| Name | Description |
|---|---|
| `mvc.controller.class` | 原文："Class name where a method got annotated with **`@Scheduled`**" |
| `mvc.controller.method` | 原文："Method name that got annotated with **`@Scheduled`**" |

> [!warning] 原文笔误（显式标注）
> 这是 **MVC** span，tag 描述却写成 "annotated with **`@Scheduled`**"（应为 **`@Controller`/`@RequestMapping` 之类的 MVC 注解**）。
> 对比 6.31.39 的 `mvc.controller.class` 描述为 "Name of the class that is processing the request" —— **后者才是正确语义**。

##### 6.31.25 Quartz Trigger Span（p87–p88）

| 项 | 内容 |
|---|---|
| 描述 | **trigger 被触发并完成**时创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.quartz.SleuthQuartzSpan` |

**Table 31. Tag Keys**

| Name | Description |
|---|---|
| `quartz.trigger` | **trigger** 的名字 |

##### 6.31.26 R2dbc Query Span（p88）

| 项 | 内容 |
|---|---|
| 描述 | 原文写 "**Span created on the Kafka consumer side**" |
| Span 名 | **`query`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.r2dbc.SleuthR2dbcSpan` |
| 前缀要求 | ⚠️ **`r2dbc.`** 前缀 |

**Table 32. Tag Keys**

| Name | Description |
|---|---|
| `r2dbc.connection` | **R2DBC connection** 名 |
| `r2dbc.query[%s]` | **R2DBC query** 名（`%s` 运行时解析） |
| `r2dbc.thread` | **R2DBC thread** 名 |

> [!warning] 原文笔误（显式标注）
> 这是 **R2DBC** span，描述却写成 **"on the Kafka consumer side"** —— 与 6.31.20/6.31.22 相同的复制粘贴错误。正确语义为 **执行 R2DBC 查询时**。

##### 6.31.27 Rsocket Requester Span（p88）

| 项 | 内容 |
|---|---|
| 描述 | 原文写 "**Span created on the RSocket responder side**" |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.rsocket.SleuthRSocketSpan` |
| 前缀要求 | ⚠️ **`rsocket.`** 前缀 |

**Table 33. Tag Keys**

| Name | Description |
|---|---|
| `rsocket.request-type` | 原文："**Name of the R2DBC thread**" |
| `rsocket.route` | **RSocket route** 的名字 |

> [!warning] 原文错误（两处，显式标注）
> 1. 标题是 **Requester**，描述却写 **"on the RSocket responder side"**（与 6.31.28 相同）—— 应为 **requester side**。
> 2. `rsocket.request-type` 的描述写成 **"Name of the R2DBC thread"** —— **从 6.31.26 的 `r2dbc.thread` 复制错了**。

##### 6.31.28 Rsocket Responder Span（p88–p89）

| 项 | 内容 |
|---|---|
| 描述 | **在 RSocket responder 端**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.rsocket.SleuthRSocketSpan` |

> [!note] 原文未给出 Tag / Event 表（6.31.28 无表格）。

##### 6.31.29 Rx Java Trace Action Span（p89）

| 项 | 内容 |
|---|---|
| 描述 | 原文："Span that wraps a **Rx Java .**"（句末缺词） |
| Span 名 | **`rxjava`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.rxjava.SleuthRxJavaSpan` |

**Table 34. Tag Keys**

| Name | Description |
|---|---|
| `thread` | **线程名** |

> [!warning] 原文缺失（显式标注）
> 描述句 "Span that wraps a Rx Java ." **末尾明显缺词**，结合 6.13 可知应为 **RxJava 的 `Action0`**（被包装成 `TraceAction`）。

##### 6.31.30 Scheduled Annotation Span（p89）

| 项 | 内容 |
|---|---|
| 描述 | 原文："Span that wraps a **annotated method**"（缺注解名）。**要么创建新 span，要么 continue 已有 span** |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.scheduling.SleuthSchedulingSpan` |

**Table 35. Tag Keys**

| Name | Description |
|---|---|
| `class` | 被 **`@Scheduled`** 标注的方法所在的类名 |
| `method` | 被 **`@Scheduled`** 标注的方法名 |

> [!warning] 原文缺失 + 与 6.2.2 的矛盾（显式标注）
> 1. 描述句 "wraps a annotated method" 缺注解名，由 tag 表可知应为 **`@Scheduled`**。
> 2. 6.2.2 正文说 **`@Scheduled` 会创建一个新 span**；本节却说 "**Either creates a new span or continues an existing one**"。
>    另 3.2 说 `@Scheduled` 的 span 名是"**类的 simple name**"，而本节 Span 名是 **`%s`（动态）**。
>    **三处表述不一致**，实战以实际输出为准。

##### 6.31.31 Security Context Change（p89–p90）

| 项 | 内容 |
|---|---|
| 描述 | 表示**在当前 span 期间发生了 `SecurityContextChangedEvent`** |
| Span 名 | **`Security Context Change`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.security.SleuthSecuritySpan` |

**Table 36. Event Values**

| Name | Description |
|---|---|
| `Authentication cleared %s` | 当 `Authentication` 对象**被从 `SecurityContext` 移除**时创建 |
| `Authentication replaced %s` | 当 `Authentication` 对象**被替换成新的**时创建 |
| `Authentication set %s` | 当 `Authentication` 对象**被加入 `SecurityContext`** 时创建 |

> [!note] 与 6.21 的对应
> 6.21 说 `SecurityContextChangedListener` 会在上下文变化时**在当前 span 上标注一个 event** —— 这里列出了**那三种具体事件名**。

##### 6.31.32 Session Create Span（p90）

| 项 | 内容 |
|---|---|
| 描述 | **需要创建新 session 时**创建的 span |
| Span 名 | **`session.create`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.session.SleuthSessionSpan` |

##### 6.31.33 Session Delete Span（p90）

| 项 | 内容 |
|---|---|
| 描述 | **session 被删除时**创建的 span |
| Span 名 | **`session.delete`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.session.SleuthSessionSpan` |

##### 6.31.34 Session Find Span（p90–p91）

| 项 | 内容 |
|---|---|
| 描述 | **查找（searched for）一个新 session 时**创建的 span |
| Span 名 | **`session.find`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.session.SleuthSessionSpan` |
| 前缀要求 | ⚠️ **`session.`** 前缀 |

**Table 37. Tag Keys**

| Name | Description |
|---|---|
| `session.index.name` | **原文此处描述为空**（缺失） |

> [!warning] 原文缺失（如实标注）
> Table 37 只列出了 tag 名 **`session.index.name`**，**没有任何描述文字**。此处如实标注为原文缺失，不做编造。

##### 6.31.35 Session Save Span（p91）

| 项 | 内容 |
|---|---|
| 描述 | **一个新 session 被保存时**创建的 span |
| Span 名 | **`session.save`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.session.SleuthSessionSpan` |

> [!note] Session 四个 span：`session.create` / `session.delete` / `session.find` / `session.save`，只有 **`find`** 带 tag 表（`session.index.name`）。

##### 6.31.36 Task Execution Listener Span（p91）

| 项 | 内容 |
|---|---|
| 描述 | 在 **task 的生命周期内**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.task.SleuthTaskSpan` |

##### 6.31.37 Task Runner Span（p91）

| 项 | 内容 |
|---|---|
| 描述 | **执行 task runner 时**创建的 span |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.task.SleuthTaskSpan` |

> [!note] 与 6.19 的对应
> 6.19 说埋点 **`TaskExecutionListener`** 与 **`CommandLineRunner` / `ApplicationRunner`** —— 正好对应 6.31.36（listener 生命周期）和 6.31.37（runner 执行）。

##### 6.31.38 Tx Span（p91–p92）

| 项 | 内容 |
|---|---|
| 描述 | **当之前不存在事务时**创建的 span。**如果已有事务，我们会 continue 它，除非 propagation 要求新建** |
| Span 名 | **`tx`** |
| 所在类 | `org.springframework.cloud.sleuth.instrument.tx.SleuthTxSpan` |
| 前缀要求 | ⚠️ **`tx.`** 前缀 |

**Table 38. Tag Keys**

| Name | Description |
|---|---|
| `tx.isolation-level` | 事务**隔离级别** |
| `tx.name` | 事务**名** |
| `tx.propagation-level` | 事务**传播级别** |
| `tx.read-only` | 事务**是否只读** |
| `tx.timeout` | 事务**超时** |
| `tx.transaction-manager` | **`TransactionManager`** 的名字 |

> [!note] 与 6.20 的对应
> 6.20 说"**每当新事务被创建时创建一个 span**"；本节补充了完整语义：**已有事务则 continue**（除非传播行为要求新建）。这解释了为什么嵌套事务通常只看到一个 `tx` span。

##### 6.31.39 Web Filter Span（p92）

| 项 | 内容 |
|---|---|
| 描述 | 围绕 **`WebFilter`** 的 span。**会 continue 当前 span，或创建一个新的 span 并给它打 tag** |
| Span 名 | `%s`（动态） |
| 所在类 | `org.springframework.cloud.sleuth.instrument.web.SleuthWebSpan` |

**Table 39. Tag Keys**

| Name | Description |
|---|---|
| `http.status_code` | **响应状态码** |
| `mvc.controller.class` | **处理该请求的类**名 |
| `mvc.controller.method` | **处理该请求的方法**名 |

> [!note] 与 6.31.24 对比（同名 tag 的正确描述在这里）

| tag | 6.31.24（Mvc Handler Interceptor）描述 | 6.31.39（Web Filter）描述 |
|---|---|---|
| `mvc.controller.class` | "Class name where a method got annotated with `@Scheduled`" ❌ | "Name of the class that is processing the request" ✅ |
| `mvc.controller.method` | "Method name that got annotated with `@Scheduled`" ❌ | "Name of the method that is processing the request" ✅ |

> [!info] 建议复习原书表格：6.31 全节 39 张表（Table 1–39，p76–92）
> 一句话概括：这是 Sleuth **全部内置 span 的名称 / 所在类 / 允许 tag / 允许 event 的自动导出字典**；
> 核心结论是**span 名大量使用 `%s` 动态占位（运行时解析），而 tag 有严格的前缀命名空间**（`jdbc.` / `kafka.` / `cassandra.` / `r2dbc.` / `rsocket.` / `session.` / `tx.`），**自定义 tag 不带前缀就不会被识别**。

> [!question] 自测
> 1. Kafka producer span 和 consumer span 的名字分别是什么？tag 有何差异？
> 2. 哪些 span 的 tag 必须带前缀？举出至少 5 个前缀。
> 3. `deployer` 系列的 6 个 span 名分别是什么？哪个多了额外 tag？
> 4. 为什么嵌套事务通常只看到一个 `tx` span？

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Sleuth 3.1.x 支持 Spring Boot 3.x 吗？它的核心后来迁到了哪个项目？最后一个 minor 版本是多少？
> 2. Dapper 术语里，Span 和 Trace 分别是什么？`sr - cs`、`ss - sr`、`cr - cs` 各算什么耗时？
> 3. 用 `Tracer` 手工建 span 的完整 7 步是什么？其中 `end()` 为什么必须放 `finally`？
> 4. span 名超过多少字符会被截断？为什么原文强调名称必须 low cardinality？
> 5. `continue span` 与 `create with explicit parent` 的区别是什么？子 span 的 tag 会出现在父 span 上吗？
> 6. `@NewSpan` 同时加在接口和实现方法上时，谁胜出？`@ContinueSpan(log="xxx")` 会产生哪三个事件？
> 7. `@SpanTag` 解析 tag 值的三种方式与优先级是什么？SPEL 表达式有什么安全限制？
> 8. 默认的上下文传播格式是什么？traceId/spanId 的编码形态是什么（UUID 还是小写 hex）？Brave 支持哪几种 propagation type？
> 9. **采样只影响什么、不影响什么**？（提示：日志里 traceId 会不会因为不采样而消失）
> 10. Baggage 与 Tag 的 5 点区别是什么？为什么默认情况下**搜不到** baggage？
> 11. baggage 配了 `correlation-fields` 后，为什么当前 span 的 MDC 里可能看不到？怎么立刻生效？
> 12. 想把 baggage 变成可搜索的 tag，要配哪个属性？想彻底关掉这个功能呢？
> 13. Brave 的 HTTP client/server sampler bean 名分别是什么？`SamplerFunction` 返回 `null` 是什么意思？
> 14. 强制单条请求被采样：HTTP 场景和 messaging 场景分别设置哪个头、什么值？
> 15. sampler 的 refresh scope 可能引发什么问题？两种解法是什么？
> 16. `spring.sleuth.sampler.rate` 与 `probability` 的区别？为什么 rate 有"突发保护"？`probability` 的精度限制是什么？
> 17. 上报 Zipkin 需要加哪个依赖？3.0.0 起哪个 starter 被移除了？classpath 上同时有 web/rabbit/kafka 时怎么办？
> 18. `spring.zipkin.baseUrl` 走服务发现和"用服务发现定位 host"分别是哪两个属性？别搞混。
> 19. 日志里的 `[appname,traceId,spanId,true]` 四段分别是什么？第 4 段 `true` 意味着什么？
> 20. 为什么自己配了 `logging.pattern.level` 后，日志里的 traceId 消失了？
> 21. JSON 日志里 traceId/spanId 是从哪里取的？写出 Logback 里的两个关键占位符。
> 22. `/actuator/traces` 端点的 GET 与 POST 行为有何区别？队列大小用什么属性配？
> 23. 为什么 `new RestTemplate()` 不会有链路？这与 Sleuth 的什么机制有关？
> 24. 自定义传播机制时，`spring.sleuth.propagation.type` 设成什么？`Propagation.Factory` 要实现哪四个方法？
> 25. `@Async`、`@Scheduled`、线程池、RPC（Dubbo）、Reactor 这五种场景下，traceId 丢失/异常的典型原因与修复手段分别是什么？

## 相关笔记

- **链路追踪**
- **Span**
- **Trace**
- **B3传播**
- **采样**
- **Baggage**
- **Tag**
- **Brave**
- **Zipkin**
- [[OpenTracing]]
- **MDC**
- **RestTemplate**
- **WebClient**
- **OpenFeign**
- [[gRPC]]
- [[Dubbo]]
- [[Redis]]
- [[MongoDB]]
- **R2DBC**
- **W3C**
- **Spring Cloud**
- [[可观测性]]

