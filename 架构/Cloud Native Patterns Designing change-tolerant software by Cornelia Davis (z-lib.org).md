---
title: "Cloud Native Patterns — Designing change-tolerant software"
source: "Cloud Native Patterns Designing change-tolerant software by Cornelia Davis (z-lib.org).pdf"
author: "Cornelia Davis"
tags:
  - 架构
  - 云原生
  - 弹性
  - 事件驱动
  - 复习笔记
date: 2026-09-23
type: review-note
pages: 399
status: 精读完成
rating: 核心必复习
source_chars: 903060
---

# Cloud Native Patterns — Designing change-tolerant software（Cornelia Davis）

> [!abstract] 全局主线：一句话讲完这本书
> **云是「在哪里」，[[云原生]]是「怎么做」。**
> 全书建立在一个词上：**change-tolerant（容忍变化）**。Cornelia Davis 从 AWS 2015-09-20 的 us-east-1 大故障讲起——同样是跑在 AWS 上，Netflix 几分钟就满血恢复，而 Airbnb/Nest/IMDb 大面积挂掉。差别不在基础设施，**在软件自身的架构与运维方式**。
>
> 由此推出云原生的定义：> [!note] 核心定义（DEFINITION，p11）
> **Cloud-native software is highly distributed, must operate in a constantly changing environment, and is itself constantly changing.**
> （云原生软件是**高度分布**的、必须运行在**持续变化的环境**中、并且**自身也在持续变化**。）
>
> 这三个特征（`highly distributed` + `constantly changing`）是全书的「咒语」（mantra），后面 12 章的每个模式都反复回到它。
>
> 由此派生出全书的心智模型（mental model，见 [[云原生]]）：
>
> | 模型实体 | 对应设计的实体 | 核心矛盾 |
> |---|---|---|
> | **Apps / Services** | 第 5、6、7 章 | 多实例冗余部署 vs. 状态；配置注入 vs. 生命周期 |
> | **Interactions** | 第 4、8、9、10 章 | 请求/响应 vs. 事件驱动；服务发现、重试、回退、熔断 |
> | **Data** | 第 12 章（穿插 4、5 章） | 单体数据库 vs. 分布式数据织网（event log / **事件溯源**） |
> | **Platform** | 第 3 章 | 很多模式不必自己实现，平台替你做 |
>
> 一句话串起 Part 2 的因果链：
> **分布 ⟹ 组件会失败/会移动 ⟹ 需要多实例（冗余）+ 无状态 + 服务发现 + 动态路由 ⟹ 交互会失败 ⟹ 需要重试/回退/**熔断**/**回压** ⟹ 数据要跨实例一致 ⟹ 需要配置服务器 + 事件日志 + **幂等**。**

> [!tip] 复习建议
> 1. 每章先抓「**问题 → 解决方案 → 实现（Spring Cloud / Kubernetes 代码或配置）→ 适用/不适用 → 对比表**」五件套。
> 2. 作者的实现全部基于 **Java + Spring Boot/Spring Cloud + Cloud Foundry/Kubernetes + MySQL/Redis/RabbitMQ**，示例服务叫 **「abundant sunshine」博客聚合器**（Posts / Connections / Connections' Posts 三个 Spring Boot 微服务）。复习时先认清这套示例拓扑。
> 3. 代码仓库：`https://github.com/cdavisafc/cloudnative-abundantsunshine`。

> [!info] 书籍元信息
> - 作者 **Cornelia Davis**（Pivotal 技术副总裁），Foreword by **Gene Kim**（《DevOps  handbook》/ State of DevOps Report 作者）。
> - Manning，ISBN **9781617294297**，2019 年出版，印刷批次末尾 `1 2 3 4 5 6 7 8 9 10 – SP – 24 23 22 21 20 19`。
> - 这是一本**架构书**，不是编程书；示例是 Java，但任何语言背景都能读。混合了大量 numbered listings 与行内代码。
> - 页码约定：本篇笔记中的 `pNN` 均为**原书印刷页码**（即目录所列页码），与 PDF 物理页相差 30 页。

---

## 目录概览（全 12 章 + 2 篇）

> [!abstract] Part 1 The cloud-native context（p1）
> 铺垫「为什么需要这些模式」——如果说 Part 2 是「怎么办」，Part 1 是「为什么值得这么办」。
>
> | 编号 | 章 | 印刷页 | 一句话定位 |
> |---|---|---|---|
> | 1 | You keep using that word: Defining "cloud-native" | 3 | 定义云原生，心智模型 |
> | 2 | Running cloud-native applications in production | 26 | 运维视角的障碍与使能者 |
> | 3 | The platform for cloud-native software | 51 | 平台演进、信条、能力边界 |

> [!abstract] Part 2 Cloud-native patterns（p81）
> | 编号 | 章 | 印刷页 | 一句话定位 | 模型实体 |
> |---|---|---|---|---|
> | 4 | Event-driven microservices: It's not just request/response | 83 | **事件驱动** vs. 请求/响应，**CQRS** | Interactions (+data) |
> | 5 | App redundancy: Scale-out and statelessness | 108 | 多实例、无状态、会话外置 | Apps/Services + data |
> | 6 | Application configuration: Not just environment variables | 139 | **配置管理**，env vs. config server | Apps/Services |
> | 7 | The application lifecycle: Accounting for constant change | 170 | 蓝绿/滚动/并行部署、凭证轮换、探针 | Apps/Services |
> | 8 | Accessing apps: Services, routing, and service discovery | 207 | 服务抽象、动态路由、**服务发现** | Interactions |
> | 9 | Interaction redundancy: Retries and other control loops | 231 | 重试、**重试风暴**、**回压**、回退、控制回路 | Interactions（客户端） |
> | 10 | Fronting services: Circuit breakers and API gateways | 267 | **熔断**、API 网关、服务网格 | Interactions（服务端） |
> | 11 | Troubleshooting: Finding the needle in the haystack | 295 | 日志、指标、**分布式追踪** | Apps + interactions |
> | 12 | Cloud-native data: Breaking the data monolith | 320 | 缓存、事件日志、**幂等**、**事件溯源** | Data |

> [!note] 全书的叙事姿态：从第一性原理出发，而非先给模式清单
> 作者不是从模式清单开始，而是**从第一性原理开始**，再用论证（有时靠逻辑、有时靠流程图）证明其有效性，最后**一遍遍用 Java/Spring 迭代实现**出来。Gene Kim 在 Foreword 里说得很准：Cornelia 先是 proves validity through argumentation，而不是 simply assert patterns。这种「原理 → 论证 → 迭代实现」的三段式在每一章都重复出现，是全书最强的教学结构。

---

# Part 1 The cloud-native context（p1）

> [!abstract] Part 1 开场（p1）
> 作者承认这部分「听起来很套话」，但坚持把它放在最前面。理由：**只有理解了应用将运行的上下文（基础设施层面的、以及更「人」的层面），才能把 Part 2 的模式用对。**
>
> 三个连锁关系务必记住：
> 1. **客户对数字产品的期望**（持续演进 + 零停机）⟹ 直接落成**对软件的需求**；
> 2. **你和同事交付产品的方式**（授权的团队 empowered teams + 「不开工单」no tickets）⟹ 决定你能否做到 1；
> 3. **应用上线 ∞ 变更**（infrastructure changes）⟹ 决定软件必须用什么样的设计模式。
>
> > [!warning] 易错点：别跳过 Part 1
> > 作者原话：`So, if you're tempted to skip these chapters, please don't. I promise that your investment here will pay dividends later.`
> > 第 2 章尤其容易被开发者跳过（「我是开发，运维的事跟我无关」），但作者明确说：**运维实践会立刻翻译成对你软件的硬性要求**（如滚动升级 ⟹ 应用必须能新旧版本并存）。

---

## 第 1 章 You keep using that word: Defining "cloud-native"（p3）

> [!abstract] 第 1 章主线
> 用一次真实事故（2015-09-20 AWS us-east-1 宕机）作为「法庭证据」，论证：**你的应用可以比它运行所在的**基础设施**更稳定**，前提是架构为「失败是常态」而设计。然后由需求分析推出云原生的三条特征，最后给出全书的心智模型。

#### 开篇：It's not Amazon's fault（p3）

**事故事实卡（复习优先级最高）**

| 项 | 数值 |
|---|---|
| 时间 | 2015 年 9 月 20 日（周日） |
| 故障方 | AWS us-east-1（N. Virginia）region |
| 核心中断时长 | **约 5 小时**（视口径可能更长） |
| 受影响的公司 | Netflix、Airbnb、Nest、IMDb 等 |
| AWS SLA | 多数服务 **99.95% uptime guarantee** |
| Netflix 恢复耗时 | 「几分钟」后完全可用（事故期间仍在 AWS 上跑） |
| Netflix 当时占美国互联网带宽 | **36%**（美国第一大流量站点） |

> [!note] 核心论点：Amazon 不为你的宕机背锅
> 作者的话：`But you'd be wrong. Amazon isn't to blame for your outage.`
> 理由递进：
> 1. 云厂商当然有保障平台的责任（用 SLA 兜底，做不到用户可以换供应商）——这一点作者没有否认；
> 2. 但**运行在某个基础设施上的应用，本身可以比该基础设施更稳定**（`the applications you're running on a particular infrastructure can be more stable than the infrastructure itself`）；
> 3. 这本书要教的就是「怎么做到的」。

**Netflix 的自述原文（必须记住这段，是全书立意所在）**

> Netflix did experience a brief availability blip in the affected Region, but we sidestepped any significant impact because **Chaos Kong** exercises prepare us for incidents like this. By running experiments on a regular basis that simulate a Regional outage, we were able to identify any systemic weaknesses early and fix them. When **US-EAST-1** became unavailable, our system was already strong enough to handle a traffic failover.

> [!tip] Chaos Kong / **混沌工程**
> Netflix 的 Chaos Kong 是定期**模拟整个 region 失效**的演练，远高于常见的 Chaos Monkey（随机杀实例）。关键认知：这不是「测出来好运」，而是把「假设失败一定会发生」变成**日常的、有投入的工程实践**。参见 `http://mng.bz/P8rn`（Chaos Engineering Upgraded）。

#### 冗余是 uptime 的第一答案（p4）

> [!note] 为什么 Netflix 能这么快恢复？**Redundancy（冗余）。**
> 作者给出的推论链：
> 1. 没有任何单一硬件能保证 100% 在线 ⟹ 必须放冗余；
> 2. AWS 自己也做冗余，并把这些**冗余抽象**开放给用户使用；
> 3. 用户要做的，是把应用**跨 AZ、跨 region** 部署，并在失效时把流量导到健康实例。

**AWS 的分层地理结构（写书当时）**

| 层级 | 说明 | 当时的实例 |
|---|---|---|
| **Region** | 地理区域 | EC2 分布在 Ireland、Frankfurt、London、Paris、Stockholm、Tokyo、Seoul、Singapore、Mumbai、Sydney、Beijing、Ningxia、Sao Paulo、Canada，以及美国境内 4 处（Virginia、California、Oregon、Ohio） |
| **Availability Zone（AZ）** | region 内的进一步分区，资源互相隔离 | 每个 region 内多个 AZ（图中示意每个 region 4 个：`a/b/c/d`） |
| **应用部署位置** | 应用跑在 AZ 内，**且可同时跑在多个 AZ、多个 region** | — |

> [!info] 建议复习原书图表：第 5 页 - 图 1-1
> 一句话概括：3 个 region（us-east-1 / us-west-1 / us-west-2）× 每个 4 个 AZ 的层次图；
> 核心结论是**区域（region）映射到地理位置、AZ 在单一 region 内提供进一步的冗余与故障隔离**——故障隔离（isolation）才是 AZ 的真正价值，它 limiting the effects of a failure in one AZ rippling through to another。

> [!info] 建议复习原书图表：第 5 页 - 图 1-2
> 一句话概括：把公司 logo 摆进 region/AZ 图里——IMDb 只占单 AZ，Nest 占单 region 多 AZ，Netflix 占多 AZ 多 region；
> 核心结论是**部署拓扑直接决定 resiliency profile（弹性画像）**，同样的事故，三家的恢复能力天差地别。这是「Cloud 只是 *where*」的最佳反例。

> [!info] 建议复习原书图表：第 6 页 - 图 1-3
> 一句话概括：整块 us-east-1 region 变灰的单 region 失效图；
> 核心结论是**只要架构与部署得当，数字服务可以扛住整个 region 级别的广泛失效**——这正是 2015 年那次事故的真实写照（只有 us-east-1 全黑）。

> [!warning] 作者声明：图 1-2 的部署分布是**假设性的**
> 原文：`(I have no explicit knowledge of how Netflix, IMDb, or Nest have deployed their applications; this is purely hypothetical, but illustrative nevertheless.)`
> 即：Netflix 多 region、IMDb 单 AZ 这套摆位是**为了示意**，不是泄漏真实部署。复习时不要把这个当作这些公司的真实架构来背。

> [!note] 里程碑 NOTE（p6，全书的题眼）
> **Cloud-native software is designed to anticipate failure and remain stable even when the infrastructure it's running on is experiencing outages or is otherwise changing.**
> （云原生软件被设计成**预期失败**，即使运行它的基础设施正在宕机或正在变化，它依然保持稳定。）

#### 过去的做法 vs. 今天的做法（p6）

对比表（这是理解「为什么是现在」的关键）：

| 维度 | 传统（Prior approaches） | 云原生（Netflix / Google / Twitter / Facebook / Uber） |
|---|---|---|
| 对变更/失败的态度 | **change/failure is the exception**（异常） | **change/failure is the rule**（常态） |
| 实现方式 | bespoke solution，**bolt-on**（外挂）到并非为此设计的系统上 | 从架构基因里内置 |
| 知识分布 | 集中在少数 **rock stars** 身上 | 沉淀为团队的常规工程实践 |
| 达成 SLA 的手段 | 非常规的设计/配置/测试机制，「尽力让系统有反应」 | 常规 experiment + architecture |
| 覆盖范围 | 多见于金融等 mission-critical 领域 | 成为大规模互联网原生公司的普遍做法 |

> [!warning] 易错点：不要以为「主备/双活」是新东西
> 作者明确指出：**active/active 系统早就有了**（尤其在金融业），「You're right.」但**新的是达成方式**——过去是把容错能力**外挂**到一个并未照此设计的系统上；今天是把「为失败而设计」做成**架构与工程实践的内生成分**，而且**变更与失败不再是异常事件，而是常态**。

> [!note] 第二个里程碑 NOTE（p7）
> **Failure is the rule, not the exception.**
> （失败是常态，不是例外。）
> 这句话从哲学层面解释了为什么「chaos」实验要常态化、为什么软件要能在任意时刻丢掉任意实例。

---

### 1.1 Today's application requirements（p7）

> [!abstract] 1.1 主线
> 数字体验已不再是生活的「边车」（sidecar），它参与到我们大部分日常活动中。这种无处不在推高了期望，落成 **5 个硬需求**：零停机、缩短反馈周期、移动与多设备、连接设备（**IoT**）、数据驱动。
> 关键句：`You, the developer, are one of the parties responsible for meeting those needs.`——**这是开发者（不只是运维）的需求。**

##### 1.1.1 Zero downtime（p7）

**量化冲击（记住这两个数）**

| 数据 | 值 |
|---|---|
| 2013 年 Forbes 估算 Amazon 一次非计划宕机的损失 | **13 分钟 ≈ 200 万美元**（折合约 **$66,240/分钟**） |
| 停机的影响 | 显著营收损失 + 客户不满（planned downtime 也一样） |

> [!note] 核心考点：零停机**不只是运维的事**
> 开发者/架构师的责任是设计一个「松耦合」的系统：
> 1. **组件松耦合** ⟹ 可冗余部署 ⟹ 用冗余补偿不可避免的失效；
> 2. **有 air gaps（隔离带）** ⟹ 阻止失效**级联**扩散到全系统；
> 3. **设计中预留** ⟹ 计划性事件（如升级）也能零停机完成。
>
> 三个关键词记牢：**loosely coupled components** / **redundancy** / **air gaps**。

##### 1.1.2 Shortened feedback cycles（p7）

- 竞品竞争 + 消费者期望升级 ⟹ 发布频率从「几周一次」推进到**每月数次、每周数次、甚至一天数次**。
- **最重要的驱动力不是「让客户兴奋」，而是降低风险（reduction of risk）。**

> [!note] 风险下降的机制：这是本书少数几种「流程论证」
> 从你产生一个 feature idea 的那一刻起就承担风险：
> - 这是个好点子吗？客户会用吗？有没有性能更好的实现方式？
>
> 无论事前预测多努力，**reality is often different from what you can anticipate**。最好的解法就是：**早点放一个早期版本出去 ⟹ 收集反馈 ⟹ 修正甚至彻底转向（change course）**。
> ⟹ **Frequent software releases shorten feedback loops and reduce risk.**

> [!warning] 为什么单体不支持快速发布？（必背的完整因果链）
> 1. 单体里有**太多互相关联的子系统**，却由**互相独立的团队**分别开发测试；
> 2. 任何发布前必须**作为整体（as a whole）做测试**；
> 3. 然后走一套**脆弱的打包流程（fragile packaging process）**；
> 4. 一旦在集成测试后期发现缺陷（defect found late），**漫长而费力的流程要从头再来**。
> ⟹ 结论：`New software architectures are essential to achieving the required agility in releasing software to production.`

##### 1.1.3 Mobile and multidevice support（p8）

| 事实 | 数据/出处 |
|---|---|
| 移动端上网首超桌面 | **2015 年 4 月**，Comscore 报告（首次） |
| 至少需支持的平台 | iOS、Android，以及桌面（仍占显著份额） |
| 用户体验诉求 | 体验要在设备间**无缝迁移**（如 Apple TV 上看电影 → 上火车后换手机看） |

> [!note] 两个容易被忽略的设计后果
> 1. **移动端使用模型与桌面显著不同**：例如银行应用必须扛得住「等待周薪到账」的用户**频繁重复刷新**带来的请求尖峰。
> 2. ⟹ **核心服务必须能被所有前端设备复用**（`Core services must be implemented in a manner that they can back all of the frontend devices serving users`），并且系统要能在需求**扩张与收缩**时自适应。

##### 1.1.4 Connected devices—also known as the Internet of Things（p8）

| 事实 | 数据 |
|---|---|
| 联网设备规模 | 数十亿（billions）设备接入互联网 |
| 家庭自动化市场（IoT 的一小部分） | 预计到 **2022 年达 530 亿美元**（Zion Market Research 调研） |
| Gartner 预测（2017） | 全球在用 connected things **84 亿** |
| 作者自购的家庭 IoT 系统成本 | 一次寒潮（**-26 华氏度**）冻裂水管后购入联网恒温器 + 若干温度传感器，**花费不到 300 美元** |

其它 connected devices 举例：汽车、家电、农业机械、**喷气发动机**、以及我们口袋里的超级计算机（智能手机）。

> [!note] IoT 从两个根本层面改变软件
> 1. **数据量暴增**：数十亿设备以「每分钟多次」甚至「每秒多次」的频率广播数据；
> 2. **计算基底必须不同于过去**：更高度分布，算力放到**「边缘」（edge）**，更靠近设备本身。
>
> ⟹ 数据量 + 基础设施架构的双重改变，** necessitated new software designs and practices**。

##### 1.1.5 Data-driven（p9）

> [!note] 三大趋势叠起来，让「大型集中式共享数据库」失效
> | 趋势 | 后果 |
> |---|---|
> | 数据量上升 | 传输/存储瓶颈 |
> | 数据源更广泛分布 | 集中式收集不现实 |
> | 软件交付周期缩短 | 共享库需要跨应用协调，成为发布瓶颈 |
>
> **喷气发动机例子（原书最有力的一个论证）**：
> - 一台发动机有**数百个传感器**；
> - 它经常与存放数据库的数据中心**断连**；
> - 即便建立了连接，带宽限制也不允许在**短暂的连通窗口**内把全部数据传输过去。

**共享数据库的第二个致命问题：流程耦合**
> 共享数据库需要**大量跨应用的流程与协调**来统一（rationalize）数据模型与交互场景 ⟹ 这是**缩短发布周期的重大阻碍（a major impediment）**。

> [!note] 替代方案：从「单一共享库」到「分布式数据联邦」
> `these application requirements call for a network of smaller, localized databases, and software that manages data relationships across that federation of data management systems.`
> ⟹ 这种新的**软件开发与管理敏捷性需求，一直贯穿到数据层**（这是第 12 章的伏笔）。

**数据的价值闭环**
> 所有新获得的数据如果不用就没价值。今天的应用必须**用数据提供更大的客户价值**（smarter applications）。
> 例子：地图应用结合**网联汽车/移动设备的 GPS 数据 + 道路与地形数据**，提供**实时路况与路线规划**。
> ⟹ 过去那种「精心设计、为预期场景仔细调参的算法」，正在被**持续被修订、甚至能自我调整的算法与配置**所取代。

#### 1.1 收束（p10）

> [!note] 四个用户级需求（记牢，是 Part 2 模式存在的理由）
> 1. **constant availability**（持续可用）
> 2. **constant evolution with frequent releases**（持续演进 + 频繁发布）
> 3. **easily scalable**（易扩展）
> 4. **intelligent**（智能化）
>
> 这些**无法**用过去的软件设计与管理体系来满足。⟹ 那么，能满足它们的软件，究竟长什么样？

---

### 1.2 Introducing cloud-native software（p10）

> [!abstract] 1.2 主线
> 把 1.1 的需求逐条「往因下推」，得到一组属性；把属性再往因下推一轮，得到最终定义。1.2 下有三个小节：1.2.1 给出定义，其后是「云原生的心智模型」（p12）与「云原生软件实战」（p17）。

#### 1.2.1 Defining "cloud-native"（p10）

> [!question] 引导问题
> `What characterizes cloud-native software?`（什么样的软件才配叫云原生？）——作者的方法是**把 1.1 的需求再往下分析一层**，看图 1-4、图 1-5 的因果链。

**需求 ⟹ 属性（第一轮，图 1-4）**

| 需求 | 推出的属性 |
|---|---|
| 永远在线 | 必须对基础设施的失败与变更（planned or unplanned）**resilient**；必须能 adapt ⟹ 模块化（**modular design**，擅长 Limiting the blast radius）⟹ **redundancy** 贯串设计 |
| 频繁发布（单体做不到） | ⟹ 更小、更松耦合、**可独立部署与发布**的组件 ⟹ **microservices** |
| 移动/物联网接入（人 + 非人都 24/7 在线） | ⟹ 请求与数据量如**潮汐波动** ⟹ 必须**dynamic scaling** 且在压力下仍能 adequate 运作 |

> [!note] 属性归类的两类启示
> - **架构性启示（architectural implications）**：软件由「冗余部署的、独立的组件」构成；
> - **管理性启示（management practices）**：部署必须**适应不断变化的基础设施**与**波动的请求量**。

**属性 ⟹ 定义（第二轮，图 1-5，p11）**

1. **⟹ 高度分布（highly distributed）**
   - 由「独立组件 + 冗余部署」必然推出分布。
   - 反证：如果冗余副本**都部署在彼此很近**的地方，本地失效的风险会波及全部副本（`you'd be at greater risk of local failures having far-reaching consequences`）。
   - 为了高效利用基础设施，当你**新增实例应对增长的请求量**时，必须能把它们撒到你可用基础设施的**宽阔地带**——甚至可能包括 AWS、GCP、Azure 这样的公有云。

2. **⟹ 持续变化（constantly changing）**
   - adaptable = **able to adjust to new conditions**；此处的 conditions 指「基础设施的条件」与「相互关联的软件模块集合」。
   - 二者**内在地纠缠**：基础设施变 ⟹ 软件变，反之亦然。
   - **频繁发布 = 频繁变更**；**通过扩缩容应对请求波动 = 持续调整**。
   - ⟹ 你的软件和运行它的环境，**都在持续变化**。

> [!info] 建议复习原书图表：第 10 页 - 图 1-4
> 一句话概括：最上面一排是需求（always up / frequent release / mobile+IoT / data-driven），因果箭头向下指向 derived attributes；
> 核心结论是**每条需求都能机械地推导出一组架构属性**（modular、redundantly deployed microservices、elastic），云原生不是拍脑袋的风格选择。

> [!info] 建议复习原书图表：第 11 页 - 图 1-5
> 一句话概括：把图 1-4 的属性再往因下推一层，收敛为两个词 `highly distributed` + `constantly changing`；
> 核心结论是**这两句话是全部后续章节模因的「父母」**，作者称之为 `this will be your mantra`。

> [!note] DEFINITION（p11，全书最核心的一句话，务必逐字背）
> **Cloud-native software is highly distributed, must operate in a constantly changing environment, and is itself constantly changing.**

> [!tip] 作者的自我预警
> 云原生软件还有**很多更细的机制**（这些细节填满了本书剩下的篇幅），但归根结底全部回到这三个核心特征。作者承诺会**反复把你拉回**「极端分布」与「持续变化」这两个锚点（`I'll repeatedly draw you back to extreme distribution and constant change`）。
> ⟹ 复习时的自查方法：**每学一个模式，问自己「它是在解决『分布』带来的问题，还是『变化』带来的问题？」** 答不上来就是没学透。



#### 1.2.2 A mental model for cloud-native software（p12）

> [!abstract] 为什么要心智模型
> 引用 **Adrian Cockcroft**（Netflix 前首席架构师、后任 AWS 云架构战略 VP）：开车的复杂性在于你要一边控制车、一边导航街道、还要保证不撞上同样在复杂操作的其他司机。**你之所以能做到，是因为你已经形成了一个模型**，让你理解这个世界并在不断变化的环境中操控你的工具（车）。
> ⟹ 写云原生软件同样复杂，所以作者给出一套模型来**把无数关注点理出秩序**（bring order to the myriad of concerns）。

**从最熟悉的三件套开始（图 1-6，p12）**

| 元素 | 定义 | 例子 |
|---|---|---|
| **App** | 你要写的绝大多数代码所在之处、业务逻辑所在 | 接客户订单 → 校验仓库库存 → 通知计费部门 |
| **Service** | App 依赖的、**被调用以获取信息或采取动作的**其它组件 | 客户计费 |
| **State** | 有些服务**存储状态** | 仓库库存 |

> [!info] 建议复习原书图表：第 13 页 - 图 1-6
> 一句话概括：只有三个框的极简图——App → Service → State。
> 核心结论是**这是角色的划分而不是物理层次**：同一样东西在不同关系里会扮演不同角色。

> [!info] 建议复习原书图表：第 13 页 - 图 1-7
> 一句话概括：在前图基础上加「极端分布」——每个 app 都有**多实例**，大多数 app 同时也充当 service，部分 service 专门是 stateful；
> 核心结论是**云原生就是把熟悉的概念加上「到处冗余」和「持续变化」**，模块化单元本身不变，变的是它们的数量与位置。

**关键洞察：万物皆服务（p14）**

> [!note] 判断规则
> **任何有箭头指向它的实体（即被别的组件依赖），就是服务。** 对——几乎一切都是服务。连拓扑根部的那个 App，因为软件的消费者（用户）有箭头指向它，它也是服务。

角色组合表：

| 标注组合 | 含义 |
|---|---|
| App + Service | 你写代码的地方，同时也被别人调用 |
| Service + State | 专门管理状态的服务（如有状态数据库/队列） |
| 只有 App（本书图中标注 `app`） | 无状态的服务（stateless services） |

> [!note] 三实体模型的正式定义（图 1-8，p14-15）
> 1. **The cloud-native app** —— 你写代码的地方，业务逻辑所在。它是组合的一部分，**单个 app 很少是完整的数字解决方案**。它在箭头的这端或那端（或两端），因此必须实现特定行为才能参与这种关系；还必须被构造成能支持**扩缩容与升级**等云原生运维实践。
> 2. **Cloud-native data** —— 状态存放之处。**这与过去架构显著不同**：过去常用集中式数据库给大部分软件存状态（一个患者库里同时放用户档案、账户明细、评价、订单历史、支付信息……）。云原生把代码拆成许多小模块，**数据库也同样被分解并被分布化**。
> 3. **Cloud-native interactions** —— 云原生软件是「云原生 app + 云原生数据」的**组合（composition）**，而它们的交互方式**最终决定**了整个数字解决方案的功能与质量。由于极端分布与持续变化，这些交互相较以往架构发生了显著演进，有些交互模式是**全新的**。

> [!warning] 易错点：为什么「服务」不在三实体之列？
> 作者一开始讲的就是 services，但最终模型里却没有它。两个原因：
> 1. **几乎一切都是服务**（app 和 data 都是），列出来没有区分度；
> 2. 更重要的是，**服务之间的交互比服务本身更有趣**（`the interactions between services are even more interesting than a service alone`）。结论：**Services pervade through the entire cloud-native software model.**（服务渗透于整个模型。）

**回到需求：三实体各自面临哪些关注点（p15-17）**

> [!note] CLOUD-NATIVE APPS 的关注点（p15）
> 1. **容量通过增删实例来扩缩** ⟹ **scale-out/in**，与过去的 **scale-up**（纵向）截然不同。部署得当时，多实例本身就在不稳定环境中提供了可观弹性。
> 2. **把状态赶出 app**：一旦某实例被扰动，你可以**直接新建一个实例接回去**，恢复动作最简单。
> 3. **配置的独特挑战**：你有 **100 个实例**、环境还在持续变化时，「把新配置丢到已知文件系统路径然后重启 app」的日子一去不返。更别说这些实例还在你的分布式拓扑里到处移动——把老一套做法搬到不停移动的实例上，是 sheer madness（纯粹的疯狂）。
> 4. **应用生命周期管理方式要改**：注意**不是**软件交付生命周期（SDLC），而是**真正的 app 的启动与关闭**。你必须重新审视如何 start / configure / reconfigure / shut down。

> [!note] CLOUD-NATIVE DATA 的关注点（p16）
> 1. **必须拆开数据单体（break apart the data monolith）**。过去几十年组织在「集中式大数据模型」上投入巨大：跨领域通用的概念最好集中地当作单一实体处理。**医院里的「患者」**概念就同时出现在临床/护理、计费、体验调查等系统中，于是开发者做了一个统一模型、往往一个统一数据库。**这种思路在现代软件里行不通**：演进慢、脆（brittle），并且最终会 rob（剥夺）看似松耦合的 app fabric 的敏捷性与健壮性 ⟹ 你需要像建分布式 app fabric 一样，**建一个分布式 data fabric**。
> 2. **分布式 data fabric 的构成**：彼此独立的、**fit-for-purpose（为特定用途挑选）**的数据库（即支持 **polyglot persistence** 多语言持久化），加上一些**只作为物化视图（materialized views）**存在的数据源（真相源在别处）。⟹ **Caching（缓存）是云原生软件里的关键模式与关键技术。**
> 3. **同一个实体出现在多个数据库时如何同步**（还是那个 patient/customers 例子）。
> 4. **终极形态：把状态当作一系列事件的结果** —— 这是分布式 data fabric 的核心。**事件溯源（event-sourcing）**模式捕获状态变更事件，**unified log（统一日志）**收集这些状态变更事件并把它们提供给该分布式数据结构的成员。

> [!note] CLOUD-NATIVE INTERACTIONS 的关注点（p16-17）
> 1. app 多实例访问 ⟹ 必须有某种 **routing system**（路由系统），**同步请求/响应**与**异步事件驱动**两种模式都要覆盖。
> 2. 在高度分布、持续变化的环境中，必须考虑**失败的访问尝试**。**Automatic retries 是云原生软件里必不可少的模式**，但如果管得不好，**会把整个系统搅得天翻地覆（wreak havoc）** ⟹ 有自动重试就**必须有**熔断**器**。
> 3. 因为云原生软件是**组合体**，单个用户请求要调用一大堆相关服务 ⟹ **用户体感取决于对「组合」的管理**（每个服务 + 服务之间的交互）。**应用指标与日志虽然我们做了几十年，但在新场景下必须专门化。**
> 4. 模块化最大的好处之一是**便于局部独立演进**，但这些独立部件最终要合成一个整体 ⟹ **交互协议必须适合云原生语境**，例如**支持并行部署（parallel deploys）的路由系统**。

> [!tip] 三实体 ⟹ 章节映射（复习时的总纲）
> | 实体 | 主要章节 |
> |---|---|
> | App | 5（冗余/无状态）、6（配置）、7（生命周期） |
> | Data | 4（部分）、5（部分）、12（缓存、事件日志、事件溯源） |
> | Interactions | 4（事件驱动）、8（路由/发现）、9（重试/回退/控制回路）、10（熔断/网关/网格）、11（可观测） |

#### 1.2.3 Cloud-native software in action（p17）

> [!abstract] Wizard's Bank 在线银行案例（图 1-9，p18）
> 场景：**你要注销座机**，于是登录网银改手机号。用户视角到此为止（收到「更新已保存」提示），但云原生视角下这件事牵动 9 个环节。
> 这是全书第一次把三实体模型放到一个真实拓扑里跑通，**建议把图 1-9 的 B→C→D→E→F→G→H→I 完整背下来**，后面 11 章讲的每个模式都能在这张图里找到位置。

**完整交互步骤分解（务必对照图 1-9）**

| 标记 | 发生了什么 | 牵出的模式 |
|---|---|---|
| **B** | 未登录状态下访问 **User Profile app** | app 多实例 |
| **C** | User Profile app 把你重定向到 **Authentication app**；每个 app 都有多实例，请求由 **router** 分给其中一个 | 动态路由 / **服务发现** |
| **D** | 登录过程中，Auth app 生成并把 **auth token** 存入一个**有状态服务**（Auth Token service） | 状态外置（第 5 章） |
| **E** | 带着新 token 重定向回 User Profile app，这次 router 把请求送到了**另一个实例** | **Spoiler alert: sticky sessions are bad in cloud-native software!** |
| **F** | User Profile app 调用 **Auth API service** 校验 token；该服务同样多实例；**token 的有状态服务既能被 Auth app 访问，也能被 Auth API 的任意实例访问** | 无状态 app + 共享有状态服务 |
| **o\*** | 由于 app 实例会因各种原因变化，**必须有一种协议持续把新的 IP 地址更新给 router** | 路由新鲜度 / 动态注册（第 8 章） |
| **G** | User Profile app 向下游 **User API service** 请求当前用户档案（含手机号）；User API 再去请求用户自己的有状态服务 | 服务组合调用 |
| **H** | 用户改完手机号点 Submit，User Profile app **把新数据发到一个 event log** | **事件驱动** / event log（第 4、12 章） |
| **I** | **最终**（eventually）User API service 的某个实例拾取并处理这条变更事件，向 Users 数据库发出写请求 | 异步写回 / 最终一致 / **幂等** |

> [!warning] 原文标注疑缺陷
> 上述步骤里，那一条（持续向 router 更新 IP）在原书中标记为 `o*`，而其它条目为 `B C D E F G H I`。**语料此处疑为排版/OCR 残缺**，很可能本应是某个带圈字母（如 A 或另一个编号）。笔记按原文如实标注，不做推测性补全。

> [!info] 建议复习原书图表：第 18 页 - 图 1-9
> 一句话概括：User Profile app / Auth app（多实例）+ Auth API service / User API service（多实例）+ Router + Event log + Auth tokens / Users 两个有状态服务的全景图；
> 核心结论是**同一套软件里同时存在请求/响应（C/E/F/G）与事件驱动（H/I）两类交互协议**，而且用户根本感知不到。

> [!info] 建议复习原书图表：第 19 页 - 图 1-10
> 一句话概括：一套银行产品里有两个独立软件及其各自的数据资产——网银里有 `Users` 服务，柜员系统里有 `Customers` 服务；
> 核心结论是**云原生连数据层都倾向松耦合**：同一个人在两个系统里分别叫 user 和 customer，各存各的。

> [!info] 建议复习原书图表：第 20 页 - 图 1-11
> 一句话概括：在图 1-10 之上加了一个标注为 **Distributed data coordination** 的方框；
> 核心结论是**这是一个「问题陈述」而不是解决方案**——作者明确否认暗示了归一化数据模型、hub-and-spoke 主数据管理或任何具体技术（`please accept this as a problem statement; I promise we'll study solutions soon`）。

> [!note] 收束：从图 1-9/1.10/1.11 你只需要带走两句话
> 1. **The software solution comprises quite a distribution of a great many components.**（该解决方案由大量组件的高度分布构成。）
> 2. **Protocols exist to specifically deal with the change that's inflicted upon the system.**（存在专门用来应对「施加于系统的变更」的协议。）

---

### 1.3 Cloud-native and world peace（p21）

> [!abstract] 1.3 定位：给云原生泼一盆冷水
> 作者见过太多「包治百病」的技术浪潮：**1980 年代末 OOP 出现**时，有些人仿佛觉得软件以后会自己写自己。夸大其词不会成真，但被炒作的技术**确实**在许多方面带来了改进（构建与管理的简易性、健壮性等）。
> ⟹ 今天的云原生架构（常被称为 microservices）也一样：**spoiler alert, they also won't lead to world peace**；即便它会成为主流（作者相信会），**它也不适用于一切**。

> [!note] 术语立场（脚注 8，p21，很有意思）
> 作者说：我用 microservice 这个词指代云原生架构，**但我认为这个词没能涵盖云原生软件里同样重要的另外两个实体：data 和 interactions**。
> ⟹ 这正是全书坚持用「三实体模型」而不是单讲「微服务」的原因。**复习时务必分清：微服务 ⊂ 云原生。**

#### 1.3.1 Cloud and cloud-native（p21）

> [!note] 「上云」的真实含义往往是错的
> 当一位公司老板说 `We're moving to the cloud`，他通常是想说：**把自己的部分或全部应用搬进别人的数据中心**——AWS、Azure 或 GCP。
> - 这些云提供的**原语（primitives）与本地数据中心是同一套**：**机器、存储、网络**；
> - ⟹ 这种「迁移」几乎可以**不改动**软件和现有实践就完成；
> - ⟹ 但它**不会带来**更好的软件弹性、更好的管理实践、或更敏捷的交付流程；
> - 更糟的是：**云服务的 SLA 几乎总是与本地数据中心不同**，所以在很多方面很可能出现**退化（degradation）**。

> [!note] 第三个里程碑 NOTE（p21，最著名的一句）
> **Cloud is about where we're computing. Cloud-native is about how.**
> （云是关于**在哪里计算**；云原生是关于**怎么计算**。）

> [!note] 推论：企业内网也能做云原生
> `If cloud-native is about how, does that mean you can implement cloud-native solutions on premises? You bet!`
> 作者观察到：**与她合作做云原生转型的大多数企业，第一步都是在自己的数据中心里做的** ⟹ 这意味着**本地计算基础设施必须能支持云原生软件与实践**（这就是第 3 章的主题）。
> 但请记住：`cloud-native isn't for everything`。

#### 1.3.2 What isn't cloud-native（p22）

> [!abstract] 不该云原生的三种情况（**强模式必考**）

| # | 情况 | 原书论据 |
|---|---|---|
| 1 | **软件与基础设施本身不需要** | 如果软件**不分布**、且**很少变化**，你可以依赖一份稳定性——而这份稳定性是现代大规模 Web/移动应用**永远不该假设**的。例子：**洗衣机里的嵌入式代码**可能连支撑冗余所需的计算与存储资源都没有；作者家的 **Zojirushi 电饭煲**依据板载传感器调节烹饪时间与温度的软件，根本不必把部件跑在不同进程里（坏了最糟也就是叫外卖）。 |
| 2 | **云原生的某些固有特性不适合该问题** | 许多新模式给你的是**最终一致性（eventually consistent）**系统。前者 OK：**网络抖动导致推荐没立刻反映别人的五星评分**；后者不行：**银行绝不允许用户在一个网点取光资金并销户后，又因为在 ATM 上两套系统短暂断连而继续取款**。⟹ **`Eventual consistency is at the core of many cloud-native patterns, meaning that when strong consistency is required, those particular patterns can't be used.`** |
| 3 | **既有软件，重写没有立竿见影的价值** | 二十多年历史的企业几乎都有跑在 **mainframe** 上的 IT 资产，而且它们**可能还会再跑二十年**；不止 mainframe，还有大量运行在前云时代设计的基础设施上的软件。**只有当存在业务价值时才应重写**，而且即便有价值，也要按优先级在**数年**内分批更新。 |

> [!warning] 最容易背漏的一句（第 2 点的钩子）
> `Some approaches create new problems, even as they bring significant value; **debugging program flow through a bunch of distributed components can be hard**`（在一堆分布式组件中调试程序流会很困难）。这是云原生最诚实的自我批评之一，也是第 11 章存在的理由。

#### 1.3.3 Cloud-native plays nice（p23）

> [!note] 核心立场：**It's not all or nothing.**
> 云原生最终是**许多独立组件的组合**，其中某些组件不具备最现代的模式也没关系——**完全云原生的组件依然能与它们交互**。
> ⟹ 在你能用的地方应用云原生模式，**即便其它部分仍是旧设计，也能立刻带来价值**。

> [!info] 建议复习原书图表：第 23 页 - 图 1-12
> 一句话概括：Bank teller UI → Account API → **Mainframe application** → Account balances 的单链路图；
> 核心结论是**「拿不到真相源还敢放款」是不明智的**（`Dispensing funds without access to the source of record is ill-advised`）——一旦 Account API 到 mainframe 之间的网络中断，柜员就取不到客户的钱。

> [!info] 建议复习原书图表：第 24 页 - 图 1-13
> 一句话概括：把图 1-12 的每个微服务**跨多个 AZ 部署多份**（AZ1 / AZ2 各一套 App + Account API），再统一接到同一个 mainframe；
> 核心结论是**冗余 + 正确的跨故障域部署，即使在「并非完全云原生」的架构里也能带来收益**——单个 zone 的网络分区不再阻断访问。

**Netflix 的真实迁移时长（记住这个数）**

> [!note] 事实卡
> - Netflix 把整个面向客户的数字解决方案重构为云原生架构，作为其上云的一部分。
> - **整个过程耗时七年（The move took seven years）**，但在迁移过程中**就已经开始重构单体 client-server 架构的某些部分**，并**立即获得收益**。
> - ⟹ 教训：**即使是迁移途中，部分云原生的解决方案也是有价值的。**

> [!note] 为什么作者相信这套架构能主导未来一二十年？（这是区别于其它 fad 的论据）
> 1. 行业大约从 **2010 年代早期**开始试验以微服务为中心的架构，许多模式在过去数年间被不断打磨，如今理解已足够充分、采用面显著扩大。
> 2. 与其它短命潮流的关键区别：**它来自一次「计算基底的根本性转变」（foundational shift in the computing substrate）**。
>    - 过去 20–30 年占统治地位的 **client-server 模型**，诞生于计算基础设施**从 mainframe 转向大量小型计算机**的那一刻；我们为那个环境写软件。
>    - 云原生同样源于新的计算基底——一个提供**软件定义的计算、存储与网络抽象**、并且**高度分布、持续变化**的基底。

> [!info] 原文排版说明
> 第 24 页有 `Whether you're building a net, new application...`，此处 `net, new` 疑为排版的 **net-new**（全新）一词被断词/逗号切分所致，语料如此，按原文标注。

### Summary（p25）

> [!abstract] 第 1 章总结（原书 5 条 Summary 直译 + 注释）
> 1. **云原生应用能够保持稳定**，即便运行它们的基础设施在持续变化、甚至正在出现问题。
> 2. 现代应用的**关键需求**要求：支持**快速迭代与频繁发布**、**零停机**、以及接入设备**数量与种类的大幅增长**。
> 3. 云原生应用的模型有**三个关键实体**：**cloud-native app / cloud-native data / cloud-native interactions**。
> 4. **Cloud 是「在哪里运行」；cloud-native 是「怎么运行」。**
> 5. **云原生不是非黑即白**：你的组织里有些软件遵循大量云原生架构模式，有些会带着旧架构继续活着，还有一些是**混合体**（新旧结合）。

> [!question] 第 1 章自测（合上书能答出来才算过关）
> 1. 2015-09-20 那次事故里，核心中断多久？Netflix 用了多久恢复？它靠的日常演练叫什么名字？
> 2. 云厂商要为你的宕机负责吗？作者的论证分几步？
> 3. AWS 的 region 与 AZ 各解决什么问题？举个具体 region 名。
> 4. 「Cloud-native software is designed to...」那句 NOTE 原文怎么说？
> 5. 「Failure is the rule, not the exception」是相对于什么而言的？
> 6. 1.1 列了哪 5 个需求？各自对应的量化数据是什么（至少说出 3 个数）？
> 7. 为什么单体软件无法频繁发布？请完整复述 4 步因果链。
> 8. 集中式共享数据库在云原生语境下失效的两点原因？
> 9. `highly distributed` + `constantly changing` 的推导链（需求 ⟹ 属性 ⟹ 定义）复述一遍。
> 10. 传统 active/active 与今天 Netflix 做法的本质差别在哪（不是技术水平，是哲学）？
> 11. 三实体模型是哪三个？为什么「服务」不在其列？
> 12. 图 1-9 网银改手机号那 9 个步骤（B…I）请依次复述，并说出每步对应什么模式。
> 13. `Cloud is about where; cloud-native is about how` 的推论是什么？（能否在 on-prem 做云原生？）
> 14. 不适用场景三条，各自举出原书例子（电饭煲 / 银行 ATM / mainframe）。
> 15. Netflix 上云重构花了多久？这个数字说明什么？

---

## 第 2 章 Running cloud-native applications in production（p26）

> [!abstract] 第 2 章主线：为什么开发者必须懂运维
> 本章的论证极其锋利：**让你写的代码产生价值，必须先做到两件事——把它轻松频繁地部署上线，并且让它在生产里持续跑得好。**
> 大多数组织做不到这两件事，而且**不是开发或运维某方的错**：
> > [!note] 责任归属（作者原话）
> > `responsibility for today's fragile production environment doesn't lie with any particular group or individual; instead, the "blame" rests with a **system** that has emerged from a set of organizational and operational practices that are all but ubiquitous across the industry.`
> > ⟹ **团队怎么定义/分配职责、团队间怎么沟通、甚至软件怎么被架构**，三者共同造就了这个「正在拖垮行业」的系统。
>
> 解法：**设计一个新系统，不再把生产运维当独立实体，而是把软件开发实践与架构模式，连接到「部署与管理生产软件」这些活动上。**
> 本章先拆障碍（2.1），再给使能者（2.2）——后者几乎是前者的**逐一取反**。

**本章覆盖要点（原书 chapter covers）**
1. 为什么开发者应该关心 operations
2. 理解成功部署的障碍（obstacles）
3. 消除这些障碍
4. 实施 **持续交付**（CD）
5. 云原生架构模式对运维的影响

> [!warning] 开发者最容易有的错误心态
> `As a developer, you might think that this is someone else's problem.`（你写出好代码就完事，部署与运维是别人的事。）
> 作者的反驳：即便给你一份**写得很好、已完成**的软件，仍然有两件事很难——**把它部署上去**、**让它一直跑着**。而正是这些难处决定了你写的代码有没有价值。

### 2.1 The obstacles（p27）

> [!abstract] 2.1 定位
> 生产运维是一份辛苦且常常吃力不讨好的工作（深夜与周末发布、突发故障），开发与运维之间**互相指责并不罕见**。
> 但作者开宗明义：**既不是运维的错，也不是应用开发的错**。挑战来自一个「无意中立起一连串障碍」的系统。
> 图 2-1 给出四类几乎在所有组织都会出现的主题。

> [!info] 建议复习原书图表：第 28 页 - 图 2-1
> 一句话概括：一张因果 DAG——`Snowflakes → Risky deployments → Production instability → Limit their frequency`，外加 `Change is the exception` 指向 Risky deployments；
> 核心结论是**四个障碍不是并列清单，而是一个互相加强的恶性循环**，尤其是「因为部署有风险 ⟹ 少部署 ⟹ 每次改动更大 ⟹ 更有风险」这条回路。

**四类障碍的定义（p27-28）**

| 障碍 | 定义 | 后果 |
|---|---|---|
| **Snowflakes（雪花）** | SDLC 各阶段的**变异性**：既要部署的**软件制品**不一致，又要部署到的**环境**不一致 | 初次部署困难 + 上线后不稳定 |
| **Risky deployments（有风险的部署）** | 今天的部署环境高度复杂、大量紧耦合互相关联的组件 | 一处变更引发多处连锁反应（rippling effects）；**对后果的恐惧限制了发布频率** |
| **Change is the exception（变更是例外）** | 过去几十年我们写软件/运维都假设**运行环境是稳定的** | 这个假设**过去就可疑**，在复杂高度分布的 IT 系统下更是 **a complete fallacy（彻底的谬误）** ⟹ 基础设施的失稳**向上传递**到运行中的应用 |
| **Production instability（生产不稳定）** | 往一个已经不稳定的环境里部署 = 自找麻烦 | 进一步压缩部署频率 |

> [!note] 引用：**Fallacies of Distributed Computing**
> 作者在「基础设施稳定性假设」上直接引用维基百科的 **分布式计算谬误**（http://mng.bz/pgqw），把「环境是稳定的」列为彻底谬误的理论依据。

#### 2.1.1 Snowflakes（p29）

> [!note] 症状的量化（作者访谈得来）
> 作者与数十家大型企业的专业人士交流过，**从「软件可以发布了」到「用户真的用上」之间的延迟是 6 周、8 周、甚至 10 周**。首要原因就是 SDLC 的变异性，沿两条线发生：
> 1. **环境的差异**
> 2. **被部署制品的差异**

**例子 A：依赖版本不一致（Spring Framework）**

| 环境 | 行为 |
|---|---|
| 开发者 | 严格地持续升级所有 Spring Framework 版本，甚至在构建脚本里**自动安装** |
| 生产服务器 | 受控得多，**每季度**更新一次，且更新前要**彻底审计** |
| 结果 | 新软件落到生产上测试就不通过；解决方式往往要一路回到开发者，让其改用生产认可的依赖 |

**例子 B：制品本身在不同阶段不同（property file 被打包进去）**

```text
myapp.war — built for test environment
    └── WEB-INF/classes/application.properties
            db.url = http://staging.example.com/cleansedDB

myapp.war — built for production deployment
    └── WEB-INF/classes/application.properties
            db.url = http://prod.example.com/cutomerDB   ← 原书拼写（缺 s）
```

> [!warning] 关键论断
> 理论上这些 JAR/WAR 之间**只有 property 文件内容不同**，但**任何重新编译或重新打包，都会（而且经常）无意中引入其它差异**。
> ⟹ 一旦为不同 SDLC 阶段构建不同制品，**repeatability 就被破坏了**（详见 2.2.2）。

**例子 C：环境差异导致「测试通过但线上崩」——本书最好的一个运维故事（p29-30）**

| 环节 | 数值 |
|---|---|
| 生产日常并发 | 约 **50,000** 并发用户 |
| UAT 测试负载 | **100,000** 并发用户，全部通过 |
| 周六凌晨 2 点真实峰值 | 超过 **75,000** 用户，系统开始失败 |
| 根因 | 用户连 socket ⟹ socket 需要**打开的文件描述符** ⟹ 有一个配置限制了描述符数量 |
| UAT 环境 `/proc/sys/fs/file-max` | **200,000** |
| 生产环境 `/proc/sys/fs/file-max` | **65,535** |

> [!note] 故事的后续（比根因更值得记）
> 诊断出问题、把 `file-max` 调大之后，运维**当然打算把这条需求写进文档**——但一次紧急事件把这份好意打断了；**后来新配置的一台服务器，`file-max` 又回到了 65,535**，软件装上去以后，同一个问题迟早再次抬头。
> ⟹ 这正是「snowflake」的本质：**每个环境/每台机器都被特殊对待**，知识只存在于人脑与文档中，不在代码里。

> [!note] 第三个触发点：基础设施拓扑变化
> 如果环境配置写在 property file 里，那么一旦发生：服务器名变了、URL 或 IP 变了、**为了扩容加了服务器** ⟹ 你**必须重建可部署制品** ⟹ 又一次冒着「夹带差异」的风险。

> [!tip] 作者的清醒判断
> `elements of snowflake generation persist in all but the most advanced IT departments`
> （除了最先进的 IT 部门，雪花生成的元素到处都还在。）别以为这是「别人家的故事」。

#### 2.1.2 Risky deployments（p30）

> [!note] 为什么发布总在凌晨两点？
> 因为**部署通常充满危险（fraught with peril）**——要么升级本身需要停机，要么引发非预期停机。而**停机很贵**：`If your customers can't order their pizza online, they'll likely turn to a competitor, resulting in direct revenue loss.`

**组织为了降风险而做的事（及其代价）**

| 做法 | 代价 |
|---|---|
| 几个月前就开始每周例会，规划「提升到上层环境（promotion into upper environments）」 | 大量人力、漫长前置期 |
| 变更控制审批（change-control approvals）作为最后一道防线 | 流程负担 |
| **在「与生产完全一致的副本（exact replica of production）」上做试运行** | **最贵** |

> [!note] 「生产精确副本」测试环境的三重成本
> 1. **资本成本翻倍**：双份硬件 + 双份软件（license）；
> 2. **对齐成本高**：要保持测试环境与生产一致，还要处理诸如**测试数据里必须清洗掉 PII（个人身份信息）**的需求；
> 3. **排期不可解**：几十上百个团队都要在发布前用它测试，表面是排程问题，实际**组合数爆炸**，直接变成 **intractable（不可解）**问题。

**PoS / SO 两应用示例（图 2-2、图 2-3，p31-33）——必背的场景题**

设定：Test 与 Prod 初始都是 **PoS: v1 + SO: v3**（真副本）。

> [!info] 建议复习原书图表：第 31 页 - 图 2-2
> 一句话概括：一切顺利时**串行测试**是走得通的——先在 Test 部署 SO v4 通过 ⟹ 推到 Prod ⟹ 再在 Test 部署 PoS v2 通过 ⟹ 推到 Prod，两端始终保持一致；
> 核心结论是**「真副本+串行」在 happy path 下可行，但这是一个极脆弱的状态**。

> [!info] 建议复习原书图表：第 33 页 - 图 2-3
> 一句话概括：一旦 SO v4 在 Test 失败，立刻出现岔路——回滚 SO？还是让 PoS 先进来测（此时 Test **不再是**真副本）？还是留着 v4 让 PoS v2 之后再试 SO v5？；
> 核心结论是**哪怕只有两个应用、两个版本，分支情况就会迅速爆炸**——`In a real setting, this becomes intractable.`

> [!warning] 最容易漏背的一句（p32）
> `In the end, it's impossible to test exactly the scenarios that will present themselves in the production environment, and deployments remain risky business.`
> ⟹ **不可能穷尽复现生产环境将要出现的场景**，这就是「依靠测试环境保证安全」这条路的天花板。

**部署冻结期（真实行业惯例）**

| 行业 | 冻结窗口 |
|---|---|
| 健康保险公司 | **open-enrollment（开放参保）期** |
| 美国电商 | **感恩节到圣诞节之间那一个月** |
| 航空业 | 同一段感恩节—圣诞节窗口 |

> [!note] 「带病运行」的恶性循环（原文极精彩）
> 因为发布难，**现在跑在生产上的东西会继续跑很久**。我们**明明知道**有 bug 或漏洞，却只能 **limp along（跛行）**到下一次能编排出的发布。
> 例子：一个已知有内存泄漏、会间歇性崩溃的应用 ⟹ 我们**抢先按固定间隔重启它**来避免紧急事故；但**负载上升会让 OOM 比预期更早发生** ⟹ 一次意外崩溃 ⟹ 又一次突发事件。

> [!note] 第四个上涨箭头：批量变大
> `less-frequent releases lead to larger batch sizes` ⟹ 一次部署带进**大量变更**，同时也带进**同样多的与其它系统的关联** ⟹ **触及面越广的部署，越可能引发意外** ⟹ 直接冲击运维稳定性。

#### 2.1.3 Change is the exception（p34）

> [!abstract] 2.1.3 定位
> 作者与几十位 CIO 及其团队聊过：他们想做的是创造**差异化价值**，却**不断被突发事件拽走注意力**。她认为根因就是这些老牌 IT 组织的思维定式：**change is an exception**。

> [!note] Runbook 的致命缺陷（本书最有洞察力的一小段）
> 大多数组织已经意识到**首次部署时要让开发者参与**（刚上线时不确定性很高，需要真正懂实现的人）。但到某个时点，系统维护责任会被**完全移交**给运维团队，并交给他们一本 **runbook**。
> - Runbook 描述**可能的故障场景及其处置办法**——听起来很好；
> - 但细想会发现：它隐含假设**「故障场景是已知的」**。
> - 作者：**`But most aren't!`**（但绝大多数不是已知的！）
>
> ⟹ 更深一层：开发团队在系统「稳定运行满一段预定时长」后撤离，这个动作**微妙地暗示了一种哲学**——某个时点之后就不会再变了。当意外发生时，所有人都只能手忙脚乱。

#### 2.1.4 Production instability（p34）

> [!note] 恶性循环的闭环
> 1. 往已不稳定的环境里部署是不明智的；而**有风险的部署本身又是系统损坏的主要原因之一**。⟹ **一个相对稳定的环境是新部署的前提。**
> 2. 但 IT 的大部分时间都在救火 ⟹ **留给你部署的窗口极少**；
> 3. 把这极少的稳定窗口，再和前面说的**复杂测试周期**对齐 ⟹ 窗口进一步缩小；
> 4. ⟹ **It's a vicious cycle.**

> [!note] 2.1 小结句（原文，很有画面感）
> `Curating snowflakes（豢养雪花）, allowing deployments to be risky, and treating change as an exception come together to make the job of running that software in production hard.`
> ⟹ 下一步的反面教材来自那些**born-in-the-cloud（云时代原生）公司**运转良好的组织。

---

### 2.2 The enablers（p35）

> [!abstract] 2.2 定位：把每个负面都取反
> 新一类公司（2000 年之后成长起来的）找到了更好的办法。**Google 一直是重要的创新者**：估计有 **两百万台服务器**分布在全球数据中心——**用刚才那套技术它根本管不了**。
> 图 2-4 给出的目标（几乎是对 2.1 那套坏系统的镜像）：
> - **Easy and frequent releases into production**
> - **Operational stability and predictability**

**障碍 ⟹ 使能者的一一对应关系（务必成对记忆）**

| 障碍（2.1） | 使能者（2.2） | 说明 |
|---|---|---|
| Snowflakes | **Repeatability**（可重复性） | 用可重复替代不一致 |
| Risky deployments | **Safe deployments**（安全部署） | 安全部署驱动敏捷性与稳定性 |
| Change is the exception | **Change is the rule**（变更是常态） | 用「预期持续变化」的 practices 与设计，取代「依赖不变环境」的做法 ⟹ **从根本上减少救火时间** |
| （新增，居中） | **Continuous delivery**（持续交付） | ⟵ **primary driver**：最成功的新运维模式公司，是围绕 CD **重新设计了整个 SDLC** 的 |

> [!info] 建议复习原书图表：第 35 页 - 图 2-4
> 一句话概括：一张几乎与图 2-1 相反的图，`Continuous delivery` 居中，支撑 Repeatability / Change is the rule / Safe deployments，后者共同 Enable/Support「Easy and frequent releases」与「Stability and predictability」；
> 核心结论是**CD 是驱动者（driver），三个因素是它的产物与被_ENABLE_对象**——顺序不能记反。

#### 2.2.1 Continuous delivery（p36）

> [!note] 极端案例：Amazon
> 据说 Amazon 为 www.amazon.com **平均每（一）秒**向生产环境发布一次代码。
> 作者的幽默：`you probably don't need to release software **86,000 times per day**`（一天 86,400 秒）。
> 但**频繁发布驱动业务敏捷性与赋能（enablement）**，而这两者都是强组织的指标。

> [!warning] CD 的定义（最容易答错的一题）
> **CD ≠ 每次代码变更都部署进生产。**
> 正确定义：`an as-new-as-possible version of the software is deployable at any time`（**尽可能新的一个软件版本，在任意时刻都是「可部署」的**）。
> 开发团队不断往实现里加能力，但**每加一个就必须保证软件 ready to ship**——方式是跑一整套**（自动化！）**测试，并把代码打包为可发布形态。

> [!info] 建议复习原书图表：第 36 页 - 图 2-5 vs 图 2-6
> 图 2-5（CD）：每个循环是 `Add feature → Test → Ready to ship`，**测试之后没有独立的 packaging 步骤**——打包与部署机制**内建**在开发与测试过程里。
> 图 2-6（传统）：一大串 `Add feature` 之后，一个长 `Test` → `Package` → `Ready to ship`。
> 核心结论：**每个 dev/test 循环不以「发货」告终，而以「软件处于可发货状态」告终；发不发货变成了一个商业决策。**

**即便总时间与交付内容大致相同，CD 的三个决定性优势**

| # | 优势 | 论据 |
|---|---|---|
| 1 | **何时发布由业务而非 IT 决定** | 举例：得知竞品两周后要发布同类产品 ⟹ 业务说「现在就发！」⟹ CD 可以把**第三个迭代的 Ready-to-Ship 版本立刻发出去**，虽然功能没全，但**带着部分功能抢先上市**可能带来显著竞争优势；传统模式**业务只能认栽**（`the business is out of luck`）——**IT 成了阻碍者（blocker）而不是使能者（enabler）** |
| 2 | **更早拿到反馈** | 频繁把 Ready-to-Ship 版本给到客户 ⟹ 有机会收集反馈改进后续版本。必须**刻意**用早期迭代的反馈去修正错误假设、甚至**彻底转向**。作者：**我见过很多 Scrum 项目失败，就是因为它们严格恪守项目初期定下的计划，不让早期迭代的结果修改那些计划** |
| 3 | **抗估算偏差** | 我们不擅长估时（天生乐观、按 happy path 排、假设自己全天候刻代码、被市场压力逼着签激进排期）。**意料之外的实现难题总会来**，例如低估了网络延迟 ⟹ 本来计划简单的请求/响应，结果得实现复杂得多的异步通信协议；同时你还被拉去救已发布版本的 escalation |

> [!info] 建议复习原书图表：第 38 页 - 图 2-8
> 一句话概括：Plan（6 个 Add feature 后 Test/Package/Ready）vs Actual（开发拖长了），于是只有两个难以下咽的选项；
> 核心结论是**传统长周期一旦延期，你只能在「压缩测试（牺牲质量）」和「推迟发布日期」之间二选一**——打包阶段通常是压不掉的。

> [!info] 建议复习原书图表：第 39 页 - 图 2-9
> 一句话概括：改成多个短迭代后，计划里程碑在第 6 个迭代处，但实际超时时它给了你 Option 1（**如期发布、功能少一点**）、Option 2（小幅延迟）、Option 3（较长延迟）三种选择；
> 核心结论是**短迭代把「 deadlines 撞车」从两难换成了一套灵活且可接受的选择题**；而且当部署风险降低、频率提高后，这两个发布可以紧接着快速完成。

> [!note] NOTE（p39）
> **Short iterations release a great deal of tension from the system. Continuous delivery allows business drivers to determine how and when products are brought to market.**

> [!tip] 为什么要先讲、且大篇幅讲 CD？
> 作者自述：**CD 是一套新的、能跑通的软件开发与运维系统的核心**。如果你的组织还没拥抱它，**这里就该是你投入的第一批努力**。而且**你构建的软件的结构**（也就是这本书的主题）与这些实践**既有微妙又有直接的关联**。

#### 2.2.2 Repeatability（p40）

> [!note] 为什么可重复性是「.1 的核心」
> 因为 snowflakes 让每处环境、每件软件**在发生变化时都被特殊对待** ⟹
> `**Drift from a known configuration is a constant threat to stability** when you can't reliably re-create the configuration that was working before a crash.`
> （当你无法可靠地重建崩溃前的那套配置时，**配置漂移就是稳定性的持续威胁**。）

> [!note] 类比：装配线
> 类比生产线：每次给车装方向盘都**重复同一个流程**。**相同条件（在某个参数范围内）+ 相同流程 = 可预期的产出。**
> 收益：
> 1. 迭代循环中**去掉了变异** ⟹ 单次迭代内交付新能力的**时间被压缩** ⟹ 支持频繁发布；
> 2. 生产里无论是**响应故障**还是**扩容**，能**完全可预测地批量复制（stamp out）部署**，极大地释放系统压力。

> [!warning] 关键的自相矛盾：软件易变既是优势也是祸根
> 软件的好处是容易改、改得快；**但正是这份可塑性，过去一直在邀请我们制造 snowflake**。⟹ 要获得可重复性，**必须有纪律（you must be disciplined）**，具体在三个地方：
> 1. **Control the environments**（控制要部署进的环境）
> 2. **Control the deployable artifact**（控制被部署的软件，即可部署制品）
> 3. **Control the deployment processes**（控制部署过程）

##### CONTROL THE ENVIRONMENT（p40）

> [!note] 两个主要机制
> 1. **标准化机器镜像（standardized machine images）**：构建环境时必须始终从一个**已知的起点**出发。
> 2. **在该基础镜像之上做的变更必须被编码（coded）**：⟹ 这就是 **基础设施即代码 infrastructure as code**。
>    - 例子：从 base Ubuntu image 开始，软件需要 JDK ⟹ **把安装 JDK 写成脚本打进基础镜像**。
>    - 需要新环境时：**基础镜像 + 跑脚本** ⟹ 保证每次都得到相同环境。

> [!note] 建立之后仍需同等控制（两条实用技法）
> 若运维人员照常 `ssh` 进机器改配置，那你建立系统时付出的严格全是白费。可用技法：
> - **不允许 SSH 进入运行中的环境**；
> - 或：**一旦有人 ssh 进去，就自动把该机器摘出服务（take a machine offline as soon as someone has ssh'd in）** —— 这样既允许人进去查问题，又**不让任何潜在改动污染（color）运行环境**。
>
> ⟹ 要改动运行环境，**唯一途径**是更新标准机器镜像 + 更新施加运行环境的代码 —— **两者都在源码控制系统（或等价物）中受控**。

> [!tip] 给开发者的提醒
> 谁负责制作标准化镜像与 IaC 各有不同，但**作为应用开发者，你必须用上这样一套系统**。你在 SDLC 早期采用（或不采用）的实践，**对组织在生产中高效部署与管理该软件的能力有显著影响**。

##### CONTROL THE DEPLOYABLE ARTIFACT（p41）

> [!note] 先承认：环境差异是客观存在的
> | 环境 | 数据库连接串（原书示例） |
> |---|---|
> | Production | `http://prod.example.com/cutomerDB`（**原文如此，疑为 customerDB 的排版/笔误**） |
> | Staging | `http://staging.example.com/cleansedDB`（已清洗 PII 的副本） |
> | 本地开发 | `http://localhost/mockDB`（可能是 mock 库） |
>
> 另外**凭证在各环境必然不同**。

演进路径：

| 阶段 | 做法 | 是否够 |
|---|---|---|
| ❌ 错误 | 直接把这些字符串 hardcode 进代码 | 否 |
| ⚠️ 半对 | **参数化**，把值放进某种 property file | 迈出了好的第一步，**但问题仍在** |
| ✅ 正确 | property file **不带环境特定值**，而是**定义一组将来可被注入的参数**；在恰当的时机从恰当的来源**绑定（bind）值** | 是 |

> [!warning] 为什么「半对」不够（必须能说出三条后果）
> 因为 property file 往往**被编译进可部署制品**（Java 里 `application.properties` 进了 JAR/WAR）⟹ **test 环境部署的 JAR 与 production 的 JAR 不同**（图 2-10）：
> 1. 一旦为 SDLC 不同阶段构建不同制品，**repeatability 就可能被破坏**；
> 2. **你无法再用文件哈希（file hashes）比对**来验证「staging 上部署的制品」与「production 上部署的制品」是否完全一致；
> 3. 某个环境的某个 property 值变了 ⟹ 必须更新 property file ⟹ **产生新制品 ⟹ 重新部署**。

> [!note] 硬性要求（一句话背下来）
> **必须有且仅有一个可部署制品贯穿整个 SDLC**：你在开发阶段做回归测试时构建并运行的那个 JAR，就是要被部署进 test / staging / production 的**同一个** JAR。
> ⟹ 要做到这点，**恰当抽象环境变异性是你作为开发者的责任**（`It's up to you as the developer to create implementations that properly abstract the environmental variability`）。

##### CONTROL THE PROCESS（p43）

> [!info] 建议复习原书图表：第 42 页 - 图 2-11
> 一句话概括：Dev / Test / Prod 三行，每行都是「同一个 App」嵌在「同一个 Runtime Env 底座、不同配置」里（用不同深浅灰表示）；
> 核心结论是**只有 App 是唯一的、跨环境完全一致的可部署制品；运行环境底座一致，差异只体现在配置（如数据库绑定）上，而且同一个 SDLC 阶段内配置完全相同**。

> [!info] 建议复习原书图表：第 43 页 - 图 2-12
> 一句话概括：`Base image + Runtime environment configuration + App ⟶ Complete runtime container`，并在三处都标出了「受控」——控制制品、控制环境、控制部署；
> 核心结论是**这三者的组装必须全部自动化**（镜像进 artifact repository 并版本化、环境配置进源码控制与配置服务、组装走 pipeline 或平台能力）——`Note all of the process control in every part of these practices!`

> [!note] 核心论点
> `the only way to draw the pieces together in a manner that ensures consistency is to **automate**.`
> CI 工具在开发阶段（编译 + 跑部分测试）已经相当普及，但**用它来驱动整个 SDLC 还不普遍**：自动化必须**从代码 check-in 一路贯穿到部署，走进 test 和 production 环境**。

> [!note] 实例：Pivotal Cloud Foundry 的 stem cells（p44）
> - 用户通过 **API 从软件分发站点下载新的「stem cells」**（即应用要部署进去的基础镜像），参见 `https://network.pivotal.io/docs/api`；
> - 再用 **pipelines** 完成运行环境与应用制品的组装；
> - **另一条 pipeline 负责最终部署到生产**；
> - ⟹ **当生产部署也走 pipeline 时，服务器就不再被人手直接触碰** —— 这一点会让你的 **CSO（首席安全官）** 和其它管控人员很高兴。

> [!question] 承上启下
> 但如果一切自动化到连部署都自动化了，**如何保证这些部署是安全的？** ⟹ 需要**另一种新哲学**，即 2.2.3。

#### 2.2.3 Safe deployments（p44）

> [!abstract] 2.2.3 定位：从「先测后上线」到「在生产里安全地做实验」
> Grace Hopper 说过，最危险的短语是：**“We've always done it this way.”**（我们一直这么做的。）
> 云时代原生公司给出的新路：**`they experiment in production`** ⟹ 作者立刻补一个词：**`they **safely** experiment in production.`**

> [!note] 空中飞人（trapeze artists）类比
> 空中飞人松开一环、在空中翻转、抓住另一环——他们的成功依赖**正确的训练、正确的工具、大量的练习**。但他们不是傻子：他们知道有时也会失手，**所以他们在安全网（safety net）上方表演**。
> ⟹ **在生产里做实验，就是把正确的安全网铺好再做。**这张网由**运维实践 + 软件设计模式**共同织成。

> [!warning] 关键心态转变（最易考的一句）
> 加上 TDD 等扎实的软件工程实践，可以**最小化**失败概率——但**彻底消除失败并不是目标**。
> `Expecting failure (and failure will happen) greatly lessens the chances of it being catastrophic.`
> ⟹ 也许**一小撮用户**收到错误并需要刷新，但**整体上系统还是站着的**。

> [!note] TIP（p45，本章最核心的一条）
> **Here's the key: everything about the software design and the operational practices allows you to easily and quickly pull back the experiment and return to a known working state (or advance to the next one) when necessary.**
> （软件和运维实践的一切安排，都是为了在必要时**把实验轻松快速地撤回**，回到一个已知可用的状态。）
>
> 对比：
> | | 旧思路 | 新思路 |
> |---|---|---|
> | 前提信念 | 上线前广泛测试，相信已经把所有问题都磨平了 | **为失败做规划** |
> | 后果 | 幻觉破灭时手忙脚乱 | **有意地创造一条撤退路径（retreat path），让失败变成 non-event** |
> | 评价 | 脆弱 | `This is empowering!` |
>
> 收益：干掉复杂耗时的测试过程，**基本集成测试之后直接进生产** ⟹ 大量时间从周期里被砍掉 ⟹ 发布更频繁；发布过程**几乎没有什么仪式感（little ceremony）**；有安全网时不仅能避免灾难，还能**在几秒钟（in a matter of seconds）内回到完全可用的系统**。

**织网的三类紧密相连的模式（p45）+ 第四条（p47）**

| # | 模式 | 要点 |
|---|---|---|
| 1 | **Parallel deployments and versioned services**（并行部署 + 版本化服务） | 见下 |
| 2 | **Generation of necessary telemetry**（生成必要的遥测） | 见下 |
| 3 | **Flexible routing**（灵活路由） | 见下 |
| 4 | **Smaller units of deployment**（更小的部署单元） | ⟹ 商品化组件化 / **microservices 直接关联到可运维性** |

**① 并行部署（p45-46）**

> [!note] 历史做法 vs 现在
> - 过去：部署版本 **n** 几乎总是**替换**版本 **n-1**；而且部署的是**包含一大堆能力的大块软件** ⟹ 出意外时结果可能是灾难性的（**整个关键业务应用显著停机**）。
> - 现在：**并行部署**——不是用新版本完全替换旧版本，而是**保留已知可用的版本继续运行，同时让新版本与之并行跑起来**。
>
> 步骤：1) 先只把**少量流量**导向新实现；2) 观察；3) 判断；4) 好 ⟹ 继续加量；不好 ⟹ **把全部流量切回旧版本**（这就是撤退路径）。
>
> 分流依据可以很多样：**请求来自哪里**（地理维度 / referrer 页面）、**用户是谁**。

**② 遥测数据（p46-47）**

判断实验是否有正向结果的几类问题：
- 实现是否在**不崩溃**地跑着？
- 是否引入了**新的延迟**？
- **点击率（click-through rates）**是升还是降？

> [!note] 遥测的三个层次（按「钻进实现的深度」分类）
> 1. **完全独立于实现细节**的指标：例如**请求与响应之间的延迟**；
> 2. **窥探运行进程内部**的指标：例如**线程数、被消耗的内存**；
> 3. **领域特定指标**：例如**在线交易的客单价（average total purchase amount）**——也可以直接用来驱动部署决策。
>
> ⟹ 有些数据可以由运行环境自动提供（不必写码），但**数据指标的可用性是一等公民（first-class concern）**；作者要你**主动去思考「生产出支持在生产中做实验的数据」**。

**③ 路由（p47）**

> [!note] 要点
> - **路由算法就是软件**。简单形态（发给新版本 X% 的流量）可以通过**配置基础设施组件**实现；复杂形态需要**写代码**：例如想测试**地理局部化优化**，只把同一地理区域的请求发给新版本；或者**只对 premium 客户**开放新功能。
> - **无论路由逻辑的责任落在开发者还是靠配置执行环境完成，routing 对开发者而言都是一等公民（first-class concern）。**
> - 图 2-13 的闭环：`Inspect metrics and logs → Use insight to reprogram routing logic`。

> [!info] 建议复习原书图表：第 46 页 - 图 2-13
> 一句话概括：Routing（可能是 API gateway）把流量按比例分给 App(v1) 集群与 App(v2) 实验实例，两侧都产生 Telemetry，运维/开发据此 reprogram routing；
> 核心结论是**并行部署能否安全，取决于「版本化 + 遥测 + 可编程路由」这三件事能否闭环**——缺任何一个，你都无法判断、也无法撤退。

**④ 更小的部署单元（p47）**

> [!note] 反例与正例
> 反例：一次发布包含你的整个电商系统——**商品目录、搜索引擎、图片服务、推荐引擎、购物车、支付处理模块**打包在一起。
> 正例：一次发布只动其中一个小部件。
> ⟹ 很容易想象：**图片服务发新版本**对业务的风险，远小于涉及**支付处理**的发布。
> ⟹ `**Proper componentization of your applications**—or as many would call it today, a **microservices-based architecture**—is **directly linked** to the operability of digital solutions.`

> [!tip] 责任边界声明（p47，很重要）
> 平台（第 3 章）会提供部分安全部署的支持，但**这四个因素——versioning、metrics、routing、componentization——全是你作为开发者在设计和构建云原生应用时必须考虑的**。
> 此外还有更多（例如设计 **bulkheads（隔舱）** 防止失败级联扩散），但这四个是安全部署的关键使能者。

#### 2.2.4 Change is the rule（p48）

> [!abstract] 2.2.4 定位：从「完成运动会」到「永不完成」
> 几十年证据表明：**依赖于「环境只在我们有意发起时才变化」这一信念的运维模型，是行不通的。** 应对意外变化占据了 IT 的大部分时间，连依赖估算与预测的传统 SDLC 也已被证明问题重重。

> [!warning] 反直觉：**多花时间救火并不能解决救火**
> `allocating half of a development team's time to responding to incidents does nothing to address the underlying cause of the firefighting.`
> 你响应一次故障、把一切修好、然后 **`"Done."`**——直到下一次事故。
> **这才是问题的根源**：你以为一次部署、一次事故响应、一次防火墙变更之后，工作就「完成了」。而**「完成」这个概念本身，就把变更当成了「让你从完成变回未完成」的东西。**

> [!note] TIP（p48）
> **You need to let go of the notion of ever being done.**
> （你需要放下「总有一天会完成」这个念头。）

**⟹ 给出替代框架：最终一致性（eventual consistency）式的可编程系统**

| 概念 | 定义 |
|---|---|
| 传统 | 用一串指令把系统带到一个 **“done” state** |
| Eventually consistent system | **永不以「完成」为期**，而是**持续地趋向平衡（equilibrium）** |
| **Desired state（期望状态）** | 你希望系统长什么样 |
| **Actual state（实际状态）** | 对当前系统中正在运行内容的模型，**一等公民**，用本章已提到的那些 metrics 构建与维护 |

> [!info] 建议复习原书图表：第 48 页 - 图 2-14
> 一句话概括：期望状态拓扑——**1 台关系数据库服务器 + 3 台跑 RESTful 服务的 app server + 2 台 Web server**，共 **6 台**，网络与防火墙规则配置妥当；
> 核心结论是**期望状态是「声明式的目标拓扑」，而不是一串要执行的命令。**

> [!info] 建议复习原书图表：第 49 页 - 图 2-15
> 一句话概括：左 Desired state、右 Actual state 并列，app server 少了一台，两图不匹配；
> 核心结论是**系统不断比较 actual 与 desired，一旦背离就发起动作把二者拉回对齐**——补起一台 app server、接入网络、安装并启动应用（还记得前面反复强调的 repeatable deployments 吗，这里就用上了）。

**应用服务器为什么会少一台？**（原书列举三种原因，记下来）
1. **硬件失效**（hardware failure）
2. **应用自身抛出的 out-of-memory exception**
3. **网络分区**（network partition）把 app server 与系统其它部分切断

> [!tip] 术语恐惧的处理
> 作者的一位专家同事**刻意避免使用 eventual consistency 这个词**，因为他担心会引发客户的恐惧。但基于该模型的系统越来越常见，工具与教学材料也越来越多。
> 作者的态度：
> `it's absolutely, totally, completely essential to running applications on the cloud... **You shouldn't fear eventual consistency. You should embrace it.**`

> [!note] 第 50 页收束：本章与全书目标的接缝
> - 作者澄清：这里说的系统**未必完全自动化**，但**必须有一个实现了该范式核心部分的平台**（第 3 章）。
> - **本书的宗旨**：教你设计与构建软件，使得**自愈系统（self-healing system）**能适应施加于其上的持续变化。
> - 收益：自愈系统的 uptime 高于每次出事都需要人工介入的系统；**把一次部署看作「一个新的期望状态的表达」**，会**极大地简化部署并降低风险**；采用「变更是常态」的心态，会从根上改变管理生产软件的性质。

### Summary（p50）

> [!abstract] 第 2 章总结（原书 10 条）
> 1. 要让你写的代码产生价值，你必须能做到两件事：**轻松且频繁地部署它**、**让它在生产中持续跑得好**。
> 2. 这两件事没做好，**不该归咎于开发者或运维人员**；相反，「锅」在一个**失灵的系统**上。
> 3. 这个系统为什么会失灵？因为它**容许 bespoke（定制化的）解决方案**（难维护）、**让部署行为本质上冒风险**、以及**把软件与环境的变更当作例外**。
> 4. **当部署有风险时，就会做得更少；而这只会让它更有风险。**
> 5. 你可以**把这些负面逐一取反**——聚焦**可重复性**、让**部署安全**、**拥抱变更**——从而创造一套**支持**而非阻碍你所期望实践的系统。
> 6. **可重复性是优化后 IT 运维的核心**；自动化**不只应用于软件构建**，还要应用到**运行环境的创建**与**应用的部署**。
> 7. 软件设计模式与运维实践，都要**预期云端环境中那份持续的变化**。
> 8. 新系统依赖一个**高度迭代的 SDLC**，它支持持续交付实践。
> 9. **持续交付**是响应灵敏的企业在当今市场竞争中所需要的东西。
> 10. **更细的粒度是整个系统的关键**：**更短的开发周期**与**更小的应用组件（微服务）**，带来敏捷性与弹性的显著收益。
> 11. **在「变更是常态」的系统里，最终一致性至高无上（reigns supreme）。**

> [!question] 第 2 章自测
> 1. 四大障碍是什么？能否画出它们的因果图（图 2-1）？
> 2. 「锅」在谁身上？作者用的是哪个关键词（system / practices / 哪三种 contribution）？
> 3. 源文件描述符那个故事：UAT 与 prod 的 file-max 各是多少？为什么调过之后还会复发？
> 4. PoS/SO 示例中，为什么 test 失败之后测试环境的排期会变成 intractable？请说出至少两条岔路。
> 5. 哪些行业有发布冻结期？分别是什么窗口？
> 6. 「内存泄漏定时重启」这个例子说明什么恶性循环？
> 7. CD 的正确定义？（用原文：an as-new-as-possible version ...）
> 8. 图 2-5 与图 2-6 的本质区别？（特别是 packaging 这一栏）
> 9. CD 相较于传统三个优势分别是什么？（业务驱动发布 / 反馈 / 抗估算偏差）
> 10. repeatability 的三个 control 是什么？各自的关键技法（含 ssh 那两条、file hash 那条）？
> 11. 为什么单个可部署制品贯穿 SDLC 是硬要求？开发者要做什么才能让这件事成立？
> 12. 安全部署的四要素（versioning / metrics / routing / componentization）及其各自要点？
> 13. TIP：一切安排的核心是为了能在必要时 ______ ？（pull back the experiment）
> 14. desired state / actual state 的定义？图 2-14 那 6 台机器怎么构成？
> 15. 为什么作者说 eventual consistency 不但不必怕、还要 embrace？

---

## 第 3 章 The platform for cloud-native software（p51）

> [!abstract] 第 3 章主线：很多模式不必你自己实现
> 作者先讲了一个客户故事：客户把一个既有应用迁到 **Cloud Foundry** 上。该应用只遵循了本书少量云原生模式（**无状态 + 绑定到持有状态的 backing services**），但迁移后立即受益：**比以往任何时候都更稳定。**
> 一开始他们以为是重构时顺手提升了质量。但查看应用日志后发现了 surprising 的事实：**应用崩溃的频率和以前一模一样，只是他们没注意到而已。**
> - 云原生平台在**监控应用健康**；一旦失败，**平台自动拉起一个替代实例**；
> - 底层问题依然存在，但**运维人员、更重要的是用户的体验好得多**。
>
> > [!note] NOTE（p52，本章的结论）
> > The moral of the story: 虽然云原生软件规定了大量新的模式与实践，**但开发者和运维者都不必负责提供所有这些功能**。云原生平台（那些为支持云原生软件而设计的平台）提供了**丰富的能力**来支撑这些现代数字解决方案的开发与运行。
>
> 作者的澄清：**不是说平台可以纵容应用质量下降**。如果 bug 导致崩溃，就该被发现并修掉；但**这种崩溃没有必要非得半夜把运维吵醒，也没有必要让用户在修好之前一直忍受糟糕体验**。
> ⟹ 本章目标：**讲清云原生平台的关键要素（capabilities），让你知道哪些能力可以向平台索取**。收益有两个：①把注意力放在业务而非 plumbing 上；②让你的实现针对云原生部署做优化。

**本章覆盖要点（chapter covers）**
1. 云平台演进简史
2. 云原生平台的基础元素
3. 容器的基础
4. 平台贯穿整个 SDLC 的使用
5. 安全、合规与变更控制

### 3.1 The cloud(-native) platform evolution（p52）

> [!abstract] 3.1 定位
> 用平台支撑软件的开发与运行**并不新鲜**。
> | 平台 | 事实 |
> |---|---|
> | **J2EE**（Java 2 Platform, Enterprise Edition） | **近 20 年前**首次发布，此后已有 **7 个大版本** |
> | JBoss / WebSphere / WebLogic | 这一开源技术的商业发行版，分别为 **RedHat / IBM / Oracle** 带来数十亿美元收入 |
> | TIBCO、Microsoft 的专有平台 | 同样成功，同样给用户带来收益 |
>
> ⟹ 但正如**新的架构**被需要来满足现代需求，**新的平台**也被需要来支撑这些新实现与围绕它们的运维实践。

#### 3.1.1 It started with the cloud（p53）

> [!note] 起点：AWS（2006）
> 可以说云平台真正始于 AWS。它**在 2006 年陆续公开发布**的首批产品包括：
> - **Compute**：Elastic Compute Cloud（**EC2**）
> - **Storage**：Simple Storage Service（**S3**）
> - **Messaging**：Simple Queue Service（**SQS**）
>
> 变革性在于：开发与运维人员**不再需要采购和管理自己的硬件**，而是通过**自助服务供应接口（self-service provisioning interfaces）**，用极小的时间成本拿到所需资源。
> ⟹ 最初这只是**把既有的 client-server 模型搬进可通过互联网访问的数据中心**：软件架构没有剧变，开发与运维实践也没有。**在那个早期阶段，云更多是关于 *where* computing was happening。**（呼应第 1 章。）

> [!warning] 关键的因果链（理解云原生产生的机制，务必背）
> 1. AWS 在数据中心用的是 **commodity hardware（商用廉价硬件）**，而不是「企业级」服务器/网络设备/存储；
> 2. 用更便宜的硬件是让云服务价格可接受的关键，**代价是更高的故障率**；
> 3. AWS 在自己的软件与产品里**补偿**了这种硬件弹性的下降，并向用户呈现抽象，例如 **availability zones（AZs）** ⟹ 让跑在 AWS 上的软件**在基础设施不稳定时仍能保持稳定**；
> 4. **⟹ 真正的关键**：通过把这些新原语（AZs、regions）**暴露给服务的使用者**，「**恰当使用这些原语**」就变成了使用者**新的责任**；
> 5. ⟹ `exposing these new abstractions in the **API** of the platform began influencing a **new architecture for software**`（把这些新抽象放进平台 API，**开始催生一种新的软件架构**）——人们开始写「为这样的平台而设计」的软件。

> [!note] 竞争者进场（晚了两年）
> AWS 实际上创造了一个新市场，**Google 和 Microsoft 花了两年才做出响应**，且各自带来了独特的东西：
>
> | 厂商 | 首发产品 | API 的一等公民 | 是否暴露基础设施资产 |
> |---|---|---|---|
> | **AWS** | EC2 / S3 / SQS | 计算、存储、网络原语；**AZ 通常映射到一组服务器**，让用户可控制服务器池的 **affinity / anti-affinity** | 是 |
> | **Google** | **Google App Engine（GAE）**，专为运行 Web 应用而设计 | 与 AWS 显著不同 | **不提供对运行这些 Web app 的裸计算资源的任何访问**（至今如此） |
> | **Microsoft** | 含 **medium trust code** 能力的云平台 | 类似 GAE | 几乎不直接访问计算/存储/网络；由**平台自己承担创建用户代码运行环境的责任** ⟹ **平台可以限制用户代码能做什么**，从而提供**一定的安全与弹性保证** |
>
> ⟹ 作者的评价：`Looking back now, I see these offerings from Google and Microsoft as two of the earliest forays from **cloud into cloud-native**.`
>
> **后续收敛**：Google 和 Microsoft 后来都提供了暴露基础设施抽象的服务，反过来 AWS 也开始提供带更高层抽象的云服务（图 3-1）。

> [!info] 建议复习原书图表：第 54 页 - 图 3-1
> 一句话概括：三家 IaaS 的对照表——Compute（EC2 / Google Compute Engine / Azure virtual machines）、Storage（S3 / Google Cloud Storage / Azure Blob Storage）、Network（VPC / VPC / VPN）；
> 核心结论是**三大云的「计算/存储/网络」原语高度同构，"where" 层面的竞争最终收敛**——真正拉开差距的是更高一层抽象（应用 vs. 基础设施）。
> 注：原书表中 Azure 的 Network 一栏写作 `Virtual private network (VPN)`，而 AWS/GCP 为 VPC，疑为原书简化/笔误，笔记按原文标注。

#### 3.1.2 Cloud-native dial tone（p54）

> [!abstract] 3.1.2 的核心概念：**dial tone（拨号音）**
> 过去为了提供正确的服务水平，开发和运维不仅要正确配置**应用的部署**，还要配置**应用运行其上的基础设施**——因为他们手上唯一的原语就是那老三样：计算、存储、网络。
> 这个现象正在改变。作者用**「取应用日志」**这一个具体场景来把差别讲透。

| | 基础设施中心（infrastructure-centric） | 应用中心（app-centric） |
|---|---|---|
| 操作者交互的实体 | **CMDB、hosts、文件系统目录** | **应用** |
| 步骤 | 见图 3-2，共 3 步 | 见图 3-3，**1 步：「把我的应用的日志给我」** |
| 平台替你做了什么 | 无 | **原生维护应用拓扑**（以前放在 CMDB 里）、**聚合并汇总所有应用实例的日志**、按你感兴趣的实体提供数据 |

**基础设施中心的三步（图 3-2，p55）**
1. 确定**哪些主机**在跑你的应用实例 ⟹ 通常存放在 **CMDB（配置管理数据库）** 里；
2. 确定其中**哪一台**在跑你想诊断的那个实例 ⟹ 有时只能**一台一台 host 去查**；
3. 找到正确的 host 之后，还要**导航到特定目录**才能找到你要的日志。

> [!info] 建议复习原书图表：第 55 页 - 图 3-2 vs 第 56 页 - 图 3-3
> 图 3-2：三台 Host，每台都画了两个 Container（app1/app2）和一堆 `app.log / app.log.1 / app.log.2`；图 3-3：同样的图，但上方一个 **Cloud-native platform** 直接给出 **Aggregated logs**。
> 核心结论是**差别不在「能不能拿到日志」，而在「操作者思考的实体是什么」**——同样是日志，一个是 traverse 机器的心智负担，一个是「对应用说话」。

> [!note] DEFINITION（p56，本章两个定义都要逐字背）
> - **Infrastructure-as-a-service (IaaS) platforms present *infrastructure dial tone***：一个提供对 **hosts、storage、networks（基础设施原语）** 访问的接口。
> - **The cloud-native platform presents *application dial tone***：一个让**应用成为开发者/运维者所交互的一等实体**的接口。

**三层堆栈与两侧的注释（图 3-4，p56-57）**

```
Your software                         ← 你的软件
─────────────────────────────────────
Cloud-native platform                 ← Emits application "dial tone"
─────────────────────────────────────
Virtualized infrastructure (IaaS)     ← Emits infrastructure "dial tone"
```

| 层 | 该层发出的「拨号音」及其对应的操作 |
|---|---|
| **云原生平台** | • Configure, monitor, secure, operate **apps**<br>• Structure, access, cache **data**（注意：**不是 databases**）<br>• Connect and coordinate **sets of apps and data** |
| **IaaS** | • Provision and configure **virtual machines and storage devices**<br>• Define **availability zones** to map to failure domains（**server racks**）<br>• Configure **firewall rules** on machine boundaries<br>• Examine **machine logs** |

> [!note] 三个「instead of」——替换关系
> 1. Instead of 通过 IaaS 接口把 app 部署到一台或多台 host 上 ⟹ 在云原生平台上，运维**部署一个应用**，**平台负责**把请求的实例分布到可用资源上；
> 2. Instead of 配置防火墙规则来保护「跑某应用的那些主机」的边界 ⟹ 运维**对一个应用施加一条策略**，**平台负责保护应用容器**；
> 3. Instead of 访问 host 去拿应用日志 ⟹ 运维**访问应用的日志**。

> [!tip] 现实中的云原生平台（p57）
> | 平台 | 备注 |
> |---|---|
> | Google App Engine / AWS Elastic Beanstalk / Azure App Service | 三大云厂商的产品，**采用面都不算广** |
> | **Cloud Foundry** | **开源**云原生平台，在大型企业中渗透率惊人；商业发行版来自 **Pivotal、IBM、SAP** 等 |
>
> ⟹ 虽然细节各异，但**它们有共同的哲学基础，都提供 application dial tone**。
> 📌 **利益披露（脚注 1）**：本书出版时，作者在 **Pivotal** 工作，做 Cloud Foundry、Kubernetes 及其它新兴平台。

---

### 3.2 Core tenets of the cloud-native platform（p57）

> [!abstract] 3.2 定位
> 在深入能力与收益之前，先理解**哲学基础与基石性的模式**（其它一切都建构其上）。
> 作者预告：这个基础**归根结底就是为「运行在持续变化环境中的高度分布的应用」提供支持** ⟹ 正好对应第 1 章那三条特征中的两条。
> 先讲支撑这类平台的关键技术——**容器**。

#### 3.2.1 First, let's talk about containers（p58）

> [!note] 容器与云原生：**鸡生蛋 problem**
> 容器的流行**毫无疑问是被支持云原生应用的需求所驱动**的；反过来，**容器的可获得性又同样推动了云原生软件的进步**。
> 提到 container 就想到 Docker —— 作者说：**"that's cool—close enough"**（够用），但她要讲的是**抽象层面的容器要素**，好让你把这些能力连接到云原生软件的各个元素上。

**容器的定义与关键性质（p58）**

| 性质 | 说明 |
|---|---|
| 什么是容器 | 一个**计算上下文**，使用它所运行的 host 提供的功能（例如基础操作系统） |
| 密度 | 通常**一台 host 上跑多个容器**，host 可以是物理机也可以是虚拟机 |
| 隔离 | 多个容器**互相隔离** |
| 与 VM 的关系 | 最高层看有点像 VM（共享资源上的隔离 computing environment），但**容器更轻量**：**创建时间少几个数量级（orders of magnitude less time）**，且**消耗更少资源** |
| 共享什么 | 同一 host 上的多个容器**共享 host 的操作系统内核** —— **仅此而已** |
| 不共享什么 | 应用所需的**其余运行时环境**都在容器内 |

> [!info] 建议复习原书图表：第 58 页 - 图 3-5
> 一句话概括：Host 只提供 OS kernel；每个 Container 内部自下而上是 **Root OS filesystem → Runtime environment → Application**。
> 核心结论是**容器 > VM 的关键在于"层"的复用边界：只有内核来自宿主，OS 根文件系统、运行时（JRE / .NET Framework）、应用都在容器内**——这直接决定了 3.4.3 / 3.4.4 的「谁控制哪一层」和「滚动升级换什么」。

> [!note] 云原生平台围绕容器还提供的一大堆功能（至少背下这 5 条）
> 1. **Monitoring the health of the application**（监控应用健康）
> 2. **Appropriate distribution of app instances across the infrastructure**（跨基础设施合理分布应用实例）
> 3. **Assignment of IP addresses to the containers**（给容器分配 IP）
> 4. **Dynamic routing to app instances**（到应用实例的动态路由）
> 5. **Injection of configuration**（配置注入）
> 6. **And much more**

> [!tip] 记住容器这三句话
> 1. 你的基础设施会有**多个 hosts**；
> 2. 一个 host 上跑**多个容器**；
> 3. 你的 app 使用的是**装进容器里的 OS 与运行时环境**提供的功能。

#### 3.2.2 Support for "constantly changing"（p59）

> [!abstract] 3.2.2 定位
> 呼应第 1 章开篇的 Amazon 宕机故事：**即便平台出问题，应用也能保持稳定**。开发者通过软件设计扮演了关键角色，**但不必由他们直接实现每一个稳定性特性——云原生平台提供了其中很大一部分。**

**案例：AZ 的两种用法（p59-60）**

| | 用户自己在 IaaS 上用 AZ | 云原生平台用 AZ |
|---|---|---|
| 要做的事 | 记录你用了哪些 AZ；**向每个 AZ 里启动机器实例**；**配置跨 AZ 的网络**；决定如何把 app 实例（容器）分布到各 AZ 里的 VM 上 | **app 团队只需请求 N 个实例**（图中示例为 **4 个**） |
| 做维护时（如 OS 升级） | 你必须决定是一次一个 AZ，还是另一种模式 | 平台自动编排 |
| AWS 退役你所在的 host 时 | 你必须**通盘考虑整个拓扑**，决定把工作负载迁到哪个 AZ | 平台自动编排 |
| 结论 | `It's definitely complicated.` | 平台**均匀分布**到所有可用 zone；**AZ 挂了应用照常工作** |

> [!warning] 抽象层次的关键论断
> **AZ 是 AWS 暴露给 EC2 用户的抽象，但它无需暴露给云原生平台的用户。** 平台可以被配置为使用多个 AZ，把所有跨 AZ 的应用实例编排与管理**都由平台承担**。

> [!info] 建议复习原书图表：第 60 页 - 图 3-7
> 一句话概括：左侧 Zone 1 + Zone 2 各 3 台 host 均匀分布着应用实例；右侧 Zone 2 整块变灰（丢失），实例仍在运行且可用；
> 核心结论是**"平均值分布 + 自动编排"是用平台换来的东西，人类不必再承担这份负担**。

**核心机制：最终一致式的控制回路（图 3-8，p61，必背 6 步）**

| 步 | 角色 | 动作 |
|---|---|---|
| 1 | **User** | 通过与平台 **API** 交互**表达期望状态**（例：要求某个 app 跑 4 个实例） |
| 2 | **Platform API** | 持续把期望状态的变更**广播**进一个**容错的分布式数据存储 / 消息结构（state store）** |
| 3 | **每台跑工作负载的 Host** | 负责把「自己上面正在跑什么」的状态**广播**进同一个 state store |
| 4 | **Comparator**（比较器） | 从 state store 摄入信息，**同时维护「期望状态」与「实际状态」两个模型**，并进行比较 |
| 5 | Comparator | 若二者不匹配，**通知**系统里的另一个组件差异是什么 |
| 6 | **Scheduler**（调度器） | 决定**在哪里创建新工作负载**、或**哪些工作负载该被关闭**，并与 hosts 通信使其发生 |

> [!note] 为什么这件事难？（分布式系统的真实复杂度）
> `distributed systems are hard`——平台实现的算法必须处理：
> 1. **来自 API 或 hosts 的丢失消息**；
> 2. **网络分区**（可能很短暂，但依然会打断流程）；
> 3. **状态 flapping**（有时正是由这种 flaky network 引起的变化抖动）。
>
> ⟹ 像 state store 这样的组件，必须有**在输入相互冲突时维持状态**的办法 ⟹ 当前最广泛使用的两个协议：**Paxos** 与 **Raft**。

> [!note] 平台自己也是分布式系统（p62）
> - **平台也必须是自愈的**：如果 comparator 挂了（无论故障还是计划内的升级），平台必须自愈。
> - **「给运行在平台上的应用用的那些模式，同样用于管理平台自身」**——例如期望状态里可以包含「**100 台跑应用工作负载的主机**」和「**一个五节点的分布式 state store**」，一旦拓扑偏离就纠偏。
> - **[[Kubernetes]] 与 Cloud Foundry** 都实现了这个基本模式（实现细节略有不同，方法一致）。
> - ⟹ 这些能力**远远超出了「把以前手工步骤自动化」的范畴**，它们才是「支持持续变化」的真正内含。

#### 3.2.3 Support for "highly distributed"（p62）

> [!abstract] 3.2.3 定位：自治带来了新的复杂性
> 两种自治都很好：**team autonomy**（团队无需高仪式感与大量协调就能演进并部署自己的 app）与 **app autonomy**（单个微服务跑在自己的环境里，既支持独立开发，也降低级联失败风险）。
> `but (yes, there's a "but")`：由此得到的是一个**由分布式组件构成的系统**，其中的组件在以前的架构里可能是**单例**或者**进程内的** ⟹ **在原本没有复杂度的地方产生了新复杂度**。

> [!note] 四个典型的新问题（p62-63）
> 1. 一个组件要与另一个通信时，**必须知道去哪里找到对方** ⟹ **服务发现**；
> 2. app 被水平扩展到**几百个实例**时，需要一种**给所有实例做配置变更**的办法，**且不能要求一次大规模的共同重启** ⟹ 配置服务；
> 3. 一个执行流**穿过十几个微服务**才完成用户请求，性能不好时，需要**在这个复杂应用网络里定位问题在哪** ⟹ **分布式追踪**；
> 4. 需要**不让重试（retries）把你的系统整体 DDoS 掉** ⟹ **熔断**。
>
> 📌 重试的定义（原书给出的精确定义）：`a foundational pattern in cloud-native software architectures in which a client service repeats requests to a providing service when responses aren't forthcoming`。
> 📌 脚注：**DDoS 不总是故意的或恶意的**——自己人也能把系统打挂。

> [!warning] 责任边界（再次强调）
> `the developer isn't responsible for implementing all the patterns required of cloud-native software; instead, **the platform can give the assist**`
> ⟹ 下面用**食谱分享网站**这个例子讲平台能提供什么：recommendations service 调用 favorites service（拿到用户标星过的食谱列表）来计算推荐。多个 app，每个多实例 ⟹ 一个分布式系统。

##### SERVICE DISCOVERY（p63）

| 方案 | 图 | 机制 | 备注 |
|---|---|---|---|
| **DNS + router**（集中式） | 图 3-9 | recommendations 通过配置的 URL 调用 favorites ⟹ ① DNS 解析出 IP ⟹ ② 向该 IP 发出请求 ⟹ 该 IP 指向一个 **router** ③ ⟹ ④ router 把请求转给 favorites 的某个实例 | **routing function 逻辑上集中** |
| **客户端负载均衡**（分布式） | 图 3-10 | recommendations **直接按 IP 访问** favorites 实例，因为在调用方里**嵌入了 client-side load balancer** | **routing function 被分布式化到调用方** |

> [!note] 平台在这个 pattern 里的职责
> 无论 routing function 是集中还是高度分布，**保持「事实上的路由表」最新都是一个重要过程**。平台通过：
> - **从新启动或新恢复的微服务实例收集 IP 地址信息**；
> - **把这些数据分发给路由组件**（无论它们在哪里）；
> 来**完全自动化**这个过程。
>
> 📌 图 3-9 注释里把「保持 router 的 IP tables 与 app 实例 IP 的变化同步」明确归为**云原生平台的功能**。

##### SERVICE CONFIGURATION（p64）

> [!note] 问题的由来
> 数据科学家做了新分析，想调推荐算法的参数。recommendation service 有**几百个实例**，每个都必须拿到新值。
> 过去它是**单进程**时：你可以走到那台实例上，放一个新的配置文件，**重启应用**。
> 现在：`**no (human) individual knows where all the instances are running at any given time. But the cloud-native platform does.**`（没有哪个人知道所有实例此刻都在哪跑——但平台知道。）

**图 3-11 的四步（p64）**
1. 运维**把新配置值提供给配置服务**（很可能是通过一次**提交到源码控制系统**）；
2. 服务实例**知道如何访问配置服务**（**启动时**要取，**配置值变更时**要取，**某些生命周期事件发生时**也要取）；
3. 当配置值变更时，诀窍是**让每个服务实例自我刷新**；平台知道所有服务实例（**实际状态存在于 state store**）；
4. **平台通知每个服务实例有新值可用**，实例吸收这些新值。

> [!note] 平台还能提供的另外两个「减负」服务（p65）
> - **分布式追踪机制**：通过**自动把 tracer 嵌入**那些请求，让你能诊断穿过许多微服务的问题请求；
> - **熔断器**：当诸如网络中断引发 **retry storm** 时，防止出现**内部的、无意的 DDoS**。
>
> ⟹ `These and many more services are **table stakes**（入场费/基本门槛）for a cloud-native platform`，并且**极大减轻**开发者与运维人员的负担。**采用这样一个平台对一个高效运转的 IT 组织是必不可少的。**

---

### 3.3 Who does what?（p65）

> [!abstract] 3.3 定位：人，以及责任边界
> 平台还能帮更多忙（安全与合规、变更控制、多租户、以及上一章讲的部署过程控制），但要体会其价值，**先谈人**——把「责任」映射到云原生平台与数据中心的结构上。

**平台与应用之间的契约（图 3-12，p66）**

| 契约包含什么 | 示例 |
|---|---|
| **一个 API**，用来指定软件及其拓扑 | 通过 platform API 提供 Web app 的 JAR 与 HTML 文件、一些后端服务、以及部署拓扑：**2 个 web app 实例 + 3 个后端服务实例 + 连接到客户数据库** |
| **一些 API**，用来监控与管理应用 | 例如那个 **"logs for my app" API** |
| **一组 SLA**，影响软件弹性等 | 保证应用 **five nines（99.999%）可用性**，并保证所有应用日志持久化到你的 **Splunk** 实例 |

> [!warning] SLA 是从「平台配置」里长出来的，不是白给的
> 平台为 CPUs 的配置（含它如何使用虚拟化基础设施）**决定了它能提供的 SLA**。
> ⟹ **只有当平台被部署到跨越两个基础设施 AZ 时，它才能提供 99.999% 的 uptime 保证。**
> 同时，平台配置也决定了**部署进来的软件能自动达到什么级别的安全合规**。

**两个团队（图 3-13，p67）**

| | **Platform team** | **Application team(s)** |
|---|---|---|
| 产品 | 平台本身 | 面向终端用户的软件 |
| 负责 | 部署平台；提供标准运行时与服务；监控平台；扩容平台（保证足够容量）；**零停机升级平台** | 创建可部署制品；配置生产环境；把应用部署到生产；监控应用；扩容应用（容量）；**零停机部署新版本** |
| 技能画像 | 懂基础设施资源；理解云原生平台内部机制与可用于微调行为的原语（例如「把应用日志发到 Splunk」） | 懂云原生软件架构；知道如何用平台 API 部署与管理 app；知道如何监控并为最优性能做配置 |
| 客户 | **应用团队成员** | 终端用户 |

> [!note] 图 3-13 要你注意的两点（p67）
> 1. **两个团队负责的堆栈部分不重叠（don't overlap）** —— 这是**极其赋能的（extraordinarily empowering）**，也是**使用这种平台后应用部署能频繁得多的主因之一**。**但**：这份「不重叠」**只有在层间契约设计得正确时才能达成**；
> 2. **每个团队"拥有"自己所负责的产品，并拥有其完整生命周期** —— app 团队负责构建并运维软件，平台给他们契约；平台团队负责构建（或配置）并运维平台，这个产品的客户就是 app 团队。

> [!tip] 一个值得玩味的观察
> 有了正确的契约，**两个团队是自治的**，各自执行自己的职责而**无需与其它方大量协调**。「如何运行 they…… 的职责竟如此相似」：**每个团队都负责 deployment、configuration、monitoring、scaling、upgrading** —— 不同的只是**他们负责的产品**和**他们用来做这些事的工具**。

> [!note] 平台自身必须做到的事（p68）
> - 支持**持续交付**实践（这是我们所需敏捷性的关键）；
> - 通过**杜绝 snowflake**、赋能 app 团队自治来实现卓越运维，**同时**实施安全、监管及其它管控；
> - 提供**缓解「大量高度分布的应用组件（微服务）在多租户环境中运行」所带来的负担**的服务。

---

### 3.4 More cloud-native platform capabilities（p68）

> [!abstract] 3.4 定位
> 在理解了「支持高度分布 + 持续变化」的基础、以及应用团队与平台团队的运作之后，再来看**你还应该了解的其它几项云原生平台因素**。

#### 3.4.1 The platform supports the entire SDLC（p68）

> [!note] 前提
> **仅仅把「部署进生产」自动化并不能达成持续交付** —— 成功早在 SDLC 更早期就开始了。第 2 章已经确立：**贯穿 SDLC 的单一可部署制品是必需的**；现在你需要的是**该制品要被部署进去的那些环境**，以及**让该制品吸收那些环境的恰当配置**的办法。

**三阶段流水（图 3-14 / 3-15 / 3-16）**

| 阶段 | 触发器 | 环境形态 | 图 |
|---|---|---|---|
| **Dev** | **每次代码提交** ⟹ 触发 pipeline：构建可部署制品 ⟹ 装进官方 dev 环境 ⟹ 跑测试套件。测试通过你就可以去做下一个 feature | dev 环境包含**其所依赖服务的轻量版本**（数据库、消息队列等，图中右侧符号） | 3-14 |
| **Test / Staging** | 另一个**频率较低的触发器**（可能**每天一次**的定时） ⟹ 部署到测试环境，跑**更全面（且可能更耗时）**的测试 | 更接近生产：**网络拓扑可能被分区以提供安全边界**（dev 可能是扁平的、所有 app 在同一个 subnet）；**服务实例不同但形状相同**（dev 是关系型 ⟹ test 也是关系型）；**test 里的客户库可能是整个生产库的 PII 清洗版本**，而 dev 里只是带样例数据的小实例 | 3-15 |
| **Prod** | **当业务决定发布** ⟹ 制品被打上 release version tag ⟹ 部署进生产 | 例如 app 绑定到**真实的客户数据库** | 3-16 |

> [!warning] 最重要的一条：环境对等（environment parity）
> 虽然 dev / test / prod 存在差异，**但重要的相似性也必须存在**，而且是根本性的：
> 1. **用于部署到任一环境的 API 是同一个** —— 用不同 API 去管理「精简 SDLC 流程所需的自动化」会成为不必要的负担与效率障碍；
> 2. **基础环境必须跨环境一致**：操作系统、**语言运行时**、特定的 I/O 库等；
> 3. **app 与任何被绑定服务之间的通信契约在各环境一致**；
> 4. ⟹ 总结：`**having environment parity is absolutely essential to the continuous delivery process** that begins all the way back in dev.`

> [!note] 谁来定义与管理这些环境？
> **管理这些环境是 IT 组织的一等公民关切，而云原生平台就是定义与管理它们的地方。**
> - dev 环境的 **OS 版本升级时，必须与其它所有环境步调一致（in lockstep）**；
> - 任何服务被 rev（例如新版 **RabbitMQ** 或 **Postgres** 发布）时，也要**在所有环境同时**进行。

> [!info] 建议复习原书图表：第 71 页 - 图 3-17
> 一句话概括：Dev / Test / Prod 三列，每列都是「完全相同的 deployable artifact」→ 指向 `Env config` 与 `Loyalty members` 两个抽象，抽象背后各自的细节不同（foo/bar 分别是 1/2、13/14、155/166）；
> 核心结论是**抽象比「值一致」更重要：箭头（契约）必须跨环境完全一致，箭头背后的细节才允许不同**——例如环境变量的供给方式、服务绑定（提供连接参数）的方式都必须统一。

> [!warning] 常见 Adoption 误区（作者的客户案例）
> 有些客户**只**把云原生平台用在**预生产**环境，或**只**用在**生产**环境。
> - 只在一个阶段用当然也有价值（自动化健康管理、标准化机器镜像等）；
> - 但**鉴于需要对数字解决方案做持续交付，平台必须贯穿整个 SDLC**。
> ⟹ 当平台提供「带正确抽象的环境对等」与「一个可用于自动化所有交互的 API」时，**从开发到一路交付进生产**的整个过程就能变成**一台可预测、高效的机器**。

#### 3.4.2 Security, change-control, compliance (the control functions)（p71）

> [!abstract] 3.4.2 定位：把控制函数从「拦 CHECKPOINT」变成「平台属性」
> 作者很坦白：**很多（如果不是大多数）开发者都不太喜欢首席安全办公室、合规与变更控制**。一方面情有可原——开发者只想把 app 跑进生产，而这些控制函数**要求填无穷无尽的工单，最终还可能叫停一次部署**；另一方面，把挫败感放一放，**连开发者也不得不承认这些组织带来的价值**：我们必须保护客户的个人数据；必须阻止变更搞垮关键业务应用；必须感激那些「把一个疏忽挡在演变成全面生产事故之前」的护栏。

> [!note] 问题出在哪？
> 问题**不在于这些人，也不在于他们所属的组织**；挑战在于**犯错的方式实在太多了**：
> - **变更控制**的例子：开发者可能依赖了某个**已知会导致特定工作负载性能退化**的 JRE 版本，该版本已被禁止用于生产系统 ⟹ 需要变更控制来阻止它进生产；
> - **合规**的例子：你的管控要求「对该数据库的每一次用户访问都必须被记录」⟹ 合规办公室要去核实**日志 agent 是否被正确部署与配置**；有时，一次**明确且常常是手工的**检查是唯一的控制点。

> [!note] 时间成本（图 3-18，这是本节最扎心的一张图）
> 控制点分布在应用生命周期各处，**而且经常被推到周期太晚的位置**。当**缺陷直到计划上线前一天**才被发现 ⟹ 排期风险极大、错过 deadline、谁都不开心。
> 图 3-18 更让人清醒：
> - 每个版本、每个 app： **`Ready to deploy → Security approval → Compliance approval → Change-control approval → Deployed`**
> - **从 ready to ship 到 deployed 的时间，最好情况也得以「天」计；而多个 deployment 则是「周」计。**

> [!info] 建议复习原书图表：第 102 页 - 图 3-18 vs 第 103 页 - 图 3-19
> 图 3-18：每个版本（v2.7.312、v2.7.313…）都要串行经过三道审批，整条时间轴是 Days / Weeks；
> 图 3-19：同样一批版本跑在有管控保障的云原生平台上，时间轴压缩到 **Minutes / Hours**，一天内能完成多个周期。
> 核心结论：**差距不在「控制要不要」，而在「控制是在发布临界路径上还是已经被烘进平台」**。

> [!note] Amazon 是怎么做到的？（核心转折点）
> 「还记得我说 Amazon 每天做**数以万计**（tens of thousands）的部署吗？」
> - **并不是 Amazon 免于监管要求**，也**不是它拿客户的个人数据不当回事**；
> - 而是：**Amazon 用一种不同的方式满足了「这些控制所针对的那些要求」——它把控制直接烘进了自己的平台**，使得**部署在上面的任何东西都被保证满足安全与监管要求**。

> [!question] 承上启下
> 如果一次部署**被保证满足管控** ⟹ 你**不再需要在它发生前走一遍清单** ⟹ 从「制品就绪」到「部署完成」的时间急剧缩短 ⟹ **原本几天的一次部署现在只要几分钟；原本连续几周的一串部署，现在一天就能完成好几个循环**。
> ⟹ 那**怎么做到**？见 3.4.3、3.4.4、3.4.5。

#### 3.4.3 Controlling what goes into the container（p73）

> [!note] 与第 2 章的呼应
> 第 2 章讲的可重复性三要素（控制运行环境 / 控制可部署制品 / 控制部署过程） ⟹ **有了容器技术，你就有办法把这种控制直接烘焙进平台**，从而拿到你要的安全、合规、变更控制保证。
> 图 3-20 只是把第 2 章的图 2-12 重画一遍，但现在我们能把每个构件**映射到「那个将要运行起来的应用」的真正实体**上（图 3-21）：

**容器镜像的三层与「谁提供」**

```
              Container
┌──────────────────────────────────────┐
│ Application          ← App team 提供 │
├──────────────────────────────────────┤
│ Runtime environment  ← Platform team │  JRE / .NET Framework / Python 解释器…
├──────────────────────────────────────┤
│ Root OS filesystem   ← Platform team │  除 kernel 之外装进 OS 的软件包
└──────────────────────────────────────┘
        ↑ 只有 OS kernel 来自 Host（也是 Platform team）
```

| 层 | 最佳实践 | 控制点 |
|---|---|---|
| **Base image**（容器里的 root OS filesystem） | **尽可能最小（as minimal as possible）**：任何装进 OS 的软件都可能带来漏洞。**例如不打算允许 SSH 进容器，就别把 OpenSSH 放进 base image。** 但反过来，**每个容器的运行时上下文都必须跑的软件（如日志 agent）应当被包含进 base image** | **POINT 1：平台应当只允许使用经批准的 base image。** 控制了 base image 集合 ⟹ 大量 workload 的安全特性随之受控 |
| **Runtime environment**（容器里的运行时） | 同一 base image 可以派生出多种专门 workload：Java app 需要 **JRE**，Python app 需要 **Python interpreter**；这些组件本身也可能有漏洞 ⟹ 安全办公室会有**批准使用的特定版本** | **POINT 2：平台应当控制所有可能被包含进容器的运行时环境。** |
| **Application**（可部署制品） | 谨慎创建制品的实践已经很成熟 | **POINT 3：构建流水线 + 代码扫描（code scans）提供「可重复且安全地创建制品」的自动化。** |

> [!note] 责任划分的落点（p75）
> - **App team 只提供它的 app**；**Platform team 提供其它一切**（含 host 上运行的 OS kernel）。
> - ⟹ 平台团队能够**通过你刚学过的每一层**施加安全与合规控制。这正是「把应用层与平台层的关注点分离」这一架构设计的实际兑现。

#### 3.4.4 Upgrading and patching vulnerabilities（p75）

> [!note] 第一原则：不动运行中的实例
> 当图 3-21 里应用容器的**任何一部分**需要更新时，**正在运行的实例不会被修改**，而是**部署带新组件集合的新容器**。因为云原生应用**总是有多个实例**在跑，所以可以**零停机**地从旧版本迁到新版本。

**滚动升级的三步（p76）**
1. **关停并销毁**一部分应用实例；
2. **启动**同等数量的新容器实例；
3. 等它们起来跑起来后，继续**替换下一批**旧实例。
⟹ **云原生平台替你搞定这个过程；你只需要提供新版应用。**

> [!warning] 这是本节最容易被忽略的一句（p76）
> 注意本节开头的措辞是 **"When any part of the application container" needs to be updated**：
> - 有时变的是 **app**；
> - 有时变的是 **平台提供的所有构件** —— 对，滚动升级同样适用于**新版本操作系统（kernel 或 root filesystem）或运行时环境里任何其它东西**。
>
> 📌 图 3-22 的注释里明确指出例外：**OS kernel 只在 host 上**，因此它不适用于「重建容器」这条路径。

> [!info] 建议复习原书图表：第 107 页 - 图 3-22
> 一句话概括：Dev/Test/Prod 三列的容器，上方不断有来自 **App team** 的代码提交生成新容器（打 tag v201…），侧方 **Platform team** 按自己的节奏 rev 平台提供的 container 部分，两者互不影响；
> 核心结论是**同一个「换容器」的动作既能承载 app 团队的发布，也能承载平台团队的补丁** —— 这就是「平台团队与应用团队互不干扰」在技术上的落点。

> [!note] 打补丁的完整流程 + CVE
> - **CVE = Common Vulnerabilities and Exposures**（通用漏洞与披露）。
> - 过去：**协调成本太高**是补丁没能被及时应用的原因之一（要在数据中心里跨所有 app 做复杂协调）。
> - 现在：当平台团队发布最新漏洞的修复时，**平台自动创建新的容器镜像，然后分批替换运行中的实例，并且在替换一批时始终保留一部分 app 实例在服务** —— 这就是**滚动升级**。
> - 切记：**不能鲁莽** —— 先把补丁部署到 staging 跑测试，**通过之后**才进生产。
> - ⟹ **AWS 有超过 100 万活跃用户**（over one million active users），如果每次都需要与该用户群的个体成员协调，它**根本没法管理**自己的平台产品 ⟹ **你在自己的数据中心里，借助云原生应用平台也能应用同样的实践**。

#### 3.4.5 Change control（p77）

> [!note] 变更控制的本质
> **最后一道防线**，用来防止一次变更（例如一次升级或一个新 app 的部署）在生产里引发坏事。职责相当大，通常要**仔细审视计划这次部署的所有细节**，评估它会如何影响同一环境里运行的其它系统：可能包括**计算资源争用**、**对各类系统组件访问权限的放宽或收紧**、**网络流量的剧增**。
> ⟹ 难在：**很多东西被使用与部署在同一个 IT 环境里**，一处变更会在很多其它地方产生连锁 ripple effects。

**⟹ 平台的解法：隔离 ⟹ 租户（tenant） ⟹ 多租户（multitenancy）**

> [!info] 术语澄清（p78，作者很用心）
> 我用 **tenant** 指那些「需要彼此隔离的实体」。这里**不是**指 Coca-Cola 与 Pepsi 那种「可能导致两个组织共用同一环境、却必须隔离到互不知情」的场景；我更关心的是**那种隔离级别足以防止租户互相无意影响**的租户。于是我们的讨论变成 **multitenancy**：**许多租户都在共用一个 IT 环境。**

> [!note] 从 VM 到容器的演进（p78）
> | 时代 | 技术 | 解决的核心问题 | 局限 |
> |---|---|---|---|
> | 世纪之交 | **VMware** 开创共享计算基础设施，创造 **VM 抽象**（与你交互的实体和物理机一样——一台机器），由软件控制把物理资源份额分配给多个 VM | **共享资源使用（shared resource use）** | 对「为跑在机器上而架构」的软件**极其好用**；但架构变了 |
> | 现在 | **基于容器的方法** —— 基于 **cgroups（控制组，控制共享资源的使用）** 与 **namespaces（命名空间，控制共享资源的可见性）** | 应对更小更动态的应用组合 | 这门 technology 最初在 **Linux** 上创新与使用，多数容器系统仍跑在 Linux 上；**Windows 后来才加入容器支持，采纳度远远落后** |

> [!note] 容器提供了隔离的一半，另一半需要平台补
> 容器提供的：**一个容器里的 app 把该容器的内存或 CPU 吃光，不会影响同 host 上的其它容器**。
> 剩余问题（原书列举）：
> 1. **谁被允许部署容器？**
> 2. **如何确保有足够的监控数据来评估某个 app 是否在失控？**
> 3. **如何只允许对某一个 app 做路由变更，而不让路由变更无意中作用到另一个 app？**
>
> ⟹ 答案是：**平台本身必须是 tenant-aware（租户感知的）**。具体：
> - **Platform API** 是执行**访问控制**的地方；
> - **metrics 与 logging 系统**需要把采集到的数据**按租户分桶**；
> - **scheduler** 必须察觉**租户内与租户间**的关系；
> - ⟹ 一句话：**the cloud-native application platform is multitenant.**

> [!info] 建议复习原书图表：第 109 页 - 图 3-23
> 一句话概括：底部是若干 Host（Linux cgroups + namespaces 提供计算隔离），上方是 Platform API、State store、Scheduler、Comparator、Metrics and logging、AuthN/AuthZ、Router、Configuration service 等平台组件；
> 核心结论是**真正的多租户 = 控制面共享 + 计算面（Linux host/kernel）共享，而用容器实现资源隔离**——每一个平台组件都必须「知道租户」才算数。

> [!note] 闭环
> **正是这种多租户，**缓解了变更控制函数的张力**：因为施加于某个 app/租户的部署、升级与配置变更与其它 app/租户相隔离** ⟹ **应用团队被赋能去自主管理自己的软件。**

### Summary（p79-80）

> [!abstract] 第 3 章总结（原书 8 条）
> 1. **云原生平台承担了现代软件所需满足的大量要求的重担。**
> 2. **云原生平台贯穿整个软件开发生命周期使用。**
> 3. **云原生平台投射出比过去十年那些基础设施中心平台更高层级的抽象。**
> 4. **通过把控制函数烘进平台，部署可以做得频繁得多，而且比「每个 app 的每个版本都需要审批」更安全。**
> 5. **应用团队与平台团队可以各自独立工作**，各自管理自己产品的构建、部署与维护。
> 6. **最终一致性是平台的核心**：它持续监控系统实际状态、与期望状态比较、必要时纠偏。**这既适用于跑在平台上的软件，也适用于平台自身的部署。**
> 7. **随着软件变得更模块化、更分布，把各组件组合成一个整体的那些服务也随之分布。**平台必须**内置**对这些分布式系统的支持。

> [!question] 第 3 章自测
> 1. 客户迁移到 Cloud Foundry 后「更稳定」的真相是什么？NOTE 的结论怎么说的？
> 2. J2EE 有几个大版本？JBoss/WebSphere/WebLogic 分别属于哪家公司？
> 3. AWS 2006 年首批三个产品分别是哪三个服务，对应什么能力？
> 4. 为什么「把 AZ 暴露给用户」这件事会催生新的软件架构？（完整 5 步链）
> 5. GAE 与 AWS 在 API 一等公民上的根本差异？Azure medium trust 的收益是什么？
> 6. 两个 dial tone 的 DEFINITION 原文？
> 7. 设施中心取日志的三步？所交互的实体有哪些？
> 8. 容器与 VM 的三点差异？容器共享什么、不共享什么？容器内部自上而下三层是什么？
> 9. 图 3-8 的 6 步控制回路？为什么分布式系统难（3 类问题）？冲突解决靠什么协议？
> 10. 服务发现的两种路由实现（集中 vs 分布）？配置更新那 4 步？
> 11. 平台提供的「table stakes」服务包含哪几类？
> 12. 图 3-12 平台契约的三部分？例子中的 SLA 是多少个九？要靠什么配置才能达到？
> 13. 图 3-13：两个团队的职责清单？为什么不重叠如此重要？
> 14. SDLC 三阶段各自的触发器与环境差异？environment parity 的四条要求？
> 15. 图 3-18 到图 3-19 的转变：时间量级变化？Amazon 为什么能在不做多余事的前提下满足监管？
> 16. 容器的 POINT 1/2/3 分别是什么？
> 17. 滚动升级三步？触发它的除了「新 app」还可能是什么？kernel 为什么是例外？
> 18. 多租户对变更控制的意义？cgroups 与 namespaces 各管什么？

---

# Part 2 Cloud-native patterns（p81）

> [!abstract] Part 2 开场：这不是一本 GoF 风格的书
> `This is where the patterns are.` 但——**如果你期待的是 Gang of Four 那种模式目录，恐怕你会失望（不过我希望不会）。**
> - GoF 的《Design Patterns》作者四人：**Erich Gamma、John Vlissides、Ralph Johnson、Richard Helm**；作者评价它 fantastic，**可以说是「让整整一代软件开发者意识到可复用模式」的那本书**。
> - **但本书不采用参考书式的写法**，而是**把每个模式放在它所要解决的问题的语境里来讲**。
>
> ⟹ Part 2 的通用叙事结构（每章几乎都这样）：
> **先讨论一组挑战**（有时会先讲云时代之前的设计方法）⟹ **再推导出解决方案**⟹ **那些解决方案就是模式**。
> ⟹ 这些解（sidecar、**事件驱动**架构等）你多半听说过，作者希望这种「问题驱动」的呈现能**加深你对「何时、如何应用」的理解**。

> [!tip] Part 2 章节地图（p81-82，务必先建立全局）
> | 章 | 主题 | 属于哪个实体 |
> |---|---|---|
> | **4** | **事件驱动 + CQRS**（一头，`bookend`） | Interactions（也涉及 data） |
> | 5 | 无状态（statelessness） | App |
> | 6 | 配置（configuration） | App |
> | 7 | 应用生命周期 | App |
> | 8 | 服务发现 + 动态路由 | Interactions |
> | 9 | 交互的**客户端**：重试、回退、控制回路 | Interactions |
> | 10 | 交互的**服务端**：熔断、API 网关、服务网格 | Interactions |
> | 11 | 排障（可观测性） | App + Interactions |
> | **12** | **云原生数据**（另一头，`bookend`） | Data |
>
> 作者的两个「为什么放在这里」：
> 1. **为什么第 4 章先讲事件驱动？** 因为**大多数云原生架构模式的讨论都隐含地把请求/响应当作内核**——说实话那也是多数人思考软件的天然方式。作者要在**最开始就种下事件驱动的种子**，让你在读后续章节时至少脑子里有这根弦。
> 2. **为什么第 12 章收尾回到它？** 因为事件驱动在「让云原生数据成为可能」中扮演关键角色。作者坦承对云原生数据的覆盖 **all-too-brief（过于简短）**，但希望能让你在高层面补齐这张云原生全景图。
>
> ⟹ 彩蛋：第 11 章（排障）给出的那些解法，**本身就在实践前面章节的许多模式**。

---

## 第 4 章 Event-driven microservices: It's not just request/response（p83）

> [!abstract] 第 4 章主线：一个被默认的假设
> [[微服务]]是云原生软件的重要支柱之一：把曾经的大型单体拆成一组独立组件，带来了**提升开发者生产力、更弹性的系统**等收益 ⟹ **前提是「为这些基于微服务的部署应用了正确的模式」**。
> 而一个完整软件解决方案几乎从不是单个组件，微服务要**被组合成一个集合**。
>
> > [!warning] 「假松耦合」的陷阱（p84，本章最重要的提醒）
> > `if you aren't careful, you could glue the components back together in such a way that the microservices you've created only give the **illusion of loose coupling**`
> > ⟹ **不要「把组件粘回去」，重新制造出单体** —— 具体就是：**不要把各个部件耦合得太紧、或耦合得太早（too tightly or too early）**。
> > 本书其余部分的模式正是为了避免这个 trap，产出「一群独立组件、以一种最大化敏捷性与弹性的方式聚拢在一起」的软件。

**本章覆盖要点（chapter covers）**
1. 使用请求/响应编程模型
2. 使用事件驱动编程模型
3. 为云原生软件同时考虑这两种模型
4. 理解这两种模型的异同
5. 使用 **CQRS**（Command Query Responsibility Segregation）

> [!note] 两种 invocation style 的一句话区分（p84）
> - **Request/response**：客户端发出请求**并期待一个响应**。尽管请求方**可以允许响应异步返回**，但「**期待会有响应**」这件事本身，**就确立了一方对另一方的直接依赖**。
> - **Event-driven**：**消费事件的一方可以与生产事件的一方完全无关**。
> ⟹ **`This autonomy gets to the heart of the difference between these two styles of interaction.`**（这种自治正是两种交互风格差异的核心。）
>
> 作者的态度很克制：大型复杂部署**两种都用**；真正的问题是**驱动我们做选择的那些因素，比我们过去以为的要微妙得多**；而「高度分布 + 持续变化」这个云原生语境**增加了一个新维度**，要求我们重审此前的理解与假设。

> [!tip] 一个容易被忽略的自我反思（p84）
> 作者承认：**请求/响应是大多数开发者与架构师最自然的选择**，自然到你可能都没注意到——**第 1 章那个基础模型其实微妙地偏向了它**（即图 1-6/1-7 里那条 `Request → App → Response` 的箭头链）。

### 4.1 We're (usually) taught imperative programming（p84）

> [!abstract] 4.1 的论证：我们从小学的就是请求/响应
> 绝大多数人（无论课堂还是在线）学的是**命令式编程（imperative programming）**：**Python、Node.js、Java、C#、Golang** 等语言，绝大多数都被设计成让程序员**给一串从头到尾被执行的指令**。
> - 诚然，**控制结构**允许**分支与循环**，有些指令会是**对过程或函数的调用**；
> - 但**即便是一个循环体内部、或一个函数内部的逻辑，也是从上到下执行**的。

> [!note] 推论链（4 步）
> 1. **顺序式编程模型** ⟹ 驱使你**以请求/响应的方式思考**；
> 2. 执行一串指令时，**你向一个函数发出请求，预期得到一个响应**；
> 3. 在**单进程**里跑的程序，这非常好用 ⟹ **过程式编程已经主导行业近半个世纪（nearly a half century）**；
> 4. 只要进程还在跑，**请求方合理地期待响应**——因为被调用的函数也在同一进程里。

> [!warning] 但是：前提已经被云推翻了
> **我们的软件整体不再在单个进程中执行**。多数时候，软件的各个部分甚至**不在同一台计算机上**。
> ⟹ 在高度分布、持续变化的云环境里，**请求方再也不能依赖「请求一发出就立即得到响应」**。
>
> 尽管如此，**请求/响应仍然是 Web 的主要编程范式**：
> - 有了 **React.js** 等框架，**响应式编程（reactive programming）** 在**浏览器**里越来越常见；
> - 但**服务端编程仍然严重被请求/响应统治**。

> [!info] 建议复习原书图表：第 85 页 - 图 4-1
> 一句话概括：Netflix 高级软件工程师 **Scott Mansfield** 在多个会议上用过的幻灯片——用户请求 Netflix 首页，向下游微服务扇出到几十个服务；
> 核心结论是**如果首页请求只有在整棵扇出树全部成功时才算成功，Netflix 会有大量不满的客户**。

> [!note] 两个必背的算术（p86，本章最锋利的论证）
> | 输入 | 结论 |
> |---|---|
> | 每个微服务 **99.999%（five nines）** 可用性 + 网络永远正常 + **不到 100 个**下游请求/响应依赖 | 一次根请求**丢掉两个九** ⟹ 根部约 **99.9%** 可用性 |
> | 由此产生的 **500 分钟**年度停机 | 按 Forbes 对 Amazon 经济损失的估算 ⟹ **每年约 8000 万美元**（作者原话：`the resultant 500 minutes of downtime would cost Amazon $80 million yearly`） |
>
> ⟹ **结论**：哪怕每个零件都做到五个九，**把它们以请求/响应串成一串，系统整体可用性会被乘法吃掉。**这是「请求/响应式脆弱性」的量化证据。

> [!warning] 原文数据不一致（显式标注，不替它圆）
> 第 1 章（p7）给出的三个数字彼此并不自洽：
> - `13 分钟 ≈ 200 万美元` ⟹ 折算约 **$153,846/分钟**；
> - 同时引 Forbes 标题式数字 **$66,240/分钟** ⟹ 13 分钟只有约 **$86 万**，与「近 200 万」不符；
> - 第 4 章的 **$80M/年 ÷ 500 分钟 ≈ $160,000/分钟**，显然采用的是上一个口径（约 $154K/分钟），而非 $66,240/分钟。
>
> ⟹ 复习时的正确姿势：**记住论证方向与量级（少部署的两次吊：99.999% → 99.9%，年度停机从几分钟涨到几百分钟）**，不要用「细节有误」当借口忽略这个论证。

> [!note] 已有缓解手段（p86，也预示了后续章节）
> Netflix 等站点之所以表现好得多，是因为实现了这些模式：
> 1. **Automatic request retries**（响应没来就重试）——⟹ 第 9 章；
> 2. **同一个微服务跑多个实例**来分摊请求——⟹ 第 5 章；
> 3. **缓存**在客户端与服务之间**充当一道 bulkhead（隔舱）**——参见 Scott Mansfield 的演讲《Caching at Netflix: The Hidden Microservice》⟹ 第 12 章。
>
> ⟹ **这些都是围绕「请求/响应」这一调用风格加固的**。你可以、也**会**继续用这些技术加固它，**但你也应该考虑另一种构建弹性模式的基础**（= 事件驱动）。

### 4.2 Reintroducing event-driven computing（p86）

> [!note] 定义（尽管业界说法不一）
> 细究细节你会发现**「什么构成一个事件驱动系统」并没有统一意见**（作者引用 Martin Fowler 的 *What Do You Mean by Event-Driven?*，http://mng.bz/YPla）。
> 但在这些差异中有**一个共同点**：
> > [!abstract] 事件驱动的唯一硬定义
> > **触发代码执行的那个实体，不期待任何类型的响应 —— 这是 fire and forget（发后不理）。**
> > 代码执行**有效果**（否则你为什么要跑它），这个效果（outcome）可能导致软件里其他事情发生，**但触发执行的那个实体并不期待响应。**

> [!info] 建议复习原书图表：第 86 页 - 图 4-2
> 一句话概括：左（Request/response）`1. Request → Microservice → 2. Response`，两侧分别是 microservice client 与 microservice；右（Event-driven）`1. Event → Microservice → 2. Outcome`，只画了一方；
> 核心结论是**图 4-2 的两个观察**：
> 1. 左侧是**两方参与的舞**</br>——两个伙伴互相依赖才能跳好；右侧**只画了一方**，这很关键：微服务因事件而执行，**但「什么触发了这个事件」完全不在微服务的关注范围内** ⟹ **依赖更少**；
> 2. **event 与 outcome 完全解耦** —— 解耦到作者甚至可以把两根箭头画在微服务**不同侧**；而在左侧的请求/响应里，**这件事做不到**。

### 4.3 My global cookbook（p87）

> [!abstract] 例子：Abundant Sunshine 博客聚合器
> 作者爱做饭、花大量时间逛美食博客。她喜欢的博主站点：**https://food52.com**、**https://smitten-kitchen.com**；喜欢的「官方」出版物：**www.bonappetit.com**。
> 目标：做一个站点，**把她所有喜爱站点的内容聚合起来**并允许她整理 ⟹ 基本上就是一个**博客聚合器**。
>
> **内容视图之一：「Connections' Posts」** —— 给定她关注的人/站点网络，**这些人最近发了什么？** 由她要写的一个服务产生。它由两部分聚合而成：
> 1. **她关注的人/站点列表**（由 **Connections service** 提供）；
> 2. **这些人提供的内容列表**（由 **Posts service** 提供）。
>
> ⟹ 图 4-3 **不描述任何具体协议**，只描述它们之间的关系 ⟹ 正好用来对比两种协议。

#### 4.3.1 Request/response（p88）

> [!note] 六步流程（图 4-4，必背）
> | 步 | 动作 |
> |---|---|
> | 1 | 浏览器里的 **JavaScript** 向 **Connections' Posts service** 发请求，带上请求该网页的那个人的标识符（就说「你」），**等待响应**。注意：**响应可以异步返回，但只要「期待响应」，调用协议就仍是请求/响应**。 |
> | 2 | Connections' Posts service 用该标识符向 **Connections service** 发请求，**等待响应** |
> | 3 | Connections service 响应：**你关注的博主列表** |
> | 4 | Connections' Posts service 拿这个列表向 **Posts service** 发请求，**等待响应** |
> | 5 | Posts service 响应：**这组博主的帖子列表** |
> | 6 | Connections' Posts service **把收到的响应组合（compose）** 成一个聚合结果，并**用它响应网页** |

**跑起来：环境准备（p89）**

```bash
# 需要安装的工具
# Maven / Git / Java 1.8

git clone https://github.com/cdavisafc/cloudnative-abundantsunshine.git
cd cloudnative-abundantsunshine
cd cloudnative-requestresponse
mvn clean install

# target 下会生成 fat jar（Spring Boot 自带 Tomcat，完全自包含）
java -jar target/cloudnative-requestresponse-0.0.1-SNAPSHOT.jar

# 另开一个命令行窗口
curl localhost:8080/connectionsposts/cdavisafc
```

> [!note] 术语：**fat jar**
> `**a fat jar** — the Spring Boot application is completely self-contained, including a Tomcat container.`
> ⟹ 因此**运行只需要 `java -jar` 指向那个 JAR**。

**输出与样例数据（p90-91）**

```json
[
  {
    "date": "2019-01-22T01:06:19.895+0000",
    "title": "Chicken Pho",
    "usersName": "Max"
  },
  {
    "date": "2019-01-22T01:06:19.985+0000",
    "title": "French Press Lattes",
    "usersName": "Glen"
  }
]
```

> [!info] 建议复习原书图表：第 91 页 - 图 4-5
> 一句话概括：三个样例用户 **Cornelia(cdavisafc) / Glen(gmaxdavis) / Max(madmax)** 之间的 Follows 关系，以及每人最近的帖子；
> 核心结论是**样例数据集很小，足以让你「换一个 user 再 curl 一次」就能验证聚合结果是否随关注关系变化**（`curl localhost:8080/connectionsposts/madmax`、`/gmaxdavis`）。样例帖子包括 *Whole orange cake*、*German dumplings (kloesse)*、*Chicken Pho*、*French press lattes*。

> [!warning] 项目结构的「反模式」——作者主动承认（p91）
> **三个服务的实现被打包进同一个 JAR。** 作者说得很直白：**`in any real setting, this would be completely discouraged`**。
> - 微服务架构的一个优势就是**服务之间存在 bulkhead（隔舱）**，一个服务失败不会级联到另一个；
> - **这里的实现一个 bulkhead 都没有**：**如果 Connections 服务崩了，它会把另外两个一起带走。**
> - 作者**故意**从这个反模式起步，理由有二：①让你**用最少的步骤**把样例跑起来（为了简单走了捷径）；②让你在**后续一步步重构**时能清楚看到每个模式带来的收益。

**代码结构：四个 package（p92）**

| Package（`com.corneliadavis.cloudnative` 的子包） | 内容 |
|---|---|
| `config` | Spring Boot 应用与配置；还有一小段**给数据库填充样例数据**的代码 |
| `connections` | Connections 微服务：**domain objects、data repositories、controllers** |
| `posts` | Posts 微服务：同上 |
| `connectionsposts` | Connections' Posts 微服务：**domain objects 与 controllers（注意：没有 data repository）** |

- Connections 与 Posts 是**基础 CRUD 服务**，用 **Spring 的 JPA（Java Persistence API）** 生成数据库并持久化数据；
- Connections' Posts **只有两个类**：
  - **`PostSummary`**：域对象，字段为**每篇帖子的 title + date + 发帖人名字**；
  - **一个 controller**。
  - ⟹ **没有 JPA repository**，因为该微服务**只在内存里用它来持有计算结果**。
- `ConnectionsPosts` controller 实现一个公共方法（HTTP GET 触发）：接受 username ⟹ 向 Connections 请求关注列表 ⟹ 收到后用那组 user ID 向 Posts 发 HTTP 请求 ⟹ 收到响应后组装复合结果。

> [!note] 隐藏着**第 4 个**请求/响应实例（p93，看代码才发现的细节）
> 复合结果里包含**发帖人的名字**，但**Connections 的响应、Posts 的响应里都只有 user ID**。
> ⟹ 当前实现（`Admittedly naïve`：**坦白说很朴素**）为**每篇帖子的每个用户**又向 Connections 服务**发了一组额外的 HTTP 请求**去取名字。
> ⟹ 好消息：**稍后迁到事件驱动时，这些额外调用会自动消失（will go away on their own）**。

> [!warning] 请求/响应版的致命评价（p93）
> 除去效率方面的优化空间，**它相当脆弱（rather fragile）**：
> - Connections 微服务必须在跑，Posts 微服务也必须在跑，**网络还必须足够稳定**让所有请求/响应毫无波折地执行；
> - ⟹ `Proper functioning of the Connections' Posts microservice is heavily dependent on many other things functioning correctly; **it's not truly in control of its own destiny**`（它并不真正掌握自己的命运）。
>
> ⟹ 而**事件驱动架构在很大程度上就是为了治理「系统耦合过紧」这个问题**而生的。

#### 4.3.2 Event-driven（p94）

> [!abstract] 4.3.2 的核心转变
> **不再是「只有当某人/某实体发出请求时代码才执行」，而是「当有事情发生时代码就执行」。**
> 那个「事情」可以千变万化，甚至可能就是一次用户请求，但事件驱动系统的主旨是：**事件导致代码执行，而代码执行又可能产生新的事件，进一步在系统中流动。**

**哪些事件会影响 Connections' Posts 的结果？（p94）**
1. 我关注的某人**发表了一篇新帖** ⟹ 这篇新帖要进入我的列表；
2. **我关注关系的变化**（新增/删除关注对象）；
3. **被关注对象改了 username**。

> [!note] 两个模型对「同一批微服务」的不同要求
> | | Request/response | Event-driven |
> |---|---|---|
> | Connections / Posts 管理这些对象的状态 | 是 | 是 |
> | 被请求时把状态交出来 | **是（只在被问时）** | 是（但不再是主要途径） |
> | ** state 变化时主动生成事件** | 否 | **是（more proactive）** |
> | 结果 | 需要下发两个下游请求 | **`When the Connections' Posts service is asked for data, it already knows the answer. No downstream requests are needed.`** |

**跑起来（p95-96）**

```bash
# 工具同前：Maven / Git / Java 1.8
git clone https://github.com/cdavisafc/cloudnative-abundantsunshine.git
cd cloudnative-abundantsunshine
cd cloudnative-eventdriven
mvn clean install

java -jar target/cloudnative-eventdriven-0.0.1-SNAPSHOT.jar
curl localhost:8080/connectionsposts/cdavisafc   # 与请求/响应版输出完全一致
```

**演示「事件」如何改变结果（p96）**

```bash
curl -X POST localhost:8080/posts \
-d '{"userId":2,
     "title":"Tuna Onigiri",
     "body":"Sushi rice, seaweed and tuna. Yum..."}' \
--header "Content-Type: application/json"

curl localhost:8080/connectionsposts/cdavisafc
```

⟹ 结果里多出一条 `Tuna Onigiri`（usersName `Max`），日期 `2019-01-22T05:41:01.766+0000`。
**同样的步骤跑在请求/响应实现上也会得到这个结果** —— 差别在**内部怎么算出来的**。

**代码解析（三段 Listing，必读）**

> [!note] Listing 4.1 · `ConnectionsPostsController.java`（查询侧，p97）
> ```java
> @RequestMapping(method = RequestMethod.GET,
>                 value="/connectionsposts/{username}")
> public Iterable<PostSummary> getByUsername(
>                            @PathVariable("username") String username,
>                            HttpServletResponse response) {
>     Iterable<PostSummary> postSummaries;
>     logger.info("getting posts for user network " + username);
>     postSummaries = mPostRepository.findForUsersConnections(username);
>     return postSummaries;
> }
> ```
> **`Yes, that's it. That's the entire implementation.`** —— 生成结果只做了一次**数据库查询**。
> 之所以能做到：**影响该服务输出的那些变更，在请求到来之前就已经为该服务所知**。
> 📌 作者声明：**这里先不展开它查的那个数据库**，第 12 章讲云原生数据时再细说；此刻只需知道 **Connections' Posts 有一个数据库，存放「由事件的传播而来的状态」**。

> [!note] Listing 4.2 · `PostsWriteController.java`（事件生产者，p98）
> ```java
> @RequestMapping(method = RequestMethod.POST, value="/posts")
> public void newPost(@RequestBody Post newPost,
>                     HttpServletResponse response) {
>     logger.info("Have a new post with title " + newPost.getTitle());
>     if (newPost.getDate() == null)
>         newPost.setDate(new Date());
>     postRepository.save(newPost);
>     //event
>     RestTemplate restTemplate = new RestTemplate();
>     ResponseEntity<String> resp =
> restTemplate.postForEntity("http://localhost:8080/connectionsposts/posts",
>                            newPost, String.class);
>     logger.info("[Post] resp " + resp.getStatusCode());
> }
> ```
> 所在包：`com.corneliadavis.cloudnative.posts.write`。
> 逻辑：**先入库（这是 Posts 服务的本职工作：实现博客帖子的 create/read），再发事件**，让关心该事件的其它服务能捡起来。
> ⟹ 这里那个「事件」被实现为**一个指向 Connections' Posts 的 HTTP POST** —— 请特别注意，见下面的「You got me!」。

> [!note] Listing 4.3 · `EventsController.java`（事件消费者，p99）
> ```java
> @RequestMapping(method = RequestMethod.POST, value="/posts")
> public void newPost(@RequestBody Post newPost, HttpServletResponse
> response) {
>     logger.info("[NewFromConnections] Have a new post with title "
>                 + newPost.getTitle());
>     MPost mPost = new MPost(newPost.getId(),
>                             newPost.getDate(),
>                             newPost.getUserId(),
>                             newPost.getTitle());
>     MUser mUser;
>     mUser = mUserRepository.findOne(newPost.getUserId());
>     mPost.setmUser(mUser);
>     mPostRepository.save(mPost);
> }
> ```
> 该方法**只是把事件（作为 HTTP POST 的 body）的结果存下来备用**。这样，当被请求时，Connections' Posts **只需一次数据库查询**就能出结果。
> ⟹ **它只取了消息中的几个字段**（**ID、date、user ID、title**），存进一个**本地定义的 post 对象**，并建立**到给定 user 的正确外键关系**。

> [!warning] 原文包名不一致（显式标注）
> - 4.3.2 正文（p99）给出的包是 **`com.corneliadavis.cloudnative.newpostsfromconnections.eventhandlers`**；
> - 而 4.4（p105）讨论 command 实现时给出的是 **`com.corneliadavis.cloudnative.connectionsposts.eventhandlers`**。
> 两处很可能有一个是笔误/版本差异，笔记按原文如实记录，不做合并。

> [!info] 建议复习原书图表：第 97 页 - 图 4-8 / 第 98 页 - 图 4-9 / 第 100 页 - 图 4-10
> 图 4-8：单页 app 的 HTTP GET ⟹ Connections' Posts ⟹ 响应，**无需依赖其它服务**；
> 图 4-9：Posts service 一边持久化新帖，一边投递「新帖已创建」事件（= 图 4-2 右侧的实例）；
> 图 4-10：**把两个模式组合起来** —— Posts ⟹(Event/Outcome)⟹ Connections' Posts ⟵(Request/Response)⟵ 单页 app。
> 核心结论：**一个微服务可以同时实现请求/响应与事件驱动两种模式**；`Events are primarily used to loosely couple microservices.`（事件主要被用作微服务之间的松耦合手段。）

> [!note] 自治性（p99，本节最重要的一句）
> 当 Connections' Posts 被调用时，**它不会去联系 Connections 或 Posts 服务**；它**自主运作（autonomous）**。
> ⟹ **`It will function even if a network partition cuts Connections and Posts off in the very moment of the request to Connections' Posts.`**
> （**即便在向 Connections' Posts 发出请求的那一刻，网络分区恰好把 Connections 和 Posts 切断，它也照样能工作。**）

> [!warning] **You got me!**（p100，作者的自我揭短 —— 强烈建议在答辩/讨论时引用）
> 作者预判了读者的怀疑：**「你说松耦合是不是有点夸张？」——就当前这个实现而言，你完全正确。**
> 太紧的绑定就在图 4-10 那条 **"Outcome" 箭头**上：**当前实现把这个「事件」做成了从 Posts 直接调 Connections' Posts 的 HTTP POST**。
> ⟹ `This is brittle; if the latter is unavailable when the former issues that POST, **our event will be lost and our system is broken**.`
> ⟹ 要让事件驱动在分布式系统里真正成立，**需要比这多得多的技术含量**——而那正是本书其余部分要讲的。当前只是为了**简单**才这样实现。

> [!note] 时序的另一面：聚合发生在什么时候？(p101、p103)
> | | Request/response | Event-driven |
> |---|---|---|
> | 聚合发生时刻 | **用户发出请求的那一刻** | **系统数据发生变化的那一刻** |
> | 性质 | 同步 | **异步（asynchronous）** |
> ⟹ `As you'll see, **asynchronicity is valuable in distributed systems**.`（异步在分布式系统里是有价值的。）
>
> 图 4-11 里那些大量的 **「1」标注**就是在说：**几乎没有时序编排（little sequencing）**。
> 图 4-12/4-13/4-14/4-15 分别对应：`ConnectionsWriteController`（Connections 有新连接时发事件）、`PostsWriteController`（有新帖时发事件）、`EventsController`（Connections' Posts 的事件处理器）、`ConnectionsPostsController`（响应请求）。

### 4.4 Introducing Command Query Responsibility Segregation（p103）

> [!abstract] 4.4 的起点：同一个 controller → 拆成两个
> Posts 与 Connections 本质上是 **CRUD 服务**：允许 post/user/connection 的**创建、更新、删除与读取**；数据库存状态，RESTful 实现通过 **HTTP GET / PUT / POST / DELETE** 与数据存储交互。
>
> | 实现 | Controller 的组织 |
> |---|---|
> | **Request/response** | **全部功能在一个 controller** 里，例如 Posts 的 `PostsController` |
> | **Event-driven** | 拆成**读 controller**（`com.corneliadavis.cloudnative.posts`）与**写 controller**（`com.corneliadavis.cloudnative.posts.write`），并给所有**变更状态**的操作加上事件投递 |

> [!warning] 作者的诚实
> `Truth be told, in this simple example—the Posts and Connections services—that separation has little value.`
> 但**只要服务稍微复杂一点**，读写分离就能带来**对服务设计更强的掌控力**。

**MVC 类比 + 联网汽车例子（图 4-16，p104）**

> [!note] MVC 的角度
> 你熟悉的 **Model-View-Controller** 里，**controller（即服务端的业务逻辑，这就是为什么作者的那么多类都叫 `...Controller`）** 是**针对一个 model 操作的**。
> - **单个 controller** ⟹ **读操作与写操作共用同一个 model**；
> - **拆成两个 controller** ⟹ **各自可以有自己的 model**。`This can be powerful.`

| | **Write model** | **Read model** |
|---|---|---|
| 联网汽车 Car-trip service | **Timestamp、Latitude、Longitude**（传感器**每秒**上报） | **Start timestamp、End timestamp、Speed**（派生数据：例如要分析某段行程中**速度 > 50 mph** 的片段） |

> [!note] 派生数据的含义
> **速度数据并不是由写 controller 直接提供的**，但它显然**可以从被上报的数据算出来** ⟹ 「生成这些派生数据」就是该服务业务逻辑的一部分。
> ⟹ **读侧 model 与写侧 model 不同**：有些字段两边都有，有些字段**只在一边有意义**。

> [!note] CQRS 的定义
> **把「写逻辑（commands）」与「读逻辑（queries）」分开**，这正是 **Command Query Responsibility Segregation（**CQRS**）** 的根。
> **`At its core, CQRS is just about separating those two concerns.`**（CQRS 的核心就只是把这两个关注点分开。）
>
> 收益（4.4 列了两条）：
> 1. **更优雅、更易理解易维护的代码**，并且**大幅减少 bug 可以滋生的表面积**；
> 2. 在事件驱动实现里开始出现的那些好处（见下）。

**⟹ Connections' Posts 处体现的最大差别（p104-105）**

| | Request/response | Event-driven |
|---|---|---|
| Query 实现 | `com.corneliadavis.cloudnative.connectionsposts`（做组合的地方） | 同包名，但**极大简化 —— 所有聚合逻辑都消失了** |
| Command 实现 | **根本没有**（因为该服务**完全无状态**，结果只是另两个服务数据的聚合） | `com.corneliadavis.cloudnative.connectionsposts.eventhandlers` 里的**事件处理器**处理 user / connection / post 的变化 |
| ⟹ 聚合逻辑在哪 | 在 query 侧（`NewFromConnectionsController`） | 以**完全不同的形态**出现在 **command controller**（事件处理器）里 |

> [!note] CQRS 带来的协议自由度（p105）
> 当前实现里，**command 侧的事件处理器和 query 侧一样也是 HTTP endpoint**；但**把 query 与 command 处理分离，最终允许两侧使用不同的协议**：
> - **Query 侧**：对本例里的 Web app 来说，**REST over HTTP 是理想的**；
> - **Command 侧**：**异步的、甚至 **FaaS**（function-as-a-service）** 实现可能更好。
> - 📌 **FaaS 定义**：`spins up compute for a bit of logic, such as updating a record in a database, on demand and is well suited for event-driven designs.`（按需为「一小段逻辑」拉起计算资源，很适合事件驱动设计。）
> - 📌 作者的彩蛋：**代码仓库里的 `cloudnative-eventlog` 模块**里，Connections' Posts 的事件处理器**已经用另一种方式替换掉了这里这个基于 HTTP 的实现**（先剧透，第 12 章揭晓）。

> [!tip] 最后一个观察：别把 CQRS 与事件驱动混为一谈
> `I've found that CQRS is often conflated with event-driven systems. If the software is using an event-driven approach, then CQRS patterns may be employed, but otherwise CQRS isn't really considered.`
> ⟹ 作者的态度：**请你独立于事件驱动系统来考虑 CQRS**。
> 是的，**二者互补、合用威力很大**；但**「命令逻辑与查询逻辑的分离」同样适用于并非事件驱动的设计**。

### 4.5 Different styles, similar challenges（p105）

> [!abstract] 4.5 的核心：**happy path 上，两种风格等价**
> `These two implementations yield exactly the same outcome—**on the happy path**.`
> ⟹ 选用请求/响应还是事件驱动，**在下列条件全部成立时是随意的（arbitrary）**：
> 1. **没有网络分区**把某个微服务与另一个切断；
> 2. 生成「我关注的那些人」的列表时**没有非预期的延迟**；
> 3. 我的服务所在的**所有容器都保持稳定的 IP 地址**；
> 4. **我永远不需要轮换凭证或证书**。
>
> ⟹ 但正是这些（以及更多）构成了**云的特征**。云原生软件要（并且必须）在的yield 出所需结果的情景包括：
> - **网络不稳定**；
> - 某些组件**突然变慢**；
> - **主机与可用区（AZ）消失**；
> - **请求量突然增加一个数量级**。

> [!warning] 作者的平衡立场
> `I'm not suggesting that one is always more suitable than the other.` —— **两者都是有效、适用的方式**。你要做的是**在正确的时机应用正确的模式**。

**两类 pattern：通用的 vs. 依协议而异的**

| 类别 | 例子 |
|---|---|
| **无论协议都必须应用的模式**（p106） | • 为应对请求量的峰谷 ⟹ 设计成通过**增删服务实例**来扩缩容量；<br>• **多实例本身带来弹性**，尤其是当它们**跨故障域（AZ）分布**时；<br>• 需要给可能**数百个**实例应用新配置 ⟹ 需要某种**配置服务**来应对高度分布的部署 |
| **依协议而异的模式**（p106-107） | 见下表 |

> [!info] 建议复习原书图表：第 107 页 - 图 4-17
> 一句话概括：上图请求/响应侧，Microservice client ⟵Retry⟶ Microservice；下图事件驱动侧，Microservice event producer ⟶ **Event store** ⟶ Microservice event consumer；
> 核心结论是**同一个「网络分区」 hazard，两种协议用不同的关键模式来补偿：一个是 retry，一个是 event store（消息系统）**。

| | Request/response | Event-driven |
|---|---|---|
| 协议性质 | 同步 | **天然异步** |
| 补偿机制 | **Retry（重试）**：`a client making a request to a service over the network will try again if a request they've made fails to yield any results`；<br>**它是用来「抹平网络打嗝」的**，让调用协议保持同步 | 用**消息系统**（作者点名 **[[RabbitMQ]]** 或 **Apache Kafka**）**在网络分区期间把事件兜住（hold onto events）**；服务实现相应协议，例如**一个持续检查事件存储中有没有感兴趣的新事件的控制回路（control loop）** |
| 在本例中 | 当前 Connections' Posts 实现**如果连不上 Connections 或 Posts，就会直接失败** | 用来**替代**「Posts 直接 HTTP POST 给 Connections' Posts 事件处理器」的那种紧耦合 |

> [!note] 本章收束（p106）
> `Choosing one of the invocation styles over the other isn't, on its own, a solution. **That choice, along with the patterns that complement them, is.**`
> ⟹ **单靠选一个 invocation style 本身不是解决方案**；**这个选择 + 与之配套的那些模式，才是。**

### Summary（p107）

> [!abstract] 第 4 章总结（原书 7 条）
> 1. **请求/响应与事件驱动这两种方式都被用来连接构成云原生软件的各个组件。**
> 2. **一个微服务可以同时实现请求/响应与事件处理两种协议。**
> 3. **在理想、稳定的环境下**，用一种方式实现的软件**可以产出与另一种方式完全相同的结果**。
> 4. **但在云环境里**（解决方案是一个分布式系统、环境持续变化），**结果可能差异巨大**。
> 5. **有些架构模式对请求/响应与事件驱动两种风格的云原生软件一视同仁地适用。**
> 6. **但有些模式只服务于其中一种调用协议。**
> 7. **CQRS 在事件驱动系统中扮演重要角色。**

> [!question] 第 4 章自测
> 1. 作者说她不用 GoF 那种写法，改用哪种？完整的叙事结构是什么？
> 2. 「假松耦合（illusion of loose coupling）」是怎么产生的？作者给的两个警戒词是什么？
> 3. 为什么说命令式编程会驱使你以请求/响应方式思考？4 步推论？
> 4. Netflix 首页那个算术：99.999% × 100 个依赖 ⟹ 根部多少？由此的年度停机与金额？该组数据有什么内部不一致？
> 5. 事件驱动的「fire and forget」定义？图 4-2 的两个关键观察？
> 6. 请求/响应版的 6 步流程？以及「隐藏的第 4 个请求/响应实例」是什么？
> 7. 三个 JAR 打包成一个的「反模式」会带来什么后果？作者为什么还这么做？
> 8. 事件驱动版 `getByUsername` 为什么能只靠一次数据库查询？
> 9. Listing 4.2 / 4.3 各自在哪一步改变了系统的解耦程度？包名不一致在哪两处？
> 10. 「You got me!」这段作者承认了什么？脆在哪里？
> 11. CQRS 的核心定义？联网汽车那张图里 read/write model 各含哪些字段？
> 12. Connections' Posts 在两种实现下，query 与 command 分别发生了什么变化？
> 13. CQRS 与事件驱动的关系为什么不应被混淆？
> 14. 4.5 列出的「happy path 四条件」是什么？
> 15. 通用型模式 vs 依协议而异的模式各举 3 例；event store 用哪个消息系统实现？
> 16. 本章最后一句（选择风格本身不是解，什么才是）？

---

## 第 5 章 App redundancy: Scale-out and statelessness（p108）

> [!abstract] 第 5 章主线：**冗余是本色，scale-out 是手段**
> 标题说的是 **Scale-out**，但作者开篇就纠正：**这真的不只是「扩缩容」的问题**。促成「大概可以算云原生软件核心信条（core tenet）的那一件事」的理由有很多：**冗余**。
> ⟹ 无论你的应用组件是 micro 还是 macro，无论它是通过环境变量配置还是把配置烘进 property 文件，无论它是否完整实现了回退行为 —— **容忍变化（change tolerance）的一个关键是：不存在单点故障。`Apps always have multiple instances deployed.`**
>
> 而这就带来本章要解决的核心矛盾：
> - 既然**任意一个实例都能满足一次请求**（稍后你会明白为什么这至关重要），你就**必须让这些多实例表现得像一个单一的逻辑实体**；
> - 图 5-1：**给定相同的输入，无论该 app 有 1 个、2 个还是 100 个实例，某个 app 实例产出的结果都必须相同。**

> [!warning] 难点：每个实例的「上下文」各不相同（p109）
> 一次调用的输入（作者特地声明：**此处不暗示任何特定的调用模式 —— 可以是请求/响应，也可以是事件驱动**）并不是唯一影响结果的因素。此外还有：
> | 影响因子 | 说明 | 由哪一章解决 |
> |---|---|---|
> | **System environment（系统环境）** | 每个实例跑在**自己的容器**里 —— 这里的容器**可以是 JVM、一台 host（虚机或物理机）、或一个 Docker（或类似）容器** —— 该上下文里的**环境值**会影响 app 的执行 | 第 6 章 |
> | **Application configuration（应用配置）** | 应用配置值也会被提供给每个实例 | 第 6 章 |
> | **Request history（请求历史）** | 用户与该 app 的**交互历史**对结果有显著影响 | **第 5 章（本章）** |
>
> 图 5-2 把这些上下文包在 app 实例外围，展示「保持对等的难」。

**本章覆盖要点（chapter covers）**
1. Scale-out 是云原生 app 的中心信条
2. 有状态 app 在云原生软件里的陷阱
3. 一个 app「无状态」到底意味着什么
4. 有状态服务（stateful services），以及无状态 app 如何使用它们
5. **为什么不该用 sticky sessions**

> [!tip] 本章的行进路线（p109-110 明示）
> 1. 先讲**多实例部署的好处** ⟹ 立刻看它与**有状态 app** 相撞会发生什么；
> 2. 在第 4 章那个 cookbook 例子上做：**把单体拆成可独立部署与管理的微服务**；
> 3. **往其中一个微服务里引入本地状态** —— 具体地说是**存放认证 token**（chapter 1 图 1-9 里那个 Auth Token service 就是它的对照）；作者承认 **sticky sessions 是处理这类会话状态的常见做法，但在云里是个坏主意**，并解释为什么；
> 4. 引入 **stateful service** 这一「专门被设计来处理状态复杂性的特殊服务」；
> 5. 最后展示**如何把你软件里「有状态的部分」与「无状态的部分」分开**。

### 5.1 Cloud-native apps have many instances deployed（p110）

> [!note] 水平扩展 vs 垂直扩展
> 云里应对请求量变化的通行模型是**水平扩展（scale horizontally）**：**不是给单个实例加/减容量（垂直扩展 vertical scaling）**，而是通过**增加/移除 app 实例**来处理增减的请求量。
>
> 作者先承认「实例当然可以被分配大量算力」：
> - **GCP** 提供**内存 1.5 TB** 的机器类型；
> - **AWS** 提供接近 **2 TB** 的机器类型。
>
> 但**改变一台运行中的应用所在机器的规格是一件大事**：
> | 步骤 | 问题 |
> |---|---|
> | 你估出 16 GB 内存够用 | 一段时间内运行良好 |
> | 请求量上来了，想扩容 | **在 AWS / Azure / GCP 里，没有办法修改一台运行中主机的机器类型** |
> | 于是你得…… | 新建一台 **32 GB** 的机器（**哪怕你只需要 ~20 GB，因为没有 20 GB 这一档机器类型**）⟹ 部署 app ⟹ 再想办法**把用户以尽量小的中断迁过去** |

> [!info] 对比：scale-out 的做法
> | | 垂直扩展思路 | **水平扩展（scale-out）思路** |
> |---|---|---|
> | 起点 | 1 个 16 GB 实例 | **4 个 4 GB 实例** |
> | 扩容动作 | 换机器、迁用户 | **再申请第 5 个实例**，通过（例如）**向动态路由器注册**使其可用 |
> | 结果 | 更高配置的一台 | **合计 20 GB**，且可能只多加了 4 GB |
> | 评价 | 昂贵、中断大 | **①对资源消费有更细粒度（finer-grained）的控制；②实现更大规模的「机制」容易得多** |

> [!note] 多实例的四类收益（p110-111）
> | 收益 | 说明 |
> |---|---|
> | **灵活伸缩** | 见上 |
> | **高可用 / 可靠性（high availability, reliability）** | 回到图 1-2 / 1-3：**正是多实例让 Netflix 在 AWS 基础设施故障时依然可用**。⟹ `if you deploy your app as a singleton, it's a **single point of failure**` |
> | **运维效率（operational efficiency）** | apps 越来越多跑在「在裸计算/存储/网络之上还提供一组服务」的平台上：**应用团队不再必须自己提供操作系统**，只需把代码交给平台，平台会建立运行时环境并部署 app。<br>⟹ 若平台（从 app 视角看，它属于基础设施）**要升级 OS，理想情况下 app 应全程保持运行**。<br>⟹ **给某台 host 升 OS 时，跑在其上的工作负载必须停机**；但只要你在**其它 host 上有别的实例**（回顾第 3 章的应用实例分布），**你就可以一台一台轮流滚动（roll through）** ⟹ **一个实例下线时，其它实例仍在服务流量** |
> | **整体资源利用效率** | 「app 横向 + 微服务化的软件架构」⟹ **不同组件可以各自按需扩缩**：Posts API 被远比示例里更多的客户端调用 ⟹ 部署大量实例扛大流量；Connections API 变更频率低 ⟹ 用较少实例处理小得多的流量（图 5-3） |

> [!info] 建议复习原书图表：第 111 页 - 图 5-3
> 一句话概括：Abundant Sunshine 三个服务的不同实例数——Posts service（**写量一般、读量巨大**：除本图 API 外还要服务移动 app、外部新闻聚合器、网络爬虫等）实例最多；Connections service（注册与关注变更频率较低）中等，但「某用户突然爆红、几百万人开始关注」时可轻易扩容；Connections' Posts service 主要**只服务这一个 Web UI**，所以它的多实例**是为弹性而不是为容量**；
> 核心结论是**多实例的价值不止「扛量」，还包括「扛失效」**——「读写比与变更频率」直接决定了每个组件该有多少实例。

### 5.2 Stateful apps in the cloud（p112）

> [!abstract] 5.2 的入手点
> 从**上一章那个请求/响应风格的应用**开始。**它极为有状态** —— 它甚至**把所有 app 数据（users、connections、posts）都存在一个内存数据库里**；而且**它是单体**：三个服务同属一个项目、最终编译进同一个 JAR。
> ⟹ **这两件事都要修。**

```bash
git clone https://github.com/cdavisafc/cloudnative-abundantsunshine.git
git checkout statelessness/0.0.1
cd cloudnative-statelessness
```

#### 5.2.1 Decomposing the monolith and binding to the database（p112）

> [!note] 拆分后的结构
> `cloudnative-statelessness` 目录现在**只有一个 `pom.xml`** 和**三个微服务各自的子目录/子模块**：
> - `cloudnative-posts`、`cloudnative-connections`：**完全独立**，各自**对其它微服务没有任何依赖**；
> - `cloudnative-connectionsposts`：基本也与前两者解耦，**唯一能看出依赖的痕迹**在 `application.properties` 里：

```properties
management.endpoints.web.exposure.include=*
connectionpostscontroller.connectionsUrl=http://localhost:8082/connections/
connectionpostscontroller.postsUrl=http://localhost:8081/posts?userIds=
connectionpostscontroller.usersUrl=http://localhost:8082/users/
INSTANCE_IP=127.0.0.1
INSTANCE_PORT=8080
```

> [!warning] 作者提前埋的伏笔
> `Note that configuring these URLs into the application.properties file is a **cloud antipattern** and will be corrected in the **next chapter**.`
> ⟹ 把 URL 写进 property 文件这件事，**第 6 章会修掉**。

**从内存 H2 ⟹ MySQL（p113）**

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
</dependency>
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>
```

> [!note] 双数据源的切换规则
> - H2 依赖**原先就有**，**保留它主要是为了测试**；
> - **`如果启动时提供了 MySQL URL，Spring Boot JPA 会实例化并配置 MySQL 客户端；否则就用 H2。`**

**工具清单（新添两个）**：Maven、Git、Java 1.8、**Docker**、**某种 MySQL 客户端（如 mysql CLI）**、**某种 Redis 客户端（如 redis-cli）**。

**本地跑起来（p114）**

```bash
# 1) 构建（为每个模块在 target 下生成 JAR）
mvn clean install

# 2) 起 MySQL（Docker）
docker run --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password \
 -d mysql:5.7.22

# 3) 建库
mysql -h 127.0.0.1 -P 3306 -u root –p
mysql> create database cookbook;

# 4) 在三个终端里分别跑三个 JAR（Spring Boot 默认是 Tomcat，各占不同端口）
java -Dserver.port=8081 \
-Dspring.datasource.url=jdbc:mysql://localhost:3306/cookbook \
-jar cloudnative-posts/target/cloudnative-posts-0.0.1-SNAPSHOT.jar

java -Dserver.port=8082 \
-Dspring.datasource.url=jdbc:mysql://localhost:3306/cookbook \
-jar cloudnative-connections/target/ \
➥ cloudnative-connections-0.0.1-SNAPSHOT.jar

java -jar cloudnative-connectionposts/target/ \
➥ cloudnative-connectionposts-0.0.1-SNAPSHOT.jar

# 5) 验证（每个微服务各调一次）
curl localhost:8081/posts
curl localhost:8082/users
curl localhost:8082/connections
curl localhost:8080/connectionsposts/cdavisafc
```

> [!note] 「アプリケーションは plural」这一点本身就是第一个收获（p114）
> `Now you're ready to run the apps—**plural**. That, right there, is the first point`
> ⟹ 因为把软件拆成了三个独立的微服务，你就**必须跑三个不同的 JAR 文件**；而且每个都必须跑在不同端口上。

> [!note] 关键转折（p115）
> 现在你**已经能实现图 5-3 那种部署拓扑**（不同 app 各自扩缩）。
> 但你的当前部署「相当不云（rather noncloud）」：全在本地、**每个 app 只有一个实例**、**配置被嵌在 JAR 里**（经由 application.properties）。
> **然而 —— 这些 app 是无状态的。`You could stop and start any of the app instances without data loss.`**
>
> ⟹ 作者坦白：她**偷偷夹带了（snuck in）**「让 app 无状态」的那个模式的实现 —— **把状态移到一个外部存储里**。之所以没强调，是因为**连一个外部数据库这件事对你太熟悉了，反而会让人丢掉她想讲的无状态要点**。
> ⟹ 所以为了让大家真正学会 statelessness，她要**把状态重新引入其中一个微服务** —— 一种**如果你不小心就会被塞进设计里**的状态。
>
> > [!note] NOTE（p115）
> > **A common way for state to creep in is through **session state** （会话状态是状态悄悄爬进来的常见途径。）**

#### 5.2.2 Poorly handling session state（p115）

> [!note] 需求变更
> 到目前为止，任何客户端只要在 query string 里给一个 username，**就能无阻碍地取到任何人follow 的那些人的帖子**。
> 现在要变成：**Max 只能取「他关注的人」的帖子，Glen 只能取「他关注的人」的帖子** ⟹ 客户端必须先**认证**。
>
> ```bash
> git checkout statelessness/0.0.2
> ```

**实现：LoginController（Listing 5.1，p116）**

```java
package com.corneliadavis.cloudnative.connectionsposts;
import ...
@RestController
public class LoginController {
    @RequestMapping(value="/login", method = RequestMethod.POST)
    public void whoareyou(
        @RequestParam(value="username", required=false) String username, 
        HttpServletResponse response) {
        if (username == null)
            response.setStatus(400);
        else {
            UUID uuid = UUID.randomUUID();
            String userToken = uuid.toString();
            CloudnativeApplication.validTokens.put(userToken, username);
            response.addCookie(new Cookie("userToken", userToken));
        }
    }
}
```

**token 的「存储」—— 一个内存 HashMap（Listing 5.2）**

```java
public class CloudnativeApplication {
    public static Map<String, String> validTokens 
         = new HashMap<String, String>();
    public static void main(String[] args) {
         SpringApplication.run(CloudnativeApplication.class, args); 
    }
}
```

**改后的查询入口：从 cookie 取 token（Listing 5.3，p117）**

```java
    @RequestMapping(method = RequestMethod.GET, value="/connectionsposts")
    public Iterable<PostSummary> getByUsername(
        @CookieValue(value = "userToken", required=false) String token, 
        HttpServletResponse response) {
        if (token == null)
            response.setStatus(401);
        else {
            String username = 
                CloudnativeApplication.validTokens.get(token);
            if (username == null)
                response.setStatus(401);
            else {
                // code to obtain connections and relevant posts
                return postSummaries;
            }
        }
        return null;
    }
```

> [!warning] 原文文件名不一致（标注）
> 5.2.2 正文（p117）说这段代码来自 **`ConnectionsPosts.java`** 文件，而 Listing 5.3 的标题却写 **`ConnectionsPostsController.java`**。笔记按原文如实记录。

**验证（p118）**

```bash
# 没登录就访问
$ curl -i localhost:8080/connectionsposts
HTTP/1.1 401
X-Application-Context: application
Content-Length: 0
Date: Mon, 27 Nov 2018 03:42:07 GMT

# 登录（用预置样例数据里的用户名）
$ curl -X POST -i -c cookie localhost:8080/login?username=cdavisafc
HTTP/1.1 200
Set-Cookie: userToken=f8dfd8e2-9e8b-4a77-98e9-49aaed30c218

# 带 cookie 访问（返回预期结果）
$ curl -b cookie localhost:8080/connectionsposts | jp -
[
  { "date": "2019-02-01T19:09:41.000+0000", "usersname": "Max",  "title": "Chicken Pho" },
  { "date": "2019-02-01T19:09:41.000+0000", "usersname": "Glen", "title": "French Press Lattes" }
]
```
📌 `jp -` 应为某个 JSON 美化工具（可能是排版/OCR 产物），笔记按原文保留。

> [!note] 作者的现实主义辩护（p118，很重要的一段）
> `Lest you think this example is contrived—**a hash map in my main Spring Boot app**—I assure you it's **quite representative of a pattern commonly found in apps today**`
> - 她在 Pivotal 的工作之一是把一个新产品带向市场：**Pivotal Cloud Cache**；期间与大量开发者/架构师聊「如何有效处理**许多 app 正在使用的 HTTP session state**」；
> - 为了让代码尽量简单，她这里**没有直接使用 HTTP 的那些接口**，但**基本结构（basic structure）是一样的**。

> [!warning] 实验一：重启（cycling）Connections' Posts（p119）
> 真实场景里 cycling 可能因为 app 崩溃，但**更可能的**原因是：**正在部署 app 的新版本**，或**基础设施发生变化导致 app 在一个被刷新的基础设施上下文中被重建**。
> 模拟方式：在窗口里 Ctrl-C 停掉 app，再重跑 java 命令。
> ```bash
> $ curl –i -b cookie localhost:8080/connectionsposts
> HTTP/1.1 401
> ```
> ⟹ 你我都清楚原因：**token 存在内存里，重启就全丢**。
> ⟹ **但作者希望你领悟的是：你已经不能再指望「这种 app cycling 不会发生」。`Change is the rule, not the exception.`**

> [!note] 实验二：多实例（引出平台，p119）
> 一旦你有了多个实例，**你就需要一个负载均衡器**在它们之间路由。
> - 你可以自己架个 **nginx** 把所有实例配进去；
> - **但这正是云平台替你做的事** ⟹ 作者顺势引入 **Kubernetes**：「它有一个易于使用、可在本地部署的版本，正好适合我想演示的东西；社区活跃；而且 Kubernetes 是一项目 awesome technology，我很喜欢跟它打交道」。
> - 如果你熟悉并可访问 **Cloud Foundry、Heroku、Docker、OpenShift** 或其它平台，「by all means, run these experiments there」。

##### INTRODUCING A CLOUD-NATIVE PLATFORM（p119-122）

> [!note] Kubernetes 在这一幕扮演什么
> - Kubernetes 是**运行应用的平台**：可以**部署、监控、扩缩**你的 app；
> - **它带来了本书前面讲到过的那种健康监控与自动纠偏**：`when app instances are lost for any reason, **Kubernetes will launch new instances to replace them**`；
> - ⟹ 再次点题：**云原生平台会提供、甚至实现对本书中许多模式的支持。**
> - **前置条件**：要跑在 Kubernetes 上，**应用必须容器化** —— 你必须有**包含你的 app 的 Docker image（或类似物）**。
>
> | 工具 | 说明 |
> |---|---|
> | **Minikube**（https://github.com/kubernetes/minikube） | 开源 Kubernetes 的一个发行版，**单节点**，用于在你自己的工作站上快速起步；**生产环境的 Kubernetes 一定是多节点分布式系统**（而且很可能跨 AZ） |
> | **kubectl**（https://kubernetes.io/docs/tasks/tools/install-kubectl/） | Kubernetes CLI，装 Minikube 之前应先装它 |
> | **VirtualBox** | 列出的前置条件之一 |

> [!info] 建议复习原书图表：第 120 页 - 图 5-5
> 一句话概括：四个组件都进 Kubernetes —— MySQL 作为 **Docker image**（取自发布到 Docker Hub 的官方 MySQL 镜像）跑在一个 pod 里；三个微服务从 **Docker Hub** 上的镜像部署（镜像是先跑 Maven 打 JAR、再跑 docker build 生成，然后上传）；
> 核心结论是**这张图用「平台视角」重画了图 5-3 的拓扑**——同一个逻辑架构，此时的差别是「部署到云里」而非「跑在本地」，而**此刻每个 app 仍只有单实例**。

**部署步骤（p121-124，全部命令留档）**

```bash
# ① 部署 MySQL
kubectl create -f mysql-deployment.yaml
kubectl get all
# NAME                         READY   STATUS    RESTARTS   AGE
# pod/mysql-75d7b44cd6-dbnvp   1/1     Running   0          30s
# service/kubernetes ClusterIP 10.96.0.1    <none>     443/TCP          14d
# service/mysql-svc  NodePort  10.97.144.19 <none>     3306:32591/TCP   6h14m
# deployment.apps/mysql   1/1     1            1           30s
# replicaset.apps/mysql-75d7b44cd6-dbnvp ...

# ② 在集群里建库
minikube service mysql –url
mysql -h $(minikube service mysql-svc --format "{{.IP}}") \
  -P $(minikube service mysql-svc --format "{{.Port}}") -u root -p
mysql> create database cookbook;
# Query OK, 1 row affected (0.00 sec)

# ③ 获取 JDBC URL 并写进两个服务的 deployment manifest
minikube service mysql-svc --format "jdbc:mysql://{{.IP}}:{{.Port}}/cookbook"
# → jdbc:mysql://192.168.99.100:32713/cookbook
# 把 <insert jdbc url here> 替换为上述 URL，最终形如：
#   - name: SPRING_APPLICATION_JSON
#     value: '{"spring":{"datasource":{"url":
#      "jdbc:mysql://192.168.99.100:32713/cookbook"}}}'

kubectl create -f cookbook-deployment-connections.yaml
kubectl create -f cookbook-deployment-posts.yaml

# ④ 验证两个服务
curl $(minikube service --url connections-svc)/connections
# [{"id": 4, "follower": 2, "followed": 1}, {"id": 5, "follower": 1, "followed": 2}, {"id": 6, "follower": 1, "followed": 3}]
curl $(minikube service --url posts-svc)/posts
# id 7 Chicken Pho(userId 2) / id 8 Whole Orange Cake(userId 1)
# id 9 German Dumplings (Kloesse)(userId 1) / id 10 French Press Lattes(userId 3)

# ⑤ 部署 Connections' Posts（它不直连 DB，而是调用前两者）
minikube service posts-svc       --format "http://{{.IP}}:{{.Port}}/posts?userIds=" --url
minikube service connections-svc --format "http://{{.IP}}:{{.Port}}/connections/" --url
minikube service connections-svc --format "http://{{.IP}}:{{.Port}}/users/" --url
# 写进 cookbook-deployment-connectionsposts-stateful.yaml：
#   - name: CONNECTIONPOSTSCONTROLLER_POSTSURL
#     value: "http://192.168.99.100:31040/posts?userIds="
#   - name: CONNECTIONPOSTSCONTROLLER_CONNECTIONSURL
#     value: "http://192.168.99.100:30494/connections/"
#   - name: CONNECTIONPOSTSCONTROLLER_USERSURL
#     value: "http://192.168.99.100:30494/users/"
kubectl create -f cookbook-deployment-connectionsposts-stateful.yaml

# ⑥ 测试
curl -i $(minikube service --url connectionsposts-svc)/connectionsposts
curl -X POST -i -c cookie \
$(minikube service --url connectionsposts-svc)/login?username=cdavisafc
curl -i -b cookie \
$(minikube service --url connectionsposts-svc)/connectionsposts
```

> [!note] 阅读 `kubectl get all` 输出需要的三个概念
> - **pod**：**Docker images 跑在 pods 里**；MySQL 的 deployment 就是在 pod 里把 app 跑起来；
> - **service**：访问入口（例如 `service/mysql-svc NodePort 10.97.144.19 <none> 3306:32591/TCP`）；
> - **replicaset**：**指示某个特定工作负载应该跑多少个副本**。

> [!tip] 作者的安抚（p124 侧栏）
> **"I PROMISE THIS WILL GET BETTER SOON."** —— 我知道这一通手搓配置让你抓狂，别怕，**下一章就讲应用配置**，用了正确实践之后，这些苦差事里有一部分会被消掉。

> [!warning] 实验：扩到两个实例（p125）
> ```bash
> kubectl scale --replicas=2 deploy/connectionsposts
> ```
> `kubectl get all` 显示：
> - 出现**第二个 connectionsposts pod**；
> - 但 **`connectionsposts-svc` 这个 service 仍然只有一个** ⟹ **这个单一 service 现在会在两个实例之间做负载均衡**；
> - deployment 与 replication controller 都显示**期望始终有 2 个实例**。

> [!warning] 侧栏：**Don't do this in production!**（p125，必记）
> **在命令行里敲一条命令来配第二个实例，这件事在生产环境永远不该做。**
> `As soon as you've done so, you've **created a snowflake**, a software topology that isn't recorded anywhere.`
> - 你最初部署用的 **deployment manifest** 记录了初始拓扑（多半也是你预期在生产中跑的东西），**但现实已经与记录分岔（diverged）**；
> - **只要有人手工修改了运行中的系统，该系统就不再能从「被记录与被管控的那些制品」中复现。**
> - ⟹ **正确做法**：**修改 deployment manifest ⟹ 签入控制系统 ⟹ 应用到云环境**。Kubernetes 支持这一点：**kubectl apply 是更新一个运行中的系统，而不是用命令产出一个新系统**。作者这里走捷径只是为了简单。

> [!note] 侧栏：Kubernetes 需要你自己构建 Docker 镜像（p126）
> 要把 app 部署到 Kubernetes，**它们必须容器化**，构建过程略繁：要知道 JAR → `docker build` → push 到镜像仓库 → 更新 deployment manifest 指向这些镜像 → 再部署。作者把 Dockerfile 也提供了，但为简洁，**manifest 直接指向她已经生成并上传到自己 Docker Hub 仓库的镜像**。命令留档：
> ```bash
> # Build source:
> mvn clean install
> # Create Docker images:
> docker build --build-arg \
> jar_file=cloudnative-connectionposts/target\
> /cloudnative-connectionsposts-0.0.1-SNAPSHOT.jar \
> -t cdavisafc/cloudnative-statelessness-connectionsposts-stateful .
> docker build --build-arg \
> jar_file=cloudnative-connections/target\
> /cloudnative-connections-0.0.1-SNAPSHOT.jar \
> -t cdavisafc/cloudnative-statelessness-connections . 
> docker build --build-arg \
> jar_file=cloudnative-posts/target/cloudnative-posts-0.0.1-SNAPSHOT.jar \
> -t cdavisafc/cloudnative-statelessness-posts . 
> # Upload to Docker hub:
> docker push cdavisafc/cloudnative-statelessness-connectionposts-stateful
> docker push cdavisafc/cloudnative-statelessness-connections
> docker push cdavisafc/cloudnative-statelessness-posts
> ```

> [!warning] 关键实验结论：两实例 + 本地 token = 时好时坏（p126）
> 两个终端各 `kubectl logs -f` 盯着两个 pod，反复执行那条带 cookie 的 curl：
> - 若 LB 路由到**第一个实例** ⟹ 日志有活动、**结果正常返回**；
> - 若路由到**第二个实例** ⟹ 该实例日志显示「有人用无效 token 访问」、**返回 401**。
> ⟹ **但当然，token 是有效的；问题在于第二个实例不知道这个有效 token。**
> ⟹ **糟糕的用户体验**：有时返回数据、有时报未认证；用户抓挠头想「我不是已经登录了吗？」，刷新一下可能就好了，但下一个请求又报未认证。

> [!info] 建议复习原书图表：第 127 页 - 图 5-6 / 5-7、第 128 页 - 图 5-8
> 图 5-6：**期望行为** —— 一个逻辑 app 依次服务 UserA Login → UserB Login → UserB Get Data → UserC Login → UserA Get Data → UserC Get Data；因为每个用户取数据前都登录了，你预期每次 Get Data 都成功。
> 图 5-7：**现实** —— 把同一串请求按同样时序分给两个实例，立刻看出：**如果 app 只看本地请求，功能就被破坏了。**
> 图 5-8：具体到本例 —— 浏览器登录拿到 token=123，两个实例里只有 instance 1 生成并存了这个 token，**instance 2 收到同样的 token=123 时返回 401 Unauthenticated**。
> 核心结论：**图 5-7 是「同输入必须同结果」这条原则被打破的根因可视化**——多实例把一个逻辑实体撕成了「各怀心事」的两份。

---

### 5.3 HTTP sessions and sticky sessions（p129）

> [!abstract] 5.3 定位：先摆一个「广泛使用但在云里不合适」的伪解
> 该怎么解决这个问题？先来看一种**今天使用相当广泛、但在云的场景中并不合适**的「解法」—— **sticky sessions**（会话粘滞）。稍后作者会给出云原生正解。
>
> ⟹ 作者的自我设问：`What about sticky sessions? For almost as long as we've been using load balancers to distribute requests across multiple instances of applications—**and this is far longer than those apps have been designed in a cloud-native manner**—we've been using sticky sessions. Why can't we continue to use those to deal with stateful services?`

**机制（图 5-9，p129）**

| 步骤 | 发生了什么 |
|---|---|
| 1 | app 在**对用户首次请求的响应**里放进一个 **session ID** —— 「可以说是那个用户的一个指纹（a fingerprint for that user）」 |
| 2 | 该 session ID（**通常通过 cookie**）在**后续所有请求**里被带上 |
| 3 | ⟹ 这让负载均衡器**能跟踪与某个 app 交互的单个用户** |
| 4 | 负载均衡器（**决定把某次请求发到哪里的那一方**）会**记住最初访问的是哪个实例**，然后 **`will do its best to route all requests carrying that session ID to the same app instance`** |
| 5 | ⟹ 若那个实例持有本地状态，被持续路由过来的请求就都能用到那份本地状态 |

> [!info] 建议复习原书图表：第 129 页 - 图 5-9
> 一句话概括：浏览器登录得到 `token=123; jSessionId=456`，LB 记录 `jSessionId=456 → App Instance 1`，后续请求用 `lookup_instance(jSessionId)` 查得同一实例并转发；
> 核心结论是**sticky session 把「负载均衡」变成了「会话级路由」**——它让路由器不再是纯粹的负载均衡器，而必须持有「用户 ⟶ 实例」的映射表。

> [!warning] 致命的三字词：「do its best」（p130）
> `Did you catch the part about "**do its best**"?`
> **尽管它尽了最大努力，路由器也可能无法把请求发到「正确」的那个实例** —— 那个实例可能**已经消失**，或者因为**网络异常而不可达**。
>
> | 图 5-10 里 app instance 1 不可达的原因（原书列举） |
> |---|
> | 网络中发生了 disruptions（中断） |
> | app 自己崩了 |
> | 运行该实例的 host 崩了 |
> | 该 host 正在被升级 |
> | etc. |
>
> ⟹ 于是路由器把请求发给另一个实例 ⟹ 那个实例**没有 instance 1 曾有过的本地状态** ⟹ **用户又一次体验到前面演示过的那种糟糕行为（UNAUTHORIZED）**。

> [!note] 作者如何反驳开发者常为 sticky sessions 辩护的两个理由（p131）
> 开发者长期为 sticky sessions 辩护说：**「实例消失、网络中断这类异常很罕见；即便发生，用户体验差一点虽然不理想，但还能接受。」**
> 作者说这是 **a poor argument**，有两条理由：
> 1. **app 实例被回收（recycling）越来越常见** —— 原因是**基础设施发生了非预期的或有意的变更**；
> 2. **实现一个更好的东西并不难** —— 即：**把会话状态持久化到一个连着的 backing store** —— 而且这种做法**还带来许多其它好处**。

---

### 5.4 Stateful services and stateless apps（p131）

> [!abstract] 5.4 的正解
> 正解就写在章标题里：**make apps stateless**。
> 之所以选 **user authentication** 做例子：作者说这是她**最常看到糟糕解法**的领域。
> ⟹ 为 sticky sessions 开脱的经典理由是「我们不能让用户每次请求都带上凭证」。
> **`Although that argument is sound, it doesn't mean the app instances need to hold that state.`**（这个论据是成立的，**但它并不意味着 app 实例需要持有那份状态**。）

#### 5.4.1 Stateful services are special services（p131）

> [!note] 先承认：状态总得有地方放
> `Of course, there has to be state somewhere.` 作为一个整体，**应用必须在某处携带状态才能有价值** —— 例如你的网银如果不能让你看到账户余额，就没多大价值。
> ⟹ 所以当我说「app 应该无状态」时，**我真正的意思是：我们的架构里不必到处都是状态。**

> [!note] NOTE（p131）
> **Cloud-native applications have places where state lives, and just as important, places where it doesn't.**
> （云原生应用里**有状态存在的地方，同样重要的是，也有状态不存在的地方**。）

> [!note] 作者的 proof：如果 app 里带大量状态，我们该怎么办？
> 我们要预期的主要事情之一就是**持续变化**。于是：
> ⟹ **任何时候 app 的内部状态发生变化，而这份状态要么在内存里、要么在本地磁盘上，那么这份状态就必须被保存下来，以防 app 实例丢失。**
> ⟹ 保存状态的方法有几种，**但都涉及复制（replication）**。

| 方案 | 怎么做 | 随之而来的难题 |
|---|---|---|
| **① 快照（snapshots）** | **完全不依赖对应用逻辑的任何了解**：**每隔一定时间**把内存和磁盘拷一遍 | 一大堆决策要拍：**多久拍一次？**如何保证**快照是一致的**（即不会因为在快照期间发生了变更而捕捉到一个**非预期的瞬时态**）？**恢复需要多久？**⟹ **RTO（Recovery Time Objective，恢复时间目标）与 RPO（Recovery Point Objective，恢复点目标）的权衡本身就很复杂**。（作者吐槽：她在一个主要存储系统厂商工作了十多年） |
| **② 让复制成为数据存储的一部分** | **应用事件同时触发「存一份主副本」与「存一份或多份副本」**；为保证主副本因故消失时副本可用，**副本跨故障边界分布 —— 不同 host、不同 AZ、或不同存储设备** | ⟹ `as soon as these processes cross such boundaries, **you have a distributed system dealing with data, and frankly, these are hard problems to solve**` |

> [!note] **CAP 定理**（p132，一句话就够了）
> `You've surely heard of the CAP theorem, which states that **only two of the three attributes of consistency, availability, and partition tolerance can be maintained in any system**.`
> ⟹ 因为**分布式系统总会不时遇到网络分区**，所以 **分布式数据系统只能在「一致性」与「可用性」之间二选一**。
> （作者声明：对 CAP 与分布式有状态服务的详细讨论超出此处范围。）

> [!note] NOTE（p132，本节的落点）
> **`Handling state in cloud-based systems, which by definition are highly distributed, requires special care and complex algorithms. Rather than solving those problems in each and every app that makes up our software, we'll concentrate the solutions in only specific parts of our cloud-native architecture. Those parts are the stateful services.`**
> ⟹ **把状态放进专门设计的有状态服务，把状态从你的 app 里拿走。**
>
> 中文要点：**与其在构成我们软件的每一个 app 里各自解决这些（分布式数据）问题，不如把解集中到云原生架构的特定部分 —— 即有状态服务里。**

**无状态 app 的其它好处（p132-133）**

| 好处 | 具体 |
|---|---|
| **实例可随时被替换** | 老实例丢了，平台**只需用「启动原来那个实例时所用的同一份基准状态」来启动一个新实例**就完事 |
| **路由层可以均摊负载** | 在多个实例之间平均分发负载；**实例数可以按需要处理的请求量来增减**；**除了注册新实例的坐标之外不需要任何其它操作** |
| **实例可以被轻松移动** | 需要升级某个实例所在的 host？**没问题，起一个新实例然后把流量路由过去** |
| **多版本并存** | 可以合理地同时部署并运行一个 app 的多个版本（回顾之前讨论持续交付时**并行部署的重要性**）；**部分流量路由到最新版、其它流量仍然到达旧版，而且尽管组件有变化，状态仍由有状态服务一致地处理** |

> [!tip] 「本地存储」的正确姿势（p133，澄清一个常见误解）
> **一个 app 把数据存在内存里甚至本地磁盘上完全没问题** —— **但那份数据只能被指望存在于「最初生成它的那一次 app 调用」的期间内。**
> 具体例子：一个**图像处理 app** —— 读入一张图、做某种处理、返回新的渲染结果。处理可以是多步的，**中间结果存在磁盘上**，但**那份本地存储是短暂的（ephemeral）**，只存在到最终图像生成并返回给调用者为止。
> ⟹ `you **can't count on any of that data being available** when the next request comes into that same app instance.`
>
> ⟹ **开发者的工作因此是：明确区分「哪些状态需要保留、哪些不需要」，并据此设计 app，让任何「跨调用所需」的数据都被放进有状态服务。**做到这一点，你就两全其美：**一部分实现去管理系统运行的规模与流动性（无状态 app），另一部分专心处理管理数据这件更棘手的事（状态）**。

#### 5.4.2 Making apps stateless（p133）

> [!note] 解法一句话
> 引入一个 **key/value 存储**，用来持久保存有效登录 token，**并让你的 app 绑定到这个有状态服务**。
> **该 app 的每个实例都包含这个绑定**（⟹ *「绑定被如何记录」预示了下一章「应用配置」*），于是**任何请求都可以被路由到任何实例，有效 token 都能被访问到**（图 5-11）。

```bash
git checkout master    # 解法在 master 分支

kubectl create -f redis-deployment.yaml      # 起 Redis 作为有状态服务

redis-cli -h $(minikube service redis-svc --format "{{.IP}}") \
-p $(minikube service redis-svc --format "{{.Port}}")
> keys *
```

**代码改动极小 —— 四处**

> [!note] Listing 5.4 · `CloudnativeApplication.java`（删掉本地存储，加 Redis 客户端，p135-136）
> ```java
> public class CloudnativeApplication {
>     @Value("${redis.hostname}")
>     private String redisHostName;
>     @Value("${redis.port}")
>     private int redisPort;
>     @Bean
>     public RedisConnectionFactory redisConnectionFactory() {
>         return new LettuceConnectionFactory
>           (new RedisStandaloneConfiguration(redisHostName, redisPort));
>     }
>     public static void main(String[] args) {    
>          SpringApplication.run(CloudnativeApplication.class, args); 
>     }
> }
> ```

> [!note] Listing 5.5 · `LoginController.java`（写 token，p136）
> ```java
> // before: CloudnativeApplication.validTokens.put(userToken, username);
> ValueOperations<String, String> ops = this.template.opsForValue();
> ops.set(userToken, username);
> ```

> [!note] Listing 5.6 · `ConnectionsPostsController.java`（读 token，p136）
> ```java
> // before: String username = CloudnativeApplication.validTokens.get(token);
> ValueOperations<String, String> ops = this.template.opsForValue();
> String username = ops.get(token);
> ```

> [!note] 部署（p136-137）
> ```bash
> kubectl delete deploy connectionsposts      # 删掉有状态版
> 
> # 取得 Redis 的 host/port 写进 manifest
> minikube service redis --format "{{.IP}}"
> minikube service redis --format "{{.Port}}"
> ```
> `cookbook-deployment-connectionsposts-stateless.yaml` 最终形如：
> ```yaml
>           - name: CONNECTIONPOSTSCONTROLLER_POSTSURL
>             value: "http://192.168.99.100:31040/posts?userIds="
>           - name: CONNECTIONPOSTSCONTROLLER_CONNECTIONSURL
>             value: "http://192.168.99.100:30494/connections/"
>           - name: CONNECTIONPOSTSCONTROLLER_USERSURL
>             value: "http://192.168.99.100:30494/users/"
>           - name: REDIS_HOSTNAME
>             value: "192.168.99.100"
>           - name: REDIS_PORT
>             value: "32410"
> ```
> ```bash
> kubectl create -f cookbook-deployment-connectionsposts-stateless.yaml
> 
> # 三条 curl 照旧；POST 那条会在 Redis 里创建一个新的 key
> curl -i $(minikube service --url connectionsposts-svc)/connectionsposts
> curl -X POST -i -c cookie \
> $(minikube service --url connectionsposts-svc)/login?username=cdavisafc
> curl -i -b cookie \
> $(minikube service --url connectionsposts-svc)/connectionsposts
> 
> # 再把拓扑恢复到「之前出问题的那个样子」
> kubectl scale --replicas=2 deploy/connectionsposts
> curl -i -b cookie \
>  $(minikube service --url connectionsposts-svc)/connectionsposts
> ```
> ⟹ **两个实例现在都能看到全部有效 token，并正确响应。**

> [!info] 建议复习原书图表：第 134 页 - 图 5-11 / 第 135 页 - 图 5-12
> 图 5-11：两个 Connections' Posts 实例都把 token 写/读到一个共同的 **Token store (Stateful service)**，于是同样的 `GET /connectionsposts with token=123` **无论打到哪个实例都返回同样的数据**；
> 图 5-12：整体拓扑 —— MySQL（Cookbook 数据）pod 继续被 Connections / Posts 绑定（**注意：之前的实现其实已经在绑定一个有状态 backing service 了**），新增一个 **Token store (Redis) pod**，新的 Connections' Posts **所有实例都绑定同一个 token store**。
> 核心结论是**你可以实现「app 无状态、但整体软件解决方案仍然有状态」**——这正是图题原话：`allows apps to be stateless but our overall software solution to be stateful`。

> [!note] 作者的收束（p138）
> `Yes, it really is that simple.` 诚然，**你得有意识地（be deliberate）去做这件事，可能还要改掉旧习惯**，但**这个模式很直接（straightforward），而带来的收益极其巨大**。
> ⟹ **只有少数人会去做那些更困难的事（管理分布式的、有状态的服务）；我们多数人（作者自称也在内）可以轻易地把自己的 app 做成无状态的，然后直接享受云原生有状态服务领域的创新成果。**

> [!question] 承上启下（p138）
> 但我们的应用拓扑现在**更复杂了**，而更大的分布带来了若干挑战：
> - 当你需要把你的有状态服务**迁到新坐标**时会怎样？（比如它有了新 URL）
> - 当你需要更新连接它的**凭证**时会怎样？（这一点我们「甚至还没碰过」）
> - 当对有状态服务的访问被中断**哪怕只有一瞬间**时会怎样？
> ⟹ 这些将在后续材料中解决。**下一章：如何以一种「能轻松适应你的云与应用需求的变化性」的方式来管理应用配置。**

### Summary（p138）

> [!abstract] 第 5 章总结（原书 5 条）
> 1. **有状态应用在云原生语境下不好使（Stateful applications don't work well in a cloud-native context）。**
> 2. **与用户的一串交互（逻辑上被理解为会话状态）是「状态溜进你的应用」的常见途径。**
> 3. **有状态服务是一类特殊的服务**，它必须解决「分布式、基于云的环境中的数据韧性」这一重大挑战。
> 4. **大多数 app 都应当是无状态的，并把状态的处理卸载（offload）给这些有状态服务。**
> 5. **让 app 无状态很简单，而一旦做到，它在云环境中会带来显著优势。**

> [!question] 第 5 章自测
> 1. 为什么作者说这一章其实讲的不是 scaling 而是 redundancy？「核心信条」的那句话？
> 2. 「同输入必有同结果」这条原则的三个破坏因子分别是什么？本章管哪一个？
> 3. 为什么在公有云里改机器类型是件大事？举出 16GB→32GB 那个例子的完整链条。
> 4. scale-out 相比 scale-up 的两大好处？多实例的几类收益（4 类）？
> 5. 图 5-3 里三个服务各自为什么需要那个数量的实例？
> 6. Spring Boot 在「同时有 H2 与 MySQL 依赖」时的选择规则是什么？
> 7. 为什么「跑三个 JAR」这件事本身就是拆分的第一个收获？
> 8. NOTE：状态溜进应用的常见途径是什么？
> 9. 三个 Listing（5.1/5.2/5.3）分别干了什么？为什么重跑 curl 会拿到 401？
> 10. 「Don't do this in production!」那条侧栏讲的是什么？snowflake 是怎么被造出来的？正确做法？
> 11. sticky sessions 的机制（指纹、router 记住、do its best）？图 5-10 里实例不可达的 4 种原因？
> 12. 作者反驳 sticky sessions 的两条理由？
> 13. 「有状态总得有地方放」的 NOTE 怎么说的？两种复制方案各自的难点？RTO/RPO？CAP 定理怎么表述？
> 14. 无状态 app 的四项其它好处？
> 15. 「本地磁盘短暂数据」的例子（图像处理）说明了什么边界？
> 16. Listing 5.4/5.5/5.6 的改动分别是把什么换成了什么？Redis 用哪个 env 变量注入？

---

## 第 6 章 Application configuration: Not just environment variables（p139）

> [!abstract] 本章主线：配置是「上下文影响因子」的第 3、4 项
> 第 5 章解决了「请求历史（request history）」——把会话状态搬进 Redis/MySQL 这类 backing service，让 app 实例无状态。本章处理剩下的两类上下文影响因子：
>
> | 影响因子 | 谁提供 | 期望一致性 | 注入方式 | 本章结论 |
> |---|---|---|---|---|
> | **Request history** | 用户请求序列 | 必须对外等价 | 外置到 backing service（Ch.5） | 已解决 |
> | **System environment** | 基础设施/平台（IP、端口、OS） | 各实例**必然不同** | **环境变量**（Twelve-Factor #3） | env 变量是它的最佳载体 |
> | **Application configuration** | 应用团队自己 | 各实例**必须相同**，但「eventually」 | **配置服务器 + 版本化仓库** | 不能只靠 env 变量 |
> | **Application**（代码） | 构建产物 | 全环境同一 artifact | 单一 deployable artifact | Ch.2 已确立 |
>
> 一句话：图 6.1 里那个括号 **(Eventually)** 就是本章的题眼——app 配置「最终」会一致，但在变更窗口内不一致，这个不一致必须由**应用生命周期**来收敛（引出第 7 章）。

> [!info] 建议复习原书图表：第 140 页 - 图 6-1
> 云原生的四类上下文影响因子：相同输入必须产生相同结果，但系统环境（如 IP）天然不同、请求历史（哪个实例处理过哪些请求）天然不同；应用配置则**应当相同、但可能暂时不同**。

### 6.1 Why are we even talking about config?（p140）

**核心考点**：配置不是新话题，但云原生的「更分布式 + 更频繁变化」让老做法失效。老做法之所以失效，是因为它假设实例数量少、位置稳定、变更由人手工驱动。

#### 6.1.1 Dynamic scaling—increasing and decreasing the number of app instances（p141）

**核心考点**：实例数量从「几个」变成「成百上千」，且实例不断被搬来搬去，直接杀死半自动配置。

**关键解析**——两个容易被忽略的细微差别：

| # | 差别 | 过去 | 云原生 | 对设计的要求 |
|---|---|---|---|---|
| 1 | **规模** | 实例少，手工/脚本「hand delivery」送达配置还凑合 | 数百~数千实例且不断被重新调度 | 必须**工业化自动化**；所有实例配置一致；更新时**零停机** |
| 2 | **网络效应** | 配置只影响「输出是否正确」 | 配置还决定**消费者如何找到并连接你**（IP/端口变了） | app 有责任让变更被所有消费者知晓 → 这正是**服务发现**的本质（第 8、9 章才展开） |

**易错点**：
> [!warning] 别把「配置」只理解成「影响输出的参数」
> IP 地址/端口在某种意义上也是（系统）配置数据。它们变化时，app 是否要负责通知所有潜在消费者？答案是**要**。这就是配置的网络效应，也是后面路由/服务发现章节的伏笔。

#### 6.1.2 Infrastructure changes causing configuration changes（p141）

**核心考点**：基础设施变更（不限于硬件故障）会**反过来改变应用配置**。

**关键解析**——变更来源按频率排序（作者的论点：硬件故障只是小头）：

1. **硬件故障**：廉价 commodity server，故障率更高——但只是**一小部分**原因。
2. **升级（更频繁、更必要）**：平台方升级操作系统（例如修 OS 漏洞）→ 从 app 视角这就是基础设施变更 → **必须停掉并重启 app**。
   - 做法：先在装了新 OS 的节点上起**新实例**，再下线老实例（滚动）。新实例跑在不同节点、不同上下文，**IP 与端口都变了**。
3. **安全实践**：频繁重新部署实例，让攻击面不断变化（"Rotate, Repave, and Repair"，Justin Smith，<http://mng.bz/gNKe>）——长期存活的实例比短命的更容易被渗透。

> [!info] 建议复习原书图表：第 143 页 - 图 6-2
> 一次 OS 滚动升级如何变成配置变更：初始 `Node1 / OS(v1) / IP 10.24.135.14 : 61003` → 新建 Node2(OS v2) → 在 Node2 起实例 `IP 10.24.55.21 : 61233` → 销毁老实例与老节点。核心结论：**基础设施运维动作会直接产出应用配置变更**，所以配置必须能在启动时被重新注入，而不是写死。

#### 6.1.3 Updating application configuration with zero downtime（p142）

**核心考点**：区分「被强加的变化（imposed）」与「主动意图的变化（intentional）」，但**用同一套机制处理**才是正解。

| 类型 | 例子 | 谁发起 | 是否牵扯 app 生命周期 |
|---|---|---|---|
| 被强加（imposed） | 扩缩容、OS 升级、安全重部署 | 平台/基础设施 | 新实例启动即带新值 |
| 主动意图（intentional） | 页脚版权年份跨年更新、**凭据轮换（credential rotation）** | 应用团队自己 | 需要「何时生效」的显式设计 |

**关键解析**：
- 凭据轮换是**安全合规常见要求**：一个组件访问另一个组件所用的密码要定期更新。理想形态是：运维团队提供新 secret，而**系统整体继续正常运转**。
- 主动变更容易诱使人「手动一点」去改。作者明确反对：**用相似的方式处理两类变更不仅可行，而且极其可取**（复用同一条路径 = 少一套出错机制）。
- 真正的技巧是**建立正确的抽象**：把部署参数化，让会随上下文变化的元素「在合适的时机、以合理的方式」注入。

**易错点**：
> [!warning] 「配置」还是「输入数据」？这个选择有代价
> 应用配置变更**几乎总是要重启 app**（见 7.2）。所以一件东西到底做成 configuration 还是 input data，要谨慎决定——做错就多一次重启成本。

### 6.2 The app's configuration layer（p144）

**核心考点**：Twelve-Factor #3「Store config in the environment」**方向对、实现糙**；正确做法是引入一个**配置层（config layer）**。

**问题 → 方案 → 实现**：

| 项目 | 内容 |
|---|---|
| **问题** | 直接在代码里散布 `System.getenv("INSTANCE_IP")`；或把真实配置值打进 JAR 里的 properties 文件 |
| **朴素方案（factor #3 的字面实现）** | 环境变量里存配置 |
| **朴素方案的两个缺陷** | ① env 变量**并非适合所有类型的配置**（适合 system config，不适合 application config）；② `System.getenv` 撒得满代码库都是 → **根本看不清这个应用有哪些配置项** |
| **作者的方案** | 应用里专门开一个**配置层**：所有配置项集中定义的一处，值的来源可以不同、注入时机可以不同，但对代码实现是**同一个抽象** |

**关键解析——Java 里的实现就是 property 文件，但作者给了它一个新定位**：

> [!tip] 作者的「tweak」：property 文件首先是**配置规格说明**，其次才是应用上下文的入口
> 1. **规格说明（specification）**：列出全部配置参数，让开发者/运维一眼看清「这个 app 有哪些输入」。对照「接手一份代码要 spelunk 几十个源文件才知道有哪些输入」——Ugh。
> 2. **网关（gateway）**：property 文件里定义变量，**值在合适的时机从最合适的来源绑定**进去（env 或 config server）。

**最大缺点与破解**：property 文件通常被打进 deployable artifact（JAR），并且**带着真实配置值**。若为每个环境（dev/test/prod）准备不同 properties → 不同构建 → 不同 artifact → 「it works on my machine」回归。破解办法就是下一节的默认值 + 覆盖。

**Listing 6.1 `application.properties`（p145，Posts 服务）**：

```properties
management.security.enabled=false
spring.jpa.hibernate.ddl-auto=update
spring.datasource.username=root
spring.datasource.password=password
ipaddress=127.0.0.1
```

**Listing 6.2 `PostsController.java`（p146）**：

```java
public class PostsController {
    private static final Logger logger
        = LoggerFactory.getLogger(PostsController.class);
    private PostRepository postRepository;
    @Value("${ipaddress}")
    private String ip;
    @Autowired
    public PostsController(PostRepository postRepository) {
        this.postRepository = postRepository;
    }
...
}
```

> [!note] 这段 `ipaddress` 在日志里干什么用？
> 作者一直在日志里打印「当前实例 serving traffic 的 IP」。本地跑是 `127.0.0.1`；**但本书前面部署到 Kubernetes 时，日志也一直打 127.0.0.1——这是错的**，因为作者此刻恰恰做了他刚批评的事：把值直接绑死在 properties 里。下一节开始修。

**三种绑定方式对比**（这是本节最该背的表格）：

| 方式 | 命令/写法 | 是否破坏「单一 artifact」 | 副作用 |
|---|---|---|---|
| ① 值写死在 properties | `ipaddress=127.0.0.1` | **是**（每环境一份 properties → 多份构建） | K8s 里日志 IP 全错 |
| ② 启动参数覆盖 | `java -Dipaddress=192.168.3.42 -jar cloudnative-posts/target/cloudnative-posts-0.0.1-SNAPSHOT.jar` | 否 | **不同环境不同启动命令** → 运维实践里新的出错口子 |
| ③ **env 变量 + 默认值（推荐）** | 属性文件写 `ipaddress=${INSTANCE_IP:127.0.0.1}`，启动命令统一为 `java -jar cloudnative-posts/target/cloudnative-posts-0.0.1-SNAPSHOT.jar` | 否 | 无；app「吸收所处上下文」 |

**最终写法与语义**：

```properties
ipaddress=${INSTANCE_IP:127.0.0.1}
```

> 语义：优先从 env 变量 `INSTANCE_IP` 取值；未定义则回落到默认值 `127.0.0.1`。

> [!tip] 判据：properties 里**可以**有值，但那必须是**合理的默认值（sensible default）**，并且你要**有意识地**设计它如何被覆盖。

**框架便利性**：Spring 支持 env 变量到属性的自动映射——设 `IPADDRESS` 就会注入到 `ipaddress` 属性。但作者仍**额外加一层抽象**（`${INSTANCE_IP:127.0.0.1}`）以换取灵活性与代码清晰度。

> [!info] 建议复习原书图表：第 144 页 - 图 6-3
> app 内部多出一个 "App config layer"，同时承载 system environment 与 application configuration。核心结论：**分类处理在层内发生，对实现而言只有一套统一的配置层**。

> [!info] 建议复习原书图表：第 147 页 - 图 6-4
> 三段式取值链：`export INSTANCE_IP=192.168.3.42`（运行时上下文）→ properties `ipaddress=${INSTANCE_IP:127.0.0.1}` → 源码 `@Value("${ipaddress}") private String ip;`。核心结论：property 文件是**规格说明**，并可声明「该值应来自哪个 env 变量」。

### 6.3 Injecting system/environment values（p147）

**核心考点**：system values = **应用开发者和运维都无法直接控制**的值。作者的职业自白：「放弃一部分控制」在传统软件人看来很疯狂（计算机是确定性的），但**上云就必然要求放弃**——回到第 2 章那句：变化是常态，不是例外。

**为什么是 env 变量（factor #3 命中要害）**：
- 几乎所有 OS 都支持、所有语言都能读 → **普适性**；
- 基础设施/平台知道怎么**供给**，应用框架知道怎么**消费**；
- 于是无论 Linux/macOS/Windows，都能建立一致的最佳实践。

**示例选题**：把 IP 打进日志。过去 IP 不被认为是「常变的东西」，在云里它每次新建实例都变——打进日志正好可以追踪「哪个实例处理了哪个请求」。

#### 6.3.1 Let's see this in action: Using ENV variables for configuration（p148）

**准备（p149）**：工具与第 5 章同——Maven、Git、Java 1.8、Docker、mysql CLI、redis-cli、Minikube。

```bash
git checkout appconfig/0.0.1
cd cloudnative-appconfig
mvn clean install          # 可选：作者已把镜像推到 Docker Hub
```

**运行（p150）**：清场脚本 `deleteDeploymentComplete.sh`（无参=只删三个微服务；`all`=连 MySQL/Redis 一起删）。

```bash
$ kubectl get all
NAME                               READY   STATUS      RESTARTS   AGE
pod/mysql-75d7b44cd6-jzgsk         1/1     Completed   0          2d3h
pod/redis-6bb75866cd-tzfms         1/1     Completed   0          2d3h
NAME                TYPE       CLUSTER-IP EXTERNAL-IP   PORT(S)       AGE
service/kubernetes  ClusterIP  10.96.0.1     <none>   443/TCP         2d5h
service/mysql-svc   NodePort   10.107.78.72  <none>   3306:30917/TCP  2d3h
service/redis-svc   NodePort   10.108.83.115 <none>   6379:31537/TCP  2d3h
NAME                          READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/mysql         1/1     1            1           2d3h
deployment.apps/redis         1/1     1            1           2d3h
NAME                                     DESIRED   CURRENT   READY   AGE
replicaset.apps/mysql-75d7b44cd6       1         1         1       2d3h
replicaset.apps/redis-6bb75866cd-tzfms  1        1         1       2d3h
```

**目标拓扑**：Connections ×1、Posts ×1、Connections' Posts **×2**（后面要看两个实例的日志）。取值命令（这些 URL 仍需**手工编辑**进 manifest）：

```bash
minikube service mysql-svc --format "jdbc:mysql://{{.IP}}:{{.Port}}/cookbook"
minikube service posts-svc --format "http://{{.IP}}:{{.Port}}/posts?userIds=" --url
minikube service connections-svc --format "http://{{.IP}}:{{.Port}}/connections/" --url
minikube service connections-svc --format "http://{{.IP}}:{{.Port}}/users/" --url
minikube service redis-svc --format "{{.IP}}"
minikube service redis-svc --format "{{.Port}}"
```

```bash
kubectl create -f cookbook-deployment-connections.yaml
kubectl create -f cookbook-deployment-posts.yaml
kubectl create -f cookbook-deployment-connectionsposts.yaml
```

> [!info] 建议复习原书图表：第 151 页 - 图 6-5
> 当前部署拓扑仍需**大量手工编辑**服务间连接（Posts/Connections/Users/Redis 的 URL 逐个查、逐个填）。核心结论：这些手工配置会在后续章节里被**逐个消除**（服务发现、动态路由），这里是「痛苦的基线」。

**Listing 6.3 `cookbook-deployment-connectionsposts.yaml`（p152，节选）**：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: connectionsposts
  labels:
    app: connectionsposts
spec:
  replicas: 2
  selector:
    matchLabels:
      app: connectionsposts
  template:
    metadata:
      labels:
        app: connectionsposts
    spec:
      containers:
      - name: connectionsposts
        image: cdavisafc/cloudnative-appconfig-connectionposts:0.0.1
        env:
          - name: INSTANCE_IP
            valueFrom:
              fieldRef:
                fieldPath: status.podIP
```

> [!tip] 关键机制
> `env` 段就是为容器定义环境变量的地方。Kubernetes 支持多种取值方式；这里 `INSTANCE_IP` 通过 `fieldRef: fieldPath: status.podIP` **从 Kubernetes 自身维护的 pod 属性里取**——**只有 K8s 知道 pod 的 IP**。K8s 建立运行时上下文时把值 seed 进去，app 再经 property 文件吸收。

**Listing 6.4 `Utils.java`（p154）**：

```java
public class Utils implements ApplicationContextAware,
                    ApplicationListener<ServletWebServerInitializedEvent> {
    private ApplicationContext applicationContext;
    private int port;
    @Value("${ipaddress}")
    private String ip;
    public String ipTag() {
        return "[" + ip + ":" + port +"] ";
    }
    @Override
    public void setApplicationContext(
                           ApplicationContext applicationContext)
                                                    throws BeansException {
        this.applicationContext = applicationContext;
    }
    @Override
    public void onApplicationEvent(ServletWebServerInitializedEvent
                                embeddedServletContainerInitializedEvent) {
        this.port = embeddedServletContainerInitializedEvent
                         .getApplicationContext().getWebServer().getPort();
    }
}
```

> [!note] 为什么还要 `ApplicationContextAware` / `ServletWebServerInitializedEvent`？
> 与 env 变量无关，是**完整性**需要：端口只有在内嵌 servlet 容器初始化完成后才确定。作者让 `Utils` 监听 `ServletWebServerInitializedEvent`，届时再从 `getWebServer().getPort()` 取端口，拼出 `[ip:port] ` 这样的日志 tag。

**实测步骤（p155）**：

```bash
# 若重建过 MySQL，需建库
$ mysql -h $(minikube service mysql-svc --format "{{.IP}}") \
 -P $(minikube service mysql-svc --format "{{.Port}}") -u root -p
mysql> create database cookbook;
Query OK, 1 row affected (0.00 sec)

# authenticate
curl -X POST -i -c cookie \
   $(minikube service --url connectionsposts-svc)/login?username=cdavisafc
# get the posts – repeat this command 4 or 5 times
curl -i -b cookie \
   $(minikube service --url connectionsposts-svc)/connectionsposts

$ kubectl logs -lapp=connectionsposts
```

日志（节选，注意两批输出的 IP 不同）：

```
...  : Tomcat started on port(s): 8080 (http) with context path ''
...  : Started CloudnativeApplication in 16.502 seconds
...  : Initializing Spring FrameworkServlet 'dispatcherServlet'
...  : FrameworkServlet 'dispatcherServlet': initialization started
...  : FrameworkServlet 'dispatcherServlet': initialization completed
...  : Starting without optional epoll library
...  : Starting without optional kqueue library
...  : [172.17.0.7:8080] getting posts for user network cdavisafc
...  : [172.17.0.7:8080] connections = 2,3
...  : [172.17.0.7:8080] getting posts for user network cdavisafc
...  : [172.17.0.7:8080] connections = 2,3
...
...  : Started CloudnativeApplication in 15.501 seconds
...  : Initializing Spring FrameworkServlet 'dispatcherServlet'
...  : FrameworkServlet 'dispatcherServlet': initialization started
...  : FrameworkServlet 'dispatcherServlet': initialization completed
...  : Starting without optional epoll library
...  : Starting without optional kqueue library
...  : [172.17.0.4:8080] getting posts for user network cdavisafc
...  : [172.17.0.4:8080] connections = 2,3
...  : [172.17.0.4:8080] getting posts for user network cdavisafc
...  : [172.17.0.4:8080] connections = 2,3
```

> [!warning] Kubernetes 不支持聚合日志流（aggregated log streaming）
> `kubectl logs -lapp=connectionsposts` **不是**交错合并：它是「先取一个实例的全部日志倒出来，再取下一个」。正因为如此作者才让你**先连续调用 4~5 次**再看日志。能区分来源完全靠打进日志的 IP：`172.17.0.7` 与 `172.17.0.4`，各分到 2 个请求。

```bash
$ kubectl exec connectionsposts-6c69d66bb6-f9bjn -- env
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin...
CONNECTIONPOSTSCONTROLLER_POSTSURL=http://192.168.99.100:32119/posts?userIds=
CONNECTIONPOSTSCONTROLLER_CONNECTIONSURL=http://192.168.99.100:30955/
➥ connections/
CONNECTIONPOSTSCONTROLLER_USERSURL=http://192.168.99.100:30955/users/
REDIS_HOSTNAME=192.168.99.100
REDIS_PORT=31537
INSTANCE_IP=172.17.0.7
KUBERNETES_PORT_443_TCP_PROTO=tcp
...
```

**Spring Boot Actuator 的免费体检口（p156）**：

```bash
curl $(minikube service --url connectionsposts-svc)/actuator/env
```

```json
...
  "systemEnvironment": {
    "PATH": "/usr/local/sbin:/usr/local/bin:...",
    "INSTANCE_IP": "172.17.0.7",
    "PWD": "/",
    "JAVA_HOME": "/usr/lib/jvm/java-1.8-openjdk",
    ...
  },
  "applicationConfig: [classpath:/application.properties]": {
    ...
    "ipaddress": "172.17.0.7"
  },
...
```

> [!info] 建议复习原书图表：第 153 页 - 图 6-6
> 全链路：deployment manifest（`fieldPath: status.podIP`）→ K8s 建 pod/container 并 seed 环境变量 → Linux container 内 `INSTANCE_IP=...` → properties `ipaddress=${INSTANCE_IP:127.0.0.1}` → 源码 `@Value("${ipaddress}")`。核心结论：**容器里的东西仍然简单（就是读 env 变量），K8s 的复杂性与 app 之间靠 env 变量这个抽象隔开**——这正是 factor #3 「简洁而优雅」的原因。

> [!note] `/actuator/env` 的额外洞察
> 它报的是**比 env 变量更大的超集**：还有 PID、`os.version` 等**并不存在 env 变量里**的值。→ 环境变量绝不是应用上下文的全部。

### 6.4 Injecting application configuration（p157）

**核心考点**：env 变量适合「运行时环境提供、由平台管理」的值；**应用配置**需要另一套——因为它的要求更接近**源代码管理**。

**为什么 app config 必须像代码一样被管理（p157 的四条）**：

| 要求 | 说明 |
|---|---|
| **持久化 + 访问控制** | 与源码管理方式高度相似，所以最常见的载体就是 **Git 这类源码控制系统** |
| **绝不手工设置** | 要改配置 → 改受控仓库 → 触发动作把配置应用到运行系统 |
| **必须版本化** | 能凭「app 某版本 + config 某版本」一致地重建部署；且要能回答「某个时刻用的是什么配置」，以便把运维行为（好与坏）与配置对上 |
| **敏感数据** | 分布式系统里组件互通的凭据是敏感配置 → 需要 Vault（HashiCorp）这类专用仓库 |

> [!tip] 术语选择：为什么叫 configuration data store 而不是 CMDB
> 作者刻意回避 *configuration management database*，因为该词**自带包袱**——它暗示的那些模式并不适用于云原生世界。配置存储只做三件事：存 key/value、维护版本历史、提供访问控制。

**答案的两半**：
1. 配置存在 **configuration data store** 里；
2. 由**配置服务器（config server）**这一服务把「版本化 + 受控」的数据投递给应用。

#### 6.4.1 Introducing the configuration server（p158）

**场景**：目前只有 Connections' Posts 有「登录用户」这道控制；真正提供数据的 Connections 与 Posts **完全敞开**。要用 secret 保护它们。

**为什么用 secret 而不是用户认证**：这两个服务**不是由某个登录用户调用**，而是由另一个软件模块（Connections' Posts）调用。同一个 Posts 服务在这个场景里取「被关注者的 posts」，在另一个场景里可能取「当前热门博主的 posts」。

**做法**：把同一个 secret 同时配进被保护方（Connections / Posts）与调用方（Connections' Posts）。

**第一步：建配置仓库**（可 fork <https://github.com/cdavisafc/cloud-native-config.git>，因为后面要提交变更）。里面 `mycookbook.properties`：

```properties
com.corneliadavis.cloudnative.posts.secret=123456
com.corneliadavis.cloudnative.connections.secret=456789
```

> [!warning] 作者自曝：这里正是第 7 章要批评的做法
> 作者在 WARNING 里明确说：示例中把凭据放进了**公开 GitHub 仓库**，这是错的。真实环境应使用专为敏感信息设计的仓库——**HashiCorp Vault** 或 **Pivotal CredHub**。示例用 GitHub 只为简化。

**第二步：起 Spring Cloud Config Server（SCCS）**（<https://github.com/spring-cloud/spring-cloud-config>）：开源、面向分布式系统、HTTP 服务、支持按 **Git label** 与 **application profile** 组织数据。

```bash
git checkout appconfig/0.0.2
# fork 仓库后，把 manifest 里的 URL 换成你自己的
        env:
          - name: SPRING_CLOUD_CONFIG_SERVER_GIT_URI
            value: "https://github.com/cdavisafc/cloud-native-config.git"
kubectl create -f spring-cloud-config-server-deployment.yaml

$ curl $(minikube service --url sccs-svc)/mycookbook/dev | jq
{
  "name": "mycookbook",
  "profiles": [
    "dev"
  ],
  "label": null,
  "version": "67d9531747e46b679cc580406e3b48b3f7024fc8",
  "state": null,
  "propertySources": [
    {
      "name": "https://github.com/cdavisafc/cloud-
              ➥ config.git/mycookbook.properties",
      "source": {
        "com.corneliadavis.cloudnative.connections.secret": "456789",
        "com.corneliadavis.cloudnative.posts.secret": "123456"
      }
    }
  ]
}
```

> [!tip] dev / prod 两套配置
> 示例仓库含 `mycookbook-dev.properties`（`posts.secret=a3d567bc`、`connections.secret=7723b2a`）与 `mycookbook-prod.properties`。把 curl 末尾的 `/dev` 换成 `/prod` 即可取生产 profile。注意：`version` 字段就是 Git commit SHA——**配置的版本化证据**。

> [!info] 建议复习原书图表：第 160 页 - 图 6-7
> 左：SCC 系统（存配置，`mycookbook-dev.properties` / `mycookbook-prod.properties`）；右：config server（配了 `SPRING_CLOUD_CONFIG_SERVER_GIT_URI`，通过 HTTP API 提供受控访问）。核心结论：**配置 = 受控仓库持久化 + 配置服务受控访问**。

**Listing 6.5 `PostsController.java`（p160）**：

```java
public class PostsController {
    ...
    @Value("${com.corneliadavis.cloudnative.posts.secret}")
    private String configuredSecret;
    ...
    @RequestMapping(method = RequestMethod.GET, value="/posts")
    public Iterable<Post> getPostsByUserId(
        @RequestParam(value="userIds", required=false) String userIds,
        @RequestParam(value="secret", required=true) String secret,
        HttpServletResponse response) {
        Iterable<Post> posts;
        if (secret.equals(configuredSecret)) {
            logger.info(utils.ipTag() +
                  "Accessing posts using secret " + secret);
            // look up the posts in the db and return
            ...
        } else {
            logger.info(utils.ipTag() +
                "Attempt to access Post service with secret " + secret
                + " (expecting " + password + ")");
            response.setStatus(401);
            return null;
        }
    }
    ...
}
```

> [!warning] 原文不一致（显式标注，不替它圆）
> Listing 6.5 的拒绝分支里打印的是变量 `password`，而字段声明的是 `configuredSecret`。结合下一页日志里出现的 `expecting abcdef` 看，这里应是作者代码的**遗留命名/笔误**。读者按 `configuredSecret` 理解即可。

**Listing 6.6 `ConnectionsPostsController.java`（p161）**：调用方把配置进来的 secret 拼进请求。

```java
public class ConnectionsPostsController {
    ...
    @Value("${connectionpostscontroller.connectionsUrl}")
    private String connectionsUrl;
    @Value("${connectionpostscontroller.postsUrl}")
    private String postsUrl;
    @Value("${connectionpostscontroller.usersUrl}")
    private String usersUrl;
    @Value("${com.corneliadavis.cloudnative.posts.secret}")
    private String postsSecret;
    @Value("${com.corneliadavis.cloudnative.connections.secret}")
    private String connectionsSecret;
    @RequestMapping(method = RequestMethod.GET, value="/connectionsposts")
    public Iterable<PostSummary> getByUsername(
        @CookieValue(value = "userToken", required=false) String token,
        HttpServletResponse response) {
        if (token == null) {
            logger.info(utils.ipTag() + ...);
            response.setStatus(401);
        } else {
            ValueOperations<String, String> ops =
                this.template.opsForValue();
            String username = ops.get(token);
            if (username == null) {
                logger.info(utils.ipTag() + ...);
                response.setStatus(401);
            } else {
                ArrayList<PostSummary> postSummaries
                    = new ArrayList<PostSummary>();
                logger.info(utils.ipTag() + ...);
                String ids = "";
                RestTemplate restTemplate = new RestTemplate();
                // get connections
                String secretQueryParam = "?secret=" + connectionsSecret;
                ResponseEntity<ConnectionResult[]> respConns
                    = restTemplate.getForEntity(
                        connectionsUrl + username + secretQueryParam,
                        ConnectionResult[].class);
                ConnectionResult[] connections = respConns.getBody();
                for (int i = 0; i < connections.length; i++) {
                    if (i > 0) ids += ",";
                    ids += connections[i].getFollowed().toString();
                }
                logger.info(utils.ipTag() + ...);
                secretQueryParam = "&secret=" + postsSecret;
                // get posts for those connections
                ResponseEntity<PostResult[]> respPosts
                    = restTemplate.getForEntity(
                        postsUrl + ids + secretQueryParam,
                        PostResult[].class);
                PostResult[] posts = respPosts.getBody();
                for (int i = 0; i < posts.length; i++)
                    postSummaries.add(
                        new PostSummary(
                            getUsersname(posts[i].getUserId()),
                            posts[i].getTitle(),
                            posts[i].getDate()));
                return postSummaries;
            }
        }
        return null;
    }
    ...
}
```

**Listing 6.7 `Connections' Posts application.properties`（p163）**：

```properties
management.endpoints.web.exposure.include=*
connectionpostscontroller.connectionsUrl=http://localhost:8082/connections/
connectionpostscontroller.postsUrl=http://localhost:8081/posts?userIds=
connectionpostscontroller.usersUrl=http://localhost:8082/users/
ipaddress=${INSTANCE_IP:127.0.0.1}
redis.hostname=localhost
redis.port=6379
com.corneliadavis.cloudnative.posts.secret=drawFromConfigServer
com.corneliadavis.cloudnative.connections.secret=drawFromConfigServer
```

> [!tip] 最该记住的一点：两种配置的注入方式在**应用层**长得一模一样
> 两个 secret 的值写成 `drawFromConfigServer` **不是指令**，只是占位符（写 `foobar` 也行）。控制器里仍是 `@Value("${...}")`。→ 应用配置层**同一套形式**，差别只在**值从哪儿进来**：system 值由平台经 env 变量注入；app config 值由 Spring 调 SCCS 的 HTTP 接口取（从而可版本化）。

> [!info] 建议复习原书图表：第 164 页 - 图 6-8
> 以 property 文件为中心的配置层保持不变，只是把「谁来绑定值」换成了 config server。核心结论：换的是**值来源**，不是应用层模式。

> [!info] 建议复习原书图表：第 165 页 - 图 6-9
> 两张注入路径合流：`INSTANCE_IP` 由 K8s 通过 env 变量注入（platform 侧），secret 由 Spring 从 config server HTTP API 拉取（app config 侧）。核心结论：**同一 property 文件同时充当两类配置的配置层**，且 pod 的 `status.podIP` 这类 system 值不参与 app config 流程。

#### 6.4.2 Security adds more requirements（p165）

> [!warning] 作者列出的「真实实现里你绝不会这么干」清单（示例为讲清主模式而故意简化）
> 1. **绝不会把 secret 放在 query string** 上——应放 HTTP header 或 body。
> 2. **绝不会把 secret 的值打进日志文件**（示例里 log 直接打印了 secret！）。
> 3. 配置存储里至少要**加密敏感值**：SCCS 支持加密；HashiCorp Vault 之类还提供更完整的凭据管理服务。
> 4. 现在 Posts/Connections 控制器里**每个方法都被同一段校验代码包裹**——样板代码太多、喧宾夺主。现代框架都提供安全抽象（如 Spring Security），可以配置化地更优雅地做到。

#### 6.4.3 Let's see this in action: Application configuration using a config server（p166）

**关键观察**：`mycookbook.properties` **不是为单个 app 定义的**——同一份配置被跨多个微服务使用。「我在一个地方配置 secret，运维实践负责把它们正确地撮合到一起」——这正是高分布式带来的配置难题。

**步骤**：

```bash
./deleteDeploymentComplete.sh
# 在三个服务的 manifest 里填 SCCS 的 URL
minikube service --url sccs-svc

kubectl create -f cookbook-deployment-connections.yaml
kubectl create -f cookbook-deployment-posts.yaml
kubectl create -f cookbook-deployment-connectionsposts.yaml

# authenticate
curl -X POST -i -c cookie \
   $(minikube service --url connectionsposts-svc)/login?username=cdavisafc
# get the posts
curl -i -b cookie \
   $(minikube service --url connectionsposts-svc)/connectionsposts
```

Posts 日志：

```
... : [172.17.0.4:8080] Accessing posts using secret 123456
... : [172.17.0.4:8080] getting posts for userId 2
... : [172.17.0.4:8080] getting posts for userId 3
```

**轮换实验（本章的收尾炸弹）**：

```bash
# 在 cloud-native-config 目录里改 dev profile 的 secret 值，然后：
git add .
git commit -m “Update dev secrets.”
git push
```

> [!question] 提交并推送之后，立刻再 curl，会发生什么？
> **什么都没变**——照样成功。再看 Posts 日志，仍然是用旧 secret `123456` 成功访问。→ **新配置尚未生效**。

于是作者让你通过**删 pod** 重启 Posts（因为 deployment 声明了「始终要有 1 个 Posts 实例」，K8s 会立刻建一个新 pod）：

```bash
kubectl delete pod/posts-66bcfcbbf7-jvcqb
```

再 curl Connections' Posts，你会看到两件事：

1. **调用失败**；
2. Posts 日志说明了原因：

```
... : [172.17.0.7:8080] Attempt to access Post service with secret
123456 (expecting abcdef)
```

> [!warning] 全章最关键的教训：**旧的值被发送，新的值被期待**
> 重启后的 Posts 拿到了新配置；而 Connections' Posts 仍持有旧配置。
> - 需要在**一个服务的多个实例之间**协调配置更新；
> - 有时还要在**多个服务之间**协调；
> - 而在这之前，你必须先研究 **应用生命周期** —— 这正是第 7 章的主题。

**问题 → 解决方案 → 实现要点 → 适用/不适用 → 对比表**：

| 项 | 内容 |
|---|---|
| **问题** | 分布式系统的 app config 需要版本化、受控、可协调地更新 |
| **解决方案** | 受控仓库（Git）+ 配置服务器（SCCS）+ 属性文件占位符 |
| **实现要点** | `SPRING_CLOUD_CONFIG_SERVER_GIT_URI`；`curl .../mycookbook/dev \| jq`；profile 区分 dev/prod；`version` = commit SHA；`@Value("${...}")` 取值 |
| **适用** | 跨多服务共享的配置、需审计/回滚的配置、凭据轮换 |
| **不适用** | 由平台运行时决定的值（IP/端口）→ 那走 env 变量；**真正敏感的 secret** → 走 Vault/CredHub，且不要放 query string、不要打日志 |
| **遗留风险** | 「何时应用配置」不由配置系统决定，而由**应用生命周期**决定（第 7 章） |

### Summary（p168）

- 云原生架构要求**重新评估**配置手法：有些老做法保留，有些新做法有用。
- 云原生配置**不等于**「把配置放进环境变量」。
- Property 文件**仍然是**正确处理软件配置的重要一环。
- env 变量**最适合** system 配置数据。
- 可以借助 Kubernetes 这类平台把环境值投递进 app。
- App config 应**像源代码一样**被对待：放进源码仓库、版本化、访问控制。
- 配置服务器（如 SCCS）用于把配置值投递进 app。
- 现在你必须思考「**配置何时生效**」——这天然与云原生应用生命周期相关。

> [!question] 第 6 章自测
> 1. 四类上下文影响因子是什么？图 6.1 里那个 "（Eventually）" 挂在谁身上、什么意思？
> 2. 6.1.1 讲的两个 nuance 分别是什么？什么叫「配置有网络效应」？
> 3. 基础设施变更的来源按频率排，作者认为硬件故障处于什么位置？OS 升级为什么会变成配置变更？
> 4. "Rotate, Repave, and Repair" 出自哪里、主张什么？
> 5. imposed change 与 intentional change 各举一例；作者为什么主张用**相似方式**处理？
> 6. Twelve-Factor #3 的字面实现有哪两个缺陷？作者的 config layer 怎么解决？
> 7. 作者对 property 文件的两点新定位是什么？它最大的缺点是什么？
> 8. 三种绑定方式（写死 / `-D` 覆盖 / env + 默认值）对比，各自的代价是什么？
> 9. `ipaddress=${INSTANCE_IP:127.0.0.1}` 的语义？为什么 properties 里可以有值？
> 10. 为什么 `System.getenv` 满天飞是坏味道？
> 11. 什么叫 system values？作者说「放弃一部分控制」为什么是上云的必然？
> 12. Listing 6.3 里 `fieldRef: fieldPath: status.podIP` 的作用？为什么只有 K8s 知道这个值？
> 13. Listing 6.4 的 `Utils` 为什么要实现 `ApplicationListener<ServletWebServerInitializedEvent>`？
> 14. `kubectl logs -lapp=...` 真的会交错合并多实例日志吗？作者为什么让你先调 4~5 次？
> 15. `/actuator/env` 比「环境变量」多报了什么？这说明什么？
> 16. app config 的四条管理要求是什么？为什么作者不用 CMDB 这个词？
> 17. SCCS 的 `version` 字段是什么？dev 与 prod 两套 secret 的值分别是多少？
> 18. Listing 6.7 里 `drawFromConfigServer` 是关键字吗？它的意义是什么？
> 19. 6.4.2 的「绝不会这么干」清单有哪四条？
> 20. 轮换实验：push 新 secret 后为什么还能成功？删 pod 后为什么反而失败？日志里那句是什么意思？

---

## 第 7 章 The application lifecycle: Accounting for constant change（p170）

> [!abstract] 本章主线：把「应用生命周期」单独拎出来，是因为云原生的两个特征都砸在它身上
> - 应用生命周期 ≠ SDLC。SDLC 是**软件开发**要经过的阶段（设计 → 开发 → 单测 → 集成测试 → 交付生产）；应用生命周期是**应用本身的状态**：deployed / running / stopped（崩溃或主动停）。焦点在**运行状态**。
> - 为什么值得单开一章？因为两个特征：**高度分布式**（多实例必须像一个逻辑实体那样行动，那么改配置/发新版要 lockstep 吗？）与**持续变化**（实例因故障或补丁被反复搬迁，产生级联效应——依赖方要感知新实例）。
> - 图 7.1 的阶段序列：`Deployable artifact created → Environment provisioned → Started → Stopped → Environment GONE`。**创建可部署产物属于 SDLC，被排除在外**；而「环境被供给 / 被销毁」被**纳入**生命周期（后文解释：因为运行时环境是短暂的）。
> - 第 6 章图 6.1 里那个 "eventually" 的伏笔，本章兑现。

> [!note] 本章覆盖清单（原文 p170 声明）与实际小节对照
> 原文声明覆盖：① Zero-downtime upgrades: blue/green and rolling；② **Canaries**；③ Credential rotation patterns；④ App lifecycle and troubleshooting；⑤ Application health checks。
> **诚实标注**：正文**没有名为 Canary 的独立小节**；与 canary 最相关的内容落在 7.2.3 Parallel deployments（多版本并存支持实验/推荐引擎 A-B）。此处不臆造小节。

### 7.1 Having empathy for operations（p172）

**核心考点**：应用生命周期更偏 ops，但**开发者必须交付能在生产中被有效管理的软件**（而且现在你很可能 dev+ops 都干）。四项运维关注点：

| 关注点 | 含义 | 与应用生命周期的交集 | 对开发的启示 |
|---|---|---|---|
| **Manageability**（可管理性） | 管理应用部署的**可持续性**；管理功能尽可能**可自动化**，必须人工时也**高效且可靠** | 改配置几乎总要重启 app | 谨慎决定某样东西是 **configuration** 还是 **input data** |
| **Resilience**（弹性） | 平台像「机器人」替你扛运维任务 | **机器人不读 release notes**（*robots don't read release notes*） | K8s 要在实例失败时拉起新实例，就必须有**非主观**的方式判定失败——**这是你（开发者）的职责** |
| **Responsiveness**（响应性） | 输出及时，什么叫及时取决于用例 | 若 app 在收到请求后才启动，用户会**感受到启动成本** | SlideShare 转码几分钟无感；新闻聚合站首屏几十秒 = 用户流失 |
| **Cost management**（成本管理） | 只为当下所需资源付费，不为峰值预留 | 扩缩容 = 不断 start/stop 实例 | 优雅处理这些生命周期事件是**成本杠杆的前提** |

> [!tip] 贯穿全书的一句「同理心」总结
> 平台是替人干活的机器人，但**机器人不读发布说明**——所以「失败」这件事必须由你用**可判定的信号**表达出来，而不是靠人去解释。

### 7.2 Single-app lifecycle, multiple-instance lifecycles（p173）

**场景**：Posts 服务有多个实例，配置同一个 secret。然后你手滑把含 secret 的 `mycookbook.properties` **提交进了公开 GitHub 仓库** → 凭据可能已泄露 → 必须**轮换（rotate）**。做法是改配置源文件，经配置服务器投递给所有运行中的 app。

> [!warning] 作者自曝（承接第 6 章 WARNING）
> 示例里**恰恰做了**刚被定性为错误的那件事——把凭据放进公开仓库。真实做法：HashiCorp Vault 或 Pivotal CredHub 这类**专为敏感信息设计的仓库**。用 GitHub 只是为简化。

**第 1 课（NOTE，p173）**：
> [!note] 当新配置被应用到运行中的 app 时，**app 应当被 re-created（重建）从而重启**，并在启动时应用新配置。

**为什么不用 Spring 的 `/refresh` 端点？**（作者的明确判断）

| 论点 | 说明 |
|---|---|
| `/refresh` 是 **hack** | 它刷新 application context 而不完全重启，容易导致**不可管理**的部署 |
| **只能打到一个实例** | `curl /refresh` 经负载均衡只能落到某一个实例 → 该实例是新 secret，另一个还是旧 secret → 两个实例**不再是单一逻辑 app** |
| **你无法控制打到哪个实例** | 再 curl 一次也不能保证落到另一个实例 |
| **用错了接口层级** | 「升级所有实例的配置」**绝对是管理功能**，必须用能作用于**每一个实例**的工具；**不能受负载均衡摆布** |
| 正确的位置 | 管理功能必须在**负载均衡之后（behind）**，而不是之前（in front） |

失败示例（p174）：

```bash
$ curl http://myapp.example.com /posts?secret=theFirstSecret
```

打到第一个实例就成功，打到第二个就失败。

> [!info] 建议复习原书图表：第 171 页 - 图 7-1
> 生命周期五阶段（含 Environment provisioned / GONE）。核心结论：**运行时环境的供给与销毁属于应用生命周期**，因为云原生里环境是短暂的。

> [!info] 建议复习原书图表：第 174 页 - 图 7-2
> 两个 Posts 实例跑着**相同**配置、由 LB 分发。核心结论：构成单一逻辑实体的实例集合**必须在任何时刻行为一致**。

> [!info] 建议复习原书图表：第 175 页 - 图 7-3
> 只有其中一个实例被刷新 → 一个 `theFirstSecret`、一个 `theSecondSecret`。核心结论：**即使在零停机升级期间，请求结果因路由而异也是不可接受的**。

**三个候选方案**（p175）：

1. ~~在 app 运行时改配置~~ —— **立即排除**
2. **blue/green**：起一整套新配置实例，然后把流量一次性切过去
3. **rolling upgrade**：分批替换，一批一批滚过去

**为什么排除方案 1（两条理由）**：
- 多数应用/框架**只在启动时应用配置**（`.property` 文件的正确实践就是如此；`/refresh` 本质上也接近重启）；
- **不重启就改配置可能让 app 进入不可复现的状态**：假设 app 启动时按配置项加载参考数据，改了配置再触发一次加载 → 内存里的参考数据是**两次加载的混合**；一旦崩溃排查，**你无法再得到一个状态相同的实例**。而云原生里实例被频繁创建，**可复现性是命根子**。

> [!note] 在**启动时**应用配置（图 7.4）极大简化运维实践，因此被强烈推荐。

> [!info] 建议复习原书图表：第 176 页 - 图 7-4
> 生命周期里多出一个 `Apply configuration` 阶段，位于 provisioned 与 Started 之间。核心结论：**配置在启动时应用**，多数框架天然如此。

#### 7.2.1 Blue/green upgrades（p176）

**流程**（图 7.5）：
1. LB 把全部生产流量打到 **blue**（当前版本）；
2. 部署**一整套 green 实例**，**生产流量仍留在 blue**，只给 green 送**测试流量**；
3. 验证 green 正常后，**一次性把生产流量切到 green**；此时 blue 可被销毁。

> [!note] 从应用设计视角，blue/green 比 rolling 简单的地方：**任一时刻只有一个版本在服务**。

#### 7.2.2 Rolling upgrades（p178）

**流程**（图 7.6）：把当前版本实例**取下一批** → 起**一批新版本**补上 → **生产流量同时打在 v1 与 v2 上** → 第一批稳定后换下一批 → 直到全部替换。

> [!note] 滚动升级期间，**应用流量会由同一 app 的不同版本处理**。

**这条 NOTE 的分量**：所有实例必须「集体地」行动，无论哪个实例响应，调用结果都应相同。**这是你（架构师/开发者）的设计责任**。
> [!warning] 严酷但重要的推论
> 这一点**未必总能做到**；但**只有**在设计中实现了这个特性，**滚动升级这种部署模式才对你可用**。做不到 → 只能用 blue/green。

> [!info] 建议复习原书图表：第 178 页 - 图 7-6
> 升级中生产流量被路由到**多于一个版本**。核心结论：app 必须能作为单一逻辑整体运作，**即使请求被分发到不同版本**。

#### 7.2.3 Parallel deployments（p179）

**问题**：既然 blue/green 与 rolling 的**终态相同**（所有实例换成新版本），那为 rolling 多花的功夫值吗？作者给两条：

| # | 收益 | 细节 |
|---|---|---|
| 1 | **资源** | blue/green 在升级期间为保持容量稳定，green 需要**和 blue 一样多**的实例 → 峰值**双倍**；只有切流后才能释放旧的。Rolling 由你选 **batch size（每批替换多少实例）**，从而**控制升级所需资源**（见图 7.7） |
| 2 | **敏捷性** | 允许多版本并存的设计还带来别的好处——见下 |

**敏捷性论证**：
- 要求所有微服务**lockstep 升级**，会直接扼杀演进速度——这正是过去那种**噩梦般的甘特图**（几十上百个跨组件/跨团队的依赖，投产前强制对齐）的来源（Wikipedia Gantt chart: <http://mng.bz/O2za>）。
- 若你的 app 设计成**多版本可并存**，就可以让**部分消费者用旧版、部分用新版**——这叫 **parallel deploys**。
- **另一个用例：实验**。作者常举电商推荐引擎的例子（她推测 Amazon 同时跑多个版本）：给同一模型/算法做**轻微调整**，产生不同的点击率与购买量，跑一段时间分析结果，保留表现更好的那个。

> [!note] **Running App Version = Version of Deployable Artifact + Version of the App Config**
> 运行中的版本由「可部署产物的版本」+「应用配置的版本」共同构成。前者由**构建流水线**控制；后者通过**源码控制**管理（用 Git 时可直接用 **commit SHA** 作为版本号）。

**本节三点小结**：
1. 即使在升级这类生命周期事件中，多实例也必须**集体行动**；
2. 允许多版本并存的设计 → 使 rolling 成为可能（并带来其它好处）；
3. Rolling 相比 blue/green 有资源等收益。

> [!warning] 单向兼容关系（必考）
> **任何支持 rolling 的 app，也可以用 blue/green 方式部署；反之不成立。**
> 因为 rolling 要求 app 能容忍不同版本/配置同时运行；而 blue/green 任一时刻只有一个版本在服务，不需要这种特殊处理。

> [!info] 建议复习原书图表：第 180 页 - 图 7-7
> 资源需求对比：blue/green 在升级中 Posts API 需要**双倍**资源；rolling 全过程中资源需求**基本持平**。核心结论：选择 blue/green 还是 rolling，首要权衡是**升级期的资源开销**。

### 7.3 Coordinating across different app lifecycles（p181）

**问题**：生命周期事件不只影响被操作的那个 app，还会影响**依赖它的其它 app**。回到图 7.3——那两个实例行为不一致，说明这个 app **不能**滚动升级；改用 blue/green 让 Posts 换新 secret 之后，**新问题来了**：Connections' Posts 作为 Posts 的客户端，仍发旧 secret。

**为什么不能用「事务」**（脚注 2：把所有依赖方一起更新所导致的停机，也是一种「事务」，**显然不是零停机**）：
- 你的软件是**分布式系统**，保持**自治（autonomy）**是云原生各 app 的重要特征；
- 若客户端与服务只能 lockstep 更新，你就**丢掉了大量自治**。

> [!note] 设计准则（p183）
> 你必须设计 app 并**文档化 API**，使得对依赖服务有影响的生命周期事件：**被消除**，或**被最小化**，或**能被那些客户端适配**。

**朴素方案的两难**（p183）：

| 顺序 | 结果 |
|---|---|
| 先更新 Posts | 来自 Connections' Posts 的旧 secret 请求**失败** |
| 先更新 Connections' Posts | 它开始发新 secret，而 Posts 还是旧的 → **失败** |
| 同时更新 | 不是零停机（已排除） |

**正确解法：凭据轮换的分阶段模式**（图 7.9，四步）：

| 阶段 | 动作 | 此刻服务端接受的凭据 | 客户端发送 | 结果 |
|---|---|---|---|---|
| 0 起始 | — | `theFirstSecret` | `theFirstSecret` | 稳定 |
| 1 升级 Posts | 给**可接受凭据列表**加入新凭据 | `theSecondSecret,theFirstSecret` | `theFirstSecret`（旧） | **成功**（旧仍在列表里） |
| 2 升级 Connections' Posts | 客户端**替换为新凭据** | `theSecondSecret,theFirstSecret` | `theSecondSecret` | **成功**（新已在列表里） |
| 3 再升级 Posts | **移除旧凭据** | `theSecondSecret` | `theSecondSecret` | 完成 |

> [!tip] 授权语义
> **列表中的任一凭据都允许访问**；多数情况下列表**限制为两个**。

> [!warning] 需要「忘掉」的老直觉
> 这个流程涉及**大量重新部署**，每次都伴随实例的销毁与新建——老软件人会本能反感。但这些旧直觉**必须被忘掉**：云原生 app 就是为这种**短暂性（ephemerality）**而设计的（变化是常态，不是例外），并且我们可以**利用**它让软件更健壮、更可管理。

**与 rolling 的兼容性**：该设计同时允许各 app 用 rolling 方式升级——
- 第 1 阶段：Connections' Posts 用旧 secret，而 Posts 的**新旧实例都接受**（新实例已加入新 secret）；
- 第 2 阶段：Connections' Posts 的**部分实例发旧、部分发新**，Posts 两者都接受（图 7.10）；
- 第 3 阶段：客户端全量更新后只发新凭据，第二次升级 Posts 时新旧版本都成功。

> [!info] 建议复习原书图表：第 182 页 - 图 7-8
> 升级前软件稳定；Posts 升级（含 secret 变更）后，Connections' Posts 仍在发不再被接受的 secret → **软件被我们自己搞坏了**。核心结论：生命周期事件必须**跨组件协调**。

> [!info] 建议复习原书图表：第 184 页 - 图 7-9
> 用**一系列**独立的 app 生命周期事件（roll Posts → roll Connections' Posts → 再 roll Posts）完成一次凭据轮换。核心结论：这些事件**不必跑在任何「事务」里**，只需**轻度协调**即可实现零停机。

> [!info] 建议复习原书图表：第 185 页 - 图 7-10
> 在 Connections' Posts 滚动升级期间，不同实例发送**不同 secret**。核心结论：因为该阶段**两个 secret 都被接受**，来自任一实例的请求都会成功——**app 是被专门设计来支持这种生命周期方式的**。

### 7.4 Let's see this in action: Credential rotation and app lifecycle（p185）

**目标**：把第 6 章结尾那个「旧值被发送、新值被期待」的 gotcha 修掉。

```bash
git checkout master
cd cloudnative-applifecycle
```

**拓扑**：每个 app 两个实例；起始状态各实例内的凭据一致，且跨 Connections' Posts / Connections / Posts 协调一致。三者都经配置服务器从**同一个** `mycookbook.properties`（在 GitHub 里）取配置——注意这是**三个 app 组成的「My Cookbook」这整套软件**的配置文件。

**Listing 7.1 `Utils.java`（p186，服务端持有多个 secret）**：

```java
public class Utils implements
         ApplicationContextAware, ApplicationListener<ApplicationEvent> {
    // <lines omitted for brevity>
    @Value("${com.corneliadavis.cloudnative.posts.secrets}")
    private String configuredSecretsIn;
    private Set<String> configSecrets;
    // <lines omitted for brevity>
    @Override
    public void onApplicationEvent(ApplicationEvent applicationEvent) {
        if (applicationEvent instanceof ServletWebServerInitializedEvent) {
            ServletWebServerInitializedEvent
                servletWebServerInitializedEvent
                    = (ServletWebServerInitializedEvent) applicationEvent;
            this.port = servletWebServerInitializedEvent…
        } else if (applicationEvent instanceof ApplicationPreparedEvent) {
            configSecrets = new HashSet<>();
            String secrets[] = configuredSecretsIn.split(",");
            for (int i=0; i<secrets.length; i++)
                configSecrets.add(secrets[i].trim());
            logger.info(ipTag()
                         + "Posts Service initialized with secret(s): "
                         + configuredSecretsIn);
        }
    }
    public String ipTag() { return "[" + ip + ":" + port +"] "; }
    public boolean isValidSecret(String secret) {
        return configSecrets.contains(secret);
    }
    // The following method is included only to facilitate some
    // logging that wouldn’t exist in production.
    public String validSecrets() {
        String result = "";
        for (String s : configSecrets)
            result += s + ",";
        return result;
    }
}
```

> [!note] 关键机制
> `ApplicationPreparedEvent` 在**应用完成初始化**时触发；此时 `configuredSecretsIn`（来自配置服务器的 `com.corneliadavis.cloudnative.posts.secrets`）已注入，把它按逗号切分放进 `Set<String>`，于是 `isValidSecret` 的判定就退化为一次 `contains`。

**Listing 7.2 `PostsController.java` 方法（p187）**：

```java
    @RequestMapping(method = RequestMethod.GET, value="/posts")
    public Iterable<Post> getPostsByUserId(
        @RequestParam(value="userIds", required=false) String userIds,
        @RequestParam(value="secret", required=true) String secret,
        HttpServletResponse response) {
        Iterable<Post> posts;
        if (utils.isValidSecret(secret)) {
            logger.info(utils.ipTag()
                + "Accessing posts using secret " + secret);
            if (userIds == null) {
                logger.info(utils.ipTag() + "getting all posts");
                posts = postRepository.findAll();
                return posts;
            } else {
                ArrayList<Post> postsForUsers = new ArrayList<Post>();
                String userId[] = userIds.split(",");
                for (int i = 0; i < userId.length; i++) {
                    logger.info(utils.ipTag()
                        + "getting posts for userId " + userId[i]);
                    posts = postRepository.findByUserId(
                                       Long.parseLong(userId[i]));
                    posts.forEach(post -> postsForUsers.add(post));
                }
                return postsForUsers;
            }
        } else {
            logger.info(utils.ipTag()
               + "Attempt to access Post service with secret " + secret
               + " (expecting one of " + utils.validSecrets() + ")");
            response.setStatus(401);
            return null;
        }
    }
```

> [!note] 服务端模式的两块拼图
> ① secrets 在**应用启动时**被配置进来；② 为支持零停机轮换，服务**同时接受多于一个有效 secret**。Connections 服务的结构**完全相同**。

**Listing 7.3 `ConnectionsPostsController.java` 方法（p188，客户端）**：

```java
    @RequestMapping(method = RequestMethod.GET, value="/Connections' Posts")
    public Iterable<PostSummary> getByUsername(
        @CookieValue(value = "userToken", required=false) String token,
        HttpServletResponse response) {
        // <lines omitted for brevity>
                // get connections
                String secretQueryParam
                    = "?secret=" + utils.getConnectionsSecret();
                ResponseEntity<ConnectionResult[]> respConns
                    = restTemplate.getForEntity(
                         connectionsUrl + username + secretQueryParam,
                         ConnectionResult[].class);
                // <lines omitted for brevity>
                secretQueryParam = "&secret=" + utils.getPostsSecret();
                // get posts for those connections
                ResponseEntity<PostResult[]> respPosts
                   = restTemplate.getForEntity(
                        postsUrl + ids + secretQueryParam,
                        PostResult[].class);
                // <lines omitted for brevity>
    }
```

**Listing 7.4 ConnectionsPosts 服务的 `Utils` 方法（p189，客户端只取第一个）**：

```java
@Override
public void onApplicationEvent(ApplicationEvent applicationEvent) {
    if (applicationEvent instanceof ServletWebServerInitializedEvent) {
            ServletWebServerInitializedEvent
                servletWebServerInitializedEvent
                    = (ServletWebServerInitializedEvent) applicationEvent;
            this.port = servletWebServerInitializedEvent...;
    } else if (applicationEvent instanceof ApplicationPreparedEvent) {
        connectionsSecret = connectionsSecretsIn.split(",")[0];
        postsSecret = postsSecretsIn.split(",")[0];
        logger.info(ipTag()
            + "Connection Posts Service initialized with Post secret: "
            + postsSecret + " and Connections secret: "
            + connectionsSecret);
    }
}
```

> [!warning] 一个必须写进文档的**运维约定**（易错点）
> 配置里 `...secrets` 可以是一串列表，但 **Connections' Posts 只需要最新的那一个**。做法是 `split(",")[0]`——**约定「最新的 secret 永远在列表第一个位置」**。这条**必须写进 Connections' Posts 服务的文档**，否则轮换会失败。
> 也就是说：**配置进 app 的属性是单个 secret，尽管属性文件里携带了多个**。

**准备与运行（p189–p192）**：工具同前（Maven、Git、Java 1.8\*、Docker\*、mysql CLI、redis-cli、Minikube；\*仅当你自己构建镜像时才需要）。

```bash
git checkout master
cd cloudnative-applifecycle
mvn clean install          # 可选
./deleteDeploymentComplete.sh
$ kubectl get all
NAME                         READY   STATUS    RESTARTS   AGE
pod/mysql-75d7b44cd6-s8zcr   1/1     Running   0          70m
pod/redis-6bb75866cd-kf99k   1/1     Running   0          72m
pod/sccs-787888bfc-x9p2m     1/1     Running   0          73m
NAME                         TYPE      CLUSTER-IP     EXTERNAL-IP  PORT(S)
service/connections-svc      NodePort  10.103.148.230 <none> 80:30955/TCP
service/connectionsposts-svc NodePort  10.104.253.33  <none> 80:31742/TCP
service/kubernetes           ClusterIP 10.96.0.1      <none> 443/TCP
service/mysql-svc            NodePort  10.107.78.72   <none> 3306:30917/TCP
service/posts-svc            NodePort  10.110.192.11  <none> 80:32119/TCP
service/redis-svc            NodePort  10.108.83.115  <none> 6379:31537/TCP
service/sccs-svc             NodePort  10.107.16.107  <none> 8888:30455/TCP
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/mysql   1/1     1            1           70m
deployment.apps/redis   1/1     1            1           72m
deployment.apps/sccs    1/1     1            1           73m
```

> [!tip] 注意本次的清场脚本说明
> 无参=只删三个微服务 deployment；`all`=连 MySQL/Redis 一起删。**不会删除 Kubernetes service**——这样能省掉重新往各 manifest 里配 URL 的步骤。

**部署**（注意这次用的是 **`kubectl apply`**，不是 `create`）：

```bash
kubectl apply -f cookbook-deployment-connections.yaml
kubectl apply -f cookbook-deployment-posts.yaml
kubectl apply -f cookbook-deployment-connectionsposts.yaml
```

**测试**：Posts/Connections 需要 secret 走 query string；Connections' Posts 需先登录。

```bash
curl -i $(minikube service --url connections-svc)/connections?secret=anyval
curl -i $(minikube service --url connections-svc)/users?secret=anyvalue
curl -i $(minikube service --url posts-svc)/posts?secret=foobar
curl -X POST -i -c cookie \
   $(minikube service --url connectionsposts-svc)/login?username=cdavisafc
curl -b cookie \
   $(minikube service --url connectionsposts-svc)/connectionsposts
```

> [!tip] 查当前生效 secret 的小技巧（p192）
> 用一个瞎编的 secret 去 curl（`?secret=anyvalue`），然后**看日志**——因为示例会把被接受的值打进日志。

**第 1 阶段：给 Posts 加新 secret（p192–193）**

```properties
# 改前
com.corneliadavis.cloudnative.posts.secrets=originalSecret
# 改后：把新 secret 加到列表最前
com.corneliadavis.cloudnative.posts.secrets=newSecret,originalSecret
```

提交并 push 到 GitHub。然后**触发滚动**——关键点：

> [!warning] 配置经 SCCS 变更，**Kubernetes 看不见**
> 因为属性变更是经配置服务器下发的，K8s 并不知情，所以你**必须做点什么**让 K8s 去轮换实例。作者用的技巧：在 deployment YAML 里放一个 env 变量，**想滚动时就 bump 它的值**。

```yaml
          - name: VERSIONING_TRIGGER
            value: "1"
```

```bash
watch kubectl get pods                       # 另开终端观察
kubectl apply -f cookbook-deployment-posts.yaml
curl -i $(minikube service --url posts-svc)/posts?secret=aBadSecret
```

日志里会看到：

```
Attempt to access Post service with secret aBadSecret (expecting one of
newSecret,oldSecret,)
```

> [!note] 再次提醒：真实系统**绝不**把 secret 打进日志；示例这么做只是为了便于演练。

**第 2 阶段：滚动客户端（p193–194）**——GitHub 配置已改，只需 bump `cookbook-deployment-connectionsposts.yaml` 里的 `VERSIONING_TRIGGER`，然后 `kubectl apply -f cookbook-deployment-connectionsposts.yaml`。升级**期间及之后**都可以调用 Connections' Posts：取决于路由到哪个实例，发的是旧 secret 或新 secret；**由于实现的模式，一切照常工作**。

**第 3 阶段：移除旧 secret（p194）**——改配置（别忘了 commit + push）、bump `VERSIONING_TRIGGER`、`kubectl apply -f cookbook-deployment-posts.yaml`。滚动完成后，轮换完毕。

> [!tip] 全节收束
> 你刚刚在**完全零停机**的前提下完成了一次升级，并且**用上了 rolling 升级**（K8s 内置的生命周期自动化）——**前提是你的软件被专门设计成支持它**。

### 7.5 Dealing with ephemeral runtime environments（p194）

**核心考点**：运行时环境被不断销毁重建，带来两个话题：**(1) troubleshooting**、**(2) repeatability**。

**repeatability（可复现性）**：应用部署（**部署的具体 bits、运行方式、运行上下文**）必须 **100% 可复现**。

> [!warning] 为什么最好的平台**不允许 ssh 进运行时环境**
> 就是为了**确保你造不出一个不可复现的运行实例**。设想你能 ssh 进去：为了排查开了监控端口、装了额外包；修好后你（作为负责任的工程师）回到源码/配置里做了相应改动，然后**让那个容器继续跑**——它现在就是一个 **snowflake**：只有它恰好拥有「刚刚好」的配置。等它被替换（原因多得很），新实例**可能**又把老问题带回来。
> **限制会造出 snowflake 的操作，能极大提升部署的可管理性。**

**troubleshooting**：不能 ssh，那怎么排查？→ **日志与指标**。

**Twelve-Factor #11：Treat logs as event streams**

| 要点 | 说明 |
|---|---|
| 目的 | 为日志数据的「发布」建立**契约/API**，让平台在**保持对生命周期的控制**的同时负责把数据变得可用 |
| 为什么是 stdout/stderr | 与 env 变量同理：**几乎每个运行时环境都有**，每种语言/框架都支持写；而且**简单**——不必去找 bespoke 目录下的日志文件，也不必做 log rotation |
| **Punch line** | **把日志写到 stdout 和 stderr** |
| 但别走极端 | 不是让你满代码 `System.out`。Log4j / Logback 这类日志框架存在的理由依然成立——它们**可以被配置**（且常常默认）把输出导向 stdout/stderr |

**生命周期带来的额外扭曲**：等你开始排查时，**出问题的那个实例可能已经不存在了**（app 崩溃 → 容器多半已被丢弃，新实例顶上）。

**指标（metrics）没那么直白**：指标数据**天生比日志更结构化**，且在不同应用/平台间差异很大，**没有一套**平台可围绕其构建全部洞察的指标集。不过已有一些**事实标准**的实践与工具浮现——**第 11 章**覆盖。

> [!warning] 一句话划责任
> 云原生世界里，**人不控制应用生命周期，系统控制**（最好情况下是 K8s、Cloud Foundry 这类**智能系统**）。系统要求**强得多的契约/API**，而**你**负责让你的应用满足这些契约。可观测性数据的处理，也和核心业务逻辑一样，必须考虑生命周期的高度动态性。

### 7.6 Visibility of app lifecycle state（p196）

**问题**：一个 app 需要**知道另一个 app 的生命周期事件**。例子：每当 Posts 的 **Kubernetes service**（不是 pod）被重建，你就得用新 URL 重新部署 Connections' Posts——如果后者能**自动**更新，体验会好得多。

> [!info] 建议复习原书图表：第 196 页 - 图 7-11
> 生命周期图里 `Started` 处冒出一个气泡 "**Here I am!**"。核心结论：**应用启动是一个重要事件**，云原生软件里许多其它组件都会关心它。

> [!info] 建议复习原书图表：第 197 页 - 图 7-12
> Connections' Posts 原先连 `10.24.1.35`；新的 Posts 实例在 `10.24.1.128` 启动并**广播自己的存在**，经一团 "magic" 把新 IP 传给 Connections' Posts。核心结论：**广播生命周期事件是 app 的责任，适配这些变化是消费方的责任**。

> [!note] 责任归属（作者的坦白）
> 前面有点含糊地暗示「你」负责广播/消费。完整答案比较复杂（后续章节展开），**简短答案**是：如果你用的是云原生应用平台，**这些通常由平台代劳**。此刻只要**意识到这个依赖**即可。

**关键转折：广播只是「优化」**（p198）

> [!question] 一堆高度分布、跑在不可靠网络上的组件，靠广播事件抵达所有关心方——这靠谱吗？
> **作者自答**：图 7.12 那种广播事件**应当被视为一种优化**。我之所以先讲优化，是因为它把挑战展示得很漂亮。现实是：
> - 生命周期事件**不会总是被生成**；
> - 生成了也**有时会丢失**；
> - 没丢，也**有时不会被本该响应的组件识别或处理**。

> [!info] 建议复习原书图表：第 198 页 - 图 7-13
> 远比图 7.1/7.11 真实的生命周期状态机：`Deployed → Starting → Started and responsive` / `Started and unresponsive` / `Crashed → Shutting down → Gone`。标注语很传神："Here I am!"、"Here I am! (except not really)"、"I am leaving"、"Oops—would have loved to tell you before I left"。核心结论：**happy path 才有机会广播；出问题时，状态变更广播会不正确，甚至根本不会生成**。

**解法：health endpoints + health checks/responders（控制回路）**

| 角色 | 说明 |
|---|---|
| **health endpoint** | 呈现**代表 app 状态的数据**（你可能需要确认到 DB 等持久服务的连接是否正常） |
| **health check / responder** | 某种**控制回路**，去**探询**该状态并**据此行动** |
| **为什么能补上广播的缺陷** | **用冗余来补**：控制回路**持续**探询（如每 10 秒），一次或几次通信因瞬时抖动失败，**下一次会成功**，系统继续运作 → 又一个**最终一致性**的例子 |

> [!info] 建议复习原书图表：第 200 页 - 图 7-14
> 两张时序图。场景 1（`When all is well`）：`HTTP GET → 200 OK → Wait for interval → 再问`；控制回路什么都不做。场景 2（`When something is amok`）：`HTTP GET → 500 or no response`；`Remediate? Not yet` → 再问 → `Remediate? Yes!` → 执行某种修复。核心结论：**控制回路提供冗余，补偿系统中的「glitch」**；单次失败不一定触发修复，**重复失败才会**。

> [!warning] 责任切分（必考）
> **控制回路来自平台**（Kubernetes、Cloud Foundry 等）——*「如果你的应用平台没有这类控制回路，它就不是一个云原生平台」*。
> **你负责的是**：实现**准确反映 app 状态**的 health endpoint，并构建「可以通过新建实例来修好」的 app。至于「修复」这件事——那正是本书的主题。

#### 7.6.1 Let's see this in action: Health endpoints and probes（p201）

**Listing 7.5 `Posts_Controller.java` 方法（p201）**——「被感染」的健康端点：

```java
    @RequestMapping(method = RequestMethod.GET, value="/healthz")
    public void healthCheck(HttpServletResponse response)
                                           throws InterruptedException {
        if (this.isHealthy) response.setStatus(200);
        else Thread.sleep(400000);
    }
```

> [!note] 这个示例是「刻意做作（slightly contrived）」的
> 它只检查一个 Boolean 成员：为 `true`（默认）返回 200；为 `false` 就 `Thread.sleep(400000)`，**使应用事实上无响应** → 把实例置于 **Started and Unresponsive** 状态。

**Listing 7.6 `cookbook-deployment-posts.yaml` 节选（p201）**——控制回路由 K8s 提供：

```yaml
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 5
```

| 参数 | 值 | 含义 |
|---|---|---|
| `httpGet.path` / `port` | `/healthz` / `8080` | 每 5 秒向该 pod 的 `/healthz` 发一次 HTTP GET（K8s 也支持 **TCP liveness probe**） |
| `initialDelaySeconds` | `60` | 新 pod 启动后**等 60 秒**再启动控制回路，给服务初始化留时间 |
| `periodSeconds` | `5` | 探询间隔 5 秒 |
| 触发条件 | 错误状态码**或**无响应 | **重启容器** |

**实测（p202–203）**：

```bash
$ kubectl logs -f posts-439493379-0w7hx
$ kubectl logs -f posts-439493379-hfzt1
$ curl $(minikube service --url posts-svc)/posts?secret=newSecret
[
  {
    "id": 7,
    "date": "2019-02-17T05:42:51.000+0000",
    "userId": 2,
    "title": "Chicken Pho",
    "body": "This is my attempt to re-create what I ate in Vietnam..."
  },
  {
    "id": 9,
    "date": "2019-02-17T05:42:51.000+0000",
    "userId": 1,
    "title": "Whole Orange Cake",
    "body": "That's right, you blend up whole oranges, rind and all..."
  },
  {
    "id": 10,
    "date": "2019-02-17T05:42:51.000+0000",
    "userId": 1,
    "title": "German Dumplings (Kloesse)",
    "body": "Russet potatoes, flour (gluten free!) and more..."
  },
  {
    "id": 11,
    "date": "2019-02-17T05:42:51.000+0000",
    "userId": 3,
    "title": "French Press Lattes",
    "body": "We've figured out how to make these dairy free, but just as
    ➥ good!..."
  }
]
$ curl -i $(minikube service --url posts-svc)/healthz
HTTP/1.1 200
X-Application-Context: mycookbook
Content-Length: 0
Date: S un, 17 Feb 2019 06:13:34 GMT
```

让实例「生病」：

```bash
$ curl -i -X POST $(minikube service --url posts-svc)/infect
```

> 5 到 10 秒内，两条日志流中的**一条**会开始输出关闭日志（Spring context closing、JMX unregistering、JPA EntityManagerFactory closing），随后**日志流会话终止**——因为所连接的容器没了。

```
... ConfigServletWebServerApplicationContext : Closing
➥ org.springframework.boot.web.servlet.context.AnnotationConfigServletWeb
➥ ServerApplicationContext@27c20538: startup date [Sun Feb 17 06:03:15 GMT
➥ 2019]; parent: org.springframework.context.annotation.AnnotationConfig
➥ ApplicationContext@2fc14f68
... o.s.j.e.a.AnnotationMBeanExporter : Unregistering JMX-exposed beans on
➥ shutdown
... o.s.j.e.a.AnnotationMBeanExporter : Unregistering JMX-exposed beans
... j.LocalContainerEntityManagerFactoryBean : Closing JPA
➥ EntityManagerFactory for persistence unit 'default'
```

控制回路**还**做了另一件事：在**新容器**里起了新实例。

```bash
$ kubectl logs -f posts-5876ffd568-gr5bf
```

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.0.6.RELEASE)
...
... o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s):
➥ 8080 (http) with context path ''
... c.c.c.config.CloudnativeApplication      : Started
➥ CloudnativeApplication in 15.74 seconds (JVM running for 16.605)
```

> [!warning] 易错点：pod 名**不变**
> 因为 **Kubernetes 只重启容器、不重建 pod**，所以 pod 名字保持不变——你要用**同一个** pod 名再 `kubectl logs` 一次，就能看到新容器的启动日志。

**另一种实现：心跳广播（p204）**。本节讲的是**轮询**，但**广播 heartbeat 的控制回路**是另一种实现：组件持续广播自己的生命周期状态，关心它的实体监听并响应。**回看第 4 章——这就是一个**事件驱动**模式**。两种做法的关键相同点：**控制回路提供冗余，补偿分布式系统固有的不确定性**。

### 7.7 Serverless（p204）

**核心考点**：不是 serverless 专著，但在「应用生命周期」这章看一眼，能让你更深理解云原生的某些要素。

| 概念 | 说明 |
|---|---|
| 名字是个 misnomer | 函数**当然跑在服务器上**，只是**开发者完全不关心这些细节**，由 serverless 系统全包 |
| 目标 | 开发效率 + **运营效率与经济**（多数 serverless 系统**只在函数执行期间计费**） |
| 关注点 | **serverless 平台本身就是一种云原生平台** |

**从生命周期看（图 7.15，p204）**：只有在有事件要处理时才运行——**请求进来** → 供给环境 → 部署并启动 app → 处理 → **销毁环境**。

> [!info] 建议复习原书图表：第 204 页 - 图 7.15
> 一次函数调用走完**全部**生命周期阶段（Environment provisioned → App deployed → Starting → Started → Response → Stopped → Environment deprovisioned），标注了 `Latency` 与 `Request processing complete`。核心结论：**不寻常之处在于——从供给到销毁的全部阶段，每一次调用都要走一遍**。

> [!tip] 作者最喜欢 serverless 的地方
> 这种**极端**放大了云原生软件的模式。例如：运行时环境每次调用都被完全重建 → app **永远、永远不能**依赖前一次调用留下的内部状态。**Buh-bye, sticky sessions**（这是对第 5 章 sticky sessions 的再次判死刑）。

**效率与延迟（图 7.16，p205）**：

> [!info] 建议复习原书图表：第 205 页 - 图 7-16
> 生命周期早期阶段标注 **"Platform optimizes"**（环境供给、app 部署）、后段标注 **"Developer optimizes"**（app 启动与实际执行）。核心结论：平台负责把供给与部署做快（多基于容器 + 利于快速部署的产物格式），**开发者只对「启动 + 执行」负责并可优化**。

**适用与不适用场景（判据）**：

| 场景 | 判据 | 建议 |
|---|---|---|
| **不适合** | 执行时间很短、且被**持续不断地**请求；尤其**启动成本 > 执行成本** | 不如起若干个常驻实例 |
| **适合** | 执行**不频繁**，且**运行时间远长于**供给+部署+启动的时间 | serverless 可能理想 |

**开发者的优化杠杆（p206）**：
1. **编程语言**：启动 JVM 可能要**数十秒**——若函数执行是**毫秒级**，那就糟透了。
2. **最小化运行时加载内容**：别把用不到的依赖打进去，否则你**白白为启动慢买单**。

> [!note] 现实中的优化（与原则的关系）
> 当今多数 serverless 平台会做优化以削弱纯生命周期的影响，例如**保留并复用**时间上相近的请求所用的 app 环境。但**在 serverless 里比在其它平台上更清楚的一点是：任何 app 都不应依赖这类特性**。→ 这正是作者喜欢 serverless 的原因之一：**它把「需要云原生模式」这件事照得清清楚楚**。

### Summary（p206）

- 云原生环境中必须思考 app 的生命周期，并把它当作**单一逻辑实体**对待——即便每个实例都有自己独立的生命周期。
- 必须仔细关注生命周期事件如何影响构成这套软件的**其它 app**。
- **只有**当多实例能容忍**不同配置同时运行**时，才能用 rolling；否则必须 blue/green。**两者都能零停机**。
- 精心构造的**凭据轮换模式**可以配合 rolling 完成。
- **有意地替换实例**能支撑这类模式——**就这么做，放下过去的偏见**。
- 应用日志应发往 **stdout / stderr**，多数云原生平台会在那里处理它们。
- 应用状态必须**可被获取**，以便维持系统健康、并让依赖方适配变化。
- **Serverless 是云原生处理的一种极端形式**，用到了本书覆盖的大部分模式。

> [!question] 第 7 章自测
> 1. 应用生命周期 vs SDLC 的区别？为什么「环境供给/销毁」被算进生命周期、而「产物创建」不算？
> 2. 四项运维关注点（manageability / resilience / cost management / responsiveness）各举一个与生命周期相关的例子。
> 3. "robots don't read release notes" 是什么意思？由此推出的开发者责任是什么？
> 4. 为什么「新配置 = 重建并重启 app」？作者为什么说 `/refresh` 是 hack（至少 3 条理由）？
> 5. 「管理功能必须在 LB 之后而不是之前」这句话怎么理解？
> 6. 为什么「运行时改配置」被立即排除？举出「不可复现状态」的例子。
> 7. blue/green 三步流程？它对应用设计最友好的一点是什么？
> 8. rolling 的流程？为什么它对应用设计提出了要求？
> 9. 公式 `Running App Version = ...` 是什么？两部分各由谁管理版本？
> 10. rolling 与 blue/green 的**单向兼容**关系是什么？为什么？
> 11. 7.2.3 里 rolling 优于 blue/green 的两点是什么？parallel deploys 的两个用例？
> 12. 为什么跨 app 的生命周期协调不能用「事务」？
> 13. 朴素轮换的两个失败顺序分别是什么？正确四步是什么？
> 14. 为什么客户端（Connections' Posts）只用 `split(",")[0]`？这条约定要写在哪？
> 15. 为什么 K8s 看不见经 SCCS 的配置变更？`VERSIONING_TRIGGER` 技巧是什么？
> 16. 为什么平台禁止 ssh 进运行时？snowflake 是怎么形成的？
> 17. Twelve-Factor #11 是什么？为什么是 stdout/stderr？为什么又不能退化成满地 `System.out`？
> 18. 为什么广播生命周期事件只是「优化」？事件会出哪三类问题？
> 19. health endpoint 与 health check/responder 的分工？责任在平台还是开发者？
> 20. Listing 7.6 的三个参数各是什么含义？为什么 pod 名在重启后不变？
> 21. 除了轮询，另一种实现是什么？它本质上属于哪种模式（回看第几章）？
> 22. serverless 的生命周期特点？为什么作者说 "Buh-bye, sticky sessions"？
> 23. serverless 的适用/不适用判据？开发者的两个优化杠杆？

---

## 第 8 章 Accessing apps: Services, routing, and service discovery（p207）

> [!abstract] 本章主线：把「单一逻辑实体」正式化为 **service**，然后解决它的左右两侧
> 前面几章一直在说「多实例要像一个逻辑实体那样行动」（无状态 → 第 5 章；配置一致 → 第 6 章；生命周期 → 第 7 章）。本章把这件事**形式化**，并因此能**消灭示例应用里那套脆弱的连接方式**。
>
> | service 抽象的两侧 | 术语 | 本章位置 |
> |---|---|---|
> | **左侧**（客户端如何找到/寻址服务） | **Service discovery（服务发现）** | 8.3 |
> | **右侧**（进来请求如何分发到不断变化的实例集） | **Dynamic routing（动态路由）/ load balancing** | 8.2 |
>
> 一句话：**服务 = 一组实例之上的单一逻辑实体**；软件 = **服务的组合**。

> [!info] 建议复习原书图表：第 208 页 - 图 8-1
> 三个 app 各有多个实例（原文图中标注 2 / 7 / 3 个实例）。核心结论：**每一组实例都必须作为一个单一逻辑实体运作**，否则软件行为不可预测。

> [!info] 建议复习原书图表：第 208 页 - 图 8-2
> 引入「逻辑实体」方框，并把里面的东西准确标为 **instance**。核心结论：**逻辑实体定义 app 的行为，该行为被期望于所有实例**。

> [!info] 建议复习原书图表：第 209 页 - 图 8-3
> 三个逻辑实体被命名为 **Posts service / Connections service / Connections' Posts service**，并由 Abundant Sunshine 首页消费。核心结论：**软件被定义为服务的组合**；每个服务由一组服务实例实现，实例通过本章的模式与服务关联。

### 8.1 The service abstraction（p210）

**核心考点**：之前「service」指的是你的代码使用的组件（数据库、消息总线）；这里指**被其它 app 使用的 app**——两者完全一致，因为 **app 通常就是被别的 app 使用的软件组件**。

> [!note] 重要的责任划分（p210）
> 围绕**服务寻址、路由、服务发现**的一些设计决策在**部署时**做出，另一些在**开发时**做出。
> 你的工作：确保实现**能支持不同的部署选项**；或者，如果你把某个模式**固化进实现本身**，就必须清楚理解这些选择的**后果**。

> [!info] 建议复习原书图表：第 210 页 - 图 8-4（作者说「你可能想在这一页夹个书签」，全章反复引用）
> 左侧 Client 经 **service address** 访问；进入 service 后经 **List of routes** 路由到某一实例。核心结论：**客户端找到依赖服务的手段 = 服务发现**；**保持路由表最新 = 动态路由**（实例数有时 2 个有时 10 个、IP 一直在变）。

#### 8.1.1 Service example: Googling（p211）

**核心考点**：用你每天都在做的事来解释服务抽象。

```bash
$ ping www.google.com
PING www.google.com (216.58.193.68): 56 data bytes
64 bytes from 216.58.193.68: icmp_seq=0 ttl=53 time=19.189 ms
```

| 环节 | 对应概念 |
|---|---|
| 你在浏览器里输入 `www.google.com` | 客户端按**名字**寻址服务 |
| DNS 把名字解析成 IP | **服务发现**的一部分 |
| 该 IP 上（几乎肯定）坐着负载均衡器，把流量分发给一批 Google 首页实例 | **动态路由**（服务端负载均衡） |
| 实例一直在变，所以路由列表必须持续更新 | 由 **Google 平台自己**（Borg）完成 |

> [!note] 延伸阅读：Google 2015 年 Borg 论文《Large-Scale Cluster Management at Google with Borg》<http://mng.bz/pgv5>

> [!info] 建议复习原书图表：第 212 页 - 图 8-5
> `Browser (URL=www.google.com)` → DNS（`www.google.com → 216.58.193.68`）→ Search service → 由 **Google Borg 平台**维护的 List of routes → 4 个 Search app instance。核心结论：**一个你每天做多次的简单操作，就把「名字寻址 + DNS 发现 + LB 路由 + 平台维护路由表」全套模式跑了一遍**。

#### 8.1.2 Service example: Our blog aggregator（p213）

**核心考点**：第二个例子说明两件事——① **没有服务发现**时会怎样；② 动态路由表维护的更多细节。

**没有服务发现的后果**：Connections' Posts 里硬编码了 Posts 的 URL，形如 `http://192.168.99.100:31930/posts?userIds=`。
> [!warning] 每次重建 Posts 服务，你就被迫重新配置 Connections' Posts（改 IP/端口）——因为你**没有使用服务发现**。本章结尾会修好它。

**右侧（路由）的做法——Kubernetes 的 tags and selectors**：
- 每个 Posts 实例被打上 key/value 标签 **`app:posts`**；
- service 通过 **selector** 定义：这个服务代表**所有带 `app:posts` 标签的实例**；
- Kubernetes 持续把路由列表保持最新，因此服务被访问时请求总能落到**当前**的某个实例。

> [!info] 建议复习原书图表：第 213 页 - 图 8-6
> Posts service 的 IP/端口 `192.168.99.100:31930` 被**硬编码进客户端**；路由列表 = 「带 `app:posts` 标签的实例集合」。核心结论：**没有服务发现，服务与客户端之间的绑定是脆弱的（brittle）**——服务 IP 一变，客户端就得重配。

### 8.2 Dynamic routing（p214）

**两个要素**：① 实例列表如何保持最新；② 流量如何被路由到这些实例（= **load balancing**）。两种做法：**server-side** 与 **client-side**。

#### 8.2.1 Server-side load balancing（p214）

**核心考点**：最常见、你最熟悉。有一个组件接收进来请求并转发到某个实例。现实中既有硬件/软件 LB（**F5、nginx、Cisco、Citrix**），也有各大云厂商的 LB 服务（Google / Amazon / Microsoft）。

- 一般在 **TCP/UDP 层**或 **HTTP 层**做；
- 选择算法（round-robin、random 等）细节**你完全不该关心**——**绝不要依赖这些细节**。

> [!warning] 再次判 sticky sessions 死刑
> 正如你不该让一个请求的处理依赖「前一个请求恰好落到同一实例」，你也**不该依赖实例被以某种特定顺序轮换**。负载均衡器常常允许打开 **session affinity（即 sticky sessions）**——**不要开**。**依赖 sticky sessions 的 app 不是云原生 app。**

**集中式 LB 的优缺点**：

| 优点 | 说明 |
|---|---|
| 技术成熟 | 这些 LB 实现演进了几十年，很健壮 |
| 易推理 | 集中式实现通常比高度分布式的更好理解 |
| 易配置 | 配置单个集中实体通常比配置高度分布式的更容易 |

| 缺点 | 缓解 |
|---|---|
| 单点故障 | 实际上服务端 LB **几乎总是以集群方式部署**，兼顾规模与弹性（见图 8.7） |

> [!info] 建议复习原书图表：第 215 页 - 图 8-7
> Client → **Load Balancer 集群** → 各 instance。核心结论：服务端负载均衡中，请求先经过 LB 集群，再由它把负载分发到服务实例。

#### 8.2.2 Client-side load balancing（p215）

**核心考点**：把「LB 集群」的想法推到极端——**把负载均衡组件广泛分布到客户端里**（图 8.8），每个客户端实例**自带**负载均衡能力。

**为什么流行**：微服务数量激增 → 网络请求数量同步激增；把 LB 拉进客户端**消掉一跳网络**，在规模上能带来可观的性能差异。

**实现路径**：几乎总要用框架——要么把库打进你的应用二进制（**Netflix Ribbon**，<https://github.com/Netflix/ribbon>），要么用 **sidecar**（**Istio**，<https://istio.io/>）。

> [!warning] 别急着「为了性能永远选客户端 LB」——四条代价
> 1. 若把库打包进代码，**客户端 LB 框架升级需要重新构建应用**。
> 2. 负载均衡功能的**配置可能更困难**。
> 3. 你要**学习**所选客户端 LB 的具体用法——你本来已很熟悉用久经考验的库发 TCP/HTTP 请求，现在要学**一个新协议**。
> 4. **最重要**：你会**限制应用的部署选项**。例如选了 Ribbon，就很难改用服务端 LB——而**企业策略往往在服务端 LB 上实施**。

**如何选**：通常由**企业标准**影响，也必然受开发团队内部达成的**架构原则**强烈影响。

#### 8.2.3 Route freshness（p216）

**核心考点**：表面简单（新实例来了加进去、实例没了删掉），但在高度分布、持续变化的环境中会变复杂。回想第 7 章的边缘情况——**一个应用在突然崩溃前来不及宣告即将离开**。若路由表的准确性依赖「这类边缘情况永不发生」，系统就跑不好。

> [!tip] 答案还是**控制回路**（又一个控制回路！）
> 核心是一个**持续评估部署的实际状态、并确保该现实被反映进路由表**的控制回路。**平台提供核心能力，你的工作是让 app 呈现平台所需的信息**。对 route freshness 而言意味着两点：
> 1. 提供信息，使平台能建立**系统实际状态的准确模型**；
> 2. 提供一种**识别实现某服务的实例**的手段。

- **第 1 点**已在第 7 章覆盖：你负责实现**健康检查端点**，并让平台（K8s）配置 **probes** 去探询它们 → 用于构建系统状态模型。
- **第 2 点**在 Kubernetes 里用 **tags and selectors**。

**Listing：Posts 的 deployment manifest 节选（图 8.9，p217）**：

```yaml
kind: Service
apiVersion: v1
metadata:
  name: posts-svc
spec:
  selector:
    app: posts
  ports:
  - protocol: "TCP"
    port: 80
    targetPort: 8080
  type: NodePort
---
apiVersion: apps/v1beta1
kind: Deployment
metadata:
  name: posts
  labels:
    app: posts
spec:
  replicas: 2
  selector:
    matchLabels:
      app: posts
  template:
    metadata:
      labels:
        app: posts
    spec:
      containers:
      - name: posts
        image: cdavisafc/cloudnative-applifecycle-posts
```

> 三处对应关系：① `kind: Service` + `selector: app: posts` = 抽象服务；② selector 指定「所有带 `app:posts` 的实例」；③ Deployment 的 `template.metadata.labels` 给**每个实例**打上 `app:posts`（K8s 启动实例时附上该元数据）。

> [!info] 建议复习原书图表：第 217 页 - 图 8-9
> Service 与 Deployment 两段 manifest 对照，标注三处作用。核心结论：**路由列表由一个控制回路维护**——它用 service selector 去查询「符合某条件的实例」（此处即标签 `app:posts`）。

**Minikube 里的具体实现（p218）**：
> [!warning] 别把「服务」当成负载均衡器
> 图 8.6 里那个 service 只是**抽象**。在我们的 Minikube 部署里，负载均衡由 **Kube Proxy** 的**单个实例**实现（Minikube 是非生产部署，单点故障可接受）。Kube Proxy 就是一个**代理**：接收进来请求并路由到合适的后端。

> [!info] 建议复习原书图表：第 218 页 - 图 8-10
> Minikube VM 上 Kube proxy 监听 `192.168.99.100:31930`，路由列表 `{172.17.0.4, 172.17.0.6, 172.17.0.8, 172.17.0.10}` 由 **Kubernetes replication controller** 持续更新。核心结论：**这是服务端负载均衡的一种实现**；每个实例有自己的 IP，控制回路持续按标签查询实例集。

**左侧为什么脆**：创建 Posts service 时，Minikube**动态分配**了一个 Kube proxy 监听端口；你一直在用「Minikube VM 的 IP + 这个端口」访问服务。**服务地址一变，客户端就得重配**——因为没有用任何服务发现。

### 8.3 Service discovery（p219）

**核心考点**：你需要的只是一个**把客户端与其依赖服务的（会变化的）地址松耦合**的简单抽象——**一个命名服务（naming service）**就够了。

**模式的两部分**：
1. 有一种方式把条目**放进**命名服务；
2. 有一种方式**给定名字取回地址**。

听起来像一个简单的 map；一旦放到分布式系统语境里就变棘手。好消息：**你不必自己解决**——命名系统到处都是，你的工作只是**有效使用它们**。

**命名系统在云原生语境下的特性（p219）**：

| 特性 | 说明 |
|---|---|
| 本身是**复制的分布式系统** | 高度分布拓扑里，可独立运作的副本至关重要 |
| **倾向于 A 而非 C** | 不想展开 **CAP 定理**细节的情况下：命名服务通常配置为**favor availability over consistency** |
| 为什么这个选择合适 | 客户端**不做名字解析就根本无法触达服务**；且大多数时候答案是准确的 → 选 A 更好 |
| 代价 | 答案**可能是陈旧的（stale）**，客户端**必须考虑这种可能** |

> [!note] CAP 定理脚注（p219）：由计算机科学家 **Eric Brewer** 证明——Consistency、Availability、Partition-tolerance（CAP）三者中，分布式数据存储**只能同时实现两个**。参见 <http://mng.bz/DVlV>。

**陈旧答案何时出现**：服务在新地址可用、或不再在旧地址可用，但**最新信息尚未传播到整个系统**，回答你这个问题的那个命名服务节点有点过时。**构造良好的命名系统会最小化这种不一致窗口**。

**补偿行为：重试 + 回查 DNS**（图 8.12，p221）

| 场景 | 行为 | 结果 |
|---|---|---|
| **场景 1：盲目重试** | 客户端查 DNS 拿到**已被销毁实例**的 IP → 请求超时 → 再重试 1~2 次 → 仍然超时 | **最终失败** |
| **场景 2：增强的重试协议** | 失败几次后**重新问一次 DNS** → 此时 DNS 已更新 → 拿到**新 IP** → 请求成功 | **成功** |

> [!tip] 责任归属
> 取决于你客户端代码里用的框架——**这个协议可能由框架透明地替你实现**。重要的是**你必须清楚自己是否 personally responsible**。

> [!warning] 更危险的情况：旧 IP 上确实有服务，但是**另一个**服务
> 简短答案：**命名服务永远、永远不应被用作安全实现**。服务实现/部署必须自己实现**访问控制**机制。有了它，客户端访问到陈旧 IP 时会收到「拒绝访问」的错误，并可据此**回查命名服务**拿新 IP 再重试。

> [!info] 建议复习原书图表：第 219 页 - 图 8-11
> 三步：① 客户端按名字寻址（`Dependent-service = "service-name"`）→ ② 查 DNS 得 IP → ③ 向该 IP 发请求。核心结论：**服务发现协议让客户端可以按名字引用服务，从而得到更有弹性的绑定**。

> [!info] 建议复习原书图表：第 221 页 - 图 8-12
> 上方（Scenario 1: 客户端盲目重试无效 IP）：`Request → Fail`，重试仍 Timeout；下方（Scenario 2: 重试协议增强为回查 DNS）：`Look up → Old IP → Timeout → Look up → New IP → Success`。核心结论：**服务发现协议必须考虑 DNS 的最终一致性**；过度简单的重试协议与最终一致性的 DNS 配合不好。

> [!note] 伏笔
> 这些边缘情况的讨论**预示**了第 9、10 章关于**补偿机制**的深入讨论（**重试风暴**、熔断等）。

#### 8.3.1 Service discovery on the web（p222）

**核心考点**：浏览器实现「访问命名服务（DNS）→ 向该地址发请求」的**客户端侧协议**。那么条目是怎么进 DNS 的？答案是**显式地把条目放进注册表**。

> [!info] 建议复习原书图表：第 222 页 - 图 8-13
> Google Cloud Platform 的 **Cloud DNS** 控制台截图，显示 name → IP 的记录（这些是为在 GCP 上安装 Cloud Foundry 而创建的）。核心结论：访问 `pcf.kerman.cf-app.com` 时，浏览器向 DNS 查询得到 `35.184.74.187`，从而取到 Cloud Foundry Operations Manager。**条目的写入由软件部署过程完成**。

#### 8.3.2 Service discovery with client-side load balancing（p223）

**核心考点**：服务发现在服务端 LB 与客户端 LB 下**都用**，但**有差别——这个差别是「时间性」的（temporal）**。

| | 服务端 LB | 客户端 LB |
|---|---|---|
| 名字解析**发生在** | 作为**服务调用的一部分**（查完 DNS 就发请求；可能涉及缓存） | 用于**更新客户端负载均衡器里的路由列表** |
| 结果用途 | 立即访问该实例 | 先更新 routes 列表；实际访问时由客户端 LB **从列表里选一条** |
| 两者关系 | 服务发现与实例访问**紧耦合** | 服务发现与实例访问**解耦** |

**Netflix Ribbon 的编程模型**（Spring）：

```java
@RibbonClient(name = "posts-service")
```

```java
String posts
   = restTemplate.getForObject("http://posts-service/posts", String.class);
```

**注册侧**：Ribbon 几乎总是与 **Netflix Eureka**（<https://github.com/Netflix/eureka>）配合使用——Eureka 就是那个**由名字解析 IP 的命名服务**。
> 注册实例到 Eureka 的最简单方式还是用 Spring：只要 classpath 里有 **Eureka 的 Spring Boot starter**、并配置了 Eureka 服务的坐标，**Spring 会自动把你注册进 Eureka**——这是 Spring 替你管理的**应用生命周期的一部分**。

> [!info] 建议复习原书图表：第 223 页 - 图 8-14
> 上下两张图对比服务端/客户端 LB 下服务发现的位置。核心结论：**差别是时间性的**——前者名字解析发生在调用时，后者发生在路由列表更新时。

#### 8.3.3 Service discovery in Kubernetes（p224）

**核心考点**：K8s 提供一个 DNS 服务实现——**CoreDNS**（作者玩笑：Kube-DNS 时代说这话更有趣；**2018 年底 Kube-DNS 实际上被下一代 CoreDNS 取代**）。它是可选组件，但作者还没见过哪个 K8s 部署默认不装它；它以 **app（pod）**形式部署在集群里。

```bash
$ kubectl get pods --namespace=kube-system
NAME                               READY   STATUS    RESTARTS   AGE
coredns-86c58d9df4-8mfq8           1/1     Running   0          6d19h
coredns-86c58d9df4-sfqjm           1/1     Running   0          6d19h
etcd-minikube                      1/1     Running   0          6d19h
kube-addon-manager-minikube        1/1     Running   0          6d19h
kube-apiserver-minikube            1/1     Running   0          6d19h
kube-controller-manager-minikube   1/1     Running   0          6d19h
kube-proxy-jwcmg                   1/1     Running   0          16h
kube-scheduler-minikube            1/1     Running   0          6d19h
storage-provisioner                1/1     Running   0          6d19h
```

> [!note] 注意 CoreDNS 是 **2 个 pod 的集群**
> 命名服务是构成你软件的系统中的**关键组件**，因此必须以**高度弹性**的方式部署——多实例正是弹性的来源。

**协议的两半**：
- **注册**：Kubernetes 在 **service 被创建时自动完成**。名字可在 manifest 里显式设置，也可由 service name 等标准字段**推导**出默认值。
- **查询**：CoreDNS 表现得**和任何 DNS 一样**；任何本来会与 DNS 交互的处理（如用 `restTemplate` 发 HTTP 请求）都会去找 CoreDNS。Kubernetes 确保 **CoreDNS 的地址被配置进运行中的 pod**。

> [!info] 建议复习原书图表：第 226 页 - 图 8-15
> 四步：① 集群里有 CoreDNS（`DNS = 34.12.3.0`）；② 服务启动时 K8s 往 CoreDNS 注册（`posts-svc → 172.17.0.0`）；③ 所有 pod 都被配置了 CoreDNS 的地址；④ 任何含 DNS 查找的操作（如访问含名字的 URL）都会访问 CoreDNS 解析。核心结论：**K8s 通过内置域名服务 + 自动创建/访问注册表条目的过程，提供了服务发现协议的实现**。

#### 8.3.4 Let's see this in action: Using service discovery（p226）

**目标**：彻底干掉脆弱配置。**改完之后，任何服务都不再按 IP 互相寻址，IP 变了也不需要改配置**——更准确地说，**是平台（K8s）替你实现了这个协议**。

```bash
$ ./deleteDeploymentComplete.sh all
cd cloudnative-servicediscovery
```

> [!tip] 这个目录里**没有一行源代码**——这件事本身很说明问题
> 因为调用依赖服务的代码（Connections' Posts → Posts）**本来就在用会走 DNS 的技术**，所以只需在**部署 manifest** 里把脆弱的 IP 换成名字，**无需改任何代码**。→ 呼应 8.1 的 NOTE：**设计决策同样可能是部署期关注点，而非开发期**。

```bash
kubectl apply -f mysql-deployment.yaml
kubectl apply -f redis-deployment.yaml
kubectl apply -f spring-cloud-config-server-deployment-kubernetes.yaml
# 别忘了重建 cookbook 库
$ mysql -h $(minikube service mysql-svc --format "{{.IP}}") \
      -P $(minikube service mysql-svc --format "{{.Port}}") -u root -p
mysql> create database cookbook;
```

**Connections 服务的两处改动**：

```yaml
- name: SPRING_APPLICATION_JSON
  value: '{"spring":{"datasource":{"url":
  ➥ "jdbc:mysql://mysql-svc/cookbook"}}}'
```

```yaml
- name: SPRING_CLOUD_CONFIG_URI
  value: "http://sccs-svc:8888"
```

```bash
kubectl apply -f cookbook-deployment-connections.yaml
kubectl apply -f cookbook-deployment-posts.yaml
```

**Listing 8.1 `cookbook-deployment-connectionsposts.yaml` 节选（p228）**：

```yaml
- name: CONNECTIONPOSTSCONTROLLER_POSTSURL
  value: "http://posts-svc/posts?userIds="
- name: CONNECTIONPOSTSCONTROLLER_CONNECTIONSURL
  value: "http://connections-svc/connections/"
- name: CONNECTIONPOSTSCONTROLLER_USERSURL
  value: "http://connections-svc/users/"
- name: REDIS_HOSTNAME
  value: "redis-svc"
- name: REDIS_PORT
  value: "6379"
- name: SPRING_APPLICATION_NAME
  value: "mycookbook"
- name: SPRING_CLOUD_CONFIG_URI
  value: "http://sccs-svc:8888"
```

```bash
kubectl apply -f cookbook-deployment-connectionsposts.yaml
```

> [!tip] **你没有编辑任何一个 deployment manifest**。这就是通过服务发现获得的松耦合之美。

**两个必须注意的细节（p228–229）**：

1. **名字后面没有端口号**——而且这不只是「去掉了端口号」，它**改变了流量的路由方式**：
   | 方式 | 路径 | 说明 |
   |---|---|---|
   | 用 IP（+端口）时 | **north/south（南北向）** | 请求**走出** Kubernetes 环境，再经 Minikube VM 的 IP **重新进入** |
   | 用 service name 时 | **east/west（东西向）** | 路由**留在** K8s 环境内部 |
   另外：**K8s 创建 service 对象时会给它分配一个内部 IP**，CoreDNS 里名字关联的就是这个 IP。

2. **Redis 端口现在写成 `6379`**——同理，以前经南北向访问 Redis，现在主机名改成 DNS 注册的 `redis-svc`，走**东西向**直连。

**Listing 8.2 `redis-deployment.yaml` 节选（p229）**：

```yaml
kind: Service
apiVersion: v1
metadata:
  name: redis-svc
spec:
  selector:
    app: redis
  ports:
  - protocol: "TCP"
    port: 6379
    targetPort: 6379
  type: NodePort
```

> `port: 6379` 是服务监听端口，进来请求会被转发到实际 Redis pod 监听的 `targetPort`。

> [!warning] 原文排版/笔误（显式标注）
> Listing 8.2 的标注文字写作 `redis-deployment.yam`（少了最后的 `l`），显然是排版截断；实际文件名为 `redis-deployment.yaml`。

**最终成果（p229）**：你可以**删掉 Posts 或 Connections 服务再重建**，而它们的客户端 Connections' Posts **既不需要重配、甚至不需要重新部署**。

> [!tip] 全章收束
> 若没有平台提供的**健康检查**、**route freshness** 与**服务发现**，要适应云原生部署中的持续变化**是难解的（intractable）**。你的工作是：以允许平台提供这些服务的方式来构建**应用代码与部署**。

### Summary（p230）

- 一个简单的抽象就能把客户端与依赖服务**更松地耦合**起来。
- 两种主要负载均衡方式：**集中式（服务端）**与**客户端**式，各有优劣。
- 负载均衡器的配置必须是**动态的、高度自动化的**——因为云原生中被路由到的实例变化频率远高于过去。
- **命名服务（如 DNS）**是服务发现协议的核心，使客户端能在持续变化的拓扑中找到依赖服务。
- 使用域名服务时，开发者**必须考虑名字→IP 表是最终一致的**，必须考虑条目**可能过时**。
- 使用服务发现协议能带来**弹性强得多**的软件部署。

> [!question] 第 8 章自测
> 1. service 抽象的「左侧」与「右侧」分别叫什么？各自解决什么问题？
> 2. 为什么说 app 就是 service（与「数据库是 service」的说法如何统一）？
> 3. 「有些设计决策在部署时做出，有些在开发时做出」——对你的职责意味着什么？
> 4. Google 例子里，DNS / LB / Borg 各自对应哪个概念？
> 5. 我们的示例为什么脆？每次重建 Posts 服务要做什么？
> 6. K8s 用什么机制定义「某服务代表哪些实例」？
> 7. 服务端 LB 的 3 个优点与「单点故障」如何被缓解？
> 8. 作者对 LB 选择算法的明确建议是什么？为什么？sticky sessions 为什么被再次判死刑？
> 9. 客户端 LB 为什么流行？两条实现路径（举例）？四条代价中最重要的是哪条？
> 10. route freshness 为什么难？控制回路需要你提供哪两类信息？分别由什么机制实现？
> 11. 图 8.9 的三处标注（Service+selector / selector 语义 / 实例标签）分别是什么？
> 12. Minikube 里 LB 实际由什么实现？为什么说「service 不是负载均衡器」？
> 13. 服务发现的两部分是什么？命名服务为什么倾向于 A 而非 C？CAP 定理是谁证明的、说什么？
> 14. 陈旧答案在什么情况下出现？场景 1 与场景 2 的差别？
> 15. 为什么命名服务**绝不能**当安全机制用？正确做法是什么？
> 16. 服务端 LB 与客户端 LB 下，服务发现发生的**时机**差别是什么（temporal difference）？
> 17. Ribbon 的注解与调用写法？Eureka 扮演什么角色？注册是如何自动完成的？
> 18. K8s 的 DNS 叫什么？2018 年底发生了什么变化？为什么 CoreDNS 要跑 2 个 pod？
> 19. 注册与查询两半在 K8s 里分别如何完成？
> 20. 为什么服务发现示例代码目录里**没有源代码**？这印证了哪条 NOTE？
> 21. 把 IP 换成服务名，除了消除脆弱绑定，还改变了什么？north/south 与 east/west 的区别？
> 22. Redis 端口为什么改成 6379？

---

## 第 9 章 Interaction redundancy: Retries and other control loops（p231）

> [!abstract] 本章主线：把「冗余」从**实例**扩展到**交互**
> 前面讲的是**冗余的服务实例**（多实例）；本章转向另一个使用冗余的地方——**发出请求时**。正如不能指望单个实例永远在线，也不能指望每一次请求都不出问题。**你的软件会像你刷新网页一样，重复请求**——但又不完全一样。
>
> **开篇三个人类场景（p231–232）**：
> | 场景 | 人类行为 | 启示 |
> |---|---|---|
> | Hacker News 文章没加载出来 | 直接按 refresh | 读操作，重试无副作用 |
> | 电商点「Place Your Order」失败 | **不会**直接再点一次；先去购物车/订单列表/确认邮件里查证 | **非安全操作的重试必须先确认** |
> | "I Am Not a Robot" / captcha | 对某些交互装上「调速器」 | 从人类客户端换成**机器客户端**时，请求的**量级与频率**会有数量级增长，你必须意识到这一点 |
>
> **为什么用「interaction」这个词**：回到第 1 章的心智模型——**交互**是三大实体之一。第 8 章讲的是**交互建立之前**的事（客户端如何找到依赖服务）；本章开始认真处理交互本身，**聚焦客户端一侧**；第 10 章处理**服务端一侧**。

> [!info] 建议复习原书图表：第 233 页 - 图 9-1
> 一张 `Client —The interaction— Service` 的图，两侧各有一段责任说明。核心结论：**交互两侧各自应用设计模式，才能得到健壮可靠得多的系统**；本章=客户端侧，第 10 章=服务端侧。

### 9.1 Request retries（p233）

**核心考点**：过去调用另一部分功能只是**一次方法调用**（同进程）；今天你的实现里满是**跨网络请求**——网络不总是可靠，且即使网络没问题，你调用的服务也未必同样健康。

> [!tip] 范式转变（本章的哲学前提）
> 传统思路是 **request durability**（想办法保证请求永不丢失）——类似于「把服务器和存储设备越做越结实，好让它不坏」。
> **更现代的范式**（也是本书的底流）是：**接受组件会失败，我们通过适应这种不可避免的中断来获得弹性**。→ 用**请求的冗余**来实现弹性，而不是把每个请求当成绝不能丢的东西。
> （后续章节会讲「存储请求」的做法，但带个 twist。）

#### 9.1.1 The basic request retry（p233）

**模式**：app 向远程服务发请求；若在合理时间内没收到响应，就**再试一次**。示例里 Connections' Posts → Posts。

> [!info] 建议复习原书图表：第 234 页 - 图 9-2
> 上（Without retries）：`HTTP GET → 500 Error → Rich web page`（错误向上传播）；下（With retries）：`HTTP GET → Timeout! → Try again → 200 OK`。核心结论：**重试能把分布式系统中某一部分的错误与另一部分隔离开**。

#### 9.1.2 Let's see this in action: Simple retries（p234）

```bash
git checkout requestretries/0.0.1
cd cloudnative-requestresilience
./deployApps.sh          # 封装了三个 kubectl apply
curl -i -X POST -c cookie \
   $(minikube service --url connectionsposts-svc)/login?username=cdavisafc
curl -i -b cookie \
   $(minikube service --url connectionsposts-svc)/connectionsposts
```

**搞破坏**：对 Posts 的 `/infect` 端点发 POST，之后该服务的响应会被**延迟 400 秒**。当前有**两个** Posts 实例，我们弄坏其中一个：

```bash
curl -i -X POST $(minikube service --url posts-svc)/infect
kubectl logs –f <name of your Connections’ Posts pod>
```

日志：

```
... : [172.17.0.10:8080] getting posts for user network cdavisafc
... : [172.17.0.10:8080] connections = 2,3
... : [172.17.0.10:8080] On (0) request to unhealthy posts service  I/O
➥ error on GET request for "http://posts-svc/posts": Read timed out;
➥ nested exception is java.net.SocketTimeoutException: Read timed out
... : [172.17.0.10:8080] On (1) request to unhealthy posts service  I/O
➥ error on GET request for "http://posts-svc/posts": Read timed out;
➥ nested exception is java.net.SocketTimeoutException: Read timed out
... : [172.17.0.10:8080] On (2) request to unhealthy posts service  I/O
➥ error on GET request for "http://posts-svc/posts": Read timed out;
➥ nested exception is java.net.SocketTimeoutException: Read timed out
... : [172.17.0.10:8080] Retrieved results from database
```

> 三次重试后终于打到了**未被感染**的 Posts 实例并返回结果；**失败没有传播到你这个客户端**。

**Listing 9.1 `ConnectionsPostsController.java` 节选（p237）**：

```java
int retryCount = 0;
while (implementRetries || retryCount == 0) {
  try {
    RestTemplate restTemp = restTemplateBuilder
                              .setConnectTimeout(connectTimeout)
                              .setReadTimeout(readTimeout)
                              .build();
    ResponseEntity<PostResult[]> respPosts
      = restTemp.getForEntity(postsUrl + ids + secretQueryParam,
                              PostResult[].class);
    if (respPosts.getStatusCode().is5xxServerError()) {
      response.setStatus(500);
      return null;
    } else {
      logger.info(utils.ipTag() + "Retrieved results from database");
      PostResult[] posts = respPosts.getBody();
      for (int i = 0; i < posts.length; i++)
        postSummaries.add(
          new PostSummary(getUsersname(posts[i].getUserId()),
          posts[i].getTitle(), posts[i].getDate()));
      return postSummaries;
    }
  } catch (Exception e) {
    // Will occur when a connection times out.
    // For this naive implementation, we will simply
    // try again.
    logger.info(utils.ipTag() +
      "On (" + retryCount + ") request to unhealthy posts service  " +
      e.getMessage());
    if (implementRetries)
      retryCount++;
    else {
      logger.info(utils.ipTag() +
        "Not implementing retries - returning with a 500");
      response.setStatus(500);
      return null;
    }
  }
}
```

**第一个细微之处：超时该设多久？**（p238）

```java
RestTemplate restTemplate = restTemplateBuilder
                                     .setConnectTimeout(250)
                                     .setReadTimeout(500)
                                     .build();
```

| 参数 | 本书取值 | 太长 | 太短 |
|---|---|---|---|
| **connect timeout** | **250 ms**（¼ 秒） | 上游客户端（调用 Connections' Posts 的网页）等太久，**自己也可能超时** | 白白放弃本来有效的结果（并引发下一节的下游后果） |
| **read timeout** | **500 ms**（½ 秒） | 同上 | 同上 |

> [!note] 一个容易被忽略的观察（p238）
> 整个过程中，**你从未关心过「为什么没收到下游响应」**——可能是网络问题、可能是应用 bug（本书示例严格说是后者）、也可能是其它问题。**当问题是间歇性的，原因通常无关紧要**。只有当你开始看到**持续性问题**时才会关心，而那时它也不是你的 app 该操心的，而是**通用监控**的关注点（第 11 章）。

> [!warning] 原文不一致（显式标注，不替它圆）
> 原文说「我在部署 manifest 里**移除了第 8 章末尾加的 liveness probe**」。但 liveness probe 实际是在**第 7 章 7.6.1**（p201，Listing 7.6）加入的，第 8 章并未涉及 probe。此为作者的章节指涉错误。

#### 9.1.3 Retries: what could go wrong?（p238）

**核心考点**：在命令行 curl 的**轻负载**下一切正常；但当一个**原本针对特定负载调优好**的系统出问题时，故事就不同了——**就像高速公路**。

**高速公路比喻（p238–239）**：一条有足够车道、能让 14,000 辆以 60 mph 通过的车道（作者估算：四车道高速）本来一切正常。但当两车道因小事故不通：
1. 同样的车流量挤进一半车道 → 为保持车距必须**减速**；
2. 而上游**仍以原流量驶入** → 很快形成**大堵车**；
3. **即使事故现场清理完毕**，排队的车也要**过一阵子**才能重新流动。

> 请求流完全同理：即使 SRE 设计的部署拓扑留了余量，一旦**相当一部分负载积压下来**，影响会**在系统里连锁传播**。

> [!info] 建议复习原书图表：第 239 页 - 图 9-3
> 四个阶段：`Normal traffic flow` → `Restricted "bandwidth"`（车距变小、来流量不变 → 全面停滞）→ `After accident cleanup`（这些车还得等一会儿）。核心结论：**受限的网络就像受限的高速公路**；即使限制解除，排队的流量也要过一段时间才能重新流动。

#### 9.1.4 Creating a retry storm（p240）

**核心考点**：朴素重试能处理好**小 glitch**；但当发生更严重的事（比喻中的高速事故）时，**重试未必有帮助，甚至可能损害系统整体健康**。

> [!info] 建议复习原书图表：第 240 页 - 图 9-4
> 客户端在连接/读超时后不断 `Wait for interval → HTTP GET → Try again`，**直到收到成功状态码为止**。核心结论：这个「一直试到成功」的循环，正是重试风暴的源头。

#### 9.1.5 Let's see this in action: Creating a retry storm（p240）

**新增要求（p240–241）**：
1. **更大的 Kubernetes 集群**；
2. 集群**必须允许运行 privileged containers**（限制网络流量时需要；多数云厂商默认开启）。

> 作者推荐 **GKE**（Google Kubernetes Engine）：写书时是创建 K8s 集群最容易的公有云体验；需要**跨所有节点约 25–30 GB 内存**；且 GKE 默认启用 privileged containers。

```bash
git checkout requestretries/0.0.2
```

**部署与压测**：

```bash
# 1) 编辑 SCCS manifest 指向你的配置 Git 仓库
# 2) 部署 MySQL / Redis / SCCS
./deployServices.sh
# 3) 建库（MySQL deployment manifest 用 LoadBalancer，会分配公网 IP）
create database cookbook;
# 4) 部署三个微服务
./deployApps.sh
```

**拓扑（p242）**：Connections' Posts **5 个实例**、Posts **4 个实例**、MySQL 1 个。

**用 Apache JMeter 施压**：

```bash
kubectl create configmap jmeter-config \
 --from-file=jmeter_run.jmx=loadTesting/ConnectionsPostsLoad.jmx
kubectl create -f loadTesting/jmeter-deployment.yaml
kubectl logs -f <name of your jmeter pod>
kubectl delete deploy jmeter-deployment     # 停止压测
```

```bash
kubectl logs -f jmeter-deployment-7d747c985-kjxct
START Running Jmeter on Mon Feb 18 19:42:17 UTC 2019
JVM_ARGS=-Xmn506m -Xms2024m -Xmx2024m
jmeter args=-n -t /etc/jmeter/jmeter_run.jmx
...
summary +    530 in 00:00:30 =   17.7/s Err:     0 (0.00%) Active: 328
summary =    612 in 00:00:40 =   15.3/s Err:     0 (0.00%)
...
summary =  10625 in 00:03:10 =   55.9/s Err:     0 (0.00%)
```

> 负载达到满容量后接近 **100 req/s**，错误率 **0.00%**（测试是缓慢爬坡的）。

**如何模拟网络中断（p243）**：改 MySQL 实例里的路由规则，拒绝来自特定 IP 的流量。

```bash
kubectl exec mysql-57bdb878f5-dhlck -- route add -host 10.36.1.13 reject
kubectl exec mysql-57bdb878f5-dhlck -- route delete -host 10.36.1.13 reject
```

> [!info] 建议复习原书图表：第 244 页 - 图 9-5
> 5 个 Connections' Posts 实例与 4 个 Posts 实例 → **20 种**连接路径；4 个 Posts 实例连到单个 MySQL。Posts 实例 IP：`10.36.4.11 / 10.36.3.11 / 10.36.5.9 / 10.36.1.13`，MySQL pod 名 `mysql-57bdb878f5-dhlck`。核心结论：**重试是在微服务网络中找到一条健康路径的有效办法**（断了的那条画了 ✗）。

**两个实验（p244–245）**：

| 实验 | `CONNECTIONPOSTCONTROLLER_IMPLEMENTRETRIES` | 断网时行为 |
|---|---|---|
| 1 | `true` | 一直重试，永不返回 |
| 2 | `false` | 超时后返回错误状态、无结果，但**会返回** |

```bash
kubectl get pods
kubectl get pods -l app=posts -o wide
./alternetwork-db.sh add       # 断开全部 Posts → MySQL
./alternetwork-db.sh delete    # 恢复
```

**被感染后 Connections' Posts 的日志（p245–246）**：从「正常服务流量」变成「只在重试」，日志里满是 `On (0)/On (1)/On (2)/On (6) request to unhealthy posts service ... connect timed out`。

**实验 1（朴素重试开启）的 JMeter 输出（p246–248，关键数字）**：

| 时点 | 现象 |
|---|---|
| 起始 | `Err: 0 (0.00%)`，约 100/s |
| **time marker 1**（断网） | 错误率迅速到 **100%**；Connections' Posts 永不返回，JMeter 超时计错误，而它**仍在无限重试** |
| **time marker 2**（3 分钟后恢复网络） | 错误率仍是 100%，**持续又一个 3 分钟** |
| 恢复后 ~9 分钟 | 出现**第一个恢复迹象** |
| 再过 12–13 分钟 | **完全恢复** |

> [!warning] **WARNING（p248）**：一次重试风暴可以对复杂的分布式系统产生**灾难性影响**。
> 系统被排队重试压垮，花了**远超一刻钟**才恢复。想象 Amazon 在这段时间里无法完成销售交易——**那将是一次昂贵的 outage**。
> 而这仍然只是个小例子：在**数百个互联服务实例**的系统中，一次短暂网络抖动可以造成**数小时**的 outage，甚至**把应用实例压垮**。
> **回想本书开篇的那个故事：那次 Amazon  outage 最终就是由一次短暂网络中断后的重试风暴引起的。**

**实验 2（关闭重试）的 JMeter 输出（p249–250）**：

```bash
# cookbook-deployment-kubernetes-connectionposts.yaml
CONNECTIONPOSTCONTROLLER_IMPLEMENTRETRIES=false
kubectl apply -f cookbook-deployment-kubernetes-connectionposts.yaml
```

| 时点 | 现象 |
|---|---|
| 断网期间 | 同样 **100% error** |
| **time marker 2**（恢复网络） | **立即**回到 **0.0% error** 的稳定状态 |

> [!note] **本书最震撼的一组对照 NOTE（p250）**
> **启用重试**时，系统从一次 **3 分钟**网络中断中恢复用了 **15 分钟**。
> **不启用重试**时，从同样 3 分钟中断中恢复是**立即的**。
> 没有排队重试压垮系统。

**悖论与出路**：重试既能造成灾难，又对**间歇性**失败极有价值。有没有办法只取其利？有，而且不止一种——**本章讲「做客户端要更善良（kind clients）」，第 10 章讲在服务端前面加保护**。

> [!warning] 原文笔误（显式标注）
> 环境变量写作 `CONNECTIONPOSTCONTROLLER_IMPLEMENTRETRIES`（`POST` 后少一个 `S`）；第 6、8 章同类变量均为 `CONNECTIONPOSTSCONTROLLER_*`。实际使用以仓库为准。

#### 9.1.6 Avoiding retry storms: Kind clients（p250）

**两个控制手段**（对应两类观察）：

| 控制 | 理由 |
|---|---|
| **① 限制重试总次数** | 偶发、短时的问题，**很少需要超过一两次**重复尝试就能成功 → 不要 `while` 无限循环，加计数器到阈值就停 |
| **② 在重试之间引入延迟** | 若连接只是**瞬间**不可用、而重试次数已耗尽，你就白丢了重试的好处 → 加延迟找平衡 |

#### 9.1.7 Let's see this in action: being a kinder client（p251）

```bash
git checkout requestretries/0.0.3
```

**Listing 9.2 `ConnectionsPostsController.java` 节选（p251）**——逻辑上等价于：

```java
try {
    postSummaries = postsServiceClient.getPosts(ids, restTemplate);
    response.setStatus(200);
    return postSummaries;
} catch (Exception e) {
    logger.info(utils.ipTag() + e.getMessage());
    response.setStatus(500);
    return null;
}
```

（实际代码里分了 `HttpServerErrorException` / `ResourceAccessException` / `Exception` 三个 catch，但**只是日志消息不同**。）

> [!note] 为什么抽出一个 `PostsServiceClient` 类？
> 「调用 Posts 服务」现在由这个类承担——它提供了一个**可以施加 Spring Retry 注解的表面（surface area）**。

**Listing 9.3 `PostsServiceClient.java` 方法（p252）**：

```java
@Retryable( value = ResourceAccessException.class,
            maxAttempts = 3,
            backoff = @Backoff(delay = 500))
public ArrayList<PostSummary> getPosts(String ids,
    RestTemplate restTemplate) throws Exception {
    ArrayList<PostSummary> postSummaries = new ArrayList<PostSummary>();
    String secretQueryParam = "&secret=" + utils.getPostsSecret();
    logger.info("Trying getPosts: " + postsUrl + ids + secretQueryParam);
    ResponseEntity<ConnectionsPostsController.PostResult[]> respPosts
        = restTemplate.getForEntity(postsUrl + ids + secretQueryParam,
                         ConnectionsPostsController.PostResult[].class);
    if (respPosts.getStatusCode().is5xxServerError()) {
        throw new HttpServerErrorException(respPosts.getStatusCode(),
                                 "Exception thrown in obtaining Posts");
    } else {
        ConnectionsPostsController.PostResult[] posts
            = respPosts.getBody();
        for (int i = 0; i < posts.length; i++)
            postSummaries.add(
                new PostSummary(
                    getUsersname(posts[i].getUserId(),restTemplate),
                              posts[i].getTitle(), posts[i].getDate()));
        return postSummaries;
    }
}
```

> [!tip] 三个注解属性 = 前面讲的两个控制 + 一个筛选
> - `maxAttempts = 3` → **限制次数**；
> - `backoff = @Backoff(delay = 500)` → **两次尝试之间等 0.5 秒**；
> - `value = ResourceAccessException.class` → **只对特定异常重试**（这里是连接/读超时类异常）。

**最大的收益：你不再写循环逻辑**（p253）。这段代码只实现 **happy path**：发请求 → 出错就往上抛 → 否则处理响应体返回。**没有 try/catch，没有循环**。若 `restTemplate` 抛出 `ResourceAccessException`，**Spring Retry 会捕获它并按注解值决定是否再执行一次**。

> [!note] 实现机制：Spring Retry 通过 **aspects（AOP）** 实现，所以要同时引入 AOP 依赖（见 Listing 9.4）。
> 顺带一提：Spring Retry（<https://github.com/spring-projects/spring-retry>）里的这些重试模式**最初嵌在 Spring Batch 项目里**，后来被抽成独立项目；其 README 第一句就说「It is used in Spring Batch, Spring Integration, Spring for Apache Hadoop (amongst others)」。→ **重试在云原生软件里无处不在，所以值得有一个库**。

**Listing 9.4 `pom.xml` 节选（p253）**：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.retry</groupId>
    <artifactId>spring-retry</artifactId>
    <version>1.2.2.RELEASE</version>
</dependency>
```

**实验 3：kind retries，最严苛条件（全断网 3 分钟）**（p253–255）

| 时点 | 现象 |
|---|---|
| 断网 | 错误率迅速到 **100%**（因为拿不到结果就返回 server error，即使有重试） |
| **time marker 2** 恢复网络后 | **1 分钟**出现第一个恢复迹象；**不到 3 分钟**完全恢复 |

> 即使在「网络丢失数分钟」这种最极端条件下，也**避免了重试风暴**。

**实验 4：间歇性错误（只断一个 Posts 实例）**（p255–256）

```bash
kubectl exec mysql-57bdb878f5-dhlck -- route $1 -host 10.36.4.11 reject
```

> 只断了**一条**连接（正是图 9.5 所示）。平均 **25%** 的 Connections' Posts → Posts 请求会失败，但**总体错误率远小于 1%**（输出里 `Err: 3 (0.10%)`、`0.02%`、`0.03%` 等），且恢复后**立即回到 0.0%**。

> [!tip] 结论（p256）
> 只需**两个简单控制**——限制重试次数 + 重试之间留时间——你就能**既拿到重试的好处，又避免在已降级的系统上雪上加霜**。

#### 9.1.8 When not to retry（p256）

**核心考点**：要**大量**使用重试，除了不该用的时候。作者特意选了 **safe** 这个词，因为 HTTP 规范里有正式定义（<http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html>）：

| 术语 | 定义（原文引用） | 副作用 |
|---|---|---|
| **Safe method** | 「may be invoked **zero or more times** with the same effect. The method **must not have any side effects**.」 | **不允许** |
| **Idempotent method** | 「invoking the method **one or more times** will have the same effect. Side effects are permitted in this case, but all repeated invocations **must have the same side effect as the first**.」 | 允许，但重复调用副作用须与首次相同 |

**你做的事是在处理这两句话里的「or more」部分。适用哪一句？**——**前者：只有 safe 方法才应被重试**。
> 因为跨网络发请求时，**无法保证任何一次请求能到达预期接收方**，你可能落到「**零次**尝试成功」的境地。所以作为通则：**只有 safe 方法才应重试**。若你想对非安全方法做失败处理，必须实现 **Sagas** 这类**补偿行为**。

> [!warning] 责任在你（必考）
> HTTP 规范里 safe 的请求方法是 **GET、HEAD、OPTIONS、TRACE**。
> 但 **Spring Retry 看不到你在 `@Retryable` 方法里发出的任何 HTTP 请求**——**是否只把注解加在 safe 方法上，完全是你的责任**。
> 如果你有一个封装了「从你银行账户扣 $100」的 POST 请求的方法，重试会让你非常失望。**只在安全时才用重试。**

### 9.2 Fallback logic（p257）

**核心考点**：**Design for failure** 是云原生软件的咒语。重试是好的设计，但**当恢复尝试也失败时你怎么办**？前面的例子是返回错误——**你可以做得更好**。

**模式**：实现 **fallback 方法**——主逻辑失败时执行的代码。有时返回错误确实是对的，但在这个**高度分布、持续变化、失败场景丰富**的世界里，你要**建立新的肌肉**：养成思考**替代结果**（即便不理想）的习惯。

**本例的思考过程**：你在取「一组用户的博文列表」。虽然有些用户很高产，但**新博文的创建本身仍然相当不频繁**。若用户恰在存博文的 MySQL 不可用时访问聚合 feed，**返回一组「可能只缺最新几条」的博文，胜过什么都不返回**。
> 作者自嘲：当她为了决定晚饭做什么而访问一组聚合菜谱时，**就算没有 Food52 刚发的那条最新菜谱，她也能做出相当好吃的东西**。

#### 9.2.1 Let's see this in action: Implementing fallback logic（p257）

```bash
git checkout requestretries/0.0.4
```

**设计**：Posts 不可用时，Connections' Posts **返回它此前见过的最新 Posts**。做法：**加缓存**——Connections' Posts 本来就绑定了 Redis（**非常适合做缓存**的 K/V 库）。拿到结果时**先存进 Redis 再返回**，这就为后续的 fallback 做好了铺垫。

> [!info] 建议复习原书图表：第 258 页 - 图 9-6
> 上半（Set up for fallback）：Posts 正常时 `200 OK with results` → `Cache results` → 返回；下半（Implement fallback）：Posts 出问题时重试数次 → `Get cache results` 从 Redis 取 → 返回。核心结论：**提前把有效结果缓存起来，日后出事时才能把它们用作 fallback 逻辑的一部分**。

**Listing 9.5 `PostsServiceClient.java` 的 `@Recover` 方法（p259）**：

```java
@Recover
public ArrayList<PostSummary> returnCached(
                                ResourceAccessException e,
                                String ids, RestTemplate restTemplate)
                                                       throws Exception {
  logger.info("Failed ... Posts service - returning cached results");
  PostResults postResults = postResultsRepository.findOne(ids);
  ObjectMapper objectMapper = new ObjectMapper();
  ArrayList<PostSummary> postSummaries;
  try {
    postSummaries = objectMapper.readValue(
                          postResults.getSummariesJson(),
                          new TypeReference<ArrayList<PostSummary>>() {});
  } catch (Exception ec) {
    logger.info("Exception on deserialization " + ec.getClass()
                + " message = " + ec.getMessage());
    return null;
  }
  return postSummaries;
}
```

> [!note] `@Recover` 的使用规则
> 用 Spring Retry 时，加一个带 `@Recover` 的方法，Spring 会在**所有重试尝试用尽后**调用它。**方法签名必须与主逻辑方法一致，并在第一个参数位置多一个异常类型**；该 recover 方法只在某些情形下被调用，具体由**错误类型**决定。

**Listing 9.6 `PostsServiceClient.java` 的 `@Retryable` 方法（p259–260）**——关键在末尾的缓存：

```java
  ResponseEntity<ConnectionsPostsController.PostResult[]> respPosts
    = restTemplate.getForEntity(
        postsUrl + ids + secretQueryParam,
        ConnectionsPostsController.PostResult[].class);
  if (respPosts.getStatusCode().is5xxServerError()) {
    throw new HttpServerErrorException(respPosts.getStatusCode(),
                "Exception thrown in obtaining Posts");
  } else {
    ConnectionsPostsController.PostResult[] posts = respPosts.getBody();
    for (int i = 0; i < posts.length; i++)
      postSummaries.add(
        new PostSummary(getUsersname(posts[i].getUserId(), restTemplate),
        posts[i].getTitle(), posts[i].getDate()));
    // thinking ahead to darker days, cache the result
    ObjectMapper objectMapper = new ObjectMapper();
    String postSummariesJson =
             objectMapper.writeValueAsString(postSummaries);
    PostResults postResults = new PostResults(ids, postSummariesJson);
    postResultsRepository.save(postResults);
    return postSummaries;
  }
}
```

> [!warning] 易错点：fallback 通常需要**提前铺垫**
> 上面这段代码「看起来简单」，但**它不是 fallback 的全部**——「成功拿到结果时把它缓存起来」这段逻辑是**必需的准备工作**。注释写得很直白：**`@Retryable` 方法正是你「为更黑暗的日子提前打算」的地方**。

**实测（p260–262）**：

```bash
./deployApps.sh
kubectl create -f loadTesting/jmeter-deployment.yaml
# 满负载后断网 3 分钟（time marker 1），再恢复（time marker 2）
```

日志（网络中断期间 / 恢复后）：

```
(the network is currently broken...)
...  : [10.36.4.11:8080] getting posts for user network cdavisafc
...  : Trying getPosts: http://posts-svc/posts?userIds=2,3&secret=newSecret
...  : Failed to connect to or obtain results from Posts service - returning
cached results
...  : Failed to connect to or obtain results from Posts service - returning
cached results
...  : [10.36.4.11:8080] connections = 2,3
(after restoring the network)
...  : Trying getPosts: http://posts-svc/posts?userIds=2,3&secret=newSecret
...  : [10.36.4.11:8080] getting posts for user network cdavisafc
...  : [10.36.4.11:8080] connections = 2,3
```

> 中断期间：**先重试三次 → 调用 `@Recover` 返回缓存结果**；网络恢复后：**又返回实时结果**。

**JMeter 输出（p261–262）**：从 time marker 1 到 time marker 2 整段，**`Err: 0 (0.00%)`**——**客户端在整个中断期间完全没有看到错误**。

> [!note] NOTE（p262）
> **这相当扎实。你的软件用户没有看到任何错误，即使系统的某些部分正在出问题。一个部分的故障没有在分布式系统里级联扩散。**

**表 9.1 三种实现对比（p262，本章最重要的一张表）**：

| Connections' Posts 的版本 | 网络中断期间 | 出现首个恢复迹象 | 完全恢复 |
|---|---|---|---|
| **Naïve retries**（朴素重试） | **100% error** | **9 分钟** | **12–13 分钟** |
| **Kind retries**（Spring Retry，**无** fallback） | **100% error** | **1 分钟** | **3 分钟** |
| **Kind retries + fallback** | **0.0% error** | N/A（中断期间无失败） | N/A |

> [!tip] 表 9.1 的教训
> **把一个本来很好的云原生模式用得过于简单，反而会制造额外问题**；而把它**与其它模式配合使用**，负面影响可以被**显著减轻乃至完全消除**。**Designing for failure makes a difference!**

> [!info] 建议复习原书图表：第 263 页 - 图 9-7
> 回到章首的交互图，客户端一侧已经填上 `getPosts()`（带 retries）与 `returnCached()`（fallback）。核心结论：**客户端模式的实施让系统健壮得多**；下一章转向交互的**服务端**一端。

### 9.3 Control loops（p263）

**核心考点**：重试看似简单，作者却花大量篇幅讲它，有两个原因——① 它是构建弹性分布式系统的必备工具，而且**很难拿捏得恰到好处**；② **更重要的**：用它作为**一个更通用模式的具体例子**——**控制回路**。

#### 9.3.1 Understanding types of control loops（p263）

**核心考点**：把 app 部署到 Kubernetes，你就已经在享用至少一个内置控制回路——**replication controller**。

> [!tip] 控制回路的本质
> 它让你**声明式地**指定应用部署，K8s 负责**创建并维护**该拓扑。**控制回路从不期望到达一个 done 状态**——它被设计成**持续寻找那必然发生的变化并作出适当响应**。
> 控制器持续（在控制回路中）把**集群中工作负载的实际状态**与**期望状态**比较，期望状态从 **Kubernetes API server**（集群期望状态的 **source of truth**）获得。

**Kubernetes 内置控制回路举例（p264）**：

| 控制器 | 职责 |
|---|---|
| **Replication controller** | 管理 deployment（见我们的 YAML），确保在**故障与升级**过程中始终有**期望数量的副本**在运行 |
| **Daemonset controller** | daemonset 定义 pod，**每个 worker 节点**（物理机或虚拟机）**恰好跑一个**；该控制器确保所有节点都部署了所有期望的 daemonset |
| **Endpoints controller** | 工作负载被部署并**动态分配 IP** 时，它会更新 **Kubernetes DNS 服务**（等） |
| **Namespaces controller** | namespace 可作为集群内的**租界（tenancy）**，创建时可施加策略（例如创建并分配一个网段以隔离该 namespace 内的网络流量）；该 controller **监听 namespace 列表变化**并执行必要动作 |

> [!question] 为什么非要一个「回路」？直接响应命令不行吗？
> 理论上可以。但正如本章第一部分所示——**执行 `kubectl create namespace` 时，那段代码很可能恰好不可访问**。那你要不要放弃创建 namespace？要不要自动重试一两次？
> **控制器模式就是被专门设计来处理这类问题的**，而且做得如此之好，以至于它**渗透在整个现代分布式系统（如 Kubernetes）中**。**你也应该在自己的云原生软件里大量使用它。**

#### 9.3.2 Controlling the control loop（p264）

**核心考点**：前面你对**重试回路**施加的控制（限制执行次数、控制节奏、选择触发动作的条件=异常类型），**都可以推广到一般控制回路**。

| 重试回路的控制 | 一般控制回路的对应 |
|---|---|
| 只对某种**异常类型**重试 | 类似**数据类型**——注意上面列的 K8s 控制器各自**作用于不同类型的 Kubernetes 对象** |
| `maxAttempts` **限制总次数** | 一般意义上控制器**无限循环**，但**完全可以改变这一信条**（就像你限制某个远程请求的重试总数） |
| **节奏 / cadence** | `@Backoff` 注解暗示了**退避算法可定制**；线性或非线性都可实现，Spring Retry 已内置一些常见策略 |

**非线性退避的现成例子：`CrashLoopBackOff`**

```bash
git checkout requestretries/0.0.5
./deployApps.sh
watch kubectl get pods
curl -i -X POST $(minikube service --url posts-svc)/infect
```

| 阶段 | 现象 |
|---|---|
| 起始 | 各服务 1 个实例，`RESTARTS = 0` |
| infect 一次 | 约 **15–30 秒**后 Posts 被重启；若动作快，你只看到 `RESTARTS` 列**加 1** |
| **反复 infect 四到五次** | 状态不再是重启，而是变成 **`CrashLoopBackOff`**（`RESTARTS = 5`） |

> [!tip] `CrashLoopBackOff` 的含义
> **replication controller 注意到这个 app 反复变得不健康，于是会在下一次重启前等待更长时间**——它实现了**非线性退避策略**。

> [!warning] 全章收束（p266）
> 对多数人来说**命令式**编程风格更自然，但在分布式系统里**问题无处不在**：它们起初可能不显现，但在看似稳健的实现之下潜伏着**棘手的边缘情况**，以及**在意外变化发生时崩溃**的实现。
> **一个最终一致的、由控制回路驱动的软件设计，在构成云原生软件的分布式系统中会表现得好得多。**
> 你要开始**在自己的云原生软件设计里寻找控制回路**。

### Summary（p266）

- 重试超时的请求，可以**吸收**那些本会在系统中传播的错误。
- 若做错了，**排队的重试请求**甚至会在连接问题解决**之后**仍让系统过载。
- **正确配置的重试**能大幅降低重试风暴的风险，同时在没那么戏剧性的中断中仍提供显著收益。
- **只在安全时使用重试，是开发者你的责任**。
- 你应养成习惯：不仅实现服务的核心流程，还要实现**happy path 失败时的 fallback 逻辑**。
- 重试只是**控制回路模式**的一个例子。
- 控制回路是构成云原生软件的分布式系统中的**一项基础技术**。

> [!question] 第 9 章自测
> 1. 开篇三个人类场景（读文章 / 下单 / captcha）各自说明了什么？
> 2. 为什么说「interaction」？第 8 章与本章/第 10 章的分工？
> 3. 传统 request durability 思路 vs 本书的现代范式，差别是什么？
> 4. 朴素重试的日志里 `On (0)/(1)/(2)` 是什么意思？为什么最终能成功？
> 5. connect timeout 与 read timeout 各设多少？设太长/太短分别有什么后果？
> 6. 为什么不关心「为什么没收到下游响应」？什么时候才该关心？
> 7. 高速公路比喻的四段是什么？与请求流的对应关系？
> 8. 两个实验（重试开/关）的关键数字：从 3 分钟中断恢复各用了多久？
> 9. 本书开篇的 Amazon outage 最终成因是什么？
> 10. 朴素重试为什么危险？`while` 循环的终止条件是什么？
> 11. kind client 的两个控制分别是什么？为什么两个都需要（只限次/只延迟各有什么问题）？
> 12. `@Retryable` 的三个属性各是什么？Spring Retry 靠什么机制实现？需要哪个额外依赖？
> 13. 抽出 `PostsServiceClient` 类的目的是什么？
> 14. kind retries 在「全断网 3 分钟」下的恢复时间？在「只断一条连接」下的错误率？
> 15. HTTP 规范里 safe 与 idempotent 的定义各是什么？重试适用哪个？为什么？
> 16. safe 的 HTTP 方法有哪四个？Spring Retry 能替你判断吗？
> 17. 对非安全方法要做失败处理时，必须实现什么？
> 18. fallback 的业务理由（博文创建频率）是什么？
> 19. `@Recover` 的签名规则与调用时机？为什么「缓存结果」是必需的准备工作？
> 20. 表 9.1 三行的数字分别是多少？这张表的教训是什么？
> 21. 控制回路的本质（为什么永不 done）？四个 K8s 控制器各管什么？
> 22. 为什么非要「回路」而不是直接响应命令（`kubectl create namespace` 的例子）？
> 23. 重试回路的三类控制如何推广到一般控制回路？`CrashLoopBackOff` 说明了什么？

---

## 第 10 章 Fronting services: Circuit breakers and API gateways（p267）

> [!abstract] 本章主线：转向交互的**服务端**一侧
> 第 8 章讲客户端如何找到并访问服务；第 9 章 + 第 10 章合起来覆盖交互的两侧（图 10.1）。第 9 章讲的是**交互的弹性**——主要是**请求冗余**，由客户端负责并施加控制。本章转向**服务端**，以及在此起作用的关键模式。
>
> **作为服务的开发者，你必须考虑的四类交互相关关注点（p268）**：
> | # | 关注点 | 说明 |
> |---|---|---|
> | 1 | **防御重试风暴** | 第 9 章的解法（kind retries）在**客户端**；但服务开发者**不能指望客户端总是善良**，因此必须自己设防。从服务视角看，重试风暴就是**进来请求多过它能处理的**。**服务最终有责任保护自己免受有意或无意的 DoS。** |
> | 2 | **版本路由** | blue/green、rolling、parallel deploys 中「由哪个版本响应某个请求」的决策，**多半在服务端** |
> | 3 | **授权** | 服务只应响应**已授权方**的请求 |
> | 4 | **可观测性** | 服务有责任让**监控与日志信息**可被获取（预告第 11 章） |
>
> 两个模式：**circuit breakers（断路器）** 明确针对第 1 点；**API gateways** 针对以上所有、而且还更多。
> 章末讲 **sidecars**——把本章（服务端）与第 9 章（客户端）的模式统一实现的一种新近流行方式（**Istio 和朋友们**）。

> [!info] 建议复习原书图表：第 268 页 - 图 10-1
> 与图 9.1 同一张 `Client —The interaction— Service`，但这次高亮**服务端**。核心结论：**客户端应该、服务也应该各自实现某些模式，才能成为交互中的好参与者**。

### 10.1 Circuit breakers（p269）

**核心考点**：软件断路器与**你家的电气系统**概念完全相同。家里有众多耗电源——灯、插座、电器。同时抽取的功率越大，电线越热；负载足够大时，电线可能热到**点燃它穿过的墙壁**。为此电线经过一个断路器：**检测到功率抽取达到危险水平就断开电路、切断全部电源**。**宁可没电，也不要把房子点着。**

#### 10.1.1 The software circuit breaker（p269）

**与电气断路器的两个差别**：

| # | 差别 | 说明 |
|---|---|---|
| 1 | **检测依据不同** | 软件断路器基于**实际发生的失败**来判定是否断开，**而不是预测可能的失败**（你总不会希望电气断路器要等检测到小火才跳闸吧） |
| 2 | **自带自愈机制** | 软件断路器通常内置**自愈**机制（而不是让人摸黑穿过房子去找配电箱手动合闸） |

**基本思路**：若一个服务开始**不只是偶尔**失败，你就**暂停**所有流向它的流量一段时间，希望它有时间从故障原因中恢复；过一段时间后，**放一个请求进去**看它状况如何——失败就继续保护，成功就视为健康、恢复放流。

**三态模型（图 10.2）**：

| 状态 | 含义 | 转换条件 |
|---|---|---|
| **Closed**（理想状态） | 流量自由流向被保护的服务；断路器**坐在这股流量里盯着失败**。少量失败不是问题（**对这类「blip」的弹性本身就是好的云原生设计的一部分**） | 失败率过高 → **Open** |
| **Open** | **任何流量都不允许**到达服务。若服务是因请求过载而开始失败、或间歇性网络中断造成麻烦，这段「喘息」可能让它回到健康状态 | 过一段时间 → **Half-Open** |
| **Half-Open**（过渡态） | 放**一个或少量**请求进去做测试 | 测试成功 → **Closed**；测试失败 → 回到 **Open** 并**再等更久一点** |

> [!info] 建议复习原书图表：第 270 页 - 图 10-2
> 三态与四个转换条件（`Too many failures are happening` / `Ready to see if things are okay now` / `Test request is successful` / `Test request fails`）。核心结论：**用三个状态 + 状态转换条件来建模断路器**；Half-Open 是**过渡态**，是电路得以复位的手段。

> [!info] 建议复习原书图表：第 271 页 - 图 10-3
> 三种场景的时序图：① 无断路器 → 客户端 `HTTP GET` 后干等超时；② 断路器存在但 **Closed** → 同样是干等超时（只是偶尔发生时影响很小）；③ 断路器 **Open** → 客户端**立即**收到响应。核心结论：**延迟在复杂分布式系统中是灾难性的**，断路器显著减少其时长与频率。

> [!tip] 作者的定性
> 我喜欢把断路器看作**在服务端实现的一种「善意（kindness）」模式**。

#### 10.1.2 Implementing a circuit breaker（p272）

```bash
git checkout circuitbreaker/0.0.1
cd cloudnative-circuitbreaker
```

> [!note] 目录里只有 Posts 与 Connections 的实现
> 因为 **Connections' Posts 是交互的客户端一侧**，与上一章相比**没有变化**。

**重构（p272，本小节的结构性要点）**：原来大量逻辑在 Posts controller 里；现在**把服务实现的核心放进新的 `PostsService` 类**，controller **只处理交互的前沿**（请求解析、响应生成，以及一些基础认证/授权逻辑）。**新的 `PostsService` 不碰 HTTP 协议**，只专注服务核心逻辑（本例中就是一次数据库查询 + 响应对象生成）。

> [!tip] 断路器与主服务同进程
> 断路器 front 的是一个真实服务；这里的实现是**断路器与主要服务实现跑在同一个进程里**——**断路器离真实服务很近**（剧透：章末讲 Istio 时会再解释这一点）。

**Listing 10.1 `PostsService.java` 方法（p272）**：

```java
@HystrixCommand()
public Iterable<Post> getPostsByUserId(String userIds,
                                       String secret) throws Exception {
    logger.info(utils.ipTag() + "Attempting getPostsByUserId");
    Iterable<Post> posts;
    if (userIds == null) {
        logger.info(utils.ipTag() + "getting all posts");
        posts = postRepository.findAll();
        return posts;
    } else {
        ArrayList<Post> postsForUsers = new ArrayList<Post>();
        String userId[] = userIds.split(",");
        for (int i = 0; i < userId.length; i++) {
            logger.info(utils.ipTag() +
                        "getting posts for userId " + userId[i]);
            posts = postRepository.findByUserId(Long.parseLong(userId[i]));
            posts.forEach(post -> postsForUsers.add(post));
        }
        return postsForUsers;
    }
}
```

> `@HystrixCommand()` 表示该方法要被断路器 front；Spring 框架会插入实现——**通过一个 aspect 拦截所有进来请求**并实现前述协议。

**实验设计（图 10.4，p273）**：把第 9 章那个**朴素重试**（导致网络恢复后系统长时间不健康）的 Connections' Posts，与**保护 Posts 服务的断路器**配对，跑同样的负载测试。

> [!info] 建议复习原书图表：第 273 页 - 图 10-4
> 左侧客户端 `loop { callPostsAPI(); if (receive-response) return aggregate; }`（盲目重试）；右侧服务 `Circuit breaker: if (circuitIsClosed) callMainPostsLogic else if (circuitIsOpen) return error; else //is Half-open try calling main logic and then close or open`。核心结论：**第一轮测试 = 客户端朴素重试 + 服务端简单断路器**。

```bash
./deployApps.sh
kubectl create configmap jmeter-config \
 --from-file=jmeter_run.jmx=loadTesting/ConnectionsPostsLoad.jmx
kubectl create -f loadTesting/jmeter-deployment.yaml
kubectl logs -f <name of your jmeter pod>
```

**部署拓扑（图 10.5，p275）**：

| 服务 | 版本 | 实例数 |
|---|---|---|
| **Connections' Posts** | 第 9 章 request resilience 项目中**朴素重试**的版本（`cdavisafc/cloudnative-requestresilience-connectionposts:0.0.1`） | 4 |
| **Connections** | request resilience 项目的标准实现（`...connectionpost`） | 7 |
| **Posts** | **新版本**，重构拆分 controller 与主逻辑、并把主方法包进 **Hystrix 断路器**（`cdavisafc/cloudnative-circuitbreaker-posts:0.0.1`） | 5 |

> [!info] 建议复习原书图表：第 275 页 - 图 10-5
> 三个服务 + Redis + MySQL，标注各服务的 Docker 镜像与实例数。核心结论：**只有 Posts 换成了带断路器的新实现**，客户端仍是「不善良」的朴素重试——这样才能验证服务端的自我保护效果。

**实验 1：朴素重试 + 断路器（无 fallback）**（p275–277）

| 时点 | 现象 |
|---|---|
| 起始 | `Err: 0 (0.00%)`，约 100/s |
| **time marker 1**（断网） | 错误率到 **100%** |
| **time marker 2**（3 分钟后恢复） | 约 **1 分钟**出现首个恢复迹象；再 **3.5~4 分钟**完全恢复 |

**表 10.1（p277）**：

| Connections' Posts 版本 | Posts 版本 | 出现首个恢复迹象 | 完全恢复所需额外时间 |
|---|---|---|---|
| Naïve retries | **无**断路器 | **9 分钟** | **12–13 分钟** |
| Naïve retries | **有**断路器保护服务 | **1–2 分钟** | **4–5 分钟** |

> [!tip] 为什么断路器能让系统恢复快这么多？
> 回到图 10.3——你实现的是**第三种场景**：断路器打开后，Connections' Posts **不再为每一次重试都干等超时**，而是**迅速收到**一个明确指示问题的响应（**500 状态码**），于是「重试积压」就小得多。
> 另外：断路器提供的保护**不限于重试风暴**——对**过量负载或其它错误条件**，无论成因，它都提供保护。

**Hystrix 默认配置（图 10.6，p277–278）**：

| 参数 | 默认值 |
|---|---|
| 触发断开（Closed → Open） | **50% 的请求失败** |
| Open 状态持续时间（→ Half-Open） | **5 秒** |

> [!note] 其它可配项（<http://mng.bz/O2rK>）
> 例如可以设置「断路前的最小失败数」。但作者要重点讲的是**设置 fallback 方法**——与第 9 章 Spring Retry 的 fallback 同理：**电路打开时，不返回错误，而是返回某个替代结果**。

> [!note] 全书最重要的一句 NOTE（p278，呼应副标题）
> 本书副标题是 *Designing Change-tolerant Software*。设计软件时**你必须做的最重要的事情之一**，就是**始终在想：『当我调用的操作不成功时，软件应该做什么？』**
> 很有说服力的一点是：**那些帮你实现弹性模式的框架，在交互的两侧都内置了 fallback 原语**（图 10.7）。

**两侧 fallback 的语境差异（图 10.7，p278）**：

| 侧 | 角色 | 决策 |
|---|---|---|
| **左（客户端）** | Connections' Posts 是**信息的消费者** | 当实时信息不可用时该怎么办？**陈旧内容是否胜过没有内容？**（第 9 章最终实现里我们判定：是，于是返回缓存内容） |
| **右（服务端）** | Posts 是**信息的提供者** | 是否某种「成功」响应**胜过彻底的失败**？——**无论这个替代成功返回是什么，都必须被充分文档化**，以免客户端被误导、以为自己拿到了某组数据而实际拿到的是另一组 |

> [!info] 建议复习原书图表：第 279 页 - 图 10-7
> 左侧 `getPosts()` + `returnCached()`（2 次失败重试后调用）；右侧 `getPostsByUserId()` + `getSponsoredPosts()`（电路打开时调用）。核心结论：**失败可能发生在交互的任一侧，fallback 在两侧都提供保障**。

**Listing 10.2 `PostsService.java` 的两个方法（p279）**：

```java
@HystrixCommand(fallbackMethod = "getSponsoredPosts")
public Iterable<Post> getPostsByUserId(String userIds,
   
                                    String secret) throws Exception {
    logger.info(utils.ipTag() + "Attempting getPostsByUserId");
    Iterable<Post> posts;
    if (userIds == null) {
        logger.info(utils.ipTag() + "getting all posts");
        posts = postRepository.findAll();
        return posts;
    } else {
        ArrayList<Post> postsForUsers = new ArrayList<Post>();
        String userId[] = userIds.split(",");
        for (int i = 0; i < userId.length; i++) {
            logger.info(utils.ipTag() +
                        "getting posts for userId " + userId[i]);
        posts = postRepository.findByUserId(Long.parseLong(userId[i]));
        posts.forEach(post -> postsForUsers.add(post));
        }
    return postsForUsers;
    }
}
public Iterable<Post> getSponsoredPosts(String userIds,
                                        String secret) {
    logger.info(utils.ipTag() +
                "Accessing Hystrix fallback getSponsoredPosts");
    ArrayList<Post> posts = new ArrayList<Post>();
    posts.add(new Post(999L, "Some catchy title",
                       "Some great sponsored content"));
    posts.add(new Post(999L, "Another catchy title",
                       "Some more great sponsored content"));
    return posts;
}
```

> [!warning] Hystrix fallback 的两个要点（p280）
> 1. **fallback 方法在 Hystrix 保护的命令（此处 `getPostsByUserId`）返回错误时都会被调用，即使电路是 closed**。Hystrix 库倾向于**在所有失败情形下都尝试 fallback**，哪怕它们从不属于某次重大故障。
> 2. **fallback 方法可以链式**：主方法失败 → `fallbackMethod1`（例如用缓存数据计算、或经备用通道加载）→ 若它也失败 → `fallbackMethod2`……**这是一个可供你支配的强有力抽象**。

> [!warning] 作者自嘲式免责
> 本例的 fallback 实现**非常非常朴素**——它甚至在**代码里硬编码了内容**（而非从数据存储里取），纯粹为了让实现简单。**请不要把内容硬编码进你的源代码！**
> （Connections 服务之所以也要更新，只是为了**预置赞助商的用户 ID**；Connections' Posts 未更新，仍是第 9 章的朴素重试。）

**实验 2：朴素重试 + 断路器 + fallback（p280–283）**

```bash
git checkout circuitbreaker/0.0.2
kubectl delete deploy jmeter-deployment
./deployApps.sh
kubectl create -f loadTesting/jmeter-deployment.yaml
```

> 结果：**对 Connections' Posts 的调用从未失败，即使在网络中断期间**（`Err: 0 (0.00%)`），因为断路器打开时 fallback 返回赞助内容。

**更有趣的指标：网络恢复后多久能重新返回实时内容？** → **不到 5 秒**。
> 因为默认 `sleepWindowMilliseconds = 5000`：电路置为 Open **5 秒后**进入 Half-Open；那时放进去的试探请求会成功，电路随即闭合，应用回到稳定状态。

日志里可以清楚看到这个转换（p282–283）：

```
2019-02-23 02:59:03.084  getting posts for userId 2
2019-02-23 02:59:03.148  Attempting getPostsByUserId
<time marker 1 – I have broken the network between Posts and MySQL>
2019-02-23 02:59:03.213  Accessing Hystrix fallback getSponsoredPosts
2019-02-23 02:59:03.237  Accessing Hystrix fallback getSponsoredPosts
... (there are many more of these log lines)
<time marker 2 – I have repaired the network between Posts and MySQL>
... (another 5 seconds or so of Hystrix mentioning messages)
(then, ...)
2019-02-23 03:02:33.898  getting posts for userId 3
2019-02-23 03:02:34.398  Attempting getPostsByUserId
2019-02-23 03:02:34.398  getting posts for userId 2
2019-02-23 03:02:34.622  Attempting getPostsByUserId
(and operation has returned to normal)
```

**表 10.2 全部五次测试结果汇总（p283，本书最有价值的一张总表）**：

| Connections' Posts 版本 | Posts 版本 | 中断期间 | 首个恢复迹象 | 完全恢复 | 出自章节 |
|---|---|---|---|---|---|
| Naïve retries | 无断路器 | **100% error** | **9 分钟** | **12–13 分钟** | 9 |
| Kind retries（Spring Retry，无 fallback） | 无断路器 | **100% error** | **1 分钟** | **3 分钟** | 9 |
| Kind retries + fallback | 无断路器 | **0% error** | N/A（中断期无失败） | N/A | 9 |
| Naïve retries | 断路器（**无** fallback） | **100% error** | **1–2 分钟** | **4–5 分钟** | 10 |
| Naïve retries | 断路器（**有** fallback） | **0% error** | N/A（中断期无失败） | **< 5 秒**（以「重新返回真实结果而非赞助内容」为「完全恢复」） | 10 |

> [!warning] 契约责任（p284，必考）
> 显然，模式在交互的**客户端与服务端两侧**都适用，但**你往往不会同时负责两侧的实现**。因此：
> - **如果你是消费者**：**必须充分理解 API 的契约**——你消费的服务在「执行偏离 happy path」时**是否会改变返回结果**。
> - **如果你在提供服务**：务必**把该契约完整写清楚**。

**从断路器到 API 网关**（p284）：回头看断路器做的事，尤其考虑到 Hystrix 实现中**使用了 aspects**——你会发现**断路器本质上就是 Posts 服务的一个网关**。但断路器只是「你可能想放在服务前面的功能」的**一个例子**。下面看更通用的模式：API 网关。

> [!warning] 原文笔误（显式标注，不替它圆）
> p277 正文里出现 `@HistrixCommand()`（少了 `y`），同一页前后均为 `@HystrixCommand`。另 p279 的 Listing 10.2 中方法签名行 `String userIds,` 之后留有一个**空行**（排版痕迹）。两者均为排版问题，不影响语义。

### 10.2 API gateways（p284）

**核心考点**：开源与商用 API 网关的出现**早于**微服务与云架构的兴起——例如 **Apigee**（后被 Google 收购）与 **Mashery**（先被 Intel 收购，后卖给 TIBCO），都成立于 **2000 年代初**，都聚焦 API 网关。

**API 网关的角色**：正如本章标题所说——**坐在若干实现前面，提供一整套服务**：

| 能力 | 说明 |
|---|---|
| **认证与授权** | 控制对它所 front 的服务的访问；机制可以是基于 secret 的（密码、token），也可以是**基于网络**的（集成或实现防火墙类服务） |
| **传输中数据的加密** | 网关负责加解密，因此**证书管理就落在这一层** |
| **保护服务免受负载尖峰** | 配置得当的话，网关成为客户端访问服务的**唯一途径**，因此在这里实现**限流**能提供显著保护（**听起来是不是很像刚讲的断路器？——对，就是**） |
| **访问日志** | 所有进入服务的流量都过网关，于是你能**记录所有访问**；这些日志可支撑审计与运维可观测性等众多用例 |

> [!tip] 为什么要把这些放进网关而不是服务里？
> 这些当然也**可以在服务内部**解决，但显然它们是**横切关注点（cross-cutting concerns）**，不该被反复实现。使用 API 网关把开发者从「管道工（plumbing）」式的功能中解放出来、专注业务；**但更重要的是**——它提供了一个**可统一施加企业控制**的点。对 IT 运维来说，**最棘手的事情之一就是证明「所有东西」都满足了安全与合规要求——集中控制是关键**。

**网关不自己存用户**（p285）：它依赖 **身份与访问管理方案**及**身份存储**（如 **LDAP**）提供这些服务，自己只负责**执行**其中表达的策略。

> [!info] 建议复习原书图表：第 285 页 - 图 10-8
> 一个集中式 API 网关 front 若干服务：所有流量过网关；网关与**证书权威机构**、**身份与访问管理**交互；管理员有**单一控制点**；审计员可审查各服务的访问日志。核心结论：**API 网关 front 所有服务，并成为它们的策略配置与执行点**。

#### 10.2.1 The case for API gateways in cloud-native software（p286）

**问题**：API 网关已经存在并使用 15 年以上，为什么本书要讲它？——因为向云原生架构的演进给它带来了**新要求**：

| # | 新要求 | 说明 |
|---|---|---|
| 1 | **服务数量的数量级增长** | 软件组件化产生多得多的独立（微）服务。以前 IT 人员**理论上还能**在没有集中控制平面的情况下管理服务访问（虽然也不理想）；当你有**数千甚至数万个服务实例**时，**这不再可能** |
| 2 | **变更频率使手工配置彻底失效** | 服务实例在 outage 与计划升级中被不断重建；以前部署一年/半年变一次时还能手工改防火墙规则，现在**没有软件方案完全无解（intractable）** |
| 3 | **新的负载画像** | 高度分布的系统催生了重试等弹性模式，给服务带来**不同的负载画像**——**打向服务的负载比以往更不可预测**，必须保护服务免受**意外且极端**的请求量。刚学的断路器就是**已经进入 API 网关**的一种此类保护 |
| 4 | **新的商业模式** | 云原生架构真正使能了「**按量付费消费服务**」的商业模式；API 网关提供必要的**计量（metering）**，可能还带限流 |
| 5 | **parallel deploys 的路由逻辑** | 前面讲过的 parallel deploys——API 网关是**实现其路由逻辑的绝佳位置**（对安全升级流程至关重要） |

> [!tip] 结论
> 十年前 API 网关可能是「强烈建议但非必需」；**云原生软件的特性使它现在绝对关键（absolutely critical）**。

#### 10.2.2 API gateway topology（p286）

> [!question] 作者的自我反问（你此刻也该这么想）
> 「好吧，我懂为什么需要它们，但**我不喜欢你这张图 10.8**。一个集中式网关**看起来简直就是云原生反模式**。」——**你说得对！**
> 你需要的是**策略在所有服务上一致地施加**（这正是 API 网关模式的价值主张之一），但**这不意味着实现必须是集中式的**。15 年前 API 网关常被部署为集中式（哪怕做成集群）组件，但在云原生架构里**这已经改变**。

**关键论证**：本章第一节实现并研究的断路器**就是网关模式的一个例子**，而它的实现**绝对是分布式的**——**它被编译进了服务自身的二进制**（还记得 `@HystrixCommand` 注解的引入吗？）。
> **Punch line：你需要的是 API 网关模式的分布式实现。**

> [!info] 建议复习原书图表：第 287 页 - 图 10-9
> 每个服务实例前面都挂了一个 gateway（图里画了远比之前多的实例）；三种流量线：**Application traffic / Gateway operational traffic / Gateway management traffic**；管理员通过 **Policy management interface** 下发策略到各分布式网关组件；各网关把日志发往**聚合点**供审计员验证控制。核心结论：**你可以把网关想成单一逻辑实体（管理上需要），但云原生的实现最好是分布式的**——每个网关实例只处理它自己那个服务的负载，**容量规划要可控得多**。

**Zuul：一个近年流行的开源 API 网关（p288）**

> 来自我们的微服务英雄 **Netflix**。**Zuul**（名字取自《捉鬼敢死队》里的守门人角色）被描述为「**an edge service that provides dynamic routing, monitoring, resiliency, security, and more**」——正是作者归因于 API 网关模式的那些东西。
> Zuul 使用/嵌入了 Netflix 微服务框架里的若干其它组件：**Hystrix**（断路器）、**Ribbon**（负载均衡）、**Turbine**（指标）等。

```properties
zuul.routes.connectionPosts.url=http://localhost:8090/connectionPosts
server.port=8080
```

> [!note] 如何把 Zuul 放进你的拓扑？
> 完全可以做出图 10.8 那种部署，但在高度分布的架构里**建议采用更接近图 10.9 的**。事实上 **Spring Cloud 提供了把 Zuul 嵌入你的服务的方式**（就像断路器被嵌入前面的例子那样）——只需在 Maven/Gradle 依赖里加 `spring-cloud-starter-netflix-zuul`（<http://mng.bz/YP4o>），即可得到图 10.9 的拓扑。

**嵌入式网关的优点与缺点**：

| 优点 | 缺点 |
|---|---|
| 网关与服务之间**没有网络跳** | ① **配置绑定时机**：若把前述配置写进 `application.properties`，改配置就要**重新编译**；属性值可以稍后经 env 变量注入，但那仍要**重启 JVM**（或至少刷新 application context）——回想应用生命周期那一章：**越晚绑定配置，灵活性越高** |
| **不再需要主机名**，只需要 path | ② **语言绑定**：嵌入一个 Java 组件，基本意味着你的服务实现**也必须是 Java / 至少跑在 JVM 上**。本书示例虽全用 Java，但作者主张的模式**应当用你场景里最合适的语言实现**——「**我不是 Java-only 方案的粉丝**」 |
| **CORS** 顾虑消失 | ③ **关注点分离**：API 网关模式的目标之一是**把服务开发者的关注点与运维者的关注点分开**——你要给后者**在所有运行中的服务上一致施加控制**的能力，并提供一个**控制平面**让这变得可管理 |

### 10.3 The service mesh（p289）

**问题**：那么，如何以一种**与编程语言无关、更松耦合、可管理**的方式实现这种网关模式？→ **服务网格**。

#### 10.3.1 The sidecar（p289）

**定义**：sidecar 就是一个**与你的主服务并行运行的进程**。回看图 10.9，你可以把那些 gateway 服务想象成**跑在旁边**，而不一定是嵌入的。为满足「不被编译进服务二进制」的要求，这意味着 **gateway sidecar 作为独立进程**与主服务进程并行运行。

> [!tip] Kubernetes 的 pod 抽象让这件事变得漂亮
> **pod 是 Kubernetes 里最小的部署单元**，包含**一个或多个容器**。你可以把**主服务放在一个容器里、网关服务放在另一个容器里，两者跑在同一个 pod 中**（图 10.10）。
> - 每个容器有**自己的运行时环境** → 主服务可以跑在 JVM 里，而网关 sidecar 可以用 **C++** 实现 → **缺点①（语言绑定）被解决**。
> - 但此时网关与主服务之间的通信变成了**进程间、甚至容器间**的通信 → **意味着一跳网络**。而 **pod 内所有服务共用同一个 IP 地址**，可以经 **localhost** 互相访问 → **网络跳的开销极小**。

**Envoy（<https://www.envoyproxy.io>）**：当今最流行的 sidecar 实现之一。最初由网约车公司 **Lyft** 构建；**用 C++ 编写的分布式代理**，极其高效。可用在多种部署拓扑中，最常见的是**每个实例 front 一个服务实例**（即图 10.10 那种拓扑）。

> [!warning] 「代理」还是「网关」？——作者自我纠正（p289–290）
> 上面把 Envoy 描述成 proxy 而不是 gateway，这个描述「有点不老实」：**Envoy 不止充当网关，它还代理客户端**。
> 回看图 10.7：你在**客户端的出向交互**上加了重试行为，又在**服务端的入向**加了断路器——**后者实现的是网关模式，前者是代理**。
> **Punch line：Envoy 在交互的客户端一侧实现代理，在服务端一侧实现反向代理/网关。**
> → 图 10.11 / 10.12：云原生架构的关键元素「**交互**」现在**通过 sidecar 来编程**。Envoy 在这些交互的边缘实现了**重试、断路器、限流、负载均衡、服务发现、可观测性**等一整套模式。

> [!tip] 责任归属（作者反复强调）
> 尽管**你（应用开发者/架构师）必须理解**本书覆盖的这些模式，但**你并不总是负责实现它们**。（「this is pretty cool」）

> [!info] 建议复习原书图表：第 290 页 - 图 10-10
> 每个 `Pod` 里画了两个容器：主服务 + `Gateway`。核心结论：**分布式网关以 sidecar 形式跑在每个服务旁边**；在 K8s 里靠「**一个 pod 跑两个容器**」实现。

> [!info] 建议复习原书图表：第 291 页 - 图 10-11 与 图 10-12
> 图 10.11 = 图 10.7 用 sidecar 重画（客户端 sidecar proxy 实现重试+fallback；服务端 sidecar proxy 实现断路器+fallback）；图 10.12 = 图 10.10 的 gateway 被具体化为 **Envoy** sidecar。核心结论：**交互现在是「代理与代理之间」的交互**。

#### 10.3.2 The control plane（p292）

**还剩两个缺点未解决**——都归结为**代理与网关的可管理性**。→ 这就是服务网格登场的地方。

**定义**：看图 10.12，一堆 Envoy 代理通过承载交互的通道互相连接，**看起来像一张网（mesh）**，故名。**服务网格包含这一组互联的 sidecar，并加了一个用于管理这些代理的控制平面**。

**Istio（<https://istio.io/>）**：当今使用最广泛的服务网格之一，由 **Google、IBM、Lyft** 孵化的开源项目。
- **扩展 Kubernetes**，用 **pod 原语**作为 Envoy sidecar 的部署机制；
- 标语：**"Connect, secure, control, and observe services"**；
- 通过支持 **sidecar 自动注入**、并提供用于 **Envoy 代理配置、证书处理、策略执行**的组件来实现；
- **控制平面 API** 提供通往该管理控制平面的接口。

> [!info] 建议复习原书图表：第 293 页 - 图 10-13
> 在图 10.12 之上加出 **Service mesh control plane**（`Configure proxies` / `Interface with external services` / `Auth and certificate handling` / `Service mesh API`），管理员经管理接口下发策略给所有网关组件。核心结论：**服务网格 = sidecar 集合 + 用于管理它们的控制平面**。

> [!tip] 作者的强烈建议与下一章预告
> **服务网格已成为运行云原生应用的平台中不可或缺的一部分。我强烈建议你使用这项技术。**
> 最后还剩一个以交互为中心的话题：**troubleshooting**。无论主流是请求/响应式还是事件驱动，**用户体验都是几十甚至上百个服务相互作用的反映**——当某处不对劲时，**究竟该如何找到根因**？→ 下一章。

### Summary（p294）

- 有一大批模式被设计成**坐在服务的前沿**，控制与该服务的交互如何被处理。
- 断路器是**保护服务不被负载压垮**（包括由重试风暴产生的流量）的基础模式。
- API 网关**早于**云原生软件架构出现，但已经演进得能在「高度分布、持续变化」的新语境下良好运作。
- 施加在交互**客户端一侧与服务一侧**的模式，都可以**被封装进一个 sidecar 代理并以此部署**。
- 服务网格在 sidecar 代理之上**增加了一个管理平面**，使运维者能够**控制安全、提供可观测性，并配置**构成云原生软件的那组服务/app。

> [!question] 第 10 章自测
> 1. 服务的四类交互相关关注点是什么？断路器与 API 网关各覆盖哪些？
> 2. 电气断路器比喻是什么？软件版本与它有哪两点不同？
> 3. 三态（Closed / Open / Half-Open）的语义与四个转换条件？
> 4. 图 10.3 三种场景的差别？为什么说断路器是「善意模式」？
> 5. 断路器如何「显著减少延迟的时长与频率」从而加快恢复？
> 6. `PostsService` 重构把什么与什么分开了？断路器与主服务是否同进程？
> 7. 表 10.1 两行的数字分别是什么？
> 8. Hystrix 的两个默认值是什么？`sleepWindowMilliseconds` 默认多少？
> 9. 本书副标题相关那条 NOTE 说了什么？
> 10. 客户端 fallback 与服务端 fallback 的决策语境有何不同？为什么替代成功响应必须充分文档化？
> 11. Hystrix fallback 的两个要点（何时被调用 / 可链式）？
> 12. 为什么「网络恢复后返回实时内容」只需不到 5 秒？
> 13. 表 10.2 五行的完整数字？
> 14. 消费者与提供者各自对 API 契约的责任是什么？
> 15. API 网关的四类能力？为什么不放在服务里做？
> 16. 网关自己存用户吗？它依赖什么？
> 17. 云原生给 API 网关带来的五条新要求？
> 18. 为什么「集中式网关是云原生反模式」这个质疑是对的？正确答案是什么？
> 19. Zuul 是什么、来自谁、嵌入了哪些组件？配置写法？
> 20. 嵌入式网关的 3 个优点与 3 个缺点？
> 21. sidecar 是什么？K8s 的哪个抽象让它变漂亮？为什么 pod 内的网络跳开销极小？
> 22. Envoy 来自哪家公司、用什么语言写？为什么作者说把它只叫 gateway「有点不老实」？
> 23. 服务网格 = 什么 + 什么？Istio 由谁孵化、标语是什么？

---

## 第 11 章 Troubleshooting: Finding the needle in the haystack（p295）

> [!abstract] 本章主线：「给我一辆法拉利，却没有仪表盘」
> **开篇故事（2013）**：作者当时在和 Cloud Foundry 开源平台的**第一批企业客户**之一合作，每几周去拜访一次。无论她描述的功能集多酷，那家组织的一位工程师总会回应类似的话：**「Cornelia，你这是给了我一辆法拉利，却没有仪表盘。」**——当时我们还没把**可观测性**能力做好，而**任何客户都不可能**把一个无法充分监控其健康、以及其上运行的 app 健康度的系统投入生产。**那位叫 Srini 的客户工程师说得太对了。**
>
> **两个新挑战**：
> | 挑战 | 表现 | 后果 |
> |---|---|---|
> | **短暂性（ephemerality）** | 服务所在的容器** constantly in flux**——在升级等生命周期操作中被删除替换，或因 OOM 等灾难性事件重建 | 过去那些「**在运行时环境里到处翻找线索**」的排障实践失效了。**你不能再指望那个运行时环境还在** |
> | **高度分布** | 一个用户请求**扇出**成几十甚至几百个下游请求 | 过去许多组件跑在**单进程**里、可以相对轻松地**沿调用栈 navigate**；现在调用横跨大量分布式服务，而你**仍然想理解那个「调用栈」长什么样** |
>
> 系统与应用可观测性解决方案本身不新（runbook 里很早就有一大块是关于「如何评估软件是否运行良好、如何尽早识别异常」）；但云原生架构带来了**新挑战**，需要**新的工具与实践**。

### 11.1 Application logging（p296）

**核心考点**：我不会花时间说服你写日志——那是**table stakes（入场券）**。我要主张的是：**日志的管理应当完全位于应用代码之外**。

> [!note] 这不是云原生独有的主张，而是对所有软件都好
> **应用代码只表达「应该记录什么」；那条日志出现在哪里，应完全由应用部署决定，而不是 app 自己。** 许多框架支持这种做法：**Apache Log4j** 及其后继者 **Logback**（<https://logback.qos.ch/>）——本书代码示例**一直用的就是后者**。

```java
logger.info(utils.ipTag() + "New post with title " + newPost.getTitle());
```

> 这条消息最终出现在某个文件里、控制台里、还是别的地方，**由部署决定**。

**为什么云原生下应发往 stdout / stderr（四条理由，p297）**：

| # | 理由 | 细节 |
|---|---|---|
| 1 | **文件是禁区** | 本地文件系统**只活到容器活着的那一刻**。你需要在 app 实例及其容器**消失之后**（我敢说，**尤其是之后**）还能访问日志。确实有些编排系统支持挂生命周期独立于容器的外部存储卷，但**语义复杂**，且与众多其它应用/实例**争用的风险很大** |
| 2 | **标准化 / 无厂商锁定** | 很大程度上受开源兴起及其对专有方案的抵触推动——我们力求在能标准化的地方标准化。**不想在 JBoss 上一种做法、WebSphere 上另一种、WebLogic 上又一种**。**Stdout 与 stderr 无处不在，没有厂商锁定** |
| 3 | **与操作系统无关** | 不仅厂商无关，还 **OS 无关**：Linux、Windows 或其它 OS 上**概念相同、能力相同** |
| 4 | **它们是流式 API** | **日志毫无疑问就是流**——没有起点也没有终点，条目只是持续流出。条目出现在流里时，**流处理系统可以妥善处理** |

**平台是你的朋友（p297）**：app 实例使用 **SLF4J**（Logback 等日志框架的**门面/façade**）对象生成日志条目并发往 stdout/stderr；当你执行 `kubectl logs -f pod/posts-fc74d75bc-92txh` 时，Kubernetes CLI 会接入并把流条目呈现在你的终端。

**多实例日志聚合（p297–298）**：

```bash
$ kubectl logs -l app=posts
2018-12-02 22:41:42.644  ... s.c.a.AnnotationConfigApplicationContext ...
2018-12-02 22:41:43.582  ... trationDelegate$BeanPostProcessorChecker ...
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v1.5.6.RELEASE)
2018-12-02 22:41:44.309  ... c.c.c.ConfigServicePropertySourceLocator ...
...
2018-12-02 22:42:38.098  : [10.44.4.61:8080] Accessing posts using secret
2018-12-02 22:42:38.102  : [10.44.4.61:8080] getting posts for userId 2
2018-12-02 22:42:38.119  : [10.44.4.61:8080] getting posts for userId 3
...
2018-12-02 22:41:21.155  ... s.c.a.AnnotationConfigApplicationContext ...
...
2018-12-02 22:42:46.297  : [10.44.2.57:8080] Accessing posts using secret
2018-12-02 22:42:46.298  : [10.44.2.57:8080] getting posts for userId 2
2018-12-02 22:42:46.305  : [10.44.2.57:8080] getting posts for userId 3
2018-12-02 22:53:30.260  : [10.44.2.57:8080] Accessing posts using secret
2018-12-02 22:53:30.260  : [10.44.2.57:8080] getting posts for userId 2
2018-12-02 22:53:30.266  : [10.44.2.57:8080] getting posts for userId 3
```

> [!warning] 两个必须注意的点（p299–300）
> 1. **多实例的日志并没有按时间交错**：先是一个 pod 实例的全部条目，接着是第二个实例的。
> 2. **几乎总是很重要的**：日志条目必须**能归属到具体的 app 实例**。上面靠 IP 区分（`10.44.4.61` 与 `10.44.2.57`）。
>    - **理想情况**下，实例标识应由**框架或平台**添加，从而让**应用代码对运行时环境保持无感知**。
>    - **Kubernetes 不做这件事**。你看到的 IP 与端口是通过我们实现里的 **`Utils` 包**加上的；作者按第 6 章的应用配置指引，把平台细节抽象掉、经环境变量注入 IP，但**她更希望平台能不经开发者任何努力就带上这类标识**。
>    - **Takeaway**：作为应用开发者，**你可能需要留意确保日志输出里包含「该条目属于哪个 app 实例」的信息**。

**平台侧：聚合只是要素之一**（p300）。日志还需要**规模化摄取、存储**，以及支持**检索与分析**大量数据的接口。
- **ELK stack**（<https://www.elastic.co/elk-stack>）：聚合了 **Elasticsearch、Logstash、Kibana** 三个开源项目来满足这些需求；
- 商用方案如 **Splunk** 提供可比能力。
- 只要你把日志发往 stdout/stderr、并确保条目可归属到具体实例，**你就做到了让这类系统提供强可观测性所需要的一切**——并且**即使应用容器消失，日志条目也能被保留**。

### 11.2 Application metrics（p300）

**核心考点**：日志之外还需要**应用指标**才能做到整体监控。指标通常比日志文件提供**更细粒度**的洞察——**指标是结构化的，而日志文件通常最多是半结构化/非结构化的**。框架几乎总是既**自动生成一组默认指标**，又**允许发出自定义指标**。默认指标一般包括**内存与 CPU 消耗**、以及 **HTTP 交互**（适用时）；对 Java 这类语言，通常还包括 **GC** 与**类加载器**相关指标。

**Spring 的 actuator（p300）**：除了之前用过的 `/actuator/env`，actuator 还提供 `/actuator/metrics`。

```bash
$ curl 35.232.22.58/actuator/metrics | jq
{
  "mem": 853279,
  "mem.free": 486663,
  "processors": 2,
  "instance.uptime": 2960448,
  "uptime": 2975881,
  "systemload.average": 1.33203125,
  "heap.committed": 765440,
  "heap.init": 120832,
  "heap.used": 278776,
  "heap": 1702400,
  "nonheap.committed": 90584,
  "nonheap.init": 2496,
  "nonheap.used": 87839,
  "nonheap": 0,
  "threads.peak": 43,
  "threads.daemon": 41,
  "threads.totalStarted": 63,
  "threads": 43,
  "classes": 8581,
  "classes.loaded": 8583,
  "classes.unloaded": 2,
  "gc.ps_scavenge.count": 1019,
  "gc.ps_scavenge.time": 8156,
  "gc.ps_marksweep.count": 3,
  "gc.ps_marksweep.time": 643,
  "httpsessions.max": -1,
  "httpsessions.active": 0,
  "gauge.response.metrics": 1,
  "gauge.response.connectionPosts": 56,
  "gauge.response.star-star": 20,
  "gauge.response.login": 2,
  "counter.span.accepted": 973,
  "counter.status.200.metrics": 3,
  "counter.status.404.star-star": 1,
  "counter.status.200.connectionPosts": 32396,
  "counter.status.200.login": 53
}
```

> 解读：该实例已在 `/connectionsposts` 端点成功返回 **32,396** 次、在 `/login` 端点 **53** 次、在 `/actuator/metrics` 本身 **3** 次，并返回过 **1 次 404**。

> [!warning] 云原生带来的新关注点（p301）
> 应用指标的使用远比云原生应用更早、更普遍；和日志一样，关键关注点是**确保指标数据在运行时环境消失之后仍然可用**。你必须**把指标弄出 app 与运行时上下文**——两种基本方式：**pull（拉）** 与 **push（推）**。

#### 11.2.1 Pulling metrics from cloud-native applications（p302）

**机制**：一个 metrics aggregator 被实现为 **collector**，向每个应用实例**请求**指标数据并存入**时序数据库**（图 11.1）——有点像你刚才那次对 `/actuator/metrics` 的 curl：**collector 作为客户端发请求，app 实例响应所需数据**。

> [!question] 那刚才那个 curl 有什么不对？
> 在「只有一个实例」或「把少数几个实例各自当作独立实体」的年代，经 HTTP 发请求没问题——你可以**直接针对每个实例**。但现在**多实例 + 负载均衡**，你只会拿到**某一个**实例的指标，**而且你不知道是哪一个**。
> **这听起来很耳熟，对吧？** → 与「日志条目无法关联到具体实例」是同一个问题（我们用 `Utils` 包在日志里带上实例标识**部分解决**了它）。
> 而且不止如此：**采集指标时，你希望以固定间隔为每个实例一致地取值**，而负载均衡器通常**不会像你需要的那样均匀分发请求**。

**解法**：让 **collector 完全控制**「从哪些实例拉、以什么间隔拉」——**collector 要自己决定往哪儿发请求，而不是让负载均衡器挑**。→ **这又耳熟了**：这就是第 8 章学的**客户端负载均衡**，而客户端负载均衡的一部分就是**服务发现**。

**流程（图 11.2，p302–303）**：

| 步骤 | 说明 |
|---|---|
| ① 每个间隔，collector 向**每个实例**请求指标 | 实例必须**可被单独寻址**，才能保证每个间隔都触达所有实例 |
| ② 实例集合通过**服务发现协议**获得；调用该协议的频率可变化 | **每个间隔都查**代价高，但能最快反映拓扑变化；若能容忍「新实例的指标被短暂漏采」，就可以降低频率 |
| ③ **服务发现间隔与采集间隔分离** | 得到**更松耦合**的方案 |

> [!warning] pull 模式的一个麻烦（p303）
> **collector 必须能访问到它要取数据的每一个实例**——每个实例的 IP 必须能从 metrics aggregator 寻址。而**服务实例往往只能从某个执行环境内部被单独寻址**。
> 本书示例部署里就只有 Connections' Posts 服务能从集群外访问 → **因此 metrics gatherer 也必须部署在同一个网络空间内**。
> **Kubernetes 环境下常见做法：把 Prometheus（<https://prometheus.io/>）部署在 K8s 集群内部**（图 11.3）——这样它可以使用**内嵌的 DNS 服务**并直接访问应用实例。

> [!info] 建议复习原书图表：第 302 页 - 图 11-1
> Metrics aggregation 以固定间隔轮询每个服务实例（各服务多个实例），值存入 time-series database。核心结论：**pull 模式下每个服务实现一个 metrics 端点，被按固定间隔访问以采集并存储数值，供后续检索与分析**。

> [!info] 建议复习原书图表：第 303 页 - 图 11-2
> collector 内含「Client-side load balancer + Service discovery」，服务注册表里列出 `Connections' Posts: 10.44.3.48 / 10.44.2.66 / 10.44.4.73 / 10.44.2.65`、`Connections: 10.44.1.51 / …`、`Posts: 10.44.4.23 / …`，并画出 `http://10.44.3.48/metrics` 等直连。核心结论：**collector 必须在每个间隔触达每个服务实例，因此必须自己控制负载均衡，并通过服务发现协议保持 IP 变更的最新**。

> [!info] 建议复习原书图表：第 304 页 - 图 11-3
> Kubernetes 内部画出 Service registry（**CoreDNS，K8s 内置**）与 Metrics aggregation（**Prometheus**），并注明「All services running in the same network space」。核心结论：因为实例 IP **只能从运行时环境内部**访问（外部访问走 LB），**采集器一般也要部署在同一网络空间**；在 K8s 里这还让你能用**内置 DNS** 做服务发现。

#### 11.2.2 Pushing metrics from cloud-native applications（p304）

**机制（图 11.4）**：每个 app 实例**负责**按固定间隔把指标投递给 metrics aggregator。

> [!tip] 好消息：你不必自己扛
> 作为应用开发者，你可能本能地抗拒「承担投递指标数据的负担」——写这种代码会把你从**为客户与组织交付价值的核心业务逻辑**上拉开。但就像本书讲过的众多**横切关注点**一样，**指标生成与投递的大部分工作都被我们可靠的框架与平台接管了**。

**实现与难点（p305）**：
- 推送式实现一般用**一个 agent**，负责采集并把指标投递给 aggregator；agent 通常**通过在 POM/Gradle 构建文件里加一个依赖被编译进应用二进制**。
- **更棘手的是**：由于我们的 app 与 agent 所处的环境**持续变化**，**在部署时以及持续的系统管理过程中正确配置该 agent** 才是难点。
- 例：**metrics aggregator 的 IP 必须被配置进运行中的 app**，agent 才知道往哪儿发。按**第 6 章**的最佳实践，**初始部署**时这很直接；但要**对已运行的应用做配置变更**必须谨慎——如**第 7 章**所述。
- 你可能会想「这不就是标准的服务发现（第 8 章）吗？」——但**因为指标投递往往相当耗资源**，把服务发现协议塞进指标投递流程**可能产生不可接受的延迟**。

**sidecar 正适合做指标采集（p305）**：
- sidecar 可被 pod 内其它容器经 **localhost** 访问，**实际上把 app 与「指标采集服务的变更」隔离开**；
- **应用内的 agent 只需把指标投递给 sidecar，sidecar 再负责转发给外部 collector**（图 11.5）；
- 若 collector 的坐标变了，**app 的配置不变 → 无需任何应用生命周期操作**；
- **服务网格的控制平面可以把新的 IP 推送到整个 mesh，更新所有 sidecar**；而 **Envoy** 这类 sidecar 还具备 **hot restart** 能力，能更轻松地适应配置变更。

> [!tip] 额外价值：sidecar 甚至可以**在没有 agent 的情况下**提供可观测性
> 因为它**代理进出应用的所有流量**，它可以**代表应用生成许多指标**——例如 **HTTP 状态码计数、延迟**等，都可以被采集或计算出来并投递，**应用代码里什么都不用做**。
> 这是「聪明的架构与创新的框架**把业务关注点与运维关注点分离**」的杰出范例。**用对平台，可以把应用开发者从大量顾虑中解放出来，让他们专注代码的业务产出。**

> [!note] 注意这一段里作者回指了大量前文章节（第 6 章配置、第 7 章生命周期、第 8 章服务发现、第 10 章 sidecar/网关）。
> **解决云原生应用的指标管理问题，最好的办法就是应用云原生模式**——本节的例子正是如此。

> [!info] 建议复习原书图表：第 304 页 - 图 11-4
> 每个服务按固定间隔把指标发给 aggregation 服务，值存入 time-series DB。核心结论：**push 模式下每个服务主动发送指标**。

> [!info] 建议复习原书图表：第 306 页 - 图 11-5
> 在图 10.13 的服务网格图上叠加 `Metrics delivery`：app → sidecar → metrics aggregation → time-series DB；控制平面多了 `Configure metrics handling`。核心结论：**使用服务网格时，应用服务只需配置为连到本地 sidecar 代理，控制平面负责保持指标投递组件配置的最新**。

### 11.3 Distributed tracing（p306）

**核心考点**：当代码都跑在**同一进程**里时，我们可以用成熟工具**跟随并排查执行流**：源码级调试**从方法跳到方法**（配置正确时甚至能**步进进通过库引入的代码**）；异常发生时，打印到控制台/输出到日志的**调用栈**会展示调用序列——这通常对诊断很有帮助。
但现在，一次应用调用可能引发**一连串下游请求**，它们通常**跑在进程外**，而且**常常跑在完全不同的运行时上下文**（不同容器、不同主机）。**你怎么看到等价于调用栈的东西？**

> **业界已流行且有扎实工具支撑的技术就是分布式追踪**。它让我们得以看清「例如一次 Netflix 首页访问」所引发的全部下游请求的**扇出**（图 11.6，来自 Netflix 的 Scott Mansfield 的演讲图）。

**Zipkin（<https://zipkin.io/>）**：当今相当流行的技术，**仿照 Google 于 2010 年发表的 Dapper 论文**中的分布式追踪研究而建（论文《Dapper, a Large-Scale Distributed Systems Tracing Infrastructure》，<http://mng.bz/178V>）。

**技术的两个核心（p308）**：

| 要素 | 说明 |
|---|---|
| **Tracers（追踪标识）** | 被**插入请求与响应**中的**唯一标识符**，据此可以找到相关的应用调用 |
| **控制平面** | 用这些 tracer **把一批「按设计彼此独立」的调用组装成调用图（call graph）** |

**传播机制**：当服务 A 被调用、且 A 向下游服务 B 发请求时，**A 的请求里带的 tracer 会被传递给 B**。于是该 tracer 在每个服务的运行时上下文中都可用——**关键是**——**它可以被包含进任何指标或日志输出**。把它与服务上下文的其它数据（例如**时间戳**）一起使用，你就能**把流经一组服务的流程拼出来**。

> [!info] 建议复习原书图表：第 308 页 - 图 11-7
> Service A / B / C / D 各自带一个 `Tracer = ` 的请求线；各服务把「含 tracer 的 metrics 信息」输出到 `Distributed trace aggregator`，存储形如 `00:45:51 Service A, 00:45:52 Service B, 00:45:53 Service C, 00:45:54 Service D, 00:45:54 Service C, …`。核心结论：**从存储的数据里，你可以重建一组相关组件调用的「调用栈」**（例如：进入 A 的请求触发了到 C 的调用；一个不相关的到 B 的请求也引发了到 C、再到 D 的调用）。

**跑起来（p309–310）**：

```bash
cd cloudnative-troubleshooting
./deleteDeploymentComplete.sh all
./deployServices.sh
mysql -h <public IP address of your MySQL service> \
 -P <port for your MySQL service> -u root -p     # 密码是 password
create database cookbook;
./deployApps.sh
curl -i -X POST -c cookie \
  <connectionsposts-svc IP>/login?username=cdavisafc
curl -b cookie <connectionsposts-svc IP>/connectionsposts | jq
kubectl logs -l app=connectionsposts
kubectl logs -l app=connections
kubectl logs -l app=posts
```

#### 11.3.1 Tracer output（p310）

**Listing 11.1 / 11.2 / 11.3 三个服务的日志节选（p310）**：

```
2019-02-25 02:20:11.969 [mycookbook-connectionsposts,2e30...,2e30...]
➥ getting posts for user network cdavisafc
2019-02-25 02:20:11.977 [mycookbook-connectionsposts,2e30...,2e30...]
➥ connections = 2,3
2019-02-25 02:20:11.974 [mycookbook-connections,2e30...,9b5f...] getting
➥ connections for username cdavisafc
2019-02-25 02:20:11.974 [mycookbook-connections,2e30...,9b5f...] getting
➥ user cdavisafc
...
2019-02-25 02:20:11.987 [mycookbook-connections,2e30...,b915...] getting
➥ user 2
...
2019-02-25 02:20:11.994 [mycookbook-connections,2e30...,990f...] getting
➥ user 3
2019-02-25 02:20:11.980 [mycookbook-posts,2e30...,33ac...] Accessing posts
➥ using secret ...
2019-02-25 02:20:11.980 [mycookbook-posts,2e30...,33ac...] getting posts
➥ for userId 2
2019-02-25 02:20:11.981... [mycookbook-posts,2e30...,33ac...] getting posts
➥ for userId 3
```

**方括号里三个值的含义**：

| 位置 | 含义 |
|---|---|
| 第 1 个 | **应用名**（如 `mycookbook-connectionsposts`） |
| 第 2 个 | **trace ID**——正是前面讲的 tracer |
| 第 3 个 | **span ID**——标识**每一次唯一的 app 调用**；可用于把「同一次服务执行」内的指标或日志关联起来 |

**从输出能读出什么（p311）**（trace/span ID 是 Spring 生成的十六进制数，这里截断为前四位）：

| 观察 | 结论 |
|---|---|
| curl 打到 Connections' Posts → 生成以 `2e30` 开头的 trace ID | 起点 |
| 该调用是**最外层**调用 → 该数字**同时**也是 span ID（`2e30…`） | 代表「为 cdavisafc 关注的人生成博文列表」这项工作 |
| Connections' Posts 的所有日志输出都带这对值 | — |
| Connections 被调用 **3 次** | ① 所有输出 trace ID 都是 `2e30` → 知道它们都源于你那次 curl；② 有 **3 个 span ID**（`9b5f…`、`b915…`、`990f…`）→ 知道被调用了 3 次 |
| Posts 被调用 **1 次**（span `33ac`） | trace ID 是 `2e30` → 同样源于那次 curl |
| 每行开头都有**时间戳** | 用于排序 |

> [!info] 建议复习原书图表：第 311 页 - 图 11-8
> 从带标注的日志拼出 trace ID = `2e30` 的这次请求流：`Connections' Posts invocation (spanID=2e30)` → `Connections invocation (9b5f)` → `Posts invocation (33ac)` → `Connections invocation (b915)` → `Connections invocation (990f)`，每个点旁标着毫秒位（969/977/974/974/980/980/981/987/994）。核心结论：**注意你从 trace 输出里看不到这些调用是「从哪里」发出的**。

**能拼出的流程（p312）**：
1. （用你最初的 curl）Connections' Posts 被调用；
2. Connections 被调用（**取我关注的用户列表**）；
3. Posts 被调用（**带上这些 connection 的 id 取博文列表**）；
4. （对返回的每篇博文——共两篇）Connections 被调用（**取发帖者的名字**）。

> [!warning] 括号里 vs 括号外（必考）
> 作者把部分内容**加了括号**，因为那是**你和我知道的示例应用语义**；而**未加括号的部分才是在 trace 输出里能看到的**。→ 在图 11.8 里，**你对括号内的细节是盲的**。图 11.9 补上了这些额外短语带来的细节（例如 `curl /connectionsposts traceID = null`、`GET /connections traceID = 2e30`、`GET /posts traceID = 2e30` 等）。
> **注意**：图 11.9 箭头上的这些数据**本来也可以被插入日志输出**，但 **Spring Cloud 库没有这么做**。

#### 11.3.2 Assembling traces via Zipkin（p313）

**Zipkin 提供什么**：一个**存储带 trace/span 标注的指标**的数据存储，以及一个**显示数据并支持在其中导航**的用户界面。**服务负责把数据投递到 Zipkin 存储**。

> [!warning] 采样是分布式追踪的**最佳实践**（p313，必考）
> 把数据送出服务**要消耗资源**：内存、CPU 周期、I/O 带宽。
> - 前面讲的指标是**以服务为作用域**的（采集「这个运行中的服务运作得如何」）——你可以决定**每秒采一次**；
> - 现在讲的指标是**以服务调用为作用域**的——若一个服务每秒响应 **100 个请求**而你为**每一次调用**都采集，那就是**两个数量级**的资源开销。
> → **最佳实践：只对全部服务请求的一个子集采集追踪指标。**

```yaml
          - name: SPRING_SLEUTH_SAMPLER_PERCENTAGE
            value: "0.01"
```

> 这会让 **1%** 的请求生成追踪指标并发送给 Zipkin。

```bash
kubectl create configmap zipkin-jmeter-config \
 --from-file=jmeter_run.jmx=loadTesting/ConnectionsPostsLoadZipkin.jmx
kubectl create -f loadTesting/jmeter-deployment.yaml
echo http://\
$(kubectl get service zipkin-svc \
-o=jsonpath={.status.loadBalancer.ingress[0].ip})"/"\
$(kubectl get service zipkin-svc \
-o=jsonpath={.spec.ports[0].port})
```

**Zipkin UI 结果（图 11.10，p314）**：列出 **5 条 trace**，每条对应一次对 Connections' Posts 的 curl。第一条耗时**接近 900 ms**；第二、三条**不到 300 ms**；最后两条**不到 150 ms**。点击第四条那条标着 **"141.813ms 5 spans"** 的浅灰条 → 得到图 11.11。

> [!info] 建议复习原书图表：第 315 页 - 图 11-11
> 展开一次调用的若干 span：Connections' Posts 的 span 横跨整个 **141 ms**；下游请求的 span 也可见——**到 Connections 取关注列表**、**到 Posts 取博文列表**、**再两次回到 Connections 取发帖者名字**。核心结论：**这正是由先前日志输出推导出的流程**；图 11.11 相当于**把图 11.8 放倒**。

**再制造一次网络中断，看追踪如何暴露问题（p315–316）**：

```bash
./loadTesting/alternetwork-db.sh add      # 断开 10–15 秒
./loadTesting/alternetwork-db.sh delete   # 恢复
```

> [!info] 建议复习原书图表：第 316 页 - 图 11-12
> 代表整次调用长度的条变成了**浅红色**（例如 **"26.488s 22 spans"**）——这是 trouble 的**第一个信号**；每次调用的 span 数也从健康时的 5 个变成了**远多于 5 个**。核心结论：**红色 + span 数暴增 = 下游请求返回了错误**。

> [!info] 建议复习原书图表：第 316 页 - 图 11-13
> 展开某条红色 trace 的细节：**对 Posts 服务的重复失败调用，每次约 500 ms**——这正是 Connections' Posts 发出的 HTTP 调用的 **read timeout** 值。核心结论：**你在这里看到了重试！** 因为 Posts 与其数据库之间网络中断，Posts 无法生成响应，来自 Connections' Posts 的请求超时；而作者从**第 9 章**拉进本项目的正是那个**「粗暴的、极不善良的」重试**版本。网络恢复后，到 Posts 的调用成功，Connections' Posts 的执行得以收尾。

> [!info] 建议复习原书图表：第 317 页 - 图 11-14
> 网络恢复后不久再看 trace 列表：下游请求重新成功，但从 Connections' Posts 请求**耗时**可以看出**积压的流量需要时间才能消散**。

> [!tip] 全节收束（p317）
> 借助分布式追踪技术，你对云原生应用的运行获得了宝贵洞察：**迅速看出错误在何时、何处被抛出**，并能**跟踪从一次 outage 修复回到稳定的路径**。好消息是：**使用 Spring 这类框架时，这些能力很容易被加进实现里**。

#### 11.3.3 Implementation details（p317）

**两个关注点 → 两个依赖**（加入各项目的 POM）：

| 关注点 | 依赖 |
|---|---|
| **插入 trace ID** | `spring-cloud-starter-sleuth` |
| **控制平面**（收集含 trace ID 的指标并把相关调用链接起来） | `spring-cloud-sleuth-zipkin` |

**Listing 11.4 三个微服务的 `pom.xml` 新增（p318）**：

```xml
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-sleuth</artifactId>
            <version>2.0.3.RELEASE</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-sleuth-zipkin</artifactId>
            <version>2.0.3.RELEASE</version>
        </dependency>
```

> **Spring Cloud Sleuth** 负责 trace/span ID 的**生成与传播**：加入第一个依赖就会让这些值出现在你前面研究过的日志文件里；**第二个依赖**增加「把指标投递到 Zipkin 服务器」——服务器地址通过 `spring.zipkin.baseUrl` 属性配置到每个服务。

**Listing 11.5 三个微服务的 deployment yaml 新增（p318）**：

```yaml
- name: SPRING_APPLICATION_JSON
  value: '{"spring":{"zipkin":{"baseUrl":"http://zipkin-svc:9411/"}}}'
- name: SPRING_SLEUTH_SAMPLER_PERCENTAGE
  value: "0.01"
```

> [!note] 注意你是**按名字**（`zipkin-svc`）寻址 Zipkin 服务的——Kubernetes 内置的**服务发现协议**帮你完成实际绑定（呼应第 8 章）。示例里 Zipkin 服务由 `zipkin-deployment.yaml` 部署。

> [!tip] 「就这样」
> **没错——你不需要改动代码里的任何其它东西来启用分布式追踪。它完全由 Spring 框架处理。**
> 分布式追踪带来的价值**配得上**这个级别的投入；**即使你用的语言没有同等支持，也值得再多花一点力气**。写书时 Zipkin 已存在 **Java、JavaScript、C#、Golang、Ruby、Scala、PHP、Python** 等语言的库；这项被广泛采用的技术也被包含在 **Istio**（见 10.3.2）等其它架构中。

### Summary（p318）

- **指标与日志条目都必须被主动地从服务所处的运行时上下文里「抽出来」**，因为那些执行环境**常常在服务遇到问题或被升级之后就不再可用**。**我们服务的执行环境应被视为短暂的（ephemeral）。**
- 从服务的**多个实例**聚合日志条目对可观测性很重要；通常更偏好**能按时间顺序把来自不同服务的条目交错呈现**的方案。
- 日志、指标、追踪数据的采集**在 sidecar 代理中实现效果很好**——这让应用能专注业务逻辑，并把运维需求集中到服务网格里。
- 成熟的**分布式追踪**技术及其实现，为你的分布式应用的健康与性能提供宝贵洞察。
- **本书前面覆盖的许多模式，都被用在提供必要可观测性的解决方案中**——**应用配置、应用生命周期、服务发现、网关、服务网格**全都登场。

> [!question] 第 11 章自测
> 1. 「法拉利没有仪表盘」的故事出自哪里？Srini 的批评是什么？
> 2. 云原生给可观测性带来的两个新挑战分别是什么？
> 3. 作者对日志管理的主张是什么？「记录什么」与「记录到哪儿」分别由谁决定？
> 4. 为什么日志应发往 stdout/stderr（四条理由）？
> 5. SLF4J 是什么？`kubectl logs -f` 的背后机制？
> 6. `kubectl logs -l app=posts` 的输出**不交错**意味着什么？为什么「条目可归属到具体实例」如此重要？K8s 做到这一点了吗？
> 7. ELK 是哪三个项目？商用对照是谁？
> 8. 指标 vs 日志的差别（结构化/粒度）？默认指标一般有哪些？
> 9. `/actuator/metrics` 输出里 `counter.status.200.connectionPosts = 32396` 说明什么？
> 10. pull 模式下，为什么「直接 curl 一个 LB 后的 metrics 端点」不对？解法是什么（与第 8 章哪个概念相同）？
> 11. 服务发现间隔与采集间隔分离带来什么好处？
> 12. pull 模式的一个麻烦是什么？为什么 Prometheus 常被部署在 K8s 集群内部？
> 13. push 模式的 agent 如何被引入？运行时最难的是什么？为什么不能简单用服务发现？
> 14. sidecar 做指标采集的三个好处？Envoy 的什么能力帮上忙？即使没有 agent，sidecar 还能做什么？
> 15. 分布式追踪的两个核心要素是什么？Zipkin 仿照哪篇论文？
> 16. 日志方括号里三个值分别是什么？span ID 的作用？
> 17. 从 Listing 11.1–11.3 能读出「Connections 被调用 3 次」的依据是什么？
> 18. 图 11.8 与 11.9 的差别（括号内的语义 vs trace 里能看到的）？
> 19. 为什么分布式追踪必须**采样**？两数量级的论证是什么？本例采样率多少？
> 20. Zipkin UI 里「141.813ms 5 spans」和「26.488s 22 spans」分别说明什么？红色代表什么？
> 21. 图 11.13 里每次失败调用约 500 ms，这个数字来自哪里？
> 22. 启用分布式追踪需要改代码吗？两个 Maven 依赖各管什么？Zipkin 地址怎么配、用什么名字寻址？

---

## 第 12 章 Cloud-native data: Breaking the data monolith（p320）

> [!abstract] 本章主线：四特征落到「数据」上，重点是模块化
> 第 1 章把 cloud-native 定义为 **redundant、adaptable、modular、dynamically scalable** 四个特征（用户需求 → 韧性/敏捷 → 四特征）。前 11 章几乎都在「服务 + 交互」层面讨论它们；本章把它们落到心智模型的**第三个实体：数据**上，并把大部分注意力放在 **modularity**。
> 全章是一段**演进之旅**，不直接跳到终极答案：**共享数据库（伪模块化）→ 每个服务加缓存 → 请求/响应翻转成事件驱动 → 引入 event log → event sourcing**。每一步都用「部分故障下请求的成功/失败」当作 **autonomy（自治度）** 的度量。

**This chapter covers（p320）**
- 为什么每个微服务都需要一个缓存
- 用事件填充本地数据存储 / 缓存
- 在事件驱动系统中使用消息传递（messaging）
- **消息（message）与事件（event）的区别**
- event log 与 event sourcing

> [!info] 建议复习原书图表：第 320 页 - 图 12-1
> 用户需求（Always up / Release frequently / Anywhere any device / IoT / Resilience / Agility / 大且波动的请求与数据量）逐级推导出四个 cloud-native 特征。**核心结论：cloud-native 的四特征同样适用于数据层，本章只深挖其中「模块化」这一支。**

> [!note] 数据层同样具备四个特征，但实现方式已换代（p321）
> - **Redundancy**：过去靠 bolt-on，甚至靠运维实践（如 active/passive 拓扑：active 节点承载全部读写，passive 节点在后台同步写入，故障时整体 failover）。现代云原生数据服务（回忆 5.4.1 的 stateful services）把冗余**内建**进多节点设计，用 **Paxos**、leader/follower 等模式驱动一致性与可用性。
> - **Dynamic scalability**：传统数据库多靠 vertical scaling（越来越大的主机和存储设备）；**Apache Cassandra**、MongoDB、Couchbase 把 horizontal scaling **设计进系统内核**——数据量增长时新节点加入集群，既有数据与请求在老节点和新节点间重新分布。
> - **Modularity**：本章主角。
> - **Adaptability**：全书其余部分的主角。

> [!tip] 微服务这个名字其实有误导性（p321）
> 作者刻意全书少用 *microservice* 一词：这个名字让人过度关注**服务的大小**，而它真正有价值的东西是 **autonomy（自治）**。做对了，微服务可由独立团队构建、可独立管理（独立扩缩容）；而且它是众多云原生模式的**施加对象**（**熔断**、**服务发现**）和云原生交互的**端点**。

> [!warning] 「把 compute 拆开了，数据库没拆」= 只是模块化的幻觉（p322）
> 最常见的败笔：计算层拆成了一堆独立服务，后端却仍是一个**集中式单体数据库**。共享数据库会在「本应独立的」服务之间制造 **transitive dependencies（传递依赖）**：
> - 一个服务想改 schema，必须和**所有**共享该 schema 的服务协调；
> - 多个服务争抢并发访问，制造额外瓶颈。
> 结论：**这样的微服务并不自治。**

> [!info] 建议复习原书图表：第 322 页 - 图 12-2
> 三个独立微服务全部连到同一个共享数据库。**核心结论：共享库让服务之间产生传递依赖与并发争用，所谓「独立」只是幻觉——必须打破 **数据单体**。**

> [!question] 打破数据单体立刻引出的恐惧
> 「每个微服务拥有自己的数据库」听起来危险：跨越几十上百个存储，如何维护数据完整性？不同团队如何协调？
> 作者的回应：就像拆开计算单体带来新挑战（全书前面的模式逐一应对）一样，拆开数据单体也会带来新挑战——而这些挑战同样由**模式**来回答，即 **cloud-native data patterns**。

> [!note] 本章的路线图（p322）
> 1. **Caching**——历史悠久、云原生里依然有效（第 9 章做 fallback 时已用过缓存），这里换一个角度看它；
> 2. 简要回顾第 4 章：把请求/响应翻转为**事件在拓扑中流动**；
> 3. 给事件驱动设计加上 **event log**；
> 4. 最后引出 **event sourcing**。
> 贯穿全程的分析工具：**不同故障条件下请求的成功与失败**，用它度量自治度。

### 12.1 Every microservice needs a cache（p323）

> [!abstract] 缓存的价值不止于性能——它带来自治，进而带来韧性
> 基线设计（图 12.3）：Connections' Posts 聚合服务用**请求/响应**协议调用 Connections（管用户与关注关系）和 Posts（管博文）。

> [!info] 建议复习原书图表：第 323 页 - 图 12-3
> 请求/响应基线拓扑：web app → Connections' Posts →（Connections、Posts），1/2/3 与 4/5/6 两组请求-响应。**核心结论：这是全章后续所有对比的 baseline。**

> [!info] 建议复习原书图表：第 324 页 - 图 12-4
> 四条横杠表示组件的时间线，实线=可用并产出结果，断口=不可用或功能不正常。**核心结论：只要 Connections 或 Posts 任一不可用，聚合服务就无法生成结果——请求/响应下依赖是硬依赖。**（图中刻意不给 rich web app 和 Connections' Posts 画停机：不是它们从不停，而是只聚焦微服务之间的依赖。）

> [!tip] 给 Connections' Posts 加一个本地缓存（p325）
> 两种填充协议：
> - **look-aside caching**：缓存客户端（此处即 Connections' Posts）自己实现缓存协议 —— 需要数据时先查缓存，未命中则请求下游服务，把结果**写入缓存**后再返回；
> - **read-through caching**：Connections' Posts 只访问缓存，由**缓存**负责在必要时向下游取值的逻辑。
> 无论哪种协议：**一次成功的下游请求之后，值被存到本地**。

> [!info] 建议复习原书图表：第 324 页 - 图 12-5
> 缓存挂在 Connections' Posts 上，另两个服务各有一个 **Source of truth** 数据库。**核心结论：本地存储不是权威副本（not an authoritative copy），数据的 source of truth 仍在下游服务各自的库中。**

> [!info] 建议复习原书图表：第 325 页 - 图 12-6
> 在 Connections' Posts 旁多画一条 cache 时间线（partially loaded → fully loaded）。**核心结论：一旦缓存被填充，它就把消费者（web app）与下游故障隔离开；而且只要每个下游服务**各自**至少被成功访问过一次（不必同时），请求就能成功——韧性水平直接正比于组件的自治程度。**

> [!warning] 缓存还不够：这里有个巨大的过度简化（p325）
> 图 12.6 里已经露出破绽——「第二次请求能否成功，取决于第一次请求碰巧是否加载了它所需的数据」。两个无法回答的问题：
> 1. Food52 在缓存里**没有任何**帖子，究竟是那个站点真的没有新帖，还是**还没发生过一次成功的 Posts 请求**？
> 2. 缓存里**有**条目，你又怎么知道它是不是**最新**的？
> 这正是缓存的 **freshness（新鲜度）** 难题。

> [!note] 缓存的传统用法 vs 微服务场景（p326）
> | 维度 | 传统缓存 | 微服务本地缓存 |
> |---|---|---|
> | 动机 | 追求**性能增益** | 追求**自治与韧性** |
> | 数据性质 | 偏静态（网站图片、zip-code→city 映射） | 频繁变化的领域数据 |
> | 失效策略 | 定时过期通常就够 | 定时过期**不够** |
> | 未命中的含义 | 一致地表示「还没加载」，常有预热/preload 流程 | 语义含混（见上） |
> | 理想行为 | — | 下游一有变化，**尽快**反映到本地存储 |

> [!tip] 「Aha! You see where I'm going with this?」（p326）
> 作者的转场：既然我们希望「下游一变，本地立刻跟着变」——那就别等请求来触发，让**变化主动推**过来。这就是 12.2。

### 12.2 Moving from request/response to event driven（p326）

> [!abstract] 把交互方向反过来：下游变化时主动广播事件，聚合服务的本地存储随之更新
> 这正是第 4 章做过的事：把请求/响应**翻个头（turn request/response on its head）**，改为事件驱动交互协议。

> [!info] 建议复习原书图表：第 326 页 - 图 12-7
> 与前面几图相似，唯一区别：**交互由反方向发起**——Connections 和 Posts 把 change events 推给 Connections' Posts，后者有自己的本地存储，且**只要下游有变化就更新**。**核心结论：请求进来时 Connections' Posts 已经知道答案了（"When the request comes in, the Connections' Post service already has the answer!"）。**

> [!tip] 两个「gone」（p326）
> - 不用再担心 **cache expiry**（缓存过期）；
> - 不用再纠结「缺数据是不是意味着数据不存在」。
> 只要**事件投递机制本身是可靠的**（马上就会看到如何保证），Connections' Posts 就能在自己的 **限界上下文**（bounded context）里运作，不必关心系统其它地方发生了什么——**"This is indeed a thing of beauty!"**

> [!info] 建议复习原书图表：第 327 页 - 图 12-8
> 事件从 Posts / Connections 流向 Connections' Posts；请求进来时下游是死是活都无所谓。**核心结论：聚合服务完全自治。但反过来的问题出现了——如果事件到达时 Connections' Posts 不可用，按第 4 章的实现，这个 event 就丢了。**

> [!warning] 丢事件的代价远超「缓存不新鲜」（p327）
> 对 Connections' Posts 来说，**一切看起来都很正常**：它按本地存储返回了结果，完全「照章办事」，却**毫不知情数据已经不准**。更糟的是：
> - 一个事件通常**不只**有一个关心方（例如某用户改了用户名，很多实体都关心）；
> - 于是**不一致会在系统中大范围传播**，可能**多个**本地存储同时被污染，而且**可能无限期地脏下去**。
> 结论：事件驱动本承诺消灭缓存新鲜度问题，**但它失败了**——因为我们还没有一个**可靠的投递机制**。

> [!info] 建议复习原书图表：第 327 页 - 图 12-9
> 一个丢失的用户名变更事件，在多处 local storage 留下不一致。**核心结论：在事件驱动架构里，一次丢事件可能造成"广泛传播且可能永久存在"的数据损坏——所以 12.3 必须上 event log。**

### 12.3 The event log（p328）

> [!abstract] 问题 → 方案
> **问题**：必须消除「事件被发出的那一刻，关心它的服务必须在线」这个前提。
> **方案**：引入**异步消息系统（messaging fabric / event log）**。Connections 不再把事件直接发给 Connections' Posts，而是交给一个**专门负责投递**的系统。
> **代价与收益**：软件因此依赖这个消息系统可用——但这样做的好处是：① 消息语义集中在**专门为此设计的系统**里，模式得以一致实现；② 韧性投入可以**聚焦在消息这一层**，而不是撒在庞大的服务关系网上；③ 只要消息系统本身按云原生方式设计（冗余 + 动态伸缩），它就**值得信赖**。

> [!info] 建议复习原书图表：第 328 页 - 图 12-10
> 三个服务之间多出一个 **event log**，箭头由「服务→服务」改为「服务→log→服务」。**核心结论：加入 event log 后三个服务被完全解耦；事件被 produce 进 log、从 log 被 consume，log 负责把事件保留到不再需要为止。**

> [!info] 建议复习原书图表：第 329 页 - 图 12-11
> 时间线上多了 event log 一栏：Connections 发出的第一个事件**同时**被 Posts 和 Connections' Posts 取走；Posts 发出的第二个事件只流向 Connections' Posts；第三个事件在两个消费者离线期间**留在 log 里**，等它们先后回来时各自更新本地存储。**核心结论：即使系统各处都在故障，聚合服务的可用性依然很强——这就是解耦带来的自治。**

> [!note] 原文脚注（p328，作者自己埋的伏笔）
> 原文写的是事件会保留 **"(at least)¹ until all interested parties have consumed it"**，脚注 1 说：**"Stay tuned—I'll address this phrase, 'at least,' when I talk about event sourcing."** —— 也就是说，到 event sourcing 时，事件的保留期会**远超**「所有已知消费者都消费完」。

> [!question] 一致性上的残留顾虑（p330）
> 即便有了 event log，**从事件产生到被消费之间的这段时间里，消费者的本地存储仍然是过期的**。作者在此明确登记这个问题，留到 event sourcing 一节处理。

#### 12.3.1 Let's see this in action: Implementing event-driven microservices（p330）

> [!note] 本节构建的起点
> 基于第 4 章的实现（把请求/响应换成事件驱动），但那一版里服务仍是**紧耦合**的——客户端直接把事件发给消费者（即图 12.7 的画法）。本节只做一件事：**加上 event log**，让服务彼此更松耦合。
> 比图 12.10 略复杂一点：不只 Connections' Posts 关心事件，**Posts 也关心**（它需要一个 username↔user ID 的映射表）。

> [!tip] 连接消息基础设施通常靠客户端库（p330）
> 从代码里 produce / consume 消息一般用某种 **client library**，而这个库往往**已经实现了你学过的韧性模式**：
> - 事件日志第一次连不上 → 库会**重试**；
> - 持续连不上 → 库代码会发起**服务发现协议**去寻找替代 endpoint。
> 开发者**无需关心协议细节**，只需要在 client API 里声明**需要的服务等级**：
> - 需要**保证投递**（消息送不到就报错）→ 通过 API 指定；
> - 能容忍**一定事件丢失** → 也可以指定。

**为什么 Posts 需要一份用户数据副本（p330–331）**

| 事实 | 说明 |
|---|---|
| 建帖请求体按 **username** 引用用户 | `{"username":"madmax","title":"I love pho","body":"Yesterday I made my mom a beef pho that was very close to what I ate in Vietnam earlier this year ..."}` |
| 数据库里存的是 **user_id** | 不存 username，因为 Max 以后改名，就难找他过去的帖子了 |
| user ID 是**实现细节**，不能泄漏到 API 外 | 所以 API 只讲 username，库里只讲 ID |
| 因此需要 **ID ↔ username 映射** | 而用户归 Connections 管；为了与 Connections **解耦**，Posts 必须在**自己的库**里维护这份映射的最新副本 |

```sql
mysql> select * from cookbookposts.post;
+----+----------------------+---------------------+-------------+---------+
| id | body                 | date                | title       | user_id |
+----+----------------------+---------------------+-------------+---------+
|  1 | Yesterday I made...  | 2018-10-30 11:56:05 | I love pho  |       2 |
...

mysql> select * from cookbookposts.user;
+----+-----------+
| id | username  |
+----+-----------+
|  1 | cdavisafc |
|  2 | madmax    |
|  3 | gmaxdavis |
+----+-----------+
```

> [!info] 建议复习原书图表：第 332 页 - 图 12-12
> 完整事件与数据拓扑：Connections 与 Posts 各自有 **Source of truth** 库并**生产事件**（虚线箭头）；Posts 与 Connections' Posts 各自有 **Local storage** 库并**消费事件**（实线箭头）更新之。**核心结论：同一服务可以同时身兼「拥有数据」与「持有他人数据副本」两种角色。**

**表 12.1（p332–333）Service roles in our event-driven software architecture**

| Role | Connections service | Posts service | Connections' Posts service |
|---|---|---|---|
| **Source of truth**（自有数据的专用库） | 拥有 users 以及用户之间的 connections | 拥有 posts | — |
| **Write and event producer**（HTTP 写端点：更新 source-of-truth 库 + 向 Kafka 投递事件） | 用户 created/updated/deleted 时生成 user event；connection 创建/删除时生成 connection event | 帖子创建时生成 post event | — |
| **Event handler**（订阅事件并更新本地库） | — | 用户 created/updated/deleted 时更新本地库 | 用户/connection/post 变化时更新本地库 |
| **Local storage**（存放**不属于本服务**数据的专用库） | — | 存 username → user ID 映射 | 存 user、connection 数据以及 post 摘要 |
| **Read**（HTTP 端点，服务本领域的实体） | Users、Connections | Posts | 某个用户所关注之人发的 Posts |

> [!note] 项目结构与 Git tag（p333）
> ```bash
> git checkout eventlog/0.0.1
> cd cloudnative-eventlog
> ```

> [!info] 建议复习原书图表：第 334 页 - 图 12.13
> 三个微服务的目录结构。**核心结论：包命名后缀即角色——`read`（读 API，三个服务都有）、`sourceoftruth`（JPA 类，Posts/Connections 有）、`write`（写 API + 事件生产者，Posts/Connections 有）、`eventhandlers`（事件消费者，Posts/Connections' Posts 有）、`localstorage`（本地库 JPA 类，Posts/Connections' Posts 有）。**

> [!info] 建议复习原书图表：第 334 页 - 图 12.14
> 以 Posts 为例的三接口模型。**核心结论：write controller 做两件事（① 持久化 source-of-truth；② 向 event log 投递事件）；event handler 只做一件事（消费事件 → 写本地库）；read controller 只做一件事（跨两个库查询，生成帖子列表）。**

**Listing 12.1（p335）ConnectionsWriteController.java — 写控制器先落库，再发事件**

```java
@RequestMapping(method = RequestMethod.POST, value="/users")
public void newUser(@RequestBody User newUser, 
                    HttpServletResponse response) {
    logger.info("Have a new user with username " + newUser.getUsername());
    // persist this user in our DB
    userRepository.save(newUser);  
    // send event to Kafka
    UserEvent userEvent =
    new UserEvent("created",
                  newUser.getId(),
                  newUser.getName(),
                  newUser.getUsername());   
    kafkaTemplate.send("user", userEvent);
}
```

**Listing 12.2（p336）对比：第 4 章（无 event log）时的写法 — 生产者必须知道每一个消费者**

```java
@RequestMapping(method = RequestMethod.POST, value="/users")
public void newUser(@RequestBody User newUser, 
                    HttpServletResponse response) {
    logger.info("Have a new user with username " + newUser.getUsername());
    // persist this user in our DB
    userRepository.save(newUser);                      
    // let interested parties know about this new user
    // posts needs to be notified of new users
    try {
        
        RestTemplate restTemplate = new RestTemplate();    
        restTemplate.postForEntity(postsControllerUrl+"/users", 
                                   newUser, String.class);
    } catch (Exception e) {
        // for now, do nothing – when we add the event log this known bad
        // will go away
        logger.info("problem sending change event to Posts");
    }
    // connections posts needs to be notified of new users
    try {
        
        RestTemplate restTemplate = new RestTemplate();    
        restTemplate.postForEntity(connectionsPostsControllerUrl+"/users", 
                                   newUser, String.class);
    } catch (Exception e) {
        // for now, do nothing – when we add the event log this known bad
        // will go away
        logger.info("problem sending change event to ConnsPosts");
    }
}
```

> [!tip] 对比结论（p336）
> | 维度 | 无 event log（第 4 章，Listing 12.2） | 有 event log（Listing 12.1） |
> |---|---|---|
> | 生产者是否知道消费者 | **必须知道**，逐个 `RestTemplate.postForEntity` 硬编码 | **完全不需要知道** |
> | 失败处理 | `try/catch` 里「先什么都不做」（注释自称 known bad） | 交给消息系统 |
> | 代码复杂度 | 每个消费者一段 try/catch | 一行 `kafkaTemplate.send` |
> | 可维护性 | 每加一个消费者就要改生产者 | 加消费者零改动 |

**Listing 12.3（p337）EventHandler.java — Connections' Posts 的消费者**

```java
@KafkaListener(topics="user", 
               groupId = "connectionspostsconsumer", 
               containerFactory = "kafkaListenerContainerFactory")
public void userEvent(UserEvent userEvent) {
    logger.info("Posts UserEvent Handler processing - event: " +
                userEvent.getEventType());
    if (userEvent.getEventType().equals("created")) {
        // make event handler idempotent. 
        // If user already exists, do nothing
        User existingUser 
            = userRepository.findByUsername(userEvent.getUsername());
        if (existingUser == null) {
            // store record in local storage
            User user = new User(userEvent.getId(), userEvent.getName(), 
                                 userEvent.getUsername());
            userRepository.save(user);
            logger.info("New user cached in local storage " + 
                        user.getUsername());
            userRepository.save(new User(userEvent.getId(),        
                                         userEvent.getName(), 
                                         userEvent.getUsername()));
        } else
            logger.info("Already existing user not cached again id " + 
                        userEvent.getId());
    } else if (userEvent.getEventType().equals("updated")) {
       // ... handle updated event
    }
}
@KafkaListener(topics="connection", 
               groupId = "connectionspostsconsumer", 
               containerFactory = "kafkaListenerContainerFactory")
public void connectionEvent(ConnectionEvent connectionEvent) {
    // ... handle changes to connections – who follows who.
    // it is created and deleted events
}
@KafkaListener(topics="post", 
               groupId = "connectionspostsconsumer", 
               containerFactory = "kafkaListenerContainerFactory")
public void postEvent(PostEvent postEvent) {
    // ... handle changes to posts – that is, new posts.
}
```

> [!note] Listing 12.3 的四点关键信息（p338）
> 1. **细节被抽象掉了**：POM 里引入 Spring Kafka 依赖即带入 Kafka client，开发者用简单 API 指定 topic 等即可收发事件。
> 2. **消费者必须提供 `groupId`**：生产者只给 topic 名，消费者还要给 `groupId` 来控制**消息如何被消费**。
> 3. **双方都要知道 event schema**：`UserEvent` / `ConnectionEvent` / `PostEvent` —— 事件必须有格式，producer 与 consumer 都得知道细节。
> 4. **消费者要做幂等**：代码注释明写 `// make event handler idempotent`。理由——分布式系统里保证 **exactly once** 投递**复杂且性能昂贵**，让服务幂等可以卸掉一部分负担。

> [!warning] 原文笔误（p337，Listing 12.3）
> 在 `if (existingUser == null)` 分支内，`userRepository.save(user)` 之后**又重复保存了一个新建的等价 `User`**（`userRepository.save(new User(userEvent.getId(), userEvent.getName(), userEvent.getUsername()));`），语义上是冗余的一次写。笔记照原文保留，不替它圆。

**跑起来（p338–342）**

```bash
# 清理上一章的部署（本章鼓励全部删掉：SCCS 不用了，且数据库拓扑变化大，希望用全新的 MySQL）
./deleteDeploymentComplete.sh all

# 先起 MySQL 与 event log（有顺序依赖：先有 MySQL server，才能在里面建库）
./deployServices.sh

# 进入 mysql CLI（密码是 password）
mysql -h $(minikube service mysql-svc --format "{{.IP}}") \
 -P $(minikube service mysql-svc --format "{{.Port}}") -u root -p

create database cookbookconnectionsposts;
create database cookbookposts;
create database cookbookconnections;

./deployApps.sh
```

> [!tip] 一个值得记住的反思（p339）
> 作者此前**从未**要求你 load data，这次要求了：因为你已经把数据库拆开了，既有 source-of-truth 库又有 local storage 库，而你应当**用刚建好的事件机制本身**去把所有库填满，并**观察这个过程**。
> 另一个自省：此前一直只建**一个**数据库 —— 那恰恰就是图 12.2 的「共享单体库」设计！

```bash
# 三个终端各开一个，跟踪日志
kubectl logs -f po/<name of your pod instance>
```

启动后日志显示分区已分配：

```text
# Posts 服务
o.s.k.l.KafkaMessageListenerContainer  : partitions assigned:[user-0]
# Connections' Posts 服务
o.s.k.l.KafkaMessageListenerContainer  : partitions assigned:[post-0]
o.s.k.l.KafkaMessageListenerContainer  : partitions assigned:[connection-0]
o.s.k.l.KafkaMessageListenerContainer  : partitions assigned:[user-0]
```

```bash
./loadData.sh
```

```text
# Connections 服务：3 个用户 + 若干连接
...ConnectionsWriteController     : Have a new user with username madmax
...ConnectionsWriteController     : Have a new user with username gmaxdavis
...ConnectionsWriteController     : Have a new connection: madmax is
   following cdavisafc
...ConnectionsWriteController     : Have a new connection: cdavisafc is
   following madmax
...ConnectionsWriteController     : Have a new connection: cdavisafc is
   following gmaxdavis
# Posts 服务：先消费 3 个 user-created 事件，写入本地 user 表
...EventHandler   : Posts UserEvent Handler processing - event: created
...EventHandler   : New user cached in local storage cdavisafc
...EventHandler   : Posts UserEvent Handler processing - event: created
...EventHandler   : New user cached in local storage madmax
...EventHandler   : Posts UserEvent Handler processing - event: created
...EventHandler   : New user cached in local storage gmaxdavis
# 随后建帖：username → user ID 的查表发生在本地 user 库
...PostsWriteController   : Have a new post with title Cornelia Title
...PostsWriteController   : find by username output
...PostsWriteController   : user username = cdavisafc id = 1
...PostsWriteController   : Have a new post with title Cornelia Title2
...PostsWriteController   : find by username output
...PostsWriteController   : user username = cdavisafc id = 1
...PostsWriteController   : Have a new post with title Glen Title
...PostsWriteController   : find by username output
...PostsWriteController   : user username = gmaxdavis id = 3
# Connections' Posts 服务
...EventHandler.  : Creating a new connection in the cache:2 is following 1
...EventHandler.  : Creating a new connection in the cache:1 is following 2
...EventHandler.  : Creating a new connection in the cache:1 is following 3
...EventHandler.  : Creating a new post in the cache with title Max Title
...EventHandler.  : Creating a new post in the cache with title Cornelia
   Title
...EventHandler.  : Creating a new post in the cache with title Cornelia
   Title2
...EventHandler.  : Creating a new post in the cache with title Glen Title
```

```bash
curl $(minikube service \
         --url connectionsposts-svc)/connectionsposts/cdavisafc | jq
```

```json
[
  {
    "date": "2019-01-22T01:06:19.895+0000",
    "title": "Chicken Pho",
    "usersName": "Max"
  },
  {
    "date": "2019-01-22T01:06:19.985+0000",
    "title": "French Press Lattes",
    "usersName": "Glen"
  }
]
```

改用户名，验证事件传播：

```bash
curl -X PUT -H "Content-Type:application/json" \
      --data '{"name":"Cornelia","username":"cdavisafcupdated"}' \
      $(minikube service --url connections-svc)/users/cdavisafc
```

```text
# Posts 与 Connections' Posts 的日志都出现了：
...: Updating user cached in local storage with username cdavisafcupdated
```

```bash
curl $(minikube service --url \
   connectionsposts-svc)/connectionsPosts/cdavisafc
curl $(minikube service --url \
   connectionsposts-svc)/connectionsPosts/cdavisafcupdated
curl $(minikube service --url posts-svc)/posts 
curl $(minikube service --url connections-svc)/users
curl $(minikube service --url connections-svc)/connections
curl $(minikube service --url posts-svc)/posts
```

> [!info] 建议复习原书图表：第 342 页 - 图 12.15
> 事件拓扑的细化视图：users / connections / posts 三个 topic 及其生产者、消费者。**核心结论：Connections 生产 user 与 connection 事件；Posts 生产 post 事件并消费 user 事件；Connections' Posts 消费全部三类事件。**

> [!warning] 原文承认的一处 hack（p343）
> `loadData.sh` 里有一个 `sleep` 命令，作者直言 "Yes, it's a bit hacky"：用来避免竞态——建帖的 curl 可能在 Posts 服务还没处理完 user-created 事件之前就到达，导致找不到 username。
> 更不 hacky 的做法（作者列出但说超出本章范围）：代码内简单重试、把事件送进一个 "retry" topic 稍后再处理、甚至直接让建帖失败。

#### 12.3.2 What’s new with topics and queues?（p343）

> [!abstract] 老 JMS 概念 vs 现代 event log 语义
> 熟悉 JMS 的人记得 **queue** 与 **topic**：都有 publisher / subscriber，都往**具名通道**里生产与消费，但消息被处理的方式不同。

| 抽象 | 订阅者 | 一条消息被谁处理 | 无订阅者时 | 消费后 |
|---|---|---|---|---|
| **Queue** | 可多个 | **只有一个**订阅者会处理 | **保留**消息，直到有订阅者消费 | 消息**消失** |
| **Topic** | 可多个 | 生产时所有在线订阅者**各得一份**；可被 0 个消费者处理 | 消息**不被保留**，石沉大海 | — |

> [!info] 建议复习原书图表：第 343 页 - 图 12-16
> 上半：queue（无消费者则保留；多消费者则每条只给一个）。下半：topic（无消费者则丢弃；多订阅者则广播给所有）。**核心结论：queue 偏向「工作分发」，topic 偏向「消息路由」——二者都不足以支撑云原生的多实例微服务消费。**

> [!note] 新旧对比（p343–344）
> - **broker**：看起来和以前一样，是 producer/consumer 连到 event log 的管道；但 **Apache Kafka** 这类现代事件日志系统的实现**更云原生**——broker 可以随基础设施变化、随集群扩缩容而生灭。
> - **producer**：角色基本不变，连 broker、投递事件。
> - **topic 与消费方式**：**这才是变化所在**。

> [!tip] 本节最关键的一条 NOTE（p344）
> 原文：*"What we need is a semantic that allows for different microservices to be able to consume the same event, but have only one instance of each process the event."*
> 即：**不同的微服务都要能消费同一个事件，但每个微服务只能有一个实例处理它。**
> Kafka 用两个抽象实现：**topic**（决定「哪些微服务关心」）+ **group ID**（决定「同一微服务的哪个实例处理」）。

```java
// Posts 服务的事件处理器
@KafkaListener(topics="user", groupId="postsconsumer")
public void listenForUser(UserEvent userEvent) {
    ...
}
```
```java
// Connections' Posts 服务的事件处理器
@KafkaListener(topics="user", groupId = "connectionspostsconsumer",
               containerFactory = "kafkaListenerContainerFactory")
public void userEvent(UserEvent userEvent) {
    ...
}
```

> [!tip] groupId 的混合语义（一句话记住）
> **event topic = 跨 group 时像 topic（广播给每个 group），同 group 内像 queue（只给其中一个实例）。**

> [!info] 建议复习原书图表：第 345 页 - 图 12-17
> Group ID = A 的 Service A 三个实例、Group ID = B 的 Service B 两个实例。**核心结论：每个事件会投递给所有**不同的 group ID**（每个 group 一份）；在共享同一 group ID 的一组 listener 内部，只投递给**其中一个** listener。**

> [!note] 名字里的 "log" 是关键（p346）
> 应用日志被送进 Splunk、数据库的 write log —— 一提到 log，我们通常认为**条目会被保留，可能是无限期保留**。
> **Preservation of the event log 是基于事件日志的架构的一条基本原则**：事件会为「任何可能关心它的消费者」保留，即便该消费者在生产时并未连接。

> [!question] 作者把这个概念推到极端（p346）
> 事件会为**任何**在未来某个时点可能关心它的消费者保留 —— **包括我们还没想到、还不存在的新消费者**。
> 例子：两年后你想训练一个 ML 模型，基于过去两年 user/connection/post 的历史给美食博客站点做推荐 —— 你可以新写这个软件，让它**消费全部历史事件**。
> 作者的评价：需要大量存储，但**存储成本已降到可管理**，机会远大于成本；**几乎任何组织都应考虑生成并持久化这类事件日志**。

> [!tip] cursor（游标）：每个消费者自己持有（p346）
> **cursor = 消费者在 event log 中已消费到的位置**。因此每个消费者都能**按自己的节奏**处理事件——包括那些「尚未被想象出来的」消费者。
> 对照 JMS topic 的语义：**所有消费者必须在消息产生的那一刻在线 → 紧耦合！**

> [!tip] 由 cursor 衍生出的恢复模式（p346）
> 假设 Connections' Posts 的**数据库丢了**（连同备份）：因为所有表都由事件日志数据生成，恢复只需三步 —— ① 起一个全新的空库；② 把 cursor 拨回 event log 开头；③ 重放全部事件。
> **不需要一套与正常主流程不同的「故障恢复代码」**；结果可预测地一致。
> 但作者马上追问：**"Or will they?"** —— 答案是「取决于」，引出下一节的事件载荷规则。

#### 12.3.3 The event payload（p347）

> [!abstract] 要能从事件日志**完整重建状态**，事件载荷必须自带全部所需数据

> [!warning] 反例：为了省空间只放 URL（p347）
> Posts 发布事件时，为了节省 event log 空间**只放博文的 URL 而不放正文**；消费者需要正文时（比如做情感分析）顺着链接去取。
> 初期能工作，但如果**博文被删除**了呢？日后重放事件日志**无法得到与当初相同的结果**。

> [!note] EVENT PAYLOAD, RULE #1（p347）
> **An event that's published to an event log should be described in its entirety.**
> 作者的边界说明：「你别想让我把高清图片塞进 event log！」—— 确实不该。异步**图片处理**不是这里说的事件驱动工作流用例：你希望「图片出现在文件系统某处」触发处理，那就往 topic（更可能是 **queue**）里丢一个**通知**，而这个通知里放的是「图片在哪儿的 URL」——那是一条 **message**，不是 **event**。
> **判据：如果载荷不是「可以据此推导出状态」的事件的完整表示，它就是 message 而不是 event。**
> 当然，系统里**完全可以**一部分用 message-passing、另一部分用 event-logging —— 关键是选对模式。

> [!note] EVENT PAYLOAD, RULE #2（p348）
> **There's no canonical event model for the event log. Producers have control over the data format of the events they deliver, and consumers will adapt to that.**
> 背景：2000 年代初流行 **ESB（enterprise service bus）** —— 定义一个 **canonical data model**「装进」ESB，生产者在 on-ramp 转成规范模型，消费者在 off-ramp 从规范模型转成自己的模型，还配了一整套框架来管理模型与转换。**"It was all very hard, and very nonagile."**
> 作者的评价：**ESB 只是「集中式规范企业数据库」的一次轻微进化**（回看图 12.2）。把集中化挪进消息层，**并没有让系统耦合度降低**。
> 正解：**让生产者以自己领域的原生形式投递事件**；消费者本来就要适配（以前适配规范模型），那就改为适配生产者的模型。

> [!warning] 作者自曝：示例项目里有一个「反例」模块（p348）
> `cloudnative-eventlog` 下还有一个 `cloudnative-eventschemas` 模块，**看起来就像一个集中式数据模型**。作者承认：**"Guilty."** —— 只是为了**让示例项目尽量简单**才这么造的。
> 现实中，Connections、Posts、Connections' Posts 会有**各自的代码仓库**，每个服务自己定义：① 它生产的事件的 schema；② 它关心的、别人生产的事件中的数据的 schema。

> [!note] EVENT PAYLOAD, RULE #3（p348）
> **All events published to an event log must have an associated schema that may be accessed by all interested parties, and schemas must be versioned.**
> 生产事件的**拥有者**必须**充分描述并版本化**这些 schema，并以**正式化的方式**提供给所有关心方。这也是 **Confluent**（基于 Apache Kafka 提供商业产品的公司）做 **schema registry** 的原因；registry 还可用于事件的序列化/反序列化 —— **事件日志里的载荷不一定要是 JSON**。
> 一句话：**不把 schema 集中成一个规范模型 ≠ 无法无天的西部世界；秩序仍然要有。**

> [!tip] 事件载荷三规则的底层取向（p348）
> 与云原生系统的其它部分一致：**autonomy 优先于 centralization，evolution 优先于 prediction，adaptation 优先于 strictness。**

#### 12.3.4 Idempotency（p348）

> [!abstract] 问题 → 方案
> **问题**：生产者发事件到 event log 但**没收到 ack**，于是重试；第二次收到 ack，生产者收工。但**第一次写入可能其实已经成功，只是 ack 丢了** —— 于是日志里可能有**两条**事件。
> **方案权衡**：可以靠消息系统支持 **exactly once** 投递来避免重复，但**性能代价昂贵**；因此**一般首选 at-least-once**，把**去重的责任移给消费者**。

> [!tip] 幂等的定义与常见情形（p349）
> **幂等操作 = 可以被应用一次或多次，结果相同。**
> - 在本地库**创建**记录：先检查是否已存在，已存在则什么都不做 → 幂等（Listing 12.3 的 `findByUsername` 检查）；
> - **删除**操作通常天然幂等（删一次和删多次，终态都是「已删除」）；
> - **更新**实体通常也是幂等的。
> **代价**：写了一个**非幂等**的消费者，就**限制**了它的使用方式 —— 它会**迫使**事件投递协议采用 exactly once（或 at-most-once）语义；而幂等消费者**适用于更广的用例**。

> [!note] EVENT CONSUMER, RULE #1（p349）
> **If at all possible, make the operations of your event consumers idempotent.**

### 12.4 Event sourcing（p349）

#### 12.4.1 The journey so far（p349）

> [!abstract] 演进链条回顾
> 本章主题是 cloud-native data，核心是**打破数据单体** —— 因为不这么做，把计算单体组件化只带来**自治的幻觉**。
> 微服务有 **限界上下文**（bounded context），这天然就是**划分数据存储边界**的地方，所以第一步是**每个微服务都有自己的数据库**。接下来的问题变成：**这些本地库如何被填充？**
> 1. **Caching** → 自治与韧性立即提升；但缓存**只对不常变化的内容**有效，对微服务里频繁变化的数据则带来一堆保持新鲜的复杂性。
> 2. **事件驱动** → 变化被**主动**推送到服务网络中；但直接点对点发事件会**过度耦合**，于是改用熟悉的 **pub/sub** 模式。
> 3. **不叫 messaging 而叫 event log** —— 因为（除了其它重要区别）**事件条目应被视为无限期持久化**，且**所有消费者都能以自己的方式、按自己的节奏走完日志**。

> [!info] 建议复习原书图表：第 350 页 - 图 12.18
> 三段式推导：**拆开计算单体 → 每个微服务有自己的本地库 → 跨限界上下文的公共实体用事件保持同步**。**核心结论：数据为限界上下文服务，自治靠「自有库 + 事件同步」两条腿走路。**

> [!question] 作者希望你此时感到「隐约的不安」（p351）
> 比幂等那一节更复杂的 hairy edge cases 还有很多；载荷处理那点概览恐怕留给你的问题比答案多。而**更大的乌云**是：**到底谁「拥有」哪些数据？**

#### 12.4.2 The source of truth（p351）

> [!note] 简单场景 vs 现实场景（p351）
> 示例里很好回答：Connections 拥有 users 与 connections，Posts 拥有 posts。
> 现实里难得多：银行**网点**里跑的软件「拥有」客户记录吗？还是**手机银行**应用？还是**贵宾客户** web 应用？
> 真正的问题是：**系统里每一条数据的 source of truth 是什么？** 当客户邮箱在不同应用与数据存储中**不一致**时，哪个是对的？

> [!tip] 答案：都不是那些应用 —— source of truth 是 event store/log
> **the source of truth for all data is the event store/log.** 这就是 **event sourcing** 一词背后的含义。
> **基本模式：所有 record data 的写入只发生在 event store；其它一切存储只是从事件日志中的事件派生出来的 projection（投影）或 snapshot。**

> [!warning] 回看图 12.14 时作者故意略过的那个「 hairy edge case」（p351）
> write controller 当时做两件事：① 把新帖持久化到 Posts 库；② 向 event log 投递事件。
> 如果**记录写库成功，但事件没成功投递**（或不知道有没有成功投递）怎么办？
> 本质困难：**无法在这种异构、分布式的组件集合上做两阶段提交** —— 你没法把「数据库写入」和「事件投递」包进同一个事务。
> **解法不是协调两个操作，而是只做一件事。**

> [!info] 建议复习原书图表：第 351 页 - 图 12.19
> 三接口模型被重写：Write controller **只**向 event log 发布事件；Event handler **只**读事件并把它们投影进本地数据存储；Read controller **只**基于本地存储的状态返回结果。**核心结论：每个部件只做一件事，通过**组合**达成目标；看似绕了一圈（事件进 log 再出 log 进 projection 库）的低效，被系统**健壮性的相应提升**抵消了。**
> 图中 write controller 的方框被画成**不接触** Posts 服务 —— 这是作者的有意表达。

> [!info] 建议复习原书图表：第 352 页 - 图 12.20
> 用事件溯源重画图 12.12。三个服务都**只剩 projection 库**：Connections 与 Posts 各有一个 write controller + event handler，Connections' Posts 只有 event handler。**核心结论：不再有「部分服务有 source-of-truth 库、部分没有」的不对称，所有服务都只有 projection 存储，且保持更新的手段统一 —— "Elegant designs are more robust and dependable designs."**

#### 12.4.3 Let’s see this in action: Implementing event sourcing（p353）

```bash
git checkout eventlog/0.0.2
```

**表 12.2（p354–355）Service roles in our event-sourced software architecture**

| Role | Connections service | Posts service | Connections' Posts service |
|---|---|---|---|
| **Write controller / event producer**（HTTP 写端点**只**向 Kafka 投递事件） | 用户 created/updated/deleted 时生成 user event；connection 创建/删除时生成 connection event | 帖子创建时生成 post event | — |
| **Event handler**（订阅事件并更新 **projection** 库） | 出现 user 或 connection 事件时被调用 | 出现 post 或 user 事件时被调用 | 出现 user、connection 或 post 事件时被调用 |
| **Projection database**（存放本服务限界上下文**全部**数据的专用库） | 存 user 与 connection 数据 | 存 user 数据的子集 | 存 user、connection、post 数据的子集 |
| **Read**（HTTP 端点，服务本领域的实体） | Users、Connections | Posts | 某用户所关注之人发的 Posts |

> [!tip] 重构的四点变化（以最复杂的 Posts 服务为例，p353–354）
> 1. **所有数据库功能从 `localstorage` 与 `sourceoftruth` 两个包合并成一个 `projectionstorage`** —— 现在所有数据都存在 projection store 里。
> 2. 这不意味着只能有一个 projection store：你可以**把事件同时投影进关系库**（支持关系查询）**和投影进图数据库**（支持图查询）。本重构强调的是：**现在只剩 projection 数据管理这一种**。
> 3. **read controller 基本不变**，只是配合上面的数据存储重构做了调整。
> 4. **write controller 不再写本地存储，只向 event log 发送 create/update 事件**；并且 **ID 生成从数据库里挪了出来** —— 因为 ID 要在**事件被生产时**就分配，而不是在 projection 被创建时。

**Listing 12.4（p354–355）PostsWriteController.java — 写控制器只发事件**

```java
@RequestMapping(method = RequestMethod.POST, value="/posts")
public void newPost(@RequestBody PostApi newPost, 
                    HttpServletResponse response) {
    logger.info("Have a new post with title " + newPost.getTitle());
    Long id = idManager.nextId();
    User user = userRepository.findByUsername(newPost.getUsername());
    if (user != null) {
        // send out new post event
        PostEvent postEvent 
          = new PostEvent("created", id, new Date(), user.getId(),
                          newPost.getTitle(), newPost.getBody());
        kafkaTemplate.send("post", postEvent);
    } else
        logger.info("Something went awry with creating a new Post - user with
      ➥ username "
            + newPost.getUsername() + " is not known");
}
```

**Listing 12.5（p355）EventHandler.java — 新增处理 post 事件的方法，落 projection 库**

```java
@KafkaListener(topics="post", 
               groupId = "postsconsumer", 
               containerFactory = "kafkaListenerContainerFactory")
public void listenForPost(PostEvent postEvent) {
   logger.info("PostEvent Handler processing - event: " 
               + postEvent.getEventType());
    if (postEvent.getEventType().equals("created")) {
        Optional<Post> opt = postRepository.findById(postEvent.getId());
        if (!opt.isPresent()){
            logger.info("Creating a new post in the cache with title " 
                        + postEvent.getTitle());
            Post post = new Post(postEvent.getId(), 
                                 postEvent.getDate(), 
                                 postEvent.getUserId(),
                                 postEvent.getTitle(), 
                                 postEvent.getBody());
            postRepository.save(post);
        } else
            logger.info("Did not create already cached post with id " 
                        + existingPost.getId());
    }
}
```

> [!warning] 原文笔误（p355，Listing 12.5）
> `else` 分支的日志里引用了变量 **`existingPost.getId()`**，但代码里并没有声明 `existingPost`，只有 `Optional<Post> opt`（正确写法应是 `opt.get().getId()`）。这是从 Listing 12.3 的 `existingUser` 改写时留下的痕迹。笔记照原文保留。

> [!note] 改造范围与验证（p355）
> - Connections 服务做了类似改动；
> - **Connections' Posts 服务无需改动** —— 它本来就没有 source-of-record 数据，也没有 write controller。
> - 验证：跑 `./deployApps.sh` 更新部署，然后建用户、建连接、建帖、删连接，看日志，并用各服务的 read controller 读状态：
> ```bash
> curl $(minikube service --url connections-svc)/users
> curl $(minikube service --url connections-svc)/connections
> curl $(minikube service --url posts-svc)/posts
> curl $(minikube service --url connections-svc)/connectionsPosts/<username>
> ```

> [!tip] 事件溯源的三条价值（p356）
> 1. **可以丢掉 projection 数据库以及它的所有备份**，仍能通过**重放日志**重新生成状态；
> 2. 让原本受制于深层依赖层级的微服务，即使在网络或其它基础设施故障/抖动中也能**自治运行**；
> 3. 让团队**演进自己的服务**时，不必与其它服务**步调一致地演进（in lockstep evolution）**。
> 作者的总结：**"This pattern is an essential tool to building change-tolerant software."**

### 12.5 We’re just scratching the surface（p356）

> [!question] 本章没覆盖的四个话题
> 1. **事件日志的分区（partitioning）** —— 规模化必需。1000 万用户时，你得把用户组织成子集：按姓氏首字母分组？还是按别的特征？
> 2. **事件顺序（event ordering）** —— 用事件日志推导状态投影的**关键**。事件日志技术实现复杂算法来保证正确顺序，有时**会告诉生产者「因为某些顺序约束未满足，无法记录该事件」**，生产者必须配合处理。
> 3. **事件 schema 的演进** —— 以及 **schema resolution**（Apache Avro 支持）这类让**老事件可以冒充新事件**的技术。
> 4. **对 projection 存储做周期性 snapshot** —— 这样需要重建 projection 时就不必**一路回到时间起点**。

> [!tip] 延伸阅读（作者原话："I could not give this a stronger endorsement!"）
> **Martin Kleppmann**（计算机科学研究者，Apache Kafka 在 LinkedIn 的创始人之一），2017 年，O'Reilly Media：**《Designing Data-Intensive Applications》**。
> 见 Designing Data-Intensive Applications。

### Summary（p356–357）

> [!abstract] 第 12 章五条总结
> 1. 给微服务**自己的数据库**存放它完成工作所需的数据 → 自治度大幅提升 → **系统整体更有韧性**；
> 2. 用**缓存**填充这个本地库，在许多场景下「聊胜于无」，但**充满挑战** —— 缓存**不是**适合**频繁变化数据**的模式；
> 3. 通过**事件主动**把数据变更推送进这些本地库，是**好得多**的方式；
> 4. 熟悉的 **pub/sub** 模式是这套技术的骨干，只不过我们生产与消费的实体是 **events 而非 messages**；
> 5. 让 **event log 成为唯一 source of truth**，所有服务本地库只保存 **projections**，可以在**高度分布、持续变化**的环境中达成一致性。

> [!question] 第 12 章自测
> 1. 第 1 章的四个 cloud-native 特征中，本章重点落在哪一个？为什么它在数据层最重要？
> 2. 传统数据库与 Cassandra/MongoDB/Couchbase 在冗余与伸缩上的根本差别是什么？各举一个模式名。
> 3. 「共享数据库」会在服务之间制造什么？举出两个具体后果。
> 4. look-aside caching 与 read-through caching 的区别？谁负责「未命中时向下游取值」？
> 5. 加了缓存之后，为什么说「韧性水平直接正比于自治程度」？图 12.6 里那个微妙之处是什么？
> 6. 缓存为什么「还不够」？两个无法回答的问题是什么？
> 7. 从请求/响应切到事件驱动后，哪两件事「gone」了？同时又冒出了什么新问题？
> 8. 丢事件为什么比「缓存不新鲜」更可怕？为什么说它可能「无限期」脏下去？
> 9. event log 解决了什么？引入它带来的新依赖是什么？为什么这个依赖可以接受？
> 10. 图 12.11 里第三个事件说明了 event log 的什么性质？
> 11. 为什么 Posts 服务必须自己存一份 ID↔username 映射？为什么库里存 ID 而不是 username？
> 12. 表 12.1 里五个角色分别是什么？哪些服务有 source of truth，哪些只有 local storage？
> 13. Listing 12.2 与 Listing 12.1 的差别说明了什么？「加一个消费者」的成本各是多少？
> 14. `@KafkaListener` 里的 `groupId` 有什么用？生产者需要它吗？
> 15. 一句话概括「event topic 的 groupId 混合语义」。
> 16. 为什么 event log 要**长期保留**事件？作者举的那个「两年后训练 ML 模型」的例子说明什么？
> 17. 什么是 cursor？它如何支撑「丢库后重放恢复」？
> 18. 事件载荷三规则分别是什么？「只放 URL」违反了哪一条、后果是什么？
> 19. 作者为什么把 ESB 的 canonical data model 判为失败？替代方案是什么？
> 20. 示例里的 `cloudnative-eventschemas` 模块为什么是「反例」？现实中应该怎样？
> 21. 为什么一般选 at-least-once 而不是 exactly once？代价转嫁给了谁？幂等消费者规则是什么？
> 22. 为什么说「数据库写入 + 事件投递」做不成一个事务？event sourcing 的解法是什么？
> 23. 图 12.19 里三个 controller 各自的**唯一**职责是什么？为什么 write controller 的框不接触 Posts 服务？
> 24. 表 12.2 与表 12.1 相比，最大的结构性简化是什么？为什么 Connections' Posts 无需改动？
> 25. Listing 12.4 里为什么要把 ID 生成从数据库挪出来？
> 26. 事件溯源的三条价值是什么？为什么作者说它是「构建 change-tolerant software 的关键工具」？
> 27. 12.5 列出的四个未覆盖话题是什么？延伸阅读是哪本书、谁写的、哪一年？

---

## 复习检查清单

> [!tip] 怎么用它
> 这是**全书级**的自测（各章内部还有独立的 `> [!question]` 小节自测）。建议每次复习时**不看书、口头作答**，答不上来的条目回跳到对应章节。

1. 用一句话说清 **cloud-native** 的定义，以及它是如何从「用户需求 → 韧性/敏捷 → 四个特征」推导出来的？（第 1 章）
2. **四个特征**（redundant / adaptable / modular / dynamically scalable）分别对应本书哪些章节的哪些模式？（第 1 章 + 全书）
3. 全书反复使用的那个**心智模型**有几个实体？第 12 章补全的是哪个？（第 1、12 章）
4. **不可变基础设施**与「禁止 ssh 进生产实例」之间的关系是什么？什么是 snowflake？（第 2、7 章）
5. **期望状态（desired state）vs 实际状态（actual state）** 与**控制回路**是什么关系？举出 Kubernetes 里的三个 controller。（第 2、9 章）
6. **请求驱动 vs 事件驱动**：各自对「服务之间的耦合」和「韧性」有什么影响？（第 4 章）
7. 为什么「多个微服务共用一个数据库」= **自治的幻觉**？打破它的最终形态是什么？（第 12 章）
8. **应用配置 vs 系统环境**的区别？Twelve-Factor 第 3 条怎么说？Kubernetes 里如何把 Pod IP 注进环境变量？（第 6 章）
9. 凭据（secret）轮换为什么不能「一次性换掉」？书中用的多阶段方案是什么？（第 6、7 章）
10. **Running App Version = artifact version + config version** 这个公式想说明什么？（第 7 章）
11. `/refresh` 为什么被作者称为 hack？正确的做法是什么？（第 7 章）
12. blue/green、rolling、parallel（含 canary 思路）三种部署的**适用场景与代价**各是什么？（第 7 章）
13. **服务端负载均衡 vs 客户端负载均衡**：Ribbon/Eureka 与 Istio sidecar 的差别？（第 8 章）
14. 为什么命名服务（DNS）在 CAP 里倾向 **A 而非 C**？重试时为什么要**回查 DNS**？（第 8 章）
15. **north/south 流量 vs east/west 流量**的区别？为什么东西向流量不该走服务名之外的硬编码 IP？（第 8 章）
16. 朴素重试为什么危险？什么是 **retry storm**？书中那个「3 分钟中断 → 15 分钟恢复」的论证说明了什么？（第 9 章）
17. **safe vs idempotent** 操作的区别？非 safe 操作出错时为什么需要 **Saga**？（第 9 章）
18. 三种重试实现（手写 while 循环 / Spring Retry `@Retryable` / 控制回路）的对比结论是什么？（第 9 章）
19. 断路器的三种状态与**默认阈值**是什么？`@HystrixCommand` 的 fallback 该返回什么才合理？（第 10 章）
20. **API 网关 / sidecar / service mesh** 三者的关系？为什么 sidecar 用 localhost 通信？（第 10 章）
21. 日志、指标、追踪**三件套**各自的适用范围？为什么指标是聚合的、追踪是采样的？（第 11 章）
22. **pull 指标 vs push 指标**的差别？Prometheus 属于哪种、它怎么找到要抓的目标？（第 11 章）
23. trace ID 与 span ID 的关系？为什么追踪必须采样？（第 11 章）
24. **事件（event）与消息（message）** 的区别判据是什么？（第 12 章）
25. event log 的 **topic + groupId** 混合语义怎么一句话说清？（第 12 章）
26. 事件载荷三规则、消费者幂等规则，各是什么？（第 12 章）
27. **event sourcing** 的基本模式是什么？为什么说它解决了「数据库写入 + 事件投递」无法成事务的问题？（第 12 章）
28. 全书出现过的**原文笔误/矛盾**你能想起几处？（见各章 `> [!warning]`）

> [!note] 一句话总纲（复习时先看这个）
> **云原生软件的本质是在「持续变化」中保持可预期：用冗余换取韧性，用自治换取可演进性，用事件与投影换取数据一致性，用可观测性换取可控性。**

## 相关笔记

- [[云原生]] · [[微服务]] · **十二要素应用** · **不可变基础设施**
- **弹性** · **回压** · **重试风暴** · **熔断** · **超时与重试** · **幂等**
- **事件驱动** · **事件溯源** · **CQRS** · **Apache Kafka** · **最终一致性**
- **服务发现** · **API 网关** · **服务网格** · **sidecar 模式** · **Envoy** · **Istio**
- **CAP 定理** · **Paxos** · **Raft** · **分布式共识**
- [[Kubernetes]] · [[Docker]] · **控制回路** · **期望状态** · **健康检查**
- **蓝绿部署** · **滚动升级** · **金丝雀发布** · **凭据轮换**
- [[可观测性]] · **分布式追踪** · **结构化日志** · **Prometheus**
- **数据单体** · **限界上下文** · **缓存模式** · **事件载荷设计**
- Designing Data-Intensive Applications · **Building Microservices** · **Release It!** · **Site Reliability Engineering**
