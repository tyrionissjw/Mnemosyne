---
title: Spark技术内幕
source: "Spark技术内幕（第1、3、4A、4B、5、6、7、8章语料合并）"
author: "张安站"
tags:
  - 大数据/ Spark
  - 大数据/分布式计算
  - Spark/内核
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 111520
---

# Spark技术内幕

> [!abstract] 全书主线（已纳入章节）
> 一条主线：**Spark 是什么、为什么快（第 1 章）→ 核心数据抽象 **RDD** 怎么实现（第 3 章）→ 作业怎么被切成 Stage 再切成 Task（第 4 章）→ 集群怎么部署起来（第 5 章）→ Executor 怎么跑 Task（第 6 章）→ **Shuffle** 怎么落地（第 7 章）→ 数据存哪（第 8 章）**。
> 核心命题：**Spark 之所以快，靠的不是"内存"两个字，而是三件具体的事**——① **RDD 的 Lineage**（用"怎么算出来的"代替检查点，容错开销极低）；② **DAGScheduler 的 Stage 划分**（把能流水线执行的算子合并，只在需要 **Shuffle** 处断开）；③ **内存 + 磁盘的多级存储**（**Storage** 模块的 `MemoryStore`/`DiskStore`/`BlockManager`）。

> [!warning] 未纳入源文件（重要，避免误以为丢失）
> 本书**第 2 章**（Spark 开发环境搭建 / 源码编译调试等）**未纳入本次语料**，因此本笔记**从第 1 章开始，第 2 章整章缺失**。
> 语料来源为 8 个抽取文件：第 1 章（6 055）、第 3 章（13 363）、第 4 章 A（14 193）、第 4 章 B（23 791）、第 5 章（19 088）、第 6 章（11 105）、第 7 章（14 215）、第 8 章（9 710），合计 **111 520** 字符。

> [!warning] 关于"两个第 4 章"（必读，避免混淆）
> 本次语料中**有两个都叫"第 4 章"的成员**，它们来自**两本不同的书**：
> - **第 4 章 Scheduler 模块详解（来源 A）** —— 讲 `org.apache.spark.scheduler` 包下的 **`DAGScheduler` / `TaskScheduler` / `TaskSetManager` / `SchedulerBackend`** 等类。
> - **第 4 章 Spark 工作机制详解（来源 B）** —— 讲**作业执行流程、Stage 划分、Task 调度与执行、容错**等整体机制。
>
> 本笔记**按"来源 A / 来源 B"分别标注标题，两个成员的内容全部保留，不做合并**。
> 语料为文本抽取件，**无页码标记**，故标题只保留章节编号，不附页码。

---

## 目录概览

| 章节 | 主题 | 一句话 |
|---|---|---|
| 第 1 章 | Spark 简介 | 为什么需要 Spark、**RDD** 是什么、架构与核心组件 |
| 第 3 章 | **RDD** 实现详解 | RDD 的 5 大内部属性、依赖（窄/宽）、`compute`/`getPreferredLocations`、Checkpoint |
| 第 4 章（来源 A） | Scheduler 模块详解 | `DAGScheduler`、`TaskScheduler`、`TaskSetManager`、`SchedulerBackend` |
| 第 4 章（来源 B） | Spark 工作机制详解 | Job → Stage → Task 全流程、调度策略、容错机制 |
| 第 5 章 | Deploy 模块详解 | Master/Worker、`spark-submit`、Standalone 部署与启动流程 |
| 第 6 章 | **Executor** 模块详解 | `Executor` 进程结构、`TaskRunner`、线程模型 |
| 第 7 章 | **Shuffle** 模块详解 | `ShuffleManager`、Map/Reduce 端实现、Shuffle 文件管理 |
| 第 8 章 | **Storage** 模块详解 | `BlockManager`、`MemoryStore`、`DiskStore`、RDD 缓存与淘汰 |

## 第一部分 Spark 基础与核心抽象

### 第 1 章 Spark 简介

> [!tip] 本章定位
> 框架章。读完要能回答：**Spark 解决什么问题？RDD 为什么是核心？一个应用从 `spark-submit` 到 Task 执行完，中间经过哪些角色？**
> 唯一的硬考点是 **1.1 的 RDD 定义与 Lineage 容错** —— 后面 8 章全部围绕它展开。

> [!abstract] 章前引子
> 1. **Spark 集批处理、实时流处理、交互式查询与图计算于一体**，**避免了多种运算场景下需要部署不同集群带来的资源浪费**。
> 2. **Spark 定义（原文照录，建议背下来）**：**Spark 是基于内存计算的大数据并行计算框架。Spark 基于内存计算，提高了在大数据环境下数据处理的实时性，同时保证了高容错性和高可伸缩性，允许用户将 Spark 部署在大量廉价硬件之上，形成集群。**

#### 1.1 Spark 技术背景

**现有集群计算系统的模型：非循环的数据流模型**

```
稳定的物理存储（如分布式文件系统）──加载记录──> DAG（一组确定性操作）──> 写回稳定存储
```

- 大多数现有的集群计算系统**都是基于非循环的数据流模型**：从**稳定的物理存储**（如分布式文件系统）中**加载记录**，记录被传入**由一组确定性操作构成的 DAG（Directed Acyclic Graph，有向无环图）**，然后**写回稳定存储**。
- **DAG 数据流图能够在运行时自动实现任务调度和故障恢复**。

**这个模型的局限（两类应用无法描述）**：

| 无法描述的应用 | 原因 |
|---|---|
| ① **机器学习和图应用中常用的迭代算法**（每一步对数据执行相似的函数） | 需要反复访问同一份数据 |
| ② **交互式数据挖掘工具**（用户反复查询一个数据子集） | 需要反复访问同一份数据 |

- 根本原因：**基于数据流的框架并不明确支持工作集**，所以需要**将数据输出到磁盘，然后在每次查询时重新加载**，**这会带来较大的开销**。

**Spark 的答案：**RDD**（弹性分布式数据集）**

Spark 实现了一种**分布式的内存抽象**，称为 **弹性分布式数据集（Resilient Distributed Dataset，**RDD**）**。

| RDD 特性 | 说明 |
|---|---|
| **支持基于工作集的应用** | 允许用户在执行多个查询时**显式地将工作集缓存在内存中**，**后续的查询能够重用工作集**，**这极大地提升了查询速度** |
| **同时具有数据流模型的特点** | **自动容错、位置感知性调度和可伸缩性** |
| **高度受限的共享内存模型** | **RDD 是只读记录分区的集合**，**只能通过在其他 RDD 执行确定的转换操作（如 `map`、`join` 和 `groupBy`）而创建** |
| **受限带来低成本容错** | 这些限制**使得实现容错的开销很低** |

> [!note] 核心考点：Lineage（血统）—— Spark 容错的灵魂
> 与**分布式共享内存系统需要付出高昂代价的检查点和回滚机制**不同，**RDD 通过 Lineage 来重建丢失的分区**：
> **一个 RDD 中包含了如何从其他 RDD 衍生所必需的相关信息，从而不需要检查点操作就可以重建丢失的数据分区。**
>
> 对比记忆：
> | 方案 | 容错方式 | 代价 |
> |---|---|---|
> | 分布式共享内存（DSM） | **检查点（checkpoint）+ 回滚** | **高昂** |
> | **RDD** | **Lineage：重算丢失分区** | **低**（因为 RDD 只读 + 转换确定，重算结果一致） |

> [!warning] 易错点：Lineage 不是万能的
> Lineage 只适用于**窄依赖链短**的情况。**长 lineage（尤其是宽依赖链）重算代价极高**，所以 Spark 仍保留 **Checkpoint** 作为补充（见第 3 章）——**"不需要检查点"是指常规容错不需要，不是绝对不用**。

#### 1.2 Spark 的优点

**4 个优点（原文分条，逐条背）**：

| # | 优点 | 具体要点 |
|---|---|---|
| **1** | **速度** | 基于内存计算（见 1.1） |
| **2** | **易用** | **Spark 支持交互式的 Python 和 Scala 的 shell** —— 这意味着可以**非常方便地在这些 shell 中使用 Spark 集群来验证解决问题的方法**，而**不是像以前一样，需要打包、上传集群、验证等**。**这对于原型开发非常重要** |
| **3** | **通用性** | Spark 提供了**统一的解决方案**，可以用于**批处理、交互式查询（通过 Spark SQL）、实时流处理（通过 Spark Streaming）、机器学习（通过 Spark MLlib）和图计算（通过 Spark GraphX）** |
| **4** | **可融合性** | ① **可以使用 Hadoop 的 **YARN** 和 Apache Mesos 作为它的资源管理和调度器**；② **可以处理所有 Hadoop 支持的数据，包括 HDFS、HBase 和 Cassandra 等**；③ **对已经部署 Hadoop 集群的用户特别重要，因为不需要做任何数据迁移就可以使用 Spark 的强大处理能力**；④ **Spark 也可以不依赖于第三方的资源管理和调度器，它实现了 Standalone 作为其内置的资源管理和调度框架** |

> [!note] "可融合性"是 Spark 早期成功的关键
> **不要求用户迁移数据**（直接读 HDFS/HBase/Cassandra）、**不要求替换已有调度器**（跑在 **YARN**/Mesos 上）——**存量 Hadoop 用户可以零成本试水**。

#### 1.3 Spark 架构综述

**架构图（1.3 节原图）**：

```
|----------------|                                                    |  Worker Node        |
|      Driver    |<-------------------------------------------------->|  Executor   Cache   |
|                |<----------------> Cluster Manager <---------------->|  Task Task Task...  |
|  SparkContext  |                                                    |---------------------|
|----------------|                                                    |  Worker Node        |
                                                                      |  Executor   Cache   |
                                                                      |  Task Task Task...  |
                                                                      |---------------------|
```

**五个角色的定义（必背）**：

| 角色 | 定义 |
|---|---|
| **Driver** | **用户编写的数据处理逻辑**，这个逻辑中包含用户创建的 **`SparkContext`** |
| **`SparkContext`** | **用户逻辑与 Spark 集群主要的交互接口**，它会**和 Cluster Manager 交互，包括向它申请计算资源等** |
| **Cluster Manager** | **负责集群的资源管理和调度**；**现在支持 Standalone、Apache Mesos 和 Hadoop 的 YARN** |
| **Worker Node** | **集群中可以执行计算任务的节点** |
| **Executor** | **在一个 Worker Node 上为某应用启动的一个进程**，该进程**负责运行任务，并且负责将数据存在内存或者磁盘上** |
| **Task** | **被送到某个 Executor 上的计算单元** |

> [!note] 关键约束
> **每个应用都有各自独立的 Executor**，**计算最终在计算节点的 Executor 中执行**。
> → **应用之间不共享 Executor**，这是**隔离性**的来源（也意味着**资源开销更大**，是 Spark 与 MapReduce 的经典权衡点）。

**从提交到计算执行的 5 个阶段（必背流程）**：

| 阶段 | 内容 |
|---|---|
| **①** | 用户程序**创建 `SparkContext` 时，新创建的 `SparkContext` 实例会连接到 Cluster Manager**。Cluster Manager **会根据用户提交时设置的 CPU 和内存等信息为本次提交分配计算资源，启动 Executor** |
| **②** | **Driver 会将用户程序划分为不同的执行阶段**，**每个执行阶段由一组完全相同的 Task 组成**，**这些 Task 分别作用于待处理数据的不同分区**。在**阶段划分完成和 Task 创建后，Driver 会向 Executor 发送 Task** |
| **③** | Executor 在接收到 Task 后，**会下载 Task 的运行时依赖**，在**准备好 Task 的执行环境后，会开始执行 Task**，并且**将 Task 的运行状态汇报给 Driver** |
| **④** | **Driver 会根据收到的 Task 的运行状态来处理不同的状态更新**。⚠️ **Task 分为两种**：**① `ShuffleMapTask`** —— **实现数据的重新洗牌，洗牌的结果保存到 Executor 所在节点的文件系统中**；**② `ResultTask`** —— **负责生成结果数据** |
| **⑤** | **Driver 会不断地调用 Task，将 Task 发送到 Executor 执行**，在**所有的 Task 都正确执行或者超过执行次数的限制仍然没有执行成功时停止** |

> [!warning] 易错点：`ShuffleMapTask` 的输出**不写 HDFS**，写**本地磁盘**
> 原文明确：Shuffle 结果**保存到 Executor 所在节点的文件系统中**（即**本地磁盘**，由第 8 章的 `DiskStore`/本地目录管理）。
> 后果：**Executor 挂掉 → 它写的 Shuffle 文件丢失 → 下游 Stage 必须重算它的父 Stage**。这是 Spark 容错里最"贵"的一种失败，见第 4 章（来源 B）的 Stage 重试。

#### 1.4 Spark 核心组件概述

> [!warning] 原文编号缺口
> 语料中 **1.4.2 节缺失**（1.4.1 之后直接跳到 1.4.3），按原书体例该节应为 **Spark MLlib / GraphX** 之一，此处如实标注，**不做补写**。

##### 1.4.1 Spark Streaming

| 要点 | 说明 |
|---|---|
| 定位 | **基于 Spark Core 实现了可扩展、高吞吐和容错的实时数据流处理** |
| 结果去向 | 处理后的结果**可以存储到 HDFS、Database 或者 Dashboard 中** |
| **支持的数据源** | **Kafka、Flume、Twitter、ZeroMQ、Kinesis、HDFS、S3 和 TCP socket** |
| **核心原理** | **将流式计算分解成一系列短小的批处理作业** |

**微批处理（micro-batch）机制（必背）**：

1. **批处理引擎是 Spark**；
2. **把 Spark Streaming 的输入数据按照批处理尺寸（如 1 秒）分成一段一段的数据（Stream）**；
3. **每一段数据都转换成 Spark 中的 RDD**；
4. **将 Spark Streaming 中对 `DStream` 的转换操作变为针对 Spark 中对 **RDD** 的转换操作**；
5. **将 RDD 经过操作变成中间结果保存在内存中**；
6. **整个流式计算可以根据业务的需求对中间的结果进行叠加，或者存储到外部设备**。

```
input data stream ==> Spark Streaming ==> batches of input data ==> Spark Engine ==> batches of processed data
```

> [!note] 一句话理解 DStream
> **`DStream` = 一串随时间产生的 RDD**。对 `DStream` 的操作**本质上就是对这一串 RDD 里每个 RDD 做同样的转换**。所以 Spark Streaming **不是另一套引擎，是 Spark Core 之上的一层时间切片抽象**。

##### 1.4.3 Spark SQL

| 要点 | 说明 |
|---|---|
| 最常见的用途之一 | **作为一个从 Spark 平台获取数据的渠道** |
| 早期支持 | 用户比较喜爱 Spark SQL 提供的**从现有 Apache Hive 表以及流行的 Parquet 列式存储格式中读取数据**的支持 |
| 之后增加 | **对其他格式的支持，比如说 JSON** |
| **Spark 1.2 版本** | **Spark 的原生资源与更多的输入源进行整合集成**，这些新的整合将**随着纳入新的 Spark SQL 数据源 API 而成为可能** |
| **数据源 API** | 通过 Spark SQL **提供了访问结构化数据的可插拔机制**；这使数据源有了**简便的途径进行数据转换并加入到 Spark 平台中** |
| 统一访问 | **Spark SQL 可以使用单一接口访问不同数据源的数据** |

> [!note] 可插拔数据源 API 的意义
> 它把"**读什么格式**"从 Spark 内核里剥离出去 —— **Hive / Parquet / JSON / JDBC / CSV … 都是实现了同一套 API 的插件**。这是后来 Spark 能快速接入 Delta Lake、Iceberg、Hudi 的架构基础。

#### 1.5 Spark 架构

**模型**：Spark 架构采用了**分布式计算中的 Master-Slave 模型**。

| 角色 | 说明 |
|---|---|
| **Master** | 对应集群中**含有 Master 进程的节点**，**作为整个集群的控制器，负责整个集群的正常运行** |
| **Slave** | 集群中**含有 Worker 进程的节点**；**Worker 相当于是计算节点，接收主节点命令与进行状态汇报** |
| **Executor** | **负责任务的执行** |
| **Client** | **作为用户的客户端负责提交应用** |
| **Driver** | **负责控制一个应用的执行** |

**Driver 内部结构（1.5 原图）**：

```
Client ──> ┌───────────────────────── Driver ─────────────────────────┐
           │  ┌───────────────────────────────────────┐              │
           │  │  SparkContext                         │              │
           │  │   ├── RDD DAG                        │              │
           │  │   ├── DAGScheduler                   │<──> ClusterManager ──> Worker
           │  │   ├── TaskScheduler                  │                        Executor
           │  │   └── SparkEnv                       │              │        Task Task
           │  └───────────────────────────────────────┘              │
           └─────────────────────────────────────────────────────────┘
```

**部署与执行**：

- Spark 集群部署后，需要**在主节点和从节点分别启动 Master 进程和 Worker 进程**，对整个集群进行控制。
- 在一个 Spark 应用的执行过程中，**Driver 和 Worker 是两个重要角色**：
  - **Driver 程序是应用逻辑执行的起点，负责作业的调度，即 Task 任务的分发**；
  - **多个 Worker 用来管理计算节点和创建 Executor 并行处理任务**。
- **在执行阶段，Driver 会将 Task 和 Task 所依赖的 file 和 jar 序列化后传递给对应的 Worker 机器**，同时 **Executor 对相应数据分区的任务进行处理**。

**Spark 架构中的基本组件（必背清单）**：

| 编号 | 组件 | 职责 |
|---|---|---|
| `<1>` | **`ClusterManager`** | **在 Standalone 模式中即为 Master（主节点），控制整个集群，监控 Worker**；**在 YARN 模式中为资源管理器** |
| `<2>` | **`Worker`** | **从节点，负责控制计算节点，启动 Executor 或 Driver**；**在 YARN 模式中为 `NodeManager`，负责计算节点的控制** |
| `<3>` | **`Driver`** | **运行 Application 的 `main()` 函数并创建 `SparkContext`** |
| `<4>` | **`Executor`** | **执行器，在 worker node 上执行任务的组件、用于启动线程池运行任务**；**每个 Application 拥有独立的一组 Executors** |
| `<5>` | **`SparkContext`** | **整个应用的上下文，控制应用的生命周期** |
| `<6>` | **RDD** | **Spark 的基本计算单元，一组 RDD 可形成执行的有向无环图 RDD Graph** |
| `<6>` | **DAGScheduler** | **根据作业（Job）构建基于 Stage 的 DAG，并提交 Stage 给 `TaskScheduler`** |
| `<6>` | **`TaskScheduler`** | **将任务（Task）分发给 Executor 执行** |
| `<7>` | **`SparkEnv`** | **线程级别的上下文，存储运行时的重要组件的引用** |

> [!warning] 易错点：Standalone 与 YARN 模式下组件名的对应关系
> | 抽象角色 | Standalone | **YARN** |
> |---|---|---|
> | `ClusterManager` | **Master** | **ResourceManager** |
> | `Worker` | **Worker** | **NodeManager** |
> 记错这个表，读第 5 章 Deploy 模块时会完全对不上号。

**Spark 的整体流程（一句话串起来，必背）**：

> **Client 提交应用 → Master 找到一个 Worker 启动 Driver → Driver 向 Master 或者资源管理器申请资源 → 之后将应用转化为 RDD Graph → 再由 `DAGScheduler` 将 RDD Graph 转化为 Stage 的有向无环图提交给 `TaskScheduler` → 由 `TaskScheduler` 提交任务给 Executor 执行。**
> **在任务执行的过程中，其他组件协同工作，确保整个应用顺利执行。**

> [!question] 第 1 章自测
> 1. Spark 的官方定义是什么？（原文照录）
> 2. 非循环数据流模型是什么？哪**两类应用**它描述不了？为什么？
> 3. RDD 是什么？它为什么能"**不需要检查点**"就容错？
> 4. RDD 与分布式共享内存（DSM）的容错方式有何不同？
> 5. Spark 的 4 个优点分别是什么？"易用"具体体现在哪？"可融合性"的 4 个要点？
> 6. Spark Streaming 支持哪些数据源？**微批处理**的 6 个步骤？`DStream` 与 **RDD** 的关系？
> 7. Spark SQL 的数据源 API 有什么意义？
> 8. Spark 架构的 6~7 个基本组件及其职责？
> 9. **Standalone 与 YARN 模式下 `ClusterManager` / `Worker` 分别对应什么？**
> 10. `ShuffleMapTask` 与 `ResultTask` 的区别？Shuffle 结果写到哪？
> 11. 从提交到执行的 5 个阶段？Spark 的整体流程一句话？

### 第 3 章 RDD 实现详解

> [!tip] 本章定位
> **全书最核心的一章**。读完要能背出 **RDD 的 5 个内部属性**（这是面试与源码阅读的总纲）、**窄依赖/宽依赖的判定与其实现类**、**Stage 划分依据**、**Task 执行起点 `RDD#iterator` 的三级查找顺序（缓存 → checkpoint → 计算）**。
> 一句话：**RDD = 分区集合 + compute 函数 + 依赖关系 + Partitioner + 优先位置**。

> [!abstract] 章前引子
> **RDD 是 Spark 最基本也是最根本的数据抽象**，它**具备像 MapReduce 等数据流模型的容错性，并且允许开发人员在大型集群上执行基于内存的计算**。
> **为了有效地实现容错，RDD 提供了一种高度受限的共享内存，即 RDD 是只读的，并且只能通过其他 RDD 上的批量操作来创建。**

#### 3.1 概述

| 要点 | 说明 |
|---|---|
| **Spark 的目标** | 为**基于工作集的应用**（即**多个并行操作重用中间结果的应用**）提供抽象，同时**保持 MapReduce 及其相关模型的优势特性**，即**自动容错、位置感知性调度和可伸缩性** |
| **最难实现的特性** | **容错性** |

**分布式数据集容错性的两种方式（必背对比）**：

| 方式 | 评价 |
|---|---|
| **① 数据检查点** | **成本很高**：需要**通过数据中心的网络连接在机器之间复制庞大的数据集**，而**网络带宽往往比内存带宽低得多**，同时**还需要消耗更多的存储资源**（**在内存中复制数据可以减少需要缓存的数据量，而存储到磁盘则会降低应用程序速度**） |
| **② 记录数据的更新** | **Spark 选择的方式**；但如果**更新太多，记录更新成本也不低** |

**RDD 的折中方案（核心推理链，必背）**：

> 面向大规模数据分析 → **检查点成本太高** → 选择**记录更新** → 但细粒度更新记录成本也高 → **因此 RDD 只支持粗粒度转换**（**在大量记录上执行的单个操作**）→ **将创建 RDD 的一系列转换记录下来（即 Lineage），以便恢复丢失的分区**。

> [!note] 适用边界（必背）
> - **RDD 支持**：**数据并行的批量分析应用**，包括**数据挖掘、机器学习、图算法**等 —— 因为这些程序**通常都会在很多记录上执行相同的操作**。
> - **RDD 不适合**：**异步更新共享状态的应用**，例如**并行 Web 网络爬虫**。
> - **Spark 的定位**：**为大多数分析型应用提供有效的编程模型，而其他类型的应用则交给专门的系统。**

#### 3.2 什么是 RDD

**定义**：**RDD 是只读的、分区记录的集合**。**RDD 只能基于在稳定物理存储中的数据集和其他已有的 RDD 上执行确定性操作来创建**，这些确定性操作称为**转换**（如 `map`、`filter`、`groupBy`、`join`）。

- **RDD 不需要物化**。
- **RDD 含有如何从其他 RDD 衍生（即计算）出本 RDD 的相关信息（即 Lineage）**，因此**在 RDD 部分分区数据丢失的时候可以从物理存储的数据计算出相应的 RDD 分区**。

##### RDD 的 5 个主要属性（★★★ 全书第一考点，必须逐字背出）

| # | 属性 | 细节 |
|---|---|---|
| **①** | **一组分片（Partition），即数据集的基本组成单位** | **每个分片都会被一个计算任务处理，并决定并行计算的粒度**。用户可在创建 RDD 时指定分片个数；**如果没有指定，默认值就是程序所分配到的 CPU Core 的数目**。**每个分片的存储是由 `BlockManager` 实现的**：**每个分区都会被逻辑映射成 `BlockManager` 的一个 Block，而这个 Block 会被一个 Task 负责计算** |
| **②** | **一个计算每个分区的函数** | **Spark 中 RDD 的计算是以分片为单位的**，**每个 RDD 都会实现 `compute` 函数**以达到这个目的。**`compute` 函数会对迭代器进行复合，不需要保存每次计算的结果** |
| **③** | **RDD 之间的依赖关系** | **RDD 的每次转换都会生成一个新的 RDD**，所以 RDD 之间会形成**类似于流水线一样的前后依赖关系**。在部分分区数据丢失时，Spark 可以通过这个依赖关系**重新计算丢失的分区数据，而不是对 RDD 的所有分区进行重新计算** |
| **④** | **一个 `Partitioner`，即 RDD 的分片函数** | 当前 Spark 实现了两种：**基于哈希的 `HashPartitioner`**、**基于范围的 `RangePartitioner`**。**只有对于 key-value 的 RDD，才会有 `Partitioner`；非 key-value 的 RDD 的 `Partitioner` 的值是 `None`**。**`Partitioner` 函数不但决定了 RDD 本身的分片数量，也决定了 parent RDD Shuffle 输出时的分片数量** |
| **⑤** | **一个列表，存储存取每个 Partition 的优先位置（preferred location）** | 对于**一个 HDFS 文件**来说，**这个列表保存的就是每个 Partition 所在的块的位置**。按照"**移动数据不如移动计算**"的理念，**Spark 在进行任务调度的时候，会尽可能地将计算任务分配到其所要处理数据块的存储位置** |

```
                          Worker / Executor
                        ┌──────────────────┐
  RDD0                  │  BlockManager    │
  Partition0 ========> │  rdd_0  ← Task   │
  Partition1 ========> │  rdd_1  ← Task   │
  Partition2 ========> │  rdd_2  ← Task   │
  Partition3 ========> │  rdd_3  ← Task   │
  Partition4 ========> │  rdd_4  ← Task   │
                        └──────────────────┘
         （① 每个 Partition ↔ BlockManager 的一个 Block ↔ 一个 Task）
```

> [!warning] 易错点①：默认分区数 = **CPU Core 数**
> 不是"数据量 / 块大小"，不是固定常数，而是**程序分配到的 CPU Core 数目**。这解释了很多"为什么我的 job 只有 2 个 task"的困惑。
>
> [!warning] 易错点②：`Partitioner` 只存在于 **key-value RDD**
> `RDD[(K, V)]`（即 `PairRDDFunctions` 可用的那些）才有；普通 `RDD[T]` 的 `partitioner` 是 **`None`**。
>
> [!warning] 易错点③：⑤ 是"**数据本地性**"的源头
> 第 4 章（来源 A）里 `TaskSetManager` 的**本地性级别（PROCESS_LOCAL / NODE_LOCAL / RACK_LOCAL / ANY）**就是从属性 ⑤ 推算出来的。**没有属性 ⑤，就没有位置感知性调度。**

##### 3.3.1 RDD 的创建（原文编号 3.3.1，位于 3.2 之下）

> [!warning] 原文编号异常（如实标注，未调整）
> 语料中本节编号为 **3.3.1** 但位置在 3.2 之后；且后文**再次出现 3.3.1（RDD 的依赖关系）与 3.3.2（DAG 的生成）**，属**同一章内编号重复**。本笔记**按原文顺序与编号保留**，不做合并。

**两种创建方式**：

| # | 方式 |
|---|---|
| ① | **由一个已经存在的 Scala 集合创建** |
| ② | **由外部存储系统的数据集创建**，包括**本地的文件系统**，还有**所有 Hadoop 支持的数据集**，比如 **HDFS、Cassandra、HBase、Amazon S3** 等 |

**两种操作（必背）**：

| 操作 | 定义 | 例子 |
|---|---|---|
| **转换（transformation）** | **从现有的数据集创建一个新的数据集** | **`map`** —— 将数据集每一个元素都传递给函数，并**返回一个新的分布式数据集**表示结果 |
| **动作（action）** | **在数据集上进行计算后，返回一个值给 Driver 程序** | **`reduce`** —— 通过一些函数将所有元素叠加起来，并将**最终结果返回给 Driver** |

> [!note] 反例辨正
> **`reduceByKey` 不是 action** —— 原文明确："（还有一个并行的 `reduceByKey`，能返回一个分布式数据集）"。**返回 RDD 的就是 transformation，返回非 RDD 值的才是 action。**

##### 3.3.2 RDD 的转换（原文编号 3.3.2）

**惰性求值（核心特性）**：

- **RDD 中的所有转换都是惰性的**，也就是说，**它们并不会直接计算结果**。
- 相反的，**它们只是记住这些应用到基础数据集（例如一个文件）上的转换动作**。
- **只有当发生一个要求返回结果给 Driver 的动作时，这些转换才会真正运行**。
- **这个设计让 Spark 更加有效率地运行**。例如：通过 `map` 创建的一个新数据集，并在 `reduce` 中使用，**最终只返回 `reduce` 的结果给 Driver，而不是整个大的新数据集**。

**`groupByKey` 的内部 RDD 转换（3 个 RDD，必背）**：

```
MapPartitionsRDD            ShuffledRDD                     MapPartitionsRDD
(a,1)(b,1)                  (a,1)(b,2)                      (a, ArrayBuffer(1,2))
(c,1)(e,1)   ==Shuffle==>   (a,2)(b,1)      ==>             (a, ArrayBuffer(1,1))
(d,1)(a,2)                  (c,1)(d,2)                      (c, ArrayBuffer(1,1))
(b,1)(d,2)                  (d,2)(c,1)                      (d, ArrayBuffer(1,d))
(c,1)(c,2)                  (e,1)(e,2)                      (e, ArrayBuffer(1,2))
```

> [!note] 要点
> 在 `groupByKey` 的操作中，**会在 `MapPartitionsRDD` 做一次 Shuffle**。
> **设置的分片数量是 3，因此 `ShuffledRDD` 会有 3 个分片**；
> **`ShuffledRDD` 实际上仅仅是从上游的任务中读取 Shuffle 的结果**（它自己不做聚合逻辑，聚合在它下游的 `MapPartitionsRDD` 里完成）。

**持久化**：默认情况下，**每一个转换过的 RDD 都会在它执行一个动作时被重新计算**。不过也可以使用 **`persist`（或者 `cache`）方法，在内存中持久化一个 RDD**。在这种情况下，**Spark 将会在集群中保存相关元素，下次查询这个 RDD 时能更快访问它**。**也支持在磁盘上持久化数据集，或在集群间复制数据集。**

##### 3.2.4 RDD 的缓存

| 要点 | 说明 |
|---|---|
| **为什么快** | **Spark 速度非常快的原因之一，就是在不同操作中在内存中持久化（或缓存）一个数据集** |
| 行为 | 当持久化一个 RDD 后，**每一个节点都将把计算的分片结果保存在内存中**，并**在对此数据集（或者衍生出的数据集）进行的其他动作（action）中重用**。这使得**后续的动作变得更加迅速（通常快 10 倍）** |
| 地位 | **RDD 相关的持久化和缓存，是 Spark 最重要的特征之一。可以说，缓存是 Spark 构建迭代式算法和快速交互式查询的关键** |
| API | 通过 **`persist()`** 或 **`cache()`** 方法可以标记一个要被持久化的 RDD，**一旦首次被触发，该 RDD 将会被保留在计算节点的内存中并重用**。**`cache()` 是使用 `persist()` 的快捷方法** |

> [!note] 数值必背：**通常快 10 倍**
> 这是原书给出的量化结论（`cache()` 后后续 action 通常快 **10 倍**）。

**缓存复用示例**：

```
作业 1：RDD0 → RDD1 → RDD2     计算结束时，RDD1 已经缓存在系统中
作业 2：RDD0 → RDD1 → RDD3     由于 RDD1 已缓存，RDD0 → RDD1 的转换不重复进行
                              只需进行 RDD1 → RDD3 的计算 → 速度大幅提升
```

**缓存丢失的容错**：

- **缓存有可能丢失，或者存储于内存的数据由于内存不足而被删除**。
- **RDD 的缓存的容错机制保证了即使缓存丢失也能保证计算的正确执行**。
- **通过基于 RDD 的一系列的转换，丢失的数据会被重算**。
- **RDD 的各个 Partition 是相对独立的，因此只需要计算丢失的部分即可，并不需要重算全部 Partition**。

##### 3.2.5 RDD 的检查点

**为什么还需要 checkpoint**：**RDD 的缓存能够在第一次计算完成后，将计算结果保存到内存、本地文件系统或者 Tachyon 中。但是，如果缓存丢失了，则需要重新计算。如果计算特别复杂或者计算耗时特别多，那么缓存丢失对于整个 Job 的影响是不容忽视的。** 为了避免缓存丢失重新计算带来的开销，Spark 又引入了**检查点（checkpoint）机制**。

**缓存 vs 检查点（必背对比表）**：

| 维度 | 缓存（cache/persist） | 检查点（checkpoint） |
|---|---|---|
| **时机** | **在计算结束后**，直接将**计算结果**通过用户定义的**存储级别**写入不同介质 | **在计算完成后，重新建立一个 Job 来计算** |
| **存储级别支持的介质** | **内存、本地文件系统和 Tachyon**（存储级别定义了缓存存储的介质） | — |
| **依赖关系** | **保留** RDD 的依赖链 | **丢弃该 RDD 以前的依赖关系，使该 RDD 成为顶层父 RDD** |
| **失败恢复** | 需要沿 Lineage 重算 | **只需要恢复该 RDD，而不需要重新计算该 RDD** |
| **触发方式** | `persist()` / `cache()`（惰性标记，首次 action 触发） | **`checkpoint` 是一个函数，需要主动调用** |

**推荐做法**：**为了避免重复计算，推荐先将 RDD 缓存，这样就能保证检查点的操作可以快速完成。**

> [!note] 经典例子（帮助理解"为什么 checkpoint 能救命"）
> 假设你在**迭代 1000 次**的计算中在**第 999 次失败了**：
> - **没有 checkpoint** → **只能从第 1 次重新开始恢复**。
> - **在第 998 次迭代时做过 checkpoint** → **只需要恢复第 998 次产生的 RDD，然后再执行 2 次迭代**即可完成总共 1000 次迭代。

> [!warning] 易错点：checkpoint 的代价
> checkpoint **要额外启动一个 Job 重新计算一遍**——**它不是免费的**。所以只有在 **lineage 很长 / 计算很贵**（典型：迭代式算法）时才划算；**短作业做 checkpoint 反而变慢**。

#### 3.3 RDD 的转换和 DAG 的生成

Spark 会根据用户提交的计算逻辑中的 **RDD 的转换和动作来生成 RDD 之间的依赖关系**，同时**这个计算链也就生成了逻辑上的 DAG**。

**Word Count 示例代码**：

```scala
val file = spark.textFile("hdfs://...")
val counts = file.flatMap(line => line.split(" ")).map(word => (word, 1)).reduceByKey(_ + _)
counts.saveAsTextFile("hdfs://...")
```

**代码逐步解释（6 步，必背）**：

