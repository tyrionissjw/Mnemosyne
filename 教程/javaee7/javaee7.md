---
type: review-note
tags:
  - JavaEE
  - JakartaEE
  - Servlet
  - JSR352
  - SpringSecurity
  - 复习笔记
rating: 4
source_chars: 5097
status: 精读完成
---

# Java EE 综合笔记：Web 注解 / 批处理 / 调度 / 安全

> [!abstract] 主线
> 本笔记合并 5 篇 Baeldung 风格的 Java EE 教程语料，覆盖 **四条互相独立又同属 Java EE 容器的能力线**：
> ① **Web 层注解化**（Servlet 3.1 的 `@WebServlet` / `@WebInitParam` / `@WebFilter` / `@WebListener` / `@MultipartConfig`）——用注解替代 `web.xml`；
> ② **批处理**（**JSR 352**）——以 `Job → Step → Chunk/Batchlet` 模型组织大规模离线任务，并支持 checkpoint、异常处理、多 step 编排（flow/decision/split）与停止重启；
> ③ **容器调度**（`TimerService` / `@Schedule`）——programmatic timer 与 automatic timer 两条路，固定延迟、固定频率、初始延迟、Cron 四种表达；
> ④ **安全**——用 **Spring Security** 保护既有 Java EE 应用（Java 配置 + XML 配置两条路），以及 **Java EE 8 Security API** 的三个核心接口（`HttpAuthenticationMechanism` / `IdentityStore` / `SecurityContext`）把认证机制从 `web.xml` 搬到代码里。
>
> 一句话记忆：**注解替代描述符（Web），模型替代脚本（批处理），容器替代 Quartz（调度），接口替代配置（安全）**。

> [!info] 语料与编号说明
> - 本笔记由 4 个 `MEMBER` 语料合并而成，其中「Securing Java EE with Spring Security」语料内部另含一篇 **《Java EE 8 Security API》**，故全篇共 **5 篇原文**。
> - 原文为**纯文本抽取**（无 `<<<PAGE n>>>` 页码标记），因此**不标注页码**。
> - 原文编号存在**跳跃与缺节**（篇一缺 7、篇二缺 9、篇三缺 1、篇四缺 1、篇五齐全），本笔记**原样保留跳跃编号**并在对应位置给出 `> [!warning] 原文编号跳跃` 说明，不擅自重排。

## 本文导航

| 篇 | 主题 | 核心考点 | 关键类型 / 注解 |
|---|---|---|---|
| 篇一 | Java EE Web 相关注解 | Servlet 3.1 注解化部署 | `@WebServlet` `@WebInitParam` `@WebFilter` `@WebListener` `@MultipartConfig` |
| 篇二 | Java EE 7 批处理（JSR 352） | Chunk 三步、checkpoint、编排、重启 | `ItemReader/Processor/Writer` `Batchlet` `JobOperator` `Decider` |
| 篇三 | Java EE 中的调度 | 两类 timer、四种时间表达 | `TimerService` `@Schedule` `@Timeout` `@PostConstruct` |
| 篇四 | 用 Spring Security 保护 Java EE | Java 配置 + XML 配置双路径 | `WebSecurityConfigurerAdapter` `HttpSecurity` `SecurityWebApplicationInitializer` |
| 篇五 | Java EE 8 Security API | 认证机制接口化 | `HttpAuthenticationMechanism` `IdentityStore` `SecurityContext` `@ServletSecurity` |

---

# 篇一 A Guide to Java EE Web-Related Annotations

> [!abstract] 篇一主线
> 讲 **Java EE 7 中 Servlet API 3.1 的注解**：用 5 个注解把 `web.xml` 里的 `servlet / init-param / filter / listener / multipart-config` 声明搬进 Java 类上。

## 1. 概述

- 本篇聚焦 **Java EE 7 中 Servlet API 3.1 的注解**。
- 背景：Servlet 3.0 起引入一批"web 注解"，使 `web.xml` 从**必需**变为**可选**（"web.xml 片段/零描述符"部署）。[[Servlet]] 类可以自描述自己的 URL 映射、初始化参数、启动顺序等。

> [!note] 补充（语料未展开，用于复习定位）
> Servlet API 3.1 相对 3.0 的两个标志性新增能力是 **非阻塞 I/O**（`ReadListener` / `WriteListener`）与 **HTTP 协议升级**（`HttpUpgradeHandler`）。本篇只讲**注解**部分，不涉及这两项。

> [!tip] 为什么值得记
> 注解化部署的价值在于：**部署描述与代码同源**。改 URL 映射不用再改 `web.xml`，避免"改了类忘了改配置"的经典故障。

## 2. Web Annotations

本篇依次讲解的 5 个注解：

| 序号 | 注解 | 替代的 `web.xml` 元素 | 作用对象 |
|---|---|---|---|
| 3 | `@WebServlet` | `<servlet>` + `<servlet-mapping>` | Servlet 类 |
| 4 | `@WebInitParam` | `<init-param>` | 作为 `@WebServlet` / `@WebFilter` 的 `initParams` 属性值 |
| 5 | `@WebFilter` | `<filter>` + `<filter-mapping>` | Filter 类 |
| 6 | `@WebListener` | `<listener>` | 监听器类 |
| 8 | `@MultipartConfig` | `<multipart-config>` | Servlet 类 |

> [!warning] 原文编号跳跃
> 原文在 `6.` 之后直接跳到 `8.`，**缺第 7 节**。本笔记保留原编号 `8.`，不改写为 `7.`。

## 3. @WebServlet

**将 Java class 声明为一个 Servlet**（[[Servlet]]）。

> [!note] 补充 · 核心 API 速查表
> ```java
> @WebServlet(
>     name = "myServlet",            // 覆盖默认 name
>     urlPatterns = {"/a", "/b"},    // 或等价的 value = {"/a"}
>     loadOnStartup = 1,             // ≥0 表示容器启动时即实例化
>     initParams = { @WebInitParam(name = "k", value = "v") },
>     asyncSupported = true,
>     description = "..."
> )
> public class MyServlet extends HttpServlet { ... }
> ```
> 上表属性为 Servlet 3.1 规范定义的标准属性集合（语料只点名了 `name` 与 `initParams`，其余为补充）。

### 3.1. Using Attributes of @WebServlet Annotation

- 语料强调的一条：**`name` 属性覆盖默认的 class 全路径名作为 name**。
- 即：不写 `name` 时，容器用 Servlet 类的**完全限定类名**作为该 Servlet 的注册名；写了 `name` 就以注解值为准。

> [!tip] 考点
> `name` 的**默认值 = 类的全限定名**；显式 `name` 会**覆盖**它。这一条是面试里区分"注解默认值"与"描述符默认值"的常见切入点。

> [!note] 补充
> `value` 与 `urlPatterns` 互为别名，**不能同时指定**，否则部署失败；`loadOnStartup` 默认 `-1`（首次请求时才实例化）。

## 4. @WebInitParam

- **该注解用于 `@WebServlet` 的属性 `initParams`，表示 servlet 的初始化参数。**
- 语义等价于 `web.xml` 中的：
  ```xml
  <init-param>
      <param-name>...</param-name>
      <param-value>...</param-value>
  </init-param>
  ```

> [!note] 补充
> 读取方式：`GenericServlet#getInitParameter(String name)`，或 `getServletConfig().getInitParameter(...)`。
> 初始化参数**只对当前 Servlet 可见**，与 `ServletContext` 级的 `<context-param>` 不同——后者全局共享。

> [!warning] 易混点
> - `@WebInitParam` **不能单独标注在类上**，它只能作为 `@WebServlet(initParams = {...})` / `@WebFilter(initParams = {...})` 的**成员值**出现。
> - 它与 `@WebServlet(name=...)` 的 `name` 不是一回事：后者是 Servlet 的**注册名**，前者是**业务参数**。

