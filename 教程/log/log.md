---
title: "Java日志框架：logback详解"
source: "437a1174add43a89.txt"
author: ""
tags:
  - Java/日志
  - Logback
  - SLF4J
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 6319
---

# Java日志框架：logback详解

> [!abstract] 全文主线
> 三篇技术短文合并而成的一条复习线索：**为什么选 **Logback** → Logback 怎么被加载与配置 → 怎么高性能（异步/滚动/JSON）地输出 → 怎么用 **SLF4J** 做门面隔离实现**。
> 关键词链条：`Logger` → `Appender` → `Encoder/Layout` → `Filter` → `RollingPolicy` → `AsyncAppender` → `AppenderBase` 自定义扩展。
>
> 全文高频考点排序：`logger/root 的继承与 `additivity` 传递`（最绕）> `AsyncAppender 的丢弃策略`（最易错）> `AsyncAppender/LevelFilter 配置`（最常写）> `JSON 输出`（最实用）。

> [!warning] 语料本身的质量说明（先读，避免误判）
> 本语料为 DOCX 抽取文本，**所有 XML/Java 代码块在抽取时被丢弃**，正文里只留下对代码的描述性文字（多处出现"配置示例为："后面无内容）。
> 因此下文凡是标记为「⚠️ 原文代码块缺失」的位置，均按语义**补写了标准写法**以便复习，并显式标注；无从推断的地方标注"原文此处缺失"，不编造。
> 原文在一级标题 `Introduction to SLF4J` 下的编号从 1、2、3、4 直接跳到 6（**缺第 5 节**）；`Get Log Output in JSON` 从 **2. Log4j2** 起（**缺第 1 节**，推测为总述或 Log4j 1.x 部分），均如实标注。

---

## 目录概览

| 篇 | 内容 | 核心产出 |
|---|---|---|
| 第一篇 | Java日志框架：logback详解 | Logback 加载顺序、`<configuration>` / `<logger>` / `<root>` / `<appender>`、异步写日志、Filter、自定义 Appender |
| 第二篇 | Introduction to SLF4J | **SLF4J** 门面定位、Log4j2 / Logback / Log4j 三种接入方式、参数化日志的性能优势 |
| 第三篇 | Get Log Output in JSON | **Log4j2** 的 `JsonLayout`、Logback 的 `JsonLayout` + `JacksonJsonFormatter` |

---

## 第一篇 Java日志框架：logback详解

> [!tip] 本篇定位
> Logback 是 **Log4j 作者 Ceki Gülcü 的"接班作品"**，也是 Spring Boot 的默认日志实现。
> 复习目标：能**从零手写一份 logback.xml**（含滚动策略 + 异步 + 按包分级），并说清每条配置背后的行为。

### 1. 为什么使用logback

| 理由 | 原文依据 / 具体说明 |
|---|---|
| 性能数倍于 Log4j | **内核重写、测试充分、初始化内存加载更小** —— 三者叠加使 logback 相比 log4j 有"诸多倍"的提升 |
| 原生实现 **SLF4J** | logback **非常自然地直接实现了 SLF4J API**（不同于 log4j 需要 `slf4j-log4j12` 适配层） |
| 文档齐全 | 官方有 **200 多页**的文档 |
| **配置文件热加载** | 配置文件改动后**自动重新加载**；扫描**快且安全**，且**不需要额外创建扫描线程** |
| 自动清理旧日志 | 支持**自动去除旧的日志文件**，可控制**已产生日志文件的最大数量**（`<maxHistory>`） |

> [!note] 关键结论
> "直接实现 **SLF4J**"严格说算不上性能优点，真正价值在于**迁移成本低**：理解了 SLF4J 就几乎理解了 logback，且将来**换成别的日志框架很容易**。
> 这是"面向接口编程"在日志领域的教科书案例——业务代码只依赖 `org.slf4j.Logger`。

> [!question] 自测
> 面试官问"Logback 比 Log4j 快在哪、为什么"？答出三条（内核重写 / 初始化内存更小 / 无额外扫描线程）即可过关。

### 2. logback加载

#### 2.1 logback 的三个模块

| 模块 | 作用 |
|---|---|
| `logback-core` | **其它两个模块的基础模块**（通用基础设施） |
| `logback-classic` | **log4j 的改良版本**，同时**完整实现 SLF4J API**，使你可以很方便地更换为 log4j 或 JDK1.4 Logging |
| `logback-access` | **访问模块**，与 **Servlet 容器集成**，提供**通过 HTTP 访问日志**的能力 |

> [!warning] 易错点
> `logback-access` 不是给普通应用打日志用的，它是**容器级别的访问日志（access log）**模块，集成在 Servlet 容器里。日常开发只引 `logback-classic` 即可（它传递依赖 core）。

#### 2.2 配置文件扫描顺序（**必背**）

使用 `logback-classic.jar` 后，应用启动时按**固定顺序**扫描，**命中即停**（以上任何一项找到了，就不进行后续扫描）：

