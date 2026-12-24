---
title: "Spring Batch"
source: "af6ae72b5363e2b8.txt; 0544b17ada83089f.txt; 59ee33401f168d05.txt; b5d3bc8740fe745d.txt; e8224e66b469fa45.txt; 6f230ac06b1eb6ef.txt; 4c1f0af67d76b60d.txt; 644665ec356143f1.txt; 4eabb707018741ed.txt; 4c35635fe9c443cf.txt"
author: ""
tags:
  - 后端开发
  - Spring
  - Spring Batch
  - 批处理
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 44974
---

# Spring Batch

> [!abstract] 主线
> Spring Batch 是**批处理框架**。核心模型是 **Job（作业）→ Step（作业步）→ `ItemReader` / `ItemProcessor` / `ItemWriter`** 三段式，由 **`JobRepository`** 持久化执行元数据、`JobLauncher` 启动、`JobInstance`/`JobExecution`/`JobParameters` 三级身份体系做**重启与幂等**。
> 复习抓四件事：① **Job 的命名空间配置与 restartable/incrementer**；② **Step 的 Tasklet vs Chunk 两种取向、commit-interval、容错（skip/retry）**；③ **读写组件的线程安全性与 `saveState`**；④ **作业流（split/next/decider）与并行（多线程 Step、远程分步、分区）的配置与坑**。

> [!tip] 复习顺序
> 先概念（第 3 章）→ 再 Job（第 4 章）→ Step（第 5 章）→ 读/写/处理（第 6/7/8 章）→ 流（第 9 章）→ 健壮（第 10 章）→ 并行（第 11 章）。

## 目录

| 章节 | 主题 | 核心考点 |
|---|---|---|
| 第 1 章 | 简介 | 批处理典型场景、Spring Batch 分层架构 |
| 第 3 章 | Spring Batch 基本概念 | Application/Batch Core/Batch Execution、Job/Step 概念模型 |
| 第 4 章 | 配置作业 Job | 命名空间、restartable、JobParametersIncrementer、JobRepository |
| 第 5 章 | 配置作业步 Step | Tasklet/Chunk、commit-interval、skip/retry、Step 元数据表 |
| 第 6 章 | 读数据 ItemReader | 各类 Reader、`saveState`、线程安全 |
| 第 7 章 | 写数据 ItemWriter | 各类 Writer、多输出 Writer、已存在记录策略 |
| 第 8 章 | 处理数据 ItemProcessor | 转换/过滤/组合、校验 |
| 第 9 章 | 作业流 Step Flow | next/split/decider、Flow 复用 |
| 第 10 章 | 健壮 Job | 跳过、重试、重启、监听器 |
| 第 11 章 | 扩展 Job 并行处理 | 多线程 Step、并行 Step、远程分步、分区 |

> [!warning] 未纳入源文件
> 原目录**没有第 2 章**（章节序列为 1、3、4、5、6、7、8、9、10、11）。本笔记覆盖的 10 个成员文件中**不含第 2 章内容**，此处如实标注。

## 第 1 章 简介

> [!abstract] 本章主线
> 批处理 = **自动 + 大数据量 + 定时**。Spring Batch 是**批处理应用框架，不是调度框架**，必须和 Quartz/Tivoli/Control-M/Cron 等调度框架合作。它的价值在于把"事务、并发、监控、执行"这些横切问题收进框架，让业务代码只关注读-处理-写。

### 1.1 什么是批处理

典型的批处理应用有如下几个特点：

| # | 特点 | 说明 |
|---|---|---|
| (1) | **自动执行** | 根据系统设定的工作步骤自动完成 |
| (2) | **数据量大** | **少则百万，多则千万甚至上亿** |
| (3) | **定时执行** | 如每天执行、每周或每月执行 |

> [!note] 批处理的 3 个阶段（务必记住，它直接映射 Step 的三段式）
> | 阶段 | 说明 |
> |---|---|
> | (1) **读数据** | 数据可能来自**文件、数据库或消息队列**等 |
> | (2) **处理数据** | 处理读取的数据并形成输出结果，如**银行对账系统的资金对账处理** |
> | (3) **写数据** | 将输出结果写入**文件、数据库或消息队列**等 |

### 1.2 Spring Batch

1. Spring Batch 是一个**轻量级的、完善的批处理框架**，旨在帮助企业建立**健壮、高效**的批处理应用。
2. Spring Batch 是**批处理应用框架，不是调度框架**，但需要和调度框架合作来构建完成批处理任务。

> [!warning] 关键定位（高频考点）
> **它只关注批处理任务相关的问题——如事务、并发、监控、执行等，并不提供相应的调度功能。**
> 如果需要使用调度框架，商业软件和开源软件中已经有很多优秀的企业级调度框架可以使用：**Quartz、Tivoli、Control-M、Cron**。

#### 1.2.1 典型场景

Spring Batch 批处理框架支撑的业务场景（8 条）：

| # | 场景 |
|---|---|
| (1) | **定期提交批处理任务** |
| (2) | **并行批处理**，即并行处理任务 |
| (3) | **企业消息驱动处理** |
| (4) | **大规模的并行处理** |
| (5) | **手动或定时重启** |
| (6) | **按顺序处理依赖的任务**（可扩展为工作流驱动的批处理） |
| (7) | **部分处理**，如在回滚时忽略记录 |
| (8) | **完整的批处理事务** |

#### 1.2.2 Spring Batch 架构

> [!info] 建议复习原书图表：图 1-x Spring Batch 三层体系架构
> 核心结论是**三层各自可独立扩展、层与层互不影响**——业务代码在应用层，控制类在核心层，读写与模板类在基础架构层。

**Spring Batch 核心架构分为三层：应用层、核心层、基础架构层。**

| 层 | 内容 |
|---|---|
| **应用层（Application）** | 包含**所有的批处理作业**，通过 Spring 框架管理程序员自定义的代码 |
| **核心层（Batch Core）** | 包含 Spring Batch **启动和控制**所需要的核心类，如：**`JobLauncher`、`Job` 和 `Step`** 等 |
| **基础架构层（Batch Execution / Infrastructure）** | 提供通用的**读（`ItemReader`）**、**写（`ItemWriter`）** 和**服务处理**（如：**`RetryTemplate` 重试模板**；**`RepeatTemplate` 重复模板**），**可以被应用层和核心层使用** |

> [!note] 依赖关系
> **应用层和核心层建立在基础构架层之上。**
> **三层体系架构使得 Spring Batch 框架可以在不同的层级进行扩展，避免不同层级间的影响。**

### 1.3 Spring Batch 优势

#### 1.3.1 丰富的开箱即用组件

开箱即用组件包括**对各种类型资源的读、写**：

| 方向 | 支持 |
|---|---|
| **读** | 支持**文本文件读、XML 文件读、数据库读、JMS 队列读** |
| **写** | 支持**写文本文件、XML 文件、数据库、JMS 队列** |

该组件还提供**作业仓库、作业调度器**等基础设施，**大大简化了批处理应用开发的复杂度**。

#### 1.3.2 面向 Chunk 的处理

> [!note] 性能来源
> **面向 Chunk 的处理，支持多次读、一次写，避免了多次对资源的写入，大幅提升了批处理应用的处理效率。**

#### 1.3.3 事务管理能力

Spring Batch 框架**默认采用 Spring 提供的声明式事务管理模型**。

- **面向 Chunk 的操作支持事务管理**；
- **同时支持为每个 tasklet 操作设置细粒度的事务配置**：**隔离级别、传播行为、超时设置**等。

#### 1.3.4 元数据管理

Spring Batch 框架**自动记录 Job 的执行情况**，包括：

- **Job 的执行成功、失败、失败的异常信息**
- **Step 的执行成功、失败、失败的异常信息**
- **执行次数、重试次数、跳过次数、执行时间**等

> [!note] 价值：方便后期的维护和查看。

#### 1.3.5 易监控的批处理应用

Spring Batch 框架提供多种监控技术，支持对批处理操作的信息进行查看和管理：

| 方式 | 说明 |
|---|---|
| **直接查看数据库** | — |
| **通过 Spring Batch 提供的 API 查看** | 基于 API，你可以**打造自己的管理监控台** |
| **通过 Spring Batch Admin 进行查看** | Spring Batch Admin 是 Spring 的**另外一个项目**，通过该项目你可以**通过 Web 控制台监控和操作 Job** |
| **通过 JMX 控制台查看** | — |

#### 1.3.6 丰富的流程定义

- Spring Batch 框架支持**顺序任务、条件分支任务**，基于顺序和条件任务**可以组织复杂的任务流程**。
- 同时 Spring Batch **支持复用已经定义的 Job 或者 Step**，同时提供 **Job 和 Step 的继承能力**，方便任务的抽象。

#### 1.3.7 健壮的批处理应用

Spring Batch 框架支持作业的**跳过、重试、重启**能力，避免因错误导致批处理作业的异常中断：

| 能力 | 语义 |
|---|---|
| **跳过（Skip）** | 通常在发生**非致命异常**的情况下，应该**不中断**批处理应用 |
| **重试（Retry）** | 发生**瞬态异常**情况下，应该能够通过重试操作避免该类异常，保证批处理应用的**连续性和稳定性** |
| **重启（Restart）** | 当批处理应用因错误发生错误后，应该能够在**最后执行失败的地方重新启动 Job 实例** |

#### 1.3.8 易扩展的批处理应用

Spring Batch 框架**通过并发和并行技术实现应用的横向、纵向扩展机制**，满足数据处理性能的需要。扩展机制包括：

| 机制 | 中英对照 |
|---|---|
| **多线程执行一个 Step** | Multithreaded step |
| **多线程并行执行多个 Step** | Parallelizing step |
| **远程执行作业** | Remote chunking |
| **分区执行** | Partitioning Step |

#### 1.3.9 复用企业现有 IT 资产

Spring Batch 框架提供多种 **Adapter** 能力，使得企业现有的服务可以方便地集成到批处理应用中，**避免了重新开发，达到复用企业遗留的服务资产**。

> [!warning] 原文笔误标注
> 原文小节编号写作 `.3.7`（缺少前导 `1`），应为 **1.3.7**。

### 1.4 Spring Batch 2.0 新特性

> [!warning] 语料缺失说明
> 原文在 `1.4 Spring Batch 2.0 新特性` 下**直接从 1.4.2 开始**，**1.4.1 缺失**，如实标注。

#### 1.4.2 支持非顺序的 Step

**Spring Batch 2.0 支持条件判断执行 Step 的方式。**

> [!note] 版本对比
> **在 2.0 版本之前，仅支持顺序执行 Step。**

#### 1.4.3 面向 Chunk 处理

**1. Spring Batch 1.X 版本对数据处理默认提供的策略是面向 Item 处理**（序列图参见图 1-5）。

> [!note] 面向 Item 处理
> `ItemReader` 会**返回一个对象（即 Item）** 给 `ItemWriter` 进行处理，Item 的数量为**提交间隔的要求**时提交计算结果。
> **例如：如果提交所要求的 Item 数量为 3 时，`ItemReader` 和 `ItemWriter` 分别会被调用 3 次。**
> **如果要支持回滚场景就需要额外的方法，此时 `mark`、`reset`、`flush` 和 `clear` 就派上了用场。**

**2. Spring Batch 2.0 中支持面向 Chunk 的操作**，**简化了 `ItemReader` 和 `ItemWriter` 接口的复杂度**（面向 Chunk 的操作序列图参见图）。

> [!note] 面向 Chunk 处理（2.0）
> **如果提交间隔是 3 次，那么读操作被调用 3 次，写操作被调用 1 次。读 Item 被汇总到列表中，最终被统一写出。**

| 处理方式 | 提交间隔 = 3 时的调用次数 |
|---|---|
| **面向 Item（1.X）** | `ItemReader` **3 次**，`ItemWriter` **3 次** |
| **面向 Chunk（2.0+）** | 读操作 **3 次**，写操作 **1 次**（读到的 Item 汇总到 List 后统一写出） |

##### 1.4.3.1 增加 ItemProcessor

1. **在 Spring Batch 2.0 之前，Step 只依赖 `ItemReader` 和 `ItemWriter`；在 Spring Batch 2.0 中引入了 `ItemProcessor`（负责业务数据的处理）。**
   - 通常的业务场景需要在**数据写入之前对数据进行处理**；
   - 在 Spring Batch 1.X 版本中，可以使用**组合模式**，通过在**读/写之间加入 `ItemTransformer`** 这一层来实现。
2. **Spring Batch 2.0 版本之后的 Step，将 `ItemTransformer` 重新命名为 `ItemProcessor`，和 `ItemReader` 与 `ItemWriter` 提升为相同的层级。**

> [!note] 命名演进
> `ItemTransformer`（1.X，属于组合模式的一层）→ **`ItemProcessor`（2.0+，与 Reader/Writer 平级）**。

#### 1.4.4 元数据访问

- **Spring Batch 1.X 提供了元数据的增删查改接口 `JobRepository`。**
- **在 Spring Batch 2.X 版本中，新增元数据访问接口 `JobExplorer` 和 `JobOperator`。**

| 版本 | 元数据接口 |
|---|---|
| 1.X | **`JobRepository`**（增删查改） |
| 2.X | 新增 **`JobExplorer`** 和 **`JobOperator`** |

#### 1.4.5 扩展性

1. **Spring Batch 1.X 只能在单个 JVM 中运行，支持任务在单个 JVM 多个线程并发执行。**
   **在 Spring Batch 2.0 增加支持多进程执行任务，包括远程分块和分区两个新功能。**

2. **远程分块（Remote chunking）**

> [!note] 特点
> 远程分块是一个**把 Step 进行技术分割**的工作，**它不需要对处理数据的结构有明确了解**。
> - 任何输入源能够**使用单进程读取并在动态分割后作为"块"发送给远程的工作进程**；
> - 远程进程实现了**监听者模式**，**反馈请求、处理数据，最终将处理结果异步返回**；
> - **请求和返回之间的传输会被确保在发送者和单个消费者之间**；
> - **Spring Batch 在 Spring Integration 顶部实现了远程分块的特性。**

3. **分区（Partitioning）**

> [!note] 特点
> 分区是另一个可选方案，**它需要对数据的结构有一定的了解**，如**主键的范围、待处理的文件的名字**等。
> **优点**：分区中每一个元素的处理器**都能够像一个普通 Spring Batch 任务的单步一样运行**，也**不必去实现任何特殊的或是新的模式**，来让它们能够**更容易配置与测试**。
> **分区理论上比远程分块更有扩展性**，因为**分区并不存在从一个地方读取所有输入数据并进行序列化的瓶颈**。

**在 Spring Batch 2.0 中有两个接口支持分区：**

| 接口 | 职责 |
|---|---|
| **`PartitionHandler`** | **知道执行结构**——它需要将请求发送到远程步骤，并使用**任何可以使用的网格或是远程技术**收集计算结果。`PartitionHandler` 是一个 **SPI**，它和 Spring Batch 通过 **`TaskExecutor`** 为**本地执行**提供了一个**外部实现方式**。**在需要进行有大量 I/O 操作的并发处理时，这个功能是很有用的** |
| **`StepExecutionSplitter`** | 分区拆分（与 `PartitionHandler` 配合） |

> [!info] 远程分块 vs 分区（对比结论）
> - **远程分块**：不需要了解数据结构，单点读 + 动态分块发给远程 worker，**瓶颈在"单点读 + 序列化"**；
> - **分区**：**需要**了解数据结构（主键范围/文件名），每个分区像普通 Step 一样跑，**无单点读瓶颈，扩展性更好**。

#### 1.4.6 可配置性

- **Spring Batch 1.X 没有独立的命名空间**，所有批处理的配置需要作为 **Spring 的配置项**；
- **Spring Batch 2.X 版本中增加了批处理的命名空间**，简化了配置操作，对应的 **XSD** 可以通过
  **`http://www.springframework.org/schema/batch/spring-batch-2.2.xsd`** 访问获取。

> [!warning] 原文笔误标注
> 原文 URL 写作 `http://www.springframework.Org/schema/batch/spring-batch-2.2.xsd i方问获取`——`Org` 应为 `org`，且"访问"二字被插入乱码 `i方问`。此处按正确形式还原并标注。

### 1.5 Spring Batch 2.2 新特性

相对于 Spring Batch 2.0 系列，**Spring Batch 2.2.X 系列提供了如下新的特性**：

| # | 新特性 |
|---|---|
| (1) | 支持 **Spring Data 集成** |
| (2) | 支持 **Java 配置** |
| (3) | **重试模块（Spring Retry）重构** |
| (4) | **作业参数变化（Job Parameters）** |