| 步骤 | 内容 |
|---|---|
| **①** | **`spark` 是 `org.apache.spark.SparkContext` 的实例**，它是**用户程序和 Spark 的交互接口**。`spark` 会**负责连接到集群管理者**，并根据用户设置或者系统默认设置**申请计算资源，完成 RDD 的创建**等 |
| **②** | **`spark.textFile("hdfs://...")` 完成了一个 `org.apache.spark.rdd.HadoopRDD` 的创建**，并且完成了一次 RDD 的转换：**通过 `map` 转换到一个 `org.apache.spark.rdd.MapPartitionsRDD`**。也就是说，**`file` 实际上是一个 `MapPartitionsRDD`**，它保存了文件的所有行的数据内容 |
| **③** | **`flatMap(line => line.split(" "))`**：将 `file` 中的所有行的内容**以空格分隔为单词的列表**，然后**将这个按照行构成的单词列表合并为一个列表**。最后，**以每个单词为元素的列表被保存到 `MapPartitionsRDD`** |
| **④** | **`map(word => (word, 1))`**：将第 2 步生成的 `MapPartitionsRDD` **再次经过 `map` 将每个单词 `word` 转为 `(word, 1)` 的元组**。这些元组最终被放到**一个 `MapPartitionsRDD`** 中 |
| **⑤** | **`reduceByKey(_ + _)`**：**首先会生成一个 `MapPartitionsRDD`，起到 map 端 combiner 的作用**；**然后会生成一个 `ShuffledRDD`，它从上一个 RDD 的输出读取数据，作为 reducer 的开始**；**最后，还会生成一个 `MapPartitionsRDD`，起到 reducer 端 reduce 的作用** |
| **⑥** | **首先会生成一个 `MapPartitionsRDD`**，这个 RDD 会通过调用 **`org.apache.spark.rdd.PairRDDFunctions#saveAsHadoopDataset`** 向 HDFS 输出 RDD 的数据内容。最后，调用 **`org.apache.spark.SparkContext#runJob`** 向集群提交这个计算任务 |

> [!note] 核心考点：`reduceByKey` 会产生 **3 个 RDD**
> **`MapPartitionsRDD`（map 端 combiner）→ `ShuffledRDD`（读上游 shuffle 输出）→ `MapPartitionsRDD`（reduce 端聚合）**。
> 这就是"**reduceByKey 会先在本地做 combine 再 shuffle**"的实现依据——**map 端 combiner 那个 `MapPartitionsRDD` 就是本地聚合**。

**依赖分类**：根据依赖于 parent RDD(s) 的 Partitions 的不同情况，Spark 将这种依赖分为两种 —— **宽依赖** 和 **窄依赖**。**依赖关系通过 `org.apache.spark.Dependency` 表示。**

##### 3.3.1 RDD 的依赖关系（原文编号重复，此处为第二个 3.3.1）

**窄依赖**：**每一个 parent RDD 的 Partition 最多被子 RDD 的一个 Partition 使用**。**输入输出是一对一的算子**。

```
RDD0                RDD1
Partition0 =====> Partition0
Partition1 =====> Partition1
Partition2 =====> Partition2
Partition3 =====> Partition3
Partition4 =====> Partition4
```

**宽依赖**：**多个子 RDD 的 Partition 会依赖同一个 parent RDD 的 Partition**。

```
RDD0                RDD1
Partition0 =====┐
Partition1 =====┼──> Partition0
Partition2 =====┘
Partition3 =====┐──> Partition1
Partition4 =====┘
```

**窄依赖的两种具体实现（必背）**：

| 实现 | 说明 |
|---|---|
| **`OneToOneDependency`** | **一对一的依赖**，**RDD 仅仅依赖于 parent RDD 相同 ID 的 Partition** |
| **`RangeDependency`** | **范围的依赖**，**它仅仅被 `org.apache.spark.rdd.UnionRDD` 使用**。`UnionRDD` 是**把多个 RDD 合成一个 RDD**，**这些 RDD 是被拼接而成**，即**每个 parent RDD 的 Partition 的相对顺序不会变，只不过每个 parent RDD 在 `UnionRDD` 中的 Partition 的起始位置不同** |

**三种典型窄依赖场景**：

| 算子 | 依赖形态 |
|---|---|
| **`map`、`filter`** | 一对一（`OneToOneDependency`） |
| **`union`** | `RDD0.P1/P2` → `RDDX.P1/P2`，`RDD1.P1/P2` → `RDDX.P3/P4`（**`RangeDependency`，拼接**） |
| **`join with inputs co-partitioned`** | `RDDX.P1` 对应 `RR0.P1` 和 `RDD1.P1`（**协同划分的 join 是窄依赖**） |

**两种典型宽依赖场景**：

| 算子 | 依赖形态 |
|---|---|
| **`groupByKey`** | **子 RDD 的所有 Partition(s) 会依赖于 parent RDD 的所有 Partition(s)**，**子 RDD 的 Partition 是 parent RDD 的所有 Partition Shuffle 的结果**，因此**这两个 RDD 是不能通过一个计算任务来完成的** |
| **`join with inputs not co-partitioned`** | **对于需要 parent RDD 的所有 Partition 进行 join 的转换，也是需要 Shuffle，这类 join 的依赖就是宽依赖** |

> [!warning] 易错点：**join 既可能是窄依赖，也可能是宽依赖**
> 判据是**输入是否协同划分（co-partitioned）**：
> - **已协同划分**（两个 RDD 有相同的 `Partitioner` 且分区数一致）→ **窄依赖，无需 Shuffle**；
> - **未协同划分** → **宽依赖，需要 Shuffle**。
> 这是面试高频陷阱。

**宽依赖的实现只有一种：`ShuffleDependency`**

- **子 RDD 依赖于 parent RDD 的所有 Partition，因此需要 Shuffle 过程**。
- **宽依赖支持两种 Shuffle Manager**：
  - **`org.apache.spark.shuffle.hash.HashShuffleManager`**（**基于 Hash 的 Shuffle 机制**）；
  - **`org.apache.spark.shuffle.sort.SortShuffleManager`**（**基于排序的 Shuffle 机制**）。

> [!info] 承上启下
> 这两种 `ShuffleManager` 是**第 7 章的研究对象**。记住：**`ShuffleDependency` 是调度层视角的"宽依赖"，`ShuffleManager` 是执行层视角的"具体怎么 shuffle"**。

##### 3.3.2 DAG 的生成（原文编号重复，此处为第二个 3.3.2）

**Lineage 的两个作用**：

1. **保证一个 RDD 被计算前，它所依赖的 parent RDD 都已经完成了计算**；
2. **实现了 RDD 的容错性** —— 如果一个 RDD 的部分或者全部的计算结果丢失了，那么就需要重新计算这部分丢失的数据。

**Spark 如何根据 DAG 生成计算任务（Stage 划分原理，★★★ 必背）**：

| 依赖类型 | 为什么这样划分 |
|---|---|
| **窄依赖** | **由于 Partition 依赖关系的确定性，Partition 的转换处理就可以在同一个线程里完成**，**窄依赖被 Spark 划分到同一个执行阶段** |
| **宽依赖** | **由于 Shuffle 的存在，只能在 parent RDD(s) Shuffle 处理完成后，才能开始接下来的计算**，因此**宽依赖就是 Spark 划分 Stage 的依据**，即**Spark 根据宽依赖将 DAG 划分为不同的 Stage** |

**Stage 内部与 Stage 之间**：

- **在一个 Stage 内部，每个 Partition 都会被分配一个计算任务（Task），这些 Task 是可以并行执行的**。
- **Stage 之间根据依赖关系变成了一个大粒度的 DAG，这个 DAG 的执行顺序也是从前向后的**。
- 也就是说，**Stage 只有在它没有 parent Stage 或者 parent Stage 都已经执行完成后，才可以执行**。

> [!note] 一句话总结（背这句）
> **窄依赖 → 流水线（同一 Stage）；宽依赖 → 切一刀（新 Stage）。Stage 数 = 宽依赖数 + 1。**

##### 3.3.3 Word Count 的 RDD 转换和 DAG 划分的逻辑视图

```
   HadoopRDD          MapPartitionsRDD        MapPartitionsRDD              MapPartitionsRDD
  （a b / c c / …）  （flatMap 后单词）      （map 后 (word,1)）          （reduceByKey 结果）
                                                                        (a,2)(b,1) (c,3)(d,1) (e,3)
                                                                              ↑
                        ShuffledRDD  <────────────  reduce by key ─────────────┘
```

**关键过程（原文强调）**：

1. **在转换操作 `reduceByKey` 时会触发一个 Shuffle（洗牌）的过程**。
2. **在 Shuffle 开始之前，有一个本地聚合的过程** —— 比如**第三个分片的 `(e,1)(e,1)` 聚合成了 `(e,2)`**。
3. **Shuffle 的结果是为下游的 Task 生成了三个分片，这三个分片就构成了 `ShuffledRDD`**。
4. **之后在做了一个聚合之后，就生成了结果的 RDD**。

> [!note] "本地聚合"就是 map 端 combiner
> 这一步是 `reduceByKey` 相比 `groupByKey` **性能优势的根源**：**先在本地把相同 key 合并，再 shuffle，网络传输量大幅下降**。
> 对比记忆：**`groupByKey` 没有 map 端 combiner**（见 3.3.2 的 `groupByKey` 图，Shuffle 前直接是原始数据）→ **大数据量下不要用 `groupByKey` 做聚合**。

#### 3.4 RDD 的计算

**总流程**：**原始的 RDD 经过一系列转换后，会在最后一个 RDD 上触发一个动作，这个动作会生成一个 Job**。在 **Job 被划分为一批计算任务（Task）后，这批 Task 会被提交到集群上的计算节点去计算**。**计算节点执行计算逻辑的部分称为 Executor**。**Executor 在准备好 Task 的运行时环境后，会通过调用 `org.apache.spark.scheduler.Task#run` 来执行计算。**

**两种 Task（呼应 1.3 节）**：

| Task 类 | 生成位置 |
|---|---|
| **`org.apache.spark.scheduler.ShuffleMapTask`** | **其余所有的阶段**（非最后一个 Stage）都会生成 |
| **`org.apache.spark.scheduler.ResultTask`** | **DAG 的最后一个阶段会为每个结果的 Partition 生成一个 `ResultTask`** |

**生成的 Task 会被发送到已经启动的 Executor 上，由 Executor 来完成计算任务的执行。**

##### 3.4.2 Task 的执行起点

**调用链（必背）**：

```
Task#run
  └─> ShuffleMapTask#runTask  /  ResultTask#runTask
        └─> RDD#iterator            ← 计算由此开始
```

**`RDD#iterator` 的分支逻辑（★★★ 必背三级查找）**：

| 条件 | 行为 |
|---|---|
| **存储级别不是 `NONE`** | **先检查是否有缓存**；**没有缓存则要进行计算** |
| **存储级别是 `NONE`，且有 checkpoint** | **直接读取 checkpoint 结果** |
| **存储级别是 `NONE`，且无 checkpoint** | **直接进行计算** |

**`SparkEnv`（重要）**：

- **`SparkEnv` 中包含了一个运行时节点所需要的所有的环境信息**。
- 该对象有很多属性，如 **`cacheManager` 是 `org.apache.spark.CacheManager`，它负责调用 `BlockManager` 来管理 RDD 的缓存** —— **如果当前 RDD 原来计算过并且把结果缓存起来，那么接下来的运算都可以通过 `BlockManager` 来直接读取缓存后返回**。
- **在用户创建 `org.apache.spark.SparkContext` 时会创建 `org.apache.spark.SparkEnv`。**

##### 3.4.3 缓存的处理

**什么是存储级别？** 从用户的角度来看就是**缓存保存到不同的存储位置**，比如**内存、硬盘、Tachyon**；还有**缓存的数据是否需要序列化**等。

| 要点 | 说明 |
|---|---|
| **`cacheManager` 的作用** | **对 Storage 模块进行了封装**，使得 RDD **可以更加简单地从 Storage 模块读取或者写入数据** |
| **Partition 与 Block 的对应** | **RDD 的每个 Partition 对应 Storage 模块的一个 Block**，不过 **Block 是 Partition 经过处理后的数据**。**在系统实现的层面上，可以认为 Partition 和 Block 是一一对应的** |
| **判断是否需要计算** | **`cacheManager` 会通过 `getOrCompute` 来判断当前的 RDD 是否需要进行计算** |
| **写入** | **在计算结束后，计算结果会根据用户定义的存储级别，写入 `BlockManager` 中**，**下次就可以不经过计算而直接读取该 RDD 的计算结果** |

> [!note] `getOrCompute` 是第 8 章的主角
> **"有就取，没有就算，算完按存储级别写回"** —— 这一句就是 `CacheManager#getOrCompute` 的全部语义，也是 **Storage** 模块对外暴露的核心能力。

##### 3.4.4 checkpoint 的处理

**读路径**：**在缓存没有命中的情况下，首先会判断是否保存了 RDD 的 checkpoint，如果有，则读取 checkpoint。**

**写路径（`RDDCheckpointData#doCheckpoint` 的 4 个动作，必背）**：

1. **首先在 Job 结束后，会判断是否需要 checkpoint**。如果需要，就调用 **`org.apache.spark.rdd.RDDCheckpointData#doCheckpoint`**。
2. **`doCheckpoint` 首先为数据创建一个目录**。
3. **然后启动一个新的 Job 来计算，并且将计算结果写入新创建的目录**。
4. **根据结果的路径接着创建一个 `org.apache.spark.rdd.CheckpointRDD`**；**最后，原始 RDD 的所有依赖被清除** —— 这就意味着 **RDD 的转换的计算链（compute chain）等信息都被清除**。

**写入实现**：**`org.apache.spark.rdd.CheckpointRDD#writeToFile`**。
**读取实现**：**checkpoint 的数据可以通过 `checkpointRDD` 的 `readFromFile` 读取**。

> [!question] 一个精妙的实现问题（原文自问自答，必背）
> **上述逻辑在清除了 RDD 的依赖后，并没有和 checkpointRDD 建立联系，那么 Spark 是如何确定一个 RDD 是否被 checkpoint 了，而且正确读取 checkpoint 的数据呢？**
>
> **答案就在 `org.apache.spark.rdd.RDD#dependencies` 的实现**：**它会首先判断当前的 RDD 是否已经 Checkpoint 过，如果有，那么 RDD 的依赖就变成了对应的 `CheckpointRDD`。**
>
> 即：**不是靠"加一个指针"，而是靠"改 `dependencies` 的返回值"** —— 一旦依赖变成 `CheckpointRDD`，后续沿 Lineage 回溯时自然就会走到 `CheckpointRDD#compute`（直接读文件），**从而自动实现"从这里开始恢复"**。

##### 3.4.5 RDD 的计算逻辑

**RDD 的计算逻辑在 `org.apache.spark.rdd.RDD#compute` 中实现。每个特定的 RDD 都会实现 `compute`。**

| RDD 类型 | `compute` 做什么 |
|---|---|
| **`CheckpointRDD`** | **直接读取 checkpoint 数据** |
| **`HadoopRDD`** | **读取指定 Partition 的数据** |
| **`MapPartitionsRDD`** | **将用户的转换逻辑作用到指定的 Partition 上** |

> [!note] 与属性 ② 的呼应
> 属性 ② 说"每个 RDD 都会实现 `compute` 函数，`compute` 函数会对迭代器进行复合，不需要保存每次计算的结果"——**`MapPartitionsRDD` 就是最典型的例子：把用户函数套在父 RDD 的迭代器上，一路 `map` 下去，不落盘。**

#### 3.5 RDD 的容错机制

**RDD 实现了基于 Lineage 的容错机制。RDD 的转换关系，构成了 compute chain，可以把这个 compute chain 认为是 RDD 之间演化的 Lineage。在部分计算结果丢失时，只需要根据这个 Lineage 重算即可。**

**例子（原文图，必背）**：

```
   RDD0                        RDD1                        RDD2
Partition0 ──────────────> Partition0（缓存过）        Partition0 … Partition4
Partition1 ──────────────> Partition1（缓存过）
Partition2 ──────────────> Partition2（缓存丢失!）      RDD3
Partition3 ──────────────> Partition3（缓存过）        Partition0 … Partition4
Partition4 ──────────────> Partition4（缓存过）
```

> **假如 RDD2 所在的计算作业先计算的话，那么计算完成后 RDD1 的结果就会被缓存起来。**
> **上述例子是说 RDD1 的 Partition2 缓存丢失。如果现在计算 RDD3 所在的作业，那么它所依赖的 Partition0、1、3 和 4 的缓存都是可以使用的，无须再次计算。但是 Partition2 由于缓存丢失，需要从头开始计算，Spark 会从 RDD0 的 Partition2 开始，重新开始计算。**

**内部实现视角**：**DAG 被 Spark 划分为不同的 Stage，Stage 之间的依赖关系可以认为就是 Lineage。**

> [!warning] 易错点：Lineage 的粒度是 **Partition**，不是 RDD
> 例子里只重算 **RDD1 的 Partition2**，其他 4 个分区的缓存照用。**"RDD 的各个 Partition 是相对独立的"**（3.2.4）是这条性质的根据。

**Tachyon（Alluxio 前身）的两个维度容错（拓展阅读）**：

| 维度 | 机制 |
|---|---|
| **① Tachyon 集群的元数据的容错** | **采用了类似于 HDFS 的 Name Node 的元数据容错机制**，即**将元数据保存到一个 Image 文件，并且保存了元数据变化的编辑日志（EditLog）** |
| **② Tachyon 保存的数据的容错机制** | **这个机制类似于 RDD 的 Lineage** —— **Tachyon 会保留生成文件数据的 Lineage，在数据丢失时会通过这个 Lineage 来恢复数据**。**如果是 Spark 的数据，那么在数据丢失时 Tachyon 会启动 Spark 的 Job 来重算这部分内容；如果是 Hadoop 产生的数据，那么重新启动相应的 Map Reduce Job 就可以** |

> [!warning] 原文状态提示（重要）
> **"现在 Tachyon 的容错机制的实现还处于开发阶段，并不推荐将这个机制应用于生产环境。"**
> **不过这并不影响 Spark 使用 Tachyon** —— **如果 Spark 保存到 Tachyon 的部分数据丢失，那么 Spark 会根据自有的容错机制来重算这部分数据。**
> ⚠️ 注：这是本书写作时（Spark 1.x 时代）的状态，**Tachyon 后来改名 Alluxio 并已可用于生产**，此处按原文记录。

> [!question] 第 3 章自测
> 1. 分布式数据集容错的两种方式是什么？**为什么 Spark 不选检查点？** RDD 如何折中？
> 2. RDD **适合/不适合**哪类应用？各举一例。
> 3. **RDD 的 5 个属性**，逐条说出细节。
> 4. **默认分区数是多少？** 分区与 `BlockManager` 的 Block、与 Task 的关系？
> 5. `compute` 函数的粒度是什么？为什么说"不需要保存每次计算的结果"？
> 6. `Partitioner` 有哪两种？**什么 RDD 才有 Partitioner？** 它决定了哪两个数量？
> 7. 属性 ⑤ 是什么？体现什么理念？
> 8. RDD 的两种创建方式？transformation 与 action 的区别？**`reduceByKey` 是哪种？**
> 9. **为什么转换是惰性的？** 惰性带来什么好处？
> 10. `groupByKey` 内部经过哪 3 个 RDD？`ShuffledRDD` 自己做什么？
> 11. 缓存通常快多少倍？`cache()` 与 `persist()` 的关系？缓存丢失后如何容错？
> 12. **缓存 vs checkpoint** 的 5 个维度对比？为什么推荐"先缓存再 checkpoint"？
> 13. checkpoint 后 RDD 的依赖如何变化？**Spark 靠什么机制知道一个 RDD 已被 checkpoint？**
> 14. **窄依赖与宽依赖的定义？** 各自的典型算子？**join 什么时候是窄依赖？**
> 15. 窄依赖的两个实现类？`RangeDependency` 被谁使用、语义是什么？
> 16. 宽依赖的实现类？支持哪两种 `ShuffleManager`？
> 17. **Stage 划分的依据是什么？为什么？Stage 内部/之间的执行关系？**
> 18. WordCount 的 `reduceByKey` 产生哪 3 个 RDD？**Shuffle 前的本地聚合**是什么、有什么用？
> 19. Task 执行起点的调用链？**`RDD#iterator` 的三级分支（缓存 / checkpoint / 计算）**？
> 20. `SparkEnv` 是什么、何时创建？`cacheManager` 的作用？`getOrCompute` 做什么？
> 21. Partition 与 Block 的关系？
> 22. checkpoint 写入的 4 个动作？写入/读取分别由哪个方法实现？
> 23. `RDD#compute` 在 `CheckpointRDD` / `HadoopRDD` / `MapPartitionsRDD` 中分别做什么？
> 24. Lineage 容错的**粒度**是什么？举例说明"只重算丢失分区"。
> 25. Tachyon 的两个维度容错？原书对其生产可用性的评价是什么？

### 第 4 章 Scheduler 模块详解（来源 A）

> [!tip] 本章定位（来源 A）
> 讲 **`org.apache.spark.scheduler` 包**下的类是怎么协作的。三个主角：**DAGScheduler**（DAG → Stage → TaskSet）、**`TaskScheduler`**（TaskSet → 资源分配 + 重试 + 推测执行）、**`SchedulerBackend`**（向 Cluster Manager 要资源、发 Task）。
> 读完要能说出：**`count()` 从 `RDD#count` 到 `handleJobSubmitted` 的 6 步调用栈**、**Stage 划分的递归过程**、**FIFO 与 FAIR 的调度树结构差异**、**Task 结果回传的三种大小策略**。

#### 4.1 模块概述

##### 4.1.1 整体架构

**任务调度模块主要包含两大部分，即 **DAGScheduler** 和 `TaskScheduler`**，它们负责**将用户提交的计算任务按照 DAG 划分为不同的阶段并且将不同阶段的计算任务提交到集群进行最终的计算**。

```
 RDD Objects                  DAGScheduler                    TaskScheduler                     Worker
 rdd1.join(rdd2)              split graph into                                                  Threads
     .groupBy(..)  --DAG-->   stages of tasks      --TaskSet-->  Cluster Manager  --Task-->     BlockManager
     .filter(..)              submit each stage as ready        lanuch task via cluster manager execute tasks
 build operator DAG                                             retry fail or straggling tasks  store and serve blocks
```

| 要素 | 说明 |
|---|---|
| **① RDD Objects** | 可以理解为用户实际代码中创建的 RDD，**这些代码逻辑上组成了一个 DAG，支持复杂拓扑** |
| **② DAGScheduler** | **主要负责分析用户提交的应用，并根据计算任务的依赖关系建立 DAG，然后将 DAG 划分为不同的 Stage（阶段）**；**其中每个 Stage 由可以并发执行的一组 Task 构成**，**每个 Task 对应一个 Partition**，**这些 Task 的执行逻辑完全相同，只是作用于不同的数据**。⚠️ **DAG 在不同的资源管理框架（即部署方式，包括 Standalone、Mesos、YARN、Local、EC2 等）下的实现是相同的** |
| **③ `TaskScheduler`** | 在 DAGScheduler 将这组 Task 划分完成后，会将这组 Task 提交到 `TaskScheduler`。**`TaskScheduler` 通过 Cluster Manager 在集群中的某个 Worker 的 Executor 上启动任务**。在 Executor 中运行的任务，**如果缓存中没有计算结果，那么就需要开始计算**，同时，**计算的结果会回传到 Driver 或者保存在本地**。⚠️ **在不同的资源管理框架下，`TaskScheduler` 的实现方式是有差别的**，但是**最重要的实现是 `org.apache.spark.scheduler.TaskSchedulerImpl`**。**对于 Local、Standalone 和 Mesos 来说，它们的 `TaskScheduler` 就是 `TaskSchedulerImpl`；对于 YARN Cluster 和 YARN Client 的 `TaskScheduler` 的实现也是继承自 `TaskSchedulerImpl`** |
| **④ Driver 的位置** | **所谓 driver 是指定你的运行代码。** **client 模式下，你的 client 就是在你在客户端中。cluster 模式下，似乎应该是在 `ApplicationMaster` 中，它出现的位置是随机的** |

> [!note] 记忆锚点：DAGScheduler 跨部署方式通用，TaskScheduler 不通用
> **DAG 切 Stage 是纯逻辑行为，与资源框架无关** → 一份代码通吃；
> **真正向集群要资源、发任务是 TaskScheduler/Backend 的事** → 按部署方式分化（但都以 `TaskSchedulerImpl` 为基类）。

##### 4.1.2 Scheduler 的实现概述

**任务调度模块涉及的最重要的三个类**：

| 类 | 角色 |
|---|---|
| **`org.apache.spark.scheduler.DAGScheduler`** | 划分 Stage、生成 TaskSet |
| **`org.apache.spark.scheduler.SchedulerBackend`** | 分配资源、启动 Task |
| **`org.apache.spark.scheduler.TaskScheduler`** | 接收 TaskSet、提交任务、重试与推测执行 |

**① `SchedulerBackend`（trait）**

- 作用：**分配当前可用的资源**，具体就是**向当前等待分配计算资源的 Task 分配计算资源（即 Executor），并且在分配的 Executor 上启动 Task**，完成计算的调度过程。
- **它使用 `reviveOffers` 完成上述的任务调度**。**`reviveOffers` 可以说是它最重要的实现**。
- **`org.apache.spark.scheduler.cluster.CoarseGrainedSchedulerBackend` 是 `SchedulerBackend` 的一个实现**，同时 **YARN、Standalone 和 Mesos 都是基于它加入了自身特有的逻辑**。

**② `TaskScheduler`（trait）**

- 作用：**为创建它的 `SparkContext` 调度任务**，即从 **DAGScheduler** **接收不同 Stage 的任务，并且向集群提交这些任务，并为执行特别慢的任务启动备份任务**。
- **是以后实现多种任务调度器的基础**，不过**当前的 `org.apache.spark.scheduler.TaskSchedulerImpl` 是唯一实现**。

**`TaskSchedulerImpl` 会在以下 4 种场景下调用 `SchedulerBackend#reviveOffers`（必背）**：

| # | 场景 |
|---|---|
| ① | **有新任务提交时** |
| ② | **有任务执行失败时** |
| ③ | **计算节点（即 Executor）不可用时** |
| ④ | **某些任务执行过慢而需要为它重新分配资源时** |

**③ 对应关系**：**每个 `SchedulerBackend` 都会对应一个唯一的 `TaskScheduler`，而它们都被 `SparkContext` 创建和持有。**

**④ 任务调度的逻辑图（8 步，必背）**：

```
生成 Job
  → DAGScheduler 划分 Stage
  → DAGScheduler 提交 Stage
  → DAGScheduler 为需要计算的 Partition 生成 TaskSet
  → TaskScheduler 提交计算任务
  → 调度器 SchedulableBuilder 调度任务
  → SchedulerBackend 为任务分配资源
  → SchedulerBackend 将任务提交到 Executor
```

> [!warning] 易错点：整个过程在哪跑？
> 原文明确：**上述过程都在 Client 端运行。**
> 即 **DAGScheduler / `TaskScheduler` / `SchedulerBackend` 都住在 Driver 进程里**，**不是分布式执行的**——它们只是"指挥部"，真正干活的是 Executor。

#### 4.2 DAGScheduler 实现详解

**入口示例**：以 RDD 的 Action **`count`** 为例。**RDD 的 `count` 实际上是调用 `SparkContext` 的 `org.apache.spark.SparkContext#runJob` 来进行提交 Job 的**。

```scala
def count(): Long = sc.runJob(this, Utils.getIteratorSize _).sum
```

**`SparkContext` 实现了很多 `runJob`，这些函数的区别就是调用参数的不同，不过这些 `runJob` 最后都会调用 `DAGScheduler` 的 `runJob`。**
**`DAGScheduler` 的 `runJob` 会开始对用户提交的 Job 进行处理，包括 Stage 的划分、Task 的生成等。**

##### 4.2.1 DAGScheduler 的创建

| 要点 | 说明 |
|---|---|
| **创建时机** | **`TaskScheduler` 和 **DAGScheduler** 都是在 `SparkContext` 创建的时候创建的** |
| **`TaskScheduler` 的创建方式** | 通过 **`org.apache.spark.SparkContext#createTaskScheduler`** 创建 |
| **DAGScheduler 的创建方式** | **直接调用的它的构造函数**创建。**只不过，**DAGScheduler** 保存了 `TaskScheduler` 的引用，因此需要在 `TaskScheduler` 创建之后进行创建** |
| **`MapOutputTrackerMaster`** | **运行在 Driver 端，管理 Shuffle Map Task 的输出**；**下游的 Task 可以通过 `MapOutputTrackerMaster` 来获取 Shuffle 输出的位置信息** |
| **`BlockManagerMaster`** | **也运行在 Driver 端**，它**管理整个 Job 的 Block 的信息** |

**Actor 体系（Spark 1.x 的实现，了解即可）**：

| 组件 | 职责 |
|---|---|
| **`DAGSchedulerEventProcessActor`** | **DAGScheduler** 除了初始化用于保存集群状态信息的数据结构，**还会创建一个 Actor**。**这个 Actor 的主要职责就是调用 **DAGScheduler** 的相应方法来处理 **DAGScheduler** 发送给它的各种消息** |
| **`DAGSchedulerActorSupervisor`** | **由于要保证 `eventProcessActor` 在 **DAGScheduler** 创建完成之后就需要处于可用的状态**，因此 Spark 引入了该 Supervisor，**由它来完成 `eventProcessActor` 的创建** |
| **监督策略** | **`DAGSchedulerActorSupervisor` 主要利用了 Actor 的监督策略**，即它创建的子 Actor 在出现错误时是如何进行错误处理：**如果它的子 Actor（就是 `eventProcessActor`）出现错误，则取消 **DAGScheduler** 的所有 Job，停止 `SparkContext`，最终退出**。**`DAGSchedulerActorSupervisor` 只处理一种消息，即创建一个 Actor** |

> [!note] 时序要求
> **之后，**DAGScheduler** 已经可以接受外界的消息，开始提供服务了。**
> 这条约束（"创建完成即可用"）正是引入 Supervisor 的原因——**防止 Actor 还在异步初始化时就有 Job 进来**。

##### 4.2.2 Job 的提交

**用户提交的 Job 最终会调用 **DAGScheduler** 的 `runJob`，它又会调用 `submitJob`。以 RDD 的动作 `count` 为例，调用过程（6 步，必背）**：

| # | 调用 |
|---|---|
| 1 | `org.apache.spark.rdd.RDD#count` |
| 2 | `org.apache.spark.SparkContext#runJob` |
| 3 | `org.apache.spark.scheduler.DAGScheduler#runJob` |
| 4 | `org.apache.spark.scheduler.DAGScheduler#submitJob` |
| 5 | `org.apache.spark.scheduler.DAGSchedulerEventProcessActor#receive` |
| 6 | **`org.apache.spark.scheduler.DAGScheduler#handleJobSubmitted`** |

**`submitJob` 的三个动作**：

1. **首先会为这个 Job 生成一个 Job ID**；
2. **并且生成一个 `JobWaiter` 的实例来监听 Job 的执行情况**。**`JobWaiter` 会监听 Job 的执行状态**，而 Job 是由多个 Task 组成的，**因此只有 Job 的所有 Task 都成功完成，Job 才标记为成功；任意一个 Task 失败都会标记该 Job 失败**；
3. 最后，**DAGScheduler 会向 `eventProcessActor` 提交该 Job，`eventProcessActor` 最终会调用 `handleJobSubmitted` 来处理这次提交的 Job**。

**Job / Stage / Task 的通俗定义（原文照录，务必记住）**：

| 概念 | 定义 |
|---|---|
| **Job** | **所谓一个 job，就是由一个 rdd 的 action 触发的动作**，可以简单地理解为，**当你需要执行一个 rdd 的 action 的时候，会生成一个 job** |
| **Stage** | **stage 是一个 job 的组成单位**，就是说，**一个 job 会被切分成 1 个或 1 个以上的 stage，然后各个 stage 会按照执行顺序依次执行** |
| **Task** | **即 stage 下的一个任务执行单元**，一般来说，**一个 rdd 有多少个 partition，就会有多少个 task** |

##### 4.2.3 Stage 的划分

**`handleJobSubmitted` 首先会根据 RDD 创建 `finalStage`。`finalStage`，就是最后的那个 Stage。然后创建 `ActiveJob` 后提交计算任务。**

**什么是 Stage？**

> **用户提交的计算任务是一个由 RDD 构成的 DAG，如果 RDD 在转换的时候需要做 Shuffle，那么这个 Shuffle 的过程就将这个 DAG 分为了不同的阶段（即 Stage）。**
> **由于 Shuffle 的存在，不同的 Stage 是不能并行计算的，因为后面 Stage 的计算需要前面 Stage 的 Shuffle 的结果。**
> **而一个 Stage 由一组完全独立的计算任务（即 Task）组成，每个 Task 的运算逻辑完全相同，只不过每个 Task 都会处理其所对应的 Partition。其中，Partition 的数量和 Task 的数量是一致的，即一个 Partition 会被该 Stage 的一个 Task 处理。**

**划分依据（3 条）**：

| # | 依据 |
|---|---|
| **①** | **RDD 在哪种转换的时候需要 Shuffle 取决于该 RDD 和它所依赖的 RDD(s) 的关系**。**RDD 和它依赖的 parent RDD(s) 的关系有两种不同的类型，即窄依赖（narrow dependency）和宽依赖（wide dependency）** |
| **②** | **对于窄依赖**，**由于 RDD 每个 Partition 依赖固定数量的 parent RDD 的 Partition**，**因此可以通过一个 Task 来处理这些 Partition**，**而且这些 Partition 相互独立，所以这些 Task 可以并行执行** |
| **③** | **对于宽依赖**，**由于需要 Shuffle，因此只有所有的 parent RDD 的 Partition Shuffle 完成，新的 Partition 才会形成**，这样接下来的 Task 才可以继续处理。**因此，宽依赖可以认为是 DAG 的分界线，或者说 Spark 根据宽依赖将 Job 划分为不同的阶段（Stage）** |

**划分过程（递归，原文示例，★★★ 必背）**：

```
  A: p1          B: p1
Stage 1  p2           p2 ────────┐
         p3 ─groupBy─> p3 ───────┤
                                  │
C: p1 ──> D: p1 ────> F: p1 ─────>│  G
   p2 ──>     p2 ────>   p2 ─────>│     Stage 3
      map                          │
         E: p1 ────>   p3 ────────┘
Stage 2      p2 ─union─> p4 ────────┘
```

**递归划分步骤（按原文顺序复述）**：

1. **Stage 的划分是从最后一个 RDD 开始的，也就是触发 Action 的那个 RDD。**
2. **首先，RDD G（最后一个 RDD）会从 `SparkContext` 的 `runJob` 开始，通过调用栈来开始 Stage 的划分。**
3. **划分从 RDD G 的依赖开始，RDD G 依赖于两个 RDD，一个是 RDD B，一个是 RDD F。其中先处理 RDD B 还是 RDD F 是随机的。**
4. **这里首先处理 RDD B，由于和 RDD B 的依赖是窄依赖，因此 RDD G 和 RDD B 可以划分到一个 Stage（即 Stage 3）。**
5. **再处理 RDD F，由于这个依赖是宽依赖，RDD F 和 RDD G 被划分到不同的 Stage（即 Stage 2 和 Stage 3），其中 RDD F 所在的 Stage 2 是 RDD G 所在的 Stage 3 的 parent Stage。**
6. **接下来处理 RDD B 的依赖，由于它依赖的 RDD A 是宽依赖，因此它们属于不同的 Stage（即 Stage 1 和 Stage 3）。**
7. **这样，RDD B 和 RDD G 同属于 Stage 3，而这个 Stage 直接的 parent Stage 有两个，就是 RDD A 和 RDD F 分别属于的两个 Stage（即 Stage 1 和 Stage 2）。**
8. **接下来的划分采用相同的逻辑，递归进行。**
9. **最后，这个 DAG 被划分为三个 Stage**：
   - **Stage 1**：**RDD A** 所在；
   - **Stage 2**：**RDD C、RDD D、RDD E、RDD F** 所在；
   - **Stage 3**：**RDD B 及 RDD G** 所在。
