---
title: Spark（大数据并行计算框架 · 7 章合集）
source: "corpus/74e7a1cfee988110.txt; corpus/503c9c6324ecbc38.txt; corpus/a8609022b34995b8.txt; corpus/760412a4287d727a.txt; corpus/649d32c196799dbb.txt; corpus/d4532fc71f4c3c61.txt; corpus/060d6c6b9eebdf43.txt"
author: ""
tags:
  - 大数据与云原生/Spark
  - 分布式计算/RDD
  - 大数据/调优
  - 大数据/BDAS生态
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 71473
---

# Spark（大数据并行计算框架 · 7 章合集）

> [!abstract] 全书主线
> 一条"**是什么 → 怎么算 → 怎么跑 → 怎么写 → 生态 → 怎么调**"的完整链路：
> **第 1 章** 认清 Spark 是什么、与 MapReduce 差在哪、BDAS 生态与架构；**第 2 章** 安装部署；**第 3 章** 计算模型（**RDD** + 算子）；**第 4 章** 工作机制（调度 / I·O / 通信 / 容错 / **Shuffle**）；**第 6 章** 编程实战（WordCount / TOP K / 中位数 / 倒排索引 / CountOnce / 倾斜连接）；**第 8 章** BDAS 生态（Spark SQL / Shark / Spark Streaming）；**第 9 章** 性能调优。
>
> 全书的"隐藏主角"是 **RDD**：**它既是数据模型（分区 + 依赖），也是调度依据（宽依赖切 Stage），还是容错机制（**Lineage** 血统）**。理解了 RDD 的这三层身份，第 3、4、9 章会全部打通。

> [!warning] 语料说明（重要）
> 1. 7 份语料**均为纯文本抽取，不含任何 `<<<PAGE n>>>` 或 `<<<H1|…>>>` 标记**，因此本笔记**无法标注页码**，标题中的章节/小节编号**直接从原文正文中的编号提取**并原样保留。
> 2. 语料中原文编号存在**跳号**，本笔记**一律按原文保留、不代为补全**：
>    - 第 3 章：有 `3.1`、`3.2.1`、`3.2.2`、`3.2.3`、`3.3`、`3.3.1`（**无 `3.2` 父标题；`3.3.2`/`3.3.3` 不在语料内**）
>    - 第 4 章：从 `4.1.1` 直接开始（**无 `4.1` 父标题**）
>    - 第 8 章：`8.2.3` 之后直接到 `8.2.5`（**无 `8.2.4`**）
>    - 第 9 章：从 `9.1` 直接跳到 `9.2.1`（**无 `9.2` 父标题**），`9.2.3` 之后直接到 `9.2.5`（**无 `9.2.4`**）
> 3. **原目录缺第 5 章、第 7 章**，语料中亦无对应文件 → 见文末「未纳入源文件」。

---

## 目录概览

| 篇 | 章 | 标题 | 语料字符 |
|---|---|---|---|
| 第一部分 | 第 1 章 | Spark简介（1.1–1.4） | 7110 |
| 第一部分 | 第 2 章 | Spark集群的安装与部署（2.1–2.1.1） | 170 |
| 第二部分 | 第 3 章 | Spark计算模型（3.1–3.3.1） | 14652 |
| 第三部分 | 第 4 章 | Spark工作机制详解（4.1.1–4.6） | 23791 |
| 第四部分 | 第 6 章 | Spark编程实战（6.0–6.6） | 10859 |
| 第五部分 | 第 8 章 | BDAS简介（8.1–8.2.5） | 9136 |
| 第六部分 | 第 9 章 | 性能调优（9.1–9.2.5） | 5755 |

> [!tip] 复习路线建议
> 时间紧就走：**1.1（Spark vs MR 四条优势）→ 1.3（架构与流程）→ 3.2.1（RDD 五大内部属性 + 宽窄依赖）→ 4.1.1（Job 提交五步）→ 4.3（I/O 与 BlockManager）→ 4.5（Lineage/Checkpoint）→ 4.6（Shuffle 三阶段）→ 9.2.1（小分区合并 / 倾斜 / 并行度）**。

---

## 第一部分 基础与生态

### 第 1 章 Spark简介

> [!abstract] 本章主线
> 四个问题：**Spark 是什么**（1.1）→ **生态 BDAS 有什么**（1.2）→ **架构与运行流程长什么样**（1.3）→ **分布式架构与单机多核有什么不同**（1.4）。

#### 1.1 Spark是什么

| # | 要点 |
|---|---|
| ① | **Spark 是基于内存计算的大数据并行计算框架**。**Spark 基于内存计算，提高了在大数据环境下数据处理的实时性，同时保证了高容错性和高可伸缩性**，**允许用户将 Spark 部署在大量廉价硬件之上，形成集群** |
| ② | **BDAS 的目标：`one stack to rule them all`** —— 也就是说**在一套软件栈内完成各种大数据分析任务**。**相对于 MapReduce 上的批量计算、迭代型计算以及基于 Hive 的 SQL 查询，Spark 可以带来上百倍的性能提升** |
| ③ | **Spark 是一个计算框架**；而 **Hadoop 中包含计算框架 MapReduce 和分布式文件系统 HDFS**，更广泛地说还包括其生态系统上的其他系统（如 HBase、Hive 等）。**Spark 是 MapReduce 的替代方案，而且兼容 HDFS、Hive 等分布式存储层，可融入 Hadoop 的生态系统，以弥补 MapReduce 的不足** |

**Spark 相比 Hadoop MapReduce 的四条优势（必背）**：

| # | 维度 | MapReduce | Spark |
|---|---|---|---|
| **①** | **中间结果输出** | 计算引擎**通常会将中间结果输出到磁盘上**，进行存储和容错。出于任务管道承接的考虑，当一些查询翻译到 MapReduce 任务时，**往往会产生多个 Stage**，而这些**串联的 Stage 又依赖于底层文件系统（如 HDFS）来存储每一个 Stage 的输出结果** | **将执行模型抽象为通用的有向无环图执行计划（DAG）**，这样可以**将多 Stage 的任务串联或者并行执行，而无须将 Stage 中间结果输出到 HDFS 中** |
| **②** | **数据格式和内存布局** | **MapReduce Schema on Read 处理方式会引起较大的处理开销** | **抽象出分布式内存存储结构：弹性分布式数据集 RDD**，进行数据存储。**RDD 能支持粗粒度写操作，但对于读取操作，RDD 可以精确到每条记录**，这使得 RDD 可以用来作为分布式索引。**Spark 的特性是能够控制数据在不同节点上的分区，用户可以自定义分区策略，如 Hash 分区等**。**Shark 和 Spark SQL 在 Spark 的基础之上实现了列存储和列存储压缩** |
| **③** | **执行策略** | **MapReduce 在数据 Shuffle 之前花费了大量的时间来排序** | **可减轻上述问题带来的开销**。因为 **Spark 任务在 Shuffle 中不是所有情景都需要排序**，所以**支持基于 Hash 的分布式聚合**，调度中采用**更为通用的任务执行计划图（DAG）**，**每一轮次的输出结果在内存缓存** |
| **④** | **任务调度的开销** | **传统的 MapReduce 系统（如 Hadoop）是为了运行长达数小时的批量作业而设计的**，在某些极端情况下，**提交一个任务的延迟非常高** | **采用了事件驱动的类库 AKKA 来启动任务**，通过**线程池复用线程**来避免**进程或线程启动和切换开销** |

> [!note] 四条优势一句话串记
> **①不落盘（DAG 串 Stage）②有 RDD（可控分区 + 细粒度读）③不必强排序（Hash 聚合）④用 AKKA + 线程池（启动快）**。

> [!info] 与 AKKA 笔记的交叉
> 第 ④ 条提到的 **AKKA** 正是本 vault 中 [[AKKA]] 笔记的主题：**Actor + 邮箱 + 无锁并发**。Spark 用 AKKA 主要作为 **RPC/通信框架**（详见第 4.4.1 节），**并没有充分挖掘其并行计算能力**。

#### 1.2 Spark生态系统BDAS

- **伯克利将 Spark 的整个生态系统称为伯克利数据分析栈（BDAS）**。
- **其核心框架是 Spark**，同时 BDAS 涵盖：

| 子项目 | 定位 |
|---|---|
| **Spark SQL / Shark** | 支持**结构化数据 SQL 查询与分析**的查询引擎 |
| **MLbase / MLlib** | 提供**机器学习**功能的系统及底层的**分布式机器学习库** |
| **GraphX** | **并行图计算框架** |
| **Spark Streaming** | **流计算框架** |
| **BlinkDB** | **采样近似计算查询引擎** |
| **Tachyon** | **内存分布式文件系统** |
| **Mesos** | **资源管理框架** |

##### 1.2.1 Spark（核心组件）

- **Spark 是整个 BDAS 的核心组件，是一个大数据分布式编程框架**。
- **不仅实现了 MapReduce 的算子 `map` 函数和 `reduce` 函数及计算模型，还提供更为丰富的算子**，如 **`filter`、`join`、`groupByKey`** 等。
- **将分布式数据抽象为弹性分布式数据集（RDD）**，实现了**应用任务调度、RPC、序列化和压缩**，并为运行在其上的上层组件提供 API。
- **底层采用 Scala 这种函数式语言书写而成**，并且**所提供的 API 深度借鉴 Scala 函数式的编程思想，提供与 Scala 类似的编程接口**。

**Spark 的处理流程（主要对象为 RDD）**（原文字符画重排为阶段视图）：

```mermaid
flowchart LR
    subgraph 阶段1
        A1[data1] --> A1x[data1x]
        A2[data2] --> A2x[data2x]
        A3[data3] --> A3x[data3x]
    end
    A1x --> J1[join]
    A2x --> J1
    A3x --> J1
    subgraph 阶段2
        C1[data4] --> C1x[data4x] --> C1xx[data4xx]
        C2[data5] --> C2x[data5x] --> C2xx[data5xx]
        D1[data6] --> D1x[data6x]
        D2[data7] --> D2x[data7x]
        D1x --> U[union]
        D2x --> U
    end
    subgraph 阶段3
        J1 --> J2[join]
        C1xx --> J2
        C2xx --> J2
        U --> J2
    end
    J2 --> G[data]
```

> [!note] 核心结论
> **Spark 将数据在分布式环境下分区，然后将作业转化为有向无环图（DAG），并分阶段进行 DAG 的调度和任务的分布式并行处理。**

##### 1.2.2 Shark

- **Shark 是构建在 Spark 和 Hive 基础之上的数据仓库**。
- 它**提供了能够查询 Hive 中所存储数据的一套 SQL 接口，兼容现有的 Hive QL 语法**。
- **Shark 底层复用 Hive 的解析器、优化器以及元数据存储和序列化接口**。
- **Shark 会将 Hive QL 编译转化为一组 Spark 任务，进行分布式运算**。

##### 1.2.3 Spark SQL

- **Spark SQL 提供在大数据上的 SQL 查询功能**，**类似于 Shark 在整个生态系统中的角色**，**它们可以统称为 SQL on Spark**。
- **之前，Shark 的查询编译和优化器依赖于 Hive，使得 Shark 不得不维护一套 Hive 分支**；
- **而 Spark SQL 使用 Catalyst 做查询解析和优化器，并在底层使用 Spark 作为执行引擎实现 SQL 的 Operator**。
- **用户可以在 Spark 上直接书写 SQL**。

> [!warning] Shark 与 Spark SQL 的关键分野
> **Shark 依赖 Hive 优化器 → 必须维护 Hive 分支；Spark SQL 自研 Catalyst → 摆脱 Hive 依赖。** 这是 Spark SQL 最终取代 Shark 的根本原因（详见第 8.1.1 节）。

##### 1.2.4 Spark Streaming

- **Spark Streaming 通过将流数据按指定时间片累积为 RDD，然后将每个 RDD 进行批处理，进而实现大规模的流数据处理。**

> [!note] 一句话定性
> **微批（micro-batch）——把流切成 RDD，用批的方式处理流。** 详见第 8.2 节。

##### 1.2.5 GraphX

- **GraphX 基于 BSP 模型**，**在 Spark 之上封装类似 Pregel 的接口**，进行**大规模同步全局的图计算**。

##### 1.2.6 Tachyon

| 要点 | 说明 |
|---|---|
| 定位 | **Tachyon 是一个分布式内存文件系统，可以理解为内存中的 HDFS** |
| 性能设计 | **为了提供更高的性能，将数据存储剥离 Java Heap** |
| 用途 | **用户可以基于 Tachyon 实现 RDD 或者文件的跨应用共享**，并**提供高容错机制，保证数据的可靠性** |

> [!warning] "剥离 Java Heap" 为什么重要
> 放在 JVM 堆内 ⇒ **GC 扫描大对象、序列化/反序列化开销、进程崩溃即数据丢失**。**剥离堆（堆外内存）** 可以得到**可预测的内存行为 + 跨应用共享 + 更快的恢复**。

##### 1.2.7 Mesos

- **Mesos 是一个资源管理框架，提供类似于 YARN 的功能**。
- **用户可以在其中插件式地运行 Spark、MapReduce、Tez 等计算框架的任务。**

#### 1.3 Spark架构

- **Spark 是整个 BDAS 的核心。生态系统中的各个组件通过 Spark 来实现对分布式并行任务处理的程序支持。**

##### 1.3.1 Spark的代码结构

| 目录/模块 | 内容 |
|---|---|
| **`scheduler`** | 含有负责**整体的 Spark 应用、任务调度**的代码 |
| **`broadcast`** | 含有 **Broadcast（广播变量）**的实现代码，API 中是 **Java 和 Python API** 的实现 |
| **`deploy`** | 含有 **Spark 部署与启动运行**的代码 |
| **`common`** | **不是一个文件夹，而是代表 Spark 通用的类和逻辑实现** |
| **`metrics`** | 是**运行时状态监控逻辑代码**，**Executor 中含有 Worker 节点负责计算的逻辑代码** |
| **`partial`** | 含有**近似评估**代码 |
| **`network`** | 含有**集群通信模块**代码 |
| **`serializer`** | 含有**序列化模块**的代码 |
| **`storage`** | 含有**存储模块**的代码 |
| **`ui`** | 含有**监控界面**的代码逻辑。**其他的代码模块分别是对 Spark 生态系统中其他组件的实现** |
| **`streaming`** | 是 **Spark Streaming** 的实现代码 |
| **`YARN`** | 是 **Spark on YARN** 的部分实现代码 |
| **`graphx`** | 含有 **GraphX** 实现代码 |
| **`interpreter`** | 代码**交互式 Shell** |
| **`mllib`** | 代表 **MLlib 算法实现**的代码量 |
| **`sql`** | 代表 **Spark SQL** 的代码量 |

> [!warning] 两个易错点
> 1. **`common` 不是文件夹**（原文明确强调）—— 它指散落各处的通用类与逻辑。
> 2. **`metrics` 一句里混入了 Executor 的描述**，原文如此：Executor 中**含有 Worker 节点负责计算的逻辑代码**。

##### 1.3.2 Spark的架构

**① 分布式计算中的 Master-Slave 模型**：

| 角色 | 说明 |
|---|---|
| **Master** | 对应集群中**含有 Master 进程**的节点；**作为整个集群的控制器，负责整个集群的正常运行** |
| **Slave** | 集群中**含有 Worker 进程**的节点；**相当于是计算节点，接收主节点命令与进行状态汇报** |
| **Executor** | **负责任务的执行** |
| **Client** | 作为**用户的客户端，负责提交应用** |
| **Driver** | **负责控制一个应用的执行** |

```
                     +---------------------+
                     |       Driver        |
                     | +----------------+ |
Client-------------> | |  SparkContext  | |  <---ClusterManager----|-------> Worker
                     | |                | |                        |          Executor
                     | |  RDD DAG       | |                        |          Task  Task
                     | |  DAGScheduler  | |                        |
                     | |  TaskScheduler | |                        |-------> Worker
                     | |  SparkEnv      | |                                   Executor
                     | +----------------+ |                                   Task  Task
                     +---------------------+
```

**② 集群部署与执行角色**：

- **Spark 集群部署后，需要在主节点和从节点分别启动 Master 进程和 Worker 进程，对整个集群进行控制。**
- **在一个 Spark 应用的执行过程中，Driver 和 Worker 是两个重要角色**：
  - **Driver 程序是应用逻辑执行的起点，负责作业的调度，即 Task 任务的分发**；
  - **多个 Worker 用来管理计算节点和创建 Executor 并行处理任务**。
- **在执行阶段，Driver 会将 Task 和 Task 所依赖的 file 和 jar 序列化后传递给对应的 Worker 机器，同时 Executor 对相应数据分区的任务进行处理。**

**③ Spark 架构中的基本组件（必背清单）**：

| 组件 | 说明 |
|---|---|
| **`ClusterManager`** | **在 Standalone 模式中即为 Master（主节点），控制整个集群，监控 Worker**。**在 YARN 模式中为资源管理器** |
| **`Worker`** | **从节点，负责控制计算节点，启动 Executor 或 Driver**。**在 YARN 模式中为 NodeManager，负责计算节点的控制** |
| **`Driver`** | **运行 Application 的 `main()` 函数并创建 `SparkContext`** |
| **`Executor`** | **执行器，在 worker node 上执行任务的组件、用于启动线程池运行任务**。**每个 Application 拥有独立的一组 Executors** |
| **`SparkContext`** | **整个应用的上下文，控制应用的生命周期** |
| **`RDD`** | **Spark 的基本计算单元，一组 RDD 可形成执行的有向无环图 RDD Graph** |
| **`DAGScheduler`** | **根据作业（Job）构建基于 Stage 的 DAG，并提交 Stage 给 TaskScheduler** |
| **`TaskScheduler`** | **将任务（Task）分发给 Executor 执行** |
| **`SparkEnv`** | **线程级别的上下文，存储运行时的重要组件的引用** |
| **`SparkEnv` 内的重要组件** | `MapOutputTracker`（**负责 Shuffle 元信息的存储**）、`BroadcastManager`（**负责广播变量的控制与元信息的存储**）、`BlockManager`（**负责存储管理、创建和查找块**）、`MetricsSystem`（**监控运行时性能指标信息**）、`SparkConf`（**负责存储配置信息**） |

> [!warning] 原文编号重复
> 原文中 `RDD`、`DAGScheduler`、`TaskScheduler` 三项**都标着 `<6>`**（应为 `<6> <7> <8>`）。本笔记按原文保留编号说明这一事实，**语义以组件名为准**。

**④ Spark 的整体流程（必背）**：

```mermaid
flowchart LR
    A["Client 提交应用"] --> B["Master 找到一个 Worker 启动 Driver"]
    B --> C["Driver 向 Master 或资源管理器申请资源"]
    C --> D["将应用转化为 RDD Graph"]
    D --> E["DAGScheduler 将 RDD Graph 转化为 Stage 的 DAG<br/>提交给 TaskScheduler"]
    E --> F["TaskScheduler 提交任务给 Executor 执行"]
    F --> G["其他组件协同工作, 确保整个应用顺利执行"]
```

##### 1.3.3 Spark运行逻辑

| 要点 | 说明 |
|---|---|
| DAG 的形成 | **在 Spark 应用中，整个执行流程在逻辑上会形成有向无环图（DAG）**。**Action 算子触发之后，将所有累积的算子形成一个有向无环图，然后由调度器调度该图上的任务进行运算** |
| 与 MapReduce 的不同 | **Spark 的调度方式与 MapReduce 有所不同**。**Spark 根据 RDD 之间不同的依赖关系切分形成不同的阶段（Stage），一个阶段包含一系列函数执行流水线** |
| 数据流向 | **数据从 HDFS 输入 Spark，形成不同的 RDD，基于 RDD 执行操作，最后的操作结果再写入 HDFS** |

#### 1.4 分布式架构与单机多核架构的异同

| # | 要点 |
|---|---|
| ① | **在单机多核环境下，多 CPU 共享内存和磁盘**。**当系统所需的计算和存储资源不够，需要扩展 CPU 和存储时，单机多核系统显得力不从心** |
| ② | **大规模分布式并行处理系统是由许多松耦合的处理单元组成的**。**要注意的是，这里指的是处理单元而非处理器**。**每个单元内的 CPU 都有自己私有的资源，如总线、内存、硬盘等**。**这种结构最大的特点在于不共享资源**。**在不共享资源（Share Nothing）的分布式架构下，节点可以实现无限扩展，即计算能力和存储的扩展性可以成倍增长** |
| ③ | **在分布式运算下，数据尽量本地运算，减少网络 I/O 开销**。**由于大规模分布式系统要在不同处理单元之间传送信息，在网络传输少时，系统可以充分发挥资源的优势，达到高效率**。**也就是说，如果操作相互之间没有什么关系，处理单元之间需要进行的通信比较少，则采用分布式系统更好** |

> [!note] 三条浓缩
> - **单机多核 = Share Everything**（共享内存/磁盘）→ 扩展有上限。
> - **分布式 = Share Nothing**（各单元私有资源）→ 可无限扩展。
> - **适用判据**：**通信越少，越适合分布式**；反之强耦合、频繁交互的任务上分布式反而吃亏。
>
> ⇨ 这条也是"**移动计算比移动数据划算**"（数据本地性）的理论根源，与第 4.2 节调度、第 9.2.3 节网络优化直接相关。

### 第 2 章 Spark集群的安装与部署

> [!abstract] 本章定位
> 语料极短（仅 170 字符），只有 2.1 的概述与 2.1.1 的标题，**没有实际安装步骤**。本笔记如实呈现，不伪造命令。

#### 2.1 Spark的安装与部署

| 前置依赖（原文列举，顺序即安装顺序） | 说明 |
|---|---|
| ① **JDK、Scala** | **在 Linux 系统中安装 Spark 需要预先安装 JDK、Scala 等所需的依赖** |
| ② **持久化层** | **由于 Spark 是计算框架，所以需要预先在集群内有搭建好存储数据的持久化层，如 HDFS、Hive、Cassandra 等** |
| ③ **启动脚本** | **最后用户就可以通过启动脚本运行应用了** |