## 第 3 章 Spring Batch 基本概念

> [!abstract] 本章主线
> **通过 `JobLauncher` 可以启动 Job，启动 Job 时需要从 `JobRepository` 获取存在的 `JobExecution`；当前运行的 Job 及 Step 的结果及状态会保存在 `JobRepository` 中。**
> 本章给出 Spring Batch 中用到的**主要领域对象**：**命名空间 → Job（Instance/Parameters/Execution）→ Step（StepExecution）→ ExecutionContext → JobRepository（九张表）→ JobLauncher → ItemReader / ItemProcessor / ItemWriter**。

> [!note] 领域对象全景（三级身份体系是核心）
> `Job`（配置）→ 执行产生 `JobInstance`（由 **JobName + JobParameters** 区分）→ 每次执行产生一个 `JobExecution` → 每个 Step 执行产生 `StepExecution` → 状态存在 `ExecutionContext` → 全部元数据落 `JobRepository`。

### 3.1 命名空间

原文仅有标题，**未展开具体内容**；命名空间的实际配置详见第 4 章。此处如实标注。

### 3.2 Job

1. **批处理作业 Job 由一组 Step 组成，同时是作业配置文件的顶层元素。**
   - 每个作业有**自己的名字**；
   - 可以定义 **Step 执行的顺序**；
   - 以及定义**作业是否可以重启**。
   - Job 的主要属性参见图 3-2。
2. **Job 执行的时候会生成一个 `JobInstance`（作业实例）**，`JobInstance` 包含**执行 Job 期间产生的数据以及 Job 执行的状态信息**等；
   **`JobInstance` 通过 `Job Name`（作业名称）和 `Job Parameter`（作业参数）来区分**；
   **每次 Job 执行的时候都有一个 `JobExecution`（作业执行器）**，负责具体 job 的执行。
   Job、`JobInstance` 和 `JobExecution` 三者的关系参见图 3-3。

> [!info] 建议复习原书图表：图 3-2 Job 的主要属性 / 图 3-3 Job、JobInstance、JobExecution 三者关系
> 核心结论：**Job 是静态配置；JobInstance 是"Job + 参数"确定的一次逻辑执行；JobExecution 是真正的一次运行尝试**。区分三者的关键在于**参数**——参数不同就是不同的 Instance。

#### 3.2.1 Job Instance

1. **`JobInstance`（作业实例）是一个运行期的概念，Job 每执行一次都会涉及一个 `JobInstance`。**
   `JobInstance` 来源可能有两种：
   - **一种是根据设置的 Job Parameters 从 `JobRepository`（作业仓库）中获取一个**；
   - **如果根据 Job Parameters 从 Job Repository 没有获取到 Job Instance，则新创建一个新的 Job Instance。**
2. Spring Batch 框架提供的数据库脚本完成数据库的初始化，**数据库脚本位置存放在 `spring-batch-core-2.2.1.RELEASE.jar\org\springframework\batch\core` 目录下**，**针对不同的数据库提供了不同的脚本**。
3. 执行三次产生的 Job Instance 和 Job Execution（原文引用图，参见图 3-x）。
4. **小结（4 条，必须背）：**

| # | 结论 |
|---|---|
| ① | **第一次执行 Job 时候，会创建一个新的 `JobInstance` 和新的 `JobExecution`** |
| ② | **每次执行 Job 的时候，都会创建一个新的 `JobExecution`** |
| ③ | **已经完成的 `JobInstance`，不能被重新执行** |
| ④ | **在同一时刻，只能有一个 `JobExecution` 可以执行同一个 `JobInstance`** |

#### 3.2.2 Job Parameters

1. **`JobParameters` 共支持四种类型的参数**，数据类型分别是 **`String`、`Date`、`Long`、`Double`**。
   同时 Spring Batch 框架提供了 **`JobParametersBuilder`** 来构建参数。
   **`JobParameters` 对应的数据库表是：`BATCH_JOB_EXECUTION_PARAMS`。**

> [!warning] 易错点
> **`Job Name` 和相同的参数一样的情况下执行 Job，会发生错误。**
> 即：同一个 Job 名 + 同一组参数 → 同一个 `JobInstance`；已完成则不可再执行。

#### 3.2.3 Job Execution

1. **`JobExecution` 表示 Job 执行的句柄**；根据上面的描述可知，**一次 Job 的执行可能成功也可能失败**。**只有 `JobExecution` 执行成功后，对应的 `JobInstance` 才会被完成**。
2. **`JobExecution` 对应表 `BATCH_JOB_EXECUTION`。**

### 3.3 Step

1. **Step 表示作业中的一个完整步骤，一个 Job 可以由一个或者多个 Step 组成。**
   Step 包含**一个实际运行的批处理任务中的所有必需的信息**。
   Step 可以非常简单（比如打印 HelloWorld 信息），也可以非常复杂——**Step 的复杂程度通常是由业务决定的**。

2. **数量关系（3 条）：**

| 关系 | 说明 |
|---|---|
| 一个 Job 可以拥有**一到多个 Step** | — |
| 一个 Step 可以拥有**一到多个 `StepExecution`** | **当一个 Step 执行失败，下次重新执行该任务的时候，会为该 Step 重新生成一个 `StepExecution`** |
| 一个 `JobExecution` 可以拥有**一到多个 `StepExecution`** | 当一个 Job 由多个 Step 组成时，**每个 Step 执行都会生成一个新的 `StepExecution`**，则一个 `JobExecution` 会拥有多个 `StepExecution` |

#### 3.3.1 Step Execution

1. **`StepExecution` 是 Step 执行的句柄。一次 Step 执行可能成功也可能失败。**
   示例中的 `billJob` 只有一个 Step，**作业步执行器对应的表是 `BATCH_STEP_EXECUTION`**。
2. **Step 的执行过程是由 `StepExecution` 类的对象所表示的**，包括：

| 内容 | 说明 |
|---|---|
| 每次执行所对应的 **step** | — |
| **`JobExecution`** | 所属的执行 |
| 相关的**事务操作**（例如提交与回滚） | — |
| **开始时间、结束时间** | — |

> [!note] 关键：ExecutionContext
> 此外**每次执行 step 时还包含一个 `ExecutionContext`，用来存放开发者在批处理运行过程中所需要的任何信息**，例如**用来重启的静态数据与状态数据**。

### 3.4 Execution Context

1. **`ExecutionContext` 是 Spring Batch 框架提供的持久化与控制的 key/value 对**，能够让开发者在 **`StepExecution` 或 `JobExecution` 中保存需要进行持久化的状态**。
2. **框架会每次 commit 后记录当前的提交记录数以及读的记录数**，这样**当 Step 发生错误时，下次重启 Job 会根据 `ExecutionContext` 中的数据恢复状态，保证继续从上次失败的点重新执行**。

**`ExecutionContext` 分为两类：**

| 类型 | 对应表 |
|---|---|
| **Job Execution 的上下文** | **`BATCH_JOB_EXECUTION_CONTEXT`** |
| **Step Execution 的上下文** | **`BATCH_STEP_EXECUTION_CONTEXT`** |

> [!note] 两类上下文之间的关系（3 条）
> ① **一个 `JobExecution` 对应一个 Job Execution 的上下文**；
> ② **每个 `StepExecution` 对应一个 Step Execution 上下文**；
> ③ **同一个 Job 中的 `StepExecution` 共用 Job Execution 的上下文**。
>
> **因此：如果同一个 Job 的不同 Step 间需要共享数据时，则可以通过 Job Execution 的上下文来共享数据。**

### 3.5 Job Repository

> [!warning] 语料结构说明
> 原文**没有 3.5 的正文标题**，直接从 **3.5.1** 开始，此处如实标注。

#### 3.5.1 Job Repository Schema

原文仅有标题，**内容缺失**（应为元数据表结构图示），如实标注。

#### 3.5.2 配置 Memory Job Repository

- **`JobRepository` 用来存储 Job 执行期的元数据，并提供两种默认实现**：
  - **一种是存放在内存中**，默认实现类为 **`MapJobRepositoryFactoryBean`**；
  - **另一种是存入在数据库中**。
- **通常在测试阶段可以使用基于内存的方式。**

#### 3.5.3 配置 DB Job Repository

1. 使用数据库的仓库时，**需要首先根据 Spring Batch 框架提供的数据库脚本完成数据库的初始化**，
   **数据库脚本位置存放在 `spring-batch-core-2.2.1.RELEASE.jar\org\springframework\batch\core` 目录下**，针对不同的数据库提供了不同的脚本，
   **本书需要初始化文件：`schema-mysql.sql`**。
2. **Job Repository 数据库配置方式**（原文引用配置清单）。

> [!note] 关键属性
> **属性 `isolation-level-for-create` 定义创建 `JobExecution` 时候的事务隔离级别，避免多个 `JobExecution` 执行一个 `JobInstance`。**

#### 3.5.4 数据库

**Spring Batch 框架进行元数据管理共有九张表，其中有三张表（后缀为 `SEQ`）是用来分配主键的。** 九张表分别是：

##### 3.5.4.1 `BATCH_JOB_INSTANCE`

##### 3.5.4.2 `BATCH_JOB_EXECUTION_PARAMS`

##### 3.5.4.3 `BATCH_JOB_EXECUTION`

##### 3.5.4.4 `BATCH_STEP_EXECUTION`

##### 3.5.4.5 `BATCH_JOB_EXECUTION_CONTEXT`

##### 3.5.4.6 `BATCH_STEP_EXECUTION_CONTEXT`

> [!warning] 语料缺失与笔误标注
> ① 原文六个表的小节**均只有标题、无表结构说明**，且**只列出了 6 张表名**，与"共九张表（其中三张后缀为 SEQ）"的说法**在数量上不完整**（9 - 6 = 3 张 SEQ 表未列出表名），此处如实标注缺失；
> ② 原文 `3.5A5` 编号错误，应为 **3.5.4.5**。

> [!note] 九张表的构成（按原文推断）
> 6 张业务表（`BATCH_JOB_INSTANCE`、`BATCH_JOB_EXECUTION_PARAMS`、`BATCH_JOB_EXECUTION`、`BATCH_STEP_EXECUTION`、`BATCH_JOB_EXECUTION_CONTEXT`、`BATCH_STEP_EXECUTION_CONTEXT`）+ **3 张 SEQ 主键分配表**（原文未给出表名）。

### 3.6 Job Launcher

1. **`JobLauncher`（作业调度器）是 Spring Batch 框架基础设施层提供的运行 Job 的能力。**
   **通过给定的 Job 名称和作业参数 `JobParameters`，可以通过 `JobLauncher` 执行 Job。**
   **通过 `JobLauncher` 可以在 Java 程序中调用批处理任务，也可以在命令行或者其他框架（如定时调度框架 `Quartz`）中调用批处理任务。**
   **Spring Batch 框架提供了 `JobLauncher` 的简单实现 `SimpleJobLauncher`。**

> [!info] 与外部系统的交互
> **批处理应用可通过 `JobLauncher` 和外部系统交互，通常情况下外部系统可同步也可异步调用批处理应用。**
> **批处理应用本身可以访问外部的资源，例如数据库、文件、消息队列等。**

### 3.7 ItemReader

- **`ItemReader` 是 Step 中对资源的读处理。**
- Spring Batch 框架已经提供了多种类型的读实现，包括**对文本文件、XML 文件、数据库、JMS 消息等读的处理**。
- 直接使用框架提供的读组件可以快速完成批处理应用的开发和搭建。
- 同时框架提供了较好的**复用和扩展机制**，可以**复用现有的读服务**或者**快速实现自定义的读组件**。

### 3.8 ItemProcessor

- **`ItemProcessor` 阶段表示对读取的数据进行处理**，开发者可以实现自己的业务操作来对数据进行处理。
- **业务操作需要实现 `ItemProcessor` 接口**（接口定义参见代码清单 3-14）。

> [!note] 接口语义（关键）
> - **参数 `item` 是 `ItemReader` 读取的数据**；
> - **返回值 `O` 是交给 `ItemWriter` 写的数据**，在 `process` 方法中**可以修改读到的数据的值**；
> - **如果返回值是 `null`，表示忽略这次的数据**（即该条记录被过滤掉，不会进入 Writer）。

### 3.9 ItemWriter

- **`ItemWriter` 是 Step 中对资源的写处理。**
- Spring Batch 框架已经提供了多种类型的写实现，包括**对文本文件、XML 文件、DB 等写的处理**。
- 直接使用框架提供的写组件可以快速完成应用的开发和搭建。
- 同时框架提供了较好的**复用和扩展机制**，可以**复用现有的写服务**或者**快速实现自定义的写组件**。

## 第 4 章 配置作业 Job

> [!abstract] 本章主线
> 配置层围绕 `<job>` 元素展开：**属性**（`id` / `job-repository` / `incrementer` / `restartable` / `parent` / `abstract`）与**子元素**（`step` / `split` / `flow` / `decision` / `listeners` / `validator`）；
> 进阶是 **`Step Scope` + Late Binding**（把运行期的 `jobParameters` 注入到配置中）；运行层是 **`JobLauncher` / `JobExplorer` / `JobOperator`** 三接口，以及**命令行、定时任务、Web 三种集成方式**与**停止 Job 的两种途径**。

### 4.1 基本配置

**1. Job 的主要属性：**

| 属性 | 作用 |
|---|---|
| **`id`** | 作业**唯一标识** |
| **`job-repository`** | 定义**作业仓库** |
| **`incrementer`** | **作业参数递增器** |
| **`restartable`** | **作业是否可以重启** |
| **`parent`** | 指定该作业的**父作业** |
| **`abstract`** | 定义作业**是否抽象** |

**2. Job 的主要子元素：**

| 子元素 | 作用 |
|---|---|
| **`step`** | 定义**作业步** |
| **`split`** | 定义**并行作业步** |
| **`flow`** | 引用**独立定义的作业流** |
| **`decision`** | 定义作业步执行的**条件判断器**，用于判断后续执行的作业步 |
| **`listeners`** | 定义**作业拦截器** |
| **`validator`** | 定义**作业参数校验器** |

> [!info] 建议复习原书图表：图 4-4 Job 子元素的 Schema 定义
> 核心结论：**Job 的编排能力全部来自这 6 个子元素**——顺序（`step`）、并行（`split`）、复用（`flow`）、分支（`decision`）、横切（`listeners`）、入参把关（`validator`）。

#### 4.1.1 重启 Job

1. **`restartable` 可以定义 Job 是否可以重启。默认情况下 Job 是可以重启的。**

> [!warning] 易错点（高频）
> **需要注意的是，即使配置了 Job 可以重新启动，仍需要保证 `JobInstance` 的状态一定不能为 `"COMPLETED"` 状态。**
> **重新启动不支持重启的 Job，会得到代码清单 4-2 中的异常信息**（原文未给出异常全文，如实标注）。

#### 4.1.2 Job 拦截器

1. Spring Batch 框架**在 job 执行阶段提供了拦截器**，使得在 job 执行前后能够加入自定义的业务逻辑处理。
   **Job 执行阶段拦截器需要实现接口：`org.springframework.batch.core.JobExecutionListener`。**

> [!warning] 原文笔误标注
> 原文写作 `org.springframework.batch.JobExecutionListener`（缺少 `.core`），与 3.x 包名不符，应为 **`org.springframework.batch.core.JobExecutionListener`**。

2. **通过属性 `listeners` 可以为 Job 指定拦截器列表**，拦截器**可以一个或者多个**；如有多个，**拦截器执行顺序为配置文件中定义的顺序**。

3. Spring Batch 框架**默认提供 `JobExecutionListener` 的实现**：

| 实现类 | 功能 |
|---|---|
| **`CompositeJobExecutionListener`** | **拦截器组合器，支持配置一组拦截器** |
| **`JobExecutionListenerSupport`** | **拦截器空实现，让开发者快速实现关心的业务操作** |

4. **拦截器异常**

> [!warning] 风险
> **拦截器方法如果抛出异常会影响 Job 的正常执行**，所以在执行自定义的拦截器时候，**需要考虑对拦截器发生的异常做处理，避免影响业务**。
> **如果拦截器发生异常，会导致 Job 执行的状态为 `"FAILED"`。**

5. **执行顺序**

> [!note] 顺序规则
> **定义多个拦截器时，`before` 方法按照 listener 定义的顺序执行，`after` 方法按照相反的顺序执行。**

6. **Annotation**