10. **其中 Stage 1 和 Stage 2 是相互独立的，可以并发执行；Stage 3 依赖于 Stage 1 和 Stage 2，只有 Stage 1 和 Stage 2 完成计算，它才可以开始计算。**

**生成的 Task 类型**：

| Stage | RDD | Task 类型 | 说明 |
|---|---|---|---|
| **Stage 1** | RDD A（**3 个 Partition**） | **`ShuffleMapTask` × 3** | **这些 Task 会将结果写入到三个 Partition** |
| **Stage 2** | RDD C/D/E/F | **`ShuffleMapTask`** | 同样由 `ShuffleMapTask` 组成 |
| **Stage 3** | RDD B + RDD G | **`ResultTask` × 3** | 最后一个 Stage |

> [!warning] 易错点：划分顺序是"从后往前"，执行顺序是"从前往后"
> **划分**（递归 visit）从 `finalRDD` 逆着依赖往回走；**执行**则必须 parent Stage 先完成。**别把两个方向搞混。**

##### 4.2.4 任务的生成

**`handleJobSubmitted` 生成 `finalStage` 后就会为该 Job 生成一个 `org.apache.spark.scheduler.ActiveJob`，并准备计算这个 `finalStage`。**

```scala
val job = new ActiveJob(jobId, finalStage, func, partitions, callSite, listener, properties)
```

**本地模式运行的 4 个条件（必须同时满足，必背）**：

| # | 条件 |
|---|---|
| 1 | **`spark.localExecution.enabled` 设置为 `true`** |
| 2 | **用户程序显式指定可以本地运行** |
| 3 | **`finalStage` 没有 parent Stage** |
| 4 | **仅有一个 Partition** |

> [!note] 条件 3、4 的理由
> **主要为了保证任务可以快速执行**；**如果有多个 Stage 或者多个 Partition 的话，本地运行可能会因为本机计算资源的局限性而影响任务的计算速度。**

**提交 Stage 的递归逻辑**：除了本地运行的，**`handleJobSubmitted` 会调用 `submitStage` 来提交这个 Stage**，**如果它的某些 parent Stage 没有提交，那么递归提交那些未提交（或者叫未计算）的 parent Stage**。**只有所有的 parent Stage 都计算完成后（无效的 parent Stage 直接停止它），才能提交它。**

**`submitMissingTasks` —— **DAGScheduler** 的最后工作（必背）**：

| 步骤 | 内容 |
|---|---|
| **① 取得需要计算的 Partition** | **对于最后的 Stage，它对应的 Task 是 `ResultTask`，因此判断该 Partition 的 `ResultTask` 是否已经结束，如果结束那么就无需计算** |
| | **对于其他的 Stage，它们对应的 Task 都是 `ShuffleMapTask`，因此只需要判断 Stage 是否有缓存的结果即可** |
| **② 生成 Task** | **在判断出哪些 Partition 需要计算后，就会为每个 Partition 生成 Task** |
| **③ 封装为 `TaskSet`** | **然后这些 Task 会被封装到 `org.apache.spark.scheduler.TaskSet#TaskSet`，然后提交给 `TaskScheduler`** |

> [!note] Stage 与 TaskSet 的关系
> **从逻辑上，Stage 包含了 TaskSet，它们是一对一的关系**，**`TaskSet` 保存了 Stage 包含的一组完全相同的 Task**。

**收尾**：**至此，**DAGScheduler** 就完成了它的使命，然后它会等待 `TaskScheduler` 最终向集群提交这些 Task，监听这些 Task 的状态。**

#### 4.3 任务调度实现详解

**`TaskScheduler` 与 `SchedulerBackend` 的分工（必背）**：

| 组件 | 职责 |
|---|---|
| **`TaskScheduler`** | **负责 Application 的不同 Job 之间的调度**，**在 Task 执行失败时启动重试机制**，并且**为执行速度慢的 Task 启动备份的任务**（推测执行） |
| **`SchedulerBackend`** | **负责与 Cluster Manager 交互，取得该 Application 分配到的资源**，并且**将这些资源传给 `TaskScheduler`，由 `TaskScheduler` 为 Task 最终分配计算资源** |

**每个 `TaskScheduler` 都对应一个 `SchedulerBackend`。**

##### 4.3.1 TaskScheduler 的创建

- **`TaskScheduler` 和 **DAGScheduler** 都是在 `SparkContext` 创建的时候创建的。其中，`TaskScheduler` 是通过 `org.apache.spark.SparkContext#createTaskScheduler` 创建的。**
- **`createTaskScheduler` 会根据传入的 Master 的 URL 的规则判断集群的部署方式（或者说是资源管理方式）**，比如是 **Standalone、Mesos、YARN 或者是 Local** 等。**根据不同的部署方式，生成不同的 `TaskScheduler` 和 `SchedulerBackend`。**

##### 4.3.2 Task 的提交概述

**DAGScheduler 完成了对 Stage 的划分后，会按照顺序逐个将 Stage 通过以下调用提交到 `TaskScheduler`：**
**`org.apache.spark.scheduler.TaskSchedulerImpl#submitTasks` 由 `submitTasks` 开始 Task 级别的资源调度，这个调用是一个有 8 个子任务调用的调用栈。**

| 调用栈 | 内容 |
|---|---|
| **调用栈 1** | **主要是将保存这组任务的 `TaskSet` 加入到一个 `TaskSetManager` 中**：<br>`val manager = new TaskSetManager(this, taskSet, maxTaskFailures)`<br>**`TaskSetManager` 会根据数据的就近原则（locality aware）为 Task 分配计算资源，监控 Task 的执行状态并采取必要的措施，比如失败重试，慢任务的推测性执行** |
| **调用栈 2** | `schedulableBuilder.addTaskSetManager(manager, manager.taskSet.properties)`<br>**`schedulableBuilder` 是 Application 级别的调度器**，**现在支持两种调度策略，FIFO（First In First Out，先进先出）和 FAIR（公平调度）**。**`schedulableBuilder` 会确定 `TaskSetManager` 的调度顺序，然后由 `TaskSetManager` 根据就近原则来确定 Task 运行在哪个 Executor 上** |
| **调用栈 3、4** | **并没有特别复杂的逻辑** |
| **调用栈 5** | **就是响应 `CoarseGrainedSchedulerBackend` 的资源调度请求，为每个 Task 具体分配资源**。**它的输入是一个 Executor 的列表，输出是 `org.apache.spark.scheduler.TaskDescription` 的二维数组**。**`TaskDescription` 包含了 Task ID、Executor ID 和 Task 执行环境的依赖信息等** |
| **调用栈 6** | **就是将上个调用得到的 tasks 发送到 Executor**：<br>`executorData.executorActor ! LaunchTask(newSerializableBuffer(serializedTask))` |

> [!note] 两级调度（重要概念）
> **第一级：`SchedulableBuilder` 决定"哪个 TaskSet 先拿资源"**（FIFO / FAIR，Application 内多个 Job 间）；
> **第二级：`TaskSetManager` 决定"这个 TaskSet 里的每个 Task 去哪个 Executor"**（locality aware 就近原则）。
> **两级合起来才完成一次资源分配。**

##### 4.3.3 任务调度具体实现

**`SchedulableBuilder` 的创建（源码）**：

```scala
rootPool = new Pool("", schedulingMode, 0, 0)
schedulableBuilder = {
  schedulingMode match {
    case SchedulingMode.FIFO =>
      new FIFOSchedulableBuilder(rootPool)
    case SchedulingMode.FAIR =>
      new FairSchedulableBuilder(rootPool, conf)
  }
}
schedulableBuilder.buildPools()
```

| 调度方式 | `schedulableBuilder` 实现 |
|---|---|
| **FIFO** | **`org.apache.spark.scheduler.FIFOSchedulableBuilder`** |
| **FAIR** | **`org.apache.spark.scheduler.FairSchedulableBuilder`** |

**`Pool` 的结构（关键差异，必背）**：

- **`Pool` 包含了一组可以调度的实体。**
- **对于 FIFO 来说，`rootPool` 包含了一组 `TaskSetManager`**；
- **而对于 FAIR 来说，`rootPool` 包含了一组 `Pool`，这些 `Pool` 构成了一棵调度树，其中这棵树的叶子节点就是 `TaskSetManager`。**
- **`schedulableBuilder.buildPools()` 因调度方式而异**，**如果是 FIFO，它的实现是空的** —— 因为 **`rootPool` 并没有包含 `Pool`，而是直接包含 `TaskSetManager`：`submitTasks` 直接将 `TaskSetManager` 添加到 `rootPool` 即可**。

```
FIFO: rootPool ──> TaskSetManager ──> TaskSetManager ──> TaskSetManager   （扁平）

FAIR: rootPool ──> Pool ──> TaskSetManager     （树，叶子是 TaskSetManager）
              └──> Pool ──> TaskSetManager
```

**FIFO 调度的顺序规则（必背）**：

> **首先要保证 Job ID 较小的先被调度；如果是同一个 Job，那么 Stage ID 小的先被调度**（同一个 Job，可能多个 Stage 可以并行执行）。

```
TaskSchedulerImpl
    rootPool
       |----------------|                 Worker
       | TaskSetManager | <────────────> Executor
       |    TaskSet     |
       |----------------|
              ↑
       |----------------|
       | TaskSetManager |                 Worker
       |    TaskSet     | <────────────> Executor
       |----------------|
              ↑
             ....
```

**FAIR 调度的配置文件（有效示例，必背）**：

```xml
<?xml version="1.0"?>
<allocations>
  <pool name="FIFO_Pool">
    <schedulingMode>FIFO</schedulingMode>
    <weight>1</weight>
    <minShare>2</minShare>
  </pool>
  <pool name="FARI_POOL">
    <schedulingMode>FAIR</schedulingMode>
    <weight>3</weight>
    <minShare>4</minShare>
  </pool>
</allocations>
```

| 配置项 | 含义 |
|---|---|
| **`schedulingMode`** | 该 Pool 内部的调度方式（**Pool 内也可以是 FIFO 或 FAIR**） |
| **`weight`** | 权重（示例中 `FIFO_Pool=1`、`FARI_POOL=3`） |
| **`minShare`** | 最小份额（示例中 `FIFO_Pool=2`、`FARI_POOL=4`） |

> [!note] FAIR 的两轮排序
> **对于 FAIR，首先是挂到 `rootPool` 下面的 pool 先确定调度顺序，然后在每个 pool 内部使用相同的算法来确定 `TaskSetManager` 的调度顺序。**
> **确定了调度顺序，`TaskScheduler` 就可以按照这个顺序将 Task 发送到 Executor 进行执行了。**

> [!warning] 易错点：FAIR 是"两级"，FIFO 是"一级"
> FIFO 下 **`buildPools()` 是空实现**——**根本没有子 Pool 这层**。FAIR 才需要先排 Pool 再排 Pool 内的 `TaskSetManager`。

##### 4.3.4 Task 运算结果的处理

**① Driver 收到 Executor 的任务执行结果**

- **Task 在 Executor 执行完成时，会通过向 Driver 发送 `StatusUpdate` 的消息来通知 Driver 任务的状态更新为 `TaskState.FINISHED`。**
- **Driver 首先会将任务的状态更新通知 `TaskScheduler`，然后会在这个 Executor 上重新分配新的计算任务。**
- ⚠️ **一个 Task 的状态只有是 `TaskState.FINISHED` 才标记它成功执行；其余的状态包括 `TaskState.FAILED`、`TaskState.KILLED` 和 `TaskState.LOST` 都是执行失败。**

| Task 状态 | 判定 |
|---|---|
| **`TaskState.FINISHED`** | ✅ **成功** |
| **`TaskState.FAILED`** | ❌ 失败 |
| **`TaskState.KILLED`** | ❌ 失败 |
| **`TaskState.LOST`** | ❌ 失败 |

**② 结果回传的三种大小策略（★★★ 必背，数值是考点）**

**处理每次结果都是由一个 Daemon 线程池负责。Executor 在将结果回传到 Driver 时，会根据结果的大小使用不同的策略**：

| # | 结果大小 | 策略 |
|---|---|---|
| **1)** | **大于 1GB** | **直接丢弃这个结果** |
| **2)** | **"较大"的结果** | **将其以 `tid` 为 key 存入 `org.apache.spark.storage.BlockManager`** |
| **3)** | **不大** | **直接回传给 Driver** |

**"较大"的阈值如何判定？**

- **这里的回传是直接通过 AKKA 的消息传递机制**，因此**这个大小首先不能超过这个机制设置的消息的最大值**。
- **这个最大值是通过 `spark.akka.frameSize` 设置的，单位是 MByte，默认值是 `10MB`**。
- **其他的直接通过 AKKA 回传到 Driver。**

```properties
# spark-defaults.conf
spark.akka.frameSize  10      # 单位 MByte，默认值 10MB，AKKA 单条消息上限
```

> [!warning] 易错点：结果 >1GB 会**被直接丢弃**，不是报错
> 这是原书明确写的策略。**所以 `collect()` 一个超大数据集时，可能不是 OOM，而是结果被悄悄丢弃**。这也是**为什么生产上禁止对大 RDD 做 `collect()`** 的一个实现层面原因。

#### 4.4 Word Count 调度计算过程详解

**Word Count 的 RDD 依赖链（各 RDD 与依赖类型，必背）**：

```
HadoopRDD
   │ map (oneToOneDependency)
   ▼
MapPartitionsRDD            ← val files = spark.textFile("hdfs://...")
   │ flatMap (oneToOneDependency)
   ▼
MapPartitionsRDD            ← file.flatMap(line=>line.split(" "))
   │ map (oneToOneDependency)
   ▼
MapPartitionsRDD            ← .map(word=>(word, 1))
   │ reduceByKey (oneToOneDependency → 本地 combiner)
   ▼
MapPartitionsRDD
   │ ShuffleDependency(prev)     ← .reduceByKey(_ + _)
   ▼
ShuffledRDD
   │ oneToOneDependency
   ▼
MapPartitionsRDD            ← counts.saveAsTextFile("hdfs://...")
```

| 依赖类型 | 出现位置 |
|---|---|
| **`OneToOneDependency`** | `HadoopRDD → MapPartitionsRDD`（map）、三个 `MapPartitionsRDD` 之间（flatMap / map / reduceByKey 本地部分）、`ShuffledRDD → MapPartitionsRDD` |
| **`ShuffleDependency`** | **`reduceByKey` 处**：`List(new ShuffleDependency(..............)) ------------ ShuffledRDD` |

> [!note] 与第 3 章的互相印证
> 第 3 章说 `reduceByKey` 产生 3 个 RDD（map 端 combiner 的 `MapPartitionsRDD` → `ShuffledRDD` → reduce 端 `MapPartitionsRDD`）；**这里从依赖关系角度印证了同一结论**——**唯二的 `ShuffleDependency` 恰好出现在 `ShuffledRDD` 之前**，而它前面那个 `MapPartitionsRDD` 就是**本地 combiner**。

**执行落点**：**生成的 Task 会被发送到已经启动的 Executor 上，由 Executor 来完成计算任务的执行，执行过程的实现在 `org.apache.spark.executor.Executor.TaskRunner#run`。**

> [!info] 承上启下
> `Executor.TaskRunner#run` 正是**第 6 章 Executor 模块**的研究对象。

> [!question] 第 4 章（来源 A）自测
> 1. 任务调度模块最重要的 3 个类分别是什么？各自职责？
> 2. **DAGScheduler** 与 `TaskScheduler` 哪个跨部署方式通用？为什么？
> 3. **`reviveOffers` 是谁的方法？`TaskSchedulerImpl` 会在哪 4 种场景下调用它？**
> 4. Driver 在 client 模式与 cluster 模式下分别在哪？
> 5. 任务调度的 8 步逻辑图？**整个过程在哪一端运行？**
> 6. `count()` 从 `RDD#count` 到 `handleJobSubmitted` 的 6 步调用栈？
> 7. `JobWaiter` 如何判定 Job 成功？
> 8. **Job / Stage / Task 的通俗定义？**
> 9. **Stage 划分的递归过程**（以 A~G 的例子复述）？划分方向与执行方向分别是怎样的？
> 10. `finalStage` 是什么？本地模式运行的 4 个条件？
> 11. `submitMissingTasks` 如何判断哪些 Partition 需要计算？（ResultTask 与 ShuffleMapTask 的判据不同）
> 12. **Stage 与 TaskSet 的关系？**
> 13. `TaskScheduler` 与 `SchedulerBackend` 的分工？
> 14. `submitTasks` 的 6 个调用栈分别做什么？**两级调度**指什么？
> 15. FIFO 与 FAIR 的 `SchedulableBuilder` 实现？**`rootPool` 结构有何不同？`buildPools()` 在 FIFO 下为什么是空的？**
> 16. **FIFO 的调度顺序规则**（Job ID / Stage ID）？
> 17. FAIR 配置文件的 4 个配置项？**FAIR 的两轮排序**？
> 18. Task 的 4 种状态？哪些算成功？
> 19. **结果回传的三种大小策略？`spark.akka.frameSize` 默认值与单位？大于 1GB 会怎样？**
> 20. Word Count 的依赖链里，`ShuffleDependency` 出现在哪？为什么？

### 第 4 章 Spark 工作机制详解（来源 B）

> [!tip] 本章定位（来源 B）
> 讲**整体工作机制**，比来源 A 更宽：除了调度，还覆盖 **I/O（序列化/压缩/块管理）、通信（AKKA）、容错（Lineage/Checkpoint）、Shuffle** 五大块。
> 如果说**来源 A 是"看源码"，来源 B 是"看全局"**——两者互补，**不要互相替代**。

> [!warning] 原文编号说明
> 语料中 **4.1 节标题缺失**（直接进入 4.1.1），**4.3.3 与 4.3.3.1 编号嵌套**（4.3.3.1 是 4.3.3 的子节），**4.4 分布式通信列表缺 ④**（①②③⑤⑥）。此处**按原文编号保留**并如实标注。

#### 4.1.1 Spark 执行机制总览

**总览**：**Spark 应用提交后经历了一系列的转换，最后成为 Task 在每个节点上执行。**
**Spark 应用转换：RDD 的 Action 算子触发 Job 的提交，提交到 Spark 中的 Job 生成 RDD DAG，由 **DAGScheduler** 转化为 Stage DAG，每个 Stage 中产生相应的 Task 集合，`TaskScheduler` 将任务分发到 Executor 执行。每个任务对应相应的一个数据块，使用用户定义的函数处理数据块。**

**底层实现原理（5 条，必背）**：

| # | 要点 |
|---|---|
| **1** | **在 Spark 的底层实现中，通过 RDD 进行数据的管理**，**RDD 中有一组分布在不同节点的数据块**；当 Spark 的应用在对这个 RDD 进行操作时，**调度器将包含操作的任务分发到指定的机器上执行**，**在计算节点通过多线程的方式执行任务**。**一个操作执行完毕，RDD 便转换为另一个 RDD**，这样，用户的操作依次执行 |
| **2** | **Spark 为了系统的内存不至于快速用完，使用延迟执行的方式执行**，即**只有操作累计到 Action（行动），算子才会触发整个操作序列的执行**，**中间结果不会单独再重新分配内存，而是在同一个数据块上进行流水线操作** |
| **3** | **对 RDD 的块管理通过 `BlockManager` 完成**，**`BlockManager` 将数据抽象为数据块，在内存或者磁盘进行存储**，**如果数据不在本节点，则还可以通过远端节点复制到本机进行计算** |
| **4** | **在计算节点的执行器 Executor 中会创建线程池，这个执行器将需要执行的任务通过线程池并发执行** |
| **5** | **`TaskScheduler` 负责实际每个具体任务的物理调度，**DAGScheduler** 负责将作业拆分成不同阶段的具有依赖关系的多批任务，可以理解为 **DAGScheduler** 负责任务的逻辑调度** |

> [!note] 一句对仗记忆
> **DAGScheduler = 逻辑调度（切 Stage）；`TaskScheduler` = 物理调度（发 Task）。**

**提交并运行一个 Job 的基本流程（5 步，★★★ 必背）**：

##### ① 划分 Stage

- 当某个操作触发计算，**向 **DAGScheduler** 提交作业时，**DAGScheduler** 需要从 RDD 依赖链最末端的 RDD 出发，遍历整个 RDD 依赖链，划分 Stage 任务阶段，并决定各个 Stage 之间的依赖关系**。
- **Stage 的划分是以 `ShuffleDependency` 为依据的**，也就是说**当某个 RDD 的运算需要将数据进行 Shuffle 时，这个包含了 Shuffle 依赖关系的 RDD 将被用来作为输入信息，构建一个新的 Stage**。
- **由此为依据划分 Stage，可以确保有依赖关系的数据能够按照正确的顺序得到处理和运算。**

##### ② 生成 Job，提交 Stage

- 上一个步骤得到**一个或多个有依赖关系的 Stage**。
- **具体提交一个 Stage 时，首先判断该 Stage 所依赖的父 Stage 的结果是否可用**：
  - **如果所有父 Stage 的结果都可用，则提交该 Stage**；
  - **如果有任何一个父 Stage 的结果不可用，则迭代尝试提交父 Stage**。
- **所有迭代过程中由于所依赖 Stage 的结果不可用而没有提交成功的 Stage 都被放到 `waitingStages` 列表中等待将来被提交。**
- **`waitingStages` 什么时候会被重新提交？**
  - **当一个属于中间过程 Stage 的任务（这种类型的任务所对应的类为 `ShuffleMapTask`）完成以后，**DAGScheduler** 会检查对应的 Stage 的所有任务是否都完成了**；**如果是都完成了，则 **DAGScheduler** 将重新扫描一次 `waitingStages` 中的所有 Stage，检查它们是否还有任何依赖的 Stage 没有完成，如果没有就可以提交该 Stage**。
  - **此外每当完成一次 **DAGScheduler** 的事件循环以后，也会触发一次从等待和失败列表中扫描并提交就绪 Stage 的调用过程。**

##### ③ 任务集的提交

- **每个 Stage 的提交，最终是转换成一个 `TaskSet` 任务集的提交**，**DAGScheduler 通过 `TaskScheduler` 接口提交 `TaskSet`**。
- **这个 `TaskSet` 最终会触发 `TaskScheduler` 构建一个 `TaskSetManager` 的实例来管理这个 `TaskSet` 的生命周期**。
- **对于 **DAGScheduler** 来说提交 Stage 的工作到此就完成了。**
- **而 `TaskScheduler` 的具体实现则会在得到计算资源的时候，进一步通过 `TaskSetManager` 调度具体的 Task 到对应的 Executor 节点上进行运算。**

##### ④ 任务作业完成状态的监控

要保证相互依赖的 job/stage 能够得到顺利的调度执行，**DAGScheduler 就必然需要监控当前 Job / Stage 乃至 Task 的完成情况**。

- **这是通过对外（主要是对 `TaskScheduler`）暴露一系列的回调函数来实现的**。
- **对于 `TaskScheduler` 来说，这些回调函数主要包括任务的开始结束失败，任务集的失败**；**DAGScheduler 根据这些 Task 的生命周期信息进一步维护 Job 和 Stage 的状态信息**。
- **此外 `TaskScheduler` 还可以通过回调函数通知 **DAGScheduler** 具体的 Executor 的生命状态** —— **如果某一个 Executor 崩溃了，或者由于任何原因与 Driver 失去联系了，则对应的 Stage 的 `shuffleMapTask` 的输出结果也将被标志为不可用**，**这也将导致对应 Stage 状态的变更，进而影响相关 Job 的状态，再进一步可能触发对应 Stage 的重新提交来重新计算获取相关的数据**。

> [!warning] 易错点：Executor 挂掉 → **Shuffle 输出失效** → 父 Stage 重算
> 这是 Spark 里**最贵的失败**。因为 `ShuffleMapTask` 的输出**写在 Executor 本地磁盘**（1.3 节），**Executor 没了文件就没了**，只能**重跑整个父 Stage**。
> **这也解释了为什么生产上会开 External Shuffle Service**（把 shuffle 文件的服务与 Executor 生命周期解耦）。

##### ⑤ 任务结果的获取

**一个具体的任务在 Executor 中执行完毕以后，其结果需要以某种形式返回给 **DAGScheduler**，根据任务类型的不同，任务的结果的返回方式也不同。**

| 任务类型 | 返回给 **DAGScheduler** 的是什么 |
|---|---|
| **`ResultTask`**（FinalStage 对应的任务） | **运算结果本身** |
| **`ShuffleMapTask`** | **一个 `MapStatus` 对象** —— **`MapStatus` 对象管理了 `ShuffleMapTask` 的运算输出结果在 `BlockManager` 里的相关存储信息，而非结果本身**；**这些存储位置信息将作为下一个 Stage 的任务的获取输入数据的依据** |

**`ResultTask` 结果按大小的两类处理（★★★ 必背，数值考点）**：

| 结果大小 | 处理方式 |
|---|---|
| **足够小** | **直接放在 `DirectTaskResult` 对象内** |
| **超过特定尺寸（默认约 10MB）** | **在 Executor 端会将 `DirectTaskResult` 先序列化，再把序列化的结果作为一个 Block 存放在 `BlockManager` 里**，**而后将 `BlockManager` 返回的 `BlockID` 放在 `IndirectTaskResult` 对象中返回给 `TaskScheduler`**；**`TaskScheduler` 进而调用 `TaskResultGetter` 将 `IndirectTaskResult` 中的 `BlockID` 取出并通过 `BlockManager` 最终取得对应的 `DirectTaskResult`** |

> [!note] 封装的意义
> **当然从 **DAGScheduler** 的角度来说，这些过程对它来说是透明的，它所获得的都是任务的实际运算结果。**
> 即：**`DirectTaskResult` / `IndirectTaskResult` 的区别只存在传输层，调度层看到的是统一的"结果"。**

#### 4.1.2 Spark 应用的概念

**Spark 应用（Application）是用户提交的应用程序。执行模式有 Local、Standalone、YARN、Mesos。**
**根据 Spark Application 的 Driver Program 是否在集群中运行，Spark 应用的运行方式又可以分为 Cluster 模式和 Client 模式。**

**应用的基本组件（5 个，必背）**：

| 组件 | 定义 |
|---|---|
| **① Application** | **用户自定义的 Spark 程序**，用户提交后，**Spark 为 App 分配资源，将程序转换并执行** |
| **② Driver Program** | **运行 Application 的 `main()` 函数并创建 `SparkContext`** |
| **③ RDD Graph** | **RDD 是 Spark 的核心结构，可以通过一系列算子进行操作**（主要有 Transformation 和 Action 操作）。**当 RDD 遇到 Action 算子时，将之前的所有算子形成一个有向无环图（DAG），也就是图中的 RDD Graph**。再在 Spark 中**转化为 Job，提交到集群执行**。**一个 App 中可以包含多个 Job** |
| **④ Job** | **一个 RDD Graph 触发的作业，往往由 Spark Action 算子触发**，**在 `SparkContext` 中通过 `runJob` 方法向 Spark 提交 Job**。**每个 Job 会根据 RDD 的宽依赖关系被切分很多 Stage，每个 Stage 中包含一组相同的 Task，这一组 Task 也叫 `TaskSet`** |
| **⑤ Task** | **一个分区对应一个 Task，Task 执行 RDD 中对应 Stage 中包含的算子**。**Task 被封装好后放入 Executor 的线程池中执行** |

#### 4.1.3 应用提交与执行方式

**应用的提交包含以下两种方式**：

| 方式 | 说明 |
|---|---|
| **①** | **Driver 进程运行在客户端，对应用进行管理监控** |
| **②** | **主节点指定某个 Worker 节点启动 Driver，负责整个应用的监控** |

> [!note] Driver 的核心地位
> **Driver 进程是应用的主控进程，负责应用的解析、切分 Stage 并调度 Task 到 Executor 执行，包含 **DAGScheduler** 等重要对象。**

##### ① Driver 在客户端运行（Client 模式）

```
              ↑---------> Client(Driver) <------↑
              ↑                 ↓ 提交 App        ↑
   任务启动    ↑              Master                ↑ 任务启动和反馈
   和反馈      ↑                 |                  ↑
              ↑        ↓------------------↓        ↑
              ↑--- Worker              Worker ---↑
                   Executor            Executor
```

**作业执行流程（完整，必背）**：

1. **用户启动客户端，之后客户端运行用户程序，启动 Driver 进程。**
2. **在 Driver 中启动或实例化 **DAGScheduler** 等组件。**
3. **客户端的 Driver 向 Master 注册。**
4. **Worker 向 Master 注册，Master 命令 Worker 启动 Executor。**
5. **Worker 通过创建 `ExecutorRunner` 线程，在 `ExecutorRunner` 线程内部启动 `ExecutorBackend` 进程。**
6. **`ExecutorBackend` 启动后，向客户端 Driver 进程内的 `SchedulerBackend` 注册**，**这样 Driver 进程就能找到计算资源**。
7. **Driver 的 **DAGScheduler** 解析应用中的 RDD DAG 并生成相应的 Stage**，**每个 Stage 包含的 `TaskSet` 通过 `TaskScheduler` 分配给 Executor**。
8. **在 Executor 内部启动线程池并行化执行 Task。**

##### ② Driver 在 Worker 运行（Cluster 模式）

**如果 Driver 在 Worker 启动执行，需要通过 `org.apache.spark.deploy.Client` 类执行应用。**

```
                  Client(Driver)
                       ↓ 提交 App
                     Master
          ↓----------↓----------------↓
        Worker     Worker          Worker
        Driver     Executor        Executor
```

**应用执行流程（3 步，必背）**：

| 步骤 | 内容 |
|---|---|
| **1)** | **用户启动客户端，客户端提交应用程序给 Master** |
| **2)** | **Master 调度应用，针对每个应用分发给指定的一个 Worker 启动 Driver，即 `SchedulerBackend`。Worker 接收到 Master 命令后创建 `DriverRunner` 线程，在 `DriverRunner` 线程内创建 `SchedulerBackend` 进程。Driver 充当整个作业的主控进程。Master 会指定其他 Worker 启动 Executor，即 `ExecutorBackend` 进程，提供计算资源。流程和上面很相似，Worker 创建 `ExecutorRunner` 线程，`ExecutorRunner` 会启动 `ExecutorBackend` 进程** |
| **3)** | **`ExecutorBackend` 启动后，向 Driver 的 `SchedulerBackend` 注册，这样 Driver 获取了计算资源就可以调度和将任务分发到计算节点执行。`SchedulerBackend` 进程中包含 **DAGScheduler**，它会根据 RDD 的 DAG 切分 Stage，生成 `TaskSet`，并调度和分发 Task 到 Executor。对于每个 Stage 的 `TaskSet`，都会被存放到 `TaskScheduler` 中。`TaskScheduler` 将任务分发到 Executor，执行多线程并行任务** |

**两种模式对照（必背）**：

| 维度 | Client 模式 | Cluster 模式 |
|---|---|---|
| Driver 位置 | **客户端进程内** | **由 Master 指定的某个 Worker 上** |
| 启动 Driver 的线程/进程 | 客户端直接运行 | **`DriverRunner` 线程 → `SchedulerBackend` 进程** |
| 启动 Executor | **`ExecutorRunner` 线程 → `ExecutorBackend` 进程** | 同左 |
| 注册方向 | `ExecutorBackend` → Driver 的 `SchedulerBackend` | 同左 |
| 适用 | **交互式 / 调试**（能看到输出） | **生产提交**（客户端可断开） |

> [!warning] 易错点：Client 模式下 Driver 在客户端，客户端一断 Job 就挂
> 这也是**生产作业必须用 `--deploy-mode cluster`** 的原因（尤其 YARN）。

#### 4.2 Spark 调度与任务分配模块

**系统设计很重要的一环便是资源调度。设计者将资源进行不同粒度的抽象建模，然后将资源统一放入调度器，通过一定的算法进行调度，最终达到高吞吐量或者低访问延迟的目的。**
**Spark 有多种运行模式，如 Local 模式、Standalone 模式、YARN 模式、Mesos 模式。**

**Standalone 下的进程**：**集群启动之后，使用 `jps` 命令在主节点会看到 `Master` 进程，在从节点会看到 `Worker` 进程。**
**其中，`Master` 负责接收客户端提交的作业，管理 Worker。提供了 Web UI 呈现集群运行时状态信息，方便用户诊断性能问题。**

```bash
jps    # 主节点可见 Master；从节点可见 Worker
```

**调度的 4 个级别（必背）**：**Application 调度、Job 调度、Stage 的调度、Task 的调度与分发。**

##### 4.2.1 Spark 应用程序之间的调度

| 要点 | 说明 |
|---|---|
| **每个应用拥有对应的 `SparkContext`** | **`SparkContext` 维持整个应用的上下文信息，提供一些核心方法**，如 **`runJob` 可以提交 Job** |
| **Executor 隔离** | **通过主节点的分配获得独立的一组 Executor JVM 进程执行任务**。**Executor 空间内的不同应用之间是不共享的，一个 Executor 在一个时间段内只能分配给一个应用使用** |
| **资源共享** | **如果多用户需要共享集群资源，依据集群管理者的配置，用户可以通过不同的配置选项来分配管理资源** |
| **最简单的配置方式** | **静态配置资源分配规则** —— 例如**在不同的运行模式下，用户可以通过配置文件中进行集群调度的配置**，**配置每个应用可以使用的最大资源总量、调度的优先级**等 |

**三种模式下的调度配置（必背）**：

| 模式 | 配置方式 |
|---|---|
| **① Standalone** | **默认情况下，用户向以 Standalone 模式运行的 Spark 集群提交的应用使用 FIFO（先进先出）的顺序进行调度**。**每个应用会独占所有可用节点的资源** |
| **② Mesos** | **如果用户在 Mesos 上使用 Spark，并且想要静态地配置资源的分配策略，则可以通过配置参数 `spark.mesos.coarse` 为 `true`，将 Mesos 配置为粗粒度调度模式**。<br>**Mesos 中还可以配置动态共享 CPU core 的执行模式**：**用户只需要使用 `mesos://` URL 而不配置 `spark.mesos.coarse` 参数为 `true`，就能以这种方式执行使 Mesos 运行在细粒度调度模型下**。<br>**在这种模式下，每个 Spark 应用程序还是会拥有独立和固定的内存分配，但是当应用占用的一些机器上不再运行任务，机器处于空闲状态时，其他机器可以使用这些机器上空闲的 CPU core 来执行任务，相当于复用空闲的 CPU 提升了资源利用率**。<br>**这种模式在集群上再运行大量不活跃的应用情景下十分有用，如大量不同用户发起请求的场景** |
| **③ YARN** | **当 Spark 运行在 YARN 平台上时，用户可以在 YARN 的客户端通过配置 `--num-executors` 选项控制为这个应用分配多少个 Executor**，**然后通过配置 `--executor-memory` 及 `--executor-cores` 来控制应用被分到的每个 Executor 的内存大小和 Executor 所占用的 CPU 核数**。**这样便可以限制用户提交的应用不会过多地占用资源，让不同用户能够共享整个集群资源，提升 YARN 吞吐量** |

```bash
# YARN 模式典型提交（呼应第 5 章 spark-submit）
spark-submit \
  --master yarn \
  --num-executors 10 \
  --executor-memory 4g \
  --executor-cores 2 \
  ...
```

```properties
# Mesos 粗粒度模式
spark.mesos.coarse  true
```