> [!note] 关键认知
> **Spark 只管算，不管存。** 存储必须另配（HDFS / Hive / Cassandra…），这是 Spark 能"融入 Hadoop 生态"的前提（呼应 1.1 第 ③ 条）。

#### 2.1.1 在Linux集群上安装与配置Spark

> [!warning] 原文缺失
> 语料中本节**只有标题 `2.1.1　在Linux集群上安装与配置Spark` 和一个孤立的 `1、`**，**没有任何安装步骤、配置文件内容或命令**。
> 本笔记**如实标注为原文缺失，不代为补全安装步骤**（如 `spark-env.sh`、`slaves`、`spark-defaults.conf`、`start-all.sh` 等均**未在语料中出现**）。
>
> 可对照复习的、语料中**确实出现**的部署/配置相关内容：
> - **1.3.2** —— 部署后需在**主节点启动 Master 进程、从节点启动 Worker 进程**
> - **4.2** —— 集群启动后用 **`jps`** 命令在主节点看到 `Master`、从节点看到 `Worker`
> - **4.2.1** —— 各运行模式（Standalone / Mesos / YARN）的资源调度配置
> - **9.1** —— 三种参数配置途径（`spark-env.sh` / `SparkConf` / `System.setProperty`）

---

## 第二部分 计算模型

### 第 3 章 Spark计算模型

> [!abstract] 本章主线
> **与 Hadoop 不同，Spark 一开始就瞄准性能**：**将数据（包括部分中间数据）放在内存，在内存中计算**。**用户将重复利用的数据缓存到内存，提高下次的计算效率，因此 Spark 尤其适合迭代型和交互型任务**。**Spark 需要大量的内存，但性能可随着机器数目呈多线性增长。**
> 本章三块：**程序模型（3.1）→ RDD 与数据存储（3.2.1–3.2.3）→ 算子分类与 Value 型算子（3.3 / 3.3.1）**。

#### 3.1 Spark程序模型

**一个完整的例子（"ERROR 日志计数"三步）**：

```scala
// ① SparkContext 中的 textFile 函数从 HDFS 读取日志文件，输出变量 file
val file = sc.textFile("hdfs://xxx")
// ② RDD 中的 filter 函数过滤带 "ERROR" 的行，输出 errors（errors 也是一个 RDD）
val errors = file.filter(line => line.contains("ERROR"))
// ③ RDD 的 count 函数返回 "ERROR" 的行数
errors.count()
```

> [!note] 核心追求（本章题眼）
> **RDD 操作起来与 Scala 集合类型没有太大差别，这就是 Spark 追求的目标：像编写单机程序一样编写分布式程序。**

**从 RDD 的转换和存储角度看这个过程**：

```
ERROR:error1
INFO:info2        -----textFile()----->  RDD 0  -----filter()----->  RDD 1  -----count()-----> Result RDD
ERROR:error2                              Partition 0..N                                        ResultPartition
ERROR:error3                                   ↓ put        get ↑  ↑ put           get ↑  put ↓
                                      Block Manager:  Block(Array) x4
                                      （ERROR: error1 / INFO: info2 / ... ）
```

| 概念 | 说明 |
|---|---|
| **用户程序** | 对 RDD 通过多个函数进行操作，将 RDD 进行转换 |
| **BlockManager** | **管理 RDD 的物理分区**；**每个 Block 就是节点上对应的一个数据块，可以存储在内存或者磁盘** |
| **Partition** | **RDD 中的 partition 是一个逻辑数据块，对应相应的物理块 Block** |
| **RDD 的本质** | **一个 RDD 在代码中相当于是数据的一个元数据结构**：**存储着数据分区及其逻辑结构映射关系**，**存储着 RDD 之前的依赖转换关系** |

#### 3.2.1 RDD简介

| # | 要点 |
|---|---|
| ① | **在集群背后，有一个非常重要的分布式数据架构，即弹性分布式数据集（resilient distributed dataset，RDD）**，**它是逻辑集中的实体，在集群中的多台机器上进行了数据分区**。**通过对多台机器上不同 RDD 分区的控制，就能够减少机器之间的数据重排（data shuffling）** |
| ② | **Spark 提供了 `partitionBy` 运算符，能够通过集群中多台机器之间对原始 RDD 进行数据再分配来创建一个新的 RDD** |
| ③ | **RDD 是 Spark 的核心数据结构，通过 RDD 的依赖关系形成 Spark 的调度顺序。通过对 RDD 的操作形成整个 Spark 程序** |
| ④ | **本质上是一个只读的分区记录集合。一个 RDD 可以包含多个分区，每个分区就是一个 dataset 片段。RDD 可以相互依赖** |

**两种依赖关系（必背定义）**：

| 依赖 | 定义 | 典型算子 |
|---|---|---|
| **narrow dependency（窄依赖）** | **RDD 的每个分区最多只能被一个 Child RDD 的一个分区使用** | **`map`** |
| **wide dependency（宽依赖）** | **多个 Child RDD 分区都可以依赖** | **`join`** |

> [!note] 原文表述
> **不同的操作依据其特性，可能会产生不同的依赖。例如 `map` 操作会产生 narrow dependency，而 `join` 操作则产生 wide dependency。**

**RDD 的两种创建方式**：

| 方式 | 说明 |
|---|---|
| **①** | **从 Hadoop 文件系统（或与 Hadoop 兼容的其他持久化存储系统，如 Hive、Cassandra、HBase）输入（如 HDFS）创建** |
| **②** | **从父 RDD 转换得到新的 RDD** |

**RDD 的两种操作算子**：

| 算子 | 语义 |
|---|---|
| **Transformation（变换）** | **延迟计算的** —— 也就是说**从一个 RDD 转换生成另一个 RDD 的转换操作不是马上执行，需要等到有 Actions 操作时，才真正触发运算** |
| **Action（行动）** | **Action 算子会触发 Spark 提交作业（Job），并将数据输出到 Spark 系统** |

**RDD 的五个重要内部属性（必背清单）**：

| # | 属性 |
|---|---|
| ① | **分区列表** |
| ② | **计算每个分片的函数** |
| ③ | **对父 RDD 的依赖列表** |
| ④ | **对 Key-Value 对数据类型 RDD 的分区器，控制分区策略和分区数** |
| ⑤ | **每个数据分区的地址列表（如 HDFS 上的数据块的地址）** |

> [!info] 五个属性的记忆口诀
> **分区（在哪）→ 函数（怎么算）→ 依赖（从哪来）→ 分区器（KV 怎么分）→ 地址（数据在哪台机器）**。
> 其中 **③依赖** 决定 **Stage 切分与容错**；**⑤地址** 决定 **数据本地性调度**。

#### 3.2.2 RDD与分布式共享内存的异同

**DSM 的特点与困境**：

- **在 DSM（分布式共享内存）系统中，应用可以向全局地址空间的任意位置进行读写操作**。
- **DSM 是一种通用的内存数据抽象，但这种通用性同时也使其在商用集群上实现有效的容错性和一致性更加困难。**

**RDD 的特点**：

| # | 要点 |
|---|---|
| ① | **RDD 是一种分布式的内存抽象**；**不仅可以通过批量转换创建（即"写"）RDD，还可以对任意内存位置读写**。**RDD 限制应用执行批量写操作，这样有利于实现有效的容错**。**特别是，由于 RDD 可以使用 Lineage（血统）来恢复分区，基本没有检查点开销**。**失效时只需要重新计算丢失的那些 RDD 分区，就可以在不同节点上并行执行，而不需要回滚（Roll Back）整个程序** |
| ② | **通过备份任务的复制，RDD 还可以处理落后任务（即运行很慢的节点），这点与 MapReduce 类似**。**DSM 则难以实现备份任务，因为任务及其副本均需读写同一个内存位置的数据** |
| ③ | **另外，RDD 支持粗粒度和细粒度的读操作**。**RDD 上的很多函数操作（如 `count` 和 `collect` 等）都是批量读操作，即扫描整个数据集，可以将任务分配到距离数据最近的节点上**。**同时，RDD 也支持细粒度操作，即在哈希或范围分区的 RDD 上执行关键字查找** |

**对比表（必背）**：

| 对比项 | **RDD** | **DSM** |
|---|---|---|
| **读** | **批量或细粒度的读操作** | **细粒度读操作** |
| **写** | **批量转换操作** | **细粒度转换操作** |
| **一致性** | **不重要** | **取决于应用程序运行时间** |
| **容错性** | **细粒度，低开销，使用血统** | **需要检查点操作和程序回滚** |
| **落后任务的处理** | **任务备份、重新调度执行** | **很难处理** |
| **任务安排** | **基于数据存放的位置自动实现** | **取决于应用程序** |

> [!note] 与 DSM 相比，RDD 模型的两个优势（原文总结）
> **第一，对于 RDD 中的批量操作，运行时将根据数据存放的位置来调度任务，从而提高性能。**
> **第二，对于扫描类型操作，如果内存不足以缓存整个 RDD，就进行部分缓存，将内存容纳不下的分区存储到磁盘上。**

> [!warning] 反直觉结论：一致性"不重要"
> RDD 的**一致性不是主要关心的内容**——因为 **RDD 是只读的**（只通过批量转换产生新 RDD），不存在并发写，所以**不需要像 DSM 那样付出一致性代价**。这个前提在第 4.5.2 节 Checkpoint 处被再次引用。

#### 3.2.3 Spark的数据存储

| # | 要点 |
|---|---|
| ① | **Spark 数据存储的核心是弹性分布式数据集（RDD）**。**RDD 可以被抽象地理解为一个大的数组（Array），但是这个数组是分布在集群上的**。**逻辑上 RDD 的每个分区叫一个 Partition** |
| ② | **在 Spark 的执行过程中，RDD 经历一个个的 Transformation 算子之后，最后通过 Action 算子进行触发操作**。**逻辑上每经历一次变换，就会将 RDD 转换为一个新的 RDD**，**RDD 之间通过 Lineage 产生依赖关系，这个关系在容错中有很重要的作用**。**变换的输入和输出都是 RDD**。**RDD 会被划分成很多的分区分布到集群的多个节点中** |
| ③ | **分区是个逻辑概念，变换前后的新旧分区在物理上可能是同一块内存存储** —— **这是很重要的优化，以防止函数式数据不变性（immutable）导致的内存需求无限扩张** |

**RDD 数据存储模型示例**：

```
                        RDD 2（3 个分区：P1, P2, P3）
                    ┌───────────┼───────────┐
                    ↓           ↓           ↓
                   P1          P2          P3
Worker Node1    Worker Node2   Worker Node3   Worker Node4
  P1  P2          P3             P4             P5
   ↑   ↑           ↑              ↑              ↑
 ──┴───┴───────────┴──────────────┴──────────────┴──
                        RDD 1（5 个分区：p1..p5）
```

> [!note] 原文数值
> **RDD 1 含有 5 个分区（p1, p2, p3, p4, p5），分别存储在 4 个节点（Node1, Node2, Node3, Node4）中。**
> **RDD 2 含有 3 个分区（p1, p2, p3），分布在 3 个节点（Node1, Node2, Node3）中。**

**物理存储层面**：

| # | 要点 |
|---|---|
| ① | **在物理上，RDD 对象实质上是一个元数据结构，存储着 Block、Node 等的映射关系，以及其他的元数据信息**。**一个 RDD 就是一组分区**；**在物理数据存储上，RDD 的每个分区对应的就是一个 Block**，**Block 可以存储在内存，当内存不够时可以存储到磁盘上** |
| ② | **每个 Block 中存储着 RDD 所有数据项的一个子集**，**暴露给用户的可以是一个 Block 的迭代器**（例如，用户可以通过 **`mapPartitions`** 获得分区迭代器进行操作），**也可以就是一个数据项**（例如，通过 **`map`** 函数对每个数据项并行计算） |
| ③ | **如果是从 HDFS 等外部存储作为输入数据源，数据按照 HDFS 中的数据分布策略进行数据分区，HDFS 中的一个 Block 对应 Spark 的一个分区** |
| ④ | **同时 Spark 支持重分区，数据通过 Spark 默认的或者用户自定义的分区器决定数据块分布在哪些节点** |

**两种分区策略**：

| 策略 | 说明 |
|---|---|
| **Hash 分区** | **按照数据项的 Key 值取 Hash 值，Hash 值相同的元素放入同一个分区之内** |
| **Range 分区** | **将属于同一数据范围的数据放入同一分区** |

#### 3.3 Spark算子分类及功能

##### 3.3.0 Saprk算子的作用（原文写作 Saprk）

**Spark 数据空间的三个阶段（原文流程图重排）**：

```mermaid
flowchart LR
    subgraph 外部数据空间
        DS[分布式存储<br/>HDFS、Hive 等]
        SC[Scala 集合<br/>和数据类型]
    end
    DS -->|"输入函数 textFile"| R0[RDD_0]
    SC -->|"输入函数 parallelize"| R0
    R0 -->|"Transformation 算子<br/>filter、map 等"| R1[RDD_1]
    R1 --> R2[RDD_2]
    R2 -->|"Action 算子"| OUT[输出]
    R1 -.->|"Cache 算子"| MEM[缓存到内存]
    subgraph Spark运行时数据空间
        R0
        R1
        R2
        MEM
    end
```

| 阶段 | 说明 |
|---|---|
| **① 输入** | **在 Spark 程序运行中，数据从外部数据空间（如分布式存储：`textFile` 读取 HDFS 等，`parallelize` 方法输入 Scala 集合或数据）输入 Spark，数据进入 Spark 运行时数据空间，转化为 Spark 中的数据块，通过 `BlockManager` 进行管理** |
| **② 运行** | **在 Spark 数据输入形成 RDD 后便可以通过变换算子，如 `filter` 等，对数据进行操作并将 RDD 转化为新的 RDD，通过 Action 算子，触发 Spark 提交作业**。**如果数据需要复用，可以通过 `Cache` 算子，将数据缓存到内存** |
| **③ 输出** | **程序运行结束数据会输出 Spark 运行时空间，存储到分布式存储中（如 `saveAsTextFile` 输出到 HDFS），或 Scala 数据或集合中（`collect` 输出到 Scala 集合，`count` 返回 Scala int 型数据）** |

> [!note] RDD 是抽象类
> **Spark 的核心数据模型是 RDD，但 RDD 是个抽象类，具体由各子类实现**，**如 `MappedRDD`、`ShuffledRDD` 等子类**。**Spark 将常用的大数据操作都转化成为 RDD 的子类。**

**算子的三大分类**：

| 分类 | 说明 |
|---|---|
| **① Value 数据类型的 Transformation 算子** | **这种变换并不触发提交作业，针对处理的数据项是 Value 型的数据** |
| **② Key-Value 数据类型的 Transformation 算子** | **这种变换并不触发提交作业，针对处理的数据项是 Key-Value 型的数据对** |
| **③ Action 算子** | **这类算子会触发 `SparkContext` 提交 Job 作业** |

##### 3.3.1 Value型Transformation算子

**按输入分区与输出分区的关系分为 5 类**：

| # | 类型 |
|---|---|
| 1） | **输入分区与输出分区一对一型** |
| 2） | **输入分区与输出分区多对一型** |
| 3） | **输入分区与输出分区多对多型** |
| 4） | **输出分区为输入分区子集型** |
| 5） | **还有一种特殊的输入与输出分区一对一的算子类型：Cache 型** —— **`Cache` 算子对 RDD 分区进行缓存** |

###### 3.3.1.1 输入分区与输出分区一对一型

**① `map`**

- **将原来 RDD 的每个数据项通过 `map` 中的用户自定义函数 `f` 映射转变为一个新的元素**。
- **源码中的 `map` 算子相当于初始化一个 RDD，新 RDD 叫作 `MappedRDD`。**
- **但是实际只有等到 Action 算子触发后，这个 `f` 函数才会和其他函数在一个 Stage 中对数据进行运算。**

```
  v1                       v'1
  v2     --f: T -> U-->    v'2        （方框 = RDD 分区）
  v3                       v'3
```

**② `flatMap`**

- **将原来 RDD 中的每个元素通过函数 `f` 转换为新的元素，并将生成的 RDD 的每个集合中的元素合并为一个集合。**
- **内部创建 `FlatMappedRDD`。**

> [!note] 原文图示说明
> **外部大方框可以认为是一个 RDD 分区，小方框代表一个集合** —— **`V1、V2、V3` 在一个集合作为 RDD 的一个数据项，转换为 `V'1、V'2、V'3` 后，将集合拆散，形成为 RDD 中的数据项。**

**③ `mapPartitions`**

- **`mapPartitions` 函数获取到每个分区的迭代器**，**在函数中通过这个分区整体的迭代器对整个分区的元素进行操作**。
- **内部实现是生成 `MapPartitionsRDD`。**

```scala
// 原文示例：对分区中的数据过滤，>=3 的数据保留
f(iter) => iter.filter(_ >= 3)
// 含 1、2、3 的分区 → 只剩 3；含 4、5 的分区 → 保持 4、5
```

**④ `glom`**

- **`glom` 函数将每个分区形成一个数组**，**内部实现是返回的 `GlommedRDD`。**

```
含 V1、V2、V3 的分区  --glom-->  Array[(V1), (V2), (V3)]
含 U1、U2 的分区      --glom-->  Array[(U1), (U2)]
```

###### 3.3.1.2 输入分区与输出分区多对一型

**① `union`**

| 要点 | 说明 |
|---|---|
| 类型要求 | **使用 `union` 函数时需要保证两个 RDD 元素的数据类型相同** |
| 返回类型 | **返回的 RDD 数据类型和被合并的 RDD 元素数据类型相同** |
| 去重 | **并不进行去重操作，保存所有元素**。**如果想去重，可以使用 `distinct()`** |
| 语法糖 | **`++` 符号相当于 `union` 函数操作** |

> [!note] 原文图示说明
> **左侧的大方框代表两个 RDD，大方框内的小方框代表 RDD 的分区。右侧大方框代表合并后的 RDD，大方框内的小方框代表分区。**
> **含有 `V1, V2 … U4` 的 RDD 和含有 `V1, V8 … U8` 的 RDD 合并所有元素形成一个 RDD。`V1、V1、V2、V8` 形成一个分区，其他元素同理进行合并。**

**② `cartesian`**

- **对两个 RDD 内的所有元素进行笛卡尔积操作**。
- **操作后，内部实现返回 `CartesianRDD`。**

> [!note] 原文示例
> **V1 和另一个 RDD 中的 `W1、W2、Q5` 进行笛卡尔积运算形成 `(V1, W1)、(V1, W2)、(V1, Q5)`。**

> [!warning] 性能提示
> 笛卡尔积是 **O(N×M)**，在大数据量下极易把集群打爆。**除非明确知道一側很小，否则不要在生产用 `cartesian`。**

###### 3.3.1.3 输入分区与输出分区多对多型

**① `groupBy`**

- **将元素通过函数生成相应的 Key，数据就转化为 Key-Value 格式，之后将 Key 相同的元素分为一组。**

```
含 V1、V2、U1 的分区          (V, Seq(V1, V2))
                 --group by--> (U, (U1, U2))
含 W1、U2、W2 的分区          (W, (W1, W2))
```

> [!note] 原文说明
> **方框代表一个 RDD 分区，相同 key 的元素合并到一个组。例如，`V1、V2` 合并为一个 Key-Value 对，其中 key 为 `"V"`，Value 为 `"V1，V2"`，形成 `V, Seq(V1, V2)`。**

###### 3.3.1.4 输出分区为输入分区子集型

**① `filter`**

- **对元素进行过滤，对每个元素应用 `f` 函数，返回值为 `true` 的元素在 RDD 中保留，返回为 `false` 的将过滤掉。**

```
v1      f: T -> Boolean      v'1
v2  ---------------------->  （v2、v3 被过滤掉）
v3
```

> [!note] 原文说明
> **每个方框代表一个 RDD 分区。T 可以是任意的类型。通过用户自定义的过滤函数 f，对每个数据项进行操作，将满足条件、返回结果为 true 的数据项保留。例如，过滤掉 `V2、V3` 保留了 `V1`，将分区命名为 `V1'`。**

**② `distinct`**

- **`distinct` 将 RDD 中的元素进行去重操作。**

**③ `subtract`**

- **`subtract` 相当于进行集合的差操作** —— **RDD 1 去除 RDD 1 和 RDD 2 交集中的所有元素。**

**④ `sample`**

- **`sample` 将 RDD 这个集合内的元素进行采样，获取所有元素的子集。**
- **用户可以设定是否有放回的抽样、百分比、随机种子，进而决定采样方式。**

###### 3.3.1.5 Cache型

**① `cache`**

- **`cache` 将 RDD 元素从磁盘缓存到内存**，**相当于 `persist(MEMORY_ONLY)` 函数的功能**。

**② `persist`**

- **`persist` 函数对 RDD 进行缓存操作。**

```
v1(disk)                              v1(disk)
v2(disk)   --persist(MEMORY_AND_DISK)--> v2(disk)
v3(disk)                              v3(disk)

U1(disk)                              U'1(mem)
U2(disk)                              U'2(mem)
```

> [!note] 原文说明
> **方框代表 RDD 分区。`disk` 代表存储在磁盘，`mem` 代表存储在内存。数据最初全部存储在磁盘，通过 `persist(MEMORY_AND_DISK)` 将数据缓存到内存，但是有的分区无法容纳在内存** —— 例如：**将含有 V1、V2、V3 的 RDD 存储到磁盘，将含有 U1、U2 的 RDD 仍旧存储在内存**。