Spring Batch 框架提供了 Annotation 机制，**可以不实现接口 `JobExecutionListener`，直接通过 Annotation 的机制定义拦截器**。
为 `JobExecutionListener` 提供的 Annotation 有（原文列举了机制但**未列出具体注解名**，如实标注缺失）。

#### 4.1.3 Job Parameters 校验

1. 开发者可以**自定义实现参数校验器**（需要实现接口：**`org.springframework.batch.core.JobParametersValidator`**）**或者使用框架已经提供的校验组件类**。

2. Spring Batch 框架**默认提供了 `JobParametersValidator` 的实现**：

| 实现类 | 功能 |
|---|---|
| **`CompositeJobParametersValidator`** | **参数校验组合器，支持配置一组参数校验类** |
| **`DefaultJobParametersValidator`** | **参数校验默认实现类，支持必输校验和可选校验** |

3. **通过属性 `validator` 定义参数校验实现类。**

> [!note] 配置要点
> - **通过关键字 `requiredKeys` 定义必须输入的参数 `date`**；
> - **通过关键字 `optionalKeys` 定义可以选择输入的参数 `name`**。
>
> **执行该 job 时，必须输入 `date` 参数，最多输入 `date`、`name` 两个参数。任何其他的参数名字都会导致参数校验不通过。**

4. **在执行 Job 时候，可以通过 `JobParametersBuilder` 构造作业参数。**

#### 4.1.4 Job 抽象与继承

1. Spring Batch 框架**支持抽象的 Job 定义和 Job 的继承特性**。通过定义抽象的 Job 可以**将 Job 的共性进行抽取，形成父类的 Job 定义**（父 job 通常具有较多的共性）；然后**各个具体的 Job 可以继承父类 Job 的特性，并定义自己的属性**。

> [!note] 两个开关
> **通过 Job 的属性 `abstract` 可以定义抽象的 Job，通过属性 `parent` 可以指定当前 Job 的父 Job。**

2. **父不能被实例化、子可以继承父的所有特性，甚至可以覆写掉父中的特性。**

3. **抽象 Job**
   **通过 `abstract` 属性可以指定 Job 为抽象的 Job。抽象的 job 不能被实例化，只能作为其他 Job 的父。**
   **通常可以在抽象 Job 中定义全局性的配置，供子 Job 使用。**

4. **继承 Job**
   ① **通过 `parent` 属性可以指定当前 Job 的父类**，子类 Job **具有父类中定义的所有属性能力**。子类继承时候，**可以从抽象 Job 继承，也可以从普通的 Job 中继承**。
   ② 场景举例：**所有的 Job 都希望拦截器 `sysoutListener` 能够执行，而拦截器 `sysoutAnnotationListener` 则由每个具体的 Job 定义是否执行**——通过抽象和继承属性可以完成上面的场景。

5. **merge 列表**

> [!warning] 关键开关
> ① **如果父子中均定义了拦截器，则可以通过设置 `merge` 属性为 `true` 对拦截器列表合并**；
> ② **如果设置 `merge` 属性为 `false`，则子类中定义的拦截器直接覆盖掉父类中定义的拦截器。**
>
> 通过抽象和继承的特性可以方便地对 Job 进行共性抽取和 Job 的复用。

### 4.2 高级特性

#### 4.2.1 Step Scope

1. **Scope 用来声明 IOC 容器中对象的存活空间，在该对象不再处于这些 Scope 的限定范围之后，容器通常会销毁这些对象。**

2. **Step Scope 是 Spring Batch 框架提供了自定义的 Scope**，将 Spring Bean 定义为 Step Scope，**支持 Spring Bean 在 Step 开始的时候初始化，在 Step 结束的时候销毁 Spring Bean**，**将 Spring Bean 的生命周期与 Step 绑定**。

3. **在 Spring Batch 框架中，Step Scope 会自动被注册到 Spring 上下文中**；**如果没有使用 Spring 的配置文件，需要显式地声明 Step Scope**。

> [!note] 用法
> **通过属性 `scope="step"` 来定义 `csvItemReader` 的生命周期和 Step 绑定。**

> [!warning] 原文笔误标注
> 原文写作 `Scope=nStep”`（`n` 与中文引号混入），应为 **`scope="step"`**。

#### 4.2.2 属性 Late Binding

1. Spring Batch 框架可以**通过属性后绑定的技术，支持在运行期获取属性的值**。
   框架通过**特定的表达式**支持为 Job 或者 Step 关联的实体使用后绑定技术。
   **在 Step Scope 中 Spring Batch 框架提供的可以使用的实体包括：`jobParameters`、`jobExecutionContext`、`stepExecutionContext`。**

> [!note] 三个可用实体（必背）
> - **`jobParameters`**
> - **`jobExecutionContext`**
> - **`stepExecutionContext`**

2. **实现了在运行期指定需要执行的文件名的功能。**

> [!info] 对比
> - 原文注释指出：**第 5 行：开发期直接使用指定的文件名，不友好。**
> - **通过使用后绑定技术，避免在配置文件中使用硬编码的方式指定读取的配置文件，可以直接在运行期使用 Job 传入的参数。**

### 4.3 运行 Job

1. Spring Batch 框架提供**一组执行 Job 的接口 API**，包括 **`JobLauncher`、`JobExplorer` 和 `JobOperator`** 三个操作 Job 的接口：

| 接口 | 职责 |
|---|---|
| **`JobLauncher`** | **最常用的作业调度器**，通过给定的 **Job Name 和 Job Parameters** 可以执行 Job |
| **`JobExplorer`** | 主要负责**从 `JobRepository` 中获取执行的信息**：获取作业实例、获取作业执行器、获取作业步执行器、获取正在运行的作业执行器、获取作业列表等操作 |
| **`JobOperator`** | **包含了 `JobLauncher` 和 `JobExplorer` 中的大部分操作** |

2. **`JobLauncher`**：通过 `JobLauncher` 执行 Job 时，**Job 执行的状态信息通过 `JobRepository` 持久化到数据库中**。

3. **`JobExplorer`**：主要负责从 `JobRepository` 中获取执行的信息（同上表）。

4. **`JobOperator`**：包含了 `JobLauncher` 和 `JobExplorer` 中的大部分操作，**即包括从 `JobRepository` 中查询作业状态信息，同时包含执行 Job 的操作**。

> [!warning] 原文笔误标注
> 原文 "JobEexplorer" 多一个 `e`，应为 `JobExplorer`。

#### 4.3.1 调度作业

**外部系统如何通过 `JobLauncher` 来调度作业：`JobLauncher` 支持对作业的同步、异步两种调用模式。**

##### 4.3.1.1 同步异步

1. **默认情况下，`JobLauncher` 的 `run` 操作通过同步方式调用 Job**，**任何调用 Job 的客户端需要等待 Job 的执行结果返回后才能结束**。

**同步操作的权衡：**

| 方面 | 说明 |
|---|---|
| **优势** | 作业一旦执行完毕，**调用客户端能够立刻收到返回值** |
| **缺点** | **等待**。如果 Job 作业执行时间太长，会导致 **Web 容器中的大量线程被批处理作业 hold 住，无法为其他类型的请求服务，严重影响服务器的性能和吞吐量**。此时使用**异步调用** |

2. **如果客户端需要知道作业的执行结果，建议经过一段时间后，主动查询当前作业的执行情况。**
   **配置异步调用的 `JobLauncher` 只需要增加属性 `taskExecutor`，该属性表示当前执行的线程池。**

##### 4.3.1.2 Job 与外界系统

在实际的 Job 使用场景中，**标准 Web 应用、定时任务调度器、命令行**等都可能触发不同的 Job 操作。

#### 4.3.2 命令行执行

1. Spring Batch 框架**提供通过命令行方式执行 Job 的入口，通过命令行的方式可以在一个单独的 JVM 中执行批处理作业**。
   通过命令行的方式**可以手动触发，也可以定义自动任务通过脚本的方式执行批处理作业**。
   **Spring Batch 框架提供的命令行执行类：`org.springframework.batch.core.launch.support.CommandLineJobRunner`。**

2. **参数说明：**

| 参数 | 说明 |
|---|---|
| **① `jobPath`** | `CommandLineJobRunner` **默认使用 `ClassPathXmlApplicationContext` 从当前的 classpath 中加载配置文件**；**可以通过写前缀的方式更改加载器**，例如使用 **`file:./job.xml`** 方式，表示使用**当前目录下面的 `job.xml` 文件** |
| **② `options`** | 可选的参数，**支持的参数包括 `-restart`、`-stop`、`-abandon`、`-next`** |
| **③ `jobIdentifier`** | **作业的名字**（正常执行一个 Job 时，需要传入 Job 的名字，即 Spring 配置文件中配置 Job 的 **Bean ID**），**或者是 job execution 的 id**（当使用 `-restart`、`-stop`、`-abandon` 时，需要传入 **job execution 的 id**） |
| **④ `jobParameters`** | 作业参数**可以有 0 到多个**，其支持的类型为 **`String`、`Date`、`Long`、`Double`** |

3. **获取作业退出状态**

> [!note] 退出状态机制
> 通过 `CommandLineJobRunner` 在命令行中执行 Job 同样可以获取 Job 执行的退出状态 **`ExitStatus`**，**默认情况下 Job 的退出状态 `ExitStatus` 和 Job 的批处理状态 `BatchStatus` 一致**。
> `CommandLineJobRunner` 的退出状态值由类 **`org.springframework.batch.core.launch.support.SimpleJvmExitCodeMapper`**（实现接口：**`org.springframework.batch.core.launch.support.ExitCodeMapper`**）处理。
>
> **可以通过重新实现接口 `ExitCodeMapper` 来自定义作业的退出状态**——例如通过自定义退出状态类，可以实现**正常完成状态退出为 1，失败为 2，停止为 3，其他为 4**。
> 需要在配置文件中定义上面的实现。

4. **依赖装配方式**

> [!warning] 易错点
> **在使用 `CommandLineJobRunner` 进行命令行执行过程中，Spring 对 `CommandLineJobRunner` 中的依赖全部使用基于类型的自动装配。**
> 例如 `CommandLineJobRunner` 中的属性 `launcher`，**Spring 会自动基于类型 `JobLauncher` 进行装配**——
> **如果没有 `JobLauncher` 的定义或者有多个定义都会导致错误。**

#### 4.3.3 与定时任务集成

1. **Spring Batch 提供了 Job 的执行能力，其本身不是一个定时的调度框架**，因此**可以将定时调度框架和 Spring Batch 结合起来完成定时作业**。
   **Spring 本身提供了一个轻量级的调度框架 `Spring scheduler`。**

2. **Spring scheduler 使用非常简单，只需要完成 2 步即可完成简单的定时调度功能：**
   - **(1) 定义一个 scheduler，该 scheduler 提供执行定时任务的线程。**
   - **(2) 定义需要定时操作的方法和调度周期。**

3. 配置：**控制台每一秒钟调度一次任务**（原文给出了配置示例，此处按原文描述）。

4. **定时调度类 `SchedulerLauncher` 定义**（原文引用代码清单，内容未在此语料中展开）。

#### 4.3.4 与 Web 应用集成

1. **Spring Batch 可以方便地内嵌在 Web 应用中使用**，这样**批处理作业可以通过 HTTP 协议进行远程的访问**。
   同样**可以在 Web 应用中内嵌定时任务处理框架**，方便在 Web 应用内部通过定时框架调用 Spring Batch 中定义的 Job。

2. Web 应用、Spring Batch 框架和 Spring scheduler 的关系（原文引用图示）。

3~7. **配置步骤**（原文逐条列出，内容未在语料中展开，如实标注）：

| 步骤 | 内容 |
|---|---|
| 3 | 配置 Controller |
| 4 | 配置 MVC 框架 |
| 5 | 配置控制器 |
| 6 | 配置 Spring 容器初始化文件 |
| 7 | `JobLauncherController` 类定义 |
| — | 部署 |

> [!note] 第 5 步的关键两个 Bean
> **`jobLauncher` 和 `jobRegistry`**：
> - **前者负责调用 Job 执行**；
> - **后者定义了 Job 的注册器，`jobRegistry` 存放了所有的 Job 对象，可以根据 Job 的名字获取对应的 Job 对象。**

#### 4.3.5 停止 Job

批处理作业执行过程中，**如果发生了意外需要终止当前执行的 Job**，Spring Batch 框架提供了停止正在运行 Job 的能力：
- **通过接口 `org.springframework.batch.core.launch.JobOperator` 中的 `stop` 方法来实现**；
- 另外**在作业执行过程中，开发人员可以根据业务的需要终止正在运行的 Job，可以在 Job 的业务代码中定义何时终止 Job**。

##### 4.3.5.1 JobOperator 停止 Job

1. **Job 执行期间通过 `org.springframework.batch.core.launch.JobOperator` 的 `stop` 方法停止正在运行的 Job。**
   **`stop` 方法返回 `boolean` 值，表示当前终止消息是否成功发送**；**至于什么时候终止消息，则由 Spring Batch 框架决定。**
   **根据具体的作业执行器的 ID 停止 Job。**

> [!warning] stop() 的语义（高频易错）
> **`stop` 方法调用后并没有立刻终止 Job，而是向 Spring Batch 框架发送了终止请求。**
> - **返回值为 `true`：表示当前终止作业的消息已经成功发送**；
> - **返回值为 `false`：表示终止作业的消息发送失败**。
>
> **只有当停止消息发送成功后，并且作业处理进入到 Spring Batch 框架时，才会真正停止正在运行的 Job。**
> **如果业务操作一直运行，会导致停止 Job 会需要很多时间。**

**通过 JMX 方式操作 `JobOperator`：**

Spring 框架同样提供友好的方式**将 Bean 暴露为 JMX 服务**，**仅仅需要在 Spring 配置文件中简单地定义**。
**`JConsole` 提供了简单的执行 JMX 服务的入口**，**一旦 `JobOperator` 定义为 JMX 服务后，就可以通过 `JConsole` 的方式操作对应的 `stop`**。

> [!note] 服务名
> **将对象 `jobOperator` 暴露为 JMX 服务，定义服务名称为：`"com.juxtapose.example:name=jobOperator"`。**

> [!warning] 原文笔误标注
> ① `org.springframework.batch.core.launchJobOperator` 缺少 `.`，应为 `org.springframework.batch.core.launch.JobOperator`；
> ② JMX 服务名示例原文结尾为中文引号 `''`（前半为英文 `"`），不配对。

##### 4.3.5.2 业务停止 Job

1. `JobOperator` 提供停止 Job 能力，**通过 `JobOperator` 可以在作业外部**（如 JMX 控制台，或者外部独立的进程中）**终止 Job**。
   **Spring Batch 框架同样提供了在作业步执行期间终止任务的能力**——**通过 `StepExecution` 中的 `setTerminateOnly` 操作可以终止正在运行的任务**。
   **`StepExecution.setTerminateOnly()` 会发送一个停止消息给框架**，**一旦 Spring Batch 框架接收到停止消息，并且框架获取作业的控制权，Spring Batch 框架会自动终止作业**。

2. **在通过业务操作终止任务操作时，不要在读、处理、写的业务逻辑中终止任务，以尽量保证业务操作的完整性。**

> [!tip] 正确做法
> **Spring Batch 框架提供了丰富的拦截器机制，可以在拦截器中执行任务的终止**——**例如在 `ItemReadListener` 中的 `beforeRead()` 中终止任务**。
> （原文引用代码清单 4-38「作业步中配置业务停止拦截器」，内容未在语料中展开。）

## 第 5 章 配置作业步 Step

> [!abstract] 本章主线
> **Step 表示作业中的一个完整步骤，一个 Job 可以由一个或者多个 Step 组成。Step 包含了一个实际运行的批处理任务中所有必需的信息。**
> **Step 的声明使用 `step` 元素声明，每个 Step 由 `tasklet` 元素描述具体的作业**——`tasklet` 可以是**自定义业务**（实现接口 `org.springframework.batch.core.step.tasklet.Tasklet`），**也可以使用 `chunk` 元素描述面向块的业务处理**，**一个典型的 chunk 包含 read、process 和 write 三个操作**。
> 复习重点：**Tasklet 取向的重启/事务/回滚/多线程**，与 **Chunk 取向的 `commit-interval` / skip / retry / 完成策略 / 事务队列 / 五类拦截器**。

### 5.1 配置 Step

**Step 的主要属性定义和元素定义**（原文引用图示/清单，具体属性表未在语料中完整展开，如实标注）。

#### 5.1.1 Step 抽象与继承

