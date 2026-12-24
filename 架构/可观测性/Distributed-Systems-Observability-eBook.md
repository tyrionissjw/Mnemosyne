---
title: "Distributed Systems Observability（可观测性电子书）"
source: "Distributed-Systems-Observability-eBook.pdf"
author: "Cindy Sridharan"
tags:
  - 架构
  - 可观测性
  - 监控
  - 分布式
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 30
status: 精读完成
rating: 核心必复习
source_chars: 55755
---

# Distributed Systems Observability（可观测性电子书）

> [!abstract] 全文主线（一句话 + 四段推进）
> **本书论的不是一个工具，而是一个属性**：[[可观测性]]是系统在「设计—构建—测试—部署—运维—监控—维护—演进」全链路中都承认「复杂系统永不彻底健康、分布式系统病态地不可预测」之后才具备的**能力**。
>
> 主线四步：
> 1. **为什么需要**（第 1 章）：容器 / 编排器 / 微服务 / 服务网格 / 不可变基础设施 / serverless 让系统更分布式、更短暂（ephemeral），网络与硬件故障被平台抽象掉，剩下的失败来自**应用之间复杂的交互**。
> 2. **与[[监控]]的关系**（第 2 章）：可观测性**不是**监控的替代品，而是**监控（与测试）的超集**；监控负责整体健康与告警，可观测性负责你事先监控不到的隐性失败模式。
> 3. **怎么长出来**（第 3 章）：不是装上去的，是在**写代码与做测试时**就为失败而设计——从「coding for success」翻转为「coding and testing for failure」。
> 4. **用什么承载**（第 4 章）：**日志** / **指标** / **链路追踪** 三大支柱，各有作用域，必须**语义互相关联**才真正可用。
>
> 收束（第 5 章）：可观测性不是绝对值，**按自己服务的需求选择可观测性目标**；可靠性不是诞生于 on-call 值班中。

> [!tip] 复习建议（怎么用这篇）
> - 这本书只有 30 页，但几乎每句都能当面试/设计评审的论据。**重点背三张表**：① Monitoring vs Observability；② USE / RED / 四个黄金信号；③ 日志/指标/追踪的「作用域与成本模型」。
> - 三个必须能默写的数字/名词：`58%`（错误处理代码测试可预防的灾难性故障比例）、`float64 + 毫秒时间戳`（Prometheus sample）、`LIFO`（pgbouncer 默认连接复用策略）。
> - 两个必须能说清的反直觉结论：**告警范围应该缩小而不是扩大**；**metrics 开销恒定、logs 开销随流量线性增长**。

---

## 目录概览

| 章节 | 标题 | 页码 | 最小小节数 | 一句话定位 |
|---|---|---|---|---|
| 1 | The Need for Observability | p1-3 | 3 | 定义可观测性，说明它不是纯运维关注点 |
| 2 | Monitoring and Observability | p5-9 | 6 | 二者互补；告警最佳实践；USE / RED / 四个黄金信号 |
| 3 | Coding and Testing for Observability | p11-16 | 5 | 为失败而编码、为失败而测试；生产测试三阶段 |
| 4 | The Three Pillars of Observability | p17-28 | 12 | 日志 / 指标 / 追踪，逐项讲优点、缺点、成本与落地 |
| 5 | Conclusion | p29 | 1 | 可观测性的组织与文化价值；目标自选 |
| — | About the Author | p30 | 1 | 作者简介 |

> [!info] 页码说明
> 语料中 `<<<PAGE n>>>` 为 PDF 物理页，书页脚注页码 = PDF 页 − 6（如 `<<<PAGE 23>>>` = 书 p17）。
> 本笔记正文统一使用**书页页码**，并与原书目录（Ch1=p1、Ch2=p5、Ch3=p11、Ch4=p17、Ch5=p29）一致。

---

## 第 1 章 The Need for Observability（p1-3）

> [!abstract] 本章主线
> 基础设施软件正在发生范式转变 → 系统更分布式、更短暂 → 硬件/网络故障被平台抽象掉 → **剩下的失败来自应用之间的复杂交互** → 因此「看清应用行为」从运维的专属事务，变成了**软件开发者的必修课**。

### 1.1 引言：范式转变与可见性的紧迫性（p1）

> [!note] 核心考点：驱动可观测性需求的 6 个技术趋势
> 容器（containers）、编排器（orchestrators）、微服务架构、服务网格（service meshes）、不可变基础设施（immutable infrastructure）、函数即服务 / serverless。
>
> 后果：**系统变得更分布式；在容器化的情形下变得更短暂（ephemeral）**。

推导链条（原文逻辑，务必按序复述）：

1. 系统以不同的可靠性目标、需求与保证被构建。
2. 网络与底层硬件故障**终将被稳健地从软件开发者面前抽象掉**（soon enough, if not already）。
3. 于是：**调用栈中未被应用层处理的绝大多数失败，将来自各个应用之间的复杂交互**。
4. 多数组织处在云原生技术的早期采用阶段，这些新范式的**失败模式仍然模糊、未被广泛宣传**。
5. 结论：在这个 brave new world 里，**获得对应用行为的可见性（visibility）比以往任何时候都更紧迫**。

| 维度 | 过去的假设 | 云原生的现实 |
|---|---|---|
| 故障来源 | 网络 / 硬件 | **应用之间的交互** |
| 谁来发现 | 运维工程师（operations engineers） | 构建系统的**软件开发者** |
| 失败模式 | 已知、可枚举、被广泛宣传 | **nebulous（模糊）、未被广泛宣传** |
| 系统形态 | 长生命周期、稳定拓扑 | **更分布式、更短暂（ephemeral）** |

> [!note] 受众声明（易被忽略的一句）
> 原文明确：*"This is a book authored by a software engineer, and the target audience is primarily other software developers, not solely operations engineers or site reliability engineers (SREs)."*
> —— 本书作者 Cindy Sridharan 是软件工程师，目标读者**主要是软件开发者**，而不只是运维或 **SLO** 语境下的 SRE。

### 1.2 What Is Observability?（p2）

> [!note] 核心考点：可观测性的两种通俗误解 + 一个正解
> - 误解 A：可观测性 = logs + metrics + traces。
> - 误解 B：可观测性 = 旧酒（监控）装新瓶。
> - **共同目标是对的**：bringing better visibility into systems（给系统带来更好的可见性）。

**完整意义上的可观测性定义**（原文 5 条，建议逐条背）：

> 可观测性是**系统的一个属性**，该系统在设计、构建、测试、部署、运维、监控、维护与演进的全过程中，**承认（in acknowledgment of）**以下事实：
> 1. No complex system is ever fully healthy.（没有复杂系统是彻底健康的）
> 2. Distributed systems are pathologically unpredictable.（[[分布式系统]]病态地不可预测）
> 3. It's impossible to predict the myriad states of partial failure various parts of the system might end up in.（无法预测系统各部分可能陷入的**无数种部分失败状态**）
> 4. Failure needs to be embraced at every phase, from system design to implementation, testing, deployment, and, finally, operation.（**失败需要在每个阶段被拥抱**）
> 5. Ease of debugging is a cornerstone for the maintenance and evolution of robust systems.（**易于调试是健壮系统维护与演进的基石**）

> [!warning] 易错点：「部分失败（partial failure）」
> 第 3 条是全书最容易被跳过的一条。它强调的是**部分失败状态的数量不可枚举**——这正是「无法为每种失败都写一个监控项」的根因，也是第 2 章「不监控不到的失败」的伏笔。

#### 1.2.1 Observability Is Not Just About Logs, Metrics, and Traces（p2，原文侧栏）

> [!warning] 反直觉结论（本书反复强调的第一原则）
> Logs、metrics、traces 是**有用的工具**，有助于测试、理解与调试系统。但——
> **"plainly having logs, metrics, and traces does not result in observable systems."**
> （仅仅拥有日志、指标与追踪，并不会产生可观测的系统。）
>
> 换言之：三大支柱是**必要条件，不是充分条件**。

#### 1.2.2 The Many Faces of Observability（p2-3）

本报告聚焦 logs / metrics / traces，但这**不是可观测性信号的全部**。

| 信号类型 | 本书是否覆盖 | 价值 | 原文给出的具体例子 |
|---|---|---|---|
| 异常追踪（exception trackers） | 提到，**展开有限** | 提供 **thread-local 变量**与**执行栈栈回溯**，并在 UI 中对相似错误/异常做**分组与去重** | 开源 **Sentry** |
| 细粒度 profile（CPU profile / mutex contention profile） | 提到 | 调试时有时是必需的 | — |
| 单机动态追踪（SystemTap / DTrace） | **不覆盖** | 对**单机单程序**调试极有价值；但用来调试**分布式系统整体**常常力有不逮 | SystemTap、DTrace |
| 性能建模形式化定律 | **不覆盖** | — | universal scalability law、**Amdahl's law** |
| 排队论概念 | **不覆盖** | — | **Little's law** |
| 内核级插桩 / 编译器插入二进制的插桩点 | **不覆盖** | — | kernel-level instrumentation、compiler inserted instrumentation points |

> [!tip] 记忆钩子
> 「范围外清单」= **DTrace/SystemTap（单机）+ Amdahl / USL / Little's Law（理论建模）+ 内核与编译器插桩**。
> 判断标准只有一条：**它能不能帮你调试「分布式系统整体」**。不能 → 出局。

### 1.3 Observability Isn't Purely an Operational Concern（p3）

> [!note] 核心考点：两个「不是」+ 四个「使得」
> **不是**：
> - 不是「 plainly having monitoring in place 」（装上了监控）就达成的；
> - 不是靠一支 SRE 团队精心部署和运维出来的。
>
> **是**：一个必须在**系统设计之时**就被 enshrined（确立/奉为圭臬）进系统的 **feature**，使得：
> 1. 系统能以**贴合现实的方式**被构建从而易于测试（这涉及**一定程度的生产环境测试**）；
> 2. 系统能被测试成：任何**硬的、可行动的失败模式**（就是那些部署后常常导致告警的类型）都能在**测试期间**浮出水面；
> 3. 系统能**增量部署**，且在关键指标集偏离基线时**可触发回滚（roll back）或继续前进（roll forward）**；
> 4. 发布之后，系统能在服务真实流量时报告**足够多的健康与行为数据点**，从而可被理解、调试与演进。

