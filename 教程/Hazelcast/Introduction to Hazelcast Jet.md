---
title: "Introduction to Hazelcast Jet"
source: "1897940825a85af4.txt"
author: ""
tags:
  - Java/大数据处理
  - 流处理
  - Hazelcast
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 657
---

# Introduction to Hazelcast Jet

> [!abstract] 全文主线
> 一篇 Hazelcast Jet 入门文，讲四件事：
> **① `1.` 一句话定义**（分布式数据处理引擎）→ **② `2.` 它到底是什么**（把数据当**流**对待；支持 DB/文件/Kafka；**无限流上的聚合靠"切分窗口 + 子集聚合"**；可部署到集群并**提交 job**，成员各处理一部分以扩展）→ **③ `3.` Setup** → **④ `4.` Sample Application**（Eg：在文档中查询特定词语的出现次数；`4.1` The Pipeline、`4.2` The Job）。
> 一句话记忆：**Jet = Pipeline（做什么）+ Job（跑起来）+ 集群（谁来跑）；数据一律当流看，聚合一律靠窗口切分。**

> [!info] 原文结构说明
> 语料保留了全部小节编号（`1 / 2 / 3 / 4 / 4.1 / 4.2`）与要点文字，但 **`3. Setup` 的具体依赖、示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；缺失的代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | **分布式数据处理引擎** |
| 2 | What is Hazelcast Jet? | 把数据当**流**；支持 DB/文件/Kafka；无限流聚合靠窗口切分；集群提交 job |
| 3 | Setup | 引入依赖 |
| 4 | Sample Application | 词频统计示例 |
| 4.1 | The Pipeline | 应用的基本结构：数据源 → 处理步骤 → 汇 |
| 4.2 | The Job | 建 `JetInstance` 执行 pipeline；`join()` 等待；**必须 shutdown** |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **Hazelcast Jet 是一个分布式数据处理引擎。**

| 关键词 | 含义 |
|---|---|
| **分布式** | 跑在集群上，多节点并行 |
| **数据处理** | 转换、过滤、分组、聚合、连接等 |
| **引擎** | 提供执行模型的运行时，而非具体业务框架 |

> [!tip] 定位补充
> Jet 原是 Hazelcast 旗下的分布式计算引擎，后并入 **Hazelcast Platform**（5.x 起作为其流处理能力）。
> 它的对立面不是数据库，而是 **Flink / Spark Streaming / Kafka Streams** 这类**流/批处理引擎**——区别见补充 C。

> [!warning] 易错点
> Jet 与 Hazelcast IMDG（内存数据网格）**不是一个东西**：IMDG 负责**存**（分布式 Map），Jet 负责**算**（分布式 pipeline）。
> 二者可组合——**IMDG 的分布式集合常常就是 Jet 的数据源或汇**（本文 4.1 的例子正是如此）。

---

### 2 What is Hazelcast Jet?

> [!note] 原文要点（原样保留）
> **Hazelcast Jet 将数据作为流对待，它可以处理存储在数据库或文件中的数据，以及由 Kafka 服务器传输的数据。**
> **它可以在无限流上执行聚合操作，通过将流分割为不同子集并且在每个子集上应用聚合。**
> **可以将其部署到一个集群上并且提交数据处理 job 到上面，它会让集群中所有成员去处理数据，每个成员处理一部分，这种方式可以轻松提高可扩展性。**

#### 2.1 三个核心主张

| 主张 | 原文表述 | 含义 |
|---|---|---|
| **① 数据即流** | "**将数据作为流对待**" | 无论数据是静止的文件还是有界的数据库表，Jet 都统一抽象成**流**来处理 |
| **② 数据源多样** | "可以处理**存储在数据库或文件中的数据**，以及**由 Kafka 服务器传输的数据**" | 三类典型源：**数据库 / 文件 / Kafka** |
| **③ 集群并行** | "部署到一个集群上并且**提交数据处理 job**"，"让**集群中所有成员**去处理数据，**每个成员处理一部分**" | 数据并行 + 任务并行 |

**数据源类型一览**：

| 类型 | 例子 | 流的性质 |
|---|---|---|
| 文件 | 本地文件、HDFS、对象存储 | **有界流（bounded）** |
| 数据库 | JDBC 查询结果 | **有界流** |
| 消息系统 | **Kafka**、JMS | **无界流（unbounded）** |
| Hazelcast IMDG | `IMap`、分布式 List | 有界（也可监听变更形成无界） |

#### 2.2 无限流上怎么做聚合（本节最关键的机制）

