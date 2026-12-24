---
title: "Learning OpenTelemetry: Setting Up and Operating a Modern Observability System"
source: "Learning OpenTelemetry (O'Reilly, 2024-03 第一版)"
author: "Ted Young, Austin Parker"
tags:
  - 运维/可观测性
  - OpenTelemetry
  - 分布式追踪
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 232
status: 精读完成
rating: 核心必复习
source_chars: 327447
---

# Learning OpenTelemetry: Setting Up and Operating a Modern Observability System

> [!abstract] 全书主线（一句话版）
> 旧世界是「三大支柱」（logs / metrics / traces 各建一套竖井系统），导致最多只能开三个浏览器标签、靠人眼找相关性；OpenTelemetry 要把三种信号焊成 **一根数据辫子（a single braid of data）**，靠 **hard context（每请求唯一 ID，显式因果）** + **soft context（维度元数据）** + **语义约定 Semantic Conventions** + **OTLP** 四件套，让**计算机**去发现相关性，从而理解分布式系统中的**涌现性问题（emergent problems）**。
>
> **全书的推进路线**：
> - **第 1-2 章（为什么）**：三大支柱是历史偶然，不是好设计 → 动词搬迁：从 monitoring（被动）到 observability（主动实践）。
> - **第 3 章（数据模型）**：信号（Trace/Metric/Log）+ Context Layer + Attributes/Resources + 语义约定 + OTLP。
> - **第 4 章（全景 Demo）**：把 API / SDK / Collector / 后端打通跑一遍。
> - **第 5-6 章（怎么插桩）**：自己应用的插桩清单；共享库/共享服务的原生插桩原则。
> - **第 7 章（基础设施）**：云厂商 / Kubernetes / Serverless / 队列。
> - **第 8 章（管道）**：Collector 拓扑、采样、过滤、OTTL 变换、成本与安全。
> - **第 9 章（组织落地）**：deep vs wide、 centralized vs decentralized，以及 FinOps / Green Observability / GenAI。
>
> **两个必须先记住的判断**：① 用户感知到故障往往比告警早好几分钟，根因是「信号混着用、层层转换」带来的时延；② 采样是危险的，过滤是安全的（p167），默认**不建议采样**，直到出口带宽和存储成本逼你采。

> [!tip] 本书定位 & 怎么读
> 这不是 OpenTelemetry 的「缺失手册」（那种看官网文档和语言专书），本书目标是让你理解 **各部分为什么这样拼在一起**，从而能落地、甚至能参与扩展 OpenTelemetry。
> 原书：**第 1-4 章强烈建议按顺序先读完**；之后第 5-9 章可任意跳读。 Appendix B 列出其他参考书。

---

## 目录概览

| 章节 | 主题 | 起始页 | 一句话要点 |
|---|---|---|---|
| 第 1 章 | The State of Modern Observability | p15 | 三大支柱 = 历史偶然；要 braid 不要 pillars |
| 第 2 章 | Why Use OpenTelemetry? | p29 | hard/soft context、telemetry layering、semantic telemetry 三大特征 |
| 第 3 章 | OpenTelemetry Overview | p47 | 三大信号 + Context Layer + Resource + SemConv + OTLP |
| 第 4 章 | The OpenTelemetry Architecture | p70 | 端到端跑通：API/SDK/Collector/Jaeger+Grafana |
| 第 5 章 | Instrumenting Your Application | p93 | Provider/Exporter/Processor 配置 + 上线前检查清单 |
| 第 6 章 | Instrumenting Libraries & Services | p118 | 原生插桩原则：默认关闭、向后兼容、只为未埋点处埋点 |
| 第 7 章 | Observing Infrastructure | p133 | 云平台 / K8s / Serverless / 异步工作流的观测策略 |
| 第 8 章 | Designing Telemetry Pipelines | p153 | Collector 拓扑 5 种 + 采样/过滤/OTTL/成本/安全 |
| 第 9 章 | Rolling Out OpenTelemetry | p179 | deep vs wide、集中 vs 分散落地，FinOps / Green / AI |
| 附录 A | The OpenTelemetry Project | p195 | SIG / TC / GC 治理结构与参与方式 |
| 附录 B | Further Resources | p201 | 延伸阅读与外部资源 |

---

## 正文

### 第 1 章 The State of Modern Observability（现代可观测性的现状）（p15）

> [!abstract] 本章主线
> 本章不谈 OTel 的任何一个组件，只回答**为什么必须换一种遥测形态**：
> 旧的三套竖井系统（logs / metrics / traces 各自 All-in-One）让**相关性只能靠人眼在浏览器标签之间跳**；
> 而生产环境真正的难题是**涌现性问题（emergent problems）**，它只在生产出现、测试环境复现不出来，
> 因此必须让**计算机**去遍历一张统一的图来找相关性 → 这就是 OpenTelemetry 存在的理由。

> [!tip] 复习建议
> 本章真正值得背的只有三句话：① 分布式系统 = **资源 + 事务**；② **telemetry 是数据，analysis 是你对数据做的事**，两者不是同一个系统；③ **三条柱子 → 一根辫子**。

#### 引言：为什么「有数据」还是查不出问题（p15）

| 现实压力 | 原文给出的具体事实 |
|---|---|
| 终端用户体验 | 调查显示：电商站点加载**超过 2 秒**，用户就会**放弃** |
| 可用性要求 | 不能等系统挂了才处理，要在**酿成大祸之前**识别并缓解；并且要**快速从分诊（triage）走到缓解（mitigation）** |
| 数据的真实要求 | 不需要"任何数据"，需要**已关联的（correlated）数据**——已经组织好、能被计算机直接分析的数据 |
| 现状恶化 | 过去是**大海捞针（needle in a haystack）**，现在是**在一堆针里捞针（needle in a stack of needles）** |

- OpenTelemetry 的解法：把**一条条零散的 log / metric / trace** 变成 **一张连贯统一的信息图（a coherent, unified graph of information）**，为下一代可观测性工具铺路。

> [!note] 核心考点：「分诊 → 缓解」的速度取决于数据组织方式
> 这决定了后面整本书的价值取向：**不是追求数据更多，而是追求数据在产生时就已经互相关联**。

#### 1.1 The Times They Are A-Changin'（时代在变）（p16）

- 作者写作时是 **2024 年**：可观测性领域正在经历**至少 30 年来第一波真正的海啸**。
- 云原生带来了构造/运维复杂软件系统的巨变；但**没变的是：软件跑在计算机上，你必须理解那些计算机在做什么**（"our ones and zeros are still using bits and bytes"）。
- **无论跑在多区域 Kubernetes 集群上还是笔记本上，你问的问题永远一样**（建议默写这 5 问）：

```text
"Why is it slow?"            为什么慢？
"What is using so much RAM?" 谁在吃内存？
"When did this problem start?" 什么时候开始的？
"Where is the root cause?"   根因在哪？
"How do I fix this?"         怎么修？
```

- Carl Sagan 引语："**You have to know the past to understand the present.**" → 所以第 1 章必须先讲传统可观测性架构及其局限。

> [!warning] 易错点：别把第 1 章当"扫盲章"跳过
> 原文明确说：**even if you're an expert—especially if you're an expert**，这一章尤其重要。
> 因为可观测性的"烂摊子"存在太久，绝大多数人都积累了一堆**先入为主的预设**。

#### 1.2 Observability: Key Terms to Know（本章必须掌握的术语）（p17）

##### 1.2.1 分布式系统：由「资源」和「事务」构成（p17）

- **分布式系统定义**（引自 Tanenbaum & van Steen, *Distributed Systems: Principles and Paradigms*, 2002）：
  组件位于**不同联网计算机**上、通过**互相传递消息**来通信与协调动作的系统。

> [!info] 侧栏 WHAT COUNTS AS DISTRIBUTED?（什么算分布式？）（p17）
> 核心结论：**不止云端 / 微服务 / Kubernetes 应用**。采用 SOA 的**宏服务或单体**、与后端通信的**客户端应用**、**移动与 Web 应用**，都在某种程度上是分布式的，都能从可观测性中受益。

| 构成要素 | 定义 | 例子 |
|---|---|---|
| **Resources（资源）** | 构成系统的**全部物理与逻辑组件** | 物理：servers、containers、processes、RAM、CPU、network cards<br>逻辑：clients、applications、API endpoints、databases、load balancers |
| **Transactions（事务）** | **编排并使用资源、代表用户干活的请求** | 订机票、叫网约车、加载一个网页 |

- 记法：**资源 = 系统由什么建成；事务 = 系统替用户做了什么**。两者是改动系统时**仅有的两个把手**。

##### 1.2.2 遥测的二分：user telemetry vs performance telemetry（p18）

- **Telemetry（遥测）** = **描述你的系统在做什么的数据**。没有遥测，系统就是一个装满谜团的大黑盒。

| 类型 | 关注点 | 典型内容 | 举例（书原文） |
|---|---|---|---|
| **User telemetry（用户遥测）** | 用户**如何通过客户端与系统交互** | 按钮点击、会话时长、客户端宿主机器信息 | 用户在电商 Checkout 按钮上**悬停鼠标多久** |
| **Performance telemetry（性能遥测）** | 不是分析用户行为，而是给运维提供**组件行为与性能的统计信息** | 方法与 willingness of resources | 那个 Checkout 按钮**加载花了多久** + **沿途用了哪些程序和资源** |

- Performance telemetry 给开发者提供了一条**"面包屑线索（breadcrumb trail）"**，把**因**和**果**连起来。

##### 1.2.3 Signal（信号）：一种特定形态的遥测（p18）

- **Signal = 遥测的一种具体形式**。书里点名的例子：**event logs、system metrics、continuous profiling**。
- **信号之间不可互换**（必背）：

| 想推导的东西 | 只靠另一种信号能否做到 |
|---|---|
| 从 system metrics 推出构成一个用户交互的**全部事件** | ❌ 不行 |
| 从 transaction logs 推出**系统负载** | ❌ 不行 |

→ 结论：**你必须使用多种信号**，才能对整个系统获得深入理解。

- **每个信号都由两部分组成**（这个二段式贯穿全书）：

```text
signal = instrumentation + transmission system
         ①插桩：程序内部发出遥测数据的代码
         ②传输：把数据通过网络送到分析工具的系统（"真正的观测"发生在那里）
```

##### 1.2.4 Telemetry ≠ Analysis（数据与分析是两回事）（p19）

- 常见混淆：**telemetry（遥测）** 与 **analysis（分析）** 被混为一谈。必须分清：
  - **发出数据的系统** 与 **分析数据的系统** 是**彼此分离**的；
  - **Telemetry 是数据本身，Analysis 是你拿数据做的事**。

$$\text{telemetry} + \text{analysis} = \text{observability}$$

> [!info] 侧栏 OBSERVABILITY IS A PRACTICE（可观测性是一种实践）（p20）
> 核心结论：可观测性**不止于遥测和分析**，它是一种**组织性实践，类似 DevOps**。
> 它是现代软件开发实践的**地基**——CI/CD、混沌工程、开发者生产力，全都建立在它之上。
> 你的可观测性来源**和你的团队、软件一样多样**；这些数据可以被收集、分析，用于**整个组织的持续改进**。

#### 1.3 A Brief History of Telemetry（遥测简史）（p20）

> [!tip] 冷知识（高频送分点）
> 之所以叫 **telemetry**：最早的远程诊断系统是通过**电报线（telegraph lines）**传数据的。
> 如果这技术真是源于火箭 / 1950 年代航空航天，它该叫 **radiometry**。
> 实际上遥测**最早是为监控发电厂和公共电网开发的**——那可是早期但重要的分布式系统！

**信号出现的先后顺序 = 解决的问题的先后顺序**（记住这张表，理解"为什么需要第三种信号"）：

| 代际 | 信号 | 是什么 | 补上了什么缺口 | 自身的局限 |
|---|---|---|---|---|
| 第 1 代 | **Logging** | **面向人类阅读的文本消息**，描述系统/服务的状态 | 记录单个事件与瞬间 | 只能看到**孤立的时刻**；想知道系统**随时间如何变化**（如"可用存储还剩多少、什么时候会耗尽"）就无能为力 |
| 第 2 代 | **Metrics** | **系统状态与资源使用率的紧凑统计表示** | 让告警**不止于错误与异常**（可以基于趋势告警） | — |
| 第 3 代 | **Distributed tracing** | 看**整个操作（operation）**以及它们如何组合成事务 | 事务涉及越来越多操作与机器 → **定位问题来源**成为关键。操作有**开始时间、结束时间、所在机器**，可把延迟定位到某个操作或某台机器 | **受资源限制，tracing 系统重度采样**，只记录总事务量的一小部分 → 除了基础性能分析外价值有限 |

> [!warning] 易错点：第 3 代并没有真正成功
> 很多人以为 tracing 早就普及了。原书明确指出：早期 tracing 因为**资源约束而被大量采样**，只留下极小比例的事务，因此**用处被限制在"basic performance analysis"**。这也是第 8 章要花大力气讲采样策略的历史包袱。

#### 1.4 The Three Browser Tabs of Observability（可观测性的"三个浏览器标签"）（p21）

- logs / metrics / tracing 三者的**主导地位**催生了 **"three pillars of observability"（可观测性三支柱）** 的说法（出处：Cindy Sridharan, *Distributed Systems Observability*, O'Reilly, 2018）。
- **作者的原话判断（必背）**：三支柱是描述"**我们当前如何实践**可观测性"的好方式，但却是设计遥测系统的**糟糕方式**（"a terrible way to design a telemetry system"）。

> [!info] 建议复习原书图表：第 22 页 - 图 1-1 / 第 23 页 - 图 1-2
> **图 1-1（A pillar of observability）**：单根柱子 = **插桩 + 传输 + 分析工具**三层紧耦合。
> **图 1-2（The three pillars of observability）**：三根并排的柱子。
> 核心结论：这就是**垂直整合（basic vertical integration）**——每个系统**端到端地按用途自建**。它之所以长成这样，**没有更好的理由，仅仅是历史偶然（historical accident）**。

- 作者偏好的叫法：**"the three browser tabs of observability"**——因为你实际得到的就是三个互相打不通的浏览器标签页。

#### 1.5 Emerging Complications（涌现出来的麻烦）（p24）

| 论点 | 具体说明 |
|---|---|
| **问题不是"日志问题"或"指标问题"** | 系统由**事务和资源**构成。出问题时**只有两样东西能改**：开发者改**事务做什么**，运维改**有哪些资源可用**。**就这两样。** |
| 真正难的是并发交互 | 简单孤立的 bug 可能局限于单个事务；但**大多数生产问题涌现于大量并发事务相互作用的方式** |
| 难度来源 | 要识别"坏行为模式"，再反推**事务模式 + 资源消耗模式**如何导致它们——这**非常难** |
| **测试为什么没用** | **tests 和小规模部署并不总是有用**：你要解决的问题**不会在生产环境之外出现**。它们是**涌现的副作用（emergent side effects）**，特定于**你的生产部署的物理现实**与**真实用户**的交互方式 |

> [!warning] 高频反直觉结论
> "生产问题是涌现的，压测环境复现不了" —— 这是**必须上高质量遥测**而不是"多写点测试"的根本论证。

#### 1.6 The Three Pillars Were an Accident（三支柱是一场事故）（p24）

- 各自的价值是明确的：**logs 和 traces** 帮你重建构成一个事务的事件；**metrics** 帮你理解资源使用与可用性。
- 但致命三点：
  1. **有用的观察从来不来自孤立地看数据**。你几乎不可能只看 logs 或只看 metrics 找到根因。**线索来自不同数据流之间的相关性（correlations）。**
  2. 现实中这些信号**被保存在互相独立的数据孤岛（separate data silos）**里 → **不可能自动识别**"事务日志模式变化"与"指标模式变化"之间的相关性。
  3. **纵向集成让事情更糟**：想要跨 signals 找相关性，**这些关联必须早就存在于发出的遥测里**。**就算**你把三种信号硬塞进同一个数据库，**仍然会缺少让相关性可靠且一致的关键标识符（key identifiers）**。

> [!note] 一句话总结本节
> 三支柱不是设计，是事故。**换成统一遥测（integrated system）**是解决一切的前提。

#### 1.7 A Single Braid of Data（一条数据辫子）（p25）

排查问题时你在做什么？**找相关性。** 找相关性有两条路：

| 方式 | 能力 | 致命限制 |
|---|---|---|
| **Human investigation（人肉排查）** | 运维通读所有数据，在脑中建立系统心智模型，再凭想象去找潜在联系 | ① 精神极度消耗；② 受**人类记忆容量**限制（原文吐槽：**literally looking for correlations by using their eyeballs to look at squiggly lines**）；③ 随组织变大、系统变复杂而迅速失效——所需知识**分布在全球各地**的人脑里 |
| **Computer investigation（计算机排查）** | 计算机**不擅长**提出假设和找根因，但**极其擅长识别相关性**——这只是统计数学 | **catch**：计算机**只能在已经相连的数据之间**找相关性。若遥测数据是孤岛式、非结构化、不一致的，计算机能提供的帮助**极其有限** |

- 作者的吐槽很到位：这就是为什么操作员还在**用眼睛扫曲线图**，同时**努力背下每个配置文件的每一行**。

> [!info] 建议复习原书图表：第 26 页 - 图 1-3（A braid of signals）
> 核心结论：**仍然保留三种彼此独立的信号（there's no conflating them）**，但信号之间有**接触点（touch points）**，把一切连成**单一的图形数据结构（single graphical data structure）**。
> 有了这样的系统，**计算机可以遍历这张图，快速找到相距很远但很重要的连接**。
> → **统一遥测使得统一分析成为可能，而这正是深入理解生产系统涌现性问题的关键。**

- **金句收尾（全书第一处情绪高点）**：
  "**Does such a telemetry system exist? It does. And it's called OpenTelemetry.**"

#### 1.8 Conclusion（小结）（p27）

- **Correlation（相关性）是解锁**我们迫切需要的**工作流与自动化**的钥匙；correlation 覆盖 traces、metrics、logs、profiling——**一切**。
- 转变已经在发生，但**要让这件事彻底完成、让可观测性产品探索出这种新数据解锁的新功能，还需要时间**——"**We are only at the beginning.**"
- **为什么学 OTel = 学可观测性的未来**：转变的核心是**换一种新的数据形态**，而 **OpenTelemetry 已经是广泛公认的该数据的来源**。
- 本书定位（明确写了）：**不是 OpenTelemetry 文档的替代品**（文档在 opentelemetry.io）。本书解释的是 **philosophy（哲学）and design（设计）**，以及**如何有效运用**。
- **阅读路线图**（原文逐一罗列后续章节，见本书目录概览表）。

> [!tip] 作者的阅读建议
> **如果你是 OTel 新手，强烈建议先把第 1-4 章按顺序读完；之后各章可以任意跳读**（"Feel free to skip to whichever section is most relevant to the task you need to accomplish."）。

---

### 第 2 章 Why Use OpenTelemetry?（为什么用 OpenTelemetry？）（p29）

> [!abstract] 本章主线
> 第 1 章说"要 braid 不要 pillars"；第 2 章说"**OTel 具体靠哪三招把 braid 做出来**"：
> ① **Hard + Soft Context**（硬关联 + 软维度）；② **Telemetry Layering**（信号分层复用，而不是互相转换）；③ **Semantic Telemetry**（自描述、可移植）。
> 后半章站在**四类利益相关者**（开发者 / 运维 / 团队 / 组织）的角度论证，最后落到 OTel 的两个不可替代价值：**Universal Standards + Correlated Data**。

> [!tip] 复习建议
> 本章有 3 个可以直接引用在评审 PPT/汇报里的**硬数字**：用户惩罚时延、差异化 customers、**Coinbase 2022 年 Datadog 花了 6500 万美元**。务必记住出处页码。

#### 引言：地图不等于疆域（p29）

- 卷首语：Alfred Korzybski —— "**A map is not the actual territory.**"
- 软件是全球经济的重要组成部分；**比软件更重要的只有创造和维护它的人**。现代开发与运维团队被要求 **do more with less**，而**系统复杂度在无边界增长**。你只有文档、一群志同道合的人、每周 40 小时，去维持生产出可度量的全球 GDP 份额的系统。
- **核心隐喻**：你脑中对软件系统建立的地图，会不可避免地**偏离**纸面上的那张系统；你在任意时刻的理解，受限于**系统有多大、正在发生多少变更、有多少人在改它**。

> [!warning] 关键新增 —— AI 黑盒（本书 2024 年的判断）
> 生成式 AI 把上述观察拉到了聚光灯下：**这些组件是真正的黑盒（true black boxes）**，你对它们如何得出结果**几乎没有洞察**。

- Telemetry 和 observability 是**对抗这种漂移最有力的武器**。但**遥测的现状是不可持续的**——OTel 要提供的**不只是更多数据，而是更好的数据**。

#### 2.1 Production Monitoring: The Status Quo（生产监控的现状）（p30）

##### 2.1.1 一个公共交通系统的比喻（p30）

作者用"**管理一个成长中城市的公共交通系统**"来类比：

- 起步时只有**几辆按固定时刻表运行的公交车**；人口增加 → 要求**更多线路、更多目的地**；产业进来 → 政府还强制修**通往远郊产业园区的专线**和**外区域之间的轻轨**。
- 你想监控的东西：
  - **在运车辆数**、它们**此刻在哪**；
  - **有多少人在乘车**（以便更有效分配有限资源）；
  - **车队的维保状态**（预测损耗、可能避免紧急抢修）。
- **不同干系人需要不同粒度的同一份数据**：市议会大概不需要知道每辆公交的**轮胎花纹深度**，但**维修主管一定需要**；而你（总监）也可能需要，用来做**资本开支计划**。

> [!note] 类比落到软件上的结论
> 数据量大到令人崩溃；**最糟的是它不一致**：
> - 维保数据依赖**人工抄写和上报**准确性；
> - 客流数据依赖**传感器或票根计数**；
> - 车辆统计**类型五花八门**——**车队中不同的车对同一件事可能用不同的方式上报**。
> 于是三个无法回避的问题：**如何标准化？如何分析？如何确信你采集到了该采集的、并能随时间调整要采集什么？**

##### 2.1.2 软件侧的同构：不同角色要不同数据（p31）

- **所有生产软件系统都是"随时间累积的决策组合"**；运维它们的大部分工作 = **收集、归一化、解释、分发**数据给不同干系人。

| 干系人 | 需要什么样的遥测 |
|---|---|
| **Developers** | **高度详细**的遥测，用来**定位代码中的具体问题** |
| **Operators** | 跨**成百上千台服务器/节点**的**广泛聚合**信息，用来看趋势并对异常值快速反应 |
| **Security teams** | 跨端点分析**数百万事件**以发现潜在入侵 |
| **Business analysts** | 理解**客户如何与功能交互**、**性能如何影响客户体验** |
| **Directors / leaders** | 理解**系统整体健康**，用来排工作优先级和预算 |

- **现状**：用**几十种工具**、以**不同格式、不同节奏（cadence）**采集各种信号，再送走去存储和分析。
  - 小组织：也许能把所有东西塞进**一个数据库或数据湖**；
  - 大组织：可能有**上百个存储目标**，且**访问控制五花八门**。
- **后果**：组织复杂度上升 → 分析和响应事故越来越难。**故障的检测、诊断、修复都变慢**，因为干活的人手头没有正确的数据。

#### 2.2 The Challenges of Production Debugging（生产排障的三大挑战）（p31）

> [!note] 核心考点：三大挑战（一字不差记住）
> **① The amount of data** 需要解析的数据量
> **② The quality of that data** 数据的质量
> **③ How the data fits together** 数据如何拼合在一起

**为什么会有这些问题（四条共同成因）**：

1. **没有创建遥测的通用标准（no universal standards）**；
2. **遥测信号是被各自独立生成的（independently generated）**；
3. 创建高质量遥测存在**技术与组织上的双重阻力**；
4. **既有系统有自己的惯性（existing systems have their own momentum）**。

**后果链（可直接上图）**：

```text
上述成因  →  故障检测/修复更慢  →  工程师更快倦怠（burn out）  →  软件质量下降
```

- 作者听来的真实故事：**（非常大的）组织里出现过持续数天乃至数周的事故**，原因就是**事故响应者之间难以共享数据**。
- 在很多组织，为了搞清楚"某个 API 为什么慢"或"某客户上传文件为什么报错"，**在多个互相独立的监控工具之间来回切换**是家常便饭。
- **云（尤其 Kubernetes）让这个问题雪上加霜**：容器被集群随意创建和销毁，**带着还没被采集的日志一起消失**。

> [!warning] 易错点：云原生排障的独特难点 = "位置本身在变"
> 你的 workload 跑在哪个节点上，**可能每小时甚至每分钟都在变**。当"**代码正在哪里运行**"这件事都能在你观察故障的中途发生变化时，去发现**慢节点、网络错配、或在特定条件下表现糟糕的代码**是**极其困难**的。

**当前业界的应对与各自的代价**：

| 应对方式 | 代价 / 问题 |
|---|---|
| log 解析器、指标采集规则、复杂遥测管道 | 需要持续维护 |
| **托管的一体化专有平台** | ①**成本可能极高**；② 除非做昂贵的迁移，否则**被平台的功能边界锁死**；③ 若单一平台解决不了所有问题 → 又要管**多个平台**，或**平台 + 点方案**（如前端 / 移动端客户端可观测性） |
| **自建平台** | 不得不**"重新发明轮子"**：自建插桩、采集、存储、可视化每一层，**代价极其昂贵** |