| 顺序 | 查找位置 | 说明 |
|---|---|---|
| 1 | System Properties 中 `logback.configurationFile` 对应的 value | JVM 参数：`-Dlogback.configurationFile=/path/to/logback.xml` |
| 2 | classpath 下 `logback.groovy` | logback 同时支持 **groovy 与 xml** 两种配置方式 |
| 3 | classpath 下 `logback-test.xml` | 测试环境专用，**优先级高于 logback.xml** |
| 4 | classpath 下 `logback.xml` | 生产常用 |
| 5（兜底） | 以上四项**全部找不到** | 调用 `ch.qos.logback.classic.BasicConfigurator` 的 `configure` 方法 |

兜底行为（第 5 步）：构造一个 **`ConsoleAppender`** 向控制台输出日志，默认输出格式为：

```
%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} – %msg%n
```

> [!note] 核心考点
> **`logback-test.xml` 优先于 `logback.xml`** —— 这是个天然的"测试覆盖生产"开关，无需额外配置。
> 若发现本地跑得好好的配置"不生效"，第一反应应是：**classpath 下是否混进了另一个 logback-test.xml / 是否被 `-Dlogback.configurationFile` 覆盖**。

> [!info] 默认 Pattern 拆解记忆
> `%d{HH:mm:ss.SSS}` 时间 → `[%thread]` 线程名 → `%-5level` **左对齐宽 5** 的级别 → `%logger{36}` logger 名缩写到 **36 字符** → `%msg` 日志正文 → `%n` 换行。

### 3. logback的configuration

`<configuration>` 根节点**只有三个属性**：

| 属性 | 含义 | 默认值 |
|---|---|---|
| `scan` | 为 `true` 时，配置文件发生改变将被**重新加载** | **`true`** |
| `scanPeriod` | 检测配置文件是否修改的**时间间隔**；**没给时间单位则默认为毫秒**；仅当 `scan=true` 时生效 | **1 分钟** |
| `debug` | 为 `true` 时打印 **logback 内部日志信息**，实时查看 logback 运行状况 | `false` |

> [!warning] 易错点：scanPeriod 的单位
> 原文明确"**如果没有给出时间单位，默认为毫秒**"，而默认值写作"**默认时间间隔为1分钟**"。
> 二者不矛盾：`scanPeriod="60000"` = 60000 **毫秒** = 1 分钟。生产建议显式写单位，如 `scanPeriod="30 seconds"`。

```xml
<configuration scan="true" scanPeriod="30 seconds" debug="false">
    ...
</configuration>
```

> [!tip] 排查技巧
> 配置文件怎么改都不生效时，先开 `debug="true"`：logback 会把自己**选了哪个配置文件、注册了哪些 Appender、包级别怎么继承**全部打印出来，是定位加载问题最快的一招。

### 4. `<logger>`与`<root>`

#### 4.1 `<logger>` 的三个属性

`<logger>` 用来设置**某一个包**或**具体某一个类**的日志打印级别，以及指定 `<appender>`。
可以包含**零个或多个 `<appender-ref>`** 元素，标识这个 appender 将添加到该 logger。

| 属性 | 是否必填 | 含义 |
|---|---|---|
| `name` | **必填（唯一）** | 指定受此 logger 约束的**某一个包或具体的某一个类** |
| `level` | 可选 | 打印级别；**五个常用级别从低到高：TRACE、DEBUG、INFO、WARN、ERROR**；未设置则**继承上级的级别** |
| `additivity` | 可选 | 是否**向上级 logger** 传递打印信息（上级 = 包名是它父包名的 logger；**没有父包名则传递给 root**）；默认 **`true`** |

> [!warning] 最易错点：`additivity` 默认是 `true`
> 这直接导致**日志重复打印**：如果你给 `com.foo` 配了一个 appender，root 也配了同一个 appender，
> 那么一条日志会**先被 `com.foo` 打一次，再向上传递给 root 又打一次**。
> 解决方案就是给该 logger 显式加上 `additivity="false"`。

#### 4.2 `<root>` 元素

- `<root>` **也是一个 `<logger>` 元素**，但它是**根 logger**。
- 它**只有一个 `level` 属性** —— 因为它的 `name` 就是 `ROOT`，不需要也不能配 `name`。
- root 是**所有 `<logger>` 的父级**。

##### 示例拆解 1：只有 root 的情形

> [!info] ⚠️ 原文代码块缺失
> 原文此处只有一个说明句："当 Test 方法运行时，root 节点将日志级别大于等于 info 的交给已经配置好的名为 `STDOUT` 的 `<appender>` 进行处理，`STDOUT` 将信息打印到控制台上。" 下附为按语义补写的标准配置。