> [!warning] 本节未展开
> 语料中 **3.3.2（Key-Value 数据类型的 Transformation 算子）与 3.3.3（Action 算子）两节不在本语料内**（见「未纳入源文件」）。但第 6.0 节提供了大量 Key-Value/Action 算子的**实战代码**（`reduceByKey`、`reduce`、`collect`、`mapValues`、`flatMapValues`、`takeOrdered`、`distinct` 等），**可作为替代复习材料**。

---

## 第三部分 工作机制

### 第 4 章 Spark工作机制详解

> [!abstract] 本章主线
> 一张"**从提交到执行**"的全景图：**执行机制总览（4.1.1）→ 应用概念（4.1.2）→ 提交与执行方式（4.1.3）→ 调度与任务分配（4.2）→ I/O 机制（4.3）→ 通信模块（4.4）→ 容错机制（4.5）→ Shuffle 机制（4.6）**。
> 本章是全书**信息量最大**的一章（23k+ 字符），也是面试与调优的主战场。

##### 4.1.1 Spark执行机制总览

| # | 要点 |
|---|---|
| ① | **Spark 应用提交后经历了一系列的转换，最后成为 Task 在每个节点上执行**。**Spark 应用转换：RDD 的 Action 算子触发 Job 的提交，提交到 Spark 中的 Job 生成 RDD DAG，由 `DAGScheduler` 转化为 Stage DAG，每个 Stage 中产生相应的 Task 集合，`TaskScheduler` 将任务分发到 Executor 执行**。**每个任务对应相应的一个数据块，使用用户定义的函数处理数据块** |
| ② | **底层实现原理**：**通过 RDD 进行数据的管理，RDD 中有一组分布在不同节点的数据块**；**当 Spark 的应用在对这个 RDD 进行操作时，调度器将包含操作的任务分发到指定的机器上执行，在计算节点通过多线程的方式执行任务**。**一个操作执行完毕，RDD 便转换为另一个 RDD**。**Spark 为了系统的内存不至于快速用完，使用延迟执行的方式执行，即只有操作累计到 Action（行动），算子才会触发整个操作序列的执行，中间结果不会单独再重新分配内存，而是在同一个数据块上进行流水线操作** |
| ③ | **对 RDD 的块管理通过 `BlockManager` 完成**；**`BlockManager` 将数据抽象为数据块，在内存或者磁盘进行存储**，**如果数据不在本节点，则还可以通过远端节点复制到本机进行计算** |
| ④ | **在计算节点的执行器 Executor 中会创建线程池，这个执行器将需要执行的任务通过线程池并发执行**。**`TaskScheduler` 负责实际每个具体任务的物理调度，`DAGScheduler` 负责将作业拆分成不同阶段的具有依赖关系的多批任务，可以理解为 `DAGScheduler` 负责任务的逻辑调度** |

**提交并运行一个 Job 的五个基本步骤（必背）**：

```mermaid
flowchart TD
    A["① 划分 Stage"] --> B["② 生成 Job，提交 Stage"]
    B --> C["③ 任务集的提交"]
    C --> D["④ 任务作业完成状态的监控"]
    D --> E["⑤ 任务结果的获取"]
```

**① 划分 Stage**

- **当某个操作触发计算，向 `DAGScheduler` 提交作业时，`DAGScheduler` 需要从 RDD 依赖链最末端的 RDD 出发，遍历整个 RDD 依赖链，划分 Stage 任务阶段，并决定各个 Stage 之间的依赖关系。**
- **Stage 的划分是以 `ShuffleDependency` 为依据的** —— 也就是说**当某个 RDD 的运算需要将数据进行 Shuffle 时，这个包含了 Shuffle 依赖关系的 RDD 将被用来作为输入信息，构建一个新的 Stage**。
- **由此为依据划分 Stage，可以确保有依赖关系的数据能够按照正确的顺序得到处理和运算。**

**② 生成 Job，提交 Stage**

- 上一个步骤得到**一个或多个有依赖关系的 Stage**。
- **具体提交一个 Stage 时，首先判断该 Stage 所依赖的父 Stage 的结果是否可用**：
  - **如果所有父 Stage 的结果都可用，则提交该 Stage**；
  - **如果有任何一个父 Stage 的结果不可用，则迭代尝试提交父 Stage**。
- **所有迭代过程中由于所依赖 Stage 的结果不可用而没有提交成功的 Stage 都被放到 `waitingStages` 列表中等待将来被提交。**

> [!note] `waitingStages` 何时被重新扫描？
> 1. **当一个属于中间过程 Stage 的任务（这种类型的任务所对应的类为 `ShuffleMapTask`）完成以后**，`DAGScheduler` 会**检查对应的 Stage 的所有任务是否都完成了**；**如果是都完成了，则 `DAGScheduler` 将重新扫描一次 `waitingStages` 中的所有 Stage**，检查它们**是否还有任何依赖的 Stage 没有完成，如果没有就可以提交该 Stage**。
> 2. **此外，每当完成一次 `DAGScheduler` 的事件循环以后，也会触发一次从等待和失败列表中扫描并提交就绪 Stage 的调用过程。**

**③ 任务集的提交**

- **每个 Stage 的提交，最终是转换成一个 `TaskSet` 任务集的提交**；**`DAGScheduler` 通过 `TaskScheduler` 接口提交 `TaskSet`**。
- **这个 `TaskSet` 最终会触发 `TaskScheduler` 构建一个 `TaskSetManager` 的实例来管理这个 `TaskSet` 的生命周期**；**对于 `DAGScheduler` 来说提交 Stage 的工作到此就完成了**。
- **而 `TaskScheduler` 的具体实现则会在得到计算资源的时候，进一步通过 `TaskSetManager` 调度具体的 Task 到对应的 Executor 节点上进行运算。**

**④ 任务作业完成状态的监控**

- 要保证相互依赖的 job/stage 能够顺利调度执行，**`DAGScheduler` 就必然需要监控当前 Job / Stage 乃至 Task 的完成情况**。
- **这是通过对外（主要是对 `TaskScheduler`）暴露一系列的回调函数来实现的**。对于 `TaskScheduler` 来说，**这些回调函数主要包括任务的开始结束失败、任务集的失败**；**`DAGScheduler` 根据这些 Task 的生命周期信息进一步维护 Job 和 Stage 的状态信息**。
- **此外 `TaskScheduler` 还可以通过回调函数通知 `DAGScheduler` 具体的 Executor 的生命状态**：**如果某一个 Executor 崩溃了，或者由于任何原因与 Driver 失去联系了，则对应的 Stage 的 `shuffleMapTask` 的输出结果也将被标志为不可用**，**这也将导致对应 Stage 状态的变更，进而影响相关 Job 的状态，再进一步可能触发对应 Stage 的重新提交来重新计算获取相关的数据**。

**⑤ 任务结果的获取**

- **一个具体的任务在 Executor 中执行完毕以后，其结果需要以某种形式返回给 `DAGScheduler`**；**根据任务类型的不同，任务的结果的返回方式也不同**：

| 任务类型 | 返回内容 |
|---|---|
| **`ResultTask`**（FinalStage 对应的任务） | **返回给 `DAGScheduler` 的是运算结果本身** |
| **`ShuffleMapTask`** | **返回给 `DAGScheduler` 的是一个 `MapStatus` 对象**；**`MapStatus` 对象管理了 `ShuffleMapTask` 的运算输出结果在 `BlockManager` 里的相关存储信息，而非结果本身**，**这些存储位置信息将作为下一个 Stage 的任务的获取输入数据的依据** |

**结果大小的分流（必背数值）**：

> [!warning] 默认阈值约 10MB
> **而根据任务结果的大小的不同，`ResultTask` 返回的结果又分为两类**：
> - **如果结果足够小**，则**直接放在 `DirectTaskResult` 对象内**；
> - **如果超过特定尺寸（默认约 10MB）**，则**在 Executor 端会将 `DirectTaskResult` 先序列化，再把序列化的结果作为一个 Block 存放在 `BlockManager` 里**，**而后将 `BlockManager` 返回的 `BlockID` 放在 `IndirectTaskResult` 对象中返回给 `TaskScheduler`**；**`TaskScheduler` 进而调用 `TaskResultGetter` 将 `IndirectTaskResult` 中的 `BlockID` 取出并通过 `BlockManager` 最终取得对应的 `DirectTaskResult`**。
>
> **当然从 `DAGScheduler` 的角度来说，这些过程对它来说是透明的，它所获得的都是任务的实际运算结果。**

##### 4.1.2 Spark应用的概念

| # | 要点 |
|---|---|
| ① | **Spark 应用（Application）是用户提交的应用程序**。**执行模式有 Local、Standalone、YARN、Mesos**。**根据 Spark Application 的 Driver Program 是否在集群中运行，Spark 应用的运行方式又可以分为 Cluster 模式和 Client 模式** |

**应用的基本组件（必背）**：

| 组件 | 说明 |
|---|---|
| **① `Application`** | **用户自定义的 Spark 程序，用户提交后，Spark 为 App 分配资源，将程序转换并执行** |
| **② `Driver Program`** | **运行 Application 的 `main()` 函数并创建 `SparkContext`** |
| **③ `RDD Graph`** | **RDD 是 Spark 的核心结构，可以通过一系列算子进行操作（主要有 Transformation 和 Action 操作）**。**当 RDD 遇到 Action 算子时，将之前的所有算子形成一个有向无环图（DAG），也就是图中的 RDD Graph**。**再在 Spark 中转化为 Job，提交到集群执行**。**一个 App 中可以包含多个 Job** |
| **④ `Job`** | **一个 RDD Graph 触发的作业，往往由 Spark Action 算子触发，在 `SparkContext` 中通过 `runJob` 方法向 Spark 提交 Job**。**每个 Job 会根据 RDD 的宽依赖关系被切分很多 Stage，每个 Stage 中包含一组相同的 Task，这一组 Task 也叫 TaskSet** |
| **⑤ `Task`** | **一个分区对应一个 Task，Task 执行 RDD 中对应 Stage 中包含的算子**。**Task 被封装好后放入 Executor 的线程池中执行** |

> [!note] 层级关系速记
> **Application ⊃ Job ⊃ Stage ⊃ TaskSet = 一组 Task**
> 切分依据：**Action 触发 Job；宽依赖切 Stage；一个分区一个 Task。**

##### 4.1.3 应用提交与执行方式

**两种提交方式**：

| 方式 | 说明 |
|---|---|
| **①** | **Driver 进程运行在客户端，对应用进行管理监控** |
| **②** | **主节点指定某个 Worker 节点启动 Driver，负责整个应用的监控** |

> [!note] Driver 的本质
> **Driver 进程是应用的主控进程，负责应用的解析、切分 Stage 并调度 Task 到 Executor 执行，包含 `DAGScheduler` 等重要对象。**

###### 4.1.3.1 Driver在客户端运行（Client 模式）

```
              ↑---------> Client(Driver) <------↑
              ↑                 ↓ 提交App              ↑
              ↑                 ↓                      ↑
任务启动      ↑             Master                     ↑ 任务启动和反馈
和反馈        ↑                |                       ↑
              ↑    ↓------------------↓                ↑
              ↑    ↓                  ↓                ↑
              ↑---- Worker          Worker ------------↑
                  Executor          Executor
```

**作业执行流程（逐步）**：

1. **用户启动客户端，之后客户端运行用户程序，启动 Driver 进程。**
2. **在 Driver 中启动或实例化 `DAGScheduler` 等组件。**
3. **客户端的 Driver 向 Master 注册。**
4. **Worker 向 Master 注册，Master 命令 Worker 启动 Executor。**
5. **Worker 通过创建 `ExecutorRunner` 线程，在 `ExecutorRunner` 线程内部启动 `ExecutorBackend` 进程。**
6. **`ExecutorBackend` 启动后，向客户端 Driver 进程内的 `SchedulerBackend` 注册，这样 Driver 进程就能找到计算资源。**
7. **Driver 的 `DAGScheduler` 解析应用中的 RDD DAG 并生成相应的 Stage，每个 Stage 包含的 `TaskSet` 通过 `TaskScheduler` 分配给 Executor。**
8. **在 Executor 内部启动线程池并行化执行 Task。**

###### 4.1.3.2 Driver在Worker运行（Cluster 模式）

- **如果 Driver 在 Worker 启动执行，需要通过 `org.apache.spark.deploy.Client` 类执行应用。**

```
                        Client(Driver)
                              ↓ 提交App
                            Master
                              |
              ↓----------↓----------------↓
              ↓          ↓                ↓
           Worker     Worker            Worker
           Driver     Executor          Executor
              ↓-----------↑                ↑
              ↓------任务启动和反馈 -------↑
```

**应用执行流程（三步）**：

| 步 | 说明 |
|---|---|
| **1）** | **用户启动客户端，客户端提交应用程序给 Master** |
| **2）** | **Master 调度应用，针对每个应用分发给指定的一个 Worker 启动 Driver，即 `SchedulerBackend`**。**Worker 接收到 Master 命令后创建 `DriverRunner` 线程，在 `DriverRunner` 线程内创建 `SchedulerBackend` 进程**。**Driver 充当整个作业的主控进程**。**Master 会指定其他 Worker 启动 Executor，即 `ExecutorBackend` 进程，提供计算资源**。**流程和上面很相似，Worker 创建 `ExecutorRunner` 线程，`ExecutorRunner` 会启动 `ExecutorBackend` 进程** |
| **3）** | **`ExecutorBackend` 启动后，向 Driver 的 `SchedulerBackend` 注册，这样 Driver 获取了计算资源就可以调度和将任务分发到计算节点执行**。**`SchedulerBackend` 进程中包含 `DAGScheduler`，它会根据 RDD 的 DAG 切分 Stage，生成 `TaskSet`，并调度和分发 Task 到 Executor**。**对于每个 Stage 的 `TaskSet`，都会被存放到 `TaskScheduler` 中**。**`TaskScheduler` 将任务分发到 Executor，执行多线程并行任务** |

> [!info] Client 模式 vs Cluster 模式对比
> | 维度 | **Client 模式** | **Cluster 模式** |
> |---|---|---|
> | Driver 位置 | **客户端进程内** | **Master 指定的某个 Worker 上** |
> | 启动方式 | 客户端直接运行用户程序 | 通过 **`org.apache.spark.deploy.Client`** 类 |
> | 启动 Driver 的线程 | — | **`DriverRunner`** |
> | 注册方向 | `ExecutorBackend` → 客户端 Driver 的 `SchedulerBackend` | `ExecutorBackend` → Worker 上 Driver 的 `SchedulerBackend` |
> | 典型问题 | **客户端断开 ⇒ Driver 挂 ⇒ 作业失败** | 客户端可断开，作业继续 |

#### 4.2 Spark调度与任务分配模块

| # | 要点 |
|---|---|
| ① | **系统设计很重要的一环便是资源调度**。**设计者将资源进行不同粒度的抽象建模，然后将资源统一放入调度器，通过一定的算法进行调度，最终达到高吞吐量或者低访问延迟的目的**。**Spark 有多种运行模式，如 Local 模式、Standalone 模式、YARN 模式、Mesos 模式** |
| ② | **Spark 在 Standalone 模式下，集群启动之后，使用 `jps` 命令在主节点会看到 `Master` 进程，在从节点会看到 `Worker` 进程**。**其中，`Master` 负责接收客户端提交的作业，管理 `Worker`**。**提供了 Web UI 呈现集群运行时状态信息，方便用户诊断性能问题** |
| ③ | **在 Spark 的应用提交之后，Spark 调度应用**。**系统设计的一个核心就是调度**。**从 Spark 整体上看，调度可以分为 4 个级别**：**Application 调度、Job 调度、Stage 的调度、Task 的调度与分发** |

```mermaid
flowchart TD
    A[Application 调度] --> B[Job 调度]
    B --> C[Stage 的调度]
    C --> D[Task 的调度与分发]
```

##### 4.2.1 Spark应用程序之间的调度

| # | 要点 |
|---|---|
| ① | **每个应用拥有对应的 `SparkContext`**。**`SparkContext` 维持整个应用的上下文信息，提供一些核心方法，如 `runJob` 可以提交 Job**。**然后，通过主节点的分配获得独立的一组 Executor JVM 进程执行任务**。**Executor 空间内的不同应用之间是不共享的，一个 Executor 在一个时间段内只能分配给一个应用使用**。**如果多用户需要共享集群资源，依据集群管理者的配置，用户可以通过不同的配置选项来分配管理资源** |
| ② | **对集群管理者来说简单的配置方式就是静态配置资源分配规则**。**例如，在不同的运行模式下，用户可以通过配置文件中进行集群调度的配置**。**配置每个应用可以使用的最大资源总量、调度的优先级等** |

**三种运行模式的调度配置**：

| 模式 | 配置方式 |
|---|---|
| **Standalone** | **默认情况下，用户向以 Standalone 模式运行的 Spark 集群提交的应用使用 FIFO（先进先出）的顺序进行调度**。**每个应用会独占所有可用节点的资源** |
| **Mesos** | **如果用户在 Mesos 上使用 Spark，并且想要静态地配置资源的分配策略，则可以通过配置参数 `spark.mesos.coarse` 为 `true`，将 Mesos 配置为粗粒度调度模式** |
| **YARN** | **当 Spark 运行在 YARN 平台上时，用户可以在 YARN 的客户端通过配置 `--num-executors` 选项控制为这个应用分配多少个 Executor**，**然后通过配置 `--executor-memory` 及 `--executor-cores` 来控制应用被分到的每个 Executor 的内存大小和 Executor 所占用的 CPU 核数**。**这样便可以限制用户提交的应用不会过多地占用资源，让不同用户能够共享整个集群资源，提升 YARN 吞吐量** |

**Mesos 细粒度模式（重要补充）**：

> [!note] 如何开启
> **Mesos 中还可以配置动态共享 CPU core 的执行模式** —— **用户只需要使用 `mesos://URL` 而不配置 `spark.mesos.coarse` 参数为 `true`，就能以这种方式执行，使 Mesos 运行在细粒度调度模型下。**
>
> **在这种模式下，每个 Spark 应用程序还是会拥有独立和固定的内存分配**，**但是当应用占用的一些机器上不再运行任务、机器处于空闲状态时，其他机器可以使用这些机器上空闲的 CPU core 来执行任务**，**相当于复用空闲的 CPU 提升了资源利用率**。
> **这种模式在集群上再运行大量不活跃的应用情景下十分有用，如大量不同用户发起请求的场景。**

> [!tip] spark-submit 命令（按语料提到的参数整理）
> 语料在 4.2.1 的 YARN 部分明确提到 **`--num-executors` / `--executor-memory` / `--executor-cores`** 三个选项，它们是 `spark-submit` 的常用参数：
> ```bash
> spark-submit \
>   --class com.example.WordCount \
>   --master yarn \                  # Local / Standalone(spark://host:7077) / yarn / mesos://URL
>   --deploy-mode cluster \          # client(Driver在客户端) | cluster(Driver在Worker)
>   --num-executors 10 \             # 为该应用分配多少个 Executor
>   --executor-memory 4g \           # 每个 Executor 的内存大小
>   --executor-cores 2 \             # 每个 Executor 占用的 CPU 核数
>   /path/to/app.jar \
>   hdfs://input hdfs://output
> ```
> ⚠️ **语料中只出现了前三个参数的说明**，`--class` / `--master` / `--deploy-mode` 是 `spark-submit` 的标准参数，**语料未提及**，此处仅为让命令完整而标注。

##### 4.2.2 Spark应用程序内Job的调度

| # | 要点 |
|---|---|
| ① | **在 Spark 应用程序内部，用户通过不同线程提交的 Job 可以并行运行**。**这里所说的 Job 就是 Spark Action（如 `count`、`collect` 等）算子触发的整个 RDD DAG 为一个 Job**；**在实现上，算子中的本质是调用 `SparkContext` 中的 `runJob` 提交了 Job** |
| ② | **Spark 的调度器是完全线程安全的，并且支持一个应用处理多请求的用例（如多用户进行查询）** |

###### FIFO模式

- **在默认情况下，Spark 的调度器以 FIFO（先进先出）方式调度 Job 的执行。**
- **`FIFO Pool` 直接管理的是 `TaskSetManager`，每个 `TaskSetManager` 创建时都存储了其对应的 `StageID`，`FIFO pool` 最终根据 `StageID` 的顺序来调度 `TaskSetManager`。**
- **每个 Job 被切分为多个 Stage。第一个 Job 优先获取所有可用的资源，接下来第二个 Job 再获取剩余资源。以此类推，如果第一个 Job 并没有占用所有的资源，则第二个 Job 还可以继续获取剩余资源，这样多个 Job 可以并行运行。如果第一个 Job 很大，占用所有资源，则第二个 Job 就需要等待第一个任务执行完，释放空余资源，再申请和分配 Job。**

```
                        FIFO 模式
TaskSetManager --> TaskSetManager --> TaskSetManager --> TaskSetManager
      ↓                  ↓                  ↓                  ↓
      ----------------------------------------------------------
                        TaskScheduler 轮询
                              ↑
        ↑---------↑-----------↑--------------↑
     Executor  Executor    Executor       Executor
                ↑ 运行 task    ↑ 运行 task
               Task           Task
```

**两级排序逻辑（必背，也是最绕的一段）**：

| # | 说明 |
|---|---|
| ① | **在算法执行中，先看优先级，`TaskSet` 的优先级是 `JobID`，因为先提交的 `JobID` 小，所以就会被更优先地调度**。**这里相当于进行了两层排序**：**先看是否是同一个 Job 的 `TaskSet`，不同 Job 之间的 `TaskSet` 先排序** |
| ② | **最后执行的 `stageId` 最小为 0，最先应该执行的 `stageId` 最大**。**但是这里的调度机制是优先调度 `stageId` 小的**。**在 `DAGScheduler` 中控制 Stage 是否被提交到队列中，如果还有父母 Stage 未执行完，则该 Stage 的 `TaskSet` 不会提交到调度池中** —— **这就保证了虽然最先做的 Stage 的 id 大，但是排序完，由于后面的还没提交到调度池中，所以会先执行**。**由此可见，Stage 的 `TaskSet` 调度逻辑主要在 `DAGScheduler` 中，而 Job 调度由 FIFO 或者 FAIR 算法调度** |