> [!note] 粗粒度 vs 细粒度（Mesos）
> | | 粗粒度 | 细粒度 |
> |---|---|---|
> | 参数 | `spark.mesos.coarse=true` | 不配（用 `mesos://` URL） |
> | 内存 | 独立固定 | **独立固定** |
> | CPU core | 独立固定 | **空闲时可被别的应用复用** |
> | 好处 | 简单、启动快 | **提升利用率**，适合大量不活跃应用 |

##### 4.2.2 Spark 应用程序内 Job 的调度

| 要点 | 说明 |
|---|---|
| **并行** | **在 Spark 应用程序内部，用户通过不同线程提交的 Job 可以并行运行**。**这里所说的 Job 就是 Spark Action（如 `count`、`collect` 等）算子触发的整个 RDD DAG 为一个 Job**，**在实现上，算子中的本质是调用 `SparkContext` 中的 `runJob` 提交了 Job** |
| **线程安全** | **Spark 的调度器是完全线程安全的，并且支持一个应用处理多请求的用例（如多用户进行查询）** |

**FIFO 模式（默认）**：

- **在默认情况下，Spark 的调度器以 FIFO（先进先出）方式调度 Job 的执行。**
- **FIFO Pool 直接管理的是 `TaskSetManager`**，**每个 `TaskSetManager` 创建时都存储了其对应的 `StageID`**，**FIFO pool 最终根据 `StageID` 的顺序来调度 `TaskSetManager`**。
- **每个 Job 被切分为多个 Stage。第一个 Job 优先获取所有可用的资源，接下来第二个 Job 再获取剩余资源。以此类推。**
- **如果第一个 Job 并没有占用所有的资源，则第二个 Job 还可以继续获取剩余资源，这样多个 Job 可以并行运行。**
- **如果第一个 Job 很大，占用所有资源，则第二个 Job 就需要等待第一个任务执行完，释放空余资源，再申请和分配 Job。**

```
                              FIFO 模式
  TaskSetManager ──> TaskSetManager ──> TaskSetManager ──> TaskSetManager
        ↓                  ↓                  ↓                  ↓
        ────────────────────── TaskScheduler 轮询 ─────────────────────
                                    ↑
        ↑---------------↑-----------↑--------------↑
    Executor         Executor    Executor       Executor
                          ↑运行 task      ↑运行 task
                        Task              Task
```

**FIFO 的两层排序（必背，与来源 A 互相印证）**：

| 层 | 规则 |
|---|---|
| **第 1 层** | **先看优先级，`TaskSet` 的优先级是 `JobID`，因为先提交的 `JobID` 小，所以就会被更优先地调度** —— **这里相当于进行了两层排序，先看是否是同一个 Job 的 Taskset，不同 Job 之间的 TaskSet 先排序** |
| **第 2 层** | **最后执行的 `stageId` 最小为 0，最先应该执行的 `stageId` 最大。但是这里的调度机制是优先调度 `stageId` 小的** |

> [!warning] 易错点：为什么"stageId 小的先调度"不会导致执行顺序错乱？
> 原文解释得很清楚：**在 **DAGScheduler** 中控制 Stage 是否被提交到队列中，如果还有父母 Stage 未执行完，则该 Stage 的 Taskset 不会提交到调度池中** —— **这就保证了虽然最先做的 stage 的 id 大，但是排序完，由于后面的还没提交到调度池中，所以会先执行**。
> **结论：stage 的 `TaskSet` 调度逻辑主要在 **DAGScheduler** 中，而 Job 调度由 FIFO 或 FAIR 算法调度。**
> 即：**"排序"保证谁优先，"是否入池"保证顺序正确**——**两个机制配合才成立**。

**FAIR 模式**：

- **在 FAIR 共享模式调度下，Spark 在多 Job 之间以轮询（round robin）方式为任务分配资源，所有的任务拥有大致相当的优先级来共享集群的资源。**
- **这就意味着当一个长任务正在执行时，短任务仍可以分配到资源，提交并执行，并且获得不错的响应时间。这样就不用像以前一样需要等待长任务执行完才可以。**
- **这种调度模式很适合多用户的场景。**
- **FAIR 调度器同样支持将 Job 分组加入调度池中调度，用户可以同时针对不同优先级对每个调度池配置不同的调度权重。这种方式允许更重要的 Job 配置在高优先级池中优先调度。**

> [!info] 对比记忆（FIFO vs FAIR）
> | | FIFO | FAIR |
> |---|---|---|
> | 分配方式 | **先到先得，独占** | **轮询（round robin），共享** |
> | 长任务影响 | 短任务**必须等**长任务 | **短任务仍可获资源**，响应好 |
> | 调度池 | 无（`rootPool` 直接含 `TaskSetManager`） | **有调度树（Pool → TaskSetManager）**，可按权重/优先级分组 |
> | 适用 | 单用户批处理 | **多用户共享** |

##### 4.2.3 Stage 和 TaskSetManager 调度方式

**① Stage 的生成**：

- **Stage 的调度是由 **DAGScheduler** 完成的。由 RDD 的有向无环图 DAG 切分出了 Stage 的有向无环图 DAG。**
- **Stage 的 DAG 通过最后执行的 Stage 为根进行广度优先遍历**，**如果提交的 Stage 仍有未完成的父母 Stage，则 Stage 需要等待其父 Stage 执行完才能执行**。
- **同时 **DAGScheduler** 中还维持了几个重要的 Key-Value 集合结构，用来记录 Stage 的状态，这样能够避免过早执行和重复提交 Stage。**
- **在 `TaskScheduler` 中将每个 Stage 中对应的任务进行提交分和调度。**

> [!note] 数量关系（必背）
> **注意：一个应用对应一个 `TaskScheduler`，也就是这个应用中所有 Action 触发的 Job 中的 `TaskSetManager` 都是由这个 `TaskScheduler` 调度的。**
> 即：**App : TaskScheduler = 1 : 1**，但 **TaskScheduler : TaskSetManager = 1 : N**。

**② `TaskSetManager` 的调度**：

**每个 Stage 对应的一个 `TaskSetManager` 通过 Stage 回溯到最源头缺失的 Stage 提交到调度池 pool 中。在调度池中，这些 `TaskSetManager` 又会根据 Job ID 排序**：

| 排序规则 | 说明 |
|---|---|
| **规则 1** | **先提交的 Job 的 `TaskSetManager` 优先调度** |
| **规则 2** | **然后一个 Job 内的 `TaskSetManager` ID 小的先调度** |
| **规则 3** | **并且如果有未执行完的父母 Stage 的 `TaskSetManager`，则是不会提交到调度池中** |

#### 4.3 Spark I/O 机制

##### 4.3.1 序列化

- **序列化是将对象转换为字节流**，本质上可以理解为**将链表存储的非连续空间的数据存储转化为连续空间存储的数组中**。**这样就可以将数据进行流式传输或者块存储。相反，反序列化就是将字节流转化为对象。**
- **Spark 通过几种方式实现进程通信，包括 Actor 的消息模式、Java NIO 和 netty 的 OIO。**
- **序列化与反序列化的速度、序列化后的数据大小等都影响数据传输的速度，以致影响集群的计算效率。**
- **Spark 可以使用 Java 的序列化库，也可以使用 Kryo 序列化库。**

| 序列化库 | 特点 |
|---|---|
| **Java 序列化** | Spark **默认**（兼容性好，但慢、体积大） |
| **Kryo** | **具有紧凑、快速、轻量的优点**，**允许自定义序列化方法，且扩展性很好** |

> [!tip] 性能建议
> **生产作业一般建议切到 Kryo 并提前注册类**：`spark.serializer=org.apache.spark.serializer.KryoSerializer`。**Shuffle 和 RDD 缓存都会走序列化，切换后通常能显著降低 GC 与网络开销。**

##### 4.3.2 压缩

**适用条件**：**当大片连续区域进行数据存储并且存储区域中数据重复性高的状况下，数据适合进行压缩**。**数组或者对象序列化后的数据块可以考虑压缩。使数据紧缩，减少空间开销。**

**Spark 的压缩算法（2 种，必背）**：

| 算法 | Codec 类 | 特点 |
|---|---|---|
| **LZF** | **`org.apache.spark.io.LZFCompressionCodec`** | **提供了更高的压缩比** |
| **Snappy** | **`org.apache.spark.io.SnappyCompressionCodec`** | **提供了更高的压缩速度** |

- **底层分别采用了两个第三方库实现，同时可以自定义其他压缩库对 Spark 进行扩展。**
- **Snappy 通常在达到相当压缩的情况下，要比同类的 LZO、LZF、FastLZ 和 QuickLZ 等快速的压缩算法快。**

**两种配置方式**：

```bash
# ① 在 spark-env.sh 文件中配置
export SPARK_JAVA_OPTS="-Dspark.broadcast.compress"
```

```scala
// ② 在应用程序中配置（sc 是 SparkContext 对象，conf 是 SparkConf 对象）
val conf = sc.getConf
```

**小结**：**在分布式计算中，序列化和压缩是两个重要的手段。Spark 通过序列化将链式分布的数据转化为连续分布的数据，这样就能够进行分布式的进程间数据通信，或者在内存进行数据压缩等操作，提升 Spark 的应用性能。通过压缩，能够减少数据的内存占用，以及 IO 和网络数据传输开销。**

##### 4.3.3 Spark 块管理

| 维度 | 说明 |
|---|---|
| **逻辑视图** | **RDD 在逻辑上是按照 Partition 分块的，可以将 RDD 看成是一个分区作为数据项的分布式数组。这也是 Spark 在极力做到的一点：让编写分布式程序像编写单机程序一样简单** |
| **物理视图** | **物理上存储 RDD 是以 Block 为单位的，一个 Partition 对应一个 Block，用 Partition 的 ID 通过元数据的映射到物理上的 Block**，而**这个物理上的 Block 可以存储在内存，也可以存储在某个节点的 Spark 的硬盘临时目录** |

**整体的 I/O 管理分为两个层次**：

| 层次 | 说明 |
|---|---|
| **1）通信层** | **I/O 模块也是采用 Master-Slave 结构来实现通信层的架构，Master 和 Slave 之间传输控制信息、状态信息** |
| **2）存储层** | **Spark 的块数据需要存储到内存或者磁盘，有可能还需传输到远端机器，这些是由存储层完成的** |

##### 4.3.3.1 Spark 存储（Store）模块简介

**三个维度理解整个存储系统**：

| 维度 | 类 | 职责 |
|---|---|---|
| **① 管理和接口** | **`BlockManager`** | **当其他模块要和 storage 模块进行交互时，storage 模块提供了统一的操作类 `BlockManager`，外部类与 storage 模块打交道都需要调用 `BlockManager` 相应接口来实现** |
| **② 通信层** | **`BlockManagerMasterActor`** | **从主节点创建**，**从节点通过这个 Actor 的引用向主节点传递消息和状态** |
| | **`BlockManagerSlaveActor`** | **在从节点创建**，**主节点通过这个 Actor 的引用向从节点传递命令，控制从节点的块读写** |
| | **`BlockManagerMaster`** | **对 Actor 通信进行管理** |
| **③ 数据读写层** | **`DiskStore`** | **提供 Block 在磁盘上以文件形式读写的功能** |
| | **`MemoryStore`** | **提供 Block 在内存中的 Block 读写功能** |
| | **`ConnectionManager`** | **提供本地机器和远端节点进行网络传输 Block 的功能** |
| | **`BlockManagerWorker`** | **对远端数据的异步传输进行管理** |

**BlockManager 的通信**：

- **主节点和从节点之间通过 Actor 传送消息来传递命令和状态。整体的数据存储通信仍相当于 Master-Slave 模型，节点之间传递消息和状态，Master 节点负责总体控制，Slave 节点接收命令、汇报状态。**
- **`BlockManager` 的创建对于 Master 和 Slave 来说有所不同**：

| 端 | 持有的引用 |
|---|---|
| **`<1>` Master 端** | **`BlockManagerMaster` 对象拥有 `BlockManagerMasterActor` 的 actor 引用以及所有 `BlockManagerSlaveActor` 的 ref 引用** |
| **`<2>` Slave 端** | **对于 Slave，`BlockManagerMaster` 对象拥有 `BlockManagerMasterActor` 对象的 ref 的引用和自身 `BlockManagerSlaveActor` 的 actor 的引用** |

- **`BlockManagerMasterActor` 在 ref 和 Actor 之间通信，`BlockManagerSlaveActor` 在 ref 和 Actor 之间通信。`BlockManager` 在内部封装 `BlockManagerMaster`，并通过 `BlockManagerMaster` 进行通信。**
- **Spark 在各节点创建各自的 `BlockManager`，通过 `BlockManager` 对 storage 模块进行操作。**
- **`BlockManager` 对象在 `SparkEnv` 中创建，`SparkEnv` 相当于线程的上下文变量，在 `SparkEnv` 中也会创建很多的管理组件。**

**读写流程**：

**① 数据写入（5 步）**：

```
RDD
  ↓
CacheManager  ─────> BlockManagerMaster（Master Node）↑ ⑤ 汇报存储状态
  ↓                        ↑
  └─> BlockManager ────────┘
        ↓ ④ 按存储级别写入
   ┌────┴────────────────────┐
MemoryStore              DiskStore          BlockManagerWorker
（本地内存）            （本地磁盘）              ↓
                                          ConnectionManager
```

| 步骤 | 内容 |
|---|---|
| **1)** | **RDD 调用 `compute()` 方法进行指定分区的写入** |
| **2)** | **`CacheManager` 中调用 `BlockManager` 判断数据是否已经写入，如果未写则写入** |
| **3)** | **`BlockManager` 中数据与其他节点同步** |
| **4)** | **`BlockManager` 根据存储级别写入指定的存储层** |
| **5)** | **`BlockManager` 向主节点汇报存储状态** |

**② 数据读取**：

- **在 RDD 类中，通过 `compute` 方法调用 `iterator` 读写某个分区（Partition），作为数据读取的入口。分区是逻辑概念，在物理上是一个数据块（block）。**
- **a. 本地读取**：**在本地同步读取数据块，首先看能否在内存读取数据块，如果不能读取，则看能否从 Tachyon 读取数据块，如果仍不能读取，则看能否从磁盘读取数据块。**
- **b. 远程读取**：**在 `BlockManagerWorker` 中调用 `syncGetBlock` 获取远端数据块，这里使用了 Future 模型。**

**③ 数据块读写管理（3 条规则）**：

| # | 规则 |
|---|---|
| **①** | **数据块的读写，如果在本地内存存在所需数据块，则先从本地内存读取，如果不存在，则看本地的磁盘是否有数据，如果仍不存在，再看网络中其他节点上是否有数据** |
| **②** | **进行块读写是线程间同步的，确保只有一个线程写入数据块** |
| **③** | **在 `DiskStore` 中，一个 Block 对应一个文件。在 `diskManager` 中，存储 `blockId` 和一个文件路径映射。数据块的读写入相当于读写文件流** |

> [!info] 承上启下
> 本节是**第 8 章 **Storage** 模块详解的缩略版**：**第 8 章会展开 `MemoryStore` 的淘汰算法、`DiskStore` 的目录结构、`BlockManager` 的完整方法**。这里先看整体。

#### 4.4 Spark 通信模块

**分布式通信的几种方式（原文列表缺 ④，如实标注）**：

| # | 方式 | 说明 |
|---|---|---|
| ① | **RPC** | **RPC 是远程过程调用协议，基于 C/S 模型调用** |
| ② | **RMI** | **可以把 RMI 看做是用 Java 语言实现了 RPC 协议**；**RPC 不支持对象通信，RMI 支持对象传输，这也是 RMI 相比于 RPC 的优越之处** |
| ③ | **JMS** | — |
| ⑤ | **EJB** | **JAVAEE 标准** |
| ⑥ | **Web Service** | — |

##### 4.4.1 通信框架 AKKA

**Spark 在模块间通信使用的是 AKKA 框架。AKKA 基于 Scala 开发，用于编写 Actor 应用。**

**Actor 模型**：

- **Actor 模型在并发编程中是比较常见的一种模型。Actors 是一些包含状态和行为的对象。**
- **它们通过显式传递消息来进行通信，这些消息会被发送到它们的收件箱中（消息队列）。**
- **从某种意义上来说，Actor 是面向对象编程中最严格的实现形式。它们之间可以通过消息来通信。**
- **一个 Actor 收到其他 Actor 的信息后，可以根据需要做出各种响应。**
- **Actor 建立一个消息队列，每次收到消息后，放入队列，而它每次也从队列中取出消息体来处理。通常情况下，这个过程是循环的。让 Actor 可以时刻接收处理发送来的消息。**

**AKKA Actor 树形结构**：

```
                    Actor
                      | 创建&监督
                      |--- Actor
                      |     |- Actor
                      |     |- Actor 创建&监督
                      |     |- Actor
                      |
                      |---- Actor ---------|
                              |            |
                              |- Actor     |
                              |- Actor <---| 创建&监督
                              |- Actor     |
                              |- Actor     |
```

- **Actors 以树形结构组织起来。一个 Actor 可能会把自己的任务划分成更多更小的、利于管理的子任务。为了达到这个目的，它会开启自己的子 Actor，并负责监督这些子 Actor。**
- **每一个 Actor 都会有一个监督者，即创建这些 Actor 的 Actor。**

> [!warning] 资源提示（必背）
> **注意：一个 `ActorSystem` 是一个重量级的结构。它会分配 N 个线程。所以对于每一个应用来说，仅创建一个 `ActorSystem` 即可。**

**AKKA 的优势和特性（数值必背）**：

| # | 特性 | 数值 / 说明 |
|---|---|---|
| **1)** | **并行和分布式** | **AKKA 在设计时采用了异步通信和分布式架构** |
| **2)** | **可靠性** | **在本地/远程都有监控和恢复机制** |
| **3)** | **高性能** | **在单机环境中每秒可发送 `50000000` 个消息**；**`1GB` 内存中可创建和保持 `2500000` 个 Actor 对象** |
| **4)** | **去中心** | **区别于 Master-Slave 模式，采取无中心节点的架构** |
| **5)** | **可扩展性** | **可以在分布式环境下进行 Scale out，线性扩充计算能力** |

> [!note] Spark 对 AKKA 的用法（重要）
> **Spark 中并没有充分挖掘 AKKA 强大的并行计算能力，而是将其作为分布式系统中的 RPC 框架。很多组件封装为 Actor，进行控制和状态通信。**
> **Spark 中的 `Client`、`Master` 和 `Worker` 都是一个 Actor。**
> ⚠️ 注：这是 **Spark 1.x** 的状态；**Spark 2.x 起已移除 AKKA，改用基于 Netty 的 RPC**。此处按原文记录。

##### 4.4.2 Client、Master 和 Worker 间的通信

**Standalone 模式下的角色**：

| 角色 | 职责 |
|---|---|
| **`Client`** | **提交作业** |
| **`Master`** | **接收作业，启动 Driver 和 Executor，管理 Worker** |
| **`Worker`** | **管理节点资源，启动 Driver 和 Executor** |

**模块间的主要消息传递（必背表）**：

| 方向 | 消息 | 含义 |
|---|---|---|
| **Client → Master** | **`RegisterApplication`** | **注册应用** |
| **Master → Client** | **`RegisteredApplication`** | **注册应用后，回复给 Client** |
| | **`ExecutorAdded`** | **通知 Client，Worker 已经启动了 Executor**（**当向 Worker 发送 `LaunchExecutor` 时，通知 Client Actor**） |
| | **`ExecutorUpdated`** | **通知 Client，Executor 状态已更新** |
| **Master → Worker** | **`LaunchExecutor`** | **启动 Executor** |
| | **`RegisteredWorker`** | **Worker 注册的回复** |
| | **`RegisterWorkerFailed`** | **注册 Worker 失败的回复** |
| | **`KillExecutor`** | **停止 Executor 进程** |
| **Worker → Master** | **`RegisterWorker` / `HeartBeat` / `ExecutorStateChanged`** | Worker 注册、心跳、Executor 状态变更汇报 |

```
        --------RegisterApplication--->      ------LaunchedExecutor---------------------------->
Client                                    Master                                            Worker
       <--RegisteredApplication------      <---- RegisteredWorker / RegisterWorkerFailed / KillExecutor
           ExecutorAdded
           ExecutorUpdated                       RegisterWorker HeartBeat ExecutorStateChanged <----
```

> [!note] 与第 5 章的关系
> 这些消息正是**第 5 章 Deploy 模块**中 `Master` / `Worker` 之间 Actor 通信的内容。**第 5 章会把 `LaunchExecutor`、`RegisterWorker` 等的完整时序展开。**

#### 4.5 容错机制

**总论（与第 3 章 3.1 一致，此处为机制章的重述）**：
**在众多特性中，最难实现的是容错性。一般来说，分布式数据集的容错性有两种方式：数据检查点和记录数据的更新。面向大规模数据分析，数据检查点操作成本很高，需要通过数据中心的网络连接在机器之间复制庞大的数据集，而网络带宽往往比内存带宽低得多，同时还需要消耗更多的存储资源。因此，Spark 选择记录更新的方式。但是，如果更新粒度太细太多，那么记录更新成本也不低。因此，RDD 只支持粗粒度转换，即在大量记录上执行的单个操作。将创建 RDD 的一系列 Lineage（即血统）记录下来，以便恢复丢失的分区。**

> [!note] 一个重要类比（必背）
> **Lineage 本质上很类似于数据库中的重做日志（Redo Log），只不过这个重做日志粒度很大，是对全局数据做同样的重做进而恢复数据。**

##### 4.5.1 Lineage 机制

**示例（3 个算子的血统关系）**：

```
lines
  ↓ filter(_.startsWith("Error"))
errors
  ↓ filter(_.contains("HDFS"))
HDFS errors
  ↓ map(_.split('\t')(3))
time fields
```

- **在 `lines` RDD 上执行 `filter` 操作，得到 `errors`，然后 `filter`、`map` 后得到新的 RDD。**
- **Spark 调度器以流水线的方式执行后三个转换，向拥有 `errors` 分区缓存的节点发送一组任务。**
- **此外，如果某个 `errors` 分区丢失，则 Spark 只在相应的 `lines` 分区上执行 `filter` 操作来重建该 `errors` 分区。**

**Lineage 简介**：

- **相比其他系统的细颗粒度的内存数据更新级别的备份或者 LOG 机制，RDD 的 Lineage 记录的是粗颗粒度的特定数据 Transformation 操作（如 `filter`、`map`、`join` 等）行为。**
- **当这个 RDD 的部分分区数据丢失时，它可以通过 Lineage 获取足够的信息来重新运算和恢复丢失的数据分区。**
- **因为这种粗颗粒的数据模型，限制了 Spark 的运用场合，所以 Spark 并不适用于所有高性能要求的场景，但同时相比细颗粒度的数据模型，也带来了性能的提升。**

**两种依赖（本节的措辞）**：

| 依赖 | 定义 |
|---|---|
| **Narrow Dependencies** | **父 RDD 的每一个分区最多被一个子 RDD 的分区所用**，表现为**一个父 RDD 的分区对应于一个子 RDD 的分区**或**多个父 RDD 的分区对应于一个子 RDD 的分区**，也就是说**一个父 RDD 的一个分区不可能对应一个子 RDD 的多个分区** |
| **Shuffle Dependencies** | **存在一个父 RDD 的一个分区对应一个子 RDD 的多个分区**。⚠️ **如果对应多个，则当容错重算分区时，因为父分区数据只有一部分是需要重算子分区的，其余数据重算就造成了冗余计算** |

**`Narrow Dependency` 和 `Shuffle Dependency` 的概念主要用在两个地方（必背）**：

| # | 用途 |
|---|---|
| **1** | **容错中相当于 Redo 日志的功能** |
| **2** | **在调度中构建 DAG 作为不同 Stage 的划分点** |

**容错原理（开销分析，★★★ 必背）**：

- **在容错机制中，如果一个节点死机了，而且运算 Narrow Dependency，则只要把丢失的父 RDD 分区重算即可，不依赖于其他节点。**
- **而 Shuffle Dependency 需要父 RDD 的所有分区都存在，重算就很昂贵了。**

> **可以这样理解开销的经济与否：**
> **在 Narrow Dependency 中，在子 RDD 的分区丢失、重算父 RDD 分区时，父 RDD 相应分区的所有数据都是子 RDD 分区的数据，并不存在冗余计算。**
> **在 Shuffle Dependency 情况下，丢失一个子 RDD 分区重算的每个父 RDD 的每个分区的所有数据并不是都给丢失的子 RDD 分区用的，会有一部分数据相当于对应的是未丢失的子 RDD 分区中需要的数据，这样就会产生冗余计算开销，这也是 `ShuffleDependency` 开销更大的原因。**

> [!note] 一句话总结
> **窄依赖重算 = 零冗余；宽依赖重算 = 大量冗余（因为一个父分区的数据被多个子分区瓜分，只为一个子分区重算整个父分区，其余部分是白算的）。**
> 这就是**"宽依赖是 Stage 分界线"和"宽依赖上做 checkpoint 收益更大"**两个结论的共同根源。

##### 4.5.2 Checkpoint 机制

**通过上述分析可以看出，在以下两种情况下，RDD 需要加检查点（必背）**：

| # | 情况 |
|---|---|
| **1)** | **DAG 中的 Lineage 过长，如果重算，则开销太大（如在 PageRank 中）** |
| **2)** | **在 Shuffle Dependency 上做 Checkpoint（检查点）获得的收益更大** |

**Checkpoint 与 Lineage 的关系**：

- **由于 RDD 是只读的，所以 Spark 的 RDD 计算中一致性不是主要关心的内容。**
- **在 RDD 计算中，通过检查点机制进行容错，传统做检查点有两种方式：通过冗余数据和日志记录更新操作。**
- **在 RDD 中的 `doCheckPoint` 方法相当于通过冗余数据来缓存数据，而之前介绍的血统就是通过相当粗粒度的记录更新操作来实现容错的。**
- ⚠️ **做检查点的 RDD 最好是在内存中已经缓存的 RDD，否则保存这个 RDD 在持久化的文件中需要重新计算，产生 I/O 开销。**

**本质与目的**：

> **检查点（本质是通过将 RDD 写入 Disk 做检查点）是为了通过 lineage 做容错的辅助，lineage 过长会造成容错成本过高，这样就不如在中间阶段做检查点容错，如果之后有节点出现问题而丢失分区，从做检查点的 RDD 开始重做 Lineage，就会减少开销。**

> [!note] "辅助"这个定位很关键
> **Spark 的容错主体仍是 Lineage，Checkpoint 是"给 Lineage 截个断点"的辅助手段。** 不要说成"Spark 用 checkpoint 做容错"。

#### 4.6 Shuffle 机制

**Shuffle 的本义**：**把一组有一定规则的数据打散重新组合转换成一组无规则随机数据分区。**
**Spark 中的 Shuffle 更像是洗牌的逆过程，把一组无规则的数据尽量转换成一组具有一定规则的数据。**

**为什么 Spark 计算模型需要 Shuffle 过程？（3 层理解）**

| 层 | 说明 |
|---|---|
| **① 物理约束** | **Spark 计算模型是在分布式的环境下计算的，这就不可能在单进程空间中容纳所有的计算数据来进行计算**，**这样数据就按照 Key 进行分区，分配成一块一块的小分区，打散分布在集群的各个进程的内存空间中**，**并不是所有计算算子都满足于按照一种方式分区进行计算**。例如，**当需要对数据进行排序存储时，就有了重新按照一定的规则对数据重新分区的必要**，**Shuffle 就是包裹在各种需要重分区的算子之下的一个对数据进行重新组合的过程** |
| **② 逻辑理解** | **由于重新分区需要知道分区规则，而分区规则按照数据的 Key 通过映射函数（Hash 或者 Range 等）进行划分**，**由数据确定出 Key 的过程就是 Map 过程**，**同时 Map 过程也可以做数据处理**，**Shuffle 将数据进行收集分配到指定 Reduce 分区**，**Reduce 阶段根据函数对相应的分区做 Reduce 所需的函数处理** |
| **③ 物理实现** | **从物理实现上看 Spark 的 Shuffle 分为两个阶段：Shuffle Write 和 Shuffle Fetch 阶段（Shuffle Fetch 中包含聚集 Aggregate）** |

```
Stage2                                          Stage3
Pipe Line 算子执行（Filter、Map 等）              Pipe Line 算子执行（Filter、Map 等）
Shuffle Write 阶段                               Shuffle Write 阶段
----------↓-----------------------------------------------↓-----------
          ↓                                               ↓
Shuffle   ↓-----------> Shuffle Read 阶段 <----------------↓
-----------------------------------------------------------------------
                        Pipe Line 算子执行（Filter、Map 等）    Stage1
-----------------------------------------------------------------------
                        Shuffle Write 阶段
Shuffle                     ↓
                            ↓
                        Shuffle Read 阶段
-----------------------------------------------------------------------
                        Pipe Line 算子执行（Filter、Map 等）    Stage2
                        Shuffle Write 阶段
```

**完整一轮 Shuffle（原文示例，必背）**：

> **整个 Job 分为 Stage0~Stage3，4 个 Stage。**
> **首先从最上端的 Stage2、Stage3 执行，每个 Stage 对每个分区执行变换（transformation）的流水线式的函数操作，执行到每个 Stage 最后阶段进行 Shuffle Write，将数据重新根据下一个 Stage 分区数分成相应的 Bucket，并将 Bucket 最后写入磁盘。这个过程就是 Shuffle Write 阶段。**
> **执行完 Stage2、Stage3 之后，Stage1 去存储有 Shuffle 数据节点的磁盘 Fetch 需要的数据，将数据 Fetch 到本地后进行用户定义的聚集函数操作。这个阶段叫 Shuffle Fetch，Shuffle Fetch 包含聚集阶段。**
> **这样一轮一轮的 Stage 之间就完成了 Shuffle 操作。**

**Shuffle Write**：

- **由于 Spark 的每个 Stage 中是通过执行任务来进行运算的，而 Spark 中只分为两种任务，`ShuffleMapTask` 和 `ResultTask`。**
- **其中 `ResultTask` 就是最底层的 Stage，也是整个任务执行的最后阶段将数据输出到 Spark 执行空间 Stage。**
- **除了这个阶段执行 `ResultTask`，其余阶段都执行 `ShuffleMapTask`。**

**Shuffle Fetch**：

- **Shuffle write 阶段写到各个节点的数据，Reducer 端的节点通过拉取数据进而获取需要的数据，在 Spark 中这个叫 Fetch。这就需要 Shuffle Fetcher 将所需的数据拉过来。**
- **这里的 fetch 包括本地和远端，因为 shuffle 数据有可能一部分存储在本地。**
- **Spark 使用两套框架实现 Shuffle Fetcher**：
  - **NIO：通过 Socket 连接去 fetch 数据**；
  - **OIO：通过 Netty 去 Fetch 数据。**

```
┌──────────────────────────────┐        ┌──────────────────────────────────────┐
│ Hadoop RDD  MapPartitionsRDD │        │ Shuffled RDD  MapPartitionsRDD  HDFS │
│  B ──────> P ────────────────┼─Shuffle┼──> P ────────> P ────────> P         │
│  B ──────> P ────────────────┼─Fetch ─┼──> P ────────> P ────────> P         │
│  B ──────> P ────────────────┼────────┼──> P ────────> P ────────> P         │
│         Stage1               │        │              Stage0                  │
└──────────────────────────────┘        └──────────────────────────────────────┘
                                             ↓ Aggregate
                              (K1,V1)   K1-->f(V1)         K1---->f(value)
                              (K2,V2)-->K2-->f(V2,V3)----->K2---->f(value)
                              (K2,V3)   Kn-->f(Vn)         Kn---->f(value)
                              (Kn,Vn)
                           ShuffledRDD   AppendOnlyMap     MapPartitionsRDD
                            Partition K                     Partition X
```

> [!warning] 易错点：Fetch 与 Aggregate 是**同时进行**的
> 原文明确：**Shuffle Fetch 和聚集 Aggregate 的操作过程是边 Fetch 数据边处理，而不是一次性 Fetch 完再处理。**
> **Shuffle Fetch 得到一条 Key-Value 对，直接将其放进 `AppendOnlyMap` 中。如果该 HashMap 已经存在相应的 Key，那么直接处理用户自定义聚集函数，合并聚集数据。**
> 这是**流式聚合**，不是"先全拉下来再排序聚合"。

**Shuffle Aggregator**：

**① 与 Hadoop MapReduce 的区别**：

- **Hadoop MapReduce 的 Shuffle 过程中，Shuffle Fetch 过来的数据会进行归并排序（merge sort），使得相同 Key 下的不同 Value 按序归并到一起供 Reducer 使用。**
- **但是 Spark 认为并不是所有的情况下 Aggregator 都需要排序，强制的排序只会增加不必要的开销。**

**② Spark 的两种聚集方式**：

| 方式 | 实现 |
|---|---|
| **不需要外排的聚集** | **在内存中的 `AppendOnlyMap` 中对数据进行聚集** |
| **需要外排的聚集** | **先在内存做聚集，当内存数据达到阈值时，将数据排序后写入磁盘**；**由于磁盘的每部分数据只是整体的部分数据，最后再将磁盘数据全部进行合并和聚集** |

**实现上，分别采用了不同自定义容器收集聚集。`Aggregator` 采用封装好的数据容器存储 Key-Value，本质上是一个哈希表来存储。**

**③ `AppendOnlyMap`（不需要外排的聚集）**：

- **容器本质上可以理解为一个 HashMap。**
- **当要增加数据时，首先对关键字进行哈希运算查找存放位置，如果存放位置已经被占用，则通过探测方法来找下一个空闲位置。**（图中如果插入 `Key1-Value3`，则**冲突两次，需要再哈希两次**，找到新位置插入数据。）

```
追加数据 ↓
       ↓
Key1 | value1 | ... | Key1 | Value2 | ....
 ↓                ↑
 ↓----------------↑
```

- **当进行迭代 `AppendOnlyMap` 中的元素时，从前到后扫描输出。**
- ⚠️ **如果 Array 的利用率达到 `70%`，就扩张一倍，并对所有 Key 进行再哈希后，重新排列每个 Key 的位置。**

> [!note] 数值必背：`AppendOnlyMap` 扩容阈值 = **70%**
> 达到 70% 利用率 → **容量翻倍 + 全量 rehash**。这是 Spark 内存聚合的核心数据结构参数。

> [!info] 承上启下
> 本节是**第 7 章 **Shuffle** 模块详解的概览版**。第 7 章会展开 **`ShuffleManager`（Hash vs Sort）、Shuffle Write 的具体文件组织（Bucket）、`MapStatus` 与 `MapOutputTracker`** 等实现细节。