## 5. @WebFilter

- 用于把一个类声明为**过滤器**（**过滤器**），拦截请求/响应做统一处理（编码、鉴权、日志、压缩等）。

> [!note] 补充 · 核心 API 速查表
> ```java
> @WebFilter(
>     filterName = "encodingFilter",
>     urlPatterns = {"/*"},
>     servletNames = {"myServlet"},        // 与 urlPatterns 二选一语义
>     dispatcherTypes = {DispatcherType.REQUEST, DispatcherType.FORWARD},
>     initParams = { @WebInitParam(name = "encoding", value = "UTF-8") },
>     asyncSupported = true
> )
> public class MyFilter implements Filter { ... }
> ```
> 语料对 `@WebFilter` 只给了一句标题性说明，未展开属性；上表为补充。

> [!tip] 复习提示
> `dispatcherTypes` 决定过滤器拦截哪些**分派类型**（`REQUEST` / `FORWARD` / `INCLUDE` / `ERROR` / `ASYNC`）。默认值只含 `REQUEST`，这是"为什么 FORWARD 时过滤器没生效"的高频原因。

## 6. @WebListener

- **控制一个 servlet 的请求什么时候被初始化或者被更改，此时使用该注解。**
- **使用时，需要继承如下其中一个或多个接口**（监听器接口族）：

> [!note] 补充 · 需实现的接口清单
> | 接口 | 监听的生命周期事件 |
> |---|---|
> | `ServletContextListener` | Web 应用启动 / 关闭（`contextInitialized` / `contextDestroyed`） |
> | `ServletContextAttributeListener` | application 域属性的增 / 删 / 改 |
> | `ServletRequestListener` | 请求的创建 / 销毁 |
> | `ServletRequestAttributeListener` | request 域属性的增 / 删 / 改 |
> | `HttpSessionListener` | Session 创建 / 销毁 |
> | `HttpSessionAttributeListener` | session 域属性的增 / 删 / 改 |
> | `HttpSessionIdListener` | Session ID 变更（3.1 新增） |

> [!tip] 用法规则
> 一个类可以同时实现多个上述接口，容器会按接口分别回调；标注 `@WebListener` 后**无需**在 `web.xml` 中写 `<listener>`。

> [!warning] 原文表述提醒
> 原文写"控制一个 servlet 的请求什么时候被初始化或者被更改"，语义更准确的表达是"监听 **ServletContext / request / session 及其属性**的创建、销毁与变更事件"。复习时按后者理解。

## 8. @MultipartConfig

- **用于注释一个 servlet 来处理 `multipart/form-data` 请求。**
- **上传的文件可使用 `Part.write()` 写入磁盘。**

> [!note] 补充 · 配套读取方式
> 在 Servlet 3.0+ 中，上传件通过 `HttpServletRequest` 获取：
> ```java
> Part filePart = request.getPart("file");   // 单文件
> filePart.write("/path/to/save");           // 落盘
> Collection<Part> parts = request.getParts(); // 多文件
> ```
> 语料只提到 `Part.write()` 落盘，未提 `getPart()` / `getParts()`，此处为补充。

### 8.1 @MultipartConfig 的属性

> [!note] 补充 · 属性速查表（语料仅列出"@MultipartConfig 的属性"标题，未给条目）
> | 属性 | 含义 | 典型用途 |
> |---|---|---|
> | `location` | 临时文件存放目录（相对容器的临时工作目录） | 指定落盘根目录 |
> | `maxFileSize` | **单个**上传文件允许的最大字节数 | 限制单文件大小 |
> | `maxRequestSize` | **整个请求**允许的最大字节数 | 限制一次多文件上传总量 |
> | `fileSizeThreshold` | 超过该阈值才写临时文件，否则驻留内存 | 平衡内存与磁盘 IO |

> [!warning] 常见坑
> 只标注 `@MultipartConfig` 但**不设 `maxFileSize` / `maxRequestSize`** 等于不设上限，等于把磁盘和内存暴露给客户端。生产环境必须显式设限，并在 `Part.write()` 前校验文件名（防止路径穿越）。

> [!question] 自测
> 1. `@WebServlet` 的 `name` 默认值是什么？显式写 `name` 会怎样？
> 2. `@WebInitParam` 能单独标注在类上吗？它出现在哪里？
> 3. 想让过滤器也拦截 `FORWARD` 转发，需要改哪个属性？
> 4. 上传文件落盘调用的是哪个方法？限制单个文件大小用哪个属性？

---

# 篇二 Java EE 7 Batch Processing

> [!abstract] 篇二主线
> **Java Batch Processing（**JSR 352**）** 是 Jakarta EE 平台的一部分，它提供一种**开发模型**去开发健壮的**批处理**系统。全篇沿"依赖 → 概念 → Chunk → Batchlet → Checkpoint → 异常 → 多 Step 编排 → 停止/重启 → 查询 → 缺点"展开。

## 1. Introduction

- **Java Batch Processing（JSR 352）是 Jakarta EE platform 的一部分。**
- 它提供一种**开发模型**去开发健壮的批处理系统。
- 关键词：`批处理`、标准化、运行在 Java EE 容器内（可复用容器的线程池、事务、安全、依赖注入）。

> [!tip] 为什么需要规范
> 没有 JSR 352 时，批处理要么自写 `main()` + `while` 循环，要么引 Spring Batch。JSR 352 的价值是把**作业模型（Job/Step/Chunk）、执行状态持久化、重启语义**标准化，任何兼容容器都能跑。

## 2. Maven Dependencies

- 对于 **JSR 352，引入它的 API 以及实现**，如 **jberet**。
- 即：**API（规范接口）+ 实现（运行时）** 两件套，与 [[JDBC]] / [[JPA]] 的引入方式同构。

> [!note] 补充 · 典型坐标形态
> ```xml
> <!-- 规范 API（编译期） -->
> <dependency>
>     <groupId>javax.batch</groupId>
>     <artifactId>javax.batch-api</artifactId>
>     <version>1.0</version>
> </dependency>
> <!-- 实现：jberet（WildFly/JBeret 生态常用），运行时提供 -->
> <dependency>
>     <groupId>org.jberet</groupId>
>     <artifactId>jberet-core</artifactId>
>     <version>...</version>
>     <scope>runtime</scope>
> </dependency>
> ```
> 语料只点名"引入 API 以及实现，如 jberet"，未给坐标字符串；上坐标为补充，实际版本以所用容器为准。

> [!warning] 依赖陷阱
> 若应用跑在**已内置批处理实现的容器**上（如 WildFly），打包时**不要**把实现一起打进 WAR，否则会出现类加载冲突；此时 API 依赖应为 `provided`。

## 3. Key Concepts

**JSR 352 的组成**（作业模型自顶向下）：

> [!note] 补充 · 组成清单（语料仅写"JSR 352 的组成"未列条目）
> | 概念 | 说明 |
> |---|---|
> | `JobOperator` | **入口 API**：启动 / 停止 / 重启 / 查询作业（由 `BatchRuntime.getJobOperator()` 获得） |
> | `Job` | 一次作业定义，由若干 `Step` / `Flow` / `Split` / `Decision` 编排而成，用 **JSL（Job Specification Language，XML）** 描述 |
> | `Step` | 作业的一个阶段，分 **chunk 型**与 **batchlet 型** |
> | `Chunk` | 面向迭代的 step：读-处理-写循环，按 `item-count` 分批提交 |
> | `ItemReader` / `ItemProcessor` / `ItemWriter` | Chunk 的三个回调接口 |
> | `Batchlet` | 面向一次性任务的 step |
> | `JobRepository` | 持久化作业执行元数据（executionId、状态、checkpoint），支撑**重启** |