> [!warning] 为什么"优先调度 stageId 小的"不会出错？
> 因为 **id 大的（先该执行的）先进入调度池**，**id 小的（后该执行的）还没被提交进来**（父母 Stage 未完，`DAGScheduler` 不放行）。
> 所以**调度池里永远只有"当前可执行"的那批 Stage**，"排 stageId 小者优先"就不会颠倒依赖顺序。
> **这是理解 Spark 调度的关键：调度顺序由 `DAGScheduler` 的"放行时机"保证，而不是靠 ID 大小本身。**

###### FAIR模式

- **在 FAIR 共享模式调度下，Spark 在多 Job 之间以轮询（round robin）方式为任务分配资源，所有的任务拥有大致相当的优先级来共享集群的资源。**
- **这就意味着当一个长任务正在执行时，短任务仍可以分配到资源，提交并执行，并且获得不错的响应时间。这样就不用像以前一样需要等待长任务执行完才可以。这种调度模式很适合多用户的场景。**
- **`FAIR` 调度器同样支持将 Job 分组加入调度池中调度，用户可以同时针对不同优先级对每个调度池配置不同的调度权重。这种方式允许更重要的 Job 配置在高优先级池中优先调度。**

> [!info] FIFO vs FAIR
> | 维度 | **FIFO** | **FAIR** |
> |---|---|---|
> | 默认？ | ✅ **默认** | 需配置 |
> | 资源分配 | **先到先得，第一个 Job 独占优先** | **多 Job 轮询（round robin）** |
> | 短任务 | 可能被大 Job 饿死 | **长任务执行时短任务仍能拿到资源** |
> | 适用 | 单用户/批处理 | **多用户、交互式查询** |
> | 高级能力 | — | **Job 分组进调度池 + 池权重** |

##### 4.2.3 Stage和TaskSetManager调度方式

**① Stage 的生成**：

| # | 要点 |
|---|---|
| a | **Stage 的调度是由 `DAGScheduler` 完成的**。**由 RDD 的有向无环图 DAG 切分出了 Stage 的有向无环图 DAG**。**Stage 的 DAG 通过最后执行的 Stage 为根进行广度优先遍历**；**如果提交的 Stage 仍有未完成的父母 Stage，则 Stage 需要等待其父 Stage 执行完才能执行** |
| b | **同时 `DAGScheduler` 中还维持了几个重要的 Key-Value 集合结构，用来记录 Stage 的状态，这样能够避免过早执行和重复提交 Stage** |
| c | **在 `TaskScheduler` 中将每个 Stage 中对应的任务进行提交分和调度**。**注意：一个应用对应一个 `TaskScheduler`，也就是这个应用中所有 Action 触发的 Job 中的 `TaskSetManager` 都是由这个 `TaskScheduler` 调度的** |

**② `TaskSetManager` 的调度**：

- **每个 Stage 对应的一个 `TaskSetManager` 通过 Stage 回溯到最源头缺失的 Stage 提交到调度池 `pool` 中**；
- **在调度池中，这些 `TaskSetManager` 又会根据 `Job ID` 排序，先提交的 Job 的 `TaskSetManager` 优先调度**；
- **然后一个 Job 内的 `TaskSetManager` ID 小的先调度**；
- **并且如果有未执行完的父母 Stage 的 `TaskSetManager`，则是不会提交到调度池中。**

#### 4.3 Spark I/O机制

##### 4.3.1 序列化

| # | 要点 |
|---|---|
| ① | **序列化是将对象转换为字节流，本质上可以理解为将链表存储的非连续空间的数据存储转化为连续空间存储的数组中**。**这样就可以将数据进行流式传输或者块存储**。**相反，反序列化就是将字节流转化为对象** |
| ② | **Spark 通过几种方式实现进程通信，包括 Actor 的消息模式、Java NIO 和 netty 的 OIO**。**序列化与反序列化的速度、序列化后的数据大小等都影响数据传输的速度，以致影响集群的计算效率**。**Spark 可以使用 Java 的序列化库，也可以使用 Kryo 序列化库** |

> [!note] Kryo 的优点（原文列举）
> **`Kryo` 具有紧凑、快速、轻量的优点，允许自定义序列化方法，且扩展性很好。**
> ⚠️ 原文写作 **`Kyro`**，本笔记按原文保留并标注，正确拼写为 **`Kryo`**。

##### 4.3.2 压缩

| # | 要点 |
|---|---|
| ① | **当大片连续区域进行数据存储并且存储区域中数据重复性高的状况下，数据适合进行压缩**。**数组或者对象序列化后的数据块可以考虑压缩**。**使数据紧缩，减少空间开销** |
| ② | **Spark 对压缩方式的选择采用了两种算法：Snappy 和 LZF**，**底层分别采用了两个第三方库实现**，**同时可以自定义其他压缩库对 Spark 进行扩展**。**Snappy 提供了更高的压缩速度，LZF 提供了更高的压缩比** |

**压缩格式及编解码器（必背）**：

| 算法 | 编解码器类 |
|---|---|
| **LZF** | **`org.apache.spark.io.LZFCompressionCodec`** |
| **Snappy** | **`org.apache.spark.io.SnappyCompressionCodec`** |

> [!note] Snappy 的定位
> **Snappy 通常在达到相当压缩的情况下，要比同类的 LZO、LZF、FastLZ 和 QuickLZ 等快速的压缩算法快。**

**在 Spark 程序中配置压缩（两种方式）**：

```bash
# ① 在 spark-env.sh 文件中配置
export SPARK_JAVA_OPTS="-Dspark.broadcast.compress"
```

```scala
// ② 在应用程序中配置（sc 是 SparkContext 对象，conf 是 SparkConf 对象）
val conf = sc.getConf
```

> [!note] 序列化和压缩的价值（原文结论）
> **在分布式计算中，序列化和压缩是两个重要的手段。**
> **Spark 通过序列化将链式分布的数据转化为连续分布的数据，这样就能够进行分布式的进程间数据通信，或者在内存进行数据压缩等操作，提升 Spark 的应用性能。**
> **通过压缩，能够减少数据的内存占用，以及 I/O 和网络数据传输开销。**

##### 4.3.3 Spark块管理

| # | 要点 |
|---|---|
| ① | **RDD 在逻辑上是按照 Partition 分块的，可以将 RDD 看成是一个分区作为数据项的分布式数组**。**这也是 Spark 在极力做到的一点，让编写分布式程序像编写单机程序一样简单**。**而物理上存储 RDD 是以 Block 为单位的，一个 Partition 对应一个 Block，用 Partition 的 ID 通过元数据的映射到物理上的 Block**，**而这个物理上的 Block 可以存储在内存，也可以存储在某个节点的 Spark 的硬盘临时目录** |
| ② | **整体的 I/O 管理分为以下两个层次** |

**两个层次**：

| 层次 | 说明 |
|---|---|
| **1）通信层** | **I/O 模块也是采用 Master-Slave 结构来实现通信层的架构，Master 和 Slave 之间传输控制信息、状态信息** |
| **2）存储层** | **Spark 的块数据需要存储到内存或者磁盘，有可能还需传输到远端机器，这些是由存储层完成的** |

###### 4.3.3.1 Spark存储（Store）模块简介

**实体和类 —— 三个维度**：

| 维度 | 类/组件 | 说明 |
|---|---|---|
| **① 管理和接口** | **`BlockManager`** | **当其他模块要和 storage 模块进行交互时，storage 模块提供了统一的操作类 `BlockManager`**，**外部类与 storage 模块打交道都需要调用 `BlockManager` 相应接口来实现** |
| **② 通信层** | **`BlockManagerMasterActor`** | **从主节点创建，从节点通过这个 Actor 的引用向主节点传递消息和状态** |
| | **`BlockManagerSlaveActor`** | **在从节点创建，主节点通过这个 Actor 的引用向从节点传递命令，控制从节点的块读写** |
| | **`BlockManagerMaster`** | **对 Actor 通信进行管理** |
| **③ 数据读写层** | **`DiskStore`** | **提供 Block 在磁盘上以文件形式读写的功能** |
| | **`MemoryStore`** | **提供 Block 在内存中的 Block 读写功能** |
| | **`ConnectionManager`** | **提供本地机器和远端节点进行网络传输 Block 的功能** |
| | **`BlockManagerWorker`** | **对远端数据的异步传输进行管理** |

**`BlockManager` 中的通信**：

| # | 要点 |
|---|---|
| ① | **主节点和从节点之间通过 Actor 传送消息来传递命令和状态**。**整体的数据存储通信仍相当于 Master-Slave 模型，节点之间传递消息和状态，Master 节点负责总体控制，Slave 节点接收命令、汇报状态** |
| ② | **`BlockManager` 的创建对于 Master 和 Slave 来说有所不同** |
| ②-1 | **`<1>` Master 端：`BlockManagerMaster` 对象拥有 `BlockManagerMasterActor` 的 actor 引用以及所有 `BlockManagerSlaveActor` 的 ref 引用** |
| ②-2 | **`<2>` Slave 端：对于 Slave，`BlockManagerMaster` 对象拥有 `BlockManagerMasterActor` 对象的 ref 的引用和自身 `BlockManagerSlaveActor` 的 actor 的引用**。**`BlockManagerMasterActor` 在 ref 和 Actor 之间通信，`BlockManagerSlaveActor` 在 ref 和 Actor 之间通信**。**`BlockManager` 在内部封装 `BlockManagerMaster`，并通过 `BlockManagerMaster` 进行通信**。**Spark 在各节点创建各自的 `BlockManager`，通过 `BlockManager` 对 storage 模块进行操作**。**`BlockManager` 对象在 `SparkEnv` 中创建，`SparkEnv` 相当于线程的上下文变量，在 `SparkEnv` 中也会创建很多的管理组件** |

**读写流程**：

**① 数据写入**（**读取流程和写入流程类似**），主要分为以下几步：

```mermaid
flowchart TD
    A["1) RDD 调用 compute() 方法进行指定分区的写入"]
    A --> B["2) CacheManager 中调用 BlockManager 判断数据是否已经写入，如果未写则写入"]
    B --> C["3) BlockManager 中数据与其他节点同步"]
    C --> D["4) BlockManager 根据存储级别写入指定的存储层"]
    D --> E["5) BlockManager 向主节点汇报存储状态"]
```

```
                       RDD
                        ↓
BlockManagerMaster   CacheManager
   Master Node          ↓
              ↑         ↓
              ↑<---- BlockManager
                        ↓
          ↓-------------↓------------------↓
          ↓             ↓            BlockManagerWorker
      MemoryStore    DiskStore             ↓
                                    ConnectionManager
```

**② 数据读取**：

- **在 RDD 类中，通过 `compute` 方法调用 `iterator` 读写某个分区（Partition），作为数据读取的入口。**
- **分区是逻辑概念，在物理上是一个数据块（block）。**

| 读取方式 | 说明 |
|---|---|
| **a. 本地读取** | **在本地同步读取数据块，首先看能否在内存读取数据块，如果不能读取，则看能否从 Tachyon 读取数据块，如果仍不能读取，则看能否从磁盘读取数据块** |
| **b. 远程读取** | **在 `BlockManagerWorker` 中调用 `syncGetBlock` 获取远端数据块，这里使用了 Future 模型** |

> [!info] 本地读取的三级回退顺序（必背）
> **内存 → Tachyon → 磁盘**。（Tachyon 即 1.2.6 节的分布式内存文件系统。）

**数据块读写管理**：

| # | 要点 |
|---|---|
| ① | **数据块的读写，如果在本地内存存在所需数据块，则先从本地内存读取，如果不存在，则看本地的磁盘是否有数据，如果仍不存在，再看网络中其他节点上是否有数据** |
| ② | **进行块读写是线程间同步的，确保只有一个线程写入数据块** |
| ③ | **在 `DiskStore` 中，一个 Block 对应一个文件**。**在 `DiskManager` 中，存储 `blockId` 和一个文件路径映射**。**数据块的读写入相当于读写文件流** |

#### 4.4 Spark通信模块

**分布式通信的几种方式（原文列举）**：

| 方式 | 说明 |
|---|---|
| **① RPC** | **RPC 是远程过程调用协议，基于 C/S 模型调用** |
| **② RMI** | **可以把 RMI 看做是用 Java 语言实现了 RPC 协议**。**RPC 不支持对象通信，RMI 支持对象传输，这也是 RMI 相比于 RPC 的优越之处** |
| **③ JMS** | — |
| **⑤ EJB** | **JAVAEE 标准** |
| **⑥ Web Service** | — |

> [!warning] 原文编号跳号
> 原文从 ③ 直接跳到 ⑤，**缺 ④**。本笔记按原文保留，不代为补全。

##### 4.4.1 通信框架AKKA

| # | 要点 |
|---|---|
| ① | **Spark 在模块间通信使用的是 AKKA 框架**。**AKKA 基于 Scala 开发，用于编写 Actor 应用**。**Actor 模型在并发编程中是比较常见的一种模型** |
| ② | **Actors 是一些包含状态和行为的对象**。**它们通过显式传递消息来进行通信，这些消息会被发送到它们的收件箱中（消息队列）**。**从某种意义上来说，Actor 是面向对象编程中最严格的实现形式**。**它们之间可以通过消息来通信**。**一个 Actor 收到其他 Actor 的信息后，可以根据需要做出各种响应**。**Actor 建立一个消息队列，每次收到消息后，放入队列，而它每次也从队列中取出消息体来处理**。**通常情况下，这个过程是循环的，让 Actor 可以时刻接收处理发送来的消息** |
| ③ | **AKKA Actor 树形结构**：**Actors 以树形结构组织起来**。**一个 Actor 可能会把自己的任务划分成更多更小的、利于管理的子任务**。**为了达到这个目的，它会开启自己的子 Actor，并负责监督这些子 Actor**。**每一个 Actor 都会有一个监督者，即创建这些 Actor 的 Actor** |
| ④ | **注意：一个 `ActorSystem` 是一个重量级的结构。它会分配 N 个线程。所以对于每一个应用来说，仅创建一个 `ActorSystem` 即可** |

**AKKA 的优势和特性（必背 5 条 + 原文数值）**：

| # | 特性 | 说明 |
|---|---|---|
| **1）** | **并行和分布式** | **AKKA 在设计时采用了异步通信和分布式架构** |
| **2）** | **可靠性** | **在本地/远程都有监控和恢复机制** |
| **3）** | **高性能** | **在单机环境中每秒可发送 50000000 个消息**；**1GB 内存中可创建和保持 2500000 个 Actor 对象** |
| **4）** | **去中心** | **区别于 Master-Slave 模式，采取无中心节点的架构** |
| **5）** | **可扩展性** | **可以在分布式环境下进行 Scale out，线性扩充计算能力** |

> [!note] Spark 对 AKKA 的实际用法（关键结论）
> **Spark 中并没有充分挖掘 AKKA 强大的并行计算能力，而是将其作为分布式系统中的 RPC 框架。**
> **很多组件封装为 Actor，进行控制和状态通信。**
> **Spark 中的 `Client`、`Master` 和 `Worker` 都是一个 Actor。**

> [!warning] 数值差异（与 [[AKKA]] 笔记对照）
> 本讲给出的 AKKA 性能指标是：**每秒 5000 万条消息、1GB 内存 250 万个 Actor**。
> 而 [[AKKA]] 笔记（来源 B 第 1 章）给出的是：**1G 内存可容纳数百万个 actors**。
> **两处表述量级一致（百万级），但本讲给出了更精确的 2500000，可互为印证。**

##### 4.4.2 Client、Master和Worker间的通信

**Standalone 模式下的角色**：

| 角色 | 职责 |
|---|---|
| **`Client`** | **提交作业** |
| **`Master`** | **接收作业，启动 Driver 和 Executor，管理 Worker** |
| **`Worker`** | **管理节点资源，启动 Driver 和 Executor** |

**模块间的主要消息传递（必背清单）**：

```
Client ----RegisterApplication---->  Master  ----LaunchedExecutor---->  Worker
       <---RegisteredApplication---          <---RegisterWorker--------
       <---ExecutorAdded-----------              RegisterWorkerFailed
       <---ExecutorUpdated---------              HeartBeat
                                                 ExecutorStateChanged
                                                 KillExecutor
```

| 方向 | 消息 | 含义 |
|---|---|---|
| **Client → Master** | **`RegisterApplication`** | **注册应用** |
| **Master → Client** | **`RegisteredApplication`** | **注册应用后，回复给 Client** |
| | **`ExecutorAdded`** | **通知 Client，Worker 已经启动了 Executor**，**当向 Worker 发送 `LaunchExecutor` 时，通知 Client Actor** |
| | **`ExecutorUpdated`** | **通知 Client，Executor 状态已更新** |
| **Master → Worker** | **`LaunchExecutor`** | **启动 Executor** |
| | **`RegisteredWorker`** | **Worker 注册的回复** |
| | **`RegisterWorkerFailed`** | **注册 Worker 失败的回复** |
| | **`KillExecutor`** | **停止 Executor 进程** |
| **Worker → Master** | **`RegisterWorker`** | Worker 注册 |
| | **`HeartBeat`** | 心跳 |
| | **`ExecutorStateChanged`** | Executor 状态变更 |

> [!warning] 原文拼写
> 语料中消息名写作 **`LanuchedExecutor`**（应为 `LaunchedExecutor`）、**`KillEexecotur`**（应为 `KillExecutor`）、**`ReigsteredApplication`**（应为 `RegisteredApplication`）。本笔记在表格中使用正确拼写，此处如实标注原文笔误。

#### 4.5 Spark容错机制

> [!abstract] 本节主线
> **在众多特性中，最难实现的是容错性。**

**两种容错方式的权衡（必背推理链）**：

| 方式 | 问题 |
|---|---|
| **数据检查点** | **面向大规模数据分析，数据检查点操作成本很高**：**需要通过数据中心的网络连接在机器之间复制庞大的数据集**，**而网络带宽往往比内存带宽低得多**，**同时还需要消耗更多的存储资源** |
| **记录数据的更新** | **但是，如果更新粒度太细太多，那么记录更新成本也不低** |

> [!note] Spark 的选择
> **因此，Spark 选择记录更新的方式。**
> **因此，RDD 只支持粗粒度转换，即在大量记录上执行的单个操作。**
> **将创建 RDD 的一系列 Lineage（即血统）记录下来，以便恢复丢失的分区。**
> **Lineage 本质上很类似于数据库中的重做日志（Redo Log），只不过这个重做日志粒度很大，是对全局数据做同样的重做进而恢复数据。**

##### 4.5.1 Lineage机制

**三个算子的血统（Lineage）关系图**：

```
lines                                  （HDFS errors 之上）
  ↓ filter(_.startWith("Error"))
errors
  ↓ filter(_.containsWith("Error"))
HDFS errors
  ↓ map(_.split('\t')(3))
time fields
```

> [!note] 原文说明
> **在 lines RDD 上执行 filter 操作，得到 errors，然后 filter、map 后得到新的 RDD。**
> **Spark 调度器以流水线的方式执行后三个转换，向拥有 errors 分区缓存的节点发送一组任务。**
> **此外，如果某个 errors 分区丢失，则 Spark 只在相应的 lines 分区上执行 filter 操作来重建该 errors 分区。**

**Lineage 简介**：

| 要点 | 说明 |
|---|---|
| 粒度 | **相比其他系统的细颗粒度的内存数据更新级别的备份或者 LOG 机制，RDD 的 Lineage 记录的是粗颗粒度的特定数据 Transformation 操作（如 filter、map、join 等）行为** |
| 恢复 | **当这个 RDD 的部分分区数据丢失时，它可以通过 Lineage 获取足够的信息来重新运算和恢复丢失的数据分区** |
| 代价 | **因为这种粗颗粒的数据模型，限制了 Spark 的运用场合，所以 Spark 并不适用于所有高性能要求的场景**，**但同时相比细颗粒度的数据模型，也带来了性能的提升** |

**两种依赖（本节给出更完整定义）**：

| 依赖 | 定义 |
|---|---|
| **Narrow Dependencies** | **父 RDD 的每一个分区最多被一个子 RDD 的分区所用**，**表现为一个父 RDD 的分区对应于一个子 RDD 的分区，或多个父 RDD 的分区对应于一个子 RDD 的分区**；**也就是说一个父 RDD 的一个分区不可能对应一个子 RDD 的多个分区** |
| **Shuffle Dependencies** | **存在一个父 RDD 的一个分区对应一个子 RDD 的多个分区**。**如果对应多个，则当容错重算分区时，因为父分区数据只有一部分是需要重算子分区的，其余数据重算就造成了冗余计算** |

**用在两个地方（必背）**：

> [!note] 原文结论
> **Narrow Dependency 和 Shuffle Dependency 的概念主要用在两个地方：**
> **一个是容错中相当于 Redo 日志的功能；**
> **另一个是在调度中构建 DAG 作为不同 Stage 的划分点。**

**容错原理（开销对比，必背）**：

| 依赖类型 | 重算开销 | 原因 |
|---|---|---|
| **Narrow Dependency** | **低 —— 只要把丢失的父 RDD 分区重算即可，不依赖于其他节点** | **在子 RDD 的分区丢失、重算父 RDD 分区时，父 RDD 相应分区的所有数据都是子 RDD 分区的数据，并不存在冗余计算** |
| **Shuffle Dependency** | **高 —— 需要父 RDD 的所有分区都存在，重算就很昂贵** | **丢失一个子 RDD 分区重算的每个父 RDD 的每个分区的所有数据并不是都给丢失的子 RDD 分区用的，会有一部分数据相当于对应的是未丢失的子 RDD 分区中需要的数据，这样就会产生冗余计算开销** |