> [!question] 第 4 章（来源 B）自测
> 1. Spark 执行机制总览：从 Action 到 Task 的完整链路？**DAGScheduler 与 `TaskScheduler` 谁是逻辑调度、谁是物理调度？**
> 2. **为什么要延迟执行？** 中间结果为什么不重新分配内存？
> 3. Job 提交的 5 个步骤（划分 Stage / 提交 Stage / 提交 TaskSet / 状态监控 / 结果获取）？
> 4. **`waitingStages` 什么时候被重新扫描提交？**（两个触发时机）
> 5. **Executor 崩溃会导致什么连锁反应？**
> 6. `ResultTask` 与 `ShuffleMapTask` 分别返回什么？**超过默认约 10MB 的结果怎么处理（`DirectTaskResult` / `IndirectTaskResult`）？**
> 7. Spark 应用的 5 个基本组件？
> 8. **Client 模式与 Cluster 模式的完整启动流程？** 各自用哪个 Runner 线程启动哪个 Backend 进程？
> 9. 调度的 4 个级别？
> 10. **Standalone / Mesos（粗粒度 vs 细粒度）/ YARN 三种模式下的资源配置方式？** 关键参数与 `--` 选项？
> 11. **FIFO 的两层排序？为什么"stageId 小的先调度"不会导致执行顺序错乱？**
> 12. FAIR 的轮询特点？适合什么场景？
> 13. **App : TaskScheduler : TaskSetManager 的数量关系？** `TaskSetManager` 入池的 3 条排序/准入规则？
> 14. 序列化：Java vs Kryo？压缩：LZF vs Snappy 的 Codec 类名与各自优势？
> 15. **Block ↔ Partition 的对应？** 存储模块 3 个维度各自的类与职责？
> 16. **数据写入的 5 步？本地读取的三级顺序（内存 → Tachyon → 磁盘）？** 块读写的 3 条规则？
> 17. AKKA 的 5 个特性与**两个性能数值**？为什么一个应用只建一个 `ActorSystem`？**Spark 用 AKKA 做什么？**
> 18. **Client/Master/Worker 之间的 8 类消息**分别是什么含义？
> 19. **Lineage ≈ 数据库的什么？** 两种依赖用在哪两个地方？**为什么宽依赖重算更昂贵（冗余计算）？**
> 20. **什么时候需要 checkpoint（两种情况）？** checkpoint 的本质与定位（是主体还是辅助）？
> 21. **为什么需要 Shuffle（3 层理解）？Shuffle Write / Fetch 各做什么？Fetch 用哪两套框架？**
> 22. **Fetch 与 Aggregate 是同时进行还是分开？** `AppendOnlyMap` 是什么、**扩容阈值是多少**？Spark 为什么不像 Hadoop MR 那样强制排序？

### 第 5 章 Deploy 模块详解

> [!tip] 本章定位
> 讲**集群是怎么跑起来的**。**5 种部署模式（Standalone、Mesos、YARN、EC2、Local）** → **Master/Worker/Client 三个子模块与 AKKA 消息** → **集群启动（Master 选举与持久化、Worker 注册重试）** → **三种角色异常退出的容错** → **基于 ZooKeeper + Curator 的 Master HA**。
> 硬考点：**local 的 4 种 Master URL 写法**、**Master 的 4 种恢复模式**、**Worker 注册重试的次数与间隔（16 / 6 / 10 / 5~15s / 30~90s）**、**Executor 失败超过 10 次则 Application 失败**、**`spark.worker.timeout` 默认 60 秒**。

> [!abstract] 章前引子
> **Spark 的 Cluster Manager 有以下几种部署模式：Standalone、Mesos、YARN、EC2、Local。**
> **`TaskScheduler` 的创建时，不同的运行模式实际上实现了不同的 `SchedulerBackend` 和 `TaskScheduler`。**
> **在 `SparkContext` 的创建过程中，会通过传入的 Master URL 的值来确定不同的运行模式。**

#### 5.1 Spark 运行模式概述

##### 5.1.1 local

**Master URL 的 4 种写法（★★★ 必背）**：

| # | Master URL | 说明 |
|---|---|---|
| **1)** | **`local`** | **使用一个工作线程来运行计算任务，不会重新计算失败的计算任务** |
| **2)** | **`local[N]` / `local[*]`** | **对于 `local[N]`，使用 N 个工作线程**；**对于 `local[*]`，工作线程的数量取决于本机的 CPU Core 的数目，保证逻辑上一个工作线程可以使用一个 CPU Core**。**和 `local` 一样，不会重新计算失败的计算任务** |
| **3)** | **`local[threads, maxFailures]`** | **`threads` 设置了工作线程的数目；`maxFailures` 则设置了计算任务最大的失败重试次数** |
| **4)** | **`local-cluster[numSlaves, coresPerSlave, memoryPerSlave]`** | **伪分布式模式，本机会运行 Master 和 Worker**。其中 **`numSlaves` 设置了 Worker 的数目**；**`coresPerSlave` 设置了 Worker 所能使用的 CPU Core 的数目**；**`memoryPerSlave` 设置了每个 Worker 所能使用的内存数** |

> [!warning] 易错点：`local` 与 `local[N]` **不重试失败任务**
> 只有第 3 种 `local[threads, maxFailures]` 能显式设定失败重试次数。**本地调试时任务失败就直接失败了**，不要误以为有 Spark 的自动容错。

**实现**：

- **对于 local 模式来说，`SchedulerBackend` 的实现是 `org.apache.spark.scheduler.local.LocalBackend`。`TaskScheduler` 的实现是 `org.apache.spark.scheduler.TaskSchedulerImpl`。**

```
|--------------------------------------------------------------|
|  Client                                                      |
|    org.apache.spark.SparkContext                             |
|      org.apache.spark.scheduler.TaskSchedulerImpl            |
|        org.apache.spark.scheduler.local.LocalBackend         |
|          org.apache.spark.scheduler.local.LocalActor         |
|            org.apache.spark.executor.Executor                |
|              Task  Task  Task ....                            |
|--------------------------------------------------------------|
```

- **`LocalBackend` 也持有一个 Actor，并通过这个 Actor 和 Executor 进行通信。这样 Executor 的实现就可以被各个运行模式复用。**

**第 4 种伪分布式模式的架构**：

- **对于第 4 种伪分布式模式，实际上是在本地机器模拟了一个分布式环境，除了 Master 和 Worker 都运行在本机外，与 Standalone 模式并无区别。**
- **在 Worker 接到 Master 的 `LaunchExecutor` 消息后，会创建一个实例 `org.apache.spark.deploy.worker.ExecutorRunner`，由 `ExecutorRunner` 来启动一个新的进程**，**这个进程的实现是 `org.apache.spark.executor.CoarseGrainedExecutorBackend`。**
- ⚠️ **这是一个进程，而不是在 Worker 进程内。**
- ⚠️ **还有一点要强调的是，`local-cluster` 模式可以启动多个 Worker**（原文指出"这一点并没有在图中标记出来"）。

```
----------------------------------|
  Client                          |
    SparkContext                  |
      TaskSchedulerImpl  <--AKKA--> org.apache.spark.deploy.master.Master
        SchedulerBackend          |            ↑
---------------------------------|            ↑ AKKA
        ↑ AKKA                                ↓
  |-----↓------------ org.apache.spark.worker.Worker ↓------|
  |  org.apache.spark.deploy.worker.ExecutorRunner          |
  |    org.apache.spark.executor.CoarseGrainedExecutorBackend|
  |      org.apache.spark.executor.Executor                  |
  |        Task  Task  Task                                  |
  |---------------------------------------------------------|
```

##### 5.1.3 YARN

> [!warning] 原文编号缺口
> 语料中 **5.1.2 节缺失**（5.1.1 之后直接跳到 5.1.3），按原书体例应为 **Standalone / Mesos** 之一，此处如实标注，**不做补写**。

**YARN 的整体架构与角色（呼应 Hadoop YARN 笔记）**：

```
Client --1.Job提交--> ResourceManager <--2.资源请求--- NodeManager
                            |                          Container
                            |                          Container
                            |                        ApplicationMaster
                            |                          Container
                            |                          Container
```

| 角色 | 职责 |
|---|---|
| **`ResourceManager`** | **全局管理所有应用程序计算资源的分配**。**它和每一台机器的 `NodeManager` 能够管理应用在那台机器上的进程并能对计算进行组织** |
| **`NodeManager`** | **是每一台机器框架的代理，是执行应用程序的容器**，**监控应用程序的资源使用情况（CPU、内存、硬盘、网络）并且向调度器汇报** |
| **`ApplicationMaster`** | **每一个应用的 `ApplicationMaster` 则负责相应的调度和协调**。**`ApplicationMaster` 是一个详细的框架库**，它**结合从 `ResourceManager` 获得的资源和 `NodeManager` 协同工作来运行和监控任务** |

**`ApplicationMaster` 的职责（4 条）**：**① 向调度器索要适当的资源容器；② 运行任务；③ 跟踪应用程序的状态和监控它们的进程；④ 处理任务的失败原因。**

**`ResourceManager` 的关键性质（必背）**：

| 性质 | 说明 |
|---|---|
| **分层队列** | **支持分层级的应用队列，这些队列享有集群一定比例的资源** |
| **纯调度器** | **从某种意义上讲它就是一个纯粹的调度器** —— **它在执行过程中不对应用进行监控和状态跟踪**；**同样，它也不能重启因应用失败或者硬件错误而运行失败的任务** |
| **按需求调度** | **是基于应用程序对资源的需求进行调度的**；**每一个应用程序需要不同类型的资源因此就需要不同的容器**。**资源包括：内存、CPU、磁盘、网络等** |
| **可插拔调度策略** | **资源管理器提供一个调度策略的插件，它负责将集群资源分配给多个队列和应用程序**。**调度插件可以基于现有的能力调度和公平调度模型**（即 Capacity Scheduler / Fair Scheduler） |

**提交后的运行**：**在 Client 提交了 Job 后，`ApplicationMaster` 会向 `ResourceManager` 请求资源，在获得了资源后，`ApplicationMaster` 会在 `NodeManager` 上启动 Container，运行计算任务，并且和 Container 保持联系，监控任务的运行状态等。**

**7. YARN Cluster 模式（★ 必背）**：

```
YARN Node Manager                                            YARN Client
  ...ApplicationMaster                                             ↓ 1.提交 APP
     ...SparkContext  <---------2.启动 ApplicationMaster---- YARN Resource Manager
        ....YarnClusterScheduler                                   |
           ....YarnClusterSchedulerBackend ------------------------|
                    ↑ AKKA                                         ↓ 3.启动 Executor
                    ↓              YARN Node Manager               ↓
        ...GrainedExecutorBackend                    ...GrainedExecutorBackend
           ...Executor                                    ...Executor
           Task  Task  Task                               Task  Task  Task
```

| 要点 | 说明 |
|---|---|
| **① 提交** | **用户提交的 Application 会通过 YARN Client 提交到 YARN 的主节点 `ResourceManager` 上，`ResourceManager` 会在一个工作节点上启动 `ApplicationMaster`（实现是 `org.apache.spark.deploy.yarn.ApplicationMaster`）**。**启动了 `ApplicationMaster` 后，才算是完成了 Spark Application 的提交** |
| **② 执行** | **`ApplicationMaster` 在将自己注册成为一个 YARN `ApplicationMaster` 后，才会开始执行用户提交的 Application**。**YARN Cluster 模式的 `TaskScheduler` 的实现是 `org.apache.spark.scheduler.cluster.YarnClusterScheduler`**。**`YarnClusterScheduler` 继承自 `org.apache.spark.scheduler.TaskSchedulerImpl`，额外实现的逻辑是确定 `ApplicationMaster` 初始化完成**。**`ApplicationMaster` 会通过 YARN `ResourceManager` 和 `NodeManager` 的接口在集群中启动若干个容器，用于启动 `org.apache.spark.executor.CoarseGrainedExecutorBackend`，之后它会启动 `org.apache.spark.executor.Executor`** |

**8. YARN Client 模式**：

> **该模式和 YARN Cluster 模式的区别在于，用户提交的 Application 的 `SparkContext` 是在本机上运行，适合 Application 本身需要在本地进行交互的场景；而 YARN Cluster 中所有的计算都是在 YARN 的节点上运行的。**

| 维度 | YARN Client | YARN Cluster |
|---|---|---|
| `SparkContext` 位置 | **本机（客户端）** | **YARN 节点上（在 `ApplicationMaster` 内）** |
| `TaskScheduler` 实现 | `TaskSchedulerImpl` 系 | **`YarnClusterScheduler`**（继承 `TaskSchedulerImpl`） |
| 适用 | **需要本地交互**（如 spark-shell、调试） | **生产提交** |

```bash
# YARN Client 模式
spark-submit --master yarn --deploy-mode client ...
# YARN Cluster 模式
spark-submit --master yarn --deploy-mode cluster ...
```

#### 5.2 模块整体架构

**Deploy 模块采用的也是典型的 Master/Slave 架构**：

| 角色 | 职责 |
|---|---|
| **Master** | **负责整个集群的资源调度和 Application 的管理** |
| **Slave（即 Worker）** | **接收 Master 的资源分配调度命令后启动 Executor**，**由 Executor 完成最终的计算任务** |
| **Client** | **负责 Application 的创建和向 Master 注册 Application**，并且**负责接收来自 Executor 的状态更新和计算结果**等 |

**Deploy 模块主要包含 3 个子模块：`Master`、`Worker`、`Client`，它们之间的通信通过 AKKA 完成。**
**对于 `Master` 和 `Worker`，它们本身就是一个 Actor，因此可以直接通过 AKKA 实现通信。**

**三者的主要职责**：

| 子模块 | 职责 |
|---|---|
| **1) `Master`** | **接收 Worker 的注册并管理所有的 Worker**，**接收 Client 提交的 Application**，**FIFO 调度等待的 Application 并向 Worker 提交** |
| **2) `Worker`** | **向 Master 注册自己**，**根据 Master 发送的 Application 配置进程环境，并启动 `StandaloneExecutorBackend`** |
| **3) `Client`** | **向 Master 注册并监控 Application**。**当用户创建 `SparkContext` 时会实例化 `SparkDeploySchedulerBackend`，而实例化 `SparkDeploySchedulerBackend` 的同时会启动 Client**，**通过向 Client 传递启动参数和 Application 有关信息，Client 向 Master 发送请求注册 Application 并且在计算节点上启动 `StandaloneExecutorBackend`** |

#### 5.3 消息传递机制详解

**Deploy 模块之间主要通过 AKKA 通信，因此，通过对各个子模块之间消息通信协议的梳理，可以分析每个子模块的功能职责。**

##### 5.3.1 Master 和 Worker

**`Master` 作为整个集群的管理者，需要 Worker 通过注册、汇报状态来维护整个集群的运行状态，并且通过这些状态来决定资源调度策略等。**

**Worker 向 Master 发送的消息主要包含三类（必背）**：

| # | 类别 | 说明 |
|---|---|---|
| **1)** | **注册** | **Worker 启动时需要向 Master 注册，注册时需要汇报自身的信息** |
| **2)** | **状态汇报** | **汇报 Executor 和 Driver 的运行状态**；**在 Master 故障恢复时，需要汇报 Worker 上当前运行的 Executor 和 Driver 的信息** |
| **3)** | **报活心跳** | **Worker 每隔指定周期会向 Master 发送报活的心跳** |

**Master 向 Worker 发送的消息**：**除了响应 Worker 的注册外，还有一些控制命令**，包括**让 Worker 重新注册、让 Worker 启动 Executor 或者 Driver、停止 Executor 和 Driver**等。

```
 Driver                                                              Worker
   DriverActor <---------RegisterExecutor--------------------------> PreStart
        ↑                                                             ↓ ExecutorRunner
        ↓                                                             ↓ CoarseGrainedExecutorBackend
 AppClient.ClientActor                                                ↓ Executor
   ↓    ↑-------RegisteredApplication--    Master --RegisteredWorker--↑
   ─────RegisteredApplication-------------->   MasterActor
```

##### 5.3.2 Master 和 Client

**这里的 Client 分为 `Driver Client` 和 `App Client`。** 需要：

| # | 操作 |
|---|---|
| ① | **向 Master 提交 Driver** |
| ② | **向 Master 发送 `KillDriver` 的请求** |
| ③ | **获取 Driver 的当前运行状态** |

**`AppClient` 本身并不是一个 Actor，但是它持有一个 Actor：`org.apache.spark.deploy.client.AppClient.ClientActor`。`Master` 与 `AppClient` 的交互实际上是 `Master` 与 `ClientActor` 的交互。**

| 组件 | 定位 |
|---|---|
| **`AppClient`** | **是一个允许 app（Client）和 Spark 集群通信的中间人**，**接受 master URL、app 的信息、一个集群事件的监听器以及事件监听的回调函数**，**主要和 Master 交互 App 相关的信息** |
| **`DriverClient`** | **主要用于和 Master 交互 Driver 相关的信息，比如启动、停止及运行状况等** |

##### 5.3.3 Client 和 Executor

**Driver 向 Executor 发送的消息分为两类（必背）**：

| # | 类别 |
|---|---|
| **1)** | **启动 Task，停止 Task** |
| **2)** | **响应 Executor 注册的请求，回复成功还是失败** |

#### 5.4 集群的启动

##### 5.4.1 Master 的启动

**`Master` 的实现是 `org.apache.spark.deploy.master.Master`。它是一个 Actor，因此 Worker 和 `AppClient` 可以直接和它通过 AKKA 进行通信。**
**一个集群可以部署多个 Master，以达到高可用性的目的，因此它还实现了 `org.apache.spark.deploy.master.LeaderElectable` 以在多个 Master 中选举出一个 Leader。`LeaderElectable` 是一个 trait。**

**Master 元数据持久化方式与选举机制（★★★ 4 种，必背）**：**`Master` 保存了整个集群的元数据，包含 Worker、Application 和 Driver Client。**

| # | 方式 | 说明 |
|---|---|---|
| **①** | **`ZOOKEEPER`** | **实现了基于 ZooKeeper 的选举机制，元数据信息会持久化到 ZooKeeper 中**。**因此在 Master 故障后，ZooKeeper 会在备份的 Master 中选举出新的 Master，新的 Master 在启动后会从 ZooKeeper 中获取元数据信息并且恢复这些数据** |
| **②** | **`FILESYSTEM`** | **集群的元数据信息会保存在本地文件系统**。**而 Master 启动后则会立即成为 Active 的 Master**。**如果不考虑机器本身的故障和在设置了 Master 进程退出后能自动重启的前提下，这种方式也是可以接受的** |
| **③** | **`CUSTOM`** | **这个是用户自定义的。如果需要自定义的机制，那么需要实现 `org.apache.spark.deploy.master.StandaloneRecoveryModeFactory`，并且将实现的类的名字配置到 `spark.deploy.recoveryMode.factory`** |
| **④** | **`NONE`** | **不会持久化集群的元数据，Master 在启动后会立即接管集群的管理工作**。**可以通过 `spark.deploy.recoveryMode` 进行设置**。**如果不设置，那么就默认是第 4 种方式 `NONE`** —— **即没有备份的 Master，集群所有历史的元数据信息在 Master 重启后都会丢失** |

**`CUSTOM` 需要实现的两个接口**：

```scala
// 1) PersistenceEngine：实现了持久化数据和恢复数据，这些数据包括 Worker、Application 和 Driver Client
def createPersistenceEngine()
// 2) LeaderElectionAgent：实现了选举机制，即从几个 Standby 的 Master 中选举出一个 Master 作为集群的管理者
def createLeaderElectionAgent(master: LeaderElectable)
```

**`electedLeader` 与 `RecoveryState`（必背）**：

```scala
override def electedLeader() {
  self ! ElectedLeader
}
```

- **被选举为 Leader 的 Master，会首先读取集群的元数据信息，如果有读到的数据，那么 Master 的状态就会变为 `RecoveryState.RECOVERING`，然后开始恢复数据和通知 Worker、`AppClient` 和 Driver Client，Master 已经更改，恢复结束后 Master 的状态会变成 `RecoveryState.ALIVE`。**
- **对于没有读取任何数据的 Master，状态会立即变成 `RecoveryState.ALIVE`。**
- ⚠️ **Master 只有在状态是 `RecoveryState.ALIVE` 时才可以对外服务**，包括**接受 Worker、Application 和 Driver Client 的注册和状态更新**等。

| `RecoveryState` | 含义 |
|---|---|
| **`RECOVERING`** | 正在从持久化存储恢复元数据 |
| **`ALIVE`** | **可对外服务** |

**恢复过程（⑤⑥，必背）**：

| # | 内容 |
|---|---|
| **⑤** | **对于已经有 Application 运行的集群来说，Master 故障恢复的时候，是需要将 Application、Worker 和 Driver Client 的元数据恢复的。恢复数据通过调用 `beginRecovery` 实现。** **对于 Application，Master 会将它的状态设置为 `UNKNOWN` 后通知 `AppClient`：Master 在接到 `AppClient` 和 Worker 的响应后，会将它们的状态从 `UNKNOWN` 设置为正常的状态。** **对于 Driver Client，只有在分配给的 Worker 出现问题时才会重新调度这个 Driver Client。因此这里的恢复只是将它加到 Master 在内存中维护的 Driver Client 列表中** |
| **⑥** | **由于这里的恢复只是以异步的方式通知 `AppClient` 和 Worker，那么什么时候才会结束呢？** ① **首先，Master 在接到 `AppClient` 的响应和 Worker 的响应会查看是不是所有的 Application 和 Worker 的状态都不是 `UNKNOWN` 了。如果确认都不是，则代表恢复已经完成。** ② **若有部分 `AppClient` 或者 Worker 确实出了问题，长时间没有响应呢？Master 还有第二个机制，即设置一个超时时间，如果超时之后仍有 `AppClient` 或者 Worker 未响应，那么 Master 还是会认为恢复已经结束**。**默认超时时间为 `60` 秒**。**对于规模不同的集群，这个超时时间可以通过 `spark.worker.timeout` 来设置，单位是秒**。**对于所有无法恢复的 Worker、`AppClient`、`DriverClient` 全部在 Master 端删除，然后 Master 开始调度** |

```properties
# spark-defaults.conf
spark.deploy.recoveryMode          ZOOKEEPER   # 可选 ZOOKEEPER / FILESYSTEM / CUSTOM / NONE，默认 NONE
spark.deploy.recoveryMode.factory  <自定义 StandaloneRecoveryModeFactory 实现类名>
spark.deploy.zookeeper.url         zk1:2181,zk2:2181,zk3:2181
spark.worker.timeout               60          # 单位：秒，默认 60
```

##### 5.4.2 Worker 的启动

**Worker 的启动相对于 Master 的启动要简单很多。Worker 启动只会做一件事情，就是向 Master 注册。**

- **在接到 Worker 的注册请求后，如果 Master 是 Active 的并且 Worker 没有注册过，那么 Master 会回复 Worker 消息 `RegisterWorker`，表示 Worker 注册成功**；**若注册失败，Master 会回复消息 `RegisterWorkerFailed`，Worker 接到该消息后直接退出**。
- ⚠️ **由于 Worker 会重复多次发送请求，因此退出前需要判断是否注册成功了** —— **如果没有注册成功才会退出；如果已经注册成功了，那么忽略这个消息**。

**Worker 注册的重试机制（★★★ 数值必背）**：

| 要点 | 数值 / 说明 |
|---|---|
| **重试次数上限** | **目前重试的次数至多为 `16` 次** |
| **前 6 次重试间隔** | **`5~15` 秒** |
| **后 10 次重试间隔** | **`30~90` 秒** |
| **为什么要随机间隔** | **为了避免所有的 Worker 都在同一个时刻向 Master 发送注册请求，每次重试的时间间隔是随机的** |
| **实现方式** | **Worker 通过启动一个定时器，在超时的时候进行重新注册** |
| **轮次切换** | **如果第一轮 6 次还未注册成功并且重试次数未到阈值，那么就会开始新一轮的注册，那么需要重置定时器，以便重试间隔增加到 `30~90` 秒** |
| **最终失败** | **如果超过阈值还未注册成功，那么 Worker 会直接退出** |

> [!note] 设计意图
> **随机间隔 + 分两段递增间隔 = 防止"惊群"**。集群重启时**几百个 Worker 同时注册会把 Master 打爆**，随机化把这些请求摊平到时间轴上。

#### 5.5 集群容错处理

**容错（fault tolerance）指的是在一个系统的部分模块出现错误的情况下还能持续地对外提供服务。**
**对于一个集群来说，机器故障、网络故障等都被视为常态，尤其是当集群达到一定规模后，可能每天都会有物理故障导致某台机器不能提供服务。因此对于分布式系统来说，应对这种场景的容错也是设计目标之一。**

**容错 vs 容灾（必背对比）**：

| 概念 | 定义 | 层次 |
|---|---|---|
| **容灾（灾难恢复，disaster recovery）** | **是通过在异地建立和维护一个备份系统，利用地理上的分散性来保证数据对于灾难性事件的抵抗能力**。**可分为两个层次**：**① 数据容灾** —— 建立一个异地的数据系统，作为本地关键应用数据的一个备份；**② 应用容灾** —— 在数据容灾的基础上，在异地建立一套完整的和本地生产系统相同的备份应用系统（可以是互为备份）。**在灾难情况下，由远程系统迅速接管业务运行** | **整个系统层面** |
| **容错** | **是在系统的部分模块出现问题时的错误恢复机制** | **模块层面** |

> [!note] 共同点
> **容错和容灾都是为了实现系统的高可用性** —— **容错是"部分坏了还能跑"，容灾是"整个机房没了还能跑"。**

##### 5.5.1 Master 异常退出

**影响**：**如果 Master 异常退出，此时新的计算任务就无法进行提交了。虽然老的计算任务可以继续运行，但是由于状态更新等都中断了，很多功能也同时会受到影响。比如计算任务完成后的资源回收，这个回收指令是 Master 发送给 Worker 的。因此，Master 的异常退出，是一个非常严重的错误。**

| 恢复模式 | 处理方式 | 生产建议 |
|---|---|---|
| **`ZOOKEEPER`** | **可以部署多个 Master，借助 ZooKeeper 的 Leader 选举机制选出一个 Master 作为集群的管理者，其他的都作为备份** | ✅ **对于生产环境的系统，推荐使用这种方式** |
| **`FILESYSTEM`** | **推荐通过 supervisor 拉起 Master 进程。supervisor 是用 Python 开发的一套通用的进程管理程序，能将一个普通的命令行进程变为后台 daemon，并监控进程状态，异常退出时能自动重启**。因此，**如果不是由于机器故障导致的 Master 异常退出，那么 Master 在被 supervisor 重新拉起后，经过数据恢复和通知 Worker 和 `AppClient` 后，就可以正常对外服务了** | ❌ **不推荐生产环境使用**。因为从一个长远的角度看，**机器出故障的概率非常高**，因此如果出现这种问题，**整个集群可能会停服很久** |
| **`NONE`** | **如果也是通过 supervisor 拉起的话，那么和 `FILESYSTEM` 方式的唯一区别就是集群的元数据信息全部丢失** | ❌ 不推荐 |

##### 5.5.2 Worker 异常退出

| # | 内容 |
|---|---|
| **1** | **Worker 在退出前，会将所有运行在它上面的 Executor 和 Driver Client 删除** |
| **2** | **Worker 需要周期性地向 Master 发送心跳消息。这个周期就是 `spark.worker.timeout`（默认值 60 秒）设置的 `1/4`**。**由于 Worker 的异常退出，使得它的心跳会超时，Master 认为该 Worker 已经异常退出，那么 Master 会将该 Worker 上运行的所有 Executor 的状态标记为丢失（`ExecutorState.LOST`），然后将这个状态更新通过消息 `ExecutorUpdated` 通知 `AppClient`**；**对于该 Worker 上运行的 Driver Client，如果它设置了需要重启（即设置了 `supervise`），那么需要重新调度来重新启动这个 Driver Client，否则直接将它删除，并且将状态设置为 `DriverState.ERROR`** |
| **3** | **`AppClient` 接到 Master 的 `StatusUpdate` 消息后会将状态更新汇报到 `org.apache.spark.scheduler.cluster.SparkDeploySchedulerBackend`，而它会根据消息内容来判断是否是 Executor 异常退出。然后重新进行调度，Task 会被分配新的 Executor，完成最终的计算** |
| **4** | **Worker 在退出的时候，会通过 `org.apache.spark.deploy.worker.ExecutorRunner` 杀死 Executor。`ExecutorRunner` 实际上会将以进程的方式启动 `org.apache.spark.executor.CoarseGrainedExecutorBackend`。`ExecutorRunner` 杀死 Executor 实际上就是杀死 `CoarseGrainedExecutorBackend` 的过程** |

```scala
// 心跳周期 = spark.worker.timeout / 4
// spark.worker.timeout 默认 60 秒 → 心跳周期默认 15 秒
```

> [!warning] 易错点：心跳周期 ≠ `spark.worker.timeout`
> **`spark.worker.timeout` 是"超时判定的时长"（默认 60 秒），心跳发送周期是它的 `1/4`（默认 15 秒）。** **连续漏掉约 4 次心跳才判定 Worker 死亡。**

##### 5.5.3 Executor 异常退出

**Executor 的启动机制（先了解启动，才能理解容错）**：

1. **Executor 模块负责运行 Task 计算任务，并将计算结果回传到 Driver。**
2. **Worker 接收到 Master 的 `LaunchExecutor` 命令后，会创建 `org.apache.spark.deploy.worker.ExecutorRunner`。**
3. **`org.apache.spark.deploy.worker.ExecutorRunner#fetchAndRunExecutor` 会负责 Driver 通过 AKKA 通信。它在启动后，会首先向 Driver 注册 Executor**：

```scala
driver = context.actorSelection(driverUrl)
driver ! RegisterExecutor(executorId, hostPort, cores)
```

4. **Driver 是 `org.apache.spark.scheduler.cluster.CoarseGrainedSchedulerBackend::DriverActor` 的 Reference。Driver 在接到 `RegisterExecutor` 后，会将 Executor 的信息保存在本地，并且调用 `CoarseGrainedSchedulerBackend.DriverActor#makeOffers` 实现在 Executor 上启动 Task。**
5. **回到 `CoarseGrainedExecutorBackend`，它在接到 Driver 的回应 `RegisteredExecutor` 后，会创建一个 `org.apache.spark.executor.Executor`。至此，Executor 创建完毕。**

**职责划分（必背）**：

| 组件 | 职责 |
|---|---|
| **`CoarseGrainedExecutorBackend`** | **唯一对应一个 Executor**，**它负责与 Driver 的通信，汇报 Executor 的状态** |
| **`Executor`** | **负责 Task 最终的计算任务** |

**异常退出处理**：**`ExecutorRunner` 在启动了 `CoarseGrainedExecutorBackend` 后，会监控 Executor 的状态。如果 Executor 退出，它将通过 `ExecutorStateChanged` 汇报给其所在的 Worker，Worker 会将这个消息转发到 Master。由于 Executor 是异常退出，Master 将会为该 Application 分配新的 Executor。**

> [!warning] 易错点：数值必背 —— **失败超过 10 次则 Application 标记为失败**
> 原文：**如果失败次数超过 `10` 次，那么就会将这个 Application 标记为失败。**
> 注意区分：**Executor 级别的失败重分配上限 = 10 次**（超过则整个 Application 失败），与 Task 级别的重试（`maxTaskFailures`，默认 4）是**两个不同的计数**。

#### 5.6 Master HA 实现详解

**问题**：**Standalone 是一个采用 Master/Slave 的典型架构，所以 Master 会出现单点故障（Single Point of Failure，SPOF）问题。Spark 可以选用 ZooKeeper 来实现高可用性（High Availability，HA）。**

**方案**：**ZooKeeper 提供了一个 Leader 选举机制，利用这个机制可以保证虽然集群存在多个 Master 但是只有一个是 Active 的。当 Active 的 Master 出现故障时，另外的一个 Standby Master 会被选举出来。**
**由于集群的信息，包括 Worker、Driver Client 和 Application 的信息都已经持久化到 ZooKeeper 中，因此在切换的过程中只会影响新 Job 的提交，对于正在进行的 Job 没有任何的影响。**

##### 5.6.1 Master 启动的选举和数据恢复策略

- **除了集群搭建后的第一次启动，Master 每次启动都会恢复集群当前的运行状态。这些状态包括当前正在运行的 Application、Driver Client 和 Worker。**
- **Spark 使用的并不是 ZooKeeper 的原生 API，而是 Apache Curator。Curator 在 ZooKeeper 上做了一层很友好的封装。**

##### 5.6.3 Curator Framework 简介

> [!warning] 原文编号缺口
> 语料中 **5.6.2 节缺失**（5.6.1 之后直接跳到 5.6.3），此处如实标注，**不做补写**。

**Curator Framework 极大地简化了 ZooKeeper 的使用，它提供了 high-level 的 API，并且基于 ZooKeeper 添加了很多特性**：

| # | 特性 |
|---|---|
| **1)** | **自动连接管理**：**连接到 ZooKeeper 的 Client 有可能会连接中断，Curator 处理了这种情况，对于 Client 来说自动重连是透明的** |
| **2)** | **简洁的 API**：**简化了原生态的 ZooKeeper 的方法、事件等；提供了一个简单易用的接口** |
| **3)** | **Recipe 的实现**：**a) Leader 选举；b) 共享锁；c) 缓存和监控；d) 分布式队列；e) 分布式优先队列** |

**创建实例**：**Curator Framework 通过 `org.apache.curator.framework.CuratorFrameworkFactory#newClient` 来创建 ZooKeeper 的实例，并可以传入不同的参数对实例进行控制。获取实例后，必须通过 `start()` 来启动这个实例，在结束时，需要调用 `close()`。**

```scala
// Spark 在 org.apache.spark.deploy.master.SparkCuratorUtil 中进行了进一步封装
def newClient(conf: SparkConf): CuratorFramework = {
  // 获取 ZooKeeper 的地址
  val ZK_URL = conf.get("spark.deploy.zookeeper.url")
  val zk = CuratorFrameworkFactory.newClient(ZK_URL,
      ZK_SESSION_TIMEOUT_MILLIS, ZK_CONNECTION_TIMEOUT_MILLIS,
      new ExponentialBackoffRetry(RETRY_WAIT_MILLIS, MAX_RECONNECT_ATTEMPTS))
  zk.start()
}
```

> [!note] 封装的价值
> **对于传入的 `SparkConf`，它只需要 ZooKeeper 的地址，即 `spark.deploy.zookeeper.url`。其他的参数都是在 `SparkCuratorUtil` 硬编码的。调用者只需要传入 `SparkConf` 就可以创建 ZooKeeper 的实例。**

**Curator 的 6 种使用方法**：

```scala
// 1) 创建 ZooKeeper 的实例
val zk: CuratorFramework = SparkCuratorUtil.newClient(conf)
// 2) 创建一个路径 path
zk.create().creatingParentsIfNeeded().forPath(path)
// 3) 获取一个路径为 path 的节点的数据
val fileData = zk.getData().forPath(path)
// 4) 将一个序列化后的数据 serialized 写入 path
zk.create().withMode(CreateMode.PERSISTENT).forPath(path, serialized)
// 5) 删除一条数据（路径为 path）
zk.delete().forPath(path)
// 6) 删除一个路径 path（递归删除子节点）
if (zk.checkExists().forPath(path) != null) {
  for (child <- zk.getChildren.forPath(path)) {
    zk.delete().forPath(path + "/" + child)   // 删除子节点
  }
  zk.delete().forPath(path)
}
```

**选举相关的两个 Recipe**：**`org.apache.curator.framework.recipes.leader.{LeaderLatchListener, LeaderLatch}`，它们都是由 Java 实现的。**

**① `LeaderLatchListener`** —— **在 `LeaderLatch` 状态变化的时候被通知**：

```java
public interface LeaderLatchListener {
  public void isLeader();     // 在该节点被选为 Leader 的时候调用
  public void notLeader();    // 在节点被剥夺 Leader 的时候调用
}
```

> [!warning] 易错点：回调是异步的，必须二次确认
> **但是由于通知是异步的，在接口被调用的时候，这个状态可能又会发生变化，因此需要重复确认 `LeaderLatch` 的 `hasLeadership()` 是否的确是 `true`/`false`。**

**② `LeaderLatch`** —— **负责在众多连接到 ZooKeeper 集群的竞争者中选择一个 Leader**。**Leader 的选择机制可以由 ZooKeeper 的具体实现决定，`LeaderLatch` 对它进行了很好的封装。**

```java
public void addListener(LeaderLatchListener listener) {
  listeners.addListener(listener);
}
```

**用法三步**：**① 在创建了 `LeaderLatch` 的实例后，需要通过 `addListener` "注册" `LeaderLatchListener`，从而在状态改变时通知监听者；② 最后，`LeaderLatch` 需要调用 `start()` 来开始竞争以便成为 Leader。**