1. **通过 Step 的属性 `abstract` 可以定义抽象的 Step（抽象的 Step 不能被实例化执行）**，**通过属性 `parent` 可以指定当前 Step 的父 Step**。

2. **抽象 Step**：**通常可以在抽象 Step 中定义全局性的配置，供子类使用。**

3. **继承 Step**：
   - **如果子类和父类都定义了相同的属性值，以子类中定义的为准。**
   - **非抽象 Step 也可以被继承。**

#### 5.1.2 Step 执行拦截器

1. Spring Batch 框架**在 Step 执行阶段提供了拦截器**，使得在 Step 执行前后能够加入自定义的业务逻辑。
   **Step 执行阶段拦截器接口：`org.springframework.batch.core.StepExecutionListener`。**

> [!note] 关键返回值
> **`ExitStatus`，表示当次作业步执行后的退出状态。**

2. **系统实现**：Spring Batch 框架**默认提供 `StepExecutionListener` 的实现**（原文未列出具体类名，如实标注）。

3. **拦截器异常**

> [!warning] 影响范围
> **拦截器方法如果抛出异常会影响 Step 的执行**，所以在执行自定义的拦截器时候，**需要考虑对拦截器发生的异常做处理，避免影响业务**。
> **如果拦截器发生异常，会导致 Step 执行的状态为 `"FAILED"`；作业的状态同样为 `"FAILED"`。**

4. **执行顺序**

> [!note] 顺序规则
> 在配置文件中可以配置多个 listener，**拦截器之间的执行顺序按照 listener 定义的顺序执行**。
> **`before` 方法按照 listener 定义的顺序执行，`after` 方法按照相反的顺序执行。**

5. **Annotation**：Spring Batch 框架提供了 Annotation 机制，**可以不实现接口 `StepExecutionListener`，直接通过 Annotation 的机制定义拦截器**（原文未列出具体注解名，如实标注缺失）。

6. **merge 属性**

> [!info] 场景
> 假设有这样一个场景：**所有的 Step 都希望拦截器 `sysoutListener` 能够执行，而拦截器 `sysoutAnnotationListener` 则由每个具体的 Step 定义是否执行**——通过抽象和继承属性可以完成上面的场景。
> **通过 `merge` 属性，可以与父类中的拦截器配置进行合并，表示在 `subChunkStep` 中有两个拦截器会同时工作。**

### 5.2 配置 Tasklet

**`tasklet` 元素定义任务的具体执行逻辑，执行逻辑可以自定义实现，也可以使用 Spring Batch 的 Chunk 操作**（提供了标准的**读、处理、写**三步操作）。

#### 5.2.1 重启 Step

1. 批处理作业框架**需要支持任务重新启动**——批处理作业处理数据发生错误时，**在数据修复后需要能够将当前的任务实例执行完毕**。

2. **Spring Batch 框架支持状态为非 `"COMPLETED"` 的 Job 实例重新启动**，**Job 实例重启的时候，会从当前失败的 Step 重新开始执行**，同时**可以通过 `start-limit` 属性控制任务启动的次数**。

> [!warning] 原文笔误标注
> 原文写作 `非"COMPELETED"`，`COMPELETED` 拼写错误，应为 **`COMPLETED`**。

3. **启动次数限制**

- **默认情况下，作业实例可以无限次地重复启动。**
- 在有些场景下需要限制作业实例的启动次数——**例如在执行任务分区（particular）的 Step 中，需要对分区的 Step 限制启动次数为 1 次，因为在数据错误的情况下，多次重启 Step 没有任何意义。**
- **定义 `startLimitStep` 仅能启动一次，第二次启动的时候会抛出异常。**
- **`start-limit` 默认值是 `Integer.MAX_VALUE`，表示任务可以无限次地启动。**

| 项 | 值 |
|---|---|
| `start-limit` 默认值 | **`Integer.MAX_VALUE`**（无限次启动） |
| 典型定制 | 分区 Step 设为 **1** |

4. **重启已完成的任务**

> [!note] 默认行为与开关
> **默认情况下，Job Instance 重新启动的时候，已经完成的任务不会再次被执行。**
> **仅在某些特殊场景下，已经完成的 Step 在任务重启的时候需要再次执行**，这**可以通过属性 `allow-start-if-complete` 来设置**。

#### 5.2.2 事务

1. **将 Job 的 read、process 和 write 三者有效地控制在一起，保证操作的完整性**；
   **Job 执行期间的元数据状态的持久化同样依赖事务的保证。**

**事务管理器**
1. **声明标准 Spring 方式的事务管理器**；
2. **需要为 tasklet 定义使用的事务管理器。**

**事务属性**（原文列出标题，具体属性项未展开，如实标注）。

> [!note] 可配置维度（见 1.3.3）
> **隔离级别、传播行为、超时设置**等——**支持为每个 tasklet 操作设置细粒度的事务配置**。

#### 5.2.3 事务回滚

1. **在业务处理过程中，包括读、写、处理数据如果发生了异常会导致事务回滚。**
   Spring Batch 框架**提供了发生特定异常不触发事务回滚的能力**——**可以在 tasklet 中通过子元素 `no-rollback-exception-classes` 来定义特定异常**。

> [!info] 配置效果
> **配置发生 `ValidationException` 异常或者其子类异常时，不会触发事务的回滚操作；其他任何类型异常都会导致事务的回滚操作。**

#### 5.2.4 多线程 Step

1. **Job 执行默认情况使用单个线程完成任务的执行。**
   Spring Batch 框架**支持为 Step 配置多个线程**，即**可以使用多个线程并行执行一个 Step**，**可以提高 Step 的处理速度**。
   **使用 tasklet 的属性 `task-executor` 为 Step 定义多线程。**

> [!warning] 隐患提醒（结合第 11 章）
> 多线程 Step 时**绝大多数 `ItemReader`/`ItemWriter` 不是线程安全的**，需要格外注意（见第 11 章）。

#### 5.2.5 自定义 Tasklet

1. **元素 `tasklet` 中可以配置面向 Chunk 的任务，或者是开发者实现自定义的 Tasklet。两种都可以完成业务逻辑的配置。**
   **自定义的 tasklet 需要接口 `org.springframework.batch.core.step.tasklet.Tasklet` 来实现。**

> [!note] 接口要点
> **`execute()` 是接口 `Tasklet` 唯一必须实现的方法**，该方法完成对业务的处理。
> **通过自定义的 `Tasklet` 可以复用开发者已有的企业服务。**

2. **可以通过 tasklet 的属性 `ref` 和属性 `method` 来使用自定义的 Tasklet。**

**Tasklet 系统实现**
- Spring Batch 框架**默认提供了 `Tasklet` 的实现**，分别完成不同功能；在实际应用开发过程中**可以直接使用系统默认的实现，也可以重新实现自己的 `Tasklet`**。
- **Eg：`MethodInvokingTaskletAdapter`**——**定义 adapter，通过 `MethodInvokingTaskletAdapter` 调用对象 `jobRegistry` 的 `getJobNames` 操作。**

> [!warning] 原文笔误标注
> `MethodlnvokingTaskletAdapter` 中的 `ln` 应为 `I`（大写 i），正确写法为 **`MethodInvokingTaskletAdapter`**。

### 5.3 配置 Chunk

**`chunk` 元素定义面向批的处理操作**，Chunk 典型地提供了标准的 **read、process、write** 三种操作；
同时 Spring Batch 框架提供了丰富的读、写组件，包括**对格式化文件的读/写、xml 文件的读/写、数据库的读/写、JMS 消息的读/写**等组件技术。

> [!note] Chunk 元素提供的"功能性以外"的能力（6 类）
> **异常处理、批处理的可靠性、稳定性、异常重入的能力**。具体包括：
> **事务提交间隔、跳过策略、重试策略、读事务队列、批处理完成策略**。

#### 5.3.1 提交间隔

> [!note] 为什么需要
> 批处理作业通常针对大数据量进行处理，**同时框架需要将作业处理的状态实时地持久化到数据库中**。
> **如果读取一条记录就进行写操作或者状态数据的提交，会大量消耗系统资源，导致批处理框架性能度差。**
> **在面向批处理 Chunk 的操作中，可以通过属性 `commit-interval` 设置 read 多少条记录后进行一次提交。**

> [!info] 配置效果
> **设置提交间隔属性 `commit-interval` 为 5，表示每读取 5 条记录后，进行一次写操作，同时将执行的状态数据通过 `JobRepository` 持久化到数据库中。**
> **可以将提交间隔设置的值作为作业中处理的最基本的单元，通过事务管理器保证了操作的一致性。**

> [!warning] 原文笔误标注
> "性能度差"应为"性能极差/非常差"，属原文表述问题。

#### 5.3.2 异常跳过

1. **如果对账文件中有少量的一行或者几行错误格式的记录，在真正进行作业处理的时候，不希望因为几行错误的记录而导致整个作业的失败。**
   **错误记录数太多导致后续的手工修复可能更复杂——此时最好的处理方式是让 job 执行失败，然后修复记录文件重新执行 Job 作业。**

2. **Spring Batch 框架通过属性 `skip-limit`、`skippable-exception-classes`、`skip-policy` 来完成跳过能力：**

| 属性 | 说明 |
|---|---|
| **`skippable-exception-classes`** | 定义**可以对记录跳过的异常**，还可以**定义跳过一组异常**；**如果发生了定义的异常或者子类异常都不会导致作业失败** |
| **`skip-limit`** | **任务处理发生异常时，允许跳过的最大次数** |
| **`skip-policy`** | 当默认的按照次数跳过策略不能满足需求时，可以配置**自定义跳过策略**，**需要实现接口 `org.springframework.batch.core.step.skip.SkipPolicy`** |

3. 配置 Skip（原文引用配置清单，内容未在语料中展开）。

> [!warning] 原文笔误标注
> 原文写作 `skip-limmit`，应为 **`skip-limit`**。

> [!question] 自测
> `skip-limit` 与 `skip-policy` 能否同时配置？原文未明确二者互斥，但 `skip-policy` 的语义是"当默认的按次数跳过策略不能满足需求时"才配——**自定义策略会取代次数策略**。

#### 5.3.3 Step 重试

Spring Batch 框架**提供了任务重试功能、重试次数限制功能、自定义重试策略以及重试拦截器能力**，分别通过下列属性/元素实现：

| 配置 | 作用 |
|---|---|
| **`retryable-exception-classes`** | 定义可重试的异常 |
| **`retry-limit`** | 重试次数限制 |
| **`retry-policy`** | 自定义重试策略 |
| **`cache-capacity`** | 重试缓存容量 |
| **`retry-listeners`** | 重试拦截器 |

#### 5.3.4 Chunk 完成策略

> [!note] 定位
> Spring Batch 框架**除了提供 `commit-interval` 能力外，还提供了 Chunk 完成策略能力**，**通过完成策略可以配置任务的提交时机**。
> **Chunk 完成策略的定义接口为 `org.springframework.batch.repeat.CompletionPolicy`。**
> **通过属性 `chunk-completion-policy` 定义批处理的完成策略。**

> [!warning] 互斥约束（必背）
> **属性 `chunk-completion-policy` 和属性 `commit-interval` 不能同时存在。**

> [!warning] 原文笔误标注
> 原文写作 `CompletionPoIicy`（`PoIicy` 中的 `I` 是大写 i），应为 **`CompletionPolicy`**。

#### 5.3.5 读、处理事务

**读事务队列**

> [!note] **`reader-transactional-queue`**
> **是否从一个事务性的队列读取数据。当 reader 从 JMS 的消息队列获取数据时候，此属性生效，默认值为 `false`。**

| 值 | 语义 |
|---|---|
| **`true`** | 表示**从一个事务性的队列中读取数据**，**一旦发生异常会导致事务回滚，从队列中读取的数据同样会被重新放回到队列中** |
| **`false`**（默认） | 表示**从一个没有事务的队列获取数据**，**一旦发生异常导致事务回滚，消费掉的数据不会重新放置在队列中** |

**处理事务**

> [!note] **`processor-transactional`**：处理数据是否在事务中。

| 值 | 语义 |
|---|---|
| **`true`** | **在一次 Chunk 处理期间将 processor 处理的结果放在缓存中**，**当执行重试或者跳过策略时可以看到缓存中处理的数据**，**在写操作完成前可以重新执行 processor** |
| **`false`** | **在一次 Chunk 处理期间不会将 processor 处理的数据放在缓存中**，即 **processor chunk 执行期间每一条记录仅会执行一次** |

### 5.4 拦截器

1. **Chunk 操作中提供了丰富的拦截器机制**，通过拦截器可以实现额外的控制能力，例如**日志记录、任务跟踪、状态报告、数据传递**等能力。

> [!tip] 设计原则
> **在使用 Spring Batch 的过程中，尽可能地保持业务的简单性，任何额外的处理需要在拦截器中进行功能实现。**

> [!info] 执行顺序（关键）
> **其中读、处理、写三个拦截器没有嵌套关系，三者按照顺序先后执行。** Chunk 拦截器先后执行顺序如下（原文引用图示）：
> **`ChunkListener` → `ItemReadListener` → `ItemProcessListener` → `ItemWriteListener`（`SkipListener` 在抛出跳过定义的异常时触发）。**

#### 5.4.1 ChunkListener

1. **批操作拦截器**，主要操作：**Chunk 执行前、Chunk 执行后**。
2. **默认实现**（原文列出标题，具体类名未展开）。

#### 5.4.2 ItemReadListener

**`ItemReadListener` 在 Chunk 读阶段的拦截器**，可以在**读之前、读之后、读发生异常时候**触发该拦截器。

#### 5.4.3 ItemProcessListener

**`ItemProcessListener` 在 Chunk 处理阶段的拦截器**，可以在**处理之前、处理之后、处理发生异常时**触发该拦截器。

#### 5.4.4 ItemWriteListener

**`ItemWriteListener` 在 Chunk 写阶段的拦截器**，可以在**写之前、写之后、写发生异常时**触发该拦截器。

#### 5.4.5 SkipListener

> [!note] 触发范围（注意）
> **`SkipListener` 在 Chunk 处理阶段抛出跳过定义的异常时触发**——**在 Chunk 的读、处理、写阶段发生的异常都会触发该拦截器。**

## 第 6 章 读数据 ItemReader

> [!abstract] 本章主线
> **批处理通过 `Tasklet` 完成具体的任务，Chunk 类型的 `Tasklet` 定义了标准的读、处理、写的执行步骤。**
> **`ItemReader` 是实现读的重要组件**，Spring Batch 框架提供了丰富的读基础设施来完成各种数据来源的读取功能，**数据来源包括文本文件、Json 格式文件、XML 文件、DB、JMS 消息等**。
> 另一个关键特性是**读数据状态的保存**：**在 Spring Batch 框架内置的 Read 实现中，通过与执行上下文进行读数据的状态交互，可以高效地保证 Job 的重启和错误处理。**

### 6.1 ItemReader

1. **`ItemReader` 是 Step 中对资源的读处理**，Spring Batch 框架已经提供了各种类型的读实现，**包括对文本文件、XML 文件、数据库、JMS 消息等读的处理**。

#### 6.1.1 ItemReader 接口

**所有的读操作需要实现 `org.springframework.batch.item.ItemReader<T>` 接口。**

> [!note] 接口契约（结合 6.7）
> **`ItemReader` 的 `read` 操作需要每次返回一条对象，当没有数据可以读取时需要返回 `null`。**

#### 6.1.2 ItemStream

> [!note] 定位
> **Spring Batch 框架同时提供了另外一个重要的接口 `org.springframework.batch.item.ItemStream`。**
> **`ItemStream` 接口定义了读操作与执行上下文 `ExecutionContext` 交互的能力。**
> **可以将已经读的条数通过该接口存放在执行上下文 `ExecutionContext` 中**（`ExecutionContext` 中的数据**在批处理 commit 的时候会通过 `JobRepository` 持久化到数据库中**），
> **这样到 Job 发生异常重新启动 Job 的时候，读操作可以跳过已经成功读过的数据，继续从上次出错的地点（可以从执行上下文中获取上次成功读的位置）开始读。**

**三个方法：**

| 方法 | 作用 |
|---|---|
| **`open()`** | **根据参数 `executionContext` 打开需要读取资源的 stream**；可以**根据持久化在执行上下文 `executionContext` 中的数据重新定位需要读取记录的位置** |
| **`update()`** | **将需要持久化的数据存放在执行上下文 `executionContext` 中** |
| **`close()`** | **关闭读取的资源** |