> [!warning] 一句话记住
> **窄依赖：重算 1 个父分区，且这 1 个分区全部都是我要的（无冗余）。**
> **宽依赖：重算 N 个父分区，但每个分区里只有一部分是我要的（有冗余）。**
> **这就是 ShuffleDependency 开销更大的原因。**

##### 4.5.2 Checkpoint机制

**RDD 需要加检查点的两种情况（必背）**：

| # | 情况 |
|---|---|
| **1）** | **DAG 中的 Lineage 过长，如果重算，则开销太大（如在 PageRank 中）** |
| **2）** | **在 Shuffle Dependency 上做 Checkpoint（检查点）获得的收益更大** |

**Checkpoint 与 Lineage 的关系**：

| # | 要点 |
|---|---|
| ① | **由于 RDD 是只读的，所以 Spark 的 RDD 计算中一致性不是主要关心的内容** |
| ② | **在 RDD 计算中，通过检查点机制进行容错，传统做检查点有两种方式：通过冗余数据和日志记录更新操作**。**在 RDD 中的 `doCheckpoint` 方法相当于通过冗余数据来缓存数据，而之前介绍的血统就是通过相当粗粒度的记录更新操作来实现容错的** |
| ③ | **做检查点的 RDD 最好是在内存中已经缓存的 RDD，否则保存这个 RDD 在持久化的文件中需要重新计算，产生 I/O 开销** |
| ④ | **检查点（本质是通过将 RDD 写入 Disk 做检查点）是为了通过 Lineage 做容错的辅助**。**Lineage 过长会造成容错成本过高**，**这样就不如在中间阶段做检查点容错**，**如果之后有节点出现问题而丢失分区，从做检查点的 RDD 开始重做 Lineage，就会减少开销** |

> [!warning] 实践口诀
> **Checkpoint 前先 `cache`/`persist`** —— 否则 checkpoint 作业会**再算一遍 RDD**（一次为存盘、一次为实际使用），**白白多一个 Job**。这正是第 ③ 条"最好是在内存中已经缓存的 RDD"的含义。

#### 4.6 Shuffle机制

| # | 要点 |
|---|---|
| ① | **Shuffle 的本义：把一组有一定规则的数据打散重新组合转换成一组无规则随机数据分区**。**Spark 中的 Shuffle 更像是洗牌的逆过程，把一组无规则的数据尽量转换成一组具有一定规则的数据** |
| ② | **为什么 Spark 计算模型需要 Shuffle 过程？** **Spark 计算模型是在分布式的环境下计算的，这就不可能在单进程空间中容纳所有的计算数据来进行计算**，**这样数据就按照 Key 进行分区，分配成一块一块的小分区，打散分布在集群的各个进程的内存空间中**。**并不是所有计算算子都满足于按照一种方式分区进行计算**。**例如，当需要对数据进行排序存储时，就有了重新按照一定的规则对数据重新分区的必要**。**Shuffle 就是包裹在各种需要重分区的算子之下的一个对数据进行重新组合的过程** |
| ③ | **从逻辑上理解**：**由于重新分区需要知道分区规则，而分区规则按照数据的 Key 通过映射函数（Hash 或者 Range 等）进行划分**，**由数据确定出 Key 的过程就是 Map 过程，同时 Map 过程也可以做数据处理**，**Shuffle 将数据进行收集分配到指定 Reduce 分区**，**Reduce 阶段根据函数对相应的分区做 Reduce 所需的函数处理** |
| ④ | **从物理实现上看，Spark 的 Shuffle 分为两个阶段：`Shuffle Write` 和 `Shuffle Fetch` 阶段（`Shuffle Fetch` 中包含聚集 `Aggregate`）**。**在 Spark 中，整个 Job 转化为一个有向无环图（DAG）来执行，在整个 DAG 中是在每个 Stage 的承接阶段做 Shuffle 过程** |

**Shuffle 在 DAG 中的位置（原文示意重排）**：

```mermaid
flowchart TD
    subgraph S23["Stage2 / Stage3（先执行）"]
        P1["Pipe Line 算子执行<br/>(Filter、Map 等)"]
        W1["Shuffle Write 阶段<br/>按下一 Stage 分区数分 Bucket，写入磁盘"]
        P1 --> W1
    end
    W1 --> R1["Shuffle Read / Fetch 阶段<br/>（含 Aggregate）"]
    subgraph S1["Stage1"]
        R1 --> P2["Pipe Line 算子执行"]
        P2 --> W2["Shuffle Write 阶段"]
    end
    subgraph S0["Stage0"]
        W2 --> R2["Shuffle Read 阶段"]
        R2 --> P3["Pipe Line 算子执行"]
        P3 --> W3["Shuffle Write 阶段"]
    end
```

> [!note] 原文完整叙述
> **整个 Job 分为 Stage0~Stage3，4 个 Stage**，**首先从最上端的 Stage2、Stage3 执行**，**每个 Stage 对每个分区执行变换（transformation）的流水线式的函数操作**，**执行到每个 Stage 最后阶段进行 Shuffle Write，将数据重新根据下一个 Stage 分区数分成相应的 Bucket，并将 Bucket 最后写入磁盘。这个过程就是 Shuffle Write 阶段**。**执行完 Stage2、Stage3 之后，Stage1 去存储有 Shuffle 数据节点的磁盘 Fetch 需要的数据，将数据 Fetch 到本地后进行用户定义的聚集函数操作。这个阶段叫 ShuffleFetch，Shuffle Fetch 包含聚集阶段**。**这样一轮一轮的 Stage 之间就完成了 Shuffle 操作。**

**⑤ `Shuffle Write`**：

| 要点 | 说明 |
|---|---|
| 两种任务 | **Spark 中只分为两种任务：`ShuffleMapTask` 和 `ResultTask`** |
| **`ResultTask`** | **就是最底层的 Stage，也是整个任务执行的最后阶段将数据输出到 Spark 执行空间 Stage** |
| **`ShuffleMapTask`** | **除了这个阶段执行 `ResultTask`，其余阶段都执行 `ShuffleMapTask`** |

**⑥ `Shuffle Fetch`**：

- **`Shuffle Write` 阶段写到各个节点的数据，Reducer 端的节点通过拉取数据进而获取需要的数据，在 Spark 中这个叫 Fetch**。**这就需要 Shuffle Fetcher 将所需的数据拉过来**。
- **这里的 fetch 包括本地和远端，因为 shuffle 数据有可能一部分存储在本地。**
- **Spark 使用两套框架实现 Shuffle Fetcher：`NIO` 通过 Socket 连接去 fetch 数据；`OIO` 通过 Netty 去 Fetch 数据。**

**Shuffle Fetch 与 Aggregate 的数据流（原文示意重排）**：

```
Stage1: Hadoop RDD → MapPartitionsRDD (B→P)
                          | Shuffle Fetch |
Stage0: ShuffledRDD → MapPartitionsRDD → HDFS
                          ↓
                       Aggregate
        (K1,V1) → K1 → f(V1)          K1 → f(value)
        (K2,V2) → K2 → f(V2,V3)  →    K2 → f(value)
        (K2,V3) → Kn → f(Vn)          Kn → f(value)
        (Kn,Vn)
        ShuffledRDD      AppendOnlyMap     MapPartitionsRDD
        Partition K                        Partition X
```

> [!note] 边 Fetch 边处理
> **Shuffle Fetch 和聚集 Aggregate 的操作过程是边 Fetch 数据边处理，而不是一次性 Fetch 完再处理。**
> **Shuffle Fetch 得到一条 Key-Value 对，直接将其放进 `AppendOnlyMap` 中。**
> **如果该 HashMap 已经存在相应的 Key，那么直接处理用户自定义聚集函数，合并聚集数据。**

**⑦ `Shuffle Aggregator`**：

| # | 要点 |
|---|---|
| ① | **Hadoop MapReduce 的 Shuffle 过程中，Shuffle Fetch 过来的数据会进行归并排序（merge sort），使得相同 Key 下的不同 Value 按序归并到一起供 Reducer 使用**。**但是 Spark 认为并不是所有的情况下 Aggregator 都需要排序，强制的排序只会增加不必要的开销** |
| ② | **Spark 的聚集方式分为两种：不需要外排的和需要外排的**。**不需要外排的聚集，在内存中的 `AppendOnlyMap` 中对数据进行聚集**；**而需要外排的聚集，先在内存做聚集，当内存数据达到阈值时，将数据排序后写入磁盘**，**由于磁盘的每部分数据只是整体的部分数据，最后再将磁盘数据全部进行合并和聚集**。**实现上，分别采用了不同自定义容器收集聚集**。**Aggregator 采用封装好的数据容器存储 Key-Value，本质上是一个哈希表来存储** |
| ③ | **`AppendOnlyMap` 不需要外排的聚集**。**容器本质上可以理解为一个 HashMap**。**当要增加数据时，首先对关键字进行哈希运算查找存放位置，如果存放位置已经被占用，则通过探测方法来找下一个空闲位置**。**图中如果插入 `Key1-Value3`，则冲突两次，需要再哈希两次，找到新位置插入数据** |

```
追加数据 ↓ ↓
Key1 | value1 | ... | Key1 | Value2 | ....
 ↓                ↑
 └────────────────┘   （探测下一个空闲位置）
```

> [!warning] `AppendOnlyMap` 扩容阈值（必背数值）
> **当进行迭代 `AppendOnlyMap` 中的元素时，从前到后扫描输出。**
> **如果 Array 的利用率达到 70%，就扩张一倍，并对所有 Key 进行再哈希后，重新排列每个 Key 的位置。**

> [!info] Spark Shuffle 与 MapReduce Shuffle 的核心差异
> | 维度 | Hadoop MapReduce | Spark |
> |---|---|---|
> | 排序 | **Shuffle 之前花费大量时间排序**；Fetch 后**归并排序** | **不是所有情景都需要排序**；支持**基于 Hash 的分布式聚合** |
> | 输出 | 中间结果**落 HDFS** | Stage 中间结果**优先内存**，Shuffle Write 才落盘 |
> | 执行模型 | 多 Stage 串联，靠文件系统承接 | **DAG**，多 Stage 可串联/并行 |
> | 启动 | 进程级，延迟高 | **AKKA + 线程池复用**，延迟低 |

---

## 第四部分 编程实战

### 第 6 章 Spark编程实战

> [!abstract] 本章主线
> **6.0 RDD 上的函数解析（9 个算子的输入输出实测）** → **6.1 WordCount → 6.2 TOP K → 6.3 中位数 → 6.4 倒排索引 → 6.5 CountOnce → 6.6 倾斜连接**。
> 本章是**把第 3 章的算子落到真实问题**的一章，也是第 9 章调优的用例来源。

#### 6.0 RDD上的函数解析

**① `map`**

- **是对 RDD 中的每个元素都执行一个指定的函数来产生一个新的 RDD。任何原 RDD 中的元素在新 RDD 中都有且只有一个元素与之对应。**

```scala
scala> val a = sc.parallelize(1 to 9, 3)
scala> val b = a.map(x => x*2)
scala> a.collect
res10: Array[Int] = Array(1, 2, 3, 4, 5, 6, 7, 8, 9)
scala> b.collect
res11: Array[Int] = Array(2, 4, 6, 8, 10, 12, 14, 16, 18)
```

**② `flatMap`**

- **与 `map` 类似，区别是原 RDD 中的元素经 `map` 处理后只能生成一个元素，而原 RDD 中的元素经 `flatMap` 处理后可生成多个元素来构建新 RDD。**
- **举例：对原 RDD 中的每个元素 x 产生 y 个元素（从 1 到 y，y 为元素 x 的值）。**

```scala
scala> val a = sc.parallelize(1 to 4, 2)
scala> val b = a.flatMap(x => 1 to x)
scala> b.collect
res12: Array[Int] = Array(1, 1, 2, 1, 2, 3, 1, 2, 3, 4)
```

**③ `mapPartitions`**

- **`mapPartitions` 是 `map` 的一个变种。`map` 的输入函数是应用于 RDD 中每个元素，而 `mapPartitions` 的输入函数是应用于每个分区，也就是把每个分区中的内容作为整体来处理的。**
- **每个分区中的内容将以 `Iterator[T]` 传递给输入函数 `f`，`f` 的输出结果是 `Iterator[U]`。最终的 RDD 由所有分区经过输入函数处理后的结果合并起来的。**

```scala
scala> val a = sc.parallelize(1 to 9, 3)
scala> def myfunc[T](iter: Iterator[T]) : Iterator[(T, T)] = {
  var res = List[(T, T)]()
  var pre = iter.next while (iter.hasNext) {
    val cur = iter.next;
    res .::= (pre, cur) pre = cur;
  }
  res.iterator
}
scala> a.mapPartitions(myfunc).collect
res0: Array[(Int, Int)] = Array((2,3), (1,2), (5,6), (4,5), (8,9), (7,8))
```

> [!note] 原文说明
> **上述例子中的函数 `myfunc` 是把分区中一个元素和它的下一个元素组成一个 Tuple。因为分区中最后一个元素没有下一个元素了，所以 `(3,4)` 和 `(6,7)` 不在结果中。**

**④ `mapValues`**

- **`mapValues` 顾名思义就是输入函数应用于 RDD 中 Key-Value 的 Value，原 RDD 中的 Key 保持不变，与新的 Value 一起组成新的 RDD 中的元素。**
- **因此，该函数只适用于元素为 KV 对的 RDD。**

```scala
scala> val a = sc.parallelize(List("dog", "tiger", "lion", "cat", "panther", " eagle"), 2)
scala> val b = a.map(x => (x.length, x))
scala> b.mapValues("x" + _ + "x").collect
res5: Array[(Int, String)] = Array((3,xdogx), (5,xtigerx), (4,xlionx),(3,xcatx), (7,xpantherx), (5,xeaglex))
```

**⑤ `mapWith`**

- **`mapWith` 是 `map` 的另外一个变种，`map` 只需要一个输入函数，而 `mapWith` 有两个输入函数。**
- **第一个函数 `constructA` 是把 RDD 的 partition index（index 从 0 开始）作为输入，输出为新类型 `A`；第二个函数 `f` 是把二元组 `(T, A)` 作为输入（其中 `T` 为原 RDD 中的元素，`A` 为第一个函数的输出），输出类型为 `U`。**

```scala
val x = sc.parallelize(List(1,2,3,4,5,6,7,8,9,10), 3)
x.mapWith(a => a * 10)((a, b) => (b + 2)).collect
res4: Array[Int] = Array(2, 2, 2, 12, 12, 12, 22, 22, 22, 22)
```

> [!note] 原文解释
> **把 partition index 乘以 10，然后加上 2 作为新的 RDD 的元素。**

**⑥ `flatMapWith`**

- **`flatMapWith` 与 `mapWith` 很类似，都是接收两个函数，一个函数把 `partitionIndex` 作为输入，输出是一个新类型 `A`；另外一个函数是以二元组 `(T, A)` 作为输入，输出为一个序列，这些序列里面的元素组成了新的 RDD。**

```scala
scala> val a = sc.parallelize(List(1,2,3,4,5,6,7,8,9), 3)
scala> a.flatMapWith(x => x, true)((x, y) => List(y, x)).collect
res58: Array[Int] = Array(0, 1, 0, 2, 0, 3, 1, 4, 1, 5, 1, 6, 2, 7, 2,8, 2, 9)
```

**⑦ `flatMapValues`**

- **`flatMapValues` 类似于 `mapValues`，不同之处在于 `flatMapValues` 应用于元素为 KV 对的 RDD 中的 Value。每一个元素的 Value 被输入函数映射为一系列的值，然后这些值再与原 RDD 中的 Key 组成一系列新的 KV 对。**

```scala
scala> val a = sc.parallelize(List((1,2),(3,4),(3,6)))
scala> val b = a.flatMapValues(x=>x.to(5))
scala> b.collect
res3: Array[(Int, Int)] = Array((1,2), (1,3), (1,4), (1,5), (3,4), (3,5))
```

> [!note] 原文说明
> **上述例子中原 RDD 中每个元素的值被转换为一个序列（从其当前值到 5），比如第一个 KV 对 `(1,2)`，其值 2 被转换为 2、3、4、5。然后其再与原 KV 对中 Key 组成一系列新的 KV 对 `(1,2),(1,3),(1,4),(1,5)`。**

**⑧ `reduce`**

- **`reduce` 将 RDD 中元素两两传递给输入函数，同时产生一个新的值，新产生的值与 RDD 中下一个元素再被传递给输入函数直到最后只有一个值为止。**

```scala
scala> val c = sc.parallelize(1 to 10)
scala> c.reduce((x, y) => x + y)
res4: Int = 55
```

**⑨ `reduceByKey`**

- **对元素为 KV 对的 RDD 中 Key 相同的元素的 Value 进行 reduce，因此，Key 相同的多个元素的值被 reduce 为一个值，然后与原 RDD 中的 Key 组成一个新的 KV 对。**

```scala
scala> val a = sc.parallelize(List((1,2),(3,4),(3,6)))
scala> a.reduceByKey((x,y) => x + y).collect
res7: Array[(Int, Int)] = Array((1,2), (3,10))
```

> [!note] 原文说明
> **上述例子中，对 Key 相同的元素的值求和，因此 Key 为 3 的两个元素被转为了 `(3,10)`。**

**`collect`**：**把 RDD 中的所有元素倒入 Scala 集合类型。**

> [!warning] 原文代码笔误汇总（照抄无法编译，务必标注）
> 1. **`mapValues` 示例**：`sc.parallelize(List("dog", ..., " eagle"), 2)` 中 **`" eagle"` 前多一个空格** → 其长度为 5（而非 6），与输出 `(5,xeaglex)` 一致，说明**原意应为 `"eagle"`**。
> 2. **`mapWith` 示例**：`(a, b) => (b + 2)` 中**参数 `a` 未被使用**，且 `b + 2` 实际等于 `partitionIndex*10 + 2`，**与原文"加上 2"的解释吻合但与参数命名矛盾**（应为 `(t, a) => a + 2`）。
> 3. **`mapPartitions` 示例**：`res .::= (pre, cur) pre = cur;` **两条语句写在同一行且缺分号**。
> 4. **`flatMapValues` 示例输出**：`(3,4),(3,5)` —— 原 RDD 中 `(3,6)` 的 `6.to(5)` 为空序列，故 `(3,6)` 不出现，**逻辑自洽**。
> **本笔记按原文保留全部代码，不代为修正。**

#### 6.1 WordCount

**① 实例描述**

| 项 | 内容 |
|---|---|
| **输入** | `Hello World Bye World` / `Hello Hadoop Bye Hadoop` / `Bye Hadoop Hello Hadoop` |
| **输出** | `<Bye, 3>`、`<Hadoop, 4>`、… |

**② 设计思路**

- **在 map 阶段会将数据映射为**：`<Hello, 1>`、`<World, 1>`、`<Bye, 1>`、`<World, 1>`、`<Hello, 1>`…
- **在 reduceByKey 阶段将相同 key 的数据合并，并将结果相加**：`<Bye, 1, 1, 1>`、`<Hadoop, 1, 1, 1, 1>`…

**③ Code（Scala）**

```scala
// ① 初始化
import org.apache.spark._
import SparkContext._

val sc = new SparkContext(arg(0), "WordCount", System.getenv("Spark_HOME"), seq(System.getenv("SPARK_TEST_JAR")))

// ② 加载输入数据
// 从 HDFS 上读取文本数据，可以使用 SparkContext 中的 textFile 函数将输入文件转换为一个 RDD，
// 该函数采用 Hadoop 的 TextInputFormat 解析输入数据
val textRDD = sc.textFile(args(1))
// textFile 中的每个 Hadoop Block 相当于一个 RDD 分区

// ③ 词频统计
// case(key, value) 是 RDD 原始值，key 是偏移量，value 是每行字符串的值
val result = textRDD.flatMap{case(key, value) => value.toString().split("\\s+")}.map(word=>(word,1)).reduceByKey(_+_);

// ④ 存储结果
// 可以用 SparkContext 中的 saveAsTextFile 函数将数据集保存到 HDFS 目录下
result.saveAsTextFile(args(2))

// 另一种只打印的方式：
val result = textRDD.flatMap(_.split(" ")).map((_, 1)).reduceByKey(_+_).collect().foreach(println)
```

> [!note] 关键知识点
> - **`textFile` 采用 Hadoop 的 `TextInputFormat` 解析输入数据** ⇒ **`textFile` 中的每个 Hadoop Block 相当于一个 RDD 分区**（呼应 3.2.3：*HDFS 中的一个 Block 对应 Spark 的一个分区*）。
> - **`reduceByKey` 是 Transformation，`collect` / `saveAsTextFile` 才是触发的 Action**（呼应 3.2.1）。
> - 原文 `arg(0)`、`seq(...)` 为笔误（应为 `args(0)`、`Seq(...)`），本笔记按原文保留。

#### 6.2 TOP K

| # | 要点 |
|---|---|
| ① | **TOP K 算法有两步，一是统计词频，二是找出词频最高的前 K 个词** |
| ② | **实例描述**：假设取 TOP1，输入同上三行文本 → 输出 **"词 Hadoop 词频 4"** |
| ③ | **设计思路**：**首先统计 WordCount 的词频，将数据转换为（词，词频）的数据对**；**第二个阶段采用分治的思想，求出 RDD 每个分区的 TOP K，最后将每个分区的 TOP K 结果结合并产生新的集合，在集合中统计出 TOP K 的结果**。**每个分区由于存储在单机的，所以可以采用单机求 TOP K 的方式** |