> [!note] 核心考点（原文原话）
> **它可以在无限流上执行聚合操作，通过将流分割为不同子集（subsets），并且在每个子集上应用聚合。**

| 步骤 | 说明 |
|---|---|
| 问题 | **无限流没有"末尾"**，无法像批处理那样"读完所有数据再求一次和" |
| Jet 的解法 | 把流**分割为不同子集** |
| 再做什么 | 在**每个子集上应用聚合** |
| 落地形态 | 这就是 **窗口（windowing）**——把无限流按时间或数量切成一段段窗口，逐窗口聚合 |
| 输出 | 每个窗口输出一个聚合结果（变成了一个有界的结果流） |

> [!warning] 易错点
> **无界流上的普通聚合（`AggregateOperations.counting()`）如果不配窗口，是永远不会输出结果、并且无限累积状态的。**
> 想让结果"流出来"，必须显式加窗口（`WindowDefinition`）——这正是原文"分割为不同子集"的技术实现。
> 常见窗口类型：滚动窗口（tumbling）、滑动窗口（sliding）、会话窗口（session）。

#### 2.3 扩展性从哪来

> [!note] 原文要点
> 部署到集群 → 提交 job → **集群中所有成员都参与处理，每个成员处理一部分** → **轻松提高可扩展性**。

| 要素 | 说明 |
|---|---|
| 部署单元 | **集群**（cluster） |
| 提交物 | **job**（一次 pipeline 的执行实例） |
| 并行方式 | **数据并行**：每个成员负责数据的一部分 |
| 扩展方式 | 加成员 → 自动分担 → **横向扩展（scale out）** |

> [!note] 核心结论
> Jet 的可扩展性来自两点：**① 数据能被切分**（分片/分区）；**② 计算能跟着数据走**（成员各算各的那份）。
> 这要求 pipeline 中的聚合操作是**可结合、可分治**的（先局部聚合、再合并），否则无法并行。

#### 2.4 特性（原文单列"特性"标题，内容在抽取中丢失）

> [!note] 补充：Jet 的主要特性
> | 特性 | 说明 |
> |---|---|
> | 低延迟流处理 | 内存计算、无微批（native streaming，非 micro-batch） |
> | **有界 + 无界统一** | 批处理就是"有界流"，一套 API 通吃 |
> | **Pipeline API** | 声明式构建 DAG（见 4.1） |
> | 窗口与水印 | 支持事件时间、乱序处理、迟到数据 |
> | **容错** | 分布式快照（类似 Chandy-Lamport），失败可恢复 |
> | 弹性伸缩 | 成员加入/退出时自动重新分配 |
> | **与 IMDG 深度集成** | `IMap`/`IList` 直接当源/汇，无需外部存储 |
> | 连接器生态 | Kafka、JDBC、HDFS、S3、Elasticsearch、MQ 等 |

---

### 3 Setup

> [!info] 说明
> 原文仅有 `3. Setup` 标题，**依赖文本在抽取中丢失**。以下为复习用补全。

> [!note] 补充：Maven 依赖
> ```xml
> <dependency>
>     <groupId>com.hazelcast</groupId>
>     <artifactId>hazelcast</artifactId>
>     <version>5.4.0</version>
> </dependency>
> ```
> Hazelcast 5.x 起 **Jet 已并入 Hazelcast 主 artifact**，只需引入 `hazelcast` 一个依赖；
> 老版本（Jet 4.x 独立发行）需单独引 `com.hazelcast:jet:<version>`。

**Setup 三步**：

| 步骤 | 做法 |
|---|---|
| ① 加 Maven 依赖 | 如上 |
| ② 启动 Jet 实例 | 嵌入：`Jet.newJetInstance()` / `Jet.bootstrappedInstance()`；或独立部署集群后用客户端提交 |
| ③ 提交 job | `instance.newJob(pipeline)` |

> [!warning] 易错点
> **版本分水岭**：Jet 4.x 与 Hazelcast 5.x 的 artifact 与包名不同（`com.hazelcast.jet` 包在 5.x 中仍保留但入口变了）。
> 照抄老教程的 `hazelcast-jet` 依赖在新版本里会找不到——**先确认版本**。

---

### 4 Sample Application

> [!note] 原文要点（原样保留）
> **Eg：在文档中查询特定词语的出现次数。**

| 要素 | 说明 |
|---|---|
| 示例任务 | **词频统计**（word count） |
| 具体形态 | 在**文档**中查询**特定词语**的**出现次数** |
| 为什么选它 | 它是分布式计算的 "Hello World"：既需要**分组（grouping）**又需要**聚合（aggregating）**，正好演示 pipeline 的并行能力 |