> [!warning] 语料缺失说明
> 原文在 6.1.2 之后**直接跳到 6.7**，**6.2 ~ 6.6 缺失**（按其目录推断应为各类具体 Reader：平面文件、JSON、XML、数据库、JMS 等），此处如实标注，不作编造。

### 6.7 服务复用

**`ItemReaderAdapter` 结构关键属性：**

1. **`ItemReaderAdapter` 持有服务对象，并调用指定的操作来完成 `ItemReader` 中定义的 `read` 功能。**

> [!warning] 为什么不能直接用现有服务（核心坑）
> **需要注意的是：`ItemReader` 的 `read` 操作需要每次返回一条对象，当没有数据可以读取时需要返回 `null`；**
> **而现有的服务通常返回一个对象的数组或者 `List` 列表；**
> **因此现有的服务通常不能直接被 `ItemReaderAdapter` 使用**——这需要我们在 **`ItemReaderAdapter` 和现存的服务之间再增加一个 `ServiceAdapter`（服务适配器）** 来完成适配工作。

2. **`ItemReaderAdapter` 通过 `ServiceAdapter` 来完成对现有服务的复用**，**`ServiceAdapter` 通常封装现存的服务**——例如 **POJO、Spring Bean、Spring Remote 服务**等——**满足 `ItemReader` 中定义的 `read` 操作要求**。

**配置 ItemReaderAdapter**

1. 下面是一个已经存在的服务（原文引用代码清单）。
2. **新增类 `CreditBillServiceAdapter`，负责完成 `ExistService` 和 `ItemReader` 之间的适配功能**。
3. **提供新的操作 `nextCreditBill` 来完成服务 `ExistService` 和 `ItemReader` 之间的适配。**

> [!note] 适配模式
> `ExistService`（返回数组/List）→ **`CreditBillServiceAdapter.nextCreditBill()`**（每次返回一条，无数据返回 `null`）→ **`ItemReaderAdapter`** → Step 的读阶段。

### 6.8 自定义 ItemReader

1. **通常只实现接口 `ItemReader` 的读不支持重启**；**为了支持可重启的自定义 `ItemReader`，需要实现接口 `ItemStream`。**

#### 6.8.1 不可重启 ItemReader

只实现 `ItemReader` 接口的读实现（原文列出标题，示例代码未在语料中展开，如实标注）。

#### 6.8.2 可重启 ItemReader

> [!note] 机制
> **为了支持 `ItemReader` 的可重启能力，框架定义了接口 `ItemStream`**，**所有实现接口 `ItemStream` 的组件均支持可重启的能力**。

- **`update` 操作，将当前已经读过的数据位置存放在执行上下文中**；
- **通常 `update` 操作在 chunk 的事务提交后会执行一次，需要手动执行**。

> [!info] 重启验证过程（原文描述）
> **第 13~14 行重新构造一个新的 `RestartableCustomCreditBillItemReader` 对象，模拟重启该 Reader，使用同一上下文执行 `open` 操作。再次执行读操作，这次会在执行的位置来读取数据。**
> **执行上下文中的数据在每次事务提交的时候会保存到数据库中。**

> [!warning] 原文笔误标注
> 原文写作 `RestartableCustomCreditBillltemReader`（`ltemReader` 中是大写 i），应为 **`RestartableCustomCreditBillItemReader`**。

### 6.9 拦截器

1. **Spring Batch 框架在 `ItemReader` 执行阶段提供了拦截器**，使得在 `ItemReader` 执行前后能够加入自定义的业务逻辑。
   **`ItemReader` 执行阶段拦截器接口：`org.springframework.batch.core.ItemReadListener<T>`。**

#### 6.9.1 拦截器接口

原文列出标题，**接口方法清单未在语料中展开**；按 5.4.2 的描述，其触发点为**读之前、读之后、读发生异常时**。

#### 6.9.2 拦截器异常

> [!warning] 影响
> **拦截器方法如果抛出异常会影响 Job 的执行**，所以在执行定义的拦截器时候，**需要考虑对拦截器发生的异常做处理，避免影响业务**。
> **如果拦截器发生异常，会导致 Job 执行的状态为 `"FAILED"`。**

> [!warning] 原文笔误标注
> "耑要考虑"应为"需要考虑"。

#### 6.9.3 执行顺序

> [!note] 顺序规则
> **在配置文件中可以配置多个 `ItemReadListener`，拦截器之间的执行顺序按照 `listeners` 定义的顺序执行。**
> **`beforeRead` 方法按照 listener 定义的顺序执行，`afterRead` 方法按照相反的顺序执行。**

#### 6.9.4 Annotation

Spring Batch 框架提供了 Annotation 机制，**可以不实现接口 `ItemReadListener`，直接通过 Annotation 的机制定义拦截器**（原文未列出具体注解名，如实标注缺失）。

#### 6.9.5 属性 Merge

原文列出标题，**内容未在语料中展开**（按 4.1.4 / 5.1.2 的语义，`merge` 用于父子配置中拦截器列表的合并 vs 覆盖）。

## 第 7 章 写数据 ItemWriter

> [!abstract] 本章主线
> **批处理通过 `Tasklet` 完成具体的任务，chunk 类型的 tasklet 定义了标准的读、处理、写的执行步骤。**
> **`ItemWriter` 是实现写的重要组件**，Spring Batch 框架提供了丰富的写基础设施来完成各种数据来源的写入功能，**数据来源包括文本文件、Json 格式文件、XML 文件、DB、JMS 消息、写邮件等**。
> 与读一样，**`commit-interval` 是写性能的关键**：**通过设置 `commit-interval` 的间隔值，减少提交频次，降低资源使用率**。

> [!note] 为什么必须批量写
> **Spring Batch 框架通常针对大数据量进行处理，同时框架需要将作业处理的状态实时地持久化到数据库中。**
> **如果读取一条记录就进行写操作或者状态数据的提交，会大量消耗系统资源，导致批处理框架性能较差。**

### 7.1 ItemWrite

> [!warning] 原文笔误标注
> 原文小节标题写作 **`7.1 ItemWrite`**（缺少 `r`），应为 **ItemWriter**；7.11 的"自定义 ItemWrite"同样。

#### 7.1.1 ItemWriter

> [!note] 接口签名（必背）
> **`write` 操作的参数是 `List<? extends T> items` 类型的**，表示**写操作通常会进行批量的写入**：
> **每次写入 List 的大小由属性 `commit-interval` 决定。**

> [!info] 这与 1.4.3 的对应
> 面向 Chunk：读 N 次 → **一次写入 N 条**（`List` 大小 = `commit-interval`）。

#### 7.1.2 ItemStream

**框架同时提供了另外一个重要的接口 `org.springframework.batch.item.ItemStream`。**
**`ItemStream` 接口定义了写操作与执行上下文 `ExecutionContext` 交互的能力。**
**可以将已经写的条数通过该接口存放在执行上下文 `ExecutionContext` 中**（`ExecutionContext` 中的数据**在批处理 commit 的时候会通过 `JobRepository` 持久化到数据库中**），
**这样到 Job 发生异常重新启动 Job 的时候，写操作可以跳过已经成功写过的数据，继续从上次出错的地点（可以从执行上下文中获取上次成功写的位置）继续写。**

> [!warning] 原文笔误标注
> 原文"框架同时提供 r 另外一个重要的接口"多了一个 `r`；"己经写的条数"应为"已经"。

> [!warning] 语料缺失说明
> 原文在 7.1.2 之后**直接跳到 7.10**，**7.2 ~ 7.9 缺失**（按其目录推断应为各类具体 Writer：平面文件、XML、数据库、JMS、多输出 Writer、已存在记录策略等），此处如实标注，不作编造。

### 7.10 服务复用

> [!note] 两个复用组件
> 利用 Spring Batch 框架提供的 **`ItemWriterAdapter`**、**`PropertyExtractingDelegatingItemWriter`** 可以方便地复用**业务服务、Spring Bean、EJB 或者其他远程服务**。
> - **`ItemWriterAdapter`** 代理的现有服务**需要能够处理 Item 对象**；
> - **`PropertyExtractingDelegatingItemWriter`** 代理的服务**支持更复杂的参数，参数可以根据指定的属性从 Item 中抽取**。

#### 7.10.1 ItemWriterAdapter

**ItemWriterAdapter 结构关键属性**

1. **`ItemWriterAdapter` 持有服务对象，并调用指定的操作来完成 `ItemWriter` 中定义的 `write` 功能。**

> [!warning] 约束
> **需要注意的是：已经存在的服务需要能够直接处理 Item 对象，即参数必须是 Item 的具体类型。**
> **如果是更复杂的参数，可以使用 `PropertyExtractingDelegatingItemWriter` 或者自己实现新的 `ItemWriter` 来完成从 Item 对象到现有服务参数的转变功能。**

**ItemWriterAdapter 实现接口 `ItemWriter` 并继承 `AbstractMethodInvokingDelegator`**，**后者提供了调用代理服务的一系列方法**；**`ExistService` 表示现存的服务**。

> [!warning] 原文笔误标注
> 原文 `AbstractMethodlnvokingDelegator` 中的 `ln` 应为 `I`，正确写法为 **`AbstractMethodInvokingDelegator`**。

**ItemWriterAdapter 关键属性 / 配置 ItemWriterAdapter / 已经存在的服务**（原文引用属性表与配置清单，内容未在语料中逐项展开，如实标注）。

#### 7.10.2 PropertyExtractingDelegatingItemWriter

> [!note] 与 ItemWriterAdapter 的区别
> **`PropertyExtractingDelegatingItemWriter` 代理的服务支持更复杂的参数，参数可以根据指定的属性值从 Item 中抽取**（**`ItemWriterAdapter` 仅支持参数类型为具体的 Item 对象**）。

**PropertyExtractingDelegatingItemWriter 结构关键属性**

- **`PropertyExtractingDelegatingItemWriter` 持有服务对象，并调用指定的操作来完成 `ItemWriter` 中定义的 `write` 功能。**
- **使用该代理类支持已经存在的服务是复杂类型的参数**，**使用接口 `BeanWrapper` 将给定的 Item 对象进行值的抽取，抽取的值作为存在服务的参数**。

> [!note] 关键属性
> **`fieldsUsedAsTargetMethodArguments` 定义需要从 Item 中抽取的属性，将抽取出来的属性值对应到目标操作的参数上。**

> [!warning] 原文笔误标注
> 原文多处写作 `PropertyExtractingDelegatingltemWriter`（`ltem` 中是大写 i），应为 **`PropertyExtractingDelegatingItemWriter`**。

### 7.11 自定义 ItemWrite

**只需要实现接口 `ItemWriter`；通常只实现接口 `ItemWriter` 的写不支持重启，为了支持可重启的自定义 `ItemWriter` 需要新增实现接口 `ItemStream`。**

#### 7.11.1 不可重启 ItemWriter

只实现 `ItemWriter` 接口的写实现（原文列出标题，示例未展开，如实标注）。

#### 7.11.2 可重启 ItemWriter

> [!note] 三条判定规则（重要）
> 1. **通常情况如果写的资源本身是事务性操作的**（比如**数据库的写、对 JMS 消息的写**等），**如果发生错误之后，因为在事务上下文中会导致整个批量写入都不成功，下次 Job 重启的时候，会从失败点继续写入**。
>    **因此：本身具有事务性的写操作不需要实现 `ItemStream` 就可支持可重启的特性。**
> 2. **如果写操作本身是有状态的，为了支持可重启的特性必须实现 `ItemStream`。**
> 3. **`ItemStream` 接口定义了写操作与执行上下文 `ExecutionContext` 交互的能力**——可以将已经写的条数存放在 `ExecutionContext` 中（数据在 commit 时通过 `JobRepository` 持久化到数据库），**这样 Job 异常重启时，写操作可以跳过已经成功写的数据，继续从上次出错的地点开始写**。

> [!warning] 原文笔误标注
> 原文"如 采 写 操 作"中的 `采` 应为 `果`（"如果"）。

> [!tip] 速记
> **事务性写（DB/JMS）→ 无需 `ItemStream` 即可重启；有状态写（如文件追加）→ 必须实现 `ItemStream`。**

### 7.12 拦截器

**Spring Batch 框架在 `ItemWriter` 执行阶段提供了拦截器**，使得在 `ItemWriter` 执行前后能够加入自定义的业务逻辑。
**`ItemWriter` 执行阶段拦截器接口为：`org.springframework.batch.core.ItemWriteListener<S>`。**

> [!warning] 原文笔误标注
> 原文写作 `org.springframework.batch.core.ltemWriteListener<S>`（`ltem` 中是大写 i），应为 **`org.springframework.batch.core.ItemWriteListener<S>`**。

#### 7.12.1 拦截器接口

1. 接口方法（按 5.4.4：写之前、写之后、写发生异常时）；
2. **配置文件**（原文引用配置清单，未在语料中展开）。

#### 7.12.2 拦截器异常

> [!warning] 影响
> **如果拦截器发生异常，会导致 Job 执行的状态为 `"FAILED"`。**

#### 7.12.3 执行顺序

> [!note] 顺序规则
> **配置文件中可以配置多个 `ItemWriteListener`，拦截器之间的执行顺序按照 `listeners` 定义的顺序执行。**
> **`beforeWrite` 方法按照 listener 定义的顺序执行，`afterWrite` 方法按照相反的顺序执行。**

#### 7.12.4 Annotation

Spring Batch 框架提供了 Annotation 机制，**可以不实现接口 `ItemWriteListener`，直接通过 Annotation 的机制定义拦截器**（原文未列出具体注解名，如实标注缺失）。

## 第 8 章 处理数据 ItemProcessor

> [!abstract] 本章主线
> **批处理通过 `Tasklet` 完成具体的任务，chunk 类型的 tasklet 定义了标准的读、处理、写的执行步骤。**
> **批处理在读取数据后、写入数据之前，希望能够提供一个处理数据的阶段**——**`ItemProcessor` 是实现处理阶段的重要组件**。
> Spring Batch 框架提供了丰富的处理组件，包括**数据转换、组合处理、数据过滤、数据校验**等能力。

### 8.1 ItemProcessor

1. **`ItemProcessor` 是 Step 中对资源的处理阶段**，Spring Batch 框架已经提供了各种类型的处理实现，**包括数据转换、组合处理、数据过滤、数据校验等**。

> [!note] 处理阶段是**可选**的
> **数据处理阶段是可选的，也就是说可以只有读、写操作而没有中间的处理数据的阶段**——**这种情况下读的数据会直接交给写阶段来处理**。

#### 8.1.1 ItemProcessor 接口

**接口签名与数据流向：**

> [!note] 关键机制
> **`ItemWriter` 接口定义的写操作的参数是 `List<? extends T> items`**，
> **Spring Batch 框架会将 `ItemProcessor` 阶段处理的数据收集起来，直到满足在 chunk 中定义的提交间隔（`commit-interval`）的大小，才将处理的数据批量提交给 `ItemWriter` 进行处理。**

> [!warning] 原文笔误标注
> 该小节正文首句写作 `ItemWrite 接口`（应为 **`ItemWriter` 接口**）。

#### 8.1.2 系统处理组件

原文列出标题，**具体组件清单未在语料中展开**（按 8.1 的列举应为：数据转换、组合处理、数据过滤、数据校验四类），如实标注。

### 8.2 数据转换

**`ItemProcessor` 的一个核心作用是对读阶段的数据进行转换**，其中包括**对部分数据进行更改**，还可以**根据读的数据完全返回一个不同类型的数据**给处理阶段。

#### 8.2.1 部分数据转换

1. **在部分转换的情况下，不会更改读入阶段的数据类型**，可以**针对读出的数据进行属性值的重新修订或者重新计算**；**在数据库的典型操作中甚至可以根据主键到数据库中进行查询，重新生成一个相同类型的数据对象**。
2. **一般是对 Bean 的一些属性重新设置值。**

#### 8.2.2 数据类型转换

1. **在数据类型变换的情况下，通常是读、写阶段需要处理的数据类型不一致**，**此时可以通过 `ItemProcessor` 进行数据的适配**。
2. **一般是转换为另一个类型的 Bean。**

| 转换类型 | 输入/输出类型 | 典型做法 |
|---|---|---|
| **部分数据转换** | **类型不变** | 重设/重算 Bean 的属性值；可按主键查库重建同类对象 |
| **数据类型转换** | **类型改变** | 转为另一个类型的 Bean（适配读/写类型不一致） |

### 8.3 数据过滤

**数据处理除了支持上节的数据转换功能外，同样对数据提供了过滤的能力。**
**过滤是指：如果对读入阶段的数据不期望在写入阶段被写入，可以通过返回 `null` 来阻止该 Item 数据被写入。**