```scala
import org.apache.spark.SparkContext
import org.apache.spakr.SparkContext._

object TopK {
	def main(args: Array[String]) {
		// 执行 wordcount，统计出最高词频
		val spark = new SparkContext("local", "Topk", System.getenv("SPARK_HOME"), SparkContext.jarOfClass(this.getClass))
		val count = spark.textFile("data").flatMap(line => line.split(" ")).map(word => (word,1)).readuceByKey(_ + _)
		// 统计 RDD 每个分区内的 TOP K 查询
		val topK = count.mapPartitions(iter => {
			while (iter.hasNext) {
				putToHeap(iter.next())
			}
			getHeap().iterator
		}).collect()
		// 将每个分区内统计出的 TopK 查询合并成一个新的集合，统计出 TopK 查询
		val iter = topK.iterator
		while (iter.hasNext) {
			putToHeap(iter.next())
		}
		val outiter = getHeap().iterator
		// 输出 top K 的值
		while (ouiter.hasNext) {
			println("词频: "+outiter.next()._1 +" 词："+outiter.next()._2)
		}
		spark.stop()
	}
	def putToHeap(iter: (String, Int)) {
		// 数据加入含 K 个元素的堆中
	}
	def getHeap(): Array[(String, Int)] = {
		// 获取含 K 个元素的堆中的元素
		val a = new Array[(String, Int)]()
		..
	}
}
```

> [!warning] 原文代码错误（照抄无法编译）
> 1. **`import org.apache.spakr.SparkContext._`** —— `spakr` 应为 **`spark`**。
> 2. **`.readuceByKey(_ + _)`** —— 应为 **`reduceByKey`**（多了一个 `a`）。
> 3. **`while (ouiter.hasNext)`** —— 变量名应为 **`outiter`**。
> 4. **输出处连续两次调用 `outiter.next()`**，第二次调用会**取走下一个元素**，打印结果与语义不符（"词频/词"来自不同元素）。
> 5. `putToHeap` / `getHeap` **只有空壳**，堆逻辑未实现。
> **本笔记按原文保留，不代为修正。**

> [!note] 算法要点（值得记住的"分治 + 堆"套路）
> 1. **分区内用 K 大小的小顶堆求局部 TOP K** → `mapPartitions` + `getHeap().iterator`。
> 2. **`collect()` 到 Driver** → 再对所有局部 TOP K 做一次堆归并。
> 3. 这样**网络传输量从 N 降到 分区数 × K**。

#### 6.3 中位数

| # | 要点 |
|---|---|
| ① | **实例描述**：若有很大一组数据，数据的个数是 N，**在分布式数据存储情况下，找到这 N 个数的中位数**。输入 `1、2、3、4、5、6、7、8、9、11、12、34` → 输出 **`6`** |
| ② | **设计思路**：**假设数据已经预先排序：将整个数据空间划分为 K 个桶**。**第一轮，在 `mapPartition` 阶段先将每个分区内的数据划分为 K 个桶，统计桶中的数据量，然后通过 `reduceByKey` 聚集所有 RDD 每个桶中的数据量**。**第二轮，根据桶统计的结果和总的数据量，可以判断数据落在哪个桶里，以及中位数的偏移量（offset）**。**针对这个桶的数据进行排序或采用 Top K 的方式，获取到偏移为 offset 的数据** |

```scala
import org.apache.spark.(SparkContext, SparkConf)
import org.apache.spakr.SparkContext.rddToPairRDDFcuntions)
object Median {
	def main(args: Array[String]) {
		val conf = new SparkContext().setAppName("Spark Pi")
		val spark = new SparkContext(conf)
		// 通过 textFile 读入的是字符串型，所以要进行类型转换
		val data = spark.textFile("data").flatMap(x=>x.split(' ')).map(x=>x.toInt)
		// 将数据逻辑划分为 4 个桶，用户自行设置桶的数量，统计每个桶中落入的数据量
		val mappeddata = data.map(num => {
			(num/4, num)
		})
		// 每个桶的个数
		val count = mappeddata.reduceByKey((a,b) => {
			a+b
		}).collect()
		// 根据总的数据量，逐次根据桶序号由低到高依次累加，判断中位数落在哪个桶中，并获取到中位数在桶中偏移量
		val sum_count = count.map(data => {
			data._2
		}).sum
		var temp = 0
		var index = 0
		var mid = sum_count/2
		for (i <= 0 to 10) {
			temp=temp+count(i)
			if (temp >= mid) {
				index = i
				break
			}
		}
		// 中位数在桶中偏移量
		val offset = temp = mid
		// 获取到中位数所在桶中的偏移量为 offset 的数，也就是中位数
		val result = mappeddata.filter(num => num._1 == index).takeOrdered(offset)
		println(result(offset))
		spark.stop()
	}
}
```

> [!warning] 原文代码错误（较多，务必标注）
> 1. `import org.apache.spark.(SparkContext, SparkConf)` —— **括号应为花括号**。
> 2. `import org.apache.spakr.SparkContext.rddToPairRDDFcuntions)` —— **`spakr` 拼错 + `Fcuntions` 拼错 + 括号不匹配**。
> 3. `val conf = new SparkContext().setAppName("Spark Pi")` —— **类型错误**：`setAppName` 属于 `SparkConf`，且 **appName 写成了 "Spark Pi"**（与中位数无关）。
> 4. `for (i <= 0 to 10)` —— **语法错误**，应为 `for (i <- 0 to 10)`。
> 5. `val offset = temp = mid` —— **应为 `temp - mid`**（`=` 是赋值/比较误用）。
> 6. `count(i)` —— `count` 是 `Array[(Int, Int)]`，**应取 `count(i)._2`**（桶的计数），直接传元组给 `temp+` 类型不符。
> 7. `takeOrdered(offset)` 后再 `result(offset)` —— **下标应为 `offset-1`**（数组从 0 开始）。
> **本笔记按原文保留，不代为修正。**

> [!note] 算法思想（值得迁移）
> **两轮 MapReduce 求中位数**：**①分桶计数（全局直方图）→ ②定位桶 + 桶内取第 offset 个**。
> 复杂度从"全局排序 O(N log N)"降到 **O(N + m log m)**（m = 目标桶内元素数）。

#### 6.4 倒排索引

| # | 要点 |
|---|---|
| ① | **用于实际应用中需要根据属性的值来查找记录。在索引表中，每一项包含一个属性值和一个具有该属性值的各记录的地址。由于记录的位置由属性值确定，而不是由记录确定，因而称为倒排索引** |
| ② | **搜索引擎的关键步骤是建立倒排索引** |

```
word1 =====> 文件1 ====> 文件2 ...
word2 =====> 文件1 ====> 文件3 ...
```

**实例描述**：

| 项 | 内容 |
|---|---|
| **输入** | **一批文档集合，合并为一个 HDFS 文件**；**用 `\n` 分割不同行，用 `\t` 分割文件 ID 和文件内容，用 `"  "` 分割文件内的词汇**。例：`Id1\t the Spark`…、`Id3\t the Hadoop`… |
| **输出** | **（单词、文档 ID 合并字符串）**：`Spark id1 id2` / `Hadoop id3 id4` / `The id1 id3 id6` |

**设计思路**：**首先预处理和分词，转换数据项为（文档 ID，文档词集合）的 RDD，然后将数据映射为（词、文档 ID）的 RDD 去重，最后在 `reduceByKey` 阶段聚合每个词的文档 ID。**

```scala
import org.apache.spark.SparkContext
import org.apache.spakr.SparkContext._

object InvertedIndex {
	def main(args: Array[String]) {
		val spark = new SparkContext("local", "Topk", System.getenv("SPARK_HOME"), SparkContext.jarOfClass(this.getClass))
		// 读取数据
		val words = spark.textFile("dir").map(file=>file.split("\t")).map(item => {
			(item(0), item(1))
		}).flatMap(file => {
			// 将数据项转换为 LinkedList[(词，文档id)] 的数据项，并通过 flatMap 将 RDD 内的数据项转换为 (词，文档ID)
			var map = mutable.Map[String,String]()
			val words = file._2.split(" ").iterator
			val doc = file._1
			while(words.hasNext){
				map+=(words.next() -> doc)
			}
			map
		}).distinct()
		// 将 (词，文档ID) 的数据进行聚集，相同词对应的文档 ID 统计到一起，
		// 形成 (词, "文档ID1、文档ID2、...")，形成简单倒排索引
		words.reduceByKey(_+" "+_).map(x=>{
			x._1+"\t"+x._2
		}).saveAsTextFile("hdfs://master:8020/test3")
	}
}
```

> [!warning] 原文代码问题
> 1. `import org.apache.spakr.SparkContext._` —— **`spakr` 拼错**。
> 2. **`new SparkContext("local", "Topk", ...)`** —— **appName 复制了 TOP K 的 "Topk"**，应为 "InvertedIndex" 之类。
> 3. **`mutable.Map` 去重存在语义缺陷**：同一文档内**重复出现的词会被 Map 覆盖**（这是想要的），但**注释说转换为 `LinkedList[(词，文档id)]`，代码却返回 `Map`** —— 注释与实现不一致。
> 4. `flatMap` 返回 `Map` 依赖隐式转换，**需 `import scala.collection.mutable.Map`**。
> **本笔记按原文保留，不代为修正。**

> [!note] 三步套路
> **① 分词成 (词, 文档ID) → ② `distinct()` 去重 → ③ `reduceByKey(_ + " " + _)` 拼 ID 列表。**
> 注意 `distinct()` 在这里是**必要的**：否则同一文档内重复词会产生重复倒排项。

#### 6.5 CountOnce

| # | 要点 |
|---|---|
| ① | **问题背景**：**假设 HDFS 只存储一个标号为 ID 的 Block，每份数据保存 2 个备份，这样就有 2 个机器存储了相同的数据。其中 ID 是小于 10 亿的整数**。**若有一个数据块丢失，需要找到哪个是丢失的数据块** |
| ② | **抽象问题**：**在某个时间，如果得到一个数据块 ID 的列表，能否快速找到这个表中仅出现一次的 ID？即快速找到出故障的数据块的 ID。即已知一个数组，数组中只有一个数据是出现一遍的，其他数据都是出现两遍的，将出现一次的数据找出** |
| ③ | **实例描述**：输入为 BlockID `1、2、2、3、3、1、5、7、11…` → 输出 `100` |
| ④ | **设计思路**：**利用异或运算，列表中的所有 ID 异或，之后得到的值即为所求 ID。先将每个分区的数据异或，然后将结果进行异或运算** |

```scala
import org.apache.spark.SparkContext
import org.apache.spark.SparkContext._
object NumOnce {
	def computeOneNum(args: Array[String]) {
		val spark = new SparkContext("local", "Topk", System.getenv("SPARK_HOME"), SparkContext.jarOfClass(this.getClass))
		val data = spark.textFile("data")
		/*
			每个分区分别对数据进行异或运算，最后在 reduceByKey 阶段，将各分区异或运算的结果再做异或运算合并。
			偶数次出现的数字，异或运算之后为 0，奇数次出现的数字，异或后为数字本身
		*/
		val result = data.mapPartitions(iter => {
			var temp = iter.next()
			while (iter.hasNext()) {
				temp = temp^iter.next()
			}
			Seq((1,temp)).iterator
		}).reduceByKey(_^_).collect()
		println(result(0))
	}
}
```

> [!note] 数学原理（必背）
> 异或的三条性质：
> - $a \oplus a = 0$
> - $a \oplus 0 = a$
> - 满足**交换律与结合律**
>
> ⇒ **出现偶数次的 ID 全部抵消为 0，只剩出现奇数次的那个 ID。**
> 「**先分区内异或，再全局异或**」正是**可结合的 Map 端预聚合**，与 6.2 的"分区内 TOP K"同构。

> [!warning] 原文代码问题
> 1. **`appName` 仍为 `"Topk"`**（复制痕迹）。
> 2. **`data` 是字符串 RDD，`temp` 初值为 `String`，`temp ^ iter.next()` 对 String 不成立** —— **缺少 `.map(_.toInt)` 之类的类型转换**（对比 6.3 中位数示例中明确做了 `.map(x=>x.toInt)`）。
> 3. `computeOneNum` 不是 `main`，**无法直接作为入口运行**。
> 4. 输入示例 `1、2、2、3、3、1、5、7、11…` 与输出 `100` **无法对应**（`100` 未出现在输入中）—— **原文示例数值不自洽**。
> **本笔记按原文保留，如实标注。**

#### 6.6 倾斜连接

**数据倾斜的四个原因（必背）**：

| # | 原因 |
|---|---|
| ① | **业务数据本身的特性** |
| ② | **Key 分布不均匀** |
| ③ | **建表时考虑不周** |
| ④ | **某些 SQL 语句本身就有数据倾斜** |

**背景与表现**：

- **并行计算中，总希望分配的每一个任务都能以相似的粒度来切分，且完成时间相差不大。但是由于集群中的硬件和应用的类型不同、切分的数据大小不一，总会导致部分任务极大地拖慢了整个任务的完成时间。**
- **数据倾斜表现如下：任务进度长时间维持，由于其处理的数据与其他任务差异过大，会发现只有少量（1 个或几个）任务未完成。**

**实例描述**：输入 **表 A（数据倾斜）、表 B** → 输出 **表 C（A、B 连接后的表）**。

**设计思路**：**数据倾斜有很多解决方案。假设表 A 和表 B 连接，表 A 中只有一个 key 倾斜。首先对 A 进行采样，统计出最倾斜的 Key。将 A 表分隔为 A1（只有倾斜 Key），A2（不包含倾斜 Key），然后分别与 B 连接。**

```scala
import org.apache.spark.SparkContext
import org.apache.spark.SparkContext._
object SkewJoin {
	def main(args: Array[String]) {
		val skewTable = left.execute()
		val spark = new SparkContext("local", "Topk", System.getenv("SPARK_HOME"), SparkContext.jarOfClass(this.getClass))
		// 存在数据倾斜的数据表
		val skewTable = spark.textFile("skewTable")
		// 与 skewTable 连接的表
		val Table = spark.textFile("Table")
		// 对数据倾斜的表进行采样，假设只有一个 key 倾斜最严重，获取倾斜最大的 key
		val sample = skewTable.sample(false,0.3,9).groupBy().collect()
		val maxrowKey = sample.map(rows=>(rows._2.size, rows._1)).maxBy(rows=> rows._1)._2)
		// 将倾斜的表拆分为两个 RDD，一个含有倾斜 Key 的表，一个不含有；分别与源表连接
		val maxKeySkewTable = skewTable.filter(row => {
			buildSideKeyGernerator(row) == maxrowKey
		})
		val mainSkewTable = skewTable.filter(row => {
			! (buildSideKeyGernerator(row) == maxrowKey)
		})
		//分别与源表连接
		val maxKeyJoinRdd = maxKeySkewTable.join(Table)
		val mainJoinedRdd = mainSkewTable.join(Table)
		// 结果合并
		sc.union(maxKeyJoinRdd, mainJoinedRdd)

	}
}
```

> [!warning] 原文代码错误（照抄无法编译）
> 1. **`val skewTable = left.execute()` 与 `val skewTable = spark.textFile("skewTable")` 重复定义同名 val** —— **必然编译失败**（前一行为残留代码）。
> 2. **`.maxBy(rows=> rows._1)._2)`** —— **括号多了一个右括号**。
> 3. **`sample.map(rows=>(rows._2.size, rows._1))`** —— `groupBy()` 后元素结构与之不匹配。
> 4. **`sc.union(...)`** —— 本例中 `SparkContext` 变量名为 `spark`，**`sc` 未定义**（应为 `spark.union`）。
> 5. `buildSideKeyGernerator` **未定义**（`Gernerator` 亦为拼写变体）。
> **本笔记按原文保留，不代为修正。**

> [!info] "拆分倾斜 Key" 四步法（本例的通用价值）
> 1. **采样定位倾斜 Key**：`sample(false, 0.3, 9)` —— **不放回、30%、种子 9**。
> 2. **拆成两份**：`A1 = 倾斜 Key 的行`、`A2 = 其余行`。
> 3. **分别与 B 做 join**（倾斜 Key 那份可进一步加盐/广播处理）。
> 4. **`union` 合并结果**。
>
> 这与第 9.2.1 节"②对特殊的 key 处理 / ⑤拆分 RDD"完全呼应。

---

## 第五部分 BDAS生态

### 第 8 章 BDAS简介

> [!abstract] 本章主线
> **AMPLab 将大数据分析负载分为三大类型：批量数据处理、交互式查询、实时流处理**。
> 本章讲其中两类引擎：**8.1 SQL on Spark（Spark SQL / Shark / Hive on Spark）** 与 **8.2 Spark Streaming**。

#### 8.1 SQL on Spark

- **交互式查询需要用户 ad-hoc、reporting 等查询需求**，**需要提供 SQL 接口兼容原有数据库用户的使用习惯**，**同时需要 SQL 能够重组关系模式**。
- **完成这些任务的是 Spark SQL 和 Shark 两个开源式分布式大数据查询引擎。**

##### 8.1.1 使用Spark SQL的原因

| 要点 | 说明 |
|---|---|
| **Shark 的优势** | **由于 Shark 底层依赖于 Hive，这个架构优势是对传统 Hive 用户可以无缝集成** |
| **Shark 的缺点（一）** | **缺点是查询优化器依赖 Hive，不方便添加新的优化策略** |
| **Shark 的缺点（二）** | **MapReduce 是进程级并行**。**例如，Hive 在不同的进程间会使用一些静态变量，当在同一进程空间并行执行多线程时，多线程同时写同名称的静态变量会产生一致性问题**，**因此 Spark 需要使用另一套独立维护的 Hive 源码分支** |

> [!note] 线程安全是"深层根因"
> 表面问题是"优化器依赖 Hive"，**深层问题是 Hive 为进程级并行设计、含静态变量，与 Spark 的线程级并行（同 JVM 多线程）天然冲突**。这个根因在 **8.1.4 Hive on Spark** 中再次被列出，请对照复习。

##### 8.1.2 Spark SQL架构分析

| # | 要点 |
|---|---|
| ① | **Spark SQL 与传统 RDBMS 的查询优化器 + 执行器的架构类似，只不过其执行器在分布式环境中实现，并采用 Spark 作为执行引擎** |
| ② | **Spark SQL 的查询优化是 `Catalyst`，基于 Scala 开发**。**`Catalyst` 将 SQL 翻译成最终的执行计划，并在这个过程中进行查询优化** |
| ③ | **Spark SQL 最后执行还是会在 Spark 内将执行计划转换为 Spark 的有向无环图 DAG 再执行** |

**Catalyst 执行流程（六步，必背顺序）**：

```mermaid
flowchart TD
    A["SqlParser 的 SQL 语句进行语法解析<br/>（将 SQL 语句转换为逻辑查询计划）"]
    A --> B["Analyzer 进行属性和关系关联校验"]
    B --> C["Optimizer 进行启发式逻辑查询优化<br/>（将逻辑查询计划转换为优化的逻辑查询计划）"]
    C --> D["QueryParser 逻辑查询计划转换为物理查询计划"]
    D --> E["prepareForExecution 调整数据分布"]
    E --> F["进入 Spark 执行空间转换为 DAG 执行"]
```

**Catalyst 架构（按原文图示重排）**：

```
HIVE AST ──┐
Spark Program ──┼──> 未解析的逻辑查询计划 ──> 逻辑查询计划 ──> 优化的逻辑查询计划 ──> 物理查询计划 ──┼──> Relation Execution Operation
Streaming SQL ──┘                                    ↑                                              ├──> Native RDDs
                                              Schema Catalog                                        └──> Streaming Nodes
                                                                                                  Logs of Past Performance
Legend: External Component / Future Integration / TreeNode
```

> [!note] 三个入口
> **HIVE AST / Spark Program / Streaming SQL** 三条输入路径**统一进入同一条解析-优化-物理计划流水线** —— 这就是 `one stack to rule them all` 的具体体现。

**Spark SQL 优化策略（四条，必背）**：

| # | 策略 | 说明 |
|---|---|---|
| **①** | **内存列式存储与内存缓存表** | **Spark SQL 可通过 `cacheTable` 将数据存储转换为列式存储，同时将数据加载到内存缓存**。**`cacheTable` 相当于在分布式集群的内存物化视图**，**将数据缓存，这样迭代的或者交互式的查询不用再从 HDFS 读取数据，直接从内存读取数据大大减少 I/O 开销**。**列式存储的优势在于 Spark SQL 只需读出用户需要的列，而不需要像行存储那样每次都将所有列读出**，从而**大大减少内存缓存数据量，更高效利用内存数据缓存，同时减少网络传输和 I/O 开销**。**同时列式存储，由于数据是类型相同的数据连续存储，所以能利用序列化和压缩减少内存空间的占用** |
| **②** | **列存储压缩** | **多种方式** |
| **③** | **逻辑查询优化** | **Spark SQL 在逻辑查询优化上支持列剪枝、谓词下压、属性合并等逻辑查询优化方法**。**列剪枝减少读取不必要的属性列、减少数据传输和计算开销，在查询优化器进行转换的过程中会优化列剪枝** |
| **④** | **Join 优化** | **支持多种 Join 方法**。例：**`BroadcastHashJoin` 将小表转化为广播变量进行广播，这样避免 Shuffle 开销，最后在分区内做 Hash 连接**。**这里使用的就是 Hive 中 Map Side Join 的思想，同时使用 RDBMS 中 Hash 算法做连接** |

**列剪枝 + 谓词下压 + 属性合并 示例（必背）**：

```sql
SELECT Class FROM (SELECT ID, Name, Class FROM STUDENT) S WHERE S.ID = 1
```

```
  Project Class                                    Project Class
      ↑                                                  ↑
  Filter ID=1        ------Optimization------>      Filter ID=1
      ↑                                                  ↑
  Project ID、Name、Class                            Student
      ↑
  Student
```

> [!note] 原文结论
> **`Catalyst` 将原有查询通过谓词下压，将选择操作 `ID=1` 优先执行，这样过滤大部分数据，通过属性合并将最后的投影只做一次，最终保留 `Class` 属性列。**

**如何使用 Spark SQL（完整示例）**：