##### 5.6.4 ZooKeeperLeaderElectionAgent 的实现

**借助 Curator，Spark 实现 Master 的 HA 就变得非常简单：`ZooKeeperLeaderElectionAgent` 实现了接口 `LeaderLatchListener`：**

| 回调 | 行为 |
|---|---|
| **`isLeader()`** | **确认所属的 Master 被选为 Leader 后，向 Master 发送消息 `ElectedLeader`，Master 会在恢复了元数据后将自己的状态改为 `ALIVE`** |
| **`notLeader()`** | **它会向 Master 发送消息 `RevokedLeadership`，此时，Master 直接退出** |

**创建流程（源码）**：

```scala
// 在 org.apache.spark.deploy.master.ZooKeeperLeaderElectionAgent 创建的时候
zk = SparkCuratorUtil.newClient(conf)                  // 创建 ZooKeeper 的实例
leaderLatch = new LeaderLatch(zk, WORKING_DIR)         // 同时创建 LeaderLatch
// this 表示 ZooKeeperLeaderElectionAgent，它实现了 LeaderLatchListener
leaderLatch.addListener(this)
leaderLatch.start()                                    // 启动 Leader 的竞争与选举
```

**`isLeader` 的二次确认（源码）**：

```scala
override def isLeader() {
  synchronized {
    // 有可能状态已经再次改变，即 Leader 已经再次变化，因此需要再次确认
    if (!leaderLatch.hasLeadership) {
      return
    }
    // 已经被选举为 Leader
    updateLeadershipStatus(true)
  }
}

override def notLeader() {
  // 与 isLeader 类似
}
```

> [!note] 一句话串起来
> **`leaderLatch.start()` 开始抢锁 → 抢到后 Curator 异步回调 `isLeader()` → 二次确认 `hasLeadership` → 发 `ElectedLeader` 给 Master → Master 读 ZK 恢复元数据 → 状态 `RECOVERING` → `ALIVE` 开始服务**；
> **失去 Leader → `notLeader()` → 发 `RevokedLeadership` → Master 直接退出**（**不做"降级为 Standby"，而是直接退出等待被 supervisor 拉起**）。

> [!question] 第 5 章自测
> 1. Spark 的 5 种部署模式？Master URL 如何决定运行模式？
> 2. **local 的 4 种 Master URL 写法**及各自语义？`local` 会重试失败任务吗？
> 3. local 模式下 `SchedulerBackend` 与 `TaskScheduler` 的实现类？`LocalBackend` 为什么也持有 Actor？
> 4. `local-cluster` 的三个参数分别是什么？`ExecutorRunner` 启动的是线程还是进程？
> 5. YARN 的 3 个角色各自职责？`ApplicationMaster` 的 4 条职责？**`ResourceManager` 为什么说是"纯调度器"？**
> 6. **YARN Cluster 与 YARN Client 模式的区别？** `YarnClusterScheduler` 继承自谁、额外做了什么？
> 7. Deploy 模块的 3 个子模块与各自职责？
> 8. **Worker → Master 的三类消息？Master → Worker 有哪些控制命令？**
> 9. `AppClient` 本身是 Actor 吗？它持有哪个 Actor？`AppClient` 与 `DriverClient` 的分工？
> 10. **Driver → Executor 的两类消息？**
> 11. **Master 的 4 种恢复模式**（ZOOKEEPER / FILESYSTEM / CUSTOM / NONE）及其特点？默认哪种？
> 12. `CUSTOM` 需要实现哪个 Factory、配置哪个参数、实现哪两个接口？
> 13. **`RecoveryState` 有哪两个状态？只有哪个状态能对外服务？**
> 14. 恢复完成的判定有哪两个机制？**默认超时多少秒、用哪个参数配置？**
> 15. **Worker 注册重试的次数上限、前 6 次与后 10 次的间隔？为什么要随机？**
> 16. **容错与容灾的区别？** 数据容灾与应用容灾分别指什么？
> 17. Master 异常退出在 3 种恢复模式下分别怎么处理？生产推荐哪种？
> 18. **Worker 心跳周期与 `spark.worker.timeout` 的关系（默认值）？** Worker 死后 Executor 状态变成什么？
> 19. `CoarseGrainedExecutorBackend` 与 `Executor` 的职责分工？注册消息是什么？
> 20. **Executor 失败超过多少次会导致 Application 标记为失败？**
> 21. Master HA 为什么切换时"对正在进行的 Job 没有影响"？
> 22. Spark 用的不是 ZK 原生 API，而是哪个库？它的 3 大特性与 5 种 Recipe？
> 23. **`LeaderLatchListener` 的两个回调？为什么要二次确认 `hasLeadership()`？**
> 24. `ZooKeeperLeaderElectionAgent` 在 `isLeader()` / `notLeader()` 时分别向 Master 发什么消息？

### 第 6 章 Executor 模块详解

> [!tip] 本章定位
> 讲**一个 Executor 是怎么被分配出来、怎么跑起一个 Task、怎么把结果还给 Driver**。
> 流程主线：**`SparkDeploySchedulerBackend` 创建 `AppClient` → `AppClient` 向 Master 注册 Application → Master `schedule` 选 Worker → Worker 用 `ExecutorRunner` 起 `CoarseGrainedExecutorBackend` 进程 → Backend 创建 `Executor` → `LaunchTask` → `TaskRunner` → 结果回传**。
> 硬考点：**`ApplicationDescription` 的 5 个字段**、**两种 Worker 选择策略与 `spark.deploy.spreadOut`**、**注册重试（20s / 3 次）**、**结果回传的"10MB - 200KB"阈值公式**、**`spark.executor.memory` 默认 512M**。

> [!abstract] 章前引子
> **Executor 模块负责运行 Task 计算任务，并将计算结果回传到 Driver。**
> **Spark 支持多种资源调度框架，这些资源框架在为计算任务分配资源后，最后都会使用 Executor 模块完成最终的计算。**
> **每个 Spark 的 Application 都是从 `SparkContext` 开始的**，它**通过 Cluster Manager 和 Worker 上的 Executor 建立联系**，**由每个 Executor 完成 Application 的部分计算任务**。**不同的 Cluster Master，即资源调度框架的实现模式会有区别，但是任务的划分和调度都是由运行 `SparkContext` 端的 Driver 完成的**，**资源调度框架在为 Application 分配资源后，将 Task 分配到计算的物理单元 Executor 去处理**。

```
   Application                                                          |-----------> Worker
   val file = spark.textFile("hdfs://...")                              |              Executor  Cache
   val counts = file.flatMap(...)       <----------> ClusterManager <---|              Task   Task
   counts.saveAsTextFile("hdfs://...")                                  |
                                                                        |-----------> Worker
                                                                                       Executor  Cache
                                                                                       Task    Task
```

#### 6.1 Standalone 模式的 Executor 分配详解

**完整链路（必背）**：

> **在 Standalone 模式下集群启动时，Worker 会向 Master 注册，使得 Master 可以感知进而管理整个集群；Master 通过借助 Zookeeper，可以简单实现高可用性；而应用方通过 `SparkContext` 这个与集群的交互接口，在创建 `SparkContext` 时就完成了 Application 的注册，由 Master 为其分配 Executor；在应用方创建了 RDD 并且在这个 RDD 上进行了很多的转换后，触发 Action，通过 **DAGScheduler** 将 DAG 划分为不同的 Stage，并将 Stage 转换为 `TaskSet` 交给 `TaskSchedulerImpl`；再由 `TaskSchedulerImpl` 通过 `SparkDeploySchedulerBackend` 的 `reviveOffers`，最终向 `ExecutorBackend` 发送 `LaunchTask` 的消息；`ExecutorBackend` 接收到消息后，启动 Task，开始在集群中启动计算。**

**`SparkContext`（重要补充）**：

- **`SparkContext` 是用户应用和 Spark 集群的交换的主要接口，用户应用一般首先要创建它。如果你使用 Spark Shell，你不必显式地创建它，系统会自动创建一个名为 `sc` 的 `SparkContext` 的实例。**
- **创建 `SparkContext` 的实例，主要工作是设置一些参数，比如 Executor 使用到的内存的大小。如果系统的配置文件已经设置，那么就直接读取该配置；否则读取环境变量。如果都没有设置，那么取默认值为 `512M`。**
- （原文评价）**当然，这个数值还是很保守的，特别是在内存已经不是那么昂贵的今天。**
- **除了加载这些集群的参数，它完成了 `TaskScheduler` 和 **DAGScheduler** 的创建。**

> [!note] 默认 512M 是本书写作时的值
> 现在的 Spark 发行版默认值已不同（通常 1g）。**此处按原文记录为 512M**。

##### 6.1.1 SchedulerBackend 创建 AppClient

**`AppClient` 的作用（3 条，必背）**：

| # | 作用 |
|---|---|
| ① | **向 master 注册 application** |
| ② | **接收并处理来自 master 的各种消息** |
| ③ | **调用 `SchedulerBackend` 回调接口以通知各种重要的 event**，比如：**Application 失败、添加了 executor、executor 更新**等 |

**`SparkDeploySchedulerBackend` 是 Standalone 模式的 `SchedulerBackend`。**
**在 `org.apache.spark.scheduler.cluster.SparkDeploySchedulerBackend#start` 中会创建 `AppClient`，而 `AppClient` 可以向 Standalone 的 Master 注册 Application，然后 Master 会通过 Application 的信息为它分配 Worker，包括每个 Worker 上使用 CPU core 的数目等。**

**`ApplicationDescription` 包含一个 Application 的所有信息（5 个字段，必背）**：

```scala
private[spark] class ApplicationDescription(
  val name: String,            // Application 的名字，可以通过 spark.app.name 设置
  val maxCores: Option[Int],   // 最多可以使用 CPU core 的数量，可以通过 spark.cores.max 设置
  val memoryPerSlave: Int,     // 每个 Executor 可以占用的内存，可以通过 spark.executor.memory 设置，默认 512M
  val command: Command,        // Worker Node 拉起的 ExecutorBackend 进程的 Command
  var appUiUrl: String         // Application 的 web ui 的 hostname:port
)
```

| 字段 | 说明 | 相关参数 |
|---|---|---|
| `name` | Application 的名字 | **`spark.app.name`** |
| `maxCores` | **最多可以使用 CPU core 的数量** | **`spark.cores.max`** |
| `memoryPerSlave` | **每个 Executor 可以占用的内存** | **`spark.executor.memory`（默认 512M）** |
| `command` | **Worker Node 拉起的 `ExecutorBackend` 进程的 Command**。**在 Worker 接到 Master `LaunchExecutor` 后会通过 `ExecutorRunner` 启动这个 Command**。**Command 包含了启动一个 Java 进程所需要的信息，包括启动的 ClassName、所需参数、环境信息等** | — |
| `appUiUrl` | Application 的 web ui 的 `hostname:port` | — |

**`Command` 中的 Class Name 与启动参数（必背）**：

- **在 Standalone 模式中，Class Name 就是 `org.apache.spark.executor.CoarseGrainedExecutorBackend`**；
- **启动参数是一个列表**：

```scala
val args = Seq(driverUrl, "{{EXECUTOR_ID}}", "{{HOSTNAME}}", "{{CORES}}", "{{APP_ID}}", "{{WORKER_URL}}")
```

> [!note] 占位符机制（巧妙设计）
> **除了 `driverUrl`，这些参数值都是未知的，比如 Executor ID，只有在分配了 Executor 时这个值才可用。因此在通过 Command 启动时，需要将这些参数替换成真实分配的值。**
> 即：**`Command` 是"模板"，`{{EXECUTOR_ID}}` 等 `{{...}}` 是占位符，Master/Worker 在真正启动时做字符串替换**。

**`driverUrl`**：**是 Driver 的 URL，Executor 可以通过这个 URL 创建 Driver Actor 的 Reference，然后通过这个 Reference 和 Driver 进行通信。这个 Actor 的实现是 `org.apache.spark.scheduler.cluster.CoarseGrainedSchedulerBackend.DriverActor`。**

**`AppClientListener` 的 5 种回调场景（必背）**：
**`SparkDeploySchedulerBackend` 还实现了 `org.apache.spark.deploy.client.AppClientListener`。主要为了确保 `AppClient` 在某种情况下能及时通知 `SparkDeploySchedulerBackend` 某些状态更新。**

| # | 场景 | 处理 |
|---|---|---|
| **1)** | **向 Master 成功注册 Application，即成功连接到集群** | — |
| **2)** | **断开连接** | **如果当前 `SparkDeploySchedulerBackend::stop == false`，那么可能原来的 Master 有故障了，待新的 Master 准备就绪后，会重新恢复原来的连接** |
| **3)** | **Application 由于不可恢复的错误停止了** | **这个时候需要重新提交出错的 `TaskSet`** |
| **4)** | **添加一个 Executor** | **在这里仅仅实现了打印 log，并没有额外的逻辑** |
| **5)** | **删除一个 Executor** | **可能有两个原因**：**① 一个是 Executor 退出了，这里可以得到 Executor 的退出码；② 另一个是由于 Worker 的退出导致运行在它之上的 Executor 退出**。**这两种情况需要不同的逻辑来处理** |

**协作方式**：**`SparkDeploySchedulerBackend` 创建 `AppClient` 时，会将自身作为一个参数传递给 `AppClient`，这样 `AppClient` 在接到 Master 某些状态更新后，就能调用它来实现状态更新的通知。**
**`SparkDeploySchedulerBackend` 准备好 Application 相关的信息后，创建 `AppClient`；`AppClient` 通过调用 `SparkDeploySchedulerBackend` 的某些接口来通知 Driver 某些状态更新；通过 `ApplicationDescription` 中携带的 Driver Actor 的 URL，Executor 可以通过 AKKA 和 Driver 进行通信。**

##### 6.1.2 AppClient 向 Master 注册 Application

**`AppClient` 是 Application 和 Master 交互的接口。它包含一个实现为 `org.apache.spark.deploy.client.AppClient.ClientActor` 的成员变量 `actor`。它负责了所有与 Master 的交互。**

**Master 与 actor 主要的消息（5 条，必背）**：

| # | 消息 | 说明 |
|---|---|---|
| **1)** | **`RegisteredApplication(appId_, masterUrl)`** | **来自 Master 的成功注册 Application 的消息** |
| **2)** | **`ApplicationRemoved(message)`** | **来自 Master 的删除 Application 的消息**。**Application 执行成功或者失败最终都会被删除** |
| **3)** | **`ExecutorAdded(id: Int, workerId: String, hostPort: String, cores: Int, memory: Int)`** | **来自 Master 的消息**（添加了 Executor） |
| **4)** | **`ExecutorUpdated(id, state, message, exitStatus)`** | **来自 Master 的 Executor 状态更新的消息**。**如果 Executor 是完成的状态，那么回调 `SchedulerBackend` 的 `executorRemoved` 的函数** |
| **5)** | **`MasterChanged(masterUrl, masterWebUiUrl)`** | **来自新竞选成功的 Master**。**Master 可以选择 ZK 实现 HA，并且使用 ZK 来持久化集群的元数据信息。因此在 Master 变成 leader 后，会恢复持久化的 Application、Driver 和 Worker 的信息** |

**注册过程**：

```
      Driver                                       Master
        DriverActor
             ↑
             ↓            RegisterApplication
   AppClient.ClientActor <-------------------------- MasterActor
                          -------------------------->
                              RegisteredApplication
```

**注册的重试机制（数值必背）**：

> **如果超过 `20s` 没有接收到注册成功的消息，那么会重新注册；如果重试超过 `3` 次仍未成功，那么本次注册就失败了。**
> （原文补充）**实际上，除非连接不上 Master，否则注册都会成功的。**

**Master 端的处理**：

- **Master 端在接到注册的请求后，首先会将 Application 放到自己维护的数据结构中。**
- **在调用 Master 的 `PersistenceEngine` 持久化 Application 的元数据后，会将结果返回 `AppClient` 的 actor；**
- **之后会开始新一轮的资源调度 `org.apache.spark.deploy.master.Master#schedule`。**
- ⚠️ **除了新加入的 Application 会开始资源调度外，资源的变动本身，比如新的 Worker 的加入，也会开始资源调度。**

##### 6.1.3 Master 根据 AppClient 的提交选择 Worker

**`org.apache.spark.deploy.master.Master#schedule` 为处于待分配资源的 Application 分配资源。在每次有新的 Application 加入或者新的资源加入时都会调用 `schedule` 进行调度。**

**为 Application 分配资源选择 Worker（Executor），现在有两种策略（★★★ 必背）**：

| # | 策略 | 说明 |
|---|---|---|
| **1)** | **尽量打散** | **即将一个 Application 尽可能多地分配到不同的节点**。**可以通过设置 `spark.deploy.spreadOut` 来实现。默认值为 `true`**。**如有可能，每个 executor 分配一个 core**，**可用内存满足要求**。**在可用的 Worker 中，优先选择可用 core 数多的**。**如果当前可用的 core 满足 Application 需求，那么全部分配；否则将剩余的 core 分配给该 Application** |
| **2)** | **尽量集中** | **即一个 Application 尽量分配到尽可能少的节点**。**CPU 密集型而内存占用比较少的 Application 适合使用这种策略**。**可用内存满足要求** |

```properties
# spark-defaults.conf
spark.deploy.spreadOut   true    # 默认值 true = 打散；false = 集中
```

> [!warning] 易错点：一个 Application 在一个 Worker 上**只能有一个 Executor**
> 原文：**对于同一个 Application，它在一个 Worker 上只能拥有一个 Executor**；**这并不代表一个物理节点只能部署一个 Executor：可以通过在一个物理节点上部署多个 Worker 来完成。**
> 即：**"App × Worker → 1 个 Executor"，但"1 台机器 → N 个 Worker → N 个 Executor"**。想在一台机器上给同一个 App 多个 Executor，**办法是起多个 Worker 进程**。

**`launchExecutor` 与 Worker 资源信息的维护（重要细节）**：

- **选择了 Worker 和确定了 Worker 上 Executor 需要的 CPU Core 数后，Master 会调用 `launchExecutor(worker: WorkerInfo, exec: ExecutorInfo)` 向 Worker 发送请求，向 `AppClient` 的 actor 发送 Executor 已经添加的消息。**
- **同时会更新 Master 保存的 Worker 的信息，包括增加 Executor、减少可用的 CPU Core 数和 memory 数。**
- ⚠️ **注意，Worker 上的资源信息并不是 Worker 主动上报到 Master 的，而是 Master 主动维护的，因为所有的资源分配都是由 Master 来完成的。**
- ⚠️ **Master 不会等到真正在 Worker 上成功启动 Executor 后再更新 Worker 的信息。如果 Worker 启动 Executor 失败，那么它会发送 `FAILED` 的消息给 Master，Master 收到该消息时再次更新 Worker 的信息即可。**

> [!note] "乐观分配 + 失败回滚"
> Master **先扣资源再等结果**，失败再补回。这样**调度不用阻塞等待 Worker 的启动确认**，吞吐更高；代价是**短暂的资源视图不一致**。

##### 6.1.4 Worker 根据 Master 的资源分配结果创建 Executor

| 步骤 | 内容 |
|---|---|
| **1** | **Worker 接收到来自 Master 的 `LaunchExecutor` 的消息后，会创建 `org.apache.spark.deploy.worker.ExecutorRunner`。`ExecutorRunner` 会将在 `org.apache.spark.scheduler.cluster.SparkDeploySchedulerBackend` 中准备好的 `org.apache.spark.deploy.ApplicationDescription` 以进程的形式启动** |
| **2** | **`org.apache.spark.deploy.worker.ExecutorRunner#fetchAndRunExecutor` 会负责启动 `CoarseGrainedExecutorBackend`。`CoarseGrainedExecutorBackend` 会负责通过 AKKA 和 Driver 通信。它在启动后，会首先向 Driver 注册 Executor**：**Driver 在接到 `RegisterExecutor` 消息后，会将 Executor 的信息保存在本地，并且调用 `CoarseGrainedSchedulerBackend.DriverActor#makeOffers` 实现在 Executor 上启动 Task** |
| **3** | **回到 `CoarseGrainedExecutorBackend`，它在接到 Driver 的回应 `RegisteredExecutor` 后，会创建一个 `org.apache.spark.executor.Executor`。至此，Executor 创建完毕** |

> [!note] 核心结论（必背）
> **Executor 在 Mesos、YARN 和 Standalone 模式中都是相同的，不同的只是资源的分配管理方式。**
> 这句话是第 5 章"多部署模式"与本章"统一 Executor"的连接点：**换 Cluster Manager 只换"怎么分资源"，不换"怎么算"。**

#### 6.2 Task 的执行

**`org.apache.spark.scheduler.cluster.CoarseGrainedSchedulerBackend.DriverActor#launchTasks` 会将分配到 Executor 的 Task 进行分配。`org.apache.spark.executor.CoarseGrainedExecutorBackend` 收到 `LaunchTask` 的消息后，会调用 Executor 的 `launchTask` 启动 Task。**

> **Executor 会为这个 Task 生成一个 `TaskRunner`（继承自 `Runnable`）；`TaskRunner` 的 `run` 中会执行 Task。`TaskRunner` 最终会被放到一个 `ThreadPool` 中去执行。**

##### 6.2.1 依赖环境的创建和分发

| 端 | 动作 |
|---|---|
| **Driver 端** | **在 Driver 端封装 Task 时，会将 Task 依赖的文件封装到 Task 中** |
| **Executor 端** | **在 Executor 端，恢复 Task 的依赖和 Task 本身，从序列化的 Task 中获取依赖的文件和依赖的位置信息后，`org.apache.spark.executor.Executor` 会调用 `updateDependencies` 下载这些依赖**，**依赖下载完成后，Executor 就具备执行 Task 的能力了**，接下来，**Executor 会通过 `TaskRunner` 执行任务** |

##### 6.2.2 任务执行

**在准备好了 Task 的运行时环境后，Task 就会执行**：

```scala
// 开始执行任务，并且记录任务的耗时情况
taskStart = System.currentTimeMillis()
val value = task.run(taskId.toInt)
val taskFinish = System.currentTimeMillis()
// 如果任务已经被杀掉，那么直接失败返回
if (task.killed) {
  throw new TaskKilledException
}
```

**`TaskContext`（重要）**：

- **`task.run(taskId.toInt)` 就是执行最终的计算，它首先为本次计算创建一个 `TaskContext`。`TaskContext` 会保留该 Task 的上下文，而且这个 `TaskContext` 是一个 `Thread Local` 变量。**
- 通过 `setTaskContext` 可以设置这个 Context 为特定 Thread 的上下文：

```java
static void setTaskContext(TaskContext tc) {
  taskContext.set(tc);
}
```

- **`TaskContext` 还有一个重要的设置是用户可以设置 Task 结束时的回调函数，Task 会在结束时调用这个回调函数来完成最终的处理。**
- **目前推荐使用下面两种方式来完成这个回调函数的注册**：

```java
public abstract TaskContext addTaskCompletionListener(TaskCompletionListener listener);
public abstract TaskContext addTaskCompletionListener(final Function1<TaskContext, Unit> f);
```

**`runTask(context)` 在两种 Task 中的不同实现（必背）**：

| Task 类 | 生成规则 | 行为 |
|---|---|---|
| **`org.apache.spark.scheduler.ResultTask`** | **对于最后一个 Stage，会根据生成结果的 Partition 来生成与 Partition 数量相同的 `ResultTask`** | **`ResultTask` 会将计算的结果汇报到 Driver 端** |
| **`org.apache.spark.scheduler.ShuffleMapTask`** | **对于非最后的 Stage，会根据每个 Stage 的 Partition 数量来生成 `ShuffleMapTask`** | **`ShuffleMapTask` 会根据下游 Task 的 Partition 数量和 Shuffle 的策略来生成一系列文件** |

##### 6.2.3 任务结果的处理

**1）封装**：**在 Executor 运行 Task 时，得到的计算结果会存入 `org.apache.spark.scheduler.DirectTaskResult`，并进行序列化为 `serializedDirectResult`。**

**2）回传策略（★★★ 必背，公式是考点）**：**但是这个 `serializedDirectResult` 并不是直接回传到 Driver。在将结果回传到 Driver 时，会根据结果的大小使用不同的策略**：

| # | 结果大小 | 策略 |
|---|---|---|
| **1)** | **大于 1GB** | **直接丢弃这个结果**。**这个是 Spark 1.2 中新加入的策略。可以通过 `spark.driver.maxResultSize` 来进行设置** |
| **2)** | **"较大"的结果** | **将其以 `taskId` 为 key 存入 `org.apache.spark.storage.BlockManager`** |
| **3)** | **不大** | **直接回传给 Driver** |

**"较大"的阈值如何判定？（公式必背）**：

- **这里的回传是直接通过 AKKA 的消息传递机制。因此结果首先不能超过该机制设置的消息的最大值。**
- **这个最大值是通过 `spark.akka.frameSize` 设置的，单位是 MByte，默认值是 `10MB`。**
- **除此之外，还有 `200KB` 的预留空间。**
- ⚠️ **因此这个阈值就是**：

```
阈值 = conf.getInt("spark.akka.frameSize", 10) * 1024 * 1024 - 200 * 1024
     = 10MB - 200KB
```

> [!warning] 易错点：阈值不是整 10MB，是 **10MB − 200KB**
> 原文明确"**除此之外，还有 200KB 的预留空间**"。**减去 200KB 是为了给 AKKA 消息的其他元数据（消息头、序列化包装等）留位置**，否则总大小会超过 frameSize 上限。

**3）汇报**：**完成后，通过 Akka 向 Driver 汇报本次 Task 的已经完成**：

```scala
execBackend.statusUpdate(taskId, TaskState.FINISHED, serializedResult)
```

- **而 `execBackend` 是 `org.apache.spark.executor.ExecutorBackend` 的一个实例，它实际上是 Executor 与 Driver 通信的接口。**
- **`TaskRunner` 会将 Task 执行的状态汇报给 Driver（`org.apache.spark.scheduler.cluster.CoarseGrainedSchedulerBackend.DriverActor`）。而 Driver 会转给 `org.apache.spark.scheduler.TaskSchedulerImpl#statusUpdate`。**

##### 6.2.4 Driver 端的处理

**`TaskRunner` 将 Task 的执行状态汇报给 Driver 后，Driver 会转给 `org.apache.spark.scheduler.TaskSchedulerImpl#statusUpdate`。在这里，不同的状态有不同的处理（必背）**：

| Task 状态 | 处理 |
|---|---|
| **`TaskState.FINISHED`** | **调用 `org.apache.spark.scheduler.TaskResultGetter#enqueueSuccessfulTask` 进行处理** |
| **`TaskState.FAILED` / `TaskState.KILLED` / `TaskState.LOST`** | **调用 `org.apache.spark.scheduler.TaskResultGetter#enqueueFailedTask` 进行处理**。**⚠️ 对于 `TaskState.LOST`，还需要将其所在的 Executor 标记为 `FAILED`，并且根据更新后的 Executor 重新调度** |

**`enqueueSuccessfulTask` 的逻辑**：

- **即如果是 `IndirectTaskResult`，那么需要通过 `blockId` 来获取结果**：`sparkEnv.blockManager.getRemoteBytes(blockId)`；
- **如果是 `DirectTaskResult`，那么结果就无需远程获取了**。

**`ShuffleMapTask` 结果的特殊处理（必背）**：

- **如果 Task 是 `ShuffleMapTask`，那么它需要将结果通过某种机制告诉下游的 Stage，以便其可以作为下游 Stage 的输入。**
- **这个机制是怎么实现的？实际上，对于 `ShuffleMapTask` 来说，其结果实际上是 `org.apache.spark.scheduler.MapStatus`；序列化后存入 `DirectTaskResult` 或者 `IndirectTaskResult` 中。**
- **而 `DAGScheduler#handleTaskCompletion` 通过下面的方式来获取这个结果**：

```scala
val status = event.result.asInstanceOf[MapStatus]
```

- **通过将这个 `status` 注册到 `org.apache.spark.MapOutputTrackerMaster`，就完成了结果处理的过程。**

> [!note] 闭环（重要）
> **`ShuffleMapTask` → `MapStatus` → `MapOutputTrackerMaster`（Driver 端）→ 下游 Stage 的 Task 向它查询 Shuffle 输出位置 → 才去 Fetch。**
> 这与第 4 章（来源 A）4.2.1 里"**`MapOutputTrackerMaster` 运行在 Driver 端，下游的 Task 可以通过它来获取 Shuffle 输出的位置信息**"完全咬合。**`MapStatus` 里装的是"位置信息"而不是数据本身**（呼应来源 B 4.1.1 ⑤）。

#### 6.3 参数设置

##### 6.3.1 spark.executor.memory

| 要点 | 说明 |
|---|---|
| **作用** | **它配置了 Executor 可以最多使用的内存大小，是通过设置 Executor 的 JVM 的 Heap 尺寸来实现的** |
| **为什么要合理设置** | **由于一个集群的内存资源总归是有限的，而且这些内存会被很多的应用共享，因此，设置一个合理的内存值是非常必要的** |
| **设置过大的后果** | **可能会导致部分任务由于分配不到资源而等待，延长整个应用的执行时间** |
| **设置过小的后果** | **会产生频繁的垃圾回收和读写外部磁盘，同样影响性能** |
| **内存的共享单位** | **Executor 的内存是被其内部所有的任务共享，而每个 Executor 上可以支持的任务的数量取决于 Executor 所持有的 CPU Core 的数量** |
| **如何评估** | **为了评估一个 Executor 占用多少内存是合适的，需要了解每个任务的数据规模的大小和计算过程中所需要的临时内存空间的大小** |
| **内存紧张时的办法** | **如果内存比较紧张，就需要合理规划每个分区任务的数据规模，例如采用更多的分区，用增加任务数量（进而需要更多的批次来运算所有的任务）的方式来减小每个任务所需处理的数据大小** |

```bash
spark-submit --executor-memory 4g ...
# 或 spark-defaults.conf:  spark.executor.memory  4g
```

> [!tip] 调优直觉（把原文的三条串起来）
> **Executor 内存 ÷ CPU Core 数 ≈ 单个 Task 可用内存**。
> **内存不够时，不要只想着加内存 —— 增加分区数让每个 Task 处理更少数据，同样能降低单 Task 内存压力**（代价是**批次变多、调度开销变大**）。

> [!question] 第 6 章自测
> 1. Executor 模块的职责？为什么"多种资源框架最后都会用到 Executor 模块"？
> 2. Standalone 下从集群启动到 Task 执行的完整链路？
> 3. `SparkContext` 创建时做了哪些事？Executor 内存的**默认值**是多少？
> 4. **`AppClient` 的 3 个作用？**
> 5. **`ApplicationDescription` 的 5 个字段**？各自对应哪个配置参数？
> 6. **`Command` 的 Class Name 是什么？启动参数有哪些？为什么用 `{{...}}` 占位符？**
> 7. `driverUrl` 的作用？对应的 Actor 实现是哪个类？
> 8. **`AppClientListener` 的 5 种回调场景**？删除 Executor 的两种原因与不同处理？
> 9. **Master 与 `ClientActor` 之间的 5 条消息**分别是什么？
> 10. **注册重试的两个数值（20s / 3 次）？**
> 11. Master 接到注册后做哪 3 件事？**什么情况下会触发 `schedule`？**
> 12. **选 Worker 的两种策略？`spark.deploy.spreadOut` 默认值？** 打散策略下如何选 Worker、如何分配 core？
> 13. **一个 Application 在一个 Worker 上能有几个 Executor？想在一台机器上跑多个 Executor 怎么办？**
> 14. **Worker 的资源信息是 Worker 上报的还是 Master 维护的？** Master 是否等 Executor 真正启动成功才更新资源信息？
> 15. Executor 创建的 3 步？**为什么说 Executor 在三种模式下是相同的？**
> 16. `TaskRunner` 是什么？放到哪里执行？
> 17. **依赖文件如何分发？** Executor 端用哪个方法下载依赖？
> 18. `TaskContext` 是什么类型的变量？如何注册 Task 结束回调（两种方式）？
> 19. **`ResultTask` 与 `ShuffleMapTask` 的生成规则与行为差异？**
> 20. **结果回传的三种策略？阈值公式是什么（含 200KB 预留）？大于 1GB 怎样、用哪个参数配置？**
> 21. Driver 端对不同 Task 状态的处理？**`TaskState.LOST` 额外要做什么？**
> 22. **`ShuffleMapTask` 的结果 `MapStatus` 最终注册到哪里？下游如何用它？**
> 23. `spark.executor.memory` 的作用与**过大/过小**的后果？内存紧张时的调优思路？

### 第 7 章 Shuffle 模块详解

> [!tip] 本章定位
> **实战调优价值最高的一章**。主线：**为什么要 Shuffle → Hash Based Shuffle 怎么写的、有什么问题 → Consolidate 怎么缓解 → 可插拔 `ShuffleManager` 框架 → Sort Based Shuffle 怎么彻底解决 → Executor/Driver 两端如何处理 Shuffle 结果 → Shuffle Read 的读策略 → 8 个调优参数**。
> 硬考点：**文件数公式 `M × R` → `cores × R` → `1`（Sort）**、**`spark.shuffle.manager` 默认从 hash 变 sort（Spark 1.2）**、**`spark.reducer.maxMbInFlight` 默认 48MB 与"5 个线程 / 5 个节点 / 五分之一"三个约束**、**8 个调优参数的默认值**。

> [!abstract] 章前引子：为什么需要 Shuffle，为什么它这么难
> **Shuffle，翻译成中文就是洗牌。之所以需要 Shuffle，还是因为具有某种共同特征的一类数据需要最终汇聚（aggregate）到一个计算节点上进行计算。这些数据分布在各个存储节点上并且由不同节点的计算单元处理。**

```
Node 1 (A B C) ──────┐              |----|
Node 2 (A C D) ──────┼──────────>   |A 2 |  Node a
Node 3 (C D E) ──────┘              |B 1 |
                                    |----|
                                    |C 3 |
                                    |D 2 |  Node b
                                    |E 1 |
                                    |----|
```

**这个数据重新打乱然后汇聚到不同节点的过程就是 Shuffle。但是实际上，Shuffle 过程可能会非常复杂（4 个难点，必背）**：

| # | 难点 |
|---|---|
| **1)** | **数据量会很大**，比如**单位为 TB 或 PB 的数据分散到几百甚至数千、数万台机器上** |
| **2)** | **为了将这个数据汇聚到正确的节点，需要将这些数据放入正确的 Partition**，**因为数据大小已经大于节点的内存，因此这个过程中可能会发生多次硬盘续写** |
| **3)** | **为了节省带宽，这个数据可能需要压缩**，**如何在压缩率和压缩解压时间中间做一个比较好的选择？** |
| **4)** | **数据需要通过网络传输，因此数据的序列化和反序列化也变得相对复杂** |

**为什么 Shuffle 的中间结果必须持久化（关键推理，必背）**：

> **一般来说，每个 Task 处理的数据可以完全载入内存（如果不能，可以减小每个 Partition 的大小），因此 Task 可以做到在内存中计算。除非非常复杂的计算逻辑，否则为了容错而持久化中间的数据是没有太大收益的，毕竟中间某个过程出错了可以从头开始计算。**
> **但是对于 Shuffle 来说，如果不持久化这个中间结果，一旦数据丢失，就需要重新计算依赖的全部 RDD，因此有必要持久化这个中间结果。**

> [!note] 一句话总结
> **普通 Task 的中间结果可以不落盘（重算便宜）；Shuffle 结果必须落盘（重算要重跑整个父 Stage，太贵）。** 这是 Spark 与"纯内存流水线"模型最大的不同。