#### 8.3.1 数据 Filter

**数据过滤与异常跳过的区别（必背）：**

| 机制 | 定义 |
|---|---|
| **(1) 数据过滤** | **`ItemProcessor` 中的处理操作如果返回值是 `null`，则该条数据被过滤掉，不会进入到 `ItemWriter` 阶段** |
| **(2) 异常跳过** | **在 Item 的处理阶段如果发生了指定类型的异常，则该条记录被忽略掉** |

#### 8.3.2 数据过滤统计

> [!note] 统计来源
> **无论是数据过滤还是异常跳过处理，在 Job 执行期间都会把源信息存入到 `JobRepository` 中**；**可以通过作业步执行器获取被过滤的记录总数、异常跳过的记录总数等信息**。

| 方法 | 含义 |
|---|---|
| **`StepExecution.getFilterCount()`** | 获取**被过滤的记录总数** |
| **`StepExecution.getSkipCount()`** | 获取**异常跳过的记录总数** |

### 8.4 数据校验

1. **Spring Batch 框架提供了数据校验处理类 `ValidatingItemProcessor`，可以在处理的阶段进行数据校验**，**`ValidatingItemProcessor` 本身支持过滤的功能和跳过两种能力**。

#### 8.4.1 Validator

**Spring 框架提供的校验接口为 `org.springframework.batch.item.validator.Validator<T>`**，**仅有一个操作 `validate`**，**对输入的参数进行数据校验**，**如果校验不通过可以抛出类型为 `ValidationException` 的异常**。

> [!note] 与 5.2.3 的呼应
> `ValidationException` 正是 5.2.3 中 `no-rollback-exception-classes` 的示例类型——**可以配置它不触发事务回滚**。

#### 8.4.2 ValidatingItemProcessor

- **`ValidatingItemProcessor` 实现接口 `ItemProcessor`**，**通过引用接口 `Validator` 进行数据校验功能**，**根据业务需要自定义实现符合业务需求的校验器**。
- **`ValidatingItemProcessor` 支持过滤的功能和跳过两种能力**，**通过属性 `filter` 进行标识**：

| `filter` 值 | 行为 |
|---|---|
| **`true`** | **校验不通过的时候直接返回 `null`，跳出该条记录的处理**（即走"过滤"路径） |
| **`false`** | **使用异常跳过的能力**，**可以通过配置 `skippable-exception-classes` 的方式忽略校验异常** |

> [!note] 配置补充
> **`skippable-exception-classes` 定义处理阶段发生异常的会被忽略掉。**

> [!warning] 原文笔误标注
> 原文多处写作 `ValidatingltemProcessor`（`ltem` 中是大写 i），应为 **`ValidatingItemProcessor`**。

### 8.5 组合处理器

1. **在 Spring Batch 框架中对于 Chunk 只能配置一个 `ItemProcessor`**，但在有些业务场景**需要将一个 Item 同时执行多个不同处理器**（例如**首先进行 Item 的转换，然后再进行数据的校验工作**）；
   **Spring Batch 框架提供了组合 `ItemProcessor`（`CompositeItemProcessor`）的模式满足上面的需求。**

2. **CompositeItemProcessor 结构关键属性**

> [!note] 机制
> **`CompositeItemProcessor` 组件实现 `ItemProcessor` 接口，并引用一组 `ItemProcessor` 实现类**，**`CompositeItemProcessor` 在进行处理阶段循环调用 `ItemProcessor` 中的实现，实现执行多个处理器的能力**。
> **属性 `delegates` 定义需要组合的处理器。**

> [!warning] 原文笔误标注
> 原文写作 `CompositeltemProcessor`（`ltem` 中是大写 i），应为 **`CompositeItemProcessor`**。

### 8.6 服务复用

#### 8.6.1 ItemProcessorAdapter

1. **`ItemProcessorAdapter` 持有服务对象，并调用指定的操作来完成 `ItemProcessor` 中定义的 `process` 功能。**

> [!warning] 两个约束（必背）
> **需要注意的是：**
> ① **已经存在的服务需要能够直接处理读提供的 Item 对象，即参数必须是读输出的 Item 的具体类型**；
> ② **返回值类型必须是 `ItemWriter` 阶段输入的参数类型。**

> [!note] 配置
> **属性 `targetObject` 使用定义的已存服务 `existService`，属性 `targetMethod` 指定调用 `validate` 操作。**

### 8.7 拦截器

**Spring Batch 框架在 `ItemProcessor` 执行阶段提供了拦截器**，使得在 `ItemProcessor` 执行前后能够加入自定义的业务逻辑。
**`ItemProcessor` 执行阶段拦截器接口为：`org.springframework.batch.core.ItemProcessListener<T, S>`。**

#### 8.7.1 拦截器接口

原文列出标题，**方法清单未在语料中展开**；按 5.4.3，触发点为**处理之前、处理之后、处理发生异常时**。

#### 8.7.2 拦截器异常

> [!warning] 影响
> **如果拦截器发生异常，会导致 Job 执行的状态为 `"FAILED"`。**

#### 8.7.3 执行顺序

> [!note] 顺序规则
> **在配置文件中可以配置多个 `ItemProcessListener`，拦截器之间的执行顺序按照 `listeners` 定义的顺序执行。**
> **`beforeProcess` 方法按照 listener 定义的顺序执行，`afterProcess` 方法按照相反的顺序执行。**

#### 8.7.4 Annotation

原文列出标题，**内容未在语料中展开**（应为"可不实现接口 `ItemProcessListener`，直接通过 Annotation 定义拦截器"）。

## 第 9 章 作业流 Step Flow

> [!abstract] 本章主线
> **每个 Job 中只有一个 Step**（最简单的情形）。Spring Batch 框架**支持一个 Job 中配置多个 Step**，**不同的 Step 之间可以顺序执行，也可以按照不同的条件有选择地执行**（条件通常使用 **Step 的退出状态**决定），**通过 `next` 元素或者 `decision` 元素来定义跳转规则**；
> **为了提高多个 Step 的执行效率，框架提供了 Step 并行执行的能力**（**通常该情况下需要 Step 之间没有任何的依赖关系，否则容易引起业务上的错误**）。
> **通过 `Split` 元素可以定义并行的作业流，提高 Job 的执行效率。**
> **除了正常完成 Step 后终止作业的执行，Spring Batch 框架提供了其他终止 Job 的能力**——**通过 `End`、`Stop`、`Fail` 等元素可以在任意需要终止 Job 的 Step 中终止作业的执行**。
> 复用维度：**`flow`（作业流）、`FlowStep`、`JobStep`**；数据共享维度：**`ExecutionContext`**。

> [!note] 复用与共享
> 为了提高 Step 的复用，Spring Batch 框架**提供了 `flow`（作业流）、`FlowStep`、`JobStep` 的支持**，**三者类似 Java 领域中的继承和复用的功能**，使得 **Job、Flow、Step 可以复用**。
> **不同的 Step 之间如果需要共享数据，通过执行上下文 `ExecutionContext`，可以在不同的作业步 Step 之间达到共享数据的目的。**

### 9.1 顺序 Flow

1. **顺序 Flow 是指在 Job 中定义多个 Step，每个 Step 之间按照定义好的顺序执行，任何一个 Step 的失败都会导致 Job 的失败。**
   **元素 `step` 提供了 `next` 属性，可以定义当前 Step 执行完毕后下一个需要执行的 Step。**

> [!warning] 原文笔误标注
> 原文写作"顺序 How"，应为 **顺序 Flow**。

### 9.2 条件 Flow

**更多的业务场景需要根据作业步的执行结果决定后续调用哪个作业步。**
**可以使用 Step 元素中的 `next` 元素定义条件；或者使用 Job 的子元素 `decision` 来定义跳转条件。**

#### 9.2.1 next

> [!info] 场景
> **在校验 Step 环节增加条件判断，如果输入的文件满足条件则进入文件处理的 Step，否则跳过文件处理 Step，直接进入清理 Step 中。**

**机制：**

- **当 `on` 满足时，会跳到对应的 `to` 属性中定义的值**；
- **`on` 是 Step 的 `ExitStatus` 退出状态**；
- **可以通过拦截器 `StepExecutionListener` 修改 Step 的退出状态的值**——**通过 Step 拦截器修改作业步 `verifyStep` 的退出状态**，**通常在拦截器 `StepExecutionListener` 的 `afterStep()` 操作中修改退出状态的值**；
- **从 `ExecutionContext` 中取的值是 tasklet 放入的**；
- **通过 `next` 元素可以方便地设置条件 Flow**：**`on` 属性指定退出状态的匹配值，`to` 属性指定当前 Step 完成后下一个执行的 Step**。

> [!note] 属性速查
> | 属性 | 含义 |
> |---|---|
> | **`on`** | 指定**退出状态的匹配值**（`ExitStatus`） |
> | **`to`** | 指定**当前 Step 完成后下一个执行的 Step** |

#### 9.2.2 ExitStatus VS BatchStatus

##### 9.2.2.1 BatchStatus

1. **批处理状态通常由批处理框架使用，用来记录 Job 或者 Step 的执行情况**。
   **在 Job 或者 Step 的重启中，批处理的状态起到关键作用**——**Job 或者 Step 的重启状态判断使用的就是 `BatchStatus`**。
   **可以通过 `JobExecution` 和 `StepExecution` 获取当前 Job、Step 的批处理状态：**

| 方法 | 含义 |
|---|---|
| **`JobExecution.getStatus()`** | 获取作业 **Job** 的批处理状态 |
| **`StepExecution.getStatus()`** | 获取作业步 **Step** 的批处理状态 |

2. **批处理的状态是枚举类型，目前框架定义了 8 种类型**（原文列出"8 种"但未逐项列出名称，如实标注）。

> [!note] 持久化位置
> **批处理状态在 Job 或者 Step 执行期间通过 Job 上下文或者 Step 上下文持久化到 DB 中**：
> - 在表 **`batch_job_execution`** 查看 Job 的批处理状态（**字段 `STATUS`** 表示该状态）；
> - 在表 **`batch_step_execution`** 查看 Step 的批处理状态（**字段 `STATUS`** 表示该状态）。

##### 9.2.2.2 ExitStatus

1. **退出状态表示 Step 执行后或者 Job 执行后的状态，该状态值可以被修改，通常用于条件 Flow 中。**
   **可以通过拦截器 `StepExecutionListener` 的 `afterStep()` 操作来修改退出状态的值。**

2. **退出状态在 Job 或者 Step 执行期间通过 Job 上下文或者 Step 上下文持久化到 DB 中**：
   - 在表 **`batch_job_execution`** 查看 Job 的退出状态（**字段 `EXIT_CODE`** 表示该状态）；
   - 在表 **`batch_step_execution`** 查看 Step 的退出状态（**字段 `EXIT_CODE`** 表示该状态）。

| 对比项 | `BatchStatus` | `ExitStatus` |
|---|---|---|
| **由谁使用** | **批处理框架**（用于重启判断） | **通常用于条件 Flow** |
| **能否修改** | 框架维护 | **可以被修改**（`StepExecutionListener.afterStep()`） |
| **Job 表字段** | `batch_job_execution.STATUS` | `batch_job_execution.EXIT_CODE` |
| **Step 表字段** | `batch_step_execution.STATUS` | `batch_step_execution.EXIT_CODE` |

> [!warning] 原文笔误标注
> 原文 Step 的退出状态字段写作 `EXIT CODE`（带空格），应为 **`EXIT_CODE`**。

#### 9.2.3 decision 条件

1. **Spring Batch 框架提供了 `decision` 支持条件 Flow。`decision` 是 Job 的子元素**，**所有 decision 的实现必须实现接口 `JobExecutionDecider`**。

2. **JobExecutionDecider 接口**

> [!note] 接口要点
> - **接口：`org.springframework.batch.core.job.flow.JobExecutionDecider`**
> - **接口唯一方法，用来决定如何跳转**；
> - **参数是作业执行器和作业步执行器**；
> - **返回值为 `FlowExecutionStatus`**，**可以使用自带的枚举值，也可以自定义自己的 `FlowExecutionStatus`**。

3. **场景**：原文引用示例场景，内容未在语料中展开。

> [!warning] 原文笔误标注
> 原文 "decison"（缺少 i）应为 **`decision`**。

### 9.3 并行 Flow

1. **批处理任务中有些任务有先后的执行顺序，还有些 Step 没有先后执行顺序的要求，可以在同一时刻并行作业。**
   **批处理框架提供了并行处理 Step 的能力，通过 `Split` 元素可以定义并行的作业流**，**为 `split` 定义执行的线程池，从而提高 Job 的执行效率**。

> [!warning] 前提（高频考点）
> **通常该情况下需要 Step 之间没有任何的依赖关系，否则容易引起业务上的错误。**

### 9.4 外部 Flow 定义

1. **Spring Batch 框架提供了外部定义 Flow 的能力，通过在 Job 外部定义 Flow 可以做到复用。三种方式的 Flow 复用：**

| # | 方式 | 名称 |
|---|---|---|
| (1) | **作业引用外部 Flow** | — |
| (2) | **作业步引用外部 Flow** | 称之为 **`FlowStep`** |
| (3) | **作业步引用外部定义的 Job** | 称之为 **`JobStep`** |

#### 9.4.1 Flow

1. **Spring Batch 框架提供了 `Flow` 元素用于声明一组 Step，使用 `Flow` 元素声明的作业流可以被 Job 直接使用。就相当于在 Job 内部定义了一组 Step。**

> [!note] Flow 的四种子元素（必背）
> **`flow` 的子元素可以是 `step`、`split`、`flow`、`decision` 四种**：
> - **`step`**：用于**直接定义一个作业步**；
> - **`split`**：用于**定义并行的作业步**；
> - **`flow`**：用于**定义一批作业流**；
> - **`decision`**：用于**进行作业的条件判断**。

**引用外部 flow：`parent` 属性指向使用 id 为 `"flow1"` 的外部定义。**

#### 9.4.2 FlowStep

1. **`FlowStep` 是指 Step 元素使用外部定义的 Flow。**

> [!note] FlowStep 与直接使用 Flow 的区别（核心）
> **前者将 Flow 作为一个单独的 Step 在 Job 执行期间出现**（该单独的 Step 是**将 Flow 中定义的所有 Step 包装在一个大的 Step 中**）；
> **后者没有单独的 Step**——**Flow 中定义了几个 Step，则执行期间就有多少 Step**。

> [!info] 好处与完成条件
> **使用 `FlowStep` 的好处在于，在 Job 中将外部定义的 Flow 作为一个完整的 Step**；
> **同时 Flow 中定义的多个 Step 在 Job 执行期间作为完整 Step 的一个子活动**，**当 Flow 中所有的 Step 执行完毕后 `FlowStep` 才会执行完成**。
> **例：当 `flow1` 中三个作业 step 执行完成后，`externalFlowStepJob.flow1` 才完成。**

#### 9.4.3 JobStep

1. **`JobStep` 是指 Step 元素使用外部定义的 Job。**

> [!note] JobStep 与 FlowStep 的区别
> - **`JobStep`**：**将 Job 作为一个单独的 Step 在 Job 执行期间出现**（该单独的 Step **将 Job 中定义的所有 Step 包装在一个大的 Step 中**；**同时内部的 Job 在运行期间是一个完整的 Job 执行，同时又作为 Step 的子元素出现**）；
> - **`FlowStep`**：**将 Flow 作为一个单独的 Step 在 Job 执行期间出现**（该单独的 Step **将 Flow 中定义的所有 Step 包装在一个大的 Step 中**）。

> [!info] 执行数量
> **在 `externalJobJobStep` 这个 job 执行时会有两个 job 执行。**

> [!warning] 原文笔误标注
> 原文写作 `extemalJobJobStep`（`extemal` 少 `r`），应为 **`externalJobJobStep`**。

### 9.5 Step 数据共享

1. **`ExecutionContext` 是 Spring Batch 框架提供的持久化与控制的 key/value 对**，能够让开发者在 **`StepExecution` 或 `JobExecution` 中保存需要进行持久化的状态**。

2. **`ExecutionContext` 分为两类**：

| 类型 | 对应表 |
|---|---|
| **Job Execution 的上下文** | **`BATCH_JOB_EXECUTION_CONTEXT`** |
| **Step Execution 的上下文** | **`BATCH_STEP_EXECUTION_CONTEXT`** |