> [!tip] 记忆锚
> **Job 管编排，Step 管阶段，Chunk 管循环，Repository 管状态。**

## 4. Creating a Chunk

- **Chunk 是 step 的一种。**
- **chunk 用于表示一个可以不断重复执行的操作，类似 Java Stream。**

> [!note] 补充
> "类似 Java Stream"的类比点是：**一次读一个、逐个处理、攒够一批再写**。JSL 中通过 `item-count` 决定攒多少个提交一次（构成一个事务边界）。

### 4.1. Reading Items

- **为了读取 item，需要实现 `ItemReader`。**

> [!note] 补充 · 接口形态
> ```java
> public interface ItemReader {
>     void open(Serializable checkpoint) throws Exception;
>     void close() throws Exception;
>     Object readItem() throws Exception;      // 返回 null 表示数据读完了
>     Serializable checkpointInfo() throws Exception;
> }
> ```
> `readItem()` 返回 `null` 是**数据源耗尽**的信号，Chunk 循环随即结束。

### 4.2. Processing Items

- **`processItem` 会为每个 item 单独调用一次。**
- **任何使用对某个 item 的处理返回 `null`，表示丢弃该 item。**

> [!warning] 原文笔误标注
> 原文"任何使用对某个 item 的处理返回 null"应读作"**任何情况下**，对某个 item 的处理返回 null，表示丢弃该 item"。

> [!tip] 考点
> `ItemProcessor#processItem` 返回 `null` = **过滤掉**这条数据，它不会被传给 `ItemWriter`。这是批处理里做数据清洗/过滤的标准位置。

### 4.3. Writing Items

- chunk 的第三步：**把处理后的 item 批量写出**（`ItemWriter`）。

> [!note] 补充 · 接口形态
> ```java
> public interface ItemWriter {
>     void open(Serializable checkpoint) throws Exception;
>     void close() throws Exception;
>     void writeItems(List<Object> items) throws Exception; // 批量写
>     Serializable checkpointInfo() throws Exception;
> }
> ```
> 注意签名是 `writeItems(List)` ——**批量**而非单个，这正是 chunk 的性能来源。

### 4.4. Defining a Chunk in a Job

- **将上述代码配置到 XML 中。**
- **需要将该文件放到 `META-INF/batch-jobs`（对 jar 文件），放到 `WEB-INF/classes/META-INF/batch-jobs`（对 war 文件）。**

> [!info] 部署路径对照表
> | 打包形态 | JSL（Job XML）放置目录 |
> |---|---|
> | **jar** | `META-INF/batch-jobs` |
> | **war** | `WEB-INF/classes/META-INF/batch-jobs` |

> [!warning] 高频故障点
> 作业启动时报"找不到 job XML"，九成是**放错了目录**：war 里必须是 `WEB-INF/classes/META-INF/batch-jobs/xxx.xml`，直接放 `WEB-INF/META-INF/...` 是找不到的。

- **异步执行 job**：提交后作业在容器线程里跑，调用方立即返回。
- **`BatchTestHelper` 用于等待直到 job 完成。**

> [!warning] 原文笔误标注
> 原文"BatchTestHelper 用于等待**知道** job 完成"应为"等待**直到** job 完成"。

> [!tip] 测试实践
> 因为作业是**异步**的，测试代码必须轮询 `JobExecution` 的状态（或用 `BatchTestHelper` 这类工具）等待其变为 `COMPLETED`，否则断言会在作业还没跑完时就执行——这是批处理测试最常见的"偶发失败"来源。

## 5. Creating a Batchlet

- **并不是所有的东西都完全符合迭代模型。**
- **例如，有个 task 需要调用一次、运行完成、返回退出状态即可。此时可使用 batchlet。**

> [!note] 补充 · 接口形态
> ```java
> public interface Batchlet {
>     String process() throws Exception;   // 返回值作为 step 的退出状态
>     void stop() throws Exception;
> }
> ```
> 典型用途：删除目录、调用一次外部命令、发一条通知、执行一条 DDL。

> [!tip] Chunk vs Batchlet 选型
> | 维度 | Chunk | Batchlet |
> |---|---|---|
> | 数据形态 | 大量、可迭代、需分批 | 一次性的单个动作 |
> | 事务边界 | 每个 chunk 一次提交 | 整个 step 一次 |
> | 重启粒度 | 可回到最近 checkpoint | 从头重跑 |
> | 典型场景 | 文件逐行导入、DB 分页迁移 | 清理临时文件、发邮件 |

## 6. Custom Checkpoint

- **假设 Job 执行中间出错，我们有什么方式可以从出错的地方重新开始而不是从头开始吗？**
- **可使用 checkpoints 去阶段性设置一个断点。**
- **默认，chunk 结束被设置一个 checkpoint。**
- **可以自定义 checkpoint 算法，使用继承 `AbstractCheckpointAlgorithm`。**

- **在 `processReader` 的 `read()` 方法中，使用了 `JobContext#setTransientUserData` 去保存读取 item 的数量。**
- **此时可 `JobContext#getTransientUserData` 取出，表示想每 5 个进行一次 checkpoint，即每 5 个提交一次。**

> [!warning] 原文笔误标注
> 原文"默认，**chunck** 结束被设置一个 checkpoint"中的 `chunck` 应为 `chunk`。

> [!note] 补充 · 自定义 checkpoint 的三步
> 1. 继承 `AbstractCheckpointAlgorithm`，实现 `checkpointTimeout()` / `beginCheckpoint()` / `isReadyToCheckpoint()` / `endCheckpoint()`；
> 2. 在 `isReadyToCheckpoint()` 里用 `JobContext#getTransientUserData()` 取出已读计数，判断是否达到阈值（如每 5 条）；
> 3. 在 JSL 的 `<chunk>` 上通过 `checkpoint-policy="custom"` + `<checkpoint-algorithm>` 引用该实现类。

> [!tip] 为什么用 TransientUserData
> `TransientUserData` 是**作业执行期间**的可传递状态容器：它在 chunk 之间存活，但**不需要实现 Serializable**、也不保证跨 JVM 重启后存在。用它传"读了几条"这类计数刚好。

> [!question] 自测
> checkpoint 的作用是什么？默认在什么时候打点？想改成"每 5 条打一次"要动哪两个地方？

## 7. Exception Handling

- **默认，job operator 将 job 定义为 `FAILED` 如果抛出异常。**
- **可通过如下几种方式覆盖这个默认行为：**

> [!note] 补充 · 可选的覆盖手段（语料写"如下几种方式"但条目在抽取中丢失）
> | 手段 | 语义 |
> |---|---|
> | `<skippable-exception-classes>` + `skip-limit` | 读/处理/写阶段抛出指定异常时**跳过**该条数据，累计不超过 `skip-limit` |
> | `<retryable-exception-classes>` + `retry-limit` | 抛出指定异常时**重试**该条数据，累计不超过 `retry-limit` |
> | `<no-rollback-exception-classes>` | 指定异常**不触发回滚**，已写入的部分保留 |
> | `<end on="...">` / `<fail on="...">` / `<stop on="...">` | 用退出状态决定 step 之后走向 END / FAIL / STOP |

> [!warning] 原文信息缺失标注
> 原文"可通过如下几种方式覆盖这个默认行为：如此配置后代码可通过"——**配置示例在语料抽取中丢失**，本笔记不复原具体 XML，只补出标准手段清单。

> [!tip] 复习要点
> `skip` 是"丢掉这条继续跑"，`retry` 是"这条再来一次"，`no-rollback` 是"出了这个异常别回滚已写的数据"。三者可组合，但 `skip-limit` / `retry-limit` 是**防失控的闸门**，不设限等于允许无限容错。