> [!warning] 易错点：这四点是「设计约束」，不是「运维清单」
> 原文强调：*"None of these concerns are orthogonal; they all segue into each other."*
> —— 这四点**互不正交、彼此相连**。因此不能把它们拆给四个团队各自认领；这正是「可观测性不是纯运维关注点」的论证核心。
>
> 复述时的高频错误：把第 3 条的「roll back」漏掉「or roll forward」。

### 1.4 Conclusion（p3）

- 可观测性 ≠ 监控。**但这是否意味着监控已死？**——原文给出的答案是**否定**，并在第 2 章展开。
- 预告：第 2 章讨论为什么可观测性**没有免除（obviate）对监控的需要**，以及监控的一些最佳实践。

> [!question] 第一章自测
> 1. 背出可观测性定义的 5 条事实（尤其是第 3 条关于 partial failure）。
> 2. 「仅仅拥有 logs/metrics/traces 会怎样？」——不会产出可观测系统。
> 3. 本书明确排除在哪 4 类技术上？为什么排除 SystemTap/DTrace？
> 4. 「observability 是 feature 而非运维活动」的 4 个「使得」是什么？

---

## 第 2 章 Monitoring and Observability（p5-9）

> [!abstract] 本章主线
> 不对比监控就谈不完可观测性。结论是**互补而非替代**：
> - **[[可观测性]] = 监控 + 测试 的超集**，既给高层健康概览，也给**隐性失败模式**的细粒度洞察与内部运作上下文。
> - **[[监控]]** 最适合：报告系统**整体健康** + **派生监控告警**。
> - 系统越自动化，告警的**范围应该越小**（只留硬失败），但**监控数据本身要更全**。

> [!info] 建议复习原书图表：p5 - Figure 2-1（Observability is a superset of both monitoring and testing）
> 一句话概括：该图用包含关系画出 **Observability ⊃ Monitoring ∪ Testing**；
> 核心结论是——**总有一类失败既无法事先监控、也无法事先测试**，只有靠可观测性才能事后用证据定位。

### 2.1 引言：目标不同（p5）

| 维度 | Monitoring | Observability |
|---|---|---|
| 与对方的关系 | 被包含 | **是监控（与测试）的超集** |
| 主要产出 | 系统健康的**高层概览**、告警 | 高健康概览 **+ 对隐性失败模式的高度细粒度洞察** |
| 额外能力 | — | 提供关于**内部运作（inner workings）的充分上下文**，从而解锁**更深的、系统性（systemic）问题** |
| 最适合 | 报告整体健康、derive alerts | 理解「为什么」、定位系统性根因 |

> [!tip] 一句话记忆
> 监控回答 **"是否坏了 / 坏在哪一层"**；可观测性回答 **"为什么会这样坏"**。

### 2.2 Alerting Based on Monitoring Data（p6）

> [!note] 核心考点：告警的三条历史判据
> 告警（alerting）**生来既是 failure-centric 也是 human-centric**。过去，值得「监控并告警」的失败症状需同时满足：
> 1. **Were of the predictable nature**（性质可预测）
> 2. **Would seriously affect users**（会严重影响用户）
> 3. **Required human intervention to be remedied as soon as possible**（需要尽快人工介入才能修复）

> [!warning] 易错点：三条是「与」不是「或」
> 三者必须**同时成立**才值得告警。只满足「可预测」但不需要人工介入的（例如某个 Pod 挂了），应交给平台自愈，而不是叫醒人。

**为什么这三条在今天会「失效」**：系统越分布式 → 出现 sophisticated tooling/platforms，把过去需要人工发现的问题抽象掉了。

> [!note] Kubernetes 开箱即用的三项自愈能力（原文点名）
> 1. **Health-checking**（健康检查）
> 2. **Load balancing**（负载均衡）
> 3. **Taking failed services out of rotation**（把失败服务摘出轮换）
>
> 结果：**operators 不再需要为这类失败被告警**。

#### 2.2.1 Blackbox and Whitebox Monitoring（p6-7）

| 维度 | 黑盒监控（Blackbox） | 白盒监控（Whitebox） |
|---|---|---|
| 定义 | 从**外部**观察系统 | 从系统**内部**上报数据的技术 |
| 典型形态 | **Nagios 式检查** | 应用主动暴露指标/日志 |
| 能回答 | **症状**："error rate is up"、"DNS is not resolving" | **触发原因**：分布式系统各组件间的什么导致了该症状 |
| 趋势 | 对**组织内部系统**逐渐失宠（falling out of favor） | 上报的数据能派生**更有意义、更可行动的**告警 |
| 仍然不可替代的场景 | 越来越多基础设施**外包给第三方软件**——这些**只能从外部被监控** | — |

> [!warning] 本章最重要的「悖论」（必考）
> 原文：*"even as infrastructure management has become more automated and requires less human elbow grease, understanding the lifecycle of applications is becoming harder."*
> —— **基础设施管理越自动化、越省人力，理解应用的生命周期反而越难。**

**新的失败模式分类**（在放宽的一致性保证之上，系统**按设计**不要求 100% 健康运行）：

| 类别 | 机制 | 原文点名的具体手段 |
|---|---|---|
| **可被容忍（Tolerated）** | 放宽一致性保证 | 最终一致性（eventual consistency）、激进的多层缓存（aggressive multitiered caching） |
| **可被缓解（Alleviated）** | 优雅降级机制 | **backpressure（背压）、retries（重试）、timeouts（超时）、circuit breaking（熔断）、rate limiting（限流）** |
| **被故意触发（Triggered deliberately）** | 主动降载 | **load shedding（负载丢弃 / 弃流）**，在负载增长有可能把服务整体拖垮时使用 |

> [!note] 由此推出的告警结论
> 既然系统按设计不必 100% 健康，那么：
> - **试图预测每一种可能降低功能的情形并告警人工操作员，变得没有必要**；
> - 可以把系统设计成：**整个失败域中只有一小片（a small sliver）属于「硬的、急需人工行动」的类型**；
> - 于是引出本章之问：**"where does that leave alerting?"（那告警还剩什么？）**

### 2.3 Best Practices for Alerting（p7）

> [!note] 核心考点：告警「变与不变」+ 监控数据的 4 项职责
> **不变**：告警**仍应**既是 hard failure–centric 又是 human-centric；用监控数据做告警的**目标没变**。
> **变**：告警的**范围缩小了**（scope of alerting has shrunk）。

监控数据的 4 项职责（建议作为设计检查表）：

| # | 职责 | 具体要求 |
|---|---|---|
| 1 | **鸟瞰视图** | 始终提供分布式系统整体健康的 bird's-eye view：跨**所有组件**（load balancers、caches、queues、databases、stateless services）记录并暴露**高层指标** |
| 2 | **下钻能力** | 告警附带的监控数据应能**下钻到组件与单元**，作为事件响应的第一站（first port of call），诊断故障的**范围（scope）与粗略性质（coarse nature）** |
| 3 | **影响与效果可见** | 故障发生时，监控数据应**立即**提供：故障的 **impact** + 已部署 **fix 的效果** |
| 4 | **可行动** | 为了 on-call 体验**人道且可持续**，**所有告警（及派生它们的监控信号）必须是 actionable 的** |

> [!warning] 易错点：第 4 条是「on-call 可持续」的充要条件
> 原文把「actionable」直接与 **humane and sustainable on-call experience** 绑定。
> 不可行动的告警 = 噪音 = 不可持续的 on-call（第 5 章会回收这条：**"Reliability isn't birthed in an on-call shift."**）。

#### 2.3.1 What Monitoring Signals to Use for Alerting?（p7-8）

> [!note] 核心考点：三套告警信号体系（必背，含提出者）