```xml
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="info">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

行为：root 把**级别 >= INFO** 的事件交给 `STDOUT` → 打印到控制台（DEBUG/TRACE 被丢弃）。

##### 示例拆解 2：加入 logger —— 为什么什么都不打印

关键点：**`name` 表示 `LoggerFactory.getLogger(XXX.class)` 中 `XXX` 的包路径**；**包路径越少越是父级**。
测试代码里用 `Object.class`，则：

```
root  ⊃  name="java"  ⊃  name="java.lang"
```

> `name="java"` 是 `name="java.lang"` 的父级，**root 是所有 `<logger>` 的父级**。

原文给的配置使 `LoggerFactory.getLogger(Object.class)` 的日志最终"没有被打印出来"，原因是三条规则叠加：

| 检查项 | 该 logger 的状态 | 后果 |
|---|---|---|
| `level` | **未配置** → 继承父级 | 父级为 `<root>`，所以 **level = debug**（即 DEBUG 及以上都会被接受） |
| `additivity` | **未配置** → 默认 `true` | 打印信息**向父级 `<root>` 传递** |
| `<appender-ref>` | **未配置** | 此 `<logger>` **自己不会打印任何信息** |

> [!note] 核心结论
> **`<logger>` 不配 `<appender-ref>` ⇒ 它自身一个字符都不会输出**，它只是个"级别闸门 + 传递阀门"。

##### 示例拆解 3：三级继承的实际流向

> [!info] ⚠️ 原文代码块缺失
> 原文仅以文字描述了这段配置的行为，下附为按语义补写的结构，配合下面的流向表阅读。

```xml
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder><pattern>%-5level %logger{36} - %msg%n</pattern></encoder>
    </appender>

    <!-- 父级：java，additivity=false，且不关联任何 appender -->
    <logger name="java" level="debug" additivity="false" />

    <!-- 子级：java.lang，使用 STDOUT 打印 -->
    <logger name="java.lang" level="warn">
        <appender-ref ref="STDOUT" />
    </logger>

    <root level="debug">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

对 `LoggerFactory.getLogger(Object.class)`（`Object` 在 `java.lang` 下）的一次 WARN 调用，流向为：

1. 首先找到 **`name="java.lang"`** 这个 `<logger>`，把**级别 >= warn** 的事件用 `"STDOUT"` 这个 appender **打印出来**（第一步输出产生）。
2. `name="java.lang"` **没有配置 additivity** ⇒ `additivity=true` ⇒ **打印信息向上传递**，传给父级 `name="java"`。
3. `name="java"` 的 **`additivity=false` 且不关联任何 `<appender>`** ⇒ **`name="java"` 这个 logger 不会打印任何信息**，且**传递链在此中断**，不再到达 root。

> [!warning] 易错点：传递的是"事件"，不是"已格式化的字符串"
> 同一个 `LoggingEvent` 会沿着 logger 链**依次经过每一级的 appender**，所以链条上有 N 个 logger 都挂了 appender，就会输出 **N 次**。中断传递只能靠某一级 `additivity="false"`。

> [!question] 自测
> 现要让 `com.demo.mapper` 的 SQL 日志打到独立文件，且不重复输出到 root 的控制台，怎么配？
> 答：给 `<logger name="com.demo.mapper" level="DEBUG" additivity="false">` 配 `<appender-ref ref="SQL_FILE" />`；**漏掉 `additivity="false"` 就会双份打印**。

### 5. `<appender>`

`<appender>` 是 `<configuration>` 的**子节点**，是**负责写日志的组件**。

| 属性 | 是否必要 | 含义 |
|---|---|---|
| `name` | **必要** | 指定 `<appender>` 的名称（供 `<appender-ref>` 引用） |
| `class` | **必要** | 指定 `<appender>` 的**全限定名** |

#### 5.1 ConsoleAppender

作用：将日志**输出到控制台**，`encoder` 表示**对参数进行格式化**。

> [!info] ⚠️ 原文代码块缺失
> 原文"配置示例为："后无内容，补写标准配置：

```xml
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
        <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
    </encoder>
</appender>
```

#### 5.2 FileAppender

作用：将日志**写到文件中**。子节点含义：

| 子节点 | 含义 |
|---|---|
| `<file>` | 写入的文件名，**可以是相对目录也可以是绝对目录**；**上级目录不存在时会自动创建** |
| `<append>` | 原文表述为"`<appender>`如果为true表示日志被追加到文件结尾，如果是false表示清空文件" —— 实际标准节点名为 **`<append>`**（此处疑为原文笔误/抽取串位，行为描述明确：**true=追加到文件末尾，false=清空文件**） |
| `<encoder>` | 输出格式 |
| `<prudent>` | 为 `true` 表示日志会**被安全地写入文件，即使其他 FileAppender 也在向此文件写入**；**效率低**，默认 `false` |

> [!info] ⚠️ 原文代码块缺失 + 标注
> 补写标准配置：
> ```xml
> <appender name="FILE" class="ch.qos.logback.core.FileAppender">
>     <file>logs/app.log</file>
>     <append>true</append>
>     <encoder><pattern>%d %-5level %logger{35} - %msg%n</pattern></encoder>
>     <prudent>false</prudent>
> </appender>
> ```
> `prudent` 模式通过**文件锁**保证多 JVM 写同一文件安全，但会显著降低吞吐，**单 JVM 场景不要开**。

#### 5.3 RollingFileAppender 与 TimeBasedRollingPolicy