> [!note] 全书的核心论断（本节最后一句，务必原文体会）
> 我们的哲学：**这些挑战源于缺乏"高质量、基于标准、一致的遥测数据"**。
> 引 Charity Majors / Liz Fong-Jones / George Miranda《Observability Engineering》(O'Reilly, 2022, p.8)：可观测性
> "**requires evolving the way we think about gathering the data needed to debug effectively.**"

#### 2.3 The Importance of Telemetry（遥测为什么重要）（p33）

> [!abstract] 本节 = OTel 统一遥测的三大特征（标题直接背）
> **① Hard and Soft Context**（p33） / **② Telemetry Layering**（p38） / **③ Semantic Telemetry**（p40）

##### 2.3.1 Hard and Soft Context（硬上下文与软上下文）（p33）

- Context 这个词被**过度使用**：可以指应用里的一个**字面对象**、通过 **RPC 链路传递的数据**，也可指它的**逻辑与语义**。但它们的含义是一致的：
  **Context = 帮助描述"系统操作"与"遥测"之间关系的元数据（metadata）。**
- 两类 context：**hard / soft**；出现在两个地方：**应用侧 或 基础设施侧**。可观测性前端能识别并支持不同配比，但**没有 context，遥测的价值会被大幅削弱，乃至彻底消失**。

| 类型 | 定义 | 例子 | 关键区别 |
|---|---|---|---|
| **Hard context** | **每请求唯一的标识符**，分布式应用中的服务可以把它**传播给同一请求链路上的其他服务** | 一条 TraceID 从 Web 客户端 → LB → API Server → 另一个服务的函数 → 读 DB → 回值给客户端（图 2-1） | **hard context 直接、显式地连接有因果关系的度量值（causal relationship）** |
| **Soft context** | 各遥测插桩**自己附加到度量值上的各种元数据** | **客户 ID**、服务该请求的**负载均衡器主机名**、遥测数据的**时间戳** | **soft context 可能**连接出因果，**但不保证** |

- **Hard context 的另一个说法**：**logical context（逻辑上下文）**——因为它**映射到一次期望的终端用户交互**。

> [!info] 建议复习原书图表：第 35 页 - 图 2-1（"Hard" and "soft" contexts emitted by a web application）
> 核心结论：同一次 Web 请求里，**hard context 是那条贯穿所有服务的"线"（唯一 ID）**，而 **soft context 是沿途每个服务/基础设施各自往上挂的"标签"**。两者缺一，计算机都做不了可靠的连接。

- **并发度的临界点**（重要判断）：
  - **低并发**时，soft context 也许足以解释系统行为；
  - 但**随着复杂度与并发度上升，人类操作员会迅速被数据点淹没，遥测价值降到 0**。

> [!info] 建议复习原书图表：第 36 页 - 图 2-2（按 group-by 下钻发现异常）
> 上图是某 API 端点的**平均（p50）延迟**——看不出任何有用线索；
> 下图叠加**一个 group-by 维度（客户属性）**——立刻暴露**单个离群客户 FruitCo**。
> 核心结论：**总体平均值之所以更高，是因为一个离群值 FruitCo**；**没有维度下钻，平均值会把问题完全掩盖**。

- **最常被使用的 soft context = time**。经典手法：把多个时间窗在若干仪表/数据源之间**对齐**，然后**肉眼解读**输出；复杂度上升后这个方法就失效了。运维只能被迫**叠加更多 soft context，反复"放大缩小（zooming in and out）"**，直到找到一个足够窄的视角。

- **Hard context 能戏剧性地简化这个探索过程**（p37）：
  1. 把**同类度量互相关联**（例如保证一条 trace 内的各个 **span** 被串起来）；
  2. **跨 instrument 类型互相关联**（metrics ↔ traces、logs ↔ spans）；
  3. **大幅减少**人类排查异常所花时间；
  4. 支撑特定可视化，如 **service map（服务地图）**。

> [!info] 建议复习原书图表：第 36 页 - 图 2-3（Uber 大型微服务系统地图）
> 图注说明这张截图拍于 **2018 年年中**，出处为 Uber Blog《Introducing Domain-Oriented Microservice Architecture》(2020-07-23)。
> 核心结论：**服务地图这种图完全靠分布式追踪提供的 hard context 才画得出来**；**只用 soft context 很难识别这些关系，通常还需要人工介入**。

> [!note] 必背总结句（一句话定住 hard/soft 的分工）
> **Hard context 定义系统的整体形状**（定义服务之间、信号之间的关系）；
> **Soft context 让你能在遥测信号上创建独特的维度**（帮助解释某个信号到底代表什么）。

##### 2.3.2 Telemetry Layering（遥测分层）（p38）

- 前提：**遥测信号之间通常是可相互转换的（convertible）**。
  - 例子：**CDN（如 Cloudflare）**给你的 dashboard 满是网站性能指标（按 HTTP 状态码拆分的请求速率），而**底层数据其实是日志语句被解析成时序指标**。

**但这种"转换"路线有代价**（书里点了三条 + 一个严重后果）：

| 代价类型 | 具体表现 |
|---|---|
| **资源成本** | 转换**消耗 CPU 与内存** |
| **时间延迟** | **转换/变换的环节越多，得到的度量值可用得越晚** |
| **运维负担（toil）** | 管理与维护转换/解析规则本身要花时间，是**纯粹的 toil**；而且难以理解生产到底发生了什么 |
| 🔥**严重后果** | **一个系统经常可以对用户失效好几分钟之后，告警才开始触发** —— 正是因为**系统在低效地使用遥测信号** |

- **更好的解法：分层（layering）而非转换**。
  - 不是把单一"稠密"信号（如应用日志）**转译**成其他形态；
  - 而是**在抽象的不同层级上用更贴合的 instrument 去度量应用与系统行为**，通过 context 把这些信号**连起来**，**让遥测层层叠加/互补（overlapping signals）**，再**以合适高效的方式记录和存储**。
  - 结论：这样的数据**能回答你可能压根没想到要问的问题**。

> [!info] 建议复习原书图表：第 39 页 - 图 2-4（Layered signals：分层信号）
> 分层链路：**Histogram 度量 API 延迟 → 通过 **Exemplar** 链接到具体 trace → trace 再链接到 profile 或 log**，拿到组件级 / 函数级洞察。
> 核心结论：**"哪种数据该发、哪种数据该存"的决策依据应该是吞吐量、告警阈值、SLO/SLA，而不是"手头只有日志所以只能转日志"。**

- **OTel 就是按这个思路造的**：
  - **metrics 可以挂 Exemplar**，把一个具体度量点链接到指定 trace；
  - **logs 在被处理时也会被附着到 trace context 上**。

##### 2.3.3 Semantic Telemetry（语义化遥测）（p40）

> [!note] 必背金句（本章最有传播性的一句）
> **"Monitoring is a passive action. Observability is an active practice."**

- 即使遥测已经**高度上下文化、高度分层**，也**不足以达成可观测性**：你还得把它**存下来**，还得**主动去分析**。
- **有效消费遥测的能力受制于一堆因素**：**存储、网络带宽、遥测创建开销**（创建与传输信号要花多少内存/CPU）、**分析成本、告警评估频率**等等。

> [!warning] 最尖锐的一句（值得抄在首页）
> 说得更直白些：**你理解一个软件系统的能力，归根结底是一道成本优化题**（a cost-optimization exercise）。
> **"How much are you willing to spend in order to understand your system?"**

- **现状之痛**：
  1. **开发者能提供的 context 量经常被限制** —— 因为挂在遥测上的元数据会**抬高存储与查询成本**；
  2. **同一份数据常被分析多次、服务于不同目的** —— 例：**HTTP 访问日志**既是衡量某台服务器性能的好数据源，也是安全团队盯**未授权访问**的关键信息 → **同一份数据要被多个工具、用不同接口、不同查询语义处理多遍**；
  3. 还得**祈祷**你需要的东西**没因为"存起来太贵"而被丢掉**。

- **OTel 的答案：portable, semantic telemetry**
  - **Portable（可移植）**：可以配任何可观测性前端使用；
  - **Semantic（语义/自描述）**：**self-describing**。
    - 举例：OTel 的一个 **metric point** 自带元数据，告诉前端 **这个 metric 的粒度（granularity）** 以及 **每个唯一 attribute 的描述**。
    - 前端据此可以**更好地可视化 metric 查询**，并且让你**不只能搜"度量的名字"，还能搜"它到底在度量什么"**。

> [!note] 定位句
> OpenTelemetry 本质上是**理解系统的一次进化步骤**：它是过去二十年"定义与统一可观测性"工作的**总结（summation）**。
> 作为一个行业，**我们创新的速度快过我们落地或定义有意义的标准的速度**。OpenTelemetry 改变了这个算式。

#### 2.4 What Do People Need?（各类人到底要什么？）（p41）

##### 2.4.1 Developers and Operators（开发者与运维）（p41）

**四条需求（必背）**：

| 需求 | 含义 |
|---|---|
| **High quality / contextual / correlated / layered** | 数据本身要高质量、高上下文、强关联、可分层 |
| **Built-in** | 遥测要**内建**，而不是事后补 |
| **Consistently ubiquitous** | 在**很多来源**都能拿到，而且要**一致地** |
| **Modifiable** | 要能改——既能改内建遥测，也能加新遥测——并且**在多种语言、runtime、云之间保持一致的方式** |

- 现实中的插桩选型：**Log4j、StatsD、Prometheus、Zipkin**；专有工具则提供**自己的插桩 API 与 SDK**，以及对流行框架/库/数据库的**内建集成**。

> [!note] 核心考点（本节最重的判断）
> **这些插桩库和格式决定了你能多好地通过遥测建模你的系统。插桩库的选择会限制你系统的有效可观测性**：
> **如果你发不出带正确 context 与语义的正确信号，你可能干脆就没有能力回答某些问题。**

- 学可观测性最大的挑战之一：**每个人做得都不太一样**。有强大集中化平台工程/内部工具团队的组织，也许能提供强大集成良好的插桩库；**但很多组织没有**。

> [!info] 为什么"必须内建"——这节的杀手论证
> 问题不是"系统大且复杂"（一直都有），真正不同的是 **变化的速度以及由此带来的人类理解力的丧失（the rate of change and the resulting loss of human understanding）**。
> 在慢节奏世界里，**有一批人**理解应用的微妙之处与整体拼图——**我们叫他们质量保证（QA）**。
> 随着越来越多组织**抛弃传统 QA 流程**，用 CI/CD 取而代之，人们**越来越难吸收一个系统的"形状"**。
> → **我们走得越快，就越需要无处不在的高质量遥测来描述发生了什么、为什么发生。**

- 运维侧还需要**丰富的工具生态**来采集和处理遥测：每天生成 **PB 级**的 logs/metrics/traces 时，你需要**从噪声中切出信号（cut through the noise so you can find the signal）**。数据太多，**存不下也看不完**，而且**大部分数据大概率没意思**。因此运维依赖：
  - 能产出**广泛多样信号**的插桩；
  - 能**把不重要的东西过滤掉**的工具。

##### 2.4.2 Teams and Organizations（团队与组织）（p43）

- 干系人不止开发者，还包括**安全分析师、项目经理、C-suite（高管层）**。他们可能需要**同一份数据的不同视图、不同分辨率**；可观测性也是**威胁态势、业务规划、整体健康**的关键一环。

**所有人都能受益的三件事**：

1. **Open standards that prevent vendor lock-in**（防厂商锁定的开放标准）
2. **Standard data formats and wire protocols**（标准数据格式与线协议）
3. **Composable, extensible, and well-documented instrumentation libraries and tools**（可组合、可扩展、文档良好的插桩库与工具）

> [!note] 为什么组织这么在意"标准"（反直觉但真实）
> **"Predictability is catnip to most organizations"**（可预测性对多数组织来说是猫薄荷）——那就是流程存在的原因：**它们用效率换风险降低**（"风险"是多数企业最不喜欢的词）。
> 在**创新实践**上冒险没问题；在**"你的应用是否还活着"**这件事上冒险，就**不那么可以接受了**。

**采用开放标准的收益**：

| 收益 | 说明 |
|---|---|
| **可维护性** | 开放格式 → **培训机会增多**。新人不必被缓慢地上手到你们**自研的内部方案**，而是掌握**一个开放标准**，且这份知识**能跟着他们带进带出**。这既改善**既有插桩的维护**，也改善**新人快速上手为 productive 成员的速度** |
| **面向未来（future-proof）** | **2021-2023 年**，业界经历了**多轮整合、收购与失败**（可观测性产品，大小皆有）。过去 20 年，多个 metric 格式被创造并流行，**随即被新入场者打到停滞或衰落** |

> [!warning] 硬数据（写方案时的杀手锏）
> **Coinbase 在 2022 年花了 6500 万美元买 Datadog。**
> 作者的原话很克制："**We're not saying it wasn't worth it, but gosh, that's a lot of money.**"

**最后一个因素：兼容性（compatibility）**
- 你**不太可能**为了换新的就把现有（还能用的）插桩**铲掉**，多数情况下那也不明智——**除非你能拿到显著更多的价值**。
- 这方面没有铁律，所以你需要的是：**桥接新旧的能力**、**在保留现有成果的同时采纳新实践**，以及把既有遥测 **"升级（level up）"成标准格式**。

#### 2.5 Why Use OpenTelemetry?（为什么偏偏是 OpenTelemetry？）（p44）

> [!note] 核心考点：两个不可替代的价值观
> OTel 提供**两个别处找不到的根本价值**：**① Universal Standards（通用标准）** 与 **② Correlated Data（关联数据）**。

##### 2.5.1 Universal Standards（p44）

- 提供了**创建高质量、无处不在的遥测**的方式；提供**把该遥测表示并传输给任何可观测性前端的标准方式**，从而**消除厂商锁定**。
- 它的目标是：**让遥测成为云原生软件的内建特性（a built-in feature of cloud native software）**，并且**在很多方面正在实现这个目标**。
  - 截至写作时，**三大云厂商 Amazon / Azure / Google Cloud Platform 都支持 OpenTelemetry，并且正在走向以它标准化**；
  - **所有主流可观测性平台与工具都以某种方式接收 OpenTelemetry 数据**；
  - **每个月都有越来越多的库和框架**采用 OTel。

> [!note] 全书最强判断之一（原文重量级表态）
> "OpenTelemetry presages a future in which **telemetry is truly a commodity**…" —— 所有软件都在表层之下生成**丰富的遥测数据流**，你按自己的可观测性目标**引流、挑选**即可。
> "**It's more than just an emerging standard—it's inevitable at this point, and it's something you will need to adopt.**"

##### 2.5.2 Correlated Data（p45）

- OTel **不只是对既有实践的编纂（codification）**。要推动这个领域向前，下一代可观测性工具必须：
  1. **有效地对运维人员的调查工作流建模**；
  2. **运用机器学习**去浮现那些**难以凭直觉发现的相关性**。
- **流畅的工作流与高质量的相关性，只有在全部遥测被正则化（regularized）并互相连接起来之后才可能发生。**

> [!warning] 必背区分（面试/答辩高频）
> **OpenTelemetry 不是"把 traces、metrics、logs 堆在同一个地方的一堆数据"。**
> 这些全部是**同一个数据结构**的一部分，**彼此连接成一张描述整个系统随时间变化的单一图（a single graph）**。

#### 2.6 Conclusion（小结）（p45）

- 本章回答了 **why**；本书其余部分回答 **how**。
- 脚注里的两条有价值的数据：
  - **VOID Report 2022**：揭示了**事故严重程度与持续时间之间缺乏关联** → 作者的推论很重要：**遥测的重要之处并不在于它能降低 MTTR**（这句会让很多人意外，务必记住）。
  - **Burnout 综述**（Tulili, Capiluppi, Rastogi, *Information and Software Technology* 155, 2023-03: 107116）：
    对软件工程倦怠研究的系统性映射发现，
    **"work exhaustion（工作耗竭）"是离职（turnover）最显著、最持久的预测因子之一**。

> [!question] 自测（第 1-2 章）
> 1. 分布式系统的两个构成要素是什么？各自的例子？
> 2. "三大支柱"这个说法好在哪里、糟在哪里？作者更喜欢的说法是什么？
> 3. 为什么测试环境与小规模部署复现不了某些生产问题？（关键词：emergent side effects）
> 4. 生产排障的三大挑战是什么？造成它们的四条共同成因是什么？
> 5. Hard context 与 soft context 的定义，以及那句"各自定义什么"的总结句？
> 6. 为什么图 2-2 里只看 p50 平均值会漏掉 FruitCo？
> 7. 为什么说" telemtry 分层优于信号互转"？请举出三条代价。
> 8. "1 monitoring is passive, 2 observability is active" 的完整表述是什么？
> 9. OTel 的 metric point 自带哪些元数据，让前端能做到什么？
> 10. Coinbase 2022 年在哪项上花了多少钱？作者对此的表态是什么？
> 11. VOID Report 2022 的结论颠覆了什么常识？


---

### 第 3 章 OpenTelemetry Overview（总览）（p47）

> [!abstract] 本章主线
> 第 3 章是全书**数据模型的核心章**：介绍 OTel 用来把各部件拼在一起的 **high-level model（图 3-1）**。
> 主线是一条**自下而上的五层**：**Signals（Traces / Metrics / Logs）→ Context（time / attributes / baggage）→ Attributes & Resources → **Semantic Conventions** → OTLP**，最后用 **Compatibility & Future-Proofing** 兜底（永不会有 v2.0 + telemetry schema）。
>
> **一句话记住各层角色**：signals 是**动词**（描述系统怎么运作），semantic conventions 是**名词**（描述它在干什么）。

> [!tip] 复习建议
> 本章是**最该反复回看的一章**。第 5-8 章的 SDK 配置和 Collector 管道，本质上都是在对这一章的构件做操作。建议能默画图 3-1。

#### 引言：OTel 到底解决哪两个大问题（p47）

- 卷首语：Alan J. Perlis —— "**You can't communicate complexity, only an awareness of it.**"
- 学 OTel 不能只看它在云原生软件里的位置，还要看它在**更大的商业和开源可观测性市场**中的位置。

| OTel 解决的**两个大问题**（二而一，拆开说清） | 释义 |
|---|---|
| ① 给开发者提供一个**单一方案**，用于对自己代码做**内建（built-in / native）插桩** | **Native instrumentation** = 一个库/服务/托管系统**直接从应用代码里**产出多种遥测信号，并且这些信号**互相已经在 hard context 上链接好了** |
| ② 让**插桩与遥测数据**能和**可观测性生态里的其他部分广泛兼容** | — |

- 你需要的**不仅是**一个通用 API/SDK，而是一套 **"nouns and verbs"（名词和动词）**——一套关于**"东西是什么意思"**的通用定义，也就是 **semantics**。
  - **不只是**跨信号保持一致的属性（那是其中一部分）；**为了把数据互相关联起来，你必须在遥测之间保持一致的 attributes 和 labels。**
  - 结论：**真正的原生插桩 = 语义上准确的插桩（semantically accurate instrumentation）。**

> [!warning] 核心要求（作者划的重点）
> 学会 OTel **不只是**会"创建一个 span"或"初始化 SDK"——你需要理解 **signals、context、conventions**，以及它们如何拼在一起。

> [!info] 建议复习原书图表：第 48 页 - 图 3-1（A high-level model of OpenTelemetry）
> 核心结论：OTel 的高层模型是**分层**的——插桩产生 signals → context 把 signals 串起来 → attributes/resources 给数据加维度 → 语义约定标准化这些维度 → OTLP 负责搬运。
> **本章余下部分就是按这张图从上到下逐层展开的。**

#### 3.1 Primary Observability Signals（三大一级信号）（p49）

##### 3.1.1 白盒 vs 黑盒插桩（p49）

- **Instrumentation（插桩）** = 给服务或系统**添加可观测性代码**的过程。两大路子：

| 方式 | 做法 | 适用 |
|---|---|---|
| **White-box（白盒）** | **直接**把遥测代码加到服务或库里 | 自己能改的代码 |
| **Black-box（黑盒）** | 借助**外部 agent 或库**产出遥测，**无需直接改代码** | 不能改的代码（第三方/遗留） |

- 两种方式的共同目标：**产出一个或多个 signals** —— 关于**某个进程里正在发生什么**的**原始数据**。
- OTel 关注 **三个一级信号：**Trace**、**Metric**、[[Log]]**（按重要性**大致排序**）。

> [!note] OTel 未来还会加的两个信号（脚注 2，冷考点）
> OTel 当时正在做的两个新信号：
> - **session**：表示一个 Web/移动客户端里**一段连续的客户端会话**的信号；
> - **profile**：一组 **stack trace 与指标**，用于提供**行级性能数据**。

**四大目标（信号重要性排序的依据，务必与上面的 OTel 术语对照）**：

| # | 目标（原文） | 白话 |
|---|---|---|
| 1 | Capturing the relationships between services using **actual production data** and service-to-service communication | 用**真实生产数据 + 服务间通信**来捕获服务之间的关系 |
| 2 | Annotating service telemetry with **consistent and descriptive metadata** about what the service is doing and where it's running | 给遥测打上**一致且具描述性的元数据**（它在做什么、跑在哪） |
| 3 | **Definitively identifying** the relationships between arbitrary groups of measurements — "this thing happened at the same time as this other thing" | **确定性地**识别任意一组度量之间的关系 —— "这件事和那件事**同时**发生了" |
| 4 | **Efficiently** creating accurate counts and measurements of events — 例如请求数、或**有多少请求耗时落在 100~150 ms 之间** | **高效地**创建准确的计数与度量 |

> [!warning] 为什么难（原文给出的现实规模）
> 这些任务**在规模上极其困难**：大企业为了完成诸如"枚举各类服务的数量与关键程度"这种**看起来很简单**的任务所花的钱，数量堪称** staggering（惊人）**。
> 小组织也开始受同样折磨——**云原生架构的复杂性**带来了大量**短暂且动态（ephemeral and dynamic）**的工作。
> → OTel 就是为**云原生架构**提供完成这些任务所需的**构建块**，因此它的重心是**为云原生软件提供语义准确的插桩**。

##### 3.1.2 Traces（p50）

- **Trace = 在分布式系统中对"工作"建模的一种方式**。可以理解为**一组遵循明确 schema 的日志语句**。
- 每个服务做的工作通过 **hard context** 链接在一起（图 3-2）。
- **"Tracing is the fundamental signal of observability for a distributed system."**（分布系统上最重要的一等信号）
- **每个 trace = 某次事务的一组相关的、称为 **Span** 的 logs**；**每个 span 又包含各种字段**。
- 类比：如果你熟悉**结构化日志**，可以把 trace 想成**一组通过共享标识符关联起来的日志**。

> [!info] 建议复习原书图表：第 51 页 - 图 3-2（A basic payment application for a store）
> 图上半部分是一家商店的基础支付应用架构，图下半部分是**其下方描述的支付请求的 trace**。
> 核心结论：**一次用户支付旅程 = 一条 trace**，各服务在其中贡献各自的 span，靠 hard context 串起来。

**结构化日志与 tracing 的真正区别（p52）**：
tracing 对**请求/响应型事务**是极强的信号——而这种事务模式**在云原生分布式系统里到处都是**。

**Trace 的三项语义优势（必背）**：

| 优势 | 说明 |
|---|---|
| ① 一次 trace = 一次事务 / 一次旅程 | **一条 trace 对应一个用户穿越系统的路径** → trace 是**建模终端用户体验的最佳方式** |
| ② 一组 trace 可**跨多个维度聚合** | 从而发现那些**否则很难察觉的性能特征** |
| ③ trace **可以转换成其他信号**（如 metrics） | 允许对原始数据**降采样而不丢失关键性能信息**。换句话说：**单条 trace 就包含了计算单次请求所需的一切信息** |

> [!info] 侧栏 GOLDEN SIGNALS（黄金信号）（p52）
> 出处：**Google SRE Handbook** 定义的**对一个系统必须测量的四个关键指标**：
> - **Latency（延迟）**：服务一个请求所需时间
> - **Traffic（流量）**：请求数量
> - **Errors（错误）**：失败请求的比率
> - **Saturation（饱和度）**：系统资源利用率的度量
>
> **关键推论**：因为 trace 可以被转换成 metric，所以**一条 trace 就足以算出这一次请求的全部四个黄金信号**。

- **定位句**：Tracing 是**事务可观测性的核心**，是理解生产分布式系统的性能、健康与行为的**最佳方式**。但它**不是唯一方式**——可观测性要求你把多个信号**融合（blend）**。

##### 3.1.3 Metrics（p53）

- **Metric = 对系统状态的数值型度量与记录**。例子：
  - 同时登录到系统的**用户数**；
  - 设备上已用的**磁盘空间**；
  - VM 上可用的 **RAM**。
- 价值：因为它们**创建和存储都很便宜**，所以非常适合准确度量系统的**"大图景（big picture）"**。
- 通常是开发者了解系统整体健康时的**第一站**：**ubiquitous（无处不在）、fast（快）、inexpensive（便宜）**。

**传统 metrics 的两个痛点**：

| 痛点 | 具体 |
|---|---|
| **缺 hard context** | 很难（某些情况下**根本不可能**）把一个给定指标准确关联到具体的**终端用户事务** |
| **难改动** | 尤其当 metric 定义在**第三方库和框架**里时。当两个相似 metric 的**上报方式或时机不一致**时，就会带来麻烦 |

- 现实反馈：作者与运维/可观测性团队交流得知，**控制 metrics 的成本与复杂度是他们的主要挑战之一**。

**OpenTelemetry metrics 的三个设计目标（必背）**：

| # | 目标 |
|---|---|
| 1 | **Developers** 应能在代码中定义重要的、**语义上有意义**的事件，并指定**这些事件如何转换成 metric 信号** |
| 2 | **Operators** 应能通过**聚合或重新聚合（reaggregating）**这些 metric 的**时间或属性**，来控制**成本、数据量与分辨率** |
| 3 | **转换不应改变度量的内在含义（intrinsic meaning of a measurement）** |

**举例（图像服务测入站请求大小）**：
1. 用一个 **metric instrument** 以**字节**记录请求大小；
2. 对这些事件施加聚合：如取某个时间窗内的**最大值**，或求和得到某 attribute 下的**总字节数**；
3. 这些流被导出给其他 OTel 组件，在那里**可以进一步修改**——**增删 attribute、或修改时间窗**——而**不改变这些度量的含义**。

**三条重要结论（必背 takeaways）**：

1. OTel metrics **自带语义含义**，**可观测性管道或前端**可以利用它来**智能查询与可视化 metric stream**；
2. OTel metrics 可以通过 **hard 和 soft context** **与其他信号互相关联**，从而让你**为了成本控制或其他目的对遥测信号做分层**；
3. OTel metrics **开箱支持 StatsD 和 Prometheus**，可以把这些既有 metric 信号**映射进 OTel 生态**。

> [!info] 侧栏 EXEMPLARS（p54）
> 定义：OTel metrics 有一种**特殊类型的 hard context**，叫做 **Exemplar**，它让你**把一个事件链接到一个具体的 span 和 trace**。
> 创建方法见第 5 章。
> 这正是第 2 章图 2-4"分层信号"里**直方图 → trace** 那一跳的实现机制。

##### 3.1.4 Logs（p54）

- 为什么放在最后讲？原文解释得很坦白：logs **因为易用而无处不在**，是**让计算机告诉你它在干什么的最低公分母（lowest common denominator）**。OTel 的日志支持，更多是为了**支持你已经用惯的既有 logging API**，**而不是重新发明轮子**。

**现状问题**：
- 既有日志方案与其他可观测性信号之间**弱耦合（weakly coupled）**。
- 把日志数据与 trace/metric 关联起来，**通常靠以下两种相关性手段**：
  - **对齐时间窗**（例如"09:30:25 到 09:31:07 之间发生了什么"）；
  - **比对共享属性**。
- **没有标准的方式**去包含**统一的元数据**，或把 log 信号链接到 trace 和 metrics 上以**发现因果关系**。
- 云原生架构里的分布式系统，往往最终得到**高度割裂（highly disjointed）的日志集**——从系统不同组件采集，且常常**汇聚到不同的工具里**。

**OTel 的做法**：用 **trace context** 以及指向**同时间（concomitantly）记录的 metric 与 trace 的链接**来**丰富（enrich）日志语句**。
大白话：**OTel 会拿你应用代码里既有的日志语句，看看当前有没有 context，如果有，就确保这些日志语句被关联到那个 context 上。**

**在 OTel 里用日志的四个理由（必背）**：

| # | 理由 | 场景 |
|---|---|---|
| 1 | 从**无法被 trace** 的服务里拿到信号 | 遗留代码、**大型机（mainframes）**、其他 systems of record |
| 2 | 把**基础设施资源**（托管数据库、负载均衡器）与**应用事件**关联起来 | — |
| 3 | 理解**不绑定用户请求**的行为 | **cron jobs** 或其他周期性 / 按需工作 |
| 4 | **把它们加工成其他信号**（如 metrics 或 traces） | — |

> [!note] 一个有意思的定位
> 传统上 logging 与 tracing 在**效用上占据同样的"心智空间"**，但 logs **被认为更灵活、更好用**。
> OTel 没有否定这一点，而是把 log 定位为"**不可 trace 的部分该怎么观测**"的答案。

#### 3.2 Observability Context（p55）

- 前面提到的 attributes、resources 等等，**在某种层面上是同一个东西——元数据（metadata）**。
- **但如果一个 signal 给你某种度量或数据点，是 context 让这份数据变得有意义。**
  - 再次借用交通局的例子：知道**整座城市有多少人在等公交**是有用的，但**没有"他们在哪等"的 context，你就无法知道要在哪里加车**。

> [!note] OpenTelemetry 的**三种基本 context**（必背）
> **① time（时间）**：什么时候发生的
> **② attributes（属性）**
> **③ the context object itself（上下文本体）**

> [!warning] 侧栏 OK, BUT WHEN DID SOMETHING HAPPEN?（时间不可靠！）（p56）
> 核心结论：**时间看似是给事件排序的合理方式，但在分布式系统的遥测里它极其不可靠。**
> 时钟会因为多种因素**漂移并失准**：**线程执行被暂停、资源耗尽、设备睡眠/唤醒行为、网络连接丢失**。
> **硬数据**：**即便是在单个 JavaScript 进程里，在一小时内系统时钟也可能丢失高达 ~100 ms 的精度。**
> → 这就是为什么需要**特定的 context**（如 trace 内调用之间的关系、共享 attributes）来替代纯时间排序。

##### 3.2.1 The Context Layer（上下文层）（p56）

- **OpenTelemetry Context Specification 的定义**（原文照抄，必背）：
  context 是一个 **"propagation mechanism which carries execution-scoped values across API boundaries and between logically associated execution units"**。
  - **execution unit（执行单元）** = 某种语言里的一个**线程、协程或其他顺序代码执行构造**。
- 换句话说：**context 负责跨越"缝隙"搬运信息**——
  - **同一台机器上**两个服务之间，通过 pipe；
  - **不同服务器**之间，通过 RPC；
  - **同一进程内**不同线程之间（图 3-3）。

**context layer 的目标**：提供一个**干净的接口**，接到语言里**既有的 context 管理器**上——
例如 **Golang 的 `context.Context`**、**Java 的 ThreadLocals**、**Python 的 context manager**——或者接到其他合适的载体（carrier）上。
**重要的是：context 是必需的（required），并且它承载一个或多个 **Propagator**。**

**Propagator 的工作方式**：
1. **请求开始时**，OTel 基于**已注册的 propagator** 为该请求**创建一个唯一标识符**；
2. 该标识符**加入 context**；
3. **序列化**后发送给下一个服务；
4. 下一个服务**反序列化**并加入**本地 context**。

> [!info] 建议复习原书图表：第 58 页 - 图 3-3（Context flows between services and within a service）
> 核心结论：**context 传播分两类——inter-service（服务间，跨网络）与 intra-service（服务内，跨线程/协程）**，两者都用同一套 context 抽象，这是 hard context 能在任意拓扑下不中断的原因。

> [!info] 侧栏 BAGGAGE（p57）
> 定义：**Propagator 除了搬运请求的 hard context（如 **W3C Trace Context**），还可以搬运一种叫 baggage 的东⻄——即 soft-context 值。**
> - 用途：把你可能想**挂到其他信号上**的值（例如 **customer ID、session ID**）从**它们诞生的地方**传送到系统的其他部分。
> - ⚠️**铁律**：**baggage 一旦加入就无法移除，并且也会被传输给外部系统** —— 所以**往里面放东西要非常小心**！

- **hard context 的基石**：任何启用了 OTel tracing 的服务，都会**创建并使用 tracing context** 来产出代表该服务中所做工作的遥测数据；此外，OTel 可以把这个 context **关联到其他遥测信号**（如 metrics 或 logs）。

**context 的第二个来源 —— 语义约定**（p58）：
OTel 项目维护了一整套 **semantic conventions**，创建**一致且清晰的元数据集合**，可以施加到遥测信号上。这些约定让你可以**跨标准维度做分析**，**减少数据被后处理与归一化的需要**。
覆盖范围从**元数据**（代表资源，如 server hostname、IP 地址、cloud region）到**具体的命名约定**（HTTP 路由、serverless 执行环境信息、pub-sub 消息队列方向）。例子可在 OTel 项目官网查到。

> [!info] 侧栏 MERGING STANDARDS（p59）
> **2023 年 4 月，OpenTelemetry 与 Elastic 宣布把 Elastic Common Schema（ECS）并入 OpenTelemetry Semantic Conventions。**
> 完成后**竞态的遥测元数据标准会变少**；这是云原生领域标准制定工作价值的绝佳例证。
> （可与第 14 行作者致谢里 Ted 对 ECS 维护者的感谢对照看。）

> [!note] 一句定住语义约定的地位（本章最值得背的比喻）
> 如果 **traces、metrics、logs 是描述你的系统如何运作的"动词"**，
> 那么 **semantic conventions 就是描述它在做什么的"名词"**。

##### 3.2.2 Attributes and Resources（p59）

- **每一条 OTel 发出的遥测都有 attributes**（在其他监控系统中你可能听过它们叫 **fields** 或 **tags**）。
- **Attribute = 一个 key-value 对，描述某个遥测的某个有趣/有用的维度。**它们是你**想用来 filter 或 group by** 的东西。

| 交通系统的例子 | p59-60 |
|---|---|
| 裸数据 | **一天内的乘车人数**（单一数量） |
| 加上 attribute 后可问的新问题 | **交通方式**、**出发车站**、甚至**姓名这样的唯一标识** → 于是能问：哪种交通方式最流行？某些车站是否超载？甚至可跨时间追踪使用模式 |

| 分布式系统的例子 | 你可能想考虑的维度（p60） |
|---|---|
| workload 的 **region / zone** | ✅ |
| 服务跑在哪个具体 **pod / node** | ✅ |
| 请求是发给哪个 **customer / organization** | ✅ |
| 消息队列上消息的 **topic ID / shard** | ✅ |

**Attributes 的硬性规则（p60，全是考点）**：

| 规则 | 说明 |
|---|---|
| 值的类型 | 一个 attribute key 可以指向**单个**：`string` / `Boolean` / **floating point** / **signed integer** |
| 数组 | 也可以指向**同类型值的同构数组（array of homogeneous values）** |
| key 不可重复 | **attribute key 不能重复**；想给同一个 key 赋多值 → **必须用数组** |
| 🔥**数量上限** | **默认任何单条遥测最多 128 个唯一 attributes**；**对值的长度没有限制** |

> [!warning] 为什么有 128 这个上限（两条理由，必背）
> 1. **创建/赋值 attribute 不是免费的**：OTel SDK 需要**为每个 attribute 分配内存**，在**意外行为或代码错误**的情况下**非常容易 OOM**。
>    —— 顺带一句原文吐槽：**这类崩溃极难诊断，因为你同时也在丢失关于正在发生什么的遥测数据。**
> 2. **基数爆炸（cardinality explosion）**：给 **metric instrument** 加 attribute 时，向时序数据库发数据会**迅速触发基数爆炸**。

> [!info] 建议复习原书图表：第 62 页 - 图 3-4（Cardinality in action）
> **每一个「metric name + attribute value」的唯一组合都会创建一条新的 time series。**
> 例子：`status_code` 的基数 = 3 → 只有 3 条时间序列；若再加上一个拥有**数千乃至数百万**取值的 `customer_id` → **立刻变成数千/数百万条时间序列**。
> 核心结论：**度量的时间序数量随 attribute 取值数指数增长**，会导致后端**资源耗尽或崩溃**。
> 补充：**不管什么信号类型，attribute 都是每个 point/record 独立的**；每个 span / log / point 上挂几千个 attribute，会迅速**撑爆内存、带宽、存储和 CPU**。

**两种管理 attribute 基数的办法（p62）**：

| 方法 | 说明 |
|---|---|
| ① 用**可观测性管道、views 等工具**在遥测**产生与被处理时降低基数** | **OTel 就是专门为这个用例设计的**，尤其是 metrics。详见第 5、6 章 |
| ② **在高基数 metric 上省略这些 attribute**，把那些 key **改放到 span 或 log 上** | **span 和 log 一般不会遭受上述基数爆炸**；而且**更多结构化元数据通常是好事**——能问出更有趣的问题，并能通过 crafting 精确且具描述性的自定义 attribute 建立对系统的**真实语义理解** |

**Resource：一种特殊的 attribute（p63）**

> [!note] Resource vs Attribute 的本质区别（必背）
> **Attributes 可以随请求不同而变化；Resources 在整个进程生命周期内保持不变。**
> 例：
> - **服务器 hostname** → **resource attribute**（进程存活期间不变）
> - **customer ID** → **不是**（每个请求都可能不同）
> 创建 resource attribute 的更多细节见第 5、6 章。

#### 3.3 Semantic Conventions（语义约定）（p63）

- **书里的一则轶事**（很有代入感）：几年前 Prometheus 与 OpenTelemetry 的维护者开会时，一位未具名的 Prometheus 维护者吐槽说：
  "**You know, I'm not sure about the rest of this, but these semantic conventions are the most valuable thing I've seen in a while.**"（听着有点傻，但这是真的。）

**要解决的问题**：系统运维为了**让 attribute 的 key / value 及其含义**在**多个云、应用运行时、硬件架构、以及框架库的不同版本之间保持一致**，被迫承受**大量 toil**。

**Semantic Conventions 的目标**：消除这个**一致性的痛点来源**，给开发者提供**一套众所周知且定义良好的 attribute key 与 value**。

> [!warning] 时效性标注（原文自述状态）
> 截至写作时（2024-03），这些 conventions **正在向 stability 推进**。作者的原话："**by the time you read this, we hope that many of them will be stable.**"
> → 复习时留意：这是一条**会随时间失效**的陈述，实际稳定状态请以当前 OTel 文档为准。

**Semantic Conventions 的两个主要来源**：

| 来源 | 说明 |
|---|---|
| ① **项目自身描述并发布的 conventions** | - **独立版本化**（与其他 OTel 组件解耦）<br>- **每个版本包含一个 schema**，列出**验证与变换规则**（见后文 Compatibility and Future-Proofing）<br>- 目标是覆盖**云原生软件中大多数常见资源与概念**<br>- 例子：**exception 的语义约定**定义了**异常与 stack trace 应如何记录在 span 或 log 中** → 对写插桩代码的人和写可观测性前端的人都有用，**前端可以据此创建支持这类语义数据的 UI** |
| ② **平台团队与其他内部来源** | OTel 是**可扩展、可组合**的，你可以**自己写一个 semantic conventions 库**，包含**特定于你的技术栈或服务**的 attribute 与 value |

**来源 ② 对组织的巨大好处**：
- 让拥有**集中式可观测性团队**的组织，可以提供工具确保**跨团队 telemetry 数据拥有一致的 attribute**；
- 并且可以**利用后文要讲的 telemetry schema 概念**，在**自家内部 schema 变化时提供迁移**；
- 这**减轻了内部平台维护者的负担**——**不再是一页页的 rewrite rule 和正则表达式**，而是**直接用 OTel 内建函数施加变换**。

**对第三方库 / 框架开发者的好处**：语义约定让他们可以 **"ship their observability"（把可观测性随软件一起发布）**，给用户**定义良好的 attribute 去监控和告警**。
作者展望：希望未来能看到更多类似 **OpenSLO** 和 **OpenFeature** 的工作，为用户提供**在 OTel 数据之上定义告警、dashboard 和查询的开放标准**。

#### 3.4 OpenTelemetry Protocol（OTLP）（p64）

- OTel 最令人兴奋的特性之一：提供**用于可观测性数据的标准数据格式与协议**。

> [!note] **OTLP** 要点（必背）
> - 提供**单一、被广泛支持的 wire format**（数据**在内存里如何存储 / 在网络上如何发送**），用于在 **agents、services、backends** 之间传输遥测；
> - **既能以二进制编码发送/接收，也能用文本编码**；
> - **目标是使用较少的 CPU 和内存**。

**对遥测生产者的好处**：
- 生产者可以在**既有遥测导出格式**之上加一层**薄薄的转换层**来打到 OTLP，从而与海量既有系统兼容；
- **这类集成已有数百个**，例如：**OTLP over AWS Kinesis Streams**、**OpenTelemetry Collector 的 contrib receivers**；
- 此外，这种**转换还可以把既有 attribute 重映射（remap）到指定的语义约定上**，确保**新旧数据之间的一致性**。

**对遥测消费者的好处**：
- 可以用 OTLP 对接**几十种开源与商业工具**，**摆脱专有锁定**；
- OTLP **可以导出到 flat files 或列式存储**，甚至导出到**事件队列（如 Kafka）** → 遥测数据与可观测性管道**几乎可以无限定制**。

**对长期投资的保护**：
- OTLP 是 OTel 项目里**活的部分**：**新信号会带来更新需求**，但它**对旧的 receiver 和 exporter 保持向后兼容**，确保投资不会随时间白费。
- 要使用新功能/特性**可能需要升级数据格式**，但**OTLP 里的遥测会始终与你的分析工具保持兼容**。

#### 3.5 Compatibility and Future-Proofing（兼容性与面向未来）（p65）

- OTel 的地基建立在**两个点**上：**① 基于标准的 context 与 conventions；② 通用的数据格式**。
- 问题：会有**新信号、新特性、不断壮大的工具与客户端生态**——你怎么保持最新、怎么为变化做规划？
- 答案：**项目制定了一套严格的版本化与稳定性指南**，指导它的思路与路线图。

> [!note] 必背承诺
> **永远不会有 OpenTelemetry v2.0。**
> 所有更新都会**沿着 v1.0 这条线持续下去**；虽然**可能有弃用与变更**，但都会**按照公布的 timeline 发生**。

> [!info] 建议复习原书图表：第 67 页 - 图 3-5（OpenTelemetry's long-term support guarantees）
> 核心结论：这是一张**长期支持（LTS）保证的时间轴**，明确各类组件在被弃用/替换后**还要被支持多久**。复习要点是"支持期是**有公布时间表（timeline）的**"，而不是无限。

**Telemetry Schemas（遥测 schema）**：
- 用来帮助遥测的**消费者与生产者**应对**语义约定随时间的变化**。
- 两条落地路径：
  1. **构建 schema-aware 的分析工具与存储后端**；
  2. **依赖 OpenTelemetry Collector 执行 schema 转换**。
- **收益**：你可以**享受语义约定更新（及其在分析工具里的新支持）带来的好处，而不需要给既有服务重新插桩或重新定义输出**。

> [!info] 建议复习原书图表：第 68 页 - 图 3-6（An example of a schema-aware telemetry system）
> 核心结论：**schema-aware 系统的关键是把"旧 schema 遥测"在管道中自动变换成"新 schema"**，从而让分析工具只面对一种 schema —— 这也是第 8 章 Collector 做 schema migration 的理论依据。

#### 3.6 Conclusion（p68）

- 综合起来，**这些提供稳定性与无缝升级路径的努力**，让 OTel **独特地适合**解决两类主体的挑战：
  - **想要统一遥测系统标准的大型组织**；
  - **被既有工具限制的开发者与运维**。
- **无论是做一个业余项目的单个工程师，还是制定多年监控与可观测性战略的 Fortune 10 公司**，OTel 都能对如下问题给出一个**清晰且无歧义**的答案：
  **"What logging / metrics / tracing library should we use?"**

> [!question] 自测（第 3 章）
> 1. OTel 解决的**两个大问题**分别是什么？什么叫 native instrumentation？
> 2. "nouns and verbs" 的比喻里，谁是动词谁是名词？
> 3. 三大信号按重要性排序是什么？四大目标分别对应什么能力？
> 4. 白盒/黑盒插桩的区别？为什么 OTel 把日志放在最后讲？
> 5. 黄金信号是哪四个？为什么一条 trace 就能算全？
> 6. OTel metrics 的三个设计目标？「转换不应改变什么」？
> 7. 在 OTel 里继续用日志的四个理由？
> 8. OTel 的三种基本 context 是什么？为什么"时间"不可靠（举出那个硬数字）？
> 9. Context Specification 那句英文定义？context layer 对接了哪些语言的既有机制？
> 10. Baggage 是什么？放进去有什么不可逆后果？
> 11. Attribute 的取值类型、key 规则、默认条数上限分别是？为什么有上限（两条）？
> 12. 控制基数的两种方法？Resource 和 Attribute 的本质区别？
> 13. **OTLP** 的三种编码/落地方式？对生产者与消费者各自的好处？
> 14. 为什么"永远不会有 OTel v2.0"？telemetry schema 解决什么问题？

---

### 第 4 章 The OpenTelemetry Architecture（架构总览 + Demo 实操）（p70）

> [!abstract] 本章主线
> 前半章讲**构件（components）**：OTel 由**三类组件**组成 → ① 装在**应用内**的插桩 ② 面向**基础设施**（如 K8s）的 exporter ③ 把遥测送去存储的**管道组件**。
> 后半章用官方 **Astronomy Shop Demo**（14 个微服务）**端到端实操**：故意打开故障开关 → 用 **spanmetrics connector** 从 trace 生成 dashboard → 反查具体 route → 跳到 trace → 靠自定义 attribute `app.product.id` 锁定根因。
> 结尾上升到 **"新的可观测性模型"**（图 4-12）：统一插桩 → OTLP → 任意存储/分析工具。

> [!tip] 复习建议
> 本章务必自己真的把 demo 跑一遍（`make start`）。自己看一遍的效果远强于读笔记；笔记里保留的是**关键命令、关键 URL、关键字段名**。

#### 引言：三类组件（p70）

- 卷首语：Brian W. Kernighan 与 P. J. Plauger —— "**Everyone knows that debugging is twice as hard as writing a program in the first place. So if you're as clever as you can be when you write it, how will you ever debug it?**"

| OTel 的三类组件 | 说明 |
|---|---|
| ① **Instrumentation installed within applications** | 装在**应用内部**的插桩 |
| ② **Exporters for infrastructure**（如 Kubernetes） | 面向基础设施的导出器 |
| ③ **Pipeline components** | 把上述所有遥测**发送到存储系统**的管道组件 |

> [!info] 建议复习原书图表：第 71 页 - 图 4-1（The relationship between OpenTelemetry and analysis components）
> 核心结论：**OTel（左侧）与分析工具（右侧）之间有明确边界**——OTel 负责产生/收集/处理/搬运，右侧的存储与分析不在 OTel 之内。这张图是后面"What's Not Included"小节的视觉表达。

#### 4.1 Application Telemetry（应用遥测）（p70）

- **最重要的遥测来源是应用** → 要让 OTel 正常工作，**必须在每一个应用里安装它**。
- **无论你是用 agent 自动装，还是写手工代码装，要安装的组件是一样的。**

> [!info] 建议复习原书图表：第 71 页 - 图 4-2（OpenTelemetry application architecture）
> 核心结论：应用内部是 **Library/Application code → OTel API → OTel SDK（内含 Sampler / Processor / Exporter）→ pipeline** 这条链路。
> **API 和 SDK 的分离是关键设计**（第 6 章会展开讲它如何解决传递依赖冲突）。

##### 4.1.1 Library Instrumentation（库插桩）（p72）

- **最关键的遥测来自 OSS 库**：**框架、HTTP 与 RPC 客户端、数据库客户端**。
- 理由：这些库在多数应用里干了**重活（heavy lifting）**，所以**来自这些库的遥测往往足以覆盖一个应用执行的几乎所有工作**。
- **现状**：**今天大多数 OSS 库还没有原生 OTel 插桩** → 它们的插桩**必须单独安装**。OTel 为**许多流行的 OSS 库**提供了 instrumentation libraries。

##### 4.1.2 The OpenTelemetry API（p72）

- 库插桩很有用，但你**终究还是会想**给自己关键的应用代码与业务逻辑插桩 → 这时用 **OpenTelemetry API**。
- **重要的一致性**：你安装的那些库插桩**也是用这个 API 写的**，所以**应用插桩与库插桩之间没有本质区别**。

> [!note] OTel API 的一个"杀手特性"（必背）
> **它即使在应用里没有安装 OpenTelemetry 的情况下被安全地调用。**
> 含义：
> - **OSS 库可以自带 OTel 插桩**，当应用真的在用 OTel 时它**自动启用**；
> - 当这个库被装进**不用 OTel** 的应用里时，这些调用**退化为零成本的 no-op**。
> → 这是第 6 章"库应该内建插桩"能在工程上成立的**技术前提**。

##### 4.1.3 The OpenTelemetry SDK（p72）

- 要让来自库和应用的 OTel **API 调用真正被处理**，你必须安装 **OpenTelemetry client** —— 作者称之为 **OpenTelemetry SDK**。
- **SDK = 一个插件框架（plug-in framework）**，由**采样算法、生命周期钩子、exporter** 组成，**可以通过环境变量或 YAML 配置文件来配置**。

> [!warning] 侧栏 INSTRUMENTATION IS CRITICAL!（p73）
> **思考"如何给应用装 OTel"时，很容易只想到装 SDK。**
> 必须记住：**你还需要为你所有重要的库准备插桩。**
> 作为安装流程的一部分，**一定要审计你的应用，确认所需的库插桩是可用的、并且被正确安装了。**
> （这是实践中最常见的翻车点：SDK 装好了、跑起来了，但一条有用的 span 都没有。）

#### 4.2 Infrastructure Telemetry（基础设施遥测）（p72）

- 应用跑在环境里；在云计算中，这个环境由**应用所运行的宿主机** + **用于管理应用实例的平台** + **云厂商运营的各种网络与数据库服务**构成。
- **基础设施的健康极其重要**，而大型分布式系统**有大量基础设施** —— 因此来自这些服务的高质量遥测是**关键**。
- **状态**：OTel 正在**逐步**被加进 Kubernetes 和其他云服务里。
- **兜底**：**即使没有 OTel，大多数基础设施服务也会产出某种有用的遥测**。OTel 自带**若干组件**，可以**收集这些既有数据并把它并入来自应用的遥测管道**（详见第 7 章）。

#### 4.3 Telemetry Pipelines（遥测管道）（p74）

- 从应用与基础设施采集到的遥测**必须被送到可观测性工具做存储和分析** —— 这本身就会变成一个**很难的问题**：
  - 一个大型分布式系统**在高负载下**的遥测量**可能极大**；
  - 因此**网络问题**（**egress 出网流量、负载均衡、背压 backpressure**）可能非常显著。
- **此外：大系统往往也是老系统。** 这意味着它们可能：
  - 有一套**拼凑起来的（patchwork）可观测性工具**；
  - 有**各种数据处理要求**；
  - 总的来说**需要把遥测重度处理并分流（diverted）到不同位置**。
- 结果：**最终拓扑可能非常复杂。**

**应对：OTel 提供两个主要组件**：

| 组件 | 位置 |
|---|---|
| **OTLP**（OpenTelemetry Protocol） | 第 3 章已讲 |
| **OpenTelemetry Collector** | 第 8 章详述 |

#### 4.4 What's Not Included in OpenTelemetry（OTel 不含什么）（p74）

> [!note] 核心考点：OTel 的边界
> **长期存储、分析、GUI 以及其他前端组件，都不包含在 OTel 里，而且永远不会包含。**

**为什么？（这是全书立场的基础）**：

| 论证点 | 说明 |
|---|---|
| 原因是 **Standardization（标准化）** | 虽然**有可能**搞出一种**稳定、通用**的、**描述计算机操作**的语言，但可观测性里的**分析部分将永远在演进** |
| OTel 的目标 | **与所有分析工具协作**，并鼓励人们**在未来构建更多先进与新颖的工具** |
| 结论 | OTel 项目**永远不会扩展出一个"官方"可观测性后端**，因为那会让它相对于世界上其他可观测性系统**变得特殊或被区别对待** |
| **根本的 separation of concerns** | **标准化遥测 → 喂给一个不断演进的分析工具生态**。这是 OTel 项目看待世界的基本方式 |

#### 4.5 Hands-On with the OpenTelemetry Demo（动手：官方 Demo）（p75）

**到本章为止所学的一条快速回顾（作者列的 5 条，建议对照第 1-3 章自测）**：

1. OTel 提供 **APIs、SDKs 和一整套工具生态**，用于**创建、收集、变换并保证遥测数据的质量**；
2. OTel **确保遥测数据是可移植、可互操作的**；
3. 与旧的"三支柱"模型不同，OTel **把 tracing、metrics、logging 与 resources 编织（braids）进单一数据模型**，产生**正则化的、高度关联的、质量一致地高的数据**；
4. **语义约定**确保**来自不同库的遥测是一致的、质量一致地高**；
5. **OTel 只是遥测。**它被设计成**把数据送给各种存储与分析工具**，并**使能更新、更先进的分析工具被构建出来**。

> [!tip] 作者的建议
> 本书的目标**不只是**教你怎么创建一个 metric 或启动一个 span，而是帮你**整体地（holistically）**理解 OTel。**最好的办法是在一个真实应用里看它跑起来。**
> Demo 名字：**Astronomy Shop**。作者"强烈推荐你自己真把它跑起来" —— 动手会澄清很多疑问。

##### 4.5.1 Running the Demo（运行 Demo）（p76）

**环境要求**：

| 项 | 要求 |
|---|---|
| 机器 | 一台较新的笔记本或台式机，**理想 ≥ 16GB RAM** |
| 磁盘 | **约 20GB** 空间（装所有容器镜像） |
| 前置软件 | **已安装并配置好 Docker 与 Git** |

> [!warning] 时效性标注（原文自述）
> 这些指令写于 **2023 年底**，针对 **OpenTelemetry Demo v1.6.0**，硬件是 **2022 MacBook Pro / Apple Silicon M2 Max / 32GB RAM**。
> 更新版本的安装说明、以及**如何在 Kubernetes 上安装**，请看 **OpenTelemetry Demo Documentation**。

**安装两步**：

```bash
# 1. 打开 demo 的 GitHub 仓库并克隆到本地
# 2. 在终端进入刚克隆的仓库根目录，执行：
make start
```

**成功后的输出**（原文照抄，全是关键入口）：

```text
OpenTelemetry Demo is running.

Go to http://localhost:8080 for the demo UI.
Go to http://localhost:8080/jaeger/ui for the Jaeger UI.
Go to http://localhost:8080/grafana/ for the Grafana UI.
Go to http://localhost:8080/loadgen/ for the Load Generator UI.
Go to http://localhost:8080/feature/ for the Feature Flag UI.
```

> [!info] 建议复习原书图表：第 77 页 - 图 4-3（The OpenTelemetry Demo front page）
> 核心结论：这是**验证安装成功与否的唯一判据**——浏览器打开 `localhost:8080` 能看到 Astronomy Shop 首页。看不到就去查 "Stay Up-to-Date" 侧栏里的链接做排障。

##### 4.5.2 Architecture and Design（架构与设计）（p77）

- **Astronomy Shop = 一个基于微服务的电商应用，由 14 个独立服务组成**（图 4-4）。
- 定位：让开发者、运维与其他终端用户能够探索一个项目的 **"生产-轻量版（production-lite）"部署**。

> [!note] Demo 与真实生产的两点差异（原文明确承认）
> 为了造出有趣的观测例子，demo 里**塞了一些你在"真实"生产应用里不一定会看到的东西**，例如**用来模拟故障的代码**。
> 1. **真实世界的应用**（即使是云原生的）在**语言与 runtime 上要比 demo 同质得多**；
> 2. 一个"真实"应用通常会比 demo **对接更多的数据层与存储引擎**。

> [!info] 建议复习原书图表：第 78 页 - 图 4-4（The OpenTelemetry Demo service [architecture]）
> 核心结论：整个架构一分为二 —— **① application concerns（业务） ② observability concerns（可观测性）**。这是理解 demo 拓扑的关键切法。

**架构的两大部分**：

| 部分 | 职责 | 包含的服务 |
|---|---|---|
| **Application concerns** | 处理**业务逻辑与功能需求** | 例：**email service**（给用户发事务性邮件）、**currency service**（负责应用内所有支持币种之间的换算） |
| **Observability concerns** | 负责应用整体可观测性的某一部分——**采集与变换遥测数据、存储与查询、或对查询做可视化** | **load generator**（负载生成器）、**OpenTelemetry Collector**、**Grafana**、**Prometheus**、**Jaeger**、**OpenSearch** |

> [!warning] 易错点：load generator 为什么算"可观测性关注点"？
> 因为它**给 demo 应用施加恒定负载，以模拟"真实世界"环境的样子** —— 它不是业务功能，却决定了你看到的数据是否真实。

**为什么服务间通信统一用 gRPC？**（demo 是用多种语言写的，但服务之间用**同一套标准框架**通信，此例为 **gRPC**，或 HTTP 上的 JSON Protobuffers）。原因有两条：

1. **很多组织**（**即使没有多语言环境**）也会**围绕单一 RPC 框架（如 gRPC）标准化**；
2. **OTel 原生支持 gRPC，并且开箱就包含了对其库的实用插桩** → 你**只要同时用了 OTel 和 gRPC，就能"免费"白拿一大堆遥测数据**。

##### 4.5.3 Managing Application Performance with OpenTelemetry（用 OTel 管理应用性能）（p79）

**实操第一步：故意制造故障**

在 Feature Flag UI（`http://localhost:8080/feature`）里，启用 **`cartServiceFailure`** 和 **`adServiceFailure`** 两个 flag：
操作 = 点每个右边的 **Edit** → 勾选 **Enabled** → **Save**。
**建议**：在开关前后**各让 demo 跑几分钟**，以便对比开关前后的性能表现（图 4-5）。

**实操第二步：在 Grafana 里先从 trace 派生的 metrics 看到问题**

- Grafana（`http://localhost:8080/grafana/`）里有几个预置 dashboard；其中比较有意思的是 **Spanmetrics Demo Dashboard**。
- 它提供**"APM 风格"的服务视图**：展示**所有应用服务中每条路由的延迟、错误率、吞吐**。

> [!note] 这一步非常关键（本书反复强调的弯道超车点）
> **有意思的是：这个 dashboard 不是从 metrics 生成的，而是从 trace 数据生成的 —— 用的是 OpenTelemetry Collector 的 **spanmetrics connector**。**
> 这正是第 2 章"telemetry layering / 信号可派生"的活生生证据：**原始信号只有 trace，却能同时得到" piles of metrics"式的 APM 视图。**

- 把 dashboard 过滤到 **Ad Service** 和 **Cart Service**（图 4-6），你会看到它们的**错误率略微升高**——并且**能看到那个错误率具体落在哪儿**。
- **图 4-6 右下角的图**揭示：错误率升高的那个 span 名字叫 **`oteldemo.AdService/GetAds`** → 这是一个有用的调查起点。

**实操第三步：拿"错误的存在 + 错误的位置"直接去搜 trace**

- 传统做法：多数人会伸手去翻日志。**但因为有 OTel 提供的高上下文 trace，你可以用手头仅有的两块数据（错误的存在 + 位置）去反查匹配的 trace。**
- Grafana 操作路径：**Explore 菜单项 → 顶部下拉框从默认的 Prometheus 切到 Jaeger → 切换为 Search 查询 → 输入已知信息（图 4-7）→ 点 Run Query**。
- 结果：看到**该特定路由上所有包含错误的请求**。检查这些 trace 会发现**一小部分事务以 gRPC 错误失败**；可以拿这个信息去进一步调查，比如**与宿主机或容器上的内存/CPU 利用率做对比**。

> [!info] 建议复习原书图表：第 82 页 - 图 4-7（Exploring Jaeger trace data in Grafana）
> 核心结论：**"先去看 route 级错误率（由 trace 派生）→ 反查该 route 的错误 trace"** 这条路径，比"直接钻进日志海洋"高效得多；前提是 span 上带有语义约定命名的 **operation name**。

> [!note] 自动插桩（automatic / zero-code instrumentation）
> 本例最值得注意的一点：**得到这个结果所需的插桩是"免费"的。**
> 定义：**automatic instrumentation（或 zero-code instrumentation）= 由一个 agent 或库替你加上插桩代码，你不需要写任何东西去启用它。**
> - **Ad Service 的 Dockerfile**：在**构建阶段下载一个 agent**，把它**拷进容器**，然后**与服务一起运行** → **启动时所需插桩就被自动加进去了，开发者零工作量**。
> - **Cart Service 是类似套路**，而且更省事：在 **.NET 里，OpenTelemetry 被集成进 runtime 本身 —— 你要做的只是启用它。**

**Cart Service 的实际代码**（`/src/cartservice/src/Program.cs`，第 52 行附近）：

```csharp
builder.Services.AddOpenTelemetry() 
    .ConfigureResource(appResourceBuilder)
    .WithTracing(tracerBuilder => tracerBuilder
        .AddRedisInstrumentation(
            options => options.SetVerboseDatabaseStatements = true)
        .AddAspNetCoreInstrumentation()
        .AddGrpcClientInstrumentation() 
        .AddHttpClientInstrumentation()
        .AddOtlpExporter()) 
    .WithMetrics(meterBuilder => meterBuilder 
        .AddProcessInstrumentation()
        .AddRuntimeInstrumentation()
        .AddAspNetCoreInstrumentation());
```

原书的 4 条行注释（对号入座）：

| 位置 | 说明 |
|---|---|
| `builder.Services.AddOpenTelemetry()` | 把 OpenTelemetry 库加入 .NET 应用的**依赖注入容器** |
| `.AddGrpcClientInstrumentation()` | 启用 **gRPC 客户端**的内建插桩 |
| `.AddOtlpExporter()` | 启用 **OTLP 导出**，把数据发给一个 OpenTelemetry Collector |
| `.WithMetrics(...)` | 同时也**导出 metrics** —— **进程指标**（内存、GC 等）、**HTTP server 指标**等 |

> [!note] 结论句
> 两种情况下，**OTel 都在框架层面以极小代价提供了有价值的遥测**。
> 第 5 章会详述**其他语言**里这类自动插桩的可用性——**不是只有 .NET 和 Java！**

##### 4.5.4 Finding Needles in Haystacks（大海捞针）（p83）

- 框架插桩已经给了你很多；**但再加入自定义插桩，你能拿到的会多更多。**

> [!info] 建议复习原书图表：第 84 页 - 图 4-8（Two trace waterfalls of the same transaction）
> 图上半 = **只有 client spans**；图下半 = **包含 client + server + custom spans**。
> 核心结论：**同一次事务，加不加自定义插桩，trace 瀑布图的信息密度天差地别**——这才是"能不能定位到根因"的分水岭。

**实操：一个只有自定义插桩才能发现的问题**

1. 回到 Feature Flag UI，**启用 `productCatalogFailure`** → 给 demo 引入一个新问题；
2. 几分钟后，**若干服务的错误率开始爬升**，**尤其是 frontend**（图 4-9）。

> [!warning] 本节的核心洞察（分布式故障的经典模式，必背）
> **"the thing that's failing isn't necessarily the thing that has a problem"（报错的那个东西，未必是出问题的那个东西）。**
> 如果这是真实应用，**前端团队可能会因为这个偏高的错误率被叫起来处理**。你的第一反应可能是做**前端健康检查** —— demo 里对应的是 **`httpcheck.status`** 指标。
> 但在 Grafana 里查这个指标会发现**一切正常**（图 4-10）→ **说明 Web 服务器没问题。**

**继续追查（只用 metrics + logs 会怎么做？）**：
- 若只有 metrics 和 logs，你就得**开始搜日志语句，试图把错误挑出来**。
- **但因为 span metrics 可用**，你可以**改为按 route 找错误**（图 4-11）：**只看 frontend 的 span 并且只看错误** → 就能把 frontend 发起的所有后端调用里出现的错误**加起来**。
- **有意思的结果**：**错误尖峰来自 product catalog service！** 前端可以松口气——**大概率不是你的锅。**

**最后一步：定位到具体取值**

- 如果你查看所有调用 **`oteldemo.ProductCatalogService/GetProduct`** 的 trace，你会注意到这些错误有个共同点：**它们只在 `app.product.id` attribute 取某个特定值时发生。**
- **局限（原文坦承）**：**在 Jaeger 和 Grafana 单独使用时，这个事实比较难发现** —— 你必须**把多条 trace 互相比对**（手工比对，或用 single trace 比对功能）。
  **更先进的分析工具**（开源与商业皆有）**支持对 span 做聚合分析与相关性检测**；用它们你能更容易地看到导致错误的那个特定取值，**缩短识别与修复问题的时间**。

> [!note] 自定义插桩为什么不可替代
> **自动插桩不可能知道**对你的服务重要的**领域/业务特有的逻辑和元数据**——你必须**通过扩展插桩来补上**。
> Demo 里 product catalog 用的是 **gRPC 插桩**，我们需要给它生成的 span **附上有用的 soft context**，比如**当前请求的 product ID**。

**自定义插桩代码**（`/src/productcatalogservice/main.go` 第 198-202 行）：

```go
func (p *productCatalog) GetProduct(ctx context.Context, req 
*pb.GetProductRequest) 
          (*pb.Product, error) { 
span := trace.SpanFromContext(ctx) 
span.SetAttributes(
	attribute.String("app.product.id", req.Id), 
)
```

原书三行注释：

| 代码点 | 说明 |
|---|---|
| `ctx context.Context` | **在 Go 里，OTel context 由 `Context` 承载**（呼应第 3 章 context layer） |
| `trace.SpanFromContext(ctx)` | 要**修改一个既有 span 或开启一个新 span**，你得**先从 Context 里取出当前 span** |
| `attribute.String("app.product.id", req.Id)` | **因为 OTel 是语义化的，你必须强类型化（strongly type）attribute 及其取值** |

> [!warning] 原文对 Demo 完整度的诚实声明（时效性）
> Demo 里还有更多东西本书没覆盖：**数据库请求、通过 Kafka 的异步工作、基础设施监控**。
> 截至写作时，**demo 对所有 OTel 特性的支持有点参差（spotty）**：
> - **Tracing 到处都工作良好**；
> - **Metrics 在约一半服务里可用**；
> - **Logging 目前只在少数几个服务里提供**，但作者预期到读者读到时会更普遍。

##### 4.5.5 Observability Pipelines in the Demo（Demo 里的管道设计）（p87）

- **核心策略**：只要可能，demo **倾向于把数据从进程 push 到一个 OpenTelemetry Collector 实例**。
- **过滤、批处理、创建 metric views** —— **全部在 Collector 里完成，而不是在进程内完成。**

**两条理由**：

| # | 理由 |
|---|---|
| ① | **尽快把遥测弄出你的服务是个好主意。**创建遥测**不是免费的**，有开销。**你在应用层做的处理越多，制造的开销越大。** 这在一切正常时也许没关系，但**意料之外的负载模式（比如事故发生时的那种）**会对服务的性能剖面产生**意料之外的影响**。**如果你的应用在导出（或抓取）数据之前就崩了，你就丢掉了那些洞察。** |
| ②（反方向的风险） | **也有可能产生过多遥测，压垮本地网络链路，从而在系统的另一层引发性能问题。** |

> [!warning] 没有绝对规则
> 原文明确：**"There's no absolute rule here—everyone will have different circumstances."**
> 作者给的唯一可靠建议：**务必对你的 OpenTelemetry 基础设施开启良好的 **metamonitoring**（元监控/对监控系统的监控）**。
> Demo 里包含一个 **Collector dashboard** 就是这类例子。第 8 章会更全面地讨论可观测性管道。

#### 4.6 The New Observability Model（新的可观测性模型）（p88）

- 定位句：这是本书"**end of the beginning**"——前三章铺垫结束，之后全是具体细节。

**为什么工具会做成竖井？（作者的换位思考，很有说服力）**
- 人们使用可观测性工具，更多是**出于必需（out of necessity）**，而不是别的。
- 空谈数据建模策略或"如何把系统映射到遥测信号"**通常不会对你日常工作有多大影响**。
- **这么想的话，多数工具之所以做成垂直集成就说得通了**：它们被集成，是因为**对造工具的人来说，这是成本效率最优的一组权衡**。

**以 metrics 为例说明"竖井工具为什么必须控制管道"**：
- 如果你在建一个 metrics 分析与存储工具，你大概会想在系统里创造一些**效率**，尤其是针对**频繁出现的东西**。做法：**clustering（聚类）、reaggregation（重聚合）、compaction（压实）**。
- **但要做到这些，你必须既掌控插桩、又掌控采集管道** —— 你得确信**你在给正确的数据加上正确的 attribute**。
- 由此还能长出别的效率：例如，**把 attribute 的生成挪到一个外部进程**、使用**无状态 wire format**，从而**降低生成 metrics 的进程开销**。

> [!note] OTel 为什么是"大事"（本节核心论点）
> **一旦你面对的是一个你不再掌控的数据管道，上面那一大堆优化技巧就全泡汤了（goes out the window）。**
> **这就是为什么 OpenTelemetry 在可观测性领域是件大事：它打破了这个根本模型。**
> 结果是一个**新的可观测性工具模型**，为**重大创新打开了大门**。

> [!info] 建议复习原书图表：第 90 页 - 图 4-12（The new model of observability tools）
> 核心结论（三层一句话）：**统一通用插桩（覆盖 greenfield 代码 / 遗留代码 / 既有插桩 / 业务系统数据）→ 经 OTLP 送入（至少）一个数据存储 → 上层百花齐放的分析工具。**
> **OTel 充当遥测数据的通用管道（universal conduit）**，让你**基于任意多的因素**（数据对业务的价值、你想使能的用例）去**处理和转发遥测流**。

**对未来平台的三个展望（原文明确列举）**：

| 展望 | 说明 |
|---|---|
| **Universal query APIs** | 让你**无缝地从多种数据存储里取遥测数据** |
| **Natural language query** | **不再被单一查询语言锁死**，而是能**借助 AI 工具用自然语言**轻松找到你要的东西 |
| **专而精的分析工具** | **不再局限于大型一体化平台**，而是能从**大量针对特定问题设计的分析工具**中挑选 —— 这些都得益于 OTel 的**数据可移植性** |

> [!note] 一句定调
> **OTel 不会独自解决这些问题，但它是解决方案的关键部分。**
> 在某种意义上，**它更是为"高上下文数据 + 能理解这些数据的工具"这个未来设计的**，而不是为今天的工具设计的。

**为什么 demo 的工作流以 tracing 为中心？（作者解答读者的"违和感"）**：
- 你可能已经感觉到"旧方式"与"新方式"之间的**违和（dissonance）**：尽管讲了很多 metrics 和 logs，**demo 的很多工作流是围绕 tracing 构建的**。
- **部分原因是：我们手头的工具（如 Prometheus 和 Jaeger）还不支持 OTel 提供的那种高基数、高上下文工作流。**
- 所有 OTel 组件**被设计成协同工作**，并且**可以被扩展，从而在无需重新插桩的情况下把既有遥测数据"升维"**。
- **但要真正获得最大价值，你的工具还必须支持**：**高基数数据 / 跨 hard 与 soft context 的相关性 / 统一遥测**这些概念。

**2024 年写作时的进展信号**：
- **过去几年一大批新的可观测性工具发布**，其中**许多完全依赖 OTel 做插桩**；这些工具**建立在开源列式存储之上**，非常适合 OTel 提供的那种高上下文遥测数据。
- **大组织也在采用**：**Microsoft 和 Amazon Web Services 都最近宣布了对 OTel 的一等支持** ——
  - **Microsoft**：作为 **Azure Monitor** 的一部分；
  - **Amazon**：为 **EKS 应用**提供 **OTel 驱动的 APM 体验**。
- **非商业工具也在加强 OTel 支持**：**OpenSearch** 和 **ClickHouse** 用于存储 OTel 数据正变得越来越流行。

#### 4.7 Conclusion（p92）

- 理解 OTel 的**基本构建块**、并看到它们如何在一个真实应用里拼起来，是迈向实用 OTel 的**第一步**。
- 本书余下部分 → **细节**：如何成功给**应用、库、基础设施**插桩；如何**设计遥测管道**；如何**向组织落地可观测性**（基于现有用户的**案例研究**）。
- **编排承诺**：**每次深度讲解之后，都会附一个 checklist**，帮助你确保 OTel 落地成功（第 5 章末尾就是第一个）。

> [!question] 自测（第 4 章）
> 1. OTel 的三类组件分别是什么？
> 2. 为什么说"最重要的遥测来源是应用"？用 SDK 就够了吗？（侧栏怎么说？）
> 3. OTel API 的那个"杀手特性"是什么？它为什么让库可以 ship observability？
> 4. SDK 是一个什么框架？用什么方式配置？
> 5. 为什么"大系统往往也是老系统"会让遥测管道变复杂？举出三个具体后果。
> 6. OTel 明确**不包含**什么？为什么永远不会包含官方后端？
> 7. 跑 demo 的硬件要求？两条安装命令？五个 URL 分别是什么 UI？
> 8. Astronomy Shop 有多少个服务？load generator 为什么被归为"可观测性关注点"？
> 9. Spanmetrics Demo Dashboard 的数据是从哪里来的？（关键！）
> 10. `oteldemo.AdService/GetAds` 这个 span 名在排障里起了什么作用？
> 11. 三个 feature flag 名字分别对应什么故障？
> 12. product catalog 问题里，临时结论是什么？那个关键的自定义 attribute 叫什么？Go 代码怎么写的？
> 13. demo 为什么把处理尽量放到 Collector？两条理由各是什么？原文给出的折衷建议是什么？
> 14. "新可观测性模型"相对旧模型打破了什么？对未来平台的三个展望？

---

### 第 5 章 Instrumenting Applications（给应用插桩）（p93）

> [!abstract] 本章主线
> 把 OTel 装进应用有两件事：**装 SDK（处理与导出遥测的客户端）** + **装 Instrumentation（用 OTel API 写出来的、用来产生遥测的代码）**。
> SDK 的核心是一组 **Provider（TracerProvider / MeterProvider / LoggerProvider）**，每个 Provider = 一个**可插拔框架**（sampler/processor/exporter/reader/view 都是插件）。
> 本章最后给出**完整的上线检查清单（The Complete Setup Checklist）**——这是全书第一个 checklist，**强烈建议团队每次插桩都过一遍**。

> [!warning] 作者的自我定位（重要）
> 本章**不提供**详细的安装步骤或代码片段。理由：**那是文档该干的**，而且本书不想提供**到你读的时候可能已经过时**的说明。
> 本章提供的是：**整个安装流程的高层概览 + 涉及的组件说明 + 最佳实践建议**。
> **请在动手开始之前**先读这章，这样你会更清楚自己要达成什么目标、以及**该去文档里找什么**。

#### 引言：两步走 & 一个告诫（p93）

- 卷首语：Alan J. Perlis —— "**It is easier to write an incorrect program than understand a correct one.**"
- **设置 OTel 的过程是双重的（twofold）**：

| 步骤 | 是什么 |
|---|---|
| **安装 SDK** | **the OpenTelemetry client**，负责**处理并导出**遥测 |
| **安装 Instrumentation** | **用 OpenTelemetry API 写出来的、用来生成遥测的代码** |

- **即便某些语言能自动化这个过程，理解这些组件到底是什么、彼此如何关联也非常有帮助** —— 因为**安装偶尔会出问题，而你不熟悉的系统极难调试**。

> [!warning] 另一个告诫：过度插桩（overinstrumentation）
> 有可能**把一个应用插桩过度**，或者**在转移到下一个服务之前，在某一个服务上花太多时间**。
> 见后文 "How Much Is Too Much?" 一节，理解**何时该停**。
> **本章末尾的 checklist**：即使你已经会装 OTel 了，作者仍建议**把它分享给你的团队，并在每次插桩应用时使用**。

#### 5.1 Agents and Automated Setup（Agent 与自动化安装）（p94）

- **所有语言都需要装两个部分**：① 处理并导出遥测的 **SDK**；② 与你的应用所使用的**框架、数据库客户端、其他公共组件**相匹配的**全部插桩库**。要装的东西很多，**理想情况下我们希望把这活全自动化**。
- **但自动化这件事，每种语言都不同**：有的语言提供**完全不需要写代码的完整自动化**，有的语言**完全没有任何自动化**。

**各语言的自动插桩工具清单（p94-95，建议做成速查表）**：

| 语言 | 自动插桩方式 | 备注 |
|---|---|---|
| **Java** | **OpenTelemetry Java agent**，通过标准 **`-javaagent` 命令行参数**自动安装 SDK 与所有可用插桩 | 完整自动化 |
| **.NET** | **.NET instrumentation agent**，自动安装 SDK 与可用插桩包，**与 .NET 应用并排运行** | 完整自动化 |
| **Node.js** | **`@opentelemetry/auto-instrumentations-node`** 包，通过 **`node --require` flag** 自动安装 SDK 与所有可用插桩 | 完整自动化 |
| **PHP** | **PHP 8.0 及以上**，通过 **OpenTelemetry PHP extension** 自动安装 SDK 与所有可用插桩 | 完整自动化 |
| **Python** | **`opentelemetry-instrumentation`** 包，通过 **`opentelemetry-instrument` 命令**自动安装 SDK 与所有可用插桩 | 完整自动化 |
| **Ruby** | **`opentelemetry-instrumentation-all`** 包可以自动安装**所有可用插桩**，但**你仍然需要自己设置并配置 OTel SDK** | **部分**自动化 |
| **Go** | **OpenTelemetry Go Instrumentation** 包**使用 eBPF** 给流行的 Go 库插桩。未来的工作应能让它**扩展手动插桩**并**替你建立 SDK** | 正在发展 |

> [!tip] 作者的建议
> 第一次安装 OTel 时，建议**阅读上述工具的文档并学会使用它们**。

#### 5.2 Installing the SDK（安装 SDK）（p95）

- **某些语言完全没有自动化**（书里点名：**Rust 和 Erlang**）→ 你就**像装任何其他库一样**安装并设置 OTel SDK。
- **即使有自动插桩的语言，你可能也想手工设置**，以获得更多控制：
  - **自动插桩有时会带来额外开销**；
  - 你可能最终想定制自动化做不到的事情。

**怎么装 SDK？** —— **构造并配置一组 providers，然后把它们注册到 OTel API 上。**

##### 5.2.1 Registering Providers（注册 Provider）（p96）

> [!note] 核心机制（必背）
> **如果你发起一次 OTel API 调用，默认情况下：什么都不会发生。**
> 该 API 调用是一个 **no-op** —— 意思是：**调用它是安全的，但什么都没发生，也没有开销。**
> 要让某些事情真正发生，**你必须向 API 注册 providers**。

- **Provider = OTel instrumentation API 的一个实现**。它们**处理所有 API 调用**：

| Provider | 职责 |
|---|---|
| **TracerProvider** | 创建 **tracers 和 spans** |
| **MeterProvider** | 创建 **meters 和 instruments** |
| **LoggerProvider** | 创建 **loggers** |

- **注册时机**：**应尽可能早地在应用启动周期里注册 provider** —— **在注册 provider 之前所做的任何 API 调用都会是 no-op，且不会被记录。**

> [!info] 侧栏 WHY HAVE PROVIDERS?（为什么要有 provider 这么麻烦的东西？）（p97）
> **原因一：可选择地安装。** 独立的 provider 让你可以**只装你打算用的 OTel 部分**。
> 例：你已经有一套 metrics + logs 方案，**只想用 OTel 加 tracing** → **只装 OTel tracing provider 即可**，此时 metric 和 logging 的插桩**保持 no-op**，不会多出一套多余的 metrics/logging 系统。
> **原因二：松耦合。** 注册 provider 让 **API 与实现完全分离**。**API 包只含接口与常量，几乎没有依赖、非常轻量** → **使用 OTel API 的库不会被自动拖进一条庞大的依赖链**。这对**避免共享库（跑在很多应用里）的依赖冲突**很有帮助。
> **附加原因：灵活性。** 如果你想用 OTel 插桩但**不喜欢我们的实现**，你可以**自己写一个实现并注册到 API 上**，替代 SDK（见后文 Custom Providers）。

##### 5.2.2 Providers：每个 Provider 都是一个插件框架（p97）

当我们谈"SDK"时，我们在谈的是**一组 provider 实现**。**每个 provider 都是一个可通过各类插件扩展和配置的框架。**

#### 5.3 TracerProvider（p97）

- **TracerProvider 实现了 OTel tracing API**，由 **samplers、SpanProcessors、exporters** 组成。

> [!info] 建议复习原书图表：第 98 页 - 图 5-1（The TracerProvider framework）
> 核心结论：数据流为 **instrumentation → Tracer → Sampler（决定记录还是丢弃）→ SpanProcessor（OnStart / OnEnd 各拦截一次）→ Exporter**。
> **Sampler 在最前面**，这是 head sampling 只能在 SDK 里做出的原因（对比第 8 章的 tail sampling）。

##### 5.3.1 Samplers（p98）

- **Samplers 决定 span 是被记录还是被丢弃**。
- **难点预警（原文原话）**：**"choosing which sampler to use and how to configure it is one of the most confusing parts of setting up a tracing system."**

> [!warning] 术语易错点 DROPPED OR RECORDED?（p98）
> 说一个 span 被 "sampled" **可能是"sampled out"（被丢弃）也可能是"sampled in"（被记录）**，所以**一定要说具体**。

**为什么难（关键权衡）**：
- **采样 = 丢失数据**。那什么数据丢了是安全的？
  - 如果你只想度量**平均延迟** → 一个**只记录 1/1024 trace 的随机采样器**就足够了，**还能省不少钱**；
  - 但如果你想调查**边缘情况与离群值**——**极端延迟、罕见但危险的错误** → **随机采样器会丢掉太多数据，可能恰好没录到这些事件**。
- **推论（重要）**：**你选的采样器在很大程度上取决于你要把遥测送去的那个 tracing 分析工具具备哪些功能。** 如果你的采样方式**与分析工具不兼容**，你会得到**误导性的数据和无法工作的功能**。
- **作者强烈建议**：**咨询你的 tracing 产品或 OSS 产品的厂商，听取采样建议。**

> [!note] 本书的黄金建议（必背）
> **拿不准就不要采样（When in doubt, do not sample at all）。**
> **最好一开始完全不采样**，之后**针对你想降低的具体成本或开销**再加采样。
> **不要条件反射式地加采样器**，除非你已经理解**你要降低的是什么成本**、以及**你的 tracing 产品兼容哪几种采样**。
> （第 8 章 "Filtering and Sampling" 会更完整地讨论。）

##### 5.3.2 SpanProcessors（p99）

- **SpanProcessors 让你收集并修改 spans。它们在 span 生命周期里拦截两次：开始时一次，结束时一次。**
- **默认 processor 叫 **BatchProcessor**。** 它**缓冲 span 数据**并**管理 exporter 插件**。
- **最佳实践**：**一般应把 BatchProcessor 装在处理器管道的最后一个。**

**BatchProcessor 的四个配置选项（p99-100，默认值必背）**：

| 选项 | 含义 | **默认值** |
|---|---|---|
| `exporter` | span 被 push 到的 **exporter** | — |
| `maxQueueSize` | **缓冲区里最多保留多少 spans**，超出的 span **被丢弃** | **2,048** |
| `scheduledDelayMillis` | **两次连续导出之间的延迟间隔（毫秒）** | **5,000** |
| `exportTimeoutMillis` | **一次导出最多跑多久就被取消** | **30,000** |
| `maxExportBatchSize` | **一次导出中最多多少 spans**。若队列达到这个值，**即使 `scheduledDelayMillis` 还没到也会立即导出一批** | **512** |

> [!tip] 针对本地 Collector 的实用调优（必背）
> **如果遥测是导出到一个本地 Collector，建议把 `scheduledDelayMillis` 调成一个小得多的数字。**
> - 理由 1：确保**应用突然崩溃时你只会丢失极少量的遥测数据**；
> - 理由 2：**默认值 5 秒会拖慢开发并造成困惑** —— 因为每次你想测试一个改动，都得**坐在那儿等 5 秒**。

> [!note] 什么时候该写额外的 SpanProcessor？
> 随着时间推移，你可能会想写额外的 SpanProcessor 来**修改 span attribute 或把 span 集成到其他系统**。
> **但：大多数能在 SpanProcessor 里做的处理，之后在 Collector 里也能做 —— 后者更可取。**
> **最好在应用里做尽可能少的处理**，其他的交给本地 Collector 去做进一步的缓冲、处理和导出。
> 另外跑本地 Collector 还能**抓取机器指标与额外 resource**（见第 8 章），所以**这是非常常见的部署形态**。

> [!info] 侧栏 WHEN AND HOW TO USE SPANPROCESSORS（p101）
> - **在 SDK 里用 processor 时，顺序很重要**：processor **按注册顺序串成链，线性执行** → **修改遥测的 processor 应该排在批处理 processor 之前**。
> - **是否在 SDK 里处理（而不是在 Collector 里），取决于你的应用怎么部署、它是什么、你想从中拿到什么遥测。**
> - **反例（必须留在 SDK 处理的场景）**：一台**前置部署到不可信 LAN 的 IoT 设备**，**不能合理地指望那里有本地 Collector 实例**来 redact 掉 span attribute 里的 **PII（个人身份信息）** → 这种情况下**你必须在压缩并发出遥测之前，用 processor 完成这个修改**。

##### 5.3.3 Exporters（p101）

- **怎么把这些 span 弄出进程、弄进你能读的地方？用 Exporters！** 这些**插件定义了你遥测数据的格式与目的地**。
- **默认推荐使用 OTLP exporter。**

> [!note] 什么时候才不用 OTLP？（原文明确）
> **唯一不该用 OTLP 的情况**：**你没有跑 Collector，并且在把数据直接发给一个不支持 OTLP 的分析工具。**
> 这时去查该分析工具的文档，看哪个 exporter 兼容。

**OTLP 的配置选项（p101-102，默认值必背）**：

| 选项 | 说明 | **默认值** |
|---|---|---|
| `protocol` | OTLP 支持**三种传输协议**：**`gRPC` / `http/protobuf` / `http/json`**。**推荐 `http/protobuf`**，它也是默认值 | **`http/protobuf`** |
| `endpoint` | exporter 发送 spans 或 metrics 的目标 URL | **HTTP：`http://localhost:4318`；gRPC：`http://localhost:4317`** |
| `headers` | 附加到**每一次导出请求**上的额外 HTTP header | 某些分析工具可能要求携带**账号或安全 token header**才能正确路由数据 |
| `compression` | 用于打开 **GZip 压缩** | **推荐在批量较大时开启** |
| `timeout` | OTLP exporter **为每批导出等待的最长时间** | **10 秒** |
| `certificate file` / `client key file` / `client certificate file` | 需要安全连接时，用于**校验服务端的 TLS 凭据** | — |

#### 5.4 MeterProvider（p102）

- **MeterProvider 实现了 OTel metrics API**，由 **views、MetricReaders、MetricProducers、MetricExporters** 组成。

> [!info] 建议复习原书图表：第 103 页 - 图 5-2（The MeterProvider framework）
> 核心结论：与 TracerProvider 类比但不同——metrics 侧是 **Instrument → MetricProducer(可选，接第三方) → MetricReader(收集缓冲) → MetricExporter**，**View 作为旁路配置**介入(决定忽略哪些 instrument、如何聚合、上报哪些 attribute)。

##### 5.4.1 MetricReaders（p103）

- **MetricReaders 是 metrics 世界里 SpanProcessors 的对等物** —— 它们**收集并缓冲 metric 数据，直到能被导出**。
- **默认 MetricReader = PeriodicExportingMetricReader**：**收集 metric 数据，然后按批次 push 给 exporter**。**导出 OTLP 时用它。**

| 配置项 | 含义 | **默认值** |
|---|---|---|
| `exportIntervalMillis` | **两次连续导出之间的时间间隔（毫秒）** | **60,000** |
| `exportTimeoutMillis` | **一次导出最多跑多久就被取消** | **30,000** |

##### 5.4.2 MetricProducers（p104）

- 背景：**既有应用很常见地已经有了某种形式的 metric 插桩。**
- 用途：**你需要 MetricProducers 把某些类型的第三方插桩接到 OTel SDK 上**，以便**开始把既有插桩与新的 OTel 插桩混合使用**。
  - 例子：**Prometheus 插桩可能需要一个 MetricProducer。**
- **每一个 MetricProducer 都要注册到一个 MetricReader 上。**
- **行动项**：如果你有既有的 metric 插桩，**去查文档，弄清把它接到 OTel SDK 需要哪个 MetricProducer。**

##### 5.4.3 MetricExporters（p104）

- MetricExporters **把成批的 metrics 通过网络发出去**。**和 traces 一样，推荐用 OTLP exporter 发给 Collector。**

**Prometheus 用户的两种做法（p104，选择路线的经典问答）**：

| 场景 | 推荐做法 |
|---|---|
| 你是 Prometheus 用户，**且不使用 Collector** | 用 **Prometheus 的 pull-based 采集系统**（而不是 OTLP 的 push-based）→ **安装 Prometheus exporter** 即可 |
| 你**先发给 Collector** | **应用侧用 OTLP exporter**，**Collector 侧装 Prometheus exporter** —— **这是我们推荐的做法** |

##### 5.4.4 Views（p104）

- **Views 是一个非常强大的工具，用来定制 SDK 输出的 metrics。** 你可以决定：
  - **哪些 instrument 被忽略**；
  - **一个 instrument 如何聚合数据**；
  - **哪些 attribute 被上报**。
- **何时用**：**刚起步时没必要配 views，你可能永远都不需要碰它们。** 等到后来**你要精调 metrics、想降低开销**时，才可能想创建你的第一批 views。
- **不一定非要在 SDK 层做** —— **你也可以用 OpenTelemetry Collector 来创建 views。**

#### 5.5 LoggerProvider（p105）

- **LoggerProvider 实现了 OTel logging API**，由 **LogRecordProcessors 和 LogRecordExporters** 组成。

> [!info] 建议复习原书图表：第 105 页 - 图 5-3（The LoggerProvider framework）
> 核心结论：**LoggerProvider 是三者里最简单的**——只有一条 **LogRecordProcessor（默认 BatchProcessor）→ LogRecordExporter** 的链路，没有 meter 侧的 Reader/Producer/View 分支。

##### 5.5.1 LogRecordProcessors（p105）

- **LogRecordProcessors 的工作方式与 SpanProcessors 一样。默认 processor 是 batch processor**，你用它来注册你的 exporter。
- **同样的建议**：**当发往本地 Collector 时，建议调低 `scheduledDelayMillis` 配置参数。**

##### 5.5.2 LogRecordExporters（p105）

- **以多种常见格式发出日志数据**。和其他信号一样，**推荐使用 OTLP exporter。**

#### 5.6 Shutting Down Providers（关闭 Provider）（p105）

> [!warning] 极高频故障点
> **关闭应用时，在应用终止之前刷出（flush）任何残留遥测是至关重要的。**
> **Flushing = 立即导出已经缓存在 SDK 中的任何剩余遥测数据，同时阻塞关闭流程。**
> **如果你的应用在刷出 SDK 之前就终止了，你可能会丢失关键的可观测性数据。**

- **做法**：**每个 SDK provider 都提供一个 `Shutdown` 方法**；**务必把这个方法集成到你的应用关闭流程里，作为最后的几个步骤之一。**

> [!info] 侧栏 AUTOMATIC SHUTDOWN（p106）
> 如果你**通过 agent 使用自动插桩**，那么 **agent 会在进程退出时调用 shutdown**，**你什么都不用做**。

#### 5.7 Custom Providers（自定义 Provider）（p106）

- OTel 项目推荐大家用自己写的 SDK，**在大多数场景下都没问题**（在灵活性与效率之间取得了平衡）。
- **但在某些边缘用例下，SDK 架构可能不合适** —— 在**这些罕见情况**下，**创建你自己的替代实现是可能的**。
- **允许替代实现，正是 OTel API 与 SDK 分离的原因之一。**

**真实案例（很有说服力）**：

| 事实 | 说明 |
|---|---|
| **OpenTelemetry C++ SDK 是多线程的** | — |
| **Envoy**（流行的代理服务）**用 OTel API 做插桩** | — |
| **但 Envoy 要求其所有组件都是单线程的** | — |
| **结果** | **把 SDK 做成"可选地单线程"是不可行的**（那意味着一套完全不同的架构），于是**用 C++ 写了一个独立的单线程实现来配合 Envoy** |

> [!note] 结论
> **你极不可能需要自己去构建自定义实现。** 作者列出这个选项是为了**完整性**，也为了**澄清为什么 OTel 要在插桩接口与其实现之间保持严格的关注点分离**。

#### 5.8 Configuration Best Practices（配置最佳实践）（p106）

**配置 SDK 的三种方式**：

1. **In code**（构造 exporter / sampler / processor 时写在代码里）
2. **Using environment variables**（环境变量）
3. **Using a YAML config file**（YAML 配置文件）

**环境变量是最被广泛支持的方式（为什么）**：

| 论点 | 说明 |
|---|---|
| 优于硬编码 | 允许**运维在部署时设置这些值** |
| **关键原因** | **正确的 OTel 配置选项在开发、测试、生产环境之间差异极大** |

**三个环境的具体差异（p107，很有画面感的例子）**：

| 环境 | 典型配置 |
|---|---|
| **开发** | 把数据发给**本地 Collector**，验证安装是否正确 |
| **测试** | 把数据**直接**发给一个**小规模分析工具**，用来做测试加载并对性能回归告警 |
| **生产** | 把数据发给**该应用实例所部署到的那个网络专有的负载均衡器**；另外**生产环境遥测管道会产生大量数据**，所以需要能处理高吞吐的配置，可能要**调多个参数**以免压垮管道 |

> [!warning] 背压（backpressure）定义
> **发送的数据超过系统实际能处理的量，叫做 backpressure（背压），它会导致遥测被丢弃。**

**新的推荐方式：跨语言的统一 YAML 配置文件（p107）**

- 背景：最近 OTel 项目**定义了一个适用于所有语言的配置文件**。
- **这是新的推荐配置方式。**
- 相对环境变量的优势：
  - **具备环境变量的全部优点**；
  - **更容易检查和核对（much easier to check and verify）**；
  - **很容易为开发者和运维创建配置模板**；
  - **同一份配置文件格式适用于所有 OTel 实现**；
  - **必要时仍可用环境变量覆盖配置文件里的任何设置**。

> [!warning] 时效性标注
> **截至写作时，对这个新配置文件的支持程度参差不齐（mixed），但作者预期会提升。**

#### 5.9 Remote Configuration（远程配置）（p108）

- OTel 正在开发 **OpAMP（Open Agent Management Protocol）** —— **一个面向 Collector 与 SDK 的远程配置协议。**

| 要点 | 说明 |
|---|---|
| 工作方式 | **Collector 与 SDK 打开一个端口，通过它上报自己的当前状态并接收配置更新** |
| 能力 | 借助 OpAMP，**一个控制平面可以管理整个 OTel 部署，无需重启或重新部署** |
| **最有价值的应用：采样** | 某些配置选项（**如采样**）**高度依赖当前产生了什么遥测数据、以及这些数据怎么被使用**。有了 OpAMP，**一个分析工具可以动态控制这些设置**，**在遥测管道的早期就丢弃任何没在用的数据** |
| **收益** | 在大型部署中这可能带来**巨大的成本节省**，因为**你可以把采集的数据精确调到"刚好支撑分析工具所提供的那些功能"** |

> [!warning] 与前文呼应的重申
> **手工配置采样是困难的，不推荐**，除非你理解**你的分析工具兼容哪种采样**。

#### 5.10 Attaching Resources（附加资源属性）（p108）

> [!note] 一句话定位（必背）
> **Resource = 一组定义"遥测是在什么环境中被采集的"的 attribute**。
> 它们描述**服务、虚拟机、平台、区域、云厂商**——**你把生产问题关联到某个具体位置或服务所需要知道的一切**。
> **一句话对照**：**如果你的 spans / metrics / logs 告诉你【发生了什么】，那么 resources 告诉你【发生在哪里】。**

##### 5.10.1 Resource Detectors（资源探测器）（p108）

- 除了服务自身的 resource，**大多数 resource 来自应用所部署的环境**：**Kubernetes、AWS、GCP、Azure 或 Linux**。
- 这些 resource **来源位置已知，通常也有标准的获取方式**。**发现这些 resource 的插件叫做 resource detectors。**

| 行动建议 | 说明 |
|---|---|
| ① 列清单 | 装 OTel 时，**把你想要捕获的环境的每一个方面列出来**，然后**调查是否已有 resource detector 能捕获它** |
| ② 首选 Collector | **大多数 resource 可以由一个本地 Collector 发现，并在应用遥测流经 Collector 时附加上去** |
| ③ 为什么不用 SDK detector | **几乎所有 OTel SDK（无论语言）都自带 resource detectors**，但**访问某些 resource 需要 API 调用，会拖慢应用启动** → **推荐 Collector 路线** |

> [!info] 侧栏 ADVANCED RESOURCE ANNOTATION STRATEGIES（高级资源标注策略）（p110）
> 核心结论：**资源探测应该放在 Collector 管道的哪个环节，取决于你遥测流的最终目的地。**
> 例子：你可能想**把来自某个 Kubernetes 集群的高保真数据只在该集群内保留一小段时间**，而**其余部分送到持久存储** → 这种情况下**只对后者那条流施加资源探测与标注**即可，另一条不必（因为高保真遥测本来就在它被查看的那个集群里）。
> 详见第 8 章。

##### 5.10.2 Service Resources（服务资源）（p109）

> [!warning] 必背 + 高危：有一组 resource **无法从环境中获取** —— **描述你服务的那组 resource**
> **它们极其重要，必须在设置 OTel 时就定义它们。**（作者两度强调 "incredibly important" / "vitally important"）

| Resource key | 说明 | 例子 |
|---|---|---|
| **`service.name`** | **这一类服务的名字** | `frontend`、`payment-processor` |
| **`service.namespace`** | **服务名并不总是全局唯一的。服务命名空间可以帮你区分两种不同类型的 "frontend" 服务。** | — |
| **`service.instance.id`** | **描述某个具体实例的唯一 ID**，用你生成唯一 ID 的格式书写 | — |
| **`service.version`** | **版本号**，用你的版本管理格式书写 | — |

**为什么必须设（原文的杀手例子）**：**许多分析工具要求这些 resource 才能提供某些功能。**
例：你想**比较一个应用不同版本的性能并识别回归** → **如果你没记录 `service.version`，就完全没有办法做到这件事。**

#### 5.11 Installing Instrumentation（安装插桩）（p110）

- **除了 SDK，OTel 还需要 instrumentation。** **理想情况下你不应该自己动手写这些插桩。**
- 如果你的应用是用**常见库**（**HTTP 客户端、Web 框架、消息客户端、数据库客户端**）搭建的，**它们的插桩就足以让你起步**。

| 行动步 | 说明 |
|---|---|
| 用 auto-instrumentation 帮你找并安装 | — |
| 若某些库没有可用插桩 | **把你的应用用到的所有主要库列一个清单**，再与**可用插桩清单**做比对 |
| 去哪找 | **OpenTelemetry 网站的 Registry 区** + **OTel GitHub 组织下每种语言的 "contrib" 仓库** |
| 每个插桩包都自带安装说明 | — |

> [!warning] 头号故障原因
> **未能安装某个关键的插桩包，是破坏 trace 最常见的方式。**

> [!info] 侧栏 NATIVE INSTRUMENTATION（原生插桩）（p111）
> **越来越多的 OSS 库开始在库本身内部就包含 OTel 插桩。**
> 这意味着**不需要再额外安装任何插桩** —— **只要你装上 SDK，这个库的 OTel 就开箱即用！**
> 详见第 6 章。

#### 5.12 Instrumenting Application Code（给应用代码插桩）（p111）

- 你可能既想给**内部库（in-house libraries）**插桩，也想给**应用代码本身**插桩。
- **给内部库插桩 → 看第 6 章，采用同样的模式。**

> [!note] 最佳路径（作者的推荐架构）
> **这是插桩的最佳方式。理想情况下，插桩应该保留在这些共享库里**，而**你不应该不得不把插桩直接加到应用代码里**——**除了**添加那些**帮助描述它们所实现业务逻辑的 attribute**。
> **你不应该把时间花在"在每个应用里重写同一套插桩"上！**

> [!info] 侧栏 DECORATING SPANS（装饰 span）（p111）
> 开发者可能想往 span 上加**应用特有的细节**，帮助定位问题、给 span 建立索引。
> **提醒：想这么做时不需要新增 span。** 你已安装的库插桩**早就帮你创建好 span 了**。
> **正确做法：拿到当前 span，给它加上额外的 attribute 来装饰它。**
> **判据（必背）：在更少的 span 上挂更多的 attribute，通常会带来更好的可观测体验。**

#### 5.13 How Much Is Too Much?（多少算太多？）（p111）

- 常见问题：**是不是每个函数都要包一层 span？是不是每行代码都要打日志？**
- **这些问题没有清晰的标准答案。**推荐的做法是一个明确的模式：

> [!tip] 推荐策略（必背）
> **除非它是一个关键操作，否则在你需要它之前先别加。**
> **刚开始用 OTel 时，不要担心应用层的插桩。采用广度优先（breadth-first），而不是深度优先（depth-first）。**
> - 如果你在追生产问题，**端到端 tracing 比细粒度细节更重要**；
> - **更好的做法是：先只用 OTel 自带的插桩把每个服务立起来**，然后**在你希望增加细节的特定区域逐步添加插桩**；
> - 你也可以**先聚焦在较小的、自包含的区域**，再按需扩展插桩范围。
> - **但仍要记住**：可观测性中**相当大一部分价值**在于**为你的业务逻辑做自定义插桩**——那些**自动插桩抓不到的取值**。所以不必纠结"正确的细节量"，**聚焦于你和你的团队需要什么**。
> 详见第 9 章。

#### 5.14 Layering Spans and Metrics（把 span 与 metric 分层用）（p112）

- Metrics 的用处**不只是**度量你的服务用了多少 CPU、或 GC 停顿了多久。**有效使用应用级 metrics 可以省钱，并让你能够分析长期性能趋势。**

> [!note] 实践建议
> **给 API 端点（尤其是高吞吐的那些）创建 histogram metrics 是一个好习惯。**
> **Histogram = 一种特殊的 metric 流，由 buckets（桶）以及落入这些桶的计数组成。** 可以理解为**捕获取值分布的手段**。

**OTel 支持两类 histogram（p112-113，对比必背）**：

| 类型 | 特点 |
|---|---|
| **标准/预定义 histogram**（standard, predefined histograms） | 固定桶边界 |
| **指数桶 histogram**（exponential bucket histograms） | **极其有用。**<br>① **自动根据你放入的测量值的 scale 与 range 进行调整**；<br>② **可以被相加（can be added together）** |

**指数直方图 + exemplar 的威力（原文的具象例子）**：
- 你可以跑 **100 个 API server 实例**，全都用指数直方图追踪**吞吐、错误率、延迟**，然后**把所有值相加** —— **即便它们的 scale 和 range 不同**。
- **如果再结合 Exemplar** → 你不仅能得到**关于服务性能的高度准确统计**，还能拿到**按 bucket 指向 trace 的、带上下文的链接**（即"这一桶慢请求，看这条具体 trace"）。

#### 5.15 Browser and Mobile Clients（浏览器与移动端客户端）（p113）

- 用户手边的设备——**手机、笔记本、触摸屏、汽车**——是分布式系统里的**关键组件**。
- **浏览器与移动客户端常常运行在受限环境中：内存低、网络连接差。**
- **没有客户端遥测，解决这些性能问题会很困难**；也**很难理解产品功能或 GUI 的改动会怎样影响用户体验**。

| 术语 / 状态 | 说明 |
|---|---|
| **RUM（real user monitoring，真实用户监控）** | 可观测性里对**客户端遥测**的传统叫法 |
| **截至写作时** | **RUM 正处于活跃开发中**，覆盖 **browsers、iOS、Android** |

> [!warning] 侧栏 PUBLIC GATEWAYS（面向公网的网关）（p113）
> **当你为客户端监控部署 OTel 时，请记住：OpenTelemetry Collector 不是被设计来充当公网网关的。**
> 如果你的**客户端 SDK 正在把数据发给 Collector（而不是直接发给分析工具）**，请考虑**另外起一个代理（proxy）当作公网网关**使用，并**配好适合你组织的安全机制**。

> [!info] 侧栏 SECONDARY OBSERVABILITY SIGNALS（次级可观测性信号）（p114）
> 你也许听过 **profiling、sessions、events** 这类信号。
> - 它们是**专用类型的遥测数据**，用于 **RUM** 和 **continuous profiling（从运行中的进程获取代码级遥测数据的一种方式）** 等技术。
> - **截至写作时，这些信号在 OTel 中尚未稳定，但相关工作正在进行中。**
> - **根本立场（必背）**：**OTel 对"信号实际如何被使用"是不可知（agnostic）的；它聚焦于如何以标准化的方式创建、收集和表达它们——包括把它们统一起来。**
> - **RUM 是理解分布式系统的重要一环，但你必须把它连接到后端遥测上，才能真正改变你的可观测性实践。**

#### 5.16 The Complete Setup Checklist（完整安装检查清单）（p114）

> [!abstract] 这是全书第一个 checklist，务必逐条过
> 作者的类比：**像飞行员在起飞前检查飞机一样**，有一份 checklist 去验证 OTel 安装成功会非常有帮助。

| # | 检查项 | 具体做法 / 判据 |
|---|---|---|
| 1 | **每一个重要的库都有可用插桩吗？** | **HTTP、框架、数据库客户端、消息系统都应被插桩**。**再次核对**你正在用的那些库**是否真的在可用插桩清单里** |
| 2 | **SDK 是否为 tracing / metrics / logs 注册了 provider？** | 通过**执行一个显式创建 span、metric、log 的函数**（或你正在用的那几种信号）来验证 SDK 注册正确 |
| 3 | **exporter 是否正确安装？** | **protocol、endpoint、TLS certificate 选项是否都已配置？** |
| 4 | **是否安装了正确的 propagator？** | **如果你不打算使用标准 W3C tracing headers**，请检查：**当入站 HTTP 请求携带你期望的 tracing header 时，trace 是否正确记录了 parent ID** |
| 5 | **SDK 是否在把数据发给 Collector？** | **在你的 Collector 里，给每条管道加一个 logging exporter，verbosity 设为 detailed。** 这会告诉你 SDK 是否成功把数据发到 Collector |
| 6 | **Collector 是否在把数据发给分析工具？** | **如果你已证明 SDK → Collector 是通的，那么任何剩余的管道问题都是 Collector 与分析工具之间的配置错误** |
| 7 | **是否发出了正确的 resource？** | **列出你期望每个服务都具备的全部 resource attribute，并写进 checklist**，然后**验证这些 resource 确实出现在这些服务发出的 trace 和 log 上** |
| 8 | **所有 trace 都是完整的吗？** | 在 trace 分析工具里验证：**那条 trace 出现**，且**参与该事务的每个服务里、每个已插桩的库都有一个 span**。<br>- **若某个服务的全部 span 都缺失** → **那个服务在这一步之前的某个检查项上失败了**；<br>- **若 trace 看起来从头到尾连通且完整，却在中间某处缺一个预期的 span** → **那个特定库的插桩没有被正确设置** |
| 9 | **没有 broken trace 吗？** | 见下方专项排查 |

**Broken trace 的定义与排查树（p115-116，极其实用）**：

- **定义**：**一条 trace 成功到了后端，却表现为多条彼此独立的 trace**，就叫 broken。
  **发生原因：某个 span 被创建时没有 parent span，从而生成了一个新的 trace ID。**

| 症状 / 检查 | 下一步 |
|---|---|
| trace 在**服务之间**断了 | **在每一段 partial trace 里检查是否存在配对的 CLIENT 和 SERVER span。若其中一个缺失 → 缺了一块 HTTP 插桩** |
| CLIENT 和 SERVER span **都存在** | **检查客户端与服务端的 SDK 是否都配置了同一种传播格式（如 W3C、B3 或 XRAY）** |
| 传播格式**配置正确** | **检查 HTTP 请求，确认 tracing header 是否真的存在。**<br>- **不存在** → **客户端没能正确注入（inject）传播头**；<br>- **存在** → **服务端没能正确提取（extract）这些头** |

- **全部通过的话**：**恭喜！你的服务已经用 OTel 正确插桩，可以上生产了。**

#### 5.17 Packaging It All Up（打包复用）（p116）

- 如果你在用 OTel，你大概**有多个服务**；**大型分布式系统可能有几百个不同的服务**，**全都需要插桩**，而且**可能涉及多个负责系统不同部分的开发团队**。
- **无论你的系统多大，一旦你成功插桩了一个应用，最好把这一切打包起来**，让往其余应用添加 OTel 变得更容易。
- **同时也应该写一些内部文档**，解释**你们组织特有的所有设置和流程**（见第 9 章）。

> [!note] 为什么要理解组件关系
> **给一个应用装 OTel 可能是棘手的**，因为过程中你需要**学习并与 OTel 的每一部分打交道**。
> **理解主要组件是什么、彼此如何关联，会让你更容易验证一切是否装对，也更容易调试问题。**
> **一个很好的打包方式：把插桩直接加到库和框架里** —— 这减少了要安装的包的数量，简化了各应用里的安装步骤。（下一章讲怎么做。）

#### 5.18 Conclusion（p117）

> [!note] 全书最有商业价值的一句论证
> **给一个大型系统重新插桩所需的工作量，往往会变成一种形式的厂商锁定——因为要改掉一切实在太贵、太耗时。**
> **但 OTel 的优势在于：一旦做完了，就做完了！**
> **即使你更换分析工具或厂商，你也再也不必重走那个过程了。**
> **转向 OpenTelemetry = 转向一个能与每一个可观测性系统协作的标准。**

> [!question] 自测（第 5 章）
> 1. "装 OTel"的两件事分别是什么？SDK 和 Instrumentation 各自的定义？
> 2. 七种语言的自动插桩方式分别是什么？哪一种需要你手工配 SDK？哪一种用 eBPF？
> 3. 未注册 provider 时调用 OTel API 会怎样？这带来什么好处？
> 4. 为什么要有 provider（三条理由）？三个 provider 各创建什么？
> 5. BatchProcessor 的四个配置项及默认值？发本地 Collector 时该调哪一项、为什么？
> 6. 为什么"修改遥测的 processor 要排在批处理 processor 之前"？举出必须在 SDK 处理而非 Collector 处理的场景。
> 7. 什么情况下才不该用 OTLP exporter？OTLP 端点的默认 HTTP/gRPC 端口各是多少？timeout 默认多少？
> 8. PeriodicExportingMetricReader 的两个默认值？Prometheus 用户该在应用里装什么 exporter？
> 9. Views 能定制什么？什么时候才该碰它？
> 10. 为什么说 flush 至关重要？agent 自动插桩时怎么办？
> 11. 举出需要自定义 provider 的真实案例（Envoy / C++ SDK）。
> 12. 配置 SDK 的三种方式？为什么环境变量优于硬编码？新推荐的跨语言方式是什么、现状如何？
> 13. OpAMP 做什么？它对哪类配置最有价值、为什么？
> 14. Resources 与 Attributes 的差别？四个 service resource key 分别是什么？漏了 `service.version` 会怎样？
> 15. 破坏 trace 最常见的原因是什么？broken trace 的排查树四步？
> 16. 装饰 span 的正确做法是什么？那条"更多/更少"的判据？
> 17. "多少算太多"的推荐策略？为什么是广度优先？
> 18. 指数直方图的两个优势？配合 exemplar 能得到什么？
> 19. 客户端监控时 Collector 能不能充当公网网关？应该怎么办？

---

### 第 6 章 Instrumenting Libraries（给共享库做原生插桩）（p118）

> [!abstract] 本章主线（视角转换：这章是写给**库的维护者**看的）
> - **为什么库遥测如此重要**：大多数生产问题不是应用逻辑里的简单 bug，而是**大量并发请求争抢共享资源、彼此交互产生级联失败**；而**应用的绝大部分资源消耗发生在库代码里，不在应用代码里**。
> - **为什么必须是 native instrumentation（维护者自己写插桩）**：default-off 但装上 SDK 立即全链路生效、能用你自己的"声音"与用户沟通（文档/playbook/dashboard/alert）、把可观测性当**测试的一种形式**。
> - **为什么过去几乎没库这么做**：**composition（ observability 系统不可组合）+ tracing（需要跨库统一传播）** 两大壁垒。
> - **OTel 凭什么能解决**：**API 与实现分离（松耦合）+ 严格向后兼容（永无 v2.0）+ 默认关闭零开销**。
> - 末尾两张 checklist：**Shared Libraries Checklist**（7 条）+ **Shared Services Checklist**（+3 条）。

> [!tip] 适用对象
> 本章用 "library" 专指 **shared library（被许多应用广泛采用的库）**——多数是开源的，但不全是（书里点了两个专有例子：**Apple 的 Cocoa 与 SwiftUI 框架**）。
> 即使**仅限单个组织内部使用的库**，也能从后文建议中获益。只看最佳实践的话，直接跳到章末的 sections。

#### 引言（p118）

- 卷首语：Sir Antony Hoare —— "**The price of reliability is the pursuit of the utmost simplicity. It is a price which the very rich find most hard to pay.**"
- **互联网应用都长得很像**：它们的代码不是在真空里写的；开发者用一套**共同的工具**（网络协议、数据库、线程池、HTML）来解决某个具体问题 —— **这就是为什么我们称它们为 applications**。这些应用所依赖的工具叫做 **libraries**，本章聚焦于此。
- **作者立场**：**OpenTelemetry 就是为 library instrumentation 而设计的。**如果你是这类库的维护者，本章就是为你写的。
- **术语定义**：我们把这种做法叫做 **native instrumentation（原生插桩）**，并希望说服你：**它优于由第三方维护插桩的传统做法。**

#### 6.1 The Importance of Libraries（为什么库遥测如此重要）（p119）

> [!note] 核心论证链（本节的最重要判断）
> **记住：大多数生产问题并非源自应用逻辑中的简单 bug，而是源自大量并发的用户请求去访问共享资源时、以某些方式交互，产生预期之外的行为和级联失败 —— 而这些在开发环境中不会出现。**

| 事实 | 说明 |
|---|---|
| **资源消耗在哪里** | **在大多数应用里，绝大部分资源使用发生在库代码（library code）内部，而不是应用代码内部。**应用代码本身很少消耗大量资源；它是**指挥库代码去使用资源** |
| **那问题出在哪** | **问题在于：应用代码可能把那些库指挥得很糟糕。**举例：它可能**让应用串行地收集资源，而本来可以并行地收集**，导致**多余的延迟**（图 6-1） |
| **更糟的：一致性错误** | **多个请求同时对相同资源做读写**会造成**一致性错误**。一个要从若干独立资源读数据的请求，为了避免不一致读，可能会**试图在整个事务期间锁住每一个资源** → 但**当另一个请求以不同顺序去获取这些相同资源的锁时，就可能产生死锁** |
| **定性** | 这些诚然是**应用逻辑里的 bug**，但它们**是由这些应用试图访问的共享系统的根本性质所诱发的** —— 而且**只在生产中显现** |

> [!warning] 再叠加一层：生产问题会复合（compound）
> **随着数据库上的整体负载增加，发往该数据库的每个请求都会变慢。**
> **慢请求反过来会增加不一致读、死锁和其他 bug 的几率。**
> **死锁与不一致读级联（cascade）成更多的失败，进而扩散到整个系统。**

> [!info] 建议复习原书图表：第 120 页 - 图 6-1（Serial vs parallel database calls）
> 上半 = **串行数据库调用**；下半 = **可以用并行调用替代**。
> 核心结论：**同样的库，用错了模式（串行 vs 并行）就会带来显著延迟差异** —— 而这类"用错方式"只能靠**库级别的 trace**看出来，应用级指标看不到。

> [!note] 结论句（为什么库遥测是"第一位的"）
> 排查所有这些问题时，**关注"库的使用模式"很重要** —— 这把**库推到了可观测性的最前沿**，
> 也就是说：**高质量的库遥测是关键的（critical）。**

#### 6.2 Why Provide Native Instrumentation?（为什么要原生插桩？）（p121）

**一个自然的反问**：库遥测很重要我懂，但**为什么原生插桩重要？**
只提供**一些 hook，让用户自己写插件**去加他们想加的插桩，有什么不好？**或者更好的是，让可观测性系统用 auto-instrumentation 动态插入一切**，不行吗？

##### 6.2.1 Observability Works by Default in Native Instrumentation（p121）

- **痛点**：**可观测性系统出了名地难搭**，其中一个大原因是**你需要为每一个库安装并配置插桩插件**。
- **作者的设问（本章最动人的一句）**：
  **如果插桩早就已经在那里了呢？—— 默认关闭，但只要用户一安装能接收数据的东西，应用的每个库里的插桩就瞬间被打开？**
  **而且如果那些插桩全都使用同一套标准来描述常见操作（比如 HTTP 请求）呢？**
  → **这将戏剧性地降低可观测性的门槛（dramatically lower the barrier for observability）。**

> [!info] 侧栏 WHAT'S WRONG WITH PLUG-INS?（p122）
> 你也许想问：既然可以提供 hook 让别人写插件，为什么还需要原生插桩？
> **理由一：委托 = 依赖。** 当你把关键特性委托给插件，你就**依赖别人去编写和更新它了**。当你发布库的新版本时，**它不会带着正确的插桩一起发布**；**在插件作者注意到并更新插件之前，你的用户会有一段被降级的体验。**
> **理由二（更微妙）：插件把你的插桩限制在"你敢让用户执行任意代码的地方"。** 插件需要**hook 进你的库的运行时**，这会**增加你将来不得不长期维护的表面积**。**架构改进经常改变哪些 hook 可用，从而破坏插件兼容性。hook 越多，兼容性问题越糟。**
> **理由三：插件与 hook 增加了一层间接（indirection），可能提高开销。** 你提供的数据**必须被转换成插桩使用的格式**，这会**浪费内存**。

##### 6.2.2 Native Instrumentation Lets You Communicate with Your Users（p122）

- **拥有你自己库的遥测，会促进沟通。**作为库维护者，你**与你的用户之间有一种关系和一份责任**。遥测是维护这种关系的重要部分，而且**重要的是用你自己的声音说话**。
- **你提供的 metrics 和 traces 会成为你的用户维系系统运行所需的 dashboard、告警和救火工具的基础。**
- 你需要**在他们配置错东西、超出缓冲区最大大小、或遭遇失败时给他们预警**。**你可以用你产出的遥测就这些问题与用户沟通。**
- **两种沟通渠道**：**documentation and playbooks（文档与剧本）** 与 **dashboards and alerts（仪表盘与告警）**。

**Documentation and playbooks（p123）**：

- 当你拥有自己的可观测性，你就有一个**精确的 schema**可以用来解释你的库如何工作。
- 例：**你可以用 traces 描述你的库的结构** → 给新用户提供**有价值的反馈**，帮他们**可视化自己是怎么用这个库的**。

> [!warning] 四种"把库用错"的典型方式（原文列举，都是 trace 能看出来的）
> 1. **本可并行却串行地执行操作**；
> 2. **缓存或缓冲区的次优配置**；
> 3. **重复实例化客户端或对象，而本该在适当时复用**；
> 4. **由于 mutex 使用不当而无意地修改数据**。
> → **如果你告诉用户该看什么，tracing 能让他们很容易识别出常见的"坑（gotchas）"和反模式（antipatterns）。**

- 你还可以**编写 playbook，记录你的库发出的警告与错误，并解释每个问题如何修复**。
- **很多库提供用来调节各种参数的配置选项。但用户什么时候该改这些设置？怎么确认自己调对了？** → **遥测可以构成这些说明的基础。**

**Dashboards and alerts（p123）**：

- **你的库还会发出 metrics，而 metrics 永远应该带着某个用例去设计。**
- **任何发出 metrics 的库，都应该推荐一套"新用户在开始监控其应用时应当搭建的"默认 dashboard 集合**，其中包括**从 trace 数据派生出来的常见性能指标**。
- **如果你明确定义了你的库到底发出什么遥测，那么描述一套默认的 dashboard 与告警就很容易** —— 因为你能用上**用户在搭建它们时所需要的确切 attribute 名与值**。

> [!note] 作者的反驳（会有人说这是额外工作量）
> 听起来像是额外工作，但**它相当有价值**。
> 类比：**如果你试图给一个当初没有考虑到测试而建成的库补测试，你可能会发现它是以一种不可测试的方式被构建的。可观测性同理。**
> **在开发的同时做可观测性**，并**描述你的用户应当如何使用那份可观测性**，**会改善你的库的设计与架构。**
> **清晰的沟通，对说话者的价值和对听者的价值一样高。**

##### 6.2.3 Native Instrumentation Shows That You Care About Performance（p123）

> [!note] 核心观点（很有冲击力）
> **可观测性也可以被视为一种测试形式。事实上，它是我们在运行生产系统时唯一可用的测试形式。**
> **告警如果不是测试，那是什么？"我期望 X 在超过 Z 分钟的时间里不会超过 Y" —— 这怎么看都是个测试。**

- **但你也可以在开发期间把可观测性当作一种测试形式来使用。**
  - 一般而言：**开发者花大量时间测试逻辑错误，却极少花时间测试性能问题与资源使用。**
  - 鉴于**有多少级联生产问题源自延迟、超时、资源争用、以及负载下的意外行为**，这一点**值得重新审视**。

> [!note] 行业呼吁
> **作为一个行业，我们已经到了这样一个阶段：可观测性需要成为一等公民（first-class citizen）。**
> **和测试一样，可观测性应该是开发过程中一个重要且有信息量的组成部分，而不是事后补上的一个附加物。**
> **而如果库维护者不能掌管自己的可观测性，这就永远不可能发生。**

#### 6.3 Why Aren't Libraries Already Instrumented?（为什么库过去几乎都不插桩？）（p124）

- 现状：**你可能会惊讶地发现，目前几乎没有库发出任何遥测。** **库的插桩几乎总是由维护者以外的人写的，并且是在事后才安装上去的。**
- **两个原因：composition（可组合性）和 tracing。**

**原因一：Observability systems don't compose well（p124）**

| 论点 | 说明 |
|---|---|
| 过去的历史约束 | **过去，插桩总是绑在某个特定的可观测性系统上。选一个插桩库，同时也意味着选了一个 client 和一个数据格式。** |
| 后果 | **如果你选了一个可观测性工具，而另一个库选了另一个呢？** → **用户现在不得不运行两套完全独立的可观测性工具。** 更可能的情况是，**他们得依赖第三方 agent 或集成来在"你的选择"和"他们的工具"之间做翻译** |
| **这就是大多数库作者的现状** | **他们发出 logs（这些日志可以被翻译成 metrics），然后依赖他们的用户去填空。** |

- **甚至连"记录错误日志"这么简单的事都有问题**：
  - **你该选哪个 logging 库？** 如果你有很多用户，**没有正确答案** —— 他们有的用一个 logging 库，有的用另一个。
  - **多数语言提供了各种 logging facade 来缓解这个问题，但没有真正通用的解决方案。**
  - **即便是打到 stdout，对某些用户也会有麻烦。**

> [!info] 建议复习原书图表：第 125 页 - 图 6-2（不同应用使用不同可观测性系统时，没有正确答案）
> 核心结论：**库维护者所能做的任何选择，都不可能在所有应用中都正确** → 因此**库作者在起步阶段就卡住了**，因为**他们没资格替应用选可观测性系统**；**这个选择必须由应用维护者来做**，因为它影响整个应用。

**原因二：Tracing 才是真正的拦路虎（p126）**

| 论点 | 说明 |
|---|---|
| 对比 | **同时应对多个 logging 和 metrics 系统虽然低效烦人，但还"可能"做到。真正崩盘的地方是 tracing。** |
| **为什么** | **因为 tracing 要跨库边界传播 context —— 只有所有库都用同一个 tracing 系统，它才能工作。** |
| 现状 | **少数语言提供了可跨库互操作的 logging / metrics 接口** —— Java 里有两个例子：**Log4j 和 Micrometer**。 |
| **关键判断** | **但截至写作时，除了 OpenTelemetry（及其前身 OpenTracing）之外，没有任何可用于库插桩的可接受的 tracing 选项。** |

#### 6.4 How OpenTelemetry Is Designed to Support Libraries（p126）

- **Instrumentation 是一种 cross-cutting concern（横切关注点）** —— 即**一个最终出现在各处、被代码库的每个部分使用的子系统**。
  - 其他例子：**security 与 exception handling**。
- **通常来说，到处撒 API 调用是一种反模式。** 但**横切关注点必须与应用的每个部分交互**，所以**你必须极其小心地处理这些软件特性的接口**。

**四个设计属性：**

##### 6.4.1 OpenTelemetry Separates the Instrumentation API and the Implementation（p126）

- 前文已指出矛盾：**各个库要发出"库特有的"遥测，但终端用户要为整个应用做出"如何处理与导出所有这些遥测"的应用级选择。**
- → **两个彼此分离的关注点，由两个不同的人负责：**

| 关注点 | 负责人 |
|---|---|
| **为某个特定库编写插桩** | **库维护者（library maintainer）** |
| **为整个应用配置遥测管道** | **应用维护者（application maintainer）** |

- **这个关注点分离正好把我们带回 OTel 的架构 —— 它把插桩 API 与实现分开，正是为了这个理由。**

> [!note] 传递依赖冲突（transitive dependency conflicts）—— 为什么要分离
> 传递依赖冲突**既包括某个 API 的版本互不兼容**（后文会讲），**但不止于此**：**如果该 API 包自身依赖一大堆东西，那些依赖本身就有可能引发问题。**
> **把 API 与实现分开就解决了这个问题：**
> - **API 本身几乎没有依赖**；
> - **SDK 及其所有依赖只在 setup 时被应用开发者引用一次**；
> - → **应用开发者可以通过选择不同的插件或实现来解决任何依赖冲突。**
> **这种松耦合模式，使 OTel 得以解决"把插桩嵌入那些将被安装到众多不同所有者应用里的共享库"这一难题。**

##### 6.4.2 OTel Maintains Backward Compatibility（p127）

- **只把 API 与实现分离是不够的 —— API 还必须在所有使用它的库之间保持兼容性。**

> [!warning] 核心论断（必背，也是"永无 v2.0"的技术理由）
> **如果 API 频繁破坏兼容性（定期发布新的 major 版本），兼容性就会被打破。**
> **即使项目正确遵循 semver、并以负责任的方式发布新的 major 版本，也无济于事 ——**
> **一个新的 major 版本号会造成传递依赖冲突（transitive dependency conflict）：当一个应用依赖两个库，而这两个库又依赖第三个库的互不兼容版本时，冲突就发生了**（图 6-3）。

> [!info] 建议复习原书图表：第 128 页 - 图 6-3（依赖不同 major 版本 API 的两个库无法编译进同一个应用）
> 核心结论：**哪怕语义化版本号"合规"发布，只要出现新的 major 版本號，共享库生态就会出现无法共存的传递依赖冲突** —— 这就是 OTel 把向后兼容定为硬性要求的原因。

| OTel 的承诺 | 说明 |
|---|---|
| **所有 OTel API 都是向后兼容的** | **事实上，向后兼容是 OTel 项目的严格要求（strict requirement）** |
| **最坏假设** | **我们必须假设：插桩一旦写好，可能永远不会再被更新** |
| **版本号策略** | **因此 OTel 中稳定的 API 以 v1.0 发布，并且没有发布 v2.0 的计划** |
| **收益** | **这确保了任何既有的插桩即便在十年之后仍能继续工作** |

##### 6.4.3 OTel Keeps Instrumentation Off by Default（p128）

- **一个不用 OTel 的应用装了你的库，会发生什么？什么都不会发生。**
- **OTel API 调用永远是安全的；它们永远不会抛异常（never throw an exception）。**
- **在原生插桩里，OTel API 被直接用在库代码中，没有任何包装器或间接层。**
- **因为 OTel API 开销为零且默认关闭，库维护者可以把 OTel 插桩直接嵌入代码**，而不是放在插件里、或放在一个需要配置才能工作的 wrapper 后面。

> [!info] 建议复习原书图表：第 129 页 - 图 6-4 vs 图 6-5
> **图 6-4（Non-native instrumentation requires a lot of configuration）**：一个用了 5 个库的应用 —— **就有 5 个需要配置的地方、5 个漏配某项关键遥测的机会**。
> **图 6-5（All native instrumentation is automatically enabled as soon as the SDK is installed）**：原生插桩下，**不需要任何配置。当用户注册 SDK，它立刻开始从所有库接收遥测，用户无需任何额外步骤。**
> 核心结论：**每多一个要求用户手动开启的开关，就多一份"用户压根没发现这项插桩存在"的风险。**

#### 6.5 Shared Libraries Checklist（共享库检查清单）（p130）

> [!abstract] 七要的 checklist
> **如果你做到以下各条，你就能让你的库成为市面上最可观测、对运维最友好的库之一。**

| # | 检查项 | 具体说明 |
|---|---|---|
| 1 | **Have you enabled OpenTelemetry by default?（默认启用 OTel？）** | **把 OTel 做成一个默认"禁用"的选项是很诱人的 —— 但那会阻止你的库在用户注册了 OTel 实现时自动启用插桩。**<br>**记住：OTel API 是默认关闭的，只有当应用所有者打开它时才激活。**<br>**如果你再加一步、要求用户配置你的库才能开启 OTel，他们就更不可能用上它。** |
| 2 | **Have you avoided wrapping the API?（避免包装 API？）** | **把 OTel API 包进你自己的自定义 API 是很诱人的 —— 但 OTel API 本来就是可插拔的！**<br>**如果用户想要不同的实现，他们可以直接把它注册为 OTel provider，从而在"所有使用 OTel 的库"上启用该实现。** |
| 3 | **Have you used existing semantic conventions?（用了既有语义约定？）** | **OTel 提供了一套描述大多数常见操作的标准 schema**（HTTP 请求、数据库调用、消息队列）→ 那就是 **语义约定 Semantic Conventions**。<br>**审查语义约定，并确保你的插桩在所有适用的地方都用上它们。** |
| 4 | **Have you created new semantic conventions?（为库特有操作自建语义约定？）** | **对于你库特有的操作，用既有语义约定作为指引来编写你自己的约定，并为你的用户把这些约定文档化。**<br>**如果你的库有多种语言的多个实现，考虑把你的约定 upstream 到 OTel**，让别人也能用 |
| 5 | **Have you imported only API packages?（只 import API 包？）** | **写插桩时，有时会不小心引用到 SDK 包 —— 确保你的库只引用 API 包。** |
| 6 | **Have you pinned your library to the major version number?（锁定到 major 版本号）** | 为避免制造依赖冲突，**重要的是让你的库可以依赖 OTel API 的任意未来版本，直到下一个 major 版本为止。**<br>**例：如果你的库需要一个在 1.2.0 中加入的 API 特性，你应该要求版本范围 `v1.2.0 < v2.0.0`** |
| 7 | **Have you provided comprehensive documentation?（提供详尽文档？）** | **提供描述你的库产生哪些遥测的文档；尤其务必描述你创建的任何库特有约定。**<br>**提供 playbook，说明如何基于这些遥测正确地调节和运维你的库。** |
| 8 | **Have you tested performance and shared the results?（做性能测试并分享结果？）** | **用你的遥测来构建性能测试，并把结果提供给你的用户。** |

> [!warning] 脚注 2 的一个务实提醒（p133）
> 虽然 **OTel 并不打算发布 2.0**，但**建议你去依赖一个"新的 major 版本"仍然是不良实践**（所以清单第 6 条才要求写 `v1.2.0 < v2.0.0` 这样不含 v2 的范围）。
> 作者的吐槽很到位：**太多的软件在向后兼容上做得太差，以至于用户已经习惯于怀疑任何形式的更新 —— 但在 OTel 这里，请相信 minor 版本号的提升真的只是 minor 的提升。**

#### 6.6 Shared Services Checklist（共享服务检查清单）（p131）

- 前面讲了用户如何把共享库**组合进**自己的应用；但**另一类开源系统值得单独关注：shared services（共享服务）**。
- **定义**：**完全自包含的独立应用**，例如**数据库、代理（proxies）、消息系统**。
- **给共享服务插桩时，上述共享库的全部最佳实践依然适用**，此外再加三条：

| # | 检查项 | 具体说明 |
|---|---|---|
| 9 | **Have you used the OpenTelemetry config file?（用了 OTel 配置文件？）** | **让用户用与配置所有其他服务相同的方式，来配置你的系统产生的遥测** —— 即**暴露标准的 OTel 配置选项与环境变量**。 |
| 10 | **Are you outputting OTLP by default?（默认输出 OTLP？）** | **虽然额外提供多个 exporter 和插件没问题，但只提供 "OTLP over HTTP/Proto" 作为默认导出选项就已经足够了。**<br>**用户可以在下游用 Collector 对这个输出做拆分（split）和变换（transform）。** |
| 11 | **Have you bundled a local Collector?（打包了本地 Collector？）** | **如果你在提供虚拟机镜像或容器镜像，考虑提供一个装了本地 Collector 的版本**，用于**抓取机器指标与额外 resource**。 |

#### 6.7 Conclusion（p132）

> [!note] 一句话收束（本章的灵魂）
> **如果你不能写自己的插桩，你就很难产出遥测。**
> **如果你不能产出遥测，你就很难在乎性能。**
> **把控制权 —— 以及责任 —— 交到正确的人手中，正是 OpenTelemetry 帮助人们重新设计和反思可观测性的重要一环。**

- 作者的愿景：**希望五年后，开发者会把"运行时可观测性"看作与"测试"同等重要。**

> [!question] 自测（第 6 章）
> 1. 为什么"资源消耗主要在库代码而非应用代码"这个事实决定了库遥测的重要性？
> 2. 生产问题为什么会"复合（compound）"？画出那条因果链。
> 3. 反对插件式插桩的三条理由分别是什么？
> 4. 用 trace 能暴露的四种"库被用错"的方式？
> 5. 为什么"告警就是一种测试"？作者的行业呼吁是什么？
> 6. 过去库不插桩的两大壁垒是什么？为什么 tracing 才是真正的拦路虎？
> 7. 什么叫 cross-cutting concern？举另外两个例子。
> 8. API 与实现分离解决了哪两类依赖问题？
> 9. 为什么"即使正确遵循 semver 也没用"？OTel 的版本承诺是什么、依据是什么假设？
> 10. 图 6-4 与图 6-5 的对比说明了什么？
> 11. Shared Libraries Checklist 有哪 8 条？（尤其第 1、5、6 条）
> 12. Shared Services 额外加的 3 条是什么？默认导出该给什么？

---

### 第 7 章 Observing Infrastructure（观测基础设施）（p133）

> [!abstract] 本章主线
> 一个铁的事实：**software has to run on hardware**。变化的是**我们如何与硬件打交道**——从裸 syscall 转向越来越复杂的 API 与抽象。
> 本章给出一条**决策标准（两问）**，用来判断某个基础设施信号到底该不该并入你的可观测性框架：
> **① 能否在特定基础设施信号与应用信号之间建立 context（hard 或 soft）？② 通过可观测性理解这些系统，能否帮你达成特定业务/技术目标？**
> 两个都答"否" → 就**不要**并进去（**但那不等于不需要监控它！**）。
> 后半按四类场景展开：**云厂商 / Kubernetes / Serverless / 异步工作流（队列）**。

#### 引言（p133）

- 卷首语：Ellen Ullman —— "**We build our computer systems the way we build our cities: over time, without a plan, on top of ruins.**"
- **基础设施不限于物理硬件**。**星球级（planet-scale）云计算平台为从密钥管理到缓存到短信网关的一切都提供托管服务**；**新的 AI/ML 驱动的服务似乎每周都在冒出来**；新的编排与部署方法承诺在"代码跑在哪里、怎么跑"上更快更灵活。
- **基础设施是任何软件系统的关键部分，理解你的基础设施资源是可观测性的关键部分。**

#### 7.1 What Is Infrastructure Observability?（什么才是"基础设施可观测性"）（p134）

- 几乎每个开发者或运维都做过某种基础设施**监控**：看 CPU 利用率、内存使用、剩余磁盘空间，甚至远程主机的 uptime。
- **那么把"基础设施可观测性"与一般的监控任务区分开的是什么？答案是：Context。**
  - 虽然**知道某个 Kubernetes 节点用了多少内存**是有用的，**但这个统计量几乎不能告诉你系统的哪些部分在影响它**。

**两个概念的定义（p135）**：

| 概念 | 定义 | 例子 |
|---|---|---|
| **Infrastructure providers（基础设施提供者）** | 基础设施**真正的"来源"** | 数据中心或云厂商：**AWS、GCP、Microsoft Azure** |
| **Infrastructure platforms（基础设施平台）** | 建立在 provider 之上的**更高层抽象**，提供某种**托管服务**，在规模、复杂度与用途上各不相同 | **Kubernetes**（容器编排）；**FaaS**：AWS Lambda、Google App Engine、Azure Cloud Functions；**平台也不一定局限于代码或容器运行时** —— **CI/CD 平台（如 Jenkins）也是一种基础设施平台** |

**为什么难（p134）**：**把基础设施可观测性整合进你的整体可观测性画像是有挑战的**，因为**基础设施资源往往是共享的** —— **许多请求可能同时使用同一个基础设施单元**，所以**搞清基础设施与服务状态之间的相关性很困难**。
**而且即便你有能力做这种关联，你拿到的数据有用吗？你的基础设施必须以一种"让你能对这些洞察采取行动"的方式来被设计。**

> [!note] 决策标准 taxonomy（p135，本章的"总纲"，必背）
> 我们可以对"什么才重要"建立一个简单的分类法，简而言之就两问：
> **① Can you establish context (either hard or soft) between specific infrastructure and application signals?**
> 　你能否在**特定的基础设施信号**与**应用信号**之间建立 context（hard 或 soft）？
> **② Does understanding these systems through observability help you achieve specific business/technical goals?**
> 　通过可观测性理解这些系统，能否帮助你**达成特定的业务/技术目标**？
>
> **如果两个问题的答案都是"否"，那你大概就不需要把这个基础设施信号纳入你的可观测性框架。**
> **这并不意味着你不需要 —— 或不想要 —— 监控那个基础设施！**
> 它只是意味着：**你要用与"可观测性"不同的工具、实践和策略来做那份监控。**

**本章路线图**：先讲**云基础设施（虚拟机、API 网关）**，再深入 **Kubernetes、serverless、事件驱动架构**的可观测性策略。

#### 7.2 Observing Cloud Providers（观测云厂商）（p136）

> [!note] 核心命题
> **云厂商提供的是一根消防水龙带（fire hose）般的遥测数据。你的职责是只取回并存储最相关的那部分。**
> 那么，**你怎么知道哪些基础设施数据是相关的？**
> **你必须回答的最重要的问题是："What telemetry data is valuable to my observability?"**

**一个 AWS EC2 实例的数据规模（原文给出的画面感）**：

| 层级 | 数据量 |
|---|---|
| **单个 EC2 实例** | **数百个可用指标，几十个维度**：健康检查、CPU 利用率、写入磁盘的字节数、进出网络流量、消耗的 CPU credits 等等 |
| **跑在其上的一个 Java 服务** | 还会暴露更多指标：**GC 统计、线程数、内存消耗**等等 |
| **两者还会产生** | **system logs、kernel logs、access logs、JVM runtime logs** 等等 |

> [!warning] 作者的自限声明
> **我们没法为每个云上的每个服务提供一份完全权威的遥测管理指南。**
> 所以改为：**看看云原生架构里哪几类服务是常见的**，然后**考察用 OTel 管理那些信号的若干方案。**

**云服务两大分类（p136-137）**：

| 分类 | 说明 | 例子 |
|---|---|---|
| **① Bare infrastructure（裸基础设施）** | 提供**计算、存储、网络**等的**按需、可扩展服务** | 按需虚拟机、blob storage、API 网关、**托管数据库** |
| **② Managed services（托管服务）** | 更高层的托管服务 | 按需 **Kubernetes 集群**、机器学习、流处理器、**serverless 平台** |

- **对比传统数据中心**：在传统数据中心里，**你得自己负责聚合 metrics 和 logs**；**云厂商通常替你完成了这一步**（如 **AWS CloudWatch**），**但你同样可以自由去采集它们** —— 可以通过 **OTel 里既有的或自定义的 receiver** 来做。

> [!info] 侧栏 PUSH VERSUS PULL（p140）
> **OTel 一般对 push 与 pull metrics 是不可知的**（push = 主机把 metrics 传给中心服务器；pull = 中心服务器从众所周知路径抓取），
> **但必须注意：OTLP 没有 pull-based metrics 的概念。如果你选择用 OTLP，那么你的 metrics 就是被 push 的。**
> 随着 OTel 采用率上升，**越来越多的厂商在创建以 OTLP 格式导出 metric 数据的原生方案**。

##### 7.2.1 Collecting Cloud Metrics and Logs（采集云指标与日志）（p137）

- 如果你在云上构建，你**几乎肯定已经在采集 metrics 和 logs 了**。**每个云厂商都提供各种服务与 agent**把系统监控数据与日志内容发到它自己的（或第三方的）监控服务上。
- **带着 OTel 找上门时你要回答的问题是：哪些信号对可观测性是有价值的？**
  - **许多（但不是全部）从既有基础设施发出的信号**对整合进你的可观测性策略是有用的。
  - **你可以把云遥测想象成一座"冰山（iceberg）"**（图 7-1）。

> [!info] 建议复习原书图表：第 138 页 - 图 7-1（The cloud telemetry iceberg）
> 核心结论：**露出水面的一小部分是真正对可观测性有价值的信号，水下绝大部分是"看起来重要但其实可以被淹没"的数据。**
> **虽然 OTel 有能力采集全部这些信号，你应该思考的是：它们如何适配你的整体监控态势（monitoring posture）。**

**典型例子：instance status（实例是否在跑）**：

| 视角 | 价值 |
|---|---|
| 孤立地看 | **"这台电脑在跑还是没在跑"看似绝对关键，但在分布式系统里，单台虚拟机的 up/down 并不能告诉你太多。**你**不会**仅靠实例可用性指标去解决问题，因为那只是**单个数据点**。**一个架构良好的分布式系统本就应该对"单个节点下线"有相当强的韧性（resilient）。** |
| 放进可观测性系统里看 | **它会变得有用**：如果你能把"某实例下线"关联到**某个经由 API 网关或负载均衡器的请求被错误路由**，你就能用它来诊断用户请求的性能不佳。如果这些指标或 trace 被**喂进 SLO**，这份数据就**成了你整体业务与可靠性工程态势中有价值的一部分**。 |

> [!note] 结论句
> **即便某个单一信号孤立看似乎没有价值，它的价值也必须放在整体可观测性策略中加以考量。**

**为此你需要采纳的三条基础原则（p139，必背）**：

| # | 原则 | 说明 |
|---|---|---|
| 1 | **用语义约定在 metric 信号与应用遥测之间建立 soft context** | **确保从"服务代码"与"基础设施"发出的元数据使用相同的 key 和 value** |
| 2 | **不必重新发明轮子：尽可能复用既有集成与格式** | **OpenTelemetry Collector 拥有庞大的插件生态**，允许你**把来自众多来源的既有遥测转换成 OTLP** |
| 3 | **对你的数据要有目的性（Be purposeful with your data）** | **你真的要想清楚：你如何采集你的 metrics 和 logs、你真正需要什么、以及你需要保留多久。**<br>🔥**真实案例**：**我们遇到过开发者花在某一云作业上的计算资源不到 10 美元，却产生了超过 150 美元的日志成本！** |

**主工具 = OpenTelemetry Collector（p139-140）**：

- 部署方式多样：**① 在 Linux / Windows 主机上装成系统服务，直接抓取 metrics**；**② 部署多个 Collector 去抓取远程 metrics 端点**。
- （安装与配置的完整讨论超出本书范围。）

> [!warning] 生产建议：用 Collector Builder
> **虽然你可以很容易地拉一个 Collector 的 Docker 容器或预构建二进制镜像，但生产部署应该依赖 **Collector Builder**（也被书里写作 Collector Builder）。**
> **这个工具允许你生成一个只包含你所需要的那些 receiver / exporter / processor 的自定义构建。**
> 另外**你可能遇到一些问题，最好的解决方式是给 Collector 加一个自定义模块 —— 用 builder 会让这件事更容易**，所以**养成这个习惯是好的**。

**关于 attribute 的策略（反直觉但重要）**：

> [!note] 宁多勿少 —— 但要在管道早期
> **在你的 metric 管道早期，attribute 方面要偏向"太多"（err on the side of "too many"）。**
> **在送去分析之前丢掉你不需要的数据，比"补上那些压根不存在的数据"要容易得多。**
> 虽然**新增一个维度可能导致基数爆炸（cardinality explosion）**，即**metric 数据库需存储的 time series 数量急剧增加**，
> **但你可以通过在管道后期对 metric 做 allow-listing（白名单）来控制它。**

**避免 laborious remapping 的建议（p141）**：
- 为避免**费力的重映射（laborious remapping）**，试着**找出少数几个你希望在既有 metrics 和 logs 之间共享的 attribute**，**把它们加到你的 trace 和应用 metric 信号上**——**而不是反过来**。
- **如果你是从零开始，考虑一开始就围绕 OTel 构建**：用 **Collector + SDK** 去捕获系统与进程遥测。

> [!info] 建议复习原书图表：第 142 页 - 图 7-2 / 图 7-3
> **图 7-2（"gateway" deployment）**：一个监控 Kubernetes 节点的 Collector "网关"部署，**Prometheus 与 FluentD 抓取 metrics 和 logs，然后发给外部的、可处理任意信号的 Collector 池**。
> **图 7-3（进阶版）**：类似，但**不是把所有遥测都发给同一个 collector pool，而是不同信号类型分别发给各自专门的 collector pool**。
> 核心结论（含一个易被忽略的细节）：**Collector 里并非所有组件都是无状态的** —— **日志处理与变换是无状态的，但 Prometheus scraper 不是**。这会直接影响你能否随意扩缩容。

##### 7.2.2 Metamonitoring（元监控 / 对 Collector 自身的监控）（p143）

> [!note] 定义与为什么重要
> **Metamonitoring = 监控你的 Collector 的性能。**这同样重要。
> **Collector 暴露若干指标**，例如：
> - **`otelcol_processor_refused_spans`**
> - **`otelcol_processor_refused_metric_points`**（由 **Memory Ballast extension** 提供）
>
> **这些指标会告诉你 limiter 是否正在导致 Collector 拒绝新数据。如果是，你就该扩容了。**
> 同理，**计算 `queue_size` 与 `queue_capacity` 两个指标的差值**，能让你知道**接收侧的 service 什么时候处于繁忙状态**。

**规划 Collector 容量的四条粗略规则（p143，必背）**：

| # | 规则 | 说明 |
|---|---|---|
| 1 | **按 host 或按 workload 做实验**，确定每类 Collector 的 **ballast**（**预先分配给堆的一块内存**）的正确大小 | **压力测试是确定上限的好办法** |
| 2 | **对于被抓取的 metrics，避免 scrape collision（下一次抓取排定开始的时间早于当前抓取完成的时间）** | — |
| 3 | **你不必立刻做完所有变换；更重的处理可以挪到管道的后续阶段** | 这能**降低 Collector 使用的内存与计算量** —— **对那些跑在 VM/host 上、与业务进程并排运行的 Collector 尤其有价值** |
| 4 | **宁可稍微过度配置（overprovision），也不要丢失遥测！** | — |

> [!warning] 时效性标注 —— ballast 可能已废弃（p143 侧栏 WAIT, WHAT BALLAST?）
> **到你读到这里时，ballast extension 可能已经被废弃了**（详见原书给出的链接 https://oreil.ly/aAhsP），**取而代之的是对 `GOMEMLIMIT` 与 `GOGC` 环境变量的调整。**
> **务必参考 OpenTelemetry 文档获取所有组件的最新指导与特性。**

##### 7.2.3 Collectors in Containers（容器中的 Collector）（p144）

- 许多 OTel 用户**把 Collector 部署在容器里**，作为 Kubernetes 或其他容器编排器的一部分。

> [!note] 容器内的经验法则（具体数值，必背）
> **在容器内部，一条好规则是：内存 limit 与 ballast 都取 2 的幂次倍数（factors of 2）。**
> **例如：把 ballast 设为容器内存的 40%，再把 limit 设为 80%。**
> 这带来两方面改进：
> - **减少 churn 从而提升性能** —— 因为内存通过"预分配给堆"的方式被清理；
> - **允许 Collector 向生产者发出信号让它们放缓遥测产出**，而**不会因内存耗尽导致 Collector 崩溃或重启**。

#### 7.3 Observing Platforms（观测平台）（p144）

- **云原生应用往往不是为虚拟机或物理硬件构建的，而是为托管平台构建的** —— 后者**在计算、内存与数据之上提供了强大而灵活的抽象**。
- OTel 提供了**一些独特的策略**来帮助从这些平台采集遥测数据，**值得你花时间熟悉它们**。

##### 7.3.1 Kubernetes Platforms（p144）

> [!note] 两类集成方式
> OTel 融入 Kubernetes 生态的方式大致有两类：
> **① 用于监控与剖析运行在 K8s 集群上的应用的工具**；
> **② 关于 Kubernetes 组件自身在做什么的遥测数据**。
> **云原生应用常常会与 Kubernetes API 交互** —— 这让**两类数据在排查性能问题、部署问题、扩缩容困难或其他生产事故时都极其有用**。
> **两种情况下都靠 OpenTelemetry Operator for Kubernetes 来管理 Collector 实例、以及运行中的 pod 里 workload 的自动插桩。**

**Kubernetes telemetry（集群侧）（p145）**：

- Kubernetes 提供**各种各样的 events、metrics 和 logs** 来辅助管理集群。**较新的版本也已开始为 Kubelet 和 API Server 等组件加入 tracing。**
- **OTel Collector 可以摄取（ingest）这些信号、处理它们并发给分析工具。**
- **按集群的规模与复杂度，你可以创建彼此独立的 Collector 部署**，分别独立处理来自**系统组件与应用组件**的 logging、metrics、traces。

**两种采集路线 — 二选一（p145）**：

| 路线 | 说明 |
|---|---|
| **Operator + Target Allocator (TA)** | Operator 内置一个叫 **Target Allocator（TA）** 的**服务发现机制**，让 collector 能**发现并抓取 Prometheus 端点**，并**把这些抓取任务均匀分摊到多个 collector** |
| **三个 receiver + kubeletstats** | **`k8sclusterreceiver`、`k8seventsreceiver`、`k8sobjectsreceiver`** 三个 receiver 用来监听集群 metrics 与 log；**`kubeletstatsreceiver`** 还能拉取 **pod 级 metrics** |

> [!warning] 作者的明确建议
> **虽然这些 receiver 与 Operator 的 TA 路线并非互斥，但你应该两者取其一。**
> **未来我们期待社区就单一的 receiver 方案达成共识，但截至写作时仍存在一些未知的缺口（unknown gaps）。**

> [!info] 侧栏 WHAT'S THE DEAL WITH KUBERNETES RECEIVERS?（p145）
> - **社区普遍认同：监控集群的最佳方式是通过 receivers。**
> - **但是**：**许多基于 Kubernetes 的应用按惯例使用 Prometheus**，且 **Prometheus 的 `kube-state-metrics` 与 `node exporter` 插件在既有安装中被广泛采用。**
> - **选路：**
>   - **需要兼顾既有应用与既有集群** → **Operator Target Allocator 是好选择**；
>   - **全新 greenfield 的 Kubernetes + OpenTelemetry 部署** → **receivers 可能更好用**。
> - **注意**：**Collecter 的 receivers 采集到的东西与 Prometheus 采集到的东西之间可能存在缺口。**
> - 本书 GitHub 仓库里提供了一个**纯基于 OTel logs 与 metrics Collector 的动手示例**。

**Kubernetes applications（应用侧）（p146）**：

- **OTel 不关心你的应用跑在哪里**，但**Kubernetes 提供了极为丰富的元数据**，**如果你在编写基于 OTel 的插桩，这些元数据极其宝贵**。
- 第 5 章的大部分建议都适用；此外**与 Operator 搭配**还能获得额外好处：
  - **Target Allocator** 允许**发现集群内需要被监控的东西**；
  - **Operator 还提供了一个用于 instrumentation 的自定义资源（custom resource）**，让你可以**把一个 OTel 自动插桩包注入（inject）到 pod 里** —— 这些包可以给既有应用代码加上 **tracing / metrics / logs** 的插桩（取决于包的功能）。

> [!warning] 自动插桩注入的限制
> **一般而言你一次只能使用一种形式的自动插桩** —— **专有的插桩 agent 会与 OTel 的插桩 agent 冲突。**

**Collector 架构的三条生产部署建议（p146-147）**：

| # | 建议 | 理由 |
|---|---|---|
| 1 | **在每个 pod 里用 sidecar Collector，作为你遥测的第一站** | ① **把遥测从进程和 pod 里刷进 sidecar，可以缓解开发与部署难度**，因为**它降低了业务服务的内存压力**；② **在迁移或驱逐（eviction）期间让 pod 更干净地关闭** —— 因为**进程不必潜在地等待繁忙的遥测端点** |
| 2 | **按信号类型拆分 Collector，让它们各自独立伸缩** | **你也可以按 usage pattern 为每个应用、甚至每个服务创建 collector pool。**<br>**理由：log、trace、metric 处理各自的资源消耗剖面（resource-consumption profiles）与约束都不同** |
| 3 | **干净地把"遥测创建"与"遥测配置"的关注点分离** | 例：**把 redaction（脱敏）和 sampling 放在 Collector 上做，而不是在进程内做。**<br>**理由：把硬编码配置放进你的进程，会让你在生产里不重新部署服务就很难调整；而调 Collector 配置通常容易得多** |

##### 7.3.2 Serverless Platforms（p147）

- **Serverless 平台（如 AWS Lambda、Azure Cloud Functions）已获得显著流行，但它们引入了可观测性挑战。**
- **开发者喜欢它们的易用性与固执己见的（opinionated）结构**，但**它们按需且短暂（ephemeral）的本质意味着你需要专门的工具才能拿到准确遥测。**

**除了标准应用遥测之外，serverless 还需额外关注三件事（必背）**：

| 指标 | 问题 |
|---|---|
| **Invocation time（调用时间）** | **这个函数跑了多久？** |
| **Resource usage（资源使用）** | **这个函数用了多少内存和算力？** |
| **Cold start time（冷启动时间）** | **当它最近未被使用时，启动需要多久？** |

- **这些指标应该能从你的 serverless 厂商那里拿到**，那**应用遥测本身**怎么拿？
- **工具**：**OTel Lambda Layer** 提供了一种方便的方式来从 **AWS Lambda 调用**中捕获 trace 与 metric，**但你要知道它们会带来性能开销（performance overhead）。**

**如果你不能用 Lambda Layer，四条实操建议（p147-148）**：

1. **确保你的函数等待（wait on）遥测数据的导出完成**；
2. **务必在把控制权交还给函数调用库之前，停止记录 span 或 measurement**；
3. **尽量预计算那些不会随调用变化的字符串或复杂 attribute 值**，以便它们**可以被缓存**；
4. **为避免遥测排队等待导出，把 Collector 放在"靠近（close）"它们的地方，专门用于接收来自你的函数的遥测。**

**策略层面的取舍（p148）**：
**你观测 serverless 基础设施的策略，取决于函数在你的应用架构里扮演什么角色。**
- **你可能可以跳过直接 trace Lambda 调用**（或者**只是把 header 透传过去**），转而**通过 attribute 或 span event 把一个 Lambda 链接到调用它的服务上**，然后**用 Lambda 的服务日志去精确定位某次执行**并获取更多关于失败或性能异常的详情。
- **如果你在 Lambda 或其他 serverless 平台之上构建了一个复杂的异步工作流**，你可能会想要更多关于"请求本身结构"的详细信息 → 见下一节。

##### 7.3.3 Queues, Service Buses, and Other Async Workflows（p148）

- 许多现代应用被写成利用**基于事件与队列的平台**（如 **Apache Kafka**）。架构通常围绕**发布/订阅队列 topic 的服务**。
- **这对可观测性提出了若干有趣的挑战**：**给这类事务做 tracing，往往不如传统请求/响应架构有用** —— 因为**某个给定事务何时结束往往不清楚**。
  → **你需要就"你的可观测性目标、你想优化什么、你有能力优化什么"做出相当多的决策。**

**银行贷款的例子（p148，本章最精彩的类比）**：

- **业务视角**：事务从**客户填贷款申请**开始，到**款项发放**结束。
- **技术视角**：有一条队列 + 若干服务都在这个事务上操作；**虽然业务流相当直白，但技术流必须容纳各种排列组合与间隙（gaps），而这远非直白**（图 7-4）。

> [!info] 建议复习原书图表：第 150 页 - 图 7-4（The business flow of a bank transaction vs its technical flow）
> 上半 = **银行业务流**（直线式）；下半 = **技术流**（多服务 + 队列，错综复杂）。
> 核心结论：**当你的工作流图看起来不像一棵树、更像"树中有树（a tree of trees）"时，你多半就处在一个异步工作流里** —— 此时**"一次事务 = 一条 trace"的默认模型不再适用**。

**四问自检（p149）：你是不是在异步工作流里？** 建议**画一张类似的系统架构图**来判断：

1. **是否有许多服务操作同一条记录？**
2. **这些服务是否需要人工介入才能继续？**
3. **你的工作流是否在同一处开始和结束？**
4. **你的工作流图是否更像"树之树"而不是一棵树？**

**另一个判断角度（p149）**：问自己你想跟踪什么样的指标：
- 你想知道**一个工作流里完成了多少步骤**，或**某个步骤运行的中位时间**吗？
- 你关心**某个服务处理一条记录花了多久、那条记录被处理花了多久**吗？
→ **如果是，你需要有点创意。**

> [!note] 核心解法（p150-151，必背）
> **不要把任何高度异步的工作流想成"一条 trace"，而要把它想成"许多条 subtrace（子 trace）"**，这些子 trace 通过以下两种方式之一链接到同一个起点：
>
> | 方式 | 说明 |
> |---|---|
> | **① Custom correlation ID（自定义关联 ID）** | **一个唯一的 attribute，你要确保它出现在"一组 trace 中每一个 trace 的每一个 parent span"上**，通常**通过 baggage 传播** |
> | **② Shared trace ID propagated through span links（通过 span link 传播共享 trace ID）** | **Span links 允许你在"彼此没有显式父子关系"的 span 之间创建因果关系。**<br>**用 links 的好处：你可以算出一些有意思的东西 —— 例如"某项工作在队列上等待被服务了多久"** |
>
> **在银行贷款的例子里**：把**最初那条 trace**（事务被创建并放到队列上）**视作"主（primary）trace"**，然后**让每条 trace 的终止 span 链接到下一条 trace 的 root span**。
> 这要求：**服务要把来自消息的入站 span context 当作 link 而非 continuation（延续）**，并且**开启一条新 trace、同时链接到旧的那条**。

> [!warning] 这种建模方式的最大坑（p151）
> **由于这个关系是从"新 trace"发起的，而不是从"旧 trace"发起的，你将需要一个能反向发现这些关系的分析工具** —— 即**找出所有链接在一起的 trace，然后从末尾到开头重新拼出这段旅程**。
> **这类相关性很难为其构建通用工具 —— 这就是为什么缺乏这类工具。**不过 **span links 的这类可视化与发现的支持正在改善**（附录 B 里有可观测性前端的资源链接）。

**并非所有 subtrace 都同样有用（p151）**：

- **谨慎使用 Collector 的 filter 和 sampler 会很有帮助**，尤其当你清楚自己想问哪类问题的时候。
- **因为 Collector 允许你把 span 转换成 metric**，所以你可以**过滤掉特定的 subtrace，把它们变成 counts 或 histograms**。
- **如果你已经把这些 trace 链接起来了**，你还可以**把 parent trace ID 拉出来作为一个 attribute 放到这些 metric 上**。

**fan-out/fan-in 的具体招式（p151，很有操作性）**：
想象你有一种 **fan-out/fan-in** 的工作（例如**搜索或批处理作业**）：
1. **把所有 child span 转成一个 histogram**，按**该作业完成花了多久**分桶；
2. **然后把 child span 完全丢掉（drop them entirely）**；
3. 效果：**保留 root span（以及任何后续 child span）的同时，仍然保有关于其相关工作的准确计数与延迟。**

#### 7.4 Conclusion（p152）

> [!note] 本章唯一想让你带走的东西（原文明示）
> **当你对目标有清晰、简洁的想法之后再动手实施，基础设施可观测性对你的收益最大。**
> 严格来说，**应用与服务的可观测性相比之下相当容易**。
> **一般来说，用于应用可观测性的插桩策略，未必适用于虚拟机、托管数据库、或使用 serverless 技术的事件驱动架构。**
> **如果要说本章有一样东西你该带走，那就是：你的基础设施可观测性策略必须由你的整体可观测性目标驱动，并且要与"使用你的系统所产生的可观测性数据"的组织激励（organizational incentives）相对齐。**
> **在这种情况下"从终点开始（Starting at the end）"，能让你聚焦在重要的事情上、以及你的团队真正用得上的东西上。**

> [!question] 自测（第 7 章）
> 1. 基础设施可观测性与一般的监控，区别在哪一个关键词上？
> 2. provider 与 platform 的定义各是什么？各举三个例子。为什么 CI/CD 平台也算 platform？
> 3. 判断"某个基础设施信号要不要纳入可观测性框架"的两问是什么？两问都答"否"时该怎么做？
> 4. 单个 EC2 实例 + 一个 Java 服务会产生哪些类别的指标与日志？
> 5. 云服务被分成哪两大类？各举三个例子。
> 6. "云遥测冰山"的比喻想说明什么？请把 instance status 的例子讲清楚。
> 7. 采集云遥测的三条基础原则？那条 10 美元 vs 150 美元的例子说明了什么？
> 8. 为什么生产部署要用 Collector Builder？
> 9. attribute 策略为什么是"宁多勿少"？怎么控制基数？
> 10. OTLP 有没有 pull-based metrics 的概念？
> 11. 图 7-2 与图 7-3 的差别？Collector 里哪些组件是无状态的、哪些不是？
> 12. 元监控要看哪几个 Collector 指标？容量规划四条规则？
> 13. 容器里 ballast 与 limit 的经验比例是多少？为什么这样设置？
> 14. K8s 侧两种采集路线是什么？作者建议怎么选？
> 15. K8s 应用侧的三条 Collector 部署建议？
> 16. Serverless 需要额外关注哪三个指标？不能用 Lambda Layer 时的四条实操建议？
> 17. 异步工作流为什么不能建模成单条 trace？两种链接方案是什么？最大的分析难点是什么？
> 18. fan-out/fan-in 作业如何既保住计数与延迟、又丢掉 child span？

---

### 第 8 章 Designing Telemetry Pipelines（设计遥测管道）（p153）

> [!abstract] 本章主线
> 前几章管的是"**发出遥测的组件**"（应用/库/服务/基础设施）；本章转向"**拿到遥测之后如何管理它本身**"。
> **采集与处理遥测是一项持续的、高吞吐的作业** —— 和分布式系统里任何其他重要组件一样，**必须仔细规划**才能在**保证资源充足**的同时**最小化成本**。
>
> **两条铁律**：
> - **遥测被丢弃 = 你失去可观测性。**
> - **系统发出的遥测量与系统负载成正比** → 运维需要一份清晰的 playbook，用于在突发流量尖峰与应用行为变化时扩容管道。
>
> **章节结构**：① **五种拓扑**（No Collector → Local Collector → Collector Pools → Gateways/Specialized pools）② **管道操作**（过滤/采样/变换/缓冲/导出/安全）③ **K8s 里管 Collector** ④ **成本管理**。

> [!warning] 本章是全书写给"基础设施/平台团队"的一章
> 原文明确：**"If you plan on operating a telemetry pipeline, this chapter is for you."**

#### 引言（p153）

- 卷首语：President Dwight D. Eisenhower —— "**I have always found that plans are useless, but planning is indispensable.**"

#### 8.1 Common Topologies（常见拓扑）（p153）

- **偶尔**，一个系统会**简单到或新到不需要任何遥测管理**。但**随着系统在复杂度和规模上增长，这种情况很少能保持。**
- **随着系统在规模和流量上扩张，你可以往管道里逐步添加额外的组件来承载负载。**
- 本节以 **Collector 作为主组件**，从**最简单的设置**开始，**逐步添加更多 Collector 来承担不同角色**。

##### 8.1.1 No Collector（不用 Collector）（p154）

- **和其他任何程序一样，Collector 也消耗资源、也需要被管理。但它是可选组件 —— 如果它没提供任何价值，你就不必运行它。需要的时候你随时可以再加。**
- **如果所发出的遥测几乎不需要任何处理，那么把 SDK 直接连到后端、不经过 Collector 是合理的**（图 8-1）。

> [!info] 建议复习原书图表：第 154 页 - 图 8-1（Applications send telemetry directly to the analysis tool being used）
> 核心结论：**应用 → 分析工具 直连**。这种设置唯一缺的是**主机指标（host metrics）**：**RAM、CPU、网络、系统负载**。

> [!warning] 为什么不要靠应用采集主机指标
> **一般来说，通过应用来采集主机指标是不明智的（inadvisable）。**
> - 这样做**会消耗应用资源**；
> - **许多应用运行时很难正确地报告这些指标**。
> → **要让这个简单设置可用，请通过其他渠道上报你的主机指标**（例如**你的云厂商可能会自动采集它们**）。

- **缺少主机指标这一点，正好把我们引向第二种设置：运行一个本地 Collector。**

##### 8.1.2 Local Collector（本地 Collector）（p155）

- **在与应用同一台机器上运行一个本地 Collector 有不少好处。**
- **主机指标很难从应用运行时内部被有效采集** → **这是运行本地 Collector 最常见的原因**（图 8-2）。

> [!info] 建议复习原书图表：第 155 页 - 图 8-2（Applications send telemetry to a local Collector, which also collects host metrics）
> 核心结论：**应用只需把遥测丢给 localhost 上的 Collector（OTLP 默认地址），由 Collector 统一兼顾主机指标抓取与远端转发**。这是作者眼中**"对大多数系统来说更好的起点"**。

**除了采集 metrics，跑本地 Collector 的额外优势（p155-156）**：

| 优势 | 说明 |
|---|---|
| **① Gathering environment resources（收集环境 resource）** | **环境 resource 是描述"遥测来自哪里"所必需的 attribute**，通常可从**云厂商、Kubernetes 及其他基础设施来源**获取。<br>**虽然非常有价值，但获取它们通常需要 API 或系统调用。这个过程耗时，某些情况下 API 调用可能需要重试甚至完全失败 → 会导致应用启动延迟。**<br>**如果你把这件事委托给本地 Collector，你就能让应用立即启动（start immediately）。** |
| **② Avoiding data loss from crashes（避免崩溃丢数据）** | **遥测通常是按批导出的。这很高效，但带来一个问题：如果应用崩溃，任何尚未导出的遥测都会丢失。**<br>**往远端 receiver 导出时，你可以用更大的批次来提高传输效率 —— 但一旦应用崩溃，你就丢掉一大批遥测。**<br>**想想你在调查一次崩溃时日志有多重要 —— 这可能是个真问题！** |

> [!note] 崩溃丢数据的解法（很具体的工程建议）
> **解法：把应用上的批次大小（batch sizes）和时间窗口（time windows）设得非常小**，让数据**快速从应用疏散到（evacuated）本地 Collector**。
> **因为 Collector 在同一台宿主机上，这是一个又快又可靠的发送数据目的地。**
> **然后你再配置本地 Collector 去做更适合"发往远端"的批处理。这是一个双赢（win-win）的局面。**

**为什么把工作从 SDK 挪到 Collector（p156-157，三到四层论证）**：

| 论点 | 说明 |
|---|---|
| 能力更强 | 随着管道越来越高级，它会做更多**processing、filtering、sampling**。**一般来说，Collector 做这些操作比各个语言 SDK 更健壮、更高效。** |
| **遥测管理不是单个应用的事** | **大多数遥测管理 —— 管理你的遥测数据要去哪里、需要什么格式、要做哪些处理 —— 并不是特定于某个具体应用的。它需要在整个部署的**所有服务之间被归一化（normalized）**。** |
| **混配配置很脏** | **把遥测配置与应用配置混在一起会很糟（messy）**：<br>① **每次遥测配置变更你都得重启应用的**；<br>② **跨整个机群（fleet）协调遥测变更更难**，因为**应用配置是被委派给各个独立团队的**。 |
| **组织层面** | **在大型组织里，通常是由一个可观测性或基础设施团队来管理遥测配置选项。**但**即便组织采用 DevOps 方式、没有集中化团队，最好也把遥测当作一项独立的服务来对待 —— 而这件事围绕 Collector 来做会容易得多。** |

- **团队协作**：**团队可以一起构建共享知识库**，包括**部署策略与 Collector 管理工具**。
  - **理想情况下，你可以设计本地 Collector 的部署方式，使其变更不必重新部署同一台机器上的所有应用**；
  - **但即便 Collector 部署与应用部署绑在一起，使用一个集中式仓库也能让团队很容易地部署最新版 Collector、并带上正确的配置。**

**装了本地 Collector 之后，SDK 配置会变得非常简单且稳定（p157）**：

> [!tip] 简化后的 SDK 配置 — 一条 recipe
> **你可以使用 `OTLP over HTTP` 发往标准的本地 Collector 地址的默认配置，无需任何额外 exporter 或插件。**
> **唯一需要的自定义配置是：把 batch size 和 export timeout 调小**（如前所述）。
> 最后，你还可以**把组织的默认 SDK 设置打包成一个库，加入你们的共享知识库** → **这会把你的 OTel 安装变成一行操作，可以简单地复制粘贴进每一个应用**。这份共享包还**确保每个应用都与你最新版本的 OTel 保持同步**。

##### 8.1.3 Collector Pools（Collector 池）（p157）

- **只跑本地 Collector 对很多组织来说是一个足够好的起点。但对大规模运行的系统而言，往管道里加若干 Collector pool 会成为一个有吸引力的选项。**
- **定义**：**一个 Collector pool = 一组 Collector，每个跑在自己的机器上，用一个负载均衡器来管理和分发流量**（图 8-3）。

> [!info] 建议复习原书图表：第 158 页 - 图 8-3（Local Collectors → Collector pool）
> 核心结论：**本地 Collector 负责"快速疏散"，Collector 池负责"额外处理与缓冲"**。两者分工明确。

**跑 Collector 池的优势**：

**优势一：用负载均衡处理背压（p158）**

| 要点 | 说明 |
|---|---|
| **backpressure 定义** | **当生产者开始发送数据的速度快于消费者接收的速度时，就发生了背压** |
| **为什么会发生** | **应用不会以稳定流的方式产出遥测。**取决于它们的流量水平与设计，**应用有时会突然开始发出意料之外的高量遥测** |
| **后果** | **如果这些突发（bursts）产生遥测的速度快于分析工具的消费速度，本地 Collector 的缓冲区可能被填满，以至于不得不开始丢数据以免内存耗尽** |
| **解法** | **Collector 池让你能给遥测管道增加额外的内存。负载均衡器帮助抹平（smooth out）由流量突发造成的遥测尖峰，把数据均匀分摊到各个 Collector 上，从而最大化可用内存。** |
| **为什么简单** | **因为 OTLP 是无状态的（stateless），这种分布式内存缓冲非常易于部署、管理和伸缩。**（详见后文 Buffering and Backpressure） |

**优势二：资源管理（p159）**：

| 要点 | 说明 |
|---|---|
| 处理遥测要消耗资源 | **持有遥测需要内存，变换遥测需要 CPU 周期。当一个本地 Collector 占用了这些资源，它们就不再可用于跑在同一台机器上的应用。** |
| **本地 Collector 的两大职责（划得很清楚）** | **① 让应用快速疏散它产出的遥测；② 抓取主机指标。** |
| **推论** | **这两项任务之外的任何额外处理，都可以交给 Collector pool。因为这些 Collector 跑在各自的机器上，它们不会与应用竞争可用资源。** |

**Collector 池被负载均衡带来的两个好处（p159）**：

1. **资源消耗在各个 Collector 上相当均匀且可预测** → **你可以把为这些 Collector 申请的机器规格，精确地匹配到 Collector 被配置为消耗的资源上** → **让它们跑在只有最小 headroom 的机器上，确保没有资源浪费**。
   **这在本地 Collector 身上很难做到** —— 它必须与**各种形状和大小的应用**共享资源。
2. **随着时间推移，你可以分析池子里每个 Collector 的平均吞吐，并据此对池子规模做伸缩**，使其提供消化系统所产出的全部遥测所需的吞吐能力。

**优势三：部署与配置的独立性（p159-160）**：

- **虽然跑本地 Collector 有助于分离"遥测管道"与"应用"的关注点，但本地 Collector 必须跑在应用所在的同一宿主上，这一事实意味着它们仍然是纠缠（entangled）在一起的。**
- **Collector 池是完全独立的** → **基础设施团队可以管理它们，而不必每次想改点东西都要与各个应用团队协调部署。**

> [!info] 侧栏 OPAMP AND THE FUTURE（p160）
> **正在开发中的 **OpAMP**（Open Agent Management Protocol）用于通过控制平面管理 Collector。**
> 五大要点：
> 1. **让跨整个 Collector 机群下发配置变更与新 Collector 二进制变得容易，且独立于应用管理**；
> 2. **允许 Collector 上报负载与健康指标**；
> 3. **更好的是：你可以用"Collector 正在把信息发送去的那个分析工具"来控制 Collector 的管理** → **这让你能把 Collector 与分析工具的配置紧密耦合（tightly couple）**；**随着你在分析工具里使用数据的方式变化，Collector 管道可以自动更新以匹配**；
> 4. **这种紧耦合在管理采样时尤其重要**：**你不能脱离"遥测如何被分析"来独立做出采样决策。每一种分析形式都有一个最优采样配置，用最少的数据提供最大的价值 —— 而这个最优配置出了名地难以由人类算出来。让分析工具来控制采样，为细腻、安全、精确的采样配置铺平了道路，远超你自己能管理的水平。**
> 5. ⏳**状态：截至写作时，OpAMP 尚未生产就绪（not ready for production）。** 但作者鼓励你跟进协议进展并在可用时采用。

##### 8.1.4 Gateways and specialized workloads（网关与专用工作负载）（p161）

- **大多数情况下，即便一部分应用通过 OTLP push、另一部分应用通过 Prometheus scraping 被 pull，让一个 Collector 配置同时处理两者也是没问题的。**
- **但随着管道在规模和复杂度上继续增长，增加专门的 Collector pool 会带来优势。**这些池**可以按需要互相连接**，构成**一方面更复杂、另一方面更易于维护和观测**的管道（图 8-4）。

> [!info] 建议复习原书图表：第 162 页 - 图 8-4（一个 egress gateway + 若干 workload-specific Collector pool）
> 核心结论：**专用管道 = 前端一个统一入口（gateway），后端若干按"任务/后端/信号"切分的专池**。代价是复杂度，收益是可维护性、可观测性与成本。

**七个该考虑建专用 Collector pool 的理由（p163-165）**：

| # | 理由 | 说明 |
|---|---|---|
| 1 | **Reducing the size of the Collector binary（减小 Collector 二进制体积）** | **通常体积不是问题。但在某些环境里（如 FaaS），下载一个大二进制所需的时间和成本会变得很麻烦。**这种情况下你可能需要一个**精简构建（stripped-down build）**，只含该环境所需的最小插件集 —— 例如 **OpenTelemetry Lambda Layer** |
| 2 | **Reducing resource consumption（降低资源消耗）** | **有些情况下，两个管道任务对机器资源的使用方式差异极大。**让同一个 Collector 池同时做这两件事**可能导致资源消耗不可预测**，需要**比把两个任务分到不同机器上多得多的 headroom**。<br>尤其当**只有一部分遥测需要其中一个任务**时更该拆。<br>**每种情况下都要权衡「多加一层 network cost」vs「省下的机器配置」。显然，只有当系统大到节省可观时，这种关注点分离才值得。** |
| 3 | **Tail-based sampling（尾部采样）** | 见下方详述 |
| 4 | **Backend-specific workloads（后端专用负载）** | 例：你用 **Prometheus 存 metrics、Jaeger 存 traces** → **可以把任何 Prometheus 专用的 Collector 插件挪到一个"在 metrics 与 traces 分离之后、metrics 送到 Prometheus 之前"的 Collector 池里** → **这能防止 trace 陷入背压，或以其他方式去和一个跟它们无关的工作负载争抢资源** |
| 5 | **Reducing egress costs（降低出网成本）** | 见下方详述 |

**Tail-based sampling 为什么需要专用池（p163-164）**：

| 要点 | 说明 |
|---|---|
| 前提 | **一般而言，tail sampling 要求构成一个 trace 的所有 span 都已完成，才能做出采样决策。** |
| **硬约束** | **Collector 当前的 tail sampling 算法设计要求：给定 trace 的所有 span 必须落到同一个实例上，才能做决策。** |
| **因此必须两层** | **① 一个 gateway pool，使用带 **load balancing exporter** 的 Collector，确保 span 被送到正确的实例；② 一个独立的 pool，实际执行采样过程。** |
| 🔥**资源需求警告** | **tail sampling 的资源需求可能非常高，取决于 span 吞吐、attribute 数量与采样窗口。**<br>**该 processor 的默认值假设：30 秒时间窗口，且任何时刻内存中最多 50,000 个 span。**<br>**这听起来很多，但高冗余（verbose）的 trace 或复杂系统轻易就能远超这个量级。**<br>**作者亲历：见过生产环境里单条 trace 有数十万个 span，这类操作可能要花好几分钟才能成功或失败。** |

**Reducing egress costs（p164）**：

- **大多数云厂商对网络出网（egress）收费，高量遥测会让这笔成本变得可观。鉴于多数分析工具跑在与被监控应用不同的网络区里，大系统的高 egress 成本很常见。**
- **当长期大量出网时，我们建议使用专门的协议来压缩数据 —— 超越 OTLP 自带的 GZip 压缩。**
- **例子**：**OTel Arrow 协议**（写作时处于 **beta**）。**考虑到其中包含的节省，作者预期 OTel Arrow 一旦达到稳定，会获得大量厂商与 OSS 支持。**

> [!info] 侧栏 ISN'T OTEL ARROW BETTER?（p165）
> 你可能会问：既然 OTel Arrow 这么高效，为什么不处处用它替代 OTLP？
> **两个理由**：
> 1. **要达到高压缩率，OTel Arrow 需要持续传输大量数据**；
> 2. **OTel Arrow 是一个有状态协议（stateful protocol）**。
> → **因此它在负载均衡器、Collector pool、或只发送相对少量数据的应用面前表现不佳。**
> **它是一个专用协议，专门为"通过稳定连接出网大量数据的高吞吐网关"而设计。**

#### 8.2 Pipeline Operations（管道操作）（p165）

> [!note] 为什么需要管道层的操作
> **每个系统都需要演进，遥测也不例外。**
> **虽然通过手工调优每一处插桩来修改遥测可能是理想的解决方案，但那往往不可行。**
> **用一条 Collector 管道来对遥测数据和协议施加变更，是"在不造成停机或可观测性中断（observability blackouts）的前提下调整可观测性系统的关键一环。"**

##### 8.2.1 Filtering and Sampling（过滤与采样）（p165）

- **任何管道的第一步都应该是：移除那些你绝对不想要的东西。**
- **你可以用 filter 从管道里彻底丢弃特定的日志消息、span 或 metric instrument。在 OTel 里，filter 是以 processor 的形式实现的**，但**具体怎么用会随遥测类型与所处位置（SDK 还是 Collector）略有不同**。

> [!note] 过滤 vs 采样（核心区别，必背）
> **虽然 filtering 和 sampling 都能移除数据，但它们的工作方式不同、得到的结果也不同：**
> - **Filtering（过滤）= 根据一组规则，彻底移除特定类型的数据。**
> - **Sampling（采样）= 识别出数据的一个统计上代表性的子集，并移除其余部分。**

**典型过滤场景（p166）**：

| 场景 | 说明 |
|---|---|
| **健康检查端点** | **许多微服务架构会暴露一个健康检查端点（如 `/health` 或 `/healthz）`，由外部监控脚本或 hook 定期检查。**<br>**为健康检查发出 trace 通常没什么价值 —— 运维永远不会基于这些端点设置告警，也不关心度量它们的延迟。**<br>**在遥测管道早期过滤掉这些健康检查 trace，降噪又省钱。** |
| **量极大但值得监控的操作** | 例：**网站首页的 GET 请求。**<br>**如果请求量足够高，即便是罕见的离群事件也会常见到足以被统计采样捕获。** → **只传输这类请求的采样，可以省下很多钱而几乎不损失可观测性。** |
| **allow list（白名单）方式** | **你也可以基于 allow list 过滤**：不是写一个"移除某些 span"的 filter，而是**写一个只允许带特定名字或 attribute 的 span 通过的 filter**。 |

> [!info] 侧栏 FILTERING OUT THE NOISE（p166）
> **噪杂的健康检查是非常常见的麻烦，以至于已经有了预定义的 processor，用于基于"健康检查与合成监控常关联的 attribute"来过滤。**
> 设置范例见 **OpenTelemetry Demo Load Generator**。

**在哪里做过滤？（p166-167）**：

| 位置 | 适用性 |
|---|---|
| **Collector（推荐）** | **大多数过滤策略在 SDK 和 Collector 里都能实现。一般而言，在 Collector 里处理比在 SDK 里处理更好** —— ① **在开发者与平台工程师/SRE 之间制造了干净的关注点分离**；② **你可以不必重新部署代码就定制管道** |
| **SDK（例外）** | **但如果你在包装 SDK、或把它作为内部可观测性框架的一部分分发，那么在代码层面做"第一遍（first-pass）"过滤是有意义的：**<br>**如果那些注定不会被采集的 span 从来没被创建出来，你会消耗更少的资源并降低网络开销。** |

**三种采样策略（p167，必背对比表）**：

| 策略 | 机制 | 说明 / 本书态度 |
|---|---|---|
| **Head-based sampling** | **在 trace 开始时做采样决策** —— 典型做法是 **1/10 或 1/100** 这类因子 | ⚠️**我们不建议在 OTel 里使用 head-based sampling，因为你可能会错过重要的 trace** |
| **Tail-based sampling** | **等到一条 trace 完成之后再做采样决策** | **这种策略允许你保留 trace 的特定子集**，例如**那些包含错误的 trace**，或**对应于特定用户的 trace** |
| **Storage-based sampling** | **实现在分析工具里，而不是在遥测管道里** | **涉及几种提供不同能力的存储类型。**<br>**例：一个系统可能把 100% 的遥测存储一周**（在一个支持实时查询与"救火和发现进行中系统中断根因"所需调试工作流的系统里）；<br>**一周后，大部分遥测被删除，只保留一小部分统计样本用于历史目的。**<br>**注意：这种方法并不降低把遥测发到分析工具的成本**，但它**在功能与存储成本两方面实现了两全其美** |

> [!note] 何时做采样？
> **和过滤一样，采样也应该尽早发生在管道里，以避免把时间浪费在处理那些注定不会被导出的遥测上。**

##### 8.2.2 "Filtering is easy; sampling is dangerous"（过滤很简单，采样很危险）（p167）

> [!abstract] 本节标题就是全书关于采样的核心结论
> **怎么过滤你的遥测通常是显而易见的 —— 把你永远不打算用的数据丢掉就是了。**
> **何时以及如何采样，则是一个难得多的问题。**
> 事实上，**如何正确地对遥测进行采样，是整个可观测性领域中最令人头疼、最有害（vexing and pernicious）的问题之一！**

- **不幸的现实**：**"我应该用哪种采样技术、该怎么配置它？"这个问题没有通用答案。它高度依赖于数据的数量以及所执行的分析类型。**

**一个逐步展开的思辨（p168，本书最精彩的分析之一）**：

| 你的分析目标 | 合适的采样方式 | 为什么 |
|---|---|---|
| **只关心随时间变化的平均延迟** | **head-based sampling** | **随时间推移的平均值很容易从完全随机的 trace 采样中推导出来。**<br>**那该采百分之多少？取决于你希望平均值有多细节 —— 采样率越低，可用信息越少，曲线越平滑。** |
| **你还关心错误呢？** | **需要 tail-based sampling** | **某些错误可能常见到会被随机请求样本录下来。但总有这种可能：某个关键错误发生的频率低到会被采样完全漏掉。你漏掉多少错误，取决于你设的采样率。**<br>**当然，"漏掉任何错误"对一个可观测性系统来说似乎都是糟糕的品质！**<br>**更好的做法：等一条 trace 完成后，只在它不包含错误时才采样它 —— 这用 head-based sampling 做不到。** |
| **但 tail-based 又带来新问题** | **拓扑冲突** | **tail-based sampling 只有在"所有 span 都被送到同一个 Collector"时才能在返回完整 trace 前检查错误。**<br>**而鉴于分布式 trace 里的所有 span 来自不同服务，把它们汇集到一处会干扰负载均衡；而且它消耗更多资源，因为每条 trace 的所有 span 必须被保存在内存里直到该 trace 完成。**<br>**取决于系统形态与成本权衡，tail-based sampling 在机器资源上的花费，可能反而超过你省下的网络出网成本。** |
| **那我想在调试在线系统时能看到所有 trace 呢？** | **那就完全不能采样** | **如果你想每一次都能拿到全部 trace（这极其有用！），那么在把遥测一路发到分析工具之前，你不能做任何采样。**<br>**记住：trace 是内容丰富、组织良好的日志，它让你可以轻松找到导致某个错误或超时的全部事件。如果"采样你的日志"听起来是个坏主意，那你为什么要采样你的 trace？** |

> [!info] 侧栏 THE FUTURE OF SAMPLING IS AUTOMATION（采样的未来是自动化）（p169）
> **正确的采样太过于依赖"所用分析工具的类型"与"它当前的配置方式"，以至于人类运维几乎永远找不到最优采样配置。**
> **更好的做法是让分析工具直接控制采样。**
> - 这允许**一套细腻的采样规则随"分析工具"与"被观测系统"的变化而持续更新**；
> - 它也**确保采样永远不会被以损害可观测性的方式实施**；
> - **即将推出的 OpAMP 协议正是为了让分析工具以这种方式控制采样而设计的。**

> [!warning] 本书对采样给出的最终建议（三条，强烈记住）
> 1. **一般而言，在我们的出网与存储成本变得显著之前，我们根本不推荐采样。**
> 2. **在未先咨询你用于分析的厂商或 OSS 项目之前，绝不要实施任何形式的采样。**
> 3. **下面这些是降低可观测性成本的更简单、更安全的替代策略 —— 先用它们：**
>    - **避免过度插桩（Avoiding excessive instrumentation）**；
>    - **积极过滤掉你用不上的遥测（aggressively filtering out telemetry you have no use for）**；
>    - **采用高压缩的网关协议，如 OpenTelemetry Arrow。**

> [!info] 侧栏 DISCOVERING UNUSED TELEMETRY（如何发现"没人用的遥测"）（p170）
> 几种可通用化的技术：
> 1. **把你的遥测流与"dashboard 和查询里实际用到的东西"对账（reconcile）。**<br>**可以用脚本自动化 —— 例如分析某个 Grafana 实例里所有 dashboard 查询，再与正在采集的 metric 名与 attribute 做比对**，之后**编写过滤规则丢掉未被使用的遥测流**；
> 2. **更高级的技术**：**把遥测加到队列里，并为入站流设置 TTL（time-to-live）值，若在某段时间内未被访问就删除**；
> 3. **另一种策略**：**在 ingest 时对你的遥测做批处理和重新聚合（batch and reaggregate），以减少不同事件的数量。**<br>**例：你可以通过合并 attribute 把许多独特的 Kubernetes metric 合成一个；或者把几十行日志合成一个 metric。**
> **一般而言，这些技术需要相当可观的工具与自定义代码投入。支持它们的纯开源方案很少，许多厂商提供了解决此问题的独立或集成方案。**

##### 8.2.3 Transforming, Scrubbing, and Versioning（变换、脱敏与版本管理）（p170）

- **一旦你剔除了不想要或不需要的数据，你就需要处理剩下的东西。这就是 transformation 登场的地方 —— 即修改 attribute 或遥测信号本身。**

| 变换类型 | 具体说明 |
|---|---|
| **最常见的：修改已发出遥测上的 attribute 值** | ① **移除或模糊化（obfuscate）敏感信息**；<br>② **通过组合既有 attribute 值来创建新的合成 attribute**；<br>③ **使用 schema 变换来确保语义约定 attribute 在 OTel SDK 的各个版本之间保持一致** |
| **也可以添加新 attribute** | 例：**`k8sattributes` processor 可以向 Kubernetes API server 查询相关 attribute，然后把它们加到某个 pod 发出的遥测上 —— 即便那个 pod 里跑的服务并不知道自己跑在哪里、怎么跑的** |

> [!warning] 侧栏 ORDER OF OPERATIONS MATTER（操作顺序很重要）（p171）
> **小心把 transformation 与 tail-based sampling 一起用！**
> **某些 processor 需要那些会被采样过程剥离掉的 context 对象；而某些采样算法又可能需要那些由变换所添加或修改的 attribute。**
> **这种情况下，你的管道顺序应该是：`Filter -> Transform -> Sample -> Export`。**

**Collector 独有的两类能力（p171）**：

| 能力 | 说明 |
|---|---|
| **某些专用变换只有 Collector 能做** | 例如 **redaction processor（脱敏处理器）** |
| **在信号类型之间做变换** | **例如把 span 转换成 metric。**<br>**Connector 允许你从一个 Collector 管道接收遥测并发送给另一个管道。**你可以用 connector 来：<br>① **从既有 metric 创建新 metric**；<br>② **把一组 trace 变成一个 histogram**；<br>③ **分析日志并从中创建 metric**，等等 |

**变换的两点代价（p171，必背）**：

| # | 代价 |
|---|---|
| ① | **你做的变换越多，你消耗的资源越多。复杂或繁杂的变换确实会带来内存与 CPU 性能惩罚，可能需要你扩容 Collector 池。** |
| ② | **你做的变换越多，你的遥测变成"可据以行动（actionable）"所需的时间越长。** |

> [!tip] 一般原则
> **一般来说，最好一次就做对（do things right the first time）**，**并且用 attribute 变换仅仅去归一化那些"你无法在源头修复"的遥测。**

**但另一方面，信号变换也可以是成本控制策略里非常有效的一环（p171-172）**：

| 例子 | 收益 |
|---|---|
| **把 trace 转换成 metric** | **让你以远低于保留原始 trace 数据的成本，把这些 metric 保存很多年** |
| **把日志转换成 metric** | **一种把来自 Web 服务器或数据库等资源的"资源日志"运营化（operationalize）的高性价比方式** |

##### 8.2.4 Transforming Telemetry with OTTL（用 OTTL 做变换）（p171）

- **transform processor 负责在遥测流经 Collector 时对其进行修改。**
- **变换规则用 YAML 定义，并且针对单一 signal（specific to a single signal）。**
- 例：**你可以用 transform processor 从日志消息里移除或添加 attribute、修改消息体（message bodies）、或脱敏那些不应被保留的信息。**
- **如果你想对不同信号类型做同样的变换，你需要为每个信号分别定义那些规则。**

> [!note] OTTL 定义
> **OTTL = OpenTelemetry Transformation Language（OTel 变换语言）。**

**何时必须自己上 OTTL（p172）**：
- **AWS 提供 OTLP 格式的 CloudWatch Metric Streams，但这些 stream 并不会把 attribute 重映射到 OpenTelemetry Semantic Conventions 上** → **所以你需要用 OTTL 来做这层映射。**
- **日志在 OTel 里有多种处理方式；本例用的是 file log receiver，它在行被写入时读取这些行。随着读取，它把行交给能够解析输入数据的 module。**
- **Collector 的日志解析基于 **Stanza** —— 一个快速高效的基于 Golang 的日志处理器。**

**原书的 OTTL 配置示例（p172，原样保留）**：

```yaml
processors:
  transform:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(attributes["http.request.method"], attributes["request"])
          - delete_key(attributes, "request")
```

> [!info] 这段在做什么
> **我们正在把 nginx 访问日志里的值（`request`）复制到相应的语义 attribute（`http.request.method`）中，然后删除那个非标准的 key。**
> **但这并不是做这类变换的唯一方式** —— 在 `collector-config.yaml` 里你可以看到 **nginx receiver** 被用来**监听通过 nginx status module 暴露出来的统计数据**；**这个 receiver 会把从该端点抓来的数据转换成合适的 metric。**

##### 8.2.5 Privacy and Regional Regulations（隐私与区域法规）（p173）

- **随着互联网演进，界定"数据如何被传输与存储"的规则法规也在演进。**
- **因为遥测可能包含 PII 并跨越区域边界，这些规则直接与你的遥测管道相关。**
- **因为这些规则天然是区域性的，它们会随数据来源地与目的地不同而变化。**
- **Collector 是管理"这类法规通常强制要求的数据脱敏（scrubbing）与路由（routing）"的理想位置。**

> [!warning] 作者的谨慎立场
> **我们无法给出任何具体建议（we can't make any specific recommendations），但建议你在构建遥测管道时考虑这些规则。**

##### 8.2.6 Buffering and Backpressure（缓冲与背压）（p173）

| 要点 | 说明 |
|---|---|
| 两面性 | **遥测会产生高量网络流量。它同时又很关键 —— 你不想丢任何数据。** |
| 因此你需要 | **① 管道里有足够的资源，以便在流量临时尖峰或意外问题造成背压时，能缓冲（buffer）或把这些数据在内存里暂存（temporarily hold）**；<br>**② 当你的系统持续处于超出当前缓冲容量的流量水平时，你需要一种快速扩容可用资源的方式** |

> [!note] 最重要的定位句
> **记住，Collector 不只是做数据变换的！**
> **在许多方面，管理背压与避免数据丢失是遥测管道最重要的功能。**

##### 8.2.7 Changing Protocols（更换协议 / 导出）（p173）

- **管道的最后一个阶段是导出。你把数据放哪儿？我们不打算在这里推荐某个具体方案 —— 那取决于你组织的需求 —— 但我们会给你一些建议。**

| 方案 | 说明 |
|---|---|
| **"默认"开源可观测性栈** | **Prometheus、Jaeger、OpenSearch 和 Grafana** —— 这些工具让你**摄取、查询并可视化 metrics、traces 和 log 数据** |
| **商业工具** | **你也可以导出到几十种支持 OTel 的商业工具** |

**有趣的玩法（p174）**：

| 玩法 | 说明 |
|---|---|
| **基于遥测自身信息决定导出到哪里** | **像 routing processor 这样的 processor 允许你基于遥测 attribute 来指定目的地。**<br>**例：假设你有一个免费版和一个付费版产品，你想优先处理与付费用户相关的遥测** → **配置 routing processor 去查找对应于用户类型的 attribute，你就可以把付费流量发给能提供更好分析能力的商业工具，而把免费流量发给一个较简陋的工具。** |
| **用创意的导出方式来更好地追踪独特架构** | **例：你有一个作业，完成所需步数是可变的。如果你想知道平均步数，把这些事务的 span 路由到一个队列里，就能做出一个 histogram，显示每个"步数桶"里各有多少事务。你甚至可以录制 trace 作为每个桶的代表性样例。** |
| **测量 gaps（间隙）** | **你也可以用这个策略来测量 gap —— 即一条 trace 中相邻 span 之间的处理时间 —— 通过计算相邻 span 的结束时间与开始时间之差。这些计算结果可以在最终导出时被加到 span 上，或作为 metric 发出。** |

> [!note] 开放的好处
> **OTel 的好处在于：你可以用几行配置就改变数据的去向**，这让你**非常容易从一个自建开源方案，扩展到一个更健壮的商业产品**。

##### 8.2.8 Collector Security（Collector 安全）（p174）

- **部署与维护 Collector 应像对待任何软件一样，带着安全的眼光去做。**
- 2024 年写作时，**OTel 项目正在编写最佳实践指南，覆盖的不只是 Collector，还包括生态里的其他组件。**
- **务必查看 OTel 网站与文档获取更完整的安全指南**，这里给出一个概览。

**两条公认最佳实践（p174-175）**：

| # | 实践 | 说明 |
|---|---|---|
| 1 | **监听本地流量的 Collector 不要把 receiver 接口绑到开放 IP 上** | **例如：不要监听 `0.0.0.0:4318`，应优先用 `localhost:4318`。**<br>**这有助于防止未经授权的第三方发起拒绝服务（denial-of-service）攻击。** |
| 2 | **跨 WAN 接收流量的 Collector 实例，始终用 SSL/TLS 加密网络上传输的数据** | **你也可能希望即使对内部 receiver 也设置基于 TLS 与证书的认证与授权**，目的有二：<br>① **保证只有被授权的流量被发到你期望的 Collector**；<br>② **降低未脱敏 PII 泄露的机会** |

#### 8.3 Kubernetes（在 K8s 里管理 Collector）（p175）

- **Kubernetes 已经无处不在，值得单独关注。**本章以"如何用 OpenTelemetry Kubernetes Operator 管理 Collector"收尾。

**安装与部署类型**：

- 安装方式：**`kubectl` 或 Helm chart**。
- 支持的部署类型：

| 部署类型 | 作用 |
|---|---|
| **DaemonSet** | **在每个节点上跑一个 Collector** |
| **Sidecar** | **在每个容器里跑一个 Collector** |
| **Deployment** | **跑一个 Collector pool** |
| **StatefulSet** | **跑一个有状态的 Collector pool** |

> [!note] 选型建议（p176，必背）
> **DaemonSet 和 Sidecar 都是跑本地 Collector 的好办法。**
> **DaemonSet 可能更高效**，因为**一个节点上的所有 pod 可以共享同一个 Collector**。
> **虽然 Deployment 和 StatefulSet 都能跑 Collector pool，但几乎所有 Collector 配置都是无状态的 —— 所以 Deployment 是我们推荐的选项。**

**自动插桩注入（p176）**：
- **你也可以用 OTel Kubernetes Operator 把自动插桩注入应用并进行配置。这是快速上手 OTel 的好办法。**
- **截至写作时，OTel Kubernetes Operator 支持：Apache HTTPD、.NET、Go、Java、nginx、Node.js 和 Python；而自动插桩只能通过 `kubectl` 安装。**

#### 8.4 Managing Telemetry Costs（管理遥测成本）（p176）

- 背景：**过去几年，许多软件公司都以激光般的专注（laser-like focus）投入削减成本与提升效率。这些组织常常花大量时间审视自己的监控与可观测性项目以寻找潜在节省。**
- 本章前面已经讲了成本控制的**两个主要杠杆**（**过滤掉不需要的数据 + 对剩下的采样**），本节更整体地讨论这个话题。

> [!note] 为什么成本这么难管（核心论点）
> **衡量某一份遥测的价值是非常困难的，有时甚至不可能。**
> - 以那些已知的"无趣（uninteresting）"数据为例：**虽然某个数据点孤立看可能被认为无趣，但当它与其他数据点混合时，它可能变得有趣** —— 因为**离群值与相关性的存在会描绘出更清晰的系统行为图景**。
> - **而且你无法预测某个数据点何时会跨越那条"从无趣到有趣"的阈值。**
> - **数据在"有趣"时是有价值的，在"无趣"时是一文不值的。**

> [!warning] 唯一的通用建议
> **这并不是说你不该关心成本管理，也不是说它不值得做。而是：没有人能给你一套在所有情况下都适用的通用准则。**
> **事实上我们能给你的唯一真正通用的建议是：不要监控那些无关紧要的东西（don't monitor what doesn't matter）。如果没有人在关注某件事，那就不值得去跟踪它。**
> 作者也提醒：**你可以查看某些遥测被使用或访问的频率**（本章前面提过）；**但轻率地（blithely）相信这类分析，可能会让你在新问题冒出来时突然束手无策。**

**另一个视角：成本 vs 价值的权衡（p177）**：

- **指标型系统里一个常见顾虑：使用包含大量唯一值的自定义 metric，例如 user ID。**
- **这些"高基数（high-cardinality）"值会导致高成本 —— 这很糟 —— 但真的糟吗？**
  **如果你需要理解某个特定用户为什么体验很差，并没有多少绕开的办法：你就是需要一个这样的值来切分你的数据。**

> [!tip] 更好的成本思考方式：考虑你数据的**分辨率（resolution）**以及如何优化它
> **具体方法取决于你的分析工具的能力**，以下是几个例子：
>
> | 方法 | 说明 |
> |---|---|
> | **① 通过有效分层来去重（deduplicate）遥测信号** | **如果你已经从 histogram metric 里拿到了准确的 rate、error、duration 和 throughput 计数，你就有可能省下采集与存储"快"trace 的开销（因为它们更可能不含有用信息），转而只偏好"慢"的那些。**<br>**同理，对于日志：与其摄取数百万条独立日志行，不如在采集点就去重，并把它们转换成一个 metric 或更大的结构化日志。** |
> | **② 更进一步（尤其当你用列式存储）** | **与其把瞬时 metric（如 counter 或 gauge）作为独立事件发到数据存储，不如在记录 span 时读取这些 metric 的值，并把它们作为 attribute 加到那个 span 上。** |
>
> **归根结底：你的成本管理选择应当由"你想从可观测性实践中获得的价值"来驱动。采集你需要的那些数据，去拿到你想要的那些结果。**

#### 8.5 Conclusion（p178）

- **在一次 OTel 落地过程中，往往会有一个大的集中推进：把每个应用都迁到 OTel 插桩上。在那之后，管道的建立与管理就变成主要的持续性工作。**
- **鉴于遥测量巨大、某些信息可能敏感、以及组织更换分析工具的频率之高 —— 任何想充分利用其可观测性的组织，都需要一份清晰简洁的长期战略来管理遥测管道运维。**
- **然而，那次大规模初始落地本身也有它的挑战，克服它们需要整个组织的协调与合作。下一章聚焦于迁移到 OTel 时避免陷阱、取得成功的策略。**

> [!question] 自测（第 8 章）
> 1. 为什么"遥测被丢弃"是极其严重的事？为什么遥测量与负载成正比会给运维带来压力？
> 2. 五种拓扑分别是什么，各自解决了前一拓扑的什么痛点？
> 3. 为什么不要靠应用采集主机指标？
> 4. 本地 Collector 的两大优势（环境 resource + 防崩溃丢数据）的具体机制？批处理大小该怎么设、为什么？
> 5. 为什么本地 Collector 装上后 SDK 配置会变得极简？唯一需要调的两个参数是什么？
> 6. Collector pool 的定义？背压的定义？为什么 OTLP 无状态让分布式缓冲易于部署？
> 7. 本地 Collector 只有哪两大职责？其余处理该交给谁？为什么这一点很重要？
> 8. OpAMP 的五大要点？它为什么对采样特别重要？当前状态？
> 9. 七个建专用 Collector pool 的理由？tail sampling 的默认内存假设是多少？作者见过多大？
> 10. OTel Arrow 为什么不适合到处用？（两条理由）
> 11. 过滤与采样的定义差别？健康检查为何该被过滤？
> 12. 为什么一般推荐在 Collector 里过滤而不是在 SDK 里？例外是什么、为什么？
> 13. 三种采样策略分别是什么？本书对 head-based 的态度？storage-based 的常见做法？
> 14. 为什么不能脱离分析工具来决定采样？本书给出的三条最终建议是什么？
> 15. 发现"没人用的遥测"的三种技术？
> 16. 变换能做什么？两点代价？推荐的管道顺序是什么？
> 17. connector 能做什么？举三个例子。
> 18. 那段 OTTL YAML 具体做了什么？
> 19. Collector 安全的两条最佳实践？
> 20. K8s 四种 Collector 部署类型？推荐哪两种、为什么？
> 21. 成本管理的核心论点是什么？唯一通用建议是什么？优化分辨率的两个方法？

---

### 第 9 章 Rolling Out Observability（落地可观测性）（p179）

> [!abstract] 本章主线（全书最后一章，讲"人"而不是"技术"）
> 承接第一章那句 **telemetry + analysis = observability**：**遥测不是可观测性。它是可观测性的必要组成部分，但本身并不充分。**
> 那么除了遥测，落地可观测性还要考虑什么？本章给**三条轴（three axes）**作为决策框架，用 **5 个真实案例**（某金融服务组织的 GraphQL / 某 SaaS 初创 / eBay / Farfetch）演示每种取舍：
> **① Deep vs Wide ② Rewriting code vs Rewriting collection ③ Centralized vs Decentralized**
> 之后是**三条准绳 + 三个前沿议题**（Observability as Testing / Green Observability / AI Observability），最后 **OpenTelemetry Rollout Checklist（7 条）**。

> [!tip] 本章受众
> 作者明说：**不只是 SRE 或开发者，也不只是工程经理或总监。**
> **可观测性的真正价值在于它转变组织的能力**，在于**围绕"软件性能如何转化为业务健康"提供一种共享的语言与理解。**
> **可观测性是一种价值观**，就像信任与透明是价值观一样。

#### 引言：可观测性是一种价值观（p179）

- 卷首语：Norman Diamond —— "**Just because the standard provides a cliff in front of you, you are not necessarily required to jump off it.**"
- **可观测性是对"以某种方式构建团队、组织和软件系统"的承诺**，那些方式让你能够**解读、分析并质疑它们的结果**，从而构建**更好的团队、组织和软件系统**。
- **这项任务不属于任何一个个人或团体。它需要一种组织性的承诺，自下而上、自上而下**，关于**如何把数据作为流程、实践和决策的输入**。
- 本章给出若干组织/项目的**案例研究**，并用它们提出**可以帮助指导你的组织成功落地可观测性的路线图**。

#### 9.1 The Three Axes of Observability（可观测性的三条轴）（p180）

> [!note] 核心框架（必背三问）
> 落地过程中你要回答很多问题、做很多决策，但它们**大致都可以放到下面三条轴上**：
> | 轴 | 问题 |
> |---|---|
> | **Deep versus wide（深 vs 广）** | **是先从系统的少数部分采集极其详细的信息，还是先获取关于整体系统及其关系的大量数据？** |
> | **Rewriting code versus rewriting collection（改代码 vs 改采集）** | **你该把精力花在"给既有或新服务增加全新插桩"上，还是"把既有数据转换成新格式"上？** |
> | **Centralized versus decentralized（集中 vs 分散）** | **对你的用例而言哪个更合理：建立一个强大的中央可观测性团队，还是采取更轻的方式？** |
>
> **这些问题真的没有"错误答案"，而且答案会随时间变化。**本章的小案例会展示你朝任一极端移动时将面对的取舍。

#### 9.2 Deep Versus Wide（深 vs 广）（p180）

- **OTE… 通常 OTel 不是多数软件组织的第一个可观测性框架。他们一般已经有**大量既有的开源 metrics 库与处理器、日志聚合 agent 与处理器、以及专有 APM 工具。
- 于是迁移 OTel 时一个不可避免的问题是：**它到底要替换什么？**

> [!warning] 作者的观察（很扎心）
> **我们见过出于好意的平台团队或工程负责人引进激动人心的新技术，却在事态艰难时落空。**
> **宏观经济条件的变化已导致许多可观测性项目被取消或缩减范围，或在讨论预算时难以阐明其价值。**
> **这种压力往往可以直接追溯到：团队没能以一种"对本组织说得通"的方式回答 deep vs wide 这个问题。**

**决策方法（p181）**：

| 前提 | 建议 |
|---|---|
| **假设你不是从零构建全新科技栈** | 弄清楚你需要"深"还是"广"的最好办法：**先看你要解决的最大问题是什么** |
| **然后问** | **从你在组织中所处的位置出发，你能改变系统的多少部分？** |
| **平台团队 / 中央可观测性团队（remit 大）** | **先做"广（wide）"会给组织其他部分带来最大价值** |
| **服务团队（service team）** | **一开始先做"深（deep）"可能更好**，这样你能**更快从可观测性中获得价值** |

##### 9.2.1 Going deep（深入型）（p181）

**案例：某大型金融服务组织**

| 步骤 | 内容 |
|---|---|
| 背景 | 该团队**最初在两个专有 APM 工具之间做过迁移** |
| **问题** | 迁移后，**该团队的 GraphQL trace 变得与系统其余部分互相隔离** —— 而该系统**横跨多个云、多种语言、多个团队** |
| **为什么是 GraphQL** | **GraphQL 回避（eschews）标准 HTTP 语义**，并且**把大量关于失败的元数据内嵌在 trace 的响应体里**。<br>**依赖互不相通的 APM trace，意味着团队对"错误发生在哪里、以及它们的下游影响"几乎没有可见性** |
| **为什么选 OTel** | ① **提供基于标准的方式来建立 context**；② **对 JavaScript 的 GraphQL 库有内建插桩** |
| **为什么聚焦 GraphQL（两条理由）** | **第一，那是它自己的东西（that was what it owned）。在大型软件组织里，服务所有权按团队高度割裂，想让所有人一上来（out of the gate）都用 OTel 并不可行。**而且**该团队既不掌控一个中央平台，也不掌控某个能借以推动采用的关键服务总线。**<br>**第二，OTel 的 trace-first 方法在处理 GraphQL 的挑战上很有价值** —— **OTel 的 trace 提供了关于每次调用的状态与处置方式（dispensation）的丰富细节，而这些很难从 HTTP 级 metric 获得**（回想：GraphQL 把错误嵌在消息里，而不是用语义化状态码）。**OTel 的可扩展性让该团队能把 OTel 与其他团队的非 OTel tracing header 集成起来，确保 trace context 不会断掉。** |
| **归根结底** | **该团队"深入 GraphQL"的决定，主要由组织的章程与职责驱动** —— 团队必须**保住这些服务、向整个组织提供高质量遥测、并与各种其他遥测后端和 SDK 互操作** |

> [!info] 这里有个值得注意的细节
> 原文说 OTel 的**可扩展性**允许团队与**其他团队的非 OTel tracing header** 集成 → 这也是第 5 章 checklist 第 4 条（"propagator 是否正确安装？受不了 W3C 就自己配"）在大型组织里的现实版本。

##### 9.2.2 Going wide（广泛型）（p182）

**案例：某 SaaS 初创（从 OpenTracing 迁到 OTel）**

| 对比维度 | deep 案例（金融） | wide 案例（SaaS 初创） |
|---|---|---|
| 服务拓扑 | 横跨多团队多云，服务所有权割裂 | **明显不那么铺开（less sprawling）** |
| 运行环境 | 多云、多语言 | **单一公有云 + Kubernetes** |
| 语言 | 多种 | **全部用 Go 编写** |
| 决策 | 做 deep | **做 wide 是个容易的决定** |

> [!note] 迁移第一定律（本书最幽默也最实用的一句）
> **你听说过新医生宣誓的希波克拉底誓言吗？它以"First, do no harm（首先，不要造成伤害）"开头。**
> **迁移的希波克拉底誓言是："First, break no alerts（首先，不要破坏告警）。"**
> **这是做任何"替换既有遥测系统"的大规模动作时最重要的挑战。**

**这次迁移的具体做法与发现**：

| 阶段 | 内容 |
|---|---|
| 做法 | **少数几位工程师在预生产环境里更新了框架插桩库**，然后**分析 dashboard 和告警，看有没有什么东西消失了** |
| **发现（非常真实）** | **乍一看情况不错，但新旧遥测之间有许多细微差异**：<br>① **原本以字节计量的指标，现在以千字节计量**；<br>② **原本大小写敏感的 attribute 值，现在不敏感了** |
| **解法** | **为确保告警、dashboard 和查询不被破坏、不影响运维继续运行系统，该团队选择在预生产环境中运行新遥测，并与生产中的旧遥测并存（side by side）** |
| **被否决的方案** | **在同一环境里同时跑新旧遥测、并用 feature flag 缓慢迁移流量** —— **因时间与开销太大而被否决** |

> [!warning] 做 wide 时的第一品质
> **"When going wide, patience should be your watchword（做广的时候，耐心应该是你的口号）。"**
> **这次迁移出现了一些意外，需要对系统本身做修改、并在 OTel 里修 bug。**
> **在一个相当同质的环境里激进地铺开一套复杂插桩库就已经够难了 —— 你的架构越复杂，这就越难。**

**帮助该团队的两件事**：

1. **如前所述，这个系统已经高度可观测** —— **每个服务都使用一个自定义包装库，确保请求被 trace 且自定义 attribute 被施加**；
2. **与许多云原生应用一样，这个系统对所有服务间通信使用 HTTP 与 gRPC 代理** → **团队在这些代理处集成了 tracing**，从而**更容易拿到每个请求的 trace 数据，并确保 context 在新请求上被传播或被创建**。

**结果**：**耐心与准备得到了回报。在约一个月的时间里，工程师成功地把 OTel 迁移并铺开到整个后端服务机群，完成了从旧到新的渐进过渡，既没丢数据、也没造成服务停机。工程师们甚至都没察觉到有什么在变化 —— 直到他们看到调查中出现了更好的数据！**

> [!info] 建议复习原书图表：第 184 页 - 表 9-1（Deep versus wide: instrumentation approaches）
> **Deep instrumentation（左列）**：<br>
> - **高度聚焦在单一团队、服务或框架上**<br>
> - **能快速提供价值，尤其在插桩库已存在的情况下**<br>
> - **可以通过自定义代码（如 propagator）集成进既有方案**<br>
> - **在较大型组织、或尚未建立大型可观测性实践的组织里，是一个好的起点**<br>
> **Wide instrumentation（右列）**：<br>
> - **聚焦于把插桩铺到尽可能多的服务上**<br>
> - **根据系统架构的不同，可能需要更多的前期工作**<br>
> - **一般要求一次完整迁移，或提供"并存（run side by side）"的便利（affordances）**<br>
> - **长期来看能提供更多价值 —— 给出对整体系统模型的洞察**

#### 9.3 Code Versus Collection（改代码 vs 改采集）（p184）

- 你已经知道 OTel 是**一整套生成、采集和变换遥测数据的工具生态**。
- **这条轴要你考虑：眼下对你更重要的是生成那份数据，还是采集与变换它。**
- **如果 deep/wide 轴问的是"你既有的遥测系统有多复杂、多根深蒂固"，那么 code/collection 轴问的是"你在组织里坐在哪个位置、以及你负责系统的哪一部分"。**

**两端的角色画像（p184-185）**：

| 位置 | 特征 |
|---|---|
| **一端：platform team / SRE**（松散集中的群组） | **对实际的遥测采集基础设施有广泛 oversight** —— **从上千个服务采集并集中到某个可观测性后端**。<br>**作者与业内工程负责人的交流发现：OTel 的采用主要由这些群体推动** |
| **另一端：service team** | **可能只是想要采用遥测的某一个方面**（例如分布式追踪） |
| **这两个位置之间的距离，导致一个常见问题** | **"我到底需不需要用 Collector？"** |

> [!note] 对 Collector 问题的回答
> **OTel 本身并不固有地要求使用 Collector 来采集与导出数据。话虽如此，我们推荐用它。**
> **但当这个问题被提出时，真正的问题往往是"代码 vs 采集"的分裂 —— 这个区分更多关乎你在组织中的位置，而不是架构或系统设计。**

**eBay 案例（p185）**：

| 要点 | 内容 |
|---|---|
| 起点 | **eBay 于 2021 年启动了一个采用分布式追踪的项目，使用 OTel** |
| 并行推进 | **在组织做评估的同时，其 SRE 调研了 Collector 能否替代既有的 metrics 与日志采集基础设施** |
| **收益** | **Collector 相对既有方案提供了显著的性能提升**，并且**把遥测采集归一化成单一 agent，而不是给 traces / metrics / logs 各配一个不同的 agent** |
| **为什么合理** | **考虑到 eBay 反正也需要部署 Collector 才能在其规模上做 trace 采集 —— 数百个集群，有些集群有数千个节点** |

**"Collector-first"模型的另外两点优势（p185）**：
1. **如果你把 Collector 广泛铺到组织的基础设施上，你就能为各服务团队把 OTel 集成进他们自己的代码铺平道路**；
2. **你还可以利用 Collector 的插件架构，从既有系统拉取数据、并发给既有或新的可观测性后端。**

**什么时候可以跳过 Collector、直连分析后端？（p185-186）**：

| 情形 | 建议 |
|---|---|
| **你只用一种信号**（如只有 trace） | **一开始这可能是个好选项** |
| **你在做 POC** | **把"Collector 架构与基础设施监控"划为"第二天（day two）"的项目，可以帮助你快速从 OTel 拿到价值** |
| **"20% 时间" / hackathon 式 bootstrap（p186）** | **反而更适合直接跳进 code-first 的插桩**，哪怕后期上生产时要把这些改动回退。<br>**原因（一位开发者的原话）：这是在"demonstrating the art of the possible（展示可能性之艺术）"** —— **让团队其他人看到可以达成什么、获得认同、建立对迁移到 OTel 的支持**。<br>之后工作重心可以转向：**部署用 Collector 采集 metrics 和 logs 所需的基础设施 → 铺开 trace 的自动插桩 → 再回到自定义插桩以从新遥测系统中榨取更多价值。** |

> [!note] 结论
> **这个问题本质上不是"哪一个是最佳实践"。它更多地取决于你的团队与组织是如何构成的。**
> **如果你是 SRE 或平台工程师，你的重点应该是：可观测性管道、遥测采集、以及为服务团队设定"道路规则（rules of the road）"。**
> **如果你是开发者（前端或后端），你会想专注于创建描述性且准确的遥测数据 —— 在你的平台团队的帮助下。**

#### 9.4 Centralized Versus Decentralized（集中 vs 分散）（p186）

- **自下而上还是自上而下？**每个采用 OTel 的组织都会有各种推动项目的干系人。**但最常见的两种模式是：**
  1. **由一个中央可观测性与平台团队强制推行（mandate）采用**；
  2. **由各个服务团队通过渗透式推广（promulgate adoption through osmosis）**。

> [!note] 一个关键澄清
> **有时这个问题无关软件系统的规模或复杂度，而关乎支撑它的团队与组织。**
> 作者经验：**较大型组织（比如说 250 名或更多工程师）以两种主要方式处理其可观测性实践：**

| 组织类型 | 模式 |
|---|---|
| **云原生 / 超大型组织** | **通常有一个集中化的平台工程团队，向同级团队提供"监控即服务"** —— 那些团队**需要使用他们的框架才能把软件部署到生产** |
| **较传统的大型组织** | **可能没有这个中央平台职能，或至少定义得没那么清晰**。<br>**在这类组织里，工作往往更偏项目导向而非基于持续交付**，且**功能或服务是带着定制化的（bespoke）监控栈和工具一起被部署的** |

**分散式（Decentralized）会出现在哪些地方（p187）**：

| 组织类型 | 为什么分散可行 |
|---|---|
| **中小型组织**（工具往往是"尽力而为"地提供） | **整体系统通常还不够复杂，不需要、也不想要中央平台团队提供的强护栏（guardrails）** |
| **中型或遗留组织**（可能复杂，但各服务之间互连较少） | **在这种情况下，中央所有权不那么重要**，因为**每个团队负责自己的监控与告警**。<br>**这通常与"汇总到某个 IT 职能上"的中央告警功能搭配出现**，使用某种 **IT service management（ITSM）产品** |
| **总体画像** | **这些组织常常依赖软件，但软件并不是它们的主要产出（software is not their primary output）** |

**Farfetch 案例（集中式，p187）**：

| 要点 | 内容 |
|---|---|
| 规模 | **超过两千名工程师，跑在 Kubernetes 之上** |
| 起点 | **2023 年 1 月开始迁移到 OTel** |
| 驱动力 | **由领导力层发起的举措：提升性能与可靠性，并在整个组织中持续采纳可观测性实践** |
| **关键作用** | **在 Farfetch 的规模上，一个中央平台工程团队至关重要，才能在不打乱既有工作流、告警与监控职能的前提下铺开 OTel** |
| **做法** | **Farfetch 平台团队铺开了一条 Collector-driven 的 OTel 路线 —— 用 Collector 监控每一个 Kubernetes 集群** |
| **效果** | **有了这层基础设施后，团队可以通过部署自动或手动插桩，自行选择（self-select into）使用 OTel 的哪些特性** → **这让平台团队可以把更多时间花在确保高数据质量上：改进管道、为采用 OTel 的服务团队制定 guideline、以及创建自定义 processor 与语义约定** |

- **分散式路线的对照样本**就是前面 "Deep Versus Wide" 里那个**给自家 GraphQL 服务做插桩的团队**。
- **事实上，本章探讨的三条轴都在问非常相似的问题：谁在推动 OTel 的落地，以及他们能触达组织的多少部分？**

> [!warning] 作者的关键结论（致敬到的组织现实）
> **在我们的经验里，成功的 OTel 落地是从上开始的（start at the top）。**
> **要真正获取端到端可观测性的全部价值，你需要把 OTel 集成到系统中足够大的一部分里**，才能让你 Ask and answer 有趣的问题。
> **这通常意味着要触及你的大量软件，有时还要就向后兼容性做出艰难的决定。**
> **没有高层赞助人（high-level sponsor），这件工作常常会被降级为"20% 时间"或其他次要事项，然后停滞。**

**两条务实建议**：

| 建议 | 内容 |
|---|---|
| **① 快速达到临界规模** | **我们发现促成 OTel 被采用的最好方式是快速达到临界规模（critical mass）。一旦你的系统有足够多部分被插好桩（哪怕是自动插桩），你就能开始回答有趣的性能问题。** |
| **② 给它设个时间盒** | **这应该花不了那么久；如果可以的话，把它限定在几周或几个月内完成，并聚焦于端到端的、面向客户的端点（customer-facing endpoints）。** |

**两类例外（不需要广泛 mandate 的场景，p192）**：

| 例外 | 说明 |
|---|---|
| **你运营一个"封闭（enclosed）"的服务或架构**，如 **CI/CD 系统** | 你可能**不需要广泛的 mandate 就能落地 OTel** |
| **你负责某种服务总线或其他多租户基础设施** | **只要你的服务是多种数据类型的终端（terminal）**（也就是说，**你的客户基本是你自己或使用这些共享基础设施的团队**），**你常常可以不必推动广泛采用就加上 tracing** |
| **评价** | **这些是开始落地 OTel 的绝佳位置** —— 它们**提供即时的效用和价值，而不需要对上游服务做广泛变更** |

**三条广泛准绳（p188-189，贯穿任何规模与形态的组织）**：

> [!note] 三条 maxim（必背）
> **① Do no harm, break no alerts.（别造成伤害，别搞坏告警）**
> 　**不要让开箱即用的过程破坏既有的告警或监控实践。迁移过程中务必把旧功能与新功能做对比。**
> **② Prioritize value.（优先价值）**
> 　**你从 OTel 里得到了什么？更一致的遥测数据？因为减少厂商锁定而多了选择？对终端用户体验的更好理解？**<br>
> 　**认明你得到的价值，并在整个落地过程中反复宣讲它，让所有人保持聚焦。**
> **③ Don't forget the business.（别忘了业务）**
> 　**OTel 和可观测性都是很棒的技术，但它们真正伟大之处在于"让遥测数据对整个组织有用"。**<br>
> 　**务必让所有必要干系人都参与进来，并请他们考虑：这份数据也能怎样帮到他们。**

#### 9.5 Moving from Innovation to Differentiation（从创新走向差异化）（p189）

- **OTel（以及更广义的可观测性）仍处于 "crossing the chasm（跨越鸿沟）" 的过程中** —— 这个概念由 **Geoffrey Moore** 推广，分析**技术如何从早期采用者走向早期大众**。
- **如果你在读这本书，你很可能属于第二组：你听说过 OTel、你认可它的价值、你已准备开始用它构建。**
- **那么下一步是什么？**本节讨论若干新兴议题，以及它们如何帮你**差异化你的 OTel 架构与部署、为组织赢得优势**。

##### 9.5.1 Observability as Testing（把可观测性当测试用）（p189）

- **单元与集成测试的意义：验证你的应用对预定输入是否以预期方式响应。**
- **如果你用 trace 和 metric 来达成同样的结果呢？**

**基本思路（p190）**：

1. **你的测试是一种"把系统行为与已知良好（或预定义）状态做比较"的方式**；
2. **你用 OTel 给你的服务做 trace，然后带着预定义状态录制 trace 并保存**（例如电商系统里"一个样本客户订单"）；
3. **然后按某个固定节奏**（如**一次部署之后**，或**作为金丝雀发布的一部分**）**重跑同一个测试（用同样的状态）并比较这些 trace**。

**扩展玩法**：

| 玩法 | 说明 |
|---|---|
| ① | **你可以录制特定的 metric 测量值，或为数值设定可接受区间，在应用或服务生命周期的特定时点做比较** |
| ② | **然后把这些测量作为输入馈给持续交付工具，给金丝雀发布加一道质量闸门（quality gate）** —— **这样你能确保新代码在被推给所有用户之前，不会让性能变差或引发问题** |
| ③ 更进一步 | **你甚至可以把 tracing 和 profiling 加进你的 CI/CD 工具链。用它来剖析部署和构建！** |

##### 9.5.2 Green Observability（绿色可观测性）（p190）

- **作为负责任的技术人，我们必须考虑我们软件的经济与环境影响。OTel 可以在这方面提供帮助。**
- **正在进行的 **FinOps**（financial operations）工作，旨在围绕云成本创建标准元数据**，涵盖**按需定价信息**与 **CO2 排放**两方面。
- **作者预期这类遥测未来会被集成进 OTel**，为**单个服务甚至特定 API 调用**提供关于这些成本的洞察。

> [!note] 行动建议
> **随着这些数据在未来几年变得更容易获得，请考虑你如何用它 —— 不只是优化开支，也包括减少排放。**
> **未来的法规可能让这件事变得更加重要，尤其是在欧盟（especially in the EU）。**

##### 9.5.3 AI Observability（AI 可观测性）（p191）

- 2024 年写作时，**生成式 AI 已成为热门话题**。各种规模的组织都跃上这趟炒作列车，为 ChatGPT 或 Copilot 将如何彻底改变我们的生活与工作方式而兴奋。
- **虽然我们不对这些押注的正确性发表评论，但像 Llama 和 GPT 这样的大语言模型，似乎在"以平实自然语言进行人机交互"这一领域提供了巨大价值。**
- **围绕 AI 已经产生了许多复杂的法律、伦理甚至道德争论。但显然：如果人们要使用这些技术，我们就必须拥有面向它们的可观测性。**

**AI 可观测性的三大用例（必背）**：

| # | 用例 | 说明 |
|---|---|---|
| 1 | **理解模型（以及 vectors，或对模型的修改）是如何被训练的** | 目的：**准确地追踪与监控模型自身的变更** |
| 2 | **理解模型在运行时如何工作** | 例如：**用 trace 把检索（retrieval）决策与模型输出关联起来** |
| 3 | **理解类聊天查询与模型响应的用户体验** | — |

**对第三点的展开（p191）**：
**对于集成生成式 AI 的开发者来说，知道用户对模型响应的满意（或不满意）程度是极其重要的。**
**在这种情况下，对模型 API（或本地模型）的调用采集 trace 数据可能非常有价值。**

> [!tip] 一个很有启发的技巧
> **你甚至可以使用采样技术，保留那些"用户非常不满意 —— 或非常满意"的特定 trace，用于后续的训练与迭代。**
> （注意：这里说的是**为了进一步训练而选择性保留**，与第 8 章里"采样用于降成本"的语境不同 —— 这是采样在 AI 场景下的一个新用法。）

- **作者预期**：**生成式 AI 将成为一个日益受到关注的领域，会有专门的可观测性分析工具被创建和发布**，以对训练与模型处理获得更深入的洞察。

#### 9.6 OpenTelemetry Rollout Checklist（落地检查清单）（p192）

> [!abstract] 全书第二个也是最"组织向"的 checklist
> **如果你在一个由许多独立软件团队组成的大型组织里工作，铺开一套新的可观测性系统会令人望而生畏。**
> **由于 OTel 是一个基于 trace 的系统，一次有条理的 rollout 对于解锁它提供的全部价值至关重要。**
> **我们发现这些年来，任何一次 OTel rollout 要成功都需要一组基本功。**（若你的 rollout 计划里缺了其中任何一条，务必补上。）

| # | 检查项 | 具体说明 |
|---|---|---|
| 1 | **Is management involved?（管理层参与了吗？）** | **如果你是一个试图协调 rollout 的软件工程师，把管理层拉进来！管理优先级、定义各软件团队的 backlog，本来就是他们的工作。**<br>**让管理层积极参与，有助于避免出现"各团队优先级互相冲突、工程师最后只能用业余时间做 rollout"的局面。** |
| 2 | **Have you identified a small but important first goal?（找到了一个小而重要的首要目标吗？）** | **可观测性是一项适用于生产环境中一切事物的通用实践。但在启动 rollout 时，心里有一个明确的目标很重要。**<br>**这应该是一个"当前正遇到问题"或"对你的组织非常重要"的具体事务** —— 例如**在线商店应用里的结账（checkout）事务**。<br>**把这个目标当作你初始 rollout 的指路星（guide star）。** |
| 3 | **Are you implementing only what you need to accomplish your first goal?（你只实现达成首个目标所需的东西吗？）** | **协调整个组织里的每一个服务团队可能令人望而生畏。但如果你聚焦于一个具体事务，参与该事务的服务数量可能只是分布式系统的一个小子集。**<br>**记住：只有在参与该事务的每个服务都启用了 OTel 之后，tracing 才会工作。**<br>**至少要确保涉及你首要目标的那些服务团队在协调行动、一起把 OTel 立起来。不惜一切代价，避免补丁式的 rollout（a patchwork rollout）。** |
| 4 | **Have you found a quick win?（找到速赢了吗？）** | **一旦你把第一条有价值的事务端到端插好桩，就去深入观测它。**<br>**如果你的组织从未用过 tracing，你很有可能会发现某种"降低延迟"或"挖到一个顽固 bug 根因"的办法。**<br>**由于该事务是有价值的，改进它就是有价值的。这就是你的第一个速赢！用这次成功去激励其他团队和服务，让他们把 OTel rollout 排进优先级。然后挑第二个目标、第三个目标，直到整个系统都进入被观测状态。** |
| 5 | **Have you centralized observability?（集中化了吗？）** | **如果有一个跨许多服务被广泛使用的内部框架或其他库，你可以把它当作安装与引导 OTel 的跳板（jumping-off point）。**<br>**如果某个基础设施团队有办法注入 OTel agent 及其他形式的自动插桩，就与之合作。**<br>**各个应用团队自己要做的活越少越好。** |
| 6 | **Have you created a knowledge base?（建了知识库吗？）** | **OTel 提供了大量文档。但那些文档非常泛化，并不是针对你的组织的。**<br>**通过创建一个提供"针对你组织的安装说明与排障技巧"的知识库，你可以把应用团队从"每次给新服务插桩都要重新发明轮子"里解救出来。** |
| 7 | **Can your old and new observability systems overlap?（新旧系统能否重叠？）** | **你不希望一次 rollout 造成一次中断（blackout）。记住：仅仅因为你在装一套新遥测系统，并不必然意味着你必须同时卸载旧系统。**<br>**如果有办法同时运行新旧两套可观测性系统，你就可以一边在新系统里填充 dashboard 与告警工具，一边继续依赖旧系统。**<br>**一旦新系统里的 dashboard 积累了足够多有用的数据，你就可以关掉旧系统，从而避免出现一段"系统不可观测"的空白期。** |

#### 9.7 Conclusion（全书结语）（p194）

> [!note] 一句话收束全书
> **在这一切（九个章节）里，我们提出了一个愿景与论证：为什么 OTel 应当成为你作为可观测性框架的战略选择，以及如何做到。**
> **它标准化并简化你的可观测性实践所必需的那份遥测数据**，并**帮助你摆脱传统的"三支柱"心智，走向一条高关联的、丰富的遥测数据辫子（a correlated braid of rich telemetry data）。**

- **一段旅程的结束是新旅程的开始** —— 希望读完本书标志着**你迈向构建更可观测、更可理解系统的第一步**。也许它还激发了你去**为 OTel 做贡献** —— 若是如此，他们欢迎你！
- **附录 A** 描述如何参与、以及项目如何治理；**附录 B** 汇集了一些关于 OTel 与更广义可观测性的链接与延伸阅读。

## 附录

### 附录 A The OpenTelemetry Project（p195）

> [!abstract] 三件事：项目规模 → 治理结构（SIG / TC / GC）→ 规范与流程（Monthly spec + OTEP + 项目审批）→ 如何参与。

| 事实（截至 2024 年写作时） | 数值 |
|---|---|
| **贡献者总数** | **超过 2,800 名** |
| **平均每月活跃贡献者** | **900 名** |
| **在 CNCF 中的规模排名** | **第二大的项目，仅次于 Kubernetes** |
| 归属 | **Cloud Native Computing Foundation (CNCF)** |
| 许可 | **所有项目代码以 AGPL 许可发布**，版权归 OpenTelemetry Authors；**所有商标归 Linux Foundation 所有** |

**为什么要有这样一套组织设计（p195）**：
OTel 是一个非常大的项目，**有许多必须彼此无缝互操作、且随项目成长还要继续互操作的独立代码库**。它**同时也是一个行业级标准** —— 这意味着**项目内部做出的决定可能对许多外部组织产生重大影响**。OTel 作为一个组织的设计，就是为了应对这两个要求。

#### A.1 Organizational Structure（组织结构）（p195）

##### A.1.1 Special interest groups（SIG，特别兴趣小组）（p195）

- **OTel 项目是许多代码库的集合，用许多语言写成。每个代码库由一个 SIG 维护。**
- **一个 SIG 由以下角色构成**：

| 角色 | 职责 |
|---|---|
| **Members** | **贡献 pull request、issue、评论与评审**；**活跃成员有资格在 OTel 选举中投票** |
| **Triagers** | **协助 backlog 整理与项目管理**；**拥有 GitHub 定义的 triage 权限** |
| **Approvers** | **有经验的 SIG 成员，可被指派去评审并最终批准 pull request** |
| **Maintainers** | **定义路线图并管理 SIG**；**对技术决策有最终发言权**，并**授予其他成员 triager / approver / maintainer 角色** |

- 更多细节见 **community membership document**。

##### A.1.2 Technical Committee（TC，技术委员会）（p196）

- **TC 维护规范（specification），并指导整体的设计与工程工作。**

##### A.1.3 Governance Committee（GC，治理委员会）（p196）

- **GC 是一个由 7 名成员组成的选举团体**，负责**设计并维护项目的全部组织结构与流程**。
- **GC 在 CNCF 中代表 OTel**，并**最终负责做出关于项目的决定**。
- 详见 **Governance Committee Charter**。

#### A.2 The OpenTelemetry Specification（OTel 规范）（p196）

| 要点 | 说明 |
|---|---|
| 目的 | **为了跨语言与实现保持一致性与连贯性，OTel 通过一个规范流程（specification process）被定义** |
| 发布节奏 | **每月发布一个新版本的规范** |
| 版本对应 | **每个实现的发布都会引用它所遵从的那个规范版本** |
| **如何提案** | **任何人都可以在任何时候撰写一份 OTel Enhancement Proposal（**OTEP**）并提交给 TC、相关的规范 approver、以及更广泛的社区评审** |
| 类比 | **这类似于 IETF（Internet Engineering Task Force）实践的 RFC（Request for Comments）流程** |

> [!tip] 提高 OTEP 通过率的诀窍（原文）
> **你的 OTEP 提交要想有最大的成功机会，最好的办法是在设计过程中就与相关的核心贡献者积极接触。**
> **这有助确保这件工作落在 OTel 项目的范围内、并能与既有规范很好地集成。**

#### A.3 Project Management（项目管理）（p197）

- 背景：**OTel 中的许多举措（包括 OTEP）足够复杂，其开发需要一个专门的、由领域专家组成的工作组。重大且困难的变更也需要 TC 与其他社区成员投入大量关注。**
- **像任何组织一样，OTel 用来攻克新项目的带宽是有限的。为了有效管理贡献者的时间，OTel 开发了一套项目管理工作流**（图 A-1，详见 GitHub 上的 community repo）。

> [!info] 建议复习原书图表：第 198 页 - 图 A-1（The OpenTelemetry specification development process）
> 核心结论：**这是一条"提案 → 审批 → 设计 → 原型 → 反馈/迭代 → 落地"的规范开发流程**，目的是**用有限的项目带宽换取高质量且被广泛认可的规范变更**。

**一个项目要获得批准，至少需要具备四项（p198-199，必背）**：

| # | 条件 |
|---|---|
| 1 | **A clearly defined set of goals and deliverables**（一套清晰定义的目标与交付物） |
| 2 | **Deadlines for when the deliverables will be ready for review by the broader community**（交付物何时可提交给更广泛社区评审的截止日期） |
| 3 | **Two TC/GC members, or community members delegated by them, to sponsor the project**（两名 TC/GC 成员、或由他们委派的社区成员，来赞助该项目） |
| 4 | **A group of designers and subject-matter experts willing to dedicate a significant amount of their work time to designing the spec, writing OTEPs, creating prototypes, and meeting on a regular basis**（一组设计者与领域专家，愿意投入大量工作时间去设计规范、撰写 OTEP、创建原型，并定期开会） |

- **所有开发项目都组织在 OpenTelemetry project board 上。如果你想了解 OTel 项目的整体走向，project board 是一个好的起点。**

#### A.4 How to Get Involved（如何参与）（p199）

| 要点 | 说明 |
|---|---|
| 项目氛围 | **OTel 是一个大型且友好的项目！SIG 永远欢迎新成员。维护者与其他社区成员可通过 GitHub、Slack 以及每周 Zoom 会议回答问题** |
| 门槛 | **你不需要是专家或核心贡献者就能加入上述任何论坛 —— 终端用户在任何地方都受欢迎** |
| 成为 member | **请加入与你感兴趣的代码库对应的那个 SIG。维护者会把职责委派给那些展现出持续提交、评审与社区协助记录的社区成员** |
| **终端用户提反馈** | **请加入 End User Working Group** —— 它**收集用户体验报告，并把信息传导到恰当的 SIG**。**还有一个每月一次的讨论小组**，核心贡献者在那里倾听反馈并提供帮助与建议 |

#### A.5 Where to Find Us（在哪找到我们）（p199）

- **所有文档与项目细节都可在 OTel 项目页面上找到。OTel 托管在 GitHub 上。所有官方工作都通过 GitHub Issues 与 Pull Requests 完成。随意的提问与讨论发生在 CNCF Slack 实例上。每周的 SIG 会议通过 Zoom 举办。**

**OpenTelemetry Community GitHub 仓库包含**：

1. **OpenTelemetry meeting calendar（会议日历）**
2. **CNCF Slack instructions（Slack 使用说明）**
3. **Current and upcoming project proposals（当前与即将到来的项目提案）**
4. **Project management details（项目管理细节）**
5. **Current GC and TC members（现任 GC 与 TC 成员）**
6. **GC and TC charters（GC 与 TC 章程）**

> [!note] 原书最后一页的一点幽默（p200，如实记录）
> 结语之后作者写道：如果你想直接联系他们，**they can be found NOWHERE, BECAUSE TWITTER IS NOW DEAD. DEAD, I TELL YOU.**
> **If you encounter the authors in the wild, do not attempt to approach them. Back away slowly and avoid eye contact.**
> （这是作者的玩笑，但反映了 2024 年 X/Twitter 作为技术社区渠道失效的现实。）

### 附录 B Further Resources（延伸资源）（p201）

> [!abstract] 附录 B 是一份清单，本笔记把它整理为可跳转的两张表。

#### B.1 Websites（网站/组织）

| 资源 |
|---|
| **The main OpenTelemetry website**（OTel 主站） |
| **The OpenTelemetry GitHub organization**（OTel GitHub 组织） |
| **The OpenTelemetry Enhancement Proposal repository**（保存既有与新增扩展提案记录的 OTEP 仓库） |
| **The OpenTelemetry specification**（OTel 规范） |
| **OpenTelemetry Semantic Conventions**（语义约定） |
| **Organizations that have adopted OpenTelemetry**（已采纳 OTel 的组织列表） |
| **Open source software (OSS) and commercial observability tools that support OpenTelemetry**（支持 OTel 的开源与商业可观测性工具） |

#### B.2 Books（书目）

| 作者 | 书名 | 出版社/年份 |
|---|---|---|
| Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy (eds.) | **Site Reliability Engineering: How Google Runs Production Systems** | O'Reilly, 2016 |
| Daniel Gomez Blanco | **Practical OpenTelemetry: Adopting Open Observability Standards Across Your Organization** | Apress, 2023 |
| Alex Boten | **Cloud-Native Observability with OpenTelemetry: Learn to Gain Visibility into Systems by Combining Tracing, Metrics, and Logging with OpenTelemetry** | Packt, 2022 |
| Sidney Dekker | **The Field Guide to Understanding "Human Error"** | Routledge, 2014 |
| Brendan Gregg | **Systems Performance: Enterprise and the Cloud** | Addison-Wesley, 2020 |
| Charity Majors, Liz Fong-Jones, George Miranda | **Observability Engineering: Achieving Production Excellence** | O'Reilly, 2022 |
| Ronald McCollam | **Getting Started with Grafana: Real-Time Dashboards for IT and Business Operations** | Apress, 2022 |

> [!tip] 延伸阅读建议（结合本书正文出现的引用）
> 本书正文中被反复引用的两本书值得优先读：**Charity Majors 等《Observability Engineering》**（第 2 章引用其"gathering the data needed to debug effectively"一句）与 **B的手法 Google SRE 书**（黄金信号的出处）。

### 附录 C 原书索引（p203-p231，未展开）

> [!info] 语料范围说明
> 原文第 203-231 页为 **Index（索引）**，内容是按字母排列的「术语 → 章节名/页码」对照表（如 `analysis tools, Observability: Key Terms to Know`）。
> **按"不要把索引逐条转成笔记"的原则，此处不做展开。**上述章节笔记已完整覆盖其中所有被引用的正文内容。
> 第 232 页为 **Colophon（版权页）**，内容为封面图片说明与字体信息，同样不展开。

---

## 复习检查清单

> [!question] 全书自测（合上书能答出来才算过关）
> **第 1-2 章（为什么要换）**
> 1. 分布式系统 = 资源 + 事务？各自的例子？
> 2. user telemetry 与 performance telemetry 的区别？举出书中那个 Checkout 按钮的例子。
> 3. 一个 signal 由哪两部分组成？Telemetry 与 Analysis 的区别？那个公式是什么？
> 4. 遥测的代际顺序（logging → metrics → tracing），每一代补上了什么缺口、自身局限是什么？tracing 早期为何没真正成功？
> 5. "三大支柱"为什么是一场事故？作者的替代说法是什么？改进的隐喻是什么？
> 6. 为什么 human investigation 一定会失效？计算机找相关性有什么前置条件？
> 7. 生产排障三大挑战？四条形似成因？TF->burnout->quality 那条链？
> 8. hard vs soft context 的定义、区别、各自的分工总结句？
> 9. telemetry layering 相对"信号互转"的三条代价？ layered signals 图里的那条链路？
> 10. "Monitoring is a passive action. Observability is an active practice."？元层面的那七个字是什么？
> 11. OTel 的两个不可替代价值是什么？"marketился inevitable" 那句话是什么？
>
> **第 3 章（数据模型）**
> 12. OTel 解决的"两大问题"？什么叫 native instrumentation？"nouns and verbs" 比喻？
> 13. 白盒 vs 黑盒插桩？四大目标按重要性排序？
> 14. trace 的三项语义优势？黄金信号四要素？为什么一条 trace 能算出全？
> 15. OTel metrics 的三个设计目标？**Exemplar** 的定义？
> 16. 在 OTel 里继续用日志的四个理由？
> 17. OTel 的三种基本 context？为什么时间不可靠（那个硬数字）？
> 18. Context Specification 的原文定义？**Propagator** 的四步工作法？Baggage 的不可逆后果？
> 19. Attribute 的类型规则、key 规则、默认上限？为什么有上限（两条）？
> 20. Resource 与 Attribute 的本质区别？四个 service resource key？
> 21. 语义约定的两个来源？那位 Prometheus 维护者的评价？2023 年 4 月合并的是哪个标准？
> 22. **OTLP** 的三种传输协议与默认端点？"永远不会有 v2.0"的技术理由？telemetry schema 解决什么？
>
> **第 4 章（架构与 Demo）**
> 23. OTel 的三类组件？SDK 由什么组成？最关键的 API 特性是什么？
> 24. OTel 明确不含什么？为什么永远不会含官方后端？
> 25. demo 的四个 URL？各语言的自动插桩工具？Astronomy Shop 有多少服务？
> 26. Spanmetrics Demo Dashboard 的数据来源是什么？这个事实说明了什么？
> 27. 三个 feature flag 的名字与作用？`app.product.id` 那段 Go 代码？
> 28. demo 为什么把处理放在 Collector？两条理由？作者给的唯一可靠建议是什么？
> 29. 为什么旧的竖井工具必须同时掌控插桩与采集？OTel 打破了什么？对未来平台的三个展望？
>
> **第 5 章（插桩应用）**
> 30. 清单第 1-19 题（见第 5 章末尾自测）
>
> **第 6 章（插桩共享库）**
> 31. 库遥测为什么重要？生产问题为什么只在库中显现、并且会复合？
> 32. 反对插件式插桩的三条理由？警惕四种"库被用错"的方式？
> 33. 库过去不插桩的两大壁垒？为什么 tracing 才是真正拦路虎？
> 34. Shared Libraries Checklist 八条？Shared Services 额外三条？
>
> **第 7 章（观测基础设施）**
> 35. 两问决策标准？provider 与 platform 的定义与例子？
> 36. 云遥测"冰山"？云遥测三条基础原则与那个 $10 vs $150 的例子？
> 37. Collector Builder 的用途？attribute 策略为什么"宁多勿少"？
> 38. 元监控指标名？容量规划四条规则？容器内 ballast/limit 的经验比例？
> 39. K8s 两条采集路线如何选？三条 Collector 部署建议？
> 40. Serverless 额外三个指标？异步工作流为什么不能是一条 trace？两种链接方案？
>
> **第 8 章（管道）**
> 41. 五种拓扑？本地 Collector 的两大职责？共享池的四个优势？
> 42. 过滤 vs 采样的定义差别？三种采样策略？本书对 head-based 的态度？
> 43. "Filtering is easy; sampling is dangerous" 的完整论证链？三条最终建议？
> 44. tail sampling 的默认内存假设？作者亲历的最大 trace 规模？
> 45. OTel Arrow 为什么不能到处用？推荐的管道顺序？那段 OTTL YAML？
> 46. Collector 安全两条实践？K8s 四种部署类型与推荐？
> 47. 成本管理的核心论点？唯一通用建议？优化分辨率的两个方法？
>
> **第 9 章 + 附录**
> 48. 三条轴分别问什么？deep vs wide 的选路方法？表 9-1 的左右栏各四条？
> 49. eBay 与 Farfetch 的做法？
> 50. 三条 maxim？rollout checklist 七条？
> 51. Observability as Testing / Green Observability / AI Observability 各自的核心主张？
> 52. CNCF 中 OTel 的规模排名？SIG 四种角色？项目获批四条件？

## 相关笔记

- **OpenTelemetry**
- **遥测 Telemetry**
- **可观测性 Observability**
- **Trace**
- **Span**
- **Metric**
- [[Log]]
- **OTLP**
- **OpenTelemetry Collector**
- **语义约定 Semantic Conventions**
- **Exemplar**
- **Propagator**
- **W3C Trace Context**
- **Baggage**
- **BatchProcessor**
- **PeriodicExportingMetricReader**
- **OpAMP**
- **OTEP**
- **spanmetrics connector**
- **Collector Builder**
- **Connector**
- **OTTL**
- **Stanza**
- **RUM**
- **FinOps**
- **metamonitoring**
- OpenTelemetry Operator for Kubernetes