> [!note] 共享机制
> **同一个 Job 中的 `StepExecution` 公用 Job Execution 的上下文。**
> **如果同一个 Job 的不同 Step 间需要共享数据，则可以通过 Job Execution 的上下文来共享数据。**
> **利用 `ExecutionContext` 中的 key/value 对可以重新启动 Job。**

3. **Spring Batch 中可以通过 `tasklet`、`reader`、`writer`、`processor`、`listener` 中访问 `ExecutionContext` 对象**，**在不同的 Step 中可以将数据写入 Context 或者从 Context 读取**。

4. **Job Execution Context 在整个 Job 的执行期间存在**，**不同的 Step 可以将数据存入 Job 上下文中**；**Job Execution Context 在执行期间会将数据保存到 DB 中，在 Job 重启的时候能够恢复 Job 的状态**。

> [!warning] 原文笔误标注
> 原文表名写作 `BATCH JOB EXECUTION_CONTEXT` / `BATCH_STEP EXECUTION_CONTEXT`（空格分隔），应为 **`BATCH_JOB_EXECUTION_CONTEXT` / `BATCH_STEP_EXECUTION_CONTEXT`**；另"write"在前文 8.1.1 处也曾被写作 `ItemWrite`。

### 9.6 终止 Job

1. **Spring Batch 框架中支持在 Job 的某一个作业步终止作业。**

| 元素 | 语义 | 结果 `BatchStatus` | **能否重新启动** |
|---|---|---|---|
| **`end`** | **根据 `ExitStatus` 来正确地完成 Job** | **`COMPLETED`** | **不能重新启动** |
| **`stop`** | **根据 `ExitStatus` 来停止 Job** | **`STOPPED`** | **可以重新启动** |
| **`fail`** | **根据 `ExitStatus` 来让 Job 失败** | **`FAILED`** | **可以重新启动** |

> [!warning] 这张表是高频考点：`end` 是唯一不可重启的终止方式。

#### 9.6.1 end

1. **使用 `end` 元素，可以根据给定的退出状态将 Job 正常地终止掉**；**通常可以根据业务状态的值将 Job 终止**。
   - **默认情况下 Job 的退出状态为 `COMPLETED`，批处理状态为 `COMPLETED`**；
   - **可以根据属性 `exit-code` 来指定 Job 的批处理退出状态值**。

> [!info] 示例
> **如果校验的 `ExitStatus` 为 `"FAILED"`，则直接使用 `end` 完成当前的 Job。**

#### 9.6.2 stop

1. **使用 `stop` 元素，可以根据给定的退出状态将 Job 停止掉**；**通常可以根据业务状态的值将 Job 停止**。
   - **默认情况下 Job 的退出状态为 `STOPPED`，批处理状态也为 `STOPPED`**；
   - **可以根据属性 `restart` 来指定 Job 重启时候从哪个 Step 开始执行**。

> [!info] 示例
> **属性 `on` 定义满足的 `ExitStatus` 为 `COMPLETED` 的时候停止 Job；属性 `restart` 定义 Job 重启时候执行的 Step。**

#### 9.6.3 fail

1. **使用 `fail` 元素，可以根据给定的退出状态将 Job 正确地终止掉**；**通常可以根据业务状态的值将 Job 终止**。
   - **默认情况下 Job 的退出状态为 `FAILED`，批处理状态为 `FAILED`**；
   - **可以根据属性 `exit-code` 来指定 Job 的批处理退出状态值**。

> [!info] 示例
> **属性 `on` 定义满足的 `ExitStatus` 为 `"FAILED"` 的时候停止 Job；属性 `exit-code` 定义 Job 终止时候的退出状态为 `"EARLY TERMINATION"`。**

## 第 10 章 健壮 Job

> [!abstract] 本章主线
> **批处理要求 Job 必须有较强的健壮性**，一个健壮的 Job 通常需要具备三个特性：**容错性、可追踪性、可重启性**。
> Spring Batch 框架提供了支持上面所有能力的特性：**Skip（跳过记录处理）、Retry（重试给定的操作）、Restart（从错误点开始重新启动失败的 Job）**。
> 关键坑：**Skip 拦截器并非在异常发生后立刻执行，而是在事务提交之前才执行**；**Write 阶段跳过会为每条数据启用单独事务重处理**。

### 10.0 健壮 Job 的三个特性

| # | 特性 | 说明 |
|---|---|---|
| **(1)** | **容错性** | **在 Job 执行期间非致命的异常，Job 执行框架应能够进行有效的容错处理，而不是让整个 Job 执行失败**；**通常只有致命的、导致业务不正确的异常才可以终止 Job 的执行** |
| **(2)** | **可追踪性** | **Job 执行期间任何发生错误的地方都需要进行有效的记录**，方便后期对错误点进行有效的处理 |
| **(3)** | **可重启性** | **Job 执行期间如果因为异常导致失败，应该能够在失败的点重新启动 Job；而不是从头开始重新执行 Job** |

**三个特性对应的框架能力：**

| 能力 | 说明 |
|---|---|
| **① Skip** | **在对 Flat 类型的文件处理期间，如果文件中某行的格式不能满足要求，可以通过 Skip 跳过该行记录的处理** |
| **② Retry** | **将给定的操作进行多次重试**——在某些情况下操作因为**短暂的异常**导致执行失败（**如网络连接异常、并发处理异常等**），可以通过重试的方式避免单次的失败 |
| **③ Restart** | **在 Job 执行失败后，可以通过重启功能来继续完成 Job 的执行**。**在重启时候批处理框架允许在上次执行失败的点重新启动 Job，而不是从头开始执行** |

### 10.1 跳过 Skip

1. **批处理作业的自动化、定时触发，有特定的执行时间窗口特性，决定了尽可能地减少 Job 的失败。**
   **希望将这几行没有处理的记录跳过去，让整个 Job 正确执行，对于错误的记录则通过日志的方式记录下来后续进行单独的处理。**

2. **Spring Batch 框架通过属性 `skip-limit`、`skippable-exception-classes`、`skip-policy` 来完成异常跳过的能力。**

> [!note] `skip-policy` 扩展点
> **`skip-policy`：当默认的按照次数跳过策略不能满足需求时，可以配置自定义跳过策略，需要实现接口：`org.springframework.batch.core.step.skip.SkipPolicy`。**

#### 10.1.1 配置 Skip

> [!note] 配置要点
> **`include` 定义支持跳过的异常，`exclude` 定义排除在外的异常**；
> **当发生了任何 `RuntimeException` 类型异常（同时 `FileNotFoundException` 排除在外）时会跳过处理**，但是当……

> [!warning] 语料缺失与笔误标注
> ① 原文该句在"但是当"之后**截断**，后续内容缺失，如实标注；
> ② 原文 "排出在外" 应为 **排除在外**（两处）。

#### 10.1.2 跳过策略 SkipPolicy

1. **`skip-limit` 设置限制跳过次数**，**默认使用的跳过策略为 `LimitCheckingItemSkipPolicy`**。

2. **接口核心方法**：**根据给定的异常和已经跳过的记录数，判断当前发生的异常是否被跳过处理**。
   **`t` 表示发生的异常，`skipCount` 表示已经跳过的记录数。**

> [!note] 内置策略
> **定义 `alwaysSkipPolicy`，默认实现为 `AlwaysSkipItemSkipPolicy`，表示发生的任何异常都不会中断 Step、Job 的处理。**

| 策略实现 | 行为 |
|---|---|
| **`LimitCheckingItemSkipPolicy`**（默认） | 按 `skip-limit` 限制跳过次数 |
| **`AlwaysSkipItemSkipPolicy`** | **任何异常都不会中断 Step、Job 的处理** |

> [!warning] 原文笔误标注
> 原文写作 `LimitCheckingltemSkipPolicy`（`ltem` 中是大写 i），应为 **`LimitCheckingItemSkipPolicy`**。

#### 10.1.3 跳过拦截器

1. **`SkipListener` 在 Chunk 处理阶段抛出跳过定义的异常时候触发**，**在 Chunk 的读、处理、写阶段发生的异常都会触发该拦截器**。

2. **跳过拦截器执行时机（高频难点）**

> [!warning] 时机核心结论
> **① `Skip` 拦截器并非在读、处理、写阶段发生异常后立刻执行；而是在批操作事务提交正确之前才执行。**

| 阶段 | 框架行为 |
|---|---|
| **Read 阶段发生跳过异常** | **Spring Batch 框架继续调用 `read` 操作获取下一个条目** |
| **Process 阶段发生跳过异常** | **Spring Batch 框架进行回滚当前批操作，并重新提交读到的数据（发生异常的那条数据除外）** |
| **Write 阶段发生跳过异常** | **因为写数据是批量提交的，不知道哪条记录发生了跳过异常，Spring Batch 框架将为每一条数据启用一个单独的事务进行数据的重新处理** |

3. **拦截器实现**：**将读记录跳过的行信息记录数据库**（原文引用实现示例）。

### 10.2 重试 Retry

> [!info] 典型瞬态异常（为什么会需要 Retry）
> - **并发对数据库的操作导致的数据库锁的异常：`DeadlockLoserDataAccessException`**
> - **网络不稳定导致的网络连接异常：`java.net.ConnectException`**
>
> **这类异常的出现可能在下次重新操作的时候消失**——数据库锁的异常在下次操作可能正确恢复，网络不能连接的异常可能在重试几次后恢复正常。
> **因此，这些异常出现的时候，不期望作业发生异常，而是希望通过几次重试操作，尽可能让 Job 成功执行。**

**Spring Batch 框架提供了任务重试功能、重试次数限制功能、自定义重试策略以及重试拦截器能力**，分别通过下列属性实现：

| 配置 | 作用 |
|---|---|
| **`retryable-exception-classes`** | 定义可重试的异常 |
| **`retry-limit`** | 重试次数限制 |
| **`retry-policy`** | 自定义重试策略 |
| **`cache-capacity`** | 重试缓存容量 |
| **`retry-listeners`** | 重试拦截器 |

#### 10.2.1 配置 Retry

原文列出标题，**配置示例未在语料中展开**，如实标注。

#### 10.2.2 重试策略 RetryPolicy

1. **根据 `retryable-exception-classes`、`retry-limit` 可以配置简单的重试逻辑处理**；**通常情况下可能需要复杂的重试逻辑配置**，**Spring Batch 框架提供了友好的扩展策略，通过实现接口 `RetryPolicy` 可以自定义重试策略**。

> [!note] `RetryPolicy` 接口方法
> - **`canRetry()`：判断是否应该重试**；
> - **`open()`：在重试开始时执行**；
> - **`close()`：在重试结束时执行**；
> - **`registerThrowable()`：注册异常**。
>
> **接口核心方法 `canRetry()`**：根据给定的异常和已经跳过的记录数，判断当前发生的异常是否被跳过处理；**`t` 表示发生的异常，`skipCount` 表示已经跳过的记录数**。

> [!warning] 原文表述问题标注
> `RetryPolicy.canRetry()` 的语义应是"**判断是否应该重试**"，但原文后半句又写成"判断当前发生的异常是否**被跳过**处理"，**术语混用（retry vs skip）**，此处如实保留原文并标注。

> [!note] 按异常分类的策略
> **`ExceptionClassifierRetryPolicy` 为不同的异常定义不同的重试策略。**

> [!warning] 原文笔误标注
> 原文写作 `ExceptionClassfierRetryPolicy`（缺少 `i`），应为 **`ExceptionClassifierRetryPolicy`**。

#### 10.2.3 重试拦截

1. **`RetryListener` 在 Chunk 处理阶段抛出重试定义的异常时候触发**，**通过拦截器方便在重试动作发生时候进行日志记录、收集重试信息等**。可以直接实现接口 `RetryListener`。

> [!warning] 重要行为（易错）
> **`RetryListener` 的 `open`、`close` 操作在 Chunk 的 process、write 中即使不发生重试异常也会执行。**
> **因为 Chunk 中的 process 和 write 操作默认使用 `org.springframework.batch.retry.support.RetryTemplate` 进行执行；所以会导致 `open`、`close` 操作会每次都执行。**

#### 10.2.4 重试模板

1. **Spring Batch 框架为面向批的操作提供了自动重试的能力，如果作业步的实现是自定义的 Tasklet，Spring Batch 框架提供了一组方便易用的重试模板 `RetryTemplate`，使用重试模板可以方便地完成重试功能。**
   **目前框架中面向 Chunk 的重试功能同样是使用 `RetryTemplate` 来完成的。**

2. **模板体系（7 个角色）：**

| 角色 | 说明 |
|---|---|
| **`RetryOperations`** | **接口定义了重试操作的基本方法**，重试模板实现该接口 |
| **`RetryTemplate`** | **提供标准的重试操作** |
| **`RetryCallback`** | **接口定义了具体的需要重试的逻辑**，当具体的重试逻辑发生错误时候，**会导致该回调实现的操作按照给定的重试策略进行重试** |
| **`RetryPolicy`** | **接口定义重试策略**，**可以使用简单的重试策略或者超时策略** |
| **`BackOffPolicy`** | **接口定义了补偿策略，每次重试发生的时候都会调用该业务补偿** |
| **`RecoveryCallback`** | **接口定义有状态的业务补偿策略，在所有的重试完成之后会调用该接口完成业务恢复功能** |
| **`RetryState`** | **接口表示重试状态，用来完成有状态的重试** |

3~7. 原文逐条列出 `RetryOperations`、`RetryCallback`、`BackOffPolicy`、`RecoveryCallback`、`RetryState` 的说明（内容同上表，原文未再展开额外细节）。

> [!note] 使用方式
> - **`DefaultRetryCallback` 定义了具体的业务实现，当错误发生的时候，`DefaultRetryCallback` 会被执行重试操作**；
> - **定义重试的拦截器，使用 `template.setListeners(listeners)` 注入到重试模板中**；
> - **第 11 行代码：使用重试模板执行重试回调操作**；
> - **`DefaultRetryCallback` 实现接口 `RetryCallback`，实现类中定义了需要重试的逻辑，`doWithRetry` 中的逻辑发生错误时候，根据重试模板定义的重试策略会重复执行 `doWithRetry` 操作，直到不再满足重试策略**。

> [!warning] 原文笔误标注
> ① `RetryTemplte` 应为 **`RetryTemplate`**；
> ② `BackOfTPolicy` 应为 **`BackOffPolicy`**；
> ③ "面叫 Chunk" 应为 **面向 Chunk**；
> ④ "儿次重试" 应为 **几次重试**。

### 10.3 重启 Restart

1. **Job 的重启是通过多个 `JobExecution` 来完成的**，**每个 `JobInstance` 可以有多个 `JobExecution`**，**Job 执行器负责完成 Job 实例**。
   **Job 的两次执行过程中，对应同一个 Job 的实例，但是执行器是不同的两个执行器。**

#### 10.3.1 重启 Job

**重启的规则（5 条，必背）：**

| # | 规则 |
|---|---|
| (1) | **只能重启状态为失败的 Job 实例** |
| (2) | **任何 Job 失败的实例都可以被重新执行** |
| (3) | **重新执行 Job 的时候，会从上次执行失败的点重新开始执行，而不是从头开始执行** |
| (4) | **已经完成的 Step，通过特殊的标识也可以被重新执行** |
| (5) | **一个失败的 Job 可以被不断的执行，除非有重启次数的限制** |

#### 10.3.2 启动次数限制

- **默认情况下，作业实例可以无限次地重复启动。**
- **在有些场景下需要限制作业实例的启动次数**——**例如在执行任务分区（particular）的 Step 中，需要对分区的 Step 限制启动次数为 1 次**，**因为在数据错误的情况下，多次重启 Step 没有任何意义**。
- 对应属性 **`start-limit`**，默认值 **`Integer.MAX_VALUE`**（见 5.2.1）。

#### 10.3.3 重启已完成的任务

- **通常情况下已经完成的 Step 默认是不会自动重新启动的**；
- **可以通过属性 `allow-start-if-complete` 来设置已经完成的 Step 在重启的时候可以再次被执行。**

## 第 11 章 扩展 Job 并行处理

> [!abstract] 本章主线
> Spring Batch 提供四种扩展方式（对应 1.3.8）：**多线程 Step → 并行 Step → 远程 Step（Remote chunking）→ 分区 Step（Partitioning）**。
> 最大的坑：**Spring Batch 提供的大部分 `ItemReader`/`ItemWriter` 都是线程不安全的**（因为可重启特性让它们持有运行期状态），**不能直接用在多线程 Step 中**——本章给出两条解法：**`synchronized` 包装** 与 **Flag 字段实现可重启的线程安全读**。