作用：**滚动记录文件** —— 先将日志记录到指定文件，**当符合某个条件时再将日志记录到其他文件**。

`<rollingPolicy>` 的作用：**当发生滚动时，定义 RollingFileAppender 的行为**。其中 **`TimeBasedRollingPolicy` 是最常用的滚动策略**，它根据时间指定滚动策略，**既负责滚动也负责触发滚动**。

| 节点 | 必要性 | 说明 |
|---|---|---|
| `<fileNamePattern>` | **必要** | 包含文件名及 **`%d` 转换符**；`%d` 可包含一个 `java.text.SimpleDateFormat` 指定的时间格式，如 `%d{yyyy-MM}`；**如果直接使用 `%d`，格式为 `yyyy-MM-dd`** |
| `<maxHistory>` | 可选 | 控制**保留的归档文件的最大数量**，超出就删除旧文件。**假设设置每月滚动且 `<maxHistory>` 是 6，则只保存最近 6 个月的文件** |

`RollingFileAppender` 的 **`file` 子节点可有可无**：通过设置 `file` 可以为**活动文件（active file）和归档文件（archived file）指定不同的位置**。

```xml
<appender name="ROLLING" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>logs/app.log</file>
    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
        <fileNamePattern>logs/app.%d{yyyy-MM-dd}.log</fileNamePattern>
        <maxHistory>30</maxHistory>
    </rollingPolicy>
    <encoder>
        <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
    </encoder>
</appender>
```

> [!note] 考点：`file` 写不写的区别
> - **写了 `<file>`**：当期日志**始终写在这个固定文件名**（活动文件），滚动时把旧内容**重命名/移动**到 `<fileNamePattern>`。
> - **不写 `<file>`**：当期活动文件名**按 `fileNamePattern` 动态生成**，随日期直接切换。
> - 生产推荐**写 `<file>`**，这样 `tail -f logs/app.log` 永远跟的是当天。

### 6. 异步写日志

#### 6.1 为什么异步

日志通常以文件形式记录到磁盘（例如用 `<RollingFileAppender>`），**一次写日志就会发生一次磁盘 IO**，这是性能损耗。
因此对于**每次请求必打的日志**（例如请求日志，记录**请求 API、参数、请求时间**），会采取**异步写日志**的方式，**不让此次写日志发生磁盘 IO、阻塞线程**从而造成不必要的性能损耗。

#### 6.2 AsyncAppender 原理

> [!info] 建议复习原书图表：AsyncAppender 工作流图
> 一句话概括：**AsyncAppender 自身不写任何介质，它只是个事件转发器**。
> 核心结论是 —— 主线程只负责把 `LoggingEvent` 塞进 `BlockingQueue` 就返回，真正的磁盘 IO 由后台单线程完成，**因此 AsyncAppender 必须 `appender-ref` 引用另一个真实 appender 才有意义**。

执行流程：

1. 配置了 `AsyncAppender` 后，**系统启动时会初始化一条名为 `AsyncAppender-Worker-ASYNC` 的线程**。
2. `Logging Event` 进入 `AsyncAppender` 后，`AsyncAppender` 调用 **appender 方法**。
3. 在把 event 填入 Buffer 之前，**先判断当前 Buffer 的容量以及丢弃日志特性是否开启**；
   **当消费能力不如生产能力时**，`AsyncAppender` 会**将超出 Buffer 容量的 Logging Event 的级别进行丢弃**，作为"**消费速度跟不上生产速度导致 Buffer 溢出**"的处理方式。
4. 上述名为 **`AsyncAppender-Worker-ASYNC`** 的线程，作用就是**从 Buffer 中取出 Event，交给对应的 appender 进行后面的日志推送**（的行为：从队列头部获取日志，循环记录到附加的其他 appender 上）。

Buffer 的具体实现：**使用的 Buffer 为 `BlockingQueue`，具体实现为 `ArrayBlockingQueue`**（原文写作 "ArrayBlockingQueye"，为拼写笔误）。

> [!note] 关键结论
> `AsyncAppender` **并不处理日志**，只是把日志**缓冲到一个 `BlockingQueue`** 里，并**在内部创建一个工作线程**从队列消费，**从而达到不阻塞主线程的效果**。它仅仅充当**事件转发器**，**必须引用另外一个 appender 来做事**。

#### 6.3 AsyncAppender 的四个配置项

| 参数 | 含义 | 默认值 |
|---|---|---|
| `discardingThreshold` | 假如等于 20，表示**当还剩 20% 容量时**，将丢弃 **TRACE、DEBUG、INFO** 级别的 Event，**只保留 WARN 与 ERROR**。为保留所有 events，可将此值设为 **0** | **`queueSize/5`**（即 20% 容量） |
| `queueSize` | `BlockingQueue` 的**最大容量** | **256** |
| `includeCallerData` | 是否**提取调用者数据**。设为 `true` 的**代价相当昂贵**；默认当 event 加入 BlockingQueue 时**不提取** event 关联的调用者数据，只保留**线程名这些比较简单的数据** | `false` |
| `appender-ref` | 指定 `AsyncAppender` 使用**哪个具体的 `<appender>`** 进行日志输出 | — |