> [!tip] 复习建议
> 记住这个例子的**三段式骨架**（4.1 会展开）：
> **分布式 List（源）→ grouping + aggregating（处理）→ 分布式 Map（汇）**。
> 任何 Jet 程序都是这个骨架的变体。

#### 4.1 The Pipeline

> [!note] 原文要点（原样保留）
> **Pipeline 是 Hazelcast Jet 应用程序的基本结构，通过 pipeline 进行处理的步骤。**
> **在我们的例子中，pipeline 将从分布式 List 获取数据，应用 grouping 和 aggregating，最后将其导入到分布式 Map。**

| 要素 | 说明 |
|---|---|
| **定义** | **Pipeline 是 Hazelcast Jet 应用程序的基本结构** |
| 作用 | 通过 pipeline **组织处理的步骤** |
| 本例的三段 | **① 从分布式 List 获取数据** → **② 应用 grouping 和 aggregating** → **③ 导入到分布式 Map** |

```java
// 补充：标准 Pipeline 形态（词频统计）
Pipeline p = Pipeline.create();

p.readFrom(Sources.<String>list("sourceList"))          // ① 源：分布式 List
 .flatMap(line -> Traversers.traverseArray(line.toLowerCase().split("\\W+")))
 .filter(word -> !word.isEmpty())
 .groupingKey(word -> word)                              // ② 分组
 .aggregate(AggregateOperations.counting())              // ② 聚合：计数
 .writeTo(Sinks.map("counts"));                          // ③ 汇：分布式 Map
```

| 环节 | API | 说明 |
|---|---|---|
| 创建 | `Pipeline.create()` | 空 pipeline |
| 源 | `readFrom(Sources.list(...))` | 从一个**分布式 List** 读 |
| 处理 | `groupingKey(...)` + `aggregate(...)` | **grouping + aggregating** |
| 汇 | `writeTo(Sinks.map(...))` | 写入**分布式 Map** |

**Pipeline 的通用结构（三段式）**：

| 段 | 作用 | 常见 API |
|---|---|---|
| **Source（源）** | 从哪读 | `Sources.list / map / files / jdbc / kafka` |
| **Transform（处理）** | 怎么算 | `map / filter / flatMap / groupingKey / aggregate / window / join` |
| **Sink（汇）** | 写到哪 | `Sinks.map / list / files / jdbc / kafka / logger` |

> [!note] 核心考点
> Pipeline 是**声明式的 DAG**：你只描述"数据怎么流动"，Jet 在提交 job 时把它编译成执行计划，分发到集群成员上并行跑。
> 因此 **pipeline 本身不执行任何计算**——必须有 4.2 的 Job 才有执行。

#### 4.2 The Job

> [!note] 原文要点（原样保留，逐条对应）
> **定义一个 job 去执行 pipeline。**
> **创建 `JetInstance` 去执行 pipeline。**
> **接下来 5-6 行代码拷贝 List 输入到分布式 List，以致分布式实例都包含该数据。**
> **`join()` 方法等待 `newJob()` 返回的 job 执行完毕。**
> **当执行完毕，可以从分布式 Map 中获取结果。**
> **切记，需要 shutdown Job。因为 Jet 实例启动自己的线程，如果不关闭的话，Java 进程会一直存活，即使程序已经运行完毕。**

```java
// 补充：Job 的完整生命周期
public class WordCount {
    public static void main(String[] args) {
        // ① 创建 JetInstance 去执行 pipeline
        JetInstance jet = Jet.newJetInstance();

        try {
            // ② 定义 pipeline（见 4.1）
            Pipeline p = buildPipeline();

            // ③ 准备输入：把 List 输入拷贝到分布式 List（约 5-6 行代码）
            List<String> input = List.of("hello world", "hello jet", ...);
            IList<String> sourceList = jet.getList("sourceList");
            sourceList.clear();
            sourceList.addAll(input);       // 分布式实例都包含该数据

            // ④ 定义一个 job 去执行 pipeline；newJob() 返回 Job
            Job job = jet.newJob(p);

            // ⑤ join() 等待 job 执行完毕
            job.join();

            // ⑥ 执行完毕后从分布式 Map 获取结果
            IMap<String, Long> counts = jet.getMap("counts");
            System.out.println("count of 'jet' = " + counts.get("jet"));
        } finally {
            // ⑦ 切记：需要 shutdown
            jet.shutdown();
        }
    }
}
```

**逐条对照原文要点**：

