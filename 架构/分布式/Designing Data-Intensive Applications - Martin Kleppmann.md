---
title: "Designing Data-Intensive Applications"
source: "Designing Data-Intensive Applications - Martin Kleppmann.pdf"
author: "Martin Kleppmann"
tags:
  - 架构
  - 分布式
  - 数据系统
  - 存储
  - 一致性
  - 复习笔记
date: 2026-09-23
type: review-note
pages: 590
status: 精读完成
rating: 核心必复习
source_chars: 1441524
---

# Designing Data-Intensive Applications（Martin Kleppmann）

> [!abstract] 全局主线
> 本书回答一个问题：**当数据成为系统的主要挑战（量、复杂度、变化速度）时，如何构建可靠、可扩展、可维护的系统。**
> 全书三层递进：
> 1. **Part I（第 1-4 章）单机基础**——先把「我们要什么」定义清楚（可靠性/可扩展性/可维护性），再看数据模型与查询语言、**存储引擎如何在磁盘上排布数据**、以及**编码与 schema 演化**。这层对单机和多机都成立。
> 2. **Part II（第 5-9 章）分布式数据**——复制、分区、事务，然后是分布式系统本身的麻烦（网络/时钟/进程暂停），最后是**一致性与共识**：线性一致 → 因果一致 → 全序广播 → **两阶段提交** / **Raft** / **Paxos**。
> 3. **Part III（第 10-12 章）派生数据**——批处理和**流处理**是「从已有数据派生新数据」的两种形态；终章把它们组装成 **dataflow 架构**，并讨论正确性（端到端论证）、及时性与完整性、以及伦理。
>
> 复习时的核心抓手是三条线索：**（a）每个机制都在做哪种 trade-off；（b）它提供了什么保证、不提供什么保证；（c）它的失效模式长什么样。**

> [!tip] 怎么读这本书（复习路径建议）
> - **第一次通读**：跟着 Part I → II → III 顺序，重点理解每个「为什么」。
> - **第二次复习**：按问题索引跳读。比如「写偏斜怎么办」→ §7.5 «Write Skew and Phantoms» + §7.5 的三种串行化实现；「主从延迟导致用户看不到自己刚发的帖」→ §5.2.1 «Reading Your Own Writes»。
> - **第三次复习**：只看本篇每个章节的 `[!note]` 核心考点表格 + `## 复习检查清单`，答不上来再翻原书。

> [!info] 本书版本与页码说明
> 依据 O'Reilly 2017 年 3 月第一版（ISBN 978-1-449-37332-0），正文印刷页码 xiii–543，另有 Glossary（p553）与 Index（p559）。
> 本篇标题中的页码均为**原书印刷页码**。语料中的 `<<<PAGE n>>>` 是 PDF 页，二者换算关系为：**印刷页码 = PDF 页码 − 22**（例如 PDF 第 25 页即印刷第 3 页，为第 1 章开头）。

---

## 目录概览

### Part I. Foundations of Data Systems（数据系统的基础）

| 章 | 标题 | 印刷页 | 一句话定位 |
|---|---|---|---|
| 1 | Reliable, Scalable, and Maintainable Applications | 3 | 定义「好系统」的三个维度 + 负载/性能的**量化**描述方法 |
| 2 | Data Models and Query Languages | 27 | 关系 vs 文档 vs 图；SQL / MapReduce / Cypher / SPARQL / Datalog |
| 3 | Storage and Retrieval | 69 | **LSM-Tree** vs **B-tree**、OLTP vs OLAP、列式存储与物化视图 |
| 4 | Encoding and Evolution | 111 | JSON/XML/Thrift/Protobuf/**Avro**；REST/RPC/消息队列三种数据流模式的演化能力 |

### Part II. Distributed Data（分布式数据）

| 章 | 标题 | 印刷页 | 一句话定位 |
|---|---|---|---|
| 5 | Replication | 151 | 单主 / 多主 / 无主；复制延迟的三个保证；Quorum；并发写检测 |
| 6 | **分区** Partitioning | 199 | 按键范围 / 哈希；二级索引分区；再平衡；请求路由 |
| 7 | Transactions | 221 | **ACID** 的含义、弱隔离级别与五大异常、串行化三种实现（真串行 / **2PL** / **SSI**） |
| 8 | The Trouble with Distributed Systems | 273 | 部分失效、不可靠网络与时钟、进程暂停；**多数派定义的真理**、拜占庭、系统模型 |
| 9 | Consistency and Consensus | 321 | **线性一致性**、因果一致、**Lamport 时间戳**、**全序广播**、**两阶段提交**、容错共识 |

### Part III. Derived Data（派生数据）

| 章 | 标题 | 印刷页 | 一句话定位 |
|---|---|---|---|
| 10 | Batch Processing | 389 | Unix 哲学 → [[MapReduce]] / HDFS → join 策略 → 超越 MapReduce（Spark/图计算/高级 API） |
| 11 | **流处理** Stream Processing | 439 | 消息系统 vs 分区日志；CDC / 事件溯源；时间语义与窗口；流 join；容错与幂等 |
| 12 | The Future of Data Systems | 489 | 数据集成、**解绑数据库**、dataflow 应用、正确性、及时性与完整性、伦理 |

---

## Part I. Foundations of Data Systems（p23）

> [!abstract] Part I 主线
> 前四章讲的是**所有数据系统（无论单机还是集群）都成立的基础**：目标定义（Ch1）→ 对外的模型与语言（Ch2）→ 对内的磁盘布局（Ch3）→ 数据跨越进程/版本边界时的编码（Ch4）。
> 一句话：**Ch2 决定开发者怎么想数据，Ch3 决定数据怎么落到磁盘，Ch4 决定数据怎么穿越时间和异构系统。**

---

### 第 1 章 Reliable, Scalable, and Maintainable Applications（p3）

> [!abstract] 本章主线
> 本章不谈具体技术，而是给全书立**评价标准**：可靠性（出错了还能正确工作）、可扩展性（负载涨了怎么办）、可维护性（人换班子还能改得动）。
> 三个变量的共同点是：**都必须是可量化的**，否则讨论毫无意义——所以本章引入了**负载参数（load parameters）**和**百分位数（percentiles）**这两把尺子。

#### 1.1 Thinking About Data Systems（p4）

**核心考点：为什么数据库、消息队列、缓存要放在一起叫「数据系统」？**

| 传统分类 | 典型代表 | 访问模式特点 |
|---|---|---|
| 数据库 database | PostgreSQL、MySQL | 持久化存储，之后能被再次查到 |
| 缓存 cache | Memcached、Redis | 记住昂贵操作的结果，加速读 |
| 搜索索引 search index | Elasticsearch、Solr | 关键词搜索、各种过滤 |
| 流处理 stream processing | Kafka + 处理框架 | 异步地把消息交给另一个进程 |
| 批处理 batch processing | Hadoop | 周期性处理积压的大量数据 |

边界正在模糊的两个证据：
1. **Redis** 既当数据存储又被用作消息队列；**Apache Kafka** 是有数据库级持久性保证的消息队列。
2. 单个工具已扛不住应用的所有需求 → 必须用**应用代码把多个工具缝合**起来。

> [!note] 关键结论：你已经是数据系统设计者了
> 一旦你用应用代码把缓存、索引、主库缝合起来，并对外部暴露一个统一的 API，**你就创造了一个专用的复合数据系统**。此时你必须自己负责它的保证：例如「写之后缓存一定被正确失效/更新，外部客户端看到一致结果」。
> 由此产生四个必答题：
> 1. 内部出问题时如何保证数据正确、完整？
> 2. 部分组件降级时如何给客户端稳定的性能？
> 3. 负载上涨时怎么扩容？
> 4. 好的 API 长什么样？

> [!info] 建议复习原书图表：第 4 页 - 图 1-1
> 一句话概括：该图给出一个典型的复合数据系统架构（应用 ← API ← 缓存 + 主库 + 全文索引，应用代码负责同步）；
> 核心结论是**「多个通用组件组合成一个专用系统」是现代应用的常态，同步的责任从数据库转移到了应用代码头上**。

> [!warning] 易错点
> 影响数据系统设计的因素里，很多是**情境相关**的：人员技能与经验、遗留系统依赖、交付时限、组织对不同风险的容忍度、法规约束。
> 本书只聚焦**三个在几乎所有软件系统里都重要的关注点**：Reliability / Scalability / Maintainability。

#### 1.2 Reliability（p6）

**核心考点：可靠性的精确定义**

- **可靠性（reliability）** ≈ 「即使出了问题，也能持续正确地工作」。这里的「正确地工作」包括：
  1. 执行用户期望的功能；
  2. 容忍用户犯错或以意外方式使用；
  3. 在预期的负载和数据量下性能足够好；
  4. 阻止未授权访问和滥用。

> [!warning] 易错点：fault ≠ failure（必考区分）
> | 术语 | 定义 | 粒度 |
> |---|---|---|
> | **fault（故障）** | 系统的某个**组件**偏离其规格说明 | 组件级 |
> | **failure（失效）** | 系统**整体**停止为用户提供所需服务 | 系统级 |
>
> 不可能把故障概率降到零，所以正确做法是**设计容错机制，防止 fault 演化成 failure**。本书绝大部分内容讲的就是「用不可靠的部件构造可靠的系统」。
> 另外 *fault-tolerant* 这个词略有误导：它暗示可以容忍每一种故障，这不现实（例如整个地球被黑洞吞掉）。

> [!tip] 反直觉但重要：故意制造故障
> 在容错系统中，**提高故障率反而有意义**——不告警随机杀掉单个进程。理由是大量严重 bug 其实源于糟糕的错误处理；持续演练容错机制，才能在真正的故障到来时验证它是好的。
> 典型实践：**Netflix Chaos Monkey**。
> 例外：**安全**问题上预防胜于治疗——攻击者一旦拿到敏感数据，这个事件不可撤销。

#### 1.3 Hardware Faults（p7）

**核心考点：硬件故障是随机的、基本不相关的**

- 硬盘的**平均无故障时间 MTTF 约 10 到 50 年** [5, 6]。
- 推论：**在拥有 10,000 块磁盘的存储集群上，平均每天会有 1 块盘挂掉**。

第一层防线（单硬件冗余）：
| 手段 | 作用 |
|---|---|
| RAID | 磁盘冗余 |
| 双电源、热插拔 CPU | 服务器冗余 |
| 电池 + 柴油发电机 | 数据中心供电冗余 |

> [!note] 为什么现在必须转向「软件容错」
> 1. 数据量与计算需求上升 → 机器数量上升 → 硬件故障率**同比线性上升**。
> 2. AWS 等云平台上**虚拟机实例毫无预警地消失**是常态 [7]，因为平台优先保证弹性（elasticity）而非单机可靠性。
>
> 软件容错还带来**运维**好处：单机系统打内核安全补丁必须停机，而能容忍机器失效的系统可以**一次打补丁一个节点**（**滚动升级 rolling upgrade**，见第 4 章），整机不停服。

#### 1.4 Software Errors（p8）

**核心考点：软件错误是系统性的（systematic）、跨节点相关的**

这正是它比硬件故障危险得多的原因：硬件故障基本不相关，而系统性错误会同时打倒所有节点。

四类典型例子：
1. **特定坏输入导致每个应用服务器实例都崩溃的 bug**。实例证：**2012 年 6 月 30 日的闰秒（leap second）**，因 Linux 内核 bug 导致大量应用同时挂起 [9]。
2. **失控进程**耗尽共享资源——CPU 时间、内存、磁盘空间、网络带宽。
3. **依赖的服务**变慢、无响应、或返回损坏的响应。
4. **级联失效（cascading failures）**：一个组件的小故障触发另一个组件故障，再触发更多 [10]。

> [!warning] 难点：为什么这类 bug 难查
> 它们往往**长期潜伏**，直到一组不寻常的环境条件触发。被揭示的本质是：**软件对运行环境做了某种假设，而这个假设通常成立，直到某天不再成立** [11]。
>
> 没有速效药，只能靠一堆小事：仔细推敲假设与交互、彻底测试、进程隔离、允许崩溃并重启、在生产中度量/监控/分析行为。**如果系统应当提供某种保证（例如消息队列「入消息数 = 出消息数」），就让它在运行时持续自检并在发现偏差时告警** [12]。

#### 1.5 Human Errors（p9）

**核心考点：人是最大的不可靠来源**

硬数据：一项针对大型互联网服务的研究发现，**运维人员的配置错误是宕机的首要原因**，而硬件故障（服务器或网络）只在 **10–25%** 的宕机中扮演角色 [13]。

可靠的六条组合拳：

| 手段 | 具体做法 |
|---|---|
| 1. 减少出错机会 | 好的抽象 / API / 管理界面让「做对」容易、「做错」困难 |
| 2. 把「常犯错的地方」与「能造成故障的地方」解耦 | 提供功能齐备的**非生产沙箱**，能用真实数据安全探索，不影响真实用户 |
| 3. 全层次测试 | 单元测试 → 全系统集成测试 → 手工测试；自动化测试尤其擅长覆盖正常运营中极少出现的**边界情况** |
| 4. 让人能从错误中快速恢复 | 快速回滚配置、**渐进发布**新代码（使意外 bug 只影响一小部分用户）、提供**重算数据**的工具 |
| 5. 详细清晰的监控 | 性能指标 + 错误率。其他工程学科称之为 **telemetry（遥测）**：火箭离地后，遥测对追踪状态和理解失效必不可少 [14] |
| 6. 良好的管理实践与培训 | 超出本书范围 |

> [!warning] 易错点：第 1 条的平衡
> 「最小出错机会」的接口如果**限制太死**，人们就会绕过它（work around），从而完全抵消收益。这是个难拿捏的平衡。

#### 1.6 How Important Is Reliability?（p10）

- 可靠性不只属于核电站和空管软件。业务应用的 bug 导致生产力损失（数字报错还会有**法律风险**），电商站点宕机的成本是**收入损失 + 声誉损害**。
- 「非关键」应用也有责任：考虑把孩子所有照片视频存在你的相册应用里的家长 [15]，如果数据库突然损坏，他们感受如何？他们知道怎么从备份恢复吗？
- **可以**为了降低开发成本（未验证市场的原型产品）或运维成本（利润极薄的服务）而牺牲可靠性——但必须**非常清醒地意识到自己在偷工减料**。

#### 1.7 Scalability（p10）

> [!note] 关键结论：可扩展性不是一维标签
> 说「X 可扩展」或「Y 不能扩展」是**没有意义的**。讨论可扩展性必须落到具体问题：
> 1. 如果系统以某种特定方式增长，我们有哪些应对选项？
> 2. 如何增加计算资源来承载新增负载？

#### 1.8 Describing Load（p11）

**核心考点：负载参数（load parameters）**

必须先用几个数字简洁地描述**当前负载**，然后才能讨论「负载翻倍会怎样」。参数选择取决于系统架构：Web 服务器的**每秒请求数**、数据库的**读写比**、聊天室的**同时活跃用户数**、缓存的**命中率**等。

**Twitter 案例（2012 年 11 月数据 [16]）**

| 操作 | 说明 | 速率 |
|---|---|---|
| Post tweet | 用户向 followers 发布新消息 | 平均 **4.6k req/s**，峰值 **>12k req/s** |
| Home timeline | 用户查看关注者发的推 | **300k req/s** |

> [!warning] 关键洞察：Twitter 的扩展难题不是推文量，而是 fan-out（扇出）
> 单纯处理 12,000 写/秒很容易。难在**每个用户关注很多人、也被很多人关注**。
> **fan-out** 一词借自电子工程（一个逻辑门输出驱动的门输入数量）；在事务处理系统中，它指**为一个入站请求需要向其他服务发出的请求数**。

两种实现方案对比：

| 方案 | 做法 | 代价 / 优势 |
|---|---|---|
| **方案 1：读时 join** | 发推 = 插入全局 tweets 集合；读 timeline = 查出关注的所有人，取他们的推，合并按时间排序 | 读重；一次性 join 成本高 |
| **方案 2：写时物化（每个用户一个 timeline 缓存，像「邮箱」）** | 发推 = 查出所有 follower，把新推插入每个 follower 的 timeline 缓存；读 timeline 很便宜（结果早已算好） | 写重；读极快 |

方案 1 的 SQL：

```sql
SELECT tweets.*, users.* FROM tweets
  JOIN users   ON tweets.sender_id    = users.id
  JOIN follows ON follows.followee_id = users.id
  WHERE follows.follower_id = current_user
```

> [!info] 建议复习原书图表：第 12 页 - 图 1-2 / 图 1-3
> 图 1-2 是 Twitter home timeline 的简单关系模式；图 1-3 是 2012 年 11 月的推文投递数据管道（含负载参数）。
> 核心结论：**Twitter 的扩展点在于扇出，而不在于写入吞吐本身。**

**为什么 Twitter 从方案 1 切到方案 2？**
因为**发布推文的平均速率（4.6k/s）比 timeline 读速率（300k/s）低了近两个数量级** —— 所以宁愿**写时多做、读时少做**。

代价的量化：
- 一条推平均投递给约 **75 个 follower** → 4.6k 推/秒 = **345k 次写/秒**到 home timeline 缓存。
- 但平均值掩盖了极端：某些用户有**超过 3000 万 follower** → 一条推可能引发**超过 3000 万次写**。
- Twitter 的目标是推文在 **5 秒内**送达 followers —— 这是个巨大挑战。

> [!note] 终局：混合方案（Hybrid）
> 现在 Twitter 转向两者的混合：
> - **大多数用户**的推文仍在发布时扇出到 followers 的 timeline；
> - **少数超多粉丝的用户（名人，celebrities）被排除在扇出之外**，他们发的推在**读的时候单独取回并与用户 timeline 合并**（即回退到方案 1 的路径）。
>
> 结论：**混合方案能交付一致的好性能。第 12 章会回访这个例子。**（第 12 章的术语叫「hybrid of fan-out-on-write and fan-out-on-read」。）

> [!warning] 易错点
> 「followers per user 的分布（可以按发推频率加权）」才是讨论可扩展性的**关键负载参数**，因为它决定了扇出负载。你的应用可能特征完全不同，但可以套用同样的原则来推理自己的负载。

#### 1.9 Describing Performance（p13）

> [!warning] 必考区分：latency vs response time（作者专门加了注释强调）
> | 概念 | 定义 |
> |---|---|
> | **response time（响应时间）** | **客户端看到的**：包含实际处理时间（service time）+ 网络延迟 + 排队延迟 |
> | **latency（延迟）** | 请求**等待被处理**的那段时长——在此期间它是 latent（潜伏的），awaiting service [17] |
>
> 二者常被混用，但**不是一回事**。

**吞吐 vs 响应时间的分工**
- **批处理系统（如 Hadoop）**：关心**吞吐量 throughput** —— 每秒能处理多少条记录，或在某规模数据集上跑完一个作业的总时间。
  - 理想情况下：$$\text{运行时间} = \frac{\text{数据集大小}}{\text{吞吐率}}$$
  - 现实中运行时间更长，原因是 **skew（数据没有均匀分布在 worker 上）** 和 **必须等最慢的任务完成**（落后者 straggler）。
- **在线系统**：关心**响应时间**。

**分布，而非单一数值**

即使反复发同一个请求，每次得到的响应时间也略有不同。造成随机额外延迟的来源示例：
后台进程的上下文切换、丢包与 TCP 重传、**GC 暂停**、缺页中断强制读盘、**服务器机架的机械振动** [18] 等等。

> [!info] 建议复习原书图表：第 14 页 - 图 1-4
> 一句话概括：100 次请求中大多数很快，但偶尔有慢得多的离群值（outlier）；
> 核心结论是**响应时间必须当作一个「值的分布」来理解，平均值会骗人**。

**百分位数（percentiles）**

| 记号 | 含义 | 例子 |
|---|---|---|
| **median / p50** | 一半请求比它快，一半比它慢 | p50 = 200 ms → 一半请求 <200 ms 返回 |
| **p95 / p99** | 95% / 99% 的请求比阈值快 | p95 = 1.5 s → 100 个请求里 95 个 <1.5 s，5 个 ≥1.5 s |
| **p999 / p99.9** | tail latency | Amazon 用它作为内部服务的响应时间要求 |

> [!warning] 易错点：median 指的是**单个请求**
> 如果用户发出**多个**请求（一次会话内，或一个页面含多个资源），那么「至少一个请求慢于中位数」的概率**远大于 50%**。

**为什么高百分位数重要（tail latency amplification）**
- Amazon 用 **p99.9** 描述内部服务的响应时间要求，尽管它只影响 1/1000 的请求——因为**请求最慢的客户往往是数据最多的客户（买得最多的，即最有价值的客户）** [19]。
- 量化：Amazon 观察到 **响应时间增加 100 ms，销售额下降 1%** [20]；另有报告称 **慢 1 秒使某个客户满意度指标下降 16%** [21, 22]。
- 但优化 **p99.99**（最慢的万分之一）被认为**太贵且收益不足**：极高百分位很容易被你无法控制的随机事件影响，且收益递减。

**SLO / SLA**
percentiles 常用于 **service level objectives (SLO)** 和 **service level agreements (SLA)**。
书中 SLA 示例：服务被视为「可用」= 中位响应时间 < 200 ms **且** p99 < 1 s（**超过就可能还不如挂了**），并且服务必须在至少 **99.9%** 的时间内可用。

**head-of-line blocking（队头阻塞）**
- 服务器能并行处理的事情很少（受 CPU 核数限制），因此**只需少量慢请求就能阻塞后续请求的处理**。
- 推论：**必须在客户端侧测量响应时间**。
- 压测陷阱：生成负载的客户端必须**独立于响应时间持续发送请求**。如果客户端等前一个请求返回才发下一个，就会人为地让队列比真实情况更短，**扭曲测量结果** [23]。

> [!note] 高百分位在扇出场景中的放大效应
> 即使并行调用多个后端，**终端用户请求仍需等待最慢的那个并行调用返回**——一次慢调用就拖慢整个用户请求（图 1-5）。
> 后端调用越多，碰到慢调用的概率越高；最终慢请求的比例被放大，这就是 **tail latency amplification** [24]。

**实践中的百分位数计算**
- 朴素做法：保留时间窗口内所有响应时间列表，每分钟排序一次。可能太慢。
- 近似算法（低 CPU/内存）：**forward decay** [25]（前向衰减）、**t-digest** [26]、**HdrHistogram** [27]。
- > [!warning] 严厉警告：**对百分位数求平均在数学上是无意义的**（例如为了降低时间分辨率或合并多台机器的数据）。**正确的聚合方式是相加直方图（add the histograms）** [28]。

#### 1.10 Approaches for Coping with Load（p17）

| 术语 | 英文 | 说明 |
|---|---|---|
| 纵向扩展 | scaling up / vertical scaling | 换更强大的机器 |
| 横向扩展 | scaling out / horizontal scaling | 把负载分散到多台较小的机器 |
| 无共享架构 | shared-nothing architecture | 负载分布在多台机器上的架构别名 |
| 弹性 | elastic | 检测到负载上升就自动增加计算资源 |
| 手工扩容 | manually scaled | 人来分析容量并决定加机器 |

> [!note] 三条关键判断
> 1. **适合某个负载量级的架构，不太可能扛住 10 倍负载。** 高速增长的服务很可能**每增长一个数量级就要重构一次架构**，甚至更频繁。
> 2. 现实中好的架构通常是**务实的混合**：用几台相当强劲的机器，有时比一大堆小型虚拟机更简单、更便宜。
> 3. 无状态服务横向分散很容易；**有状态数据系统从单机搬到分布式会带来大量额外复杂度**——所以直到最近，主流做法是「数据库留在单节点（scale up），直到成本或高可用要求逼你分布式化」。作者认为这个共识未来可能改变（第 5-9 章就是要评判这一点）。

> [!warning] 易错点：没有「万能可扩展架构」
> 不存在 generic one-size-fits-all scalable architecture（俗称 **magic scaling sauce**）。
> 硬性例证：**为每秒 100,000 个 1 kB 请求**设计的系统，和**为每分钟 3 个 2 GB 请求**设计的系统，看起来完全不同——即使两者数据吞吐相同。
>
> 所谓「适合某应用的良好可扩展架构」，是**围绕「哪些操作常见、哪些罕见」的假设构建的**。如果假设错了，扩展上的工程投入最好情况是被浪费，最坏情况是**适得其反**（counterproductive）。早期创业公司/未验证产品里，**快速迭代产品特性通常比扩展到假设的未来负载更重要**。

#### 1.11 Maintainability（p18）

> [!note] 起点事实
> 软件的大部分成本**不在初始开发，而在持续维护**：修 bug、保持系统运行、排查故障、适配新平台、为新用例改造、**偿还技术债**、加新功能。
> 深陷复杂度的软件项目被称为 **big ball of mud（大泥球）** [30]。

复杂度的典型症状：**状态空间爆炸**、**模块紧耦合**、**依赖纠缠**、命名与术语不一致、为解决性能问题的 hack、绕过别处问题的特例处理（special-casing）。

三大设计原则：

| 原则 | 目标 | 别名 |
|---|---|---|
| **Operability（可运维性）** | 让运维团队容易保持系统平稳运行 | — |
| **Simplicity（简单性）** | 让新工程师容易理解系统，**尽量移除复杂度**（注意：≠ 用户界面简单） | — |
| **Evolvability（可演进性）** | 让工程师将来容易修改系统、适配未预料到的用例 | extensibility / modifiability / plasticity |

#### 1.12 Operability: Making Life Easy for Operations（p19）

> [!tip] 引述
> 「**好的运维常常能绕过糟糕（或不完整）软件的局限，但好软件无法在糟糕的运维下可靠运行。**」[12]
> 有些运维工作应当也**可以**自动化，但仍需人类先把自动化搭起来并确保它正常工作。

好的运维团队通常负责（含但不限于）[29]：
1. 监控系统健康，出问题尽快恢复；
2. 追踪问题根因（系统失效或性能下降）；
3. 保持软件与平台最新，**包括安全补丁**；
4. 关注不同系统间如何互相影响，在破坏发生前避免有问题的变更；
5. **预测未来问题并在发生前解决**（如容量规划）；
6. 建立部署、配置管理等方面的良好实践与工具；
7. 执行复杂维护任务（如把应用从一个平台迁到另一个）；
8. 在进行配置变更时维护系统安全；
9. 定义让运维可预测、帮助生产环境保持稳定的流程；
10. **即使人员来来去去，也保住组织对系统的知识**。

数据系统能让日常任务变轻松的做法：
- 提供运行行为和内部状态的**可见性**（好的监控）；
- 支持自动化、与标准工具集成；
- **不依赖单台机器**（机器可停机维护而系统整体继续运行）；
- 提供好文档和易理解的操作模型（**"If I do X, Y will happen"**）；
- 提供好的**默认行为**，同时给管理员在需要时覆盖默认的自由；
- 恰当时自愈，但也要给管理员手动控制系统状态的能力；
- **表现出可预测的行为，减少意外**。

#### 1.13 Simplicity: Managing Complexity（p20）

> [!note] 核心概念：accidental complexity（偶然复杂度）
> Moseley & Marks [32] 的定义：如果某种复杂度**不是软件所解决的问题本身固有的**（从用户角度看），而**只是在实现中产生的**，它就是偶然复杂度。
> **让系统更简单 ≠ 削减功能**，它也可以是「移除偶然复杂度」。

**最好的工具是抽象（abstraction）**：
- 好的抽象把大量实现细节藏在干净、易理解的外表之后；
- 好的抽象能被用在很广的范围 → 复用比多次重实现更高效，而且**抽象组件的质量改进会让所有使用者受益**；
- 例：**高级编程语言**隐藏机器码、CPU 寄存器、syscalls；**SQL** 隐藏复杂的磁盘与内存数据结构、并发请求、崩溃后的一致性。

> [!warning] 难点（作者明确的开放问题）
> **找到好的抽象非常难。** 在分布式系统领域，虽然已经有很多好算法，但**如何把它们打包成抽象、帮我们把系统复杂度控制在可管理水平，这一点远不清楚**。
> （本书的一条暗线：寻找这样的抽象。）

#### 1.14 Evolvability: Making Change Easy（p21）

- 需求几乎不可能永远不变：学到新事实、冒出未预料的用例、业务优先级变化、用户要新功能、新平台替代旧平台、法律/监管要求变化、系统增长迫使架构变更。
- 组织层面：**Agile** 提供了适应变化的框架；Agile 社区也发展出 **TDD（测试驱动开发）**与**重构（refactoring）**等技术工具。
- > [!note] 本书的野心
> > 大多数 Agile 技术讨论聚焦在很小的局部尺度（同一应用内几个源码文件）。本书要寻找的是**在更大的数据系统层面提升 agility** 的方法——可能由若干个具有不同特性的应用或服务组成。
> > 思想实验：**你要怎么把 Twitter  assembling home timelines 的架构（第 11 页）从方案 1「重构」到方案 2？**
>
> 修改数据系统的难易，与其**简单性**和**抽象**紧密相关。因为这一点太重要，作者用专门的词称呼数据系统层面的敏捷：**evolvability** [34]。

#### 1.15 Summary（p22）

> [!abstract] 第 1 章要点收敛
> - **Functional requirements**（功能需求：它该干什么——允许以各种方式存储、检索、搜索和处理数据）vs **nonfunctional requirements**（非功能需求：安全、可靠、合规、可扩展、兼容、可维护等通用属性）。本章详细讨论了后者中的三个：可靠、可扩展、可维护。
> - **可靠性** = 出错时也正确工作。故障来源：硬件（**随机且不相关**）、软件（**系统性、难对付**）、人（**不可避免会犯错**）。容错技术可以把某些类型的故障对终端用户隐藏起来。
> - **可扩展性** = 负载增长时保持好性能的策略。前提是先能**定量描述负载与性能**（Twitter home timeline = 负载的例子；响应时间百分位数 = 性能的例子）。在可扩展系统中，你可以**增加处理能力**以在高负载下保持可靠。
> - **可维护性** 有很多面，本质是**让工程与运维团队好过**。好的抽象降低复杂度、更易修改以适应新用例；好的可运维性意味着对系统健康有良好可见性并有效管理它。
> - **没有捷径**（no easy fix）；但确实有**在不同应用中反复出现的模式与技术**——本书后面就是看这些。Part III 会看多组件协同的系统模式（如图 1-1）。

> [!question] 第 1 章自测
> 1. fault 和 failure 的区别是什么？为什么 Netflix Chaos Monkey「故意增加故障率」反而提升可靠性？为什么安全问题例外？
> 2. 给出「10,000 块磁盘，平均每天坏一块」的推导前提。
> 3. 什么叫 systemic fault？举出 3 类例子（含一个真实事故）。
> 4. 运维人员配置错误占大型互联网服务宕机的什么地位？硬件故障只占多少比例？
> 5. Twitter 方案 1 与方案 2 各自的做法；为何切换到方案 2；为何最终回到混合方案？
> 6. latency 与 response time 的区别；为什么要在**客户端**测量响应时间？
> 7. 为什么 p50 之外还要看 p95/p99/p999？什么叫 tail latency amplification？
> 8. 为什么**不能对百分位数求平均**？正确做法是什么？
> 9. scaling up vs scaling out；什么叫 magic scaling sauce？为什么不存在？
> 10. accidental complexity 的定义；evolvability 与通常使用 refactoring 的尺度差异。

---

### 第 2 章 Data Models and Query Languages（p27）

> [!abstract] 本章主线
> **数据模型是软件开发中最重要的部分之一**——它不仅影响软件怎么写，还影响我们怎么思考要解决的问题。
> 本章覆盖三层中的第 2 层（第 3 层即磁盘布局留到第 3 章）：把现实建模为**对象/数据结构** → 用**通用数据模型**（JSON/XML/关系表/图）表达 → 数据库厂商决定如何用**字节**表示。
> **核心矛盾：没有任何一个模型能同时胜任「树形自包含文档」和「任意互联的图」。** 本章的每节都是在给这条结论找证据。

#### 2.1 Relational Model Versus Document Model（p28）

**时间线锚点**

| 时间 | 事件 |
|---|---|
| 1970 | Codd 提出关系模型 [1]：数据组织成 relation（SQL 里叫 table），每个 relation 是 tuple（SQL 里叫 row）的**无序集合** |
| 1960s–70s | 关系数据库起源于**大型机上的商业数据处理**：事务处理（销售/银行交易、机票预订、仓库库存）+ 批处理（客户开票、工资、报表） |
| 1970s 初–1980s 初 | 主要替代品是 **network model（网络模型）**与 **hierarchical model（层次模型）**，均被关系模型打败 |
| 1980s 末–1990s 初 | **对象数据库**来了又走了 |
| 2000s 初 | **XML 数据库**出现，只有小众采用 |
| 1980s 中 | RDBMS 与 SQL 成为多数人的默认选择；关系数据库的统治持续了约 **25‒30 年** |

> [!note] 关系模型为什么赢
> 它的目标是把数据库对数据内部表示的细节**藏在一个更干净的接口后面**。同时它出人意料地**泛化能力很强**——远远超出了它最初「商业数据处理」的范围：
> 今天 Web 上的**在线出版、讨论、社交网络、电商、游戏、SaaS 生产力应用**，大量仍由关系数据库驱动。
> **模型蕴含了对「它将如何被使用」的假设。** 有些用法容易、有些不被支持；有些操作快、有些慢；有些数据变换自然、有些别扭。

##### 2.1.1 The Birth of NoSQL（p29）

> [!warning] 易错点：NoSQL 这个名字本身是个事故
> "NoSQL" **并不指代任何特定技术**——它最初只是 **2009 年**一次关于开源分布式非关系数据库的 meetup 的 Twitter hashtag [3]。后来被追溯地重新解释为 **Not Only SQL** [4]。

采用 NoSQL 的四个驱动力：
1. 需要比关系数据库更容易达到的**更大可扩展性**（超大数据集或超高写入吞吐）；
2. 普遍偏好**免费开源软件**胜过商业数据库产品；
3. 关系模型支持不好的**专门查询操作**；
4. 对关系 schema 的**限制性**感到沮丧，想要更动态、更有表达力的数据模型 [5]。

> [!note] 关键判断：polyglot persistence
> 不同应用有不同需求，某个用例的最佳技术选择很可能与另一个用例不同。
> 因此**在可预见的未来，关系数据库将继续与各种非关系数据存储并存**——这个想法叫 **polyglot persistence（多语言持久化）** [3]。

##### 2.1.2 The Object-Relational Mismatch（p29）

**核心考点：阻抗失配（impedance mismatch）**

应用层是 OO 编程语言，数据库层是表/行/列，中间需要一层别扭的翻译层，这个脱节叫 impedance mismatch。
该词借自电子学：每个电路的输入输出有特定**阻抗**，当一级输出与下一级输入的阻抗匹配时功率传输最大；阻抗失配会导致信号反射等问题。

**ORM（ActiveRecord、Hibernate）**能减少样板代码量，但**无法完全隐藏两个模型的差异**。

以 LinkedIn 简历（résumé）为例（图 2-1，p31）：`user_id` 唯一标识 profile；`first_name`/`last_name` 每用户只出现一次 → 直接做成 `users` 表的列；但**一个人有多份工作（positions）、多段教育、任意数量的联系方式** → 从 user 到这些条目是**一对多**关系。三种表示方式：

| 方式 | 做法 | 代表支持情况 |
|---|---|---|
| 传统 SQL（SQL:1999 之前） | 规范化：`positions` / `education` / `contact_info` 各自一张表，外键指向 `users` | 所有 SQL 数据库 |
| SQL 标准的 **structured datatypes / XML data** | 多值数据存在单行内，还能在文档内部查询与索引 | Oracle、IBM DB2、MS SQL Server、PostgreSQL **支持程度不一** [6, 7] |
| **JSON datatype** 列 | 存 JSON 文档，支持库内查询 | IBM DB2、MySQL、PostgreSQL [8] |
| JSON/XML 存 **text 列** | 应用自己解析结构 | 通常**无法**用数据库查询该列内部的值 |

Example 2-1（p31）—— JSON 表示：

```json
{
  "user_id":     251,
  "first_name":  "Bill",
  "last_name":   "Gates",
  "summary":     "Co-chair of the Bill & Melinda Gates... Active blogger.",
  "region_id":   "us:91",
  "industry_id": 131,
  "photo_url":   "/p/7/000/253/05b/308dd6e.jpg",
  "positions": [
    {"job_title": "Co-chair", "organization": "Bill & Melinda Gates Foundation"},
    {"job_title": "Co-founder, Chairman", "organization": "Microsoft"}
  ],
  "education": [
    {"school_name": "Harvard University",       "start": 1973, "end": 1975},
    {"school_name": "Lakeside School, Seattle", "start": null, "end": null}
  ],
  "contact_info": {
    "blog":    "http://thegatesnotes.com",
    "twitter": "http://twitter.com/BillGates"
  }
}
```

> [!info] 建议复习原书图表：第 31 页 - 图 2-1 / 第 32 页 - 图 2-2
> 图 2-1 是 LinkedIn profile 的关系模式（多表 + 外键）；图 2-2 把一对多关系画成树。
> 核心结论：**JSON 表示把「一对多隐含的树结构」显式化**——所以对于「自包含文档」型数据，JSON 天然合适。

**JSON 表示的优势：locality（局部性）**
- 关系模式下取一个 profile 要么**多次查询**（每张表按 user_id 查一次），要么在 users 与从属表之间做**凌乱的多路 join**；
- JSON 表示下所有相关信息在一处，**一次查询就够**。

支持 JSON 模型的文档数据库：**MongoDB** [9]、**RethinkDB** [10]、**CouchDB** [11]、**Espresso** [12]。

> [!warning] 作者的提醒
> JSON 模型确实降低了阻抗失配，但**作为数据编码格式，JSON 也有问题**（见第 4 章）。此外**「没有 schema」常被当作优点**——这一点在 p39 会被反讽式地拆解。

##### 2.1.3 Many-to-One and Many-to-Many Relationships（p33）

**核心考点：为什么用 ID，而不用纯文本字符串**

Example 2-1 中 `region_id: "us:91"`、`industry_id: 131`，而不是 `"Greater Seattle Area"` / `"Philanthropy"`。原因是**标准化列表**带来六个好处：

| 好处 | 说明 |
|---|---|
| 一致的风格与拼写 | 跨 profile 统一 |
| 避免歧义 | 多个城市同名的情况 |
| 易于更新 | 名字只存一处，改城名之类的更新一改到位 |
| 本地化支持 | 站点翻译时，标准化列表可以被本地化 |
| 更好的搜索 | 搜「Washington 州的慈善家」能命中该 profile，因为 region 列表编码了「Seattle 在 Washington」这一事实 |
| **去除重复 = 规范化的核心思想** | 见下 |

> [!note] 规范化（normalization）的本质理由
> **ID 对人类没有意义，所以它永远不需要改变**——即使它标识的信息变了，ID 可以保持不变。
> 相反，**任何对人类有意义的信息未来某天都可能需要改变**；如果这些信息被复制了，所有冗余副本都要更新 → **写开销 + 不一致风险**（部分副本更新了，另一些没有）。
> 去除这种重复，就是数据库**规范化**背后的关键思想。
> （注 ii：文献区分多种范式，但区别没什么实践意义。经验法则：**如果你在重复本可以只存一份的值，那 schema 就没规范化。**）

**文档模型在这里卡住了**
- 规范化这种数据需要**多对一**关系（很多人住在一个 region、很多人在一个 industry），而这在文档模型里放不下。
- 关系数据库：**按 ID 引用其他表的行是常态**，因为 join 容易。
- 文档数据库：**一对多树结构不需要 join**，所以**对 join 的支持往往很弱**：
  - RethinkDB：**支持** join；
  - MongoDB：**不支持**；
  - CouchDB：只在**预声明的 view** 里支持。

**后果**：如果数据库不支持 join，你必须在应用层做**多次查询**来模拟 join（把 join 的工作从数据库转移到了应用代码）。

**数据会随时间变得更互联**（这是文档模型的根本风险）。书中三个具体例子：
1. **Organizations and schools as entities** —— `organization` 和 `school_name` 原本只是字符串，但既然每个公司/学校都有自己的页面（logo、news feed），它们就该是实体；每个简历可以链接到它们并带上 logo。
2. **Recommendations** —— 用户 A 给用户 B 写推荐语，显示在 B 的简历上并附带 A 的名字和照片。**如果 A 更新了照片，他写过的所有推荐都要反映新照片** → 推荐必须持有对作者 profile 的引用。

> [!info] 建议复习原书图表：第 35 页 - 图 2-4
> 一句话概括：每个虚线框内的数据可以聚成一个文档，但对 organizations / schools / 其他 users 的引用必须是「引用」，查询时需要 join；
> 核心结论：**即使初始版本能塞进无 join 的文档模型，加功能的过程会把数据推向多对多互联。**

> [!question] 自测
> 文档数据库为什么在「 analyte 事件记录（哪个事件在什么时候发生）」这类分析应用里可能永远不需要 join？（答案见 2.1.5）

##### 2.1.4 Are Document Databases Repeating History?（p36）

**历史背景：IMS 与层次模型**

- 1970 年代商业数据处理最流行的数据库是 IBM 的 **Information Management System (IMS)**，最初为**阿波罗太空计划的库存管理**开发，**1968 年首次商业发布** [13]，至今仍在 IBM 大型机 OS/390 上使用和维护 [14]。
- IMS 使用**层次模型（hierarchical model）**：所有数据是记录嵌套记录的**一棵树**，与文档数据库的 JSON 模型有惊人的相似。

> [!warning] 核心结论（本节最大考点）
> 层次模型擅长一对多，**难做多对多，且不支持 join**。开发者必须决定是**复制（反规范化）数据**，还是**手工解析引用**。
> **1960–70 年代的这些问题，和今天开发者在文档数据库上遇到的问题非常相似** [15]。
> 当时提出的两个解法正是：**关系模型**（变成 SQL，接管世界）与**网络模型**（一度追随者众多，最终销声匿迹）。两大阵营的「大辩论」持续了 1970 年代的大部分时间 [2]。

**（1）网络模型 / CODASYL 模型** [16]
- 由 **Conference on Data Systems Languages (CODASYL)** 委员会标准化，多个厂商实现。
- 是层次模型的**泛化**：层次模型中每个记录有且只有一个父节点；网络模型中**一个记录可以有多个父节点**。例如可以有一个 `"Greater Seattle Area"` region 记录，每个住在那里的 user 都链接到它 → 从而能表达多对一与多对多。
- **链接不是外键，而更像是编程语言里的指针（也存在磁盘上）**。访问记录的唯一方式是**从根记录沿这些链接链走一条路径**，这叫 **access path（访问路径）**。
- 多对多世界里**多条路径可以通向同一个记录**，程序员必须在脑子里记住这些不同访问路径。CODASYL 委员会成员自己也承认这就像**在一个 n 维数据空间里导航** [17]。

> [!note] 网络模型的评价（双面）
> - **优点**：手工选择访问路径，能在 1970 年代极其有限的硬件能力下（例如寻道极慢的磁带机）做到**最高效的利用**。
> - **致命缺点**：查询与更新的代码**复杂且不灵活**。没有通往想要数据的路径就很尴尬；而一旦改了访问路径，就得遍历大量手写数据库查询代码并重写。**很难修改应用的数据模型。**

**（2）关系模型做对了什么**
把**所有数据摊开摆在明面上**：relation（表）就是 tuple（行）的集合，仅此而已。没有迷宫般的嵌套结构，没有复杂的访问路径。
- 可以读表中任意或全部行，选出匹配任意条件的那些；
- 可以指定若干列为 key 来匹配读特定行；
- 可以往任意表插入新行，**不必担心与其他表的外键关系**（注 iv：外键约束能限制修改，但关系模型并不要求这种约束；而且**外键上的 join 是查询时做的，CODASYL 里 join 实际上是在插入时做的**）。

> [!note] 查询优化器 = 关系模型的伟大之处
> 关系数据库里，**查询优化器自动决定「按什么顺序执行查询的哪些部分、使用哪些索引」**。这些选择实际上就是「访问路径」，但**由优化器自动做出，而不是应用开发者**，所以我们几乎不用想它。
> - 想用新方式查询数据？**声明一个新索引**即可，查询会自动使用最合适的索引，**不需要改查询**（见 §2.2）。
> - 关键洞察：**查询优化器你只需要构建一次，然后所有使用数据库的应用都能受益。** 没有优化器时，为某个特定查询硬编码访问路径比写一个通用优化器更容易——但**通用方案长期是会赢的** [18]。

**（3）文档数据库在何处「重蹈」了层次模型**
文档数据库在**一个方面**回到了层次模型：把嵌套记录（一对多关系，如 positions / education / contact_info）**存在父记录内部**而不是单独的表里。
但在表示**多对一和多对多**关系时，关系数据库和文档数据库**没有根本区别**：两种情况下相关项都通过**唯一标识符**引用（关系模型叫 **foreign key**，文档模型叫 **document reference** [9]），该标识符在**读取时**通过 join 或后续查询解析。
**到目前为止，文档数据库没有走 CODASYL 的老路。**（这是与 CODASYL 的分水岭。）

##### 2.1.5 Relational Versus Document Databases Today（p38）

> [!note] 本节只比较**数据模型**差异；容错（第 5 章）与并发处理（第 7 章）的差异另论。

**双方主要论据**

| 支持文档模型的论据 | 支持关系模型的论据 |
|---|---|
| **schema 灵活性** | 更好地支持 join |
| **局部性带来的更好性能** | 更好地支持多对一、多对多关系 |
| 对某些应用而言**更接近应用使用的数据结构** | — |

**（a）哪个数据模型让应用代码更简单？**

| 数据特征 | 推荐模型 | 理由 |
|---|---|---|
| 文档式结构（一对多树，且通常**整棵树一次加载**） | **文档模型** | 关系技术里的 **shredding（切碎）**——把文档式结构拆成多张表——会导致笨重的 schema 和不必要的复杂应用代码 |
| 高度互联的数据 | **图模型**最自然；关系模型可接受；**文档模型很别扭** | 见 §2.3 |

文档模型的**具体局限**：**不能直接引用文档内的嵌套项**，而必须说类似「user 251 的 positions 列表里的第二项」这样的话（很像层次模型里的 access path）。只要文档嵌套不太深，通常不是问题。

join 支持弱是否成问题**取决于应用**：
- 例子：用文档数据库记录「哪些事件在什么时候发生」的**分析型应用**可能**永远不需要**多对多关系 [19]。
- 但若应用确实用多对多：可以**反规范化**减少 join 需求，不过应用代码要额外工作来保持反规范化数据的一致性；也可以在应用层多次请求来模拟 join —— **把复杂度搬进应用，而且通常比数据库里专门代码执行的 join 更慢** [15]。

> [!warning] 结论（不可泛化）
> **无法一概而论哪个数据模型导致更简单的应用代码；它取决于数据项之间存在什么样的关系。**

**（b）文档模型中的 schema 灵活性**

- 大多数文档数据库、以及关系数据库中的 JSON 支持，**不对文档中的数据强制任何 schema**。关系数据库里的 XML 支持通常带**可选的** schema 校验。
- 无 schema 意味着可以往文档里加任意键值，读取时客户端**对文档可能包含哪些字段没有任何保证**。

> [!warning] 严厉澄清：「schemaless」是误导性的
> 读取数据的代码通常仍然**假设某种结构**——即存在**隐式 schema，只是不被数据库强制** [20]。
> 更准确的术语是 **schema-on-read**（数据结构是隐式的，只在读取时才解释），对应传统的 **schema-on-write**（关系数据库的做法：schema 显式，数据库确保所有写入数据都符合它）[21]。
> 类比：**schema-on-read ≈ 动态（运行时）类型检查；schema-on-write ≈ 静态（编译期）类型检查。** 就像动静态类型之争 [22]，这里也**没有对错**。

**改数据格式时的差异（经典例子：把 full name 拆成 first/last name）**

文档数据库：直接开始用新字段写新文档，在应用里加读旧文档的兼容代码：

```javascript
if (user && user.name && !user.first_name) {
    // Documents written before Dec 8, 2013 don't have first_name
    user.first_name = user.name.split(" ")[0];
}
```

静态类型 schema：做一次 migration：

```sql
ALTER TABLE users ADD COLUMN first_name text;
UPDATE users SET first_name = split_part(name, ' ', 1);      -- PostgreSQL
UPDATE users SET first_name = substring_index(name, ' ', 1); -- MySQL
```

> [!warning] 易错点：schema 变更「慢且需要停机」的名声并不完全应得
> - **大多数关系数据库的 `ALTER TABLE` 在几毫秒内执行完**。
> - **MySQL 是显著例外**：它在 `ALTER TABLE` 时**复制整张表** —— 大表上可能意味着**几分钟甚至几小时的停机**。已有各种工具绕过这个限制 [24, 25, 26]。
> - 但在任何数据库上，对大表跑 `UPDATE` 都**可能很慢**，因为每一行都要重写。如果不能接受，应用可以**把 first_name 留空（NULL），在读取时填充**——就像文档数据库那样。

**schema-on-read 有优势的典型场景（数据异构时）**：
1. 有**许多不同类型的对象**，把每种类型的对象放进自己的表**不现实**；
2. 数据结构由**外部系统**决定，你无法控制，且随时可能变化。

> [!tip] 判断原则
> 在这些情况下，schema 可能弊大于利，无 schema 文档可能是自然得多的数据模型。
> 但在**所有记录都期望具有相同结构**的情况下，schema 是**记录和强制该结构**的有用机制。第 4 章详谈 schema 与 schema 演化。

**（c）查询的数据局部性**

- 文档通常作为**单个连续字符串**存储，编码为 JSON、XML 或其二进制变体（如 MongoDB 的 **BSON**）。
- 如果应用**经常需要访问整个文档**（例如渲染到网页），这种存储局部性有**性能优势**。
- 数据若被拆到多张表（如图 2-1），需要多次索引查找才能取回全部 → 更多磁盘寻道、更耗时。

> [!warning] 局部性优势的三个边界条件
> 1. **只有当你同时需要文档的大部分时才成立**。数据库通常需要加载**整个文档**，即使你只访问其中一小部分 —— 在大文档上很浪费。
> 2. **更新文档时，通常需要重写整个文档** —— 只有**不改变文档编码后大小**的修改才能容易地原地执行 [19]。
> 3. 因此**一般建议保持文档相当小**，并避免**增加文档大小**的写入 [9]。
>
> 这些性能限制**显著缩小了文档数据库有用的场景集合**。

**局部性思想不限于文档模型**（重要补充）：
- **Google Spanner** 在关系数据模型中提供同样的局部性：允许 schema 声明一张表的行**交错（嵌套）在父表内** [27]；
- **Oracle** 用 **multi-table index cluster tables** 做同样的事 [28]；
- **Bigtable 数据模型**（用于 Cassandra 和 HBase）中的 **column-family** 概念有相似的**管理局部性**目的 [29]。

**（d）文档数据库与关系数据库的融合**

| 方向 | 进展 |
|---|---|
| 关系 → 文档 | 除 MySQL 外的大多数关系数据库从 **2000 年代中期**起支持 XML，包括**对 XML 文档做局部修改**及**在文档内部索引和查询**的功能；PostgreSQL **9.3** [8]、MySQL **5.7**、IBM DB2 **10.5** [30] 也有类似水平的 JSON 支持 |
| 文档 → 关系 | **RethinkDB** 在查询语言中支持类关系 join；某些 **MongoDB driver 自动解析 database reference**（实际上执行客户端侧 join —— 但因为**额外的网络往返**且优化更少，**很可能比数据库内 join 更慢**） |

> [!note] 本章立场（作者的判断）
> 关系数据库和文档数据库**随时间变得越来越相似，这是好事**：两个数据模型**互补**。
> 注 v：**Codd 最初对关系模型的描述 [1] 实际上允许了与 JSON 文档非常类似的东西**，他称之为 **nonsimple domains**（非简单域）：行中的一个值不必只是数字或字符串这样的原子数据类型，也可以是**嵌套的 relation（表）**——从而可以有任意嵌套的树结构作为值。**这与 30 多年后才加入 SQL 的 JSON/XML 支持如出一辙。**
> 结论：**关系模型与文档模型的混合体，是数据库未来的一条好路。**

#### 2.2 Query Languages for Data（p42）

> [!note] 出发点
> 关系模型引入时就带着一种新的查询方式：**SQL 是声明式（declarative）查询语言**，而 **IMS 和 CODASYL 用命令式（imperative）代码查询数据库**（IMS 和 CODASYL 都用命令式查询 API，应用通常用 **COBOL** 代码逐条遍历记录 [2, 16]）。

**命令式 vs 声明式**

命令式示例（JS，取鲨鱼）：

```javascript
function getSharks() {
    var sharks = [];
    for (var i = 0; i < animals.length; i++) {
        if (animals[i].family === "Sharks") {
            sharks.push(animals[i]);
        }
    }
    return sharks;
}
```

关系代数：

$$\text{sharks} = \sigma_{family = \text{"Sharks"}}(\text{animals})$$

其中 $\sigma$（希腊字母 sigma）是**选择运算符**，只返回满足 `family = "Sharks"` 条件的 animals。

SQL 跟随了关系代数的结构：

```sql
SELECT * FROM animals WHERE family = 'Sharks';
```

> [!note] 声明式的三条好处（核心考点）
> 1. **更简洁、更好用**（相比命令式 API）。
> 2. **隐藏数据库引擎的实现细节** → 数据库系统**可以在不要求改任何查询的情况下引入性能改进**。
>    - 具体例子：命令式代码里 animals 列表有特定顺序。如果数据库想在后台回收未使用的磁盘空间，**可能需要移动记录，从而改变 animals 出现的顺序**。它能安全地这么做吗？**SQL 的例子不保证任何特定顺序，所以不在意顺序变化**；但如果查询写成命令式代码，**数据库永远无法确定代码是否依赖这个顺序**。
>    - **SQL 在功能上更受限，反而给了数据库大得多的自动优化空间。**
> 3. **更适合并行执行**。CPU 靠加核变快，而不是靠时钟频率显著提高 [31]。命令式代码指定了必须以特定顺序执行的指令，**很难在多核和多机器上并行化**；声明式语言只指定结果的模式而非算法 → **更有可能并行加速** [32]。

##### 2.2.1 Declarative Queries on the Web（p44）

> [!tip] 论证方法：跳出数据库，用 Web 浏览器说明同一原理

任务：在一个海洋动物网站上，用户正在看 sharks 页面，把导航项 "Sharks" 标记为 `class="selected"`，现在想让**当前选中页面的标题背景变蓝**。

**CSS（声明式）** —— 一行：

```css
li.selected > p {
    background-color: blue;
}
```

含义：所有**直接父元素是带 CSS class `selected` 的 `<li>`** 的 `<p>` 应用蓝色样式。`<p>Sharks</p>` 匹配，`<p>Whales</p>` 不匹配（其 `<li>` 父元素缺 `class="selected"`）。

**XSL（声明式）** —— XPath 表达式 `li[@class='selected']/p` 等价于 CSS 选择器 `li.selected > p`：

```xml
<xsl:template match="li[@class='selected']/p">
    <fo:block background-color="blue">
        <xsl:apply-templates/>
    </fo:block>
</xsl:template>
```

**JavaScript DOM API（命令式）**：

```javascript
var liElements = document.getElementsByTagName("li");
for (var i = 0; i < liElements.length; i++) {
    if (liElements[i].className === "selected") {
        var children = liElements[i].childNodes;
        for (var j = 0; j < children.length; j++) {
            var child = children[j];
            if (child.nodeType === Node.ELEMENT_NODE && child.tagName === "P") {
                child.setAttribute("style", "background-color: blue");
            }
        }
    }
}
```

> [!warning] 命令式版本的两大致命缺陷
> 1. **如果 selected class 被移除**（例如用户点了另一个页面），**即使重新运行这段代码，蓝色也不会消失** —— 该项会一直高亮直到整页重新加载。而 **CSS 下浏览器会自动检测到 `li.selected > p` 规则不再适用，并在 selected class 被移除时立刻去掉蓝色背景。**
> 2. **想利用新 API（如 `document.getElementsByClassName("selected")` 或 `document.evaluate()`）就必须重写代码**；而**浏览器厂商改进 CSS 与 XPath 的性能时不会破坏兼容性**。
>
> 结论：**在 Web 浏览器里，声明式 CSS 远胜于用 JS 命令式地操作样式；同样，在数据库里 SQL 这样的声明式查询语言远胜于命令式查询 API。**

##### 2.2.2 MapReduce Querying（p46）

- **MapReduce** 是一个在**多台机器上批量处理大量数据**的编程模型，由 Google 推广 [33]。
- **MongoDB 和 CouchDB** 等 NoSQL 数据存储支持一种**受限形式**的 MapReduce，作为**跨许多文档执行只读查询**的机制。一般性的 MapReduce 详见第 10 章。

> [!note] MapReduce 的定位：**既不是声明式查询语言，也不是完全命令式的查询 API，而是介于两者之间**
> 查询的逻辑用**代码片段**表达，由处理框架**重复调用**这些片段。它基于许多函数式语言里存在的 **map**（也叫 **collect**）和 **reduce**（也叫 **fold** 或 **inject**）函数。

**案例：海洋生物学家记录每次看到海洋动物的观察，现在想生成「每月看到多少条鲨鱼」的报告。**

PostgreSQL：

```sql
SELECT date_trunc('month', observation_timestamp) AS observation_month, 
       sum(num_animals) AS total_animals
FROM observations
WHERE family = 'Sharks'
GROUP BY observation_month;
```

（`date_trunc('month', timestamp)` 判断 timestamp 所在的日历月，返回代表该月开始的另一个 timestamp，即把时间戳向下取整到最近的月。）

MongoDB MapReduce：

```javascript
db.observations.mapReduce(
    function map() { 
        var year  = this.observationTimestamp.getFullYear();
        var month = this.observationTimestamp.getMonth() + 1;
        emit(year + "-" + month, this.numAnimals); 
    },
    function reduce(key, values) { 
        return Array.sum(values); 
    },
    {
        query: { family: "Sharks" }, 
        out: "monthlySharkReport" 
    }
);
```

执行语义（逐条）：
1. `query` 中的过滤（只看鲨鱼物种）**可以声明式地指定**（这是 MongoDB 对 MapReduce 的专有扩展）；
2. `map` 函数在**每个匹配 query 的文档**上被调用一次，`this` 被设为该文档对象；
3. `map` **emit 一个 key**（如 `"2013-12"`、`"2014-1"` 这样的年份+月份字符串）**和一个 value**（该次观察的动物数）；
4. map 发出的键值对**按 key 分组**；对同一 key（同年同月）的所有键值对，**reduce 函数被调用一次**；
5. `reduce` 把该月所有观察的动物数相加；
6. 最终输出写入集合 `monthlySharkReport`。

具体例子：两个文档 `Date.parse("Mon, 25 Dec 1995 12:34:56 GMT")` 3 只 + `Date.parse("Tue, 12 Dec 1995 16:17:18 GMT")` 4 只 → `emit("1995-12", 3)`、`emit("1995-12", 4)` → `reduce("1995-12", [3, 4])` → 返回 **7**。

> [!note] map / reduce 函数的限制与其原因
> 限制：必须是**纯函数** —— 只能使用作为输入传给它们的数据，**不能执行额外的数据库查询**，**不得有任何副作用**。
> 收益：这些限制让数据库可以**在任意位置、以任意顺序运行这些函数，并在失败时重跑它们**。
> 但它们依然强大：可以**解析字符串、调用库函数、执行计算**等。

> [!warning] 关于 MapReduce 与 SQL 的三个纠偏
> 1. MapReduce 是**相当底层的**分布式集群编程模型。**像 SQL 这样的高级查询语言可以被实现为一串 MapReduce 操作的流水线**（见第 10 章），但也有**许多不使用 MapReduce 的分布式 SQL 实现**。
> 2. **SQL 里没有任何东西把它限制在单机上运行**，MapReduce 也没有垄断分布式查询执行。
> 3. 在查询中间能写 JavaScript 代码对高级查询很不错，但**这不是 MapReduce 独有的**——某些 SQL 数据库也能用 JS 函数扩展 [34]。

**MapReduce 的可用性问题**
- 必须写**两个仔细协调的 JavaScript 函数**，通常比写单个查询**更难**；
- 而且**声明式查询语言给查询优化器更多改进查询性能的机会**。

因此在 **MongoDB 2.2** 中加入了对一种叫 **aggregation pipeline（聚合管道）**的声明式查询语言的支持 [9]：

```javascript
db.observations.aggregate([
    { $match: { family: "Sharks" } },
    { $group: {
        _id: {
            year:  { $year:  "$observationTimestamp" },
            month: { $month: "$observationTimestamp" }
        },
        totalAnimals: { $sum: "$numAnimals" }
    } }
]);
```

> [!note] 全书最著名的金句之一
> aggregation pipeline 语言在表达力上**近似 SQL 的一个子集**，只是用**基于 JSON 的语法**而非 SQL 的英语句子式语法（差异也许是口味问题）。
> **故事的寓意是：一个 NoSQL 系统可能发现自己正在意外地重新发明 SQL，只不过披着伪装。**

#### 2.3 Graph-Like Data Models（p49）

> [!abstract] 何时上图模型
> 如果你的应用大多是**一对多关系（树形数据）**或记录间没有关系 → **文档模型**合适。
> 如果数据中**多对多关系很普遍**：关系模型能处理**简单情形**，但随着数据内部的连接变复杂 → **把数据建模为图更自然**。

**图 = vertices（顶点，也叫 nodes 或 entities）+ edges（边，也叫 relationships 或 arcs）**

例子：
- **Social graphs** —— 顶点是人，边表示谁认识谁；
- **The web graph** —— 顶点是网页，边表示指向其他页的 HTML 链接；
- **Road or rail networks** —— 顶点是路口，边表示其间的道路或铁路线。

算法例：汽车导航系统搜索路网中两点间**最短路径**；**PageRank** 可用于 web graph 以确定网页的受欢迎程度，从而决定其搜索结果排序。

> [!note] 图不必同质（Facebook 的例子）
> 图能提供**一致的方式把完全不同类型的对象存在单一数据存储里**。Facebook 维护**一张图**，包含许多不同类型的顶点和边 [35]：
> 顶点表示 people、locations、events、checkins、comments；边表示谁是朋友、哪个 checkin 发生在哪个 location、谁评论了哪个 post、谁参加了哪个 event 等。

本书示例图（图 2-5）：Lucy 来自 Idaho，Alain 来自法国 Beaune，两人已婚住在伦敦。

三种图查询语言：**Cypher**（property graph）、**SPARQL**（triple-store）、**Datalog**。此外还有命令式图查询语言如 **Gremlin** [36]，以及图处理框架如 **Pregel**（见第 10 章）。
两种图模型：**property graph model**（由 **Neo4j、Titan、InfiniteGraph** 实现）与 **triple-store model**（由 **Datomic、AllegroGraph** 等实现）。

##### 2.3.1 Property Graphs（p50）

**顶点（vertex）由四部分组成**：唯一标识符、出边集合、入边集合、**属性集合（键值对）**。
**边（edge）由六部分组成**：唯一标识符、**尾顶点（tail vertex，边从这里开始）**、**头顶点（head vertex，边到这里结束）**、**label（描述两顶点间关系的种类）**、属性集合（键值对）。

可以把图存储想成两张关系表（Example 2-2，p50；用 PostgreSQL `json` 数据类型存储属性）：

```sql
CREATE TABLE vertices (
    vertex_id   integer PRIMARY KEY,
    properties  json
);
CREATE TABLE edges (
    edge_id     integer PRIMARY KEY,
    tail_vertex integer REFERENCES vertices (vertex_id),
    head_vertex integer REFERENCES vertices (vertex_id),
    label       text,
    properties  json
);
CREATE INDEX edges_tails ON edges (tail_vertex);
CREATE INDEX edges_heads ON edges (head_vertex);
```

> [!note] 这个模型的三个重要方面
> 1. **任何顶点都可以有一条边连到任何其他顶点。没有任何 schema 限制哪些种类的东西可以或不可以关联。**
> 2. 给定任一顶点，你能**高效地同时**找到它的**入边和出边**，从而可以**双向遍历**图（这就是为什么 Example 2-2 在 `tail_vertex` 和 `head_vertex` 两列上都建索引）。
> 3. 通过对不同种类的关系使用**不同的 label**，你可以在**一张图里存储若干种不同种类的信息**，同时仍保持干净的数据模型。

**图给出了巨大的数据建模灵活性**（图 2-5 展示了一些难以用传统关系 schema 表达的东西）：
- **不同国家有不同的区域结构**（法国有 départements 和 régions，美国有 counties 和 states）；
- **历史的怪癖**，如「国中之国」（暂时忽略主权国家与民族的错综复杂）；
- **数据粒度不同**（Lucy 的**现居地**指定到城市，而**出生地**只指定到州）。

> [!tip] 图与可演进性
> 食物过敏的例子：为每种过敏原引入一个顶点，在人和过敏原之间连边表示过敏；再把过敏原与「哪些食物含哪些成分」的顶点集连接起来 → 可以查出每个人吃什么安全。
> **图对可演进性很好：随着你给应用加功能，图可以轻松扩展以适应应用数据结构的变化。**

##### 2.3.2 The Cypher Query Language（p52）

Cypher 是为 **Neo4j** 图数据库创建的**属性图声明式查询语言** [37]。
（名字取自电影《黑客帝国》中的一个角色，**与密码学中的 ciphers 无关** [38]。）

Example 2-3（p52）—— 插入图 2-5 左半部分：

```
CREATE
  (NAmerica:Location {name:'North America', type:'continent'}),
  (USA:Location      {name:'United States', type:'country'  }),
  (Idaho:Location    {name:'Idaho',         type:'state'    }),
  (Lucy:Person       {name:'Lucy' }),
  (Idaho) -[:WITHIN]->  (USA)  -[:WITHIN]-> (NAmerica),
  (Lucy)  -[:BORN_IN]-> (Idaho)
```

箭头记号 `(Idaho) -[:WITHIN]-> (USA)` 创建一条 label 为 `WITHIN`、尾节点为 Idaho、头节点为 USA 的边。

**查询：找出所有从美国移民到欧洲的人的名字**（即所有既有 `BORN_IN` 边指向美国境内某地点、又有 `LIVING_IN` 边指向欧洲境内某地点的顶点）。

Example 2-4（p53）：

```
MATCH
  (person) -[:BORN_IN]->  () -[:WITHIN*0..]-> (us:Location {name:'United States'}),
  (person) -[:LIVES_IN]-> () -[:WITHIN*0..]-> (eu:Location {name:'Europe'})
RETURN person.name
```

读作：找出满足以下两个条件的任意顶点（称为 `person`）：
1. `person` 有一条**出 `BORN_IN` 边**到某个顶点；从那个顶点出发，可以沿着一串出 `WITHIN` 边，最终到达一个 type 为 `Location`、其 `name` 属性等于 `"United States"` 的顶点。
2. **同一个 person 顶点**还有一条出 `LIVES_IN` 边；沿该边再沿一串出 `WITHIN` 边，最终到达 type 为 `Location`、`name` 等于 `"Europe"` 的顶点。

对每个这样的 person 顶点，返回其 `name` 属性。

> [!info] 建议复习原书图表：第 49 页 - 图 2-5
> 一句话概括：Lucy（生于 Idaho，住在 London）与 Alain（生于 Beaune，住在 London），中间夹着不同类型的 Location 顶点和 WITHIN / BORN_IN / LIVES_IN / MARRIED_TO 边；
> 核心结论是**同一张图里可以混合不同粒度（city / state / country / continent）和不同国家特有层级（法国 département/région vs 美国 county/state）的实体**。

> [!note] 多种执行方式 = 声明式的价值
> 上述描述暗示：先扫描数据库中的所有人，检查每个人的出生地和居住地，只返回满足条件的人。
> **但等价的做法是从那两个 Location 顶点反向查找**：如果 `name` 属性上有索引，可以高效找到代表 US 和 Europe 的两个顶点；然后沿**所有入 WITHIN 边**找出美国和欧洲内的所有地点（州、地区、城市等）；最后在这些地点顶点上，通过**入 BORN_IN 或 LIVES_IN 边**找人。
> 作为典型的声明式查询语言，**你不必写这些执行细节**：**查询优化器自动选择被预测为最高效的策略。**

##### 2.3.3 Graph Queries in SQL（p53）

图数据**可以**放在关系结构里（Example 2-2），但能否用 SQL 查询？**能，但有困难。**

> [!warning] 困难的本质
> 在关系数据库中，你通常**预先知道查询里需要哪些 join**。而在图查询中，**你可能需要遍历不定数量的边才能找到你要的顶点**——即 **join 的数量不是预先固定的**。
>
> 本书例子里，这出现在 Cypher 的 `() -[:WITHIN*0..]-> ()` 规则中：一个人的 `LIVES_IN` 边可能指向任意种类的地点（street、city、district、region、state…）；城市可能在 region 内、region 在 state 内、state 在 country 内……。`LIVES_IN` 边可能**直接**指向你要的地点顶点，也可能在地点层级中**隔了好几层**。
> Cypher 里 `:WITHIN*0..` 非常简洁地表达了这一点：**「沿着一条 WITHIN 边，走零次或多次」**——像正则表达式里的 `*` 运算符。

自 **SQL:1999** 起，这种「查询中变长遍历路径」的思想可以用 **recursive common table expressions（`WITH RECURSIVE` 语法）**表达。Example 2-5（p54）用该技术在 SQL 中表达同一查询（**PostgreSQL、IBM DB2、Oracle、SQL Server 支持**）——但语法相比 Cypher**非常笨拙**：

```sql
WITH RECURSIVE
  -- in_usa is the set of vertex IDs of all locations within the United States
  in_usa(vertex_id) AS (
      SELECT vertex_id FROM vertices WHERE properties->>'name' = 'United States' 
    UNION
      SELECT edges.tail_vertex FROM edges 
        JOIN in_usa ON edges.head_vertex = in_usa.vertex_id
        WHERE edges.label = 'within'
  ),
  -- in_europe is the set of vertex IDs of all locations within Europe
  in_europe(vertex_id) AS (
      SELECT vertex_id FROM vertices WHERE properties->>'name' = 'Europe' 
    UNION
      SELECT edges.tail_vertex FROM edges
        JOIN in_europe ON edges.head_vertex = in_europe.vertex_id
        WHERE edges.label = 'within'
  ),
  -- born_in_usa is the set of vertex IDs of all people born in the US
  born_in_usa(vertex_id) AS ( 
    SELECT edges.tail_vertex FROM edges
      JOIN in_usa ON edges.head_vertex = in_usa.vertex_id
      WHERE edges.label = 'born_in'
  ),
  -- lives_in_europe is the set of vertex IDs of all people living in Europe
  lives_in_europe(vertex_id) AS ( 
    SELECT edges.tail_vertex FROM edges
      JOIN in_europe ON edges.head_vertex = in_europe.vertex_id
      WHERE edges.label = 'lives_in'
  )
SELECT vertices.properties->>'name'
FROM vertices
-- join to find those people who were both born in the US *and* live in Europe
JOIN born_in_usa     ON vertices.vertex_id = born_in_usa.vertex_id 
JOIN lives_in_europe ON vertices.vertex_id = lives_in_europe.vertex_id;
```

执行步骤（1→6）：
1. 找出 `name` 属性值为 `"United States"` 的顶点，令其为 `in_usa` 集合的第一个元素；
2. 沿 `in_usa` 集合中各顶点的**所有入 `within` 边**，把它们加入同一集合，**直到所有入 within 边都被访问过**；
3. 从 `name` 为 `"Europe"` 的顶点同样开始，构造出 `in_europe` 集合；
4. 对 `in_usa` 中每个顶点，沿入 `born_in` 边找出在美国境内某地出生的人；
5. 类似地，对 `in_europe` 中每个顶点，沿入 `lives_in` 边找出住在欧洲的人；
6. 最后把两个集合**求交**（通过 join）。

> [!note] 行数对比（本章最有说服力的一组数字）
> **同一个查询在一种语言里 4 行就能写完，在另一种语言里需要 29 行** —— 这正说明**不同的数据模型是为满足不同用例而设计的**。
> **挑选适合你应用的数据模型非常重要。**

##### 2.3.4 Triple-Stores and SPARQL（p55）

- **triple-store 模型基本上与 property graph 模型等价，只是用不同的词描述同样的想法**。
- 所有信息以非常简单的**三部分语句**形式存储：**(subject, predicate, object)**。例如 `(Jim, likes, bananas)`：Jim 是 subject，likes 是 predicate（动词），bananas 是 object。

| triple 元素 | 对应关系 |
|---|---|
| **subject** | 等价于图中的一个 **vertex** |
| **object（情况 1）** | 一个**原子数据类型的值**（字符串或数字）→ 此时 triple 的 predicate 和 object 等价于 subject 顶点上**某个属性的 key 和 value**。例：`(lucy, age, 33)` 就像一个带属性 `{"age":33}` 的 lucy 顶点 |
| **object（情况 2）** | 图中的**另一个 vertex** → 此时 predicate 是图中的**一条边**，subject 是**尾顶点**，object 是**头顶点**。例：`(lucy, marriedTo, alain)` |

Example 2-6（p56）—— **Turtle** 格式（**Notation3 (N3)** 的子集 [39]）：

```
@prefix : <urn:example:>.
_:lucy     a       :Person.
_:lucy     :name   "Lucy".
_:lucy     :bornIn _:idaho.
_:idaho    a       :Location.
_:idaho    :name   "Idaho".
_:idaho    :type   "state".
_:idaho    :within _:usa.
_:usa      a       :Location.
_:usa      :name   "United States".
_:usa      :type   "country".
_:usa      :within _:namerica.
_:namerica a       :Location.
_:namerica :name   "North America".
_:namerica :type   "continent".
```

（顶点写作 `_:someName`，该名字在此文件之外没有任何含义，它存在只是因为否则我们不知道哪些 triple 指的是同一个顶点。predicate 代表边时 object 是顶点，如 `_:idaho :within _:usa`；predicate 是属性时 object 是字符串字面量，如 `_:usa :name "United States"`。）

Example 2-7（p56）—— 用**分号**对同一主语陈述多件事，重复更少、更好读：

```
@prefix : <urn:example:>.
_:lucy     a :Person;   :name "Lucy";          :bornIn _:idaho.
_:idaho    a :Location; :name "Idaho";         :type "state";   :within _:usa.
_:usa      a :Location; :name "United States"; :type "country"; :within _:namerica.
_:namerica a :Location; :name "North America"; :type "continent".
```

**The semantic web（语义网）**
- triple-store 数据模型**与语义网完全独立** —— 例：**Datomic** [40] 是一个 triple-store，但不宣称与语义网有任何关系。（注 vii：**Datomic 技术上用 5-tuple 而非 triple**，多出的两个字段是**版本控制**的元数据。）
- 语义网的根本想法简单而合理：网站已经把信息发布成**供人阅读的文本和图片**，为什么不也把信息发布成**机器可读的数据**？**RDF（Resource Description Framework）** [41] 就是为了让不同网站以一致格式发布数据，允许来自不同网站的数据被自动组合成一个 **web of data** —— 一种互联网范围的「万物数据库」。
- **现实评价**：语义网在 2000 年代早期被过度炒作，但至今**没有任何在实践中被实现的迹象**，这让很多人对它感到愤世嫉俗；它也饱受**令人眼花缭乱的缩写泛滥、过于复杂的标准提案、以及傲慢自大**之苦。
- **但拨开这些缺点**，语义网项目中也有很多好东西出来了。>**即使你对在语义网上发布 RDF 数据毫无兴趣，triple 也可以是应用很好的内部数据模型。**

**The RDF data model**
- Turtle 是 RDF 数据的**人类可读**格式。RDF 有时也写成 **XML 格式**（Example 2-8，p57），**做同样的事但冗长得多**。
- **Turtle/N3 更可取**，因为它对眼睛友好得多；而且 **Apache Jena** [42] 等工具可以在必要时自动转换不同 RDF 格式。

RDF 为了**互联网范围的数据交换**有几个怪癖：
- triple 的 subject、predicate、object 常常是 **URI**。例如 predicate 可能是 `<http://my-company.com/namespace#within>` 或 `<http://my-company.com/namespace#lives_in>`，而不仅仅是 `WITHIN` 或 `LIVES_IN`。
- **设计理由**：你应该能把你的数据与别人的数据合并；如果他们对单词 `within` 或 `lives_in` 赋予了不同含义，你不会有冲突，因为他们的 predicate 实际上是 `<http://other.org/foo#within>` 和 `<http://other.org/foo#lives_in>`。
- URL `<http://my-company.com/namespace>` **不一定需要解析出任何东西** —— 从 RDF 的角度看它只是一个 **namespace**。为避免与 `http://` URL 的潜在混淆，本节的例子使用**不可解析的 URI**，如 `urn:example:within`。好在你可以**在文件顶部一次性指定这个前缀**，然后忘了它。

**The SPARQL query language**
- **SPARQL** 是使用 RDF 数据模型的 triple-store 查询语言 [43]（**SPARQL Protocol and RDF Query Language**，读作 "sparkle"）。
- 它**早于 Cypher**，而且由于 **Cypher 的模式匹配是借用自 SPARQL 的**，它们看起来很像 [37]。

Example 2-9（p58）—— 比 Cypher 更简洁：

```
PREFIX : <urn:example:>
SELECT ?personName WHERE {
  ?person :name ?personName.
  ?person :bornIn  / :within* / :name "United States".
  ?person :livesIn / :within* / :name "Europe".
}
```

等价关系（SPARQL 中变量以问号开头）：

```
(person) -[:BORN_IN]-> () -[:WITHIN*0..]-> (location)   # Cypher
?person :bornIn / :within* ?location.                   # SPARQL
```

由于 RDF **不区分属性和边，两者都用 predicate**，你可以对匹配属性使用同样的语法：

```
(usa {name:'United States'})   # Cypher
?usa :name "United States".    # SPARQL
```

> [!note] 作者评价
> **SPARQL 是一个不错的查询语言 —— 即使语义网永远不会发生，它也可以成为应用内部使用的强大工具。**

##### Graph Databases Compared to the Network Model（p60）

> [!question] 关键对比题：图数据库是不是 CODASYL 穿着伪装的第二次降临？
> **答案：不是。** 它们在几个重要方面有区别：

| 维度 | **CODASYL / 网络模型** | **图数据库** |
|---|---|---|
| **schema 限制** | 数据库有 schema，指定**哪种记录类型可以嵌套在哪种其他记录类型里** | **没有这种限制：任何顶点都可以有一条边连到任何其他顶点** → 给应用适应变化的需求以**大得多的灵活性** |
| **访问方式** | 到达某个记录的**唯一方式是遍历某条访问路径** | 你可以**按唯一 ID 直接引用任意顶点**，或用**索引**查找具有特定值的顶点 |
| **顺序** | 记录的子元素是一个**有序集合**，数据库必须维护该顺序（**对存储布局有影响**），插入新记录的应用还必须担心新记录在这些集合中的**位置** | **顶点和边是无序的**（你只能在查询时对结果排序） |
| **查询方式** | 所有查询**都是命令式的**，难写，且容易**被 schema 变更破坏** | 如果想，你可以用命令式代码写遍历；但**大多数图数据库也支持 Cypher 或 SPARQL 这样的高级声明式查询语言** |

##### 2.3.5 The Foundation: Datalog（p60）

- **Datalog** 比 SPARQL 或 Cypher **古老得多**，1980 年代被学术界广泛研究 [44, 45, 46]。它在软件工程师中**不太知名**，但**很重要**，因为它提供了后续查询语言所建立的**基础**。
- 实践中使用：**Datomic** [40] 的查询语言就是 Datalog；**Cascalog** [47] 是在 Hadoop 上查询大数据的 Datalog 实现。（注 viii：Datomic 和 Cascalog 使用 **Clojure S-expression** 语法；本书例子使用 **Prolog 语法**，更易读，**功能上无差别**。）

**数据模型**：与 triple-store 模型类似，泛化一点。不写成 `(subject, predicate, object)`，而写成 **`predicate(subject, object)`**。

Example 2-10（p61）—— Datalog facts：

```
name(namerica, 'North America').
type(namerica, continent).
name(usa, 'United States').
type(usa, country).
within(usa, namerica).
name(idaho, 'Idaho').
type(idaho, state).
within(idaho, usa).
name(lucy, 'Lucy').
born_in(lucy, idaho).
```

Example 2-11（p61）—— 同一查询：

```
within_recursive(Location, Name) :- name(Location, Name).     /* Rule 1 */
within_recursive(Location, Name) :- within(Location, Via),    /* Rule 2 */
                                    within_recursive(Via, Name).
migrated(Name, BornIn, LivingIn) :- name(Person, Name),       /* Rule 3 */
                                    born_in(Person, BornLoc),
                                    within_recursive(BornLoc, BornIn),
                                    lives_in(Person, LivingLoc),
                                    within_recursive(LivingLoc, LivingIn).
?- migrated(Who, 'United States', 'Europe').
/* Who = 'Lucy'. */
```

> [!note] Datalog 的思维方式差异
> Cypher 和 SPARQL **直接以 SELECT 跳进来**，而 Datalog **一次迈一小步**：我们先定义**规则**告诉数据库新的 predicate。这里定义了两个新 predicate：`within_recursive` 和 `migrated`。**这些 predicate 不是存在数据库里的 triple，而是从数据或从其他规则派生出来的。**
> **规则可以引用其他规则**，就像函数可以互相调用或递归调用自身。这样，复杂查询可以**一小块一小块地搭建起来**。

**规则语义**：规则中**以大写字母开头的词是变量**；predicate 的匹配方式与 Cypher 和 SPARQL 类似。例如 `name(Location, Name)` 匹配 triple `name(namerica, 'North America')`，变量绑定为 `Location = namerica`、`Name = 'North America'`。
规则适用于：**系统能为 `:-` 运算符右侧的所有 predicate 都找到匹配时**。规则适用时，**就好像 `:-` 左侧被加入到了数据库中**（变量被替换为它们匹配到的值）。

**规则的一种应用方式（推导链）**：
1. 数据库中存在 `name(namerica, 'North America')` → 规则 1 适用 → 生成 `within_recursive(namerica, 'North America')`；
2. 数据库中存在 `within(usa, namerica)`，且上一步生成了 `within_recursive(namerica, 'North America')` → 规则 2 适用 → 生成 `within_recursive(usa, 'North America')`；
3. 数据库中存在 `within(idaho, usa)`，且上一步生成了 `within_recursive(usa, 'North America')` → 规则 2 适用 → 生成 `within_recursive(idaho, 'North America')`。

反复应用规则 1 和 2，`within_recursive` predicate 就能告诉我们数据库中包含的所有北美洲（或任何其他地点名）内的地点。然后规则 3 找出在某些 BornIn 出生并住在某些 LivingIn 的人；用 `BornIn = 'United States'`、`LivingIn = 'Europe'` 查询、把 person 留作变量 `Who` → 得到与前面 Cypher/SPARQL 相同的答案。

> [!info] 建议复习原书图表：第 62 页 - 图 2-6
> 一句话概括：用 Example 2-11 的 Datalog 规则判断 Idaho 在 North America 内的推导树/递归展开过程；
> 核心结论是**递归规则可以把「任意深度的路径」表达为两条可组合的小规则，这正是 Datalog 的力量来源**。

> [!tip] Datalog 的适用判断
> Datalog 方法**需要与其他查询语言不同的一类思考**，但它**非常强大**，因为**规则可以在不同查询中被组合和复用**。
> 对**简单的一次性查询**它**不太方便**；但如果**数据复杂**，它能**应对得更好**。

#### 2.4 Summary（p63）

> [!abstract] 第 2 章要点收敛
> 历史上，数据起初被表示为**一棵大树（层次模型）**，但它不利于表达多对多关系，于是**关系模型被发明**来解决问题。更近一些，开发者发现**有些应用也不太适合关系模型**。新的非关系「NoSQL」数据存储**分化成两个主要方向**：
> 1. **文档数据库** —— 面向「数据以**自包含文档**形式出现，文档之间关系**罕见**」的用例；
> 2. **图数据库** —— 走向相反方向，面向「**任何事物都潜在地与所有事物相关**」的用例。
>
> 三种模型（文档、关系、图）**今天都被广泛使用，各自在自己的领域里出色**。**一个模型可以用另一个模型来模拟**（例如图数据可以在关系数据库中表示），但**结果往往很别扭** —— 这就是为什么我们**为不同目的提供不同系统，而不是单一的一刀切方案**。
>
> **文档数据库和图数据库的共同点**：通常**不强制**它们所存储数据的 schema，这让应用更容易适应变化的需求。但你的应用很可能仍然假设数据具有某种结构；问题只在于 schema 是**显式的（在写时强制）**还是**隐式的（在读时处理）**。
>
> 每个数据模型都自带查询语言或框架，本章讨论了：**SQL、MapReduce、MongoDB 的 aggregation pipeline、Cypher、SPARQL、Datalog**，也提到了 **CSS 和 XSL/XPath**（不是数据库查询语言，但有有趣的相似之处）。

**本章未提及的数据模型（作者列举）**：
- **基因组数据**——研究者常需要做**序列相似性搜索**：取一个很长的字符串（代表一个 DNA 分子），去匹配一个大型的相似但不完全相同字符串的数据库。**本书描述的数据库没有一个能处理这种用法**，这就是为什么研究者写了专门的基因组数据库软件如 **GenBank** [48]。
- **粒子物理学**——数十年来一直在做 Big Data 式的大规模数据分析，**大型强子对撞机（LHC）**现在处理**数百 PB**。在这样的规模上需要**定制解决方案**才能不让硬件成本失控 [49]。
- **全文搜索**——可以说是一种经常与数据库并肩使用的数据模型。**信息检索**是一个庞大的专门学科，本书不会很细致地覆盖，但第 3 章和 Part III 会涉及**搜索索引**。

> [!question] 第 2 章自测
> 1. 「NoSQL」这个名字最初是什么？现在被追溯性地重解释成什么？采用它的四个驱动力是什么？
> 2. 什么叫 impedance mismatch？它在电子学里的原意是什么？
> 3. 为什么要用 ID 而不是纯文本字符串？这与 normalization 的关系是什么？列 3 个好处。
> 4. 层次模型（IMS）、网络模型（CODASYL）、关系模型在处理多对多时的差异；「access path」指什么？为什么它使加功能变难？
> 5. 为什么「查询优化器只需构建一次」是关系模型的关键洞察？为什么 under document vs relational **不能一概而论**哪个应用代码更简单？
> 6. "schemaless" 为什么是误导？schema-on-read vs schema-on-write，对应到动/静态类型。
> 7. 数据局部性（locality）优势成立的**边界条件**有哪些？Spanner / Oracle / Bigtable 是怎么给非文档模型提供局部性的？
> 8. 为什么 MySQL 的 ALTER TABLE 特别糟糕？
> 9. 声明式查询的三个好处；MapReduce 查询的两个可用性缺点；MongoDB aggregation pipeline 的寓意。
> 10. 同一查询 Cypher 4 行 vs SQL (WITH RECURSIVE) 29 行说明什么？
> 11. triple-store 与 property graph 的对应；为什么说图数据库**不是** CODASYL 复活（列 4 个差别）？
> 12. Datalog 的规则复用优势，以及它不适合什么？

---

### 第 3 章 Storage and Retrieval（p69）

> [!abstract] 本章主线
> 数据库在最底层只需要做两件事：**给它数据，它存起来；再问它要，它还给你。**
> 第 2 章讲的是「你（应用开发者）用什么格式给数据库数据、用什么机制再要回来」；本章**从数据库的视角**讲同一件事：**它怎么存、怎么找回来**。
> 两条主线分叉：
> - **OLTP 侧**（本章前半）：支撑数据库的**索引结构**——**LSM-Tree**（log-structured）vs **B-tree**（page-oriented / update-in-place）。
> - **OLAP 侧**（本章后半）：**列式存储**（column-oriented storage）、压缩、排序与物化聚合。
>
> 本章一句话总结：**append-only 日志 + 索引**是 OLTP 的底层直觉；**列存 + 压缩 + LSM 式写入**是 OLAP 的底层直觉。

> [!tip] 为什么应用开发者要懂存储引擎
> 你大概不会自己从零实现存储引擎，但**你需要为自己的应用选择合适的存储引擎**。而且为了**针对你的负载做调优**，你需要大致知道存储引擎在底下干什么。

#### 3.1 Data Structures That Power Your Database（p70）

**世界上最简单的数据库（两个 Bash 函数）**

```bash
#!/bin/bash
db_set () {
    echo "$1,$2" >> database
}
db_get () {
    grep "^$1," database | sed -e "s/^$1,//" | tail -n 1
}
```

演示：

```bash
$ db_set 123456 '{"name":"London","attractions":["Big Ben","London Eye"]}'
$ db_set 42 '{"name":"San Francisco","attractions":["Golden Gate Bridge"]}'
$ db_get 42
{"name":"San Francisco","attractions":["Golden Gate Bridge"]}
$ db_set 42 '{"name":"San Francisco","attractions":["Exploratorium"]}'
$ db_get 42
{"name":"San Francisco","attractions":["Exploratorium"]}
$ cat database
123456,{"name":"London","attractions":["Big Ben","London Eye"]}
42,{"name":"San Francisco","attractions":["Golden Gate Bridge"]}
42,{"name":"San Francisco","attractions":["Exploratorium"]}
```

存储格式：**一个文本文件，每行一个逗号分隔的 key-value 对**（大致像 CSV，忽略转义问题）。每次 `db_set` 都**追加到文件末尾** → 更新 key 时旧值不被覆盖 → 必须看 key 在文件中**最后一次出现**（这就是 `db_get` 里 `tail -n 1` 的作用）。

> [!note] 「log」这个词在本书中的含义（重要）
> **log** 通常被用来指 application log（应用输出描述正在发生什么的文本）。但在本书中，log 用的是**更一般的含义：append-only 的记录序列**。它不必是人类可读的；它可以是二进制的，只给其他程序读。
> 和 `db_set` 一样，**许多数据库内部使用 log（append-only 数据文件）**。真实数据库还有更多问题要处理（并发控制、回收磁盘空间以免 log 无限增长、处理错误和部分写入的记录），但基本原理相同。**日志极其有用，本书后面还会多次遇到它。**

**性能分析**
- `db_set` 性能好：**追加到文件通常非常高效**。
- `db_get` 性能糟糕：**每次查找 key 都要从头到尾扫描整个数据库文件**。用算法术语说，查找代价是 $O(n)$：**记录数 $n$ 翻倍，查找时间翻倍**。

> [!warning] 关键 trade-off：索引（本章最重要的权衡）
> 为了高效找到某个 key 的值，我们需要一个不同的数据结构：**索引（index）**。
> 它们的共同思想是**保留一些额外的元数据作为"路标"，帮你定位想要的数据**。如果想用几种不同方式搜索同一份数据，可能需要在数据的不同部分上建**几个不同的索引**。
>
> **索引是从主数据派生出来的附加结构。** 增删索引**不影响数据库内容**，只影响查询性能。维护附加结构**带来开销，尤其在写方面**：
> - 就写而言，**很难打败简单地追加到文件**，因为那是可能的最简单写操作；
> - **任何索引通常都会拖慢写**，因为每次写数据时索引也需要更新。
>
> **存储系统的核心权衡：选得好的索引加速读查询，但每个索引都拖慢写。** 因此数据库**默认通常不会索引所有东西**，而是要求你（应用开发者或 DBA）**利用你对应用典型查询模式的了解手工选择索引**。

##### 3.1.1 Hash Indexes（p72）

键值存储的索引是最简单的一种，它不是唯一能索引的数据类型，但很常见，也是更复杂索引的**有用积木**。
键值存储很像大多数编程语言里的 dictionary 类型，通常用 **hash map（hash table）** 实现。既然内存里已有 hash map，为什么不用它来索引磁盘上的数据？

**最简单的索引策略**（假设数据存储只由追加到文件组成）：在**内存**中保存一个 hash map，把**每个 key 映射到数据文件中的一个字节偏移量（byte offset）**，即可以找到该值的位置（图 3-1）。
- 每当向文件追加新的键值对时，同时**更新 hash map**以反映刚写入数据的偏移量（这对插入新 key 和更新已有 key 都适用）；
- 查找值时，用 hash map 找到数据文件中的偏移量，**seek 到那个位置，读取值**。

> [!info] 建议复习原书图表：第 72 页 - 图 3-1
> 一句话概括：一个简单的 key-value 日志 + 指向每个 key 在文件中偏移量的内存 hash map；
> 核心结论是**索引只是"侧link+偏移"这样一层派生元数据，追加写 + 内存 hash 索引就能获得高性能读写**——这正是 Bitcask 的做法。

这听起来过于简单，**但它确实是可行的方案**。事实上这基本就是 **Bitcask**（**Riak** 的默认存储引擎）所做的 [3]。

| Bitcask 特性 | 说明 |
|---|---|
| 性能 | 高性能读写 |
| **前提** | **所有 key 必须能放进可用 RAM**（因为 hash map 完全保存在内存） |
| value 可以超过内存 | value 占的空间可以大于可用内存，因为**只需一次磁盘 seek**就能加载；如果那部分数据文件已在文件系统缓存里，读取**根本不需要任何磁盘 I/O** |
| 适用负载 | **每个 key 的值被频繁更新**的情况。例如：key = 猫视频 URL，value = 播放次数（每次有人点播放就加一）。这类负载写很多但**不同 key 不太多**——即**每个 key 有大量写入**，把所有 key 放内存是可行的 |

**如何避免磁盘被写满：compaction（压缩）**

做法（图 3-2、3-3）：
1. 把 log 拆成**一定大小**的段（segment）：当段文件达到某个大小就**关闭它**，后续写入写到一个新的段文件；
2. 然后对这些段做 **compaction**：**丢弃 log 中重复的 key，只保留每个 key 的最近一次更新**；
3. 而且，由于 compaction 常常让段**变小**（假设一个 key 在一个段内平均被覆盖多次），我们可以**在 compaction 的同时把多个段合并（merge）到一起**（图 3-3）。
4. **段写入后永不被修改**，所以合并后的段写到一个**新文件**。对**已冻结（frozen）段**的合并与压缩可以在**后台线程**进行，期间我们仍可用**旧段文件**正常服务读写请求。合并完成后，**把读请求切换到新的合并段**，然后旧段文件就可以直接删除。

> [!info] 建议复习原书图表：第 73 页 - 图 3-2 / 第 74 页 - 图 3-3
> 图 3-2 是 key-value 更新日志的 compaction（计数每个猫视频播放次数），只保留每个 key 的最近值；图 3-3 是同时进行 compaction 与段合并。
> 核心结论：**压缩+合并能在后台维持极少数的段，从而避免 hash map 太多、避免磁盘耗尽。**

**多段时的查找**：每个段各有自己的内存 hash table（key → 文件偏移）。查找某 key 时，**先查最近段的 hash map**，key 不在则查次新段，以此类推。**合并过程保持段的数量很少，所以查找不需要检查很多 hash map。**

**真实实现中的五个关键细节**

| 问题 | 解决方案 |
|---|---|
| **File format** | CSV 不是 log 的好格式。用**二进制格式更快更简单**：先编码字符串的**字节长度**，后跟原始字符串（**无需转义**） |
| **Deleting records** | 删除 key 及其值时，必须向数据文件**追加一个特殊的删除记录（有时称为 tombstone，墓碑）**。合并日志段时，tombstone 告诉合并过程**丢弃被删 key 的所有先前值** |
| **Crash recovery** | 数据库重启时内存 hash map 丢失。原则上可以通过**从头到尾读整个段文件**重建，但如果段文件很大会很久，**让服务器重启很痛苦**。**Bitcask 通过在磁盘上保存每个段 hash map 的快照来加速恢复**，可以更快加载进内存 |
| **Partially written records** | 数据库可能在任何时候崩溃，包括**向 log 追加记录到一半**的时候。**Bitcask 文件包含校验和（checksums）**，使日志中这样损坏的部分能被检测并忽略 |
| **Concurrency control** | 由于写是以**严格顺序追加到 log**，一个常见实现选择是**只有一个写线程**。数据文件段是 append-only 且其他方面不可变的，所以可以被**多个线程并发读** |

> [!note] 为什么 append-only 设计好（三条理由）
> 乍一看 append-only log 很浪费：为什么不原地更新文件、用新值覆盖旧值？但 append-only 设计在多方面是有益的：
> 1. **追加和段合并都是顺序写操作**，通常**比随机写快得多**，尤其在**机械旋转磁盘**上。在闪存 SSD 上顺序写在某种程度也更可取 [4]。
> 2. **如果段文件是 append-only 或不可变的，并发和崩溃恢复就简单得多**。例如你不需要担心"崩溃发生在值被覆盖时，留下一个 part 旧 part 新拼接在一起的文件"这种情况。
> 3. **合并旧段避免了数据文件随时间碎片化**的问题。

**哈希索引的两个局限**（引出下一节）：
1. **hash table 必须放得进内存**，所以如果你有非常大量的 key 就不走运了。原则上可以维护磁盘上的 hash map，但**很难让磁盘 hash map 性能好**——它需要**大量随机访问 I/O**，满时扩容代价高，且**hash 冲突**需要麻烦的逻辑 [5]。
2. **范围查询不高效**。例如你无法轻易扫描 `kitty00000` 到 `kitty99999` 之间的所有 key——你得**在 hash maps 里逐个查找每个 key**。

##### 3.1.2 SSTables and LSM-Trees（p76）

在图 3-3 中，每个 log-structured 存储段都是**一系列 key-value 对**，它们**按写入顺序出现**，log 中较晚的值**优先生效**于较早的值。除此之外，文件中 key-value 对的顺序无关紧要。

现在做一个**简单的格式改动**：**要求 key-value 对的序列按 key 排序**。乍一看这会破坏我们使用顺序写的能力，但这个担心很快会被打消。这个格式叫 **Sorted String Table**，简称 **SSTable**。我们还要求**每个 key 在每个合并段文件中只出现一次**（compaction 过程已保证）。

**SSTable 相比「带 hash 索引的 log 段」的三个大优势**

**1. 合并段简单高效，即使文件大于可用内存**
方法像 mergesort 算法用的那种（图 3-4）：**并排开始读输入文件，看每个文件的第一个 key，把排序顺序上最小的 key 拷到输出文件，然后重复**。这产生一个新的、**同样按 key 排序**的合并段文件。

> [!info] 建议复习原书图表：第 76 页 - 图 3-4
> 一句话概括：多个 SSTable 段用归并排序的方式合并，每个 key 只保留最近的值；
> 核心结论：**归并使"大于内存的段合并"成为可能，因为只需要顺序读+顺序写，不需要随机访问。**

**同一 key 出现在多个输入段怎么办？** 记住每个段包含在某个时间段内写入数据库的所有值。这意味着**一个输入段中的所有值必定比另一个段中的所有值更新**（假设我们总是合并相邻的段）。当多个段包含同一个 key 时，**保留来自最近段的值，丢弃较旧段中的值**。

**2. 不再需要把「所有 key」的索引保存在内存里**
例（图 3-5）：你要找 key `handiwork`，但不知道它在段文件中的确切偏移。然而你知道 `handbag` 和 `handsome` 的偏移，**因为排序，你知道 `handiwork` 必定出现在这两者之间**。于是你可以**跳到 `handbag` 的偏移并从那里开始扫描**，直到找到 `handiwork`（或者没找到，如果 key 不在文件中）。
- 你仍需要一个内存索引告诉你**某些 key** 的偏移，但**它可以是稀疏的（sparse）：每几 KB 段文件一个 key 就够了**，因为几 KB 可以被非常快地扫描。
- 注 i：如果所有 key 和 value 都是**固定大小**，你就能在段文件上做**二分查找**并完全省掉内存索引。但实践中它们通常是**变长的**，如果没有索引就很难判断一条记录在哪里结束、下一条从哪里开始。

**3. 可以对记录分块压缩**
由于读请求本来就需要扫描请求范围内的若干 key-value 对，可以**把这些记录分组成一个 block，在写入磁盘之前压缩它**（图 3-5 中的阴影区域）。稀疏内存索引的每个条目就**指向一个压缩块的开头**。
**除了节省磁盘空间，压缩还降低了 I/O 带宽占用。**

**Constructing and maintaining SSTables（如何构造和维护 SSTable）**

问题：如何一开始就让数据按 key 排序？我们的**输入写入可以以任意顺序发生**。

> [!note] 关键解答：在内存里维护有序结构比在磁盘上容易得多
> 在磁盘上维护有序结构是可能的（见下一节 B-Trees），但**在内存里维护它容易得多**。有很多众所周知可用的树数据结构，比如**红黑树（red-black trees）**或 **AVL 树** [2]。用这些数据结构，你可以**以任意顺序插入 key 并按排序顺序读回它们**。

**完整的 LSM 存储引擎工作流（4 步）**

1. **写入进来时，把它加到内存中的平衡树数据结构**（例如红黑树）。这个内存中的树有时被称为 **memtable**。
2. **当 memtable 大于某个阈值——通常是几兆字节（typically a few megabytes）——就把它作为 SSTable 文件写到磁盘**。这可以高效完成，因为**树已经保持 key-value 对按 key 排序**。新的 SSTable 文件成为数据库**最近的段**。**在 SSTable 被写到磁盘的同时，写入可以继续到新的 memtable 实例。**
3. **为读请求服务时**：**先在 memtable 里找 key，然后在最近的磁盘段里找，然后在次旧的段里找，以此类推。**
4. **不时地**，在后台运行一个 **merging 和 compaction 过程**来**合并段文件**并**丢弃被覆盖或被删除的值**。

> [!warning] 唯一问题与修补
> 问题：这个方案只在**数据库崩溃**时有麻烦——**最近的写入（在 memtable 中但还没写到磁盘）会丢失**。
> 修补：在磁盘上**保留一个单独的 log，每次写入立即追加到它**——就像上一节那样。**那个 log 不是排序的，但这没关系**，因为它唯一的目的就是**崩溃后恢复 memtable**。**每当 memtable 被写成一个 SSTable，相应的 log 就可以被丢弃。**

**Making an LSM-tree out of SSTables**

- 这里描述的算法本质上就是 **LevelDB** [6] 和 **RocksDB** [7] 所用的——它们是被设计成**嵌入到其他应用中**的键值存储引擎库。除其他用途外，**LevelDB 可以在 Riak 中作为 Bitcask 的替代品**。类似的存储引擎用于 **Cassandra 和 HBase** [8]，两者都受 **Google 的 Bigtable 论文** [9] 启发（该论文引入了 **SSTable** 和 **memtable** 这两个术语）。
- 这种索引结构最初由 **Patrick O'Neil 等人**在"**Log-Structured Merge-Tree（LSM-Tree）**"名下描述 [10]，建立在更早的 **log-structured filesystems** 工作之上 [11]。**基于"合并与压缩有序文件"这一原理的存储引擎通常被称为 LSM 存储引擎。**
- **Lucene**（Elasticsearch 和 Solr 使用的全文搜索索引引擎）用**类似方法存储它的 term dictionary** [12, 13]。全文索引比键值索引复杂得多，但基于类似的想法：**给定搜索查询中的一个词，找出所有提到该词的文档（网页、产品描述等）**。这用一个键值结构实现：**key 是一个词（term），value 是包含该词的所有文档的 ID 列表（postings list）**。在 Lucene 中，**从 term 到 postings list 的这个映射保存在类 SSTable 的有序文件中，并在后台按需合并** [14]。

**Performance optimizations（性能优化）**

| 优化 | 说明 |
|---|---|
| **Bloom filter（布隆过滤器）** [15] | **LSM-tree 算法在查找数据库中不存在的 key 时会很慢**：你必须检查 memtable，然后一路检查直到最旧的段（可能每段都要读磁盘），才能确定 key 不存在。为优化这类访问，存储引擎通常使用额外的 **Bloom filter**。**Bloom filter 是一种内存高效的数据结构，用于近似地表示一个集合的内容。它能告诉你某个 key 是否不在数据库中**，从而为不存在的 key 省掉许多不必要的磁盘读 |
| **Size-tiered compaction（大小分层压缩）** | **较新、较小的 SSTable 被依次合并成较旧、较大的 SSTable**。**HBase** 使用；**Cassandra 两者都支持** [16] |
| **Leveled compaction（分层压缩）** | **key 范围被拆分到更小的 SSTable，较旧的数据被移到单独的"level"**，这让压缩能够**更增量地进行**并**使用更少的磁盘空间**。**LevelDB 和 RocksDB 使用 leveled compaction**（LevelDB 因此得名）[16] |

> [!note] LSM-tree 的基本思想很简单也很有效
> 尽管有许多微妙之处，**LSM-tree 的基本思想——保持一个在后台合并的 SSTable 级联（cascade）——是简单而有效的。即使数据集远大于可用内存，它也能继续良好工作。**
> **由于数据以排序顺序存储，你可以高效执行范围查询**（扫描某个最小值以上、某个最大值以下的所有 key）；
> **由于磁盘写入是顺序的，LSM-tree 能支持惊人的高写入吞吐量。**

##### 3.1.3 B-Trees（p79）

> [!warning] 原文缺失提示
> 语料中印刷页码 80–84 之间的若干页（原书此处为若干整页图）**未提取出文本**，直接跳转到下一句。正文语义连续（仍是 B-Tree 一节），图 3-6（用 B-tree 索引查找 key）与图 3-7（通过分裂页来增长 B-tree）的说明文字仍存。此处如实标注。

- B-tree **1970 年被引入** [17]，不到 10 年后就被称为"**ubiquitous（无处不在）**" [18]，经受住了时间的考验。它**几乎仍是所有关系数据库中的标准索引实现，许多非关系数据库也用它**。
- 我们已经讨论的 log-structured 索引正在获得认可，但**它们不是最常见的索引类型**。**最广泛使用的索引结构相当不同：B-tree。**

**设计哲学的根本差异**

| 维度 | Log-structured 索引（LSM） | **B-tree** |
|---|---|---|
| 单元 | **variable-size segments（可变大小段）**，通常**几兆字节或更大**，总是**顺序写一个段** | **fixed-size blocks or pages（固定大小的块或页）**，传统上 **4 KB**（有时更大），**一次读或写一页** |
| 与硬件的对应 | — | **更贴近底层硬件**，因为磁盘也是按固定大小块排列的 |

- **每个页可以用一个地址或位置来标识**，这允许**一个页引用另一个页**——**类似指针，但在磁盘上而不是内存里**。我们可以用这些页引用来**构造一棵页的树**（图 3-6）。
- **一个页被指定为 B-tree 的 root**；无论何时你想在索引里查找 key，都从这里开始。**该页包含若干 key 和对子页的引用。每个子页负责一段连续的 key 范围，引用之间的那些 key 指示了这些范围之间的边界在哪。**
- 图 3-6 的例子中我们要找 key **251**，所以我们知道需要跟随**边界 200 和 300 之间的那个页引用**。这把我们带到一个看起来相似的页，它进一步把 200–300 范围拆分成子范围。**最终我们到达一个包含单个 key 的页（leaf page，叶页）**，它要么**内联包含每个 key 的值**，要么**包含指向可以找到这些值的页的引用**。

> [!info] 建议复习原书图表：第 80 页 - 图 3-6 / 第 81 页 - 图 3-7
> 图 3-6 展示用 B-tree 索引查找一个 key（沿根→内部页→叶页逐层收敛）；图 3-7 展示因插入导致页溢出而把页分裂成两个半满页。
> 核心结论：**B-tree 通过"固定大小页 + 分裂"保持树平衡，从而保证 $O(\log n)$ 深度；代价是必须原地覆写页，需要 WAL 与闩（latch）保护。**

**分支因子（branching factor）**：B-tree 中一个页里对子页的**引用数量**叫分支因子。例如图 3-6 中分支因子是**六**。实践中，分支因子取决于存储页引用和范围边界所需的空间，但**通常是几百**。

**写入操作**
- **更新已有 key 的值**：找到包含该 key 的**叶页**，**改变该页中的值**，**把该页写回磁盘**（**对该页的所有引用都保持有效**）。
- **添加新 key**：找到**其范围包含新 key 的页**并把它加到那个页。**如果该页中没有足够空闲空间容纳新 key，就把它分裂成两个半满的页，并更新父页以反映 key 范围的新细分**——见图 3-7。（注 ii：**向 B-tree 插入新 key 相当直观，但删除一个（同时保持树平衡）则稍微复杂些** [2]。）

**平衡性与深度（关键数字）**

> [!note] 这个算法保证树保持平衡：**一个有 $n$ 个 key 的 B-tree 总是有 $O(\log n)$ 的深度。**
> **大多数数据库能装进一棵三层或四层深的 B-tree**，所以你不需要跟随很多页引用就能找到你要的页。
> **具体数字：一棵有 4 KB 页、分支因子 500 的四层树，最多能存 256 TB。**

**Making B-trees reliable（让 B-tree 可靠）**

- **B-tree 的底层基本写操作是「用新数据覆写磁盘上的一个页」。** 这里假设**覆写不改变页的位置**；即**该页被覆写时，所有指向它的引用都保持原样**。
- 这与 log-structured 索引（LSM-trees）形成**鲜明对比**——后者**只向文件追加（并最终删除过时文件），从不原地修改文件**。
- 可以把覆写磁盘上的一个页想象成**实际的硬件操作**：
  - 在**机械硬盘**上，这意味着**把磁头移到正确的位置，等待旋转盘片上正确的位置转过来，然后用新数据覆写相应的扇区**；
  - 在 **SSD** 上发生的事情要复杂一些，因为 **SSD 必须一次擦除并重写存储芯片相当大的块** [19]。
- **而且，某些操作需要覆写几个不同的页。** 例如，如果因为插入导致页过满而**分裂页**，你需要**写被分裂的两个页，并覆写它们的父页以更新对两个子页的引用**。**这是个危险的操作**，因为如果数据库**在只有部分页被写入之后崩溃**，你最终会得到一个**损坏的索引**（例如可能存在一个**不属于任何父页的孤儿页**）。

> [!note] WAL（write-ahead log / redo log）
> 为了让数据库对崩溃有弹性，B-tree 实现通常会在磁盘上包含一个附加数据结构：**write-ahead log（WAL，也叫 redo log）**。
> 这是一个 **append-only 文件，每个 B-tree 修改在应用到树本身的页之前必须先写入它**。当数据库崩溃后恢复时，**这个 log 被用来把 B-tree 恢复到一致状态** [5, 20]。

**并发控制**：原地更新页的额外复杂之处是，**如果多个线程要同时访问 B-tree，就需要仔细的并发控制**——否则一个线程可能看到处于不一致状态的树。这通常通过**用 latches（lightweight locks，轻量锁）保护树的数据结构**来完成。
**Log-structured 方法在这方面更简单**——因为它们在**后台做所有合并**，**不干扰进来的查询**，并**不时原子地把旧段换成新段**。

**B-tree optimizations（五个优化）**

1. **Copy-on-write（写时复制）**：某些数据库（如 **LMDB**）**不用覆写页 + WAL 做崩溃恢复，而是用 copy-on-write 方案** [21]。**一个被修改的页被写到不同的位置，并创建树中父页的新版本指向新位置**。这个方法**对并发控制也有用**（见 §7.4.2 Snapshot Isolation and Repeatable Read，p237）。
2. **缩写 key，节省页空间**：**不存整个 key，而是缩写它**。尤其在**树内部的页**上，**key 只需提供足够信息充当 key 范围之间的边界**。**往页里塞进更多 key 让树有更高的分支因子，从而层数更少**。（注 iii：这个变体有时被称为 **B+ tree**，尽管这个优化太常见了，以至于常常不与其他 B-tree 变体区分。）
3. **叶页顺序落盘**：一般来说页可以放在磁盘上任何地方，**没有任何东西要求具有相邻 key 范围的页在磁盘上也相邻**。如果查询需要**按排序顺序扫描大部分 key 范围**，那种逐页布局可能低效，因为**读取的每一页都可能需要一次磁盘寻道**。因此许多 B-tree 实现试图**让树布局成叶页在磁盘上按顺序出现**。然而，**随着树增长，很难维持这种顺序**。相比之下，**由于 LSM-tree 在合并时一次性重写存储的很大一部分，它们更容易让顺序的 key 在磁盘上彼此靠近**。
4. **给树加额外指针**：例如**每个叶页可以有指向其左右兄弟页的引用**，这允许**按序遍历 key 而不用跳回父页**。
5. **B-tree 变体如 fractal trees（分形树）** [22]，**借鉴了一些 log-structured 的思想来减少磁盘寻道**（并且它们**与分形毫无关系**）。

##### 3.1.4 Comparing B-Trees and LSM-Trees（p83）

> [!note] 经验法则
> 尽管 B-tree 实现通常比 LSM-tree 实现更成熟，LSM-tree 因其性能特性也很有意思。
> **作为经验法则：LSM-tree 通常写入更快，而 B-tree 被认为读取更快** [23]。
> **LSM-tree 上的读通常较慢**，因为它们**必须检查几个不同的数据结构和处于不同压缩阶段的 SSTable**。
>
> **但基准测试往往是不确定的，且对负载细节很敏感。你需要用你特定的负载测试系统才能做有效比较。**

**Advantages of LSM-trees（LSM 树的优点）**

> [!warning] 必考概念：write amplification（写放大）
> - **B-tree 索引必须把每一份数据至少写两次：一次到 write-ahead log，一次到树页本身**（**页分裂时可能还要再写**）。还有**必须一次写整页**带来的开销，**即使那一页里只有几个字节变了**。有些存储引擎甚至**把同一页覆写两次**，以避免断电时留下部分更新的页 [24, 25]。
> - **Log-structured 索引也因为 SSTable 的反复 compaction 和 merging 而多次重写数据。**
> - **这种效应——一次数据库写入导致在数据库生命周期内向磁盘写入多次——被称为 write amplification（写放大）。** 它在 **SSD** 上尤其值得关注，因为 **SSD 只能覆写块有限次然后就磨损了**。
>
> 在**写密集型应用**中，性能瓶颈可能是**数据库写磁盘的速率**。在这种情况下，**写放大有直接的性能代价：存储引擎向磁盘写得越多，在可用磁盘带宽内它每秒能处理的写就越少。**

**LSM 树优势的四条具体理由**

1. **更高的写入吞吐**，部分因为**它们有时有更低的写放大**（虽然这取决于存储引擎配置和负载），部分因为**它们顺序写入紧凑的 SSTable 文件，而不必覆写树中的几个页** [26]。这个差异**在机械硬盘上尤其重要**，因为**顺序写远快于随机写**。
2. **LSM-tree 能被更好地压缩**，因此**通常在磁盘上产生比 B-tree 更小的文件**。B-tree 存储引擎因**碎片化**留下一些未使用的磁盘空间：**当一个页被分裂、或一行放不进已有页时，页中有些空间就未被使用**。由于 LSM-tree **不是面向页的**且**周期性重写 SSTable 以消除碎片**，它们有**更低的存储开销，尤其在使用 leveled compaction 时** [27]。
3. **在许多 SSD 上，固件内部使用 log-structured 算法把随机写转换为底层存储芯片上的顺序写**，因此存储引擎写模式的影响没那么显著 [19]。但**更低的写放大和更少的碎片在 SSD 上仍然有利：更紧凑地表示数据允许在可用 I/O 带宽内处理更多读写请求。**

**Downsides of LSM-trees（LSM 树的缺点）**

> [!warning] 缺点 1：compaction 干扰正在进行的读写
> **压缩过程有时会干扰正在进行的读写的性能。** 即使存储引擎试图**增量地执行压缩且不影响并发访问**，**磁盘资源有限**，所以很容易发生**一个请求需要等待磁盘完成一次昂贵的压缩操作**。
> **对吞吐量和平均响应时间的影响通常很小，但在更高的百分位上**（见第 13 页 Describing Performance），**log-structured 存储引擎的查询响应时间有时会相当高，而 B-tree 可以更可预测** [28]。

> [!warning] 缺点 2：高写入吞吐下的带宽争抢 → 可能耗尽磁盘（必考）
> **在高写入吞吐量的情况下，压缩会带来另一个问题：磁盘有限的写带宽需要在「初次写入（记录日志和把 memtable flush 到磁盘）」与「后台运行的压缩线程」之间共享。**
> - 写入一个空数据库时，**全部磁盘带宽可用于初次写入**；
> - 但**数据库越大，压缩需要的磁盘带宽就越多**。
> - 如果**写入吞吐量高且压缩配置不当**，就可能发生**压缩跟不上进来写入的速率**。
> - 这种情况下，**磁盘上未合并段的数量持续增长，直到你耗尽磁盘空间**，而且**读也会变慢，因为它们需要检查更多段文件**。
> - **通常，基于 SSTable 的存储引擎不会限制进入写入的速率，即使压缩跟不上**——所以**你需要显式的监控来检测这种情况** [29, 30]。

> [!note] B-tree 在事务上的优势（第 7 章的伏笔）
> **B-tree 的一个优点是「每个 key 在索引中恰好存在于一处」，而 log-structured 存储引擎可能在不同段中有同一个 key 的多个副本。**
> 这一点让 **B-tree 在想要提供强事务语义的数据库中更有吸引力**：在**许多关系数据库中，事务隔离是用「key 范围上的锁」实现的，而在 B-tree 索引中，这些锁可以直接挂在树上** [5]。第 7 章会更详细讨论。

> [!tip] 本章立场
> **B-tree 深深根植于数据库的架构中，并为许多负载提供持续良好的性能，因此它们不太可能很快消失。在新的数据存储中，log-structured 索引正变得越来越流行。**
> **没有什么快速简单的规则来判断哪种存储引擎更适合你的用例，所以值得凭经验测试。**

##### 3.1.5 Other Indexing Structures（p85）

到目前为止我们只讨论了**键值索引**，它**像关系模型中的主键索引（primary key index）**。**主键唯一标识关系表中的一行、文档数据库中的一份文档、图数据库中的一个顶点。** 数据库中的其他记录可以通过主键（或 ID）引用那一行/文档/顶点，索引用**来解析这种引用**。

**二级索引（secondary indexes）**
- 关系数据库中用 `CREATE INDEX` 在同一张表上创建**多个二级索引**也极为常见，它们**常常对高效执行 join 至关重要**。例：图 2-1 中你大概会**在 `user_id` 列上建二级索引**以便找出各表中属于同一用户的所有行。
- **二级索引可以轻易地从键值索引构造出来。主要区别是 key 不唯一**——即可能有**许多行（文档、顶点）拥有同一个 key**。
- 两种解法：**(a) 让索引中的每个值成为匹配行标识符的列表**（像全文索引中的 postings list）；**(b) 通过给 key 追加一个行标识符使它唯一**。
- 无论哪种，**B-tree 和 log-structured 索引都可以用作二级索引**。

**（1）Storing values within the index（把值存在索引里）**

索引中的 key 是查询要搜索的东西，而 **value 可以是两种东西之一**：**它可以是实际的那一行（文档、顶点）**，或者**它可以是「存放在别处的那一行」的引用**。后一种情况下，**行存放的地方叫 heap file（堆文件）**，它**以无特定顺序存储数据**（可以是 append-only 的，也可以跟踪被删的行以便之后用新数据覆盖它们）。

| 方案 | 说明 |
|---|---|
| **heap file** | 常见，因为**当存在多个二级索引时它避免了数据重复**：每个索引只引用 heap file 中的一个位置，**实际数据保存在一处** |
| **clustered index（聚簇索引）** | 有时从索引到 heap file 的**额外一跳对读来说性能损失太大**，所以**直接把被索引的行存进索引里更好**。例：**MySQL InnoDB 中，表的主键总是一个聚簇索引，二级索引引用主键（而不是 heap file 位置）** [31]；**SQL Server 中你可以为每张表指定一个聚簇索引** [32] |
| **covering index / index with included columns（覆盖索引 / 带包含列的索引）** | 介于两者之间的折中：**把表的部分列存在索引里** [33]。这让**某些查询只用索引就能回答**（此时称该索引**cover 了这个查询**）[32] |

**heap file 方式下更新的复杂性**：
- 在**不改变 key 的情况下更新值时**，heap file 方式**可以相当高效**：**只要新值不大于旧值，记录可以原地覆盖**。
- **如果新值更大就更复杂**，因为它**可能需要移到 heap 中有足够空间的新位置**。那种情况下，**要么所有索引都需要更新以指向记录的新 heap 位置，要么在旧的 heap 位置留下一个转发指针（forwarding pointer）** [5]。

> [!warning] 与任何数据重复一样
> **聚簇索引和覆盖索引可以加速读，但它们需要额外存储，并可能增加写上的开销。数据库还需要付出额外的努力来强制事务保证，因为应用不应看到由这种重复引起的不一致。**

**（2）Multi-column indexes（多列索引）**

到目前为止讨论的索引**只把单个 key 映射到一个值**。如果我们需要**同时查询表的多个列（或文档的多个字段）**，那就不够了。

- **concatenated index（级联索引）**：最常见的多列索引类型，它**简单地把几个字段组合成一个 key，通过把一列追加到另一列后面**（**索引定义指定了字段连接的顺序**）。
  - 类比：**老式纸质电话簿**，提供一个 `(lastname, firstname)` → phone number 的索引。
  - **由于排序顺序**，该索引可用于**找出所有某个姓氏的人**，或**所有某个 lastname-firstname 组合的人**。
  - **但如果想找出所有某个名字（firstname）的人，这个索引就没用了。**
- **Multi-dimensional indexes（多维索引）**：同时查询若干列的**更通用方式**，**对地理空间数据尤其重要**。

> [!note] 为什么普通 B-tree/LSM 做不了二维范围查询（必考题）
> 例：一个餐厅搜索网站要查找用户当前查看的矩形地图区域内的所有餐厅，这需要像这样的**二维范围查询**：
> ```sql
> SELECT * FROM restaurants WHERE latitude  > 51.4946 AND latitude  < 51.5079
>                             AND longitude > -0.1162 AND longitude < -0.1004;
> ```
> **一个标准的 B-tree 或 LSM-tree 索引无法高效回答这类查询**：它可以给你**某个纬度范围内的所有餐厅（但经度任意）**，或**某个经度范围内的所有餐厅（但从北极到南极之间任意纬度）**，但**不能同时给两者**。
>
> 一个选项是用 **space-filling curve（空间填充曲线）**把一个二维位置**转换成单个数字**，然后用常规的 B-tree 索引 [34]。
> 更常见的是使用**专门的空间索引如 R-trees**。例如 **PostGIS 用 PostgreSQL 的 Generalized Search Tree 索引设施把地理空间索引实现为 R-trees** [35]。

**多维索引不只是给地理位置用**（有意思的推广）：
- 电商网站上可以用一个三维索引在 **(red, green, blue)** 维度上搜索特定颜色范围的产品；
- 天气观测数据库上可以用 **(date, temperature)** 的二维索引来高效搜索 2013 年间温度在 25 到 30℃ 之间的所有观测。
- **用一维索引**，你要么必须**扫描 2013 年的所有记录（不管温度）再按温度过滤**，要么反过来。**2D 索引可以同时按时间戳和温度收窄。** 这项技术被 **HyperDex** 使用 [36]。

**（3）Full-text search and fuzzy indexes（全文搜索与模糊索引）**

到目前为止讨论的所有索引**都假设你有精确的数据**，并允许**查询某个 key 的精确值、或某个具有排序顺序的 key 的一个范围内的值**。它们**不允许你搜索相似的 key**，比如拼错的词。**这种模糊查询需要不同的技术。**

- 全文搜索引擎通常允许：**把一个词的搜索扩展为包含该词的同义词**、**忽略词的语法变化**、**搜索同一文档中彼此靠近的词出现**，以及支持依赖文本语言学分析的各种其他特性。
- 为了对付文档或查询中的错别字，**Lucene 能在一定编辑距离（edit distance）内搜索文本中的词**（**编辑距离为 1 意味着有一个字母被添加、删除或替换**）[37]。
- Lucene 的 term dictionary 使用**类 SSTable 结构**，这要求**一个小的内存索引告诉查询需要在有序文件的哪个偏移量找某个 key**。
  - **在 LevelDB 中，这个内存索引是「某些 key 的稀疏集合」**；
  - **但在 Lucene 中，内存索引是「关于 key 中字符的有穷状态自动机」，类似 trie** [38]。**这个自动机可以被转换成 Levenshtein 自动机，它支持在给定编辑距离内高效搜索词** [39]。

**（4）Keeping everything in memory（把所有东西放内存）**

本章到目前为止讨论的数据结构**都针对磁盘的限制提供了答案**。与内存相比，**磁盘很难对付**。无论是磁盘还是 SSD，**如果你想要读写性能良好，磁盘上的数据都需要精心布局**。我们容忍这种别扭，因为磁盘有两个显著优点：**它们是持久的**（断电后内容不丢失），**每 GB 成本比 RAM 低**。

> [!note] 三个反直觉的判断
> 1. **随着 RAM 变便宜，每 GB 成本这一论据正在被侵蚀。** 许多数据集根本没那么大，所以**完全把它们放在内存里是相当可行的**（可能分布在若干台机器上）。这导致了**内存数据库**的发展。
> 2. **内存数据库的持久性**可以用这些方式实现：**特殊硬件（如电池供电的 RAM）**、**把变更日志写到磁盘**、**周期性把快照写到磁盘**、或**把内存状态复制到其他机器**。
> 3. **Counterintuitively（反直觉地），内存数据库的性能优势并不来自「它们不需要从磁盘读」。** 即使是基于磁盘的存储引擎，**如果你有足够内存，它可能永远不需要从磁盘读**，因为**操作系统反正会把最近使用的磁盘块缓存在内存里**。相反，它们更快是因为**它们可以避免「把内存数据结构编码成可写到磁盘的形式」的开销** [44]。

**产品例子**

| 产品 | 类型 |
|---|---|
| **Memcached** | 内存键值存储，**仅打算用于缓存**，机器重启丢数据是可接受的 |
| **VoltDB、MemSQL、Oracle TimesTen** | 带关系模型的内存数据库；厂商声称通过**消除与管理磁盘上数据结构相关的所有开销**可以提供巨大性能提升 [41, 42] |
| **RAMCloud** | 开源、带持久性的内存键值存储（**对内存中的数据和磁盘上的数据都用 log-structured 方法**）[43] |
| **Redis 与 Couchbase** | 通过**异步写磁盘**提供**弱持久性** |

- 内存数据库重启时需要**重新加载状态**（从磁盘或通过网络从副本），除非用了特殊硬件。
- 尽管写到磁盘，**它仍然是一个内存数据库**，因为**磁盘仅仅被用作 append-only 日志以保证持久性，读完全由内存提供**。**写到磁盘还有运维优势**：磁盘上的文件**容易备份、检查和被外部工具分析**。
- **Redis 因为是纯内存的，可以提供磁盘索引难以实现的数据模型**（如**优先队列、集合**这类数据结构的类数据库接口），实现相对简单。
- **Anti-caching**（最近研究）：把内存数据库架构**扩展到支持大于可用内存的数据集**，而不带回以磁盘为中心的架构的开销 [45]。做法是**内存不够时把最近最少使用的数据从内存驱逐到磁盘，将来再被访问时加载回内存**。这类似操作系统对虚拟内存和 swap 文件的做法，但**数据库能比 OS 更高效地管理内存，因为它能以单条记录而不是整个内存页为粒度工作**。
  - **不过这种方法仍然要求索引能完全装进内存**（就像本章开头的 Bitcask 例子）。
- **NVM（non-volatile memory，非易失性内存）**技术若被广泛采用，存储引擎设计可能需要进一步改变 [46]。目前这是一个新的研究领域，但值得未来关注。

#### 3.2 Transaction Processing or Analytics?（p90）

**术语来源**：早期商业数据处理中，一次数据库写通常对应一次正在发生的商业交易（transaction）：做成一笔销售、向供应商下订单、支付员工工资等。随着数据库扩展到不涉及金钱的领域，**transaction 这个词还是留下来了，指的是「构成逻辑单元的一组读和写」**。

> [!warning] 易错点：transaction ≠ ACID
> **一个 transaction 不一定必须具有 ACID（atomicity, consistency, isolation, durability）性质。**
> **transaction processing（事务处理）只是意味着允许客户端做低延迟的读写**——与**只周期性运行（例如每天一次）的批处理作业**相对。
> ACID 性质在第 7 章讨论，批处理在第 10 章讨论。

**OLTP vs OLAP**

即使数据库开始被用于许多不同种类的数据（博客评论、游戏里的动作、地址簿里的联系人等），**基本访问模式仍然与处理商业交易相似**：
- 应用通常**通过某个 key 用索引查找少量记录**；
- 记录根据用户插入或更新。
- 因为这些应用是**交互式（interactive）**的，这种访问模式被称为 **online transaction processing (OLTP)**。

**分析型查询的例子**（数据是一张销售交易表）：
- 我们每个商店在 1 月的总营收是多少？
- 在上一次促销期间，我们比平时多卖了多少根香蕉？
- 哪个牌子的婴儿食品最常与品牌 X 的尿布一起被购买？

这些查询**通常由业务分析师编写**，并进入**帮助公司管理层做更好决策的报告（商业智能 business intelligence）**。为了区别于 OLTP，这种使用数据库的模式被称为 **online analytic processing (OLAP)** [47]。（注 iv：OLAP 中 **online** 的含义不清楚；**它可能指查询不只是为了预定义的报表，而是分析师交互式地使用 OLAP 系统做探索性查询**。）

> [!info] 建议复习原书图表：第 91 页 - 表 3-1
> 一句话概括：OLTP 与 OLAP 系统的对比表（读/写模式、主要使用者、数据语义、数据规模）；
> 核心结论：**OLTP 是「按 key 取少量行 + 随机写」，OLAP 是「扫描海量行做聚合 + 批量导入」，两者 Geschwindigkeit/瓶颈完全不同（前者磁盘寻道，后者磁盘带宽）。**

| 属性 | **OLTP（事务处理系统）** | **OLAP（分析型系统）** |
|---|---|---|
| **主要读模式** | 每次查询**少量记录**，**按 key 取** | **对大量记录做聚合** |
| **主要写模式** | **随机访问、低延迟**的来自用户输入的写 | **批量导入（ETL）**或**事件流** |
| **主要使用者** | **终端用户/客户**，通过 web 应用 | **内部分析师**，用于决策支持 |
| **数据代表什么** | 数据的**最新状态**（当前时间点） | **随时间发生的事件历史** |
| **数据集规模** | **GB 到 TB** | **TB 到 PB** |

**历史**：起初，**同一个数据库既用于事务处理又用于分析查询**。SQL 在这方面出人意料地灵活：**它对 OLTP 型查询和 OLAP 型查询都工作良好**。尽管如此，**在 1980 年代末和 1990 年代初，出现了一种趋势**：公司**停止用它们的 OLTP 系统做分析**，而是**在一个独立的数据库上运行分析**。这个独立的数据库被称为 **data warehouse（数据仓库）**。

#### 3.3 Data Warehousing（p91）

**为什么需要数据仓库**
- 一个企业可能有**几十个不同的事务处理系统**：给面向客户的网站提供动力的系统、控制实体店收银（POS）系统的系统、跟踪仓库库存的系统、规划车辆路线的系统、管理供应商的系统、管理员工的系统等。**每个系统都很复杂，需要一个团队维护**，所以这些系统最终**大多彼此自治地运行**。
- 这些 OLTP 系统通常被期望**高可用**并**以低延迟处理事务**，因为它们常常**对业务运营至关重要**。
- 因此**数据库管理员严密看护他们的 OLTP 数据库**。**他们通常不愿意让业务分析师在 OLTP 数据库上跑即席（ad hoc）分析查询**，因为那些查询**往往很昂贵，扫描数据集的大部分，这会损害并发执行事务的性能**。

**数据仓库的定义**
> [!note] 相比之下，**数据仓库是一个独立的数据库，分析师可以尽情查询它，而不影响 OLTP 操作** [48]。
> **数据仓库包含企业中所有各种 OLTP 系统中数据的只读副本。** 数据从 OLTP 数据库中 **extracted（抽取）**（使用**周期性数据转储**或**持续更新流**），**transformed（转换）成便于分析的 schema**，**清洗清理**，然后 **loaded（加载）进数据仓库**。这个把数据弄进仓库的过程称为 **Extract–Transform–Load (ETL)**，见图 3-8。

> [!info] 建议复习原书图表：第 92 页 - 图 3-8
> 一句话概括：多个 OLTP 系统 → ETL → 数据仓库 → 分析师/报表工具；
> 核心结论：**把分析从 OLTP 上剥离，使两侧都可以各自针对自己的访问模式做优化。**

- 数据仓库**现在几乎存在于所有大型企业中**，但**在小公司几乎闻所未闻**。这大概是因为**大多数小公司没有那么多不同的 OLTP 系统**，且数据量小到**可以用传统 SQL 数据库查询，甚至用电子表格分析**。**在大公司里，做一件在小公司很简单的事需要做大量重活。**
- **使用独立数据仓库（而不是直接查询 OLTP 系统做分析）的一大好处是：数据仓库可以针对分析型访问模式做优化。** 结果就是：**本章前半部分讨论的索引算法对 OLTP 工作良好，但不太擅长回答分析型查询。**

**OLTP 数据库与数据仓库的分歧**

- 数据仓库的数据模型**大多数是关系型的**，因为 **SQL 通常很适合分析查询**。有**许多图形化数据分析工具生成 SQL 查询、可视化结果、并允许分析师探索数据**（通过**下钻 drill-down** 和 **切片切块 slicing and dicing** 等操作）。
- **表面上，数据仓库和关系 OLTP 数据库看起来相似**（都有 SQL 查询接口），**但系统内部可能相当不同**，因为它们**针对非常不同的查询模式做了优化**。
- **现在许多数据库厂商只专注于支持事务处理或分析中的一类，而不是两者兼顾。**
- 例外：**Microsoft SQL Server 和 SAP HANA** 在同一产品中支持事务处理和数据仓库。然而，**它们越来越变成两个独立的存储和查询引擎，只是碰巧通过一个共同的 SQL 接口访问** [49, 50, 51]。

**厂商与开源版图**

| 类别 | 代表 |
|---|---|
| 商业数据仓库 | **Teradata、Vertica、SAP HANA、ParAccel**（通常贵的商业 license） |
| 托管版 | **Amazon RedShift**（ParAccel 的托管版本） |
| **SQL-on-Hadoop 开源项目**（较年轻，但意在和商业数仓竞争） | **Apache Hive、Spark SQL、Cloudera Impala、Facebook Presto、Apache Tajo、Apache Drill** [52, 53]。其中一些基于 **Google 的 Dremel** [54] 的思想 |

#### 3.4 Stars and Snowflakes: Schemas for Analytics（p93）

- 第 2 章探讨过：**事务处理领域根据应用需要使用许多不同的数据模型**。相比之下，**分析领域的数据模型多样性少得多**。许多数据仓库**以一种相当公式化的方式使用，称为 star schema（星型模式）**（也叫 **dimensional modeling，维度建模** [55]）。
- 图 3-9 展示了一个**杂货零售商**可能拥有的数据仓库。**schema 中心是一张所谓的 fact table（事实表，本例叫 `fact_sales`）。事实表的每一行代表在特定时间发生的一个事件**（这里每行代表**一位顾客购买一件产品**）。如果我们分析的是网站流量而不是零售销售，**每行可能代表一次页面浏览或一次用户点击**。

**规模**：像 **Apple、Walmart、eBay** 这样的大企业，**数据仓库里可能有几十 PB 的交易历史**，其中大部分在事实表中 [56]。

**fact table 的两类列**：
- **属性列**：如**产品销售的价格**和**从供应商买进的成本**（允许计算利润率）；
- **外键列**：指向被称为 **dimension tables（维度表）**的其他表。

> [!note] star schema 的记忆要点
> **维度代表事件（一个 fact 行）的 who、what、where、when、how 和 why。**
> 例（图 3-9）：一个维度是被售出的商品。`dim_product` 表的每一行代表**一种在售产品**，包括它的 **SKU（库存量单位）**、描述、品牌名、类别、**脂肪含量**、包装尺寸等。`fact_sales` 表的每一行**用外键指明在那次特定交易中售出的是哪个产品**。（为简单起见，**如果顾客一次买了几种不同产品，它们在事实表中表示成不同的行**。）
>
> 甚至连**日期和时间也常用维度表表示**，因为这允许**编码关于日期的附加信息（如公共假日）**，使查询能**区分假日和非假日的销售**。
>
> 名字来源：**当把表的关系可视化时，事实表在中间，被它的维度表包围；到这些表的连接就像星星的光芒。**

**snowflake schema（雪花模式）**
- 这个模板的一个变体，**维度被进一步拆分成子维度**。例如可以有**独立的表表示品牌和产品类别**，`dim_product` 表的每一行**把品牌和类别作为外键引用，而不是把它们作为字符串存在 `dim_product` 表里**。
- **雪花模式比星型模式更规范化，但星型模式通常更受青睐，因为分析师用起来更简单** [55]。

**表宽**：在典型数据仓库中，**表常常非常宽：事实表经常有超过 100 列，有时几百列** [51]。**维度表也可以很宽**，因为它们包含**所有可能与分析相关的元数据**——例如 `dim_store` 表可能包含每家店提供哪些服务的细节、**是否有店内面包房**、**平方英尺面积**、**首次开张日期**、**最后一次翻新时间**、**离最近高速公路有多远**等。

#### 3.5 Column-Oriented Storage（p95）

- 如果你的事实表里有**数万亿行和 PB 级数据**，**高效存储和查询它们就成了有挑战性的问题**。维度表通常小得多（**数百万行**），所以本节主要关注**事实的存储**。
- 虽然事实表常常**超过 100 列宽**，但**典型的数据仓库查询一次只访问其中 4 或 5 列**（**分析很少需要 `SELECT *`**）[51]。

**Example 3-1（p95）**：分析人们在一周的哪天更倾向于买新鲜水果还是糖果

```sql
SELECT
  dim_date.weekday, dim_product.category,
  SUM(fact_sales.quantity) AS quantity_sold
FROM fact_sales
  JOIN dim_date    ON fact_sales.date_key   = dim_date.date_key
  JOIN dim_product ON fact_sales.product_sk = dim_product.product_sk
WHERE
  dim_date.year = 2013 AND
  dim_product.category IN ('Fresh fruit', 'Candy')
GROUP BY
  dim_date.weekday, dim_product.category;
```

这个查询**访问了大量行**（2013 日历年期间每次有人购买水果或糖果的事件），**但只需要访问 `fact_sales` 表的三列：`date_key`、`product_sk`、`quantity`**。**查询忽略所有其他列。**

**行式存储为什么慢**
- **大多数 OLTP 数据库中，存储是 row-oriented（面向行）布局的：一行中的所有值彼此相邻存储。** 文档数据库类似：**整个文档通常作为一个连续的字节序列存储**（可以在图 3-1 的 CSV 例子中看到）。
- 处理 Example 3-1 这类查询时，你可能**在 `fact_sales.date_key` 和/或 `fact_sales.product_sk` 上有索引**，告诉存储引擎去哪里找某个日期或某个产品的所有销售。**但那样一来，面向行的存储引擎仍然需要把所有这些行（每行包含超过 100 个属性）从磁盘加载进内存、解析它们、过滤掉不满足条件的行。那可能要花很长时间。**

> [!note] 列式存储的思想
> **不要把一行的所有值存在一起，而是把每一列的所有值存在一起。如果每一列都存到单独的文件里，一次查询只需要读取和解析该查询用到的那些列，这能省下大量工作。** 这个原理见图 3-10。
>
> **列存储在关系数据模型中最容易理解，但它同样适用于非关系数据。** 例：**Parquet** [57] 是一个**支持文档数据模型**的列式存储格式，基于 **Google 的 Dremel** [54]。

> [!info] 建议复习原书图表：第 96 页 - 图 3-10
> 一句话概括：按列而不是按行存储关系数据；
> 核心结论：**列格式的可用性依赖「每个列文件以相同顺序包含那些行」——这样才能取每列的第 23 项拼回第 23 行。**

**重组的唯一约束**：**列式存储布局依赖「每个列文件以相同的顺序包含这些行」。** 因此，如果你需要重新组装整行，可以**从各个列文件中取第 23 项把它们拼起来，形成表的第 23 行**。

#### 3.6 Column Compression（p97）

除了**只从磁盘加载查询需要的那些列**，我们还可以通过**压缩数据**进一步降低对磁盘吞吐的需求。幸运的是，**列式存储往往非常适合压缩**。

> [!info] 建议复习原书图表：第 98 页 - 图 3-11
> 一句话概括：单列的压缩、bitmap 索引存储 —— 每个不同取值对应一个 bitmap，并做行程编码（RLE）；
> 核心结论：**各列存行顺序相同，所以不同列的 bitmap 之间可以直接按位运算回答 AND / OR 查询，这是列存 + bitmap 的杀手锏。**

**bitmap encoding（位图编码）**

- **通常，一列中不同值的数量相对于行数来说是小的**（例如一个零售商可能有**数十亿笔销售交易，但只有 100,000 种不同产品**）。
- 我们可以**取一个有 $n$ 个不同值的列，把它变成 $n$ 个独立的 bitmap：每个不同值一个 bitmap，每行一个 bit。如果该行有那个值，bit 为 1，否则为 0。**
- **如果 $n$ 非常小**（例如 **country 列大约有 200 个不同值**），那些 bitmap **可以按每行 1 bit 存储**。
- **但如果 $n$ 更大，大多数 bitmap 里会有很多 0（我们说它们是稀疏的）**。那种情况下，**bitmap 可以额外做 run-length encoded（行程编码）**，如图 3-11 底部所示。**这能让一个列的编码变得非常紧凑。**

**bitmap 索引为何适合数据仓库查询**：

| 查询 | 做法 |
|---|---|
| `WHERE product_sk IN (30, 68, 69)` | **加载 product_sk = 30、68、69 的三个 bitmap，计算这三个 bitmap 的按位 OR**，这可以**非常高效地完成** |
| `WHERE product_sk = 31 AND store_sk = 3` | **加载 product_sk = 31 和 store_sk = 3 的 bitmap，计算按位 AND**。**这可行是因为各列以相同顺序包含那些行，所以一个列的 bitmap 中的第 k 个 bit 与另一个列的 bitmap 中的第 k 个 bit 对应同一行** |

> [!warning] 易错点：column family ≠ column-oriented（对比 must-have）
> **Cassandra 和 HBase 有 column families（列族）概念，继承自 Bigtable** [9]。**但把它们称为「面向列」是非常误导的：** **在每个列族内部，它们把一行的所有列连同 row key 存在一起，并且不使用列压缩。因此，Bigtable 模型大体上仍是面向行的。**

**Memory bandwidth and vectorized processing（内存带宽与向量化处理）**

对于**需要扫描数百万行**的数据仓库查询，**一个大瓶颈是把数据从磁盘取进内存的带宽**。然而那不是唯一瓶颈。分析型数据库开发者还要操心：
- **高效使用从主存到 CPU cache 的带宽**；
- **避免分支预测失败（branch mispredictions）和 CPU 指令流水线中的气泡（bubbles）**；
- **利用现代 CPU 中的 SIMD（single-instruction-multi-data）指令** [59, 60]。

> [!note] 列式布局对 CPU 的好处：vectorized processing（向量化处理）[58, 49]
> 除了减少需要从磁盘加载的数据量，**列式存储布局还有利于高效利用 CPU 周期**。
> 例如：**查询引擎可以取一大块压缩过的列数据，让它舒服地放进 CPU 的 L1 cache，并以紧凑循环（即没有函数调用）遍历它。CPU 执行这种循环比执行「每处理一条记录就要大量函数调用和条件判断」的代码快得多。**
> **列压缩让更多行能装进同样大小的 L1 cache。像前面描述的按位 AND 和 OR 这样的运算符，可以被设计成直接在这样的压缩列数据块上操作。**
> 这项技术被称为 **vectorized processing（向量化处理）**。

#### 3.7 Sort Order in Column Storage（p99）

- 在列存储中，**行以什么顺序存储并不必然重要**。最简单的是**按插入顺序存储**，因为那样插入新行只意味着**追加到每个列文件**。
- 然而我们可以**选择强加一个顺序**（就像我们前面在 SSTable 上做的那样），**并把它用作索引机制**。

> [!warning] 易错点：**不能每列独立排序**
> 注意，**把每一列独立地排序是没有意义的**，因为那样我们就不知道列中的哪些项属于同一行了。
> **我们之所以能重组一行，只是因为我们知道一列中的第 k 项与另一列中的第 k 项属于同一行。**
>
> 相反，**数据需要「整行整行地」排序，尽管它是按列存储的。**

**排序键的选择**
- **数据库管理员可以利用对常见查询的了解，选择表应按哪些列排序。**
- 例如，如果**查询常常以日期范围为目标，比如上个月**，那么**把 `date_key` 作为第一个排序键可能是合理的**。那样**查询优化器只需扫描上个月的行，这会比扫描所有行快得多**。
- **第二列可以决定在第一列中有相同值的那些行的排序顺序。** 例如如果 `date_key` 是图 3-10 中的第一个排序键，那么**让 `product_sk` 作为第二个排序键可能是合理的**，以便**同一产品在某一天的所有销售在存储中被分组到一起**。这将帮助那些**在某个日期范围内按产品分组或过滤销售**的查询。

**排序的另一个优势：帮助列压缩**
- **如果主排序列没有很多不同值，那么排序后它会有「同一个值连着重复很多次」的长序列。像我们用于图 3-11 中 bitmap 那样的简单 run-length encoding，可以把那一列压缩到几 KB——即使表有数十亿行。**
- **该压缩效果在第一个排序键上最强。第二和第三个排序键会更乱，因而没有那么长的重复值序列。排序优先级更靠后的列基本以随机顺序出现，所以它们大概不会压缩得那么好。但让前几列被排序整体仍然是划算的。**

**Several different sort orders（多个不同的排序顺序）**
- 这个想法的一个巧妙扩展**在 C-Store 中被引入，并在商业数据仓库 Vertica 中被采用** [61, 62]。
- **不同的查询受益于不同的排序顺序，那为什么不把同样的数据以几种不同的方式排序存储呢？** **数据反正需要被复制到多台机器，以免一台机器失效时丢数据。你不妨把这些冗余数据以不同方式排序存储，这样在处理查询时，你可以使用最符合该查询模式的那个版本。**
- **在面向列的存储中有多个排序顺序，有点类似于在面向行的存储中有多个二级索引。但最大的区别是：面向行的存储把每一行保存在一处（在 heap file 或一个聚簇索引中），二级索引只包含指向匹配行的指针。而在列存储中，通常没有任何指向别处数据的指针，只有包含值的列。**

#### 3.8 Writing to Column-Oriented Storage（p101）

- 这些优化**在数据仓库中是合理的**，因为**大部分负载是分析师运行的大型只读查询**。**列式存储、压缩和排序都有助于让那些读查询更快。**
- **然而，它们的缺点是让写入变得更困难。**

> [!warning] 两条写入硬性限制
> 1. **像 B-tree 用的那种原地更新（update-in-place）方法，对于压缩的列来说是不可能的。** 如果你想**往一张已排序的表的中间插入一行**，你很可能**不得不重写所有列文件**。**由于行是按其在列中的位置来标识的，插入必须一致地更新所有列。**
> 2. **幸好，我们本章前面已经见过一个好的解法：LSM-tree。**

**LSM 式列写入**
- **所有写首先进入一个内存存储，在那里它们被加到一个有序结构中并准备好写到磁盘。** **这个内存存储是面向行还是面向列的并不重要。**
- **当积累了足够多的写时，它们与磁盘上的列文件合并，并批量写到新文件中。这本质上就是 Vertica 所做的** [62]。
- **查询需要同时检查磁盘上的列数据和内存中最近的写，并把两者合并。不过，查询优化器对用户隐藏了这个区别。从分析师的角度看，被插入、更新或删除修改过的数据会立即反映在后续查询中。**

#### 3.9 Aggregation: Data Cubes and Materialized Views（p101）

- **并非每个数据仓库都必然是列存储**：**传统的面向行数据库和其他一些架构也被使用**。然而，**列式存储对即席分析查询可能明显更快，因此它正在迅速流行起来** [51, 63]。

**materialized view（物化视图）**
- 数据仓库查询**常常涉及一个聚合函数**，如 SQL 中的 `COUNT`、`SUM`、`AVG`、`MIN`、`MAX`。**如果同样的聚合被许多不同查询使用，那么每次都要从头处理原始数据是很浪费的。为什么不缓存一些查询最常使用的计数或总和呢？**
- 创建这种缓存的一种方式就是 **materialized view（物化视图）**。在关系数据模型中，它**常像标准（virtual）view 那样定义：一个类表对象，其内容是某个查询的结果**。
- **区别在于：物化视图是查询结果的一份真实副本，写到磁盘上；而 virtual view 只是写查询的一个快捷方式。当你从一个 virtual view 读取时，SQL 引擎会把它即时展开成该 view 底层的查询，然后处理展开后的查询。**
- **当底层数据变化时，物化视图需要更新**，因为它是**数据的一份反规范化副本**。**数据库可以自动做这件事，但这种更新让写入更昂贵，这就是为什么物化视图在 OLTP 数据库中不常被使用。在读密集型的数据仓库中它们可能更有意义**（它们是否实际上改善读性能取决于个案）。

**data cube / OLAP cube（数据立方体）** [64]

> [!info] 建议复习原书图表：第 102 页 - 图 3-12
> 一句话概括：按 date × product 两个维度的聚合网格，每个格子是该 date-product 组合下某属性（如 net_price）的 SUM；
> 核心结论：**沿每个轴再做一次聚合就能得到降一维的汇总，这是 OLAP cube 「逐步汇总」的本质。**

- **物化视图的一个常见特例称为 data cube 或 OLAP cube**。它**是按不同维度分组的聚合网格**。
- 假设每个 fact **只与两个维度表有外键**——在图 3-12 中是 **date 和 product**。你可以**画一个二维表，一个轴是日期，另一个轴是产品。每个格子包含具有该 date-product 组合的所有 fact 的某个属性（如 `net_price`）的聚合（如 SUM）**。
- 然后**沿每行或每列应用同样的聚合，得到一个减少了一个维度的汇总**（**不分日期的按产品销售额**，或**不分产品的按日期销售额**）。
- **一般来说，fact 常常有多于两个维度。图 3-9 中有五个维度：date、product、store、promotion、customer。很难想象一个五维超立方体长什么样，但原理不变：每个格子包含特定 date-product-store-promotion-customer 组合的销售额。这些值可以沿每个维度反复汇总。**

> [!note] 权衡
> - **物化数据立方体的优点是：某些查询变得非常快，因为它们实际上已经被预先计算好了。** 例如如果你想知道**昨天每家店的总销售额**，**只需沿合适的维度查看汇总**——**不需要扫描数百万行**。
> - **缺点是：数据立方体不具有查询原始数据那样的灵活性。** 例如**无法计算「售价超过 $100 的商品占销售额的多少」这种比例，因为价格不是其中一个维度。**
> - **因此，大多数数据仓库尽量保留尽可能多的原始数据，只用数据立方体这类聚合作为某些查询的性能提升手段。**

#### 3.10 Summary（p103）

> [!abstract] 第 3 章要点收敛
> 高层次上，我们看到存储引擎**分为两大类：针对事务处理（OLTP）优化的，和针对分析（OLAP）优化的**。这两种用例的访问模式有很大差异：
>
> | | **OLTP** | **OLAP / 数据仓库** |
> |---|---|---|
> | 使用者 | **面向用户**，可能看到海量请求 | **主要是业务分析师，不是终端用户** |
> | 请求量 / 复杂度 | 请求量大，但**每次查询只碰少量记录** | **查询量低得多**，但**每个查询通常要求很高**，需要**在短时间内扫描数百万条记录** |
> | 取数方式 | 应用**用某种 key 请求记录**，存储引擎**用索引**找到请求的 key 的数据 | 索引不太相关，**重要的是把数据编码得非常紧凑** |
> | **瓶颈** | **磁盘寻道时间（disk seek time）** | **磁盘带宽（disk bandwidth）**（不是寻道时间），**列式存储是这类负载越来越流行的解法** |
>
> 在 OLTP 侧，我们看到**两种主要学派**：
> 1. **log-structured 学派** —— **只允许向文件追加和删除过时文件，但从不更新已写入的文件。Bitcask、SSTables、LSM-trees、LevelDB、Cassandra、HBase、Lucene 等属于这一派。**
> 2. **update-in-place 学派** —— **把磁盘看作一组可以被覆写的固定大小页。B-tree 是这一哲学的最大例子，被用于所有主要关系数据库以及许多非关系数据库。**
>
> **Log-structured 存储引擎是相对较新的发展。它们的关键思想是：它们系统地把随机访问写转换成磁盘上的顺序写，由于硬盘和 SSD 的性能特性，这使能了更高的写入吞吐量。**
> 收尾部分简要浏览了一些更复杂的索引结构，以及**针对把全部数据保存在内存中而优化的数据库**。然后**从存储引擎内部绕出来，看了一个典型数据仓库的高层架构**，说明**当查询需要顺序扫描大量行时，索引就不太相关了；相反，把数据编码得非常紧凑以最小化查询需要从磁盘读取的数据量变得重要**。这也解释了**为什么成为 OLTP 侧/OLAP 侧要选择不同的引擎**。

> [!tip] 作者给应用开发者的结语
> 作为应用开发者，**如果你掌握了存储引擎内部的这些知识，你就能更好地判断哪个工具最适合你的特定应用。如果你需要调整数据库的调优参数，这种理解能让你想象一个更高或更低的取值可能有什么效果。**
> 本章不能让你成为调优某一个特定存储引擎的专家，但希望它提供了足够的词汇和思想，让你能看懂你所选择的数据库的文档。

> [!question] 第 3 章自测
> 1. 为什么「追加写 + 内存 hash 索引」性能好但 `db_get` 是 $O(n)$？
> 2. 索引的核心 trade-off 是什么？为什么数据库默认不索引一切？
> 3. Bitcask 的前提条件是什么？tombstone / checksum / Dictator: 单写线程分别解决什么问题？
> 4. append-only 设计的 3 条理由。
> 5. 哈希索引的 2 个局限 → SSTable 如何各自解决？
> 6. SSTable 合并为什么像 mergesort？同一 key 在多段时保留哪个？
> 7. 稀疏索引为什么够用？什么条件下可以完全不要内存索引？
> 8. memtable 是什么？崩溃时丢什么？用什么补？
> 9. Bloom filter 解决什么具体痛点？
> 10. size-tiered vs leveled compaction 的区别与各代表。
> 11. 写放大的定义；为什么在 SSD 上尤其严重？
> 12. LSM 高写入吞吐下「压缩跟不上」的连锁后果；为什么需要监控？
> 13. 为什么 B-tree 在需要强事务语义的数据库里更有吸引力？
> 14. B-tree 页大小/分支因子典型值；四层 4KB 页 + 500 分支因子能存多少？
> 15. WAL 解决 B-tree 的什么问题？copy-on-write 的替代方案代表是谁？
> 16. clustered / covering index / heap file 的区别；MySQL InnoDB 与 SQL Server 的具体做法。
> 17. 为什么 concatenated index 无法支持「只按第二列查」？地理二维查询的正解？
> 18. 为什么内存数据库更快**不是**因为不用读盘？anti-caching 的粒度优势？
> 19. OLTP vs OLAP 六维对比表。
> 20. 星型 vs 雪花；fact table 为什么宽；为什么必须"整行整行"排序。
> 21. bitmap 的 OR/AND 为什么可行？run-length 在哪个环节出现两次？
> 22. OLAP cube 的优缺点；为什么大多数数据仓库仍要保留尽可能多的原始数据？

---

### 第 4 章 Encoding and Evolution（p111）

> [!abstract] 本章主线
> **应用不可避免地随时间变化。** 第 1 章引入了 **evolvability（可演进性）**：我们应该构建容易适应变化的系统。
> **大多数情况下，应用特性的变更也需要它所存储数据的变更**：可能需要捕获一个新字段或记录类型，或需要以新方式呈现已有数据。
> 本章核心问题：**当数据格式或 schema 变化时，如何保证「旧/新版本的代码」与「旧/新格式的数据」能在系统里同时共存并正常工作。**

#### 4.1 Formats for Encoding Data（p112）

**程序通常以（至少）两种不同的表示形式处理数据**：
1. **在内存中**，数据保存在 **objects、structs、lists、arrays、hash tables、trees** 等中。**这些数据结构针对 CPU 高效访问与操作做了优化（通常使用指针）。**
2. **当你想把数据写到文件或通过网络发送时**，你必须**把它编码成某种自包含的字节序列（例如一个 JSON 文档）**。**由于一个指针对任何其他进程都毫无意义，这个字节序列表示看起来与内存中通常使用的数据结构相当不同。**

因此需要两种表示之间的某种翻译：
- **从内存表示到字节序列的翻译叫 encoding（编码）**（也叫 **serialization** 或 **marshalling**）；
- **反向叫 decoding（解码）**（**parsing、deserialization、unmarshalling**）。
- 注 ii：**encoding 与 encryption（加密）无关。** 本书不讨论加密。

> [!warning] 术语冲突（Terminology clash）
> **Serialization 这个词不幸在事务（transactions）语境下也被使用（见第 7 章），含义完全不同。** 为了避免这个词过载，本书坚持用 **encoding**，尽管 **serialization** 也许是更常见的说法。

##### 4.1.1 Language-Specific Formats（p113）

许多编程语言自带把内存中对象编码成字节序列的支持：

| 语言 | 内置编码机制 |
|---|---|
| Java | `java.io.Serializable` [1] |
| Ruby | `Marshal` [2] |
| Python | `pickle` [3] |
| Java（第三方） | **Kryo** [4] |

这些编码库非常方便——**它们允许用最少的额外代码保存和恢复内存中的对象**。然而它们也有一些深层问题：

> [!warning] 四个深层问题（为什么不应用语言内置编码）
> 1. **编码通常与某种特定编程语言绑定**，用另一种语言读取数据非常困难。如果你以这种编码存储或传输数据，**你就把自己抵押给了当前的编程语言，可能要抵押很长时间**，并且**排除了把你系统与其他组织（可能用不同语言）系统集成的可能**。
> 2. **为了把数据恢复到同类对象类型，解码过程需要能够实例化任意的类。这常常是安全问题的来源** [5]：**如果攻击者能让你的应用解码任意字节序列，他们就能实例化任意的类，这又通常让他们能做可怕的事，比如远程执行任意代码** [6, 7]。
> 3. **在这些库里，数据版本控制常常是事后才想到的**：因为它们本是为快速轻松地编码数据而设计的，往往**忽视了前向和后向兼容这些麻烦的问题**。
> 4. **效率（编码或解码花费的 CPU 时间，以及编码后结构的大小）也常常是事后才想到的。** 例：**Java 内置的序列化就以性能糟糕和编码臃肿而臭名昭著** [8]。
>
> 由于这些原因，**通常把某种语言内置的编码用于除非常短期的用途之外的任何事情都是坏主意。**

##### 4.1.2 JSON, XML, and Binary Variants（p114）

转向**能被许多编程语言读写**的标准化编码，**JSON 和 XML 是显而易见的候选**。它们被广泛知晓、广泛支持，也几乎同样被广泛讨厌。**XML 常因过于冗长和不必要地复杂而被批评** [9]。**JSON 的流行主要由于它在 Web 浏览器中的内置支持**（凭借**它是 JavaScript 的一个子集**）**以及相对 XML 的简单性**。**CSV 是另一种流行的语言无关格式，尽管能力较弱。**

**微妙的问题（不止语法争议）**

| 问题 | 细节 |
|---|---|
| **数字的编码有大量歧义** | **在 XML 和 CSV 中，你无法区分一个数字和一个恰好由数字组成的字符串**（除非参照一个外部 schema）。**JSON 区分字符串和数字，但它不区分整数和浮点数，也不指定精度。** |
| **大数字问题（经典例子）** | 这是一个问题当处理大数字时；例如**大于 $2^{53}$ 的整数无法被 IEEE 754 双精度浮点数精确表示**，所以这样的数字**在使用浮点数的语言（如 JavaScript）中解析时会变得不准确**。实例：**Twitter 用一个 64 位数字标识每条推文。Twitter API 返回的 JSON 里 tweet ID 出现两次，一次作为 JSON number，一次作为十进制字符串，以规避这些数字不能被 JavaScript 应用正确解析的事实** [10] |
| **二进制串支持缺失** | **JSON 和 XML 对 Unicode 字符串（人类可读文本）支持良好，但它们不支持二进制串（没有字符编码的字节序列）。** 二进制串是个有用的特性，所以人们**通过用 Base64 把二进制数据编码成文本来绕过这个限制，然后在 schema 里指明该值应被解释为 Base64 编码**。这可行，但**有点 hacky，并且把数据大小增加了 33%** |
| **可选的 schema 支持** | **XML [11] 和 JSON [12] 都有可选的 schema 支持。这些 schema 语言相当强大，因而学习和使用都相当复杂。XML schema 的使用相当普遍，但许多基于 JSON 的工具懒得用 schema。** 由于**对数据的正确解释（如数字和二进制串）依赖于 schema 中的信息，不使用 XML/JSON schema 的应用可能需要硬编码适当的编码/解码逻辑** |
| **CSV 无任何 schema** | **CSV 没有任何 schema，所以定义每行每列的含义取决于应用。如果一次应用变更增加了一行或一列，你必须手工处理那个变更。CSV 也是一种相当模糊的格式（如果一个值包含逗号或换行符会怎样？）。尽管它的转义规则已被正式规定 [13]，并非所有解析器都正确实现它们** |

> [!tip] 评价
> **尽管有这些缺陷，JSON、XML 和 CSV 对许多用途来说足够好了。** 它们**很可能保持流行，尤其是作为数据交换格式（即把一个组织的数据发给另一个组织）**。在这些情形下，只要人们就格式达成一致，**格式多漂亮或多高效往往并不重要——让不同组织就任何事情达成一致的难度超过了大多数其他顾虑。**

**Binary encoding（二进制编码）**

对于**只在你的组织内部使用**的数据，使用「最小公分母」编码格式的压力较小。例如你可以选**更紧凑或更快解析**的格式。**对于小数据集，收益可以忽略，但一旦到了 TB 级，数据格式的选择可能有很大影响。**

- **JSON 比 XML 简洁，但两者相比二进制格式仍然占用大量空间。** 这个观察导致了**大量 JSON 的二进制编码**（**MessagePack、BSON、BJSON、UBJSON、BISON、Smile**等）和 **XML 的二进制编码**（**WBXML、Fast Infoset** 等）的发展。这些格式**在各种利基市场被采用，但没有一个像 JSON 和 XML 的文本版本那样被广泛采用**。
- 其中有些格式**扩展了数据类型集合**（例如**区分整数和浮点数**，或**增加二进制串支持**），**否则就保持 JSON/XML 数据模型不变**。**特别是，由于它们不规定一个 schema，它们需要把所有的对象字段名包含在编码数据中。** 也就是说，在 Example 4-1 那个 JSON 文档的二进制编码中，**它们将需要包含字符串 `userName`、`favoriteNumber` 和 `interests`。**

Example 4-1（p115）—— 本章将用几种二进制格式编码的例子记录：

```json
{
    "userName": "Martin",
    "favoriteNumber": 1337,
    "interests": ["daydreaming", "hacking"]
}
```

**MessagePack 实例剖析（字节级）** [14]（图 4-1）

> [!info] 建议复习原书图表：第 116 页 - 图 4-1
> 一句话概括：Example 4-1 的 MessagePack 字节序列；
> 核心结论：**Header 里用「高位 4 bit 表示类型 + 低位 4 bit 表示长度/数量」的一种紧凑自解释编码；但因为仍要存字段名，收益有限。**

字节序列解读：
1. **第一个字节 `0x83`** 表示后面是一个 **object（高四位 = `0x80`）**，有 **3 个字段（低四位 = `0x03`）**。（如果你想知道**一个对象有超过 15 个字段、以至于字段数放不进四个 bit 时会怎样**，那时它会得到一个**不同的类型指示符**，字段数用**两个或四个字节**编码。）
2. **第二个字节 `0xa8`** 表示后面是一个 **string（高四位 = `0xa0`）**，长度为 **8 字节（低四位 = `0x08`）**。
3. **接下来的 8 个字节是字段名 `userName` 的 ASCII**。由于长度已在前面指出，**不需要任何标记来告诉我们字符串在哪里结束**（也不需要任何转义）。
4. **接下来的 7 个字节编码六字母字符串值 `Martin`，前缀是 `0xa6`**，以此类推。

**关键数字对比**

| 编码 | 字节数 |
|---|---|
| 文本 JSON（去掉空白） | **81 字节** |
| **MessagePack 二进制编码** | **66 字节** |
| Thrift BinaryProtocol | **59 字节** |
| Thrift CompactProtocol | **34 字节** |
| Protocol Buffers | **33 字节** |
| **Avro** | **32 字节（最紧凑）** |

> [!note] 作者的判断
> **二进制编码是 66 字节长，只比文本 JSON 编码（去掉空白）占的 81 字节少一点。JSON 的所有二进制编码在这一点上都相似。这么小的空间缩减（也许还有解析上的加速）是否值得牺牲人类可读性，并不清楚。**
> 接下来我们会看到**如何做得更好，把同样的记录只用 32 字节编码**。

##### 4.1.3 Thrift and Protocol Buffers（p117）

- **Apache Thrift** [15] 和 **Protocol Buffers (protobuf)** [16] 是**基于相同原理**的二进制编码库。
- **Protocol Buffers 最初在 Google 开发，Thrift 最初在 Facebook 开发，两者都在 2007–08 年开源** [17]。
- **两者都要求任何被编码的数据有一个 schema。**

Thrift IDL：

```
struct Person {
  1: required string       userName,
  2: optional i64          favoriteNumber,
  3: optional list<string> interests
}
```

Protocol Buffers 等价 schema 定义：

```
message Person {
    required string user_name       = 1;
    optional int64  favorite_number = 2;
    repeated string interests       = 3;
}
```

**代码生成**：**Thrift 和 Protocol Buffers 各带一个代码生成工具**，接受像上面那样的 schema 定义，**产生用各种编程语言实现该 schema 的类** [18]。你的应用代码**可以调用这个生成的代码**来编码或解码该 schema 的记录。

> [!warning] Thrift 有多少种二进制编码格式？（易被含糊带过）
> 令人困惑的是，**Thrift 有两种不同的二进制编码格式**，叫 **BinaryProtocol** 和 **CompactProtocol**。
> 注 iii：**实际上它有三种——BinaryProtocol、CompactProtocol 和 DenseProtocol——尽管 DenseProtocol 只被 C++ 实现支持，所以它不算跨语言的** [18]。除此之外，**它还有两种不同的基于 JSON 的编码格式** [19]。What fun!

**格式对比与 confidentiality**

| 格式 | 字节数 | 关键做法 |
|---|---|---|
| **Thrift BinaryProtocol**（图 4-2） | **59** | 与图 4-1 类似，**每个字段有一个类型注解**（指出它是 string、integer、list 等），**以及必要时的长度指示**（字符串长度、list 中项目数）。数据中出现的字符串（"Martin"、"daydreaming"、"hacking"）也编码为 ASCII（或者说是 UTF-8）。**最大的区别在于没有字段名**（`userName`、`favoriteNumber`、`interests`） |
| **Thrift CompactProtocol**（图 4-3） | **34** | **语义上等价于 BinaryProtocol**，但**把同样的信息塞进仅 34 字节**。做法是**把字段类型和 tag 编号打包进单个字节**，并**使用变长整数**。不是用完整的 8 个字节表示数字 1337，而是**用两个字节编码，每个字节的最高位用来指示是否还有更多字节要来**。这意味着 **−64 到 63 之间的数字用 1 字节编码，−8192 到 8191 之间的数字用 2 字节编码，依此类推。更大的数字用更多字节** |
| **Protocol Buffers**（图 4-4，只有一种二进制编码格式） | **33** | **位打包做得略有不同，但其他方面与 Thrift 的 CompactProtocol 非常相似** |

> [!note] 核心机制：field tags（字段标签）
> **与图 4-1 相比，最大的区别是没有字段名。相反，编码数据包含 field tags，它们是数字（1、2、3）。这些就是出现在 schema 定义中的那些数字。**
> **Field tags 就像字段的别名**——它们是**一种说出我们在谈论哪个字段的紧凑方式，而不必把字段名拼写出来**。

> [!warning] `required` / `optional` 对编码没有影响
> 一个需要注意的细节：在前面展示的 schema 中，**每个字段被标记为 required 或 optional，但这对该字段如何被编码没有任何区别**（**二进制数据中没有任何东西指示一个字段是否是 required**）。
> **区别仅仅是：`required` 启用一个运行时检查，如果该字段未被设置就失败**，这对捕获 bug 有用。

**Field tags and schema evolution（字段标签与 schema 演化）—— 必考**

从例子可以看出，**一条被编码的记录只是它各个被编码字段的拼接。每个字段由它的 tag 编号（示例 schema 中的数字 1、2、3）标识，并用一个数据类型注解（如 string 或 integer）。如果一个字段值没有被设置，它就简单地从被编码的记录里省略。**

由此可以看出 **field tags 对被编码数据的含义至关重要**：
- **你可以改变 schema 中一个字段的名字**，因为**被编码数据从不引用字段名**；
- **但你不能改变一个字段的 tag**，因为**那会使所有已有的被编码数据失效**。

**加新字段的规则**
- 你可以**向 schema 添加新字段，前提是你给每个字段一个新的 tag 编号**。
- **如果旧代码（它不知道你添加的新 tag 编号）试图读取新代码写入的数据**（其中包含一个它不认识的新字段），**它可以简单地忽略那个字段**。**数据类型注解让解析器能确定它需要跳过多少字节。这维持了前向兼容性：旧代码可以读取新代码写的记录。**

**后向兼容呢？**
- **只要每个字段有一个唯一的 tag 编号，新代码总能读取旧数据**，因为**那些 tag 编号仍然有相同的含义**。
- **唯一的细节是：如果你添加了一个新字段，你不能把它设为 required。** 如果你添加了一个字段并把它设为 required，**那么当新代码读取旧代码写的数据时，那个检查会失败**，因为**旧代码不会写上你添加的新字段**。
- **因此，为了维持后向兼容性，在 schema 初次部署之后你添加的每一个字段必须是 optional 或有默认值。**

**删字段的规则**：**删除一个字段就像添加一个字段，只是后向和前向兼容性的顾虑反过来。**
- 这意味着**你只能删除一个 optional 的字段**（**一个 required 字段永远不能被删除**）；
- 并且**你永远不能再次使用同一个 tag 编号**（因为**你可能在某处还有写着旧 tag 编号的数据，而那个字段必须被新代码忽略**）。

**Datatypes and schema evolution（数据类型与演化）**
- **改变一个字段的数据类型可能是可以的——查文档了解细节——但有值会失去精度或被截断的风险。**
- 例：**假设你把一个 32 位整数改成 64 位整数。新代码可以轻易读取旧代码写的数据，因为解析器可以用 0 填补任何缺失的位。然而，如果旧代码读取新代码写的数据，旧代码仍在用一个 32 位变量保存该值。如果被解码的 64 位值放不进 32 位，它会被截断。**

> [!note] Protocol Buffers 的一个奇特细节（`repeated` 标记）
> **Protocol Buffers 没有 list 或 array 数据类型，而是对字段有一个 `repeated` 标记**（它是**与 `required` 和 `optional` 并列的第三个选项**）。
> 如图 4-4 所示，**一个 repeated 字段的编码就像它的名字所说的那样：同一个字段 tag 在记录中简单地出现多次。**
> **这有一个很好的效果：把一个 optional（单值）字段改成 repeated（多值）字段是可以的。读取旧数据的新代码看到一个有 0 个或 1 个元素的 list（取决于该字段是否存在）；读取新数据的旧代码只看到这个 list 的最后一个元素。**
> 相比之下，**Thrift 有一个专门的 list 数据类型，它以 list 元素的数据类型做参数化。这不允许 Protocol Buffers 那样的「单值→多值」演化，但它有支持嵌套 list 的优势。**

##### 4.1.4 Avro（p122）

**Apache Avro** [20] 是另一种二进制编码格式，**与 Protocol Buffers 和 Thrift 有意思地不同**。它 **2009 年作为 Hadoop 的一个子项目启动，起因是 Thrift 不适合 Hadoop 的用例** [21]。

- Avro 也**用一个 schema 来指定被编码数据的结构**。它有**两种 schema 语言**：一种（**Avro IDL**）供人类编辑，一种（**基于 JSON**）更易被机器读。

Avro IDL：

```
record Person {
    string               userName;
    union { null, long } favoriteNumber = null;
    array<string>        interests;
}
```

等价的 JSON 表示：

```json
{
    "type": "record",
    "name": "Person",
    "fields": [
        {"name": "userName",       "type": "string"},
        {"name": "favoriteNumber", "type": ["null", "long"], "default": null},
        {"name": "interests",      "type": {"type": "array", "items": "string"}}
    ]
}
```

**首先注意：schema 里没有 tag 编号。** 如果我们用这个 schema 编码我们的例子记录（Example 4-1），**Avro 二进制编码仅 32 字节长——是我们所见过的所有编码中最紧凑的**。编码后字节序列的分解见图 4-5。

> [!info] 建议复习原书图表：第 123 页 - 图 4-5
> 一句话概括：Example 4-1 的 Avro 编码字节序列；
> 核心结论：**Avro 的二进制里既没有字段名也没有字段类型——它只是按 schema 顺序拼接的值，所以必须靠 schema 才能解读。**

> [!warning] Avro 的核心特征（与 Thrift/Protobuf 的分水岭）
> 如果你检查字节序列，你会发现**没有任何东西来标识字段或它们的数据类型**。编码**只是由值拼接而成**。**一个字符串就是一个长度前缀加 UTF-8 字节，但被编码数据中没有任何东西告诉你它是一个字符串。它同样有可能是一个整数，或完全不同的东西。** **一个整数用变长编码（与 Thrift 的 CompactProtocol 相同）。**
>
> **为了解析二进制数据，你按字段在 schema 中出现的顺序遍历，并用 schema 告诉你每个字段的数据类型。这意味着只有当读取数据的代码使用与写数据的代码完全相同的 schema 时，二进制数据才能被正确解码。读写双方 schema 的任何不匹配都意味着错误地解码数据。**

**The writer's schema and the reader's schema（写者 schema 与读者 schema）**

- **当一个应用想编码一些数据**（写文件/数据库、通过网络发送等），**它用它所知道的任何版本的 schema 来编码数据**——例如那个 schema 可能被编译进了应用。这叫 **writer's schema**。
- **当一个应用想解码一些数据**（从文件/数据库读、从网络接收等），**它期望数据符合某个 schema，这个叫 reader's schema**。那是应用代码所依赖的 schema——**代码可能是在应用的构建过程中由那个 schema 生成的**。

> [!note] Avro 的关键思想
> **writer's schema 和 reader's schema 不必相同——它们只需要兼容。**
> 当数据被解码（读取）时，**Avro 库通过「并排查看 writer's schema 和 reader's schema」并把数据从 writer's schema 翻译成 reader's schema 来解决这些差异**。**Avro 规范 [20] 精确定义了这种解析如何工作**，见图 4-6。
>
> 例如：**writer's schema 和 reader's schema 的字段顺序不同没有问题**，因为 **schema resolution 按字段名匹配字段**。
> - **如果读取数据的代码遇到一个出现在 writer's schema 但不在 reader's schema 中的字段，它被忽略。**
> - **如果读取数据的代码期待某个字段，但 writer's schema 不包含该名字的字段，它就用 reader's schema 中声明的默认值填充。**

**Schema evolution rules（Avro 的演化规则）**

| 兼容性 | 定义（Avro 语境） |
|---|---|
| **Forward compatibility（前向兼容）** | **可以有新版本的 schema 作为 writer，旧版本的 schema 作为 reader** |
| **Backward compatibility（后向兼容）** | **可以有新版本的 schema 作为 reader，旧版本作为 writer** |

> [!warning] Avro 的铁律：**只能增删有默认值的字段**
> **为了维持兼容性，你只能添加或删除一个有默认值的字段。**（我们 Avro schema 中的 `favoriteNumber` 字段有默认值 `null`。）
> - 例：假设你**添加了一个有默认值的字段**，所以这个新字段存在于新 schema 但不在旧 schema 中。**当用新 schema 的 reader 读取用旧 schema 写的记录时，缺失字段就用默认值填充。**
> - **如果你添加一个没有默认值的字段，新 reader 就无法读取旧 writer 写的数据，于是你就破坏了后向兼容性。**
> - **如果你删除一个没有默认值的字段，旧 reader 就无法读取新 writer 写的数据，于是你就破坏了前向兼容性。**
>
> 注 iv：**准确地说，默认值必须是 union 第一个分支的类型**，尽管**这是 Avro 的一个特定限制，而不是 union 类型的一般特性**。

**null 处理的不同**：**在某些编程语言中，`null` 是任何变量都可接受的默认值，但 Avro 中不是这样：如果你想允许一个字段是 null，你必须使用 union 类型。** 例如 `union { null, long, string } field;` 表示 `field` 可以是一个数字、或一个字符串、或 null。
- **只有当 null 是 union 的分支之一时，你才能把 null 用作默认值。**
- **这比「一切都默认可空」稍微啰嗦，但它通过显式说明什么可以/不可以是 null 来帮助防止 bug** [22]。
- **因此，Avro 不像 Protocol Buffers 和 Thrift 那样有 optional 和 required 标记**（它用 **union 类型和默认值**代替）。

**其他演化操作**：
- **改变一个字段的数据类型是可以的，前提是 Avro 能转换该类型。**
- **改变一个字段的名字是可以的但有点棘手**：**reader's schema 可以包含字段名的别名（aliases）**，这样**它就能把旧 writer's schema 的字段名与这些别名匹配**。这意味着**改字段名是后向兼容的，但不是前向兼容的**。
- 类似地，**向 union 类型添加一个分支是后向兼容的，但不是前向兼容的**。

**But what is the writer's schema?（读者如何知道写者 schema？）**

> [!question] 关键问题
> 我们一直回避了一个重要问题：**读者如何知道某段数据是用哪个 writer's schema 编码的？**
> **我们不能把整个 schema 和每条记录一起放进记录里，因为 schema 可能比被编码的数据还大得多，那会让二进制编码省下来的所有空间都白费。**
>
> 答案取决于 Avro 被使用的语境。几个例子：
>
> | 语境 | 解法 |
> |---|---|
> | **包含大量记录的大文件**（Hadoop 场景的典型用法，见第 10 章） | **同一个 schema 编码数百万条记录。这种情况下，该文件的 writer 可以在文件开头包含一次 writer's schema。Avro 指定了一种文件格式（object container files）来做这件事** |
> | **逐条写入记录的数据库** | 不同记录可能在不同时间点用不同的 writer's schema 写入——**你不能假设所有记录都有同一个 schema**。最简单的解法是**在每条被编码记录的开头包含一个版本号，并在数据库中保存一份 schema 版本列表**。reader 可以**取出一条记录、抽取出版本号、然后从数据库中取出该版本号的 writer's schema，用它解码记录的其余部分**。（**Espresso** [23] 就是这样工作的） |
> | **通过网络连接发送记录** | 两个进程通过**双向网络连接**通信时，它们可以**在建连时协商 schema 版本，然后在该连接的生命周期内使用该 schema**。**Avro RPC 协议就是这样工作的**（见 §4.2.2） |
>
> 版本号可以用**一个简单的递增整数**，也可以用**schema 的一个 hash**。
> **不管怎样，一个 schema 版本的数据库是有用的**，因为它**充当文档，并让你有机会在部署任何东西之前检查 schema 的兼容性** [24]。

**Dynamically generated schemas（动态生成 schema —— Avro 的最大优势）**

> [!note] 为什么「schema 里没有 tag 编号」很重要？
> **区别是：Avro 对动态生成的 schema 更友好。**
> 例：假设你有一个关系数据库，**想把它 dump 到文件**，且**想用二进制格式以避免前面提到的文本格式（JSON、CSV、SQL）的问题**。如果你用 Avro，你可以**相当容易地从关系 schema 生成一个 Avro schema（用我们前面看到的 JSON 表示），并用该 schema 编码数据库内容，把它全部 dump 到一个 Avro object container file** [25]。**你为每张数据库表生成一个 record schema，每一列成为该 record 中的一个字段。数据库中的列名映射为 Avro 中的字段名。**
>
> **现在，如果数据库 schema 变了（例如一张表加了一列删了一列），你只需从更新后的数据库 schema 生成新的 Avro schema，并以新的 Avro schema 导出数据。数据导出过程完全不需要关注 schema 的变更——它可以每次运行时都简单地做 schema 转换。** 任何读取新数据文件的人会看到 record 的字段变了，但**由于字段是按名字识别的，更新后的 writer's schema 仍然能与旧的 reader's schema 匹配上。**
>
> 相比之下，**如果你用 Thrift 或 Protocol Buffers 做这件事，字段 tag 很可能必须手工分配**：**每次数据库 schema 变化时，管理员都必须手工更新「数据库列名 → 字段 tag」的映射。**（自动化也许是可行的，但 schema 生成器必须非常小心，不要分配以前用过的字段 tag。）
> **这种动态生成的 schema 根本不是 Thrift 或 Protocol Buffers 的设计目标，但它是 Avro 的设计目标。**

**Code generation and dynamically typed languages**

| 场景 | Thrift / Protocol Buffers | Avro |
|---|---|---|
| **静态类型语言**（Java、C++、C#） | **代码生成很有用**：允许**用高效的内存结构保存解码后的数据**，并允许**在编写访问这些数据结构的程序时在 IDE 里做类型检查和自动补全** | **提供可选的代码生成** |
| **动态类型语言**（JavaScript、Ruby、Python） | **生成代码没什么意义**，因为没有编译期类型检查器需要满足；**代码生成在这些语言里常被认为不好**，因为它们本来就是要避免显式的编译步骤 | **完全不用任何代码生成也能同样好用** |
| **动态生成的 schema**（如从数据库表生成的 Avro schema） | 代码生成是**获取数据的不必要障碍** | **如果你有一个 object container file（它内嵌 writer's schema），你可以直接用 Avro 库打开它，像看 JSON 文件一样看数据。这个文件是自描述的（self-describing），因为它包含所有必要的元数据** |

**这个特性在配合像 Apache Pig [26] 这样的动态类型数据处理语言时尤其有用**：在 Pig 里你可以**直接打开一些 Avro 文件、开始分析它们、并把派生数据集写成 Avro 格式的输出文件，而完全不用考虑 schema**。

##### 4.1.5 The Merits of Schemas（p127）

**先驱**：这些编码所基于的思想绝非新东西。例如它们**与 ASN.1 有很多共同点**，ASN.1 **1984 年首次标准化** [27]。
- 它**曾被用于定义各种网络协议**，它的二进制编码（**DER**）**至今仍被用于编码 SSL 证书（X.509）** [28]。
- **ASN.1 用 tag 编号支持 schema 演化，类似 Protocol Buffers 和 Thrift** [29]。
- **然而它也非常复杂且文档糟糕，所以 ASN.1 大概不是新应用的好选择。**

**专有二进制编码**：许多数据系统也实现了某种专有的二进制编码。例如**大多数关系数据库都有一个网络协议**，你可以通过它向数据库发送查询并得到响应。**那些协议通常是某个特定数据库专有的，数据库厂商提供一个驱动（例如用 ODBC 或 JDBC API）**把数据库网络协议的响应解码成内存中的数据结构。

> [!note] 基于 schema 的二进制编码的四个优点
> 1. **它们可以比各种「binary JSON」变体紧凑得多，因为它们可以从被编码数据中省略字段名。**
> 2. **schema 是一种有价值的文档形式，而且因为 schema 是解码所必需的，你可以确信它是最新的**（而**手工维护的文档很容易与现实脱节**）。
> 3. **保存一个 schema 的数据库让你能在部署任何东西之前，检查 schema 变更的前向和后向兼容性。**
> 4. **对于静态类型编程语言的用户，从 schema 生成代码的能力是有用的，因为它使能了编译期的类型检查。**
>
> **总结：schema 演化提供了与 schemaless / schema-on-read JSON 数据库同类灵活性（见第 39 页），同时还对你的数据提供更好的保证和更好的工具链。**

#### 4.2 Modes of Dataflow（p128）

> [!abstract] 本节的框架
> 兼容性是「一个编码数据的进程」与「另一个解码它的进程」之间的一种关系。这是个相当抽象的想法——**数据从一个进程流向另一个进程的方式有很多**。谁编码数据，谁解码数据？
> 本章余下部分探讨数据在进程之间流动的一些最常见方式：
> 1. **Via databases**（见 §4.2.1）
> 2. **Via service calls**（见 §4.2.2）
> 3. **Via asynchronous message passing**（见 §4.2.3）

##### 4.2.1 Dataflow Through Databases（p129）

**在数据库中，写数据库的进程编码数据，读数据库的进程解码数据。**
- 可能**只有一个进程访问数据库**，那种情况下 reader **只是同一进程的一个更晚的版本**——**那时你可以把「往数据库里存东西」想成「给你未来的自己发一条消息」**。
- **后向兼容性在这里显然是必要的**；否则你未来的自己将无法解码你先前写的东西。
- 一般来说，**几个不同的进程同时访问一个数据库很常见**。它们可能是**几个不同的应用或服务**，也可能**只是同一服务的几个实例**（为了可扩展性或容错并行运行）。

> [!warning] 数据库场景为什么也需要**前向**兼容（易错点）
> 在一个应用正在变化的环境中，**很可能有些访问数据库的进程运行着较新的代码，有些运行着较旧的代码**——例如因为**一个新版本正在进行滚动升级，所以某些实例被更新了而其他的还没有**。
> **这意味着数据库中的一个值可能由较新版本的代码写入，随后被仍在运行的较旧版本的代码读取。因此，数据库也常常需要前向兼容性。**

**然而还有一个额外的坑（图 4-7）**：
- 假设你**给一个 record schema 添加了一个字段，新代码为该新字段写了一个值到数据库。随后，一个较旧版本的代码（它还不知道这个新字段）读取该记录、更新它、并写回。**
- **在这种情形下，理想的行为通常是：旧代码保持那个新字段不变，即使它无法解释它。**
- **前面讨论的编码格式支持这种「未知字段保留」，但有时你需要在应用层面小心。**
  - 例：如果你**把一个数据库值解码成应用中的 model 对象，然后再重新编码那些 model 对象，那个未知字段可能在这个翻译过程中丢失**。
  - **解决这个问题不难；你只需要意识到它。**

**Different values written at different times（不同时间写入的不同值）**
- 数据库通常允许**任何值在任何时候被更新**。这意味着**在单个数据库中，你可能有一些五毫秒前写的值，也有一些五年前写的值。**
- **当你部署应用的一个新版本时（至少对一个服务端应用而言），你可能在几分钟内完全用新版本替换旧版本。同样的说法对数据库的内容不成立：五年前的数据仍然在那里，用最初的编码，除非你从那以后显式重写过它。**
- **这个观察有时被概括为：data outlives code（数据比代码活得久）。**

> [!note] 迁移数据的现实做法
> **把数据重写（迁移）到一个新 schema 当然是可能的，但在大数据集上做这件事很昂贵，所以大多数数据库尽量避免它。**
> **大多数关系数据库允许简单的 schema 变更，比如「添加一个带 null 默认值的新列」，而无需重写已有数据。**（注 v：**MySQL 是例外，它经常重写整张表，即使并不严格需要**，如第 39 页所述。）
> **当读取一个旧行时，数据库为磁盘上被编码数据中缺失的任何列填入 null。**
> **LinkedIn 的文档数据库 Espresso 使用 Avro 做存储，允许它使用 Avro 的 schema 演化规则** [23]。
>
> **因此，schema 演化让整个数据库看起来像是用单一 schema 编码的，即使底层存储可能包含用各个历史版本 schema 编码的记录。**

**Archival storage（归档存储）**
- 也许你**时不时给数据库做一次快照**，比如为了备份或为了加载进数据仓库（见第 91 页）。**这种情况下，数据转储通常会用最新的 schema 编码，即使源数据库中的原始编码包含来自不同时代的混合 schema 版本。因为你反正要复制数据，不妨把这份数据副本一致地编码。**
- **由于数据转储是一次性写入的、此后不可变，像 Avro object container files 这样的格式是很合适的选择。**
- **这也是一个把数据编码成对分析友好的列式格式（如 Parquet，见第 97 页）的好机会。** 第 10 章会更多地讨论使用归档存储中的数据。

##### 4.2.2 Dataflow Through Services: REST and RPC（p131）

**当你有需要通过网络通信的进程时，有几种不同的安排方式。最常见的安排有两个角色：clients 和 servers。**
- **servers 通过网络暴露一个 API，clients 可以连接到 servers 向那个 API 发请求。服务器暴露的 API 被称为 service（服务）。**
- **Web 就是这样工作的**：**clients（Web 浏览器）向 Web 服务器发请求**，发 **GET** 请求下载 HTML、CSS、JavaScript、图片等，发 **POST** 请求向服务器提交数据。**API 由一组标准化的协议和数据格式组成（HTTP、URL、SSL/TLS、HTML 等）。** 因为浏览器、Web 服务器和网站作者大多同意这些标准，**你可以用任何 Web 浏览器访问任何网站**（至少理论上！）。
- **Web 浏览器不是唯一类型的 client。** 例：**运行在移动设备或台式机上的原生 app** 也可以向服务器发网络请求；**运行在 Web 浏览器中的客户端 JavaScript 应用可以用 XMLHttpRequest 变成 HTTP client**（这个技术叫 **Ajax** [30]）。
  - 那种情况下，**服务器的响应通常不是给人看的 HTML，而是便于客户端应用代码进一步处理的数据编码（如 JSON）**。**虽然 HTTP 可能被用作传输协议，但实现在其上的 API 是应用特定的，客户端和服务器需要就该 API 的细节达成一致。**
- **而且，一个服务器本身可以是另一个服务的客户端**（例如一个典型的 web app 服务器充当数据库的客户端）。
  - 这种方式常被用于**按功能领域把一个大应用分解成较小的服务**，使得**一个服务在需要另一个服务的功能或数据时向它发请求**。
  - **这种构建应用的方式传统上被称为 service-oriented architecture (SOA)，最近被精炼并重新包装为 microservices architecture** [31, 32]。

**服务 vs 数据库**

> [!note] 相似与不同
> - 相似：**服务在许多方面与数据库类似：它们通常允许客户端提交和查询数据。**
> - 不同：**数据库允许用第 2 章讨论的查询语言做任意查询，而服务暴露一个应用特定的 API，只允许由服务的业务逻辑（应用代码）预先决定的输入和输出** [33]。
> - **这种限制提供了一定程度的封装：服务可以对客户端能做什么、不能做什么施加细粒度的限制。**
>
> **面向服务/微服务架构的一个关键设计目标是：通过让服务可以独立部署和演进，使应用更容易变更和维护。** 例如，**每个服务应该由一个团队拥有，那个团队应该能够频繁发布服务的新版本，而不必与其他团队协调。** 换言之，**我们应该预期旧版本和新版本的服务器与客户端会同时运行**，因此**服务器和客户端使用的数据编码必须在服务的各个 API 版本之间兼容**——这正是本章一直在讲的东西。

**Web services**

**当 HTTP 被用作与服务对话的底层协议时，就叫 web service。** 这可能有点用词不当，**因为 web service 不只在 Web 上使用，还在几种不同的语境中使用**：
1. **运行在用户设备上的客户端应用**（例如移动设备上的原生 app，或用 Ajax 的 JavaScript web app）**通过 HTTP 向服务发请求**。这些请求**通常走公共互联网**。
2. **一个服务向同一组织拥有的另一个服务发请求**，通常**位于同一数据中心内**，作为 SOA/微服务架构的一部分。（**支持这类用例的软件有时被称为 middleware**。）
3. **一个服务向一个不同组织拥有的服务发请求**，通常**通过互联网**。这被用于**不同组织后端系统之间的数据交换**。这一类别包括在线服务提供的公开 API，例如**信用卡处理系统**，或 **OAuth**（对 user data 的共享访问）。

**REST vs SOAP**

| | **REST** | **SOAP** |
|---|---|---|
| 本质 | **不是协议，而是一种设计哲学**，建立在 HTTP 的原则之上 [34, 35] | **一个用于发起网络 API 请求的基于 XML 的协议** |
| 主张 | **强调简单的数据格式**，**用 URL 标识资源**，**用 HTTP 特性做缓存控制、认证和内容类型协商** | **虽然最常用于 HTTP 之上，但它力求独立于 HTTP，并避免使用大部分 HTTP 特性。** 相反，它带来一大堆**庞杂且复杂的相关标准（web service framework，即 WS-*）** [37] |
| 现状 | **相比 SOAP 人气在上升**，至少在**跨组织服务集成**的语境下 [36]，并**常与微服务相关联** [31] | **尽管 SOAP 及其各种扩展表面上是标准化的，不同厂商实现之间的互操作性经常出问题** [39]。因此，**虽然 SOAP 仍在许多大型企业中使用，但在大多数小公司已失宠** |
| API 描述 | 一个定义格式如 **OpenAPI，也叫 Swagger** [40]，可用于描述 RESTful API 并生成文档 | **WSDL（Web Services Description Language，基于 XML）**。它支持代码生成，使**客户端可以用本地类和方法调用来访问远程服务**（被编码成 XML 消息，再由框架解码回来）。**这在静态类型语言中很有用，在动态类型语言中则不然**（见 §4.1.4） |
| 工具依赖 | RESTful API **倾向更简单的方法，通常涉及更少的代码生成和自动化工具** | **由于 WSDL 不是设计成人类可读的，SOAP 消息也常常复杂到无法手工构造，SOAP 用户严重依赖工具支持、代码生成和 IDE** [38]。**对于使用不被 SOAP 厂商支持的编程语言的用户，与 SOAP 服务集成很困难** |

> [!warning] 两个容易混淆的缩写
> - 注 vii：**尽管缩写相似，SOAP 并不是 SOA 的必要条件。** **SOAP 是一种特定技术，而 SOA 是一种构建系统的通用方法。**
> - 注 vi：**即使在各自阵营内部也有大量争论。** 例如 **HATEOAS（hypermedia as the engine of application state）** 经常引发讨论 [35]。

**The problems with remote procedure calls (RPCs)（远程过程调用的问题）**

> [!note] 历史脉络
> **Web service 只是一长串用于在网络上发起 API 请求的技术的最新化身**，其中许多曾获得大量炒作但有严重问题：
> - **Enterprise JavaBeans (EJB)** 和 Java 的 **Remote Method Invocation (RMI)** 局限于 Java；
> - **Distributed Component Object Model (DCOM)** 局限于微软平台；
> - **Common Object Request Broker Architecture (CORBA)** 过于复杂，**且不提供后向或前向兼容** [41]。
>
> **所有这些都基于 remote procedure call (RPC) 的思想，RPC 自 1970 年代就存在了** [42]。**RPC 模型试图让「向一个远程网络服务发请求」看起来与「在你的编程语言中调用同一进程内的一个函数或方法」相同**（这个抽象叫 **location transparency，位置透明性**）。

> [!warning] 为什么 RPC 的做法「fundamentally flawed（根本缺陷）」—— 六条必考
> 虽然 RPC 起初看起来方便，但这个做法有根本缺陷 [43, 44]。**一个网络请求与一个本地函数调用非常不同：**
> 1. **可预测性**：一个**本地函数调用是可预测的，它要么成功要么失败，只取决于你能控制的参数**。一个**网络请求是不可预测的：请求或响应可能因为网络问题丢失，或远程机器可能缓慢或不可用，而这些问题完全在你的控制之外**。**网络问题是常见的，所以你必须预判它们，例如重试一个失败的请求。**
> 2. **第三种结果**：一个**本地函数调用要么返回结果、要么抛异常、要么永不返回**（因为进入无限循环或进程崩溃）。一个**网络请求有另一种可能的结果：它可能由于 timeout 而「不带结果地返回」。那种情况下，你根本不知道发生了什么：如果你没从远程服务得到响应，你无法知道请求是否通过了。**（第 8 章更详细地讨论这个问题。）
> 3. **重试与幂等**：**如果你重试一个失败的网络请求，有可能请求实际上到了，只是响应丢了。** 那种情况下，**重试会导致该动作被执行多次，除非你在协议里内建去重（幂等，idempotence）机制。本地函数调用没有这个问题。**（第 11 章更详细地讨论幂等。）
> 4. **延迟量级与波动**：**每次调用一个本地函数，它通常花费大致相同的时间执行。一个网络请求比函数调用慢得多，而且它的延迟波动极大：状态好时可能不到一毫秒完成，但当网络拥塞或远程服务过载时，做完全相同的事可能需要好几秒。**
> 5. **参数传递**：**当你调用一个本地函数时，你可以高效地传给它「指向本地内存中对象的引用（指针）」。当你发起一个网络请求时，所有这些参数都必须被编码成可以通过网络发送的字节序列。这在参数是数字或字符串这样的原语时还好，但遇到较大的对象就很快成问题。**
> 6. **语言互操作**：**客户端和服务可能用不同的编程语言实现，所以 RPC 框架必须把数据类型从一种语言翻译成另一种语言。这可能最终很丑陋，因为并非所有语言都有同样的类型——回想 JavaScript 对大于 $2^{53}$ 的数字的问题（见第 114 页）。这个问题在单一语言的单进程里不存在。**
>
> **所有这些因素意味着：试图让一个远程服务太像你编程语言中的一个本地对象是没有意义的，因为它根本是另一回事。REST 的部分吸引力在于它并不试图隐藏它是一个网络协议这件事**（尽管这似乎并不能阻止人们在 REST 之上构建 RPC 库）。

**Current directions for RPC（RPC 的当前方向）**

尽管有这些问题，**RPC 并没有消失**。各种 RPC 框架建立在本章提到的所有编码之上：
- **Thrift 和 Avro 自带 RPC 支持**；
- **gRPC 是使用 Protocol Buffers 的 RPC 实现**；
- **Finagle 也用 Thrift**；
- **Rest.li 用 JSON over HTTP**。

> [!note] 新一代 RPC 框架更显式的地方
> - **Finagle 和 Rest.li 用 futures (promises) 来封装可能失败的异步动作。** **Futures 也简化了「你需要并行向多个服务发请求并合并其结果」的情形** [45]。
> - **gRPC 支持 streams（流），一次调用不只由一个请求和一个响应组成，而是随时间推移的一系列请求和响应** [46]。
> - **其中一些框架还提供 service discovery**，即**允许客户端找出它可以在哪个 IP 地址和端口号找到某个特定的服务**。第 6 章 Request Routing（p214）会回到这个话题。

**REST vs RPC 的适用边界**

| | 倾向 |
|---|---|
| **自定义的带二进制编码格式的 RPC 协议** | **能达到比 JSON over REST 这类通用方案更好的性能** |
| **RESTful API** | **对实验和调试很好**（你可以**直接用 Web 浏览器或命令行工具 curl 向它发请求，不需要任何代码生成或软件安装**）；**被所有主流编程语言和平台支持**；**有庞大的工具生态可用**（服务器、缓存、负载均衡器、代理、防火墙、监控、调试工具、测试工具等） |
| **结论** | **由于这些原因，REST 似乎是公开 API 的主流风格。RPC 框架的主要焦点在于同一组织拥有的服务之间的请求，通常在同一个数据中心内。** |

**Data encoding and evolution for RPC**

> [!note] RPC 演化的一条重要简化假设
> 为了可演进性，**RPC 客户端和服务器能够被独立地变更和部署**是重要的。
> **与数据流经数据库（上一节所述）相比，我们可以做一个简化假设：假设所有服务器会被先更新，然后才是所有客户端。因此，你只需要在「请求」上有后向兼容性，在「响应」上有前向兼容性。**（这与数据库场景要双向都兼容形成对比。）
>
> **一个 RPC 方案的后向和前向兼容性质继承自它所使用的任何编码**：
> - **Thrift、gRPC (Protocol Buffers) 和 Avro RPC 可以按照各自编码格式的兼容性规则来演化。**
> - **在 SOAP 中，请求和响应用 XML schema 指定。它们可以被演化，但有一些微妙的陷阱** [47]。
> - **RESTful API 最常用 JSON（没有正式规定的 schema）作为响应，用 JSON 或 URI-encoded/form-encoded 的请求参数作为请求。添加可选的请求参数和给响应对象添加新字段，通常被认为是维持兼容性的变更。**

**服务兼容性的额外困难**：**RPC 常用于跨组织边界的通信，所以服务的提供者往往无法控制它的客户端，也无力强迫它们升级。** 因此**兼容性需要被维持很长时间，也许是无限期地**。**如果需要一个破坏兼容性的变更，服务提供者往往最终会并行维护多个版本的服务 API。**

> [!tip] API 版本号的难题
> **关于 API 版本控制应该如何工作（即客户端如何指示它想使用哪个版本的 API [48]），目前没有共识。**
> - **对 RESTful API，常见做法是在 URL 里用一个版本号，或在 HTTP Accept header 里。**
> - **对于用 API key 识别特定客户端的服务，另一个选项是把客户端请求的 API 版本存在服务器上，并允许通过一个独立的管理界面更新这个版本选择** [49]。

##### 4.2.3 Message-Passing Dataflow（p136）

我们已经看了编码数据从一个进程流向另一个进程的不同方式。
- 到目前为止讨论了 **REST 和 RPC**（**一个进程通过网络向另一个进程发请求，并期望尽快得到响应**）；
- 以及**数据库**（**一个进程写编码数据，另一个进程在未来某个时候再读出来**）。
- 最后一节简要看 **asynchronous message-passing systems（异步消息传递系统）**，它们**介于 RPC 和数据库之间**：
  - **它们类似 RPC 在于客户端的请求（通常叫 message）以低延迟被投递到另一个进程**；
  - **它们类似数据库在于消息不是通过直接的网络连接发送的，而是通过一个叫 message broker（消息代理，也叫 message queue 或 message-oriented middleware）的中介，它临时存储消息。**

**使用 message broker 相比直接 RPC 的五个优点**

1. **如果接收方不可用或过载，它可以充当一个缓冲，从而提升系统可靠性；**
2. **它可以自动把消息重新投递给崩溃了的进程，从而防止消息丢失；**
3. **它避免了发送方需要知道接收方的 IP 地址和端口号**（**在虚拟机经常来来去去的云部署中这尤其有用**）；
4. **它允许一条消息被发给多个接收者；**
5. **它在逻辑上把发送方与接收方解耦**（**发送方只是发布消息，并不关心谁消费它们**）。

> [!warning] 与 RPC 的一个关键差异
> **消息传递通信通常是单向的：发送方通常不期望收到对它消息的回复。** 一个进程可以发送响应，但**这通常会在一个单独的通道上完成**。
> **这种通信模式是异步的：发送方不等待消息被投递，而只是发出它然后就忘了它。**

**Message brokers（消息代理）**
- 过去，消息代理的版图被来自 **TIBCO、IBM WebSphere、webMethods** 等公司的商业企业级软件主导。
- 最近，**开源实现如 RabbitMQ、ActiveMQ、HornetQ、NATS 和 Apache Kafka 变得流行**。第 11 章会更详细地比较它们。
- **详细的投递语义因实现和配置而异，但大体上消息代理被这样使用：一个进程向一个命名的 queue 或 topic 发送一条消息，代理确保消息被投递给该 queue/topic 的一个或多个 consumer 或 subscriber。同一个 topic 上可以有多个 producer 和多个 consumer。**
- **一个 topic 只提供单向数据流。不过，一个 consumer 可以自己向另一个 topic 发布消息**（这样你就可以把它们串起来，第 11 章会看到），**或者向一个由原消息发送方消费的 reply queue 发布**（允许类似 RPC 的请求/响应数据流）。
- **消息代理通常不强制任何特定的数据模型——一条消息只是带一些元数据的一段字节序列**，所以你可以用任何编码格式。**如果编码是前向和后向兼容的，你就拥有最大的灵活性来独立改变 publisher 和 consumer，并以任意顺序部署它们。**
- **如果一个 consumer 把消息重新发布到另一个 topic，你可能需要小心保留未知字段**，以防前面在数据库语境中描述过的那个问题（图 4-7）。

**Distributed actor frameworks（分布式 actor 框架）**

> [!note] actor model 是什么
> **actor model 是单进程内并发的一种编程模型。** 不是直接处理线程（以及相关的竞态条件、加锁和死锁问题），**逻辑被封装在 actors 里。每个 actor 通常代表一个客户端或实体，它可能有一些局部状态（不与任何其他 actor 共享），并通过收发异步消息与其他 actor 通信。**
> **消息投递是不保证的：在某些错误场景下，消息会丢失。**
> **由于每个 actor 一次只处理一条消息，它不需要操心线程，并且每个 actor 可以被框架独立调度。**
>
> 在**分布式 actor 框架**中，这个编程模型被用于**把一个应用扩展到多个节点**。
> **无论发送方和接收方在同一节点还是不同节点，都使用同样的消息传递机制。如果它们在不同节点，消息被透明地编码成字节序列、通过网络发送、并在另一端解码。**

> [!note] 为什么 location transparency 在 actor 模型里比在 RPC 里工作得更好
> **因为 actor 模型本来就假设消息可能丢失，即使在单进程内也是如此。**
> 虽然网络上的延迟可能高于同一进程内的延迟，**但在使用 actor 模型时，本地通信和远程通信之间的根本错配要小一些。**
>
> **一个分布式 actor 框架本质上把一个消息代理和一个 actor 编程模型集成到单一框架里。**
> 不过，**如果你想对你的基于 actor 的应用做滚动升级，你仍然必须操心前向和后向兼容性**，因为**消息可能从运行新版本的节点发到运行旧版本的节点，反之亦然**。

三个流行分布式 actor 框架对消息编码的处理：

| 框架 | 消息编码做法 |
|---|---|
| **Akka** | **默认使用 Java 内置的序列化，这不提供前向或后向兼容性。不过你可以用诸如 Protocol Buffers 的东西替换它，从而获得做滚动升级的能力** [50] |
| **Orleans** | **默认使用一种不支持滚动升级部署的自定义数据编码格式；要部署应用的新版本，你需要建立一个新集群、把流量从旧集群迁到新集群、然后关闭旧集群** [51, 52]。**和 Akka 一样，可以使用自定义的序列化插件** |
| **Erlang OTP** | **令人惊讶地难以对 record schema 做变更**（尽管系统有许多为高可用设计的特性）；**滚动升级是可能的，但需要仔细规划** [53]。**一个实验性的新 maps 数据类型（一种类 JSON 结构，2014 年在 Erlang R17 中引入）可能在未来让这变得更容易** [54] |

#### 4.3 Summary（p139）

> [!abstract] 第 4 章要点收敛
> 本章我们看了**把数据结构变成网络上或磁盘上的字节的几种方式**。我们看到**这些编码的细节不仅影响它们的效率，更重要的是也影响应用的架构和你部署它们的选择**。
>
> **具体来说，许多服务需要支持滚动升级（rolling upgrade），即一个新版本的服务被逐步地一次部署到少数几个节点，而不是同时部署到所有节点。** 滚动升级允许：
> - **不停机地发布服务的新版本**（从而**鼓励频繁的小发布胜过罕见的大发布**）；
> - **让部署风险更低**（允许**有缺陷的发布在影响到大量用户之前被检测到并回滚**）。
> 这些性质**对可演进性（改变一个应用的容易程度）极其有益**。
>
> **在滚动升级期间，或出于各种其他原因，我们必须假设不同节点运行着我们应用代码的不同版本。因此，系统中流动的所有数据以一种提供后向兼容性（新代码能读旧数据）和前向兼容性（旧代码能读新数据）的方式被编码是重要的。**

**三类编码格式与它们的兼容性质**

| 类别 | 评价 |
|---|---|
| **编程语言特有的编码** | **局限于单一编程语言，且常常无法提供前向和后向兼容性** |
| **文本格式如 JSON、XML 和 CSV** | **广泛使用，它们的兼容性取决于你如何使用它们。它们有可选的 schema 语言，有时有帮助有时是妨碍。这些格式在数据类型上有些模糊，所以你必须小心数字和二进制串这类东西** |
| **二进制、schema 驱动的如 Thrift、Protocol Buffers 和 Avro** | **允许紧凑、高效的编码，带有明确定义的前向和后向兼容性语义。schema 对静态类型语言中的文档记录和代码生成很有用。不过它们有一个缺点：数据需要先解码才是人类可读的** |

**三种数据流模式**
1. **Databases** —— **写数据库的进程编码数据，读数据库的进程解码数据**；
2. **RPC 和 REST API** —— **客户端编码一个请求，服务器解码该请求并编码一个响应，客户端最后解码该响应**；
3. **异步消息传递（使用消息代理或 actor）** —— **节点之间通过互相发送消息来通信，消息由发送方编码、由接收方解码**。

> [!tip] 结语
> **我们可以得出结论：只要多一点小心，后向/前向兼容性和滚动升级是相当可以实现的。愿你应用的演进迅速、部署频繁。**

> [!question] 第 4 章自测
> 1. 为什么 rolling upgrade 迫使我们要同时兼顾后向和前向兼容？两者的精确定义？
> 2. 语言内置编码的 4 个问题（含安全类问题 CWE-502 的本质）。
> 3. JSON/XML/CSV 的 4 类微妙问题；$2^{53}$ 的 Twitter 例子；Base64 的代价是多少百分比？
> 4. 本章 6 种编码的字节数对比：JSON 81 / MessagePack 66 / Thrift Binary 59 / Thrift Compact 34 / Protobuf 33 / Avro 32。
> 5. Thrift CompactProtocol 的变长整数：哪些范围用几字节？
> 6. `required`/`optional` 在二进制里有没有体现？加字段为什么不能设 required？删字段的两条限制？
> 7. 为什么 Protocol Buffers 的 `repeated` 允许「单值→多值」演化，而 Thrift 的 list 不允许？
> 8. Avro 为什么能把一条记录压到 32 字节？它的代价是什么？
> 9. writer's schema / reader's schema 的 fidelidad 解析规则（顺序不同、多字段、缺字段分别怎么办）？
> 10. Avro 只能增删「有默认值的字段」——违反会造成哪种兼容性破坏？
> 11. 读者如何知道 writer's schema？三种语境各自的解法。
> 12. 为什么 Avro 对动态生成 schema 友好，Thrift/Protobuf 不友好？
> 13. 数据库场景为什么需要前向兼容？「data outlives code」是什么意思？旧代码改写一个新字段会怎样？
> 14. REST 与 SOAP 的定位差异（6 个维度）；为什么 REST 适合公开 API、RPC 适合数据中心内部？
> 15. RPC 「根本缺陷」的 6 条；其中 timeout 造成的第三种结果是什么？
> 16. RPC 演化为什么只需「请求后向、响应前向」？数据库场景为什么不一样？
> 17. message broker 相比直接 RPC 的 5 个优点；actor 模型里为什么 location transparency 更站得住脚？

---

## Part II. Distributed Data（p150）

> [!abstract] Part II 主线
> **对于一项成功的技术，现实必须优先于公共关系，因为大自然是骗不了的。** —Richard Feynman，Rogers Commission Report (1986)
>
> Part I 讨论的是**数据存在单机上**时数据系统的各个方面。现在，在 Part II，我们上升一个层级并问：**如果多台机器参与数据的存储和检索，会发生什么？**

**你可能想把数据库分布在多台机器上的三个理由**

| 理由 | 说明 |
|---|---|
| **Scalability** | 如果你的**数据量、读负载或写负载**增长到超过单台机器能处理的程度，你可以潜在地把负载分散到多台机器上 |
| **Fault tolerance / high availability** | 如果你的应用需要**即使一台机器（或几台机器、或网络、或整个数据中心）宕机也能继续工作**，你可以**用多台机器给你冗余。当一台失效时，另一台可以接管** |
| **Latency** | 如果你**在世界各地有用户**，你可能想**在各个地点都有服务器**，这样每个用户都能**从地理上靠近他们的数据中心得到服务**。这避免了用户必须**等待网络数据包环球跑半圈** |

**Scaling to Higher Load（向更高负载扩展）**

| 架构 | 说明 | 问题 |
|---|---|---|
| **Shared-memory architecture（共享内存架构）**（vertical scaling / scaling up） | **买一台更强大的机器。许多 CPU、许多 RAM 芯片和许多磁盘可以被连接在同一个操作系统下，一个快速互连允许任何 CPU 访问内存或磁盘的任何部分。在这种架构里，所有组件可以被当作一台单一机器** [1] | **成本增长快于线性**：一台有 **2 倍 CPU、2 倍 RAM、2 倍磁盘容量**的机器通常**花费显著超过 2 倍**。而且**由于瓶颈，2 倍大的机器不一定能处理 2 倍的负载**。**只能局限于单一地理位置** |
| **Shared-disk architecture（共享磁盘架构）** | **几台机器有独立的 CPU 和 RAM，但把数据存在一个机器间共享的磁盘阵列上，机器间通过快速网络连接**（注 ii：**NAS 或 SAN**） | **contention 和加锁的开销限制了可扩展性** [2]。**被用于某些数据仓库负载** |

> [!note] NUMA 的补充（注 i）
> 在大型机器中，**尽管任何 CPU 都能访问内存的任何部分，某些内存 bank 离某个 CPU 比其他 CPU 更近（这叫 nonuniform memory access，或 NUMA** [1]）。**为了高效利用这种架构，处理需要被拆分，使每个 CPU 主要访问它附近的内存——这意味着即使表面上跑在一台机器上，分区仍然是必需的。**

**Shared-Nothing Architectures（无共享架构）**
- 相比之下，**shared-nothing 架构** [3]（有时叫 **horizontal scaling 或 scaling out**）**赢得了大量人气**。
- 在这种做法里，**每台运行数据库软件的机器或虚拟机被称为一个 node（节点）。每个节点独立地使用它的 CPU、RAM 和磁盘。节点之间的任何协调都在软件层面完成，使用一个传统的网络。**
- **无共享系统不需要特殊硬件**，所以**你可以用任何性价比最好的机器**。
- **你可以潜在地跨多个地理区域分布数据**，从而**减少用户延迟**，并**潜在地能够承受失去整个数据中心**。
- **有了云上的虚拟机部署，你不必在 Google 规模上运营：即使对小公司，多区域分布式架构现在也是可行的。**

> [!warning] 本书的立场（为什么聚焦 shared-nothing）
> 本书这一部分聚焦无共享架构——**不是因为它们对每个用例都必然是最佳选择，而是因为它们最需要你（应用开发者）谨慎。**
> **如果你的数据分布在多个节点上，你需要意识到这种分布式系统中出现的约束和权衡——数据库无法神奇地把这些对你隐藏起来。**
>
> **虽然分布式无共享架构有很多优点，但它通常也给应用带来额外的复杂性，并有时限制你能使用的数据模型的表达力。**
> **在某些情况下，一个简单的单线程程序能显著地比一个有超过 100 个 CPU 核的集群表现得更好** [4]。
> 另一方面，**无共享系统可以非常强大。** 接下来的几章会深入讨论数据被分布时产生的问题。

**Replication Versus Partitioning（复制 vs 分区）**

数据跨多节点分布的两种常见方式：

| 机制 | 说明 | 章节 |
|---|---|---|
| **Replication（复制）** | **在几个不同节点上保存同一份数据的副本，可能在不同位置。复制提供冗余：如果某些节点不可用，数据仍能从剩余节点提供。复制也能帮助提升性能** | 第 5 章 |
| **Partitioning（分区）** | **把一个大数据库拆分成称为 partitions 的较小子集，使不同分区可以被指派到不同节点（也叫 sharding，分片）** | 第 6 章 |

**这些是分离的机制，但它们常常携手并进**，如图 II-1 所示。

> [!info] 建议复习原书图表：第 175 页 - 图 II-1
> 一句话概括：一个数据库被分成两个分区，每个分区有两个副本；
> 核心结论：**复制（多节点持同一份数据副本）与分区（把大数据集切成子集）是两个正交、可组合的机制——分区负责「装得下」，复制负责「丢不了 + 就近 + 扛得住读」。**

有了对这些概念的理解，我们就可以讨论你在分布式系统中需要做的艰难权衡。**第 7 章讨论事务**，因为那会帮助你理解**在一个数据系统里可能出错的所有事情，以及你能对此做什么**。**第 8 和第 9 章**讨论分布式系统的根本限制作为本部分的收尾。
之后，在本书的 Part III，我们会讨论如何把几个（可能是分布式的）数据存储**集成成一个更大的系统**，满足一个复杂应用的需求。但首先，让我们谈谈分布式数据。

---

### 第 5 章 Replication（p151）

> [!abstract] 本章主线
> **复制就是通过网络在多台机器上保留同一份数据的副本。** 想做复制的理由无非三条：**让数据在地理上靠近用户（降低延迟）；即使部分组件失效也让系统继续工作（提高可用性）；扩展能服务读查询的机器数量（提高读吞吐）。**
> 本章假设**每份副本都能容纳整个数据集**（如果这不可能，就需要第 6 章的 **分区**）。
> 本章的主轴是三选一的架构：**single-leader（单主）/ multi-leader（多主）/ leaderless（无主）**。三种方案的差别不在语法，而在**它们各自隐含了什么样的写顺序假设**——而「写顺序」正是冲突是否存在的根源。

> [!info] 为什么是_ALLWAYS_先看这张表
> | 维度 | **单主复制** | **多主复制** | **无主复制** |
> |---|---|---|---|
> | 写往哪里 | 唯一的 leader | 任意一个 leader | 并行发给多个节点 |
> | 是否有写冲突 | **无**（写顺序由 leader 单点确定） | **有**，必须解决 | **有**，必须解决（含 read repair / hinted handoff 期间产生的冲突） |
> | 可推理性 | 最容易 | 难 | 难 |
> | 容错（节点/网络） | 一般（需要 failover） | 强（支持离线写） | 强（天然容忍单个节点失效） |
> | 一致性强度 | 可做强 | 弱 | 弱（通常 eventual） |
>
> 核心结论：**你为「去掉单点 leader」付出的代价，就是必须自己处理并发写。**

#### 5.1 Leaders and Followers（p152）

**每个存有整份数据库拷贝的节点叫 replica（副本）。** 问题不可避免地来了：**怎么确保所有数据最终落到所有副本上？**
**每一次写都必须被每个副本处理**，否则副本就不再持有相同数据。最常见的解法叫 **leader-based replication**（也叫 **active/passive** 或 **master–slave replication**），见图 5-1。工作方式：

1. **其中一个副本被指定为 leader**（也叫 **master** 或 **primary**）。当客户端想写数据库时，**必须把请求发给 leader**，leader 先把新数据写到它的本地存储。
2. **其他副本叫 followers**（也叫 **read replicas、slaves、secondaries** 或 **hot standbys**）。注 i：**同一个 leader 可以有 followers。** 每当 leader 把新数据写到本地存储时，**它也把该数据变更作为 replication log（复制日志）或 change stream（变更流）的一部分发给它的所有 followers**。
3. **每个 follower 从 leader 那里拿到 log，并把它写到本地磁盘，同时按顺序应用其中的数据变更**——**就像 leader 最初写它们时的顺序一样**。
4. **当 follower 应用了 log 中的所有变更后，它就有了与 leader 一致的数据副本。**
5. **客户端可以从 leader 或任何一个 follower 读数据。** 但**只有 leader 能接受写**（从客户端的角度看，followers 是只读的）。

> [!info] 建议复习原书图表：第 152 页 - 图 5-1
> 一句话概括：基于 leader（master–slave）的复制拓扑——leader 处理写并把变更流下发给 followers；
> 核心结论：**所有写都经过 leader 这一条路径，因而天然定义了一个总的写顺序——「没有冲突」是单主架构最大的礼物，也是它最大的限制。**

**支持单主复制的系统**

| 类别 | 代表 |
|---|---|
| 关系数据库 | **PostgreSQL**（自 **9.0** 起）、**MySQL**、**Oracle Data Guard** [2]、**SQL Server 的 AlwaysOn Availability Groups** [3] |
| 非关系数据库 | **MongoDB、RethinkDB、Espresso** |
| 分布式消息队列 | **Kafka** [5]、**RabbitMQ 的 highly available queues** [6] |
| 非 leader 的替代方案 | **chain replication（链式复制）**，用于 Microsoft Azure Storage [10, 11] |

##### 5.1.1 Synchronous Versus Asynchronous Replication（p153）

**复制流程的一个可调开关**：leader  follower 之间多长时间同步一次？两种选择：

| | **同步复制（synchronous）** | **异步复制（asynchronous）** |
|---|---|---|
| 流程 | **leader 等待 follower 确认已收到并处理了该写，才向客户端报告成功** | **leader 发送消息但不等待 follower 的响应** |
| **优点** | **follower 保证与 leader 有同样新的数据副本。如果 leader 突然失效，我们确信数据在 followers 上仍然可用** | **leader 能继续处理写，即使它所有的 followers 都落后了**（只是此时 leader 是唯一最新的节点） |
| **缺点** | **如果 follower 无响应（因崩溃、网络故障或任何其他原因），写就无法被处理。leader 必须阻塞所有写并等待，直到那个副本再次可用** | **如果 leader 失效且不可恢复，任何尚未复制到 followers 的写都会丢失。这意味着一个写即使已被向客户端确认为成功，也不保证它是持久的** |

> [!info] 建议复习原书图表：第 153 页 - 图 5-2
> 一句话概括：leader + 一个同步 follower + 一个异步 follower；leader 只等同步 follower 的确认就向客户端返回 OK；
> 核心结论：**「leader 等谁」决定了「leader 挂了会丢什么」——同步 follower 是 durability 的锚点。**

> [!warning] 必考：`semi-synchronous`（半同步）到底是什么
> **让所有 followers 都同步是不切实际的**：**任何一个节点中断都会让整个系统停住。** 实践中，如果数据库启用了同步复制，**通常意味着「其中一个 follower 是同步的，其他 followers 是异步的」。**
> **一旦那个同步 follower 变慢或不可用，就把某个异步 follower 提升为同步的。** 这保证了**你至少在两个节点（leader 和一个同步 follower）上有最新的数据副本**。这种配置被称为 **semi-synchronous** [7]。
>
> **通常基于 leader 的复制被配置成完全异步**。此时若 leader 失效且不可恢复，**任何尚未复制到 followers 的写都会丢失**——**即使它们已被向客户端确认为成功**。
> 这个削弱 durability 的做法**却被广泛使用，尤其在 followers 数量多、地理分散时**。看来，比起牺牲可用性/延迟，人们更愿意接受一定的数据丢失风险。

> [!tip] 补充：chain replication（注 ii）
> **Chain replication [8, 9] 是一种能够同时提供 strong durability 与 availability 的方法，而不需要同步复制到所有节点。** 本书不展开。

##### 5.1.2 Setting Up New Followers（p155）

有时你需要**增加副本数**或**替换失效节点**，即需要搭建一个新的 follower。**怎么确保新的 follower 有 leader 数据的一份准确拷贝？**

> [!warning] 反直觉：**把数据文件从一个节点拷到另一个节点通常是不够的**
> 因为**客户端在持续向数据库写数据**，**一个标准的文件拷贝会在不同时间点看到数据库的不同部分**，结果**可能毫无意义**。
> 你可能想到**通过锁定数据库（使其不可写）来让磁盘上的文件保持一致**——但那会**违背我们「高可用」的目标**。

**正确的 4 步**

1. **在某一时刻对 leader 的数据库做一次 consistent snapshot（一致性快照）**，不必锁库。**大多数数据库都有这个功能，因为备份需要它。** 某些场景下可用第三方工具，例如 **MySQL 的 innobackupex** [12]。
2. **把快照拷贝到新的 follower 节点。**
3. **follower 连到 leader，并请求「快照那个时刻之后发生的所有数据变更」。** 这要求**快照与 leader 复制日志中的一个精确位置相关联**。这个位置在不同数据库里有不同名字：**PostgreSQL 叫 log sequence number；MySQL 叫 binlog coordinates。**
4. **当 follower 已经处理完快照之后的所有积压变更后，我们说它已经 caught up（追上了）。** 之后它可以继续处理 leader 上发生的实时变更。

设置一个 follower 的实际步骤**因数据库而异**，某些系统中**完全是自动化的**。

##### 5.1.3 Handling Node Outages（p156）

任何节点都可能宕机——也许因为**为了安装内核安全补丁而重启机器**，也许因为故障（unexpected failure）。**能在不停机的情况下 reboot 单个节点**是运维上的巨大优势。我们的目标是：**即使个别节点失效，也要保持整个系统运行，并让节点中断的影响尽可能小。**

**（a）Follower failure: Catch-up recovery（追随者失效：追赶式恢复）**

- 每个 follower 在**本地磁盘**上保存**一份从 leader 收到的数据变更的 log**。
- **如果 follower 崩溃并重启，或者 leader 与 follower 之间的网络暂时中断**，follower 可以从它的 log 恢复：**它知道自己在故障前处理的最后一笔事务，于是连到 leader 并请求那之后的全部数据变更**。
- 拿到这些变更后，**follower 按 leader 的顺序应用它们**，从而 **catch up** 到 leader。

**（b）Leader failure: Failover（领导者失效：故障转移）**

处理 leader 失效更棘手，包含三件事：**把某个 follower 提升为新 leader；让客户端把写发给新 leader；让其他 followers 开始消费来自新 leader 的数据变更。** 这个过程叫 **failover（故障转移）**。

一个自动 failover 过程通常由 **3 步**组成：

1. **确定 leader 已经失效。** 大多数系统用 **timeout（超时）**：节点之间频繁互发心跳消息，**如果一个节点在一段时间内（比如 30 秒）没有响应，就认为它已经死了。**（如果 leader 是被计划停机维护，这就不适用，因为那时是由运维团队决定哪个节点成为新 leader。）
2. **选出一个新 leader（choosing a new leader）。** 这可以**通过选举过程完成**——**leader 由剩余的副本选举选出**，通常使用**共识算法**（**Paxos**、**Raft**、Zab，见第 9 章）；也可以**由一个先前被选举出来的 controller 节点来指定**。**最佳候选者通常是那个带有 leader 最新数据变更的副本**（以尽量减少数据丢失）。让自己所有节点都同意新 leader 是个共识问题，见第 9 章。
3. **重新配置系统以使用新 leader。** 客户端现在必须**把它们的写请求发给新 leader**（见第 6 章 "Request Routing" p214）。**如果老 leader 又回来了，它可能仍然认为自己是 leader，而没有意识到其他副本已经让它下台。系统需要确保老 leader 变成 follower 并承认新 leader。**

> [!warning] Failover 满是坑：六个具体的失效模式（必考）
> 1. **如果用了异步复制，且新 leader 在失效前没有收到老 leader 的全部写** → **通常新 leader 身上缺的那些写就被丢弃了**，即使客户端已被确认成功。这可能违反 durability。
> 2. **丢失的写还可能与其他写发生意外冲突**：如新 leader 重新开始接收写（包括它曾经丢失的那些位置），就有可能出现**不同副本上的值被不同写入覆盖了**的情形。
> 3. **Split brain（脑裂）**：**两个节点都认为自己是 leader。** 这种情况很危险：**如果两者都接受写，而没有解决冲突的过程，数据很可能丢失或损坏。** 作为安全兜底（注 iii：**俗称 STONITH，即 "Shoot The Other Node In The Head"**，源自《High Availability》Linux 项目 [13, 14]），**某些系统有机制在检测到两个 leader 时关闭其中一个节点。** 但如果这个机制设计得不好，可能**把两个 leader 都关掉** [13, 14]。
> 4. **leader 被判定为死亡之前的正确超时是多少？** **超时更长意味着 leader 失效时恢复时间更长。超时太短则会产生不必要的 failover**：例如一次**临时的负载尖峰**导致节点响应时间超过超时阈值，或一次**网络抖动**导致数据包延迟，就会被误判为 leader 死亡。**不必要的 failover 会加重局势**：如果系统已经在高负载下挣扎，而 failover 又让情形更糟（新 leader 还没追上，旧 leader 已被武力下线），很可能演变成**级联失效**。
> 5. **共识要求多数投票**：如果参与投票的节点数不够，或出现网络问题，failover 就没法进行。
> 6. **failover 之后，旧 leader 与新 leader 都可能接受写**——这在最好的情况下需要额外的冲突解决，在最坏的情况下会彻底破坏数据。

> [!question] 自测
> failover 的三步是什么？举出至少 4 种 failover 可能出错的方式（异步丢失、脑裂、超时调参、双 leader 并存、少数派无法选举等）。
>
> **这些都是权衡，failover 问题没有简单答案。** 由于可能出错的地方太多，**有些运维团队宁愿手工执行 failover**，即使软件支持自动 failover。

##### 5.1.4 Implementation of Replication Logs（p158）

基于 leader 的复制在底层是怎么工作的？实践中**有几种不同的复制方法**，逐一简要说明。

**（1）Statement-based replication（基于语句的复制）**

最简单的情形：**leader 把执行的每个 write request 的 statement（语句，如 `INSERT`、`UPDATE`、`DELETE`）记下来，把这条语句发给 followers。**
每个 follower 解析并执行这条 SQL 语句，**就像它从客户端收到的一样**。

听起来合理，但**有很多方式可以让这种方法崩溃**：

| 失效点 | 具体例子 |
|---|---|
| **非确定性函数** | 任何调用 **`NOW()`**（取当前时间）或 **`RAND()`**（取随机数）的语句，**很可能在不同副本上生成不同的值** |
| **自增列 / 依赖现有数据的语句** | 如果语句用了 **autoincrementing column**，或依赖数据库中的**现有数据**（例如 `UPDATE ... WHERE <某条件>`），**它们必须在每个副本上以完全相同的顺序执行**，否则结果不同。当有多个**并发执行的事务**时，很难满足这个要求。 |
| **有副作用的语句** | **Triggers、stored procedures、user-defined functions** 可能**在不同副本上产生不同的副作用**，除非那些副作用是确定性的。 |

> [!note] 免责与实践
> **绕过这些问题是可能的**——例如 leader 可以在记录语句之前把任何非确定性的值固定下来——但因为**边界情形太多，现在通常优选其他复制方法**。
> **MySQL 在 5.1 之前使用基于语句的复制。今天它仍在 VoltDB 中使用** [15]。

**（2）Write-ahead log (WAL) shipping（预写日志传送）**

第 3 章讨论过**存储引擎如何在磁盘上表示数据**，我们发现**通常每个写都会被追加到一个 log**：

| 引擎 | log 的角色 |
|---|---|
| **log-structured 存储引擎**（见 "SSTables and LSM-Trees" p76） | **这个 log 是主要的存储位置**。后台对 log segments 做 compaction 和 garbage collection |
| **覆写单个磁盘块的 B-tree**（见 "B-Trees" p79） | 每次修改**先写到一个 write-ahead log**，以便索引能在崩溃后恢复到一个一致状态 |

在任一情况下，**那个 log 都是一个包含数据库所有写的 append-only 字节序列**。我们可以使用**完全相同的 log 在另一个节点上构建副本**：**除了把 log 写到自己的磁盘之外，leader 也通过网络把它发送给 followers。**
**PostgreSQL 和 Oracle 等使用这种方法** [16]。

> [!warning] WAL shipping 的主要缺点（必考）
> **log 描述的是非常低层次的数据：哪些字节在哪个磁盘块里被改变了。** 这让复制**与存储引擎紧密耦合**。
> **如果数据库改变了它的存储格式——比如从一个版本到另一个版本——通常不可能让 leader 和 followers 运行不同版本的数据库软件。**
>
> **这看似是个次要的实现细节，但对运维可能有重大影响：**
> - **如果复制协议允许 follower 使用比 leader 更新的软件版本**，你就可以做**零停机升级**：先升级 followers，然后执行一次 failover，让已经升级的节点之一成为新 leader。
> - **如果复制协议不允许这种版本错配（WAL shipping 通常就是这种情况），这样的升级就需要停机。**

**（3）Logical (row-based) log replication（逻辑（基于行）日志复制）**

另一种选择：**为复制和存储引擎使用不同的 log 格式**，从而**让复制 log 与存储引擎的内部表示解耦**。这种 log 叫 **logical log（逻辑日志）**，以区别于存储引擎的（physical）数据表示。

**关系数据库的逻辑日志通常是「以行为粒度描述对数据库表的写」的一串记录**：

| 操作 | log 内容 |
|---|---|
| **插入行** | **包含所有列的新值** |
| **删除行** | 包含**足以唯一标识被删行的信息**——**通常是主键**；但如果表没有主键，**所有列的旧值都需要被记下来** |
| **更新行** | 包含**足以标识被更新行的信息**（通常主键），以及**所有列的新值**（或至少被改变列的新值） |

**一个修改多行的事务会生成若干条这样的日志记录，后面跟着一条指示该事务已提交的记录。**（**MySQL 的 binlog 在被配置为 row-based replication 时使用这种方法** [17]。）

> [!note] 逻辑日志复制的两大优点
> 1. **因为与存储引擎内部解耦，它更容易做到向后兼容** —— 从而使** leader 和 follower 能运行不同版本的数据库软件，甚至不同的存储引擎**。
> 2. **它也允许外部系统轻松解析。** 这点极其有用：如果你想**把数据库的内容发送到一个外部系统**（例如用于离线分析的数据仓库，或用于构建自定义索引和缓存 [18]）。**这种技术叫 change data capture（**变更数据捕获** CDC）**，第 11 章会回到它。

**（4）Trigger-based replication（基于触发器的复制）**

到目前为止描述的方法都是**由数据库系统实现、不涉及应用代码**。很多情形下这是我们想要的——但**有些场景需要更多灵活性**：
- 你只想**复制数据的一个子集**；
- 想**从一种数据库复制到另一种数据库**；
- 或需要**冲突解决逻辑**（见 "Handling Write Conflicts" p171）；

这时你可能需要**把复制上移到应用层**。

> [!note] 两种做法
> - 一些工具，如 **Oracle GoldenGate** [19]，可以**通过读取数据库日志**让这些数据变更对应用可用。
> - 另一种做法利用许多关系数据库自带的特性：**triggers 和 stored procedures**。**trigger 让你注册自定义的 application code，使其在发生数据变更（写事务）时自动在数据库系统中执行。** trigger 可以**把这个变更记录到一个单独的表中，外部进程再读取那张表。** 那个外部进程**随后可以施加任何必要的应用逻辑并把数据变更复制到另一个系统。**
>   例子：**Databus for Oracle** [20]、**Bucardo for Postgres** [21]。

> [!warning] 评价
> **基于触发器的复制通常比其他复制方法有更大的开销，也更容易遇到 bug 和各种限制。** 然而，**因为它很灵活，它在某些场景下仍然有用。**

#### 5.2 Problems with Replication Lag（p161）

容忍节点失效只是需要复制的一个原因。正如 Part II 引言所述，另外两个原因是 **scalability**（处理比单机更多的请求）和 **latency**（把数据放在离用户更近的地方）。

基于 leader 的复制要求**所有写都走一个节点，但只读查询可以走任何副本**。所以你可以通过**增加 follower 的数量来提升服务只读请求的容量**。

> [!note] 但这个扩展场景有个前提
> **它实际上只在异步复制下才成立**：如果你试图同步复制到所有 followers，**单节点失效或网络中断都会让整个系统无法写入。而且你加的节点越多，它就越脆弱。**
>
> **然而不幸的是：** 如果一个应用**从一个异步 follower 读**，而那个 follower 落后了，**它可能看到过时的信息**。这导致数据库中出现**明显的风格不一致**：**如果你同时对 leader 和一个 follower 跑同一个查询，你可能得到不同的结果**，因为并不是所有写都已经反映到 follower 上。
>
> **这种不一致只是一个暂时的状态** —— 如果你停止写数据库并等一会儿，followers 最终会追上并与 leader 一致。**因此这种效应被称为 eventual consistency（**最终一致性**）** [22, 23]。

> [!warning] 必考：「eventually」是故意模糊的
> 注 iii：**"eventually" 这个词是故意模糊的：一般而言，一个副本能落后多远是没有限制的。**
> 在正常运作中，**复制延迟（replication lag，即 leader 上一个写反映到 follower 的延迟）可能只有几分之一秒，实践中不易察觉。**
> **然而，如果系统已经接近容量上限，或者网络出了问题，lag 很容易上升到几秒甚至几分钟。**

**三种 Lag-Related 问题（下面是三个保证）**

##### 5.2.1 Reading Your Own Writes（p162）

> [!info] 建议复习原书图表：第 162 页 - 图 5-3
> 一句话概括：用户提交数据后立刻查看 —— 写进了 leader，读却打到还没追上的 follower，于是「我刚提交的数据不见了」；
> 核心结论：**这就是需要 read-after-write consistency 的场景，它由复制延迟造成，而不是由网络或代码 bug 造成。**

- 很多应用让用户**提交一些数据然后查看他们提交的内容**。这可能是用户档案的一部分、讨论串里的一条评论，或其他类型的记录。
- **提交数据时必须发给 leader**（它不能被发给 follower，因为 followers 不接受写），**但当用户查看数据时可以从 follower 读。** 这在数据被频繁查看却偶尔才被写的场景特别合适。
- **用异步复制，图 5-3 展示的问题就出现了：如果用户在写之后很快就查看数据，新数据可能还没有到达副本。对用户来说，看起来就好像他们提交的数据丢失了，所以他们会理所当然地不高兴。**

> [!note] 需求定义：read-after-write consistency
> 在这种场景下我们需要 **read-after-write consistency**（也叫 **read-your-writes consistency** [24]）。这是一个保证：**如果用户重新加载页面，他们总是能看到他们自己提交的任何更新。它对其他用户不作任何承诺**：其他用户的更新可能要到某个更晚的时间才可见。
> **然而，它让用户确信他们自己的输入已被正确保存。**

**怎么在基于 leader 的复制中实现 read-after-write consistency？**

| 技术 | 做法 | 局限 |
|---|---|---|
| **1. 可能被用户修改过的东西，从 leader 读** | **「当读某个可能被用户修改过的东西时，从 leader 读它；否则，从 follower 读。」** 这需要**有某种方式知道「某个东西是否可能已被修改」，而不用真的查询它。** 例：**社交网络上的用户档案信息通常只能由该档案的主人编辑。因此一条简单的规则是：总是从 leader 读用户自己的档案，从 follower 读任何其他用户的档案。** | 最直观；但要求能识别出「用户自己的东西」 |
| **2. 记住最后更新的时间** | 如果应用里**大多数东西都可能被用户编辑**，方法 1 就不太有效（几乎一切都得从 leader 读，抵消了读扩展的收益）。此时可以用别判据：**跟踪最近一次更新的时间，在最后一次更新之后的一分钟内，让所有读都打到 leader。** 你还可以**监控 followers 上的复制延迟，并阻止任何落后 leader 超过一分钟的 follower 服务查询** [23]。 | 需要可靠的时钟（见第 8 章 "Unreliable Clocks"）；跨设备时「最后更新时间」本身难获取 |
| **3. 记住最近一次写的时间戳** | **客户端可以记住它最近一次写的时间戳 —— 然后系统可以确保：为该用户服务任何读的那个副本，至少反映到那个时间戳为止的更新。如果一个副本不够新，要么这次读交由另一个副本处理，要么这次查询等到该副本追上为止。** **这个时间戳可以是一个逻辑时间戳**（某种指示写顺序的东西，例如 log sequence number）**，也可以是实际的系统时钟**（那种情况下时钟同步就变得至关重要；见 "Unreliable Clocks" p287）**。 | **逻辑时间戳优于系统时钟**（后者依赖时钟同步，见第 8 章） |
| **4. 多数据中心情形** | **如果你的副本分布在多个数据中心**（为了地理上靠近用户）**，事情就更复杂：任何需要从 leader 读的请求都必须被路由到包含 leader 的那个数据中心。** | 跨地域 follower 读与 read-after-write 很难两全 |

> [!warning] 易错点：上述四条都在给应用加重量
> 正如本节后面所说：**在应用代码里处理这些问题是复杂的，而且很容易出错。**

##### 5.2.2 Monotonic Reads（p164）

> [!info] 建议复习原书图表：第 164 页 - 图 5-4
> 一句话概括：user 2345 先后发两次查询，第一次打到 lag 少的 follower（看到评论），第二次打到 lag 多的 follower（评论还没到，返回空）；
> 核心结论：**用户观察到「时间倒流」——这比单纯的延迟更让用户困惑，需要一个按用户维度的单调性保证。**

第二个在从异步 followers 读时可能出现的异常：**用户可能会看到数据在时间上出现移动。**
这可以发生在用户**对不同副本发出若干次读**时。例如图 5-4 里，用户 2345 发了两次相同的查询：第一次到一个落后的 followers 少（lag 小）的副本，第二次到一个 lag 大的副本。（如果用户刷新了网页，而每个请求被路由到一个随机的服务器，这种情况就很可能发生。**第一个查询返回了用户 1234 最近添加的评论，但第二个查询没有返回它**，因为 lag 更大的 follower 还没有收到那个写。）
**实际上第二个查询所观察到的数据状态，比第一个查询更早。** 如果第一个查询没有返回任何东西还好（用户不容易混淆），**但如果第一个查询返回了用户 1234 的评论、而第二个查询却没有返回它，用户 1234 可能会困惑于自己明明刚提交的评论去哪了** [25]。

> [!note] 需求定义：monotonic reads
> **Monotonic reads（单调读）** [23] 是一个保证：**这种异常不会发生。**
> 它是**比强一致性弱、比最终一致性强**的保证：**当你读数据时，你可能会看到一个旧值；monotonic reads 只意味着如果一个用户按顺序做若干次读，他们不会看到时间倒流 —— 即他们不会在先前读过较新的数据之后又读到更旧的数据。**

**实现方式**：**确保每个用户总是从同一个副本做读**（不同的用户可以从不同副本读）。**例如，可以基于用户 ID 的 hash 来选择副本，而不是随机选择。**
> [!warning] 边界
> **然而，如果那个副本失效了，用户的查询就需要被重路由到另一个副本。** 在这种情况下，**如果这个 replica 比用户之前读的那个更滞后，就有破坏单调性的风险。**

##### 5.2.3 Consistent Prefix Reads（p165）

第三个由复制延迟引起的反常**违背了因果关系**。想象一下 Terry（Pratchett 小说中的角色）与 Cake 夫人之间的对话：

> [!info] 建议复习原书图表：第 165 页 - 图 5-5
> 一句话概括：Mr. Poons 问「你能看到多久的未来，Cake 夫人？」，Cake 夫人答「通常大约十秒」；但某个通过 followers 旁听的观察者先看到答案、后看到问题；
> 核心结论：**不同分区/副本的 lag 不同，会让观察者看到「答案在问题之前」，即因果顺序被打破。**

- **Mr. Poons**："How far into the future can you see, Mrs. Cake?"
- **Cake 夫人**："Usually about ten seconds, Mr. Poons."
- 这两句话之间有因果关系：Cake 夫人听到了 Poons 先生的问题并回答了它。
- 现在想象第三个人通过 followers 旁听这段对话。**Cake 夫人说的话经过了一个 lag 较小的 follower，但 Cake 夫人所回答的那个问题却经过了一个 lag 更大的 follower。** 于是，对这个观察者来说，**看起来 Cake 夫人在 Poons 先生提问之前就回答了问题。** 这种「答案早于问题」的现象不仅让观察者困惑，而且**违背了因果性**。

> [!note] 需求定义：consistent prefix reads
> 为防止这种异常，我们有另一个保证：**consistent prefix reads（一致前缀读）** [23]。
> **这个保证说的是：如果一串写按某个顺序发生，那么任何读这些写的人都会看到它们以同样的顺序出现。**
> （名字来自它在分区/分片场景中的含义：如果某些分片的复制比其他分片慢，观察者可能会在看到当时的插入之前先看到某次更新。）

> [!warning] 这在分区（分片）数据库中是个特别的问题（第 6 章/第 9 章伏笔）
> - **在许多分布式数据库中，不同的分区独立运作，因此不存在全局的写顺序**：当用户从数据库读时，**他们可能看到数据库的某些部分处于较旧状态，而另一些处于较新状态。**
> - **一种解决方案是：确保任何有因果关系的写都被写到同一个分区。** 但这可能带来显著的效率代价。第 9 章我们会研究可能帮助这件事的模型（"Ordering Guarantees" p339）。

##### 5.2.4 Solutions for Replication Lag（p167）

> [!abstract] 本节的定位
> 在使用一个最终一致的系统时，**值得思考一下：如果复制延迟增长到几分钟甚至几小时，应用会如何表现。**
> - **如果答案是「没问题」，那就太好了。**
> - **然而，如果结果是给用户带来糟糕的体验，那么设计系统以提供更强的保证（例如 read-after-write）就很重要。假装复制是同步的而实际上它是异步的，是日后出问题的一份食谱。**

> [!warning] 作者的立场 —— 一句话（第 7、9 章的根）
> 我们早就讨论过，**有办法让应用提供比底层数据库更强的保证**——例如通过在 leader 上执行某些种类的读。**然而，在应用代码里处理这些问题既复杂又容易出错。**
> **更好的情形是：应用开发者不必担心微妙的复制问题，可以只信任他们的数据库去做「正确的事」。这正是事务（transaction）存在的理由：它们是数据库提供更强的保证、从而让应用可以更简单的一种方式。**
>
> **单节点事务已经存在很长时间了。然而在走向分布式（复制和分区）数据库的过程中，许多系统抛弃了它们，声称事务在性能和可用性上代价太高，并断言在一个可扩展的系统中最终一致性是不可避免的。**
> **这种说法有一定道理，但它过于简单化了，我们将在本书余下部分发展一个更细致入微的观点。我们会在第 7 章和第 9 章回到事务这个话题，并在 Part III 讨论一些替代机制。**

#### 5.3 Multi-Leader Replication（p168）

基于 leader 的复制有一个主要缺点：**只有一个 leader，所有写都必须经过它。如果你由于任何原因无法连到 leader（例如你和 leader 之间的网络中断），你就无法写数据库。**

基于 leader 的复制的一个自然扩展是 **multi-leader（也叫 master–master 或 active/active）复制**：**允许多个节点接受写，并且仍然把那些写复制到所有节点。** 并且，**每个 leader 同时充当其他每个 leader 的 follower。**

##### 5.3.1 Use Cases for Multi-Leader Replication（p168）

> [!tip] 结论先行
> **在同一个数据中心内部使用多主复制很少说得通** —— 因为**收益很少超过它带来的复杂度**。然而，确实有一些场景它是有价值的：

**（a）Multi-datacenter operation（多数据中心操作）**

设想你有一个数据库，其副本分布在若干个不同的数据中心（可能为了能容忍整个数据中心失效，或为了更靠近用户）。

用普通的基于 leader 的复制配置，**leader 必须在某一个数据中心里，所有写都必须走到那一个数据中心。**

在多主配置中，**你可以在每个数据中心都有一个 leader**。图 5-6 展示了这个架构的样子：**在每个数据中心内部，使用常规的 leader–follower 复制；而在数据中心之间，每个数据中心的 leader 把它的数据变更复制到其他数据中心的 leaders。**

> [!info] 建议复习原书图表：第 169 页 - 图 5-6
> 一句话概括：跨三个数据中心的多主复制拓扑；数据中心内部是单主，数据中心之间是 leader-to-leader；
> 核心结论：**多主把「跨地域写」变成了「本地写 + 异步跨地域转发」，性能与容错都变好，代价是必须处理写冲突。**

**跨数据中心部署：单主 vs 多主的对比**

| 维度 | **单主（跨数据中心）** | **多主（每个数据中心一个 leader）** |
|---|---|---|
| **性能（写延迟）** | **每次写都必须跨互联网走到 leader 所在的数据中心。这可能给写增加显著的延迟。** | **每次写都可以在本地数据中心里处理，并异步复制到其他数据中心。因此跨数据中心的网络延迟对用户是不可见的** —— 感知到的性能可能更好 |
| **容忍数据中心失效** | 如果带 leader 的那个数据中心失效，**failover 可以把另一个数据中心里的某个 follower 提升为 leader** | **每个数据中心可以独立于其他数据中心继续运作**，失效的数据中心在恢复在线后由复制追上 |
| **容忍网络问题** | **数据中心之间的链路通常不如数据中心内部的链路可靠。由于写是同步的，对这条链路上的问题很敏感。** | **数据中心之间的复制通常是异步的**，因此**临时的网络中断不会妨碍写被处理** |

> [!warning] 多主的巨大 caveat（必考）
> **有些数据库默认支持多主配置；但这类配置常常是被「后加」到工具上的，往往带有让人惊讶的相互作用（surprising interactions）和配置陷阱**：如**自增主键、triggers、完整性约束可能行为异常**。
> **为此，多主复制常被认为是危险领域，除非万不得已应当避免** [28]。

**（b）Clients with offline operation（需要离线操作的客户端）**

另一种适合多主复制的情形是：**应用需要在网络连接断开后还能继续工作。**

- 例子：**手机、笔记本或其他设备上的日历应用。不管你有没有网络连接，你都需要能在任何时候查看你的会议（会议是由云端以及其他 devices 写入的），并在任何时候录入新的会议。如果你处于离线状态，你所做的任何变更都将在设备下次上线时与服务器和其他设备同步。**
- 在这种配置里，**你录入的每个设备都有一个本地数据库充当 leader（接受写请求），并且在所有设备上的日历副本之间有一个异步的多主复制过程**（把日历上的每次 booking 当作一次写）。**复制延迟可能是几小时甚至几天，取决于你什么时候有网络。**
- **从架构的角度看，这种配置本质上等同于数据中心之间的多主复制，只是极端缩小的尺度：每个设备是一个「数据中心」，它们之间的网络连接极度不可靠。**
- **实践例子：CouchDB 就是为这种操作模式设计的** [29]。

**（c）Collaborative editing（协同编辑）**

实时协同编辑应用**允许多人同时编辑同一个文档**，例如 **Etherpad** [30] 与 **Google Docs** [31]。

> [!note] 为什么要把它放在多主讨论里
> 我们通常不会在这个语境里想到数据库复制，但**它与前面讲的离线编辑用例有很多共同点：**
> - **当一个用户编辑文档时，变更被立刻应用到他们的本地副本**（Web 浏览器或客户端应用中的文档状态），**并被异步复制到服务器和正在编辑同一文档的任何其他用户。**
> - **如果你想保证不会有编辑冲突，应用必须在用户能编辑文档之前获取文档上的锁。如果另一个用户想编辑同一个文档，他们必须先等到第一个用户提交他们的变更。这种协作模式相当于 leader 上带事务的单主复制。**
> - **然而，为了更快的协作，你可能想把变更单元做得很小（例如一次按键），并避免加锁。这种做法允许多个用户同时编辑，但它也带来了多主复制的全部挑战，包括需要冲突解决** [32]。

##### 5.3.2 Handling Write Conflicts（p171）

多主复制**最大的问题（也许是最重要的问题）就是写冲突（write conflicts）**：这意味着**必须做冲突解决（conflict resolution）。**

> [!info] 建议复习原书图表：第 171 页 - 图 5-7
> 一句话概括：两个 leader 并发更新同一条记录——leader 1 把标题从 A 改成 B，leader 2 把标题从 A 改成 C，各自先在本地成功，然后互相转发；
> 核心结论：**如果每个 leader 只是「收到什么就覆盖」，两个 leader 会永久不一致（收敛失败），因此必须引入冲突解决策略。**

- 例子：**一个 wiki 页面被两个人同时编辑。用户 1 把页面标题从 A 改成 B，用户 2 把标题从 A 改成 C。每个用户的变更先成功应用到他们各自的本地 leader。然而当这些变更被异步复制时，检测到一个冲突** [33]。
- **这个问题在单主数据库中不会出现。**
- **原则上，你可以让冲突检测变成同步的** —— 也就是说，**在告诉用户写成功之前，等待它被复制到所有副本。然而这样做，你就会失去多主复制的主要优势：允许每个副本独立地接受写。如果你想要同步的冲突检测，你还不如直接用单主复制。**

**（1）Synchronous versus asynchronous conflict detection**

见上：同步冲突检测会摧毁多主的核心价值。实践中多主几乎总是用异步检测。

**（2）Conflict avoidance（避免冲突）**

> [!note] 最简单的策略
> **避免冲突的最简单策略是：如果应用能确保某个特定记录的所有写都经过同一个 leader，那么冲突就不会发生。**
> **由于多主复制的许多实现在处理冲突上相当糟糕，「避免冲突」是一个经常被推荐的做法** [34]。
>
> **例**：在一个用户可以编辑自己的数据的应用里，**你可以确保来自某个特定用户的请求总是被路由到同一个数据中心，并使用那个数据中心的 leader 做读和写。** 不同用户可能有不同的「home」数据中心（可能依据与用户的地理邻近性来挑选），但**从任何单个用户的角度来说，配置实质上就是单主的。**
>
> **然而，有时你可能需要改变某条记录的指定 leader** —— 也许因为某个数据中心失效了而你需要把流量改道到另一个数据中心，或者因为某个用户移居到了另一个地点而如今更靠近另一个数据中心。**在这种情况下，冲突避免就失效了，你必须处理不同 leader 上并发写的可能性。**

**（3）Converging toward a consistent state（收敛到一个一致的状态）**

**在单主数据库里，第二个写要么阻塞并等待第一个写完成，要么中止第二个写事务，迫使用户重试写。**
**然而在多主配置里，两个写都成功，并且冲突只在稍后某个时间点异步地被检测到。那时再要求用户解决冲突就已经太晚了。**

| 策略 | 做法 | 评价 |
|---|---|---|
| **1. Last write wins（LWW）** | **给每个写一个唯一的 ID（例如一个时间戳、一个长随机数、一个 UUID，或 key 和 value 的一个 hash），挑有最大 ID 的写作为赢家，扔掉其他写。如果使用时间戳，这种技术叫 last write wins。** | **这是流行的方法，但很容易导致数据丢失** |
| **2. Replica ID** | **给每个副本一个唯一的 ID，让源自更高编号副本的写总是优先于源自更低编号副本的写。** | 这也意味着数据丢失 |
| **3. Merge values** | **把这些值以某种方式合并起来** —— 例如按字母顺序排序然后拼接（在图 5-7 中，合并后的标题可能变成类似 "B/C" 的东西） | 需要应用层策略 |
| **4. Record everything explicitly** | **用一个能保留所有信息的显式数据结构来记录冲突，并编写在某个更晚的时间解决冲突的应用代码**（可能通过提示用户） | **最完整：不丢数据** |

**（4）Custom conflict resolution logic（自定义冲突解决逻辑）**

> [!note] 触发时机：**on write** 与 **on read**
> **让应用层处理业务逻辑是最合适的解决之道。大多数多主复制工具让你用应用代码编写冲突解决逻辑。该代码可以在写时或读时被执行：**
>
> | 时机 | 做法 | 限制 |
> |---|---|---|
> | **On write** | **只要数据库系统检测到复制变更日志中存在冲突，它就调用冲突处理器。例如 Bucardo 允许你为此写一小段 Perl。** | **这个处理器通常在后台进程中运行，并且必须快速执行。它不能去问用户**。因为有可能 cons. |
> | **On read** | **当检测到冲突时，所有冲突的写都被存下来。下一次数据被读时，这些数据的多个版本被返回给应用。应用可以提示用户或自动解决冲突，并把结果写回数据库。CouchDB 就是这样工作的。** | 需要应用层做合并；可能产生 siblings |
>
> 注 v：**Bucardo 的做法** —— 见 [35]。

**（5）Automatic Conflict Resolution（自动冲突解决）**

> [!note] 粒度的关键提醒
> **注意：冲突解决通常适用于单个行或文档的层面，而不是整个事务的层面** [36]。因此，**如果你有一个原子地执行若干次不同写的事务（见第 7 章），在冲突解决的目的上，每次写仍然是被单独考虑的。**

术语先行：

| 技术 | 说明 |
|---|---|
| **Conflict-free replicated datatypes（CRDTs）** | **为 set、map、ordered list、counter 等设计的一族数据结构，它们可以被多个用户并发编辑，并以合理的方式自动解决冲突。Riak 2.0 之后支持 CRDTs** [38, 39, 55] |
| **Mergeable persistent data structures** [41] | **显式跟踪历史，类似 Git 这样的版本控制系统，并使用三路合并（three-way merge）功能** |
| **Operational transformation（操作变换）** [42] | **特别为有序的项目列表（例如文本文档中的字符列表）而设计的算法，它是 Etherpad [30] 和 Google Docs [31] 等协同编辑应用背后的基础** |

> [!tip] 适用场景与评价
> **值得注意的是，这些想法已经存在了一段时间：虽然算法已经出来了，但其中的大多数还没有被实现到主流系统中（协同编辑除外）。**
> **尽管如此，这些技术并不难，它们只是被构建数据系统的人忽视了。**
> **如果冲突解决能被自动化而不是手工做，多主数据系统会好用得多。**

##### 5.3.3 Multi-Leader Replication Topologies（p175）

**复制拓扑（replication topology）** 描述**写从一个节点传播到另一个节点的通信路径。**

如果你只有 **两个 leader**，**实际上只有一种合理的拓扑：leader 1 必须把它的所有写发给 leader 2，反之亦然。** 有了**多于两个 leader，就可能有各种不同的拓扑**，图 5-8 给出了一些例子。

> [!info] 建议复习原书图表：第 176 页 - 图 5-8
> 一句话概括：(a) circular/ring、(b) star、(c) all-to-all 三种复制拓扑；
> 核心结论：**拓扑决定「一次变更要经过几跳才能到达所有副本」，直接影响单点故障风险、传播延迟，以及因果顺序能否被保留。**

| 拓扑 | 说明 | 代表 |
|---|---|---|
| **(a) Circular / ring topology** | **每个节点接收来自前一个节点的写，并把这些写（加上它自己的写）转发给下一个节点** | **MySQL 的默认拓扑** [34] |
| **(b) Star topology** | **一个指定的根节点把写转发给所有其他节点。星型拓扑可以被推广为一棵树** | **Galera / Oracle GoldenGate 等可能使用** |
| **(c) All-to-all topology** | **每个 leader 把它的每个写发给其他每个 leader** | 最常用的健壮选项 |

**问题 1：circular 与 star 的单点故障**

- 在 circular 和 star 拓扑中，**一个写可能需要经过若干个节点才能到达所有副本。** 因此，**节点需要转发它们从其他节点收到的数据变更。**
- 为了防止无限复制循环（infinite replication loops），**每个节点都被赋予一个唯一的标识符，并且在复制日志中，每个写都被标记上它已经经过的所有节点的标识符** [43]。**当一个节点收到一个带有它自己标识符的数据变更时，那个数据变更被忽略**，因为这个节点知道它已经被处理过了。

> [!warning] 关键结论：circular / star 的单点故障
> **circular 和 star 拓扑的一个问题是：如果仅仅一个节点失效，它可能中断其他节点之间复制消息的流动，使它们无法通信，直到那个节点被修好。**
> **这个拓扑固然可以被重新配置以绕过那个失效节点，但在大多数部署中，这样的重新配置必须手工完成。**
> **因而 all-to-all 拓扑的容错性更好，因为消息可以沿着不同的路径传播，避免了单点故障。**

**问题 2：all-to-all 与 consistent prefix reads（因果顺序）—— 必考**

- **All-to-all 也有自己更复杂的一面。** 就这一点来说：**有些网络链路可能比其他链路更快**（例如由于网络拥塞），**结果是一些复制消息可能「超车」了其他消息。**

> [!info] 建议复习原书图表：第 177 页 - 图 5-9
> 一句话概括：client A 在 leader 1 上 insert 一行，client B 在 leader 3 上 update 那一行；leader 2 先收到 update（而它眼中的这个 update 是在更新一行尚未存在的记录），后才收到 insert；
> 核心结论：**这是一个因果性问题描述：update 依赖于先前的 insert。我们需要确保在应用到每个节点时，那些存在依赖关系的操作按正确的顺序被处理——单纯给每个写打时间戳是不够的。**

- **在图 5-9 中：client A 向 leader 1 上的一个表插入一行，client B 在 leader 3 上更新那一行。Leader 2 可能以不同的顺序接收到这两个写**：它可能**先收到那个更新**（从它的角度看，这是在更新表中并不存在的一行），而**很久以后才收到相应的插入**（本应先于更新的那个插入）。
- **这是一个因果关系问题，类似于我们在 "Consistent Prefix Reads" p165 看到的：那个更新依赖于先前的插入。所以我们需要确保所有节点先处理那个插入，然后再处理那个更新。**
- **简单地给每个写附加一个时间戳是不够的**，因为**不能相信时钟足够同步，从而能在 leader 2 上正确地排序这些事件**（见第 8 章）。
- **为了正确地排序这些事件，可以使用一种叫 version vectors（版本向量）的技术**，我们稍后在本章讨论（见 "Detecting Concurrent Writes" p184）。
- **然而，在许多多主复制系统中，冲突检测技术实现得很糟糕。** 例如：**在写作的时候，PostgreSQL BDR 并不提供写的因果排序** [27]，而 **Tungsten Replicator for MySQL 甚至不尝试检测冲突** [34]。

> [!tip] 本书立场
> **如果你正在使用一个带多主复制的系统，值得意识到这些问题，仔细阅读文档，并彻底地测试你的数据库，以确保它真的提供了你相信它具有的那些保证。**

#### 5.4 Leaderless Replication（p177）

> [!abstract] 本节视角的根本转变
> 我们在本章到目前为止讨论的那些复制方法 —— **单主复制和多主复制** —— 都基于这样一个想法：**一个客户端把一个写请求发给某一个节点（leader），而数据库系统负责把这个写复制到其他副本。一个 leader 决定写应该以什么顺序被处理，而 followers 以同样的顺序应用 leader 的写。**
> **Leaderless replication 摈弃了这个想法**，允许**任何副本直接接受来自客户端的写。**

**历史（注 vi 一并给出）**
- **最早的一些复制数据系统是无主的** [1, 44]，**但这个想法在关系数据库主导的时代基本上被遗忘了。**
- **在 Amazon 把它用于内部的 Dynamo 系统之后，它重新成为一种时髦的数据库架构** [37]。
- 注 vi：**Dynamo 不对 Amazon 以外的用户提供。令人困惑的是，AWS 提供一个叫 DynamoDB 的托管数据库产品，它使用的是完全不同的架构：它基于单主复制。**
- **Riak、Cassandra 和 Voldemort 是受 Dynamo 启发的、带有无主复制模型的开源数据存储**，所以这类数据库也被称为 **Dynamo-style**。

**两种实现形态**
- **在某些无主实现中，客户端直接把它的写发给若干副本。**
- **在另一些实现中，一个 coordinator 节点代表客户端来做这件事。** 然而，**与一个 leader 数据库不同，那个 coordinator 并不强制某个特定的写顺序。**
- 正如我们将看到的，**这个设计上的差异对数据库被使用的方式有着深远的影响。**

> [!info] 建议复习原书图表：第 178 页 - 图 5-10
> 一句话概括：leaderless 复制中，client 的写/读并行发给三个副本，其中一个副本因重启错过了写；client 通过版本号识别出陈旧值并写回较新值；
> 核心结论：**没有统一的 leader 就没有统一的写顺序，因此冲突检测必须落到「版本号 / 版本向量」以及应用层合并上。**

##### 5.4.1 Writing to the Database When a Node Is Down（p177）

设想你有一个**三副本**数据库，其中一个副本当前不可用 —— 也许它正在**重启以安装系统更新**。

在**基于 leader 的配置**里，如果你想继续处理写，你可能需要**执行一次 failover**（见 "Handling Node Outages" p156）。

> [!note] 然而在无主配置里，不存在 failover
> 图 5-10 展示了会发生什么：**客户端（用户 1234）并行地把写发给所有三个副本，两个可用副本接受了这个写，但不可用的那个副本错过了它。假设三个副本中有两个确认了这个写 —— 也就是说，用户 1234 已经收到了两个 ok 的响应，我们就认为这个写是成功的。客户端干脆忽略了其中一个副本错过了这个写这一事实。**

现在设想那个不可用的节点**恢复上线**，并且客户端**开始从它读数据**。在它宕机期间发生的任何写**都不在它身上**。因此，**如果你从那个节点读，你会得到陈旧（stale）的值作为响应。**

为了解决这个问题，**当一个客户端从数据库读时，它不只是把请求发给一个副本：读请求也被并行地发给若干节点。** 客户端可能从不同的节点得到不同的响应——即**一个节点上的最新值，和另一个节点上的陈旧值**。版本号被用来决定哪个值更新（见 "Detecting Concurrent Writes" p184）。

**修复陈旧副本的两种机制**

| 机制 | 说明 | 适用场景 |
|---|---|---|
| **Read repair（读修复）** | **当一个客户端并行地向若干节点发出读请求时，它可以检测任何陈旧的响应。例如在图 5-10 中，用户 2345 从 replica 3 得到了 version 6 的值，从 replica 1 和 2 得到了 version 7 的值。客户端发现 replica 3 有一个陈旧的值，于是把较新的值写回到那个副本。** | **对频繁被读的值有效** |
| **Anti-entropy process（反熵过程）** | **另外，某些数据存储有一个后台进程，它持续寻找副本之间的数据差异，并把任何缺失的数据从一个副本拷到另一个。与基于 leader 的复制中的复制日志不同，这个反熵过程并不以任何特定顺序复制写，并且在数据被复制之前可能有显著的延迟。** | **兜底：解决那些很少被读、因而从不会被 read repair 修正的值** |

> [!warning] 并非所有系统两者都实现
> **并不是所有系统都实现了这两者；例如 Voldemort 目前没有反熵过程。**
> **注意：如果没有反熵过程，某些副本可能缺少那些很少被读的值，因而 durability 会降低 —— 因为读修复只在一个值被应用读取时才会被执行。**

**Quorums for reading and writing（读写的法定人数）—— 必考公式**

在图 5-10 的例子里，我们**把这个写视为成功，尽管它只在三个副本中的两个上被处理过。** **如果三个副本中只有一个接受了这个写会怎样？我们能把这个推到多远？**

- 如果我们知道**每个成功的写都保证存在于至少三个副本中的两个上**，那就意味着**最多只有一个副本可能是陈旧的。**
- 因此，**如果我们至少从两个副本读，我们就能确信这两个中至少有一个是最新的。** 如果第三个副本宕机或响应缓慢，**读仍然能继续返回一个最新的值。**

> [!note] 一般化：核心公式
> **更一般地，如果有 $n$ 个副本，每个写必须被 $w$ 个节点确认才被视为成功，并且我们必须为每次读查询至少 $r$ 个节点。**（在我们的例子里 $n = 3,\ w = 2,\ r = 2$。）
> **只要 $w + r > n$，我们期望在读取时得到一个最新的值，因为我们读取的 $r$ 个节点中至少有一个必定是最新的。**
> **遵循这些 $r$ 和 $w$ 值的读写被称为 quorum reads and writes（法定人数读写）** [44]。注 vii：**「法定人数」指的是最小的投票数**。你可以把 $r$ 和 $w$ 想成**一个读或写要有效所需的最少投票数**。
>
> **小结成一行公式：**
> $$n \text{ 个副本};\quad w = \text{写需确认的节点数};\quad r = \text{读必须查询的节点数};\quad \boxed{w + r > n}$$

**参数选择的常见做法**

| 情形 | 推荐配置 | 理由 |
|---|---|---|
| 通用 | **$n$ 取奇数（通常 3 或 5），$w = r = \lceil (n+1)/2 \rceil$** | 兼顾容错与性能 |
| **写少读多** | **$w = n,\ r = 1$** | **这让读更快，但缺点是一个节点失效就会导致所有数据库写失败** |
| 一般情形 | 可以在这个范围内随意调整 | 见下 |

- **集群中可能有超过 $n$ 个节点，但任何给定的值只被存储在 $n$ 个节点上。这允许数据集被分区，支持大于你能在单节点上容纳的数据集。** 我们会在第 6 章回到分区。

**quorum 条件 $w + r > n$ 允许系统容忍不可用的节点**：

| 条件 | 含义 |
|---|---|
| **$w < n$** | 如果一个节点不可用，我们仍然可以处理写 |
| **$r < n$** | 如果一个节点不可用，我们仍然可以处理读 |
| **$n = 3,\ w = 2,\ r = 2$** | 可以容忍 **1 个**不可用节点 |
| **$n = 5,\ w = 3,\ r = 3$** | 可以容忍 **2 个**不可用节点（图 5-11 展示这个情形） |

> [!warning] 关键补充：参数决定的是「等几个」，不是「发几个」
> **通常地，读和写总是并行地发给所有 $n$ 个副本。参数 $w$ 和 $r$ 决定我们等待多少个节点** —— 也就是说，**在我们认为这个读或写成功之前，$n$ 个节点中有多少个需要报告成功。**

**如果可用的 $w$ 或 $r$ 个节点不足，写或读会返回一个错误。** 一个节点可能出于多种理由不可用：因为节点 down 了（崩溃、断电）、因为执行操作时出错（磁盘满了没法写）、因为客户端与节点之间的网络中断，或者其他各种原因。**我们只关心这个节点是否返回了一个成功的响应，不需要区分不同种类的故障。**

> [!info] 建议复习原书图表：第 179 页 - 图 5-11
> 一句话概括：当 $w + r > n$ 时，你读的 $r$ 个副本中至少有一个必然见过最近一次成功的写；
> 核心结论：**quorum 的本质不是「多数派」，而是「写集合与读集合必须有交集」。**

##### 5.4.2 Limitations of Quorum Consistency（p181）

> [!warning] 核心结论：$w+r>n$ **不是**绝对保证
> **如果你有 $n$ 个副本，并且你选择 $w$ 和 $r$ 使得 $w + r > n$，你一般可以期望每次读都会返回某个 key 最近写入的那个值。** 之所以如此，是因为**你写过的节点集合与你读过的节点集合必然重叠。**
> **通常 $r$ 和 $w$ 被选为节点的一个多数（超过 $n/2$），因为这确保了 $w + r > n$，同时仍然容忍最多 $n/2$ 个节点失效。但 quorum 并不必然是多数 —— 重要的是读操作使用的节点集合与写操作使用的节点集合至少在一个节点上重叠。其他 quorum 分配也是可能的，这允许分布式算法设计上的一些灵活性** [45]。

**你也可以把 $w$ 和 $r$ 设成更小的数，使 $w + r \le n$（即不满足 quorum 条件）**：
- 在这种情况下，**读和写仍然会被发给 $n$ 个节点，但操作成功所需要的成功响应数更少。**
- **用更小的 $w$ 和 $r$，你更可能读到陈旧的值**，因为你的读更可能没有包含那个带最新值的节点。
- **好处是：这种配置允许更低的延迟和更高的可用性**：如果发生网络中断且许多副本变得不可达，**有更高的概率你可以继续处理读和写**。只有**在可达副本的数量降到低于 $w$ 或 $r$ 之后，数据库才分别对写或读不可用。**

> [!warning] but 但即使在 $w + r > n$ 的情况下，仍有可能出现返回陈旧值的边界情形（必考 6 条）
> 这些取决于具体实现，但可能的场景包括：
>
> 1. **如果使用 sloppy quorum**（见 "Sloppy Quorums and Hinted Handoff" p183），**那 $w$ 次写可能最终落在不同的节点上，而不是 $r$ 次读的那些节点，因此 $r$ 个节点与 $w$ 个节点之间不再有有保证的重叠** [46]。
> 2. **如果两个写并发发生，不清楚哪个先发生。** 这种情况下，**唯一安全的解决方案是合并并发写**（见 "Handling Write Conflicts" p171）。**如果基于时间戳挑出一个赢家（last write wins），写可能由于时钟偏移而丢失** [35]。我们在 "Detecting Concurrent Writes" p184 回到这个话题。
> 3. **如果一个写与一个读并发发生**，这个写可能只反映在部分副本上。这种情况下，**这个读返回旧值还是新值是不确定的。**
> 4. **如果一个写在某些副本上成功但在其他副本上失败**（例如因为某些节点上的磁盘满了），并且**总体上成功的副本少于 $w$ 个，它在成功的那些副本上不会被回滚。** 这意味着**如果一个写被报告为失败，后续的读可能返回也可能不返回那个写的值** [47]。
> 5. **如果一个携带新值的节点失效，并且它的数据是从一个携带旧值的副本恢复而来的，那么存储新值的副本数量可能降到低于 $w$，打破 quorum 条件。**
> 6. **即使一切正常工作，也存在一些你可能在时序上不走运的边界情形**，我们将在 "Linearizability and quorums" p334 看到。
>
> **因此，尽管 quorum 看起来保证一次读会返回最近写入的值，实践中并不那么简单。**
> **Dynamo-style 数据库通常针对能容忍最终一致性的用例做了优化。参数 $w$ 和 $r$ 让你能调整读到陈旧值的概率，但明智的做法是不要把它们当作绝对的保证。**

> [!warning] 特别提醒：你会失去第 5.2 节的三个保证
> **尤其是，你通常得不到我们在 "Problems with Replication Lag" p161 中讨论的那些保证（读己之写、单调读、一致前缀读），所以前面提到的那些异常会在应用中出现。**
> **更强的保证通常需要事务或共识。我们会在第 7 章和第 9 章回到这些话题。**

**Monitoring staleness（监控陈旧度）—— 运维视角**

从运维的角度，**监控你的数据库是否返回最新结果是很重要的。** 即使你的应用可以容忍陈旧读，**你也需要知道你的复制的健康状况。如果它显著落后，它应该提醒你**，以便你能调查原因（例如网络中的问题或一个过载的节点）。

| 复制类型 | 如何度量 | 难点 |
|---|---|---|
| **基于 leader 的复制** | 数据库**通常会暴露复制延迟的指标**，你可以把它们喂给监控系统。**这是可行的，因为写是按同样的顺序应用到 leader 和 followers 的，并且每个节点在复制日志中都有一个位置（它本地已应用的写数量）。用 follower 的当前位置减去 leader 的当前位置，你就可以度量复制延迟的量。** | 简单直接 |
| **无主复制** | **没有固定的写被应用的顺序**，这使监控更加困难。而且，**如果数据库只使用读修复（没有反熵），一个值可能有多陈旧是没有限制的** —— 如果一个值只是很少被读，**由一个陈旧副本返回的值可能非常古老。** | 困难得多 |

> [!note] 作者的呼吁
> 已经有一些关于**度量带无主复制的数据库中的副本陈旧度，并根据参数 $n, w, r$ 预测陈旧读的预期百分比**的研究 [48]。
> **遗憾的是这还不是常见的做法，但把陈旧度度量纳入数据库的标准指标集会很好。**
> **最终一致性是一个故意含糊的保证，但为了可运维性，能够量化「最终」是很重要的。**

##### 5.4.3 Sloppy Quorums and Hinted Handoff（p183）

> [!tip] 起点：为什么 Dynamo 风格有吸引力
> **配置得当的 quorum 可以让 Dynamo 风格的数据库容忍个别节点的失效，而不需要 failover。** 它们也**能容忍个别节点变慢**，因为**请求不必等待所有 $n$ 个节点响应 —— 它们可以在 $w$ 或 $r$ 个节点响应后就返回。**
> **这些特性使得带无主复制的数据库对需要高可用性和低延迟、并且能够容忍偶尔的陈旧读的用例很有吸引力。**

**然而 quorum（就目前所描述的）并不像它们本可以的那样容错**

**一次网络中断很容易把一个客户端与大量数据库节点切断。** 尽管那些节点是活的，**并且其他客户端可能能够连到它们**，**对于一个与数据库节点被切断的客户端来说，它们可能跟死了一样。** 在这种情况下，**很可能剩下少于 $w$ 或 $r$ 个可达节点，于是客户端不再能够达到一个 quorum。**

在一个大集群中（节点数显著多于 $n$），很可能**客户端在网络中断期间仍能连到某些数据库节点，只是连不到它需要为某个特定值凑齐 quorum 的那些节点。** 在这种情况下，数据库设计者面临一个权衡：

- **做法 A**：对我们无法达到 $w$ 或 $r$ 个节点的所有请求**返回错误**？
- **做法 B**：**还是照收写，并把它写到一些可达的、但并不属于该值通常所在的 $n$ 个节点的节点上？**

> [!note] Sloppy quorum 与 Hinted handoff 的定义
> **做法 B 被称为 sloppy quorum（松散法定人数）** [37]：**读写仍然需要 $w$ 和 $r$ 个成功的响应，但那些响应可能包含不在某个值的指定 $n$ 个「home」节点之中的节点。**
> **打个比方：如果你把自己锁在了门外，你可能会去敲邻居的门并问能否暂时睡在他们的沙发上。**
>
> **一旦网络中断被修复，任何由一个节点代表另一个节点暂时接受的写都被送到合适的「home」节点。这叫 hinted handoff（提示移交）。**
> **打个比方：一旦你重新找到你家的钥匙，你的邻居会礼貌地请你从他们的沙发上起来并回家去。**

> [!warning] sloppy quorum 的三个关键结论
> 1. **sloppy quorum 对提高写可用性特别有用：只要有任意 $w$ 个节点可用，数据库就能接受写。**
> 2. **然而，这意味着即使 $w + r > n$，你也不能确定读到某个 key 的最新值，因为最新值可能已经被临时写到了 $n$ 之外的某些节点上** [47]。
> 3. **因此，sloppy quorum 其实根本不是传统意义上的 quorum。它只是一个持久性的保证，即数据被存储在某处的 $w$ 个节点上。在 hinted handoff 完成之前，没有任何保证说一次对 $r$ 个节点的读会看到它。**

**默认开关**：**Sloppy quorum 在所有常见的 Dynamo 实现中都是可选的。在 Riak 中它们默认启用，而在 Cassandra 和 Voldemort 中它们默认禁用** [46, 49, 50]。

**Multi-datacenter operation（多数据中心操作）**

我们之前讨论了跨数据中心复制作为多主复制的一个用例（见 "Multi-Leader Replication" p168）。**无主复制也适合多数据中心操作，因为它被设计来容忍冲突的并发写、网络中断和延迟尖峰。**

| 实现 | 做法 |
|---|---|
| **Cassandra 和 Voldemort** | **在常规的无主模型内实现多数据中心支持：副本的数量 $n$ 包括所有数据中心里的节点，并且在配置中你可以指定你希望 $n$ 个副本中有多少个位于每个数据中心。来自客户端的每次写被发给所有副本，无论数据中心；但客户端通常只等待来自它本地数据中心内的一个 quorum 的确认**，这样它就不受跨数据中心链路上的延迟和中断影响。**到其他数据中心的较高延迟写通常被配置为异步进行**，尽管配置上有一定的灵活性 [50, 51]。 |
| **Riak** | **把所有客户端与数据库节点之间的通信保持在单个数据中心本地，因此 $n$ 描述的是一个数据中心内的副本数量。数据库集群之间的跨数据中心复制在后台异步发生**，风格类似于多主复制 [52]。 |

##### 5.4.4 Detecting Concurrent Writes（p184）

> [!note] 为什么无主也有冲突
> **Dynamo 风格的数据库允许多个客户端并发写同一个 key，这意味着即使使用了严格的 quorum，冲突也会发生。** 这种情况与多主复制类似（见 "Handling Write Conflicts" p171），**尽管在 Dynamo 风格的数据库中，冲突也可能在读修复或 hinted handoff 期间出现。**

**问题的根源**：**由于可变的网络延迟和部分失效，事件可能以不同的顺序到达不同的节点。**

> [!info] 建议复习原书图表：第 184 页 - 图 5-12
> 一句话概括：两个客户端 A、B 并发写 key X，node 1 只收到 A（因瞬时中断没收到 B），node 2 先 A 后 B，node 3 先 B 后 A；
> 核心结论：**如果每个节点只是「收到就覆盖」，节点会永久不一致（node 2 认为最终值是 B，其他节点认为是 A），因此必须有收敛机制。**

- 例如图 5-12 展示了两个客户端 A 和 B，**同时向一个三节点数据存储中的同一个 key X 写**：
  - **Node 1 收到来自 A 的写，但由于一次瞬时中断，从未收到来自 B 的写。**
  - **Node 2 先收到来自 A 的写，然后是来自 B 的写。**
  - **Node 3 先收到来自 B 的写，然后是来自 A 的写。**
- **如果每个节点只是在它收到来自客户端的写请求时覆写某个 key 的值，这些节点就会变得永久不一致**，正如**图 5-12 中最后那个 get 请求所展示的：node 2 认为 X 的最终值是 B，而其他节点认为这个值是 A。**
- **为了达到最终一致，这些副本应当收敛到相同的值。它们怎么做？** 人们可能希望复制的数据库能自动处理这件事，**但遗憾的是大多数实现相当糟糕：如果你想避免丢失数据，你 —— 应用开发者 —— 需要大量了解你的数据库冲突处理的内部细节。**
- 我们在 "Handling Write Conflicts" p171 简要触及了一些冲突解决技术。在本章收尾之前，让我们更详细地探索这个问题。

**（1）Last write wins（丢弃并发写）**

达到最终收敛的一种做法是：**声明每个副本只需存储最「recent」的值，并允许「older」的值被覆写和丢弃。** 那么，**只要我们有某种方式明确判定哪个写更「recent」，并且每个写最终都被复制到每个副本，这些副本最终会收敛到相同的值。**

> [!warning] 必考：「recent」上的引号是作者故意的
> 正如那些引号所暗示的，这个想法实际上相当有误导性。
> **在图 5-12 的例子里，没有任何一个客户端在向数据库节点发送它的写请求时知道另一个客户端的存在，所以哪个先发生并不清楚。事实上，说任何一个先发生并没有真正的意义：我们说这两个写是并发的，因此它们的顺序是未定义的。**
>
> **即使这些写没有一个自然的顺序，我们也可以强制给它们一个任意的顺序。** 例如，**我们可以给每个写附加一个时间戳，挑选最大的时间戳作为最「recent」的，并丢弃任何有更早时间戳的写。**
> **这种冲突解决算法叫 last write wins (LWW)，它是 Cassandra 唯一支持的冲突解决方法** [53]，**也是 Riak 中的一个可选特性** [35]。

| LWW 的评价 | 具体说明 |
|---|---|
| **收益** | **LWW 达到了最终收敛的目标** |
| **代价 1：牺牲 durability** | **如果对同一个 key 有若干个并发写，即使它们都被向客户端报告为成功（因为它们被写到了 $w$ 个副本），只有其中一个写会存活下来，其他写会被静默丢弃。** |
| **代价 2：甚至会丢弃非并发的写** | **LWW 甚至可能丢弃并不并发的写**，我们将在 "Timestamps for ordering events" p291 讨论。 |
| **可接受场景** | **有些情况下（例如缓存），丢失写也许是可以接受的。** |
| **不可接受场景** | **如果丢失数据是不可接受的，LWW 是冲突解决的一个糟糕选择。** |
| **唯一安全的使用方式** | **使用一个带 LWW 的数据库的唯一安全方式是：确保一个 key 只被写一次，之后被当作不可变的，从而避免对同一个 key 的任何并发更新。** 例如，**使用 Cassandra 的一种推荐方式是：用一个 UUID 作为 key，从而给每次写操作一个唯一的 key** [53]。 |

**（2）The "happens-before" relationship and concurrency（「happens-before」关系与并发）**

**我们如何决定两个操作是否是并发的？** 为了建立直觉，看一些例子：

- **在图 5-9 中，这两个写不是并发的**：A 的插入发生在 B 的递增之前，**因为被 B 递增的那个值是由 A 插入的。** 换句话说，**B 的操作建立在 A 的操作之上，所以 B 的操作必定发生得更晚。我们也说 B 因果依赖于 A。**
- **另一方面，图 5-12 中的那两个写是并发的**：**当每个客户端开始它的操作时，它不知道另一个客户端也在对同一个 key 执行操作。因此，这些操作之间不存在因果依赖。**

> [!note] 精确定义（必考）
> **如果 B 知道 A，或者依赖于 A，或者以某种方式建立在 A 之上，我们就说操作 A happens before 另一个操作 B。**
> **一个操作是否 happens before 另一个操作，是定义并发是什么意思的关键。**
> **事实上，我们可以简单地说：如果两个操作中没有任何一个 happens before 另一个（即双方都不知道对方），那么这两个操作就是并发的** [54]。
>
> **因此，只要你有两个操作 A 和 B，就只有三种可能：要么 A 发生在 B 之前，要么 B 发生在 A 之前，要么 A 和 B 是并发的。**
> **我们需要的是一个算法，它能告诉我们两个操作是否并发。如果一个操作发生在另一个之前，较晚的那个操作应当覆写较早的那个操作；但如果这些操作是并发的，我们就有一个需要被解决的冲突。**

**Concurrency, Time, and Relativity（并发、时间与相对论）**

> [!warning] 关键澄清：**并发 ≠ 「同时」**
> 看起来两个操作应当被称为并发的，如果它们「在同一时刻」发生——但事实上，**它们是否在字面上时间上重叠并不重要。**
> **由于分布式系统中时钟的问题，判断两件事是否恰好在同一时刻发生实际上相当困难** —— 这是我们在第 8 章会更详细讨论的一个话题。
>
> **为了定义并发，精确的时间并不重要：我们简单地把两个操作称为并发的，如果它们都意识不到对方的存在，无论它们发生的物理时间是什么。**
>
> **人们有时把这个原则与物理学中的狭义相对论联系起来** [54]，狭义相对论引入了这样一个思想：**信息不能以比光速更快的速度传播。因此，如果两个事件发生的位置相隔一定距离，而事件之间的时间短于光越过它们之间距离所需的时间，它们就根本不可能互相影响。**
>
> **在计算机系统中，即使光速在原则上本应允许一个操作影响另一个操作，两个操作仍可能是并发的。** 例如，**如果当时网络很慢或者被中断了，两个操作可以在相隔一段时间后发生却仍然是并发的，因为网络问题阻止了一个操作能够知道另一个操作。**

**（3）Capturing the happens-before relationship（捕获 happens-before 关系）**

我们来看一个算法，它判断两个操作是并发的，还是一个发生在另一个之前。
**为了保持事情简单，让我们从一个只有一份副本的数据库开始。** 一旦我们弄清了如何在单份副本上做这件事，我们就可以把这个方法推广到带多份副本的无主数据库。

图 5-13 展示了**两个客户端并发地向同一个购物车添加商品**：（**如果那个例子让你觉得太傻，就想象是两个空中交通管制员并发地把飞机加入他们正在跟踪的扇区。**）
**最初购物车是空的。在这两个客户端之间，它们对数据库做了五次写：**

1. **Client 1 把 milk 加入购物车。这是对那个 key 的第一次写，所以服务器成功地把它存下来并给它分配 version 1。服务器还把这个值连同版本号一起回显给客户端。**
2. **Client 2 把 eggs 加入购物车，它并不知道 client 1 并发地加了 milk**（client 2 以为它的 eggs 是购物车里唯一的商品）。**服务器给这次写分配 version 2，并且把 eggs 和 milk 存成两个独立的值。然后它把这两个值连同版本号 2 一起返回给客户端。**
3. **Client 1 不知道 client 2 的写，想把 flour 加入购物车，所以它认为购物车当前的内容应该是 `[milk, flour]`。它把这个值连同服务器之前给它的版本号 1 一起发给服务器。服务器可以从版本号判断出：`[milk, flour]` 的写取代了先前 `[milk]` 的值，但它与 `[eggs]` 是并发的。因此，服务器给 `[milk, flour]` 分配 version 3，覆写 version 1 的值 `[milk]`，但保留 version 2 的值 `[eggs]`，并把剩下的两个值都返回给客户端。**
4. **同时，client 2 想把 ham 加入购物车，它并不知道 client 1 刚刚加了 flour。Client 2 在上一次响应中从服务器收到了 `[milk]` 和 `[eggs]` 这两个值，所以客户端现在把那些值合并起来并加上 ham，形成新值 `[eggs, milk, ham]`。它把那个值连同先前的版本号 2 一起发给服务器。服务器检测到 version 2 覆写了 `[eggs]`，但与 `[milk, flour]` 并发，所以剩下两个值是：带 version 3 的 `[milk, flour]` 和带 version 4 的 `[eggs, milk, ham]`。**
5. **最后，client 1 想加 bacon。它在 version 3 时从服务器收到了 `[milk, flour]` 和 `[eggs]`，所以它把那些值合并起来、加上 bacon，并把最终值 `[milk, flour, eggs, bacon]` 连同版本号 3 一起发给服务器。这覆写了 `[milk, flour]`**（注意 `[eggs]` 在上一步中已经被覆写了）**，但它与 `[eggs, milk, ham]` 并发，所以服务器保留了那两个并发值。**

> [!info] 建议复习原书图表：第 188 页 - 图 5-13 / 第 189 页 - 图 5-14
> 图 5-13 是两个客户端并发编辑购物车的完整消息序列（含服务器侧保留/覆写的判断）；图 5-14 是这些操作之间的因果依赖图，箭头指示哪个操作 happens before 哪个。
> 核心结论：**客户端从来不完全跟上服务器上的数据，但旧版本的值最终会被覆写，并且没有写会丢失；关键是——服务器只看版本号就能判断并发，完全不需要解释值本身。**

> [!note] 注意这段话（原书原句的核心意思）
> **在这个例子里，客户端从来不完全跟上服务器上的数据，因为总有另一个操作在并发地发生。但是旧版本的值确实最终会被覆写，而且没有写会丢失。**
> **注意：服务器可以通过查看版本号来判断两个操作是否是并发的 —— 它不需要解释那个值本身**（所以那个值可以是任何数据结构）。

**算法四条规则（必考）**

- **服务器为每个 key 维护一个版本号，每当那个 key 被写时就递增这个版本号，并把新的版本号连同被写入的值一起保存。**
- **当一个客户端读一个 key 时，服务器返回所有尚未被覆写的值，以及最新的版本号。客户端必须先读一个 key 然后才能写。**
- **当一个客户端写一个 key 时，它必须包含来自前一次读的版本号，并且它必须把前一次读中收到的所有值合并到一起。**（**来自一次写请求的响应可以像一次读那样，返回所有当前的值**，这允许我们像购物车例子那样把若干次写串起来。）
- **当服务器收到一个带有某个特定版本号的写时，它可以覆写所有带有该版本号或更低版本号的值（因为它知道那些值已经被合并进了新值），但它必须保留所有带有更高版本号的值（因为那些值与进来的这个写是并发的）。**

**推论**：**当一个写包含来自前一次读的版本号时，那就告诉我们这个写是基于哪个先前的状态。如果你发起一个写而没有包含版本号，它就与所有其他写并发，所以它不会覆写任何东西 —— 它只会在后续的读中作为其中一个值被返回。**

**（4）Merging concurrently written values（合并并发写入的值）**

> [!warning] 算法保证了「不静默丢数据」，但把工作量推给了客户端
> **这个算法确保没有数据被静默丢弃，但不幸的是它要求客户端做一些额外的工作：如果有若干个操作并发发生，客户端必须在事后通过合并并发写入的值来做清理。Riak 把这些并发值称为 siblings（兄弟值）。**
>
> **合并 sibling 值与多主复制中的冲突解决本质上是同一个问题**（我们在 "Handling Write Conflicts" p171 讨论过）。
> **一个简单的做法就是基于一个版本号或时间戳挑选其中一个值（last write wins），但那意味着丢失数据。所以，你可能需要在应用代码里做一些更聪明的事情。**

| 场景 | 合并方式 | 陷阱 |
|---|---|---|
| **购物车（只加东西）** | **合并 siblings 的一个合理做法是直接取并集。** 在图 5-14 中，最后两个 siblings 是 `[milk, flour, eggs, bacon]` 和 `[eggs, milk, ham]`；**注意 milk 和 eggs 同时出现在两者之中，尽管它们各自只被写过一次。** 合并后的值可能是像 `[milk, flour, eggs, bacon, ham]` 这样没有重复的结果。 | — |
| **购物车（允许删除）** | 如果你想允许人们**也从他们的购物车里移除**东西，而不仅仅是添加东西，那么**取 siblings 的并集可能不会得到正确的结果：如果你合并两个 sibling 购物车，而某个项只在其中一个里被移除了，那么那个被移除的项会在 siblings 的并集中重新出现** [37]。 | **为防止这个问题，一个项在被移除时不能简单地从数据库中删除；相反，系统必须留下一个带有适当版本号的标记，以表明该项在合并 siblings 时已经被移除了。这样一种删除标记被称为 tombstone（墓碑）。**（我们之前在 "Hash Indexes" p72 的日志压缩语境中见过 tombstone。） |

> [!tip] 降低应用层负担
> **由于在应用代码里合并 siblings 复杂且容易出错，有一些努力去设计能够自动执行这种合并的数据结构**，正如 "Automatic Conflict Resolution" p174 所讨论的。**例如，Riak 的 datatype 支持使用一族被称为 CRDTs** [38, 39, 55] **的数据结构，它们能以合理的方式自动合并 siblings，包括保留删除。**

**（5）Version vectors（版本向量）**

图 5-13 的例子**只使用了一份副本**。**当有多份副本但没有 leader 时，这个算法怎么变？**

- 图 5-13 用**单个版本号**来捕获操作之间的依赖，**但当有多个副本并发接受写时，那就不够了。**
- 相反，**我们需要对每一个 key 也对每一个 replica 使用一个版本号。**
- **每个副本在处理一次写时递增它自己的版本号，并且也跟踪它从其他各个副本所看到的版本号。这个信息指示了哪些值应当被覆写、哪些值应当被保留为 siblings。**
- **来自所有副本的版本号的集合被称为 version vector（版本向量）** [56]。这个想法有一些变体在使用，**但最有趣的可能是 dotted version vector（点分版本向量）** [57]，**它被用于 Riak 2.0** [58, 59]。（我们不会深入细节，但它的工作方式与我们在购物车例子中看到的相当相似。）

> [!note] version vector 的使用方式
> **就像图 5-13 中的版本号一样，版本向量在值被读取时从数据库副本发给客户端，并且需要在一个值随后被写时发回数据库。**（**Riak 把版本向量编码成一个字符串，它称之为 causal context。**）
> **版本向量让数据库能够区分「覆写」与「并发写」。**
> **而且，就像在单副本例子里一样，应用可能需要合并 siblings。版本向量结构确保了「从一个副本读、随后写回到另一个副本」是安全的。这样做可能导致 siblings 被创建，但只要 siblings 被正确地合并，就不会丢失数据。**

> [!warning] Version vectors 与 Vector clocks 的差别（原书专门框注）
> **版本向量有时也被称为向量时钟（vector clock），尽管它们并不完全相同。这个差别很微妙 —— 请参阅参考文献获取细节** [57, 60, 61]。
> **简言之：当比较副本的状态时，版本向量才是应该使用的正确数据结构。**

#### 5.5 Summary（p192）

> [!abstract] 第 5 章要点收敛
> **复制可以服务若干个目的：**
>
> | 目的 | 说明 |
> |---|---|
> | **High availability（高可用）** | **即使一台机器（或几台机器、或整个数据中心）宕机，也保持系统运行** |
> | **Disconnected operation（断连操作）** | **允许一个应用在网络中断时继续工作** |
> | **Latency（延迟）** | **把数据在地理上放在靠近用户的地方，使用户能更快地与它交互** |
> | **Scalability（可扩展性）** | **通过在副本上执行读，能够处理比单台机器更高的读请求量** |
>
> **尽管是个简单的目标 —— 在若干台机器上保留同一份数据的拷贝 —— 复制却是个出人意料地棘手的问题。**
> **它需要仔细思考并发，以及所有可能出错的事情，并处理那些故障的后果。** 至少，**我们需要处理不可用的节点和网络中断**（而这甚至还没有考虑更阴险的故障种类，例如软件 bug 导致的静默数据损坏）。

**三种主要的复制方法**

| 方法 | 描述 |
|---|---|
| **Single-leader replication（单主复制）** | **客户端把所有写发给单个节点（leader），leader 把一串数据变更事件发给其他副本（followers）。读可以在任何副本上执行，但从 followers 的读可能是陈旧的。** |
| **Multi-leader replication（多主复制）** | **客户端把每次写发给若干个 leader 节点之一，其中任何一个都可以接受写。leaders 把数据变更事件流互相发送给彼此以及任何 follower 节点。** |
| **Leaderless replication（无主复制）** | **客户端把每次写发给若干个节点，并并行地从若干个节点读，以便检测和纠正带有陈旧数据的节点。** |
| 每种方法都有优点和缺点 | **单主复制很流行，因为它相当容易理解，而且没有冲突解决要操心。多主和无主复制在存在故障节点、网络中断和延迟尖峰时可以更加健壮 —— 代价是更难推理，并且只提供非常弱的一致性保证。** |

> [!note] 同步 vs 异步的深远影响
> **复制可以是同步的或异步的，这对系统在一个故障面前的行为有着深远的影响。**
> **尽管异步复制在系统平稳运行时可以很快，弄清楚当复制延迟增加、服务器失效时会发生什么很重要。如果一个 leader 失效，而你把异步复制的 follower 提升成新的 leader，那么最近已提交的数据可能会丢失。**

**三个延迟相关的保证（值得再记一遍）**

| 保证 | 定义 |
|---|---|
| **Read-after-write consistency（读己之写）** | **用户应该总是能看到他们自己提交的数据。** |
| **Monotonic reads（单调读）** | **在用户已经在某个时间点看到数据之后，他们不应该在之后看到来自某个更早时间点的数据。** |
| **Consistent prefix reads（一致前缀读）** | **用户应该以一种在因果上说得通的状态看到数据：例如，按正确的顺序看到一个问题和它的回答。** |

> [!tip] 收尾
> **最后，我们讨论了多主和无主复制方法中固有的并发问题：因为它们允许多个写并发发生，冲突可能会出现。我们考察了一个数据库可能用来判断「一个操作是发生在另一个之前、还是它们并发发生」的算法。我们也触及了通过把并发更新合并到一起来解决冲突的方法。**
> **在下一章，我们将通过复制的对偶物 —— 把一个大数据集拆分成分区 —— 继续研究分布在多台机器上的数据。**

> [!question] 第 5 章自测
> 1. 复制的三个目的（加 scale read）。
> 2. 基于 leader 的复制的 5 步流程；同步 / 异步 / semi-synchronous 的取舍各是什么？
> 3. 搭建新 follower 的 4 步；为什么不能直接拷数据文件？两个数据库的 replication log 位置叫什么？
> 4. follower 恢复 vs leader failover 的差异；failover 的 3 步；至少举出 4 种可能出错的方式。
> 5. 四种复制日志实现（基于语句 / WAL shipping / 逻辑日志 / 触发器）的致命缺点与代表产品；为什么 WAL shipping 让零停机滚动升级变难？
> 6. eventual consistency 里「eventually」为什么是故意模糊的？
> 7. read-after-write 的 4 种实现手段；跨设备为什么最难？
> 8. monotonic reads 的定义与实现；为什么「按 user ID hash 选副本」仍有破绽？
> 9. consistent prefix reads 的定义；为什么在分区数据库里特别难？为什么合并到同一分区能解决但有代价？
> 10. 多主的三个 use case；单主跨数据中心在延迟/容错/网络三维度上各差在哪；为什么社区普遍认为多主「危险」？
> 11. 冲突解决的 4 种策略；为什么「同步冲突检测」等于放弃多主？
> 12. 冲突避免（conflict avoidance）怎么做、什么时候会失效？为什么冲突解决通常是行/文档粒度而非事务粒度？
> 13. CRDT / mergeable persistent data structures / operational transformation 各自代表与应用场景。
> 14. 三种复制拓扑；circular/star 为什么有单点故障；all-to-all 为什么可能破坏因果顺序（图 5-9）。
> 15. 为什么 leaderless 不需要 failover？read repair 与 anti-entropy 的区别；Voldemort 缺什么会有什么后果？
> 16. quorum 公式 $w+r>n$ 的推导；$n=3,w=2,r=2$ 与 $n=5,w=3,r=3$ 各容忍几个失效？$w=n,r=1$ 的取舍？
> 17. $w+r>n$ 仍会读到 stale 的 6 类边界情形；为什么 leaderless 的 lag 难度量？
> 18. sloppy quorum 与 hinted handoff；为什么它「不是真正的 quorum」？Riak / Cassandra / Voldemort 的默认开关？
> 19. LWW 的代价与「唯一安全用法」。
> 20. happens-before 的精确定义；为什么与狭义相对论类比但不等同？
> 21. 购物车例子的四条算法规则；为什么需要 tombstone？
> 22. version vector 为什么需要 per-replica + per-key；version vector vs vector clock 的区别。

---

### 第 6 章 Partitioning（p199）

> [!abstract] 本章主线
> 第 5 章的复制解决的是「同一份数据放几个副本」；本章解决的是「数据太多装不下/一个节点扛不住」——**把大数据集拆成更小的子集，叫 partition（分区），也叫 sharding（分片）。**
> 术语对照表（第 5 章也用得到）：

| 系统 | 这里的 partition 叫什么 |
|---|---|
| **MongoDB、Elasticsearch、SolrCloud** | **shard** |
| **HBase** | **region** |
| **Bigtable** | **tablet** |
| **Cassandra、Riak** | **vnode** |
| **Couchbase** | **vBucket** |

> 注 i（重要澄清）：**本章说的 partitioning 是「故意把一个大数据库拆成小的」，与后面第 8 章要讲的 network partitions（netsplits，节点间网络故障的一种）毫无关系。**

**核心目标与量化**
- **通常分区被定义成：每条数据（每条记录、行或文档）恰好属于一个分区。**
- **要实现这点有多种方式**（本章深入讨论）。**实际上，每个分区本身就是一个小数据库**，尽管数据库可能支持同时触及多个分区的操作。
- **想做分区的主要原因就是可扩展性（scalability）。** 不同分区可以被放在一个 **shared-nothing 集群**中的不同节点上（见 Part II 引言）。于是**一个大数据集可以分布在很多磁盘上，查询负载可以分布在很多处理器上。**
- **对于只操作单个分区的查询，每个节点可以独立执行自己分区上的查询**，所以**查询吞吐可以通过增加节点来扩展。大型复杂查询有可能在很多节点上并行执行**，尽管这会明显变难。

**驱动力之美化的量化**：**如果每个节点都拿到公平的一份份额，那么——理论上——10 个节点应该能处理 10 倍的数据量和 10 倍于单节点的读写吞吐（暂时忽略复制）。**

> [!note] 历史
> **分区数据库在 1980 年代由 Teradata 和 Tandem NonStop SQL [1] 这类产品开创**，更晚些被 NoSQL 数据库和基于 Hadoop 的数据仓库重新发现。**有些系统是为事务型负载设计的，有些是为分析设计的**（见 "Transaction Processing or Analytics?" p90）：**这个差异影响系统怎么调优，但分区的基本原理对两类负载都适用。**

#### 6.1 Partitioning and Replication（p200）

- **分区通常与复制结合使用**，使**每个分区的副本被存储在多个节点上。** 这意味着，**即使每条记录恰好属于一个分区，为了容错它仍可能被存储在若干个不同的节点上。**
- **一个节点可以存储多于一个分区。如果使用 leader–follower 复制模型，分区与复制的组合看起来就像图 6-1：每个分区的 leader 被指派到一个节点，它的 followers 被指派到其他节点。每个节点可以是某些分区的 leader，同时是其他分区的 follower。**
- **我们在第 5 章关于数据库复制讨论的一切同样适用于分区的复制。**
- **分区方案的选择与复制方案的选择基本相互独立**，所以本章为简化会忽略复制。

> [!info] 建议复习原书图表：第 200 页 - 图 6-1
> 一句话概括：复制 + 分区的组合形态，每个节点既是某些分区的 leader 又是其他分区的 follower；
> 核心结论：**分区解决「装得下/算得动」，复制解决「丢不了」；两者正交、可叠加。**

#### 6.2 Partitioning of Key-Value Data（p201）

> [!note] 我们做分区的目标
> **把数据和查询负载均匀地分散到各个节点上。**
> - **如果分区不公平，以至于某些分区比其他分区有更多的数据或查询，我们称之为 skewed（偏斜）。**
> - **存在偏斜会让分区的有效性大打折扣。极端情况下，所有负载最终都落在一个分区上，于是 10 个节点中 9 个空闲，你的瓶颈就是那个繁忙的单个节点。**
> - **一个负载高得不成比例的分区被称为 hot spot（热点）。**

> [!warning] 为什么「随机分配」不是答案
> **避免热点最简单的做法是把记录随机分配给节点。**
> 这**会把数据相当均匀地分布到各节点**，但它有一个**很大的缺点：当你想读某个特定条目时，你无法知道它在哪个节点上，所以你必须并行地查询所有节点。**
>
> **我们可以做得更好。** 先假设你有一个简单的**键值数据模型，在其中你总是通过主键访问记录**。例如，**在一本老式的纸质百科全书里，你按条目标题查条目；因为所有条目都按标题的字母顺序排好了，你可以很快找到你要的那个。**

##### 6.2.1 Partitioning by Key Range（p202）

**做法**：**给每个分区分配一段连续的 key 范围**（从某个最小值到某个最大值），**就像纸质百科全书的一卷又一卷**（图 6-2）。
- **如果你知道这些范围之间的边界，你就能轻易确定哪个分区包含某个给定的 key。**
- **如果你还知道哪个分区被指派给了哪个节点，你就可以直接向合适的节点发出请求**（或者，就百科全书而言，**从书架上挑出正确的那一本**）。

> [!info] 建议复习原书图表：第 202 页 - 图 6-2
> 一句话概括：一本纸质百科全书按 key 范围分区（每卷覆盖一段字母范围）；
> 核心结论：**「key 范围分区」的本质就是「知道边界就能直接定位」，代价是边界必须随数据分布自适应。**

> [!note] 关键：范围不必等宽，边界要自适应
> **key 的范围不必然是等距的，因为你的数据本身可能不是均匀分布的。**
> 例：**在图 6-2 中，第 1 卷包含以 A 和 B 开头的词，但第 12 卷包含以 T、U、V、X、Y 和 Z 开头的词。简单地让「每两个字母一卷」会导致某些卷比其他卷大得多。**
> **为了均匀分布数据，分区边界需要适配数据。**
> **分区边界可以由管理员手工选定，也可以由数据库自动选择**（我们将在 "Rebalancing Partitions" p209 更详细地讨论分区边界的选择）。

**代表系统**：**Bigtable、它的开源对应物 HBase [2, 3]、RethinkDB，以及 2.4 版本之前的 MongoDB [4]。**

**range scan 的优势**
- **在每个分区内部，我们可以让 key 保持排序**（见 "SSTables and LSM-Trees" p76）。
- **这带来的好处是范围扫描很容易**，而且**你可以把这个 key 当作一个级联索引来在一次查询里取回若干条相关记录**（见 "Multi-column indexes" p87）。
- 例：考虑一个**存储传感器网络数据的应用，key 是测量的时间戳**（年-月-日-时-分-秒）。**范围扫描在这种情形下非常有用，因为它们让你能轻易地取出——比方说——某个特定月份的所有读数。**

> [!warning] 缺点：某些访问模式会导致热点（必考的经典例子）
> **然而，按 key 范围分区的缺点是：某些访问模式会导致热点。**
> **如果 key 是时间戳，那么分区就对应着时间区间** —— 例如**一天一个分区**。
> **不幸的是，因为我们是在测量发生时把这些来自传感器的数据写入数据库的，所有写最终都走到同一个分区**（今天的那一个），**于是那个分区可能被写压垮，而其他分区闲置** [5]。
>
> **修法**：**为了在传感器数据库中避免这个问题，你需要用时间戳以外的东西作为 key 的第一个组成部分。**
> 例如，你可以**给每个时间戳加上传感器名作为前缀**，这样**分区就首先按传感器名、然后按时间**。
> **假设你有许多传感器同时活跃，写负载最终会更均匀地分散到各个分区。**
> **代价**：现在，**当你想获取某个时间范围内多个传感器的取值时，你需要对每个传感器名分别执行一次范围查询。**

##### 6.2.2 Partitioning by Hash of Key（p203）

**动机**：**由于存在偏斜和热点的风险，许多分布式数据存储用一个 hash 函数来决定某个 key 的分区。**

- **一个好的 hash 函数把偏斜的数据变成均匀分布的数据。**
- 设想你有一个**接受字符串的 32 位 hash 函数。每当你给它一个新字符串，它返回一个似乎随机的、介于 $0$ 和 $2^{32}-1$ 之间的数。即使输入的字符串非常相似，它们的 hash 也均匀分布在那个数值区间内。**

> [!note] 两个关于 hash 函数的具体提醒
> 1. **就分区而言，这个 hash 函数不需要在密码学上很强**：例如 **Cassandra 和 MongoDB 用 MD5**，**Voldemort 用 Fowler–Noll–Vo 函数**。
> 2. **许多编程语言都有内置的 hash 函数**（因为它们被用于 hash table），**但它们可能不适合分区**：例如 **Java 的 `Object.hashCode()` 和 Ruby 的 `Object#hash`，同一个 key 在不同进程中可能有不同的 hash 值** [6]。

**做法**：**一旦你有了一个合适的 key hash 函数，你可以给每个分区分配一段 hash 范围（而不是一段 key 范围），并且每一个 hash 落在某个分区范围内的 key 都会被存储在那个分区里。** 见图 6-3。

> [!info] 建议复习原书图表：第 203 页 - 图 6-3
> 一句话概括：按 key 的 hash 分区；
> 核心结论：**哈希分区牺牲了相邻性，换来了均匀分布——这是一切的取舍起点。**

- **这个技术很擅长在分区之间公平地分配 key。分区边界可以均匀分布，也可以伪随机地选择**（那种情况下该技术有时被称为 **consistent hashing，一致性哈希**）。

**Consistent Hashing（一致性哈希）**

- **一致性哈希，如 Karger 等人定义的那样 [7]，是一种在一个互联网范围的系统（如 CDN 内容分发网络）的缓存上均匀分配负载的方法。**
- **它使用随机选择的分区边界，以避免需要中心控制或分布式共识。**
- > [!warning] 术语警告（作者强烈建议）
> **注意：这里的 "consistent" 与副本一致性（第 5 章）或 ACID 一致性（第 7 章）毫无关系，它描述的是一种特定的再平衡方式。**
>
> **我们将在 "Rebalancing Partitions" p209 看到，这种特定的方式对数据库其实不怎么管用 [8]，所以它在实践中很少被使用**（**某些数据库的文档仍然提到一致性哈希，但往往是不准确的**）。
> **因为这太让人困惑了，最好避免使用 "consistent hashing" 这个词，直接叫它 hash partitioning（哈希分区）。**

**哈希分区的代价：范围查询失效**

> [!warning] 必考 trade-off
> **不幸的是，通过使用 key 的 hash 来分区，我们失去了按 key 范围分区的一个好性质：做高效范围查询的能力。**
> **曾经相邻的 key 现在被打散到所有分区上，因此它们的排序顺序丢失了。**
>
> | 系统 | 后果 |
> |---|---|
> | **MongoDB** | **如果你启用了基于 hash 的分片模式，任何范围查询都必须发给所有分区** [4] |
> | **Riak [9]、Couchbase [10]、Voldemort** | **主键上的范围查询根本不被支持** |

**Cassandra 的折中（值得单独记）**

- **Cassandra 在两种分区策略之间取得了一种折中** [11, 12, 13]。
- **Cassandra 中的一张表可以被声明为由若干列构成的复合主键（compound primary key）。**
- **只有该主键的第一部分被用来做 hash 以确定分区**，但**其余的列被用作级联索引来给 Cassandra 的 SSTables 中的数据排序。**
- **因此一个查询不能搜索复合键第一列的某个取值范围，但如果它为第一列指定了一个固定值，它就可以对主键其余的列执行高效的范围扫描。**

> [!note] 这个设计的价值
> **级联索引方式为一对多关系提供了一种优雅的数据模型。**
> 例：**在一个社交媒体网站上，一个用户可能发布许多条更新。如果更新的主键被选为 `(user_id, update_timestamp)`，那么你可以高效地取出某个特定用户在某个时间区间内发出的所有更新，并按时间戳排序。**
> **不同的用户可能被存储在不同分区上，但在每个用户内部，这些更新是按时间戳有序存储在单个分区上的。**

##### 6.2.3 Skewed Workloads and Relieving Hot Spots（p205）

> [!warning] 哈希也救不了「同一个 key 被打爆」
> 如上所述，**把一个 key 哈希以决定它的分区可以帮助减少热点。然而它无法完全避免热点：**
> **在极端情况下，即所有的读和写都是针对同一个 key 的，你最终仍然会遇到所有请求都被路由到同一个分区。**
>
> **这种负载也许不常见，但不是没听说过**：例：在一个社交媒体网站上，**一个有数百万粉丝的名人用户做某件事时可能引发一场活动的风暴** [14]。**这个事件可能导致对同一个 key 的大量写**（这个 key 也许是名人的用户 ID，也许是人们正在评论的那个动作的 ID）。
> **对 key 做哈希没有帮助，因为两个相同 ID 的哈希仍然相同。**

**今天怎么办？（应用层补偿）**

> [!note] 现状
> **今天，大多数数据系统无法自动补偿这种高度偏斜的负载，所以减少偏斜是应用的责任。**
>
> **具体办法**：**如果一个 key 已知非常热，一个简单的技术是给这个 key 的开头或结尾加上一个随机数。**
> - **仅仅一个两位的十进制随机数就能把对这个 key 的写平均地分散到 100 个不同的 key 上，从而让这些 key 被分布到不同分区。**
> - **然而，一旦把写分散到了不同 key 上，任何读现在都不得不做额外的工作，因为它们必须从那 100 个 key 读出数据并把它们合并起来。**
> - **这项技术还需要额外的记账：只对那一小撮热 key 追加随机数才有意义；对绝大多数写吞吐很低的 key 来说，那是不必要的开销。**
> - **因此，你还需要某种方式记录哪些 key 正在被拆分。**
>
> **也许将来数据系统能自动检测和补偿偏斜负载；但就目前而言，你需要为自己应用仔细想清楚这些权衡。**

#### 6.3 Partitioning and Secondary Indexes（p206）

- **我们到目前为止讨论的那些分区方案都依赖于键值数据模型。如果记录总是只通过它们的主键被访问，我们就可以从那个 key 确定分区，并用它把读和写请求路由到负责那个 key 的分区。**
- **一旦涉及二级索引，情况就变复杂了**（另见 "Other Indexing Structures" p85）。**二级索引通常不是唯一地标识一条记录，而是一种搜索某个特定值的出现的方式**：找出 user 123 的所有动作、找出所有包含 hogwash 这个词的文章、找出所有颜色为红色的车，等等。

> [!note] 二级索引的普及度（以及注 ii 的警告）
> **二级索引是关系数据库的家常便饭，在文档数据库中也很常见。许多键值存储（如 HBase 和 Voldemort）因为额外的实现复杂度而回避了二级索引，但有些（如 Riak）已经开始添加它们，因为它们对数据建模太有用了。最后，二级索引正是 Solr 和 Elasticsearch 这类搜索服务器的存在理由（raison d'être）。**
>
> 注 ii：**如果你的数据库只支持键值模型，你可能会忍不住自己在应用代码里通过创建「值 → 文档 ID」的映射来实现二级索引。如果你走这条路，你需要非常小心以确保你的索引与底层数据保持一致。竞态条件和间歇性的写失败（某些变更被保存了而另一些没有）非常容易导致数据失去同步** —— 见 "The need for multi-object transactions" p231。

> [!warning] 核心问题
> **二级索引的问题是它们不能整齐地映射到分区上。**
> **给一个带二级索引的数据库做分区，有两种主要方法：基于文档的分区（document-based partitioning）和基于词条的分区（term-based partitioning）。**

##### 6.3.1 Partitioning Secondary Indexes by Document（p206）

**例子**：想象你在运营一个销售二手车的网站（图 6-4）。**每条车源有一个唯一 ID —— 叫它 document ID —— 并且你按 document ID 给数据库分区**（例如，ID 0 到 499 在分区 0，ID 500 到 999 在分区 1，等等）。

**需求**：**你想让用户搜索汽车，允许他们按颜色和按厂商过滤，所以你需要在 color 和 make 上各有一个二级索引**（在文档数据库中这些是 fields；在关系数据库中它们是 columns）。**如果你声明了索引，数据库可以自动执行这个索引过程。** 例：**每当一辆红色的车被加入数据库，那个数据库分区自动把它加到 `color:red` 这个索引条目的文档 ID 列表中。**

> [!info] 建议复习原书图表：第 206 页 - 图 6-4
> 一句话概括：local index —— 每个分区各自维护只覆盖本分区文档的二级索引（红车同时出现在分区 0 和分区 1 的索引里）；
> 核心结论：**写只需要动一个分区（好），但读必须 scatter/gather 到所有分区（差，且有尾延迟放大）。**

> [!note] local index 的定义与性质
> **在这种索引方式下，每个分区是完全独立的：每个分区维护它自己的二级索引，只覆盖该分区里的那些文档。它不关心其他分区里存着什么数据。**
> **每当你需要写数据库 —— 增加、删除或更新一份文档 —— 你只需要处理那个包含你正在写的 document ID 的分区。**
> **出于这个理由，基于文档分区的索引也被称为 local index（本地索引）**，与下一节描述的 global index（全局索引）相对。

> [!warning] 读要小心：scatter/gather
> **然而，从一个按文档分区的索引读出数据需要小心：除非你对 document ID 做了什么特殊处理，否则没有任何理由认为所有具有某个颜色或某个厂商的车会在同一个分区里。**
> **在图 6-4 中，红色的车同时出现在分区 0 和分区 1 里。因此，如果你想搜索红色的车，你需要把这个查询发给所有分区，并把你拿回来的一切结果合并起来。**
>
> **这种查询一个分区数据库的方式有时被称为 scatter/gather（分散/收集），它会让二级索引上的读查询相当昂贵。**
> **即使你并行地查询各个分区，scatter/gather 也容易发生尾延迟放大**（见 "Percentiles in Practice" p16）。
>
> **使用者**：尽管如此，**它被广泛使用：MongoDB、Riak [15]、Cassandra [16]、Elasticsearch [17]、SolrCloud [18] 和 VoltDB [19] 全都使用按文档分区的二级索引。**
> **大多数数据库厂商建议你把分区方案安排成「二级索引查询可以从单个分区得到服务」，但这并不总是可行**，尤其是当你在单次查询里使用多个二级索引时（例如同时按颜色和按厂商过滤汽车）。

##### 6.3.2 Partitioning Secondary Indexes by Term（p208）

**动机**：**与其让每个分区拥有自己的二级索引（一个本地索引），我们可以构造一个覆盖所有分区中数据的 global index（全局索引）。**
**然而，我们不能把那个索引只存在一个节点上，因为它很可能成为一个瓶颈并让分区的目的落空。一个全局索引也必须被分区，但它可以被以不同于主键索引的方式来分区。**

> [!info] 建议复习原书图表：第 208 页 - 图 6-5
> 一句话概括：global / term-partitioned index —— 所有分区的红车都汇集到 `color:red` 这条索引项下，索引本身按 term 再分区（a-r 在分区 0，s-z 在分区 1）；
> 核心结论：**term-partitioned 把「读一次查所有分区」换成「读一次只查一个分区」，代价是写要跨分区、且难以保持同步。**

**图 6-5 的具体内容**：**来自所有分区的红车都出现在索引中的 `color:red` 下面，但这个索引被分区成：以字母 a 到 r 开头的颜色出现在分区 0，以 s 到 z 开头的颜色出现在分区 1。车厂商上的索引也类似地被分区**（分区边界在 f 和 h 之间）。

**术语**：**我们把这类索引称为 term-partitioned（按词条分区），因为我们正在找的那个 term 决定了索引的那个分区。这里，一个 term 就是 `color:red`，例如。**
**term 这个名字来自全文索引（一种特殊类型的二级索引），在那里 term 就是文档中出现的所有词。**

**两种子选项**：
- **和以前一样，我们可以按 term 本身分区，或者用 term 的 hash 分区。**
- **按 term 本身分区对范围扫描有用**（例如对一个数值属性，如汽车的报价），**而对 term 做哈希分区能给出更均匀的负载分布。**

**取舍**

| | **local（按文档分区）** | **global / term-partitioned（按词条分区）** |
|---|---|---|
| **读** | 必须 scatter/gather 所有分区，**昂贵、有尾延迟放大** | **客户端只需要向包含它想要 term 的那个分区发一个请求**，读更高效 |
| **写** | 只影响一个分区，**简单** | **写更慢、更复杂，因为对单个文档的一次写现在可能影响索引的多个分区**（文档中的每个 term 可能在不同的分区、不同的节点上） |

> [!warning] 理想 vs 现实：全局索引的同步问题（与第 7、9、12 章联动）
> **在一个理想世界里，索引总是最新的，并且每个写进数据库的文档都会立即反映在索引里。**
> **然而，在一个按词条分区的索引中，那将需要一次跨越一个写所影响的所有分区的分布式事务**，而**并不是所有数据库都支持它**（见第 7 章和第 9 章）。
>
> **实践中，对全局二级索引的更新通常是异步的**（也就是说，**如果你在写之后很快就读这个索引，你刚做的那次变更可能还没有反映在索引里**）。
> 例：**Amazon DynamoDB 声明：在正常情况下，它的全局二级索引在不到一秒内被更新，但在基础设施故障的情况下可能经历更长的传播延迟** [20]。

**其他使用者**：**全局 term-partitioned 索引的其他用途包括 Riak 的搜索特性 [21] 和 Oracle 数据仓库**（后者**让你在本地索引和全局索引之间做选择** [22]）。**我们会在第 12 章回到实现 term-partitioned 二级索引这个话题。**

#### 6.4 Rebalancing Partitions（p209）

**为什么需要再平衡**：随着时间推移，数据库里的事情会变：

| 变化 | 后果 |
|---|---|
| **查询吞吐增加** | 你想加更多 CPU 来处理负载 |
| **数据集规模增大** | 你想加更多磁盘和 RAM 来存它 |
| **某台机器失效** | 其他机器需要接管失效机器的职责 |

**所有这些变化都要求把数据和请求从某个节点挪到另一个节点。**
**把负载从集群中的一个节点转移到另一个的过程称为 rebalancing（再平衡）。**

> [!note] 再平衡必须满足的三条最低要求（必考）
> 无论使用哪种分区方案，再平衡通常被期望满足若干最低要求：
> 1. **再平衡之后，负载（数据存储、读写请求）应该在集群的各节点之间被公平地分担。**
> 2. **再平衡进行期间，数据库应该继续接受读和写。**
> 3. **不应在节点之间移动超出必要量的数据**，以便让再平衡更快、并把网络和磁盘 I/O 负载降到最低。

##### 6.4.1 Strategies for Rebalancing（p210）

有几种把分区指派给节点的不同方式 [23]。逐一简要讨论。

###### How not to do it: hash mod N（p210）

前面讲按 key 的 hash 做分区时说过（图 6-3），**最好把可能的 hash 值切成若干区间，并把每个区间分配给一个分区**（例如：若 $0 \le hash(key) < b_0$ 就把该 key 分配给分区 0；若 $b_0 \le hash(key) < b_1$ 就分配给分区 1，等等）。

> [!question] 也许你想问：**为什么不直接用 mod（很多编程语言里的 `%` 运算符）？**
> 例：**`hash(key) mod 10` 会返回一个 0 到 9 之间的数**（如果我们把这个 hash 写成一个十进制数，**hash mod 10 就是它的最后一位数字**）。**如果我们有 10 个节点，编号 0 到 9，那看起来像是把每个 key 分配给某个节点的一种简易方法。**

> [!warning] 致命缺点（必考的数字示例）
> **mod N 方法的问题是：如果节点数 $N$ 变了，大多数 key 都需要从一个节点移到另一个。**
> 例：设 $hash(key) = 123456$。
>
> | 节点数 | 该 key 所在的节点 | 计算 |
> |---|---|---|
> | **10** | node **6** | $123456 \bmod 10 = 6$ |
> | **11** | node **3** | $123456 \bmod 11 = 3$ |
> | **12** | node **0** | $123456 \bmod 12 = 0$ |
>
> **如此频繁的搬移让再平衡变得过于昂贵。**
> **我们需要一种不会把数据搬来搬去超过必要量的做法。**

###### Fixed number of partitions（p210）

> [!tip] 幸好有一个相当简单的解法
> **创建远多于节点数量的分区，并给每个节点分配若干个分区。**
> 例：**一个跑在 10 个节点集群上的数据库，从一开始就被拆成 1,000 个分区，这样大约每个节点被分配到 100 个分区。**
>
> **现在，如果一个节点被加入集群，这个新节点可以从每个现有节点那里偷走几个分区，直到分区重新被公平分布。** 这个过程见图 6-6。**如果一个节点从集群中被移除，同样的事反过来发生。**

> [!info] 建议复习原书图表：第 210 页 - 图 6-6
> 一句话概括：向一个「每节点多分区」的集群添加新节点，新节点从每个旧节点各取走若干整分区；
> 核心结论：**只有「整个分区」在节点之间移动；分区数量不变、key 到分区的指派也不变——变的只是「分区到节点」的指派。**

**关键性质**
- **只有完整的分区在节点之间被移动。分区的数量不变，key 到分区的指派也不变。唯一改变的是分区到节点的指派。**
- **这个指派的改变不是立即生效的** —— **通过网络传输大量数据需要一些时间** —— 所以**在传输进行期间发生的任何读写都使用分区的旧指派。**
- **原则上，你甚至可以在集群里照顾配置不匹配的硬件：通过给更强大的节点分配更多分区，你可以迫使那些节点承担更大的负载份额。**

**使用者**：**Riak [15]、Elasticsearch [24]、Couchbase [10] 和 Voldemort [25]。**

> [!warning] 数量选定的两难（必考）
> **在这种配置里，分区数量通常在数据库首次建立时被固定，之后不再改变。** 虽然**原则上可以拆分和合并分区**（见下一节），但**固定数量的分区在运维上更简单**，所以**许多固定分区的数据库选择不去实现分区拆分。**
>
> **因此，一开始就配置好的分区数量就是你能拥有的节点数的上限**，所以**你需要把它选得足够高以适应未来的增长。**
> **然而，每个分区也都有管理开销，所以选得太高会适得其反。**
>
> **如果数据集的总量高度可变（例如它开始很小但可能随时间增长得大得多），选对分区数量就很困难：**
> - **由于每个分区包含总数据的一个固定比例，每个分区的大小与集群中数据总量成比例地增长。**
> - **如果分区非常大，再平衡和从节点失效中恢复就变得昂贵。**
> - **但如果分区太小，它们带来过多开销。**
> - **最佳性能是在分区大小「刚刚好」——既不太大也不太小——时达成的**，而**如果分区数量固定但数据集规模变化，这一点可能很难做到。**

###### Dynamic partitioning（p212）

**针对 key 范围分区的特殊性**：**对于使用 key 范围分区的数据库**（见 "Partitioning by Key Range" p202），**固定数量、固定边界的分区会非常不方便：如果你把边界搞错了，你可能最终把全部数据塞在一个分区里，而其他所有分区都是空的。手工重新配置分区边界会非常乏味。**

**做法**：**出于这个理由，HBase 和 RethinkDB 这类按 key 范围分区的数据库动态地创建分区。**
- **当一个分区增长到超过一个配置的大小（在 HBase 上，默认是 10 GB），它被拆成两个分区，使大约一半的数据落在拆分的每一边** [26]。
- **反之，如果大量数据被删除而一个分区收缩到某个阈值以下，它可以被与相邻分区合并。**
- **这个过程类似于 B-tree 顶层发生的事**（见 "B-Trees" p79）。

**其余与固定分区数相同**：**每个分区被指派给一个节点，而每个节点可以处理多个分区**，就像固定分区数量的情形那样。**在一个大分区被拆分之后，它的两半之一可以被转移到另一个节点以平衡负载。在 HBase 的情形下，分区文件的转移通过 HDFS（底层分布式文件系统）进行** [3]。

> [!note] 优点
> **动态分区的一个优点是：分区数量适应总数据量。**
> **如果只有少量数据，少量分区就足够了，所以开销很小；如果有巨量数据，每个单独分区的大小被限制在一个可配置的最大值以内** [23]。

> [!warning] 一个重要 caveat（冷启动问题）
> **然而要注意：一个空数据库从单个分区开始，因为没有关于该在哪里划分分区边界的先验信息。**
> **当数据集还很小的时候 —— 直到它撞上第一个分区被拆分的那个点 —— 所有写都必须由单个节点处理，而其他节点闲置。**
> **为了缓解这个问题，HBase 和 MongoDB 允许在一个空数据库上配置一组初始分区**（这叫 **pre-splitting，预分裂**）。
> **在按 key 范围分区的情形下，pre-splitting 要求你已经知道 key 的分布长什么样** [4, 26]。

**适用范围**：**动态分区不只适合按 key 范围分区的数据，也可以同样好地用于哈希分区的数据。MongoDB 自 2.4 版起同时支持 key 范围和哈希分区，并且在两种情形下都动态拆分分区。**

###### Partitioning proportionally to nodes（p212）

> [!note] 前两种方案的共同点
> **用动态分区，分区数量与数据集大小成正比**（因为拆分和合并过程让每个分区的大小保持在某个固定的最小值和最大值之间）。
> **另一方面，用固定数量的分区，每个分区的大小与数据集大小成正比。**
> **在这两种情形中，分区数量都独立于节点数量。**

**第三种选项（Cassandra 与 Ketama）**：**让分区数量与节点数量成正比 —— 换句话说，每个节点有固定数量的分区** [23, 27, 28]。

| 情形 | 每个分区的大小如何变化 |
|---|---|
| 节点数不变、数据量增加 | **每个分区的大小与数据集大小成正比增长** |
| 增加节点数量 | **分区又变小** |

- **由于更大的数据量通常需要更多节点来存储，这也让每个分区的大小保持相当稳定。**
- **当一个新节点加入集群时，它随机选择固定数量的已有分区进行拆分，然后取得那些被拆分分区的每一半的所有权，同时把每个分区的另一半留在原地。**
- **这种随机化可能产生不公平的拆分，但当在更大数量的分区上取平均时（在 Cassandra 中，默认每节点 256 个分区），这个新节点最终会从现有节点那里拿到公平的负载份额。**
- **Cassandra 3.0 引入了一种避免不公平拆分的替代再平衡算法** [29]。

> [!note] 与哈希分区的关系
> **随机挑选分区边界要求使用基于哈希的分区**（这样那些边界可以从 hash 函数产生的数值范围里挑选）。
> **事实上，这种做法与一致性哈希的原始定义最接近** [7]（见 "Consistent Hashing" p204）。**较新的哈希函数能以更低的元数据开销达到类似的效果** [8]。

##### 6.4.2 Operations: Automatic or Manual Rebalancing（p213）

> [!question] 再平衡的一个重要维度：**自动还是手工？**
> **存在一个从完全自动到完全手工的梯度：**
> - **完全自动的再平衡**：**系统自动决定何时把分区从一个节点挪到另一个，不需要任何管理员介入。**
> - **完全手工**：**分区到节点的指派由管理员显式配置，并且只在管理员显式重新配置它时才改变。**
>
> **中间地带**：例：**Couchbase、Riak 和 Voldemort 自动生成一个建议的分区指派，但要求管理员提交它之后才生效。**

> [!warning] 自动再平衡的危险 —— cascade failure（必考）
> **完全自动的再平衡可以很方便**，因为**日常维护的运维工作更少。然而它也可能不可预测。**
> - **再平衡是一项昂贵的操作**，因为它**需要重新路由请求并把大量数据从一个节点搬到另一个节点。**
> - **如果做得不小心，这个过程可能使网络或节点过载，并在再平衡进行期间损害其他请求的性能。**
>
> **这种自动化在与自动故障检测结合时可能很危险。**
> 经典场景：
> 1. **假设某个节点过载了，因而临时对请求响应缓慢。**
> 2. **其他节点就断定那个过载的节点已经死了，并自动再平衡集群以把负载从它身上移走。**
> 3. **这给那个已经过载的节点、其他节点以及网络都加上了额外的负载 —— 让情况变得更糟，并可能导致级联失效（cascading failure）。**
>
> **出于这个理由，让一个人处在再平衡的环节中可以是一件好事。它比全自动过程慢，但它能帮助防止运维上的意外。**

#### 6.5 Request Routing（p214）

> [!question] 遗留的开放问题
> 我们已经把数据集分区到了运行在多台机器上的多个节点。**但还有一个开放问题：当一个客户端想发出一个请求时，它怎么知道该连到哪个节点？**
> **随着分区被再平衡，分区到节点的指派会改变。需要有某样东西持续掌握这些变化**，以便回答这个问题：**「如果我想读或写 key "foo"，我需要连到哪个 IP 地址和端口号？」**
>
> **这是一个更一般的问题 —— service discovery（服务发现）—— 的一个实例**，它**并不局限于数据库**。任何通过网络可访问的软件都有这个问题，**尤其是当它以高可用为目标（在多个机器上以冗余配置运行）时。**
> **许多公司都写过自己的内部服务发现工具，其中不少已经开源** [30]。

**三种高层方案（图 6-7）**

| # | 方案 | 描述 |
|---|---|---|
| **1** | **允许客户端联系任意节点**（例如通过一个 round-robin 负载均衡器） | **如果那个节点碰巧拥有该请求所涉及的分区，它可以直接处理这个请求；否则，它把这个请求转发给合适的节点、收到回复、并把回复沿路径交回给客户端。** |
| **2** | **先把客户端的所有请求发给一个 routing tier（路由层）** | **路由层决定应该处理每个请求的那个节点并相应地转发它。这个路由层本身不处理任何请求；它只充当一个分区感知的负载均衡器。** |
| **3** | **要求客户端知道分区以及分区到节点的指派** | **这种情况下，一个客户端可以直接连到合适的节点，不需要任何中间人。** |

> [!info] 建议复习原书图表：第 214 页 - 图 6-7
> 一句话概括：(1) 联系任意节点并转发、(2) 经由分区感知的路由层、(3) 客户端自身感知分区；
> 核心结论：**三种方案差别在「谁做路由决策」，共同难题是「如何让大家就分区→节点的指派达成一致」。**

**共同的关键问题**：**在所有这些情形中，关键问题都是：做出路由决策的那个组件（可能是某个节点、路由层或客户端）如何得知分区到节点指派上的变化？**

> [!warning] 这是个共识问题
> **这是个有挑战性的问题，因为让所有参与者达成一致很重要 —— 否则请求会被发到错误的节点并且不能被正确处理。**
> **在分布式系统中确有达成共识的协议，但它们很难被正确实现**（见第 9 章）。

**ZooKeeper 方案（图 6-8）**

- **许多分布式数据系统依赖一个独立的协调服务，如 ZooKeeper，来跟踪这个集群元数据**，如图 6-8 所示。
- **每个节点把自己注册到 ZooKeeper，而 ZooKeeper 维护「分区到节点」的权威映射。**
- **其他参与者，如路由层或分区感知的客户端，可以在 ZooKeeper 中订阅这个信息。**
- **每当一个分区改变所有权、或某个节点被加入或移除，ZooKeeper 通知路由层**，以便它能保持它的路由信息是最新的。

> [!info] 建议复习原书图表：第 215 页 - 图 6-8
> 一句话概括：ZooKeeper 维护「分区→节点」权威映射，节点注册、路由层订阅、变更时通知；
> 核心结论：**把「集群元数据的共识」外包给专门的协调服务（ZooKeeper），是绝大多数系统的务实选择。**

**各家的具体实现**

| 系统 | 做法 |
|---|---|
| **LinkedIn 的 Espresso** | **使用 Helix [31] 做集群管理**（它反过来依赖 ZooKeeper），**实现了一个如图 6-8 所示的路由层** |
| **HBase、SolrCloud、Kafka** | **也用 ZooKeeper 来跟踪分区指派** |
| **MongoDB** | **有类似的架构，但它依赖自己的 config server 实现和 mongos daemon 作为路由层** |
| **Cassandra 和 Riak** | **走另一条路：它们用一个 gossip 协议在各节点之间传播集群状态的任何变化。请求可以被发给任意节点，而那个节点把它们转发给处理所请求分区的合适节点**（图 6-7 中的方案 1）。**这个模型把更多复杂度放进了数据库节点，但避免了对 ZooKeeper 这类外部协调服务的依赖。** |
| **Couchbase** | **不自动再平衡**，这简化了设计。**它通常被配置了一个叫 moxi 的路由层**，后者**从集群节点那里得知路由变化** [32] |

> [!note] DNS 的适用边界
> **当使用路由层或把请求发给随机节点时，客户端仍然需要找到要连接的 IP 地址。**
> **这些不像分区到节点的指派变化得那么快，所以为了这个目的使用 DNS 通常就够了。**

#### 6.6 Parallel Query Execution（p216）

> [!note] 到目前为止的讨论范围
> 到目前为止我们聚焦的是**非常简单的、读或写单个 key 的查询**（外加在按文档分区的二级索引情形下的 scatter/gather 查询）。**这大致就是大多数 NoSQL 分布式数据存储支持的访问层级。**

- **然而，大规模并行处理（massively parallel processing, MPP）关系数据库产品（常用于分析）在它们支持的查询类型上要复杂得多。**
- **一个典型的数据仓库查询包含若干个 join、过滤、分组和聚合操作。**
- **MPP 查询优化器把这个复杂查询拆成若干个执行阶段和分区，其中许多可以在数据库集群的不同节点上并行执行。**
- **涉及扫描数据集很大一部分的查询尤其受益于这种并行执行。**

> [!tip]
> **数据仓库查询的快速并行执行是一个专门的话题，鉴于分析的业务重要性，它得到了大量商业关注。**
> **我们会在第 10 章讨论一些并行查询执行技术。想看并行数据库中使用的技术的更详细概述，请参见参考文献** [1, 33]。

#### 6.7 Summary（p216）

> [!abstract] 第 6 章要点收敛
> 本章我们探索了**把一个大数据集分区成更小子集的若干不同方式**。
> **当你有如此多的数据，以致在单台机器上存储和处理它不再可行时，分区是必需的。**
> **分区的目标是把数据和查询负载均匀地分散到多台机器上，避免热点**（负载高得不成比例的节点）。**这需要选择一个适合你数据的分区方案，并在节点被加入或移出集群时对分区做再平衡。**

**两种主要的分区方法**

| | **按 key 范围分区（key range partitioning）** | **哈希分区（hash partitioning）** |
|---|---|---|
| 做法 | **key 被排序，一个分区拥有从某个最小值到某个最大值之间的所有 key** | **对每个 key 应用一个 hash 函数，一个分区拥有一段 hash 范围** |
| **优点** | **排序带来的好处是可以做高效的范围查询** | **可能更均匀地分布负载** |
| **缺点** | **如果应用经常访问在排序顺序上彼此接近的 key，则存在热点风险** | **这种方法破坏了 key 的排序顺序，让范围查询效率低下** |
| **再平衡方式** | **分区通常通过在分区变得太大时把该范围拆成两个子范围来动态地再平衡** | **按 hash 分区时，通常的做法是预先创建固定数量的分区、给每个节点分配若干分区、并在节点被加入或移除时把整个分区从一个节点挪到另一个。动态分区也可以使用。** |

> [!note] 混合方案
> **混合方案也是可能的**，例如**用复合键：用 key 的一部分来标识分区，用另一部分作为排序顺序。**

**二级索引的两种分区方法**

| | **按文档分区的索引（local index）** | **按词条分区的索引（global index）** |
|---|---|---|
| 布局 | **二级索引与主键和值存储在同一个分区里** | **二级索引被单独分区，使用被索引的值。二级索引里的一个条目可能包含来自主键所有分区的记录。** |
| **写** | **只需要更新单个分区** | **当一份文档被写时，二级索引的若干个分区都需要被更新** |
| **读** | **对二级索引的一次读需要对所有分区做 scatter/gather** | **一次读可以从单个分区得到服务** |

> [!tip] 收尾
> **最后，我们讨论了把查询路由到合适分区的技术**，它们的范围从**简单的分区感知负载均衡**一直到**精密的并行查询执行引擎**。
> **按照设计，每个分区大多数时候独立运作 —— 这正是让一个分区数据库能扩展到多台机器的原因。**
> **然而，需要写若干个分区的操作可能很难推理：例如，如果对一个分区的写成功了，但对另一个失败了，会发生什么？我们将在接下来的几章处理这个问题。**

> [!question] 第 6 章自测
> 1. 六个系统里「分区」分别叫什么？为什么 partitioning ≠ netsplit？
> 2. 「10 个节点 → 10 倍数据与 10 倍吞吐」成立的前提是什么？skew 与 hot spot 的定义。
> 3. 为什么随机分配记录不行？
> 4. key range 分区的代表系统；为什么可以让 key 保持排序；传感器时间戳导致热点的完整链条与修法（以及修法的代价）。
> 5. 为什么 partition boundaries 需要适配数据？百科全书例子。
> 6. 哈希分区的代表实现（MD5 / FNV）；为什么不能用 Java `hashCode()` / Ruby `Object#hash`？
> 7. Cassandra 复合主键的折中设计；(user_id, update_timestamp) 例子为什么优雅。
> 8. consistent hashing 为什么作者建议改名？它与 replica consistency / ACID consistency 无关。
> 9. 热点 key 的补偿手段（加两位随机数的具体效果与代价）。
> 10. 注 ii：应用层自建二级索引的风险。
> 11. local index vs global/term-partitioned index 的读写取舍（各列代表系统）。
> 12. DynamoDB 全局二级索引的传播延迟说明。
> 13. 再平衡的三条最低要求。
> 14. `hash mod N` 的致命问题：$123456 \bmod 10/11/12$ 分别落在哪个节点？
> 15. fixed number of partitions：新节点如何加入？为什么数量选择两难？
> 16. dynamic partitioning：HBase 默认分裂阈值是多少？空库冷启动问题与 pre-splitting 的前提。
> 17. 按节点数比例分区：Cassandra 默认每节点多少分区？新节点怎么拿份额？
> 18. 自动再平衡 + 自动故障检测如何导致级联失效（三步链条）？
> 19. 请求路由的三种方案；ZooKeeper 在其中扮演什么角色；哪些系统用 gossip 代替它？为什么 DNS 够用？
> 20. MPP 数据库为什么比大多数 NoSQL 分布式存储在查询上复杂得多？

---

### 第 7 章 Transactions（p221）

> [!abstract] 本章主线
> 引语（James Corbett 等，Spanner 论文）：
> > 「有些作者声称通用的两阶段提交太昂贵而难以支持，因为它带来性能或可用性问题。我们认为，让应用程序员随着瓶颈出现而处理『因过度使用事务导致的性能问题』，要好过总是围绕『缺乏事务』来编码。」
>
> **在数据系统的严酷现实中，很多事情会出错：**
> - **数据库软件或硬件可能在任何时刻失效**（包括在一次写操作的中途）；
> - **应用可能在任何时刻崩溃**（包括在一系列操作做到一半时）；
> - **网络中断可能意外地把应用与数据库切断，或把一个数据库节点与另一个切断；**
> - **若干客户端可能同时写数据库，互相覆盖彼此的变更；**
> - **一个客户端可能读到因为只被部分更新而讲不通的数据；**
> - **客户端之间的竞态条件可能造成令人惊讶的 bug。**
>
> 为了可靠，一个系统必须处理这些故障并确保它们不会导致整个系统的灾难性失效。
> **几十年来，事务一直是简化这些问题的首选机制。一个事务把若干次读和写分组到一个逻辑单元：** 概念上，**事务中的所有读写被作为一次操作执行：要么整个事务成功（commit），要么失败（abort，rollback）。**
> **如果失败，应用可以安全地重试。有了事务，应用的错误处理变得简单得多**，因为它不需要担心**部分失效**（部分操作成功、部分失败的情形）。

> [!question] 要不要事务？（本章要回答的问题）
> - **不是每个应用都需要事务**，而且**有时候弱化或彻底放弃事务保证是有好处的**（例如为了更高的性能或更高的可用性）。**某些安全性质可以不用事务来达成。**
> - **怎么判断你是否需要事务？** 为了回答那个问题，我们**首先需要准确理解事务能提供什么样的安全保证，以及与之相关联的代价是什么。**
> - **虽然事务乍看之下直截了当，实际上有许多微妙但重要的细节在起作用。**
>
> **本章我们会考察大量可能出错的事情的例子，并探索数据库用来防范那些问题的算法。我们会在并发控制这个领域讲得特别深**，讨论各种可能发生的竞态条件，以及数据库如何实现 **read committed、snapshot isolation** 和 **serializability** 这些隔离级别。
> **本章对单机数据库和分布式数据库都适用；第 8 章我们会把讨论聚焦在只在分布式系统中出现的那些特殊挑战上。**

#### 7.1 The Slippery Concept of a Transaction（p222）

> [!note] 历史的讽刺
> - **今天几乎所有关系数据库、以及一些非关系数据库，都支持事务。它们大多数遵循 1975 年 IBM System R（第一个 SQL 数据库）引入的风格** [1, 2, 3]。**尽管某些实现细节变了，整体思想在 40 年里几乎没变：MySQL、PostgreSQL、Oracle、SQL Server 等的事务支持与 System R 的惊人地相似。**
> - **在 2000 年代后期，非关系（NoSQL）数据库开始流行。它们试图通过提供新的数据模型选择（第 2 章）、以及默认自带复制（第 5 章）和分区（第 6 章）来改进关系数据库的现状。事务是这场运动的主要牺牲品**：**这一代新数据库中的许多彻底放弃了事务，或者重新定义这个词，用它来描述一套比此前理解弱得多的保证** [4]。
> - **随着围绕这批新分布式数据库的炒作，出现了一个流行信念：事务是可扩展性的对立面，任何大规模系统都必须放弃事务以维持好的性能和高的可用性** [5, 6]。
> - **另一方面，事务性保证有时被数据库厂商呈现为『严肃应用』处理『有价值数据』的必需条件。两种观点都是纯粹的夸张。**
>
> **真相没那么简单：就像每一个技术设计选择一样，事务有优点也有局限。** 为了理解那些权衡，让我们深入**事务能提供的那些保证的细节**——**既包括正常运作时，也包括各种极端（但现实的）情形。**

##### 7.1.1 The Meaning of ACID（p223）

- **事务提供的安全保证通常由著名的缩写 ACID 描述，它代表 Atomicity、Consistency、Isolation 和 Durability。**
- **它由 Theo Härder 和 Andreas Reuter 在 1983 年造出** [7]，**目的是为数据库中的容错机制建立精确的术语。**
- > [!warning] 严厉评价（必考）
> **然而实践中，一个数据库对 ACID 的实现并不等于另一个的实现。** 例如，**正如我们将看到的，围绕 isolation 的含义有大量歧义** [8]。**高层思想是合理的，但魔鬼在细节里。**
> **今天，当一个系统声称自己「ACID compliant」时，你实际上能期待什么保证是不清楚的。ACID 不幸地已经基本上变成了一个营销术语。**
>
> **（不满足 ACID 标准的系统有时被称为 BASE，代表 Basically Available、Soft state 和 Eventual consistency** [9]。**这比 ACID 的定义还要含糊。BASE 唯一说得通的定义似乎就是「不是 ACID」，也就是说它几乎可以指任何你想的意思。）**

让我们深挖 atomicity、consistency、isolation 和 durability 的定义，因为这将让我们细化我们对事务的理解。

###### Atomicity（p223）

- **一般地，atomic 指的是不能被拆分成更小部分的东西。这个词在计算的不同分支里含义相似但微妙地不同。**
- 例：**在多线程编程中，如果一个线程执行一个原子操作，那意味着不存在另一个线程能看到该操作半成品结果的可能。系统只能处在该操作之前或之后的状态，而不能处于某种中间状态。**
- > [!warning] 必考区分：ACID 的 atomicity **不是关于并发的**
> **相比之下，在 ACID 的语境里，原子性与并发无关。它并不描述若干进程同时试图访问同一份数据时会发生什么**，**因为那被字母 I（isololation）覆盖了**（见 "Isolation" p225）。
>
> **ACID atomicity 描述的是：如果一个客户端想做若干次写，但在其中一些写被处理完后发生了故障，会发生什么** —— 例如 **进程崩溃、网络连接中断、磁盘变满，或某个完整性约束被违反。**
> **如果这些写被分组到一个原子事务里，而这个事务由于故障无法完成（提交），那么这个事务被中止，数据库必须丢弃或撤销它在该事务中到目前为止所做的任何写。**
>
> **没有原子性，如果在做多处修改的过程中途发生错误，很难知道哪些修改已经生效、哪些没有。应用可以重试，但那冒着把同一个变更做两次的风险，导致重复或不正确的数据。**
> **原子性简化了这个问题：如果一个事务被中止了，应用可以确定它没有改动任何东西，所以它可以被安全地重试。**
>
> **在出错时中止一个事务、并让该事务的所有写被丢弃的能力，是 ACID atomicity 的决定性特征。也许 abortability（可中止性）本来会比 atomicity 是个更好的词，但我们将沿用 atomicity，因为那是通常的用词。**

###### Consistency（p224）

> [!warning] 「consistency」这个词被可怕地重载了 —— 至少四种含义
> 1. **第 5 章：副本一致性（replica consistency）**，以及异步复制系统中出现的**最终一致性**（见 "Problems with Replication Lag" p161）。
> 2. **一致性哈希（consistent hashing）**：某些系统用于再平衡的一种分区方法（见 "Consistent Hashing" p204）。
> 3. **CAP 定理（第 9 章）**：**这个词被用来指线性一致性（linearizability）**（见 "Linearizability" p324）。
> 4. **ACID 语境：一致性指「数据库处于一种好状态」这一应用特有的概念。**
>
> **同一个词被用于至少四种不同含义，这很不幸。**

**ACID 一致性的思想**：**你对你的数据有某些必须始终为真的陈述（invariants，不变量）** —— 例如，**在一个会计系统里，所有账户上的贷方和借方必须始终平衡。**
**如果一个事务起始于一个根据这些不变量有效的数据库，并且该事务期间的写都保持了这种有效性，那么你可以确信这些不变量始终被满足。**

> [!note] 关键：C 是应用的属性，不是数据库的
> **然而，这种一致性思想依赖于应用对不变量的概念，并且定义事务正确性以保持一致性是应用的责任。**
> **这不是数据库能保证的事情：如果你写入违反你不变量的坏数据，数据库无法阻止你。**
> **（某些特定种类的不变量可以被数据库检查，例如用外键约束或唯一约束。然而，一般而言，是应用定义了什么数据有效或无效 —— 数据库只是存储它。）**
>
> **原子性、隔离性和持久性是数据库的属性，而一致性（在 ACID 的意义上）是应用的属性。**
> **应用可以依赖数据库的原子性和隔离性属性来达成一致性，但这不由数据库单独决定。因此，字母 C 其实不属于 ACID。**
>
> 注 i：**Joe Hellerstein 评论说，ACID 中的 C 在 Härder 和 Reuter 的论文 [7] 里是「被扔进去好让缩写成立的」，当时并不被认为重要。**

###### Isolation（p225）

- **大多数数据库被若干客户端同时访问。如果它们在读写数据库的不同部分，那没问题；但如果它们在访问相同的数据库记录，你就会撞上并发问题（竞态条件）。**
- 图 7-1 是这类问题的一个简单例子。**假设有两个客户端同时在递增一个存储在数据库中的计数器。每个客户端需要读当前值、加 1、并把新值写回**（假设数据库没有内置的 increment 操作）。**在图 7-1 中，计数器本应从 42 增到 44，因为发生了两次递增，但由于竞态条件它实际上只到了 43。**

> [!info] 建议复习原书图表：第 225 页 - 图 7-1
> 一句话概括：两个客户端并发递增同一个计数器，各自基于读到的旧值写回，导致第二次递增覆盖第一次；
> 核心结论：**这是最简单的 read-modify-write 竞态，也是后来「lost update」一节的主角。**

> [!note] ACID isolation 的定义
> **ACID 意义上的隔离性意味着：并发执行的事务彼此隔离 —— 它们不能互相踩脚。**
> **经典的数据库教科书把隔离性形式化为 serializability（可串行化），这意味着每个事务可以假装它是整个数据库上运行的唯一事务。**
> **数据库确保当这些事务提交时，结果与它们串行（一个接一个）执行的结果相同，即使现实中它们可能是并发执行的** [10]。

> [!warning] 实务中的现实
> **然而，实践中很少使用可串行化隔离，因为它带来性能惩罚。某些流行的数据库，比如 Oracle 11g，甚至没有实现它。**
> **在 Oracle 里有一个叫 "serializable" 的隔离级别，但它实际上实现的是 snapshot isolation（快照隔离），那是一个比可串行化更弱的保证** [8, 11]。
> 我们会在 "Weak Isolation Levels" p233 探索快照隔离和其他形式的隔离。

###### Durability（p226）

- **数据库系统的目的是提供一个安全的地方存放数据，而不必担心丢失它。**
- **持久性是这样一个承诺：一旦一个事务成功提交，它写入的任何数据都不会被遗忘，即使有硬件故障或数据库崩溃。**
- **在单机数据库中，持久性通常意味着数据已经被写到非易失存储，如硬盘或 SSD。它通常还涉及一个 write-ahead log 或类似物**（见 "Making B-trees reliable" p82），**以便磁盘上的数据结构损坏时能够恢复。**
- **在一个复制的数据库中，持久性可能意味着数据已被成功复制到若干数量的节点。为了提供一个持久性保证，数据库必须等到这些写或复制完成之后才把一个事务报告为成功提交。**
- **正如我们在 "Reliability" p6 讨论的，完美的持久性并不存在：如果你所有的硬盘和所有备份同时被毁，显然你的数据库没办法救你。**

###### Replication and Durability（p227）

- **历史上，持久性意味着写到一个归档磁带。然后它被理解为写到磁盘或 SSD。更近期，它已被适配成意味着复制。**
- **哪种实现更好？真相是，没有什么是完美的：**

| 风险 | 说明 |
|---|---|
| **单机即使不掉数据也会不可访问** | **如果你写到磁盘而机器挂了，即使你的数据没丢，在你要么修好机器、要么把磁盘转移到另一台机器之前，它是不可访问的。复制过的系统可以保持可用。** |
| **correlated fault（相关故障）** | **一次停电、或一个在特定输入上让每个节点崩溃的 bug，可能一次性把所有副本都打倒**（见 "Reliability" p6），**从而丢失任何只在内存中的数据。因此，写磁盘对内存数据库仍然是切题的。** |
| **异步复制时 leader 失效** | **在一个异步复制的系统中，当 leader 变得不可用时，最近的写可能丢失**（见 "Handling Node Outages" p156）。 |
| **SSD 断电时的承诺失效** | **当电源被突然切断时，SSD 已被证明有时会违反它们本应提供的保证：甚至 fsync 也不被保证能正常工作** [12]。**磁盘固件可能有 bug，就像任何其他种类的软件一样** [13, 14]。 |
| **存储引擎与文件系统的微妙交互** | **可能导致难以追踪的 bug，并可能使磁盘上的文件在崩溃后被损坏** [15, 16]。 |
| **静默的数据腐坏** | **磁盘上的数据可能逐渐腐坏而不被检测** [17]。**如果数据已经腐坏了一段时间，副本和最近的备份也可能腐坏。这种情况下，你需要尝试从一份历史备份恢复数据。** |
| **SSD 坏块的实测比例** | **一项 SSD 研究发现，在头四年的运行中，30% 到 80% 的驱动器会出现至少一个坏块** [18]。**机械硬盘的坏扇区率更低，但完全失效的比例比 SSD 高。** |
| **SSD 掉电后的数据保持** | **如果一个 SSD 与电源断开，它可能在几周之内开始丢数据，取决于温度** [19]。 |

> [!note] 结论
> **实践中，没有任何一种单一技术能提供绝对保证。只存在各种降低风险的手段，包括写磁盘、复制到远程机器、以及备份 —— 而且它们可以也应该被组合使用。**
> **一如既往，带着一份健康的怀疑去看任何理论上的「保证」是明智的。**

##### 7.1.2 Single-Object and Multi-Object Operations（p228）

**回顾**：**在 ACID 里，原子性和隔离性描述的是：如果一个客户端在同一个事务里做若干次写，数据库应该做什么：**

| 保证 | 定义 |
|---|---|
| **Atomicity** | **如果在一串写的中途发生错误，这个事务应该被中止，并且到那一刻为止所做的写应该被丢弃。换句话说，数据库通过给出一个全有或全无的保证，把你从不得操心部分失效中解救出来。** |
| **Isolation** | **并发运行的事务不应该互相干扰。例如，如果一个事务做了若干次写，那么另一个事务应该看到这些写的全部或全部都不看到，而不是某个子集。** |

> [!note] 这些定义假设你**想一次修改若干个对象（行、文档、记录）**。如果需要让若干份数据保持同步，**这种多对象事务是经常被需要的**。

**图 7-2 的例子（邮件应用）**：为了显示一个用户的未读消息数，你可以查询类似：

```sql
SELECT COUNT(*) FROM emails WHERE recipient_id = 2 AND unread_flag = true
```

**然而，如果邮件很多，你可能会发现这个查询太慢，于是决定把未读消息的数量存在一个单独的字段里**（一种反规范化）。**现在，每当一封新消息进来，你还必须递增那个未读计数器；每当一条消息被标记为已读，你还必须递减那个未读计数器。**

> [!info] 建议复习原书图表：第 228 页 - 图 7-2 / 第 229 页 - 图 7-3
> 图 7-2 是「违反隔离性」：一个事务读到另一个事务未提交的写（脏读）——邮箱列表显示有一封未读邮件，但计数器显示 0 封未读，因为计数器的递增还没发生。
> 图 7-3 是「需要原子性」：过程中途出错会以诗歌式的方式让邮箱内容与未读计数器失去同步；在原子事务中，如果对计数器的更新失败，事务被中止，插入的邮件也被回滚。
> 核心结论：**隔离性保证「看到全部或全无」，原子性保证「出错时全部撤销」。**

> [!note] 注 ii 的补充
> **可以说，一个邮件应用里不正确的计数器不是一个特别关键的问题。换个说法，把它想成一个客户的账户余额而不是未读计数器，把一笔支付交易而不是一封邮件。**

**事务边界怎么定？**
- **多对象事务需要某种确定哪些读写属于同一个事务的方式。**
- **在关系数据库中，这通常基于客户端与数据库服务器的 TCP 连接来做到：在某个特定连接上，处在 `BEGIN TRANSACTION` 和 `COMMIT` 语句之间的一切都被视为同一个事务的一部分。**
- 注 iii：**这并不理想。如果 TCP 连接被中断，这个事务必须被中止。如果这个中断发生在客户端已请求提交之后、但在服务器确认提交发生之前，客户端不知道这个事务是否已被提交。为了解决这个问题，一个事务管理器可以用一个不绑定在某个特定 TCP 连接上的唯一事务标识符来把操作分组。** 我们会在 "The End-to-End Argument for Databases" p516 回到这个话题。

###### Single-object writes（p230）

**原子性和隔离性也适用于单个对象正被改变时。** 例如：想象你正在把一个 **20 KB 的 JSON 文档**写进数据库：

| 问题 | 情形 |
|---|---|
| 网络中途断 | **如果前 10 KB 已经发出后网络连接被中断，数据库会存下那 10 KB 无法解析的 JSON 片段吗？** |
| 掉电 | **如果数据库覆写磁盘上前一个值的过程中电源掉了，你会不会最终得到一个旧值和新值被拼接在一起的结果？** |
| 并发读 | **如果另一个客户端在这个写进行中读那份文档，它会看到一个部分更新过的值吗？** |

> [!note] 存储引擎的普遍做法
> **那些问题会令人难以置信地困惑，所以存储引擎几乎普遍地致力于在一个单节点上的单个对象（如一个键值对）的层面提供原子性和隔离性。**
> - **原子性可以用一个 log 实现，用于崩溃恢复**（见 "Making B-trees reliable" p82）；
> - **隔离性可以用每个对象上的一把锁实现**（**在任何时刻只允许一个线程访问一个对象**）。

**更复杂的单对象原子操作**
- **某些数据库也提供更复杂的原子操作，例如一个 increment 操作，它让我们不再需要图 7-1 那样的 read-modify-write 循环。同样流行的是 compare-and-set 操作，它只允许在某个值没有被别人并发改变过的情况下做一次写**（见 "Compare-and-set" p245）。
- 注 iv：**严格来说，atomic increment 这个术语是在多线程编程的意义上使用 atomic 这个词的。在 ACID 的语境里，它其实应该被称为 isolated 或 serializable increment。但那就有点吹毛求疵了。**

> [!warning] 营销术语警告
> **这些单对象操作是有用的，因为它们能在若干客户端同时试着写同一个对象时防止丢失更新**（见 "Preventing Lost Updates" p242）。
> **然而，它们不是通常意义上的事务。compare-and-set 和其他单对象操作出于营销目的被称为「lightweight transactions（轻量级事务）」甚至「ACID」** [20, 21, 22]，**但那种术语是有误导性的。事务通常被理解为一种把多个对象上的多个操作分组到一个执行单元的机制。**

###### The need for multi-object transactions（p230）

> [!note] 为什么还需要多对象事务
> **许多分布式数据存储放弃了多对象事务，因为它们难以跨分区实现，而且在需要非常高可用性或性能的某些场景中会碍事。**
> **然而，并没有什么从根本上阻止分布式数据库中的事务**，我们会在第 9 章讨论分布式事务的实现。
>
> **但我们到底需不需要多对象事务？只用键值数据模型和单对象操作能不能实现任何应用？**
> **确实存在一些用例，在其中单对象的插入、更新和删除就足够了。然而在许多其他情形下，需要对若干不同对象的写进行协调：**
>
> 1. **在关系数据模型中，一张表里的一行常常有一个指向另一张表中一行的外键引用。**（类似地，**在一个类图的数据模型中，一个顶点有到其他顶点的边。**）**多对象事务让你能确保这些引用保持有效：当插入若干条互相引用的记录时，外键必须正确且最新，否则数据就变得没有意义。**
> 2. **在文档数据模型中，需要一起更新的那些字段常常在同一个文档里，而文档被当作单个对象** —— **更新单个文档时不需要多对象事务。然而，缺乏 join 功能的文档数据库也鼓励反规范化**（见 "Relational Versus Document Databases Today" p38）。**当反规范化的信息需要被更新时，就像图 7-2 的例子里那样，你需要一次更新若干份文档。事务在这种情形下很有用，用于防止反规范化的数据失去同步。**
> 3. **在有二级索引的数据库中（几乎除了纯键值存储以外的一切），每次你改变一个值时索引也需要被更新。从事务的角度看，这些索引是不同的数据库对象：例如，没有事务隔离，一条记录可能出现在某个索引里而不出现在另一个里**，因为对第二个索引的更新还没发生。
>
> **这样的应用仍然可以不用事务来实现。然而，没有原子性，错误处理会复杂得多；而缺乏隔离性会造成并发问题。** 我们会在 "Weak Isolation Levels" p233 讨论那些，并在第 12 章探索替代方案。

###### Handling errors and aborts（p231）

> [!note] 事务的关键特性
> **事务的一个关键特性是：如果发生了错误，它可以被中止并被安全地重试。**
> **ACID 数据库正是基于这个哲学：如果数据库面临违反其原子性、隔离性或持久性保证的危险，它宁愿彻底放弃这个事务，也不允许它保持半成品状态。**

> [!warning] 但并非所有系统都遵循这个哲学
> **特别地，带无主复制的数据存储**（见 "Leaderless Replication" p177）**更多地在一种「尽力而为」的基础上运作**，可以概括为：**「数据库会做它能做到的尽量多的事，如果它撞上一个错误，它不会撤销它已经做过的事」** —— 所以**从错误中恢复是应用的责任。**

**错误必然会发生，但许多软件开发者更愿意只想象「顺利路径」而不是错误处理的错综复杂。**
例：**流行的对象关系映射（ORM）框架，如 Rails 的 ActiveRecord 和 Django，不重试被中止的事务** —— **这个错误通常导致一个异常沿调用栈冒泡上去，于是任何用户输入都被丢弃，用户得到一个错误消息。**
**这很可惜，因为中止的全部意义就在于使安全的重试成为可能。**

> [!warning] 重试中止事务虽简单有效，但并不完美（5 条限制，必考）
> 1. **如果这个事务实际上成功了，但正当服务器试图向客户端确认成功提交时网络失败了**（于是客户端认为它失败了），**那么重试这个事务会导致它被执行两次 —— 除非你有一个额外的应用级去重机制。**
> 2. **如果错误是由于过载，重试这个事务会让问题更糟而不是更好。** 为了避免这种反馈循环，**你可以限制重试次数、使用指数退避（exponential backoff）、并把与过载相关的错误区别于其他错误处理**（如果可能的话）。
> 3. **只有在瞬时错误（transient errors）之后重试才值得** —— 例如**由于死锁、隔离性违反、临时网络中断和 failover**；**在一个永久错误（permanent error，例如约束违反）之后重试是没有意义的。**
> 4. **如果这个事务在数据库之外也有副作用，即使事务被中止那些副作用仍可能发生。** 例：**如果你正在发一封邮件，你不会希望每次重试事务时都再发一次邮件。如果你想确保若干不同系统要么一起提交要么一起中止，**两阶段提交**可以帮忙**（我们会在 "Atomic Commit and Two-Phase Commit (2PC)" p354 讨论这个）。
> 5. **如果客户端进程在重试的过程中失败了，它试图写入数据库的任何数据都会丢失。**

#### 7.2 Weak Isolation Levels（p233）

- **如果两个事务不触碰相同的数据，它们可以安全地并行运行，因为谁都不依赖对方。**
- **并发问题（竞态条件）只在一个事务读取正被另一个事务并发修改的数据时进入画面，或者在两个事务试图同时修改同一份数据时。**
- **并发 bug 很难通过测试发现，因为这种 bug 只在你的时序不走运时才被触发。这种时序问题可能极罕发生，而且通常难以复现。**
- **并发也极难推理**，尤其是**在一个大型应用里，你未必知道哪些其他代码正在访问数据库**。
- **开发一个只处理单个用户的应用已经够难了；有许多并发用户则让它难上加难，因为任何一份数据都可能在任何时刻意外改变。**

> [!note] 为什么需要隔离级别
> **出于这个理由，数据库长久以来试图通过提供 transaction isolation（事务隔离）来把并发问题对应用开发者隐藏起来。**
> **理论上，隔离应该让你的生活更容易**：**它让你假装没有并发在发生**：**可串行化隔离意味着数据库保证事务的效果与它们串行运行（即一次一个，没有任何并发）相同。**
>
> **然而实践中，隔离不幸不那么简单。可串行化隔离有性能代价，而许多数据库不想付那个价钱** [8]。
> **因此系统常常使用较弱的隔离级别，它们防范某些并发问题，但不是全部。那些隔离级别更难理解，而且可能导致微妙的 bug，但它们在实践中仍然被使用** [23]。

> [!warning] 这不是理论问题
> **由弱事务隔离引起的并发 bug 不只是理论问题。它们已经造成了重大的金钱损失** [24, 25]、**引来了财务审计员的调查** [26]、**并导致客户数据被损坏** [27]。
> **对这类问题曝光的一个流行评论是「如果你在处理金融数据，就用 ACID 数据库！」—— 但那没抓到点。即使是许多流行的关系数据库系统（它们通常被认为是「ACID」的）也使用弱隔离**，所以它们不一定能够防止这些 bug 的发生。
>
> **与其盲目依赖工具，我们需要对存在的并发问题种类、以及如何防范它们建立起良好的理解。然后我们才能用手边的工具构建可靠且正确的应用。**

**本节的安排**：我们会看几个实践中使用的**弱（不可串行化）隔离级别**，并详细讨论**哪些竞态条件会、哪些不会发生**，以便你能决定什么级别适合你的应用。做完那个之后，我们会在 "Serializability" p251 详细讨论可串行化。
注 v：**有些数据库支持一个甚至更弱的隔离级别叫 read uncommitted。它防止脏写，但不防止脏读。**
我们的隔离级别讨论是非形式化的，用例子。**如果你想要严谨的定义和其性质的分析，可以在学术文献中找到** [28, 29, 30]。

##### 7.2.1 Read Committed（p234）

**最基本的事务隔离级别是 read committed。** 它作**两个保证**：
1. **当从数据库读时，你只会看到已提交的数据（没有脏读，no dirty reads）。**
2. **当向数据库写时，你只会覆写已提交的数据（没有脏写，no dirty writes）。**

###### No dirty reads（p234）

设想一个事务已经把一些数据写进数据库，但这个事务还没有提交或中止。**另一个事务能看到那些未提交的数据吗？如果能，那就叫脏读（dirty read）** [2]。

**运行在 read committed 隔离级别的事务必须防止脏读。** 这意味着**一个事务的任何写只有在该事务提交时才变得对别人可见**（并且**然后它的所有写一次性变得可见**）。图 7-4 说明了这一点：**用户 1 已把 x 设为 3，但当用户 1 还没提交时，用户 2 的 get x 仍然返回旧值 2。**

> [!info] 建议复习原书图表：第 234 页 - 图 7-4
> 一句话概括：user 1 把 x 改成 3 但未提交，user 2 的 get x 仍返回旧值 2；提交后 user 2 才看到 3；
> 核心结论：**防脏读的实现不是加读锁，而是「同时记住旧已提交值与新未提交值」。**

**为什么要防止脏读？**
1. **如果一个事务需要更新若干对象，脏读意味着另一个事务可能看到其中某些更新而没看到其他的。** 例：**在图 7-2 里，用户看到了新的未读邮件但没看到更新后的计数器。这是对那封邮件的脏读。看到一个部分更新状态中的数据库会让用户困惑，并可能导致其他事务做出不正确的决定。**
2. **如果一个事务中止了，它所做任何写都需要被回滚**（就像图 7-3 里那样）。**如果数据库允许脏读，那意味着一个事务可能看到后来被回滚的数据** —— 即**从未真正提交进数据库的数据。推理其后果很快会变得令人抓狂。**

###### No dirty writes（p235）

如果两个事务同时试图更新数据库中的同一个对象会怎样？**我们不知道这些写会按什么顺序发生，但我们通常假定较晚的那个写覆写较早的那个写。**
**然而，如果那个较早的写属于一个尚未提交的事务，于是较晚的写覆写了一个未提交的值，会怎样？这叫脏写（dirty write）** [28]。**运行在 read committed 隔离级别的事务必须防止脏写，通常是把第二个写延迟到第一个写的事务已提交或中止为止。**

**通过防止脏写，这个隔离级别避免了某些种类的并发问题：**

| 场景 | 说明 |
|---|---|
| **多对象更新的坏结果** | 考虑图 7-5，它展示一个二手车销售网站，Alice 和 Bob 同时试图买同一辆车。买一辆车需要两次数据库写：网站上的车源需要被更新以反映买家，且销售发票需要被发给买家。**在图 7-5 的例子里，这辆车卖给了 Bob（因为他对 listings 表做了那个获胜的更新），但发票发给了 Alice（因为她对 invoices 表做了那个获胜的更新）。Read committed 防止这种事故。** |
| **不阻止计数器竞态** | **然而，read committed 并不阻止图 7-1 中两个计数器递增之间的竞态条件。在这种情况下，第二个写发生在第一个事务已提交之后，所以它不是脏写。它仍然是不正确的，但出于不同的理由** —— 我们会在 "Preventing Lost Updates" p242 讨论如何使这样的计数器递增变得安全。 |

> [!info] 建议复习原书图表：第 235 页 - 图 7-5
> 一句话概括：Alice/Bob 各自交错更新 listings 与 invoices 两个对象，最终「车归 Bob，发票给 Alice」；
> 核心结论：**脏写把不同事务的写混在一起，导致外键/关联对象之间错配——read committed 通过行锁消除脏写。**

###### Implementing read committed（p236）

- **Read committed 是一个非常流行的隔离级别。它是 Oracle 11g、PostgreSQL、SQL Server 2012、MemSQL 和许多其他数据库中的默认设置** [8]。
- **最常见地，数据库用行级锁防止脏写：当一个事务想修改某个特定对象（行或文档）时，它必须先获取那个对象上的锁。然后它必须持有那把锁直到该事务被提交或中止。任何给定对象在任何时候只能有一个事务持有锁；如果另一个事务想写同一个对象，它必须等到第一个事务提交或中止之后才能获取锁并继续。这种加锁由数据库在 read committed 模式（或更强的隔离级别）下自动完成。**

> [!note] 如何防止脏读：为什么「读也加锁」不行
> **我们如何防止脏读？一种选项是用同一把锁，并要求任何想读一个对象的事务短暂地获取锁，然后在读完之后立即释放它。**
> **这会确保：在一个对象带有一个脏的、未提交的值期间不可能发生一次读**（因为在那段时间锁会被做了那个写的事务持有）。
>
> **然而，这种要求读锁的做法在实践中不太好用**，因为：**一个长时间运行的写事务可以强制许多只读事务等待，直到那个长时间运行的事务完成。这损害只读事务的响应时间，对可运维性也不好：应用某一处的变慢，可能因为等待锁而在应用完全不同的另一处产生连锁效应。**
>
> **出于这个理由，大多数数据库用图 7-4 所示的方法来防止脏读：对每一个被写的对象，数据库同时记住旧的已提交值和由当前持有写锁的事务所设的新值。当那个事务正在进行时，任何其他读那个对象的事务就简单地被给予旧值。只有当那个新值被提交时，事务们才切换到读那个新值。**

> [!tip] 注 vi：谁还在用读锁实现 read committed
> **在写作本书时，使用读锁来实现 read committed 隔离的主流数据库只有 IBM DB2，以及配置为 `read_committed_snapshot=off` 的 Microsoft SQL Server** [23, 36]。

##### 7.2.2 Snapshot Isolation and Repeatable Read（p237）

> [!question] read committed 表面上似乎够用了？
> **如果你肤浅地看 read committed 隔离，你会被原谅认为它做了事务需要做的每一件事**：**它允许中止（原子性所需）、它防止读到事务不完整的结果、它防止并发的写被混在一起。**
> **确实，那些是有用的特性，而且比你能从一个根本没有事务的系统得到的保证强得多。**
> **然而，在使用这个隔离级别时，仍然有大量的方式会让你撞上并发 bug。**

**图 7-6 的例子（read skew）**

> [!info] 建议复习原书图表：第 237 页 - 图 7-6
> 一句话概括：Alice 有两个各 $500 的账户，一个事务把 $100 从一个账户转到另一个；她恰好在这个时刻查看余额，于是看到一个尚未到账的 $500 和一个已经转出的 $400；
> 核心结论：**这是 read skew（读偏斜）：她在同一个「事务」里看到了数据库处于不同时间点的两个部分。**

**具体数字**：**假设 Alice 在银行有 $1,000 存款，分在两个账户里各 $500。现在一个事务把 $100 从她的一个账户转到另一个。如果她不幸恰好在那个事务正被处理的同时查看她的账户余额列表，她可能先看到一个款项到账前的账户余额（$500），再看到另一个已经转出款项后的账户（新的余额是 $400）。对 Alice 来说，现在看起来她两个账户里总共只有 $900 —— 似乎 $100 凭空消失了。**

> [!note] 定义：nonrepeatable read / read skew
> **这个异常叫 nonrepeatable read（不可重复读）或 read skew（读偏斜）：如果 Alice 在事务结束时再读一次 account 1 的余额，她会看到一个与她前一次查询中不同的值（$600）。**
> **Read skew 在 read committed 隔离下被认为是可以接受的：Alice 看到的那些账户余额在她读它们的那个时刻确实都是已提交的。**
>
> > [!warning] skew 也超载了
> > **skew 这个术语不幸也是重载的**：我们之前在**「带有热点的不平衡负载」**的意义上使用它（见 "Skewed Workloads and Relieving Hot Spots" p205），**而这里它意味着时序异常。**

**临时不一致不能被容忍的三类场景**

| 场景 | 说明 |
|---|---|
| **Backups（备份）** | **做一次备份需要制作整个数据库的一份拷贝，在一个大数据库上可能要花好几个小时。在备份进程运行期间，写会持续被做进数据库。因此你可能最终得到：备份的某些部分包含较旧版本的数据，而其他部分包含较新的版本。如果你需要从这样一份备份恢复，那些不一致（比如凭空消失的钱）就变成永久的了。** |
| **Analytic queries and integrity checks（分析查询与完整性检查）** | **有时你可能想跑一个扫描数据库很大一部分的查询。这类查询在分析中很常见**（见 "Transaction Processing or Analytics?" p90），**或者可能是周期性的完整性检查（检查一切是否正常，监控数据腐坏）的一部分。如果这类查询观察到数据库在不同时间点的不同部分，它们很可能返回毫无意义的结果。** |

**Snapshot isolation 作为解法**
> [!note] **Snapshot isolation（快照隔离）** [28] 是这个问题最常见的解法。
> **其思想是：每个事务都从数据库的一个一致快照（consistent snapshot）中读 —— 也就是说，该事务看到的是在事务开始时数据库中已提交的所有数据。即使数据随后被另一个事务改变了，每个事务也只看到那个特定时间点的旧数据。**
>
> **快照隔离对长时间运行的只读查询如备份和分析是一大福音。如果你正在执行的查询的同时其操作对象的数据正在变化，就很难推理那个查询的含义。当一个事务能看到被冻结在某个特定时间点的一个一致的数据库快照时，事情就好理解多了。**
>
> **快照隔离是一个流行特性：PostgreSQL、带 InnoDB 存储引擎的 MySQL、Oracle、SQL Server 等都支持它** [23, 31, 32]。

###### Implementing snapshot isolation（p239）

- **和 read committed 隔离一样，快照隔离的实现通常使用写锁来防止脏写**（见 "Implementing read committed" p236），**这意味着一个做写的事务可以阻塞另一个写同一对象的事务。然而，读不需要任何锁。**
- > [!note] 从性能的角度看，快照隔离的一条关键原则是：**readers never block writers，writers never block readers（读者从不阻塞写者，写者从不阻塞读者）**。
> **这让数据库能在一个一致快照上处理长时间运行的读查询的同时，正常地处理写，而两者之间没有任何锁竞争。**

**MVCC**

> [!note] 为了实现快照隔离，数据库使用了我们在图 7-4 中为防止脏读所见机制的泛化。数据库必须潜在地保有一个对象的若干个不同已提交版本，因为各个进行中的事务可能需要看到数据库在不同时间点的状态。因为并排地维护一个对象的多个版本，这项技术被称为 multi-version concurrency control（**MVCC**，多版本并发控制）。**
>
> **如果一个数据库只需要提供 read committed 隔离而不需要快照隔离，那么保有一个对象的两个版本就够了：已提交版本，和被覆写但尚未提交的版本。然而，支持快照隔离的存储引擎通常对其 read committed 隔离级别也使用 MVCC。一种典型的做法是：read committed 为每个查询使用一个独立的快照，而快照隔离为整个事务使用同一个快照。**

**PostgreSQL 的实现（图 7-7）** [31]（其他实现类似）：
- **当一个事务被启动时，它被赋予一个唯一的、总是递增的 transaction ID（txid）。** 注 vii：**准确地说，事务 ID 是 32 位整数，所以在大约 40 亿个事务之后会溢出。PostgreSQL 的 vacuum 进程执行清理，确保溢出不影响数据。**
- **每当一个事务向数据库写任何东西，它所写的数据都被标上写者的 transaction ID。**
- **表中的每一行有一个 `created_by` 字段，包含把这一行插入该表的事务的 ID。此外，每一行有一个 `deleted_by` 字段，初始为空。**
- **如果一个事务删除一行，那一行并不真的从数据库中被删除，而是通过把 `deleted_by` 字段设为请求删除的那个事务的 ID 来标记为删除。在之后某个时刻，当可以确定没有任何事务还能访问那份已删数据时，数据库中的一个垃圾回收进程就会移除任何被标记删除的行并释放它们的空间。**
- **一次更新在内部被翻译成一次删除加一次创建。** 例：**在图 7-7 中，事务 13 从账户 2 扣了 $100，把余额从 $500 变成 $400。accounts 表现在实际上为账户 2 包含两行：一行余额 $500 的被事务 13 标记为删除，一行余额 $400 的由事务 13 创建。**

> [!info] 建议复习原书图表：第 239 页 - 图 7-7
> 一句话概括：PostgreSQL 用 `created_by` / `deleted_by` 事务 ID 实现多版本对象；
> 核心结论：**一次 update = 一次 delete + 一次 create；通过可见性规则而不是加锁来呈现一致快照。**

###### Visibility rules for observing a consistent snapshot（p240）

**当一个事务从数据库读时，transaction ID 被用来决定哪些对象它能看到、哪些不可见。通过仔细定义可见性规则，数据库可以向应用呈现数据库的一个一致快照。** 工作方式如下：

1. **在每个事务开始时，数据库列出当时所有正在进行（尚未提交或中止）的其他事务。那些事务所做的任何写都被忽略，即使那些事务随后提交了。**
2. **任何被中止事务所做的写都被忽略。**
3. **任何由带有更大 transaction ID 的事务（即那些在当前事务开始之后才开始的事务）所做的写都被忽略，无论那些事务是否已提交。**
4. **所有其他写对应用的查询是可见的。**

> [!note] 另一种等价表述
> **换句话说，一个对象在下述两个条件都为真时是可见的：**
> - **在读者事务开始的时候，创建该对象的那个事务已经提交了；**
> - **该对象没有被标记为删除，或者如果被标记了，那么请求删除的那个事务在读者事务开始时尚未提交。**
>
> **在图 7-7 中，当事务 12 读账户 2 时，它看到 $500 的余额，因为 $500 余额那次删除是由事务 13 做的（根据规则 3，事务 12 不能看到由事务 13 做的删除），而 $400 余额的创建还不可见（根据同一条规则）。**

**代价**：**一个长时间运行的事务可能长时间持续使用一个快照，继续读那些（从其他事务的角度看）早已被覆写或删除的值。通过从不原地更新值、而是每次一个值被改变时创建一个新版本，数据库能在只带来很小开销的情况下提供一个一致快照。**

###### Indexes and snapshot isolation（p241）

> [!question] 索引在多版本数据库里怎么工作？
> **一种选项是让索引简单地指向一个对象的所有版本，并要求一个索引查询过滤掉任何对当前事务不可见的对象版本。当垃圾回收移除那些不再对任何事务可见的旧对象版本时，相应的索引条目也可以被移除。**
>
> **实践中，许多实现细节决定了多版本并发控制的性能。例如，PostgreSQL 有若干优化，用于在同一个对象的不同版本能装进同一个 page 时避免索引更新** [31]。

**另一种做法 —— append-only / copy-on-write B-tree**（**CouchDB、Datomic 和 LMDB** 使用）：
- **尽管它们也用 B-tree**（见 "B-Trees" p79），**但它们使用一种 append-only/copy-on-write 变体：更新时并不覆写这棵树的页，而是为每一个被修改的页创建一份新的拷贝。父页、一直到树的根，都被拷贝并更新以指向它们子页的新版本。任何没有被一次写影响的页不需要被拷贝，并保持不可变** [33, 34, 35]。
- **有了 append-only B-tree，每一次写事务（或一批事务）创建一个新的 B-tree 根，而某个特定的根就是数据库在它被创建的那个时间点的一个一致快照。不需要基于 transaction ID 过滤对象，因为后续的写不能修改一棵已有的 B-tree；它们只能创建新的树根。**
- **然而，这种方法也需要一个后台进程做 compaction 和垃圾回收。**

###### Repeatable read and naming confusion（p242）

> [!warning] 命名混乱（必考）
> **快照隔离是一个有用的隔离级别，尤其对只读事务。然而，许多实现它的数据库用不同的名字称呼它：在 Oracle 中它被称为 serializable，在 PostgreSQL 和 MySQL 中它被称为 repeatable read** [23]。
>
> **造成这种命名混乱的原因是：SQL 标准没有快照隔离这个概念**，因为**该标准基于 System R 在 1975 年对隔离级别的定义** [2]，**而快照隔离当时还没被发明出来。相反，它定义了 repeatable read，后者表面上看起来与快照隔离相似。**
> **PostgreSQL 和 MySQL 把它们的快照隔离级别称为 repeatable read，因为它满足该标准的要求，于是它们可以宣称符合标准。**
>
> **不幸的是，SQL 标准对隔离级别的定义是有缺陷的 —— 它是含糊的、不精确的，并且不像一个标准应该的那样实现无关** [28]。**即使若干数据库实现了 repeatable read，它们实际提供的保证也有很大差异，尽管表面上都是标准化的** [23]。
> **研究文献中已有 repeatable read 的一个形式化定义** [29, 30]，**但大多数实现并不满足那个形式化定义。而更绝的是，IBM DB2 使用 "repeatable read" 来指可串行化** [8]。
>
> **结果是，没有人真的知道 repeatable read 是什么意思。**

##### 7.2.3 Preventing Lost Updates（p242）

> [!note] 转向写-写冲突
> **我们到目前为止讨论的 read committed 和快照隔离级别，主要讲的是在存在并发写的情况下，一个只读事务能看到什么的保证。我们基本上忽略了两个事务并发写的问题 —— 我们只讨论了脏写**（见 "No dirty writes" p235）**，那是一种可能发生的特定类型的写-写冲突。**
>
> **在并发写的事务之间还可能发生若干其他种有意思的冲突。其中最有名的是 lost update problem（丢失更新问题），图 7-1 用两个并发计数器递增的例子说明了它。**
> 注 viii：**虽然相当复杂，把编辑一个文本文档表达成一串原子变更是可能的。见 "Automatic Conflict Resolution" p174 的一些指引。**

**什么时候会发生丢失更新**：**如果一个应用从数据库读某个值、修改它、并把修改后的值写回（一次 read-modify-write 循环）。如果两个事务并发地做这件事，其中一次修改可能丢失，因为第二个写不包含第一次修改。**（**我们有时说较晚的写 clobber 了较早的写。**）

**这个模式发生在各种不同的场景**：

| 场景 | read-modify-write 的内容 |
|---|---|
| **递增一个计数器或更新一个账户余额** | 需要读当前值、计算新值、并把更新后的值写回 |
| **对一个复杂值做局部修改** | 例如向一个 JSON 文档里的一个 list 添加一个元素（需要解析文档、做修改、并把修改后的文档写回） |
| **两个用户同时编辑一个 wiki 页面** | 每个用户通过把整个页面内容发给服务器来保存他们的变更，覆写数据库中当前已有的内容 |

**因为这是个如此常见的问题，人们开发了各种各样的解法。**

###### Atomic write operations（p243）

> [!note] 首选方案
> **许多数据库提供原子更新操作，它们让我们不必在应用代码中实现 read-modify-write 循环。如果你的代码能用这些操作来表达，它们通常是最好的解法。**
> 例：**下面这条指令在大多数关系数据库中是并发安全的：**
> ```sql
> UPDATE counters SET value = value + 1 WHERE key = 'foo';
> ```
> **类似地，MongoDB 这样的文档数据库提供了对 JSON 文档的一部分做局部修改的原子操作，Redis 提供了修改优先队列这类数据结构的原子操作。**
> **并非所有的写都能轻易用原子操作来表达** —— 例如，**对一个 wiki 页面的更新涉及任意的文本编辑** —— **但在能使用原子操作的场合，它们通常是最佳选择。**

**实现**：**原子操作通常通过在读对象时取一把排他锁来实现，以便在该次更新被应用之前没有其他事务能读它。这项技术有时被称为 cursor stability** [36, 37]。**另一种选项是干脆强迫所有原子操作在单个线程上执行。**

> [!warning] ORM 陷阱
> **不幸的是，对象关系映射框架很容易让你意外写出执行不安全的 read-modify-write 循环的代码，而不是使用数据库提供的原子操作** [38]。**如果你知道自己在做什么，那不是问题，但它可能成为难以通过测试发现的微妙 bug 的一个来源。**

###### Explicit locking（p244）

**另一种防止丢失更新的选项（如果数据库内置的原子操作不能提供所需功能）是让应用显式锁定它准备更新的那些对象。然后应用可以执行一次 read-modify-write 循环，而如果任何其他事务试图并发地读同一个对象，它被迫等待直到第一次 read-modify-write 循环完成。**

例：考虑一个多人游戏，其中若干玩家可以同时移动同一个棋子。**在这种情况下，一个原子操作可能不够，因为这个应用还需要确保一个玩家的移动符合游戏规则，而那涉及一些你无法合理地实现为数据库查询的逻辑。** 相反，**你可以用一把锁来防止两个玩家同时移动同一个棋子**，如 Example 7-1 所示。

**Example 7-1（p244）：显式锁行以防止丢失更新**

```sql
BEGIN TRANSACTION;
SELECT * FROM figures
  WHERE name = 'robot' AND game_id = 222
  FOR UPDATE;

-- Check whether move is valid, then update the position
-- of the piece that was returned by the previous SELECT.
UPDATE figures SET position = 'c4' WHERE id = 1234;
COMMIT;
```

**`FOR UPDATE` 子句指示数据库对这个查询返回的所有行加锁。**

> [!warning] 评价
> **这行得通，但要把它做对，你需要仔细思考你的应用逻辑。很容易忘掉在代码某个地方加上一把必要的锁，从而引入一个竞态条件。**

###### Automatically detecting lost updates（p245）

> [!note] 另一种思路
> **原子操作和锁是通过强迫 read-modify-write 循环串行发生来防止丢失更新的。一种替代方案是允许它们并行执行，并且如果事务管理器检测到一个丢失更新，就中止该事务并强迫它重试它的 read-modify-write 循环。**
>
> **这种做法的一个优点是：数据库可以结合快照隔离高效地执行这项检查。**
>
> | 数据库 / 隔离级别 | 是否自动检测丢失更新 |
> |---|---|
> | **PostgreSQL 的 repeatable read** | **自动检测** |
> | **Oracle 的 serializable** | **自动检测** |
> | **SQL Server 的 snapshot isolation** | **自动检测** |
> | **MySQL/InnoDB 的 repeatable read** | **不检测** [23] |
>
> **有些作者** [28, 30] **主张：一个数据库必须防止丢失更新才有资格被称为提供快照隔离，因此在这个定义下 MySQL 并不提供快照隔离。**

> [!tip] 为什么这是好特性
> **丢失更新检测是一个很好的特性，因为它不要求应用代码使用任何特殊的数据库特性** —— **你可能忘了用一把锁或一个原子操作从而引入一个 bug，但丢失更新检测是自动发生的，因此更不容易出错。**

###### Compare-and-set（p245）

- **在不提供事务的数据库中，你有时会发现一个原子的 compare-and-set 操作**（前面在 "Single-object writes" p230 提到过）。**这个操作的目的是通过只允许「自你上次读它以来该值没有被改变过」时才发生一次更新，来避免丢失更新。**
- **如果当前值与你此前读到的值不匹配，这次更新没有效果，read-modify-write 循环必须被重试。**

例：为了防止两个用户并发更新同一个 wiki 页面，你可能尝试这样，期待只有在页面内容自用户开始编辑以来没有被改变过的情况下更新才会发生：

```sql
-- This may or may not be safe, depending on the database implementation
UPDATE wiki_pages SET content = 'new content'
  WHERE id = 1234 AND content = 'old content';
```

**如果内容已经改变而不再匹配 'old content'，这次更新将没有效果**，所以**你需要检查这次更新是否生效，必要时重试。**

> [!warning] 易错点
> **然而，如果数据库允许这个 WHERE 子句从一个旧的快照读，这条语句可能并不能防止丢失更新**，因为**即使一个并发的写正在发生，这个条件也可能为真。在依赖它之前，请检查你的数据库的 compare-and-set 操作是否是安全的。**

###### Conflict resolution and replication（p245）

> [!note] 复制到另一个维度
> **在复制的数据库中（第 5 章），防止丢失更新呈现另一个维度：由于它们在多个节点上都有数据的副本，并且数据可能在不同节点上被并发修改，因此需要采取一些额外的步骤来防止丢失更新。**
>
> - **锁和 compare-and-set 操作假定存在单一的最新数据副本。然而，带多主或无主复制的数据库通常允许若干个写并发发生并异步复制它们，因此它们不能保证存在单一的最新数据副本。因此，基于锁或 compare-and-set 的技术在这种语境下不适用。**（我们会在 "Linearizability" p324 更详细地回访这个问题。）
> - **相反，正如我们在 "Detecting Concurrent Writes" p184 讨论的，这类复制数据库中的一种常见做法是：允许并发写产生一个值的若干冲突版本（也称为 siblings），并使用应用代码或特殊数据结构在事后解决和合并这些版本。**
>
> **可交换的原子操作**（commutative atomic operations）**在复制语境下可以很好地工作** —— 例：**递增一个计数器或向一个集合添加一个元素是可交换的操作。** 这正是 **Riak 2.0 datatypes 背后的思想，它防止跨副本的丢失更新。当一个值被不同客户端并发更新时，Riak 以这样一种方式自动合并这些更新，使得没有更新被丢失** [39]。
>
> > [!warning] **另一方面，last write wins (LWW) 冲突解决方法容易发生丢失更新**，正如我们在 "Last write wins (discarding concurrent writes)" p186 讨论的。**不幸的是，LWW 是许多复制数据库中的默认设置。**

##### 7.2.4 Write Skew and Phantoms（p246）

> [!abstract] 转向更微妙的冲突
> 在前面几节我们看到了**脏写和丢失更新**，这是不同事务并发试图写同样对象时可能发生的两种竞态条件。**为了避免数据损坏，那些竞态条件需要被防止** —— **由数据库自动防止，或由保险手段如使用锁或原子写操作来防止。**
> **然而，那并不是并发写之间可能发生的潜在竞态条件清单的终点。在本节我们会看到一些更微妙的冲突例子。**

**开篇例子：医生值班管理**
- 你正在写一个应用让医生管理他们在医院的值班（on-call）班次。**医院通常尽量在任何时候都有若干医生值班，但它绝对必须至少有 1 名医生值班。医生可以放弃他们的班次（例如如果他们自己也病了），前提是在那个班次里至少有 1 名同事仍然值班** [40, 41]。
- 现在设想 **Alice 和 Bob 是某个特定班次的两名值班医生。两人都感到不适，于是他们都决定申请休假。不幸的是，他们几乎在同一时刻点击了离开值班的按钮。接下来发生的事如图 7-8 所示。**

> [!info] 建议复习原书图表：第 246 页 - 图 7-8
> 一句话概括：Alice 和 Bob 各自在同一个快照里看到「有 2 名医生值班」，于是各自都把自己下线；
> 核心结论：**两个事务更新的是两个不同的对象，因此既不是脏写也不是丢失更新——这是 write skew。**

**完整过程**：**在每个事务中，你的应用首先检查当前是否有两名或更多医生值班；如果是，它就假定一名医生离开值班是安全的。由于数据库使用快照隔离，两个检查都返回 2，于是两个事务都继续到下一阶段。Alice 更新她自己的记录把自己从值班中去掉，Bob 同样更新他自己的记录。两个事务都提交，现在没有任何医生值班了。「至少有 1 名医生值班」这一要求被违反了。**

###### Characterizing write skew（p247）

> [!note] 定义
> **这个异常叫 write skew（写偏斜）** [28]。**它既不是脏写也不是丢失更新，因为这两个事务正在更新两个不同的对象**（分别是 Alice 的和 Bob 的值班记录）。
> **这里发生冲突不那么明显，但它绝对是一个竞态条件：如果这两个事务一个接一个地运行，第二个医生就会被阻止离开值班。这种异常行为只有在事务并发运行时才可能发生。**
>
> **你可以把 write skew 看作 lost update 问题的一种推广：如果两个事务读同样的对象，然后更新其中某些对象（不同的事务可能更新不同的对象），就可能发生 write skew。在不同事务更新同一个对象的特殊情形下，你会得到脏写或丢失更新异常（取决于时序）。**

> [!warning] write skew 的可用手段远比 lost update 少（必考）
> 我们看到有各种不同方式防止丢失更新。对于 write skew，我们的选项更受限制：
> 1. **原子单对象操作帮不上忙**，因为涉及多个对象。
> 2. **你在某些快照隔离实现中能找到的丢失更新自动检测也不幸帮不上忙：write skew 不是在 PostgreSQL 的 repeatable read、MySQL/InnoDB 的 repeatable read、Oracle 的 serializable、或 SQL Server 的快照隔离级别中被自动检测的** [23]。**自动防止 write skew 需要真正的可串行化隔离**（见 "Serializability" p251）。
> 3. **某些数据库允许你配置约束，然后由数据库强制执行**（例如唯一性、外键约束、或对某个特定值的限制）。**然而，为了规定「至少有 1 名医生必须值班」，你需要一个涉及多个对象的约束。大多数数据库没有对这类约束的内建支持，但你可能可以用触发器或物化视图来实现它们，取决于具体数据库** [42]。
> 4. **如果你不能使用可串行化隔离级别，这种情况下次优的选项大概是为事务所依赖的那些行显式加锁。** 在医生例子中，你可以写类似下面这样：

```sql
BEGIN TRANSACTION;
SELECT * FROM doctors
  WHERE on_call = true
  AND shift_id = 1234 FOR UPDATE;

UPDATE doctors
  SET on_call = false
  WHERE name = 'Alice'
  AND shift_id = 1234;
COMMIT;
```

**和以前一样，`FOR UPDATE` 告诉数据库对这个查询返回的所有行加锁。**
注 ix：**在 PostgreSQL 中你可以用 range types 更优雅地做到这点，但它们在别的数据库里没有被广泛支持。**

###### More examples of write skew（p249）

> [!note] **Write skew 乍看可能是个深奥的问题，但一旦你知道它，你可能就会注意到它能发生的更多情形。**

| 场景 | 说明 |
|---|---|
| **Meeting room booking system（会议室预订系统）** | 你想强制「同一时间同一个会议室不能有两个预订」[43]。**当有人想预订时，你先检查有没有冲突的预订**（即同一房间、时间范围重叠的预订）**，如果没找到，你就创建这个会议**（见 Example 7-2）。**不幸的是，快照隔离并不阻止另一个用户并发插入一个冲突的会议。为了保证你不会遇到排期冲突，你再次需要可串行化隔离。** |
| **Multiplayer game（多人游戏）** | **在 Example 7-1 里，我们用一把锁防止丢失更新**（即确保两个玩家不能同时移动同一个棋子）。**然而，那把锁并不阻止玩家把两个不同的棋子移到棋盘上的同一位置，或者可能做出某种其他的违反游戏规则的移动。取决于你强制的是哪一类规则，你可能可以用一个唯一约束，否则你就容易受到 write skew 攻击。** |
| **Claiming a username（抢占用户名）** | 在一个每个用户有唯一用户名的网站上，**两个用户可能在同一时刻试着用同一个用户名创建账号。你可能用一个事务检查这个名字是否已被占用，如果没有就用那个名字创建账号。然而就像前面的例子，那在快照隔离下不安全。幸运的是，一个唯一约束在这里是一个简单的解法**（**试图注册这个用户名的第二个事务会因为违反约束而被中止**）。 |
| **Preventing double-spending（防止双重支付）** | **一个允许用户花钱或花积分的服务需要检查一个用户不会花超过他所有的钱。你可能通过向用户账户插入一条试探性的消费条目、列出账户中的所有条目、并检查总和为正来实现** [44]。**有了 write skew，可能发生这样的事：两条消费条目被并发插入，它们合起来导致余额变成负数，但两个事务都没有注意到另一个。** |

**Example 7-2（p249）：会议室预订系统试图避免双重预订（在快照隔离下不安全）**

```sql
BEGIN TRANSACTION;

-- Check for any existing bookings that overlap with the period of noon-1pm
SELECT COUNT(*) FROM bookings
  WHERE room_id = 123 AND
    end_time > '2015-01-01 12:00' AND start_time < '2015-01-01 13:00';

-- If the previous query returned zero:
INSERT INTO bookings
  (room_id, start_time, end_time, user_id)
  VALUES (123, '2015-01-01 12:00', '2015-01-01 13:00', 666);

COMMIT;
```

###### Phantoms causing write skew（p250）

**所有这些例子遵循一个相似的模式：**

1. **一条 SELECT 查询通过搜索匹配某个搜索条件的行，来检查某个要求是否被满足**（至少有 2 名医生值班、那个房间在那个时间没有已有预订、棋盘上那个位置还没有另一个棋子、那个用户名还没有被占用、账户里还有钱）。
2. **根据第一个查询的结果，应用代码决定如何继续**（也许继续这个操作，也许向用户报告一个错误并中止）。
3. **如果应用决定继续，它对数据库做一次写（INSERT、UPDATE 或 DELETE）并提交事务。**

> [!warning] 关键洞察
> **这次写的效果改变了第 2 步那个决定的前提。换句话说，如果你在提交这次写之后重做第 1 步的那条 SELECT 查询，你会得到一个不同的结果**，因为**这次写改变了匹配那个搜索条件的行的集合**（现在少了一名医生值班、那个会议室现在在那个时间被预订了、棋盘上那个位置现在被移动过去的棋子占用了、那个用户名现在被占用了、账户里现在少了钱）。
>
> **这些步骤可能以不同的顺序发生。例如，你可以先做这次写，然后做那条 SELECT 查询，最后根据这次查询的结果决定是中止还是提交。**

**什么时候 SELECT FOR UPDATE 失灵？**
- **在医生值班的例子里，第 3 步中被修改的那一行是第 1 步返回的行之一**，所以**我们可以通过在第 1 步锁住那些行（`SELECT FOR UPDATE`）来让事务安全并避免 write skew。**
- **然而，其他四个例子不同：它们检查的是「不存在匹配某个搜索条件的行」，而这次写添加了一条匹配同一条件的行。如果第 1 步的查询不返回任何行，`SELECT FOR UPDATE` 就无法把锁挂到任何东西上。**

> [!note] 定义：phantom（幻读）
> **这种效应 —— 一个事务中的一次写改变了另一个事务中一次搜索查询的结果 —— 被称为 phantom（幻读）** [3]。
> **快照隔离在只读查询中避免幻读，但在我们讨论的这类读写事务中，幻读会导致特别棘手的 write skew 情形。**

###### Materializing conflicts（p251）

> [!note] 思路
> **如果幻读的问题在于没有我们可以挂锁的对象，也许我们可以在数据库里人为地引入一个锁对象？**
>
> 例：**在会议室预订的例子中，你可以想象创建一张「时间段 × 房间」的表。这张表中的每一行对应某个特定房间在某个特定时间段（比如 15 分钟）。你提前为所有房间和时间段的可能组合创建行**，例如未来六个月。
> **现在，一个想创建预订的事务可以锁定（`SELECT FOR UPDATE`）这张表中与被期望的房间和时间段对应的那些行。在它获得那些锁之后，它可以检查重叠的预订并像以前那样插入一个新的预订。**
> **注意这张额外的表并不被用来存储关于这次预订的信息 —— 它纯粹是一组锁的集合，被用来防止同一房间和时间范围上的预订被并发修改。**

> [!warning] 评价
> **这种方法叫 materializing conflicts（物化冲突），因为它把一个幻读变成数据库中存在的一组具体行上的一次锁冲突** [11]。
> **不幸的是，弄清楚如何物化冲突可能很难而且容易出错，而且让一个并发控制机制泄漏进应用数据模型是很难看的。**
> **出于这些理由，物化冲突应当在没有其他替代方案时才被当作最后手段。在大多数情况下，一个可串行化隔离级别要可取得多。**

#### 7.3 Serializability（p251）

> [!abstract] 为什么需要可串行化
> 本章我们看到了若干个容易发生竞态条件的事务的例子。**有些竞态条件被 read committed 和快照隔离级别防止了，有些没有。我们遇到了一些特别棘手的例子，涉及 write skew 和幻读。这是个令人沮丧的局面：**
> 1. **隔离级别难以理解，而且在不同数据库中实现得不一致**（例如，"repeatable read" 的含义差异显著）。
> 2. **如果你看你的应用代码，很难判断它在一个特定隔离级别下运行是否安全** —— 尤其在一个大型应用中，你可能并不知道所有可能并发发生的事情。
> 3. **没有好的工具帮助我们检测竞态条件。原则上静态分析可能有帮助** [26]，**但研究技术还没有进入实用的阶段。针对并发问题的测试很难，因为它们通常是不确定的 —— 问题只在你的时序不走运时才发生。**
>
> **这不是一个新问题 —— 自 1970 年代弱隔离级别被首次引入以来就一直是这样** [2]。**一直以来，研究者的答案都很简单：使用可串行化隔离！**

> [!note] 定义与疑问
> **可串行化隔离通常被视为最强的隔离级别。它保证：即使事务并行执行，最终结果与它们一个接一个串行执行、完全没有任何并发的结果相同。**
> **因此，数据库保证：如果这些事务各自单独运行时行为正确，它们并发运行时也继续正确** —— 换句话说，**数据库防止一切可能的竞态条件。**
>
> **但如果可串行化隔离比那一堆弱隔离级别好这么多，那为什么不是所有人都在用它？**
> **为了回答这个问题，我们需要看实现可串行化的各种选项，以及它们的性能如何。今天大多数提供可串行化的数据库使用下面三种技术之一**，我们在本章余下部分探索它们：
> 1. **按串行顺序字面地执行事务**（见 "Actual Serial Execution" p252）
> 2. **两阶段锁 Two-Phase Locking (2PL)**（见 "Two-Phase Locking (2PL)" p257），**几十年来它是唯一可行的选项**
> 3. **乐观并发控制技术，如可串行化快照隔离**（见 "Serializable Snapshot Isolation (SSI)" p261）
>
> **目前我们在单机数据库的语境中讨论这些技术；第 9 章我们会考察它们如何被推广到涉及分布式系统中多个节点的事务。**

##### 7.3.1 Actual Serial Execution（p252）

> [!note] 最简单的思路
> **避免并发问题的最简单方式是把并发彻底去除：一次只执行一个事务，按串行顺序，在单个线程上。**
> **通过这样做，我们完全绕过了检测和防止事务之间冲突的问题：由此得到的隔离按定义就是可串行化的。**

**历史的转变：为什么到 2007 年左右才被认为可行** [45]？
**如果多线程并发在之前 30 年里被认为对获得好性能是必需的，那么是什么变了从而让单线程执行成为可能？两个发展引起了这个重新思考：**

| 发展 | 说明 |
|---|---|
| **RAM 变便宜** | **RAM 便宜到对于许多用例现在可以把整个活动数据集保存在内存中**（见 "Keeping everything in memory" p88）。**当一个事务需要访问的所有数据都在内存里时，事务能比它们不得不等待数据从磁盘加载进来快得多地执行。** |
| **OLTP 事务通常很短** | **数据库设计者意识到 OLTP 事务通常很短，只做少量读写**（见 "Transaction Processing or Analytics?" p90）。**相比之下，长时间运行的分析查询通常是只读的，所以它们可以在串行执行循环之外、在一个一致快照上（使用快照隔离）运行。** |

> [!note] 实现者与实践结果
> **串行地执行事务这种做法在 VoltDB/H-Store、Redis 和 Datomic 中被实现** [46, 47, 48]。
> **一个为单线程执行而设计的系统有时能比一个支持并发的系统表现得更好，因为它可以避免加锁的协调开销。然而它的吞吐被限制在单个 CPU 核的吞吐。为了充分利用那个单线程，事务需要被以不同于传统形式的方式组织。**

###### Encapsulating transactions in stored procedures（p253）

**早期数据库的意图：一个数据库事务可以涵盖用户活动的整个流程。** 例：**订一张机票是一个多阶段过程**（搜索航线、票价和可用座位；决定行程；预订行程中每一段航班的座位；输入乘客详情；付款）。**数据库设计者认为，如果整个过程是一个事务从而能被原子地提交，那会很棒。**

> [!warning] 为什么那个愿景没实现
> **不幸的是，人类做决定和响应非常慢。如果一个数据库事务需要等待来自用户的输入，数据库就需要支持数量可能极其庞大的并发事务，其中大多数是空闲的。大多数数据库不能高效地做到这一点**，**所以几乎所有 OLTP 应用都通过在事务内避免交互式地等待用户来保持事务简短。在 Web 上，这意味着一个事务在同一个 HTTP 请求内被提交 —— 一个事务不跨多个请求。一个新的 HTTP 请求开始一个新的事务。**

> [!note] 交互式的遗留问题
> **即使人已经被移出了关键路径，事务仍然以一种交互式的客户端/服务器风格、一次一条语句地被执行。一个应用发出一个查询、读结果、也许根据第一个查询的结果发出另一个查询，如此类推。查询和结果在应用代码（跑在一台机器上）和数据库服务器（在另一台机器上）之间来回传送。**
> **在这种交互式的事务风格中，大量时间被花在应用与数据库之间的网络通信上。如果你禁止数据库中的并发、一次只处理一个事务，吞吐量会很糟糕，因为数据库会把大部分时间花在等待应用为当前事务发出下一条查询。在这类数据库中，为了获得合理的性能，必须并发处理多个事务。**
>
> **出于这个理由，带单线程串行事务处理的系统不允许交互式的多语句事务。相反，应用必须提前把整个事务代码作为一个 stored procedure 提交给数据库。这些做法之间的差别见图 7-9。只要一个事务所需要的所有数据都在内存中，这个存储过程就可以非常快地执行，无需等待任何网络或磁盘 I/O。**

> [!info] 建议复习原书图表：第 254 页 - 图 7-9
> 一句话概括：交互式事务（应用 ↔ 数据库来回多次往返）vs 存储过程（一次性提交整段事务代码）；
> 核心结论：**串行执行必须消灭「等待应用发起下一条语句」的时间，因此强制 stored procedure 形式。**

###### Pros and cons of stored procedures（p255）

**存储过程在关系数据库中已存在一段时间，并且自 1999 年起就是 SQL 标准（SQL/PSM）的一部分。它们获得了某种坏名声，出于各种原因：**

| 缺点 | 说明 |
|---|---|
| **方言割裂、生态贫乏** | **每个数据库厂商都有自己的存储过程语言**（**Oracle 有 PL/SQL，SQL Server 有 T-SQL，PostgreSQL 有 PL/pgSQL** 等）。**这些语言没能跟上通用编程语言的发展**，所以**从今天的眼光看它们相当丑陋和过时，而且它们缺少大多数编程语言都有的库生态。** |
| **难管理** | **跑在数据库里的代码难以管理：相比一个应用服务器，它更难调试、更难置于版本控制和部署、更棘手于测试，且难以与一个指标收集系统集成以做监控。** |
| **风险放大** | **一个数据库常常比一个应用服务器对性能敏感得多，因为单个数据库实例常常被许多应用服务器共享。数据库中一个写得糟糕的存储过程**（例如占用大量内存或 CPU 时间）**能引起比应用服务器中等价的糟糕代码多得多的麻烦。** |

> [!tip] 但是 —
> **然而，那些问题是可以被克服的。存储过程的现代实现已经放弃了 PL/SQL，转而使用现有的通用编程语言：VoltDB 用 Java 或 Groovy，Datomic 用 Java 或 Clojure，而 Redis 用 Lua。**
> **有了存储过程和内存中的数据，在一个单线程上执行所有事务变得可行。由于它们不需要等待 I/O，并且它们避免了其他并发控制机制的开销，它们能在单线程上达成相当好的吞吐。**
>
> **VoltDB 也把存储过程用于复制：它不是把一个事务的写从一个节点拷到另一个，而是在每个副本上执行同一个存储过程。因此 VoltDB 要求存储过程是确定性的**（在不同节点上运行时它们必须产生相同结果）。**例如，如果一个事务需要使用当前日期和时间，它必须通过特殊的确定性 API 来做。**

###### Partitioning（p255）

> [!note] 单线程的瓶颈与破局
> **串行执行所有事务让并发控制简单得多，但把数据库的事务吞吐限制在单台机器上一个 CPU 核的速度。只读事务可以在别处使用快照隔离执行，但对于写吞吐高的应用，这个单线程事务处理器可能成为一个严重的瓶颈。**
>
> **为了扩展到多个 CPU 核和多台机器，你可以潜在地分区你的数据**（第 6 章），**这在 VoltDB 中被支持。如果你能找到一种分区你的数据集的方式，使得每个事务只需要在单个分区内读写数据，那么每个分区就可以有自己独立运行的事务处理线程。这种情况下，你可以给每个 CPU 核它自己的分区，这就使你的事务吞吐能够随 CPU 核数线性扩展** [47]。
>
> **然而，对于任何需要访问多个分区的事务，数据库必须在它触及的所有分区之间协调这个事务。存储过程需要在所有分区之间以锁步的方式进行，以确保整个系统上的可串行化。**

> [!warning] 具体数字（必考）
> **由于跨分区事务有额外的协调开销，它们比单分区事务慢得多。**
> **VoltDB 报告的吞吐量约为每秒 1,000 次跨分区写**，**这比它的单分区吞吐低了几个数量级，而且不能通过增加更多机器来提高** [49]。
> **事务能否是单分区的，在很大程度上取决于应用所用数据的结构。简单的键值数据常常能被非常容易地分区，但带有多个二级索引的数据很可能需要大量跨分区协调**（见 "Partitioning and Secondary Indexes" p206）。

###### Summary of serial execution（p256）

> [!note] 串行执行的适用边界（四条）
> **在某些约束下，事务的串行执行已成为达成可串行化隔离的一种可行方式：**
> 1. **每个事务必须小而快**，因为**只要有一个慢事务就能让所有事务处理停滞。**
> 2. **它局限于活动数据集能装进内存的用例。很少被访问的数据可以被潜在地移到磁盘，但如果它需要在一个单线程事务中被访问，系统会变得非常慢。**
>    - 注 x：**如果一个事务需要访问不在内存中的数据，最好的解法可能是中止该事务，异步地把那份数据取进内存同时继续处理其他事务，然后在那份数据被加载后重启该事务。这种做法被称为 anti-caching**，正如 "Keeping everything in memory" p88 之前提到的。
> 3. **写吞吐必须低到足以在单个 CPU 核上处理，否则事务需要被分区而不需要跨分区协调。**
> 4. **跨分区事务是可能的，但对它们能被使用的程度有一个硬性上限。**

##### 7.3.2 Two-Phase Locking (2PL)（p257）

> [!note] 历史地位
> **大约 30 年间，数据库中只有一个被广泛使用的可串行化算法：**两阶段锁 two-phase locking (2PL)**。**
> 注 xi：**有时被称为 strong strict two-phase locking (SS2PL)，以区别于 2PL 的其他变体。**
>
> > [!warning] 2PL 不是 2PC（必考）
> > **注意：虽然两阶段锁（2PL）听起来与**两阶段提交**（2PC）非常相似，它们是完全不同的东西。** 我们会在第 9 章讨论 2PC。

**从脏写讲起**：我们之前看到锁常被用来防止脏写（见 "No dirty writes" p235）：**如果两个事务并发试图写同一个对象，这把锁确保第二个写者必须等到第一个完成它的事务（中止或提交）之后才能继续。**

> [!note] 2PL 的加强
> **两阶段锁类似，但把锁的要求做得多得多地更强。若干事务被允许并发读同一个对象，只要没有人在写它。但一旦任何人想写（修改或删除）一个对象，就需要排他访问：**
> - **如果事务 A 已经读过一个对象，而事务 B 想写那个对象，B 必须等到 A 提交或中止之后才能继续。**（**这确保 B 不能趁 A 不注意在背后改变那个对象。**）
> - **如果事务 A 已经写过一个对象，而事务 B 想读那个对象，B 必须等到 A 提交或中止之后才能继续。**（**在 2PL 下，像图 7-1 那样读一个对象的旧版本是不可接受的。**）
>
> **在 2PL 中，写者不只是阻塞其他写者；它们也阻塞读者，反之亦然。**
> **快照隔离的口号是「读者从不阻塞写者，写者从不阻塞读者」**（见 "Implementing snapshot isolation" p239）**，这抓住了快照隔离与两阶段锁之间的这个关键差别。**
> **另一方面，由于 2PL 提供可串行化，它防备我们前面讨论的所有竞态条件，包括丢失更新和 write skew。**

###### Implementation of two-phase locking（p257）

> [!note] 谁在用
> **2PL 被 MySQL (InnoDB) 和 SQL Server 的可串行化隔离级别使用，以及 DB2 的 repeatable read 隔离级别使用** [23, 36]。

**对读者和写者的阻塞通过在数据库中的每个对象上放一把锁来实现。这把锁可以处在 shared mode（共享模式）或 exclusive mode（排他模式）。这把锁被这样使用：**

| 情形 | 规则 |
|---|---|
| **读对象** | **如果一个事务想读一个对象，它必须首先以共享模式获取那把锁。若干事务被允许同时以共享模式持有该锁，但如果另一个事务已经在那个对象上有一把排他锁，这些事务必须等待。** |
| **写对象** | **如果一个事务想写一个对象，它必须首先以排他模式获取那把锁。没有其他事务可以同时持有那把锁（无论共享还是排他），所以如果那个对象上存在任何现有的锁，该事务必须等待。** |
| **先读后写** | **如果一个事务先读一个对象然后写它，它可以把它那把共享锁升级为排他锁。这次升级与直接获取一把排他锁的工作方式相同。** |
| **持有到事务结束** | **在一个事务获取了那把锁之后，它必须继续持有那把锁直到事务结束（提交或中止）。这就是「两阶段」这个名字的由来：第一个阶段（事务正在执行时）是锁被获取的时候，第二个阶段（在事务结束时）是所有的锁被释放的时候。** |

> [!warning] 死锁
> **由于有这么多锁在使用，很容易发生这样的事：事务 A 卡住等事务 B 释放它的锁，反之亦然。这种情况叫 deadlock（死锁）。**
> **数据库自动检测事务之间的死锁，并中止其中一个以便其他事务能取得进展。那个被中止的事务需要被应用重试。**

###### Performance of two-phase locking（p258）

> [!warning] 最大的缺点：性能
> **两阶段锁最大的缺点、以及为什么它自 1970 年代以来没有被所有人使用的理由，是性能：两阶段锁下事务吞吐和查询响应时间显著地比弱隔离下更差。**
> - **这部分是由于获取和释放所有这些锁的开销，但更重要地是由于并发度降低。**
> - **按设计，如果两个并发事务试图做任何可能以任何方式导致竞态条件的事，其中一个必须等待另一个完成。**
>
> **传统关系数据库不限制一个事务的持续时间，因为它们是为等待人类输入的交互式应用设计的。因此，当一个事务必须等待另一个时，对它可能要等多久没有任何限制。即使你确保你保持所有事务都很短，如果若干事务想访问同一个对象，一个队列也可能形成**，所以**一个事务可能必须等若干其他事务完成之后才能做任何事。**
>
> **出于这个理由，跑 2PL 的数据库可能有相当不稳定的延迟，而且如果负载中存在竞争，它们在高百分位数上可能非常慢**（见 "Describing Performance" p13）。**可能只需要一个慢事务，或一个访问大量数据并获取许多锁的事务，就能导致系统的其余部分陷于停顿。当需要稳健运行时，这种不稳定性是个问题。**

> [!note] 死锁频率
> **虽然死锁在基于锁的 read committed 隔离级别下也可能发生，但在 2PL 可串行化隔离下它们发生得频繁得多**（取决于你事务的访问模式）。**这可以是一个额外的性能问题：当一个事务因死锁被中止并被重试时，它需要把它的工作整个重做一遍。如果死锁频繁，这可能意味着显著的浪费劳动。**

###### Predicate locks（p259）

> [!note] 被略过的微妙而重要的细节
> 在前面关于锁的描述中，我们略过了一个微妙但重要的细节。**在 "Phantoms causing write skew" p250 我们讨论了幻读的问题** —— 即**一个事务改变了另一个事务的搜索查询的结果。一个带可串行化隔离的数据库必须防止幻读。**
>
> **在会议室预订的例子中，这意味着：如果一个事务已经搜索了某个房间在某个时间窗内的已有预订**（见 Example 7-2）**，另一个事务就不被允许并发插入或更新同一房间和同一时间范围内的另一个预订。**（**并发插入其他房间的预订、或同一房间在一个不影响所提议预订的不同时间的预订，是可以的。**）

**概念上，我们需要一把 predicate lock（谓词锁）** [3]。**它的工作方式与前面描述的共享/排他锁类似，但它不属于某个特定对象（例如表中的一行），而是属于所有匹配某个搜索条件的对象**，例如：

```sql
SELECT * FROM bookings
  WHERE room_id = 123 AND
    end_time   > '2018-01-01 12:00' AND
    start_time < '2018-01-01 13:00';
```

**一把谓词锁这样限制访问：**

| 情形 | 规则 |
|---|---|
| **读匹配某条件的对象** | **如果事务 A 想读匹配某个条件的对象，就像那条 SELECT 查询那样，它必须在那个查询的条件上获取一把共享模式的谓词锁。如果另一个事务 B 当前在任何一个匹配那些条件的对象上有一把排他锁，A 必须等 B 释放它的锁之后才被允许做它的查询。** |
| **插入/更新/删除任何对象** | **如果事务 A 想插入、更新或删除任何对象，它必须首先检查这个旧值或这个新值是否匹配任何现有的谓词锁。如果存在一个由事务 B 持有的匹配谓词锁，那么 A 必须等到 B 已提交或中止之后才能继续。** |

> [!note] 关键思想
> **这里的关键思想是：一把谓词锁甚至适用于数据库中尚不存在、但将来可能被添加的对象（幻读）。如果两阶段锁包含谓词锁，这个数据库就能防止一切形式的 write skew 和其他竞态条件，于是它的隔离就变得可串行化。**

###### Index-range locks（p260）

> [!warning] 谓词锁性能差
> **不幸的是，谓词锁性能不好：如果存在由活动事务持有的许多锁，检查匹配的锁会变得耗时。**
> **出于这个理由，大多数带 2PL 的数据库实际上实现的是 index-range locking（索引范围锁，也叫 next-key locking）**，**它是对谓词锁的一种简化近似** [41, 50]。

> [!note] 为什么「放大谓词」是安全的
> **通过让一个谓词匹配一个更大的对象集合来简化它是安全的。**
> 例：**如果你有一把针对「12 点到 1 点之间 room 123 的预订」的谓词锁，你可以通过锁定「room 123 在任何时间的预订」来近似它，或者你可以通过锁定「所有房间（不只是 room 123）在 12 点到 1 点之间的预订」来近似它。**
> **这是安全的，因为任何匹配原始谓词的写必定也匹配那些近似。**

**在房间预订数据库里**：**你大概会在 `room_id` 列上有一个索引，和/或在 `start_time` 和 `end_time` 上有索引**（否则前面那条查询在一个大数据库上会很慢）：
- **假设你的索引在 `room_id` 上，并且数据库使用这个索引来查找 room 123 的已有预订。现在数据库可以简单地把一把共享锁挂到这个索引条目上，表明一个事务已经搜索过 room 123 的预订。**
- **或者，如果数据库使用一个基于时间的索引来查找已有预订，它可以把一把共享锁挂到那个索引中一段范围的值上，表明一个事务已经搜索过与 2018 年 1 月 1 日 12 点到 1 点这个时间段重叠的预订。**

**无论哪种方式，搜索条件的一个近似被挂到了某个索引上。现在，如果另一个事务想为同一个房间和/或一个重叠的时间段插入、更新或删除一条预订，它就不得不更新索引的同一部分。在这样做的过程中，它会撞上那把共享锁，并会被迫等到那把锁被释放。**

> [!note] 评价
> **这对幻读和 write skew 提供了有效的保护。索引范围锁不像谓词锁那样精确**（**它们可能锁定比维持可串行化所严格必需的更大的一个对象范围**）**，但由于它们开销低得多，它们是一个不错的折中。**
> **如果没有合适的索引可以挂一个范围锁，数据库可以退化为在整个表上加一把共享锁。这对性能不好，因为它会阻止所有其他事务写这张表，但那是一个安全的退路。**

##### 7.3.3 Serializable Snapshot Isolation (SSI)（p261）

> [!abstract] 出发点
> **本章把数据库中的并发控制描绘成一幅凄凉的画面。**
> **一方面，我们有性能不好的可串行化实现（两阶段锁）或扩展性不好的实现（串行执行）。**
> **另一方面，我们有性能好但容易出现各种竞态条件（丢失更新、write skew、幻读等）的弱隔离级别。**
> **难道可串行化隔离与好的性能从根本上彼此对立吗？**
>
> **也许不是：一个叫 serializable snapshot isolation (SSI) 的算法非常有前途。它提供完全的可串行化，但相比快照隔离只有很小的性能损失。**
> **SSI 相当新：它在 2008 年首次被描述** [40]，**并且是 Michael Cahill 博士论文的主题** [51]。
>
> **今天 SSI 既被用于单机数据库**（**PostgreSQL 自 9.1 版以来的可串行化隔离级别** [41]）**也被用于分布式数据库**（**FoundationDB 使用一个类似的算法**）。**由于 SSI 相比其他并发控制机制还很年轻，它仍在实践中证明自己的性能，但它有可能快到足以在未来成为新的默认。**

###### Pessimistic versus optimistic concurrency control（p261）

| 类型 | 思路 | 代表 |
|---|---|---|
| **悲观（pessimistic）** | **两阶段锁是一种所谓的悲观并发控制机制：它基于这样的原则 —— 如果任何事情可能出错（由另一个事务持有的一把锁所指示），最好等到局面重新安全之后再做任何事。它就像多线程编程中用来保护数据结构的互斥（mutual exclusion）。** | **2PL** |
| **极端悲观** | **串行执行，在某种意义上，是悲观到了极致：它本质上等价于每个事务在该事务持续期间对整个数据库（或数据库的一个分区）持有一把排他锁。我们通过让每个事务执行得非常快来补偿这种悲观主义**，这样它只需要持有那把「锁」很短的时间。 | **串行执行** |
| **乐观（optimistic）** | **相比之下，可串行化快照隔离是一种乐观并发控制技术。在这个语境下，乐观意味着：如果发生了某种潜在危险的事情，不是阻塞，而是事务照样继续，希望一切最终会没事。当一个事务想提交时，数据库检查是否发生了什么坏事（即隔离是否被违反）；如果是，该事务被中止并且必须被重试。只有那些可串行化执行的事务才被允许提交。** | **SSI** |

> [!note] 乐观并发控制的取舍
> **乐观并发控制是一个老想法** [52]，**它的优缺点被争论了很长时间** [53]。
> - **它在高竞争（许多事务试图访问同样的对象）下表现糟糕**，因为这**导致很高比例的事务需要中止。如果系统已经接近它的最大吞吐，来自被重试事务的额外事务负载会让性能更差。**
> - **然而，如果有足够的空闲容量，并且事务之间的竞争不太高，乐观并发控制技术往往比悲观的那些表现更好。**
> - **竞争可以用可交换的原子操作来减少**：例如，**如果若干事务同时想递增一个计数器，这些递增按什么顺序被应用并不重要**（只要那个计数器不在同一个事务里被读），**所以这些并发递增可以全部被应用而不冲突。**

> [!note] SSI 的定位
> **正如名字所示，SSI 基于快照隔离** —— 即**一个事务内的所有读都从数据库的一个一致快照做出**（见 "Snapshot Isolation and Repeatable Read" p237）。**这是相比更早的乐观并发控制技术的主要差别。**
> **在快照隔离之上，SSI 增加了一个算法，用于检测写之间的串行化冲突并决定哪些事务要中止。**

###### Decisions based on an outdated premise（p262）

> [!note] 核心问题
> **当我们此前在快照隔离下讨论 write skew 时**（见 "Write Skew and Phantoms" p246）**，我们观察到一个反复出现的模式：一个事务从数据库读一些数据，检查这个查询的结果，并根据它看到的结果决定采取某个动作（写数据库）。**
> **然而，在快照隔离下，等到该事务想要提交时，来自原始查询的那个结果可能已经不再是最新的了，因为数据在期间可能已被修改。**
>
> **换句话说，这个事务正在基于一个前提（premise）采取行动**（一个在该事务开始时为真的事实，例如「当前有两名医生值班」）。**后来，当这个事务想提交时，原始数据可能已经改变 —— 这个前提可能不再为真。**

**关键推理**：**当应用发出一次查询时（例如「当前有多少医生值班？」），数据库并不知道应用逻辑会如何使用那次查询的结果。为了安全，数据库需要假定：查询结果的任何变化（那个前提）都意味着该事务中的那些写可能是无效的。**
**换句话说，该事务中的那些查询和那些写之间可能存在因果依赖。为了提供可串行化隔离，数据库必须检测「一个事务可能基于一个过时的前提采取了行动」的情形，并在那种情况下中止该事务。**

> [!question] 数据库如何知道一个查询结果是否可能已经变了？有两种情形需要考虑：
> 1. **Detecting reads of a stale MVCC object version（检测对一个陈旧 MVCC 对象版本的读）** —— **未提交的写发生在这次读之前。**
> 2. **Detecting writes that affect prior reads（检测影响此前那些读的写）** —— **这次写发生在这次读之后。**

###### Detecting stale MVCC reads（p263）

> [!note] 情形 1
> **回想：快照隔离通常是用多版本并发控制实现的（MVCC；见图 7-10）。当一个事务在一个 MVCC 数据库中从一个一致快照读时，它忽略那些由在快照被取时尚未提交的其他任何事务所做的写。**
> **在图 7-10 中，事务 43 看到 Alice 为 `on_call = true`，因为事务 42（它修改了 Alice 的值班状态）尚未提交。然而，等到事务 43 想提交时，事务 42 已经提交了。这意味着：在从那个一致快照读时被忽略的那个写现在已经生效了，而事务 43 的前提不再为真。**

> [!info] 建议复习原书图表：第 263 页 - 图 7-10
> 一句话概括：事务 43 从快照读到 Alice 值班（因为事务 42 未提交），但 43 要提交时 42 已提交；
> 核心结论：**SSI 在提交时才检查「被 MVCC 可见性规则忽略掉的那些写」是否已提交 —— 是则中止。**

**防控方法**：**为了防止这种异常，数据库需要跟踪：一个事务由于 MVCC 可见性规则而忽略了另一个事务的写，这件事是什么时候发生的。当该事务想提交时，数据库检查是否有任何被忽略的写现在已经提交了。如果是，该事务必须被中止。**

> [!question] 为什么要等到提交？为什么不在检测到陈旧读时立即中止事务 43？
> **答案（三条，必考）：**
> 1. **如果事务 43 是一个只读事务，它就不需要被中止**，因为不存在 write skew 的风险。
> 2. **在事务 43 做它的读的那一刻，数据库还不知道那个事务是否会在之后执行一个写。**
> 3. **而且，事务 42 可能还会中止，或者在事务 43 被提交时它可能仍未提交，所以那次读最终可能并没有是陈旧的。**
>
> **通过避免不必要的中止，SSI 保留了快照隔离对「从一个一致快照做长时间运行读」的支持。**

###### Detecting writes that affect prior reads（p264）

> [!note] 情形 2
> **第二种要考虑的情形是：另一个事务在一份数据被读过之后修改了它。这个情形在图 7-11 中被说明。**
>
> **在两阶段锁的语境中我们讨论了索引范围锁**（见 "Index-range locks" p260）**，它们允许数据库锁定对匹配某个搜索查询的所有行的访问**，例如 `WHERE shift_id = 1234`。**我们可以在这里使用一种类似的技术，只不过 SSI 锁不阻塞其他事务。**

**图 7-11 的运作方式**：
- **事务 42 和 43 都搜索 shift 1234 期间值班的医生。如果存在一个 `shift_id` 上的索引，数据库可以用索引条目 1234 来记录「事务 42 和 43 读过这份数据」这一事实。**（**如果没有索引，这个信息可以在表级别被跟踪。**）
- **这个信息只需要被保留一段时间：在一个事务已经结束（提交或中止）、并且所有并发事务都已经结束之后，数据库就可以忘记它读过什么数据。**
- **当一个事务向数据库写时，它必须在那些索引中查找最近读过被影响数据的任何其他事务。这个过程类似于在被影响的键范围上获取一把写锁，但不同于阻塞直到那些读者提交，这把锁充当的是一根 tripwire（绊线）：它只是通知那些事务：它们读过的那些数据可能不再是最新的了。**
- **在图 7-11 中，事务 43 通知事务 42 说它此前的读是过时的，反之亦然。事务 42 先提交，而且它成功了：尽管事务 43 的写影响了 42，但 43 还没有提交，所以那个写还没有生效。然而，当事务 43 想提交时，来自 42 的那个冲突写已经提交了，所以 43 必须中止。**

> [!info] 建议复习原书图表：第 264 页 - 图 7-11
> 一句话概括：两个事务读同一 `shift_id` 的索引条目，各自-write 后互相通知；先提交者赢，后提交者中止；
> 核心结论：**SSI 的索引条目是「绊线」而不是「阻塞锁」——读者不被阻塞，只在提交时被检查。**

###### Performance of serializable snapshot isolation（p265）

> [!note] 工程权衡
> **一如既往，许多工程细节决定一个算法在实践中运作得多好。**
> **例如，一个权衡是：事务的读和写被跟踪的粒度。如果数据库非常详细地跟踪每个事务的活动，它就能精确地知道哪些事务需要中止，但这种记账开销可能变得很大。较粗略的跟踪更快，但可能导致比严格必需的更多的事务被中止。**
> **在某些情形下，一个事务读到被另一个事务覆写过的信息是可以的：取决于还发生了什么，有时可以证明执行的结果尽管如此仍然是可串行化的。PostgreSQL 使用这一理论来减少不必要的中止** [11, 41]。

**与另外两种技术的比较**

| 对比对象 | SSI 的优势 |
|---|---|
| **与两阶段锁相比** | **最大的优势是：一个事务不需要阻塞等待由另一个事务持有的锁。就像在快照隔离下一样，写者不阻塞读者，反之亦然。这个设计原则让查询延迟可预测得多、变化小得多。特别地，只读查询可以在一个一致快照上运行而不需要任何锁，这对读密集负载非常有吸引力。** |
| **与串行执行相比** | **可串行化快照隔离不被限制在单个 CPU 核的吞吐上：FoundationDB 把串行化冲突的检测分布到多台机器上，使它能够扩展到非常高的吞吐。即使数据可能被分区到多台机器上，事务也可以在确保可串行化隔离的同时读写多个分区中的数据** [54]。 |

> [!warning] 中止率的边界条件
> **中止率显著影响 SSI 的整体性能。**
> **例如，一个长时间读和写数据的事务很可能撞上冲突并中止**，所以 **SSI 要求读写事务相当短**（**长时间运行的只读事务可能是可以的**）。
> **然而，SSI 大概比两阶段锁或串行执行对慢事务不那么敏感。**

#### 7.4 Summary（p266）

> [!abstract] 第 7 章要点收敛
> **事务是一个抽象层，它允许一个应用假装某些并发问题和某些种类的软硬件故障不存在。一大类错误被归约为一次简单的事务中止，而应用只需要再试一遍。**
>
> **本章我们看到了许多事务帮助防止的问题的例子。**
> **并非所有应用都易受所有那些问题的影响**：**一个访问模式非常简单的应用**（例如只读写单条记录）**，大概不用事务也能应付。**
> **然而，对于更复杂的访问模式，事务能极大地减少你需要考虑的潜在错误情形的数量。**
> **没有事务，各种错误场景（进程崩溃、网络中断、停电、磁盘满、意外的并发等）意味着数据可能以各种方式变得不一致。** 例：**反规范化的数据很容易与源数据失去同步。**
> **没有事务，推理复杂交互访问可能对数据库产生的影响变得非常困难。**

**六种竞态条件 / 异常（本章的核心清单）**

| 异常 | 定义 | 被什么防住 |
|---|---|---|
| **Dirty reads（脏读）** | **一个客户端在另一个客户端的写被提交之前读到它们。** | **read committed 隔离级别和更强的级别** |
| **Dirty writes（脏写）** | **一个客户端覆写了另一个客户端已经写入但尚未提交的数据。** | **几乎所有事务实现** |
| **Read skew / nonrepeatable reads（读偏斜 / 不可重复读）** | **一个客户端在不同的时间点看到数据库的不同部分。** | **最常见地用快照隔离防止**（**允许一个事务从一个时间点的一致快照读，通常用 **MVCC** 实现**） |
| **Lost updates（丢失更新）** | **两个客户端并发执行一次 read-modify-write 循环。其中一个覆写了另一个的写而没有纳入它的变更，于是数据丢失。** | **某些快照隔离实现自动防止**，**其他则需要手工加锁（`SELECT FOR UPDATE`）** |
| **Write skew（写偏斜）** | **一个事务读某个东西，基于它看到的值做出一个决定，并把这个决定写进数据库。然而，等到这个写被做出时，这个决定的前提已经不再为真。** | **只有可串行化隔离能防止这个异常** |
| **Phantom reads（幻读）** | **一个事务读匹配某个搜索条件的一些对象。另一个客户端做了一次影响那次搜索结果的写。** | **快照隔离防止直接的幻读；但在 write skew 语境下的幻读需要特殊处理，例如索引范围锁** |

**三种可串行化实现**

| 实现 | 说明 |
|---|---|
| **字面地按串行顺序执行事务** | **如果你能让每个事务执行得非常快，并且事务吞吐低到足以在单个 CPU 核上处理，这是一个简单而有效的选项。** |
| **两阶段锁 Two-phase locking** | **几十年来这是实现可串行化的标准方式，但许多应用因为其性能特征而避免使用它。** |
| **可串行化快照隔离 Serializable snapshot isolation (SSI)** | **一个相当新的算法，它避免了前两种做法的大部分缺点。它使用一种乐观的做法，允许事务不阻塞地进行。当一个事务想提交时，它被检查，并且如果这次执行不是可串行化的就被中止。** |

> [!tip] 收尾
> **本章的例子使用了一个关系数据模型。然而，正如我们在 "The need for multi-object transactions" p231 讨论的，事务是一个有价值的数据库特性，无论使用哪种数据模型。**
> **本章我们主要在一台机器上运行的数据库的语境中探索了这些思想和算法。分布式数据库中的事务开启了一整套新的困难挑战**，我们会在接下来两章讨论它们。

> [!question] 第 7 章自测
> 1. 为什么会说「如果 ACID compliant 不清楚」？BASE 的含义与其问题。
> 2. ACID atomicity 与多线程里 atomic 的区别；为什么作者说 abortability 是更好的词？
> 3. consistency 的 4 种含义；为什么说 C 其实不属于 ACID？
> 4. 图 7-1 为什么从 42 只到 43；ACID isolation 的形式化定义。
> 5. durability 在单机 vs 复制数据库中的含义；为什么「完美持久性不存在」（列出至少 5 条数据，含 SSD 坏块 30–80%、fsync 不可靠、SSD 掉电几周丢数据）。
> 6. 图 7-2 / 7-3 分别是违反什么。
> 7. 为什么需要多对象事务？（外键/反规范化/二级索引三条理由）
> 8. 重试被中止事务的 5 条限制；为什么 ORM 不重试是可惜的。
> 9. read committed 的两个保证；什么 ORM 陷阱会导致脏写。
> 10. 为什么「读也加锁」不被大多数数据库采用？主流例外是谁？
> 11. read skew 的具体数字（$1000 / $500 / $400 / $900）；哪三类场景不能容忍临时不一致。
> 12. MVCC 的口号是什么？PostgreSQL 图 7-7 的 created_by/deleted_by 机制；一次 update 内部等于什么。
> 13. 可见性规则的 4 条 + 等价的两条反述。
> 14. CouchDB/Datomic/LMDB 的 append-only/copy-on-write B-tree 相比 MVCC 的差别。
> 15. 「repeatable read」的命名混乱：Oracle / PostgreSQL / MySQL / DB2 各自指什么。
> 16. 丢失更新的 5 种解法；哪些快照隔离实现自动检测、哪些不（MySQL/InnoDB 不检测的结果是什么）。
> 17. compare-and-set 在什么条件下失效？为什么它在多主/无主复制下不适用？为什么可交换操作（计数器、集合加元素）在复制下可行？
> 18. write skew 与 lost update 的关系（推广）；为什么原子操作和自动检测都帮不上；物化冲突为什么应作为最后手段。
> 19. 幻读的定义；为什么 `SELECT FOR UPDATE` 在面对「检查不存在」的查询时无能为力。
> 20. 三种可串行化实现的适用边界：串行执行的 4 条限制 + VoltDB 每秒约 1,000 次跨分区写的数字。
> 21. 2PL 的 shared/exclusive 规则、锁升级、为什么叫 two-phase；为什么死锁更频繁。
> 22. 谓词锁 → 索引范围锁：为什么「放大谓词」是安全的；没有合适索引时退路是什么。
> 23. SSI 为什么是乐观的；两种检测机制（陈旧 MVCC 读 / 影响先前读的写）；为什么不在读到陈旧值时立即中止（3 条理由）。
> 24. SSI 相比 2PL、相比串行执行的两个优势。

---

### 第 8 章 The Trouble with Distributed Systems（p273）

> [!abstract] 本章主线
> 引语（Kyle Kingsbury，*Carly Rae Jepsen and the Perils of Network Partitions*，2013）：
> > 「Hey I just met you / The network's laggy / But here's my data / So store it maybe」
>
> **前面几章反复出现的主题就是「系统如何处理出错的情形」**：副本 failover（"Handling Node Outages" p156）、复制滞后（"Problems with Replication Lag" p161）、事务的并发控制（"Weak Isolation Levels" p233）。**随着我们理解真实系统中可能发生的各种边界情形，我们也就更善于处理它们。**
>
> **然而，尽管我们已经谈了很多故障，前面几章依然过于乐观了。现实更加黑暗。** 现在我们要**把悲观主义开到最大，并假设任何可能出错的东西都会出错**^注i^。
> > ^i^（有经验的系统运维会很乐意告诉你这是一个合理的假设。如果你客气地请求，他们可能会一边抚摸旧日战斗留下的伤疤，一边讲几个可怕的故事。）
>
> **在一台计算机上写程序，与在若干台通过网络相连的计算机上写软件，是完全不同的**——主要差别在于**有大量全新的、令人兴奋的出错方式** [1, 2]。本章我们要尝一尝实践中出现的问题，理解我们能依赖什么、不能依赖什么。

> [!question] 本章要回答的三组问题
> 1. **部分失效**：为什么分布式系统里「有的部件坏了、有的没坏」是最难缠的情形？（"Faults and Partial Failures" p274）
> 2. **不可靠的网络与时钟**：丢包、无限延迟、队列、时钟漂移/跳变/暂停到底会带来什么后果？（"Unreliable Networks" p277、"Unreliable Clocks" p287）
> 3. **知识与真相**：一个节点究竟能「知道」什么？多数派、**法定人数 quorum**、**fencing token**、**Byzantine 故障**、以及描述算法的**系统模型**（安全性质 vs 活性性质）。（"Knowledge, Truth, and Lies" p300）

> [!warning] 本章基调
> **本章是对分布式系统中各种可能出错的事情的彻底悲观而压抑的概览。** 这些问题的后果令人眩晕，所以我们还得学会**如何思考一个分布式系统的状态、如何对已经发生的事情进行推理**。
> **下一章（第 9 章）才转向解决方案**：那些被设计来应对本章全部问题的算法。

#### 8.1 Faults and Partial Failures（p274）

- **当你在单台计算机上写程序时，它的行为通常是相当可预测的：要么工作，要么不工作。** 有 bug 的软件偶尔让人觉得这台机器「今天心情不好」（通常重启就能解决），但那多半只是糟糕代码的后果。
- **并没有什么根本原因让单机软件必须是不稳定的**：当硬件正常工作时，同一个操作总是产生同一个结果（它是**确定性的**）。一旦硬件出问题（例如内存损坏、接头松动），后果通常是**整体系统失效**（kernel panic、蓝屏、启动失败）。一台装着好软件的计算机，**要么完全可用，要么彻底坏掉，而不是介于两者之间。**
- > [!tip] 关键设计取舍（理解本章的出发点）
> **这是计算机设计中的有意选择：如果内部发生故障，我们宁可让这台机器彻底崩溃，也不愿意它返回一个错误的结果，因为错误的结果很难对付、也很容易让人困惑。**
> **于是，计算机隐藏了它所依赖的那个模糊的物理现实，并呈现一个按数学完美性运作的理想化系统模型**——一条 CPU 指令总是做同样的事；写进内存或磁盘的数据保持完好、不会随机损坏。
> **这种「永远正确计算」的设计目标可以一直追溯到第一台数字计算机** [3]。
>
> **当你写运行在多台计算机上、由网络相连的软件时，情况根本性地不同了。在分布式系统里，我们不再运作于理想化的系统模型中——我们别无选择，只能直面物理世界的混乱。** 而在这个物理世界里，可能出错的事情范围之广令人惊叹，正如这段轶事所示 [4]：

> [!quote] Coda Hale 的运维实录（p274）
> 「在我有限的经验里，我处理过一个数据中心（DC）内的长时间 **网络分区**、PDU（配电单元）失效、交换机失效、整排机柜的意外断电循环、整个 DC 的主干网失效、整个 DC 的停电，以及**一位低血糖的司机把他的福特皮卡撞进了一个数据中心的暖通空调（HVAC）系统**。而我甚至都不是搞运维的。」

- > [!abstract] partial failure（部分失效）的定义
> **在一个分布式系统中，很可能系统的某些部分以某种不可预测的方式坏了，即使其他部分工作正常。这被称为部分失效。**
> **难点在于部分失效是非确定性的：如果你试图做任何涉及多个节点和网络的事情，它可能有时成功、有时无法预测地失败。** 正如我们将看到的，**你甚至可能不知道某件事是否成功了**，因为**一条消息穿越网络所需的时间同样是非确定性的**。

> [!warning] 全章最重要的断言
> **这种非确定性以及部分失效的可能性，正是让分布式系统难以对付的东西** [5]。

##### 8.1.1 Cloud Computing and Supercomputing（p275）

**构建大规模计算系统的哲学是一个光谱：**

| 光谱末端 | 特征 |
|---|---|
| **高性能计算（HPC）** | **拥有数千个 CPU 的超级计算机**，通常用于计算密集的科学计算任务，例如天气预报或分子动力学（模拟原子与分子的运动）。 |
| **云计算（cloud computing）** | **定义并不清晰** [6]，但通常与如下事物联系在一起：**多租户数据中心、用 IP 网络（通常是以太网）互连的普通商用机、弹性/按需的资源分配、按量计费。** |
| **传统企业数据中心** | **介于上述两个极端之间。** |

**不同的哲学带来截然不同的故障处理方式：**

- **在超级计算机上**，一个作业通常会**不时把自己的计算状态 checkpoint 到持久存储**。如果一个节点失败，**常见的解决方案是直接停掉整个集群的作业**；等故障节点被修复后，**从最后一个 checkpoint 重启计算** [7, 8]。
- > [!note] 一句话类比
> **因此，超级计算机更像是一台单机，而不是一个分布式系统：它通过让部分失效升级为整体失效来处理部分失效**——如果系统的任何部分失败，就让一切崩溃（就像单机上的 kernel panic）。

**本书聚焦于实现互联网服务的系统，它们通常与超级计算机非常不同：**

| 维度 | 互联网服务 vs 超级计算机 |
|---|---|
| **在线 / 离线** | **许多互联网应用是在线的**，即需要随时以低延迟服务用户。**把服务停掉去做维修是不可接受的。** 相反，像天气模拟这样的离线（批处理）作业可以相当低成本地被停止和重启。 |
| **硬件** | **超级计算机通常用专用硬件构建**，每个节点相当可靠，节点间通过**共享内存**和 **RDMA（远程直接内存访问）** 通信。云服务节点由**普通商用机**构建，因规模经济能以更低成本提供同等性能，**但故障率更高。** |
| **网络拓扑** | 大型数据中心网络通常**基于 IP 与以太网，以 Clos 拓扑组织以提供高对分带宽（bisection bandwidth）** [9]；超级计算机常用**专用网络拓扑，例如多维网格与环面（torus）** [10]，对通信模式已知的 HPC 负载性能更好。 |
| **规模与故障率** | **系统越大，其中某个组件坏掉的可能性越高。** 随时间推移坏的东西被修好、新的东西又坏掉，但**在一个有数千节点的系统里，可以合理地假定「总有东西是坏的」** [7]。**当错误处理策略就是简单地放弃时，一个大型系统可能把大量时间花在故障恢复上，而不是做有用的工作** [8]。 |
| **可维护性** | **如果系统能容忍失效节点并整体继续工作，那对运维是极为有用的特性**：例如你可以执行**滚动升级**（rolling upgrade，见第 4 章），一次重启一个节点，而服务继续无中断地服务用户；在云环境里，如果某台虚拟机表现不佳，你可以直接杀掉它并申请一台新的（但愿新的更快）。 |
| **地理分布** | **在地理分布式部署中**（让数据靠近用户以降低访问延迟），通信多半要**走互联网，它比本地网络慢且不可靠**；超级计算机通常假定所有节点彼此靠近。 |

> [!tip] 承上启下的结论
> **如果我们想让分布式系统可用，就必须接受部分失效的可能性，并把容错机制内建到软件里。换句话说，我们需要用不可靠的组件构建可靠的系统。**
> （正如 "Reliability" p6 讨论的，**不存在完美的可靠性**，所以我们需要理解我们能够现实地承诺的边界。）
> **即使是在只有几个节点的较小系统里，考虑部分失效也很重要。** 诚然大部分组件大部分时间是正常的，但**迟早会有某个部件出问题，软件必须设法处理它。错误处理必须是软件设计的一部分**，而且你（作为软件的运维者）需要知道在故障情况下该期望软件有什么样的行为。
> **假定故障很罕见、然后祈求好运是不明智的。重要的是考虑范围广泛的故障——甚至相当不可能的那些——并在测试环境中人为制造这些情形，看看会发生什么。**
> **在分布式系统中，怀疑、悲观与偏执是有回报的。**

###### Building a Reliable System from Unreliable Components（p276）

> [!question] 直觉上的反驳（必须能反驳出去）
> **你可能会怀疑这是否有意义**——直觉上似乎**一个系统最多只能和最不可靠的那个组件（最弱的一环）一样可靠**。
> **这不对：事实上，从更不可靠的底层基础上构建更可靠的系统，是计算中的一个古老思想** [11]（von Neumann 1956）。

| 例子 | 说明 |
|---|---|
| **纠错码（error-correcting codes）** | **让数字数据能在一个偶尔会搞错若干比特的通信信道上被准确传输**，例如无线网络上的无线电干扰 [12]。（参见 Richard Hamming [12]、Claude Shannon [13]） |
| **TCP over IP** | **IP（网际协议）是不可靠的：它可能丢弃、延迟、重复或重排数据包。TCP 在 IP 之上提供了更可靠的传输层**：保证丢失的包被重传、重复的包被消除、并把包重组成发送时的顺序。 |
| **[[事务]]（第 7 章）** | 类似的思路：用底层机制的不可靠性换来对应用层更有力的保证。 |

> [!warning] 别忘了上限
> **虽然系统可以比它的底层部件更可靠，但「更可靠多少」总是有上限的。** 例如：**纠错码能处理少量单比特错误，但如果你的信号完全被干扰淹没，那么你的通信信道能通过多少数据就存在一个基本极限** [13]（香农极限）。
> **TCP 能对你隐藏丢包、重复与重排，但它无法神奇地消除网络中的延迟。**
> **尽管如此，这个更可靠的高层系统仍然有用**，因为它**替你处理了那些棘手的地层故障，于是剩下的故障通常更容易推理和处理**。**我们将在第 12 章的 "The end-to-end argument"（p519 附近，对应 "The End-to-End Argument for Databases" p516）进一步探讨这件事。**

##### 8.1.2 Unreliable Networks（p277）

- **正如第 II 部分引言所述，本书聚焦的分布式系统是 shared-nothing（无共享）系统**：即一堆由网络连接的机器。**网络是这些机器唯一的通信方式**——我们假定每台机器有自己的内存与磁盘，一台机器不能访问另一台机器的内存或磁盘（**除非通过网络向服务发请求**）。
- **shared-nothing 不是构建系统的唯一方式，但它已成为构建互联网服务的主流方法**，原因有三：**相对便宜（不需要特殊硬件）**、**可以利用商品化的云计算服务**、**并且可以通过跨多个地理分布数据中心的冗余来获得高可靠性。**

> [!abstract] 核心事实：异步分组网络（asynchronous packet networks）
> **互联网、以及数据中心里的大多数内网（通常是以太网），都是异步分组网络。** 在这种网络中，**一个节点可以向另一个节点发送一个消息（包），但网络对「何时到达」或「是否到达」不提供任何保证。**
> **如果你发出一个请求并期待一个响应，可能出错的事情有很多：**

| # | 失败情形（对应图 8-1） |
|---|---|
| 1 | **你的请求可能被丢失**（也许有人拔掉了网线）。 |
| 2 | **你的请求可能正在队列里排队、稍后才被投递**（也许网络或接收方过载了）。 |
| 3 | **远端节点可能已经失效**（也许它崩溃了或被断电了）。 |
| 4 | **远端节点可能暂时停止响应**（也许它正在经历一次长时间 **垃圾回收** 暂停；见 "Process Pauses" p295），但稍后会重新开始响应。 |
| 5 | **远端节点可能已经处理了你的请求，但响应在网络上丢了**（也许某个交换机被错误配置）。 |
| 6 | **远端节点可能已经处理了你的请求，但响应被延迟、稍后才投递**（也许网络或你自己的机器过载了）。 |

> [!warning] 必考推论（图 8-1 的结论）
> **发送方甚至无法知道这个包有没有被投递：唯一的选择是让接收方回一个响应消息，而这个响应本身也可能丢失或延迟。**
> **这些情形在异步网络中是不可区分的：你唯一拥有的信息就是「你还没有收到响应」。如果你向另一个节点发出请求而没有收到响应，你不可能知道原因。**
> **通常的处理方式是超时（timeout）：过一段时间你放弃等待，并假定响应不会来了。然而，即使超时发生了，你依然不知道远端节点有没有收到你的请求**（而且**如果这个请求还在某处排队，它仍有可能被投递给接收方，尽管发送方已经放弃了它**）。

> [!info] 建议复习原书图表：第 278 页 - 图 8-1
> **发出请求却没有响应时，无法区分 (a) 请求丢了、(b) 远端节点挂了、(c) 响应丢了——三者在观测上完全等价。**

###### Network Faults in Practice（p279）

- **我们已经建了几十年的计算机网络——人们也许希望到今天我们早该想清楚怎么让它们变得可靠。但看起来我们还没有成功。**
- **有若干系统性的研究，也有大量轶事证据表明，网络问题可能出人意料地常见，甚至在一个公司自建的、受控的数据中心里也是如此** [14]。

| 证据 | 具体数字 / 结论 |
|---|---|
| **中型数据中心研究** [15] | **每月约 12 次网络故障**，其中**一半使单台机器掉线，一半使整个机柜掉线。** |
| **TOR/汇聚交换机、负载均衡器故障率研究** [16] | **增加冗余网络设备并没有像你希望的那样减少故障**，因为它**防不住人为错误（例如交换机配置错误），而人为错误是停机的主要原因。** |
| **公有云** | **EC2 以频繁出现瞬时网络抖动而臭名昭著** [14]；管理良好的私有数据中心网络可以更稳定。 |
| **没人免疫的例子** | 交换机软件升级触发网络拓扑重配，期间**数据包可能被延迟超过一分钟** [17]；**鲨鱼可能咬断海底光缆** [18]。 |
| **单向链路故障** [19] | 一块网卡**有时会丢弃所有入站包，而出站包却发送成功**——**一条链路在一个方向上工作，并不保证它在反方向上也工作。** |

> [!note] 术语约定：network partition vs partition（务必区分）
> **当网络的一部分因为网络故障而与其余部分被切断时，这有时被称为 network partition 或 netsplit（网络分区）。**
> **本书一般坚持使用更通用的术语 network fault（网络故障），以避免与存储系统的 partition（分片/分区，第 6 章）混淆。**

> [!tip] 怎么办？（工程建议）
> **即使网络故障在你的环境中很罕见，故障可能发生这一事实就意味着你的软件必须能处理它们。只要有任何通信发生在网络上，它就可能失败——这是绕不过去的。**
> **如果网络故障的错误处理没有被定义并被测试过，那么可能发生任意糟糕的事情**：例如**集群可能死锁、即使网络恢复也永久无法服务请求** [20]，**甚至可能删掉你的全部数据** [21]。**如果软件被放到一个未曾预料到的处境里，它可能做任意未曾预料的事情。**
> **处理网络故障并不一定意味着容忍它们**：如果你的网络通常相当可靠，**一种合理的做法是干脆在网络有问题时给用户看一条错误信息**。但**你确实需要知道你的软件面对网络问题时会如何反应，并确保系统能从中恢复。**
> **故意触发网络问题并测试系统的反应是有意义的**（这正是 **Chaos Monkey** 背后的想法；见 "Reliability" p6）。

###### Detecting Faults（p280）

**许多系统需要自动检测失效节点。例如：**

- **负载均衡器需要停止向一个已死的节点发请求**（即把它移出 rotation）。
- **在一个单主复制的分布式数据库里，如果主节点失效，某个从节点需要被提升为新的主节点**（见 "Handling Node Outages" p156）。

> [!abstract] 难点
> **关于网络的不确定性使得判断一个节点是否在工作变得困难。** 在某些特定情形下，你可能得到一些明确的反馈告诉你「有东西坏了」：

| 反馈机制 | 说明与局限 |
|---|---|
| **TCP RST / FIN** | **如果你能连上应该运行该节点的机器，但没有进程在目标端口上监听**（例如进程崩了），**操作系统会很帮忙地通过回送 RST 或 FIN 包来关闭或拒绝 TCP 连接。然而，如果该节点是在处理你的请求时崩的，你无法知道远端到底处理了多少数据** [22]。 |
| **崩溃通知脚本** | **如果某节点的进程崩溃了（或被管理员杀掉）但它的操作系统还在跑，一个脚本可以把崩溃通知给其他节点**，于是另一个节点可以**快速接管，而不必等超时到期**。例如 **HBase 就是这么做的** [23]。 |
| **交换机管理接口** | **如果你能访问数据中心里网络交换机的管理接口，你可以查询它以在硬件层面检测链路故障**（例如远端机器断电）。**但如果你是通过互联网连接、或在无法接触交换机本身的共享数据中心里、或因网络问题无法访问管理接口，这条路就被排除了。** |
| **ICMP Destination Unreachable** | **如果路由器确信你要连接的 IP 地址不可达，它可能回你一个 ICMP 目的不可达包。然而路由器也没有神奇的故障检测能力**——它同样受制于网络其他参与者所受的相同限制。 |

> [!warning] 两条保命断言（p280）
> - **关于远端节点已挂的快速反馈是有用的，但你不能指望它。即使 TCP 确认了一个包已被投递，应用在还没处理它之前就可能崩了。如果你想确信一个请求成功了，你需要来自应用自身的一个正面响应** [24]。
> - **相反地，如果出了什么错，你可能会在协议栈的某一层拿到一个错误响应，但一般而言你必须假定你根本得不到任何响应。** 你可以**重试几次**（TCP 透明地重试，但你也可以**在应用层重试**），**等超时过去，最终如果你在超时内没有收到回音，就宣布该节点已死。**

###### Timeouts and Unbounded Delays（p281）

> [!question] 如果超时是唯一可靠的故障检测手段，那么超时该设多长？
> **不幸的是没有简单的答案。**

| 超时 | 后果 |
|---|---|
| **长超时** | **要等很久才宣布节点死亡**（在此期间用户可能要等待或看到错误信息）。 |
| **短超时** | **更快检测到故障，但承担更高的风险：把一个只是暂时变慢的节点错误地宣布为死亡**（例如由于节点或网络上的一次负载尖峰）。 |

> [!warning] 过早宣布死亡的连锁后果（必考）
> 1. **重复执行**：**如果那个节点其实还活着、并且正在执行某个动作（例如发一封邮件），而另一个节点接管了，那么这个动作可能最终被执行两次。**（我们将在 "Knowledge, Truth, and Lies" p300、以及第 9 章和第 11 章更详细地讨论这个问题。）
> 2. **级联失效（cascading failure）**：**当一个节点被宣布为死亡，它的职责需要转交给其他节点，这给其他节点和网络施加了额外负载。如果系统本来就在高负载下挣扎，过早宣布节点死亡会让问题更糟。** 特别是，**那个节点其实可能没死，只是因为过载而响应缓慢；把它的负载转移给别的节点可能导致级联失效**（极端情况下，**所有节点都宣布彼此死亡，一切都停止工作**）。

**一个想象出来的、能被解决的问题（p281）**

- 设想一个虚构系统，它的网络保证**包的最大延迟**：**每个包要么在时间 $d$ 内被投递，要么丢失，投递时间绝不会超过 $d$。**
- 再假定你可以保证**一个未失效的节点总是在时间 $r$ 内处理完一个请求。**
- > [!note] 推导
> **在这种情况下，你可以保证每个成功的请求都在 $2d + r$ 时间内收到响应**——**（一个来回的网络延迟 $2d$，加上处理时间 $r$）。如果在这个时间内你没收到响应，你就知道要么网络要么远端节点出问题了。**
> **如果这是真的，$2d + r$ 就会是一个合理的超时值。**
>
> **不幸的是，我们打交道的大多数系统两者都不具备**：**异步网络有无界延迟（unbounded delays）**（它们尽快投递包，但**一个包到达所需的时间没有上限**），而且**大多数服务器实现无法保证能在某个最大时间内处理完请求**（见 "Response time guarantees" p298）。
> **对于故障检测而言，系统「大多数时候很快」是不够的：如果你的超时很低，只要往返时间出现一次瞬时尖峰，就足以让系统失衡。**

###### Network congestion and queueing（p282）

> [!abstract] 类比
> **开车时，道路网上的行程时间变化最大，往往是因为交通拥堵。类似地，计算机网络上包延迟的可变性最常来自排队（queueing）** [25]。

| 排队点 | 机制 |
|---|---|
| **交换机排队（网络拥塞）** | **如果若干不同节点同时试图向同一个目的地发包，网络交换机必须把它们排队，并一个一个地喂进目标链路**（图 8-2）。**在繁忙链路上，一个包可能要等一会儿才能拿到一个槽位（这就是网络拥塞）。如果入向数据太多、交换机队列被填满，这个包就被丢弃，因此需要重发——即使网络本身运行良好。** |
| **目标机 CPU 排队** | **当一个包到达目标机器时，如果所有 CPU 核都忙，来自网络的入站请求会被操作系统排队**，直到应用准备好处理它。**取决于机器负载，这可能耗费任意长的时间。** |
| **虚拟机暂停** | **在虚拟化环境中，一个运行中的操作系统经常会在另一个虚拟机使用某个 CPU 核时被暂停几十毫秒。在此期间该 VM 无法消费任何网络数据，于是入站数据被虚拟机监视器（VMM）排队（缓冲）** [26]，**进一步加大网络延迟的可变性。** |
| **TCP 流控（发送方排队）** | **TCP 执行流控（也称为拥塞避免或 backpressure），节点主动限制自己的发送速率，以避免压垮网络链路或接收方** [27]。**这意味着数据甚至还没进入网络，就在发送方多排了一次队。** |

> [!note] 额外的重传延迟（p283）
> **此外，TCP 认为一个包如果超时期内没被确认就丢失了（这个超时是根据观测到的往返时间算出来的），丢掉的包会被自动重传。**
> **虽然应用看不到丢包与重传，但它确实看得到由此产生的延迟**（等待超时到期，然后等待重传的包被确认）。

**TCP Versus UDP（p283）**

> [!tip] 权衡取舍
> **一些对延迟敏感的应用，例如视频会议和 VoIP，使用 UDP 而不是 TCP。这是在可靠性与延迟可变性之间做权衡**：**由于 UDP 不做流控、也不重传丢失的包，它避开了导致网络延迟可变的一部分原因**（**尽管它仍然受交换机队列与调度延迟的影响**）。
> **当延迟的数据毫无价值时，UDP 是个好选择。** 例如在一次 **VoIP 电话通话中，很可能没有足够时间在丢失包的数据该被播放出来之前重传它。** 这时**重传毫无意义——应用必须用静音填补丢包的那个时间槽（造成声音的一次短暂中断），然后继续往下走。**
> **重试发生在「人这一层」而不是协议层。**（**「能再说一遍吗？刚才声音断了一下。」**）

> [!warning] 排队延迟的系统性结论（p283）
> **所有这些因素共同造成了网络延迟的可变性。当系统接近其最大容量时，排队延迟的范围尤其宽**：**一个留有余量充裕的系统能轻松排空队列，而在一个高度被占用的系统里，长队列会很快堆积起来。**
> - **在公有云和多租户数据中心里，资源被许多客户共享**：网络链路和交换机、甚至每台机器的网络接口和 CPU（在虚拟机上运行时）。**像 MapReduce 这样的批处理负载（见第 10 章）很容易把网络链路打满。由于你对其他客户使用共享资源既无法控制也无从洞察，如果某个离你很近的人（吵闹的邻居 noisy neighbor）占用了大量资源，网络延迟就可能高度可变** [28, 29]。
> - **在这种环境里，你只能通过实验来选择超时：在一段较长的时间内、跨多台机器测量网络往返时间的分布，以确定延迟的预期可变性。然后再考虑你的应用特性，在「故障检测延迟」与「过早超时的风险」之间确定合适的折中。**
> - > [!tip] 更好的做法
> **更好的做法是：不要使用固定的配置超时，而是让系统持续测量响应时间及其可变性（抖动 jitter），并根据观测到的响应时间分布自动调整超时。** 这可以用 **Phi Accrual failure detector** [30] 实现，**它被用于 Akka 和 Cassandra** [31]。**TCP 的重传超时也是类似地工作** [27]。

> [!info] 建议复习原书图表：第 282 页 - 图 8-2
> **端口 1、2、4 同时把包发往端口 3，交换机队列因此被填满。核心结论：即使网络本身毫无故障，「多个发送方汇聚到同一目的地」也会产生排队延迟乃至丢包重传——延迟抖动的主要来源是排队，而不是链路坏了。**

###### Synchronous Versus Asynchronous Networks（p284）

> [!question] 如果我们能在硬件层面解决这件事、让网络可靠，软件不就不用操心了吗？
> **如果分布式系统能依赖网络以某个固定的最大延迟投递包、而且不丢包，事情会简单得多。为什么我们不在硬件层解决它？**

**先看对照组：传统固定电话网（非蜂窝、非 VoIP）**

- 它**极其可靠：延迟的音频帧与掉线都非常罕见**。一次电话呼叫需要**持续较低的端到端延迟**，以及**足以传输你语音采样数据的带宽**。
- > [!abstract] circuit（电路 / 虚电路）的定义
> **当你通过电话网络拨打电话时，它会建立一条 circuit（电路）：沿着两个通话者之间的整条路由，为这次呼叫分配一份固定的、有保障的带宽。这条电路一直保持到通话结束** [32]。
> 例：**ISDN 网络以每秒 4,000 帧的固定速率运行。当一次呼叫被建立时，它在每一帧内被分配 16 比特的空间（每个方向）。于是，在通话期间，每一方都被保证能够每 250 微秒发送恰好 16 比特的音频数据** [33, 34]。

| 对比项 | 电路交换（电话网） | 分组交换（以太网 / IP） |
|---|---|---|
| **是否排队** | **这种网络是同步的（synchronous）：即使数据要经过若干路由器，它也不受排队之苦，因为这次呼叫所需的 16 比特空间已经在网络的下一跳中被预留好了。** | **受排队之苦，因而有无界延迟；这些协议没有「电路」的概念。** |
| **延迟上界** | **因为没有排队，网络的最大端到端延迟是固定的，我们称之为有界延迟（bounded delay）。** | 无界（unbounded delays） |
| **带宽使用** | **一条电话网中的电路与一个 TCP 连接非常不同：电路是一份固定的、被预留的带宽，在电路存在期间没有别人能用它。** | **TCP 连接的包则会机会主义地使用任何当时可用的网络带宽。你可以给 TCP 一块大小可变的数据（例如一封邮件或一个网页），它会试图在最短时间内传完。当 TCP 连接空闲时，它不使用任何带宽**^注ii^。 |
| **适合什么流量** | **恒定比特率**（语音、视频） | **突发流量（bursty traffic）** |

> [!tip] 为什么数据中心网络和互联网用分组交换？（p285）
> **答案是它们为突发流量而优化。一条电路适合音频或视频通话，后者需要在通话期间传输相当恒定数量的比特每秒。**
> **另一方面，请求一个网页、发一封邮件、传一个文件并没有特定的带宽需求——我们只希望它尽快完成。**
> **如果你想用电路传文件，你得先猜一个带宽分配量。猜得太低，传输就慢得没必要，还浪费闲置的网络容量；猜得太高，电路就建不起来（因为网络不能允许建立一个带宽需求无法被保证的电路）。因此，用电路来传突发数据既浪费网络容量，又把传输搞得没必要地慢。**
> **相比之下，TCP 会动态地把数据传输速率适配到可用网络容量。**

> [!note] 混合方案（p285，见脚注 iii）
> **已有一些尝试构建同时支持电路交换和分组交换的混合网络，例如 ATM（异步传输模式）。**
> ^iii^ **ATM 在 1980 年代是以太网的竞争者** [32]，**但除了电话网核心交换机之外没获得多少采用。它与自动柜员机（也称提款机）毫无关系，尽管共享同一个缩写。也许在某个平行宇宙里，互联网是建立在类似 ATM 的东西之上的——在那个宇宙里，互联网视频通话大概会比我们这个宇宙可靠得多，因为它们不必忍受丢包和延迟包。**
> **InfiniBand 有一些相似之处** [35]：**它在链路层实现了端到端流控，这减少了网络中排队的需求，尽管它仍可能因为链路拥塞而出现延迟** [36]。
> **通过谨慎地使用 QoS（服务质量，即对包进行优先级划分与调度）和准入控制（准入既有的发送方进行速率限制），是有可能在分组网络上模拟电路交换、或提供统计意义上受限的延迟（statistically bounded delay）的** [25, 32]。

###### Latency and Resource Utilization（p286）

> [!abstract] 更高层次的视角
> **更一般地，你可以把可变延迟看作动态资源分区的一个后果。**

| 场景 | 静态分区（配额固定） | 动态分区（抢占式共享） |
|---|---|---|
| **两根电话交换机之间的线路（最多承载 10,000 路同时通话）** | **每条被交换的电路占据其中一个通话槽位。资源以静态方式划分：即使现在这条线路上只有你这一个通话、另外 9,999 个槽位都闲置，你的电路仍被分配和线路满载时同样固定的带宽。** | **互联网动态地共享网络带宽。发送方互相推挤着尽快把自己的包弄过这条线，交换机在每个瞬间临时决定接下来发哪个包（即带宽分配）。** |
| **后果** | 无排队、延迟有界，但**利用率低**。 | **这种做法的缺点是排队，优点是它最大化了这条线的利用率。这条线有固定成本，所以你把它利用得越好，你在线上发送的每一个字节就越便宜。** |
| **CPU 类比** | **如果在多个线程之间动态共享每个 CPU 核，一个线程有时必须在另一个线程运行时在操作系统的运行队列里等待，于是它可能被暂停任意长度的时间。然而，这比给每个线程静态分配固定数量的 CPU 周期更能充分利用硬件**（见 "Response time guarantees" p298）。**更好的硬件利用率也是使用虚拟机的一个重要动机。** | 同左 |

> [!tip] 一句话结论（p286）
> **延迟保证在某些环境中是可以达成的，只要资源被静态分区（例如专用硬件和独占的带宽分配）。然而，它的代价是利用率降低——换句话说，它更贵。**
> **另一方面，采用动态资源分区的多租户提供了更好的利用率，因此更便宜，但它的缺点是可变延迟。**
> **网络中的可变延迟并不是自然法则，而只是一种成本/收益权衡的结果。**

> [!warning] 但别指望今天能用上（p286，脚注 iv）
> **然而，这样的服务质量目前在以下场景中并未启用：多租户数据中心、公有云、或通过互联网通信。**
> ^iv^ **互联网服务提供商之间的对等互联协议（peering agreement）、以及通过 BGP（边界网关协议）建立路由，比 IP 本身更接近电路交换。在这个层面上，是可以购买专用带宽的。不过，互联网路由运作在「网络」这一层，而不是「主机之间的单个连接」这一层，而且时间尺度要长得多。**
> **当前已部署的技术不允许我们对网络的延迟或可靠性做出任何保证：我们必须假定网络拥塞、排队和无界延迟会发生。因此，超时不存在「正确」的取值——它们必须通过实验来确定。**

> [!question] 第 8.1 节自测
> 1. 为什么单机编程「要么全好要么全坏」（kernel panic / BSOD），而分布式系统必然出现 partial failure？这种设计取舍背后的理由是什么？
> 2. 为什么 Coda Hale 那段「皮卡撞 HVAC」的轶事比任何可靠性指标都更能说明问题？
> 3. HPC/超级计算机与云服务在硬件、网络拓扑、容错哲学上的四点差别;为什么超算的做法是「把部分失效升级为整体失效」？
> 4. 「 STEP系统不可能比最弱一环更可靠」这个直觉为什么错？举出两个正面例子（纠错码、TCP）以及它们的上限。
> 5. 图 8-1 的六种失败情形;为什么发送方无法区分「请求丢/节点挂/响应丢」？超时之后你到底知道了什么、不知道什么？
> 6. 「每月约 12 次网络故障、一半断单机一半断整机柜」;为什么加冗余网络设备收益不如预期？那个「只丢入站不丢出站」的网卡例子说明什么？
> 7. 为什么本书坚持叫 network fault 而不是 network partition？
> 8. 四种「节点真的挂了」的反馈信号各自适用条件与局限（RST/FIN、崩溃脚本、交换机管理接口、ICMP）;为什么最终仍需要应用层的正面响应？
> 9. 超时过长 vs 过短的代价;过早宣布死亡如何导致「动作执行两次」和「级联失效」？
> 10. 在假想的有界延迟网络中 $2d+r$ 是怎么推出来的？为什么现实中不成立？
> 11. 排队的四个位置（交换机、目标机 CPU、VM 暂停、TCP 流控发送方）;为什么 UDP 适合 VoIP？「重试发生在人这一层」是什么意思？
> 12. 为什么接近容量上限时排队延迟的分布特别宽？Phi Accrual failure detector 解决什么问题，谁在用？
> 13. ISDN 的 4,000 帧/秒、16 比特/帧、250 微秒这三个数字;为什么 circuit 不排队因而有界延迟？
> 14. 为什么电路交换不适合突发流量（传文件的「猜带宽」困境）?ATM 与 InfiniBand 各自的定位？
> 15. 「10,000 路电话=10,000 个槽位」这个类比说明什么？为什么「可变延迟 = 成本/收益权衡」而不是自然法则？

#### 8.2 Unreliable Clocks（p287）

> [!abstract] 为什么时钟重要：应用依赖时钟回答的问题
> 1. **这个请求超时了吗？**
> 2. **这个服务的 99 百分位响应时间是多少？**
> 3. **这个服务在过去 5 分钟里平均处理了多少查询每秒？**
> 4. **用户在我们的网站上花了多长时间？**
> 5. **这篇文章是什么时候发表的？**
> 6. **提醒邮件应该在什么日期和时间发出？**
> 7. **这个缓存条目什么时候过期？**
> 8. **日志里这条错误信息的时间戳是什么？**
>
> **例 1–4 度量的是「时长（duration）」**（例如请求发出与收到响应之间的时间间隔），**而例 5–8 描述的是「时间点（point in time）」**（发生在某个特定日期与时刻的事件）。**这个区分决定了你该用哪一种时钟。**

> [!warning] 分布式系统里的时间之所以棘手（两个原因）
> 1. **在分布式系统中，时间是个麻烦事，因为通信不是瞬时的：一条消息从一台机器穿越网络到另一台机器需要时间。消息被收到的时间总是晚于它被发出的时间，但由于网络延迟可变，我们不知道晚了多少。** 这一事实**有时使得判断多台机器上诸多事情的先后顺序变得困难。**
> 2. **此外，网络上的每台机器都有自己的时钟，那是一个实际的硬件设备：通常是一个石英晶体振荡器。这些设备并不完全准确，所以每台机器都有自己的时间观念，它可能比其他机器稍快或稍慢。**
> **把时钟同步到一定程度是可能的：最常用的机制是 NTP（Network Time Protocol），它允许根据一组服务器报告的时间来调整计算机的时钟** [37]。**这些服务器又从更精确的时间源获取时间，例如 GPS 接收器。**

##### 8.2.1 Monotonic Versus Time-of-Day Clocks（p288）

- **现代计算机至少有两类不同的时钟：time-of-day clock（日历时钟）和 monotonic clock（单调时钟）。虽然它们都测量时间，但区分二者很重要，因为它们服务于不同目的。**

###### Time-of-day clocks（p288）

| 要点 | 说明 |
|---|---|
| **语义** | **time-of-day clock 做你直觉上期望一个时钟做的事：它根据某个日历返回当前日期和时间（也称为 wall-clock time，挂钟时间）。** |
| **API** | **Linux 上的 `clock_gettime(CLOCK_REALTIME)`** 与 **Java 中的 `System.currentTimeMillis()`** 返回**自 epoch 以来的秒数（或毫秒数）**：**按格里高利历计算的 1970 年 1 月 1 日 UTC 午夜，不计算闰秒**。**有些系统使用其他日期作为参考点。** |
| **同步** | **time-of-day clock 通常用 NTP 同步，这意味着来自一台机器的时间戳（理想情况下）与另一台机器上的时间戳含义相同。** |
| > [!warning] 三大怪癖（必考） | **然而 time-of-day clock 也有各种古怪之处。特别是，如果本地时钟比 NTP 服务器快太多，它可能被强制重置、并显得跳回了过去某个时间点。这些跳变、加上它们经常忽略闰秒的事实，使得 time-of-day clock 不适合用来测量经过时间（elapsed time）** [38]。 |
| **分辨率** | **历史上 time-of-day clock 的分辨率相当粗：例如在较老的 Windows 系统上以 10 ms 为步长前进** [39]。**在较新的系统上这已不那么成问题。** |

> [!note] 术语提醒（脚注 v）
> ^v^ **虽然这个时钟被称为 real-time clock，但它与 real-time operating system（实时操作系统）毫无关系**，参见 "Response time guarantees" p298。

###### Monotonic clocks（p288）

| 要点 | 说明 |
|---|---|
| **用途** | **单调时钟适合测量一个时长（时间间隔），例如超时或一个服务的响应时间。** |
| **API** | **Linux 上的 `clock_gettime(CLOCK_MONOTONIC)`** 与 **Java 中的 `System.nanoTime()`**。 |
| **名字由来** | **名字来自这样一个事实：它们被保证总是向前走**（而 time-of-day clock 可能往回跳）。 |
| **绝对值无意义** | **你可以在某个时刻读一次单调时钟，做点事，稍后再读一次。两次读数之差告诉你两次查看之间流逝了多少时间。然而，时钟的绝对值是毫无意义的**：它可能是**自计算机启动以来的纳秒数**，或类似的任意东西。**特别是，把两台不同计算机的单调时钟值拿来比较是没有意义的，因为它们含义不同。** |
| > [!warning] 多 CPU 插槽的坑 | **在一台有多个 CPU 插槽的服务器上，每个 CPU 可能有独立的计时器，它未必与其他 CPU 同步。操作系统会补偿任何偏差，并试图向应用线程呈现时钟的单调视图，即使线程被调度跨 CPU 运行。然而，明智的做法是对这种单调性保证持保留态度** [40]。 |
| **NTP 的干预方式** | **如果 NTP 检测到计算机的本地石英走得比 NTP 服务器快或慢，它可能调整单调时钟前进的频率（这被称为 slewing the clock，时钟滑移）。默认情况下，NTP 允许时钟速率被加快或减慢最多 0.05%，但 NTP 不能使单调时钟向前或向后跳变。** |
| **分辨率** | **单调时钟的分辨率通常相当好：在大多数系统上它们能以微秒或更小的粒度测量时间间隔。** |

> [!tip] 分布式系统中的建议
> **在一个分布式系统里，用单调时钟测量经过时间（例如超时）通常是没问题的**，因为**它不假定不同节点的时钟之间有任何同步，也不对测量的轻微不准确敏感。**

##### 8.2.2 Clock Synchronization and Accuracy（p289）

- **单调时钟不需要同步，但 time-of-day clock 需要根据 NTP 服务器或其他外部时间源来设定才能有用。**
- > [!warning] 坏消息
> **不幸的是，我们让一个时钟报出正确时间的方法，远没有你希望的那样可靠和准确——硬件时钟和 NTP 可能是善变的野兽。**

| 失效 / 限制 | 具体数据 |
|---|---|
| **石英漂移** | **计算机里的石英钟不是很准：它会漂移（走得比应有速度快或慢）。时钟漂移随机器温度变化。** **Google 假设它的服务器时钟漂移为 200 ppm（parts per million，百万分之二百）** [41]，这相当于**每 30 秒与服务器重新同步一次的时钟漂移 6 ms**，或**每天才同步一次的时钟漂移 17 秒**。**这种漂移限制了即使一切正常时你所能达到的最佳精度。** |
| **强制重置** | **如果一台计算机的时钟与 NTP 服务器相差太多，它可能拒绝同步，或者本地时钟会被强制重置** [37]。**任何在这前后观察时间的应用都可能看到时间倒退或突然向前跳。** |
| **被防火墙隔离** | **如果一个节点意外地被防火墙与 NTP 服务器隔开，这个错误配置可能长时间不被察觉。** 轶事证据表明这在实践中确实发生。 |
| **受限于网络延迟** | **NTP 同步最多只能和网络延迟一样好，因此在一个延迟可变的拥塞网络上其精度有上限。一个实验表明，在互联网上同步时可达到的最小误差为 35 ms** [42]，**尽管网络延迟的偶发尖峰会导致约 1 秒量级的误差。** 取决于配置，**大的网络延迟甚至可能让 NTP 客户端彻底放弃。** |
| **错误的 NTP 服务器** | **有些 NTP 服务器是错的或被错误配置的，报告的时间相差数小时** [43, 44]。**NTP 客户端相当健壮，因为它们查询多个服务器并忽略离群值。然而，把你系统的正确性押在「互联网上一个陌生人告诉你的时间」上还是有点令人担忧。** |
| **闰秒（leap seconds）** | **闰秒导致一分钟有 59 秒或 61 秒长，这打乱了那些没有为闰秒设计的系统中的时序假设** [45]。**闰秒已经搞挂过许多大型系统** [38, 46]，**这说明关于时钟的不正确假设有多容易溜进一个系统。处理闰秒最好的办法也许是让 NTP 服务器「撒谎」，在一天的过程中逐步完成闰秒调整（这被称为 smearing，抹平）** [47, 48]，**尽管实际的 NTP 服务器行为在实践中各不相同** [49]。 |
| **虚拟机** | **在虚拟机中，硬件时钟是被虚拟化的，这给需要精确计时的应用带来了额外挑战** [50]。**当一个 CPU 核在多个虚拟机之间共享时，每个 VM 会在另一个 VM 运行时被暂停几十毫秒。从应用的视角看，这种暂停表现为时钟突然向前跳变** [26]。 |
| **不可控的设备** | **如果你在并非完全掌控的设备上运行软件（例如移动或嵌入式设备），你大概完全不能信任该设备的硬件时钟。一些用户故意把硬件时钟设为错误的日期和时间，例如为了规避游戏中的时间限制。结果时钟可能被设为过去或未来某个离谱的时刻。** |

> [!question] 那么，多高精度是可能的？（p290）
> **如果你愿意投入大量资源，是可以达到非常好的时钟精度的。** 例如，**MiFID II（欧盟金融法规草案）要求所有高频交易基金把它们的时钟同步到 UTC 的 100 微秒以内**，目的是**帮助调试诸如「闪崩」这样的市场异常，并帮助侦测市场操纵** [51]。
> **这种精度可以用 GPS 接收器、PTP（Precision Time Protocol，精密时间协议）** [52] **以及仔细的部署与监控来达成。然而，这需要大量的投入与专门知识，而且时钟同步出错的方式有很多。** **如果你的 NTP 守护进程被错误配置，或者防火墙阻断了 NTP 流量，由漂移造成的时钟误差会迅速变大。**

##### 8.2.3 Relying on Synchronized Clocks（p291）

> [!abstract] 时钟的陷阱清单
> **时钟的问题在于：它们看起来简单易用，却有数量惊人的陷阱**——**一天可能不恰好是 86,400 秒**、**time-of-day clock 可能往回走**、**一个节点上的时间可能与另一个节点上的时间相差相当多。**
>
> **本章前面我们讨论了网络丢包与任意延迟数据包的问题。尽管网络大多数时候行为良好，软件必须被设计成假定网络偶尔会出故障，并且软件必须优雅地处理这类故障。时钟也是如此：尽管它们大多数时候工作得很好，健壮的软件需要准备好应对不正确的时钟。**
> **问题的一部分在于不正确的时钟很容易不被人察觉。** 如果一台机器的 CPU 坏了或网络被错误配置，**它多半完全不能工作，所以会很快被发现并修好**；相反，**如果它的石英钟坏了或 NTP 客户端被错误配置，大多数事情看起来都正常，即使它的时钟离现实越来越远。** 如果某块软件依赖一个精确同步的时钟，**结果更可能是静默而微妙的数据丢失，而不是一次戏剧性的崩溃** [53, 54]。

> [!warning] 运维铁律
> **因此，如果你使用需要同步时钟的软件，必须同时仔细监控所有机器之间的时钟偏移。任何时钟漂移过远的节点都应当被宣布为死亡并从集群中移除。**
> **这样的监控确保你能在坏掉的时钟造成太多损害之前注意到它们。**

###### Timestamps for ordering events（p291）

> [!abstract] 场景（图 8-3）
> **让我们考虑一个特别诱人、但危险地依赖时钟的情形：跨多节点排序事件。例如，如果两个客户端写同一个分布式数据库，谁先到？哪个写是更近的那一个？**
> **在一个多主复制的数据库中，当某次写被复制到其他节点时，它被按「写所发起的那个节点上的 time-of-day clock」打上一个时间戳。** 客户端 A 在节点 1 上写 `x = 1`；该写被复制到节点 3；客户端 B 在节点 3 上对 `x` 做自增（此时 `x = 2`）；最后，这两次写都被复制到节点 2。

| 关键事实 | 数值 |
|---|---|
| **同步质量** | **这个例子里时钟同步非常好：节点 1 与节点 3 之间的偏差小于 3 ms**，这大概比你实践中能得到的好。 |
| **时间戳** | **写 `x = 1` 的时间戳为 42.004 秒，但写 `x = 2` 的时间戳为 42.003 秒**——尽管 `x = 2` 明确地发生得更晚。 |
| **后果** | **当节点 2 收到这两个事件时，它会错误地断定 `x = 1` 是较新的值，并丢弃掉写 `x = 2`。结果，客户端 B 的自增操作就丢了。** |

> [!info] 建议复习原书图表：第 292 页 - 图 8-3
> **客户端 B 的写在因果上晚于客户端 A 的写，但 B 的写却带着更早的时间戳——因此 LWW 会把正确的、较新的值丢掉。**

> [!abstract] LWW（last write wins，后写胜）及其三个问题（p292）
> **这种冲突解决策略被称为 last write wins（LWW），它被广泛用于多主复制和无主数据库，如 Cassandra** [53] **和 Riak** [54]（**参见第 5 章 "Last write wins (discarding concurrent writes)" p186**）。**某些实现在客户端而不是服务端生成时间戳，但这并不改变 LWW 的根本问题：**
> 1. **数据库写可能神秘地消失：一个时钟落后的节点无法覆盖之前由一个时钟偏快的节点写入的值，直到节点间的时钟偏差过去为止** [54, 55]。**这种情形可能导致任意数量的数据被静默丢弃，而不向应用报告任何错误。**
> 2. **LWW 无法区分「快速连续发生的、有先后次序的写」（在图 8-3 中，客户端 B 的自增确定地发生在客户端 A 的写之后）与「真正并发的写」（两个写者都不知道对方）。** 需要**额外的因果追踪机制，例如 版本向量**，才能防止因果性被破坏（见第 5 章 "Detecting Concurrent Writes" p184）。
> 3. **两个节点有可能独立生成带有相同时间戳的写，特别是当时钟只有毫秒分辨率时。** 需要一个**额外的 tiebreaker（决胜值，可以就用一个大的随机数）** 来解决这种冲突，**但这种方法也可能导致因果性被破坏** [53]。

> [!warning] 两个「不可能」的推论（p292）
> - **尽管保留「最近」的值、丢弃其他的这种做法很诱人，但重要的是要意识到「最近」的定义依赖于本地的 time-of-day clock，而它很可能是不正确的。即使有紧密 NTP 同步的时钟，你也可能在时间戳 100 ms（按发送方时钟）发出一个包，而它在时间戳 99 ms（按接收方时钟）到达——于是看起来这个包在它被发送之前就到达了，这是不可能的。**
> - **NTP 同步能被做得足够精确从而让这种错误排序不会发生吗？大概不能。** 因为 **NTP 的同步精度本身就受网络往返时间的限制**（此外还有石英漂移等误差来源）。**为了正确排序，你需要时钟源比你正在测量的那个东西（即网络延迟）精确得多。**

> [!tip] 出路：逻辑时钟 vs 物理时钟（p293）
> **所谓的**逻辑时钟**（logical clocks）** [56, 57] **是基于递增计数器，而不是振荡的石英晶体，它是排序事件的更安全选择**（见 "Detecting Concurrent Writes" p184）。
> **逻辑时钟不测量一天中的时间、也不测量经过了多少秒，只测量事件的相对顺序（一个事件发生在另一个之前还是之后）。**
> **相比之下，time-of-day clock 与单调时钟测量实际经过的时间，它们也被称为物理时钟（physical clocks）。**
> **我们将在第 9 章 "Ordering Guarantees" p339 再深入一点讨论排序。**

###### Clock readings have a confidence interval（p293）

- **你可能能以微秒甚至纳秒的分辨率读一台机器的 time-of-day clock。但即使你能得到如此细粒度的测量，这也不意味着这个值实际上精确到那种程度。事实上，它大概率不是**——如前所述，**即使你每分钟与本地网络上的 NTP 服务器同步一次，一个不精确的石英钟的漂移也轻易达到几毫秒。使用一个公共互联网上的 NTP 服务器，最好的精度大概也就是几十毫秒，而当网络拥塞时误差可能轻易飙到 100 ms 以上** [57]。
- > [!abstract] 核心心智模型
> **因此，把一个时钟读数看作一个时间点是没有意义的——它更像是一个置信区间内的一段时间的范围** [58]：例如，**一个系统可能 95% 确信现在的时间是该分钟过去 10.3 到 10.5 秒之间，但它不知道得比这更精确。如果我们只知道时间 ±100 ms，那么时间戳里的那些微秒位数字基本上是没有意义的。**
> **这个不确定边界可以根据你的时间源计算出来。** 如果你有一台**直接连在机器上的 GPS 接收器或原子（铯）钟**，预期误差范围由制造商给出。如果你是从某个服务器取时间，**不确定性基于：自上次与该服务器同步以来预期的石英漂移 + NTP 服务器的不确定性 + 到该服务器的网络往返时间**（作为一阶近似，并假定你信任那个服务器）。
> **不幸的是，大多数系统不暴露这个不确定性**：例如当你调用 `clock_gettime()` 时，**返回值并不告诉你这个时间戳的预期误差，所以你不知道它的置信区间是五毫秒还是五年。**

> [!tip] 值得记住的反例：Google Spanner 的 TrueTime
> **一个有趣的例外是 Google 在 Spanner 中的 TrueTime API** [41]，**它明确地报告本地时钟的置信区间。当你向它询问当前时间时，你会拿回两个值：`[earliest, latest]`，分别是最早可能的时间戳和最晚可能的时间戳。基于其不确定性计算，时钟知道实际当前时间落在那个区间内的某处。**
> **这个区间的宽度取决于（除其他因素外）本地石英钟自上次与更精确的时钟源同步以来已经过了多久。**

###### Synchronized clocks for global snapshots（p294）

- **回顾 "Snapshot Isolation and Repeatable Read" p237：**快照隔离** 是一个非常有用的特性**，它让数据库既能支持小而快的读写事务，又能支持大的、长时间运行的只读事务（例如用于备份或分析）。**它允许只读事务在某个特定时间点看到一个处于一致状态的数据库，而无需加锁、也无需干扰读写事务。**
- **快照隔离最常见的实现需要一个单调递增的事务 ID。如果一个写发生在快照之后（即该写的事务 ID 大于快照），这个写对该快照事务不可见。在单机数据库上，一个简单的计数器就足以生成事务 ID。**

> [!warning] 分布式下的困难（p294）
> **然而，当一个数据库分布在许多机器上、甚至跨多个数据中心时，生成全局（跨所有**分区**）单调递增的事务 ID 是困难的，因为它需要协调。** **事务 ID 必须反映因果性：如果事务 B 读了一个由事务 A 写入的值，那么 B 必须有比 A 更高的事务 ID——否则快照就会不一致。**
> **在大量小而快的事务下，在分布式系统中创建事务 ID 会变成一个无法承受的瓶颈。**

> [!note] 分布式序列号生成器的局限（脚注 vi）
> ^vi^ **存在一些分布式序列号生成器，例如 Twitter 的 Snowflake，它们以可扩展的方式生成近似单调递增的唯一 ID（例如通过把 ID 空间的块分配给不同节点）。然而，它们通常无法保证与因果性一致的排序**，因为**分配 ID 块的时间尺度比数据库读写的时间尺度更长。** 另见 "Ordering Guarantees" p339。

**Spanner 的做法（p294–295）**

| 步骤 | 内容 |
|---|---|
| **想法** | **我们能用同步好了的 time-of-day clock 的时间戳作为事务 ID 吗？如果同步足够好，它们会有正确的性质：更晚的事务有更大的时间戳。问题当然是时钟精度的不确定性。** |
| **实现** | **Spanner 正是用这种方式跨数据中心实现快照隔离的** [59, 60]。**它使用 TrueTime API 报出的时钟置信区间。** |
| **关键观察** | **如果你有两个置信区间，每个都由最早与最晚可能的时间戳组成（$A = [A_{earliest}, A_{latest}]$，$B = [B_{earliest}, B_{latest}]$），且这两个区间不重叠（即 $A_{earliest} < A_{latest} < B_{earliest} < B_{latest}$），那么 B 确定地发生在 A 之后——不存在任何疑问。只有当区间重叠时，我们才不确定 A 和 B 的顺序。** |
| **代价** | **为了确保事务时间戳反映因果性，Spanner 在提交读写事务前故意等待「置信区间的长度」。** 通过这样做，**它确保任何可能读这些数据的事务处在足够晚的时间，于是它们的置信区间不会重叠。** |
| **如何缩短等待** | **为了让等待时间尽可能短，Spanner 需要让时钟不确定性尽可能小；为此，Google 在每个数据中心部署 GPS 接收器或原子钟，使时钟能被同步到约 7 ms 以内** [41]。 |

> [!note] 现状
> **用时钟同步来实现分布式事务语义是一个活跃研究领域** [57, 61, 62]。**这些想法很有意思，但它们在 Google 之外的主流数据库中还没有被实现。**

##### 8.2.4 Process Pauses（p295）

> [!abstract] 场景
> **考虑分布式系统中另一个危险使用时钟的例子。假设你有一个每个分区单主的数据库，只有主节点被允许接受写。**
> **一个节点怎么知道它仍然是主节点（它还没有被其他节点宣布死亡），并因此可以安全地接受写？**
> **一种方案是让主节点从其他节点那里获得一份租约（lease），这类似于一个带超时的锁** [63]。**在任何时刻只有一个节点能持有租约**——因此，**当一个节点获得租约时，它知道自己在某段时间内是主节点，直到租约到期。为了保持主节点地位，它必须在租约到期之前周期性地续租。如果节点失败，它就停止续租，于是当租约到期时另一个节点可以接管。**

**你可以想象请求处理循环大致长这样（p295）：**

```java
while (true) {
    request = getIncomingRequest();
    // Ensure that the lease always has at least 10 seconds remaining
    if (lease.expiryTimeMillis - System.currentTimeMillis() < 10000) {
        lease = lease.renew();
    }
    if (lease.isValid()) {
        process(request);
    }
}
```

> [!warning] 这段代码错在哪？（p296）
> **首先，它依赖同步的时钟：租约上的到期时间是由另一台机器设定的**（例如到期时间可能被算作当时时间加 30 秒），**而它正在与本地系统时钟比较。如果时钟不同步超过几秒，这段代码就会开始做一些奇怪的事情。**
> **其次，即使我们把协议改成只使用本地单调时钟，还有另一个问题：这段代码假定在「检查时间（`System.currentTimeMillis()`）」与「请求被处理（`process(request)`）」这两个时刻之间几乎没有时间流逝。** 通常这段代码跑得非常快，**所以那 10 秒的缓冲区绰绰有余，足以保证租约不会在处理一个请求的过程中到期。**
> **然而，如果程序的执行过程中出现一次意料之外的暂停呢？** 例如，**想象线程在 `lease.isValid()` 那一行附近停了 15 秒后才继续执行。** 在这种情况下，**很可能租约在处理请求时已经到期，并且另一个节点已经接管成为主节点了。**
> **然而，没有任何东西告诉这个线程它被暂停了这么久**，所以**这段代码直到循环的下一次迭代才会发现租约已经过期——而到那时，它可能已经因为处理了这个请求而做了一件不安全的事。**

> [!question] 假设一个线程可能被暂停这么久是疯狂的吗？（p296）
> **不幸的是不是。** 可能导致这种情况的原因有很多：

| 暂停来源 | 详情 |
|---|---|
| **垃圾回收（GC）** | **许多编程语言运行时（例如 JVM）都有一个垃圾回收器，它偶尔需要停止所有运行中的线程。这些 "stop-the-world" GC 暂停有时已知长达数分钟** [64]！**即使是所谓的「并发」垃圾收集器，例如 HotSpot JVM 的 CMS，也无法完全与应用代码并行运行——它们也需要时不时停止世界** [65]。**尽管暂停常常可以通过改变分配模式或调整 GC 设置来缩短** [66]，**但如果我们想提供健壮的保证，就必须假设最坏情况。** |
| **虚拟机挂起 / 热迁移** | **在虚拟化环境中，一个虚拟机可以被挂起（暂停所有进程的执行并把内存内容保存到磁盘）和恢复（恢复内存内容并继续执行）。这种暂停可以发生在进程执行的任何时刻，并可以持续任意长的时间。这个特性有时被用于虚拟机从一台主机到另一台主机的在线迁移（live migration），这种情况下暂停时长取决于进程写内存的速率** [67]。 |
| **终端用户设备** | **在笔记本等终端用户设备上，执行也可能被任意挂起和恢复，例如当用户合上笔记本盖子时。** |
| **上下文切换 / steal time** | **当操作系统上下文切换到另一个线程，或当虚拟机监视器切换到另一个虚拟机时，当前运行的线程可以在代码中任何任意的点被暂停。在虚拟机的情形下，花在其他虚拟机上的 CPU 时间被称为 steal time（被窃时间）。如果机器负载很重——即有一长串线程排队等待运行——被暂停的线程可能要过一段时间才能重新运行。** |
| **同步磁盘 I/O** | **如果应用执行同步磁盘访问，线程可能在等待一次慢速磁盘 I/O 完成时被暂停** [68]。**在许多语言中，磁盘访问会出乎意料地发生，即使代码没有显式提到文件访问**——例如 **Java 的类加载器会在类文件第一次被使用时惰性加载它们，这可能发生在程序执行的任何时刻。I/O 暂停和 GC 暂停甚至可能合谋累加它们的延迟** [69]。**如果磁盘实际上是一个网络文件系统或网络块设备（例如 Amazon 的 EBS），I/O 延迟还要进一步受制于网络延迟的可变性** [29]。 |
| **换页 / 抖动（thrashing）** | **如果操作系统被配置为允许交换到磁盘（分页），一次简单的内存访问可能触发一次缺页异常，需要从磁盘把某页加载进内存。线程在这个慢速 I/O 期间被暂停。如果内存压力大，这又可能需要把另一个页面交换出磁盘。极端情况下，操作系统可能把大部分时间花在换页进出上而几乎做不了实际工作（这就是 thrashing）。为避免这个问题，服务器机器上通常禁用分页**（**如果你宁愿杀掉一个进程来释放内存，也不愿冒抖动的风险**）。 |
| **SIGSTOP** | **一个 Unix 进程可以通过向它发送 `SIGSTOP` 信号被暂停**，例如在 shell 中按 Ctrl-Z。**这个信号立即停止进程获得任何更多 CPU 周期，直到用 `SIGCONT` 恢复为止，届时它从中断的地方继续运行。即使你的环境通常不使用 `SIGSTOP`，它也可能被运维工程师意外地发出。** |

> [!tip] 与单机多线程的类比（p297）
> **所有这些事件都能在任何时刻抢占正在运行的线程、并在稍后的某个时刻恢复它，而线程甚至毫不知情。这个问题类似于在单机上编写线程安全的多线程代码：你不能对时序做任何假设，因为任意的上下文切换和并行都可能发生。**
> **当在单机上写多线程代码时，我们有相当好的工具来保证线程安全：互斥锁、信号量、原子计数器、无锁数据结构、阻塞队列等等。不幸的是，这些工具并不直接翻译成分布式系统的版本，因为分布式系统没有共享内存——只有通过一个不可靠网络发送的消息。**
> **分布式系统中的一个节点必须假定它的执行可以在任何点被暂停相当长的时间，甚至在一个函数的中途。在暂停期间，世界的其余部分继续运转，甚至可能因为该节点没有响应而宣布它死亡。最终，这个被暂停的节点可能继续运行，直到它在稍后某个时刻查看自己的时钟之前，都不会注意到自己睡了一觉。**

###### Response time guarantees（p298）

- **在许多编程语言和操作系统中，线程与进程可能被暂停无界的时长，如前所述。这些导致暂停的原因如果你足够努力，是可以被消除的。**
- > [!abstract] hard real-time systems（硬实时系统）
> **有些软件运行在这样的环境中：未能在规定时间内响应会造成严重损害。控制飞机、火箭、机器人、汽车以及其他物理对象的计算机，必须对其传感器输入做出迅速且可预测的响应。在这些系统中，存在一个软件必须做出响应的规定截止时间（deadline）；如果没能满足截止时间，那可能导致整个系统的失效。这些就是所谓的硬实时系统。**

> [!note] 「实时」到底是什么意思？（p298 边栏）
> **在嵌入式系统中，real-time 意味着一个系统被仔细地设计与测试，以在所有情况下满足规定的时序保证。这个含义与 web 上对 real-time 一词的更含糊用法形成对照**——后者描述的是**服务器向客户端推送数据、以及没有硬性响应时间约束的流处理**（见第 11 章）。
> 例：**如果你车上的车载传感器检测到你正在经历一次碰撞，你肯定不希望安全气囊的弹出因为气囊释放系统中一次不合时宜的 GC 暂停而被延迟。**

| 提供实时保证需要什么 | 代价 |
|---|---|
| **RTOS**：一个允许进程以保证的 CPU 时间配额在指定间隔内被调度的实时操作系统 | **需要软件栈所有层面的支持** |
| **库函数必须记录它们的最坏情况执行时间** | 文档与验证成本高 |
| **动态内存分配可能被限制或彻底禁用**（实时垃圾收集器确实存在，但应用仍必须确保它不会给 GC 太多工作） | 编程模型受限 |
| **必须进行大量的测试与测量以确保保证被满足** | 工程量巨大 |

> [!warning] 两个常见误解（p298–299）
> 1. **这一切需要大量的额外工作，并严重限制了可用的编程语言、库和工具的范围**（因为大多数语言和工具不提供实时保证）。**出于这些原因，开发实时系统非常昂贵，它们最常用于安全关键的嵌入式设备。**
> 2. **而且，"real-time" 并不等同于 "high-performance"。** 事实上，**实时系统的吞吐量可能更低**，因为它们必须把及时响应置于一切之上（另见 "Latency and Resource Utilization" p286）。
> **对于大多数服务端数据处理系统，实时保证在经济上不适用、也不合适。** 因此，**这些系统必须忍受在非实时环境中运行所带来的暂停与时钟不稳定。**

###### Limiting the impact of garbage collection（p299）

> [!tip] 不追求硬实时也能缓解（p299）
> **进程暂停的负面影响可以在不求助于昂贵的实时调度保证的情况下被缓解。语言运行时在何时调度垃圾收集方面有一定的灵活性**，因为它们可以**随时间跟踪对象分配的速率和剩余的空闲内存。**

| 手段 | 机制 |
|---|---|
| **把 GC 暂停当作一次节点的短暂计划内停机** | **一个正在兴起的想法是把 GC 暂停看成一次节点的短暂计划内停机，并在一个节点忙于回收垃圾时让其他节点处理来自客户端的请求。如果运行时能警告应用某个节点即将需要一次 GC 暂停，应用就可以停止向该节点发送新请求，等它处理完未完成的请求，然后在没有请求进行中时执行 GC。** **这个技巧向客户端隐藏了 GC 暂停，并降低了响应时间的高百分位** [70, 71]。**一些对延迟敏感的金融交易系统** [72] **使用这种做法。** |
| **只用 GC 处理短命对象 + 周期性重启** | **这种做法的一个变体是只把垃圾收集器用于短命对象（它们回收得很快），并在进程积累到需要对长命对象做一次完整 GC 之前周期性地重启进程** [65, 73]。**一次重启一个节点，并可以在计划重启之前先把流量从这个节点挪走，就像滚动升级那样**（见第 4 章）。 |

- > [!note] 注意分寸
> **这些措施无法完全阻止垃圾收集暂停，但它们能有效地减少其对应用的影响。**

> [!question] 第 8.2 节自测
> 1. 八个依赖时钟的问题里，前四个与后四个的性质区别？为什么这个区别决定用哪种时钟？
> 2. 分布式系统里时间棘手的两个原因（有延迟 & 各机有石英钟）；NTP 的上层时间源是什么？
> 3. time-of-day clock 的 API（Linux / Java）、epoch 定义、为什么不适合测量经过时间（跳变 + 忽略闰秒）。
> 4. monotonic clock 的 API、为什么绝对值与跨机比较都无意义、多 CPU 插槽的注意事项。
> 5. NTP 的 slewing：最多加减多少百分比？能否让单调时钟跳变？
> 6. Google 的 200 ppm 漂移假设：30 秒同步一次 = 多少？一天同步一次 = 多少？
> 7. 互联网上 NTP 最小误差约 35 ms、尖峰约 1 秒这两个数字；MiFID II 的 100 微秒要求靠什么达成（GPS 接收器 + PTP + 仔细的部署监控）？
> 8. 为什么错误的时钟容易不被发现？它更可能导致什么（静默数据丢失 vs 戏剧性崩溃）？该监控什么、超标后怎么办？
> 9. 图 8-3 的具体数字（节点 1 与 3 偏差 <3 ms；42.004 vs 42.003）；为什么节点 2 会丢弃 `x = 2`？
> 10. LWW 的三个根本问题；逻辑时钟 vs 物理时钟的定义差别。
> 11. 为什么本地 NTP 每分钟同步也仍可能有几毫秒漂移、公网几十毫秒、拥塞时 >100 ms？
> 12. TrueTime 返回什么？置信区间不重叠时的推断规则；Spanner 为什么故意等待区间的长度？Google 的 7 ms 是怎么来的？
> 13. 为什么全局单调递增事务 ID 在分布式下是瓶颈？事务 ID 必须满足什么因果性质？Snowflake 这类生成器为什么不够？
> 14. 那段租约循环代码的两个 bug；线程在 `lease.isValid()` 附近暂停 15 秒会发生什么？
> 15. 七类进程暂停来源，记住 GC 可达数分钟、VM 热迁移、steal time、thrashing、SIGSTOP 这几个关键字。
> 16. 硬实时 vs 高吞吐的区别；"real-time" 在嵌入式与 web 语境下的含义差别。
> 17. 两种降低 GC 影响的办法（当作计划内停机 / 只用 GC 处理短命对象 + 滚动重启）。

#### 8.3 Knowledge, Truth, and Lies（p300）

> [!abstract] 到目前为止的处境
> **本章至此我们已经探索了分布式系统与单机程序不同的诸多方式：没有共享内存，只有一个延迟可变的不可靠网络上的消息传递，而且系统可能遭受部分失效、不可靠的时钟和进程暂停。**
> **如果你不习惯分布式系统，这些问题的后果会令人深刻地迷失方向。**
> - **网络中的一个节点无法确切地知道任何事情——它只能基于它通过网络收到（或没收到）的消息做出猜测。**
> - **一个节点只能通过与之交换消息来弄清另一个节点处于什么状态**（它存了什么数据、它是否正常工作等）。**如果远端节点没有响应，就没有办法知道它处于什么状态，因为网络中的问题无法可靠地与节点自身的问题区分开。**

> [!question] 这些讨论几乎到了哲学层面
> **在我们的系统中，我们知道什么是真、什么是假？如果感知与度量的机制都不可靠，我们对那种知识能有多确定？软件系统是否应当服从我们期待于物理世界的那些定律，例如因果？**
> **幸运的是，我们不需要一路走到搞清生命的意义。在分布式系统中，我们可以陈述我们关于行为的假设（即系统模型，system model），并把实际的系统设计成满足那些假设。算法可以被证明在某个系统模型下正确运行。**
> **这意味着即使底层系统模型提供极少的保证，可靠的行为依然是可以达成的。** 然而，**尽管在一个不可靠的系统模型中让软件表现良好是可能的，做到这一点并不简单。**

> [!tip] 承上启下
> **本章余下部分我们进一步探索分布式系统中「知识」与「真相」的概念**，这会帮助我们思考**我们可以做出什么样的假设、以及我们可能想要提供什么样的保证**。**在第 9 章我们会转而考察一些分布式系统算法的例子，它们在特定假设下提供特定的保证。**

##### 8.3.1 The Truth Is Defined by the Majority（p300）

> [!abstract] 三个故事（p300–301）
> **故事一（非对称故障）：** 设想一个带有非对称故障的网络：**一个节点能收到所有发给它的消息，但该节点发出的任何外发消息都被丢弃或延迟** [19]。**尽管这个节点工作得好好的、并在收到其他节点的请求，其他节点却听不到它的响应。过了一段时间超时后，其他节点就宣布它死了**——因为它们没有收到这个节点的消息。局面像一个噩梦般展开：**这个半失联的节点被拖向墓地，一边踢打一边尖叫「我没死！」——但既然没人听得见它的尖叫，送葬队伍就带着坚忍的决心继续前进。**
> **故事二（稍微不那么噩梦的版本）：** 在稍微不那么可怕的情形里，**这个半失联节点可能注意到它发出的消息没有被其他节点确认，于是意识到网络中一定有故障。尽管如此，它还是被其他节点错误地宣布死亡，而这个半失联节点对此无能为力。**
> **故事三（GC 暂停）：** 设想一个节点经历了一次长时间的 stop-the-world GC 暂停。**该节点的所有线程都被 GC 抢占并暂停了一分钟，于是没有任何请求被处理、没有任何响应被发出。** 其他节点**等待、重试、渐渐失去耐心，最后宣布这个节点死亡并把它抬上灵车。终于，GC 结束了，该节点的线程若无其事地继续执行。其他节点惊讶地看着这个本应已经死去的节点从棺材里探出头来、精神抖擞、并开始愉快地与旁观者聊天。** **一开始，这个刚 GC 完的节点甚至没有意识到整整一分钟已经过去了、而且它被宣布死亡了——从它的视角看，自从上次与其他节点交谈以来几乎没过去什么时间。**

> [!warning] 故事的寓意（p301）
> **这些故事的寓意是：一个节点未必能信任它自己对处境的判断。**
> **一个分布式系统不能排他地依赖单个节点**，因为**一个节点可能在任何时候失败，从而可能让整个系统卡住且无法恢复**。
> **相反，许多分布式算法依赖一个 quorum（法定人数），即在节点之间投票**（见第 5 章 "Quorums for reading and writing" p179）：**决策需要来自若干节点的最少票数，以减少对任何一个特定节点的依赖。**

| 要点 | 说明 |
|---|---|
| **包括「宣布节点死亡」这件事** | **这包括关于宣布节点死亡的决策。如果一个 quorum 的节点宣布另一个节点死亡，那么它就必须被认为是死的，即使那个节点依然强烈地感觉自己活着。这个个体节点必须服从 quorum 的决定并下台。** |
| **最常见的 quorum 形式** | **最常见地，quorum 是「多于半数」的绝对多数（尽管其他种类的 quorum 也是可能的）。** |
| **为什么安全** | **多数派 quorum 允许系统在个别节点失效时继续工作**（**三个节点可以容忍一个失效；五个节点可以容忍两个失效**）。**然而它仍然是安全的，因为系统中只能存在一个多数派——不可能同时存在两个做出冲突决策的多数派。** |
| **去向** | **我们会在第 9 章讨论共识算法时更详细地讨论 quorum 的使用。** |

###### The leader and the lock（p301）

- **常见地，一个系统要求某种东西只能存在一个。例如：**
  1. **只允许一个节点作为某个数据库**分区**的主节点**，以避免**脑裂（split brain）**（见 "Handling Node Outages" p156）；
  2. **只允许一个事务或客户端持有某个特定资源或对象的锁**，以防止并发写入把它写坏；
  3. **只允许一个用户注册某个特定用户名**，因为用户名必须唯一地标识一个用户。

> [!warning] 实现它需要小心
> **在分布式系统中实现这一点需要小心：即使一个节点相信自己是「天选之子」（该分区的主节点、锁的持有者、成功抢到用户名的那个请求的处理者），这也不必然意味着一个 quorum 的节点同意！**
> **一个节点可能从前曾经是主节点，但如果其他节点在此期间宣布它死亡**（例如由于网络中断或 GC 暂停），**它可能已经被贬黜，而另一个主节点可能已经被选出来了。**
> **如果一个节点继续以「天选之子」的身份行事，即使多数节点已经宣布它死亡，在一个没有被仔细设计的系统里它可能引发问题。这样一个节点可以以它自封的身份向其他节点发消息，如果其他节点相信了它，整个系统可能做出错误的事情。**

> [!info] 建议复习原书图表：第 302 页 - 图 8-4
> **分布式锁的一个错误实现：客户端 1 在租约已过期后仍以为自己持有有效的租约，于是把存储中的文件写坏了。**
> - **举例：假设你想确保一个存储服务里的文件在同一时刻只能被一个客户端访问**，因为如果多个客户端同时写它，这个文件就会损坏。**你试图通过要求客户端在访问该文件之前先从锁服务获取一份租约来实现这一点。**
> - **问题正是我们在 "Process Pauses" p295 讨论过的那类的一个例子：如果持有租约的客户端被暂停得太久，它的租约到期了。另一个客户端才能获得同一个文件的租约，并开始写这个文件。当那个被暂停的客户端回来时，它（错误地）相信它仍然持有一份有效的租约，于是也去写这个文件。结果，这两个客户端的写互相冲突，把文件写坏了。**
> - > [!warning] 这不是理论问题：**HBase 曾经就有这个问题** [74, 75]。

###### Fencing tokens（p303）

> [!abstract] 目标与手段
> **当使用一个锁或租约来保护对某个资源的访问时**（例如图 8-4 中的文件存储），**我们需要确保一个处于「自己是天选之子」这一错误信念下的节点无法破坏系统的其余部分。**
> **一种相当简单却能达成这个目标的技术称为 fencing（栅栏），如图 8-5 所示。**

| 步骤 | 内容 |
|---|---|
| **发放令牌** | **让我们假定：每当锁服务授予一个锁或租约时，它同时返回一个 fencing token（栅栏令牌），那是一个「每次授予锁时都递增」的数字**（例如由锁服务递增）。 |
| **携带令牌** | **然后我们可以要求：客户端每次向存储服务发送写请求时，都必须带上它当前的 fencing token。** |
| **服务端校验** | 在图 8-5 中：**客户端 1 以获得令牌 33 的租约开始，然后它进入一次长时间的暂停、租约到期。客户端 2 获得令牌为 34 的租约（数字总是递增），然后把它带着 34 号的写请求发给存储服务。之后，客户端 1 复活并发来它的写，带着令牌值 33。然而，存储服务器记得它已经处理过一个更高的令牌号（34）的写，于是它拒绝这个带着 33 的请求。** |

> [!info] 建议复习原书图表：第 303 页 - 图 8-5
> **只按递增的 fencing token 顺序接受写，就能让对存储的访问变得安全：服务端记住已处理过的最高令牌，任何带着更老令牌的写都被拒绝。**

> [!tip] 工程细节（p303–304）
> - **如果把 [[ZooKeeper]] 用作锁服务，事务 ID `zxid` 或节点版本 `cversion` 都可以用作 fencing token。因为它们被保证单调递増，所以具备所需的性质** [74]。
> - > [!warning] 关键点：**必须由资源自己在服务端主动检查令牌**
> > **注意这个机制要求资源本身主动参与检查令牌：通过拒绝任何带着比已处理过的令牌更老的令牌的写——仅仅依赖客户端自己检查自己的锁状态是不够的。**
> > **对于那些并不显式支持 fencing token 的资源，你可能仍能绕过这个限制**（例如，在文件存储服务的情形下，**你可以把 fencing token 放进文件名里**）。**然而，某种形式的检查是必要的，以避免在锁的保护之外处理请求。**
> - **在服务端检查令牌看似是一个缺点，但这可以说是件好事：一个服务假定它的客户端永远行为良好是不明智的**，因为**这些客户端的运行者往往与运行这个服务的人有着非常不同的优先次序** [76]。**因此，任何服务保护自己免受偶然恶意的客户端伤害都是一个好主意。**

##### 8.3.2 Byzantine Faults（p304）

> [!abstract] 从「无意犯错」到「蓄意破坏」
> **fencing token 可以检测并阻止一个无意中犯错的节点**（例如因为它还没发现自己租约已过期）。**然而，如果这个节点蓄意想颠覆系统的保证，它可以轻易地通过发送带有伪造 fencing token 的消息来做到这一点。**
> **本书中我们假定节点是不可靠但诚实的：它们可能很慢或从不响应（由于故障），它们的状态可能过时（由于 GC 暂停或网络延迟），但我们假定如果一个节点确实响应了，它说的是「真话」：就它最好的知识而言，它在按协议规则行事。**

> [!warning] 定义：Byzantine fault（拜占庭故障）
> **如果节点有可能「撒谎」（发送任意错误的或被破坏的响应），分布式系统问题就变得困难得多**——例如，**如果一个节点可能声称它收到了某条特定的消息，而实际上它没有**。**这种行为被称为 Byzantine fault（拜占庭故障），在这种互不信任的环境中达成共识的问题被称为 Byzantine Generals Problem（拜占庭将军问题）** [77]。

###### The Byzantine Generals Problem（p304）

- **拜占庭将军问题是所谓的 Two Generals Problem（两将军问题）的一个推广** [78]，后者想象这样一个局面：**两位将军需要对一个作战计划达成一致。由于他们在两个不同的地点扎营，他们只能通过信使通信，而信使有时会被延迟或丢失（就像网络中的包）。** 我们将在第 9 章讨论这个共识问题。
- **在这个问题的拜占庭版本中，有 $n$ 位将军需要达成一致，而他们的事业受到如下事实的阻碍：他们中间有一些叛徒。大多数将军是忠诚的，因而发送真实的消息，但叛徒可能试图通过发送伪造或不真实的消息（同时努力不被发现）来欺骗和迷惑其他人。事先并不知道谁是叛徒。**

> [!note] 名字的来历（有趣的冷知识，p304）
> **拜占庭是一座古希腊城市，后来成为君士坦丁堡，位于今天土耳其的伊斯坦布尔。并没有任何历史证据表明拜占庭的将军比别处的将军更倾向于阴谋背叛。**
> **相反，这个名字来自 Byzantine 一词的「过分复杂、官僚、阴险」这个含义，它早在计算机之前就被用在政治语境里** [79]。**Lamport 想选一个不会冒犯任何读者的国籍，有人建议他说把它叫 The Albanian Generals Problem（阿尔巴尼亚将军问题）可不是个好主意** [80]。

> [!abstract] Byzantine fault-tolerant 的定义与适用场合
> **如果一个系统即使某些节点发生故障且不遵守协议、或者有恶意攻击者在干扰网络，它仍能正确地继续运行，那么它就是 Byzantine fault-tolerant（拜占庭容错的）。** 这种关切在某些具体场合是相关的：

| 场合 | 说明 |
|---|---|
| **航空航天** | **计算机的内存或 CPU 寄存器中的数据可能被辐射损坏，导致它以任意不可预测的方式响应其他节点。由于一次系统失效的代价极高**（**例如一架飞机坠毁并让机上所有人丧生，或一枚火箭与国际空间站相撞**），**飞行控制系统必须容忍拜占庭故障** [81, 82]。 |
| **多组织参与** | **在一个有多个参与组织的系统中，某些参与者可能试图欺骗或欺诈他人。在这种情形下，一个节点简单地信任另一个节点的消息是不安全的**，因为它们可能是带着恶意被发出的。**例如，像比特币和其他区块链这样的点对点网络可以被看成一种让互不信任的各方就「某笔交易是否发生」达成一致、而不依赖中央权威的方式** [83]。 |

> [!tip] 而我们为什么不常用它？（p305）
> **然而，在本书讨论的这类系统中，我们通常可以安全地假定不存在拜占庭故障。在你的数据中心里，所有节点都归你的组织控制（因此它们大体可以被信任），而且辐射水平足够低、内存损坏不是一个主要问题。**
> **让系统具备拜占庭容错能力的协议是相当复杂的** [84]，**而容错的嵌入式系统依赖来自硬件层面的支持** [81]。**在大多数服务端数据系统中，部署拜占庭容错解决方案的成本使得它们不切实际。**
> **Web 应用确实需要预期受终端用户控制的客户端（例如浏览器）的任意恶意行为。这就是为什么输入校验、消毒（sanitization）和输出转义如此重要：例如为了防范 SQL 注入与跨站脚本。然而，我们通常在这里并不使用拜占庭容错协议，而只是让服务器成为判定「哪些客户端行为是允许的、哪些不是」的权威。在点对点网络中，由于不存在这样的中央权威，拜占庭容错就更相关了。**

> [!warning] 两个常见误解（p305–306）
> 1. **软件中的一个 bug 可以被看作一个拜占庭故障，但如果你把同一份软件部署到所有节点，那么拜占庭容错算法救不了你。** **大多数拜占庭容错算法要求超过三分之二的节点（supermajority）正确工作**（**即如果你有四个节点，最多一个可能故障**）。**为了用这种方式防范 bug，你必须拥有同一软件的四份独立实现，并指望一个 bug 只出现在四份实现中的一份里。**
> 2. **类似地，如果一个协议能保护我们免受漏洞、安全入侵和恶意攻击，那会很有吸引力。不幸的是这同样不现实**：**在大多数系统中，如果攻击者能够攻陷一个节点，他们大概也能攻陷所有节点**，因为它们大概在运行同样的软件。**因此，传统机制（认证、访问控制、加密、防火墙等等）仍然是对抗攻击者的主要保护手段。**

###### Weak forms of lying（p306）

> [!tip] 务实的中间路线
> **尽管我们假定节点大体是诚实的，在软件里加上一些防范「弱形式撒谎」的机制仍然值得**——例如**由于硬件问题、软件 bug 和错误配置导致的无效消息**。**这类保护机制不是完全的拜占庭容错**（**它们扛不住一个坚定的对手**），**但它们是通往更好可靠性的简单而务实的步骤。** 例如：

| 措施 | 说明 |
|---|---|
| **应用层校验和** | **由于硬件问题、或操作系统/驱动/路由器中的 bug，网络包偶尔会被损坏。通常被损坏的包会被内建于 TCP 和 UDP 的校验和抓住，但有时它们躲过检测** [85, 86, 87]。**简单的措施通常足以防护这类损坏，例如应用层协议里的校验和。** |
| **输入校验 / 大小限制** | **一个公开可访问的应用必须仔细地消毒任何来自用户的输入**，例如**检查一个值是否落在合理范围内、限制字符串的长度以防止通过大量内存分配造成的拒绝服务。** 一个位于防火墙之后的内部服务也许能逃过更严格严格的输入检查，**但做一些基本的健全性检查（例如在协议解析中** [85]**）是个好主意。** |
| **NTP 多服务器** | **NTP 客户端可以被配置多个服务器地址。同步时客户端联系所有地址，估计它们的误差，并检查多数服务器是否就某个时间范围达成一致。只要大多数服务器没问题，一个报告错误时间的、配置错误的 NTP 服务器就会被检测为离群值，并被排除在同步之外** [37]。**使用多个服务器使得 NTP 比只用单个服务器更健壮。** |

##### 8.3.3 System Model and Reality（p306）

> [!abstract] 为什么要系统模型
> **许多算法被设计出来解决分布式系统问题**——例如**我们将在第 9 章考察共识问题的解决方案。为了有用，这些算法需要容忍本章讨论过的分布式系统的各种故障。**
> **算法需要被写得不那么严重依赖其运行所在的硬件与软件配置的细节。这反过来要求我们形式化地描述我们预期会发生哪类故障。我们通过定义一个 system model（系统模型）来做这件事：它是一个抽象，描述了算法可以假定哪些东西。**

**在时间假设方面，常用的三种系统模型：**

| 模型 | 定义 | 评价 |
|---|---|---|
| **Synchronous model（同步模型）** | **同步模型假定有界的网络延迟、有界的进程暂停和有界的时钟误差。这并不意味着时钟被精确同步、或网络延迟为零；它只是意味着你知道网络延迟、暂停和时钟漂移永远不会超过某个固定的上界** [88]。 | **同步模型并不是大多数实际系统的现实模型**，因为（如本章讨论的）**无界的延迟与暂停确实会发生。** |
| **Partially synchronous model（部分同步模型）** | **部分同步意味着一个系统在大多数时候表现得像一个同步系统，但它有时会超出网络延迟、进程暂停和时钟漂移的界限** [88]。 | **这是许多系统的现实模型**：**大多数时候网络和进程表现得相当好——否则我们永远做不成任何事情——但我们必须考虑到任何时序假设都可能偶尔被粉碎。当这种情况发生时，网络延迟、暂停和时钟误差可能变得任意大。** |
| **Asynchronous model（异步模型）** | **在这个模型里，算法不允许做任何时序假设——事实上它连时钟都没有（因此它不能使用超时。有些算法可以为异步模型而设计，但它非常受限。** | 最弱、最难编程 |

**除了时序问题，我们还必须考虑节点失效。节点的三种最常见系统模型：**

| 模型 | 定义 |
|---|---|
| **Crash-stop faults（崩溃-停止）** | **在 crash-stop 模型中，算法可假定一个节点只有一种失效方式，即崩溃。这意味着该节点可能在任何时刻突然停止响应，此后就永远消失了——它再也不会回来。** |
| **Crash-recovery faults（崩溃-恢复）** | **我们假定节点可能在任何时刻崩溃，并可能在某个未知的时间之后重新开始响应。在 crash-recovery 模型中，节点被假定拥有能跨崩溃保存的稳定存储（即非易失性磁盘存储），而内存中的状态被假定会丢失。** |
| **Byzantine (arbitrary) faults（拜占庭/任意）** | **节点可能 absolutely 做任何事，包括试图欺骗和蒙蔽其他节点**，如上一节所述。 |

> [!tip] 最有用的组合
> **为了建模真实系统，带有 crash-recovery 故障的部分同步模型通常是最有用的模型。** 但分布式算法如何对付那个模型呢？

###### Correctness of an algorithm（p308）

- **为了定义一个算法正确的含义，我们可以描述它的性质（properties）。** 例如，**一个排序算法的输出具有这样的性质：对于输出列表中任意两个不同元素，更靠左的那个元素比更靠右的那个元素小。** 那只是**定义「一个列表是有序的」意味着什么的一种形式化方式。**
- **类似地，我们可以写下我们对一个分布式算法所期望的性质，用以定义它正确意味着什么。** 例如，**如果我们正在为一个锁生成 fencing token（见 "Fencing tokens" p303），我们可能要求该算法具有下列性质：**

| 性质 | 定义 |
|---|---|
| **Uniqueness（唯一性）** | **两次获取 fencing token 的请求不会返回相同的值。** |
| **Monotonic sequence（单调序列）** | **如果请求 $x$ 返回了令牌 $t_x$，请求 $y$ 返回了令牌 $t_y$，并且 $x$ 在 $y$ 开始之前完成，那么 $t_x < t_y$。** |
| **Availability（可用性）** | **一个请求 fencing token 且没有崩溃的节点最终会收到一个响应。** |

> [!note] 「正确」的定义
> **如果一个算法在某系统模型中所有被假定可能发生的情况下都始终满足它的性质，那么它在该系统模型中是正确的。**
> **但这怎么讲得通呢？如果所有节点都崩溃了，或者所有网络延迟突然变为无限长，那么没有任何算法能做成功任何事情。**

###### Safety and liveness（p308）

> [!abstract] 两类性质的划分
> 为了澄清局面，值得区分两类不同的性质：**在上面的例子里，uniqueness 和 monotonic sequence 是安全性质（safety），但 availability 是活性性质（liveness）。**
> **区分这两类性质的线索是什么？一个明显的特征是活性性质的定义中往往包含「最终（eventually）」这个词。**（**而且是的，你猜到了——**最终一致性** 是一个活性性质** [89]。）

| 概念 | 通俗说法 | 精确界定 [90] |
|---|---|---|
| **Safety（安全性）** | **非正式地定义为「不会有坏事发生」** | **如果一个安全性质被违反，我们可以指出它被破坏的那个具体时刻**（例如，**如果唯一性被违反，我们可以识别出返回了重复 fencing token 的那次具体操作**）。**在一个安全性质被违反之后，这个违反无法被撤销——损害已经造成了。** |
| **Liveness（活性）** | **「某件好事最终会发生」** | **一个活性性质则是反过来：它可能在某个时刻不成立**（例如，**一个节点可能已经发出了请求但还没有收到响应**），**但总有可能它在未来被满足**（即**通过收到一个响应**）。 |

> [!warning] 别把非正式说法太当真
> **最好不要过分解读那些非正式定义，因为「好」与「坏」的含义是主观的。安全性与活性的实际定义是精确且数学化的** [90]。

> [!tip] 区分二者的最大好处（p308–309）
> 1. **对于分布式算法，通常要求安全性质在系统模型的所有可能情形下始终成立** [88]。也就是说，**即使所有节点崩溃、或整个网络失效，算法仍必须确保它不会返回一个错误的结果**（即**安全性质依然被满足**）。
> 2. **然而对活性性质，我们被允许加上条件**：例如我们可以说，**只有在多数节点尚未崩溃、且网络最终从中断中恢复的情况下，一个请求才需要收到响应。**
> 3. **部分同步模型的定义要求系统最终回到同步状态**——**即任何一段网络中断只持续有限的时间，然后就被修好了。**

###### Mapping system models to the real world（p309）

> [!abstract] 有价值，但不等于现实
> **安全性质与活性性质、以及系统模型，对于推理一个分布式算法的正确性非常有用。然而，当在实践里实现一个算法时，现实的混乱事实又会回来咬你，而且你会清楚地发现系统模型只是现实的一个简化抽象。**

| 抽象假设 | 现实的反例 |
|---|---|
| **crash-recovery 模型通常假定稳定存储中的数据能跨崩溃存活** | **那么，如果磁盘上的数据损坏了，或者数据因为硬件错误或错误配置被抹掉了** [91]**会怎样？如果一台服务器有固件 bug，即使硬盘被正确连接，重启后却认不出它的硬盘** [92]**会怎样？** |
| **quorum 算法依赖一个节点记得它声称存过的数据** | **如果一个节点可能「失忆」并忘记此前存储的数据，那就破坏了 quorum 条件，从而破坏了算法的正确性。也许我们需要一个新的系统模型，在其中我们假定稳定存储大体能跨崩溃存活，但有时也可能丢失。但那个模型会变得更难推理。** |

> [!note] 理论与工程的分工（p309–310）
> **一个算法的理论描述可以声明某些事情被假定不会发生**——**而且在非拜占庭系统中，我们确实必须对能发生和不能发生的故障做一些假设。**
> **然而，一个真实的实现仍然可能需要包含处理「被假定为不可能之事发生了」的代码，即使那种处理可以退化成 `printf("Sucks to be you")` 和 `exit(666)`**——即**让人类运维去收拾残局** [93]。（**这可以说是计算机科学与软件工程之间的差别。**）
> **这并不是说理论上的、抽象的系统模型毫无价值——恰恰相反。它们极其有用**：**它们把真实系统的复杂性蒸馏成一组我们可推理的、可管理的故障，以便我们理解问题并试图系统地解决它。我们可以通过证明算法的性质在某个系统模型中始终成立来证明算法正确。**
> > [!warning] 但别混淆两件事
> > **证明一个算法正确，并不意味着它在真实系统上的实现必然会始终表现正确。** 但**这是非常好的第一步**，因为**理论分析能发现一个算法中的问题，而这些问题在真实系统中可能长期隐藏着，只有当你的假设（例如关于时序的假设）因为不寻常的境况被打破时才会来咬你。**
> > **理论分析与经验性测试同样重要。**

#### 8.4 Summary（p310）

> [!abstract] 第 8 章要点收敛
> **在这一章里我们讨论了分布式系统中可能出现的、范围广泛的问题，包括：**
> - **每当你试图通过网络发送一个包，它都可能丢失或被任意延迟。同样地，回复也可能丢失或被延迟，所以如果你没收到回复，你不知道消息到底有没有到达。**
> - **一个节点的时钟可能与其他节点严重不同步**（**尽管你尽了最大努力去设置 NTP**），**它可能突然向前或向后跳，而且依赖它是危险的，因为你很可能并没有一个关于你时钟误差区间的良好度量。**
> - **一个进程可能在它执行过程中的任何时刻暂停相当长的时间**（**也许由于一个 stop-the-world 垃圾收集器**），**被其他节点宣布死亡，然后在它没有意识到自己曾被暂停的情况下再次活过来。**
>
> **这种部分失效能够发生的事实，正是分布式系统的定义性特征。每当软件试图做任何涉及其他节点的事情，就存在它可能偶尔失败、或随机变慢、或完全不响应（并最终超时）的可能性。**
> **在分布式系统中，我们试图把对部分失效的容忍内建到软件里，使得即使它的某些组成部分坏了，系统作为一个整体仍能继续运行。**

> [!tip] 三个阶段性结论（p310–311）
> 1. **为了容忍故障，第一步是检测故障，但就连这一步也很难。**
> **大多数系统并没有检测一个节点是否失败的精确机制**，所以**大多数分布式算法依赖超时来确定一个远端节点是否仍然可用。**
> **然而，超时无法区分网络故障与节点故障**，而且**可变的网络延迟有时会导致一个节点被错误地怀疑已经崩溃。**
> **此外，有时一个节点可能处于降级状态：例如，一个千兆网络接口可能因为一个驱动 bug 突然掉到 1 Kb/s 的吞吐量** [94]。**这样一个「跛行」但没死的节点，甚至可能比一个干净失败的节点更难对付。**
> 2. **一旦故障被检测到，让一个系统容忍它也不容易**：**没有全局变量、没有共享内存、没有共同知识、也没有机器之间任何其他种类的共享状态。节点甚至连现在几点都无法达成一致，更不用说任何更深刻的事了。**
> **信息能从一个节点流向另一个节点的唯一方式，就是通过那个不可靠的网络来发送它。重大决策不能安全地由单个节点做出**，所以**我们需要那些请求其他节点帮助、并试图让一个 quorum 达成一致的协议。**
> 3. **如果你习惯了在单台计算机那种理想化的数学完美性里写软件**——**同一个操作总是确定性地返回同一个结果**——**那么进入分布式系统的混乱物理现实可能会让人有点震惊。** 反之，**分布式系统工程师往往会把一个能在单机上解决的问题视为平凡** [5]**，而事实上今天一台单机确实能做很多事** [95]。**如果你能避免打开潘多拉的盒子、直接把事情保持在单台机器上，通常是值得这么做的。**
> **然而，正如第 II 部分引言里讨论的，可扩展性并不是想要使用分布式系统的唯一理由。容错**与**低延迟（通过把数据放在地理上靠近用户的位置）**是同样重要的目标，而**这些事情是单个节点无法达成的。**

> [!note] 两个「是不是自然法则」的结论（p311）
> 1. **我们还顺带探索了网络、时钟与进程的不可靠性是不是一条不可避免的自然法则。我们看到它不是**：**给出硬实时响应保证和网络中的有界延迟是可能的，但这样做非常昂贵，并导致硬件资源的利用率降低。**
> **大多数非安全关键系统选择「便宜但不可靠」，而不是「昂贵但可靠」。**
> 2. **我们也触及了超级计算机**：**它们假定组件可靠，因此当一个组件失效时必须整体停机并重启。相比之下，分布式系统可以在服务级别永不中断地一直运行**，因为**所有故障与维护都可以在节点级别被处理**——**至少在理论上是这样。**（**在实践中，如果一个糟糕的配置变更被推送到所有节点，那依然会让一个分布式系统跪下去。**）
> **这一章全部是关于问题的，给了我们一个黯淡的前景。在下一章我们将转向解决方案**，讨论**一些被设计来应对分布式系统中全部问题的算法。**

> [!question] 第 8 章自测
> 1. 三个复述：为什么「跨越网络的延迟是非确定性的」直接导致「你甚至不知道某件事是否成功了」？
> 2. 消极哲学 vs 乐观哲学在本书的位置：第 8 章为什么要把悲观主义开到最大？第 9 章要做什么？
> 3. 图 8-1 的六种情形 + 「超时之后你依然不知道什么」。
> 4. HBase 如何在进程崩溃时不等超时就接管？交换机管理接口这条路在什么条件下被排除？
> 5. 虚构网络的 $2d+r$ 推导；现实中为什么两边都不成立（无界延迟 + 无法保证处理时间）。
> 6. 四个排队点分别是哪里（交换机 / 目标机 CPU / VM 暂停 / TCP 流控发送方）？为什么 VoIP 宁可用 UDP？用「接近容量上限时队列快速堆积」解释为什么高利用率会放大延迟抖动。
> 7. ISDN 的 4,000 帧/秒 / 16 比特 / 250 微秒；为什么 circuit 使延迟有界,却不适合突发流量？
> 8. 静态分区 vs 动态分区各自的成本/收益（电话网 10,000 路 vs 带宽动态抢占、CPU 运行队列）；为什么可变延迟不是自然法则而是一种权衡？
> 9. time-of-day clock 与 monotonic clock 的 API、语义与适用场合；为什么不应该用 time-of-day clock 测量经过时间？
> 10. 200 ppm → 30 秒/一天的漂移数；35 ms 最小误差、1 秒尖峰；闰秒为什么要 smearing？
> 11. 图 8-3 的具体数字；LWW 的三个问题；逻辑时钟为什么比物理时钟安全？
> 12. TrueTime 的 `[earliest, latest]`；Spanner 为什么要等待置信区间长度才提交；7 ms 從何而来？
> 13. 那段租约循环代码的两个问题；七类进程暂停来源；硬实时系统的四项要求与两个常见误解。
> 14. 降低 GC 影响的两种做法（计划内停机 / 短命对象 + 滚动重启）；为什么它们只是缓解而非消除？
> 15. 故事一/二/三（非对称故障 / 半失联觉察 / GC 暂停复活）；寓意为什么是「节点不能信任自己的判断」？
> 16. 多数派 quorum 为什么安全（不可能同时存在两个多数派）？3 个节点容忍 1 个、5 个容忍 2 个。
> 17. 图 8-4 的 HBase 文件损坏漏洞；图 8-5 的 fencing token 机制（33 / 34）；为什么必须服务端检查？
> 18. ZooKeeper 里能用作 fencing token 的两个值（zxid / cversion）。
> 19. 诚实但不可靠 vs 拜占庭；为什么 BFT 要求 >2/3；为什么同源软件的 bug 无法靠 BFT 防住？
> 20. weak forms of lying 的三条务实措施（应用层校验和、输入校验、NTP 多服务器）。
> 21. 三种时序模型（同步 / 部分同步 / 异步）与三种节点故障模型（crash-stop / crash-recovery / Byzantine）的定义；哪一种是建模真实系统最有用的？
> 22. fencing token 算法的三个性质各属 safety 还是 liveness？为什么「最终一致性」是活性性质？
> 23. safety 与 liveness 的精确界别（可否指出被破坏的具体时刻 / 损害是否可撤销）？
> 24. 为什么「证明了算法正确」不等于「实现必然正确」？为什么理论分析与经验性测试同等重要（回忆本节最后一句话）？

### 第 9 章 Consistency and Consensus（p321）

> [!abstract] 本章主线
> 引语（Jay Kreps，*A Few Notes on Kafka and Jepsen*，2013）：
> > 「活着但错，好过正确但死了吗？」（**Is it better to be alive and wrong or right and dead?**）
>
> **如第 8 章所述，分布式系统中很多事情会出错。处理这类故障最简单的办法就是干脆让整个服务失败，给用户看一条错误信息。**
> **如果这个方案不可接受，我们就需要找到容忍故障的办法——也就是，即使某个内部组件出了故障，也能让服务保持正确地运作。**
>
> **本章我们会讨论若干用于构建容错分布式系统的算法与协议的例子。我们会假定第 8 章的所有问题都可能发生：包在网络中可能丢失、重排、重复或被任意延迟；时钟充其量是近似的；节点可能在任何时刻暂停（例如由于垃圾收集）或崩溃。**

> [!tip] 方法论：寻找通用抽象
> **构建容错系统最好的方法是找到一些带有有用保证的通用抽象，把它们实现一次，然后让应用依赖这些保证。** 这与我们在第 7 章处理[[事务]]时用的是同一种方法：**通过使用一个事务，应用可以假装不存在崩溃（atomicity）、没有别人在并发访问数据库（isolation）、存储设备完全可靠（durability）。即使崩溃、竞态与磁盘失效确实会发生，事务抽象隐藏了那些问题，于是应用不必操心它们。**
> **现在我们沿同样的路线继续，寻找能让应用忽略分布式系统某些问题的抽象。例如，对分布式系统而言最重要的抽象之一就是**共识（consensus）**：即**让所有节点在某件事上达成一致。** 正如我们将在本章看到的，**尽管存在网络故障与进程失效，可靠地达成共识是一个出人意料地棘手的问题。**
> **一旦你有了一个共识的实现，应用可以把它用于各种目的。** 例如，假设你有一个单主复制的数据库：**如果主节点死了、你需要切换到另一个节点，剩下的数据节点可以用共识来选出一个新的主节点。** 正如 "Handling Node Outages" p156 讨论的，**只有一个主节点、并且所有节点就谁是主节点达成一致，这一点非常重要。如果两个节点都相信自己是主节点，这种情形被称为脑裂（split brain），它常常导致数据丢失。**

> [!question] 本章的范围与路线图
> - **我们需要理解「能做什么、不能做什么」的边界**：**在某些情形下，系统有可能容忍故障并继续工作；在另一些情形下，这不可能。关于什么是可能的、什么是不可能的，这些界限已经在理论证明与实践实现两方面被深入探索过**，本章会给出那些基本界限的概览。
> - **分布式系统领域的研究者研究这些课题已经几十年了，所以材料很多——我们只能触及表面。本书没有空间深入形式化模型与证明的细节，所以我们将停留在非正式的直觉上。** 参考文献提供了大量额外深度。
> - **本章覆盖面很广，但正如我们将看到的，这些领域其实是深刻相连的：**
>   - **先从最常用的最强一致性模型之一——**线性一致性**（linearizability）开始，并考察它的优缺点**（p324）；
>   - **然后考察在一个分布式系统中对事件排序的问题（"Ordering Guarantees" p339），特别是围绕因果性与全序的那些问题**；
>   - **在第三节（"Distributed Transactions and Consensus" p352）我们会探索如何原子性地提交一个分布式事务，这最终会把我们引向共识问题的解决方案。**

#### 9.1 Consistency Guarantees（p322）

- **在 "Problems with Replication Lag" p161 我们看过了复制数据库中的一些时序问题。如果你在同一时刻看两个数据库节点，你很可能在两个节点上看到不同的数据**，因为**写请求在不同时间到达不同节点。**
- > [!warning] 注意这条适用的范围
> **这些不一致无论数据库使用哪种复制方法都会发生**（**单主、多主或无主复制**）。
> **大多数复制数据库至少提供最终一致性**，它的含义是：**如果你停止向数据库写入、并等待某个未指明长度的时间，那么最终所有读请求都会返回同一个值** [1]。**换句话说，这种不一致是临时的，它最终会自己解决**（**假定网络中的任何故障最终也被修好了**）。
> **给最终一致性起个更好的名字也许是「收敛（convergence）」，因为我们期望所有副本最终收敛到相同的值** [2]。

> [!question] 但这是一个非常弱的保证
> **它完全没有说明副本什么时候会收敛。在收敛之前的时间里，读可能返回任何东西或什么都不返回** [1]。
> 例如，**如果你写了一个值、然后立刻再读一次，没有任何保证说你会读到刚写的值**，因为**这个读可能被路由到了另一个副本**（见 "Reading Your Own Writes" p162）。
> **最终一致性对应用开发者来说很难对付，因为它与一个普通单线程程序里变量的行为差别太大。** 如果你给一个变量赋值、然后在不久之后读它，**你不会期望读回旧值、或者读失败。** 一个数据库表面上看起来像一个你可以读写的变量，但**实际上它的语义要复杂得多** [3]。
> **当使用一个只提供弱保证的数据库时，你需要不断地意识到它的局限，并且不要意外地假设过多。bug 往往是微妙的、也很难靠测试发现**，因为**应用在大多数时候工作良好。最终一致性的边界情形只有在系统中出现故障（例如网络中断）或在高并发下才会显现出来。**

> [!abstract] 本章要做的事（p323）
> **在这一章里我们将探索数据系统可以选择提供的更强的一致性模型。它们不是免费的：带更强保证的系统可能有更差的性能、或比弱保证的系统更不容错。**
> **尽管如此，更强的保证是有吸引力的，因为它们更容易被正确使用。一旦你见过几种不同的一致性模型，你就能更好地判断哪一种最适合你的需求。**

> [!note] 与事务隔离级别的对照（易混，必考）
> **分布式一致性模型与我们先前讨论过的事务隔离级别层次之间有一些相似性** [4, 5]（**见 "Weak Isolation Levels" p233**）。**但尽管有些重叠，它们大体上是互不关心的关注点：**
> - **事务隔离主要是为了避免由于并发执行的事务造成的竞态条件**；
> - **而分布式一致性主要面对的是在延迟与故障面前，如何协调副本的状态。**

#### 9.2 Linearizability（p324）

> [!abstract] 动机与定义
> **在一个最终一致的数据库里，如果你在同一时刻问两个不同的副本同一个问题，你可能得到两个不同的答案。这令人困惑。如果数据库能给出「只存在一个副本（即只有一份数据拷贝）」的假象，那不是简单得多吗？于是每个客户端都会有相同的数据视图，你就不必担心复制滞后。**
> **这就是**线性一致性**（linearizability）背后的想法** [6]（**也称为 atomic consistency** [7]**、strong consistency、immediate consistency，或 external consistency** [8]）。**线性一致性的精确定义相当微妙**，我们会在本节余下部分探索它。**但基本思想是让一个系统表现得好像只有一份数据拷贝，并且作用在它上面的所有操作都是原子的。有了这个保证，即使现实中可能存在多个副本，应用也不需要操心它们。**
> **在一个线性一致的系统中，一旦某个客户端成功完成一次写，所有从数据库读数据的客户端都必须能够看到刚写的那个值。维持「只有一份数据」的假象，就意味着保证读到的值是最新的、up-to-date 的值，而不是来自某个陈旧的缓存或副本。**
> > [!tip] 一句话
> > **换句话说，线性一致性是一种「新鲜度保证（recency guarantee）」。**

**为了澄清这个想法，让我们看一个不是线性一致的系统例子（图 9-1）**

> [!info] 建议复习原书图表：第 324 页 - 图 9-1
> **这个系统不是线性一致的，害得足球迷们困惑：Alice 已经刷出了决赛结果，Bob 在她之后刷新却读到了滞后的副本，看到「比赛仍在进行中」。**

- **Alice 和 Bob 坐在同一个房间里，都在用手机查看 2014 年 FIFA 世界杯决赛的结果。就在最终比分刚刚宣布之后，Alice 刷新页面、看到了冠军揭晓，并激动地告诉了 Bob。Bob 难以置信地在自己的手机上点了重新加载，但他的请求被发到了一个滞后的数据库副本，于是他的手机显示比赛仍在进行中。**
- > [!warning] 为什么这是违规（而不是「同时刷新」的巧合）
> **如果 Alice 和 Bob 是同一时刻点的刷新，他们得到两个不同的查询结果就没那么奇怪**，因为**他们不知道各自的请求究竟在什么时候被服务器处理了。**
> **然而，Bob 知道自己在听到 Alice 惊呼最终比分之后才点的刷新（发起了他的查询），因此他期望他的查询结果至少与 Alice 的一样新。他的查询返回了一个陈旧结果这一事实，就违反线性一致性。**

##### 9.2.1 What Makes a System Linearizable?（p325）

**为了更好地理解线性一致性，让我们看更多例子。图 9-2 展示三个客户端在一个线性一致的数据库里并发读写同一个键 `x`。**

- **在分布式系统文献里，`x` 被称为一个 register（寄存器）**——**在实践中，它可以是键值存储里的一个键、关系数据库里的一行、或文档数据库里的一个文档。**
- **每条 bar 表示一个客户端发出的一个请求：bar 的起点是请求被发出的时刻，终点是客户端收到响应的时刻。由于网络延迟可变，客户端并不知道数据库究竟在什么时候处理了它的请求——它只知道这件事一定发生在「客户端发出请求」与「收到响应」之间的某个时刻。**
> [!note] 一个微妙细节（脚注 i）
> ^i^ **这张图假设存在一个由横轴表示的全局时钟。尽管真实系统通常没有精确的时钟（见 "Unreliable Clocks" p287），这个假设是可以接受的：为了分析一个分布式算法，我们可以假装存在一个精确的全局时钟，只要算法本身无法访问它** [47]。**相反，算法只能看到一个由石英振荡器与 NTP 产生的、被扭曲的实时近似值。**
> ^ii^ **一个「读如果与写并发则可能返回旧值或新值」的 register 被称为 regular register** [7, 25]。

**操作记号（p326）**

| 操作 | 含义 |
|---|---|
| **`read(x) ⇒ v`** | **客户端请求读 register `x` 的值，数据库返回值 `v`。** |
| **`write(x, v) ⇒ r`** | **客户端请求把 register `x` 设为值 `v`，数据库返回响应 `r`（可以是 ok 或 error）。** |

**在图 9-2 中，`x` 初值为 0，客户端 C 执行一次写请求把它设为 1。与此同时，客户端 A 和 B 在不断轮询数据库读最新值。A 和 B 的读可能得到什么样的响应？**

| 情形 | 结论与理由 |
|---|---|
| **A 的第一次读** | **它在写开始之前完成，所以它确定地必须返回旧值 0。** |
| **A 的最后一次读** | **它在写完成之后开始，于是如果 database 是线性一致的，它确定地必须返回新值 1**：**我们知道这个写一定是被处理的时刻落在写操作的开始与结束之间，而读一定是被处理的时刻落在读操作的开始与结束之间。如果读在写结束之后才开始，那么读一定是在写之后被处理的，因此它必须看到被写入的新值。** |
| **任何与写操作在时间上重叠的读** | **可能返回 0 也可能返回 1**，因为**我们不知道在读被处理的那个时刻，那个写是否已经生效。这些操作与该写是并发的。** |

> [!warning] 但这还不足以完整描述线性一致性（p326）
> **如果与写并发的那些读可以返回旧值或新值，那么读者可能在一个写正在进行的过程中，看到值在新旧之间来回翻转若干次。这就不是我们期望于一个模拟「单份数据拷贝」的系统的东西了。**
> **为了让这个系统线性一致，我们需要再加一个约束，如图 9-3 所示。**
> **在一个线性一致的系统中，我们设想一定存在某个时刻（在写操作的开始与结束之间），`x` 的值在那个时刻原子性地从 0 翻转为 1。于是，如果某个客户端的读返回了新值 1，那么所有后续的读也都必须返回新值，即使那个写操作还没有完成。**
> - **图 9-3 用一个箭头说明了这种时序依赖。客户端 A 是第一个读到新值 1 的。就在 A 的读返回之后，B 开始一次新的读。由于 B 的读严格地发生在 A 的读之后，它也必须返回 1，即使 C 的那个写仍在进行中。**（**这与图 9-1 里 Alice 和 Bob 是同一种情形：在 Alice 读过新值之后，Bob 也期望读到新值。**）

**我们可以进一步细化这张时序图，把每个操作可视化为在某个时刻原子性地生效。图 9-4 [10] 给出了一个更复杂的例子。**

- **除了 read 和 write，图 9-4 中还增加了第三种操作：**
  - **`cas(x, v_old, v_new) ⇒ r`** 表示**客户端请求一次原子的比较-设置（compare-and-set）操作**（见 "Compare-and-set" p245）。**如果 register `x` 的当前值等于 `v_old`，它应当被原子地设为 `v_new`。如果 `x ≠ v_old`，那么这个操作应当让 register 保持不变并返回一个 error。** `r` 是数据库的响应（ok 或 error）。
- **图 9-4 中每个操作都被标上了一条竖线（位于该操作的 bar 内部），位置是我们认为该操作被执行的时间点。这些标记被按一个顺序串起来，其结果必须是针对某个 register 的一个合法的读与写序列（每一次读都必须返回最近一次写所设置的值）。**
- > [!abstract] 线性一致性的要求
> **线性一致性的要求是：把那些操作标记串起来的那些线，必须在时间上始终向前（从左往右）移动，绝不向后。**
> **这个要求保证了我们先前讨论过的新鲜度保证：一旦一个新值被写入或被读到，所有后续的读都会看到那个被写入的值，直到它再次被覆写为止。**

> [!info] 建议复习原书图表：第 327 页 - 图 9-4
> **可视化每个读写「似乎生效」的那个时刻；注意 B 的最后一次读（阴影 bar）不是线性一致的：A 已经在它之前读到了新值 4，所以 B 不允许读到比 A 更旧的值。**

**图 9-4 中有几个值得指出的有趣细节（p328）：**

| 细节 | 说明 |
|---|---|
| **顺序可以对不上发送顺序** | **先是客户端 B 发了一个读 `x` 的请求，然后客户端 D 发请求把 `x` 设为 0，然后客户端 A 发请求把 `x` 设为 1。尽管如此，返回给 B 的读是 1（由 A 写入的值）。这是可以的**：它意味着**数据库先处理了 D 的写，然后处理 A 的写，最后处理 B 的读。尽管这不是请求被发出的顺序，它是一个可接受的顺序**，因为**那三个请求彼此并发。也许 B 的读请求在网络中被稍稍延迟了，于是它直到那两个写之后才到达数据库。** |
| **响应可以迟到** | **在客户端 A 从数据库收到「值 1 写入成功」的响应之前，B 的读就返回了 1。这也是可以的**：它**并不意味着这个值在它被写入之前就被读到了**，它只是**意味着数据库给 A 的 ok 响应在网络中被稍稍延迟了**。 |
| **不假设任何事务隔离** | **这个模型并不假设任何事务隔离：另一个客户端可能在任何时刻修改某个值。** 例如 **C 先读到 1、然后读到 2，因为这个值在那两次读之间被 B 改了。** **一次原子的 compare-and-set（cas）操作可以被用来检查某个值没有被另一个客户端并发地修改**：**B 和 C 的 cas 请求成功了，但 D 的 cas 请求失败了**（**当数据库处理它时，`x` 的值已经不再是 0 了**）。 |
| **违反线性一致的例子** | **B 的最后一次读（在一个阴影 bar 里）不是线性一致的。这个操作与 C 的 cas 写并发，后者把 `x` 从 2 更新到 4。在没有其他请求的情况下，B 的读返回 2 是可以的。然而，客户端 A 在 B 的读开始之前已经读到新值 4 了，所以 B 不被允许读到一个比 A 更旧的值。** 再一次，**这与图 9-1 中 Alice 和 Bob 是同一种情形。** |

> [!tip] 形式化与可测试性（p329）
> **以上是对线性一致性的直觉；形式化定义** [6] **描述得更精确。**
> **通过记录所有请求与响应的时刻、并检查它们是否可以被排成一个合法的顺序，来检验一个系统的行为是否是线性一致的，这是可能的**（**尽管计算上昂贵**）[11]。

###### Linearizability Versus Serializability（p329）

> [!warning] 最容易混淆的一对概念
> **线性一致性很容易与**可串行化**（serializability）混淆**（**见 "Serializability" p251**），因为**这两个词似乎都意味着「可以被排成一个顺序」之类的东西。然而它们是两个相当不同的保证，区分二者很重要：**

| 概念 | 定义 | 范围 |
|---|---|---|
| **可串行化 Serializability** | **它是事务的一种隔离性质**，其中**每个事务可以读写多个对象（行、文档、记录）**（**见 "Single-Object and Multi-Object Operations" p228**）。**它保证事务表现得就像它们以某种串行顺序执行了一样**（**每个事务在下一个事务开始之前运行到结束**）。**这个串行顺序与事务实际运行的顺序不同是可以接受的** [12]。 | **多对象、多操作** |
| **线性一致性 Linearizability** | **它是对某个 register（单个对象）的读与写的一种新鲜度保证。它并不把操作分组进事务**，因此**它不能防止诸如 write skew 这样的问题**（**见 "Write Skew and Phantoms" p246**），**除非你采取额外的措施，例如物化冲突**（**见 "Materializing conflicts" p251**）。 | **单对象、单操作** |

> [!note] 两者的组合
> **一个数据库可以同时提供可串行化与线性一致性，这个组合被称为 strict serializability 或 strong one-copy serializability（strong-1SR）** [4, 13]。
> **基于**两阶段锁 Two-phase locking**（见 "Two-Phase Locking (2PL)" p257）或真正的串行执行（见 "Actual Serial Execution" p252）来实现的可串行化，通常是线性一致的。**
> **然而，**可串行化快照隔离 SSI**（见 "Serializable Snapshot Isolation (SSI)" p261）不是线性一致的**：**按设计，它从一个一致的快照做读，以避免读者与写者之间的锁争用。而一个一致快照的全部要点就在于它不包含比该快照更新的写，因此从一个快照做的读不是线性一致的。**

##### 9.2.2 Relying on Linearizability（p330）

> [!question] 在什么情况下线性一致性有用？
> **查看一场体育比赛的最终比分也许是个无聊的例子**：**在这种情形下，一个落后几秒的结果不太可能造成什么实际伤害。然而，有几个领域里线性一致性是让一个系统正确工作的重要要求。**

###### Locking and leader election（p330）

- **一个使用单主复制的系统需要确保确实只有一个主节点，而不是好几个（**脑裂**）。选出主节点的一种方式是使用一把锁**：**每个启动的节点都试图获取这把锁，成功的那个成为主节点** [14]。
- > [!warning] 无论这把锁怎么实现，它必须是线性一致的
> **所有节点必须就「哪个节点拥有这把锁」达成一致；否则它就没用。**
> **像 Apache [[ZooKeeper]]** [15] **和 etcd** [16] **这样的协调服务经常被用来实现分布式锁与选主。它们用共识算法以容错的方式实现线性一致的操作**（我们将在本章稍后的 "Fault-Tolerant Consensus" p364 讨论这类算法）。
> > ^iii^ **严格来说，ZooKeeper 和 etcd 提供线性一致的写，但读可能是陈旧的**，因为**在默认情况下它们可以由任何一个副本来提供服务。你可以选择请求一次线性一致的读：etcd 把这称为 quorum read** [16]，**而在 ZooKeeper 中你需要在读之前调用 `sync()`** [15]；**另见 "Implementing linearizable storage using total order broadcast" p350。**
> - **实现锁与选主正确仍然有很多微妙细节**（**例如参见 "The leader and the lock" p301 中的 fencing 问题**），**而像 Apache Curator** [17] **这样的库通过在 ZooKeeper 之上提供更高层的配方（recipes）来帮助使用者。**
> - **尽管如此，一个线性一致的存储服务是这些协调任务的基础地基。**
- > [!note] 更细粒度的例子：Oracle RAC
> **分布式锁在一些分布式数据库中也被用在更细的粒度上，例如 Oracle Real Application Clusters（RAC）** [18]。**RAC 对每个磁盘页使用一把锁，多个节点共享同一个磁盘存储系统的访问。由于这些线性一致的锁位于事务执行的关键路径上，RAC 部署通常在数据库节点之间有一张专用的集群互连网络（cluster interconnect）用于通信。**

###### Constraints and uniqueness guarantees（p330）

- **唯一性约束在数据库中很常见**：例如**一个用户名或电子邮件地址必须唯一地标识一个用户**，**在一个文件存储服务里不能有两个文件拥有相同的路径与文件名。**
- > [!abstract] 为什么这需要线性一致性
> **如果你想在写入数据的同时强制这种约束**（**即如果两个人试图并发地用同一个名字创建用户或文件，其中一个会收到一个错误**），**你就需要线性一致性。**
> **这种情形实际上与一把锁类似**：**当一个用户注册你的服务时，你可以把它想成他们在自己选的那个用户名上获取了一把「锁」。这个操作也非常类似于一次原子的 compare-and-set——只要那个用户名还没有被占用，就把它设为声明它的那个用户的 ID。**
> **类似的问题也会出现在你想确保如下事情时**：**一个银行账户余额从不为负**、**你不会卖出比仓库库存更多的商品**、**两个人不会并发地预订同一架航班或同一个剧院里的同一个座位。**
> **这些约束都要求存在一个「所有节点都同意的、最新的」值**（**账户余额、库存水位、座位占用情况**）。

> [!tip] 松 vs 紧
> **在真实应用中，有时可以把这类约束看松一些**（**例如，如果一趟航班超售了，你可以把客户转到另一趟航班，并为不便提供补偿**）。**在这些情形下，线性一致性可能并不需要**，我们将在 **"Timeliness and Integrity" p524 讨论这类被宽松解释的约束。**
> **然而，一个硬性的唯一性约束**（**例如你通常在关系数据库中看到的那种**）**就需要线性一致性。其他种类的约束，例如外键或属性约束，可以在不要求线性一致性的情况下实现** [19]。

###### Cross-channel timing dependencies（p331）

> [!abstract] 一个很容易被忽略的细节（p331）
> **注意图 9-1 中的一个细节：如果 Alice 没有惊呼比分，Bob 就不会知道他的查询结果是陈旧的。他只会几秒钟之后再刷一次页面，最终看到最终比分。这个线性一致性违规之所以被注意到，是因为系统中存在一条额外的通信通道（Alice 的声音与 Bob 的耳朵）。**

**类似情形也会出现在计算机系统里（图 9-5）**

| 步骤 | 数据流 |
|---|---|
| **1–2** | **假设你有一个网站，用户可以上传照片，而一个后台进程会把照片缩放到较低分辨率以便更快下载（缩略图）。这个缩放器（image resizer）需要被显式地指示去执行一次缩放任务，而这个指令是由 web 服务器通过消息队列（见第 11 章）发给缩放器的。** |
| **为什么不全放队列里** | **web 服务器并不把整张照片放进队列，因为大多数消息代理是为小消息设计的，而一张照片可能有好几兆字节。** |
| **真实做法** | **相反，这张照片首先被写入一个文件存储服务，一旦这次写完成，给缩放器的指令才被放进队列。** |

> [!warning] 竞态条件（图 9-5）
> **如果文件存储服务是线性一致的，那么这个系统应该工作良好。如果它不是线性一致的，就存在竞态条件的风险：消息队列（图 9-5 中的第 3 步与第 4 步）可能比存储服务内部的复制更快。在这种情况下，当缩放器去取这张图片（第 5 步）时，它可能看到旧版本的图片、或者什么都不看到。如果它处理的是旧版本的图片，那么文件存储里的全尺寸图与缩放后的图就会永久性地不一致。**
> **这个问题之所以出现，是因为 web 服务器与缩放器之间有两条不同的通信通道：文件存储和消息队列。没有线性一致性所提供的那种新鲜度保证，这两条通道之间就可能发生竞态条件。**
> **这种情形类似于图 9-1**——那里也有两条通信通道之间的竞态：**数据库复制**与**Alice 的嘴到 Bob 的耳朵之间的那条现实生活中的音频通道。**

> [!info] 建议复习原书图表：第 331 页 - 图 9-5
> **web 服务器与图片缩放器既通过文件存储、又通过消息队列通信——两条通道，因此在没有新鲜度保证时就有了竞态的空间。**
> > [!tip] 不必迷信线性一致性
> > **线性一致性并不是避免这种竞态的唯一办法，但它是最容易理解的那个。如果你控制着那条额外的通信通道**（**就像消息队列这个例子，而不像 Alice 和 Bob 那个例子**），**你可以使用类似于我们在 "Reading Your Own Writes" p162 中讨论过的替代方案**，代价则是额外的复杂度。

##### 9.2.3 Implementing Linearizable Systems（p332）

> [!abstract] 最简单的答案（以及它为什么不够）
> **既然线性一致性本质上意味着「表现得好像只有一份数据拷贝，并且作用在它上面的所有操作都是原子的」，那么最简单的答案就是真的只用一份数据拷贝。**
> **然而，这种做法无法容错：如果持有那份拷贝的节点失败了，数据就丢了，或者至少在那个节点被重新拉起来之前不可访问。**
> ^iv^ **把一个单主数据库做**分区**（分片），使每个分区有一个独立的主节点，这并不影响线性一致性**，因为**它只是一个单对象保证。跨分区事务则是另一回事**（**见 "Distributed Transactions and Consensus" p352**）。
> **让一个系统容错最常见的方法是使用复制。让我们回顾第 5 章里的那些复制方法，并比较它们能否被做成线性一致的：**

| 复制方法 | 能否线性一致 | 理由与陷阱 |
|---|---|---|
| **单主复制（potentially linearizable）** | **有可能** | **主节点持有用于写的主副本，从节点在其他节点上维护备份副本。如果你从主节点读、或者从同步更新的从节点读，它们有潜力是线性一致的。** **然而，并非每一个单主数据库实际上都是线性一致的**，**要么是设计如此**（**例如因为它使用快照隔离**），**要么是由于并发 bug** [10]。**从主节点读依赖于「你确定知道谁是主节点」这个假设。** 正如 **"The Truth Is Defined by the Majority" p300 讨论的**，**一个节点很可能以为自己是主节点，而事实上它不是——如果这个「妄想的主节点」继续服务请求，它就很可能违反线性一致性** [20]。**在异步复制下，failover 甚至可能丢失已提交的写**（**见 "Handling Node Outages" p156**），**这同时违反了持久性与线性一致性。** |
| **共识算法（linearizable）** | **是** | **我们将在本章稍后讨论的一些共识算法，与单主复制有相似之处。然而共识协议含有防止脑裂与陈旧副本的措施。多亏了这些细节，共识算法可以安全地实现线性一致的存储。这正是 [[ZooKeeper]]** [21] **与 etcd** [22] **的工作方式。** |
| **多主复制（not linearizable）** | **否** | **这类系统在多个节点上并发地处理写、并异步地把它们复制到其他节点。出于这个原因，它们可能产生需要消解的冲突写**（**见 "Handling Write Conflicts" p171**）。**这类冲突正是「缺乏单份数据拷贝」的产物。** |
| **无主复制（probably not linearizable）** | **基本否** | **对于 Dynamo 风格的无主复制系统**（**见 "Leaderless Replication" p177**），**人们有时声称你可以通过要求 quorum 读与写（$w + r > n$）来获得「强一致性」。取决于 quorum 的确切配置、以及你怎么定义强一致性，这并不完全正确。** |

> [!warning] 无主复制的三个「破功点」（p333）
> - **基于 time-of-day clock 的 "last write wins" 冲突解决方法**（**例如在 Cassandra 中；见 "Relying on Synchronized Clocks" p291**）**几乎肯定是非线性一致的**，因为**由于时钟偏移，时间戳无法被保证与真实的事件顺序一致。**
> - **sloppy quorum**（**"Sloppy Quorums and Hinted Handoff" p183**）**同样毁掉任何线性一致性的机会。**
> - **即使使用严格 quorum，仍然可能出现非线性一致的行为**，如下一节所示。

###### Linearizability and quorums（p334）

> [!abstract] 直觉会骗人（图 9-6）
> **直觉上，在 Dynamo 风格模型里，严格 quorum 读与写似乎应该是线性一致的。然而，当我们有可变的网络延迟时，是可能出现竞态条件的**，如图 9-6 所示。
> - **在图 9-6 中，`x` 的初值为 0，一个写者客户端正在通过把这个写发给全部三个副本来把 `x` 更新为 1（$n = 3$，$w = 3$）。**
> - **与此同时，客户端 A 从一个由两个节点构成的 quorum 读（$r = 2$），并在其中一个节点上看到新值 1。同样与这个写并发地，客户端 B 从另一个由两个节点构成的 quorum 读，并且两个节点都返回了旧值 0。**
> - > [!warning] 结论
> > **quorum 条件被满足了（$w + r > n$），但这次执行依然不是线性一致的**：**B 的请求在 A 的请求完成之后才开始，但 B 返回旧值、而 A 返回新值。**（**这又一次是图 9-1 里 Alice 和 Bob 的那种情形。**）

> [!info] 建议复习原书图表：第 334 页 - 图 9-6
> **即使使用了严格 quorum（n=3, w=3, r=2），A 的两个 quorum 之一看到 1、B 的另一个 quorum 全部看到 0——仍然不是线性一致的。**

> [!tip] 那么能不能救？（p334–335）
> **有意思的是，是有可能付出「性能下降」的代价把 Dynamo 风格的 quorum 做成线性一致的**：
> - **读者必须在把结果返回给应用之前，同步地执行读修复（read repair，见 "Read repair and anti-entropy" p178）** [23]；
> - **写者必须在发送自己的写之前，先读一个 quorum 的节点的最新状态** [24, 25]。
> **然而，Riak 因为性能代价而不做同步读修复** [26]。**Cassandra 确实会等 quorum 读上的读修复完成** [27]，**但如果对同一个键存在多个并发写，由于它使用 last-write-wins 冲突解决，它依然会失去线性一致性。**
> - **此外，用这种方式只能实现线性一致的读与写操作**；**一个线性一致的 compare-and-set 操作是无法这样实现的，因为它需要一个共识算法** [28]。
> **总而言之：最安全的假设是，一个 Dynamo 风格复制的无主系统不提供线性一致性。**

##### 9.2.4 The Cost of Linearizability（p335）

**我们已经知道有些复制方法能提供线性一致性、有些不能。让我们更深入地探索线性一致性的优缺点。**

- **在第 5 章我们已经讨论了不同复制方法的一些适用场景**；例如我们看到**多主复制常常是多数据中心复制的好选择**（**见 "Multi-datacenter operation" p168**）。**图 9-7 展示了这种部署的一个例子。**

| 情形 | 结果 |
|---|---|
| **多主复制，两个数据中心之间网络中断** | **每个数据中心都可以继续正常运作**：由于**来自一个数据中心的写是异步复制到另一个的**，**那些写只是被排队，等网络连接恢复后再交换。** |
| **单主复制，两个数据中心之间网络中断** | **主节点必然位于其中一个数据中心。任何写、以及任何线性一致的读，都必须被发往主节点**——因此，**对于任何连接到「从数据中心」的客户端，那些读与写请求都必须通过网络被同步地发往主数据中心。** **如果两个数据中心之间的网络被中断，连接到从数据中心的客户端无法联系主节点，于是它们既不能对数据库做任何写，也不能做任何线性一致的读。它们仍然可以从从节点做读，但那可能是陈旧的（非线性一致的）。** **如果应用要求线性一致的读与写，那么网络中断就会导致该应用在「无法联系主节点的数据中心」里不可用。** **如果客户端能直接连到主数据中心，这就不是问题**，因为**应用在那里继续正常工作。但那些只能连到从数据中心的客户端，在网络链路被修好之前会经历一次停机。** |

###### The CAP theorem（p336）

> [!abstract] 问题的普遍性
> **这个问题不只是单主与多主复制的后果：任何线性一致的数据库都有这个问题，无论它是怎么实现的。这个问题也不仅限于多数据中心部署，它可以出现在任何不可靠的网络上，甚至在一个数据中心内部。** 权衡如下：^v^
> ^v^ **这两个选择有时分别被称为 CP（在网络分区下一致但不可用）和 AP（在网络分区下可用但不一致）。然而这种分类方案有若干缺陷** [9]，**所以最好避免使用。**

> [!warning] CAP 的两难（p336）
> - **如果你的应用要求线性一致性，并且由于网络问题某些副本与其他副本失去了连接，那么那些副本在失联期间就无法处理请求**：**它们必须要么等到网络问题被修好，要么返回一个错误**（**无论哪种方式，它们都变得不可用**）。
> - **如果你的应用不要求线性一致性，那么它可以被写成让每个副本都能独立地处理请求**，**即使它与其他副本失联**（**例如多主复制**）。**在这种情况下，应用可以在面对网络问题时仍然保持可用，但它的行为不是线性一致的。**
> **于是，不要求线性一致性的应用可以对网络问题有更强的容忍力。这个洞见被广泛地称为 **CAP定理**（CAP theorem）** [29, 30, 31, 32]，**由 Eric Brewer 在 2000 年命名**，尽管**这种权衡自 1970 年代以来就为分布式数据库的设计者所知** [33, 34, 35, 36]。
> **CAP 最初是作为一条经验法则（rule of thumb）被提出的，没有精确定义，目标是开启一场关于数据库中权衡取舍的讨论。** 当时，**许多分布式数据库专注于在一组带共享存储的机器上提供线性一致的语义** [18]；**CAP 鼓励数据库工程师去探索一个更宽广的分布式 shared-nothing 系统的设计空间，后者更适合实现大规模 web 服务** [37]。**CAP 因为这个文化转变而值得称道**——**见证自 2000 年代中期以来新数据库技术的爆发（即所谓 NoSQL）。**

###### The Unhelpful CAP Theorem（p336）

> [!warning] 为什么最好别用 CAP
> **CAP 有时被表述为 Consistency、Availability、Partition tolerance：三选二。不幸的是，这样说是误导性的** [32]，因为**网络分区是一种故障，所以它并不是一个你可以选择的东西：无论你喜不喜欢，它们都会发生** [38]。
> **在网络正常工作的时间里，一个系统可以同时提供一致性（线性一致性）与完全的可用性。当网络故障发生时，你才必须在线性一致性与完全的可用性之间做选择。**
> **因此，表述 CAP 的更好方式是「被分区时，要么一致、要么可用（either Consistent or Available when Partitioned）」** [39]。**一个更可靠的网络还需要做这个选择的频率更低，但在某个时刻这个选择是不可避免的。**
> - **在关于 CAP 的讨论中，「可用性」这个词有若干互相矛盾的定义，而把它形式化为一个定理的那一版** [30] **并不匹配它通常的含义** [40]。
> - **许多所谓「高可用」（容错）的系统其实并不满足 CAP 那种古怪的可用性定义。**
> - **总而言之，围绕 CAP 存在大量误解与困惑，它并不帮助我们更好地理解系统，所以 CAP 最好被避免。**
> - **形式化定义的 CAP 定理** [30] **范围非常狭窄**：它**只考虑一种一致性模型（即线性一致性）和一种故障（网络分区**^vi^**，或者说活着但彼此失联的节点）。它对网络延迟、死节点或其他权衡一无所言。**
> ^vi^ **正如 "Network Faults in Practice" p279 所述，本书用 partitioning 指故意把大数据集拆小的做法（分片，见第 6 章）。相比之下，网络分区是一种特定类型的网络故障，我们通常并不把它与其他种类的故障分开考虑。然而既然它是 CAP 里的那个 P，在这种情况下我们就躲不开这个混淆了。**
> **因此，尽管 CAP 在历史上很有影响力，它对设计系统几乎没有实用价值** [9, 40]。**分布式系统中还有很多更有趣的不可能性结果** [41]，**而 CAP 现在已经被更精确的结果所取代** [2, 42]，**所以它今天主要只具有历史价值。**

###### Linearizability and network delays（p338）

> [!abstract] 一个反直觉的事实
> **尽管线性一致性是一个有用的保证，出人意料的是，实践中真正线性一致的系统很少。**
> **例如，即使是现代多核 CPU 上的内存（RAM）也不是线性一致的** [43]：**如果一个跑在某个 CPU 核上的线程向一个内存地址写，而另一个核上的线程在不久之后读同一个地址，它并不被保证能读到第一个线程写的那个值**（**除非使用了 memory barrier 或 fence** [44]）。
> **这种行为的原因是：每个 CPU 核都有自己的内存缓存与 store buffer。内存访问默认先落到缓存，任何改动都被异步地写回主存。由于访问缓存里的数据比去主存快得多** [45]，**这个特性对现代 CPU 上的良好性能是必不可少的。然而，现在数据有了若干份拷贝**（**一份在主存，可能在各种缓存里还有若干份**），**而这些拷贝是异步更新的，于是线性一致性就丢了。**

> [!warning] 「为什么要做这个取舍？」——答案是性能，不是容错
> **用 CAP 定理来为多核内存一致性模型辩护是毫无意义的**：**在一台计算机内部我们通常假定通信是可靠的**，而且**我们并不指望一个 CPU 核在它与计算机其余部分失联之后还能继续正常运作。**
> **放弃线性一致性的原因是性能，而不是容错。**
> **许多选择不提供线性一致保证的分布式数据库也是如此**：**它们这样做主要是为了提升性能，而不是为了容错** [46]。
> > [!tip] 关键结论
> > **线性一致性是慢的——而且这是在任何时候都慢，不只是网络故障期间。**
> > **我们能不能找到一个更高效的线性一致存储实现？看起来答案是否定的**：**Attiya 和 Welch** [47] **证明了，如果你想要线性一致性，读请求与写请求的响应时间至少与网络延迟的不确定性成正比。** 在一个**像大多数计算机网络那样延迟高度可变的网络中**（**见 "Timeouts and Unbounded Delays" p281**），**线性一致读与写的响应时间不可避免地会很高。**
> > **不存在更快的线性一致性算法，但更弱的一致性模型可以快得多**，所以**这种权衡对于延迟敏感的系统非常重要。**
> > **在第 12 章我们会讨论一些在不牺牲正确性的前提下避开线性一致性的方法。**

> [!question] 第 9.2 节自测
> 1. 为什么「在同一个时刻问两个副本同一个问题」会得到不同答案？linearizability 想提供的假象是什么？它的别名有哪些？
> 2. 「线性一致性是一种 recency guarantee」这句话该怎么展开？图 9-1 里 Bob 为什么有理由抱怨？
> 3. register 是什么？图 9-2 中「一定返回 0」「一定返回 1」「可能返回两者之一」三种情形的判据是什么？
> 4. 为什么「并发读可以返回旧值或新值」还不够（值来回翻转）？图 9-3 补上的那条约束是什么？
> 5. 图 9-4 中线条为什么必须始终向前？那次阴影读为什么不是线性一致的？
> 6. 图 9-4 的三个有趣细节（顺序可以不同于发送顺序 / 响应可以迟到 / 不假设事务隔离）。
> 7. 线性一致性与可串行化的区别（各自的范围、防不防 write skew）；什么是 strong-1SR？为什么 SSI 不是线性一致的？
> 8. 选主为什么必须用线性一致的锁？ZooKeeper 与 etcd 的读为什么默认可能是陈旧的（各自的补救办法）？
> 9. Oracle RAC 的例子说明了什么（每个磁盘页一把锁、专用互连网络）？
> 10. 哪些约束需要线性一致性（唯一性 / 余额 / 库存 / 座位）？哪些不需要（外键、属性约束）？什么时候可以「看松」？
> 11. 图 9-5 的两条通道竞态是怎么产生的？除了线性一致性还有什么办法（为什么要「你控制着那条通道」才行）？
> 12. 单主复制为什么只是「potentially」线性一致？「妄想的主节点」会怎样？异步复制 failover 会丢什么？
> 13. 四种复制方法能否线性一致的表格；多主的冲突为什么是「缺乏单份拷贝」的产物？
> 14. 图 9-6 的数字（n=3, w=3, r=2）与违反点；把 Dynamo quorum 做成线性一致需要什么（同步读修复 + 写前读 quorum）；Riak 与 Cassandra 各差在哪一边？为什么线性一致的 cas 必须有共识？
> 15. CAP 权衡的两难（要求线性一致 vs 允许各自独立处理）；为什么「三选二」的说法是误导（网络分区不是选项）？更好的表述是什么？
> 16. 为什么作者说 CAP 最好避免（五个理由：可用性定义矛盾、形式化与常识不符、很多「高可用」系统并不满足、范围太窄、已被更精确结果取代）？
> 17. 多核 CPU 内存为什么不是线性一致的（缓存与 store buffer）？Attiya & Welch 的结论是什么？

#### 9.3 Ordering Guarantees（p339）

> [!abstract] 为什么转到「排序」
> **我们前面说过，一个线性一致的 register 表现得好像只有一份数据拷贝，并且每个操作似乎在某个时刻原子性地生效。这个定义隐含了「操作以某种良定义的顺序被执行」。我们在图 9-4 中通过把那些操作按它们似乎被执行的顺序串起来，说明了这种排序。**
> **排序一直是本书反复出现的主题，这暗示它可能是一个重要的基本思想。让我们简要回顾我们讨论过排序的其他场合：**
> - **在第 5 章我们看到，在单主复制里主节点的主要目的是决定复制日志中写的顺序**——即**从节点应用那些写的顺序。如果没有单一的主节点，由于并发的操作就可能发生冲突**（**见 "Handling Write Conflicts" p171**）。
> - **我们在第 7 章讨论过的**可串行化**，是关于确保事务表现得好像它们以某种串行顺序被执行。它可以通过字面上按那个串行顺序执行事务来达成，也可以通过允许并发执行但防止串行化冲突（通过加锁或中止）来达成。**
> - **我们在第 8 章讨论过的、在分布式系统中使用时间戳与时钟的做法**（**见 "Relying on Synchronized Clocks" p291**）**是另一种把顺序引入一个无序世界的尝试**，例如**用来判断两次写中哪一次发生得更晚。**
>
> **事实证明，排序、线性一致性与**共识**之间存在着深刻的联系。尽管这个概念比本书其余部分更理论、更抽象，它对于我们澄清「系统能做什么、不能做什么」非常有帮助。我们将在接下来几节探索这个话题。**

##### 9.3.1 Ordering and Causality（p339）

**排序之所以不断出现，原因之一是它有助于保持因果性（causality）。我们已经见过若干因果性很重要的例子：**

| 出处 | 例子 |
|---|---|
| **"Consistent Prefix Reads" p165（图 5-5）** | **一个对话的观察者先看到答案、然后才看到被回答的那个问题。这令人困惑，因为它违反了我们对因果的直觉：如果一个问题被回答了，那么那个问题显然必须先在那里**，因为**给出答案的人一定先看到了那个问题**（**假定他们没有特异功能、不能预知未来**）。**我们说问题与答案之间存在因果依赖。** |
| **图 5-9** | **类似的模式出现在三个主节点之间的复制里，我们注意到由于网络延迟，某些写可能「超车」另一些写。从其中一个副本的视角看，看起来像是对一行进行了更新，而那一行并不存在。这里的因果性意味着：一行必须先被创建，然后才能被更新。** |
| **"Detecting Concurrent Writes" p184** | **我们观察到，如果你有两个操作 A 和 B，存在三种可能：要么 A 发生在 B 之前，要么 B 发生在 A 之前，要么 A 与 B 是并发的。这个 "happened before" 关系是因果性的另一种表达**：**如果 A 发生在 B 之前，那意味着 B 可能知道 A、或在 A 之上构建、或依赖 A。如果 A 与 B 并发，它们之间没有因果联系**；换句话说，**我们确信二者都不知道对方。** |
| **"Snapshot Isolation and Repeatable Read" p237** | **在事务快照隔离的语境里，我们说一个事务从一个一致的快照读。但在这个语境里「一致」是什么意思？它意味着与因果性一致：如果这个快照包含一个答案，它也必须包含被回答的那个问题** [48]。**在单个时间点观察整个数据库，使之与因果性一致：在因果意义上发生在那个时间点之前的所有操作的效果都是可见的，但没有任何因果上发生在其后的操作能被看到。** **read skew（不可重复读，如图 7-6）意味着在一个违反因果性的状态下读数据。** |
| **"Write Skew and Phantoms" p246** | **我们关于事务之间 write skew 的例子也展示了因果依赖**：**在图 7-8 中，Alice 被允许下班，因为这个事务以为 Bob 还在值班，反之亦然。在这种情况下，「下班」这个动作因果依赖于「谁当前在值班」这个观察。** **可串行化快照隔离 SSI 通过追踪事务之间的因果依赖来检测 write skew**（**见 "Serializable Snapshot Isolation (SSI)" p261**）。 |
| **图 9-1（Alice 与 Bob 看球）** | **Bob 在听到 Alice 惊呼结果之后从服务器拿到一个陈旧结果，这是一个因果性违规**：**Alice 的惊呼因果依赖于比分的宣布，所以 Bob 在听到 Alice 之后也应该能看到那个比分。同样的模式在 "Cross-channel timing dependencies" p331 里以「图片缩放服务」的伪装再次出现了。** |

> [!abstract] Causal consistency 的定义（p340）
> **因果性给事件施加了一种顺序：因在果之前；一条消息在它被收到之前被发出；问题在答案之前。而且，就像在现实生活中一样，一件事引发另一件事：某个节点读了一些数据、然后作为结果写了点东西，另一个节点读了那个被写的东西、又依次写了别的，如此等等。这些因果依赖的操作链定义了系统中的因果顺序（causal order）——即什么发生在什么之前。**
> **如果一个系统遵守因果性施加的那个顺序，我们就说它是因果一致（causally consistent）的。**
> 例如，**快照隔离提供因果一致性**：**当你从数据库读、并且你看到了某块数据时，那么你也必须能够看到任何在因果上先于它的数据**（**假定那块数据在此期间没有被删除**）。

###### The causal order is not a total order（p341）

| 概念 | 定义 | 例子 |
|---|---|---|
| **全序（total order）** | **全序允许任何两个元素被比较，所以如果你有两个元素，你总可以说出哪个更大、哪个更小。** | **自然数是全序的：如果我给你任意两个数，比如 5 和 13，你能告诉我 13 大于 5。** |
| **偏序（partial order）** | **数学集合不是全序的：`{a, b}` 大于 `{b, c}` 吗？你真没法比较它们，因为两者都不是对方的子集。我们说它们不可比较（incomparable），因此数学集合是偏序的：在某些情况下一个集合大于另一个（如果一个集合包含了另一个的全部元素），但在另一些情况下它们不可比较。** | 集合的包含关系 |

**全序与偏序的区别体现在不同的数据库一致性模型中：**

| 模型 | 顺序性质 |
|---|---|
| **线性一致性** | **在一个线性一致的系统中，我们有操作的一个全序**：**如果系统表现得好像只有一份数据拷贝、并且每个操作都是原子的，这意味着对于任意两个操作，我们总可以说出哪一个先发生。这个全序在图 9-4 中被画成一条时间线。** |
| **因果性** | **我们说过，如果两个操作中任何一个都没有发生在另一个之前，那么它们是并发的**（**见 "The "happens-before" relationship and concurrency" p186**）。**换一种说法：两个事件如果有因果相关（一个发生在另一个之前），它们就是有序的；但如果是并发的，它们就不可比较。这意味着因果性定义的是偏序，而不是全序：某些操作彼此之间是有序的，但有些是不可比较的。** |

> [!warning] 由此得到的一个重要结论
> **因此，按照这个定义，在一个线性一致的数据存储里不存在并发的操作**：**必须存在一条单一的时间线，沿着它所有操作被全序排列。** 也许**有好几个请求在排队等待被处理，但数据存储确保每个请求都在一个单独的时间点被原子地处理，作用在单份数据拷贝上、沿着一条单一的时间线、没有任何并发。**
> **并发就意味着这条时间线分叉、然后再次合并**——而在这种情况下，**不同分支上的操作是不可比较的（即并发的）**。我们在第 5 章见过这种现象：**例如图 5-14 不是一条直线的全序，而是一堆并发进行的不同操作的混杂。图中的箭头表示因果依赖——即操作的偏序。**
> > [!tip] Git 类比
> > **如果你熟悉 Git 这样的分布式版本控制系统，它们的版本历史非常像因果依赖图。常常一个提交发生在另一个之后、呈直线，但有时你会得到分支（当若干人并发在一个项目上工作），而当那些并发创建的提交被合并时，就产生了 merge。**

###### Linearizability is stronger than causal consistency（p342）

> [!abstract] 二者的关系
> **那么因果顺序与线性一致性之间的关系是什么？答案是：线性一致性蕴含因果性——任何线性一致的系统都会正确地保持因果性** [7]。
> **特别是，如果系统中有多条通信通道**（**例如图 9-5 中的消息队列与文件存储服务**），**线性一致性确保因果性被自动地保持，而系统不必做任何特别的事情**（**例如在不同组件之间到处传递时间戳**）。
> **线性一致性确保因果性这一事实，正是让线性一致的系统易于理解、并有吸引力的地方。** 然而，**正如 "The Cost of Linearizability" p335 所讨论的**，**让一个系统线性一致可能伤害它的性能与可用性**，**特别是当这个系统有显著的网络延迟时**（**例如如果它是地理分布的**）。**出于这个原因，一些分布式数据系统放弃了线性一致性**，这使得**它们能获得更好的性能，但可能让它们难以使用。**
> > [!tip] 好消息：存在中间地带
> > **线性一致性并不是保持因果性的唯一方式——也有别的方式。一个系统可以是因果一致的，而不必承受把它做成线性一致所带来的性能代价**（**特别是，**CAP定理**并不适用**）。
> > **事实上，因果一致性是「不会因网络延迟而变慢、并且在面对网络故障时仍然可用」的最强可能的一致性模型** [2, 42]。
> > **在很多情况下，那些看起来需要线性一致性的系统，实际上真正需要的只是因果一致性**，而后者**可以被更高效地实现。基于这个观察，研究者正在探索保持因果性的新型数据库**，它们**具有与最终一致系统相近的性能与可用性特征** [49, 50, 51]。
> > **由于这项研究相当新，还没有多少成果进入生产系统，而且仍有待克服的挑战** [52, 53]。**然而，这对未来系统是一个有希望的方向。**

###### Capturing causal dependencies（p342）

- **我们在这里不会深入所有关于「非线性一致的系统如何维持因果一致性」的细节，只是简要探索几个关键思想。**
- **为了维持因果性，你需要知道哪个操作发生在哪个其他操作之前。这是一个偏序：并发的操作可以按任何顺序被处理，但如果一个操作发生在另一个之前，那么它们在每一个副本上都必须按那个顺序被处理。** 因此，**当一个副本处理某个操作时，它必须确保所有因果上在先的操作（所有发生在它之前的操作）都已经被处理了；如果某个在先的操作缺失了，那么那个较晚的操作必须等待，直到那个在先的操作被处理完毕。**

> [!question] 如何确定因果依赖？（p343）
> **为了确定因果依赖，我们需要某种描述系统中某个节点「知识」的办法。如果一个节点在发出写 Y 的时候已经看到了值 X，那么 X 和 Y 可能是因果相关的。**
> **这种分析使用的是你在对欺诈指控进行刑事侦查时会问的那类问题：CEO 在做出决策 Y 的那个时刻，知道 X 吗？**
> **用于判定「哪个操作发生在哪个其他操作之前」的技术，与我们在 "Detecting Concurrent Writes" p184 中讨论过的那些类似。那一节讨论的是一个无主数据存储中的因果性，那里我们需要检测对同一个键的并发写，以防止丢失更新。而因果一致性走得更远：它需要追踪跨越整个数据库的因果依赖，而不只是针对单个键。**版本向量**可以被推广来做这件事** [54]。
> **为了确定因果顺序，数据库需要知道应用读过的是哪个版本的数据。这就是为什么在图 5-13 里，前一个操作的版本号会在一次写的时候被回传给数据库。一个类似的想法出现在 SSI 的冲突检测中**（**如 "Serializable Snapshot Isolation (SSI)" p261 所讨论**）：**当一个事务想提交时，数据库检查它读过的那个数据的版本是否仍然是最新的。为此，数据库要跟踪哪些数据被哪个事务读过。**

##### 9.3.2 Sequence Number Ordering（p343）

> [!abstract] 困境与出路
> **虽然因果性是一个重要的理论概念，但真正去跟踪全部因果依赖可能变得不切实际。在许多应用中，客户端在写某个东西之前会读大量数据**，于是**并不清楚那个写在因果上是依赖于全部那些先前的读、还是只依赖其中的一部分。显式地跟踪所有被读过的数据意味着巨大的开销。**
> **然而，有一个更好的办法：我们可以使用序列号（sequence numbers）或时间戳（timestamps）来对事件排序。时间戳并不需要来自 time-of-day clock（物理时钟，它们有很多问题，如 "Unreliable Clocks" p287 所讨论）。它可以来自一个逻辑时钟**，即**一个生成用于标识操作的数字序列的算法，通常为每个操作递增计数器。**
> **这样的序列号或时间戳是紧凑的（只有几个字节大小），并且它们提供一个全序：即每个操作都有唯一的序列号，而且你总可以比较两个序列号来判断哪个更大（即哪个操作发生得更晚）。**

> [!warning] 我们真正想要的是「与因果一致的全序」
> **特别是，我们可以创建一个与因果一致（consistent with causality）的全序**：**我们承诺如果操作 A 在因果上发生在 B 之前，那么 A 在全序中出现在 B 之前**（**A 的序列号比 B 小**）。**并发的操作可以被任意排序。这样一个全序捕获了全部的因果信息，但也施加了比因果性严格要求的更多的顺序。**
> ^vii^ **创建一个与因果不一致的全序很容易，但不太有用。例如，你可以为每个操作生成一个随机的 UUID，并按字典序比较这些 UUID 来定义操作之间的全序。这是一个合法的全序，但那些随机 UUID 并不告诉你哪个操作实际上先发生、或者这些操作是否并发。**
> - **在一个带单主复制的数据库里**（**见 "Leaders and Followers" p152**），**复制日志定义了一个与因果一致的写操作的全序。主节点可以简单地为每个操作递增一个计数器，从而给复制日志中的每个操作赋予一个单调递增的序列号。如果一个从节点按照那些写在复制日志中出现的顺序应用它们，那么这个从节点的状态始终是因果一致的**（**即使它落后于主节点**）。

###### Noncausal sequence number generators（p344）

> [!question] 如果没有单一的主节点呢？（多主、无主、或数据库被分区）
> **就不清楚该怎样为操作生成序列号了。实践中使用了如下几种方法：**

| 方法 | 机制 | 为什么与因果不一致 |
|---|---|---|
| **每个节点生成自己独立的一组序列号** | **例如你有两个节点，一个节点只生成奇数、另一个只生成偶数。更一般地，你可以在序列号的二进制表示里预留若干比特来包含一个唯一的节点标识符，这会确保两个不同节点永远不会生成相同的序列号。** | **每个节点每秒可能处理不同数量的操作。于是，如果一个节点生成偶数、另一个生成奇数，偶数的计数器可能落后于奇数的计数器，反之亦然。如果你有一个奇数操作和一个偶数操作，你无法准确判断哪一个在因果上先发生。** |
| **把来自 time-of-day clock（物理时钟）的时间戳附加到每个操作上** [55] | **这样的时间戳不是连续的，但如果它们有足够高的分辨率，它们可能足以对操作做全序。这个事实被用在 last write wins 冲突解决方法里**（**见 "Timestamps for ordering events" p291**）。 | **来自物理时钟的时间戳受制于时钟偏移，这可能让它们与因果性不一致。例如见图 8-3**，**它展示了一个场景：一个在因果上较晚发生的操作反而被分配了一个较小的时间戳。** ^viii^ |
| **预分配序列号块** | **例如，节点 A 可能认领 1 到 1,000 这段序列号，节点 B 可能认领 1,001 到 2,000 这段。然后每个节点可以独立地从自己的块里分配序列号，并在自己的序列号开始告急时分配一个新块。** | **一个操作可能被分配一个 1,001 到 2,000 范围内的序列号，而一个因果上更晚的操作可能被分配一个 1 到 1,000 范围内的号码。这里，序列号同样与因果不一致。** |
| ^viii^ | **让物理时钟时间戳与因果一致是可能的**：**在 "Synchronized clocks for global snapshots" p294 我们讨论了 Google 的 **Spanner**，它估计预期的时钟偏移，并在提交一个写之前等过那个不确定性区间。这个方法确保一个因果上较晚的事务得到一个更大的时间戳。然而，大多数时钟无法提供所需的不确定性度量。** | |

> [!note] 三者的共性（p345）
> **这三种选项都比「把所有操作推给一个负责递增计数器的单一主节点」性能更好、更可扩展。它们为每个操作生成一个唯一的、近似递增的序列号。然而它们都有一个问题：它们生成的序列号与因果性不一致。**

###### Lamport timestamps（p345）

> [!abstract] 一个救兵
> **尽管刚才描述的那三个序列号生成器与因果性不一致，实际上有一种简单的方法可以生成与因果一致的序列号。它被称为 **Lamport 时间戳**（Lamport timestamp），由 Leslie Lamport 于 1978 年提出** [56]，**那篇论文如今是分布式系统领域被引用最多的论文之一。**
> **图 9-8 说明了 Lamport 时间戳的用法。每个节点有一个唯一的标识符，并且每个节点保存一个它已处理操作数量的计数器。Lamport 时间戳就是一对值：`(counter, node ID)`。两个节点有时可能拥有相同的计数器值，但通过在时间戳里包含节点 ID，每个时间戳就被弄成唯一的了。**

> [!info] 建议复习原书图表：第 345 页 - 图 9-8
> **Lamport 时间戳提供一个与因果一致的全序：客户端 A 从节点 2 收到计数器值 5，把最大值 5 带给节点 1；节点 1 当时的计数器只有 1，于是立刻被推进到 5，它的下一个操作得到 6。**

- **Lamport 时间戳与物理日历时钟没有任何关系，但它提供全序：如果你有两个时间戳，计数器值更大的那个是更大的时间戳；如果计数器值相同，节点 ID 更大的那个是更大的时间戳。**
- > [!tip] 让它们与因果一致的关键想法
> **到目前为止的描述本质上与上一节所述的奇/偶计数器是同一个东西。让 Lamport 时间戳与因果一致的关键想法在于：每个节点与每个客户端都跟踪它到目前为止所见到的最大计数器值，并在每个请求里带上那个最大值。当一个节点收到一个带有比它自己的计数器值更大的最大计数器值的请求或响应时，它立刻把自己的计数器推高到那个最大值。**
> **图 9-8 展示了这一点**：**客户端 A 从节点 2 收到一个计数器值 5，然后把那个最大值 5 发给节点 1。那时节点 1 的计数器只有 1，但它被立刻推进到 5，于是下一个操作得到了递增后的计数器值 6。**
> **只要那个最大计数器值被带着每一个操作一起传递，这个方案就确保来自 Lamport 时间戳的那个顺序与因果一致**，因为**每一个因果依赖都会导致一个递增的时间戳。**

> [!warning] Lamport 时间戳 vs **版本向量**（p346，易混）
> **Lamport 时间戳有时会与我们在 "Detecting Concurrent Writes" p184 看到的**版本向量**混淆。虽然有某些相似之处，它们的目的不同**：
> - **版本向量可以区分两个操作是并发的、还是其中一个因果依赖于另一个**；
> - **而 Lamport 时间戳总是强制一个全序。从 Lamport 时间戳的全序里，你无法判断两个操作是并发的还是因果依赖的。**
> **相比**版本向量**，Lamport 时间戳的优势在于它们更紧凑。**

###### Timestamp ordering is not sufficient（p347）

> [!warning] 即使有了全序也不够
> **尽管 Lamport 时间戳定义了一个与因果一致的操作全序，它们仍不足以解决分布式系统中的许多常见问题。**
> **例如，考虑一个需要确保「用户名唯一标识一个用户账号」的系统。如果两个用户并发地试图用同一个用户名创建一个账号，两者之一应当成功、另一个应当失败。**（**我们先前在 "The leader and the lock" p301 触及过这个问题。**）
> **乍一看，似乎一个操作的全序（例如使用 Lamport 时间戳）就足以解决这个问题**：**如果创建了两个同名账号，挑时间戳较小的那个作为赢家**（**先抢到用户名的那个**），**让时间戳较大的那个失败。由于时间戳是全序的，这个比较总是合法的。**
> **这种做法对于「事后」确定赢家是有效的**：**一旦你已经收集到系统中所有的用户名创建操作，你就可以比较它们的时间戳。然而，当一个节点刚刚收到一个来自用户「创建用户名」的请求、并且需要现在就决定这个请求应该成功还是失败时，它是不够的。在那一刻，这个节点并不知道是否有另一个节点正在并发地创建同名账号、也不知道那个节点可能给那个操作分配什么时间戳。**
> **为了确信没有其他节点正在并发地创建一个同名且时间戳更小的账号，你将不得不跟其他每一个节点核对它在做什么** [56]。**如果某个其他节点失效了、或因为网络问题无法联系，这个系统就会戛然而止。这不是我们需要的那种容错系统。**
> **这里的问题在于：操作的全序只有在你把全部操作都收集起来之后才会浮现。如果另一个节点已经生成了一些操作，而你还不知道它们是什么，你就无法构造出操作的最终顺序：来自那个其他节点的未知操作可能需要被插入到全序中的各个位置上。**

> [!abstract] 结论（引出下一节）
> **总而言之：为了实现像用户名唯一性约束这样的东西，仅仅有操作的一个全序是不够的——你还需要知道那个顺序什么时候是最终确定的。**
> **如果你有一个创建用户名的操作，并且你确信没有别的节点能把同一个用户名的声明插到你的操作之前在全序里的那个位置上，那么你就可以安全地宣布这个操作成功。**
> **这个「知道你的全序何时定稿」的想法，正是全序广播（total order broadcast）这个主题所捕捉的东西。**

##### 9.3.3 Total Order Broadcast（p348）

> [!abstract] 问题陈述
> **如果你的程序只跑在单个 CPU 核上，定义一个操作的全序是容易的：它就是 CPU 执行这些操作的顺序。然而，在分布式系统里，让所有节点就同一个操作全序达成一致是棘手的。**
> **在上一节我们讨论了按时间戳或序列号排序，但发现它不如单主复制那样有力**（**如果你用时间戳排序来实现一个唯一性约束，你无法容忍任何故障**）。
> **如前所述，单主复制通过选出一个节点作为主节点、并在主节点的单个 CPU 核上对所有操作排序，来确定一个操作的全序。接下来的挑战是：如果吞吐量大到单个主节点无法处理，如何扩展这个系统；以及如果主节点失效，如何处理 failover**（**见 "Handling Node Outages" p156**）。**在分布式系统文献里，这个问题被称为全序广播（total order broadcast）或原子广播（atomic broadcast）** [25, 57, 58]。^ix^
> ^ix^ **atomic broadcast 这个词是传统的，但它非常容易混淆，因为它与 atomic 一词的其他用法不一致**：它与 **ACID 事务中的原子性毫无关系**，**并且只间接地与（多线程编程意义上的）原子操作或（线性一致存储意义上的）原子 register 相关。另一个同义词是 total order multicast。**

> [!note] 排序保证的适用范围（边栏）
> **每个分区有一个主节点的分区数据库，往往只维护每个分区内部的顺序**，这意味着**它们无法提供跨分区的一致性保证**（**例如一致的快照、外键引用**）。**跨所有分区做全序是可能的，但需要额外的协调** [59]。

> [!abstract] 两条安全性质（必须始终被满足）
> **全序广播通常被描述为一个在节点之间交换消息的协议。非正式地说，它要求两条安全性质始终被满足：**
>
> **Reliable delivery（可靠投递）**
> **没有消息会丢失：如果一条消息被投递给了一个节点，它就被投递给了所有节点。**
>
> **Totally ordered delivery（全序投递）**
> **消息以相同的顺序被投递给每一个节点。**
>
> **一个正确的全序广播算法必须确保可靠性与顺序性质始终被满足，即使某个节点或网络有故障。当然，在网络中断期间消息不会被投递，但一个算法可以不断重试，这样当网络最终被修好时那些消息就能通过**（**而且那时它们仍必须按正确的顺序被投递**）。

###### Using total order broadcast（p349）

- **像 [[ZooKeeper]] 和 etcd 这样的共识服务实际上实现了全序广播。这个事实暗示全序广播与**共识**之间存在着强烈的联系**，我们将在本章稍后探索它。
- **全序广播正是数据库复制所需要的东西**：**如果每条消息代表一次对数据库的写，并且每个副本以相同的顺序处理相同的写，那么这些副本就会彼此保持一致**（**除了任何临时的复制滞后**）。**这个原则被称为状态机复制（state machine replication）** [60]，**我们会在第 11 章回到它。**
- **同样地，全序广播可以被用来实现可串行化的事务**：**正如 "Actual Serial Execution" p252 讨论的**，**如果每条消息代表一个将被作为存储过程执行的确定性事务，并且每个节点以相同的顺序处理那些消息，那么数据库的各个分区与副本就会彼此保持一致** [61]。

> [!tip] 三个「比时间戳排序更强」的关键点（p349–350）
> 1. **全序广播的一个重要方面是：顺序在消息被投递的那个时刻就被固定了：如果一个节点试图把一条消息追溯性地插入到顺序中更靠前的位置，而后续的消息已经被投递过了，那是不允许的。这个事实使得全序广播比时间戳排序更强。**
> 2. **看待全序广播的另一种方式是：它是一种创建日志的方式**（**就像复制日志、事务日志或 write-ahead log 那样**）：**投递一条消息就像往日志里追加。由于所有节点必须以相同的顺序投递相同的消息，所有节点都可以读这个日志并看到相同的消息序列。**
> 3. **全序广播对实现一个提供 **fencing token** 的锁服务也很有用**（**见 "Fencing tokens" p303**）：**每一个获取锁的请求都作为一条消息被追加到日志上，并且所有消息按它们在日志中出现的顺序被顺序编号。那个序列号就可以充当 fencing token**，因为**它是单调递增的。在 [[ZooKeeper]] 中，这个序列号被称为 `zxid`** [15]。

###### Implementing linearizable storage using total order broadcast（p350）

> [!abstract] 全序广播 = 线性一致性？
> **正如图 9-4 所示，在一个线性一致的系统中存在一个操作全序。这是否意味着线性一致性就等同于全序广播？不完全，但两者之间有密切的联系。**
> ^x^ **在形式的意义上，一个线性一致的读写 register 是一个「更容易」的问题。全序广播等价于共识** [67]，**而后者在异步 crash-stop 模型中没有确定性解** [68]，**而一个线性一致的读写 register 则可以在同一个系统模型中被实现** [23, 24, 25]。**然而，在一个 register 上支持诸如 compare-and-set 或 increment-and-get 这样的原子操作，会使它等价于共识** [28]。**因此，共识问题与线性一致 register 问题是紧密相关的。**

| 区别 | 说明 |
|---|---|
| **全序广播是异步的** | **消息被保证可靠地以固定顺序投递，但对「一条消息何时被投递」没有任何保证**（**因此某个接收者可能落后于其他接收者**）。 |
| **线性一致性是一条新鲜度保证** | **一次读被保证能看到最新被写入的值。** |

**如果你有全序广播，你可以在它之上构建线性一致的存储。例如保证用户名唯一地标识用户账号（p350）：**

- **想象对于每一个可能的用户名，你都有一个带有原子 compare-and-set 操作的线性一致 register。每个 register 初值为 `null`**（**表示这个用户名还没被占用**）。**当一个用户想创建一个用户名时，你在那个用户名对应的 register 上执行一次 compare-and-set 操作，把它设为该用户账号的 ID**，条件是**该 register 此前的值为 `null`**。**如果多个用户试图并发地抢同一个用户名，只有一个 compare-and-set 操作会成功**，因为**其他的会看到一个非 `null` 的值**（**由于线性一致性**）。
- **你可以用全序广播作为一个仅追加的日志** [62, 63] **来实现这样一个线性一致的 compare-and-set 操作：**
  1. **往日志里追加一条消息，试探性地声明你想占用那个用户名。**
  2. **读这个日志，并等待你追加的那条消息被投递回你自己。** ^xi^
  3. **检查是否有任何消息声明了你想要的用户名。如果关于你想要的那个用户名的第一条消息是你自己的消息，那么你就成功了**：**你可以提交这个用户名声明**（**也许通过往日志里追加另一条消息**）**并向客户端确认。如果关于你想要的那个用户名的第一条消息来自另一个用户，你就中止这个操作。**
  > ^xi^ **如果你不等，而是在消息刚入队之后就立刻确认这次写，那么你得到的就类似于多核 x86 处理器的内存一致性模型** [43]。**那个模型既不是线性一致的，也不是顺序一致的。**

> [!tip] 为什么这样就够了？（p351）
> **由于日志条目以相同的顺序被投递给所有节点，如果存在多个并发写，所有节点都会就「哪一条先到」达成一致。把冲突写中的第一条选作赢家、并中止后面的那些，这确保了所有节点就「某次写是被提交了还是被中止了」达成一致。类似的做法可以被用来在一个日志之上实现可串行化的多对象事务** [62]。

> [!warning] 上述过程只保证了线性一致的写，不保证线性一致的读（p351）
> **如果你从一个「根据日志异步更新」的存储里读，它可能是陈旧的。**（**准确地说，这里描述的过程提供的是顺序一致性 sequential consistency** [47, 64]，**有时也被称为 timeline consistency（时间线一致性）** [65, 66]，**这是一个比线性一致性略弱的保证。**）
> **为了让读也是线性一致的，有几个选项：**
> 1. **把读也串到日志里**：**追加一条消息、读这个日志，并在这条消息被投递回你时执行真正的读。于是这条消息在日志中的位置就定义了这次读发生的那个时间点。**（**etcd 中的 quorum read 工作方式有点像这样** [16]。）
> 2. **如果这个日志允许你以线性一致的方式获取最新日志消息的位置，你可以查询那个位置，等待直到那个位置之前的所有条目都被投递给你，然后再执行这次读。**（**这就是 [[ZooKeeper]] 的 `sync()` 操作背后的想法** [15]。）
> 3. **你可以从一个「在写时被同步更新」的副本上做读，因此它确定是最新的。**（**这种技术被用于链式复制（chain replication）** [63]；**另见第 5 章 "Research on Replication" p155。**）

###### Implementing total order broadcast using linearizable storage（p351）

> [!abstract] 反过来构建
> **上一节展示了如何从全序广播构建一个线性一致的 compare-and-set 操作。我们也可以把它掉个个儿——假定我们拥有线性一致的存储，并展示如何从它构建全序广播。**
> **最简单的办法是假定你有一个存储整数的线性一致 register，并且它带有一个原子的 increment-and-get 操作** [28]。**另一种做法是，一个原子的 compare-and-set 操作也能干成这件事。**

- **算法很简单**：**对于每一条你想通过全序广播发送的消息，你对那个线性一致的整数执行一次 increment-and-get，然后把你从 register 得到的那个值作为序列号附加到这条消息上。** 接着**你可以把这条消息发给所有节点**（**并重发任何丢失的消息**），**而接收者会按序列号依次投递这些消息。**
- > [!warning] 与 Lamport 时间戳的关键差别
> **注意，与 Lamport 时间戳不同的是，你通过递增这个线性一致 register 所得到的那些数字构成一个没有空洞的序列。** 因此，**如果一个节点已经投递了消息 4，并收到了一条序列号为 6 的入站消息，它就知道它必须先等到消息 5，才能投递消息 6。Lamport 时间戳则没有这个性质**——事实上，**这正是全序广播与时间戳排序之间的关键区别。**

> [!question] 那么，做一个「带原子 increment-and-get 的线性一致整数」有多难？
> **如同往常一样，如果东西从来不坏，这会是很容易的：你只要把它放在某个节点上的一个变量里就行了。困难在于如何处理「到那个节点的网络连接被中断」的情形，以及当那个节点失效时如何恢复这个值** [59]。
> **一般来说，如果你对一个「线性一致的序列号生成器」想得足够深，你不可避免地会最终得到一个共识算法。**
> **这并非巧合：可以证明，一个线性一致的 compare-and-set（或 increment-and-get）register 与全序广播都等价于共识** [28, 67]。**也就是说，如果你能解决这些问题中的某一个，你就可以把它转化为其他问题的一个解。这是一个相当深刻且出人意料的洞见！**
> **现在是时候正面处理共识问题了**，我们将在本章余下部分做这件事。

> [!question] 第 9.3 节自测
> 1. 本书此前在哪些地方出现过「排序」这个主题（单主复制日志 / 可串行化 / 物理时钟时间戳）？为什么说排序、线性一致性与共识三者深刻相连？
> 2. 六个因果性例子（图 5-5 问答倒置 / 图 5-9 写超车 / happens-before / 快照一致 / write skew 图 7-8 / 图 9-1 跨通道）分别说明什么？
> 3. 因果一致性的定义；为什么快照隔离是因果一致的？
> 4. 全序 vs 偏序（自然数 vs 集合包含）；为什么线性一致的操作是全序、因果是偏序？「线性一致的数据库里没有并发操作」这句话怎么理解？
> 5. Git 的类比（分支与合并）说明了什么？
> 6. 为什么线性一致性蕴含因果性？为什么因果一致性是「最强的不因延迟变慢、且故障时可保持可用」的模型（参考 [2, 42]）？
> 7. 维持因果性的两条要求（偏序、前驱未处理则等待）；为什么要追踪「读过哪个版本」（图 5-13 与 SSI 的共同点）？
> 8. 三种非因果序列号生成器各自的做法与各自违反因果的具体场景（奇偶 / 物理时钟 / 预分配块）。
> 9. Lamport 时间戳的构成 `(counter, node ID)`、比较规则、传播规则；图 9-8 里 5 → 6 的那一步；它与版本向量的区别是什么？
> 10. 为什么全序不足以做用户名唯一性？（必须知道顺序何时定稿）这引出了什么抽象？
> 11. 全序广播的两条安全性质；网络中断期间该怎么办？
> 12. 全序广播的三个用途（复制 / 可串行化事务 / fencing token 与 zxid）；为什么「顺序在投递时就被固定」是关键？

#### 9.4 Distributed Transactions and Consensus（p352）

> [!abstract] 为什么这一节放在这么后面
> **共识是分布式计算中最重要、最基本的问题之一。表面上它似乎很简单：非正式地说，目标仅仅是让若干节点在某件事上达成一致。你可能觉得这不该太难。不幸的是，许多坏掉的系统正是在「这个问题很容易解决」这个错误信念下被构建出来的。**
> **虽然共识非常重要，关于它的这一节却出现在本章靠后的位置，因为这个话题相当微妙，欣赏这些微妙之处需要一些前置知识。即使在学术研究共同体里，对共识的理解也是在几十年里逐步结晶成形的，其间伴随着许多误解。**
> **既然我们已经讨论了复制（第 5 章）、事务（第 7 章）、系统模型（第 8 章）、线性一致性与全序广播（本章），我们终于准备好处理共识问题了。**

**节点需要达成一致的重要情形：**

| 情形 | 说明 |
|---|---|
| **Leader election（选主）** | **在一个带单主复制的数据库里，所有节点需要就「哪个节点是主节点」达成一致。如果某些节点因网络故障无法与其他节点通信，这个领导地位就可能变得有争议。在这种情况下，共识很重要，以避免一次糟糕的 failover 造成脑裂局面，即两个节点都相信自己才是主节点**（**见 "Handling Node Outages" p156**）。**如果有两个主节点，它们都会接受写，它们的数据就会发散，导致不一致与数据丢失。** |
| **Atomic commit（原子提交）** | **在一个支持跨若干节点或**分区**的事务的数据库里，我们有这样一个问题：一个事务可能在某些节点上失败、却在另一些节点上成功。如果我们想维持事务原子性（ACID 意义上的；见 "Atomicity" p223），我们就必须让所有节点就这个事务的结果达成一致**：**要么它们全部中止/回滚（如果有任何地方出错），要么它们全部提交（如果一切顺利）。** **这个共识的实例被称为原子提交问题。** ^xii^ |

> [!note] 原子提交与共识的形式化差异（脚注 xii）
> ^xii^ **原子提交的形式化与共识略有不同**：**一个原子事务只有在所有参与者都投「提交」票时才能提交，并且如果任何参与者需要中止则必须中止。而共识被允许就某个由参与者之一提议的任意值做出决定。然而，原子提交与共识可相互归约** [70, 71]。**非阻塞的原子提交比共识更难**——参见 "Three-phase commit" p359。

###### The Impossibility of Consensus（p353）

> [!question] 你可能听说过 **FLP 不可能性** 结果 —— 那我们为什么还在聊算法？
> **你可能听说过 FLP 结果** [68]——**以作者 Fischer、Lynch 和 Paterson 命名**——**它证明了：如果存在某个节点可能崩溃的风险，那么不存在任何算法总能达成共识。在分布式系统中我们必须假定节点可能崩溃，所以可靠的共识是不可能的。然而，我们却在这里讨论用于达成共识的算法。这是怎么回事？**
> > [!abstract] 答案
> > **答案是：FLP 结果是在异步系统模型中被证明的**（**见 "System Model and Reality" p306**），**那是一个非常受限的模型，它假定一个「不能使用任何时钟或超时」的确定性算法。**
> > **如果这个算法被允许使用超时、或某种识别可疑崩溃节点的其他方式**（**即使这种怀疑有时是错的**），**那么共识就变成可解的** [67]。**甚至仅仅允许算法使用随机数，就足以绕开这个不可能性结果** [69]。
> > **因此，尽管 FLP 关于「共识不可能」的结果在理论上极为重要，分布式系统在实践中通常还是能够达成共识的。**

> [!tip] 本节的路线
> **在本节我们先更详细地考察原子提交问题。我们特别会讨论**两阶段提交**（2PC）算法，它是解决原子提交最常见的方式，并被实现在各种数据库、消息系统与应用服务器里。**
> **2PC 是一种共识算法——但不是个特别好的** [70, 71]。**通过向 2PC 学习，我们会一步步走向更好的共识算法**，**例如 [[ZooKeeper]]（Zab）和 etcd（**Raft**）所用的那些。**

##### 9.4.1 Atomic Commit and Two-Phase Commit (2PC)（p354）

> [!abstract] 单机上的原子性是怎么来的
> **在第 7 章我们了解到，事务原子性的目的是在做若干次写的过程中如果某件事出了差错，能提供简单的语义。一个事务的结果要么是一次成功的提交（事务的所有写被持久化），要么是一次中止（事务的所有写被回滚，即被撤销或丢弃）。**
> **原子性防止失败的事务用半成品结果与半更新的状态把数据库搞得一片狼藉。这对于多对象事务**（**见 "Single-Object and Multi-Object Operations" p228**）**和需要维护二级索引的数据库尤其重要。每个二级索引都是与主键数据分离的一个数据结构**——因此，**如果你修改了某些数据，相应的改动也必须在二级索引中被作出。原子性确保了二级索引与主键数据保持一致**（**如果这个索引与主键数据不一致，它就没多大用了**）。**

###### From single-node to distributed atomic commit（p354）

**对于只在单个数据库节点上执行的事务，原子性通常由存储引擎实现（p354）：**

| 步骤 | 内容 |
|---|---|
| **1** | **当客户端请求数据库节点提交该事务时，数据库把该事务的写持久化**（**通常在一个 write-ahead log 里；见 "Making B-trees reliable" p82**），**然后把一条 commit record（提交记录）追加到磁盘上的日志里。** |
| **2** | **如果数据库在这个过程的中间崩溃，这个事务会在节点重启时从日志中被恢复**：**如果那条 commit record 在崩溃之前被成功写到了磁盘上，这个事务就被认为是已提交的；如果不是，那么来自该事务的任何写都被回滚。** |

> [!warning] 关键：单机上的「提交时刻」
> **因此，在单个节点上，事务提交关键地依赖于数据被持久化地写入磁盘的顺序：先写数据，再写 commit record** [72]。
> **决定一个事务是提交还是中止的关键时刻，就是磁盘写完那条 commit record 的时刻**：**在那个时刻之前，中止仍然是可能的**（**由于崩溃**）；**而在那个时刻之后，这个事务就被认为已提交了**（**即使数据库崩溃**）。
> **于是，是单个设备**（**连接到某个特定节点上的、某块特定磁盘的控制器**）**让这次提交成为原子的。**

> [!question] 如果多个节点参与同一个事务呢？（p354）
> **例如，也许你有一个分区数据库中的多对象事务，或者一个按词条分区的二级索引**（**在这种情形下索引条目可能与主键数据在不同的节点上；见 "Partitioning and Secondary Indexes" p206**）。**大多数「NoSQL」分布式数据存储不支持这样的分布式事务，但各种集群化的关系系统支持**（**见 "Distributed Transactions in Practice" p360**）。
> **在这些情形下，仅仅向所有节点发一个提交请求、然后在每个节点上各自独立地提交这个事务是不够的。这样做很容易出现「提交在某些节点上成功、在另一些节点上失败」的情况，那会违反原子性保证：**

| 失败情形 | 说明 |
|---|---|
| **约束冲突** | **某些节点可能检测到约束违反或冲突，使得中止是必要的，而其他节点能够成功提交。** |
| **请求丢失** | **某些提交请求可能在网络中丢失，最终由于超时而中止，而其他提交请求通过了。** |
| **节点崩溃** | **某些节点可能在 commit record 被完整写入之前崩溃，并在恢复时回滚，而其他节点成功提交。** |

> [!warning] 提交必须是不可撤销的（irrevocable，p354）
> **如果某些节点提交了这个事务、而另一些节点中止了它，这些节点就变得彼此不一致**（**就像图 7-3 那样**）。**而且一旦一个事务在某个节点上被提交了，如果后来发现它在另一个节点上被中止了，它是不能被撤回的。**
> **出于这个原因，一个节点只有在确信事务中的所有其他节点也将会提交之后，才可以提交。**
> **一个事务提交必须是不可撤销的——你不允许改变主意、在一个事务已经被提交之后追溯性地中止它。** 这条规则的理由是：**一旦数据被提交，它就对其他事务可见，于是其他客户端可能开始依赖那些数据**；**这条原则构成了 read committed 隔离的基础**（**见 "Read Committed" p234**）。**如果一个事务被允许在提交之后中止，那么任何读过那些已提交数据的事务就都会基于「被追溯性宣布为不曾存在过」的数据——于是它们也都要被回滚。**
> **（一个已提交事务的效果稍后由另一个补偿事务（compensating transaction）来撤销是可能的** [73, 74]。**然而，从数据库的视角看，这另一个事务是一个独立的事务，因此任何跨事务的正确性需求都是应用自己的问题。）**

###### Introduction to two-phase commit（p355）

> [!abstract] 定义与出处
> **两阶段提交是一个用于跨多个节点实现原子事务提交的算法**——即**确保所有节点要么都提交、要么都中止。它是分布式数据库中的一个经典算法** [13, 35, 75]。
> **2PC 在某些数据库内部被使用，也以 XA 事务的形式被提供给应用** [76, 77]（**例如被 Java Transaction API 支持**），**或通过 WS-AtomicTransaction 用于 SOAP web 服务** [78, 79]。
> **2PC 的基本流程如图 9-9 所示。与单节点事务的单个提交请求不同，2PC 中的提交/中止过程被拆成了两个阶段**（**名字就是这么来的**）。

> [!warning] 别混淆 **两阶段提交** 与 2PL（边栏）
> **两阶段提交（2PC）与两阶段加锁（见 "Two-Phase Locking (2PL)" p257）是两件非常不同的东西。2PC 在分布式数据库中提供原子提交，而 2PL 提供可串行化的隔离。为了避免混淆，最好把它们想成完全独立的概念，并忽略名字上那点不幸的相似。**

- **2PC 使用了一个通常在单节点事务中不出现的新组件：一个协调者（coordinator，也称为 transaction manager）。**
- **协调者常常被实现为「发出该事务的那个应用进程内部」的一个库**（**例如嵌入在一个 Java EE 容器里**），**但它也可以是一个独立的进程或服务。这类协调者的例子包括 Narayana、JOTM、BTM 或 MSDTC。**

| 阶段 | 流程 |
|---|---|
| **准备数据** | **一个 2PC 事务照常以应用在多个数据库节点上读写数据开始。我们称这些数据库节点为该事务的参与者（participants）。** |
| **阶段 1（prepare）** | **当应用准备提交时，协调者开始阶段 1：它向每个节点发送一个 prepare 请求，问它们是否能够提交。协调者然后追踪来自参与者的响应。** |
| **决策与阶段 2** | **如果所有参与者都回复 "yes"（表示它们准备好提交），那么协调者在阶段 2 发出一个 commit（提交）请求，这次提交才真正发生。如果任何一个参与者回复 "no"，协调者在阶段 2 向所有节点发出一个 abort（中止）请求。** |

> [!note] 一个恰切的比喻（p356）
> **这个过程有点像西方文化中的传统婚礼仪式**：**牧师分别问新娘与新郎是否愿意与对方结婚，并且通常从双方得到 "I do" 的回答。在收到双方的确认之后，牧师宣布二人为夫为妻：这个事务被提交了，而这个幸福的事实被广播给所有在场者。如果新娘或新郎任何一方没有说 "yes"，仪式就被中止** [73]。

###### A system of promises（p356）

> [!question] 为什么两阶段就够、而一阶段不够？（p356）
> **从这段简短的描述，可能还看不出为什么两阶段提交能确保原子性、而跨若干节点的一阶段提交不能。想必 prepare 与 commit 请求在两阶段情形下也同样容易丢失。到底是什么让 2PC 不同？**
> **为了理解它为什么有效，我们需要把这个过程拆得更细一点：**

| 步骤 | 内容 |
|---|---|
| **1** | **当应用想要开始一个分布式事务时，它向协调者请求一个事务 ID。这个事务 ID 是全局唯一的。** |
| **2** | **应用在每个参与者上都开始一个单节点事务，并把那个全局唯一的事务 ID 附到那个单节点事务上。所有的读写都在这些单节点事务中的某一个里完成。如果在这个阶段出了任何差错**（**例如一个节点崩溃或一个请求超时**），**协调者或任何参与者都可以中止。** |
| **3** | **当应用准备提交时，协调者向所有参与者发送一个 prepare 请求，带上那个全局事务 ID。如果这些请求中有任何失败或超时，协调者就向所有参与者发送一个针对该事务 ID 的 abort 请求。** |
| **4** | **当一个参与者收到 prepare 请求时，它要确保自己在任何情况下都确定地能够提交这个事务。这包括把全部事务数据写到磁盘**（**一次崩溃、一次断电、或磁盘空间耗尽，都不是稍后拒绝提交的可接受借口**），**以及检查任何冲突或约束违反。通过向协调者回复 "yes"，该节点承诺：如果被要求，它会无错误地提交这个事务。换句话说，这个参与者交出了中止该事务的权利，但并没有真正提交它。** |
| **5** | **当协调者收到了全部 prepare 请求的响应后，它就这个事务是提交还是中止做出一个确定的决定**（**只有当所有参与者都投 "yes" 时才提交**）。**协调者必须把那个决定写到它磁盘上的事务日志里，以便它随后万一崩溃时知道自己当时是怎么决定的。这被称为提交点（commit point）。** |
| **6** | **一旦协调者的决定被写到磁盘上，那个提交或中止请求就被发给所有参与者。如果这个请求失败或超时，协调者必须永远重试，直到成功。再也不能回头了：如果那个决定是提交，那么无论需要多少次重试，那个决定都必须被强制执行。如果某个参与者在此期间崩溃了，这个事务会在它恢复时被提交**——因为**该参与者投了 "yes"，它在恢复时就不能拒绝提交。** |

> [!warning] 两个「不归点」（p357）
> **于是，这个协议包含两个关键的「不归点（points of no return）」：**
> 1. **当一个参与者投 "yes" 时，它承诺它稍后确定地能够提交**（**尽管协调者仍可能选择中止**）；
> 2. **一旦协调者做出了决定，那个决定就是不可撤销的。**
> **这两个承诺确保了 2PC 的原子性。**（**单节点原子提交把这两个事件压缩成了一个：把 commit record 写到事务日志里。**）
> **回到婚礼的比喻**：**在说 "I do" 之前，你和你的新娘/新郎有通过说 "No way!"（或类似的话）来中止这个事务的自由。然而，在说了 "I do" 之后，你不能收回那句话。如果你在说了 "I do" 之后晕倒了、并且没有听到牧师说出 "You are now husband and wife" 那些话，那也改变不了这个事务已经被提交了的事实。当你稍后恢复意识时，你可以通过向牧师查询你那个全局事务 ID 的状态来发现自己是否已婚**，**或者你可以等着牧师下一次重试那个提交请求**（**因为那些重试会在你昏迷的整个期间持续进行**）。

###### Coordinator failure（p358）

> [!abstract] 我们已经讨论了参与者或网络失效的情形……
> **我们已经讨论了在 2PC 期间如果某个参与者或网络失效会发生什么**：**如果任何 prepare 请求失败或超时，协调者就中止这个事务；如果任何 commit 或 abort 请求失败，协调者就无限期地重试它们。然而，如果协调者崩溃了会发生什么，就不那么清楚了。**
> - **如果协调者在发送 prepare 请求之前就失效了，一个参与者可以安全地中止这个事务。**
> - **但一旦某个参与者收到了 prepare 请求并投了 "yes"，它就不能再单方面地中止了**——它**必须等着从协调者那里听到这个事务是被提交还是被中止。** 如果在这一点上**协调者崩溃了、或网络失效了，这个参与者除了等待之外无能为力。一个处于这种状态的参与者事务被称为 in doubt（存疑）或 uncertain（不确定）。**

> [!info] 建议复习原书图表：第 358 页 - 图 9-10
> **协调者在参与者投了 "yes" 之后崩溃：协调者其实决定要提交，数据库 2 也收到了提交请求，但协调者在把提交请求发给数据库 1 之前就崩了，于是数据库 1 不知道该提交还是中止——连超时也帮不上忙。**

> [!warning] 为什么连超时都不管用（p358）
> **在这个例子里，协调者实际上决定了要提交，而且数据库 2 收到了那个提交请求。然而协调者还没来得及把提交请求发给数据库 1 就崩溃了，于是数据库 1 不知道该提交还是该中止。即使超时也无助于此**：**如果数据库 1 在超时后单方面中止，它最终会与已经提交的数据库 2 不一致。同样地，单方面地提交也是不安全的**，因为**另一个参与者可能已经中止了。**
> **在没听到协调者消息的情况下，这个参与者无法知道该提交还是该中止。原则上，参与者之间可以互相通信、弄清每个参与者是怎么投的、并达成某种一致，但那不属于 2PC 协议。**
> > [!tip] 唯一出路
> > **2PC 能够完成的唯一方式是等待协调者恢复。这就是为什么协调者必须在向参与者发送 commit 或 abort 请求之前，先把它的提交或中止决定写到磁盘上的事务日志里**：**当协调者恢复时，它通过读自己的事务日志来确定所有 in-doubt 事务的状态。任何在协调者日志里没有 commit record 的事务都被中止。**
> > **因此，2PC 的提交点归根到底就是协调者上的一次普通的单节点原子提交。**

###### Three-phase commit（p359）

> [!abstract] 2PC 被称为阻塞式原子提交协议
> **两阶段提交被称为阻塞式（blocking）原子提交协议**，因为**2PC 可能卡在等待协调者恢复这一点上。理论上，是有可能做出一个非阻塞的原子提交协议的，使得它在某个节点失效时不会卡住。然而，在实践里让它工作起来并不那么直接。**
> **作为 2PC 的替代，一个被称为三阶段提交（3PC）的算法被提出过** [13, 80]。**然而，3PC 假定了「有界延迟的网络」与「有界响应时间的节点」；在大多数具有无界网络延迟与进程暂停的实际系统中**（**见第 8 章**），**它无法保证原子性。**
> **一般来说，非阻塞的原子提交需要一个完美的故障检测器（perfect failure detector）** [67, 71]——**即一种用于判断某个节点是否已经崩溃的可靠机制。在一个有无界延迟的网络里，超时并不是一个可靠的故障检测器**，因为**即使没有节点崩溃，一个请求也可能由于网络问题而超时。**
> **出于这个原因，尽管协调者失效这个已知问题存在，2PC 仍被继续使用。**

##### 9.4.2 Distributed Transactions in Practice（p360）

> [!abstract] 毁誉参半
> **分布式事务，尤其是那些用两阶段提交实现的，名声不佳。一方面，它们被视为提供了一项重要的、否则很难达成的安全保证；另一方面，它们也因为造成运维问题、拖垮性能、以及承诺了超出自己能交付的东西而受到批评** [81, 82, 83, 84]。**许多云服务由于其引发的运维问题而选择不实现分布式事务** [85, 86]。
> **某些分布式事务实现带有沉重的性能惩罚**——例如，**MySQL 中的分布式事务被报告比单节点事务慢 10 倍以上** [87]，**所以难怪有人建议别用它们。两阶段提交固有的大部分性能代价来自崩溃恢复所需的额外磁盘 fsync** [88]，**以及额外的网络往返。**

> [!warning] 必须先精确区分两类「分布式事务」（p360）
> | 类型 | 定义 | 例子 |
> |---|---|---|
> | **数据库内部的分布式事务（Database-internal）** | **某些分布式数据库（即在标准配置下就使用复制与分区的数据库）支持其节点之间的内部事务。在这种情况下，参与该事务的所有节点运行的是同一套数据库软件。** | **VoltDB 与 MySQL Cluster 的 NDB 存储引擎就有这种内部事务支持。** |
> | **异构的分布式事务（Heterogeneous）** | **在一个异构事务里，参与者是两种或更多种不同的技术：例如来自不同厂商的两个数据库，甚至像消息代理这样的非数据库系统。一个跨越这些系统的分布式事务必须确保原子提交，即使这些系统的内部可能完全不同。** | XA 场景 |
> **数据库内部事务不必与任何其他系统兼容，因此它们可以使用任何协议、并应用特定于该技术的优化。出于这个原因，数据库内部的分布式事务往往工作得相当好。另一方面，跨越异构技术的事务则困难得多。**

###### Exactly-once message processing（p360）

> [!tip] 异构分布式事务能做什么
> **异构分布式事务让差异很大的系统能够以强有力的方式被集成。例如，一条来自消息队列的消息可以在「且仅当处理该消息的那个数据库事务成功提交时」被确认为已处理。**
> **这通过把「消息确认」与「数据库写」在单个事务中原子地提交来实现。有了分布式事务支持，即使消息代理与数据库是跑在不同机器上的两个互不相关的技术，这也是可能的。**
> **如果消息投递或数据库事务中任一失败，两者都被中止，于是消息代理可以稍后安全地重新投递该消息。因此，通过原子地提交这条消息及其处理的副作用，我们可以确保这条消息被有效地处理了恰好一次（exactly once），即使这需要重试几次才成功。那次中止会丢弃这个部分完成事务的任何副作用。**
> - **然而，这样的分布式事务只有在「受该事务影响的所有系统都能使用同一个原子提交协议」的前提下才成立。** 例如，**假设处理某条消息的一个副作用是发一封邮件，而邮件服务器不支持两阶段提交**：**那么如果消息处理失败并被重试，这封邮件可能被发送两次或更多次。**
> - **但如果处理一条消息的所有副作用都在事务中止时被回滚，那么这个处理步骤就可以安全地被重试，就像什么都没发生过一样。**
> **我们将在第 11 章回到 exactly-once 消息处理这个话题。**

###### XA transactions（p361）

> [!abstract] 定义与现状
> **X/Open XA（eXtended Architecture 的简称）是一个用于跨异构技术实现两阶段提交的标准** [76, 77]。**它于 1991 年被引入，并已被广泛实现**：**XA 被许多传统关系数据库**（**包括 PostgreSQL、MySQL、DB2、SQL Server 和 Oracle**）**与消息代理**（**包括 ActiveMQ、HornetQ、MSMQ 和 IBM MQ**）**所支持。**

| 要点 | 说明 |
|---|---|
| **它不是一个网络协议** | **XA 不是网络协议——它只是一个用于与事务协调者对接的 C API。这个 API 在其他语言里也存在绑定**；例如，**在 Java EE 应用的世界里，XA 事务是用 Java Transaction API（JTA）实现的**，而 **JTA 又被许多使用 JDBC 的数据库驱动、以及使用 JMS API 的消息代理驱动所支持。** |
| **驱动的角色** | **XA 假定你的应用使用一个网络驱动或客户端库来与参与者数据库或消息服务通信。如果这个驱动支持 XA，那就意味着它会调用 XA API 来判断某个操作是否应该成为分布式事务的一部分**——**如果是，它就把必要的信息发给数据库服务器。这个驱动还会暴露回调，协调者可以通过这些回调要求参与者 prepare、commit 或 abort。** |
| **协调者往往是一个库** | **事务协调者实现 XA API。这个标准并没有规定它应当如何实现，但在实践中协调者往往只是被载入「发出该事务的那个应用」所在进程的一个库**（**而不是一个独立的服务**）。**它跟踪一个事务中的参与者，在要求它们 prepare 之后收集它们的响应**（**通过回调进驱动**），**并使用本地磁盘上的一个日志来跟踪每个事务的提交/中止决定。** |

> [!warning] 协调者随应用进程一起崩溃的后果（p361–362）
> **如果应用进程崩溃了，或者应用所在的机器挂了，协调者就随之而去。任何带着「已 prepared 但未提交」事务的参与者就卡在了 in doubt 状态。由于协调者的日志位于应用服务器的本地磁盘上，那台服务器必须被重启，并且那个协调者库必须读它的日志来恢复每个事务的提交/中止结果。只有到那时，协调者才能通过数据库驱动的 XA 回调来要求参与者提交或中止。数据库服务器不能直接联系协调者，因为所有通信都必须经过它自己的客户端库。**

###### Holding locks while in doubt（p362）

> [!question] 为什么 in doubt 这么要命？（p362）
> **我们为什么这么在意一个事务卡在 in doubt？系统的其余部分能不能就去干自己的活、忽略那个最终会被清理掉的 in-doubt 事务？**
> **问题出在锁上。正如 "Read Committed" p234 所讨论，数据库事务通常会对它们修改的任何行取一个行级排他锁，以防止脏写。此外，如果你想要可串行化隔离，一个使用两阶段加锁的数据库还必须对该事务读过的任何行取一个共享锁**（**见 "Two-Phase Locking (2PL)" p257**）。
> **数据库在事务提交或中止之前不能释放那些锁**（**在图 9-9 中被画成一块阴影区域**）。**因此，当使用两阶段提交时，一个事务必须在它处于 in doubt 的整个期间保持住那些锁。**
> - **如果协调者崩溃了、并花了 20 分钟才重新启动，那些锁就会被保持 20 分钟。**
> - **如果协调者的日志由于某种原因彻底丢失了，那些锁就会被永远保持**——**或者至少一直保持到这个局面被管理员手工解决为止。**
> **当那些锁被保持期间，没有其他事务可以修改那些行。取决于数据库，其他事务甚至可能被阻塞在读那些行上。于是，其他事务不能简单地继续它们的业务**——**如果它们想访问同样的数据，它们就会被阻塞。这可能导致你的应用的很大一部分变得不可用，直到那个 in-doubt 事务被解决。**

###### Recovering from coordinator failure（p363）

> [!abstract] 理论与现实的差距
> **理论上，如果协调者崩溃并被重启，它应当干净地从日志中恢复自己的状态、并解决任何 in-doubt 事务。然而在实践中，孤立的（orphaned）in-doubt 事务确实会发生** [89, 90]——**即那些由于某种原因协调者无法决定其结果的事务**（**例如因为事务日志由于一个软件 bug 而丢失或被破坏**）。**这些事务无法被自动解决，于是它们永远地坐在数据库里，持有锁并阻塞其他事务。**
> - **即使重启你的数据库服务器也修不好这个问题**，因为**一个正确的 2PC 实现必须跨重启保留一个 in-doubt 事务的锁**（**否则它就有违反原子性保证的风险**）。**这是一个棘手的局面。**
> - **唯一的出路是让一个管理员手工决定是提交还是回滚这些事务。** 这位**管理员必须检查每个 in-doubt 事务的参与者，确定是否有任何参与者已经提交或中止了，然后把同样的结果应用到其他参与者上。解决这个问题可能需要大量的人工投入**，而且**多半需要在一次严重的生产事故中、在巨大的压力与时间压力下完成**（**否则，协调者为什么会处在这么糟糕的状态呢？**）。

> [!warning] heuristic decisions：一个「可能破坏原子性」的紧急逃生口
> **许多 XA 实现有一个被称为启发式决定（heuristic decisions）的紧急逃生口**：**允许一个参与者在没有协调者确定决定的情况下，单方面地决定中止或提交一个 in-doubt 事务** [76, 77, 91]。
> **需要说清楚的是，这里的 heuristic 是一个委婉说法，实际含义是「大概会破坏原子性」**，因为**它违反了两阶段提交里的那套承诺体系**。因此，**启发式决定只是为了从灾难性局面中脱身而设计的，不是为了日常使用。**

###### Limitations of distributed transactions（p363）

> [!abstract] 协调者本身就是一个数据库
> **XA 事务解决了「让若干参与者数据系统彼此保持一致」这个真实而重要的问题，但如我们所见，它们也引入了重大的运维问题。特别地，关键的领悟是：那个事务协调者本身就是一种数据库**（**其中存储的是事务的结果**），**因此它需要以与其他任何重要数据库同等的谨慎来对待：**

| 限制 | 说明 |
|---|---|
| **单点故障** | **如果协调者没有被复制、而只跑在一台机器上，它就是整个系统的单点故障**（**因为它的失效会导致其他应用服务器阻塞在由 in-doubt 事务所持有的锁上**）。**令人惊讶的是，许多协调者实现默认并不是高可用的，或者只有很初级的复制支持。** |
| **破坏了无状态假设** | **许多服务端应用是在一种无状态模型中被开发的**（**正如 HTTP 所推崇的那样**），**所有持久化状态都存在数据库里**，其优点是**应用服务器可以被随意地增加和删除。然而，当协调者是应用服务器的一部分时，这就改变了部署的性质。** 突然之间，**协调者的日志成了持久系统状态的关键部分**——**与数据库本身同等重要**，因为**协调者的日志是在崩溃之后恢复 in-doubt 事务所必需的。这样的应用服务器不再是无状态的了。** |
| **最低公分母** | **由于 XA 需要与范围广泛的数据系统兼容，它必然是一个最低公分母。** 例如，**它无法检测跨不同系统的死锁**（**因为那需要一个标准化的协议来让各个系统交换「每个事务正在等待哪些锁」的信息**），**而且它不能与 SSI 一起工作**（**见 "Serializable Snapshot Isolation (SSI)" p261**），因为**那需要一个用于识别跨不同系统冲突的协议。** |
| **放大故障** | **对于数据库内部的分布式事务（不是 XA），限制没有那么大**——例如，**一个分布式的 SSI 是可能的。然而仍然存在这样一个问题：为了让 2PC 成功提交一个事务，所有参与者都必须响应。于是，如果系统的任何一个部分坏了，这个事务也失败。因此，分布式事务有一种放大故障的倾向，这与我们构建容错系统的目标背道而驰。** |

> [!tip] 那我们该怎么办？（p364）
> **这些事实是否意味着我们应该放弃「让若干系统彼此保持一致」的全部希望？不完全——存在一些替代方法，它们允许我们在没有异构分布式事务痛苦的情况下达成同样的事情。我们会在第 11 章与第 12 章回到这些方法。但首先，我们应当把**共识**这个话题收个尾。**

##### 9.4.3 Fault-Tolerant Consensus（p364）

> [!abstract] 形式化定义
> **非正式地，共识意味着让若干节点在某件事上达成一致。** 例如，**如果若干人同时试图预订一架飞机上的最后一个座位、或同一个剧院里的同一个座位、或试图用同一个用户名注册一个账号，那么就可以用一个共识算法来决定这些互不兼容的操作中哪一个应当是赢家。**
> **共识问题通常被形式化如下：一个或多个节点可以提议值（propose values），而共识算法决定（decides）其中的某个值。** 在预订座位的例子里：**当若干客户同时试图买最后一个座位时，处理每个客户请求的那个节点可能提议它正在服务的那个客户的 ID，而那个「决定」指出了这些客户中的哪一个得到了这个座位。**

> [!warning] 共识算法必须满足的四个性质（p365，必考）
> **在这个形式化里，一个共识算法必须满足下列性质** [25]：^xiii^
> ^xiii^ **这个特定的共识变体被称为 uniform consensus**，**在带有不可靠故障检测器的异步系统中，它等价于 regular consensus** [71]。**学术文献通常说的是 processes（进程）而不是 nodes（节点），但本书为了与其余部分保持一致，这里使用节点。**
>
> | 性质 | 定义 | 类别 |
> |---|---|---|
> | **Uniform agreement（一致同意）** | **没有两个节点做出不同的决定。** | safety |
> | **Integrity（完整性）** | **没有节点决定两次。** | safety |
> | **Validity（有效性）** | **如果一个节点决定值 $v$，那么 $v$ 是被某个节点提议的。** | safety |
> | **Termination（终止性）** | **每一个没有崩溃的节点最终都会决定某个值。** | **liveness** |
>
> **uniform agreement 与 integrity 这两个性质定义了共识的核心思想：每个人都就同一个结果做出决定，而且一旦你已经决定了，你就不能改变主意。** validity 性质**主要是为了排除那些平凡的解**：例如，**你可以有一个无论提议什么都总是决定 `null` 的算法；这个算法会满足 agreement 与 integrity，但不满足 validity。**

> [!tip] 为什么容错是难的（p365）
> - **如果你不在乎容错，满足前三个性质是容易的**：你**只要硬编码一个节点作为「独裁者」，并让那个节点做所有的决定。然而，如果那个节点失效了，这个系统就再也不能做出任何决定了。** 事实上，**这正是我们在两阶段提交里看到的情形：如果协调者失效了，in-doubt 的参与者就无法决定该提交还是该中止。**
> - **termination 性质形式化了「容错」这个想法。它本质上说一个共识算法不能只是坐在那里永远什么都不做**——换句话说，**它必须取得进展（make progress）。即使某些节点失效了，其他节点仍然必须达成一个决定。**（**Termination 是一个活性性质，而另外三个是安全性质**——**见 "Safety and liveness" p308**。）
> - **共识的系统模型假定：当一个节点「崩溃」时，它突然消失并且再也不回来。**（**不是软件崩溃，而是想象发生了一场地震，容纳你的那个节点的数据中心被山体滑坡摧毁了。你必须假定你的节点被埋在三十英尺深的泥浆之下，永远不会再上线。**）**在这个系统模型里，任何必须等待某个节点恢复的算法都将无法满足 termination 性质。特别是，2PC 并不符合 termination 的要求。**
> - **当然，如果所有节点都崩溃了、没有一个还在运行，那么任何算法都不可能决定任何事情。一个算法能容忍的失效数量是有上限的**：事实上，**可以证明任何共识算法都要求至少要有多数节点正确运行，才能保证 termination** [67]。**那个多数就可以安全地构成一个 quorum**（**见 "Quorums for reading and writing" p179**）。
> - **因此，termination 性质受制于「少于半数节点崩溃或不可达」这个假设。然而，大多数共识实现确保那三个安全性质——agreement、integrity 与 validity——总是被满足，即使多数节点失效、或者存在严重的网络问题** [92]。**于是，一次大规模停机可以让这个系统无法处理请求，但它不可能通过导致它做出无效决定来破坏这个共识系统。**
> - **大多数共识算法假定不存在拜占庭故障**（**如 "Byzantine Faults" p304 所讨论**）。**也就是说，如果一个节点没有正确遵循协议**（**例如它向不同节点发送了互相矛盾的消息**），**它可能破坏协议的安全性质。只要少于三分之一的节点是拜占庭故障的，让共识对拜占庭故障健壮是可能的** [25, 93]，**但本书没有空间详细讨论那些算法。**

###### Consensus algorithms and total order broadcast（p366）

- **最著名的容错共识算法是 Viewstamped Replication（VSR）** [94, 95]**、Paxos** [96, 97, 98, 99]**、Raft** [22, 100, 101] **和 Zab** [15, 21, 102]。**这些算法之间有相当多的相似之处，但它们并不相同** [103]。**本书不会深入不同算法的全部细节**：**只要了解它们共有的一些高层想法就够了**，**除非你要自己实现一个共识系统**（**这大概是不可取的——它很难** [98, 104]）。
- > [!abstract] 它们其实是全序广播算法
> **这些算法中的大多数实际上并不直接使用上面描述的那个形式模型**（**提议并决定单个值，同时满足 agreement、integrity、validity 与 termination 性质**）。**相反，它们决定的是一「序列」的值**，这使得**它们成为全序广播算法**（**如本章前面 "Total Order Broadcast" p348 所讨论的**）。
> **记住，全序广播要求消息恰好一次地、以相同的顺序、投递给所有节点。如果你仔细想想，这等价于执行若干轮共识**：**在每一轮里，节点们提议它们接下来想发的那条消息，然后决定全序中下一条要被投递的消息** [67]。
> **所以，全序广播等价于重复若干轮的共识**（**每一次共识决定对应一次消息投递**）：
>
> | 由什么保证 | 得到什么 |
> |---|---|
> | **由于共识的 agreement 性质** | **所有节点决定以相同的顺序投递相同的消息。** |
> | **由于 integrity 性质** | **消息不会被重复。** |
> | **由于 validity 性质** | **消息不会被破坏，也不会凭空被捏造出来。** |
> | **由于 termination 性质** | **消息不会丢失。** |
> **Viewstamped Replication、Raft 和 Zab 直接实现了全序广播**，因为**这比重复若干轮「一次一个值的共识」更高效。在 Paxos 的情形下，这种优化被称为 Multi-Paxos。**

###### Single-leader replication and consensus（p367）

> [!question] 这不就是第 5 章讲过的东西吗？（p367）
> **在第 5 章我们讨论了单主复制**（**见 "Leaders and Followers" p152**），**它把所有写都交给主节点，并以相同的顺序把它们应用到从节点，从而让副本保持最新。这不本质上就是全序广播吗？为什么我们在第 5 章里完全不需要操心共识？**
> **答案归结于「主节点是怎么被选出来的」。如果主节点是由你们运维团队里的人类手动选择并配置的，那你基本上就有了一个「独裁型的共识算法」**：**只允许一个节点接受写**（**即就复制日志中写的顺序做决定**），**而如果那个节点挂了，系统在运维人员手动配置另一个节点当主节点之前，就变得不可写。这样的系统在实践中可以工作得很好，但它不满足共识的 termination 性质**，因为**它需要人的介入才能取得进展。**
> **有些数据库执行自动的选主与 failover，在旧的主节点失效时把一个从节点提升为新的主节点**（**见 "Handling Node Outages" p156**）。**这让我们更接近容错的全序广播，从而更接近解决共识。**
> **然而，这里有个问题。我们前面讨论过脑裂的问题，并说过所有节点需要就「谁是主节点」达成一致**——否则**两个不同的节点可能各自相信自己是主节点，并因此让数据库陷入不一致的状态。于是，我们需要共识来选出一个主节点。**
> **但如果这里描述的那些共识算法实际上都是全序广播算法，而全序广播又像单主复制，而单主复制又需要一个主节点，那么……**
> > [!warning] 表面上的循环论证
> > **看起来，为了选出一个主节点，我们首先需要一个主节点。为了解决共识，我们必须先解决共识。我们怎么跳出这个困局？**

###### Epoch numbering and quorums（p368）

> [!abstract] 打破循环的两个手段
> **到目前为止讨论过的所有共识协议都在内部以某种形式使用一个主节点，但它们并不保证那个主节点是唯一的。相反，它们可以做出一个更弱的保证：这些协议定义了一个 epoch number（纪元号）**（**在 Paxos 中称为 ballot number，在 Viewstamped Replication 中称为 view number，在 Raft 中称为 term number**），**并保证在每一个 epoch 内，那个主节点是唯一的。**
> **每当当前的主节点被认为已经死了，节点之间就会启动一次投票来选举一个新的主节点。这次选举被赋予一个递增的 epoch number，于是 epoch number 是全序的、单调递增的。如果在两个不同 epoch 里的两个不同主节点之间发生冲突**（**也许因为前一任主节点其实并没有真的死**），**那么拥有更高 epoch number 的那个主节点胜出。**
> **在一个主节点被允许决定任何事情之前，它必须首先检查是否不存在某个「可能做出冲突决定」的、拥有更高 epoch number 的其他主节点。**
> **一个主节点怎么知道它还没有被其他节点赶下台？回忆 "The Truth Is Defined by the Majority" p300**：**一个节点未必能信任它自己的判断**——**仅仅因为某个节点认为自己是主节点，并不必然意味着其他节点接受它作为它们的主节点。**

| 要点 | 说明 |
|---|---|
| **必须收集 quorum 的票** | **相反，它必须从一个 quorum 的节点那里收集票**（**见 "Quorums for reading and writing" p179**）。**对于主节点想做的每一个决定，它都必须把那个被提议的值发给其他节点，并等待一个 quorum 的节点做出赞成的响应。这个 quorum 通常（但不总是）由多数节点组成** [105]。**一个节点只有在它不知道任何拥有更高 epoch 的其他主节点时，才会对该提议投赞成票。** |
| **两轮投票及其重叠要求** | **于是我们有两轮投票：一次用来选出一个主节点，另一次用来对这个主节点的提议投票。关键的洞见是：这两次投票的 quorum 必须重叠：如果对某个提议的投票成功了，投了赞成票的节点中至少有一个必须也曾参加过最近的那次选主** [105]。 |
| **由此得出的结论** | **因此，如果对某个提议的投票没有暴露出任何更高编号的 epoch，那么当前的主节点就可以断定：没有发生过一次带有更高 epoch number 的选主**，因此**可以确信它仍然持有这个领导地位。它于是可以安全地决定那个被提议的值。** |

> [!warning] 与 2PC 的相似与三个关键差别（p368）
> **这个投票过程表面上与两阶段提交相似。最大的差别在于**：
> 1. **在 2PC 里协调者不是被选出来的**；
> 2. **容错的共识算法只需要来自多数节点的票，而 2PC 需要每一个参与者都投 "yes"**；
> 3. **此外，共识算法定义了一个恢复过程，通过这个恢复过程，节点可以在选出新的主节点之后进入一致的状态，从而确保那些安全性质总是被满足。**
> **这些差别对一个共识算法的正确性与容错性来说是关键的。**

###### Limitations of consensus（p369）

> [!tip] 先说好话
> **共识算法对分布式系统来说是一个巨大的突破**：**它们把具体的安全性质（agreement、integrity 与 validity）带进了「其他一切都充满不确定性」的系统，而且尽管如此它们仍然保持容错**（**只要多数节点在工作并可达，它们就能取得进展**）。**它们提供全序广播，因此它们也可以以容错的方式实现线性一致的原子操作**（**见 "Implementing linearizable storage using total order broadcast" p350**）。
> **然而，它们并没有被到处使用，因为这些好处是有代价的：**

| 代价 / 限制 | 说明 |
|---|---|
| **本质上是一种同步复制** | **节点在对提议做决定之前必须先投票，这个过程是一种同步复制。正如 "Synchronous Versus Asynchronous Replication" p153 所讨论，数据库常常被配置为使用异步复制。在这种配置里，某些已提交的数据在 failover 时可能会丢失——但许多人为了更好的性能而选择接受这个风险。** |
| **总是需要严格多数** | **共识系统总是需要一个严格多数才能运作。这意味着你至少需要三个节点才能容忍一次失效**（**三台里剩下的两台构成多数**），**或者至少需要五个节点才能容忍两次失效**（**五台里剩下的三台构成多数**）。**如果一次网络故障把某些节点与其他节点切断了，只有处于多数那一部分的网络才能取得进展，其余部分被阻塞**（**另见 "The Cost of Linearizability" p335**）。 |
| **成员集合往往固定** | **大多数共识算法假定参与投票的节点集合是固定的**，这意味着**你不能随意地在集群里增加或删除节点。共识算法的动态成员扩展允许集群里的节点集合随时间变化，但它们比静态成员算法要难懂得多。** |
| **依赖超时检测失效** | **共识系统一般依赖超时来检测失效节点。在延迟高度可变的环境中，特别是地理分布式系统里，常常发生一个节点由于一次瞬时网络问题而错误地认为主节点已经失效的情况。尽管这个错误并不伤害安全性质，频繁的选主会导致糟糕的性能**，因为**这个系统最终可能把更多的时间花在选主上，而不是做任何有用的工作。** |
| **对某些网络问题特别敏感** | **有时，共识算法对网络问题特别敏感。例如，Raft 已被证明存在一些令人不快的边界情形** [106]：**如果整个网络都正常工作，唯独某一条特定的网络链路持续不可靠，Raft 可能进入「领导权在两个节点之间反复弹震」或「当前主节点被迫反复辞职」的局面，于是该系统实际上永远无法取得进展。其他共识算法也有类似问题**，而**设计对不可靠网络更健壮的算法仍然是一个开放的研究问题。** |

##### 9.4.4 Membership and Coordination Services（p370）

> [!question] 像 [[ZooKeeper]] 或 etcd 这样的项目，常被描述为「分布式键值存储」或「协调与配置服务」。它们的 API 看起来和数据库非常像（你可以读写某个键的值、并遍历键）。那么，如果它们基本上就是数据库，为什么还要费那么大劲实现一个共识算法？它们与任何其他种类的数据库有什么不同？
> **为了理解这一点，简要探索一下像 ZooKeeper 这样的服务是如何被使用的会很有帮助。作为一个应用开发者，你很少需要直接使用 ZooKeeper**，因为**它其实并不适合作为一个通用数据库。更可能的情况是，你最终是通过某个其他项目间接地依赖它**：例如，**HBase、Hadoop YARN、OpenStack Nova 和 Kafka 都在后台依赖 ZooKeeper。这些项目究竟从它那里得到了什么？**

- **ZooKeeper 与 etcd 被设计为持有「可以完全放进内存」的少量数据**（**尽管它们仍然写磁盘以保证持久性**）——**所以你不会想把应用的全部数据都存在这里。那少量数据通过一个容错的全序广播算法被复制到所有节点上。**
- **如前所述，全序广播正是数据库复制所需要的东西**：**如果每条消息代表一次对数据库的写，那么以相同的顺序应用相同的写就能让副本彼此保持一致。**
- **ZooKeeper 以 Google 的 Chubby 锁服务为模型** [14, 98]，**它不单实现了全序广播（从而实现了共识），还实现了一组有趣的、在构建分布式系统时特别有用的其他特性：**

| 特性 | 说明 |
|---|---|
| **Linearizable atomic operations（线性一致的原子操作）** | **使用一个原子的 compare-and-set 操作，你可以实现一把锁**：**如果若干节点并发地试图执行同一个操作，只有其中一个会成功。共识协议保证这个操作是原子的且线性一致的，即使某个节点在任何时刻失效、或网络在任何时刻被中断。一个分布式锁通常被实现为一份 lease（租约），它有一个到期时间，以便在客户端失效时最终被释放**（**见 "Process Pauses" p295**）。 |
| **Total ordering of operations（操作的全序）** | **正如 "The leader and the lock" p301 所讨论，当某个资源被一把锁或租约保护时，你需要一个 **fencing token** 来防止客户端在发生进程暂停的情形下互相冲突。这个 fencing token 是某个「每次获取锁时都单调递增」的数字。ZooKeeper 通过对所有操作做全序、并给每个操作一个单调递增的事务 ID（`zxid`）与版本号（`cversion`）来提供这一点** [15]。 |
| **Failure detection（故障检测）** | **客户端在 ZooKeeper 服务器上维持一个长期存在的会话（session），并且客户端与服务器周期性地交换心跳以检查对方仍然活着。即使连接被临时中断、或某个 ZooKeeper 节点失效，这个会话也仍然保持活动。然而，如果心跳停止的时长超过了会话超时，ZooKeeper 就宣布这个会话已死。由某个会话持有的任何锁都可以被配置为在会话超时时自动释放**（**ZooKeeper 把这些称为 ephemeral nodes（临时节点）**）。 |
| **Change notifications（变更通知）** | **一个客户端不仅可以读由另一个客户端创建的锁与值，还可以 watch（监视）它们的变化。因此，一个客户端可以发现另一个客户端何时加入了集群**（**基于它往 ZooKeeper 写的值**），**或者发现另一个客户端何时失效了**（**因为它的会话超时、它的临时节点消失了**）。**通过订阅通知，一个客户端就不必频繁地轮询来发现变化。** |

> [!tip] 一个精到的总结（p371）
> **在这些特性中，只有「线性一致的原子操作」真正需要共识。然而，正是这些特性的组合，使得像 ZooKeeper 这样的系统对分布式协调如此有用。**

###### Allocating work to nodes（p371）

| 场景 | 说明 |
|---|---|
| **选主 / 主节点** | **ZooKeeper/Chubby 模型工作良好的一个例子是：你有某个进程或服务的若干实例，而其中一个需要被选为 leader 或 primary。如果这个 leader 失效了，其他某个节点应当接管。这对单主数据库当然有用**，**对作业调度器以及类似的有状态系统也有用。** |
| **把分区分配给节点** | **另一个例子出现在你拥有某个被分区的资源**（**数据库、消息流、文件存储、分布式 actor 系统等等**）**并需要决定把哪个分区指派给哪个节点时。随着新节点加入集群，某些分区需要从现有节点迁移到新节点上去，以便重新均衡负载**（**见 "Rebalancing Partitions" p209**）。**随着节点被移除或失效，其他节点需要接管失效节点的那些工作。** |
| **怎么实现** | **这些类型的任务可以通过审慎地使用 [[ZooKeeper]] 里的原子操作、临时节点与通知来达成。如果做得正确，这种做法允许应用在没有人工介入的情况下自动地从故障中恢复。这并不容易**，**尽管已经出现了像 Apache Curator** [17] **这样的库在 ZooKeeper 客户端 API 之上提供更高层的工具——但它仍然比从零开始实现那些必要的共识算法要好得多**，**后者的成功记录很差** [107]。 |

> [!abstract] 「外包」共识的好处（p372）
> **一个应用最初可能只跑在单个节点上，但最终可能增长到数千个节点。试图在这么多节点上执行多数投票会非常低效。相反，ZooKeeper 跑在一个固定数量的节点上（通常是三个或五个），并在这批节点之间执行多数投票，同时支持可能为数巨大的客户端。**
> **于是，ZooKeeper 提供了一种把「协调节点的某些工作」（**共识、操作排序与故障检测**）**外包**给一个外部服务的方式。**
> **通常，由 ZooKeeper 管理的那类数据变化相当缓慢**：它代表的是**诸如「跑在 10.1.1.23 上的那个节点是分区 7 的主节点」这样的信息**，**它可能在几分钟或几小时的时间尺度上才会变化。它并不适用于存储应用的运行时状态，后者可能每秒变化数千次甚至数百万次。如果应用状态需要从一个节点复制到另一个节点，可以使用其他工具**（**例如 Apache BookKeeper** [108]**）。**

###### Service discovery（p372）

- **[[ZooKeeper]]、etcd 与 Consul 也经常被用于服务发现**——即**找出你需要连到哪个 IP 地址才能到达某个特定的服务。在云数据中心环境里，虚拟机不断地来来去去是很常见的**，**因此你常常无法提前知道你的那些服务的 IP 地址。** 相反，**你可以把你的服务配置成：当它们启动时，把它们自己的网络端点注册到一个服务注册表里，这样它们就能被其他服务发现。**
- > [!question] 但服务发现真的需要共识吗？
> **然而，服务发现是否真的需要共识，就不那么清楚了。DNS 是查询某个服务名的 IP 地址的传统方式，它使用多层缓存来实现良好的性能与可用性。来自 DNS 的读绝对不是线性一致的，而且如果一次 DNS 查询的结果有点陈旧，通常也不被认为是个问题** [109]。**更重要的是 DNS 可靠地可用、并对网络中断健壮。**
> **尽管服务发现并不需要共识，选主却需要。因此，如果你的共识系统已经知道谁是主节点，那么把那份信息也用于帮助其他服务发现谁是主节点，就说得通了。**
> **为此，一些共识系统支持只读的缓存副本（read-only caching replicas）。这些副本异步地接收共识算法的全部决定的日志，但并不积极参与投票。因此它们能够为那些不需要线性一致的读请求提供服务。**

###### Membership services（p372）

> [!abstract] 历史脉络与「成事在天」的价值
> **ZooKeeper 及其同类可以被看作「成员服务（membership services）」这一悠久研究历史的一部分**，**这条线可以追溯到 1980 年代，并且对构建高可靠系统（例如用于空中交通管制）一直很重要** [110]。
> **一个成员服务决定哪些节点是当前集群中活跃的、存活的成员。正如我们在整个第 8 章看到的，由于无界的网络延迟，可靠地检测另一个节点是否已经失效是不可能的。然而，如果你把故障检测与共识结合起来，节点们就可以就「哪些节点应当被认为是存活的、哪些不是」达成一致。**
> **仍然可能发生这样的情况：某个节点被共识错误地宣布为死亡，即使它其实是活着的。但即便如此，对一个系统来说，就「哪些节点构成当前的成员集合」达成一致仍然是非常有用的。** 例如，**选出主节点可以只是「在当前成员里选编号最小的那个」这种简单做法，但如果不同节点对「当前成员是谁」持有分歧的意见，这种做法就不会奏效。**

#### 9.5 Summary（p373）

> [!abstract] 第 9 章要点收敛
> **在这一章里我们从若干不同的角度考察了一致性与**共识**这两个话题。**
> 1. **我们深入地考察了线性一致性，一个流行的一致性模型：它的目标是让被复制的数据表现得好像只有一份拷贝，并让所有操作原子地作用在它上面。** 尽管**线性一致性很有吸引力，因为它容易理解——它让一个数据库表现得像单线程程序里的一个变量——但它有着「慢」这个缺点，尤其是在具有很大网络延迟的环境中。**
> 2. **我们也探索了因果性，它给系统中的事件施加一种顺序（基于因果，什么发生在什么之前）。** 与**把全部操作放进一条单一的、全序的时间线**的线性一致性不同，**因果性为我们提供了一个更弱的一致性模型：某些东西可以是并发的，于是版本历史就像一条带分支与合并的时间线。因果一致性没有线性一致性的那种协调开销，而且对网络问题远不那么敏感。**
> 3. **然而，即使我们捕获了因果顺序**（**例如使用 Lamport 时间戳**），**我们看到有些事情是不能用这种方式实现的**：**在 "Timestamp ordering is not sufficient" p347 里我们考虑了「确保用户名唯一、并拒绝同一用户名的并发注册」这个例子。如果某个节点打算接受一次注册，它需要以某种方式知道另一个节点没有在并发地注册同一个名字。这个问题把我们引向了**共识**。**

> [!tip] 六个可相互归约的问题（p373–374，必考清单）
> **我们看到，达成共识意味着以这样一种方式决定某事：所有节点就「被决定了什么」达成一致，并且这个决定是不可撤销的。**
> **稍微挖深一点就会发现，一大堆问题实际上都可以被归约到共识，而且彼此等价**（**在「如果你有其中一个的解，你就可以轻易地把它转化为另一个的解」这个意义上**）。**这些等价的问题包括：**

| 问题 | 需要「决定」的东西 |
|---|---|
| **Linearizable compare-and-set registers** | **这个 register 需要原子地决定是否设置它的值，依据是它当前的值是否等于操作中给出的那个参数。** |
| **Atomic transaction commit** | **一个数据库必须决定是提交还是中止一个分布式事务。** |
| **Total order broadcast** | **这个消息系统必须决定投递消息的顺序。** |
| **Locks and leases** | **当若干客户端竞相去抓一把锁或租约时，这把锁决定哪一个成功获取了它。** |
| **Membership/coordination service** | **给定一个故障检测器（例如超时），这个系统必须决定哪些节点是存活的、哪些应当被认为已死，因为它们的会话超时了。** |
| **Uniqueness constraint** | **当若干事务并发地试图创建带有相同键的冲突记录时，这个约束必须决定哪一个该被允许、哪一个应当因约束违反而失败。** |

> [!abstract] 单节点 vs 主节点失效后的三条路（p374）
> **如果你只有一个节点，或者你愿意把做决定的能力指派给单个节点，以上所有这些直截了当。这正是单主数据库里发生的事**：**所有做决定的权力都被授予了主节点**，这就是为什么**这类数据库能够提供线性一致的操作、唯一性约束、全序的复制日志等等**。
> **然而，如果那个单一的主节点失效了，或者一次网络中断使它变得不可达，这样一个系统就无法取得任何进展了。处理这种情形有三种办法：**
>
> | 办法 | 说明 | 评价 |
> |---|---|---|
> | **1. 等主节点恢复** | **等待主节点恢复，并接受系统在此期间会被阻塞。许多 XA/JTA 事务协调者选择这个选项。** | **这种做法并没有完全解决共识，因为它不满足 termination 性质：如果主节点不恢复，系统可能被永远阻塞。** |
> | **2. 人工 failover** | **让人来选择一个新的主节点、并重新配置系统以使用它。许多关系数据库采取这种办法。它是一种「天意（act of God）式的共识」**——**位于计算机系统之外的人类运维者做出这个决定。** | **failover 的速度受限于人类行动的速度**，而**后者一般比计算机慢。** |
> | **3. 用算法自动选主** | **使用一个算法自动地选择一个新的主节点。这种做法需要一个共识算法**，而且**明智的做法是使用一个「被证明可以正确处理不利网络条件」的成熟算法** [107]。 | 推荐 |

> [!warning] 「把罐子踢到路上」的论断（p374）
> **尽管一个单主数据库可以不在每次写上执行共识算法就能提供线性一致性，它仍然需要共识来维持它的领导地位、并完成领导权的变更。因此，在某种意义上，拥有一个主节点只是「把罐子往下踢了一脚」：共识仍然是被需要的，只是被需要的位置不同、频率更低。**
> **好消息是用于共识的容错算法与系统是存在的**，我们**在本章简要讨论了它们。**
> **像 [[ZooKeeper]] 这样的工具在提供「被外包的」共识、故障检测与成员服务供应用使用时，扮演着重要角色。它并不易用，但比试图开发你自己的、能抵挡第 8 章讨论过的全部问题的算法要好得多。**
> **如果你发现自己想做上面那些可归约到共识的事情之一，而且你希望它是容错的，那么明智的做法是使用像 ZooKeeper 这样的 something。**

> [!tip] 别忘了反面（p375）
> **然而，并非每个系统都必然需要共识**：例如，**无主与多主复制系统通常不使用全局共识。这些系统中发生的那些冲突**（**见 "Handling Write Conflicts" p171**）**正是缺乏跨不同主节点的共识的后果，但也许那没关系**：**也许我们只需要学会在没有线性一致性的情况下应对，并学会更好地与那些带有分支与合并版本历史的数据打交道。**
> **本章引用了大量关于分布式系统理论的研究。尽管理论论文与证明并不总是容易理解，而且有时做出不切实际的假设，它们对这个领域的实践工作起到指导作用是极其宝贵的**：**它们帮助我们推理什么能做什么不能做，并帮助我们发现分布式系统经常出错的那些反直觉的方式。如果你有时间，这些参考文献非常值得探索。**

> [!abstract] Part II 收尾
> **这把我们带到了本书第 II 部分的结尾**，在这一部分里我们覆盖了**复制（第 5 章）、**分区**（第 6 章）、[[事务]]（第 7 章）、分布式系统故障模型（第 8 章），最后是一致性与共识（第 9 章）。**
> **既然我们已经打好了坚实的理论基础，在第 III 部分我们会再次转向更实际的系统**，并讨论**如何从异构的构建块出发构建强大的应用。**

> [!question] 第 9.4–9.5 节自测
> 1. 为什么说「许多坏掉的系统是在『共识很容易』的错误信念下被构建出来的」？为什么这一节放在章末（需要哪些前置知识）？
> 2. 选主与原子提交分别对应什么样的共识实例？原子提交与共识在形式化上的差别（是否必须所有人投票赞成 vs 可决定任一提议值）。
> 3. FLP 说的是什么？为什么它不阻止实践中达成共识（超时 / 随机数）？
> 4. 单机上「提交点」是什么（先写数据再写 commit record）？跨节点时为什么不成立（三条失败情形）？提交为何不可撤销？
> 5. 别混淆 **两阶段提交** 与 **2PL**；2PC 的协调者通常以什么形式存在（Narayana/JOTM/BTM/MSDTC）？
> 6. 2PC 两阶段的流程;两个「不归点」分别是什么？婚礼比喻里「晕倒之后再查询」对应协议里的什么？
> 7. prepare 阶段参与者必须做成什么（写盘 + 检查冲突）；为什么回复 "yes" 之后它失去了单方面中止的权利？
> 8. 图 9-10：为什么协调者崩溃后数据库 1 连超时都不能用（单边中止 vs 单边提交都不安全）？为什么必须把决定先写磁盘？
> 9. 3PC 为什么在真实系统中无法保证原子性？非阻塞原子提交需要什么（完美故障检测器）？
> 10. 数据库内部分布式事务 vs 异构分布式事务的区别与各自的例子；MySQL 分布式事务「慢 10 倍」的主因（fsync + 网络往返）。
> 11. exactly-once 消息处理是怎么靠「同一事务里原子提交消息确认与数据库写」实现的？邮件服务器的反例说明什么？
> 12. XA 是什么（1991、是 C API 而非网络协议）、JTA/JDBC/JMS 的关系；协调者随应用进程崩溃会造成什么（无状态假设被破坏、协调者日志随之消失）。
> 13. 为什么 in-doubt 事务必须一直持有锁？协调者日志彻底丢失会怎样？heuristic decisions 为什么是「大概会破坏原子性」？
> 14. 分布式事务的四条限制（单点故障、破坏无状态、最低公分母-不能检测跨系统死锁/不能与 SSI 协作、放大故障）。
> 15. 共识的四个性质分别是什么、各属 safety 还是 liveness？validity 存在的意义是什么？
> 16. 为什么「独裁者」方案不满足 termination？为什么任何共识算法都需要多数正确节点？「个别节点 + 少于 1/3 拜占庭」的可行条件？
> 17. 全序广播为什么等价于重复若干轮共识（四条性质分别对应什么保证）？VSR / Raft / Zab 直接实现全序广播；Paxos 的等价优化叫什么？
> 18. 为什么「手工配置主节点」的系统不满足 termination？「选主需要共识、共识像单主」这个循环怎么破（epoch 号 + 两轮 quorum 重叠）？
> 19. epoch 号在 Paxos / VSR / Raft 里分别叫什么？为什么冲突时高 epoch 胜出？为什么参与者的 quorum 必须与选主的 quorum 重叠？
> 20. 2PC 投票与 Raft 投票的三个关键差别。
> 21. 共识的五条代价/限制（同步复制、严格多数 3/5、成员集合固定、依赖超时导致频繁选主、Raft 的单链路抖动边角情形）。
> 22. ZooKeeper 的四个特性（线性一致原子操作与租约、全序与 zxid/cversion、会话心跳与临时节点、watch 通知）；其中只有哪一个真正需要共识？
> 23. 有哪些实际应用依赖 ZooKeeper（HBase / YARN / Nova / Kafka）？分配分区与选主这两个场景；为什么它只适合缓慢变化的数据？
> 24. 服务发现真的需要共识吗（DNS 的反例）？只读缓存副本解决什么？成员服务即使「可能误判死亡」为什么仍有用？
> 25. 六个可归约到共识的问题清单;主节点不可用后的三种办法各自的评价；为什么说单主数据库只是把 consensus 「踢到路上」？

### 第 10 章 Batch Processing（p389）

> [!abstract] 本章主线
> 引语（Donald Knuth）：
> > 「如果一个系统被单个人影响得太深，它就不可能成功。一旦初始设计完成、并相当健壮，真正的考验才开始：让持有许多不同观点的人们去做他们自己的实验。」
>
> **在本书的前两部分我们大量讨论了请求与查询、以及相应的响应或结果。这种数据处理风格被许多现代数据系统所假定**：**你请求某个东西，或发送一条指令，过一段时间之后系统（有希望地）给你一个答案。数据库、缓存、搜索索引、web 服务器以及许多其他系统都是这样工作的。**
> **在这样的在线系统里，无论是一个请求页面的 web 浏览器、还是一个调用远端 API 的服务，我们通常假定这个请求是由一个人触发的，并且这个人在等这个响应。他们不应该等太久**，所以我们**非常关注这些系统的响应时间**（**见 "Describing Performance" p13**）。
> **Web 以及越来越多的基于 HTTP/REST 的 API，让这种请求/响应式的交互变得如此普遍，以至于我们很容易把它当作理所当然。但我们应该记住：这不是构建系统的唯一方式，其他做法也有它们的长处。**

> [!tip] 三类系统（p389–390，必考）
> | 类型 | 定义 | 主要性能指标 |
> |---|---|---|
> | **Services（online systems，在线系统）** | **一个服务等待来自客户端的请求或指令到达。当收到一个时，这个服务试图尽可能快地处理它、并发回一个响应。** | **响应时间通常是衡量一个服务性能的首要指标**，而且**可用性往往非常重要**（**如果客户端连不上这个服务，用户大概会看到一条错误信息**）。 |
> | **Batch processing systems（offline systems，离线系统）** | **一个批处理系统接收大量输入数据，跑一个作业来处理它，并产出一些输出数据。作业常常要跑一会儿**（**从几分钟到几天**），所以**通常没有用户在等这个作业跑完。** 相反，**批作业常常被调度为周期性地运行**（**例如一天一次**）。 | **一个批作业的主要性能指标通常是吞吐量**（**处理完某个大小的输入数据集所花的时间**）。**本章讨论批处理。** |
> | **Stream processing systems（near-real-time systems，近实时系统）** | **流处理介于在线与离线/批处理之间**（**因此它有时被称为 near-real-time 或 nearline processing**）。**像一个批处理系统那样，一个流处理器消费输入并产生输出**（**而不是响应请求**）。**然而，一个流作业在事件发生后不久就对它们进行操作**，而**一个批作业则对一组固定的输入数据进行操作。这个差别使得流处理系统能比等价的批处理系统有更低的延迟。** | 延迟。**由于流处理建立在批处理之上，我们在第 11 章讨论它。** |

> [!abstract] 为什么先讲 MapReduce
> **正如我们将在本章看到的，批处理在我们构建可靠、可扩展、可维护应用的征途上是一个重要的构建块。** 例如，**MapReduce，一个于 2004 年发表的批处理算法** [1]，**被（也许过于热情地）称为「让 Google 如此大规模可扩展的那个算法」** [2]。**它随后在各种开源数据系统中被实现，包括 Hadoop、CouchDB 和 MongoDB。**
> **与多年前为数据仓库开发的那些并行处理系统相比，MapReduce 是一个相当底层的编程模型** [3, 4]，**但就「在普通商用硬件上所能达成的处理规模」而言，它是向前迈出的一大步。尽管 MapReduce 的重要性如今正在下降** [5]，**它仍然值得理解**，因为**它清晰地说明了批处理为什么有用、以及是怎样有用的。**

> [!note] 批处理其实非常古老（p390）
> **事实上，批处理是一种非常古老的计算形式。早在可编程数字计算机被发明之前，穿孔卡片制表机**——**例如用于 1890 年美国人口普查的 Hollerith 机器** [6]**——就实现了一种半机械化的批处理形式，用以从大量输入中计算聚合统计量。**
> **而 MapReduce 与 1940 年代和 1950 年代被广泛用于商业数据处理的、机电式的 IBM 卡片排序机有着不可思议的相似之处** [7]。**一如既往，历史有自我重复的倾向。**
> **在本章中我们会考察 MapReduce 与若干其他批处理算法与框架，并探索它们在现代数据系统中如何被使用。但首先，为了起步，我们先看用标准 Unix 工具做数据处理。** 即使你已经熟悉它们，**关于 Unix 哲学的提醒也是值得的**，因为**来自 Unix 的思想与教训可以迁移到大规模、异构的分布式数据系统中。**

#### 10.1 Batch Processing with Unix Tools（p391）

##### 10.1.1 Simple Log Analysis（p391）

**从一个简单的例子开始。假设你有一个 web 服务器，它每服务一个请求就往一个日志文件里追加一行。例如，使用 nginx 的默认访问日志格式，一行日志可能长这样：**

```
216.58.210.78 - - [27/Feb/2015:17:55:11 +0000] "GET /css/typography.css HTTP/1.1"
200 3377 "http://martin.kleppmann.com/" "Mozilla/5.0 (Macintosh; Intel Mac OS X
10_9_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/40.0.2214.115
Safari/537.36"
```

**（这实际上是一行；这里只是为了可读性才断成多行。）**

- **那一行里有很多信息。为了解释它，你需要查看这个日志格式的定义，它如下：**
  ```
  $remote_addr - $remote_user [$time_local] "$request"
  $status $body_bytes_sent "$http_referer" "$http_user_agent"
  ```
- **于是这一行日志表明：在 2015 年 2 月 27 日 17:55:11 UTC，服务器收到了一个来自客户端 IP 地址 `216.58.210.78` 的、对文件 `/css/typography.css` 的请求。用户没有被认证，所以 `$remote_user` 被设为一个连字符（-）。响应状态是 200（即请求成功），响应大小为 3,377 字节。浏览器是 Chrome 40，它加载这个文件是因为在 `http://martin.kleppmann.com/` 这个页面里引用了它。**

> [!tip] 用 Unix 工具找出「最热门的 5 个页面」
> **各种工具可以拿这些日志文件、并生成关于你网站流量的漂亮报告，但作为练习，让我们用基础的 Unix 工具自己造一个：**
> ```bash
> cat /var/log/nginx/access.log |   # Read the log file
>   awk '{print $7}' |              # 取第 7 个字段（请求的 URL）
>   sort             |              # 按字母序排序，使相同 URL 相邻
>   uniq -c          |              # 相邻去重并计数
>   sort -r -n       |              # 按数字逆序排序（最大的在前）
>   head -n 5                       # 只取前 5 行
> ```
> **每一步的含义：**
> 1. **把每一行按空白切分成字段，并只输出每行的第七个这样的字段**，在我们的例子里就是那个被请求的 URL（`/css/typography.css`）。
> 2. **按字母序对这个被请求 URL 的列表排序。如果某个 URL 被请求了 $n$ 次，那么排序之后这个文件里就会有同一个 URL 连续重复 $n$ 次。**
> 3. **`uniq` 命令通过检查相邻两行是否相同来过滤掉输入中的重复行。它的 `-c` 选项让它同时输出一个计数器：对每个不同的 URL，它报告那个 URL 在输入中出现了多少次。**
> 4. **第二个 `sort` 按每行开头的那个数字（`-n`）排序**，也就是**该 URL 被请求的次数**，然后**以逆序（`-r`）返回结果**，即最大的数字在最前。
> 5. **最后 `head` 只输出输入的前 5 行（`-n 5`），并丢弃其余部分。**

**这一串命令的输出大致长这样：**

```
   4189 /favicon.ico
   3631 /2013/05/24/improving-security-of-ssh-private-keys.html
   2124 /2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html
   1369 /
    915 /css/typography.css
```

> [!abstract] 为什么这值得学习（p392）
> **尽管如果你不熟悉 Unix 工具，上面这行命令看起来可能有点晦涩，但它极其强大。它能在几秒钟的时间里处理几个 GB 的日志文件，而且你可以轻易地修改这个分析以适应你的需求。**
> 例如：**如果你想从报告里省略 CSS 文件，把 awk 的参数改成 `'$7 !~ /\.css$/ {print $7}'`；如果你想统计访问最多的客户端 IP 而不是页面，把 awk 的参数改成 `'{print $1}'`；如此等等。**
> **本书没有空间详细探索 Unix 工具，但它们非常值得学习。令人惊讶地多的数据分析可以用 `awk`、`sed`、`grep`、`sort`、`uniq` 与 `xargs` 的某种组合在几分钟内完成，而且它们的性能出人意料地好** [8]。

###### Chain of commands versus custom program（p392）

**除了这串 Unix 命令，你也可以写一个简单的程序做同样的事。例如在 Ruby 里，它可能长这样：**

```ruby
counts = Hash.new(0)          # 为每个 URL 保存计数器的哈希表，默认为 0
File.open('/var/log/nginx/access.log') do |file|
  file.each do |line|
    url = line.split[6]       # 第 7 个空白分隔的字段（Ruby 数组下标从 0 开始）
    counts[url] += 1
  end
end
top5 = counts.map{|url, count| [count, url] }.sort.reverse[0...5]
top5.each{|count, url| puts "#{count} #{url}" }
```

> [!warning] 两种做法的真正差别：排序 vs 内存聚合（p393）
> **Ruby 脚本在内存里保存了一个 URL 的哈希表**，其中**每个 URL 被映射到它被看到的次数。而 Unix 管道那个例子没有这样一个哈希表**，它**依赖的是对一个「同一 URL 的多次出现只是重复出现」的 URL 列表做排序。**
> **哪种做法更好？取决于你有多少个不同的 URL。**
> - **对于大多数中小型网站，你大概可以把所有不同的 URL、以及每个 URL 的一个计数器放进（比如说）1 GB 内存里。在这个例子中，这个作业的工作集（这个作业需要随机访问的内存量）只取决于不同 URL 的数量**：**即使某个 URL 有一百万条日志条目，哈希表中所需的空间仍然只是一个 URL 加上那个计数器的大小。**
> - **如果这个工作集足够小，内存中的哈希表工作得很好——即使在一台笔记本上。**
> - **另一方面，如果这个作业的工作集大于可用内存，排序这种做法的优势在于它能高效地利用磁盘。** 这**与我们第 3 章 "SSTables and LSM-Trees" p76 讨论过的原理相同**：**数据块可以在内存中被排序、并作为 segment 文件写到磁盘上，然后多个已排序的 segment 可以被合并成一个更大的有序文件。归并排序具有在磁盘上表现良好的顺序访问模式。**（**记住，为顺序 I/O 优化是第 3 章里反复出现的主题。同样的模式在这里又出现了。**）
> **GNU Coreutils（Linux）里的 `sort` 工具通过溢出到磁盘来自动处理大于内存的数据集，并自动跨多个 CPU 核并行化排序** [9]。**这意味着我们前面看到的那一串简单的 Unix 命令可以轻易地扩展到大数据集，而不会耗尽内存。瓶颈很可能是输入文件能被从磁盘读出来的速率。**

##### 10.1.2 The Unix Philosophy（p394）

> [!abstract] 为什么我们能这么容易地分析日志（p394）
> **我们能够用一个像前面例子那样的命令链相当容易地分析一个日志文件，这并非偶然**：这**事实上是 Unix 的关键设计思想之一**，而且**它今天依然惊人地贴切。让我们更深入地看它一下，以便我们能从 Unix 那里借一些想法** [10]。
> **Unix 管道的发明者 Doug McIlroy 在 1964 年第一次这样描述它们** [11]：
> > **「我们应该有一些办法把程序像[一根]花园水管那样接起来——当需要以另一种方式处理数据时，就再拧上一段。这也是 I/O 的方式。」**
> **这个管道类比留存了下来，而「用管道把程序接起来」这个想法成为了现在被称为 Unix 哲学的一部分**——那**是一套在 Unix 的开发者与用户中流行起来的设计原则。这套哲学在 1978 年被描述如下** [12, 13]：
> 1. **让每个程序只做好一件事。要做一件新的工作，就重新造一个，而不是通过给旧程序增加新「特性」来把它搞复杂。**
> 2. **期待每个程序的输出会成为另一个（尚未知道的）程序的输入。不要用无关的信息把输出弄乱。严格避免列式或二进制的输入格式。不要坚持交互式输入。**
> 3. **设计与构建软件（甚至操作系统）时要尽早试用，最好在几周之内。不要犹豫扔掉笨拙的部分、并重建它们。**
> 4. **宁可用工具、而不是用不熟练的人手来减轻一项编程任务，即使你不得不绕道去造那些工具，并且预期在用完它们之后会扔掉其中一些。**
>
> **这种做法——自动化、快速原型、增量迭代、对实验友好、以及把大项目拆成可管理的小块——听起来与今天的 Agile 与 DevOps 运动惊人地相似。四十年过去，变化之小令人惊讶。**

###### A uniform interface（p395）

> [!abstract] 统一接口就是「文件」
> **`sort` 工具是一个「只做好一件事」的程序的绝佳例子。它可以说是比大多数编程语言标准库里的排序实现更好的一个排序实现**（**后者既不溢出到磁盘、也不使用多线程，即使那样做会有好处**）。**然而 `sort` 在孤立状态下几乎没用。它只有在与其他 Unix 工具（例如 `uniq`）组合时才变得强大。**
> **一个像 bash 这样的 Unix shell 让我们可以轻易地把这些小程序组合成出人意料地强大的数据处理作业。即使这些程序中有许多是由不同的人群编写的，它们也能以灵活的方式被拼在一起。Unix 到底做了什么来成就这种可组合性？**
> - **如果你期待一个程序的输出成为另一个程序的输入，那就意味着那些程序必须使用相同的数据格式**——换句话说，**一个兼容的接口。如果你想能够把任何程序的输出接到任何程序的输入上，那就意味着所有程序都必须使用相同的输入/输出接口。**
> - **在 Unix 里，那个接口是文件**（**或者更准确地说，是一个文件描述符**）。**一个文件就是一个有序的字节序列。由于这是一个如此简单的接口，许多不同的东西都可以用同一个接口来表示**：**文件系统上的一个真实文件、到另一个进程的一个通信通道（Unix socket、stdin、stdout）、一个设备驱动**（**比如 `/dev/audio` 或 `/dev/lp0**）、**一个表示 TCP 连接的 socket，等等。把这一点当作理所当然很容易，但实际上相当了不起：这些非常不同的东西可以共享一个统一的接口，于是它们可以被轻易地插在一起。**^ii^
> ^ii^ **统一接口的另一个例子是 URL 与 HTTP，即 web 的基础。一个 URL 标识一个网站上的某个特定的东西（资源），而你可以从任何其他网站链接到任何 URL。于是，一个拥有 web 浏览器的用户就可以通过跟随链接在不同网站之间无缝跳转，即使那些服务器可能由完全不相关的组织运营。这个原则今天看起来显而易见，但它是让 web 取得今日成功的一个关键洞见。此前的系统并不那么统一**：例如在电子公告板（BBS）时代，每个系统都有自己的电话号码与波特率配置。从一个 BBS 指向另一个 BBS 的引用必须以「一个电话号码 + 调制解调器设置」的形式存在；用户必须先挂断、拨另一个 BBS，然后手工去找他们想要的信息。当时不可能直接链到另一个 BBS 内部的某块内容。
> - **按照约定，许多（但不是全部）Unix 程序把这个字节序列当作 ASCII 文本。我们的日志分析例子就利用了这一点**：**`awk`、`sort`、`uniq` 和 `head` 都把它们的输入文件当作一个由 `\n`（换行，ASCII `0x0A`）字符分隔的记录列表。** **选择 `\n` 是任意的**——**可以说 ASCII 的记录分隔符 `0x1E` 本会是个更好的选择**，因为**它就是为这个目的而设计的** [14]——**但无论如何，所有这些程序都标准化地使用同一个记录分隔符，这个事实使它们能够互操作。**
> - **对每条记录（即一行输入）的解析则更加含糊。Unix 工具通常按空白或制表符把一行切分成字段，但 CSV（逗号分隔）、竖线分隔以及其他编码也在使用。即使是像 `xargs` 这样相当简单的工具也有半打命令行选项用于指定它的输入应当如何被解析。**
> - **ASCII 文本这个统一接口大体上管用，但它并不算漂亮**：我们的日志分析例子用 `{print $7}` 来提取 URL，可读性并不好。**在一个理想的世界里，这也许本可以是 `{print $request_url}` 之类的东西。我们稍后会回到这个想法。**
> - **尽管它并不完美，但即使几十年之后，Unix 的统一接口仍然是了不起的东西。没有多少软件能像 Unix 工具那样互操作与组合得这么好**：**你无法轻易地把你的电子邮件账户内容与你的在线购物历史通过一个定制的分析工具灌进一个电子表格，然后把结果发到一个社交网络或一个 wiki 上。今天，能像 Unix 工具那样顺畅协作的程序是例外，而非常态。** 甚至**具有相同数据模型的数据库也常常没让「把数据从一个取出来、再放进另一个」变得容易。这种集成的缺失导致了数据的巴尔干化（Balkanization）。**

###### Separation of logic and wiring（p396）

> [!abstract] stdin / stdout 与管道的意义
> **Unix 工具的另一个标志性特征是它们对标准输入（stdin）与标准输出（stdout）的使用。如果你运行一个程序而没有指定别的什么，stdin 来自键盘、stdout 去往屏幕。然而，你也可以从文件取输入、以及/或者把输出重定向到文件。管道让你把一个进程的 stdout 接到另一个进程的 stdin**（**带一个小的内存缓冲，并且不需要把整个中间数据流写到磁盘**）。
> **一个程序在需要时仍然可以直接读写文件，但 Unix 的做法在一个程序不去操心特定的文件路径、而只是使用 stdin 与 stdout 时工作得最好。这使得 shell 用户可以按他们想要的任何方式去接输入输出**；**这个程序不知道也不关心输入来自哪里、输出去往哪里。**（**可以说这是一种松耦合、后期绑定（late binding）** [15] **或控制反转（inversion of control）** [16] **的形式。**）
> **把输入/输出的接线（wiring）与程序逻辑分离，使得把小工具组合成更大的系统变得更容易。你甚至可以写你自己的程序，并把它与操作系统提供的那些工具组合起来。你的程序只需要从 stdin 读输入、把输出写到 stdout，它就能参与数据处理流水线。**
> 例如，**在日志分析的例子里，你可以写一个把 user-agent 字符串翻译成更有意义的浏览器标识符的工具，或者一个把 IP 地址翻译成国家代码的工具，然后简单地把它插进管道里。`sort` 程序并不关心它是在与操作系统的另一部分通信、还是在与一个由你编写的程序通信。**

> [!warning] stdin/stdout 的局限（p397）
> **然而，你能用 stdin 和 stdout 做的事是有限度的。需要多个输入或输出的程序是可能的，但很棘手。你无法把一个程序的输出导进一个网络连接** [17, 18]。^iii^
> ^iii^ **除非使用一个单独的工具，例如 `netcat` 或 `curl`。Unix 起步时试图把一切都表示为文件，但 BSD sockets API 偏离了那个约定** [17]。**研究型操作系统 Plan 9 与 Inferno 在文件的使用上更为一致：它们把一个 TCP 连接表示为 `/net/tcp` 里的一个文件** [18]。
> **如果一个程序直接打开文件来读写、或者把另一个程序作为子进程启动、或者打开一个网络连接，那么那个 I/O 就是由程序自己接的线。它仍然可以是可配置的**（**例如通过命令行选项**），**但在 shell 里接输入输出的那种灵活性就降低了。**

###### Transparency and experimentation（p397）

> [!tip] 为什么 Unix 工具对实验如此友好
> **Unix 工具之所以如此成功，部分原因在于它们让「看清正在发生什么」变得相当容易：**
> - **Unix 命令的输入文件通常被当作不可变的。这意味着你可以想跑多少次命令就跑多少次，尝试各种命令行选项，而不会损坏输入文件。**
> - **你可以在任何一点结束这条管道，把输出导进 `less` 看看它是否具有预期的形式。这种可检查的能力对调试极有帮助。**
> - **你可以把一个流水线阶段的输出写到一个文件里，并把这个文件用作下一阶段的输入。这让你可以在不必重跑整条流水线的情况下重启后面的那个阶段。**
> **因此，尽管与关系数据库的查询优化器相比，Unix 工具是相当粗钝、简单的工具，它们仍然惊人地有用，尤其是对实验而言。**
> **然而，Unix 工具最大的局限是它们只能跑在一台机器上——而这正是 Hadoop 这类工具的用武之地。**

#### 10.2 MapReduce and Distributed Filesystems（p397）

> [!abstract] MapReduce ≈ 分布在可能数千台机器上的 Unix 工具
> **MapReduce 有点像 Unix 工具，只不过被分布在可能数千台机器上。像 Unix 工具一样，它是一个相当粗钝、靠蛮力、但出人意料地有效的工具。**
> **一个 MapReduce 作业可比作一个 Unix 进程：它接收一个或多个输入、并产生一个或多个输出。**
> **正如大多数 Unix 工具那样，运行一个 MapReduce 作业通常不会修改输入，并且除了产生输出之外没有任何副作用。输出文件被一次性地、以顺序的方式写入**（**一旦文件的某个部分被写过，就不会再去修改它**）。

> [!note] 分布式文件系统（p398）
> **Unix 工具使用 stdin 与 stdout 作为输入与输出，而 MapReduce 作业在一个分布式文件系统上读写文件。在 Hadoop 的 MapReduce 实现里，那个文件系统被称为 HDFS（Hadoop Distributed File System），它是对 Google File System（GFS）的一个开源重新实现** [19]。
> **除 HDFS 之外还存在各种其他分布式文件系统，例如 GlusterFS 与 Quantcast File System（QFS）** [20]。**像 Amazon S3、Azure Blob Storage 与 OpenStack Swift 这样的对象存储服务在许多方面与之相似** [21]。^iv^ **本章我们主要用 HDFS 作为贯穿的例子，但这些原理适用于任何分布式文件系统。**
> ^iv^ **一个差别在于：有了 HDFS，计算任务可以被调度到「存储着某个文件的副本」的那台机器上运行，而对象存储通常把存储与计算分开。如果网络带宽是瓶颈，从本地磁盘读会有性能优势。然而要注意，如果使用了纠删码（erasure coding），这个局部性优势就丧失了**，因为**必须把来自若干台机器的数据组合起来才能重建原文件** [20]。

| 架构 | 特征 |
|---|---|
| **HDFS 的 shared-nothing 原则** | **与 NAS（网络附加存储）和 SAN（存储区域网络）架构的 shared-disk（共享磁盘）做法形成对照。共享磁盘存储由一个集中式的存储设备实现，常常使用定制硬件与诸如 Fibre Channel 这样的特殊网络基础设施。而 shared-nothing 做法不需要特殊硬件，只需要由常规数据中心网络连接的计算机。** |
| **组成** | **HDFS 由在每台机器上运行的一个守护进程组成，它暴露一个网络服务，允许其他节点访问存储在该机器上的文件**（**假定数据中心里每一台通用机器都挂了一些磁盘**）。**一个被称为 NameNode 的中央服务器跟踪哪些文件块存储在哪台机器上。于是 HDFS 在概念上创建了一个大文件系统，它可以使用所有运行着那个守护进程的机器上的磁盘空间。** |
| **容错** | **为了容忍机器与磁盘故障，文件块在多台机器上被复制。复制可以像第 5 章那样，就是在多台机器上放同一份数据的若干副本**，**也可以是一种诸如 Reed–Solomon 码这样的纠删码方案**，后者**允许以比完全复制更低的存储开销来恢复丢失的数据** [20, 22]。**这些技术与 RAID 类似**（**RAID 在同一台机器上挂的若干磁盘之间提供冗余**）；**差别在于，在一个分布式文件系统里，文件访问与复制是通过常规数据中心网络完成的，不需要特殊硬件。** |
| **规模** | **HDFS 的扩展性很好：在写作本书时，最大的 HDFS 部署跑在数万台机器上，合并存储容量达数百 PB** [23]。**这么大的规模之所以变得可行，是因为使用商用硬件与开源软件在 HDFS 上存储与访问数据的成本，远低于同等容量在专用存储设备上的成本** [24]。 |

##### 10.2.1 MapReduce Job Execution（p399）

> [!abstract] 数据处理的四步模式（p399）
> **MapReduce 是一个编程框架，用它你可以写代码来处理一个分布式文件系统（如 HDFS）中的大数据集。理解它最容易的方式是回顾 "Simple Log Analysis" p391 里的那个 web 服务器日志分析例子。MapReduce 中的数据处理模式与这个例子非常相似：**
> 1. **读入一组输入文件，并把它拆成记录。在 web 服务器日志的例子里，每条记录就是日志中的一行**（**即 `\n` 是记录分隔符**）。
> 2. **调用 mapper 函数，从每条输入记录中提取出一个键与一个值。在前面的例子里，mapper 函数是 `awk '{print $7}'`**：**它提取出 URL（`$7`）作为键，而把值留空。**
> 3. **按键排序所有的键值对。在日志的例子里，这是由第一个 `sort` 命令完成的。**
> 4. **调用 reducer 函数，遍历那些已排序的键值对。如果同一个键出现了多次，排序已经让它们在列表中相邻，于是很容易合并那些值，而不需要在内存里保存大量状态。** 在前面的例子里，**reducer 是由 `uniq -c` 这个命令实现的**，它**统计具有相同键的相邻记录的个数。**
> **这四个步骤可以由一个 MapReduce 作业完成。第 2 步（map）与第 4 步（reduce）是你编写自定义数据处理代码的地方。第 1 步（把文件拆成记录）由输入格式解析器处理。第 3 步，即排序步骤，在 MapReduce 中是隐式的——你不必写它**，因为**mapper 的输出在被交给 reducer 之前总是被排序。**

**要创建一个 MapReduce 作业，你需要实现两个回调函数，即 mapper 与 reducer，它们的行为如下**（**另见第 2 章 "MapReduce Querying" p46**）：

| 回调 | 语义 |
|---|---|
| **Mapper** | **mapper 对每条输入记录被调用一次，它的工作是从输入记录中提取键与值。对每个输入，它可以生成任意数量的键值对（包括零个）。它不保留从一条输入记录到下一条之间的任何状态**，因此**每条记录被独立地处理。** |
| **Reducer** | **MapReduce 框架取出由 mappers 产生的那些键值对，收集所有属于同一个键的值，然后用一个遍历那个值集合的迭代器来调用 reducer。reducer 可以产生输出记录**（**例如同一个 URL 的出现次数**）。 |

> [!note] 需要第二级排序怎么办？（p399）
> **在 web 服务器日志的例子里，我们在第 5 步有第二个 `sort` 命令，它按请求次数给 URL 排名。在 MapReduce 中，如果你需要第二个排序阶段，你可以通过写第二个 MapReduce 作业、并把第一个作业的输出作为第二个作业的输入来实现。**
> **这样看来，mapper 的角色是「通过把数据放进一种适合被排序的形式」来准备数据，而 reducer 的角色是处理那些已经被排好序的数据。**

###### Distributed execution of MapReduce（p400）

> [!abstract] 与 Unix 命令管道的主要差别
> **与 Unix 命令管道的主要差别在于：MapReduce 可以把一次计算并行化到许多机器上，而你不必写代码去显式地处理并行性。mapper 与 reducer 一次只操作一条记录**；**它们不需要知道自己的输入来自哪里、输出去往哪里**，因此**框架可以处理「在机器之间搬数据」的复杂性。**
> **把标准 Unix 工具用作一个分布式计算中的 mappers 与 reducers 是可能的** [25]，**但更常见的是它们被实现为一门常规编程语言中的函数。在 Hadoop MapReduce 中，mapper 与 reducer 各自是一个实现了特定接口的 Java 类。在 MongoDB 与 CouchDB 中，mappers 与 reducers 是 JavaScript 函数**（**见 "MapReduce Querying" p46**）。

> [!info] 建议复习原书图表：第 400 页 - 图 10-1
> **一个带三个 mapper 与三个 reducer 的 MapReduce 作业：输入目录里的每个文件块是一个可被单独 map 任务处理的**分区**；mapper 输出按 reducer 分区并排序后落本地盘；reducer 拉取各 mapper 上属于自己的分区并归并。**

| 机制 | 说明 |
|---|---|
| **输入分区** | **它的并行化基于**分区**（见第 6 章）：一个作业的输入通常是 HDFS 里的一个目录**，**输入目录里的每个文件或文件块被认为是一个可以被单独 map 任务处理的分区**（**图 10-1 中标记为 m 1、m 2、m 3**）。**每个输入文件通常有数百兆字节大小。** |
| **把计算放到数据附近** | **MapReduce 调度器（图中未画出）试图把每个 mapper 跑在某台「存有该输入文件一个副本」的机器上**，前提是**那台机器有足够的空闲 RAM 与 CPU 资源来跑这个 map 任务** [26]。**这个原则被称为把计算放在数据附近（putting the computation near the data）** [27]：它**省去了通过网络拷贝输入文件，减少了网络负载并提高了局部性。** |
| **代码分发** | **在大多数情况下，应该在 map 任务里运行的应用代码还不在被指派运行它的那台机器上**，因此 **MapReduce 框架首先把代码**（**例如一个 Java 程序的 JAR 文件**）**拷贝到相应的机器上。** 然后**它启动这个 map 任务并开始读输入文件，一次把一条记录传给 mapper 回调。mapper 的输出由键值对组成。** |
| **reduce 侧的分区** | **计算的 reduce 一侧也是被分区的。map 任务的数量由输入文件块的数量决定，而 reduce 任务的数量由作业作者配置**（**它可以与 map 任务的数量不同**）。**为了确保所有具有相同键的键值对最终到达同一个 reducer，框架使用键的一个哈希来决定哪个 reduce 任务应当接收某个特定的键值对**（**见 "Partitioning by Hash of Key" p203**）。 |
| **排序与 shuffle** | **这些键值对必须被排序，但这个数据集很可能太大，无法在单机上用常规的排序算法排序。于是排序被分阶段进行。首先，每个 map 任务基于键的哈希把它自己的输出按 reducer 分区。这些分区中的每一个都被写成一个「位于该 mapper 本地磁盘上的、已排序的文件」**，**使用的是与我们在 "SSTables and LSM-Trees" p76 中讨论过的技术。** |
| **shuffle 的定义** | **每当一个 mapper 读完它的输入文件、并写完它的已排序输出文件，MapReduce 调度器就通知 reducers：它们可以开始从那个 mapper 拉取输出文件了。reducers 连到每一个 mapper，并为自己的分区下载那些已排序键值对的文件。「按 reducer 分区、排序、并把数据分区从 mappers 拷贝到 reducers」这个过程被称为 shuffle** [26]（**一个令人困惑的术语**——**与洗牌不同，MapReduce 里没有任何随机性**）。 |
| **归并** | **reduce 任务从 mappers 那里取来那些文件并把它们合并在一起，保持排序顺序。于是，如果不同的 mappers 产出了具有相同键的记录，它们在被合并后的 reducer 输入中会是相邻的。** |
| **reducer 的调用方式** | **reducer 被以一个键、以及一个「增量扫描所有具有该键的记录」的迭代器来调用**（**这些记录在某些情况下可能并不全部装得进内存**）。**reducer 可以使用任意逻辑来处理这些记录，并可以生成任意数量的输出记录。这些输出记录被写到分布式文件系统上的一个文件里**（**通常是：一份在运行该 reducer 的机器的本地磁盘上，另有副本在其他机器上**）。 |

###### MapReduce workflows（p402）

> [!warning] 单个 MapReduce 作业能解决的问题范围有限
> **回到日志分析的例子：单个 MapReduce 作业可以确定每个 URL 的页面浏览量，但无法确定最热门的 URL，因为那需要第二轮排序。**
> **因此，把 MapReduce 作业串成工作流（workflows）是非常常见的**，使得**一个作业的输出成为下一个作业的输入。Hadoop MapReduce 框架对工作 flows 没有任何特别的支持，所以这种串联是通过目录名隐式完成的**：**第一个作业必须被配置为把它的输出写到 HDFS 里一个指定的目录，而第二个作业必须被配置为把同一个目录名当作它的输入来读。从 MapReduce 框架的视角看，它们是两个独立的作业。**

> [!note] 与 Unix 管道的类比（以及差别）
> **因此，被串起来的 MapReduce 作业不太像 Unix 命令的管道**（**后者用一个小的内存缓冲，直接把一个进程的输出作为另一个进程的输入**），**而更像「每个命令的输出被写到一个临时文件、下一个命令从那个临时文件读」这样的一串命令。这种设计有优点也有缺点**，我们会在 **"Materialization of Intermediate State" p419** 讨论。

| 要点 | 说明 |
|---|---|
| **只有成功完成的作业输出才算有效** | **一个批作业的输出只有在该作业成功完成之后才被认为是有效的**（**MapReduce 会丢弃一个失败作业的部分输出**）。因此，**工作流中的一个作业只有在它前面的那些作业**（**即产生它的输入目录的那些作业**）**成功完成之后才能启动。** |
| **工作流调度器** | **为了处理作业之间的这些执行依赖，人们为 Hadoop 开发了各种工作流调度器，包括 Oozie、Azkaban、Luigi、Airflow 与 Pinball** [28]。 |
| **规模现实** | **这些调度器还具有在维护一大批批作业时很有用的管理特性。在构建推荐系统时，由 50 到 100 个 MapReduce 作业组成的工作流是很常见的** [29]；**并且在一个大型组织里，许多不同的团队可能在跑着彼此读取对方输出的不同作业。工具支持对于管理如此复杂的数据流是很重要的。** |
| **高层工具** | **各种面向 Hadoop 的高层工具，例如 Pig** [30]**、Hive** [31]**、Cascading** [32]**、Crunch** [33] **与 FlumeJava** [34]，**也会建立起由多个 MapReduce 阶段组成的工作流**，**并把它们自动地以恰当的方式接起来。** |

##### 10.2.2 Reduce-Side Joins and Grouping（p403）

- **我们在第 2 章里在「数据模型与查询语言」的语境中讨论过 join，但我们还没有深入 join 到底是怎么被实现的。现在是把那条线索重新捡起来的时候了。**
- **在许多数据集中，一条记录与另一条记录有关联是很常见的**：**关系模型中的一个外键、文档模型中的一个文档引用、或图模型中的一条边。每当你有某段代码需要访问那种关联两侧的记录**（**持有引用的那条记录、以及被引用的那条记录**）**时，join 就是必需的。如第 2 章所讨论，反规范化可以减少对 join 的需求，但一般无法彻底消除它。**^v^
^v^ **本书中谈论的 join 一般是等值连接（equi-joins），这是最常见的 join 类型**，其中**一条记录与在某个特定字段（例如一个 ID）上具有相同值的其他记录相关联。某些数据库支持更一般类型的 join**，例如**使用小于运算符而不是相等运算符**，但**我们这里没有空间覆盖它们。**
- > [!abstract] 数据库 vs MapReduce 的索引观
> **在一个数据库中，如果你执行一个只涉及少量记录的查询，数据库通常会使用一个索引来快速定位感兴趣的记录**（**见第 3 章**）。**如果这个查询涉及 join，它可能需要多次索引查找。然而，MapReduce 没有索引的概念——至少不是在通常意义上的那种。**
> **当一个 MapReduce 作业被给定一组文件作为输入时，它读取所有这些文件的全部内容**；**一个数据库会把这个操作称为一次全表扫描。如果你只想读少量记录，全表扫描相比一次索引查找是贵得离谱的。然而，在分析型查询中**（**见 "Transaction Processing or Analytics?" p90**），**常常是想要在一大堆记录上计算聚合。在这种情况下，扫描整个输入可能是相当合理的事情**，**尤其是如果你能把处理并行化到多台机器上。**
> **当我们在批处理的语境里谈论 join 时，我们指的是解析一个数据集中某种关联的全部出现。** 例如，**我们假定一个作业在同时处理所有用户的数据，而不只是查找某一个特定用户的数据**（**后者用索引会高效得多**）。

###### Example: analysis of user activity events（p404）

> [!info] 建议复习原书图表：第 404 页 - 图 10-2
> **一次「用户活动事件日志」与「用户档案数据库」之间的 join。可以把它看成一个星型 schema 的一部分**：**事件日志是事实表，用户数据库是其中一个维度**（**见 "Stars and Snowflakes: Schemas for Analytics" p93**）。

- **一个分析任务可能需要把用户活动与用户档案信息关联起来**：**例如，如果档案里含有用户的年龄或出生日期，这个系统就能确定哪些页面在哪些年龄段中最流行。然而，那些活动事件只包含用户 ID，并不包含完整的用户档案信息。把那些档案信息嵌入到每一个活动事件里，多半太浪费了。因此，活动事件需要与用户档案数据库做 join。**

> [!warning] 天真做法为什么不行（p404）
> **这个 join 最简单的实现是逐个遍历活动事件，并为它遇到的每个用户 ID 去查询那个用户数据库（在一个远程服务器上）。这是可行的，但它多半会遭受非常糟糕的性能**：**处理吞吐量会被到数据库服务器的往返时间所限制**、**本地缓存的有效性在很大程度上取决于数据的分布**、而且**并行地跑大量查询很容易把那个数据库打垮** [35]。
> **为了在一个批处理过程中获得良好的吞吐量，计算必须（尽可能）对某一台机器是局部的。为你要处理的每条记录在网络上发起随机访问请求太慢了。** 此外，**查询一个远程数据库会意味着这个批作业变成非确定性的**，因为**那个远程数据库里的数据可能会改变。**

> [!tip] 正确的做法
> **因此，一个更好的办法是取一份用户数据库的拷贝**（**例如用一个 ETL 过程从数据库备份中抽取出来**——**见 "Data Warehousing" p91**），**并把它与用户活动事件日志放在同一个分布式文件系统里。于是你就有了：位于 HDFS 中一组文件里的用户数据库、以及位于另一组文件里的用户活动记录**，**然后可以用 MapReduce 把所有相关记录带到同一个地方、并高效地处理它们。**

###### Sort-merge joins（p405）

- **回忆一下：mapper 的目的是从每条输入记录中提取一个键与一个值。在图 10-2 的情形里，这个键就是用户 ID**：**一组 mappers 遍历活动事件**（**提取用户 ID 作为键、活动事件作为值**），**而另一组 mappers 遍历用户数据库**（**提取用户 ID 作为键、用户的出生日期作为值**）。**这个过程如图 10-3 所示。**

> [!info] 建议复习原书图表：第 405 页 - 图 10-3
> **一次在用户 ID 上的 reduce 侧 sort-merge join。如果输入数据集被分区成多个文件，每个都可以用多个 mapper 并行处理。**

| 步骤 | 说明 |
|---|---|
| **分区 + 排序的效果** | **当 MapReduce 框架按 mapper 输出的键进行分区、然后对键值对排序时，效果就是：所有具有相同用户 ID 的活动事件与那条用户记录在 reducer 输入中变得彼此相邻。** |
| **secondary sort（二次排序）** | **这个 MapReduce 作业甚至可以安排这些记录被排序成：reducer 总是先看到来自用户数据库的那条记录，然后是按时间戳顺序排列的活动事件**——**这种技术被称为二次排序（secondary sort）** [26]。 |
| **reducer 的 join 逻辑** | **于是 reducer 就能轻易地执行真正的 join 逻辑：reducer 函数对每个用户 ID 被调用一次**，而**多亏了二次排序，第一个值被期望是来自用户数据库的那条出生日期记录。reducer 把这个出生日期存进一个局部变量，然后遍历具有相同用户 ID 的那些活动事件，输出「被浏览的 URL 与浏览者年龄」这样的成对结果。后续的 MapReduce 作业就可以计算每个 URL 的浏览者年龄分布，并按年龄段分组。** |
| **为什么高效** | **由于 reducer 一次性处理某个特定用户 ID 的全部记录，它在任何时刻只需要把一个用户记录保存在内存里，而且它永远不需要在网络上发起任何请求。这个算法被称为 sort-merge join（排序-合并连接）**，因为**mapper 输出按键排序，然后 reducers 把来自 join 两侧的已排序记录列表合并在一起。** |

###### Bringing related data together in the same place（p406）

> [!abstract] 一种看待 MapReduce 的方式：mapper 向 reducer「发消息」
> **在一次 sort-merge join 中，mappers 与排序过程确保「为某个特定用户 ID 执行 join 操作所需的全部数据」被带到同一个地方：对 reducer 的一次调用。既然已经提前把所有需要的数据排好了队，reducer 就可以是相当简单的一段单线程代码**，**能以高吞吐、低内存开销地 churn 过那些记录。**
> **看待这个架构的一种方式是把 mappers 看成在向 reducers「发送消息」。当一个 mapper 发出一个键值对时，那个键就像这个值应当被投递到的那个目的地址。尽管这个键只是一个任意的字符串**（**而不是一个像 IP 地址加端口号那样的真实网络地址**），**它的行为就像一个地址**：**所有具有相同键的键值对都会被投递到同一个目的地**（**即一次对 reducer 的调用**）。
> **使用 MapReduce 编程模型，已经把计算的物理网络通信方面**（**把数据弄到正确的机器上**）**与应用逻辑**（**一旦你拿到了数据就去处理它**）**分离开来。这种分离与数据库的典型用法形成对照**：在那里，**一次「从数据库取数据」的请求往往发生在某段应用代码的深处** [36]。**由于 MapReduce 处理了全部网络通信，它也让应用代码不必操心部分失效**，例如另一个节点的崩溃：**MapReduce 透明地重试失败的任务，而不影响应用逻辑。**

###### GROUP BY（p406）

> [!abstract] 「把相关数据带到同一个地方」模式的第二个用途：分组
> **除了 join，「把相关数据带到同一个地方」这个模式的另一个常见用途是按某个键对记录分组**（**就像 SQL 里的 `GROUP BY` 子句**）。**所有具有相同键的记录构成一个组**，而**下一步常常是在每个组内执行某种聚合**——例如：
> - **统计每个组中记录的条数**（**就像我们统计页面浏览量的例子，在 SQL 里你会把它表达为一次 `COUNT(*)` 聚合**）；
> - **把某个特定字段的值加起来**（**SQL 中的 `SUM(fieldname)`**）；
> - **按某个排序函数挑出前 k 条记录。**
>
> **用 MapReduce 实现这样一个分组操作的最简单方式是：把 mappers 设置成让它们产生的键值对使用你想要的那个分组键。于是分区与排序过程就把所有具有相同键的记录带到同一个 reducer 里。因此，在 MapReduce 之上实现时，分组与 join 看起来相当相似。**

> [!note] sessionization（会话化，p407）
> **分组的另一个常见用途是整理某个特定用户会话的全部活动事件，以便找出这个用户所采取的动作序列**——**这个过程被称为 sessionization** [37]。
> 例如，**这样的分析可以被用来弄清楚：被展示了新版网站的用户是否比被展示旧版的用户更可能购买（A/B 测试）**，或者**计算某项营销活动是否值得。**
> **如果你有多个 web 服务器在处理用户请求，某个特定用户的活动事件多半散落在不同服务器的日志文件里。你可以通过使用会话 cookie、用户 ID 或类似的标识符作为分组键来实现 sessionization**：**把某个特定用户的全部活动事件带到同一个地方，同时把不同用户的事件分布到不同分区去。**

###### Handling skew（p407）

> [!warning] 「把相同键的全部记录带到同一处」这个模式什么时候会崩？
> **如果存在与单个键相关联的极大量数据，这个模式就会崩掉。** 例如，**在一个社交网络中，大多数用户可能与几百人相连，但少数名人可能有几百万粉丝。这种「活跃程度不成比例地高」的数据库记录被称为关键对象（linchpin objects）** [38] **或热键（hot keys）。**
> **把与某位名人相关的全部活动**（**例如对他们所发内容的回复**）**收集到单个 reducer 中会导致显著的偏斜（skew，也称为 hot spots）**——即**某一个 reducer 必须处理比别的 reducer 多得多的记录**（**见 "Skewed Workloads and Relieving Hot Spots" p205**）。**由于一个 MapReduce 作业只有在它的全部 mapper 与 reducer 都完成之后才算完成，任何后续作业都必须等最慢的那个 reducer 完成才能开始。**

| 应对倾斜的办法 | 机制 |
|---|---|
| **Pig 的 skewed join** | **首先跑一个采样作业来确定哪些键是热的** [39]。**在执行真正的 join 时，mappers 把与某个热键相关的记录发给「随机选出的若干 reducers 之一」**（**这与常规 MapReduce 相反，后者基于键的哈希确定性地选择一个 reducer**）。**对于这个 join 的另一侧输入，与那个热键相关的记录需要被复制到处理该键的所有 reducers** [40]。**这种技术把处理那个热键的工作分摊到若干 reducers 上**，**代价是必须把另一侧的输入复制到多个 reducers。** |
| **Crunch 的 sharded join** | **与上面类似，但要求热键被显式指定，而不是用采样作业。** |
| **与第 6 章的联系** | **这种技术也与我们第 6 章 "Skewed Workloads and Relieving Hot Spots" p205 讨论过的一种技术非常相似**：**用随机化来缓解一个分区数据库中的热点。** |
| **Hive 的 skewed join 优化** | **采取了一种不同的方式。它要求在表的元数据中显式地指定热键**，并且**把与那些键相关的记录存放在与其余记录不同的文件里。当在那张表上执行 join 时，它对那些热键使用一次 map 侧 join**（**见下一节**）。 |
| **两阶段分组** | **当你按一个热键对记录分组并聚合它们时，你可以分两个阶段来执行这个分组。第一个 MapReduce 阶段把记录发给一个随机的 reducer**，于是**每个 reducer 对这个热键的一部分记录执行分组，并为每个键输出一个更紧凑的聚合值。然后第二个 MapReduce 作业把第一阶段各个 reducers 的那些值合并成每个键的单个值。** |

##### 10.2.3 Map-Side Joins（p408）

> [!abstract] reduce 侧 join 的优缺点
> **上一节描述的那些 join 算法在 reducers 里执行真正的 join 逻辑，因此被称为 reduce 侧 join。mappers 扮演的是准备输入数据的角色**：**从每条输入记录中提取键与值、把键值对分配给某个 reducer 分区、并按键排序。**
> **reduce 侧做法的优点是你不需要对输入数据做任何假设**：无论它的性质与结构如何，**mappers 都能把数据准备好以便 join。然而缺点是：那么多的排序、拷贝到 reducers、以及合并 reducer 输入，可能相当昂贵。取决于可用的内存缓冲区，数据在穿过 MapReduce 的各个阶段时可能被写到磁盘好几次** [37]。**
> **另一方面，如果你能对你的输入数据做出某些假设，就可以使用所谓的 map 侧 join 来让 join 更快。这种做法使用一个「没有 reducer、也没有排序」的精简 MapReduce 作业。相反，每个 mapper 只是从分布式文件系统读一个输入文件块、并把一个输出文件写到文件系统——就这些。**

###### Broadcast hash joins（p409）

> [!abstract] 场景：大数据集 join 小数据集
> **执行 map 侧 join 的最简单方式适用于「一个大数据集与一个小数据集 join」的情形。特别是，这个小数据集需要小到能被完整地装进每一个 mapper 的内存里。**
> 例如，**想象在图 10-2 的情形里，那个用户数据库小到能装进内存。** 在这种情况下，**当一个 mapper 启动时，它可以先把用户数据库从分布式文件系统读进一个内存哈希表。一旦这件事做完了，这个 mapper 就可以扫描那些用户活动事件，并简单地在哈希表里查找每个事件的用户 ID。**^vi^
> ^vi^ **这个例子假定哈希表中每个键恰好有一个条目**，**这对一个用户数据库来说大概是真的**（**一个用户 ID 唯一地标识一个用户**）。**一般而言，这个哈希表可能需要包含若干具有相同键的条目**，而**这个 join 操作符会输出某个键的全部匹配项。**
> **仍然可以有若干个 map 任务**：**一个对应 join 的「大输入」的每个文件块**（**在图 10-2 的例子里，活动事件是那个大输入**）。**这些 mappers 中的每一个都把那个小输入完整地装进内存。**

> [!tip] 名字的含义与实现
> **这个简单但有效的算法被称为 broadcast hash join（广播哈希连接）**：**broadcast 这个词反映了「大输入的每个分区的 mapper 都读取小输入的全部」这个事实**（**于是这个小输入被有效地「广播」到了大输入的所有分区**），而 **hash 这个词反映了它对哈希表的使用。**
> **这种 join 方法被 Pig（名为 "replicated join"）、Hive（"MapJoin"）、Cascading 与 Crunch 支持。它也被用于像 Impala 这样的数据仓库查询引擎中** [41]。
> **除了把小输入装进一个内存哈希表，另一种选择是把小输入存放在本地磁盘上的一个只读索引里** [42]。**这个索引中被频繁使用的那些部分会留在操作系统的页缓存中**，因此**这种做法能提供几乎和内存哈希表一样快的随机访问查找，而又不真正要求这个数据集装得进内存。**

###### Partitioned hash joins（p409）

- **如果 map 侧 join 的那些输入以相同的方式被分区，那么哈希 join 这种做法就可以被独立地应用于每个分区。**
- **在图 10-2 的情形里，你可以安排活动事件与用户数据库各自基于「用户 ID 的最后一位十进制数字」来分区**（**于是任一侧都有 10 个分区**）。**例如，mapper 3 首先把所有 ID 以 3 结尾的用户装进一个哈希表，然后扫描所有 ID 以 3 结尾的用户的活动事件。**
- > [!warning] 成立的前提
> **如果分区做得正确，你就可以确信：所有你可能想 join 的记录都位于同一个编号的分区里**，因此**每个 mapper 只需从每个输入数据集读一个分区就够了。这样做的好处是每个 mapper 可以在它的哈希表里装更少的数据。**
> **这种做法只有在 join 的两个输入具有相同数量的分区、并且记录是「基于相同的键与相同的哈希函数」被分配到分区时才行得通。如果这些输入是由先前的 MapReduce 作业生成的、而那些作业已经执行了这种分组，那么这就是一个可以合理做出的假设。**
> **分区哈希 join 在 Hive 中被称为 bucketed map joins** [37]。

###### Map-side merge joins（p410）

> [!abstract] 更进一步：输入不仅分区方式相同、而且按键排序
> **map 侧 join 的另一个变体适用于这样一种情况：那些输入数据集不只是以相同方式被分区，而且还基于相同的键被排序。在这种情况下，输入是否小到能装进内存就无关紧要了**，因为 **mapper 可以执行「通常由 reducer 完成的那个合并操作」**：**以键的升序增量地读两个输入文件，并匹配具有相同键的记录。**
> **如果一次 map 侧 merge join 是可能的，那大概意味着先前的 MapReduce 作业首先把那些输入数据集带进了这种「已分区、已排序」的形式。原则上，这个 join 本可以在前一个作业的 reduce 阶段就被执行。然而，在一个单独的 map-only 作业中执行这个 merge join 仍然是恰当的**，例如**当这些已分区、已排序的数据集除了这个特定的 join 之外还被用于其他目的时。**

###### MapReduce workflows with map-side joins（p410）

> [!warning] 选择 map 侧还是 reduce 侧，会影响输出的结构
> **当一个 MapReduce join 的输出被下游作业消费时，map 侧或 reduce 侧 join 的选择会影响输出的结构。**
> - **reduce 侧 join 的输出按 join 键被分区与排序**；
> - **而 map 侧 join 的输出则是以与大输入相同的方式被分区与排序的**（**因为无论使用分区式还是广播式 join，都会为 join 的大输入的每个文件块启动一个 map 任务**）。
> **如前所述，map 侧 join 还对它们输入数据集的大小、排序与分区做出更多假设。当你优化 join 策略时，了解数据集在分布式文件系统中的物理布局就变得重要了**：**仅仅知道编码格式与存放数据的那个目录名是不够的，你还必须知道分区的数量、以及数据是按哪些键被分区与排序的。**
> **在 Hadoop 生态系统中，这类关于数据集分区方式的元数据通常被维护在 HCatalog 与 Hive metastore 中** [37]。

##### 10.2.4 The Output of Batch Workflows（p411）

> [!question] 我们到底为了什么在跑这些作业？（p411）
> **我们已经谈了很多关于实现 MapReduce 作业工作流的各种算法，但我们忽略了一个重要的问题：一旦这些处理做完了，所有那些处理的结果是什么？我们究竟为什么在跑这全部作业？**
> **在数据库查询的情形里，我们区分了事务处理（OLTP）用途与分析用途**（**见 "Transaction Processing or Analytics?" p90**）。**我们看到 OLTP 查询一般用索引按键查找少量记录**，以便**把它们呈现给一个用户**（**例如在一个网页上**）。另一方面，**分析型查询常常扫描大量记录、执行分组与聚合**，而**输出的形式往往是一份报告**：**一张显示某个指标随时间变化的图**、**按某种排序取出的前 10 项**、或**把某个数量分解成若干子类别。这样一份报告的消费者往往是一位需要做商业决策的分析师或经理。**
> > [!abstract] 批处理处在什么位置？
> > **批处理处在什么位置？它不是事务处理，也不是分析。它更接近分析**，因为**一个批处理过程通常扫描输入数据集的很大一部分。然而，一个 MapReduce 作业工作流并不等同于一次用于分析目的的 SQL 查询**（**见 "Comparing Hadoop to Distributed Databases" p414**）。**一个批处理过程的输出往往不是一份报告，而是某种其他类型的结构。**

###### Building search indexes（p411）

- **Google 对 MapReduce 的最初用途就是为它的搜索引擎构建索引**，那是**作为一个由 5 到 10 个 MapReduce 作业组成的工作流被实现的** [1]。**尽管 Google 后来不再为这个目的使用 MapReduce** [43]，**但透过「构建搜索索引」这个镜头来审视 MapReduce 是有帮助的。**（**即使在今天，Hadoop MapReduce 仍然是构建 Lucene/Solr 索引的好办法** [44]。）
- **我们在 "Full-text search and fuzzy indexes" p88 简要地看到过一个像 Lucene 这样的全文搜索索引是怎么工作的**：它**是一个文件（term dictionary，词项词典），你可以在其中高效地查找某个特定关键词、并找到包含该关键词的所有文档 ID 的列表（postings list，倒排列表）。这是对搜索索引的一个非常简化的视图**——**现实中它需要各种额外的数据**，以便**按相关性对搜索结果排序、纠正拼写错误、解析同义词等等**——但**原理是成立的。**

> [!tip] 为什么批处理很适合建索引
> - **如果你需要对一组固定的文档执行全文搜索，那么一个批处理过程是构建这些索引的非常有效的方式**：**mappers 按需要对这组文档分区，每个 reducer 为它的分区构建索引，而这些索引文件被写到分布式文件系统上。构建这种「按文档分区的索引」**（**见 "Partitioning and Secondary Indexes" p206**）**并行化得非常好。**
> - **由于按关键词查询一个搜索索引是一个只读操作，这些索引文件一旦被创建就是不可变的。**
> - **如果被索引的那组文档发生了变化，一种选择是周期性地为整组文档重跑整个索引工作流，并在它完成时用新的索引文件整体替换之前的索引文件。如果只有少量文档发生了变化，这种做法在计算上可能很昂贵，但它的优点是这个索引过程非常容易推理：文档进，索引出。**
> - **另一种做法是增量地构建索引。** 如第 3 章所述，**如果你想在一个索引里添加、删除或更新文档，Lucene 会写出新的 segment 文件，并在后台异步地合并与压缩这些 segment 文件。我们会在第 11 章看到更多关于这种增量处理的内容。**

###### Key-value stores as batch process output（p412）

> [!abstract] 批处理的另一大类输出：机器学习与推荐
> **搜索索引只是批处理工作流可能输出的一个例子。批处理的另一个常见用途是构建机器学习系统**，例如**分类器**（**垃圾邮件过滤、异常检测、图像识别**）**与推荐系统**（**你可能认识的人、你可能感兴趣的商品、或相关搜索** [29]）。
> **那些批作业的输出常常是某种数据库**：例如，**一个可以按用户 ID 查询以获得给该用户的「建议好友」的数据库**，或**一个可以按商品 ID 查询以获得相关商品列表的数据库** [45]。
> **这些数据库需要被「处理用户请求的那个 web 应用」查询**，而**后者通常与 Hadoop 基础设施是分离的。那么，来自批处理过程的输出怎样才能回到一个「web 应用可以查询它」的数据库里呢？**

> [!warning] 千万不要在 mapper/reducer 里直写生产库（三条理由，p412）
> **最直接的选择也许是在一个 mapper 或 reducer 里直接使用你最喜爱的数据库的客户端库，并从批作业逐条地直接写到数据库服务器。这能工作**（**假定你的防火墙规则允许从你的 Hadoop 环境直接访问你的生产数据库**），**但出于若干理由这是个坏主意**：
> 1. **正如我们前面在 join 的语境里讨论过的，为每一条记录发起一次网络请求，要比一个批处理任务的正常吞吐量慢上几个数量级。即使客户端库支持批处理，性能也很可能很差。**
> 2. **MapReduce 作业常常并行地跑许多任务。如果所有 mappers 或 reducers 以批处理所期望的那种速率并发地写同一个输出数据库，那个数据库很容易被压垮**，**并且它处理查询的性能很可能受损。这又可能在系统的其他部分引发运维问题** [35]。
> 3. **通常，MapReduce 为作业输出提供了一个干净的「要么全有、要么全无」保证**：**如果一个作业成功了，其结果就是「每个任务都被恰好执行一次」的输出**，即使**某些任务失败了、并沿路不得不被重试**；**如果整个作业失败了，就不产生任何输出。然而，从作业内部写到一个外部系统会产生无法以这种方式被隐藏的外部可见副作用。** 于是，**你就不得不为「部分完成的作业的结果对其他系统可见」以及「Hadoop 任务尝试（task attempts）与推测执行（speculative execution）的复杂性」而操心。**

> [!tip] 正确的做法：在批作业内部构建一个全新的数据库
> **一个好得多的解决办法是：在批作业内部构建一个全新的数据库，并把它作为文件写到该作业在分布式文件系统里的输出目录中**，**就像上一节里的那些搜索索引一样。那些数据文件一旦被写入就是不可变的**，并**可以被批量装载进那些处理只读查询的服务器。各种键值存储都支持在 MapReduce 作业中构建数据库文件，包括 Voldemort** [46]**、Terrapin** [47]**、ElephantDB** [48]**，以及 HBase bulk loading** [49]。
> - **构建这些数据库文件是 MapReduce 的一个好用途**：**用一个 mapper 提取一个键、然后按那个键排序，这已经是构建索引所需工作的很大一部分。由于这些键值存储大多数是只读的**（**这些文件只能被一个批作业写入一次，然后就不可变了**），**这些数据结构相当简单。例如，它们不需要一个 WAL**（**见 "Making B-trees reliable" p82**）。
> - **在把数据装载进 Voldemort 时，服务器在新数据文件从分布式文件系统被拷贝到服务器本地磁盘期间，继续用旧数据文件服务请求。一旦拷贝完成，服务器就原子地切换过去查询那些新文件。如果这个过程出了任何差错，它可以轻易地再切回旧文件**，因为**它们还在那儿、而且是不可变的** [46]。

###### Philosophy of batch process outputs（p413）

> [!abstract] 与 Unix 哲学一脉相承
> **我们在本章前面讨论过的 Unix 哲学**（**"The Unix Philosophy" p394**）**通过「对数据流非常显式」来鼓励实验**：**一个程序读它的输入、并写它的输出。在这个过程中，输入保持不变，任何先前的输出被新输出完全替换，并且没有其他副作用。这意味着你可以想跑多少次命令就跑多少次，对它进行微调或调试，而不会搞乱你系统的状态。**
> **MapReduce 作业对输出的处理遵循同样的哲学。通过把输入当作不可变的、并避免副作用**（**例如写到外部数据库**），**批作业不仅获得了良好的性能，也变得更容易维护：**

| 好处 | 说明 |
|---|---|
| **可以从 bug 中恢复（human fault tolerance）** | **如果你在代码里引入了一个 bug、而输出是错的或被破坏了，你可以简单地回滚到代码的先前版本并重新跑这个作业，输出就会重新正确。或者更简单：你可以把旧输出保留在另一个目录里，然后直接切回去。带有读写事务的数据库不具备这个性质**：**如果你部署了往数据库里写坏数据的有 bug 的代码，那么回滚代码对修复数据库里的那些数据毫无作用。**（**这种「能够从有 bug 的代码中恢复」的想法被称为 human fault tolerance（人类容错）** [50]。） |
| **更快的特性开发** | **作为这种易于回滚的结果，特性开发可以比在「一个错误可能意味着不可逆损害」的环境中进行得更快。这种「最小化不可逆性」的原则对敏捷软件开发是有益的** [51]。 |
| **失败可以安全重试** | **如果一个 map 或 reduce 任务失败了，MapReduce 框架会自动重新调度它、并在同样的输入上再跑一次。如果失败是由于代码里的一个 bug，它会不断崩溃、并最终在若干次尝试后导致作业失败；但如果失败是由于一个瞬时问题，这个故障就被容忍了。这种自动重试之所以安全，正是因为输入是不可变的、而失败任务的输出会被 MapReduce 框架丢弃。** |
| **同一组文件可以被多个作业使用** | **同一组文件可以被用作各种不同作业的输入**，**包括那些计算指标、并评估某个作业输出是否具有预期特征的监控作业**（**例如，通过把它与上一次运行的输出相比较并度量差异**）。 |
| **逻辑与接线分离** | **像 Unix 工具一样，MapReduce 作业把逻辑与接线**（**配置输入与输出目录**）**分离开来**，这**提供了关注点分离、并使代码复用成为可能**：**一个团队可以专注于实现一个把一件事情做好的作业，而其他团队可以决定在何时何地运行那个作业。** |

> [!note] Unix 与 Hadoop 的一个差别
> **在这些方面，对 Unix 行之有效的设计原则似乎对 Hadoop 也同样有效——但 Unix 与 Hadoop 在某些方面也有所不同。** 例如，**由于大多数 Unix 工具假定的是无类型的文本文件，它们不得不做大量的输入解析**（**我们本章开头的日志分析例子用 `{print $7}` 来提取 URL**）。**在 Hadoop 上，那些低价值的语法转换中有一些通过使用更结构化的文件格式被消除了**：**Avro**（**见 "Avro" p122**）**与 Parquet**（**见 "Column-Oriented Storage" p95**）**经常被使用**，因为**它们提供了高效的、基于 schema 的编码，并允许它们的 schema 随时间演进**（**见第 4 章**）。

#### 10.3 Comparing Hadoop to Distributed Databases（p414）

> [!abstract] Hadoop ≈ 一个分布式的 Unix
> **如我们所见，Hadoop 在某种程度上像一个分布式版本的 Unix**：**HDFS 是那个文件系统，而 MapReduce 是一个 Unix 进程的古怪实现**（**它碰巧总是在 map 阶段与 reduce 阶段之间跑一下那个 `sort` 工具**）。**我们看到你是如何在这些原语之上实现各种 join 与分组操作的。**
> **当 MapReduce 论文** [1] **发表时，它在某种意义上一点也不新。我们在前几节讨论过的全部处理与并行 join 算法，都已经在十多年前被所谓的 MPP（大规模并行处理）数据库实现过了** [3, 40]。**例如，Gamma database machine、Teradata 与 Tandem NonStop SQL 是这个领域的先驱** [52]。
> **最大的差别在于：MPP 数据库专注于在一组机器上并行执行分析型 SQL 查询**，而 **MapReduce 与一个分布式文件系统** [19] **的组合提供的东西则更像一个通用操作系统**，它**可以运行任意的程序。**

###### Diversity of storage（p414）

> [!abstract] 存储的多态性（p414–415）
> **数据库要求你按照某个特定的模型（例如关系或文档）来结构化数据**，而**分布式文件系统里的文件只是字节序列**，它们**可以用任何数据模型与编码来写。它们可能是数据库记录的集合，但同样可以是文本、图像、视频、传感器读数、稀疏矩阵、特征向量、基因组序列，或任何其他种类的数据。**
> **说白了，Hadoop 开启了「不加区分地把数据倒进 HDFS、然后再慢慢想怎么进一步处理它」的可能性** [53]。**相比之下，MPP 数据库通常要求在把数据导入数据库专有的存储格式之前，先对数据进行仔细的、前置的建模与查询模式设计。**
> **从纯粹主义者的视角看，这种仔细的建模与导入似乎是可取的**，因为**它意味着数据库的使用者有更高质量的数据可用。然而在实践中，似乎「简单地让数据快速可用」——即使它是一种古怪的、难用的、原始的格式——往往比「试图先定下理想的数据模型」更有价值** [54]。

> [!tip] 数据湖 / schema-on-read / sushi 原则
> - **这个想法类似于一个数据仓库**（**见 "Data Warehousing" p91**）：**简单地把来自一个大型组织各个部分的数据聚到一个地方是有价值的**，因为**它使得跨那些此前彼此分离的数据集做 join 成为可能。MPP 数据库所要求的仔细的 schema 设计拖慢了那种集中式的数据收集**；**以原始形式收集数据、把 schema 设计留到以后再操心，可以让数据收集被加速**（**这个概念有时被称为「数据湖（data lake）」或「企业数据中心（enterprise data hub）」** [55]）。
> - **不加区分地倒数据转移了「解释数据」的负担**：它不再**强迫一个数据集的生产者把它带进一种标准化的格式**，而是**让数据的解释成为消费者的问题**（**schema-on-read 的做法** [56]；**另见 "Schema flexibility in the document model" p39**）。**如果生产者与消费者是有着不同优先级的、不同的团队，这可能是一种优势。**
> - **甚至可能根本不存在一个理想的数据模型，而只有适用于不同目的的不同数据视图。简单地以原始形式倒数据允许存在若干种这样的转换。这种做法被称为寿司原则（sushi principle）：「raw data is better（原始数据更好）」** [57]。
> - **因此，Hadoop 经常被用于实现 ETL 过程**（**见 "Data Warehousing" p91**）：**来自事务处理系统的数据以某种原始形式被倒进分布式文件系统，然后人们编写 MapReduce 作业来清洗那些数据、把它转换成关系形式、并导入一个 MPP 数据仓库用于分析目的。数据建模仍然发生，但它处在一个单独的步骤中，与数据收集解耦。这种解耦之所以可能，正是因为分布式文件系统支持以任何格式编码的数据。**

###### Diversity of processing models（p416）

| 维度 | MPP 数据库 | Hadoop / MapReduce |
|---|---|---|
| **集成度** | **MPP 数据库是一整块紧密集成的软件**，它**负责磁盘上的存储布局、查询计划、调度与执行。由于这些组件都可以针对这个数据库的特定需求被调优与优化，整个系统可以在「它为之设计的那类查询」上取得非常好的性能。** 此外，**SQL 查询语言允许富有表达力的查询与优雅的语义，而无需写代码**，这使得**它对业务分析师所使用的图形化工具（例如 Tableau）是可访问的。** | **另一方面，并非所有种类的处理都能被合理地表达为 SQL 查询。例如，如果你在构建机器学习与推荐系统、或带有相关性排序模型的全文搜索索引、或执行图像分析，你多半需要一种更通用的数据处理模型。这些种类的处理常常非常特定于某个应用**（**例如：机器学习中的特征工程、机器翻译中的自然语言模型、欺诈预测中的风险估计函数**），**因此它们不可避免地需要写代码，而不仅仅是写查询。** |
| **可扩展性** | **SQL 与 MapReduce 这两种处理模型还不够：需要更多不同的模型！** | **MapReduce 给了工程师在大数据集上轻松运行他们自己代码的能力。如果你有 HDFS 与 MapReduce，你就可以在它之上构建一个 SQL 查询执行引擎**，**事实上 Hive 项目就是这么做的** [31]。**然而，你也可以写许多其他形式的、不适合被表达为一条 SQL 查询的批处理过程。** 随后，**人们发现 MapReduce 对某些类型的处理来说限制性太强、性能太差**，于是**在 Hadoop 之上开发了各种其他处理模型**（**我们将在 "Beyond MapReduce" p419 看到其中一些**）。**由于 Hadoop 平台的开放性，实现一整套方法是可行的**，而**这在一个整块的 MPP 数据库的限制中是做不到的** [58]。 |
| **共享集群** | — | **关键的是，那些不同的处理模型全都可以跑在一个共享使用的机器集群上，全都访问分布式文件系统上的同一批文件。在 Hadoop 的做法里，不需要为了不同种类的处理而把数据导入若干个不同的专用系统**：**这个系统足够灵活，能够在同一个集群内支持一组多样化的工作负载。不必到处搬数据，使得从数据中获取价值容易得多，也使得尝试新的处理模型容易得多。** **Hadoop 生态既包括像 HBase 这样的随机访问 OLTP 数据库**（**见 "SSTables and LSM-Trees" p76**）**，也包括像 Impala 这样的 MPP 风格分析型数据库** [41]。**HBase 与 Impala 都不使用 MapReduce，但两者都使用 HDFS 做存储。它们是访问与处理数据的两种非常不同的方式**，**但它们仍然可以在同一个系统中共存并被集成。** |

###### Designing for frequent faults（p417）

> [!abstract] 两个设计取向上的差别：故障处理 与 内存/磁盘的使用
> **在比较 MapReduce 与 MPP 数据库时，设计取向上还有两个差别很突出：故障的处理方式，以及内存与磁盘的使用。**
> **批处理过程对故障不如在线系统那么敏感**，因为**如果它们失败了，并不会立刻影响用户，而且它们总是可以被再跑一次。**

| 取向 | MPP 数据库 | MapReduce |
|---|---|---|
| **故障处理** | **如果一个节点在一次查询执行期间崩溃，大多数 MPP 数据库会中止整个查询**，然后**要么让用户重新提交这个查询、要么自动再跑一次** [3]。**由于查询通常只跑几秒钟、或最多几分钟，这种处理错误的方式是可以接受的**，因为**重试的代价不算太大。** | **MapReduce 可以容忍一个 map 或 reduce 任务的失败而不影响整个作业**，方法是**以单个任务的粒度来重试工作。** |
| **内存与磁盘** | **MPP 数据库也倾向于把尽可能多的数据保持在内存里**（**例如使用哈希 join**），以避免**从磁盘读的代价。** | **MapReduce 也非常急于把数据写到磁盘**，一部分是**为了容错**，另一部分是**基于「这个数据集反正会大到装不进内存」这个假设。** |
| **适用场景** | — | **MapReduce 这种做法更适合较大的作业**：**那些处理如此多数据、跑如此长时间的作业，以至于它们很可能在途中至少经历一次任务失败。在这种情况下，由于单个任务失败而重跑整个作业会很浪费。即使「以单个任务的粒度做恢复」引入了让无故障处理变慢的开销，只要任务失败率足够高，它仍然可能是一个合理的折中。** |

> [!question] 但这些假设有多现实？（p417）
> **在大多数集群里，机器故障确实会发生，但它们并不那么频繁——大概稀少到大多数作业不会经历一次机器故障。为了容错而承受显著的开销，真的值得吗？**
> **为了理解 MapReduce 之所以慎用内存、并采用任务级恢复的原因，看一下 MapReduce 最初被设计的那个环境是有帮助的。**
> **Google 有混合使用的数据中心**，其中**在线生产服务与离线批作业跑在同一批机器上。每个任务都有一份使用容器来强制执行的资源配额**（**CPU 核、RAM、磁盘空间等**）。**每个任务还有一个优先级**，**如果一个更高优先级的任务需要更多资源，同一台机器上的那些低优先级任务可以被终止（被抢占）以腾出资源。优先级还决定了计算资源的定价**：**团队必须为它们使用的资源付费，而更高优先级的进程更贵** [59]。
> **这种架构允许非生产（低优先级）的计算资源被过度分配（overcommitted）**，因为**这个系统知道它在必要时可以回收那些资源。过度分配资源又带来了比「把生产与非生产任务隔离开的系统」更好的机器利用率与更高的效率。然而，由于 MapReduce 作业以低优先级运行，它们随时面临着「因为某个更高优先级的进程需要它们的资源」而被抢占的风险。批作业实际上是在「捡桌子底下的残渣」，使用的是高优先级进程取走所需之后剩下的任何计算资源。**

> [!warning] 关键数字（p418，必考）
> - **在 Google，一个跑一小时的 MapReduce 任务，有大约 5% 的风险被终止，以便为更高优先级的进程腾出空间。**
> - **这个比率比由于硬件问题、机器重启或其他原因导致的失败率高出一个数量级以上** [59]。
> - **以这样的抢占率，如果一个作业有 100 个任务、每个跑 10 分钟，那么「至少有一个任务在完成之前被终止」的风险大于 50%。**
> **这就是为什么 MapReduce 被设计成能容忍频繁的、意料之外的任务终止**：**并不是因为硬件特别不可靠，而是因为「随意终止进程的自由」能让一个计算集群有更好的资源利用率。**
> - **在开源集群调度器里，抢占的使用没有那么广泛。YARN 的 CapacityScheduler 支持抢占，用于平衡不同队列的资源分配** [58]；**但在写作本书时，YARN、Mesos 与 Kubernetes 都不支持通用的优先级抢占** [60]。**在一个任务不那么经常被终止的环境里，MapReduce 的那些设计决策就没那么有道理了。在下一节里我们会看一些做出不同设计决策的、MapReduce 的替代方案。**

> [!question] 第 10.1–10.3 节自测
> 1. 三类系统（online service / batch / stream）的定义与各自的主要性能指标；批处理为什么「更接近分析」却又不等于一次分析查询？
> 2. 那条 `awk '{print $7}' | sort | uniq -c | sort -r -n | head -n 5` 管道每一步在做什么；改 awk 参数能变出哪两种分析？
> 3. 内存哈希表 vs 排序：什么时候各自更好？为什么「工作集只取决于不同 URL 的数量」？与第 3 章 SSTable/LSM 的共同原理是什么？
> 4. Unix 哲学四条（1978）与 McIlroy 1964 的花园水管引语;统一接口为什么是「文件/字节序列」（还能表示什么）?`0x1E` 的插曲说明什么?
> 5. stdin/stdout 带来的「逻辑与接线分离」;为什么不能把程序输出导进网络连接（BSD sockets / Plan 9 的对比）?
> 6. 三条「透明性与实验友好」的实践（不可变输入、随时接 less、阶段落盘）。
> 7. HDFS 与 GFS 的关系、NameNode 的作用、复制 vs Reed–Solomon 纠删码、shared-nothing vs NAS/SAN；最大部署的规模数字。
> 8. MapReduce 的四步;mapper 与 reducer 的语义;为什么需要第二个作业时怎么办？
> 9. 图 10-1：map 任务数由什么决定？reduce 任务数由谁决定？「把计算放在数据附近」与 shuffle 的定义。
> 10. 工作流如何隐式串联（目录名）?调度器有哪些?推荐系统工作流的规模（50–100 个作业）?
> 11. 为什么批处理里 join 意味着「解析关联的全部出现」而不是索引查找？
> 12. 图 10-2/10-3：为什么不能逐条去查远程库（吞吐量、缓存、打垮 DB、非确定性）?sort-merge join 与 secondary sort 怎么让 reducer 变简单？
> 13. 「mapper 向 reducer 发消息」这个类比;为什么 MapReduce 能让应用代码免于处理部分失效？
> 14. `GROUP BY` 三类聚合与 sessionization；热键（linchpin objects / hot keys）导致什么问题？
> 15. 四种倾斜应对（Pig 采样随机 reducer、Crunch 显式、Hive 元数据 + map 侧、两阶段分组）。
> 16. reduce 侧 vs map 侧 join 的取舍；broadcast hash join / partitioned hash join / map-side merge join 各自的前提与别名（replicated join、MapJoin、bucketed map joins）。
> 17. 为什么选择哪种 join 会影响输出布局？HCatalog / Hive metastore 存什么？
> 18. 批处理的输出为什么不应该是「一份报告」？Google 用 5–10 个 MapReduce 作业建索引；全文索引的两个组成部分。
> 19. 为什么不能从 mapper/reducer 直接写生产库（三条）?正确做法是什么（Voldemort/Terrapin/ElephantDB/HBase bulk load、原子切换）?为什么这些 KV 库不需要 WAL？
> 20. 批输出哲学的五条好处（human fault tolerance、最小化不可逆性、安全重试、监控作业、逻辑与接线分离）;Avro 与 Parquet 解决了 Unix 的什么问题？
> 21. MPP 数据库（Gamma/Teradata/Tandem）与 MapReduce 的本质差别；存储多样性与处理模型多样性各指什么？
> 22. 数据湖 / schema-on-read / 寿司原则分别是什么意思？
> 23. MPP 与 MapReduce 在故障处理与内存使用上的差别;Google 混合数据中心的优先级与抢占;5%、100×10 分钟>50% 这三个数字意味着什么？

#### 10.4 Beyond MapReduce（p419）

> [!abstract] MapReduce 只是众多编程模型之一
> **尽管 MapReduce 在 2000 年代后期变得非常流行、并受到大量炒作，它只是分布式系统的众多可能编程模型中的一种。取决于数据量、数据的结构、以及要对它做的处理类型，其他工具可能更适合表达某次计算。**
> **尽管如此，我们还是在本章花了很多时间讨论 MapReduce，因为它是一个有用的学习工具**：**它是分布式文件系统之上一个相当清晰、简单的抽象。** 也就是说，**这里的「简单」是指「能理解它在做什么」，而不是「易用」。恰恰相反**：**用裸的 MapReduce API 实现一个复杂的处理作业实际上是相当困难与费力的**——例如，**你不得不从零实现任何 join 算法** [37]。
> **作为对「直接使用 MapReduce 很困难」的回应，各种更高层的编程模型（Pig、Hive、Cascading、Crunch）被作为 MapReduce 之上的抽象而创造出来。如果你理解 MapReduce 是怎么工作的，它们相当容易学**，而且**它们更高层的构造使得许多常见的批处理任务实现起来显著更容易。**
> **然而，MapReduce 执行模型本身也存在一些问题，它们不是靠再加一层抽象就能解决的，并表现为对某些类型的处理来说性能很差。**
> - **一方面，MapReduce 非常健壮**：**你可以用它在一个不可靠的、任务频繁被终止的多租户系统上处理几乎任意大量的数据，而它仍然会把活干完**（**尽管慢**）。
> - **另一方面，对某些类型的处理来说，其他工具有时快上几个数量级。**
> **在本章余下部分，我们会看一些用于批处理的替代方案。在第 11 章我们会转向流处理**，它**可以被看作另一种加速批处理的方式。**

##### 10.4.1 Materialization of Intermediate State（p419）

- **如前所述，每个 MapReduce 作业都独立于其他每个作业。一个作业与世界其余部分的主要接触点是它在分布式文件系统上的输入与输出目录。如果你想让一个作业的输出成为第二个作业的输入，你需要把第二个作业的输入目录配置成与第一个作业的输出目录相同，并且必须由一个外部的工作流调度器在第一个作业完成之后才启动第二个作业。**
- > [!tip] 什么时候这种设置是合理的？
> **如果第一个作业的输出是一个你想在你的组织内广泛发布的数据集，这种设置就是合理的。** 在这种情况下，**你需要能够按名字引用它、并把它作为若干个不同作业（包括由其他团队开发的作业）的输入来复用。把数据发布到分布式文件系统中一个众所周知的位置，允许了松耦合**，**使得作业不必知道谁在生产它们的输入、或谁在消费它们的输出**（**见 "Separation of logic and wiring" p396**）。

> [!abstract] Materialization（物化）的定义与代价（p419–420）
> **然而在许多情况下，你知道一个作业的输出只会被用作另一个作业的输入**，而**后者由同一个团队维护。在这种情况下，分布式文件系统上的那些文件只是中间状态**：一种**把数据从一个作业传给下一个作业的手段。在用于构建推荐系统的、由 50 或 100 个 MapReduce 作业组成的复杂工作流中，存在着大量这样的中间状态** [29]。
> **把这个中间状态写成文件的过程被称为 materialization（物化）。**（**我们此前在物化视图的语境中遇到过这个术语**——**见 "Aggregation: Data Cubes and Materialized Views" p101。它的意思是急切地计算出某个操作的结果并把它写出来，而不是在被请求时才按需计算它。**）
> **相比之下，本章开头那个日志分析例子用 Unix 管道把一个命令的输出接到另一个命令的输入。管道并不完全物化中间状态**，而是**增量地把输出流到输入，只使用一个小的内存缓冲。**
> **MapReduce 这种「完全物化中间状态」的做法与 Unix 管道相比有若干缺点：**

| 缺点 | 说明 |
|---|---|
| **必须等待前一作业全部完成** | **一个 MapReduce 作业只有在前面那些（生成它输入的）作业里的全部任务都完成之后才能启动**，而**被 Unix 管道连起来的那些进程是同时被启动的，输出一被生产出来就被消费。不同机器上的偏斜或负载变化意味着一个作业常常有几个掉队（straggler）任务，它们要比其他任务慢得多。不得不等到前一个作业的全部任务都完成，会拖慢整个工作流的执行。** |
| **mappers 常常是冗余的** | **它们只是把刚刚被某个 reducer 写出的同一个文件读回来，并为下一阶段的分区与排序做准备。在许多情况下，mapper 代码本可以是前一个 reducer 的一部分**：**如果 reducer 输出被以与 mapper 输出相同的方式分区与排序，那么 reducers 就可以被直接串起来，而不必与 mapper 阶段交错。** |
| **复制开销** | **把中间状态存放在一个分布式文件系统里，意味着那些文件会被复制到若干个节点上**，而这**对这样的临时数据来说往往是杀鸡用牛刀。** |

###### Dataflow engines（p420）

> [!abstract] 为解决这些问题而生的新执行引擎
> **为了修复 MapReduce 的这些问题，人们开发了若干新的、用于分布式批计算的执行引擎**，其中**最著名的是 Spark** [61, 62]**、Tez** [63, 64] **与 Flink** [65, 66]。**它们的设计方式有各种差别，但有一点是共同的**：**它们把整个工作流作为一个作业来处理，而不是把它拆成若干独立的子作业。**
> **由于它们显式地对「数据穿过若干个处理阶段的流动」进行建模，这些系统被称为 dataflow engines（数据流引擎）。像 MapReduce 一样，它们通过反复调用一个用户定义的函数、在单个线程上一次处理一条记录来工作。它们通过对输入分区来并行化工作**，**并把一个函数的输出通过网络拷贝成另一个函数的输入。**
> **与 MapReduce 不同，这些函数不必扮演「严格交替的 map 与 reduce」角色**，而是**可以用更灵活的方式被组装起来。我们称这些函数为 operators（算子）**，而**这个数据流引擎为一个算子的输出连接到另一个算子的输入提供了若干种不同的选项：**
> 1. **一种选项是按键对记录重新分区并排序**，**就像 MapReduce 的 shuffle 阶段那样**（**见 "Distributed execution of MapReduce" p400**）。**这个特性使得 sort-merge join 与分组能够像在 MapReduce 中那样进行。**
> 2. **另一种可能性是取若干个输入，并以相同的方式对它们分区，但跳过排序。这为分区哈希 join 省下了力气**：**在那里，记录的分区是重要的，但顺序无关紧要**，因为**构建哈希表本来就会把顺序随机化掉。**
> 3. **对于广播哈希 join，来自一个算子的同一份输出可以被发送到这个 join 算子的所有分区。**

> [!note] 渊源
> **这种风格的处理引擎建立在像 Dryad** [67] **与 Nephele** [68] **这样的研究系统之上。**

> [!tip] 相比 MapReduce 模型的六条优势（p421–422）
> 1. **像排序这样昂贵的工作只需要在真正需要它的地方执行**，而**不必总是在每一个 map 与 reduce 阶段之间默认发生。**
> 2. **没有不必要的 map 任务**，因为**mapper 所做的那些工作常常可以被并入前面的 reduce 算子**（**因为 mapper 不改变一个数据集的分区方式**）。
> 3. **由于一个工作流中的全部 join 与数据依赖都被显式声明，调度器拥有「什么数据被需要、在哪里被需要」的全局视图**，因此**它可以做局部性优化**。例如，**它可以尝试把「消费某些数据的那个任务」与「生产这些数据的那个任务」放在同一台机器上**，于是**这些数据可以通过一个共享的内存缓冲来交换，而不必通过网络拷贝。**
> 4. **算子之间的中间状态通常只需保存在内存中或写到本地磁盘**，这**比把它写到 HDFS 需要的 I/O 更少**（**写到 HDFS 意味着它必须被复制到若干台机器、并在每个副本上落盘**）。**MapReduce 已经对 mapper 输出使用了这个优化**，而**数据流引擎把这个想法推广到了所有中间状态。**
> 5. **算子可以在它们的输入就绪时立刻开始执行**；**不必等前一个阶段整体完成后再启动下一个。**
> 6. **现有的 JVM 进程可以被复用来运行新的算子**，相比 MapReduce（**它为每个任务启动一个新的 JVM**）**减少了启动开销。**

> [!abstract] 兼容性与实现层次（p422）
> **你可以用数据流引擎来实现与 MapReduce 工作流相同的计算**，而且**由于这里描述的那些优化，它们通常执行得快得多。由于算子是 map 与 reduce 的推广，同样的处理代码可以跑在任一种执行引擎上**：**用 Pig、Hive 或 Cascading 实现的工作流可以通过一个简单的配置改动从 MapReduce 切换到 Tez 或 Spark，而无需修改代码** [64]。
> **Tez 是一个相当薄的库**，它**依赖 YARN 的 shuffle 服务来做节点之间真正的数据拷贝** [58]；**而 Spark 与 Flink 是大型框架**，它们**包含了自己的网络通信层、调度器与面向用户的 API。** 我们稍后会讨论那些高层 API。

###### Fault tolerance（p422）

> [!abstract] 物化的一个好处 vs 数据流引擎的替代方案
> **把中间状态完全物化到一个分布式文件系统的一个优点是：它是持久的**，这使得**MapReduce 中的容错相当容易**：**如果一个任务失败了，它可以在另一台机器上被重启，并从文件系统再读同样的输入。**
> **Spark、Flink 与 Tez 避免把中间状态写到 HDFS**，因此**它们采取了一种不同的容错方式**：**如果一台机器失效了、而那台机器上的中间状态丢失了，它就从其他仍然可用的数据中被重算**（**如果可能就用前一个中间阶段，否则就用原始数据，而原始数据通常在 HDFS 上**）。

| 要点 | 说明 |
|---|---|
| **需要追踪数据是怎么被算出来的** | **为了做到这种重算，这个框架必须跟踪某块给定的数据是如何被计算出来的**——**它用了哪些输入分区、以及对它应用了哪些算子。Spark 使用弹性分布式数据集（resilient distributed dataset，RDD）这个抽象来追踪数据的血统（ancestry）** [61]，**而 Flink 对算子状态做 checkpoint**，这**使得它能够恢复运行一个在执行期间遇到故障的算子** [66]。 |
| **确定性为什么重要** | **在重算数据时，重要的是要知道这次计算是否是确定性的**：即，**给定同样的输入数据，这些算子是否总是产生同样的输出？** 这个问题在「部分丢失的数据已经被发送给下游算子」的情况下很要紧。**如果这个算子被重启、而重算出来的数据与原来丢失的数据不一样，下游算子就很难消解旧数据与新数据之间的矛盾。在非确定性算子的情形下，解决办法通常是把下游算子也杀掉，并在新数据上重新运行它们。** |
| **非确定性是怎么溜进来的** | **注意，非确定性的行为很容易意外地溜进来**：例如，**许多编程语言在遍历一个哈希表的元素时不保证任何特定顺序**、**许多概率与统计算法显式地依赖使用随机数**、以及**任何对系统时钟或外部数据源的使用都是非确定性的。这类非确定性的来源需要被移除**，以便**可靠地从故障中恢复**，例如**通过使用一个固定的种子来生成伪随机数。** |
| **什么时候重算不是好答案** | **通过重算数据来从故障中恢复并不总是正确的答案**：**如果中间数据比源数据小得多，或者这次计算是 CPU 密集型的，那么把中间数据物化到文件可能比重算它更便宜。** |

###### Discussion of materialization（p423）

> [!abstract] 回到 Unix 的类比
> **回到 Unix 的类比，我们看到 MapReduce 就像把每个命令的输出写到一个临时文件**，而**数据流引擎看起来更像 Unix 管道。Flink 尤其是围绕流水线执行（pipelined execution）这个想法构建的**：即，**增量地把一个算子的输出传递给其他算子，并**不**等输入完整之后才开始处理它。**
> **一个排序操作不可避免地需要在它能产生任何输出之前消费掉它的整个输入**，因为**有可能最后一条输入记录恰恰是键最小的那条、因而需要成为第一条输出记录。任何需要排序的算子因此都需要累积状态**，至少是临时地。**但一个工作流的许多其他部分可以以流水线的方式被执行。**
> **当这个作业完成时，它的输出需要去到某个持久的地方，以便用户能找到它并使用它**——**最可能的是，它被再次写到分布式文件系统。因此，在使用一个数据流引擎时，HDFS 上被物化的数据集通常仍然是一个作业的输入与最终输出。像 MapReduce 一样，输入是不可变的、输出被完全替换。相比 MapReduce 的改进在于：你省下了把所有中间状态也写到文件系统的那部分工作。**

##### 10.4.2 Graphs and Iterative Processing（p424）

> [!abstract] 图上的批处理
> **在 "Graph-Like Data Models" p49 我们讨论了用图来建模数据、以及用图查询语言来遍历图中的边与顶点。第 2 章的讨论聚焦于 OLTP 风格的用途**：**快速执行查询以找出少量符合某些条件的顶点。**
> **在批处理的语境下看图也很有意思**：**目标是在整个图上执行某种离线处理或分析。这种需求常常出现在诸如推荐引擎或排序系统这样的机器学习应用中。** 例如，**最著名的图分析算法之一是 PageRank** [69]，它**试图基于哪些其他网页链接到某个网页来估计这个网页的流行程度。** 它被**用作决定 web 搜索引擎呈现结果顺序的那个公式的一部分。**

> [!warning] 命名混淆（p424）
> **像 Spark、Flink 与 Tez 这样的数据流引擎通常把一个作业里的算子组织成一个有向无环图（DAG）。这与图处理不是一回事**：**在数据流引擎里，从算子到算子的数据流动被结构成一个图**，而**数据本身通常由关系风格的元组构成。而在图处理里，数据本身采取图的形式。又是一个不幸的命名混淆！**

> [!abstract] 迭代式图算法（p424–425）
> **许多图算法是通过一次遍历一条边来表达的**：**把一个顶点与一个相邻的顶点 join 起来以传播某些信息，并重复这个过程直到满足某个条件**——例如，**直到没有更多的边可跟随，或者直到某个指标收敛。** **我们在图 2-6 里见过一个例子**：它通过**反复跟随「哪个地点位于哪个其他地点之内」的边，列出了一个数据库里位于北美的全部地点**（**这种算法被称为传递闭包，transitive closure**）。
> **把一个图存放在一个分布式文件系统里（在包含顶点与边列表的文件里）是可能的**，但**这种「重复直到完成」的想法无法用普通的 MapReduce 表达**，因为**它只对数据执行单遍扫描。这类算法因此常常以迭代风格被实现：**
> 1. **一个外部调度器跑一个批处理过程来计算这个算法的一步。**
> 2. **当这个批处理过程完成时，调度器检查它是否已经结束**（**基于完成条件**——例如**没有更多的边可跟随，或者与上一次迭代相比的变化低于某个阈值**）。
> 3. **如果它还没有结束，调度器回到第 1 步，再跑一轮这个批处理过程。**
> **这种做法可行，但用 MapReduce 实现它往往非常低效**，因为 **MapReduce 没有考虑这个算法的迭代性质**：**它总是会读取整个输入数据集、并产出一个全新的输出数据集，即使与上一次迭代相比只有一小部分图发生了变化。**

###### The Pregel processing model（p424）

> [!abstract] BSP / Pregel 模型
> **作为图批处理的一种优化，批量同步并行（bulk synchronous parallel，BSP）计算模型** [70] **变得流行起来。** 除其他之外，**它由 Apache Giraph** [37]**、Spark 的 GraphX API、以及 Flink 的 Gelly API** [71] **实现。它也被称为 Pregel 模型**，因为**Google 的 Pregel 论文让这种处理图的方法流行起来** [72]。
> **回忆一下：在 MapReduce 里，mappers 在概念上向某一次对 reducer 的调用「发送一条消息」**，因为**框架把具有相同键的所有 mapper 输出收集到一起。Pregel 背后是一个类似的想法**：**一个顶点可以向另一个顶点「发送一条消息」**，而**通常这些消息是沿着图中的边被发送的。**
> **在每次迭代中，一个函数为每个顶点被调用一次，把所有被发送给它的消息传给它**——**很像一次对 reducer 的调用。与 MapReduce 的差别在于：在 Pregel 模型中，一个顶点在内存中记住它从一次迭代到下一次的状态**，因此**这个函数只需要处理新到达的消息。如果图的某个部分没有消息在被发送，就不需要做任何工作。**
> **这有点类似于 actor 模型**（**见 "Distributed actor frameworks" p138**），**如果你把每个顶点想成一个 actor 的话**；**差别在于：顶点的状态与顶点之间的消息是容错且持久的**，而且**通信以固定的轮次进行**：**在每一次迭代中，框架投递上一次迭代中发出的全部消息。actor 通常没有这种时序保证。**

###### Fault tolerance（p425）

> [!abstract] 消息传递带来的两个后果
> **顶点只能通过消息传递来通信（而不是通过直接查询彼此）这个事实，有助于提高 Pregel 作业的性能**，因为**消息可以被批处理，并且等待通信的时间更少。唯一的等待发生在迭代之间**：**由于 Pregel 模型保证「在一次迭代中发出的所有消息在下一次迭代中被投递」，前一次迭代必须完全结束、并且它的所有消息必须被拷贝过网络，下一次迭代才能开始。**
> **尽管底层网络可能丢弃、重复或任意延迟消息**（**见 "Unreliable Networks" p277**），**Pregel 的实现保证消息在下一次迭代中在它们的目的顶点处被恰好处理一次。像 MapReduce 一样，这个框架透明地从故障中恢复**，以便**简化 Pregel 之上那些算法的编程模型。**
> **这种容错是通过在每次迭代结束时周期性地对全部顶点的状态做 checkpoint**（即，**把它们的完整状态写到持久存储**）**来实现的。如果一个节点失效、而它的内存状态丢失了，最简单的解决办法就是把整个图计算回滚到上一次 checkpoint 并重启这次计算。如果这个算法是确定性的、并且消息被记录了，那么也可以选择性地只恢复丢失的那个分区**（**就像我们此前对数据流引擎讨论过的那样**）[72]。

###### Parallel execution（p425）

> [!abstract] 「像顶点一样思考」
> **一个顶点不需要知道它正在哪台物理机器上执行；当它向其他顶点发送消息时，它只是把消息发给一个顶点 ID。如何对这个图分区**（即，**决定哪个顶点跑在哪台机器上、以及如何在网络上路由消息使它们到达正确的地方**）**则是这个框架的事。**
> **由于这个编程模型一次只处理一个顶点**（**有时被称为「像顶点一样思考」，thinking like a vertex**），**这个框架可以用任意方式对这个图分区。理想情况下，它会被分区成「需要大量通信的顶点被并置在同一台机器上」。然而找到这样一个最优的分区是困难的**——**在实践中，这个图常常只是按一个被任意分配的顶点 ID 来分区，完全没有尝试把相关的顶点聚在一起。**
> **结果是，图算法常常有大量跨机器的通信开销，而且中间状态**（**在节点之间被发送的消息**）**常常比原始的图还大。通过网络发送消息的开销会显著拖慢分布式图算法。**

> [!tip] 一个务实的结论（p426）
> **出于这个原因，如果你的图能装进单台机器的内存，那么一个单机（也许甚至是单线程）算法很可能胜过一次分布式批处理过程** [73, 74]。**即使这个图大于内存，只要它能装进单台计算机的磁盘，使用像 GraphChi 这样的框架做单机处理也是一个可行的选择** [75]。**如果这个图大到无法装进单台机器，那么像 Pregel 这样的分布式做法就是不可避免的**；而**高效地并行化图算法是一个正在进行的研究领域** [76]。

##### 10.4.3 High-Level APIs and Languages（p426）

- **在 MapReduce 首次流行起来之后的这些年里，分布式批处理的执行引擎已经成熟。到现在，这个基础设施已经足够健壮，可以在超过 10,000 台机器的集群上存储与处理许多 PB 的数据。由于在如此规模下物理地运维批处理过程这个问题已经被认为基本上解决了，注意力转向了其他领域**：**改进编程模型、提高处理效率、以及拓宽这些技术所能解决的问题集合。**
- > [!abstract] 高层语言与 API 的价值（p427）
> **如前所述，像 Hive、Pig、Cascading 与 Crunch 这样的高层语言与 API 之所以流行，是因为手工编写 MapReduce 作业相当费力。随着 Tez 的出现，这些高层语言有了额外的好处**：**它们可以迁移到那个新的数据流执行引擎上，而不需要重写作业代码。Spark 与 Flink 也包含了它们自己的高层数据流 API**，**它们常常从 FlumeJava** [34] **那里汲取灵感。**
> **这些数据流 API 通常使用关系风格的构建块来表达一次计算**：**按某个字段的值 join 数据集**、**按键对元组分组**、**按某个条件过滤**、**以及通过计数、求和或其他函数聚合元组。在内部，这些操作是用我们本章前面讨论过的各种 join 与分组算法实现的。**
> **除了「需要更少的代码」这个显而易见的优点之外，这些高层接口还允许交互式使用**：**你可以在一个 shell 里增量地编写分析代码，并频繁地运行它来观察它在做什么。这种开发风格在探索一个数据集、并试验处理它的方法时非常有帮助。** 它**也让人想起我们在 "The Unix Philosophy" p394 讨论过的 Unix 哲学。**
> **此外，这些高层接口不仅让使用这个系统的人生产力更高**，**它们还在机器层面提高了作业的执行效率。**

###### The move toward declarative query languages（p427）

> [!tip] 把 join 声明为关系算子的好处
> **与把执行 join 的代码写出来相比，把 join 指定为关系算子的一个优点是：这个框架可以分析 join 输入的性质，并自动决定我们前面提到的那些 join 算法中哪一个最适合手头的任务。Hive、Spark 与 Flink 都有基于代价的查询优化器可以做这件事**，**甚至可以改变 join 的顺序，以使中间状态的数量最小化** [66, 77, 78, 79]。
> **join 算法的选择对一个批作业的性能可以有很大影响，而且不必去理解并记住我们在本章讨论过的各种 join 算法，这是件好事。如果 join 以声明式的方式被指定，这就是可能的**：**应用只需声明哪些 join 是被需要的**，而**查询优化器决定它们如何能被最好地执行。我们此前在 "Query Languages for Data" p42 遇到过这个想法。**

> [!warning] 但 MapReduce 与完全声明式的 SQL 仍有本质差别（p427）
> **然而在其他方面，MapReduce 及其数据流的后继者与 SQL 那种完全声明式的查询模型非常不同。MapReduce 是围绕「函数回调」这个想法构建的**：**对于每条记录或每组记录，一个用户定义的函数（mapper 或 reducer）被调用**，而**那个函数可以自由地调用任意代码，以决定输出什么。这种做法的优点是你能够利用一个庞大的现有库生态**来做**解析、自然语言分析、图像分析、以及运行数值或统计算法**这类事情。
> **轻松运行任意代码的这种自由，长期以来正是 MapReduce 一脉的批处理系统与 MPP 数据库的分野所在**（**见 "Comparing Hadoop to Distributed Databases" p414**）；**尽管数据库也有编写用户定义函数的设施**，但**它们往往用起来很笨拙，并且与大多数编程语言中广泛使用的那些包管理器与依赖管理系统**（**例如 Java 的 Maven、JavaScript 的 npm、Ruby 的 Rubygems**）**集成得不好。**
> **然而，数据流引擎发现在 join 之外的领域中也纳入更多的声明式特性是有好处的。** 例如，**如果一个回调函数只含有一个简单的过滤条件，或者它只是从一条记录中选出若干字段**，那么**在每条记录上调用这个函数就有显著的 CPU 开销。如果这些简单的过滤与映射操作以声明式的方式被表达，查询优化器就可以利用列式存储布局**（**见 "Column-Oriented Storage" p95**）**并只从磁盘读所需的那些列。**
> **Hive、Spark DataFrames 与 Impala 还使用向量化执行**（**见 "Memory bandwidth and vectorized processing" p99**）：**在一个紧凑的内层循环里迭代数据**，这个循环**对 CPU 缓存友好、并避免函数调用。Spark 生成 JVM 字节码** [79]，**而 Impala 使用 LLVM 为这些内层循环生成本地代码** [41]。
> **通过在它们的高层 API 中纳入声明式的方面、并拥有能在执行时利用它们的查询优化器，批处理框架开始看起来更像 MPP 数据库**（**并且能达到可比较的性能**）。**与此同时，通过保留「能够运行任意代码、并以任意格式读取数据」这种可扩展性，它们保留了自己的灵活性优势。**

###### Specialization for different domains（p428）

> [!abstract] 面向特定领域的专门化
> **虽然「能够运行任意代码」这种可扩展性是有用的，但同样存在许多常见的情形，其中标准的处理模式反复出现**，因此**值得为那些常见的构建块提供可复用的实现。**
> - **传统上，MPP 数据库服务于商业智能分析师与业务报表的需求**，但**那只是批处理被使用的众多领域中的一个。**
> - **另一个越来越重要的领域是统计与数值算法**，它们是**诸如分类与推荐系统这类机器学习应用所需要的**。**可复用的实现正在出现**：例如，**Mahout 在 MapReduce、Spark 与 Flink 之上实现了各种机器学习算法**，而 **MADlib 在一个关系型 MPP 数据库（Apache HAWQ）内部实现了类似的功能** [54]。
> - **同样有用的还有空间算法**，例如 **k  nearest neighbors（k 近邻）** [80]**，它搜索在某个多维空间中与给定项接近的那些项**（**一种相似性搜索**）。**近似搜索对基因组分析算法也很重要**，后者**需要找到相似但不完全相同的字符串** [81]。
> **批处理引擎正被用于执行来自越来越广泛领域的算法的分布式执行。随着批处理系统获得内建的功能与高层的声明式算子，以及 MPP 数据库变得更具可编程性与灵活性，这两者开始变得越来越相像**：**归根结底，它们都只是用于存储与处理数据的系统。**

#### 10.5 Summary（p429）

> [!abstract] 第 10 章要点收敛
> **在这一章里我们探索了批处理这个话题。我们从考察 `awk`、`grep`、`sort` 等 Unix 工具开始**，并且**看到那些工具的设计哲学是如何被带进 MapReduce 与更晚近的数据流引擎中的。**
> **那些设计原则中有一些是**：**输入是不可变的**、**输出意在成为另一个（尚不为人知的）程序的输入**、以及**复杂问题是通过组合那些「只把一件事做好」的小工具来解决的。**
> **在 Unix 世界里，允许一个程序与另一个程序组合的那个统一接口是文件与管道；在 MapReduce 中，那个接口是一个分布式文件系统。我们看到数据流引擎加入了自己的、类似管道的数据传输机制，以避免把中间状态物化到分布式文件系统，但一个作业的初始输入与最终输出通常仍然还是 HDFS。**

> [!tip] 分布式批处理框架需要解决的两个主要问题（p429，必考）
> **Partitioning（分区）**
> **在 MapReduce 中，mappers 按输入文件块被分区。mappers 的输出被重新分区、排序、并合并进「数量可配置的」若干个 reducer 分区。这个过程的目的是把所有相关的数据**（**例如所有具有相同键的记录**）**带到同一个地方。**
> **后 MapReduce 的数据流引擎试图除非必需否则避免排序**，但**在其他方面它们采取了大致相似的分区方式。**
>
> **Fault tolerance（容错）**
> **MapReduce 频繁地写磁盘**，这使得**它容易从单个失败的任务中恢复，而不必重启整个作业**，但**在无故障的情况下会拖慢执行速度。**
> **数据流引擎对中间状态做的物化更少、把更多东西保存在内存里**，这意味着**如果一个节点失效，它们需要重算更多的数据。确定性的算子减少了需要被重算的数据量。**

**我们还讨论了 MapReduce 的几种 join 算法，它们大多数也被 MPP 数据库与数据流引擎在内部使用。它们也很好地说明了分区化的算法是如何工作的：**

| 算法 | 机制 |
|---|---|
| **Sort-merge joins** | **被 join 的每一个输入都经过一个提取 join 键的 mapper。通过分区、排序与合并，所有具有相同键的记录最终进入同一次对 reducer 的调用。这个函数随后就能输出那些被 join 起来的记录。** |
| **Broadcast hash joins** | **两个 join 输入中的一个是小的，因此它不被分区、并可以被完整地装进一个哈希表。于是你可以为「大 join 输入」的每个分区启动一个 mapper，把那个小输入的哈希表装进每个 mapper，然后逐条扫描那个大输入，并为每条记录查询那个哈希表。** |
| **Partitioned hash joins** | **如果两个 join 输入以相同的方式被分区**（**使用相同的键、相同的哈希函数与相同数量的分区**），那么**哈希表的做法就可以被独立地用于每一个分区。** |

> [!abstract] 被刻意限制的编程模型及其回报（p430）
> **分布式批处理引擎有一个被刻意限制的编程模型**：**回调函数（例如 mappers 与 reducers）被假定为无状态的、并且除了它们被指定的输出之外没有外部可见的副作用。**
> **这种限制使得这个框架能够把一些困难的分布式系统问题隐藏在它的抽象背后**：**在面对崩溃与网络问题时，任务可以被安全地重试**，而且**来自任何失败任务的输出会被丢弃。如果某个分区的若干个任务成功了，只有其中一个真正让它的输出可见。**
> **多亏了这个框架，你在一个批处理作业里的代码不需要操心实现容错机制**：**这个框架可以保证一个作业的最终输出与「没有发生任何故障」时相同**，即使**现实中也许有各种任务不得不被重试。这些可靠的语义比你在「处理用户请求、并把写数据库作为处理一个请求的副作用」的在线服务中通常拥有的语义要强得多。**
> **一个批处理作业的显著特征是**：**它读取一些输入数据、并产生一些输出数据，而不修改输入**——换句话说，**输出是从输入派生出来的。**
> **关键的是：输入数据是有界的（bounded）**：**它有一个已知的、固定的大小**（**例如，它由某个时间点上的一组日志文件、或一个数据库内容的快照构成**）。**因为它是有界的，一个作业知道它什么时候已经读完了整个输入**，因此**一个作业在它做完时最终会完成。**
> **在下一章里我们会转向流处理**，在流处理中**输入是无界的**——即，**你仍然有一个作业，但它的输入是永无止境的数据流。**

> [!question] 第 10.4–10.5 节自测
> 1. MapReduce 为什么「健壮但慢」？为什么说它只是众多模型之一，为什么仍值得学？
> 2. 物化（materialization）的定义;它与 Unix 管道的差别;三条缺点分别是什么（掉队任务、冗余 mapper、复制开销）？
> 3. 数据流引擎（Spark/Tez/Flink）的共同点;三个「算子输出连接到输入」的选项分别对应什么 join？
> 4. 数据流引擎相比 MapReduce 的六条优势。
> 5. Tez 与 Spark/Flink 在实现层次上的差别;为什么 Pig/Hive/Cascading 能一行配置切换引擎？
> 6. 数据流引擎的容错方式（重算）;RDD 与 Flink checkpoint 各自做什么？
> 7. 为什么确定性重要?非确定性的四个来源;什么时候「物化」比「重算」更划算？
> 8. 为什么排序算子不能流水线执行？为什么数据流引擎的输入与最终输出通常仍在 HDFS？
> 9. 图处理 vs 数据流引擎的 DAG：命名混淆在哪？PageRank 与传递闭包各是什么？
> 10. 迭代式算法的外部调度三步;为什么用 MapReduce 实现迭代很低效？
> 11. Pregel 模型：顶点记住状态、消息沿边发送、固定轮次投递;与 actor 模型的两点差别。
> 12. Pregel 的容错（迭代末 checkpoint、回滚整体 vs 选择性恢复）;为什么唯一的等待发生在迭代之间？
> 13. 「像顶点一样思考」;为什么图算法通信开销大;单机方案（GraphChi）什么时候更优？
> 14. 高层 API 用什么构建块表达计算?交互式使用与 Unix 哲学的联系?
> 15. 声明式 join 的好处（基于代价的优化器、改变 join 顺序）;MapReduce 的 UDF 回调为什么仍有价值（库生态）？
> 16. 声明式 + 列式存储 + 向量化执行（Spark 生成 JVM 字节码、Impala 用 LLVM）带来了什么？
> 17. 面向领域的专门化：Mahout / MADlib / k 近邻 / 基因组近似搜索;为什么说 MPP 与批处理框架正在趋同？
> 18. 第 10 章总结的两个主要问题（分区 / 容错）;三种 join 算法的机制。
> 19. 被限制的编程模型（无状态回调、无副作用）换来了什么?为什么批处理的可靠性语义强于在线服务？
> 20. 「有界输入」为什么是批处理的显著特征？它与下一章的流处理如何衔接?

### 第 11 章 Stream Processing（p439）

> *A complex system that works is invariably found to have evolved from a simple system that works. The inverse proposition also appears to be true: A complex system designed from scratch never works and cannot be made to work.*
> —John Gall, *Systemantics* (1975)

> [!abstract] 本章要拆掉第 10 章的最后一个假设
> 第 10 章全程有一个隐含前提：**输入是有界的**（bounded）——大小已知且有限，所以作业知道什么时候该停下。MapReduce 里作为中枢的排序操作必须读完整份输入才能产出第一行输出，因为「键最小的记录」可能恰恰就是最后一条。
> 现实中大量数据是**无界的**（unbounded）：用户昨天、今天产生了数据，明天还会继续产生。除非公司倒闭，这个过程永不结束，数据集也永不以任何有意义的方式「完成」[1]。第 11 章讨论的就是这种「流式」输入的处理：**表**、**事件传递机制**、**流与数据库的深层关系**，以及**如何在无界数据上做與批处理同样可靠的计算**。

#### 从批处理到流处理的三条路径（p439）

| 路径 | 做法 | 输入变更多久反映到输出 | 代价 |
|---|---|---|---|
| 每日批处理 | 每天结束时处理「一天的数据」 | 最长 1 天 | 太慢，用户不耐烦 |
| 高频批处理 | 每秒结束处理「一秒的数据」 | ~1 秒 | 调度开销上升，边界处的人为切分仍在 |
| **流处理** | 彻底放弃固定时间切片，每个事件到达即处理 | 亚秒级 | 编程模型与容错语义都更复杂 |

> [!note] 「stream」这个词在本章的含义
> 流 = **随时间逐步变得可用的数据**。同一个概念到处出现：Unix 的 stdin/stdout、编程语言的惰性列表（lazy lists）[2]、文件系统 API（如 Java 的 `FileInputStream`）、TCP 连接、互联网上的音视频投递。
> 本章的独特视角是：**把事件流当作一种数据管理机制**——它是上一章批处理数据的「无界、增量式」对应物。

#### 11.1 Transmitting Event Streams（p440）

批处理的输入输出都是**文件**（通常在分布式文件系统上）。流处理里与「文件」对应的东西是什么？

> [!tip] 术语对照表：批处理 ↔ 流处理
> | 批处理 | 流处理 | 说明 |
> |---|---|---|
> | 文件（一串字节） | 流 / topic | 承载记录集合的载体 |
> | 记录（record，文件被解析后的产物） | **事件（event）** | 本质相同：「小而自包含、不可变的、描述某时刻发生了什么的对象」 |
> | 一次写入、可被多个作业读取 | 由 **producer**（publisher / sender）产生一次，可被多个 **consumer**（subscriber / recipient）处理 [3] |
> | 文件名标识一组相关记录 | 相关事件被归到一个 **topic** 或 **stream** |
>
> 事件通常带一个 **timestamp**，表示「按 time-of-day clock 计的发生时刻」（见 §8.2.1，p288——这也埋下了本章稍后「时间不可信」的伏笔）。

事件的来源可以是用户动作（浏览页面、下单），也可以是机器（温度传感器读数、CPU 利用率指标）。第 10 章 nginx 日志里的**每一行就是一个事件**；事件可被编码为文本、JSON 或某种二进制格式（第 4 章），因此可以追加到文件、插入关系表、写进文档库，**也可以发到网络上给另一台机器处理**。

> [!warning] 为什么「轮询数据库」不能作为流式通道
> 原理上，一个文件或数据库就足以连接生产者和消费者：生产者把事件写进数据存储，每个消费者周期性轮询，捞出自上次运行以来新增的事件——**批处理「每天处理一天数据」做的就是这件事**。
> 但当 delays 变小时，如果数据存储不是为此设计的，轮询就会很贵：**轮询越频繁，返回新事件的请求占比越低，额外开销占比越高**。
> 更好的做法是「有事件时通知消费者」。而传统数据库对通知的支持很差：关系库虽有 **trigger**，能响应某行插入这类变更，但能力非常有限，而且在数据库设计里多少是个「事后补丁」[4, 5]。因此人们开发了专门投递事件通知的工具。

##### 11.1.1 Messaging Systems（p441）

通知消费者的常见做法是引入**消息系统**：生产者发送包含事件的消息，消息被推送给消费者。（第 4 章 §Message-Passing Dataflow，p136 已初步涉及。）

最朴素的实现是生产者与消费者之间的**直接通道**（Unix pipe、TCP 连接）。但真正的消息系统扩展了这个模型：Unix pipe 与 TCP 只连接**恰好一个**发送方和**一个**接收方；消息系统则允许**多个生产者节点向同一 topic 发消息**，并允许**多个消费者节点接收同一 topic 的消息**。

在这个 publish/subscribe 模型下，不同系统的取向差异极大，没有放之四海皆准的答案。要区分它们，问**两个问题**尤其有效：

> [!question] 区分消息系统的两个关键问题
> **问题 1：生产者发得比消费者处理得快会怎样？** 三种选择——
> 1. **丢弃消息**（drop）
> 2. **在队列里缓冲**（buffer）
> 3. **施加反压**（**反压 backpressure** / 流量控制，即阻塞生产者不许再发）
>
> Unix pipe 与 TCP 用的是反压：它们只有很小的固定大小缓冲，缓冲满了发送方阻塞，直到接收方取走数据（见 §8.1.2 网络拥塞与排队，p282）。
> 若选择缓冲，就必须追问：**队列变长时怎么办？** 放不进内存时是崩溃还是写盘？写盘之后这个磁盘访问又会怎样影响消息系统性能 [6]？
>
> **问题 2：节点崩溃或临时下线会不会丢消息？** 与数据库一样，持久性需要写盘与/或复制的组合（见 §Replication and Durability 边栏，p227），而这些都要成本。**如果你能容忍偶尔丢消息，同样的硬件上通常能换来更高的吞吐和更低的延迟。**

> [!note] 什么时候丢消息是可接受的？
> - **周期性指标 / 传感器读数**：偶尔丢一个数据点问题不大，因为很快会有新值送来。**但警告**：如果大量消息被丢弃，指标已经不对了这件事未必立刻可见 [7]。
> - **计数场景**：每条消息都是计数依据，**每条都不能丢**，丢一条计数器就永久错。

> [!tip] 本章要复现的批处理「强可靠性保证」
> 第 10 章批处理有个很好的性质：**失败任务自动重试，失败任务的部分输出自动丢弃**。于是最终输出与「从未发生故障」完全一样——这大大简化了编程模型。
> 本章后半段的任务是：**在流式语境下提供类似的保证**（见 §11.3.4 Fault Tolerance，p476）。

###### Direct messaging from producers to consumers（p442）

一批消息系统让生产者与消费者**直接网络通信**，不经中间节点：

| 系统 / 模式 | 传输 | 适用与取舍 |
|---|---|---|
| **UDP multicast** | UDP 组播 | 金融业股票行情等低延迟场景广泛使用 [8]。UDP 本身不可靠，靠**应用层协议**恢复丢包（生产者必须记住已发包，以便按需重传） |
| **ZeroMQ [9]、nanomsg** | TCP 或 IP 组播上的 pub/sub 库 | 「无代理」（brokerless）消息库，把 pub/sub 做成库嵌入应用 |
| **StatsD [10]、Brubeck [7]** | 不可靠 UDP | 从全网机器收集指标做监控。**注意**：StatsD 协议中计数器指标只在全部消息都收到时才正确，用 UDP 意味着指标至多是近似的 [11]（另见 §8.1.2 TCP 与 UDP 之争，p283） |
| **Webhooks [12]** | HTTP / RPC | 消费者在网络上暴露服务，生产者直接发 HTTP 或 RPC 请求推送消息（见 §REST 与 RPC 的数据流，p131）；本质是把一个服务的回调 URL 注册到另一个服务 |

> [!warning] 直连式消息系统的共同软肋
> 它们在自己的设计目标场景里工作良好，但**通常要求应用代码自己意识到消息可能丢失**。它们能容忍的故障相当有限：
> - 即使协议能检测并重传网络丢包，它们依然默认「生产者与消费者持续在线」。
> - 消费者离线时，会漏掉这段时间的消息；某些协议允许生产者重试失败的投递，但**如果生产者崩溃**，那个本该重试的消息缓冲也随之消失。

###### Message brokers（p442）

广泛使用的替代方案是经由 **message broker**（也叫 **message queue**）发消息：它本质上**是一种专门为处理消息流而优化的数据库** [13]，以服务器形式运行，生产者与消费者作为客户端连上来。生产者写消息进去，消费者读消息出来。

> [!abstract] 引入 broker 带来的四个性质变化
> 1. **客户端可以来去自如**（连接、断开、崩溃）而系统仍可容忍——因为数据被集中到了 broker 上。
> 2. **持久性问题从应用转移到了 broker**：由 broker 决定只放内存，还是（取决于配置）写盘以防崩溃丢失。
> 3. 面对慢消费者，broker 一般选择**无界排队**（unbounded queueing），而不是丢弃或反压——不过这也取决于配置。
> 4. 排队的一个推论是**消费者通常是异步的**：生产者发送消息通常只等 broker 确认「已缓冲」，并**不等它被消费者处理完**。投递到消费者发生在某个不确定的未来时刻——通常是零点几秒内，但如果积压了就可能晚得多。

###### Message brokers compared to databases（p443）

有些消息代理甚至能通过 **XA 或 JTA** 参与两阶段提交（见 §9.4.2 实践中的分布式事务，p360）。这让它们在性质上相当接近数据库，但仍有重要的实践差异：

| 维度 | 数据库 | 消息代理（传统 JMS/AMQP 风格） |
|---|---|---|
| **数据保留** | 通常保留到显式删除 | 消息被成功投递后**自动删除**，不适合长期存储 |
| **工作集假设** | 可以是任意大小 | 因为删得快，**默认队列很短**；若消费者慢导致大量消息缓冲（甚至内存放不下要落盘），单条消息处理变慢，**整体吞吐可能下降** [6] |
| **查找方式** | 二级索引、各种搜索手段 | 不支持任意查询，但支持**按模式订阅 topic 子集**（如通配）。机制不同，本质都是「客户端选择自己想了解的那部分数据」 |
| **变更可见性** | 查询结果是**某个时间点的快照**；之后别人写入改变了查询结果，先前的客户端不会知道自己的结果过期了（除非重新查询 / 轮询） | **不支持任意查询**，但会在数据变化（新消息到达）时**通知客户端** |

这就是消息代理的传统形象，被封装在 **JMS [14]** 与 **AMQP [15]** 标准里，并由 RabbitMQ、ActiveMQ、HornetQ、Qpid、TIBCO Enterprise Message Service、IBM MQ、Azure Service Bus、Google Cloud Pub/Sub [16] 等软件实现。

###### Multiple consumers（p444）

当多个消费者读同一个 topic 时，有两种主要模式（图 11-1）：

> [!info] 建议复习原书图表：第 444 页 - 图 11-1
> **(a) 负载均衡：topic 里的每条消息投递给消费者之一，多个消费者分担处理工作；(b) fan-out：每条消息投递给所有消费者。核心结论：这两种模式可以组合——多个消费组各自独立订阅同一个 topic，组内竞争、组间广播。**

- **Load balancing（负载均衡）**：每条消息只投递给**其中一个**消费者，broker 可以任意指派。适用于「消息处理昂贵、需要加机器并行处理」的场景。（AMQP 中多个客户端消费同一个 queue 即可实现负载均衡；JMS 里叫 **shared subscription**。）
- **Fan-out（扇出）**：每条消息投递给**所有**消费者。多个独立消费者各自「收听同一路广播」，互不影响——这正是「多个不同批处理作业读同一个输入文件」的流式对应物。（JMS 用 **topic subscription**，AMQP 用 **exchange bindings** 提供此能力。）

> [!note] 两种模式的组合
> 例如两个独立的消费组各自订阅同一个 topic：**每个组集体地收到所有消息**（组间 fan-out），**组内只有一个节点收到每条消息**（组内负载均衡）。像 Kafka 的 consumer group 就是这种结构。

###### Acknowledgments and redelivery（p445）

消费者随时可能崩溃，于是可能出现：broker 把消息投递给消费者，但消费者**从未处理**、或**只处理了一部分**就崩了。为保证消息不丢，消息代理使用 **确认（acknowledgment）**：客户端必须显式告诉 broker「这条处理完了」，broker 才能把它从队列里移除。

如果客户端连接被关闭或超时而 broker 没收到 ack，它就认为消息没被处理，**把这条消息再投递给另一个消费者**。（注意也可能出现：消息其实**已经完整处理了**，只是 ack 在网络上丢了。处理这种情况需要原子提交协议，见 §9.4.2，p360。）

> [!info] 建议复习原书图表：第 445 页 - 图 11-2
> **消费者 2 处理 m3 时崩溃，未确认的 m3 之后被重投给消费者 1，于是消费者 1 实际按 m4、m3、m5 的顺序处理。核心结论：即便 broker 本身尽力保序，「负载均衡 + 重投」的组合也不可避免地导致消息乱序。**

> [!warning] 保序在 AMQP/JMS 里是有条件的
> 即使消息代理在其他方面竭力保持消息顺序（**JMS 与 AMQP 标准都要求保序**），一旦叠加了负载均衡与重投递，**重排就必然发生**。
> - **规避办法**：给每个消费者一个独立队列（即不使用负载均衡特性）。
> - **什么时候不重要**：消息彼此完全独立时，乱序无所谓。
> - **什么时候致命**：消息之间存在**因果依赖**时——这正是本章后面（§11.3.2 时间推理、§11.3.3 流 join）会反复碰到的问题。

##### 11.1.2 Partitioned Logs（p446）

通过网络发一个包、或向网络服务发一个请求，通常是**瞬态操作**，不留永久痕迹。（虽然可以用抓包和日志记录下来，但我们通常不这么思考。）即便是把消息持久化写盘的消息代理，也会在投递后很快删掉——它们是围绕**瞬态消息的心智模型**构建的。

数据库与文件系统则取相反取向：写进去的一切通常被预期要**永久记录**，至少到有人显式删掉为止。

> [!abstract] 这个「心态差异」如何决定派生数据的做法
> 批处理的关键性质（第 10 章）是：**可以反复运行、随意试验处理步骤，而不会破坏输入**（输入只读）。
> AMQP/JMS 风格的消息做不到：**接收消息是破坏性的**——确认会导致消息从 broker 被删除，因此你不能「再跑一遍同一个消费者」并期望得到同样的结果；而且**新加入的消费者通常只能收到注册之后发出的消息**，之前的历史已经化为乌有。
> 对比文件与数据库：随时可以加一个新客户端，读任意久远之前写入的数据（只要没被显式覆盖或删除）。
>
> **那么，能不能做个混合体——把数据库的持久存储方式 + 消息的低延迟通知能力结合起来？这就是 log-based message broker 的出发点。**

###### Using logs for message storage（p446）

**日志**就是磁盘上的一段 append-only 记录序列。第 3 章在日志结构存储引擎与 **预写日志（WAL）** 的语境下讨论过它，第 5 章在复制的语境下也讨论过它。

同样的结构可以用来实现消息代理：生产者通过**追加到日志末尾**来发消息，消费者通过**顺序读日志**来收消息；消费者读到日志末尾后，就等待「有新消息追加」的通知。（Unix 的 `tail -f` 就是这么盯文件的。）

> [!info] 建议复习原书图表：第 447 页 - 图 11-3
> **生产者把消息追加到 topic 的各个「分区文件」末尾，消费者顺序读这些文件；方框中的数字就是消息 offset。核心结论：topic = 一组分区，每条消息在**分区内**有单调递增的 offset，**分区内全序、分区间无顺序保证**。**

- 为了把吞吐做到超过单块磁盘的上限，日志可以**分区**（按第 6 章意义上的 **分区**）：不同分区可落在不同机器上，每个分区成为一条独立的、可独立读写日志；一个 **topic** 则定义为「一组承载同类型消息的分区」。
- 在每个分区内部，broker 为每条消息分配**单调递增的序列号，即 offset**。这个序列号有意义的前提正是「分区是 append-only 的」 ⇒ **分区内消息全序；跨分区没有顺序保证**。

实现这一模型的系统：**Apache Kafka [17, 18]**、**Amazon Kinesis Streams [19]**、**Twitter 的 DistributedLog [20, 21]**。**Google Cloud Pub/Sub** 在架构上类似，但对外暴露的是 JMS 风格的 API 而不是日志抽象 [16]。

> [!tip] 「全写盘」并不等于慢
> 这些消息代理把所有消息都写盘，却仍能做到**每秒数百万条消息**的吞吐：办法是**跨机器分区**；同时通过**复制消息**获得容错 [22, 23]。这是和第 10 章 HDFS「 disks are sequential, sequential beats random」一脉相承的思路。

###### Logs compared to traditional messaging（p448）

日志式方案**天然支持 fan-out**：多个消费者可以彼此独立地读同一份日志而不互相影响——**读消息不会把它从日志里删掉**。

要做到负载均衡，broker 不逐条派发消息，而是**把整个分区指派给消费组里的某个节点**；该客户端随后以「直接的单线程方式」顺序消费所分配分区中的全部消息。这种**粗粒度**负载均衡有几个缺点：

> [!warning] 分区级负载均衡的三条代价（p448–449）
> 1. **并行度的上限是分区数**：共享一个 topic 消费工作的节点数，最多只能等于该 topic 的日志分区数，因为同一分区内的消息必须交给同一个节点。<sup>i</sup>
> 2. **队头阻塞（head-of-line blocking）**：如果某条消息处理很慢，它会**堵住该分区后续所有消息的处理**（见 §Describing Performance，p13）。
> 3. 单线程处理分区是推荐做法，想提高并行只能**增加分区数**（见下方脚注）。
>
> <sup>i</sup> 技术上可以让同一分区被两个消费者分担：一个只处理偶数 offset、另一个处理奇数 offset；也可以把处理摊到线程池上，但这会让 consumer offset 管理复杂化。**一般推荐单线程处理一个分区，想提高并行度就增加分区。**

> [!note] 选型对照：什么时候用 JMS/AMQP，什么时候用日志式
> | 场景特征 | 更适合 |
> |---|---|
> | 单条消息处理昂贵、希望**逐条并行**、顺序不太重要 | **JMS/AMQP 风格** broker（可以逐条负载均衡 + 单条 ack） |
> | **吞吐极高**、每条消息处理很快、**消息顺序很重要** | **基于日志的** broker |

###### Consumer offsets（p449）

顺序消费分区带来一个好处：**很容易判断哪些消息已处理**——所有 offset 小于当前 consumer offset 的消息都已处理，大于的都还没看过。于是 broker **不必为每一条消息追踪确认**，只需**周期性记录消费者 offset**。这种记账开销的减少，加上批处理与流水线化的机会，直接推高了日志式系统的吞吐。

> [!tip] consumer offset ≡ 单主数据库复制的「日志序列号」
> 这个 offset 与单主复制中常见的 **log sequence number** 极其相似（见 §5 建立新 follower，p155）。数据库复制里，LSN 让 follower 断连重连后能从断点继续、**不跳过任何写入**。
> 这里用的是完全相同的原理：**消息代理表现得像 leader 数据库，消费者像 follower。**
> 若某个消费者节点失败，消费组里另一个节点被指派接管它的分区，从**最后一次记录的 offset** 开始继续消费；如果消费者已处理了后续消息但还没来得及记录 offset，重启后这些消息会被**处理第二次**（这正是后面 §11.3.4 要解决的「重试导致重复」问题的源头）。

###### Disk space usage（p449）

如果只 append 不回收，磁盘迟早会被写满。做法是：**日志实际被切成若干 segment**，不时删除旧 segment 或把它们移到归档存储。（稍后会讨论一种更精巧的释放磁盘空间的办法，见第 12 章的日志压缩。）

这意味着：**慢消费者如果落后到它的 offset 指向的 segment 已被删除，它就会漏掉一部分消息**。换言之，日志实现的是一个**有界大小的缓冲区**，满了就丢弃旧消息——也就是所谓的**环形缓冲 / 环形队列（circular buffer / ring buffer）**。只不过这个缓冲在磁盘上，所以**可以相当大**。

> [!tip] 数量级估算：日志到底能缓冲多久？（p449）
> 写作本书时，一块典型大容量硬盘：容量 **6 TB**，顺序写吞吐 **150 MB/s**。以最快速度写消息，填满这块盘大约需要
> $$\frac{6 \times 10^{12}\ \text{B}}{150 \times 10^{6}\ \text{B/s}} \approx 4 \times 10^{4}\ \text{s} \approx 11\ \text{小时}$$
> 也就是说磁盘能缓冲 **11 小时**的消息量，之后开始覆写旧数据。**这个比例与你用多少块盘、多少台机器无关**（分子分母同时变大）。
> 实践中部署通常不会用满磁盘写带宽，因此日志一般能保留**几天到几周**的消息。

> [!abstract] 「始终写盘」带来的性能曲线差异
> **无论保留多久，日志型系统的吞吐基本恒定**——因为每条消息本来就要写盘 [18]。
> 对比「默认把消息放在内存里、只有队列变大才写盘」的消息系统：它们**队列短时很快，一开始落盘就明显变慢**，于是**吞吐取决于保留的历史量**。这是选型时容易被忽略的一条运维性质。

###### When consumers cannot keep up with producers（p450）

回到 §11.1.1 开头的三分法（丢弃 / 缓冲 / 反压）：**基于日志的做法属于「缓冲」，只不过缓冲很大但有固定大小（受可用磁盘空间限制）**。

- 如果消费者落后到所需消息比磁盘上保留的还旧，它就读不到那些消息 ⇒ broker 实际上是**丢弃了超出缓冲区容量的旧消息**。
- 可以**监控消费者落后日志头部的距离**（consumer lag），落后太多就告警。因为缓冲区很大，**运维人员有足够时间在「开始丢消息」之前修复慢消费者并让它追上**。

> [!tip] 日志式 broker 的运维优势（p450）
> - 即使某个消费者确实落后太多开始丢消息，**也只有那一个消费者受影响，不会破坏其他消费者的服务**。
> - 因此你可以**放心地用生产环境的日志做实验**（开发、测试、调试用途消费同一份日志），不必太担心影响生产服务。
> - 消费者被关闭或崩溃时，它就停止消耗资源——**唯一留下的东西是它的 consumer offset**。
> - 对比传统消息代理：你必须小心地**删掉那些消费者已下线的队列**，否则它们会继续白白堆积消息、抢占仍在活跃工作的消费者的内存。

###### Replaying old messages（p450）

前面已经指出：在 AMQP/JMS 风格 broker 中，处理并确认消息是**破坏性操作**（会导致消息从 broker 删除）；而在基于日志的 broker 中，消费消息更像**读文件**：只读操作，不改变日志。

除了消费者自身的输出外，处理的**唯一副作用就是 consumer offset 前移**。而 offset **掌握在消费者手里**，必要时可以随意操纵：举例来说，你可以**启动一个消费者副本，把它的 offset 设成「昨天的」位置，并把输出写到另一个地方**，从而重放最近一天的消息；**这个过程可以重复任意多次**，每次都能更换处理代码（修复 bug、试验新逻辑）。

> [!abstract] 这让流式处理重新靠近了批处理
> 可重放这一点使日志式消息系统**更像上一章的批处理**：派生数据通过一条**可重复的转换过程**与输入数据清晰分离。
> 它带来更多试验自由与更轻松的错误/缺陷恢复，因此成为**组织内集成数据流的优秀工具** [24]。

> [!question] 第 11.1 节自测
> 1. 第 10 章批处理隐含的假设是什么？为什么 MapReduce 的排序必须读完整份输入才能开始输出？
> 2. 现实中数据为什么是「无界」的？批处理被迫用什么方式把无界数据切成有界？（每天 / 每小时）
> 3. 从「每天处理一天数据」到「每秒处理一秒数据」再到「事件到达即处理」，延迟与代价如何变化？
> 4. 「stream」这个概念在本书之外还出现在哪些地方？（Unix stdin/stdout、惰性列表、FileInputStream、TCP、音视频）
> 5. event 的定义是什么？它为什么通常带一个 time-of-day clock 的 timestamp？这个 timestamp 有什么隐患？
> 6. 为什么「生产者写库 + 消费者轮询」在延迟要求变高时会变贵？轮询频率与「返回新事件的请求占比」是什么关系？
> 7. 关系数据库的 trigger 为什么不足以充当流式通知机制？
> 8. 区分消息系统的两个关键问题是什么？各自有哪三种/哪几种答案？
> 9. Unix pipe 与 TCP 使用三种策略中的哪一种？它们的缓冲区多大、满了会怎样？
> 10. 什么时候丢消息可以接受（周期性传感器读数）？什么时候绝对不行（计数）？大量丢包有什么隐蔽危害？
> 11. 直连式消息系统有哪四类代表（UDP multicast / ZeroMQ·nanomsg / StatsD·Brubeck / webhooks）？它们共同的软肋是什么？
> 12. message broker 的本质是什么？引入中间 broker 后，客户端的在线要求、持久性职责、排队策略、同步/异步语义分别发生什么变化？
> 13. 传统消息代理与数据库在数据保留、工作集假设、查找方式、变更可见性四个维度上的差异是什么？
> 14. load balancing 与 fan-out 的区别？JMS 与 AMQP 各自用什么机制实现它们？两种模式如何组合？
> 15. 为什么「ack + 重投递」与「负载均衡」叠加后消息必然乱序（图 11-2 的 m4、m3、m5）？如何规避？
> 16. AMQP/JMS 的「消费即删除」为什么让批处理式的「反复重试 experimented」不可能？
> 17. 什么是 log-based message broker？为什么分区内的 offset 能构成全序，而跨分区没有顺序保证？
> 18. Kafka / Kinesis / DistributedLog / Google Cloud Pub/Sub 的定位分别是什么？Pub/Sub 与前三者的 API 差异是什么？
> 19. 分区级负载均衡的三个缺点是什么（并行度上限、队头阻塞、offset 管理复杂化）？何时该选 JMS/AMQP 而非日志式？
> 20. consumer offset 与数据库复制里的 log sequence number 是什么关系？消费者节点失败后会发生什么？
> 21. 用 6 TB / 150 MB/s 估算磁盘能缓冲多久（≈11 小时）？为什么这个时间与盘数、机器数无关？
> 22. 日志式系统「吞吐恒定」，而「默认内存、队列大了才落盘」的系统吞吐随保留历史变化——为什么？
> 23. consumer lag 监控的意义是什么？为什么慢消费者只影响自己而不影响他人？传统 broker 在消费者下线后需要做什么清理？
> 24. 为什么说 consumer offset 「在消费者手里」使重放成为可能？这与批处理的「可重复转换」有何呼应？

#### 11.2 Databases and Streams（p451）

前面我们一直在比较消息代理与数据库。虽然在传统上它们被视为两个不同类别的工具，但我们看到：**基于日志的消息代理成功地把数据库的想法拿去用在了消息上**。我们也可以反过来：**把消息与流的想法拿去用在数据库上**。

> [!abstract] 关键观察：写数据库本身就是一个事件
> 我们说过，事件是「某时刻发生了什么事」的记录。这件事可以是用户动作（输入搜索词）、传感器读数，**但也可以是一次数据库写入**。
> 「某个东西被写进了数据库」这个事实，就是一个可以被捕获、存储、处理的事件。这个观察暗示：**数据库与流之间的联系远比「把日志物理存在磁盘上」深刻——它是根本性的**。

1. **复制日志**（见 §5 Implementation of Replication Logs，p158）就是**数据库写事件的流**：由 leader 处理事务时产生；follower 把这一串写应用到自己的副本上，从而得到同样准确的数据副本。复制日志中的事件描述「发生了哪些数据变更」。
2. **状态机复制原理**（见 §9.3.3 Total Order Broadcast，p348）指出：**如果每个事件代表一次数据库写，且每个副本以相同顺序处理相同事件，则所有副本最终收敛到相同的最终状态**（假定处理事件是确定性的）。——**这不过是事件流的又一个实例！**

本节先看清**异构数据系统**中会冒出来的那个麻烦，再看如何用「把事件流引入数据库」的思路解决它。

##### 11.2.1 Keeping Systems in Sync（p452）

本书反复论证：**没有任何单一系统能满足所有数据存储、查询与处理需求**。实践中，稍有规模的应用都要组合若干技术：OLTP 数据库服务用户请求 + 缓存加速常见请求 + 全文索引处理搜索 + 数据仓库做分析。**每个组件各自持有一份数据副本**，用各自为目标优化过的表示来存储。

同一份（或相关的）数据出现在多个地方，就必须**保持同步**：数据库里某项被更新，缓存、搜索索引、数据仓库里的副本也要更新。

- 数据仓库的同步通常由 **ETL** 完成（见 §Data Warehousing，p91）：取全量数据库副本 → 转换 → 批量加载。也就是一个**批处理过程**。类似地，§10.2.4（p411）讨论过搜索索引、推荐系统等派生数据如何用批处理创建。
- 如果周期性全量 dump 太慢，有时会改用 **dual writes（双写）**：应用代码在数据变更时**显式地**写每个系统——先写数据库，再更新搜索索引，再失效缓存（甚至并发执行这些写）。

> [!info] 建议复习原书图表：第 453 页 - 图 11-4
> **两个客户端并发更新同一个条目 X：client 1 设成 A，client 2 设成 B，都先写库再写索引；由于时序不巧，数据库里最终是 B，索引里最终是 A。核心结论：双写下，两个系统可能在你「没有任何错误发生」的情况下永久不一致——因为每个系统各有一个 leader，互不统属。**

> [!warning] 双写的两大致命问题
> **问题一：竞态（并发问题）。** 图 11-4 中数据库先看到 A 后看到 B（终值 B），搜索索引先看到 B 后看到 A（终值 A），两边顺序不同 ⇒ 永久不一致，**而整个过程没有任何报错**。除非你另外准备并发检测机制（例如 §5.4.4 讨论过的**版本向量**，p184），你甚至不会察觉发生过并发写——一个值只是静默地覆盖了另一个值。
> **问题二：部分失败（容错问题）。** 两次写中一次失败一次成功，效果同样是两系统不一致。要求「要么都成功、要么都失败」就是**原子提交问题**，解决起来代价高昂（见 §9.4.1 Atomic Commit and 2PC，p354）。

> [!question] 那出路在哪？
> 如果只有**一个**带单一 leader 的复制数据库，那么 leader 决定写顺序，副本之间用**状态机复制**就够了。但图 11-4 里并没有单一的 leader：数据库可能有 leader，搜索索引也可能有 leader，**但谁也不跟随谁**，所以冲突必然发生（参见 §5.3 Multi-Leader Replication，p168）。
> **如果真的只有一个 leader——比如数据库——并且我们能让搜索索引成为数据库的 follower，情况就会好得多。可是在实践中这可能做到吗？** 这就是 CDC 要回答的问题。

##### 11.2.2 Change Data Capture（p454）

问题在于：多数数据库的**复制日志**长期被认为是**数据库的内部实现细节，而不是公开 API**。客户端应当通过数据模型与查询语言来查询数据库，而不是去解析复制日志、从中抽取数据。

几十年来，许多数据库压根就**没有文档化的方式**获取写入它的变更日志。因此很难把数据库里发生的所有变更拿出来、复制到另一种存储技术（搜索索引、缓存、数据仓库）里。

> [!abstract] CDC 的定义
> **变更数据捕获（change data capture, CDC）**：观察写入数据库的所有数据变更，并把它们**提取成一种可以被复制到其他系统的形式**的过程。
> 尤其有意思的形态是：**变更在被写入的同时，作为一个流**立刻可用。

例如，捕获数据库里的变更，并**持续地**把同样的变更应用到搜索索引。如果变更日志**以相同的顺序**被应用，就可以期望搜索索引里的数据与数据库中的数据匹配。

> [!info] 建议复习原书图表：第 454 页 - 图 11-5
> **按数据被写入某个数据库的顺序取出变更，以同样的顺序把变更应用到其他系统（搜索索引、数据仓库等）。核心结论：所有派生数据系统只是「变更流的消费者」，顺序由源头的安全性保证，从而绕开了图 11-4 的双写竞态。**

###### Implementing change data capture（p454）

我们可以把这些日志的消费者称为**派生数据系统**（正如第 III 部分导论所述）：搜索索引与数据仓库里的数据，只是**通往记录系统（system of record）中数据的另一种视图**。CDC 是一种机制，确保对记录系统所做的所有变更也反映到派生系统里，使派生系统拥有准确的数据副本。

> [!tip] CDC 的实质：把源数据库变成 leader
> 本质上，**CDC 让一个数据库成为 leader**（被捕获变更的那个），**把其他系统变成 follower**。
> **基于日志的消息代理非常适合搬运来自源库的变更事件**，因为它**保持消息顺序**（从而避免了图 11-2 那种因「负载均衡 + 重投」造成的重排问题）。

实现手段有两条路线：

| 路线 | 做法 | 评价 |
|---|---|---|
| **数据库触发器** | 注册触发器观察数据表的所有变更，并把对应条目追加到一张 changelog 表（见 §Trigger-based replication，p161） | 往往比较**脆弱**，且有**显著的性能开销** |
| **解析复制日志** | 直接读底层 WAL / binlog / oplog | **更健壮**的做法，但也有挑战，例如**如何处理 schema 变更** |

> [!note] 工业界代表实现（p455）
> - **LinkedIn Databus [25]**、**Facebook Wormhole [26]**、**Yahoo! Sherpa [27]**：在大规模上实践这一思路。
> - **Bottled Water**：为 PostgreSQL 实现 CDC，使用一个「解码 write-ahead log」的 API [28]。
> - **Maxwell [29, 30]** 与 **Debezium [31]**：为 MySQL 做类似的事，方式是解析 **binlog**。
> - **Mongoriver [32, 33]**：读 MongoDB 的 **oplog**。
> - **GoldenGate [34, 35]**：为 Oracle 提供类似能力。

> [!warning] CDC 通常是异步的：收益与代价
> 与消息代理一样，CDC 通常是**异步**的：**记录系统在提交变更时并不等待它被消费者应用**。
> - **优点（运维）**：增加一个慢消费者**不会太影响记录系统**。
> - **缺点**：§5.2 Problems with Replication Lag（p161）讨论的**复制滞后问题全部适用**——包括「读到自己的写」（§5.2.1）等一致性异常。

###### Initial snapshot（p455）

如果你拥有**对数据库做过的全部变更的日志**，你就可以**重放日志重建整个数据库状态**。然而多数情况下：永久保留所有变更需要太多磁盘空间，重放也太耗时——所以**日志必须被截断**。

举例：要构建一个新的**全文索引**，需要整份数据库的完整拷贝——只应用「最近的变更日志」是不够的，因为它会漏掉那些**很久没更新过的条目**。因此，如果没有完整日志历史，就必须**从一个一致的快照开始**（见 §Setting Up New Followers，p155）。

**关键约束**：这个数据库快照必须**对应变更日志中一个已知的位置或 offset**，这样你才知道处理完快照之后该**从哪个点开始应用变更**。有些 CDC 工具把这个快照能力集成了进来，另一些则把它留成手工操作。

###### Log compaction（p456）

如果只能保留有限的日志历史，那么**每次要新增一个派生数据系统，都得走一遍快照流程**。幸运的是，**日志压缩（log compaction）**提供了一个好办法。

我们在 §Hash Indexes（p72）讨论日志结构存储引擎时见过它（图 3-2 有示例）。原理很简单：**存储引擎周期性查找具有相同 key 的日志记录，丢弃重复项，只保留每个 key 的最新更新**；这个压缩与合并过程在后台运行。

- 在日志结构存储引擎中，用一个**特殊的 null 值（墓碑，tombstone）**表示的更新意味着该 key 被删除，并在日志压缩时被移除。
- 只要一个 key 没有被覆写或删除，**它就永远留在日志里**。
- 因此，**压缩后日志所需的磁盘空间只取决于数据库当前的内容，而不是历史上发生过的写入次数**。同一个 key 被频繁覆写时，先前的值最终会被垃圾回收，只留最新值。

> [!tip] 把日志压缩用到消息代理与 CDC 上（p456）
> 如果 CDC 系统的设置满足「**每个变更都有一个主键**，且**对这个 key 的每次更新都替换该 key 的先前值**」，那么**只保留某个 key 最近的那次写**就足够了。
> 现在，每当你想重建某个派生数据系统（如搜索索引），你只需**从这个做过日志压缩的 topic 的 offset 0 启动一个新消费者，顺序扫过日志中所有消息**。日志保证包含数据库中**每个 key 的最新值**（也许还夹杂一些旧值）——也就是说，**你可以用它获得数据库内容的完整拷贝，而不必再去给 CDC 源库拍一次快照**。
>
> **Apache Kafka 支持这一日志压缩特性**。正如本章稍后会看到的，**这让消息代理可以用于持久化存储，而不只是瞬态消息**。

###### API support for change streams（p456）

越来越多的数据库开始**把变更流支持为一等接口**，而不是停留在「事后补丁式、逆向工程式」的 CDC 努力上：

| 系统 | 形态 |
|---|---|
| **RethinkDB [36]** | 允许**查询**订阅「当查询结果发生变化时的通知」 |
| **Firebase [37]、CouchDB [38]** | 基于 **change feed** 提供数据同步，并且这个 feed 也开放给应用 |
| **Meteor [39]** | 利用 **MongoDB oplog** 订阅数据变更并更新用户界面 |
| **VoltDB [40]** | 允许事务**持续地**以流的形式从数据库导出数据。它在关系数据模型里把一个输出流表示为一张**表**：事务可以向它插入元组，但**不能被查询**。流就是「已提交事务按提交顺序写入这张特殊表的元组日志」，外部消费者异步地消费这条日志并更新派生系统 |
| **Kafka Connect [41]** | 致力于把**各种**数据库系统的 CDC 工具与 Kafka 集成。变更事件一旦进了 Kafka，就既能用来更新搜索索引等派生系统，也能喂给本章稍后讨论的流处理系统 |

##### 11.2.3 Event Sourcing（p457）

这里讨论的思想与 **event sourcing（事件溯源）** 有若干相似之处——事件溯源是在**领域驱动设计（DDD）**社区里发展出来的技术 [42, 43, 44]。我们简要讨论它，因为它包含一些对流式系统有用且相关的想法。

与 CDC 类似，事件溯源也**把对应用状态的所有变更存为变更事件日志**。最大的区别在于**抽象层次**不同：

> [!abstract] CDC 与事件溯源的对照
> | | **Change Data Capture** | **Event Sourcing** |
> |---|---|---|
> | 应用如何使用数据 | 以**可变**方式使用数据库，随意更新与删除记录 | 应用逻辑**显式建立在写入事件日志的不可变事件之上**；事件存储是 **append-only**，更新与删除被**劝阻或禁止** |
> | 变更日志从何而来 | 在**底层**从数据库抽取（例如解析复制日志）——这保证了**抽取出的写顺序与实际写入顺序一致**，从而避免图 11-4 的竞态 | 在**应用层**显式产生 |
> | 事件表达什么 | 底层**状态变更**的机制 | 应用层面「**发生了什么事**」；事件被设计成反映业务语义，而非底层变更 |
> | 写方知情吗 | **不需要**知道 CDC 正在发生 | 必须在知情的前提下按这种方式构造应用 |

> [!note] 事件溯源的数据建模价值
> 从应用视角看，把用户动作记录成**不可变事件**往往比「把这些动作对一个可变数据库的影响」记录成表格行更有意义。事件溯源：
> - 让应用**随时间演化更容易**；
> - 便于**调试**——事后更容易理解「为什么发生了这件事」；
> - **防住应用 bug**（见 §Advantages of immutable events，p460）。
>
> 例：存下事件「**学生取消了选课**」以中立方式清晰表达了一个动作的意图；而副作用式的表述「从注册表删了一条、往学生反馈表加了一条取消原因」则把「数据将来怎么用」的假设硬编码了进去。若之后引入新功能（例如「名额提供给等待队列的下一个人」），事件溯源允许把这个新副作用**轻松地挂到既有事件之后**。
>
> 相关参照：**chronicle 数据模型 [45]**；事件日志与星型模型里的 **fact table** 也有相似之处（见 §Stars and Snowflakes，p93）。
> 专门的数据库如 **Event Store [46]** 支持这种风格的应用，但一般而言该方法**独立于任何具体工具**——普通数据库或基于日志的消息代理也可以用来构建这种风格的应用。

###### Deriving current state from the event log（p458）

**单纯的 event log 并不好用**，因为用户通常想看到的是系统的**当前状态**，而不是修改史。例如在购物网站上，用户期望看到的是**购物车当前的内容**，而不是「他曾经对该购物车做过的所有变更的 append-only 列表」。

因此，使用事件溯源的应用必须做一次转换：**把事件日志（代表写入系统的数据）转换成适合展示给用户的应用状态**（即「数据如何从系统中被读出」的方式 [47]）。这个转换**可以使用任意逻辑，但必须是确定性的**，这样你再跑一次就能从同一个事件日志推导出同样的应用状态。

与 CDC 一样，重放事件日志可以重建系统当前状态；**但日志压缩必须区别处理**：

> [!warning] 为什么事件溯源不能像 CDC 那样做日志压缩（p458）
> - **CDC**：一条记录更新事件通常**包含记录的完整新版本**，所以某个主键的当前值**完全由该主键最近的那条事件决定**，日志压缩可以丢弃同一 key 的旧事件。
> - **事件溯源**：事件建模在更高层次——一个事件通常表达**用户动作的意图**，而不是作为动作结果发生的**状态更新机制**。这种情况下，**后续事件通常并不覆盖先前事件**，因此你需要**完整的事件历史**才能重建最终状态。**日志压缩不能以同样的方式进行。**
>
> 实践上使用事件溯源的应用通常会有某种机制**存储快照**（从事件日志派生出的当前状态），以免反复重处理整份日志。但这**只是性能优化**（加快读取与崩溃恢复）；**设计意图是系统能够永久保存所有原始事件，并在需要时重处理完整事件日志**。这个假设在什么程度上站得住，见 §Limitations of immutability（p463）。

###### Commands and events（p459）

事件溯源的哲学**谨慎地区分 events 与 commands** [48]：

> [!tip] command → event 的转化
> 1. 来自用户的请求到达时，它**最初是一条 command**：此刻它**仍然可能失败**（例如某个完整性条件被违反）。
> 2. 应用必须先验证「自己能执行这条命令」。若验证成功、命令被接受，**它就变成一条 event**——**持久且不可变**。
>
> 例：用户尝试注册某个用户名、或预订飞机/剧院某个座位时，应用需要检查用户名或座位是否已被占用（§9.4.3 Fault-Tolerant Consensus，p364 讨论过同一例子）。检查通过后，应用就可以生成一条事件，表明「某用户名被某 user ID 注册了」或「某座位被某客户预订了」。

> [!warning] 为什么「校验必须在写入之前」
> **事件一旦生成，它就成为事实。** 即使客户后来改变主意或取消预订，「他曾经持有某座位的预订」这个事实依然成立；改变或取消是**后来追加的独立事件**。
> **事件流的消费者不允许拒绝一个事件**：当消费者看到它时，它已经是日志中不可变的一部分，而且**可能已经被其他消费者看过了**。因此，**对 command 的任何校验都必须同步地、在它变成 event 之前完成**——例如用一个**可串行化事务原子地校验命令并发布事件**。
> **另一种做法**：把用户的订座请求拆成**两条事件**——先是 tentative reservation（暂定预订），再在校验通过后发一条独立的 **confirmation event**（见 §9.3.3 Implementing linearizable storage using total order broadcast，p350）。这种拆分**允许校验放进一个异步过程里完成**。

##### 11.2.4 State, Streams, and Immutability（p459）

第 10 章我们看到，**批处理受益于输入文件的不变性**，所以你可以在既有输入文件上跑试验性的处理作业而不怕损坏它们。**正是这个「不变性」原则让事件溯源与 CDC 如此强大。**

但我们通常把数据库理解为「存储应用的**当前状态**」——这种表示为读优化，通常是服务查询最方便的形式。而**状态的本质就是它会变化**，于是数据库支持更新与删除，不止插入。**这跟不变性怎么共存？**

> [!abstract] 可变状态与不可变事件日志：一枚硬币的两面
> 每当存在会变化的状态，这个状态就是「随时间改变它的那些事件」的**结果**：
> | 状态 | 产生它的事件序列 |
> |---|---|
> | 当前可售座位列表 | 你处理过的所有预订 |
> | 当前账户余额 | 该账户上的所有贷记与借记 |
> | Web 服务器响应时间图 | 所有发生过的 web 请求各自响应时间的**聚合** |
>
> **无论状态怎么变，总有一条导致这些变化的事件序列存在。即便事情被做了又撤销，「这些事件发生过」这一事实依然成立。**
> 关键思想是：**可变状态**与**不可变事件的 append-only 日志并不互相矛盾——它们是同一枚硬币的两面。所有变更组成的日志，即 changelog，就是状态随时间的演化。**

> [!info] 建议复习原书图表：第 460 页 - 图 11-6
> **当前应用状态与事件流的关系。核心结论（数学类比）：应用状态 = 事件流对时间的积分；变更流 = 状态对时间的微分 [49, 50, 51]。（类比是有局限的——例如状态对时间的二阶导数似乎没什么意义。）**

> [!tip] Pat Helland 的名言（p460）
> > 事务日志记录了对数据库所做的所有变更。高速追加是改变日志的唯一方式。从这个角度看，数据库的内容只是日志里最新记录值的一层缓存。**真相是日志。数据库是日志的一个子集的缓存**——而这个被缓存的子集恰好就是日志中每条记录与每个索引的最新值。 [52]
>
> 如果你**持久地**存储 changelog，效果就是让**状态变得可复现**。把事件日志当作你的记录系统、把任何可变状态当作从它派生出来的东西，**追踪数据在系统中的流动就会变得容易得多**。
> 而 **日志压缩**（§Log compaction，p456）正是**弥合日志与数据库状态之间差异**的一种手段：只保留每条记录的最新版本，丢弃被覆写的版本。

###### Advantages of immutable events（p460）

数据库里的不可变性是个**古老的想法**。会计使用不可变性已有数百年：发生一笔交易，就被记录进一本 **append-only 的分类账**，它本质上就是描述**金钱、货物或服务易手**的事件日志；而利润表、资产负债表这类账户，则是通过对分类账中的交易加总派生出来的 [53]。

> [!note] 会计的纠错方式值得每个工程师学习
> 如果记错了账，会计**不会去擦除或修改分类账里那条错误交易**，而是**再追加一笔能补偿该错误的交易**（例如把错误扣款退款回去）。那条错误的交易会永远留在分类账里，因为**它对审计很重要**。如果从错误分类账派生出的错误数字已经对外发布了，那么**下一个会计期间的数字里就包含一笔更正**——这在会计里完全是正常的 [54]。

- 这种**可审计性**在金融系统里尤其重要，但对许多不受如此严格监管的系统同样有益。正如 §10.2.4 批处理输出哲学（p413）所述：**如果你意外部署了向数据库写入坏数据的有 bug 代码，当代码能够破坏性地覆写数据时，恢复会困难得多**；而有了 append-only 的不可变事件日志，**诊断发生了什么、并从问题中恢复都要容易得多**。
- **不可变事件还比当前状态捕获了更多信息**。例如购物网站上客户先把一件商品加入购物车、又把它移除了：从订单履行的角度看，第二个事件抵消了第一个；**但从分析角度看，「客户考虑过某件商品却最终放弃」是有价值的信号**（也许他将来会买，也许他找到了替代品）。这些信息记录在事件日志里，**但在「从购物车移除即删除」的数据库中就丢失了** [42]。

###### Deriving several views from the same event log（p461）

更进一步：**把可变状态与不可变事件日志分离**，你就可以**从同一份事件日志派生出若干不同的、面向读的表示**。这与「一个流有多个消费者」完全一样（图 11-5）：

- **Druid**：分析型数据库，直接用这种方式从 Kafka 摄取 [55]；
- **Pistachio**：把 Kafka 当作 commit log 使用的分布式键值存储 [56]；
- **Kafka Connect sinks**：把数据从 Kafka 导出到各种不同的数据库与索引 [41]。

> [!abstract] 三个由此得到的架构红利
> 1. **易演进**：**显式地保留「从事件日志到数据库」的转换步骤**，使应用随时间演化更容易——想引入一种「以新方式呈现既有数据」的新功能时，可以用事件日志为新功能构建一个**独立的读优化视图**，让它**与既有系统并肩运行**而不必修改既有系统。新旧系统并行运行，往往比在一个既有系统里执行复杂的 schema 迁移更容易；等旧系统不再需要时，**直接关掉并回收资源**即可 [47, 57]。
> 2. **CQRS**：如果不必操心数据将来怎么被查询与访问，**存储数据通常相当直白**——schema 设计、索引与存储引擎中的大量复杂性，都是「想支持特定查询与访问模式」的结果（见第 3 章）。因此，**把「写入的形式」与「读取的形式」分离、并允许多种不同的读视图**，能带来很大灵活性。这个想法有时被称为 **CQRS（command query responsibility segregation，命令查询职责分离）** [42, 58, 59]。
> 3. **消解规范化之争**：传统的数据库与 schema 设计建立在「数据必须以它将被查询的形式写入」这个**谬误**之上。如果你能把数据从**写优化的事件日志**翻译成**读优化的应用状态**，那么关于**规范化与反规范化**的争论（见 §Many-to-One and Many-to-Many Relationships，p33）就基本无关紧要了——在读优化视图里做反规范化完全合理，**因为翻译过程本身就是让你保持它与事件日志一致的机制**。
>
> 例子：§Describing Load（p11）讨论的 **Twitter 主页时间线**（你所关注的人最近发的推文缓存，像一个邮箱）就是另一种**读优化状态**：它高度反规范化（你的推文在所有关注者的时间线里各有一份拷贝），但 **fan-out service** 让这份重复状态与新推文、新关注关系保持同步，使重复变得可控。

###### Concurrency control（p462）

> [!warning] 事件溯源与 CDC 的最大缺点
> **事件日志的消费者通常是异步的**，因此有可能出现：用户向日志写入，然后从「由日志派生的视图」读取，却发现自己的写**还没反映到读视图里**。这就是 §5.2.1 **Reading Your Own Writes**（p162）讨论过的问题及其潜在解法。
> - **解法一**：把读视图的更新与「向日志追加事件」**同步地**一起做。这需要一个事务把两次写组合成原子单元，因此要么事件日志与读视图放在**同一存储系统**里，要么就需要**跨不同系统的分布式事务**。
> - **解法二**：使用 §9.3.3 Implementing linearizable storage using total order broadcast（p350）讨论的办法。

> [!tip] 另一方面：单一写入点简化了并发控制
> 从事件日志派生当前状态，反过来也**简化了并发控制的某些方面**。需要**多对象事务**（见 §Single-Object and Multi-Object Operations，p228）的一个主要动因是：**单个用户动作需要改动多个不同地方的数据**。
> 有了事件溯源，你可以把事件设计成**对用户动作的自包含描述**，于是这个用户动作**只需要在「一个地方」写一次**——即把事件追加到日志——这很容易做到原子。
> 更进一步：如果**事件日志与应用状态以相同方式分区**（例如处理 partition 3 中某客户的事件只需更新应用状态的 partition 3），那么**一个朴素的单线程日志消费者根本不需要写并发控制**——从构造上看，它一次只处理一个事件（另参见 §Actual Serial Execution，p252）。**日志通过定义分区内的事件串行顺序，消除了并发带来的非确定性** [24]。
> （如果一条事件触及多个状态分区，就需要多一点工作——这留到第 12 章讨论。）

###### Limitations of immutability（p463）

许多**不使用事件溯源模型**的系统依然依赖不变性：各种数据库内部使用**不可变数据结构或多版本数据**来支持**时间点快照**（见 §Indexes and snapshot isolation，p241）；版本控制系统如 **Git、Mercurial、Fossil** 也依赖不可变数据来保存文件的版本历史。

**那么，「永久保留所有变更的不可变历史」究竟在多大程度上可行？** 答案取决于**数据集的 churn（变动率）**：

| 负载类型 | 可行性 |
|---|---|
| 主要以追加为主、很少更新或删除的工作负载 | **容易**做成不可变 |
| 在相对小的数据集上有很高的更新/删除率 | 不可变历史可能**大到不可接受**，**碎片化**会成为问题，**压缩与垃圾回收的性能对运维鲁棒性至关重要** [60, 61] |

> [!warning] 什么时候你必须「删掉」数据
> 除了性能原因，还有些情形**出于管理原因必须删除数据**，尽管一切都宣称不可变：
> - **隐私法规**可能要求在用户注销后删除其个人信息；
> - **数据保护立法**可能要求删除错误的信息；
> - **敏感信息意外泄露**需要被控制。
>
> 在这些情形下，**仅仅追加一条「先前数据应视为已删除」的事件是不够的**——你其实想要**重写历史，假装那些数据从来没被写过**。例如 **Datomic** 把这个特性叫作 **excision** [62]，版本控制系统 **Fossil** 有一个类似概念叫 **shunning** [63]。
>
> **真正删除数据意外地困难** [64]，因为拷贝可能存在于很多地方：存储引擎、文件系统与 SSD 常常**写到新位置而不是原地覆写** [52]，而备份往往**刻意做成不可变**以防止意外删除或损坏。所以，删除更多的是一种「**让数据更难被取得**」，而不是「**让数据不可能被取得**」。尽管如此，有时候你还是必须尽力尝试，见 §12.4 Legislation and self-regulation（p542）。

> [!question] 第 11.2 节自测
> 1. 为什么说写数据库这件事本身也是一个「事件」？复制日志与状态机复制分别对应事件流的哪个实例？
> 2. 保持异构系统同步的传统做法有哪两种（ETL 全量 / 双写）？各自的痛点是什么？
> 3. 图 11-4 的双写竞态是怎么产生的？为什么说「没有任何错误发生」却已经永久不一致了？
> 4. 除了竞态，双写还有什么问题？把它变成原子提交的代价是什么？
> 5. 为什么单一 leader 能让状态机复制生效？图 11-4 缺少的是什么？
> 6. CDC 的定义是什么？为什么「以流的形式即时可用」最有价值？
> 7. 为什么多年来难以把数据库变更复制到别的系统？根源是什么（复制日志被当成内部实现细节）？
> 8. 图 11-5 说明了什么？为什么「基于日志的消息代理」特别适合传输变更事件（对比图 11-2）？
> 9. 实现 CDC 有哪两条路线？各自的优缺点是什么？
> 10. 工业界代表工具有哪些（Databus / Wormhole / Sherpa / Bottled Water / Maxwell / Debezium / Mongoriver / GoldenGate）？它们分别针对什么数据库？
> 11. CDC 为什么通常是异步的？优点与随之而来的复制滞后问题分别是什么？
> 12. 为什么重建全文索引需要一开始就拍快照？快照与日志 offset 的对应关系为什么必须明确？
> 13. 日志压缩的原理是什么（墓碑、去重、只留最新）？为什么压缩后磁盘空间只取决于当前内容？
> 14. 「同 key 更新 = 新值替换旧值」这个前提如何使 CDC + 日志压缩可以替代快照？Kafka 在其中扮演什么角色？
> 15. 把变更流作为一等接口的产品有哪些（RethinkDB / Firebase / CouchDB / Meteor / VoltDB / Kafka Connect）？VoltDB 的做法特殊在哪？
> 16. CDC 与事件溯源在抽象层次上的三点差异是什么？为什么说事件溯源需要在应用层知情的情况下构造？
> 17. 为什么说事件溯源便于演化与调试？举「学生取消选课」的例子说明。
> 18. 为什么事件溯源通常无法像 CDC 那样做日志压缩（意图 vs 完整新版本）？快照扮演什么角色？
> 19. command 与 event 的区别是什么？为什么消费者不能拒绝事件？如何把校验变成异步（暂定预订 + 确认事件）？
> 20. 「状态是事件随时间的积分，变更流是状态对时间的微分」这个比喻是什么含义？它有什么局限？Pat Helland 怎么说「真相是日志」？
> 21. 会计的不可变账本如何纠错？这对软件系统的可恢复性有什么启示？
> 22. 不可变事件比当前状态多捕获了什么信息（购物车加购又移除的例子）？
> 23. 从同一份日志派生多个视图带来哪三个红利（演进 / CQRS / 规范化之争消失）？Twitter 时间线属于哪一类？
> 24. 事件溯源最大的并发控制缺点是什么？两种解法分别是什么？为什么说单线程消费 + 同构分区可以免除写并发控制？
> 25. 不可变性在什么情况下不可行（高更新率小数据集）？什么时候必须真正删除数据（excision / shunning）？为什么真正删除很难？

#### 11.3 Processing Streams（p464）

到目前为止本章讨论了两件事：**流从哪来**（用户活动事件、传感器、写入数据库的操作），以及**流如何传输**（直接消息传递、经由消息代理、以及在事件日志中）。剩下的问题是：**你拿到流之后能用它做什么——也就是处理它**。大致**三个选项**：

1. **写进存储系统**：把事件里的数据写到数据库、缓存、搜索索引或类似存储里，之后由其他客户端查询。正如**图 11-5** 所示，这是「让某个数据库与系统其他部分发生的变更保持同步」的好办法——**尤其是在「流消费者是该数据库唯一的写入者」时**。写存储系统是 §10.2.4 批处理输出（p411）的流式对应物。
2. **推给用户**：例如发邮件告警或推送通知，或者把事件流到一个**实时仪表盘**上做可视化。这种情况下，**人**是流的最终消费者。
3. **处理一到多个输入流，产出一到多个输出流**。流可能穿过由若干个这样的处理阶段组成的管道，之后才最终到达某个输出端（即上面的选项 1 或 2）。

本章余下部分讨论**选项 3**：处理流以产生其他派生流。**一段处理流的代码被称为 operator（算子）或 job（作业）**。它与第 10 章讨论过的 **Unix 进程与 MapReduce 作业**关系密切，数据流模式也相似：**流处理器以只读方式消费输入流，以 append-only 方式把输出写到别的地方**。

分区与并行化的模式也和 MapReduce 及第 10 章的 **dataflow 引擎**非常相似，此处不再重复；基本的 map 类操作（转换记录、过滤记录）也同样适用。

> [!warning] 与批作业唯一的关键差别：流永不结束
> 这个差别带来许多后果：
> - 正如本章开头所说，在**无界数据集上排序没有意义**，因此 **sort-merge join**（见 §10.2.2 Reduce-Side Joins and Grouping，p403）**无法使用**。
> - **容错机制也必须随之改变**：一个只运行了几分钟的批处理作业，失败任务**直接从头重跑即可**；但一个已经运行了**数年**的流作业，崩溃后从最初重来**可能根本不是一个可接受的选择**。

##### 11.3.1 Uses of Stream Processing（p465）

流处理长期用于**监控**目的：组织希望在某些事情发生时被告警。例如：

| 领域 | 具体形态 |
|---|---|
| **欺诈检测** | 判断信用卡的使用模式是否出现了意外变化，若很可能被盗则冻结卡片 |
| **交易系统** | 检查金融市场的价格变动，并按既定规则执行交易 |
| **制造系统** | 监控工厂中机器的状态，发生故障时快速定位问题 |
| **军事情报系统** | 追踪潜在对手的活动，出现进攻迹象时发出警报 |

这类应用需要相当复杂的**模式匹配**与**相关性分析**。不过随着时间推移，流处理的其他用途也出现了。本节简要对比这些应用。

###### Complex event processing（p465）

**复杂事件处理（CEP）** 是 1990 年代为分析事件流而发展出来的一种方法，特别针对「需要在流中搜索特定事件模式」的应用 [65, 66]。**正如正则表达式允许你在字符串中搜索某种字符模式，CEP 允许你指定规则来搜索流中的某种事件模式。**

- CEP 系统通常使用**高级声明式查询语言**（如类 SQL 的语言）或**图形化用户界面**，来描述应当被检测的事件模式。这些查询被提交给一个处理引擎，引擎消费输入流，**在内部维护一个执行所需匹配的状态机**。当找到匹配时，引擎发出一个 **complex event**（复杂事件，CEP 因此得名），带上被检测到的事件模式的细节 [67]。
- **查询与数据的关系被反转了**：通常数据库持久地存储数据、并把查询当作**瞬态**的——查询来了就搜索匹配的数据，完成后就把查询忘掉。而 CEP 引擎**反转了这两个角色**：**查询被长期存储，输入流中的事件持续地从它们身边流过，去寻找与之匹配的那个查询** [68]。

> [!note] CEP 的实现（p465–466）
> **Esper [69]**、**IBM InfoSphere Streams [70]**、**Apama**、**TIBCO StreamBase**、**SQLstream**。
> 像 **Samza** 这样的分布式流处理器也正在获得用于「对流做声明式查询」的 SQL 支持 [71]。

###### Stream analytics（p466）

另一个使用流处理的领域是**在流上做分析**。CEP 与流分析之间的边界是模糊的，但**一般规律**是：分析往往**不太关心找出特定的事件序列**，而更偏向**对大量事件做聚合与统计指标**，例如：

- 测量某类事件的**速率**（每单位时间发生多少次）；
- 计算某个值在某段时间上的**滚动平均值**（rolling average）；
- 把**当前统计量与先前的时间区间做比较**（例如检测趋势，或对「与上周同一时段相比异常偏高/偏低」的指标告警）。

这类统计通常在**固定时间间隔**上计算，例如你可能想知道「某服务**过去 5 分钟**内每秒的平均查询数，以及这段时间里响应时间的 **99 百分位**」。在几分钟上取平均能抹平逐秒之间无关紧要的波动，同时仍能及时反映流量模式的变化。**聚合所跨越的这个时间间隔被称为窗口（window）**，我们将在 §11.3.2 Reasoning About Time（p468）中详述。

> [!tip] 概率算法只是优化——流处理本身并不「天生近似」
> 流分析系统有时使用**概率算法**：用于集合成员判定的 **Bloom filter**（见 §Performance optimizations，p79）、用于基数估计的 **HyperLogLog** [72]、以及各种**百分位估计算法**（见 §Percentiles in Practice，p16）。概率算法产出近似结果，但优点是**在流处理器里需要的内存显著更少**。
> 这种近似算法的使用，有时会让人以为**流处理系统天生就是有损而不精确的——这是错的**：流处理本身没有任何内在的近似性，概率算法**只是一种优化** [73]。
>
> 面向分析的开源分布式流处理框架：**Apache Storm、Spark Streaming、Flink、Concord、Samza、Kafka Streams** [74]；托管服务包括 **Google Cloud Dataflow** 与 **Azure Stream Analytics**。

###### Maintaining materialized views（p467）

§11.2 Databases and Streams（p451）中我们看到：数据库的变更流可被用来让缓存、搜索索引、数据仓库等派生系统与源数据库保持同步。这些例子可以视作**维护物化视图**（见 §Aggregation: Data Cubes and Materialized Views，p101）的**具体案例**：派生出某个数据集的另一种视图以便高效查询，并在底层数据变化时更新该视图 [50]。

> [!abstract] 物化视图 vs 流分析的窗口假设：一个关键差别
> - 类似地，在**事件溯源**中，应用状态是通过**应用事件日志**来维护的；此处的**应用状态也是一种物化视图**。
> - 与流分析场景不同，**只考虑某个时间窗口内的事件通常是不够的**：构建物化视图可能需要**任意长时间跨度内的所有事件**（除了那些可能被日志压缩丢弃的过期事件，见 §Log compaction，p456）。**实际上，你需要一个一路延伸回「时间起点」的窗口。**
> - 原则上任何流处理器都能用于物化视图维护，尽管「永久保留事件」这一点**与某些面向分析的框架「主要操作有限时长窗口」的假设相抵触**。**Samza** 与 **Kafka Streams** 支持这种用法，它们正是构建在 Kafka 对日志压缩的支持之上 [75]。

###### Search on streams（p467）

除了 CEP（搜索由多个事件组成的模式）之外，有时也需要**基于复杂条件搜索单个事件**，例如全文检索式查询。

- 例如**媒体监测服务**订阅新闻机构的新闻文章与广播 feed，搜索提到某家公司、某个产品或某个感兴趣话题的新闻；做法是**事先构造好一个搜索查询**，然后持续地拿新闻条目流去匹配这个查询。
- 一些网站也有类似功能：例如房地产网站的用户可以要求「每当有符合其搜索条件的新房源上市时收到通知」。**Elasticsearch 的 percolator 特性** [76] 就是实现这种流搜索的一个选项。

> [!note] 搜索的处理方向被彻底倒了个（p467）
> **传统搜索引擎**先把文档建索引，再在索引上运行查询。而在流上搜索则**把处理彻底颠倒了过来：查询被存储起来，文档从查询旁边流过**——和 CEP 如出一辙。
> 最简单的情形是把每个文档拿去对每个查询做一次测试，但在查询数量很大时这会很慢。优化办法是**同时给查询也建索引**，从而收窄「可能匹配」的查询集合 [77]。

###### Message passing and RPC（p468）

§Message-Passing Dataflow（p136）讨论过消息传递系统作为 **RPC 的替代**——即作为服务之间通信的机制（例如 actor model 里使用的那样）。虽然这些系统同样建立在消息与事件之上，**但我们通常不把它们视为流处理器**：

| 维度 | Actor 框架 | 流处理 |
|---|---|---|
| **首要定位** | 管理**并发**与**分布式执行**的模块间通信机制 | 首要是一种**数据管理技术** |
| **通信性质** | actor 之间的通信常常是**瞬态的、一对一**的 | 事件日志是**持久的、多订阅者**的 |
| **拓扑** | actor 可以**以任意方式**通信（包括**循环**的请求/响应模式） | 流处理器通常被组织成**无环管道**：每条流都是某个特定作业的输出，派生自一组定义良好的输入流 |

> [!info] 但两者之间存在交叉地带（p468）
> - **Apache Storm** 有一个叫 **distributed RPC** 的特性：允许用户查询被分派给一组「同时也在处理事件流」的节点；这些查询与来自输入流的事件**交织**在一起，结果可以被聚合并回送给用户 [78]。（另见 §12.2 Multi-partition data processing，p514。）
> - **用 actor 框架来处理流也是可能的**。然而许多这类框架**在发生崩溃时并不保证消息投递**，因此除非你另行实现重试逻辑，这种处理**并不是容错的**。

> [!question] 第 11.3 节引入与 11.3.1 自测
> 1. 拿到流之后可以做什么？三个选项分别是什么（写入存储 / 推送给人 / 生成派生流）？
> 2. 为什么说「写存储」尤其适合在「流消费者是该库唯一写入者」时使用？它对应批处理的哪一节？
> 3. 处理流的代码叫什么（operator / job）？它与 Unix 进程、MapReduce 作业的数据流模式有何共同点（只读输入、append-only 输出）？
> 4. 为什么无界数据集上排序没有意义？由此哪种 join 用不了？
> 5. 为什么「跑了几分钟的批作业可以重跑」而「跑了几年的流作业不可以」？
> 6. 流处理在监控领域的四个典型例子是什么？（欺诈 / 交易 / 制造 / 军情）
> 7. CEP 的核心类比是什么（正则表达式 vs 事件模式）？为什么它内部要维护状态机？
> 8. CEP 如何反转了「查询与数据」的角色？与常规数据库的对比是什么？
> 9. CEP 的代表实现有哪些（Esper / InfoSphere Streams / Apama / StreamBase / SQLstream / Samza 的 SQL 支持）？
> 10. 流分析与 CEP 的分界线在哪里（聚合统计 vs 事件序列匹配）？典型的三类统计是什么？
> 11. 窗口（window）为什么存在？举例说明「过去 5 分钟平均 QPS + 99 百分位响应时间」。
> 12. 为什么概率算法（Bloom filter / HyperLogLog）只是优化？「流处理天生近似」这个说法错在哪？
> 13. 流运维物化视图与事件溯源中的「应用状态」是什么关系？为什么说这里需要「延伸到时间起点」的窗口？
> 14. 为什么「永久保留事件」与面向分析的框架假设相抵触？Samza / Kafka Streams 依靠什么能力支持这种用法？
> 15. 流上搜索如何反转传统搜索引擎的做法（存储查询、让文档流过）？如何避免「每个文档试每个查询」的开销？
> 16. Elasticsearch 的 percolator 用来解决什么问题？举媒体监测、房地产新房源两个例子。
> 17. 为什么通常不把 actor 框架看成流处理器？从定位、通信性质、拓扑三个维度说明。
> 18. Storm 的 distributed RPC 处于什么交叉地带？用 actor 框架处理流时的容错短板是什么？

##### 11.3.2 Reasoning About Time（p468）

流处理器常常需要**与时间打交道**，尤其是被用于分析目的时——这类用途频繁使用「**最近五分钟的平均值**」这样的时间窗口。看起来「最近五分钟」的含义应当**毫不含糊、清楚明白**，但不幸的是，**这个概念出人意料地棘手**。

> [!abstract] 批处理的时间观 vs 许多流框架的时间观
> - **批处理**里，处理任务快速「嘎吱嘎吱」地碾过一大堆历史事件。如果需要按时间切分，批处理必须去看**嵌入在每个事件里的那个时间戳**。去看跑批处理那台机器的**系统时钟毫无意义**，因为**进程的运行时刻与事件实际发生的时刻毫无关系**。
> 一个批处理进程可能在几分钟内读完**一整年**的历史事件；多数情况下，你关心的那条时间线是**那一年的历史**，而不是运行的那几分钟。
> - 而且，**使用事件里的时间戳能让处理具有确定性**：同样的输入再跑一遍会得到同样的结果（见 §10.4.1 Fault tolerance，p422）。
> - **另一方面**，许多流处理框架使用**处理机器上的本地系统时钟（processing time）**来确定窗口 [79]。这个办法**优点是简单**，而且在「事件创建与事件处理之间的延迟可以忽略不计」时是**合理的**。**然而一旦存在显著的处理滞后**（即处理可能明显晚于事件实际发生的时刻），它就**崩溃了**。

###### Event time versus processing time（p469）

处理被推迟的原因有很多：**排队**、**网络故障**（见 §8.1.2 Unreliable Networks，p277）、导致消息代理或处理器**争用**的性能问题、**流消费者的重启**、或者在故障恢复或修完代码 bug 之后**重放过去的事件**（见 §Replaying old messages，p451）。

> [!warning] 延迟还会造成「顺序不可预测」
> 例如用户先发出一个 web 请求（由 web server **A** 处理），接着发出第二个请求（由 web server **B** 处理）。A 和 B 各自发出描述它们所处理请求的事件，但 **B 的事件先到达消息代理**。于是流处理器**先看到 B 事件、后看到 A 事件**，尽管它们的实际发生顺序恰恰相反。

> [!tip] 星球大战类比（p469）<sup>ii</sup>
> 《星球大战》系列：**Episode IV** 在 **1977** 年上映，**V** 在 **1980**，**VI** 在 **1983**，之后才是 **I（1999）、II（2002）、III（2005）**，以及 **VII（2015）** [80]。
> 如果你**按它们上映的顺序**看电影，那么**你处理电影的顺序与电影叙事的顺序是不一致的**。
> **（集数就像是事件时间戳，你看某部电影的日期就是 processing time。）** 作为人类，我们能够应付这种「不连续」，但**流处理算法必须专门写出来以适应这种时序与顺序问题**。
> <sup>ii</sup> 感谢 Flink 社区的 Kostas Kloudas 想出这个类比（原书脚注）。

> [!info] 建议复习原书图表：第 470 页 - 图 11-7
> **按处理时间（processing time）做窗口会因处理速率的变化而引入假象（artifacts）。核心结论：把这两个时间概念搞混会产生错误数据——重新部署造成的积压被误读成流量尖峰。**

> [!warning] 混淆 event time 与 processing time 会产出坏数据（p469）
> 假设一个流处理器在测量**请求速率**（统计每秒请求数）。如果你**重新部署**了这个流处理器，它可能**停机一分钟**，然后在重启后一次性**处理掉积压的事件**。
> 若按 **processing time** 来测量速率，图上会显示「处理积压期间出现了突然的异常请求尖峰」，**而实际上真实的请求速率一直是平稳的**（图 11-7）。

###### Knowing when you're ready（p470）

用 **event time** 定义窗口时有一个棘手问题：**你永远无法确定自己已经收齐了某个窗口的全部事件**，还是**仍有一些事件尚未到来**。

> [!question] 什么时候宣布窗口完成？（p470）
> 假设你把事件分组成**一分钟的窗口**，以便统计每分钟的请求数。你已经数了一些时间戳落在**某小时第 37 分钟**的事件；时间已经推移，现在**新进来的事件大多落在第 38、39 分钟**。那么，**你什么时候宣布「第 37 分钟的窗口」完成并输出它的计数值？**
> 你可以在「一段时间没有看到新事件」后**超时宣布窗口就绪**，但**仍然可能有些事件被缓存在某台机器上、因网络中断而延迟**了。你必须能处理这些**在窗口被宣布完成之后才到达的 straggler（掉队者）事件**。大体上有两个选项 [1]：

| 选项 | 做法 | 备注 |
|---|---|---|
| **1. 忽略 straggler** | 在正常情形下它们大概只占很小的百分比 | 可以把**被丢弃事件的数量作为一个指标**来跟踪，并在开始丢弃大量数据时告警 |
| **2. 发布更正** | 发布一个**包含 stragglers 的更新值**（correction） | 你可能还需要**撤回（retract）先前的输出** |

> [!note] 用特殊消息显式宣告「不会再有更早的消息了」（p470）
> 某些情况下可以使用一种**特殊消息**来表示：「**从现在起，不会再有时间戳早于 $t$ 的消息了**」，消费者可以据此触发窗口 [81]。
> **但要注意**：如果**多台机器上的多个生产者**各自产生事件、并且**各有自己的最小时间戳阈值**，消费者就必须**逐个跟踪每个生产者**；在这种情况下，**增加与移除生产者会更棘手**。

###### Whose clock are you using, anyway?（p471）

当事件可能在系统的**多个点**上被缓冲时，给事件打时间戳就更加困难。举例：一个向服务器上报用量指标事件的**移动 App**。设备处于离线状态时用户仍可以使用 App，此时它会**把事件缓冲在设备本地**，等下一次有互联网连接时再发给服务器（**可能是几小时甚至几天以后**）。对于这个流的任何消费者来说，这些事件看起来就是**极度延迟的 straggler**。

> [!abstract] 三个时间戳的技巧（p471）
> 在这个语境下，事件的时间戳**理应是**「按照**移动设备的本地时钟**」计的用户交互发生时刻。然而，**用户可控设备上的时钟往往不可信**——它可能被无意地或有故意地被设置成错误的时间（见 §8.2.2 Clock Synchronization and Accuracy，p289）。
> 反过来，**服务器收到事件的时刻**（按服务器时钟）**更可能准确**（因为服务器在你掌控之下），但**在描述用户交互这件事上意义较小**。
>
> 为了纠正错误的设备时钟，一种做法是**记录三个时间戳** [82]：
> 1. **事件发生**的时刻（按设备时钟）；
> 2. **事件被发往服务器**的时刻（按设备时钟）；
> 3. **事件被服务器收到**的时刻（按服务器时钟）。
>
> 用**第三个减去第二个**，你就可以估计**设备时钟与服务器时钟之间的偏移量**（假定网络延迟相对于所需的时间戳精度可以忽略）。然后把这个偏移量**应用到第一个时间戳**上，从而**估计事件真正发生的时刻**（再假定在「事件发生」与「事件发送」之间，设备时钟偏移没有变化）。

> [!note] 这不是流处理独有的问题
> **批处理在时间推理上受到完全相同的困扰。** 只是在流式语境中它更显眼，因为我们对时间的流逝更加敏感。

###### Types of windows（p472）

一旦确定了事件的时间戳应当如何决定，下一步就是决定**跨越时间段的窗口该如何定义**。窗口随后可被用于聚合，例如统计事件数量、或计算窗口内数值的平均值。几种常用窗口 [79, 83]：

| 窗口类型 | 定义 | 例子与实现要点 |
|---|---|---|
| **Tumbling window（滚动窗口）** | **固定长度**，每个事件**恰好属于一个**窗口 | 1 分钟 tumbling：时间戳落在 10:03:00–10:03:59 的事件归入一个窗口，10:04:00–10:04:59 归入下一个。**实现：把每个事件时间戳向下取整到最近的一分钟** |
| **Hopping window（跳跃窗口）** | 也是固定长度，但**允许窗口重叠**以提供平滑 | 5 分钟窗口、hop size 1 分钟：第一个窗口覆盖 10:03:00–10:07:59，下一个覆盖 10:04:00–10:08:59。**实现：先算 1 分钟 tumbling 窗口，再对若干相邻窗口做聚合** |
| **Sliding window（滑动窗口）** | 包含**彼此间隔在某区间内**的所有事件 | 5 分钟滑动窗口会把 **10:03:39** 与 **10:08:12** 两个事件归入同一个窗口（它们相距不足 5 分钟）——**注意 tumbling/hopping 的 5 分钟窗口不会**把它们放在一起，因为那两者使用**固定边界**。**实现：维护一个按时间排序的事件缓冲区，事件过期时移出** |
| **Session window（会话窗口）** | 与其他几种不同，**没有固定时长**。把**同一用户的、在时间上靠得很近的事件**聚在一起；用户一段时间后无活动（例如 30 分钟没有任何事件）则窗口结束 | 网站分析中常见的需求，即 **sessionization**（见 §10.2.2 GROUP BY，p406） |

> [!question] 第 11.3.2 节自测
> 1. 为什么批处理必须看「事件里的时间戳」而不是运行机器的系统时钟？这对确定性有什么帮助？
> 2. 批处理几分钟内处理一整年的数据：你关心的那条时间线是哪一条？
> 3. 用 processing time 定窗口的优点是什么？它在什么条件下才成立？
> 4. 造成处理延迟的原因有哪些（排队 / 网络故障 / 争用 / 消费者重启 / 重放历史）？
> 5. 举 web server A、B 的例子说明为什么消息顺序会不可预测。
> 6. 星球大战类比中，什么对应事件时间戳、什么对应处理时间？
> 7. 重部署流处理器为什么会造成「假的流量尖峰」（图 11-7）？
> 8. 用 event time 定义窗口时，「窗口何时完成」为什么无法确知（第 37 分钟的例子）？
> 9. 处理 straggler 的两个选项是什么？各自的代价是什么？
> 10. 「从现在起不会再有早于 t 的消息」这个特殊消息有什么局限（多生产者、动态增删）？
> 11. 移动 App 离线缓冲的场景为什么让时间戳变得困难？为什么设备时钟不可信而服务器时钟「没那么有意义」？
> 12. 记录三个时间戳分别是什么？如何由它们估计真实发生时刻？需要什么假设？
> 13. 四种窗口（tumbling / hopping / sliding / session）的定义、示例时间与实现方式分别是什么？
> 14. 为什么 sliding 窗口会把 10:03:39 与 10:08:12 放进同一窗口，而 tumbling/hopping 不会？
> 15. 「批处理在时间推理上有完全相同的困扰」这句话指什么？为什么在流式语境里更显眼？

##### 11.3.3 Stream Joins（p472）

第 10 章讨论过**批作业如何按键连接（join）数据集**，以及这类 join 如何构成数据管道的重要一环。既然**流处理把数据管道推广成了「对无界数据集的增量式处理」**，那么在流上做 join 的需求**就完全一样存在**。

然而，「**新事件可以随时出现在流上**」这一事实，让**流上的 join 比批作业里更具挑战性**。为了把情形看清，我们把 join 区分成三种类型：**stream-stream joins、stream-table joins、table-table joins** [84]。下面各举一例说明。

###### Stream-stream join (window join)（p473）

假设你的网站上有搜索功能，你想检测**被搜索 URL 的近期趋势**。每当有人键入一个查询，你记录一个包含**该查询与返回结果**的事件；每当有人点击某个搜索结果，你记录另一个记录该点击的事件。为了计算搜索结果中**每个 URL 的点击率（click-through rate）**，你需要把「搜索动作」与「点击动作」的事件**带到一起**——它们通过**相同的 session ID** 相连。广告系统中也需要类似的分析 [85]。

> [!warning] 为什么这个 join 难
> - 如果用户放弃了搜索，**点击可能永远不会到来**；
> - 即使来了，**搜索与点击之间的时间可能高度可变**：多数时候是几秒钟，但也可能长达**几天或几周**（用户跑了次搜索、忘了这个浏览器标签页，过很久又回到这个标签并点了一个结果）；
> - 由于网络延迟可变，**点击事件甚至可能先于搜索事件到达**。
>
> 因此你可以为这个 join 选择一个合适的**窗口**——例如「**仅当点击与搜索发生的时间相差最多一小时**」时才把它们 join 起来。

> [!note] 「把详情塞进点击事件」不能替代 join
> **把搜索的细节嵌入点击事件，并不等价于对事件做 join**：那样做只能告诉你「用户点击了搜索结果」的那些情形，**而不知道那些用户压根没点击任何结果的搜索**。要衡量搜索质量，你需要**准确的点击率**，因此**搜索事件与点击事件两者都需要**。

**实现方式**：流处理器需要**维护状态**——例如「**过去一小时内**发生的所有事件，**按 session ID 建立索引**」。每当一个搜索事件或点击事件发生，就把它加入相应的索引，同时让流处理器**检查另一个索引**，看看同一 session ID 的另一个事件是否已经到达：

- 若存在匹配事件 ⇒ 发出一个「**哪个搜索结果被点击了**」的事件；
- 若搜索事件**过期**了也没看到匹配的点击事件 ⇒ 发出一个「**哪些搜索结果没有被点击**」的事件。

###### Stream-table join (stream enrichment)（p473）

回顾 §10.2.2 Example: analysis of user activity events（p404，**图 10-2**）里那个批作业连接两个数据集的例子：**一组用户活动事件** + **一个用户画像数据库**。把用户活动事件视为**一个流**是很自然的，而且我们也可以在流处理器里**持续地**做同样的 join：**输入是「含 user ID 的活动事件流」，输出是「user ID 已被该用户的画像信息补充过」的活动事件流**。这个过程有时被称为**用数据库中的信息「丰富」（enriching）活动事件**。

| 步骤 | 说明 |
|---|---|
| 逐个处理 | 流进程一次看一个活动事件，在数据库里**查找该事件的 user ID**，并把画像信息加到活动事件上 |
| **方案 A：查远程库** | 可以通过**查询远程数据库**实现；但正如 p404 所述，这样的远程查询**很可能很慢**，而且有**压垮数据库**的风险 [75] |
| **方案 B：加载本地副本** | 另一种办法是**把数据库的一份拷贝加载进流处理器**，从而**无需网络往返**地本地查询。这与 §10.2.3 Map-Side Joins（p408）讨论的 **hash join** 非常相似：本地拷贝可以是**内存里的哈希表**（若足够小），或者是**本地磁盘上的一个索引** |

> [!abstract] 与批作业的关键差别：数据库内容会变
> 批作业使用数据库的**某个时间点快照**作为输入；而流处理器是**长期运行**的，**数据库内容很可能随时间变化**，因此**流处理器的本地拷贝必须持续保持最新**。
> 这个问题可以用 **CDC** 解决：流处理器除了订阅活动事件流，**也订阅用户画像库的 changelog**。每当一个画像被创建或修改，流处理器就更新它的本地拷贝。**于是我们得到的其实是「两个流之间的 join」：活动事件 + 画像更新。**

> [!tip] stream-table join 本质上是一种特殊的 stream-stream join（p474）
> 最大的差别在于：**对于「表的 changelog 流」这一侧**，join 使用一个**一路回溯到「时间起点」的窗口**（概念上是无限窗口），并且**记录的新版本覆盖旧版本**；**而对于「流输入」那一侧**，join 可能**根本不维护任何窗口**。

###### Table-table join (materialized view maintenance)（p474）

再回顾 §Describing Load（p11）讨论过的 **Twitter 时间线**例子。我们说过：当用户想查看主页时间线时，去遍历他关注的所有人、找出他们最近的推文并合并起来，**代价太高**。

取而代之，我们想要一个**时间线缓存**：一种 per-user 的「**收件箱**」，推文一经发出就被写进去，于是读取时间线就只是一次查找。**物化并维护**这个缓存需要如下**事件处理**：

| 事件 | 处理 |
|---|---|
| 用户 **u 发送**一条新推文 | 把它加入**所有关注 u 的用户**的时间线 |
| 用户**删除**一条推文 | 从**所有用户**的时间线中移除它 |
| 用户 **u1 开始关注 u2** | 把 **u2 的近期推文**加入 **u1** 的时间线 |
| 用户 **u1 取消关注 u2** | 把 **u2 的推文**从 **u1** 的时间线移除 |

要在流处理器里实现这种缓存维护，你需要**推文事件的流**（发送与删除）与**关注关系的流**（关注与取消关注）。流进程还需要维护一个数据库，内含**每个用户的关注者集合**，以便在一条新推文到达时知道**哪些时间线需要被更新** [86]。

> [!abstract] 另一种看法：这就是对一个 join 查询的物化视图维护（p474）
> ```sql
> SELECT follows.follower_id AS timeline_id,
>   array_agg(tweets.* ORDER BY tweets.timestamp DESC)
> FROM tweets
> JOIN follows ON follows.followee_id = tweets.sender_id
> GROUP BY follows.follower_id
> ```
> **流的 join 与这条查询里表的 join 直接对应。时间线实际上就是这个查询结果的缓存**，每当底层表发生变化时就更新一次。<sup>iii</sup>
> <sup>iii</sup> 如果你像**图 11-6** 那样**把流看成表的导数**，并把 join 看成**两张表的乘积** $u \cdot v$，就会发生一件有意思的事：**物化 join 的变更流遵循乘积法则**：
> $$(u \cdot v)' = u'v + uv'$$
> 用大白话说：**推文的任何变化都要与「当前的关注者」join，关注者的任何变化都要与「当前的推文」join** [49, 50]。

###### Time-dependence of joins（p475）

上面这三种 join（stream-stream、stream-table、table-table）**有很多共同点**：它们**都要求流处理器基于一个 join 输入去维护某种状态**（搜索与点击事件、用户画像、或关注者列表），并在**来自另一个 join 输入的消息**上**查询**这个状态。

**维护状态的那些事件的顺序很重要**（先关注再取消关注，与反过来，结果并不相同）。在**分区日志**里，**单个分区内部**的事件顺序是被保留的，但**跨不同流或不同分区通常没有任何顺序保证**。

> [!question] 于是问题来了：跨流的事件按什么顺序被处理？
> 在 stream-table join 的例子里：如果用户更新了画像，那么**哪些活动事件会与旧画像 join**（在画像更新之前被处理）、**哪些又会与新画像 join**（在画像更新之后被处理）？
> 换一种说法：**如果状态随时间变化，而你要与某个状态做 join，你到底用的是哪个时间点的状态？** [45]

> [!tip] 时间依赖无处不在：给发票应用正确的税率（p475）
> 如果你在卖东西，就需要对发票应用**正确的税率**；而税率取决于**国家/州、产品类型**与**销售日期**（因为税率会时不时就变）。当把销售与一张税率表做 join 时，你多半想要 **join 到「销售发生时」的那个税率**——如果你正在**重处理历史数据**，它可能与**当前的税率**不同。

> [!warning] 顺序不确定 ⇒ join 变成非确定性的
> 如果跨流的事件顺序是不确定的，join 就变成**非确定性的** [87]。这意味着：**你无法确定地在同一个输入上重跑同一个作业并得到同样的结果**——因为重跑时，输入流上的事件可能以**不同的方式交织**。
> 在数据仓库领域，这个问题被称为**缓慢变化维（slowly changing dimension, SCD）**，常用的解决办法是：**为被连接记录的「某个特定版本」分配一个唯一标识符**。例如：**每次税率变化时都给它一个新的标识符，而发票里带上「销售当时那个税率」的标识符** [88, 89]。
> 这样处理使 join 变成确定性的，**代价是日志压缩成为不可能**——因为表中记录的**所有版本都必须被保留**。

> [!question] 第 11.3.3 节自测
> 1. 为什么「流是数据管道在无界数据上的推广」意味着 join 需求完全相同？
> 2. 三种流 join 分别是哪三种？各自的典型例子是什么？
> 3. 搜索点击率例子里，为什么 search 事件和 click 事件都必须保留？「把搜索详情塞进点击事件」漏掉了什么？
> 4. 为什么点击事件可能先于搜索事件到达？窗口在这里扮演什么角色？
> 5. stream-stream join 需要维护什么样的状态？匹配成功与超时未匹配分别要发出什么事件？
> 6. stream enrichment 的两种实现（远程查询 vs 本地副本）各自的代价是什么？本地副本与哪种批处理 join 相似？
> 7. 为什么流处理器里的本地数据库副本必须用 CDC 持续更新？这使它变成了什么？
> 8. 为什么说 stream-table join 是一种「一侧用无限窗口、另一侧不用窗口」的 stream-stream join？
> 9. Twitter 时间线缓存需要处理的四类事件是什么？为什么说它是 join 查询的物化视图？
> 10. $(u \cdot v)' = u'v + uv'$ 这个乘积法则在流语境里是什么意思？
> 11. 为什么跨流/跨分区的顺序缺失会让 join 变成非确定性的？后果是什么（无法重跑得到相同结果）？
> 12. 什么是缓慢变化维（SCD）？用「给每个版本分配唯一标识符」解决后，付出什么代价（不能做日志压缩）？

##### 11.3.4 Fault Tolerance（p476）

本章最后一节讨论**流处理器如何容忍故障**。第 10 章我们看到，**批处理框架可以相当容易地容错**：如果一个 MapReduce 作业中的某个任务失败了，只要**在另一台机器上重新开始它**，并**丢弃该失败任务的输出**即可。这种**透明重试**之所以可行，是因为：**输入文件是不可变的**；**每个任务把它自己的输出写到 HDFS 上一个独立的文件**；**只有当任务成功完成时，输出才变为可见**。

> [!abstract] exactly-once 语义到底是什么意思
> 特别地，批处理的容错方式保证了：**即使事实上确实有一些任务失败了，批处理作业的输出也与「什么都没出错」完全一样**。看起来**每条输入记录都被处理了恰好一次**——没有记录被跳过，也没有记录被处理两次。
> 虽然重启任务意味着记录在物理上**可能确实被处理了多次**，但**输出中的可见效果**就仿佛它们只被处理了一次。这个原则被称为 **exactly-once semantics**，不过 **effectively-once（有效一次）** 会是一个更具描述性的说法 [90]。
>
> 同样的问题也出现在流处理中，但**处理起来更不直接**：**「等到某个任务完成再让它的输出可见」这种办法不是一个选项**——因为**流是无限的，你永远无法把它处理完**。

###### Microbatching and checkpointing（p477）

一种解法是**把流切成小块**，并把**每一块都当作一个微型的批处理过程**。这种做法叫 **microbatching**，**Spark Streaming** 采用它 [91]。

- **批大小通常在 1 秒左右**，这是性能折中的产物：**更小的批次带来更大的调度与协调开销**，而**更大的批次意味着「流处理器的结果变得可见之前」的延迟更长**。
- microbatching 还**隐式提供了一个等于批大小的 tumbling 窗口**——注意它是**按处理时间**切分的窗口，而不是按事件时间戳；任何**需要更大窗口**的作业都必须**显式地把状态从一个 microbatch 带到下一个**。

> [!tip] Flink 的变体：滚动检查点（p477）
> **Apache Flink** 采用另一种做法：**周期性地生成状态的滚动检查点（rolling checkpoints），并把它们写到持久存储** [92, 93]。
> 如果一个流算子崩溃，它可以**从最近的检查点重启**，并**丢弃「上次检查点与崩溃之间」产生的任何输出**。
> 检查点由**消息流中的 barrier** 触发，类似于 microbatch 之间的边界，**但并不强制某个特定的窗口大小**。

> [!warning] 一旦输出离开了流处理器，框架就无能为力了
> **在流处理框架的范围之内**，microbatching 与 checkpointing 提供的 **exactly-once 语义与批处理相同**。
> 然而，**一旦输出离开了流处理器**（例如：写到一个数据库、向外部消息代理发消息、或者发邮件），**框架就不再能够丢弃失败批次的输出**。
> 在这种情形下，**重启失败任务会导致那个外部副作用发生两次**——单靠 microbatching 或 checkpointing **不足以阻止这个问题**。

###### Atomic commit revisited（p477）

为了**在故障存在的情况下仍然呈现出「恰好处理一次」的样子**，我们需要确保：**处理一个事件所产生的所有输出与副作用，当且仅当该处理成功时才生效**。这些效应包括：

1. 发给**下游算子**或**外部消息系统**的任何消息（包括邮件或推送通知）；
2. 任何**数据库写**；
3. 任何**对算子状态的变更**；
4. 对输入消息的**任何确认**（包括在基于日志的消息代理中**把 consumer offset 前移**）。

这些东西**要么全部原子地发生，要么一个都不发生**，而且**它们彼此之间不应该失去同步**。

> [!abstract] 与第 9 章的两阶段提交是一回事——但换了个落地方式（p477）
> 如果这听起来耳熟，那是因为我们在 §9.4.2 Exactly-once message processing（p360）讨论**分布式事务与两阶段提交**时已经见过它。第 9 章讨论了像 **XA** 这类分布式事务传统实现中的问题。**然而，在更受限的环境中，高效地实现这样一种原子提交能力是可能的。**
> - 这一做法被用于 **Google Cloud Dataflow [81, 92]** 与 **VoltDB [94]**，并且有把类似特性加入 **Apache Kafka** 的计划 [95, 96]。
> - **与 XA 不同**：这些实现**并不试图跨越异构技术提供事务**，而是**把事务保持在内部**——在流处理框架之内**统一管理状态变更与消息传递**。
> - **事务协议的开销可以通过「在单个事务内处理多条输入消息」来摊销。**

###### Idempotence（p478）

我们的目标是**丢弃失败任务的部分输出，使它们能被安全地重试而不产生两次效果**。**分布式事务**是达成该目标的一种方式，但**另一种方式是依赖幂等性（idempotence）** [97]。

> [!abstract] 幂等的定义与自然/非自然的例子
> **幂等操作**：**可以执行多次，而效果与只执行一次相同**。
> - **幂等**：把键值存储里的某个 key **设为某个固定值**（再写一次只是用**相同**的值覆写它）；
> - **非幂等**：把一个计数器**自增**（再自增一次意味着值多了 1）。
>
> 即使一个操作**并非天然幂等**，**通常也能靠一点额外元数据把它变成幂等的**。例如从 Kafka 消费消息时，**每条消息都有一个持久的、单调递增的 offset**；当你向外部数据库写某个值时，可以**把「触发这次写的那条消息的 offset」与该值一起写入**。这样你就能判断某个更新是否已经被应用过，从而避免重复执行同一个更新。
> **Storm 的 Trident** 中的状态处理就基于类似想法 [78]。

> [!warning] 依赖幂等性所隐含的假设（p478）
> - **重启失败任务必须以相同的顺序重放同样的消息**（基于日志的消息代理能做到这一点）；
> - **处理必须是确定性的**；
> - **没有其他节点会并发地更新同一个值** [98, 99]；
> - 当从一个处理节点**故障转移**到另一个节点时，可能需要 **fencing**（见 §8.3.2 The leader and the lock，p301），以防止一个「**被认为已死、但实际上还活着**」的节点的干扰。
>
> 尽管有上述这些注意事项，**幂等操作仍然是一种只带来很小开销、却能高效实现 exactly-once 语义的方式**。

###### Rebuilding state after a failure（p478）

任何**需要状态**的流处理——例如任何**窗口聚合**（计数器、平均值、直方图）以及任何**用于 join 的表与索引**——都必须确保**这些状态在故障之后能够被恢复**。

| 方案 | 做法 | 代表实现 |
|---|---|---|
| **远程存储 + 复制** | 把状态放在**远程数据存储**里并进行复制 | 缺点：如 §Stream-table join（p473）所述，**为每条单独的消息去查询远程数据库可能很慢** |
| **本地状态 + 周期性复制** | 把状态**保持在流处理器本地**并周期性复制；恢复时新任务**读取被复制的状态并恢复处理而不丢数据** | **Flink**：周期性捕获算子状态的快照并写入 HDFS 等持久存储 [92, 93]；**Samza / Kafka Streams**：把状态变更发到一个**专用的、开启日志压缩的 Kafka topic**（类似 CDC）[84, 100]；**VoltDB**：**在多个节点上冗余地处理每条输入消息**（见 §Actual Serial Execution，p252） |
| **不复制，事后重建** | 因为状态**可以从输入流重建** | 若状态是「在**相当短的窗口**上的聚合」，直接**重放该窗口对应的输入事件**可能就足够快；若状态是**由 CDC 维护的数据库本地副本**，它也可以从**做过日志压缩的变更流**重建（见 §Log compaction，p456） |

> [!note] 没有放之四海而皆准的折中方案（p479）
> 所有这些权衡都取决于**底层基础设施的性能特征**：在某些系统里，**网络延迟可能低于磁盘访问延迟**，而**网络带宽可能与磁盘带宽相当**。
> **不存在对所有情形都理想的折中**；并且**随着存储与网络技术的演进，「本地状态」与「远程状态」各自的优势也可能发生转移**。

#### 11.4 Summary（p479）

本章讨论了**事件流**、它们**服务于什么目的**、以及如何**处理**它们。在某些方面，流处理与第 10 章讨论的批处理非常相似，只不过它是**在无界（永不结束）的流上持续进行**，而不是在一个固定大小的输入上。从这个视角看，**消息代理与事件日志充当了「流式版本的文件系统」**。

我们花了不少篇幅比较**两类消息代理**：

> [!abstract] 两种 broker 的最终对照（p479–480）
> | | **AMQP/JMS 风格的消息代理** | **基于日志的消息代理** |
> |---|---|---|
> | 分配粒度 | 把**单条消息**指派给消费者 | 把一个**分区内的所有消息**都指派给同一个消费者节点 |
> | 确认粒度 | 消费者在成功处理后**逐条确认**单个消息 | 消费者通过**记录已处理最后一条消息的 offset（检查点）**来跟踪进度 |
> | 删除策略 | 消息**一旦被确认就从 broker 上删除** | broker **把消息保留在磁盘上**，必要时**可以跳回去重读旧消息** |
> | 顺序 | 结合负载均衡与重投时会重排 | **始终以相同顺序投递** |
> | 并行化 | 逐条并行 | 通过**分区**获得并行度 |
> | 适用 | 适合作为**异步形式的 RPC**（另见 §Message-Passing Dataflow，p136），例如**任务队列**：处理顺序不重要、且处理完不需要回头重读旧消息 | 特别适合**消费输入流并生成派生状态或派生输出流**的流处理系统 |
>
> 基于日志的做法与数据库的**复制日志**（第 5 章）以及**日志结构存储引擎**（第 3 章）有相似之处。

> [!abstract] 流从哪来、往哪去（p480）
> - **天然适合表示为流**的东西：**用户活动事件**、提供周期性读数的**传感器**、**数据 feed**（例如金融领域的市场数据）。
> - 把**对数据库的写也视为流**同样有用：我们可以捕获 **changelog**——即对该数据库所做全部变更的历史——**隐式地通过 CDC**，或**显式地通过事件溯源**。**日志压缩**使这条流得以保留**数据库内容的完整拷贝**。
> - **把数据库表示为流**，为系统集成开启了强大的机会：通过消费变更日志并把它应用到派生系统，你可以让**搜索索引、缓存与分析系统**等派生数据系统**持续保持最新**；你甚至可以**从头一路消费到当前**，在既有数据之上**构建全新的视图**。
> - 「把状态维护成流」与「重放消息」这两种能力，也正是各种流处理框架中实现 **流 join** 与 **容错** 的技术基础。流处理的目的包括：**搜索事件模式（CEP）**、**计算窗口聚合（流分析）**、**让派生数据系统保持最新（物化视图）**。

> [!tip] 时间与 join 的要点回顾（p480）
> - 时间推理的困难：**处理时间与事件时间戳的区分**；以及那些「**在你以为窗口已经完成之后才到达**」的 **straggler 事件**。
> - 三种 join：
>   1. **Stream-stream joins**：两个输入流都由活动事件组成，join 算子搜索**在某个时间窗口内发生的、彼此相关的事件**（例如匹配同一用户在 30 分钟内做出的两个动作）。**如果你想在单一流内部寻找相关事件，这两个 join 输入实际上可以是同一个流（自连接，self-join）。**
>   2. **Stream-table joins**：一侧输入流是活动事件，另一侧是**数据库 changelog**；changelog 让数据库的本地副本保持最新；对每个活动事件，join 算子查询该数据库并输出一个**被丰富过的活动事件**。
>   3. **Table-table joins**：两个输入流**都是**数据库 changelog；此时**一侧的每次变更都与另一侧的最新状态 join**；其结果就是**两张表之间那个 join 的物化视图的变更流**。

> [!abstract] 容错的收尾（p481）
> 最后我们讨论了在流处理器中实现**容错与 exactly-once 语义**的技术。如同批处理一样，我们需要**丢弃任何失败任务的部分输出**。然而，由于**流处理是长期运行并持续产出输出的**，我们**不能简单地丢弃全部输出**；取而代之，可以使用一种**更细粒度的恢复机制**，它基于以下四者之一：**microbatching、检查点、事务、或幂等写**。

> [!question] 第 11.3.4–11.4 节自测
> 1. 批处理为什么能做到「透明重试」？三个支撑条件是什么（不可变输入 / 独立输出文件 / 成功才可见）？
> 2. exactly-once 语义真正表达的是什么？为什么说 **effectively-once** 更贴切？
> 3. 为什么「等任务完成再让输出可见」在流处理里不是选项？
> 4. microbatching 的批大小为什么通常是一秒？太小/太大各自的代价是什么？
> 5. microbatching 隐式提供了什么类型的窗口？按什么时间切分？
> 6. Flink 的检查点是如何触发的（barrier）？与 microbatch 边界的异同是什么？
> 7. 为什么「输出一离开流处理器」exactly-once 就破了？举三个外部副作用。
> 8. 要在故障下呈现 exactly-once，必须让哪些东西原子地发生（下游消息 / 数据库写 / 算子状态 / ack 与 offset）？
> 9. 为什么 Kafka、Dataflow、VoltDB 的做法能比 XA 高效？它们相比 XA 放弃了什么（跨异构技术）？如何通过摊销降低协议开销？
> 10. 幂等的定义是什么？「设置固定值」与「计数器自增」分别是幂等还是非幂等？
> 11. 如何借助 Kafka 的 offset 把一个非天然幂等的写变成幂等的？Trident 用了类似思路吗？
> 12. 依赖幂等性的四个隐含假设是什么？故障转移时为什么可能需要 fencing？
> 13. 失败后恢复状态有哪三类方案？Flink / Samza / Kafka Streams / VoltDB 分别采用什么机制？
> 14. 什么时候「不需要复制状态」（短窗口聚合可由输入重建）？为什么说没有普遍理想的折中？
> 15. 第 11 章总结中，AMQP/JMS 与基于日志的 broker 在分配粒度、确认、删除、顺序、并行、适用场景六个维度上的差异是什么？
> 16. 「消息代理与事件日志是流式版的文件系统」这句话怎么理解？
> 17. 把数据库表示为流的两条途径（CDC 与事件溯源）分别隐含什么？
> 18. 三种流 join 在总结版里的定义分别是什么？为什么 stream-stream join 可以是 self-join？
> 19. 为什么流处理不能简单地丢弃全部输出？四种细粒度恢复机制是什么？

### 第 12 章 The Future of Data Systems（p489）

> *If a thing be ordained to another as to its end, its last end cannot consist in the preservation of its being. Hence a captain does not intend as a last end, the preservation of the ship entrusted to him, since a ship is ordained to something else as its end, viz. to navigation.*
> *（常被引用为：If the highest aim of a captain was to preserve his ship, he would keep it in port forever.）*
> —St. Thomas Aquinas, *Summa Theologica* (1265–1274)

> [!abstract] 本章与前 11 章的性质不同——请先记下这一点
> 到目前为止，本书**主要在描述「事物在当下的样子」**。在最后一章里，我们会**把视角转向未来**，讨论**事物应该是什么样**：我会提出一些**我认为可能从根本上改进我们设计与构建应用方式**的想法与做法。
> **对未来的意见与推测当然是主观的**，因此本章在写我的个人意见时会**使用第一人称**。你完全有权不同意、并形成你自己的看法；但我希望本章的想法**至少能成为一场富有成果的讨论的起点**，并**给那些经常被混淆的概念带来一些澄清**。
> 本书的目标在第 1 章就已勾勒：**探索如何创造出可靠、可扩展、可维护的应用与系统**。这些主题贯穿了所有章节：例如我们讨论了许多**提升可靠性的容错算法**、**提升可扩展性的分区**、以及**提升可维护性的演进与抽象机制**。本章将把这些想法**汇集起来**，并以此设想未来。我们的目标是**发现如何设计出比今天更好的应用——健壮（robust）、正确（correct）、可演化（evolvable），并最终对人类有益**。

#### 12.1 Data Integration（p490）

本书反复出现的一个主题是：**对于任何给定的问题，都有若干种解法，而它们各有不同的优点、缺点与权衡**。例如第 3 章讨论存储引擎时我们看到**日志结构存储、B-tree、列式存储**；第 5 章讨论复制时我们看到**单主、多主与无主**的做法。

如果你有一个像「**我想存一些数据，之后再把它查出来**」这样的问题，**并没有唯一正确的答案**，而是**有许多在不同情形下各自合适的方法**。一个软件实现通常**必须选定其中一种特定做法**。**让一条代码路径既健壮又表现良好已经够难了**——**试图在一款软件里做所有事情，几乎注定了它的实现会很糟糕**。

于是，**最合适的软件工具选择也取决于具体情形**。**每一款软件，即便是所谓「通用」（general-purpose）数据库，也都是为某种特定的使用模式设计的。**

> [!question] 面对繁多的替代品，两个先后出现的挑战
> **挑战一**：弄清「**软件产品**」与「**它们在哪些情形下是好选择**」之间的映射关系。**供应商自然不愿意告诉你他们的软件不适合哪类负载**（这可以理解），但愿前面几章已经**给了你一些可以问的问题**，以便**读出字里行间之意**、更好地理解其中的权衡。
> **挑战二**（这才是本节的主题）：即便你**完美理解了「工具 ↔ 适用情形」的映射**，还有一个挑战——**在复杂应用中，数据常常以若干种不同的方式被使用**。**不太可能有一款软件能适合该数据被使用的所有不同情形**，因此你**不可避免地必须把若干不同的软件拼凑（cobble together）起来**，才能提供你的应用所需的功能。

##### 12.1.1 Combining Specialized Tools by Deriving Data（p490）

例如，常常需要把一个 **OLTP 数据库**与一个**全文搜索索引**集成起来，以便处理针对任意关键词的查询。虽然**有些数据库（例如 PostgreSQL）内置了全文索引特性**，对简单应用而言可能就够用了 [1]，但**更复杂的搜索设施需要专门的信息检索工具**。反过来，**搜索索引通常并不太适合作为持久的记录系统**。因此许多应用需要**组合两种不同的工具**才能满足全部需求。

我们在 §11.2.1 Keeping Systems in Sync（p452）中已经触及过数据系统集成这个问题。**随着数据表示的种类的增加，集成问题会变得更难。** 除了数据库与搜索索引之外，你可能还需要：

- 在**分析系统**（数据仓库，或批处理与流处理系统）里保留数据副本；
- 维护**缓存**或**从原始数据派生出来的反规范化版本**的对象；
- 让数据流经**机器学习、分类、排序或推荐系统**；
- 基于数据的变更**发送通知**。

> [!warning] 「99% 的人只需要 X」这类论调（p490）
> 我出人意料地经常听到软件工程师说这样的话：「以我的经验，**99% 的人只需要 X**」或者「……**不需要 X**」（X 有各种取值）。
> **我认为这类说法更多说明的是说话者自身的经验，而不是某项技术实际的有用性。** 你可能想用数据做的事情，其范围之广阔令人眩晕。**一个人眼中晦涩而无意义的特性，很可能正是另一个人的核心需求。**
> 而**数据集成的需求，往往只有当你站远一点、审视跨越整个组织的数据流时才会显现出来**。

###### Reasoning about dataflows（p491）

当**为了满足不同的访问模式**、需要在若干存储系统中维护**同一份数据的副本**时，你必须**对输入与输出非常清楚**：**数据最先被写到哪里？哪些表示是从哪些数据源派生出来的？你如何把数据以正确的格式送到所有正确的地方？**

举例来说，你可以这样安排：**数据首先被写到一个「记录系统数据库」上**；**捕获对该数据库所做的变更**（见 §11.2.2 Change Data Capture，p454）；然后**以相同的顺序**把这些变更应用到搜索索引上。

> [!tip] CDC 作为「唯一更新途径」的价值
> **如果 CDC 是更新索引的唯一途径**，你就可以确信：**该索引完全是从记录系统派生出来的**，因此**与它保持一致**（软件中的 bug 除外）。**写数据库成为向这个系统注入新输入的唯一方式。**

> [!warning] 允许应用双写 ⇒ 回到图 11-4 的老问题（p491）
> 允许应用**同时直接写**搜索索引和数据库，就会引入图 11-4（p453）所示的问题：两个客户端**并发地发出相互冲突的写**，而两个存储系统**以不同的顺序**处理它们。这种情况下，**数据库与搜索索引谁也不「负责」决定写的顺序**，因此它们可能做出相互矛盾的裁决，并**永久地彼此不一致**。
> 反过来：**如果你能把所有用户输入都汇聚到「一个决定所有写顺序的单一系统」里**，那么**通过以相同顺序处理这些写**来派生数据的其他表示，就会变得容易得多。这正是§9.3.3 **Total Order Broadcast**（p348）里那个**状态机复制**方法的应用。
> **至于你用的是 CDC，还是事件溯源日志，相较于「简单地决定一个全序」这个原则本身，都没那么重要。**
> 此外，**基于事件日志更新派生数据系统，通常可以被做成确定性且幂等的**（见 §11.3.4 Idempotence，p478），**这使从故障中恢复变得相当容易**。

###### Derived data versus distributed transactions（p492）

让不同数据系统彼此保持一致的**经典做法**是**分布式事务**（见 §9.4.1 Atomic Commit and Two-Phase Commit (2PC)，p354）。那么，**派生数据系统这条路线与分布式事务相比如何？**

> [!abstract] 抽象地看：目标相似，手段不同
> | 维度 | 分布式事务 | CDC / 事件溯源（基于日志） |
> |---|---|---|
> | **如何决定写的顺序** | 用**锁做互斥**（见 §Two-Phase Locking (2PL)，p257） | 用一个 **log** 来排序 |
> | **如何保证「恰好生效一次」** | **原子提交** | 通常靠**确定性重试 + 幂等性** |
> | **时序保证** | 通常提供**线性一致性**（§9.2 Linearizability，p324），因而隐含「**读到自己的写**」这类有用保证（§5.2.1，p162） | 往往是**异步更新**，因此**默认不提供同样的时序保证** |

> [!note] 作者的判断（第一人称，请注意这是意见而非定理）
> - 在**那些愿意付出分布式事务代价的受限环境**里，分布式事务已经被成功使用。
> - 但我认为 **XA 的容错与性能特征很差**（见 §9.4.2 Distributed Transactions in Practice，p360），这**严重限制了它的用处**。
> - 我相信**有可能创造出一个更好的分布式事务协议**；但**要让这样的协议被广泛采用、并与既有工具集成，会很困难，短期内不太可能发生**。
> - 在缺乏「被广泛支持的优秀分布式事务协议」的情况下，我相信：**基于日志的派生数据是集成不同数据系统最有前途的办法**。
> - 然而「读到自己的写」这类保证确实有用。**我不认为告诉所有人「最终一致性不可避免——忍着点，学着对付它」是建设性的**（至少在**没有给出「如何对付它」的良好指引**时不是）。
> - 我们将在 §12.3 Aiming for Correctness（p515）讨论若干办法，**用于在异步派生的系统之上实现更强的保证**，并朝着**分布式事务与异步日志派生系统之间的一条中间道路**努力。

###### The limits of total ordering（p493）

对于**足够小**的系统，构造一个**全序事件日志**是完全可行的（**单主复制数据库**的广受欢迎恰恰证明了这一点——它们构造的正是这样一条日志）。然而，当系统**朝着更大、更复杂的负载扩展**时，局限开始浮现：

| 场景 | 为什么全序不成立 |
|---|---|
| **吞吐超过单机** | 构造全序日志通常要求**所有事件都经过一个「决定顺序的单一 leader 节点」**。如果事件的吞吐量大于单台机器能处理的量，你就需要**分区**（见 §11.1.2 Partitioned Logs，p446）⇒ **两个不同分区中的事件顺序就是模糊的** |
| **地理分布的多数据中心** | 为了容忍整个数据中心下线，各数据中心通常**各自有一个 leader**（因为网络延迟使「同步的跨数据中心协调」效率低下，见 §Multi-Leader Replication，p168）⇒ **源自两个不同数据中心的事件顺序未定义** |
| **微服务** | 常见设计选择是把**每个服务及其持久状态作为一个独立单元部署**，服务间不共享持久状态 ⇒ **源自两个不同服务的事件没有定义好的顺序** |
| **客户端拥有离线状态** | 某些应用维护**客户端侧状态**，在用户输入时**立即更新**（不等服务器确认），甚至**继续离线工作**（见 §Clients with offline operation，p170）⇒ **客户端与服务器极可能以不同的顺序看到事件** |

> [!warning] 形式化地说：全序 = 共识，而且这仍是开放问题
> **决定事件的一个全序，在正式术语中就是「全序广播」**，而它**等价于共识**（见 §9.4.3 Consensus algorithms and total order broadcast，p366）。
> **多数共识算法被设计用于「单个节点的吞吐量足以处理整条事件流」的情形**，并且**这些算法没有提供「让多个节点共同分担排序工作」的机制**。
> **设计出能够扩展到超越单节点吞吐、并且在地理分布环境中也能良好工作的共识算法，目前仍然是一个开放的研究问题。**

###### Ordering events to capture causality（p493）

在**事件之间没有因果联系**的情况下，**缺少全序并不是大问题**——因为**并发事件可以被任意排序**。有些情形也很容易处理：例如当存在**对同一个对象的多次更新**时，可以通过**把某个特定 object ID 的所有更新都路由到同一个日志分区**来把它们全序化（见 §9.3.2 Sequence Number Ordering，p343）。然而，**因果依赖有时会以更微妙的方式出现**（另见 §9.3.1 Ordering and Causality，p339）。

> [!abstract] 例子：社交网络上的「删除好友」与「抱怨前任的消息」（p493–494）
> 设想一个社交网络服务，两个刚分手的用户：其中一个先把对方**删好友**，然后**给剩下的好友们发了一条抱怨前任的消息**。该用户的意图是：**前任不应该看到这条粗鲁的消息**——因为这条消息是在解除好友关系**之后**才发出的。
> 然而，在一个「**好友关系存在一处、消息存在另一处**」的系统中，**unfriend 事件与 message-send 事件之间的这个顺序依赖可能会被丢掉**。如果因果依赖没有被捕获，一个负责发送新消息通知的服务**可能先处理 message-send、后处理 unfriend**，从而**错误地把通知发给了前任**。
> 在这个例子里，**通知实际上就是「消息」与「好友列表」之间的一个 join**，因此它与我们前面讨论过的 join 时序问题相关（见 §11.3.3 Time-dependence of joins，p475）。
> **不幸的是，这个问题似乎没有一个简单的答案** [2, 3]。

可能的起点包括：

1. **逻辑时间戳**可以在**无需协调**的情况下提供全序（见 §Sequence Number Ordering，p343），因此在**全序广播不可行**的情形中可能有所帮助。不过它们**仍然要求接收方能处理被乱序投递的事件**，并且**需要额外地被传递元数据**。
2. 如果**你能把「用户做决定之前所看到的那个系统状态」记录成一个事件，并给这个事件一个唯一标识符**，那么**任何后续事件都可以引用这个事件标识符，以记录因果依赖** [4]。我们将在 §Reads are events too（p513）回到这个想法。
3. **冲突解决算法**（见 §Automatic Conflict Resolution，p174）有助于**处理以意外顺序投递的事件**。它们**对维护状态有用**，但**在动作带有外部副作用（例如向用户发送通知）时帮不上忙**。

> [!tip] 作者的展望（p494）
> **也许随着时间的推移，应用开发的模式会逐渐浮现出来**，使我们能够**高效地捕获因果依赖、并正确地维护派生状态**，而**不必强迫所有事件都穿过「全序广播」这个瓶颈**。

##### 12.1.2 Batch and Stream Processing（p494）

我会说，**数据集成的目标就是确保数据最终以正确的形式出现在所有正确的位置上**。要做到这一点，需要**消费输入、转换、join、过滤、聚合、训练模型、评估，并最终写入适当的输出**。**批处理与流处理器就是达成这个目标的工具。**

批处理与流处理的输出是**派生数据集**：搜索索引、物化视图、展示给用户的推荐、聚合指标等等（见 §10.2.4 The Output of Batch Workflows，p411 与 §11.3.1 Uses of Stream Processing，p465）。

正如我们在第 10、11 章所见，**批处理与流处理有很多共同原则**，而**根本性的区别在于**：流处理器操作**无界数据集**，而批处理输入**是已知且有限大小的**。二者在处理引擎的实现方式上也有许多细节差异，**但这些区别正在开始模糊**：

- **Spark**：**在批处理引擎之上**，通过把流切成 microbatch 来执行流处理；
- **Apache Flink**：**在流处理引擎之上**执行批处理 [5]。

**原则上，其中一种处理可以被另一种所模拟**，尽管性能特征各不相同——例如 **microbatching 在 hopping 或 sliding window 上可能表现很差** [6]。

###### Maintaining derived state（p495）

批处理有一种**相当强的函数式味道**（即便代码并非用函数式编程语言写成）：它鼓励**确定性的、纯粹的函数**——**输出只依赖于输入**、**除了显式输出之外没有副作用**，把**输入视为不可变**、把**输出视为 append-only**。流处理与此类似，但它**扩展了算子，使其允许「可管理的、容错的状态」**（见 §11.3.4 Rebuilding state after a failure，p478）。

> [!tip] 「确定性函数 + 定义良好的输入输出」这条原则的三重价值
> 1. **有利于容错**（见 §Idempotence，p478）；
> 2. **简化我们对一个组织内部数据流的推理** [7]；
> 3. **统一的心智模型**：无论派生数据是**一个搜索索引、一个统计模型还是一个缓存**，用「**从一个东西派生出另一个东西的数据管道**」这种思路去思考都是有帮助的——**把一个系统中的状态变化推过函数式的应用代码，再把效果应用到派生系统上**。

> [!question] 为什么派生数据系统偏爱「异步」？（p495）
> 原则上，派生数据系统**可以被同步地维护**，就像**关系数据库在与「写被索引的表」相同的一个事务里同步更新二级索引**那样。
> 然而，**正是异步让基于事件日志的系统变得健壮**：**它允许系统某一部分的故障被局部控制在那里**；而**分布式事务在任何单个参与者失败时就中止**，因此它们**倾向于把失败放大、并传播到系统的其余部分**（见 §Limitations of distributed transactions，p363）。
> 另外，我们在 §Partitioning and Secondary Indexes（p206）看到**二级索引常常跨越分区边界**：一个带二级索引的分区系统，要么**把写发送给多个分区**（若索引是 **term-partitioned**），要么**把读发送给所有分区**（若索引是 **document-partitioned**）。**而这种跨分区通信，同样是在「索引被异步维护」时最为可靠和可扩展** [8]（另见 §12.2 Multi-partition data processing，p514）。

###### Reprocessing data for application evolution（p496）

在维护派生数据时，**批处理与流处理都有用**：

- **流处理**让输入中的变化**以很低的延迟**反映到派生视图上；
- **批处理**允许**重处理大量累积的历史数据**，以便在既有数据集上派生出新的视图。

> [!abstract] 重处理 = 演进系统的机制（p496）
> 特别是，**重处理既有数据为「维护一个系统、把它演进到支持新特性与变化的需求」提供了一个好机制**（见第 4 章）。
> - **没有重处理**时，schema 演进**仅限于简单变更**，例如**给一条记录增加一个新的可选字段**，或**增加一种新的记录类型**——**无论**是在 **schema-on-write** 还是在 **schema-on-read** 的语境下都是如此（见 §Schema flexibility in the document model，p39）。
> - **有了重处理**，就可以把数据集**重构成一个完全不同的模型**，以更好地服务于新需求。

> [!note] 原书边栏：Schema Migrations on Railways（p496）
> 大规模「schema 迁移」**并非只发生在计算机系统里**。例如**19 世纪英国铁路建设早期**，对**轨距**（两条钢轨之间的距离）存在各种相互竞争的标准；**为一种轨距建造的火车无法在另一种轨距的轨道上行驶**，这限制了铁路网中可能的互联互通 [9]。
> **1846 年**终于确定了单一的**标准轨距**之后，其他轨距的轨道必须被改造——**但你如何做到这一点，而不把铁路线停运几个月甚至几年？**
> **解法**：先通过**加一条第三轨**，把轨道改造成**双轨距（dual gauge）或混合轨距（mixed gauge）**。这个改造可以**逐步地**完成；改造好之后，**两种轨距的火车都能在这条线路上跑**（各自使用三根钢轨中的两根）。**最终**，一旦所有火车都改成了标准轨距，**提供非标准轨距的那根钢轨就可以被拆掉**。
> 用这种方式**「重处理」既有轨道**、并让**新旧版本并存**，使得**在数年时间里逐步改变轨距成为可能**。尽管如此，这仍是一项昂贵的工程——**这也正是为什么非标准轨距今天依然存在**，例如旧金山湾区的 **BART** 系统使用的轨距就与美国的大部分地区不同。

**派生视图允许渐进式演进。** 如果你想重构一个数据集，**不必把迁移做成一次突然的切换**。相反，你可以**把旧 schema 与新 schema 作为「同一个底层数据之上的两个彼此独立的派生视图」并行维护**。然后你可以**先把少量用户切到新视图**，以测试其性能并发现 bug，同时大多数用户仍被路由到旧视图；**逐步**增加访问新视图的用户比例，**最终**丢掉旧视图 [10]。

> [!tip] 渐进式迁移最美的地方（p496）
> **这样一个渐进迁移的每一个阶段，在出问题时都很容易逆转：你始终有一个可以工作的系统可以回退到那里。**
> **通过降低「不可逆损害」的风险，你就能更有信心地向前推进，从而更快地改进你的系统** [11]。

###### The lambda architecture（p497）

如果**批处理被用来重处理历史数据**，而**流处理被用来处理最近的更新**，那么**如何把两者结合起来？Lambda 架构 [12]** 就是这个领域里一个获得了大量关注的提案。

> [!abstract] lambda 架构的核心
> - **输入数据应当通过「把不可变事件追加到一个持续增长的 dataset」来记录**，这与**事件溯源**类似（见 §11.2.3 Event Sourcing，p457）。**从这些事件派生出面向读的视图。**
> - lambda 架构建议**并行运行两个不同的系统**：一个批处理系统（如 **Hadoop MapReduce**）与一个独立的流处理系统（如 **Storm**）。
> - 在这条路线上：**流处理器**消费事件并**快速产生一个近似的视图更新**；**批处理器**稍后消费**同一批事件**，产生一个**修正后的派生视图版本**。
> - **设计理由**：**批处理更简单，因此更不容易出 bug**；而**流处理器被认为较不可靠、也更难做到容错**（见 §11.3.4 Fault Tolerance，p476）。此外，**流处理可以使用快速的近似算法，而批处理可以使用较慢的精确算法**。

> [!warning] 作者对 lambda 架构的批评（p497–498）
> lambda 架构是一个**有影响力的想法**，它**使数据系统的设计变得更好**——特别是**普及了「在不可变事件流上派生视图」与「需要时重处理事件」这两个原则**。但我认为它也有若干实际问题：
> 1. **必须维护同一份逻辑的两个实现**（分别跑在批处理与流处理框架里）是**显著的额外工作**。虽然像 **Summingbird** [13] 这样的库为「既能跑批处理也能跑流式」的计算提供了抽象，**调试、调优与维护两套不同系统的运维复杂性依然存在** [14]。
> 2. 由于**流管道与批管道产出各自独立的输出**，为了响应用户请求，它们**必须被合并**。如果这个计算只是「**在一个 tumbling window 上的简单聚合**」，这个合并还算容易；但如果视图是用**更复杂的操作**（例如 **join、sessionization**）派生的，**或者输出并不是时间序列**，合并就会**明显困难得多**。
> 3. 虽然拥有「重处理整个历史数据集」的能力很好，但**在大数据集上频繁这样做非常昂贵**。于是，**批管道往往不得不被设置成处理增量批**（例如每小时末处理「这一小时」的数据），而**不是重处理一切**——这就引出了 §11.3.2 Reasoning About Time（p468）讨论过的那些问题，例如**处理 straggler** 与**处理跨越批次边界的窗口**。而**给批计算做「增量化」会增加复杂性，使它更接近于流处理层，这与「让批层尽可能简单」的目标背道而驰。**

###### Unifying batch and stream processing（p498）

更近期的工作使我们**既能享受 lambda 架构的好处、又不承受它的坏处**——办法是：**允许批计算（重处理历史数据）与流计算（事件到达即处理）在同一个系统中实现** [15]。

把批处理与流处理统一到一个系统里，需要以下特性（它们**正变得日益普及**）：

1. **能够用「处理最近事件流的那个处理引擎」去重放历史事件**。例如**基于日志的消息代理**具备重放消息的能力（见 §Replaying old messages，p451），而且**某些流处理器可以从 HDFS 这样的分布式文件系统读取输入**。
2. **流处理器的 exactly-once 语义**——即**确保输出与「没有发生故障时」一样**，即使事实上确实发生了故障（见 §11.3.4 Fault Tolerance，p476）。如同批处理一样，这要求**丢弃任何失败任务的部分输出**。
3. **按事件时间（而不是按处理时间）做窗口的工具**，因为**在重处理历史事件时，处理时间是毫无意义的**（见 §11.3.2 Reasoning About Time，p468）。例如 **Apache Beam** 提供了表达这类计算的 API，它随后可以用 **Apache Flink** 或 **Google Cloud Dataflow** 来运行。

> [!question] 第 12.1 节自测
> 1. 本章与前 11 章性质上有何不同？作者为什么改用第一人称？
> 2. 作者给出的本书目标是什么（第 1 章）？最后一章想达成什么？
> 3. 为什么不存在「通用」软件？这一点如何引出数据集成问题？
> 4. 作者说供应商不愿意说什么？读者应当靠什么读出字里行间之意？
> 5. 为什么「99% 的人只需要 X」这类说法没有说服力？举本书提到的几个数据使用场景说明多样性。
> 6. 为什么 OLTP 数据库常常需要与全文搜索索引集成？为什么不直接用搜索索引作为记录系统？
> 7. 为什么说「谁负责决策写顺序」是关键？CDC 作为唯一更新途径带来什么好处？
> 8. 状态机复制在这里的应用是什么？为什么 CDC 与事件溯源选哪个不如「决定全序」重要？
> 9. 分布式事务与基于日志的派生数据在「决定顺序」与「保证恰好一次」上的差异是什么？
> 10. 为什么分布式事务通常能提供线性一致性而日志派生系统不能？作者对 XA 的评价是什么？
> 11. 作者为什么说「告诉所有人忍着点接受最终一致性」是不建设性的？他承诺在后面讨论什么？
> 12. 构造全序日志在四种场景下为什么会失败（分区吞吐 / 多数据中心 / 微服务 / 离线客户端）？
> 13. 「决定全序 = 全序广播 = 共识」这句话的含义是什么？当前共识算法的可扩展性局限是什么？
> 14. 在什么情况下缺少全序不是问题？什么叫「按 object ID 路由到同一分区以获得全序」？
> 15. 用「删除好友后抱怨前任」的例子说明因果依赖如何被丢失？三种可能的缓解思路分别是什么？
> 16. 批流处理的输出有哪些共同点？它们的根本区别是什么？Spark 与 Flink 分别如何把两者叠起来？
> 17. 为什么 microbatching 在 hopping/sliding window 上表现可能很差？
> 18. 「确定性纯函数」这条原则给批处理带来了哪三重好处？
> 19. 为什么异步派生比同步（分布式事务式）更健壮？跨分区二级索引为何也更偏好异步维护？
> 20. 为什么「重处理」是 schema 演化的关键？没有它时 schema 演进局限在哪里？
> 21. 铁路轨距迁移的故事与渐进式迁移的共同原理是什么？为什么说「每阶段可逆」很有价值？
> 22. lambda 架构的核心两层是什么？其设计理由是什么（批处理更简单 vs 流处理更不可靠）？
> 23. 作者对 lambda 架构的三条批评分别是什么？
> 24. 统一批流处理需要哪三个特性？为什么按事件时间做窗口是必需的？

#### 12.2 Unbundling Databases（p499）

在**最抽象的层面**上，**数据库、Hadoop 与操作系统都在执行相同的职能**：**它们存储某些数据，并且允许你处理和查询这些数据** [16]。数据库把数据存在**某种数据模型的记录**里（表中的行、文档、图中的顶点等），而操作系统的文件系统把数据存在**文件**里——但**在它们的核心处，两者都是「信息管理」系统** [17]。正如我们在第 10 章所见，**Hadoop 生态在某种程度上就像是分布式版本的 Unix**。

当然，实践中存在很多差异。例如**许多文件系统并不能很好地应付一个含有 1000 万个小文件的目录**，而**一个含有 1000 万条小记录的数据库则完全正常、毫不稀奇**。尽管如此，**操作系统与数据库之间的这些相似与差异仍然值得探索**。

> [!abstract] 两种信息管理哲学的对立（p499）
> **Unix 与关系数据库是以截然不同的哲学来处理信息管理这个问题的。**
> - **Unix** 把自己的宗旨看作**给程序员提供一个逻辑清晰、但相当底层的硬件抽象**；
> - **关系数据库**则想**给应用程序员一个高层抽象**，用以隐藏磁盘上的数据结构、并发、崩溃恢复等等复杂性。
>
> 结果是：**Unix 发展出了「管道」和「只是字节序列」的文件**；**数据库发展出了 SQL 与事务。**
>
> **哪种方式更好？当然取决于你要什么。**
> - **Unix「更简单」**的意义在于：**它是包装硬件资源的一层相当薄的壳**；
> - **关系数据库「更简单」**的意义在于：**一条简短的声明式查询就能调动大量强大的基础设施**（查询优化、索引、join 方法、并发控制、复制等），而**查询的作者并不需要理解实现细节**。
>
> 这两种哲学之间的紧张关系**持续了几十年**（Unix 与关系模型都诞生于 1970 年代初）**并且至今仍未解决**。例如，**我会把 NoSQL 运动理解为：想把 Unix 式的「底层抽象」路径应用到分布式 OLTP 数据存储这个领域。**
> 本节我尝试**调和这两种哲学**，希望**能兼取二者之长**。

##### 12.2.1 Composing Data Storage Technologies（p499）

在这本书的进程里，我们讨论过**数据库提供的各种特性及其工作原理**，包括：

- **二级索引**：让你**基于某个字段的值**高效地搜索记录（见 §Other Indexing Structures，p85）；
- **物化视图**：查询结果的一种**预计算缓存**（见 §Aggregation: Data Cubes and Materialized Views，p101）；
- **复制日志**：让**其他节点上的数据副本保持最新**（见 §Implementation of Replication Logs，p158）；
- **全文搜索索引**：允许在文本中做关键词搜索（见 §Full-text search and fuzzy indexes，p88），并且**内置于一些关系数据库**中 [1]。

在第 10、11 章里出现了类似主题：构建全文搜索索引（见 §The Output of Batch Workflows，p411）、物化视图维护（见 §Maintaining materialized views，p467）、以及把变更从数据库复制到派生数据系统（见 §Change Data Capture，p454）。

**看来，「数据库内置的那类特性」与「人们用批处理与流处理器构建出来的派生数据系统」之间，存在着平行关系。**

###### Creating an index（p499）

想一想当你在关系数据库里运行 **CREATE INDEX** 创建一条新索引时会发生什么：

1. 数据库必须**扫过该表的一个一致性快照**，挑出**被索引字段的所有值**，**排序**，并**写出索引**；
2. 然后它必须**处理「自该一致性快照被取出之后」所产生的那批积压写入**（假定创建索引期间表没有被锁住，因此写入可以继续发生）；
3. 一旦这件事完成，数据库**必须在任何事务写该表时继续保持索引最新**。

> [!tip] 这三步我们全都见过（p499）
> 这个过程**与建立一个新的 follower 副本惊人地相似**（见 §Setting Up New Followers，p155），也**与在流式系统里给 CDC 做引导非常相似**（见 §Initial snapshot，p455）。
> **每当你执行 CREATE INDEX，数据库本质上就是在重处理既有数据集**（正如 §Reprocessing data for application evolution，p496 所讨论的），**并把这条索引派生为既有数据之上的一个新视图**。
> 这里既有数据**可能是状态的一份快照**，而**不是所有曾发生过的变更的日志**——但**这两者是密切相关的**（见 §11.2.4 State, Streams, and Immutability，p459）。

###### The meta-database of everything（p500）

从这个角度看，我认为**横跨整个组织的数据流开始看起来像一个巨大的数据库** [7]。**每当一个批处理、流处理或 ETL 过程把数据从一个地方、一种形式搬运到另一个地方、另一种形式时，它就像是在扮演「让索引或物化视图保持最新」的那个数据库子系统。**

这样看，**批处理与流处理器就像是「触发器、存储过程与物化视图维护例程」的精巧实现**。它们所维护的那些派生数据系统**就像是不同的索引类型**。举例来说，一个关系数据库可能支持 **B-tree 索引、哈希索引、空间索引**（见 §Multi-column indexes，p87）以及其他类型的索引；而**在新兴的「派生数据系统」架构里，我们不是在某一个集成的数据库产品里把这些设施实现为特性，而是由各种不同的软件来提供它们**——它们**运行在不同的机器上**，**由不同的团队来管理**。

那么这些发展会把我们带向何方？**如果我们从「没有任何单一数据模型或存储格式适合所有访问模式」这个前提出发**，我推测**有两条途径**可以把不同的存储与处理工具**仍然组合成一个有凝聚力的系统**：

> [!abstract] 两条途径：联邦（统一读）与解绑（统一写）
> **Federated databases: unifying reads（p500）**
> 可以**对多种多样的底层存储引擎与处理方法提供一个统一的查询接口**——这种办法被称为**联邦数据库（federated database）**或 **polystore** [18, 19]。例如 **PostgreSQL 的 foreign data wrapper 特性**就符合这一模式 [20]。
> **需要专门数据模型或查询接口的应用，仍可以直接地访问底层存储引擎**；而**想把来自不同地方的数据组合起来的用户，则可以通过这个联邦接口轻松地做到**。
> 联邦查询接口**遵循的是关系传统**：**一个集成的系统、高级的查询语言、优雅的语义，但实现复杂。**
>
> **Unbundled databases: unifying writes（p501）**
> **联邦解决的是「跨若干不同系统做只读查询」的问题，但它对「跨这些系统同步写」没有好的答案。** 我们说过，**在单一数据库之内，创建一致的索引是一项内置特性**。当我们**组合若干存储系统**时，我们**同样需要确保所有数据变更最终都能抵达所有正确的地方，即使在故障面前也是如此**。
> **让「可靠地把存储系统接在一起」变得更容易（例如通过 CDC 与事件日志），就像是把数据库的索引维护特性「解绑」（unbundle）出来**，使其**能够跨异构技术同步写** [7, 21]。
> 解绑的做法**遵循的是 Unix 传统**：**小而专的工具** [22]，通过**一个统一的底层 API（管道）通信**，并且**可以使用一种更高层的语言（shell）来组合** [16]。

###### Making unbundling work（p501）

**联邦与解绑是同一枚硬币的两面**：把各式各样的组件**组合成一个可靠、可扩展、可维护的系统**。**联邦式的只读查询需要把一个数据模型映射成另一个**，这需要动些脑筋，但**归根到底是一个相当可控的问题**。我认为**让对若干存储系统的写保持同步才是更难的工程问题**，因此我会把注意力放在它上面。

> [!abstract] 同步写：为什么作者不选跨异构存储的分布式事务（p501）
> 同步写的**传统做法要求跨异构存储系统的分布式事务** [18]，而**我认为这是错误的解法**（见 §Derived data versus distributed transactions，p492）。
> **在单一存储或流处理系统内部，事务是可行的**；但**当数据跨越不同技术之间的边界时，我相信「带幂等写的异步事件日志」是一种远比它更健壮、也远比它实用的办法。**
> 例如，**某些流处理器内部使用分布式事务来实现 exactly-once 语义**（见 §Atomic commit revisited，p477），这**可以工作得相当好**。然而，**当一个事务必须涉及由不同人群编写的系统时**（例如数据从流处理器被写入一个分布式键值存储或搜索索引），**缺少一个标准化的事务协议会使集成困难得多**。
> **「带幂等消费者的有序事件日志」是一个简单得多的抽象**（见 §Idempotence，p478），因此**在异构系统之间实现起来要可行得多** [7]。

> [!tip] 基于日志的集成的最大优势：松耦合（p501–502）
> 它在两个层面上体现出来：
> **1. 系统层面**：**异步事件流让整个系统对「个别组件的中断或性能下降」更加鲁棒。** 如果某个消费者变慢或失效，**事件日志可以缓冲消息**（见 §Disk space usage，p450），使得**生产者与任何其他消费者都能不受影响地继续运行**；出故障的消费者修好之后**可以追上来，因此不会漏掉任何数据，而故障被控制在局部**。
> 相比之下，**分布式事务的同步交互倾向于把局部故障升级为大规模失败**（见 §Limitations of distributed transactions，p363）。
> **2. 人的层面**：**解绑数据系统允许不同的软件组件与服务，由不同的团队各自独立地开发、改进与维护。** 专业化使每个团队**专注于把一件事做好**，并**通过定义良好的接口与其他团队的系统对接**。**事件日志提供的接口强大到足以捕获相当强的一致性属性**（得益于事件的**持久性**与**顺序性**）**，同时又通用到几乎适用于任何类型的数据**。

###### Unbundled versus integrated systems（p502）

如果解绑**真的成为未来的方式**，**它并不会取代现在形态的数据库——它们仍将被一如既往地需要**。数据库**仍然被流处理器用来维护状态**，也**被用来服务针对批处理与流处理输出的查询**（见 §The Output of Batch Workflows，p411 与 §11.3 Processing Streams，p464）。**专门的查询引擎对特定负载仍将继续重要**：例如 **MPP 数据仓库中的查询引擎是为探索式分析查询而优化的**，并把这类负载处理得非常好（见 §Comparing Hadoop to Distributed Databases，p414）。

> [!warning] 不要为了解绑而解绑：复杂性的真实代价（p502–503）
> **运行若干不同的基础设施件，这个复杂性本身可能就是个问题**：**每一款软件都有自己的学习曲线、配置问题与运维怪癖**，因此**值得尽可能少地部署「活动部件」**。
> 而且，**一个单一的集成软件产品，在它为之所设计的那些负载上，往往能够比「你用应用代码把若干工具组合起来的系统」取得更好、更可预测的性能** [23]。正如我在前言中说过的：**为用不上的规模去做构建，是浪费精力**，而且**可能把你锁进一个不灵活的设计里**——**这实际上就是一种过早优化**。
>
> **解绑的目标不是在特定负载上与单个数据库比拼性能**，而是**让你能够组合若干不同的数据库，从而在「比任何单一软件所能覆盖的、更广得多的工作量范围」内取得良好性能**。**它关乎的是广度（breadth），而不是深度（depth）**——这一点与 §Comparing Hadoop to Distributed Databases（p414）讨论过的「存储与处理模型的多样性」一脉相承。
>
> 因此，**如果存在某一项技术能够满足你的一切需求**，你**最好就直接使用那个产品**，而**不要试图用更低层的组件自己重新实现它**。**只有当你没有任何单一软件能满足全部需求时，「解绑 + 组合」的优势才会显现出来。**

###### What's missing?（p503）

组合数据系统的工具正在变好，但我认为**还缺了一个重要部分**：**我们还没有「解绑版数据库」所对应的那个 Unix shell**——即**一种用于以简单且声明式的方式组合存储与处理系统的高级语言**。

> [!question] 作者想要的东西（p503）
> 例如，我特别希望我们能**只要简单地声明 `mysql | elasticsearch`**（**类比 Unix 管道** [22]）就好——**这将是 `CREATE INDEX` 的「解绑版等价物」**：它会**把 MySQL 数据库中的所有文档取出并在 Elasticsearch 集群里建立索引**；然后**持续捕获对该数据库所做的所有变更，并自动把它们应用到搜索索引上，而我们完全不必编写定制的应用代码**。这种集成**对几乎任何类型的存储或索引系统都应该是可行的**。
> 类似地，**能够更容易地预计算并更新缓存**也会很好。回想一下：**物化视图本质上就是一个预计算的缓存**，所以你可以想象**通过声明式地为复杂查询指定物化视图来创建缓存**——包括**图上的递归查询**（见 §Graph-Like Data Models，p49）与**应用逻辑**。这个领域已有有趣的早期研究，例如 **differential dataflow** [24, 25]，我希望这些想法能最终进入生产系统。

##### 12.2.2 Designing Applications Around Dataflow（p504）

通过「**组合专门的存储与处理系统 + 应用代码**」来解绑数据库的做法，在我 2014 年一个会议演讲标题 [27] 之后，也被称为 "**database inside-out**"（把数据库翻出来）的做法 [26]。

> [!note] 作者的自我限定 + 思想渊源（p504）
> 然而，**把它称作一种「新架构」未免太夸张了。我更倾向于把它看作一种设计模式、一个讨论的起点**；我们给它一个名字，**只是为了能更好地谈论它**。
> **这些想法并不是我的**；它们只是**他人想法的汇集**，而我认为我们应当从中学习。特别地，它与这些领域有大量重叠：**数据流语言**如 **Oz** [28] 与 **Juttle** [29]；**函数式响应式编程（FRP）语言**如 **Elm** [30, 31]；以及**逻辑编程语言**如 **Bloom** [32]。（*"unbundling"* 这个术语在本语境下由 **Jay Kreps** 提出 [7]。）
>
> **就连电子表格都具备比大多数主流编程语言领先得多的数据流编程能力** [33]。在电子表格里，你可以在一个单元格里放一个公式（例如某一列单元格的求和），**每当该公式的任一输入发生变化，公式的结果就被自动重算**。
> **这正是我们在数据系统层面想要的东西**：**当数据库中的一条记录发生变化时，我们希望该记录的任何索引都被自动更新，任何依赖于该记录的缓存视图或聚合都被自动刷新。** 你**不应该**操心这种刷新在技术上是如何发生的，而**应该能够简单地相信它能正确工作**。
> 因此我认为，**多数数据系统仍然可以从 VisiCalc 早在 1979 年就已具备的那些特性中学到东西** [34]。与电子表格的差别在于：**今天的数据系统需要具备容错性、可扩展性，并且要持久地存储数据**；它们还需要**能够集成由不同人群在不同时期编写出来的各种技术，并复用既有的库与服务**——**指望所有软件都用某一门特定的语言、框架或工具来开发，是不现实的。**

###### Application code as a derivation function（p505）

当一个数据集从另一个数据集派生出来时，它会**经过某种转换函数**。例如：

| 派生数据集 | 转换函数 |
|---|---|
| **二级索引** | 对基表里的每一行/文档，**挑出被索引的列/字段中的值，并按这些值排序**（假定是 **B-tree 或 SSTable** 这类按键排序的索引，见第 3 章） |
| **全文搜索索引** | 先应用各种**自然语言处理函数**（**语种检测、分词、词干提取或词形还原、拼写纠正、同义词识别**），再构建一个用于高效查找的**数据结构（如倒排索引）** |
| **机器学习系统里的模型** | 可以把模型视为**通过对训练数据应用各种「特征提取与统计分析」函数而派生出来的**；当模型被应用到新输入上时，**模型的输出是从「输入」与「模型」派生的**（因此**间接地**也是从训练数据派生的） |
| **缓存** | 常常包含**以「即将显示在 UI 中的形式」组织的数据聚合**；因而填充缓存**需要知道 UI 里引用了哪些字段**；**UI 的变化可能要求你更新「缓存如何填充」的定义并重建缓存** |

> [!abstract] 「自定义派生函数」正是数据库力不从心之处（p505）
> **二级索引的派生函数太常被需要了**，因此它作为**核心特性**内置于许多数据库中，你只要说一句 **CREATE INDEX** 就能召唤它。
> 而对于**全文索引**，针对常见语言的**基本语言学特性**可能被内置到数据库里，但**更复杂的特性往往需要特定于领域的调优**。在机器学习中，**特征工程是出了名的高度依赖具体应用**，而且**常常必须纳入关于用户交互与应用部署的详细知识** [35]。
> **当创建派生数据集的函数不是「创建二级索引」那种标准的千篇一律（cookie-cutter）函数时，就需要自定义代码来处理那些「特定于应用的方面」。而这段自定义代码，恰恰就是许多数据库挣扎的地方。**
> 虽然关系数据库普遍支持**触发器、存储过程与用户定义函数**（可以用它们在数据库内部执行应用代码），但它们**在数据库设计中多少都是些「事后补丁」**（见 §Transmitting Event Streams，p440）。

###### Separation of application code and state（p505）

理论上，**数据库可以像操作系统那样成为任意应用代码的部署环境**。然而**实践中它们已被证明非常不适合这个用途**——它们**不能很好地契合现代应用开发的需求**，例如**依赖与包管理、版本控制、滚动升级、可演化性、监控、指标、调用网络服务，以及与外部系统的集成**。

> [!tip] 专业化分工 + 一个程序员笑话（p505–506）
> 另一方面，**部署与集群管理工具**（例如 **Mesos、YARN、Docker、Kubernetes** 等）**正是专门为「运行应用代码」这一目的而设计的**。**由于专注于把一件事做好，它们能比「把执行用户定义函数当作众多特性之一」的数据库做得好得多。**
> 我认为**让系统的某些部分专门负责持久数据存储、另一些部分专门负责运行应用代码，是有道理的**。**这两者可以交互，同时保持彼此的独立。**
> 今天大多数 Web 应用被部署为**无状态服务**：**任何用户请求都可以被路由到任何一台应用服务器**，而**服务器在发出响应之后就把关于该请求的一切忘掉**。这种部署风格很方便（服务器可以随意增删），但**状态必须落在某处——通常是数据库**。潮流一直是**把无状态的应用逻辑与状态管理（数据库）分开**：**不把应用逻辑放进数据库，也不把持久状态放进应用** [36]。
> 正如函数式编程社区里的人爱开玩笑说的：**「我们相信 Church 与 state 的分离」** [37]。<sup>i</sup>
> <sup>i</sup> 解释一个笑话很少能让笑话变得更好，但我不想让任何人觉得被冷落：**这里的 Church 指的是数学家 Alonzo Church**，他创造了 **lambda 演算**——一种早期计算形式，是多数函数式编程语言的基础。**lambda 演算没有可变状态**（即没有可被覆写的变量），因此可以说：**可变状态是与 Church 的工作相分离的**。（原书脚注。）

> [!question] 「被动的可变变量」模型有什么毛病？（p506）
> 在这个典型的 Web 应用模型里，**数据库充当一种「可以通过网络同步访问的可变共享变量」**：应用可以读它、更新它，而数据库负责**让它变得持久、提供一定的并发控制与容错**。
> 然而，**在大多数编程语言中，你不能订阅一个可变变量的变化——你只能周期性地去读它**。不同于电子表格，**这个变量的读者们不会在它的值变化时得到通知**。（**当然你可以在自己的代码里实现这种通知——这就是所谓的观察者模式**——但**多数语言并没有把它作为内建特性**。）
> **数据库继承了这种对待可变数据的被动方式**：**如果你想知道数据库的内容是否发生了变化，通常你唯一的选择就是轮询**（即周期性地重复你的查询）。**订阅变更直到现在才刚刚开始作为一项特性出现**（见 §API support for change streams，p456）。

###### Dataflow: Interplay between state changes and application code（p507）

**用数据流的视角思考应用，意味着重新协商「应用代码」与「状态管理」之间的关系。** 我们**不再把数据库当作一个被应用随意摆布的被动变量**，而是**更多地思考「状态、状态变化、与处理它们的代码」这三者之间的相互作用与协作**：**应用代码在一处响应状态变化，从而在另一处触发状态变化。**

我们在 §11.2 Databases and Streams（p451）已经见过这条思路：**把数据库的变更日志当作一个我们可以订阅的事件流**。像 **actors** 这样的消息传递系统（见 §Message-Passing Dataflow，p136）也有「响应事件」这个概念；**早在 1980 年代，tuple spaces 模型就已经探索了用「观察状态变化并作出反应的进程」来表达分布式计算** [38, 39]。

如前所述，**数据库内部也在发生非常类似的事**：**一条 trigger 因数据变化而触发**，或**一个二级索引被更新以反映被索引表中的变化**。**解绑数据库意味着把这个想法拿出来，应用到「主数据库之外的派生数据集」的创建上**：缓存、全文搜索索引、机器学习、或分析系统。**为此我们可以使用流处理与消息系统。**

> [!warning] 维护派生数据 ≠ 传统的「异步作业执行」（p507）
> 需要牢记的关键是：**维护派生数据，与消息系统传统上为之设计的「异步作业执行」不是同一回事**（见 §Logs compared to traditional messaging，p448）：
> 1. **维护派生数据时，状态变化的顺序往往很重要**（如果若干个视图是从同一个事件日志派生的，它们**必须以相同的顺序处理事件，才能彼此保持一致**）。正如 §Acknowledgments and redelivery（p445）所讨论的，**许多消息代理在重投未确认的消息时并不具备这个性质**；而**双写则直接被排除在外**（见 §Keeping Systems in Sync，p452）。
> 2. **容错对派生数据而言是关键**：**哪怕只丢一条消息，都会导致派生数据集与它的数据源永久失步**。**消息投递与派生状态更新这两者都必须是可靠的。** 例如，**许多 actor 系统默认把 actor 的状态与消息保存在内存里**，因此**运行该 actor 的机器一旦崩溃，它们就丢了**。
>
> **稳定的消息顺序**与**容错的消息处理**是相当严格的要求，**但它们比分布式事务便宜得多、在运维上也健壮得多**。**现代流处理器可以在大规模上提供这些顺序与可靠性保证**，并且**允许把应用代码作为流算子来运行**。

###### Stream processors and services（p507）

当下流行的应用开发风格是**把功能拆解成一组通过同步网络请求（例如 REST API）通信的服务**（见 §Dataflow Through Services: REST and RPC，p131）。这种**面向服务的架构**相对于单一巨石应用的优势，**主要在于通过松耦合带来的组织级可扩展性**：**不同团队可以负责不同的服务**，只要这些服务能被独立部署与更新，**团队之间的协调成本就会降低**。

**把流算子组合成数据流系统，与微服务做法有很多相似的特征** [40]。然而，**底层的通信机制非常不同：单向的、异步的消息流，而不是同步的请求/响应交互。**

> [!tip] 汇率例子：为什么数据流方式更快也更鲁棒（p508）
> 除了 §Message-Passing Dataflow（p136）列举的那些优点（例如更好的容错性）之外，**数据流系统还能取得更好的性能**。举例：**一位顾客正在购买一件「以一种货币标价、却要以另一种货币支付」的商品**。为了做到货币换算，你需要知道**当前汇率**。这个操作可以用两种方式实现 [40, 41]：
> 1. **微服务做法**：处理这笔购买的代码**大概会去查询一个汇率服务或数据库**，以取得该货币的当前汇率。
> 2. **数据流做法**：处理购买的代码**事先订阅一个汇率更新流**，并在汇率发生变化时**把当前汇率记录到一个本地数据库里**。处理这笔购买时，它**只需要查询那个本地数据库**。
>
> 第二种做法**把「对另一个服务的一次同步网络请求」替换成了「对本地数据库的一次查询」**（这个数据库**可能就在同一台机器上，甚至在同一个进程里**）。<sup>ii</sup>
> **数据流做法不仅更快，而且对另一个服务的故障更鲁棒。最快、最可靠的网络请求，就是根本没有网络请求！** 我们**不再使用 RPC，而是拥有了一个「购买事件」与「汇率更新事件」之间的流 join**（见 §Stream-table join (stream enrichment)，p473）。
> <sup>ii</sup> 在微服务做法里，你确实**也可以在「处理购买的那个服务」里本地缓存汇率**来避免同步网络请求；但**为了让缓存保持新鲜，你仍然需要周期性地轮询更新后的汇率，或者订阅一个变更流**——**而这恰恰就是数据流做法本身。**

> [!warning] 但这个 join 是时间依赖的（p508）
> **如果购买事件在稍后被重处理，汇率已经变了。** 如果你想重建原始输出，就**必须取得购买当时那个历史汇率**。**无论你是去查询服务，还是订阅汇率更新流，你都必须处理这种时间依赖**（见 §Time-dependence of joins，p475）。
> **订阅一个变更流、而不是「需要时才去查询当前状态」，使我们更接近电子表格那样的计算模型：当某块数据发生变化时，任何依赖它的派生数据都能被迅速更新。** 围绕**时间依赖的 join** 等问题仍有许多开放性问题，但我相信**围绕数据流的想法来构建应用是一个非常有前途的方向**。

##### 12.2.3 Observing Derived State（p509）

抽象地看，上一节讨论的那些**数据流系统给了你一个「创建派生数据集（例如搜索索引、物化视图与预测模型）并保持它们最新」的过程**。我们把这个过程称为**写路径（write path）**：**每当某条信息被写入系统，它可能经过批处理与流处理的多个阶段，最终每一个派生数据集都被更新，以纳入被写入的数据**。**图 12-1** 展示了一个更新搜索索引的例子。

> [!info] 建议复习原书图表：第 509 页 - 图 12-1
> **在一个搜索索引中，写（文档更新）与读（查询）相遇。核心结论：派生数据集就是「写路径」与「读路径」相遇的那条边界，它代表了「写时要做多少工作」与「读时要做多少工作」之间的权衡。**

但我们**究竟为什么要在一开始创建这个派生数据集**？多半是因为**你想在之后某个时候再次查询它**。这就是**读路径（read path）**：**在服务一个用户请求时，你从派生数据集里读取，也许再对结果做一些处理，然后构造给用户的响应。**

> [!abstract] 写路径 + 读路径 = 数据的完整旅程（p509）
> **两者合起来，写路径与读路径涵盖了数据的整个旅程**——**从它被采集的那一点，到它被消费的那一点（多半是被另一个人消费）**。
> - **写路径**是这段旅程中**被预计算**的那部分——即**数据一进来就被急切地（eagerly）完成**，无论有没有人要求看它。
> - **读路径**是**只有在有人要求时才发生**的那部分。
> - 如果你熟悉函数式编程语言，你会注意到：**写路径类似于及早求值（eager evaluation），读路径类似于惰性求值（lazy evaluation）。**
>
> **派生数据集正是写路径与读路径相遇的地方**（图 12-1）。**它代表了「写时需要完成的工作量」与「读时需要完成的工作量」之间的一种权衡。**

###### Materialized views and caching（p509）

**全文搜索索引是个好例子**：**写路径更新索引，读路径在索引中搜索关键词**。**读和写都要做一定的工作**：

- **写**需要**更新文档中出现的所有 term 的索引条目**；
- **读**需要**搜索查询中每个词**，并**应用布尔逻辑**去找出**包含了查询中所有词的文档（AND 操作符）**，或者**每个词的任意同义词（OR 操作符）**。

> [!tip] 三种可能的「写路径 / 读路径」边界
> | 方案 | 写路径 | 读路径 |
> |---|---|---|
> | **完全没有索引**（像 grep 一样扫描所有文档） | **更少的工作**（没有索引要更新） | **多得多的工作**（要扫描全部文档；一旦文档数量很大就会非常昂贵） |
> | **有索引** | 更新文档中所有 term 的索引条目 | 搜索每个查询词 + 应用布尔逻辑 |
> | **预计算所有可能查询的结果** | **极其昂贵**：**可能被问到的查询集合是无限的**，因此预计算所有可能的搜索结果**需要无限的时间与存储空间**——这显然行不通<sup>iii</sup> | 几乎不做事：不需要布尔逻辑，只要找到并返回结果 |
>
> <sup>iii</sup> 不那么打趣地说：**在假定语料库有限的前提下，「有非空结果的、互不相同的搜索查询」的集合其实是有限的**——但**它会随语料中 term 的数量呈指数级增长**，所以仍然是个坏消息。
>
> **另一个折中选项**：**只为一组固定的、最常见的查询预计算搜索结果**（这样它们可以很快被服务，无需走索引），而**不常见的查询仍由索引来服务**。这通常被称为**常见查询的缓存**，但**我们也可以把它叫作一个物化视图**——因为**当出现了本应被纳入某个常见查询结果的新文档时，它同样需要被更新**。

> [!abstract] 一句话总结（p510）
> 从这个例子可以看出：**索引并不是「写路径与读路径之间唯一可能的边界」。**
> **缓存常见的搜索结果是可能的；在文档数量很少时，像 grep 那样不用索引地扫描也是可能的。这样看来，缓存、索引与物化视图的角色其实很简单：它们只是在移动「读路径与写路径之间的那条边界」。它们让我们能够通过在写路径上预计算结果而多做些工作，从而在读路径上省些力气。**
>
> 事实上，**「写路径与读路径之间的这条边界」正本书开头 §Describing Load（p11）那个 Twitter 例子讨论的主题**：在那个例子里我们还看到，**对于名人（celebrities）与普通用户，这条边界可能被画在不同的位置上**。**500 页之后，我们已经绕了一整圈、回到了原点！**

###### Stateful, offline-capable clients（p511）

我发现「**写路径与读路径之间的边界**」这个想法很有意思，因为**我们可以讨论移动这条边界，并探索这种移动在实践中意味着什么**。让我们换一个语境来看看这个想法。

过去二十年里 Web 应用的巨大流行，使我们对应用开发形成了一些**很容易被当作理所当然的假设**。特别是 **client/server 模型**——**客户端基本上是无状态的，而服务器拥有对数据的权威**——**实在太常见了，以至于我们几乎忘了还有其他可能性存在**。然而**技术在持续前进**，我认为**时不时地质疑一下现状是很重要的**。

- 传统上，**Web 浏览器是无状态客户端**，**只有当你有互联网连接时它才能做有用的事**（基本而言，你离线时能做的唯一一件事，就是**在你此前在线时加载过的那个页面上上下滚动**）。
- 然而，近年的 **"single-page" JavaScript Web 应用**获得了大量**有状态能力**，包括**客户端侧的用户界面交互**与**浏览器中的持久本地存储**。**移动 App** 同样可以在设备上存放大量状态，并且**大多数用户交互都不需要到服务器走一个来回**。
- 这些能力的变化带来了对 **offline-first（离线优先）应用**的重新兴趣：**尽可能使用同一台设备上的本地数据库来完成工作、不要求互联网连接**，并**在有网络连接时在后台与远程服务器同步** [42]。由于**移动设备常常只有缓慢且不可靠的蜂窝网络连接**，如果**用户界面不必等待同步的网络请求**、并且**App 大体上能离线工作**（见 §Clients with offline operation，p170），这对用户来说是一大优势。

> [!tip] 抛开「无状态客户端 ↔ 中心数据库」这个假设（p511）
> 当我们不再假定「无状态客户端对着一个中心数据库说话」，而是**转向把状态维护在最终用户的设备上**时，**一个充满新机会的世界就打开了**。
> 特别地，我们可以**把设备上的状态看作是服务器状态的一份缓存**。**屏幕上的那些像素，是客户端 App 中「模型对象」之上的一个物化视图；而那些模型对象，又是某个远端数据中心里状态的一份本地副本** [27]。

###### Pushing state changes to clients（p511）

在一个典型的网页里，如果你在浏览器中加载了页面，而**随后服务器上的数据发生了变化**，那么**浏览器在你重新加载页面之前是不会察觉这个变化的**。浏览器**只在某一个时间点读取数据，并假定它是静态的**——它**并没有订阅来自服务器的更新**。因此，**设备上的状态是一份陈旧的缓存，除非你显式地轮询变更，否则它不会被更新**。（**像 RSS 这类基于 HTTP 的 feed 订阅协议，真的只是轮询的一种基本形式而已。**）

> [!note] 从请求/响应走向推送（p511–512）
> 更近期的协议已经**超越了 HTTP 基本的请求/响应模式**：**server-sent events（EventSource API）**与 **WebSockets** 提供了这样的通信通道——**Web 浏览器可以与服务器保持一条打开的 TCP 连接，只要连接还维持着，服务器就能主动向浏览器推送消息**。
> 这为服务器**主动告知最终用户客户端「它所本地存储的状态发生了何种变化」**提供了机会，从而**降低了客户端状态的陈旧程度**。
> 用我们「写路径 / 读路径」的模型来说：**主动把状态变化一路推送到客户端设备，意味着把写路径一路延伸到了最终用户。** 当客户端**第一次初始化**时，它**仍然需要使用读路径来获取它的初始状态**；但此后，它就可以**依赖服务器发来的一串状态变化**。
> 我们围绕流处理与消息传递所讨论的那些想法，**并不局限于只在数据中心里运行**：我们可以把这些想法推得更远，**一直延伸到最终用户的设备上** [43]。

> [!tip] 客户端会离线——但这个问题我们已经解决过了（p512）
> 设备在某些时间会处于离线状态，在此期间**无法收到任何来自服务器的状态变更通知**。
> **但我们已经解决过这个问题**：在 §11.1.2 Consumer offsets（p449）中我们讨论过，**一个基于日志的消息代理的消费者，如何在失效或断连之后重新连接，并确保不会漏掉它断连期间到达的任何消息**。
> **同样的技术也适用于单个用户——在这种情况下，每台设备都是一个「小型事件流」的小订阅者。**

###### End-to-end event streams（p512）

近期用于开发**有状态客户端与用户界面**的工具，例如 **Elm 语言** [30] 与 **Facebook 的 React / Flux / Redux 工具链** [44]，**已经在通过订阅「代表用户输入或服务器响应的事件流」来管理客户端内部的状态**，其结构**类似于事件溯源**（见 §Event Sourcing，p457）。

> [!abstract] 端到端的写路径（p512）
> **把这个编程模型再往前推一步——让服务器也能把状态变化事件推送进这条客户端侧的事件管道——会是非常自然的。** 于是，**状态变化可以流经一条端到端的写路径**：**从「一台设备上触发了状态变化的那个交互」出发，经由事件日志、穿过若干个派生数据系统与流处理器，一路抵达另一个设备上某个正在观察该状态的人的用户界面。**
> 这些状态变化**可以被相当低延迟地传播——比如说端到端低于一秒**。
> 有些应用，例如**即时通讯与在线游戏，已经具备了这样一种「实时」架构**（这里指的是交互延迟很低的那种「实时」，**而不是** §Response time guarantees，p298 那种硬实时）。**但为什么我们不把所有应用都建成这样呢？**

> [!warning] 困难在于根深蒂固的假设（p512）
> 挑战在于：**「无状态客户端 + 请求/响应交互」这个假设，已经被非常深地焊进了我们的数据库、库、框架与协议之中。**
> **许多数据存储支持「一个请求返回一个响应」这种读写操作，但提供「订阅变更」能力的就要少得多**——所谓订阅，就是**一个请求随时间返回一串响应**（见 §API support for change streams，p456）。
> **为了把写路径一路延伸到最后的用户端，我们需要从根本上重新思考构建许多这类系统的方式：从请求/响应式的交互，转向发布/订阅式的数据流** [27]。我认为**更灵敏的用户界面与更好的离线支持所带来的好处，值得这一番努力**。如果你正在设计数据系统，**我希望你能记住「订阅变更」这个选项，而不只是「查询当前状态」**。

###### Reads are events too（p513）

我们讨论过这样一种情形：**当一个流处理器把派生数据写入某个存储（数据库、缓存或索引），而用户请求去查询那个存储时，这个存储就充当了「写路径与读路径之间的边界」**。**这个存储允许对数据进行随机访问的读查询**；否则，要满足这样的查询就得**扫描整条事件日志**。

> [!note] 流处理器本身也可以变成一个简单的数据库（p513）
> 在很多情况下，**数据存储是与流系统相互分离的**。但请回想：**流处理器为了执行聚合与 join，也需要维护状态**（见 §11.3.3 Stream Joins，p472）。**这份状态通常被隐藏在流处理器内部**，但**有些框架也允许它被外部的客户端查询** [45]，从而**把流处理器本身变成了某种简单的数据库**。

我想把这个想法推得更远。就我们目前的讨论而言：**对存储的写要经过一条事件日志，而读则是直接打到「存放被查询数据的那些节点」上的瞬态网络请求**。**这是一个合理的设计，但不是唯一可能的设计。**

> [!abstract] 也把「读」表示为事件流（p513）
> **把读请求也表示成事件流，并把「读事件」与「写事件」都送过同一个流处理器，这是完全可能的**：**处理器通过「把一个读的结果发出到一个输出流」来响应读事件** [46]。
> 当**写与读都被表示为事件**、并且**被路由到同一个流算子去处理**时，我们**实际上就是在执行「读查询流」与「数据库」之间的一个 stream-table join**。
> - **读事件需要被发送到持有那份数据的那个数据库分区**（见 §Request Routing，p214）——**就像批处理与流处理器在做 join 时需要按同一个键对输入做共同分区（copartition）一样**（见 §Reduce-Side Joins and Grouping，p403）。
> - **「服务请求」与「执行 join」之间的这种对应关系是相当根本的** [47]。**一次性的读请求**只是**把这个请求穿过 join 算子，然后立刻把它忘掉**；而**一次订阅请求**则是**与 join 另一侧的「过去与未来的事件」进行的一个持久化的 join**。

> [!tip] 记录读事件的额外好处：因果依赖与数据溯源（p513）
> **记录一份读事件的日志，对于在整个系统中追踪因果依赖与数据溯源（data provenance）也可能带来好处**：它让你能够**重建「用户在做出某个特定决定之前看到了什么」**。
> 举例：在一个在线商店里，**展示给顾客的「预测送达日期」与「库存状态」，很可能影响他们是否选择购买某件商品** [4]。要分析这层联系，**你就需要记录用户那次「查询送达日期与库存状态」的结果**。
> 因此，**把读事件写入持久存储能够更好地追踪因果依赖**（见 §Ordering events to capture causality，p493），但它**会招致额外的存储与 I/O 成本**。**优化这类系统以减少这些开销，目前仍是一个开放的研究问题** [2]。**但如果你已经出于运维目的在记录读请求**（作为请求处理的一个副作用）**，那么把这份日志改成「请求的来源」，并不是什么巨大的改动。**

###### Multi-partition data processing（p514）

对于**只触及单个分区**的查询而言，**「把查询送过一条流、再收集一串响应」这套做法也许是杀鸡用牛刀**。然而，这个想法**为「需要组合若干分区数据的复杂查询」的分布式执行提供了可能性**——并且**可以复用流处理器已经提供的消息路由、分区与 join 基础设施**。

- **Storm 的 distributed RPC 特性支持这种用法模式**（见 §Message passing and RPC，p468）。例如它被用来**计算「在 Twitter 上有多少人看过某个 URL」**——即**所有转发过该 URL 的人的关注者集合的并集** [48]。由于 **Twitter 用户集合是分区的**，**这个计算需要组合来自许多分区的结果**。
- 这种模式的另一个例子出现在**欺诈防范**中：为了评估某次购买事件是否有欺诈风险，你可以**检查该用户的 IP 地址、电子邮件地址、账单地址、收货地址等等的信誉分**。**每一个这样的信誉数据库自身都是分区的**，因此**为某个具体的购买事件收集这些分数，需要与分区方式各不相同的数据集做一连串的 join** [49]。

> [!note] 什么时候该直接用数据库（p514）
> **MPP 数据库的内部查询执行图有着相似的特征**（见 §Comparing Hadoop to Distributed Databases，p414）。
> **如果你需要做这种多分区 join，使用一个本身就提供该特性的数据库，很可能比用流处理器去把它实现出来更简单。** 不过，**把查询当作流来处理，为实现「会撞上现成方案能力边界的大规模应用」提供了一个额外的选项。**

> [!question] 第 12.2 节自测
> 1. 为什么说数据库、Hadoop 与操作系统在最抽象层面上做同一件事？举「1000 万个小文件 vs 1000 万条小记录」说明实践差异。
> 2. Unix 与关系数据库在信息管理哲学上的对立是什么（薄封装 vs 高层抽象）？为什么说 NoSQL 是 Unix 式路线在 OLTP 领域的应用？
> 3. 数据库内置的哪四种特性与「用批/流处理器构建的派生数据系统」平行？
> 4. CREATE INDEX 的三步是什么？它们与建立新 follower、引导 CDC 的相似之处是什么？
> 5. 「跨整个组织的数据流看起来像一个巨大的数据库」这个说法的依据是什么？
> 6. 联邦数据库（统一读）与解绑数据库（统一写）分别解决什么问题？各自遵循什么传统？
> 7. 为什么联邦解决不了「跨系统同步写」？CDC 与事件日志在其中扮演什么角色？
> 8. 在什么范围内作者仍认可分布式事务（单一系统内部 / 流处理器内部）？跨异构系统时为什么改用「有序日志 + 幂等写」？
> 9. 「基于日志的集成」的松耦合在系统层面与人的层面分别体现为什么？
> 10. 作者为什么告诫不要过度解绑？「这实际上是一种过早优化」指什么？
> 11. 什么时候「解绑 + 组合」的优势才会显现？存在单一技术满足需求时应怎么做？
> 12. 作者说我们缺的是什么（解绑版 Unix shell）？`mysql | elasticsearch` 这个类比想要什么能力？
> 13. 「database inside-out」这个说法的来历与作者的态度是什么？它借鉴了哪些语言/社区的思想？
> 14. 为什么说多数数据系统仍可从 1979 年的 VisiCalc 学到东西？今天的额外要求有哪些（容错、可扩展、持久、跨技术集成）？
> 15. 四种派生数据集的转换函数分别是什么？为什么「自定义派生函数」是数据库的软肋？
> 16. 为什么数据库不适合作为应用代码的部署环境？专门的集群管理工具好在哪？
> 17. 「我们相信 Church 与 state 的分离」这个笑话怎么解释？
> 18. 数据库继承了编程语言对可变数据的哪种「被动」态度？想发现变更时传统上只能怎么办？
> 19. 为什么说「维护派生数据 ≠ 异步作业执行」？两条理由分别是什么？
> 20. 汇率例子中的微服务做法与数据流做法的差异是什么？为什么说「最快最可靠的网络请求就是没有网络请求」？这个 join 的时间依赖体现在哪里？
> 21. 写路径与读路径分别是什么？它们与急切求值/惰性求值的类比是什么？
> 22. 全文搜索索引的三种「写/读边界」分别是什么？为什么不能预计算所有查询的结果？
> 23. 缓存、索引与物化视图的共同作用是什么？这与第 1 章 Twitter 例子的关系是什么？
> 24. 有状态客户端为什么让作者重新思考写/读路径的边界？「像素是模型对象之上的物化视图」怎么理解？
> 25. 为什么传统的网页状态是「陈旧缓存」？server-sent events/WebSockets 改变了什么？
> 26. 客户端离线时该用什么已有技术解决（consumer offset）？
> 27. 端到端事件流的愿景是什么？为什么现在难做到（请求/响应根深蒂固）？
> 28. 把「读」也表示为事件意味着什么？为什么说它本质上是一个 stream-table join？一次性读与订阅请求有何区别？
> 29. 记录读事件对因果依赖与数据溯源有什么好处？代价是什么？
> 30. 多分区数据处理为什么可以复用流处理器基础设施？两个例子是什么（Twitter URL 覆盖人数 / 欺诈防范的多信誉库 join）？什么时候该直接用数据库？

#### 12.3 Aiming for Correctness（p515）

对于**只读取数据的无状态服务**，如果出了点问题并不是什么大不了的事：**你修好 bug 并重启服务，一切就恢复了正常**。**有状态系统（例如数据库）就没有这么简单**：**它们被设计成（或多或少）永久地记住东西**，因此**一旦出错，其影响也可能永久存在**——这意味着**它们需要更仔细的思考** [50]。

我们想要构建**可靠且正确的应用**（即**其语义被良好定义与理解的程序，即便面对各种故障**）。**大约四十年来，事务的那些属性——原子性、隔离性与持久性（第 7 章）——一直是构建正确应用的首选工具。**

> [!warning] 然而这些基础比它们看起来要弱
> - **弱隔离级别的混乱**就是明证（见 §Weak Isolation Levels，p233）。
> - 在某些领域，**事务被彻底抛弃**，被替换成效能更好、可扩展性更强、**但语义混乱得多的模型**（例如 §Leaderless Replication，p177）。
> - **一致性经常被谈论，却定义得很差**（见 §Consistency，p224 与第 9 章）。**有些人断言：为了更好的可用性，我们应当「拥抱弱一致性」**——而**对自己这句话在实践中究竟意味着什么缺乏清晰的认识**。
> - 对于一个如此重要的话题，**我们的理解与我们的工程方法却出人意料地脆弱**。例如，**要判断「在某个特定的事务隔离级别、或某个特定的复制配置下运行某个特定应用是否安全」，是非常困难的** [51, 52]。**许多简单的解决方案在「并发很低且没有故障」时看起来能正确工作，但在更严苛的环境下会暴露出大量微妙的 bug。**
> - 例如 **Kyle Kingsbury 的 Jepsen 实验** [53] 就凸显了**某些产品所宣称的安全性保证**与**它们在存在网络问题与崩溃时的实际行为**之间的巨大落差。**即便像数据库这样的基础设施产品本身没有问题，应用代码仍然需要正确地使用它们所提供的特性**——而**当配置难以理解时（弱隔离级别、法定人数配置等等恰恰如此），这是很容易出错的**。

> [!abstract] 两条分岔的路（p515）
> - 如果你的应用**能够容忍偶尔以不可预测的方式损坏或丢失数据**，生活就简单得多，你也许**只要交叉手指、祈求好运**就能蒙混过关。
> - 另一方面，**如果你需要更强的正确性保证**，那么**可串行化与原子提交是成熟的做法，但它们是有代价的**：**它们通常只能在单个数据中心内工作**（从而**排除了地理分布的架构**），并且**限制了你所能达到的规模与容错性质**。
>
> **虽然传统的事务做法不会消失，但我也认为：它并不是「让应用变得正确且能抵御故障」这件事的定论。** 本节我将提出若干**在数据流架构语境下思考正确性的方式**。

##### 12.3.1 The End-to-End Argument for Databases（p516）

**仅仅因为一个应用使用了「提供相对较强安全属性」的数据系统（例如可串行化事务），并不意味着这个应用就保证不会遭受数据丢失或损坏。** 例如：如果应用有一个 bug，**导致它写入了错误的数据、或从数据库中删除了数据**，**可串行化事务是救不了你的**。

这个例子也许看起来轻率，但**值得认真对待**：**应用 bug 会发生，人会犯错。** 我在 §11.2.4 State, Streams, and Immutability（p459）就用过这个例子来**主张不可变与 append-only 的数据**——因为**如果你剥夺了「有缺陷的代码销毁好数据」的能力，从这类错误中恢复就会更容易**。

**虽然不可变性有用，但它本身并不是万灵药。** 让我们看一个更微妙的数据损坏例子。

###### Exactly-once execution of an operation（p516）

在 §11.3.4 Fault Tolerance（p476）中我们遇到过一个叫 **exactly-once（或 effectively-once）语义**的想法。如果在处理某条消息时出了问题，你要么**放弃（丢弃这条消息——即承受数据丢失）**，要么**再试一次**。如果重试，就存在这样的风险：**它其实第一次就成功了，只是你没有得知这次成功**，于是**这条消息最终被处理了两次**。

> [!abstract] 「处理两次」就是一种数据损坏
> **就同一项服务向客户重复收费**（多收了钱），或者**把一个计数器自增了两次**（高估了某个指标），都是不希望发生的结果。
> 在这个语境下，**exactly-once 意味着这样来安排这个计算：它的最终效果与「没有发生故障时」一样**，即使**该操作确实因为某个故障而被重试过**。我们前面讨论过若干达到这个目标的做法。
>
> **其中最有效的办法之一是让这个操作幂等**（见 §Idempotence，p478）——即**确保无论它被执行一次还是多次，效果都相同**。然而，**把一个「并非天然幂等」的操作变成幂等的，需要一些努力与细心**：你可能需要**维护一些额外的元数据**（例如**「已经更新过某个值的那些 operation ID」的集合**），并且**在从一个节点故障转移到另一个节点时确保 fencing**（见 §The leader and the lock，p301）。

###### Duplicate suppression（p517）

同样的这个「**需要抑制重复**」的模式，**除了流处理之外，在许多其他场合也会出现**。例如 **TCP 在数据包上使用序列号**，以便**在接收端把它们排成正确的顺序**，并**判断网络上是否有数据包丢失或被复制**。任何丢失的包被重传，**任何重复的包在 TCP 栈把数据交给应用之前就被移除**。

然而，**这种重复抑制只在「单条 TCP 连接」的范围之内有效**。设想这条 TCP 连接是一个**客户端到数据库的连接**，而它正在执行 **Example 12-1** 中的那个事务。**在许多数据库里，一个事务是与一条客户端连接绑定的**（如果客户端连续发送若干条查询，数据库**知道它们属于同一个事务，因为它们是在同一条 TCP 连接上发送的**）。如果**客户端在发出 COMMIT 之后、但在听到数据库服务器的回应之前**遭遇了网络中断与连接超时，它就**不知道这个事务究竟是提交了还是被中止了**（图 8-1）。

```sql
-- Example 12-1. A nonidempotent transfer of money from one account to another
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance + 11.00 WHERE account_id = 1234;
UPDATE accounts SET balance = balance - 11.00 WHERE account_id = 4321;
COMMIT;
```

客户端**可以重新连接数据库并重试这个事务**，但**此时它已经超出了 TCP 重复抑制的作用范围**。由于 Example 12-1 中的事务**不是幂等的**，结果就可能是**转走了 22 美元，而不是期望的 11 美元**。

> [!warning] 教科书上的标准原子性例子其实并不正确
> **尽管 Example 12-1 是讲解事务原子性的标准例子，它实际上并不正确——真实的银行并不是这样工作的** [3]。

**两阶段提交**（见 §9.4.1 Atomic Commit and Two-Phase Commit (2PC)，p354）协议**打破了「TCP 连接 ↔ 事务」之间的 1:1 映射**，因为它们**必须允许一个事务协调者在网络故障之后重新连接到数据库，并告诉它应当提交还是中止那个存疑（in-doubt）的事务**。**但这就足以确保这个事务只会被执行一次了吗？不幸的是不能。**

> [!abstract] 再往外一层：最终用户设备与应用服务器之间（p517）
> 即便我们**能在数据库客户端与服务器之间抑制重复的事务**，**我们仍然需要担心「最终用户设备」与「应用服务器」之间的那张网络**。
> 例如：如果最终用户客户端是一个 Web 浏览器，它**大概会用一次 HTTP POST 请求向服务器提交一条指令**。也许这位用户**正处在一条信号很弱的蜂窝数据连接上**——他**成功发出了这个 POST**，但**在他能够收到服务器的响应之前，信号变得太弱了**。
> 这种情况下，用户**大概会看到一条错误信息，并且可能手动重试**。Web 浏览器会警告说「**您确定要再次提交这个表单吗？**」——而用户会回答"是"，**因为他就是希望这个操作发生**。（**Post/Redirect/Get 模式** [54] 在正常操作下避免了这条警告信息，**但如果 POST 请求超时了，它帮不上任何忙。**）
> **从 Web 服务器的角度看，这次重试是一个独立的请求；从数据库的角度看，它是一个独立的事务。通常的那些去重机制都帮不上忙。**

###### Operation identifiers（p518）

要**让一个操作在若干跳的网络通信中都保持幂等**，**仅仅依赖某个数据库提供的事务机制是不够的**——**你需要考虑这个请求的端到端流程**。

举例来说，你可以**为一个操作生成一个唯一标识符（例如一个 UUID）**，并**把它作为客户端应用里的一个隐藏表单字段**带上，或者**对所有相关的表单字段取一个哈希，从而导出这个 operation ID** [3]。**如果 Web 浏览器把这个 POST 请求提交了两次，这两个请求就会带有相同的 operation ID。** 然后你可以**把这个 operation ID 一路传递到数据库，并检查「对任何一个给定的 ID，你只执行过一次操作」**，如 Example 12-2 所示。

```sql
-- Example 12-2. Suppressing duplicate requests using a unique ID
ALTER TABLE requests ADD UNIQUE (request_id);

BEGIN TRANSACTION;
INSERT INTO requests
  (request_id, from_account, to_account, amount)
  VALUES('0286FDB8-D7E1-423F-B40B-792B3608036C', 4321, 1234, 11.00);
UPDATE accounts SET balance = balance + 11.00 WHERE account_id = 1234;
UPDATE accounts SET balance = balance - 11.00 WHERE account_id = 4321;
COMMIT;
```

- Example 12-2 **依赖于 request_id 列上的一个唯一性约束**。如果一个事务试图插入一个已经存在的 ID，**这条 INSERT 就会失败，整个事务被中止**，从而**防止它生效两次**。
- **关系数据库通常能够正确地维护一个唯一性约束，即便在弱隔离级别下也是如此**——而**在应用层做「先检查、再插入」，在非可串行化的隔离级别下可能会失败**（如 §Write Skew and Phantoms，p246 所讨论的）。
- 除了抑制重复请求之外，**Example 12-2 里的那张 requests 表还充当了某种事件日志**，**暗示着朝事件溯源的方向**（见 §Event Sourcing，p457）。**对账户余额的那些更新其实并不一定要与这个事件的插入处在同一个事务里**，因为**它们是冗余的、可以在一个下游消费者中从那个 request 事件派生出来**——只要**这个事件被精确地处理一次**，而这**又可以用那个 request ID 来保证**。

###### The end-to-end argument（p519）

抑制重复事务的这个场景，**只是一个更一般的原则——端对端论证（end-to-end argument）——的一个例子**。这个原则由 **Saltzer、Reed 与 Clark 在 1984 年**提出 [55]：

> **所讨论的那个功能，只有在「位于通信系统两端」的那个应用的知识与帮助下，才能被完全且正确地实现。因此，把那个被讨论的功能作为通信系统自身的一个特性来提供，是不可能的。**（**有时候，由通信系统提供的该功能的一个不完整版本，作为一种性能增强手段是有用的。**）

在我们的例子里，**所讨论的那个功能就是重复抑制**。我们看到：**TCP 在「TCP 连接」这一层级抑制重复的数据包**；**某些流处理器在「消息处理」这一层级提供所谓的 exactly-once 语义**；但**这些都不足以阻止「用户因为第一次请求超时而提交一个重复的请求」**。**单靠 TCP、数据库事务与流处理器，都无法完全排除这些重复。解决这个问题需要一个端到端的方案：一个从最终用户客户端一路传递到数据库的事务标识符。**

> [!abstract] 端对端论证同样适用于另外两个领域
> 1. **检查数据的完整性**：**以太网、TCP 与 TLS 内置的校验和**可以检测**网络中**数据包的损坏，但它们**无法检测**由**「网络连接两端的软件里的 bug」**造成的损坏，也**无法检测数据所存放在的那块磁盘上的损坏**。**如果你想抓住所有可能的数据损坏来源，你还需要端到端的校验和。**
> 2. **加密** [55]：**你家 WiFi 网络上的那个密码**能防住别人嗅探你的 WiFi 流量，但**防不住互联网上别处的攻击者**；**客户端与服务器之间的 TLS/SSL** 能防住网络攻击者，但**防不住服务器被攻陷**。只有**端到端的加密与认证**才能防住这所有一切。
>
> **尽管那些底层的特性（TCP 重复抑制、以太网校验和、WiFi 加密）自身无法提供我们想要的端到端特性，它们依然有用——因为它们降低了更高层级出现问题的概率。** 例如，**如果没有 TCP 把数据包排回正确的顺序，HTTP 请求会经常变得残缺不堪。** 我们只需要记住：**低层的可靠性特性本身并不足以确保端到端的正确性。**

###### Applying end-to-end thinking in data systems（p519）

这让我想回到我最初的论点：**仅仅因为一个应用使用了「提供相对较强安全属性」的数据系统（例如可串行化事务），并不意味着该应用就被保证了不会遭受数据丢失或损坏。应用自身也需要采取端到端的措施**（例如重复抑制）。

> [!warning] 这很遗憾，因为容错机制很难做对
> **低层的可靠性机制（例如 TCP 里的那些）工作得相当好**，因此**剩下的那些更高层级的故障发生得相当罕见**。如果能把**剩下的那一整套高层级容错机制打包进某个抽象**，使**应用代码完全不必为此操心**，那就太好了——**但我担心我们还没有找到正确的那个抽象**。
> **事务长期被视为一个好的抽象，我也确实认为它们有用。** 正如第 7 章的导论所讨论的：**它们把一大堆可能的问题（并发写、约束违反、崩溃、网络中断、磁盘故障）压缩成两种可能的结果：提交（commit）或中止（abort）。** 这是**对编程模型的一个巨大简化**，但**我担心这还不够**。
> **事务是昂贵的，尤其是当它们涉及异构存储技术时**（见 §Distributed Transactions in Practice，p360）。**当我们因为太贵而拒绝使用分布式事务时，我们最终就不得不在应用代码里重新实现那些容错机制。** 正如本书中众多例子已经表明的：**关于并发与部分失效的推理是困难的、反直觉的**，因此**我怀疑大多数应用级的机制都不能正确工作**。后果就是：**丢失或损坏了的数据**。
> 出于这些原因，我认为**值得去探索这样一些容错抽象**：它们**既能让我们容易地提供「特定于应用的端到端正确性属性」，又能在大规模分布式环境中保持良好的性能与良好的运维特性**。

##### 12.3.2 Enforcing Constraints（p521）

让我们在「**解绑数据库**」那些想法（§12.2，p499）的语境下思考正确性。我们看到：**端到端的重复抑制可以用「一个从客户端一路传递到记录该写入的那个数据库的 request ID」来实现**。那么，**其他种类的约束又该怎么处理？**

我们把注意力特别集中在**唯一性约束**上——例如 Example 12-2 所依赖的那个。在 §Constraints and uniqueness guarantees（p330）我们看到过若干需要强制唯一性的应用特性：**用户名或电子邮件地址必须唯一地标识一个用户**；**一个文件存储服务不能有多于一个同名的文件**；**两个人不能订到同一架飞机或同一个剧院里的同一个座位**。

其他种类的约束与此非常相似：例如**确保一个账户余额永不为负**、**确保你卖出的商品不超过仓库中的库存**、或者**确保一个会议室没有相互重叠的预订**。**那些用于强制唯一性的技术，往往也能被用于这些类型的约束。**

###### Uniqueness constraints require consensus（p521）

第 9 章我们看到：**在一个分布式环境中，强制一个唯一性约束需要共识**——如果存在若干个带有相同值的并发请求，**系统必须以某种方式决定接受其中哪一个冲突操作，并把其余的作为违反约束者拒绝掉**。

- 达成这种共识**最常见的方式是让单个节点成为 leader，并由它负责做出所有的决定**。只要**你不介意把所有请求都汇聚到一个单一节点上**（即使客户端在地球的另一端），并且**只要那个节点不失效**，这个办法就很好用。**如果你需要容忍 leader 失效，你就又一次回到了共识问题**（见 §Single-leader replication and consensus，p367）。
- **唯一性检查可以通过「按那个需要唯一的 value 做分区」来横向扩展。** 例如：如果你需要像 Example 12-2 那样**按 request ID 保证唯一性**，你可以**确保所有具有相同 request ID 的请求都被路由到同一个分区**（见第 6 章）。如果你需要**用户名唯一**，你可以**按用户名的哈希做分区**。
- 然而，**异步的多主复制是被排除在外的**：因为**不同的主节点可能并发地接受相互冲突的写**，于是**那些值就不再唯一了**（见 §Implementing Linearizable Systems，p332）。**如果你想能够「立刻拒绝任何会违反该约束的写」，同步协调是不可避免的** [56]。

###### Uniqueness in log-based messaging（p522）

**日志确保所有消费者以相同的顺序看到消息**——这个保证在形式上被称为**全序广播**，并且**等价于共识**（见 §Total Order Broadcast，p348）。在**带「基于日志的消息传递」的解绑数据库做法**中，我们可以使用一种非常相似的办法来强制唯一性约束。

**一个流处理器在单个线程上顺序地消费某个日志分区中的所有消息**（见 §Logs compared to traditional messaging，p448）。因此，**如果日志是「按那个需要唯一的 value」来分区的，一个流处理器就能毫不含糊地、确定性地决定「若干冲突操作中哪一个先到」**。例如，在**若干个用户试图索取同一个用户名**的情形下 [57]：

1. **每一个用户名请求**都被编码为一条消息，**并被追加到「由该用户名的哈希所决定的那个分区」上**；
2. 一个流处理器**顺序地读取日志中的这些请求**，并**用一个本地数据库来追踪哪些用户名已被占用**。对**每一个「所请求的用户名仍然可用」的请求**，它**把该名字记录为已占用**，并向输出流发出一条**成功消息**；对**每一个「所请求的用户名已被占用」的请求**，它向输出流发出一条**拒绝消息**；
3. 请求该用户名的那个**客户端观察这个输出流，并等待与其请求相对应的那条成功或拒绝消息**。

> [!tip] 这个算法的三个优点（p522）
> - 这个算法**基本上与 §Implementing linearizable storage using total order broadcast（p350）中的那个算法相同**。
> - 它**通过增加分区数就能轻松地扩展到很大的请求吞吐量**，因为**每个分区都可以被独立地处理**。
> - 这个办法**不仅适用于唯一性约束，也适用于许多其他类型的约束**。它的**基本原则是：任何可能冲突的写都被路由到同一个分区并顺序地处理**。正如 §What is a conflict?（p174）与 §Write Skew and Phantoms（p246）所讨论的，**「冲突」的定义可能取决于具体应用**，但**流处理器可以使用任意逻辑来验证一个请求**。这个想法**与 1990 年代 Bayou 所开创的做法类似** [58]。

###### Multi-partition request processing（p522）

**确保一个操作被原子地执行、同时又满足那些约束**，在**涉及若干个分区**时变得更加有趣。在 Example 12-2 里，**潜在地涉及三个分区**：**包含那个 request ID 的那个分区**、**包含收款方账户的那个分区**、以及**包含付款方账户的那个分区**。**没有理由让这三样东西必须落在同一个分区里**——因为它们彼此是相互独立的。

> [!warning] 传统做法 vs 数据流做法（p522–523）
> **在传统的数据库做法里**，执行这个事务**需要跨所有三个分区的原子提交**，这**实质上把它与「这三个分区上任何其他事务」强行拉进了一个全序之中**。既然现在出现了**跨分区协调**，**不同分区就不能再被独立地处理**，因此**吞吐量很可能受损**。
> 然而，事实证明：**用分区化的日志也能达到等价的正确性，而且不需要原子提交**：

1. **把钱从账户 A 转到账户 B 的这个请求**，**由客户端赋予一个唯一的 request ID**，并**按该 request ID 被追加到一个日志分区上**；
2. 一个流处理器**读取这个请求日志**。对**每一条请求消息**，它向输出流发出**两条消息**：一条**给付款方账户 A 的借记指令**（**按 A 分区**），以及一条**给收款方账户 B 的贷记指令**（**按 B 分区**）。**原始的 request ID 被包含在这两条发出的消息里**；
3. 另一些处理器**消费这条贷记与借记指令流**，**按 request ID 去重**，并把这些变更**应用到账户余额上**。

> [!abstract] 为什么第 1 步与第 2 步是必需的（p523）
> 如果客户端**直接发出贷记与借记指令**，那就**需要跨那两个分区的原子提交**来确保「要么两者都发生、要么两者都不发生」。
> 为了**避免对分布式事务的需要**，我们**先把这个请求作为一条单一消息持久地记录进日志**，然后**从那第一条消息派生出贷记与借记指令**。
> **「单对象写」在几乎所有数据系统中都是原子的**（见 §Single-object writes，p230），因此**这个请求要么出现在日志里、要么不出现——完全不需要多分区的原子提交。**
> 如果第 2 步中的那个流处理器崩溃了，它会**从它最近的一个检查点恢复处理**。这样做时，它**不会跳过任何请求消息**，但**它可能多次处理某些请求、并产生重复的贷记与借记指令**。然而，**由于它是确定性的，它只会再次产生同一批指令**，而**第 3 步中的那些处理器可以用那个端到端的 request ID 轻松地去重**。
> 如果你还想确保**付款方账户不会因为这笔转账而被透支**，你可以**另外安排一个（按付款方账号分区的）流处理器**来维护账户余额并验证交易；**只有合法的交易才会被放进第 1 步的请求日志里**。
>
> **通过把这个多分区事务拆解成「分区方式不同的两个阶段」，并使用那个端到端的 request ID，我们达成了同样的正确性属性（每一个请求都被恰好一次地应用到付款方与收款方两个账户上），即便在故障存在的情况下，而且没有使用原子提交协议。** 这种「使用多个分区方式不同的阶段」的想法，与 §Multi-partition data processing（p514）讨论的内容类似（另见 §Concurrency control，p462）。

##### 12.3.3 Timeliness and Integrity（p524）

事务的一个便利属性是：**它们通常是线性一致的**（见 §Linearizability，p324）——也就是说，**写者等待事务被提交，此后它的写对所有读者立即可见**。

**当我们把一个操作解绑到流处理器的多个阶段上时，情况并非如此**：**日志的消费者在设计上是异步的**，因此**发送者不会等到它的消息被消费者处理完**。然而，**让客户端等待某条消息出现在某个输出流上是可能的**——这正是我们在 §Uniqueness in log-based messaging（p522）检查一个唯一性约束是否被满足时所做的事。

在那个例子里，**唯一性检查的正确性并不依赖于「消息的发送者是否等待那个结果」**。**等待的唯一目的，是同步地告知发送者这个唯一性检查是否成功了**；而**这个通知可以与「处理这条消息所产生的那些效果」相解耦**。

> [!abstract] 我认为「consistency」这个词混淆了两个值得分开考虑的需求（p524）
> **Timeliness（及时性）**
> **及时性意味着确保用户观察到系统处在一个「最新的」状态。** 我们此前看到：**如果用户从一个陈旧的数据副本读取，他们可能观察到系统处于一种不一致的状态**（见 §Problems with Replication Lag，p161）。然而，**那种不一致是暂时的**——**只要等待一会儿再重试，它就会被解决**。
> **CAP 定理**（见 §The Cost of Linearizability，p335）正是在**线性一致性**这个意义上使用 consistency 的，而线性一致性**是实现及时性的一种强方式**。**较弱的及时性属性**，例如 **read-after-write consistency**（见 §Reading Your Own Writes，p162），也很有用。
>
> **Integrity（完整性）**
> **完整性意味着「没有被损坏」**；即**没有数据丢失、没有相互矛盾或虚假的数据**。特别地，**如果某个派生数据集被维护成「底层某种数据之上的一个视图」**（见 §Deriving current state from the event log，p458），**那么这个派生过程必须是正确的**。例如，**一个数据库索引必须正确地反映数据库的内容——一个少了若干条记录的索引是没有多大用处的**。
> **如果完整性被违反了，这种不一致就是永久性的**：在大多数情况下，**等待并重试并不能修复数据库的损坏**；相反，**需要显式的检查与修复**。在 **ACID 事务**的语境中（见 §The Meaning of ACID，p223），**consistency 通常被理解为某种「特定于应用的完整性概念」**；而**原子性与持久性正是维护完整性的重要工具**。
>
> **用口号来总结：违反及时性就是「最终一致性」，而违反完整性就是「永久不一致」。**

> [!tip] 作者的主张：完整性远比及时性重要（p524–525）
> **我要断言：在大多数应用中，完整性远比及时性重要得多。** 违反及时性可能令人烦恼与困惑，**但违反完整性可能是灾难性的**。
> 举例来说：**在你的信用卡账单上，如果你在过去 24 小时内做的一笔交易还没有出现在账单上，这并不令人意外**——**这些系统存在一定程度的滞后是正常的；我们知道银行是异步地进行对账与结算的，这里的及时性并不太重要** [3]。
> 然而，**如果账单余额不等于「这些交易的总和 + 上期账单余额」**（加总出错），**或者一笔交易向你收了钱却没有付给商家**（钱凭空消失），那就非常糟糕了。**这类问题就是对系统完整性的违反。**

###### Correctness of dataflow systems（p525）

**ACID 事务通常同时提供及时性（例如线性一致性）与完整性（例如原子提交）这两类保证。** 因此，**如果你是从 ACID 事务的视角来看待应用正确性的，那么「及时性与完整性之间的区别」就相当无关紧要**。

另一方面，**本章讨论的那些「基于事件的数据流系统」有一个有趣的性质：它们把及时性与完整性解耦了。** 当**异步地处理事件流**时，**并没有及时性保证**——除非你显式地构建那些「等待某条消息到达之后才返回」的消费者。**但完整性事实上处在流式系统的核心位置。**

> [!abstract] 数据流系统靠什么维护完整性（p525）
> **exactly-once 或 effectively-once 语义**（见 §Fault Tolerance，p476）**正是一种维护完整性的机制**。**如果一个事件丢失了，或者一个事件生效了两次，一个数据系统的完整性就可能被违反。** 因此，**容错的消息投递与重复抑制（例如幂等操作），对于「在故障面前维护数据系统的完整性」是很重要的**。
> 正如上一节所见，**可靠的流处理系统可以在「不需要分布式事务与原子提交协议」的情况下维护完整性**——这意味着**它们有可能以远更好的性能与运维鲁棒性达到可比的正确性**。我们通过下列机制的组合达成了这种完整性：
> 1. **把一个写操作的内容表示为一条单一的消息**，它可以很容易地被原子地写入——这个做法与**事件溯源**契合得非常好（见 §Event Sourcing，p457）；
> 2. **用确定性的派生函数从那一条单一消息派生出所有其他的状态更新**，类似于**存储过程**（见 §Actual Serial Execution，p252 与 §Application code as a derivation function，p505）；
> 3. **把一个由客户端生成的 request ID 贯穿所有这些处理层级**，从而实现**端到端的重复抑制与幂等性**；
> 4. **使消息不可变，并允许派生数据被不定时地重处理**，这**使从 bug 中恢复变得更容易**（见 §Advantages of immutable events，p460）。
>
> 在我看来，**这套机制的组合是未来构建容错应用的一个非常有前途的方向。**

###### Loosely interpreted constraints（p526）

如前所述，**强制一个唯一性约束需要共识**，而共识**通常是通过「让某个特定分区中的所有事件都流经一个单一节点」来实现的**。如果我们想要**传统形式的唯一性约束**，那么**这个限制是不可避免的，流处理也躲不开它**。

然而，**另一点需要认识到**：**许多真实的应用其实可以用弱得多的唯一性概念来凑合**：

- 如果两个人**并发地注册了同一个用户名、或订了同一个座位**，你可以**给其中一个人发一条消息道歉，并请他另选一个**。这种为纠正一个错误所做的变更被称为**补偿性事务（compensating transaction）** [59, 60]。
- 如果**顾客订购的件数超过了你仓库里的库存**，你可以**再进一批货、就延误向顾客道歉、并给他们提供一个折扣**。这**实际上与你「万一被叉车碾过了一批商品、导致实际库存少于你以为的数量」时不得不做的事是一样的** [61]。因此，**这个道歉的工作流本来就已经是你业务流程的一部分了**，所以**要求对「库存件数」施加一个线性一致的约束，可能是不必要的**。
- 类似地，**许多航空公司超售机票**（预期会有一些旅客错过他们的航班），**许多酒店超售客房**（预期会有一些客人取消）。在这些情形下，**「一座一人」这个约束是出于商业原因被故意违反的**，并且**人们建立了补偿流程（退款、升舱、在邻近的酒店提供一间免费客房）来处理「需求超过供给」的情况**。即便不做超售，**为了应对「航班因恶劣天气或员工罢工而被取消」这样的情况，道歉与补偿流程本来也是需要的**——**从这类问题中恢复本来就是业务的正常组成部分** [3]。
- 如果某人**取走的钱超过了账户里有的钱**，银行**可以向他收取一笔透支费，并要求他把欠款补上**。**通过限制每天的总取款额，银行所承担的风险是有界的。**

> [!abstract] 「道歉」的成本是一次商业决策（p527）
> 在许多商业语境中，**暂时违反一个约束、然后在事后通过道歉把事情补好，实际上是可以接受的**。道歉的成本（以金钱或声誉计）各不相同，**但它往往相当低**：**你不能「撤回」一封已经发出的邮件，但你可以再发一封跟进邮件给出更正**；**如果你不小心对一张信用卡重复扣了款，你可以把其中一笔退掉**，对你的成本只是手续费，也许外加一次客户投诉。**一旦钱从 ATM 里被取走了，你无法直接把它拿回来**——不过原则上，**如果这个账户被透支而客户又不肯偿还，你可以派收债人去追回这笔钱**。
> **道歉的成本是否可以接受，是一个商业决策。** 如果可以接受，**那么「必须先检查通过所有约束、然后才允许写」这个传统模型就是不必要的严格**，并且**线性一致的约束并不是必需的**。**「乐观地先把这个写做下去、并在事后检查约束」很可能是一个合理的选择。** 你**仍然可以确保在执行那些「事后恢复会很昂贵」的动作之前完成校验**，但这**并不意味着你必须在「写数据」之前就完成校验**。
> **这类应用确实需要完整性**：你**不会希望丢失一条预订**，也**不会希望因为借贷不匹配而导致钱凭空消失**。**但它们不需要「约束强制上的及时性」**：如果你卖出的件数超过了仓库里的库存，你**可以在事后通过道歉把这个纰漏补上**。这样做**与我们在 §Handling Write Conflicts（p171）讨论过的那些冲突解决方式类似**。

###### Coordination-avoiding data systems（p527）

我们现在有了两个有意思的观察：

1. **数据流系统可以在不需要「原子提交、线性一致性、或同步的跨分区协调」的情况下，维护派生数据上的完整性保证。**
2. **虽然严格的唯一性约束需要及时性与协调，但许多应用其实可以接受「可能被暂时违反、并在事后修补」的宽松约束——只要完整性自始至终被维护。**

> [!tip] 合起来意味着什么（p527–528）
> 这两个观察合起来意味着：**数据流系统可以为许多应用提供数据管理服务而不需要协调，同时仍然给出强大的完整性保证。这种「避免协调（coordination-avoiding）的数据系统」有着很大的吸引力：它们能够比「必须执行同步协调」的系统取得更好的性能与容错性** [56]。
> 例如，这样一个系统**可以跨多个数据中心以多主配置分布式运行，并在各个区域之间异步地复制**。**任何一个数据中心都可以独立于其他数据中心继续运行**，因为**不需要任何同步的跨区域协调**。这样的系统**会有较弱的及时性保证**（**不引入协调就无法线性一致**），**但它仍然可以拥有很强的完整性保证**。
> 在这个语境下，**可串行化事务在维护派生状态时仍然有用，但它们可以被限制在「它们能良好工作」的较小范围内运行** [8]。**像 XA 事务这样的异构分布式事务是不需要的**（见 §Distributed Transactions in Practice，p360）。**在确实需要的地方，同步协调仍然可以被引入**（例如，**在那些「无法从中恢复的操作」之前强制严格约束**），**但如果应用中只有一小部分需要它，就没有必要让所有东西都为协调付出代价** [43]。
>
> **另一种看待协调与约束的方式**：**它们减少了你因「不一致」而必须道歉的次数**，但**也潜在地降低了系统的性能与可用性，因此潜在地增加了你因「停机」而必须道歉的次数**。**你不可能把道歉的次数降到零**，但**你可以致力于为自己找到最佳的折中——那个既没有太多不一致、又没有太多可用性问题的甜蜜点（sweet spot）。**

##### 12.3.4 Trust, but Verify（p528）

我们关于**正确性、完整性与容错**的全部讨论，一直建立在这样一个假设之上：**某些事情可能会出错，而另一些事情不会**。我们把这些假设称为**系统模型**（见 §Mapping system models to the real world，p309）：例如，我们**应当假定进程可能崩溃、机器可能突然断电、网络可以任意地延迟或丢弃消息**；但我们**也可能假定「写入磁盘的数据在 fsync 之后不会丢失」、「内存里的数据不会被损坏」、以及「我们 CPU 的乘法指令总是返回正确的结果」**。

这些假设**相当合理**——它们**大多数时候是真的**，而且**如果我们必须时刻担心自己的电脑会犯错，那么什么事都办不成**。传统上，**系统模型对故障采取一种二元的做法：我们假定有些事情可能发生，而另一些事情永远不会发生。** 在现实中，**这更像是一个概率问题：有些事情更可能，有些事情不那么可能。** 关键问题是：**对我们那些假设的违背，是否发生得足够频繁、以至于我们在实践中可能会碰到它们。**

> [!question] 硬件真的那么可信吗？（p528）
> 我们已经看到：**数据可能在「一动不动地躺在磁盘上」的时候被损坏**（见 §Replication and Durability，p227），并且**网络上发生的某些数据损坏有时能够逃过 TCP 的校验和**（见 §Weak forms of lying，p306）。也许这是我们应当更加关注的事情？
> 我过去做过的一个应用会从客户端收集崩溃报告，而**我们收到的某些报告，只能由那些设备内存中的随机位翻转（random bit-flips）来解释。** 这看起来不大可能，但**如果你有足够多的设备在跑你的软件，那么即便非常不可能的事情也确实会发生**。
> 除了由硬件故障或辐射造成的随机内存损坏之外，**某些病态的内存访问模式甚至能在「没有故障」的内存里翻转比特** [62]——这个效应可以被用来**攻破操作系统里的安全机制** [63]（这项技术被称为 **rowhammer**）。**一旦你凑近了看，硬件并不完全是它看上去那种完美的抽象。**
> 需要说清楚的是：**在现代硬件上，随机位翻转仍然非常罕见** [64]。我只是想指出：**它们并非完全不可能，因此值得一些关注。**

###### Maintaining integrity in the face of software bugs（p529）

除了这类硬件问题之外，**总还存在软件 bug 的风险**，而**较低层级的网络、内存或文件系统校验和是抓不住这些 bug 的**。

**即便是被广泛使用的数据库软件也有 bug**：我本人就见过 **MySQL 未能正确维护一个唯一性约束** [65]，以及 **PostgreSQL 的可串行化隔离级别出现写偏斜异常** [66] 的案例——**尽管 MySQL 与 PostgreSQL 都是健壮且备受推崇的数据库，多年来已被许多人实战检验过。** **在不那么成熟的软件里，情况大概要糟糕得多。**

尽管在**仔细的设计、测试与评审**上投入了可观的努力，**bug 仍然会溜进来**。虽然它们很罕见、并且最终会被发现和修复，**但仍然存在一段时间窗口，在此期间这些 bug 可能损坏数据**。

至于**应用代码**，我们**必须假定多得多的 bug**——因为**大多数应用所受到的评审与测试量，根本比不上数据库代码所受到的**。许多应用**甚至没有正确使用数据库所提供的那些用于维护完整性的特性**，例如**外键或唯一性约束** [36]。

> [!warning] ACID 中的那个「C」是有前提的（p529）
> **ACID 意义上的一致性**（见 §Consistency，p224）**建立在这样一个观念之上：数据库从一个一致的状态出发，而一个事务把它从一个一致状态转换成另一个一致状态。** 因此，**我们期望数据库永远处于一致的状态**。
> 然而，**这个观念只有在你假定「那个事务是没有 bug 的」时才有意义**。如果**应用以某种方式错误地使用了数据库**（例如**不安全地使用了一个弱隔离级别**），**那么数据库的完整性就无法得到保证。**

###### Don't just blindly trust what they promise（p529）

既然**硬件与软件并不总能达到我们所期望的那种理想状态**，那么看起来**数据损坏迟早是不可避免的**。因此，**我们至少应当拥有某种「查明数据是否已经被损坏」的办法**，以便**修复它并设法追踪错误的来源**。**检查数据完整性这件事被称为审计（auditing）**。

正如 §Advantages of immutable events（p460）所讨论的，**审计并不只是金融应用的事**。不过，**可审计性之所以在金融领域格外重要，恰恰是因为每个人都知道错误会发生，并且我们都认同「需要能够检测并修复问题」这一点。**

**成熟的系统往往同样会考虑「不太可能的事情也可能出错」，并对这种风险加以管理。** 例如，**像 HDFS 与 Amazon S3 这样的大规模存储系统并不完全信任磁盘**：它们**运行后台进程，持续地回读文件、把它们与其他副本做比对、并把文件从一块磁盘搬到另一块**，以此来**降低「静默损坏（silent corruption）」的风险** [67]。

> [!tip] 想确信你的数据还在，你就必须真的去读它、去检查它（p530）
> **大多数时候它确实还在**；**但如果它不在了，你真的希望早点发现、而不是晚点发现。**
> **同样的论证也适用于「不时试着从你的备份中恢复一次」**——**否则你可能只有在为时已晚、数据已经丢失之后，才发觉你的备份是坏的。不要只是盲目地相信一切都在正常工作。**

###### A culture of verification（p530）

像 **HDFS 与 S3** 这样的系统**仍然必须假定「磁盘大多数时候能正常工作」**——这是一个合理的假设，**但并不等同于假定它们永远正确工作**。然而，**目前并没有多少系统具备这种「trust, but verify（信任，但要验证）」式的、持续自我审计的做法**。许多系统**假定正确性保证是绝对的，并且没有为「罕见的数据损坏」的可能性留有余地**。

**我希望未来我们能看到更多自校验（self-validating）或自审计（self-auditing）的系统，持续地检查它们自身的完整性，而不是依赖盲目的信任** [68]。

> [!warning] ACID 数据库的文化遗产
> **我担心 ACID 数据库的那种文化，把我们引向了这样一种应用开发方式：盲目地信任某项技术（例如一种事务机制），并在这个过程中忽略了任何形式的可审计性。** 由于**我们所信任的技术在大多数时候工作得足够好，审计机制就不被认为值得投入**。
> 然而后来**数据库的版图变了**：**在 NoSQL 的旗帜之下，更弱的一致性保证成了常态；不那么成熟的存储技术被广泛使用。** 但**由于审计机制从来没有被开发出来，我们继续在「盲目信任」的基础上构建应用——尽管这种做法现在已经变得更加危险了。** 让我们花点时间想一想「**为可审计性而设计**」。

###### Designing for auditability（p531）

**如果一个事务修改了数据库中的若干个对象，事后很难说清那个事务究竟意味着什么。** 即便你**捕获了事务日志**（见 §Change Data Capture，p454），**那些散布在各个表中的插入、更新与删除，也未必能清晰地描绘出「为什么这些变更被执行」。** **决定这些变更的那段应用逻辑的调用是瞬态的，无法被复现。**

相比之下，**基于事件的系统可以提供更好的可审计性**：在**事件溯源**的做法中，**用户对系统的输入被表示为一个单一的不可变事件**，而**任何由此产生的状态更新都是从那个事件派生出来的**。**这种派生可以被做成确定性的、可重复的**，从而**把同一份事件日志跑过同一版本的派生代码，会得到同样的状态更新**。

> [!abstract] 三条由此得到的好处（p531）
> 1. **显式地表达数据流**（见 §Philosophy of batch process outputs，p413）**让数据的溯源（provenance）清晰得多，从而使完整性检查可行得多**。
> 2. **对于事件日志，我们可以使用哈希来检查事件存储没有被损坏**；**对于任何派生状态，我们可以重跑那些「从事件日志派生出它」的批处理与流处理器，以检查我们是否得到了同样的结果**——甚至**可以并行地跑一个冗余的派生**。
> 3. **一个确定性的、定义良好的数据流，也让「调试并追踪一个系统的执行、以判定它为什么做了某件事」变得更容易** [4, 69]。如果发生了某件意料之外的事，**拥有「能够重现导致那次意外事件的精确情境」的诊断能力是非常有价值的**——这是一种**时间旅行调试（time-travel debugging）**的能力。

###### The end-to-end argument again（p531）

**如果我们不能完全信任「系统中的每一个单独组件都不会损坏」**——即**每一块硬件都无故障、每一段软件都无 bug**——**那么我们至少必须周期性地检查我们数据的完整性。**

**如果我们不去检查，我们就只有在「损坏已经造成了某种下游损害、为时已晚」之后才会发现它，而那时再去追查问题会困难得多、昂贵得多。**

> [!abstract] 完整性检查最好端到端地做
> **检查数据系统的完整性，最好以一种端到端的方式来做**（见 §The End-to-End Argument for Databases，p516）：**我们在一次完整性检查中能够纳入的系统越多，损坏在某个处理阶段溜过检查而不被发现的机会就越少。**
> **如果我们能够检查「一整条派生数据管道」端到端是正确的，那么这条路径上的任何磁盘、网络、服务与算法，就都被隐式地纳入了这次检查之中。**
> **拥有持续的端到端完整性检查，会让你对自己系统的正确性更有信心，而这反过来又让你能够更快地前进** [70]。**就像自动化测试一样，审计提高了 bug 被快速发现的可能性，从而降低了「对系统的一次变更、或一项新的存储技术会造成损害」的风险。如果你不怕做变更，你就能更好地演进一个应用以满足不断变化的需求。**

###### Tools for auditable data systems（p532）

目前，**并没有多少数据系统把可审计性当作一个首要的关注点**。有些应用实现了自己的审计机制，**例如通过把所有的变更记录到一张单独的审计表里**，但**要保证「审计日志」与「数据库状态」两者的完整性，仍然很困难**。**一份事务日志可以通过「周期性地用一个硬件安全模块给它签名」来做到防篡改**，但**这并不能保证「正确的那些事务一开始就进了那份日志」**。

> [!note] 密码学工具：加密货币、区块链与 Merkle tree（p532）
> **使用密码学工具来证明一个系统的完整性——并且这种方式要能够抵御广泛的硬件与软件问题、甚至潜在的恶意行为——这会很有意思。加密货币、区块链与分布式账本技术**（如 **Bitcoin、Ethereum、Ripple、Stellar** 等等 [71, 72, 73]）**正是因为探索这一领域而涌现出来的。**
> **我没有资格评论这些技术作为「货币」或作为「达成合约的机制」的价值。** 然而，**从数据系统的角度看，它们包含一些有趣的想法。本质上，它们是带有数据模型与事务机制的分布式数据库，其中不同的副本可以由互不信任的组织托管；这些副本持续地互相检查彼此的完整性，并使用一个共识协议就「哪些事务应当被执行」达成一致。**
> 作者的个人态度（请注意这是第一人称意见）：**我对这些技术的「拜占庭容错」方面有些怀疑**（见 §Byzantine Faults，p304），并且**我认为工作量证明（proof of work）——例如比特币挖矿——这项技术极其浪费**。**比特币的事务吞吐量相当低，不过这更多是出于政治与经济原因，而不是技术原因。然而，它们的「完整性检查」方面是有趣的。**
> **密码学的审计与完整性检查通常依赖于 Merkle tree** [74]——**这是一种哈希树，可以被用来高效地证明「某条记录确实出现在某个数据集中」**（以及其他一些事情）。**在加密货币的热潮之外，「证书透明（certificate transparency）」就是一项依赖 Merkle tree 来检查 TLS/SSL 证书有效性的安全技术** [75, 76]。
> **我可以想象：「像证书透明与分布式账本那样的完整性检查与审计算法」，未来会在数据系统中得到更广泛的使用。** 还需要做一些工作，**才能让它们的扩展性比肩那些不做密码学审计的系统，并把性能损失压到尽可能低。但我认为这是一个值得关注的未来方向。**

> [!question] 第 12.3 节自测
> 1. 为什么有状态系统的故障影响可能永久存在？这与无状态服务的差别是什么？
> 2. 作者认为事务基础「比看起来弱」的四点理由是什么（弱隔离混乱 / 某些领域抛弃事务 / 一致性定义差 / Jepsen 揭示落差）？
> 3. 如果你能容忍偶发数据损坏，生活会怎样？如果需要强正确性，可选方案与代价是什么？
> 4. 为什么「用了可串行化事务」不等于「应用不会丢数据或损坏数据」？
> 5. 为什么说「处理两次」是一种数据损坏？举重复收费与计数器重复自增两个例子。
> 6. 让非天然幂等的操作变成幂等需要什么（额外元数据 + fencing）？
> 7. TCP 的重复抑制为什么作用在单连接范围？与事务绑定的连接超时会怎样（图 8-1）？
> 8. Example 12-1 为什么不是幂等的？22 美元 vs 11 美元的问题出在哪？真实银行为什么不这么做？
> 9. 2PC 打破了什么 1:1 映射？为什么它仍不足以保证「只执行一次」？
> 10. HTTP POST 超时的场景中，为什么浏览器去重警告与 Post/Redirect/Get 都帮不上忙？
> 11. 怎么用 operation ID / UUID / 表单字段哈希把跨多跳的操作做成幂等的？为什么依赖唯一性约束比应用层「先检查再插入」更稳？
> 12. Example 12-2 里的 requests 表除了去重还有什么作用（事件日志、朝事件溯源演进）？余额更新为什么可以与事件入库分离？
> 13. 端对端论证的原话要点是什么（1984，Saltzer/Reed/Clark）？它在校验和与加密两方面如何体现？
> 14. 为什么底层可靠性机制（TCP/以太网/WiFi）虽不足以保证端到端正确，却依然有用？
> 15. 作者为什么说「我们还没找到正确的抽象」？事务是好抽象但不够的理由是什么？
> 16. 为什么设计独特的唯一性约束需要共识？为什么异步多主复制被排除？
> 17. 基于日志的消息传递如何用来强制唯一性？用户名的三步算法是什么？
> 18. Example 12-2 涉及哪三个分区？传统跨分区原子提交的代价是什么？数据流三步解法如何避免？
> 19. 「单对象写是原子的」这一点为什么关键？流处理器崩溃重做时为什么不会破坏正确性？
> 20. Timeliness 与 Integrity 的定义分别是什么？用口号怎么说？CAP 里的 consistency 属于哪一类？
> 21. 信用卡账单的例子如何说明「及时性不重要、完整性重要」？
> 22. 数据流系统如何解耦及时性与完整性？它们靠什么机制维护完整性（四条）？
> 23. 「补偿性事务」是什么？超售库存/机票/酒店/透支四个例子说明了什么？
> 24. 为什么「先写后校验」有时是合理的？它与乐观地处理冲突的关系是什么？
> 25. 什么是 coordination-avoiding data system？多主多数据中心配置下为什么可行？什么时候仍需要同步协调？
> 26. 「协调减少不一致的道歉，但会增加停机的道歉」这个 trade-off 怎么理解？
> 27. 系统模型对故障的二元假设 vs 概率现实是什么？rowhammer 说明了什么？
> 28. 为什么说「即使成熟数据库也有 bug」（MySQL 唯一性约束 / PostgreSQL 写偏斜）？
> 29. ACID 的 C 的前提是什么？不正当使用弱隔离级别会怎样？
> 30. HDFS/S3 如何不信任磁盘？为什么必须「真的读一遍」并定期演练备份恢复？
> 31. 事件溯源为什么可审计性更好？哈希 + 重跑派生 + 时间旅行调试分别指什么？
> 32. 为什么完整性检查要端到端做？区块链/Merkle tree/certificate transparency 在数据系统视角下有什么可借鉴？

#### 12.4 Doing the Right Thing（p533）

在本书的最后一节里，我想**后退一步**。贯穿全书，我们**考察了各种各样的数据系统架构、评估了它们的优点与缺点、并探索了构建可靠、可扩展、可维护应用的技术**。然而，**我们遗漏了讨论中一个重要且基本的部分**，我现在想把它补上。

> [!abstract] 作者的伦理宣言（p533）
> **每一个系统都是为某个目的而建造的；我们采取的每一个行动都同时具有预期内的与预期外的后果。** 这个目的**也许简单到只是赚钱**，但**它对世界的后果可能远远超出那个原初的目的**。
> **我们这些构建这些系统的工程师，有责任去仔细地考虑那些后果，并且有意识地决定我们想要生活在什么样的世界里。**
> 我们谈论数据时常常把它当作某种抽象的东西，但请记住：**许多数据集是关于人的**——**他们的行为、他们的兴趣、他们的身份**。我们**必须以人道与尊重来对待这样的数据。用户也是人，而人的尊严是至高无上的。**
> **软件开发越来越多地涉及重要的伦理选择。** 有一些指南可以帮助软件工程师处理这些问题，例如 **ACM 的《Software Engineering Code of Ethics and Professional Practice》** [77]，但**它们在实践中很少被讨论、被应用、被执行**。结果是，**工程师与产品经理有时会对隐私、以及对自己产品潜在的负面后果采取一种非常漫不经心的态度** [78, 79, 80]。
> **一项技术本身既不好也不坏——重要的是它如何被使用、以及它如何影响人。** 这一点**对一个像搜索引擎这样的软件系统成立，正如它对一件像枪这样的武器成立**。我认为：**软件工程师仅仅专注于技术而忽略它的后果是不够的——这份伦理责任同样落在我们肩上。对伦理进行推理是困难的，但它太重要了，不能被忽略。**

##### 12.4.1 Predictive Analytics（p533）

举例来说，**预测分析（predictive analytics）** 是「大数据」热潮的一个主要部分。**用数据分析来预测天气、或预测疾病的传播，是一回事** [81]；而去**预测一名罪犯是否可能再犯、一名贷款申请人是否可能违约、或者一位保险客户是否可能提出昂贵的索赔，则是另一回事**——后者**对个体的生活有着直接的影响**。

> [!abstract] 为什么「有疑问时说『不』」是组织的自然选择
> 很自然地：**支付网络希望防止欺诈交易；银行希望避免坏账；航空公司希望避免劫机；公司希望避免雇用到低效或不值得信任的人。**
> 从它们的角度看，**错过一次商业机会的成本很低，但一笔坏账或一个麻烦员工的成本要高得多**，因此**组织出于谨慎而倾向于说"不"，是很自然的。如果心里没底，它们宁可拒绝。**
> 然而，**随着算法式决策变得普遍**：某个**被某个算法（无论是准确地还是错误地）标记为「有风险」的人**，可能会**遭受大量这样的"不"。**
> **被系统地排除在工作、航空旅行、保险覆盖、房屋租赁、金融服务、以及其他社会生活的关键方面之外**，是对个体自由如此巨大的一种约束，以至于它有了一个名字：「**算法监狱（algorithmic prison）**」[82]。
> **在尊重人权的国家，刑事司法系统假定「在被证明有罪之前是无辜的」**；而另一方面，**自动化系统却可以系统地、任意地把一个人排除在社会参与之外——既不需要任何有罪证据，也几乎没有申诉的可能。**

###### Bias and discrimination（p534）

**由一个算法做出的决定，未必比由一个人做出的决定更好或更坏。** 每个人都**很可能有偏见**，**即便他们主动努力去抵消它们**；而且**歧视性的做法可能演变成文化上的制度化**。这里面也**存在希望**：**把决策建立在数据之上、而不是建立在人的主观与直觉性评估之上，有可能更公平**，并且**给那些在传统体系中经常被忽视的人一个更好的机会** [83]。

> [!warning] 但我们付出的代价是「不透明」
> 当我们开发预测分析系统时，我们**并不只是用软件指定「何时说是、何时说不」的规则来自动化一个人的决策**——我们**甚至把那些规则本身也交给数据去推断**。
> 然而，**这些系统学到的那些模式是不透明的**：**即便数据中确实存在某种相关性，我们也未必知道为什么。**
> **如果算法的输入中存在系统性的偏见，那么这个系统极有可能会学到那个偏见、并在它的输出中放大它** [84]。
> 在许多国家，**反歧视法禁止根据「受保护的特征」（如种族、年龄、性别、性取向、残疾或信仰）来区别对待人**。一个人的数据的**其他特征**可以被分析——**但如果它们与那些受保护的特征相关呢？** 例如：**在种族隔离的社区里，一个人的邮政编码、甚至他的 IP 地址，都是种族的一个强预测因子。**
> 这样说就很清楚了：**相信「一个算法能够以某种方式接受有偏见的数据作为输入，并从中产出公平且不偏不倚的输出」，是荒谬的** [85]。然而**数据驱动决策的倡导者们似乎常常默认了这种信念**——这种态度被讽刺为：「**机器学习就像是为偏见洗钱的机器**」[86]。
> **预测分析系统只不过是在对过去做外推；如果过去是歧视性的，它们就把那种歧视给法典化（codify）了。** 如果我们希望未来比过去更好，**那就需要道德想象力（moral imagination），而那是只有人类才能提供的东西** [87]。**数据与模型应当是我们的工具，而不是我们的主人。**

###### Responsibility and accountability（p534）

**自动化决策开启了「责任与问责」这个问题** [87]。**如果一个人犯了错误，他可以被追究责任，而受到该决定影响的人可以申诉。算法也会犯错，但如果它们出了错，谁该负责？** [88]

- **当一辆自动驾驶汽车造成了一场事故，谁要负责？**
- **如果一个自动化的信用评分算法系统性地歧视某个特定种族或宗教的人，存在任何救济途径吗？**
- **如果你的机器学习系统的某个决定受到司法审查，你能向法官解释清楚这个算法是如何做出那个决定的吗？**

**信用评级机构**是一个古老的例子：通过收集数据来做出关于人的决定。**糟糕的信用评分会让生活困难**，但至少**信用评分通常是建立在「与个人实际借贷历史有关的事实」之上的**，而且**记录中的任何错误都可以被更正**（尽管这些机构通常并不让这件事变得容易）。
然而，**基于机器学习的评分算法通常使用范围广得多的输入，而且不透明得多**，这使得**更难理解某个特定决定是如何产生的、以及某人是否正被不公平地或歧视地对待** [89]。

> [!abstract] 一个关键的语义差别（p535）
> **信用评分**总结的是「**你过去表现得如何？**」；而**预测分析**通常基于「**谁与你相似，以及像你这样的人过去表现得如何？**」来工作。
> **把别人的行为拿来类比，意味着对人进行刻板印象化（stereotyping）**——例如**基于他们住在哪儿**（而居住地是**种族与社会经济阶层的一个近似指标**）。那么，**那些被错误分桶的人该怎么办？** 更进一步，**如果一个决定因为错误的数据而不正确，寻求救济几乎是不可能的** [87]。
> 此外，**许多数据在本质上是统计性的**：这意味着**即便整体的概率分布是正确的，个别的情况也很有可能是错的**。例如：**如果你所在国家的平均预期寿命是 80 岁，那并不意味着你被期望在第 80 个生日那天倒地身亡。** **从平均值与概率分布出发，你对「某一个具体的人」会活到多少岁说不出什么。类似地，一个预测系统的输出是概率性的，并且在个别案例上很可能会出错。**

> [!warning] 作者的判断（p535）
> **对「数据在做决策时具有至高地位」的盲目信仰，不仅仅是妄想，而且实实在在是危险的。** 随着**数据驱动的决策**变得越来越普遍，**我们将必须弄清：如何让算法负起责任并保持透明、如何避免强化既有的偏见、以及如何在它们不可避免地犯错时把它们修好。**
> 我们还必须弄清**如何防止数据被用于伤害人，并转而实现它的正面潜力。** 例如：**分析能够揭示人们生活中的财务特征与社会特征。** 一方面，这种力量**可以被用来把援助与支持聚焦到那些最需要它的人身上**；另一方面，它**有时被掠夺性的企业用来识别脆弱人群，并向他们兜售高风险产品**，例如**高成本贷款与毫无价值的大学学位** [87, 90]。

###### Feedback loops（p536）

即便是对于那些**对人的影响不那么立竿见影的预测性应用**（例如**推荐系统**），也存在着我们**必须正视的难题**。当服务变得善于预测用户想看什么内容时，它们可能**最终只向人们展示那些他们已经同意的观点**，从而导致出现**回音室（echo chamber）**——在其中**刻板印象、错误信息与两极分化得以滋生**。**我们已经看到了社交媒体回音室对选举活动的影响** [91]。

> [!abstract] 当预测影响到人的生活：自我强化的反馈循环
> 设想这样一个例子：**雇主使用信用评分来评估潜在雇员**。你**可能是一个有着良好信用评分的好员工，却突然因为一件你无法控制的不幸而陷入财务困境**。当你**开始错过账单支付**时，**你的信用评分受损，你也就更不容易找到工作**。**失业把你推向贫困，而贫困进一步恶化你的评分，使你更难找到工作** [87]。
> **这是一个由有毒假设造成的下行螺旋，却隐藏在数学严密性与数据的伪装之下。**
>
> **我们并不总能预测这类反馈循环何时会发生。** 然而，**许多后果可以通过「思考整个系统」被预见到**——**不只是那些计算机化的部分，还包括与之交互的那些人**——这种方式被称为**系统思维（systems thinking）** [92]。
> 我们可以设法理解**一个数据分析系统如何对不同的行为、结构或特征作出反应**：**这个系统是在强化并放大人与人之间既有的差异**（例如**让富者愈富、贫者愈贫**）**，还是在试图对抗不公？** 而且，**即便怀着最好的意图，我们也必须警惕非预期的后果。**

##### 12.4.2 Privacy and Tracking（p536）

除了预测分析的那些问题之外（即**用数据来做出关于人的自动化决策**），**数据收集本身也存在伦理问题**：**收集数据的那些组织，与被收集数据的那些人之间，究竟是什么关系？**

> [!abstract] 「显式输入」vs「作为副作用被追踪」
> 当一个系统**只存储用户显式输入的数据**（因为用户希望系统以某种方式存储并处理它）时，**这个系统是在为用户执行一项服务：用户就是客户**。
> 但是，当**用户的活动是作为「他们正在做的其他事情的副作用」而被追踪与记录**时，**这种关系就不那么清楚了**：**该服务不再只是做「用户让它做的事」，而是有了它自己的利益，而这些利益可能与用户的利益相冲突。**
>
> **追踪行为数据对许多在线服务的用户端特性来说变得越来越重要**：**追踪哪些搜索结果被点击**有助于改进搜索结果的排序；推荐「**喜欢 X 的人也喜欢 Y**」有助于用户发现有趣且有用的东西；**A/B 测试与用户流分析**可以帮助指示一个用户界面可以如何被改进。**这些特性确实需要对用户行为进行一定程度的追踪，而用户也从中受益。**
> 然而，**取决于一家公司的商业模式，追踪往往并不止步于此**：如果**这个服务是依靠广告来资助的**，那么**广告主才是真正的客户，而用户的利益退居其次**。追踪数据**变得更详细**，分析**变得更深远**，并且**数据被长期保留，以便为了营销目的建立起每个人的详细画像**。
> 到了这一步，**公司与「其数据正在被收集的那个用户」之间的关系，看起来就完全不同了**：**用户被给予一个免费的服务，并被哄骗着尽可能多地参与其中**；而**对这个用户的追踪，主要不是服务于那个个体，而是服务于那些为该服务提供资金的广告主的需求。**
> 我认为，**这种关系可以用一个带有更险恶意味的词来恰当地描述：监视（surveillance）。**

###### Surveillance（p537）

作为一个思想实验，**试着把「数据（data）」这个词替换成「监视（surveillance）」，然后看看那些常用的说法是否还那么动听** [93]。比如这一句怎么样：

> *"In our surveillance-driven organization we collect real-time surveillance streams and store them in our surveillance warehouse. Our surveillance scientists use advanced analytics and surveillance processing in order to derive new insights."*
> （在我们这个**由监视驱动**的组织里，我们收集**实时的监视流**并把它们存进我们的**监视仓库**。我们的**监视科学家**使用高级的分析与**监视处理**来得出新的洞见。）

> [!warning] 为什么作者用了如此强烈的措辞（p537）
> 这个思想实验**对本书而言异常地具有论战性**（你可以把书名换成《Designing Surveillance-Intensive Applications》），但我认为**需要强烈的言辞来强调这一点**。
> - **在我们让软件「吞噬世界（eat the world）」** [94] 的种种努力中，**我们已经建造了世界上有史以来最大规模的监视基础设施。**
> - 当我们**冲向物联网**时，我们正迅速接近这样一个世界：**每一个有人居住的空间里都至少包含一个联网的麦克风**——其形式是**智能手机、智能电视、语音控制的助手设备、婴儿监视器**，甚至是使用云端语音识别的**儿童玩具**。而**这些设备中有许多都有着糟糕透顶的安全记录** [95]。
> - **即便是最集权、最压迫的政权，也只能梦想「在每个房间里放一个麦克风、并强迫每个人持续携带一台能够追踪其位置与行动的设备」。** 然而我们**显然是自愿地、甚至是热情地把自己投入了这个全面监视的世界。唯一的差别只是：这些数据是由公司而不是由政府机构收集的** [96]。
>
> **并非所有的数据收集都一定够格被称为监视**，但**把它当作监视来审视，能帮助我们理解自己与「数据收集者」之间的关系。** 为什么我们看起来乐于接受来自公司的监视？也许**你觉得你没有任何东西需要隐藏**——换言之，**你与既有的权力结构完全一致、你不是一个边缘化的少数群体、你不必害怕迫害** [97]。**但并不是每个人都如此幸运。** 或者也许**是因为那个目的看起来是善意的**——**它不是公开的强制与顺从，而只是更好的推荐与更个性化的营销。** 然而，**结合上一节关于预测分析的讨论，那条界线看起来就没那么清楚了。**
>
> 我们已经看到：**汽车保险的费率与车内的追踪设备挂钩**，以及**健康保险的覆盖范围取决于人们是否佩戴健身追踪设备**。**当监视被用来决定那些支配着生活重要方面的东西（例如保险的覆盖范围或就业）时，它就开始显得不那么善意了。**
> 此外，**数据分析还可以揭示出惊人地侵入性的东西**：例如，**智能手表或健身追踪器里的那个运动传感器，可以被用来相当准确地推算你正在输入什么（例如密码）** [98]。**而用于分析的算法只会变得越来越好。**

###### Consent and freedom of choice（p538）

我们也许会断言：**用户是自愿选择使用某个「会追踪他们活动」的服务的**，并且**他们已经同意了该服务的条款与隐私政策，因此他们同意了数据收集**。我们甚至可能主张：**用户因为提供了数据而获得了有价值的服务作为回报，而且这种追踪是提供该服务所必需的**。

**毫无疑问，社交网络、搜索引擎以及各种其他免费的在线服务对用户是有价值的**——但**这个论证存在几个问题**：

- **用户几乎不知道自己正在向我们的数据库里喂什么数据，也不知道这些数据被如何保留与处理**——而**大多数隐私政策与其说是阐明，不如说是遮蔽**。**在无法理解自己的数据会发生什么的情况下，用户不可能给出任何有意义的同意。**
- 而且，**一个用户的数据往往也说了「那些并非该服务用户、并且从未同意过任何条款的其他人」的事情**。我们**在本书这一部分所讨论的那些派生数据集**——其中**来自整个用户群的数据可能被与行为追踪以及外部数据源结合起来**——恰恰就是**用户无法对其有任何有意义理解的那些数据类型**。
- 此外，**数据是通过一个单向的过程从用户那里被提取出来的**：**它不是一种具有真正互惠性的关系，也不是一次公平的价值交换。这里没有对话；用户没有任何选项去协商「自己提供多少数据、换回什么服务」**：**服务与用户之间的关系是非常不对称且单边的；条款是由服务设定的，而不是由用户设定的** [99]。

> [!warning] 「不用就行了」并不是一个自由的选择（p538）
> 对于一个**不同意被监视的用户**而言，**唯一真正的替代选项只有干脆不使用某个服务**。但**这个选择也并不自由**：**如果一个服务流行到「被大多数人视为基本社会参与所必需」** [99] 的程度，那么**期待人们退出这个服务就是不合理的——使用它事实上（de facto）是强制性的。**
> 例如，**在大多数西方社交圈子里，携带智能手机、使用 Facebook 进行社交、使用 Google 查找信息，已经成为一种常态。尤其当一个服务具有网络效应（network effects）时，选择不使用它在社会上是有代价的。**
> **因为某项服务追踪用户而拒绝使用它，这只是极少数人的一个选项**——那些有特权拥有足够时间与知识去理解其隐私政策、并且能够承受「可能错过那些只有参与该服务才会出现的社会参与机会或职业机会」的人。**对于那些处在较不特权位置上的人来说，并不存在有意义的自由选择：监视变得不可避免。**

###### Privacy and use of data（p539）

有时人们以「**一些用户愿意把自己的各种生活琐事发布到社交媒体上，有时是平凡的、有时是极其私密的**」为由宣称「**隐私已经死了**」。然而，**这种说法是错误的，它建立在对「隐私」这个词的误解之上**。

> [!abstract] 隐私不是「保密」，而是「决定权」
> **拥有隐私并不意味着把一切事情都保密**；它意味着**拥有这样一个自由：去选择「向谁透露哪些事情、什么要公开、以及什么要保密」。**
> **隐私权是一种决定权（decision right）**：它**让每一个人能够在每一种情境下，决定自己想要处在「保密 ↔ 透明」这条光谱上的哪一个位置** [99]。**它是人的自由与自主的一个重要方面。**
>
> **当数据通过监视基础设施从人们身上被抽取出来时，隐私权未必被侵蚀了——它是被转移给了那个数据收集者。** 那些获得数据的公司在实质上是在说「**请相信我们会用正确的方式对待你的数据**」——这意味着：**「决定透露什么、保密什么」的那份权利，从个体转移到了公司手上。**
> 而这些公司**反过来又选择把这种监视的大部分成果保密**，因为**公开它会被认为 creepy（令人发毛），并且会损害它们的商业模式**（这个模式依赖于**比别的公司更多地了解人**）。**关于用户的亲密信息只会被间接地透露出来**，例如**以「把广告定向投放给特定人群（例如患有某种疾病的人）的工具」这种形式**。

> [!warning] 「user agency 的丧失」与「管理感知」的陷阱（p539）
> **即便无法从一个被某条广告定向的人群集合中重新识别出特定的用户，他们也已经失去了关于「是否披露某些亲密信息（例如他们是否患有某种疾病）」的自主权（agency）。** **决定「基于自己的偏好向谁透露什么」的人不是用户，而是公司——它行使这项隐私权，目标是最大化它自己的利润。**
> 许多公司有一个目标：**避免被感知为 creepy**——它们**绕开「自己的数据收集实际上的侵入性有多强」这个问题**，转而**专注于管理用户的感知**。而**即便这些感知也常常被管理得很糟**：例如，**某样东西在事实上可能是正确的，但如果它触发了痛苦的回忆，用户可能并不希望被提醒它** [100]。
> **对于任何类型的数据，我们都应当预期「它有可能是错误的、不受欢迎的、或在某个方面不恰当的」这种可能性，并且我们需要建立处理这些失败的机制。** 某样东西是否「不受欢迎」或「不恰当」，**当然取决于人类的判断**；**算法对这些概念是无感的，除非我们明确地编程让它们尊重人的需求。** 作为这些系统的工程师，**我们必须保持谦逊，接受并为这类失败预先做好准备。**
> **隐私设置**（让在线服务的用户控制「自己数据的哪些方面可以被其他用户看到」）**是把一部分控制权交还给用户的一个起点**。不过，**无论这些设置如何，该服务自身仍然拥有对该数据的不受约束的访问权限**，并且**可以自由地以「隐私政策所允许的任何方式」使用它**。即使该服务承诺**不会把数据卖给第三方**，它**通常也会授予自己不受限制地去内部处理与分析这些数据的权利，而且往往会远远超出用户明显可见的范围。**
>
> **这种「隐私权从个体大规模地转移给公司」的现象在历史上是前所未有的** [99]。**监视一直都存在着**，但**它过去是昂贵的、手工的，而不是可扩展且自动化的**。**信任关系也一直存在着**（例如在**病人与其医生**之间，或者在**被告与其律师**之间）——但**在这些情形下，数据的使用受到严格的伦理、法律与监管约束的治理**。而**互联网服务让「在没有有意义的同意的情况下积累海量的敏感信息、并在用户不理解其私人数据发生了什么的情况下大规模地使用它」变得容易得多。**

###### Data as assets and power（p540）

由于**行为数据是用户与某个服务进行交互的副产品**，它有时被称为「**数据尾气（data exhaust）**」——这个词暗示**这些数据是毫无价值的废料**。这样看来，**行为分析与预测分析可以被视为一种回收再利用（recycling）**：它**从那些本来会被丢弃的数据中提取出价值**。

> [!abstract] 更正确的看法恰恰相反
> **从经济学的角度看**：**如果定向广告才是支撑某个服务的东西**，那么**关于人们的行为数据就是该服务的核心资产**。在这种情况下，**用户与之交互的那个应用，只不过是一种手段，用来把用户诱进、并让他们向这套监视基础设施喂入越来越多的个人信息** [99]。**那些经常在在线服务中得到表达的、令人愉悦的人类创造力与社会关系，被这台数据抽取机器犬儒地利用了。**
>
> 「个人数据是一种有价值的资产」这个论断，**得到了数据经纪人（data brokers）这一存在的支持**：**一个在暗中运作的灰暗产业**，它**购买、聚合、分析、推断并转售关于人们的侵入性个人数据**，主要用于营销目的 [90]。**初创公司是按它们的用户数、按「眼球（eyeballs）」来估值的**——也就是说，**是按它们的监视能力来估值的**。
>
> **因为数据是有价值的，很多人想要它。** 当然**公司想要它**——这正是它们一开始就收集它的原因。但**政府也想要得到它**：途径是**秘密的交易、胁迫、法律强制，或者干脆把它偷走** [101]。**当一家公司破产时，它所收集的个人数据是被出售的那些资产之一。** 而且**这些数据很难被保护，因此泄露发生得出奇地频繁** [102]。

> [!warning] 数据不只是资产——它是「有毒资产」
> 这些观察让批评者说：**数据不只是一笔资产，而是一笔「有毒资产（toxic asset）」** [101]，**或者至少是「危险物质（hazardous material）」** [103]。
> **即便我们认为自己有能力防止数据被滥用，每当我们收集数据时，我们都需要把「收益」与「它落入错误之手的风险」加以权衡**：
> - **计算机系统可能被犯罪分子或敌对的外国情报机构攻陷**；
> - **数据可能被内部人士泄露**；
> - **公司可能落入不与我们有共同价值观的无良管理层之手**；
> - **或者这个国家可能被一个毫不迟疑强制我们交出数据的政权接管。**
>
> **在收集数据时，我们需要考虑的不仅是今天的政治环境，还有所有可能的未来政府。** **没有任何保证能保证未来选出的每一个政府都会尊重人权与公民自由**，因此：**「安装那些有朝一日可能便利一个警察国家的技术，是一种糟糕的公共卫生习惯（poor civic hygiene）」** [104]。
> **「知识就是权力」，正如那句古老的格言所说。** 而且更进一步：**「在审视他人的同时避免自己被审视，是最重要的权力形式之一」** [105]。**这正是极权政府想要监视的原因：它给予它们控制人口的权力。** 尽管**今天的科技公司并没有公然地追求政治权力**，但**它们所积累的数据与知识，仍然给了它们对我们生活的大量权力**——而**这其中的大部分是隐蔽的、处在公众监督之外的** [106]。

###### Remembering the Industrial Revolution（p541）

**数据是信息时代的定义性特征。** **互联网、数据存储、处理、以及软件驱动的自动化，正在对全球经济与人类社会产生重大影响。** 由于**我们的日常生活与社会组织在过去十年里发生了变化，并且在未来几十年里大概还会继续发生根本性的变化**，人们会很自然地**联想起与工业革命的类比** [87, 96]。

> [!abstract] 工业革命这面镜子（p541–542）
> **工业革命**是由重大的技术与农业进步催生的，并且**从长远来看带来了持续的经济增长与生活水平的显著提高**。
> 然而**它也伴随着重大的问题**：**空气污染**（由于烟雾与化学过程）与**水污染**（来自工业与人类排泄物）**极其可怕**；**工厂主过着奢华的生活，而城市工人往往住在非常糟糕的住房里，并在恶劣的条件下长时间工作**；**童工非常普遍**，包括在矿井里的**危险且报酬微薄的工作**。
> **过了很久之后，保障措施才得以建立**：**环境保护法规、工作场所的安全规程、禁止童工、食品卫生检查**等等。**毫无疑问，当工厂不再能够把废料倒入河流、出售变质食品或剥削工人之后，做生意的成本上升了。可是作为一个整体的社会获益巨大，而我们之中很少有人愿意回到那些法规之前的时代** [87]。
>
> **正如工业革命有着一个需要被治理的黑暗面，我们向信息时代的这场转型也有着我们必须直面并解决的重大问题。我认为：数据的收集与使用就是其中之一。** 用 **Bruce Schneier** 的话说 [96]：
> > **数据是信息时代的污染问题，而保护隐私就是它的环境挑战。几乎所有计算机都在生产信息。它留在那里、不断发酵。我们如何处理它——我们如何封存它、如何处置它——关系到我们信息经济的健康。正如我们今天回望工业时代最初的几十年、并疑惑我们的祖先在匆忙建造一个工业世界时怎么能忽视污染一样，我们的孙辈会在信息时代最初的几十年里回望我们，并根据我们如何应对「数据收集与滥用」这一挑战来评判我们。**
>
> **我们应当努力让他们感到骄傲。**

###### Legislation and self-regulation（p542）

**数据保护法律也许能够帮助维护个人的权利。** 例如，**1995 年的《欧洲数据保护指令》**规定：个人数据必须「**为了特定的、明确的、合法的目的而被收集，并且不得以与那些目的不相容的方式被进一步处理**」；此外，数据还必须「**与其被收集的那些目的相关地是充分的、相关的、并且不过量的**」[107]。

然而，**这部立法在今天的互联网语境下是否有效，是很可疑的** [108]。**这些规则与「大数据」的哲学直接抵触**——后者恰恰是要**最大化数据收集、把它与其他数据集组合起来、并通过试验与探索来产生新的洞见**。
而**探索意味着把数据用于不可预见的目的**，这**恰恰处在「用户给出同意时所对应的那些特定且明确的目的」的反面**（**如果我们还能有意义地谈论「同意」的话** [109]）。**更新的法规目前正在制定之中** [89]。

> [!note] 反对监管的声音并非全无道理（p542）
> **收集了大量关于人的数据的那些公司，反对监管，说它是一种负担、是对创新的阻碍。在某种程度上，这种反对是有道理的。**
> 例如**在共享医疗数据这件事上**：一方面**对隐私有明确的风险**，但另一方面**也存在潜在的机会**——**如果数据分析能够帮助我们实现更好的诊断或找到更好的治疗方案，有多少死亡可以被避免？** [110] **过度监管可能会阻止这样的突破。很难在这些潜在的机会与那些风险之间取得平衡** [105]。

> [!tip] 作者呼吁的文化转变（p542）
> 从根本上讲，我认为**我们需要科技行业在对待个人数据方面发生一场文化转变**：
> 1. **我们应当停止把用户当作待优化的指标**，并**记住他们是人，理应得到尊重、尊严与自主权（agency）**；
> 2. **我们应当对我们的数据收集与处理实践进行自我监管**，以便**建立并维持那些依赖我们所写软件的人们的信任** [111]；
> 3. **我们应当把「教育最终用户了解他们的数据是如何被使用的」当作自己的责任**，而**不是把他们蒙在鼓里**；
> 4. **我们应当允许每一个个体保有他们的隐私——即他们对自身数据的控制权——而不是通过监视把那份控制权偷走。**
>
> **我们个人对自己数据的控制权，就像一个国家公园的自然环境：如果我们不明确地保护它、照料它，它就会被摧毁。那将是一场公地悲剧（tragedy of the commons），而我们所有人都会因此变得更糟。无孔不入的监视并非不可避免——我们仍然有能力阻止它。**
>
> **至于究竟怎样才能做到这一点，是一个开放的问题。** 首先，**我们不应该永远保留数据，而应当在它不再被需要时就清除它** [111, 112]。**清除数据与「不可变性」这个想法相抵触**（见 §11.2.4 Limitations of immutability，p463），**但这个问题是可以解决的**。我所看到的一个有前途的做法是：**通过密码学协议来强制执行访问控制，而不仅仅是靠策略** [113, 114]。**总的来说，文化与态度的改变将是必需的。**

#### 12.5 Summary（p543）

本章我们讨论了**设计数据系统的新方法**，并且我加入了我个人的意见与对未来的推测。

> [!abstract] 全章回顾（p543–544）
> 1. **出发点**：**没有任何单一工具能够高效地服务于所有可能的使用场景**，因此**应用必然需要组合若干不同的软件来完成它们的目标**。我们讨论了**如何用批处理与事件流让数据变更在不同的系统之间流动**，以此解决这个**数据集成问题**。
> 2. **记录系统与派生数据**：在这种做法中，**某些系统被指定为记录系统（systems of record）**，而**其他数据则通过转换从它们派生出来**。以此我们可以维护**索引、物化视图、机器学习模型与统计摘要**等等。**通过使这些派生与转换成为异步的、松耦合的**，**某个区域中的问题就不会被扩散到系统的无关部分**，从而**提升了整个系统的鲁棒性与容错性**。
> 3. **易演进**：**把数据流表达为「从一个数据集到另一个数据集的转换」，也有助于应用的演进**：如果你想改变其中的某一个处理步骤（例如改变某个索引或某个缓存的结构），你**只需要在整个输入数据集上重跑那段新的转换代码，以便重新派生出那个输出**。类似地，**如果出了错，你可以修好代码并重处理数据以作恢复**。
> 4. **解绑视角**：这些过程**与数据库内部早已在做的事情非常相似**，于是我们把「数据流式应用」这个想法重述为：**把数据库的各个组件解绑（unbundling），并通过组合这些松耦合的组件来构建一个应用**。
> 5. **可观察性层层传递**：**派生状态可以通过观察底层数据的变化而被更新**；而且，**这个派生状态本身还可以被下游的消费者进一步观察**。我们甚至**可以把这条数据流一路延伸到「正在显示数据的最终用户设备」上**，从而**构建出能够动态更新以反映数据变化、并且在离线时仍能继续工作的用户界面**。
> 6. **正确性**：接着我们讨论了**如何确保所有这些处理在故障面前保持正确**。我们看到：**强大的完整性保证可以用异步的事件处理被可扩展地实现出来**——办法是**使用端到端的操作标识符来让操作变得幂等，并异步地检查约束**。**客户端既可以选择一直等到检查通过，也可以不等待地先走下去、但要冒「必须为一次约束违反而道歉」的风险。** 这种做法**比「使用分布式事务」的传统做法可扩展得多、也鲁棒得多**，并且**与许多业务流程在实践中的实际运作方式相吻合**。
> 7. **避免协调**：**通过围绕数据流来构建应用、并异步地检查约束**，我们**可以避免大部分协调**，并创建出**既维护完整性、又表现良好的系统**——**即便在地理分布的场景下、以及在存在故障的情况下**。随后我们还谈到了**如何用审计来验证数据的完整性并检测损坏**。
> 8. **伦理**：最后，我们**后退一步，检视了构建数据密集型应用的一些伦理方面**。我们看到：**尽管数据可以被用来行善，它也可以造成重大的伤害**：做出**严重影响人们生活、并且难以申诉的决定**；导致**歧视与剥削**；使**监视常态化**；以及暴露**亲密信息**。我们还面临**数据泄露的风险**，而且我们可能会发现，**一次出于善意的数据使用也会带来非预期的后果**。
>
> **由于软件与数据正在对世界产生如此之大的影响，我们这些工程师必须记住：我们肩负着一份责任，去为我们想要生活在其中的那种世界而努力——一个以人道与尊重对待人的世界。我希望我们能够为这个目标而共同努力。**

> [!question] 第 12.4–12.5 节自测
> 1. 作者为什么在最后一章专门讨论伦理？「建有目的的系统 → 有意想不到的后果 → 工程师的责任」这条链路是什么？
> 2. ACM 的软件工程职业道德准则存在什么实践问题？
> 3. 「预测天气」与「预测某人是否可能犯罪/违约/索赔」的区别为什么关键？
> 4. 为什么从机构角度看「有疑问时倾向于说『不』」是理性的？由此产生了什么（算法监狱）？
> 5. 「机器学习就像是为偏见洗钱的机器」这句话针对的是什么信念？为什么 postal code / IP 地址会成为种族的近似指标？
> 6. 信用评分 vs 预测分析在提问方式上的差别是什么（你过去如何 vs 谁与你相似）？为什么这会造成刻板印象化？
> 7. 统计性数据为何在个别案例上经常出错（平均寿命 80 岁的例子）？
> 8. 责任与问责的三个难题（自动驾驶事故 / 算法歧视 / 向法官解释算法决策）分别怎么隐喻这层困难？
> 9. 推荐系统的回音室问题是什么？雇主使用信用评分的例子如何形成自我强化的下行螺旋？
> 10. 什么是系统思维（systems thinking）？它问的两个问题是什么（放大差异还是对抗不公）？
> 11. 「用户显式输入」与「作为副作用被追踪」两种关系有什么本质不同？
> 12. 为什么广告资助模式下「用户是客户」会变成「广告主才是客户」？作者用什么词描述这种关系？
> 13. 把「data」替换成「surveillance」的思想实验说明了什么？物联网麦克风的例子说明了什么？
> 14. 为什么当一个服务成为社会参与必需品时，「同意」不再是自由选择？
> 15. 隐私的正确定义是什么（决定权 vs 保密）？数据收集过程中隐私权发生了什么变化（转移而非侵蚀）？
> 16. 为什么仅仅「管理用户感知」是不够的？对数据必须建立怎样的失败处理机制？
> 17. 「data exhaust」这个词的误导在哪里？为什么说对广告资助的服务而言，行为数据是核心资产？
> 18. 为什么说数据是「有毒资产」？列出四种「落入错误之手」的情形。
> 19. 为什么收集数据时必须考虑「所有可能的未来政府」？
> 20. 工业革命的类比说明了什么？Bruce Schneier 那句「数据是信息时代的污染问题」包含哪几层意思？
> 21. 1995 年欧盟数据保护指令的两条核心规则是什么？为什么它与大数据哲学直接抵触？
> 22. 反对监管的合理之处（医疗数据共享的例子）是什么？
> 23. 作者呼吁的科技行业四项文化转变是什么？为什么「保留数据不要太久」与不可变性相抵触、又如何解决？
> 24. 全书最后一段要求工程师记住什么？

## 复习检查清单

> [!question] 全书级自测（合上笔记，能答出多少？）
> 1. 可靠性的三层含义（硬件故障 / 软件错误 / 人为错误）与各自的典型对策是什么？可维护性又分成哪三块（可运维 / 简单性 / 可演化）？
> 2. 描述负载用什么参数（如 Twitter fan-out 的 12k 写/秒与 300k 读/秒）？描述性能为什么要用百分位而不是平均值？尾延迟放大是怎么产生的？
> 3. 关系模型 vs 文档模型：各自的适用信号是什么（多对一/多对多、join 需求、schema-on-write vs schema-on-read）？阻抗失配具体指什么？
> 4. 声明式查询为什么优于命令式（以 CSS 选择器 / 数据库查询优化器为例）？MapReduce 查询为什么被作者批评？
> 5. LSM-Tree 与 B-Tree 的读写放大各自如何？为什么 LSM 写更快、B-tree 读更稳？「读放大 / 写放大 / 空间放大」分别指什么？
> 6. 列式存储为什么适合分析？列压缩（位图、游程编码）、排序顺序、以及「写进列存」的困难（LSM 方案）分别是什么？
> 7. 编码的三种数据流模式（数据库 / 服务 REST 与 RPC / 消息传递）各自的向前与向后兼容挑战是什么？Avro 与 Protobuf 在 schema 处理上的关键差别是什么？
> 8. 三种复制模型（单主 / 多主 / 无主）的取舍？同步 vs 异步复制？复制滞后带来的三类问题（读己之写 / 单调读 / 一致前缀读）与各自的解法？
> 9. 法定人数  + r > n$ 为什么只能给出「看起来像」的一致性？sloppy quorum 与 hinted handoff 是什么？并发写检测（版本向量、LWW、CRDT 思路）如何解决冲突？
> 10. 分区的两条基本策略（按 key 范围 / 按 key 哈希）与各自的代价？热点如何缓解？二级索引的两种分区方式（按文档 / 按词条）？再平衡的三种策略（为什么 hash mod N 不行）？
> 11. ACID 四个词各自的真实含义是什么？为什么「一致性」其实主要是应用的属性？
> 12. 弱隔离级别全景：read committed 防什么、快照隔离如何实现（MVCC 可见性规则）、丢失更新的四种解法、写偏斜与幻读是什么、物化冲突怎么做？
> 13. 三种可串行化实现（实际串行执行 / 2PL / SSI）的机制、性能与适用边界是什么？SSI 的两种检测（陈旧 MVCC 读 / 影响先前读的写）是什么？
> 14. 分布式系统的「部分失效」为什么与单机崩溃根本不同？超时时间该怎么定？网络拥塞的四个排队点在哪里？同步网络与异步网络的差别是什么？
> 15. time-of-day clock 与 monotonic clock 的差别？为什么不能依赖同步时钟排序（LWW 的坑）？进程暂停（GC、VM 挂起、笔记本合盖）会造成什么问题？
> 16. 「真相由多数定义」意味着什么？为什么需要 fencing token？系统模型的三类假设（崩溃-停止 / 崩溃-恢复 / 拜占庭）与安全 / 活性的区别是什么？
> 17. 线性一致性的定义是什么？它与可串行化的区别？它需要什么才能成立（为什么「看似线性一致」的法定人数读写其实不成立）？CAP 为什么被作者批评为「无用」？
> 18. 因果一致性 vs 全序 vs 线性一致性的强度关系？Lamport 时间戳给出什么、还差什么？全序广播的两个用途与两种实现（用线性化存储实现全序广播 / 用全序广播实现线性化存储）？
> 19. 2PC 的「承诺」性质是什么？协调者崩溃为什么无法恢复？为什么需要 3PC？XA 事务在实践中有哪些问题（锁、协调者日志、异构局限）？
> 20. 共识的四个性质与 epoch 编号 + 法定人数为什么能同时保证安全性与活性？FLP 结果到底说了什么、没说什么？
> 21. 批处理的 Unix 哲学三原则（统一接口 / 逻辑与接线分离 / 透明）是什么？为什么 sort 是 Unix 工具里最强大的那个（外存排序 + 多核并行）？
> 22. MapReduce 的三个 join 算法（sort-merge / broadcast hash / partitioned hash）与倾斜（hot key）处理分别是什么？批处理输出为什么不应直接写生产数据库（Voldemort 的原子切换）？
> 23. 为什么 Hadoop 要「为频繁故障而设计」（Google 的抢占率数据说明了什么）？物化中间状态的三个缺点是什么？dataflow 引擎（Spark/Tez/Flink）的六个优点是什么？容错为什么要求确定性？
> 24. 日志式消息代理（Kafka）与传统 JMS/AMQP broker 在「消费是否破坏性」「顺序」「offset 管理」「重放」上的差别是什么？consumer offset 与数据库复制的 LSN 是什么关系？
> 25. CDC 与事件溯源的区别是什么？日志压缩为什么能在 CDC 上可用、在事件溯源上常常不可用？「状态是事件的积分、变更流是状态的微分」怎么理解？
> 26. 四种窗口（tumbling / hopping / sliding / session）？event time 与 processing time 混淆会造成什么假象？straggler 的两种处理？
> 27. 三种流 join（stream-stream / stream-table / table-table）与「时间依赖的 join」（缓慢变化维）问题？
> 28. 流容错的四条路线（microbatching / 检查点 / 事务 / 幂等）以及「输出离开流处理器后 exactly-once 就破了」这个边界？
> 29. 全序的四个局限（分区吞吐 / 多数据中心 / 微服务 / 离线客户端）与「捕获因果依赖」的三条思路？lambda 架构的三条批评是什么？
> 30. 写路径与读路径的边界如何被索引、缓存与物化视图移动？「读也是事件」与「把写路径延伸到最终用户设备」意味着什么？
> 31. 端对端论证在「重复抑制」「校验和」「加密」三个例子上的含义？Example 12-1 为什么不正确、如何用 request ID 修好？
> 32. Timeliness 与 Integrity 的区分？为什么「违反完整性是永久不一致」？数据流系统维护完整性的四条机制是什么？
> 33. 为什么审计要端到端做？Merkle tree 与 certificate transparency 能给数据系统什么启发？
> 34. 最后：预测分析、偏见放大、反馈循环、监视与隐私决定权——作为工程师，你打算如何在自己的系统里落实这四件事？

## 相关笔记

> [!tip] 延伸复习路线（按主题聚合）
> - **基础与权衡**：**可靠性**、**可扩展性**、**可维护性**、**描述负载与性能**、**百分位与尾延迟**
> - **数据模型与编码**：**关系模型**、**文档模型**、**图数据模型**、**声明式查询**、**Protobuf**、**Avro**、**schema 演进**
> - **存储与检索**：**LSM-Tree**、**B-Tree**、**列式存储**、**物化视图**、**数据仓库**
> - **分布式数据**：**复制**、**单主复制**、**多主复制**、**无主复制**、**法定人数 quorum**、**版本向量**、**分区**、**再平衡**
> - **事务与一致性**：[[事务]]、**ACID**、**快照隔离**、**可串行化**、**2PL**、**SSI**、**线性一致性**、**因果一致性**、**CAP定理**
> - **共识与协调**：**共识**、**全序广播**、**Lamport 时间戳**、**两阶段提交**、**Paxos**、**Raft**、[[ZooKeeper]]、**fencing token**
> - **时间与故障**：**时钟同步**、**进程暂停**、**网络分区**、**Byzantine 故障**、**系统模型**
> - **批处理与流处理**：[[MapReduce]]、**批处理**、**流处理**、**窗口 window**、**事件时间 event time**、**幂等**、**Exactly-once**、**CDC 变更数据捕获**、**事件溯源**、[[Kafka]]、**日志压缩**
> - **架构与工程**：**数据集成**、**派生数据**、**写路径与读路径**、**端对端论证**、**可审计性**、**lambda 架构**
> - **伦理**：**预测分析与偏见**、**隐私与监视**、**数据伦理**