```scala
val sqlContext = new org.apache.spark.sql.SQLContext(sc)
import  sqlContext._
case class Person(name:String, age:Int)
val people = sc.textFile("example/src/main/people.txt").map(_.split(",")).map(p=>Person(p(0), p(1).trim.toInt))
// 在内存的元数据中注册表信息，这样一个 Spark SQL 表就创建完成
people.reigsterAsTable("people")
// SQL 语句就会触发 Spark SQL 的执行过程
val teenagers = sql("SELECT * from people where age>=13 and age<=14")
// 最后生成的 teenagers 也是一个 RDD
teenagers.map(t=>"Name: "+t(0).collect().foreach(println))
```

> [!warning] 原文笔误
> **`people.reigsterAsTable("people")`** 应为 **`registerAsTable`**。本笔记按原文保留并标注。
>
> **关键认知**：**最后生成的 `teenagers` 也是一个 RDD** —— 说明 **Spark SQL 的结果会落回 RDD 空间**，可被后续算子继续处理。

##### 8.1.3 Shark简介

| # | 要点 |
|---|---|
| ① | **在整体架构中，Shark 复用了 Hive Metastore、Hive SerDe，以及查询解析器和优化器**，**但 Spark 重写了 Hive 的执行 Operator，并实现基于内存的优化策略** |
| ② | **复用 Hive 的查询优化器导致不得不维护一个单独的 Hive 分支支持 Spark，复杂性不断上升，最终终止 Shark** |

```
| Hive client          SQL Parser
| UDFs      SerDes     JDBC
Hive Metastore | Shark optimizer & cache manager
               |           Apache Spark
```

**执行流程**：

- **Shark 读取用户的查询表达式，运用 Hive 的解析器和查询优化器形成查询树进行语法解析和逻辑物理优化，最终形成等待执行的执行计划。**
- **执行器遍历执行计划树到叶子节点的 Operator 执行，执行后再回溯到父母节点继续执行，直到完全执行执行整个查询计划。**
- **Operator 不再用 Hadoop 的 MapReduce 进行分布式计算，而是用 Spark。**

> [!note] Shark 的定位（一句话）
> **"Hive 的解析/优化 + Spark 的执行"** —— 一个**过渡形态**：保留了 Hive 的兼容性，也背上了 Hive 的包袱。

##### 8.1.4 Hive on Spark

| # | 要点 |
|---|---|
| ① | **Hive 未来会支持 MapReduce、Tez 和 Spark 三大执行引擎**。**相比 Shark 和 Spark SQL，Hive on Spark 会全面无缝支持现有的 Hive，原来使用 Hive 的用户可以无缝过渡** |
| ② | **设计方向以及潜在问题**（见下） |

**三个潜在问题（必背）**：

| # | 问题 | 说明 |
|---|---|---|
| **①** | **数据表以 RDD 方式存储** | — |
| **②** | **Shuffle 和 Join** | **由于 Spark 的 shuffle 不进行分组排序，所以 Hive 的 Join 基于 MapReduce 的 Shuffle 来做 MapSideJoin 和 ReduceSideJoin** —— **Spark 应该开始提供相关 API** |
| **③** | **线程安全问题** | **Spark 执行任务和分区是在一个 JVM 空间执行多线程，而传统 Hive 的 Map 端操作树或 Reduce 端操作树将任务的每个线程分布在不同的 JVM**。**因为 Hive 的操作中有静态变量，这样就会产生线程安全问题，需要重新设计** |

> [!warning] 与 8.1.1 呼应
> **"Hive 静态变量 + Spark 同 JVM 多线程 ⇒ 线程安全问题"** 在 **8.1.1** 和 **8.1.4** 两处被反复强调，是 **Spark 系 SQL 引擎相对 Hive 的结构性风险点**。

#### 8.2 Spark Streaming

- **Spark Streaming 是一个批处理的流式计算框架。**
- **它的核心执行引擎是 Spark，适合处理实时数据与历史数据混合处理的场景，并保证容错性。**

##### 8.2.1 Spark Streaming简介

| # | 要点 |
|---|---|
| ① | **Spark Streaming 是构建在 Spark 上的实时流计算框架，扩展了 Spark 流式大数据处理能力**。**Spark Streaming 将数据流以时间片为单位分割成 RDD**。**使用 RDD 操作处理每一块数据，每块数据（也就是 RDD）都会生成一个 Spark Job 进行处理，最终以批处理的方式处理每个时间片的数据** |
| ② | **编程接口**：**Spark Streaming 编程接口和 Spark 很相似**。**在 Spark 中，通过在 RDD 上进行 Transformation 和 Action 算子运算**，**在 Spark Streaming 中通过 `DStream`（表示数据流的 RDD 序列）上进行算子运算** |
| ③ | **`DStream` 是什么**：**Spark Streaming 将程序中对 `DStream` 的操作转换为 `DStream` 有向无环图**。**`DStream` 是一种连续的 RDDs，也可以理解为包含各个时间段的一个 RDD 集合** |
| ④ | **提交链路**：**在 RDD 中通过 Action 算子触发一个 Job，Spark Streaming 将 Job 提交给 `JobManager`**。**`JobManager` 将 Job 插入维护的 Job 队列，`JobManager` 将队列中的 Job 逐个提交给 Spark `DAGScheduler`**，**Spark 调度 Job，并将 Task 分发到各节点的 Executor 上执行** |

```
实时输入流 -----> Spark Streaming -----> t1 / t2 / t3 / ... / tn
                                          ↓
                                     <-------- t1|t2|t3|... -------->
                                          Spark Job
```

##### 8.2.2 Spark Streaming架构

```
ssc = new StreamingContext  ─┬─ spark Context ────────────── Spark Client
                             │                                RDD graph     Scheduler
t = ssc.twitterStream("...") ─┼─ DStream graph                 -----------   ------------
                             ├─ Network Input Tracker          Block          Shuffle
t.filter(...).foreach(...)    │                                 manager        tracker
                             ├─ Job Scheduler                  ------------  -------------
                             └─ Job Manager                        ↑ Cluster Manager
                                                                    ↓
                                                              Spark Worker
                                                        Task threads   Block Manager
```

| 组件 | 职责 |
|---|---|
| **`Network Input Tracker`** | **通过接收器接收数据流，并将数据映射为输入 DStream** |
| **`Job Scheduler`** | **周期性查询 DStream 图，通过输入的流数据生成 Spark Job，将 Spark Job 提交给 Job Manager 执行** |
| **`JobManager`** | **维护一个 Job 队列，将队列中的 Job 提交到 Spark 执行** |

**补充说明**：

- **`Job Scheduler` 负责作业调度，`TaskScheduler` 负责分发具体的任务。**
- **`Block tracker` 进行块管理。**
- **在从节点上，如果是通过网络输入的流数据，则将数据存储两份进行容错。**
- **`Input receiver` 源源不断接收输入流，`Task execution` 负责执行主节点分发的任务，`Block manager` 负责块管理。**

> [!note] 容错关键数值
> **网络输入的流数据 → 在从节点上存储两份进行容错。**

##### 8.2.3 Spark Streaming原理剖析

**① 初始化与集群上分布接收器**：

初始化过程主要为两点：

1. **调度器的初始化**
2. **将输入流的接收器转化为 RDD（`RDD[Receiver]`）在集群打散，分布式分布，然后启动接收器集合中的每个接收器** —— **一个集群可以分布在不同的 Worker 节点接收输入数据流**

**执行模型 —— 接收数据（原文示意重排）**：

```mermaid
flowchart TD
    A["StreamingContext.start()"] --> B["Network Input Tracker"]
    B -->|"网络接收器作为任务启动"| C["Receiver"]
    C -->|"数据接收"| D["生成数据块"]
    D --> E["Block Manager"]
    E --> F["数据块生成副本"]
    F --> G["BlockManager Master<br/>（指定 Block ID 的数据块存储位置）"]
    G -->|"通知接收器, 接收生成的数据块 ID"| B
```

**完整示例**：

```scala
object NetworkWordCount {
	def main(args: Array[String]) {
		StreamingExamples.setStreamingLogLevels()
		val sparkConf = new SparkConf().setAppName("NetworkWordCount")
		// 创建 StreamingContext 对象，形成整个程序的上下文
		val ssc = new StreamingContext(sparkContext, Seconds(1))
		// 通过 socketTextStream 接收源源不断 socket 文本流
		val lines = ssc.socketTextStream(args(0), args(1).toInt, StorageLevel.MEMORY_AND_DISK_SER)
		val words = lines.flatMap(_.split(" "))
		val wordCounts = words.map(x => (x,1)).reduceByKey(_ + _)
		wordsCounts.print()
		/*
			start() 方法的内容 ----- 调度器的初始化
			① JobScheduler.start()
			② ReceiverTracker 初始化
		*/
		ssc.start()
		ssc.awaitTermination()
	}
}
```

> [!note] `start()` 的两件事（必背）
> **`start()` 内部做了两件关键事：① `JobScheduler.start()`；② `ReceiverTracker` 初始化。**
> 这与 8.2.3 开头"初始化主要为两点"完全对应。

**② 数据接收与转化（四步，必背）**：

| 步 | 说明 |
|---|---|
| **① 数据缓冲** | **在 Receiver 的 `receive` 函数中接收流数据，将接收到的数据源源不断放入 `BlockGenerator.currentBuffer`** |
| **② 缓冲数据转换为数据块** | **在 `BlockGenerator` 中有一个定时器，将当前缓冲区中的数据以用户定义的时间间隔封装为一个数据块 Buffer，放入 `BlockGenerator` 的 `blockForPush` 队列中** |
| **③ 数据块转换为 Spark 数据块** | **在 `BlockGenerator` 中有一个 `BlockPushingThread` 线程，不断将 `blocksForPush` 队列中的块传递给 `BlockManager`，让 `BlockManager` 将数据存储为块**（**`BlockManager` 存储时，首先会创建副本，如果内存已经满，将数据写入磁盘**） |
| **④ 元数据管理** | **在 `pushArrayBuffer` 方法中还会将已经由 `BlockManager` 存储的元数据信息传递给 `ReceiverTracker`，`ReceiverTracker` 将存储的 `blockId` 放到对应 `StreamId` 的队列中** |

**③ 生成 RDD 与提交 Spark Job**：

- **Spark Streaming 根据时间段，将数据切分为 RDD，然后触发 RDD 的 Action 提交 Job。**
- **Job 被提交到 `JobManager` 中的 `JobQueue` 中，由 `JobScheduler` 调度，`Job Scheduler` 将 Job 提交到 Spark 的 Job 调度器，然后将 Job 转换为大量的任务分发到 Spark 集群中执行。**

##### 8.2.5 Spark Streaming实例

**为什么用 Spark Streaming（原文对比）**：

| 方案 | 问题 |
|---|---|
| **MapReduce 框架** | **虽然可以容易实现较为复杂统计需求，但实时性无法满足** |
| **Storm 这样的流式框架** | **实时性可以保证，但需求实现复杂度提高** |
| **Spark Streaming** | **有一个平衡点** |

> [!note] 场景定位
> **流数据处理是一种常用模式，需要在不同粒度上对不同数据进行统计，保证实时性的同时，又需要涉及聚合、去重、连接等较为复杂的统计需求。**

**基于 Standalone 的 Spark 程序，接收和处理 Twitter 的真实采样推特流**：

```scala
import org.apache.spark._
import org.apache.spark.SparkContext._
import org.apache.spark.streaming._
import org.apache.spark.streaming.twitter._
import org.apache.spark.streaming.StreamingContext._
object Tutorial {
	def main(args: Array[String]) {
		// Spark 的目录
		val sparkHome = "/root/spark"
		// Spark 集群的 Master 节点链接
		val sparkUrl = "local[4]"
		// 应用所需 jar 包地址
		val jarFile = "target/scala-2.10/xxx.jar"
		// 为了检查点而配置的 HDFS 目录
		val checkpointDir = TutorialHelper.getHdfsUrl()+"/checkpoint/"
		// 使用 twitter.txt 配置 twitter 证书，用于链接 twitter
		TutorialHelper.configureTwitterCredentials()

		/* Spark Streaming 代码 */
		// spark 集群 URL(sparkUrl)、流数据的批处理持续时间(Seconds(1))、Spark 根目录(sparkHome)、程序所需 jar 包
		val ssc = new StreamingContext(sparkUrl, "Tutorical", Seconds(1), sparkHome, Seq(jarFile))
		// tweets 是一个 DStream 对象，是一个源源不断的 RDD 流，RDD 中的数据项就是 twitter4j.Status 对象
		val tweets = TwitterUtils.createStream(ssc, None)
		// 加入容错，将数据冗余在 HDFS 中
		ssc.checkpoint(checkpointDir)
		// 通过两个方法触发程序运行
		ssc.start()
		ssc.awaitTermination()

	}
}
```

| 参数 | 值 | 说明 |
|---|---|---|
| `sparkHome` | `/root/spark` | Spark 的目录 |
| `sparkUrl` | `local[4]` | Spark 集群的 Master 节点链接 |
| `jarFile` | `target/scala-2.10/xxx.jar` | 应用所需 jar 包地址 |
| `checkpointDir` | `.../checkpoint/` | **为了检查点而配置的 HDFS 目录** |
| 批处理间隔 | **`Seconds(1)`** | 流数据的批处理持续时间 |

> [!warning] 原文笔误
> **`new StreamingContext(sparkUrl, "Tutorical", ...)`** —— appName 写作 **`Tutorical`**（应为 `Tutorial`）。本笔记按原文保留并标注。

> [!note] 两个"触发/容错"要点
> 1. **`ssc.checkpoint(checkpointDir)`** —— **加入容错，将数据冗余在 HDFS 中**（呼应 4.5.2 Checkpoint 机制）。
> 2. **`ssc.start()` + `ssc.awaitTermination()`** —— **通过两个方法触发程序运行**。

---

## 第六部分 性能调优

### 第 9 章 性能调优

> [!abstract] 本章主线
> **9.1 配置参数（三种途径）** → **9.2.1 调度与分区优化（小分区合并 / 倾斜 / 并行度 / DAG 调度）** → **9.2.2 内存存储优化** → **9.2.3 网络传输优化** → **9.2.5 其他优化方法（批处理 / reduce vs reduceByKey）**。
> ⚠️ 原文从 `9.1` 直接跳到 `9.2.1`（**无 `9.2` 父标题**），`9.2.3` 之后直接到 `9.2.5`（**无 `9.2.4`**），本笔记按原文保留。

#### 9.1 配置参数

**三种参数配置途径（必背）**：

```bash
# ① 通过配置文件 spark-env.sh 添加
export SPARK_JAVA_OPTS="..."
```

```scala
// ② 在程序中通过 SparkConf 对象添加
val conf = new SparkConf().setMaster("local").setAppName("My").set("spark.executor.memory", "1g")
val sc = new SparkContext(conf)
```

```scala
// ③ 在程序中通过 System.setProperty() 添加
// 在 SparkContext 定义之前做修改
System.setProperty("spark.executor.memory", "1g")
val conf = new SparkConf().setAppName("My")
val sc = new SparkContext(conf)
```

> [!warning] ③ 的时序要求
> **`System.setProperty` 必须在 `SparkContext` 定义之前做修改** —— 否则配置已固化，改了无效。

> [!info] 三种途径的适用场景
> | 途径 | 作用范围 | 典型用途 |
> |---|---|---|
> | **`spark-env.sh`** | **整个集群/节点**（环境变量） | 机器级：JVM 参数、临时目录、端口 |
> | **`SparkConf`** | **单个应用**（代码内） | 应用级：executor 内存、并行度、序列化器 |
> | **`System.setProperty`** | **单进程**，且**必须在 `SparkContext` 创建前** | 与 SparkConf 等价的替代写法 |

#### 9.2.1 调度与分区优化

##### 9.2.1.1 小分区合并问题

**问题成因**：

- **常常使用 `filter` 算子进行数据过滤。**
- **频繁的过滤或过滤掉的数据量过大就会产生问题，造成大量小分区的产生（每个分区数据量小）。**
- **由于 Spark 的每个数据分区都会分配一个任务执行，如果任务过多，则每个任务处理数据量过小，会造成线程切换开销大，很多任务等待，并行度不高。**

```scala
// 原文示例：连续两次 filter
val rdd2 = rdd1.filter(line => line.contains("error")).filter(line => line.contains(info)).collect();
```

**解决方式**：**采用 RDD 中重分区的函数进行数据紧缩，减少分区数，将小分区合并变为大分区。**

```scala
// 通过 coalesce 函数来减少分区
def coalesce(numPartitions: Int, shuffle: Boolean = false) (implicit ord: Ordering[T] = null) : RDD[T]
// 这个函数会返回一个含有 numPartitions 数量个分区的新 RDD，即将整个 RDD 重分区
```

| 场景 | 做法 | 原因 |
|---|---|---|
| **分区数急剧减少** | **可以设置 `shuffle = true`** | **如果分区数量急剧减少，如极端状况从 10000 重分区为一个分区，就会造成一个问题：数据会分布到一个节点上进行计算，完全无法进行并行计算** |
| **分区数量需要增加** | **也可以把 `shuffle` 设置为 `true`，然后执行 `coalesce` 函数，将分区数增大，默认使用 Hash 分区器将数据进行重分区** | 需要利用并行计算能力 |

```scala
def repartition(numPartitions: Int)(implicit ord: Ordering[T] = null) : RDD[T]
// 它返回一个含有 numPartitions 个分区的新 RDD
// 该函数中调用：
coalesce(numPartitions, shuffle = true)
```

> [!note] `coalesce` vs `repartition`（必背）
> | 函数 | 默认 shuffle | 用途 |
> |---|---|---|
> | **`coalesce(n, shuffle = false)`** | **false** | **减分区**（不触发 Shuffle，快）；但**降得太狠会失去并行度** |
> | **`coalesce(n, shuffle = true)`** | true | **减/增分区**，打散数据 |
> | **`repartition(n)`** | **true**（等价于 `coalesce(n, true)`） | **增分区**，默认 Hash 分区器 |

##### 9.2.1.2 倾斜问题

**两类倾斜**：**倾斜有数据倾斜和任务倾斜两种**，**数据倾斜导致的结果是任务倾斜**，**在个别分区上，任务执行时间过长**。

**表现（必背）**：

> **当少量任务处理的数据量和其他任务差异过大时，任务进度长时间维持在 99%（或 100%）。**
> **单一 reduce 的记录数与平均记录数差异过大。**

**数据倾斜产生原因（四条，与 6.6 呼应）**：

| # | 原因 |
|---|---|
| **a** | **key 的数据分布不均匀（一般分区 key 取的不好或分区函数设计的不好）** |
| **b** | **业务数据本身就会产生数据倾斜** |
| **c** | **结构化数据表设计问题** |
| **d** | **某些 SQL 语句会产生数据倾斜** |

**任务倾斜**：**解决方式：在其他并行处理方式中间加入聚集运算，以减少倾斜数据量。**
**数据倾斜一般可以通过在业务上将极度不均匀的数据剔除解决，其实还有 Skew Join 的一种处理方式，将数据分为两个阶段处理，倾斜的 key 数据作为数据源处理，剩下的 key 的数据再做同样的处理。二者分开做处理。**

**任务执行速度倾斜**：

| 要点 | 说明 |
|---|---|
| 原因 | **产生的原因可能是数据倾斜，也可能是执行任务的机器在架构、JVM 配置上有问题** |
| 解决 | **设置 `spark.speculation=true` 把那些执行时间过长的节点去掉，重新调度分配任务** |

**解决方案五条（必背清单）**：

| # | 方案 |
|---|---|
| **①** | **增大任务数，即扩大分区量，减少每个分区数据量** |
| **②** | **对特殊的 key 处理：空值映射为特定 key，然后分发到不同节点，对空值不做处理** |
| **③** | **广播，小数据量表直接广播，数据量较大的表可切分为多个小表，多阶段进行 Map side join** |
| **④** | **聚集操作可以在 Map 端聚集部分结果，然后 Reduce 端合并，减少 reduce 端压力** |
| **⑤** | **拆分 RDD：将倾斜数据与原数据分离，分为两个 job** |

> [!note] 关键参数
> **`spark.speculation=true`** —— 推测执行，**把执行时间过长的节点去掉，重新调度分配任务**。

##### 9.2.1.3 并行度

| 要点 | 说明 |
|---|---|
| **Map 阶段** | **Spark 会根据文件大小，默认配置 Map 阶段任务数量，也就是分区数量**（**也可通过 `sparkContext.textFile` 等方法进行配置**） |
| **Reduce 阶段（方式一）** | **写函数的过程中通过函数的第二个参数进行配置**（见下） |
| **Reduce 阶段（方式二）** | **通过配置 `spark.default.parallelism` 来进行配置** |

```scala
// 第一种：通过函数的第二个参数配置
def reduceByKey(func: (V,V) => V, numPartitions: Int): RDD[(K, V)] = {
	reduceByKey(new HashPartitioner(numPartitions), func)
}
// numPartitions 配置
```

> [!note] 推荐值（必背）
> **Spark 推荐选择每个 CPU Core 分配 2~3 个任务，即 `cpu core num * 2(3)` 数量的并行度。**
> **它们本质原理一致，均是通过控制 Shuffle 过程的默认任务数量。**

**并行度的两个极端（必背）**：

| 极端 | 后果 |
|---|---|
| **并行度太高** | **任务数量太多，将产生大量线程切换** |
| **并行度过小** | **任务数量少，就无法发挥集群的并行计算能力，任务执行过慢**，**同时可能造成内存 combine 数据过多占用内存，而出现内存溢出的异常** |

##### 9.2.1.4 DAG调度优化

| # | 优化 |
|---|---|
| **①** | **同一个 DAG 中尽量容纳更多的算子，以减少 Shuffle 的发生**。**由于 Stage 中的算子是按照流水线的方式执行的，所以更多的 Transformation 放在一起执行能减少 Shuffle 的开销和任务启动和切换的开销** |
| **②** | **复用已经 cache 过的数据** |