| 原文要点 | 对应代码 / 说明 |
|---|---|
| 定义一个 job 去执行 pipeline | `Job job = jet.newJob(p);` |
| 创建 `JetInstance` 去执行 pipeline | `JetInstance jet = Jet.newJetInstance();` |
| 5-6 行代码拷贝 List 输入到分布式 List | 见 ③：拿到 `IList` → `clear()` → `addAll(input)` |
| `join()` 等待 `newJob()` 返回的 job 执行完毕 | `job.join();`（`newJob()` 返回 `Job`，对其调 `join()`） |
| 执行完毕后从分布式 Map 获取结果 | `jet.getMap("counts")` |
| **切记需要 shutdown** | `jet.shutdown();`（放在 `finally` 里最稳） |

> [!warning] 易错点（原文用"切记"强调，必考）
> **必须 shutdown Jet 实例。**
> 原因（原文原话）：**Jet 实例启动自己的线程，如果不关闭的话，Java 进程会一直存活，即使程序已经运行完毕。**
> 症状：main 方法跑完了，但 **JVM 不退出**（程序"卡住"不结束）。
> 原理：`JetInstance` 内部创建了**非守护线程（non-daemon thread）**，只要它们还活着，JVM 就不会退出。
> 对策：**`finally { jet.shutdown(); }`**，或用 try-with-resources / `Runtime.addShutdownHook`。

> [!warning] 易错点 2
> 输入数据必须**先放进分布式集合**。Jet 的 `Sources.list("sourceList")` 读的是**集群里的分布式 List**，不是你本地的 `ArrayList`。
> 忘了"拷贝 List 输入到分布式 List"这一步 → pipeline 读到空数据 → 结果为空（且不报错，最难排查）。

> [!note] 核心考点：`join()` 的作用
> `newJob()` 是**异步提交**——它立刻返回 `Job` 对象，job 在后台跑。
> `job.join()` **阻塞当前线程直到 job 完成**（成功或失败）。
> 若不等就取结果，会读到空 Map 或不完整数据。

> [!question] 自测
> 1. Pipeline 在 Jet 中扮演什么角色？
> 2. 本例 pipeline 的三段分别是什么？
> 3. 无限流上的聚合怎么做？为什么必须这样？
> 4. 为什么要用分布式 List 而不是本地 List 作数据源？
> 5. 忘了 `jet.shutdown()` 会怎样？根本原因是什么？
> 6. `newJob()` 与 `join()` 的关系？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

**A.1 入口与生命周期**

| API | 作用 |
|---|---|
| `Pipeline.create()` | 创建空 pipeline |
| `Jet.newJetInstance()` | 创建一个嵌入式 Jet 实例（含一个集群成员） |
| `Jet.bootstrappedInstance()` | 以引导方式创建实例 |
| `jet.newJob(pipeline)` | 提交 job（**异步**，返回 `Job`） |
| `jet.newJob(pipeline, JobConfig)` | 带配置提交（名字、处理保证、快照间隔等） |
| `job.join()` | 阻塞等待 job 完成 |
| `job.cancel()` / `job.suspend()` / `job.resume()` | 取消 / 挂起 / 恢复 |
| `job.getStatus()` | 查询状态 |
| `jet.shutdown()` | **关闭实例**（释放线程，让 JVM 能退出） |
| `jet.getList(name)` / `jet.getMap(name)` | 取分布式集合 |

**A.2 常用 Source / Sink**

| 类型 | Source | Sink |
|---|---|---|
| 分布式 List | `Sources.list(name)` | `Sinks.list(name)` |
| 分布式 Map | `Sources.map(name)` / `Sources.mapJournal(...)` | `Sinks.map(name)` |
| 文件 | `Sources.files(path)` | `Sinks.files(path)` |
| JDBC | `Sources.jdbc(...)` | `Sinks.jdbc(...)` |
| Kafka | `Sources.kafka(props, topic)` | `Sinks.kafka(props, topic)` |
| 调试 | — | `Sinks.logger()` |

**A.3 常用算子**

| 算子 | 作用 |
|---|---|
| `map` / `filter` / `flatMap` | 转换 / 过滤 / 展开 |
| `groupingKey(fn)` | 按 key 分组（**聚合前必调**） |
| `aggregate(AggregateOperations.xxx())` | 聚合：`counting()`、`summingLong()`、`averagingLong()`、`maxBy()`、`toList()` |
| `window(WindowDefinition)` | 定义窗口（**无界流聚合必需**） |
| `distinct()` / `sort()` / `merge()` | 去重 / 排序 / 合并流 |
| `join` / `hashJoin` | 流与流连接 |
| `Traversers.traverseArray(...)` | 在 `flatMap` 里展开数组 |

---

### 补充 B 窗口机制速查