```xml
<appender name="ASYNC_ROLLING" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>512</queueSize>
    <discardingThreshold>0</discardingThreshold>
    <includeCallerData>false</includeCallerData>
    <appender-ref ref="ROLLING" />
</appender>
```

> [!warning] 三个高频坑
> 1. **日志静默丢失**：默认 `discardingThreshold = queueSize/5`，队列剩不到 20% 容量就开始丢 TRACE/DEBUG/INFO。排查"日志不全"时，**先把 `discardingThreshold` 设为 0** 验证。
> 2. **`queueSize` 默认只有 256**：高并发请求日志很容易打满，建议调到 **512~2048**。
> 3. **开了 `includeCallerData` 又是异步**：这类写法（打印 `%L` 行号、`%M` 方法名）会强迫 logback 遍历堆栈提取调用者信息，**性能代价相当昂贵**；异步场景下等于把攒下的性能优势又吐回去。

> [!question] 自测
> Q：`AsyncAppender` 单独配置（不写 `appender-ref`）会怎样？
> A：**日志全部丢失**。因为它本身不做输出，只是把事件塞队列；没有下游 appender，队列里的事件被取出后无处可写。

### 7. Filter

`<filter>` 是 `<appender>` 的一个**子节点**，表示**在当前给到的日志级别下再进行一次过滤**。
最基本的 Filter 有两个：

| Filter 类 | 行为 |
|---|---|
| `ch.qos.logback.classic.filter.LevelFilter` | **精确匹配单一级别**，命中执行 `<onMatch>`，未命中执行 `<onMismatch>` |
| `ch.qos.logback.classic.filter.ThresholdFilter` | **阈值过滤**，只放行不低于阈值的级别 |

#### 7.1 LevelFilter

> [!info] ⚠️ 原文代码块缺失
> 原文描述："尽管 `<logger>` 配置的是 DEBUG，但是输出的只有 warn，因为在 `<filter>` 中对匹配到 WARN 级别时做了 **ACCEPT（接受）**，对未匹配到 WARN 级别时做了 **DENY（拒绝）**，当然只能打印出 WARN 级别的日志。" 补写标准配置：

```xml
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <filter class="ch.qos.logback.classic.filter.LevelFilter">
        <level>WARN</level>
        <onMatch>ACCEPT</onMatch>
        <onMismatch>DENY</onMismatch>
    </filter>
    <encoder><pattern>%-5level %logger{36} - %msg%n</pattern></encoder>
</appender>
```

> [!note] 考点：Filter 与 logger level 的叠加顺序
> 事件先要**通过 logger 的级别闸门**（`<logger level="DEBUG">` 放行 DEBUG 及以上），**再**在 appender 上被 `<filter>` 二次过滤。所以 logger 开得再大也没用，LevelFilter 会把非 WARN 全部 DENY 掉。

#### 7.2 ThresholdFilter

> [!info] ⚠️ 原文代码块缺失
> 原文仅留"ThresholdFilter，配置为："一句，补写标准配置：

```xml
<filter class="ch.qos.logback.classic.filter.ThresholdFilter">
    <level>INFO</level>
</filter>
```

> [!warning] 易错点：两种 Filter 的语义差别
> - `LevelFilter` = **只准这一个级别过**（`ACCEPT` + `DENY` 组合时）。
> - `ThresholdFilter` = **这个级别及以上全放行**（只有 `<level>` 一个参数，没有 ACCEPT/DENY）。
> 想做"ERROR 单独打到 error.log"，用 **ThresholdFilter level=ERROR** 挂在独立的 `RollingFileAppender` 上最省事。

### 8. Creating a Custom Logback Appender

#### 8.1 依赖

> [!info] 原文此处缺失
> 原文仅有标题"1、依赖"，正文未给出具体依赖坐标（代码块被抽取丢弃）。
> 实际最小依赖为 `ch.qos.logback:logback-classic`（它传递引入 `logback-core` 与 `slf4j-api`），Maven 写法如下（推断补全，仅供复习参考）：

```xml
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.4.x</version>
</dependency>
```

#### 8.2 Base Logback Appenders（四种基类/接口）

| 类型 | 说明 |
|---|---|
| **`Appender` 接口** | **所有 appender 必须实现**的接口；泛型参数是 **`ILoggingEvent`** 和 **`AccessEvent`**，取决于使用 **logback-classic** 还是 **logback-access** |
| **`AppenderBase`** | 自定义 appender 的推荐基类，**是线程安全的**（内部对 append 做了同步） |
| **`UnsynchronizedAppenderBase`** | 同样实现 `Appender` 接口，但**不做同步**，需自行保证线程安全；追求极致性能时选它 |
| **`OutputStreamAppender`** | 自定义 appender **如果需要写入到一个输出流**，需要扩展此类 |