## 8. Executing Multiple Steps

### 8.1. Firing the Next Step

- **默认，每个 step 都是 job 中最后一个 step。**
- **为了执行多个 step，需要显式通过 `next` 属性指定下一个 step。**
- **如果没有指定，第二个 step 不执行。**

> [!warning] 原文笔误标注
> 原文"需要**显示**通过 next 属性"应为"**显式**通过 next 属性"。

> [!tip] 最重要的心智模型
> **JSL 里 step 的书写顺序 ≠ 执行顺序**。只有 `next` 属性（或 flow/decision/split 结构）才定义走向；漏写 `next`，后面的 step 永远不会被触发，且**不会报错**——这是批处理"作业跑完了但只做了第一件事"的经典事故。

### 8.2. Flows

- **一组 step 的执行可被包装为一个 flow。**
- **当流完成时，是整个流过渡到执行元素。**
- **另外，流内的元素无法转换为流外的元素。**
- **Eg：flow 中执行两个 step，然后将 flow 本身转换为一个 step。**

> [!warning] 关键约束（原文强调）
> **`flow` 内部的 step 不能用 `next` 指向 `flow` 外面的 step**。flow 的出口只有 flow 自身：flow 跑完后，由 flow 的 `next` 决定下一个执行元素。这条约束保证了 flow 可以被当作一个**黑盒单元**复用。

### 8.3. Decisions

- **同样支持 if/else 在 steps, flows, and splits。**
- **任何 decision 配置需要一个实现了 `Decider` 的类，它返回一个 `String` 表示 decision。**
- **每个 `<next>` 如同 switch 语句中的 case。**

> [!warning] 原文笔误标注
> 原文"任何 **desicsion** 配置"应为 `decision`。

> [!note] 补充 · Decider 接口形态
> ```java
> public interface Decider {
>     String decide(StepExecution[] executions) throws Exception;
> }
> ```
> 返回值（如 `"COMPLETED"` / `"FAILED"` / 自定义串）在 JSL 中与 `<next on="..." to="..."/>` 匹配，语义等同 `switch-case`。

> [!tip] 类比
> `Decider` = 作业里的 `if/else`：把"上一步跑得怎么样"翻译成一个字符串，再由 JSL 路由到不同分支。它让**批处理具备条件编排能力**。

### 8.4. Splits

- **它包装 flow 元素，用于并发执行 flow。**
- **但这样就不承诺 flow 执行顺序。**
- **但是最后定义的 step，`splitJobSequenceStep3`，会被最后执行。**

> [!info] 结构示意
> ```
> <split id="split1">
>     <flow id="flow1"> <step id="splitJobSequenceStep1"/> </flow>
>     <flow id="flow2"> <step id="splitJobSequenceStep2"/> </flow>
> </split>
> <step id="splitJobSequenceStep3"/>   <!-- split 之后，最后执行 -->
> ```

> [!warning] 语义辨析
> - `split` 内的多个 flow：**并发、无序**（不承诺谁先谁后）；
> - `split` **之后**定义的 step（示例中的 `splitJobSequenceStep3`）：必须等 split 内**全部** flow 结束后才执行，因此**它一定是最后执行的**。
> - 复习时别把"flow 之间无序"和"split 之后的 step 最后执行"混为一谈。

## 10. Stop and Restart

> [!warning] 原文编号跳跃
> 原文 `8.4` 之后直接是 `10.`，**缺第 9 节**。本笔记保留原编号。

- **从 `BatchRuntime` 获取 `JobOperator`。**
- **停止一个 job。**
- **当 job 是 `STOPPED` 状态，可重启。**

> [!note] 补充 · API 形态
> ```java
> JobOperator op = BatchRuntime.getJobOperator();
> long execId = op.start("myJob", new Properties());
> op.stop(execId);                 // 请求停止
> op.restart(execId, new Properties()); // STOPPED 状态下可重启
> ```

> [!tip] 状态机要点
> | 状态 | 含义 | 可否重启 |
> |---|---|---|
> | `STARTING` / `STARTED` | 正在启动 / 正在运行 | 否（先 stop） |
> | `STOPPING` / `STOPPED` | 正在停止 / **已停止** | **`STOPPED` 可 `restart`** |
> | `FAILED` | 失败结束 | 由实现/重启语义决定（通常也可 restart 回最近 checkpoint） |
> | `COMPLETED` | 正常结束 | 否 |

> [!warning] 易错点
> 只有走到 **`STOPPED`**（而非 `STOPPING`）才允许调用 `restart`；刚发出 stop 请求就立刻 restart 会失败，需要轮询状态确认。

## 11. Fetching Jobs

- **当 job 被提交后，batch 运行时创建一个 `JobExecution` 实例去追踪它。**
- **可以获取 `StepExecution` 通过 job executionId。**
- **每个 `StepExecution` 有信息统计执行状态。**

> [!note] 补充 · 统计信息清单
> `StepExecution` 上可读到的典型统计项：
> | 指标 | 含义 |
> |---|---|
> | `readCount` / `writeCount` | 读出 / 写出的 item 数 |
> | `commitCount` / `rollbackCount` | 提交 / 回滚次数（≈ chunk 次数） |
> | `filterCount` | 被 processor 返回 null 过滤掉的条数 |
> | `readSkipCount` / `writeSkipCount` / `processSkipCount` | 各阶段被 skip 的条数 |
> | `stepStatus` / `exitStatus` | 步骤状态 / 退出状态字符串 |

> [!tip] 运维价值
> `writeCount + filterCount == readCount`、`commitCount == ceil(readCount / item-count)` 这类等式，是验证批处理是否"真的处理完了"的最快手段。

## 12. Disadvantages

- 原文在此列出 **JSR 352 的缺点**，但**条目内容在语料抽取中丢失**，故本笔记不复原。

> [!warning] 原文信息缺失标注
> 篇二第 12 节标题为"Disadvantages"，语料未保留具体条目。按"不编造"原则不补充，仅标注缺失。

> [!question] 自测
> 1. Chunk 与 Batchlet 分别适合什么场景？
> 2. 默认 checkpoint 打在什么时候？改成每 5 条需要哪些配合？
> 3. 为什么漏写 `next` 会导致第二个 step 不执行且无报错？
> 4. `split` 内的 flow 与 `split` 之后的 step，执行顺序分别如何？

---

# 篇三 Scheduling in Java EE

> [!abstract] 篇三主线
> Java EE 的调度由 **容器提供的 timer 服务**完成，分 **programmatic timer**（代码里创建）与 **automatic timer**（注解声明）两类；时间表达有 **固定延迟、固定频率、初始延迟、Cron** 四种。

> [!warning] 原文编号跳跃
> 原文**直接从 `2.` 开始，缺第 1 节**（推测为 Overview/Introduction）。本笔记保留原编号，从 `2.` 起。

## 2. Enable Support for Scheduling

**两种类型的 timers：**

| 类型 | 定义方式 | 业务逻辑写在哪 | 何时创建 |
|---|---|---|---|
| **Programmatic timers** | timer service 可被注入到任何 Bean | 注解了 **`@Timeout`** 的方法上 | 由 Bean 中注解了 **`@PostConstruct`** 的方法初始化，或**只是调用一个方法**初始化 |
| **Automatic timers** | 声明式 | 注解了 **`@Schedule`** 或 **`@Schedules`** 的方法里 | 容器在应用部署时自动创建 |

> [!tip] 心智模型
> - **Programmatic**："我自己在启动时调 `createTimer(...)`" → 时间参数可来自配置/数据库，**运行期可变**；
> - **Automatic**："我把时间写在 `@Schedule` 里" → 部署即生效，**改时间要改代码重新部署**。