### 11.1 可扩展性

1. **Spring Batch 框架提供了多种提高 Job 并行处理、扩展性的方式。**
   **通常情况下只需要调整 Job 的配置就可以达到扩展处理 Job 的目的。**
   **框架提供了在 Step 级别进行任务的扩展能力。**

### 11.2 多线程 Step

1. **使用 tasklet 的属性 `task-executor` 可以非常容易地将普通的 Step 变成多线程 Step。**

#### 11.2.1 配置多线程 Step

1. 配置示例（原文引用清单，未在语料中展开）。
2. **线程池的配置**（原文引用配置清单）。
3. **执行特征与线程安全警告：**

> [!note] 执行特征
> **在 Step 的读、处理、写执行时，是在一个完整的线程中进行处理的**；
> **另外一个需要注意的是：同一个线程在进行任务处理的时候，其处理的数据是不连续的**——**例如线程 `taskExecutor-1` 在处理完数据 0、1 之后，接下来处理的数据为 10、11。**

> [!warning] 本章最重要的警告（必背）
> **在多线程 Step 中为了保证代码处理的正确性，要求所有在多线程 Step 中处理的对象和操作必须是线程安全的。**
> **但是 Spring Batch 框架提供的大部分 `ItemReader`、`ItemWriter` 等操作都是线程不安全的**——
> **最主要的原因在于 `ItemReader`、`ItemWriter` 提供了可重启特性的支持，在运行期间保存了大量的运行期状态，导致了 `ItemReader`、`ItemWriter` 操作均是有状态的，不能直接运用在多线程步中。**

> [!warning] 语料缺失说明
> 原文**缺少 11.2.2**（编号从 11.2.1 直接跳到 11.2.3），如实标注。

#### 11.2.3 线程安全 Step

1. **`JdbcCursorItemReader` 不是线程安全的，不能直接使用于多线程 Step 中。**
   **一个简单的方法是对 `read` 操作使用关键字 `synchronized` 进行同步执行，这样可以保证在执行过程中保证线程安全性。**

> [!note] 为什么 synchronized 可接受
> **使用 `synchronized` 会造成多线程读取时候的阻塞，考虑在批处理的作业中读操作通常是非常轻量级的，更多的处理器资源都消耗在处理操作、写操作上。**
> **因此对读操作的同步等待通常不会造成性能瓶颈。**
> **如果在实际的业务开发中同步读导致性能问题，我们可以采取数据分区的功能来解决。**

2. **为了使 `JdbcCursorItemReader` 保证线程安全的，我们实现一个同步的 `SynchronizedItemReader`。**
3. 配置（原文引用配置清单）。

> [!warning] 原文笔误与表述标注
> ① `JdbcCursorltemReader`、`SynchronizedltemReader` 中的 `ltem` 是大写 i，应为 **`JdbcCursorItemReader` / `SynchronizedItemReader`**；
> ② "考虑下载批处理的作业中"应为"**考虑到**在批处理的作业中"。

#### 11.2.4 可重启的线程安全 Step

1. **实现了线程安全的读组件，但是上面的实现并不支持重启操作。**

2. **解决思路：Flag 字段法**

> [!note] 做法
> **数据库读取组件 `JdbcCursorItemReader`**——**我们可以友好地设计数据库表，在读取的表中增加一个字段 `Flag`，用于标识当前的记录是否已经读取并处理成功**：
> - **如果处理成功则标识 `Flag=true`**；
> - **等下次重新读取的时候，对于已经成功读取且处理成功的记录直接跳过处理**；
> - **需要在数据处理成功后，通过 `JdbcTemplate` 模板将 `Flag` 的标识值写入到对应的数据库记录中。**

3. **配置：通过 sql 语句，得到 `flag=false` 的记录。**

4. **在处理阶段进行数据库记录的修改，需要重新实现处理类 `CreditBillProcessor`，用于更新被读到的数据的 `flag`。**

> [!warning] 原文笔误标注
> 原文写作 `JdbcCursodtemReader`（`Cursodtem` 混入了 `d`），应为 **`JdbcCursorItemReader`**。

### 11.3 并行 Step

1. **Spring Batch 框架提供了并行 Step 的能力。可以通过 `Split` 元素来定义并行的作业流。**

> [!note] 优点
> **配置并行执行的 Step 非常的简单，只需要使用 Spring Batch 框架提供的 `Split` 元素就可以完成，无须额外地编写任何的代码**，**将复杂度和业务代码的实现进行了有效的隔离，简化了开发难度**。

2. **局限与下一步**
   **并行 Step 提供了在一个节点上横向处理**；**随着作业处理量的增加，有可能一台节点无法满足 Job 的处理**，**此时我们可以采用远程 Step 的方式将多个机器节点组合起来完成一个 Job 的处理**。

### 11.4 远程 Step

1. **远程分块是一个把 step 进行技术分割的工作，不需要对处理数据的结构有明确了解。**
   **任何输入源都能够使用单进程读取并在动态分割后作为"块"发送给远程的工作进程。**
   **远程进程实现了监听者模式，反馈请求、处理数据，最终将处理结果异步返回。**
   **请求和返回之间的传输会被确保在发送者和单个消费者之间。**

#### 11.4.1 远程 Step 框架

1. **在 Spring Batch 中对远程 Step 没有默认的实现，但是提供了远程 Step 的框架**，**通过框架可以方便地扩展出远程 Step 的实现**。

2. **远程 Step 技术本质上是将对 Item 读、写的处理逻辑进行分离**：
   - **通常情况下读的逻辑放在一个节点进行操作，将写操作分发到另外的节点执行**；
   - **在 Master 节点，作业步负责读取数据，并将读取的数据通过远程技术发送到指定的远端节点上，进行处理，处理完毕后 Master 负责回收 Remote 端执行的情况**；
   - **在 Spring Batch 框架中通过两个核心的接口来完成远程 Step 的任务，分别是 `ChunkProvider` 与 `ChunkProcessor`。**

3. **实现来源：**
   **在 Spring Batch 中对远程 Step 没有默认的实现**，**但 Spring 中提供了另外一个项目——`Spring Batch Integration`（SI）项目，将 Spring Batch 框架和 Spring Integration 做了集成**，**可以通过 Spring Integration 提供的远程能力实现远程 Step**。

| 核心接口 | 侧 |
|---|---|
| **`ChunkProvider`** | Master 侧（提供数据块） |
| **`ChunkProcessor`** | Remote 侧（处理数据块） |

#### 11.4.2 基于 SI 实现远程 Step

1. **Spring Batch Integration 项目中提供了远程 Step 的能力，关键是利用了 SI 提供的远程队列的能力。**

### 11.5 分区 Step

1. **通过将任务进行分区，不同的 Step 处理不同的任务数据达到提高 Job 效率的功能。**
   **分区模式需要对数据的结构有一定的了解**，**如主键的范围、待处理的文件的名字等**。
   **这种模式的优点在于分区中每一个元素的处理器都能够像一个普通 Spring Batch 任务的单步一样运行。**
   **分区理论上比远程更有扩展性，因为分区并不存在从一个地方读取所有输入数据并进行序列化的瓶颈。**

2. **分区作业典型的可以分成两个处理阶段：数据分区、分区处理。**

#### 11.5.0 两个处理阶段

**3. 数据分区**

> [!note] 定义
> **根据特殊的规则（例如：根据文件名称、数据的唯一性标识、或者哈希算法）将数据进行合理地切片**，**为不同的切片生成数据执行上下文 `ExecutionContext`、作业步执行器 `StepExecution`**。
> - **可以通过接口 `Partitioner` 生成自定义的分区逻辑**；
> - **Spring Batch 批处理框架默认对多文件实现 `org.springframework.batch.core.partition.support.MultiResourcePartitioner`**；
> - **可以自行扩展接口 `Partitioner` 来实现自定义的分区逻辑**。

**4. 分区处理**

> [!note] 定义
> **通过数据分区后，不同的数据已经被分配到不同的作业步执行器中**，接下来**需要交给分区处理器进行作业**，**分区处理器可以在本地执行也可以在远程执行被划分的作业**。
> - **接口 `PartitionHandler` 定义了分区处理的逻辑**；
> - **Spring Batch 批处理框架默认实现了本地多线程的分区处理 `org.springframework.batch.core.partition.support.TaskExecutorPartitionHandler`**；
> - **可以自行扩展接口 `PartitionHandler` 来实现自定义的分区处理逻辑**。

| 阶段 | 默认实现 | 自定义扩展点 |
|---|---|---|
| **数据分区** | **`MultiResourcePartitioner`**（多文件） | 扩展 **`Partitioner`** |
| **分区处理** | **`TaskExecutorPartitionHandler`**（本地多线程） | 扩展 **`PartitionHandler`** |

#### 11.5.1 关键接口

1. **在 Spring Batch 中有如下接口支持分区：`PartitionHandler`、`StepExecutionSplitter`、`Partitioner`。**

> [!note] 三者分工
> - **`PartitionHandler`**：**知道执行结构——它需要将请求发送到远程步骤并使用任何可以使用的远程技术收集计算结果**。**`PartitionHandler` 是一个 SPI**，**Spring Batch 通过 `TaskExecutor` 为本地执行提供了一个默认实现**，**在需要进行有大量 I/O 操作的并发处理时，这个功能是很有用的**；
> - **`Partitioner`**：**接口定义了根据数据结构将作业进行分区，生成执行上下文 `ExecutionContext`**；
> - **`StepExecutionSplitter`**：**根据给定 `Partitioner` 产生的执行上下文生成作业步执行器，然后交给 `PartitionHandler` 来进行处理**。

##### 11.5.1.1 Partitioner

1. **`Partitioner` 接口定义了如何根据给定的分区规则进行创建作业步执行分区的上下文。**
   **每个分区的上下文需要根据对应的分区规则来计算当前分区的处理情况。**

##### 11.5.1.2 StepExecutionSplitter

1. **`StepExecutionSplitter` 接口定义了如何根据给定的分区规则进行创建作业步执行分区的执行器。**

##### 11.5.1.3 PartitionHandler

1. **`PartitionHandler` 接口定义了分区处理的逻辑**：**根据给定的 `StepExecutionSplitter` 进行分区，并执行，最后将执行的结果进行收集，最终反馈到前端。**

> [!warning] 原文笔误标注
> 原文 "PartitionHandler 知道执行结构•"中的 `•` 应为标点错误（应为逗号/句号）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 批处理的 3 个特点与 3 个阶段？Spring Batch 是调度框架吗？常用的调度框架有哪些？
> 2. Spring Batch 三层架构各自包含什么？核心层有哪些类？基础架构层提供哪些模板？
> 3. 面向 Item（1.X）与面向 Chunk（2.0+）在提交间隔 = 3 时，读/写各被调用几次？
> 4. `ItemTransformer` 与 `ItemProcessor` 的关系？1.X 元数据接口与 2.X 新增的两个接口？
> 5. 远程分块 vs 分区：谁需要了解数据结构？谁有单点读瓶颈？两个分区接口叫什么？
> 6. Spring Batch 2.2 的四个新特性？命名空间 XSD 地址？
> 7. `Job`、`JobInstance`、`JobExecution` 三者的区别？`JobInstance` 由什么区分？
> 8. Job Instance 的 4 条小结是什么？`JobParameters` 支持哪 4 种类型、对应哪张表？
> 9. Job 的 6 个主要属性与 6 个主要子元素分别是什么？
> 10. `restartable` 默认是什么？即使配置了可重启，还要满足什么条件？
> 11. Job/Step 拦截器的 `before`/`after` 执行顺序？拦截器抛异常会导致什么状态？
> 12. `DefaultJobParametersValidator` 的 `requiredKeys` / `optionalKeys` 语义？多余参数会怎样？
> 13. 抽象 Job/Step 的 `abstract` 与 `parent`？`merge=true/false` 的区别？
> 14. Step Scope 的作用？Late Binding 在 Step Scope 中可用的三个实体是什么？
> 15. `JobLauncher` / `JobExplorer` / `JobOperator` 三者职责？同步 vs 异步 `JobLauncher` 的取舍与配置属性？
> 16. `CommandLineJobRunner` 的四个参数？`options` 支持哪四个？`jobIdentifier` 在 restart/stop/abandon 时传什么？
> 17. `ExitStatus` 与 `BatchStatus` 默认一致吗？自定义退出码要实现哪个接口？
> 18. `JobOperator.stop()` 返回 true/false 分别表示什么？为什么 stop 后 Job 不会立即终止？
> 19. 业务停止 Job 用什么方法？为什么不建议在读/处理/写业务里终止？
> 20. `start-limit` 默认值？分区 Step 通常设为多少？`allow-start-if-complete` 的作用？
> 21. `no-rollback-exception-classes` 的作用？举例的异常类型是什么？
> 22. `commit-interval=5` 的含义？`chunk-completion-policy` 与 `commit-interval` 能同时配吗？
> 23. 跳过的三个配置属性？`skip-limit` / `skippable-exception-classes` / `skip-policy`（接口全名）？
> 24. 重试的五个配置项？`RetryPolicy` 的四个方法？
> 25. `reader-transactional-queue` 与 `processor-transactional` 的 true/false 语义？默认值？
> 26. Chunk 阶段五类拦截器？读、处理、写三者是否有嵌套关系？
> 27. `ItemStream` 的三个方法？为什么它能支持重启？只实现 `ItemReader` 能重启吗？
> 28. 为什么现有服务通常**不能**直接被 `ItemReaderAdapter` 使用？需要加什么？
> 29. 写操作本身是事务性的（DB/JMS）时，还需要实现 `ItemStream` 才能重启吗？有状态写呢？
> 30. `ItemWriter.write()` 的参数类型是什么？List 大小由什么决定？
> 31. `ItemWriterAdapter` 与 `PropertyExtractingDelegatingItemWriter` 的区别？后者的关键属性叫什么、用什么接口抽值？
> 32. `ItemProcessor` 返回 `null` 表示什么？数据过滤 vs 异常跳过的区别？两个统计方法叫什么？
> 33. `ValidatingItemProcessor` 的 `filter=true/false` 分别是什么行为？`Validator` 接口全名与失败时抛的异常类型？
> 34. 一个 Chunk 只能配一个 `ItemProcessor` 时怎么执行多个处理器？叫什么、关键属性是什么？
> 35. `ItemProcessorAdapter` 的两个约束（参数类型/返回值类型）？配置属性叫什么？
> 36. 顺序 Flow 用什么属性？条件 Flow 用哪两种方式？`next` 的 `on`/`to` 各指什么？
> 37. `BatchStatus` 与 `ExitStatus` 的区别？各对应哪张表的哪个字段？`BatchStatus` 有几种？
> 38. `JobExecutionDecider` 接口全名？唯一方法的参数与返回值？
> 39. 并行 Flow 用什么元素？前提是什么？
> 40. Flow 的四种子元素？FlowStep 与直接使用 Flow 的区别？JobStep 与 FlowStep 的区别？
> 41. Step 间共享数据靠什么？哪些组件可以访问 `ExecutionContext`？
> 42. `end` / `stop` / `fail` 三个终止元素各自的结果 `BatchStatus` 与**能否重启**？
> 43. 健壮 Job 的三个特性？Skip 拦截器**什么时候**执行？Read/Process/Write 三阶段发生跳过时框架分别怎么做？
> 44. 默认的跳过策略实现类？`AlwaysSkipItemSkipPolicy` 的行为？
> 45. `RetryListener` 的 `open`/`close` 是否只在发生重试时执行？为什么？
> 46. 重试模板的 7 个角色？`RetryCallback` 的方法名是什么？
> 47. 重启的 5 条规则？
> 48. **为什么 Spring Batch 提供的大部分 `ItemReader`/`ItemWriter` 不是线程安全的？**两种解决办法分别是什么？
> 49. 多线程 Step 用什么属性配置？同一线程处理的数据是否连续？
> 50. 远程 Step 的两个核心接口？默认实现来自哪个项目？分区的两个阶段与各自默认实现/扩展点？

## 相关笔记

- [[Spring Batch]]
- **Job**
- **Step**
- **ItemReader**
- **ItemProcessor**
- **ItemWriter**
- **JobRepository**
- **JobLauncher**
- **JobExplorer**
- **JobOperator**
- **ExecutionContext**
- **Chunk**
- **Tasklet**
- **Skip**
- **Retry**
- **Restart**
- **Step Scope**
- **Late Binding**
- **Step Flow**
- **Partitioning**
- **Remote Chunking**
- **Spring**
- [[Spring Web]]