> [!note] 选型要点
> 原文表述 "`AppenderBase` 是线程安全的，`UnsynchronizedAppenderBase` 子类" 语序略含混；准确关系为：**二者都实现了 `Appender` 接口**，`AppenderBase` 同步、`UnsynchronizedAppenderBase` 不同步。
> 写文件/写网络选 `OutputStreamAppender`；写自建内存结构（如 Map）直接继承 `AppenderBase` 即可。

#### 8.3 Custom Appender

原文示例：自定义的 appender 会把**所有的日志事件（原文作"所有的日志实现"）存储到 `ConcurrentHashMap`**，**用时间戳（原文作"实现戳"）作为 map 的 key**。

```java
// ⚠️ 原文代码块缺失，以下为按语义补写的典型实现
public class MapAppender extends AppenderBase<ILoggingEvent> {
    private final ConcurrentHashMap<Long, ILoggingEvent> eventMap = new ConcurrentHashMap<>();

    @Override
    protected void append(ILoggingEvent event) {
        eventMap.put(System.currentTimeMillis(), event);   // 时间戳作 key
    }
}
```

对应配置同样在语料中缺失，标准写法为：

```xml
<appender name="MAP" class="com.demo.MapAppender" />
<root level="debug">
    <appender-ref ref="MAP" />
</root>
```

> [!question] 自测
> Q：为什么示例里用 `ConcurrentHashMap` 而不是 `HashMap`？
> A：Logback 的 appender 会被**多个业务线程并发调用**；即便基类 `AppenderBase` 对 `append` 做了同步，把容器做成并发安全仍是更稳妥的做法（换成 `UnsynchronizedAppenderBase` 时则是必需）。

#### 8.4 Setting Properties

- Logback 使用 **JavaBeans introspection（内省）**去分析 appender 的属性，因此**必须给属性增加 getter/setter 方法**。
- **增加的前缀 `prefix` 变量可进行配置**（即在属性名前加统一前缀，由内省机制映射）。

```java
private String prefix;
public String getPrefix() { return prefix; }
public void setPrefix(String prefix) { this.prefix = prefix; }
```

#### 8.5 Error Handling

- 使用 `AppenderBase` 的 **`addError()`** 方法报告错误。
- 例如：**如果 `prefix` 没有配置就报错**。

```java
@Override
public void start() {
    if (this.prefix == null) {
        addError("No prefix set for the appender named [" + name + "].");
        return;
    }
    super.start();
}
```

> [!tip] 复习建议
> 自定义 Appender 的正确启动流程是：`<configuration>` 解析 → 调 setter 注入属性 → 调 `start()` 校验 → 就绪。
> **校验逻辑写在 `start()`，不要写在 `append()`**（后者是每次日志都要跑的热路径）。

---

## 第二篇 Introduction to SLF4J

> [!tip] 本篇定位
> 回答一个问题：**为什么要在业务代码里写 `LoggerFactory.getLogger(...)` 而不是 `LogManager.getLogger(...)`**。

### 1. 概述

- **Simple Logging Facade for Java（缩写 **SLF4J**）** 是一个**对不同日志框架（`java.util.logging`、logback、Log4j）的 façade（门面）**。
- 它提供**一组通用 API**，**让日志独立于它的实际实现**。
- 它允许**不同的日志框架同时存在**，也可以**将一个框架迁移到另一个框架**。

> [!note] 双链提示
> **SLF4J** 是典型的**门面模式（Facade）**实践：编译期只依赖 `slf4j-api`，运行期由 binder 决定落到哪个实现。
> 配套的**桥接包**（如 `log4j-over-slf4j`、`jcl-over-slf4j`、`jul-to-slf4j`）负责把**遗留 API 的调用转向 SLF4J**，这就是"允许不同日志框架同时存在"的实现方式。

### 2. The Log4j2 Setup（SLF4J + Log4j2）

- **Log4j + SLF4J** 的组合下，**实际日志配置遵循原生 log4j 2 配置**（即用 `log4j2.xml`，不是 `logback.xml`）。
- Logger 对象的创建方式固定，**`Logger` 和 `LoggerFactory` 都属于 `org.slf4j` 包下**：

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