> [!note] 补充
> 对应原文"将流分割为不同子集并且在每个子集上应用聚合"，此处把"子集"具体化为窗口类型。

| 窗口类型 | 定义 | 特点 |
|---|---|---|
| **滚动窗口（Tumbling）** | 固定长度、不重叠 | 每条数据属于**恰好一个**窗口 |
| **滑动窗口（Sliding）** | 固定长度 + 滑动步长 | 一条数据可属于**多个**窗口 |
| **会话窗口（Session）** | 按**不活跃间隙**切分 | 长度不固定，适合用户行为分析 |
| 全局窗口 | 全部数据一个窗口 | 仅对**有界流**有意义 |

```java
// 补充：10 秒滚动窗口 + 计数
p.readFrom(Sources.kafka(props, "events"))
 .withIngestionTimestamps()
 .window(WindowDefinition.tumbling(10_000))     // 10 秒滚动窗口
 .groupingKey(Event::getUserId)
 .aggregate(AggregateOperations.counting())
 .writeTo(Sinks.map("counts"));
```

| 时间语义 | 说明 |
|---|---|
| **处理时间**（processing time） | 按 Jet 节点的系统时钟；简单但受延迟影响 |
| **事件时间**（event time） | 按数据自带的时间戳；需要**水印（watermark）**处理乱序与迟到 |
| `withIngestionTimestamps()` | 以摄入时刻作为时间戳（折中方案） |

> [!warning] 易错点
> 无界流**不加 window 直接聚合** → 状态无限增长（OOM 风险）且**永不发出结果**。
> 这是初学者写 Jet/Flink 程序最常见的错误。

---

### 补充 C 与同类引擎对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 引擎 | 处理模型 | 部署形态 | 与 Jet 的关键差异 |
|---|---|---|---|
| **Hazelcast Jet** | **原生流式（native streaming）**，批是有界流 | **嵌入式库**为主 | 与 IMDG 无缝集成，无需外部集群；生态相对小 |
| Apache Flink | 原生流式 + 批 | 独立集群 / K8s | 生态最成熟、状态管理与 exactly-once 最强；运维重 |
| Spark Streaming | **微批（micro-batch）** | 独立集群 | 延迟较高（秒级）；批处理生态强 |
| Kafka Streams | 原生流式 | **嵌入式库** | 与 Kafka 强绑定，无需额外集群；只能处理 Kafka 数据 |
| Apache Beam | 统一编程模型（可跑在 Flink/Spark 上） | 依赖 runner | 抽象层，移植性好 |

**选型结论**：

1. 已在用 Hazelcast IMDG、想**就地加计算能力**、不想引入新集群 → **Jet**。
2. 需要最强的状态管理、事件时间语义、大规模生产流处理 → **Flink**。
3. 数据全在 Kafka、想要轻量嵌入式 → **Kafka Streams**。
4. 以批处理为主、流为辅 → **Spark**。

> [!info] 记忆锚点
> 建议自己画一张 Jet 程序的结构图：
> `Sources（集群分布式集合 / Kafka / 文件）→ [map/filter] → [window] → [groupingKey + aggregate] → Sinks（分布式 Map）`，外圈是 `JetInstance` 与 `Job`。
> 核心结论：**Pipeline 只描述 DAG，Job 才执行；Jet 实例持有非守护线程，用完必须 shutdown，否则 JVM 不退出。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. 用一句话定义 Hazelcast Jet。
> 2. Jet 把数据当什么看待？支持哪些数据源？
> 3. 无限流上如何执行聚合？原文的表述是什么？
> 4. 不加窗口直接对无界流聚合会有什么后果？
> 5. 三种窗口类型的区别？
> 6. Jet 的可扩展性来自什么机制？
> 7. Jet 与 Hazelcast IMDG 的分工？
> 8. Pipeline 在 Jet 中的地位？
> 9. 本例 pipeline 的三段（源/处理/汇）分别是什么？
> 10. Pipeline 本身会执行计算吗？谁来执行？
> 11. 输入数据为什么要先拷进分布式 List？
> 12. `newJob()` 返回什么？是同步还是异步？
> 13. `job.join()` 的作用？
> 14. 为什么必须 shutdown Jet 实例？根本原因是什么？
> 15. 忘了 shutdown 的症状是什么？
> 16. 事件时间与处理时间的区别？
> 17. Jet 相对 Flink 的主要优势与劣势？

## 相关笔记

- **Hazelcast**
- **流处理**
- **批处理**
- **窗口**
- **词频统计**
- **数据并行**
- [[Kafka]]
- **Apache Flink**
- **事件时间**
- **水印**
- **内存数据网格**
- **有向无环图**