#### 9.2.2 内存存储优化

##### 9.2.2.1 计算内存的消耗

**方法**：**计算数据在集群内存中占用空间的大小方法是创建一个 RDD，读取这些数据，加载到 cache，在 console 查看 `SparkContext` 的日志，显示每个分区占用多少空间，然后用户可以根据分区的总数估计出整个 RDD 占用的空间。**

**日志示例（必背）**：

```
INFO BlockManagerMasterActor： Add rrd_0_1 in memory on mbk.local: 50311 (size: 717.5 kb, free: 332.mb)
```

> [!note] 读法
> **partition1 消耗 717.5 kb 空间。**
> ⚠️ 原文日志中 `rrd_0_1` 应为 `rdd_0_1`，本笔记按原文保留并标注。

##### 9.2.2.2 调整数据结构

| # | 建议 | 理由 |
|---|---|---|
| **①** | **减少内存消耗的第一步就是减少一些除原始数据以外的 java 特有信息的消耗，如链式结构中的指针消耗、包装数据产生的元数据消耗等** | — |
| **②** | **尽量选用数组和基本类型，少使用 Java 集合或 Scala 集合类型** | 集合类型有额外对象头与指针 |
| **③** | **减少对象嵌套** | **如使用大量数据量小、个数多的对象和内含指针的数据结构，产生大量的指针开销** |
| **④** | **考虑使用数字 ID 或枚举对象，而不是使用字符串作为 key 键的数据类型** | **字符串的元数据和本身的字符编码空间占用过大（如采用 UTF-16 一个字符就占用 2 byte 的字节）** |
| **⑤** | **当内存小于 32GB 时，推荐 JVM 参数 `-XX:+UseCompressedOops`，进而将指针由 8 bytes 压缩为 4 bytes** | 压缩普通对象指针 |
| **⑥** | **序列化存储 RDD** | **当配置 RDD 为 `MEMORY_ONLY_SER` 存储的方式时，Spark 将 RDD 的每个分区存储为一个大的 byte 数组**，**这样访问会变慢，因为每次访问需要反序列化** |
| **⑦** | **JVM 优化**（见下） | — |

**⑦ JVM 优化四条**：

| 项 | 说明 |
|---|---|
| **a. GC 慢的原因** | **GC 慢主要原因是使用了大量对象**，**设计数据结构时应该考虑尽量创建更少的对象的数据结构，如尽量采用数组 `Array` 而不是 `LinkedList`**，**将数据缓存为序列化的形式也有助于垃圾回收，因为这样只有一个对象即一个 byte 数组作为一个 RDD 的分区存储**。**当遇到 GC（垃圾回收）问题时，首先考虑使用序列化方式解决** |
| **b. 度量 GC** | **在 `spark-env.sh` 中的 `SPARK_JAVA_OPTS` 中添加 `-verbose:gc -XX:+PrintGCDetails -XX:+PrintGCTimeStamps`**。**将会在 worker 的日志信息中出现 GC 的信息** |
| **c. 缓存大小调优** | **一个重要的配置参数就是内存给 RDD 用于缓存的空间大小**。**默认情况下，Spark 用配置好的 Executor 60% 的内存（`spark.executor.memory`）缓存 RDD**。**这就意味 40% 的剩余空间内存可以让 Task 在执行过程中缓存新创建的对象**。**在某些情况下，JVM 频繁垃圾回收，因此需要将百分比调整为 50%**。**在 `spark-env.sh` 中 `spark.storage.memoryFraction=50%`** |
| **d. 全局 GC 调优** | **Spark 中的全局 GC 调优要确保只有存活时间长的 RDD 存储在老年代区域** |

> [!warning] 关键数值（必背）
> | 参数 | 默认值 | 可调 |
> |---|---|---|
> | **RDD 缓存占 Executor 内存比例** | **60%** | **可调到 50%**（GC 频繁时） |
> | **`-XX:+UseCompressedOops` 生效条件** | **内存 < 32GB** | **指针 8 bytes → 4 bytes** |
> | **UTF-16 单字符** | **2 byte** | — |

> [!warning] 原文笔误
> **`-XX:+PrintGCDdetails`**（应为 `PrintGCDetails`）、**`-XX:+PrintGCTimestamp`**（应为 `PrintGCTimeStamps`）、**`spark-evn.sh`**（应为 `spark-env.sh`）。本笔记按原文保留并标注。

##### 9.2.2.3 磁盘临时目录空间优化

- **参数 `spark.local.dir` 能配置 Spark 在磁盘的临时目录，默认是 `/tmp` 目录。**
- **`shuffle` 的中间结果和存放在磁盘中的 RDD 会存储在该目录下。**
- **当过小时，可通过配置 `spark.local.dir=/mnt1/spark, /mnt2/spark` 等扩展 Spark 临时目录。**

> [!tip] 生产建议
> **`/tmp` 通常在系统盘，容量小且可能被系统清理。** 生产环境务必把 `spark.local.dir` 指向**多块数据盘**（逗号分隔可并行 I/O）。

#### 9.2.3 网络传输优化

##### 9.2.3.1 大任务分发优化

| 要点 | 说明 |
|---|---|
| 问题 | **在任务的分发过程中会序列化任务的元数据信息以及任务需要的 jar 和文件**，**任务的分发是通过 AKKA 的 Actor 模型**，**当任务过大时，可能造成 AKKA 缓冲区溢出问题** |
| 参数 | **使用配置参数 `spark.akka.frameSize`（默认 10MB）配置** —— **该参数是 Actor 通信消息的最大容量（如任务的输出结果）** |
| 诊断 | **在 worker 日志文件中可以看到记录的任务的 `Serialized size of result` 是否超过 10MB 来确定是否缓存溢出** |

> [!warning] 与 4.1.1 的关联
> 第 4.1.1 节第 ⑤ 点：**`ResultTask` 结果超过约 10MB 会走 `IndirectTaskResult` + `BlockManager`**。
> **`spark.akka.frameSize` 默认也是 10MB。** 两者量级一致，都是 AKKA 传输通道的尺寸约束。

##### 9.2.3.2 Broadcast在调优场景的使用

| # | 要点 |
|---|---|
| ① | **Spark 的 Broadcast 变量对数据传输进行优化，通过该变量将用到的大数据量数据进行广播发送提升速度**。**Broadcast 主要用于共享 Spark 在计算过程中各个 task 都会用到的只读变量**。**Broadcast 变量只会在每台机器上保存一份，而不会每个 task 都传递一份，节省空间和时间** |
| ② | **Spark 的 Hadoop RDD 实现中，就采用了 Broadcast 进行 Hadoop `JobConf` 的传输**。**当 task 大于 20KB 时，可以考虑使用 Broadcast 进行优化** |
| ③ | **每次迭代所传输的 Broadcast 变量都会保存在从节点 Worker 的内存中，直至内存不够用，Spark 才会把旧的 Broadcast 变量释放掉，不能提前释放** |
| ④ | 调用方式（见下） |

```scala
// 调用 SparkContext 中的方法生成 Broadcast 变量
def broadcast[T](value: T) (implicit arg0: ClassTag[T]): Broadcast[T]
```

> [!note] 关键阈值
> **当 task 大于 20KB 时，可以考虑使用 Broadcast 进行优化。**
> **Broadcast 变量不能提前释放** —— 只能等内存不够时被 Spark 淘汰。

##### 9.2.3.3 Collect结果过大优化

| # | 要点 |
|---|---|
| ① | **该函数将每个分区的数组合并成一个数组返回主节点，如果数据过大，就会产生性能问题或造成内存溢出** |
| ② | **解决方式：当收集的结果过大时，可以将数据存储在分布式的 HDFS 上**。**或当数据不大，但超过 AKKA 传输的 buffer 时，增大 `spark.akka.frameSize` 进行调整** |

> [!warning] `collect` 是 Driver OOM 的头号元凶
> `collect` 把**所有分区的数据拉回 Driver 并合成一个数组**。
> **三档处理**：结果小 → 直接 `collect`；结果中等但超 AKKA buffer → **调大 `spark.akka.frameSize`**；结果大 → **别 collect，直接写 HDFS（`saveAsTextFile`）**。

#### 9.2.5 其他优化方法

##### 9.2.5.1 批处理

**问题场景**：**有些程序可能会调用外部资源，如数据库连接等，这些连接通过 JDBC 或 ODBC 与外部数据交互。**

```scala
// ❌ 一条一条写数据
rdd.map{line => con=getConnection; con.write(line.toString); con.close}
```

> [!warning] 为什么错
> **因为整个 RDD 的数据项很大，整个集群会在短时间内产生高并发写入数据库的操作，对数据库压力很大，将产生很大的写入开销。**

**解决方案**：**可以将单条记录转换为数据库的批量写，每个分区的数据写一次，这样可以利用数据库的批量写优化减少开销和减轻数据库压力。**

```scala
// ✅ 每个分区写一次（复用连接 + 批量写）
rdd.mapPartitions(lines => conn.getDBConn; for(item <- lines) write(item.toString); conn.close)
```

> [!note] 通用化
> **同理，对于其他类型的需要和外部资源进行交互的操作（Redis、MQ、HTTP 等），也应该采用这种处理方式** —— **一个分区建一次连接，批量操作，最后关闭**。

##### 9.2.5.2 reduce和reduceByKey的优化

| # | 要点 |
|---|---|
| ① | **`reduce` 是 Action 操作，`reduceByKey` 是 Transformation 操作**。**`reduce` 函数会触发 `sc.runJob`，提交任务，`reduce` 是一个 Action 操作符**。**`reduceByKey` 没有触发 `runJob`** |
| ② | **`reduce` 是一个聚合函数，可以把各个任务的执行结果汇聚到一个节点，还可以指定自定义的函数传入 `reduce` 执行**。**Spark 也对 `reduce` 的实现进行了优化，可以把同一个任务内的结果先在本地 Worker 节点执行聚合函数，再把结果传给 Driver 执行聚合**。**但最终数据还是要汇总到主节点，而且 `reduce` 会把接收到的数据保存到内存，直到所有任务都完成为止**。**因此，当任务很多时，任务的结果数据又比较大时 Driver 容易造成性能瓶颈**。**这样就考虑避免使用 `reduce` 而使用 `reduceByKey` 代替** |
| ③ | **`reduceByKey` 根据 key 聚合对应的 value，现在本地合并再发给 reducer**。**与 `reduce` 不同的是，`reduceByKey` 不是把数据汇集到 Driver 节点，是分布式进行的，因此不会存在 `reduce` 那样的性能瓶颈** |

> [!info] `reduce` vs `reduceByKey`（必背对比表）
> | 维度 | **`reduce`** | **`reduceByKey`** |
> |---|---|---|
> | 算子类型 | **Action** | **Transformation** |
> | 是否触发 `runJob` | ✅ 是 | ❌ 否 |
> | 结果汇聚点 | **Driver（主节点）** | **分布式，不汇集到 Driver** |
> | 是否有 Map 端预聚合 | **有**（同一任务内先在本地 Worker 聚合，再传给 Driver） | **有**（本地合并再发给 reducer） |
> | 内存风险 | **Driver 保存接收到的数据直到所有任务完成 → 任务多/结果大时 Driver 成瓶颈** | **无此瓶颈** |
> | 结论 | **任务多且结果大时应避免** | **优先使用** |

> [!note] Map 端预聚合是共同点
> 两者**都会先做本地聚合再向上汇总**（这正是第 4.6 节 `Shuffle Aggregator` / `AppendOnlyMap` + 第 6.5 节"分区内异或再全局异或"的同一套思想）。
> **差别只在"最终汇聚点是 Driver 还是分布式 Reducer"。**

---

## 未纳入源文件

> [!warning] 一、原目录缺章（本次语料完全没有）
> | 章 | 状态 |
> |---|---|
> | **第 5 章** | **原目录缺，语料缺失** —— 标题与内容均未知，本笔记**不猜测、不补写** |
> | **第 7 章** | **原目录缺，语料缺失** —— 标题与内容均未知，本笔记**不猜测、不补写** |
>
> 从上下文推断（**仅为推断，非原文内容**）：第 5 章可能位于"计算模型（3）/工作机制（4）"与"编程实战（6）"之间，第 7 章可能位于"编程实战（6）"与"BDAS 简介（8）"之间。**本笔记不做任何内容补写。**

> [!info] 二、语料内部缺失/未展开的小节（已在正文逐处标注）
> | 位置 | 情况 |
> |---|---|
> | **2.1.1 在Linux集群上安装与配置Spark** | **只有标题和一个孤立的 `1、`**，无任何安装步骤/配置/命令 |
> | **3.3.2 Key-Value 数据类型的 Transformation 算子** | **不在语料内**（3.3.1 之后语料即结束） |
> | **3.3.3 Action 算子** | **不在语料内** |
> | **4.1（父标题）** | 原文从 `4.1.1` 直接开始，**无 `4.1`** |
> | **9.2（父标题）** | 原文从 `9.1` 直接跳到 `9.2.1`，**无 `9.2`** |
> | **9.2.4** | **缺失**（`9.2.3` 之后直接到 `9.2.5`） |
> | **8.2.4** | **缺失**（`8.2.3` 之后直接到 `8.2.5`） |
> | **4.4 分布式通信方式清单** | 原文从 ③ 直接跳到 ⑤，**缺 ④** |

> [!note] 三、本笔记对"缺失"的处理原则
> **所有缺失一律如实标注为"原文缺失 / 不在语料内"，不代为补全、不伪造命令或配置。**
> 唯一例外：为了让 `spark-submit` 示例可运行，在 4.2.1 节**明确标注**了哪些参数来自语料、哪些是标准参数（语料未提及）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Spark 相比 Hadoop MapReduce 的**四条优势**分别是什么？（中间结果 / 数据格式与内存布局 / 执行策略 / 任务调度开销）
> 2. **BDAS 的全称**与 7 个子项目分别是什么？
> 3. **Shark 与 Spark SQL 的根本分野**是什么？为什么 Shark 最终被终止？
> 4. **Tachyon 为什么要"把数据存储剥离 Java Heap"**？
> 5. Spark 架构中 9 个基本组件（`ClusterManager`/`Worker`/`Driver`/`Executor`/`SparkContext`/`RDD`/`DAGScheduler`/`TaskScheduler`/`SparkEnv`）各自职责？`SparkEnv` 内含哪 5 个组件？
> 6. **Spark 整体流程**（Client → Master → Driver → 申请资源 → RDD Graph → DAGScheduler → TaskScheduler → Executor）。
> 7. **分布式架构 vs 单机多核**的三条核心差异？什么情况下适合用分布式？
> 8. 安装 Spark 的**前置依赖**有哪些？为什么 Spark 必须另配存储层？
> 9. **RDD 的两种依赖**（窄/宽）的准确定义？`map` 和 `join` 各产生哪种？
> 10. **RDD 的两种创建方式**、**两种算子**、**五个重要内部属性**？
> 11. **RDD vs DSM 六项对比表**（读/写/一致性/容错性/落后任务/任务安排）？
> 12. RDD 相比 DSM 的**两个优势**？
> 13. **Partition 与 Block 的关系**？为什么"变换前后的新旧分区在物理上可能是同一块内存存储"？
> 14. **Hash 分区与 Range 分区**的区别？
> 15. Spark 数据空间的**三个阶段**（输入/运行/输出）各涉及哪些函数？
> 16. 算子的**三大分类**？
> 17. Value 型 Transformation 算子按分区关系分为哪 **5 类**？每类的代表算子（含内部 RDD 类名：`MappedRDD`/`FlatMappedRDD`/`MapPartitionsRDD`/`GlommedRDD`/`CartesianRDD`）？
> 18. `union` 是否去重？如何去重？`++` 等价于什么？
> 19. `cache` 等价于哪个 `persist` 调用？
> 20. **提交并运行一个 Job 的五个步骤**？`waitingStages` 在什么时机被重新扫描？
> 21. **Stage 划分的依据**是什么？
> 22. `ResultTask` 与 `ShuffleMapTask` 各自返回什么？**结果超过多大走 IndirectTaskResult**？
> 23. **Application ⊃ Job ⊃ Stage ⊃ TaskSet ⊃ Task** 的切分依据分别是什么？
> 24. **Client 模式 vs Cluster 模式**的 Driver 位置、启动类、启动线程、注册方向？
> 25. Spark 调度的**四个级别**？
> 26. Standalone / Mesos / YARN 三种模式的**资源调度配置**？`spark.mesos.coarse` 为 true/false 各是什么模式？
> 27. **Mesos 细粒度模式**的内存与 CPU 各如何处理？适合什么场景？
> 28. **FIFO 与 FAIR** 的区别？默认为哪个？FAIR 的高级能力是什么？
> 29. 为什么"**优先调度 stageId 小的**"不会导致依赖错乱？
> 30. **`TaskSetManager` 的排序规则**（Job ID → 同 Job 内 ID）？
> 31. Spark 支持哪两种序列化库？**Kryo 的优点**？
> 32. Spark 的两种压缩算法、各自的编解码器类名与取舍（速度 vs 压缩比）？
> 33. **BlockManager 的 7 个相关类**各是什么？（`BlockManager`/MasterActor/SlaveActor/Master/`DiskStore`/`MemoryStore`/`ConnectionManager`/`BlockManagerWorker`）
> 34. **数据写入的 5 步**？**本地读取的三级回退顺序**？
> 35. `DiskStore` 中一个 Block 对应什么？
> 36. **AKKA 的 5 条优势与特性**？两个性能数值（每秒多少消息 / 1GB 内存多少 Actor）？
> 37. Spark 是怎么用 AKKA 的？**Spark 中哪三个组件是 Actor**？
> 38. **Client/Master/Worker 之间的 8 条消息**分别是什么含义？
> 39. 为什么 Spark 选择"**记录更新**"而不是"**数据检查点**"做容错？
> 40. **Lineage 类似于数据库的什么日志**？粒度如何？
> 41. **窄依赖 vs 宽依赖的容错开销差异**及原因（为什么宽依赖有冗余计算）？
> 42. **需要加 Checkpoint 的两种情况**？为什么"做检查点的 RDD 最好是已缓存的 RDD"？
> 43. **Shuffle 的两个物理阶段**？`ShuffleMapTask` 与 `ResultTask` 分别在哪些 Stage 执行？
> 44. Spark 用哪两套框架做 Shuffle Fetcher？
> 45. Shuffle Fetch 与 Aggregate 是"**先取完再处理**"还是"**边取边处理**"？数据放到哪个容器？
> 46. **`AppendOnlyMap` 的扩容阈值**是多少？扩容策略？
> 47. `map` / `flatMap` / `mapPartitions` / `mapValues` / `flatMapValues` 的语义差别？（给出输入输出示例）
> 48. **WordCount** 四步（初始化/加载/统计/存储）？`textFile` 用什么 InputFormat？一个 Hadoop Block 对应几个 RDD 分区？
> 49. **TOP K 的两阶段分治**？为什么能减少网络传输？
> 50. **分布式求中位数的两轮法**（分桶计数 → 定位桶 + 桶内取 offset）？
> 51. **倒排索引**的三步套路？为什么需要 `distinct()`？
> 52. **CountOnce 的异或原理**（三条性质）？为什么"先分区内异或再全局异或"成立？
> 53. **数据倾斜的四个原因**？任务进度的典型表现？
> 54. **六种倾斜解决方案**（含 `spark.speculation`）？
> 55. **AMPLab 划分的三大负载类型**？
> 56. **Catalyst 的六步执行流程**？
> 57. **Spark SQL 的四条优化策略**？`BroadcastHashJoin` 借用了 Hive 的什么思想？
> 58. **列剪枝 + 谓词下压 + 属性合并**在示例 SQL 上如何体现？
> 59. **Hive on Spark 的三个潜在问题**？为什么 Hive 静态变量会有线程安全问题？
> 60. **Spark Streaming 是什么**（微批）？`DStream` 是什么？Job 提交链路？
> 61. **Spark Streaming 架构五组件**（`Network Input Tracker`/`Job Scheduler`/`JobManager`/`Block tracker`/`Input receiver`）职责？
> 62. **网络输入的流数据存几份做容错**？
> 63. **`ssc.start()` 内部做了哪两件事**？
> 64. **数据接收与转化的四步**（缓冲 → 切块 → 转 Spark 块 → 元数据）？
> 65. 三种**参数配置途径**？`System.setProperty` 的时序要求？
> 66. **`coalesce` vs `repartition`**？什么情况下必须 `shuffle=true`？
> 67. **并行度推荐值**（每 core 几个任务）？过高/过低各有什么后果？
> 68. **DAG 调度优化的两条**？
> 69. 如何**估算 RDD 内存占用**（看什么日志）？
> 70. **7 条数据结构优化建议**？（含 `-XX:+UseCompressedOops` 的生效条件与压缩效果）
> 71. **`spark.storage.memoryFraction` 默认值**？GC 频繁时调到多少？
> 72. **`spark.local.dir` 默认值**？为什么要改？
> 73. **`spark.akka.frameSize` 默认值**？如何诊断溢出？
> 74. **Broadcast 的使用阈值（20KB）**？Broadcast 变量能否提前释放？
> 75. **`collect` 结果过大时的三档处理**？
> 76. **批处理优化**（一条一条写 vs 每分区批量写）的正确写法？
> 77. **`reduce` vs `reduceByKey`**（算子类型/是否触发 runJob/汇聚点/瓶颈）？

## 相关笔记

- [[Spark]]
- **RDD**
- **Lineage**
- **Shuffle**
- **DAG**
- [[AKKA]]
- **Hadoop**
- **HDFS**
- **Hive**
- [[Kafka]]
- **YARN**
- **Mesos**
- **Spark SQL**
- **Spark Streaming**
- **数据倾斜**
- [[ZooKeeper]]