private static final Logger logger = LoggerFactory.getLogger(Foo.class);
```

> [!warning] 易错点：引包别引错
> 必须是 **`org.slf4j.Logger` / `org.slf4j.LoggerFactory`**。看到 `org.apache.logging.log4j.LogManager` 就说明代码**绕过门面直接绑死了 Log4j2**，迁移成本立刻上升。

### 3. The Logback Setup（SLF4J + Logback）

- 为了把 SLF4J 和 Logback 一起使用，**可以不用将 SLF4J 单独加入 classpath —— 因为 Logback 已经使用了 SLF4J**（logback-classic 传递依赖 slf4j-api）。**只需要引入 logback 类库即可**。
- 获取 Logger 对象的方式与上面完全相同（同一套 `org.slf4j` API）。

> [!note] 关键结论
> 这正是"logback 非常自然地直接实现了 **SLF4J**"的实际收益：**少引一个依赖，少一层 binder**。

### 4. The Log4j Setup（SLF4J 作为桥接）

- 有些情况下，**由于第三方的要求，现有的日志解决方案无法替换**。
- 此时 **SLF4J** 可以被**配置为一个桥接（bridge）**：**那些对现有日志框架的调用可以转向它**。做法是**加入桥接需要的依赖**。

> [!info] 原文此处缺失
> 原文"加入桥接需要的依赖"后未给出具体坐标（代码块缺失）。常见桥接包对应关系（补充，仅供复习）：
>
> | 遗留 API | 引入的桥接包 |
> |---|---|
> | Log4j 1.x | `log4j-over-slf4j` |
> | commons-logging (JCL) | `jcl-over-slf4j` |
> | `java.util.logging` (JUL) | `jul-to-slf4j` |
>
> 使用原则：**同一个 API 的"桥接包"与"绑定包"不能同时存在**，否则形成环路，SLF4J 会报 "multiple bindings" 或直接栈溢出。

### 5. 缺失章节标注

> [!warning] 原文缺此节
> 原文编号从 **1、2、3、4 直接跳到 6**（`6. Further SLF4J Goodness`），**缺第 5 节**，且未留下任何标题线索。此处如实标注，不推测补写。

### 6. Further SLF4J Goodness（参数化日志 —— 本篇最大考点）

**SLF4J** 可以提供一个**非常有用的用于参数处理的接口**，即**占位符 `{}`**：

```java
logger.debug("User [{}] logged in at {}", userName, loginTs);
```

与 Log4j 的写法对比：

| 方案 | 行为 | 性能 |
|---|---|---|
| Log4j 字符串拼接 | `logger.debug("User [" + userName + "] logged in at " + loginTs);` —— **无论 debug 还是任何日志等级下都会进行字符串拼接** | **差**：即使该级别被禁用，拼接也照做 |
| Log4j + `if` 判断 | 为实现"仅在 DEBUG 等级下才拼接"，**需要加入 `if` 代码块判断**（`if (logger.isDebugEnabled()) { ... }`） | 好，但**代码丑、易漏写** |
| **SLF4J 占位符** | `logger.debug("User [{}] ...", userName);` | **好且优雅**：延迟到真正要输出时才拼接，**无需 `if`** |

> [!note] 核心考点
> SLF4J 的 `{}` 是**惰性求值三件套**之一：参数先入数组，只有**该级别确实被启用**时才做 `String` 拼接和 `toString()`。
> 这就是为什么 SLF4J 官方强烈建议**永远不要自己拼字符串**。
> 另需注意：最后一个参数若是 `Throwable`，slf4j 会**特殊处理为异常输出**（不会当作 `{}` 的填充值）。

> [!question] 自测
> Q：`logger.debug("result={}", heavyMethod())` 还有性能问题吗？
> A：**有**。`heavyMethod()` 在调用 `debug()` 之前就已经被求值了，占位符救不了参数本身的求值开销。**重开销必须配 `if (logger.isDebugEnabled())` 或 `Supplier`**。

SLF4J 包括的日志级别：**ERROR、WARN、INFO、DEBUG、TRACE**（由高到低）。

---

## 第三篇 Get Log Output in JSON

> [!tip] 本篇定位
> 把日志输出成 JSON 是**接入 ELK / Loki / 云日志服务**的前提。核心就两步：**换 Layout + 加依赖**。

### 1. 缺失章节标注

> [!warning] 原文缺此节
> 本篇原文从 **2. Log4j2** 开始，**缺第 1 节**（推测为总述或 Log4j 1.x 部分），无任何内容留存，如实标注。

### 2. Log4j2

#### 2.1 Dependencies

> [!info] 原文此处缺失
> 原文仅留标题，依赖坐标的代码块在抽取中丢失。Log4j2 输出 JSON 的关键依赖是 **`log4j-layout-template-json`**（新版本），早期版本内置于 `log4j-core`（此处为补充，供复习定位）。

#### 2.2 Configuration

配置 **`log4j2.xml`**，做两件事：**创建一个新的 Appender 使用 `JsonLayout`，并创建一个新的 Logger**。

关键属性：

| 配置项 | 作用 |
|---|---|
| `KeyValuePair` | 会在 JSON 中**新增加一个自定义的 key-value**（用于打标，如 `serviceName`、`env`） |
| `compact="false"` | 会**使日志大小增大**，但是它**也让该日志变得可读**（即 pretty print） |

```xml
<Appenders>
    <Console name="JSON" target="SYSTEM_OUT">
        <JsonLayout compact="false" eventEol="true" stacktraceAsString="true">
            <KeyValuePair key="serviceName" value="order-service" />
        </JsonLayout>
    </Console>
</Appenders>
<Loggers>
    <Logger name="com.demo" level="info" additivity="false">
        <AppenderRef ref="JSON" />
    </Logger>