> [!note] 补充
> `@Schedules` 是 `@Schedule` 的**容器注解**，用于在同一方法上声明**多个**调度表达式（Java 注解不可重复时的标准做法）。

## 3. Schedule Task with a Fixed Delay

- **每 5 秒调度一次**（固定延迟）。

> [!note] 补充 · 语义辨析（语料只写"每 5 秒调度一次"）
> **fixed delay**：上一次执行**结束**后，再等 5 秒执行下一次。若某次执行耗时 3 秒，则实际间隔为 8 秒。
> ```java
> @Schedule(persistent = false, second = "*/5", minute = "*", hour = "*")
> public void everyFiveSeconds() { ... }
> ```

> [!warning] 易混点
> fixed **delay** 计的是"上次结束 → 下次开始"；fixed **rate** 计的是"上次开始 → 下次开始"。任务耗时波动大时，两者的实际触发次数差别很大。

## 4. Schedule Task at a Fixed Rate

- **使用 J2EE 的 `TimerService`。**
- **通过 `@Resource` 注入。**
- **并且在注解了 `@PostConstruct` 的方法中进行配置。**
- **注解了 `@Timeout` 的方法会在 timer 过期后触发。**
- **另一种实现方法是使用 scheduler。**

> [!note] 补充 · 典型写法
> ```java
> @Singleton
> @Startup
> public class MyTimerBean {
>     @Resource
>     TimerService timerService;
>
>     @PostConstruct
>     public void init() {
>         timerService.createTimer(0, 5000, null); // 初始 0ms，之后每 5000ms（fixed rate）
>     }
>
>     @Timeout
>     public void onTimeout(Timer timer) {
>         // 每次 timer 过期后触发
>     }
> }
> ```
> 上例为根据语料描述还原的**结构示意**（语料的示例代码在抽取中丢失），用于复习 API 组合方式。

> [!warning] 原文术语标注
> 原文写作 "**J2EE** 的 TimerService"，此处按语境应理解为 **Java EE** 的 `TimerService`（J2EE 为 J2EE 1.4 时期的旧称）。

> [!tip] 使用前提
> `@Resource TimerService` 只能注入到**受容器管理的 Bean** 中（`@Singleton` / `@Stateless` / `@Stateful` 等 **EJB**，或有 **CDI** 支持的组件）；`new` 出来的普通对象里注入无效。

## 5. Schedule Task with Initial Delay

- **初始化 delay 10 秒，然后每 5 秒触发一次。**

> [!note] 补充 · 语义（语料只给数值）
> | 参数 | 值 |
> |---|---|
> | 初始延迟 | 10 秒（应用启动后先等 10 秒） |
> | 之后周期 | 每 5 秒一次 |
>
> 对应 programmatic 写法：`timerService.createTimer(10_000, 5_000, null)`（第一个参数是首次过期时间，第二个是周期）。

> [!tip] 为什么需要初始延迟
> 给容器留出**完成初始化**的时间（数据源建连、缓存预热、配置加载）。否则定时任务可能在依赖还没就绪时就开跑，造成启动期报错刷屏。

## 6. Schedule Task using Cron Expressions

- 使用 **Cron 表达式**进行调度（最灵活的日历式表达）。

> [!note] 补充 · `@Schedule` 的 cron 风格字段
> ```java
> @Schedule(second = "0", minute = "0", hour = "2",
>           dayOfMonth = "*", month = "*", dayOfWeek = "*", year = "*")
> public void dailyTwoAM() { ... }
> ```
> | 字段 | 含义 | 示例写法 |
> |---|---|---|
> | `second` / `minute` / `hour` | 秒 / 分 / 时 | `"*/5"` 每 5 秒；`"0"` 整点 |
> | `dayOfMonth` | 日 | `"1"` 每月 1 号；`"Last"` 月末 |
> | `month` | 月 | `"1,6"` 一月与六月 |
> | `dayOfWeek` | 周几 | `"Mon-Fri"` 工作日；`"0-7"` 含周日到周六 |
> | `year` | 年 | `"2026"` |
> | `persistent` | 是否持久化 timer | `false` = 内存 timer，重启即失；`true` = 容器重启后补跑 |

> [!warning] 持久化陷阱
> `persistent` 默认为 **`true`**：容器停机期间错过的触发会在重启后**补跑**。对"发通知"这类任务这通常是灾难（重启后一次性补发一批）。不需要补跑的任务应显式写 `persistent = false`。

> [!question] 自测
> 1. programmatic timer 与 automatic timer 的创建时机、业务方法注解各是什么？
> 2. fixed delay 与 fixed rate 的计时起点差别？
> 3. `@Schedule` 的 `persistent` 默认是什么？会带来什么后果？

---

# 篇四 Securing Java EE with Spring Security

> [!abstract] 篇四主线
> 给**已存在的 Java EE 应用**接上 **Spring Security**：先加依赖，再写安全配置（创建 `AuthenticationManager` + 用 `SecurityWebApplicationInitializer` 挂载），最后定制规则（登录页 / 落地页 / 授权）。原文给出 **Java 配置**与 **XML 配置**两条等价路径。

> [!warning] 原文编号跳跃
> 原文**直接从 `2.` 开始，缺第 1 节**。本笔记保留原编号。

## 2. Maven Dependencies

- 引入 Spring Security 相关依赖（`spring-security-web` / `spring-security-config` 等）。

> [!note] 补充 · 典型坐标（语料未保留具体字符串）
> ```xml
> <dependency>
>     <groupId>org.springframework.security</groupId>
>     <artifactId>spring-security-web</artifactId>
>     <version>${spring-security.version}</version>
> </dependency>
> <dependency>
>     <groupId>org.springframework.security</groupId>
>     <artifactId>spring-security-config</artifactId>
>     <version>${spring-security.version}</version>
> </dependency>
> ```
> 上坐标为补充；实际版本需与所用 Spring 版本对齐。

> [!warning] 版本陷阱
> `spring-security-web` 与 `spring-security-config` **必须同版本**，否则 `WebSecurityConfigurerAdapter` / `HttpSecurity` 的类签名会对不上，表现为启动期的 `NoSuchMethodError`。

## 3. Security Configuration

- **需要搭建 security 配置为存在的 Java EE 应用。**
- **在 `configure` 方法中，创建一个 `AuthenticationManager`；为了简单，该例子使用了内存验证。**
- **接下来，通过集成 security 到已经存在的系统中，通过 `SecurityWebApplicationInitializer`，该类确保 `SpringSecurityConfig` 在应用启动的时候加载。**
- **以上就是一个基本的 Spring security 实现：Spring 会要求校验所有的请求和路由通过该 security config。**

> [!note] 补充 · 结构示意（语料示例代码在抽取中丢失，此处按描述还原骨架）
> ```java
> @EnableWebSecurity
> public class SpringSecurityConfig extends WebSecurityConfigurerAdapter {
>
>     @Override
>     protected void configure(AuthenticationManagerBuilder auth) throws Exception {
>         auth.inMemoryAuthentication()            // 内存验证：示例用，生产禁用
>             .withUser("user").password("{noop}pass").roles("USER");
>     }
> }
>
> public class SecurityWebApplicationInitializer
>         extends AbstractSecurityWebApplicationInitializer {
>     // 确保 SpringSecurityConfig 随应用启动被加载
>     public SecurityWebApplicationInitializer() {
>         super(SpringSecurityConfig.class);
>     }
> }
> ```