#### 7.1 Hash Based Shuffle Write

**背景**：**在 Spark 1.0 以前，Spark 只支持 Hash Based Shuffle。因为在很多运算场景中并不需要排序，因此多余的排序只能使性能变差**，**比如 Hadoop 的 MapReduce 就是这么实现的，也就是 Reducer 拿到的数据都是已经排好序的**。

**实现原理**：**实际上 Spark 的实现很简单**：

- **每个 Shuffle Map Task 根据 key 的哈希值，计算出每个 key 需要写入的 Partition，然后将数据单独写入一个文件**；
- **这个 Partition 实际上就对应了下游的一个 Shuffle Map Task 或者 Result Task**；
- **因此下游的 Task 在计算时会通过网络（如果该 Task 与上游的 Shuffle Map Task 运行在同一个节点上，那么此时就是一个本地的硬盘读写）读取这个文件并进行计算。**

##### 7.1.1 Basic Shuffle Writer 实现解析

**在 Executor 上执行 Shuffle Map Task 时，最终会调用 `org.apache.spark.scheduler.ShuffleMapTask` 的 `runTask`。核心逻辑**：

```scala
val manager = SparkEnv.get.shuffleManager
writer = manager.getWriter[Any, Any](dep.shuffleHandle, partitionId, context)
writer.write(rdd.iterator(partition, context).asInstanceOf[Iterator[_ <: Product2[Any, Any]]])
return writer.stop(success = true).get
```

**总结为 3 步**：

| 步骤 | 说明 |
|---|---|
| **1)** | **从 `SparkEnv` 中获得 `shuffleManager`**。**就如前面提到的，Spark 除了支持 Hash 和 Sort Based Shuffle 外，还支持 external 的 Shuffle Service。用户可以通过实现几个类就可以使用自定义的 Shuffle** |
| **2)** | **从 manager 里取得 Writer，在这里获得的是 `org.apache.spark.shuffle.hash.HashShuffleWriter`** |
| **3)** | **调用 rdd 开始运算，运算结果通过 Writer 进行持久化**，逻辑在 **`org.apache.spark.shuffle.hash.HashShuffleWriter#write`**。**开始时通过 `org.apache.spark.ShuffleDependency` 是否定义了 `org.apache.spark.Aggregator` 来确定是否需要做 Map 端的聚合**。**然后将原始结果或者聚合后的结果通过 `org.apache.spark.shuffle.FileShuffleBlockManager#forMapTask` 的方法写入**。**写入完成后，会将元数据信息写入 `org.apache.spark.scheduler.MapStatus`**。**然后下游的 Task 可以通过这个 `MapStatus` 取得需要处理的数据** |

**步骤 3 的具体实现（源码）**：

```scala
val iter = if (dep.aggregator.isDefined) {
  if (dep.mapSideCombine) {          // 如果需要做聚合，那么将聚合 records
    dep.aggregator.get.combineValuesByKey(records, context)
  } else {
    ...
  }
}

for (elem <- iter) {
  // 获得该 element 需要写入的 partition
  val bucketId = dep.partitioner.getPartition(elem._1)
  // 实际调用 org.apache.spark.shuffle.FileShuffleBlockManager.forMapTask 进行写入
  shuffle.writers(bucketId).write(elem)
}
```

**文件与 Partition 的对应关系（必背）**：

- **`org.apache.spark.shuffle.FileShuffleBlockManager#forMapTask#writers` 通过 `org.apache.spark.ShuffleDependency#partitioner#numPartitions` 来获得下游 Partition 的数量。**
- **这个 Partition 的数量实际与下游 Task 的数量相对应**：**从运行时角度来看，每个 Partition 对应一个 Task，从而形成流水线来高效并发地处理数据。**
- **下游的每个 Partition 都会对应于一个文件，文件名字的格式就是**：

```
"shuffle_" + shuffleId + "_" + mapId + "_" + reduceId
```

- **`reduceId` 和 Partition 的数量对应**，**比如有 1000 个 Partition，那么这个 `reduceId` 就是 `0~999`**。
- **`blockManager.getDiskWriter` 为每个文件创建一个 `org.apache.spark.storage.DiskBlockObjectWriter`**，**`DiskBlockObjectWriter` 可以直接向一个文件写入数据，如果文件已经存在，那么会以追加的方式写入**。
- **由于 blockFile 已经存在的话会被删除，因此这里只会创建一个新的文件。**

> [!note] 命名规则记忆
> **`shuffle_{shuffleId}_{mapId}_{reduceId}`** —— 三个 ID 分别标识"**哪次 shuffle**"、"**哪个上游 task**"、"**给哪个下游 partition**"。**Hash Based Shuffle 的 M×R 文件就是这三个 ID 的笛卡尔积。**

##### 7.1.2 存在的问题

**根因**：**由于每个 Shuffle Map Task 需要为每个下游的 Task 创建一个单独的文件，因此文件的数量就是**：

```
文件数 = number(shuffle_map_task) × number(following_task)        （记作 M × R）
```

**这个简单的实现会带来以下问题（2 个，必背）**：

| # | 问题 | 数值推演 |
|---|---|---|
| **1)** | **每个节点可能会同时打开多个文件，每次打开文件都会占用一定内存** | **假设每个 Write Handler 的默认需要 `100KB` 的内存，那么同时打开这些文件需要 `50GB` 的内存**，**对于一个集群来说，还是有一定的压力的**。**尤其是如果 Shuffle Map Task 和下游的 Task 同时增大 `10` 倍，那么整体的内存就增长到 `5TB`** |
| **2)** | **从整体的角度来看，打开多个文件对于系统来说意味着随机读**，**尤其是每个文件比较小但是数量非常多的情况**。**而现在机械硬盘在随机读方面的性能特别差，非常容易成为性能的瓶颈**。**如果集群依赖的是固态硬盘，也许情况会改善很多，但是随机写的性能肯定不如顺序写的** | — |

##### 7.1.3 Shuffle Consolidate Writer

**引入**：**为了解决 Shuffle 过程产生文件过多的问题，在 Spark 0.8.1 中加入了 Shuffle Consolidate Files 机制。它的主要目标是减少 Shuffle 过程产生的文件。**

```properties
# 启用方式
spark.shuffle.consolidateFiles   true     # 默认 false
```

**实现原理**：

> **对于运行在同一个 Core 的 Shuffle Map Task，第一个 Shuffle Map Task 会创建一个文件；之后的就会将数据追加到这个文件上而不是新建一个文件。**
> **因此文件数量就从 `number(shuffle_map_task) × number(following_task)` 变成了 `number(cores) × number(following_task)`。**

| 方案 | 文件数 |
|---|---|
| Basic Hash Shuffle | **`M × R`**（map task 数 × 下游 task 数） |
| **Consolidate Files** | **`cores × R`**（core 数 × 下游 task 数） |

> [!warning] 易错点：Consolidate 的局限（原文明确指出）
> 1. **当然，如果每个 Core 都只运行一个 Shuffle Map Task，就和原来的机制一样了**。但是 **Shuffle Map Task 明显多于 Core 数量（或者说每个 Core 都会运行多个 Shuffle Map Task），所以这个实现能够显著减少文件的数量**。
> 2. **Shuffle Consolidate 的机制虽然在某些场景下缓解了 Shuffle 过程产生文件过多的问题，但是还没有彻底解决 7.1.2 节中提出的两个问题** —— 即**① 同时打开多个文件造成 Writer Handler 内存使用过大的问题**；**② 产生多个文件造成的随机读从而影响性能的问题**。
> 3. 7.6.6 进一步点明：**"它并没有减少同时打开文件的数量，因此不能减少由文件句柄带来的内存消耗。"**

**Spark 的应对（版本演进，必背时间线）**：

| 版本 | 事件 |
|---|---|
| **Spark 1.0** | **建立了 Shuffle Pluggable 的框架**，**通过实现一个接口来很容易地实现第三方的 external Shuffle Service** |
| **Spark 1.1** | **实现了 Sort Based Shuffle** |
| **Spark 1.2** | **Sort Based Shuffle 取代 Hash Based Shuffle 成为 Shuffle 的默认选项** |

> [!note] 一句评价
> 原文称这是"**Spark 采用了一个很聪明的做法，即建立另外一套 Shuffle 机制，让用户自己选择**"——**不是硬改，而是并行提供 + 逐步切换默认**。

#### 7.2 Shuffle Pluggable 框架

##### 7.2.1 org.apache.spark.shuffle.ShuffleManager

**Driver 和每个 Executor 都会持有一个 `ShuffleManager`**，**这个 `ShuffleManager` 可以通过配置项 `spark.shuffle.manager` 指定，并且由 `SparkEnv` 创建**。

| 端 | 职责 |
|---|---|
| **Driver 中的 `ShuffleManager`** | **负责注册 Shuffle 的元数据**，比如 **`shuffleId`、Map Task 的数量**等 |
| **Executor 中的 `ShuffleManager`** | **负责读和写 Shuffle 的数据** |

**需要实现的函数及其功能说明（6 个，必背）**：

| # | 函数 | 功能 |
|---|---|---|
| **1)** | **`registerShuffle[K, V, C](shuffleId: Int, numMaps: Int, dependency: ShuffleDependency[K, V, C]): ShuffleHandle`** | **由 Driver 注册元数据信息** |
| **2)** | **`getWriter[K, V](handle: ShuffleHandle, mapId: Int, context: TaskContext): ShuffleWriter[K, V]`** | **获得 Shuffle Writer，根据 Shuffle Map Task 的 ID 为其创建 Shuffle Writer** |
| **3)** | **`getReader[K, C](handle: ShuffleHandle, startPartition: Int, endPartition: Int, context: TaskContext): ShuffleReader[K, C]`** | **获得 Shuffle Reader，根据 `shuffleId` 和 Partition 的 ID 为其创建 Shuffle Reader** |
| **4)** | **`shuffleBlockManager`（数据成员赋值）** | **为数据成员 `shuffleBlockManager` 赋值，以保存实际的 `ShuffleBlockManager`** |
| **5)** | **`unregisterShuffle(shuffleId: Int): Boolean`** | **删除本地的 Shuffle 的元数据** |
| **6)** | **`stop(): Unit`** | **停止 Shuffle Manager** |

**`registerShuffle` 的通用实现**：

```scala
// 一般如果没有特殊的需求，可以使用下面的实现
// 实际上 Hash Based Shuffle 和 Sort Based Shuffle 都是这么实现的
override def registerShuffle[K, V, C](shuffleId: Int, numMaps: Int,
    dependency: ShuffleDependency[K, V, C]): ShuffleHandle = {
  new BaseShuffleHandle(shuffleId, numMaps, dependency)
}
```

##### 7.2.2 org.apache.spark.shuffle.ShuffleWriter

**`ShuffleMapTask` 通过 `ShuffleWriter` 将 Shuffle 数据写入本地。这个 Writer 主要通过 `ShuffleBlockManager` 来写入数据，因此它的功能是比较轻量级的。**

| 函数 | 说明 |
|---|---|
| **`def write(records: Iterator[_ <: Product2[K, V]]): Unit`** | **写入所有的数据**。**⚠️ 需要注意的是如果需要在 Map 端做聚合，那么写入前需要将 records 做聚合** |
| **`def stop(success: Boolean): Option[MapStatus]`** | **写入完成后提交本次写入** |

##### 7.2.3 org.apache.spark.shuffle.ShuffleBlockManager

**主要使用从本地读取 Shuffle 数据的功能。这些接口都是通过 `org.apache.spark.storage.BlockManager` 调用的。**

##### 7.2.4 org.apache.spark.shuffle.ShuffleReader

**`ShuffleReader` 实现了下游 Task 如何读取上游 `ShuffleMapTask` 的 Shuffle 输出的逻辑。这个逻辑比较复杂，简单来说就是：**

> **通过 `org.apache.spark.MapOutputTracker` 获得数据的位置信息**，**如果数据在本地则调用 `org.apache.spark.storage.BlockManager` 的 `getBlockData` 读取本地数据**（**实际上 `getBlockData` 最终会调用 `org.apache.spark.shuffle.ShuffleBlockManager` 的 `getBlockData`**）。

> [!note] 与第 6 章闭环
> 6.2.4 说：`ShuffleMapTask` 的结果 `MapStatus` **注册到 `MapOutputTrackerMaster`（Driver 端）**；
> 7.2.4 说：`ShuffleReader` **通过 `MapOutputTracker` 获取位置信息，本地则 `getBlockData`**。
> **两端通过 MapOutputTracker 完成"写位置 → 查位置 → 读数据"的闭环。**

#### 7.3 Sort Based Write

**为什么换？**：**在 Spark 1.2.0 中，Spark Core 的一个重要的升级就是将默认的 Hash Based Shuffle 换成了 Sort Based Shuffle。为什么这么做？**
**Hash Based Shuffle 在处理超大规模数据集的时候，产生了大量的 Disk IO 和内存的消耗，这无疑很影响性能。**

**核心改变（必背）**：

> **Spark 1.1 引入了 Sort Based Shuffle。首先，每个 Shuffle Map Task 不会为每个 Reducer 生成一个单独的文件；相反，它会将所有的结果写到一个文件里，同时会生成一个 Index 文件，Reducer 可以通过这个 Index 文件取得它需要处理的数据。**

**直接收益（3 条，必背）**：

| # | 收益 |
|---|---|
| **1)** | **避免产生大量文件的直接收益就是节省了内存的使用和顺序 Disk IO 带来的低延时** |
| **2)** | **节省内存的使用可以减少 GC 的风险和频率** |
| **3)** | **减少文件的数量可以避免同时写多个文件给系统带来的压力** |

**实现详解（2 点，★★★ 必背）**：

| # | 说明 |
|---|---|
| **①** | **`Shuffle Map Task` 会按照 key 相对应的 Partition ID 进行 Sort，其中属于同一个 Partition 的 key 不会 Sort。** **因为对于不需要 Sort 的操作来说，这个 Sort 是负收益的**；**要知道之前 Spark 刚开始使用 Hash Based 的 Shuffle 而不是 Sort Based 就是为了避免 Hadoop MapReduce 对于所有计算都会 Sort 的性能损耗**。**对于那些需要 Sort 的运算，比如 `sortByKey`，这个 Sort 在 Spark 1.2.0 里还是由 Reducer 完成的** |
| **②** | **如果这个过程内存不够用了，那么这些已经排序的内容会被写入到外部存储。然后在结束的时候将这些不同的文件进行归并排序。** **为了便于下游的 Task 获取到其需要的 Partition，这里会生成一个 Index 文件，去记录不同的 Partition 的位置信息。** **当然，`org.apache.spark.storage.BlockManager` 也实现了这种新的寻址方式** |

> [!warning] 易错点：Sort Based 的"Sort"**不是对 key 排序**
> **① 只按 Partition ID 排序，同一个 Partition 内部不排序。**
> 这与 Hadoop MapReduce 的"**全部排序**"有本质区别——**Spark 刻意只做必要的那部分排序**。**需要 key 有序的操作（如 `sortByKey`）仍由 Reducer 完成。**

| 方案 | 一个 Shuffle Map Task 产生几个文件 |
|---|---|
| **Hash Based** | **R 个**（每个下游 partition 一个） |
| **Sort Based** | **2 个**（**1 个数据文件 + 1 个 Index 索引文件**） |

#### 7.4 Shuffle Map Task 运算结果的处理

**`Shuffle Map Task` 运算结果的处理分为两部分**：**① 一个是在 Executor 端直接处理 Task 结果的；② 另一个是 Driver 端在接到 Task 运行结束的消息时对 Shuffle Write 的结果进行处理，从而在调度下游的 Task 时，使其可以得到需要的数据。**

> [!warning] 原文编号缺口
> 语料中 **7.4 只给出了 7.4.1（Executor 端的处理）**，**Driver 端的处理（对应 7.4.2）缺失**，此处如实标注，**不做补写**。

##### 7.4.1 Executor 端的处理

**`Shuffle Map Task` 在 Executor 上运行时，最终会调用 `org.apache.spark.scheduler.ShuffleMapTask` 的 `runTask`**：

```scala
override def runTask(context: TaskContext): MapStatus = {
  // 反序列化广播变量 taskBinary 得到 RDD
  val ser = SparkEnv.get.closureSerializer.newInstance()
  val (rdd, dep) = ser.deserialize[(RDD[_], ShuffleDependency[_, _, _])](
      ByteBuffer.wrap(taskBinary.value), Thread.currentThread.getContextClassLoader)
  ..
  // 获得 Shuffle Manager
  val manager = SparkEnv.get.shuffleManager
  // 获得 Shuffle Writer
  writer = manager.getWriter[Any, Any](dep.shuffleHandle, partitionId, context)
  // 首先调用 rdd.iterator，如果该 RDD 已经缓存过或者生成检查点了，那么直接读取结果，
  // 否则开始计算，计算的结果将调用 Shuffle Writer 写入本地文件系统
  writer.write(rdd.iterator(partition, context)
      .asInstanceOf[Iterator[_ <: Product2[Any, Any]]])
  // 返回数据的元数据信息，包括 location 和 size
  return writer.stop(success = true).get
}
```

**关键点（必背）**：

| 要点 | 说明 |
|---|---|
| **广播变量** | **Task 的 `rdd` 与 `dep` 是通过反序列化广播变量 `taskBinary` 得到的**（不是每次序列化整个 RDD） |
| **`rdd.iterator` 的三级分支** | **如果该 RDD 已经缓存过或者生成检查点了，那么直接读取结果，否则开始计算**（呼应第 3 章 3.4.2） |
| **返回值** | **`MapStatus` —— 包含数据的元数据信息，包括 `location` 和 `size`**（**不是数据本身**） |

#### 7.5 Shuffle Read

**Stage 的边界（必背）**：

> **每个 Stage 的上边界，要么需要从外部存储读取数据，要么需要读取上一个 Stage 的输出；而下边界，要么是需要写入本地文件系统（需要 Shuffle），以供 child Stage 读取，要么是最后一个 Stage，需要输出结果。**
> **这里的 Stage，在运行时就是可以以流水线的方式运行的一组 Task，除了最后一个 Stage 对应的是 `ResultTask`，其余的 Stage 对应的都是 Shuffle Map Task。**

**起点**：**除了需要从外部存储读取数据和 RDD 已经做过 cache 或者 checkpoint 的 Task，一般 Task 都是从 `ShuffledRDD` 的 Shuffle Read 开始的。**

##### 7.5.1 整体流程

**从 `org.apache.spark.rdd.ShuffledRDD#compute` 开始，通过调用 `org.apache.spark.shuffle.ShuffleManager` 的 `getReader` 方法，获取到 `org.apache.spark.shuffle.ShuffleReader`，然后调用其 `read()` 方法进行读取。**
⚠️ **在 Spark 1.2.0 中，不管是 Hash Based Shuffle 或者是 Sort Based Shuffle，内置的 Shuffle Reader 都是 `org.apache.spark.shuffle.hash.HashShuffleReader`。**

**核心实现**：

```scala
override def read(): Iterator[Product2[K, C]] = {
  val ser = Serializer.getSerializer(dep.serializer)
  // 获取结果
  val iter = BlockStoreShuffleFetcher.fetch(handle.shuffleId, startPartition, context, ser)
  // 处理结果
  val aggregatedIter: Iterator[Product2[K, C]] = if (dep.aggregator.isDefined) {   // 需要聚合
    if (dep.mapSideCombine) {   // 需要 mapSide 的聚合
      new InterruptibleIterator(context, dep.aggregator.get.combineCombinersByKey(iter, context))
    } else {                    // 只需要 Reducer 端的聚合
      new InterruptibleIterator(context, dep.aggregator.get.combineValuesByKey(iter, context))
    }
  } else {                      // 无需聚合操作
    iter.asInstanceOf[Iterator[Product2[K, C]]].map(pair => (pair._1, pair._2))
  }

  dep.keyOrdering match {       // 判断是否需要排序
    // 对于需要排序的情况，使用 ExternalSorter 进行排序
    // 注意如果 spark.shuffle.spill 是 false，那么数据是不会写入到硬盘的
    case Some(keyOrd: Ordering[K]) =>
      val sorter = new ExternalSorter[K, C, C](ordering = Some(keyOrd), serializer = Some(ser))
      sorter.insertAll(aggregatedIter)
      context.taskMetrics.memoryBytesSpilled += sorter.memoryBytesSpilled
      context.taskMetrics.diskBytesSpilled += sorter.diskBytesSpilled
      sorter.iterator
    case None =>                // 无需排序
      aggregatedIter
  }
}
```

**聚合的两条路径（必背，容易混）**：

| 条件 | 调用 | 含义 |
|---|---|---|
| **`mapSideCombine == true`** | **`combineCombinersByKey`** | 上游**已经做过 map 端 combine**，这里把**已合并的 combiner 再合并** |
| **`mapSideCombine == false`** | **`combineValuesByKey`** | 上游**没做 combine**，这里直接**合并原始 value** |

> [!warning] 易错点：`combineValuesByKey` vs `combineCombinersByKey`
> **前者输入是 `V`（原始值），后者输入是 `C`（已合并过的 combiner）**。选错会导致类型/语义错误。**判据就是 `dep.mapSideCombine`。**

**Fetch 的发起链路**：

- **`org.apache.spark.shuffle.hash.BlockStoreShuffleFetcher#fetch` 会获得数据，在获得了数据的 meta 信息后，它会将这些数据存入 `Seq[(BlockManagerId, Seq[(BlockId, Long)])]` 中，然后调用 `org.apache.spark.storage.ShuffleBlockFetcherIterator` 最终发起请求。**
- **`ShuffleBlockFetcherIterator` 根据数据的本地性原则进行数据获取。**

##### 7.5.2 数据读取策略的划分

**`org.apache.spark.storage.ShuffleBlockFetcherIterator` 会通过 `splitLocalRemoteBlocks` 划分数据的读取策略**：**如果数据在本地，那么可以直接从 `BlockManager` 中获取；如果需要从其他的节点上获取，则需要通过网络。**

**由于 Shuffle 的数据量可能会很大，因此这里的网络读取分为以下策略（★★★ 必背）**：

| # | 策略 | 数值 |
|---|---|---|
| **1)** | **每次最多启动 `5` 个线程到最多 `5` 个节点上读取数据** | **5 线程 / 5 节点** |
| **2)** | **每次请求的数据大小不会超过 `spark.reducer.maxMbInFlight`（默认值为 `48MB`）的 `五分之一`** | **48MB ÷ 5 ≈ 9.6MB** |

**这样做的原因（2 条，必背）**：

| # | 原因 |
|---|---|
| **1)** | **避免占用目标机器过多带宽**，**在千兆网卡为主流的今天，带宽还是比较重要的**。**如果机器使用的是万兆网卡，那么可以通过设置 `spark.reducer.maxMbInFlight` 来充分利用带宽** |
| **2)** | **请求数据可以平行化，这样请求数据的时间可以大大减少**。**请求数据的总时间就是请求中耗时最长的**。**这样可以缓解一个节点出现网络拥塞时的影响** |

> [!note] 为什么"总时间 = 耗时最长的那个"
> 因为 **5 个请求是并行发出的**，总耗时由**最慢的那一个决定**（木桶效应）。**这正好也解释了第 2 条好处：单个节点网络拥塞只会拖慢它自己那一路，不会串行拖累全部。**

#### 7.6 性能调优

##### 7.6.1 spark.shuffle.manager

- **Spark 1.2.0 官方版本支持两种方式的 Shuffle，即 Hash Based Shuffle 和 Sort Based Shuffle。**
- ⚠️ **Spark 1.2 的默认 Shuffle 机制从 Hash 变成了 Sort。如果需要 Hash Based Shuffle，只需将 `spark.shuffle.manager` 设置成 `"hash"` 即可。**

```properties
spark.shuffle.manager   sort     # Spark 1.2 起默认 sort；设为 hash 可切回
```

| 方案 | 机制 | 问题 / 优势 |
|---|---|---|
| **Hash Based Shuffle** | **就是根据 Hash 的结果，将各个 Reducer Partition 的数据写到单独的文件中去，写数据时不会有排序的操作** | **如果 Reducer 的 Partition 比较多，会产生大量的磁盘文件**，带来两个问题：**① 同时打开的文件比较多，那么大量的文件句柄和写操作分配的临时内存会非常大，会对内存的使用和 GC 带来很多压力**；**② 从整体来看，这些文件带来大量的随机读，读性能可能会遇到瓶颈** |
| **Sort Based Shuffle** | **会根据实际情况对数据采用不同的方式进行 Sort。这个排序可能仅仅是按照 Reducer 的 Partition 进行排序，保证同一个 Shuffle Map Task 对应的不同的 Reducer Partition 的数据都可以写到同一个数据文件，通过一个 offset 来标记不同 Reducer Partition 的分界** | **因此一个 Shuffle Map Task 仅仅会生成一个数据文件（还有一个 Index 索引文件），从而避免了 Hash Based Shuffle 文件数量过多的问题** |

**如何选择（原文结论）**：**① 对于不需要进行排序且 Shuffle 产生的文件数量不是特别多时，Hash Based Shuffle 可能是更好的选择**；**因为 Sort Based Shuffle 会按照 Reducer 的 Partition 进行排序。**

##### 7.6.2 spark.shuffle.spill

- **这个参数的默认值是 `true`**，**用于指定 Shuffle 过程中如果内存中的数据超过阈值时是否需要将部分数据临时写入外部存储**。
- **如果设置为 `false`，那么这个过程就会一直使用内存，会有内存溢出的风险。**
- ⚠️ **因此只有在确定内存足够使用时，才可以将这个选项设置为 `false`。**

```properties
spark.shuffle.spill   true    # 默认 true；设为 false 有 OOM 风险
```

##### 7.6.3 spark.shuffle.memoryFraction 和 spark.shuffle.safetyFraction

| 参数 | 说明 |
|---|---|
| **`spark.shuffle.memoryFraction`** | **在启用 `spark.shuffle.spill` 的情况下，它决定了当 Shuffle 过程中使用的内存达到总内存多少比例的时候开始 spill**。**在 Spark 1.2.0 里，这个值是 `0.2`。** **通过这个参数可以设置 Shuffle 过程占用内存的大小，它直接影响了写入到外部存储的频率和垃圾回收的频率** |
| **`spark.shuffle.safetyFraction`** | **在 Shuffle 过程中，Shuffle 占用的内存数是估计出来的，并不是每次新增的数据项都会计算一次占用的内存大小，这样做是为了降低时间开销。但是估计也会有误差，因此存在实际使用的内存数比估算值要大的情况**，**因此参数 `spark.shuffle.safetyFraction` 作为一个保险系数降低实际 Shuffle 过程所需要的内存值，可以降低实际内存超出用户配置值的风险** |

**调优思路（原文 2 条）**：

1. **如果写入到外部存储的频率太高，那么可以适当地增加 `spark.shuffle.memoryFraction` 来增加 Shuffle 过程的可用内存数，进而减少写入到外部存储的频率。**
2. **当然为了避免内存溢出，可能就需要减少 RDD cache 所用的内存，即需要减少 `spark.storage.memoryFraction` 的值；但是减少 RDD cache 所用的内存有可能会带来其他影响，因此需要综合考量。**

```properties
spark.shuffle.memoryFraction   0.2     # Spark 1.2.0 默认值
spark.storage.memoryFraction   0.6     # 与之此消彼长（具体默认值随版本变化）
```

> [!note] 内存调优的核心权衡
> **Shuffle 内存 ↔ RDD 缓存内存 是"分蛋糕"关系**，调大一方必调小另一方。**判断依据：你的作业是 shuffle 重（大量 join/聚合）还是 cache 重（迭代式算法）。**

##### 7.6.4 spark.shuffle.sort.bypassMergeThreshold

- **这个配置的默认值是 `200`**。
- **用于设置在 Reducer 的 Partition 数目少于多少的时候，Sort Based Shuffle 内部不使用归并排序的方式处理数据，而是直接将每个 Partition 写入单独的文件。**
- **这个方式和 Hash Based 的方式类似，区别就是在最后这些文件还是会合并成一个单独的文件，并通过一个 Index 索引文件来标记不同 Partition 的位置信息。**
- **从 Reducer 来看，数据文件和索引文件的格式和内部是否做过归并排序是完全相同的。**
- **这个可以看作 Sort Based Shuffle 在 Shuffle 量比较小的时候对于 Hash Based Shuffle 的一种折中。**
- ⚠️ **当然了它和 Hash Based Shuffle 一样，也存在同时打开文件过多导致内存占用增加的问题。因此如果 GC 比较严重或者内存比较紧张，可以适当降低这个值。**

```properties
spark.shuffle.sort.bypassMergeThreshold   200    # 默认 200
```

##### 7.6.5 spark.shuffle.blockTransferService

- **在 Spark 1.2.0 中这个配置的默认值是 `netty`，而在之前的版本中是 `nio`。**
- **除非有特殊需求，否则采用默认配置即可。**

```properties
spark.shuffle.blockTransferService   netty    # Spark 1.2.0 默认；之前版本为 nio
```

##### 7.6.6 spark.shuffle.consolidateFiles

- **这个配置的默认值是 `false`。**
- **主要是为了解决在 Hash Based Shuffle 过程中产生过多文件的问题。如果配置选项为 `true`，那么对于同一个 Core 上运行的 Shuffle Map Task 不会产生一个新的 Shuffle 文件而是重用原来的。**
- ⚠️ **但是每个 Shuffle Map Task 还是需要产生下游 Task 数量的文件，因此它并没有减少同时打开文件的数量。**
- ⚠️ **由于它并没有减少同时打开文件的数量，因此不能减少由文件句柄带来的内存消耗。**
- **如果 Shuffle 的文件数量非常大，那么是否打开这个选项最好还是通过实际测试后再决定。**

```properties
spark.shuffle.consolidateFiles   false    # 默认 false
```

> [!warning] 易错点：`consolidateFiles` 减少的是"文件总数"，不减少"同时打开的文件数"
> 文件数 `M×R → cores×R`，但**一个 map task 仍要同时打开 R 个 writer**。所以**内存压力（文件句柄）没降**，只是**磁盘上的文件总数降了**（改善随机读/磁盘 inode 压力）。**这就是为什么 Sort Based 才是"彻底解决"。**

##### 7.6.7 spark.shuffle.compress 和 spark.shuffle.spill.compress

- **这两个参数的默认配置都是 `true`。**
- **`spark.shuffle.compress` 和 `spark.shuffle.spill.compress` 都是用来设置 Shuffle 过程中是否对 Shuffle 数据进行压缩。其中，前者针对最终写入本地文件系统的输出文件；后者针对在处理过程需要写入到外部存储的中间数据，即针对最终的 shuffle 输出文件。**

> [!warning] 原文表述矛盾（如实标注，不做润色）
> 原文此处对 `spark.shuffle.spill.compress` 的描述存在**自相矛盾**：先说"**后者针对在处理过程需要写入到外部存储的中间数据**"，紧接着又说"**即针对最终的 shuffle 输出文件**"——**这两者指的是不同的东西**（spill 中间数据 vs 最终输出文件），且与前句"前者针对最终写入本地文件系统的输出文件"重复。
> 按参数名与 7.6.7 第 3 点的语义，**合理理解应为：`spark.shuffle.compress` 管最终 shuffle 输出文件，`spark.shuffle.spill.compress` 管 spill 到磁盘的中间数据**。此处保留原文表述并标注矛盾。

**如何取舍（原文的成本模型，★★★ 实用）**：

| 场景 | 建议 |
|---|---|
| **下游 Task 通过网络获取上游结果的网络 IO 成为瓶颈** | **考虑将 `spark.shuffle.compress` 设置为 `true`：通过压缩数据来减少网络 IO** |
| **时间成本对比** | **需要压缩的时间消耗 = Shuffle Map Task 压缩数据的时间 + 网络传输的时间 + 下游 Task 解压的时间**；**而不需要压缩的时间消耗仅仅是网络传输的时间** |
| **因此需要评估压缩解压时间带来的时间消耗和因为数据压缩带来的时间节省** | — |
| **网络成为瓶颈（比如集群普遍使用的是千兆网络）** | **将这个选项设置为 `true` 可能更合理** |
| **计算是 CPU 密集型的** | **将这个选项设置为 `false` 可能更好** |

**设置 `spark.shuffle.spill.compress`**：

- **Disk IO 成为瓶颈的场景下，设置为 `true` 可能比较合适**；
- **如果本地硬盘是 SSD，那么设置为 `false` 可能比较合适。**

```properties
spark.shuffle.compress         true    # 默认 true
spark.shuffle.spill.compress   true    # 默认 true
```

##### 7.6.8 spark.reducer.maxMbInFlight

- **这个参数用于限制一个 Reducer Task 向其他的 Executor 请求 Shuffle 数据时所占用的最大内存数**，**尤其是如果网卡是千兆和千兆以下的网卡时**。
- **默认值是 `48MB`。**
- **设置这个值需要综合考虑网卡带宽和内存。**

```properties
spark.reducer.maxMbInFlight   48      # 单位 MB，默认 48MB
```

> [!info] 8 个 Shuffle 调优参数速查表（复习用）
> | 参数 | 默认值 | 作用 |
> |---|---|---|
> | `spark.shuffle.manager` | **`sort`**（Spark 1.2 起） | 选 Hash / Sort Based Shuffle |
> | `spark.shuffle.spill` | **`true`** | 内存超阈值是否 spill 到外部存储 |
> | `spark.shuffle.memoryFraction` | **`0.2`** | Shuffle 可用内存占比，达此比例开始 spill |
> | `spark.shuffle.safetyFraction` | （安全系数） | 抵消内存估算误差，降低 OOM 风险 |
> | `spark.shuffle.sort.bypassMergeThreshold` | **`200`** | Reducer 分区数少于此值时不归并排序，直接分文件再合并 |
> | `spark.shuffle.blockTransferService` | **`netty`**（1.2.0；之前 `nio`） | 块传输服务实现 |
> | `spark.shuffle.consolidateFiles` | **`false`** | 同 core 上的 map task 复用 shuffle 文件 |
> | `spark.shuffle.compress` | **`true`** | 最终 shuffle 输出文件是否压缩 |
> | `spark.shuffle.spill.compress` | **`true`** | spill 中间数据是否压缩 |
> | `spark.reducer.maxMbInFlight` | **`48MB`** | 单 Reducer 并发拉取数据的内存上限 |

> [!question] 第 7 章自测
> 1. **为什么需要 Shuffle？** 它的 4 个难点是什么？
> 2. **为什么 Shuffle 的中间结果必须持久化，而普通 Task 的中间结果可以不持久化？**
> 3. Hash Based Shuffle 的实现原理？文件名格式是什么？
> 4. `ShuffleMapTask#runTask` 的 3 步逻辑？`HashShuffleWriter#write` 里如何决定是否 map 端聚合？
> 5. **Hash Based Shuffle 的文件数公式？带来的两个问题？内存推演的两个数值（50GB / 5TB）？**
> 6. **Consolidate Files 的文件数变成什么？它的局限是什么？**
> 7. Shuffle 演化的版本时间线（1.0 / 1.1 / 1.2 各发生了什么）？
> 8. `ShuffleManager` 的 6 个函数？Driver 端与 Executor 端的 `ShuffleManager` 职责有何不同？
> 9. `ShuffleWriter` 的两个方法？`write` 前要注意什么？
> 10. `ShuffleReader` 读取本地数据的调用链？
> 11. **Sort Based Shuffle 的核心改变是什么？3 条收益？**
> 12. **Sort Based 的"Sort"排的是什么？同一个 Partition 内部排序吗？`sortByKey` 的排序在哪完成？**
> 13. **`ShuffleMapTask#runTask` 返回什么？包含哪些信息？**
> 14. **Shuffle Read 的聚合两条路径（`combineCombinersByKey` vs `combineValuesByKey`）的判据？**
> 15. **Spark 1.2.0 中内置的 Shuffle Reader 是哪个类（两种 shuffle 都用它）？**
> 16. **`ShuffleBlockFetcherIterator` 的网络读取两个策略（5 线程/5 节点、48MB 的五分之一）？为什么要这么做（2 条）？**
> 17. **9~10 个 Shuffle 调优参数的默认值**（速查表能默出来吗）？
> 18. **`spark.shuffle.memoryFraction` 调大时要注意什么（与哪个参数此消彼长）？**
> 19. **`bypassMergeThreshold` 的含义？为什么 GC 严重时要调低它？**
> 20. **压缩的取舍模型（压缩+传输+解压 vs 仅传输）？CPU 密集型 / 千兆网络 / SSD 分别怎么设？**

