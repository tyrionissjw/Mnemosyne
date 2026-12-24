---
title: Spring Batch Reference Documentation
source: "spring-batch-reference.pdf"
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
source_chars: 516657
---

# Spring Batch Reference Documentation

> [!abstract] 全局主线（一句话记住这本书）
> **Spring Batch 5.0.1 是一套「以 **JobRepository** 元数据为中枢、以 **Chunk** 为事务边界、以 **ItemReader**/**ItemProcessor**/**ItemWriter** 三件套为处理单元」的企业级批处理框架。**
> 全书 15 章 + 4 个附录，逻辑上分成五段：
> 1. **世界观**（第 1-3 章）：为什么需要批处理、批处理的通用原则与策略、以及 Spring Batch 的**领域语言**（`Job`/`Step`/`JobInstance`/`JobExecution`/`StepExecution`/`ExecutionContext`/`JobLauncher`/`JobRepository`）。
> 2. **装配与运行**（第 4-5 章）：怎么配置 `Job` 与 `Step`、`JobRepository`、`JobLauncher`；chunk-oriented 处理的 `commit-interval`、**重试与跳过**、回滚控制、事务属性、`ItemStream` 注册、**监听器**；以及 **作业流**（`next`/`on`/`from`/`to`/`end`/`stopAndRestart`/split）。
> 3. **数据读写**（第 6-7 章）：全部内置 `ItemReader`/`ItemWriter`（平面文件 / XML / JSON / 多文件 / 数据库 cursor 与 paging / 消息 / NoSQL / 特殊格式）与 `ItemProcessor` 的组合、过滤、校验、容错。
> 4. **规模化**（第 8 章 + 第 9-10 章）：多线程 Step、并行 Step、远程 chunking、**分区**；以及底层 `Repeat` 与 `Retry` 两个模板。
> 5. **工程实践**（第 11-15 章 + 附录）：[[单元测试]]、常见批处理模式、Spring Integration 集成、监控指标（Micrometer）、链路追踪；附录给出**元数据表 DDL 与字段含义**、事务与批处理的相互作用、术语表。

> [!tip] 复习策略
> 先背熟第 3 章的**领域语言关系图**（`JobInstance` = Job + 标识性参数；`JobExecution` = 一次运行；`StepExecution` = 一个步骤的一次运行；`ExecutionContext` = 键值状态袋），
> 再攻第 5.1 节的 **chunk 事务边界**（这是全书最容易踩坑的地方），最后用第 6 章的 `ItemReader`/`ItemWriter` 清单做检索式复习。

> [!note] 页码约定
> 本笔记标题中的页码采用**原书印刷页码**（即目录中标的页码）。语料 PDF 的物理页码 = 印刷页码 + 9（例如 `<<<PAGE 30>>>` 对应印刷第 21 页）。图表索引同样按印刷页码给出。

---

## 目录概览（对应原书 Table of Contents）

| 章 | 主题 | 印刷页 | 复习优先级 |
|---|---|---|---|
| 1 | Spring Batch Introduction | 2 | 中（理念与批处理策略，面试常问） |
| 2 | What's New in Spring Batch 5.0 | 13 | 高（升级必看，破坏性变更集中） |
| 3 | The Domain Language of Batch | 21 | **极高**（领域语言，全书地基） |
| 4 | Configuring and Running a Job | 33 | **极高** |
| 5 | Configuring a Step | 62 | **极高**（chunk/跳过/重试/流） |
| 6 | ItemReaders and ItemWriters | 110 | **极高**（实现类清单，查表用） |
| 7 | Item processing | 171 | 高 |
| 8 | Scaling and Parallel Processing | 180 | 高 |
| 9 | Repeat | 191 | 中（底层模板） |
| 10 | Retry | 196 | 中（底层模板） |
| 11 | Unit Testing | 197 | 中 |
| 12 | Common Batch Patterns | 204 | 高（实战套路） |
| 13 | Spring Batch Integration | 220 | 中（远程分区/chunking 落在此处） |
| 14 | Monitoring and metrics | 248 | 低 |
| 15 | Tracing | 250 | 低 |
| A | List of ItemReaders and ItemWriters | 251 | 检索 |
| B | Meta-Data Schema | 255 | **高**（表结构与字段） |
| C | Batch Processing and Transactions | 263 | 高 |
| D | Glossary | 270 | 检索 |

---

## 第 1 章 Spring Batch Introduction（p2）

> [!abstract] 本章主线
> Spring Batch 是**轻量级、全面的批处理框架**，构建在 Spring 编程模型之上；它**不是调度框架**，而是**与调度器（Quartz / Tivoli / Control-M）协同工作**。

### 核心定位

企业级应用中需要**批量处理（bulk processing）**的典型业务操作：

| 业务操作类型 | 说明 | 例子 |
|---|---|---|
| 自动化、复杂的大批量信息处理 | 最有效地在**无用户交互**下处理，通常是**基于时间的事件** | 月末计算、通知、信函 |
| 周期性应用复杂业务规则 | 在**超大数据集**上重复处理 | 保险理赔判定、费率调整 |
| 内外系统信息集成 | 需要**格式化、校验**，并以**事务方式**写入记录系统（system of record） | 企业每天用批处理处理**数十亿笔交易** |

> [!note] 一句话定位
> Spring Batch = POJO 开发方式 + Spring 基础设施 + 企业级批处理服务。
> 它**不是调度框架**（not a scheduling framework），商业/开源调度器很多（Quartz、Tivoli、Control-M），Spring Batch 的定位是**配合调度器而不是取代调度器**。

### Spring Batch 提供的可复用能力

- **基础能力**：日志记录与追踪（logging/tracing）、**事务管理**、作业处理统计、作业重启（job restart）、跳过（skip）、资源管理。
- **高级能力**：通过**优化（optimization）与分区（partitioning）**技术支持**极高吞吐量、高性能**的批处理作业。
- **适用场景跨度**：简单（读文件入库、跑存储过程）→ 复杂（数据库之间搬运海量数据并转换）。

### 1.1 Background（p2）

> [!note] 背景要点
> - 开源社区长期聚焦于 **web 与微服务架构框架**，**基于 Java 的批处理架构框架**缺乏关注 —— 尽管企业 IT 环境中持续存在此类需求。
> - 缺少**标准的、可复用的批处理架构** → 导致大量**一次性（one-off）、自建（in-house）解决方案**在企业内部蔓延。
> - **SpringSource（现 VMware）+ Accenture** 合作填补这一空白：
>   - Accenture 贡献**此前专有的批处理架构框架** + committer 资源；其经验横跨 **COBOL on mainframes → C++ on Unix → Java anywhere** 几代平台。
>   - SpringSource 提供技术深度 + Spring 编程模型。
>   - 双方与**多个客户**协作，把真实约束输入到设计中。

### 1.2 Usage Scenarios（p3）

典型批程序的**三步骨架**：

1. 从**数据库、文件或队列**读取**大量记录**；
2. 以某种方式**处理**数据；
3. 以**修改后的形式写回**。

Spring Batch 自动化这个**基本批处理迭代**，把相似事务**作为一组（as a set）**处理，通常运行在**离线环境、无任何用户交互**。

> [!note] 竞争定位
> 原文宣称：Spring Batch 是**唯一**（the only）提供健壮的、**企业级规模（enterprise-scale）**解决方案的开源批处理框架。

#### 1.2.1 Business Scenarios（p3）

Spring Batch 支持的业务场景（**必背清单**）：

| 场景 | 原文 | 对应框架能力 |
|---|---|---|
| 周期性提交批处理 | Commit batch process periodically | 调度器 + `JobLauncher` |
| 并发批处理 | Concurrent batch processing: parallel processing of a job | 第 8 章 **分区**/并行 |
| 分阶段的、企业消息驱动处理 | Staged, enterprise message-driven processing | 第 13 章 Spring Integration |
| 大规模并行批处理 | Massively parallel batch processing | `PartitionStep` + 远程分区 |
| 失败后手动或定时重启 | Manual or scheduled restart after failure | `restartable` / `JobOperator.restart()` |
| 依赖步骤的顺序处理 | Sequential processing of dependent steps（可扩展到工作流驱动） | `next()` / `on()` |
| 部分处理：跳过记录 | Partial processing: skip records（例如回滚时） | `skip-limit` / `SkipPolicy` |
| 整批事务 | Whole-batch transaction（小批量，或已有存储过程/脚本） | `TaskletStep`（单事务） |

#### 1.2.2 Technical Objectives（p4）

> [!note] 七条技术目标（原文逐条，浓缩为表格）
> | 目标 | 具体含义 |
> |---|---|
> | 1. 使用 Spring 编程模型 | 开发者专注**业务逻辑**，框架负责**基础设施** |
> | 2. 清晰的关注点分离 | 基础设施 / 批处理执行环境 / 批处理应用 三者分离 |
> | 3. 核心执行服务以**接口**形式提供 | 所有项目都可自行实现 |
> | 4. 提供**开箱即用**的简单默认实现 | "out of the box" |
> | 5. 易配置、易定制、易扩展 | 全层次使用 Spring 框架 |
> | 6. 核心服务可替换/扩展且**不影响基础设施层** | 可插拔 |
> | 7. 简单部署模型 | 架构 JAR 与应用**完全分离**，Maven 构建 |

### 1.3 Spring Batch Architecture（p4）

> [!info] 建议复习原书图表：第 4 页 - Figure 1. Spring Batch Layered Architecture
> 该图给出 **Application / Batch Core / Infrastructure** 三层；
> 核心结论是**「应用代码只依赖 Core，Core 与 Application 又共同构建在同一套 Infrastructure 之上」——因此替换任意一层实现都不会波及其它层**。

三层架构详解：

| 层 | 内容 | 关键类 |
|---|---|---|
| **Application** | 开发者编写的全部批处理作业与自定义代码 | 自定义 `Job`、`Step`、`ItemReader/Processor/Writer` |
| **Batch Core** | 启动与控制批处理作业所需的**核心运行时类** | `JobLauncher`、`Job`、`Step` 的实现 |
| **Infrastructure** | 通用 reader/writer 与服务 | `ItemReader`、`ItemWriter`、`RetryTemplate`（retry 是**独立库**） |

> [!warning] 易错点：Infrastructure 同时被两方使用
> `RetryTemplate` 既被**应用开发者**使用，也被**核心框架自身**使用（retry 是其自己的库）。
> 这解释了为什么第 10 章「Retry」能独立成章——它不属于 batch 语义，而是通用的重试设施。

#### 1.3.1 General Batch Principles and Guidelines（p5）

构建批处理方案时应考虑的**关键原则与注意点**（原文 10+ 条，逐条不折叠）：

1. **批处理架构通常会影响在线架构，反之亦然** —— 设计时要同时考虑两种架构与环境，尽可能使用**公共构建块**。
2. **尽可能简化** —— 避免在单个批处理应用中构建复杂逻辑结构。
3. **让处理与数据存储物理上靠近**（keep your data where your processing occurs）。
4. **最小化系统资源使用，尤其是 I/O** —— 尽可能在**内存**中完成操作。
5. **审查应用 I/O（分析 SQL 语句）**，避免不必要的物理 I/O。特别要查以下**四个常见缺陷**：
   - 每条事务都读一遍数据，而该数据本可**只读一次并缓存 / 放在工作存储**中；
   - 在同一事务中**重复读取**先前已读过的数据；
   - 造成**不必要的表扫描或索引扫描**；
   - SQL 的 `WHERE` 子句中**没有指定键值**。
6. **不要在批处理运行中做两次同样的事** —— 例如需要汇总数据做报表，应在**初次处理时就递增存储的合计值**，避免报表应用重扫同样的数据。
7. **在批处理应用开始时分配足够内存** —— 避免运行中耗时的重新分配。
8. **对数据完整性永远做最坏假设** —— 插入充分的检查与记录校验。
9. **尽可能实现校验和（checksums）做内部校验** —— 例如平面文件应有**尾部记录（trailer record）**，写明**文件总记录数**与**关键字段的汇总值**。
10. **尽早做压力测试** —— 在**类生产环境**下用**真实数据量**执行。
11. **大批量系统的备份很有挑战**，尤其是与在线应用 7x24 并发运行时：
    - 数据库备份通常在线设计中已考虑周全；
    - **文件备份同样重要**：若系统依赖平面文件，文件备份流程不仅要**就位并形成文档**，还要**定期测试**。

> [!question] 自测：为什么原文强调「扁平文件要有 trailer record」？
> 因为批处理缺乏交互式校验，trailer record（记录总数 + 关键字段汇总）提供了**廉价的整体完整性校验**——读入条数与 trailer 不符即说明文件截断/损坏。

#### 1.3.2 Batch Processing Strategies（p6）

> [!abstract] 本节主线
> 先给出**批处理应用的构建块（building blocks）**，再给出**处理策略（processing strategies）**的选型维度，最后深入讨论**并发 / 并行 / 分区**三种策略及其**锁策略、死锁最小化、参数校验**。

##### 一、标准构建块（把业务逻辑拆解为一系列 step）

| 构建块 | 作用 |
|---|---|
| **Conversion Applications**（转换） | 为外部系统提供/生成的每种文件类型，创建转换应用，把交易记录转换为处理所需的**标准格式**；可部分或全部由翻译工具模块组成 |
| **Validation Applications**（校验） | 确保所有输入/输出记录**正确且一致**；基于文件头尾、校验和/校验算法、记录级交叉检查 |
| **Extract Applications**（抽取） | 从数据库或输入文件读一组记录，**按预定义规则筛选**，写入输出文件 |
| **Extract/Update Applications**（抽取/更新） | 从数据库或输入文件读记录，并由**每条输入记录中的数据驱动**，去改动数据库或输出文件 |
| **Processing and Updating Applications**（处理与更新） | 对来自 extract/validation 的输入交易做处理；通常要**读库取处理所需数据**，可能更新库并生成输出记录 |
| **Output/Format Applications**（输出/格式化） | 读输入文件，按标准格式**重构**记录结构，产出供打印或传输给其它程序/系统的输出文件 |

> [!note] 兜底
> 对**无法用上述构建块搭建**的业务逻辑，应另外提供**一个基础应用外壳（basic application shell）**。

##### 二、标准工具步骤（utility steps）

| 工具 | 定义 | 实现建议 |
|---|---|---|
| **Sort**（排序） | 读输入文件，按记录中的**排序键字段**重新排序后产出输出文件 | 通常由**标准系统工具**完成 |
| **Split**（拆分） | 读单个输入文件，按**某字段值**把每条记录写到若干输出文件之一 | 可定制，也可用**参数驱动的标准系统工具** |
| **Merge**（合并） | 从多个输入文件读记录，产出一个**合并数据**的输出文件 | 同上 |

##### 三、按输入源分类

- **Database-driven**：由从数据库检索的**行或值**驱动；
- **File-driven**：由从文件检索的**记录或值**驱动；
- **Message-driven**：由从**消息队列**检索的消息驱动。

> [!note] 批处理系统的地基 = 处理策略
> 影响策略选取的因素：**预估批处理系统容量**、**与在线系统或其它批处理系统的并发度**、**可用批处理窗口（batch window）**。
> 原文特别提醒：随着越来越多企业要求 **24x7 运行，清晰的批处理窗口正在消失**。

##### 四、典型处理选项（按实现复杂度递增）

| 序 | 选项 | 说明 |
|---|---|---|
| 1 | 批处理窗口内的**常规处理**（离线模式） | 最简单 |
| 2 | **并发**批处理或在线处理 | 需锁策略 |
| 3 | **并行**处理多个不同的批处理运行/作业 | 需避免共享资源 |
| 4 | **分区**（同时处理同一作业的多个实例） | 最复杂，需数据可分割 |
| 5 | 以上选项的**组合** | — |

> [!warning] 关键原则（原文 rule of thumb）
> 批处理的 **commit 与 locking 策略取决于所执行的处理类型**，并且**在线锁策略也应使用同样的原则**。
> 因此**批处理架构不能只是整体架构的事后想法（afterthought）**。

**锁策略的两种选择**：
- 仅使用**普通数据库锁**；
- 在架构中实现**额外的自定义锁服务**：跟踪数据库锁（例如把必要信息存到**专用数据库表**），对请求数据库操作的应用程序**授予或拒绝权限**；该架构还可实现**重试逻辑**，在遇到锁时避免中止批处理作业。

##### 五、四种策略逐一展开

**1. Normal processing in a batch window（批处理窗口内的常规处理）**

- 适用：简单批处理，在**独立批处理窗口**运行，被更新的数据**不**被在线用户或其它批处理进程需要 → **并发不是问题**，可以在批处理运行结束时**做一次单一提交（single commit）**。
- 但原文强调：**多数情况下更稳健的做法更合适**。批处理系统**倾向于随时间增长**（复杂度 + 数据量）。
  > [!warning] 反直觉结论
  > **即使是最简单的批处理系统，也要考虑为「重启-恢复（restart-recovery）」保留提交逻辑。** 如果没有锁策略、又只依赖单一提交点，日后修改批处理程序会很痛苦。

**2. Concurrent batch or on-line processing（并发批处理/在线处理）**

- 对可能**被在线用户同时更新**的数据，批处理**不应锁定任何数据**（无论数据库还是文件）超过**几秒钟**。
- **每几条事务（every few transactions）就提交一次**更新到数据库 → 最小化「对其它进程不可用」的数据比例与不可用时长。
- 减少物理锁的另一种办法：**逻辑行级锁**，两种模式：

| 模式 | 假设 | 机制 | 适用 |
|---|---|---|---|
| **Optimistic locking**（乐观锁） | 记录争用**可能性低** | 表中加 **timestamp 列**；取行时一并取 timestamp；更新时 `WHERE` 用**原始 timestamp**；匹配则更新数据+timestamp，不匹配说明**别人已改过**，更新无法执行 | 更适用于**在线应用** |
| **Pessimistic locking**（悲观锁） | 记录争用**可能性高**，检索时就需获取物理或逻辑锁 | 表中加**专用 lock 列**；取行准备更新时**置标志位**；其它应用取同一行**逻辑上失败**；更新时**清除标志位** | 更适用于**批处理应用** |

> [!warning] 悲观逻辑锁的两个坑
> 1. **初始 fetch 与置标志位之间**也必须维护数据完整性 —— 例如用数据库锁（`SELECT FOR UPDATE`）。
> 2. 该方法与**物理锁有同样的缺点**，只是**更容易构建超时机制**（例如用户午饭时锁未释放，超时后自动释放锁）。

> [!note] 锁粒度：单个记录 vs 逻辑相关的记录组
> 上述两种方案**只解决单条记录的锁定**。实际常需锁定**逻辑相关的一组记录**：
> - 物理锁：必须非常小心管理以**避免潜在死锁**；
> - 逻辑锁：通常最好构建**逻辑锁管理器（logical lock manager）**，它理解要保护的**逻辑记录组**，能保证锁**一致且无死锁**；通常用自己的表做锁管理、争用报告、超时机制等。

**3. Parallel Processing（并行处理）**

- 让**多个批处理运行或作业并行**以最小化总耗时。
- 前提：**作业之间不共享相同的文件、数据库表或索引空间**。若共享，应使用**分区数据**来实现。
- 另一种做法：构建架构模块，用**控制表（control table）**维护相互依赖 —— 每个共享资源一行，记录**是否被某应用占用**；并行作业从该表检索信息以决定能否访问资源。
- 若数据访问不是问题，可用**额外线程**并行处理；大型机环境传统上使用 **parallel job classes** 保证所有进程有足够 CPU 时间。
- 其它关键问题：**负载均衡**、**通用系统资源可用性**（文件、数据库缓冲池等）。
  > [!warning] 控制表本身很容易变成关键资源（critical resource）/ 瓶颈。

**4. Partitioning（分区）**

- 让**大型批处理应用的多个版本并发运行**，目的是**减少长批处理作业所需的耗时**。
- 可成功分区的过程：输入文件**可拆分**，或主数据库表**可分区**，从而让应用运行于**不同的数据集**。
- 分区后的过程**必须设计为只处理分配给它的数据集**。
- 分区架构必须**与数据库设计、数据库分区策略紧密绑定**；数据库分区**不一定**意味着物理分区（尽管多数情况下建议物理分区）。

> [!info] 建议复习原书图表：第 9 页 - Figure 2. Partitioned Process
> 该图展示「一个作业被切成 N 个分区、每个分区只处理自己那段数据」的拓扑；
> 核心结论是**分区数应可动态配置**（自动配置可基于**输入文件大小**与**输入记录数**），且要同时支持**自动配置**与**用户控制配置**。

##### 六、4.1 Partitioning Approaches（分区方法，原文 6 种，逐条不折叠）

| # | 方法 | 机制 | 优点 | 缺点 / 代价 |
|---|---|---|---|---|
| 1 | **Fixed and Even Break-Up of Record Set**（固定且均匀的等分） | 把输入记录集切成**偶数份**（例如 10 份，每份恰好 1/10）；每份由一个 batch/extract 应用实例处理。需要**预处理**来拆分，拆分结果是**下界与上界的位置号**，作为输入限制处理范围 | 概念简单、边界明确 | **预处理开销可能很大** —— 必须计算并确定每份的边界 |
| 2 | **Break up by a Key Column**（按键列拆分） | 按某键列（如 location code）拆分，把每个键的数据分配给一个批处理实例。分配方式二选一：① 由**分区表**分配；② 按**值的区间**分配（如 0000-0999、1000-1999） | 语义清晰 | ① 新增值需**手动重新配置**；② 每个实例处理的数量取决于**列值分布**（可能 0000-0999 巨多、1000-1999 极少），且**无法动态配置实例数**。两种子选项**都无法实现最优均匀分布** |
| 3 | **Breakup by Views**（按视图拆分） | 本质是「按键列拆分」但**在数据库层面**做：把记录集拆成若干 **view**，每个应用实例处理时命中特定 view（而非主表），拆分通过 **grouping** 完成 | 无需改应用逻辑 | 新增数据值时必须**把新组纳入某个 view**；**无动态配置能力** —— 实例数变化就得改 view |
| 4 | **Addition of a Processing Indicator**（增加处理指示列） | 输入表**新增一列作指示器**：预处理时全部标记为「未处理」；取记录时按「未处理」条件读取，读到（**带锁**）后标记为「处理中」；完成后更新为「完成」或「错误」 | **可以不变动地启动多个实例** —— 附加列保证记录只被处理一次 | **表的 I/O 会动态增加**；若是更新型批处理应用，因**反正要写**，该影响被削弱 |
| 5 | **Extract Table to a Flat File**（导出表到平面文件） | 把表**导出成平面文件**，再把文件**切成多段**，各段作为批处理实例的输入 | 实现直接、可动态配置（改**文件切分脚本**即可） | **导出 + 切分的额外开销可能抵消多分区带来的收益** |
| 6 | **Use of a Hashing Column**（使用哈希列） | 在数据库表上增加**哈希列（key 或 index）**，该列带指示器表明**哪个实例**处理本行。例如 3 个实例：'A'→实例1，'B'→实例2，'C'→实例3；检索时 `WHERE` 增加条件选特定指示器；插入时该字段默认给某实例（如 'A'） | **增加实例很容易** —— 只需跑一个简单批应用**重新分布指示器**即可 | 需要一个额外的批处理来**再均衡（redistribute）**负载；新行累积到一定数量后需在**批处理窗口之外**跑该作业 |

##### 七、4.2 Database and Application Design Principles（数据库与应用设计原则）

> [!note] 分区表（partition table）设计规范
> 支持「运行在分区数据库表上、使用键列方式」的多分区应用的架构，应包含**一个中央分区存储库（central partition repository）**存放分区参数 —— 提供灵活性、保证可维护性。该存储库通常**就是一张表**，称为**分区表（partition table）**。
>
> - 存储的信息是**静态的**，一般由 **DBA** 维护；
> - 每个分区**一行**；
> - 必备列（4 个）：
>   1. **Program ID Code**（程序 ID 码）
>   2. **Partition Number**（分区的逻辑 ID）
>   3. **Low Value of the database key column for this partition**（本分区键列下界）
>   4. **High Value of the database key column for this partition**（本分区键列上界）
>
> **启动流程**：程序启动时，`program id` 与 `partition number` 由架构（具体是 **control processing tasklet**）传给应用；若使用键列方式，应用用这两个变量**读分区表**以确定要处理的数据范围。
>
> **分区号还必须在整个处理过程中被使用**，用于：
> - 追加到**输出文件**或**数据库更新**中，以便 **merge 过程**正常工作；
> - 向**批处理日志**报告正常处理、向**架构错误处理器**报告错误。

##### 八、4.3 Minimizing Deadlocks（最小化死锁）

- 应用**并行运行或分区**时，可能发生**数据库资源争用与死锁**；数据库设计团队必须**尽可能消除潜在争用**（作为数据库设计的一部分）。
- 开发人员必须确保**数据库索引表**的设计兼顾**死锁预防**与**性能**。
- **死锁或热点（hot spots）常出现在管理类或架构类表**上：日志表、控制表、锁表 —— 这些影响也要纳入考虑。
- **真实的压力测试**是识别架构中潜在瓶颈的关键。
- 为最小化冲突影响，架构应提供**等待-重试（wait-and-retry）间隔**服务：当连接数据库或遇到死锁时，**内置机制响应特定数据库返回码**，不是立即报错，而是**等待预定时间后重试**。

##### 九、4.4 Parameter Passing and Validation（参数传递与校验）

> [!note] 透明性原则
> 分区架构应对应用开发者**相对透明**：架构应完成以分区模式运行应用相关的**所有任务**，包括：
> 1. 应用启动前**检索**分区参数；
> 2. 应用启动前**校验**分区参数；
> 3. 启动时**传递**参数给应用。

校验必须包含的检查：

| 检查项 |
|---|
| 应用是否有**足够的分区**覆盖**整个数据范围** |
| 分区之间**没有间隙（no gaps）** |

若数据库本身是分区的，还需额外校验以确保**单个分区不会跨数据库分区**。

架构还必须考虑**分区的合并（consolidation of partitions）**，关键问题：

> [!question] 分区合并的两个关键问题（原文提出但未给出唯一答案）
> 1. **是否必须等所有分区都完成**才能进入下一个 job step？
> 2. **如果某个分区中止（aborts）**会怎样？

> [!note] 原文衔接说明
> 1.3.2 节末尾原文有一句：*"This section shows the major highlights of Spring Batch 5. For more details, please refer to the migration guide."* —— 这句出现在第 12 页（印刷页）**第 2 章之前**，与 1.3.2 的批处理策略内容**不衔接**，属于原文排版/内容上的错位，此处如实标注。

---

## 第 2 章 What's New in Spring Batch 5.0（p13）

> [!abstract] 本章主线
> Spring Batch 5.0 的 **9 大主题**：Java 17 基线、依赖大升级、基础设施配置更新、测试配置更新、**作业参数处理更新**、**执行上下文序列化更新**、`SystemCommandTasklet` 更新、新特性、裁剪（Pruning）。
> **升级 4.x → 5.x 时，破坏性变更集中在 2.3（基础设施配置）、2.4（作业参数）、2.5（执行上下文序列化）三节。**

### 2.1 Java 17 Requirement（p13）

- Spring Batch 在 **Java 版本与第三方依赖**两方面都**跟随 Spring Framework 的基线（baselines）**。
- Spring Batch 5 → Spring Framework **6** → 需要 **Java 17** → 因此 Spring Batch 的 Java 版本要求**提升到 Java 17**。

### 2.2 Major dependencies upgrade（p13）

统一升级到的版本：

| 依赖 | 版本 |
|---|---|
| Spring Framework | 6 |
| Spring Integration | 6 |
| Spring Data | 3 |
| Spring AMQP | 3 |
| Spring for Apache Kafka | 3 |
| Micrometer | 1.10 |

同时完成两项迁移：

- **Jakarta EE 9**（`javax.*` → `jakarta.*`）
- **Hibernate 6**

### 2.3 Batch Infrastructure Configuration Updates（p13）

包含 5 项（含后面 2.9 的事务支持，此处原文列了 4 项 + 事务支持）：

1. Data Source and Transaction manager Requirement Updates
2. Transaction Manager Bean Exposure
3. New annotation attributes in `@EnableBatchProcessing`
4. New configuration class for infrastructure beans
5. Transaction support in `JobExplorer` and `JobOperator`（见 2.9）

#### 2.3.1 Data Source and Transaction manager Requirement Updates（p14）

> [!warning] 破坏性变更 #1：Map-based JobRepository 被彻底移除
> 历史上 Spring Batch 曾提供 **map-based job repository 与 job explorer** 实现，用于**内存型 job repository**。
> - 这些实现在 **v4 被弃用（deprecated）**；
> - 在 **v5 被完全移除（completely removed）**。
> - **推荐替代方案**：使用 **JDBC-based 实现 + 嵌入式数据库**（如 **H2、HSQL** 等）。
>
> 在 v5 中，`@EnableBatchProcessing` 配置的是**基于 JDBC 的 `JobRepository`**，因此**必须在应用上下文中定义 `DataSource` 与 `PlatformTransactionManager` 两个 bean**。`DataSource` bean 可以指向**嵌入式数据库**，从而实现「内存型 job repository」的效果。

#### 2.3.2 Transaction Manager Bean Exposure（p14）

> [!warning] 破坏性变更 #2：`@EnableBatchProcessing` 不再暴露事务管理器 bean
> - 直到 **4.3**，`@EnableBatchProcessing` 都会在应用上下文中**暴露一个 transaction manager bean**。
> - 虽然多数情况下方便，但**无条件暴露**会**干扰用户自定义的事务管理器**。
> - 本版本中，`@EnableBatchProcessing` **不再**在应用上下文中暴露 transaction manager bean。

#### 2.3.3 New annotation attributes in EnableBatchProcessing（p14）

v5 的 `@EnableBatchProcessing` 增加了新属性，用于指定**配置 Batch 基础设施 bean 时要用哪些组件与参数**。

```java
@Configuration
// dataSourceRef / transactionManagerRef 指向应用上下文中的 bean 名
@EnableBatchProcessing(dataSourceRef = "batchDataSource", transactionManagerRef = "batchTransactionManager")
public class MyJobConfiguration {
    @Bean
    public Job job(JobRepository jobRepository) {
        return new JobBuilder("myJob", jobRepository)
                // define job flow as needed
                .build();
    }
}
```

> [!note] 关键点
> - `batchDataSource` 与 `batchTransactionManager` 是**应用上下文中 bean 的引用名**，将被用于配置 `job repository` 与 `job explorer`。
> - **不再需要定义自定义 `BatchConfigurer`** —— 该类在 v5 **已被移除**。
> - 注意 `JobBuilder` 的构造器签名是 `new JobBuilder(String name, JobRepository jobRepository)`（v5 新签名，v4 是 `JobBuilderFactory`）。

#### 2.3.4 New configuration class for infrastructure beans（p15）

新增 **`DefaultBatchConfiguration`** 配置类，可作为 `@EnableBatchProcessing` 的**替代方案**来配置基础设施 bean。该类提供**带默认配置**的基础设施 bean，可按需定制。

```java
@Configuration
class MyJobConfiguration extends DefaultBatchConfiguration {
    @Bean
    public Job job(JobRepository jobRepository) {
        return new JobBuilder("myJob", jobRepository)
                // define job flow as needed
                .build();
    }
}
```

说明：注入到 `Job` bean 定义中的 `JobRepository` bean，**由 `DefaultBatchConfiguration` 类定义**。

定制方式：**重写对应的 getter**。例如覆盖 job repository / job explorer 使用的**默认字符编码**：

```java
@Configuration
class MyJobConfiguration extends DefaultBatchConfiguration {
    @Bean
    public Job job(JobRepository jobRepository) {
        return new JobBuilder("job", jobRepository)
                // define job flow as needed
                .build();
    }

    @Override
    protected Charset getCharset() {
        // 默认是 UTF-8（见 2.9.8），此处改为 ISO-8859-1
        return StandardCharsets.ISO_8859_1;
    }
}
```

> [!tip] 选型建议
> - 用 **`@EnableBatchProcessing`**：想用注解属性（`dataSourceRef`/`transactionManagerRef`）快速指向已有 bean。
> - 用 **`DefaultBatchConfiguration`**：想通过**继承 + 重写 getter** 定制基础设施（字符编码、表前缀、序列化器等），不依赖注解。

### 2.4 Job parameters handling updates（p15）

#### 2.4.1 Support for any type as a job parameter（p16）

> [!warning] 破坏性变更 #3：作业参数类型不再限于 4 种
> - v4：只支持 **4 个预定义类型** —— `long`、`double`、`string`、`date`。
> - v5：支持**任意类型**作为作业参数。
>
> **对持久化的影响**：不再为每种预定义类型准备 **4 个不同的列**（`BATCH_JOB_EXECUTION_PARAMS` 表结构变化，原文提示参见 "Column change in BATCH_JOB_EXECUTION_PARAMS" 的 DDL 变更）。
>
> **新持久化方式**：
> - 参数类型的**全限定名（fully qualified name）**以 `String` 持久化；
> - 参数值也持久化；
> - **字符串字面量**通过**标准 Spring conversion service** 转换为参数类型；
> - 该 conversion service **可以用任意自定义 converter 增强**，以支持用户特定类型 ↔ String 字面量的转换。

#### 2.4.2 Default job parameter conversion（p16）

**v4 的默认记法**（已废弃的写法）：

```
[+|-]parameterName(parameterType)=value
```
其中 `parameterType` ∈ `[string, long, double, date]`。

> [!note] 原文对 v4 记法的四点批评（这正是 v5 改记法的动机）
> 1. **有限（limited）**；
> 2. **有约束性（constraining）**；
> 3. **与环境变量配合不好**（does not play well with environment variables）；
> 4. **对 Spring Boot 不友好**（not friendly with Spring Boot）。

**v5 提供两种记法：**

**Default notation（默认记法）**

```
parameterName=parameterValue,parameterType,identificationFlag
```
- `parameterType` 是参数类型的**全限定名**；
- Spring Batch 提供 **`DefaultJobParametersConverter`** 支持该记法。

**Extended notation（扩展记法）**

```
parameterName='{"value": "parameterValue", "type":"parameterType", "identifying": "booleanValue"}'
```
- 适用场景：默认记法**对多数用例足够**，但当**值本身包含逗号**时不方便 —— 此时用扩展记法；
- 灵感来自 **Spring Boot 的 Json Application Properties**；
- `parameterType` 同样是全限定名；
- Spring Batch 提供 **`JsonJobParametersConverter`** 支持该记法。

> [!tip] 记忆对照表
> | | v4 | v5 默认记法 | v5 扩展记法 |
> |---|---|---|---|
> | 形式 | `[+|-]name(type)=value` | `name=value,type,flag` | `name='{"value":..,"type":..,"identifying":..}'` |
> | type 取值 | 4 种字面量 | 全限定类名 | 全限定类名 |
> | Converter | — | `DefaultJobParametersConverter` | `JsonJobParametersConverter` |
> | 值含逗号 | 有问题 | 有问题 | **可正常处理** |

### 2.5 Execution context serialization updates（p16）

> [!warning] 破坏性变更 #4：执行上下文默认序列化器更换
> - 从 v5 起，**`DefaultExecutionContextSerializer`** 被更新为把上下文**序列化/反序列化为 Base64**。
> - 由 `@EnableBatchProcessing` 或 `DefaultBatchConfiguration` 配置的**默认 `ExecutionContextSerializer`**，从 **`JacksonExecutionContextStringSerializer`** 改为 **`DefaultExecutionContextSerializer`**。
> - **对 Jackson 的依赖变成可选（optional）**。
> - 若仍要使用 `JacksonExecutionContextStringSerializer`，必须**把 `jackson-core` 加入 classpath**。

> [!warning] 升级实战陷阱
> 如果 4.x 环境中已有用 Jackson 序列化器写入 `BATCH_JOB_EXECUTION_CONTEXT` / `BATCH_STEP_EXECUTION_CONTEXT` 的历史数据，直接升级到 v5 会因默认序列化器变化而**反序列化失败**。
> 解决路径：显式配置 `JacksonExecutionContextStringSerializer` 并加入 `jackson-core` 依赖。

### 2.6 SystemCommandTasklet updates（p17）

`SystemCommandTasklet` 在本版本被重构，变更如下：

| 变更 | 说明 |
|---|---|
| 新增策略接口 `CommandRunner` | 目的是**把命令执行与 tasklet 执行解耦**；默认实现是 **`JvmCommandRunner`**，使用 `java.lang.Runtime#exec` API 运行系统命令。可实现该接口以使用**任何其它 API** 运行系统命令 |
| 执行命令的方法改为接受 `String[]` | 参数是一个表示**命令及其参数**的字符串数组；**不再需要**对命令做 **tokenize（分词）**或任何预处理。该变更让 API 更直观、**更不容易出错** |

### 2.7 Batch Testing Configuration Updates（p17）

包含两项：Removal of autowiring from test utilities、Migration to JUnit Jupiter。

#### 2.7.1 Removal of autowiring from test utilities（p17）

- 直到 4.3，**`JobLauncherTestUtils`** 与 **`JobRepositoryTestUtils`** 会**自动装配（autowire）被测 job 以及测试 datasource**，以简化测试基础设施搭建。
- 虽然多数场景方便，但当测试上下文中**定义了多个 job 或多个 datasource** 时会引发若干问题。
- v5 做了若干改动以**移除这些依赖的自动装配**，避免手工导入或通过 `@SpringBatchTest` 注解导入这些工具类时出问题。

> [!warning] 迁移影响
> 升级后如果测试报「找不到 job / datasource」，需**显式**把 job 和 datasource 设置到 `JobLauncherTestUtils` / `JobRepositoryTestUtils` 上，不能再依赖自动装配。

#### 2.7.2 Migration to JUnit Jupiter（p17）

- 本版本中 Spring Batch 的**整个测试套件迁移到 JUnit 5（JUnit Jupiter）**。
- 原文说明：**不直接影响最终用户**，但有助于 Batch 团队与社区贡献者使用下一代 JUnit 编写更好的测试。

### 2.8 New features（p17）

> [!note] 原文缺失说明
> 语料中 **2.8 New features** 这一节**标题存在但没有具体条目内容**（紧接其后即是 2.9 的标题）。
> 从目录结构看，实际的「新特性」条目被编号到了 **2.9.2 - 2.9.11**（见下）。此处如实标注**原文内容缺失 / 编号错位**。

### 2.9 Transaction support in JobExplorer and JobOperator（p18）

- 本版本为通过 **`JobExplorerFactoryBean`** 创建的 **`JobExplorer`** 引入**事务支持**：现在可以指定**使用哪个事务管理器**来驱动**只读事务（ready-only transactions，原文如此，应为 read-only）**，用于查询 Batch 元数据，并可**定制事务属性**。
- 同样的支持通过新的 factory bean **`JobOperatorFactoryBean`** 加到了 **`JobOperator`** 上。

> [!warning] 原文笔误标注
> 原文写作 "drive the **ready-only** transactions"，按语义应为 **read-only transactions**（只读事务）。此处为原文笔误，如实标注。

#### 2.9.1 Automatic registration of a JobOperator with EnableBatchProcessing（p18）

- 从 v4 起，`@EnableBatchProcessing` 提供**启动 Spring Batch 作业所需的全部基础设施 bean**，但**没有注册 job operator bean** —— 而 job operator 是**停止（stop）、重启（restart）、放弃（abandon）作业执行的主入口**。
- 虽然这些工具不如「启动作业」常用，但**自动添加 job operator 到应用上下文**可避免最终用户手工配置该 bean。

#### 2.9.2 Improved Java records support（p18）

- 把 **Java records 作为 chunk-oriented step 的 item** 的支持最初在 **v4.3** 引入，但因 v4 以 **Java 8** 为基线而受限：最初的实现基于**反射技巧（reflection tricks）**创建 record 并填充数据，**无法使用 Java 16 中才定稿的 `java.lang.Record` API**。
- v5 以 **Java 17** 为基线，得以**利用 Record API** 改进多处支持。
- 具体例子：**`FlatFileItemReaderBuilder`** 现在能**检测 item 类型是 record 还是普通类**，并据此配置相应的 `FieldSetMapper` 实现：
  - **record** → `RecordFieldSetMapper`
  - **普通类** → `BeanWrapperFieldSetMapper`
- 目标：让用户**不必关心**该配哪种 `FieldSetMapper`。

#### 2.9.3 Batch tracing with Micrometer（p18）

- 随 **Micrometer 1.10** 升级，除 Batch **metrics** 外还可获得 Batch **tracing（链路追踪）**。
- Spring Batch 会为**每个 job 创建一个 span**，并为 **job 中的每个 step 创建一个 span**。
- 这些 tracing 元数据**可被收集并在 Zipkin 等 dashboard 上查看**。
- 本版本还引入新指标：**当前活动的 step**、以及通过所提供的 `JobLauncher` 得到的 **job launch count（作业启动次数）**。

#### 2.9.4 Java 8 features updates（p18）

利用大版本机会用 Java 8+ 特性改进代码库，例如：

| 改进 | issue 号（原文标注） |
|---|---|
| 在接口中使用 **default methods**，并**弃用 "support" 类** | issue 3924 |
| 在合适的公开 API 上加 **`@FunctionalInterface`** | issue 4107 |
| 支持使用 **Date and Time API** 的类型作为作业参数 | issue 1035（原文写作 `1035$$`，疑为排版残留） |

> [!warning] 原文笔误标注
> 原文 "(see issue 1035$$)" 中的 `$$` 应为排版残留符号，实际 issue 号为 **1035**。

#### 2.9.5 Support for SAP HANA a job repository（p19）

本版本新增 **SAP HANA** 作为 job repository 的**受支持数据库**。

> [!note] 原文笔误标注
> 小节标题原文为 "Support for SAP HANA **a** job repository"，按语义应为 "as a job repository"。

#### 2.9.6 Full support for MariaDB as a separate product（p19）

- 直到 **v4.3**，Spring Batch 通过**把 MariaDB 当作 MySQL** 来提供支持。
- 本版本中，**MariaDB 被当作独立产品**对待，拥有**自己的 DDL 脚本**与 **`DataFieldMaxValueIncrementer`**。

#### 2.9.7 New Maven Bill Of Materials for Spring Batch modules（p19）

- 该特性被多次请求，终于在 v5 落地：可以使用**新增的 Maven BOM** 以**一致的版本号**导入 Spring Batch 各模块。

#### 2.9.8 UTF-8 by default（p19）

- 历史上框架不同区域报告过若干**字符编码相关问题**，例如：**基于文件的 item reader 与 writer 之间默认编码不一致**、**执行上下文中处理多字节字符时的序列化/反序列化问题**等。
- 本版本**沿袭 JEP 400 的精神、遵循 UTF-8 manifesto**，把框架**所有区域的默认编码更新为 UTF-8**，并确保该默认值**可按需配置**。

> [!note] 关联
> 这与 **2.9.10 执行上下文序列化** 和 **`DefaultBatchConfiguration#getCharset()`**（见 2.3.4）直接相关。

#### 2.9.9 Full GraalVM native support（p19）

- 支持用 **GraalVM native-image 编译器**把 Spring Batch 应用编译为**原生可执行文件**的工作始于 **v4.2**，在 **v4.3** 以 **experimental（实验性）**形式发布。
- 本版本通过**提供必要的 runtime hints** 显著改进原生支持，并**已脱离 beta（out of beta）**。

#### 2.9.10 Execution context Meta-data improvement（p19）

- 除了 Spring Batch 已在执行上下文中持久化的运行时信息（如 **step type**、**restart flag** 等），本版本在执行上下文中增加了**一个重要细节**：**用于序列化该上下文的 Spring Batch 版本**。
- 原文评价：看似细节，但在调试**与执行上下文序列化/反序列化相关的升级问题**时有**巨大附加值**。

#### 2.9.11 Improved documentation（p20）

- 本版本文档更新为使用 **Spring Asciidoctor Backend**，确保 portfolio 中所有项目遵循**同一文档风格**。

### 2.10 Pruning（p20）

Spring Batch 5 移除了若干不再需要的项：

1. API deprecation and removal
2. SQLFire Support Removal
3. GemFire support removal
4. JSR-352 Implementation Removal

#### 2.10.1 API deprecation and removal（p20）

- 本大版本中，**之前版本中所有被弃用的 API 均已被移除**。
- 此外，**部分 API 在 v5.0 被弃用**，计划在 **v5.2 移除**。
- 最后，**部分 API 因实际原因被移动或移除，且未经过弃用阶段**。
- 原文提示：详见 migration guide。

#### 2.10.2 SQLFire Support Removal（p20）

- **SQLFire** 已于 **2014 年 11 月 1 日**宣布 **EOL（End Of Life）**。
- 把 SQLFire 作为 job repository 的支持在 **v4.3 被弃用**，在 **v5.0 被移除**。

#### 2.10.3 GemFire support removal（p20）

- 基于 **Spring Data for Apache Geode 停止支持**的决定，Spring Batch 中对 **Geode** 的支持被移除。
- 代码被移到 **`spring-batch-extensions`** 仓库，作为**社区驱动**的项目继续。

#### 2.10.4 JSR-352 Implementation Removal（p20）

- 由于**采用率低（lack of adoption）**，**JSR-352（Java 批处理规范）的实现**在本版本**停止（discontinued）**。

> [!question] 自测：Spring Batch 5 的 4 个破坏性变更是哪些？
> 1. Map-based `JobRepository`/`JobExplorer` **移除**，必须提供 `DataSource` + `PlatformTransactionManager`；
> 2. `@EnableBatchProcessing` **不再暴露** transaction manager bean，且 `BatchConfigurer` **移除**；
> 3. 作业参数**支持任意类型**，`BATCH_JOB_EXECUTION_PARAMS` 列结构变化，记法改为 `name=value,type,flag`；
> 4. 执行上下文默认序列化器改为 **`DefaultExecutionContextSerializer`（Base64）**，Jackson 依赖变可选。

---

## 第 3 章 The Domain Language of Batch（p21）

> [!abstract] 本章主线
> 批处理的**参考架构（reference architecture）**已被使用了几十年（COBOL on mainframes → C on Unix → Java anywhere），本图（Figure 3. Batch Stereotypes）是其简化版。
> **一句话概括核心结构**：**一个 `Job` 有一到多个 `Step`，每个 `Step` 恰好有一个 `ItemReader`、一个 `ItemProcessor`、一个 `ItemWriter`；`Job` 需要被 `JobLauncher` 启动，运行中的元数据需要存到 `JobRepository`。**

> [!info] 建议复习原书图表：第 21 页 - Figure 3. Batch Stereotypes
> 该图给出 `JobLauncher → Job → Step → (ItemReader / ItemProcessor / ItemWriter)` 与 `JobRepository` 的关系；
> **核心结论：`JobRepository` 是唯一的状态中枢——`Job`/`Step`/`JobLauncher` 三方都与它双向交互，`Step` 本身不保存任何跨运行的状态。**

> [!note] Spring 带来的四点改进（原文列举）
> 1. 显著提升**关注点分离**的遵循度；
> 2. **清晰的架构分层**，服务以**接口**形式提供；
> 3. 提供**简单且默认的**实现，可快速上手、开箱即用；
> 4. 显著增强的**可扩展性**。

### 3.1 Job（p21）

`Job` 是**封装整个批处理过程**的实体。与其它 Spring 项目一样，`Job` 通过 **XML 配置文件**或 **Java-based 配置**装配起来，这种配置可被称为 **"job configuration"**。

> [!info] 建议复习原书图表：第 22 页 - Figure 4. Job Hierarchy
> 该图显示 `Job` 只是**整个层级结构的顶部**（`Job` → `JobInstance` → `JobExecution`，以及 `Step` → `StepExecution`）；
> **核心结论：`Job` 是「配置」，不是「运行」；运行的概念被拆成 `JobInstance`（逻辑运行）与 `JobExecution`（一次尝试）两层。**

**`Job` 的本质**：在 Spring Batch 中，`Job` **只是 `Step` 实例的容器**。它把**逻辑上属于同一流程**的多个 step 组合起来，并允许配置**对所有 step 全局生效的属性**（如 restartability）。

**job configuration 包含三件事**：

| 要素 | 说明 |
|---|---|
| 作业名称 | The name of the job |
| `Step` 实例的定义与顺序 | Definition and ordering of Step instances |
| 是否可重启 | Whether or not the job is restartable |

**默认实现**：Spring Batch 以 **`SimpleJob`** 类的形式提供 `Job` 接口的默认实现，它在 `Job` 之上增加了一些标准功能。

**Java 配置（builders）**：

```java
@Bean
public Job footballJob(JobRepository jobRepository) {
    return new JobBuilder("footballJob", jobRepository)
                     .start(playerLoad())            // 第一个 step
                     .next(gameLoad())               // 顺序执行
                     .next(playerSummarization())
                     .build();
}
```

**XML 配置（batch namespace 抽象掉了直接实例化）**：

```xml
<job id="footballJob">
    <step id="playerload"          next="gameLoad"/>
    <step id="gameLoad"            next="playerSummarization"/>
    <step id="playerSummarization"/>
</job>
```

> [!note] v5 签名变化
> `new JobBuilder(String name, JobRepository jobRepository)` —— **`JobRepository` 是构造参数**。
> v4 时代是 `JobBuilderFactory.get("name").start(...)`，v5 中 `JobBuilderFactory` / `StepBuilderFactory` 已被移除。

#### 3.1.1 JobInstance（p23）

**`JobInstance` = 一次「逻辑上的作业运行」的概念。**

以**每日日终作业（EndOfDay Job）**为例：只有**一个** `EndOfDay` job，但**每次单独的运行必须被分别跟踪** —— 每天有一个逻辑 `JobInstance`（1 月 1 日一次、1 月 2 日一次……）。

> [!warning] 核心考点：重启不改变 JobInstance
> 如果 **1 月 1 日的运行第一次失败了，第二天再跑一次，它仍然是 1 月 1 日的运行**（通常也对应它处理的数据，即 1 月 1 日的运行只处理 1 月 1 日的数据）。
> → **每个 `JobInstance` 可以有多次执行（`JobExecution`）**；
> → **同一时刻只能有一个 `JobInstance`（对应特定 `Job` + 标识性 `JobParameters`）在运行。**

> [!note] 关键认知：`JobInstance` 与「加载什么数据」无关
> `JobInstance` 的定义**对要加载的数据完全没有影响**，完全由 **`ItemReader` 实现**决定如何加载数据。
> 例如 EndOfDay 场景中，数据上可能有一列表示 **effective date 或 schedule date** —— 1 月 1 日的运行只加载 1 日的数据，1 月 2 日的运行只用 2 日的数据。**这个判断很可能是业务决策，因此留给 `ItemReader` 决定。**

**但使用哪个 `JobInstance` 决定「状态是否被复用」**：

| 情况 | 含义 |
|---|---|
| 使用**已有的** `JobInstance` | "start from where you left off"（从中断处继续） |
| 使用**新的** `JobInstance` | "start from the beginning"（从头开始） |

#### 3.1.2 JobParameters（p23）

> [!note] 核心公式（必背）
> $$\text{JobInstance} = \text{Job} + \text{identifying JobParameters}$$
> `JobParameters` 对象持有**用于启动批处理作业的一组参数**。它们既可用于**标识（identification）**，也可在运行中作为**参考数据（reference data）**。

> [!info] 建议复习原书图表：第 23 页 - Figure 5. Job Parameters
> 该图展示「一个 Job + 两组参数 = 两个 JobInstance」：一个以 `01-01-2017` 启动，另一个以 `01-02-2017` 启动；
> **核心结论：`Job` 只有一个，是参数把「运行」区分开来的——开发者通过控制传入哪些参数来有效控制 `JobInstance` 如何定义。**

> [!tip] 原文 NOTE（重要例外）
> **并非所有作业参数都必须参与 `JobInstance` 的标识。** 默认情况下它们**会**参与；但框架**允许提交带有「不参与标识」参数的作业**（即非标识性参数，non-identifying parameters）。

#### 3.1.3 JobExecution（p24）

**`JobExecution` = 一次「运行 `Job` 的技术尝试（single attempt）」。**

- 一次执行可能以**失败或成功**结束，但**对应的 `JobInstance` 只有在该执行成功完成时才被认为已完成（complete）**。
- 例子：`01-01-2017` 的 `JobInstance` 第一次运行失败；如果用**相同的标识性参数**（`01-01-2017`）**再次运行**，会创建一个**新的 `JobExecution`**，但**仍然只有一个 `JobInstance`**。

> [!note] 三者职责一句话区分
> - `Job`：**定义**作业是什么、如何执行；
> - `JobInstance`：**纯组织性对象**，把多次执行归组，主要是为了**支持正确的重启语义**；
> - `JobExecution`：**运行期间真实发生了什么的主要存储机制**，含有大量必须被控制与持久化的属性。

**`JobExecution` 属性表（Table 1，逐条不折叠）**：

| 属性 | 定义 |
|---|---|
| `Status` | `BatchStatus` 对象，指示执行状态。运行中 = `BatchStatus#STARTED`；失败 = `BatchStatus#FAILED`；成功结束 = `BatchStatus#COMPLETED` |
| `startTime` | `java.util.Date`，执行启动时的**当前系统时间**。作业尚未启动时**该字段为空** |
| `endTime` | `java.util.Date`，执行结束时的当前系统时间，**无论成功与否**。作业尚未结束时**该字段为空** |
| `exitStatus` | `ExitStatus`，指示运行结果。**最重要**，因为它含有**返回给调用者的 exit code**（详见第 5 章）。作业尚未结束时为空 |
| `createTime` | `java.util.Date`，`JobExecution` **首次被持久化**时的当前系统时间。作业可能尚未启动（因此没有 start time），但**总有 `createTime`** —— 框架**管理 job 级 `ExecutionContext` 需要它** |
| `lastUpdated` | `java.util.Date`，表示 `JobExecution` **最后一次被持久化**的时间。作业尚未启动时为空 |
| `executionContext` | **"property bag"（属性袋）**，含有需要在多次执行之间持久化的**任何用户数据** |
| `failureExceptions` | 执行 `Job` 期间遇到的**异常列表**。当一次 `Job` 失败中遇到**多个异常**时非常有用 |

> [!note] 为何这些属性重要
> 它们**会被持久化**，且**足以完整确定一次执行的状态**。

**完整示例（EndOfDay 场景，原文 Table 2-7）**：

假设 `01-01` 的 EndOfDay 作业在 **21:00** 执行、**21:30** 失败，批处理元数据表中产生如下条目：

*Table 2. BATCH_JOB_INSTANCE*

| JOB_INST_ID | JOB_NAME |
|---|---|
| 1 | EndOfDayJob |

*Table 3. BATCH_JOB_EXECUTION_PARAMS*

| JOB_EXECUTION_ID | TYPE_CD | KEY_NAME | DATE_VAL | IDENTIFYING |
|---|---|---|---|---|
| 1 | DATE | schedule.Date | 2017-01-01 | TRUE |

*Table 4. BATCH_JOB_EXECUTION*

| JOB_EXEC_ID | JOB_INST_ID | START_TIME | END_TIME | STATUS |
|---|---|---|---|---|
| 1 | 1 | 2017-01-01 21:00 | 2017-01-01 21:30 | FAILED |

> [!warning] 原文提示
> *"Column names may have been abbreviated or removed for the sake of clarity and formatting."* —— 为清晰与排版，**列名可能被缩写或省略**。实际表结构见**附录 B**。
> 另外注意：`Table 3` 中出现的 `TYPE_CD` / `DATE_VAL` 是 **v4 风格的列**（4 种类型各一列）；**v5 已改为「类型全限定名 + 值」的存储方式**（见 2.4.1）。原文此处示例仍是旧结构。

**接着**：假设问题查了一整夜，批处理窗口关闭；窗口 21:00 开始，作业**再次为 `01-01` 启动**，**从中断处继续**，21:30 成功完成。因为已经是第二天，`01-02` 的作业也必须跑，于 **21:31** 启动，正常一小时后在 **22:29** 完成。

> [!note] 并发约束（重要）
> **并不要求一个 `JobInstance` 必须在另一个之后启动** —— 除非两个作业可能尝试访问**相同数据**，从而在数据库层面造成**锁问题**。何时运行 `Job` **完全由调度器决定**。
> 由于它们是**不同的 `JobInstance`**，Spring Batch **不会**尝试阻止它们并发运行。
> **但**：尝试在**同一个 `JobInstance` 已在运行时**再运行它，会抛出 **`JobExecutionAlreadyRunningException`**。

此时各表的新增条目（原文 Table 5-7）：

*Table 5. BATCH_JOB_INSTANCE*

| JOB_INST_ID | JOB_NAME |
|---|---|
| 1 | EndOfDayJob |
| 2 | EndOfDayJob |

*Table 6. BATCH_JOB_EXECUTION_PARAMS*

| JOB_EXECUTION_ID | TYPE_CD | KEY_NAME | DATE_VAL | IDENTIFYING |
|---|---|---|---|---|
| 1 | DATE | schedule.Date | 2017-01-01 00:00:00 | TRUE |
| 2 | DATE | schedule.Date | 2017-01-01 00:00:00 | TRUE |
| 3 | DATE | schedule.Date | 2017-01-02 00:00:00 | TRUE |

*Table 7. BATCH_JOB_EXECUTION*

| JOB_EXEC_ID | JOB_INST_ID | START_TIME | END_TIME | STATUS |
|---|---|---|---|---|
| 1 | 1 | 2017-01-01 21:00 | 2017-01-01 21:30 | FAILED |
| 2 | 1 | 2017-01-02 21:00 | 2017-01-02 21:30 | COMPLETED |
| 3 | 2 | 2017-01-02 21:31 | 2017-01-02 22:29 | COMPLETED |

> [!tip] 读表要点
> `JOB_EXEC_ID=1` 与 `2` 都指向 `JOB_INST_ID=1` —— **同一个 JobInstance 的两次执行**（第一次失败、第二次成功）。这直观体现了 `JobInstance : JobExecution = 1 : N`。

### 3.2 Step（p26）

**`Step` 是一个领域对象，封装批处理作业中一个独立的、顺序的阶段（independent, sequential phase）。**

- 因此**每个 `Job` 完全由一个或多个 step 组成**。
- `Step` 含有**定义与控制实际批处理所必需的全部信息**。
- 原文坦承这个描述**必然是模糊的（necessarily vague）**，因为任何 `Step` 的内容**由编写 `Job` 的开发者自行决定**。
- 简单 `Step`：把文件数据加载到数据库，几乎不需要代码（取决于所用的实现）。
- 复杂 `Step`：可能含有作为处理一部分应用的**复杂业务规则**。

与 `Job` 一样，`Step` 也有一个**独立的 `StepExecution`**，它与**唯一的 `JobExecution`** 相关联。

> [!info] 建议复习原书图表：第 26 页 - Figure 6. Job Hierarchy With Steps
> 该图在 Figure 4 基础上补上 `Step`/`StepExecution` 层级；
> **核心结论：`StepExecution` 总是挂在某个具体 `JobExecution` 下——没有「脱离 JobExecution 独立存在」的 StepExecution。**

#### 3.2.1 StepExecution（p27）

**`StepExecution` 表示执行一次 `Step` 的一次尝试。**

> [!warning] 易错点：失败的「前序 step」不会留下 StepExecution
> **每次运行 `Step` 都会创建一个新的 `StepExecution`**（类似 `JobExecution`）。
> **但是**，如果一个 step 因为**它之前的 step 失败**而**没能执行**，**不会为它持久化任何 execution**。
> → **`StepExecution` 只在其 `Step` 真正启动时才被创建。**

每个 `StepExecution` 包含：

- 对其**对应 step** 与 **`JobExecution`** 的引用；
- **与事务相关的数据**：commit 与 rollback 计数、开始与结束时间；
- 一个 **`ExecutionContext`**，含有开发者需要在批处理运行之间持久化的**任何数据**（如统计信息或重启所需的状态信息）。

**`StepExecution` 属性表（Table 8，逐条不折叠）**：

| 属性 | 定义 |
|---|---|
| `Status` | `BatchStatus` 对象。运行中 = `BatchStatus.STARTED`；失败 = `BatchStatus.FAILED`；成功 = `BatchStatus.COMPLETED` |
| `startTime` | `java.util.Date`，执行启动时的当前系统时间。step 尚未启动时为空 |
| `endTime` | `java.util.Date`，执行结束时的当前系统时间，**无论成功与否**。step 尚未退出时为空 |
| `exitStatus` | `ExitStatus`，指示执行结果。**最重要**，含**返回给调用者的 exit code**（详见第 5 章）。job 尚未退出时为空 |
| `executionContext` | "property bag"，需在多次执行间持久化的用户数据 |
| `readCount` | 已**成功读取**的 item 数 |
| `writeCount` | 已**成功写入**的 item 数 |
| `commitCount` | 本次执行中**已提交的事务数** |
| `rollbackCount` | `Step` 控制的**业务事务被回滚的次数** |
| `readSkipCount` | **读**失败导致 item 被跳过的次数 |
| `processSkipCount` | **处理**失败导致 item 被跳过的次数 |
| `filterCount` | 被 `ItemProcessor` **"过滤"** 掉的 item 数 |
| `writeSkipCount` | **写**失败导致 item 被跳过的次数 |

> [!note] 三个「跳过计数」+ 一个「过滤计数」的区别（高频考点）
> - `readSkipCount` / `processSkipCount` / `writeSkipCount`：都是**因为异常（失败）**而跳过；
> - `filterCount`：**不是异常**，是 `ItemProcessor` **主动返回 `null`** 表示「这条不该被写出」，属于**正常的业务过滤**。

### 3.3 ExecutionContext（p28）

**`ExecutionContext` 是一组 key/value 对的集合，由框架持久化与控制，为开发者提供一个存储持久化状态的地方**，其作用域（scope）是 **`StepExecution` 对象**或 **`JobExecution` 对象**。

> [!tip] 类比
> 熟悉 Quartz 的话：**它非常类似于 `JobDataMap`**。

**最佳用法示例： facilitating restart（便于重启）。**

以平面文件输入为例：在处理各行时，框架**在提交点（commit points）周期性持久化 `ExecutionContext`**。这让 `ItemReader` 能够**存储其状态**，以防运行期间发生致命错误、甚至**断电**。

只需要把「当前已读取的行数」放进上下文，框架会处理其余一切：

```java
executionContext.putLong(getKey(LINES_READ_COUNT), reader.getPosition());
```

**完整示例（原文 Table 9-13）**：沿用 EndOfDay 例子，假设有一个 step `loadData` 把文件加载到数据库。第一次失败运行后，元数据表如下：

*Table 9. BATCH_JOB_INSTANCE*

| JOB_INST_ID | JOB_NAME |
|---|---|
| 1 | EndOfDayJob |

*Table 10. BATCH_JOB_EXECUTION_PARAMS*

| JOB_INST_ID | TYPE_CD | KEY_NAME | DATE_VAL |
|---|---|---|---|
| 1 | DATE | schedule.Date | 2017-01-01 |

*Table 11. BATCH_JOB_EXECUTION*

| JOB_EXEC_ID | JOB_INST_ID | START_TIME | END_TIME | STATUS |
|---|---|---|---|---|
| 1 | 1 | 2017-01-01 21:00 | 2017-01-01 21:30 | FAILED |

*Table 12. BATCH_STEP_EXECUTION*

| STEP_EXEC_ID | JOB_EXEC_ID | STEP_NAME | START_TIME | END_TIME | STATUS |
|---|---|---|---|---|---|
| 1 | 1 | loadData | 2017-01-01 21:00 | 2017-01-01 21:30 | FAILED |

*Table 13. BATCH_STEP_EXECUTION_CONTEXT*

| STEP_EXEC_ID | SHORT_CONTEXT |
|---|---|
| 1 | {piece.count=40321} |

> [!note] 关键数字
> 上例中 step 运行了 **30 分钟**，处理了 **40,321 个 "pieces"**（在此场景中代表文件行数）。
> 该值**由框架在每次提交前更新**，并且**可以包含多行**，对应 `ExecutionContext` 中的多个条目。
> **要在提交前被通知**，需要各种 **`StepListener` 实现之一**（或 **`ItemStream`**）—— 后文详述。

**重启时的恢复逻辑**：假设作业第二天重启，`ExecutionContext` 中上次运行的值**从数据库中重建**。当 `ItemReader` 被打开时，它可以**检查上下文中是否有存储的状态并据此初始化自己**：

```java
if (executionContext.containsKey(getKey(LINES_READ_COUNT))) {
    log.debug("Initializing for restart. Restart data is: " + executionContext);
    long lineCount = executionContext.getLong(getKey(LINES_READ_COUNT));
    LineReader reader = getReader();
    Object record = "";
    // 把 reader 位置推进到上次记录的 lineCount
    while (reader.getPosition() < lineCount && record != null) {
        record = readLine();
    }
}
```

> [!note] 结果
> 上述代码跑完后，**当前行是 40,322**，让 `Step` 能从中断处**重新开始**。

**其它用途：持久化运行统计**。例如平面文件包含**跨多行的订单**，可能需要存储**已处理的订单数**（这与「已读行数」大不相同），以便在该 `Step` 结束时发一封邮件，正文带上处理的总订单数。**框架负责为开发者存储它，并正确地把它限定（scope）到单个 `JobInstance`**。

> [!warning] 易错点 #1：共享 keyspace
> **任意时刻，每个 `StepExecution` 恰好存在一个 `ExecutionContext`。**
> `ExecutionContext` 的使用者应当小心，因为这**创造了一个共享的键空间（shared keyspace）** —— 往里放值时要小心**确保没有数据被覆盖**。
> 但好在：**`Step` 本身在上下文中绝对不存任何数据**，因此**没有办法对框架造成不利影响**。

> [!warning] 易错点 #2：Step 级与 Job 级是两个不同的 ExecutionContext
> **每个 `JobExecution` 至少有一个 `ExecutionContext`，每个 `StepExecution` 也各有一个。**
>
> ```java
> ExecutionContext ecStep = stepExecution.getExecutionContext();
> ExecutionContext ecJob  = jobExecution.getExecutionContext();
> // ecStep does not equal ecJob —— 它们是两个不同的 ExecutionContext
> ```
>
> **保存时机的区别（高频考点）**：
> | 作用域 | 保存时机 |
> |---|---|
> | **Step 级** `ExecutionContext` | 在 **`Step` 中的每一个提交点（commit point）** 保存 |
> | **Job 级** `ExecutionContext` | 在 **每个 `Step` 执行之间（in between every Step execution）** 保存 |

> [!note] 框架替你做的判断
> 判断「该用已有的 `ExecutionContext` 还是新建一个」**非常困难**，框架替开发者做了这类判断以确保**在正确的时点把状态交给开发者**：
> - `01-01` 运行第二次启动时，框架**识别出是同一个 `JobInstance`**，于是在**单个 Step 的粒度上**把 `ExecutionContext` 从数据库取出，并（作为 `StepExecution` 的一部分）**交给 `Step` 本身**；
> - `01-02` 运行时，框架**识别出是不同的 instance**，因此**必须交给 `Step` 一个空的上下文**。

### 3.4 JobRepository（p31）

**`JobRepository` 是前面提到的所有 stereotype（构造型）的持久化机制。**

- 它为 **`JobLauncher`、`Job`、以及 `Step` 的实现**提供 **CRUD 操作**。
- **首次启动 `Job` 时**，从 repository 获取一个 `JobExecution`。
- **执行过程中**，`StepExecution` 与 `JobExecution` 的实现通过**传给 repository** 而被持久化。

配置方式：

| 方式 | 配置 |
|---|---|
| XML namespace | `<job-repository id="jobRepository"/>` |
| Java 配置 | `@EnableBatchProcessing` 注解把 `JobRepository` 作为**自动配置的组件之一**提供 |

### 3.5 JobLauncher（p31）

**`JobLauncher` 表示「用给定的一组 `JobParameters` 启动一个 `Job`」的简单接口：**

```java
public interface JobLauncher {
    public JobExecution run(Job job, JobParameters jobParameters)
            throws JobExecutionAlreadyRunningException, JobRestartException,
                   JobInstanceAlreadyCompleteException,
                   JobParametersInvalidException;
}
```

> [!note] 契约
> 期望实现**从 `JobRepository` 获取一个有效的 `JobExecution`**，然后执行该 `Job`。

> [!tip] 四个受检异常 = 四种运行失败原因（必背）
> | 异常 | 触发条件 |
> |---|---|
> | `JobExecutionAlreadyRunningException` | 同一 `JobInstance` 已有执行在跑 |
> | `JobRestartException` | 尝试重启一个 `restartable=false` 的 Job，或不符合重启条件 |
> | `JobInstanceAlreadyCompleteException` | 该 `JobInstance` 已成功完成（不能再跑） |
> | `JobParametersInvalidException` | 参数未通过 `JobParametersValidator` 校验 |

### 3.6 ItemReader（p31）

**`ItemReader` 是一个抽象，表示为一个 `Step` 检索输入，一次一个 item。**

> [!note] 终止约定
> 当 `ItemReader` 已经耗尽它能提供的 item 时，它通过**返回 `null`** 来表明这一点。

### 3.7 ItemWriter（p31）

**`ItemWriter` 是一个抽象，表示一个 `Step` 的输出，一次一批或一个 chunk 的 items。**

> [!warning] 关键特性：`ItemWriter` 对输入无预知能力
> 一般而言，`ItemWriter` **不知道它接下来应该接收什么输入**，它**只知道在当前这次调用中被传给它的 item**。
> （这解释了为什么 `ItemWriter.write()` 的签名是 `write(List<? extends T> items)` —— 面向**一整块**而不是单条。）

### 3.8 ItemProcessor（p32）

**`ItemProcessor` 是一个抽象，表示一个 item 的业务处理。**

- `ItemReader` 读一个 item，`ItemWriter` 写一个 item，`ItemProcessor` 则提供**一个接入点（access point）**用于**转换**或**应用其它业务处理**。
- **过滤机制**：如果在处理 item 时判断**该 item 无效**，**返回 `null`** 表示**该 item 不应被写出**。

> [!note] 关联
> `ItemProcessor` 返回 `null` 造成的计数就是 `StepExecution.filterCount`（见 3.2.1）。

### 3.9 Batch Namespace（p32）

前面列出的**许多领域概念都需要在 Spring `ApplicationContext` 中配置**。虽然有上述接口的实现可用于标准 bean 定义，但**提供了一个 namespace 以简化配置**：

```xml
<beans:beans xmlns="http://www.springframework.org/schema/batch"
    xmlns:beans="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/batch
       https://www.springframework.org/schema/batch/spring-batch.xsd">

    <job id="ioSampleJob">
        <step id="step1">
            <tasklet>
                <!-- commit-interval="2" 表示每 2 条提交一次 -->
                <chunk reader="itemReader" writer="itemWriter" commit-interval="2"/>
            </tasklet>
        </step>
    </job>
</beans:beans>
```

> [!note] 说明
> 只要声明了 batch namespace，其**任何元素都可使用**。更多 Job 配置见第 4 章，Step 配置见第 5 章。

---

## 第 4 章 Configuring and Running a Job（p33）

> [!abstract] 本章主线
> `Job` 对象看似只是 step 的简单容器，但**必须了解许多配置选项**，还要考虑**作业如何运行**、以及**运行时元数据如何存储**。
> 本章讲 `Job` 的**各种配置选项与运行时关注点**：配置 Job（可重启性、拦截、继承、参数校验）、Java 配置、配置 `JobRepository`（事务、表前缀、非标准数据库类型）、配置 `JobLauncher`、运行 Job（命令行 / Web 容器）、以及**高级元数据用法**（查询 Repository、`JobRegistry`、`JobOperator`、`JobParametersIncrementer`、停止与中止作业）。

> [!info] 建议复习原书图表：第 33 页 - Figure 7. Batch Stereotypes
> 与 Figure 3 相同的架构图，此处作为第 4 章的配置入口复现；
> **核心结论：配置动作本质上就是「把图中每个方框替换成一个具体的 bean，并用 `JobRepository` 把它们串起来」。**

### 4.1 Configuring a Job（p33）

`Job` 接口有**多个实现**，但这些实现被**抽象在所提供的 builders（Java 配置）或 XML namespace（XML 配置）之后**。

**Java 与 XML 两种配置对照**：

```java
// Java Configuration
@Bean
public Job footballJob(JobRepository jobRepository) {
    return new JobBuilder("footballJob", jobRepository)
                     .start(playerLoad())
                     .next(gameLoad())
                     .next(playerSummarization())
                     .build();
}
```

```xml
<!-- XML Configuration -->
<job id="footballJob">
    <step id="playerload"          parent="s1" next="gameLoad"/>
    <step id="gameLoad"            parent="s2" next="playerSummarization"/>
    <step id="playerSummarization" parent="s3"/>
</job>
```

> [!note] 上面 XML 示例的说明
> 该示例使用 **parent bean 定义来创建 steps**（`parent="s1"` 等）。关于内联声明具体 step 详情的更多选项，参见 step 配置一节（第 5 章）。

**XML namespace 的默认 repository 引用与覆盖**：

- XML namespace **默认引用 id 为 `jobRepository`** 的 repository —— 这是一个**合理的默认值**。
- 但可以**显式覆盖**该默认值：

```xml
<job id="footballJob" job-repository="specialRepository">
    <step id="playerload"          parent="s1" next="gameLoad"/>
    <step id="gameLoad"            parent="s3" next="playerSummarization"/>
    <step id="playerSummarization" parent="s3"/>
</job>
```

> [!warning] 原文疑似笔误
> 上例中第二个 step `gameLoad` 的 `parent` 属性写作 **`s3`**，而前一个示例（默认 repository 版）中写作 **`s2`**。两处示例的 step id 与 parent 对应关系不一致，此处如实标注原文差异。

**除 steps 之外，job 配置还可以包含其它元素**：

| 元素 | 用途 |
|---|---|
| `<split>` | 帮助**并行化（parallelization）** |
| `<decision>` | **声明式流程控制（declarative flow control）** |
| `<flow/>` | **流程定义的外部化（externalization of flow definitions）** |

#### 4.1.1 Restartability（p34）

> [!note] 何时算「重启」
> 执行批处理作业的一个关键问题是 **`Job` 被重新启动时的行为**。
> **如果某个特定 `JobInstance` 已经存在 `JobExecution`，那么这次启动就被认为是 "restart"。**

- **理想情况**：所有作业都应能**从中断处继续（start up where they left off）**。
- **但有些场景下这是不可能的** —— 此时**完全由开发者负责确保创建一个新的 `JobInstance`**。
- **Spring Batch 提供的帮助**：如果一个 `Job` **永远不应该被重启**，而应**总是作为新的 `JobInstance` 的一部分运行**，可以把 **`restartable` 属性设为 `false`**。

**XML 配置（Example 1）**：

```xml
<job id="footballJob" restartable="false">
    ...
</job>
```

**Java 配置（Example 2）**：

```java
@Bean
public Job footballJob(JobRepository jobRepository) {
    return new JobBuilder("footballJob", jobRepository)
                     .preventRestart()   // 等价于 restartable=false
                     ...
                     .build();
}
```

> [!note] 语义重申
> 换句话说，设置 `restartable=false` 意味着 **"this Job does not support being started again"（此 Job 不支持被再次启动）**。
> **重启一个不可重启的 `Job` 会抛出 `JobRestartException`。**

**触发异常的 JUnit 代码（原文示例）**：

```java
Job job = new SimpleJob();
job.setRestartable(false);
JobParameters jobParameters = new JobParameters();

// 第一次创建 JobExecution：没有问题
JobExecution firstExecution = jobRepository.createJobExecution(job, jobParameters);
jobRepository.saveOrUpdate(firstExecution);

try {
    // 第二次创建：抛出 JobRestartException
    jobRepository.createJobExecution(job, jobParameters);
    fail();
}
catch (JobRestartException e) {
    // expected
}
```

> [!note] 结论
> **第一次**为不可重启的 job 创建 `JobExecution` **不会有任何问题**；**第二次**尝试会抛出 **`JobRestartException`**。

#### 4.1.2 Intercepting Job Execution（p35）

在 `Job` 执行期间，**在其生命周期的 various 事件发生时收到通知**以便运行自定义代码，是很有用的。`SimpleJob` 通过在**适当的时机调用 `JobListener`** 来支持这一点。

```java
public interface JobExecutionListener {
    void beforeJob(JobExecution jobExecution);
    void afterJob(JobExecution jobExecution);
}
```

**可以通过在 job 上设置 listeners 来把 `JobListener` 添加到 `SimpleJob`。**

**XML 配置（Example 3）**：

```xml
<job id="footballJob">
    <step id="playerload"          parent="s1" next="gameLoad"/>
    <step id="gameLoad"            parent="s2" next="playerSummarization"/>
    <step id="playerSummarization" parent="s3"/>
    <listeners>
        <listener ref="sampleListener"/>
    </listeners>
</job>
```

**Java 配置（Example 4）**：

```java
@Bean
public Job footballJob(JobRepository jobRepository) {
    return new JobBuilder("footballJob", jobRepository)
                     .listener(sampleListener())
                     ...
                     .build();
}
```

> [!warning] 易错点：`afterJob` 无论成败都会被调用
> 注意：**无论 `Job` 成功还是失败，`afterJob` 方法都会被调用**。
> 如果需要判断成功或失败，**必须从 `JobExecution` 中获取该信息**：
>
> ```java
> public void afterJob(JobExecution jobExecution){
>     if (jobExecution.getStatus() == BatchStatus.COMPLETED ) {
>         // job success
>     }
>     else if (jobExecution.getStatus() == BatchStatus.FAILED) {
>         // job failure
>     }
> }
> ```

**对应的注解**：

- `@BeforeJob`
- `@AfterJob`

#### 4.1.3 Inheriting from a Parent Job（p36）

> [!note] 适用范围
> **本节仅适用于基于 XML 的配置**，因为 **Java 配置提供了更好的复用能力**。

- 如果**一组 `Job` 共享相似但不完全相同的配置**，定义一个 **"parent" Job** 会很有帮助，具体的 `Job` 实例可从中**继承属性**。
- **类似于 Java 中的类继承**：**"child" Job** 把自己的元素与属性和父级的**组合（combines）**起来。

**示例**：`baseJob` 是一个**抽象 `Job` 定义**，只定义了一个 listeners 列表；`job1` 是**具体定义**，从 `baseJob` 继承 listeners 列表，并与自己的 listeners 列表**合并**，产出一个**有两个 listener 和一个 Step（step1）的 Job**。

```xml
<job id="baseJob" abstract="true">
    <listeners>
        <listener ref="listenerOne"/>
    <listeners>
</job>

<job id="job1" parent="baseJob">
    <step id="step1" parent="standaloneStep"/>
    <listeners merge="true">
        <listener ref="listenerTwo"/>
    <listeners>
</job>
```

> [!note] 关键点
> - `abstract="true"`：抽象定义，本身不会被实例化为可运行的 Job；
> - `merge="true"`：**合并**父级列表而不是覆盖；
> - 详细信息参见 "Inheriting from a Parent Step"（5.1.2）。

#### 4.1.4 JobParametersValidator（p37）

- 在 **XML namespace** 中声明的 job，或**任何 `AbstractJob` 的子类**，都可以**选择性地在运行时为作业参数声明一个 validator**。
- **适用场景**：例如需要**断言一个 job 是以其所有必需参数启动的**。
- Spring Batch 提供了 **`DefaultJobParametersValidator`**，可用于约束**简单的必填（mandatory）与可选（optional）参数的组合**。
- **对于更复杂的约束，可以自己实现该接口。**

**Java builders 配置**：

```java
@Bean
public Job job1(JobRepository jobRepository) {
    return new JobBuilder("job1", jobRepository)
                     .validator(parametersValidator())
                     ...
                     .build();
}
```

**XML namespace 配置**：

```xml
<job id="job1" parent="baseJob3">
    <step id="step1" parent="standaloneStep"/>
    <validator ref="parametersValidator"/>
</job>
```

> [!note] 两种指定方式
> validator 可以被指定为**一个引用（reference）**（如上所示），也可以作为 **beans namespace 中的一个嵌套 bean 定义**。

### 4.2 Java Configuration（p38）

- **Spring 3** 带来了用 **Java 代替 XML** 配置应用的能力。
- 从 **Spring Batch 2.2.0** 起，可以用同样的 Java 配置来配置批处理作业。

**基于 Java 的配置有三个组件**：**`@EnableBatchProcessing` 注解** + **两个 builders**。

> [!note] `@EnableBatchProcessing` 的作用
> 与 Spring 家族中其它 `@Enable*` 注解工作方式类似。在此情形下，`@EnableBatchProcessing` **提供了构建批处理作业的基础配置（base configuration）**。
> **在这个基础配置中，会创建 `StepScope` 与 `JobScope` 的实例**，此外还有**一系列 bean 可被自动装配（autowired）**：
>
> | Bean | bean 名 |
> |---|---|
> | `JobRepository` | `jobRepository` |
> | `JobLauncher` | `jobLauncher` |
> | `JobRegistry` | `jobRegistry` |
> | `JobExplorer` | `jobExplorer` |
> | `JobOperator` | `jobOperator` |

> [!note] 默认实现的要求
> 默认实现提供上表中的 bean，并且**要求在上下文中提供 `DataSource` 与 `PlatformTransactionManager` 作为 bean**。
> - `data source` 与 `transaction manager` 被 **`JobRepository` 与 `JobExplorer` 实例**使用。
> - **默认**使用名为 **`dataSource`** 的数据源和名为 **`transactionManager`** 的事务管理器。
> - 可以通过 **`@EnableBatchProcessing` 注解的属性**定制这些 bean。

**提供自定义 data source 与 transaction manager 的完整示例**：

```java
@Configuration
@EnableBatchProcessing(dataSourceRef = "batchDataSource", transactionManagerRef = "batchTransactionManager")
public class MyJobConfiguration {

    @Bean
    public DataSource batchDataSource() {
        // 用嵌入式 HSQL 数据库 + 官方建表脚本
        return new EmbeddedDatabaseBuilder().setType(EmbeddedDatabaseType.HSQL)
                .addScript("/org/springframework/batch/core/schema-hsqldb.sql")
                .generateUniqueName(true).build();
    }

    @Bean
    public JdbcTransactionManager batchTransactionManager(DataSource dataSource) {
        return new JdbcTransactionManager(dataSource);
    }

    public Job job(JobRepository jobRepository) {
        return new JobBuilder("myJob", jobRepository)
                // define job flow as needed
                .build();
    }
}
```

> [!tip] 原文 NOTE
> **只需要一个配置类带有 `@EnableBatchProcessing` 注解。** 一旦有一个类被它注解，你就拥有了前面描述的全部配置。

**v5.0 起提供的另一种「编程式」基础配置方式：`DefaultBatchConfiguration`**

- 该类提供**与 `@EnableBatchProcessing` 相同的 bean**，可作为**配置批处理作业的基类**。

```java
@Configuration
class MyJobConfiguration extends DefaultBatchConfiguration {
    @Bean
    public Job job(JobRepository jobRepository) {
        return new JobBuilder("job", jobRepository)
                // define job flow as needed
                .build();
    }
}
```

- **data source 与 transaction manager 会从应用上下文中解析**，并设置到 job repository 与 job explorer 上。
- 可以通过**重写所需的 setter** 定制任何基础设施 bean 的配置。例如定制字符编码：

```java
@Configuration
class MyJobConfiguration extends DefaultBatchConfiguration {
    @Bean
    public Job job(JobRepository jobRepository) {
        return new JobBuilder("job", jobRepository)
                // define job flow as needed
                .build();
    }

    @Override
    protected Charset getCharset() {
        return StandardCharsets.ISO_8859_1;   // 默认 UTF-8
    }
}
```

> [!warning] 二选一，不能混用（原文 NOTE）
> **`@EnableBatchProcessing` 不应与 `DefaultBatchConfiguration` 一起使用。**
> 要么用**声明式**方式（`@EnableBatchProcessing`），要么用**编程式**方式（继承 `DefaultBatchConfiguration`），**但不要同时使用两者**。

### 4.3 Configuring a JobRepository（p40）

- 使用 `@EnableBatchProcessing` 时，**会为你提供一个 `JobRepository`**。本节描述如何配置**你自己的**。
- 如前所述，**`JobRepository` 用于 Spring Batch 内各种持久化领域对象（如 `JobExecution` 和 `StepExecution`）的基本 CRUD 操作**。
- 它被**许多主要框架特性所需要**，如 **`JobLauncher`、`Job` 和 `Step`**。

**batch namespace 抽象掉了 `JobRepository` 实现及其协作者的大量实现细节**，但仍有一些配置选项：

```xml
<!-- Example 5. XML Configuration -->
<job-repository id="jobRepository"
    data-source="dataSource"
    transaction-manager="transactionManager"
    isolation-level-for-create="SERIALIZABLE"
    table-prefix="BATCH_"
    max-varchar-length="1000"/>
```

| 属性 | 说明 | 默认值 |
|---|---|---|
| `id` | bean id | （必填） |
| `data-source` | 数据源 | 名为 `dataSource` 的 bean |
| `transaction-manager` | 事务管理器 | 名为 `transactionManager` 的 bean |
| `isolation-level-for-create` | create* 方法的隔离级别 | `SERIALIZABLE` |
| `table-prefix` | 元数据表前缀 | `BATCH_` |
| `max-varchar-length` | VARCHAR 列长度 | **2500**（即示例 schema 脚本中 long VARCHAR 列的长度） |

> [!note] 可选项说明
> 除 `id` 外，上面列出的配置项**都不是必需的**；如果不设置，就使用上面显示的默认值。
> `max-varchar-length` 默认为 **2500**。

#### 4.3.1 Transaction Configuration for the JobRepository（p41）

- **如果使用 namespace 或提供的 FactoryBean，会自动在 repository 周围创建事务性 advice（transactional advice）**。
- 目的：**确保批处理元数据（包括失败后重启所必需的状态）被正确持久化**。

> [!warning] 严重警告
> **如果 repository 方法不是事务性的，框架的行为是没有明确定义的（not well defined）。**

**`create*` 方法的隔离级别被单独指定**，目的：
> 确保**当作业被启动时，如果两个进程试图同时启动同一个作业，只有一个会成功**。

| 隔离级别 | 评价（原文） |
|---|---|
| **`SERIALIZABLE`**（默认） | "quite aggressive"（相当激进） |
| `READ_COMMITTED` | "usually works equally well"（通常同样有效） |
| `READ_UNCOMMITTED` | 如果两个进程不太可能以这种方式冲突，则**可以接受** |

> [!note] 为什么默认 SERIALIZABLE 也 OK
> 由于对 `create*` 方法的调用**非常短（quite short）**，**只要数据库平台支持**，`SERIALIZED` **不太可能造成问题**。不过**可以覆盖此设置**。

**XML 覆盖隔离级别（Example 6）**：

```xml
<job-repository id="jobRepository"
                isolation-level-for-create="REPEATABLE_READ" />
```

**Java 覆盖隔离级别（Example 7）**：

```java
@Configuration
@EnableBatchProcessing(isolationLevelForCreate = "ISOLATION_REPEATABLE_READ")
public class MyJobConfiguration {
   // job definition
}
```

> [!note] 若不使用 namespace
> **必须自己用 AOP 配置 repository 的事务行为。**

**XML 用 AOP 配置事务（Example 8）**：

```xml
<aop:config>
    <aop:advisor
           pointcut="execution(* org.springframework.batch.core..*Repository+.*(..))"/>
    <advice-ref="txAdvice" />   <!-- 原文如此：应为 <aop:advice-ref .../> -->
</aop:config>

<tx:advice id="txAdvice" transaction-manager="transactionManager">
    <tx:attributes>
        <tx:method name="*" />
    </tx:attributes>
</tx:advice>
```

> [!warning] 原文疑似笔误
> 上例中 `<advice-ref="txAdvice" />` 这一行**缺少 `aop:` 前缀且不成合法 XML 元素**（应为 `<aop:advice-ref ref="txAdvice"/>`）。此处如实标注原文问题。
> 原文说明：该片段**几乎可以原样使用，无需改动**；还要记得**包含适当的 namespace 声明**，并确保 **`spring-tx` 与 `spring-aop`（或整个 Spring）在 classpath 上**。

**Java 用 `TransactionProxyFactoryBean` 配置事务（Example 9）**：

```java
@Bean
public TransactionProxyFactoryBean baseProxy() {
    TransactionProxyFactoryBean transactionProxyFactoryBean = new TransactionProxyFactoryBean();
    Properties transactionAttributes = new Properties();
    transactionAttributes.setProperty("*", "PROPAGATION_REQUIRED");
    transactionProxyFactoryBean.setTransactionAttributes(transactionAttributes);
    transactionProxyFactoryBean.setTarget(jobRepository());
    transactionProxyFactoryBean.setTransactionManager(transactionManager());
    return transactionProxyFactoryBean;
}
```

#### 4.3.2 Changing the Table Prefix（p43）

`JobRepository` 另一个可修改的属性是**元数据表的表前缀**。

- **默认**全部以 **`BATCH_`** 开头，例如 `BATCH_JOB_EXECUTION` 与 `BATCH_STEP_EXECUTION`。
- **可能需要修改前缀的原因**：
  1. **schema 名需要前置到表名**；
  2. **同一个 schema 中需要多于一套的元数据表**。

**XML（Example 10）**：

```xml
<job-repository id="jobRepository"
                table-prefix="SYSTEM.TEST_" />
```

**Java（Example 11）**：

```java
@Configuration
@EnableBatchProcessing(tablePrefix = "SYSTEM.TEST_")
public class MyJobConfiguration {
   // job definition
}
```

> [!note] 效果
> 经过上述更改，**对元数据表的每个查询都以 `SYSTEM.TEST_` 为前缀**；`BATCH_JOB_EXECUTION` 变成 **`SYSTEM.TEST_JOB_EXECUTION`**。

> [!warning] 原文 NOTE（重要限制）
> **只有表前缀是可配置的。表名与列名不可配置。**

#### 4.3.3 Non-standard Database Types in a Repository（p44）

- 如果使用的**数据库平台不在受支持平台列表中**，而 **SQL 变体足够接近**，则**可以使用受支持类型之一**。
- 做法：使用**原始的 `JobRepositoryFactoryBean`**（而不是 namespace 快捷方式），并用它**把 database type 设为最接近的匹配**。

**XML（Example 12）**：

```xml
<bean id="jobRepository" class="org...JobRepositoryFactoryBean">
    <property name="databaseType" value="db2"/>
    <property name="dataSource" ref="dataSource"/>
</bean>
```

**Java（Example 13）**：

```java
@Bean
public JobRepository jobRepository() throws Exception {
    JobRepositoryFactoryBean factory = new JobRepositoryFactoryBean();
    factory.setDataSource(dataSource);
    factory.setDatabaseType("db2");
    factory.setTransactionManager(transactionManager);
    return factory.getObject();
}
```

> [!note] 自动检测与兜底
> - 如果**未指定 database type**，`JobRepositoryFactoryBean` 会**尝试从 `DataSource` 自动检测**数据库类型。
> - **各平台间的主要差异主要体现在「主键自增策略」上**，因此**通常还需要覆盖 `incrementerFactory`**（使用 Spring Framework 提供的标准实现之一）。
> - **如果这样还不行，或者你用的不是 RDBMS**，唯一的选择可能是**实现 `SimpleJobRepository` 所依赖的各个 Dao 接口**，并以**常规的 Spring 方式手工装配**起来。

### 4.4 Configuring a JobLauncher（p44）

> [!note] 原文笔误标注
> 本节开头原文写作 *"When you use `@EnableBatchProcessing`, a **`JobRegistry`** is provided for you."* —— 按本节主题应为 **`JobLauncher`**。此处如实标注原文笔误。

- **`JobLauncher` 接口最基本的实现是 `TaskExecutorJobLauncher`。**
- **它唯一必需的依赖是一个 `JobRepository`**（需要用来获取 execution）。

**XML（Example 14）**：

```xml
<bean id="jobLauncher"
      class="org.springframework.batch.core.launch.support.TaskExecutorJobLauncher">
    <property name="jobRepository" ref="jobRepository" />
</bean>
```

**Java（Example 15）**：

```java
@Bean
public JobLauncher jobLauncher() throws Exception {
    TaskExecutorJobLauncher jobLauncher = new TaskExecutorJobLauncher();
    jobLauncher.setJobRepository(jobRepository);
    jobLauncher.afterPropertiesSet();   // 必须调用以完成初始化
    return jobLauncher;
}
```

> [!info] 建议复习原书图表：第 45 页 - Figure 8. Job Launcher Sequence
> 该时序图展示「一旦获取到 `JobExecution`，它被传给 `Job` 的 `execute` 方法，最终把 `JobExecution` 返回给调用者」；
> **核心结论：同步序列很简单，从调度器启动时工作良好——但直接搬到 HTTP 请求上会有问题。**

> [!warning] 从 HTTP 请求启动的问题
> 在这种场景下，**启动必须异步完成**，以便 `TaskExecutorJobLauncher` **立即返回给调用者**。
> 原因：**让一个 HTTP 请求保持打开状态长达长运行进程（如批处理作业）所需的时间，不是好实践。**

> [!info] 建议复习原书图表：第 45 页 - Figure 9. Asynchronous Job Launcher Sequence
> 展示「配置 `TaskExecutor` 后，`JobLauncher` 立即返回 `JobExecution`，作业在后台继续跑」的时序；
> **核心结论：异步化的关键只是在 `JobLauncher` 上挂一个 `TaskExecutor`，业务代码完全不用改。**

**XML 配置异步（Example 16）**：

```xml
<bean id="jobLauncher"
      class="org.springframework.batch.core.launch.support.TaskExecutorJobLauncher">
    <property name="jobRepository" ref="jobRepository" />
    <property name="taskExecutor">
        <bean class="org.springframework.core.task.SimpleAsyncTaskExecutor" />
    </property>
</bean>
```

**Java 配置异步（Example 17）**：

```java
@Bean
public JobLauncher jobLauncher() {
    TaskExecutorJobLauncher jobLauncher = new TaskExecutorJobLauncher();
    jobLauncher.setJobRepository(jobRepository());
    jobLauncher.setTaskExecutor(new SimpleAsyncTaskExecutor());
    jobLauncher.afterPropertiesSet();
    return jobLauncher;
}
```

> [!note] 可扩展性
> **可以使用 spring `TaskExecutor` 接口的任何实现**来控制作业如何被异步执行。

### 4.5 Running a Job（p47）

> [!note] 最小启动条件
> 启动一个批处理作业**至少需要两样东西**：**要启动的 `Job`** 和 **一个 `JobLauncher`**。
> 二者**可以在同一上下文中，也可以在不同上下文中**。
>
> | 场景 | 特点 |
> |---|---|
> | 从**命令行**启动 | 每个 `Job` 都会**实例化一个新的 JVM**，因此**每个 job 都有自己的 `JobLauncher`** |
> | 在 **Web 容器**内、处于 `HttpRequest` 作用域中 | 通常**只有一个 `JobLauncher`**（配置为异步启动），**多个请求调用它**来启动各自的作业 |

#### 4.5.1 Running Jobs from the Command Line（p47）

- 如果想**从企业调度器运行作业，命令行是主要接口**。
- 原因：**大多数调度器**（**Quartz 除外**，除非使用 `NativeJob`）**直接和操作系统进程打交道**，主要通过 **shell 脚本**启动。
- 除 shell 脚本外还有许多启动 Java 进程的方式：Perl、Ruby、甚至构建工具（Ant 或 Maven）。但**因为大多数人都熟悉 shell 脚本**，本例聚焦于它。

**The CommandLineJobRunner**

- 因为启动作业的脚本**必须启动一个 Java 虚拟机**，所以**需要一个带 `main` 方法的类作为主要入口点**。
- Spring Batch 提供了一个实现来充当此角色：**`CommandLineJobRunner`**。
  > [!note] 定位说明
  > 这只是**引导（bootstrap）应用的一种方式**；启动 Java 进程的方式有很多，**这个类绝不应被视为唯一/权威的方式**。

**`CommandLineJobRunner` 执行四项任务**：

1. **加载适当的 `ApplicationContext`**；
2. **把命令行参数解析为 `JobParameters`**；
3. **根据参数定位适当的 job**；
4. **使用应用上下文中提供的 `JobLauncher` 启动该 job**。

> [!note] 全部这些任务**只靠传入的参数**完成。

**Table 14. CommandLineJobRunner arguments（必填参数）**：

| 参数 | 说明 |
|---|---|
| `jobPath` | 用于创建 `ApplicationContext` 的 **XML 文件的位置**。该文件应包含**运行完整 Job 所需的一切** |
| `jobName` | 要运行的 **job 的名称** |

- **这两个参数必须传入，路径在前、名称在后。**
- **这些之后的所有参数**都被视为**作业参数**，被转换成一个 `JobParameters` 对象，并且**必须是 `name=value` 的格式**。

**示例：把日期作为作业参数传入**

```bash
# job 定义在 XML 中
bash$ java CommandLineJobRunner endOfDayJob.xml endOfDay schedule.date=2007-05-05,java.time.LocalDate

# job 定义在 Java 配置类中（传入全限定类名）
bash$ java CommandLineJobRunner io.spring.EndOfDayJobConfiguration endOfDay schedule.date=2007-05-05,java.time.LocalDate
```

> [!tip] 标识性参数 vs 非标识性参数（原文 NOTE，重要）
> **默认情况下，`CommandLineJobRunner` 使用一个 `DefaultJobParametersConverter`，它会隐式地把 key/value 对转换为「标识性（identifying）」作业参数。**
> 但可以通过**在参数后追加 `true` 或 `false` 后缀**来**显式指定**哪些参数是标识性的、哪些不是。
>
> ```bash
> # schedule.date 是标识性参数；vendor.id 不是
> bash$ java CommandLineJobRunner endOfDayJob.xml endOfDay \
>                                 schedule.date=2007-05-05,java.time.LocalDate,true \
>                                 vendor.id=123,java.lang.Long,false
>
> bash$ java CommandLineJobRunner io.spring.EndOfDayJobConfiguration endOfDay \
>                                 schedule.date=2007-05-05,java.time.LocalDate,true \
>                                 vendor.id=123,java.lang.Long,false
> ```
>
> **可以通过使用自定义 `JobParametersConverter` 来覆盖此行为。**

> [!note] 参数解析说明
> - **第一个参数**是 job 的配置位置（**XML 文件或全限定类名**）；
> - **第二个参数** `endOfDay` 表示 **job 名称**；
> - **最后一个参数** `schedule.date=2007-05-05,java.time.LocalDate` 被转换为一个 **`java.time.LocalDate` 类型的 `JobParameter` 对象**。
> - 多数情况下会想**用 manifest 在 jar 中声明 main class**，这里为了简单直接用了类名。

**EndOfDay 的示例配置**

XML（Example 18）：

```xml
<job id="endOfDay">
    <step id="step1" parent="simpleStep" />
</job>
<!-- Launcher details removed for clarity -->
<beans:bean id="jobLauncher"
         class="org.springframework.batch.core.launch.support.TaskExecutorJobLauncher" />
```

Java（Example 19）：

```java
@Configuration
@EnableBatchProcessing
public class EndOfDayJobConfiguration {

    @Bean
    public Job endOfDay(JobRepository jobRepository, Step step1) {
        return new JobBuilder("endOfDay", jobRepository)
                    .start(step1)
                    .build();
    }

    @Bean
    public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
        return new StepBuilder("step1", jobRepository)
                    .tasklet((contribution, chunkContext) -> null, transactionManager)
                    .build();
    }
}
```

> [!note] 原文说明
> 上述示例**过于简化**（在 Spring Batch 中运行一个批处理作业通常还有更多要求），但它足以展示 `CommandLineJobRunner` 的**两个主要要求：`Job` 与 `JobLauncher`**。
> 注意 `StepBuilder("step1", jobRepository)` + `.tasklet(tasklet, transactionManager)` 是 **v5 的签名**（v4 为 `StepBuilderFactory`）。

**Exit Codes**

> [!note] 背景
> 从命令行启动批处理作业时，**通常使用企业调度器**。大多数调度器**相当"笨"**，**只在进程级别工作** —— 它们只知道某个操作系统进程（如它们调用的 shell 脚本）。
> 在这种场景下，**向调度器回报作业成功或失败的唯一方式就是返回码（return codes）**。

- **返回码**：进程返回给调度器的一个**数字**，用于指示运行结果。
  - **最简单情况**：`0` = 成功，`1` = 失败。
  - **更复杂场景**：*"如果 job A 返回 4，就启动 job B；如果返回 5，就启动 job C。"* —— 这类行为**在调度器级别配置**，但重要的是**像 Spring Batch 这样的处理框架要提供一种为特定批处理作业返回 exit code 的数字表示的方式**。

- 在 Spring Batch 中，这被封装在 **`ExitStatus`** 中（第 5 章详述）。
  **就讨论 exit codes 而言，唯一需要知道的重要一点**：**`ExitStatus` 有一个 exit code 属性**，由**框架（或开发者）设置**，并**作为从 `JobLauncher` 返回的 `JobExecution` 的一部分被返回**。

- **`CommandLineJobRunner` 通过 `ExitCodeMapper` 接口把这个字符串值转换为数字**：

```java
public interface ExitCodeMapper {
    public int intValue(String exitCode);
}
```

> [!note] 契约
> `ExitCodeMapper` 的基本契约是：**给定一个字符串 exit code，返回一个数字表示**。

**默认实现：`SimpleJvmExitCodeMapper`**

| 返回值 | 含义 |
|---|---|
| **0** | completion（完成） |
| **1** | generic errors（通用错误） |
| **2** | **任何 job runner 错误**，例如在所提供的上下文中找不到 `Job` |

> [!warning] 定制方式（反直觉）
> 因为 **`CommandLineJobRunner` 是创建 `ApplicationContext` 的类，因此不能被「装配」在一起**，任何需要被覆盖的值**都必须 autowire**。
> 这意味着：**如果在 `BeanFactory` 中找到 `ExitCodeMapper` 的一个实现，它会在上下文创建之后被注入到 runner 中。**
>
> 因此，**提供自己的 `ExitCodeMapper` 只需做一件事**：把该实现**声明为一个根级 bean（root level bean）**，并确保它是 **runner 所加载的 `ApplicationContext` 的一部分**。
> 若需要比上述三个值更复杂的映射，则**必须提供 `ExitCodeMapper` 接口的自定义实现**。

#### 4.5.2 Running Jobs from within a Web Container（p50）

- 历史上，离线处理（如批处理作业）是从命令行启动的。
- **但有许多场景下从 `HttpRequest` 启动是更好的选择**：报表（reporting）、临时（ad-hoc）作业运行、Web 应用支持等。

> [!warning] 最重要的关注点
> 因为**批处理作业（按定义）是长时间运行的**，最重要的关注点是**异步启动作业**。

> [!info] 建议复习原书图表：第 50 页 - Figure 10. Asynchronous Job Launcher Sequence From Web Container
> 展示「Spring MVC controller → 异步 JobLauncher → 立即返回 JobExecution」；
> **核心结论：controller 立即返回的「非阻塞行为」是处理 HttpRequest 时的硬性要求，作业仍在后台跑。**

**示例 controller（Spring MVC）**：

```java
@Controller
public class JobLauncherController {

    @Autowired
    JobLauncher jobLauncher;

    @Autowired
    Job job;

    @RequestMapping("/jobLauncher.html")
    public void handle() throws Exception{
        // 立即返回；Job 很可能仍在运行
        jobLauncher.run(job, new JobParameters());
    }
}
```

### 4.6 Advanced Metadata Usage（p51）

> [!abstract] 本节主线
> 到目前为止讨论了 `JobLauncher` 与 `JobRepository` 两个接口 —— 它们合起来代表**作业的简单启动**与**批处理领域对象的基本 CRUD 操作**。
> 但在**拥有数百个批处理作业与复杂调度需求的大型批处理环境中**，需要**对元数据进行更高级的访问** —— 这就是 **`JobExplorer`（只读查询）** 与 **`JobOperator`（控制：停止/重启/汇总）** 的用武之地。

> [!info] 建议复习原书图表：第 51 页 - Figure 11. Job Repository
> 展示 `JobLauncher` 用 `JobRepository` 创建新的 `JobExecution` 并运行它们；`Job` 与 `Step` 实现随后**在 Job 运行期间使用同一个 `JobRepository`** 对同样的 executions 做基本更新；
> **核心结论：`JobRepository` 被「启动方」与「执行方」共享，是并发写入元数据的唯一入口。**

> [!info] 建议复习原书图表：第 52 页 - Figure 12. Advanced Job Repository Access
> 在 Figure 11 基础上加入 `JobExplorer` 与 `JobOperator`；
> **核心结论：基本操作对简单场景足够，大规模场景必须在 `JobRepository` 之外额外提供「只读查询」与「运维控制」两类入口。**

#### 4.6.1 Querying the Repository（p53）

在任何高级特性之前，**最基本的需求是能够查询 repository 中已有的 executions**。该功能由 **`JobExplorer` 接口**提供：

```java
public interface JobExplorer {
    List<JobInstance> getJobInstances(String jobName, int start, int count);
    JobExecution getJobExecution(Long executionId);
    StepExecution getStepExecution(Long jobExecutionId, Long stepExecutionId);
    JobInstance getJobInstance(Long instanceId);
    List<JobExecution> getJobExecutions(JobInstance jobInstance);
    Set<JobExecution> findRunningJobExecutions(String jobName);
}
```

> [!note] 本质
> 从其方法签名可以明显看出，**`JobExplorer` 是 `JobRepository` 的只读版本**；并且**像 `JobRepository` 一样，可以通过 factory bean 轻松配置**。

**XML（Example 20）**：

```xml
<bean id="jobExplorer" class="org.spr...JobExplorerFactoryBean"
      p:dataSource-ref="dataSource" />
```

**Java（Example 21）**：

```java
// This would reside in your DefaultBatchConfiguration extension
@Bean
public JobExplorer jobExplorer() throws Exception {
    JobExplorerFactoryBean factoryBean = new JobExplorerFactoryBean();
    factoryBean.setDataSource(this.dataSource);
    return factoryBean.getObject();
}
```

**表前缀**：

> 本章前面提到可以修改 `JobRepository` 的表前缀以支持不同版本或 schema。**因为 `JobExplorer` 操作的是同样的表，它也需要设置前缀的能力。**

XML（Example 22）：

```xml
<bean id="jobExplorer" class="org.spr...JobExplorerFactoryBean"
        p:tablePrefix="SYSTEM."/>
```

Java（Example 23）：

```java
// This would reside in your DefaultBatchConfiguration extension
@Bean
public JobExplorer jobExplorer() throws Exception {
    JobExplorerFactoryBean factoryBean = new JobExplorerFactoryBean();
    factoryBean.setDataSource(this.dataSource);
    factoryBean.setTablePrefix("SYSTEM.");
    return factoryBean.getObject();
}
```

#### 4.6.2 JobRegistry（p54）

- **`JobRegistry`（及其父接口 `JobLocator`）不是必需的**，但如果想**跟踪上下文中哪些 job 可用**，它会很有用。
- 当 job 是在别处创建的（例如**在子上下文中**）时，它也**有助于在应用上下文中集中收集 job**。
- 还可以使用**自定义 `JobRegistry` 实现**来**操纵已注册 job 的名称与其它属性**。
- 框架**只提供了一个实现**，基于**从 job name 到 job instance 的简单 map**（即 `MapJobRegistry`）。

XML 配置：

```xml
<bean id="jobRegistry" class=
"org.springframework.batch.core.configuration.support.MapJobRegistry" />
```

Java 配置（使用 `@EnableBatchProcessing` 时会**自动提供** `JobRegistry`；下面是定制方式）：

```java
// This is already provided via the @EnableBatchProcessing but can be customized
// via overriding the bean in the DefaultBatchConfiguration
@Override
@Bean
public JobRegistry jobRegistry() throws Exception {
    return new MapJobRegistry();
}
```

**填充 `JobRegistry` 有两种方式**：① 使用 **bean post processor**；② 使用 **registrar 生命周期组件**。

##### JobRegistryBeanPostProcessor（p55）

**这是一个 bean 后处理器，可以在所有 job 被创建时注册它们。**

XML（Example 24）：

```xml
<bean id="jobRegistryBeanPostProcessor" class="org.spr...JobRegistryBeanPostProcessor">
    <property name="jobRegistry" ref="jobRegistry"/>
</bean>
```

Java（Example 25）：

```java
@Bean
public JobRegistryBeanPostProcessor jobRegistryBeanPostProcessor(JobRegistry jobRegistry) {
    JobRegistryBeanPostProcessor postProcessor = new JobRegistryBeanPostProcessor();
    postProcessor.setJobRegistry(jobRegistry);
    return postProcessor;
}
```

> [!note] 为什么要给它一个 id
> 虽**不是严格必要**，但示例中的后处理器**被赋予了一个 id**，这样它**可以被包含在子上下文中**（例如作为 **parent bean definition**），从而使**在那里创建的所有 job 也被自动注册**。

##### AutomaticJobRegistrar（p56）

**这是一个生命周期组件，它创建子上下文，并在这些上下文中的 job 被创建时注册它们。**

**这么做的一个好处**：**虽然子上下文中的 job 名称在 registry 中仍必须全局唯一，但它们的依赖可以拥有"自然"的名字。**

> [!tip] 典型场景（原文举例，很实用）
> 可以创建一组 XML 配置文件，**每个文件只有一个 Job**，但它们都有**同名的 `ItemReader` bean（如 `reader`）的不同定义**。
> - 如果**把这些文件都导入到同一个上下文**，`reader` 定义会**相互冲突并覆盖**；
> - 但**使用 automatic registrar 就避免了这一点**。
>
> → 这使得**集成来自应用不同模块的 job 变得更容易**。

XML（Example 26）：

```xml
<bean class="org.spr...AutomaticJobRegistrar">
   <property name="applicationContextFactories">
     <bean class="org.spr...ClasspathXmlApplicationContextsFactoryBean">
        <property name="resources" value="classpath*:/config/job*.xml" />
     </bean>
   </property>
   <property name="jobLoader">
     <bean class="org.spr...DefaultJobLoader">
        <property name="jobRegistry" ref="jobRegistry" />
     </bean>
   </property>
</bean>
```

Java（Example 27）：

```java
@Bean
public AutomaticJobRegistrar registrar() {
    AutomaticJobRegistrar registrar = new AutomaticJobRegistrar();
    registrar.setJobLoader(jobLoader());
    registrar.setApplicationContextFactories(applicationContextFactories());
    registrar.afterPropertiesSet();
    return registrar;
}
```

**registrar 有两个必需属性**：

| 属性 | 作用 |
|---|---|
| **`ApplicationContextFactory` 数组** | 负责**创建子上下文**（上例中由便利的 factory bean 创建） |
| **`JobLoader`** | 负责**管理子上下文的生命周期**并在 `JobRegistry` 中**注册 job** |

> [!note] `ClassPathXmlApplicationContextFactory` 的特性
> 最常见的用法（如上例）是使用 `ClassPathXmlApplicationContextFactory`。
> **该 factory 的一个特性是：默认会把父上下文的一部分配置复制到子上下文。**
> 例如：**不必在子上下文中重新定义 `PropertyPlaceholderConfigurer` 或 AOP 配置** —— 只要它们应与父上下文相同。

> [!tip] 组合使用
> **`AutomaticJobRegistrar` 可以与 `JobRegistryBeanPostProcessor` 结合使用**（**只要同时使用了 `DefaultJobLoader`**）。
> 例如：**如果主父上下文以及子位置中都有 job 定义**，这种组合就是可取的。

#### 4.6.3 JobOperator（p57）

- 如前所述：**`JobRepository` 提供对元数据的 CRUD 操作，`JobExplorer` 提供对元数据的只读操作。**
- 然而，**这些操作在组合使用以执行常见监控任务时最有用** —— 如**停止（stopping）、重启（restarting）或汇总（summarizing）一个 Job**，这通常是**批处理操作员（batch operators）**所做的事。
- Spring Batch 在 **`JobOperator` 接口**中提供这类操作：

```java
public interface JobOperator {
    List<Long> getExecutions(long instanceId) throws NoSuchJobInstanceException;
    List<Long> getJobInstances(String jobName, int start, int count)
          throws NoSuchJobException;
    Set<Long> getRunningExecutions(String jobName) throws NoSuchJobException;
    String getParameters(long executionId) throws NoSuchJobExecutionException;
    Long start(String jobName, String parameters)
          throws NoSuchJobException, JobInstanceAlreadyExistsException;
    Long restart(long executionId)
          throws JobInstanceAlreadyCompleteException, NoSuchJobExecutionException,
                 NoSuchJobException, JobRestartException;
    Long startNextInstance(String jobName)
          throws NoSuchJobException, JobParametersNotFoundException, JobRestartException,
                 JobExecutionAlreadyRunningException, JobInstanceAlreadyCompleteException;
    boolean stop(long executionId)
          throws NoSuchJobExecutionException, JobExecutionNotRunningException;
    String getSummary(long executionId) throws NoSuchJobExecutionException;
    Map<Long, String> getStepExecutionSummaries(long executionId)
          throws NoSuchJobExecutionException;
    Set<String> getJobNames();
}
```

> [!note] 依赖多的原因
> 上述操作**代表了来自许多不同接口的方法**，如 **`JobLauncher`、`JobRepository`、`JobExplorer` 和 `JobRegistry`**。
> 因此，**所提供的 `JobOperator` 实现（`SimpleJobOperator`）有很多依赖**。

**XML bean 定义**：

```xml
<bean id="jobOperator" class="org.spr...SimpleJobOperator">
    <property name="jobExplorer">
        <bean class="org.spr...JobExplorerFactoryBean">
            <property name="dataSource" ref="dataSource" />
        </bean>
    </property>
    <property name="jobRepository" ref="jobRepository" />
    <property name="jobRegistry" ref="jobRegistry" />
    <property name="jobLauncher" ref="jobLauncher" />
</bean>
```

**Java bean 定义**：

```java
/**
 * All injected dependencies for this bean are provided by the
 * @EnableBatchProcessing infrastructure out of the box.
 */
@Bean
public SimpleJobOperator jobOperator(JobExplorer jobExplorer,
                              JobRepository jobRepository,
                              JobRegistry jobRegistry,
                              JobLauncher jobLauncher) {
    SimpleJobOperator jobOperator = new SimpleJobOperator();
    jobOperator.setJobExplorer(jobExplorer);
    jobOperator.setJobRepository(jobRepository);
    jobOperator.setJobRegistry(jobRegistry);
    jobOperator.setJobLauncher(jobLauncher);
    return jobOperator;
}
```

> [!note] v5 变更
> **从 5.0 版开始，`@EnableBatchProcessing` 注解会在应用上下文中自动注册一个 job operator bean**（对应 2.9.1）。

> [!warning] 原文 NOTE（重要）
> **如果你在 job repository 上设置了表前缀，不要忘记也在 job explorer 上设置它。**

#### 4.6.4 JobParametersIncrementer（p59）

- `JobOperator` 的**大多数方法都是自解释的**（详见接口 Javadoc）。**但 `startNextInstance` 方法值得注意**。
- **该方法总是启动一个 `Job` 的新实例。**
- **适用场景**：如果某个 `JobExecution` 有**严重问题**，需要**从头重新开始**该 Job —— 这会非常有用。

> [!note] 与 `JobLauncher` 的区别（核心考点）
> - **`JobLauncher`**：需要一个**新的 `JobParameters` 对象**来触发新的 `JobInstance`。
> - **`startNextInstance`**：如果参数与之前任何一组参数**不同**，它就使用**绑定到该 Job 的 `JobParametersIncrementer`** 来**强制让 Job 进入一个新实例**。

```java
public interface JobParametersIncrementer {
    JobParameters getNext(JobParameters parameters);
}
```

> [!note] 契约与动机
> 契约：**给定一个 `JobParameters` 对象，通过递增其中可能包含的任何必要值，返回"下一个" `JobParameters` 对象**。
>
> **为什么需要这个策略？** 因为**框架无法知道对 `JobParameters` 的什么改动才使其变成"下一个"实例**。
> 例如：如果 `JobParameters` 中唯一的值是一个 **date**，而要创建下一个实例 —— 那么该值应该**递增一天**（日作业）还是**递增一周**（周作业）？
> **对任何有助于标识 Job 的数值型值，都存在同样的问题。**

**示例实现（`run.id` 递增器）**：

```java
public class SampleIncrementer implements JobParametersIncrementer {
    public JobParameters getNext(JobParameters parameters) {
        if (parameters == null || parameters.isEmpty()) {
            // 从未运行过 -> 返回初始状态
            return new JobParametersBuilder().addLong("run.id", 1L).toJobParameters();
        }
        long id = parameters.getLong("run.id", 1L) + 1;
        return new JobParametersBuilder().addLong("run.id", id).toJobParameters();
    }
}
```

> [!note] 逻辑说明
> 本例中 **key 为 `run.id` 的值用于区分各个 `JobInstance`**。
> - 如果传入的 `JobParameters` 为 `null`，可以**假定该 Job 以前从未运行过**，因此返回**初始状态**；
> - 否则，**获取旧值、加一、返回**。

**关联的两种方式**：

```xml
<!-- XML：使用 namespace 的 incrementer 属性 -->
<job id="footballJob" incrementer="sampleIncrementer">
    ...
</job>
```

```java
// Java：builder 的 .incrementer(...)
@Bean
public Job footballJob(JobRepository jobRepository) {
    return new JobBuilder("footballJob", jobRepository)
                     .incrementer(sampleIncrementer())
                     ...
                     .build();
}
```

> [!tip] 实战提示
> 这就是 **`RunIdIncrementer`** 的典型用法 —— 每次启动自动加 `run.id`，保证每次都是新 `JobInstance`，从而**避开 `JobInstanceAlreadyCompleteException`**。

#### 4.6.5 Stopping a Job（p61）

> [!note] 最常见的 `JobOperator` 用例之一：**优雅地停止一个 Job**。

```java
Set<Long> executions = jobOperator.getRunningExecutions("sampleJob");
jobOperator.stop(executions.iterator().next());
```

> [!warning] 关键机制：关闭不是立即的（高频考点）
> **关闭不是立即发生的**，因为**没有办法强制立即关闭** —— 尤其是**当执行当前正处于框架无法控制的开发者代码中时**（例如一个业务 service）。
>
> 但**一旦控制权返回给框架**，它会：
> 1. 把**当前 `StepExecution` 的 status 设为 `BatchStatus.STOPPED`**，并保存；
> 2. 对 **`JobExecution`** 做同样的事；
> 3. 然后结束。

#### 4.6.6 Aborting a Job（p61）

| 状态 | 能否被重启 |
|---|---|
| **`FAILED`** 的 job execution | **可以**被重启（**前提是该 Job 是 restartable 的**） |
| **`ABANDONED`** 的 job execution | **不能**被框架重启 |

> [!note] `ABANDONED` 在 step execution 中的用途
> **`ABANDONED` 状态也用于 step execution**，用来**在重启的 job execution 中把它们标记为可跳过（skippable）**。
> **如果**一个 job 正在运行并**遇到一个在上次失败的 job execution 中被标记为 `ABANDONED` 的 step**，它**会继续前进到下一个 step**（下一个 step 由 **job flow 定义**与 **step execution exit status** 决定）。

> [!warning] 进程被强杀时的处理（重要运维知识）
> **如果进程死掉了（`kill -9` 或服务器故障）**，那么 job 当然**没有在运行**，但 **`JobRepository` 无从得知** —— 因为**在进程死掉之前没有人告诉它**。
>
> → **必须手动告诉它**：你知道该 execution **要么失败了、要么应被视为已中止**（**把它的 status 改为 `FAILED` 或 `ABANDONED`**）。
>
> → **这是一个业务决策，没有办法自动化**。
>
> → **只有当它是 restartable 的且你确定重启数据是有效的时，才把状态改为 `FAILED`。**

---

## 第 5 章 Configuring a Step（p62）

> [!abstract] 本章主线
> `Step` 封装批处理作业中一个**独立的、顺序的阶段**，包含**定义与控制实际批处理所需的全部信息**。
> 本章四大部分：
> 1. **5.1 Chunk-oriented Processing**（核心）：配置 step、继承父 step、**commit interval**、**重启配置（start-limit / allow-start-if-complete）**、**跳过逻辑**、**重试逻辑**、**回滚控制**、**事务属性**、**`ItemStream` 注册**、**拦截 step 执行（各类监听器）**。
> 2. **5.2 `TaskletStep`**：非 chunk 的简单 step（`TaskletAdapter`、示例实现）。
> 3. **5.3 Controlling Step Flow**：顺序流、条件流、停止配置、编程式决策、split 并行流、外部化流定义。
> 4. **5.4 Late Binding**：`StepScope` / `JobScope` / `ItemStream` 组件的作用域 —— **解决「配置项在运行时才能确定」的问题**。

> [!info] 建议复习原书图表：第 62 页 - Figure 13. Step
> 展示 `Step` 的内部构成（`ItemReader` / `ItemProcessor` / `ItemWriter` + 各种协作组件）；
> **核心结论：`Step` 看似简单，实则是「潜在包含大量协作者的极其复杂的类」——这正是要用 namespace / builder 来配置的原因。**

### 5.1 Chunk-oriented Processing（p62）

> [!note] 定义（必背）
> Spring Batch 在其**最常见的实现**中使用 **"chunk-oriented"（面向块）处理风格**。
> **Chunk-oriented processing 指的是：一次读取一条数据，并创建在一个事务边界内被写出的 'chunks'。**
> **一旦读取的 item 数量等于 commit interval，整个 chunk 就被 `ItemWriter` 写出，然后事务提交。**

> [!info] 建议复习原书图表：第 62 页 - Figure 14. Chunk-oriented Processing
> 展示 `read → read → ... → (达到 commit interval) → write → commit` 的循环；
> **核心结论：事务边界落在「一次 write + 一次 commit」上，而不是「一次 read」上——这是 Spring Batch 性能与一致性的关键。**

**伪代码（无 `ItemProcessor` 的简化形式）**：

```java
List items = new Arraylist();
for(int i = 0; i < commitInterval; i++){
    Object item = itemReader.read();
    if (item != null) {
        items.add(item);
    }
}
itemWriter.write(items);
```

> [!info] 建议复习原书图表：第 63 页 - Figure 15. Chunk-oriented Processing with Item Processor
> 在 Figure 14 基础上插入 `ItemProcessor` 阶段；
> **核心结论：`ItemProcessor` 是在「读满一整块之后、写出之前」集中执行的——所以 processor 抛异常时，整块的读都要按 skip/retry 规则处理。**

**伪代码（带 `ItemProcessor` 的简化形式）**：

```java
List items = new Arraylist();
for(int i = 0; i < commitInterval; i++){
    Object item = itemReader.read();
    if (item != null) {
        items.add(item);
    }
}
List processedItems = new Arraylist();
for(Object item: items){
    Object processedItem = itemProcessor.process(item);
    if (processedItem != null) {          // 返回 null = 过滤掉
        processedItems.add(processedItem);
    }
}
itemWriter.write(processedItems);
```

> [!warning] 易错点：processor 的「过滤」与「跳过」不是一回事
> - **过滤（filter）**：processor **主动返回 `null`**，item 不进入 `processedItems`，**计入 `filterCount`**，**不是异常**。
> - **跳过（skip）**：**抛异常**后按 skip 规则处理，**计入 `readSkipCount`/`processSkipCount`/`writeSkipCount`**。

#### 5.1.1 Configuring a Step（p64）

> [!note] 矛盾修辞
> 尽管 `Step` 的**必需依赖列表相对较短**，但它是一个**极其复杂的类，可能包含许多协作者**。为简化配置，可以使用 **Spring Batch XML namespace** 或 **builders**。

**XML（Example 28）**：

```xml
<job id="sampleJob" job-repository="jobRepository">
    <step id="step1">
        <tasklet transaction-manager="transactionManager">
            <chunk reader="itemReader" writer="itemWriter" commit-interval="10"/>
        </tasklet>
    </step>
</job>
```

**Java（Example 29）**：

```java
/**
 * Note the JobRepository is typically autowired in and not needed to be explicitly configured
 */
@Bean
public Job sampleJob(JobRepository jobRepository, Step sampleStep) {
    return new JobBuilder("sampleJob", jobRepository)
                .start(sampleStep)
                .build();
}

/**
 * Note the TransactionManager is typically autowired in and not needed to be explicitly configured
 */
@Bean
public Step sampleStep(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("sampleStep", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .build();
}
```

**创建一个 item-oriented step 所需的依赖（原文逐条列出）**：

| 依赖 | XML 名 | Java 名 | 说明 |
|---|---|---|---|
| `reader` | `reader` | `.reader(...)` | 提供待处理 items 的 `ItemReader` |
| `writer` | `writer` | `.writer(...)` | 处理 `ItemReader` 所提供 items 的 `ItemWriter` |
| `transaction-manager` | `transaction-manager` | `transactionManager` | Spring 的 `PlatformTransactionManager`，在处理期间**开启与提交事务** |
| `job-repository` | `job-repository` | `repository` | `JobRepository`，在处理期间**周期性存储 `StepExecution` 与 `ExecutionContext`**（**就在提交之前**） |
| `commit-interval` | `commit-interval` | `chunk` | **事务提交前要处理的 item 数量** |

> [!note] 位置与默认值
> - `job-repository`（XML）/`repository`（Java）**默认为 `jobRepository`**；
> - `transaction-manager`（XML）/`transactionManager`（Java）**默认为 `transactionManager`**；
> - **`ItemProcessor` 是可选的** —— 因为 item 可以**直接从 reader 传给 writer**。
> - **XML 中的位置**：对于**内联 `<step/>`**（定义在 `<job/>` 内），`job-repository` 是 **`<job/>` 元素上的属性**；对于**独立 step**，它被定义为 **`<tasklet/>` 的属性**。

#### 5.1.2 Inheriting from a Parent Step（p66）

- 如果**一组 `Step` 共享相似的配置**，定义一个 **"parent" Step** 会很有帮助，具体 Step 可从中继承属性。
- 类似 Java 类继承：**"child" Step 把自己的元素与属性和父级的组合起来**，并且**子级会覆盖父级 Step 的任何内容**。

**示例**：`concreteStep1` 继承自 `parentStep`。它被实例化时带有 `itemReader`、`itemProcessor`、`itemWriter`、`startLimit=5`、`allowStartIfComplete=true`；并且 **`commitInterval` 是 5**（因为被 `concreteStep1` 覆盖）：

```xml
<step id="parentStep">
    <tasklet allow-start-if-complete="true">
        <chunk reader="itemReader" writer="itemWriter" commit-interval="10"/>
    </tasklet>
</step>

<step id="concreteStep1" parent="parentStep">
    <tasklet start-limit="5">
        <chunk processor="itemProcessor" commit-interval="5"/>
    </tasklet>
</step>
```

> [!warning] 两个必须保留 `id` 的原因（原文强调）
> **`step` 元素上的 `id` 属性仍然是必需的**，原因有二：
> 1. **`id` 在持久化 `StepExecution` 时被用作 step name**。如果**同一个独立 step 在 job 中被多个 step 引用，就会发生错误**。
> 2. **在创建 job flows 时**（本章后面描述），**`next` 属性应引用「流中的 step」，而不是那个独立 step**。

##### Abstract Step（p66）

- **有时可能需要定义一个「不是完整 Step 配置」的父 Step**。
- 例如：如果 **reader、writer 和 tasklet 属性被省略**，那么**初始化会失败**。
- **如果必须定义一个缺少其中一个或多个属性的父级，应使用 `abstract` 属性**。
- **一个 abstract Step 只会被扩展，永远不会被实例化。**

```xml
<step id="abstractParentStep" abstract="true">
    <tasklet>
        <chunk commit-interval="10"/>
    </tasklet>
</step>

<step id="concreteStep2" parent="abstractParentStep">
    <tasklet>
        <chunk reader="itemReader" writer="itemWriter"/>
    </tasklet>
</step>
```

> [!note] 效果
> `abstractParentStep` 如果**没有声明为 abstract 就不会被实例化**（因为缺少 reader/writer 会初始化失败）；`concreteStep2` 因此拥有 `itemReader`、`itemWriter` 和 `commit-interval=10`。

##### Merging Lists（p67）

- `Step` 上**一些可配置元素是列表**，例如 **`<listeners/>`** 元素。
- **如果父与子 Step 都声明了 `<listeners/>` 元素，子的列表会覆盖父的列表。**
- **为允许子级向父级定义的列表添加额外 listener，每个列表元素都有一个 `merge` 属性。**
- **如果元素指定了 `merge="true"`，那么子的列表会与父的组合，而不是覆盖它。**

```xml
<step id="listenersParentStep" abstract="true">
    <listeners>
        <listener ref="listenerOne"/>
    <listeners>
</step>

<step id="concreteStep3" parent="listenersParentStep">
    <tasklet>
        <chunk reader="itemReader" writer="itemWriter" commit-interval="5"/>
    </tasklet>
    <listeners merge="true">
        <listener ref="listenerTwo"/>
    <listeners>
</step>
```

> [!note] 结果
> `concreteStep3` 创建时**带有两个 listener：`listenerOne` 与 `listenerTwo`**。

#### 5.1.3 The Commit Interval（p67）

- 如前所述，**一个 step 读入并写出 items，并使用所提供的 `PlatformTransactionManager` 周期性地提交**。
- **`commit-interval` 为 1 时，它在写出每一个单独 item 之后提交。**
  > [!warning] 为什么不好
  > **这在许多情况下都不理想，因为开启和提交一个事务是昂贵的（expensive）。**
- **理想情况下，最好在每个事务中处理尽可能多的 items** —— 这**完全取决于被处理的数据类型以及 step 所交互的资源**。

**XML**：

```xml
<job id="sampleJob">
    <step id="step1">
        <tasklet>
            <chunk reader="itemReader" writer="itemWriter" commit-interval="10"/>
        </tasklet>
    </step>
</job>
```

**Java**：

```java
@Bean
public Job sampleJob(JobRepository jobRepository) {
    return new JobBuilder("sampleJob", jobRepository)
                     .start(step1())
                     .build();
}

@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .build();
}
```

> [!note] 执行过程拆解（原文描述）
> 上例中**每个事务处理 10 个 items**：
> 1. **处理开始时，开启一个事务**；
> 2. **每次在 `ItemReader` 上调用 `read` 时，计数器递增**；
> 3. **当计数器达到 10 时，聚合的 items 列表被传给 `ItemWriter`，然后事务提交。**

#### 5.1.4 Configuring a Step for Restart（p68）

> [!note] 背景
> 在 "Configuring and Running a Job" 一节中讨论了重启 Job。**重启对 steps 有诸多影响，因此可能需要一些特定的配置。**

##### Setting a Start Limit（p68）

- **有许多场景你可能想控制一个 `Step` 可以被启动的次数。**
- **例子**：可能需要配置某个特定 Step **只运行一次**，因为它**会使某个资源失效，而该资源必须被手工修复后才能再次运行**。
- **这可在 step 级别配置**，因为**不同的 step 可能有不同的需求**。
- **一个只能执行一次的 Step 与一个可以无限次运行的 Step 可以存在于同一个 Job 中。**

**XML**：

```xml
<step id="step1">
    <tasklet start-limit="1">
        <chunk reader="itemReader" writer="itemWriter" commit-interval="10"/>
    </tasklet>
</step>
```

**Java**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .startLimit(1)
                .build();
}
```

> [!note] 关键数值
> - 上例中的 step **只能运行一次**。**再次尝试运行它会抛出 `StartLimitExceededException`。**
> - **`start-limit` 的默认值是 `Integer.MAX_VALUE`。**

##### Restarting a Completed Step（p69）

- **在可重启作业的情况下**，可能有**一个或多个 step 应该总是被运行**，**无论它们第一次是否成功**。
- **例子**：一个**校验 step**，或一个**在处理前清理资源的 Step**。
- **默认行为**：在重启作业的**正常处理过程中**，**任何状态为 `COMPLETED`（意味着已成功完成）的 step 都会被跳过**。
- **把 `allow-start-if-complete` 设为 `true` 会覆盖这一点，使该 step 总是运行。**

**XML**：

```xml
<step id="step1">
    <tasklet allow-start-if-complete="true">
        <chunk reader="itemReader" writer="itemWriter" commit-interval="10"/>
    </tasklet>
</step>
```

**Java**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .allowStartIfComplete(true)
                .build();
}
```

##### Step Restart Configuration Example（p70）

**XML 完整示例**：

```xml
<job id="footballJob" restartable="true">
    <step id="playerload" next="gameLoad">
        <tasklet>
            <chunk reader="playerFileItemReader" writer="playerWriter"
                   commit-interval="10" />
        </tasklet>
    </step>
    <step id="gameLoad" next="playerSummarization">
        <!-- 每次都要跑：可能目录里又新增了文件 -->
        <tasklet allow-start-if-complete="true">
            <chunk reader="gameFileItemReader" writer="gameWriter"
                   commit-interval="10"/>
        </tasklet>
    </step>
    <step id="playerSummarization">
        <!-- 最多启动 2 次 -->
        <tasklet start-limit="2">
            <chunk reader="playerSummarizationSource" writer="summaryWriter"
                   commit-interval="10"/>
        </tasklet>
    </step>
</job>
```

**Java 完整示例**：

```java
@Bean
public Job footballJob(JobRepository jobRepository) {
    return new JobBuilder("footballJob", jobRepository)
                .start(playerLoad())
                .next(gameLoad())
                .next(playerSummarization())
                .build();
}

@Bean
public Step playerLoad(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("playerLoad", jobRepository)
            .<String, String>chunk(10, transactionManager)
            .reader(playerFileItemReader())
            .writer(playerWriter())
            .build();
}

@Bean
public Step gameLoad(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("gameLoad", jobRepository)
            .allowStartIfComplete(true)          // 总是运行
            .<String, String>chunk(10, transactionManager)
            .reader(gameFileItemReader())
            .writer(gameWriter())
            .build();
}

@Bean
public Step playerSummarization(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("playerSummarization", jobRepository)
            .startLimit(2)                       // 最多 2 次
            .<String, String>chunk(10, transactionManager)
            .reader(playerSummarizationSource())
            .writer(summaryWriter())
            .build();
}
```

**业务背景（原文描述）**：该 job 加载足球比赛信息并做汇总，含三个 step：`playerLoad`、`gameLoad`、`playerSummarization`。

| Step | 作用 | 配置 | 理由 |
|---|---|---|---|
| `playerLoad` | 从平面文件加载球员信息 | **无额外配置** | 假定 `playerLoad` 加载的文件**只需加载一次**；可以启动任意次，但**完成时会被跳过** |
| `gameLoad` | 同上，加载比赛 | `allow-start-if-complete=true` | 可以加载**特定目录中找到的任何比赛**，并在成功入库后**删除它们**；因此需要**每次都运行**，以防上次运行后**又新增了文件** |
| `playerSummarization` | 基于已提供的比赛汇总每位球员的统计数据 | `start-limit=2` | 这是 job 中**最重要的** step；如果持续失败，**会向控制作业执行的操作员返回一个新的 exit code**，并且在**人工干预发生之前不能再次启动** |

> [!note] 假设补充
> 假定 **games 被加载进入的数据库表上有一个 process indicator（处理指示器）**，以确保**新的比赛能被汇总 step 正确找到**。

**三次运行的推演（原文 Table/列表，必看）**：

**Run 1：**
1. `playerLoad` 运行并成功完成，向 `PLAYERS` 表**添加 400 名球员**。
2. `gameLoad` 运行并处理 **11 个文件**的比赛数据，把内容加载到 `GAMES` 表。
3. `playerSummarization` 开始处理，并**在 5 分钟后失败**。

**Run 2：**
1. `playerLoad` **不运行** —— 因为它**已成功完成**，且 `allow-start-if-complete` 为 **`false`（默认值）**。
2. `gameLoad` **再次运行**并处理**另外 2 个文件**，把内容也加载到 `GAMES` 表（**带有 process indicator 表明它们尚未被处理**）。
3. `playerSummarization` 开始处理**所有剩余的比赛数据**（**使用 process indicator 过滤**），并**在 30 分钟后再次失败**。

**Run 3：**
1. `playerLoad` **不运行**（同上）。
2. `gameLoad` **再次运行**并处理**另外 2 个文件**（同样带 process indicator）。
3. **`playerSummarization` 不会被启动，且 job 立即被终止（killed）** —— 因为**这是 `playerSummarization` 的第三次执行，而它的 limit 仅为 2**。
   → **要么提高该 limit，要么必须把该 Job 作为新的 `JobInstance` 来执行。**

> [!tip] 原文 NOTE
> *"This job provides an example for this document and is not the same as the footballJob found in the samples project."*
> —— 本文中的 `footballJob` 只是文档示例，**与 samples 项目中的 `footballJob` 不是同一个**。

#### 5.1.5 Configuring Skip Logic（p72）

> [!abstract] 何时该跳过
> **有许多场景：处理过程中遇到的错误不应导致 `Step` 失败，而应被跳过。**
> **这通常必须由「理解数据本身及其含义的人」来做出决定。**
>
> | 数据 | 是否可跳过 | 理由 |
> |---|---|---|
> | **金融数据** | **可能不可跳过** | 因为它导致**资金转移**，需要**完全准确** |
> | **加载 vendor 列表** | **可能允许跳过** | 如果某个 vendor 因**格式错误或缺少必要信息**而未被加载，**大概不会有问题** |

> [!note] 配套实践
> **通常这些坏记录也会被记录下来（logged）** —— 这在后面讨论监听器时涵盖。

**XML 示例（skip limit）**：

```xml
<step id="step1">
   <tasklet>
     <chunk reader="flatFileItemReader" writer="itemWriter"
            commit-interval="10" skip-limit="10">
        <skippable-exception-classes>
           <include class="org.springframework.batch.item.file.FlatFileParseException"/>
        </skippable-exception-classes>
     </chunk>
   </tasklet>
</step>
```

**Java 示例（skip limit）**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(flatFileItemReader())
                .writer(itemWriter())
                .faultTolerant()                       // 开启容错（skip/retry 必须）
                .skipLimit(10)
                .skip(FlatFileParseException.class)
                .build();
}
```

> [!note] 机制说明（原文逐条）
> - 上例中使用 `FlatFileItemReader`。**如果在任何时刻抛出 `FlatFileParseException`，该 item 被跳过，并计入总数 10 的 skip limit。**
> - **被声明的异常（及其子类）可能在 chunk 处理的任何阶段被抛出（read、process 或 write）。**
> - **在 step execution 内部，对 read、process 和 write 上的跳过分别计数**，但**该 limit 适用于所有跳过（applies across all skips）**。
> - **一旦达到 skip limit，下一个被发现的异常会导致 step 失败。**
>   > [!warning] 精确语义（易错）
>   > **换句话说，第十一次跳过触发异常，而不是第十次。**

> [!question] 上例的问题是什么？
> **任何除 `FlatFileParseException` 之外的其它异常都会导致 Job 失败。**
> 某些场景下这可能是**正确**的行为；但另一些场景下，**识别「哪些异常应该导致失败」并跳过其它一切**会更容易。

**XML 示例（exclude 特定异常）**：

```xml
<step id="step1">
   <tasklet>
       <chunk reader="flatFileItemReader" writer="itemWriter"
              commit-interval="10" skip-limit="10">
           <skippable-exception-classes>
               <include class="java.lang.Exception"/>
               <exclude class="java.io.FileNotFoundException"/>
           </skippable-exception-classes>
       </chunk>
   </tasklet>
</step>
```

**Java 示例（exclude 特定异常）**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(flatFileItemReader())
                .writer(itemWriter())
                .faultTolerant()
                .skipLimit(10)
                .skip(Exception.class)                   // include：所有 Exception
                .noSkip(FileNotFoundException.class)     // exclude：FileNotFoundException 除外
                .build();
}
```

> [!note] 语义
> 通过把 `java.lang.Exception` 标识为可跳过异常类，配置表明**所有 `Exception` 都是可跳过的**。
> 然而，通过 **"excluding" `java.io.FileNotFoundException`**，配置**把可跳过异常类的列表细化为：除 `FileNotFoundException` 之外的所有 `Exception`**。
> **任何被 exclude 的异常类在遇到时都是致命的（fatal）**（即**它们不会被跳过**）。

> [!warning] 三条判定规则（高频考点）
> 1. **对于遇到的任何异常，其「可跳过性」由类层次结构中「最近的超类（nearest superclass）」决定。**
> 2. **任何未被分类的异常都被视为 'fatal'。**
> 3. **指定 include 与 exclude 的顺序无关紧要**（无论是用 XML 标签，还是 `skip` 与 `noSkip` 方法调用）。

#### 5.1.6 Configuring Retry Logic（p75）

> [!note] 动机：并非所有异常都是确定性的（deterministic）
> - **多数情况下**，你希望异常**要么导致跳过、要么导致 Step 失败**。
> - 但**并非所有异常都是确定性的**：
>   - 如果读取时遇到 **`FlatFileParseException`**，它**总是会为那条记录抛出** —— **重置 `ItemReader` 也无济于事**。
>   - 但对于其它异常，例如 **`DeadlockLoserDataAccessException`**（表明**当前进程试图更新一条被另一个进程持有锁的记录**），**等待并重试可能会成功**。

**XML**：

```xml
<step id="step1">
   <tasklet>
     <chunk reader="itemReader" writer="itemWriter"
            commit-interval="2" retry-limit="3">
        <retryable-exception-classes>
           <include class="org.springframework.dao.DeadlockLoserDataAccessException"/>
        </retryable-exception-classes>
     </chunk>
   </tasklet>
</step>
```

**Java**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(2, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .faultTolerant()
                .retryLimit(3)
                .retry(DeadlockLoserDataAccessException.class)
                .build();
}
```

> [!note] 配置要素
> **Step 允许为「单个 item 可以被重试的次数」设置一个 limit，以及一个「可重试（retryable）」异常的列表。**
> 关于 retry 如何工作的更多细节见第 10 章 "retry"。

> [!warning] retry 与 skip 的关系
> **retry 先于 skip 生效**：对可重试异常，框架会先重试到 `retry-limit`；**重试耗尽后**若该异常也在 skip 列表中，才按 skip 处理。

#### 5.1.7 Controlling Rollback（p75）

**默认行为**：

| 来源 | 默认是否回滚 |
|---|---|
| **从 `ItemWriter` 抛出的任何异常** | **会**导致 Step 控制的事务**回滚**（**无论 retry 或 skip 如何配置**） |
| 从 **`ItemReader`** 抛出的异常（**如果按前面所述配置了 skip**） | **不会**导致回滚 |

> [!note] 为什么要能关闭回滚
> **有许多场景：从 `ItemWriter` 抛出的异常不应导致回滚**，因为**没有发生任何使事务失效的动作**。
> 为此，**可以为 Step 配置一个「不应导致回滚」的异常列表**。

**XML**：

```xml
<step id="step1">
   <tasklet>
     <chunk reader="itemReader" writer="itemWriter" commit-interval="2"/>
     <no-rollback-exception-classes>
        <include class="org.springframework.batch.item.validator.ValidationException"/>
     </no-rollback-exception-classes>
   </tasklet>
</step>
```

**Java**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(2, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .faultTolerant()
                .noRollback(ValidationException.class)
                .build();
}
```

##### Transactional Readers（p76）

> [!note] `ItemReader` 的基本契约：**它是 forward-only（只能向前）的**。
> **Step 会缓冲（buffers）reader 的输入**，这样**在发生回滚的情况下，items 不需要从 reader 重新读取**。

**但有某些场景**：**reader 建立在事务性资源之上**，例如 **JMS 队列**。
> 在这种情况下，**由于队列与被回滚的事务绑定，已从队列中取出的消息会被放回去**。

> [!warning] 因此的对策
> 为此，**可以把 step 配置为不缓冲 items**。

**XML**：

```xml
<step id="step1">
   <tasklet>
       <chunk reader="itemReader" writer="itemWriter" commit-interval="2"
              is-reader-transactional-queue="true"/>
   </tasklet>
</step>
```

**Java**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(2, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .readerIsTransactionalQueue()      // 不缓冲
                .build();
}
```

#### 5.1.8 Transaction Attributes（p77）

- **可以使用 transaction attributes 来控制 isolation（隔离级别）、propagation（传播行为）与 timeout（超时）设置。**
- 更多设置事务属性的信息见 **Spring core 文档**。

**XML**：

```xml
<step id="step1">
   <tasklet>
       <chunk reader="itemReader" writer="itemWriter" commit-interval="2"/>
       <transaction-attributes isolation="DEFAULT"
                               propagation="REQUIRED"
                               timeout="30"/>
   </tasklet>
</step>
```

**Java**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    DefaultTransactionAttribute attribute = new DefaultTransactionAttribute();
    attribute.setPropagationBehavior(Propagation.REQUIRED.value());
    attribute.setIsolationLevel(Isolation.DEFAULT.value());
    attribute.setTimeout(30);                       // 单位：秒
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(2, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .transactionAttribute(attribute)
                .build();
}
```

#### 5.1.9 Registering ItemStream with a Step（p78）

> [!note] 为什么必须注册
> **step 必须在其生命周期的必要时刻处理 `ItemStream` 回调。**
> **如果一个 step 失败并且可能需要被重启，这一点是至关重要的（vital）** —— 因为 **`ItemStream` 接口正是 step 获取「多次执行之间的持久化状态信息」的地方**。

**自动注册规则**：

| 组件 | 是否自动注册 |
|---|---|
| **`ItemReader`、`ItemProcessor` 或 `ItemWriter` 自身实现了 `ItemStream` 接口** | **自动注册** |
| **任何其它 stream** | **必须单独注册** |

> [!warning] 高频坑：间接依赖不会自动注册
> **"任何其它 stream 需要单独注册" 这种情况常常发生在「间接依赖（indirect dependencies），例如 delegates，被注入到 reader 和 writer 中」时。**
> → 可以通过 **`stream` 元素**在 step 上注册一个 stream。

**XML 示例**：

```xml
<step id="step1">
   <tasklet>
       <chunk reader="itemReader" writer="compositeWriter" commit-interval="2">
           <streams>
               <stream ref="fileItemWriter1"/>
               <stream ref="fileItemWriter2"/>
           </streams>
       </chunk>
   </tasklet>
</step>

<beans:bean id="compositeWriter"
           class="org.springframework.batch.item.support.CompositeItemWriter">
   <beans:property name="delegates">
       <beans:list>
           <beans:ref bean="fileItemWriter1" />
           <beans:ref bean="fileItemWriter2" />
       </beans:list>
   </beans:property>
</beans:bean>
```

**Java 示例**：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(2, transactionManager)
                .reader(itemReader())
                .writer(compositeItemWriter())
                .stream(fileItemWriter1())      // 显式注册 delegate stream
                .stream(fileItemWriter2())
                .build();
}

/**
 * In Spring Batch 4, the CompositeItemWriter implements ItemStream so this isn't
 * necessary, but used for an example.
 */
@Bean
public CompositeItemWriter compositeItemWriter() {
    List<ItemWriter> writers = new ArrayList<>(2);
    writers.add(fileItemWriter1());
    writers.add(fileItemWriter2());
    CompositeItemWriter itemWriter = new CompositeItemWriter();
    itemWriter.setDelegates(writers);
    return itemWriter;
}
```

> [!warning] 上例要点（原文明确）
> 上例中 **`CompositeItemWriter` 不是 `ItemStream`，但它的两个 delegate 都是**。
> 因此，**两个 delegate writer 都必须被显式注册为 stream，框架才能正确处理它们。**
> **`ItemReader` 不需要被显式注册为 stream，因为它是 Step 的直接属性（direct property）。**
> **结果**：该 step 现在是**可重启的**，并且**在失败事件中 reader 与 writer 的状态被正确持久化**。

#### 5.1.10 Intercepting Step Execution（p80）

> [!note] 动机
> 就像 `Job` 一样，**在 `Step` 执行期间有许多事件，用户可能需要执行某些功能**。
> **例子**：要写出一个**需要 footer 的平面文件**，`ItemWriter` 需要**在 Step 完成时被通知**，以便写出 footer。
> → 这可以通过**众多 Step 作用域的监听器之一**来完成。

**注册方式**：可以通过 **`listeners` 元素**把**任何实现了 `StepListener` 的扩展之一的类**（**但不能是 `StepListener` 接口本身，因为它是空的**）应用到一个 step。

> [!note] 声明层级建议（原文）
> **`listeners` 元素在 step、tasklet 或 chunk 声明内都是合法的。**
> **建议在「其功能所适用的层级」声明监听器**；或者，**如果它是多功能的（multi-featured，例如同时是 `StepExecutionListener` 和 `ItemReadListener`），则在「它所适用的最细粒度层级」声明。**

**chunk 级别声明监听器**

XML：

```xml
<step id="step1">
   <tasklet>
       <chunk reader="reader" writer="writer" commit-interval="10"/>
       <listeners>
           <listener ref="chunkListener"/>
       </listeners>
   </tasklet>
</step>
```

Java：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(reader())
                .writer(writer())
                .listener(chunkListener())
                .build();
}
```

> [!note] 自动注册的另一条规则
> **如果 `ItemReader`、`ItemWriter` 或 `ItemProcessor` 自身实现了 `StepListener` 接口之一**，那么**在使用 namespace `<step>` 元素或 `*StepFactoryBean` factories 时，它会被自动注册到 Step 上**。
> **这仅适用于「直接注入到 Step 的组件」** —— **如果监听器嵌套在另一个组件中，需要显式注册它**（如 5.1.9 所述）。

**注解方式**：

> [!note] 除 `StepListener` 接口外，**还提供了注解来解决同样的关注点**。
> **普通 Java 对象（POJO）可以带有这些注解的方法，这些方法随后被转换为相应的 `StepListener` 类型。**
> **给 chunk 组件的自定义实现（如 `ItemReader`、`ItemWriter` 或 `Tasklet`）加注解也很常见。**
> 这些注解**由 `<listener/>` 元素的 XML 解析器分析**，并且**也会在 builders 的 listener 方法中注册**。
> → 所以**只需使用 XML namespace 或 builders 把监听器注册到 step 上即可**。

##### StepExecutionListener（p81）

**`StepExecutionListener` 表示 Step 执行最通用的监听器。** 它允许**在一个 Step 启动之前和结束之后收到通知**（**无论它是正常结束还是失败**）。

```java
public interface StepExecutionListener extends StepListener {
    void beforeStep(StepExecution stepExecution);
    ExitStatus afterStep(StepExecution stepExecution);
}
```

> [!note] 关键设计
> **`afterStep` 的返回类型是 `ExitStatus`** —— 目的是**给监听器一个机会去修改「Step 完成时返回的 exit code」**。

对应注解：`@BeforeStep`、`@AfterStep`

##### ChunkListener（p82）

> [!note] chunk 的定义（必背）
> **一个 "chunk" 被定义为「在一个事务作用域内被处理的 items」。**
> **在每个 commit interval 处提交一个事务，就是提交一个 chunk。**

```java
public interface ChunkListener extends StepListener {
    void beforeChunk(ChunkContext context);
    void afterChunk(ChunkContext context);
    void afterChunkError(ChunkContext context);
}
```

| 方法 | 调用时机 |
|---|---|
| `beforeChunk` | **在事务已启动之后、但在 `ItemReader` 上开始读取之前**被调用 |
| `afterChunk` | **在 chunk 已被提交之后**被调用（**如果发生回滚，则根本不会被调用**） |
| `afterChunkError` | chunk 出错时 |

对应注解：`@BeforeChunk`、`@AfterChunk`、`@AfterChunkError`

> [!note] 适用范围
> **即使没有 chunk 声明，也可以应用 `ChunkListener`。**
> **`TaskletStep` 负责调用 `ChunkListener`**，因此**它也适用于非 item-oriented 的 tasklet**（在 tasklet 之前和之后被调用）。

##### ItemReadListener（p83）

> [!note] 典型用途
> 前面讨论 skip 逻辑时提到，**记录（log）被跳过的记录以便后续处理可能是有益的**。
> **在读错误的情况下，这可以通过 `ItemReadListener` 来完成。**

```java
public interface ItemReadListener<T> extends StepListener {
    void beforeRead();
    void afterRead(T item);
    void onReadError(Exception ex);
}
```

| 方法 | 调用时机 |
|---|---|
| `beforeRead` | 在 **`ItemReader` 上每次调用 `read` 之前** |
| `afterRead` | 在**每次成功的 `read` 调用之后**，并**传入被读到的 item** |
| `onReadError` | **读取时出错**时；**提供遇到的异常以便记录日志** |

对应注解：`@BeforeRead`、`@AfterRead`、`@OnReadError`

##### ItemProcessListener（p83）

```java
public interface ItemProcessListener<T, S> extends StepListener {
    void beforeProcess(T item);
    void afterProcess(T item, S result);
    void onProcessError(T item, Exception e);
}
```

| 方法 | 调用时机 |
|---|---|
| `beforeProcess` | 在 **`ItemProcessor` 上调用 `process` 之前**，并**拿到待处理的 item** |
| `afterProcess` | 在 **item 已被成功处理之后** |
| `onProcessError` | **处理时出错**；**提供遇到的异常和试图处理的 item**，以便记录 |

对应注解：`@BeforeProcess`、`@AfterProcess`、`@OnProcessError`

##### ItemWriteListener（p84）

```java
public interface ItemWriteListener<S> extends StepListener {
    void beforeWrite(List<? extends S> items);
    void afterWrite(List<? extends S> items);
    void onWriteError(Exception exception, List<? extends S> items);
}
```

| 方法 | 调用时机 |
|---|---|
| `beforeWrite` | 在 **`ItemWriter` 上调用 `write` 之前**，并**拿到被写出的 items 列表** |
| `afterWrite` | 在 **item 已被成功写出之后** |
| `onWriteError` | **写出时出错**；**提供遇到的异常和试图被写出的 item**，以便记录 |

对应注解：`@BeforeWrite`、`@AfterWrite`、`@OnWriteError`

##### SkipListener（p84）

> [!note] 为什么需要单独的接口
> `ItemReadListener`、`ItemProcessListener` 和 `ItemWriteListener` **都提供了「错误通知」机制，但没有一个会告诉你「一条记录实际上已被跳过」**。
> **例如 `onWriteError`，即使一个 item 被重试并成功了，它也会被调用。**
> 为此，**有一个单独的接口用于跟踪被跳过的 items**。

```java
public interface SkipListener<T,S> extends StepListener {
    void onSkipInRead(Throwable t);
    void onSkipInProcess(T item, Throwable t);
    void onSkipInWrite(S item, Throwable t);
}
```

| 方法 | 说明 |
|---|---|
| `onSkipInRead` | **每当一个 item 在读取时被跳过时**调用。<br>**应当注意：回滚（rollbacks）可能导致同一个 item 被注册为「已跳过」多于一次** |
| `onSkipInWrite` | 当**一个 item 在写出时被跳过**时调用。**因为该 item 已被成功读取（且未被跳过），所以还会把该 item 本身作为参数提供** |
| `onSkipInProcess` | 处理阶段被跳过 |

对应注解：`@OnSkipInRead`、`@OnSkipInWrite`、`@OnSkipInProcess`

##### SkipListeners and Transactions（p85）

> [!note] 最常见的 `SkipListener` 用例
> **把一个被跳过的 item 记录下来**，以便**另一个批处理过程、甚至人工过程**可以用来**评估并修复导致跳过的问题**。

> [!warning] Spring Batch 的两项保证（高频考点）
> 因为**在许多情况下原始事务可能会被回滚**，Spring Batch 做出**两项保证**：
> 1. **适当的 skip 方法（取决于错误发生在何时）对每个 item 只被调用一次。**
> 2. **`SkipListener` 总是在「事务即将提交之前」被调用。** —— 这是为了**确保监听器调用的任何事务性资源不会被 `ItemWriter` 内部的失败回滚掉**。

##### 监听器执行顺序总表（综合 5.1.10 与 4.1.2）

> [!note] 一次 chunk-oriented step 的完整监听器调用顺序（整理自原文各接口定义）

| 阶段 | 调用 | 接口 |
|---|---|---|
| Job 开始 | `beforeJob` | `JobExecutionListener` |
| Step 开始 | `beforeStep` | `StepExecutionListener` |
| 每个 chunk：事务开启后、读取前 | `beforeChunk` | `ChunkListener` |
| 每次读之前 | `beforeRead` | `ItemReadListener` |
| 读成功 | `afterRead(item)` | `ItemReadListener` |
| 读失败 | `onReadError(ex)` → 若被跳过则 `onSkipInRead(t)` | `ItemReadListener` / `SkipListener` |
| 每次处理前 | `beforeProcess(item)` | `ItemProcessListener` |
| 处理成功 | `afterProcess(item, result)` | `ItemProcessListener` |
| 处理失败 | `onProcessError(item, e)` → `onSkipInProcess(item, t)` | `ItemProcessListener` / `SkipListener` |
| 写出前 | `beforeWrite(items)` | `ItemWriteListener` |
| 写出成功 | `afterWrite(items)` | `ItemWriteListener` |
| 写出失败 | `onWriteError(ex, items)` → `onSkipInWrite(item, t)` | `ItemWriteListener` / `SkipListener` |
| chunk 提交前 | skip 回调（保证只调用一次、且在提交前） | `SkipListener` |
| chunk 提交后 | `afterChunk` | `ChunkListener` |
| chunk 出错 | `afterChunkError` | `ChunkListener` |
| Step 结束 | `afterStep`（**可返回 `ExitStatus` 覆盖 exit code**） | `StepExecutionListener` |
| Job 结束（**无论成败**） | `afterJob` | `JobExecutionListener` |

> [!warning] 两个反直觉点
> 1. **`afterChunk` 在回滚时根本不会被调用**（而 `afterStep`/`afterJob` **无论成败都会**被调用）。
> 2. **`onWriteError` 会被调用，即使该 item 随后重试成功了** —— 所以「是否真的被跳过」要看 `SkipListener`，不能看 `onWriteError`。

### 5.2 TaskletStep（p85）

> [!note] 为什么需要 TaskletStep
> **Chunk-oriented processing 并不是在 `Step` 中处理的唯一方式。**
> **如果一个 Step 必须由一个「存储过程调用」组成呢？** 可以把该调用实现为一个 `ItemReader` 并在过程结束后返回 `null`。
> **但这样做有点不自然（a bit unnatural）** —— 因为**还需要一个 no-op 的 `ItemWriter`**。
> → **Spring Batch 为此场景提供了 `TaskletStep`。**

**`Tasklet` 接口机制**：

- **`Tasklet` 接口只有一个方法 `execute`**，它被 **`TaskletStep` 反复调用**，直到它**要么返回 `RepeatStatus.FINISHED`，要么抛出异常以表示失败**。
- **每次对 `Tasklet` 的调用都被包裹在一个事务中。**
- **Tasklet 实现者可以调用存储过程、脚本或 SQL update 语句。**

**创建方式**：与该 step 关联的 bean（**使用 namespace 时通过 `ref` 属性；使用 Java 配置时传给 `tasklet` 方法**）**应当实现 `Tasklet` 接口**。

XML：

```xml
<step id="step1">
   <tasklet ref="myTasklet"/>
</step>
```

Java：

```java
@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .tasklet(myTasklet(), transactionManager)
                .build();
}
```

> [!note] 原文 NOTE
> **如果它实现了 `StepListener` 接口，`TaskletStep` 会自动把该 tasklet 注册为 `StepListener`。**

#### 5.2.1 TaskletAdapter（p86）

- 与 `ItemReader` 和 `ItemWriter` 接口的其它 adapter 一样，**`Tasklet` 接口包含一个允许「把自身适配到任何已存在的类」的实现：`TaskletAdapter`**。
- **可能有用的例子**：**一个已有的 DAO，用于更新一组记录上的某个 flag**。可以用 `TaskletAdapter` 来调用这个类，**而不必为 `Tasklet` 接口写一个 adapter**。

**XML**（注意：示例用的实现类是 `MethodInvokingTaskletAdapter`）：

```xml
<bean id="myTasklet" class="o.s.b.core.step.tasklet.MethodInvokingTaskletAdapter">
    <property name="targetObject">
        <bean class="org.mycompany.FooDao"/>
    </property>
    <property name="targetMethod" value="updateFoo" />
</bean>
```

**Java**：

```java
@Bean
public MethodInvokingTaskletAdapter myTasklet() {
    MethodInvokingTaskletAdapter adapter = new MethodInvokingTaskletAdapter();
    adapter.setTargetObject(fooDao());
    adapter.setTargetMethod("updateFoo");
    return adapter;
}
```

> [!note] 命名说明
> 小节标题是 `TaskletAdapter`，但示例中使用的是 **`MethodInvokingTaskletAdapter`**（通过反射调用 `targetObject.targetMethod()`）。此处如实呈现原文。

#### 5.2.2 Example Tasklet Implementation（p87）

> [!note] 典型场景
> **许多批处理作业包含的 step 必须「在主处理开始之前」完成**（以**设置各种资源**），或**「在处理完成之后」完成**（以**清理那些资源**）。
> **对于一个大量处理文件的 job**，常常需要**在某些文件被成功上传到另一个位置之后，在本地删除它们**。

**示例（取自 Spring Batch samples 项目）：删除给定目录下所有文件的 Tasklet**

```java
public class FileDeletingTasklet implements Tasklet, InitializingBean {

    private Resource directory;

    public RepeatStatus execute(StepContribution contribution,
                                ChunkContext chunkContext) throws Exception {
        File dir = directory.getFile();
        Assert.state(dir.isDirectory());          // 必须是目录
        File[] files = dir.listFiles();
        for (int i = 0; i < files.length; i++) {
            boolean deleted = files[i].delete();
            if (!deleted) {
                // 删除失败 -> 抛运行时异常使 step 失败
                throw new UnexpectedJobExecutionException("Could not delete file " +
                                                          files[i].getPath());
            }
        }
        return RepeatStatus.FINISHED;             // 返回 FINISHED 表示结束
    }

    public void setDirectoryResource(Resource directory) {
        this.directory = directory;
    }

    public void afterPropertiesSet() throws Exception {
        Assert.state(directory != null, "directory must be set");
    }
}
```

> [!note] 关键说明
> 上述 tasklet 实现**删除给定目录内的所有文件**。
> **应当注意：`execute` 方法只被调用一次。** 剩下的就是**从 step 中引用该 tasklet**。

**XML 引用**：

```xml
<job id="taskletJob">
   <step id="deleteFilesInDir">
      <tasklet ref="fileDeletingTasklet"/>
   </step>
</job>

<beans:bean id="fileDeletingTasklet"
           class="org.springframework.batch.sample.tasklet.FileDeletingTasklet">
   <beans:property name="directoryResource">
       <beans:bean id="directory"
                   class="org.springframework.core.io.FileSystemResource">
           <beans:constructor-arg value="target/test-outputs/test-dir" />
       </beans:bean>
   </beans:property>
</beans:bean>
```

**Java 引用**：

```java
@Bean
public Job taskletJob(JobRepository jobRepository) {
    return new JobBuilder("taskletJob", jobRepository)
                .start(deleteFilesInDir())
                .build();
}

@Bean
public Step deleteFilesInDir(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("deleteFilesInDir", jobRepository)
                .tasklet(fileDeletingTasklet(), transactionManager)
                .build();
}

@Bean
public FileDeletingTasklet fileDeletingTasklet() {
    FileDeletingTasklet tasklet = new FileDeletingTasklet();
    tasklet.setDirectoryResource(new FileSystemResource("target/test-outputs/test-dir"));
    return tasklet;
}
```

### 5.3 Controlling Step Flow（p89）

> [!abstract] 为什么需要 flow 控制
> **有了「在一个所属 job 内把 steps 分组」的能力，就需要能够控制 job 如何从一个 step "flows" 到另一个 step。**
> **一个 `Step` 的失败并不一定意味着 `Job` 应该失败。** 此外，**可能存在不止一种 "success"** 来决定**接下来应该执行哪个 Step**。
> **取决于一组 Steps 如何配置，某些 step 甚至可能根本不会被处理。**

#### 5.3.1 Sequential Flow（p89）

> [!info] 建议复习原书图表：第 89 页 - Figure 16. Sequential Flow
> 展示 `stepA → stepB → stepC` 的线性流；
> **核心结论：顺序流中「任一 step 失败即整个 Job 失败」，没有分支与容错空间。**

**最简单的流场景：所有 steps 顺序执行的 job**，可通过在 step 上使用 **`next`** 实现。

XML：

```xml
<job id="job">
   <step id="stepA" parent="s1" next="stepB" />
   <step id="stepB" parent="s2" next="stepC"/>
   <step id="stepC" parent="s3" />
</job>
```

Java：

```java
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
                .start(stepA())
                .next(stepB())
                .next(stepC())
                .build();
}
```

> [!note] 行为
> 上述场景中，**`stepA` 首先运行，因为它是列出的第一个 Step**。如果 `stepA` **正常完成**，`stepB` 运行，依此类推。
> **但是，如果 stepA 失败，整个 Job 失败，`stepB` 不会执行。**

> [!warning] XML namespace 的顺序规则（原文 NOTE）
> **使用 Spring Batch XML namespace 时，配置中列出的第一个 step 总是 Job 运行的第一个 step。**
> **其它 step 元素的顺序无关紧要，但第一个 step 必须始终出现在 XML 的最前面。**

#### 5.3.2 Conditional Flow（p91）

**前面例子中只有两种可能性**：
1. step 成功 → 应执行下一个 step；
2. step 失败 → 因此 job 应失败。

**许多情况下这可能已足够。但「一个 step 的失败应触发一个不同的 step，而不是导致失败」的场景怎么办？**

> [!info] 建议复习原书图表：第 91 页 - Figure 17. Conditional Flow
> 展示 `stepA` 成功后去 `stepB`、失败后去 `stepC` 的分支；
> **核心结论：条件流让「失败」成为一等公民——失败可以是一条正常的业务路径，而不是终止信号。**

**XML 方式**：namespace 允许**在 step 元素内定义 transitions 元素**。其中一个 transition 是 **`next` 元素**。

> [!warning] `next` 元素 vs `next` 属性的四点区别（高频考点）
> | | `next` **属性** | `next` **元素** |
> |---|---|---|
> | 数量 | 只能有一个 | **任意数量** |
> | 失败时的默认行为 | 有（Job 失败） | **没有默认行为** —— **如果使用 transition 元素，Step transitions 的所有行为都必须被显式定义** |
> | 能否共存 | **单个 step 不能同时拥有 `next` 属性和 transition 元素** | 同左 |

**`next` 元素指定一个「要匹配的 pattern」和「下一个要执行的 step」**：

```xml
<job id="job">
   <step id="stepA" parent="s1">
       <next on="*" to="stepB" />
       <next on="FAILED" to="stepC" />
   </step>
   <step id="stepB" parent="s2" next="stepC" />
   <step id="stepC" parent="s3" />
</job>
```

**Java API 提供一组流式方法**来指定流程以及当 step 失败时做什么：

```java
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
                .start(stepA())
                .on("*").to(stepB())
                .from(stepA()).on("FAILED").to(stepC())
                .end()
                .build();
}
```

**pattern 匹配规则**：

- XML 中 transition 元素的 **`on` 属性**使用**简单的模式匹配方案**来匹配 **Step 执行产生的 `ExitStatus`**；
- Java 中 **`on()` 方法**同理。
- **模式中只允许两个特殊字符**：

| 字符 | 含义 |
|---|---|
| **`*`** | 匹配**零个或多个**字符 |
| **`?`** | 匹配**恰好一个**字符 |

> **例如**：`c*t` 匹配 `cat` 和 `count`；而 `c?t` 匹配 `cat` 但**不**匹配 `count`。

> [!warning] 两条重要规则
> 1. **虽然一个 Step 上的 transition 元素数量没有限制，但如果 Step 执行产生的 `ExitStatus` 没有被任何元素覆盖，框架会抛出异常并且 Job 失败。**
> 2. **框架会自动把 transitions 从「最具体」到「最不具体」排序。** 这意味着：**即使把上例中 `stepA` 的顺序交换，`FAILED` 的 `ExitStatus` 仍然会去 `stepC`。**

##### Batch Status Versus Exit Status（p93）

> [!abstract] 配置条件流时，**理解 `BatchStatus` 与 `ExitStatus` 的区别非常重要**。

**`BatchStatus`**：

- 是一个**枚举**，**既是 `JobExecution` 的属性，也是 `StepExecution` 的属性**；
- **被框架用来记录 Job 或 Step 的状态**；
- 取值：**`COMPLETED`、`STARTING`、`STARTED`、`STOPPING`、`STOPPED`、`FAILED`、`ABANDONED`、`UNKNOWN`**（共 8 个）。
  - 多数自解释：`COMPLETED` = step 或 job 成功完成时设置的状态；`FAILED` = 失败时设置；等等。

**关键辨析**：

```xml
<next on="FAILED" to="stepB" />              <!-- XML -->
```

```java
.from(stepA()).on("FAILED").to(stepB())      // Java
```

> [!warning] 反直觉点（必考）
> **乍一看，似乎 `on` 引用的是「该 Step 的 `BatchStatus`」。**
> **但它实际上引用的是该 Step 的 `ExitStatus`。** 顾名思义，**`ExitStatus` 表示一个 Step 在完成执行之后的状态**。
>
> **更准确地说**：XML 中 `next` 元素引用的是 **`ExitStatus` 的 exit code**；Java 中 `on()` 方法也是。
>
> **用英语说就是："if the exit code is FAILED, go to stepB"。**
> **默认情况下，exit code 总是与 Step 的 `BatchStatus` 相同** —— 这正是上面条目能工作的原因。

**如何让 exit code 与 `BatchStatus` 不同？**（来自 samples 项目中的 skip sample job）

```xml
<!-- XML Configuration -->
<step id="step1" parent="s1">
    <end on="FAILED" />
    <next on="COMPLETED WITH SKIPS" to="errorPrint1" />
    <next on="*" to="step2" />
</step>
```

```java
// Java Configuration
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
            .start(step1()).on("FAILED").end()
            .from(step1()).on("COMPLETED WITH SKIPS").to(errorPrint1())
            .from(step1()).on("*").to(step2())
            .end()
            .build();
}
```

**`step1` 有三种可能性**：

| 情况 | 处理 |
|---|---|
| Step 失败 | job 应失败 |
| Step 成功完成 | 走 `*` → `step2` |
| Step **成功完成但 exit code 为 `COMPLETED WITH SKIPS`** | 应运行**一个不同的 step** 来处理这些错误（`errorPrint1`） |

> [!note] 上述配置能工作，**但需要某个东西根据「执行是否跳过了记录」这一条件来更改 exit code**：

```java
public class SkipCheckingListener extends StepExecutionListenerSupport {
    public ExitStatus afterStep(StepExecution stepExecution) {
        String exitCode = stepExecution.getExitStatus().getExitCode();
        // 1) 确保 Step 成功（非 FAILED）
        // 2) 且 StepExecution 上的 skipCount > 0
        if (!exitCode.equals(ExitStatus.FAILED.getExitCode()) &&
              stepExecution.getSkipCount() > 0) {
            return new ExitStatus("COMPLETED WITH SKIPS");
        }
        else {
            return null;     // 返回 null = 不修改原 ExitStatus
        }
    }
}
```

> [!note] 逻辑
> 上述代码是一个 `StepExecutionListener`，它**首先检查确保 Step 成功**，然后**检查 `StepExecution` 上的 skip count 是否大于 0**。
> **如果两个条件都满足，则返回一个 exit code 为 `COMPLETED WITH SKIPS` 的新 `ExitStatus`。**

#### 5.3.3 Configuring for Stop（p95）

> [!note] 状态如何确定
> **Step 的状态由「被执行的代码」决定；而 Job 的状态则「基于配置」决定。**
> 到目前为止讨论的所有 job 配置**都至少有一个没有 transitions 的最终 Step**。

```xml
<step id="stepC" parent="s3"/>      <!-- XML：step 执行后 Job 结束 -->
```

```java
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
                .start(step1())
                .build();
}
```

**如果没有为一个 Step 定义 transitions，Job 的状态定义如下**：

| Step 结束时的 `ExitStatus` | Job 的 `BatchStatus` 与 `ExitStatus` |
|---|---|
| **`FAILED`** | **两者都是 `FAILED`** |
| **其它** | **两者都是 `COMPLETED`** |

**自定义停止场景**：Spring Batch 提供**三个 transition 元素来停止一个 Job**（除前面讨论的 `next` 元素之外）。

> [!warning] 重要限制（高频考点）
> **这些 stopping 元素对 Job 中任何 Step 的 `BatchStatus` 或 `ExitStatus` 都没有影响。**
> **这些元素只影响 Job 的最终状态。**
> **例如：有可能 job 中的每个 step 状态都是 `FAILED`，但 job 的状态却是 `COMPLETED`。**

| 元素 / 方法 | Job 最终 `BatchStatus` | 能否重启 | 备注 |
|---|---|---|---|
| **`end`** / `.end()` | **`COMPLETED`** | **不能** —— 框架抛出 **`JobInstanceAlreadyCompleteException`** | 可用可选 `exit-code` 属性（XML）/`exitStatus` 参数（Java）定制 `ExitStatus`；未给出时默认 `COMPLETED` |
| **`fail`** / `.fail()` | **`FAILED`** | **能** —— **与 `end` 不同，Job 的失败不会阻止 Job 被重启** | XML 的 `fail` 元素也有可选 `exit-code` 属性；未给出时默认 `FAILED` |
| **`stop`** / `.stopAndRestart(...)` | **`STOPPED`** | 可重启 | **XML 的 `stop` 元素需要一个 `restart` 属性**，指定 **Job 重启时应从哪个 step 继续执行**；Java 的 `stopAndRestart` 方法同样需要 |

**Ending at a Step（p96）**

- 配置一个 step **end** 指示 Job 以 **`BatchStatus` 为 `COMPLETED`** 停止。
- **以 `COMPLETED` 状态结束的 Job 不能被重启**。

场景：**如果 `step2` 失败，Job 以 `COMPLETED` 停止，且 `step3` 不运行。否则，执行转移到 `step3`。**

```xml
<!-- XML -->
<step id="step1" parent="s1" next="step2">
<step id="step2" parent="s2">
    <end on="FAILED"/>
    <next on="*" to="step3"/>
</step>
<step id="step3" parent="s3">
```

```java
// Java
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
                .start(step1())
                .next(step2())
                .on("FAILED").end()
                .from(step2()).on("*").to(step3())
                .end()
                .build();
}
```

> [!warning] 陷阱
> **注意：如果 `step2` 失败，该 Job 是不可重启的（因为状态是 `COMPLETED`）。**

**Failing a Step（p97）**

- 配置一个 step 在给定点 **fail** 指示 Job 以 **`BatchStatus` 为 `FAILED`** 停止。
- **与 `end` 不同，Job 的失败不会阻止 Job 被重启。**

场景：**如果 `step2` 失败，Job 以 `FAILED` 停止，`ExitStatus` 为 `EARLY TERMINATION`，且 `step3` 不执行。否则执行转移到 `step3`。**
**此外，如果 `step2` 失败且 Job 被重启，执行会从 `step2` 重新开始。**

```xml
<!-- XML -->
<step id="step1" parent="s1" next="step2">
<step id="step2" parent="s2">
    <fail on="FAILED" exit-code="EARLY TERMINATION"/>
    <next on="*" to="step3"/>
</step>
<step id="step3" parent="s3">
```

```java
// Java
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
            .start(step1())
            .next(step2()).on("FAILED").fail()
            .from(step2()).on("*").to(step3())
            .end()
            .build();
}
```

**Stopping a Job at a Given Step（p98）**

- 配置一个 job 在特定 step **stop** 指示 Job 以 **`BatchStatus` 为 `STOPPED`** 停止。
- **停止一个 Job 可以提供处理中的临时中断**，以便**操作员在重启 Job 之前采取某些行动**。

场景：**如果 `step1` 以 `COMPLETE` 结束，job 随后停止。一旦它被重启，执行从 `step2` 开始。**

```xml
<!-- XML：stop 元素需要 restart 属性 -->
<step id="step1" parent="s1">
    <stop on="COMPLETED" restart="step2"/>
</step>
<step id="step2" parent="s2"/>
```

```java
// Java：stopAndRestart(...) 指定重启入口 step
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
            .start(step1()).on("COMPLETED").stopAndRestart(step2())
            .end()
            .build();
}
```

#### 5.3.4 Programmatic Flow Decisions（p98）

> [!note] 何时用 Decider
> **在某些情况下，可能需要比 `ExitStatus` 更多的信息来决定接下来执行哪个 step。**
> 在这种情况下，可以使用 **`JobExecutionDecider`** 来辅助决策。

```java
public class MyDecider implements JobExecutionDecider {
    public FlowExecutionStatus decide(JobExecution jobExecution, StepExecution stepExecution) {
        String status;
        if (someCondition()) {
            status = "FAILED";
        }
        else {
            status = "COMPLETED";
        }
        return new FlowExecutionStatus(status);
    }
}
```

**XML 配置（decision 元素指定 decider 以及所有 transitions）**：

```xml
<job id="job">
   <step id="step1" parent="s1" next="decision" />
   <decision id="decision" decider="decider">
       <next on="FAILED" to="step2" />
       <next on="COMPLETED" to="step3" />
   </decision>
   <step id="step2" parent="s2" next="step3"/>
   <step id="step3" parent="s3" />
</job>

<beans:bean id="decider" class="com.MyDecider"/>
```

**Java 配置（实现 `JobExecutionDecider` 的 bean 被直接传给 `next` 调用）**：

```java
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
            .start(step1())
            .next(decider()).on("FAILED").to(step2())
            .from(decider()).on("COMPLETED").to(step3())
            .end()
            .build();
}
```

> [!tip] Decider vs `on()`
> - `on("pattern")`：只能做**基于 `ExitStatus` exit code 的字符串模式匹配**（`*`、`?`）；
> - `JobExecutionDecider`：**可以拿到 `JobExecution` 与 `StepExecution` 的完整对象**，做任意复杂判断，返回 `FlowExecutionStatus`。

#### 5.3.5 Split Flows（p100）

> [!note] 背景
> **到目前为止描述的每个场景都涉及一个以线性方式一次执行一个 step 的 Job。**
> **除这种典型风格外，Spring Batch 还允许把 job 配置为具有并行流（parallel flows）。**

**XML**：namespace 允许使用 **`split` 元素**。`split` 元素**包含一个或多个 `flow` 元素**，其中**可以定义完全独立的流**。
**`split` 元素还可以包含前面讨论过的任何 transition 元素**，如 `next` 属性或 `next`、`end`、`fail` 元素。

```xml
<split id="split1" next="step4">
   <flow>
       <step id="step1" parent="s1" next="step2"/>
       <step id="step2" parent="s2"/>
   </flow>
   <flow>
       <step id="step3" parent="s3"/>
   </flow>
</split>
<step id="step4" parent="s4"/>
```

**Java**：通过所提供的 builders 配置 splits。

```java
@Bean
public Flow flow1() {
    return new FlowBuilder<SimpleFlow>("flow1")
            .start(step1())
            .next(step2())
            .build();
}

@Bean
public Flow flow2() {
    return new FlowBuilder<SimpleFlow>("flow2")
            .start(step3())
            .build();
}

@Bean
public Job job(Flow flow1, Flow flow2) {
    return this.jobBuilderFactory.get("job")        // 注意：此处仍是 v4 风格，见下方说明
                .start(flow1)
                .split(new SimpleAsyncTaskExecutor())   // 用 TaskExecutor 驱动并行
                .add(flow2)
                .next(step4())
                .end()
                .build();
}
```

> [!warning] 原文遗留问题标注
> 上例中 `this.jobBuilderFactory.get("job")` 使用的是 **v4 风格的 `JobBuilderFactory`**，而 **v5 已移除 `JobBuilderFactory`**，应改写为 `new JobBuilder("job", jobRepository)`。
> 这是文档在 5.0 升级后**未同步更新**的示例代码，如实标注。
> 另外注意 `Job job(Flow flow1, Flow flow2)` 的签名中**没有 `JobRepository` 参数**，与全书其它示例不一致。

#### 5.3.6 Externalizing Flow Definitions and Dependencies Between Jobs（p101）

> [!note] 目的
> **job 中的一部分流可以被外部化为一个独立的 bean 定义，然后被复用。** 有两种方式。

##### 方式一：把 flow 声明为「对别处定义的 flow 的引用」

**XML**：

```xml
<job id="job">
   <flow id="job1.flow1" parent="flow1" next="step3"/>
   <step id="step3" parent="s3"/>
</job>

<flow id="flow1">
   <step id="step1" parent="s1" next="step2"/>
   <step id="step2" parent="s2"/>
</flow>
```

**Java**：

```java
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
                .start(flow1())
                .next(step3())
                .end()
                .build();
}

@Bean
public Flow flow1() {
    return new FlowBuilder<SimpleFlow>("flow1")
            .start(step1())
            .next(step2())
            .build();
}
```

> [!note] 效果与价值
> **定义外部 flow 的效果是：把外部 flow 中的 steps 插入到 job 中，就像它们是内联声明的一样。**
> 这样，**许多 job 可以引用同一个模板 flow，并把这类模板组合成不同的逻辑流**。
> **这也是分离各个 flow 的集成测试（integration testing）的好办法。**

##### 方式二：使用 `JobStep`

> [!note] `JobStep` 与 `FlowStep` 的区别
> **外部化 flow 的另一种形式是使用 `JobStep`。**
> **`JobStep` 类似于 `FlowStep`，但它实际上会为「所指定 flow 中的 steps」创建并启动一个独立的 job execution。**

**XML**：

```xml
<job id="jobStepJob" restartable="true">
   <step id="jobStepJob.step1">
     <job ref="job" job-launcher="jobLauncher"
         job-parameters-extractor="jobParametersExtractor"/>
   </step>
</job>

<job id="job" restartable="true">...</job>

<bean id="jobParametersExtractor" class="org.spr...DefaultJobParametersExtractor">
   <property name="keys" value="input.file"/>
</bean>
```

**Java**：

```java
@Bean
public Job jobStepJob(JobRepository jobRepository) {
    return new JobBuilder("jobStepJob", jobRepository)
                .start(jobStepJobStep1(null))
                .build();
}

@Bean
public Step jobStepJobStep1(JobLauncher jobLauncher, JobRepository jobRepository) {
    return new StepBuilder("jobStepJobStep1", jobRepository)
                .job(job())
                .launcher(jobLauncher)
                .parametersExtractor(jobParametersExtractor())
                .build();
}

@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
                .start(step1())
                .build();
}

@Bean
public DefaultJobParametersExtractor jobParametersExtractor() {
    DefaultJobParametersExtractor extractor = new DefaultJobParametersExtractor();
    extractor.setKeys(new String[]{"input.file"});   // 从 Step 的 ExecutionContext 取这些 key
    return extractor;
}
```

> [!note] JobParametersExtractor 的作用与价值
> **job parameters extractor 是一个策略，它决定「Step 的 `ExecutionContext` 如何被转换为「被运行的 Job 的 `JobParameters`」」。**
>
> **`JobStep` 的适用场景**：
> 1. 当你想对 **job 与 step 的监控与报告**拥有**更细粒度的选项**时；
> 2. **`JobStep` 也常常是「如何在 job 之间创建依赖？」这一问题的好答案** —— 它是**把一个大系统拆成更小模块并控制 job 流**的好方法。

### 5.4 Late Binding of Job and Step Attributes（p103）

> [!abstract] 本节主线
> 前面展示的 XML 与平面文件示例都使用 **Spring `Resource` 抽象来获取文件**（因为 `Resource` 有 `getFile` 方法返回 `java.io.File`）。
> 但**在批处理场景中，文件名可能需要在运行时作为 job 的参数来确定**。
> → 解决方案：**Spring Batch 允许对 Job 和 Step 的各种属性进行「延迟绑定（late binding）」**。

**方式一：静态资源（编译期已知）**

```xml
<!-- XML -->
<bean id="flatFileItemReader"
      class="org.springframework.batch.item.file.FlatFileItemReader">
    <property name="resource" value="file://outputs/file.txt" />
</bean>
```

```java
// Java
@Bean
public FlatFileItemReader flatFileItemReader() {
    FlatFileItemReader<Foo> reader = new FlatFileItemReaderBuilder<Foo>()
            .name("flatFileItemReader")
            .resource(new FileSystemResource("file://outputs/file.txt"))
            ...
}
```

> [!note] 细节
> 上述 `Resource` **从指定的文件系统位置加载文件**。**注意：绝对位置必须以双斜杠（`//`）开头。**
> **在大多数 Spring 应用中这个方案足够好**，因为**这些资源的名称在编译期就是已知的**。

**方式二：系统属性（`-D` 参数）**

```xml
<!-- XML -->
<bean id="flatFileItemReader"
      class="org.springframework.batch.item.file.FlatFileItemReader">
    <property name="resource" value="${input.file.name}" />
</bean>
```

```java
// Java
@Bean
public FlatFileItemReader flatFileItemReader(@Value("${input.file.name}") String name) {
    return new FlatFileItemReaderBuilder<Foo>()
            .name("flatFileItemReader")
            .resource(new FileSystemResource(name))
            ...
}
```

> 启动方式：`-Dinput.file.name="file://outputs/file.txt"`

> [!tip] 原文 NOTE
> **虽然这里可以使用 `PropertyPlaceholderConfigurer`，但如果「系统属性总是被设置」，就没有必要了** —— 因为 **Spring 中的 `ResourceEditor` 已经会对系统属性做过滤与占位符替换**。

**方式三（推荐）：参数化到 `JobParameters` 中 —— late binding**

```xml
<!-- XML -->
<bean id="flatFileItemReader" scope="step"
      class="org.springframework.batch.item.file.FlatFileItemReader">
    <property name="resource" value="#{jobParameters['input.file.name']}" />
</bean>
```

```java
// Java
@StepScope
@Bean
public FlatFileItemReader flatFileItemReader(@Value("#{jobParameters['input.file.name']}") String name) {
    return new FlatFileItemReaderBuilder<Foo>()
            .name("flatFileItemReader")
            .resource(new FileSystemResource(name))
            ...
}
```

**还可以用同样的方式访问 `JobExecution` 与 `StepExecution` 级别的 `ExecutionContext`**

```xml
<!-- XML：Job 级 -->
<bean id="flatFileItemReader" scope="step"
      class="org.springframework.batch.item.file.FlatFileItemReader">
    <property name="resource" value="#{jobExecutionContext['input.file.name']}" />
</bean>

<!-- XML：Step 级 -->
<bean id="flatFileItemReader" scope="step"
      class="org.springframework.batch.item.file.FlatFileItemReader">
    <property name="resource" value="#{stepExecutionContext['input.file.name']}" />
</bean>
```

```java
// Java：Job 级
@StepScope
@Bean
public FlatFileItemReader flatFileItemReader(@Value("#{jobExecutionContext['input.file.name']}") String name) {
    return new FlatFileItemReaderBuilder<Foo>()
            .name("flatFileItemReader")
            .resource(new FileSystemResource(name))
            ...
}

// Java：Step 级
@StepScope
@Bean
public FlatFileItemReader flatFileItemReader(@Value("#{stepExecutionContext['input.file.name']}") String name) {
    return new FlatFileItemReaderBuilder<Foo>()
            .name("flatFileItemReader")
            .resource(new FileSystemResource(name))
            ...
}
```

> [!warning] 原文两条 NOTE（必记）
> 1. **任何使用 late binding 的 bean 都必须用 `scope="step"` 声明。**（详见 Step Scope）
>    **一个 `Step` bean 本身不应该是 step-scoped 的。** 如果**在 step 定义中需要 late binding**，那么**应该被加作用域的是该 step 的组件（tasklet、item reader 或 writer 等）**。
> 2. **如果使用 Spring 3.0（或以上），step-scoped bean 中的表达式是 Spring Expression Language（SpEL）**。
>    为了向后兼容，**如果 Spring Batch 检测到存在旧版本 Spring，它会使用一种「功能较弱、解析规则略有不同」的原生表达式语言**。
>    **主要区别**：上例中的 **map keys 在 Spring 2.5 中不需要加引号，但在 Spring 3.0 中引号是强制的（mandatory）**。

> [!note] late binding 可用的三类 SpEL 根对象
> | 表达式 | 来源 |
> |---|---|
> | `#{jobParameters['xxx']}` | 本次运行的 `JobParameters` |
> | `#{jobExecutionContext['xxx']}` | Job 级 `ExecutionContext` |
> | `#{stepExecutionContext['xxx']}` | Step 级 `ExecutionContext` |

#### 5.4.1 Step Scope（p107）

- **前面展示的所有 late binding 示例都在 bean 定义上声明了 `step` 作用域。**
- **使用 `Step` 作用域是使用 late binding 的必需条件** —— 因为**该 bean 实际上直到 Step 启动时才能被实例化**（以便让属性被找到）。

**如何启用 StepScope**（默认不是 Spring 容器的一部分，必须显式添加）：

| 方式 | 做法 |
|---|---|
| 使用 **batch namespace** | 声明 `xmlns:batch="http://www.springframework.org/schema/batch"` |
| 显式包含 bean 定义 | `<bean class="org.springframework.batch.core.scope.StepScope" />` |
| 使用 **`@EnableBatchProcessing` 注解** | 自动创建（见 4.2） |

> [!warning] 原文强调：**只使用其中一种方式（Use only one of those methods）。**

```xml
<!-- 使用 batch namespace -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:batch="http://www.springframework.org/schema/batch"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="...">
    <batch:job .../>
    ...
</beans>
```

```xml
<!-- 显式包含 bean 定义 -->
<bean class="org.springframework.batch.core.scope.StepScope" />
```

#### 5.4.2 Job Scope（p108）

- **Job scope 在 Spring Batch 3.0 中引入** —— **在配置上类似于 Step scope，但它是「Job 上下文」的作用域**。
- 特点：**每个正在运行的 job 只有一个此类 bean 的实例**。
- **额外支持**：**通过使用 `#{..}` 占位符，对可从 `JobContext` 访问的引用进行 late binding**。使用该特性，**可以从 job 或 job execution context 以及 job parameters 中拉取 bean 属性**。

**XML**：

```xml
<bean id="..." class="..." scope="job">
    <property name="name" value="#{jobParameters[input]}" />
</bean>

<bean id="..." class="..." scope="job">
    <property name="name" value="#{jobExecutionContext['input.name']}.txt" />
</bean>
```

**Java**：

```java
@JobScope
@Bean
public FlatFileItemReader flatFileItemReader(@Value("#{jobParameters[input]}") String name) {
    return new FlatFileItemReaderBuilder<Foo>()
            .name("flatFileItemReader")
            .resource(new FileSystemResource(name))
            ...
}

@JobScope
@Bean
public FlatFileItemReader flatFileItemReader(@Value("#{jobExecutionContext['input.name']}") String name) {
    return new FlatFileItemReaderBuilder<Foo>()
            .name("flatFileItemReader")
            .resource(new FileSystemResource(name))
            ...
}
```

**启用方式同 StepScope**（三选一：batch namespace / 显式 bean 定义 `<bean class="org.springframework.batch.core.scope.JobScope" />` / `@EnableBatchProcessing`）。

> [!warning] 重要限制（原文 NOTE，高频考点）
> **在多线程（multi-threaded）或分区（partitioned）step 中使用 job-scoped bean 存在一些实际限制。**
> **Spring Batch 不控制这些用例中产生的线程，因此无法正确设置它们以使用这类 bean。**
> → **因此，不建议在多线程或分区 step 中使用 job-scoped bean。**

#### 5.4.3 Scoping ItemStream components（p109）

> [!note] 关键约束
> **当使用 Java 配置风格定义 job 或 step 作用域的 `ItemStream` bean 时，bean 定义方法的返回类型至少应该是 `ItemStream`。**
> **这是必需的**，以便 **Spring Batch 正确创建一个实现该接口的代理**，从而**按其契约如期调用 `open`、`update` 和 `close` 方法**。

> [!tip] 最佳实践
> **建议让此类 bean 的 bean 定义方法返回「最具体的已知实现」**：

```java
// Define a step-scoped bean with the most specific return type
@Bean
@StepScope
public FlatFileItemReader flatFileItemReader(@Value("#{jobParameters['input.file.name']}") String name) {
    return new FlatFileItemReaderBuilder<Foo>()
            .resource(new FileSystemResource(name))
            // set other properties of the item reader
            .build();
}
```

> [!warning] 陷阱
> 如果返回类型声明为 `ItemStream`（或某个不实现 `ItemStream` 的接口），Spring Batch **无法创建正确的代理**，`open/update/close` 就**不会被调用** —— 直接后果是**重启时状态丢失**。这与 5.1.9 的「间接依赖必须显式注册 stream」是同一类问题。

---

## 第 6 章 ItemReaders and ItemWriters（p110）

> [!abstract] 本章主线
> **所有批处理都可以用它最简单的形式来描述：读入大量数据、执行某种计算或转换、写出结果。**
> Spring Batch 提供**三个关键接口**来帮助执行批量读写：**`ItemReader`、`ItemProcessor`、`ItemWriter`**。
> 本章结构：接口定义（6.1-6.4）→ 平面文件（6.5，含 `FieldSet`/`FlatFileItemReader`/`FlatFileItemWriter`）→ XML（6.6）→ JSON（6.7）→ 多文件（6.8）→ 数据库（6.9，cursor 与 paging）→ 复用已有服务（6.10）→ 阻止状态持久化（6.11）→ 自定义实现（6.12）→ 全部实现类清单（6.13）。
> **完整清单见附录 A。** 另见 `[[ItemReader]]`、`[[ItemWriter]]`、`[[ItemStream]]`。

### 6.1 ItemReader（p110）

> [!note] `ItemReader` 是**从许多不同类型的输入提供数据的手段**。最常见的例子包括：

| 输入类型 | 说明 |
|---|---|
| **Flat File** | 平面文件 item reader 从平面文件读取数据行，这些记录通常由**文件中的固定位置**定义的字段，或**由某个特殊字符（如逗号）分隔** |
| **XML** | XML `ItemReader` **独立于用于解析、映射与校验对象的技术**来处理 XML；输入数据允许**根据 XSD schema 校验 XML 文件** |
| **Database** | 访问数据库资源以返回**可被映射为对象的 resultsets**。**默认的 SQL `ItemReader` 实现**会：① 调用 `RowMapper` 返回对象；② **在需要重启时跟踪当前行**；③ 存储基本统计信息；④ 提供一些**事务增强**（后面解释） |

**接口定义**：

```java
public interface ItemReader<T> {
    T read() throws Exception, UnexpectedInputException, ParseException,
    NonTransientResourceException;
}
```

> [!note] 契约要点（原文逐条）
> - **`read` 方法定义了 `ItemReader` 最基本的契约**：**调用它返回一个 item，或者如果没有更多 items 了则返回 `null`**。
> - **一个 item 可能代表文件中的一行、数据库中的一行、或 XML 文件中的一个元素。**
>   **通常期望它们被映射为一个可用的领域对象**（如 `Trade`、`Foo` 等），**但契约中并没有这样的要求**。
> - **期望 `ItemReader` 接口的实现是 forward only（只能向前）的。**
>   **但是，如果底层资源是事务性的（如 JMS 队列），那么在回滚场景中，调用 `read` 可能在后续调用中返回同一个逻辑 item。**
> - **同样值得注意的是：`ItemReader` 缺少待处理 items 并不会导致抛出异常。**
>   例如：**一个配置了「返回 0 条结果的查询」的数据库 `ItemReader`，在第一次调用 `read` 时就返回 `null`。**

### 6.2 ItemWriter（p111）

- **`ItemWriter` 在功能上类似于 `ItemReader`，但操作相反。**
- **资源仍然需要被定位、打开和关闭**，区别在于 **`ItemWriter` 是写出而不是读入**。
- **在数据库或队列的情况下，这些操作可能是 inserts、updates 或 sends。**
- **输出序列化的格式特定于每个批处理作业。**

```java
public interface ItemWriter<T> {
    void write(Chunk<? extends T> items) throws Exception;
}
```

> [!note] v5 签名变化（重要）
> v5 的 `write` 参数类型是 **`Chunk<? extends T>`**，而**更低版本是 `List<? extends T>`**。
> 这解释了 5.1.10 中 `ItemWriteListener` 的签名仍写作 `List<? extends S>`（监听器接口未同步改签名）。此处如实标注接口演进。

> [!note] 契约要点
> - **`write` 提供了 `ItemWriter` 的基本契约**：**只要它是 open 的，它就尝试写出传入的 items 列表。**
> - **因为通常期望 items 被 'batched' 到一起成为一个 chunk 然后输出，所以该接口接受一个 items 的列表，而不是单个 item。**
> - **在写出该列表之后，任何可能必要的 flushing 都可以在从 `write` 方法返回之前执行。**
>   **例如**：如果写到 Hibernate DAO，**可以多次调用 `write`，每个 item 一次**；然后 **writer 可以在返回前对 hibernate session 调用 `flush`**。

### 6.3 ItemStream（p111）

> [!note] 为什么需要第三个接口
> **`ItemReader` 和 `ItemWriter` 各自都很好地服务于自己的目的，但两者之间有一个共同的关注点，需要另一个接口。**
> **一般而言，作为批处理作业作用域的一部分，reader 和 writer 需要被打开、关闭，并需要一个持久化状态的机制。**
> **`ItemStream` 接口就是为此服务的。**

```java
public interface ItemStream {
    void open(ExecutionContext executionContext) throws ItemStreamException;
    void update(ExecutionContext executionContext) throws ItemStreamException;
    void close() throws ItemStreamException;
}
```

| 方法 | 语义 |
|---|---|
| **`open`** | **同时也实现了 `ItemStream` 的 `ItemReader` 的客户端，应当在任何 `read` 调用之前调用 `open`**，以便**打开任何资源（如文件）或获取连接**。对实现了 `ItemStream` 的 `ItemWriter` **也有同样的限制**。 |
| **`update`** | **主要被调用以确保「当前持有的任何状态被加载到所提供的 `ExecutionContext` 中」。**<br>**该方法在提交之前被调用**，以**确保当前状态在 commit 之前被持久化到数据库中**。 |
| **`close`** | 被调用以**确保在 `open` 期间分配的任何资源被安全释放** |

> [!note] 重启语义
> **如第 2 章所述（原文写作 Chapter 2，实际领域语言在第 3 章，此处按原文标注）**：**如果在 `ExecutionContext` 中发现了预期的数据，它可以被用来让 `ItemReader` 或 `ItemWriter` 从「非初始状态」的某个位置开始。**

> [!note] Step 作为 `ItemStream` 的客户端时的特殊情形
> **在一个 `ItemStream` 的客户端是 `Step`（来自 Spring Batch Core）的特殊情况下**，**会为每个 `StepExecution` 创建一个 `ExecutionContext`**，以允许用户**存储某次执行的状态**，并**期望在同样的 `JobInstance` 再次启动时该状态被返回**。
> **对于熟悉 Quartz 的人，其语义非常类似于 Quartz 的 `JobDataMap`。**

### 6.4 The Delegate Pattern and Registering with the Step（p112）

> [!note] 委托模式（delegation pattern）在 Spring Batch 中很常见，`CompositeItemWriter` 就是一个例子。

> [!warning] 关键规则（与 5.1.9 呼应）
> **这些 delegates 自身可能实现了回调接口，例如 `StepListener`。**
> **如果它们实现了，并且它们正与 Spring Batch Core 一起作为 Job 中 Step 的一部分被使用，那么它们几乎肯定需要被手工注册到 Step 上。**
>
> | 组件 | 是否自动注册 |
> |---|---|
> | **直接装配进 Step 的** reader / writer / processor，**如果实现了 `ItemStream` 或 `StepListener` 接口** | **自动注册** |
> | **delegates**（Step 不知道它们的存在） | **必须作为 listeners 或 streams 注入（或两者都做，如果合适）** |

**XML**：

```xml
<job id="ioSampleJob">
   <step name="step1">
       <tasklet>
           <chunk reader="fooReader" processor="fooProcessor" writer="compositeItemWriter"
                  commit-interval="2">
               <streams>
                   <stream ref="barWriter" />
               </streams>
           </chunk>
       </tasklet>
   </step>
</job>

<bean id="compositeItemWriter" class="...CustomCompositeItemWriter">
   <property name="delegate" ref="barWriter" />
</bean>
<bean id="barWriter" class="...BarWriter" />
```

**Java**：

```java
@Bean
public Job ioSampleJob(JobRepository jobRepository) {
    return new JobBuilder("ioSampleJob", jobRepository)
                .start(step1())
                .build();
}

@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(2, transactionManager)
                .reader(fooReader())
                .processor(fooProcessor())
                .writer(compositeItemWriter())
                .stream(barWriter())           // delegate 必须显式注册为 stream
                .build();
}

@Bean
public CustomCompositeItemWriter compositeItemWriter() {
    CustomCompositeItemWriter writer = new CustomCompositeItemWriter();
    writer.setDelegate(barWriter());
    return writer;
}

@Bean
public BarWriter barWriter() {
    return new BarWriter();
}
```

### 6.5 Flat Files（p113）

> [!note] 平面文件的地位与特点
> **交换批量数据最常见的机制之一一直是平面文件。**
> **与 XML 不同**（XML 有**约定俗成的标准（XSD）**来定义其结构方式），**任何读取平面文件的人都必须提前准确理解该文件是如何构造的**。
>
> **一般而言，所有平面文件分为两种类型**：
>
> | 类型 | 定义 |
> |---|---|
> | **Delimited（分隔符）** | 字段由**分隔符**分隔，例如逗号 |
> | **Fixed Length（定长）** | 字段具有**固定长度** |

#### 6.5.1 The FieldSet（p113）

> [!note] 为什么需要 `FieldSet`
> **在 Spring Batch 中处理平面文件时，无论输入还是输出，最重要的类之一就是 `FieldSet`。**
> **许多架构和库都包含帮助你从文件读入的抽象，但它们通常返回一个 `String` 或一个 `String` 数组 —— 这真的只让你走了一半路（only gets you halfway there）。**
>
> **`FieldSet` 是 Spring Batch 的抽象，用于实现对「来自文件资源的字段」的绑定。**
> **它让开发者处理文件输入的方式，与他们处理数据库输入的方式大体相同。**
> **`FieldSet` 在概念上类似于 JDBC 的 `ResultSet`。**

- **`FieldSet` 只需要一个参数：一个 `String` 数组的 tokens。**
- **可选地，你还可以配置字段的名称**，这样字段**既可以按索引访问，也可以按名称访问**（仿照 `ResultSet` 的模式）。

```java
String[] tokens = new String[]{"foo", "1", "true"};
FieldSet fs = new DefaultFieldSet(tokens);
String name = fs.readString(0);
int value = fs.readInt(1);
boolean booleanValue = fs.readBoolean(2);
```

> [!note] 更多类型与最大优势
> **`FieldSet` 接口上还有更多选项**，如 **`Date`、`long`、`BigDecimal`** 等。
> **`FieldSet` 的最大优势是：它提供对平面文件输入的一致解析（consistent parsing）。**
> 与其**每个批处理作业以可能出乎意料的不同方式解析**，不如**保持一致** —— 无论是**处理由格式异常引起的错误**时，还是**做简单的数据转换**时。

#### 6.5.2 FlatFileItemReader（p114）

- **平面文件是任何「包含至多二维（表格状）数据」的文件类型。**
- **在 Spring Batch 框架中读取平面文件由 `FlatFileItemReader` 类提供便利**，它**提供读取与解析平面文件的基本功能**。
- **`FlatFileItemReader` 最重要的两个必需依赖是 `Resource` 和 `LineMapper`。**
- **`resource` 属性代表一个 Spring Core `Resource`**（详见 Spring Framework 第 5 章 Resources）。

```java
Resource resource = new FileSystemResource("resources/trades.csv");
```

> [!note] 企业环境的上下文（原文补充）
> **在复杂的批处理环境中，目录结构通常由 EAI（Enterprise Application Integration）基础设施管理**，在那里**为外部接口建立了 drop zones**，用于**把文件从 FTP 位置移动到批处理位置（反之亦然）**。
> **文件移动工具超出了 Spring Batch 架构的范围**，但**批处理作业流把文件移动工具作为作业流中的 step 包含进来并不罕见**。
> **批处理架构只需要知道如何定位待处理的文件** —— Spring Batch 从这个起点开始把数据送入管道。
> **不过，Spring Integration 提供了许多这类服务。**

**Table 15. FlatFileItemReader Properties（逐条不折叠）**：

| Property | Type | Description |
|---|---|---|
| `comments` | `String[]` | 指定**表示注释行的行前缀** |
| `encoding` | `String` | 指定**使用什么文本编码**。**默认值是 `UTF-8`** |
| `lineMapper` | `LineMapper` | 把 `String` **转换为代表该 item 的 `Object`** |
| `linesToSkip` | `int` | **文件顶部要忽略的行数** |
| `recordSeparatorPolicy` | `RecordSeparatorPolicy` | 用于**确定行结束符在哪里**，并做**诸如「如果在引号字符串内部则跨过行结束符继续」**之类的事情 |
| `resource` | `Resource` | **从中读取的资源** |
| `skippedLinesCallback` | `LineCallbackHandler` | **把文件中「被跳过的行」的原始行内容传递出去的接口**。**如果 `linesToSkip` 被设为 2，则该接口被调用两次** |
| `strict` | `boolean` | **在 strict 模式下，如果输入资源不存在，reader 会在 `ExecutionContext` 上抛出异常**。**否则，它记录该问题并继续** |

> [!warning] `strict` 的默认值陷阱
> 表 15 只说「strict 模式下抛异常」，**未显式给出默认值**。结合 6.5.2 后文 "Exception Handling in Flat Files" 与常见实现，strict 默认通常为 `true`。**原文此处未明确，如实标注。**

##### LineMapper（p115）

> [!note] 类比
> 就像 **`RowMapper`**（接受一个低层构造如 `ResultSet` 并返回一个 `Object`）一样，**平面文件处理需要同样的构造来把一个 `String` 行转换为一个 `Object`**。

```java
public interface LineMapper<T> {
    T mapLine(String line, int lineNumber) throws Exception;
}
```

- **基本契约**：**给定当前行及与之关联的行号，mapper 应返回一个结果领域对象。**
- **这与 `RowMapper` 类似**：**每一行都与其行号关联，就像 `ResultSet` 中的每一行都与其行号绑定**。
  → 这**允许把行号绑定到结果领域对象上**，用于**身份比较（identity comparison）**或**信息更丰富的日志记录**。
- **但与 `RowMapper` 不同的是，`LineMapper` 拿到的是原始行（raw line）**，而正如上面所讨论的，**原始行只让你走了一半路**：**该行必须被 tokenize 成一个 `FieldSet`，然后才能被映射为一个对象**。

##### LineTokenizer

> [!note] 为什么需要
> **需要一个「把一行输入转换为一个 `FieldSet`」的抽象**，因为**可能有许多格式的平面文件数据需要被转换为 `FieldSet`**。在 Spring Batch 中，这个接口就是 `LineTokenizer`：

```java
public interface LineTokenizer {
    FieldSet tokenize(String line);
}
```

> [!note] 契约
> **`LineTokenizer` 的契约是：给定一行输入（理论上该 `String` 可以包含多于一行），返回一个表示该行的 `FieldSet`。**
> **这个 `FieldSet` 随后可以被传给一个 `FieldSetMapper`。**

**Spring Batch 包含的 `LineTokenizer` 实现**：

| 实现 | 用途 |
|---|---|
| **`DelimitedLineTokenizer`** | 用于**记录中的字段由分隔符分隔**的文件。**最常见的分隔符是逗号，但管道符或分号也常被使用** |
| **`FixedLengthTokenizer`** | 用于**记录中每个字段都是 "fixed width"（定宽）**的文件。**每种记录类型的每个字段的宽度都必须被定义** |
| **`PatternMatchingCompositeLineTokenizer`** | 通过**对照 pattern 检查**来决定**应在一行上使用 tokenizer 列表中的哪一个** |

##### FieldSetMapper

> [!note] 作用
> **`FieldSetMapper` 接口定义了一个单一方法 `mapFieldSet`，它接受一个 `FieldSet` 对象并把其内容映射到一个对象。**
> **这个对象可以是一个自定义 DTO、一个领域对象、或一个数组，取决于作业的需要。**
> **`FieldSetMapper` 与 `LineTokenizer` 一起使用，以把来自资源的一行数据转换为所需类型的对象。**

```java
public interface FieldSetMapper<T> {
    T mapFieldSet(FieldSet fieldSet) throws BindException;
}
```

> [!note] 类比
> **所使用的模式与 `JdbcTemplate` 使用的 `RowMapper` 相同。**

##### DefaultLineMapper（p116）

> [!note] 三个基本步骤（原文列举）
> 既然已定义了读入平面文件的基本接口，**就很清楚需要三个基本步骤**：
> 1. **从文件读取一行**；
> 2. **把该 `String` 行传入 `LineTokenizer#tokenize()` 方法以取回一个 `FieldSet`**；
> 3. **把从 tokenizing 返回的 `FieldSet` 传给一个 `FieldSetMapper`，并从 `ItemReader#read()` 方法返回结果**。

**为什么能提供默认实现**（原文解释）：

> **上述两个接口代表两个独立的任务**：把一行转换为 `FieldSet`、以及把 `FieldSet` 映射到领域对象。
> **因为 `LineTokenizer` 的输入与 `LineMapper` 的输入相匹配（都是一行），而 `FieldSetMapper` 的输出与 `LineMapper` 的输出相匹配**，所以**提供了一个同时使用 `LineTokenizer` 和 `FieldSetMapper` 的默认实现**。

```java
public class DefaultLineMapper<T> implements LineMapper<>, InitializingBean {
    private LineTokenizer tokenizer;
    private FieldSetMapper<T> fieldSetMapper;

    public T mapLine(String line, int lineNumber) throws Exception {
        return fieldSetMapper.mapFieldSet(tokenizer.tokenize(line));
    }

    public void setLineTokenizer(LineTokenizer tokenizer) {
        this.tokenizer = tokenizer;
    }

    public void setFieldSetMapper(FieldSetMapper<T> fieldSetMapper) {
        this.fieldSetMapper = fieldSetMapper;
    }
}
```

> [!note] 设计动机
> **上述功能是在一个默认实现中提供的，而不是被内建到 reader 自身中**（在框架的先前版本中曾这样做）—— 目的是**给用户更大的灵活性来控制解析过程，尤其是在需要访问原始行（raw line）时**。

##### Simple Delimited File Reading Example（p117）

**示例文件（football players）**：

```csv
ID,lastName,firstName,position,birthYear,debutYear
"AbduKa00,Abdul-Jabbar,Karim,rb,1974,1996",
"AbduRa00,Abdullah,Rabih,rb,1975,1999",
"AberWa00,Abercrombie,Walter,rb,1959,1982",
"AbraDa00,Abramowicz,Danny,wr,1945,1967",
"AdamBo00,Adams,Bob,te,1946,1969",
"AdamCh00,Adams,Charlie,wr,1979,2003"
```

**目标领域对象**：

```java
public class Player implements Serializable {
    private String ID;
    private String lastName;
    private String firstName;
    private String position;
    private int birthYear;
    private int debutYear;

    public String toString() {
        return "PLAYER:ID=" + ID + ",Last Name=" + lastName +
            ",First Name=" + firstName + ",Position=" + position +
            ",Birth Year=" + birthYear + ",DebutYear=" +
            debutYear;
    }
    // setters and getters...
}
```

**自定义 `FieldSetMapper`（按索引读）**：

```java
protected static class PlayerFieldSetMapper implements FieldSetMapper<Player> {
    public Player mapFieldSet(FieldSet fieldSet) {
        Player player = new Player();
        player.setID(fieldSet.readString(0));
        player.setLastName(fieldSet.readString(1));
        player.setFirstName(fieldSet.readString(2));
        player.setPosition(fieldSet.readString(3));
        player.setBirthYear(fieldSet.readInt(4));
        player.setDebutYear(fieldSet.readInt(5));
        return player;
    }
}
```

**读取**：

```java
FlatFileItemReader<Player> itemReader = new FlatFileItemReader<>();
itemReader.setResource(new FileSystemResource("resources/players.csv"));
DefaultLineMapper<Player> lineMapper = new DefaultLineMapper<>();
// DelimitedLineTokenizer defaults to comma as its delimiter
lineMapper.setLineTokenizer(new DelimitedLineTokenizer());
lineMapper.setFieldSetMapper(new PlayerFieldSetMapper());
itemReader.setLineMapper(lineMapper);
itemReader.open(new ExecutionContext());
Player player = itemReader.read();
```

> [!note] 行为
> **每次调用 `read` 从文件中的每一行返回一个新的 `Player` 对象。当到达文件末尾时，返回 `null`。**

##### Mapping Fields by Name（p119）

> [!note] 额外功能
> **`DelimitedLineTokenizer` 和 `FixedLengthTokenizer` 都允许一项额外功能，它类似于 JDBC `ResultSet` 的功能**：
> **可以把字段的名称注入这两个 `LineTokenizer` 实现之一，以提高映射函数的可读性。**

**第一步：把平面文件中所有字段的列名注入 tokenizer**：

```java
tokenizer.setNames(new String[] {"ID", "lastName", "firstName", "position", "birthYear", "debutYear"});
```

**第二步：`FieldSetMapper` 按名称使用这些信息**：

```java
public class PlayerMapper implements FieldSetMapper<Player> {
    public Player mapFieldSet(FieldSet fs) {
        if (fs == null) {
            return null;
        }
        Player player = new Player();
        player.setID(fs.readString("ID"));
        player.setLastName(fs.readString("lastName"));
        player.setFirstName(fs.readString("firstName"));
        player.setPosition(fs.readString("position"));
        player.setDebutYear(fs.readInt("debutYear"));
        player.setBirthYear(fs.readInt("birthYear"));
        return player;
    }
}
```

##### Automapping FieldSets to Domain Objects（p120）

> [!note] 动机
> **对许多人来说，必须写一个特定的 `FieldSetMapper` 与「为 `JdbcTemplate` 写一个特定的 `RowMapper`」一样麻烦。**
> **Spring Batch 通过提供一个「通过使用 JavaBean 规范，把字段名与对象上的 setter 匹配来自动映射字段」的 `FieldSetMapper` 使这变得更容易。**

**XML 配置 `BeanWrapperFieldSetMapper`**：

```xml
<bean id="fieldSetMapper"
      class="org.springframework.batch.item.file.mapping.BeanWrapperFieldSetMapper">
    <property name="prototypeBeanName" value="player" />
</bean>

<bean id="player"
      class="org.springframework.batch.sample.domain.Player"
      scope="prototype" />
```

**Java 配置**：

```java
@Bean
public FieldSetMapper fieldSetMapper() {
    BeanWrapperFieldSetMapper fieldSetMapper = new BeanWrapperFieldSetMapper();
    fieldSetMapper.setPrototypeBeanName("player");
    return fieldSetMapper;
}

@Bean
@Scope("prototype")
public Player player() {
    return new Player();
}
```

> [!warning] 为什么必须 prototype 作用域
> **对于 `FieldSet` 中的每个条目，mapper 会在 `Player` 对象的一个新实例上寻找对应的 setter** —— **正因如此，prototype scope 是必需的**。
> 查找方式**与 Spring 容器查找匹配属性名的 setter 的方式相同**。
> **`FieldSet` 中每个可用字段都被映射，并返回结果 `Player` 对象，无需任何代码。**

##### Fixed Length File Formats（p120）

> [!note] 背景
> **到目前为止只详细讨论了分隔符文件。然而，它们只代表文件读取图景的一半。许多使用平面文件的组织使用定长（fixed length）格式。**

**示例定长文件**：

```
UK21341EAH4121131.11customer1
UK21341EAH4221232.11customer2
UK21341EAH4321333.11customer3
UK21341EAH4421434.11customer4
UK21341EAH4521535.11customer5
```

**虽然这看起来像一个大字段，它实际上代表 4 个不同的字段**：

| # | 字段 | 含义 | 长度 |
|---|---|---|---|
| 1 | ISIN | 被订购物品的唯一标识符 | **12** 字符 |
| 2 | Quantity | 被订购物品的数量 | **3** 字符 |
| 3 | Price | 物品价格 | **5** 字符 |
| 4 | Customer | 订购该物品的客户 ID | **9** 字符 |

**配置 `FixedLengthLineTokenizer` 时，这些长度中的每一个都必须以 ranges（区间）的形式提供。**

**XML**：

```xml
<bean id="fixedLengthLineTokenizer"
      class="org.springframework.batch.item.file.transform.FixedLengthTokenizer">
    <property name="names" value="ISIN,Quantity,Price,Customer" />
    <property name="columns" value="1-12, 13-15, 16-20, 21-29" />
</bean>
```

**Java**：

```java
@Bean
public FixedLengthTokenizer fixedLengthTokenizer() {
    FixedLengthTokenizer tokenizer = new FixedLengthTokenizer();
    tokenizer.setNames("ISIN", "Quantity", "Price", "Customer");
    tokenizer.setColumns(new Range(1, 12),
                        new Range(13, 15),
                        new Range(16, 20),
                        new Range(21, 29));
    return tokenizer;
}
```

> [!note] 关键优势
> **因为 `FixedLengthLineTokenizer` 使用的 `LineTokenizer` 接口与前面讨论的相同，它返回的 `FieldSet` 与「使用了分隔符」时相同。**
> → **这让处理其输出时可以使用相同的方法**，例如使用 `BeanWrapperFieldSetMapper`。

> [!tip] 原文 NOTE
> **支持前述 ranges 语法，需要在 `ApplicationContext` 中配置一个专门的属性编辑器 `RangeArrayPropertyEditor`。**
> **不过，在使用 batch namespace 的 `ApplicationContext` 中，这个 bean 会被自动声明。**

##### Multiple Record Types within a Single File（p122）

> [!note] 打破的前提假设
> **到目前为止所有的文件读取示例都做了一个关键的简化假设：文件中的所有记录都具有相同的格式。**
> **然而情况可能并非总是如此** —— **一个文件含有不同格式的记录、需要以不同方式 tokenize 并映射到不同对象，这是非常常见的。**

**示例文件**：

```
USER;Smith;Peter;;T;20014539;F
LINEA;1044391041ABC037.49G201XX1383.12H
LINEB;2134776319DEF422.99M005LI
```

| 记录类型 | 映射到 | 说明 |
|---|---|---|
| `"USER"` | `User` 对象 | — |
| `"LINEA"` | `Line` 对象 | **比 LINEB 有更多信息** |
| `"LINEB"` | `Line` 对象 | — |

> [!note] 问题
> **`ItemReader` 逐行读取每一行，但我们必须指定不同的 `LineTokenizer` 和 `FieldSetMapper` 对象，以便 `ItemWriter` 接收到正确的 items。**
> **`PatternMatchingCompositeLineMapper` 通过允许配置「pattern → LineTokenizer」和「pattern → FieldSetMapper」的 map，使这变得容易。**

**XML**：

```xml
<bean id="orderFileLineMapper"
      class="org.spr...PatternMatchingCompositeLineMapper">
    <property name="tokenizers">
        <map>
            <entry key="USER*" value-ref="userTokenizer" />
            <entry key="LINEA*" value-ref="lineATokenizer" />
            <entry key="LINEB*" value-ref="lineBTokenizer" />
        </map>
    </property>
    <property name="fieldSetMappers">
        <map>
            <entry key="USER*" value-ref="userFieldSetMapper" />
            <entry key="LINE*" value-ref="lineFieldSetMapper" />
        </map>
    </property>
</bean>
```

**Java**：

```java
@Bean
public PatternMatchingCompositeLineMapper orderFileLineMapper() {
    PatternMatchingCompositeLineMapper lineMapper =
        new PatternMatchingCompositeLineMapper();
    Map<String, LineTokenizer> tokenizers = new HashMap<>(3);
    tokenizers.put("USER*", userTokenizer());
    tokenizers.put("LINEA*", lineATokenizer());
    tokenizers.put("LINEB*", lineBTokenizer());
    lineMapper.setTokenizers(tokenizers);

    Map<String, FieldSetMapper> mappers = new HashMap<>(2);
    mappers.put("USER*", userFieldSetMapper());
    mappers.put("LINE*", lineFieldSetMapper());   // LINEA 与 LINEB 共用
    lineMapper.setFieldSetMappers(mappers);
    return lineMapper;
}
```

> [!note] 本例要点
> **`"LINEA"` 和 `"LINEB"` 有各自的 `LineTokenizer` 实例，但它们使用同一个 `FieldSetMapper`。**

**`PatternMatcher` 的通配符规则**：

- `PatternMatchingCompositeLineMapper` 使用 **`PatternMatcher#match` 方法**来为每一行选择正确的 delegate。
- **`PatternMatcher` 允许两个具有特殊含义的通配符**：

| 字符 | 含义 |
|---|---|
| **`?`**（问号） | 匹配**恰好一个**字符 |
| **`*`**（星号） | 匹配**零个或多个**字符 |

> [!warning] 三条匹配规则（高频考点）
> 1. **在上述配置中，所有 pattern 都以星号结尾，这使它们实际上成为行的前缀（prefixes）。**
> 2. **`PatternMatcher` 总是匹配「可能的最具体的 pattern」，而不管配置中的顺序。**
>    → **所以如果 `"LINE*"` 和 `"LINEA*"` 都被列为 pattern，`"LINEA"` 会匹配 `"LINEA*"`，而 `"LINEB"` 会匹配 `"LINE*"`。**
> 3. **此外，一个单独的星号（`"*"`）可以作为默认值，匹配任何未被其它 pattern 匹配的行。**

```xml
<!-- XML：默认兜底 -->
<entry key="*" value-ref="defaultLineTokenizer" />
```

```java
// Java：默认兜底
tokenizers.put("*", defaultLineTokenizer());
```

> [!note] 其它
> - **还有一个 `PatternMatchingCompositeLineTokenizer`，可单独用于 tokenization。**
> - **平面文件中「每条记录跨多行」也很常见** —— 处理这种情况需要**更复杂的策略**；**该常见模式的演示可在 `multiLineRecords` sample 中找到**。

##### Exception Handling in Flat Files（p124）

> [!note] 背景
> **有许多场景下 tokenizing 一行可能导致抛出异常。许多平面文件并不完美，含有格式不正确的记录。**
> **许多用户选择跳过这些错误行，同时记录该问题、原始行和行号。**
> **这些日志可以稍后被人工检查，或被另一个批处理作业检查。**
> 为此，**Spring Batch 提供了一个用于处理解析异常的异常层次结构**：

| 异常 | 抛出者 | 含义 |
|---|---|---|
| **`FlatFileParseException`** | **由 `FlatFileItemReader` 在尝试读取文件时遇到任何错误时抛出** | 读文件时出错 |
| **`FlatFileFormatException`** | **由 `LineTokenizer` 接口的实现抛出** | 表示 **tokenizing 时遇到的更具体的错误** |

###### IncorrectTokenCountException（p124）

> [!note] 触发条件
> **`DelimitedLineTokenizer` 和 `FixedLengthTokenizer` 都能够指定「可用于创建 `FieldSet` 的列名」。**
> **然而，如果列名的数量与「tokenizing 一行时发现的列数」不匹配，则 `FieldSet` 无法被创建，并抛出 `IncorrectTokenCountException`** —— 它**含有遇到的 token 数与期望的 token 数**。

```java
tokenizer.setNames(new String[] {"A", "B", "C", "D"});
try {
    tokenizer.tokenize("a,b,c");
}
catch (IncorrectTokenCountException e) {
    assertEquals(4, e.getExpectedCount());   // 期望 4
    assertEquals(3, e.getActualCount());     // 实际 3
}
```

###### IncorrectLineLengthException（p125）

> [!note] 触发条件
> **以定长格式格式化的文件在解析时有额外要求**：**与分隔符格式不同，每一列都必须严格遵守其预定义宽度。**
> **如果行的总长度不等于该列的最宽值，就会抛出异常。**

```java
tokenizer.setColumns(new Range[] { new Range(1, 5),
                                   new Range(6, 10),
                                   new Range(11, 15) });
try {
    tokenizer.tokenize("12345");
    fail("Expected IncorrectLineLengthException");
}
catch (IncorrectLineLengthException ex) {
    assertEquals(15, ex.getExpectedLength());   // 期望长度 15
    assertEquals(5, ex.getActualLength());      // 实际长度 5
}
```

> [!note] 设计理由
> **上述 tokenizer 配置的区间是 1-5、6-10 和 11-15。因此该行的总长度是 15。** 然而上例中传入了长度为 5 的行，导致抛出 `IncorrectLineLengthException`。
> **在这里抛异常（而不是只映射第一列）** 允许**该行的处理更早失败，并且带有比「在 `FieldSetMapper` 中尝试读入第 2 列时失败」更多的信息**。

> [!warning] 关闭长度校验
> **然而，有些场景下行的长度并不总是恒定的。为此，可以通过 `'strict'` 属性关闭行长度校验**：

```java
tokenizer.setColumns(new Range[] { new Range(1, 5), new Range(6, 10) });
tokenizer.setStrict(false);
FieldSet tokens = tokenizer.tokenize("12345");
assertEquals("12345", tokens.readString(0));
assertEquals("", tokens.readString(1));      // 剩余值为空 token
```

> [!note] 效果
> **该设置告诉 tokenizer 在 tokenizing 该行时不强制行长度。** 现在 **`FieldSet` 被正确创建并返回**，但**它对剩余的值只包含空 tokens（empty tokens）**。

#### 6.5.3 FlatFileItemWriter（p126）

> [!note] 问题域
> **写出到平面文件与「从文件读入」必须克服的问题和议题是相同的。**
> **一个 step 必须能够以事务方式写出分隔符或定长格式。**

##### LineAggregator（p126）

> [!note] 类比
> **就像需要 `LineTokenizer` 接口来把一个 item 变成一个 `String` 一样，文件写出必须有办法把多个字段聚合为一个用于写入文件的单一字符串。**
> 在 Spring Batch 中，这就是 **`LineAggregator`**：

```java
public interface LineAggregator<T> {
    public String aggregate(T item);
}
```

> [!note] 与 `LineTokenizer` 的关系（必背对照）
> | 接口 | 输入 | 输出 |
> |---|---|---|
> | `LineTokenizer` | `String`（一行） | `FieldSet` |
> | **`LineAggregator`** | **一个 item** | **`String`** |
>
> **`LineAggregator` 是 `LineTokenizer` 的逻辑对立面（logical opposite）。**

##### PassThroughLineAggregator

**`LineAggregator` 接口最基本的实现**，它**假定对象已经是一个字符串，或者其字符串表示对于写出来说是可以接受的**：

```java
public class PassThroughLineAggregator<T> implements LineAggregator<T> {
    public String aggregate(T item) {
        return item.toString();
    }
}
```

> [!note] 适用场景
> **如果需要直接控制字符串的创建，但同时需要 `FlatFileItemWriter` 的优势（如事务与重启支持），上述实现会很有用。**

##### Simplified File Writing Example（p126）

**写出的基本流程**：
1. **要被写出的对象被传给 `LineAggregator` 以获得一个 `String`**；
2. **返回的 `String` 被写到所配置的文件中。**

**`FlatFileItemWriter` 中的代码片段**：

```java
public void write(T item) throws Exception {
    write(lineAggregator.aggregate(item) + LINE_SEPARATOR);
}
```

**XML 配置**：

```xml
<bean id="itemWriter" class="org.spr...FlatFileItemWriter">
    <property name="resource" value="file:target/test-outputs/output.txt" />
    <property name="lineAggregator">
        <bean class="org.spr...PassThroughLineAggregator"/>
    </property>
</bean>
```

**Java 配置**：

```java
@Bean
public FlatFileItemWriter itemWriter() {
    return  new FlatFileItemWriterBuilder<Foo>()
                    .name("itemWriter")
                    .resource(new FileSystemResource("target/test-outputs/output.txt"))
                    .lineAggregator(new PassThroughLineAggregator<>())
                    .build();
}
```

##### FieldExtractor（p127）

> [!note] 为什么需要
> **上述示例对于「写出到文件」的最基本用途可能有用。然而，`FlatFileItemWriter` 的大多数用户都有一个需要被写出的领域对象，因此必须被转换为一行。**

**文件读取的三个步骤（回顾）**：
1. 从文件读取一行；
2. 把该行传入 `LineTokenizer#tokenize()` 方法以取回一个 `FieldSet`；
3. 把从 tokenizing 返回的 `FieldSet` 传给 `FieldSetMapper`，从 `ItemReader#read()` 方法返回结果。

**文件写出有类似但相反的步骤**：
1. **把待写出的 item 传给 writer**；
2. **把 item 上的字段转换为一个数组**；
3. **把结果数组聚合为一行**。

> [!note] 关键
> **因为框架没有办法知道对象中哪些字段需要被写出，必须编写一个 `FieldExtractor` 来完成「把 item 变成数组」的任务**：

```java
public interface FieldExtractor<T> {
    Object[] extract(T item);
}
```

> [!note] 契约
> **`FieldExtractor` 接口的实现应从所提供对象的字段创建一个数组**，该数组**随后可被写出，元素之间带分隔符，或作为定宽行的一部分**。

###### PassThroughFieldExtractor（p127）

> [!note] 适用场景
> **有许多情况需要写出一个集合，例如 array、`Collection` 或 `FieldSet`。**
> **从这些集合类型之一"提取"一个数组非常简单 —— 只要把该集合转换为数组即可。**
> → 因此**在这种场景下应使用 `PassThroughFieldExtractor`**。
>
> **应当注意：如果传入的对象不是集合类型，那么 `PassThroughFieldExtractor` 会返回一个「仅包含待提取 item」的数组**。

###### BeanWrapperFieldExtractor（p128）

> [!note] 动机
> **就像文件读取一节中描述的 `BeanWrapperFieldSetMapper` 一样，通常更可取的是「配置如何把一个领域对象转换为一个对象数组」，而不是自己编写转换。**
> **`BeanWrapperFieldExtractor` 提供这一功能**：

```java
BeanWrapperFieldExtractor<Name> extractor = new BeanWrapperFieldExtractor<>();
extractor.setNames(new String[] { "first", "last", "born" });
String first = "Alan";
String last = "Turing";
int born = 1912;
Name n = new Name(first, last, born);
Object[] values = extractor.extract(n);
assertEquals(first, values[0]);
assertEquals(last, values[1]);
assertEquals(born, values[2]);
```

> [!note] 要点
> **该 extractor 实现只有一个必需属性：要映射的字段的名称。**
> **正如 `BeanWrapperFieldSetMapper` 需要字段名来把 `FieldSet` 上的字段映射到所提供对象上的 setter 一样，`BeanWrapperFieldExtractor` 需要名称来映射到 getter 以创建对象数组。**
> **值得注意的是：名称的顺序决定了数组中字段的顺序。**

##### Delimited File Writing Example（p129）

**领域对象**：

```java
public class CustomerCredit {
    private int id;
    private String name;
    private BigDecimal credit;
    //getters and setters removed for clarity
}
```

**XML 配置（手工组装 `DelimitedLineAggregator` + `BeanWrapperFieldExtractor`）**：

```xml
<bean id="itemWriter" class="org.springframework.batch.item.file.FlatFileItemWriter">
    <property name="resource" ref="outputResource" />
    <property name="lineAggregator">
        <bean class="org.spr...DelimitedLineAggregator">
            <property name="delimiter" value=","/>
            <property name="fieldExtractor">
                <bean class="org.spr...BeanWrapperFieldExtractor">
                    <property name="names" value="name,credit"/>
                </bean>
            </property>
        </bean>
    </property>
</bean>
```

**Java 配置（手工组装）**：

```java
@Bean
public FlatFileItemWriter<CustomerCredit> itemWriter(Resource outputResource) throws Exception {
    BeanWrapperFieldExtractor<CustomerCredit> fieldExtractor = new BeanWrapperFieldExtractor<>();
    fieldExtractor.setNames(new String[] {"name", "credit"});
    fieldExtractor.afterPropertiesSet();

    DelimitedLineAggregator<CustomerCredit> lineAggregator = new DelimitedLineAggregator<>();
    lineAggregator.setDelimiter(",");
    lineAggregator.setFieldExtractor(fieldExtractor);

    return new FlatFileItemWriterBuilder<CustomerCredit>()
                .name("customerCreditWriter")
                .resource(outputResource)
                .lineAggregator(lineAggregator)
                .build();
}
```

**Java 配置（Builder 简化版 —— 推荐）**：

```java
@Bean
public FlatFileItemWriter<CustomerCredit> itemWriter(Resource outputResource) throws Exception {
    return new FlatFileItemWriterBuilder<CustomerCredit>()
                .name("customerCreditWriter")
                .resource(outputResource)
                .delimited()                                   // 自动创建 Extractor + Aggregator
                .delimiter("|")
                .names(new String[] {"name", "credit"})
                .build();
}
```

> [!note] 效果
> **上例中使用本章前面描述的 `BeanWrapperFieldExtractor` 把 `CustomerCredit` 中的 `name` 和 `credit` 字段变成一个对象数组，然后以逗号分隔写出各字段。**
> 也可以使用 **`FlatFileItemWriterBuilder.DelimitedBuilder`** 自动创建 `BeanWrapperFieldExtractor` 与 `DelimitedLineAggregator`。

##### Fixed Width File Writing Example（p130）

> [!note] 定宽（fixed width）格式
> **分隔符并不是唯一的平面文件格式类型。许多人更愿意为每列使用一个设定好的宽度来界定字段，这通常被称为 'fixed width'。**
> **Spring Batch 在文件写出中通过 `FormatterLineAggregator` 支持这一点。**

**XML**：

```xml
<bean id="itemWriter" class="org.springframework.batch.item.file.FlatFileItemWriter">
    <property name="resource" ref="outputResource" />
    <property name="lineAggregator">
        <bean class="org.spr...FormatterLineAggregator">
            <property name="fieldExtractor">
                <bean class="org.spr...BeanWrapperFieldExtractor">
                    <property name="names" value="name,credit" />
                </bean>
            </property>
            <property name="format" value="%-9s%-2.0f" />
        </bean>
    </property>
</bean>
```

**Java（手工组装）**：

```java
@Bean
public FlatFileItemWriter<CustomerCredit> itemWriter(Resource outputResource) throws Exception {
    BeanWrapperFieldExtractor<CustomerCredit> fieldExtractor = new BeanWrapperFieldExtractor<>();
    fieldExtractor.setNames(new String[] {"name", "credit"});
    fieldExtractor.afterPropertiesSet();

    FormatterLineAggregator<CustomerCredit> lineAggregator = new FormatterLineAggregator<>();
    lineAggregator.setFormat("%-9s%-2.0f");
    lineAggregator.setFieldExtractor(fieldExtractor);

    return new FlatFileItemWriterBuilder<CustomerCredit>()
                .name("customerCreditWriter")
                .resource(outputResource)
                .lineAggregator(lineAggregator)
                .build();
}
```

**Java（Builder 简化版）**：

```java
@Bean
public FlatFileItemWriter<CustomerCredit> itemWriter(Resource outputResource) throws Exception {
    return new FlatFileItemWriterBuilder<CustomerCredit>()
                .name("customerCreditWriter")
                .resource(outputResource)
                .formatted()
                .format("%-9s%-2.0f")
                .names(new String[] {"name", "credit"})
                .build();
}
```

> [!note] format 属性的底层
> **上述示例中唯一新的是 `format` 属性的值 `%-9s%-2.0f`。**
> **其底层实现是使用「作为 Java 5 的一部分加入的同一个 `Formatter`」构建的。**
> **Java `Formatter` 基于 C 编程语言的 `printf` 功能。** 关于如何配置 formatter 的大部分细节可在 **`Formatter` 的 Javadoc** 中找到。

##### Handling File Creation（p132）

> [!note] reader 的简单契约
> **`FlatFileItemReader` 与文件资源的关系非常简单**：**当 reader 被初始化时，它打开该文件（如果它存在），如果不存在则抛出异常。**

> [!warning] writer 却不那么简单（高频考点）
> **乍一看，似乎 `FlatFileItemWriter` 应该存在类似的直接契约：如果文件已存在就抛异常，如果不存在就创建它并开始写。**
> **然而，潜在地重启一个 Job 会导致问题。**
>
> | 场景 | 期望契约 |
> |---|---|
> | **首次运行** | 文件存在 → 抛异常；不存在 → 创建并开始写 |
> | **正常重启场景** | **契约是反过来的**：**文件存在 → 从最后已知的良好位置继续写；不存在 → 抛异常** |
>
> **但如果这个 job 的文件名总是相同的呢？**
> **在这种情况下，你会想要「如果文件存在就删除它」，除非这是一次重启。**
>
> → **由于这种可能性，`FlatFileItemWriter` 含有属性 `shouldDeleteIfExists`。**
> **把该属性设为 `true` 会导致「当 writer 被打开时，同名的已存在文件被删除」。**

### 6.6 XML Item Readers and Writers（p132）

> [!abstract] 本节主线
> **Spring Batch 为「读取 XML 记录并把它们映射到 Java 对象」以及「把 Java 对象写出为 XML 记录」都提供了事务性基础设施。**

> [!warning] 流式 XML 的约束（原文 NOTE，必背）
> **StAX API 被用于 I/O**，因为**其它标准 XML 解析 API 不符合批处理的要求**：
> | API | 为什么不合适 |
> |---|---|
> | **DOM** | **一次性把整个输入加载到内存中** |
> | **SAX** | **通过只允许用户提供回调来控制解析过程** |

> [!note] XML 处理与文件读写的概念差异
> **在 XML 处理中，取代「需要被 tokenize 的记录行（`FieldSet` 实例）」的是：假定一个 XML 资源是「对应于各条记录的 'fragments'（片段）的集合」**（见 Figure 18. XML Input）。

> [!info] 建议复习原书图表：第 133 页 - Figure 18. XML Input
> 展示一个 XML 资源被切成若干「fragment」；上例中 **'trade' 标签被定义为 'root element'**，**`<trade>` 与 `</trade>` 之间的一切都被视为一个 'fragment'**；
> **核心结论：XML 处理的单位是「根元素围起来的片段」，不是「行」——这是与平面文件最本质的区别。**

> [!note] OXM 绑定
> **Spring Batch 使用 Object/XML Mapping（OXM）把 fragments 绑定到对象。**
> **然而，Spring Batch 并不绑定于任何特定的 XML 绑定技术。**
> **典型用法是委托给 Spring OXM**，它为**最流行的 OXM 技术**提供**统一的抽象**。
> **对 Spring OXM 的依赖是可选的** —— 可以**选择实现 Spring Batch 特定的接口**。

> [!info] 建议复习原书图表：第 133 页 - Figure 19. OXM Binding
> 展示 Spring Batch ↔ Spring OXM ↔ 各种 OXM 技术（JAXB、Castor、XStream、JiBX、XMLBeans 等）的委托关系；
> **核心结论：Spring Batch 只依赖「OXM 抽象」，具体绑定技术可插拔——这正是「不绑定任何特定 XML 绑定技术」的实现方式。**

#### 6.6.1 StaxEventItemReader（p134）

**`StaxEventItemReader` 的配置提供了「处理来自 XML 输入流的记录」的典型设置。**

**待处理的 XML 记录示例**：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<records>
    <trade xmlns="https://springframework.org/batch/sample/io/oxm/domain">
        <isin>XYZ0001</isin>
        <quantity>5</quantity>
        <price>11.39</price>
        <customer>Customer1</customer>
    </trade>
    <trade xmlns="https://springframework.org/batch/sample/io/oxm/domain">
        <isin>XYZ0002</isin>
        <quantity>2</quantity>
        <price>72.99</price>
        <customer>Customer2c</customer>
    </trade>
    <trade xmlns="https://springframework.org/batch/sample/io/oxm/domain">
        <isin>XYZ0003</isin>
        <quantity>9</quantity>
        <price>99.99</price>
        <customer>Customer3</customer>
    </trade>
</records>
```

**要处理这些 XML 记录，需要以下三样**：

| 要素 | 说明 |
|---|---|
| **Root Element Name** | **构成待映射对象的 fragment 的根元素的名称**。示例配置中用值 **`trade`** 演示 |
| **Resource** | 代表**待读文件**的一个 Spring `Resource` |
| **Unmarshaller** | **由 Spring OXM 提供的 unmarshalling 设施**，用于**把 XML fragment 映射到一个对象** |

**XML 配置**：

```xml
<bean id="itemReader" class="org.springframework.batch.item.xml.StaxEventItemReader">
    <property name="fragmentRootElementName" value="trade" />
    <property name="resource" value="org/springframework/batch/item/xml/domain/trades.xml" />
    <property name="unmarshaller" ref="tradeMarshaller" />
</bean>
```

**Java 配置**：

```java
@Bean
public StaxEventItemReader itemReader() {
    return new StaxEventItemReaderBuilder<Trade>()
            .name("itemReader")
            .resource(new FileSystemResource("org/springframework/batch/item/xml/domain/trades.xml"))
            .addFragmentRootElements("trade")
            .unmarshaller(tradeMarshaller())
            .build();
}
```

> [!note] XStreamMarshaller 的 alias 机制（原文解释）
> 本例选择了 **`XStreamMarshaller`**，它接受**一个以 map 形式传入的 alias**：
> - **第一个 key 和 value 是 fragment 的名称（即一个根元素）与要绑定的对象类型**；
> - 然后，**类似于 `FieldSet`，映射到对象类型内字段的其它元素的名称被描述为 map 中的 key/value 对**。
>
> 在配置文件中，可以**使用 Spring 配置工具来描述所需的 alias**。

**XML 描述 alias**：

```xml
<bean id="tradeMarshaller"
      class="org.springframework.oxm.xstream.XStreamMarshaller">
    <property name="aliases">
        <util:map id="aliases">
            <entry key="trade"
                   value="org.springframework.batch.sample.domain.trade.Trade" />
            <entry key="price" value="java.math.BigDecimal" />
            <entry key="isin" value="java.lang.String" />
            <entry key="customer" value="java.lang.String" />
            <entry key="quantity" value="java.lang.Long" />
        </util:map>
    </property>
</bean>
```

**Java 描述 alias**：

```java
@Bean
public XStreamMarshaller tradeMarshaller() {
    Map<String, Class> aliases = new HashMap<>();
    aliases.put("trade", Trade.class);
    aliases.put("price", BigDecimal.class);
    aliases.put("isin", String.class);
    aliases.put("customer", String.class);
    aliases.put("quantity", Long.class);
    XStreamMarshaller marshaller = new XStreamMarshaller();
    marshaller.setAliases(aliases);
    return marshaller;
}
```

> [!note] 输入处理机制（原文描述）
> **在输入时，reader 读取 XML 资源，直到它识别出「一个新 fragment 即将开始」。**
> **默认情况下，reader 通过匹配元素名来识别一个新 fragment 即将开始。**
> **reader 从该 fragment 创建一个独立的 XML 文档，并把该文档传给一个 deserializer**（通常是 **Spring OXM `Unmarshaller` 的一个包装器**）**以把 XML 映射为一个 Java 对象。**

**完整的程序化等价代码**（原文给出的 Java 版总结）：

```java
StaxEventItemReader<Trade> xmlStaxEventItemReader = new StaxEventItemReader<>();
Resource resource = new ByteArrayResource(xmlResource.getBytes());
Map aliases = new HashMap();
aliases.put("trade","org.springframework.batch.sample.domain.trade.Trade");
aliases.put("price","java.math.BigDecimal");
aliases.put("customer","java.lang.String");
aliases.put("isin","java.lang.String");
aliases.put("quantity","java.lang.Long");
XStreamMarshaller unmarshaller = new XStreamMarshaller();
unmarshaller.setAliases(aliases);
xmlStaxEventItemReader.setUnmarshaller(unmarshaller);
xmlStaxEventItemReader.setResource(resource);
xmlStaxEventItemReader.setFragmentRootElementName("trade");
xmlStaxEventItemReader.open(new ExecutionContext());     // 必须先 open
boolean hasNext = true;
Trade trade = null;
while (hasNext) {
    trade = xmlStaxEventItemReader.read();
    if (trade == null) {
        hasNext = false;
    }
    else {
        System.out.println(trade);
    }
}
```

#### 6.6.2 StaxEventItemWriter（p137）

> [!note] 对称关系
> **输出与输入对称地工作。**
> **`StaxEventItemWriter` 需要一个 `Resource`、一个 `marshaller`、和一个 `rootTagName`。**
> **一个 Java 对象被传给一个 marshaller**（通常是**标准的 Spring OXM `Marshaller`**），后者**使用一个自定义 event writer 写到 `Resource`** —— 该 event writer **过滤掉 OXM 工具为每个 fragment 产生的 `StartDocument` 和 `EndDocument` 事件**。

**XML 配置**：

```xml
<bean id="itemWriter" class="org.springframework.batch.item.xml.StaxEventItemWriter">
    <property name="resource" ref="outputResource" />
    <property name="marshaller" ref="tradeMarshaller" />
    <property name="rootTagName" value="trade" />
    <property name="overwriteOutput" value="true" />
</bean>
```

**Java 配置**：

```java
@Bean
public StaxEventItemWriter itemWriter(Resource outputResource) {
    return new StaxEventItemWriterBuilder<Trade>()
            .name("tradesWriter")
            .marshaller(tradeMarshaller())
            .resource(outputResource)
            .rootTagName("trade")
            .overwriteOutput(true)
            .build();
}
```

> [!note] 属性说明
> 上述配置**设置了三个必需属性**，并设置了**可选的 `overwriteOutput=true` 属性** —— 该属性**在本章前面提到过**，用于**指定一个已存在的文件是否可以被覆盖**。

**复用与读取示例相同的 marshaller**：

```xml
<!-- XML -->
<bean id="customerCreditMarshaller"
      class="org.springframework.oxm.xstream.XStreamMarshaller">
    <property name="aliases">
        <util:map id="aliases">
            <entry key="customer"
                   value="org.springframework.batch.sample.domain.trade.Trade" />
            <entry key="price" value="java.math.BigDecimal" />
            <entry key="isin" value="java.lang.String" />
            <entry key="customer" value="java.lang.String" />
            <entry key="quantity" value="java.lang.Long" />
        </util:map>
    </property>
</bean>
```

```java
// Java
@Bean
public XStreamMarshaller customerCreditMarshaller() {
    XStreamMarshaller marshaller = new XStreamMarshaller();
    Map<String, Class> aliases = new HashMap<>();
    aliases.put("trade", Trade.class);
    aliases.put("price", BigDecimal.class);
    aliases.put("isin", String.class);
    aliases.put("customer", String.class);
    aliases.put("quantity", Long.class);
    marshaller.setAliases(aliases);
    return marshaller;
}
```

> [!warning] 原文笔误标注
> 上述 XML 示例的 `<util:map id="aliases">` 中，**第一个 entry 的 key 写作 `"customer"`（对应 `Trade` 类）**，而 Java 版对应位置写作 **`aliases.put("trade", Trade.class)`**。
> 两处不一致（XML 用 `customer`，Java 用 `trade`），且与 6.6.1 读取示例中的 `trade` 也不一致。此处如实标注原文矛盾。

**完整的程序化设置示例**：

```java
FileSystemResource resource = new FileSystemResource("data/outputFile.xml")
Map aliases = new HashMap();
aliases.put("trade","org.springframework.batch.sample.domain.trade.Trade");
aliases.put("price","java.math.BigDecimal");
aliases.put("customer","java.lang.String");
aliases.put("isin","java.lang.String");
aliases.put("quantity","java.lang.Long");
Marshaller marshaller = new XStreamMarshaller();
marshaller.setAliases(aliases);

StaxEventItemWriter staxItemWriter =
    new StaxEventItemWriterBuilder<Trade>()
                .name("tradesWriter")
                .marshaller(marshaller)
                .resource(resource)
                .rootTagName("trade")
                .overwriteOutput(true)
                .build();
staxItemWriter.afterPropertiesSet();
ExecutionContext executionContext = new ExecutionContext();
staxItemWriter.open(executionContext);          // 使用前必须 open
Trade trade = new Trade();
trade.setPrice(11.39);
trade.setIsin("XYZ0001");
trade.setQuantity(5L);
trade.setCustomer("Customer1");
staxItemWriter.write(trade);
```

### 6.7 JSON Item Readers And Writers（p140）

> [!note] 支持的 JSON 格式
> **Spring Batch 支持以如下格式读写 JSON 资源**：

```json
[
  {
    "isin": "123",
    "quantity": 1,
    "price": 1.2,
    "customer": "foo"
  },
  {
    "isin": "456",
    "quantity": 2,
    "price": 1.4,
    "customer": "bar"
  }
]
```

> [!note] 两条前提
> 1. **假定 JSON 资源是一个「对应于各条 item 的 JSON 对象的数组」。**
> 2. **Spring Batch 不绑定于任何特定的 JSON 库。**

#### 6.7.1 JsonItemReader（p141）

- **`JsonItemReader` 把 JSON 解析与绑定委托给 `org.springframework.batch.item.json.JsonObjectReader` 接口的实现。**
- **该接口旨在使用流式 API（streaming API）实现，以分块读取 JSON 对象。**
- **当前提供两个实现**：

| 实现 | 基于 |
|---|---|
| `org.springframework.batch.item.json.JacksonJsonObjectReader` | **Jackson** |
| `org.springframework.batch.item.json.GsonJsonObjectReader` | **Gson** |

**要处理 JSON 记录，需要两样**：

| 要素 | 说明 |
|---|---|
| `Resource` | 代表**待读 JSON 文件**的一个 Spring `Resource` |
| `JsonObjectReader` | 一个 JSON object reader，**用于解析 JSON 对象并把它们绑定到 items** |

```java
@Bean
public JsonItemReader<Trade> jsonItemReader() {
   return new JsonItemReaderBuilder<Trade>()
                .jsonObjectReader(new JacksonJsonObjectReader<>(Trade.class))
                .resource(new ClassPathResource("trades.json"))
                .name("tradeJsonItemReader")
                .build();
}
```

#### 6.7.2 JsonFileItemWriter（p142）

- **`JsonFileItemWriter` 把 items 的 marshalling 委托给 `org.springframework.batch.item.json.JsonObjectMarshaller` 接口。**
- **该接口的契约是：接受一个对象并把它 marshall 成一个 JSON `String`。**
- **当前提供两个实现**：

| 实现 | 基于 |
|---|---|
| `org.springframework.batch.item.json.JacksonJsonObjectMarshaller` | **Jackson** |
| `org.springframework.batch.item.json.GsonJsonObjectMarshaller` | **Gson** |

**要写出 JSON 记录，需要两样**：

| 要素 | 说明 |
|---|---|
| `Resource` | 代表**待写 JSON 文件**的一个 Spring `Resource` |
| `JsonObjectMarshaller` | 一个 JSON object marshaller，**用于把对象 marshall 为 JSON 格式** |

```java
@Bean
public JsonFileItemWriter<Trade> jsonFileItemWriter() {
   return new JsonFileItemWriterBuilder<Trade>()
                .jsonObjectMarshaller(new JacksonJsonObjectMarshaller<>())
                .resource(new ClassPathResource("trades.json"))
                .name("tradeJsonFileItemWriter")
                .build();
}
```

### 6.8 Multi-File Input（p142）

> [!note] 需求
> **在一个单独的 Step 中处理多个文件是一个常见需求。**
> **假定这些文件都具有相同的格式，`MultiResourceItemReader` 支持这种类型的输入，用于 XML 与平面文件处理。**

**示例目录内容**：

```
file-1.txt  file-2.txt  ignored.txt
```

`file-1.txt` 与 `file-2.txt` 格式相同，并且**出于业务原因应被一起处理**。可以使用 **`MultiResourceItemReader` 通过通配符读入这两个文件**。

**XML**：

```xml
<bean id="multiResourceReader" class="org.spr...MultiResourceItemReader">
    <property name="resources" value="classpath:data/input/file-*.txt" />
    <property name="delegate" ref="flatFileItemReader" />
</bean>
```

**Java**：

```java
@Bean
public MultiResourceItemReader multiResourceReader() {
    return new MultiResourceItemReaderBuilder<Foo>()
                    .delegate(flatFileItemReader())
                    .resources(resources())
                    .build();
}
```

> [!note] 说明
> **被引用的 delegate 是一个简单的 `FlatFileItemReader`。**
> **上述配置从两个文件读入输入，并处理回滚与重启场景。**

> [!warning] 重启时的隐患（原文明确警告）
> **应当注意：与任何 `ItemReader` 一样，添加额外的输入（在此情况下是一个文件）在重启时可能引发潜在问题。**
> **建议批处理作业使用它们自己独立的目录，直到成功完成。**

> [!tip] 原文 NOTE：资源排序
> **输入资源是通过使用 `MultiResourceItemReader#setComparator(Comparator)` 来排序的** —— 目的是**确保在重启场景中，资源顺序在多次作业运行之间被保持**。

### 6.9 Database（p143）

> [!note] 问题背景（必背）
> **与大多数企业应用风格一样，数据库是批处理的中央存储机制。**
> **然而，批处理与其它应用风格不同，原因在于系统必须处理的数据集的规模之大（the sheer size）。**
> **如果一条 SQL 语句返回 100 万行，那么 result set 很可能会把所有返回的结果保存在内存中，直到所有行都被读完。**
>
> **Spring Batch 为此问题提供两类解决方案**：
> 1. **Cursor-based `ItemReader` Implementations**（基于游标）
> 2. **Paging `ItemReader` Implementations**（基于分页）

#### 6.9.1 Cursor-based ItemReader Implementations（p143）

> [!note] 为什么 cursor 是默认选择
> **使用数据库游标通常是大多数批处理开发者的默认做法**，因为**它是数据库对「'streaming' 关系型数据」这一问题的解决方案**。
> **Java `ResultSet` 类本质上是一个面向对象的操作游标的机制** —— **`ResultSet` 维护一个指向当前数据行的游标，调用 `next` 会把该游标移动到下一行。**

**Spring Batch 的 cursor-based `ItemReader` 实现的行为**：
1. **在初始化时打开一个游标**；
2. **每次调用 `read` 把游标向前移动一行**，返回**一个可被用于处理的已映射对象**；
3. **随后调用 `close` 方法以确保所有资源被释放。**

> [!warning] 与 `JdbcTemplate` 的关键差异（高频考点）
> **Spring core 的 `JdbcTemplate` 通过使用回调模式（callback pattern）绕开了这个问题** —— 它**完整映射 `ResultSet` 中的所有行并在把控制权返回给方法调用者之前关闭**。
> **然而，在批处理中，这必须等到 step 完成。**

> [!info] 建议复习原书图表：第 143 页 - Figure 20. Cursor Example
> 该图以 `FOO` 表（三列：`ID`、`NAME`、`BAR`）为例：选中 **ID 大于 1 且小于 7** 的所有行，**把游标的起点（第 1 行）放在 ID 2 上**；再次调用 `read()` 把游标移到下一行（ID 为 3 的 Foo）；
> **核心结论：每次 read 的结果在读取之后就被写出，使对象可被垃圾回收（假定没有实例变量持有对它们的引用）——这正是「流式」带来的内存优势。**
> 原文还提示：**虽然示例使用 SQL（因为 SQL 如此广为人知），但任何技术都可以实现这一基本做法。**

##### JdbcCursorItemReader（p144）

**`JdbcCursorItemReader` 是 cursor 技术的 JDBC 实现。它直接使用 `ResultSet`，需要一条 SQL 语句针对从 `DataSource` 获得的连接来运行。**

**示例数据库 schema**：

```sql
CREATE TABLE CUSTOMER (
   ID BIGINT IDENTITY PRIMARY KEY,
   NAME VARCHAR(45),
   CREDIT FLOAT
);
```

**`RowMapper` 实现**：

```java
public class CustomerCreditRowMapper implements RowMapper<CustomerCredit> {
    public static final String ID_COLUMN = "id";
    public static final String NAME_COLUMN = "name";
    public static final String CREDIT_COLUMN = "credit";

    public CustomerCredit mapRow(ResultSet rs, int rowNum) throws SQLException {
        CustomerCredit customerCredit = new CustomerCredit();
        customerCredit.setId(rs.getInt(ID_COLUMN));
        customerCredit.setName(rs.getString(NAME_COLUMN));
        customerCredit.setCredit(rs.getBigDecimal(CREDIT_COLUMN));
        return customerCredit;
    }
}
```

**对比：`JdbcTemplate` 方式**（假定 `CUSTOMER` 表有 **1,000 行**）：

```java
// For simplicity sake, assume a dataSource has already been obtained
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
List customerCredits = jdbcTemplate.query("SELECT ID, NAME, CREDIT from CUSTOMER",
                                         new CustomerCreditRowMapper());
```

> [!note] 对比结果
> 运行上述代码片段后，**`customerCredits` 列表包含 1,000 个 `CustomerCredit` 对象**。
> 在 `query` 方法中：**从 `DataSource` 获取一个连接、针对它运行所提供的 SQL、并对 `ResultSet` 中的每一行调用 `mapRow` 方法。**

**对比：`JdbcCursorItemReader` 方式**：

```java
JdbcCursorItemReader itemReader = new JdbcCursorItemReader();
itemReader.setDataSource(dataSource);
itemReader.setSql("SELECT ID, NAME, CREDIT from CUSTOMER");
itemReader.setRowMapper(new CustomerCreditRowMapper());
int counter = 0;
ExecutionContext executionContext = new ExecutionContext();
itemReader.open(executionContext);
Object customerCredit = new Object();
while(customerCredit != null){
    customerCredit = itemReader.read();
    counter++;
}
itemReader.close();
```

> [!note] 结果对比（原文强调）
> 运行上述代码片段后，**counter 等于 1,000**。
> **如果上面的代码把返回的 `customerCredit` 放进一个列表，结果会与 `JdbcTemplate` 示例完全相同。**
>
> **但 `ItemReader` 的巨大优势在于：它允许 items 被 'streamed'（流式处理）。**
> **可以调用一次 `read` 方法，该 item 可以被一个 `ItemWriter` 写出，然后用 `read` 获取下一个 item。**
> **这允许 item 的读取与写入以 'chunks' 方式完成并周期性地提交，而这正是高性能批处理的精髓（the essence of high performance batch processing）。**
> **此外，它很容易被配置以注入到一个 Spring Batch `Step` 中。**

**注入到 Step —— XML**：

```xml
<bean id="itemReader" class="org.spr...JdbcCursorItemReader">
    <property name="dataSource" ref="dataSource"/>
    <property name="sql" value="select ID, NAME, CREDIT from CUSTOMER"/>
    <property name="rowMapper">
        <bean class="org.springframework.batch.sample.domain.CustomerCreditRowMapper"/>
    </property>
</bean>
```

**注入到 Step —— Java**：

```java
@Bean
public JdbcCursorItemReader<CustomerCredit> itemReader() {
    return new JdbcCursorItemReaderBuilder<CustomerCredit>()
            .dataSource(this.dataSource)
            .name("creditReader")
            .sql("select ID, NAME, CREDIT from CUSTOMER")
            .rowMapper(new CustomerCreditRowMapper())
            .build();
}
```

**Table 16. JdbcCursorItemReader Properties（Additional Properties，逐条不折叠）**：

| 属性 | 说明 |
|---|---|
| **`ignoreWarnings`** | 决定 **`SQLWarnings` 是被记录日志还是导致异常**。**默认是 `true`（意味着警告被记录日志）** |
| **`fetchSize`** | 给 JDBC driver 一个**提示**：**当 `ItemReader` 使用的 `ResultSet` 对象需要更多行时，应该从数据库 fetch 多少行**。**默认不给出提示** |
| **`maxRows`** | 设置**底层 `ResultSet` 在任何时候可以持有的最大行数**的上限 |
| **`queryTimeout`** | 设置 **driver 等待一个 `Statement` 对象运行的秒数**。**如果超过该限制，抛出 `DataAccessException`**（详情查阅 driver 厂商文档） |
| **`verifyCursorPosition`** | **因为 `ItemReader` 持有的同一个 `ResultSet` 被传给了 `RowMapper`，用户有可能自己调用 `ResultSet.next()`，这可能引起 reader 内部计数的问题。**<br>**把该值设为 `true` 会导致：如果 `RowMapper` 调用之后游标位置与调用之前不同，就抛出异常** |
| **`saveState`** | 指示**reader 的状态是否应被保存在 `ItemStream#update(ExecutionContext)` 所提供的 `ExecutionContext` 中**。**默认是 `true`**（另见 6.11 "Preventing State Persistence"） |
| **`driverSupportsAbsolute`** | 指示 **JDBC driver 是否支持在 `ResultSet` 上设置绝对行**。**建议对支持 `ResultSet.absolute()` 的 JDBC driver 把它设为 `true`**，因为**它可能提高性能，尤其是在处理大数据集时 step 失败的情况下**。**默认为 `false`** |
| **`setUseSharedExtendedConnection`** | 指示**用于游标的连接是否应被所有其它处理使用，从而共享同一个事务**。<br>**如果设为 `false`，则游标用它自己的连接打开，并且不参与为 step 处理其余部分启动的任何事务。**<br>**如果设为 `true`，则必须把 `DataSource` 包装在一个 `ExtendedConnectionDataSourceProxy` 中**，以**防止连接在每次提交后被关闭和释放**。<br>**当把该选项设为 `true` 时，用于打开游标的 statement 会同时以 `'READ_ONLY'` 和 `'HOLD_CURSORS_OVER_COMMIT'` 选项创建** —— 这**允许在 step 处理中执行的事务开始与提交期间保持游标打开**。<br>**要使用此特性，需要一个支持它的数据库和一个支持 JDBC 3.0 或更高版本的 JDBC driver。默认为 `false`。** |

> [!warning] `driverSupportsAbsolute` 与 `setUseSharedExtendedConnection` 默认都是 `false`
> 两者都是**默认关闭的性能/功能开关**，需要显式打开。特别是 `setUseSharedExtendedConnection=true` 时**必须配合 `ExtendedConnectionDataSourceProxy`**，否则游标会失效。

##### HibernateCursorItemReader（p148）

> [!note] 背景
> **正如普通 Spring 用户要做出「是否使用 ORM 解决方案」的重要决定（这影响他们使用 `JdbcTemplate` 还是 `HibernateTemplate`）一样，Spring Batch 用户也有同样的选择。**
> **`HibernateCursorItemReader` 是 cursor 技术的 Hibernate 实现。**
>
> **Hibernate 在批处理中的使用一直颇有争议（fairly controversial）。这在很大程度上是因为 Hibernate 最初是为支持在线应用风格而开发的。**
> **然而，这并不意味着它不能被用于批处理。**

> [!tip] 解决之道：StatelessSession
> **解决这个问题最简单的方法是使用 `StatelessSession` 而不是标准 session。**
> **这移除了 Hibernate 所采用的全部缓存（caching）与脏检查（dirty checking）** —— 而这些**在批处理场景中可能引发问题**。
> 更多关于 stateless 与普通 hibernate session 之间差异的信息，参见**你所使用 hibernate 版本的文档**。

- **`HibernateCursorItemReader` 允许声明一条 HQL 语句并传入一个 `SessionFactory`**，它会**以与 `JdbcCursorItemReader` 相同的基本方式，每次调用 `read` 返回一个 item**。

```java
HibernateCursorItemReader itemReader = new HibernateCursorItemReader();
itemReader.setQueryString("from CustomerCredit");
// For simplicity sake, assume sessionFactory already obtained.
itemReader.setSessionFactory(sessionFactory);
itemReader.setUseStatelessSession(true);
int counter = 0;
ExecutionContext executionContext = new ExecutionContext();
itemReader.open(executionContext);
Object customerCredit = new Object();
while(customerCredit != null){
    customerCredit = itemReader.read();
    counter++;
}
itemReader.close();
```

> [!note] 要点
> - **假定已为 `Customer` 表正确创建了 hibernate mapping 文件**，这个配置好的 `ItemReader` **以与 `JdbcCursorItemReader` 所描述的完全相同的方式返回 `CustomerCredit` 对象**。
> - **`'useStatelessSession'` 属性默认为 `true`**，但这里显式写出是为了**引起注意：可以打开或关闭它**。
> - **同样值得注意的是：底层游标的 fetch size 可以用 `setFetchSize` 属性设置。**
> - **与 `JdbcCursorItemReader` 一样，配置也很直接。**

**XML**：

```xml
<bean id="itemReader"
      class="org.springframework.batch.item.database.HibernateCursorItemReader">
    <property name="sessionFactory" ref="sessionFactory" />
    <property name="queryString" value="from CustomerCredit" />
</bean>
```

**Java**：

```java
@Bean
public HibernateCursorItemReader itemReader(SessionFactory sessionFactory) {
    return new HibernateCursorItemReaderBuilder<CustomerCredit>()
            .name("creditReader")
            .sessionFactory(sessionFactory)
            .queryString("from CustomerCredit")
            .build();
}
```

##### StoredProcedureItemReader（p149）

- **有时有必要通过使用存储过程来获取游标数据。**
- **`StoredProcedureItemReader` 的工作方式类似于 `JdbcCursorItemReader`**，区别在于：**它不是运行一条查询来获取游标，而是运行一个返回游标的存储过程。**

**存储过程返回游标的三种方式**：

| # | 方式 | 使用的数据库 |
|---|---|---|
| 1 | **作为一个返回的 `ResultSet`** | **SQL Server、Sybase、DB2、Derby、MySQL** |
| 2 | **作为一个 out 参数返回的 ref-cursor** | **Oracle、PostgreSQL** |
| 3 | **作为存储过程函数调用的返回值** | — |

**方式 1（返回 ResultSet）配置**：

```xml
<!-- XML -->
<bean id="reader" class="o.s.batch.item.database.StoredProcedureItemReader">
    <property name="dataSource" ref="dataSource"/>
    <property name="procedureName" value="sp_customer_credit"/>
    <property name="rowMapper">
        <bean class="org.springframework.batch.sample.domain.CustomerCreditRowMapper"/>
    </property>
</bean>
```

```java
// Java
@Bean
public StoredProcedureItemReader reader(DataSource dataSource) {
    StoredProcedureItemReader reader = new StoredProcedureItemReader();
    reader.setDataSource(dataSource);
    reader.setProcedureName("sp_customer_credit");
    reader.setRowMapper(new CustomerCreditRowMapper());
    return reader;
}
```

**方式 2（ref-cursor 作为 out 参数）配置 —— 需要提供「返回的 ref-cursor 所在的 out 参数的位置」**：

```xml
<!-- XML：第一个参数是 ref-cursor -->
<bean id="reader" class="o.s.batch.item.database.StoredProcedureItemReader">
    <property name="dataSource" ref="dataSource"/>
    <property name="procedureName" value="sp_customer_credit"/>
    <property name="refCursorPosition" value="1"/>
    <property name="rowMapper">
        <bean class="org.springframework.batch.sample.domain.CustomerCreditRowMapper"/>
    </property>
</bean>
```

```java
// Java
@Bean
public StoredProcedureItemReader reader(DataSource dataSource) {
    StoredProcedureItemReader reader = new StoredProcedureItemReader();
    reader.setDataSource(dataSource);
    reader.setProcedureName("sp_customer_credit");
    reader.setRowMapper(new CustomerCreditRowMapper());
    reader.setRefCursorPosition(1);
    return reader;
}
```

**方式 3（游标来自存储函数）—— 需要把属性 `"function"` 设为 `true`（默认为 `false`）**：

```xml
<!-- XML -->
<bean id="reader" class="o.s.batch.item.database.StoredProcedureItemReader">
    <property name="dataSource" ref="dataSource"/>
    <property name="procedureName" value="sp_customer_credit"/>
    <property name="function" value="true"/>
    <property name="rowMapper">
        <bean class="org.springframework.batch.sample.domain.CustomerCreditRowMapper"/>
    </property>
</bean>
```

```java
// Java
@Bean
public StoredProcedureItemReader reader(DataSource dataSource) {
    StoredProcedureItemReader reader = new StoredProcedureItemReader();
    reader.setDataSource(dataSource);
    reader.setProcedureName("sp_customer_credit");
    reader.setRowMapper(new CustomerCreditRowMapper());
    reader.setFunction(true);
    return reader;
}
```

> [!note] 共同点
> **在所有这些情况下，我们都需要定义一个 `RowMapper`，以及一个 `DataSource` 和实际的过程名。**
> **如果存储过程或函数接受入参，那么它们必须通过使用 `parameters` 属性来声明和设置。**

**带参数的示例（Oracle，声明三个参数）**：
> **第一个是返回 ref-cursor 的 out 参数，第二和第三个是接受 `INTEGER` 类型值的 in 参数。**

```xml
<!-- XML -->
<bean id="reader" class="o.s.batch.item.database.StoredProcedureItemReader">
    <property name="dataSource" ref="dataSource"/>
    <property name="procedureName" value="spring.cursor_func"/>
    <property name="parameters">
        <list>
            <bean class="org.springframework.jdbc.core.SqlOutParameter">
                <constructor-arg index="0" value="newid"/>
                <constructor-arg index="1">
                    <util:constant static-field="oracle.jdbc.OracleTypes.CURSOR"/>
                </constructor-arg>
            </bean>
            <bean class="org.springframework.jdbc.core.SqlParameter">
                <constructor-arg index="0" value="amount"/>
                <constructor-arg index="1">
                    <util:constant static-field="java.sql.Types.INTEGER"/>
                </constructor-arg>
            </bean>
            <bean class="org.springframework.jdbc.core.SqlParameter">
                <constructor-arg index="0" value="custid"/>
                <constructor-arg index="1">
                    <util:constant static-field="java.sql.Types.INTEGER"/>
                </constructor-arg>
            </bean>
        </list>
    </property>
    <property name="refCursorPosition" value="1"/>
    <property name="rowMapper" ref="rowMapper"/>
    <property name="preparedStatementSetter" ref="parameterSetter"/>
</bean>
```

```java
// Java
@Bean
public StoredProcedureItemReader reader(DataSource dataSource) {
    List<SqlParameter> parameters = new ArrayList<>();
    parameters.add(new SqlOutParameter("newId", OracleTypes.CURSOR));
    parameters.add(new SqlParameter("amount", Types.INTEGER));
    parameters.add(new SqlParameter("custId", Types.INTEGER));
    StoredProcedureItemReader reader = new StoredProcedureItemReader();
    reader.setDataSource(dataSource);
    reader.setProcedureName("spring.cursor_func");
    reader.setParameters(parameters);
    reader.setRefCursorPosition(1);
    reader.setRowMapper(rowMapper());
    reader.setPreparedStatementSetter(parameterSetter());
    return reader;
}
```

> [!note] 补充
> **除参数声明之外，还需要指定一个 `PreparedStatementSetter` 实现来为调用设置参数值。** 这与上面 `JdbcCursorItemReader` 的工作方式相同。
> **"Additional Properties" 中列出的所有附加属性也适用于 `StoredProcedureItemReader`。**

> [!warning] 原文笔误标注
> 上例 Java 代码中 `parameters.add(new SqlParameter("amount", Types.INTEGER);` 与下一行**缺少右括号**（应为 `Types.INTEGER));`）。此处如实标注原文的语法笔误。

#### 6.9.2 Paging ItemReader Implementations（p154）

> [!note] 原理
> **使用数据库游标的替代方案是运行多个查询，每个查询获取结果的一部分。**
> **我们把这一部分称为一个 page（页）。每个查询必须指定「起始行号」和「我们希望在该页中返回的行数」。**

##### JdbcPagingItemReader（p154）

- **`JdbcPagingItemReader` 是 paging `ItemReader` 的一个实现。**
- **它需要一个 `PagingQueryProvider`，负责提供用于「检索构成一页的行」的 SQL 查询。**
- **因为每个数据库都有自己提供分页支持的策略，所以我们需要为每种受支持的数据库类型使用不同的 `PagingQueryProvider`。**
- **还有 `SqlPagingQueryProviderFactoryBean`，它会自动检测正在使用的数据库并确定合适的 `PagingQueryProvider` 实现** —— 这**简化了配置，是推荐的最佳实践**。

> [!note] `SqlPagingQueryProviderFactoryBean` 的要求
> **它要求指定一个 select clause（select 子句）和一个 from clause（from 子句）**。
> **还可以提供一个可选的 where clause（where 子句）。**
> **这些子句与必需的 `sortKey` 一起被用来构建一条 SQL 语句。**

> [!warning] 关键约束（原文 NOTE，必背）
> **在 `sortKey` 上有一个唯一键约束（unique key constraint）是很重要的，以保证在多次执行之间不会有数据丢失。**

**行为**：**在 reader 被打开之后，它以与任何其它 `ItemReader` 相同的基本方式，每次调用 `read` 返回一个 item。当额外行被需要时，分页在幕后发生。**

**XML**：

```xml
<bean id="itemReader" class="org.spr...JdbcPagingItemReader">
    <property name="dataSource" ref="dataSource"/>
    <property name="queryProvider">
        <bean class="org.spr...SqlPagingQueryProviderFactoryBean">
            <property name="selectClause" value="select id, name, credit"/>
            <property name="fromClause" value="from customer"/>
            <property name="whereClause" value="where status=:status"/>
            <property name="sortKey" value="id"/>
        </bean>
    </property>
    <property name="parameterValues">
        <map>
            <entry key="status" value="NEW"/>
        </map>
    </property>
    <property name="pageSize" value="1000"/>
    <property name="rowMapper" ref="customerMapper"/>
</bean>
```

**Java**：

```java
@Bean
public JdbcPagingItemReader itemReader(DataSource dataSource, PagingQueryProvider queryProvider) {
    Map<String, Object> parameterValues = new HashMap<>();
    parameterValues.put("status", "NEW");
    return new JdbcPagingItemReaderBuilder<CustomerCredit>()
                        .name("creditReader")
                        .dataSource(dataSource)
                        .queryProvider(queryProvider)
                        .parameterValues(parameterValues)
                        .rowMapper(customerCreditMapper())
                        .pageSize(1000)
                        .build();
}

@Bean
public SqlPagingQueryProviderFactoryBean queryProvider() {
    SqlPagingQueryProviderFactoryBean provider = new SqlPagingQueryProviderFactoryBean();
    provider.setSelectClause("select id, name, credit");
    provider.setFromClause("from customer");
    provider.setWhereClause("where status=:status");
    provider.setSortKey("id");
    return provider;
}
```

> [!note] 属性说明
> - 这个配置好的 `ItemReader` **使用 `RowMapper` 返回 `CustomerCredit` 对象，而 `RowMapper` 必须被指定**。
> - **`'pageSize'` 属性决定「每次运行查询时从数据库读取的实体数」。**
> - **`'parameterValues'` 属性可用于为查询指定一个参数值的 `Map`。**
>   - **如果在 where 子句中使用命名参数（named parameters），则每个条目的 key 应匹配该命名参数的名称**；
>   - **如果使用传统的 `'?'` 占位符，则每个条目的 key 应是该占位符的编号，从 1 开始。**

##### JpaPagingItemReader（p156）

> [!note] 为什么 JPA 只能用分页
> **JPA 没有类似于 Hibernate `StatelessSession` 的概念，因此我们必须使用 JPA 规范提供的其它特性。**
> **由于 JPA 支持分页，在使用 JPA 做批处理时，这是一个自然的选择。**

**核心机制**：**在每一页被读取之后，实体变为 detached（游离态），并且持久化上下文（persistence context）被清空**，以**允许这些实体在该页被处理后被垃圾回收**。

- **`JpaPagingItemReader` 允许声明一条 JPQL 语句并传入一个 `EntityManagerFactory`。**
- **然后它以与任何其它 `ItemReader` 相同的基本方式，每次调用 `read` 返回一个 item。当需要额外实体时，分页在幕后发生。**

**XML**：

```xml
<bean id="itemReader" class="org.spr...JpaPagingItemReader">
    <property name="entityManagerFactory" ref="entityManagerFactory"/>
    <property name="queryString" value="select c from CustomerCredit c"/>
    <property name="pageSize" value="1000"/>
</bean>
```

**Java**：

```java
@Bean
public JpaPagingItemReader itemReader() {
    return new JpaPagingItemReaderBuilder<CustomerCredit>()
                        .name("creditReader")
                        .entityManagerFactory(entityManagerFactory())
                        .queryString("select c from CustomerCredit c")
                        .pageSize(1000)
                        .build();
}
```

> [!note] 说明
> **假定 `CustomerCredit` 对象具有正确的 JPA 注解或 ORM 映射文件**，这个配置好的 `ItemReader` **以与上面 `JdbcPagingItemReader` 所描述的完全相同的方式返回 `CustomerCredit` 对象**。
> **`'pageSize'` 属性决定每次查询执行时从数据库读取的实体数。**

> [!tip] Cursor vs Paging 选型对照
> | 维度 | Cursor-based | Paging |
> |---|---|---|
> | 机制 | 一次查询、一个游标，逐行 forward | 多次查询，每次取一页 |
> | 连接要求 | 游标需要**长期持有连接**（可配 `setUseSharedExtendedConnection`） | 每次查询独立，**不需要长期连接** |
> | 重启状态 | 保存当前行位置（如 row ID） | 保存 `sortKey` 位置 |
> | 数据一致性风险 | 游标基于查询时刻快照 | 若数据在分页期间被修改，可能**漏读/重读** → 故要求 `sortKey` 唯一 |
> | JPA 场景 | 不适用（无 StatelessSession 概念） | **首选** |

#### 6.9.3 Database ItemWriters（p157）

> [!note] 为什么数据库没有专门的 `ItemWriter`（核心问答）
> **虽然平面文件和 XML 文件都有特定的 `ItemWriter` 实例，但在数据库世界中并没有确切的等价物。**
> **这是因为事务提供了所有需要的功能。**
>
> **文件之所以需要 `ItemWriter` 实现，是因为它们必须表现得「好像是事务性的」** —— **跟踪已写出的 items，并在适当时机 flushing 或 clearing**。
> **数据库不需要这个功能，因为写操作已经包含在一个事务中。**
>
> → **用户可以创建自己的、实现 `ItemWriter` 接口的 DAO，或使用一个「为通用处理关注点而编写的」自定义 `ItemWriter`。无论哪种方式，它们都应该能无问题地工作。**

> [!warning] 需要注意的一点：批量输出（batching）带来的错误与性能问题
> **需要注意的一件事是「通过批处理输出所提供的性能与错误处理能力」。**
> **这在使用 hibernate 作为 `ItemWriter` 时最常见，但在使用 JDBC batch mode 时也可能有同样的问题。**
>
> **批处理数据库输出本身并没有固有的缺陷**（假定我们小心地 flush 且数据中没有错误）。
> **然而，写出时的任何错误都可能造成困惑** —— 因为**没有办法知道是哪个单独的 item 导致了异常，甚至无法知道是否有某个单独的 item 负有责任**。

> [!info] 建议复习原书图表：第 157 页 - Figure 21. Error On Flush
> 展示「items 在被写出之前被缓冲，任何错误直到提交前 buffer 被 flush 时才抛出」；
> **核心结论（原文举例）：假设每个 chunk 写 20 个 item，第 15 个抛出 `DataIntegrityViolationException`。就 Step 而言，所有 20 个 item 都被成功写出，因为在它们真正被写出之前无法知道发生了错误。一旦调用 `Session#flush()`，buffer 被清空并触发异常 —— 此时 Step 无能为力，事务必须回滚。**

> [!info] 建议复习原书图表：第 158 页 - Figure 22. Error On Write
> 展示「每次写都 flush」的替代方案；
> **核心结论：在 batched 场景中无法知道是哪个 item 造成问题（整个 buffer 都在被写出时发生了失败）。唯一解决此问题的方法是「在每个 item 之后 flush」。**

> [!warning] 实践准则（原文明确给出）
> **这是一个常见用例，尤其是在使用 Hibernate 时，`ItemWriter` 实现的简单准则是：在每次调用 `write()` 时 flush。**
> **这样做允许 items 被可靠地跳过（skipped reliably）** —— **Spring Batch 在内部负责「发生错误后对 `ItemWriter` 调用的粒度」。**
> 常规情况下，该异常可能导致该 item 被跳过（取决于 skip/retry policies），然后它不再被再次写出；但在 batched 场景中却做不到。

### 6.10 Reusing Existing Services（p159）

> [!note] 背景
> **批处理系统经常与其它应用风格结合使用。最常见的是在线系统，但它也可能支持集成、甚至厚客户端应用 —— 通过搬运每种应用风格所需的批量数据。**
> 因此，**许多用户希望在他们的批处理作业中复用已有的 DAO 或其它服务**，这是常见的。
> **Spring 容器本身通过允许注入任何必要的类，使这相当容易。**
> **然而，可能存在这样的情况：已有的服务需要充当 `ItemReader` 或 `ItemWriter`** —— 要么是为了**满足另一个 Spring Batch 类的依赖**，要么是因为**它确实是某个 step 的主要 `ItemReader`**。
> **为每个需要包装的服务编写一个 adapter 类是相当简单的，但因为这是一个如此常见的关注点，Spring Batch 提供了实现：`ItemReaderAdapter` 和 `ItemWriterAdapter`。**
> **这两个类都通过调用委托模式（delegate pattern）来实现标准的 Spring 方法，并且设置起来相当简单。**

**`ItemReaderAdapter`**：

```xml
<!-- XML -->
<bean id="itemReader" class="org.springframework.batch.item.adapter.ItemReaderAdapter">
    <property name="targetObject" ref="fooService" />
    <property name="targetMethod" value="generateFoo" />
</bean>
<bean id="fooService" class="org.springframework.batch.item.sample.FooService" />
```

```java
// Java
@Bean
public ItemReaderAdapter itemReader() {
    ItemReaderAdapter reader = new ItemReaderAdapter();
    reader.setTargetObject(fooService());
    reader.setTargetMethod("generateFoo");
    return reader;
}

@Bean
public FooService fooService() {
    return new FooService();
}
```

> [!warning] 关键契约（必背）
> **需要注意的重要一点是：`targetMethod` 的契约必须与 `read` 的契约相同**：
> - **当耗尽时，它返回 `null`**；
> - **否则，它返回一个 `Object`**。
>
> **其它任何行为都会使框架无法知道处理应该何时结束** —— **导致无限循环或不正确的失败，取决于 `ItemWriter` 的实现。**

**`ItemWriterAdapter`**：

```xml
<!-- XML -->
<bean id="itemWriter" class="org.springframework.batch.item.adapter.ItemWriterAdapter">
    <property name="targetObject" ref="fooService" />
    <property name="targetMethod" value="processFoo" />
</bean>
<bean id="fooService" class="org.springframework.batch.item.sample.FooService" />
```

```java
// Java
@Bean
public ItemWriterAdapter itemWriter() {
    ItemWriterAdapter writer = new ItemWriterAdapter();
    writer.setTargetObject(fooService());
    writer.setTargetMethod("processFoo");
    return writer;
}

@Bean
public FooService fooService() {
    return new FooService();
}
```

### 6.11 Preventing State Persistence（p160）

> [!note] 默认行为
> **默认情况下，所有 `ItemReader` 和 `ItemWriter` 实现都会在 `ExecutionContext` 被提交之前，把它们当前的状态存储在其中。**
> **然而，这可能并不总是期望的行为。**

> [!tip] 典型反例：用 process indicator 让数据库 reader「可重跑（rerunnable）」
> **许多开发者选择通过使用一个 process indicator（处理指示器）来使他们的数据库 reader 'rerunnable'**：
> 1. **在输入数据上添加一个额外的列，以表明它是否已被处理**；
> 2. **当某条记录被读取（或写出）时，processed flag 从 `false` 翻转为 `true`**；
> 3. **SQL 语句随后可以在 where 子句中包含一条额外的语句**，例如 **`where PROCESSED_IND = false`** —— 从而**确保在重启的情况下只返回未处理的记录**。
>
> **在这种场景下，最好不要存储任何状态（例如当前行号），因为它在重启时是无关的。**
> **为此，所有 reader 和 writer 都包含 `'saveState'` 属性。**

**XML**：

```xml
<bean id="playerSummarizationSource" class="org.spr...JdbcCursorItemReader">
    <property name="dataSource" ref="dataSource" />
    <property name="rowMapper">
        <bean class="org.springframework.batch.sample.PlayerSummaryMapper" />
    </property>
    <property name="saveState" value="false" />
    <property name="sql">
        <value>
            SELECT games.player_id, games.year_no, SUM(COMPLETES),
            SUM(ATTEMPTS), SUM(PASSING_YARDS), SUM(PASSING_TD),
            SUM(INTERCEPTIONS), SUM(RUSHES), SUM(RUSH_YARDS),
            SUM(RECEPTIONS), SUM(RECEPTIONS_YARDS), SUM(TOTAL_TD)
            from games, players where players.player_id =
            games.player_id group by games.player_id, games.year_no
        </value>
    </property>
</bean>
```

**Java**：

```java
@Bean
public JdbcCursorItemReader playerSummarizationSource(DataSource dataSource) {
    return new JdbcCursorItemReaderBuilder<PlayerSummary>()
                .dataSource(dataSource)
                .rowMapper(new PlayerSummaryMapper())
                .saveState(false)          // 不写 ExecutionContext
                .sql("SELECT games.player_id, games.year_no, SUM(COMPLETES),"
                  + "SUM(ATTEMPTS), SUM(PASSING_YARDS), SUM(PASSING_TD),"
                  + "SUM(INTERCEPTIONS), SUM(RUSHES), SUM(RUSH_YARDS),"
                  + "SUM(RECEPTIONS), SUM(RECEPTIONS_YARDS), SUM(TOTAL_TD)"
                  + "from games, players where players.player_id ="
                  + "games.player_id group by games.player_id, games.year_no")
                .build();
}
```

> [!note] 效果
> **上述配置的 `ItemReader` 对于它所参与的任何执行，都不会在 `ExecutionContext` 中生成任何条目。**

### 6.12 Creating Custom ItemReaders and ItemWriters（p161）

> [!note] 本节定位
> 到目前为止，本章讨论了 Spring Batch 中读写的基本契约以及一些常见实现。**然而，这些都是相当通用的，有许多潜在场景可能没有被开箱即用的实现所覆盖。**
> **本节通过一个简单的例子，展示如何创建自定义 `ItemReader` 与 `ItemWriter` 实现，并正确实现它们的契约。**
> **`ItemReader` 还实现了 `ItemStream`，以说明如何使一个 reader 或 writer 可重启。**

#### 6.12.1 Custom ItemReader Example（p162）

**最基础的实现（只实现 `read`）**：

```java
public class CustomItemReader<T> implements ItemReader<T> {
    List<T> items;

    public CustomItemReader(List<T> items) {
        this.items = items;
    }

    public T read() throws Exception, UnexpectedInputException,
       NonTransientResourceException, ParseException {
        if (!items.isEmpty()) {
            return items.remove(0);
        }
        return null;      // 耗尽 -> 返回 null
    }
}
```

> [!note] 说明
> **上述类接受一个 items 列表并一次返回一个，把每个从列表中移除。当列表为空时，它返回 `null`，从而满足了 `ItemReader` 最基本的要求。**

**测试代码**：

```java
List<String> items = new ArrayList<>();
items.add("1");
items.add("2");
items.add("3");
ItemReader itemReader = new CustomItemReader<>(items);
assertEquals("1", itemReader.read());
assertEquals("2", itemReader.read());
assertEquals("3", itemReader.read());
assertNull(itemReader.read());
```

##### Making the ItemReader Restartable（p162）

> [!note] 问题
> **最后的挑战是使 `ItemReader` 可重启。目前，如果处理被中断并重新开始，`ItemReader` 必须从开头开始。**
> **这在许多场景中实际上是有效的，但有时更可取的是批处理作业能从中断处重启。**

> [!tip] 关键判据：stateful vs stateless（必背）
> **关键的判别标准通常是「该 reader 是有状态的还是无状态的」。**
> - **一个无状态（stateless）reader 不需要担心可重启性**；
> - **一个有状态（stateful）reader 则必须尝试在重启时重建其最后已知状态。**
>
> **为此，我们建议：如果可能，让自定义 reader 保持无状态，这样你就无需担心可重启性。**

**如果需要存储状态，则应使用 `ItemStream` 接口**：

```java
public class CustomItemReader<T> implements ItemReader<T>, ItemStream {
    List<T> items;
    int currentIndex = 0;
    private static final String CURRENT_INDEX = "current.index";

    public CustomItemReader(List<T> items) {
        this.items = items;
    }

    public T read() throws Exception, UnexpectedInputException,
        ParseException, NonTransientResourceException {
        if (currentIndex < items.size()) {
            return items.get(currentIndex++);
        }
        return null;
    }

    public void open(ExecutionContext executionContext) throws ItemStreamException {
        if (executionContext.containsKey(CURRENT_INDEX)) {
            // 重启：从上次保存的位置继续
            currentIndex = new Long(executionContext.getLong(CURRENT_INDEX)).intValue();
        }
        else {
            currentIndex = 0;
        }
    }

    public void update(ExecutionContext executionContext) throws ItemStreamException {
        executionContext.putLong(CURRENT_INDEX, new Long(currentIndex).longValue());
    }

    public void close() throws ItemStreamException {}
}
```

> [!note] 机制
> **在每次调用 `ItemStream` 的 `update` 方法时，`ItemReader` 的当前索引被存储在所提供的 `ExecutionContext` 中，key 为 `'current.index'`。**
> **当 `ItemStream` 的 `open` 方法被调用时，会检查 `ExecutionContext` 是否包含带有该 key 的条目。如果找到该 key，则把当前索引移动到那个位置。**

**验证代码（原文给出）**：

```java
ExecutionContext executionContext = new ExecutionContext();
((ItemStream)itemReader).open(executionContext);
assertEquals("1", itemReader.read());
((ItemStream)itemReader).update(executionContext);

List<String> items = new ArrayList<>();
items.add("1");
items.add("2");
items.add("3");
itemReader = new CustomItemReader<>(items);
((ItemStream)itemReader).open(executionContext);
assertEquals("2", itemReader.read());        // 从上次的位置继续
```

> [!note] 真实实现的复杂度
> **大多数 `ItemReader` 有复杂得多的重启逻辑。例如，`JdbcCursorItemReader` 会把「游标中最后被处理的行的 row ID」存储起来。**

> [!warning] `ExecutionContext` key 的命名坑（高频考点）
> **同样值得注意的是：在 `ExecutionContext` 中使用的 key 不应该太随意（should not be trivial）。**
> **这是因为「同一个 `ExecutionContext` 被一个 Step 内的所有 `ItemStream` 共用」。**
> - **多数情况下，简单地用类名作为 key 的前缀就足以保证唯一性**；
> - **但在罕见情况下，同一个 step 中使用了两个相同类型的 `ItemStream`（例如输出需要两个文件时），就需要一个更独特的名字。**
>
> → **为此，Spring Batch 的许多 `ItemReader` 和 `ItemWriter` 实现都有一个 `setName()` 属性，允许覆盖这个 key 名。**

#### 6.12.2 Custom ItemWriter Example（p164）

> [!note] 差异
> **实现一个自定义 `ItemWriter` 在许多方面与上面的 `ItemReader` 示例类似，但也有足够多的不同，值得单独举例。**
> **不过，添加可重启性本质上是相同的，因此本例中不涉及。**

```java
public class CustomItemWriter<T> implements ItemWriter<T> {
    List<T> output = TransactionAwareProxyFactory.createTransactionalList();

    public void write(Chunk<? extends T> items) throws Exception {
        output.addAll(items);
    }

    public List<T> getOutput() {
        return output;
    }
}
```

> [!note] 关键点
> 使用 **`TransactionAwareProxyFactory.createTransactionalList()`** 创建一个「事务感知」的 list —— 这样在回滚时写入会被撤销。

##### Making the ItemWriter Restartable（p165）

- **要使 `ItemWriter` 可重启，我们会遵循与 `ItemReader` 相同的过程：添加并实现 `ItemStream` 接口以同步 execution context。**
- **在本例中，我们可能需要统计已处理 items 的数量，并把它作为一个 footer record 添加。** 如果需要这样做，**可以在我们的 `ItemWriter` 中实现 `ItemStream`，以便当 stream 被重新打开时，该计数器能从 execution context 中被重建。**

> [!tip] 现实中的三种情形（原文总结）
> **在许多现实场景中，自定义 `ItemWriter` 也会委托给另一个本身就可重启的 writer**（例如**写到文件**时），
> **或者它写到一个事务性资源，因而不需要可重启，因为它是无状态的。**
>
> **当你有一个有状态的 writer 时，你大概应该确保同时实现 `ItemStream` 与 `ItemWriter`。**
> **还要记住：writer 的客户端需要知道该 `ItemStream`** —— 所以**你可能需要在配置中把它注册为一个 stream**（呼应 5.1.9 / 6.4）。

### 6.13 Item Reader and Writer Implementations（p165）

> [!note] 本节定位
> **在本节中，我们将向你介绍前面各节中尚未讨论过的 reader 和 writer。**

#### 6.13.1 Decorators（p165）

> [!note] 用途
> **在某些情况下，用户需要把专门的行为附加到一个已存在的 `ItemReader` 上。**
> **Spring Batch 提供了一些开箱即用的 decorators，可以为你的 `ItemReader` 与 `ItemWriter` 实现添加额外行为。**

**Spring Batch 包含以下 decorators**：

1. `SynchronizedItemStreamReader`
2. `SingleItemPeekableItemReader`
3. `SynchronizedItemStreamWriter`
4. `MultiResourceItemWriter`
5. `ClassifierCompositeItemWriter`
6. `ClassifierCompositeItemProcessor`

##### SynchronizedItemStreamReader

- **当使用一个非线程安全的 `ItemReader` 时，Spring Batch 提供 `SynchronizedItemStreamReader` decorator，可用于使该 `ItemReader` 线程安全。**
- Spring Batch 提供 **`SynchronizedItemStreamReaderBuilder`** 来构造实例。

##### SingleItemPeekableItemReader

- **Spring Batch 包含一个 decorator，它给 `ItemReader` 添加一个 `peek` 方法。**
- **这个 `peek` 方法让用户向前偷看一个 item。**
- **重复调用 `peek` 返回同一个 item，而这就是下一次 `read` 方法返回的 item。**
- Spring Batch 提供 **`SingleItemPeekableItemReaderBuilder`** 来构造实例。

> [!warning] 原文 NOTE：线程安全限制
> **`SingleItemPeekableItemReader` 的 `peek` 方法不是线程安全的**，因为**在多线程中不可能兑现这个 peek**。
> **只有偷看过（peeked）的线程之一会在下一次调用 `read` 时得到那个 item。**

##### SynchronizedItemStreamWriter

- **当使用一个非线程安全的 `ItemWriter` 时，Spring Batch 提供 `SynchronizedItemStreamWriter` decorator，可用于使该 `ItemWriter` 线程安全。**
- Spring Batch 提供 **`SynchronizedItemStreamWriterBuilder`**。

##### MultiResourceItemWriter

- **`MultiResourceItemWriter` 包装一个 `ResourceAwareItemWriterItemStream`，并在「当前资源中已写出的 items 数量超过 `itemCountLimitPerResource`」时创建一个新的输出资源。**
- Spring Batch 提供 **`MultiResourceItemWriterBuilder`**。

##### ClassifierCompositeItemWriter

- **`ClassifierCompositeItemWriter` 对每个 item 调用一组 `ItemWriter` 实现中的某一个**，基于**通过所提供的 `Classifier` 实现的 router pattern（路由模式）**。
- **如果所有 delegates 都是线程安全的，则该实现是线程安全的。**
- Spring Batch 提供 **`ClassifierCompositeItemWriterBuilder`**。

##### ClassifierCompositeItemProcessor

- **`ClassifierCompositeItemProcessor` 是一个 `ItemProcessor`，它调用一组 `ItemProcessor` 实现中的某一个**，基于**通过所提供的 `Classifier` 实现的 router pattern**。
- Spring Batch 提供 **`ClassifierCompositeItemProcessorBuilder`**。

#### 6.13.2 Messaging Readers And Writers（p166）

**Spring Batch 为常用消息系统提供以下 reader 与 writer**：

| 组件 | 说明 |
|---|---|
| **`AmqpItemReader`** | 一个 `ItemReader`，**使用 `AmqpTemplate` 从 exchange 接收或转换消息**。提供 `AmqpItemReaderBuilder` |
| **`AmqpItemWriter`** | 一个 `ItemWriter`，**使用 `AmqpTemplate` 把消息发送到 AMQP exchange**。**如果在所提供的 `AmqpTemplate` 中未指定名称，消息会被发送到 nameless exchange（无名 exchange）**。提供 `AmqpItemWriterBuilder` |
| **`JmsItemReader`** | JMS 的 `ItemReader`，**使用 `JmsTemplate`**。**该 template 应有一个 default destination（默认目的地），用于为 `read()` 方法提供 items**。提供 `JmsItemReaderBuilder` |
| **`JmsItemWriter`** | JMS 的 `ItemWriter`，**使用 `JmsTemplate`**。**该 template 应有一个 default destination，用于在 `write(List)` 中发送 items**。提供 `JmsItemWriterBuilder` |
| **`KafkaItemReader`** | Apache Kafka topic 的 `ItemReader`。**它可以被配置为从同一 topic 的多个分区读取消息**。**它把消息 offsets 存储在 execution context 中以支持重启能力**。提供 `KafkaItemReaderBuilder` |
| **`KafkaItemWriter`** | Apache Kafka 的 `ItemWriter`，**使用 `KafkaTemplate` 把事件发送到一个默认 topic**。提供 `KafkaItemWriterBuilder` |

> [!tip] 两个易被忽略的细节
> 1. **`AmqpItemWriter`** 在未指定 exchange 名时发往 **nameless exchange** —— 这是 AMQP 的默认直连语义。
> 2. **`KafkaItemReader` 把 offsets 存进 `ExecutionContext`** —— 这是它支持重启的关键（对应 6.11 的 `saveState` 机制）。

#### 6.13.3 Database Readers（p167）

**Spring Batch 提供以下数据库 reader**：

| 组件 | 说明 |
|---|---|
| **`Neo4jItemReader`** | 一个 `ItemReader`，**通过分页技术从图数据库 Neo4j 读取对象**。提供 `Neo4jItemReaderBuilder` |
| **`MongoItemReader`** | 一个 `ItemReader`，**通过分页技术从 MongoDB 读取 documents**。提供 `MongoItemReaderBuilder` |
| **`HibernateCursorItemReader`** | **一个 `ItemStreamReader`，构建在 Hibernate 之上用于读取数据库记录。它执行 HQL 查询，然后在初始化后，随着 `read()` 方法被调用而迭代 result set，依次返回一个对应于当前行的对象。** 提供 `HibernateCursorItemReaderBuilder` |
| **`HibernatePagingItemReader`** | 一个 `ItemReader`，**构建在 Hibernate 之上读取数据库记录，一次只读取固定数量的 items**。提供 `HibernatePagingItemReaderBuilder` |
| **`RepositoryItemReader`** | 一个 `ItemReader`，**通过使用 `PagingAndSortingRepository` 读取记录**。提供 `RepositoryItemReaderBuilder` |

#### 6.13.4 Database Writers（p168）

**Spring Batch 提供以下数据库 writer**：

| 组件 | 说明 |
|---|---|
| **`Neo4jItemWriter`** | 一个 `ItemWriter` 实现，**写入 Neo4j 数据库**。提供 `Neo4jItemWriterBuilder` |
| **`MongoItemWriter`** | 一个 `ItemWriter` 实现，**使用 Spring Data 的 `MongoOperations` 实现写入 MongoDB store**。提供 `MongoItemWriterBuilder` |
| **`RepositoryItemWriter`** | **Spring Data 的 `CrudRepository` 的一个 `ItemWriter` 包装器**。提供 `RepositoryItemWriterBuilder` |
| **`HibernateItemWriter`** | 一个 `ItemWriter`，**使用 Hibernate session 来保存或更新那些「不属于当前 Hibernate session」的实体**。提供 `HibernateItemWriterBuilder`（见下节） |

| **`JdbcBatchItemWriter`** | 一个 `ItemWriter`，**使用 `NamedParameterJdbcTemplate` 的批处理特性，为所提供的所有 items 执行一批 statements**。提供 `JdbcBatchItemWriterBuilder` |
| **`JpaItemWriter`** | 一个 `ItemWriter`，**使用 JPA `EntityManagerFactory` 来 merge 任何「不属于持久化上下文」的实体**。提供 `JpaItemWriterBuilder` |

> [!tip] 两个 writer 的语义差异
> - **`HibernateItemWriter`**：save or update **当前 Hibernate session 之外的**实体（用 Hibernate session）；
> - **`JpaItemWriter`**：**merge** 持久化上下文之外的实体（用 `EntityManagerFactory`）。
> 二者都不是 batch 语义 —— 真正的 JDBC 批处理要用 **`JdbcBatchItemWriter`**（注意 6.9.3 中 flush 粒度的问题）。

#### 6.13.5 Specialized Readers（p169）

| 组件 | 说明 |
|---|---|
| **`LdifReader`** | **从 `Resource` 读取 LDIF（LDAP Data Interchange Format）记录，解析它们，并每次执行 read 返回一个 `LdapAttribute` 对象**。提供 `LdifReaderBuilder` |
| **`MappingLdifReader`** | **从 `Resource` 读取 LDIF 记录，解析它们，然后把每条 LDIF 记录映射到一个 POJO（Plain Old Java Object）。每次 read 返回一个 POJO**。提供 `MappingLdifReaderBuilder` |
| **`AvroItemReader`** | **从 `Resource` 读取序列化的 Avro 数据。每次 read 返回「由一个 Java class 或 Avro Schema 所指定类型」的一个实例。该 reader 可被可选地配置为「输入是否内嵌 Avro schema」**。提供 `AvroItemReaderBuilder` |

> [!note] `LdifReader` vs `MappingLdifReader`
> 前者返回 **`LdapAttribute` 对象**（低层），后者返回 **POJO**（已映射）—— 与 `FieldSet` vs 领域对象的关系类似。

#### 6.13.6 Specialized Writers（p170）

| 组件 | 说明 |
|---|---|
| **`SimpleMailMessageItemWriter`** | 一个 **可以发送邮件**的 `ItemWriter`。**它把消息的真正发送委托给一个 `MailSender` 实例**。提供 `SimpleMailMessageItemWriterBuilder` |
| **`AvroItemWriter`** | **根据给定的 type 或 Schema，把 Java 对象序列化到一个 `WriteableResource`。该 writer 可被可选地配置为「是否在输出中内嵌 Avro schema」**。提供 `AvroItemWriterBuilder` |

#### 6.13.7 Specialized Processors（p170）

| 组件 | 说明 |
|---|---|
| **`ScriptItemProcessor`** | 一个 `ItemProcessor`，**把当前待处理的 item 传给所提供的脚本，并把脚本的结果作为该 processor 的返回值返回**。提供 `ScriptItemProcessorBuilder` |

> [!tip] 适用场景
> `ScriptItemProcessor` 适合「用脚本（如 Groovy/JS）做轻量转换」而不想写 Java 类的场景 —— 注意脚本的**执行开销**在大数据量下可能显著。

---

## 第 7 章 Item processing（p171）

> [!abstract] 本章主线
> **`ItemReader` 与 `ItemWriter` 接口各自都非常适合它们的特定任务，但如果你想在写出之前插入业务逻辑怎么办？**
> 一种选择是**组合模式（composite pattern）**：创建一个包含另一个 `ItemWriter` 的 `ItemWriter`，或包含另一个 `ItemReader` 的 `ItemReader`。
> **但如果只是想在 item 被真正写出之前"转换"它，你不必自己写 —— 只需修改 item 即可。为此 Spring Batch 提供了 `ItemProcessor` 接口。**
> 本章：组合/链式 processor（7.1）、**过滤记录**（7.2）、**校验输入**（7.3）、**容错与幂等**（7.4）。

**组合模式示例（在委托前后插入业务逻辑）**：

```java
public class CompositeItemWriter<T> implements ItemWriter<T> {
    ItemWriter<T> itemWriter;

    public CompositeItemWriter(ItemWriter<T> itemWriter) {
        this.itemWriter = itemWriter;
    }

    public void write(Chunk<? extends T> items) throws Exception {
        // Add business logic here
       itemWriter.write(items);
    }

    public void setDelegate(ItemWriter<T> itemWriter){
        this.itemWriter = itemWriter;
    }
}
```

> [!note] 组合模式的其它用途
> **上述类包含另一个 `ItemWriter`，在提供了一些业务逻辑之后委托给它。**
> **这个模式也可以很容易地用于 `ItemReader`** —— 例如**基于主 `ItemReader` 提供的输入去获取更多参考数据**。
> **当你需要自己控制对 `write` 的调用时，它也很有用。**

**`ItemProcessor` 接口**：

```java
public interface ItemProcessor<I, O> {
    O process(I item) throws Exception;
}
```

> [!note] 契约
> **一个 `ItemProcessor` 很简单：给定一个对象，转换它并返回另一个。**
> **所提供的对象可以是、也可以不是同一类型。**
> **重点在于：业务逻辑可以被应用在 `process` 中，而创建该逻辑完全取决于开发者。**
> **`ItemProcessor` 可以被直接装配进一个 step。**

**示例：把 `Foo` 转成 `Bar` 再写出**：

```java
public class Foo {}
public class Bar {
    public Bar(Foo foo) {}
}
public class FooProcessor implements ItemProcessor<Foo, Bar> {
    public Bar process(Foo foo) throws Exception {
        // Perform simple transformation, convert a Foo to a Bar
        return new Bar(foo);
    }
}
public class BarWriter implements ItemWriter<Bar> {
    public void write(Chunk<? extends Bar> bars) throws Exception {
        // write bars
    }
}
```

> [!note] 类型安全
> **上例中有一个名为 `Foo` 的类、一个名为 `Bar` 的类、和一个遵循 `ItemProcessor` 接口的 `FooProcessor` 类。**
> **转换很简单，但任何类型的转换都可以在这里完成。**
> **`BarWriter` 写 `Bar` 对象，如果提供了任何其它类型则抛出异常。类似地，如果提供的不是 `Foo`，`FooProcessor` 会抛出异常。**

**注入到 Step**：

```xml
<!-- XML -->
<job id="ioSampleJob">
   <step name="step1">
       <tasklet>
           <chunk reader="fooReader" processor="fooProcessor" writer="barWriter"
                  commit-interval="2"/>
       </tasklet>
   </step>
</job>
```

```java
// Java
@Bean
public Job ioSampleJob(JobRepository jobRepository) {
    return new JobBuilder("ioSampleJob", jobRepository)
                .start(step1())
                .build();
}

@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<Foo, Bar>chunk(2, transactionManager)   // 泛型：<输入类型, 输出类型>
                .reader(fooReader())
                .processor(fooProcessor())
                .writer(barWriter())
                .build();
}
```

> [!note] 关键差异（必背）
> **`ItemProcessor` 与 `ItemReader` 或 `ItemWriter` 的一个区别是：`ItemProcessor` 对于一个 Step 来说是可选的（optional）。**

### 7.1 Chaining ItemProcessors（p173）

> [!note] 需求
> **在许多场景中执行单个转换很有用，但如果你想把多个 `ItemProcessor` 实现"链接（chain）"在一起怎么办？**
> **你可以通过使用前面提到的组合模式来做到。**

**示例：Foo → Bar → Foobar 两级转换链**：

```java
public class Foo {}
public class Bar {
    public Bar(Foo foo) {}
}
public class Foobar {
    public Foobar(Bar bar) {}
}
public class FooProcessor implements ItemProcessor<Foo, Bar> {
    public Bar process(Foo foo) throws Exception {
        // Perform simple transformation, convert a Foo to a Bar
        return new Bar(foo);
    }
}
public class BarProcessor implements ItemProcessor<Bar, Foobar> {
    public Foobar process(Bar bar) throws Exception {
        return new Foobar(bar);
    }
}
public class FoobarWriter implements ItemWriter<Foobar>{
    public void write(Chunk<? extends Foobar> items) throws Exception {
        // write items
    }
}
```

**把 `FooProcessor` 与 `BarProcessor` "链接"起来得到结果 `Foobar`**：

```java
CompositeItemProcessor<Foo,Foobar> compositeProcessor =
                                     new CompositeItemProcessor<Foo,Foobar>();
List itemProcessors = new ArrayList();
itemProcessors.add(new FooProcessor());
itemProcessors.add(new BarProcessor());
compositeProcessor.setDelegates(itemProcessors);
```

**配置到 Step**：

```xml
<!-- XML -->
<job id="ioSampleJob">
   <step name="step1">
       <tasklet>
           <chunk reader="fooReader" processor="compositeItemProcessor" writer="foobarWriter"
                  commit-interval="2"/>
       </tasklet>
   </step>
</job>

<bean id="compositeItemProcessor"
      class="org.springframework.batch.item.support.CompositeItemProcessor">
    <property name="delegates">
        <list>
            <bean class="..FooProcessor" />
            <bean class="..BarProcessor" />
        </list>
    </property>
</bean>
```

```java
// Java
@Bean
public Job ioSampleJob(JobRepository jobRepository) {
    return new JobBuilder("ioSampleJob", jobRepository)
                .start(step1())
                .build();
}

@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<Foo, Foobar>chunk(2, transactionManager)
                .reader(fooReader())
                .processor(compositeProcessor())
                .writer(foobarWriter())
                .build();
}

@Bean
public CompositeItemProcessor compositeProcessor() {
    List<ItemProcessor> delegates = new ArrayList<>(2);
    delegates.add(new FooProcessor());
    delegates.add(new BarProcessor());
    CompositeItemProcessor processor = new CompositeItemProcessor();
    processor.setDelegates(delegates);
    return processor;
}
```

> [!warning] 链式顺序陷阱
> `delegates` 的**顺序决定转换链的顺序**（`FooProcessor` → `BarProcessor`）。
> 若顺序颠倒，类型不匹配会在运行期抛异常 —— 因为 `CompositeItemProcessor` 的泛型是 `<Foo, Foobar>`，中间类型由 delegate 顺序隐式决定。

### 7.2 Filtering Records（p176）

> [!abstract] 过滤 vs 跳过（高频考点，必背）
> **item processor 的一个典型用途是在记录被传给 `ItemWriter` 之前把它们过滤掉。**
> **过滤（Filtering）是一个与跳过（skipping）不同的动作**：
>
> | | 含义 | 触发方式 | 计数 |
> |---|---|---|---|
> | **Skipping（跳过）** | **表明一条记录是无效的（invalid）** | 抛异常 | `readSkipCount` / `processSkipCount` / `writeSkipCount` |
> | **Filtering（过滤）** | **表明一条记录不应被写出（should not be written）** | **`ItemProcessor` 返回 `null`** | `filterCount` |

> [!tip] 经典场景（原文举例）
> 考虑一个批处理作业读取一个**含有三种不同类型记录**的文件：**待插入记录、待更新记录、待删除记录**。
> **如果系统不支持记录删除**，我们**不希望把任何可删除记录发送给 `ItemWriter`**。
> **但是，由于这些记录实际上不是坏记录，我们希望把它们过滤掉（filter）而不是跳过（skip）。**
> **结果：`ItemWriter` 只接收到可插入和可更新的记录。**

> [!note] 机制
> **要过滤一条记录，可以从 `ItemProcessor` 返回 `null`。**
> **框架检测到结果是 `null`，并避免把该 item 添加到「被交付给 `ItemWriter` 的记录列表」中。**
> **从 `ItemProcessor` 抛出的异常会导致一次 skip。**

### 7.3 Validating Input（p177）

> [!note] 已有校验 vs 需要补的校验
> **ItemReaders 和 ItemWriters 一章讨论了解析输入的多种方法。每个主要实现都会在输入不是 "well formed"（格式良好）时抛出异常。**
>
> | 情况 | 行为 |
> |---|---|
> | `FixedLengthTokenizer` | **如果一段数据缺失则抛异常** |
> | 在 `RowMapper` 或 `FieldSetMapper` 中尝试访问**不存在**或**格式不同于预期**的索引 | **导致抛出异常** |
>
> **所有这类异常都在 `read` 返回之前被抛出。**
> **然而，它们并没有解决「返回的 item 是否有效」的问题。**
> **例如：如果其中一个字段是年龄，它不能为负数。它可能解析正确（因为它存在且是数字），但并不会引发异常。**

> [!note] Spring Batch 的做法
> **由于已经有大量的校验框架，Spring Batch 并不试图再提供一个。**
> **相反，它提供了一个简单的接口，称为 `Validator`，你可以用任意数量的框架来实现它**：

```java
public interface Validator<T> {
    void validate(T value) throws ValidationException;
}
```

> [!note] 契约
> **该契约是：如果对象无效则 `validate` 方法抛异常；如果有效则正常返回。**

**`ValidatingItemProcessor` 配置**：

```xml
<!-- XML -->
<bean class="org.springframework.batch.item.validator.ValidatingItemProcessor">
    <property name="validator" ref="validator" />
</bean>

<bean id="validator" class="org.springframework.batch.item.validator.SpringValidator">
    <property name="validator">
        <bean class="org.springframework.batch.sample.domain.trade.internal.validator.TradeValidator"/>
    </property>
</bean>
```

```java
// Java
@Bean
public ValidatingItemProcessor itemProcessor() {
    ValidatingItemProcessor processor = new ValidatingItemProcessor();
    processor.setValidator(validator());
    return processor;
}

@Bean
public SpringValidator validator() {
    SpringValidator validator = new SpringValidator();
    validator.setValidator(new TradeValidator());
    return validator;
}
```

**Bean Validation（JSR-303）方式：`BeanValidatingItemProcessor`**

对**用 Bean Validation API (JSR-303) 注解标注的** items 进行校验。例如：

```java
class Person {
    @NotEmpty
    private String name;

    public Person(String name) {
     this.name = name;
    }
    public String getName() {
     return name;
    }
    public void setName(String name) {
     this.name = name;
    }
}
```

```java
@Bean
public BeanValidatingItemProcessor<Person> beanValidatingItemProcessor() throws Exception {
    BeanValidatingItemProcessor<Person> beanValidatingItemProcessor = new BeanValidatingItemProcessor<>();
    beanValidatingItemProcessor.setFilter(true);     // true = 校验失败时过滤（返回 null），而非抛异常
    return beanValidatingItemProcessor;
}
```

> [!warning] `setFilter(true)` 的语义（重要）
> **`BeanValidatingItemProcessor#setFilter(true)`** 使校验不通过的 item **被过滤（filter）而非触发 skip**。
> → 这会**计入 `filterCount`**，且**不抛异常**，因此**不会消耗 skip-limit**。
> 若设为 `false`（默认），校验失败会抛异常 → 走 skip 逻辑（需配置 skip 规则，否则 step 失败）。

**注册方式**：**在你的应用上下文中声明一个 `BeanValidatingItemProcessor` bean，并在你的 chunk-oriented step 中把它注册为一个 processor。**

### 7.4 Fault Tolerance（p179）

> [!warning] 幂等性要求（本章最重要的结论）
> **当一个 chunk 被回滚时，在读取期间已被缓存的 items 可能会被重新处理。**
> **如果一个 step 被配置为容错的（fault-tolerant，典型地通过使用 skip 或 retry 处理），那么所使用的任何 `ItemProcessor` 都应该以幂等（idempotent）的方式实现。**
>
> **典型做法**：**不对 `ItemProcessor` 的输入 item 做任何更改，只更新「作为结果的那个实例」。**

> [!question] 自测：为什么要幂等？
> 因为 **retry/skip 会导致同一个 item 被 `process()` 多次**。若 processor 有副作用（如直接修改入参对象、或写外部系统），重复执行会产生错误结果。
> 正确写法：`process(item)` **返回一个新对象**，而不是 `item.setXxx(); return item;`。

---

## 第 8 章 Scaling and Parallel Processing（p180）

> [!abstract] 本章主线
> **许多批处理问题可以用单线程、单进程的作业来解决，所以在考虑更复杂的实现之前，总是应该先好好检查它是否满足你的需求。**
> **先测量一个真实作业的性能，看看最简单的实现是否满足你的需求 —— 即使使用标准硬件，你也可以在一分钟内读写几百兆字节的文件。**
>
> **当你准备好开始实现一个带有某种并行处理的作业时，Spring Batch 提供了一系列选项**（本章描述，部分特性在别处覆盖）。
>
> **在高层面上，有两种并行处理模式**：
> 1. **Single-process, multi-threaded**（单进程、多线程）
> 2. **Multi-process**（多进程）
>
> **它们又进一步分解为以下类别**：
>
> | 模式 | 进程模型 | 小节 |
> |---|---|---|
> | **Multi-threaded Step** | single-process | 8.1 |
> | **Parallel Steps** | single-process | 8.2 |
> | **Remote Chunking of Step** | multi-process | 8.3 |
> | **Partitioning a Step** | single 或 multi-process | 8.4 |
>
> **首先我们回顾单进程选项，然后回顾多进程选项。**

### 8.1 Multi-threaded Step（p180）

> [!note] 最简单的方式
> **开始并行处理最简单的方式是给你的 Step 配置添加一个 `TaskExecutor`。**

**XML**：

```xml
<step id="loading">
   <tasklet task-executor="taskExecutor">...</tasklet>
</step>
```

**Java**：

```java
@Bean
public TaskExecutor taskExecutor() {
    return new SimpleAsyncTaskExecutor("spring_batch");
}

@Bean
public Step sampleStep(TaskExecutor taskExecutor, JobRepository jobRepository,
PlatformTransactionManager transactionManager) {
    return new StepBuilder("sampleStep", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .taskExecutor(taskExecutor)
                .build();
}
```

> [!note] `TaskExecutor` 说明
> **上例中 `taskExecutor` 是对另一个「实现了 `TaskExecutor` 接口的 bean 定义」的引用。**
> **`TaskExecutor` 是一个标准的 Spring 接口**，可用实现的细节参见 Spring User Guide。
> **最简单的多线程 `TaskExecutor` 是 `SimpleAsyncTaskExecutor`。**

> [!warning] 三个必须知道的后果（高频考点）
> **上述配置的结果是：Step 通过在「各自独立的执行线程」中读取、处理和写出每一块 items（每个 commit interval）来执行。**
> 1. **这意味着 items 被处理的顺序没有固定（no fixed order）**；
> 2. **一个 chunk 可能包含「与单线程情况相比是非连续的」items**；
> 3. **除了 task executor 施加的任何限制（例如它是否由线程池支撑）之外，tasklet 配置还有一个 throttle limit（限流上限），默认值为 `4`。**
>    → **可能需要提高这个上限，以确保线程池被充分利用。**

**提高 throttle-limit**：

```xml
<!-- XML -->
<step id="loading"> <tasklet
   task-executor="taskExecutor"
   throttle-limit="20">...</tasklet>
</step>
```

```java
// Java
@Bean
public Step sampleStep(TaskExecutor taskExecutor, JobRepository jobRepository,
PlatformTransactionManager transactionManager) {
    return new StepBuilder("sampleStep", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(itemReader())
                .writer(itemWriter())
                .taskExecutor(taskExecutor)
                .throttleLimit(20)
                .build();
}
```

> [!warning] 池化资源的并发上限
> **还要注意：step 中使用的任何池化资源（例如一个 `DataSource`）都可能对并发施加限制。**
> **务必让这些资源中的池至少与「step 中期望的并发线程数」一样大。**

> [!warning] 多线程 Step 的实际限制（本节最重要的警告）
> **对于一些常见的批处理用例，使用多线程 Step 实现存在一些实际限制。**
> **一个 Step 中的许多参与者（例如 reader 和 writer）是有状态的（stateful）。**
> **如果状态没有按线程隔离（segregated by thread），这些组件就不能用于多线程 Step。**
>
> **特别是，Spring Batch 的大多数 reader 和 writer 都不是为多线程使用而设计的。**
> **不过，使用无状态或线程安全的 reader 和 writer 是可行的** —— Spring Batch Samples 中有一个名为 **`parallelJob`** 的示例，**展示了使用 process indicator（参见 "Preventing State Persistence"）来跟踪数据库输入表中哪些 items 已被处理**。
>
> **Spring Batch 提供了一些 `ItemWriter` 和 `ItemReader` 的实现。通常它们在 Javadoc 中会说明是否线程安全，或在并发环境中你必须做什么来避免问题。**
> **如果 Javadoc 中没有信息，你可以检查实现看看是否有任何状态。**
> **如果一个 reader 不是线程安全的，你可以用所提供的 `SynchronizedItemStreamReader` 装饰它，或在你自己的同步委托器中使用它。**
> **你可以同步对 `read()` 的调用，并且只要处理和写出是 chunk 中最昂贵的部分，你的 step 可能仍然比单线程配置下快得多。**

### 8.2 Parallel Steps（p182）

> [!note] 前提
> **只要需要被并行化的应用逻辑可以被拆分为「不同的职责」并分配给各自的 step，它就可以在单个进程中被并行化。**
> **并行 Step 执行的配置与使用都很简单。**

**示例：让 steps（step1, step2）与 step3 并行执行**

```xml
<!-- XML -->
<job id="job1">
   <split id="split1" task-executor="taskExecutor" next="step4">
       <flow>
           <step id="step1" parent="s1" next="step2"/>
           <step id="step2" parent="s2"/>
       </flow>
       <flow>
           <step id="step3" parent="s3"/>
       </flow>
   </split>
   <step id="step4" parent="s4"/>
</job>

<beans:bean id="taskExecutor" class="org.spr...SimpleAsyncTaskExecutor"/>
```

```java
// Java
@Bean
public Job job(JobRepository jobRepository) {
    return new JobBuilder("job", jobRepository)
        .start(splitFlow())
        .next(step4())
        .build()        // builds FlowJobBuilder instance
        .build();       // builds Job instance
}

@Bean
public Flow splitFlow() {
    return new FlowBuilder<SimpleFlow>("splitFlow")
        .split(taskExecutor())
        .add(flow1(), flow2())
        .build();
}

@Bean
public Flow flow1() {
    return new FlowBuilder<SimpleFlow>("flow1")
        .start(step1())
        .next(step2())
        .build();
}

@Bean
public Flow flow2() {
    return new FlowBuilder<SimpleFlow>("flow2")
        .start(step3())
        .build();
}

@Bean
public TaskExecutor taskExecutor() {
    return new SimpleAsyncTaskExecutor("spring_batch");
}
```

> [!note] 要点
> - **可配置的 task executor 用于指定「哪个 `TaskExecutor` 实现应该执行各个 flows」。**
> - **默认值是 `SyncTaskExecutor`，但要并行运行 steps 需要一个异步的 `TaskExecutor`。**
> - **注意：job 会确保 split 中的每个 flow 都完成，然后才聚合 exit statuses 并做 transition。**
> - 详见 "Split Flows"（5.3.5）。

> [!warning] 双 `build()` 的坑
> 上例中 `.build()` 出现了**两次**：第一个 `build()` 返回 `FlowJobBuilder` 实例，第二个 `build()` 才返回 `Job` 实例。这是 `JobBuilder` 链式 API 的已知形态，容易漏写导致类型错误。

### 8.3 Remote Chunking（p184）

> [!note] 定义
> **在 remote chunking 中，Step 处理被拆分到多个进程之间，它们通过某种中间件（middleware）相互通信。**

> [!info] 建议复习原书图表：第 184 页 - Figure 23. Remote Chunking
> 展示 **manager（单个进程）+ 多个 worker（远程进程）** 的拓扑；
> **核心结论：该模式只有在「manager 不是瓶颈」时才工作得最好——因此「处理」必须比「读取 items」更昂贵（实践中通常如此）。**

**角色详解**：

| 角色 | 实现 |
|---|---|
| **Manager** | **一个 Spring Batch `Step` 的实现，其中 `ItemWriter` 被替换为一个通用版本** —— 该版本**知道如何把 chunks of items 作为消息发送到中间件** |
| **Workers** | **对于所使用的任何中间件的标准 listeners**（例如**使用 JMS 时，它们将是 `MessageListener` 实现**）。它们的角色是**通过 `ChunkProcessor` 接口，使用一个标准 `ItemWriter`、或 `ItemProcessor` + `ItemWriter` 来处理 chunks of items** |

> [!note] 该模式的优点（原文列举）
> 1. **reader、processor 和 writer 组件是现成的（off-the-shelf）** —— **与本地执行该 step 时使用的是相同的**；
> 2. **items 被动态地划分（divided up dynamically）**，并且**工作通过中间件共享** —— 因此，**如果所有 listeners 都是 eager consumers（积极消费者），负载均衡是自动的**。

> [!warning] 中间件要求（必背）
> **中间件必须是持久的（durable），具有保证投递（guaranteed delivery），并且每条消息只有一个消费者（a single consumer for each message）。**
> **JMS 是显而易见的候选者，但在网格计算与共享内存产品领域也存在其它选项（如 JavaSpaces）。**

详细内容参见 "Spring Batch Integration - Remote Chunking"（13.4.3）。

### 8.4 Partitioning（p185）

> [!note] 定义
> **Spring Batch 还提供了一个 SPI，用于把一个 Step 执行分区（partitioning）并远程执行它。**
> **在这种情况下，远程参与者是「本来也可以很容易地被配置并用于本地处理」的 `Step` 实例。**

> [!info] 建议复习原书图表：第 185 页 - Figure 24. Partitioning
> 展示 **Job 在左侧作为一系列 Step 实例运行，其中一个 Step 实例被标记为 manager**；图中 **workers 都是同一个 Step 的完全相同的实例**；
> **核心结论：workers 事实上可以取代 manager 的位置，从而为 Job 产生相同的结果；且 manager 发给 worker 的消息「不需要」是持久的或保证投递的——因为 `JobRepository` 中的 Spring Batch 元数据确保「每个 worker 对每次 Job 执行被执行且仅被执行一次」。**

> [!note] SPI 组成
> **Spring Batch 中的 SPI 由「一个 `Step` 的特殊实现（称为 `PartitionStep`）」和「需要针对特定环境实现的两个策略接口」组成。**
> **这两个策略接口是 `PartitionHandler` 和 `StepExecutionSplitter`。**

> [!info] 建议复习原书图表：第 186 页 - Figure 25. Partitioning SPI
> 展示 `PartitionStep` → `PartitionHandler` / `StepExecutionSplitter` → 右侧 "remote" worker Step 的时序；
> **核心结论：`PartitionStep` 驱动执行，右侧的 Step 就是「远程 worker」，因此「可能有许多对象/进程扮演这个角色」。**

**`PartitionStep` 配置**：

```xml
<!-- XML -->
<step id="step1.manager">
   <partition step="step1" partitioner="partitioner">
       <handler grid-size="10" task-executor="taskExecutor"/>
   </partition>
</step>
```

```java
// Java
@Bean
public Step step1Manager() {
    return stepBuilderFactory.get("step1.manager")     // 注意：v4 风格，见下方说明
        .<String, String>partitioner("step1", partitioner())
        .step(step1())
        .gridSize(10)
        .taskExecutor(taskExecutor())
        .build();
}
```

> [!warning] 原文遗留问题标注
> 上例使用 `stepBuilderFactory.get("step1.manager")`，这是 **v4 风格的 `StepBuilderFactory`**；**v5 应改写为 `new StepBuilder("step1.manager", jobRepository)`**。文档未同步更新，如实标注。

> [!note] `grid-size` 的作用（重要）
> **与多线程 step 的 `throttle-limit` 属性类似，`grid-size` 属性防止 task executor 被来自单个 step 的请求所饱和（saturated）。**
> Java 侧的 `gridSize` 方法同理。

> [!tip] 命名约定
> - **Spring Batch 为该分区创建的 step executions 名为 `step1:partition0` 等**；
> - **许多人更喜欢把 manager step 称为 `step1:manager` 以保持一致**；
> - **可以为该 step 使用一个 alias（通过指定 `name` 属性而不是 `id` 属性）**。
> - Spring Batch Samples 的单元测试套件中（见 **`partition*Job.xml` 配置**）有一个**可以复制和扩展的简单示例**。

#### 8.4.1 PartitionHandler（p187）

> [!note] 职责边界（必背）
> **`PartitionHandler` 是「了解远程或网格环境的结构（fabric of the remoting or grid environment）」的组件。**
> **它能够把 `StepExecution` 请求发送到远程 `Step` 实例，包装成某种特定于该结构的格式，比如一个 DTO。**
>
> **它不必知道**：
> - **如何拆分输入数据**；
> - **如何聚合多个 Step 执行的结果**。
>
> **一般而言，它可能也不需要了解弹性（resilience）或故障转移（failover）** —— 因为**在许多情况下这些是该结构的特性**。
>
> **无论如何，Spring Batch 总是提供「独立于该结构」的可重启性：一个失败的 Job 总是可以被重启，并且在这种情况下只有失败的 Steps 会被重新执行。**

**`PartitionHandler` 接口可以为多种 fabric 类型提供专门的实现**，包括：

- 简单 RMI remoting
- EJB remoting
- 自定义 web service
- JMS
- Java Spaces
- 共享内存网格（如 **Terracotta** 或 **Coherence**）
- 网格执行框架（如 **GridGain**）

> [!warning] 原文明确声明
> **Spring Batch 不包含任何专有网格或远程结构的实现（does not contain implementations for any proprietary grid or remoting fabrics）。**

**Spring Batch 确实提供的一个有用实现：`TaskExecutorPartitionHandler`**

- **它在「独立的执行线程中」本地执行 `Step` 实例，使用来自 Spring 的 `TaskExecutor` 策略。**
- **对于前面所示的使用 XML namespace 配置的 step，`TaskExecutorPartitionHandler` 是默认实现。**

**显式配置**：

```xml
<!-- XML -->
<step id="step1.manager">
   <partition step="step1" handler="handler"/>
</step>

<bean class="org.spr...TaskExecutorPartitionHandler">
    <property name="taskExecutor" ref="taskExecutor"/>
    <property name="step" ref="step1" />
    <property name="gridSize" value="10" />
</bean>
```

```java
// Java
@Bean
public Step step1Manager() {
    return stepBuilderFactory.get("step1.manager")     // v4 风格，见前注
        .partitioner("step1", partitioner())
        .partitionHandler(partitionHandler())
        .build();
}

@Bean
public PartitionHandler partitionHandler() {
    TaskExecutorPartitionHandler retVal = new TaskExecutorPartitionHandler();
    retVal.setTaskExecutor(taskExecutor());
    retVal.setStep(step1());
    retVal.setGridSize(10);
    return retVal;
}
```

> [!note] `gridSize` 的调优含义
> **`gridSize` 属性决定「要创建的独立 step execution 的数量」**，因此**它可以与 `TaskExecutor` 中的线程池大小相匹配**。
> **或者，它可以被设置为大于可用线程数**，这会**使工作块变得更小**。

> [!tip] 适用场景
> **`TaskExecutorPartitionHandler` 对于 IO 密集型的 `Step` 实例很有用**，例如**复制大量文件**或**把文件系统复制到内容管理系统中**。
> **它也可以用于远程执行 —— 通过提供一个「作为远程调用代理」的 `Step` 实现**（例如使用 **Spring Remoting**）。

#### 8.4.2 Partitioner（p189）

> [!note] 职责（更简单）
> **`Partitioner` 有一个更简单的职责：仅为「新的 step executions」生成 execution contexts 作为输入参数（无需担心重启）。**

```java
public interface Partitioner {
    Map<String, ExecutionContext> partition(int gridSize);
}
```

> [!note] 返回值语义
> **该方法的返回值把「每个 step execution 的唯一名称（那个 `String`）」与「以 `ExecutionContext` 形式存在的输入参数」关联起来。**
> - **这些名称稍后会在 Batch 元数据中作为「被分区的 `StepExecutions` 的 step name」出现**；
> - **`ExecutionContext` 只是一个 name-value 对的袋子**，因此**它可能包含一组主键范围、行号、或一个输入文件的位置**。
> - **远程 Step 随后通常通过使用 `#{…}` 占位符（step scope 中的 late binding）绑定到该 context 输入**，如 8.4.3 所示。

> [!warning] 命名唯一性要求
> **step execution 的名称（`Partitioner` 返回的 `Map` 中的 keys）需要在「一个 Job 的 step executions 之间」唯一，但没有任何其它特定要求。**
> **做到这一点（并让名称对用户有意义）的最简单方式是使用「prefix+suffix」命名约定**：
> - **prefix** = 正在被执行的 step 的名称（它本身在 Job 中是唯一的）；
> - **suffix** = 只是一个计数器。
>
> **框架中有一个使用此约定的 `SimplePartitioner`。**

> [!tip] 可选优化：`PartitionNameProvider`
> **你可以使用一个名为 `PartitionNameProvider` 的可选接口，来「与分区本身分开地」提供分区名称。**
> **如果一个 `Partitioner` 实现了这个接口，那么在重启时只会查询名称（only the names are queried on a restart）。**
> **如果分区过程很昂贵，这可能是一个有用的优化。**
> **`PartitionNameProvider` 提供的名称必须与 `Partitioner` 提供的名称相匹配。**

#### 8.4.3 Binding Input Data to Steps（p189）

> [!note] 高效做法
> **让「被 `PartitionHandler` 执行的 steps」具有相同的配置，并让它们的输入参数在运行时从 `ExecutionContext` 绑定，这是非常高效的。**
> **用 Spring Batch 的 `StepScope` 特性很容易做到这一点**（详见 "Late Binding"，5.4）。

**示例**：如果 `Partitioner` 创建的 `ExecutionContext` 实例带有一个名为 **`fileName`** 的属性 key，指向**每次 step 调用的不同文件（或目录）**，那么 `Partitioner` 的输出可能类似下表：

*Table 17. Example step execution name to execution context provided by Partitioner targeting directory processing*

| Step Execution Name (key) | ExecutionContext (value) |
|---|---|
| `filecopy:partition0` | `fileName=/home/data/one` |
| `filecopy:partition1` | `fileName=/home/data/two` |
| `filecopy:partition2` | `fileName=/home/data/three` |

**然后可以通过 late binding 到 execution context，把文件名绑定到 step**：

```xml
<!-- XML -->
<bean id="itemReader" scope="step"
      class="org.spr...MultiResourceItemReader">
    <property name="resources" value="#{stepExecutionContext[fileName]}/*"/>
</bean>
```

```java
// Java
@Bean
public MultiResourceItemReader itemReader(
    @Value("#{stepExecutionContext['fileName']}/*") Resource [] resources) {
    return new MultiResourceItemReaderBuilder<String>()
            .delegate(fileReader())
            .name("itemReader")
            .resources(resources)
            .build();
}
```

> [!warning] XML 与 Java 两版的引号差异
> XML 版写作 `#{stepExecutionContext[fileName]}/*`（**key 无引号**），Java 版写作 `#{stepExecutionContext['fileName']}/*`（**key 有引号**）。
> 两者在 SpEL 中都合法，但**风格不一致**，此处如实标注原文差异。

---

## 第 9 章 Repeat（p191）

> [!abstract] 本章主线
> **批处理是关于重复动作的（repetitive actions），要么是作为一种简单的优化，要么是作为作业的一部分。**
> **为了对重复进行策略化与泛化，并提供一个相当于迭代器框架的东西，Spring Batch 提供了 `RepeatOperations` 接口。**
> 本章：`RepeatTemplate`（9.1）、`RepeatContext`（9.1.1）、`RepeatStatus`（9.1.2）、`CompletionPolicy`（9.2）、异常处理（9.3）、监听器（9.4）、并行处理（9.5）、声明式迭代（9.6）。

### 9.1 RepeatTemplate（p191）

```java
public interface RepeatOperations {
    RepeatStatus iterate(RepeatCallback callback) throws RepeatException;
}
```

**回调接口**（让你插入一些要被重复的业务逻辑）：

```java
public interface RepeatCallback {
    RepeatStatus doInIteration(RepeatContext context) throws Exception;
}
```

> [!note] 机制
> **该回调被反复执行，直到「实现确定迭代应该结束」为止。**
> **这些接口中的返回值是一个枚举值，可以是 `RepeatStatus.CONTINUABLE` 或 `RepeatStatus.FINISHED`。**
> **`RepeatStatus` 枚举向「repeat operations 的调用者」传达是否还有工作剩余。**
> **一般而言，`RepeatOperations` 的实现应检查 `RepeatStatus` 并把它作为「结束迭代的决定」的一部分。**
> **任何希望向调用者表明「没有工作剩余」的回调都可以返回 `RepeatStatus.FINISHED`。**

**`RepeatOperations` 最简单的通用实现是 `RepeatTemplate`**：

```java
RepeatTemplate template = new RepeatTemplate();
template.setCompletionPolicy(new SimpleCompletionPolicy(2));   // 最多迭代 2 次
template.iterate(new RepeatCallback() {
    public RepeatStatus doInIteration(RepeatContext context) {
        // Do stuff in batch...
        return RepeatStatus.CONTINUABLE;
    }
});
```

> [!note] 两类迭代终止方式
> - 上例中返回 **`RepeatStatus.CONTINUABLE`**，表明**还有工作要做**；
> - 回调也可以返回 **`RepeatStatus.FINISHED`**，向调用者表明**没有工作剩余**。
>
> **有些迭代可以被「在回调中所做工作内在的考虑因素」终止。**
> **另一些（就回调而言）实际上是无限循环，而完成决定被委托给一个外部策略（external policy）** —— 正如上例所示的情况。

#### 9.1.1 RepeatContext（p192）

- **`RepeatCallback` 的方法参数是一个 `RepeatContext`。许多回调会忽略该 context。**
- **但如果需要，你可以把它用作一个属性袋（attribute bag），在迭代期间存储瞬时数据。**
- **`iterate` 方法返回之后，该 context 就不再存在。**

> [!note] 嵌套迭代与 parent context
> **如果有一个嵌套迭代正在进行，一个 `RepeatContext` 会有一个父 context。**
> **父 context 偶尔很有用，用于存储「需要在多次 `iterate` 调用之间共享」的数据。**
> **例如：如果你想统计迭代中某个事件的发生次数，并在后续调用之间记住它。**

#### 9.1.2 RepeatStatus（p192）

**`RepeatStatus` 是 Spring Batch 用于指示「处理是否已结束」的枚举。它有两个可能的取值**：

*Table 18. RepeatStatus Properties*

| Value | Description |
|---|---|
| **`CONTINUABLE`** | **还有工作要做（There is more work to do）** |
| **`FINISHED`** | **不应再进行更多重复（No more repetitions should take place）** |

> [!note] 组合规则
> **可以通过使用 `RepeatStatus` 中的 `and()` 方法，用逻辑 AND 操作组合 `RepeatStatus` 值。**
> **其效果是对 continuable 标志做逻辑 AND。**
> **换句话说，如果任一 status 是 `FINISHED`，结果就是 `FINISHED`。**

### 9.2 Completion Policies（p193）

> [!note] 机制
> **在 `RepeatTemplate` 内部，`iterate` 方法中循环的终止由一个 `CompletionPolicy` 决定** —— **`CompletionPolicy` 同时也是 `RepeatContext` 的工厂（factory）**。
>
> 1. **`RepeatTemplate` 负责使用当前策略创建一个 `RepeatContext`，并在迭代的每个阶段把它传入 `RepeatCallback`**；
> 2. **在一个回调完成其 `doInIteration` 之后，`RepeatTemplate` 必须调用 `CompletionPolicy`，要求它更新其状态（该状态将被存储在 `RepeatContext` 中）**；
> 3. **然后它询问该策略：迭代是否已完成。**

**Spring Batch 提供的简单通用实现**：

- **`SimpleCompletionPolicy`**：**允许执行到一个固定的次数**（**`RepeatStatus.FINISHED` 可随时强制提前完成**）。

> [!tip] 何时需要自定义
> **用户可能需要为更复杂的决定实现自己的 completion policies。**
> **例如：一个「一旦在线系统投入使用就阻止批处理作业执行」的批处理窗口（batch processing window），就需要一个自定义策略。**

### 9.3 Exception Handling（p193）

> [!note] 机制
> **如果在 `RepeatCallback` 内部抛出了异常，`RepeatTemplate` 会咨询一个 `ExceptionHandler`，由它决定是否重新抛出该异常。**

```java
public interface ExceptionHandler {
    void handleException(RepeatContext context, Throwable throwable)
        throws Throwable;
}
```

**常见用例**：**统计给定类型的异常数量，并在达到某个 limit 时失败。** 为此，Spring Batch 提供：

| 实现 | 说明 |
|---|---|
| **`SimpleLimitExceptionHandler`** | 有一个 **limit 属性**和一个**应与当前异常进行比较的异常类型**。**所提供类型的所有子类也会被计数。**<br>**给定类型的异常在达到 limit 之前被忽略，然后被重新抛出。其它类型的异常总是被重新抛出。** |
| **`RethrowOnThresholdExceptionHandler`** | **稍微更灵活**的一个替代 |

> [!warning] `useParent` 标志（重要）
> **`SimpleLimitExceptionHandler` 的一个重要的可选属性是名为 `useParent` 的 boolean 标志。**
> - **默认为 `false`** —— 因此 **limit 只在当前 `RepeatContext` 中被计算**；
> - **当设为 `true` 时，limit 在嵌套迭代中跨兄弟 context 保持**（例如**一个 step 内的一组 chunks**）。

### 9.4 Listeners（p193）

> [!note] 目的
> **通常，能够「跨多个不同的迭代」接收用于横切关注点（cross-cutting concerns）的额外回调是很有用的。**
> 为此，Spring Batch 提供了 **`RepeatListener`** 接口。
> **`RepeatTemplate` 允许用户注册 `RepeatListener` 实现，并且在迭代期间可用的地方，它们会收到带有 `RepeatContext` 和 `RepeatStatus` 的回调。**

```java
public interface RepeatListener {
    void before(RepeatContext context);
    void after(RepeatContext context, RepeatStatus result);
    void open(RepeatContext context);
    void onError(RepeatContext context, Throwable e);
    void close(RepeatContext context);
}
```

| 回调 | 作用域 |
|---|---|
| **`open` / `close`** | **在「整个迭代」之前和之后** |
| **`before` / `after` / `onError`** | **应用于各个单独的 `RepeatCallback` 调用** |

> [!warning] 多监听器的调用顺序（高频考点）
> **注意：当存在多于一个 listener 时，它们在一个 list 中，因此有一个顺序。**
> **在这种情况下，`open` 和 `before` 以相同顺序被调用；而 `after`、`onError` 和 `close` 以相反顺序（reverse order）被调用。**

### 9.5 Parallel Processing（p194）

- **`RepeatOperations` 的实现并不局限于顺序地执行回调。**
- **「某些实现能够并行执行它们的回调」是相当重要的。**
- 为此，**Spring Batch 提供了 `TaskExecutorRepeatTemplate`**，它**使用 Spring `TaskExecutor` 策略来运行 `RepeatCallback`**。
- **默认使用 `SynchronousTaskExecutor`** —— 其效果是**在同一个线程中执行整个迭代（与普通 `RepeatTemplate` 相同）**。

### 9.6 Declarative Iteration（p194）

> [!note] 场景
> **有时，有一些业务处理你知道每次发生时都想重复它。这方面的经典例子是「消息管道的优化」：**
> **如果一批消息频繁到达，处理它们比「为每条消息承担一个单独事务的代价」更高效。**
> **Spring Batch 为此提供了一个 AOP interceptor，它把一个方法调用包装在一个 `RepeatOperations` 对象中。**
> **`RepeatOperationsInterceptor` 执行被拦截的方法，并根据所提供的 `RepeatTemplate` 中的 `CompletionPolicy` 进行重复。**

**XML（使用 Spring AOP namespace 重复对 `processMessage` 方法的服务调用）**：

```xml
<aop:config>
   <aop:pointcut id="transactional"
       expression="execution(* com..*Service.processMessage(..))" />
   <aop:advisor pointcut-ref="transactional"
       advice-ref="retryAdvice" order="-1"/>       <!-- 注意 bean id 是 retryAdvice -->
</aop:config>

<bean id="retryAdvice" class="org.spr...RepeatOperationsInterceptor"/>
```

**Java 配置**：

```java
@Bean
public MyService myService() {
    ProxyFactory factory = new ProxyFactory(RepeatOperations.class.getClassLoader());
    factory.setInterfaces(MyService.class);
    factory.setTarget(new MyService());
    MyService service = (MyService) factory.getProxy();

    JdkRegexpMethodPointcut pointcut = new JdkRegexpMethodPointcut();
    pointcut.setPatterns(".*processMessage.*");

    RepeatOperationsInterceptor interceptor = new RepeatOperationsInterceptor();
    ((Advised) service).addAdvisor(new DefaultPointcutAdvisor(pointcut, interceptor));
    return service;
}
```

> [!note] 定制
> **上述示例在 interceptor 内部使用了一个默认的 `RepeatTemplate`。**
> **要改变策略、监听器和其它细节，可以向该 interceptor 注入一个 `RepeatTemplate` 实例。**

> [!warning] 返回 void 的陷阱（高频考点）
> **如果被拦截的方法返回 `void`，该 interceptor 总是返回 `RepeatStatus.CONTINUABLE`** ——
> **因此如果 `CompletionPolicy` 没有一个有限的终点，就存在无限循环的危险。**
>
> **否则，它返回 `RepeatStatus.CONTINUABLE`，直到「被拦截方法的返回值为 `null`」为止。**
> **在那时，它返回 `RepeatStatus.FINISHED`。**
>
> **因此，目标方法内的业务逻辑可以通过「返回 `null`」或「抛出一个被所提供 `RepeatTemplate` 中的 `ExceptionHandler` 重新抛出的异常」来表明没有更多工作要做。**

> [!note] 原文笔误标注
> XML 示例中 `advice-ref="retryAdvice"` 指向的 bean 类型是 **`RepeatOperationsInterceptor`**，但 bean id 命名为 **`retryAdvice`** —— 命名与类型不一致（应为 repeatAdvice 之类）。如实标注。

---

## 第 10 章 Retry（p196）

> [!abstract] 本章主线
> **为了使处理更健壮、更不容易失败，有时「自动重试一个失败的操作」会有所帮助 —— 以防它在后续尝试中可能成功。**
> **容易受到间歇性失败（intermittent failure）影响的错误通常本质上是瞬时的（transient in nature）。**
>
> **例子包括**：
> - **由于网络故障（network glitch）而失败的、对 web service 的远程调用**；
> - **数据库更新中的 `DeadlockLoserDataAccessException`**。

> [!warning] 重要历史变更（原文 NOTE，必背）
> **从 2.2.0 版本起，retry 功能被从 Spring Batch 中抽离出来。它现在是一个新库 —— Spring Retry —— 的一部分。**
> **Spring Batch 仍然依赖 Spring Retry 来在框架内自动化 retry 操作。**
> **关于关键 API 以及如何使用它们的细节，参见 Spring Retry 的参考文档。**

> [!tip] 与第 5 章的关系
> 第 5.1.6 节的 `retryLimit(n)` + `retry(XxxException.class)` 是 **chunk 级别的 retry 配置入口**，其底层正是本章所说的 Spring Retry。
> 想深挖 `RetryTemplate`、`RetryPolicy`、`BackOffPolicy` 等行为，需要看 Spring Retry 的文档（本文档不展开）。

---

## 第 11 章 Unit Testing（p197）

> [!abstract] 本章主线
> **与其它应用风格一样，对「作为批处理作业一部分编写的任何代码」进行单元测试是极其重要的。**
> **Spring core 文档非常详细地涵盖了如何用 Spring 进行单元与集成测试，因此这里不再重复。**
> **然而，重要的是要思考如何"端到端（end to end）"地测试一个批处理作业**，这正是本章所涵盖的。
> **`spring-batch-test` 项目包含了促进这种端到端测试方式的类。**

### 11.1 Creating a Unit Test Class（p197）

> [!note] 前提
> **为了让单元测试运行一个批处理作业，框架必须加载该作业的 `ApplicationContext`。有两个注解被用来触发此行为**：

| 注解 | 作用 |
|---|---|
| **`@SpringJUnitConfig`** | 表明**该类应使用 Spring 的 JUnit 设施** |
| **`@SpringBatchTest`** | **在测试上下文中注入 Spring Batch 测试工具类**（如 **`JobLauncherTestUtils`** 和 **`JobRepositoryTestUtils`**） |

> [!warning] 原文 NOTE（与 2.7.1 呼应）
> **如果测试上下文包含「单个 `Job` bean 定义」，该 bean 会被自动装配进 `JobLauncherTestUtils`。**
> **否则，被测 job 应被手工设置到 `JobLauncherTestUtils` 上。**

**Java 配置风格**：

```java
@SpringBatchTest
@SpringJUnitConfig(SkipSampleConfiguration.class)
public class SkipSampleFunctionalTests { ... }
```

**XML 配置风格**：

```java
@SpringBatchTest
@SpringJUnitConfig(locations = { "/simple-job-launcher-context.xml",
                                   "/jobs/skipSampleJob.xml" })
public class SkipSampleFunctionalTests { ... }
```

### 11.2 End-To-End Testing of Batch Jobs（p197）

> [!note] 定义
> **"End To end" 测试可以被定义为：测试一个批处理作业从头到尾的完整运行。**
> **这允许这样一种测试：设置一个测试条件、执行该作业、并验证最终结果。**

**示例场景**：一个**从数据库读取并写到平面文件**的批处理作业。

| 步骤 | 动作 |
|---|---|
| 1 | 测试通过**用测试数据建立数据库**来开始：**清空 `CUSTOMER` 表，然后插入 10 条新记录** |
| 2 | 测试**使用 `launchJob()` 方法启动该 Job** |
| 3 | **`launchJob()` 方法由 `JobLauncherTestUtils` 类提供**；该类还提供 **`launchJob(JobParameters)`** 方法，让测试给出特定参数 |
| 4 | **`launchJob()` 方法返回 `JobExecution` 对象**，可用于**断言关于该 Job 运行的特定信息** |
| 5 | 本例中，测试**验证该 Job 以 `COMPLETED` 状态结束** |

**XML 配置风格（JUnit 5）**：

```java
@SpringBatchTest
@SpringJUnitConfig(locations = { "/simple-job-launcher-context.xml",
                                   "/jobs/skipSampleJob.xml" })
public class SkipSampleFunctionalTests {

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    private JdbcTemplate jdbcTemplate;

    @Autowired
    public void setDataSource(DataSource dataSource) {
        this.jdbcTemplate = new JdbcTemplate(dataSource);
    }

    @Test
    public void testJob(@Autowired Job job) throws Exception {
        this.jobLauncherTestUtils.setJob(job);              // 手工设置被测 job
        this.jdbcTemplate.update("delete from CUSTOMER");
        for (int i = 1; i <= 10; i++) {
            this.jdbcTemplate.update("insert into CUSTOMER values (?, 0, ?, 100000)",
                                      i, "customer" + i);
        }
        JobExecution jobExecution = jobLauncherTestUtils.launchJob();
        Assert.assertEquals("COMPLETED", jobExecution.getExitStatus().getExitCode());
    }
}
```

**Java 配置风格（JUnit 5）**：

```java
@SpringBatchTest
@SpringJUnitConfig(SkipSampleConfiguration.class)
public class SkipSampleFunctionalTests {

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    private JdbcTemplate jdbcTemplate;

    @Autowired
    public void setDataSource(DataSource dataSource) {
        this.jdbcTemplate = new JdbcTemplate(dataSource);
    }

    @Test
    public void testJob(@Autowired Job job) throws Exception {
        this.jobLauncherTestUtils.setJob(job);
        this.jdbcTemplate.update("delete from CUSTOMER");
        for (int i = 1; i <= 10; i++) {
            this.jdbcTemplate.update("insert into CUSTOMER values (?, 0, ?, 100000)",
                                      i, "customer" + i);
        }
        JobExecution jobExecution = jobLauncherTestUtils.launchJob();
        Assert.assertEquals("COMPLETED", jobExecution.getExitStatus().getExitCode());
    }
}
```

### 11.3 Testing Individual Steps（p199）

> [!note] 动机
> **对于复杂的批处理作业，端到端测试方法中的测试用例可能变得难以管理（unmanageable）。**
> **在这些情况下，拥有「单独测试各个 step」的测试用例可能更有用。**

- **`JobLauncherTestUtils` 类包含一个名为 `launchStep` 的方法**，它**接受一个 step 名称并只运行那个特定的 `Step`**。
- **这种方法允许更有针对性的测试** —— 让测试**只为那个 step 设置数据**并**直接验证其结果**。

```java
JobExecution jobExecution = jobLauncherTestUtils.launchStep("loadFileStep");
```

### 11.4 Testing Step-Scoped Components（p199）

> [!note] 难点
> **通常，在运行时为你的 steps 配置的组件会使用 step scope 和 late binding，来注入来自 step 或 job execution 的上下文。**
> **作为独立组件，这些很难测试 —— 除非你有办法「像它们处于一次 step execution 中那样」设置上下文。**
> **这正是 Spring Batch 中两个组件的目标：`StepScopeTestExecutionListener` 和 `StepScopeTestUtils`。**

**方式一：`StepScopeTestExecutionListener`（在类级别声明）**

> **该 listener 在类级别声明，其工作是为每个测试方法创建一个 step execution context。**

```java
@SpringJUnitConfig
@TestExecutionListeners( { DependencyInjectionTestExecutionListener.class,
   StepScopeTestExecutionListener.class })
public class StepScopeTestExecutionListenerIntegrationTests {

    // This component is defined step-scoped, so it cannot be injected unless
    // a step is active...
    @Autowired
    private ItemReader<String> reader;

    public StepExecution getStepExecution() {
        StepExecution execution = MetaDataInstanceFactory.createStepExecution();
        execution.getExecutionContext().putString("input.data", "foo,bar,spam");
        return execution;
    }

    @Test
    public void testReader() {
        // The reader is initialized and bound to the input data
        assertNotNull(reader.read());
    }
}
```

> [!note] 机制（原文解释）
> **有两个 `TestExecutionListeners`：**
> 1. **一个是常规的 Spring Test framework** —— 处理**从已配置的应用上下文进行依赖注入**，以注入该 reader；
> 2. **另一个是 Spring Batch 的 `StepScopeTestExecutionListener`** —— 它通过**在测试用例中寻找一个「用于 `StepExecution` 的工厂方法」**来工作，**把该结果作为该测试方法的上下文，就好像那次 execution 在运行时在 `Step` 中是活跃的一样**。
>
> **该工厂方法通过其签名被检测到（它必须返回一个 `StepExecution`）。**
> **如果没有提供工厂方法，则创建一个默认的 `StepExecution`。**

> [!tip] v4.1 起的简化
> **从 v4.1 开始，如果测试类被 `@SpringBatchTest` 注解，`StepScopeTestExecutionListener` 和 `JobScopeTestExecutionListener` 会作为 test execution listeners 被导入。**
> 于是上例可简化为：

```java
@SpringBatchTest
@SpringJUnitConfig
public class StepScopeTestExecutionListenerIntegrationTests {

    @Autowired
    private ItemReader<String> reader;

    public StepExecution getStepExecution() {
        StepExecution execution = MetaDataInstanceFactory.createStepExecution();
        execution.getExecutionContext().putString("input.data", "foo,bar,spam");
        return execution;
    }

    @Test
    public void testReader() {
        assertNotNull(reader.read());
    }
}
```

**方式二：`StepScopeTestUtils`（更灵活但更具侵入性）**

> **如果你希望 step scope 的持续时间就是该测试方法的执行期，listener 方式很方便。**
> **对于更灵活但更具侵入性（more invasive）的方式，可以使用 `StepScopeTestUtils`。**

```java
int count = StepScopeTestUtils.doInStepScope(stepExecution,
   new Callable<Integer>() {
     public Integer call() throws Exception {
       int count = 0;
       while (reader.read() != null) {
          count++;
       }
       return count;
     }
});
```

### 11.5 Validating Output Files（p201）

> [!note] 问题
> **当一个批处理作业写到数据库时，很容易查询数据库来验证输出是否符合预期。**
> **然而，如果批处理作业写到一个文件，验证输出同样重要。**

- **Spring Batch 提供了一个名为 `AssertFile` 的类来促进输出文件的验证。**
- **名为 `assertFileEquals` 的方法接受两个 `File` 对象（或两个 `Resource` 对象），并逐行断言这两个文件具有相同的内容。**
- **因此可以创建一个带有预期输出的文件，并把它与实际结果进行比较**：

```java
private static final String EXPECTED_FILE = "src/main/resources/data/input.txt";
private static final String OUTPUT_FILE = "target/test-outputs/output.txt";

AssertFile.assertFileEquals(new FileSystemResource(EXPECTED_FILE),
                            new FileSystemResource(OUTPUT_FILE));
```

### 11.6 Mocking Domain Objects（p202）

> [!note] 常见问题
> **在编写 Spring Batch 组件的单元与集成测试时遇到的另一个常见问题是如何 mock 领域对象。**
> **一个好例子是一个 `StepExecutionListener`**：

```java
public class NoWorkFoundStepExecutionListener extends StepExecutionListenerSupport {
    public ExitStatus afterStep(StepExecution stepExecution) {
        if (stepExecution.getReadCount() == 0) {
            return ExitStatus.FAILED;      // 一条都没读到 -> 视为失败
        }
        return null;
    }
}
```

> [!note] 说明
> **框架提供了上述 listener 示例，它检查一个 `StepExecution` 的 read count 是否为空，从而表示没有做任何工作。**
> **虽然这个例子相当简单，但它用于说明：当你试图对「实现了需要 Spring Batch 领域对象的接口」的类进行单元测试时，可能遇到的问题类型。**

**"笨拙"的手工构造方式**：

```java
private NoWorkFoundStepExecutionListener tested = new NoWorkFoundStepExecutionListener();

@Test
public void noWork() {
    StepExecution stepExecution = new StepExecution("NoProcessingStep",
                new JobExecution(new JobInstance(1L, new JobParameters(),
                                 "NoProcessingJob")));
    stepExecution.setExitStatus(ExitStatus.COMPLETED);
    stepExecution.setReadCount(0);
    ExitStatus exitStatus = tested.afterStep(stepExecution);
    assertEquals(ExitStatus.FAILED.getExitCode(), exitStatus.getExitCode());
}
```

> [!warning] 问题根源
> **因为 Spring Batch 领域模型遵循良好的面向对象原则，`StepExecution` 需要一个 `JobExecution`，而后者又需要一个 `JobInstance` 和 `JobParameters`，才能创建一个有效的 `StepExecution`。**
> **虽然在扎实的领域模型中这是好事，但它确实使「为单元测试创建 stub 对象」变得冗长（verbose）。**

**解决方案：`MetaDataInstanceFactory`**

> **为了解决这个问题，Spring Batch test 模块包含了一个用于创建领域对象的工厂：`MetaDataInstanceFactory`。**
> **有了这个工厂，单元测试可以被更新得更简洁**：

```java
private NoWorkFoundStepExecutionListener tested = new NoWorkFoundStepExecutionListener();

@Test
public void testAfterStep() {
    StepExecution stepExecution = MetaDataInstanceFactory.createStepExecution();
    stepExecution.setExitStatus(ExitStatus.COMPLETED);
    stepExecution.setReadCount(0);
    ExitStatus exitStatus = tested.afterStep(stepExecution);
    assertEquals(ExitStatus.FAILED.getExitCode(), exitStatus.getExitCode());
}
```

> [!note] 说明
> **上述创建一个简单 `StepExecution` 的方法只是该工厂中可用的便利方法之一。完整方法列表见其 Javadoc。**
> （另见 11.4 中 `MetaDataInstanceFactory.createStepExecution()` 在 step scope 测试中的用法。）

---

## 第 12 章 Common Batch Patterns（p204）

> [!abstract] 本章定位
> **有些批处理作业可以完全由 Spring Batch 中的现成组件组装而成。**
> **例如，`ItemReader` 和 `ItemWriter` 实现可以被配置以覆盖广泛的场景。**
> **然而，对于大多数情况，必须编写自定义代码。**
> **供应用开发者使用的主要 API 入口点是 `Tasklet`、`ItemReader`、`ItemWriter`、以及各种监听器接口。**
> **大多数简单批处理作业可以使用来自 Spring Batch `ItemReader` 的现成输入，但常见的情况是：在处理和写出中存在自定义关注点，需要开发者实现一个 `ItemWriter` 或 `ItemProcessor`。**
>
> **在本章中，我们提供几个自定义业务逻辑中常见模式的例子。这些例子主要以监听器接口为特色。**
> **应当注意：如果合适，一个 `ItemReader` 或 `ItemWriter` 也可以实现一个监听器接口。**

### 12.1 Logging Item Processing and Failures（p204）

> [!note] 常见用例
> **一个常见用例是需要「对一个 step 中的错误逐 item 地进行特殊处理」** —— 可能是**记录到一个特殊通道**，或**把一条记录插入数据库**。
> **一个 chunk-oriented Step（由 step factory beans 创建）让用户通过「一个简单的 `ItemReadListener`（用于读错误）和一个 `ItemWriteListener`（用于写错误）」来实现此用例。**

```java
public class ItemFailureLoggerListener extends ItemListenerSupport {
    private static Log logger = LogFactory.getLog("item.error");

    public void onReadError(Exception ex) {
        logger.error("Encountered error on read", e);
    }

    public void onWriteError(Exception ex, List<? extends Object> items) {
        logger.error("Encountered error on write", ex);
    }
}
```

**实现了该监听器之后，必须把它注册到一个 step**：

```xml
<!-- XML -->
<step id="simpleStep">
...
<listeners>
   <listener>
       <bean class="org.example...ItemFailureLoggerListener"/>
   </listener>
</listeners>
</step>
```

```java
// Java
@Bean
public Step simpleStep(JobRepository jobRepository) {
    return new StepBuilder("simpleStep", jobRepository)
                ...
                .listener(new ItemFailureLoggerListener())
                .build();
}
```

> [!warning] 原文 IMPORTANT 提示（高频考点）
> **如果你的监听器在 `onError()` 方法中做任何事情，它必须处于「一个将要被回滚的事务」内部。**
> **如果你需要在 `onError()` 方法内使用一个事务性资源（如数据库），考虑给该方法添加一个声明式事务**（详见 Spring Core Reference Guide），**并给它的 propagation 属性一个 `REQUIRES_NEW` 的值。**

> [!note] 为什么必须 `REQUIRES_NEW`
> 因为 `onError()` 所在的主事务**注定要回滚**；若在同一个事务里写库，你的错误日志会**随回滚一起消失**。用 `REQUIRES_NEW` 挂起原事务、开一个独立事务，才能把错误记录真正落库。

> [!warning] 原文笔误标注
> 上例 `onReadError(Exception ex)` 的实现写的是 `logger.error("Encountered error on read", e);`，但**方法参数名是 `ex` 而非 `e`** —— 变量名不一致，如实标注。

### 12.2 Stopping a Job Manually for Business Reasons（p205）

> [!note] 动机
> **Spring Batch 通过 `JobOperator` 接口提供了一个 `stop()` 方法，但这实际上是给操作员（operator）用的，而不是给应用程序员用的。**
> **有时，从业务逻辑内部停止一次 job execution 更方便或更有意义。**

**方式一：抛出一个 `RuntimeException`**

> **最简单的做法是抛出一个 `RuntimeException`**（**一个既不会被无限重试、也不会被跳过的异常**）。例如可以使用一个自定义异常类型：

```java
public class PoisonPillItemProcessor<T> implements ItemProcessor<T, T> {
    @Override
    public T process(T item) throws Exception {
        if (isPoisonPill(item)) {
            throw new PoisonPillException("Poison pill detected: " + item);
        }
        return item;
    }
}
```

**方式二：从 `ItemReader` 返回 `null`**

```java
public class EarlyCompletionItemReader implements ItemReader<T> {
    private ItemReader<T> delegate;

    public void setDelegate(ItemReader<T> delegate) { ... }

    public T read() throws Exception {
        T item = delegate.read();
        if (isEndItem(item)) {
            return null; // end the step here
        }
        return item;
    }
}
```

> [!note] 原理
> **前一个例子实际上依赖于这样一个事实：`CompletionPolicy` 策略有一个默认实现，它「当待处理的 item 为 `null` 时」发出「批处理已完成」的信号。**
> **可以实现一个更复杂的 completion policy，并通过 `SimpleStepFactoryBean` 把它注入到 `Step` 中。**

**注入 completion policy**：

```xml
<!-- XML -->
<step id="simpleStep">
   <tasklet>
       <chunk reader="reader" writer="writer" commit-interval="10"
              chunk-completion-policy="completionPolicy"/>
   </tasklet>
</step>

<bean id="completionPolicy" class="org.example...SpecialCompletionPolicy"/>
```

```java
// Java
@Bean
public Step simpleStep(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("simpleStep", jobRepository)
                .<String, String>chunk(new SpecialCompletionPolicy(), transactionManager)
                .reader(reader())
                .writer(writer())
                .build();
}
```

**方式三：在 `StepExecution` 上设置一个标志**

> **另一种替代方案是在 `StepExecution` 中设置一个标志，该标志「在 item 处理之间」被框架中的 `Step` 实现检查。**
> **要实现这种替代方案，我们需要访问当前的 `StepExecution`，而这可以通过「实现一个 `StepListener` 并把它注册到 `Step`」来达成。**

```java
public class CustomItemWriter extends ItemListenerSupport implements StepListener {
    private StepExecution stepExecution;

    public void beforeStep(StepExecution stepExecution) {
        this.stepExecution = stepExecution;
    }

    public void afterRead(Object item) {
        if (isPoisonPill(item)) {
            stepExecution.setTerminateOnly();       // 设置「仅终止」标志
       }
    }
}
```

> [!warning] 后果
> **当该标志被设置时，默认行为是该 step 抛出一个 `JobInterruptedException`。**
> **该行为可以通过 `StepInterruptionPolicy` 来控制。**
> **然而，唯一的选择是「抛出或不抛出异常」，所以这总是对作业的一种异常结束（abnormal ending）。**

### 12.3 Adding a Footer Record（p207）

> [!note] 需求
> **通常，在写到平面文件时，必须在「所有处理完成之后」把一个 "footer" 记录追加到文件末尾。**
> **这可以通过使用 Spring Batch 提供的 `FlatFileFooterCallback` 接口来实现。**
> **`FlatFileFooterCallback`（及其对应物 `FlatFileHeaderCallback`）是 `FlatFileItemWriter` 的可选属性，可以被添加到一个 item writer。**

**XML**：

```xml
<bean id="itemWriter" class="org.spr...FlatFileItemWriter">
    <property name="resource" ref="outputResource" />
    <property name="lineAggregator" ref="lineAggregator"/>
    <property name="headerCallback" ref="headerCallback" />
    <property name="footerCallback" ref="footerCallback" />
</bean>
```

**Java**：

```java
@Bean
public FlatFileItemWriter<String> itemWriter(Resource outputResource) {
    return new FlatFileItemWriterBuilder<String>()
            .name("itemWriter")
            .resource(outputResource)
            .lineAggregator(lineAggregator())
            .headerCallback(headerCallback())
            .footerCallback(footerCallback())
            .build();
}
```

**footer callback 接口只有一个方法，它在 footer 必须被写出时被调用**：

```java
public interface FlatFileFooterCallback {
    void writeFooter(Writer writer) throws IOException;
}
```

#### 12.3.1 Writing a Summary Footer（p208）

> [!note] 常见需求
> **涉及 footer 记录的一个常见需求是：在输出过程中聚合信息，并把该信息追加到文件末尾。**
> **这个 footer 常常充当该文件的汇总（summarization），或提供一个校验和（checksum）。**

**示例**：**如果一个批处理作业正在把 `Trade` 记录写到一个平面文件，并且有一个需求是「把所有 Trades 的总金额放在一个 footer 中」，那么可以使用下面的 `ItemWriter` 实现**：

```java
public class TradeItemWriter implements ItemWriter<Trade>,
                                        FlatFileFooterCallback {
    private ItemWriter<Trade> delegate;
    private BigDecimal totalAmount = BigDecimal.ZERO;

    public void write(Chunk<? extends Trade> items) throws Exception {
        BigDecimal chunkTotal = BigDecimal.ZERO;
        for (Trade trade : items) {
            chunkTotal = chunkTotal.add(trade.getAmount());
        }
        delegate.write(items);
        // After successfully writing all items
        totalAmount = totalAmount.add(chunkTotal);
    }

    public void writeFooter(Writer writer) throws IOException {
        writer.write("Total Amount Processed: " + totalAmount);
    }

    public void setDelegate(ItemWriter delegate) {...}
}
```

> [!note] 关键设计（原文解释，必看）
> **这个 `TradeItemWriter` 存储一个 `totalAmount` 值，它随「每个被写出的 `Trade` item 的金额」而增加。**
> **在最后一个 `Trade` 被处理之后，框架调用 `writeFooter`，它把 `totalAmount` 放入文件。**
>
> **注意：`write` 方法使用了一个临时变量 `chunkTotal`**，它存储该 chunk 中 `Trade` 金额的总和。
> **这样做是为了确保：如果在 `write` 方法中发生一次 skip，`totalAmount` 保持不变。**
> **只有在 `write` 方法的末尾 —— 一旦我们被保证没有异常被抛出 —— 我们才更新 `totalAmount`。**

> [!warning] 必须接线（wiring）
> **为了让 `writeFooter` 方法被调用，`TradeItemWriter`（它实现了 `FlatFileFooterCallback`）必须被接线到 `FlatFileItemWriter` 的 `footerCallback` 上。**

**XML**：

```xml
<bean id="tradeItemWriter" class="..TradeItemWriter">
    <property name="delegate" ref="flatFileItemWriter" />
</bean>

<bean id="flatFileItemWriter" class="org.spr...FlatFileItemWriter">
   <property name="resource" ref="outputResource" />
   <property name="lineAggregator" ref="lineAggregator"/>
   <property name="footerCallback" ref="tradeItemWriter" />   <!-- 回指 tradeItemWriter -->
</bean>
```

**Java**：

```java
@Bean
public TradeItemWriter tradeItemWriter() {
    TradeItemWriter itemWriter = new TradeItemWriter();
    itemWriter.setDelegate(flatFileItemWriter(null));
    return itemWriter;
}

@Bean
public FlatFileItemWriter<String> flatFileItemWriter(Resource outputResource) {
    return new FlatFileItemWriterBuilder<String>()
            .name("itemWriter")
            .resource(outputResource)
            .lineAggregator(lineAggregator())
            .footerCallback(tradeItemWriter())      // 与 tradeItemWriter 互相引用
            .build();
}
```

> [!warning] 重启陷阱（本节最重要的结论）
> **到目前为止所编写的 `TradeItemWriter` 只有在「该 Step 不是可重启的」时才能正确工作。**
> **这是因为该类是有状态的（因为它存储 `totalAmount`），但 `totalAmount` 没有被持久化到数据库。**
> **因此，在重启的情况下它无法被取回。**
>
> **为了使这个类可重启，应该实现 `ItemStream` 接口，连同 `open` 和 `update` 方法**：

```java
public void open(ExecutionContext executionContext) {
    if (executionContext.containsKey("total.amount")) {
        totalAmount = (BigDecimal) executionContext.get("total.amount");
    }
}

public void update(ExecutionContext executionContext) {
    executionContext.put("total.amount", totalAmount);
}
```

> [!note] 机制
> **`update` 方法在该对象被持久化到数据库之前，把 `totalAmount` 的最新版本存储到 `ExecutionContext` 中。**
> **`open` 方法从 `ExecutionContext` 中取回任何已有的 `totalAmount`，并把它用作处理的起点** —— 从而**允许 `TradeItemWriter` 在重启时从「上次运行该 Step 时的中断处」继续。**

### 12.4 Driving Query Based ItemReaders（p210）

> [!note] 为什么需要 Driving Query
> 在读写一章中讨论了使用分页的数据库输入。**许多数据库厂商（如 DB2）有极其悲观的锁策略**，**如果「正在被读取的表」同时也需要被在线应用的其它部分使用，就可能造成问题**。
> **此外，在极大的数据集上打开游标也可能在某些厂商的数据库上造成问题。**
> **因此，许多项目更喜欢使用 'Driving Query'（驱动查询）方式来读入数据。**

> [!info] 建议复习原书图表：第 210 页 - Figure 26. Driving Query Job
> 与 cursor 示例使用同一个 'FOO' 表；
> **核心结论：不是 select 整行，而是「SQL 语句中只 select IDs」——因此从 `read` 返回的不是一个 `FOO` 对象，而是一个 `Integer`。**

> [!info] 建议复习原书图表：第 211 页 - Figure 27. Driving Query Example
> 展示「用该数字去查询 'details'（一个完整的 `Foo` 对象）」；
> **核心结论：Driving Query 把「大游标」拆成「小主键游标 + 按主键点查」，从而规避长事务锁与大游标开销。**

> [!note] 实现方式
> **应该使用 `ItemProcessor` 把「从 driving query 获得的 key」转换成一个完整的 `Foo` 对象。**
> **可以使用一个已有的 DAO，基于该 key 查询完整的对象。**

### 12.5 Multi-Line Records（p211）

> [!note] 场景
> **虽然平面文件通常是「每条记录被限制在单独一行」，但「一个文件含有跨多行、具有多种格式的记录」也是常见的。**

**示例文件片段**：

```
HEA;0013100345;2007-02-15
NCU;Smith;Peter;;T;20014539;F
BAD;;Oak Street 31/A;;Small Town;00235;IL;US
FOT;2;2;267.34
```

> **从以 'HEA' 开头的行到以 'FOT' 开头的行之间的一切都被视为一条记录。**

**为了正确处理这种情况，必须做两点考虑**：

1. **`ItemReader` 必须把「多行记录的每一行」作为一个组来读，而不是一次读一条记录** —— 以便**能把它完整地传给 `ItemWriter`**；
2. **每种行类型可能需要以不同方式被 tokenize。**

> [!note] 关键难点
> **因为一条记录跨多行，而且我们可能不知道有多少行，所以 `ItemReader` 必须小心地总是读取「一整条记录」。**
> **为了做到这一点，应实现一个自定义 `ItemReader`，作为 `FlatFileItemReader` 的包装器（wrapper）。**

**XML**：

```xml
<bean id="itemReader" class="org.spr...MultiLineTradeItemReader">
    <property name="delegate">
        <bean class="org.springframework.batch.item.file.FlatFileItemReader">
            <property name="resource" value="data/iosample/input/multiLine.txt" />
            <property name="lineMapper">
                <bean class="org.spr...DefaultLineMapper">
                    <property name="lineTokenizer" ref="orderFileTokenizer"/>
                    <property name="fieldSetMapper" ref="orderFieldSetMapper"/>
                </bean>
            </property>
        </bean>
    </property>
</bean>
```

**Java**：

```java
@Bean
public MultiLineTradeItemReader itemReader() {
    MultiLineTradeItemReader itemReader = new MultiLineTradeItemReader();
    itemReader.setDelegate(flatFileItemReader());
    return itemReader;
}

@Bean
public FlatFileItemReader flatFileItemReader() {
    FlatFileItemReader<Trade> reader = new FlatFileItemReaderBuilder<>()
            .name("flatFileItemReader")
            .resource(new ClassPathResource("data/iosample/input/multiLine.txt"))
            .lineTokenizer(orderFileTokenizer())
            .fieldSetMapper(orderFieldSetMapper())
            .build();
    return reader;
}
```

> [!note] tokenize 策略
> **为了确保每一行被正确地 tokenize（这对于定长输入尤其重要），可以在 delegate `FlatFileItemReader` 上使用 `PatternMatchingCompositeLineTokenizer`。**
> **delegate reader 随后使用一个 `PassThroughFieldSetMapper`，把每一行的 `FieldSet` 回传给包装它的 `ItemReader`。**

**XML**：

```xml
<bean id="orderFileTokenizer" class="org.spr...PatternMatchingCompositeLineTokenizer">
    <property name="tokenizers">
        <map>
            <entry key="HEA*" value-ref="headerRecordTokenizer" />
            <entry key="FOT*" value-ref="footerRecordTokenizer" />
            <entry key="NCU*" value-ref="customerLineTokenizer" />
            <entry key="BAD*" value-ref="billingAddressLineTokenizer" />
        </map>
    </property>
</bean>
```

**Java**：

```java
@Bean
public PatternMatchingCompositeLineTokenizer orderFileTokenizer() {
    PatternMatchingCompositeLineTokenizer tokenizer =
            new PatternMatchingCompositeLineTokenizer();
    Map<String, LineTokenizer> tokenizers = new HashMap<>(4);
    tokenizers.put("HEA*", headerRecordTokenizer());
    tokenizers.put("FOT*", footerRecordTokenizer());
    tokenizers.put("NCU*", customerLineTokenizer());
    tokenizers.put("BAD*", billingAddressLineTokenizer());
    tokenizer.setTokenizers(tokenizers);
    return tokenizer;
}
```

> [!note] 包装器的核心逻辑
> **这个包装器必须能够识别「一条记录的结束」，以便它可以持续地在其 delegate 上调用 `read()` 直到到达末尾。**
> **对于被读取的每一行，包装器应该构建起「待返回的 item」。**
> **一旦到达 footer，该 item 就可以被返回，以便交付给 `ItemProcessor` 和 `ItemWriter`**：

```java
private FlatFileItemReader<FieldSet> delegate;

public Trade read() throws Exception {
    Trade t = null;

    for (FieldSet line = null; (line = this.delegate.read()) != null;) {
        String prefix = line.readString(0);
        if (prefix.equals("HEA")) {
            t = new Trade();                       // Record must start with header
        }
        else if (prefix.equals("NCU")) {
            Assert.notNull(t, "No header was found.");
            t.setLast(line.readString(1));
            t.setFirst(line.readString(2));
            ...
        }
        else if (prefix.equals("BAD")) {
            Assert.notNull(t, "No header was found.");
            t.setCity(line.readString(4));
            t.setState(line.readString(6));
          ...
        }
        else if (prefix.equals("FOT")) {
            return t;                              // Record must end with footer
        }
    }
    Assert.isNull(t, "No 'END' was found.");
    return null;
}
```

> [!warning] 原文笔误标注
> 上例最后的 `Assert.isNull(t, "No 'END' was found.");` 中提示信息写的是 **`'END'`**，但实际的行前缀/结束标记在示例中是 **`FOT`**。此处如实标注原文不一致。

### 12.6 Executing System Commands（p215）

> [!note] 动机
> **许多批处理作业需要从批处理作业内部调用一个外部命令。**
> **这样一个进程也可以被调度器单独启动，但那样就会失去「关于该次运行的公共元数据」的优势。**
> **此外，一个多步骤作业也需要被拆分成多个作业。**
>
> **因为这种需求非常普遍，Spring Batch 提供了一个用于调用系统命令的 `Tasklet` 实现。**

**XML**：

```xml
<bean class="org.springframework.batch.core.step.tasklet.SystemCommandTasklet">
    <property name="command" value="echo hello" />
    <!-- 5 second timeout for the command to complete -->
    <property name="timeout" value="5000" />
</bean>
```

**Java**：

```java
@Bean
public SystemCommandTasklet tasklet() {
    SystemCommandTasklet tasklet = new SystemCommandTasklet();
    tasklet.setCommand("echo hello");
    tasklet.setTimeout(5000);          // 单位：毫秒
    return tasklet;
}
```

> [!warning] v5 变更（呼应 2.6）
> v5 中 `SystemCommandTasklet` 已重构：新增 `CommandRunner` 策略接口（默认 `JvmCommandRunner`，基于 `java.lang.Runtime#exec`），且**执行命令的方法改为接受 `String[]`**（命令 + 参数），**不再需要 tokenize**。
> 本节示例仍是 `setCommand("echo hello")` 字符串形式，属**旧式用法**，v5 中应优先使用数组形式。如实标注。

### 12.7 Handling Step Completion When No Input is Found（p216）

> [!note] 默认行为
> **在许多批处理场景中，在数据库或文件中找不到可处理的行「并不是异常（not exceptional）」。**
> **该 Step 被简单地认为「没有找到工作」，并以「读到 0 个 items」完成。**
> **Spring Batch 中所有开箱即用的 `ItemReader` 实现都默认采用这种方式。**

> [!warning] 由此带来的困惑
> **即使输入存在，也可能什么都没被写出**（这通常发生在**文件被命名错误**或出现类似问题时）。
> **因此，应该检查元数据本身，以确定框架找到了多少工作要处理。**

> [!note] 如果「找不到输入」被认为是异常的
> **在这种情况下，以编程方式检查元数据「是否没有 items 被处理」并导致失败，是最好的解决方案。**
> **因为这是一个常见用例，Spring Batch 提供了一个恰有此功能的监听器**：

```java
public class NoWorkFoundStepExecutionListener extends StepExecutionListenerSupport {
    public ExitStatus afterStep(StepExecution stepExecution) {
        if (stepExecution.getReadCount() == 0) {
            return ExitStatus.FAILED;
        }
        return null;
    }
}
```

> [!note] 机制
> **上述 `StepExecutionListener` 在 'afterStep' 阶段检查 `StepExecution` 的 `readCount` 属性，以确定是否没有 items 被读取。**
> **如果是这种情况，返回一个 `FAILED` exit code，表明该 Step 应该失败。**
> **否则返回 `null`，这不会影响该 Step 的状态。**

### 12.8 Passing Data to Future Steps（p217）

> [!abstract] 核心问题
> **把信息从一个 step 传递到另一个 step 通常很有用。这可以通过 `ExecutionContext` 完成。**
> **但要注意：有两个 `ExecutionContext` —— 一个在 Step 级别，一个在 Job 级别。**
>
> | | 生命周期 | 更新时机 |
> |---|---|---|
> | **Step `ExecutionContext`** | **仅在该 step 期间存在** | **每次 Step 提交一个 chunk 时都被更新** |
> | **Job `ExecutionContext`** | **贯穿整个 Job** | **仅在每个 Step 结束时被更新** |

> [!warning] 由此产生的关键规则（高频考点）
> **这种分离的后果是：所有数据必须在 Step 执行期间被放入 Step `ExecutionContext`。**
> **这样做可确保数据在 Step 运行时被正确存储。**
> **如果数据被存到 Job `ExecutionContext`，那么它在 Step 执行期间不会被持久化。如果 Step 失败，该数据就丢失了。**

**写入 Step ExecutionContext**：

```java
public class SavingItemWriter implements ItemWriter<Object> {
    private StepExecution stepExecution;

    public void write(Chunk<? extends Object> items) throws Exception {
        // ...
        ExecutionContext stepContext = this.stepExecution.getExecutionContext();
        stepContext.put("someKey", someObject);
    }

    @BeforeStep
    public void saveStepExecution(StepExecution stepExecution) {
        this.stepExecution = stepExecution;
    }
}
```

**提升（promote）到 Job ExecutionContext**：

> **为了使数据对后续的 Steps 可用，它必须在 step 结束之后被"提升（promoted）"到 Job `ExecutionContext`。**
> **Spring Batch 为此提供了 `ExecutionContextPromotionListener`。**

- **该监听器必须被配置「与 `ExecutionContext` 中「必须被提升的数据」相关的 keys」**；
- **它还可以可选地被配置一个「提升应发生的 exit code patterns 列表」（`COMPLETED` 是默认值）**；
- **与所有监听器一样，它必须被注册在 Step 上。**

**XML**：

```xml
<job id="job1">
   <step id="step1">
       <tasklet>
           <chunk reader="reader" writer="savingWriter" commit-interval="10"/>
       </tasklet>
       <listeners>
           <listener ref="promotionListener"/>
       </listeners>
   </step>
   <step id="step2">
      ...
   </step>
</job>

<beans:bean id="promotionListener" class="org.spr....ExecutionContextPromotionListener">
   <beans:property name="keys">
       <list>
           <value>someKey</value>
       </list>
   </beans:property>
</beans:bean>
```

**Java**：

```java
@Bean
public Job job1(JobRepository jobRepository) {
    return new JobBuilder("job1", jobRepository)
                .start(step1())
                .next(step1())
                .build();
}

@Bean
public Step step1(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(10, transactionManager)
                .reader(reader())
                .writer(savingWriter())
                .listener(promotionListener())
                .build();
}

@Bean
public ExecutionContextPromotionListener promotionListener() {
    ExecutionContextPromotionListener listener = new ExecutionContextPromotionListener();
    listener.setKeys(new String[] {"someKey"});
    return listener;
}
```

> [!warning] 原文笔误标注
> 上例 `job1()` 中写的是 `.start(step1()).next(step1())` —— **两个都是 `step1`**，按上下文应为 `.start(step1()).next(step2())`。此处如实标注原文笔误。

**最后，被保存的值必须从 Job ExecutionContext 中被取回**：

```java
public class RetrievingItemWriter implements ItemWriter<Object> {
    private Object someObject;

    public void write(Chunk<? extends Object> items) throws Exception {
        // ...
    }

    @BeforeStep
    public void retrieveInterstepData(StepExecution stepExecution) {
        JobExecution jobExecution = stepExecution.getJobExecution();
        ExecutionContext jobContext = jobExecution.getExecutionContext();
        this.someObject = jobContext.get("someKey");
    }
}
```

> [!tip] 三步流程总结
> 1. Step 执行中 → 写入 **Step** `ExecutionContext`（每个 chunk 提交时落库）；
> 2. Step 结束后 → 用 **`ExecutionContextPromotionListener`** 把指定 keys **提升**到 Job `ExecutionContext`；
> 3. 后续 Step → `@BeforeStep` 中通过 `stepExecution.getJobExecution().getExecutionContext().get(key)` **取回**。

---

## 第 13 章 Spring Batch Integration（p220）

> [!abstract] 本章主线
> **Spring Batch 的许多用户可能遇到「超出 Spring Batch 范围」的需求，而这些需求可以通过使用 Spring Integration 高效、简洁地实现。**
> **反过来，Spring Integration 用户可能遇到 Spring Batch 的需求，需要一种方式来高效集成这两个框架。**
> **在这种背景下，出现了若干模式与用例，Spring Batch Integration 就是针对这些需求的。**
>
> **Spring Batch 与 Spring Integration 之间的界限并不总是清晰，但有两条建议可以帮助：思考粒度（granularity），以及应用常见模式。**
>
> **为批处理过程添加消息传递（messaging）可以实现操作自动化，也可以实现关键关注点的分离与策略化。**
> - **例如：一条消息可能触发一个 job 执行，而「发送该消息」可以以多种方式被暴露**；
> - **或者，当一个 job 完成或失败时，该事件可能触发一条消息被发送，而这些消息的消费者可能具有「与应用本身无关」的运维关注点**；
> - **消息传递也可以被嵌入到一个 job 中**（例如**通过 channels 读取或写出待处理的 items**）；
> - **远程分区（remote partitioning）与远程分块（remote chunking）提供了把工作负载分布到若干 worker 上的方法。**

**本节涵盖以下关键概念**：

1. Namespace Support
2. Launching Batch Jobs through Messages
3. Providing Feedback with Informational Messages
4. Asynchronous Processors
5. Externalizing Batch Process Execution

### 13.1 Namespace Support（p220）

- **专用的 XML namespace 支持在 1.3 版本被加入到 Spring Batch Integration 中**，目的是**提供更轻松的配置体验**。
- **要使用该 namespace，把以下 namespace 声明添加到你的 Spring XML Application Context 文件中**：

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:batch-int="http://www.springframework.org/schema/batch-integration"
  xsi:schemaLocation="
   http://www.springframework.org/schema/batch-integration
   https://www.springframework.org/schema/batch-integration/spring-batch-integration.xsd">
   ...
</beans>
```

**一个完整配置的 Spring XML application context 文件**：

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:int="http://www.springframework.org/schema/integration"
  xmlns:batch="http://www.springframework.org/schema/batch"
  xmlns:batch-int="http://www.springframework.org/schema/batch-integration"
  xsi:schemaLocation="
   http://www.springframework.org/schema/batch-integration
   https://www.springframework.org/schema/batch-integration/spring-batch-integration.xsd
   http://www.springframework.org/schema/batch
   https://www.springframework.org/schema/batch/spring-batch.xsd
   http://www.springframework.org/schema/beans
   https://www.springframework.org/schema/beans/spring-beans.xsd
   http://www.springframework.org/schema/integration
   https://www.springframework.org/schema/integration/spring-integration.xsd">
   ...
</beans>
```

> [!tip] XSD 版本号建议
> **在所引用的 XSD 文件后附加版本号也是允许的。**
> **然而，因为「无版本声明」总是使用最新的 schema，我们通常不建议把版本号附加到 XSD 名称上。**
> **添加版本号可能在更新 Spring Batch Integration 依赖时造成问题**，因为它们可能需要**更新版本的 XML schema**。

### 13.2 Launching Batch Jobs through Messages（p221）

> [!note] 核心 API 的两种启动方式
> **当使用核心 Spring Batch API 启动批处理作业时，基本上有两个选项**：
> 1. **从命令行，使用 `CommandLineJobRunner`**；
> 2. **编程方式，使用 `JobOperator.start()` 或 `JobLauncher.run()`**。
>
> **例如**：**用 shell 脚本调用批处理作业时**可能想用 `CommandLineJobRunner`；**把 Spring Batch 用作 web 应用的一部分时**可以直接用 `JobOperator**。

> [!note] 复杂用例的驱动
> **但更复杂的用例怎么办？** 例如：
> - **需要轮询一个远程 (S)FTP 服务器来检索 Batch Job 的数据**；
> - **应用必须同时支持多个不同的数据源**（例如**不仅从 web、也从 FTP 和其它来源接收数据文件**）；
> - **在调用 Spring Batch 之前需要对输入文件做额外的转换**。
>
> → **因此，使用 Spring Integration 及其众多 adapters 来执行批处理作业会强大得多。**
> **例如：可以使用一个 File Inbound Channel Adapter 来监控文件系统中的一个目录，并在输入文件到达时立即启动批处理作业。**
> **此外，可以创建「使用多个不同 adapter」的 Spring Integration 流，仅通过配置就能轻松地同时从多个来源为你的批处理作业摄取数据。**
> **用 Spring Integration 实现所有这些场景都很容易，因为它允许 `JobLauncher` 的「解耦的、事件驱动的」执行。**

> [!note] 核心类
> **Spring Batch Integration 提供了 `JobLaunchingMessageHandler` 类，可用于启动批处理作业。**
> **`JobLaunchingMessageHandler` 的输入由一个 Spring Integration message 提供，该 message 的 payload 类型是 `JobLaunchRequest`。**
> **这个类是对「待启动的 `Job`」以及「启动该 Batch job 所必需的 `JobParameters`」的一个包装器。**

> [!info] 建议复习原书图表：第 222 页 - Figure 28. Launch Batch Job
> 展示「启动一个 Batch job 所需的典型 Spring Integration 消息流」（EIP 网站提供消息图标及其描述的完整概览）；
> **核心结论：Job 的启动被彻底事件化——文件到达 → 消息 → Transformer → JobLaunchingGateway → JobExecution 响应，业务代码零侵入。**

##### Transforming a File into a JobLaunchRequest（p222）

```java
package io.spring.sbi;

import org.springframework.batch.core.Job;
import org.springframework.batch.core.JobParametersBuilder;
import org.springframework.batch.integration.launch.JobLaunchRequest;
import org.springframework.integration.annotation.Transformer;
import org.springframework.messaging.Message;
import java.io.File;

public class FileMessageToJobRequest {
    private Job job;
    private String fileParameterName;

    public void setFileParameterName(String fileParameterName) {
        this.fileParameterName = fileParameterName;
    }

    public void setJob(Job job) {
        this.job = job;
    }

    @Transformer
    public JobLaunchRequest toRequest(Message<File> message) {
        JobParametersBuilder jobParametersBuilder =
            new JobParametersBuilder();
        jobParametersBuilder.addString(fileParameterName,
            message.getPayload().getAbsolutePath());
        return new JobLaunchRequest(job, jobParametersBuilder.toJobParameters());
    }
}
```

##### The JobExecution Response（p223）

- **当一个批处理作业正在被执行时，会返回一个 `JobExecution` 实例。可以使用该实例来确定一次执行的状态。**
- **如果一个 `JobExecution` 能够被成功创建，它总是会被返回 —— 无论实际执行是否成功。**

> [!note] 行为取决于 `TaskExecutor`（高频考点）
> | `TaskExecutor` 类型 | `JobExecution` 响应何时返回 |
> |---|---|
> | **同步（单线程）实现** | **只有在 job 完成之后才返回** |
> | **异步实现** | **`JobExecution` 实例被立即返回** |
>
> **使用异步 `TaskExecutor` 时**，你可以**获取该 `JobExecution` 实例的 id（`JobExecution.getJobId()`）**，然后**使用 `JobExplorer` 查询 `JobRepository` 以获得该 job 的更新状态**（参见 "Querying the Repository"，4.6.1）。

##### Spring Batch Integration Configuration（p224）

**场景**：创建一个 **file inbound-channel-adapter** 来监听所提供目录中的 CSV 文件 → 把它们交给一个 transformer（`FileMessageToJobRequest`）→ 通过 **job launching gateway** 启动该 job → 用 **logging-channel-adapter** 记录 `JobExecution` 的输出。

**XML**：

```xml
<int:channel id="inboundFileChannel"/>
<int:channel id="outboundJobRequestChannel"/>
<int:channel id="jobLaunchReplyChannel"/>

<int-file:inbound-channel-adapter id="filePoller"
   channel="inboundFileChannel"
   directory="file:/tmp/myfiles/"
   filename-pattern="*.csv">
 <int:poller fixed-rate="1000"/>          <!-- 每 1000ms 轮询一次 -->
</int-file:inbound-channel-adapter>

<int:transformer input-channel="inboundFileChannel"
   output-channel="outboundJobRequestChannel">
 <bean class="io.spring.sbi.FileMessageToJobRequest">
   <property name="job" ref="personJob"/>
   <property name="fileParameterName" value="input.file.name"/>
 </bean>
</int:transformer>

<batch-int:job-launching-gateway request-channel="outboundJobRequestChannel"
   reply-channel="jobLaunchReplyChannel"/>

<int:logging-channel-adapter channel="jobLaunchReplyChannel"/>
```

**Java**：

```java
@Bean
public FileMessageToJobRequest fileMessageToJobRequest() {
    FileMessageToJobRequest fileMessageToJobRequest = new FileMessageToJobRequest();
    fileMessageToJobRequest.setFileParameterName("input.file.name");
    fileMessageToJobRequest.setJob(personJob());
    return fileMessageToJobRequest;
}

@Bean
public JobLaunchingGateway jobLaunchingGateway() {
    TaskExecutorJobLauncher jobLauncher = new TaskExecutorJobLauncher();
    jobLauncher.setJobRepository(jobRepository);
    jobLauncher.setTaskExecutor(new SyncTaskExecutor());   // 同步执行器
    JobLaunchingGateway jobLaunchingGateway = new JobLaunchingGateway(jobLauncher);
    return jobLaunchingGateway;
}

@Bean
public IntegrationFlow integrationFlow(JobLaunchingGateway jobLaunchingGateway) {
    return IntegrationFlow.from(Files.inboundAdapter(new File("/tmp/myfiles")).
                    filter(new SimplePatternFileListFilter("*.csv")),
            c -> c.poller(Pollers.fixedRate(1000).maxMessagesPerPoll(1))).
            transform(fileMessageToJobRequest()).
            handle(jobLaunchingGateway).
            log(LoggingHandler.Level.WARN, "headers.id + ': ' + payload").
            get();
}
```

##### Example ItemReader Configuration（p225）

**既然我们在轮询文件并启动作业，就需要配置我们的 Spring Batch `ItemReader`，以使用「在名为 `input.file.name` 的 job parameter 所定义的位置」找到的文件**：

```xml
<!-- XML -->
<bean id="itemReader" class="org.springframework.batch.item.file.FlatFileItemReader"
   scope="step">
  <property name="resource" value="file://#{jobParameters['input.file.name']}"/>
   ...
</bean>
```

```java
// Java
@Bean
@StepScope
public ItemReader sampleReader(@Value("#{jobParameters[input.file.name]}") String resource) {
...
   FlatFileItemReader flatFileItemReader = new FlatFileItemReader();
   flatFileItemReader.setResource(new FileSystemResource(resource));
...
   return flatFileItemReader;
}
```

> [!note] 两个要点（原文强调）
> 上例中主要值得关注的点是：
> 1. **把 `#{jobParameters['input.file.name']}` 的值注入为 `Resource` 属性值**；
> 2. **把 `ItemReader` bean 设置为具有 step scope** —— **这利用了 late binding 支持，从而允许访问 `jobParameters` 变量**。

### 13.3 Available Attributes of the Job-Launching Gateway（p226）

**job-launching gateway 有以下可设置的属性来控制一个 job**：

| 属性 | 说明 |
|---|---|
| **`id`** | 标识底层的 Spring bean 定义，它是以下之一的实例：<br>• **`EventDrivenConsumer`**<br>• **`PollingConsumer`**（**具体是哪个实现取决于该组件的 input channel 是 `SubscribableChannel` 还是 `PollableChannel`**） |
| **`auto-startup`** | Boolean 标志，指示**该 endpoint 应在启动时自动启动**。**默认是 `true`** |
| **`request-channel`** | **该 endpoint 的输入 `MessageChannel`** |
| **`reply-channel`** | **结果 `JobExecution` payload 被发送到的 `MessageChannel`** |
| **`reply-timeout`** | 让你指定**该 gateway 等待「reply message 被成功发送到 reply channel」多长时间（以毫秒为单位）**，超过则抛异常。<br>**该属性仅适用于「该 channel 可能阻塞」的情况**（例如**使用一个当前已满的有界 queue channel**）。<br>**还要记住：当发送到 `DirectChannel` 时，调用发生在发送者的线程中 —— 因此发送操作的失败可能是由更下游的其它组件引起的。**<br>**`reply-timeout` 属性映射到底层 `MessagingTemplate` 实例的 `sendTimeout` 属性。如果未指定，该属性默认为 `-1`，意味着默认情况下 Gateway 无限期等待。** |
| **`job-launcher`** | **可选**。接受一个**自定义 `JobLauncher` bean 引用**。**如果未指定，该 adapter 会复用注册在 id 为 `jobLauncher` 下的实例。如果不存在默认实例，则抛出异常。** |
| **`order`** | 当**该 endpoint 作为订阅者连接到一个 `SubscribableChannel`** 时，指定**调用的顺序** |

### 13.4 Sub-elements（p227）

> [!note] Poller 要求
> **当这个 Gateway 从一个 `PollableChannel` 接收消息时，你必须要么提供一个全局默认 Poller，要么给 Job Launching Gateway 提供一个 Poller 子元素。**

**XML**：

```xml
<batch-int:job-launching-gateway request-channel="queueChannel"
   reply-channel="replyChannel" job-launcher="jobLauncher">
 <int:poller fixed-rate="1000">
</batch-int:job-launching-gateway>
```

**Java**：

```java
@Bean
@ServiceActivator(inputChannel = "queueChannel", poller = @Poller(fixedRate="1000"))
public JobLaunchingGateway sampleJobLaunchingGateway() {
    JobLaunchingGateway jobLaunchingGateway = new JobLaunchingGateway(jobLauncher());
    jobLaunchingGateway.setOutputChannel(replyChannel());
    return jobLaunchingGateway;
}
```

### 13.4.1. Providing Feedback with Informational Messages（p227）

> [!abstract] 核心考点
> 批处理作业可能运行很长时间，**进度反馈**至关重要（例如失败时通知干系人）。Spring Batch 提供两种收集进度信息的途径：
> 1. **主动轮询（Active polling）**
> 2. **事件驱动监听器（Event-driven listeners）**

**为什么轮询是次优解？**

| 方式 | 做法 | 评价 |
|---|---|---|
| 主动轮询 | 异步启动作业（如用 Job Launching Gateway）会返回 `JobExecution`；用 `JobExecution.getJobId()` 反复通过 `JobExplorer` 从 `[[JobRepository]]` 取最新 `JobExecution` | **sub-optimal（次优）**，原文明确不推荐 |
| 事件驱动 | 注册监听器，由 Spring Integration 接收 step 前后事件 | **preferred（推荐）** |

三个最常用的监听器：

- `StepListener`
- `ChunkListener`
- `JobExecutionListener`

> [!info] 建议复习原书图表：第 227 页 - 图 29 Handling Informational Messages
> 作业上挂 `StepExecutionListener` → Spring Integration 接收 step 的 before/after 事件 → 用 **Router** 检查收到的 `StepExecution` → 按条件路由到 mail outbound channel adapter 发出邮件通知。核心结论：**监听器 + Router 能把批处理状态转成任意消息通道事件**。

**两段式配置示例**

*第一步：创建通知用的 integration bean。*

XML：

```xml
<!-- 步骤执行事件通道 -->
<int:channel id="stepExecutionsChannel"/>
<!-- 把 StepExecutionListener 接口"变成"消息网关：监听器的调用被转成发往该通道的消息 -->
<int:gateway id="notificationExecutionsListener"
   service-interface="org.springframework.batch.core.StepExecutionListener"
   default-request-channel="stepExecutionsChannel"/>
<int:logging-channel-adapter channel="stepExecutionsChannel"/>
```

Java：

```java
@Bean
@ServiceActivator(inputChannel = "stepExecutionsChannel")
public LoggingHandler loggingHandler() {
    LoggingHandler adapter = new LoggingHandler(LoggingHandler.Level.WARN);
    adapter.setLoggerName("TEST_LOGGER");
    adapter.setLogExpressionString("headers.id + ': ' + payload");
    return adapter;
}

// 用 @MessagingGateway 把 StepExecutionListener 接口代理成消息网关
@MessagingGateway(name = "notificationExecutionsListener", defaultRequestChannel =
"stepExecutionsChannel")
public interface NotificationExecutionListener extends StepExecutionListener {}
```

> [!warning] 易错点
> 使用 `@MessagingGateway` 时**必须在配置类上加 `@IntegrationComponentScan`**，否则接口代理不会被扫描注册。

*第二步：给 job 的 step 挂上这个监听器。*

XML：

```xml
<job id="importPayments">
   <step id="step1">
       <tasklet ../>
           <chunk ../>
           <listeners>
               <listener ref="notificationExecutionsListener"/>
           </listeners>
       </tasklet>
       ...
   </step>
</job>
```

Java：

```java
public Job importPaymentsJob(JobRepository jobRepository) {
   return new JobBuilder("importPayments", jobRepository)
       .start(stepBuilderFactory.get("step1")
               .chunk(200)
               .listener(notificationExecutionsListener())
               ...
             )
}
```

> [!note] 原文笔标记
> 该 Java 示例仍使用 v4 风格的 `stepBuilderFactory`（v5 中 `StepBuilderFactory` 已被移除，应改为 `new StepBuilder("step1", jobRepository)`）；且 XML 示例中 `<tasklet ../>` 与 `<chunk ../>` 是省略写法，实际使用时需补全属性。

### 13.4.2. Asynchronous Processors（p230）

> [!abstract] 核心考点
> `AsyncItemProcessor` / `AsyncItemWriter` 让 **item 处理**在新线程上执行，实现 **fork-join** 式扩展：
> - `AsyncItemProcessor` 充当 **dispatcher**，把 `ItemProcessor` 的逻辑放到新线程执行，item 完成后把 `Future` 交给 `AsyncItemWriter`
> - `AsyncItemWriter` **收集结果**，一旦所有 `Future` 都可用就把整个 chunk 写回

**执行链**：`ItemReader`（单线程） → `AsyncItemProcessor`（多线程分发，返回 `Future`） → `AsyncItemWriter`（汇总 `Future` 后委托真实 writer 写 chunk）

XML：

```xml
<bean id="processor"
   class="org.springframework.batch.integration.async.AsyncItemProcessor">
 <property name="delegate">
   <bean class="your.ItemProcessor"/>
 </property>
 <property name="taskExecutor">
   <bean class="org.springframework.core.task.SimpleAsyncTaskExecutor"/>
 </property>
</bean>
```

Java：

```java
@Bean
public AsyncItemProcessor processor(ItemProcessor itemProcessor, TaskExecutor
taskExecutor) {
   AsyncItemProcessor asyncItemProcessor = new AsyncItemProcessor();
   asyncItemProcessor.setTaskExecutor(taskExecutor);   // 线程池
   asyncItemProcessor.setDelegate(itemProcessor);      // 真实业务逻辑
   return asyncItemProcessor;
}
```

配套的 `AsyncItemWriter`：

```xml
<bean id="itemWriter"
   class="org.springframework.batch.integration.async.AsyncItemWriter">
 <property name="delegate">
   <bean id="itemWriter" class="your.ItemWriter"/>
 </property>
</bean>
```

```java
@Bean
public AsyncItemWriter writer(ItemWriter itemWriter) {
   AsyncItemWriter asyncItemWriter = new AsyncItemWriter();
   asyncItemWriter.setDelegate(itemWriter);
   return asyncItemWriter;
}
```

> [!tip] 记忆要点
> 两个 `delegate` 属性都指向**你自己实现的 bean**：processor 的 delegate 是 `ItemProcessor`，writer 的 delegate 是 `ItemWriter`。
> 与 **分区**、**Chunk** 层级的多线程 Step 不同，异步 processor 只并行**处理**阶段，读写仍在 chunk 线程上。

> [!note] 原文笔标记
> 原文在 Java 版 `AsyncItemProcessor` 前的引导句写作 "The following example shows how to **configuration** the AsyncItemProcessor **in XML**"，但下面给的是 Java 配置，属于原文笔误。

### 13.4.3. Externalizing Batch Process Execution（p231）

> [!abstract] 核心考点
> 前面几节是 **Spring Integration 包裹 Spring Batch**（外层壳）。本节反过来：**Spring Batch 内部使用 Spring Integration**，把 item 甚至 chunk 的处理**委派给外部进程**，从而卸载复杂处理。官方提供两类专用支持：
> - **Remote Chunking（远程分块）**
> - **Remote Partitioning（远程分区）**

#### Remote Chunking（p231）

> [!info] 建议复习原书图表：第 231 页 - 图 30 Remote Chunking
> Manager 读数据、把 chunk 通过中间件发给 Worker，Worker 处理并写回后返回结果。核心结论：**读取在 manager、处理+写入在 worker；通过 `ChunkMessageChannelItemWriter` 发出 chunk 并异步收集结果**。

**关键组件与职责**

| 组件 | 侧 | 职责 |
|---|---|---|
| `ChunkMessageChannelItemWriter` | Manager | 充当 step 的 `ItemWriter`，把 chunk 发出去并收集结果；**发送后不等待**，manager 继续读取和分组 |
| `MessagingTemplate` | Manager | `defaultChannel`=requests，`receiveTimeout`=2000 |
| `ChunkProcessorChunkHandler` | Worker | 接收请求，调用 `handleChunk` 方法 |
| `SimpleChunkProcessor` | Worker | 持有 worker 侧的 `ItemProcessor` + `ItemWriter` |

> [!warning] 重要约束
> - **processor（如果有）不配在 manager 上，而是配在 worker 上**
> - Worker **不需要**访问 Spring Batch 的 `JobRepository`，也不需要实际的作业配置文件
> - 并发控制完全交给 Spring Integration：想排队就用 `QueueChannel`，想直连就用 `DirectChannel`；借助 JMS/AMQP channel adapter 可把 chunk 分发到外部系统

**Manager 侧 step 定义**

XML：

```xml
<job id="personJob">
 <step id="step1">
   <tasklet>
     <chunk reader="itemReader" writer="itemWriter" commit-interval="200"/>
   </tasklet>
   ...
 </step>
</job>
```

Java：

```java
public Job chunkJob(JobRepository jobRepository) {
    return new JobBuilder("personJob", jobRepository)
            .start(stepBuilderFactory.get("step1")
                    .<Person, Person>chunk(200)
                    .reader(itemReader())
                    .writer(itemWriter())
                    .build())
            .build();
}
```

**Manager 侧基础配置（ActiveMQ + JMS）**

XML：

```xml
<bean id="connectionFactory" class="org.apache.activemq.ActiveMQConnectionFactory">
 <property name="brokerURL" value="tcp://localhost:61616"/>
</bean>
<int-jms:outbound-channel-adapter id="jmsRequests" destination-name="requests"/>
<bean id="messagingTemplate"
   class="org.springframework.integration.core.MessagingTemplate">
 <property name="defaultChannel" ref="requests"/>
 <property name="receiveTimeout" value="2000"/>
</bean>
<!-- 注意 scope="step" -->
<bean id="itemWriter"
   class="org.springframework.batch.integration.chunk.ChunkMessageChannelItemWriter"
   scope="step">
 <property name="messagingOperations" ref="messagingTemplate"/>
 <property name="replyChannel" ref="replies"/>
</bean>
<int:channel id="replies">
 <int:queue/>
</int:channel>
<int-jms:message-driven-channel-adapter id="jmsReplies"
   destination-name="replies"
   channel="replies"/>
```

Java：

```java
@Bean
public org.apache.activemq.ActiveMQConnectionFactory connectionFactory() {
   ActiveMQConnectionFactory factory = new ActiveMQConnectionFactory();
   factory.setBrokerURL("tcp://localhost:61616");
   return factory;
}
/*
 * Configure outbound flow (requests going to workers)
 */
@Bean
public DirectChannel requests() {
   return new DirectChannel();
}
@Bean
public IntegrationFlow outboundFlow(ActiveMQConnectionFactory connectionFactory) {
   return IntegrationFlow
           .from(requests())
           .handle(Jms.outboundAdapter(connectionFactory).destination("requests"))
           .get();
}
/*
 * Configure inbound flow (replies coming from workers)
 */
@Bean
public QueueChannel replies() {
   return new QueueChannel();
}
@Bean
public IntegrationFlow inboundFlow(ActiveMQConnectionFactory connectionFactory) {
   return IntegrationFlow
           .from(Jms.messageDrivenChannelAdapter(connectionFactory).destination(
"replies"))
           .channel(replies())
           .get();
}
/*
 * Configure the ChunkMessageChannelItemWriter
 */
@Bean
public ItemWriter<Integer> itemWriter() {
   MessagingTemplate messagingTemplate = new MessagingTemplate();
   messagingTemplate.setDefaultChannel(requests());
   messagingTemplate.setReceiveTimeout(2000);
   ChunkMessageChannelItemWriter<Integer> chunkMessageChannelItemWriter
           = new ChunkMessageChannelItemWriter<>();
   chunkMessageChannelItemWriter.setMessagingOperations(messagingTemplate);
   chunkMessageChannelItemWriter.setReplyChannel(replies());
   return chunkMessageChannelItemWriter;
}
```

**Worker 侧配置**

XML：

```xml
<bean id="connectionFactory" class="org.apache.activemq.ActiveMQConnectionFactory">
 <property name="brokerURL" value="tcp://localhost:61616"/>
</bean>
<int:channel id="requests"/>
<int:channel id="replies"/>
<int-jms:message-driven-channel-adapter id="incomingRequests"
   destination-name="requests"
   channel="requests"/>
<int-jms:outbound-channel-adapter id="outgoingReplies"
   destination-name="replies"
   channel="replies">
</int-jms:outbound-channel-adapter>
<int:service-activator id="serviceActivator"
   input-channel="requests"
   output-channel="replies"
   ref="chunkProcessorChunkHandler"
   method="handleChunk"/>
<bean id="chunkProcessorChunkHandler"
   class="org.springframework.batch.integration.chunk.ChunkProcessorChunkHandler">
 <property name="chunkProcessor">
   <bean class="org.springframework.batch.core.step.item.SimpleChunkProcessor">
     <property name="itemWriter">
       <bean class="io.spring.sbi.PersonItemWriter"/>
     </property>
     <property name="itemProcessor">
       <bean class="io.spring.sbi.PersonItemProcessor"/>
     </property>
   </bean>
 </property>
</bean>
```

Java：

```java
@Bean
public org.apache.activemq.ActiveMQConnectionFactory connectionFactory() {
   ActiveMQConnectionFactory factory = new ActiveMQConnectionFactory();
   factory.setBrokerURL("tcp://localhost:61616");
   return factory;
}
/*
 * Configure inbound flow (requests coming from the manager)
 */
@Bean
public DirectChannel requests() {
   return new DirectChannel();
}
@Bean
public IntegrationFlow inboundFlow(ActiveMQConnectionFactory connectionFactory) {
   return IntegrationFlow
           .from(Jms.messageDrivenChannelAdapter(connectionFactory).destination(
"requests"))
           .channel(requests())
           .get();
}
/*
 * Configure outbound flow (replies going to the manager)
 */
@Bean
public DirectChannel replies() {
   return new DirectChannel();
}
@Bean
public IntegrationFlow outboundFlow(ActiveMQConnectionFactory connectionFactory) {
   return IntegrationFlow
           .from(replies())
           .handle(Jms.outboundAdapter(connectionFactory).destination("replies"))
           .get();
}
/*
 * Configure the ChunkProcessorChunkHandler
 */
@Bean
@ServiceActivator(inputChannel = "requests", outputChannel = "replies")
public ChunkProcessorChunkHandler<Integer> chunkProcessorChunkHandler() {
   ChunkProcessor<Integer> chunkProcessor
           = new SimpleChunkProcessor<>(itemProcessor(), itemWriter());
   ChunkProcessorChunkHandler<Integer> chunkProcessorChunkHandler
           = new ChunkProcessorChunkHandler<>();
   chunkProcessorChunkHandler.setChunkProcessor(chunkProcessor);
   return chunkProcessorChunkHandler;
}
```

**`@EnableBatchIntegration` 简化配置（自 4.1 起）**

> [!tip] 省心做法
> `@EnableBatchIntegration` 提供两个可自动注入的 bean，免掉手工拼装 `ChunkMessageChannelItemWriter` / `MessagingTemplate` / `SimpleChunkProcessor` / `ChunkProcessorChunkHandler`：
> - `RemoteChunkingManagerStepBuilderFactory`：配置 manager step
> - `RemoteChunkingWorkerBuilder`：配置 worker 的 integration flow

Manager 侧声明三件事：① 读取 item 的 `ItemReader`；② 发送请求的输出通道（Outgoing requests）；③ 接收结果的输入通道（Incoming replies）。

Worker 侧三件事：① 在输入通道监听 manager 请求；② 对每个请求用配置好的 `ItemProcessor`/`ItemWriter` 调用 `ChunkProcessorChunkHandler.handleChunk`；③ 在输出通道回送结果。

```java
@EnableBatchIntegration
@EnableBatchProcessing
public class RemoteChunkingJobConfiguration {
   @Configuration
   public static class ManagerConfiguration {
       @Autowired
       private RemoteChunkingManagerStepBuilderFactory managerStepBuilderFactory;
       @Bean
       public TaskletStep managerStep() {
           return this.managerStepBuilderFactory.get("managerStep")
                      .chunk(100)
                      .reader(itemReader())
                      .outputChannel(requests()) // requests sent to workers
                      .inputChannel(replies())   // replies received from workers
                      .build();
       }
       // Middleware beans setup omitted
   }
   @Configuration
   public static class WorkerConfiguration {
       @Autowired
       private RemoteChunkingWorkerBuilder workerBuilder;
       @Bean
       public IntegrationFlow workerFlow() {
           return this.workerBuilder
                      .itemProcessor(itemProcessor())
                      .itemWriter(itemWriter())
                      .inputChannel(requests()) // requests received from the manager
                      .outputChannel(replies()) // replies sent to the manager
                      .build();
       }
       // Middleware beans setup omitted
   }
}
```

#### Remote Partitioning（p240）

> [!info] 建议复习原书图表：第 240 页 - 图 32 Remote Partitioning
> Manager 把"执行某个完整 step"的指令发给多个 Worker，每个 Worker 拥有**自己的** `ItemReader`/`ItemProcessor`/`ItemWriter`。核心结论：**远程分区解决的是 I/O 瓶颈（而非处理瓶颈），发送的是"工作描述"而不是数据本身**。

**与 Remote Chunking 的对比（复习必背）**

| 维度 | Remote Chunking | Remote Partitioning |
|---|---|---|
| 瓶颈 | item **处理**耗时 | 关联 **I/O** 耗时 |
| 传输内容 | 实际的 item 数据（chunk） | step 执行指令（`StepExecutionRequest`） |
| Worker 持有 | 只有 `ItemProcessor` + `ItemWriter` | 完整的 `ItemReader` + `ItemProcessor` + `ItemWriter` |
| 关键组件 | `ChunkMessageChannelItemWriter` / `ChunkProcessorChunkHandler` | `MessageChannelPartitionHandler` / `StepExecutionRequestHandler` |
| 与 **JobRepository** | Worker 不需要访问 | Worker 需要（经 `JobExplorer` + `StepLocator`） |

**跨 JVM 远程分区需要两个额外组件**

1. 一个 **remoting fabric 或 grid 环境**（如 JMS、AMQP）
2. 一个支持该 fabric 的 **`PartitionHandler` 实现** → `MessageChannelPartitionHandler`

`MessageChannelPartitionHandler` 用 `MessageChannel` 实例向远端 worker 发指令、收响应，**从具体传输（JMS/AMQP）中抽象出来**。

**Manager + Worker 配置（JMS，XML）**

```xml
<bean id="partitionHandler"
  class=
"org.springframework.batch.integration.partition.MessageChannelPartitionHandler">
 <property name="stepName" value="step1"/>
 <property name="gridSize" value="3"/>
 <property name="replyChannel" ref="outbound-replies"/>
 <property name="messagingOperations">
   <bean class="org.springframework.integration.core.MessagingTemplate">
     <property name="defaultChannel" ref="outbound-requests"/>
     <property name="receiveTimeout" value="100000"/>
   </bean>
 </property>
</bean>
<int:channel id="outbound-requests"/>
<int-jms:outbound-channel-adapter destination="requestsQueue"
   channel="outbound-requests"/>
<int:channel id="inbound-requests"/>
<int-jms:message-driven-channel-adapter destination="requestsQueue"
   channel="inbound-requests"/>
<bean id="stepExecutionRequestHandler"
   class="
org.springframework.batch.integration.partition.StepExecutionRequestHandler">
 <property name="jobExplorer" ref="jobExplorer"/>
 <property name="stepLocator" ref="stepLocator"/>
</bean>
<int:service-activator ref="stepExecutionRequestHandler" input-channel="inbound-
requests"
   output-channel="outbound-staging"/>
<int:channel id="outbound-staging"/>
<int-jms:outbound-channel-adapter destination="stagingQueue"
   channel="outbound-staging"/>
<int:channel id="inbound-staging"/>
<int-jms:message-driven-channel-adapter destination="stagingQueue"
   channel="inbound-staging"/>
<int:aggregator ref="partitionHandler" input-channel="inbound-staging"
   output-channel="outbound-replies"/>
<int:channel id="outbound-replies">
 <int:queue/>
</int:channel>
<bean id="stepLocator"
   class="org.springframework.batch.integration.partition.BeanFactoryStepLocator" />
```

> [!note] 消息流梳理（XML 版，易混）
> `partitionHandler` → `outbound-requests` → JMS `requestsQueue` → `inbound-requests` → `stepExecutionRequestHandler`（worker 执行）→ `outbound-staging` → JMS `stagingQueue` → `inbound-staging` → **aggregator(partitionHandler)** 聚合 → `outbound-replies`（队列）→ 被 `partitionHandler.replyChannel` 取走。
> 即：**requests / staging / replies 三段通道 + 一个聚合器**。

**Java 配置（Manager 侧）**

```java
/*
 * Configuration of the manager side
 */
@Bean
public PartitionHandler partitionHandler() {
   MessageChannelPartitionHandler partitionHandler = new
MessageChannelPartitionHandler();
   partitionHandler.setStepName("step1");
   partitionHandler.setGridSize(3);
   partitionHandler.setReplyChannel(outboundReplies());
   MessagingTemplate template = new MessagingTemplate();
   template.setDefaultChannel(outboundRequests());
   template.setReceiveTimeout(100000);
   partitionHandler.setMessagingOperations(template);
   return partitionHandler;
}
@Bean
public QueueChannel outboundReplies() {
   return new QueueChannel();
}
@Bean
public DirectChannel outboundRequests() {
   return new DirectChannel();
}
@Bean
public IntegrationFlow outboundJmsRequests() {
   return IntegrationFlow.from("outboundRequests")
           .handle(Jms.outboundGateway(connectionFactory())
                   .requestDestination("requestsQueue"))
           .get();
}
@Bean
@ServiceActivator(inputChannel = "inboundStaging")
public AggregatorFactoryBean partitioningMessageHandler() throws Exception {
   AggregatorFactoryBean aggregatorFactoryBean = new AggregatorFactoryBean();
   aggregatorFactoryBean.setProcessorBean(partitionHandler());
   aggregatorFactoryBean.setOutputChannel(outboundReplies());
   // configure other propeties of the aggregatorFactoryBean
   return aggregatorFactoryBean;
}
@Bean
public DirectChannel inboundStaging() {
   return new DirectChannel();
}
@Bean
public IntegrationFlow inboundJmsStaging() {
   return IntegrationFlow
           .from(Jms.messageDrivenChannelAdapter(connectionFactory())
                   .configureListenerContainer(c -> c.subscriptionDurable(false))
                   .destination("stagingQueue"))
           .channel(inboundStaging())
           .get();
}
```

**Java 配置（Worker 侧）**

```java
/*
 * Configuration of the worker side
 */
@Bean
public StepExecutionRequestHandler stepExecutionRequestHandler() {
   StepExecutionRequestHandler stepExecutionRequestHandler = new
StepExecutionRequestHandler();
   stepExecutionRequestHandler.setJobExplorer(jobExplorer);
   stepExecutionRequestHandler.setStepLocator(stepLocator());
   return stepExecutionRequestHandler;
}
@Bean
@ServiceActivator(inputChannel = "inboundRequests", outputChannel = "outboundStaging")
public StepExecutionRequestHandler serviceActivator() throws Exception {
   return stepExecutionRequestHandler();
}
@Bean
public DirectChannel inboundRequests() {
   return new DirectChannel();
}
public IntegrationFlow inboundJmsRequests() {
   return IntegrationFlow
           .from(Jms.messageDrivenChannelAdapter(connectionFactory())
                   .configureListenerContainer(c -> c.subscriptionDurable(false))
                   .destination("requestsQueue"))
           .channel(inboundRequests())
           .get();
}
@Bean
public DirectChannel outboundStaging() {
   return new DirectChannel();
}
@Bean
public IntegrationFlow outboundJmsStaging() {
   return IntegrationFlow.from("outboundStaging")
           .handle(Jms.outboundGateway(connectionFactory())
                   .requestDestination("stagingQueue"))
           .get();
}
```

> [!warning] 别忘了收口
> 必须保证 step 的 **partition handler 属性指向 `partitionHandler` bean**，否则远程分区不会生效：

```xml
<job id="personJob">
 <step id="step1.manager">
   <partition partitioner="partitioner" handler="partitionHandler"/>
   ...
 </step>
</job>
```

```java
   public Job personJob(JobRepository jobRepository) {
       return new JobBuilder("personJob", jobRepository)
               .start(stepBuilderFactory.get("step1.manager")
                       .partitioner("step1.worker", partitioner())
                       .partitionHandler(partitionHandler())
                       .build())
               .build();
   }
```

**`@EnableBatchIntegration` 简化远程分区**

提供两个 bean：

- `RemotePartitioningManagerStepBuilderFactory`：配置 manager step
- `RemotePartitioningWorkerStepBuilderFactory`：配置 worker step

> [!info] 建议复习原书图表：第 244 页 - 图 33 / 图 34 Remote Partitioning Configuration
> 图 33 = 基于 **job repository 轮询**（manager 配置 poll interval 与 timeout）；图 34 = 基于 **replies 聚合**（manager 配置 inputChannel 收结果）。核心结论：**远程分区有两种回传结果的方式——轮询 JobRepository 或聚合 worker 回复**。

```java
@Configuration
@EnableBatchProcessing
@EnableBatchIntegration
public class RemotePartitioningJobConfiguration {
   @Configuration
   public static class ManagerConfiguration {
       @Autowired
       private RemotePartitioningManagerStepBuilderFactory managerStepBuilderFactory;
       @Bean
       public Step managerStep() {
                return this.managerStepBuilderFactory
                   .get("managerStep")
                   .partitioner("workerStep", partitioner())
                   .gridSize(10)
                   .outputChannel(outgoingRequestsToWorkers())
                   .inputChannel(incomingRepliesFromWorkers())
                   .build();
       }
       // Middleware beans setup omitted
   }
   @Configuration
   public static class WorkerConfiguration {
       @Autowired
       private RemotePartitioningWorkerStepBuilderFactory workerStepBuilderFactory;
       @Bean
       public Step workerStep() {
                return this.workerStepBuilderFactory
                   .get("workerStep")
                   .inputChannel(incomingRequestsFromManager())
                   .outputChannel(outgoingRepliesToManager())
                   .chunk(100)
                   .reader(itemReader())
                   .processor(itemProcessor())
                   .writer(itemWriter())
                   .build();
       }
       // Middleware beans setup omitted
   }
}
```

> [!note] 原文笔标记
> - 图 33 与图 34 的图题出现在正文之后，且原文只用一句 "These APIs take care of configuring a number of components, as the following diagrams show" 带过，未逐个解释。
> - Java 远程分区示例中仍使用 v4 的 `stepBuilderFactory`；`AggregatorFactoryBean` 注释里 "propeties" 为原文拼写错误。

## 14. Monitoring and metrics（p248）

> [!abstract] 核心考点
> 自 **4.2 版本**起，Spring Batch 基于 **Micrometer** 提供监控与指标。指标**无需任何特定配置**即可采集，全部注册在 Micrometer 的 **global registry** 中，前缀为 `spring.batch`。

### 14.1. Built-in metrics（p248）

| Metric Name | Type | Description | Tags |
|---|---|---|---|
| `spring.batch.job` | `TIMER` | Duration of job execution | `name`, `status` |
| `spring.batch.job.active` | `LONG_TASK_TIMER` | Currently active jobs | `name` |
| `spring.batch.step` | `TIMER` | Duration of step execution | `name`, `job.name`, `status` |
| `spring.batch.step.active` | `LONG_TASK_TIMER` | Currently active step | `name` |
| `spring.batch.item.read` | `TIMER` | Duration of item reading | `job.name`, `step.name`, `status` |
| `spring.batch.item.process` | `TIMER` | Duration of item processing | `job.name`, `step.name`, `status` |
| `spring.batch.chunk.write` | `TIMER` | Duration of chunk writing | `job.name`, `step.name`, `status` |

> [!note] status 取值
> `status` 标签只有两种取值：**`SUCCESS`** 或 **`FAILURE`**。

> [!tip] 记忆要点
> 6 个 `TIMER` + 2 个 `LONG_TASK_TIMER`；`job` 级只带 `name`，`step` 级多带 `job.name`，`item/chunk` 级带 `job.name` + `step.name`。**粒度越细，标签越多**。

### 14.2. Custom metrics（p248）

推荐**直接使用 Micrometer API**。下面是对 `Tasklet` 计时的完整示例：

```java
import io.micrometer.core.instrument.Metrics;
import io.micrometer.core.instrument.Timer;
import org.springframework.batch.core.StepContribution;
import org.springframework.batch.core.scope.context.ChunkContext;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.batch.repeat.RepeatStatus;
public class MyTimedTasklet implements Tasklet {
   @Override
   public RepeatStatus execute(StepContribution contribution, ChunkContext
chunkContext) {
       Timer.Sample sample = Timer.start(Metrics.globalRegistry);
       String status = "success";
       try {
           // do some work
       } catch (Exception e) {
           // handle exception
           status = "failure";
       } finally {
           sample.stop(Timer.builder("my.tasklet.timer")
                   .description("Duration of MyTimedTasklet")
                   .tag("status", status)
                   .register(Metrics.globalRegistry));
       }
       return RepeatStatus.FINISHED;
   }
}
```

### 14.3. Disabling Metrics（p249）

> [!warning] 易错点
> **Spring Batch 没有提供禁用 Micrometer 指标的功能**。指标采集本质上与日志同类，禁用要在 **Micrometer 侧**做。
> 因为 Spring Batch 把指标存放在 Micrometer 的 global registry 且前缀为 `spring.batch`，可用 `MeterFilter` 按前缀 deny：

```java
Metrics.globalRegistry.config().meterFilter(MeterFilter.denyNameStartsWith("spring.batch"))
```

## 15. Tracing（p250）

> [!abstract] 核心考点
> 自 **版本 5** 起，Spring Batch 通过 Micrometer 的 **Observation API** 提供 tracing：
> - 使用 `@EnableBatchProcessing` 时 **默认启用**
> - Spring Batch 会为**每次 job execution 创建一条 trace**，为**每次 step execution 创建一个 span**

> [!warning] 非 `@EnableBatchProcessing` 场景
> 如果你没有使用 `@EnableBatchProcessing`，**必须在应用上下文中注册一个 `BatchObservabilityBeanPostProcessor`**，它会自动为你的 job 和 step bean 装配 Micrometer 的可观测性。

> [!question] 自测
> Q：为什么 v5 的 tracing 与 metrics 是两套机制？
> A：metrics 走 Micrometer 的 meter registry（自 4.2），tracing 走 Micrometer 的 **Observation API（自 5.0）**；后者同时可产出 metrics 与 spans。

## 附录 A：List of ItemReaders and ItemWriters（p251）

> [!abstract] 核心考点
> 这是**速查清单**：把全书散落的 `[[ItemReader]]` / `[[ItemWriter]]` 实现集中成两张表（Table 19 / Table 20）。复习时用它做**自查**：看到名字能否立刻说出适用场景、是否支持 `[[ItemStream]]`、是否可重启。

### A.1. Item Readers（p251）

**Table 19. Available Item Readers**

| Item Reader | 说明（原文要点 + 复习提示） |
|---|---|
| `AbstractItemCountingItemStreamItemReader` | 抽象基类，通过**统计 ItemReader 返回的 item 数量**来提供基础重启能力 |
| `AggregateItemReader` | 把注入的 `ItemReader` 攒起来的对象**打包成一个 `List` 作为单个 item 输出**；必须作为**自定义 ItemReader 的包装器**使用，自定义 reader 需通过返回 `AggregateItem`（`isHeader()` / `isFooter()` 返回 true）标记记录边界。**注意：不在 Spring Batch 库内，只是 `spring-batch-samples` 中的样例** |
| `AmqpItemReader` | 给定 `AmqpTemplate`，提供同步 receive；`receiveAndConvert()` 可直接收 POJO |
| `KafkaItemReader` | 从 Kafka topic 读消息，可配置读**同一 topic 的多个分区**；把 **message offset 存进 ExecutionContext** 以支持重启 |
| `FlatFileItemReader` | 读平面文件，含 `ItemStream` 与 Skippable 能力 |
| `HibernateCursorItemReader` | 基于 **HQL 游标**读取 |
| `HibernatePagingItemReader` | 基于**分页 HQL 查询**读取 |
| `ItemReaderAdapter` | 把**任意类**适配成 `ItemReader` 接口 |
| `JdbcCursorItemReader` | 基于 JDBC **数据库游标**读取 |
| `JdbcPagingItemReader` | 给定 SQL 语句**分页遍历行**，大数据集也不会 OOM |
| `JmsItemReader` | 给定 `JmsOperations` 与 destination，通过 `JmsOperations#receive()` 提供 item |
| `JpaPagingItemReader` | 给定 **JPQL** 语句分页遍历行 |
| `ListItemReader` | 从 `List` 中**一次一个**地提供 item |
| `MongoItemReader` | 给定 `MongoOperations` 与 JSON 版 MongoDB 查询，走 `MongoOperations#find()` |
| `Neo4jItemReader` | 给定 `Neo4jOperations` 与 Cypher 查询组件，走 `Neo4jOperations.query` |
| `RepositoryItemReader` | 给定 Spring Data `PagingAndSortingRepository`、`Sort` 与要执行的方法名 |
| `StoredProcedureItemReader` | 从**存储过程**执行结果产生的数据库游标读取 |
| `StaxEventItemReader` | 基于 **StAX** 读取（XML） |
| `JsonItemReader` | 从 JSON 文档读取 item |

> [!tip] 分类记忆
> - **文件类**：`FlatFileItemReader`、`StaxEventItemReader`、`JsonItemReader`
> - **数据库游标类**：`JdbcCursorItemReader`、`HibernateCursorItemReader`、`StoredProcedureItemReader`
> - **数据库分页类**：`JdbcPagingItemReader`、`JpaPagingItemReader`、`HibernatePagingItemReader`、`RepositoryItemReader`
> - **消息类**：`AmqpItemReader`、`JmsItemReader`、`KafkaItemReader`
> - **NoSQL**：`MongoItemReader`、`Neo4jItemReader`
> - **胶水类**：`ItemReaderAdapter`、`ListItemReader`、`AggregateItemReader`、`AbstractItemCountingItemStreamItemReader`

### A.2. Item Writers（p252）

**Table 20. Available Item Writers**

| Item Writer | 说明 |
|---|---|
| `AbstractItemStreamItemWriter` | 抽象基类，同时组合 `ItemStream` 与 `ItemWriter` 接口 |
| `AmqpItemWriter` | 给定 `AmqpTemplate`，同步 send；`convertAndSend(Object)` 可发 POJO |
| `CompositeItemWriter` | 把 item **依次传给注入的 `List<ItemWriter>` 中每个 writer 的 write 方法** |
| `FlatFileItemWriter` | 写平面文件，含 `ItemStream` 与 Skippable 能力 |
| `HibernateItemWriter` | **Hibernate session 感知**，处理非 hibernate-aware writer 不需要关心的**事务相关工作**，然后**委托另一个 item writer** 做真正的写入 |
| `ItemWriterAdapter` | 把任意类适配成 `ItemWriter` 接口 |
| `JdbcBatchItemWriter` | 使用 `PreparedStatement` 的 **batching 特性**（若可用），并能采取初步措施在 flush 时定位失败 |
| `JmsItemWriter` | 用 `JmsOperations#convertAndSend()` 写到**默认队列** |
| `JpaItemWriter` | **JPA `EntityManager` 感知**，处理事务相关工作后委托另一个 writer |
| `KafkaItemWriter` | 用 `KafkaTemplate#sendDefault(Object, Object)` 写到**默认 topic**，用 `Converter` 从 item 映射 key；可配置 **delete 标志**发送删除事件 |
| `MimeMessageItemWriter` | 用 Spring 的 `JavaMailSender`，把 `MimeMessage` 类型的 item 作为邮件发送 |
| `MongoItemWriter` | 走 `MongoOperations.save(Object)`；**实际写入被延迟到事务提交前的最后一刻** |
| `Neo4jItemWriter` | 走 `Neo4jOperations` 的 `save(Object)` 或 `delete(Object)`，取决于配置 |
| `PropertyExtractingDelegatingItemWriter` | 继承 `AbstractMethodInvokingDelegator`，**动态构造参数**：按注入的字段名数组，用 `SpringBeanWrapper` 从 item 字段取值 |
| `RepositoryItemWriter` | 给定 Spring Data `CrudRepository`，用配置指定的方法保存 |
| `StaxEventItemWriter` | 用 `Marshaller` 把每个 item 转 XML，再用 StAX 写到 XML 文件 |
| `JsonFileItemWriter` | 用 `JsonObjectMarshaller` 把每个 item 转 JSON 写到 JSON 文件 |

> [!note] 原文笔标记
> A.1 表中 `Neo4jItemReader` 描述里 "Cyhper" 应为 **Cypher**；该表按字母序排列，但 `JsonItemReader` 被放在 A.1 表末尾而非字母位置，属原文排版不一致。

## 附录 B：Meta-Data Schema（p255）

### B.1. Overview（p255）

> [!abstract] 核心考点
> 元数据表与 Java 领域对象**一一对应**：
> `JobInstance` → `BATCH_JOB_INSTANCE`；`JobExecution` → `BATCH_JOB_EXECUTION`；`JobParameters` → `BATCH_JOB_EXECUTION_PARAMS`；`StepExecution` → `BATCH_STEP_EXECUTION`；`ExecutionContext` → `BATCH_JOB_EXECUTION_CONTEXT` **和** `BATCH_STEP_EXECUTION_CONTEXT`。
> `JobRepository` 负责把每个 Java 对象保存到正确的表中。

> [!info] 建议复习原书图表：第 255 页 - 图 35 Spring Batch Meta-Data ERD
> 六张表的 ERD。核心结论：**`BATCH_JOB_INSTANCE` 位于整个层级结构的顶端**，其余表通过 `JOB_INSTANCE_ID` / `JOB_EXECUTION_ID` / `STEP_EXECUTION_ID` 一层层向下挂载。

> [!note] 数据类型说明
> 附录中的建表语句使用的是**尽可能通用**的数据类型。Spring Batch 为多种数据库提供了多份 schema 示例，**因厂商差异，实际数据类型会不同**。

#### B.1.1. Example DDL Scripts（p255）

- Spring Batch **Core JAR** 内含针对多种数据库平台的建表脚本，可被 job repository factory bean（或等价命名空间）**自动探测**
- 文件名形如 **`schema-*.sql`**，`*` 为目标数据库平台的短名
- 位于包 **`org.springframework.batch.core`**
- 可直接用，也可按需加索引和约束

#### B.1.2. Migration DDL Scripts（p255）

升级版本时需要执行的迁移脚本，位于 Core Jar 的 **`org/springframework/batch/core/migration`**，按引入版本号分目录：

| 目录 | 用途 |
|---|---|
| `2.2` | 从 2.2 之前版本迁移到 2.2 |
| `4.1` | 从 4.1 之前版本迁移到 4.1 |

#### B.1.3. Version（p256）

> [!warning] 乐观锁（必考）
> 多张表都有 `version` 列。Spring Batch 对数据库更新采用**乐观锁策略**：
> - 每次记录被"touch"（更新）时，`version` 值 **+1**
> - repository 回存时若发现 version 已变 → 抛出 **`OptimisticLockingFailureException`**，表示发生了并发访问错误
> - 为什么必要：**不同批处理作业可能跑在不同机器上，但共用同一套数据库表**

#### B.1.4. Identity（p256）

> [!tip] 为什么不用数据库自增主键？
> `BATCH_JOB_INSTANCE`、`BATCH_JOB_EXECUTION`、`BATCH_STEP_EXECUTION` 各有一个 `*_ID` 主键列，但它们**不是数据库生成的键**，而是由**独立的序列（sequence）**生成。
> 原因：插入领域对象后，需要把生成的键**设置回 Java 对象本身**，以便在 Java 中唯一标识。虽然 JDBC 3.0+ 驱动支持 database-generated keys，但 Spring Batch **不强制要求该特性**，改用序列。

标准序列定义：

```sql
CREATE SEQUENCE BATCH_STEP_EXECUTION_SEQ;
CREATE SEQUENCE BATCH_JOB_EXECUTION_SEQ;
CREATE SEQUENCE BATCH_JOB_SEQ;
```

不支持序列的数据库（如 MySQL）用**表模拟序列**：

```sql
CREATE TABLE BATCH_STEP_EXECUTION_SEQ (ID BIGINT NOT NULL) type=InnoDB;
INSERT INTO BATCH_STEP_EXECUTION_SEQ values(0);
CREATE TABLE BATCH_JOB_EXECUTION_SEQ (ID BIGINT NOT NULL) type=InnoDB;
INSERT INTO BATCH_JOB_EXECUTION_SEQ values(0);
CREATE TABLE BATCH_JOB_SEQ (ID BIGINT NOT NULL) type=InnoDB;
INSERT INTO BATCH_JOB_SEQ values(0);
```

由 Spring 核心类 **`MySQLMaxValueIncrementer`** 递增该列，达到类似序列的效果。

### B.2. The BATCH_JOB_INSTANCE Table（p256）

```sql
CREATE TABLE BATCH_JOB_INSTANCE  (
  JOB_INSTANCE_ID BIGINT  PRIMARY KEY ,
  VERSION BIGINT,
  JOB_NAME VARCHAR(100) NOT NULL ,
  JOB_KEY VARCHAR(32) NOT NULL
);
```

| 列 | 含义 |
|---|---|
| `JOB_INSTANCE_ID` | 唯一标识该 instance 的 ID，也是主键；可由 `JobInstance.getId()` 取得 |
| `VERSION` | 见 B.1.3 乐观锁 |
| `JOB_NAME` | 来自 `Job` 对象的作业名；**用于标识 instance，必须非空** |
| `JOB_KEY` | **`JobParameters` 的序列化结果**，用于区分同一 job 的不同 instance（同名的 `JobInstance` 必须有不同的 `JobParameters`，因此 `JOB_KEY` 不同） |

### B.3. The BATCH_JOB_EXECUTION_PARAMS Table（p257）

> [!abstract] 核心考点
> 保存 `JobParameters` 的 0 个或多个 key/value 对，是"作业用什么参数跑过"的记录。**对每个参与生成作业标识的参数，`IDENTIFYING` 标志为 true**。
> 该表是**反规范化（denormalized）**的：不是每种类型一张表，而是**一张表 + 一个类型列**。

```sql
CREATE TABLE BATCH_JOB_EXECUTION_PARAMS  (
   JOB_EXECUTION_ID BIGINT NOT NULL ,
   PARAMETER_NAME VARCHAR(100) NOT NULL ,
   PARAMETER_TYPE VARCHAR(100) NOT NULL ,
   PARAMETER_VALUE VARCHAR(2500) ,
   IDENTIFYING CHAR(1) NOT NULL ,
   constraint JOB_EXEC_PARAMS_FK foreign key (JOB_EXECUTION_ID)
   references BATCH_JOB_EXECUTION(JOB_EXECUTION_ID)
);
```

| 列 | 含义 |
|---|---|
| `JOB_EXECUTION_ID` | 外键，指向 `BATCH_JOB_EXECUTION`；**每次执行可能有多行**（多个 key/value 对） |
| `PARAMETER_NAME` | 参数名 |
| `PARAMETER_TYPE` | 参数类型的**全限定名** |
| `PARAMETER_VALUE` | 参数值 |
| `IDENTIFYING` | 该参数是否参与构成相关 `JobInstance` 的标识 |

> [!note] 无主键
> 该表**没有主键**——框架用不上，所以不要求。如需可自行添加数据库生成的主键，**不会影响框架**。

### B.4. The BATCH_JOB_EXECUTION Table（p258）

```sql
CREATE TABLE BATCH_JOB_EXECUTION  (
  JOB_EXECUTION_ID BIGINT  PRIMARY KEY ,
  VERSION BIGINT,
  JOB_INSTANCE_ID BIGINT NOT NULL,
  CREATE_TIME TIMESTAMP NOT NULL,
  START_TIME TIMESTAMP DEFAULT NULL,
  END_TIME TIMESTAMP DEFAULT NULL,
  STATUS VARCHAR(10),
  EXIT_CODE VARCHAR(20),
  EXIT_MESSAGE VARCHAR(2500),
  LAST_UPDATED TIMESTAMP,
  constraint JOB_INSTANCE_EXECUTION_FK foreign key (JOB_INSTANCE_ID)
  references BATCH_JOB_INSTANCE(JOB_INSTANCE_ID)
) ;
```

| 列 | 含义 |
|---|---|
| `JOB_EXECUTION_ID` | 主键，唯一标识本次执行，由 `JobExecution.getId()` 取得 |
| `VERSION` | 乐观锁版本号 |
| `JOB_INSTANCE_ID` | 外键，指向 `BATCH_JOB_INSTANCE`；**一个 instance 可以有多次 execution** |
| `CREATE_TIME` | 执行被**创建**的时间 |
| `START_TIME` | 执行被**启动**的时间 |
| `END_TIME` | 执行**结束**时间（不论成功失败）。**作业当前没在跑但此列为空 → 说明发生过某种错误，框架未能在失败前完成最后一次保存** |
| `STATUS` | 执行状态字符串（COMPLETED、STARTED 等），对象表示是 `BatchStatus` 枚举 |
| `EXIT_CODE` | 退出码；命令行作业下可转成数字 |
| `EXIT_MESSAGE` | 退出详情；失败时**可能包含尽可能多的堆栈信息** |
| `LAST_UPDATED` | 该执行最后一次被持久化的时间 |

> [!warning] 排错要点
> `END_TIME` 为空且作业未运行 = **异常终止信号**。这是判断"上次跑挂了"的关键字段。

### B.5. The BATCH_STEP_EXECUTION Table（p259）

```sql
CREATE TABLE BATCH_STEP_EXECUTION  (
  STEP_EXECUTION_ID BIGINT  PRIMARY KEY ,
  VERSION BIGINT NOT NULL,
  STEP_NAME VARCHAR(100) NOT NULL,
  JOB_EXECUTION_ID BIGINT NOT NULL,
  START_TIME TIMESTAMP NOT NULL ,
  END_TIME TIMESTAMP DEFAULT NULL,
  STATUS VARCHAR(10),
  COMMIT_COUNT BIGINT ,
  READ_COUNT BIGINT ,
  FILTER_COUNT BIGINT ,
  WRITE_COUNT BIGINT ,
  READ_SKIP_COUNT BIGINT ,
  WRITE_SKIP_COUNT BIGINT ,
  PROCESS_SKIP_COUNT BIGINT ,
  ROLLBACK_COUNT BIGINT ,
  EXIT_CODE VARCHAR(20) ,
  EXIT_MESSAGE VARCHAR(2500) ,
  LAST_UPDATED TIMESTAMP,
  constraint JOB_EXECUTION_STEP_FK foreign key (JOB_EXECUTION_ID)
  references BATCH_JOB_EXECUTION(JOB_EXECUTION_ID)
) ;
```

| 列 | 含义 |
|---|---|
| `STEP_EXECUTION_ID` | 主键，由 `StepExecution.getId()` 取得 |
| `VERSION` | 乐观锁版本号 |
| `STEP_NAME` | 该执行所属 step 名 |
| `JOB_EXECUTION_ID` | 外键指向 `BATCH_JOB_EXECUTION`；**给定 JobExecution + 给定 Step 名，只能有一个 StepExecution** |
| `START_TIME` / `END_TIME` | 开始/结束时间（同 B.4，`END_TIME` 空且未运行 = 出错） |
| `STATUS` | `BatchStatus` 枚举的字符串表示 |
| `COMMIT_COUNT` | 本次执行中 step **提交事务的次数** |
| `READ_COUNT` | 本次执行**读到的** item 数 |
| `FILTER_COUNT` | 本次执行**被过滤掉**的 item 数 |
| `WRITE_COUNT` | 本次执行**已写入并提交**的 item 数 |
| `READ_SKIP_COUNT` | 读阶段跳过的 item 数 |
| `WRITE_SKIP_COUNT` | 写阶段跳过的 item 数 |
| `PROCESS_SKIP_COUNT` | 处理阶段跳过的 item 数 |
| `ROLLBACK_COUNT` | 回滚次数；**包含每次回滚——重试导致的回滚、以及 skip 恢复过程中的回滚** |
| `EXIT_CODE` / `EXIT_MESSAGE` / `LAST_UPDATED` | 同 B.4 |

> [!tip] 三对易混计数（必背）
> - `READ_COUNT` vs `WRITE_COUNT`：读了 ≠ 写了（中间可能被 `ItemProcessor` 过滤）
> - `FILTER_COUNT` vs `*_SKIP_COUNT`：**过滤是业务主动返回 null**（不算失败），**跳过是异常被 skip 策略吞掉**
> - `ROLLBACK_COUNT` **包含重试回滚**，所以它可以远大于失败次数

### B.6. The BATCH_JOB_EXECUTION_CONTEXT Table（p260）

```sql
CREATE TABLE BATCH_JOB_EXECUTION_CONTEXT  (
  JOB_EXECUTION_ID BIGINT PRIMARY KEY,
  SHORT_CONTEXT VARCHAR(2500) NOT NULL,
  SERIALIZED_CONTEXT CLOB,
  constraint JOB_EXEC_CTX_FK foreign key (JOB_EXECUTION_ID)
  references BATCH_JOB_EXECUTION(JOB_EXECUTION_ID)
) ;
```

| 列 | 含义 |
|---|---|
| `JOB_EXECUTION_ID` | 外键，指向所属 `JobExecution`；**一个执行可能关联多行** |
| `SHORT_CONTEXT` | `SERIALIZED_CONTEXT` 的**字符串版本** |
| `SERIALIZED_CONTEXT` | 整个 context 的**序列化结果** |

> [!abstract] 作用
> 每个 `JobExecution` **恰好一个** Job ExecutionContext，保存作业级数据，通常是**失败后需要恢复的状态**，以便 `JobInstance` 能"从中断处继续（start where it left off）"。

### B.7. The BATCH_STEP_EXECUTION_CONTEXT Table（p261）

```sql
CREATE TABLE BATCH_STEP_EXECUTION_CONTEXT  (
  STEP_EXECUTION_ID BIGINT PRIMARY KEY,
  SHORT_CONTEXT VARCHAR(2500) NOT NULL,
  SERIALIZED_CONTEXT CLOB,
  constraint STEP_EXEC_CTX_FK foreign key (STEP_EXECUTION_ID)
  references BATCH_STEP_EXECUTION(STEP_EXECUTION_ID)
) ;
```

| 列 | 含义 |
|---|---|
| `STEP_EXECUTION_ID` | 外键，指向所属 `StepExecution`；**一个执行可能关联多行** |
| `SHORT_CONTEXT` | `SERIALIZED_CONTEXT` 的字符串版本 |
| `SERIALIZED_CONTEXT` | 整个 context 的序列化结果 |

> [!note] 与 B.6 的关系
> 每个 `StepExecution` 一个 ExecutionContext。这里正是 `[[ItemStream]]` 的 `update(ExecutionContext)` 写入 `read.count` 等读游标的地方——**不注册 ItemStream 就等于丢状态**。

### B.8. Archiving（p261）

> [!warning] 归档的三个坑（必考）
> 因为每次运行都会在**多张表**留下记录，通常需要为元数据表制定归档策略。表本身被设计成"展示过去发生了什么"，**一般不影响作业运行**——但有几个与**重启**相关的显著例外：
> 1. 框架用元数据表判断某个 `JobInstance` **是否曾经运行过**；若运行过且作业**不可重启** → 抛异常
> 2. 如果一个 `JobInstance` 的条目在**未成功完成**的情况下被删除，框架会认为**这是一个新作业，而不是重启**
> 3. 作业重启时，框架使用已持久化到 `ExecutionContext` 的数据来**恢复 Job 状态**；因此对**未成功完成**的作业删除该表条目，会导致再次运行时**无法从正确位置开始**

### B.9. International and Multi-byte Characters（p262）

> [!tip] 多字节字符（中文/西里尔文）三种处理方案
> 1. **把 schema 中 `VARCHAR` 列长度翻倍**（很多用户发现这就够了）
> 2. 给 `JobRepository` 配置 **`max-varchar-length` 为 `VARCHAR` 列长度的一半**
> 3. 在 schema 定义中用 **`NVARCHAR` 代替 `VARCHAR`**
>
> 最佳结果**取决于数据库平台以及数据库服务器的本地配置方式**，原文未给出唯一推荐。

### B.10. Recommendations for Indexing Metadata Tables（p262）

> [!abstract] 核心考点
> Core jar 里的 DDL 样例**不包含索引声明**——因为索引方式随平台、本地惯例、作业运维业务需求差异太大。
> 下表列出 Spring Batch 提供的 DAO 实现会在 **WHERE 子句**中用到哪些列，以及使用频率，供各项目自行决定索引：

**Table 21. Where clauses in SQL statements (excluding primary keys) and their approximate frequency of use**

| Default Table Name | Where Clause | Frequency |
|---|---|---|
| `BATCH_JOB_INSTANCE` | `JOB_NAME = ? and JOB_KEY = ?` | **Every time a job is launched**（每次启动作业时） |
| `BATCH_JOB_EXECUTION` | `JOB_INSTANCE_ID = ?` | **Every time a job is restarted**（每次重启作业时） |
| `BATCH_STEP_EXECUTION` | `VERSION = ?` | **On commit interval, a.k.a. chunk (and at start and end of step)**（每个提交间隔即 chunk，以及 step 起止时） |
| `BATCH_STEP_EXECUTION` | `STEP_NAME = ? and JOB_EXECUTION_ID = ?` | **Before each step execution**（每个 step 执行前） |

> [!tip] 索引建议推导
> 频率最高的正是**每次作业启动**都走的 `JOB_NAME + JOB_KEY`，以及**每个 chunk 提交**都走的 `VERSION` → 这两处最值得建复合索引。
> 注意表中**排除了主键**（主键一般已有索引）。

## 附录 C：Batch Processing and Transactions（p263）

> [!abstract] 核心考点
> 本附录用**伪代码执行计划（plan）**描述批处理与事务的组合方式。记号含义：`REPEAT(...)` 循环块、`TX {...}` 事务块、`RETRY {...}` 重试块、`PROCESS {...}` 正常处理路径、`SKIP and RECOVER {...}` / `RECOVER {...}` 恢复路径。

### C.1. Simple Batching with No Retry（p263）

```
1   |  REPEAT(until=exhausted) {
|
2   |    TX {
3   |      REPEAT(size=5) {
3.1 |        input;
3.2 |        output;
|      }
|    }
|
|  }
```

> [!note] 关键解析
> - 输入操作（3.1）可以是**基于消息的接收**（如 JMS）或**基于文件的读**；但为了能恢复并继续处理、有希望完成整个作业，**它必须是事务性的**
> - 3.2 同理：必须**要么事务性、要么幂等**
> - 若 chunk（REPEAT 3）因 3.2 处的数据库异常失败 → **TX（2）必须回滚整个 chunk**

### C.2. Simple Stateless Retry（p263）

```
0   |  TX {
1   |    input;
1.1 |    output;
2   |    RETRY {
2.1 |      remote access;
|    }
|  }
```

> [!tip] 为什么这是 retry 最有用的场景
> 对**非事务性**操作（调用 web service 或其他远程资源）使用重试非常有价值：**远程调用远比数据库更新更容易失败且更可能重试成功**。
> - 只要 remote access（2.1）**最终成功** → TX（0）**提交**
> - 若 remote access（2.1）**最终失败** → TX（0）**保证回滚**

### C.3. Typical Repeat-Retry Pattern（p264）

```
1   |  REPEAT(until=exhausted, exception=not critical) {
|
2   |    TX {
3   |      REPEAT(size=5) {
|
4   |        RETRY(stateful, exception=deadlock loser) {
4.1 |          input;
5   |        } PROCESS {
5.1 |          output;
6   |        } SKIP and RECOVER {
|          notify;
|        }
|
|      }
|    }
|
|  }
```

> [!abstract] 三层嵌套记忆
> 外层 `REPEAT(1)` 循环到底 → 中层 `TX(2)` 每个 chunk 一个事务 → 内层 `REPEAT(3, size=5)` 攒 chunk → 最内层 `RETRY(4)` 包住输入。

**内层 `RETRY(4)` 被标记为 "stateful"（有状态）。若 retry 的 `PROCESS(5)` 块失败，行为如下：**

1. 抛出异常，**回滚 chunk 级事务 TX（2）**，并让该 item **重新回到输入队列**
2. item 再次出现时，根据 retry policy **可能再次重试**，重新执行 `PROCESS(5)`；第二次及后续尝试可能再次失败并重抛异常
3. 最终 item 最后一次出现，retry policy **不允许再试** → `PROCESS(5)` 不再执行 → 走 **`RECOVER(6)`** 路径，**等效于"跳过"该 item**

> [!note] 两条互斥路径
> `RETRY(4)` 的记号明确显示**输入步骤（4.1）属于重试的一部分**；同时清楚表明处理有**两条互斥路径**：正常路径 `PROCESS(5)` 与恢复路径 `RECOVER(6)`。**正常只会走其中一条**。

> [!warning] 特例（非默认行为）
> 特殊情况下（如特殊的 `TranscationValidException` 类型），retry policy 也许能判定：在 `PROCESS(5)` 刚刚失败后的**最后一次尝试**上直接走 `RECOVER(6)`，而不必等 item 重新出现。
> **这不是默认行为**——因为它需要详细知道 `PROCESS(5)` 内部发生了什么，而这通常不可得。例如：若输出中在失败前**已包含写访问**，则**必须重抛异常以保证事务完整性**。
> （原文拼写：`TranscationValidException`）

> [!abstract] 外层完成策略为何加 `exception=not critical`
> - 若 output（5.1）失败并抛异常 → TX（2）失败 → 异常可能沿外层 `REPEAT(1)` 向上传播
> - 我们不希望整个批处理停下来，因为**再试一次 `RETRY(4)` 可能成功** → 因此给外层 `REPEAT(1)` 加 `exception=not critical`

> [!warning] 易错点（重要）
> 若 TX（2）失败并重试，**下一个在内层 REPEAT(3) 中被处理的 item 不保证就是刚失败的那个**——可能是，取决于 input（4.1）的实现。
> 因此 **客户端不应假定每次 `RETRY(4)` 尝试处理的都是与上次失败相同的 item**。例如：`REPEAT(1)` 的终止策略是"10 次尝试后失败"，它是指**连续 10 次尝试**，而**不一定是同一个 item**。
> 这与整体重试策略一致：内层 `RETRY(4)` **知道每个 item 的历史**，可以自行决定是否再试一次。

### C.4. Asynchronous Chunk Processing（p265）

```
1   |  REPEAT(until=exhausted, concurrent, exception=not critical) {
|
2   |    TX {
3   |      REPEAT(size=5) {
|
4   |        RETRY(stateful, exception=deadlock loser) {
4.1 |          input;
5   |        } PROCESS {
|          output;
6   |        } RECOVER {
|          recover;
|        }
|
|      }
|    }
|
|  }
```

> [!tip] 要点
> 通过给**外层**批处理配置 `AsyncTaskExecutor`，可让内部的 **chunk 并发执行**；外层批处理**等待所有 chunk 完成后才结束**。
> 区别仅在 `REPEAT(1)` 多了 `concurrent`，且 `SKIP and RECOVER` 简化为 `RECOVER`。

### C.5. Asynchronous Item Processing（p265）

```
1   |  REPEAT(until=exhausted, exception=not critical) {
|
2   |    REPEAT(size=5, concurrent) {
|
3   |      TX {
4   |        RETRY(stateful, exception=deadlock loser) {
4.1 |          input;
5   |        } PROCESS {
|          output;
6   |        } RECOVER {
|          recover;
|        }
|      }
|
|    }
|
|  }
```

> [!warning] 关键差异
> 若 item 级并发，**事务边界必须下移到单个 item 级别**，使**每个事务都在单一线程上**。
> 代价：**牺牲了简单方案"把所有事务资源打包成 chunk"的优化收益**。
> **只有在处理成本（5）远高于事务管理成本（3）时才有用。**

### C.6. Interactions Between Batching and Transaction Propagation（p266）

> [!abstract] 核心考点
> batch-retry 与事务管理之间存在**比理想情况更紧的耦合**。特别是：**无状态重试（stateless retry）不能用于重试数据库操作——除非事务管理器支持 `NESTED` 传播**。

**先看"retry 但不 repeat"：**

```
1   |  TX {
|
1.1 |    input;
2.2 |    database access;
2   |    RETRY {
3   |      TX {
3.1 |        database access;
|      }
|    }
|
|  }
```

> 出于同样的原因，**内层事务 TX（3）会导致外层 TX（1）失败**，即使 `RETRY(2)` 最终成功。

**再看"repeat 包 retry"：**

```
1   |  TX {
|
2   |    REPEAT(size=5) {
2.1 |      input;
2.2 |      database access;
3   |      RETRY {
4   |        TX {
4.1 |          database access;
|        }
|      }
|    }
|
|  }
```

> 若 TX（3）回滚，**会污染 TX（1）处的整个批处理**，并迫使它最终回滚。

**非默认传播行为对比（必背表）**

| 传播行为 | 效果 | 评价 |
|---|---|---|
| `PROPAGATION_REQUIRES_NEW`（TX 3） | 若两个事务最终都成功，可防止外层 TX（1）被污染；但若 **TX（3）提交而 TX（1）回滚，TX（3）保持已提交** → **违反 TX（1）的事务契约**；若 TX（3）回滚，TX（1）不必然回滚（但实践中通常会，因为 retry 会抛 rollback 异常） | ❌ 有契约风险 |
| `PROPAGATION_NESTED`（TX 3） | **正是我们需要的行为**（对 retry 场景、以及带 skip 的批处理都成立）：TX（3）可以提交，但随后**被外层 TX（1）回滚**；若 TX（3）回滚，实践中 TX（1）也回滚 | ✅ 唯一始终有效的选项 |

> [!warning] 平台限制
> `NESTED` **只在部分平台可用**，**不包括 Hibernate 或 JTA**。
> 结论：**如果 retry 块中包含任何数据库访问，`NESTED` 模式是最佳选择。**

### C.7. Special Case: Transactions with Orthogonal Resources（p267）

```
0   |  SESSION {
1   |    input;
2   |    RETRY {
3   |      TX {
3.1 |        database access;
|      }
|    }
|  }
```

> [!tip] 正交资源场景
> 存在一个事务性消息 `SESSION(0)`，但它**不与 `PlatformTransactionManager` 参与其他事务**，因此 **TX（3）启动时它不传播**；且 `RETRY(2)` 块外**没有数据库访问**。
> - 若 TX（3）失败、随后重试成功 → `SESSION(0)` **可以独立提交**（与 TX 块无关）
> - 这类似于普通的 **"best-efforts-one-phase-commit"（尽力一阶段提交）**场景
> - **最坏情况**：`RETRY(2)` 成功但 `SESSION(0)` 无法提交（例如消息系统不可用）→ **重复消息**

> [!note] 默认传播对"无嵌套数据库事务"的简单场景**总是 OK** 的。

### C.8. Stateless Retry Cannot Recover（p268）

> [!abstract] 核心考点（本附录结论）
> 无状态重试与有状态重试的区分**本质上是一个事务约束**造成的。

**出发点**：除非**把 item 处理包在事务里**，否则**没有办法跳过一个失败的 item 并成功提交 chunk 的其余部分**。因此把典型执行计划简化为：

```
0   |  REPEAT(until=exhausted) {
|
1   |    TX {
2   |      REPEAT(size=5) {
|
3   |        RETRY(stateless) {
4   |          TX {
4.1 |            input;
4.2 |            database access;
|          }
5   |        } RECOVER {
5.1 |          skip;
|        }
|
|      }
|    }
|
|  }
```

- 上例是**无状态 `RETRY(3)` + `RECOVER(5)` 路径**（在最后一次尝试失败后生效）
- "stateless" 的含义：**该块在不向上重抛任何异常的前提下重复执行，直到某个上限**
- **这只在事务 TX（4）具有 `NESTED` 传播时才能工作**

> [!warning] 为什么不行
> 若内层 TX（4）使用**默认传播**并回滚 → **污染外层 TX（1）**。事务管理器会认为**内层事务已破坏事务性资源，因此不能再被使用**。

> [!abstract] 官方结论
> 由于**支持嵌套传播的平台极为罕见**，Spring Batch **在当前版本中不支持无状态重试的恢复（recovery with stateless retries）**。
> 同样的效果**总能用前面给出的典型模式（有状态重试）达成**——代价是**重复更多的处理**。

## 附录 D：Glossary（p270）

> [!abstract] 核心考点
> 术语表是**面试/复述**的最佳素材。以下按原文顺序整理，并加中文注释。

| 术语 | 原文定义要点 | 复习批注 |
|---|---|---|
| **Batch** | An accumulation of business transactions over time | 一段时间内业务事务的**累积** |
| **Batch Application Style** | 把批处理视为**独立的应用风格**（类似 online、Web、SOA）。标准要素：input、validation、transformation of information to business model、business processing、output；此外**需要宏观层面的监控** | 五要素 + 监控 |
| **Batch Processing** | 处理一段时间内累积的**一批**业务事务（一小时/一天/一周/一月/一年）；以**重复且可预测**的方式对大量数据实体或对象应用一个或一组流程，**没有人工环节，或只有独立的错误处理人工环节** | 关键词：repetitive and predictable |
| **Batch Window** | 批处理作业**必须完成**的时间窗口。可能受其他系统上线、其他依赖作业需执行、或批处理环境特有的因素约束 | 排期约束 |
| **Step** | 主要的批处理任务或工作单元。它**初始化业务逻辑并控制事务环境**，基于 commit interval 设置及其他因素 | 对应 **Chunk** 的宿主 |
| **Tasklet** | 由应用开发者创建的、为 Step 处理业务逻辑的组件 | 见 **Tasklet** |
| **Batch Job Type** | 作业类型描述特定处理类型的应用。常见领域：**interface processing**（典型是平面文件）、**forms processing**（在线 PDF 生成或打印格式）、**report processing** | 三类 |
| **Driving Query** | **识别作业要做的工作集合**的查询。作业随后把工作拆成独立工作单元。例：找出所有状态为 "pending transmission" 的金融交易发给伙伴系统。驱动查询**返回一组待处理的记录 ID**，每个记录 ID 成为一个工作单元。**可能涉及 join**（若选择条件跨两张及以上表），也可能只用单表 | 见「Driving Query」模式 |
| **Item** | 代表**最小的完整处理数据单元**。最简单情况下：文件中的一行、数据库表的一行、XML 文件中的某个元素 | 见 **ItemReader** / **ItemWriter** |
| **Logicial Unit of Work (LUW)** | 批处理作业遍历驱动查询（或其他输入源，如文件）来完成必须完成的工作集。**每次迭代执行的工作就是一个工作单元** | 原文拼写为 **Logicial**（应为 Logical） |
| **Commit Interval** | **在单个事务中处理的一组 LUW** | 就是 `chunk()` 的 commit-interval |
| **Partitioning** | 把作业**拆成多个线程**，每个线程负责**待处理总体数据的一个子集**。执行线程**可以在同一 JVM 内，也可以跨 JVM**（在支持负载均衡的集群环境中） | 见 **分区** |
| **Staging Table** | 在处理过程中**保存临时数据**的表 | 暂存表 |
| **Restartable** | 可以**再次执行**并**保持与初次运行时相同标识**（即**相同的 job instance ID**）的作业 | 见「重启与幂等」 |
| **Rerunnable** | **可重启**，且**自行管理上一次运行的记录处理状态**。例：基于驱动查询的 step。若驱动查询能构造成"重启时限制已处理行"，则它是 re-runnable。**由应用逻辑管理**——通常在 where 语句中加条件限制返回行，形如 `and processedFlag != true` | 比 Restartable 更强 |
| **Repeat** | 最基础的批处理单元之一：通过**反复调用一段代码直到完成且无错误**来定义。通常只要还有输入，批处理过程就可重复 | 见 **Repeat** |
| **Retry** | 简化带重试语义操作的执行，最常与**处理事务性输出异常**关联。与 repeat 稍有不同：**retry 是有状态的**，用**相同的输入**反复调用**同一段代码**，直到成功或超过某种重试上限。**通常只在"后续一次调用可能因环境改善而成功"时才有意义** | 见 **重试与跳过** |
| **Recover** | 以一种**使 repeat 过程能够继续**的方式处理异常 | 恢复路径 |
| **Skip** | 一种**恢复策略**，常用于文件输入源，作为**忽略校验失败的坏输入记录**的策略 | 见「重试与跳过」 |

> [!question] 自测：Restartable 与 Rerunnable 的区别？
> - **Restartable**：重跑且**身份相同**（同一 `JobInstance` ID）
> - **Rerunnable**：在此之上还**能自己识别"哪些已处理过"**（如给驱动查询加 `processedFlag != true`）

> [!question] 自测：Repeat 与 Retry 的区别？
> - **Repeat**：**无状态**，反复调用一段代码直到完成（有新输入就继续）
> - **Retry**：**有状态**，用**同一份输入**反复调用同一段代码直到成功或超限

## 复习检查清单

1. 说出 `Job`、**JobInstance**、**JobExecution** 三者关系，以及"什么决定了 `JobInstance` 的唯一性"。
2. `JobParameters` 中 `identifying` 参数为 true/false 分别意味着什么？对应元数据表哪一列？
3. **ExecutionContext** 在 `StepExecution` 与 `JobExecution` 上各有什么份？它们的**保存时机**有何不同？
4. v5 相对 v4 的**破坏性变更**能列出几条？（至少写出 Java 17 基线、Jakarta EE 9、Map-based JobRepository 移除、`BatchConfigurer` 移除、`JobBuilderFactory`/`StepBuilderFactory` 移除、`ExecutionContext` 默认序列化器变更、作业参数支持任意类型）
5. v5 中作业参数新增的两种记法（`DefaultJobParametersConverter` 与 `JsonJobParametersConverter`）分别长什么样？
6. 为什么 v5 的 `@EnableBatchProcessing` 不再暴露事务管理器 bean？该用什么替代？
7. `chunk(5)` 的**事务边界**在哪里？一个 chunk 内是几次读、几次写、几次提交？
8. `FILTER_COUNT` 与 `READ_SKIP_COUNT` / `PROCESS_SKIP_COUNT` / `WRITE_SKIP_COUNT` 的区别是什么？各自如何产生？
9. `skip-limit` 与 `retry-limit` 分别作用于什么阶段？`noRollback` 是干什么用的？
10. `ItemStream` 未注册的后果是什么？为什么会导致**重启丢状态**？
11. 背出监听器执行顺序表：`JobExecutionListener` / `StepExecutionListener` / `ChunkListener` / `ItemReadListener` / `ItemProcessListener` / `ItemWriteListener` / `SkipListener` 的 before/after（或 onError）触发次序。
12. `BatchStatus` 有哪 8 个取值？`ExitStatus` 与 `BatchStatus` 的区别是什么？`ExitCodeMapper` 的 0/1/2 各代表什么？
13. `next()` / `on()` / `from()` / `to()` / `end()` / `fail()` / `stop()` / `stopAndRestart()` 的语义差异，以及 `on("\*")` 与 `on("?")` 通配符含义。
14. `JobExecutionDecider` 返回什么类型？`split` + `TaskExecutor` 实现并行 step 时，`FlowStep` 与 `JobStep` 各用于什么场景？
15. 什么是**后期绑定（late binding）**？`@StepScope` / `@JobScope` 的作用与限制；为什么 step-scoped 的 `ItemStream` bean **返回类型必须至少是 `ItemStream`**？
16. 列出 `FlatFileItemReader` 的关键属性与 `LineMapper`/`LineTokenizer`/`FieldSetMapper` 三件套；定长与分隔符解析如何切换？
17. 游标型（`JdbcCursorItemReader`）与分页型（`JdbcPagingItemReader`）数据库读的取舍：各自适用场景与风险。
18. `StaxEventItemReader`、`JsonItemReader`、`MultiResourceItemReader` 分别解决什么问题？
19. `JdbcBatchItemWriter`、`JpaItemWriter`、`HibernateItemWriter` 的差别是什么？为什么后两者要"感知 session / EntityManager"？
20. 幂等性：`ItemProcessor` 返回 `null` 表示什么？为什么"可重启的 writer"需要实现 `ItemStream`？
21. 三种扩展方式对比：**多线程 Step**、**并行 Step（split）**、**分区（Partitioning）**，各自的瓶颈与配置要点；`throttle-limit` 默认值是多少？
22. `Partitioner` / `PartitionHandler` / `StepExecutionSplitter` / `grid-size` 各自职责；worker 端如何用 `#{stepExecutionContext[fileName]}` 绑定不同数据？（另见 **远程分块** 与 **远程分区**）
23. **Remote Chunking** 与 **Remote Partitioning** 的差异：传的是数据还是指令？worker 是否需要 `JobRepository`？关键组件分别是什么？
24. `RepeatTemplate` 的 `CompletionPolicy` 与 `ExceptionHandler` 作用；`RepeatStatus.CONTINUABLE` / `FINISHED` 的语义；retry 从哪个版本起迁移到 Spring Retry？
25. 测试：`@SpringBatchTest` 提供了哪些工具？**JobLauncher** 之外，`JobLauncherTestUtils.launchJob()` 与 `launchStep()` 分别测什么？`JobRepositoryTestUtils` 干什么？
26. 元数据表：`BATCH_JOB_INSTANCE.JOB_KEY` 是什么？`BATCH_JOB_EXECUTION.END_TIME` 为空且作业未运行意味着什么？哪张表**没有主键**？为什么 `_ID` 用序列而不是自增？
27. 附录 C：为什么**无状态重试无法做 recovery**？`PROPAGATION_REQUIRES_NEW` 与 `PROPAGATION_NESTED` 在 retry 场景下的差别与平台限制？
28. 指标：`spring.batch.*` 内置指标有几个、分别是什么类型、带哪些 tag？如何在 Micrometer 侧禁用它们？v5 的 tracing 默认由哪个注解启用？

## 相关笔记

- [[Spring Batch]] — 本笔记的主概念入口
- **JobInstance** — Job + 标识性 JobParameters 的运行身份
- **JobExecution** — 一次作业运行的执行记录与 BatchStatus/ExitStatus
- **ExecutionContext** — 键值对状态容器，重启续跑的载体
- **JobLauncher** — 启动作业的入口（SimpleJobLauncher / 同步异步）
- **JobExplorer** — 对元数据的只读查询
- **JobRepository** — 元数据持久化与六张 BATCH_* 表
- **Chunk** — 面向块处理、事务边界与提交间隔
- **ItemReader** — 读组件全家桶（文件 / 数据库 / 消息 / NoSQL）
- **ItemWriter** — 写组件全家桶与 session 感知 writer
- **ItemStream** — 重启状态的载体，注册与否决定能否断点续跑
- **监听器** — 七类监听器与执行顺序
- **作业流** — next/on/from/to/end/stop 与 split 并行
- **重试与跳过** — skip-limit / retry-limit / SkipPolicy / RetryPolicy
- **分区** — PartitionStep / Partitioner / 远程分区
- **远程分块** — Remote Chunking：manager 读、worker 处理并写
- **远程分区** — Remote Partitioning：发指令、worker 各带完整读写组件
- **后期绑定** — @StepScope / @JobScope 与 #{jobParameters['x']}
- **事务管理** — PlatformTransactionManager 与传播行为
- [[单元测试]] — @SpringBatchTest 与 JobLauncherTestUtils
- **Repeat** — RepeatOperations 与 CompletionPolicy
- **Spring Framework** — 依赖的 IoC / 事务基础设施
- [[Spring Boot]] — `spring.batch.*` 自动配置
- **Micrometer** — 指标与 Observation tracing