> [!tip] 关键角色
> | 角色 | 作用 |
> |---|---|
> | `WebSecurityConfigurerAdapter` | 配置入口，重写 `configure(AuthenticationManagerBuilder)` 管"**谁是谁**"，重写 `configure(HttpSecurity)` 管"**谁能访问什么**" |
> | `AuthenticationManager` | 认证入口，示例中用内存实现 |
> | `SecurityWebApplicationInitializer` | 把 Spring Security 的过滤器链**挂到 Servlet 容器**上，保证应用启动时加载 `SpringSecurityConfig` |

> [!warning] 默认行为很强
> 只做上面这一步，**Spring 会要求校验所有的请求和路由**——即全站需要认证。这意味着静态资源（css/js/图片）也会被拦截，通常下一步就要配 `permitAll()` 放行。

## 4. Configuring Security Rules

- **通过覆盖 `WebSecurityConfigurerAdapter` 的 `configure(HttpSecurity http)` 方法，可定制化 Spring Security。**
- **下面代码允许匿名访问 `/auth/login`，对其他 URL 需要校验。**

> [!note] 补充 · 结构示意
> ```java
> @Override
> protected void configure(HttpSecurity http) throws Exception {
>     http.authorizeRequests()
>             .antMatchers("/auth/login").permitAll()   // 匿名可访问
>             .anyRequest().authenticated()             // 其余需认证
>         .and()
>             .formLogin();
> }
> ```

> [!tip] 规则顺序决定一切
> `antMatchers(...)` 的规则按**书写顺序**匹配，第一条命中即生效。把 `anyRequest().authenticated()` 写在最前面，后面的 `permitAll()` 就永远不生效——这是"配了白名单却不生效"的头号原因。

### 4.1. Custom Login Page

- **如下代码定制化登录页面，否则 Spring 默认使用 `/login` 作为登录页面。**
- Login page（原文在此标注了登录页面示例）。

> [!note] 补充
> ```java
> .formLogin().loginPage("/auth/login")   // 自定义登录页，默认是 /login
> ```
> 自定义后，**登录表单的提交地址也要指向该页**（`loginProcessingUrl`），且该地址必须 `permitAll()`，否则会出现"登录请求被重定向回登录页"的死循环。

### 4.2. Custom Landing Page

- **一旦登录成功，Spring Security 会转向应用的根目录。**
- **通过如下代码覆盖转向的目录。**
- **类似，也可指定登录失败转向页面。**

> [!note] 补充
> | 场景 | 配置项 | 默认行为 |
> |---|---|---|
> | 登录成功 | `defaultSuccessUrl(...)` / `successForwardUrl(...)` | 转向应用根目录 `/` |
> | 登录失败 | `failureUrl(...)` / `failureForwardUrl(...)` | 回登录页带 `?error` |

> [!warning] 易错点
> 默认的"转向根目录"行为常常不是你想要的：用户从 `/home/admin` 被拦截后登录，若配的是强制跳转固定页，就会丢失原本想去的 URL。需要"回到原页面"时用 `defaultSuccessUrl` 的**第二个参数 `true`**（始终跳转）与 `false`（优先回原页）区分。

### 4.3. Authorization

- **可以通过角色限制对 URL 的访问。**
- **以下代码：如果是非 `ADMIN` 角色访问 `/home/admin*`，会被拒绝。**
- **也可在 JSP 页面上做类似事情，需要加入 spring security 的 tag。**

> [!note] 补充
> ```java
> .antMatchers("/home/admin*").hasRole("ADMIN")   // 仅 ADMIN 可访问
> ```
> JSP 侧需要引入 Spring Security 的标签库，用 `<sec:authorize access="hasRole('ADMIN')">` 包裹需要按角色显示的片段。

> [!tip] 两层防护
> | 层 | 手段 | 解决什么 |
> |---|---|---|
> | **URL 层**（本篇 4.3） | `antMatchers(...).hasRole(...)` | 防止**直接敲地址**访问 |
> | **视图层**（JSP tag） | `<sec:authorize>` | 防止**渲染出**用户无权操作的按钮/菜单 |
>
> 二者**都要做**：只做视图层等于"藏了门但没锁门"；只做 URL 层则界面体验差（点进去才报 403）。

## 5. Spring Security XML Configuration

XML 路线与 Java 配置**等价**，适合已有 XML 配置体系的项目。原文给出的步骤：

1. **首先，需要创建 `security.xml` 在 `web/WEB-INF/spring` 目录下。**
2. **定义 authentication manager and authentication provider.**
3. **通过如下方式为 password 加密。**
4. **加入 security rule 以及控制访问。**
5. **`auto-config='true'` 可以启动一些默认配置**：对如下例子来说，`/login` and `/logout` 会是用于 user 登录和登出的 URL。
6. **`<form-login default-target-url="/secure.jsp" />` 表明会使用 form login，并且设置 `/secure.jsp` 作为登录成功的 URL。**
7. **将 `security.xml` 集成到 `web.xml`。**

> [!info] XML 配置项对照表
> | XML 元素 / 属性 | 等价的 Java 配置 |
> |---|---|
> | `<authentication-manager>` + `<authentication-provider>` | `configure(AuthenticationManagerBuilder)` |
> | 密码加密（`<password-encoder>`） | `PasswordEncoder` Bean |
> | `<intercept-url pattern=... access=...>` | `antMatchers(...).hasRole(...)` |
> | `auto-config='true'` | 启用表单登录、登出、匿名等默认过滤器 |
> | `<form-login default-target-url="/secure.jsp" />` | `defaultSuccessUrl("/secure.jsp")` |
> | `web.xml` 中引入 `security.xml` | `SecurityWebApplicationInitializer` |

> [!warning] `auto-config='true'` 的代价
> 它**顺手启用一批默认配置**（自动生成 `/login`、`/logout` 端点与基础过滤器链）。学习阶段方便，生产环境应显式声明每个元素，否则"为什么多了个 /logout"会变成排查难题。

> [!tip] 双路径对比
> | 维度 | Java 配置 | XML 配置 |
> |---|---|---|
> | 类型安全 | 编译期可查 | 写错只在启动期暴露 |
> | 条件化 | 可用 `if` / `@Profile` | 需靠文件拆分 |
> | 与遗留系统契合 | 新项目更自然 | 已有 `web.xml` 体系更平滑 |
> | 本篇示例落点 | `WebSecurityConfigurerAdapter` | `WEB-INF/spring/security.xml` |

> [!question] 自测
> 1. `configure(AuthenticationManagerBuilder)` 与 `configure(HttpSecurity)` 各管什么？
> 2. `SecurityWebApplicationInitializer` 的作用是什么？不写会怎样？
> 3. `auto-config='true'` 默认生成哪两个 URL？
> 4. URL 层授权与 JSP tag 授权为什么要都做？

---

# 篇五 Java EE 8 Security API

> [!abstract] 篇五主线
> Java EE 8 Security API 把**认证机制**从 `web.xml` 描述符里搬到代码中，核心是三个接口：**`HttpAuthenticationMechanism`**（怎么认证）、**`IdentityStore`**（用户数据从哪来）、**`SecurityContext`**（认证结果与编程式入口）。容器已内置 Basic、Form、Custom Form 三种实现。

## 1. 概述

- **Java EE 8 API 的三个核心：**

> [!note] 补充 · 三核心清单（语料标题下条目在抽取中丢失）
> | 核心接口 | 职责 | 一句话 |
> |---|---|---|
> | **`HttpAuthenticationMechanism`** | **HTTP 认证机制** | 定义"客户端与服务端如何交换凭据"（Basic / Form / 自定义） |
> | **`IdentityStore`** | **身份存储** | 定义"用户与角色数据在哪"（数据库 / LDAP / 内存） |
> | **`SecurityContext`** | **安全上下文** | 提供编程式认证入口与"当前用户是谁"的查询 |