</Loggers>
```

> [!warning] 易错点：compact=false 的代价是**体积翻倍**
> 生产高 QPS 场景通常用 `compact="true"`（单行 JSON），可读性交给采集端（Filebeat / Logstash）还原。

#### 2.3 Using Log4j2

> [!info] 原文此处缺失
> 原文仅留标题，未给出使用的示例代码。用法与常规 **SLF4J** / Log4j2 完全一致，无特殊 API。

### 3. Logback

#### 3.1 Dependencies

> [!info] 原文此处缺失
> 原文仅留标题。Logback 的 JSON Layout 来自 **`logback-contrib`** 的 `logback-json-classic` / `logback-jackson`（此处为补充）。

#### 3.2 Configuration

在 **`logback.xml`** 中**新建一个使用 `JsonLayout` 的 appender 和 `JacksonJsonFormatter`**。

`JacksonJsonFormatter` 中的参数 **`prettyPrint`** 让 JSON 变得可读（等价于 Log4j2 的 `compact="false"`）。

```xml
<appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
    <layout class="ch.qos.logback.contrib.json.classic.JsonLayout">
        <jsonFormatter class="ch.qos.logback.contrib.jackson.JacksonJsonFormatter">
            <prettyPrint>true</prettyPrint>
        </jsonFormatter>
        <timestampFormat>yyyy-MM-dd'T'HH:mm:ss.SSSX</timestampFormat>
        <timestampFormatTimezoneId>Etc/UTC</timestampFormatTimezoneId>
        <appendLineSeparator>true</appendLineSeparator>
        <includeContextName>false</includeContextName>
    </layout>
</appender>
```

> [!note] 两个框架 JSON 化的对照记忆
> | 框架 | Layout 类 | 美化开关 |
> |---|---|---|
> | Log4j2 | `JsonLayout` | `compact="false"` |
> | Logback | `JsonLayout`（contrib）+ `JacksonJsonFormatter` | `prettyPrint=true` |

#### 3.3 Using Logback

> [!info] 原文此处缺失
> 原文仅留标题，未给出使用示例，用法无特殊性。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Logback 配置文件的**扫描顺序**是什么？5 个候选位置按优先级排出来。
> 2. `logback-test.xml` 和 `logback.xml` 同时在 classpath 下，**哪个生效**？
> 3. 找不到任何配置时，Logback 的**兜底 Appender 和默认 Pattern** 分别是什么？
> 4. `<configuration>` 有哪三个属性？`scanPeriod` **不给单位时默认单位**是什么？默认值是多少？
> 5. 五个日志级别**从低到高**写出来。
> 6. `additivity` 默认值是多少？它导致的最典型问题是什么？怎么解？
> 7. 一个 `<logger>` **没有配 `<appender-ref>`** 会怎样？
> 8. `root` 为什么**只有 level 属性**？
> 9. `<appender>` 的**两个必要属性**是什么？
> 10. `FileAppender` 的 `<prudent>` 开了会怎样？默认值？
> 11. `TimeBasedRollingPolicy` 里 `%d` **不指定格式**时，默认日期格式是什么？
> 12. `<maxHistory>6` 且按月滚动，保留几个文件？
> 13. `RollingFileAppender` 里**写与不写 `<file>`** 的区别是什么？
> 14. `AsyncAppender` 启动时创建的**线程名**叫什么？
> 15. AsyncAppender 的 Buffer 用的是什么结构、具体实现类是哪个？
> 16. `queueSize` 默认值？`discardingThreshold` 默认值（用 queueSize 表示）？
> 17. `discardingThreshold=20` 时，**哪些级别会被丢弃**？想不丢任何日志该设成多少？
> 18. `includeCallerData=true` 的代价是什么？默认值？
> 19. AsyncAppender **不配 `appender-ref`** 会发生什么？
> 20. `LevelFilter` 与 `ThresholdFilter` 的语义差别是什么？
> 21. 自定义 Appender 时，`AppenderBase` 与 `UnsynchronizedAppenderBase` 的核心区别？
> 22. 想写入输出流该继承哪个基类？
> 23. Logback 怎么给自定义 Appender **注入属性**？因此对属性有什么硬性要求？
> 24. 自定义 Appender 报告错误用哪个方法？
> 25. **SLF4J** 全称是什么？它面向哪些具体框架？
> 26. SLF4J + Logback 时**要不要手动加 slf4j-api**？为什么？
> 27. SLF4J 的 `{}` 占位符相比 Log4j 字符串拼接，**性能差异的本质**是什么？
> 28. `logger.debug("x={}", expensive())` 这种方式**还有什么性能问题**？
> 29. Log4j2 输出 JSON 用哪个 Layout？让日志**可读**的属性怎么设？
> 30. `KeyValuePair` 在 JSON 日志里起什么作用？
> 31. Logback 输出 JSON 用哪两个类？控制美观的参数叫什么？

## 相关笔记

- **Logback**
- **SLF4J**
- **Log4j2**
- **Appender**
- **RollingFileAppender**
- **AsyncAppender**
- **BlockingQueue**
- **ArrayBlockingQueue**
- **ConcurrentHashMap**
- **日志级别**
- **JSON日志**
- **日志桥接**
- **门面模式**