| 方法 | 提出者 / 出处 | 指标组成 | 适用对象 | 原文给出的具体例子 |
|---|---|---|---|---|
| **USE 方法** | **Brendan Gregg** | **U**tilization、**S**aturation、**E**rrors | **primarily 系统资源（system resources）** | 可用空闲内存 = utilization；**CPU run queue length = saturation**；device errors = errors |
| **RED 方法** | **Tom Wilkie**（自称 *"100% based on what I learned as a Google SRE"*） | **R**ate（请求速率）、**E**rrors（错误率）、**D**uration（请求耗时，**一般用 histogram 表示**） | **请求驱动的、应用级指标**（request-driven, application-level） | — |
| **四个黄金信号** | **Rob Ewaschuk**，《Site Reliability Engineering》(O'Reilly) | **latency、errors、traffic、saturation** | 告警的**最小可行信号集**（minimum viable signals） | — |

> [!tip] USE 与 RED 的分工（别混用）
> - **USE 看资源**（自下而上）：这个 CPU / 磁盘 / 网卡是不是忙、是不是排队、是不是报错。
> - **RED 看服务**（自上而下）：这个服务的每秒请求数、错误率、耗时分布。
> - 四个黄金信号是**跨层的极简子集**：latency ≈ RED 的 D，errors ≈ RED 的 E，traffic ≈ RED 的 R，saturation ≈ USE 的 S。

> [!tip] 补充示例（本书未给代码，以下为 RED 三信号在 Prometheus 中的落地写法）
> ```promql
> # R - Rate：checkout 服务每秒请求数
> sum(rate(http_requests_total{job="checkout"}[5m]))
>
> # E - Errors：5xx 占比
>   sum(rate(http_requests_total{job="checkout",status=~"5.."}[5m]))
> / sum(rate(http_requests_total{job="checkout"}[5m]))
>
> # D - Duration：P99 耗时（注意必须用 histogram 的 _bucket，不能用平均值）
> histogram_quantile(
>   0.99,
>   sum by (le) (rate(http_request_duration_seconds_bucket{job="checkout"}[5m]))
> )
> ```
> 对应 USE 的资源侧写法：
> ```promql
> # U - Utilization：CPU 利用率
> 1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))
>
> # S - Saturation：CPU 运行队列长度（对应原文的 "CPU run queue length"）
> node_load1 / count by (instance) (node_cpu_seconds_total{mode="idle"})
>
> # E - Errors：设备错误
> rate(node_disk_io_errors_total[5m])
> ```

> [!question] 自测
> 说出 USE / RED / 四个黄金信号各自的提出者与指标组成，并说明 USE 与 RED 的适用层级差异。

#### 2.3.2 Debugging "Unmonitorable" Failures（p8）

> [!note] 核心考点：一句定义 + 四步迭代
> **定义**：*"The degree of a system's observability is the degree to which it can be debugged."*
> —— **一个系统的可观测性程度 = 它能够被调试的程度。**（全书最可直接引用的一句话之一）
>
> **前提**：理解处于**持续弹性与熵（constant state of elasticity and entropy）**状态的分布式系统的病态，关键是能用 **evidence（证据）**而非 conjecture（猜想）或 hypothesis（假设）来调试。

调试的迭代过程 4 步：

1. **从高层指标开始**（Starting with a high-level metric）
2. **下钻**：内省系统各部分上报的**细粒度、带上下文的观察**（Being able to drill down by introspecting various fine-grained, contextual observations reported by various parts of the system）
3. **做出正确推断**（Being able to make the right deductions）
4. **检验理论是否站得住脚**（Testing whether the theory holds water）

> [!warning] 易错点（本章最硬的一条）：证据不能外推
> 原文：*"Evidence cannot be conjured out of thin air, nor can it be extrapolated from **aggregates, averages, percentiles, historic patterns**, or any other forms of data primarily collected for **monitoring**."*
>
> 含义：
> - 证据**不能凭空变出来**，也**不能从聚合值、平均值、分位数、历史模式外推**；
> - 更不能从**任何主要为「监控」目的而收集的数据**中推导出来。
> - 收尾一句：*"An unobservable [system] can prove to be impossible to debug when it fails in a way that one couldn't proactively monitor."*
> —— 不可观测的系统，一旦以你无法主动监控的方式失败，就可能**根本无法调试**。

#### 2.3.3 Observability Isn't a Panacea（p8-9）

> [!quote] 原文引用（Brian Kernighan, 1979,《Unix for Beginners》）
> **"The most effective debugging tool is still careful thought, coupled with judiciously placed print statements."**
> （最有效的调试工具仍然是**仔细的思考**，加上**恰如其分放置的 print 语句**。）

| 场景 | 传统手段 | 分布式系统的处境 |
|---|---|---|
| 单进程 / 单机 | **GDB** 之类的工具，给定输入即可观察应用状态 | 不适用 |
| 分布式系统 | — | **不存在分布式调试器**，必须依赖来自系统各组件的**可观测性数据** |

> [!warning] 易错点：可观测性 ≠ 免思考
> 原文明确：*"observability doesn't obviate the need for careful thought"*（可观测性**不免除**仔细思考的需要）。
> - 可观测性数据点**可以把开发者引向答案**；
> - 但「**知道该暴露什么信息**」「**如何检视手头的证据**」「**推断系统特质背后可能的答案**」——这些**仍然需要**对系统和领域的良好理解，以及良好的直觉。
>
> 最后一条（常被忽略）：*"the dire need for **higher-level abstractions (such as good visualization tooling)** to make sense of the mountain of disparate data points from various sources cannot be overstated."*
> —— 对**高层抽象（尤其是好的可视化工具）**的迫切需求怎么强调都不过分。

> [!info] 一句话串起 2.3.2 与 2.3.3
> 证据来自可观测性数据，**解读**证据靠人的思考与直觉，**呈现**证据靠可视化抽象。三者缺一，调试就退化成猜。

### 2.4 Conclusion（p9）

- Observability **不是** monitoring，也**不是纯粹的运维关注点**。
- 预告第 3 章：如何在**系统设计、编码与测试**阶段把可观测性内建进系统。

> [!question] 第二章自测
> 1. 「可观测性是监控与测试的超集」—— 这个超集多出来的部分是什么？
> 2. 告警的三条历史判据是什么？为什么 Kubernetes 让其中一类不再需要告警？
> 3. 黑盒 vs 白盒：各自能回答什么？为什么黑盒在今天仍有位置？
> 4. 监控数据的 4 项职责？
> 5. 为什么「平均值/分位数」不能当作调试证据？

---

## 第 3 章 Coding and Testing for Observability（p11-16）

> [!abstract] 本章主线
> 测试曾经是「发布前」的事，由专职 QA 完成；现在**开发团队既要测也要运维自己写的服务**。
> 由此带来的根本翻转：**从 coding (and testing) for success → coding and testing for failure**。
> 本章拆成两半：**为失败而编码**（3.1：运行语义 / 依赖特征 / 可调试代码）与**为失败而测试**（3.2：承认有些失败只能在生产里暴露）。

### 3.1 引言：从「发布前测试」到「开发者自测自运维」（p11-12）

> [!note] 核心考点：两种模型的对比

| 维度 | 旧模型（historically） | 新模型（now） |
|---|---|---|
| 测试定位 | **pre-production / pre-release 活动** | 贯穿全生命周期，**含 post-release** |
| 谁测试 | 专职 testers / **QA engineers**（手工或自动化） | **开发团队自己** |
| 通过 QA 之后 | 服务交给**运维团队**跑；桌面软件/游戏作为产品发布 | **开发团队自己运维**（对于服务） |
| 生产环境地位 | **sacrosanct（神圣不可侵犯）**，不可摆弄 | 可被用于受控实验 |
| 验证环境 | 「**至多是真货的苍白模仿**」（a pale imitation of the genuine article） | 生产本身 |
| 状态 | 正在被逐步淘汰（at least as far as services go） | — |

新模型的价值（原文论证）：让开发团队能以**现实且可持续（realistic as well as sustainable）**的方式，思考「整个测试谱系」的 **scope（范围）、goal（目标）、trade-offs（权衡）、payoffs（收益）**，从而**在问题浮到生产之前**建立对正确性的信心。

> [!quote] 原文的比喻（值得记住）
> 在与生产尽可能一致的环境中验证，*"is akin to a **dress rehearsal**; while there are some benefits to this, it's not quite the same as **performing in front of a full house**."*
> —— 像**带妆彩排**；有好处，但**不等于在满座观众面前演出**。

> [!warning] 易错点：把一部分回归测试推到「发布后监控」需要什么？
> 原文：不只是**思维转变 + 一定的风险胃口（appetite for risk）**，更需要：
> 1. **系统设计上的 overhaul（彻底改造）**；
> 2. 对**良好的发布工程实践与工具**的**扎实投入**。
>
> 一句话总结：*"it involves not just **architecting for failure**, but, in essence, **coding and testing for failure** when the default was coding (and testing) for **success**."*

### 3.2 Coding for Failure（p12）

> [!note] 核心考点：三件事（boils down to three things）
> Coding for failure = 承认系统会失败 + 承认调试这些失败至关重要 + **从零开始（from the ground up）把可调试性确立进系统**。具体是：
> 1. **Understanding the operational semantics of the application**（理解应用自身的运行语义）
> 2. **Understanding the operational characteristics of the dependencies**（理解依赖的运行特征）
> 3. **Writing code that's debuggable**（写可调试的代码）

#### 3.2.1 Operational Semantics of the Application（p12）

> [!note] 核心考点：**11 项自查清单**（开发者与 SRE 都要考虑）

| # | 需要考虑的问题 | 为什么重要（复习时的解释） |
|---|---|---|
| 1 | 服务**如何部署**、用什么工具 | 决定发布路径与回滚路径 |
| 2 | 是绑定到 **port 0** 还是**标准端口** | 影响服务发现注册与负载均衡 |
| 3 | 应用如何**处理信号（signals）** | 决定 SIGTERM 时能否优雅退出 |
| 4 | **进程在给定主机上如何启动** | 影响启动期可观测性与就绪判定 |
| 5 | 如何**注册到服务发现** | 决定流量何时进来 |
| 6 | 如何**发现 upstreams**（上游） | 决定故障切换行为 |
| 7 | 服务**即将退出时如何排空连接**（drained off connections） | 决定发布是否丢请求 |
| 8 | **重启有多优雅（how graceful the restarts are）** | 同上 |
| 9 | **配置（静态与动态）如何喂给进程** | 决定热更新与配置漂移 |
| 10 | **并发模型**：多线程 / 纯单线程事件驱动 / actor based / 混合模型 | 决定阻塞点与 tracing 插桩点 |
| 11 | 前置**反向代理如何处理连接**：pre-forked vs threaded vs process based | 决定连接层瓶颈与观测点 |

> [!tip] 作者的立场（观点句，非事实句）
> 许多组织认为这些问题**最好用平台或标准化工具从开发者面前抽象掉**。
> 作者个人观点（*"Personally, I believe..."*）：**对这些概念至少有基线理解（baseline understanding），能极大帮助软件工程师**。

> [!question] 自测
> 能否不看表说出这 11 项？至少能说出「信号处理、连接排空、并发模型、反代连接模型」这四项。

#### 3.2.2 Operational Characteristics of the Dependencies（p13）

> [!note] 核心动机
> 我们构建在**越来越 leaky（泄漏的）抽象**之上，其**失败模式未被充分理解**。
> 作者的经验：理解这些依赖**有时只意味着改一行配置，或覆盖某个库提供的默认值**，但**可靠性收益是巨大的（immense）**。

> [!note] 作者列举的 4 个真实依赖特征（原样保留，含默认值）

| 依赖 | 具体特征 / 默认值 | 为什么是坑 |
|---|---|---|
| **Consul 客户端库** | **默认读一致性模式通常是 "strongly consistent"（强一致）** | 服务发现**并不必然需要强一致**；强一致读会拖慢、并在分区时失败 |
| **RPC 客户端** | 它提供的**缓存保证（caching guarantees）**、**默认 TTL** | 默认 TTL 决定陈旧数据的可见窗口 |
| **Confluent 官方 Python Kafka 客户端** | 它的**线程模型**；在**单线程 Python server** 中使用它的后果（ramifications） | 客户端线程模型与服务器线程模型冲突会直接造成阻塞 |
| **pgbouncer** | **默认连接池大小**、连接**如何被复用（默认是 LIFO）**、该默认是否最适合给定的 **Postgres 部署拓扑** | LIFO 复用会让「热连接」一直被用、冷连接长期闲置，与某些 Postgres 拓扑不匹配 |

> [!warning] 易错点：pgbouncer 默认连接复用策略是 **LIFO**
> 这是本章唯一一个可直接当「具体数值/具体默认值」考的点。原文明确写 *"the default is LIFO"*。
> 顺带记住另外两个默认值：**Consul 客户端默认强一致读**。

#### 3.2.3 Debuggable Code（p13）

> [!note] 核心考点：写可调试代码 = 能在**未来**提出问题。这涉及两件事：
> 1. **理解所选的 instrumentation 格式** —— 无论是 metrics、logs、exception trackers、traces 还是它们的组合 —— 及其**优缺点（pros and cons）**；
> 2. **能挑出最佳插桩格式**，依据是：**给定服务的需求** + **依赖的运维怪癖（operational quirks）**。

> [!warning] 易错点：这是「写代码的时刻」就要做的决定，不是事后
> 原文：*"being able to test accordingly entails being able to appreciate these challenges and to **address them head-on at the time of writing code**."*
> —— 必须**在写代码时就正视**这些挑战，而不是等上线后补。

### 3.3 Testing for Failure（p13-15）

> [!abstract] 本节主线
> 测试是 **best-effort**：既是对正确性的 best-effort 验证，也是对失败模式的 **best-effort 模拟**。
> 结论不是「测试没用」，而是「**单靠发布前测试不够**」——**某些类型的失败只能在生产环境暴露**。

#### 3.3.1 为什么测试「测不全」（p13-14）

> [!quote] E. W. Dijkstra（原文引用）
> **"program testing can be used very effectively to show the presence of bugs but never to show their absence."**
> （程序测试可以非常有效地**证明 bug 的存在**，但**永远无法证明 bug 不存在**。）

| 测试类型 | 能覆盖什么 | 原文指出的局限 |
|---|---|---|
| **单元测试** | 只针对**一组指定输入**测试系统行为 | 在**高度受控、常大量 mock** 的环境中进行 |
| **模糊测试（fuzzing）** | 用**随机生成**的输入集测试代码 | 只能**全面测试「一个服务」**的输入集（comprehensively test against the set of inputs to only one service） |
| **端到端测试** | 一定程度的整体（holistic）测试 | **复杂系统以复杂的方式失败**，*there is no testing under the sun that enables one to predict every last vector that could contribute toward a failure* |

> [!note] 关键数字：58%
> 原文引用研究：**"testing error handling code could have prevented 58% of catastrophic failures"** in many distributed systems。
> —— 在众多分布式系统中，**仅仅「测试错误处理代码」一项，本可预防 58% 的灾难性故障**。
>
> 双层结论：
> 1. 测试并非无用（*"If nothing else, testing enables one to write better, maintainable code."*）；
> 2. **生产环境行为理解工具的复兴，并不免除（does not obviate）发布前测试的需要**；
> 3. 但**单靠发布前测试，在暴露系统的 known-unknowns 上基本无效（largely ineffective）**。

#### 3.3.2 Testing in Production：污名、前提与三阶段（p14-15）

> [!note] 核心定义
> **Testing for failure** = 承认**某些类型的失败只能在生产环境中被暴露（surfaced）**。

**污名（stigma）从哪来**：生产测试被联想为 ——
- **cowboy programming**（牛仔式编程）
- **单元测试与集成测试不足或缺失**
- **某种鲁莽（recklessness）或缺乏对终端用户体验的关心**

> [!warning] 易错点：作者并不否认这些污名
> 原文：*"When done **poorly or haphazardly**, 'testing in production' does, in fact, very much **live up to this reputation**."*
> —— **做得糟糕或随意时，生产测试确实名副其实地糟糕。**

**四条前提**（成功且安全地做生产测试需要什么）：

| # | 前提 | 原文表述 |
|---|---|---|
| 1 | 大量勤勉与严谨 | a significant amount of **diligence and rigor** |
| 2 | 对最佳实践的牢固理解 | a **firm understanding of best practices** |
| 3 | 系统从零开始就设计成适合这种测试 | systems **designed from the ground up** to lend themselves well to this form of testing |
| 4 | 不把它当成一个大伞术语 | 不要 treat "testing in production" as a **broad umbrella term** 来泛指一堆工具与技术（ragbag） |

> [!info] 建议复习原书图表：p14 - Figure 3-1（The three phases of testing in production）
> 一句话概括：该图把「在生产中测试」切成 **deploy → release → post-release** 三个**彼此独立**的阶段；
> 核心结论是——**「生产测试」不是一个动作，而是横跨发布链路三个阶段的成套技术**，因此必须先拆开讨论，不能混为一谈。
>
> 注：原文明确说明本报告篇幅不允许深入该话题，作者另有专门博文展开（本笔记不补写该博文内容）。

#### 3.3.3 生产测试的硬约束：必须能「监控这场测试」（p15）

> [!note] 核心考点：两个必要条件（因果链）
> 前提事实：**不测量被测系统在生产中的表现，就不可能做生产测试**（impossible to do so without measuring how the system under test is performing in production）。
> 并且：**需要时能够中止测试**（testing be halted if the need arises）。
>
> 因此，只有在具备以下两点时，才能在生产中测试：
> 1. **一个关于被测系统行为的快速反馈回路**（a quick feedback loop about the behavior of the system under test）
> 2. **能够监视系统关键性能指标（KPI）变化的能力**（the ability to be on the lookout for changes to key performance indicators of the system）

| 服务类型 | 要盯住什么 |
|---|---|
| **HTTP 服务** | **error rate** 与**关键端点的 latencies** |
| **面向用户的服务**（额外） | **用户参与度（user engagement）的变化** |

> [!note] 一句话收束
> *"testing in production essentially means **proactively 'monitoring' the test that's happening in production**."*
> —— 生产测试，本质上就是**主动地「监控」正在生产环境中发生的那场测试**。

> [!question] 自测
> 如果你的服务要做灰度发布，你的「中止开关」依赖哪两个指标？为什么必须先有快速反馈回路才敢做？

### 3.4 Conclusion（p15-16）

> [!note] 三条结论（原文逐句）
> 1. 生产测试**看似令人生畏**，似乎**超出多数工程组织的 pay grade（能力/职级范围）**。
> 2. 生产测试的目标**不是消除一切系统失败**；它也**不是免费得到的**（not something one gets for free）。
> 3. **虽不容易、也不无风险，但严谨地（meticulously）开展，能极大增强对复杂分布式系统可靠性的信心。**

> [!question] 第三章自测
> 1. Coding for failure 的三件事？
> 2. Operational semantics 清单里，与「优雅退出」直接相关的两项是什么？
> 3. pgbouncer 默认连接复用策略是什么？Consul 客户端默认读一致性是什么？
> 4. Dijkstra 那句话的原文？
> 5. 「测试错误处理代码可预防 X% 灾难性故障」，X = ?
> 6. 生产测试的四个前提？三阶段是哪三阶段？

---

## 第 4 章 The Three Pillars of Observability（p17-28）

> [!abstract] 本章主线（全书篇幅最长、考点最密的一章）
> **日志（event logs）、**指标**（metrics）、**链路追踪**（traces）** 常被称为可观测性的三大支柱。
> 前提仍然成立：**仅仅拥有它们并不必然让系统更可观测**；但如果**理解得好**，它们是解锁「构建更好系统」能力的强大工具。
>
> 本章的三条暗线：
> 1. **作用域不同**：logs/metrics 是 **system-scoped**，trace 是 **request-scoped**。
> 2. **成本模型不同**：logs 成本随流量**线性增长**；metrics 成本**基本恒定**（只随 label 组合增长）；trace 靠**重度采样**压成本。
> 3. **必须互相关联**：三者 semantically linked，才能从 metric 点进 trace、从 trace 反推 ratios。

### 4.1 引言（p17）

> [!note] 原文两句
> - Logs、metrics 和 traces 通常被称为**可观测性的三大支柱（three pillars of observability）**。
> - 虽然 plainly having access to 它们**并不必然**让系统更可观测，但它们是强大的工具，**if understood well**，能解锁构建更好系统的能力。

> [!tip] 复习顺序建议
> 按 **Logs（p17-21）→ Metrics（p21-23）→ Tracing（p24-26）→ Challenges of Tracing（p27-28）** 读，
> 每读完一根支柱就问自己：**它的作用域是什么？成本随什么增长？它回答不了什么问题？**（第三个问题的答案永远是下一根支柱。）

### 4.2 Event Logs（p17-21）

> [!note] 核心定义
> **Event log = an immutable, timestamped record of discrete events that happened over time.**
> （事件日志是**不可变的、带时间戳的**离散事件记录，记录随时间发生的事情。）

> [!note] 三种形式，本质相同：**一个时间戳 + 一份上下文 payload**

| 形式 | 说明 | 原文给出的例子 |
|---|---|---|
| **Plaintext** | 日志可能是**自由格式文本**；**也是最常见的日志格式** | — |
| **Structured** | 近来被广泛提倡与鼓吹（much evangelized and advocated for）；**通常以 JSON 格式发出** | JSON |
| **Binary** | 二进制编码 | **Protobuf** 格式的日志、**MySQL binlogs**（用于复制与 point-in-time recovery）、**systemd journal** 日志、**pflog** 格式（BSD 防火墙 **pf** 使用，常作为 **tcpdump** 的前端） |

> [!note] 为什么日志不可替代（定位句）
> 调试**罕见或低频**的系统病态，往往需要在**非常细的粒度**上调试。
> 事件日志尤其擅长：提供有价值的洞察 + **充分的上下文**，进入 **averages 与 percentiles 不会暴露的长尾（long tail）**。
> 因此，事件日志**特别有助于发现分布式系统组件表现出的 emergent（涌现的）与不可预测的行为**。

> [!note] 为什么日志又不够（三步推理）
> 1. 复杂分布式系统中的失败**很少**因为某个特定组件中的某个特定事件而发生；通常涉及**高度互连的组件图**上各种可能的触发器。
> 2. 仅仅查看某系统在某时刻发生的**离散事件**，无法判定所有这些触发器。
> 3. 要锁定不同的触发器，需要能够：
>    - ① 从**某个特定系统中由高层指标或日志事件定位的症状**开始；
>    - ② **推断分布式架构中不同组件之间的请求生命周期**；
>    - ③ **迭代地对系统各部分之间的交互提出问题**。
>
> 补充一层：除了推断**请求**在其生命周期内（通常很短）的命运，还需要能推断**系统整体**的命运——后者是在**比单个请求生命周期长几个数量级（orders of magnitudes）**的时长上度量的。

> [!note] 关键抽象关系（必考）
> *"Traces and metrics are an abstraction built on top of logs that pre-process and encode information along **two orthogonal axes**, one being **request-centric (trace)**, the other being **system-centric (metric)**."*
>
> | 支柱 | 抽象自 | 编码轴 | 作用域 |
> |---|---|---|---|
> | **Trace** | logs | **request-centric**（以请求为中心） | 请求 |
> | **Metric** | logs | **system-centric**（以系统为中心） | 系统 |

#### 4.2.1 The Pros and Cons of Logs（p18-19）

> [!note] 优点（5 条，原文集中在一页）

| # | 优点 | 原文依据 |
|---|---|---|
| 1 | **最容易生成**（by far, the easiest to generate） | 一条 log 就是**一个字符串 / 一个 JSON blob / 一组带类型 key-value pairs**，任何数据都能表示成一行日志 |
| 2 | **生态齐备** | 大多数**语言、应用框架、库**自带日志支持 |
| 3 | **最容易插桩** | 加一行日志**和加一条 print 语句一样微不足道**（as trivial as adding a print statement） |
| 4 | **细粒度 + 丰富本地上下文** | 在暴露 highly granular information pregnant with rich local context 上表现极好 |
| 5 | **有前提** | 上述优点的前提是：**搜索空间局限在单个服务内发生的事件**（so long as the search space is localized to events that occurred in a single service） |

> [!warning] 缺点（4 条，*> [!warning]* 全部是考点）

| # | 缺点 | 原文细节 |
|---|---|---|
| 1 | **日志库性能特质差强人意** | *"the performance idiosyncrasies of various popular logging libraries leave a lot to be desired"*。高性能日志库**分配极少（甚至不分配）且极快**；但**许多语言与框架的「默认」日志库不是最好的** → 整个应用**因日志开销而易受次优性能影响** |
| 2 | **日志会丢** | 除非使用 **RELP** 之类的协议保证可靠投递。*This becomes especially important when log data is used for **billing or payment purposes**.*（日志用于计费/支付时尤其关键） |
| 3 | **过度日志会拖垮性能** | 除非日志库能**动态采样（dynamically sample）**，否则 logging excessively 会整体上对应用性能产生不利影响 |
| 4 | **同步写盘会阻塞请求** | 当**日志不是异步的**、且在把日志行写到**磁盘或 stdout** 时**阻塞了请求处理**，问题会被**加剧（exacerbated）** |

> [!question] 自测
> 为什么「日志用于计费」会引出 RELP？为什么监控/调试场景通常又不值得上 RELP？（答案在下一节）

#### 4.2.2 RELP Isn't a Silver Bullet（p19，原文侧栏）

> [!note] RELP 机制（4 点）
> 1. RELP 使用 **command-response model**；command 与 response 合称为一个 **RELP transaction**。
> 2. **RELP client** 发出 commands，**RELP server** 响应这些 commands。
> 3. RELP server 被设计为 **throttle（节制）未完成的命令数量**，以**节约资源**。
> 4. 因此，选用 RELP = **选择施加背压**，并在 **server 处理不够快时阻塞生产者（block the producers）**。

> [!warning] 易错点：RELP 的代价是「把背压传导给业务线程」
> 结论句：虽然「**每一行日志都关键**」或「**法律上要求审计**」的场景可能需要这种严格要求，但
> **"monitoring and debugging rarely, if ever, calls for such strict guarantees and the attendant complexity."**
> —— 监控与调试**几乎从不**需要这种严格保证及其**伴随的复杂度**。
>
> 反直觉点：RELP 换来「不丢日志」，代价是**让日志系统成为一个可以对业务施加反压的组件**——这与第 2 章「backpressure 是优雅降级手段」形成呼应，但用在日志上通常得不偿失。

#### 4.2.3 To Sample, or Not To Sample?（p19-20）

> [!note] 采样的定义与期望
> 针对日志成本开销，**常被提出的解药是「智能采样」（sample intelligently）**。
> **采样** = 从生成的事件日志**总体**中挑出**一小部分**来处理与存储；
> 期望这一小子集是系统生成事件全体的 **microcosm（缩影）**。

> [!warning] 采样的三个问题（必考）
> 1. **有效性依赖采样键**：*"the efficacy of the sampled dataset is contingent on the chosen **keys or features** of the dataset based on which the sampling decision is made."*
> 2. **需要动态采样**：对多数在线服务，必须决定如何**动态采样**，使**采样率根据入口流量的形状自我调节（self-adjusting based on the shape of the incoming traffic）**。
> 3. **采样本身可能很贵**：许多**延迟敏感系统**对「用于发出可观测性数据的 **CPU 时间**」有**严格上限**；在这类场景下，**采样可能在计算上很昂贵（computationally expensive）**。

> [!info] 提及但未展开
> 谈采样不能不提**概率数据结构（probabilistic data structures）**——能够存储**整个数据集的摘要**。
> 深入讨论超出本报告范围（原文指向其他 O'Reilly 资源）。

> [!note] 日志管线的处理侧与存储侧瓶颈（原文逐段，建议背下来当设计检查表）

| 环节 | 工具 / 组件 | 原文点出的瓶颈 |
|---|---|---|
| 处理（processing） | 原始日志几乎总先被 **Logstash、fluentd、Scribe、Heka** 规范化、过滤、处理 | — |
| 缓冲（buffering） | 大流量时日志可能需要在 **Kafka** 之类的 broker 中**进一步缓冲**，才能被 Logstash 处理 | — |
| 持久化（persistence） | 落到 **Elasticsearch** 或 **BigQuery** 之类的存储 | 托管方案如 **BigQuery 有不能超出的配额（quotas）** |
| 存储侧运维 | Elasticsearch | *"running it carries a **real operational cost**"* |
| 索引吞吐 | Elasticsearch | **典型故障表象**：Kibana 图上出现**陡降的斜率**，**不是因为流量下降，而是因为 Elasticsearch 跟不上被灌入的海量数据的索引** |
| 可用性 | Kibana UI | *"no one I know of seems to have **fully figured out how to use Kibana's UI**, let alone enjoy using it."* |

> [!warning] 易错点：Kibana 图「陡降」≠ 流量下降
> 这是日志体系最经典的误判：**索引跟不上 → 图上看起来像业务跌零**。
> 排查动作：先看 ES 的索引延迟/拒绝率，再看业务指标，不要反过来。

#### 4.2.4 Logging as a Stream Processing Problem（p20-21）

> [!abstract] 本节的核心洞察
> **业务分析问题 与 调试问题 在结构上同构**——因此**分析工具可以被改造用于可观测性**。
> 而要让日志处理扛住大数据量，出路是：**把它当作流处理问题，用最小索引（minimal indexing）**。

> [!note] 同构性论证（原文给的两组对照查询）

| 视角 | 查询（原文原样） |
|---|---|
| **业务重要性** | *"Filter to outlier countries from where users viewed this article fewer than 100 times in total."* |
| **调试视角** | *"Filter to outlier page loads that performed more than 100 database queries."*<br>*"Show me only page loads from France that took more than 10 seconds to load."* |

> [!note] 为什么能通用
> - 这两个查询**都由 events 支撑**；**events 是结构化的（可选带类型的）key-value pairs**。
> - 把**业务信息**与**请求生命周期信息**（timers、durations 等）**联姻（marrying）**，就能把分析工具**改造（repurpose）**用于可观测性目的。
> - 日志处理**恰好符合 OLAP（Online Analytics Processing）的场景**。
> - 从 OLAP 系统派生的信息，与为**调试 / 性能分析 / 系统边缘异常检测**派生的信息**差别不大**。

> [!note] 核心方案：把日志处理当流处理，用**最小索引**
> *"One way to circumvent the issue with **ingest delay in Elasticsearch**—or **indexing-based stores in general**—is by treating log processing as a **stream processing problem** to deal with large data volumes by using **minimal indexing**."*

**方案 A：Kafka + KSQL**

| 要点 | 内容 |
|---|---|
| 基础设施前提 | 大多数分析管线**已用 Kafka 作为事件总线** |
| 做法 | 把**富化后（enriched）的事件数据**发到 Kafka → 用 **KSQL**（Kafka 的**流式 SQL 引擎**）在流上**实时搜索** |
| 额外收益 1 | 用**额外的 timing 及其他可观测性所需元数据**富化进入 Kafka 的业务事件，有助于**复用现有流处理基础设施** |
| 额外收益 2 | 这些数据**可以定期从 Kafka log 中过期**。调试所需的事件数据**大多只在事件生成后相对短的一段时间内有价值**，不同于被 **ETL job** 评估并持久化的业务中心信息 |
| 前提与警告 | 这**只有在 Kafka 已是组织不可或缺的组成部分时才合理**。**纯粹为了实时日志分析而引入 Kafka 有点 overkill**，尤其在**非 JVM 商店且没有显著 JVM 运维专长**的情况下 |

**方案 B：Humio（托管 + 本地部署）**

| 要点 | 内容 |
|---|---|
| 定位 | 把**日志处理当作流处理问题**的解决方案 |
| 摄入 | 日志数据可**从每台机器直接流入** Humio，**无需任何预聚合（without any pre-aggregation）** |
| 存储 | 用**复杂的压缩算法**有效压缩与检索日志数据 |
| 查询 | **不是 a priori（预先）索引**，而是允许对事件流数据做**实时复杂查询** |
| 格式 | **支持基于文本的日志**（绝大多数开发者习惯 grep 的格式）；**ad hoc schema on reads** 让用户可**迭代地、交互式地**查询日志数据 |

**方案 C：Honeycomb（托管）**

| 要点 | 内容 |
|---|---|
| 血统 | 基于 **Facebook 的 Scuba** |
| 立场 | 采取 **opinionated（有明确主张的）**立场：**只接受结构化事件** |
| 能力 | 支持**读时聚合（read-time aggregation）**，以及对**数百万事件**的**极快实时查询** |

> [!info] 三方案横向对比（本表为按原文要点整理）

| 维度 | Elasticsearch + Kibana | Kafka + KSQL | Humio | Honeycomb |
|---|---|---|---|---|
| 索引策略 | **重索引**（a priori indexing） | **最小索引**（流式） | **非预索引** + 压缩 | **结构化事件**，读时聚合 |
| 主要痛点 | **摄入延迟**导致图线失真；运维成本高；UI 难用 | 需要 Kafka 已存在；**非 JVM 团队 overkill** | 商业方案 | 商业方案；只收结构化事件 |
| 数据保留 | 受存储成本约束 | 可**定期从 Kafka log 过期**，天然短期 | 压缩后长期 | — |
| 查询形态 | 搜索 | **流式 SQL（KSQL）** | 文本 + ad hoc schema on read | 结构化事件实时查询 |

> [!warning] 阅读立场的显式提示（重要）
> 本书版权页（p4 / PDF p10）明确声明：*"This work is part of a collaboration between O'Reilly and **Humio**. See our statement of editorial independence."*
> 因此上文中对 **Humio** 的介绍性段落带有**合作关系背景**，复习时应把它当作**「方案之一」**而非「作者中立评测的结论」；而对 **Elasticsearch/Kibana** 的批评（陡降曲线、UI 难用）同样需要带着这一背景去读。原文并未给出任何基准测试数据，本笔记亦不代为补充。

### 4.3 Metrics（p21-23）

> [!note] 核心定义与四条推论
> **Metrics are a numeric representation of data measured over intervals of time.**
> （指标是在**时间区间上**测量的数据的**数值表示**。）

| # | 推论 | 原文依据 |
|---|---|---|
| 1 | 能**预测** | metrics 可利用**数学建模与预测**的力量，推导系统在当前与**未来**时间区间上的行为知识 |
| 2 | **存得久、查得快** | 数字针对**存储、处理、压缩、检索**做了优化 → 支持**更长的数据保留**与**更便捷的查询** |
| 3 | **适合画仪表盘** | 完美适合构建**反映历史趋势的 dashboards** |
| 4 | **可降分辨率** | 允许**逐步降低数据分辨率（gradual reduction of data resolution）**：过一段时间后，数据可聚合为**每日或每周频率** |

#### 4.3.1 The Anatomy of a Modern Metric（p21-22）

> [!note] 问题：老式指标标识方式不利于探索
> 历史时间序列数据库最大的缺点之一：**指标的标识（identification）方式不利于探索性分析或过滤**。
> 尤其受伤的是：**层次化指标模型（hierarchical metric model）+ 缺少 tags/labels**（原文点名**老版本 Graphite**）。

> [!note] 现代做法（Prometheus / 新版 Graphite）
> 每个时间序列 = **metric name + 额外的 key-value pairs（称为 labels）** → 数据模型具有**高度的维度性（high degree of dimensionality）**。

> [!info] 建议复习原书图表：p22 - Figure 4-1（A Prometheus metric sample）
> 一句话概括：该图展示一个 Prometheus 时间序列由 **metric name + labels** 共同标识，序列中实际存储的数据单元叫 **sample**；
> 核心结论是——**sample = float64 值 + 毫秒精度时间戳**，且**指标不可变**：改名或增删 label 都会**产生一条新的时间序列**。

> [!warning] 易错点（必考）：Prometheus 指标是**不可变的**
> *"metrics in Prometheus are immutable. Changing the name of the metric or adding or removing a label will result in a **new time series**."*
>
> 实践含义（原文未展开，属直接推论，标注为推论）：
> - 给指标**加 label** 不是「给同一条线加个维度」，而是**推倒重来一条新线**——历史数据不会继承；
> - label 集合是**时间序列身份的一部分**，改动前要评估**时间序列 churn**。

> [!tip] 补充示例（本书未给代码；以下为 Prometheus 暴露格式的 sample 形态，用于对齐 Figure 4-1）
> ```text
> # HELP http_requests_total Total HTTP requests served
> # TYPE http_requests_total counter
> http_requests_total{job="checkout",instance="10.0.0.1:8080",status="200"} 1027 1526576000000
> └── metric name ──┘└──────────────── labels（key=value 对） ──────────────┘ └value┘ └ms 时间戳┘
>                                                                              float64
> ```
> 对应 PromQL 中的瞬时向量选择（同一 metric name + labels 才能选中同一条序列）：
> ```promql
> http_requests_total{job="checkout",status="200"}
> ```

#### 4.3.2 Advantages of Metrics over Event Logs（p22-23）

> [!note] 第一优势：成本模型（本章最核心的对比）
> *"unlike log generation and storage, **metrics transfer and storage has a constant overhead**."*
>
> | 对比项 | Logs | Metrics |
> |---|---|---|
> | 成本随用户流量 | **同步增长**（in lockstep with user traffic） | **不随流量显著增长** |
> | 流量增加时的表现 | 磁盘利用率 ↑、处理复杂度 ↑、可视化速度 ↓、运维成本 ↑ | **不会显著增加**这些 |
> | 成本随什么增长 | 事件数量（≈ 流量） | **label 值的排列组合**（更多主机/容器启动、新服务加入、现有服务插桩更多） |
> | 缓解手段 | 采样（且采样本身可能很贵） | **客户端侧聚合（client-side aggregation）**可确保 metric 流量**不与用户流量成比例增长** |

> [!note] 客户端聚合 vs statsd（原文侧栏，含具体机制对比）
> - **Prometheus 客户端库**：在**进程内（in-process）聚合**时间序列 samples，并在**成功 scrape 时**提交给 Prometheus server（**默认每几秒一次，可配置**）。
> - **statsd 客户端**：**每记录一次 metric 就发一个 UDP 包**给 statsd daemon → *"resulting in a **directly proportional increase** in the number of metrics being submitted to statsd compared to the traffic being reported on!"*
>
> 结论：**statsd 的指标上报量与被上报流量成正比；Prometheus 的进程内聚合打破了这一正比关系。**

> [!note] 其余优势
> 1. **适合数学变换**：metrics 一旦收集，更适合做**数学、概率与统计**变换——**sampling、aggregation、summarization、correlation** → 更适合**报告系统整体健康**。
> 2. **更适合触发告警**：对**内存中的时间序列数据库**跑查询，比对 **Elasticsearch 这类分布式系统**跑查询、再聚合结果、再决定是否告警，**远更高效也更可靠**。
> 3. 关于「内存结构化事件告警」的权衡：严格只查内存中结构化事件数据的系统**可能比 Elasticsearch 便宜一点**；但缺点是——运行一个**大型集群化内存数据库**（即使开源）的**运维开销**，对多数组织**不值得**，尤其当**有更容易的方式派生同样可行动的告警**时。*Metrics are best suited to furnish this information.*

#### 4.3.3 The Drawbacks of Metrics（p23）

> [!warning] 最大缺点：**system-scoped**
> *"The biggest drawback with both application logs and application metrics is that they are **system scoped**, making it hard to understand anything else other than what's happening inside a particular system."*
>
> 原文推论链：
> 1. metrics **也可以**是 request scoped，但**伴随 label fan-out（标签扇出）的相应增加** → **metric 存储增加**。
> 2. **没有 fancy joins 的日志**，单行不能给出「请求跨系统各组件发生了什么」的多少信息。
> 3. 虽然**可以**构建跨**地址空间或 RPC 边界**关联 metrics 与 logs 的系统，但这类系统**要求 metric 携带一个 UID 作为 label**。
> 4. **使用 UID 这类高基数（high cardinality）值作为 metric label 会压垮（overwhelm）时间序列数据库。**
> 5. 尽管**新的 Prometheus 存储引擎**已针对**时间序列 churn** 做过优化，**更长时间范围的查询仍然会慢**。
> 6. *"Prometheus was just an example. **All popular existing time-series database solutions suffer performance under high cardinality labeling.**"*

> [!note] 定义（复习用）
> **基数（cardinality）** = 指标 label 取值组合的数量。把 **UID / trace_id / user_id** 这类高基数值放进 label，会让时间序列数量爆炸 → 这就是 **基数爆炸**。

> [!warning] 易错点：别把「请求维度」塞进 metric label
> 想在指标里看「单个请求发生了什么」→ 必然引入 UID label → 基数爆炸。
> 正确做法（下一节给出）：**用 trace 承载请求维度**，metric 只承载聚合维度。

> [!note] 承上启下（原文收尾句）
> *"logs and metrics give us complete omniscience into a **silo**, but nothing more."*
> —— 日志与指标让我们对**一个筒仓（silo）**完全全知，但**仅此而已**。
> 它们**不足以理解穿越多个系统的请求的生命周期**；**分布式追踪**正是解决这一问题的技术。

> [!tip] 补充示例（本书未给代码；以下为「不该做 vs 该做」的对照，用于固化 4.3.3）
> ```promql
> # ❌ 不该做：把 user_id 当 label（基数爆炸）
> http_request_duration_seconds_sum{user_id="u_8f3a..."}
>
> # ✅ 该做：指标只保留低基数维度（服务、路由、状态码）
> http_request_duration_seconds_bucket{job="checkout",route="/pay",status="200"}
>
> # ✅ 请求维度交给 trace：用 trace_id 在追踪系统里查单次请求
> #    （trace_id 不作为 metric label，而是作为日志/追踪字段）
> ```

### 4.4 Tracing（p24-26）

> [!note] 核心定义
> **A trace is a representation of a series of causally related distributed events that encode the end-to-end request flow through a distributed system.**
> （trace 是**一系列因果相关的分布式事件**的表示，编码了请求**端到端**流经分布式系统的流程。）

> [!note] 关键性质（5 条）
> 1. **Traces 是 logs 的一种表示**：*"Traces are a representation of logs; the data structure of traces looks almost like that of an event log."*
> 2. **单条 trace 给两类可见性**：
>    - **路径（path）**：让工程师与 SRE 理解**请求路径中涉及的不同服务**；
>    - **结构（structure）**：帮助理解请求执行中**异步性的接合点（junctures）与影响（effects）**。
> 3. **适用范围大于微服务**：虽然讨论常围绕微服务环境，但公平地说——**任何足够复杂、以非平凡（nontrivial）方式争用网络 / 磁盘 / 互斥锁（mutex）等资源的应用**，都能从 tracing 中受益。
> 4. **数据结构**：一个 trace 是 **spans 的有向无环图（DAG，directed acyclic graph）**，spans 之间的边称为 **references**。
> 5. **因果性**：traces 用来识别**每一层完成的工作量**，同时用 **happens-before 语义**保持因果性。

> [!note] 插桩点：要识别哪些点？（两级清单）
> 基本思想很直接 —— 在**应用、代理（proxy）、框架、库、运行时（runtime）、中间件**以及请求路径上的**任何其他东西**中，识别代表以下内容的特定点（**函数调用 / RPC 边界 / 并发段**，如 threads、continuations、queues）：
> 1. **Forks in execution flow**（执行流中的分叉）：**OS thread** 或 **green thread**
> 2. **A hop or a fan out across network or process boundaries**（跨网络或进程边界的一跳或扇出）

> [!info] 建议复习原书图表：p24 - Figure 4-2（A sample request flow diagram）
> 一句话概括：该图画出**单个请求**在分布式系统中经过的各服务与跳转；
> 核心结论是——**要理解请求，就必须先把它经过的「跳」显式建模出来**，这是 trace 的输入。

> [!info] 建议复习原书图表：p25 - Figure 4-3（请求生命周期中触及的各组件，表示为 DAG）
> 一句话概括：该图把 Figure 4-2 的请求流抽象成 **spans 组成的 DAG**；
> 核心结论是——**trace 不是线性链表而是 DAG**，因为存在**扇出与异步**，spans 之间靠 **references（边）** 表达**happens-before 因果关系**。

> [!info] 建议复习原书图表：p26 - Figure 4-4（A trace represented as spans: span A is the root span, span B is a child of span A）
> 一句话概括：该图给出 span 的父子结构（A 是 root span，B 是 A 的 child）；
> 核心结论是——**从 span 树/DAG 的耗时分布可以直接定位瓶颈所在的那一次交互**（原文示例：**service C 与 service D 之间的交互耗时最长**）。

> [!note] Trace 的完整生命周期（6 步，按原文顺序）
> 1. 请求开始时，被分配一个**全局唯一 ID（globally unique ID）**。
> 2. 该 ID **沿请求路径传播**，使**每个插桩点都能插入或富化元数据**，再把 ID 传给请求**蜿蜒流程中的下一跳**。
> 3. 流程中的**每一跳被表示为一个 span**（Figure 4-4）。
> 4. 当执行流到达某个服务的插桩点时，**发出一条记录（record）及元数据**。
> 5. 这些记录**通常异步写盘**，然后**带外（out of band）**提交给 **collector**。
> 6. collector 根据系统不同部分发出的不同记录**重建执行流**；收集并重建（同时**保持因果性**）用于**回顾性分析与排障**。

> [!note] Tracing 的价值与用例
> - **价值定位**：*"Traces, as such, largely help one understand the **which** and sometimes even the **why**."*
>   （例如：系统哪个组件在请求生命周期中**甚至被触及**并**在拖慢响应**？）
> - **最重要**：理解整个请求生命周期，使得**调试跨多服务的请求**成为可能，以**定位延迟增加或资源利用率的来源**。
> - **用例清单**（原文点名）：① **服务间依赖分析（inter-service dependency analysis）**；② **分布式 profiling**；③ **调试稳态问题（steady-state problems）**；此外还能帮助 ④ **chargeback（计费/成本归属）** 与 ⑤ **容量规划（capacity planning）**。

> [!note] 生态（原文点名的三个名字）
> - **Zipkin** 与 **Jaeger**：**两个最流行的**、**OpenTracing 兼容的开源分布式追踪方案**。
> - **OpenTracing**：**厂商中立的规范（vendor-neutral spec）**，以及面向分布式追踪 API 的**插桩库**。

> [!tip] 补充示例（本书未给代码；以下为 trace context 传播的最小形态，用于固化「ID 沿路径传播」）
> ```text
> # 请求进入 service A，生成全局唯一 trace_id 与根 span
> X-B3-TraceId: 463ac35c9f6413ad48485a3953aa612b
> X-B3-SpanId:  a2fb865d1e4a5c8e      # 当前 span（root）
> X-B3-Sampled: 1
>
> # A 调用 service B 时，透传同一个 TraceId，新建子 span，ParentSpanId 指向 A 的 span
> X-B3-TraceId: 463ac35c9f6413ad48485a3953aa612b   # 不变 → 才能跨服务拼成一条 trace
> X-B3-SpanId:  b7c1f0a2d3e45678                   # B 自己的 span
> X-B3-ParentSpanId: a2fb865d1e4a5c8e              # 父 = A 的 span → 构成 DAG 的一条 reference
> ```
> 对应现代 W3C Trace Context 的等价头：`traceparent: 00-<trace-id>-<span-id>-01`。
> 注意：这些具体头部名（B3 / W3C）**本书未提及**，属后续生态演进，此处仅作对照记忆。

### 4.5 The Challenges of Tracing（p27-28）

> [!abstract] 本节主线
> Tracing **改造（retrofit）现有基础设施最难**，因为它要求**请求路径上的每个组件都被改造以传播追踪信息**。
> 三大难题：**全链路改造**、**第三方框架/多语言插桩**、**采样策略选择**。出路：**服务网格**。

> [!note] 难题 1：全链路改造，以及「缺口」的两派观点
> *"for tracing to be truly effective, **every component in the path of a request needs to be modified to propagate tracing information**."*
>
> 关于「请求流中出现缺口（gaps）」，取决于你问谁：
>
> | 立场 | 观点 | 理由 |
> |---|---|---|
> | **乐观派** | 有缺口**并不超过其缺点**（doesn't outweigh the cons） | **渐进式加 tracing 好过完全没有**；部分 tracing 能从**战争迷雾（fog of war）中挖出知识碎片（nuggets of knowledge）** |
> | **悲观派** | 这些缺口是**盲点（blind spots），让调试更难** | 缺失链路处的延迟无法归因 |

> [!note] 难题 2：插桩不只是「自己写的代码」
> - **光开发者给自己的代码插桩是不够的**；现实中**大量应用使用开源框架或库构建**，这些可能需要**额外插桩**。
> - 在 **polyglot（多语言）架构**的地方尤其具有挑战性，因为**每种语言、框架和线协议（wire protocol）**具有**截然不同的并发模式与保证**，都需要**协作（cooperate）**。
> - 事实结论：*"tracing is most successfully deployed in organizations that use a **core set of languages and frameworks uniformly across the company**."*
>   （**全公司统一使用一组核心语言与框架**的组织，tracing 部署最成功。）

> [!note] 难题 3：采样（tracing 的成本控制）
> tracing 的成本**不像 logging 那样灾难性**，主要因为 **traces 几乎总是被重度采样（sampled heavily）** 以降低**运行时开销**与**存储成本**。
>
> 采样决策可以在三个时机做出（**各有优劣，甚至可能想全用上**）：
>
> | # | 时机 | 原文表述 | 取舍要点（按原文要点整理） |
> |---|---|---|---|
> | 1 | **请求开始时**（在任何 trace 生成之前） | *At the start of a request before any traces are generated* | 决策最早、开销最小；但**无法知道这次请求是否会变慢/出错**，可能漏掉关键样本 |
> | 2 | **结束时**（在所有参与系统记录完整个请求执行过程的 traces 之后） | *At the end, after all participating systems have recorded the traces for the entire course of the request execution* | 可以**按结果筛选**（如只保留出错/慢请求）；但要先把全量数据记下来再决定丢弃 |
> | 3 | **中途**（此时只有下游服务会报告 trace） | *Midway through the request flow, when only downstream services would then report the trace* | 折中：**上游未采样、下游被采样** → 只能拿到部分链路 |
>
> 原文明确：*"All approaches have their own pros and cons, and one might even want to use them all."*

> [!question] 自测
> 为什么「尾采样（第 2 种）」能更容易抓到「出错的请求」，而「头采样（第 1 种）」抓不到？代价分别是什么？

#### 4.5.1 Service Meshes: A New Hope for the Future?（p27-28）

> [!note] 核心结论
> 虽然 tracing 一直难以实现，**服务网格（service mesh）的兴起让集成 tracing 功能变得几乎不费力气（almost effortless）**。

| 要点 | 内容 |
|---|---|
| 实现位置 | 服务网格的**数据平面（data planes）**在**代理层（proxy level）**实现 **tracing 与 stats 收集** |
| 带来的好处 | 可以把**单个服务当作黑盒（blackboxes）**，同时仍能对整个网格获得**统一而彻底的（uniform and thorough）可见性** |
| 应用侧仍需做的事 | **属于网格的应用仍需转发 headers 到网格中的下一跳** |
| 应用侧**不需要**做的事 | **不需要额外插桩（no additional instrumentation is necessary）** |
| 真实案例 | **Lyft** 著名地通过采用服务网格模式，为其**每一个服务**获得了 tracing 支持；**应用层唯一需要的改动是转发某些 headers** |
| 适用场景 | 对**以最少代码改动把 tracing 改造进现有基础设施**极其有用 |

> [!warning] 易错点：「不需要插桩」≠「什么都不用改」
> 原文两处必须一起读：**应用仍需转发 headers**（否则链路断开）；只是**不需要额外插桩代码**。
> 这正是 4.5 开头「缺口是盲点」的直接解法：agent/sidecar 负责发 span，应用只负责**透传上下文**。

### 4.6 Conclusion（p28）

> [!note] 核心结论：三者互补 + 具体放置规则
> *"Logs, metrics, and traces serve their own unique purpose and are **complementary**. In unison, they provide **maximum visibility** into the behavior of distributed systems."*

**放置规则（原文给的两条，最具操作性）**：

| 位置 | 放什么 |
|---|---|
| 请求的**每个主要入口与出口点** | **一个 counter + 一条 log** |
| 请求的**每个决策点（decision point）** | **一条 log + 一个 trace** |

**语义关联（semantically linked）带来的调试能力**：

1. **通过读一条 trace 重建代码路径（codepath）**；
2. **从代码路径中的任意一点派生 request 或 error ratios**。

> [!note] 最终图景：exemplar 关联
> *"Sampling **exemplars** of traces or events and correlating to metrics unlocks the ability to **click through a metric, see examples of traces, and inspect the request flow through various systems**."*
>
> 三步走：**metric（发现异常）→ trace 样例（定位请求）→ 请求流经各系统的详细流程（定位根因）**。
> 从**不同可观测性信号的组合**中获得的这种洞察，**成为真正能够调试分布式系统的必备条件（must-have）**。

> [!warning] 原文笔误标注
> 第 4 章 Conclusion（p28）原文写作 *"To **dervive** request or error ratios from any single point in the codepath"* —— **`dervive` 应为 `derive`**（拼写笔误），语义为「从代码路径中的任一点派生请求率或错误率」。本笔记按 `derive` 理解。

> [!question] 第四章自测
> 1. Event log 的三种形式各举一个例子？
> 2. 日志的 4 个缺点？RELP 的代价是什么？
> 3. 采样的三个问题？
> 4. Kibana 上出现「陡降」最常见的原因是什么？
> 5. Prometheus 的 sample 由什么组成？指标不可变意味着什么？
> 6. metrics 相比 logs 的成本模型差异？Prometheus 客户端聚合 vs statsd 的差别？
> 7. 高基数 label 会带来什么？举例说明什么不该放 label。
> 8. trace 的 DAG 中，边叫什么？用什么语义保持因果？
> 9. tracing 的三种采样时机？
> 10. 服务网格让应用侧还剩下哪一件事必须做？

---

## 第 5 章 Conclusion（p29）

> [!abstract] 本章主线
> 可观测性的终点不在工具，而在**文化与反馈**：以事实与反馈为基础的工程文化；**按自己服务的需求选择自己的可观测性目标**。

> [!quote] 核心引用（Brian Knox，DigitalOcean Observability 团队负责人）
> **"The goal of an Observability team is not to collect logs, metrics, or traces. It is to build a culture of engineering based on facts and feedback, and then spread that culture within the broader organization."**
> （可观测性团队的目标**不是收集**日志、指标或追踪，而是**建立一种基于事实与反馈的工程文化**，并把这种文化传播到更广阔的组织中。）

> [!note] 由引用推出的三条
> 1. 可观测性本身**不在于** logs / metrics / traces，而在于**调试时以数据为驱动（being data driven during debugging）**，并**用反馈来迭代改进产品**。
> 2. 系统可观测性的价值**主要源于**从中派生的**业务价值与组织价值**。
> 3. 能够快速调试与诊断生产问题：① 带来**出色的终端用户体验**；② 为服务的**人道且可持续的可运维性（humane and sustainable operability）**——**包括 on-call 体验**——铺平道路。

> [!warning] 全书最后一句硬结论（必考）
> **"A sustainable on-call is possible only if the engineers building the system place primacy on designing reliability into a system. Reliability isn't birthed in an on-call shift."**
>
> —— 可持续的 on-call **只有在**构建系统的工程师**把「把可靠性设计进系统」放在首位**时才可能。
> **可靠性不是诞生于 on-call 值班中的。**

> [!note] 可观测性不是绝对值（选型建议）
> | 组织类型 | 需要什么 | 原文表述 |
> |---|---|---|
> | **许多、甚至大多数企业** | 一套**良好的告警策略** + 基于**时间序列的「监控」** | *"probably all that's required to be able to deliver on these goals"* |
> | **另一些企业** | 能够调试**大海捞针（needle-in-a-haystack）类型**的问题 | *"might be what's needed to generate the most value"* |
>
> 结论：*"Observability, as such, **isn't an absolute**. Pick your own observability target based on the requirements of your services."*
> —— **可观测性不是绝对值。根据自己服务的需求选择自己的可观测性目标。**

> [!tip] 如何落地这句「选目标」
> 把它翻译成三个可执行的问题：
> 1. 我们的**主要失败模式**是「可预测的、会重复出现的」还是「涌现的、从未见过的」？→ 前者买监控，后者买可观测性。
> 2. 我们的**主要成本**是「快速止损」还是「定位根因」？→ 前者要告警，后者要 trace 与结构化事件。
> 3. 我们的 on-call 是否可持续？→ 若不可持续，先补**告警的可行动性**（第 2 章第 4 条职责），再补其余。

---

## 附录 About the Author（p30）

- **Cindy Sridharan**：分布式系统工程师，工作是**构建与运维分布式系统**。
- 兴趣：思考如何构建**弹性（resilient）与可维护（maintainable）的系统**。
- 维护一个博客，写作自己构建系统的经验。

> [!info] 出版信息（p4 / PDF p10，复习时用于定位版本）
> - 书名：**Distributed Systems Observability: A Guide to Building Robust Systems**
> - 出版社：**O'Reilly Media, Inc.**，**2018 年 5 月第一版**，First Release：**2018-05-11**
> - ISBN：**978-1-492-03340-0**
> - 技术审校：**Jamie Wilkinson** 与 **Cory Watson**
> - 版权页声明：本作品是 **O'Reilly 与 Humio 合作**的一部分（见编辑独立性声明）——阅读第 4 章日志方案对比时需计入此背景。

---

## 全书一页速查

> [!note] 三组「一句话结论」
> | 主题 | 一句话结论 | 页码 |
> |---|---|---|
> | 可观测性是什么 | 系统在设计/构建/测试/部署/运维全过程中承认「复杂系统永不彻底健康」后具备的**属性** | p2 |
> | 与监控的关系 | **Observability ⊃ Monitoring ∪ Testing**；监控管整体健康与告警，可观测性管你事先监控不到的失败 | p5 |
> | 可调试性定义 | **系统的可观测性程度 = 它能够被调试的程度** | p8 |

> [!note] 三个信号的作用域与成本
> | 支柱 | 作用域 | 成本随什么增长 | 主要风险 |
> |---|---|---|---|
> | **日志** | system-scoped（单服务内的细粒度上下文） | **用户流量**（线性） | 索引吞吐跟不上 → 图线失真；同步写盘阻塞请求 |
> | **指标** | system-scoped（聚合） | **label 取值组合**（非流量） | **高基数 label**（如 UID）压垮 TSDB |
> | **链路追踪** | **request-scoped** | 采样率（靠重度采样压成本） | 链路缺口 = 调试盲点；多语言插桩难统一 |

> [!note] 三个必须记住的具体值
> - `58%` —— 测试错误处理代码本可预防的灾难性故障比例（p13-14）
> - `float64 + 毫秒精度时间戳` —— Prometheus sample 的两部分（p22）
> - `LIFO` —— pgbouncer 默认连接复用策略（p13）

> [!warning] 三个反直觉点（最容易答错）
> 1. **告警范围应该缩小**，不是扩大；但**监控数据本身要更全**（覆盖 LB、缓存、队列、DB、无状态服务）。
> 2. **不可变的不是日志而是 Prometheus 指标**：改 metric 名或增删 label = 产生**新的时间序列**。
> 3. **服务网格免的是「插桩」，不是「透传」**：应用仍必须转发 headers。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 可观测性的**完整定义**包含哪 5 条必须被承认的事实？其中关于 partial failure 的是哪一条？
> 2. 为什么「仅仅拥有 logs / metrics / traces」**不会**产生可观测的系统？这句话在原文出现几次？
> 3. 本书明确把哪 4 类技术排除在范围之外？为什么 SystemTap / DTrace 被排除？
> 4. 「observability 是 feature 不是运维活动」的 4 个「使得」分别是什么？第 3 条里的回滚动作完整说法是什么？
> 5. Figure 2-1 表达的包含关系是什么？Monitoring 与 Observability 各自最擅长干什么？
> 6. 告警的三条历史判据是什么？Kubernetes 开箱提供了哪三项自愈能力，从而让其中一类不再需要告警？
> 7. 黑盒监控与白盒监控各自能回答什么？为什么在「基础设施外包给第三方」时黑盒仍不可替代？
> 8. 本章那个「悖论」是什么？（基础设施越自动化 → ?）
> 9. 新的失败模式分哪三类？每类原文点名了哪些具体机制？（至少说出 backpressure / retries / timeouts / circuit breaking / rate limiting / load shedding）
> 10. 监控数据的 4 项职责是什么？为什么「actionable」直接和「可持续的 on-call」绑定？
> 11. USE / RED / 四个黄金信号的**提出者 + 指标组成 + 适用层级**分别是什么？USE 的 saturation 例子是什么？RED 的 duration 一般用什么表示？
> 12. 调试的 4 步迭代是什么？为什么**证据不能从 averages / percentiles / aggregates / historic patterns 外推**？
> 13. Brian Kernighan 1979 年那句关于调试工具的名言原文是什么？可观测性为什么不免除「仔细思考」？
> 14. Coding for failure 的三件事是什么？Operational semantics 的 11 项清单里，与「优雅退出/发布不丢请求」相关的有哪几项？
> 15. pgbouncer 默认连接复用策略是什么？Consul 客户端默认读一致性模式是什么，为什么对服务发现不一定合适？
> 16. Dijkstra 关于程序测试的名言原文？那个关键百分比（测试错误处理代码可预防的灾难性故障比例）是多少？
> 17. 生产测试的**四个前提**是什么？Figure 3-1 的**三个阶段**是什么？为什么必须先有「快速反馈回路」才敢做？
> 18. Event log 的**三种形式**各举一个原文例子？
> 19. 日志的**优点 5 条**与**缺点 4 条**？RELP 的机制是什么，为什么「不是银弹」？
> 20. 采样的**三个问题**？为什么在延迟敏感系统里「采样本身可能很贵」？
> 21. 日志管线的各环节（处理 / 缓冲 / 持久化 / 存储侧）分别有哪些工具与瓶颈？Kibana 图上出现「陡降」最可能的原因是什么？
> 22. 为什么「日志处理可以当流处理问题」？业务查询与调试查询在结构上如何同构？原文给了哪两句对照查询？
> 23. Humio 与 Honeycomb 各自的立场与能力差异？阅读 Humio 相关段落时需要注意什么背景？
> 24. Prometheus 的 metric 用什么标识？sample 由什么组成？「指标不可变」意味着什么？
> 25. metrics 相比 logs 的**成本模型**差异？Prometheus 客户端聚合与 statsd 客户端的机制差别是什么？
> 26. 什么是 cardinality？把 UID 作为 metric label 会发生什么？原文对所有 TSDB 的结论是什么？
> 27. trace 的定义？为什么说 trace 是 logs 的一种表示？trace 的 DAG 中边叫什么，用什么语义保持因果？
> 28. 单条 trace 提供哪两类可见性？插桩要识别的两类点（forks / hop-or-fan-out）是什么？
> 29. trace 的**完整生命周期 6 步**？记录是同步还是**带外（out of band）**提交给 collector 的？
> 30. tracing 的用例有哪些（至少说出依赖分析、分布式 profiling、稳态调试、chargeback、容量规划）？Zipkin / Jaeger / OpenTracing 各是什么？
> 31. tracing 的三大难题？关于「链路缺口」的两派观点分别是什么？哪类组织部署 tracing 最成功？
> 32. tracing 的**三种采样时机**各是什么，各自的取舍？
> 33. 服务网格为什么让 tracing 变简单？应用侧仍必须做的**唯一一件事**是什么？Lyft 的案例说明了什么？
> 34. 第 4 章结论给出的**放置规则**（入口/出口点放什么？决策点放什么？）与**语义关联**带来的两项调试能力？
> 35. 什么是 exemplar 关联？「metric → trace → 请求流」三步走具体是什么？
> 36. Brian Knox 关于 Observability 团队目标的引用原文？「Reliability isn't birthed in an on-call shift」该怎么解释？
> 37. 全书最后给出的**选型建议**：哪两类组织分别需要什么水平的可观测性？为什么说「可观测性不是绝对值」？
> 38. 原文 p28 有一处拼写笔误，是什么？（提示：`dervive`）

---

## 相关笔记

- [[可观测性]]
- [[监控]]
- **监控告警**
- **指标**
- **日志**
- **结构化日志**
- **链路追踪**
- [[分布式系统]]
- [[微服务]]
- **服务网格**
- **SLO**
- **USE方法**
- **RED方法**
- **四个黄金信号**
- **Prometheus**
- **基数爆炸**
- **采样**
- **黑盒监控**
- **白盒监控**
- [[OpenTracing]]
- **生产环境测试**
- **混沌工程**