> [!tip] 记忆锚
> **机制（怎么问）→ 存储（怎么查）→ 上下文（怎么用）。** 三者解耦是 Java EE 8 安全 API 相对 Java EE 7（认证方式写死在 `web.xml` 的 `<login-config>`）的最大改进。

## 2. Maven Dependencies

- **可以用 server 提供的实现，或者显式指定一个。**

> [!info] 两条引入路线
> | 路线 | 做法 | 适用场景 |
> |---|---|---|
> | **2.1 Using the Server Implementation** | 只加 **API 依赖**（scope 通常为 `provided`） | 部署到已内置实现的兼容服务器 |
> | **2.2 Using an Explicit Implementation** | 先加 **API 规范依赖**，再加**一个该 API 的实现** | 服务器未提供 / 想固定实现版本 |

### 2.1. Using the Server Implementation

- **由于 server 已经提供了一个 Java EE 8 security api 的实现，因此只需要加入如下依赖**（API 依赖即可）。

> [!warning] scope 提醒
> 用服务器实现时必须用 `provided`（或等价的"不打进包"配置），否则打包进去的实现会与容器自带实现**冲突**，表现为 `ClassCastException` 或 `NoSuchMethodError`。

### 2.2. Using an Explicit Implementation

- **显式指定 API 实现。**
- **首先指定 API 规范的依赖。**
- **其次，指定一个该 API 的实现。**

> [!note] 补充 · 顺序要点
> 两步顺序不能反：**先规范、后实现**。因为实现依赖规范接口，若 POM 里实现先于规范声明（或版本不匹配），会出现编译期找不到 `HttpAuthenticationMechanism` 等类型的问题。

## 3. HTTP Authentication Mechanism

- **Java EE 8 之前，需要在 `web.xml` 配置认证机制。**
- **Java EE 8 security API 提供了一个安全认证接口 `HttpAuthenticationMechanism`，只需要提供它的实现即可。**
- **Web 容器已经提供了三种默认实现：Basic HTTP authentication, form-based authentication, and custom form-based authentication。通过以下三种方式使用。**

> [!info] 三种内置实现速查
> | 实现 | 触发方式 | 特点 |
> |---|---|---|
> | **Basic** | 响应头要求客户端送凭据，浏览器弹原生对话框 | 无登录页 UI，凭据每请求都带 |
> | **Form-based** | 容器下发登录表单页面 | 有自定义登录页，容器接管校验 |
> | **Custom Form-based** | 自建表单，代码里调 `SecurityContext.authenticate()` | 完全自控的登录流程 |

> [!tip] 演进意义
> Java EE 7：认证方式写在 `web.xml` 的 `<login-config><auth-method>` 里，要换机制就改描述符；
> Java EE 8：认证机制是**一个接口实现 + 一个注解**，可以**按 Servlet 粒度**选择，甚至一个应用里不同 Servlet 用不同机制。

### 3.1. Basic HTTP Authentication

- **可以将其注解到一个 servlet 上。**
- **使用如下方式，服务端要求客户端发送认证信息通过响应头。**
- **客户端收到响应头后，会通过 `Authorization` 请求报头发送用户名和密码，通过 `:` 分割，并且使用 Base64 加密。**
- **浏览器会弹出对话框让用户输入。**

> [!note] 补充 · 关键细节
> - 服务端用响应头 **`WWW-Authenticate: Basic realm="..."`** 索要凭据（HTTP 401）；
> - 客户端回 **`Authorization: Basic base64(username:password)`**；
> - 注意原文用词是"加密"，严格讲 **Base64 是编码不是加密**，凭据等于明文传输，**必须配合 HTTPS**。

> [!warning] 安全红线
> Basic 认证的凭据只是 Base64 编码，任何中间人都能还原。**Base64** 不提供机密性，只有 **HTTPS** 提供。生产环境禁止在 HTTP 上使用 Basic。

### 3.2. Form-based HTTP Authentication

- **可将其注解到 Servlet 上。**
- **`loginPage` 和 `errorPage` 指定登录和认证错误的转向页面。**
- **之后服务端会将含有表单页面的 login page 发送给客户端。**

> [!note] 补充
> ```java
> @FormAuthenticationMechanismDefinition(
>     loginToContinue = @LoginToContinue(
>         loginPage  = "/login.xhtml",
>         errorPage  = "/login-error.xhtml"
>     )
> )
> @WebServlet("/secure")
> public class SecureServlet extends HttpServlet { ... }
> ```
> 上例为按语料描述还原的**结构示意**（语料示例代码在抽取中丢失）。

> [!tip] 与 Basic 的区别
> Form-based 把"要凭据"这件事交给了**一个 HTML 页面**，因此可以做品牌化 UI、验证码、多语言；校验仍由**容器**完成，业务代码不感知。

### 3.3. Custom Form-based HTTP Authentication

- **不像 form-based 的认证机制，这里会使用 `SecurityContext.authenticate()` 进行后台校验。**
- **同时客户端会将信息通过 `login.xhtml` 发送给上面的 `LoginBean` 的 `login()` 方法。**

> [!note] 补充 · 流程
> ```
> login.xhtml  --提交--> LoginBean#login()
>                          |
>                          v
>              SecurityContext.authenticate(request, response, params)
>                          |
>                          v
>              成功 -> 建立会话；失败 -> 转 errorPage
> ```
> 这是与 3.2 的**分水岭**：3.2 由容器校验，3.3 由**应用代码主动调用** `SecurityContext#authenticate()`，因此可以在认证前后插入自己的逻辑（审计日志、失败计数、风控）。

### 3.4. Custom Authentication Mechanism

- **`HttpAuthenticationMechanism` 接口提供三个方法。**
- **最重要的是 `validateRequest()`，其他两个默认实现适用于大多数情况。**
- **在校验后，实现要通知 container。**

> [!note] 补充 · 三方法清单
> | 方法 | 作用 | 是否需实现 |
> |---|---|---|
> | `validateRequest(...)` | **核心**：校验当前请求，决定放行 / 挑战 / 拒绝 | **必须** |
> | `secureResponse(...)` | 在响应返回前做加固（如补安全头） | 默认实现通常够用 |
> | `cleanSubject(...)` | 请求结束后清理主体状态 | 默认实现通常够用 |

> [!tip] 返回值语义
> `validateRequest` 通过 `AuthenticationStatus`（`SUCCESS` / `SEND_CONTINUE` / `SEND_FAILURE`）告诉容器下一步：**成功放行、继续挑战（发登录页）、直接失败**。实现完成后**必须通知容器**，否则容器不知道认证结果，请求会一直悬着。

### 3.5. Enforcing Servlet Security

- **一个 web 应用可以强制进行安全约束，通过 `@ServletSecurity` 在一个 servlet 的实现上。**
- **其中，`httpMethodConstraints` 对 HTTP 的方法进行约束**，表示只有用户在允许的 role 下才能进行访问。

> [!note] 补充 · 结构示意
> ```java
> @ServletSecurity(
>     value = @HttpConstraint(rolesAllowed = {"USER"}),
>     httpMethodConstraints = {
>         @HttpMethodConstraint(value = "GET",  rolesAllowed = {"USER"}),
>         @HttpMethodConstraint(value = "POST", rolesAllowed = {"ADMIN"})
>     }
> )
> @WebServlet("/resource")
> public class ResourceServlet extends HttpServlet { ... }
> ```

> [!tip] 粒度价值
> `@ServletSecurity` 是**声明式的、按 Servlet + 按 HTTP 方法**的授权。同一 Servlet 上 `GET` 允许 `USER`、`POST` 只允许 `ADMIN` 这种"读写分离"的约束，用一行注解就表达清楚了，不需要 XML。