### 第 8 章 Storage 模块详解

> [!tip] 本章定位
> 讲**数据存哪、怎么存、存不下怎么办**。主线：**Master/Slave 架构 → `BlockManager` 与 Block ID → 消息传递 → 存储级别（10 种）→ `DiskStore` / `MemoryStore` → 两个调优参数**。
> 硬考点：**`Block ID` 格式 `rdd_{rddId}_{partitionId}`**、**`StorageLevel` 的 5 个构造参数与 10 种级别**、**`MemoryStore` 的 `LinkedHashMap(32, 0.75f, true)`（accessOrder=true = LRU）**、**`spark.diskStore.subDirectories` 默认 64**、**两级 hash 目录定位公式**。

> [!abstract] 章前引子
> **Storage 模块负责管理 Spark 计算过程中产生的数据，包括基于 Disk 的和基于 Memory 的。**
> **用户在实际编程中，面对的是 RDD，可以将 RDD 的数据通过调用 `org.apache.spark.rdd.RDD#cache` 将数据持久化；持久化的动作都是由 Storage 模块完成的，包括 Shuffle 过程中的数据，也都是由 Storage 模块管理的。**
> **可以说，RDD 实现用户的逻辑，而 Storage 管理用户的数据。**
> **在 Driver 端和 Executor 端，都会有 Storage 模块。**

> [!note] 一句话定位
> **RDD = 逻辑；**Storage** = 数据。** 第 7 章的 Shuffle 写文件、第 3 章的 `persist/cache`、第 6 章的依赖下载，**背后全都是 `BlockManager` 在干活**。

#### 8.1 模块整体架构

```
   Executor                                              Executor
     BlockManager                                          BlockManager
       BlockManagerMasterActor Ref                          BlockManagerMasterActor Ref
       BlockManagerSlaveActor                               BlockManagerSlaveActor
              ↑                                                    ↑
              ↑              Master                                ↑
              ↑                BlockManagerMaster                  ↑
              ↑                  BlockManagerMasterActor           ↑
              ↑                    BlockManagerSlaveActor Ref -----↑
              ↑----------------- BlockManagerSlaveActor Ref
```

| # | 要点 |
|---|---|
| **1** | **Storage 模块采用的是 Master/Slave 的架构**。**Master 负责整个 Application 的 Block 的元数据信息的管理和维护**；**而 Slave 需要将 Block 的更新等状态上报到 Master，同时接收 Master 的命令，比如删除一个 RDD、Shuffle 相关的数据或者是广播变量**。**而 Master 与 Slave 之间通过 AKKA 消息传递机制进行通信** |
| **2** | **在 `SparkContext` 创建时，它会创建 Driver 端的 `SparkEnv`，而 `SparkEnv` 会创建 `BlockManager`，`BlockManager` 创建的时候会持有一个 `BlockManagerMaster`。`BlockManagerMaster` 会把请求转发给 `BlockManagerMasterActor` 来完成元数据的管理和维护** |
| **3** | **而在 Executor 端，也存在一个 `BlockManager`，它也会持有一个 `BlockManagerMaster`，只不过 `BlockManagerMaster` 会持有一个 Driver 端 `BlockManagerMasterActor` 的 Reference**，**因此 Executor 端的 `BlockManager` 就能通过这个 Actor 的 Reference 将 Block 的信息上报给 Master** |
| **4** | **`BlockManager` 本身还持有一个 `BlockManagerSlaveActor`，而这个 Slave 的 Actor 还会被上报到 Master。Master 会持有这个 Slave Actor 的 Reference，并通过这个 Reference 向 Slave 发送一些命令** |
| **5** | ⚠️ **实际上，Master 和 Slave 之间并没有专门的心跳，而是通过 Driver 和 Executor 之间的心跳来间接完成的** |

**Master 持有的元数据（3 个数据结构，★★★ 必背）**：**Master 持有整个 Application 的 Block 的元数据信息，包括 Block 所在的位置，Block 所占的存储空间大小（含三种类别：内存、Disk 和 Tachyon）。这些信息都保存在 `org.apache.spark.storage.BlockManagerMasterActor` 的三个数据结构中**：

| # | 数据结构 | 作用 |
|---|---|---|
| **1)** | **`private val blockManagerInfo = new mutable.HashMap[BlockManagerId, BlockManagerInfo]`** | **保存了 `BlockManagerId` 到 `BlockManagerInfo` 的映射**。**`BlockManagerInfo` 保存了 Slave 节点的内存使用情况、Slave 上的 Block 的状态、Slave 上的 `BlockManagerSlaveActor` 的 Reference（Master 通过这个 Reference 可以向 Slave 发送命令和查询请求）** |
| **2)** | **`private val blockManagerIdByExecutor = new mutable.HashMap[String, BlockManagerId]`** | **保存了 Executor ID 到 `BlockManagerId` 的映射**。**这样 Master 就可以通过 Executor ID 快速查找到 `BlockManagerId`** |
| **3)** | **`private val blockLocations = new JHashMap[BlockId, mutable.HashSet[BlockManagerId]]`** | **保存 Block 是在哪些 `BlockManager` 上的 HashMap**；**⚠️ 由于 Block 可能在多个 Slave 上都有备份，因此注意 Value 是一个 `mutable.HashSet`**。**通过查询 `blockLocations` 就可以找到某个 Block 所在的物理位置** |

```
                    Client  Driver(Master)
                  org.apache.spark.SparkContext
              org.apache.spark.storage.BlockManagerMaster
          org.apache.spark.storage.BlockManagerMasterActor
             ↑                ↑                    ↑                ↑
   1.注册Slave的BlockManager  2.通过AKKA通信    2.通过AKKA通信  1.注册Slave的BlockManager
             ↑                ↓   Worker          ↓                ↑
   org.apache.spark.executor.Executor        org.apache.spark.executor.Executor
   org.apache.spark.storage.BlockManager     org.apache.spark.storage.BlockManager
   org.apache.spark.storage.BlockManagerSlaveActor   ...SlaveActor
   Task  Task  Task                          Task  Task  Task
```

**注册**：**`BlockManager` 在创建后，需要向 `BlockManagerMasterActor` 发送消息 `RegisterBlockManager` 进行注册**，**注册的信息包括 `blockManagerId`（标识了 Slave 的 Executor ID、Hostname 和 Port）、节点的最大可用内存数、`BlockManagerSlaveActor`**。**`BlockManagerMasterActor` 接到注册请求后，会将 Slave 的信息保存到 Master 端。**

> [!warning] 原文编号缺口
> 语料中 **8.1.1 节缺失**（8.1 之后直接是 8.1.2），此处如实标注，**不做补写**。

##### 8.1.2 源码组织结构

- **`org.apache.spark.storage.BlockManager` 是 Storage 模块与其他模块交互最主要的类，它提供了读和写 Block 的接口。**
- ⚠️ **这里的 Block，实际上就对应了 RDD 中提到的 Partition，每一个 Partition 都会对应一个 Block。**
- **每个 Block 由唯一的 Block ID（`org.apache.spark.storage.RDDBlockId`）标识，格式是**：

```
"rdd_" + rddId + "_" + partitionId
```

```
RDD0                          BlockManager
Partition0 ============> rdd_0_0
Partition1 ============> rdd_0_1
Partition2 ============> rdd_0_2
Partition3 ============> rdd_0_3
Partition4 ============> rdd_0_4
```

| 运行位置 | 职责 |
|---|---|
| **运行在 Driver 上的 `BlockManager`** | **负责整个 Application 的 Block 的管理工作** |
| **运行在 Executor 上的 `BlockManager`** | **负责管理该 Executor 上的 Block**，并且**向 Driver 的 `BlockManager` 汇报 Block 的信息和接收来自它的命令** |

> [!note] 与第 3 章呼应
> 第 3 章 RDD 属性 ① 说"**每个分区都会被逻辑映射成 `BlockManager` 的一个 Block，而这个 Block 会被一个 Task 负责计算**"；本章给出了**这个映射的命名规则 `rdd_{rddId}_{partitionId}`**。两者合起来才是完整理解。

##### 8.1.3 Master 和 Slave 的消息传递详解

**① Master 到 Slave 消息详解**

- **Slave 有任何的 Block 的状态更新，都会主动通过 Master Actor Reference 上报到 Master。**
- **而从 Master 到 Slave 的消息主要是由 Master 向 Slave 发送的控制信息或者获取状态的请求**：
  - **控制信息主要指删除 Block、RDD 相关的 Block、广播变量相关的数据和 Shuffle 相关的数据**；
  - **获取状态的请求主要是获取 Block 的状态信息和匹配的 Block ID 等信息。**

**Master 端如何向 Slave 发送消息？**
**在 Slave 向 Master 发起注册 `BlockManager` 的请求中，每个 `BlockManager` 的信息都保存在 `org.apache.spark.storage.BlockManagerInfo` 中，因此通过 `BlockManagerInfo` 就可以得到 Slave Actor 的 Reference，进而向它发送消息。**

**② Slave 到 Master 消息详解**

- ⚠️ **Slave Actor 并不会主动向 Master Actor 发送消息。这里的 Slave 到 Master 的消息，主要还是由 Slave 节点上的 `BlockManager` 发出的。**
- **一般来说，Slave 向 Master 汇报信息或获取查询信息，调用栈都是类似的（3 层）**：

| 层 | 类 |
|---|---|
| **1)** | **`org.apache.spark.storage.BlockManager`** |
| **2)** | **`org.apache.spark.storage.BlockManagerMaster`** |
| **3)** | **`org.apache.spark.storage.BlockManagerMasterActor`** |

**其中 2~3 实际上是需要通过网络的，即通过 `BlockManagerMaster` 持有的 Master Actor Reference 向 Master Actor 发送消息。**

#### 8.2 存储实现详解

##### 8.2.1 存储级别

**前提**：**只有触发了一个 Action 后，计算才会提交到集群开始真正的运算。因此 RDD 只有经过一次 Action 后，才能将 RDD 缓存到内存中以供以后的计算使用。**
**这个缓存也有容错机制，如果某个缓存丢失了，那么会通过原来的计算过程进行重算。**
**用户可以直接调用 `persist()` 或者 `cache()` 来标记一个 RDD 需要持久化。实际上，`cache()` 是使用默认存储级别的快捷方法。**
**如果用户有特殊需求，可以调用 `def persist(newLevel: StorageLevel)` 来设置需要的存储级别。**
**不同的存储级别，可以选择持久化数据到 Disk、Memory、Tachyon；还可以选择数据是否需要序列化从而节省空间；甚至可以将数据远程复制到其他节点。**

**10 种存储级别（★★★ 必背表）**：

| 存储级别 | 说明 |
|---|---|
| **`NONE`** | **不会保存任何数据** |
| **`DISK_ONLY`** | **将 RDD 的 Partition 保存在该节点的 Disk 上** |
| **`MEMORY_ONLY`** | **将 RDD 的 Partition 对应的原生的 Java Object 保存在 JVM 中**。**如果 RDD 太大导致它的部分 Partition 不能存储在内存中，那么这些 Partition 将不会缓存，并且在需要的时候将被重新计算**。**⚠️ 这是默认的级别** |
| **`MEMORY_ONLY_SER`** | **将 Partition 序列化后的每个对象（每一个 Partition 占用一个字节数组）存储在 JVM 中**。**通常来说，这将比直接保存原始对象的空间利用率更高，但在读取时会占用 CPU** |
| **`MEMORY_AND_DISK`** | **将 RDD 的 Partition 反序列化后的对象存储在 JVM 中**。**如果 RDD 太大导致它的部分 Partition 不能存储在内存中，超出的 partition 将被保存在 Disk 上，并且在需要时读取** |
| **`MEMORY_AND_DISK_SER`** | **与 `MEMORY_ONLY_SER` 类似，但是会把超出内存的 Partition 存储在 Disk 上而不是在每次需要的时候重新计算** |
| **`MEMORY_ONLY_2` / `MEMORY_AND_DISK_2` 等** | **同上述存储级别，不同就是在其他的节点上会保存一个相同的备份**。**从集群角度看，有 2 个备份** |
| **`OFF_HEAP`** | **将 RDD 的 partition 序列化后存储在 Tachyon 中**。**相比 `MEMORY_ONLY_SER`，`OFF_HEAP` 有几个优势**（见下） |

**`StorageLevel` 的定义（源码）**：

```scala
object StorageLevel {
  val NONE       = new StorageLevel(false, false, false, false)
  val DISK_ONLY  = new StorageLevel(true,  false, false, false)
  val DISK_ONLY_2 = new StorageLevel(true, false, false, false, 2)
  val MEMORY_ONLY = new StorageLevel(false, true, false, true)
  ...
}

class StorageLevel private(
  private var _useDisk: Boolean,
  private var _useMemory: Boolean,
  private var _useOffHeap: Boolean,
  private var _deserialized: Boolean,
  private var _replication: Int = 1)
```

**5 个构造参数（必背）**：**`_useDisk` / `_useMemory` / `_useOffHeap` / `_deserialized` / `_replication`（默认 1）**。

> [!warning] 易错点：`MEMORY_ONLY = (false, true, false, true)`
> 第 1 个 `false` = **不用磁盘**；第 2 个 `true` = **用内存**；第 3 个 `false` = **不用堆外**；第 4 个 `true` = **反序列化（存原生 Java 对象）**。
> **`_deserialized=true` 意味着"不序列化"，这是最容易看反的一个参数。**

**如何选择合适的存储级别（Spark 官网建议的 5 步，必背）**：

| # | 建议 |
|---|---|
| **1)** | **如果你的 RDD 可以和默认的存储级别（`MEMORY_ONLY`）有很好的契合，那么就无需任何特殊的设定了**。**默认的存储级别是 CPU 最高效的选项，也是运算能够最快完成的选项** |
| **2)** | **如果不行，那么需要减少内存的使用，可以使用 `MEMORY_ONLY_SER`**。**这时候需要选择一个合适的序列化方案，需要在空间效率和反序列化时所需要的 CPU 中做一个合适的选择** |
| **3)** | **尽量不要落到硬盘上**，**除非是计算逻辑非常复杂，或者是需要从一个超大规模的数据集过滤出一小部分数据**。**否则重新计算一个 Partition 的速度可能和从硬盘读差不多**（**考虑到出错的概率和写硬盘的开销，因此采用失败重算要比读硬盘持久化的数据要好**） |
| **4)** | **如果你需要故障的快速恢复能力（比如使用 Spark 来处理 Web 的请求），那么可以考虑使用存储级别的多副本机制**。**实际上所有的存储级别都提供了 Partition 数据丢失时的重算机制，只不过有备份的话可以让 Application 直接使用副本而无须等待重新计算丢失的 Partition 数据** |
| **5)** | **如果集群有大量的内存或者有很多的运行任务，则选择 `OFF_HEAP`**。**现在处于试验阶段的 `OFF_HEAP` 有以下的优势**：**a) 它使得多个 Executor 可以共享一个内存池；b) 它显著地减少了 GC 的开销；c) 缓存在内存中的数据即使是产生它的 Executor 异常退出了也不会丢失** |

> [!note] 一条反直觉结论（第 3 条，常考）
> **"重算可能比读磁盘还快"** —— 因为**写磁盘本身有开销，且磁盘读也不是免费的**。所以**默认策略是"内存放不下就重算"（`MEMORY_ONLY`），而不是"放不下就落盘"**。只有**计算逻辑非常复杂/过滤超大数据集**时才值得落盘。

##### 8.2.2 模块类图

**`org.apache.spark.storage.BlockStore`：存储 Block 的抽象类。它的实现有 3 个**：

| # | 实现 |
|---|---|
| **1)** | **`org.apache.spark.storage.DiskStore`** |
| **2)** | **`org.apache.spark.storage.MemoryStore`** |
| **3)** | **`org.apache.spark.storage.TachyonStore`** |

##### 8.2.3 org.apache.spark.storage.DiskStore 实现详解

- **`DiskStore` 通过 `org.apache.spark.storage.DiskBlockManager` 来管理文件。前面介绍过，`DiskBlockManager` 管理和维护了逻辑上的 Block 和存储在 Disk 上物理的 Block 的映射。**
- **一般来说，一个逻辑的 Block 会根据它的 `blockId` 生成的名字映射到一个物理上的文件。这些物理文件会被 hash 到由 `spark.local.dir`（或者 `SPARK_LOCAL_DIRS`）设置的目录中。**

**写入实现**：

```scala
// 一般来说，DiskStore 会通过 blockId 从 DiskBlockManager 获取一个文件句柄，然后通过这个文件句柄来读写文件
val file = diskManager.getFile(blockId)
val channel = new FileOutputStream(file).getChannel
while (bytes.remaining > 0) {
  channel.write(bytes)
}
channel.close()
```

**目录组织（★★★ 必背）**：

- **`spark.local.dir`（或者 `SPARK_LOCAL_DIRS`）可以设置多个目录。**
- **`DiskBlockManager` 会为 Executor 在每个目录下创建一个子目录，子目录的命名方式是 `"spark-local-yyyyMMddHHmmss-xxxx"`，其中，最后的 `xxxx` 是一个随机数，这个实现的逻辑在 `org.apache.spark.storage.DiskBlockManager#createLocalDirs` 中。**
- **而每个 `"spark-local-yyyyMMddHHmmss-xxxx"` 目录下，会根据需要生成个数至多为 `spark.diskStore.subDirectories`（**默认值为 `64`**）的子目录，子目录以数字命名（从 `00` 到文件个数）。**

```
spark.local.dir = /data1/spark,/data2/spark
  /data1/spark/spark-local-20240101120000-a3f1/
        00/ 01/ 02/ ... 63/          ← 至多 64 个二级子目录
  /data2/spark/spark-local-20240101120000-b7c2/
        00/ 01/ ... 63/
```

**两级 hash 定位（公式必背）**：**那么如何确定某个 Block 需要保存在哪个子目录呢？根据文件名的 hash 值取得其应该存放的一级目录（即 `"spark-local-yyyyMMddHHmmss-xxxx"`），然后根据该 hash 值取得其应该存放的二级目录（即一级目录的子目录）**：

```scala
val hash = Utils.nonNegativeHash(filename)
val dirId    = hash % localDirs.length
val subDirId = (hash / localDirs.length) % subDirsPerLocalDir
```

> [!note] 两条实现细节
> 1. **需要注意的是二级目录不一定存在，因此在返回前需要确认，如果不存在则需要创建。**
> 2. **为什么要 64 个二级目录？** —— 避免**单个目录下堆积海量小文件**导致文件系统检索变慢。**hash 分散 + 两级目录**是标准的本地文件存储优化手法（也见于 HDFS/Nginx 缓存等）。

##### 8.2.4 org.apache.spark.storage.MemoryStore 实现详解

- **`MemoryStore` 实际上是使用一个 Hash Map 来保存 Block 的数据**：

```scala
private val entries = new LinkedHashMap[BlockId, MemoryEntry](32, 0.75f, true)
```

- **`entries` 保存了 Block 的数据，因此 Block 的读取和写入都是围绕 `entries` 展开的。除了在内存紧张的情况下，新的缓存的加入可能需要将部分老的缓存清除的逻辑。**

**写入的统一入口 `tryToPut`（必背流程）**：

**所有对外提供的写入的接口，最终都是通过调用 `org.apache.spark.storage.MemoryStore` 的私有函数 `tryToPut` 来完成的。`tryToPut` 会：**

| 步骤 | 行为 |
|---|---|
| **1** | **检查当前的内存是否可以容下当前的请求** |
| **2** | **如果可以，则放入这个 Hash Map**，**期间可能会淘汰老的缓存** |
| **3** | **如果内存超过了当前的最大内存，那么就会返回调用者** |
| **4** | **如果存储级别还有 Disk，那么会将当前的数据通过 `DiskStore` 写入 Disk** |
| **5** | **否则缓存将不会被持久化，下次用的话还需要重新计算** |

> [!note] `LinkedHashMap(32, 0.75f, true)` 的三个参数
> **初始容量 32 / 负载因子 0.75 / `accessOrder = true`**。
> ⚠️ **`accessOrder = true` 是关键**：它使 `LinkedHashMap` 按**访问顺序**而非插入顺序排序，**这正是 LRU（最近最少使用）淘汰的实现基础**——**每次 get 都会把元素移到链表尾部，淘汰时从头部移除**。
> 这与第 7 章 `AppendOnlyMap` 的"利用率达 70% 扩容一倍"是两套不同的内存管理参数，**不要混淆**。

#### 8.3 性能调优

> [!warning] 原文编号缺口
> 语料中 **8.3.2 节缺失**（8.3.1 之后直接跳到 8.3.3），此处如实标注，**不做补写**。

##### 8.3.1 spark.local.dir

- **这个目录用于写中间数据，如 RDD Cache、Shuffle 时存储数据的位置。**
- **首先，最基本的是我们可以配置多个路径（用逗号分隔）到多个磁盘上增加整体 IO 带宽。**
- **其次，一个逻辑的 Block 会根据它的 `blockId` 生成的名字映射到一个物理上的文件。这些物理文件会被 hash 到由 `spark.local.dir`（或者 `SPARK_LOCAL_DIRS`）设置的目录中。**
- **⚠️ 因此，如果存储设备的读写速度不一样，那么可以在较快的存储设备上配置更多的目录来增加它被使用的比例，从而更好地利用快速存储设备。**

```properties
# spark-defaults.conf
spark.local.dir   /data1/spark,/data2/spark,/ssd1/spark,/ssd2/spark
# 或用环境变量 SPARK_LOCAL_DIRS
```

> [!tip] 调优技巧（原文的核心洞察）
> **目录是被 hash 均匀使用的**，所以"**多配几个 SSD 目录**"就等于"**提高 SSD 被命中的比例**"。这是**不写代码就能做的 IO 优化**——**混布 HDD + SSD 的集群尤其有效**。

##### 8.3.3 spark.storage.memoryFraction

- **`spark.executor.memory` 决定了每个 Executor 可用内存的大小，那么 `spark.storage.memoryFraction` 则决定了在这部分内存中有多少可以用于 Memory Store 管理 RDD Cache 数据，多少内存用来满足任务运行时各种其他内存空间的需要。**
- **⚠️ 官方文档建议这个比值不要超过 JVM Old Gen 区域的比值。** **这也很容易理解，因为 RDD Cache 数据通常都是长期驻留内存的，也就是说最终会被转移到 Old Gen 区域。如果这部分数据允许的尺寸太大，势必把 Old Gen 区域占满，造成频繁的全量的垃圾回收。**
- **如何调整这个比值，取决于你的应用对数据的使用模式和数据的规模。**
- **粗略地来说，如果频繁发生全量的垃圾回收，可以考虑降低这个比值** —— **这样 RDD Cache 可用的内存空间减少（剩下的部分 Cache 数据就需要通过 Disk Store 写到磁盘上了），虽然会带来一定的性能损失，但是腾出更多的内存空间用于执行任务，减少全量的垃圾回收发生的次数，反而可能改善程序运行的整体性能。**

```properties
spark.storage.memoryFraction   0.6    # 默认值（见下方笔误说明）
```

> [!warning] 原文笔误（如实标注，不做润色）
> 原文此句写作"**`spark.executor.memory` 默认值为 `0.6`**"。按上下文（**"这个比值不要超过 JVM Old Gen 区域的比值"**、**与 `spark.executor.memory` 的"多少比例"关系**）判断，**此处应为 `spark.storage.memoryFraction` 的默认值为 `0.6`**，属**参数名笔误**（`spark.executor.memory` 的单位是字节数，不可能默认为 0.6）。本笔记按上下文理解为 **`spark.storage.memoryFraction = 0.6`**，并保留原文表述供核对。

> [!note] 与第 7 章的内存划分呼应
> **Executor 堆内存被切成两块：`spark.storage.memoryFraction`（RDD Cache）+ `spark.shuffle.memoryFraction`（Shuffle，默认 0.2）**，其余留给任务执行。
> **调 cache 就动 `spark.storage.memoryFraction`，调 shuffle 就动 `spark.shuffle.memoryFraction`** —— **两者此消彼长**（第 7 章 7.6.3 已强调）。

> [!question] 第 8 章自测
> 1. Storage 模块的职责？为什么"Driver 端和 Executor 端都有 Storage 模块"？
> 2. Master/Slave 各自的职责？**Master 与 Slave 之间有专门心跳吗？**
> 3. **`BlockManagerMasterActor` 维护的 3 个数据结构**分别是什么、作用是什么？为什么 `blockLocations` 的 value 是 `HashSet`？
> 4. `RegisterBlockManager` 注册时上报哪 3 类信息？
> 5. **Block ID 的格式是什么？** Partition 与 Block 的对应关系？
> 6. Driver 端与 Executor 端 `BlockManager` 的职责差异？
> 7. **Master → Slave 的两类消息**（控制信息 / 状态请求）分别有哪些？Master 如何拿到 Slave Actor 的 Reference？
> 8. **Slave Actor 会主动给 Master 发消息吗？** Slave→Master 的 3 层调用栈是哪三层？哪一层要走网络？
> 9. **10 种存储级别**分别是什么？默认级别是哪个？**`MEMORY_ONLY` 的 4 个构造参数值是什么？**
> 10. `_deserialized = true` 表示序列化还是不序列化？
> 11. **选存储级别的 5 步建议？** 第 3 条"尽量不落盘"的理由是什么（反直觉）？
> 12. `OFF_HEAP` 的 3 个优势？
> 13. `BlockStore` 的 3 个实现？
> 14. **`DiskStore` 的目录组织：一级目录命名格式？二级子目录最多多少个、由哪个参数控制、默认值？**
> 15. **两级 hash 定位的两个公式？** 二级目录不存在时怎么办？
> 16. **`MemoryStore` 用的数据结构与三个构造参数？`accessOrder=true` 意味着什么？**
> 17. **`tryToPut` 的 5 步流程？** 内存不够且没有 Disk 级别时会怎样？
> 18. `spark.local.dir` 的两个调优要点？**为什么在快的设备上多配目录能提升利用率？**
> 19. **`spark.storage.memoryFraction` 的作用？为什么建议不超过 Old Gen 的比例？** 频繁 Full GC 时怎么调、为什么反而可能变快？

---

## 未纳入源文件

| 章节 | 状态 | 说明 |
|---|---|---|
| **第 2 章** | ❌ 整章未纳入 | 本次语料**不含第 2 章**（Spark 开发环境搭建 / 源码编译调试等），本笔记**从第 1 章开始，第 3 章接续**。如需补齐请重新抽取该章语料。 |
| **1.4.2** | ⚠️ 语料缺失 | 1.4.1 之后直接跳到 1.4.3 |
| **3.3.1 / 3.3.2 编号重复** | ⚠️ 原文问题 | 3.3.1 出现两次（RDD 的创建 / RDD 的依赖关系），3.3.2 出现两次（RDD 的转换 / DAG 的生成），已按原文保留 |
| **3.2.1~3.2.3、3.4.1** | ⚠️ 语料缺失 | 3.2 之后直接到 3.3.1；3.4 之后直接到 3.4.2 |
| **4-A：4.1 节标题** | ⚠️ 原文缺失 | 4.1 之后直接是 4.1.1 |
| **4-B：4.1 节标题 / 4.4 列表缺 ④** | ⚠️ 原文问题 | 分布式通信列表为 ①②③⑤⑥ |
| **5.1.2、5.6.2** | ⚠️ 语料缺失 | 5.1.1 后直接到 5.1.3；5.6.1 后直接到 5.6.3 |
| **7.4.2（Driver 端处理）** | ⚠️ 语料缺失 | 7.4 声明"分为两部分"但只给出 7.4.1 |
| **8.1.1、8.3.2** | ⚠️ 语料缺失 | 8.1 后直接到 8.1.2；8.3.1 后直接到 8.3.3 |

### 原文矛盾与笔误标注（未做润色）

1. **7.6.7 `spark.shuffle.spill.compress`**：原文先说"后者针对在处理过程需要写入到外部存储的中间数据"，紧接着又说"即针对最终的 shuffle 输出文件"——**两者语义冲突且与 `spark.shuffle.compress` 的描述重复**。按参数名与上下文，合理理解应为：前者管最终 shuffle 输出文件，后者管 spill 中间数据。
2. **8.3.3**：原文写作"`spark.executor.memory` 默认值为 0.6"，**按上下文应为 `spark.storage.memoryFraction` 默认为 0.6**（`spark.executor.memory` 的单位是字节数，不可能默认为 0.6）。
3. **1.3 节**：原文 "Cluster Manager 现在支持 Standalone、Apache Mesos 和 Hadoop 的 YARN"，而 **5.1 章前列出的部署模式为 Standalone、Mesos、YARN、EC2、Local 五种**——两处枚举范围不一致，按原文分别保留。
4. **3.5 节 Tachyon**：原文称其容错机制"还处于开发阶段，并不推荐将这个机制应用于生产环境"，**这是本书写作时（Spark 1.x / Tachyon 早期）的状态**；Tachyon 后改名 Alluxio，此处按原文记录。
5. **4.4.1 AKKA**：原文称 Spark 用 AKKA 做模块间通信，且"Spark 中的 Client、Master 和 Worker 都是一个 Actor"——**这是 Spark 1.x 的实现**；Spark 2.x 起已移除 AKKA 改用 Netty RPC，此处按原文记录。
6. **6.1 `spark.executor.memory` 默认 512M**：本书写作时的默认值，现行发行版已不同，按原文记录。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> **第 1 章**
> 1. Spark 的定义？为什么非循环数据流模型描述不了迭代算法和交互式挖掘？
> 2. RDD 通过什么替代检查点实现容错？为什么"受限"反而降低了容错开销？
> 3. Spark 的 4 个优点？Standalone / YARN / Mesos 三种资源管理器？
> 4. Spark 架构的 6~7 个基本组件？**Standalone 与 YARN 下 `ClusterManager`/`Worker` 的对应关系？**
> 5. `ShuffleMapTask` 与 `ResultTask` 的区别？Shuffle 结果写到哪？
>
> **第 3 章**
> 6. **RDD 的 5 个内部属性**，逐条说出细节。
> 7. 默认分区数是多少？分区 ↔ Block ↔ Task 的对应关系？
> 8. `Partitioner` 有哪两种、什么 RDD 才有？它决定哪两个数量？
> 9. 窄/宽依赖的定义与典型算子？**join 什么时候是窄依赖？** 窄依赖的两个实现类？
> 10. **Stage 划分依据？为什么？** `reduceByKey` 产生哪 3 个 RDD？
> 11. **`RDD#iterator` 的三级分支**（缓存 / checkpoint / 计算）？`SparkEnv`、`cacheManager`、`getOrCompute` 的作用？
> 12. checkpoint 的写入 4 步？**Spark 靠什么机制知道 RDD 已被 checkpoint？**
> 13. Lineage 容错的**粒度**？Tachyon 的两个维度容错？
>
> **第 4 章 A（Scheduler 模块）**
> 14. `count()` 的 6 步调用栈？Job / Stage / Task 的定义？
> 15. **Stage 划分的递归过程**（A~G 示例）？划分方向与执行方向？
> 16. `submitTasks` 的 6 个调用栈？**两级调度**指什么？
> 17. FIFO vs FAIR：`rootPool` 结构差异？`buildPools()` 为何在 FIFO 下是空的？FAIR 配置文件的 4 个配置项？
> 18. Task 的 4 种状态？**结果回传的三种大小策略？`spark.akka.frameSize` 默认值？**
>
> **第 4 章 B（工作机制）**
> 19. Job 提交的 5 步？**`waitingStages` 何时被重新扫描？Executor 崩溃的连锁反应？**
> 20. `ResultTask` / `ShuffleMapTask` 分别返回什么？**>10MB 结果怎么处理？**
> 21. **Client 模式 vs Cluster 模式**的完整启动流程？调度的 4 个级别？
> 22. Mesos 粗粒度 vs 细粒度？YARN 的 `--num-executors` / `--executor-memory` / `--executor-cores`？
> 23. 序列化 Java vs Kryo？压缩 LZF vs Snappy 的 Codec 类名？
> 24. **为什么宽依赖重算更昂贵？** 什么时候需要 checkpoint？
> 25. **Shuffle Write / Fetch 各做什么？Fetch 与 Aggregate 同时进行吗？`AppendOnlyMap` 扩容阈值？**
>
> **第 5 章**
> 26. **local 的 4 种 Master URL**？YARN Cluster vs Client 的区别？
> 27. **Master 的 4 种恢复模式**？`RecoveryState` 的两个状态？恢复完成的两个机制与默认超时？
> 28. **Worker 注册重试：次数、前 6 次间隔、后 10 次间隔？** 心跳周期与 `spark.worker.timeout` 的关系？
> 29. **Executor 失败超过多少次导致 Application 失败？**
> 30. Master HA 的 Curator 用法？**`LeaderLatchListener` 为什么要二次确认 `hasLeadership()`？**
>
> **第 6 章**
> 31. **`ApplicationDescription` 的 5 个字段？`Command` 的 Class Name 与启动参数？**
> 32. `AppClientListener` 的 5 种回调场景？Master↔`ClientActor` 的 5 条消息？注册重试的 20s/3 次？
> 33. **选 Worker 的两种策略？`spark.deploy.spreadOut` 默认值？** 一个 App 在一个 Worker 上有几个 Executor？
> 34. `TaskRunner` 是什么、放哪执行？`TaskContext` 是什么变量？
> 35. **结果回传阈值公式（含 200KB 预留）？** `MapStatus` 最终注册到哪里？
>
> **第 7 章**
> 36. **为什么 Shuffle 结果必须落盘？** 文件数 `M×R → cores×R → 1` 的演进？
> 37. `ShuffleManager` 的 6 个函数？**Sort Based 的"Sort"排的是什么？**
> 38. **两条聚合路径的判据？** 网络读取的两个策略（5/5、48MB 的五分之一）与 2 条理由？
> 39. **10 个 Shuffle 调优参数的默认值**能默出来吗？
>
> **第 8 章**
> 40. **`BlockManagerMasterActor` 的 3 个数据结构？** Block ID 格式？
> 41. **10 种存储级别？默认级别？`MEMORY_ONLY` 的 4 个构造参数？**
> 42. `DiskStore` 的目录命名与 `spark.diskStore.subDirectories` 默认值？**两级 hash 公式？**
> 43. **`MemoryStore` 的 `LinkedHashMap(32, 0.75f, true)` 三个参数含义？`tryToPut` 的 5 步？**
> 44. `spark.local.dir` 的调优要点？**`spark.storage.memoryFraction` 与 Full GC 的关系？**

## 相关笔记

- [[Spark]]
- **RDD**
- **DAGScheduler**
- **Shuffle**
- **Executor**
- **Storage**
- **BlockManager**
- **TaskScheduler**
- **SparkContext**
- **YARN**
- [[MapReduce]]
- **HDFS**
- [[ZooKeeper]]
- **Tachyon**
- **Hadoop**