> [!question] 自测
> 1. Java EE 8 Security API 的三个核心接口各管什么？
> 2. Basic 认证中客户端凭据怎么编码？为什么必须上 HTTPS？
> 3. Form-based 与 Custom Form-based 的校验主体分别是谁？
> 4. `HttpAuthenticationMechanism` 三个方法里哪个是核心？`@ServletSecurity` 的 `httpMethodConstraints` 解决什么问题？

---

## 核心 API 速查表（跨篇汇总）

> [!note] 补充（汇总自本笔记 5 篇内容，便于横向复习）
> | 领域 | 入口 / 注解 | 关键方法或属性 |
> |---|---|---|
> | Web 注解 | `@WebServlet` | `name`（默认全限定类名）、`urlPatterns`、`loadOnStartup`、`initParams`、`asyncSupported` |
> | Web 注解 | `@WebInitParam` | 只能作为 `initParams` 成员；读取用 `getInitParameter()` |
> | Web 注解 | `@WebFilter` | `urlPatterns`、`servletNames`、`dispatcherTypes`（默认仅 `REQUEST`） |
> | Web 注解 | `@WebListener` | 需实现 7 个监听器接口之一或多个 |
> | 文件上传 | `@MultipartConfig` | `location`、`maxFileSize`、`maxRequestSize`、`fileSizeThreshold`；`Part.write()` 落盘 |
> | 批处理 | `BatchRuntime.getJobOperator()` | `start` / `stop` / `restart` |
> | 批处理 | `ItemReader` / `ItemProcessor` / `ItemWriter` | `readItem()` 返回 null = 读完；`processItem()` 返回 null = 丢弃；`writeItems(List)` 批量写 |
> | 批处理 | `AbstractCheckpointAlgorithm` | 自定义 checkpoint；配合 `JobContext#setTransientUserData` |
> | 批处理 | `Decider` | `decide()` 返回 String，JSL 中 `<next on=...>` 匹配 |
> | 调度 | `@Resource TimerService` | `createTimer(初始延迟, 周期, info)` |
> | 调度 | `@Schedule` / `@Schedules` / `@Timeout` | automatic timer 与 programmatic timer |
> | 安全（Spring） | `WebSecurityConfigurerAdapter` | `configure(AuthenticationManagerBuilder)` / `configure(HttpSecurity)` |
> | 安全（Spring） | `SecurityWebApplicationInitializer` | 挂载过滤器链，保证启动时加载配置 |
> | 安全（EE8） | `HttpAuthenticationMechanism` | `validateRequest()` / `secureResponse()` / `cleanSubject()` |
> | 安全（EE8） | `IdentityStore` / `SecurityContext` | 身份存储 / `authenticate()` 编程式认证 |
> | 安全（EE8） | `@ServletSecurity` | `httpMethodConstraints` 按 HTTP 方法约束角色 |

## 与同类方案对比

> [!note] 补充（用于建立知识坐标）
> | 能力 | Java EE 原生方案 | 常见替代方案 | 取舍 |
> |---|---|---|---|
> | Web 部署描述 | Servlet 注解 | `web.xml` / Spring Boot 自动配置 | 注解=同源易改；XML=集中易审计 |
> | 批处理 | JSR 352（JBeret） | Spring Batch | JSR 352=标准、容器自带；Spring Batch=生态与文档更丰富 |
> | 调度 | `TimerService` / `@Schedule` | Quartz / `@Scheduled`(Spring) | 容器 timer=零依赖但弱；Quartz=持久化、集群、错失补偿强 |
> | 安全 | Java EE 8 Security API | Spring Security / Shiro | EE8=标准轻量；Spring Security=功能最全、社区最大 |
> | 文件上传 | `@MultipartConfig` + `Part` | Commons FileUpload / Spring `MultipartFile` | 原生=零依赖；Spring=与 MVC 集成更顺 |

## 复习检查清单

> [!tip] 自检清单
> - [ ] 能说出 Servlet 3.1 的 5 个 web 注解及各自替代的 `web.xml` 元素
> - [ ] 知道 `@WebServlet` 的 `name` 默认值与覆盖规则
> - [ ] 知道 `@WebInitParam` 只能作为成员出现，不能单独标类
> - [ ] 知道 `@WebFilter` 默认只拦 `REQUEST`，`FORWARD` 需显式声明
> - [ ] 知道上传文件落盘是 `Part.write()`，限流用 `maxFileSize` / `maxRequestSize`
> - [ ] 能画出 JSR 352 的 `Job → Step →(Chunk: Reader/Processor/Writer)` 结构
> - [ ] 知道 `processItem` 返回 null 的语义是**丢弃**
> - [ ] 知道 JSL XML 在 jar / war 中的**不同**放置路径
> - [ ] 知道默认 checkpoint 打在 chunk 结束，自定义需继承 `AbstractCheckpointAlgorithm`
> - [ ] 知道漏写 `next` 会导致后续 step 静默不执行
> - [ ] 能区分 `flow`（分组）、`decision`（分支）、`split`（并发）三种编排
> - [ ] 知道 `STOPPED` 状态才可 `restart`，入口是 `BatchRuntime.getJobOperator()`
> - [ ] 能区分 programmatic timer 与 automatic timer 的创建方式与注解
> - [ ] 能区分 fixed delay、fixed rate、初始延迟、Cron 四种时间表达
> - [ ] 知道 `@Schedule` 的 `persistent` 默认 true 及补跑风险
> - [ ] 能区分 `configure(AuthenticationManagerBuilder)` 与 `configure(HttpSecurity)`
> - [ ] 知道 `SecurityWebApplicationInitializer` 的作用
> - [ ] 知道 Spring Security 有 Java 配置与 XML 配置两条等价路径
> - [ ] 能列出 Java EE 8 Security API 的三个核心接口
> - [ ] 知道 Basic 认证是 Base64 编码而非加密，必须走 HTTPS
> - [ ] 能区分 Form-based 与 Custom Form-based 的校验主体
> - [ ] 知道 `@ServletSecurity` 的 `httpMethodConstraints` 能按 HTTP 方法约束角色

> [!warning] 本篇原文编号异常总表（保留未改）
> | 篇 | 异常 | 处理 |
> |---|---|---|
> | 篇一 | `6.` 后直接 `8.`，缺第 7 节 | 保留 `8.` 并标注 |
> | 篇二 | `8.4` 后直接 `10.`，缺第 9 节 | 保留 `10.` 并标注 |
> | 篇二 | 第 12 节 Disadvantages 条目丢失 | 标注缺失，不补全 |
> | 篇三 | 从 `2.` 开始，缺第 1 节 | 保留编号并标注 |
> | 篇四 | 从 `2.` 开始，缺第 1 节 | 保留编号并标注 |
> | 篇五 | 编号完整（1 → 3.5） | 正常 |

> [!warning] 本篇原文笔误总表（原样保留并在正文标注）
> 篇一"控制一个 servlet 的请求什么时候被初始化"；篇二"chunck"（chunk）、"desicsion"（decision）、"显示通过 next"（显式）、"等待知道 job 完成"（直到）；篇三"**J2EE** 的 TimerService"（Java EE）。

## 相关笔记

- [[Java Service Provider Interface]] —— Java EE 容器的扩展点发现机制
- [[An Introduction to CDI]] —— 定时器 Bean、批处理组件的依赖注入基础
- [[Guide to Google Guice]] —— 另一种 [[依赖注入]] 方案
- [[Java Bean Validation]] —— 批处理 ItemProcessor 里做数据校验的常用搭档
- [[Cache]] —— 批处理与调度任务的性能优化手段
- [[A Guide to JUnit 5]] —— 批处理异步作业的测试与等待策略
- [[REST API]] —— 与 Java EE Web 注解同属 Web 层主题
- **Apache Shiro** —— 与 Spring Security / Java EE 8 Security API 并列的**安全框架**

