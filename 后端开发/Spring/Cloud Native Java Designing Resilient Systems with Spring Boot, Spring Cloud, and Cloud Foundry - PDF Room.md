---
title: "Cloud Native Java: Designing Resilient Systems with Spring Boot, Spring Cloud, and Cloud Foundry"
source: "Cloud Native Java Designing Resilient Systems with Spring Boot, Spring Cloud, and Cloud Foundry - PDF Room.pdf"
author: "Josh Long, Kenny Bastani"
tags:
  - 后端开发
  - Spring
  - Spring Boot
  - Spring Cloud
  - Cloud Foundry
  - 微服务
  - 云原生
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 892
status: 精读完成
rating: 核心必复习
source_chars: 1162480
---

# Cloud Native Java: Designing Resilient Systems with Spring Boot, Spring Cloud, and Cloud Foundry

> [!abstract] 全书主线
> 本书回答一个问题：**如何用 Java + Spring 构建能在云平台上「抗失败、可观测、可持续交付」的分布式系统**。
> 全书分五部分：
> 1. **Part I 基础（Ch1-5）**：为什么云原生（Twelve-Factor、微服务、Netflix OSS）→ [[Spring Boot]] 与 **Cloud Foundry** 上手 → **分布式配置**（Spring Cloud Config）→ 测试金字塔 → 把遗留应用「叉车式」搬上云。
> 2. **Part II Web 服务（Ch6-8）**：REST API 成熟度模型与 `@RestController` → 路由与 **服务注册与发现**（Eureka / Cloud Foundry Route Services）→ 边界服务（Feign / Zuul / OAuth2 边缘安全）。
> 3. **Part III 数据集成（Ch9-12）**：**Spring Data** 多存储（JPA / MongoDB / Neo4j / Redis）→ 消息（Spring Integration / RabbitMQ / Spring Cloud Stream）→ 批处理与任务（Spring Batch）→ 分布式事务的替代方案（Saga / CQRS / Event Sourcing / Spring Cloud Data Flow）。
> 4. **Part IV 生产（Ch13-15）**：可观测系统（Actuator、Metrics、**分布式追踪** Sleuth+Zipkin、Hystrix Dashboard）→ Service Broker → 持续交付（Concourse）。
> 5. **Part V 附录**：Spring Boot 与 Java EE 混用（JSR 330、Servlet、JAX-RS、JTA）。
>
> 两条贯穿全书的暗线：**(a) 一切配置外置到环境（Twelve-Factor Config）；(b) 失败是常态，必须隔离与降级（**断路器** Hystrix、优雅降级、快速启停）。**

> [!tip] 复习建议
> - 第 1 章的 Twelve-Factor 是全书词汇表，后面每一章都在「用某个 Spring 特性去满足某条 factor」。
> - 第 2 章是全书工具底座（`start.spring.io`、`cf push`、`Actuator`），后续所有示例都基于 `bootcamp-customers`、`greetings`、`account/user` 这几个工程。
> - 优先背熟：**第 3 章配置优先级**、**第 4 章测试切片**、**第 13 章 Actuator 端点**，这三类是面试/实战最高频。

## 目录概览

| 编号 | 标题 | 页码 |
|---|---|---|
| Part I | Basics | p24 |
| 1 | The Cloud Native Application | p25 |
| 2 | Bootcamp: Introducing Spring Boot and Cloud Foundry | p62 |
| 3 | Twelve-Factor Application Style Configuration | p124 |
| 4 | Testing | p152 |
| 5 | The Forklifted Application | p192 |
| Part II | Web Services | p218 |
| 6 | REST APIs | p219 |
| 7 | Routing | p272 |
| 8 | Edge Services | p293 |
| Part III | Data Integration | p360 |
| 9 | Managing Data | p361 |
| 10 | Messaging | p437 |
| 11 | Batch Processes and Tasks | p466 |
| 12 | Data Integration | p513 |
| Part IV | Production | p574 |
| 13 | The Observable System | p575 |
| 14 | Service Brokers | p655 |
| 15 | Continuous Delivery | p693 |
| Part V | Appendix | p740 |
| A | Using Spring Boot with Java EE | p741 |

## Part I. Basics（p24）

> [!abstract] Part I 主线
> 从「为什么要云原生」讲到「怎么把一个 Java 应用送上云」：动机 → [[Spring Boot]] 工具链 → **分布式配置** → 测试 → 遗留系统迁移。第 5 章的 **The Forklifted Application（叉车式搬迁）** 是这一部分的落点：**不重写，只做软着陆改造**。

### Chapter 1. The Cloud Native Application（p25）

> [!abstract] 本章主线
> 用 Amazon 与 Netflix 两段真实演进史说明：单体 → 分布式服务的驱动力是**隔离带来交付自主权**，代价是**必须接受失败常态**。最后落到全书的公共语言 —— **Twelve-Factor**。

#### Amazon’s Story（p26）

| 事实 | 数值/原文要点 |
|---|---|
| 起点 | 1990 年代初西雅图在线书店 Amazon.com |
| 2015 | 超过 Walmart 成为美国最有价值零售商 |
| 关键技术推手 | CTO **Werner Vogels** |
| 出处 | “A Conversation with Werner Vogels,” *ACM Queue* 4, no. 4 (2006): 14–22 |
| 转型原因 | 单体应用下多团队共用同一代码库 + 共享数据库 → **没有隔离，就没有清晰所有权** |
| 口号 | **You build it, you run it.**（后来成为 DevOps 运动标语） |
| 2006 | 发布 **AWS**，把内部平台变成对外服务，进入 public cloud 市场 |

> [!note] 核心推论
> Vogels 的结论是「为达成 ultrascalability 必须改变软件架构模式」：碎石 Freedom 来自于**组件隔离**（isolation），而 Netflix / 微服务 / DevOps 三条运动都能追溯到他在 2006 年提出的这些观点。

#### The Promise of a Platform（p29）

平台不是名词装饰，而是**一套强加给开发者的约束**。作者给出「平台三件套」推导链：

```
Ideas（核心理念）
  → Constraints（把理念变成带观点的约束）
    → Practices（把约束自动化成可重复的承诺/实践）
```

以 Amazon.com 平台为例：

| 层 | 内容（原文） |
|---|---|
| **Ideas** | By increasing isolation between software components, we are able to deliver parts of the system both rapidly and independently. |
| **Constraints** | ① 软件组件构建为**可独立部署的服务**<br>② 服务内所有业务逻辑与它所操作的数据**封装在一起**<br>③ **不允许**从服务外部直接访问数据库<br>④ 服务发布 Web 接口，供其他服务访问其业务逻辑 |
| **Practices（承诺）** | ① 提供**自助服务接口**给团队以供给基础设施<br>② 应用打包成**单个产物**（bundled artifact）部署到环境<br>③ 数据库以**服务形式**提供，由自助接口供给<br>④ 应用通过**环境变量**获得数据库凭据 —— 且必须先声明对该数据库的显式依赖（service binding）<br>⑤ 每个应用获得一个 **service registry**，作为查找外部依赖位置的清单 |

> [!warning] 易错点
> **AWS ≠ 云平台**。原文明确指出：AWS 本身不是一个 cloud platform，而是一组**可组合的独立基础设施服务**（资深的 IaaS 观点）；要不要把它组装成“有承诺的平台”，是每家公司自己的事 —— 而这正是时间被消耗在 undifferentiated heavy lifting 上的原因。
> 本书选择开源 PaaS **Cloud Foundry** 作为「云平台共同承诺」的载体，因为它既提供承诺、又保持对多家底层 IaaS 的可移植性。

> [!note] 全章最该背的一句
> **Cloud native applications are built on a set of constraints that reduce the time spent doing undifferentiated heavy lifting.**
> （“undifferentiated heavy lifting” = 无差别重体力活，与业务价值无关的那部分运维/装配工作。）

#### The Patterns（p32）

从单体走向分布式后的判断：随着组件隔离度上升（为了给团队更多控制权），**组件间通信失败的可能性成为必须关注的重点**，操作层面的失败不再是意外，而是**必然结果（inevitable result）**。而这套让失败可控的工具集来自 Netflix OSS。

##### Scalability（p33）

> [!note] 原文对 scale 的定义
> **Scale = 成本的函数，产出价值**；而降低价值的不可预测性称为 **risk（风险）**。
> 开发者创造的风险常常运维并不知道；一味要求更快上线 = 在没有共情的前提下**给运维加风险**。

**后果链条（必考）**：

```
快速交付压力 → 运维对开发者产出失去信任 → blame culture（甩锅文化）
→ 对立 → 看不到系统性根因 → 业务受损
```

> [!warning] 反直觉结论
> 可靠性的第一性问题不是技术，是**开发与运维的沟通结构**。要 scale，必须先修复 dev/ops 的目标错位 —— 把运维体验嵌进软件开发过程，建立 shared learning and improvement。

##### Reliability（p34）

- 团队之间形成的期望 = **contracts（契约）**；契约隐含「提供/消费某种服务水平」。
- 团队间的 failure of communication 会引入风险，最终导致系统性失败。
- **Reliability = 通过成本可靠地预测价值创造的能力**。
- 关键句：**为软件系统保证可靠性的模型，与为企业业务保证可靠性的服务模型是同一个模型。**

##### Agility（p35）

> [!note] 作者对 agile 的定义（原文 NOTE）
> 书里的 agile 是 **little-a agile**：一种「组织范围内交付新价值的整体热忱」+「快速响应」，**不是**某种管理实践/流程。
> 原话：**agile is a value, not a destination.**（敏捷是价值观，不是终点。）
> 背景：企业级应用栈随 SaaS 商业模式扩散而越来越分布式，驱动力是「更快交付 + 更低失败风险」。

#### Netflix’s Story（p37）

| 时间 | 事件 |
|---|---|
| 1997 | Reed Hastings & Marc Randolph 于加州 Scotts Valley 创立 Netflix，邮寄 DVD、包月无滞纳金 |
| 2008 | **重大数据库损坏**，导致无法向客户寄出任何 DVD |
| 2008 后 | 判定「同样的中断若发生在流媒体上将是毁灭性的」→ 决定改变软件开发与运营方式 |
| 措施 1 | 摆脱**垂直扩展的基础设施与单点故障**；从纵向扩展关系库迁到分布式 NoSQL **Apache Cassandra** |
| 措施 2 | 从自建数据中心迁到公有云，2009 年开始迁往 AWS，三大目标：**scalability / performance / availability** |

量化事实（复习必背）：

- **Yury Izrailevsky**（Cloud and Platform Engineering VP）在 AWS re:Invent 2013 上说：2009 年以来需求**增长了 100 倍**。
- 为欧洲客户开设**第二个云区域（Ireland）**：自建新数据中心需「许多个月和数百万美元」，而云区域可按需快速开出。
- **John Ciancutti**（Personalization Technologies VP，2010 末博客）：云环境天然适合水平扩展架构 —— 不必提前数月猜测硬件/存储/网络需求，可**编程式**地从共享池中几乎即时地获取资源。
- **成本**：Izrailevsky 回应「云太贵」的质疑 —— 迁移到云后，**运维成本下降 87%，只付原来数据中心的 1/8**；原因是**不必为容量 buffer 买单，可以随需求伸缩**。

> [!info] 建议复习原书图表：第 39 页 - 图 1-1 Cloud computing stack
> 该图给出云选项的「抽象层级蛋糕」（IaaS → PaaS → SaaS 类比视角）。
> **核心结论：抽象层级越高，平台替你承担的 undifferentiated heavy lifting 越多，但对开发者的约束越强**；AWS 处在底层（提供虚拟基础设施管理能力 = IaaS），Cloud Foundry/PaaS 处在更高层。

> [!note] cloud native 心态的定义
> **Cloud native is a mindset that admits to not being able to reliably predict when and where capacity will be needed.**
> （承认自己无法可靠预测何时何地需要多少容量 —— 所以一切交给平台按需分配。）

#### Microservices（p41）

> [!abstract] 本节实质
> 微服务不是技术创新，而是**把昨天的糟糕决策隔离开、使明天可以重新做选择**的组织手段。

核心论述拆解：

1. **The difference between making sense and making do is often the result of someone else depriving you of your own poor choices.** —— 好的'.''.."-1- ·能赞'7 • :好的可选项往往来自别人替你消掉了一些坏选择。
2. 设计良好的单体**同样**追求 modularity / simplicity / loose-coupling；微服务与它的差别主要在于 **history（历史包袱）**。
3. 单体中一个坏选择会**传染**所有模块；若在同一个架构的小单元里，坏选择**更容易随时间被替换掉（decompose）**。
4. **必须反对 future-proofing**：future-proofing 「不过是一场包装成敏捷开发的宏大设计」。再聪明也无法可靠预测未来功能如何变化 —— **因为产品命运由市场决定，你只能为今天设计（design with today in mind）**。
5. 「里 `2primary forces` 推动架构变革：**microservices + cloud**。」

> [!warning] 易错点
> 书里明确说：**Microservices are not much more than an idea today**（当时 2017），模式与实践仍处于 fluid state，“且在更广泛行业垂直领域的接受度仍尚待最终判决”。不要把书里的结论当成终局定义。

> [!warning] 原文笔误标注
> 第 41-42 页文字有重复/断句异常：「we have to build with change in mind We have to embrace change while」「this, we have to build with change in mind.」—— 疑为排版重复句，原意为：**我们必须为变化而构建，拥抱变化，同时抵制「为未来做防护」的冲动**。

#### Splitting the Monolith（p43）

Netflix 主张分布式系统架构相对单体的两大收益：**agility（敏捷）+ reliability（可靠）**。

| 维度 | 单体 | 拆分后 |
|---|---|---|
| 团队 | 单一大型 JVM 部署，多团队共享同一代码 | 团队按业务能力垂直拆分 |
| 变更 | 需协调 → **协调耗时** | 团队独立发布周期 |
| 可靠性 | 组件共享同一 VM 资源 → **一个组件故障扩散到其他组件**，造成停机 | 故障被隔离 |
| 发布批次 | 单次发布周期改动越多，破坏性变更风险越大 | **小批量部署（smaller batch sizes）** |

**centralization 的权衡公式（原文）**：
> 集中化程度上升 → **单点失败风险下降**，代价是**协调成本上升**；协调需要时间，架构越集中，改动任一部分所需的协调时间越多。

组织层面：Netflix 转向 **DevOps** 运营模型 —— 每个团队变成 **product group（产品小组）**（不再是传统 project group），**垂直编队**：把 operations 和 product management 嵌入团队内部，团队拥有构建与运营软件所需的全部能力。

#### Netflix OSS（p44）

- **2010 末**，Kevin McEntee（Systems & Ecommerce Engineering VP）博客宣布 Netflix 在开源中的未来角色：
  > “the great thing about a good open source project that solves a shared challenge is that it develops its own momentum and it is sustained for a long time by a virtuous cycle of continuous improvement.”
- 此后数年 Netflix **开源了 50 多个内部项目**，构成 **Netflix OSS** 品牌。
- **2012 年 7 月**，Ruslan Meshenberg（Cloud Platform Engineering Director）发表 “Open Source at Netflix”：
  - Netflix 是云的早期采用者，**付出过 pioneer tax**（踩过大量 issue、corner cases、limitations）。
  - 动机与微观经济学里的 **Economies of Scale（规模经济）** 强相关：**“We benefit from the scale effects of other AWS users adopting similar patterns”** —— 别人采用相同模式会反过来降低 Netflix 自己的成本。

> [!info] 建议复习原书图表：第 45-46 页的数字
> 2015 年初，Netflix 第一季度财报后被报道估值 **$32.9 billion**，首次超过 CBS 电视网。
> **核心结论：云的先驱不是 IBM/Microsoft，而是诞生于互联网的公司；它们的做法是「把内部经验和工具产品化」再反向输出。**

#### Cloud Native Java（p46）

本书把 Netflix 的经验落成两套模式（**全书两个中心主题**）：

1. **Building resilient distributed systems using Spring and Netflix OSS** —— 用 Spring + Netflix OSS 构建**有弹性的分布式系统**。
2. **Using continuous delivery to operate cloud native applications with Cloud Foundry** —— 用 **Cloud Foundry** 做**持续交付**来运营云原生应用。

#### The Twelve Factors（p47）

> [!abstract] 十二要素的定位
> 由 **Heroku 平台创建者**、共同创始人 **Adam Wiggins** 提出的方法论（最初是 The Twelve-Factor App 网站宣言），描述为利用现代云平台通用实践的 SaaS 应用。
> 它是**本书的词汇表**：后面每一章几乎都在解释「某个 Spring 特性如何满足某一条 factor」。

**表 1-1. Core ideas of the twelve-factor application**：

| # | 核心理念（原文） |
|---|---|
| 1 | Use declarative formats for setup automation, to minimize time and cost for new developers joining the project |
| 2 | Have a clean contract with the underlying operating system, offering maximum portability between execution environments |
| 3 | Are suitable for deployment on modern cloud platforms, obviating the need for servers and systems administration |
| 4 | Minimize divergence between development and production, enabling continuous deployment for maximum agility |
| 5 | And can scale up without significant changes to tooling, architecture, or development practices |

**表 1-2. The practices of a twelve-factor application（12 条，务必背）**：

| Factor | 一句话原则 |
|---|---|
| Codebase | One codebase tracked in revision control, many deploys |
| Dependencies | Explicitly declare and isolate dependencies |
| Config | Store config in the environment |
| Backing services | Treat backing services as attached resources |
| Build, release, run | Strictly separate build and run stages |
| Processes | Execute the app as one or more stateless processes |
| Port binding | Export services via port binding |
| Concurrency | Scale out via the process model |
| Disposability | Maximize robustness with fast startup and graceful shutdown |
| Dev/prod parity | Keep development, staging, and production as similar as possible |
| Logs | Treat logs as event streams |
| Admin processes | Run admin/management tasks as one-off processes |

##### Codebase（p49）

一份代码库 + 依赖清单 manifest，多次部署（many deploys）；**不要为不同环境重新编译/打包**。环境差异必须放在代码之外。

> [!info] 建议复习原书图表：第 49 页 - 图 1-2 Source code is built once and deployed to each environment
> **核心结论：同一份源码只构建一次（one build），产出同一份产物，再通过外部注入的环境配置分别部署到 dev/stage/prod** —— 因此环境之间绝不允许有「重新编译 / 重新打包」的差异。

##### Dependencies（p50）

- 依赖必须**显式声明**在 manifest（如 Maven `pom.xml`）中，且全部可从 artifact repository 用依赖管理器下载。
- **绝不依赖运行环境中隐式存在的系统级包（implicit systemwide packages）**。

##### Config（p51）

- 应用代码与配置**严格分离**，配置由 environment 驱动。
- 连接串、凭据、依赖的 Web 服务主机名 → 存入**环境变量**，无需部署配置文件即可修改。
- 环境之间的**任何差异（divergence）**都属于 environment configuration，必须**放在环境里，不放在应用里**。

> [!info] 建议复习原书图表：第 51 页 - 图 1-3 Externalizing environment-specific configuration in the environment
> **核心结论：环境才是配置的唯一来源（Config Server / 环境变量），应用本体保持无状态，可在任意环境之间原样搬运。**

##### Backing Services（p52）

- 后备服务（backing service）= 应用正常运行所消费的任何服务：database、API-driven RESTful web service、SMTP server、FTP server。
- 后备服务视为**资源（resources）**，在运行期间**挂载（attached）**到应用。
- **验收测试**：把测试环境的 embedded SQL DB 换成 staging 环境的外部 MySQL，**应用代码一行不用改**。

##### Build, Release, Run（p53）

三阶段严格分离：

| 阶段 | 输入 → 输出 | 要点 |
|---|---|---|
| **Build** | 源码 → build（编译 / 打包产物） | 产物称为一个 *build* |
| **Release** | build + config → release | 每次 release 需**唯一标识**（语义化版本或 timestamp）；进入发布管理目录，支持**回滚到上一个 release** |
| **Run** | release → 在所选执行环境中运行 | 即 runtime |

> [!note] 关键结论
> 把三阶段拆成独立流程 → **运行时无法修改代码**。要改代码只有两条路：重新走 build 产生新 release，或**回滚到先前 release**。
> 这也解释了 **Cloud Foundry** 的 `cf push` + 环境变量、以及第 3 章 Spring Cloud Config 的设计依据。

##### Processes（p54）

- 应用在 **share-nothing（无共享）** 架构下必须**无状态**。
- 唯一允许的持久化途径是通过 backing service（DB / object store）。
- **石蕊测试（litmus test）**：执行环境可以被**拆掉并重创**而不丢失任何数据 → 才是无状态。
- 十二要素应用**不向本地文件系统写状态**。

> [!warning] 高频易错点
> 本地文件系统写入 / HttpSession 内存 / 本地磁盘缓存 / 本地定时任务状态 —— 这些都违反 Processes factor；在 **Cloud Foundry** 上实例随时漂移会直接丢数据。

##### Port Bindings（p55）

- 应用**完全自包含（self-contained）**：不需要运行时往执行环境里注入 Web 服务器。
- 应用通过绑定的 HTTP 端口暴露自身；部署时由**路由层**把公网 hostname 请求转到该实例的端口。

> [!note] Java 圈名句
> 本书作者之一 **Josh Long** 被认为是 **“Make JAR not WAR”** 这句话的推广者 —— 用来解释新 Spring 应用能把 **Tomcat 之类的 Java 应用服务器嵌进 build 的 JAR 文件**。

##### Concurrency（p56）

- 应用可以按需 scale out **进程或线程**；JVM 应用天然可以用多线程做进程内并发。
- 需要处理数据的长任务应使用 executor **异步分发**到线程池。
- 还必须能**水平扩展**：多个完全相同的实例（identical running instances）负载均衡。
- 只有先满足无状态（Processes factor），才能横向扩展到多节点承担更大负载。

##### Disposability（p57）

- 进程可以随时被停止，并**优雅处理（graceful）**进程销毁。
- **启动时间应尽量最小化**：应用应在**数秒内**启动并开始处理请求。
- 推理链（必考）：**启动慢 → 高峰期扩容的实例赶不上 → 健康实例被打爆 → 可用性下降**。把启动压到秒级，新实例才能快速响应不可预测的流量尖峰。

##### Dev/Prod Parity（p58）

需消灭三种差距：

| 差距 | 含义 |
|---|---|
| **Time gap** | 开发改动应当能**很快**部署到生产 |
| **Personnel gap** | 写代码的人要**深度参与**部署上线，并密切观察改动后的行为 |
| **Tools gap** | 各环境应**镜像（mirror）**技术与框架选型，避免由小不一致引发的意外行为 |

##### Logs（p59）

- 应用把日志当作**有序事件流**写到 **stdout**。
- 应用**不要自己管理日志文件的存储**；日志采集与归档由执行环境负责。

> [!warning] 原文笔误标注
> 第 59 页原文写作 “write logs as an ordered event stream to **stout**”，应为 **stdout**。这正是第 13 章 **分布式追踪** 与 CF `cf logs` / Loggregator 的基础假设。

##### Admin Processes（p60）

- 一次性管理任务（数据库迁移、一次性脚本）应在**应用的执行环境**中运行，脚本**签入源码仓库**以保持环境一致性。

#### Summary（p61）

> [!question] 自测
> 1. Amazon 从单体走向服务化的动因（Vogels 关于 isolation 与 ownership 的原话大意）？
> 2. 平台三件套 Ideas → Constraints → Practices 的推导顺序与各自例子？
> 3. Netflix 迁移 Cassandra / AWS 的触发事件？迁移后运维成本下降多少？
> 4. 十二要素逐条中文复述。
> 5. 为什么启动时间（Disposability）直接决定可用性？

---

### Chapter 2. Bootcamp: Introducing Spring Boot and Cloud Foundry（p62）

> [!abstract] 本章主线
> 建立全书的工具底座：[[Spring Boot]]（把「生产就绪」所需的一切打包成约定） + **Cloud Foundry**（承载十二要素承诺的平台）。核心动作链：**Initializr 生成工程 → 写 `Cat` 实体 → 导出 REST → 写集成测试 → `mvnw` 构建 → `cf push` 上云**。

#### What Is Spring Boot?（p63）

- [[Spring Boot]] 让开发者**以最少的搭建时间**创建 **production-ready** Spring 应用。
- 它对 Spring 平台与第三方库持 **opinionated view（有主张的视角）**：铺好所有项目都需要的 plumbing（管道 / 基建），**又不挡路**。
- 因为抽象层统一，需求变化时**替换组件很简单**。
- 书中对 cloud native 应用的定义：**designed to thrive in a cloud-based production environment**（能在基于云的生产环境中茁壮成长）。

#### Getting Started with the Spring Initializr（p64）

- Initializr 是 Spring 生态开源工具，**Pivotal 在 Pivotal Web Services 上托管实例**。
- 生成 **Maven / Gradle** 工程，含指定依赖、骨架入口 Java 类、骨架单元测试。
- 既是 **Web 应用** 也是 **REST API**。

```bash
curl http://start.spring.io
```

> [!info] 建议复习原书图表：第 65 页 - 图 2-1 Interacting with the Spring Initializr through the REST API / 第 66 页 - 图 2-2 The Spring Initializr website
> **核心结论：STS、IntelliJ Ultimate、NetBeans、Initializr 官网全都调用同一个 Initializr REST API** —— 无论从哪个入口建工程，产物结构完全一致；CI 里也可以用 `curl` 直接生成。

> [!note] starter 的本质
> **starter dependency = 有主张的附加库**，自动注入一组由其他 Spring 生态项目组合出的基础特性。
> 不用 starter 的代价：自己穿越 **transitive dependencies 网**，容易撞上版本冲突。
> Spring Boot 的做法：**parent project 只需指定一个 Spring Boot 版本**，即可保证 classpath 上所有 starter 依赖版本兼容。

**表 2-1. 典型 Spring Boot Starters**：

| Spring 项目 | Starter 名 | Maven artifactId |
|---|---|---|
| Spring Data JPA | JPA | `spring-boot-starter-data-jpa` |
| Spring Data REST | REST Repositories | `spring-boot-starter-data-rest` |
| Spring Framework (MVC) | Web | `spring-boot-starter-web` |
| Spring Security | Security | `spring-boot-starter-security` |
| H2 Embedded SQL DB | H2 | `h2` |

**动手步骤（原书 quick exercise）**：

1. 打开 Spring Initializr，搜索或点 **“Switch to the full version”** 勾选依赖：**Web、H2、REST Repositories、JPA**。
2. 其余保持默认 → **Generate Project** → 下载 `demo.zip` → 解压。

**Example 2-1. 解压后的工程目录结构**（原样保留）：

```
.
├── mvnw
├── mvnw.cmd
├── pom.xml
└── src
   ├── main
   │   ├── java
   │   │   └── com
   │   │       └── example
   │   │           └── DemoServiceApplication.java
   │   └── resources
   │       ├── application.properties
   │       ├── static
   │       └── templates
   └── test
       └── java
           └── com
               └── example
                   └── DemoServiceApplicationTests.java
```

**构建与运行命令**：

```bash
# 干净安装：下载并缓存 pom.xml 声明的依赖，把 jar 装入本地仓库（通常 $HOME/.m2/repository）
$ ./mvnw clean install

# 用 Spring Boot Maven 插件启动（生成工程时已自动配置）
$ ./mvnw spring-boot:run
```

默认访问 `http://localhost:8080`。

> [!tip] Maven wrapper 的价值（务必记住）
> Initializr 生成的 `mvnw`（Gradle 为 `gradlew`）**首次运行下载指定版本的构建工具，且该版本受版本控制**。
> 收益：① 所有人得到**可复现构建**；② 没人会用不兼容的 Maven / Gradle 编译你的代码；③ **开发构建与 CI 构建完全一致**，大幅简化持续交付。

**Example 2-2. demo-service 的 `pom.xml` 依赖段**（原样保留）：

```xml
<dependencies>
 <dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
 </dependency>
 <dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-rest</artifactId>
 </dependency>
 <dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
 </dependency>
 <dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <scope>runtime</scope>
 </dependency>
 <dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-test</artifactId>
  <scope>test</scope>
 </dependency>
</dependencies>
```

**每个依赖到底带来什么（必背）**：

| 依赖 | 带入内容 |
|---|---|
| `spring-boot-starter-data-jpa` | JPA 规范类型、基础 SQL 与 [[JDBC]] 支持、Spring 的 JPA 支持、**Hibernate**（实现）、Spring Data JPA、Spring Data REST |
| `spring-boot-starter-data-rest` | 让把一个 **Spring Data** repository 定义导出为**超媒体感知的 REST 服务**变得平凡 |
| `spring-boot-starter-web` | JSON / XML marshalling、文件上传、**内嵌 Web 容器（默认最新版 Apache Tomcat）**、校验支持、Servlet API 等 |
| `h2` | 内存嵌入式 SQL DB；若 Boot 在 classpath 上检测到 H2 / Derby / HSQL 且**没发现你配置过 `javax.sql.DataSource`**，就自动配一个 |
| `spring-boot-starter-test` | mock 与集成测试所需的全部默认类型，含 Spring MVC test framework；**Initializr 默认添加** |

> [!warning] 易错点 ×2
> 1. **`spring-boot-starter-web` 在此例中其实是冗余依赖** —— `spring-boot-starter-data-rest` 会自动传递引入它；书中保留只为讲清楚。
> 2. **嵌入式 DataSource 随应用启停而生灭**：原文强调 “it’ll destroy itself (**and all of its contents!**) when the application shuts down”。可用于集成测试 / 本地 demo，**不要指望任何持久性**。

> [!note] 版本管理约定
> 典型 Spring Boot 工程里**唯一显式声明的版本就是 Spring Boot 自己的版本**。升级时改这一处，所有库与集成随之升级。

**Example 2-3. 带 JPA 实体 `Cat` 的最小 Spring Boot 应用**（原样保留）：

```java
package com.example;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
@SpringBootApplication
public class DemoApplication {
 public static void main(String[] args) {
  SpringApplication.run(DemoApplication.class, args);
 }
}
@Entity
class Cat {
 @Id
 @GeneratedValue
 private Long id;
 private String name;
 Cat() {
 }
 public Cat(String name) {
  this.name = name;
 }
 @Override
 public String toString() {
  return "Cat{" + "id=" + id + ", name='" + name + '\'' + '}';
 }
 public Long getId() {
  return id;
 }
 public String getName() {
  return name;
 }
}
@RepositoryRestResource
interface CatRepository extends JpaRepository<Cat, Long> {
}
```

| 标注点 | 含义 |
|---|---|
| `@SpringBootApplication` | 把一个类标注为 Spring Boot 应用 |
| `SpringApplication.run(...)` | 启动 Spring Boot 应用 |
| `@Entity class Cat` | 普通 JPA 实体 |
| `@RepositoryRestResource` + `JpaRepository<Cat, Long>` | 处理全部常见 CRUD 的 Spring Data JPA repository，**并已导出为 REST API** |

**Example 2-4. 集成测试**（原样保留）：

```java
package com.example;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
//@formatter:off
import org.springframework.boot.test.autoconfigure.web
 .servlet.AutoConfigureMockMvc;
//@formatter:on
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.test.web.servlet.MockMvc;
import java.util.stream.Stream;
import static org.junit.Assert.assertTrue;
//@formatter:off
import static org.springframework.test.web.servlet
 .request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet
 .result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet
 .result.MockMvcResultMatchers.status;
//@formatter:on
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.MOCK)
@AutoConfigureMockMvc
public class DemoApplicationTests {
 @Autowired
 private MockMvc mvc;
 @Autowired
 private CatRepository catRepository;
 @Before
 public void before() throws Exception {
  Stream.of("Felix", "Garfield", "Whiskers").forEach(
   n -> catRepository.save(new Cat(n)));
 }
 @Test
 public void catsReflectedInRead() throws Exception {
  MediaType halJson = MediaType
   .parseMediaType("application/hal+json;charset=UTF-8");
  this.mvc
   .perform(get("/cats"))
   .andExpect(status().isOk())
   .andExpect(content().contentType(halJson))
   .andExpect(
    mvcResult -> {
     String contentAsString = mvcResult.getResponse().getContentAsString();
     assertTrue(contentAsString.split("totalElements")[1].split(":")[1].trim()
      .split(",")[0].equals("3"));
    });
 }
}
```

| 元素 | 作用 |
|---|---|
| `@RunWith(SpringRunner.class)` | 用 Spring 框架的 test runner 跑 JUnit |
| `@SpringBootTest(webEnvironment = WebEnvironment.MOCK)` | 与 Spring Boot 测试装置协作，起一个 **mock web application** |
| `@AutoConfigureMockMvc` + `@Autowired MockMvc` | 注入 Spring MVC 测试客户端，直接对 REST 端点发调用 |
| `@Autowired CatRepository` | 可以引用应用上下文里的任意其他 bean |
| `@Before` 中的 `Stream.of("Felix","Garfield","Whiskers")` | 灌 3 条样例数据 |
| `get("/cats")` + `status().isOk()` + `contentType(halJson)` | 校验 HTTP 200 与 **`application/hal+json;charset=UTF-8`** 响应类型 |
| `split("totalElements")[1]...equals("3")` | 断言 HAL 响应的 `totalElements` 为 3 |

> [!warning] 原文乱码 / 笔误标注
> 1. 第 73 页书侧注在语料中出现抽取乱码：「s s a u t test t at eve ages t e Sp / g / a ewo / test u / e . We」，原文应为 “This is a unit test that leverages the Spring framework test runner. We configure it to also interact nicely with the Spring Boot testing apparatus, standing up a mock web application.”，上表已按原意还原。
> 2. 同页 URL 原文写作 `http://locahost:8080/cats`（`locahost` 拼写错误，应为 localhost）。

#### Getting Started with the Spring Tool Suite（p74）

STS = **基于 Eclipse 的 IDE**，打包了生态里常见工具，免费（**Eclipse Public License**）。

> [!note] IDE 无关立场
> STS、IntelliJ Ultimate、NetBeans、Initializr 网页，全部 **delegate 到 Initializr 的 REST API** → 结果一致。
> **不需要任何特定 IDE**。[[Spring Boot]] **1.x 的最低要求：Java 6 或更高** + 能编辑 `.properties` 文件 + 支持 Maven / Gradle 构建。**2010 年之后的任何 IDE 都够用。**

STS 相对裸 Eclipse 的增强：

1. IDE 内直接访问全部 **Spring guides**。
2. IDE 内用 Initializr **生成新工程**。
3. 引用 classpath 上不存在、但能在某个 Boot `-starter` 里发现的类型时，**STS 自动为你添加依赖**。
4. **Boot Dashboard**：本地编辑 Spring Boot 应用并与 Cloud Foundry 部署同步，**可在 IDE 内 debug 并 live-reload 云端应用**。
5. 编辑 `.properties` / `.yml` 时提供**开箱即用的自动补全**。
6. STS 是紧跟 Eclipse 主线发布的**稳定集成版**。

##### Installing Spring Tool Suite (STS)（p76）

1. 打开 `https://spring.io/tools/sts`
2. 选择 **Download STS**
3. 下载、解压、运行 STS
4. 首次启动选择 workspace 位置 → OK（可勾选 “Use this as the default and do not ask again”）

> [!tip] macOS 安装捷径
> Homebrew Cask + Pivotal tap：`brew cask install sts`

##### Creating a New Project with the Spring Initializr（p78）

> [!info] 建议复习原书图表：第 77 页 - 图 2-3 The STS dashboard / 第 78 页 - 图 2-4 Create a new Spring Boot Starter Project / 第 79 页 - 图 2-5 Configure your new Spring Boot Starter Project / 第 80 页 - 图 2-6 Choose your Spring Boot Start Project / 第 81 页 - 图 2-7 Expand the demo project from the package explorer / 第 82 页 - 图 2-8 Run the Spring Boot application / 第 83 页 - 图 2-9 Choose Spring Boot App and launch the application
> **核心结论：创建 → 勾选 Starter(Web) → Finish → Run As → Spring Boot App，全程零 XML、零外部容器安装**；控制台直接出现 Spring Boot 日志。

步骤：

1. **File → New → Spring Starter Project**（图 2-4）
2. 配置对话框（图 2-5）—— 演示用默认值 → Next
3. 勾选 **Web**（图 2-6）→ Finish → 工程自动导入 workspace
4. 展开 `demo [boot]` 节点（图 2-7）
5. **Run → Run**（图 2-8）→ “Run As” 对话框选 **Spring Boot App** → OK（图 2-9）
6. 已有工程也可走导入路线：**File → Import → Maven**，指向根 `pom.xml`

启动成功后 STS 控制台出现 Spring Boot 的 **iconic ASCII art 与版本号**，可见**内嵌 Tomcat 启动在默认 8080 端口**，访问 `http://localhost:8080` 即可。

> [!info] 建议复习原书图表：第 83 页 - 图 2-9 Choose Spring Boot App and launch the application / 第 84 页 - 图 2-10 See the Spring Boot log output in the STS console
> **核心结论：看不到独立安装/部署 Tomcat 的动作 —— 这正是 Port Bindings + Dependencies 两条 factor 的落地证据（Make JAR not WAR）。**

#### The Spring Guides（p85）

- Spring guides 是一组**小而聚焦**的入门教程，多由 Spring 团队专家撰写，也有生态伙伴贡献。
- **每篇目标阅读时长 15–30 分钟**（这是刻意设计的时间预算）。
- 每个 guide 附一个 GitHub 仓库，含 **3 个目录**：

| 目录 | 内容 |
|---|---|
| `complete` | 最终可运行成品，用于对照自己的实现 |
| `initial` | 几乎空的骨架，帮你跳过 boilerplate、聚焦该 guide 的独特部分 |
| `test` | 验证 `complete` 工程能跑通所需的测试资产 |

每篇 guide 的统一结构（复习认这些锚点）：Getting started / Table of contents / What you’ll build / What you’ll need / How to complete this guide / Walkthrough / Summary / Get the code / 指向 GitHub 的链接。

> [!tip] 书中 TIP 原话
> 本书里会遇到需要「展开配套 guide」才能更好理解的地方 —— 建议直接去 Spring guides 找最贴合需求的那篇。

> [!info] 建议复习原书图表：第 86 页 - 图 2-11 The Spring Guides website / 第 87 页 - 图 2-12 Exploring the Spring guides / 第 89 页 - 图 2-13 Building an Application with Spring Boot guide
> **核心结论：guides 的价值在于「15–30 分钟可消费的最小可运行样例」，是上手任何新 Spring 模块的最快路径。**

##### Following the Guides in STS（p90）

1. **File → New → Import Spring Getting Started Content**（图 2-14）
2. 得到与 `spring.io/guides` **完全相同的 guide 目录**（图 2-15）
3. 选中一篇 → guide 正文与关联的 Git 工程一并加载进 IDE（图 2-16）

#### Configuration（p93）

> [!abstract] 本节主线（本章最重要的「为什么」）
> 从「把 DataSource 现场 new 出来」开始，逐步演化：
> `inline new` → `@Configuration + @Bean`（**控制反转** IoC / [[依赖注入]] DI）→ `@ComponentScan`（stereotype 自动发现）→ `JdbcTemplate`（可移植服务抽象 PSA）→ `@Aspect` AOP → `@EnableTransactionManagement` 声明式事务 → **Spring Boot autoconfiguration + `spring.factories`**。
> 结论：**Spring Boot 的所谓 magic，本质就是它替你手写了一遍带条件判断的 Java 配置。**

> [!note] 起点定义
> 一个 Spring 应用归根到底是**一组对象（beans）**；Spring 管理它们及其关系。Spring 提供若干（互补的）方式来描述这些 bean。

**Example 2-5. DataSource 内联初始化的反例**（原样保留）：

```java
package com.example.raai;
import com.example.Customer;
import org.springframework.core.io.ClassPathResource;
import org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseBuilder;
import org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType;
import org.springframework.jdbc.datasource.init.DataSourceInitializer;
import org.springframework.jdbc.datasource.init.ResourceDatabasePopulator;
import org.springframework.util.Assert;
import javax.sql.DataSource;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;
public class CustomerService {
 private final DataSource dataSource = new EmbeddedDatabaseBuilder()
  .setName("customers").setType(EmbeddedDatabaseType.H2).build();
 public static void main(String argsp[]) throws Throwable {
  CustomerService customerService = new CustomerService();
  DataSource dataSource = customerService.dataSource;
  DataSourceInitializer init = new DataSourceInitializer();
  init.setDataSource(dataSource);
  ResourceDatabasePopulator populator = new ResourceDatabasePopulator();
  populator.setScripts(new ClassPathResource("schema.sql"),
   new ClassPathResource("data.sql"));
  init.setDatabasePopulator(populator);
  init.afterPropertiesSet();
  int size = customerService.findAll().size();
  Assert.isTrue(size == 2);
 }
 public Collection<Customer> findAll() { /* 手写 JDBC：Connection/Statement/ResultSet try-with-resources */ }
}
```

**为什么这样写是坏的（原文 4 点，必背）**：

| 问题 | 说明 |
|---|---|
| ① 无法 staging | DataSource 埋在 `private final` 字段里，唯一引用获取方式是同类的 Java friend access |
| ② 测试只能塞进组件自身 | 因为没有 mock 入口，被迫把测试代码写进组件里 → 主代码需要 test-scoped 依赖 |
| ③ 断言工具用错对象 | 这里用 **Spring 的 `Assert`**（design-by-contract），**不是 JUnit**；JUnit 是 test scope，不可用 |
| ④ 环境差异无法参数化 | 现在 dev/prod 都是同一个嵌入式 datasource；真实场景下 username/hostname 必须参数化，**否则你可能在拿生产库跑测试** |

> [!warning] 原文乱码标注
> 第 95 页正文出现抽取乱码：「e v o / e t spec / c deta s / suc as use / a es a d ost a es / wou d be」，对应原文应为 “environment-specific details — such as usernames and hostnames — would be parameterized”。已在表中还原。

**IoC / DI 的定义（原话）**：

- **Inversion of Control (IoC)**：与其把资源初始化与获取逻辑埋进每个消费者，不如**在一个地方（单个类）创建对象并建立它们的连接关系**。
- **Dependency Injection（依赖注入）**：对象装配（wiring）与组件本身分离 → 组件代码**依赖基类型和接口**，不耦合具体实现；组件不知道依赖何时何地被创建，因此**单元测试里换成 fake/mock 它也不在乎**。

> [!note] 书中 vs XML 配置的态度
> XML 配置与 Java 配置同样的好处（集中的、与被装配组件分离的产物），**仍被支持**，但不适合依赖 Java 配置的 Spring Boot 应用。**本书完全不使用 XML 配置。**

**Example 2-6. 把 bean 定义从调用点抽出到配置类**（原样保留）：

```java
package com.example.javaconfig;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseBuilder;
import org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType;
import javax.sql.DataSource;
@Configuration
public class ApplicationConfiguration {
 @Bean(destroyMethod = "shutdown")
 DataSource dataSource() {
  return new EmbeddedDatabaseBuilder().setType(EmbeddedDatabaseType.H2)
   .setName("customers").build();
 }
 @Bean
 CustomerService customerService(DataSource dataSource) {
  return new CustomerService(dataSource);
 }
}
```

| 要点 | 说明 |
|---|---|
| `@Configuration` | 告诉 Spring：本类里有对象定义与装配关系 |
| `@Bean(destroyMethod = "shutdown")` | 把 DataSource 抽成 bean 定义，显式声明销毁方法 |
| 默认 scope | **Spring bean 默认是 singleton**：10 个组件依赖 DataSource，拿到的是**同一个实例** |
| `@Bean CustomerService customerService(DataSource ds)` | 让 Spring 在已注册 bean 里按**类型匹配**参数，注入 DataSource |

**Example 2-7. 清洗后的 `CustomerService`**（原样保留关键片段）：

```java
public class CustomerService {
 private final DataSource dataSource;
 public CustomerService(DataSource dataSource) {
  this.dataSource = dataSource;
 }
 public Collection<Customer> findAll() {
  List<Customer> customerList = new ArrayList<>();
  try {
   try (Connection c = dataSource.getConnection()) {
    Statement statement = c.createStatement();
    try (ResultSet rs = statement.executeQuery("select * from CUSTOMERS")) {
     while (rs.next()) {
      customerList.add(new Customer(rs.getLong("ID"), rs.getString("EMAIL")));
     }
    }
   }
  }
  catch (SQLException e) {
   throw new RuntimeException(e);
  }
  return customerList;
 }
}
```

> [!note] 职责变化的判断
> 清洗后 `CustomerService` **只负责与 dataSource 交互，不再负责定义 dataSource** —— 这是判断 DI 是否做对的核心标准。

##### stereotype 注解与组件扫描（Example 2-8，p98）

```java
@Configuration
@ComponentScan
public class ApplicationConfiguration {
 @Bean(destroyMethod = "shutdown")
 DataSource dataSource() {
  return new EmbeddedDatabaseBuilder().setType(EmbeddedDatabaseType.H2)
   .setName("customers").build();
 }
}
```

- `@ComponentScan` 告诉 Spring **扫描当前包及其子包**，寻找带 stereotype 注解（`@Component`，以及**本身被 `@Component` 标注的那些注解**）的对象。
- stereotype 注解对 Spring 而言类似**标记（tags）**：认出来就**创建该对象的新实例**。
  - 默认调用**无参构造器**；
  - 若构造器有参数，只要参数都能由上下文里的其他对象满足，也会用该构造器。
- 加了 `@ComponentScan` 后，`customerService(...)` 这个显式 `@Bean` **可以删除**。

> [!warning] 易错点
> DI 只是 Spring **最不有趣**的一面。真正让代码量骤降的是下一节的 **portable service abstractions（可移植服务抽象，PSA）** —— 例如 `JdbcTemplate`。

##### 可移植服务抽象：JdbcTemplate（Example 2-9 / 2-10，p99）

```java
@Configuration
@ComponentScan
public class ApplicationConfiguration {
 @Bean(destroyMethod = "shutdown")
 DataSource dataSource() { /* H2 embedded */ }

 @Bean
 JdbcTemplate jdbcTemplate(DataSource dataSource) {
  return new JdbcTemplate(dataSource);
 }
}
```

```java
@Component
public class CustomerService {
 private final JdbcTemplate jdbcTemplate;
 public CustomerService(JdbcTemplate jdbcTemplate) {
  this.jdbcTemplate = jdbcTemplate;
 }
 public Collection<Customer> findAll() {
  RowMapper<Customer> rowMapper = (rs, i) -> new Customer(rs.getLong("ID"),
   rs.getString("EMAIL"));
  return this.jdbcTemplate.query("select * from CUSTOMERS ", rowMapper);
 }
}
```

| `JdbcTemplate` 替你做的事 |
|---|
| 资源初始化与获取、销毁、异常处理，等等 |
| `query` 有多个重载，其中一个接受 `RowMapper` —— 回调对象，对每条返回结果调用一次，把数据库结果映射为领域对象 |
| **`RowMapper` 接口天然适合 Java 8 lambda**（单方法接口） |

> [!note] 中央装配带来的可扩展性
> 因为连接关系集中在一个地方，我们可以**替换（注入）具有不同特化能力的实现**，甚至为所有注入实现加入横切关注点，而**不改 bean 的消费者**。

##### AOP：把横切关注点抽成切面（Example 2-11，p101-102）

若要给 `CustomerService` 所有方法加计时日志，用继承重写所有方法太笨拙；Java 单继承也无法干净解决。Spring 提供 **AOP** 的易用子集：

| AOP 概念 | 含义 |
|---|---|
| **aspect** | 编码横切行为的那个东西（`@Aspect`） |
| **pointcut** | 描述「应该匹配哪些方法调用」的模式（一套完整的 pointcut 语言） |

前置条件：在 `@Configuration` 类上加 **`@EnableAspectJAutoProxy`** 以激活 Spring AOP。

```java
package com.example.aop;
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;
import java.time.LocalDateTime;
@Component
@Aspect
public class LoggingAroundAspect {
 private Log log = LogFactory.getLog(getClass());
 @Around("execution(* com.example.aop.CustomerService.*(..))")
 public Object log(ProceedingJoinPoint joinPoint) throws Throwable {
  LocalDateTime start = LocalDateTime.now();
  Throwable toThrow = null;
  Object returnValue = null;
  try {
   returnValue = joinPoint.proceed();
  }
  catch (Throwable t) {
   toThrow = t;
  }
  LocalDateTime stop = LocalDateTime.now();
  log.info("starting @ " + start.toString());
  log.info("finishing @ " + stop.toString() + " with duration "
   + stop.minusNanos(start.getNano()).getNano());
  if (null != toThrow)
   throw toThrow;
  return returnValue;
 }
}
```

| 步骤标注 | 说明 |
|---|---|
| `@Component @Aspect` | 既是 bean 又是切面 |
| `@Around("execution(* com.example.aop.CustomerService.*(..))")` | 环绕通知，匹配该类所有方法（今天和明天新增的都匹配） |
| `ProceedingJoinPoint` | 正在执行的方法调用的句柄：可以**检查、继续、跳过** |
| 异常缓存后重抛 | 保证不改变原方法语义 |
| 返回值 | 无异常时把返回值原样返回 |

> [!note] 声明式事务 = 已经替你写好的切面
> 典型开发里最重要的横切关注点 Spring 已经抽好了。**声明式事务管理**：一个服务方法内多次写库必须落在**同一个工作单元**里 —— 要么全部成功，要么全部不做。
> 用法：加 **`@EnableTransactionManagement`**，再用 **`@Transactional`** 划定事务边界。**不需要自己写底层 AOP 代码。**

##### Spring Boot autoconfiguration 与 spring.factories（p103-107）

对比：传统 Spring 要让 Jersey/Spring MVC 暴露 REST 端点，需要配置 Spring MVC、部署到 Servlet 容器、配置容器与 Servlet API 的交互 —— 要用 ORM 则更复杂。**这正是 Spring Boot 与其 autoconfiguration 介入之处。**

> [!note] 关键判断（必背）
> 历史上 Spring 选择**暴露配置**（configuration plane —— 一个refine 应用行为的机会）。
> **Spring Boot 的优先级相反：提供合理的默认值，并支持轻松覆盖 —— 完全拥抱 convention over configuration。**
> Spring Boot 的 autoconfiguration **本质上和你手写的配置是同一种东西**（同样的注解、同样的 bean），只是加了**常识性默认值**。

**service loader 机制**：

- Spring 支持 service loader 来自定义贡献（不改 Spring 本身）。
- service loader = **类型 → Java 配置类名的映射**，之后被求值并对 Spring 应用可用。
- 注册位置：**`META-INF/spring.factories`**。
- Spring Boot 在其中查找 **`org.springframework.boot.autoconfigure.EnableAutoConfiguration`** 条目下的所有类。

| autoconfiguration 的事实 |
|---|
| `spring-boot-autoconfigure.jar` 里有**几十个**配置类 |
| Spring Boot **会尝试求值全部**，但绝大多数因**条件（conditions / guards）**而失败 |
| 条件设施来自 **Spring framework 本身**，不是 Boot 发明的 |
| 条件检查范围很广：是否有某类型的 bean、是否有某环境属性、某类型是否在 classpath 上等 |

**Example 2-12. 退化到零配置的 Boot 应用**（原样保留）：

```java
package com.example.boot;
import org.springframework.boot.autoconfigure.SpringBootApplication;
@SpringBootApplication
public class ApplicationConfiguration {
}
```

> [!tip] “Look, Ma, no configuration!”
> Boot 会贡献我们之前手工贡献的一切，而且更多。

**Example 2-13. REST 控制器**（原样保留）：

```java
package com.example.boot;
import com.example.Customer;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.Collection;
@RestController
public class CustomerRestController {
 private final CustomerService customerService;
 public CustomerRestController(CustomerService customerService) {
  this.customerService = customerService;
 }
 @GetMapping("/customers")
 public Collection<Customer> readAll() {
  return this.customerService.findAll();
 }
}
```

**Example 2-14. 入口 main**（原样保留）：

```java
public static void main(String [] args){
 SpringApplication.run (ApplicationConfiguration.class, args);
}
```

- `@RestController` 是**另一种 stereotype 注解**（像 `@Component`），额外说明「该组件充当 REST 控制器」。
- `@GetMapping` 是贴近业务域的映射注解（此处处理 HTTP GET）。

**Example 2-15. `JdbcTemplateAutoConfiguration`（真实装配来源，原样保留）**：

```java
@Configuration 
@ConditionalOnClass({ DataSource.class, JdbcTemplate.class }) 
@ConditionalOnSingleCandidate(DataSource.class) 
@AutoConfigureAfter(DataSourceAutoConfiguration.class) 
public class JdbcTemplateAutoConfiguration {
 private final DataSource dataSource;
 public JdbcTemplateAutoConfiguration(DataSource dataSource) {
  this.dataSource = dataSource;
 }
 @Bean
 @Primary
 @ConditionalOnMissingBean(JdbcOperations.class) 
 public JdbcTemplate jdbcTemplate() {
  return new JdbcTemplate(this.dataSource);
 }
 @Bean
 @Primary
 @ConditionalOnMissingBean(NamedParameterJdbcOperations.class) 
 public NamedParameterJdbcTemplate namedParameterJdbcTemplate() {
  return new NamedParameterJdbcTemplate(this.dataSource);
 }
}
```

| 条件 / 注解 | 作用 |
|---|---|
| `@ConditionalOnClass({DataSource.class, JdbcTemplate.class})` | classpath 上没有这两个类型时**不评估**整个类（否则必然 `ClassNotFoundException`） |
| `@ConditionalOnSingleCandidate(DataSource.class)` | 上下文里已贡献了一个 DataSource bean 才生效 |
| `@AutoConfigureAfter(DataSourceAutoConfiguration.class)` | 保证在 `DataSourceAutoConfiguration`（贡献嵌入式 H2）**之后**求值 |
| `@ConditionalOnMissingBean(JdbcOperations.class)` | **只要用户自己定义了同类型 bean，Boot 就不贡献** —— 这是「可覆盖」的实现机制 |
| `@Primary` | 存在多个同类型候选时优先选它 |

> [!note] 开放封闭原则
> Spring Boot 是 **open-closed principle** 的实现：**对扩展开放（你可以贡献特定类型的 bean 插入框架），对修改封闭（不需要重新编译 Spring/Boot）。**

> [!tip] 调试 autoconfiguration 的手段（实战高频）
> 启动时加 **`--Ddebug=true`**（CF manifest 里用环境变量 **`DEBUG: "true"`**）→ Spring Boot 打印 **Debug Report**，列出**所有被评估的 condition 及其是正匹配还是负匹配**，然后直接去对应的 autoconfiguration 类里看原因。

#### Cloud Foundry（p108）

> [!abstract] 为什么必须有 PaaS
> 一次性 beginning：如果上生产很痛苦 → 团队**害怕这个过程并犹豫** → dev 与 prod 之间的 delta 变大 → 每次 push 携带的业务价值更多 → **每次上线风险更高**。
> **去风险的办法：减小批次、提高部署频率。** 生产出错时应以最低成本修好并重新部署。
> 原话：**Deployment is not a business differentiating activity; it adds no value to the process. It should be completely automated. You get velocity through automation.**

> [!note] Cloud Foundry 的层级定位
> Cloud Foundry 是 **PaaS**：它不关注 hard disks / RAM / CPU / Linux 安装 / 安全补丁（那是 IaaS），也不以容器为核心交付物（那是 CaaS），而是**关注 applications 和它们的 services**。运营者面对的只有应用与服务。
> 本书所有示例跑在 **Pivotal Web Services（PWS）**：PCF 的子集，托管在 **AWS East region**；相比本地 PCF 更便宜、更易于上手，由 Pivotal 运维团队维护。

> [!info] 建议复习原书图表：第 109 页 - 图 2-17 The PWS main page / 第 110 页 - 图 2-18 The PWS Console
> **核心结论：登录后的 console 直接可以看到已部署应用的信息 —— PaaS 的最小对象是「应用 + 它绑定的服务」。**

**认证与目标组织/空间（Example 2-16，原样保留）**：

```
➜  cf login
API endpoint: https://api.run.pivotal.io
Email> email@gmail.com
Password>
Authenticating...
OK
Select an org (or press enter to skip):
1. marketing
2. sales
3. back-office
Org> 1
Targeted org back-office
Targeted space development
API endpoint:   https://api.run.pivotal.io (API version: 2.65.0)
User:           email@gmail.com
Org:            back-office 
Space:          development 
```

> [!warning] 易错点 / 原文矛盾标注
> ① 先用 `cf target api.run.pivotal.io` 指定 API 端点再 `cf login`（正文说明），但 Example 2-16 只展示了 `cf login` 后由 CLI 提示选择 org，两者是同一流程的不同呈现。
> ② **原文示例存在不一致**：提示让你在 `1. marketing / 2. sales / 3. back-office` 中选，输入 `1` 却输出 `Targeted org back-office`（按编号应为 marketing）。此处如实标注为原文笔误。
> 层级含义：一个用户可以访问多个 **organization**；一个 org 内可以有多个环境空间（如 development / staging / integration）。

**Example 2-17. 创建 MySQL 服务 → 推送并绑定 → 启动（原样保留）**：

```bash
cf create-service p-mysql 100mb bootcamp-customers-mysql            
cf push -p target/configuration.jar bootcamp-customers \
--random-route --no-start                                          
cf bind-service bootcamp-customers bootcamp-customers-mysql         
cf start bootcamp-customers                                         
```

| 命令 | 说明 |
|---|---|
| `cf create-service p-mysql 100mb bootcamp-customers-mysql` | 从 `p-mysql` 服务的 **100mb plan** 供给一个 MySQL，逻辑名 `bootcamp-customers-mysql`；用 **`cf marketplace`** 可枚举该 CF 实例服务目录里的其他服务 |
| `cf push -p <jar> <app> --random-route --no-start` | 推送产物并分配随机路由（`*.cfapps.io`），**先不启动**（还没数据库） |
| `cf bind-service <app> <service>` | 绑定 → **结果是暴露含有连接信息的环境变量**给应用 |
| `cf start <app>` | 启动应用 |

**Java buildpack 的工作过程（p111-112，必背流程）**：

1. 你 push 的是**应用二进制 .jar**（也可以给 Linux 容器），**不是 VM 也不是容器镜像**。
2. CF 收到 .jar 后判断应用性质（Java / Ruby / .NET …），最终判定为 Java → 交给 **Java buildpack**。
3. **buildpack = 一个装满脚本的目录，按约定好的生命周期被调用**。可指定 URL 覆盖默认 buildpack。各语言均有（Java、.NET、Node.js、Go、Python、Ruby 等）。
4. Java buildpack 识别出这是一个自包含的、可执行 `main(String[] args)` 的应用 → **拉下最新的 OpenJDK**，指定如何运行。
5. 全部配置打包进一个 **Linux 容器**，由 CF scheduler 在集群里部署。**单个 CF 环境可运行数十万个容器。**

> [!note] backing service 自动重映射
> 应用里只有一个 datasource bean 时，**Cloud Foundry 会自动把它重映射到那个已绑定的 MySQL 服务**，覆盖掉默认的嵌入式 H2 DataSource 定义 —— 这就是 Backing Services factor 的运行时兑现。

**Example 2-18. Cloud Foundry manifest.yml（原样保留）**：

```yaml
---
applications:
- name: bootcamp-customers                                      
 buildpack: https://github.com/cloudfoundry/java-buildpack.git 
 instances: 1
 random-route: true
 path: target/spring-configuration.jar                         
 services:
   - bootcamp-customers-mysql                                  
 env:
   DEBUG: "true"
   SPRING_PROFILES_ACTIVE: cloud                               
```

| 字段 | 作用 |
|---|---|
| `name` | 应用的逻辑名 |
| `buildpack` | 指定 buildpack（此处为 Java buildpack 仓库地址） |
| `instances` | 实例数 |
| `random-route` | 分配随机路由 |
| `path` | 要推送的二进制 |
| `services` | 依赖的、已供给的 CF 服务列表 |
| `env: DEBUG: "true"` | 等价于 `--Ddebug=true`：枚举 autoconfiguration 的 conditions |
| `env: SPRING_PROFILES_ACTIVE: cloud` | 等价于 `--Dspring.profiles.active=cloud`；**激活cloud profile 的同时，无 profile 的 bean 也照常启动** |

有了 manifest 之后，只需：

```bash
cf push -f manifest.yml
```

##### Cloud Foundry Java Client（p114-122）

> [!note] 为什么要用 Java client
> CF 本身**易于编程**，提供丰富 API 支持几乎所有操作。更近一步：Spring 与 CF 团队开发了 **Java Cloud Foundry client**，支持 CF 实现中的所有主要组件，并支持与 `cf` CLI 对应的**更高层、更细粒度的业务操作**。
> 它构建在 **Pivotal Reactor 3.0** 之上；Reactor 又支撑 **Spring Framework 5 的 reactive web runtime**。client 快、且几乎**完全非阻塞**。

**Reactive Streams 速查**：

- Reactive Streams initiative：**“asynchronous stream processing with non-blocking back pressure 的标准”**。
- **backpressure**：订阅者可以告知发布者不想再收通知 —— 本质上是**反向推回生产者、节流消费**。
- API 核心：**`org.reactivestreams.Publisher`**（最终产出 0 或多个值），**`Subscriber`** 订阅。
- Reactor 的两个特化：**`Mono<T>`**（产出 1 个值）、**`Flux<T>`**（产出 0..N 个值）。

| Cardinality | Synchronous | Asynchronous |
|---|---|---|
| **One** | `T` | `Future<T>` |
| **Many** | `Collection<T>` | `org.reactivestreams.Publisher<T>` |

> [!tip] Java client 的最佳用途
> 特别适合写在**集成测试**里；当部署逻辑需要的 shell 脚本不再是「微不足道」时，它是作者的「描述复杂系统的最爱方式」之一。CF Java API 能轻易并行处理，这是用 `cf` CLI 很难做到的。

**Example 2-19. 配置 Cloud Foundry Java client（原样保留）**：

```java
package com.example;
import org.cloudfoundry.client.CloudFoundryClient;
import org.cloudfoundry.operations.DefaultCloudFoundryOperations;
import org.cloudfoundry.reactor.ConnectionContext;
import org.cloudfoundry.reactor.DefaultConnectionContext;
import org.cloudfoundry.reactor.TokenProvider;
import org.cloudfoundry.reactor.client.ReactorCloudFoundryClient;
import org.cloudfoundry.reactor.doppler.ReactorDopplerClient;
import org.cloudfoundry.reactor.tokenprovider.PasswordGrantTokenProvider;
import org.cloudfoundry.reactor.uaa.ReactorUaaClient;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
@SpringBootApplication
public class CloudFoundryClientExample {
 public static void main(String[] args) {
  SpringApplication.run(CloudFoundryClientExample.class, args);
 }
 @Bean
 ReactorCloudFoundryClient cloudFoundryClient(
  ConnectionContext connectionContext, TokenProvider tokenProvider) {
  return ReactorCloudFoundryClient.builder()
   .connectionContext(connectionContext).tokenProvider(tokenProvider).build();
 }
 @Bean
 ReactorDopplerClient dopplerClient(ConnectionContext connectionContext,
  TokenProvider tokenProvider) {
  return ReactorDopplerClient.builder().connectionContext(connectionContext)
   .tokenProvider(tokenProvider).build();
 }
 @Bean
 ReactorUaaClient uaaClient(ConnectionContext connectionContext,
  TokenProvider tokenProvider) {
  return ReactorUaaClient.builder().connectionContext(connectionContext)
   .tokenProvider(tokenProvider).build();
 }
 @Bean
 DefaultCloudFoundryOperations cloudFoundryOperations(
  CloudFoundryClient cloudFoundryClient, ReactorDopplerClient dopplerClient,
  ReactorUaaClient uaaClient, @Value("${cf.org}") String organization,
  @Value("${cf.space}") String space) {
  return DefaultCloudFoundryOperations.builder()
   .cloudFoundryClient(cloudFoundryClient).dopplerClient(dopplerClient)
   .uaaClient(uaaClient).organization(organization).space(space).build();
 }
 @Bean
 DefaultConnectionContext connectionContext(@Value("${cf.api}") String apiHost) {
  if (apiHost.contains("://")) {
   apiHost = apiHost.split("://")[1];
  }
  return DefaultConnectionContext.builder().apiHost(apiHost).build();
 }
 @Bean
 PasswordGrantTokenProvider tokenProvider(@Value("${cf.user}") String username,
  @Value("${cf.password}") String password) {
  return PasswordGrantTokenProvider.builder().password(password)
   .username(username).build();
 }
}
```

| 客户端 | 对应 CF 子系统 |
|---|---|
| `ReactorCloudFoundryClient` | **Cloud Foundry REST API** |
| `ReactorDopplerClient` | **Doppler** —— 基于 websocket 的**日志聚合子系统** |
| `ReactorUaaClient` | **UAA** —— CF 的认证与授权子系统 |
| `DefaultCloudFoundryOperations` | 组合上述低层客户端的**粗粒度操作**，**从这里起步** |
| `DefaultConnectionContext` | 描述要 target 的 CF 实例 |
| `PasswordGrantTokenProvider` | 描述认证信息 |

> [!warning] 原文前瞻性说明
> 书中提示：以上配置只是「为后世留档（for posterity）」，**Spring Boot 不久的版本里很可能不再需要手工配置这些 bean**。

**Example 2-20. 列举某 org/space 下所有已部署应用（原样保留）**：

```java
package com.example;
import org.cloudfoundry.operations.CloudFoundryOperations;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;
@Component
class ApplicationListingCommandLineRunner implements CommandLineRunner {
 private final CloudFoundryOperations cf; 
 ApplicationListingCommandLineRunner(CloudFoundryOperations cf) {
  this.cf = cf;
 }
 @Override
 public void run(String... args) throws Exception {
  cf.applications().list().subscribe(System.out::println); 
 }
}
```

**Example 2-21. 用集成测试完成部署的骨架（原样保留）**：

```java
@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = SpringConfigurationIT.Config.class)
public class SpringConfigurationIT {
 @Autowired
 private ApplicationDeployer applicationDeployer;
 @Autowired
 private ServicesDeployer servicesDeployer;
 @Test
 public void deploy() throws Throwable {
  File projectFolder = new File(new File("."), "../spring-configuration");
  File jar = new File(projectFolder, "target/spring-configuration.jar");
  String applicationName = "bootcamp-customers";
  String mysqlSvc = "bootcamp-customers-mysql";
  Map<String, String> env = new HashMap<>();
  env.put("SPRING_PROFILES_ACTIVE", "cloud");
  Duration timeout = Duration.ofMinutes(5);
  servicesDeployer.deployService(applicationName, mysqlSvc, "p-mysql", "100mb")
   .then(
    applicationDeployer.deployApplication(jar, applicationName, env, timeout,
     mysqlSvc)) 
   .block(); 
 }
 @SpringBootApplication
 public static class Config {
  @Bean
  ApplicationDeployer applications(CloudFoundryOperations cf) {
   return new ApplicationDeployer(cf);
  }
  @Bean
  ServicesDeployer services(CloudFoundryOperations cf) {
   return new ServicesDeployer(cf);
  }
 }
}
```

> [!note] 典型的「先供给服务再部署应用」顺序
> ① 部署 backing service（MySQL，plan `100mb`）→ ② 部署应用，**超时 5 分钟** → ③ `.block()` 作为**终止方法**触发整条流（`.block()` 之前什么都不会真正执行）。

**Example 2-22. ServicesDeployer（幂等地“先解绑删除再重建”，原样保留）**：

```java
class ServicesDeployer {
 private final Log log = LogFactory.getLog(getClass());
 private final CloudFoundryOperations cf;
 ServicesDeployer(CloudFoundryOperations cf) {
  this.cf = cf;
 }
 Mono<Void> deployService(String applicationName, String svcInstanceName,
  String svcTypeName, String planName) {
  return cf.services().listInstances().cache()
   .filter(si1 -> si1.getName().equalsIgnoreCase(svcInstanceName)) 
   .transform(unbindAndDelete(applicationName, svcInstanceName)) 
   .thenEmpty(createService(svcInstanceName, svcTypeName, planName)); 
 }
 private Function<Flux<ServiceInstanceSummary>, Publisher<Void>> unbindAndDelete(
  String applicationName, String svcInstanceName) {
  return siFlux -> Flux.concat(
   unbind(applicationName, svcInstanceName, siFlux),
   delete(svcInstanceName, siFlux));
 }
 private Flux<Void> unbind(String applicationName, String svcInstanceName,
  Flux<ServiceInstanceSummary> siFlux) {
  return siFlux.filter(si -> si.getApplications().contains(applicationName))
   .flatMap(
    si -> cf.services().unbind(
     UnbindServiceInstanceRequest.builder().applicationName(applicationName)
      .serviceInstanceName(svcInstanceName).build()));
 }
 private Flux<Void> delete(String svcInstanceName,
  Flux<ServiceInstanceSummary> siFlux) {
  return siFlux.flatMap(si -> cf.services().deleteInstance(
   DeleteServiceInstanceRequest.builder().name(svcInstanceName).build()));
 }
 private Mono<Void> createService(String svcInstanceName, String svcTypeName,
  String planName) {
  return cf.services().createInstance(
   CreateServiceInstanceRequest.builder().serviceName(svcTypeName)
    .planName(planName).serviceInstanceName(svcInstanceName).build());
 }
}
```

关键点：`listInstances().cache()` 让后续订阅者**不会重复发起 REST 调用**；按名字过滤 → 若已绑定则**解绑** → **删除** → **重建**。

**Example 2-23. ApplicationDeployer（原样保留）**：

```java
class ApplicationDeployer {
 private final CloudFoundryOperations cf;
 ApplicationDeployer(CloudFoundryOperations cf) {
  this.cf = cf;
 }
 Mono<Void> deployApplication(File jar, String applicationName,
  Map<String, String> envOg, Duration timeout, String... svcs) {
  return cf.applications().push(pushApp(jar, applicationName))
   .then(bindServices(applicationName, svcs)) 
   .then(setEnvironmentVariables(applicationName, new HashMap<>(envOg)))
   .then(startApplication(applicationName, timeout));
 }
 private PushApplicationRequest pushApp(File jar, String applicationName) {
  return PushApplicationRequest.builder().name(applicationName).noStart(true)
   .randomRoute(true)
   .buildpack("https://github.com/cloudfoundry/java-buildpack.git")
   .application(jar.toPath()).instances(1).build();
 }
 private Mono<Void> bindServices(String applicationName, String[] svcs) {
  return Flux
   .just(svcs)
   .flatMap(
    svc -> {
     BindServiceInstanceRequest request = BindServiceInstanceRequest.builder()
      .applicationName(applicationName).serviceInstanceName(svc).build();
     return cf.services().bind(request);
    }).then();
 }
 private Mono<Void> startApplication(String applicationName, Duration timeout) {
  return cf.applications().start(
   StartApplicationRequest.builder().name(applicationName)
    .stagingTimeout(timeout).startupTimeout(timeout).build());
 }
 private Mono<Void> setEnvironmentVariables(String applicationName,
  Map<String, String> env) {
  return Flux
   .fromIterable(env.entrySet())
   .flatMap(
    kv -> cf.applications().setEnvironmentVariable(
     SetEnvironmentVariableApplicationRequest.builder().name(applicationName)
      .variableName(kv.getKey()).variableValue(kv.getValue()).build())).then();
 }
}
```

| 步骤 | 说明 |
|---|---|
| `push(...noStart(true)...)` | 推 jar + buildpack + `instances(1)`，**故意不启动**（等环境变量与绑定就绪） —— 这一步在用 manifest 时是平台自动处理的 |
| `bindServices` | 绑定服务实例 |
| `setEnvironmentVariables` | 设置环境变量 |
| `startApplication` | 启动，且 **`stagingTimeout` 与 `startupTimeout` 都设为同一个 timeout** |

#### Summary（p123）

> [!question] 自测
> 1. 为什么 `mvnw` 能让 CI 与开发环境构建完全一致？
> 2. Example 2-5 的 inline DataSource 有哪 4 个具体问题？Spring 的 `Assert` 与 JUnit 断言有何不同？
> 3. `@Bean` 方法参数注入的匹配依据是什么？默认 scope 是什么？
> 4. `@ConditionalOnMissingBean` 在 Boot autoconfiguration 中的作用？
> 5. 想看 Spring Boot 为什么没有（或竟然）生效某个自动配置，该加什么开关？
> 6. `cf push` 一个 jar 之后，CF 到最终容器之间发生了什么？
> 7. `Mono` 与 `Flux` 的语义差别？`.block()` 为什么是必需的？

---

### Chapter 3. Twelve-Factor Application Style Configuration（p124）

> [!abstract] 本章主线
> 一句话：**如何把配置外置（externalize application configuration）**。
> 演进路线：`PropertyPlaceholderConfigurer`（2003）→ `@Value` + `Environment`（Spring 3.0/3.1）→ Profiles → **Spring Boot 的属性优先级 + `@ConfigurationProperties`** → **Spring Cloud Config Server（集中、可审计、可加密）** → `@RefreshScope` / Spring Cloud Bus（不重启生效）。

#### The Confusing Conflation of “Configuration”（p125）

> [!warning] 必考：两个「配置」的区分
> 1. **Spring 传统意义上的 configuration**：喂给各种 `ApplicationContext` 实现、**让容器明白 bean 如何装配**的输入（XML → `ClassPathXmlApplicationContext`；Java 配置注解 → `AnnotationConfigApplicationContext`）。
> 2. **本章（Twelve-Factor 意义上的）configuration**：**随环境而变的字面值** —— 密码、端口、主机名、feature flags。它**不是** bean wiring，也不是 Ruby route configuration。

**最好的石蕊测试（litmus test）**：
> **你的应用代码库能否在任意时刻被开源出去，而不会暴露和危及重要凭据？**

#### Support in Spring Framework（p126）

- Spring 从引入 **`PropertyPlaceholderConfigurer`** 起就支持 twelve-factor 风格配置：一旦定义该实例，它会把 XML 配置中的字面量替换为在 `.properties` 文件里解析出的值。
- **该类从 2003 年就有了**。
- **Spring 2.5** 引入 XML namespace 支持（含 property placeholder 解析）：`<context:property-placeholder .../>`。
- 目标：**消除把 magic strings（database locators、credentials、ports 等）硬编码进编译产物**的脆弱性。配置外置后，改配置**无需重新构建代码**。

#### The PropertyPlaceholderConfigurer（p127）

**Example 3-1. 属性文件 `some.properties`**（原样保留）：

```properties
configuration.projectName=Spring Framework
```

**Example 3-2. Spring XML 配置文件**（原样保留）：

```xml
<context:property-placeholder location="classpath:some.properties"/> 
<bean class="classic.Application">
   <property name="configurationProjectName" value="${configuration.projectName}"/>
</bean>
```

> [!note] location 前缀
> `classpath:` 指当前编译单元（`.jar`/`.war` 等）内的文件。Spring 还支持 **`file:`** 与 **`url:`** 等，从而让文件**活在编译单元之外** —— 这正是 Twelve-Factor Config 的要求。

**Example 3-3. 被注入该属性值的 Java 类**（原样保留）：

```java
package classic;
import org.apache.commons.logging.LogFactory;
import org.springframework.context.support.ClassPathXmlApplicationContext;
public class Application {
 public static void main(String[] args) {
  new ClassPathXmlApplicationContext("classic.xml");
 }
 public void setConfigurationProjectName(String pn) {
  LogFactory.getLog(getClass()).info("the configuration project name is " + pn);
 }
}
```

> [!tip] 历史节点
> 以上示例用 XML bean 配置格式。**Spring 3.0 与 3.1** 为使用 Java 配置的开发者带来巨大改进：引入 **`@Value` 注解** 与 **`Environment` 抽象**。

#### The Environment Abstraction and @Value（p129）

| 概念 | 说明 |
|---|---|
| **`Environment` 抽象** | 在**运行中的应用**与**它所处的环境**之间提供一层运行时间接；让应用可以「提问」（例如 “what’s the current platform’s `line.separator`?”）。它表现为**键值 map** |
| **`PropertySource`** | 配置这些键值从哪里读取。默认情况下 Spring 会加载系统环境的键值（如 `line.separator`） |
| **`@PropertySource`** | 告诉 Spring 从某个文件加载配置键（等价于早版 property placeholder 的做法） |
| **`@Value`** | 把环境值注入**构造器、setter、字段**等；值可用 **Spring Expression Language** 或 **property placeholder 语法**计算 —— **前提是要注册 `PropertySourcesPlaceholderConfigurer`** |

**Example 3-4. 注册 `PropertySourcesPlaceholderConfigurer` 的多种注入方式**（原样保留）：

```java
package env;
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.PropertySource;
import org.springframework.context.support.PropertySourcesPlaceholderConfigurer;
import org.springframework.core.env.Environment;
import javax.annotation.PostConstruct;
@Configuration
@PropertySource("some.properties")
public class Application {
 private final Log log = LogFactory.getLog(getClass());
 public static void main(String[] args) throws Throwable {
  new AnnotationConfigApplicationContext(Application.class);
 }
 @Bean
 static PropertySourcesPlaceholderConfigurer pspc() {
  return new PropertySourcesPlaceholderConfigurer();
 }
 @Value("${configuration.projectName}")
 private String fieldValue;
 @Autowired
 Application(@Value("${configuration.projectName}") String pn) {
  log.info("Application constructor: " + pn);
 }
 @Value("${configuration.projectName}")
 void setProjectName(String projectName) {
  log.info("setProjectName: " + projectName);
 }
 @Autowired
 void setEnvironment(Environment env) {
  log.info("setEnvironment: " + env.getProperty("configuration.projectName"));
 }
 @Bean
 InitializingBean both(Environment env,
  @Value("${configuration.projectName}") String projectName) {
  return () -> {
   log.info("@Bean with both dependencies (projectName): " + projectName);
   log.info("@Bean with both dependencies (env): "
    + env.getProperty("configuration.projectName"));
  };
 }
 @PostConstruct
 void afterPropertiesSet() throws Throwable {
  log.info("fieldValue: " + this.fieldValue);
 }
}
```

| 要点 | 说明 |
|---|---|
| `@PropertySource("some.properties")` | 快捷方式，从 `.properties` 文件配一个 `PropertySource` |
| `static PropertySourcesPlaceholderConfigurer pspc()` | **必须是 static bean**：它实现了 **`BeanFactoryPostProcessor`**，必须在 Spring bean 初始化生命周期更早期被调用；**这个细节在用 XML 配置时是看不见的** |
| `@Value` 的合法落点 | ① 字段（**但不要用！会妨碍测试**）② 构造器参数 ③ setter ④ 注入 `Environment` 手动解析 ⑤ **Java 配置 `@Bean` 方法的参数** |

> [!warning] 易错点 ×2
> 1. **`pspc()` 必须是 `static`** —— 忘了 static 就不是 `BeanFactoryPostProcessor` 生效时机，placeholder 解析会失效。
> 2. **不要给字段加 `@Value`**（原文明示 “but don’t! it frustrates testing”）—— 构造器注入可测试性最好。

> [!note] 原文不一致标注
> 第 129 页说 Example 3-1 的属性文件是 `some.properties`，但第 131 页末尾的结论句写作 “This example loads up the values from a file, **simple.properties**”，属原书不一致；两者实为同一示例，本笔记统一记作 `some.properties`。

#### Profiles（p132）

`Environment` 还带来 **profiles**：给一组 bean **打标签（labels）**，用来描述随环境变化的 bean 与 bean graph。

| 规则 | 说明 |
|---|---|
| 可以同时激活**一个或多个** profile | — |
| **没有指定 profile 的 bean 永远被激活** | 无条件生效 |
| **`default` profile 的 bean 只有在没有其他激活 profile 时才激活** | 区别于「无 profile」 |
| 指定方式 | XML 的 `profile` 属性，或用 **`@Profile`** 标注类 / 配置类 / 单个 bean / `@Bean` provider 方法 |

典型用途：**dev profile 用嵌入式 H2 DataSource，prod profile 换成从 JNDI 查找或读 CF 环境变量得到的 PostgreSQL DataSource**。两种情况下你的代码都一样 —— 拿到的是同一个 `javax.sql.DataSource` 类型，**具体用哪个实现由激活的 profile 决定**。

**Example 3-5. 按 profile 加载不同配置文件并贡献不同 bean**（原样保留）：

```java
package profiles;
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.*;
import org.springframework.context.support.PropertySourcesPlaceholderConfigurer;
import org.springframework.core.env.Environment;
import org.springframework.util.StringUtils;
@Configuration
public class Application {
 private Log log = LogFactory.getLog(getClass());
 @Bean
 static PropertySourcesPlaceholderConfigurer pspc() {
  return new PropertySourcesPlaceholderConfigurer();
 }
 @Configuration
 @Profile("prod")
 @PropertySource("some-prod.properties")
 public static class ProdConfiguration {
  @Bean
  InitializingBean init() {
   return () -> LogFactory.getLog(getClass()).info("prod InitializingBean");
  }
 }
 @Configuration
 @Profile({ "default", "dev" })
 @PropertySource("some.properties")
 public static class DefaultConfiguration {
  @Bean
  InitializingBean init() {
   return () -> LogFactory.getLog(getClass()).info("default InitializingBean");
  }
 }
 @Bean
 InitializingBean which(Environment e,
                        @Value("${configuration.projectName}") String projectName) {
  return () -> {
   log.info("activeProfiles: '"
           + StringUtils.arrayToCommaDelimitedString(e.getActiveProfiles()) + "'");
   log.info("configuration.projectName: " + projectName);
  };
 }
 public static void main(String[] args) {
  AnnotationConfigApplicationContext ac = new AnnotationConfigApplicationContext();
  ac.getEnvironment().setActiveProfiles("dev"); 
  ac.register(Application.class);
  ac.refresh();
 }
}
```

> [!note] 编程式激活 profile
> 先 `new AnnotationConfigApplicationContext()` → `getEnvironment().setActiveProfiles("dev")` → `register(...)` → `refresh()`。**顺序关键：必须在 register/refresh 之前设置。**

**总线标记（token）**：Spring 响应 **`spring_profiles_active`** 或 **`spring.profiles.active`** 两种写法。激活途径：

| 途径 | 示例 |
|---|---|
| 环境变量 | `SPRING_PROFILES_ACTIVE` |
| JVM 属性 | `-Dspring.profiles.active=..` |
| Servlet application initialization parameter | web.xml / initializer 参数 |
| 编程式 | `setActiveProfiles(...)` |

#### Bootiful Configuration（p135）

> [!abstract] Boot 的两大改进
> ① **自动从一组众所周知的位置加载属性**（有优先级顺序）；② **提供类型安全的 `@ConfigurationProperties` 绑定**。

**Spring Boot 属性优先级（从高到低，必背）**：

| 序 | 来源 |
|---|---|
| 1 | **Command-line arguments** |
| 2 | **JNDI attributes from `java:comp/env`** |
| 3 | **`System.getProperties()` properties** |
| 4 | **OS environment variables** |
| 5 | External property files on filesystem: `(config/)?application.(yml\|properties)` |
| 6 | Internal property files in archive (config/)?application.(yml\|properties) |
| 7 | `@PropertySource` annotation on configuration classes |
| 8 | Default properties from `SpringApplication.getDefaultProperties()` |

> [!note] 命令行参数覆盖 JNDI，JNDI 覆盖 `System.getProperties()`，以此类推 —— 上表顺序即覆盖顺序。

补充规则：

- 若某 profile 激活，Boot 会自动读入**基于 profile 名**的配置文件，如 `src/main/resources/application-foo.properties`（`foo`  = 当前 profile）。
- **classpath 上有 SnakeYAML** 时，会自动按基本相同约定加载 YAML 文件。

> [!note] YAML 说明（原文引 YAML 规范站点）
> “YAML is a human friendly data serialization standard for all programming languages.”
> YAML 是**层次化**表示：传统 `.properties` 用点号 **`.`** 表示层级，YAML 用**换行 + 多一级缩进**。配置树很深时，避免重复书写公共 root 会更清爽。

**Example 3-6. application.yml**（原样保留）：

```yaml
configuration:
 projectName : Spring Boot
management:
 security:
   enabled: false
```

> [!tip] 松弛绑定 / 归一化
> Boot 让 `-D` 参数和环境变量**都变成可用属性**，并且**做归一化**：
> 环境变量 **`$CONFIGURATION_PROJECTNAME`**、`-Dconfiguration.projectname`、`spring_profiles_active` 这三种写法 → 都能用 **`configuration.projectName`** 这样的键访问。

**`@ConfigurationProperties`：类型安全的配置**（p135-137）

问题：配置值都是字符串，键多了以后，这些键本身会在代码里变成新的 magic strings。

**Example 3-7. 把前缀映射到 POJO**（原样保留）：

```java
package boot;
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.stereotype.Component;
@EnableConfigurationProperties
@SpringBootApplication
public class Application {
 private final Log log = LogFactory.getLog(getClass());
 public static void main(String[] args) {
  SpringApplication.run(Application.class);
 }
 @Autowired
 public Application(ConfigurationProjectProperties cp) {
  log.info("configurationProjectProperties.projectName = "
   + cp.getProjectName());
 }
}
@Component
@ConfigurationProperties("configuration")
class ConfigurationProjectProperties {
 private String projectName; 
 public String getProjectName() {
  return projectName;
 }
 public void setProjectName(String projectName) {
  this.projectName = projectName;
 }
}
```

| 注解 | 作用 |
|---|---|
| `@EnableConfigurationProperties` | 告诉 Spring 把属性映射到带 `@ConfigurationProperties` 的 POJO |
| `@ConfigurationProperties("configuration")` | 该 bean 作为所有以 `configuration.` 开头属性的 **root**，后续 token 映射到对象属性上 |
| 结果 | `configuration.projectName` 的值会落到 `projectName` 字段；**String 键只在唯一一处出现** |

> [!tip] 查看可覆盖的配置键
> 加 **`org.springframework.boot:spring-boot-starter-actuator`** 依赖，访问 **`http://127.0.0.1:8080/configprops`**。
> 该端点会列出**基于运行时 classpath 上类型**所支持的配置属性；加更多 Boot 类型 → 看到更多属性；**你自己 `@ConfigurationProperties` 的 POJO 也会出现在这里**。
> Actuator 端点**默认是锁定的、需要用户名密码**；可通过 `management.security.enabled=false` 临时关闭安全（详见第 13 章）。

#### Centralized, Journaled Configuration with the Spring Cloud Configuration Server（p139）

仅有 Boot 的配置还不够，缺四个常见用例的答案：

| 缺失能力 | 说明 |
|---|---|
| ① 变更需重启 | 配置改了，按现有方式必须重启应用 |
| ② 无 traceability | 无法判断生产上引入了哪些改动，出问题也无法回滚这些改动 |
| ③ 配置分散 | 不直观地知道「改什么该去哪儿改」 |
| ④ 无加解密支持 | 没有开箱即用的 security 加解密 |

#### The Spring Cloud Config Server（p140）

朴素方案：把配置放在单一目录并版本控制（Git/SVN）→ 拿到审计与 journaling 支持；但**解决不了后两个需求**，需要更成熟的东西。

> [!note] Config Server 的定义
> - 它是一个 **REST API**，客户端连上来拉取自己的配置。
> - 它管理一个**版本控制的 configuration 仓库**。
> - 它位于客户端与配置仓库之间，处于**极有利的位置**：既可以在「客户端 → 服务」的通信上加安全，也可以在「服务 → 版本控制仓库」的通信上加安全。
> - Spring Cloud Config 客户端为应用贡献了一个新 scope：**refresh scope**，允许**在不重启应用的情况下重新配置 Spring 组件**。

> [!tip] 运维成本提醒（原书 TIP）
> 像 Spring Cloud Config Server 这样的技术很重要，但**会增加运维开销**。理想情况下该能力应由平台托管并自动化 —— **如果你用 Cloud Foundry，它的服务目录里就有基于 Spring Cloud Config Server 的 Config Server 服务。**

**Example 3-8. 用 `@EnableConfigServer` 搭一个 Config Server**（原样保留）：

```java
package demo;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.config.server.EnableConfigServer;
@SpringBootApplication
@EnableConfigServer
public class Application {
 public static void main(String[] args) {
  SpringApplication.run(Application.class, args);
 }
}
```

依赖：**`org.springframework.cloud : spring-cloud-config-server`**。

**Example 3-9. Config Server 的配置 `src/main/resources/application.yml`**（原样保留）：

```properties
server.port=8888
spring.cloud.config.server.git.uri=\
 https://github.com/cloud-native-java/config-server-configuration-repository 
```

> [!warning] 原文标注
> Example 3-9 标题写的是 `application.yml`，但示例代码是 **`server.port=8888`** 这种 `.properties` 语法。此处如实标注原书示例与文件名不一致；实践中写成 YAML 应为 `server: port: 8888`。

要点：

- `spring.cloud.config.server.git.uri` 指向 Config Server 要用的**工作 Git 仓库**（本地或网络上如 GitHub）。
- **任何合法 Git URI 都可以**；甚至不必是 Git —— 也可用 **Subversion** 或非托管目录（**强烈不建议**）。
- 这里 URI 是硬编码的，但它完全可以从 `-D` 参数、`--` 参数或**环境变量**进来。
- **多个 Spring Boot 应用可访问同一个配置服务**：只要把它起一次，其他服务只需知道去哪儿找它。

#### Spring Cloud Config Clients（p142）

- Spring Boot 应用应通过 **`spring.application.name`** 提供名字（`customer-service` 这种唯一、有用、好记的名字）。
- Spring Cloud 服务会去找 **`src/main/resources/bootstrap.(properties|yml)`** —— 顾名思义用于 **bootstrap** 服务。
- 该文件里 Spring Cloud 寻找：① **服务名**（`spring.application.name`）② **该从哪里拉取配置**（Config Server 位置）。
- **加载顺序**：`bootstrap.properties` **早于**其他属性文件（包括 `application.yml` / `application.properties`）。逻辑上很自然 —— 这个文件告诉 Spring 去哪儿找应用的其余配置。

> [!note] Config Server 的配置匹配规则
> Config Server 管理一个装满 `.properties` / `.yml` 的目录；通过把客户端的 `spring.application.name` 与目录中的配置文件**匹配**来服务配置。
> 因此自称 `foo-service` 的客户端会看到 `foo-service.yml` 或 `foo-service.properties` 里的配置。

**验证服务可用**：浏览器访问 **`http://localhost:8888/SERVICE/master`**（`SERVICE` = 你的 `spring.application.name`）。书中 Git 仓库里只有一个 `configuration-client.properties`，所以用 `configuration-client` 作为 SERVICE。

> [!info] 建议复习原书图表：第 143 页 - 图 3-1 The output of the Spring Cloud Config Server confirming that it sees the configuration in our Git repository
> **核心结论：Config Server 把 Git 里的 `.properties` 翻译成 JSON 输出 —— 配置从此可被 HTTP 消费、可被版本控制、可被审计。**

**Example 3-10. bootstrap.yml**（原样保留）：

```yaml
spring:
 application:
   name: configuration-client
 cloud:
   config:
     uri: ${vcap.services.configuration-service.credentials.uri:http://localhost:8888}
```

> [!note] 这个 URI 写法很关键
> `${vcap.services.configuration-service.credentials.uri:http://localhost:8888}` —— 在 CF 上从 **`vcap.services`**（CF 注入的绑定信息）里取 Config Server 服务实例地址，**取不到就回落到本地 `http://localhost:8888`**。

| 返回内容的构成 |
|---|
| Global 配置 | Config Server 仓库里的 **`application.properties` / `application.yml`** —— 对所有客户端可见 |
| 服务专属配置 | **`configuration-client.(yml|properties)`** |
| 服务 + profile 专属 | 如 **`configuration-client-dev.properties`**（`configuration-client` 是客户端名，`dev` 是 profile 名） |

> [!note] 对 Boot 应用而言，Config Server 里的值**只是又一个 `PropertySource`**，可以用所有常规方式解析：`@Value` 标注的成员，或 `Environment` 抽象。

#### Security（p145）

| 场景 | 做法 |
|---|---|
| Git 仓库受保护（如 HTTP BASIC） | 定义 **`spring.cloud.config.server.git.username`** 与 **`spring.cloud.config.server.git.password`** |
| 保护 Config Server 本身（HTTP BASIC） | 引入 **`org.springframework.boot : spring-boot-starter-security`**，定义 **`security.user.name`** 与 **`security.user.password`**；该 starter 引入 Spring Security，可插入自己的 `UserDetailsService` 覆盖认证方式 |
| Config Client 侧携带凭据 | 编码进 `spring.cloud.config.uri`：**`https://user:secret@host.com`** |

#### Refreshable Configuration（p146）

集中式配置很强大，但**配置变更不会立即被依赖它的 bean 看到**。Spring Cloud 的 **refresh scope**（及便捷的 **`@RefreshScope`** 注解）解决这个问题。

**Example 3-11. Config Server 客户端应用**（原样保留）：

```java
package demo;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.cloud.context.config.annotation.RefreshScope;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
@RestController
@RefreshScope
class ProjectNameRestController {
 private final String projectName;
 @Autowired
 public ProjectNameRestController(
  @Value("${configuration.projectName}") String pn) { 
  this.projectName = pn;
 }
 @RequestMapping("/projectname")
 String projectName() {
  return this.projectName;
 }
}
```

**`@RefreshScope` 的语义（必背）**：

- 它是 Spring Cloud 贡献的一个 **scope**，让任意 bean **就地重建自己**（并重新从配置服务读取配置值）。
- 本例中 `ProjectNameRestController` 会在每次 refresh 事件触发时被**重建**：**生命周期回调被完整走一遍**，`@Value` 与 `@Autowired` 注入被重新建立。
- 底层机制：所有 refresh-scoped bean 在收到 **`RefreshScopeRefreshedEvent`** 类型的 `ApplicationContext` 事件时刷新自己；**默认实现是丢弃整个 bean 并重新创建**。

**Example 3-12. 监听刷新事件的组件**（原样保留）：

```java
package demo;
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.springframework.cloud.context.scope.refresh.RefreshScopeRefreshedEvent;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;
import java.util.concurrent.atomic.AtomicLong;
@Component
public class RefreshCounter {
 private final Log log = LogFactory.getLog(getClass());
 private final AtomicLong counter = new AtomicLong(0); 
 @EventListener
 public void refresh(RefreshScopeRefreshedEvent e) {
  this.log.info("The refresh count is now at: "
   + this.counter.incrementAndGet());
 }
}
```

> [!tip] 实战扩展
> 如果有「不与 Config Server 里的外部值绑定」的可刷新状态，你的组件同样可以监听 `RefreshScopeRefreshedEvent` 自行处理。

**触发刷新的三种方式**：

| 方式 | 命令 / 位置 |
|---|---|
| REST：`/refresh` Actuator 端点（Spring Boot 自动暴露） | **`curl -d{} http://127.0.0.1:8080/refresh`**（Example 3-13） |
| JMX：autoconfigured Spring Boot Actuator JMX refresh 端点（图 3-2，用 jconsole 触发 `refresh` / `refreshAll`） | jconsole |
| **Spring Cloud Bus**：一次刷新多个实例 | `curl -d{} http://127.0.0.1:8080busrefresh`（Example 3-15） |

> [!warning] 易错点（实战高频）
> 1. 改完 Git 里的配置后，**至少要做 `git commit`**。
> 2. 要在「**你想看到配置变化的那个节点**」上调用 REST/JMX 端点，**不是**在配置服务器上调。
> 3. 前两种方式按 **ApplicationContext 逐个生效**：10 个实例想全部刷新就得调 10 次 —— **不可扩展**。

> [!info] 建议复习原书图表：第 148 页 - 图 3-2 Using jconsole to activate the refresh (or refreshAll) Actuator endpoints
> **核心结论：`refresh` 与 `refreshAll` 都能通过 JMX 触发 —— 但两者都只作用于单个 ApplicationContext，规模化必须靠 Spring Cloud Bus。**

#### The Spring Cloud Bus（p149）

- Spring Cloud Bus 把**所有服务**通过一条 **Spring Cloud Stream 驱动的总线**连起来。
- Spring Cloud Stream 通过 **binder abstraction** 支持不同消息技术，已提供 **RabbitMQ、Apache Kafka、Reactor Project** 等实现。
- **强大之处**：向消息总线发**一条**消息，就能让一个（乃至几千个！）微服务刷新自己 —— **不停机**，比逐个重启服务/节点友好得多。
- 依赖：**`org.springframework.cloud : spring-cloud-starter-bus-amqp`**。

**Example 3-14. 指定 RabbitMQ ConnectionFactory**（原样保留）：

```yaml
spring:
 rabbitmq:
   host: my-rmq-host
   port: 5672
   username: user
   password: secret
```

| 要点 | 说明 |
|---|---|
| 默认行为 | Boot 的 RabbitMQ autoconfiguration **默认尝试连接本地 RabbitMQ 实例** |
| 这些配置值 | 会喂给 Spring Boot AMQP autoconfiguration，产出一个 **`ConnectionFactory`** 实例 |
| 多 ConnectionFactory 场景 | 用 **`@BusConnectionFactory`** 限定给 bus 用的那个；其他用于普通业务的用 **`@Primary`** 限定 |
| 放置位置建议 | 集中放在 Config Server 里 —— 这样所有连接配置服务的服务都会连到正确的 RabbitMQ 实例 |

**Example 3-15. 通过 Event Bus 触发刷新**（原样保留）：

```bash
curl -d{} http://127.0.0.1:8080busrefresh
```

> [!warning] 原文笔误标注
> Example 3-15 的命令 **`http://127.0.0.1:8080busrefresh`** 缺少斜杠，正确应为 **`http://127.0.0.1:8080/busrefresh`**（与同页正文 “exposes a different Actuator endpoint, `busrefresh`” 一致）。此处如实标注原书排版遗漏。
> 机制：Spring Cloud Bus client 监听消息，收到后触发 refresh 事件；该 Actuator 端点会向已连接的 RabbitMQ broker 发消息，**使所有连接节点刷新自己**。

#### Summary（p151）

> [!question] 自测
> 1. Twelve-Factor 的 configuration 与 Spring bean configuration 的根本区别？那句 litmus test 怎么说？
> 2. `PropertySourcesPlaceholderConfigurer` 为什么要声明成 `static` bean？
> 3. Spring Boot 8 层属性优先级，从上到下背出来。
> 4. 没有 profile 的 bean 与 `default` profile 的 bean，激活条件有何差异？
> 5. `@ConfigurationProperties` 解决了什么问题？怎么看有哪些 key 可用？
> 6. Config Server 的配置文件匹配规则（global / 服务 / 服务+profile）？
> 7. `@RefreshScope` 的底层事件与默认行为？
> 8. 单实例刷新与批量刷新分别用什么端点？

---

### Chapter 4. Testing（p152）

> [!abstract] 本章主线
> 云原生应用在**每一层**都被优化为「快速反馈」，而**测试就是驱动这个反馈回路的主要手段**。
> 本章两个主题：**① 如何为 Spring Boot 应用设计基本的集成测试**（隔离外部依赖）；**② 如何在微服务架构里做端到端（end-to-end）集成测试**（在类生产的完整测试环境里跨多服务执行）。

> [!note] 三种测试环境的演进原则（p152）
> 1. 集成测试传统做法常需要在一个**共享的集成环境**里跑 → 应用并发共享外部资源（数据库、应用服务器）产生干扰。
> 2. 云原生应用应当被设计成能在**短暂的、与其他应用解耦的（ephemeral & decoupled）环境**里执行集成测试。
> 3. 分三级处理外部依赖：**能 mock 就 mock** → mock 不可行时，**按需供给（provision on-demand）外部后备服务，测完即拆（torn down）**。

> [!warning] 原文乱码标注
> 第 152 页末尾出现抽取乱码：「Th / d t / i / ill / l / ill b h / t / f / d t / d i t g ti」，对应原文应为 “The second topic we will explore will be how to perform end-to-end integration testing…”，见下节开头，含义已按原意承接。

#### The Makeup of a Test（p154）

- 本章假定你已牢固掌握 **JUnit** 与 **Maven**。
- 示例里所有测试都放在 **`src/test/{java,resources}`**；但很多组织会为集成测试**单独建一棵测试源码树**，以区分「需要持续快速跑」的与「低频（或许在每次 check-in 或大重构后）跑」的测试。
- **无论组织方式如何，务必在把一个二进制推进生产的每一步都自动化运行全部测试。**

#### Testing in Spring Boot（p155）

> [!note] 划分标准（这是书里的硬定义）
> - **Integration test** = 测试执行期间**需要访问 Spring application context（`ApplicationContext`）**的测试。
> - **Unit test** = 编写方式使得**不需要 Spring application context** 的测试。

启用测试支持：加 test scope 依赖 **`org.springframework.boot : spring-boot-starter-test`**（用 Initializr 生成工程时**已经自动加好了**）。

**Example 4-1. 「集成测试的 hello world」：断言 ApplicationContext 加载成功**（原样保留）：

```java
package demo;
import org.junit.Assert;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.ApplicationContext;
import org.springframework.test.context.junit4.SpringRunner;
@SpringBootTest
@RunWith(SpringRunner.class)
public class ApplicationContextTests {
 @Autowired
 private ApplicationContext applicationContext;
 @Test
 public void contextLoads() throws Throwable {
  Assert.assertNotNull("the application context should have loaded.",
   this.applicationContext);
 }
}
```

| 注解 | 说明 |
|---|---|
| `@RunWith(SpringRunner.class)` | JUnit 框架专属注解，告诉 JUnit 用哪个 runner 策略；此处用 **Spring TestContext Framework**（Spring Framework 里为 Spring 应用提供通用测试支持的模块） |
| `@SpringBootTest` | 表示这是一个 Spring Boot 测试类；**扫描 `ContextConfiguration`** 以决定如何加载 `ApplicationContext`。**若没有显式指定 ContextConfiguration 类，默认行为是在包根上扫描 `@SpringBootConfiguration` 注解的类** |

> [!tip] SpringRunner vs SpringJUnit4ClassRunner
> **`SpringRunner` 是 Spring Boot 1.4 引入的** —— 相比很多人熟悉的 `SpringJUnit4ClassRunner`，它更好记、且面向 JUnit 5。
> 为什么 `@SpringBootTest` 能找到应用类？因为 **`@SpringBootApplication` 是 stereotype 组合注解，其中嵌套了 `@SpringBootConfiguration`** —— 测试类正是靠它找到要加载的 ApplicationContext 的应用类。

**Example 4-2. 新建 Spring Boot 工程的源码树**（原样保留）：

```
.
├── mvnw
├── mvnw.cmd
├── pom.xml
└── src
   ├── main 
   │   ├── java
   │   │   └── com
   │   │       └── example
   │   │           └── Application.java
   │   └── resources
   │       ├── application.properties
   │       ├── static
   │       └── templates
   └── test 
       └── java
           └── com
               └── example
                   └── ApplicationTests.java
```

> [!warning] 易错点（新人最常踩）
> **两个 source root 下的包结构必须完全一致**（`src/main/java/com/example` 与 `src/test/java/com/example`），否则测试类**扫不到** `Application.java` 上的 `@SpringBootApplication`，ApplicationContext 找不到入口类。

#### Integration Testing（p158）

- 两种风格的差别再强调：**集成测试需要 Spring context** 来测试组件之间的集成；**单元测试测单个组件、不依赖任何 Spring 库**。
- **Boot 的 autoconfiguration 会让写测试变难**：很难隔离「从一个环境到另一个环境发生变化的东西」。
- **Dev/Prod parity 规则在 Boot 里可以被「适度弯曲」**：因为 autoconfiguration 允许我们**把外部依赖换成 mock 依赖**。（当然，在与生产完全一致的环境里测端到端行为依然有一席之地 —— 见第 15 章。）

#### Test Slices（p159）

> [!note] 问题背景
> **Spring Boot 1.4 之前**，集成测试基本都要**加载整应用上下文**才能跑 —— 这是 autoconfiguration 的一个笨重副作用，因为**并非所有集成测试都需要完整 ApplicationContext**。
> 举例：只想测 Java 对象与 JSON 的序列化/反序列化 —— 完全没必要加载 Spring MVC 或 Spring Data JPA 的 autoconfiguration。**测 JSON 序列化真的需要一个 servlet 容器吗？（不需要。）**

**test slice** = **Spring Boot 1.4+ 支持的「选择性激活若干层 autoconfiguration 切片」**。

| test slice 的收益 |
|---|
| 只为需要的层加载 autoconfiguration，测试更快 |
| 可以干净地**替换 starter 项目**（如 Spring Data JPA → Spring Data MongoDB），而**不影响与该 Spring Data 无关的集成测试** |
| 1.4 还增加了**一等支持**：用注解声明式地 mock 协作组件 |

#### Mocking in Tests（p160）

- Mock 的本质：用模拟对象**替换模块的协作组件**，以便**以受控方式隔离被测部分**。若某个服务模块要调用外部微服务，就塞一个该后备服务的 fake 实现 —— 于是它变成**不变量（invariant）**，唯一变量是被测组件及其与该 mock 的交互。
- Spring Boot 里 mock 是一个 nuance 话题：**mock 在集成测试里与在单元测试里一样有用**。
- 可以**只 mock 测试类 ApplicationContext 中被选中的组件**，从而在仍能测试协作组件之间集成的同时，把 **应用边界上的对象 mock 掉**。
- **区分标准仍然是：到底用没用 Spring context。**（这句是统一团队沟通口径的关键。）

**`@MockBean`**：指示 Spring 在 application context 里**提供一个 bean 的 mock**，并**有效地静音（mute）原来那个真实 bean 的定义**。它为 context 中的 bean 创建一个 **Mockito mock**。

**Example 4-3. 用 `@MockBean` mock UserService 与 AccountRepository**（原样保留）：

```java
package demo.account;
import demo.user.User;
import demo.user.UserService;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.test.context.junit4.SpringRunner;
import java.util.Collections;
import java.util.List;
import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.BDDMockito.given;
@RunWith(SpringRunner.class)
public class AccountServiceTests {
 @MockBean
 private UserService userService;
 @MockBean
 private AccountRepository accountRepository;
 private AccountService accountService;
 @Before
 public void before() {
  accountService = new AccountService(accountRepository, userService); 
 }
 @Test
 public void getUserAccountsReturnsSingleAccount() throws Exception {
  given(this.accountRepository.findAccountsByUsername("user")).willReturn(
   Collections
    .singletonList(new Account("user", new AccountNumber("123456789")))); 
  given(this.userService.getAuthenticatedUser()).willReturn(
   new User(0L, "user", "John", "Doe")); 
  List<Account> actual = accountService.getUserAccounts();
  assertThat(actual).size().isEqualTo(1);
  assertThat(actual.get(0).getUsername()).isEqualTo("user");
  assertThat(actual.get(0).getAccountNumber()).isEqualTo(
   new AccountNumber("123456789"));
 }
}
```

> [!warning] 原文标注 / 术语精确性
> 书中旁注说 Example 4-3 的类上标注 `@RunWith(SpringRunner.class)` 的含义是「**indicating that no `ApplicationContext` will be loaded during test execution**」——这一表述与「用了 `SpringRunner` 就会走 TestContext Framework」的一般认知相冲突：本例之所以**不加载** context，是因为**类上没有 `@SpringBootTest`/`Configuration`**，`@MockBean` 在此退化为「用 Mockito 创建 mock 对象」的效果。此处如实标注原文的这一含混之处。

流程要点：

| 步骤 | 说明 |
|---|---|
| `@MockBean UserService/AccountRepository` | 创建 Mockito mock |
| `new AccountService(accountRepository, userService)` | **用 mock 作为参数手工 new 被测组件** → 因此在 mock 掉远程 HTTP 调用的前提下，成功把 `AccountService` 的功能从协作依赖中隔离出来 |
| `given(...).willReturn(...)` | 定义桩：① `findAccountsByUsername("user")` 返回一个 Account 列表 ② `getAuthenticatedUser()` 返回一个 `User` |
| `assertThat(...)` | AssertJ 断言（`.size().isEqualTo(1)` 等） |

**Example 4-4. 被测组件 `AccountService`**（原样保留）：

```java
package demo.account;
import demo.user.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.util.Collections;
import java.util.List;
import java.util.Optional;
@Service
public class AccountService {
 private final AccountRepository accountRepository;
 private final UserService userService; 
 @Autowired
 public AccountService(AccountRepository ar, UserService us) { 
  this.accountRepository = ar;
  this.userService = us;
 }
 public List<Account> getUserAccounts() {
  return Optional.ofNullable(userService.getAuthenticatedUser())
   .map(u -> accountRepository.findAccountsByUsername(u.getUsername()))
   .orElse(Collections.emptyList());
 }
}
```

> [!warning] 强烈建议（原文加粗语义）
> **`AccountService` 用的是构造器注入。虽然也可以用字段注入，但那会妨碍我们理解「构造一个有效对象所需的前置条件」。永远优先使用构造器注入而不是字段注入 —— 这在一般情况下是好主意，在测试场景下更是全新维度的必要性。**

**Example 4-5. `UserService` 通过 HTTP 调远程微服务**（原样保留）：

```java
package demo.user;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpHeaders;
import org.springframework.http.RequestEntity;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;
import java.net.URI;
import static org.springframework.http.MediaType.APPLICATION_JSON_VALUE;
import static org.springframework.http.RequestEntity.get;
@Service
public class UserService {
 private final String serviceHost;
 private final RestTemplate restTemplate;
 @Autowired
 public UserService(RestTemplate restTemplate,
  @Value("${user-service.host:user-service}") String sh) {
  this.serviceHost = sh;
  this.restTemplate = restTemplate;
 }
 public User getAuthenticatedUser() {
  URI url = URI.create(String.format("http://%s/uaav1me", serviceHost));
  RequestEntity<Void> request = get(url).header(HttpHeaders.CONTENT_TYPE,
   APPLICATION_JSON_VALUE).build();
  return restTemplate.exchange(request, User.class).getBody(); 
 }
}
```

> [!note] 为什么必须 mock 它
> `getAuthenticatedUser()` 会向 `http://<serviceHost>` 发起**远程 HTTP 调用**；在 build/test 环境里该远程资源**可能不可用**。如果不用 stub 替换，测试就依赖网络与另一个服务。

> [!tip] `@MockBean` 在集成测试里的典型用法
> 要测一个依赖多个会发 HTTP 调用的协作组件的 Spring MVC 控制器时（微服务里最常见的集成测试场景），必须有 web 环境 → 必须有 `ApplicationContext`；但我们**只想 mock 那些调用远程应用的服务**。
> **在 web 应用的边界处 mock 对象 → 把被测组件与远程 web 服务依赖隔离 → 可以在不跨出 JVM 边界的前提下集成测试模块间通信。**

#### Working with the Servlet Container in @SpringBootTest（p166）

> [!note] 部署形态的判断
> 传统上需要 servlet 容器时，我们把 Spring MVC 应用编译成 **`.war`** 并部署到 running application server。
> **今天（Spring Boot）推荐 embedded `.jar` 部署。** 多数 Boot 应用都需要 servlet 容器 —— **哪怕只是为了通过 HTTP 端点暴露 health metrics**。

**表 4-1. `@SpringBootTest` 的 `webEnvironment` 属性**：

| Option | Description |
|---|---|
| **MOCK** | Loads a `WebApplicationContext` and provides a **mock** servlet environment. |
| **DEFINED_PORT** | Loads an `EmbeddedWebApplicationContext` and provides a **real** servlet environment on a **defined port**. |
| **RANDOM_PORT** | Loads an `EmbeddedWebApplicationContext` and provides a **real** servlet environment on a **random port**. |
| **NONE** | Loads an `ApplicationContext` using `SpringApplication` but **does not provide any servlet environment**（mock 或 real 都没有）。 |

> [!warning] 权衡点
> 本质上这是在**延迟反馈多久**上做决策：**结果的信心 vs 迭代速度**的权衡。
> 多数情况下 **full-blown servlet environment 是过度设计**：**每个测试类**都要重新加载 servlet 容器；单个容器启动时间因环境而异，但**累积起来会让集成测试的总执行时间不必要地长**。在持续交付与微服务的世界里，**构建时间很容易成为限制约束**。

#### Slices（p168）

##### @JsonTest（p168）

只测试 JSON 序列化/反序列化时激活的那部分配置。

**Example 4-6. 用 `@JsonTest` 测 User 的序列化/反序列化**（原样保留）：

```java
package demo.user;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.json.JsonTest;
import org.springframework.boot.test.json.JacksonTester;
import org.springframework.test.context.junit4.SpringRunner;
import static org.assertj.core.api.Assertions.assertThat;
@RunWith(SpringRunner.class)
@JsonTest
public class UserTests {
 private User user;
 @Autowired
 private JacksonTester<User> json;
 @Before
 public void setUp() throws Exception {
  User user = new User("user", "Jack", "Frost", "jfrost@example.com");
  user.setId(0L);
  user.setCreatedAt(12345L);
  user.setLastModified(12346L);
  this.user = user;
 }
 @Test
 public void deserializeJson() throws Exception {
  String content = "{\"username\": \"user\", \"firstName\": \"Jack\", "
   + "\"lastName\": \"Frost\", \"email\": \"jfrost@example.com\"}";
  assertThat(this.json.parse(content)).isEqualTo(
   new User("user", "Jack", "Frost", "jfrost@example.com"));
  assertThat(this.json.parseObject(content).getUsername()).isEqualTo("user");
 }
 @Test
 public void serializeJson() throws Exception {
  assertThat(this.json.write(user)).isEqualTo("user.json");
  assertThat(this.json.write(user)).isEqualToJson("user.json");
  assertThat(this.json.write(user)).hasJsonPathStringValue("@.username");
  assertJsonPropertyEquals("@.username", "user");
  assertJsonPropertyEquals("@.firstName", "Jack");
  assertJsonPropertyEquals("@.lastName", "Frost");
  assertJsonPropertyEquals("@.email", "jfrost@example.com");
 }
 private void assertJsonPropertyEquals(String key, String value)
  throws java.io.IOException {
  assertThat(this.json.write(user)).extractingJsonPathStringValue(key)
   .isEqualTo(value);
 }
}
```

| 要点 | 说明 |
|---|---|
| `JacksonTester<User>` | 由 Jackson 支撑的 **AssertJ-based JSON tester** |
| `deserializeJson` | 直接把**硬编码 JSON 字符串**写进测试体（原文称为 “clunky, hardcoded JSON strings”） |
| `serializeJson` | **推荐方式**：引用 classpath 上的 **`user.json`** 资源作为期望值；`.json` 文件放在 **`src/main/resources` 下、镜像测试类包名**的目录结构里（Example 4-7） |
| 好处 | 期望结果属性很多时，用 JSON 文件比对能**大幅清理测试方法体** |

**Example 4-7. 测试源码根结构**（原样保留）：

```
├── ./src/test
|
├── java
│   └── demo
│       └── user
│           ├── UserControllerTest.java
│           ├── UserRepositoryTest.java
│           └── UserTests.java
└── resources
   ├── data-h2.sql
   └── demo
       └── user
           └── user.json *
```

**Example 4-8. `user.json` 的内容**（原样保留）：

```json
{
 "username": "user",
 "firstName": "Jack",
 "lastName": "Frost",
 "email": "jfrost@example.com",
 "createdAt": 12345,
 "lastModified": 12346,
 "id": 0
}
```

> [!warning] 原文路径标注
> 正文说 “The `.json` files live in a directory structure in **`src/main/resources`** that mirrors the package of the test class”，但 Example 4-7 的树展示的是 **`src/test/resources/demo/user/user.json`**。两处不一致：按工程惯例测试资源应在 `src/test/resources`；此处如实标注原书正文可能为笔误。

##### @WebMvcTest（p170）

`@WebMvcTest` 用于**测试单个 Spring MVC 控制器**：自动配置测试控制器方法交互所需的 Spring MVC 基础设施。

**Example 4-9. 用 `@WebMvcTest` 测 Spring MVC 控制器**（原样保留）：

```java
package demo.account;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.test.web.servlet.MockMvc;
import java.util.Collections;
import static org.mockito.BDDMockito.given;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
@RunWith(SpringRunner.class)
@WebMvcTest(AccountController.class)
public class AccountControllerTest {
 @Autowired
 private MockMvc mvc; 
 @MockBean
 private AccountService accountService; 
 @Test
 public void getUserAccountsShouldReturnAccounts() throws Exception {
  String content = "[{\"username\": \"user\", \"accountNumber\": \"123456789\"}]";
  given(this.accountService.getUserAccounts()).willReturn(
   Collections.singletonList(new Account("user", "123456789")));
  this.mvc.perform(get("v1accounts").accept(MediaType.APPLICATION_JSON))
   .andExpect(status().isOk()).andExpect(content().json(content));
 }
}
```

| 要点 | 说明 |
|---|---|
| `@WebMvcTest(AccountController.class)` | 只加载该控制器所需切片 |
| `@Autowired MockMvc mvc` | mock 的 MVC 客户端，用于向 Spring MVC 发 HTTP 请求 |
| `@MockBean AccountService` | mock 掉会做远程调用的服务层 |
| `get("v1accounts")` | 原文如此写成相对路径（实践中通常写作 `/v1accounts`），此处按原文保留 |

> [!note] MockMvc 的本质（重要）
> `MockMvc` 来自 **Spring MVC Test Framework**。如本例配置的那样，它会**架起全部 Spring MVC 机制 —— 除了一个真正的 servlet 容器**，并把请求从客户端路由到控制器本身；控制器生成响应回传客户端。
> **几乎就像真的在跨网络调用一个服务，只除了一点：这里没有 HTTP service —— 从来不会有什么东西起来并在 `ServerSocket` 上开始服务请求。**

##### @DataJpaTest（p172）

- **Spring Data 1.4** 起提供的新测试注解，用于使用 Spring Data JPA 的项目。
- Spring Data JPA **自带嵌入式内存数据库支持**用于测试。（第 9 章会讲如何配不同 profile 在 MySQL 与 H2 之间运行时切换。）

**Example 4-10. 用 `@DataJpaTest` 测 Spring Data JPA repository**（原样保留）：

```java
package demo.account;
import demo.customer.CustomerRepository;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;
import org.springframework.test.context.junit4.SpringRunner;
import java.util.List;
import static org.assertj.core.api.Assertions.assertThat;
@RunWith(SpringRunner.class)
@DataJpaTest
public class AccountRepositoryTest {
 private static final AccountNumber ACCOUNT_NUMBER = new AccountNumber(
  "098765432");
 @Autowired
 private AccountRepository accountRepository; 
 @Autowired
 private TestEntityManager entityManager; 
 @Test
 public void findUserAccountsShouldReturnAccounts() throws Exception {
  this.entityManager.persist(new Account("jack", ACCOUNT_NUMBER)); 
  List<Account> account = this.accountRepository.findAccountsByUsername("jack");
  assertThat(account).size().isEqualTo(1);
  Account actual = account.get(0);
  assertThat(actual.getAccountNumber()).isEqualTo(ACCOUNT_NUMBER);
  assertThat(actual.getUsername()).isEqualTo("jack");
 }
 @Test
 public void findAccountShouldReturnAccount() throws Exception {
  this.entityManager.persist(new Account("jill", ACCOUNT_NUMBER));
  Account account = this.accountRepository
   .findAccountByAccountNumber(ACCOUNT_NUMBER);
  assertThat(account).isNotNull();
  assertThat(account.getAccountNumber()).isEqualTo(ACCOUNT_NUMBER);
 }
 @Test
 public void findAccountShouldReturnNull() throws Exception {
  this.entityManager.persist(new Account("jack", ACCOUNT_NUMBER));
  Account account = this.accountRepository
   .findAccountByAccountNumber(new AccountNumber("000000000"));
  assertThat(account).isNull();
 }
}
```

| 要点 | 说明 |
|---|---|
| `@DataJpaTest` | **只激活**执行 Spring Data JPA repository 测试所需的 autoconfiguration 类 |
| `TestEntityManager` | Spring Boot 提供的便利类：支持真正的 JPA `EntityManager` 的一个**有用子集**，外加一些简化测试中常用 idiom 的工具方法 |
| 为什么用它 | 允许你**直接与底层数据存储交互来持久化对象，而不必经过 repository** —— 这里用它持久化 `Account` 实体作为期望结果的数据准备 |

> [!warning] 注意三个测试用例的语义差别
> `findUserAccountsShouldReturnAccounts`（有匹配结果）→ `findAccountShouldReturnAccount`（按账号查到）→ `findAccountShouldReturnNull`（**断言查不到时应为 `null`**）。**空值路径必须显式测。**

##### @RestClientTest（p174）

`@RestClientTest` 用于测试 Spring 的 **`RestTemplate`** 及其与 REST 服务的交互。

**Example 4-11. 用 `@RestClientTest` mock RestTemplate 的应答**（原样保留）：

```java
package demo.user;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
//@formatter:off
import org.springframework.boot.test.autoconfigure.web.client.AutoConfigureWebClient;
import org.springframework.boot.test.autoconfigure.web.client.RestClientTest;
//@formatter:on
import org.springframework.core.io.ClassPathResource;
import org.springframework.http.MediaType;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.test.web.client.MockRestServiceServer;
import static org.assertj.core.api.Assertions.assertThat;
//@formatter:off
import static org.springframework.test.web.client.match
       .MockRestRequestMatchers.requestTo;
import static org.springframework.test.web.client.response
       .MockRestResponseCreators.withSuccess;
//@formatter:on
@RunWith(SpringRunner.class)
@RestClientTest({ UserService.class })
@AutoConfigureWebClient(registerRestTemplate = true)
public class UserServiceTests {
 @Value("${user-service.host:user-service}")
 private String serviceHost;
 @Autowired
 private UserService userService;
 @Autowired
 private MockRestServiceServer server;
 @Test
 public void getAuthenticatedUserShouldReturnUser() {
  this.server.expect(
   requestTo(String.format("http://%s/uaav1me", serviceHost))).andRespond(
   withSuccess(new ClassPathResource("user.json", getClass()),
    MediaType.APPLICATION_JSON)); 
  User user = userService.getAuthenticatedUser();
  assertThat(user.getUsername()).isEqualTo("user");
  assertThat(user.getFirstName()).isEqualTo("John");
  assertThat(user.getLastName()).isEqualTo("Doe");
  assertThat(user.getCreatedAt()).isEqualTo(12345);
  assertThat(user.getLastModified()).isEqualTo(12346);
  assertThat(user.getId()).isEqualTo(0L);
 }
}
```

| 要点 | 说明 |
|---|---|
| `@RestClientTest({UserService.class})` | 指定被测类是 `UserService` |
| `@AutoConfigureWebClient(registerRestTemplate = true)` | 要求在该 autoconfigured test slice 的 context 里**注册一个 `RestTemplate`** |
| `MockRestServiceServer server` | 用 `server.expect(requestTo(url)).andRespond(withSuccess(...))` 定义期望请求并返回 classpath 上的 **`user.json`** |
| 效果 | 任何匹配该期望的 `RestTemplate` 调用**不再真的发 HTTP**，而是返回本地文件内容 → **把外部服务的 HTTP 响应 mock 掉**，从而**只针对被测系统的相关部分** |

> [!question] 承上启下
> 但这只是在**单元/切片测试**里 mock。如何在**集成测试**里 mock 一个远程 HTTP 服务的真实行为？答案就是下一节的 **Consumer-Driven Contract Testing** —— **下载其他服务发布的 stubs** 来 mock 服务行为。

#### End-to-End Testing（p176）

- **目的**：确保分布式应用的可发布组件变更时**不会破坏消费者**。
- 微服务架构是许多服务的组合，每个应用可能连接多个服务，构成一种 **ensemble of organized chaos** —— 需要**成熟的测试策略**。
- **与集成测试的区别**：端到端测试聚焦于**从用户视角验证业务功能**，而非组件间的技术集成。
- **做法**：把用户为完成某个业务动作（如注册新账号）产生的**每个事件**盘点出来 → 转成端到端测试。多数情况下 **UI 是这些活动的导管**，事件由 UI 生成并调用后端 API 完成工作流。

> [!note] 跨多个微服务的端到端工作流
> 编排一个触及不同微服务的业务特性时，**管理状态（managing state）成为重要考量**。

#### Testing Distributed Systems（p177）

> [!abstract] 从图灵机讲到这里，是为了说清「状态」
> 谈到 consistency，通常就是在谈 **state**。在分布式系统里开发，必须**确切知道状态如何跨越架构被共享与复制**。

**图灵机（原文推崇的最经典 state 解释）**：

- 出处：**Alan Turing**，《**On computable numbers, with an application to the Entscheidungsproblem**》，London Mathematical Society, **1937**。
- 机器构成：一条**无界的、向两个方向延伸的符号方格带**；一次只扫描一个符号，可左右滚动；还有一个**状态表**，把符号映射到条件，指示下一步做什么。
- 例子：初始状态 A，扫到符号 `0` → 查 A 的指令 → 写 `1` → **状态从 A 切到 B**；在 B 状态下同样扫到 `0` 也写 `1`，但这次**向左移动**。
- **本质**：通过**在会反应输入、会根据输入改变的指令之间切换**来编程行为。

**现代应用里的状态**：数据库记录上的一个 **status 字段**（表的一列）。

**表 4-2. User records containing a status field**：

| first_name | last_name | email | status |
|---|---|---|---|
| Bob | Dylan | bdylan@example.com | **PENDING** |
| Taylor | Swift | tswift@info.com | **CONFIRMED** |
| Tracy | Chapman | tchapman@test.com | **ARCHIVED** |
| Bruno | Mars | bmars@example.com | **INACTIVE** |

行为随 status 变化：`PENDING` → 用户须先确认邮箱才能登录；确认后变 `CONFIRMED` → 可登录并使用其他功能；`ARCHIVED` / `INACTIVE` → 视应用需求可能无法登录。这是实现用户认证的应用里常见工作流。

> [!warning] 分布式带来的根因问题（必背）
> 把单体拆成很多服务后，**网络分区会把那些本可在「单个事务」上下文中管理数据的工作流一刀两断**。
> 核心问题：**state 必须跨多台机器被全局地观察，依靠网络交换的信息来传递状态。**
> - 单体 + 单库：状态可在多个数据库实例之间**一致地复制** → 高可用，可扩展。
> - 分散状态的下场问题：**“how do we make sure that whenever we read a replicated record from a pool of machines, it is consistent with the state of a record stored on other machines in the pool?”**
> - 单机/单进程内很简单：内存里只有**单一地址**引用数据；一个线程加锁改状态，其他线程会观察到锁。有单一信息来源就能被全局访问而不失一致。
> - 一旦状态跨机器复制：**所有副本必须一起更新、一起读取**；只要有一个副本不同 → **记录状态不一致** → **应用行为会在不同分区上 flip-flop（来回翻转）**。

> [!note] 关键结论（第 12 章的伏笔）
> 跨微服务边界共享状态时，**我们最多只能指望 eventual consistency（最终一致性）**。
> **关键是设计测试条件，确保状态永远「最终一致」** —— 不必同一瞬间一致，但**必须在无需人工干预的情况下最终一致**。
> **经验法则：不要在需要强一致性的地方跨微服务共享状态 —— 这条规则用来判断何时应当避免分布式事务。**

> [!warning] 集成环境的成本
> 做跨应用集成测试，通常需要在一个 **bootstrapped 的完整端到端集成环境**里跑，镜像生产部署模型。**仅为集成测试单个微服务而 bootstrap 一套完整端到端环境的时间成本高得令人难以下咽。**
> 诉求：让开发者**尽可能快**地带着许多微服务依赖执行集成测试 → **更紧的反馈回路** + **更少占用共享构建环境的资源竞争**。答案：**Consumer-Driven Contract Testing**。

#### ConsumerDriven Contract Testing（p181）

| 事实 | 内容 |
|---|---|
| 首创 | **Ian Robinson，2006** |
| 出处 | 原发表于 **Martin Fowler 网站**的文章：“**ConsumerDriven Contracts: A Service Evolution Pattern**”（2006），谈 SOA 中通过 consumer-driven contracts 实现服务演进 |
| 演变 | 后续数年，其实践与模式被改造成**测试微服务之间期望**的手段 |

**核心前提**：允许微服务架构里的 **producer 与 consumer 以 (consumer-driven) contract 的形式发布（并基于其构建）stubs**。契约描述**服务的调用接口**。

| 规则 | 说明 |
|---|---|
| **运行时** | 微服务之间**不共享库（no sharing of libraries at runtime）** |
| 例外 | 存在循环依赖时，服务可以在**集成测试期间**互相共享库 |
| producer 侧 | 先**定义一个契约 + 使用该契约的集成测试**，然后据此**发布 stubs** |
| consumer 侧 | 从**共享位置**（如 artifact repository）**下载 producer 的版本化 stubs** 来 mock producer |
| 边界 | producer 共享的是**由契约定义生成的 stubs**，**不共享 type 或 client library** |
| 意图 | **CDC-T 致力于隐藏 producer API 的实现细节** |

#### Spring Cloud Contract（p182）

Spring portfolio 里的开源项目，提供一个 consumer-driven contract 变体的框架组件。支持**发布、模拟（simulate）、用 stubs mock 远程服务**；常用于集成测试 **REST API** 与**微服务间的消息交换**（本书没详述消息，但明确提到 Spring Cloud Contract **也支持 messaging-based endpoints**）。

**示例系统：两个微服务**

| 服务 | 职责 |
|---|---|
| **Account Microservice** | 维护属于某个用户的账户集合 |
| **User Microservice** | 用户记录的仓库 + 处理认证 |

集成逻辑：Account Microservice 要取当前登录网站的用户的账户 → 联系 User Microservice 从 HTTP 请求的 session 里取已认证用户名 → 用该 username 在 Account Microservice 取账户。

> [!info] 建议复习原书图表：第 183 页 - 图 4-1 The Account Service is a consumer of the User Service
> **核心结论：Account Service 是 consumer，User Service 是 producer；契约由 producer 发布、consumer 下载，方向不可颠倒。**

**Example 4-12. User Microservice 的源码目录**（原样保留）：

```
.
├── ./src/main
│   ├── java
│   │   └── demo
│   │       ├── UserApplication.java
│   │       ├── config
│   │       │   └── JpaConfiguration.java
│   │       ├── data
│   │       │   └── BaseEntity.java
│   │       └── user
│   │           ├── AuthService.java
│   │           ├── User.java
│   │           ├── UserController.java
│   │           ├── UserRepository.java
│   │           └── UserService.java
│   └── resources
│       ├── application.yml
│       ├── bootstrap.yml
│       ├── data-e2e.sql
│       ├── data-mysql.sql
│       └── schema-mysql.sql
└── ./src/main/test
   └── ...
```

业务链路：`AuthService` 取 session 中已认证用户的信息 → 返回 ID → `UserService` 用该 ID 作 key 在 `UserRepository` 查用户详情。

**Example 4-13. UserService 按 Principal 查用户**（原样保留）：

```java
package demo.user;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.security.Principal;
import java.util.Optional;
@Service
public class UserService {
 private final UserRepository userRepository;
 @Autowired
 public UserService(UserRepository userRepository) {
  this.userRepository = userRepository;
 }
 public User getUserByPrincipal(Principal principal) {
  return Optional.ofNullable(principal)
   .map(p -> userRepository.findUserByUsername(p.getName())).orElse(null);
 }
}
```

> [!tip] 示例的诚实说明（原文 TIP）
> 这个例子「semi-realistic」：它演示了微服务实现用户级安全的常见工作流，但**并没有实现 authentication provider** —— `AuthService` 里只有一个返回空实现 `java.security.Principal` 的 dummy 方法。**真实应用里你应该把大部分工作交给 Spring Security。**

**Example 4-14. UserController 提供 REST API**（原样保留）：

```java
package demo.user;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import java.security.Principal;
import java.util.Optional;
@RestController
@RequestMapping(path = "uaav1")
public class UserController {
 private UserService userService;
 private AuthService authService;
 @Autowired
 public UserController(UserService userService, AuthService authService) {
  this.userService = userService;
  this.authService = authService;
 }
 @RequestMapping(path = "/me")
 public ResponseEntity<User> me(Principal principal) throws Exception {
  return Optional.ofNullable(authService.getAuthenticatedUser(principal)) 
   .map(p -> ResponseEntity.ok().body(userService.getUserByPrincipal(p))) 
   .orElse(new ResponseEntity<User>(HttpStatus.UNAUTHORIZED)); 
 }
}
```

- `@RequestMapping(path = "uaav1")` + `@RequestMapping(path = "/me")` → 合成路径 **`/uaav1me`**。
- 三步：① 从 `AuthService` 取 Principal；② 非 null 则查 `UserService` 得到 User；③ null 则返回 **HTTP UNAUTHORIZED**。

**要发布的契约目标**：针对映射到 `/uaav1me` 的 `UserController` 方法定义一个 consumer-driven contract test；用 Spring Cloud Contract 发布 User Microservice REST API 的**规格（specification）**，规格作为 **Maven artifact** 发布，其他微服务可以拉取它，**起一个模拟 User Microservice 被测行为的 web server**。

> [!note] 为什么这招强
> User Microservice **只会发布一个「通过了 UserController 全部单元测试」的规格**；于是所有 consumer **都能在测试执行期对一个被 mock 的 web server 做集成测试 —— 就像是在跟真的一样！**

**Example 4-15. User Microservice 的测试源码根**（原样保留）：

```
.
├── ./src/main/test/java
│   └── demo
│       ├── UserServiceBase.java
│       └── user
│           ├── UserControllerTest.java
│           ├── UserRepositoryTest.java
│           └── UserTests.java
└── resources
   ├── contracts
   │   └── shouldReturnUser.groovy *
   ├── data-h2.sql
   └── demo
       └── user
           └── user.json
```

**stub definition 的规则**：

- 用于描述 consumer-driven test 中被 mock 的（远程）服务行为；这些行为称为 **expectations** —— 由服务 producer 关于「暴露给 consumer 的 REST API 方法被测行为」设定的期望。
- **每个 stub definition 文件覆盖 Controller 类的一个方法**（因为 `UserController` 只有一个方法，所以项目里只有一个文件 `shouldReturnUser.groovy`）。
- 用 **Spring Cloud Contract Groovy-language DSL** 编写；默认位于测试源码根的 resource 目录（书中表述为 `src/main/test/java/resources`）。

**Example 4-16. shouldReturnUser.groovy**（原样保留）：

```groovy
package contracts
org.springframework.cloud.contract.spec.Contract.make {
   request {
       method 'GET'
       url '/uaa/v1/me'
       headers {
           header('Content-Type': consumer(regex('application/*json*')))
       }
   }
   response {
       status 200
       body([
               username    : value(producer(regex('[A-Za-z0-9]+'))),
               firstName   : value(producer(regex('[A-Za-z]+'))),
               lastName    : value(producer(regex('[A-Za-z]+'))),
//@formatter:off
               email       : value(producer(
                       regex('[A-Za-z0-9]+\\@[A-Za-z0-9]+\\.[A-Za-z]+'))),
//@formatter:on
               createdAt   : value(producer(regex('[0-9]+'))),
               lastModified: value(producer(regex('[0-9]+'))),
               id          : value(producer(regex('[0-9]+')))
       ])
       headers {
           header('Content-Type': value(
                   producer('application/json;charset=UTF-8'),
                   consumer('application/json;charset=UTF-8'))
           )
       }
   }
}
```

> [!warning] 原文不一致标注
> 契约里 `url '/uaa/v1/me'`，而 `UserController` 的实际映射是 `@RequestMapping(path = "uaav1")` + `"/me"` → **`uaav1me`**（示例atorio 中 `UserService.getAuthenticatedUser()` 也拼成 `http://%s/uaav1me`）。契约（`/uaa/v1/me`）与控制器（`uaav1me`）**不一致**，此处如实标注原书瑕疵。
> 另注：`MockRestServiceServer` 示例（Example 4-11）用的也是 `uaav1me`，与控制器一致。

> [!tip] Groovy DSL 提示
> 不熟悉 Groovy DSL 也不用慌 —— Spring Cloud Contract 的 stub definition DSL **简单、易上手**；本书不穷举，详见 Spring Cloud Contract 参考手册。

**producer 侧 Maven 配置（Example 4-17，原样保留）**：

```xml
<build>
 <plugins>
   <plugin>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-maven-plugin</artifactId>
     <executions>
       <execution>
       <goals>
         <goal>repackage</goal>
       </goals>
       </execution>
     </executions>
   </plugin>
   <plugin>
     <groupId>org.springframework.cloud</groupId>
     <artifactId>spring-cloud-contract-maven-plugin</artifactId>
     <version>${spring-cloud-contract.version}</version>
     <extensions>true</extensions>
     <configuration>
       <baseClassForTests>demo.UserServiceBase</baseClassForTests>
       <basePackageForTests>demo</basePackageForTests>
     </configuration>
   </plugin>
 </plugins>
</build>
```

> [!note] 一次 mvn install 产出两个 artifact
> `user-microservice` 被配置为每次 `mvn install` **发布不止一个，而是两个产物**：**artifact 本身** + **包含 contract definition 的 artifact**（consumer 依赖的就是后者）。

**Example 4-18. 本地 Maven 仓库里的产物**（原样保留）：

```
.
├── _remote.repositories
├── maven-metadata-local.xml
├── user-microservice-1.0.0-SNAPSHOT-stubs.jar
├── user-microservice-1.0.0-SNAPSHOT.jar
└── user-microservice-1.0.0-SNAPSHOT.pom
0 directories, 5 files
```

**Example 4-19. consumer（Account Service）用 stub runner 测试**（原样保留）：

```java
package demo;
import demo.user.User;
import demo.user.UserService;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
//@formatter:off
import org.springframework.cloud.contract.stubrunner
       .spring.AutoConfigureStubRunner;
//@formatter:on
import org.springframework.test.context.junit4.SpringRunner;
import static org.assertj.core.api.Assertions.assertThat;
import static org.springframework.boot.test.context.SpringBootTest.*;
//@formatter:off
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = WebEnvironment.NONE)
@AutoConfigureStubRunner(
       ids = { "cnj:user-microservice:+:stubs:8081" },
       workOffline = true) 
//@formatter:on
public class ConsumerDrivenTests {
 @Autowired
 private UserService service; 
 @Test
 public void shouldReturnAuthenticatedUser() {
  User actual = service.getAuthenticatedUser();
  assertThat(actual).isNotNull();
  assertThat(actual.getUsername()).matches("[A-Za-z0-9]+");
  assertThat(actual.getFirstName()).matches("[A-Za-z]+");
  assertThat(actual.getLastName()).matches("[A-Za-z]+");
  assertThat(actual.getEmail()).matches(
   "[A-Za-z0-9]+\\@[A-Za-z0-9]+\\.[A-Za-z]+");
 }
}
```

| 要点 | 说明 |
|---|---|
| `@AutoConfigureStubRunner(ids = {"cnj:user-microservice:+:stubs:8081"}, workOffline = true)` | 用 **Maven 坐标**指定去哪儿找 stub artifact，以及 **stub runner 在哪个端口起 mock 服务**（此处 8081） |
| `@SpringBootTest(webEnvironment = WebEnvironment.NONE)` | 不需要 servlet 环境 |
| `@Autowired UserService service` | **注入的是真实的 `UserService`，一点都不 mock！** 被 mock 的只是它在发出 HTTP 调用之后**收到的应答** |
| stub 服务的真实性 | 这是一个**真的 API** —— 跑在**真实端口**上、按规格产出**真实的值**；但因为不涉及连着中间件和数据库的真服务，**跑起来平凡且便宜** |

> [!question] 自测（第 4 章切片部分）
> 1. 五种 test slice 注解各自测什么？
> 2. `@MockBean` 与纯 Mockito `@Mock` 的关键差异？
> 3. `webEnvironment` 四个取值的差别与选型权衡？
> 4. `@RestClientTest` 里为什么要 `@AutoConfigureWebClient(registerRestTemplate = true)`？
> 5. CDC-T 中 producer 与 consumer 各自做什么？为什么不能共享 client library？

#### Summary（p191）

> [!note] 全书测试观点的落地位置
> - **Spring**：长期提供「**单个应用内**组件集成测试」的扎实支持。
> - **Spring Boot**：扩展该支持，使**配置跨功能层 compartmentalize（分区隔离）**更容易。
> - **Spring Cloud**：再进一步，给出 **CDC-T**。（本章演示了用 Spring Cloud Contract stub 掉 REST 端点；**它也支持 messaging-based 端点**。）

> [!note] 持续交付中的测试布局（重要）
> 制品在 pipeline 里流动 → **随着制品在 pipeline 里越往前，测试越穷尽、也越慢**。
> **理想情况：单元测试与集成测试在非常短的时间内覆盖 80–90% 的用例**，从而确认 —— 大概率 —— 代码处于可以推到生产的状态。

> [!note] 未覆盖的部分
> 本章**不聚焦单元测试**，也不聚焦那些在集成测试之后发生的、更穷尽但不常见的测试种类。第 2 章讲的 **Cloud Foundry Java client 自动化部署**的意义在此呼应：**云原生系统里一切都被自动化，包括部署 —— 这是有效做 smoke test 与获得一致性的关键。**

参考文献（原书脚注，原样保留）：

1. Alan Turing, “On computable numbers, with an application to the Entscheidungsproblem”, **London Mathematical Society, 1937**.
2. Ian Robinson, “**ConsumerDriven Contracts: A Service Evolution Pattern**”, **2006**.

**Example 5-11. 用 Spring Boot JTA autoconfiguration 定义 JMS 监听器 + JPA 服务**（原样保留）：

```java
@SpringBootApplication
public class DemoApplication {
 public static void main(String[] args) throws Exception {
  SpringApplication.run(DemoApplication.class, args) ;
 }
}
interface AccountRepository extends JpaRepository<Account, Long> {
}
@Entity
class Account {
 @Id
 @GeneratedValue
 private Long id;
 private String username;
 Account() {
 }
 public Account(String username) {
  this.username = username;
 }
 public String getUsername() {
  return this.username;
 }
}
@Component
class Messages {
 private Log log = LogFactory.getLog(getClass());
 @JmsListener(destination = "accounts")
 public void onMessage(String content) {
  log.info("----> " + content);
 }
}
@Service
@Transactional
class AccountService {
 @Autowired
 private JmsTemplate jmsTemplate;
 @Autowired
 private AccountRepository accountRepository;
 public void createAccountAndNotify(String username) {
  this.jmsTemplate.convertAndSend("accounts", username);
  this.accountRepository.save(new Account(username));
  if ("error".equals(username)) {
   throw new RuntimeException("Simulated error");
  }
 }
}
```

**Example 5-12. 验证 JTA 回滚**（原样保留）：

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes = DemoApplication.class)
public class DemoApplicationTests {
 private Log log = LogFactory.getLog(getClass());
 @Autowired
 private AccountService service;
 @Autowired
 private AccountRepository repository;
 @Test
 public void contextLoads() {
  service.createAccountAndNotify("josh");
  log.info("count is " + repository.count());
  try {
   service.createAccountAndNotify("error");
  }
  catch (Exception ex) {
   log.error(ex.getMessage());
  }
  log.info("count is " + repository.count());
  assertEquals(repository.count(), 1);
 }
}
```

> [!note] JTA 的关键承诺
> **Spring Boot 会自动把 JDBC `XADataSource` 与 JMS `XAConnectionFactory` 资源登记到同一个 global transaction 里。**
> 单元测试的做法：**触发一次回滚，然后确认 JDBC DataSource 与 JMS ConnectionFactory 两边都没有副作用** —— 上面 `createAccountAndNotify("error")` 会抛 `RuntimeException`，但 `count` 仍应为 **1**（只有 `"josh"` 成功落库），即**消息发送也被回滚了**。
> **不需要 Java EE 容器托管的 XA transaction manager**；Spring Boot 还可用若干属性配置底层 JTA 实现（**Bitronix、Atomikos**）**存放事务日志的位置**。

> [!warning] 事务日志的持久性
> 理想情况下事务日志应放在**持久的地方**。**Cloud Foundry 上的应用没有保证存在的文件系统（no guaranteed filesystem）**：实例挂掉后，不能保证文件内容在别的节点上、或实例重启后还在（而且大概率重启是在**另一个节点**）。要绝对的恢复保证，必须用更持久的东西。

##### Cloud filesystems（p211）

| 问题 | 结论 |
|---|---|
| CF 不提供持久文件系统 | 可以用基于 **FUSE** 的文件系统（如在 CF 上用 **SSHFS**）。FUSE 是 **C/C++ 级别的 API**，用来在**用户态**实现文件系统；有大量 FUSE 文件系统把 HTTP API、SSH 连接、MongoDB 文件系统等暴露成 UNIX 风格文件系统 |
| JTA 的场景 | JTA 需要一个**货真价实的 `java.io.File`** 才能对数据完整性做出承诺，所以 FUSE/SSHFS 是「一个有效的选项」，**只是更慢** |
| 只要读写字节、不关心是否 `java.io.File` | 可以用类文件系统的后备服务：**MongoDB GridFS** 或 **AWS S3**（第 14 章会讲连 S3）。它们提供**类文件系统 API**：按**逻辑名**读、写、查询字节。**Spring Data MongoDB 提供非常便利的 `GridFsTemplate`** |

**Example 5-13. 用 MongoDB GridFS 作为 REST API 的后备存储读写文件数据**（原样保留）：

```java
@SpringBootApplication
public class DemoApplication {
 public static void main(String[] args) {
  SpringApplication.run(DemoApplication.class, args);
 }
}
@Controller
@RequestMapping(value = "/files")
class FileController {
 @Autowired
 private GridFsTemplate gridFsTemplate;
 private static Query getFilenameQuery(String name) {
  return Query.query(GridFsCriteria.whereFilename().is(name));
 }
 @RequestMapping(method = RequestMethod.POST)
 String createOrUpdate(@RequestParam MultipartFile file) throws Exception {
  String name = file.getOriginalFilename();
  maybeLoadFile(name).ifPresent(
   p -> gridFsTemplate.delete(getFilenameQuery(name)));
  gridFsTemplate.store(file.getInputStream(), name, file.getContentType())
   .save();
  return "redirect:/";
 }
 @RequestMapping(method = RequestMethod.GET)
 @ResponseBody
 List<String> list() {
  return getFiles().stream().map(GridFSDBFile::getFilename)
   .collect(Collectors.toList());
 }
 @RequestMapping(value = "/{name:.+}", method = RequestMethod.GET)
 ResponseEntity<?> get(@PathVariable String name) throws Exception {
  Optional<GridFSDBFile> optionalCreated = maybeLoadFile(name);
  if (optionalCreated.isPresent()) {
   GridFSDBFile created = optionalCreated.get();
   try (ByteArrayOutputStream os = new ByteArrayOutputStream()) {
    created.writeTo(os);
    HttpHeaders headers = new HttpHeaders();
    headers.add(HttpHeaders.CONTENT_TYPE, created.getContentType());
    return new ResponseEntity<byte[]>(os.toByteArray(), headers, HttpStatus.OK);
   }
  }
  else {
   return ResponseEntity.notFound().build();
  }
 }
 private List<GridFSDBFile> getFiles() {
  return gridFsTemplate.find(null);
 }
 private Optional<GridFSDBFile> maybeLoadFile(String name) {
  GridFSDBFile file = gridFsTemplate.findOne(getFilenameQuery(name));
  return Optional.ofNullable(file);
 }
}
```

| 端点 | 行为 |
|---|---|
| `POST /files` | 接收 **multipart 文件上传数据**，写入 MongoDB GridFS；若同名已存在先删除 |
| `GET /files` | 返回 GridFS 里的文件列表 |
| `GET /files/{name}` | 从 GridFS 读字节回给客户端 |

> [!warning] 临时目录的取舍
> 若应用对文件系统的使用是**短暂（ephemeral）**的（例如中转文件上传），可以用 CF 应用的**临时目录**，但要记住 **CF 对那份数据能存活多久不做任何保证**。

##### HTTPS（p214）

- Cloud Foundry 在守护所有应用的**高可用代理**处**终止 HTTPS 请求**。
- 任何路由到你应用的调用**同样会以 HTTPS 响应**。
- 若使用**本地部署（on-premise）的 Cloud Foundry**，可以**集中提供自己的证书**。

##### Email（p215）

| 要点 | 内容 |
|---|---|
| Java 侧常用 API | **JavaMail**（支持 SMTP/POP3/IMAP 邮件通信） |
| 推荐服务 | **SendGrid** —— **Spring Boot 开箱支持**的云邮件服务商，API 简单 |
| 好处（TIP） | SendGrid 这类技术是理想的，因为**有人替你托管和管理**；在某些 CF 发行版（如 **PWS**）上甚至能通过**服务目录建立绑定** |

**Example 5-14. 使用 Spring Boot 的 SendGrid 支持**（原样保留）：

```java
@SpringBootApplication
public class DemoApplication {
 public static void main(String[] args) {
  SpringApplication.run(DemoApplication.class, args);
 }
}
@RestController
class EmailRestController {
 @Autowired
 private SendGrid sendGrid;
 @RequestMapping("/email")
 SendGrid.Response email(@RequestParam String message) throws Exception {
  SendGrid.Email email = new SendGrid.Email();
  email.setHtml("<hi>" + message + "</h1>");
  email.setText(message);
  email.setTo(new String[] { "user1@host.io" });
  email.setToName(new String[] { "Josh" });
  email.setFrom("user2@host.io");
  email.setFromName("Josh (sender)");
  email.setSubject("I just called.. to say.. I (message truncated)");
  return sendGrid.send(email);
 }
}
```

autoconfiguration 期望的配置：

| 属性 | 环境变量形式（Boot 归一化） |
|---|---|
| `spring.sendgrid.username` | `SPRING_SENDGRID_USERNAME` |
| `spring.sendgrid.password` | `SPRING_SENDGRID_PASSWORD` |

##### Identity management（p216）

- 身份认证管理、authentication、authorization 是分布式系统里非常重要的能力；**集中描述用户、角色、权限**至关重要。
- CF 自带强大的认证授权服务 **UAA**，可以用 **Spring Security** 与它对话。
- 可选的第三方托管服务：**Stormpath** —— 可以作为其他 identity provider 前面的 **façade**，也可以自己充当 identity provider；**甚至有很简单的 Spring Boot + Spring Security 集成**。

> [!note] 收购说明（原文 NOTE）
> **2017 年初，Okta 收购了 Stormpath**，并承诺保留基于 Stormpath 构建的应用的体验，但把它们连接到 Okta 后端。
> 同类还有 **Okta**：完全托管，比 Active Directory 之类的运维开销低得多（后者管理起来几乎是份全职工作）。

#### Summary（p217）

> [!note] 迁移实战套路（本章结论）
> 尝试 forklift 一个难缠的遗留应用时：**写测试来自动验证你预期会很棘手的部分**。
> - 若担心数据库访问、文件系统访问、邮件 worker 会出问题 → 就**各做一个端点**：一个连数据库的、一个发邮件的、一个按你希望的方式读文件的。
> - 每次改造都用 **CI 技术部署应用并测试这些端点**。
> - 一旦端点都跑通、并且由此推断其他部分也没问题，再做一次更穷尽的运行并让应用通过认证。
> - 担心这些端点留着不安全可以删掉，但**一定要加一个巨大的 TODO / backlog 项：后续引入 Spring Boot Actuator** —— 它提供**易于加固的 `/health` 端点**，能给到同类反馈。**同时在 backlog 里优先排上「写正规测试」这件事。**

> [!tip] 一句话总结第 5 章
> 目标不是构建云原生应用，而是**把既有工作负载搬到云上，减少组织的运维表面积、增加一致性**。
> **上架后它至少和之前一样好，而且少了一个 snowflake deployment 要操心。Less is more.**
> 用原作者的话说：**The platform will wear the pager for you now.**（以后平台替你背呼机了。）

---

## Part II. Web Services（p218）

> [!abstract] Part II 主线
> 三个层次的「对外」问题：**Ch6 如何 express 服务（REST API） → Ch7 请求怎么进来/出去（路由、熔断、Route Services） → Ch8 谁站在最外圈接住外部请求（边缘服务、网关、OAuth2 安全）**。

### Chapter 6. REST APIs（p219）

> [!abstract] 起源故事（必记关键词）
> Amazon 遇到跨团队共享数据库导致的扩展难题 → **Amazon.com CTO Werner Vogels 在 2006 年提出：所有集成都要通过 API 完成，而不是数据库调用。**
> 这是走向微服务的第一步：**everything is an API**。而 **REST** 是支撑 web 上数百万 API 的**最流行协议**。

| REST 的事实 | 内容 |
|---|---|
| 提出者 | **Dr. Roy Fielding**，2000 年其博士论文 |
| 背景 | Fielding 参与定义了 **HTTP 规范**；想说明如何用一个已被验证的、大规模可扩展、去中心化、抗失败的 fabric —— **web** —— 来构建服务 |
| 论证 | **HTTP 本身就是 REST 架构优点的存在性证明（existence proof）** |
| 相对前代的转向 | CORBA / EJB / RMI / SOAP 更多是在**把面向对象的接口与方法暴露成远程可访问的服务（RPC）**；REST 转而关注**对远程资源或实体的操作** |
| 一句话 | **Nouns, not verbs. Entities, not actions.（名词而非动词，实体而非动作）** |

#### Leonard Richardson’s Maturity Model（p220）

REST 的目标是**用 HTTP 已经提供给我们的动词（GET/PUT/POST/DELETE 等）与惯用法（HTTP headers、status codes）来表达业务状态的变更**。**最好的 REST API 往往会更多地利用 HTTP 的能力。**

> [!warning] 关键判断
> **REST 是对 HTTP 的一种架构约束（architectural constraint），不是任何标准** —— 所以我们看到符合 RESTful 原则程度各异的 API 大量繁衍。这也是为什么需要成熟度模型来给 API 的合规程度评级。

| 级别 | 名称 | 含义 |
|---|---|---|
| **Level 0** | **The swamp of POX** | （自然是零基索引！）**只用 HTTP 当传输协议，别的什么都不用**。例如 SOAP web services 用 HTTP，但同样也可以用 JMS —— 它们只是碰巧是 HTTP-based。这类服务**主要通过单一 URI 把 HTTP 当隧道用**；SOAP 与 XML-RPC 是典型；**通常只用一个 HTTP 动词（POST）** |
| **Level 1** | **Resources** | 用**多个 URI** 来区分相关名词，但不使用 HTTP 的完整特性 |
| **Level 2** | **HTTP verbs** | 利用**传输层原生属性**（HTTP 动词与状态码）来增强服务。**即便你用 Spring MVC 或 JAX-RS 把一切都做错了，大概率落到的仍然是 level 2 的 API！这是个很好的起点。** |
| **Level 3** | **Hypermedia controls（HATEOAS = Hypermedia as the Engine of Application State）** | **不需要任何关于服务的先验知识就能导航它**。这种服务通过**统一的接口去探询服务结构**，从而获得长久生命力（longevity） |

> [!note] 本章路线
> 从 **level 2** 开始讲如何用 Spring 构建 REST 服务；之后用 hypermedia 推进到uniform、self-describing 的服务。
> REST API 代表的是系统里服务之间的 HTTP 契约：**API 客户端会用它们，但开发它们的是人类** —— 因此要格外注意做出**易上手、正确且一致地被文档化**的 API。

> [!note] 关于 HTTP 为何适合云原生（p221）
> 1. HTTP 是 service caching 的理想选择 —— 它**没有客户端状态**，每个请求**自包含**。
> 2. 这也意味着服务容易**水平扩展**（只要 REST API 所代表的状态也能水平扩展）。
> 3. Caching 降低 **time-to-first-byte**；单条 HTTP 请求靠 **caching + GZip 压缩**能挤出很多性能；**HTTP 2** 上线后还会显著改善。
> 4. HTTP **内容类型无关**且支持**内容协商**：一个客户端只支持 XML，另一个 JSON 或 Google Protocol Buffers —— **同一套服务都能服务它们**，而且这个机制是可扩展的。

> [!note] JAX-RS 说明
> 本章使用 **Spring MVC**。Spring 与 JAX-RS 也配合得很好：用 Initializr 时勾选 **“Jersey (JAX-RS)”**。
> **没有任何关于微服务的规定要求必须用 REST** —— 但它是最常见的暴露服务的方式。

#### Simple REST APIs with Spring MVC（p222）

加 **`org.springframework.boot : spring-boot-starter-web`** → 带入 **servlet 容器 + Spring MVC 的完整配置**。Spring MVC 是**面向请求/响应**的 HTTP 框架：**controller handler 方法映射到 HTTP 请求并最终提供响应**。

**Example 6-1. 第一个 `@RestController`：`CustomerRestController`**（原样保留）：

```java
package demo;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpMethod;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.mvc.method.annotation.MvcUriComponentsBuilder;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;
import java.net.URI;
import java.util.Collection;
@RestController
@RequestMapping("v1customers")
public class CustomerRestController {
 @Autowired
 private CustomerRepository customerRepository;
 @RequestMapping(method = RequestMethod.OPTIONS)
 ResponseEntity<?> options() {
  //@formatter:off
  return ResponseEntity
   .ok()
   .allow(HttpMethod.GET, HttpMethod.POST,
          HttpMethod.HEAD, HttpMethod.OPTIONS,
          HttpMethod.PUT, HttpMethod.DELETE)
          .build();
   //@formatter:on
 }
 @GetMapping
 ResponseEntity<Collection<Customer>> getCollection() {
  return ResponseEntity.ok(this.customerRepository.findAll());
 }
 @GetMapping(value = "/{id}")
 ResponseEntity<Customer> get(@PathVariable Long id) {
  return this.customerRepository.findById(id).map(ResponseEntity::ok)
   .orElseThrow(() -> new CustomerNotFoundException(id));
 }
 @PostMapping
 ResponseEntity<Customer> post(@RequestBody Customer c) { 
  Customer customer = this.customerRepository.save(new Customer(c
   .getFirstName(), c.getLastName()));
  URI uri = MvcUriComponentsBuilder.fromController(getClass()).path("/{id}")
   .buildAndExpand(customer.getId()).toUri();
  return ResponseEntity.created(uri).body(customer);
 }
 @DeleteMapping(value = "/{id}")
 ResponseEntity<?> delete(@PathVariable Long id) {
  return this.customerRepository.findById(id).map(c -> {
   customerRepository.delete(c);
   return ResponseEntity.noContent().build();
  }).orElseThrow(() -> new CustomerNotFoundException(id));
 }
 @RequestMapping(value = "/{id}", method = RequestMethod.HEAD)
 ResponseEntity<?> head(@PathVariable Long id) {
  return this.customerRepository.findById(id)
   .map(exists -> ResponseEntity.noContent().build())
   .orElseThrow(() -> new CustomerNotFoundException(id));
 }
 @PutMapping(value = "/{id}")
 ResponseEntity<Customer> put(@PathVariable Long id, @RequestBody Customer c) {
  return this.customerRepository
   .findById(id)
   .map(
    existing -> {
     Customer customer = this.customerRepository.save(new Customer(existing
      .getId(), c.getFirstName(), c.getLastName()));
     URI selfLink = URI.create(ServletUriComponentsBuilder.fromCurrentRequest()
      .toUriString());
     return ResponseEntity.created(selfLink).body(customer);
    }).orElseThrow(() -> new CustomerNotFoundException(id));
 }
}
```

| 处理器 | 语义 |
|---|---|
| `options()` | 响应 **OPTIONS** 动词 —— 客户端想**知道给定资源支持哪些 HTTP 动词**时发出的请求；此处用 `.allow(...)` 声明 GET/POST/HEAD/OPTIONS/PUT/DELETE |
| `getCollection()` | GET 集合 |
| `get(@PathVariable Long id)` | 用 `@RequestMapping` URI 语法里的路径变量 **`{id}`** 取单条记录 |
| `post(@RequestBody Customer c)` | 数据从客户端传到服务体，作为 handler 的 **`@RequestBody`**；**创建资源返回 HTTP 201 并带 Location URI** 是好习惯 |
| `delete(...)` | 成功返回 **HTTP 204**；失败抛异常最终变成 **404** |
| `head(...)` | 只用于**确认资源是否存在**：成功 **204**，失败最终 **404** |
| `put(...)` | 负责**更新已有记录**；用 `@PathVariable` 指定要更新哪条；不存在则抛异常 → 404 |

> [!note] 映射规则（必背）
> - `@RequestMapping` 标注 handler 方法并可标在**类**上；**方法级声明会覆盖或追加到类级根映射**。
> - 路径默认是**相对于应用 context-path 的根**；若 controller 上有 `@RequestMapping` 指定路径，则 **handler 级路径相对于 controller 的路径**。
> - `@RequestMapping` 还能按**请求头、收发的 content-type、cookies** 等进一步区分。
> - Spring MVC 还提供 **HTTP 方法专用注解**（`@GetMapping`、`@PostMapping` 等），与 `@RequestMapping` 工作方式一样但**隐含 HTTP 方法**；若端点不需要支持多于一种 HTTP 方法，可以互换使用。

#### Content Negotiation（p225）

- handler 方法返回对象，或有时返回 **`ResponseEntity` 信封**（对象作为 payload）。
- Spring MVC 看到返回值时，会用策略对象 **`HttpMessageConverter`** 把对象转换成适合客户端的表示。
- 客户端通过**内容协商**声明期望的表示：默认 Spring MVC **查看入站请求的 `Accept` header** 里的 media type（`application/json`、`application/xml` 等），并寻找一个**能在给定对象和期望 media type 下产出该表示**的 `HttpMessageConverter`。
- **反向同理**：客户端发给服务、作为 `@RequestBody` 参数传给 handler 的数据也走这个过程。

> [!note] 为什么内容协商是 HTTP 最强大的特性之一
> **同一个服务可以服务接受不同协议的客户端。** 用 media type 告知客户端内容的类型；通常 media type 也意味着客户端该如何处理响应内容 —— 例如客户端知道碰到 `image/jpeg` 就不必费劲去从中提取 JSON 字符串。

#### Reading and Writing Binary Data（p226）

REST 资源完全可以服务**图片或原始文件**这类媒体。示例：为 profile 端点 **`customers{id}/photo`** 读写图片数据。

**Example 6-2. 读写二进制（图片）数据**（原样保留）：

```java
@RestController
@RequestMapping(value = "customers{id}/photo")
public class CustomerProfilePhotoRestController {
 private File root;
 private final CustomerRepository customerRepository;
 private final Log log = LogFactory.getLog(getClass());
 @Autowired
 CustomerProfilePhotoRestController(
         @Value("${upload.dir:${user.home}/images}") String uploadDir,
         CustomerRepository customerRepository) {
  this.root = new File(uploadDir);
  this.customerRepository = customerRepository ;
  Assert.isTrue(this.root.exists() || this.root.mkdirs(),
   String.format("The path '%s' must exist.", this.root.getAbsolutePath()));
 }
 @GetMapping
 ResponseEntity<Resource> read(@PathVariable Long id) {
  return this.customerRepository
   .findById(id)
   .map(
    customer -> {
     File file = fileFor(customer);
     Assert.isTrue(file.exists(),
      String.format("file-not-found %s", file.getAbsolutePath()));
     Resource fileSystemResource = new FileSystemResource(file);
     return ResponseEntity.ok().contentType(MediaType.IMAGE_JPEG)
      .body(fileSystemResource);
    }).orElseThrow(() -> new CustomerNotFoundException(id));
 }
 @RequestMapping(method = { RequestMethod.POST, RequestMethod.PUT })
 Callable<ResponseEntity<?>> write(@PathVariable Long id,
  @RequestParam MultipartFile file) 
  throws Exception {
  log.info(String.format("upload-start customers%s/photo (%s bytes)", id,
   file.getSize()));
  return () -> this.customerRepository
   .findById(id)
   .map(
    customer -> {
     File fileForCustomer = fileFor(customer);
     try (InputStream in = file.getInputStream();
      OutputStream out = new FileOutputStream(fileForCustomer)) {
      FileCopyUtils.copy(in, out);
     }
     catch (IOException ex) {
      throw new RuntimeException(ex);
     }
     URI location = fromCurrentRequest().buildAndExpand(id).toUri(); 
     log.info(String.format("upload-finish customers%s/photo (%s)", id,
      location));
     return ResponseEntity.created(location).build();
    }).orElseThrow(() -> new CustomerNotFoundException(id));
 }
 private File fileFor(Customer person) {
  return new File(this.root, Long.toString(person.getId()));
 }
}
```

| 要点 | 说明 |
|---|---|
| `@Value("${upload.dir:${user.home}/images}")` | 支持默认值的占位符：优先用 `upload.dir`，没有则用 `${user.home}/images` |
| 返回 `Resource` | Spring MVC 会自动从 `org.springframework.core.io.Resource` 底层的 buffer 里返回 `byte[]` 数据 |
| 开箱提供的 Resource 实现 | **`FileSystemResource`、`GridFsResource`（基于 MongoDB Grid File System）、`ClassPathResource`、`GzipResource`、`VfsResource`、`UrlResource`** 等 |
| **异步上传（关键）** | 文件上传可能**阻塞并独占 Servlet 容器的线程池**。Spring MVC 会把 **`Callable<T>`** handler 返回值**交给一个配置好的 Executor 线程池后台执行，释放容器线程**直到响应就绪 |

> [!note] Spring MVC 异步处理的三个入口
> 当 controller handler 方法返回 **`java.util.concurrent.Callable<T>`**、**`DeferredResult`** 或 **`WebAsyncTask`** 时，Spring MVC 会把执行流挪到**由 `TaskExecutor` bean 提供的另一个线程池**。

| 异步类型 | 语义 |
|---|---|
| **`Callable<T>`** | 只是「能返回结果」的 `Runnable` 特化。Spring MVC 在指定线程池上调用它，产出结果后**异步地作为原 HTTP 请求的应答返回** |
| **`WebAsyncTask`** | 基本同类：包裹一个 `Callable<T>`，但额外提供字段来**指定运行它的 `TaskExecutor`** 以及**超时时间**（超时后会提交一个响应） |
| **`DeferredResult`** | **不在别处触发执行**；Spring MVC 把 servlet 容器线程**归还线程池**，只有在调用 **`DeferredResult#setResult`** 时才触发异步响应 |

> [!tip] DeferredResult 的典型用法
> 可以把 `DeferredResult` 实例**缓存起来**，稍后在**带外的执行线程**里更新：例如把 `DeferredResult` 引用按**有意义的 correlation ID** 存进共享的 `ConcurrentHashMap<K,V>`，之后由 `@EventListener` 或 `@RabbitListener` 标注的方法取出，调用 `setResult` 通知把响应返回给客户端。

> [!note] 本例的设计判断 + 替代方案
> - 本例**把写操作放到单独的线程**，因为假设**写可能比读慢**（读还能受益于缓存）。
> - **但从客户端视角，这一切是无关的**：客户端会一直**阻塞等待应答**，直到 `Callable<T>` 执行完。
> - 替代做法：**立即返回 HTTP 202 Accepted**，并用 **Location header** 指出新资源在哪里，或至少指出「在哪里可以查到这个可能很长的创建过程的状态」。

#### Google Protocol Buffers（p230）

内容协商让我们**能优化的地方就优化，否则就回退** —— Protocol Buffers 是典型例子：**若客户端不支持 PB，Spring 可以降级到 JSON 或 XML**。**更聪明的客户端得到更聪明的响应，但谁都能玩。**

> [!note] Protocol Buffers 的本质
> 极其高效的序列化格式。**PB 消息不携带任何描述消息结构的信息，只携带消息里的数据** —— 结构由 **`.proto` schema 定义**隐含。
> 好处：**服务不必为每个请求都检查入站 payload 才能理解和映射其结构 —— 这在提供 schema 时已经一次性完成。**

**Example 6-3. Customer 消息的 PB schema**（原样保留）：

```protobuf
package demo;
option java_package = "demo"; 
option java_outer_classname = "CustomerProtos"; 
message Customer { 
   optional int64 id = 1;
   required string firstName = 2;
   required string lastName = 3;
}
message Customers { 
   repeated Customer customer = 1;
}
```

| 行 | 含义 |
|---|---|
| `option java_package = "demo";` | 生成类型所用的语言特定包/模块 |
| `option java_outer_classname = "CustomerProtos";` | PB 类型可以成为**嵌套内部类**；结果类型是 **`demo.CustomerProtos.Customer`** |
| `message Customer {...}` | 单个 Customer 的 schema |
| `message Customers {...}` | Customer 集合的 schema |

> [!note] 偏移量（offset）为什么重要 —— 这是 PB 支持微服务独立部署的机制
> 定义里的字段都被赋予一个**整数 offset**，帮助编译器理解它在二进制数据流里看到的是什么。
> **如果客户端只知道较老的消息定义，而服务用更详细的消息作答，只要 offsets 稳定，客户端依然能互操作。**
> 这在「客户端与服务可能不总是持有同一版本消息」的分布式系统里是理想的 —— **独立可部署性（independent deployability）**（无需所有相关服务同一天发版就能部署某一个服务）是微服务的一个极重要特性，它让团队无需持续同步即可迭代演进服务。**Google Protocol Buffers 支持这种松耦合。**

**Example 6-4. 用 `protoc` 生成 Java / Python / Ruby 客户端的脚本**（原样保留）：

```bash
#!/usr/bin/env bash
SRC_DIR=`pwd`
DST_DIR=`pwd`/../src/main/
echo source:            ${SRC_DIR}
echo destination root:  ${DST_DIR}
function ensure_implementations(){
   gem list | grep ruby-protocol-buffers || sudo gem install ruby-protocol-buffers
   go get -u github.com/golang/protobuf/{proto,protoc-gen-go}
}
function gen(){
   D=$1
   echo $D
   OUT=$DST_DIR/$D
   mkdir -p $OUT
   protoc -I=$SRC_DIR --${D}_out=$OUT $SRC_DIR/customer.proto
}
ensure_implementations
gen java
gen python
gen ruby
```

**Example 6-5. Python 客户端**（原样保留）：

```python
#!/usr/bin/env python
import urllib
import customer_pb2
if __name__ == '__main__':
   customer = customer_pb2.Customer()
   customers_read = urllib.urlopen('http://localhost:8080customers1').read()
   customer.ParseFromString(customers_read)
   print customer
```

**Example 6-6. Ruby 客户端**（原样保留）：

```ruby
#!/usr/bin/ruby
require './customer.pb'
require 'net/http'
require 'uri'
uri = URI.parse('http://localhost:8080customers3')
body = Net::HTTP.get(uri)
puts Demo::Customer.parse(body)
```

> [!note] `protoc` 支持的输出语言
> **Java、Python、C、.NET、PHP、Ruby，以及大量其他技术**的语言绑定。

**Example 6-7. 用内容协商服务 `application/x-protobuf` 的 REST 服务**（原样保留）：

```java
@RestController
@RequestMapping(value = "v1protos/customers")
public class CustomerProtobufRestController {
 private final CustomerRepository customerRepository;
 @Autowired
 public CustomerProtobufRestController(CustomerRepository customerRepository) {
  this.customerRepository = customerRepository;
 }
 @GetMapping(value = "/{id}")
 ResponseEntity<CustomerProtos.Customer> get(@PathVariable Long id) {
  return this.customerRepository.findById(id).map(this::fromEntityToProtobuf)
   .map(ResponseEntity::ok)
   .orElseThrow(() -> new CustomerNotFoundException(id));
 }
 @GetMapping
 ResponseEntity<CustomerProtos.Customers> getCollection() {
  List<Customer> all = this.customerRepository.findAll();
  CustomerProtos.Customers customers = this.fromCollectionToProtobuf(all);
  return ResponseEntity.ok(customers);
 }
 @PostMapping
 ResponseEntity<CustomerProtos.Customer> post(
  @RequestBody CustomerProtos.Customer c) {
  Customer customer = this.customerRepository.save(new Customer(c
   .getFirstName(), c.getLastName()));
  URI uri = MvcUriComponentsBuilder.fromController(getClass()).path("/{id}")
   .buildAndExpand(customer.getId()).toUri();
  return ResponseEntity.created(uri).body(this.fromEntityToProtobuf(customer));
 }
 @PutMapping("/{id}")
 ResponseEntity<CustomerProtos.Customer> put(@PathVariable Long id,
  @RequestBody CustomerProtos.Customer c) {
  return this.customerRepository
   .findById(id)
   .map(
    existing -> {
     Customer customer = this.customerRepository.save(new Customer(existing
      .getId(), c.getFirstName(), c.getLastName()));
     URI selfLink = URI.create(fromCurrentRequest().toUriString());
     return ResponseEntity.created(selfLink).body(
      fromEntityToProtobuf(customer));
    }).orElseThrow(() -> new CustomerNotFoundException(id));
 }
 private CustomerProtos.Customers fromCollectionToProtobuf(
  Collection<Customer> c) {
  return CustomerProtos.Customers
   .newBuilder()
   .addAllCustomer(
    c.stream().map(this::fromEntityToProtobuf).collect(Collectors.toList()))
   .build();
 }
 private CustomerProtos.Customer fromEntityToProtobuf(Customer c) {
  return fromEntityToProtobuf(c.getId(), c.getFirstName(), c.getLastName());
 }
 private CustomerProtos.Customer fromEntityToProtobuf(Long id, String f,
  String l) {
  CustomerProtos.Customer.Builder builder = CustomerProtos.Customer
   .newBuilder();
  if (id != null && id > 0) {
   builder.setId(id);
  }
  return builder.setFirstName(f).setLastName(l).build();
 }
}
```

**Example 6-8. 注册自定义 `HttpMessageConverter`**（原样保留）：

```java
package demo;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.converter.protobuf.ProtobufHttpMessageConverter;
@Configuration
class GoogleProtocolBuffersConfiguration {
 @Bean
 ProtobufHttpMessageConverter protobufHttpMessageConverter() {
  return new ProtobufHttpMessageConverter();
 }
}
```

> [!warning] 主要代价
> 除了 URI 路径与 media type，**真正的额外负担是把 `Customer` 与 PB 特定的 DTO `CustomerProtos.Customer` 来回转换的苦差事（tedium）**。
> 另外：`RestTemplate` 客户端支持与服务相同的内容协商机制 —— 要读 `application/x-protobuf` 数据，**需要在 `RestTemplate` 上配置一个 `ProtobufHttpMessageConverter`**。

#### Error Handling（p235）

问题：`CustomerRestController` 里多个 handler 操作已有记录，找不到就抛异常。虽然可以显式返回 404 的 `ResponseEntity`，但**这种错误处理在多个 handler 之间重复很快就变得冗余**。

> [!note] 核心原则
> **Centralize error handling logic. Scale comes from consistency, which comes from automation.**
> （集中错误处理逻辑。规模来自一致性，一致性来自自动化。）

| 方案 | 适用范围 |
|---|---|
| **`@ExceptionHandler`**（标在同一个 controller 组件里） | 只处理该 controller 抛出的异常，**不跨 controller 共享** |
| **`@ControllerAdvice`** 组件 | **一种特殊组件**，可以为任意数量的 controller 引入行为（并响应异常） —— **集中放置 `@ExceptionHandler` 的天然而然的位置** |

> [!note] 错误的格式选择
> 错误是有效 API 的重要组成部分：既要**唯一且简洁地向自动化客户端指示错误条件**，又要**支持最终必须解决或至少理解错误含义的人类**。
> **HTTP 状态码有很多优点，但并不特别有信息量。** 常见做法是**同时返回一个错误码 + 某种错误表示 + 人类可读的错误消息**。
> 官方没有关于错误该如何编码的标准（除了 HTTP 状态码），但**事实标准是 `application/vnd.error` content type**；**Spring HATEOAS 支持这种错误表示**。
> 依赖：**`org.springframework.boot : spring-boot-starter-hateoas`**。Spring HATEOAS 提供 **`VndError`**（单个错误）与 **`VndErrors`**（错误集合）作为信封对象。

**Example 6-9. 用 `@ControllerAdvice` 集中处理错误**（原样保留）：

```java
package demo;
import org.springframework.hateoas.VndErrors;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestController;
import java.util.Optional;
@ControllerAdvice(annotations = RestController.class)
public class CustomerControllerAdvice {
 private final MediaType vndErrorMediaType = MediaType
  .parseMediaType("application/vnd.error");
 @ExceptionHandler(CustomerNotFoundException.class)
 ResponseEntity<VndErrors> notFoundException(CustomerNotFoundException e) {
  return this.error(e, HttpStatus.NOT_FOUND, e.getCustomerId() + "");
 }
 @ExceptionHandler(IllegalArgumentException.class)
 ResponseEntity<VndErrors> assertionException(IllegalArgumentException ex) {
  return this.error(ex, HttpStatus.NOT_FOUND, ex.getLocalizedMessage());
 }
 private <E extends Exception> ResponseEntity<VndErrors> error(E error,
  HttpStatus httpStatus, String logref) {
  String msg = Optional.of(error.getMessage()).orElse(
   error.getClass().getSimpleName());
  HttpHeaders httpHeaders = new HttpHeaders();
  httpHeaders.setContentType(this.vndErrorMediaType);
  return new ResponseEntity<>(new VndErrors(logref, msg), httpHeaders,
   httpStatus);
 }
}
```

| 要点 | 说明 |
|---|---|
| `application/vnd.error` 没有内置 media type 常量 | 需要自己 `MediaType.parseMediaType("application/vnd.error")` 创建 |
| `@ControllerAdvice(annotations = RestController.class)` | 限定只对带 `@RestController` 的组件生效 |
| 两个 handler | 分别响应 `CustomerNotFoundException`（继承自 `RuntimeException`）与 `IllegalArgumentException` |
| `error(...)` | 组装带 `VndErrors` payload 的 `ResponseEntity`，同时携带期望的 media type 与 status code |

#### Hypermedia（p238）

> [!warning] 现有 API 的隐含假设
> 目前的 API 只有在「客户端知道**该调哪个端点、什么时候调、用什么 HTTP 方法调**」时才能工作。HTTP **OPTIONS** 帮上了最后一点（知道某资源可用的方法），**其余都是隐含的**，只能祈祷在某处被好好文档化。
> **文档的麻烦在于：很少有人让它保持最新，更少有人真去读它。它最终会与代码里定义的服务活规格（living specification）脱同步。**

Dr. Fielding 论文里 heavily 强调 **hypermedia tenet**：日常资源里的**链接（HTML 里的 `<link/>` 元素）**向客户端（浏览器与用户）提供信息，最终导致应用状态的变化。例子：从 Amazon.com 开始会话 → 搜索 → 找到商品 → 加入购物车 → 结账 → 付款，**全都是从一个 HTTP 资源导航到另一个**。

> [!note] 链接为什么比文档强
> 这些链接告诉你**往哪儿去**；而且**只在相关时才出现**（没付款的商品不会有退款链接！），因此它们**暗示了什么时候去**。
> 「从一个资源到另一个资源」的这些步骤隐含了**一个协议（protocol）**：为达成某个结果所需的一系列步骤与交互。

**机器客户端 vs 人类**：人类点的是视觉渲染出来的 `<a/>` 元素；**自动化客户端遍历的是 `<link/>` 元素**（虽然人类点不了）。这些链接有两个重要属性：**`rel`** 与 **`href`**。

**Example 6-10. 加载文档的样式表**（原样保留）：

```html
<link rel="stylesheet" href="bootstrap.css">
```

> [!note] 解耦的关键机制
> - 浏览器**先看 `rel` 属性**理解被链接的是**什么类型的资源**，再可选地跟随 `href` 加载它。
> - **被链接的资源可以住在任何地方！** 浏览器**对它所在位置不做任何先验假设** —— 只要有 `href` 就跟随。**客户端因此与资源位置解耦。**
> - 即使 API 里资源的位置发生变化，客户端依然能用。**`rel` 成为契约：只要它保持稳定，客户端永远不会坏。**

**HAL（Hypertext Application Language）**：JSON 里描述这些 link 元素的**事实标准编码**，是一种 JSON 特化，content type 为 **`application/hal+json`**。

**Example 6-11. 用 HAL 描述的 Customer REST 资源**（原样保留）：

```json
{
 "id":1,
 "firstName":"Mark",
 "lastName":"Fisher",
 "_links": {
   "self": {"href":"http://localhost:8080/v2customers1"},
   "profile-photo": {"href":"http://localhost:8080customers1/photo/"}
 }
}
```

> [!info] 建议复习原书图表：第 241 页 - 图 6-1 The default configured HAL browser Actuator endpoint
> **核心结论：只要加上 Actuator + HAL Browser 依赖，就自动获得一个可交互浏览 HAL API 的端点 —— hypermedia API 因此自带「活的文档」，不需要额外维护。**
> 依赖：`org.springframework.boot : spring-boot-starter-actuator` + `org.springframework.data : spring-data-rest-hal-browser`（HAL Browser 注册为一个 **Actuator 端点**，所以必须有 Actuator）。

**Spring HATEOAS 的类型约定**：

| 场景 | 类型 |
|---|---|
| 单个对象 | `org.springframework.hateoas.Resource<T>` |
| 集合 | `org.springframework.hateoas.Resources<T>` |
| 转换的位置 | **`Resource` 是包含 payload + 一组相关 links 的信封对象**；因为频繁要把 `T` 转成 `Resource<T>`/`Resources<T>`，**把转换配方 codify 进 `ResourceAssembler`** |

**Example 6-12. 加了超媒体支持的 `CustomerHypermediaRestController`**（原样保留）：

```java
@RestController
@RequestMapping(value = "/v2", produces = "application/hal+json")
public class CustomerHypermediaRestController {
 private final CustomerResourceAssembler customerResourceAssembler; 
 private final CustomerRepository customerRepository;
 @Autowired
 CustomerHypermediaRestController(CustomerResourceAssembler cra,
                                  CustomerRepository customerRepository) {
  this.customerRepository = customerRepository;
  this.customerResourceAssembler = cra;
 }
 @GetMapping
 ResponseEntity<Resources<Object>> root() {
  Resources<Object> objects = new Resources<>(Collections.emptyList());
  URI uri = MvcUriComponentsBuilder
   .fromMethodCall(MvcUriComponentsBuilder.on(getClass()).getCollection())
   .build().toUri();
  Link link = new Link(uri.toString(), "customers");
  objects.add(link);
  return ResponseEntity.ok(objects);
 }
 @GetMapping("/customers")
 ResponseEntity<Resources<Resource<Customer>>> getCollection() {
  List<Resource<Customer>> collect = this.customerRepository.findAll().stream()
   .map(customerResourceAssembler::toResource)
   .collect(Collectors.<Resource<Customer>>toList());
  Resources<Resource<Customer>> resources = new Resources<>(collect);
  URI self = ServletUriComponentsBuilder.fromCurrentRequest().build().toUri();
  resources.add(new Link(self.toString(), "self"));
  return ResponseEntity.ok(resources);
 }
 @RequestMapping(value = "/customers", method = RequestMethod.OPTIONS)
 ResponseEntity<?> options() {
  return ResponseEntity
   .ok()
   .allow(HttpMethod.GET, HttpMethod.POST, HttpMethod.HEAD, HttpMethod.OPTIONS,
    HttpMethod.PUT, HttpMethod.DELETE).build();
 }
 @GetMapping(value = "customers{id}")
 ResponseEntity<Resource<Customer>> get(@PathVariable Long id) {
  return this.customerRepository.findById(id)
   .map(c -> ResponseEntity.ok(this.customerResourceAssembler.toResource(c)))
   .orElseThrow(() -> new CustomerNotFoundException(id));
 }
 @PostMapping(value = "/customers")
 ResponseEntity<Resource<Customer>> post(@RequestBody Customer c) {
  Customer customer = this.customerRepository.save(new Customer(c
   .getFirstName(), c.getLastName()));
  URI uri = MvcUriComponentsBuilder.fromController(getClass())
   .path("customers{id}").buildAndExpand(customer.getId()).toUri();
  return ResponseEntity.created(uri).body(
   this.customerResourceAssembler.toResource(customer));
 }
 @DeleteMapping(value = "customers{id}")
 ResponseEntity<?> delete(@PathVariable Long id) {
  return this.customerRepository.findById(id).map(c -> {
   customerRepository.delete(c);
   return ResponseEntity.noContent().build();
  }).orElseThrow(() -> new CustomerNotFoundException(id));
 }
 @RequestMapping(value = "customers{id}", method = RequestMethod.HEAD)
 ResponseEntity<?> head(@PathVariable Long id) {
  return this.customerRepository.findById(id)
   .map(exists -> ResponseEntity.noContent().build())
   .orElseThrow(() -> new CustomerNotFoundException(id));
 }
 @PutMapping("customers{id}")
 ResponseEntity<Resource<Customer>> put(@PathVariable Long id,
  @RequestBody Customer c) {
  Customer customer = this.customerRepository.save(new Customer(id, c
   .getFirstName(), c.getLastName()));
  Resource<Customer> customerResource = this.customerResourceAssembler
   .toResource(customer);
  URI selfLink = URI.create(ServletUriComponentsBuilder.fromCurrentRequest()
   .toUriString());
  return ResponseEntity.created(selfLink).body(customerResource);
 }
}
```

| 要点 | 说明 |
|---|---|
| `produces = "application/hal+json"` | 响应不再是普通 `application/json`，而是 **HAL** |
| 注入 `CustomerResourceAssembler` | 简化 `T → Resource<T>` 的转换 |
| `root()` | **根端点只返回一组 Link 元素，充当菜单**：应该可以从 `/` 出发、**在无需任何先验知识的情况下导航** |
| `getCollection()` | 与之前流程相同，但额外用 **`ServletUriComponentsBuilder`** 构造一个 Spring HATEOAS `Link` 加进去 |

**Example 6-13. `CustomerResourceAssembler` 为 Customer 实体提供默认链接集**（原样保留）：

```java
@Component
class CustomerResourceAssembler implements
ResourceAssembler<Customer, Resource<Customer>> {
 @Override
 public Resource<Customer> toResource(Customer customer) {
  Resource<Customer> customerResource = new Resource<>(customer);
  URI photoUri = MvcUriComponentsBuilder
   .fromMethodCall(
    MvcUriComponentsBuilder.on(CustomerProfilePhotoRestController.class).read(
     customer.getId())).buildAndExpand().toUri();
  URI selfUri = MvcUriComponentsBuilder
   .fromMethodCall(
    MvcUriComponentsBuilder.on(CustomerHypermediaRestController.class).get(
     customer.getId())).buildAndExpand().toUri();
  customerResource.add(new Link(selfUri.toString(), "self"));
  customerResource.add(new Link(photoUri.toString(), "profile-photo"));
  return customerResource;
 }
}
```

> [!note] ResourceAssembler 的真正价值
> **它是「根据实体状态有条件地包含或排除链接」的天然而然的位置。** 这里本应检查 profile photo 是否存在、并有条件地包含 profile-photo 链接 —— **可用的链接描述了客户端与该系统交互时所遵循的协议**。
> 结果里的 hypermedia，加上 HTTP（以及 OPTIONS 方法）给出的线索，**让人无需任何先验文档就能轻松浏览这个 API**。

> [!note] 其他超媒体表示方案
> HAL 只是流行且有用的一种。**2009 年出现 Web Application Description Language**（描述 HTTP 服务的宽泛方案）；**ALPS** 较新，**以 media-type 无关的方式同时定义可能的状态转换与参与这些转换的资源属性**；**Spring Data REST 提供对 ALPS 的自动支持**。

#### Media Type and Schema（p246）

目标是**给客户端尽可能多的信息，使其无需先验知识就能浏览 API**：HTTP 规定了可用动词（PUT/POST/GET/DELETE 等），hypermedia 告诉我们「对某资源可以往哪儿去」。

> [!warning] content type 不够，还需要 schema
> 理论上 content type 应提供足够信息让任何客户端知道内容的性质与操作方式，**但实践中不够**：
> - `image/jpg` → 告诉你用 JPEG reader 解码字节。
> - `application/json`、`application/hal+json` → 告诉你用 JSON reader 读，且可能含 HAL 编码的链接。
> - **但这些 content type 不会告诉我们这个 JSON 文档是否匹配某个结构（structure）。**
> → 这需要 **schema** 的概念：XML 有 **XML schema**；Google Protocol Buffer 表示**也有 schema**；JSON 更不成熟，但有 **JSON Schema** 等大量事实替代方案。**Schema 提供指定 payload 结构的方式。**

#### API Versioning（p247）

> [!note] 变更管理三步曲
> 唯一确定的是事物一定会变化 —— 这是不可避免的。云原生架构的一大好处正是鼓励**小批量变更（微服务）**，可以**快速且独立于其他部分演进**。变化是「好问题」，它意味着演进。
> 我们要拥抱变化，但不希望变化危及系统其他部分或第三方客户端。

1. **尽量别破坏** —— 这有点像「通过拒绝发版来降低发版风险」，但**也确有道理**：如果只改实现细节，API 的可见表面积就不该破坏。**关键是尽早暴露任何潜在的破坏（breaks）**。
2. **CDC-T 防止意外破坏**（见第 4 章）；**持续集成**提供宝贵反馈回路 —— **用尽可能多的客户端对正在变更的 API 做测试**，从而持续防止意外的 API 破坏。
3. **客户端要有容错** —— **Martin Fowler 的 tolerant reader**：API 客户端要小心避免对 payload 变化过度敏感。**JSON-Path / XPath 查询**让客户端在结构中查找元素与模式，而**对模式在原结构中的顺序或深度保持无所谓**。

> [!note] Postel’s law（The Robustness Principle）
> **服务实现应该在产出上保守，在对他人输入的接受上自由。** 若服务只需要给定消息 payload 的一个子集就能工作，那么消息里多出暂时用不到的信息时，它不该抗议。

> [!note] 语义化版本（semantic versioning）
> 形式 **`MAJOR.MINOR.PATCH`**：
> - **MAJOR** —— 只在 API 相对前一版本有**破坏性变更**时变。
> - **MINOR** —— API 演进但**现有客户端仍能继续工作**时变。
> - **PATCH** —— 表示对现有功能的 **bug 修复**。
>
> **但语义化版本只告知客户端 API 有哪些版本 —— 即便客户端知道版本，它也可能没准备好迁移。** 若每次服务升级都强制客户端升级，就**威胁到微服务的一个根本好处：独立演进的能力**。
> → 所以有时必须**同时托管多个 API 版本**。部署维护两套并列 codebase 会很快成为维护噩梦；**更好的做法是在同一个 codebase 里并列托管多个版本的 API**，并**尽量把指向旧端点的请求转换并转发到新端点，使所有请求最终汇集到同一处 —— 这降低了测试负担。**

客户端需要向服务**示意它打算与哪个 API 版本对话**。REST API 里的常见做法有三种：① **编码在 URL 里**；② **编码为任意（且私有的）HTTP header**；③ **编码为请求 `Accept` header 里 content type 的一部分**。

**Example 6-14. `VersionedRestController` 演示三种版本化方式**（原样保留）：

```java
package demo;
import org.springframework.web.bind.annotation.*;
//@formatter:off
import static org.springframework.http
       .MediaType.APPLICATION_JSON_VALUE;
//@formatter:on
@RestController
@RequestMapping("/api")
public class VersionedRestController {
//@formatter:off
public static final String V1_MEDIA_TYPE_VALUE
        = "application/vnd.bootiful.demo-v1+json";
public static final String V2_MEDIA_TYPE_VALUE
        = "application/vnd.bootiful.demo-v2+json";
//@formatter:on
private enum ApiVersion {
 v1, v2
}
public static class Greeting {
 private String how;
 private String version;
 public Greeting(String how, ApiVersion version) {
  this.how = how;
  this.version = version.toString();
 }
 public String getHow() {
  return how;
 }
 public String getVersion() {
  return version;
 }
}
@GetMapping(value = "{version}hi", produces = APPLICATION_JSON_VALUE)
Greeting greetWithPathVariable(@PathVariable ApiVersion version) {
 return greet(version, "path-variable");
}
@GetMapping(value = "/hi", produces = APPLICATION_JSON_VALUE)
Greeting greetWithHeader(@RequestHeader("X-API-Version") ApiVersion version) {
 return this.greet(version, "header");
}
@GetMapping(value = "/hi", produces = V1_MEDIA_TYPE_VALUE)
Greeting greetWithContentNegotiationV1() {
 return this.greet(ApiVersion.v1, "content-negotiation");
}
@GetMapping(value = "/hi", produces = V2_MEDIA_TYPE_VALUE)
Greeting greetWithContentNegotiationV2() {
 return this.greet(ApiVersion.v2, "content-negotiation");
}
private Greeting greet(ApiVersion version, String how) {
 return new Greeting(how, version);
}
}
```

| 方式 | 实现 | 验证命令（原样保留） |
|---|---|---|
| **① URL 路径** | `@GetMapping(value = "{version}hi")` —— Spring MVC **自动把 URL 参数映射成对应 `ApiVersion` enum 的实例** | `curl http://localhost:8080/api/V2/hi` |
| **② HTTP header** | `@RequestHeader("X-API-Version") ApiVersion version` —— **自动把请求头转成 enum 实例** | `curl -H "X-API-Version:V1" http://localhost:8080/api/hi` |
| **③ 内容协商** | `produces = V1_MEDIA_TYPE_VALUE` / `V2_MEDIA_TYPE_VALUE`，分别处理 `application/vnd.bootiful.demo-v1+json` 与 `-v2+json` | `curl -H "Accept:application/vnd.bootiful.demo-v1+json" http://localhost:8080/api/hi`<br>`curl -H "Accept:application/vnd.bootiful.demo-v2+json" http://localhost:8080/api/hi` |

> [!tip] 自定义 vendor media type 的命名惯例
> 形如 **`application/vnd.<vendor>.<name>-vN+json`** —— 本书用的是 `application/vnd.bootiful.demo-v1+json`。这样版本信息与 JSON 表示在同一处表达，`Accept` 头协商即可区分。

#### Documenting REST APIs（p251）

> [!note] 核心论述（必背）
> 敏捷宣言拥抱 **working software over comprehensive documentation** —— **先让它能跑，再文档化**。
> **拥有一份能自我解释的运行软件，远比拥有一份可能撒谎的文档要好。**
> **文档是地图，代码才是疆域（the documentation serves as a map, but the code is the territory）。迷路时，熟悉疆域比熟悉地图更好。**

- JavaDoc 是**大规模把文档与 API 放在一起（colocate）的早期代表**（当然现实里我们知道并不会真的总是同步）；更复杂的工具能**推断（infer）**代码的各类信息。
- **Hypermedia 已经提供很多线索**：HTTP **OPTION** 告诉我们某资源支持哪些动词；**hypermedia links** 告诉我们资源有什么关系；**schema** 告诉我们可以接受什么结构的 payload。
- **但仍有缺口**：**没有很好的方式文档化期望的 HTTP 请求参数或 header**，也**没有很好的方式解释动机或意图**。最好的文档描述的是**动机（motivation），而不是实现（implementation）**。
- 缺的是：一种尽可能自动化地补全 API 使用说明覆盖面、且**保证文档与被它描述的代码现实同步**的办法。

| 工具 | 作者的评价 |
|---|---|
| **Swagger** | 需要**侵入式地改动代码本身**：依赖**嵌入在 Java 代码里、打在 API 上的注解中的字符串**。**在里面维护人类散文相当笨拙（cumbersome）**；而且它试图**自动把语言特定结构映射到这些结构所隐含的 HTTP 契约**，因此**有时不能充分表达 API 的意图** |
| **Spring RESTDocs** | 采取不同路径：**作为 Spring MVC test framework 的 decorations + 用 Asciidoctor 表达的自由散文**（原书就用 Asciidoctor 写的）。思想是**通过测试来文档化 API** —— 测试中所确认的交互正是我们要捕获的东西 |

依赖：**`org.springframework.restdocs : spring-restdocs-mockmvc`**（**test scope**）。

**Example 6-15. 用 Spring MVC test API 演练 API 的同时产出文档**（原样保留）：

```java
//@formatter:off
@AutoConfigureRestDocs(outputDir = "target/generated-snippets")
@RunWith(SpringRunner.class)
@SpringBootTest(classes = Application.class,
       webEnvironment = SpringBootTest.WebEnvironment.MOCK)
@AutoConfigureMockMvc
public class ApiDocumentation {
//@formatter:off
// @Rule public final RestDocumentation restDocumentation =
//   new RestDocumentation(
//  "target/generated-snippets");
@Autowired
private MockMvc mockMvc;
@Test
public void errorExample() throws Exception {
 this.mockMvc
  .perform(
   get("/error")
    .contentType(MediaType.APPLICATION_JSON)
    .requestAttr(RequestDispatcher.ERROR_STATUS_CODE, 400)
    .requestAttr(RequestDispatcher.ERROR_REQUEST_URI, "/customers")
    .requestAttr(RequestDispatcher.ERROR_MESSAGE,
     "The customer 'http://localhost:8443v1customers/123' does not exist"))
  .andDo(print()).andExpect(status().isBadRequest())
  .andExpect(jsonPath("error", is("Bad Request")))
  .andExpect(jsonPath("timestamp", is(notNullValue())))
  .andExpect(jsonPath("status", is(400)))
  .andExpect(jsonPath("path", is(notNullValue())))
  .andDo(document("error-example")); 
}
@Test
public void indexExample() throws Exception {
 this.mockMvc.perform(get("v1customers")).andExpect(status().isOk())
  .andDo(document("index-example"));
}
}
```

| 要点 | 说明 |
|---|---|
| `@AutoConfigureRestDocs(outputDir = "target/generated-snippets")` | （等价于注释里展示的 `@Rule RestDocumentation`）**测试运行时会向 `target/generated-snippets` 目录输出 Asciidoctor snippets** |
| `document("error-example")` | 传给 `document` 方法的字符串定义了**该测试自动生成文档的逻辑标识符**；产物会放在同名文件夹下，含 **`curl-request.adoc`、`http-request.adoc`、`http-response.adoc`** 等 |
| 用途 | 把这些生成的 snippet **作为 include** 放进更大的 Asciidoctor 文档里 |

> [!warning] 构建配置陷阱
> 通常构建插件只找**以 `Test` 结尾**的类来跑；**必须显式配置让 `*Documentation` 类也被包含并执行**（Example 6-16）。

**Example 6-16. 让 Surefire 包含 `*Documentation.java`**（原样保留）：

```xml
<plugin>
 <groupId>org.apache.maven.plugins</groupId>
 <artifactId>maven-surefire-plugin</artifactId>
 <configuration>
   <includes>
     <include>**/*Documentation.java</include>
   </includes>
 </configuration>
</plugin>
```

**Example 6-17. 跑完测试后自动生成的 snippet 目录结构**（原样保留）：

```
.
├── customer-get-example
│   ├── curl-request.adoc
│   ├── http-request.adoc
│   ├── http-response.adoc
│   ├── links.adoc
│   └── response-fields.adoc
├── customer-update-example
│   ├── curl-request.adoc
│   ├── http-request.adoc
│   ├── http-response.adoc
│   └── request-fields.adoc
├── customers-create-example
│   ├── curl-request.adoc
│   ├── http-request.adoc
│   ├── http-response.adoc
│   ├── links.adoc
│   ├── request-fields.adoc
│   └── response-fields.adoc
├── customers-list-example
│   ├── curl-request.adoc
│   ├── http-request.adoc
│   ├── http-response.adoc
│   └── response-fields.adoc
├── error-example
│   ├── curl-request.adoc
│   ├── http-request.adoc
│   ├── http-response.adoc
│   └── response-fields.adoc
└── index-example
   ├── curl-request.adoc
   ├── http-request.adoc
   └── http-response.adoc
6 directories, 26 files
```

**Example 6-18. Asciidoctor Maven 插件**（原样保留）：

```xml
<plugin>
 <groupId>org.asciidoctor</groupId>
 <artifactId>asciidoctor-maven-plugin</artifactId>
 <version>1.5.2</version>
 <executions>
   <execution>
   <id>generate-docs</id>
   <phase>prepare-package</phase>
   <goals>
     <goal>process-asciidoc</goal>
   </goals>
   <configuration>
     <backend>html</backend>
     <doctype>book</doctype>
     <attributes>
       <snippets>${project.build.directory}/generated-snippets</snippets>  
     </attributes>
   </configuration>
   </execution>
 </executions>
</plugin>
```

| 配置 | 说明 |
|---|---|
| 查找位置 | 应用会在 **`src/main/resources`** 目录找任何合法的 `.adoc` 文件，转换成 **`.pdf`** 与 **`.html`** |
| `<snippets>` 属性 | 为了**简化 snippet 解析、避免在文档里重复写路径**，暴露一个解析到 generated-snippets 目录的属性 |
| include 语法 | `include::{snippets}/error-example/response-fields.adoc[]` |

**Example 6-19. 把生成的文档复制进 Spring Boot 的 static 目录**（原样保留）：

```xml
<plugin>
 <artifactId>maven-resources-plugin</artifactId>
 <executions>
   <execution>
     <id>copy-resources</id>
     <phase>prepare-package</phase>
     <goals>
       <goal>copy-resources</goal>
     </goals>
     <configuration>
     <outputDirectory>${project.build.outputDirectory}/static/docs</outputDirectory>
     <resources>
       <resource>
       <directory>${project.build.directory}/generated-docs</directory>
       </resource>
     </resources>
     </configuration>
   </execution>
 </executions>
</plugin>
```

> [!note] 最终效果
> 文档于是可以作为应用自身资源的一部分提供，位于 **`http://localhost:8080/docs`**。
> 总结一句：**lean-and-mean、永远最新、能自我说明，并且它把构建变成绿色（turns the build green）** —— 因为文档是由通过的测试生成的。

#### The Client Side（p257）

> [!abstract] 本节范围
> 讲解（交互式与编程式）与 REST API 打交道的各种方式。

#### REST Clients for Ad Hoc Exploration and Interaction（p258）

Spring Boot 让你很快就能在自己的服务里立起 **HAL Browser** 来与 HAL REST API 交互。此外还有不少称手（且常免费）的工具，开发时值得常备：

> [!info] 建议复习原书图表：第 259 页 - 图 6-2 The Firefox Poster plug-in / 第 260 页 - 图 6-3 A script that uses curl / 第 261 页 - 图 6-4 The Google Chrome Advanced HTTP Client / 第 262 页 - 图 6-5 从 Chrome Developer Tools 导出 curl 命令 / 第 263 页 - 图 6-6 The PostMan HTTP Client
> **核心结论：手工探索 API 的工具链里最重要的是「能把请求再导出成 curl 命令」这一能力 —— 它把你点出来的调用固化成可复用、可进 CI 的脚本。**

| 工具 | 要点 |
|---|---|
| **Firefox Poster plug-in** | 免费 Firefox 插件，藏在浏览器**右下角的小黄图标**里；点开是描述并执行 HTTP 请求的对话框；方便处理**文件上传与内容协商** |
| **curl** | 老牌命令行工具，支持各种 HTTP 请求，发送 header、自定义请求体等都很方便（图 6-3 是一个使用 curl 的脚本）。**Tip：作者们也成了 HTTPie 的粉丝** |
| **Chrome Advanced HTTP Client 扩展** | 可描述并执行 HTTP 请求，并**保存配置以便之后复用**；与 Chrome Developer Tools 集成良好 —— 打开 Developer Tools 的 **Network 标签**，很容易找到你构造并触发过的请求，**并把它导出为 curl 命令**（图 6-5） |
| **PostMan** | Chrome 扩展，提供**保存的 HTTP 查询、跨设备同步、collections**（管理一组相关 HTTP 请求）。**正成为作者做正经工作的主力 HTTP 客户端之一** |

#### The RestTemplate（p264）

> [!note] `RestTemplate` 的能力清单
> **one-stop-shop HTTP client**，用模板方法支持常见 HTTP 交互（get/put/post 等都变成 one-liner）。
> - 内容协商使用**与服务端 Spring MVC 相同的 `HttpMessageConverter` 策略实现**。
> - 既能**把对象转换成合法的 HTTP 请求体**，也能**把 HTTP 响应转换成对象**。
> - 支持**可插拔的拦截器（interceptors）**来集中处理横切关注点：**HTTP BASIC / OAuth 认证、GZip 压缩、服务解析（service resolution）**。
> - **Spring Framework 5** 里还有全新的响应式客户端 **`WebClient`**，对**长生命周期、I/O 密集型**的交互是很好的替代。
> - 在 Spring Cloud Security 里支持 **OAuth token**；在 Spring Cloud 里支持 **service resolution**。

示例背景：**Spring Data REST 驱动的 REST API** —— 它会自动基于指定的 Spring Data repository 创建**带 HAL 风格链接的超媒体 API**（`Movie` 实体关联一个或多个 `Actor` 实体）。

**Example 6-20. 配置 `RestTemplate`**（原样保留）：

```java
@Configuration
public class RestTemplateConfiguration {
 @Bean
 RestTemplate restTemplate() {
  Log log = LogFactory.getLog(getClass());
  ClientHttpRequestInterceptor interceptor = (HttpRequest request, byte[] body,
   ClientHttpRequestExecution execution) -> {
   log.info(String.format("request to URI %s with HTTP verb '%s'",
    request.getURI(), request.getMethod().toString()));
   return execution.execute(request, body);
  };
  return new RestTemplateBuilder() 
   .additionalInterceptors(interceptor).build();
 }
}
```

> [!tip] `RestTemplateBuilder`
> **Spring Boot 自带**，提供 **fluent DSL** 来配置 **interceptors、converters 等等** —— 大大简化了配置 `RestTemplate` 实例的工作。

**Example 6-21. 使用 `RestTemplate`**（原样保留，关键片段）：

```java
@Before
public void setUp() throws Exception {
 this.server = new SpringApplicationBuilder()
  .properties(Collections.singletonMap("server.port", "0"))
  .sources(DemoApplication.class).run();
 int port = this.server.getEnvironment().getProperty("local.server.port",
  Integer.class, 8080);
 this.restTemplate = this.server.getBean(RestTemplate.class);
 this.baseUri = URI.create("http://localhost:" + port + "/");
 this.moviesUri = URI.create(this.baseUri.toString() + "movies");
 this.movieRepository = this.server.getBean(MovieRepository.class);
}
@Test
public void testRestTemplate() throws Exception {
 ResponseEntity<Movie> postMovieResponseEntity = this.restTemplate
  .postForEntity(moviesUri, new Movie("Forest Gump"), Movie.class);
 URI uriOfNewMovie = postMovieResponseEntity.getHeaders().getLocation();
 JsonNode mapForMovieRecord = this.restTemplate.getForObject(uriOfNewMovie,
  JsonNode.class);
 assertEquals(mapForMovieRecord.get("title").asText(),
  postMovieResponseEntity.getBody().title);
 Movie movieReference = this.restTemplate.getForObject(uriOfNewMovie,
  Movie.class);
 ResponseEntity<Movie> movieResponseEntity = this.restTemplate.getForEntity(
   uriOfNewMovie, Movie.class);
 assertEquals(movieResponseEntity.getStatusCode(), HttpStatus.OK);
 assertEquals(movieResponseEntity.getHeaders().getContentType(),
  MediaType.parseMediaType("application/json;charset=UTF-8"));
 //@formatter:off
 ParameterizedTypeReference<Resources<Movie>> movies =
         new ParameterizedTypeReference<Resources<Movie>>() {};
 //@formatter:on
 ResponseEntity<Resources<Movie>> moviesResponseEntity = this.restTemplate
  .exchange(this.moviesUri, HttpMethod.GET, null, movies);
 Resources<Movie> movieResources = moviesResponseEntity.getBody();
 assertEquals(movieResources.getContent().size(), this.movieRepository.count());
 assertTrue(movieResources.getLinks().stream()
  .filter(m -> m.getRel().equals("self")).count() == 1);
}
```

| 效果 | 说明 |
|---|---|
| `postForEntity(...)` | `RestTemplate` 提供所有你期望的便利方法，支持 POST 等常见动词 |
| 返回 **`JsonNode`** | 可以让 `RestTemplate` 把应答转成合适的表示；`JsonNode` 让你像操作 **XML DOM 节点**那样操作 JSON |
| 返回领域对象 `Movie` | 转换同样适用于**领域对象**（此处由 **Jackson** 把 JSON 映射成 `Movie` 实体） |
| 返回 **`ResponseEntity<T>`** | 它是**响应 payload（按上述方式转换）+ header + 状态码信息**的包装器 |
| **`ParameterizedTypeReference`** | 见下 |

> [!warning] 泛型擦除与 type token pattern（必考）
> REST API 用 Spring HATEOAS 的 **`Resources<T>`** 来提供 `Resource<T>` 集合（后者包裹 payload 并提供链接）。
> 之前我们用 **`.class` 字面量**表示返回值，但**`Resources<Movie>.class` 这种东西 Java 根本写不出来** —— 因为**泛型信息在编译期被类型擦除（type erasure）烧掉了**。
> **唯一保留泛型参数信息的办法是把它烤进类型层级里 —— 通过子类化。这个模式叫 type token pattern，Spring 用 `ParameterizedTypeReference` 类型支持它。**
> `ParameterizedTypeReference` 是**抽象类，因此必须被子类化**；上面那段看似是一个实例变量的代码，**实际上是一个匿名子类**，它能在运行时回答「你的泛型参数是什么？」→ `Resources<Movie>`。`RestTemplate` 借此正确绑定返回的 JSON 值。

> [!note] HAL 链接遍历的样板问题
> HAL 风格链接很理想，因为**一个链接接着一个，形成链条**：解析某个资源就是**顺着链一路 hop 过去**。
> 但若从 `/` 出发要到 `/actors/search/by-movie?movie=Cars`，**至少要三跳**：
> ① 取根资源 `/` 并找到 **search** 链接；② 找到按电影名查询的 finder 端点 **by-movie** 的 search 链接；③ 真正执行搜索并传入请求参数 **Cars**。
> 这是直观但相当样板化的代码 —— **Spring HATEOAS 提供方便的 `Traverson` 客户端**，你给它一个 **link path**，它替你跟随链接并产出最终结果。

> [!tip] Traverson 的来历
> 这个 Spring Java 客户端**受同名 JavaScript 库启发**，所以这个能力**浏览器端也一样可用**！

**Example 6-22. 用配置好的 RestTemplate 配一个 Traverson 客户端**（原样保留）：

```java
@Configuration
public class TraversonConfiguration {
 private int port;
 private URI baseUri;
 //@formatter:off
 @EventListener
 public void embeddedPortAvailable(
    EmbeddedServletContainerInitializedEvent e) {
  this.port = e.getEmbeddedServletContainer().getPort();
  this.baseUri = URI.create("http://localhost:" + this.port + '/');
 }
 //@formatter:on
 @Bean
 @Lazy
 Traverson traverson(RestTemplate restTemplate) {
  Traverson traverson = new Traverson(this.baseUri, MediaTypes.HAL_JSON);
  traverson.setRestOperations(restTemplate);
  return traverson;
 }
}
```

- 配置三要素：**base URI** + **你希望客户端处理的 MediaType 实例**（这里是 `MediaTypes.HAL_JSON`）+ **委派底层 HTTP 调用的 RestTemplate 实例**。
- 拿到端口的技巧：监听 **`EmbeddedServletContainerInitializedEvent`**，从事件里取 **`getEmbeddedServletContainer().getPort()`**（测试里用 `server.port=0` 随机端口启动）。

**Example 6-23. 用 Traverson 跟随链接链**（原样保留关键片段）：

```java
@Test
public void testTraverson() throws Exception {
 String nameOfMovie = "Cars";
 Resources<Actor> actorResources = this.traverson
  .follow("actors", "search", "by-movie")
  .withTemplateParameters(Collections.singletonMap("movie", nameOfMovie))
  .toObject(new ParameterizedTypeReference<Resources<Actor>>() {
  });
 actorResources.forEach(this.log::info);
 assertTrue(actorResources.getContent().size() > 0);
 assertEquals(
  actorResources.getContent().stream()
   .filter(actor -> actor.fullName.equals("Owen Wilson"))
   .collect(Collectors.toList()).size(), 1);
}
```

> [!note] `Traverson#follow` 的作用
> 它**把遍历一串链接的苦差事化于一役**，必要时**替换 URI 参数模板里的相应部分**；并且与 `RestTemplate` 一样**接受 `ParameterizedTypeReference<T>` 参数**。

#### Summary（p271）

> [!question] 自测
> 1. Richardson 成熟度模型 4 级的名称与各自含义？为什么说「用现代 REST 框架把一切都做错也大概率落在 level 2」？
> 2. level 2 → level 3 的关键跨越是什么（`rel` 成为契约意味着什么）？
> 3. `@RequestMapping` 类级/方法级路径的相对关系？
> 4. 三种异步返回类型的语义差异（`Callable` / `WebAsyncTask` / `DeferredResult`）？
> 5. Protocol Buffers 的 offset 为什么能让「老客户端 + 新服务」互操作？
> 6. `@ExceptionHandler` 与 `@ControllerAdvice` 的适用边界？
> 7. `application/vnd.error` 与 `VndError(s)` 的目的？
> 8. 为什么 content type 不够、还需要 schema？
> 9. API 版本化的三种实现 + 各自 curl 验证命令。
> 10. Spring RESTDocs 相对 Swagger 的优势？一句话说明 mediation：「map vs territory」。
> 11. 为什么泛型擦除让 `Resources<Movie>.class` 不可能，而 `ParameterizedTypeReference` 能解决？

---

### Chapter 7. Routing（p272）

> [!abstract] 本章要解决的问题
> **云原生系统是动态的：服务随需求而来、随需求而去。** 服务必须能发现并与其他服务通信 —— 哪怕某个实例消失、或系统新增了容量。
> **不能依赖固定 IP：IP 地址把客户端与服务耦合死。** 我们需要一层**间接（indirection）**，以获得动态重路由的灵活性。

#### 为什么 DNS 不是好选择（p272-273）

| DNS 的问题 | 说明 |
|---|---|
| **缓存导致解析到陈旧 IP** | DNS 受益于客户端缓存，缓存意味着客户端可能「resolve」到**已经不存在的 IP**。可以用**低 TTL** 快速失效这些缓存，但代价是**必然花大量时间反复解析 DNS 记录** |
| **云环境里解析路径变长** | 请求必须**离开云再经路由器回来** |
| **multihomed DNS 带来实现复杂度** | 很多云厂商支持多宿主 DNS 解析（一个私有地址 + 一个公网地址）。云内服务间调用**快速、高效、几乎免费**（就带宽等 provider 收费而言），但这**要求你的代码库意识到 DNS 方案的复杂性**，且**很难在开发者的本地环境里复现** |
| **协议太简单** | DNS **没有能力回答关于系统状态或拓扑的基本问题**。若实例挂了，客户端会**阻塞** —— 除非你按 Michael Nygard《**Release It!**》（Pragmatic Programmers）的建议设了**激进的客户端超时**。**但大多数人没设。** |

> [!question] 原文 Pop quiz（很值得自测）
> **Java 的 `java.net.URLConnection` 的默认超时是多少？你确定你已经在所有代码里配好了适当的客户端超时吗？**
> （提示性结论：默认是没有超时的 —— 这是分布式系统里最常见的阻塞源。）

**DNS 负载均衡的额外问题**：

| 问题 | 说明 |
|---|---|
| 负载均衡器是**又一件要管理的运维基础设施**（通常是别的团队管） | 它有能力上限 |
| 普通 LB 能做 **round-robin**，多数还能做 **sticky sessions**（按 `JSESSIONID` 之类 common header 把客户端钉在某个节点） | 但**一旦要做更复杂的事就崩了**：想按 **OAuth Access token** 或 **JWT** 而不是 `JSESSIONID` 来钉？想做有状态的事（如在特定节点上流式传输视频 —— 这**没法真正负载均衡**）但又没有 HTTP session 的概念？ |
| **池中所有节点都必须可路由** | 但**有时我们根本不希望服务通过 DNS 可达**！**隐蔽式安全根本不算安全**，但我们应该**始终尽量把公开暴露的表面降到最小** |
| **节点必须被正确驱逐** | 即使允许客户端直连节点，也必须保证**生病的节点被从负载均衡 ensemble 中正确剔除**，否则客户端会被路由到处理不了请求的节点。**并非所有 LB 都聪明到能做到这点**：有些能查询服务实例的健康（依据响应状态码剔除节点 —— **你可能会用 Spring Boot 的 `/health` Actuator 端点**） |
| **某些平台会缓存首次解析的 IP** | 例如 **JVM** 有库会缓存 DNS 首次解析的 IP 并在后续连接中复用。整体上这是个好主意，但**会挫败 DNS 负载均衡** |
| **虚拟负载均衡器（virtual load balancer）** | 能绕开部分限制（它充当某种 proxy），**但仍解决不了最大的问题** |

> [!warning] 最大的问题（本章核心论点）
> **所有集中式负载均衡器都对你的系统状态与工作负载一无所知。**
> 即便一个理想的 round-robin DNS 负载均衡器，也只会把**初始连接**分发到不同服务，而**未必分发了工作负载本身**。**请求是不平等的**：有些客户端消耗更多资源、处理耗时更长。若没有智能的负载均衡策略，**就会压垮某些节点而让另一些闲置**。
> **结论一句话：Routing 往往是一个编程问题（routing is (often) a programming discussion），而 DNS 并不适合。**

#### The DiscoveryClient Abstraction（p274）

目标：**从服务 ID 到「该服务可用的主机与端口（节点）」的逻辑映射**。**服务注册表（service registry）**正好匹配这个需求。

> [!note] 服务注册表的本质
> **A service registry, ultimately, is like a phone book for the cloud.** —— 云的电话簿：一张服务实例的表，并提供一个 API。
> - 「并非所有服务注册表都生而平等」，它们都受物理与 **CAP theorem** 约束：**consistency、availability、partitionability 三者不可兼得**。
> - 评估维度：① 在 CAP 三角形上落在哪；② 除核心功能外还有什么能力：**是否支持安全与加密？能否当作 key/value store 来集中配置**（还是应该像第 3 章那样用 Spring Cloud Config Server？）
> - 有些注册表（如 **Hashicorp Consul**）**可以充当 DNS 服务器**，供无法改造的客户端使用。
> - **主要缺点：它们对应用代码有侵入性** —— 你的代码必须意识到注册表并与之协作。

**Spring Cloud 的 `DiscoveryClient` 抽象**：让客户端易于对接不同类型的服务注册表，且**可以轻松切换实现**；Spring Cloud 把它插入技术栈的各个部分，**使用起来几乎透明**。

| 生产可用的 `DiscoveryClient` 实现 |
|---|
| **Cloud Foundry** |
| **Apache Zookeeper** |
| **Hashicorp Consul** |
| **Netflix Eureka** |
| （至少一个**非生产可用**的实现：**ETCD**） |

**Example 7-1. `DiscoveryClient` 抽象**（原样保留）：

```java
package org.springframework.cloud.client.discovery;
import java.util.List;
import org.springframework.cloud.client.ServiceInstance;
public interface DiscoveryClient {
 String description();
 ServiceInstance getLocalServiceInstance();
 List<ServiceInstance> getInstances(String var1);
 List<String> getServices();
}
```

> [!note] 关键约定
> - 概念上 **`DiscoveryClient` 是只读的**。
> - **有些注册表需要客户端自己注册** —— 各种 `DiscoveryClient` 实现会在**应用启动时替你完成**。
> - **但 Cloud Foundry 的 `DiscoveryClient` 实现不需要客户端自己注册** —— 因为 **CF 本来就知道服务跑在哪个 host 与 port 上，它就是那个把服务放过去的平台本身！**

> [!tip] 选型建议（原书 TIP）
> 本书本章看 **Netflix Eureka**：它在 Netflix 已在大规模下稳定运行多年，且**完全用 Spring Boot 就能安装运行**，便于应用开发。
> 但**不要轻率地自己配置 Eureka**：安全、扩展、冗余方面**已有验证配方的价值很大** —— 例如使用 **Pivotal Cloud Foundry / PWS 上基于 Spring Cloud Services 的 Netflix 安装**。

##### 搭建 Eureka 服务注册表（Example 7-2 / 7-3）

依赖：**`org.springframework.cloud : spring-cloud-starter-eureka-server`**。

```java
package demo;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;
@EnableEurekaServer
@SpringBootApplication
public class EurekaServiceApplication {
 public static void main(String args[]) {
  SpringApplication.run(EurekaServiceApplication.class, args);
 }
}
```

**Example 7-3. 简单 Eureka 服务注册表的配置**（原样保留）：

```properties
server.port=${PORT:8761}
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
eureka.server.enable-self-preservation=false
```

| 配置 | 说明 |
|---|---|
| `server.port=${PORT:8761}` | 常见约定是**在 8761 端口**上启动注册表 |
| `eureka.client.register-with-eureka=false` | **不想让 Eureka 尝试注册到自己** |
| `eureka.server.enable-self-preservation=false` | **self-preservation mode**：若在一段时间内有相当比例的已注册实例停止发送心跳，Eureka 会**假定问题出在网络上，并不注销那些没响应的服务**。**留 true 可能是个好主意**，但也意味着：**如果你只有很少几个实例**（在本机用几个节点跑示例时必然如此），**实例注销时你将看不到预期的行为** |

> [!warning] 原文警告（原样精神）
> **这不是生产可用的配置！** 为了让事情跑起来、为了演示概念，我们便利地回避了很多东西。生产环境你必须照顾这些：Netflix Eureka **能**满足你的用例，**但这不总是意味着 clustering 之类的事很容易**。希望你在用能把这类运维自动化掉的平台（如 Cloud Foundry）。

> [!info] 建议复习原书图表：第 278 页 - 图 7-1 A default, bare-bones Eureka service registry
> **核心结论：默认 Eureka 控制台（鼠标移到 Spring 叶子上会有动画）能直接看到当前注册的实例 —— 注册表就是系统的「神经系统」。**
> 书中原话：**Eureka will be the nervous system for our REST services: other services will talk to each other through Eureka.**
> 另注：此时注册表**并不高可用**，在生产里这是不可接受的；**Eureka 会时不时抛出血红色错误信息**，提醒你要配置 replica nodes，否则就是在制造一个非常脆弱的部署。

##### 注册一个服务（Example 7-4 / 7-5）

依赖：**`org.springframework.cloud : spring-cloud-starter-eureka`**（提供 Spring Cloud `DiscoveryClient` 对 Eureka 的实现）+ **`spring-boot-starter-web`**。

**Example 7-4. 返回 greeting 的简单 REST API**（原样保留）：

```java
package com.example;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.*;
import javax.servlet.http.HttpServletRequest;
import java.util.Collections;
import java.util.Map;
import java.util.Optional;
@EnableDiscoveryClient
@SpringBootApplication
public class GreetingsServiceApplication {
 public static void main(String[] args) {
  SpringApplication.run(GreetingsServiceApplication.class, args);
 }
}
@RestController
class GreetingsRestController {
 @RequestMapping(method = RequestMethod.GET, value = "hi{name}")
 Map<String, String> hi(
  @PathVariable String name,
  @RequestHeader(value = "X-CNJ-Name", required = false)
          Optional<String> cn) {
  String resolvedName =  cn.orElse(name);
  return Collections.singletonMap("greeting", "Hello, " + resolvedName + "!");
 }
}
```

**Example 7-5. `bootstrap.properties`**（原样保留）：

```properties
spring.application.name=greetings-service  
server.port=${PORT:0}  
eureka.instance.instance-id=\  
 ${spring.application.name}:${spring.application.instance_id:${random.value}}
```

| 行 | 说明 |
|---|---|
| `spring.application.name=greetings-service` | 应用将以 **greetings-service** 的名字被注册 |
| `server.port=${PORT:0}` | 在**随机端口**上启动 |
| `eureka.instance.instance-id=...${random.value}` | **每个注册的服务用什么可区分的 ID？** Spring Cloud 会给一个有用的、节点特定的默认值；这里**覆盖默认 ID 以保证唯一** |

> [!note] 为什么这些值放在 `bootstrap.properties`
> Spring Cloud 会像 Spring Boot 一样遵从 `application.{yml,properties}` 里的值，**但它需要在应用生命周期更早的时候拿到某些值** —— 例如 Spring Cloud Config Server 的地址，就应该放在 **`bootstrap.properties`**（呼应第 3 章）。

> [!info] 建议复习原书图表：第 281 页 - 图 7-2 Eureka, now with registered instances!
> **核心结论：启动几个 greetings-service 实例后刷新 Eureka 控制台，就能看到新注册的实例 —— 它们正在广播自己的存在，可供其他服务消费。**

##### 客户端侧：直接使用 DiscoveryClient（Example 7-6，p282）

```java
@Component
public class DiscoveryClientCLR implements CommandLineRunner {
 private final DiscoveryClient discoveryClient;
 private Log log = LogFactory.getLog(getClass());
 @Autowired
 public DiscoveryClientCLR(DiscoveryClient discoveryClient) {
  this.discoveryClient = discoveryClient;
 }
 @Override
 public void run(String... args) throws Exception {
  this.log.info("localServiceInstance");
  this.logServiceInstance(this.discoveryClient.getLocalServiceInstance());
  String serviceId = "greetings-service";
  this.log.info(String.format("registered instances of '%s'", serviceId));
  this.discoveryClient.getInstances(serviceId)
   .forEach(this::logServiceInstance);
 }
 private void logServiceInstance(ServiceInstance si) {
  String msg = String.format("host = %s, port = %s, service ID = %s",
   si.getHost(), si.getPort(), si.getServiceId());
  log.info(msg);
 }
}
```

> [!note] 客户端负载均衡的本质
> `DiscoveryClient` 让「与注册表交互并枚举所有已注册实例」变得简单。**如果注册的服务有多个实例，那么选择一个具体实例的责任就落在我们身上。**
> - 从返回的实例里**随机选** = **effective round-robin load balancing**。
> - 也可能想做**利用应用与实例感知**的事，如 **weighted-response load balancing**。
> - **不论什么策略，只需要在代码里描述一次，之后每次服务调用都复用它 —— 这就是 client-side load balancing 的本质。**

##### Netflix Ribbon（Example 7-7，p283）

**Netflix Ribbon 是一个客户端负载均衡库**，支持不同策略（round-robin、weighted-response），**但真正的威力在于其可扩展性**。

```java
@Component
public class RibbonCLR implements CommandLineRunner {
 private final DiscoveryClient discoveryClient;
 private final Log log = LogFactory.getLog(getClass());
 @Autowired
 public RibbonCLR(DiscoveryClient discoveryClient) {
  this.discoveryClient = discoveryClient;
 }
 @Override
 public void run(String... args) throws Exception {
  String serviceId = "greetings-service";
  List<Server> servers = this.discoveryClient.getInstances(serviceId).stream()
   .map(si -> new Server(si.getHost(), si.getPort()))
   .collect(Collectors.toList());
  IRule roundRobinRule = new RoundRobinRule();
  BaseLoadBalancer loadBalancer = LoadBalancerBuilder.newBuilder()
   .withRule(roundRobinRule).buildFixedServerListLoadBalancer(servers);
  IntStream.range(0, 10).forEach(i -> {
   Server server = loadBalancer.chooseServer();
   URI uri = URI.create("http://" + server.getHost() + ":" + server.getPort()
    + "/");
   log.info("resolved service " + uri.toString());
  });
 }
}
```

> [!tip] 但这个例子「很繁琐」—— Spring Cloud 已经自动集成好了
> Spring Cloud **在框架的各个层次自动集成了客户端负载均衡**，其中一个特别有用的例子是 **Spring 的 `RestTemplate` 的 autoconfiguration**。
> `RestTemplate` 支持 **interceptors** 来在发出 HTTP 请求的前后做处理；可以用 Spring Cloud 的 **`@LoadBalanced`** 拦截器来示意 Spring Cloud：**请为这个 RestTemplate 配一个 Ribbon-aware 的负载均衡拦截器**。

**Example 7-8. `LoadBalancedRestTemplateConfiguration`**（原样保留）：

```java
@Configuration
public class LoadBalancedRestTemplateConfiguration {
 @Bean
 @LoadBalanced
 RestTemplate restTemplate() {
  return new RestTemplate();
 }
}
```

> [!note] `@LoadBalanced` 是什么
> 它是一个 **qualifier 注解**：Spring 用这类注解来**消除 bean 定义的歧义，并给某些 bean 打标记以便后续处理**。此处**给这个 `RestTemplate` 实例打标记，表示它需要被配置负载均衡拦截器**。

**Example 7-9. 使用负载均衡的 RestTemplate**（原样保留）：

```java
@Component
public class LoadBalancedRestTemplateCLR implements CommandLineRunner {
 private final RestTemplate restTemplate;
 private final Log log = LogFactory.getLog(getClass());
 @Autowired
 public LoadBalancedRestTemplateCLR(@LoadBalanced RestTemplate restTemplate) {
  this.restTemplate = restTemplate;
 }
 @Override
 public void run(String... strings) throws Exception {
  Map<String, String> variables = Collections.singletonMap("name",
   "Cloud Natives!");
  ResponseEntity<JsonNode> response = this.restTemplate.getForEntity(
   "//greetings-servicehi{name}", JsonNode.class, variables);
  JsonNode body = response.getBody();
  String greeting = body.get("greeting").asText();
  log.info("greeting: " + greeting);
 }
}
```

| 要点 | 说明 |
|---|---|
| `@LoadBalanced` 用在**两处** | **bean producer 处**与**注入点处**用同一个 qualifier 注解 |
| 主机位置写什么 | **不再写 DNS 地址，而是写服务 ID**（`greetings-service`）；负载均衡器会**取出请求的 URI，把 host 当作一个服务 ID** 交给配置的 `DiscoveryClient`（此处是 Eureka）解析，并用 **Netflix Ribbon** 做负载均衡 |

#### Cloud Foundry Route Services（p286）

> [!note] 为什么还需要平台级方案
> 客户端负载均衡给了我们对路由决策的很大控制权，作为开发者也更容易在代码里指定路由逻辑；路由是**我们服务体系内部的**，要改就改，**不必担心影响其他消费该服务的方**。
> **但期望所有第三方客户端都用 Netflix Ribbon、按同样方式消费你的 API，是不现实的** —— 尤其在搭建**响应客户端请求的边缘服务**时（请求来自任意数量、任意种类的设备与体验）。**iOS 客户端不会想用 Apache Zookeeper 和 Netflix Ribbon 来完成它的工作。**
> → 此时**立一个中介服务**处理请求、处理路由、再转发到下游服务会很有用；而且**这类组件适用于所有类型的服务，不论实现语言**。

**Route service 的定义**：Cloud Foundry 支持的一种特殊组件 —— 它给出**客户端负载均衡的大部分好处**，同时提供一个**强制执行路由行为的集中式组件**。

| 事实 | 说明 |
|---|---|
| 它在 CF 里的定位 | 与 buildpacks、applications、service brokers 并列，是 **CF 的另一个 extension plane**，你可以自行开发并插入平台 |
| 本质 | **一个 HTTP 服务**：接收针对**某个 host 与 domain** 的全部 HTTP 请求，然后**对它做任何它想做的事** —— 处理、转换或转发 |
| 约束 1 | **必须同时支持 HTTP 和 HTTPS** |
| 约束 2 | **CF 目前不支持把 route service 一个接一个地串起来（chaining）** |
| 约束 3 | CF 把 route service 当作**另一种 user-provided service** 对待；与本书讨论过的其他 user-provided service 不同 —— **route service 与应用之间的连接是按应用的 hostname 与 domain 指定的，而不是按应用名** |

**Example 7-10. `RouteServiceApplication`：配置一个「信任一切、忽略错误」的 RestTemplate**（原样保留）：

```java
@SpringBootApplication
public class RouteServiceApplication {
 public static void main(String[] args) {
  SpringApplication.run(RouteServiceApplication.class, args);
 }
 @Bean
 RestTemplate restOperations() {
  RestTemplate restTemplate = new RestTemplate(
   new TrustEverythingClientHttpRequestFactory()); 
  restTemplate.setErrorHandler(new NoErrorsResponseErrorHandler()); 
  return restTemplate;
 }
 private static class NoErrorsResponseErrorHandler extends
  DefaultResponseErrorHandler {
  @Override
  public boolean hasError(ClientHttpResponse response) throws IOException {
   return false;
  }
 }
 private static final class TrustEverythingClientHttpRequestFactory extends
  SimpleClientHttpRequestFactory {
  private static SSLContext getSslContext(TrustManager trustManager) {
   try {
    SSLContext sslContext = SSLContext.getInstance("SSL");
    sslContext.init(null, new TrustManager[] { trustManager }, null);
    return sslContext;
   }
   catch (KeyManagementException | NoSuchAlgorithmException e) {
    throw new RuntimeException(e);
   }
  }
  @Override
  protected HttpURLConnection openConnection(URL url, Proxy proxy)
   throws IOException {
   HttpURLConnection connection = super.openConnection(url, proxy);
   if (connection instanceof HttpsURLConnection) {
    HttpsURLConnection httpsConnection = (HttpsURLConnection) connection;
    SSLContext sslContext = getSslContext(new TrustEverythingTrustManager());
    httpsConnection.setSSLSocketFactory(sslContext.getSocketFactory());
    httpsConnection.setHostnameVerifier((s, session) -> true);
   }
   return connection;
  }
 }
 private static final class TrustEverythingTrustManager implements
  X509TrustManager {
  @Override
  public void checkClientTrusted(X509Certificate[] x509Certificates, String s)
   throws CertificateException {
  }
  @Override
  public void checkServerTrusted(X509Certificate[] x509Certificates, String s)
   throws CertificateException {
  }
  @Override
  public X509Certificate[] getAcceptedIssuers() {
   return new X509Certificate[0];
  }
 }
}
```

> [!warning] 安全提示
> 这段代码（作者 **Ben Hale**）的用意是：**既然要接收并原样透传所有入站 HTTP/HTTPS 请求，就配置 RestTemplate 信任一切并忽略错误。** 这是**演示用的透传代理**，生产环境不应照抄「trust everything」。

**Example 7-11. Route Service 的 Controller**（原样保留）：

```java
@RestController
class Controller {
 private static final String FORWARDED_URL = "X-CF-Forwarded-Url";
 private static final String PROXY_METADATA = "X-CF-Proxy-Metadata";
 private static final String PROXY_SIGNATURE = "X-CF-Proxy-Signature";
 private final Log logger = LogFactory.getLog(this.getClass());
 private final RestOperations restOperations;
 @Autowired
 Controller(RestTemplate restOperations) {
  this.restOperations = restOperations;
 }
 @RequestMapping(headers = { FORWARDED_URL, PROXY_METADATA, PROXY_SIGNATURE })
 ResponseEntity<?> service(RequestEntity<byte[]> incoming) {
  this.logger.info("incoming request: " + incoming);
  HttpHeaders headers = new HttpHeaders();
  headers.putAll(incoming.getHeaders());
  headers.put("X-CNJ-Name", Collections.singletonList("Cloud Natives"));
  URI uri = headers
   .remove(FORWARDED_URL)
   .stream()
   .findFirst()
   .map(URI::create)
   .orElseThrow(
    () -> new IllegalStateException(String.format("No %s header present",
     FORWARDED_URL)));
  RequestEntity<?> outgoing = new RequestEntity<>(
   ((RequestEntity<?>) incoming).getBody(), headers, incoming.getMethod(), uri);
  this.logger.info("outgoing request: {}" + outgoing);
  return this.restOperations.exchange(outgoing, byte[].class);
 }
}
```

| 步骤 | 说明 |
|---|---|
| CF 传入的自定义 header | **`X-CF-Forwarded-Url`**、**`X-CF-Proxy-Metadata`**、**`X-CF-Proxy-Signature`** —— 为入站请求提供上下文 |
| `@RequestMapping(headers = {...})` | **用这些 header 的存在与否作为 selector**，决定这个 route service 是否该处理该请求 |
| 解析目标 URI | 从 header 里**取出** `X-CF-Forwarded-Url` 并转成 URI |
| 转发 | 把入站请求适配成一个出站请求，用 `RestTemplate` 执行 |

> [!note] 可以做的事（远不止日志）
> **预处理请求并处理认证**、**把一种认证适配成另一种**、**插入限流（rate limiting）逻辑**、**借客户端负载均衡以某种方式转发**、**对进入系统的请求做计量（metering）**，或者纯粹当作**一种通用的服务级 interstitial**，用全局状态或请求上下文（比如用户的 clickstream 信息）**丰富请求体**。

> [!tip] 不必自己写代码的部分
> 计量、限流、认证等很多你想做的事**都是通用关注点，不一定要写代码**。**API gateway 类产品（如 Apigee）已经很好地覆盖**，而且它们**也发行了一个 Cloud Foundry route service 供你配置**。**Apigee API gateway 连到你的 Apigee 账号，你在那里集中配置的所有策略都会自动应用到你的请求上。**

**Example 7-12. 把应用连接到 route service**（原样保留，PWS 域名默认 `cfapps.io`）：

```bash
cf create-user-provided-service route-service -r  https://my-route-service.cfapps.io
cf bind-route-service cfapps.io route-service -hostname  my-downstream-service 
```

| 命令 | 说明 |
|---|---|
| `cf create-user-provided-service route-service -r <url>` | 创建一个 **user-provided route service**，指向我们已部署的 route-service 的 URL |
| `cf bind-route-service cfapps.io route-service -hostname my-downstream-service` | 把这个 route service 绑定到**任何路由为 `http://my-downstream-service.cfapps.io` 的应用** |

验证：访问几次 downstream-service，然后 **`cf logs --recent route-service`** 查看反映请求的日志输出。

> [!warning] 原文笔误 / 排版标注
> 第 292 页正文有一句明显排版错误：「Using a route service is fairly straightforward, but not exactly the same as using **any of the other types of route services**」—— 按上下文应为 **any of the other types of user-provided services**。此处如实标注。

#### Summary（p292）

> [!note] 结论
> 对以 HTTP 部署的服务而言（**并没有规定必须如此**！），**routing 是一个关键关注点，当服务生命周期是动态的、服务拓扑会变化时，它变得更加重要**。
> 目标的两个看似冲突的方面：
> ① **对外部同质客户端**：希望投射出「服务在固定的、众所周知的位置可用」的表象；
> ② **对服务内部通信**：保留完全的灵活性。
> **通过一点周全的思考，加上本章描述的一些实践，这两个看似冲突的关注点是可以同时达成的。**

---

### Chapter 8. Edge Services（p293）

> [!abstract] 本章要解决的问题
> 微服务不是活在真空里 —— 它们最终服务于客户端。客户端种类繁杂：HTML5、Android、iOS、PlayStation/XBox、智能电视……如今**几乎任何有 MAC 地址（且借 ARP 的魔法有 IP 地址）的东西**都可能成为你服务的客户端。**任何东西**（新加坡的道路采集传感器数据喂给云端大脑做交通疏导；地球上甚至有带着联网器官走来走去的人）。

客户端在**多个能力维度**上存在差异，决定了它们能处理或对话的 payload 与服务类型：

| 维度 | 表现 |
|---|---|
| 内存/处理能力有限 | 影响客户端能承载多少内容 |
| 需要**特定的 content type 或编码** | — |
| 需要**不同的文档模型**（有的层次化、有的扁平） | 针对不同客户端优化 |
| **屏幕空间**有限 | 需要**增量加载**而不是一次全给 |
| 交付方式 | 对某些客户端，**流式或分块（chunked）**更高效 |
| 用户交互 | **可能改变所需的响应**：影响 metadata 字段、交付方式、交互模型等 |

> [!warning] 核心判断（本章立论）
> **为一个拥有相当数量微服务的系统里「每一个微服务」去改造以适配每一个新客户端，成本高得离谱，且会引入迅速失控的复杂度。**
> 我们的目标应当是**保持敏捷、掌握自己的命运** —— 于是**把这些关注点放到一个中介服务里处理，即 edge service（边缘服务）**。

> [!note] Edge service 的定义与位置
> Edge services 是**应用请求的 doorway（门口）**。它们处在**令人羡慕的位置**，既适合处理**客户端特有的关注点**，也适合处理**跨服务的关注点**：**安全（认证与授权）、限流与计量、路由**（路由/过滤/API 转换/客户端适配器 API/服务代理等，详见第 7 章）。

#### The Greetings Service（p295）

本章用两个服务做实验：**一个简单的 REST 服务 `greetings-service`** + **一个 Eureka 服务注册表**。

**Example 8-1. 在 service-registry 模块里搭一个简单 Eureka server**（原样保留）：

```java
package demo;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;
@EnableEurekaServer
@SpringBootApplication
public class EurekaServiceApplication {
 public static void main(String args[]) {
  SpringApplication.run(EurekaServiceApplication.class, args);
 }
}
```

依赖：**`org.springframework.cloud : spring-cloud-starter-eureka-server`**。

**Example 8-2. service-registry 模块的 `application.properties`**（原样保留）：

```properties
spring.application.name=eureka-service
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
eureka.server.enable-self-preservation=false
```

| 配置 | 说明 |
|---|---|
| `eureka.client.register-with-eureka=false` | **告诉 Eureka 不要注册到自己** |
| `eureka.server.enable-self-preservation=false` | 确保 **Eureka 在检测到节点未在阈值内响应时，不去激进地缓存集群信息**；**开发中方便，但生产里你可能要禁用它** |

> [!warning] 原文乱码标注
> 第 295-296 页该条说明文字在语料中出现抽取乱码：「if i d / d / di / i hi / i / h / h ld Thi i」，原文应为 “if it detects nodes are not responding within a certain threshold.”，已在表中还原。

运行 service-registry，**它会在端口 8761 起来**。

**Example 8-3. greetings-service 模块**（原样保留）：

```java
package greetings;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
@EnableDiscoveryClient
@SpringBootApplication
public class GreetingsServiceApplication {
 public static void main(String[] args) {
  SpringApplication.run(GreetingsServiceApplication.class, args);
 }
}
```

> [!note] 本章的组织技巧
> 本章会看到**同一个 REST API 的许多变体**，所以**用 Spring profile 来条件性地启用/禁用它们**。

**Example 8-4. 默认的 greetings 控制器**（原样保留）：

```java
package greetings;
import org.springframework.context.annotation.Profile;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RestController;
import java.util.Collections;
import java.util.Map;
@Profile({ "default", "insecure" })
@RestController
@RequestMapping(method = RequestMethod.GET, value = "greet{name}")
class DefaultGreetingsRestController {
 @RequestMapping
 Map<String, String> hi(@PathVariable String name) {
  return Collections.singletonMap("greeting", "Hello, " + name + "!");
 }
}
```

- 这是**没有指定任何其他 profile 时**运行的默认 greetings-service。
- 运行后它会**在 Eureka 中把自己注册为 `greetings-service`，默认在端口 8081 起来**。

#### A Simple Edge Service（p298）

目标：立一个**简单的客户端 API —— 一个 edge service**，名叫 **`greetings-client`**，充当**外部世界与下游服务之间的中介**。其他客户端（HTML5/iOS/Android 等）会跟它对话。

**Example 8-5. `GreetingsClientApplication`**（原样保留）：

```java
package greetings;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
@EnableDiscoveryClient
@SpringBootApplication
public class GreetingsClientApplication {
 public static void main(String[] args) {
  SpringApplication.run(GreetingsClientApplication.class, args);
 }
}
```

需求：需要一个**不同的端口**和一个 **`spring.application.name`**（这里用 **`greetings-client`**）。

**客户端负载均衡的工作流程（p298-299，必背）**：

```
@LoadBalanced RestTemplate 发起请求
  → Spring Cloud 贡献的 interceptor 预处理请求
     → interceptor 从 URI 中抽出 host（这里是服务 ID）
        → 交给 DiscoveryClient 在注册表中发现该服务的所有实例
           → 发现的实例交给 Netflix Ribbon 客户端负载均衡器
              → 决定请求应被路由到哪个节点
```

**Example 8-6. 第一个客户端端点**（原样保留）：

```java
package greetings;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Profile;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpMethod;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.client.RestTemplate;
import java.util.Map;
@Profile({ "default", "insecure" })
@RestController
@RequestMapping("/api")
class RestTemplateGreetingsClientApiGateway {
 private final RestTemplate restTemplate;
 @Autowired
 RestTemplateGreetingsClientApiGateway(
   @LoadBalanced RestTemplate restTemplate) { 
  this.restTemplate = restTemplate;
 }
 @GetMapping("/resttemplate/{name}")
 Map<String, String> restTemplate(@PathVariable String name) {
  //@formatter:off
  ParameterizedTypeReference<Map<String, String>> type =
      new ParameterizedTypeReference<Map<String, String>>() {};
  //@formatter:on
  ResponseEntity<Map<String, String>> responseEntity = this.restTemplate
   .exchange("http://greetings-servicegreet{name}", HttpMethod.GET, null,
    type, name);
  return responseEntity.getBody();
 }
}
```

> [!note] super type token pattern 的出处（原书 NOTE）
> **该模式通过类字面量捕获泛型参数，以绕过类型擦除的限制** —— 即 Java **在运行时不保留实例变量上的泛型参数**这一事实。
> **据我们所知，最早由 Neal Gafter 倡导**，他曾在 Sun 的 JDK 团队工作。（第 6 章也讲过同一模式。）

> [!warning] 但这样写会变得繁琐
> `RestTemplate` **让调用其他服务又快又方便 —— 但如果你只是偶尔调一两次，才方便**；**要做很多 REST 调用时，很快就变得乏味**。而我们的边缘服务**会调用很多不同的服务**，所以需要**简化构建客户端的工作**。

#### Netflix Feign（p301）

| 自建客户端的两难 | 说明 |
|---|---|
| 优点 | 可以写一个 API client 并复用，还可与别的团队共享以**降低他们的上手时间** —— 只要**有策略保持它与服务 API 一致**（第 15 章的 CDC-T） |
| 风险 | **客户端最终可能变得「太聪明」** —— 把本该在服务实现里的**业务逻辑烤进了客户端** |
| 另一诱惑 | 干脆用 RPC 技术而放弃 REST 的好处 —— **作者不鼓励这么做**，除非你有 REST 根本满足不了的特定用例 |
| 解法 | **用 Netflix Feign** |

> [!note] Feign 是什么
> Netflix 的库，**让「派生服务客户端」变得就像写一个接口定义加一些约定那么简单**，与 Spring Cloud 集成良好。
> 激活方式：在配置类（或带 `@SpringBootApplication` 的类）上加 **`@EnableFeignClients`**，并把 **`org.springframework.cloud : spring-cloud-starter-feign`** 加到 classpath。

**Example 8-7. `GreetingsClient` 接口**（原样保留）：

```java
package greetings;
import org.springframework.cloud.netflix.feign.FeignClient;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import java.util.Map;
@FeignClient(serviceId = "greetings-service")
interface GreetingsClient {
 @RequestMapping(method = RequestMethod.GET, value = "greet{name}")
 Map<String, String> greet(@PathVariable("name") String name); 
}
```

| 要点 | 说明 |
|---|---|
| `@FeignClient(serviceId = "greetings-service")` | **service ID 与 DiscoveryClient 抽象 + Netflix Ribbon 一起用于客户端负载均衡** |
| 用 Spring MVC 请求映射注解 | **用 `@RequestMapping` 指定该调哪些端点、如何调** —— 你习惯看到它出现在**服务实现**上，而不是客户端上！ |
| 返回值 | **用来决定如何 marshal 结果 —— 不再需要 super type token pattern** |

**Example 8-8. 在 edge service 里使用 Feign 客户端**（原样保留）：

```java
package greetings;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Profile;
import org.springframework.web.bind.annotation.*;
import java.util.Map;
@Profile("feign")
@RestController
@RequestMapping("/api")
class FeignGreetingsClientApiGateway {
 private final GreetingsClient greetingsClient;
 @Autowired
 FeignGreetingsClientApiGateway(GreetingsClient greetingsClient) {
  this.greetingsClient = greetingsClient;
 }
 @GetMapping("/feign/{name}")
 Map<String, String> feign(@PathVariable String name) {
  return this.greetingsClient.greet(name);
 }
}
```

> [!note] 用 Feign 时要用 `feign` profile 启动 greetings-client。
> **对服务的调用变成了一次方法调用，但底层仍然依赖 REST。客户端简单到不能再简单 —— 任何懂 Feign 的人都能很快看懂发生了什么。**

> [!note] 承上启下
> **API adapters 可能相当复杂且相当特定**；这些适配器是放置**无法被通用描述、无法应用于所有请求的客户端特定处理**的天然而然的位置。最终**「为客户端适配 API」的问题会开始诡异地像集成问题** —— 详见第 10 章的集成讨论。
> 另外，至此我们**方便地忽略了可靠的服务间调用需求** —— 详见第 12 章。

#### Filtering and Proxying with Netflix Zuul（p304）

> [!abstract] 从「客户端特定集成」到「通用关注点」
> 此前关注的是**与下游 REST 服务上特定端点的、客户端特定的集成**。但有**很多关注点更通用**：适用于**从某个主机发往某个（或某组）下游服务的所有请求**。
> 可以用 **microproxy —— Netflix Zuul** 来快速搭起处理**限流、代理等**的过滤器。

> [!note] 关于 Spring Cloud Gateway（原书 NOTE，写作时的状态）
> 当时有一个 Spring Cloud incubator 项目叫 **Spring Cloud Gateway**，目标是**基于 Spring Framework 5 reactive runtime 提供比 Zuul 更无缝的替代**；但**代码尚非 GA、也不稳定**。本书仍聚焦 **Netflix Zuul**，原因有二：**① 它工作得很好；② 它无处不在 —— 熟悉它对你日后改用 Spring Cloud Gateway 也有帮助**。

**Zuul 的量级事实（Zuul 架构师 Mikey Cohen 在 SpringOne Platform 2016 的演讲）**：

| 事实 | 数值 |
|---|---|
| 用途 | 服务于 **Netflix.com 的大部分前端**与**超过 1000 种设备类型**；是处理**数百种协议与设备版本排列组合**的适配层 |
| 部署规模 | 前置 **50 多个 AWS Elastic Load Balancers**；跨 **3 个 AWS region** 每天处理**数百亿次请求** |
| 集群 | 部署在 **20 多个生产 Zuul 集群**上，前置 **10 多个 origin 系统** |
| 一句话评价 | **Zuul is, in short, a workhorse component.** |

**Zuul filters 能做的事**：

- 内含**动态路由逻辑**、处理**负载均衡与服务保护**，并提供**调试与分析问题路径的工具**。
- 一个 Zuul 网关可以是**质量保证工具** —— 它提供**观察数据流穿过系统的单一位置**。
- 可为进入系统的请求**创建顶层上下文**：**geolocation、cookie propagation、token decryption**。
- 处理**认证**这类横切关注点；用于**请求或响应规范化**，处理设备特有的怪癖：**chunked encoding 要求、header 截断、URL encoding 修正**等。
- 是做**定向路由（targeted routing）**的理想位置（例如隔离特定/有问题的请求）；可用于**流量整形（traffic shaping）、全球路由、处理 dead-node 与 zone-failover 逻辑、检测并阻止攻击**。

> [!warning] 关键边界（必记）
> **所有这些可能性都明显是通用的 —— 它们适用于各种服务。Zuul 不是放置特定服务业务逻辑的正确位置。Keep business logic out of the edge tier.**
> 另一条：**Zuul filters 不同于传统的 servlet `Filter`。** 假定你过滤的是**被代理请求的结果**，而不是（特别地）**到 edge service 本身的请求**。

##### 启用 Zuul 代理（Example 8-9，p305）

依赖：**`org.springframework.cloud : spring-cloud-starter-zuul`**；在应用代码上加 **`@EnableZuulProxy`**。若你的服务注册在**有 Spring Cloud `DiscoveryClient` 实现配置**的服务注册表里，Spring Cloud 会**配合 DiscoveryClient 替你建立代理下游服务的路由**。

```java
@Configuration
@EnableZuulProxy
class ZuulConfiguration {
 @Bean
 CommandLineRunner commandLineRunner(RouteLocator routeLocator) { 
  Log log = LogFactory.getLog(getClass());
  return args -> routeLocator.getRoutes().forEach(
   r -> log.info(String.format("%s (%s) %s", r.getId(), r.getLocation(),
    r.getFullPath())));
 }
}
```

> [!note] `RouteLocator`
> 一个抽象，有若干有意思的实现；**若已配置了 DiscoveryClient，Spring Cloud 会配置一个能感知它的实现**。

启动顺序：先起 **service-registry** 与 **greetings-service**，就能在上面的输出里看到 **greetings-service** 可通过代理消费。
`greetings-client` 应在 **http://localhost:8082** 启动，于是你可以访问 **`http://localhost:8082/greetings-servicegreetWorld`** —— 其中 **context-path `greetings-service` 来自注册表中的服务 ID**。

##### 自定义路由（Example 8-10，p306）

```properties
zuul.routes.hi.path = lets**  
zuul.routes.hi.serviceId = greetings-service  
```

| 配置 | 说明 |
|---|---|
| `zuul.routes.hi.path` | **edge service 上应该被映射的路径** |
| `zuul.routes.hi.serviceId` | 映射到的**服务**（也可以不用 `serviceId`，而用 `.location` 指定一个完整 URL） |

本例把对 greetings-service 的请求（**从 `/` 到其下全部**）映射到 edge service 上的 **`lets*`**。启动应用后访问 **`http://localhost:8082/letsgreetWorld`**。

> [!tip] 路由配置的最佳存放位置与动态刷新
> 这些路由**非常适合放在 Spring Cloud Config Server 里**，之后**可以更新而不用重启 edge service** —— 你可以强制 Zuul **动态重载它们**。
>
> **方式一（Spring Cloud refresh 端点）**：改 Config Server 里的配置 → **提交**（Subversion 或 Git）→ 向 refresh 端点发**空 HTTP POST**（`curl -d{} http://localhost:8082/refresh`）或向 **Spring Cloud event bus**（`/bus/refresh`）发 → 这会发布一个 **`RefreshScopeRefreshedEvent`**，**Zuul 机制中的组件会响应它并重新配置自己**。
>
> **方式二（`/routes` Actuator 端点，图 8-1）**：Zuul 自动为你配置。
> - **HTTP GET** → 返回已配置的路由；
> - **HTTP POST** → **触发一次配置刷新**。
> 相比 refresh 端点，它的优势是**只作用于 Zuul 路由**，**不会波及其他（可能更重的）基础设施**。

> [!info] 建议复习原书图表：第 307 页 - 图 8-1 The Zuul routes from the routes endpoint
> **核心结论：`/routes` 一个端点同时承担「查看路由」与「强制刷新路由」两个动作（GET/POST），是边缘层做动态路由的最小运维面。**

> [!note] 自动失效机制
> **Zuul 还会根据 `DiscoveryClient` 发布的 `HeartbeatEvent` 事件来失效并重新配置现有路由** —— 若某个节点从 Eureka（或任何其他通过 DiscoveryClient 支持的服务注册表）注销，**Zuul 会从自己的配置中移除该路由**。
> 若你也有依赖这些路由的内部状态，可以**直接监听这些事件**并按需响应（Example 8-11）。

**Example 8-11. `RoutesListener`（原样保留）**：

```java
@Component
class RoutesListener {
 private final RouteLocator routeLocator;
 private final DiscoveryClient discoveryClient;
 private Log log = LogFactory.getLog(getClass());
 @Autowired
 public RoutesListener(DiscoveryClient dc, RouteLocator rl) {
  this.routeLocator = rl;
  this.discoveryClient = dc;
 }
 @EventListener(HeartbeatEvent.class)
 public void onHeartbeatEvent(HeartbeatEvent event) {
  this.log.info("onHeartbeatEvent()");
  this.discoveryClient.getServices().stream().map(x -> " " + x)
   .forEach(this.log::info);
 }
 @EventListener(RoutesRefreshedEvent.class)
 public void onRoutesRefreshedEvent(RoutesRefreshedEvent event) {
  this.log.info("onRoutesRefreshedEvent()");
  this.routeLocator.getRoutes().stream().map(x -> " " + x)
   .forEach(this.log::info);
 }
}
```

| 监听的事件 | 来源 |
|---|---|
| **`HeartbeatEvent`** | 由 **DiscoveryClient 机制**发布 |
| **`RoutesRefreshedEvent`** | 由 **Zuul 路由机制**专门发布 |

##### CORS：一个 `javax.servlet.Filter`（Example 8-12，p309-312）

> [!note] 何时该写 ZuulFilter 而不是普通 Filter
> 普通 servlet `Filter` **对进入 edge service 的所有请求都生效，包括所有进入 Zuul（以及 Spring Boot 自动为你接好的 Zuul Servlet）的请求**。
> **但 Servlet API 对我们正在调用哪个被代理的下游服务没有具体认知；如果我们想要拥有这种感知的可能性，就需要写一个 Zuul filter。**

**问题背景**：简单应用里可以把 JavaScript 与 HTML5 资产**和暴露 Zuul 代理的应用放在一起**；但更成熟的应用里，**静态客户端代码大概会放在 CDN**。问题来了：**从 JavaScript 代码到包含代理的 edge service 的调用，会撞上跨站请求伪造保护** —— 因为 JavaScript 代码活在**沙箱**里，**无法向自己 origin 域之外发请求**。

唯一的绕法：在 edge service 上暴露以下 header，明确允许从 HTML5 客户端到 edge service 的请求：

| header |
|---|
| **`Access-Control-Allow-Headers`** |
| **`Access-Control-Allow-Methods`** |
| **`Access-Control-Allow-Origin`** |
| （可选）**`Access-Control-Max-Age`** |

> [!note] 为什么不直接改所有下游服务
> 可以把 HTML5 客户端的请求直接路由到服务注册表里的每个服务，但那样**我们就得改造每一个下游微服务、把访问控制 header 加进去**；想看到它反映在下游服务里，就得**请每一个相关团队更新他们的代码**。这可能**耗时极久，而且在此期间我们会失去当初转向微服务所追求的那个自主性**。
> → **改为在 edge service 上配置一个 filter 替我们做这件事。**

> [!warning] 简单方案（`*`）的局限
> 最直接的做法是用 `*` 允许所有请求，但有局限：**如果 CORS 请求包含 cookie，JavaScript 代码里必须指定 `withCredentials: true`，且服务必须返回 `Access-Control-Allow-Credentials: true`。即便如此，我们的请求对所有客户端都是敞开的！**
> 一个选项：**在 edge service 上维护一个动态白名单**，把客户端与**注册表中已注册的**服务比对 —— **`DiscoveryClient` 正好提供了所需的支持**。

> [!tip] 静态资产在 CDN 上时怎么办
> **CDN 的 origin（IP 或 hostname）需要出现在注册表里** —— 可以**显式地用服务注册表的 API 实现**；或者，**如果用 Netflix Eureka，可以用一个 sidecar 进程，比如 Netflix 的 Prana，来替我们完成注册**。

**Example 8-12. `CorsFilter`（原样保留）**：

```java
@Profile("cors")
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 10)
class CorsFilter implements Filter {
 private final Log log = LogFactory.getLog(getClass());
 private final Map<String, List<ServiceInstance>> catalog = new ConcurrentHashMap<>();
 private final DiscoveryClient discoveryClient;
 @Autowired
 public CorsFilter(DiscoveryClient discoveryClient) {
  this.discoveryClient = discoveryClient;
  this.refreshCatalog();
 }
 @Override
 public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
  throws IOException, ServletException {
  HttpServletResponse response = HttpServletResponse.class.cast(res);
  HttpServletRequest request = HttpServletRequest.class.cast(req);
  String originHeaderValue = originFor(request);
  boolean clientAllowed = isClientAllowed(originHeaderValue);
  if (clientAllowed) {
   response.setHeader(HttpHeaders.ACCESS_CONTROL_ALLOW_ORIGIN,
    originHeaderValue);
  }
  chain.doFilter(req, res);
 }
 private boolean isClientAllowed(String origin) {
  if (StringUtils.hasText(origin)) {
   URI originUri = URI.create(origin);
   int port = originUri.getPort();
   String match = originUri.getHost() + ':' + (port <= 0 ? 80 : port);
   this.catalog.forEach((k, v) -> {
    String collect = v
     .stream()
     .map(
      si -> si.getHost() + ':' + si.getPort() + '(' + si.getServiceId() + ')')
     .collect(Collectors.joining());
   });
   boolean svcMatch = this.catalog
    .keySet()
    .stream()
    .anyMatch(
     serviceId -> this.catalog.get(serviceId).stream()
      .map(si -> si.getHost() + ':' + si.getPort())
      .anyMatch(hp -> hp.equalsIgnoreCase(match)));
   return svcMatch;
  }
  return false;
 }
 @EventListener(HeartbeatEvent.class)
 public void onHeartbeatEvent(HeartbeatEvent e) {
  this.refreshCatalog();
 }
 private void refreshCatalog() {
  discoveryClient.getServices().forEach(
   svc -> this.catalog.put(svc, this.discoveryClient.getInstances(svc)));
 }
 @Override
 public void init(FilterConfig filterConfig) throws ServletException {
 }
 @Override
 public void destroy() {
 }
 private String originFor(HttpServletRequest request) {
  return StringUtils.hasText(request.getHeader(HttpHeaders.ORIGIN)) ? request
   .getHeader(HttpHeaders.ORIGIN) : request.getHeader(HttpHeaders.REFERER);
 }
}
```

| 要点 | 说明 |
|---|---|
| `@Profile("cors")` | **需要用 `cors` Spring profile 启动应用** |
| `@Order(Ordered.HIGHEST_PRECEDENCE + 10)` | 尽量早地执行 |
| `Map<String, List<ServiceInstance>> catalog` | 用 **`ConcurrentHashMap`** 缓存「服务 ID → 实例列表」，用于**用 DiscoveryClient 探询服务拓扑** |
| `doFilter` | 标准 Servlet Filter 的写法 —— **若判定客户端在已知服务集合内，就设置访问控制 header** |
| `@EventListener(HeartbeatEvent.class)` + `refreshCatalog()` | **每当 DiscoveryClient 收到心跳事件，就主动失效本地缓存并重新缓存已注册服务集合** |
| `originFor(request)` | 优先取 **`Origin`** header，没有则取 **`Referer`** header |
| `isClientAllowed` | 把 origin 解析成 `host:port`（端口 ≤0 时按 **80** 处理），与缓存里所有实例的 `host:port` 做 **equalsIgnoreCase** 匹配 |

**Example 8-13. `Html5Client`：供 JS 查询 edge service 实例地址**（原样保留）：

```java
@RestController
@EnableDiscoveryClient
@SpringBootApplication
public class Html5Client {
 private final LoadBalancerClient loadBalancerClient;
 @Autowired
 Html5Client(LoadBalancerClient loadBalancerClient) {
  this.loadBalancerClient = loadBalancerClient;
 }
 public static void main(String[] args) {
  SpringApplication.run(Html5Client.class, args);
 }
//@formatter:off
@GetMapping(value = "/greetings-client-uri",
        produces = MediaType.APPLICATION_JSON_VALUE)
//@formatter:on
Map<String, String> greetingsClientURI() throws Exception {
 return Optional
  .ofNullable(this.loadBalancerClient.choose("greetings-client"))
  .map(si -> Collections.singletonMap("uri", si.getUri().toString()))
  .orElse(null);
}
}
```

> [!note] `LoadBalancerClient` 的作用
> 该端点返回**下游 greetings-client 端点的一个实例**（我们之所以能访问它的端点，靠的是 **edge service 上的 `Access-Control-*` header**）。
> 这里用 **`LoadBalancerClient`** 按**所配置的负载均衡策略**返回一个实例；**默认的客户端负载均衡器会用 Netflix Ribbon，后者进而使用 round-robin**。

**Example 8-14. jQuery 客户端代码**（原样保留）：

```html
<!doctype html>
<html lang="en">
<head>
   <meta charset="utf-8"/>
   <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
   <title>Demo</title>
   <meta name="description" content=""/>
   <meta name="viewport" content="width=device-width"/>
   <base href="/"/>
</head>
<body>
<div id="message"></div>
<script src="webjarsjquery/jquery.min.js"></script>
<script>
   var greetingsClientUrl = location.protocol + "//" + window.location.host
       + "/greetings-client-uri";
   $.ajax({url: greetingsClientUrl}).done(function (data) {
       var nameToGreet = window.prompt("who would you like to greet?");
       var greetingsServiceUrl = data['uri'] + "/letsgreet" + nameToGreet;
       console.log('greetingsServiceUrl: ' + greetingsServiceUrl);
       $.ajax({url: greetingsServiceUrl}).done(function (greeting) {
           $("#message").html(greeting['greeting']);
       });
   });
</script>
</body>
</html>
```

> [!tip] WebJars（原书 TIP）
> HTML5 应用用 **WebJars** 项目引入 jQuery：**WebJars 让我们在 Maven 构建里管理 JavaScript 依赖**。要拿到 jQuery 只需加两个依赖：
> - **`org.webjars : jquery : 2.1.1`**（带来库本身）
> - **`org.webjars : webjars-locator`**（Spring Boot 及其他 JVM web 框架用它把「**故意不写版本**的模糊 import」——如 `<script src="webjarsjquery/jquery.min.js"></script>` ——映射到 classpath 上 WebJars 引入的**具体版本**）

**演示启动顺序（必须照此，否则要等服务注册表连起来）**：
**service-registry → greetings-service → edge-service（用 `cors` profile） → html5-client**
然后打开 Eureka（**http://localhost:8761**）找到 html5-client 实例所在的 IP，**用端口 8083** 在浏览器里访问。

> [!warning] 原文警告（原样要点）
> **务必使用正确的 host 和 port 访问 HTML5 客户端**：否则 **CorsFilter 不会放行该请求**，因为它**会拿入站请求的 host/port 去和注册表中已注册的比对**。（例如，**用 localhost 大概是不行的**。）

> [!info] 建议复习原书图表：第 315 页 - 图 8-2 A CORS request from our HTML5 client
> **核心结论：白名单来自「服务注册表里已注册的 host:port」—— 这把 CORS 白名单从静态配置变成了随拓扑动态更新的能力。**
> 书中感叹：**Not bad! A simple servlet Filter can do a lot of cool things for us.**

#### A Custom Zuul Filter（p316）

**Zuul 有四种默认 filter 类型**（当然你可以按需加自定义类型）：

| 类型 | 时机 |
|---|---|
| **pre** | 在请求**被路由之前**执行 |
| **routing** | 处理请求的**实际路由** |
| **post** | 在请求**被路由之后**执行 |
| **error** | 处理请求过程中**发生错误时**执行 |

**Spring Cloud 开箱注册的 Zuul filters（在相关 autoconfiguration 条件满足时）**：

| Filter | 类型 | 作用 |
|---|---|---|
| `AuthenticationHeaderFilter` | pre | 找出**正被代理**的请求，**在发往下游之前移除 authorization header** |
| `OAuth2TokenRelayFilter` | pre | 若入站请求里有 **OAuth access token**，则**传播它** |
| `ServletDetectionFilter` | pre | 检测一个 HTTP servlet request 是否**已经跑过 Zuul filter pipeline** |
| `Servlet30WrapperFilter` | pre | 用 **Servlet 3.0 decorator** 包装入站 HTTP 请求 |
| `FormBodyWrapperFilter` | pre | 用含 **multipart 文件上传元数据**的 decorator 包装入站请求 |
| `DebugFilter` | pre | 若请求含 **Archaius property**，贡献参数以支持调试 |
| `SendResponseFilter` | post | 把响应提交到输出（若上游 filters 已贡献了一个） |
| `SendErrorFilter` | post | 若应答含错误，**转发到一个可配置的端点** |
| `SendForwardFilter` | post | 若应答含 forward，发送所需的 forward |
| `SimpleHostRoutingFilter` | route | 根据 URL 决定把被代理请求路由到哪个节点 |
| `RibbonRoutingFilter` | route | 根据 URL 决定路由到哪个节点 —— **使用可配置的路由 + 由 Netflix Ribbon 驱动的客户端负载均衡** |

##### 限流：rate limiter（Example 8-15 / 8-16，p317-320）

> [!note] 为什么需要限流 + 两个算法
> **A rate helps systems guarantee SLAs by staggering requests to downstream services that exceed a certain rate.**
> - **Token bucket（令牌桶）**：类比一个**固定容量**的桶，**以固定速率**往里添加 token（一个 token 通常代表一个字节单位或一个预定大小的包）。
> - **Leaky bucket（漏桶）**：类比一个**有漏洞的桶** —— 若**注入水的平均速率超过漏洞漏出的速率**，或**一次注入的水超过桶的容量**，桶就会溢出。

**Example 8-15. 配置 Guava `RateLimiter`**（原样保留）：

```java
package greetings;
import com.google.common.util.concurrent.RateLimiter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Profile;
@Profile("throttled")
@Configuration
class ThrottlingConfiguration {
@Bean 
RateLimiter rateLimiter() {
 return RateLimiter.create(1.0D / 10.0D);
}
}
```

> [!note] 数值的含义
> 指定**每秒允许多少个请求**。此处 **`1.0D / 10.0D`** = **每秒允许 .10 个请求**，换种说法：**每 10 秒允许 1 个请求**。
> 原书明确说这是**一个低到荒唐的值（nonsensically low value）**，为的是**演示正在发生什么**。

**Example 8-16. 限流的 `ZuulFilter`**（原样保留）：

```java
package greetings;
import com.google.common.util.concurrent.RateLimiter;
import com.netflix.zuul.ZuulFilter;
import com.netflix.zuul.context.RequestContext;
import com.netflix.zuul.exception.ZuulException;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Profile;
import org.springframework.core.Ordered;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.util.ReflectionUtils;
import javax.servlet.http.HttpServletResponse;
@Profile("throttled")
@Component
class ThrottlingZuulFilter extends ZuulFilter {
 private final HttpStatus tooManyRequests = HttpStatus.TOO_MANY_REQUESTS;
 private final RateLimiter rateLimiter;
 @Autowired
 public ThrottlingZuulFilter(RateLimiter rateLimiter) {
  this.rateLimiter = rateLimiter;
 }
 @Override
 public String filterType() {
  return "pre";
 }
 @Override
 public int filterOrder() {
  return Ordered.HIGHEST_PRECEDENCE;
 }
 @Override
 public boolean shouldFilter() {
  return true;
 }
 @Override
 public Object run() {
  try {
   RequestContext currentContext = RequestContext.getCurrentContext();
   HttpServletResponse response = currentContext.getResponse();
   if (!rateLimiter.tryAcquire()) {
    response.setContentType(MediaType.TEXT_PLAIN_VALUE);
    response.setStatus(this.tooManyRequests.value());
    response.getWriter().append(this.tooManyRequests.getReasonPhrase());
    currentContext.setSendZuulResponse(false);
    throw new ZuulException(this.tooManyRequests.getReasonPhrase(),
     this.tooManyRequests.value(), this.tooManyRequests.getReasonPhrase());
   }
  }
  catch (Exception e) {
   ReflectionUtils.rethrowRuntimeException(e);
  }
  return null;
 }
}
```

| 要点 | 说明 |
|---|---|
| `filterType() → "pre"` | 这是一个 **pre filter**，**在被代理请求发出之前运行** |
| `filterOrder() → Ordered.HIGHEST_PRECEDENCE` | **尽可能早地运行** |
| `shouldFilter() → true` | **总是运行**（但你也可以基于请求的某些属性或配置的某些维度来禁用它） |
| `run()` | **是 `ZuulFilter` 的核心（centerpiece）**，在这里做过滤某请求的工作 |
| `rateLimiter.tryAcquire()` 失败时 | 返回 **HTTP 429 - Too Many Requests** + 错误消息 |
| **`currentContext.setSendZuulResponse(false)`** | **显式中止代理该请求。若不做这一步，请求会被自动代理出去** |

> [!warning] 这个限流实现的局限（原书自陈）
> 它**相当朴素（fairly naive）**：**它跨所有被代理服务和所有服务实例统一限流** —— **不是按服务实例**，**甚至不是按某个具体服务**。
> 验证：用 **`throttled` profile** 运行 greetings-client edge service，访问 `http://localhost:8082/letsgreetEva` —— **每 10 秒**能得到一次合法 JSON 响应，否则得到 **Too Many Requests**。

#### Security on the Edge（p321）

> [!abstract] 为什么安全放在边缘
> Edge service 是**抵御外部恶意请求的第一道防线**，天然适合承载 security 这类横切关注点。安全很繁琐、每个服务都要做一遍 → 极易重复。
> 做法：**在边缘完成认证（authenticate），然后把认证上下文向下游服务传播**。

- Authentication = **identify the actor**（谁在发这个请求）；Authorization = 这个人有什么权限。
- 用户名/密码的四个问题（p321）：
  1. 要把 hash 调校到**至少耗时（如 0.5 秒）**才能抵御暴力破解
  2. 密码一旦泄漏，**该密码的所有用途全部失效**
  3. 人会**跨系统复用同一个密码**
  4. 「谁在请求」往往**不是唯一要回答的问题** —— 还要知道**用的是哪个 client**
- `> [!note]` **客户端维度同样重要**：API 提供者对不同 client 的信任度不同（Facebook 官方 iOS App vs 第三方网站的 "Sign in with Facebook"）。前者可直接在 App 内输入密码；后者必须跳到 Facebook.com 授权。
- 用 Facebook 例子说明 OAuth 的价值：**第三方网站拿到的只是有限 scope；吊销时只需在 Facebook 侧撤销授权，不用改密码，其他已连接客户端不受影响。**

##### OAuth（p323）

- OAuth 三个版本：1.0、1.0.a、2.0 → **只用 2.0**（open authorization）。
- 核心价值：**token-based authorization**
  - 缩短用户名/密码暴露的时间窗口
  - **把 client 与密码解耦** → 一个出问题的 client 无法把你锁在自己的账号外
  - token 是 **client-specific** 的
- `> [!warning]` **OAuth 是授权协议不是认证协议**：它回答「这个用户有什么权限」，**不回答「这个用户是谁」**。认证仍要自己处理，然后把控制权交给 OAuth。

| 角色 | 含义 | Facebook 例子 |
|---|---|---|
| **Client** | 发起受保护请求的应用；**通常**（但不必然）代表 end user。可以没有 user context（如后台分析作业） | iOS App / 桌面浏览器 |
| **Resource owner** | 通常是最终用户，能授予 client 访问权限 | 你 / 我 |
| **Resource server** | 托管受保护资源、能接受并响应带 access token 请求的服务器 | Facebook 各种 API（profile、friend graph） |
| **Authorization server**（p324） | 在成功认证 resource owner 并取得授权后，向 client 签发 access token | Facebook 登录页所在服务；与 resource server **可以是同一个，也可以不是** |

**四种 grant type / flow（p324）：**

##### Service-Side Applications（p325）—— authorization code grant

1. 浏览器跳到 Facebook.com 登录页（地址栏带 HTTPS 安全锁）
2. 输入用户名密码 → 提示授予权限 → 点 **Allow**
3. Facebook 带着 **authorization code** 重定向回第三方网站
4. 第三方网站**在服务端**拿 code 去授权服务器**换取 access token**
5. token 存在数据库里，代表用户调用 resource server

> [!tip] 为什么要有 code 这一跳
> **access token 永不泄漏到浏览器里的 JavaScript**。对用户/客户端可见的只有 authorization code。这层间接性防御了 **man-in-the-middle** 攻击（否则 token 被截获即可冒用）。

##### HTML5 and JavaScript Single-Page Applications（p326）—— implicit grant

- SPA 源码点 View Source 就可见 → **无法保守任何秘密**。
- 点 Sign In → 授权 → 重定向回 SPA，token 放在 **URL fragment（`#` 之后）**，如 `http://some-third-party-service.com/an_oauth_callback#token=12345..`
- 关键性质：**改 fragment 不会让浏览器发起新请求**；JS 能读这部分。
- 因为没有服务端组件，这个 flow **刻意把 token 泄漏给客户端代码**。

##### Applications Without Users（p327）—— client credentials grant

- client **没有具体用户上下文**时，仅凭 **client credentials** 请求 token。
- 适用：**批处理、分析、任何非交互式**应用。仍然可以被认证、被限权。

##### Trusted Clients（p328）—— resource owner password credentials grant

- 适用于**你自己开发、且被服务信任的 client**（例：Facebook 官方 App）。
- 用户体验上「跳到 Facebook.com 再批准 Facebook.app 有权限」是冗余的（密码本来就在 Facebook 手里）。
- 流程：**用户把用户名+密码直接发给 authorization server 换 access token**。
- 延伸阅读：Ryan Boyd《Getting Started with OAuth 2.0》（O'Reilly）。

##### Spring Security（p329）

- OAuth 需要一个东西来回答「这个人是不是他自称的那个人」→ **Spring Security**。
- 两个**独立且对称**的类型体系，都采用 **chain of responsibility**：

| | 认证 Authentication | 授权 Authorization |
|---|---|---|
| 根接口 | `AuthenticationManager`（p329） | `AccessDecisionManager`（p331） |
| 实现类（委派链） | `ProviderManager` → 一串 `AuthenticationProvider` | 委派给一串 `AccessDecisionVoter` |
| 叶子契约 | `AuthenticationProvider` 还能声明「我能处理哪种 `Class<?>` 的 Authentication」 | `vote()` 返回 `ACCESS_GRANTED=1` / `ACCESS_ABSTAIN=0` / `ACCESS_DENIED=-1` |

**Example 8-17 `AuthenticationManager`（p329）**
```java
public interface AuthenticationManager {
  Authentication authenticate(Authentication authentication)
    throws AuthenticationException;
}
```
- 返回 `Authentication` 且 `authenticated=true` → 有效；无效抛 `AuthenticationException`；**无法判断则返回 `null`**。
- **刻意设计得含糊（purposely imprecise）**：不假设身份提供方是什么、不假设请求是什么形态（HTTP / 本地方法调用 / RPC / 异步消息）、不假设凭据是什么形态（token / 用户名密码 / 证书）。
- `ProviderManager` 可以有 **parent `AuthenticationManager` 作为兜底**：所有 `AuthenticationProvider` 都认证不了 → 交给 parent。因此可以有一个 global AuthenticationManager + 若干针对某组受保护资源的嵌套 ProviderManager。

**Example 8-18 `UserDetailsService`（p330）**
```java
public interface UserDetailsService {
  UserDetails loadUserByUsername(String username)
    throws UsernameNotFoundException;
}
```
- 契约极简：给 username 返回 `UserDetails`；**永远不要返回 `null`**，找不到就抛异常。
- `UserDetails` 要回答的问题：用户名？密码？账号是否还 active / 没被锁 / 没过期？有哪些 authorities？
- `> [!note]` **`GrantedAuthority` 服务于授权不是认证**。它内部就是一个 String，含义随系统而定：可以是 authorities / scopes / permissions / roles。
- `DaoAuthenticationProvider` 是常见的 `AuthenticationProvider`：后面接 `javax.sql.DataSource` 查库。

**Example 8-19 / 8-20（p331）**
```java
public interface AccessDecisionManager {
  void decide(Authentication authentication, Object context,
    Collection<ConfigAttribute> configAttributes)
      throws AccessDeniedException, InsufficientAuthenticationException;
  boolean supports(ConfigAttribute attribute);
  boolean supports(Class<?> clazz);
}
```
- `ConfigAttribute` 集合甚至可以放 **Spring Expression Language** 语句；`Object context` 可以是方法调用、受保护 HTTP 端点、`Message<T>` 等**任何**要访问的东西。

> [!tip] 原书的安抚（p332）
> 「这段可以重读几遍，**没全记住也没关系**」。真正要带走的是：**认证与授权是两套各自独立的类型体系，都是『根接口 → 委派给一串长得像根接口的实例』**。
> 这些都是**非常底层**的东西 —— 在 Spring Boot 应用里你**基本不需要安装和配置它们**；即便没有 Boot，Spring Security 自己也有默认值。

- **Web 层形态**：Spring Security 在容器眼里**只是一个 `javax.servlet.Filter`**，内部再委派给它自己才知道的一串**虚拟 Filter 链**；每个受保护端点可以有自己的链。
- `> [!warning]` **链的顺序很重要**：越具体的规则要越靠前。**`api/**` 的链必须排在 `/**` 之前**。

**Example 8-21 `Account`（p332-333）** —— 用 JPA 实体存用户名密码
```java
@Data @AllArgsConstructor @NoArgsConstructor @Entity
public class Account {
  @Id @GeneratedValue private Long id;
  private String username, password;
  private boolean active;
  public Account(String username, String password, boolean active) { ... }
}
```
**Example 8-22 `AccountRepository`（p333）**
```java
public interface AccountRepository extends JpaRepository<Account, Long> {
  Optional<Account> findByUsername(String username);
}
```
**Example 8-23 `AccountConfiguration`（p334-335）** —— 把 `Optional<Account>` 映射成 Spring Security 的 `User`
```java
@Configuration
public class AccountConfiguration {
  @Bean
  UserDetailsService userDetailsService(AccountRepository accountRepository) {
    return username -> accountRepository.findByUsername(username)
      .map(account -> {
        boolean active = account.isActive();
        return new User(account.getUsername(), account.getPassword(), active,
          active, active, active,
          AuthorityUtils.createAuthorityList("ROLE_ADMIN", "ROLE_USER"));
      })
      .orElseThrow(() -> new UsernameNotFoundException(
        String.format("username %s not found!", username)));
  }
}
```
- 只要 `ApplicationContext` 里有 `UserDetailsService` 实现，**Spring Security 会自动把它接上**。
- `new User(...)` 中间那四个 boolean 对应 `UserDetails` 的四个「账号是否有效」问题（enabled / accountNonExpired / credentialsNonExpired / accountNonLocked）—— 这里图省事全用 `active`。
- `> [!info]` 更复杂的实现可以**动态计算 `GrantedAuthority`**（比如从数据库读），而不是像这里一样写死 `ROLE_ADMIN` / `ROLE_USER`。
- **这套配置同时也是 HTTP BASIC、HTML 表单登录的基础** —— 是「云原生之前的十年你也会写的」Spring Security 地基。

##### Spring Cloud Security（p336）

- 作用：让安全集成进微服务变得容易 —— 能对接**任何 OAuth 兼容的授权服务器**，并**声明式地保护 resource server**。

> [!warning] 授权服务器不是你的竞争力（p337 TIP）
> 书里搭的只是一个**简化版（stripped-down）**授权服务器。原书明确说：**这不是 business-differentiating 的功能，理想情况应该是别人的专长**。
> 现实选择：用 **Okta** 或 Cloud Foundry 提供的 **UAA（User Account Authentication）Server** —— 而 UAA **正是基于**这里要讲的 Spring Cloud Security Authorization Server。**安全很难，能复用就复用。**

##### A Spring Security OAuth Authorization Server（p337）

新建 `auth-service`，classpath 上的依赖：
`spring-cloud-starter-config`、`spring-cloud-starter-eureka`、`spring-cloud-starter-oauth2`、`spring-boot-starter-data-jpa`、`spring-boot-starter-web`、`spring-boot-starter-actuator`；用 `@EnableDiscoveryClient` 参与服务注册发现。

- OAuth 需要两件事：**如何认证用户**（→ `UserDetailsService`）、**有哪些 client 以及它们有什么权限**（client 必须**预先描述**）。

**Example 8-24 `Client.java`（p337-338）**
```java
@Data @AllArgsConstructor @NoArgsConstructor @Entity
public class Client {
  @Id @GeneratedValue private Long id;
  private String clientId;
  private String secret;
  private String scopes = StringUtils
    .arrayToCommaDelimitedString(new String[] { "openid" });
  private String authorizedGrantTypes = StringUtils
    .arrayToCommaDelimitedString(new String[] { "authorization_code",
      "refresh_token", "password" });
  private String authorities = StringUtils
    .arrayToCommaDelimitedString(new String[] { "ROLE_USER", "ROLE_ADMIN" });
  private String autoApproveScopes = StringUtils
    .arrayToCommaDelimitedString(new String[] { ".*" });
  public Client(String clientId, String clientSecret) { ... }
}
```
**Example 8-25 `ClientRepository`（p338）**
```java
public interface ClientRepository extends JpaRepository<Client, Long> {
  Optional<Client> findByClientId(String clientId);
}
```
- `> [!tip]` Facebook / Twitter 允许在开发者门户**自助注册第三方 client**。你要做也不难：给这个 Spring Data repository 加上 **Spring Data REST** 就能支持 REST 化注册，或者直接给内部团队一个自助表单。本书为省事把 client 细节**硬编码**。
- 必须把 `Client` 适配成 Spring Security OAuth 的 `ClientDetails`（就像把 `Account` 适配成 `UserDetailsService` 一样），这里用 `BaseClientDetails`（Example 8-26，p339-340）。

**Example 8-26 `ClientConfiguration`（p339-340）要点**
```java
@Bean
ClientDetailsService clientDetailsService(ClientRepository clientRepository) {
  return clientId -> clientRepository.findByClientId(clientId)
    .map(client -> {
      BaseClientDetails details = new BaseClientDetails(client.getClientId(),
        null, client.getScopes(), client.getAuthorizedGrantTypes(),
        client.getAuthorities());
      details.setClientSecret(client.getSecret());
      String greetingsClientRedirectUri = Optional
        .ofNullable(this.loadBalancerClient.choose("greetings-client"))
        .map(si -> "http://" + si.getHost() + ':' + si.getPort() + '/')
        .orElseThrow(() -> new ClientRegistrationException(
          "couldn't find and bind a greetings-client IP"));
      details.setRegisteredRedirectUri(
        Collections.singleton(greetingsClientRedirectUri));
      return details;
    })
    .orElseThrow(() -> new ClientRegistrationException(
      String.format("no client %s registered", clientId)));
}
```
- **autoApproveScopes**：默认流程里用户要「登录 + 显式批准每个 scope」；把它设成 `.*` 就变成**只要认证通过就自动授予所有请求的 scope**（代码里该行被注释掉了）。
- **redirect URI 用 `LoadBalancerClient` 动态解析**：因为注册表和所有 client 用同一个 `[[服务注册与发现|服务注册表]]`，可以 `choose("greetings-client")` 拿到 host:port 拼出回调地址；找不到就抛 `ClientRegistrationException`。书里承认这是**硬编码**了「这个 client 会需要的 URI」，其实也可以存在 Client 的 JPA 记录里。

**Example 8-27 `AuthorizationServerConfiguration`（p341-342）**
```java
@Configuration
@EnableAuthorizationServer
class AuthorizationServerConfiguration extends AuthorizationServerConfigurerAdapter {
  @Override
  public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
    clients.withClientDetails(this.clientDetailsService);   // 配置 OAuth clients
  }
  @Override
  public void configure(AuthorizationServerEndpointsConfigurer endpoints)
    throws Exception {
    endpoints.authenticationManager(this.authenticationManager); // 授权→认证委派点
  }
}
```
- `AuthorizationServerConfigurerAdapter` 实现 `AuthorizationServerConfigurer`，是**初始化生命周期的回调接口**。
- 第二个 `configure` **就是 Spring Security OAuth（授权）把认证委派给 Spring Security 的接缝**。

##### Securing the Greetings Resource Server（p343）

- 保护资源服务器：**标注 `@EnableResourceServer`** → Spring Security OAuth 会**拒绝没有有效 access token 的请求**。
- token 本身**毫无意义（opaque）**，必须**翻译成**系统里的已认证用户。配置：
  `security.oauth2.resource.userInfoUri=http://auth-serviceuaauser`

> [!warning] 原文抽取瑕疵
> 上面这个 URL 在语料里写作 `http://auth-serviceuaauser`，斜杠被抽取丢失，正确应为 `http://auth-service/uaa/user`（由后文 `server.context-path=/uaa` + `@RequestMapping("/user")` 推得）。本节后续 `http://localhost:9191uaaoauth/token`、`webjarsjquery/jquery.min.js`、`/greetings-servicegreet` 等均为同类丢失斜杠，已按原样保留并在此说明。

- **关键设计**：这个 URL **不用真实主机名，而是用服务 ID**，交给服务注册表解析。
- 为此抽了一个独立模块 `security-autoconfiguration`，里面只有一个自动配置类 `TokenRelayAutoConfiguration`（Example 8-28，p343-345）：

```java
@Configuration
@ConditionalOnWebApplication
@ConditionalOnClass(EnableResourceServer.class)
public class TokenRelayAutoConfiguration {
  public static final String SECURE_PROFILE = "secure";

  @Configuration
  @Profile("!" + SECURE_PROFILE)
  public static class RestTemplateConfiguration {
    @Bean @LoadBalanced RestTemplate simpleRestTemplate() {
      return new RestTemplate();
    }
  }

  @Configuration
  @Profile(SECURE_PROFILE)
  public static class SecureRestTemplateConfiguration {
    @Bean @Lazy @LoadBalanced
    OAuth2RestTemplate anOAuth2RestTemplate(UserInfoRestTemplateFactory factory) {
      return factory.getUserInfoRestTemplate();
    }
  }

  @Configuration
  @Profile(SECURE_PROFILE)
  @ConditionalOnClass(RequestInterceptor.class)
  @ConditionalOnBean(OAuth2ClientContextFilter.class)
  public static class FeignAutoConfiguration {
    @Bean
    RequestInterceptor requestInterceptor(OAuth2ClientContext clientContext) {
      return requestTemplate -> requestTemplate.header(HttpHeaders.AUTHORIZATION,
        clientContext.getAccessToken().getTokenType() + ' '
          + clientContext.getAccessToken().getValue());
    }
  }
}
```
| 内部类 | 作用 |
|---|---|
| `RestTemplateConfiguration`（非 secure profile） | 装一个**普通但带负载均衡**的 `RestTemplate` |
| `SecureRestTemplateConfiguration`（secure profile） | 装一个**会传播 OAuth token** 的 `OAuth2RestTemplate`（`@Lazy` 避免启动期循环依赖） |
| `FeignAutoConfiguration`（secure profile） | 用 `RequestInterceptor` **把 token 跨 Feign 调用传播下去** |

- **user info 端点（p345）**：token 是**不透明的**，本身不含任何信息，必须换成可操作的信息。各家返回的 body 不同（Facebook 返回用户+好友关系，GitHub 返回用户+commits），但**大多数至少有一个叫 `name` 的 JSON 属性**。
- 如果给授权服务器也加上 `@EnableResourceServer`，Spring Security OAuth 会**自动为带 token 的请求提供 `java.security.Principal`**，并把它转成 JSON。Example 8-29（p345-346）：
```java
@RestController
class PrincipalRestController {
  @RequestMapping("/user")
  Principal principal(Principal p) { return p; }
}
```
- 授权服务器配置（Example 8-30 `bootstrap.properties`，p346）：`spring.application.name=auth-service`、`server.context-path=/uaa`、`security.sessions=if_required`、`logging.level.org.springframework.security=DEBUG`、`spring.jpa.hibernate.ddl-auto=create`、`spring.jpa.generate-ddl=true`。（未写端口，后文 curl 用 9191。）

**Example 8-31 用 password grant 换 token（p346）**
```bash
curl \
 -X POST \
 -H"authorization: Basic aHRtbDU6cGFzc3dvcmQ=" \
 -F"password=spring" \
 -F"client_secret=password" \
 -F"client_id=html5" \
 -F"username=jlong" \
 -F"grant_type=password" \
 -F"scope=openid" \
 http://localhost:9191uaaoauth/token
```
**Example 8-32 返回（p347）**
```json
{
  "scope" : "openid",
  "expires_in" : 40222,
  "token_type" : "bearer",
  "refresh_token" : "12164df0-12a6-43d9-b631-8418aec28612",
  "access_token" : "6815d559-784c-496a-b50e-b8c91eb17ffd"
}
```
- `Basic aHRtbDU6cGFzc3dvcmQ=` 解码是 `html5:password`（client_id:client_secret 的 BASIC 形式）。

**锁定 edge service（Example 8-33，p347）**
```java
@Configuration
@Profile("secure")
@EnableResourceServer   // 拒绝未认证请求
@EnableOAuth2Client     // 把看到的 token 继续传播，使本节点能作为别的受保护节点的 client
class OAuthResourceConfiguration { }
```
**Example 8-34 `SecureGreetingsRestController`（p348）** —— 把 `Principal` 注入处理器方法
```java
@Profile("secure")
@RestController
@RequestMapping(method = RequestMethod.GET, value = "greet{name}")
public class SecureGreetingsRestController {
  @RequestMapping
  Map<String, String> hi(@PathVariable String name, Principal p) {
    return Collections.singletonMap("greeting",
      "Hello, " + name + " from " + p.getName() + "!");
  }
}
```
```
curl -H"authorization: bearer ..."
{"greeting":"Hello, Tammie from jlong!"}
```
> [!question] 两个必做验证（p348-349）
> 1. **篡改 token**（删一个字母/改几个字符）→ 确认被拒绝
> 2. **去掉 `-H` 授权头**再发一次 → 确认被拒绝

##### Build an OAuth-Secured Single-Page Application（p350）

- 目标：用户访问页面 → 重定向到 `auth-service` 登录并批准 scope → 回到 client UI → **edge service 持有 token，并向下游所有请求传播**；下游（如 greetings-service）用 token 识别**是谁、通过哪个 client**在请求。这就是 **Spring Cloud Security 的 single sign-on**。
- 静态资源放 `src/main/resources/static`，必须**对所有人可见**；只保护 `api*` 下的 REST API。

**Example 8-36 `SecureResourceConfiguration`（p350-351）**
```java
@Profile("secure")
@Configuration
@EnableResourceServer
class SecureResourceConfiguration extends ResourceServerConfigurerAdapter {
  @Override
  public void configure(HttpSecurity http) throws Exception {
    http.antMatcher("api**").authorizeRequests()
      .anyRequest().authenticated();
  }
}
```
**Example 8-37 `SsoConfiguration`（p351-352）**
```java
@Profile("sso")
@Configuration
@EnableOAuth2Sso
class SsoConfiguration extends WebSecurityConfigurerAdapter {
  @Override
  protected void configure(HttpSecurity http) throws Exception {
    http.antMatcher("/**").authorizeRequests()
      .antMatchers("/", "/app.js", "/login**", "webjars**").permitAll()
      .anyRequest().authenticated()
      .and().logout().logoutSuccessUrl("/").permitAll()
      .and().csrf()
      .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse());
  }
}
```
- `@EnableOAuth2Sso` **注册触发 SSO 流程所需的全部机制**（认证 filter + 认证入口点，并提供本地 `/login` 端点来启动这场「舞蹈」）。
- 放行清单：`/`、`/app.js`、`/login**`、`webjars**`；其余一律要认证；登出回到 `/`；CSRF token 用 `CookieCsrfTokenRepository.withHttpOnlyFalse()`（**让 JS 能读到 cookie 里的 CSRF token**）。

**Example 8-38 `bootstrap-sso.properties`（p352）**
```properties
security.oauth2.client.client-id=html5
security.oauth2.client.client-secret=password
security.oauth2.client.access-token-uri=http://localhost:9191uaaoauth/token
security.oauth2.client.user-authorization-uri=\
 http://localhost:9191uaaoauth/authorize
security.basic.enabled=false
```
- edge service 本身是 **OAuth client**，必须声明自己是哪个 client（html5/password），并指向授权服务器。

**Example 8-39 `index.html`（p353）**：Angular.js + WebJars（jquery / bootstrap / angularjs），`ng-show` 切换「未认证显示 Login 链接」与「已认证显示 user / token / 两条 greeting」。
> [!note] 语料 p353 末尾多出一个孤立的 `g`（抽取残留字符），不影响正文理解。

**Example 8-40 边缘服务的 `/user`（p354）**
```java
@Profile("secure")
@RestController
class PrincipalRestController {
  @RequestMapping("/user")
  public Principal user(Principal principal) { return principal; }
}
```
- edge-service 上有 `@EnableResourceServer`，所以 `/user` 直接把 principal 吐给 JS 应用消费。

**Example 8-41 `app.js`（p354-355）核心**
```javascript
app.run(['$http', '$rootScope', 'oauth', function ($http, $rootScope, oauth) {
   $http.get("/user").success(function (data) {
       oauth.details = data.userAuthentication.details;
       oauth.name = oauth.details.name;
       oauth.token = data.details.tokenValue;
       $http.defaults.headers.common['Authorization'] = 'bearer ' + oauth.token;
       $rootScope.$broadcast('auth-event', oauth.token);
   });
}]);
```
- `app.run` 在应用加载时执行，是做初始化的理想位置：**先请求受保护的 `/user`**；未认证 → 重定向到 auth-service 登录授权 → 回跳后这次调用成功 → **给 Angular 的 `$http` 设好默认 `Authorization` 头** → 广播 `auth-event`。
- controller `home` 收到事件后 `window.prompt('who would you like to greet?')`，然后分别打：
  - `/greetings-servicegreet' + name` → **经 Zuul 代理**的 greeting
  - `/letsgreet' + name` → **经 Feign** 的 greeting

**验证顺序（p356-358）**
1. 访问 edge service **8082** → 立即被重定向到 auth-service（图 8-3）
2. 可能需要批准请求的 scopes（图 8-4）
3. 重定向回应用，此时 edge-service 已有有效 token → 提示输入名字（图 8-5 The Zuul routes）
4. 打印结果（图 8-6）：请求**起于 edge-service → 到 auth-service → 回 edge-service → 再调 greetings-service**

> [!info] 建议复习原书图表：第 357-358 页 - 图 8-5 / 图 8-6
> 图 8-5 展示 Zuul 路由在已认证状态下的可用路径；图 8-6 是完整闭环结果。核心结论：**SSO 同时做到了「保护边缘资源」和「配置出能安全调用下游的 OAuthRestTemplate」—— edge-service 既是受保护资源，又是受保护资源的客户端。**

- 启动组合：`service-registry` + `auth-service` + `greetings-service`（`secure` profile）+ `edge-service`（`secure` 与 `sso` 两个 profile）。

##### Summary（p359）

- 本章覆盖的是构建有效 edge service 所需的**一系列正交关注点**（每一个单拿出来都够写一章）。
- 已做：`RestTemplate` 与 Netflix Feign 快速构建下游客户端；客户端负载均衡；搭了一个**把认证委派给 JPA-backed `AuthenticationProvider`** 的 OAuth auth-service。
- `> [!tip]` 授权服务器也可以**完全委派给别的 OAuth 兼容服务**（Facebook / GitHub）——你的授权服务器可以充当**一个或多个下游授权服务的外观（façade）**。本章代码里有 `social-auth-service` 示例。
- Edge service 与 **SOFEA（service-oriented front end applications）**、**BFF（backends-for-frontends）**、**API gateway** 概念高度重叠。
- **无论叫什么，这些服务都应该「业务逻辑很薄」**，目标是**在不牺牲前进速度的前提下，把更多客户端接入更多服务**。

> [!info] 建议复习原书图表：第 357 页 - 图 8-3 / 图 8-4
> 图 8-3 是访问 edge service 被重定向到登录页；图 8-4 是 scope 批准页。核心结论：**implicit grant 下的用户可见流程就是「重定向 → 批准 → 回跳」三步。**

---

## Part III. Data Integration（p360）

> [!abstract] Part III 主线
> 数据集成：从**建模**（Ch9）到**消息**（Ch10）、**批处理与任务**（Ch11），再到**分布式数据整合模式**（Ch12）。核心矛盾是：**每个微服务独占自己的数据源，但业务流程又要跨服务一致。**

### Chapter 9. Managing Data（p361）

> [!abstract] 本章目标
> 讲构建**可扩展云原生应用**时的数据管理关切：如何为领域建模；Spring Data 如何暴露 repository；以及**每个微服务独占访问一个数据源**的若干实例。

#### Modeling Data（p362）

- 好的数据模型 = **把业务领域的诉求有效地表达出来**。最成功的建模技术来自 **Eric Evans《Domain-Driven Design: Tackling Complexity in the Heart of Software》（Addison-Wesley）**。
- DDD 要解决的问题是**复杂性**：让业务领域专家和 IT 工程师能用**无歧义的术语**沟通。
- `> [!warning]` 反面例子（p363）：工程师把 `Customer` 命名成 `User`。用户故事写的是「As a customer, I want to be able to create users that are able to manage a set of accounts」——**专家明确区分了 customer 和 user**，代码里却合并成了一个 `User` 类。等业务澄清「Customer 不是 User」时，**已经付出的设计决策代价极高，直接导致错过发布窗口**。
- **核心观点**：**你的数据存储不是存放字节的地方，而是描述业务领域的实体与关系的仓库**。目标永远是**最大化在某一技术上的投入回报，同时最小化「只是为了伺候某个数据存储」而与业务目标无关的代码量** —— 这正是 Spring Data 的着力点。

> [!info] 建议复习原书图表：第 362 页 - 图 9-1
> 一张表达领域类之间关系的领域模型图。核心结论：**领域模型是业务与技术的共享语言，不是类图的附属产物。**

#### Relational Database Management Systems（RDBMS）（p365）

- 关系模型是事务型存储数十年来的主力，但**SQL 数据库已变成「jack-of-all-trades, but master of none」**：
  - 事务强度**并非最强**（对比全部持久化技术）
  - **不是**谈图里「关系」的最佳方式
  - 支持二进制数据，但**既不特别好也不高效**
  - 地理空间支持**未必最有说服力**
  - 读吞吐可以很大，但往往要**先反规范化 schema 并在一致性上让步**换可用性
- 结论：**RDBMS 不会消失，但值得考察专用替代品**。若用 RDBMS，**JPA（其上再有 Hibernate 等实现）很合适**；ORM 让人专注领域模型、少操心 RDBMS 细节 —— **牺牲（部分）控制换取更易演进**。

#### NoSQL（p366）

- NoSQL 提供**针对特定用例优化的、带有特化性质的数据模型** → 在微服务里可以把**领域模型的不同限界上下文**分解到不同特性的 NoSQL 库上。
- **客户端通过微服务 API 访问数据 → 完全不关心底层用的什么技术。**
- **Polyglot Persistence（多语言持久化）**：Martin Fowler 推广的术语。原本统一在一个关系库上的应用，可以**按需逐步分解**成各自管理自己 NoSQL 库的微服务。对 **greenfield（全新）**项目尤其有用：NoSQL 提供**按用例优化**的模型，**不必再把关系模型掰弯去解决问题**。

#### Spring Data（p367）

- Spring Data 是**伞形项目（umbrella project）**：提供熟悉的抽象，**同时保留各数据库模型的特性**。
- 官方项目**十几个**以上：JDBC、JPA、MongoDB、Neo4J、Redis、Elasticsearch、Solr、Gemfire、Cassandra、Couchbase 等。
- Spring Data JPA 覆盖所有主流 RDBMS：Oracle、MySQL、PostgreSQL、SQL Server、H2、HSQL、Derby 等。

#### Structure of a Spring Data Application（p368）

##### Domain Class（p369）

**Example 9-1 最基础的领域类**
```java
public class User {
   private Long id;
   private String firstName;
   private String lastName;
   private String email;
```
- **类名 = 领域模型中的一个概念（名词 / 实体）**；**private 字段映射到原生数据存储里的数据对象属性**。
- 领域类 = 映射数据存储中数据对象（如表）的实体。

##### Repositories（p370）

- Eric Evans 在 DDD 里提出 repository；Spring 早有 `@Repository`  stereotype——除了标记为 `@Component`，还**提示 Spring 该类可能抛持久化技术专有异常，并应归一化到 Spring 的异常体系**，这样调用方只需关心一类异常（如约束冲突）。
- **Spring Data 更进一步**：你只要定义接口（方法签名符合 Spring Data 约定），**Spring Data 提供实现**。可以自己定义方法，也可以直接继承现成接口。最基础且仍很实用的是 `CrudRepository`。

> [!tip] CRUD = CREATE / READ / UPDATE / DELETE
> 这四个动词描述任何持久化技术的基本数据管理能力。**并非巧合**：HTTP 协议用略微不同的动词做网络事务层面的资源管理 —— **POST / GET / PATCH / DELETE**。

**Example 9-2**
```java
public interface UserRepository extends CrudRepository<User, Long> {
}
```
- 只需两个信息：**领域类的类型 + 它的 ID 类型**。**不需要写实现类** —— Spring Data 会提供实现该契约的 bean，可注入任何地方。

##### Organizing Java Packages for Domain Data（p371）

- 建微服务时**包的组织方式更重要**。推荐模式：**先确定领域模型里有哪些限界上下文（bounded contexts）**，然后**把「一个领域类 + 管理它的 repository」放进同一个包**，这样将来要迁移某个领域概念时（拆服务）非常容易。

> [!info] 建议复习原书图表：第 372-374 页 - 图 9-2 / 9-3 / 9-4
> 图 9-2 是含 Customer 与 Order 两个限界上下文的领域模型；图 9-3 / 9-4 是对应的包结构。核心结论：**一个限界上下文 = 一个可独立迁出的包；领域类与它的 repository 同包，是「为将来的拆分做准备」。**

##### Supported repositories（p375）

**Table 9-1. Common Spring Data Repositories**

| Repository 类型 | Spring Data 项目 | 用途 |
|---|---|---|
| `Repository` | Spring Data Commons | 提供 Spring Data repository 的**核心抽象** |
| `CrudRepository` | Spring Data Commons | 继承 `Repository`，加基本 CRUD |
| `PagingAndSortingRepository` | Spring Data Commons | 继承 `CrudRepository`，加分页与排序 |
| `JpaRepository` | Spring Data JPA | 继承 `PagingAndSortingRepository`，加 JPA / RDBMS 模型相关能力 |
| `MongoRepository` | Spring Data MongoDB | 继承 `PagingAndSortingRepository`，管理 MongoDB 文档 |
| `CouchbaseRepository` | Spring Data Couchbase | 继承 `CrudRepository`，管理 Couchbase 文档 |

- `CrudRepository` 与 `PagingAndSortingRepository` 属于 **Spring Data Commons**，被各厂商专属项目复用；`MongoRepository` 是 **Spring Data MongoDB 的主要抽象**。

> [!info] 建议复习原书图表：第 376 页 - 图 9-5
> Spring Data Commons 的三个基础 repository 为各厂商专属数据存储提供基本数据访问。核心结论：**三层继承链 Commons → 厂商专属，是你判断「该继承哪个接口」的依据。**

##### Getting Started with RDBMS Data Access on JDBC（p377）

- Spring Boot 会用默认设置自动配置：只要在 classpath 上发现**常见 DataSource 驱动之一**（本书用 MySQL：`mysql:mysql-connector-java`），就会配置到本地数据存储的连接。
- 加 `spring-boot-starter-data-jpa` → 自动配置 JPA，并**把自动配置的指向 MySQL 的 `javax.sql.DataSource` 用作 JPA 的数据源**。
- **敏感信息（如数据源凭据）应外置于代码**；但**开发期、非敏感的默认值放在代码库里 `development` profile 下，是合理的**（见 **分布式配置** 第 3 章）。

**Example 9-3 `application.yml`（p377）**
```yaml
spring:
 profiles:
   active: development
---
spring:
 profiles: development
 jpa:
   database: MYSQL
 datasource:
   url: jdbc:mysql://localhost/test
   username: dbuser
   password: dbpass
```
> [!tip] 连接池（p377）
> Spring Boot **默认为 JDBC DataSource 自动配置连接池**，默认基于 **Apache Tomcat DBCP**；把 **Commons DBCP** 或 **Hikari CP** 的库加进 classpath 就能换成它们。

##### Spring’s JDBC Support（p379）

- `JdbcTemplate` 是 Spring Framework 的经典数据访问机制，**可能是最广为人知的模板方法模式实现**；Spring Data 里还有大量面向其他存储的 template。

**Example 9-4 `JdbcCommandLineRunner`（p379-380）**
```java
@Component
class JdbcCommandLineRunner implements CommandLineRunner {
 private final Logger log = LoggerFactory.getLogger(getClass());
 private final JdbcTemplate jdbcTemplate;
 @Autowired
 JdbcCommandLineRunner(JdbcTemplate jdbcTemplate) { this.jdbcTemplate = jdbcTemplate; }

 @Override
 public void run(String... strings) throws Exception {
   jdbcTemplate.execute("DROP TABLE user IF EXISTS");
   jdbcTemplate.execute("CREATE TABLE user( id serial, first_name " +
        " VARCHAR(255), last_name VARCHAR(255), email VARCHAR(255))");

   List<Object[]> userRecords = Stream
     .of("Michael Hunger michael.hunger@jexp.de",
      "Bridget Kromhout bridget@outlook.com", "Kenny Bastani kbastani@yahoo.com",
      "Josh Long jlong@hotmail.com").map(name -> name.split(" "))
     .collect(Collectors.toList());
   jdbcTemplate.batchUpdate(
      "INSERT INTO user(first_name, last_name, email) VALUES (?,?,?)", userRecords);

   RowMapper<User> userRowMapper = (rs, rowNum) -> new User(rs.getLong("id"),
     rs.getString("first_name"), rs.getString("last_name"), rs.getString("email"));
   List<User> users = jdbcTemplate.query(
     "SELECT id, first_name, last_name, email FROM user WHERE first_name = ?",
     userRowMapper, "Michael");
   users.forEach(user -> log.info(user.toString()));
 }
}
```
- 三步：**建 schema → 造几条样本记录（`batchUpdate`）→ 查询并把记录映射成对象后打印**。
- `> [!note]` 直接用 JDBC API 时，绝大部分代码耗在：创建 DataSource / Connection / Statement、遍历结果集、管理事务、处理**几乎不会发生的**异常、出错回滚。`JdbcTemplate` 把这些全干掉：执行查询时**自动建 statement、跑查询、遍历每条记录、回调你的 `RowMapper<T>`**。
- 输出：`User(id=1, firstName=Michael, lastName=Hunger, email=michael.hunger@jexp.de)`
- `> [!tip]` 更干净的做法（p381）：按约定 Spring 启动时会执行 **`src/main/resources/schema.sql`**（放 DDL）和 **`src/main/resources/data.sql`**（放样本数据），Java 代码里就只剩查询与映射几行。

##### Spring Data Examples（p382）

- 后续示例会用到 **Project Lombok**（编译期注解处理器）减少样板：`@Data`（生成 getter/setter/toString/equals/hashCode）、`@NoArgsConstructor`、`@AllArgsConstructor`；仍可自己写构造器或覆盖访问器。
- 示例领域：**在线商店**。虚构公司 **Monolithic Ltd.**（服装品牌）上云受阻 → 重塑品牌为 **Cloud Native Clothing**。每个服务覆盖领域模型的一个限界上下文。

> [!info] 建议复习原书图表：第 384 页 - 图 9-6
> Cloud Native Clothing 的领域模型，每个限界上下文被标为一个 context。核心结论：**先有领域模型与限界上下文，再决定每个服务用哪种 Spring Data 项目。**

- **图例读法（p385）**（很重要，直接决定怎么建 repository）：
  - 每个圆圈 = **一个领域类**，同时**也是一个 Spring Data repository**（凡是需要在一个限界上下文内暴露查询能力的领域类，都要有 repository —— 用这种模型时**一个圆圈永远既是领域类又是 repository**）
  - **实线有向关系** = 领域类之间的**显式关系**
  - **虚线** = **通过 repository join 推断出来的关联** → 意味着**应该存在一个起「桥接 join」作用的 repository 查询**，且**仅在两个 repository 共享某个领域概念时才成立**
  - 例：`Account` 桥接了 `Order` 与 `Address`（图 9-7）；SQL 里就是 JOIN（Example 9-6）：
    ```sql
    SELECT o.* FROM orders o
    INNER JOIN account ac ON o.accountId = ac.Id
    INNER JOIN address ad ON ad.accountId = ac.Id
    WHERE ad.id = 0
    ```

**Table 9-2. Cloud Native Clothing 的三个数据服务（p386-387）**

| 服务 | 数据源 | Spring Data 项目 |
|---|---|---|
| **Account Service** | MySQL | Spring Data JPA |
| **Order Service** | MongoDB | Spring Data MongoDB |
| **Inventory Service** | Neo4j | Spring Data Neo4j |

##### Spring Data JPA（p388）

- Spring Data JPA 是**唯一为 RDBMS 提供 repository 抽象的 Spring Data 项目**（另有一个社区第三方项目 **Spring Data JBDC** 直接支持 JDBC，做得也不错）。
- JPA = Java Persistence API，最早由 **JCP 的 JSR 220** 提出；为 **Hibernate、DataNucleus** 等厂商 ORM 提供抽象与实现 → **只要有支持 JPA 规范的驱动，几乎能用任何 RDBMS**。
- `> [!tip]` **不必非用 JPA**：MyBatis、JOOQ 都有很棒的 Spring Boot 集成。本书讲 JPA 只是因为**它很常见，不是因为它是唯一选择**。

###### Account Service（p389）

- Spring Data JPA 的特别之处：**一个库就能配合多种 JDBC 数据源** → 于是**测试用嵌入式数据源，其他地方换成完整数据库**，用 Spring profile 干净分离。
- 依赖：`spring-boot-starter-data-jpa`、`com.h2database:h2`、`mysql:mysql-connector-java`。

**Example 9-7 development / test 双 profile（p389-390）**
```yaml
spring:
 profiles:
   active: development
---
spring:
 profiles: development
 jpa:
   show_sql: false
   database: MYSQL
   generate-ddl: true
 datasource:
   url: jdbc:mysql://192.168.99.100:3306/dev
   username: root
   password: dbpass
---
spring:
 profiles: test
 jpa:
   show_sql: false
   database: H2
 datasource:
   url: jdbc:h2:mem:testdb;DB_CLOSE_ON_EXIT=FALSE
```
- `> [!warning]` 默认 active profile 是 `development`，**集成测试会跟着走 development，这不是我们想要的**。解法：**在集成测试上标注 `@ActiveProfiles(profiles = "test")`** → 用嵌入式 H2 内存库，**任何构建环境都能跑，不必连外部依赖**。

**JPA 实体（Example 9-8 ~ 9-11，p394-396）**：Account Context 有 5 个 repository：`Account`、`Address`、`Order`、`CreditCard`、`Customer`；实际建的实体是 `Account`、`Customer`、`CreditCard`、`Address`。

```java
// Example 9-8 Account
@Entity @Data @NoArgsConstructor @AllArgsConstructor
public class Account extends BaseEntity {
 @Id @GeneratedValue(strategy = GenerationType.AUTO) private Long id;
 private String accountNumber;
 @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
 private Set<CreditCard> creditCards = new HashSet<>();
 @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
 private Set<Address> addresses = new HashSet<>();
}
// Example 9-9 Customer：@OneToOne(cascade = CascadeType.ALL) private Account account;
// Example 9-10 Address：@Enumerated(EnumType.STRING) private AddressType addressType;
// Example 9-11 CreditCard：@Enumerated(EnumType.STRING) private CreditCardType type;
```
- `@GeneratedValue(strategy = GenerationType.AUTO)` → `@Id` 自增值（书里自嘲这是**冗余但显式**的写法）。
- **`@OneToMany` 参数语义（Example 9-12，p396-397）**：`CascadeType.ALL` = 提交事务时**级联到所有被引用的 JPA 实体**；`FetchType.EAGER` = **关系会被自动填充**。基数 `1..*`（one-to-many）。

**JPA 审计（Example 9-13 `BaseEntity`，p397-398）**
```java
@Data
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public class BaseEntity {
 @CreatedDate      private Long createdAt;
 @LastModifiedDate private Long lastModified;
}
```
- `@MappedSuperclass` = 指定一个供 JPA 实体继承的超类；`@EntityListeners(AuditingEntityListener.class)` = 指定观察 JPA 操作生命周期的审计回调监听器；`@CreatedDate` 建记录时存时间戳，`@LastModifiedDate` 更新时刷新。
- **最后一步别漏**：在应用的配置类上加 **`@EnableJpaAuditing`**。

**Example 9-14 / 9-15 repository（p398）**
```java
public interface AccountRepository extends PagingAndSortingRepository<Account, Long> { }

public interface CustomerRepository extends PagingAndSortingRepository<Customer, Long> {
  Optional<Customer> findByEmailContaining(String email);
}
```
- `Account` 与 `Customer` 是**聚合实体（aggregate entities）**——其他实体随它们生灭，所以只为这两个建 repository。
- 按约定定义的 finder 方法会被**转成 JPA-QL 查询**；可用 `@Query` 注解覆盖精确查询。

**Example 9-16 `AccountApplicationTests`（p399-400）**
```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes = AccountApplication.class)
@ActiveProfiles(profiles = "test")
public class AccountApplicationTests {
 @Autowired private CustomerRepository customerRepository;
 @Test
 public void customerTest() { /* 建 Account/Customer/CreditCard/Address → save → 断言 */ }
}
```
四个断言分别验证：① 一对一关系持久化成功；② **审计机制生效**（`createdAt` / `lastModified` 非空）；③ 关联（addresses）持久化成功；④ **自定义 finder 方法** `findByEmailContaining` 能查到。
> [!note] 原文导入了 `com.mysql.jdbc.AssertionFailedException` 却用在纯 JPA 测试里，属于示例代码的遗留耦合（书里未说明），知道即可。

##### Spring Data MongoDB（p401）

- MongoDB 是**面向文档**的 NoSQL 库，记录以**类 JSON 的层级文档**存储。
- 加 `spring-boot-starter-data-mongodb`；可配 `spring.data.mongodb.host` / `.port` / `.database`，否则连本地实例。

###### Order Service（p402）

> [!warning] MongoDB 不能内嵌（p402）
> **并非所有 Spring Data 项目都支持把数据源当嵌入式内存库跑**（Spring Data JPA 配 H2/HSQLDB 可以）。**MongoDB 用 C++ 写成，无法作为进程嵌入 JVM 应用** → 本节**必须自己下载安装 MongoDB**。

**Table 9-3. Order Service 的主要用例（p403）**

| 行为 | 涉及的领域类 |
|---|---|
| 为一组产品及其数量下单 | Order, Product |
| 为某个订单把货物配送到一个地址 | Shipment, Address, Order |
| 为某账号的一组订单生成发票 | Invoice, Order, Account |

- DDD 里要把用例拆成**描述 actor 与领域对象交互行为**的陈述句。

**文档类（Example 9-17 ~ 9-22，p404-407）**：MongoDB 用 `@Document`（对应 JPA 的 `@Entity`），`@Id` 来自 `org.springframework.data.annotation.Id`。
```java
@Data @AllArgsConstructor @NoArgsConstructor @Document
public class Invoice extends BaseEntity {
 @Id private String invoiceId;
 private String customerId;
 private List<Order> orders = new ArrayList<Order>();
 private Address billingAddress;
 private InvoiceStatus invoiceStatus;
 public Invoice(String customerId, Address billingAddress) { ...; this.invoiceStatus = InvoiceStatus.CREATED; }
 public void addOrder(Order order) { order.setAccountNumber(this.customerId); orders.add(order); }
}
public enum InvoiceStatus { CREATED, SENT, PAID }
public enum OrderStatus  { PENDING, CONFIRMED, SHIPPED, DELIVERED }
public class LineItem { private String name, productId; private Integer quantity; private Double price, tax; }
```
- `> [!note]` **为什么订单服务用文档库**：因为它是 **aggregate store（聚合存储）** —— 订单提交后**行项目不应再被修改**，每行项目应**代表下单那一刻产品的状态**（所以 `LineItem` 直接把 name/price/tax 快照下来，只留 `productId` 作为对 Inventory Service 中 `Product` 的**远程引用**）。
- `InvoiceRepository extends PagingAndSortingRepository<Invoice, String>` + 自定义 finder `Invoice findByBillingAddress(Address address);`

**MongoDB 审计（Example 9-23 / 9-24，p407-408）**：没有 JPA 那套注解，改用**生命周期监听器**。
```java
@Data
public class BaseEntity { private DateTime lastModified, createdAt; }   // Joda-Time

@Component
class BeforeSaveListener extends AbstractMongoEventListener<BaseEntity> {
 @Override
 public void onBeforeSave(BeforeSaveEvent<BaseEntity> event) {
   DateTime timestamp = new DateTime();
   if (event.getSource().getCreatedAt() == null)
     event.getSource().setCreatedAt(timestamp);
   event.getSource().setLastModified(timestamp);
   super.onBeforeSave(event);
 }
}
```

**Example 9-25 集成测试（p409-410）关键断言**
```java
Assert.assertNotNull(order.getOrderId());
Assert.assertEquals(order.getLineItems().size(), 4);
Assert.assertEquals(order.getLastModified(), order.getCreatedAt());
order = orderRepository.save(order);
Assert.assertNotEquals(order.getLastModified(), order.getCreatedAt());
Assert.assertEquals(invoice.getOrders().size(), 1);
Assert.assertEquals(invoiceRepository.findByBillingAddress(billingAddress), invoice);
```
- 依次验证：① 写入持久层成功；② **审计生效**（首次 save 时 lastModified == createdAt，**再次** save 后就不等了）；③ 嵌套关联可用；④ 自定义 finder 被 Spring Data MongoDB **转成针对 Invoice 文档的 BSON 查询**。
- `@Before` 与 `@After` 同时标在 `reset()` 上，清空两个 repository。
- 样本数据很有梗：`Best. Cloud. Ever. (T-Shirt, Men's Large)` / `Like a BOSH (T-Shirt, Women's Medium)` / `We're gonna need a bigger VM` / `cf push awesome (Hoodie)`，SKU-24642 / 34563 / 12464 / 64233。

##### Spring Data Neo4j（p411）

- 图数据库把对象表示成**节点与关系的连通图**；节点和关系都能带简单值类型和复杂值类型；基于**图论** → **每秒轻松遍历百万级关系**。
- `> [!note]` 与关系库的价值主张**并不同**：「试试在 RDBMS 里建模 Facebook 好友图，然后做个 left outer join」。**在图中，节点之间的关系与节点本身同样重要**；关系可以有方向（单向/双向），例如「某人是另一人的雇员」。
- **Cypher**：Neo4j 的**声明式**查询语言，类似 SQL 但用**模式（patterns）**查询，而不是先定义严格 schema；**图遍历取代了 SQL join**，复杂查询不再难读难写。

###### Inventory Service（p412）

- 业务背景：服装店有**季节性目录**（每季度换产品线）+ **全年常售基础目录** → 目录有**层级**；产品要连到**全球多个仓库**的库存，以便**从离收货地最近的仓发货**。
- 目标：既要处理**连通模型的复杂度**，又**不要在建模上耗费过多时间** —— Neo4j 让建模更直观。

**配置（p413-414）**：加 `spring-boot-starter-data-neo4j`；用 `spring.data.neo4j.uri` / `.username` / `.password` 指向实例。

**图数据建模（p414-416）**
- Neo4j 只有两种原生数据实体：**node** 与 **relationship**。两者都能存 key/value 属性 map。
- **简单值类型**（颜色、性别）→ 存为节点属性；**复杂值类型**（地址）→ **应建模成独立节点**，再用关系连起来。
- Cypher 用 **ASCII art** 表达图模式：节点 `(shipment:Shipment)` 括号包裹，冒号前是变量、冒号后是 label。

```cypher
MATCH (shipment:Shipment)-[r:HAS_ADDRESS]->(address)
WHERE shipment.id = 123
RETURN address
```
- **关系上带属性可以限定复杂值类型**（图 9-12）：一条 `HAS_ADDRESS` 关系上挂 `type` 属性来区分是发件地址还是收件地址：
```cypher
MATCH (shipment:Shipment)-[r:HAS_ADDRESS { type: "SHIP_FROM" }]->(address)
WHERE shipment.id = 123
RETURN address
```
> [!info] 建议复习原书图表：第 415-418 页 - 图 9-12 / 图 9-13
> 图 9-12 展示一个 shipment 节点通过带 `type` 属性的 `HAS_ADDRESS` 关系连到两个 address 节点；图 9-13 是库存限界上下文的完整图模型。核心结论：**关系上的属性是区分同类关系的关键手段，这也是图模型相对关系模型的表达力所在。**

- **映射规则（p418）**：Neo4j 图模型里的 **label 会变成 Spring Data repository**。本例有 6 个：`Address`、`Shipment`、`Inventory`、`Product`、`Catalog`、`Warehouse`。
- 领域类用 `@NodeEntity` + `@GraphId`（来自 `org.neo4j.ogm.annotation`），每个 label 一个包、一个类（Example 9-26 `Address`、9-27 `Product`、9-28 `Warehouse`…）。

**Neo4j 领域类（Example 9-26 ~ 9-31，p419-423）**
```java
// 9-26 Address：@NodeEntity + @GraphId Long id
// 9-27 Product：name, productId, unitPrice（SKU）
// 9-28 Warehouse
@NodeEntity
public class Warehouse {
 @GraphId private Long id;
 private String name;
 @Relationship(type = "HAS_ADDRESS") private Address address;
}
// 9-29 Inventory —— 某仓库中某产品的库存量
@Relationship(type = "PRODUCT_TYPE", direction = "OUTGOING") private Product product;
@Relationship(type = "STOCKED_IN",  direction = "OUTGOING") private Warehouse warehouse;
private InventoryStatus status;
// 9-30 Shipment
@Relationship(type = "CONTAINS_PRODUCT") private Set<Inventory> inventories = new HashSet<>();
@Relationship(type = "SHIP_TO")   private Address deliveryAddress;
@Relationship(type = "SHIP_FROM") private Warehouse fromWarehouse;
private ShipmentStatus shipmentStatus;
// 9-31 Catalog —— 按（可能任意的）组名聚合一组 Product
@Relationship(type = "HAS_PRODUCT", direction = Relationship.OUTGOING)
private Set<Product> products = new HashSet<>();
```
- 注解来自 `org.neo4j.ogm.annotation`（`@NodeEntity` / `@GraphId` / `@Relationship`）。
- **Relationship 类型一览**：`HAS_ADDRESS`、`PRODUCT_TYPE`、`STOCKED_IN`、`CONTAINS_PRODUCT`、`SHIP_TO`、`SHIP_FROM`、`HAS_PRODUCT`。

**Example 9-32 repository（p423）**
```java
package demo.address;
import org.springframework.data.neo4j.repository.GraphRepository;
public interface AddressRepository extends GraphRepository<Address> { }
```
- 沿用本章前面同样的抽象（这里用 `GraphRepository`）；**每个包（= 每个图 label）一个 repository**。
- 包结构见图 9-14（p425）：`demo.address` / `demo.catalog` / `demo.inventory` / `demo.product` / `demo.shipment` / `demo.warehouse`，各自「领域类 + repository」同包。

**Example 9-33 集成测试（p426-428）六步**：建 warehouse → 建 products → 建 catalog → 建 shipment addresses → 建 inventory → 建 shipment。
```java
@Before
public void setup() {
  try {
    this.session.query("MATCH (n) OPTIONAL MATCH (n)-[r]-() DELETE n, r;",
      Collections.emptyMap()).queryResults();
  } catch (Exception e) {
    Assert.fail("can't connect to Neo4j! " + ExceptionUtils.getMessage(e));
  }
}
```
- 直接注入 `org.neo4j.ogm.session.Session` 用 **Cypher 清库**（`MATCH (n) OPTIONAL MATCH (n)-[r]-() DELETE n, r`），连不上就 `Assert.fail` —— 这是 Neo4j 不像 H2 那样能内嵌带来的必然后果。
- 断言：`products.findOne(sample.getId()).getUnitPrice()` 相等；`shipment.getInventories().size() == inventories.size()`。
- 测试数据沿用同一批 T-Shirt SKU：`SKU-24642`(21.99) / `SKU-34563`(14.99) / `SKU-12464`(13.99) / `SKU-64233`(21.99)。

##### Spring Data Redis（p429）

- Redis = 开源 NoSQL，**当今最流行的 key-value 存储之一**；更准确的叫法是 **in-memory data structure store（内存数据结构存储）**。
- 与其他存储最大的不同：**值可以是多种复杂数据结构**，且**为每种数据结构提供各自的一套操作**。
- 支持的数据结构：**Strings、Lists、Sets、Hashes、Sorted sets、Bitmaps 与 HyperLogLogs**。
- `> [!tip]` 为什么这很重要：分布式数据存储的好处是**多个进程/应用/服务器能并发操作同一个 key 的值**。通常做这件事得先把值**反序列化**成语言支持的数据结构（list / set）再操作；Redis 把这些操作**直接做成 API**，因此**可以原子地施加操作，事务粒度比序列化方案更细**。
- Redis 也常用于**进程间通信与消息传递**，还能当 **message broker** 支持 **publish/subscribe**（见 **消息驱动架构** 第 10 章）。

###### Caching（p431）

- Redis 最流行的用例就是**缓存**。Spring Data Redis 实现了 Spring 的 **`CacheManager` 抽象** → **非常适合在微服务架构里做记录的集中式缓存**。

> [!info] 建议复习原书图表：第 431 页 - 图 9-15
> User Service（**绿色**）与 User Web（**蓝色**）的服务架构图。**蓝色 = 无状态服务，不依赖任何挂载的数据库；绿色 = 有一个或多个数据库连接、独占管理一组资源（此处为 User）持久化的服务。** MySQL 与 Redis 两个存储：记录落盘到 MySQL，被请求时**复制到 Redis 作为内存缓存**，按设定的过期时间服务消费者。

- 为什么必须缓存（p432）：MySQL 连接数有限，**超出连接上限 → 库可能挂掉或不可用，直到连接被回收**。用**二级高可用存储**把记录放内存 → **大部分流量由内存缓存服务**，节省主库连接与命中。微服务架构里这是必需的：**资源既要高效服务消费者，又要持久落盘**。
- 自动配置：classpath 上有 `spring-boot-starter-data-redis` → Spring Boot 自动配置 `RedisTemplate`（读 `spring.redis.host` / `spring.redis.port` 等）；**再加 `@EnableCaching` 到 `@Configuration` 类上 → 还会配置一个 Spring Cache `CacheManager`**。

> [!tip] TTL 取舍（p433）
> 务必仔细审视 TTL 过期时间：**很少更新但被频繁请求**的记录 → **延长**过期时间；**频繁变更且频繁被请求**的记录 → **缩短**过期时间，**尤其是那些被修改时没有做缓存驱逐的记录**。

**Example 9-34 `UserService` 注解驱动缓存（p433-434）**
```java
@Service
public class UserService {
 private final UserRepository userRepository;
 @Autowired public UserService(UserRepository userRepository) { ... }

 @CacheEvict(value = "user", key = "#user.getId()")
 public User createUser(User user) { ... }

 @Cacheable(value = "user")
 public User getUser(String id) { return this.userRepository.findOne(id); }

 @CachePut(value = "user", key = "#id")
 public User updateUser(String id, User user) { ... }

 @CacheEvict(value = "user", key = "#id")
 public boolean deleteUser(String id) { ... }
}
```
| 注解 | 语义 |
|---|---|
| `@Cacheable("user")` | 先从 Redis 取；没有就把 MySQL 的 User 记录**放进** Redis |
| `@CachePut(value="user", key="#id")` | 驱逐旧记录并**换成更新后的新记录** |
| `@CacheEvict(value="user", key="#id")` | 从 Redis 缓存中**驱逐**该 ID 的记录 |

- **User 记录的主键被用作 Redis cache manager 生成的 key**；缓存注解用 **SpEL** 从方法参数里取 key。

> [!warning] 共享缓存的 key 冲突（p435）
> 把**一个 Redis 服务器当作多个服务的共享缓存**时要当心：**key 的生成不会带上「服务名」这样的命名空间**。如果**不同服务管理的不同领域概念用了相同的标识符**，就会发生**冲突——一个敏感资源被替换成另一个**（例如请求 User 记录却返回了 Account 记录）。
> **务必为拥有该缓存记录的服务生成使用唯一命名空间的 key。**

- 延伸：Redis 还能做 **HTTP Session 的后端**（见第 5 章 forklift 时用 **Spring Session** 改造 HTTP session，参见 **控制反转** 相关章节讨论）。

##### Summary（p436）

- 本章用不同 Spring Data 项目搭出了 Cloud Native Clothing 在线商店的完整后端：
  - **Account Service（JPA — MySQL）**
  - **Order Service（MongoDB）**
  - **Inventory Service（Neo4j）**
- 并展示了如何用 **Spring Data Redis** 缓存来自上述任一数据源的服务结果。

---

### Chapter 10. Messaging（p437）

> [!abstract] 本章主线
> 消息（messaging）把「发布应用事件」与「跨进程、跨网络的服务」连接起来。先讲 **Martin Fowler《What do you mean by "Event-Driven"?》** 里的三种事件语义，再讲 **Spring Integration**、**消息代理（broker）**、以及其上更简洁的 **Spring Cloud Stream**。

#### 三种事件语义（Fowler, p437）

| 类型 | 含义 |
|---|---|
| **Event notifications**（事件通知） | 一个系统发消息告知领域发生变化。**不期待接收方产生回复**，源系统也不使用回复。事件通知是**不可变的** —— 事件消息内容**不应包含事件生成后被修改过的数据** |
| **Event-carried state transfer**（事件携带状态转移） | 消息**包含接收方处理该事件所需的一切**，**不需要再回调源系统** |
| **Event sourcing**（事件溯源） | 把**导致系统状态变化的领域事件日志存下来**；**可以从任意时间点重放事件来重建系统当前状态** |

- 消息代理（**Apache Kafka、RabbitMQ、ActiveMQ、MQSeries**）充当消息的**仓库与枢纽**：**生产者和消费者连的是 broker，不是彼此**。
- 消息系统**解耦生产者与消费者**：不必同地、同进程，甚至**不必同时可用**。在云环境里这些性质更重要（服务是流动且短暂的）。
- 云平台支持**弹性伸缩**，消息系统是**系统宕机时削峰（throttle load）、需要扩容时做负载均衡**的理想手段。

> [!tip] 让平台来管 broker（p438）
> RabbitMQ / Kafka 虽重要，但**会增加运维开销**。理想情况这项能力应由**平台管理并自动化**。用 Cloud Foundry 的话，**服务目录里就有 RabbitMQ 服务**。

#### Event-Driven Architectures with Spring Integration（p439）

- 前面讨论的都是「**我们发起的、按我们时间表**」的处理；但世界不按我们的时间表运行 —— 有些数据是**连续的、与真实世界事件相连**的，**不能用窗口化处理**。
- 事件源可以是：收到邮件、收到 tweet、目录里出现新文件、XMPP 聊天消息、甚至 **MQTT 微波炉的状态更新**。
- `> [!warning]` **点对点集成是数学上的坏主意**：每个集成点都要与其他所有点连线，连接数是**二项式系数 n(n-1)/2** —— **6 个服务就要 15 条点对点连接**，最终变成 **spaghetti architecture**。

##### Spring Integration 核心（p440）

- 核心是 Spring Framework 的 **`MessageChannel`** 与 **`Message<T>`**：`Message<T>` = **payload + 一组 headers（关于 payload 的元数据）**；`MessageChannel` 类似 `java.util.Queue`，`Message<T>` 在其中流动。
- **概念类比：UNIX 的 pipes-and-filters**（Example 10-1，p440）：
  ```bash
  cat input.txt | grep ERROR | wc -l > output.txt
  ```
  - `cat` / `grep` / `wc` **互相不知道对方存在**，只知道**从 stdin 读、往 stdout 写**。数据的**归一化**让简单原子能组合出复杂方案。
  - `cat` 是**入站适配器**（把文件数据适配成 stdout 上的字符串行）；`>` 是**出站适配器**（把归一化的行变回文件系统上的数据）；`|` 表示**输出流向下一個的输入**。
- Spring Integration 完全同构：数据被归一化为 `Message<T>`（payload + `Map<K,V>` headers），各类消息组件（**filter / router / transformer / adapter / gateway** 等，覆盖 Enterprise Application Integration 模式）通过**具名的 `MessageChannel` 管道**连接。默认行为类似 `java.util.Queue`：**data in, data out**。

##### Messaging Endpoints（p442）

| 组件 | 作用 |
|---|---|
| **Inbound gateway** | 从外部系统接收请求 → 处理成 `Message<T>` → **回一个 reply** |
| **Outbound gateway** | 取 `Message<T>` → 转发到外部系统 → **等待该系统响应**（如 RabbitMQ 指定了 reply destination） |
| **Inbound adapter** | 把外部世界的消息**变成** Spring `Message<T>`。分两种：**polling adapter**（按间隔/速率主动拉取）与 **event-driven adapter** |
| **Outbound adapter** | 反向：把 Spring `Message<T>` 投递成下游系统期望的消息类型 |
| **filter** | 施加条件决定消息是否继续 —— 相当于 Java 里的 `if (...)` |
| **router** | 施加测试决定消息**发往哪条下游** —— 相当于消息的 `switch` 语句 |
| **transformer** | 对消息做些处理（可选地**增强**或**改变**它）再发出 |
| **splitter** | 按消息的某个属性**拆成多条更小的消息**（如一个订单消息 → 每个行项目一条消息进入履约流程） |
| **aggregator** | 把**通过某个唯一属性关联**的多条消息**合成**一条发出 |

- 自带适配器覆盖 MQTT、Twitter、email、(S)FTP(S)、XMPP、TCP/UDP 等。
- 每个 endpoint 可以**产出输出值传给下游，或返回 `null` 终止处理**。
- `> [!note]` **集成流知道系统，参与其中的组件不需要知道** → 容易从小的、原本孤立的服务组合出复杂方案。**构建集成流的过程本身就迫使你做合理的服务分解**：它们必须能以「含 payload 的消息」通信，**payload 的 schema 就是契约** —— 这个性质在分布式系统里非常有用。

##### From Simple Components, Complex Systems（p444）

- Spring Integration 支持事件驱动架构：可以**每 10 秒轮询一次文件系统**，新文件出现就发一条 `Message<T>`；也可以**监听 Apache Kafka topic**。**适配器负责响应外部事件**，让你不必操心消息从哪来，只要专注处理。
- `> [!tip]` **这就是集成领域的依赖注入**：DI 让组件代码不必操心**资源的初始化与获取**（`javax.sql.DataSource` 从哪来？谁在乎！可能来自测试里的 mock、传统应用服务器的 JNDI、或 Spring Boot 配置的 bean）。**Hollywood Principle：「Don't call me, I'll call you!」** Spring Integration 同理：**代码不知道消息从哪来**。

**Example 10-2 `IntegrationConfiguration`（p444-446）** —— Java DSL + Java 8 lambda
```java
@Bean
IntegrationFlow etlFlow(
  @Value("${input-directory:${HOME}/Desktop/in}") File dir) {
  return IntegrationFlows
    .from(Files.inboundAdapter(dir).autoCreateDirectory(true),
      consumer -> consumer.poller(spec -> spec.fixedRate(1000)))
    .handle(File.class, (file, headers) -> {
      log.info("we noticed a new file, " + file);
      return file;
    })
    .routeToRecipients(
      spec -> spec.recipient(csv(), msg -> hasExt(msg.getPayload(), ".csv"))
        .recipient(txt(), msg -> hasExt(msg.getPayload(), ".txt"))).get();
}
@Bean MessageChannel txt() { return MessageChannels.direct().get(); }
@Bean MessageChannel csv() { return MessageChannels.direct().get(); }
```
- 要点：① `Files.inboundAdapter(dir).autoCreateDirectory(true)` + `poller(fixedRate(1000))` **每秒扫一次目录**；② `handle` 记录日志并把 payload 往下传；③ **`routeToRecipients` 按扩展名路由到具名 channel**；④ `txtFlow` / `csvFlow` 各自 `IntegrationFlows.from(txt()/csv())` 处理。
- **channel 是逻辑解耦**：两端是什么不重要，只要有指向它的引用。今天消费者是个日志 `MessageHandler<T>`，明天可以是**写消息到 Apache Kafka** 的组件。也可以**从消息到达 channel 的那一刻开始一个流** —— 它怎么到 channel 的无关紧要（REST API、Kafka 适配器、监听目录都行），**只要把入站消息适配成 `java.io.File` 并投到正确的 channel**。

**Example 10-3 ~ 10-6 用 Spring Integration 触发 Spring Batch 作业（p447-451）**
- 传统批处理按 cron 固定时间跑 → **运行之间有空闲时间，延迟了结果**。改用 Spring Integration：**新文件一出现就启动批处理作业**。
- 流程：监听 inbound file adapter → **转换成 payload 为 `JobLaunchRequest` 的消息**（描述要启动哪个 `Job` 及其 `JobParameters`）→ 转发给 **`JobLaunchingGateway`**（输出 `JobExecution`）→ **router 检查 `ExitStatus`** 决定路由到 `completed` 还是 `invalid` channel → 对应流把输入文件**移动到已完成/错误目录**。

```java
// Example 10-3 两个 channel
@Bean MessageChannel invalid()   { return MessageChannels.direct().get(); }
@Bean MessageChannel completed() { return MessageChannels.direct().get(); }

// Example 10-4 主流程
@Bean
IntegrationFlow etlFlow(
  @Value("${input-directory:${HOME}/Desktop/in}") File directory,
  BatchChannels c, JobLauncher launcher, Job job) {
  return IntegrationFlows
    .from(Files.inboundAdapter(directory).autoCreateDirectory(true),
      cs -> cs.poller(p -> p.fixedRate(1000)))
    .handle(File.class, (file, headers) -> {
      String absolutePath = file.getAbsolutePath();
      JobParameters params = new JobParametersBuilder()
        .addString("file", absolutePath).toJobParameters();
      return MessageBuilder.withPayload(new JobLaunchRequest(job, params))
        .setHeader(ORIGINAL_FILE, absolutePath)
        .copyHeadersIfAbsent(headers).build();
    })
    .handle(new JobLaunchingGateway(launcher))
    .routeToRecipients(spec -> spec.recipient(c.invalid(), this::notFinished)
      .recipient(c.completed(), this::finished)).get();
}
private boolean finished(Message<?> msg) {
  return JobExecution.class.cast(msg.getPayload()).getExitStatus()
    .equals(ExitStatus.COMPLETED);
}
```
- `setHeader(ORIGINAL_FILE, absolutePath)` 把原文件路径塞进 header（后续两个流用 `FileHeaders.ORIGINAL_FILE` 取回并 `mv` 文件）。
- `FinishedFileFlowConfiguration` 在移动文件后还用 `JdbcTemplate` 查 `select * from CONTACT` 并逐条打日志；`InvalidFileFlowConfiguration` 只移动到 errors 目录然后返回 `null` 终止流。
- `> [!note]` **`MessageChannel` 定义用于解耦不同的集成流**：只用一个 channel 作为连接，就能复用公共功能、组合出更高阶的系统。**`MessageChannel` 就是接口。**

#### Message Brokers, Bridges, the Competing Consumer Pattern, and Event Sourcing（p452）

- 上例是**单进程内的消息流**；因为一切都建立在 channel 之上，**在 inbound file adapter 和实际启动 Spring Batch 作业的节点之间插入一个消息代理是轻而易举的** → 可以把工作**横向扩展到 Cloud Foundry 集群上**。
- 云原生架构里你不太可能去集成文件系统，但**一定会有非事务性的事件源（producer）和汇（consumer）**。可以为每个服务设计 **saga 模式与补偿事务**……**但用消息代理可能更简单**。
- **消息代理概念极简**：消息投递到 broker 后被存储并投递给已连接的消费者；**若没有消费者连接，broker 存着，等消费者连上再重投**。
- 两种 destination（想象成邮箱）：**publish-subscribe** 与 **point-to-point**。

##### Publish-Subscribe Destination（p453）

- 一条消息**投递给所有已连接的消费者**（像用扩音器对满屋子人广播）。
- 支持 **event collaboration（事件协作）**：多个系统**各自维护自己对世界状态的视图（perspective）**。新事件从不同组件到达时，每个系统**更新自己的应用状态视图**。
- 例子：`ProductService` 新增条目 → 发布描述 delta 的事件 → `SearchEngine` 更新本地绑定的 ElasticSearch 索引、`InventoryService` 更新本地 RDBMS、`RecommendationService` 更新本地 Neo4j。**这些系统不再需要向 ProductService 询问任何事情。**
- **如果把每个领域事件记录进一个有序日志 → 就能做时间查询（temporal query）：重建系统在任意历史时刻的状态。任何服务失败后，其本地状态可以完全从日志重建 —— 这就是 Event Sourcing**，构建分布式系统时非常强大的工具。

##### Point-to-Point Destination（p454）

- 一条消息**只投递给一个消费者**（即使连了多个）—— 像在人群里只对一个人说秘密。
- 多个消费者**尽力从该 destination 抽干消息** → 效果类似**负载均衡：工作按已连接消费者数量被分摊**。这就是 **competing consumers pattern**，是**利用云环境弹性（横向容量弹性且几乎无限）的理想方式**。
- **消息代理有自己的「资源本地」事务概念**：生产者可投递后可撤回（回滚消息）；消费者可接受投递、尝试处理、然后 **acknowledge**，出错则把消息**退回 broker（回滚投递）**。**最终双方会就状态达成一致。**
- `> [!note]` **与分布式事务的区别**：消息代理引入了**时间变量 / 时间解耦（temporal decoupling）**，从而简化服务间集成、让分布式系统中的状态更容易推理 —— **你可以确保两个本来非事务的资源最终就状态达成一致**。从这个意义上说，**消息代理桥接（bridges）了两个非事务资源**。
- 代价：**多了一个活动部件**，需要掌握灾备、备份、扩容的成熟做法（但**一次掌握，所有服务复用**；否则每个服务都得自己重新发明或者干脆没有这些性质）。**如果平台（如 Cloud Foundry）已经替你管理 broker，那用 broker 是个非常容易做的决定。**

#### Spring Cloud Stream（p455）

- Spring Integration 能解决问题，但对微服务来说**显得笨重（a bit too clumsy）**：我们不想接 Twitter 或 email，更可能用 **RabbitMQ / Apache Kafka**。每次都显式配置入站/出站适配器会产生**认知失调** → **往上走一层**。
- Spring Cloud Stream **构建在 Spring Integration 之上，以 channel 为交互模型的核心**；它**隐含约定、支持轻松外置配置**，换来的是**「用 broker 连接服务」这一常见场景变得干净简洁**。
- **Binder（绑定器）**：按约定连到 broker。RabbitMQ（AMQP）的 binder 是 `org.springframework.cloud:spring-cloud-starter-stream-rabbit`。
- 分层关系：**Spring Cloud Stream → Spring Integration（提供入站/出站适配器）→ Spring AMQP（提供 `AmqpOperations`、`RabbitTemplate`、`ConnectionFactory` 等底层）**；Spring Boot 按默认值或属性自动配置 `ConnectionFactory`。**在一台装着未经改动的 RabbitMQ 的机器上，这个应用开箱即用。**

##### A Stream Producer（p457）

**Example 10-7 `ProducerChannels`（p457）**
```java
public interface ProducerChannels {
  String DIRECT = "directGreetings";
  String BROADCAST = "broadcastGreetings";
  @Output(DIRECT)    MessageChannel directGreetings();
  @Output(BROADCAST) MessageChannel broadcastGreetings();
}
```
- **Spring Cloud Stream 的核心是 binding**：binding 通过 `MessageChannel` 定义到其他服务的**逻辑引用**，**由 Spring Cloud Stream 替我们连接**。从业务逻辑看，下游/上游服务就是 channel 另一端的**未知者**。
- 默认 stream 名取自 `MessageChannel` **方法名**；**在接口里提供 String 常量**可避免 magic string。
- **`@Output`** = 放入该 channel 的消息会被**发送出去**（最终经 Spring Integration 的 outbound channel adapter）；**`@Input`** 则相反。

**Example 10-8 `application.properties`（p458）**
```properties
spring.cloud.stream.bindings.broadcastGreetings.destination=greetings-pub-sub
spring.cloud.stream.bindings.directGreetings.destination=greetings-p2p
spring.rabbitmq.addresses=localhost
```
- 命名规则：`spring.cloud.stream.bindings.` 之后、`.destination` 之前的那一段**必须匹配 Java `MessageChannel` 的名字** —— 这是**应用的本地视角**；`=` 后面是**生产者与消费者约定的汇合点（rendezvous point）**，**两边必须写完全相同的名字**，它就是所配置 broker 里的 destination 名。

**Example 10-9 直接操作 channel 的 producer（p458-459）**
```java
@SpringBootApplication
@EnableBinding(ProducerChannels.class)
public class StreamProducer { ... }

@RestController
class GreetingProducer {
  private final MessageChannel broadcast, direct;
  @Autowired GreetingProducer(ProducerChannels channels) {
    this.broadcast = channels.broadcastGreetings();
    this.direct = channels.directGreetings();
  }
  @RequestMapping("hi{name}")
  ResponseEntity<String> hi(@PathVariable String name) {
    String message = "Hello, " + name + "!";
    this.direct.send(MessageBuilder.withPayload("Direct: " + message).build());
    this.broadcast.send(MessageBuilder.withPayload("Broadcast: " + message).build());
    return ResponseEntity.ok(message);
  }
}
```
- `@EnableBinding` **激活 Spring Cloud Stream**；注入被填充好的 `ProducerChannels`，在构造器里解引用出所需 channel。
- 这就是**普通的 Spring Framework channel**，所以可以直接用 `MessageBuilder` API 创建 `Message<T>`。

**Example 10-10 改用 messaging gateway（p460-461）**
```java
@SpringBootApplication
@EnableBinding(ProducerChannels.class)
@IntegrationComponentScan
public class StreamProducer { ... }

@MessagingGateway
interface GreetingGateway {
  @Gateway(requestChannel = ProducerChannels.BROADCAST) void broadcastGreet(String msg);
  @Gateway(requestChannel = ProducerChannels.DIRECT)    void directGreet(String msg);
}

@RestController
class GreetingProducer {
  private final GreetingGateway gateway;
  @RequestMapping(method = RequestMethod.GET, value = "hi{name}")
  ResponseEntity<?> hi(@PathVariable String name) {
    this.gateway.directGreet("Direct: " + message);
    this.gateway.broadcastGreet("Broadcast: " + message);
    return ResponseEntity.ok(message);
  }
}
```
- **Messaging gateway 设计模式**：**把客户端藏在消息逻辑之后**。从客户端看，gateway 就是个普通对象 —— **今天定义一个同步服务接口，明天抽换成基于 messaging gateway 的实现，没人会察觉**。
- `@IntegrationComponentScan`：多数 Spring 框架为自定义组件注册 stereotype 注解，但 **Spring Integration 还能把接口定义变成 bean**，所以需要这个专门的注解来激活它的组件扫描。

##### A Stream Consumer（p462）

**Example 10-11 `ConsumerChannels`（p462）**
```java
public interface ConsumerChannels {
  String DIRECTED = "directed";
  String BROADCASTS = "broadcasts";
  @Input(DIRECTED)   SubscribableChannel directed();
  @Input(BROADCASTS) SubscribableChannel broadcasts();
}
```
- 用 `@Input`（自然），返回类型是支持订阅的 `MessageChannel` 子类型 **`SubscribableChannel`**。
- `> [!warning]` 值得反复强调：**这些 channel 名不必与生产者侧一致 —— 只有 broker 里的 destination 名必须一致。**（`directed` vs 生产者的 `directGreetings`，但 destination 都是 `greetings-p2p`。）

> [!note] 默认全是 publish-subscribe
> **Spring Cloud Stream 里所有 binding 默认都是 publish-subscribe**。想要「独占 / 点对点」的效果，要用 **consumer group**：例如名为 `foo` 的组里有 10 个消费者实例，**只有 1 个**会看到某条消息。
> 分布式系统里无法保证服务总在运行，所以还要用 **durable subscription（持久订阅）** 确保消费者重连后消息被重新投递。

**Example 10-12 消费者 `application.properties`（p462-463）**
```properties
spring.cloud.stream.bindings.broadcasts.destination=greetings-pub-sub
spring.cloud.stream.bindings.directed.destination=greetings-p2p
spring.cloud.stream.bindings.directed.group=greetings-p2p-group
spring.cloud.stream.bindings.directed.durableSubscription=true
server.port=0
spring.rabbitmq.addresses=localhost
```
- `server.port=0` → **随机端口**，方便同一台机器起多个消费者实例。
- `group=greetings-p2p-group` → 该组内**只有一个节点**会看到消息；`durableSubscription=true` → broker 会存储并重投失败消息。

**Example 10-13 基于 Spring Integration Java DSL 的消费者（p463-464）**
```java
private IntegrationFlow incomingMessageFlow(SubscribableChannel incoming, String prefix) {
  return IntegrationFlows
    .from(incoming)
    .transform(String.class, String::toUpperCase)
    .handle(String.class, (greeting, headers) -> {
      log.info("greeting received in IntegrationFlow (" + prefix + "): " + greeting);
      return null;
    }).get();
}
@Bean IntegrationFlow direct(ConsumerChannels channels) {
  return incomingMessageFlow(channels.directed(), "directed");
}
@Bean IntegrationFlow broadcast(ConsumerChannels channels) {
  return incomingMessageFlow(channels.broadcasts(), "broadcast");
}
```
- 两条流做的事一样：**收到 → 转成大写 → 打日志 → 返回 `null` 终止处理**。

> [!tip] 动手验证（p464）
> 1. 起 **1 个** producer、**3 个** consumer，访问 `http://localhost:8080hiWorld` → **3 个 consumer 的日志里都有 broadcast 消息**；**只有 1 个**（不知道是哪个，所以要看所有控制台）有 direct 消息。
> 2. 加大难度：**杀掉全部 consumer**，再访问 `http://localhost:8080hiAgain`。消费者全挂了，但因为**点对点连接是 durable 的**，**只要重启其中一个 consumer，就会看到那条 direct 消息到达并打印**。

##### Summary（p465）

- 消息为**复杂的分布式交互**提供了通信通道。后面几章会看到：**批处理方案、工作流引擎、以及服务本身，都可以用「消息底座」连接起来**。

---

### Chapter 11. Batch Processes and Tasks（p466）

> [!abstract] 本章主线
> 云带来前所未有的规模：**起实例几乎不要钱，尘埃落定后再缩容也容易**。只要工作**可并行**，就能靠规模提升效率 —— 许多问题是 **embarrassingly parallel（无需节点间协调）**，另一些需要一点协调；**这两类都是云计算环境的理想负载**，而有些本质上是串行的。本章看几种**旧的和新的**用微服务摄取与处理数据的方式。

#### Batch Workloads（p467）

- 批处理历史悠久：**同一时间处理一批输入数据**。历史上是**更高效利用计算资源**的方式 —— 把机器成本摊销：**白天优先交互式工作（操作员在用机器），夜里跑非交互式工作**（否则机器闲置）。
- `> [!note]` **在云时代，「提高机器利用率」已经不是采用批处理的令人信服的理由了**（容量几乎无限且短暂）。
- 但批处理对**大数据集**依然有吸引力：**顺序数据（SQL 数据、.csv 文件等）**天然适合批处理 —— 文件、SQL 表游标、事务这些**昂贵资源可以在一大块数据上保持复用**，处理更快。
- **window（窗口）** 概念：界定一组数据与另一组数据的**上下界**。可以是**时间窗口**（最近 60 分钟的记录、最近 24 小时的日志），也可以是**逻辑窗口**（前 1000 条记录、具有某属性的全部记录）。
- **chunk（块）**：数据集太大放不进内存时按更小的块处理。例：2000 万行的产品销售表，`SELECT * FROM PRODUCT_SALES` 会把整个数据集载入内存直接压垮系统；**分页**每次只载 1000（或 10000）条**高效得多**。**顺序或并行处理块，直到访完全部记录，而不必同时把所有东西装进内存。**
- **前提**：批处理带来处理效率，**前提是系统能容忍陈旧数据（stale data）**。例如**周销售报表**直到周末才需要计算上周的销售额。
> [!note] 原文瑕疵：p467 末尾出现一整段字符乱序的抽取残留（`'t d t l l t l t k' l til th d f th k`），结合 p468 首行可还原为 “a weekly sales report won't need to calculate last week's sales until the end of the week.”，已按此理解。

#### Spring Batch（p469）

- Spring Batch 支持处理**大量记录**：含**日志/追踪、事务管理、作业处理统计、作业重启、skip、资源管理**；已成为 **JVM 上批处理的事实工业标准**。
- 核心概念：**Job** → 多个 **Step** → 每个 Step 提供一个上下文给可选的 **`ItemReader` / `ItemProcessor` / `ItemWriter`**（图 11-1）。

> [!info] 建议复习原书图表：第 469 页 - 图 11-1
> Spring Batch 作业的领域模型：Job 含多个 Step，Step 内含 ItemReader / ItemProcessor / ItemWriter。核心结论：**Step 之间可用路由逻辑（条件、并发、基本循环）引导数据流向；Step 也可以用 tasklet 定义通用业务功能。**

| 组件 | 职责 |
|---|---|
| **`ItemReader`** | 从外部世界（.csv / XML 文档 / SQL 数据库 / 目录等）取输入，**适配成作业里能逻辑处理的 item**。item 可以是任何东西：数据库记录、文本文件的一段、.csv 的一行、XML 文档的一节。**一次读一个 item，但会按指定 chunk size 把结果累积到缓冲区** |
| **`ItemProcessor`** | 拿到 `ItemReader` 的每个 item，负责**处理与转换**（data in, data out）。**是做暂存、校验、或与输入输出无关的通用业务逻辑的理想位置** |
| **`ItemWriter`** | 拿到的是**累积的（不是单个）** items（来自 processor 或 reader），**把累积的一块 items 写入数据库或文件**，**每次最多写 chunk size 条** |

- **为什么按批写**：对大多数 I/O 类型，**批量写 item 更高效** —— 批量缓冲写行更高效，**批量写数据库更是高效得多**。

##### Our First Batch Job（p471）

**Example 11-1 一个含三个 Step 的 Job（p471-472）**
```java
@Configuration
class BatchConfiguration {
 @Bean
 Job etl(JobBuilderFactory jbf, StepBuilderFactory sbf,
   Step1Configuration step1, Step2Configuration step2,
   Step3Configuration step3) throws Exception {
   Step setup = sbf.get("clean-contact-table").tasklet(step1.tasklet(null)).build();
   Step s2 = sbf.get("file-db").<Person, Person>chunk(1000)
     .faultTolerant()
     .skip(InvalidEmailException.class).retry(HttpStatusCodeException.class)
     .retryLimit(2).reader(step2.fileReader(null))
     .processor(step2.emailValidatingProcessor(null))
     .writer(step2.jdbcWriter(null))
     .build();
   Step s3 = sbf.get("db-file")
     .<Map<Integer, Integer>, Map<Integer, Integer>>chunk(100)
     .reader(step3.jdbcReader(null)).writer(step3.fileWriter(null)).build();
   return jbf.get("etl").incrementer(new RunIdIncrementer())
     .start(setup).next(s2).next(s3).build();
 }
}
```
- 用 **`JobBuilderFactory`** 与 **`StepBuilderFactory`** 定义；各 Step 的 bean 定义在单独的配置类里，注入后方便解引用。
- **Tasklet** = **自由形态的回调，你可以在里面做任何事**；把它放进 Step 里就描述了它相对作业其余部分的执行时机。
- **`faultTolerant()`** → 配置 **skip 策略**（什么异常时跳过单条记录）与 **retry 策略**（什么异常时对给定 item 重试、重试几次）。`retryLimit(2)`：重试 2 次才算错误。
- `> [!tip]` Spring Batch 在这里给了**大量旋钮**，让你**不必因为一条格式错误的数据就中止整个作业**。
- **`@Bean` 方法带参数但用 `null` 调用的惯用法**：`step2.fileReader(null)` —— bean **早已被容器用容器提供的参数创建好**，该方法返回的是**缓存的、预先创建的实例**，所以传 `null` 没问题。
- **Job 的参数化与身份（p473）**：参数**参与构成 Job 的身份**，身份保存在**数据库的元数据表**里。**用相同参数启动同一个 Job 两次会被拒绝**（元数据表已记录见过这个 job）。这里配 **`RunIdIncrementer`**：若 `run.id` 参数已存在就**递增**派生出新 key。
- **失败与重启（p473）**：读失败导致作业中止 → Spring Batch 先跑配置的 retry/skip 策略尝试继续；仍失败则**进度被记录在元数据表**，操作员可决定**重启（restart，而非另起一个重复实例）**，作业**从中断处恢复**。可行是因为某些 `ItemReader` 读的是**进度可记录的有状态资源**（如文件）。
- **性能（p473）**：默认**单线程串行**读。可以给 Job 配 **`TaskExecutor`** → 并发读，**读时间约等于除以线程数**。

> [!warning] 二选一（p473）
> **你可以重试失败作业（依靠记录的 offset），也可以用 `TaskExecutor` 并行化读取 —— 但不能两个都做！** 因为 **offset 存在 thread local 里**，并行会**污染其他线程观察到的值**。

- **Spring Batch 是有状态的**：它**在数据库里为所有运行中的作业维护元数据表**，记录**作业进行到哪、退出码是什么、是否跳过了某些行（以及是跳过了还是导致中止）**。操作员（或自治 agent）可据此决定**重跑还是人工介入**。
- **开箱即用**：Spring Boot 的 Spring Batch 自动配置会**找一个 `DataSource`，并根据 classpath 上的 schema 自动创建相应的元数据表**（Example 11-2，MySQL 里 9 张表）：
  `BATCH_JOB_EXECUTION`、`BATCH_JOB_EXECUTION_CONTEXT`、`BATCH_JOB_EXECUTION_PARAMS`、`BATCH_JOB_EXECUTION_SEQ`、`BATCH_JOB_INSTANCE`、`BATCH_JOB_SEQ`、`BATCH_STEP_EXECUTION`、`BATCH_STEP_EXECUTION_CONTEXT`、`BATCH_STEP_EXECUTION_SEQ`
- **本例的两级容错（p474）**：用了一个**第三方 web 服务**（可能不可用）—— **拔掉网线就能模拟其不可用**：会连接失败、抛 `HttpStatusCodeException` 子类、然后被重试。`skip(InvalidEmailException.class)` 则让**校验不通过的记录被跳过**。

**Example 11-3 `Step1Configuration`（p474-475）**
```java
@Bean
Tasklet tasklet(JdbcTemplate jdbcTemplate) {
  return (contribution, chunkContext) -> {
    log.info("starting the ETL job.");
    jdbcTemplate.update("delete from PEOPLE");
    return RepeatStatus.FINISHED;
  };
}
```
- 这个 Tasklet 的作用是**清空 `PEOPLE` 表做暂存**，为第二步让路。

**Example 11-4 输入 .csv（p475）**
```
tam mie,30,tammie@email.com
srinivas,35,srinivas@email.com
lois,53,lois@email.com
...
```
（三列：name / age / email）

**Example 11-5 `Step2Configuration`（p475-477）**
```java
@Bean @StepScope
FlatFileItemReader<Person> fileReader(
  @Value("file://#{jobParameters['input']}") Resource in) throws Exception {
  return new FlatFileItemReaderBuilder<Person>().name("file-reader")
    .resource(in).targetType(Person.class).delimited().delimiter(",")
    .names(new String[] { "firstName", "age", "email" }).build();
}
@Bean
ItemProcessor<Person, Person> emailValidatingProcessor(
  EmailValidationService emailValidator) {
  return item -> {
    String email = item.getEmail();
    if (!emailValidator.isEmailValid(email)) throw new InvalidEmailException(email);
    return item;
  };
}
@Bean
JdbcBatchItemWriter<Person> jdbcWriter(DataSource ds) {
  return new JdbcBatchItemWriterBuilder<Person>().dataSource(ds)
    .sql("insert into PEOPLE( AGE, FIRST_NAME, EMAIL)"
       + " values (:age, :firstName, :email)").beanMapped().build();
}
```
- **`@StepScope`**：标注的 bean **不是单例**，**每次作业运行都会重新创建**。
- `@Value("file://#{jobParameters['input']}")` 用 **SpEL 从 Spring Batch 的 `jobParameters` 上下文取 input 参数** —— 常见做法：**今天跑指向今天日期的文件，明天用另一个文件跑同一个作业**。
- `JdbcBatchItemWriter` 的**命名参数对应 `Person` POJO 的 JavaBean 属性**（`.beanMapped()`）。

**Example 11-6 `Step3Configuration`（p477-478）** —— 分析结果：统计每个年龄出现多少次
```java
@Bean
JdbcCursorItemReader<Map<Integer, Integer>> jdbcReader(DataSource dataSource) {
  return new JdbcCursorItemReaderBuilder<Map<Integer, Integer>>()
    .dataSource(dataSource).name("jdbc-reader")
    .sql("select COUNT(age) c, age a from PEOPLE group by age")
    .rowMapper((rs, i) -> Collections.singletonMap(rs.getInt("a"), rs.getInt("c")))
    .build();
}
@Bean @StepScope
FlatFileItemWriter<Map<Integer, Integer>> fileWriter(
  @Value("file://#{jobParameters['output']}") Resource out) { ... }
```
- `JdbcCursorItemReader` 执行查询并遍历结果集，用**与 `JdbcTemplate` 相同的 `RowMapper<T>`** 把每行映射成 `Map<Integer,Integer>`（age → count）。
- **writer 是有状态的，每次作业运行都要重建**（因为每次写到不同名的文件）。`FlatFileItemWriter` 需要一个 **`LineAggregator`**（这里是 `DelimitedLineAggregator`，分隔符 `,`）来把 POJO 变成要写入输出 .csv 的列。

**Example 11-7 `BatchApplication`（p478-479）**
```java
@EnableBatchProcessing
@SpringBootApplication
public class BatchApplication {
  @Bean CommandLineRunner run(JobLauncher launcher, Job job,
    @Value("${user.home}") String home) {
    return args -> launcher.run(job,
      new JobParametersBuilder().addString("input", path(home, "in.csv"))
        .addString("output", path(home, "out.csv")).toJobParameters());
  }
}
```
- Spring Boot 自动配置**默认会在启动时跑作业**；本例作业**需要参数**，所以**禁用了默认行为**，改为在 `CommandLineRunner` 里显式启动。
- **Job 默认同步运行**；`JobLauncher#run` 返回 **`JobExecution`** 可用于查询状态。**若配置的 `JobLauncher` 有 `TaskExecutor`，则作业可异步运行。**

**Spring Cloud Task 预告（p480）**：Spring Cloud Task 是一个**通用抽象，用于管理（并使之可观测）那些「跑完就终止」的进程**。它适用于**任何定义了 `CommandLineRunner` 或 `ApplicationRunner` 实现的 Spring Boot 服务**（这两个是简单回调接口，出现在 Spring bean 上时会被回调 `main(String args[])` 的 `String[]` 参数）。**Spring Boot 会自动配置一个 `CommandLineRunner` 来运行应用上下文里已存在的 Spring Batch Job** → 所以 **Spring Batch 作业天生就是 Spring Cloud Task 的候选**。

#### Scheduling（p481）

「这些作业怎么调度？」的几种答案：

| 方案 | 说明 / 缺陷 |
|---|---|
| **cron** | 如果作业是 **fat-jar 部署物**、配置来自命令行参数或环境变量等环境配置源，**且只有一个节点**，那老牌 cron 可能就够了 |
| **JDK `ScheduledExecutorService` / Spring `@Scheduled`** | `@Scheduled` 委派给 `java.util.concurrent.Executor`。**主要缺陷：不做记账（不知道作业是否跑过）、没有内建的集群概念。** 跑作业的节点挂了会不会在别的节点被替换重启？挂掉的节点恢复了怎么办？**如何避免经典的 split-brain（两个节点都以为自己是 leader 而并发运行）？** |
| **商业调度器**：BMC、Flux Scheduler、Autosys | 功能强大，能跨集群调度任意作业类型；能用，**但在云环境里可能不如你希望的那么顺手** |
| **Quartz** | Spring 有集成；**在集群里跑得很好**，开源，在云环境里也容易跑起来 |
| **领导选举（leadership election）** | 用**领导选举**管理集群中 leader 节点的升迁与降位。**leader 节点必须是有状态的，否则有把同一份工作跑两次的风险。** Spring Integration 有支持**领导选举与分布式锁**的抽象，实现委派给 **Apache Zookeeper、Hazelcast、Redis** 等 —— 可以**事务性地把一个节点转出领导位、把另一个转入**。leader 节点按调度把工作分给集群里其他节点，节点间通信**用消息就够了** |

> [!note] 原书的冷水（p482）
> 「这里有很多答案，但值得强调的是 —— **这并不是一个特别有意思的问题**，因为**今天很多工作负载是事件驱动的，而不是调度驱动的**。」

#### Remote Partitioning a Spring Batch Job with Messaging（p483）

- `TaskExecutor` 只能并行化**读**。Spring Batch 还支持通过两种机制并行化**写**：**remote partitioning（远程分区）** 与 **remote chunking（远程分块）**。
- 两者功能上都是**把一个 step 的控制权转发给集群里另一个节点**（通常通过消息底座连接，即 Spring Framework 的 `MessageChannel`）。

| | 机制 | 适用 |
|---|---|---|
| **Remote partitioning** | 向另一个节点**发布一条包含要读取的记录范围**（如 0–100、101–200…）的消息，**在那边真正运行 `ItemReader`/`ItemProcessor`/`ItemWriter`**。**要求 worker 节点能完全访问 leader 节点的所有资源**（例如要读文件中的一段记录，就得能访问那个文件）。**各 worker 返回的状态由 leader 节点聚合** | **作业在 `ItemReader`/`ItemWriter` 上是 I/O 密集型 → 选它** |
| **Remote chunking** | **数据在 leader 节点读**，通过网络发给 worker 节点处理，**处理结果再送回 leader 节点写入** | **作业在 `ItemProcessor` 上是 CPU 密集型 → 选它** |

- 两者都契合 Cloud Foundry 的弹性：**想开多少节点就开多少，作业跑完再缩掉**。
- 参考：Spring Batch 负责人 **Michael Minella** 在 2012 年 Chicago Java Users Group 的演讲讲得很细。
- **批处理几乎总是 I/O 密集型 → remote partitioning 的应用场景比 remote chunking 更多**（当然因人而异）。

**Example 11-8 用 profile 切分代码（p484）**
```java
package partition;
public class Profiles {
  public static final String WORKER_PROFILE = "worker";
  public static final String LEADER_PROFILE = "!" + WORKER_PROFILE;
}
```
- 远程分区应用里**有些代码只存在于 worker 节点、有些只在 leader 节点、有些两边都有** —— Spring 提供了天然机制在同一份代码库里强制这种划分：**profiles**。
- leader 与 worker 通过消息协调，**具体是通过 `MessageChannel`**，可以是 **Spring Cloud Stream 驱动的、连到 RabbitMQ / Apache Kafka 的 channel**。
- 示例作业：把 `PEOPLE` 表的全部记录复制到另一张空表 `NEW_PEOPLE`（只有一个 step，避免被作业领域分心）。

**Example 11-9 `PartitionApplication`（p485-486）**
```java
@EnableBatchProcessing
@IntegrationComponentScan
@SpringBootApplication
public class PartitionApplication {
  @Bean(name = PollerMetadata.DEFAULT_POLLER)
  PollerMetadata defaultPoller() {
    return Pollers.fixedRate(10, TimeUnit.SECONDS).get();
  }
  @Bean JdbcTemplate jdbcTemplate(DataSource dataSource) { ... }
}
```
- `@EnableBatchProcessing` + `@IntegrationComponentScan` **同时激活 Spring Batch 与 Spring Integration**；为需要轮询的 `MessageChannel` 指定**全局默认 poller（10 秒）**。

**Example 11-10 `JobConfiguration`（p486）**
```java
@Configuration
@Profile(Profiles.LEADER_PROFILE)
class JobConfiguration {
  @Bean Job job(JobBuilderFactory jbf, LeaderStepConfiguration lsc) {
    return jbf.get("job").incrementer(new RunIdIncrementer())
      .start(lsc.stagingStep(null, null))
      .next(lsc.partitionStep(null, null, null, null)).build();
  }
}
```
- **Job 只在 leader profile 下存在**。第一个 step 是 Tasklet，重置 `NEW_PEOPLE` 表；第二个是**分区 step，把工作分派给其他节点**。
- **分区 step 在 leader 节点上不干活，它像个代理节点。** 它需要知道 **grid size（有多少 worker 节点）**。书里用属性 `${partition.grid-size:4}` 硬编码，但**也可以动态解析**：用 Spring Cloud 的 **`DiscoveryClient`** 抽象查服务实例，或**查询底层平台 API（如 Cloud Foundry API Client）** 问规模。

**Example 11-11 `LeaderStepConfiguration`（p486-488）**
```java
@Bean Step stagingStep(StepBuilderFactory sbf, JdbcTemplate jdbc) {
  return sbf.get("staging").tasklet((contribution, chunkContext) -> {
    jdbc.execute("truncate NEW_PEOPLE"); return RepeatStatus.FINISHED;
  }).build();
}
@Bean Step partitionStep(StepBuilderFactory sbf, Partitioner p, PartitionHandler ph,
  WorkerStepConfiguration wsc) {
  Step workerStep = wsc.workerStep(null);
  return sbf.get("partitionStep").partitioner(workerStep.getName(), p)
    .partitionHandler(ph).build();
}
@Bean MessageChannelPartitionHandler partitionHandler(
  @Value("${partition.grid-size:4}") int gridSize,
  MessagingTemplate messagingTemplate, JobExplorer jobExplorer) {
  MessageChannelPartitionHandler ph = new MessageChannelPartitionHandler();
  ph.setMessagingOperations(messagingTemplate);
  ph.setJobExplorer(jobExplorer);
  ph.setStepName("workerStep");
  ph.setGridSize(gridSize);
  return ph;
}
@Bean Partitioner partitioner(JdbcOperations jdbcTemplate,
  @Value("${partition.table:PEOPLE}") String table,
  @Value("${partition.column:ID}") String column) {
  return new IdRangePartitioner(jdbcTemplate, table, column);
}
```
- **`PartitionHandler`** 负责**把 leader 节点上原始的 `StepExecution` 拆成一组 `StepExecution`，分派给 worker 节点**；它需要知道 **worker 数量**以便相应切分工作。这个实现用 `MessageChannel` 与 worker 协调，所以需要一个 `MessagingOperations` 实现（这里是 `MessagingTemplate`）便捷收发消息。
- **`Partitioner`** 负责**切分工作负载**（本例按源表 `PEOPLE` 的 ID 做基本区间划分）。**这是本例里最乏味的部分，且通常高度依赖你的业务领域和应用。**

**Example 11-12 `WorkerConfiguration`（p488-489）**
```java
@Configuration
@Profile(Profiles.WORKER_PROFILE)
class WorkerConfiguration {
  @Bean StepLocator stepLocator() { return new BeanFactoryStepLocator(); }
  @Bean StepExecutionRequestHandler stepExecutionRequestHandler(
    JobExplorer explorer, StepLocator stepLocator) { ... }
  @Bean IntegrationFlow stepExecutionRequestHandlerFlow(WorkerChannels channels,
    StepExecutionRequestHandler handler) {
    return IntegrationFlows.from(channels.workerRequestsChannels())
      .handle(StepExecutionRequest.class, h)
      .channel(channels.workerRepliesChannels()).get();
  }
}
```
- **`StepLocator`** 负责按名字定位 `Step` 实现（这里 `BeanFactoryStepLocator` 通过在 `BeanFactory` 里翻 bean 来解析）。
- **`StepExecutionRequestHandler`** 是 worker 节点上**与 leader 的 `PartitionHandler` 对应的那一半**：接收请求 → 转成某个 `Step` 的执行 → **结果作为 reply 发出**。
- 它**不知道 `StepExecutionRequest` 会从哪个 `MessageChannel` 到达**，所以用 Spring Integration **在收到消息时触发它的 `#handle(StepExecutionRequest)`，并保证返回值作为消息发到 reply channel**。

**Example 11-13 `WorkerStepConfiguration`（p490-491）**
```java
@Bean @StepScope
JdbcPagingItemReader<Person> reader(DataSource dataSource,
  @Value("#{stepExecutionContext['minValue']}") Long min,
  @Value("#{stepExecutionContext['maxValue']}") Long max) {
  MySqlPagingQueryProvider queryProvider = new MySqlPagingQueryProvider();
  queryProvider.setSelectClause("id as id, email as email, age as age, first_name as firstName");
  queryProvider.setFromClause("from PEOPLE");
  queryProvider.setWhereClause("where id >= " + min + " and id <= " + max);
  queryProvider.setSortKeys(Collections.singletonMap("id", Order.ASCENDING));
  JdbcPagingItemReader<Person> reader = new JdbcPagingItemReader<>();
  reader.setDataSource(dataSource);
  reader.setFetchSize(this.chunk);
  reader.setQueryProvider(queryProvider);
  reader.setRowMapper(...);
  return reader;
}
```
- `> [!note]` **为什么这里用 `JdbcPagingItemReader` 而不是 `JdbcCursorItemReader`**：因为**没法在多个 worker 节点之间共享一个 JDBC 结果游标**。两者最终都能把大的 `ResultSet` 切成小块 —— **知道何时何地该用哪个很有用**。
- `ItemReader` 会从 `PartitionHandler` 发来的 `ExecutionContext` 里拿到 **min/max 边界**；这些值**每次 Step 执行都不同**，所以 `ItemReader` 必须标 **`@StepScope`**。
- **reader 必须能访问与 leader 节点相同的状态（本例是 JDBC `DataSource`）**。

**连接（p491-492）**：`leaderRequests`、`workerRequests`、`workerReplies` 三个 channel 用 **Spring Cloud Stream + RabbitMQ** 定义；`leaderRepliesAggregatedChannel` **只用于内存内连接两个组件**。

> [!tip] 运行步骤（p492）
> 1. 准备好 `PEOPLE` 表和**结构相同的 `NEW_PEOPLE`** 表
> 2. 用 **worker profile** 起几个 worker 实例
> 3. **不指定 profile** 起 leader 节点
> 4. 触发作业：本例不在启动时跑，源码里有个 REST 端点 —— `curl -d{} http://localhost:8080/migrate`

#### Task Management（p493）

- 问题：Spring Boot 启动时确实会跑所有 `CommandLineRunner`（包括 Spring Batch 自动配置提供的那个）。但**从外面看，没有合乎逻辑的方式知道该怎么跑这个作业** —— 不知道它描述的是**一个会终止并产生退出状态的工作负载**；**没有公共基础设施捕获任务的开始与结束时间**；**出异常时也没有基础设施支撑**。**Spring Batch 暴露了这些概念，但那些不是 Spring Batch Job 的东西（`CommandLineRunner` / `ApplicationRunner`）怎么办？**
- **Spring Cloud Task** 解决这个：**识别、执行、查询……任务（tasks）**。
- **Task = 会启动、并且有预期终止状态的东西**。适合**任何可能需要异常长的时间**（长于服务主请求/响应流程里的理想事务；可能是**几秒、几小时、甚至几天**）的**短暂进程或工作负载**。任务描述**响应事件跑一次**或**按调度跑**的工作负载。常见例子：
  - 有人请求系统生成并发送**重置密码邮件**
  - **新文件到达目录时**跑的 Spring Batch Job
  - 周期性**垃圾回收游离文件**、**审计不一致数据或消息队列日志**的应用
  - **动态文档（报表）生成**
  - **媒体转码**
- **任务的一个关键特性：提供统一的参数化接口。** Spring Cloud Task 的任务接受**参数**与 **Spring Boot 配置属性**；若指定参数，会把它们**延续为 `CommandLineRunner`/`ApplicationRunner` 的参数，或 Spring Batch 的 `JobParameter`**。
- `> [!tip]` 想让任务获益于与 **Spring Cloud Data Flow** 的智能集成，需要引入 **`spring-boot-configuration-processor`** 并定义一个 **`@ConfigurationProperties`** 组件 —— 这样 Data Flow 才能**查询某个任务的已知属性列表并渲染出表单**。

**Example 11-14 `HelloTask`（p494-495）**
```java
@EnableTask
@SpringBootApplication
public class HelloTask {
  @Bean
  CommandLineRunner runAndExplore(TaskExplorer taskExplorer) {
    return args -> {
      Stream.of(args).forEach(log::info);
      taskExplorer.findAll(new PageRequest(0, 1))
        .forEach(taskExecution -> log.info(taskExecution.toString()));
    };
  }
}
```
- 依赖：`org.springframework.cloud:spring-cloud-task-starter`。
- `CommandLineRunner` 照常运行；但**多了一个好处：可以注入 `TaskExplorer` 动态查询当前（乃至任何）任务的执行状态**。
- `TaskExplorer` 认识应用上下文里的 `CommandLineRunner`、`ApplicationRunner` 和 Spring Batch Job 实例。**要支持 Spring Batch Job 工作负载，再加 `org.springframework.cloud:spring-cloud-task-batch`。**

#### Process-Centric Integration with Workflow（p496）

- Spring Batch 只提供** rudimentary（初级）**的工作流能力 —— 它的目的是**处理大数据集**，而**不是把自治 agent 与人类 agent 编织进一个综合的工作流**。
- **Workflow** = **显式建模工作在由自治（以及人类！）agent 组成的系统中的推进过程**。工作流系统**定义状态机**以及**建模该状态朝目标推进的构造**。它们被设计成**既是技术制品，又是更高层业务流程的描述**。
- `> [!note]` **Workflow 与 BPM 高度重叠**（业务过程管理 / 业务过程建模，**两者缩写都叫 BPM，容易混淆**）。BPM 既指**描述并运行工作流过程的技术能力**，也指**自动化的管理学科**。分析师用 BPM 识别业务流程，**建模并在 Activiti 之类的工作流引擎里执行**。
- 工作流系统**支持易建模**：通常提供**设计时工具做可视化建模**，目标是得到一个**对业务和技术人员都最小化地规定该过程的制品**。**过程模型不是直接可执行的代码，而是一系列步骤** —— **由开发者为各个状态提供合适的行为**。
- **从设计角度的价值（p496-497）**：工作流系统帮你**保持服务与实体无状态**，免掉那些**本来无关的流程状态**。我们见过太多系统把实体在**一次性的、转瞬即逝的流程**中的推进**表示成实体和数据库上的布尔字段**（`is_enrolled`、`is_fulfilled` 等）—— **这些 flag 把实体的设计搞脏，收益却极小**。
- **角色映射到步骤序列**，大致对应 **UML 里的 swimlane（泳道）**；工作流引擎像泳道一样，**既能描述人类任务列表，也能描述自治活动**。

> [!question] 工作流适合所有人吗？**绝对不是。**（p497）
> 工作流**最适合**：**流程复杂**的组织，或**受法规与政策约束、需要能查询过程状态**的组织；**人与服务共同朝一个更大的业务需求推进的协作式流程**。例子：**贷款审批、法律合规、保险审查、文档修订、文档发布**。
> 工作流**简化设计**，把业务逻辑从**支持审计与报表所需的层层状态**中解放出来。本章讲它是因为 —— **和批处理一样，它提供了在复杂、多 agent、多节点流程中应对失败的有效方式。**
> `> [!note]` **可以在工作流引擎之上建模一个 saga execution coordinator，但工作流引擎本身并不是 saga execution coordinator。** 用对了能得到很多隐含好处。后面会看到**工作流也能通过消息基础设施在云环境里横向扩展**。

**示例：注册流程（p497）**
1. 用户通过表单提交注册请求 → 必须校验，**有错就修正**
2. 表单正确并被接受 → 必须**发送确认邮件**
3. 用户**点击确认邮件**触发一个已知端点，确认该邮箱可触达
4. **用户可能一分钟内点，也可能两周后……甚至一年后！这个长周期事务依然有效**
5. 还可以更复杂：在流程定义里指定 **timeout 与 escalation（升级）**

> [!info] 建议复习原书图表：第 497 页 - 图 11-2
> 用 **BPMN 2.0** 建模的注册流程（IntelliJ IDEA 的 yFiles BPMN 2.0 预览视图）。核心结论：**一个同时包含自治活动（发邮件）与人类活动（点确认链接）的长周期流程，正是工作流引擎的典型适用场景。**

**Alfresco Activiti（p498）**
- Activiti 是业务流程引擎，支持 **BPMN 2.0** 这个 XML 标准（**多家厂商工具与 IDE 都强力支持**）。业务过程设计者用工具（WebMethods、Activiti、IBM 等）定义 BPMN 流程，然后**可以在 Activiti（理论上也可以在别的工具）里运行**。Activiti 自带建模环境，**独立部署或作为云服务都容易**，**Apache 2 许可**，并且提供**方便的 Spring Boot 自动配置**。
- `> [!note]` **书写作期间，Activiti 的主要开发者把项目 fork 成了新的 Apache 2 许可、完全向后兼容的项目 —— Flowable。** 喜欢 Activiti 的话值得关注。
- 核心术语：**`Process`** = 原型化的流程定义；**`ProcessInstance`** = 该流程的**一次执行**；`ProcessInstance` 由它的 **process variables（流程变量）** 唯一确定 —— **可以把它想成命令行参数，就像 Spring Batch Job 的 `JobParameter`**。
- **Activiti 引擎和 Spring Batch 一样，把执行状态保存在关系数据库里。** 用 Spring Boot 自动配置时，只要应用上下文里有 `DataSource`，**它会自动安装相关表**（Example 11-15，MySQL）：`ACT_EVT_LOG`、`ACT_GE_BYTEARRAY`、`ACT_GE_PROPERTY`、`ACT_HI_*`（历史）、`ACT_ID_*`（身份）、`ACT_RE_*`（repository）、`ACT_RU_*`（runtime）等。

**Example 11-16 `signup.bpmn20.xml`（p499-501）**
- Spring Boot 自动配置**默认期望 BPMN 2.0 文档放在 `src/main/resources/processes` 目录**。
```xml
<process name="signup" id="signup">
   <startEvent id="start"/>
   <sequenceFlow sourceRef="start" targetRef="checkform"/>
   <serviceTask id="checkform" name="checkform"
        activiti:expression="#{checkForm.execute(execution)}"/>
   <sequenceFlow sourceRef="checkform" targetRef="form-completed-decision-gateway"/>
   <exclusiveGateway id="form-completed-decision-gateway"/>
   <sequenceFlow name="formOK" sourceRef="form-completed-decision-gateway"
                 targetRef="send-confirmation-email">
       <conditionExpression xsi:type="tFormalExpression">${formOK == true}</conditionExpression>
   </sequenceFlow>
   <sequenceFlow id="formNotOK" name="formNotOK" sourceRef="form-completed-decision-gateway"
                 targetRef="fix-errors">
       <conditionExpression xsi:type="tFormalExpression">${formOK == false}</conditionExpression>
   </sequenceFlow>
   <userTask name="fix-errors" id="fix-errors">
       <humanPerformer><resourceAssignmentExpression>
           <formalExpression>customer</formalExpression>
       </resourceAssignmentExpression></humanPerformer>
   </userTask>
   <sequenceFlow sourceRef="fix-errors" targetRef="checkform"/>
   <serviceTask id="send-confirmation-email" name="send-confirmation-email"
      activiti:expression="#{sendConfirmationEmail.execute(execution)}"/>
   <sequenceFlow sourceRef="send-confirmation-email" targetRef="confirm-email"/>
   <userTask name="confirm-email" id="confirm-email"> ... </userTask>
   <sequenceFlow sourceRef="confirm-email" targetRef="end"/>
   <endEvent id="end"/>
</process>
```
| 元素 | 说明 |
|---|---|
| `startEvent` / `endEvent` | 第一个状态是 `startEvent`；**所有流程都有定义好的开始与结束** |
| `sequenceFlow` | 告诉引擎**下一步去哪**；是逻辑的，在工作流模型里表现为**连线** |
| `serviceTask` | 流程里的一个状态。用 **Activiti 特有的 `activiti:expression`** 属性把处理**委派给 Spring bean（这里是 `checkForm`）的 `execute(ActivityExecution)` 方法**。**Spring Boot 自动配置激活了这种行为** |
| `exclusiveGateway` + `conditionExpression` | 决策网关，按 `${formOK}` 的真假走两条不同的 `sequenceFlow` |
| `userTask` + `humanPerformer` | **人类任务**；被投递到一个 **worklist** 并分配给一个人（这里 `customer`）。**流程到达该状态时会暂停，等待人类在某个稍后的时刻显式完成** |

- **process variable（流程变量）**：**给定流程的参与者都能看到的上下文**。`checkForm` 方法贡献了一个叫 **`formOK`** 的 Boolean 流程变量，用来驱动下游决策。**流程变量可以是任何东西，但我们倾向于让它尽可能简单，之后当作指向别处真实资源的 claim check 来用。本流程期望一个输入流程变量 `customerId`。**
- 表单无效 → 工作流到 `fix-errors` user task → 修好后**流回 `checkform`** 再验一次；表单有效 → 到 `send-confirmation-email` service task（**可以委派给另一个 Spring bean 去做，比如用 SendGrid**）→ 邮件里**带一个链接，点击后触发一个 HTTP 端点，完成那个未决任务并把流程推到完成**。

**Example 11-17 `SignupRestController`（p502-504）**
```java
@RestController
@RequestMapping("/customers")
class SignupRestController {
  public static final String CUSTOMER_ID_PV_KEY = "customerId";
  private final RuntimeService runtimeService;
  private final TaskService taskService;
  private final CustomerRepository customerRepository;

  @PostMapping
  public ResponseEntity<?> startProcess(@RequestBody Customer customer) {
    Customer save = this.customerRepository.save(...);
    String processInstanceId = this.runtimeService.startProcessInstanceByKey(
      "signup",
      Collections.singletonMap(CUSTOMER_ID_PV_KEY, Long.toString(save.getId())))
      .getId();
    return ResponseEntity.ok(save.getId());
  }
  @GetMapping("{customerId}signup/errors")
  public List<String> readErrors(@PathVariable String customerId) { /* taskService 查询 fix-errors 任务 */ }
  @PostMapping("{customerId}signup/errors/{taskId}")
  public void fixErrors(...) { /* 更新实体 + taskService.complete(t.getId(), {"formOK", true}) */ }
  @PostMapping("{customerId}signup/confirmation")
  public void confirm(@PathVariable String customerId) { /* taskService.complete 掉 confirm-email 任务 */ }
}
```
- **`RuntimeService`** 查询**运行中的流程**；**`TaskService`** 查询**运行中人类任务与任务列表**。两者都由 Activiti 的 Spring Boot 支持自动配置。
- 四个端点分别对应：① 接收新客户 → 持久化 → **把 `customerId` 作为流程变量启动 signup 流程**；② 查询该客户**未完成的 `fix-errors` 任务 ID 列表**（前端据此阻止继续推进）；③ 客户端修完错 → 持久化更新 + **`taskService.complete(taskId, {"formOK": true})`** → 流程流到 `send-confirmation-email`；④ 查询并 complete `confirm-email` 任务。
- `> [!note]` 语料里 `{customerId}signup/errors` 等路径的斜杠被抽取丢失，实际应为 `/customers/{customerId}/signup/errors`（后文 `@PostMapping("/{complaintId}")` 之类也同理）。
- **设计要点**：**我们从一个可能无效的实体（customer）开始，需要确保它状态正确后才能继续**；把这个流程建模成**支持对实体迭代、只要状态无效就回退到合适的步骤**。
- `> [!tip]` 自然的下一步是**用 hypermedia 驱动客户端与 REST API 的交互，从一个状态转移到下一个**（参见第 6 章 REST 的 Hypermedia / HATEOAS 讨论）。

**Example 11-18 `CheckForm`（p505-506）**
```java
@Service
class CheckForm {
  private final RuntimeService runtimeService;
  private final CustomerRepository customerRepository;
  private final EmailValidationService emailValidationService;
  public void execute(ActivityExecution e) throws Exception {
    Long customerId = Long.parseLong(e.getVariable("customerId", String.class));
    Map<String, Object> vars = Collections.singletonMap("formOK",
      validated(this.customerRepository.findOne(customerId)));
    this.runtimeService.setVariables(e.getId(), vars);
  }
  private boolean validated(Customer customer) {
    return !isEmpty(customer.getFirstName()) && !isEmpty(customer.getLastName())
      && this.emailValidationService.isEmailValid(customer.getEmail());
  }
}
```
- `ActivityExecution` 是**上下文对象**：可以取流程变量、流程引擎本身以及其他有意思的服务。
- 校验逻辑：firstName/lastName 非空 + 用 **Mashape 的 email validation REST API**（Spring Batch 那节引入的同一个）校验邮箱。**结果作为 `formOK` 流程变量写回运行中的 `ProcessInstance`，驱动「继续」还是「让用户重来」的决策。**

##### 用消息做分布式工作流（p506-510）

- 到目前为止工作流都在**单节点**里。但云最有前途的一面是**规模**。**建模工作流能帮我们识别 embarrassingly parallel 的处理机会**：流程里**每个状态都期望输入（流程变量 + 前置条件）并提供输出（副作用 + 流程变量）**，**工作流管理流程状态**。
- **关键机制**：在 BPMN 里，**`serviceTask` 元素是一个 wait state —— 引擎会停在那里（并释放任何持有的资源），直到被显式 signal**。带外的任何东西都可以 signal 这个流程：**来自 Apache Kafka broker 的消息、一封邮件、一次按钮点击、或一个长跑进程的结束**。
- 于是可以**把可能长时间运行的处理挪到另一个节点，完成后再 signal 流程继续**。工作流引擎**记录所有已运行和正在运行流程的状态**，所以**可以查询出任何「孤儿流程」并做相应处理**。工作流让我们能**自然地拆开复杂的业务流程、分解成隔离的步骤、分布到集群上，并提供在分发工作出问题时恢复的工具**。

**Example 11-19 `async.bpmn20.xml`（p507）**
```xml
<process id="asyncProcess">
   <startEvent id="start"/>
   <sequenceFlow id="f1" sourceRef="start" targetRef="spring-gateway"/>
   <serviceTask id="spring-gateway" activiti:delegateExpression="#{gateway}"/>
   <sequenceFlow id="f2" sourceRef="spring-gateway" targetRef="confirm-movement"/>
   <scriptTask id="confirm-movement" scriptFormat="groovy">
       <script>println 'Moving on..'</script>
   </scriptTask>
   <sequenceFlow id="f3" sourceRef="confirm-movement" targetRef="end"/>
   <endEvent id="end"/>
</process>
```
- leader 节点暴露 **HTTP 端点 `http://localhost:8080/start`** 发起处理；流程刻意做得平凡，以便专注看**分发机制**。
- `gateway` bean 是关键：它是 Activiti **`ReceiveTaskActivityBehavior`** 的实现，**往 Spring Cloud Stream 驱动的 `leaderRequests` `MessageChannel` 写一条消息，payload 就是 `executionId`**（**必须把它延续下去** —— 放在 header 或 payload 里，否则后面无法 signal）。

**Example 11-20 `LeaderConfiguration`（p508-509）**
```java
@Configuration
@Profile(Profiles.LEADER)
class LeaderConfiguration {
  @Bean
  ActivityBehavior gateway(LeaderChannels channels) {
    return new ReceiveTaskActivityBehavior() {
      @Override
      public void execute(ActivityExecution execution) throws Exception {
        Message<?> executionMessage = MessageBuilder.withPayload(execution.getId()).build();
        channels.leaderRequests().send(executionMessage);
      }
    };
  }
  @Bean
  IntegrationFlow repliesFlow(LeaderChannels channels, ProcessEngine engine) {
    return IntegrationFlows.from(channels.leaderReplies())
      .handle(String.class, (executionId, map) -> {
        engine.getRuntimeService().signal(executionId);
        return null;
      }).get();
  }
}
```
**Example 11-21 `WorkerConfiguration`（p509-510）**
```java
@Configuration
@Profile(Profiles.WORKER)
class WorkerConfiguration {
  @Bean
  IntegrationFlow requestsFlow(WorkerChannels channels) {
    return IntegrationFlows.from(channels.workerRequests())
      .handle((GenericHandler<String>) (executionId, headers) -> {
        headers.entrySet().forEach(e -> log.info(e.getKey() + '=' + e.getValue()));
        log.info("sending executionId (" + executionId + ") to workerReplies.");
        return executionId;
      }).channel(channels.workerReplies()).get();
  }
}
```
- **worker 节点只与 `MessageChannel` 打交道**：**除了那个 `String executionId` 之外，对 Activiti / 工作流引擎毫无感知**。worker 想干什么都行 —— **启动一个 Spring Batch Job 或 Spring Cloud Task**、视频转码、文档生成、图像分析等。

##### Distribution with Messaging（p511）

- **消息才是让本章这些话题值得在一本「云原生」书里讨论的原因**。批处理、Spring Cloud Task、工作流这些**老牌学科**，在能利用云带来的**规模机会**时，会变成非常有用的工具。

##### Summary（p512）

- 本章只是**触到了数据处理可能性的表面**。这些技术各自又能对接一大批技术（例如可以把 **Apache Spark / Apache Hadoop** 与 Spring Cloud Data Flow 结合使用）。
- **它们也能很好地组合**：**用 Spring Cloud Stream 作为消息底座，把一个 Spring Batch 作业的处理横向扩展到整个集群，是轻而易举的。**

---

### Chapter 12. Data Integration（p513）

> [!abstract] 本章要解决的问题
> 微服务为团队优化：每个团队独立交付自己的特性 —— **独立代码库、独立发布周期、甚至独立技术栈**。这种隔离的副作用是**服务是分布式的**：**服务边界是显式的，数据访问必须穿越服务边界** → 必然带来**进程分布与网络分区**。
> 第 9 章讲了如何建模限界上下文、如何与 MongoDB / Redis 之类数据源交互。**起各自管理自己数据源的单个服务很容易；问题是：这些节点如何通信？如何就状态达成一致？**
> 一个关键关切是：**在分布面前保证数据完整性（integrity）**。

- 分布式系统文献浩如烟海。奠基性论文：**“Managing Update Conflicts in Bayou, a Weakly Connected Replicated Storage System”**（拆解分布式数据库架构中的一致性问题）；以及 **Eric Brewer 的 CAP 定理** —— 任何分布式系统**最多只能同时拥有三个理想属性中的两个**：
  - **C（Consistency）** —— 等价于拥有**单一的、最新的数据副本**
  - **A（High availability）** —— 该数据（对更新）的**高可用性**
  - **P（Tolerance to network partitions）** —— **对网络分区的容忍**
- `> [!note]` **实践中，CAP 只禁止「在分区存在的情况下同时做到完美的可用性与一致性」**。而**很少真的需要完美的可用性与一致性**。所以本章看的是**能让我们「最终」到达一致状态的模式**，以及**如何把失败管理（补偿动作）集成进来**。
- **本章不打算穷尽每一种失败模式** —— 系统失败的方式有很多（**Kyle Kingsbury 的分布式系统课程**就是明证）。
- 数据集的性质也变了：从**传统的「工作日导向、离线、批处理、有限」**的工作负载，变成**国际化、24/7、永远在线、无限的、基于事件与流**的工作负载。**选用的技术必须支持这些截然不同的工作负载类型。**

#### Distributed Transactions（p515）

- 乍看之下，分布式事务似乎能保证服务间一致性。Java 里通过 **JTA API** 支持，JTA 是 **X/Open XA 架构**的实现。
- **两阶段提交（two-phase commit）**：有一个 **coordinator** 把各资源登记进事务 → 每个资源被要求 **prepare to commit** → 资源回应「准备好继续」→ 最后被要求**同时 commit**。**若所有资源都回复已提交，则事务成功；否则要求回滚。**

> [!warning] 分布式事务在云原生世界里是糟糕的选择
> - **coordinator 是单点故障** —— 而且是一个**非常话痨（very chatty）**的单点故障：在一个事务能被有效处理之前，**各节点之间需要大量通信**，**这些通信会不必要地压垮网络**。
> - 它**要求所有参与的资源都认识事务协调器** —— 在一个**满是「不讲 X/Open 协议」的 REST API** 的系统里，这不太可能。
> - 有时确实需要这条路，**但本书不推荐**。想把现有 JTA 应用 lift-and-shift 上来，参见第 5 章「JTA and XA Transaction Management」。

#### Isolating Failures and Graceful Degradation（p516）

- 最终目标：**从可能分布的服务里拿到正确的结果**。服务会失败，但可以**重试几次直到服务可用**来补偿 —— 换句话说：**be persistent（要执着）！**
- **Spring Retry**：从 **Spring Batch** 里抽出来的库，**现在可独立于 Spring Batch 使用**。典型用途：
  - **建立中间件连接**（数据源、消息队列）—— 在**启动顺序可能不确定**时特别有用（例如数据库比依赖它的服务**晚**开始服务请求）
  - **调用可能不可用的下游服务**

**Example 12-1 `RetryableGreetingClient`（p516-517）**
```java
@Component
public class RetryableGreetingClient implements GreetingClient {
  @Retryable(include = Exception.class, maxAttempts = 4,
     backoff = @Backoff(multiplier = 5))
  @Override
  public String greet(String name) {
    ParameterizedTypeReference<Map<String, String>> ptr =
      new ParameterizedTypeReference<Map<String, String>>() { };
    return this.restTemplate
      .exchange(this.serviceUri + "hi" + name, HttpMethod.GET, null, ptr, name)
      .getBody().get("greeting");
  }
  @Recover
  public String recoverForGreeting(Exception e) { return "OHAI"; }
}
```
- 调用成功就返回响应；失败抛异常 → **Spring Retry 路由到标注 `@Recover` 的处理器方法**，该方法**返回与可恢复方法相同的响应类型**。
- **默认调用 3 次**；**退避时间越来越长**，重试耗尽后最终失败。用 **`@EnableRetry`** 标注配置类来激活。
- 想对**特定类型的失败**做重试与恢复，就在 `include` 里指定具体的 `Exception` 类型；**可以按需指定任意多个恢复方法，按它们恢复的 `Exception` 类型区分**。

##### Circuit Breaker（p518）

- Spring Retry 有时不够：**服务可能需要更长时间恢复，而请求与重试的洪流反而会损害它重新上线的能力** → 用**断路器（circuit breaker）**：**根据先前的请求是否成功，有状态地对请求进行门禁（gate）**，或**回退到恢复方法**。
- **与 Spring Retry 的关键差别**：断路器**维护一个状态机**。观察到**足够多的连续失败**后，它**直接把请求路由到回退路径，跳过对已知会失败路径的尝试** —— **Spring Retry 不会主动转移请求**。
- 当前 Spring 支持两个断路器：**Spring Retry 自己提供的**断路器，以及 **Spring Cloud 对 Netflix Hystrix 的集成**。

> [!tip] Hystrix 还是 Spring Retry？（p518-519）
> | 维度 | Hystrix | Spring Retry |
> |---|---|---|
> | 可观测性 | **更好** —— 有 **Hystrix dashboard**，消费 **server-sent event 流**来可视化请求流经断路器的情况 | 无 |
> | API 整洁度 | Spring 集成由社区库 **Javanica** 提供，**需要一个 `String` 来命名方法**，可能有点令人不快 | **基于异常与带类型的异常处理器**，更干净 |
> | 隔离方式 | **支持用独立线程池做 bulkhead（舱壁隔离）**，还支持 **semaphore 隔离** | 目前**只有** semaphore 隔离的效果 |
> | 资源消耗 | **高得多**（每个客户端一个线程池） | 低 |
> **结论**：**如果你能接受 semaphore 隔离、计算资源有限、想要更干净的 API → 用 Spring Retry。如果你必须要线程级隔离，或想可视化断路器 → 用 Hystrix。**

**Example 12-2 `CircuitBreakerGreetingClient`（p518-519）**
```java
@HystrixCommand(fallbackMethod = "fallback")
public String greet(String name) {
  ParameterizedTypeReference<Map<String, String>> ptr = new ParameterizedTypeReference<>() { };
  return this.restTemplate
    .exchange(this.serviceUri + "hi" + name, HttpMethod.GET, null, ptr, name)
    .getBody().get("greeting");
}
public String fallback(String name) { return "OHAI"; }
```
- **闭合（closed）**：尝试走 happy path，出异常时调用 fallback。**断开（open）**：**直接把请求路由到恢复方法**。之后**电路会再次闭合、尝试重新引入流量**；若又失败，就再断开。
- 断路器还会**发出 server-sent event 流**，可用 **Hystrix Dashboard 与 Spring Cloud Turbine** 监控（详见第 13 章）。
- **平台层面的兜底**：用 Cloud Foundry 的话，**下游服务没理由宕机很久** —— CF 有 **heartbeat 机制自动重启挂掉的服务**，甚至可以**随需求峰值自动扩容**。
- **优雅降级（graceful degradation）**：Netflix 等高性能组织会内建它。例如**搜索服务挂了，给客户端甩一个 stacktrace 显然会损害体验**。

> [!note] 两种哲学的分野（p520， paraphrase Gregor Hohpe，《Enterprise Integration Patterns》合著者）
> 上面这些例子里，**恢复方法是预先考虑的（up-front concern）** —— **必须提前想清楚失败情形与所需的补偿事务。这是一种美德**：**假设错误会发生并提前直面这种可能性，会催生更健壮的系统。**
> 但接下来要看的**以消息为基础的架构**，是**保证服务最终会收敛到一致状态，即便此刻某个服务是down 的**。
> **「基于消息的架构承认失败会发生，并据此做架构设计；而断路器则是对跨分区的、不可避免的失败做出反应与补偿」** —— 用 **Gregor Hohpe** 的话说：**messaging is a more honest architecture（消息是更诚实的架构）**，它**承认解耦的服务有时会挂**。
> 以下各节**都隐含使用消息**。

#### The Saga Pattern（p521）

- 在**足够分布式的系统**里，工作横跨多个节点 —— **有些请求会失败并产生不一致的结果，这是生活的事实**。
- saga 模式**最初是为处理同一节点上的长周期事务**而设计的。**传统的长周期事务在分布式系统里是瓶颈**：**资源必须在事务期间一直被持有** → **这些资源对系统不可用** → **事实上给系统级吞吐量设了闸**。
- **Hector Garcia-Molina 于 1987 年提出 saga 模式**。**Saga = 一个可以被写成「子事务序列」的长周期事务**，是一组子事务（在分布式系统里可称之为 requests）。要求：
  - **事务必须是可交错（interleavable）的**：**不能相互依赖，且必须可以重排**
  - **每个事务还必须定义一个补偿事务（compensatory transaction）**，撤销该事务的效果，**把系统恢复到语义上一致的状态**
  - **补偿事务由开发者定义** → **需要在系统设计上多花点心思，以保证系统始终处于语义一致的状态**
- **权衡**：**saga 用一致性换可用性** —— **每个子事务的副作用在整个 saga 完成之前，就已经对系统其余部分可见了**。
- **SEC（saga execution coordinator）**：**saga log 的保管者**。saga log **记录进行中的事务并持久地记录进度**。**SEC 自身在进程里不保存任何状态** → **一旦失败，起一个新的 SEC 顶替它是轻而易举的**。
  - SEC 跟踪 saga 中哪些事务在飞行中、推进到什么程度
  - **若某个 saga 事务失败，SEC 必须启动补偿事务**
  - **若补偿事务也失败，SEC 会重试它**（又是重试！）
- `> [!warning]` 对架构的两个推论：
  - **saga 事务应设计为 at-most-once（至多一次）语义**
  - **补偿性 saga 事务应设计为 at-least-once（至少一次）语义** —— **必须幂等，且多次执行不留下可观察的副作用**
- 推荐资料：**Caitie McCaffrey 在 GOTO 2015 关于 Saga 模式的演讲**。**在 Activiti 之类工作流系统提供的原语之上搭一个能用的 SEC 并不难。**

#### CQRS (Command Query Responsibility Segregation)（p523）

- 每个微服务都是一个**限界上下文** —— 内部一致；**实体在限界上下文内只意味着一件事，且仅在该上下文内成立**。**每个限界上下文有自己的数据库** → 但**服务可能需要对别的系统里的数据做只读访问**。
- 电商例子：履约服务、购物车服务、配送服务、客服服务、商品目录服务、商品搜索服务……**它们服务同一个终极目标（把商品送到客户手上），但并不共享同一个领域模型** —— **配送服务的领域模型里全是包裹与配送车辆的细节，这些东西会拖累购物车服务的领域**。
  - **商品目录**管理所有商品相关信息的**更新**；**商品搜索**维护一个搜索索引（存商品评论、描述等，放在 Elasticsearch 集群里），**但不管价格、不管商品在哪些仓库**。
- **Aggregate（聚合）**：**一个根对象及其子对象，被原子地操作** —— 订单及其行项目、客服工单及其后续跟进、乘客及其行李、病人及其病史等。
- **两个核心问题**：
  1. 如何**让一个微服务内的写（事务性地更新某个聚合）对其它服务可见**，而**又不共享数据库、不破坏我们当初迁到微服务所追求的封装**？难道要让数据的写入方去更新所有依赖该数据的服务吗？（**那岂不是只会拖慢写路径**？）
  2. 如何**支持不同服务对共享数据做各自最优的读**？**商品搜索服务最好由全文搜索引擎服务，而不是 RDBMS —— 数据不存在唯一正确的表示形式！**
- **CQRS（Greg Young 最早提出）给出的解法：把写与读分开。**
  - **Command 消息**驱动对服务中聚合的更新
  - 想问系统问题就发 **query**；**query 由 views（或 query models）支撑**；**query 返回结果，但不产生任何可观察的副作用**
  - **每当一个 command 更新了领域模型并被持久化，就有一个 event（消息）触发所有观察中的 query model 更新各自的表象**
- **与 Event Sourcing 的关系**：**如果一个 query model 归根结底是它处理过的所有事件之和，那么通过从头重放事件就能重建一个 view model。若把每个事件都持久化在 event store 里，就能重建整个系统状态 —— 这就是 event sourcing。**
  - **CQRS 不一定要用 event sourcing，但二者互相成就**
  - event store 的第一版不难搞：**有人用 Apache Kafka，有人用 SQL 数据库**；也有**专用 event store**：**Greg Young 的 Event Store**、**Chris Richardson 的 Eventuate**

**示例：投诉工单 REST API 的 CQRS 流程（p524-525）**
- **写**进入 **command service**（客户端打 REST API），它把 commands 发布到 **command bus**
- 一个 command 可以表示：**提交一条新投诉、给投诉加一条评论、给投诉指派一个客服代表**
- **command handler** 被调用来处理 command，**首要任务是校验入站 command**；**一切 OK 就发布一个或多个领域事件**
- **event handler** 以多种有用的方式响应新的领域事件。**领域事件的主要结果是聚合状态的某种变更**；**一个领域事件还能催生更多事件，发给别的微服务** —— 这正是**许多微服务开发者被 CQRS 吸引的原因**：**作为发布与订阅「源自某个限界上下文之外」的领域事件的手段**
- 这还**提供了一种维护领域数据引用完整性的机制**：**发给其他微服务的消息可以用来处理那些讨厌的、跨分布式系统记录的外键关系**
- **query service** 响应对「已处理状态」的查询，**原样返回 query model 数据存储里的东西**

> [!question] CQRS 系统是分布式单体吗？（p525 NOTE）
> 常规 CQRS 系统有**多个组件**，于是有人问「这是不是 distributed monolith？」
> **Distributed monolith 的定义**：**交付一个特性，却需要同时协调部署多个独立组件**。
> 而**微服务的核心是让小团队能作为更大的微服务生态的一部分持续交付特性**。**由于 CQRS 分离出的组件仍然可以各自独立部署，每个部署单元依然满足「独立把特性交付到生产」的最低要求** —— **一个微服务的「一个特性」应当最多只需要一个可部署单元。**

- 实现选择：**可以只用 Spring Cloud Stream + Spring Data 搭出大半，但 event sourcing 与 command routing 的空白得自己填** → 本书用 **Axon Framework**（**Allard Buijze 及其 Trifork 团队**开发；**已存在七年且一直与 Spring 配合良好**，提供 Spring Boot 自动配置并作为推荐方式，正快速拥抱 Spring Cloud 生态）。
- **名字由来**：Axon 得名于**轴突终末（axon terminal）** —— 神经系统中，**轴突（神经元的组成部分之一）传导电信号，神经元以极其复杂的方式互连，而轴突终末负责把信号从一个神经元传到另一个**。

##### The Complaints API（p527）

- 需求：主投诉服务支持**创建投诉、关闭投诉、给投诉加评论**；**必须保证不能再给一个已关闭的投诉加评论**。这三个操作**全部通过 commands 通信**。
- **Command 是一个消息 —— 一个对象 —— 带有我们的 command handler 干活所需的参数。Command 消息几乎没有行为，只有数据。**
- 本节大量使用 **Lombok**（`@Data` 加 getter/setter + toString + equals；`@AllArgsConstructor` / `@NoArgsConstructor` 生成构造器）。

**Example 12-3 `ComplaintsRestController`（p527-529）**
```java
@RestController
@RequestMapping(value = "/complaints",
  consumes = APPLICATION_JSON_VALUE, produces = APPLICATION_JSON_VALUE)
class ComplaintsRestController {
  private final CommandGateway cg;
  @Autowired ComplaintsRestController(CommandGateway cg) { this.cg = cg; }

  @PostMapping
  CompletableFuture<ResponseEntity<?>> createComplaint(@RequestBody Map<String, String> body) {
    String id = UUID.randomUUID().toString();
    FileComplaintCommand complaint = new FileComplaintCommand(id,
      body.get("company"), body.get("description"));
    return this.cg.send(complaint).thenApply(complaintId -> { /* 201 Created + Location */ });
  }
  @PostMapping("{complaintId}comments")
  @ResponseStatus(HttpStatus.NOT_FOUND)
  CompletableFuture<ResponseEntity<?>> addComment(@PathVariable String complaintId,
    @RequestBody Map<String, Object> body) { /* AddCommentCommand */ }
  @DeleteMapping("/{complaintId}")
  CompletableFuture<ResponseEntity<?>> closeComplaint(@PathVariable String complaintId) {
    CloseComplaintCommand csc = new CloseComplaintCommand(complaintId);
    return this.cg.send(csc).thenApply(none -> ResponseEntity.notFound().build());
  }
}
```
- 写（`POST`）走 `/complaints` 端点，用 **`CommandGateway`** 把 command 发到 **`CommandBus`**。
- **`CommandGateway#send` 返回 `CompletableFuture<T>`** —— **Spring MVC 知道怎么处理 `CompletableFuture<T>`**：**只有 future 结果物化后才向客户端返回响应，同时释放 HTTP 请求处理线程，把工作挪到后台线程**。
- **command gateway 按类型异步把 command 分派给合适的 command handler**，底层委派给 **command router** 决定在哪调用 handler —— **默认在同一个节点**，但也有**负载均衡策略**（一个实现支持 **JGroups**，另一个支持 **Spring Cloud `DiscoveryClient`** 抽象做服务定位）。
- 为了给某条投诉加评论，**`AddCommentCommand` 必须带上父投诉的标识符** —— 聚合里用它把 command 绑到正确的聚合实例上。

**Example 12-4 / 12-5 / 12-6 三个 command（p529-531）**
```java
@Data @AllArgsConstructor @NoArgsConstructor
public class FileComplaintCommand {
  @TargetAggregateIdentifier private String id;
  private String company, description;
}
@Data @NoArgsConstructor @AllArgsConstructor
public class AddCommentCommand {
  @TargetAggregateIdentifier private String complaintId;
  private String commentId, comment, user;
  private Date when;
}
@Data @AllArgsConstructor @NoArgsConstructor
public class CloseComplaintCommand {
  @TargetAggregateIdentifier private String complaintId;
}
```
- 除了 `@TargetAggregateIdentifier`，**它们就是普通的 POJO**。

##### Axon 聚合（p531-534）

- **为什么需要聚合**：command handler 之间可能需要协调 —— **如果不能加载并检视父投诉，怎么知道加评论时该投诉还开着？** **普通的 Spring 组件不行：名义上的 Spring 组件应该是无状态单例**，**每次调用都被路由到同一个无状态单例 bean，它不应记得与该投诉相关的先前事务**。
- **Axon aggregate = 一个有状态组件，其身份是「处理领域事件后所施加的变更」的结果。**
- Axon 用 **Axon repository** 实现来加载聚合：**有些 repository 直接存聚合本身（如用 JPA），有些则用过去的事件重建当前状态（这就是 event sourcing）** —— **这个选择由系统需求决定**。
- 本例的聚合是 **event-sourcing 聚合：它会重放事件来重建任意聚合的最新状态**。

**Example 12-7 `ComplaintAggregate`（p532-533）**
```java
@Aggregate
public class ComplaintAggregate {
  @AggregateIdentifier private String complaintId;
  private boolean closed;
  public ComplaintAggregate() { }

  @CommandHandler
  public ComplaintAggregate(FileComplaintCommand c) {
    Assert.hasLength(c.getCompany());
    Assert.hasLength(c.getDescription());
    apply(new ComplaintFiledEvent(c.getId(), c.getCompany(), c.getDescription()));
  }
  @CommandHandler
  public void resolveComplaint(CloseComplaintCommand ccc) {
    if (!this.closed) { apply(new ComplaintClosedEvent(this.complaintId)); }
  }
  @CommandHandler
  public void addComment(AddCommentCommand c) {
    Assert.hasLength(c.getComment()); Assert.hasLength(c.getCommentId());
    Assert.hasLength(c.getComplaintId()); Assert.hasLength(c.getUser());
    Assert.notNull(c.getWhen());
    Assert.isTrue(!this.closed);
    apply(new CommentAddedEvent(c.getComplaintId(), c.getCommentId(),
      c.getComment(), c.getUser(), c.getWhen()));
  }
  @EventSourcingHandler
  protected void on(ComplaintFiledEvent cfe) { this.complaintId = cfe.getId(); this.closed = false; }
  @EventSourcingHandler
  protected void on(ComplaintClosedEvent cce) { this.closed = true; }
}
```
- **`@Aggregate`** stereotype 注解标识这是一个**生命周期由 Spring 管理的 bean**。
- **路由机制**：command 在 `CommandGateway` 上被分派时，它的 **`@TargetAggregateIdentifier`** 属性通过 **`@AggregateIdentifier` 标注字段里的值**把它链接到这个聚合。
- 流程：分派 `FileComplaintCommand` → **创建聚合的新实例** → 校验通过则分派 `ComplaintFiledEvent` → **该事件被写入 event store，然后分派给本聚合及其他组件里的所有 event handler 与 event sourcing handler**。
- **Axon 支持两种事件监听器**：
  - **`@EventListener`** —— 事件在**聚合之外**被处理时用
  - **`@EventSourcingHandler`** —— **是聚合自己**处理事件、且**该事件构成聚合的持久身份**时用
- `> [!tip]` **为什么用 event sourcing**（p534）：在这个客服领域里，**保留投诉变更历史是有价值的** —— 我们希望能**重放导致某个聚合最终状态的那些事件**。
  若你更希望 Axon repository **直接从数据库加载聚合**：**给聚合加 `@Entity`，去掉 `@AggregateIdentifier` 换成 JPA 的 `@Id`，并去掉 `@EventSourcingHandler` 标注的方法**。
- **恢复机制**：Axon 会**从 event store 加载事件并调用相应的 event sourcing handler**，**按序重放**后得到反映最新状态的聚合。
- **命名惯例**：**事件是命令的镜像 —— 把祈使动词变成过去分词**（`FileComplaintCommand` → `ComplaintFiledEvent`）。这是典型做法，但**一个命令完全可能产生多个事件，而这些事件又能发起更多命令**。
- **持久化**：在 command handler 里调用 **`AggregateLifecycle#apply`** 时，事件会**被自动持久化到 event store**；重建聚合时 Axon 会**以同样的顺序调用同样的 event sourcing handler**，从而到达该聚合最新且已知有效的状态。

**Example 12-8 ~ 12-10 三个事件（p535-536）**
```java
@Data @AllArgsConstructor
public class ComplaintFiledEvent { private final String id, company, complaint; }
@Data @AllArgsConstructor
public class CommentAddedEvent { ... }   // 正文列出的是 CommentAddedEvent 的说明
@Data @AllArgsConstructor
public class ComplaintClosedEvent { private String complaintId; }
```
> [!warning] 原文示例编号错位（p535-536）
> Example 12-9 的标题写的是 “The `CommentAddedEvent` is dispatched when a comment is added to a parent complaint”，但**给出的代码却是 `ComplaintClosedEvent`**；Example 12-10 的标题是 `ComplaintClosedEvent`，代码又同样是一个 `ComplaintClosedEvent`。也就是说 **`CommentAddedEvent` 的实际代码在正文里缺失，且 `ComplaintClosedEvent` 被重复打印了两次**。按上下文（`@EventSourcingHandler on(CommentAddedEvent ...)` 以及下文 `ComplaintEventProcessor.on(CommentAddedEvent cae)` 用到 `getComplaintId()/getCommentId()/getComment()/getUser()/getWhen()`）可推断其字段，**此处如实标注原书排版问题**。

##### Query Model（p536-537）

- **事件把 command model 的更新与 query model(s) 的更新绑在一起。** 在 query（或 view model）里，**组件监听事件并相应地更新查询模型**。
- 本例 query model 由 **Spring Data JPA** repository 驱动（**也可以用 MongoDB、HBase、Neo4J、文件系统上的一个文件，或任何别的东西**），由两个 JPA 实体构成：**`ComplaintQueryObject`** 与 **`CommentQueryObject`**（前者持有后者的集合）。

**Example 12-11 `ComplaintEventProcessor`（p536-537）**
```java
@Component
public class ComplaintEventProcessor {
  private final ComplaintQueryObjectRepository complaints;
  private final CommentQueryObjectRepository comments;

  @EventHandler
  public void on(ComplaintFiledEvent cfe) {
    ComplaintQueryObject complaint = new ComplaintQueryObject(cfe.getId(),
      cfe.getComplaint(), cfe.getCompany(), Collections.emptySet(), false);
    this.complaints.save(complaint);
  }
  @EventHandler
  public void on(CommentAddedEvent cae) { /* findOne(complaintId) → new CommentQueryObject → save */ }
  @EventHandler
  public void on(ComplaintClosedEvent cce) { /* findOne → setClosed(true) → save */ }
}
```
- `> [!note]` **我们已经刻意把更新写成「本质上是异步的、且独立于命令处理」**：**事件处理器异步、独立于分派事件的命令来更新投诉领域模型**。而且**这些事件还可以通过消息发布到系统里的其他节点**。

##### 用 AMQP 分发事件（p537-539）

- **Axon 自带基于 AMQP 的事件分发**（RabbitMQ 等 broker 支持的协议）。
- 做法：加 **`spring-boot-starter-amqp`**，配置一个 RabbitMQ `ConnectionFactory`（用默认值或在 `Environment` 里指定属性），**Axon 就会相应地广播事件**。

**Example 12-12 `application.properties`（p537）**
```properties
axon.amqp.exchange=complaints
logging.level.org.axonframework=DEBUG
```
**Example 12-13 `AmqpConfiguration`（p538-539）**
```java
@Configuration
class AmqpConfiguration {
  private static final String COMPLAINTS = "complaints";
  @Bean Exchange exchange() { return ExchangeBuilder.fanoutExchange(COMPLAINTS).build(); }
  @Bean Queue   queue()    { return QueueBuilder.durable(COMPLAINTS).build(); }
  @Bean Binding binding()  { return BindingBuilder.bind(queue()).to(exchange()).with("*").noargs(); }
  @Autowired
  public void configure(AmqpAdmin admin) {
    admin.declareExchange(exchange());
    admin.declareQueue(queue());
    admin.declareBinding(binding());
  }
}
```
- 消息到达 **exchange** → 转发到 **queue** → 两者用 **binding** 连起来 → **让 RabbitMQ 据此声明它们**。
- **AMQP 把「队列、exchange 等 broker 端组件的创建与管理」作为协议的一部分**，所以**所有 RabbitMQ 客户端都可以像这里一样配置它们**（那个 exchange 可能并不存在）。
> [!note] p538 末尾有一小段字符乱序的抽取残留（`d k th t R bbitMQ d l th di l`），结合 p539 可还原为 “…and make sure that RabbitMQ declares them accordingly.”

##### The Complaint Statistics API（p540）

- 有了这套基础设施，**把其他节点接到这些事件上、让它们更新各自的 query model 就变得轻而易举**。`demo-complaints-stats` 模块是一个 REST API，**响应 `ComplaintFiledEvent` 来维护「公司 → 收到的投诉数」的计数**。
- 必须告诉 Axon **从 RabbitMQ 抽取事件并分派给相应的 event handler**。Axon 有个概念叫 **event processor**（因为事件可能来自不同来源）。

**Example 12-14 / 12-15（p540-541）**
```properties
axon.eventhandling.processors.statistics.source=statistics
server.port=8081
```
```java
@SpringBootApplication
public class ComplaintsStatsApplication {
  @Bean
  SpringAMQPMessageSource statistics(Serializer serializer) {
    return new SpringAMQPMessageSource(serializer) {
      @Override
      @RabbitListener(queues = "complaints")
      public void onMessage(Message message, Channel channel) throws Exception {
        super.onMessage(message, channel);
      }
    };
  }
}
```
**Example 12-16 `StatisticsRestController`（p540-541）**
```java
@ProcessingGroup("statistics")
@RestController
class StatisticsRestController {
  private final ConcurrentMap<String, AtomicLong> statistics = new ConcurrentHashMap<>();
  @EventHandler
  public void on(ComplaintFiledEvent event) {
    statistics.computeIfAbsent(event.getCompany(), k -> new AtomicLong()).incrementAndGet();
  }
  @GetMapping
  public ConcurrentMap<String, AtomicLong> showStatistics() { return statistics; }
}
```
- `@ProcessingGroup("statistics")` → **只接收来自 statistics processor group 的事件消息**。
- 并发友好的 `ConcurrentMap<String, AtomicLong>` + `computeIfAbsent`；默认访问 **`http://localhost:8081/`** 查看。
- **结论**：我们立起了两个服务，**其中一个依赖但不耦合于另一个**。**组件不需要知道、也不需要在意别的服务如何管理自己的状态。**
- **Axon 展望（p542）**：**Axon 3 是一次彻底的重构，全面拥抱 Spring Boot**；已集成 Spring 生态的众多角落。**希望未来版本能轻松与 Spring `MessageChannel` 集成，而不是像现在这样具体耦合到 RabbitMQ。**
- Axon 的好处：**可以从「command 与 query model 在同一个节点」起步，之后用消息铺开到多节点；可以一开始不用 event sourcing，等用例出现时再集成**。Axon 还支持**参与 saga 的聚合**（本章不再展开）。

#### Spring Cloud Data Flow（p543）

- 回顾第 10 章：**正确的抽象（Spring Integration 与 Spring Cloud Stream）让我们能用 `MessageChannel` 的视角与其他系统打交道**；Spring Cloud Stream **把「经由消息代理建立连接」变成约定与外部配置的事**。对我们的服务而言，**数据从一个 channel 进、从另一个 channel 出** —— channel 就是 **pipes-and-filters 架构里的管道**，组件的「接口」是统一的 **`Message<T>`**，非常像命令行里的 stdin/stdout（data-in and data-out）。
- **Spring Cloud Data Flow 让我们能创建更高阶的系统、编排这些消息微服务。**
- 它支持轻松创建 **SEDA（staged event-driven architectures，分阶段事件驱动架构）** —— 在云里的理想模式：**服务要足够健壮以吸收额外负载，并能横向扩展**。

> [!tip] 什么是 SEDA？（p543）
> SEDA 指一种软件架构：**把事件驱动的应用分解成一组由队列连接起来的阶段（stages）**。它**避免了基于线程的并发模型带来的高开销**，并**把事件与线程调度从应用逻辑中解耦出来**。**服务可以通过在每个事件队列上限制入站负载（throttling）来保持可用** —— **当需求超出服务能力时，防止资源被过度承诺（overcommitted）**。

- 核心概念：**streams** 与 **tasks**。
  - **Stream** = **把不同的 Spring Cloud Stream 模块（应用程序）逻辑地串起来**。Data Flow **最终会部署并启动不同的应用，并覆盖它们默认的 Spring Cloud Stream binding destination**，让数据按我们描述的方式从一个节点流到另一个节点。**复杂事件处理、传感器分析、日志分析、在线交易**等事件中心场景都容易建模。
  - **Task** = **任何我们希望检视其执行状态、并预期它最终（即便不是立即）会终止的进程**。
- **严格来说，Spring Cloud Data Flow 不部署你的应用 —— 它把这件事委派给一个 Spring Cloud Deployer 实现。** 大多数数据分析平台（**Apache Flink / Spark / Hadoop**）**定义自己的集群运行时**，而 Data Flow 团队**煞费苦心确保能复用现有且相当能干的运行时**。Spring Cloud Deployer 项目定义了在本地或在 **Cloud Foundry、Apache YARN、Mesos、Kubernetes** 等运行时/平台上管理 task 或 stream 的抽象（社区还贡献维护了 **Hashicorp Nomad** 与 **RedHat Openshift** 的实现）。
  - **两个关键接口**：**`AppDeployer`**（管理**部署**生命周期：deploy / undeploy / 查询状态，针对可能无限长寿命的应用）、**`TaskLauncher`**（管理**执行**生命周期：start / cancel / cleanup 已部署应用的实例）。
- 本书示例用 **Local Server** 实现（**只需要把编译好的 .jar 装进本地 Maven 仓库即可工作**）；本章代码的集成测试则部署到 **Spring Cloud Data Flow Cloud Foundry Server** 实现以获得真正的横向扩展能力。

##### Streams（p546）

- Stream 细分为三类组件：**sources**（产生消息）、**processors**（入站消息被处理后发出）、**sinks**（入站消息被消费）。
- 对应关系：**source ≈ Spring Integration 的 inbound adapter**；**sink ≈ outbound adapter**；**processor ≈ transformer**。
- **所有 stream 都由这三类组件组合而成**；Data Flow **自动把这些应用实例与 Spring Cloud Stream binding 组合连接起来**，把一个运行中的应用连到另一个进程或另一个节点上的应用。
- **默认情况下 Data Flow server 是一块空白画布**，需要**注册应用（registered applications）**来组合成自定义 stream / task 定义。**在动手写并注册自定义应用之前，先尽量用 Spring Cloud Stream App Starters 项目提供的众多预构建应用。**
- 配置维度不止一个：应用描述该指向 **Maven artifact 还是 Docker repository artifact**？该指向**编译为 RabbitMQ binder 还是 Apache Kafka binder**的应用？
- **应用定义属性文件**（Example 12-17，p547）：每行指定**组件类型（source/sink/processor）、一个逻辑名、以及一个能被 `org.springframework.core.io.Resource` 实现解析的 URL**：
```properties
source.account-web=maven://org.cnj:account-web:0.0.1-SNAPSHOT
sink.account-worker=maven://org.cnj:account-worker:0.0.1-SNAPSHOT
source.order-web=maven://org.cnj:order-web:0.0.1-SNAPSHOT
sink.order-worker=maven://org.cnj:order-worker:0.0.1-SNAPSHOT
source.payment-web=maven://org.cnj:payment-web:0.0.1-SNAPSHOT
sink.payment-worker=maven://org.cnj:payment-worker:0.0.1-SNAPSHOT
source.warehouse-web=maven://org.cnj:warehouse-web:0.0.1-SNAPSHOT
sink.warehouse-worker=maven://org.cnj:warehouse-worker:0.0.1-SNAPSHOT
```
- Data Flow 提供新的实现支持 **Maven repository lookup** 与 **Docker registry lookup** 等。

**Example 12-18 自定义 processor（p547-548）**
```java
@MessageEndpoint
@EnableBinding(Processor.class)
@SpringBootApplication
public class ProcessorStreamExample {
  @ServiceActivator(inputChannel = Processor.INPUT, outputChannel = Processor.OUTPUT)
  public Message<String> process(Message<String> in) {
    return MessageBuilder.withPayload("{" + in.getPayload() + "}")
      .copyHeadersIfAbsent(in.getHeaders()).build();
  }
}
```
- 这是一个 **Spring Integration 消息组件**，**依赖 Spring Cloud Stream 默认的 `Processor` binding**（提供**众所周知的 input 与 output `MessageChannel` 定义**）；本例把 payload **用花括号包起来**。
- 装进本地 Maven 仓库：`groupId=cnj`、`artifactId=stream-example`、`version=1.0.0-SNAPSHOT`；在应用定义文件里注册为 **`brackets`**。

**Example 12-19 / 12-20 Stream DSL 与 tap（p548-549）**
```
time | brackets | log
```
```
BRACKETED_STREAM=time | brackets | log
:BRACKETED_STREAM.time > log
```
- 这条定义会**拉起三个独立的操作系统进程**（可能在不同节点，取决于所用的 Spring Cloud Deployer 实现），**进程之间通过 Spring Cloud Stream binder（RabbitMQ、Kafka 等）动态绑定**。
- **tap**：在已建立的连接之外，**把某个组件（source 或 processor）的产物再路由到另一个组件**。做法：**先把定义赋给一个变量名，再用该变量名解引用想 tap 的那个组件的输出**。
- **Stream 天生适合潜在的无限量处理**：组件通过队列连接 → **可以用你的 Deployer 实现所提供的任何机制轻松扩缩容**。在 Cloud Foundry 上**简单到只要 `cf scale -i ..`**（`..` 是 Data Flow stream 定义中该组件应用实例的逻辑名）。**队列吸收额外负载，确保即便容量不足，整体系统仍然稳定。**

##### Tasks（p550-551）

- Data Flow 还能管理 **Spring Batch 任务**的生命周期与部署。依赖：`spring-cloud-task-core`、`spring-cloud-task-batch`、`spring-boot-starter-batch`（分别激活 Spring Batch、Spring Cloud Task，以及两者的桥接）。

**Example 12-21（p550-551）**
```java
@EnableTask
@EnableBatchProcessing
@SpringBootApplication
public class BatchTaskExample {
  @Bean
  Step tasklet(StepBuilderFactory sbf, BatchTaskProperties btp) {
    return sbf.get("tasklet").tasklet((contribution, chunkContext) -> {
      log.info("input = " + btp.getInput());
      return RepeatStatus.FINISHED;
    }).build();
  }
  @Bean
  Job hello(JobBuilderFactory jbf) {
    return jbf.get("batch-task").start(this.tasklet(null, null)).build();
  }
}
```
- 装进本地 Maven 仓库：`cnj:task-example:1.0.0-SNAPSHOT`。

##### The REST API（p552）

- Data Flow 的核心是**一个提供 REST API 管理 stream 与 task 的 server**。它**把状态持久化在关系数据库里（默认嵌入式 H2，也可自备数据源）**。
- 三种驱动方式：**`DataFlowTemplate`**、**随 server 打包的 web 应用**、**交互式 shell**。
- 建议：**直接用项目页面分发描述的、针对各 Deployer 类型的开箱即用预构建 .jar**（下载当前版本，`java -jar` 跑起来）。**Cloud Foundry 版流程相同，只是要多指定一些属性/环境变量让 deployer 里的 CF client 能认证并与你的 CF target 交互。**
- **启动后 server 跑在 9393 端口。**

##### Meet the Data Flow Clients（p553）

通常要做的四件事：**注册已有的 task/stream 应用**（Maven 或 Docker 仓库里的）→ **定义 stream 与 task** → **启动它们** → **查询运行状态**。

- **Dashboard**（`http://localhost:9393/dashboard`）：**引导式体验，把 Data Flow 所有有用功能暴露成 UI 功能**；内置可视化建模工具 **Spring Flo**，**支持交互式构建 stream 定义**。适合**想知道能做什么、想要快速视觉反馈**的人。
  - **Apps tab**（图 12-1）：**可以指向任何可被 `org.springframework.core.io.Resource` 解析的 URI**。注册 processor：给个名字、类型选 Processor、URI 填 `maven://cnj:stream-example:1.0.0-SNAPSHOT`（图 12-2）。
  - **批量注册**（图 12-3）：引用一个应用定义文件，或直接把内容粘贴进输入框。
  - **开箱即用的 Stream application starters**（图 12-4）：可选 binding 与打包方式批量注册。
  - **Streams tab**（图 12-5）→ **Spring Flo 可视化设计器**（图 12-6，从左侧调色板拖 source/sink/processor，用端口（方块左右的小方图标）连线；**设计器在可视模型与表单文本之间双向往返**）→ **给个逻辑名**（图 12-7）→ **部署**（图 12-8）。用 local deployer 时，**去 Data Flow server 的日志里找各已部署应用的日志位置**。
  - **Task 流程基本相同，只是不需要 deploy task**：**定义一次（基于已注册的 task 应用），然后启动一个或多个实例**（图 12-9 `simple-job` task）→ 指定**每次运行都成立的东西**（某个 Actuator 设置、某个 Spring profile，图 12-10）→ 随时启动实例（图 12-11）→ **指定执行相关的参数**（会作为 `CommandLineRunner`/`ApplicationRunner` 的参数，或 Spring Batch Job 的 job parameters，图 12-12）→ **Launch**（图 12-13）。
- **Shell**（Spring Shell 驱动的交互式 shell）：**可脚本化地描述更高层操作**，**运维人员最终会偏好它**。
  ```bash
  java -jar spring-cloud-dataflow-server-local-....RELEASE.jar
  ```
  ```
  dataflow:>app list
  No registered apps.
  You can register new apps with the 'app register' and 'app import' commands.
  ```
  ```bash
  dataflow:>app import --uri http://bit.ly/stream-applications-rabbit-maven
  dataflow:>stream create --name ticktock --definition "time | log"
  Created new stream 'ticktock'
  dataflow:>stream deploy --name ticktock
  Deployed stream 'ticktock'
  ```
  - `time` 按定时器产生新消息，`log` 把入站消息打到 stdout。两者都是**完整的 Spring Cloud Stream 应用**，暴露**众所周知的 channel**（source `time` 的 `output`、sink `log` 的 `input`），**Data Flow 把它们缝合起来**。
  - **local 情况下 deploy 基本上就是 `java -jar ..`**；**Cloud Foundry 上则为每个应用起新的 app 实例**。
  - 日志确认（Example 12-26）：`deploying app ticktock.log instance 0` / `Logs will be in .../T/spring-.log`。
  - 注册并部署自定义 processor（Example 12-27）：
    ```bash
    dataflow:>app register --name brackets --type processor \
      --uri maven://cnj:stream-example:jar:1.0.0-SNAPSHOT
    Successfully registered application 'processor:brackets'
    dataflow:>stream create --name bracketedticktock --definition "time | brackets | log"
    dataflow:>stream list
    dataflow:>stream deploy --name bracketedticktock
    ```
  - 启动 task（Example 12-28 / 12-29）：`task create --name whattimeisit --definition timestamp` → `task launch --name whattimeisit` → `task list` 状态从 `unknown` 变 `complete`；自定义 Spring Batch task：`app register --name args --type task --uri maven://cnj:task-example:jar:1.0.0-SNAPSHOT` → `task create --definition "args --p1=1 --p2=2" --name args` → `task launch`。
- **`DataFlowTemplate`**：需要**完全掌控 / 想在更大的应用里集成 Data Flow 行为**时用（开发者）。依赖 `org.springframework.cloud:spring-cloud-dataflow-rest-client`。

**Example 12-30 `DataFlowInitializer`（p571-572）**
```java
@Component
class DataFlowInitializer {
  private final URI baseUri;
  @Autowired
  public DataFlowInitializer(@Value("${server.port}") int port) {
    this.baseUri = URI.create("http://localhost:" + port);
  }
  @EventListener(ApplicationReadyEvent.class)
  public void deployOnStart(ApplicationReadyEvent e) throws Exception {
    DataFlowTemplate df = new DataFlowTemplate(baseUri, new RestTemplate());
    Stream.of("http://bit.ly/stream-applications-rabbit-maven",
        new URL(baseUri.toURL(), "app.properties").toString()).parallel()
      .forEach(u -> df.appRegistryOperations().importFromResource(u, true));
    TaskOperations taskOperations = df.taskOperations();
    Stream.of("batch-task", "simple-task").forEach(tn -> {
      String name = "my-" + tn;
      taskOperations.create(name, tn);
      Map<String, String> properties = Collections.singletonMap(
        "simple-batch-task.input", System.getenv("HOME") + "Desktop/in.csv");
      List<String> arguments = Arrays.asList("input=in", "output=out");
      taskOperations.launch(name, properties, arguments);
    });
    Map<String, String> streams = new HashMap<>();
    streams.put("bracket-time", "time | brackets | log");
    streams.entrySet().parallelStream().forEach(
      stream -> df.streamOperations().createStream(
        stream.getKey(), stream.getValue(), true));
  }
}
```
- `> [!warning]` **尽可能晚地（在 `ApplicationReadyEvent` 发布时）创建 `DataFlowTemplate`** —— 因为 **`DataFlowTemplate` 的构造函数就会向 Data Flow server 发 REST 调用**；**必须确保 REST API 可用之后再调它**。
- 可以**预注册应用定义**（标准的 + 自定义的 task/stream 定义）、**注册并启动 task 实例**、**定义并部署 stream**。

> [!info] 建议复习原书图表：第 554-566 页 - 图 12-1 ~ 图 12-13
> Data Flow dashboard 的完整操作序列：Apps 注册（单个/批量/开箱即用 starters）→ Streams tab → Spring Flo 可视化设计 → 命名 → 部署 → Task 定义 → 指定 profile → 启动 → 指定参数 → 查看状态。核心结论：**Data Flow 把「批量 + 消息」变成可视/可脚本/可编程的三层客户端都能驱动的编排。**

##### Summary（p573）

- 本章只触到了数据处理可能性的表面。这些技术又能对接一大批技术：**Apache Spark / Hadoop 可与 Spring Cloud Data Flow 结合**；**Activiti 或 Spring Statemachine 可与 Spring Cloud Task 结合**。
- **它们也能很好地组合**：例如**用 Spring Cloud Stream 作为消息底座，把 Spring Batch 作业的处理横向扩展到整个集群是轻而易举的**。
- 本章看过的、用于**支持「处理结果正确」的韧性**的技术与模式：**先是重试与恢复方法，然后是以消息为中心的模式 —— Saga 模式、CQRS、以及 SEDA。**

---

## Part IV. Production（p574）

> [!abstract] Part IV 主线
> 从「能跑」走向「能上生产」：可观测系统（Ch13）、服务代理（Ch14）、持续交付（Ch15）。

### Chapter 13. The Observable System（p575）

> [!abstract] 构建生产级系统的两个关键技术面向
> 1. **构建足够可扩展、能承载业务需求的系统** —— 本书大部分篇幅都在讲这一面。**要清楚你说的 scalability 到底指什么**；**除非你确定系统现在在哪，否则没法把它带到你想要的地方**。
> 2. **构建「当事情不如预期时能做正确的事」的系统** —— 应用必须**支持易于补救（ease of remediation）**。
> **这两个要求都要求我们对系统有可见性（visibility）—— 能够度量系统。**

- **可扩展性建模**：**Universal Scalability Law**（Baron Schwartz《Practical Scalability Analysis with the Universal Scalability Law》）；**Coda Hale 的建模库 `usl4j`** —— **给定 Little's law 任意两个维度的观测（测量）值，就能给出从任一维度预测另一维度的模型**。**像 Cloud Foundry 这样的云平台支持轻松横向扩展，让这件事更容易。这些测量值会喂给可扩展性模型。**
- **可见性也支撑业务**：要真正以敏捷方式迭代，**软件在每次迭代后都必须是可交付、可发布的（即便不一定真的发布）**。**客户**可以是付费客户、非营利组织、开源项目、或你自己 —— **描述的是任何从软件中汲取价值的人**。**软件越早发布给客户，价值就释放得越早。已发布且可工作的软件通过「捕获业务价值」来降低持续开发的风险。**

> [!question] 我们怎么知道它在正常工作？（p576）
> **软件是沉默的。它在正常工作时和在死掉时一样安静。没有泄露真相的声音或气味来示意它出了故障。**
> 所以**构建软件时必须内建一个「正常工作」的定义**，用来**为正常操作行为设定期望 —— 一个基线（baseline）**。基线是行为改进衡量的基础。
> 本章看的是**所有应用若想被运维化就都需要的非功能性/跨功能性能力**；**大部分内容与可观测性（observability）有关 —— 「系统的内部状态能在多大程度上被对其外部输出的了解所推断」的一种度量。**
> **难处在于：这些能力不是业务差异化因素** —— 你的组织开张不是为了做这些！**但它们对应用持续、安全的运行与演进至关重要。** Michael Nygard《Release It!》（Pragmatic）对此有极详尽的论述。**结论是：code-complete 不等于 production-ready。不 production-ready 的软件不能发布。Done 必须就是 done。**

#### You Build It, You Run It（p577）

- 历史上开发者的本能是**忽略这类非功能性需求**：不贡献特性集、客户也不会因为它们而心动 → 为什么要在项目启动时关心？**软件在深夜挂掉不是他们的问题，help desk 会处理！**
- 而**没有任何 help desk 或运维团队愿意背上一个「凌晨 4 点出故障、而他们对内部毫无可见性」的黑盒软件**，所以他们深切关心可观测性，**在不改代码的前提下尽力去做**。结果是：**开发者把软件越过一堵想象中的墙扔给运维，运维在无法改动代码的情况下尽可能做仪表化。**
- 两者一旦互相意识到对方，通常是**争执**：开发者因应用被运维化的方式而感到自主权丧失；**开发者想发布代码，运维想确保生产系统稳定**。**这种动态不理想，它导致业务结果与系统稳定性之间的脱节。**
- 今天讲 **DevOps**：**运维与开发者共同承担系统稳定性与业务成果的责任，是一枚硬币的两面，朝共同目标努力**。许多高绩效组织采用一句简单箴言来缩短开发者与运维之间的往返时间：**“you build it, you run it.”** —— **团队现在要负责自己在生产中的代码的维护。**
- **如果你知道凌晨 4 点可能被叫起来支撑它，你会对「构建无故障点、支持可观测性与补救的健壮系统」兴趣大增！**

#### Murder Mystery Microservices（p578）

- 在云里构建分布式系统时，对可观测性的需求更关键。**有了微服务，每一次 outage 更像一桩谋杀悬案（murder mystery）。**
- **Increment Magazine** 研究「寻呼机响起时会发生什么？」，描述了业界大量高绩效组织响应事故时遵循的**相当标准化的高层框架**：
  1. **Triage（分诊）** —— 系统某处出问题了。这一阶段的任务是**识别可能在哪出故障、评估影响与严重性、并分类**。
  2. **Coordinate（协调）** —— 开始朝**缓解**推进。可能由另一个团队（开发者）或分诊的同一团队来做。**人们通过既定渠道沟通（chat、Slack、Skype、Google Hangouts 等）；正在进行的工作必须被记录与共享；许多组织会开作战室（war rooms）、建电话会议。**
  3. **Mitigate（缓解）** —— 目标是**降低事故影响、恢复系统稳定**，而**不是解决根因、不是修复问题根源**。例如：系统因一次部署而失败 → **缓解步骤是回滚这次变更，而不是试图修复底层问题。**
  4. **Resolve（解决）** —— 缓解可能只是当场止住事故，**没有修根因**。这一阶段开发者做**根因分析与解决**。**已有用户可能仍受影响，需要解决。此处时间紧迫，但团队必须小心遵守正常的质量守卫实践，比如对任何 hotfix 做测试。** 许多组织同时度量 **MTTM（mean time to mitigation）** 与 **MTTR（mean time to resolution）**。
  5. **Follow-up（跟进）** —— 组织试图**内化事故教训**：**做 blameless postmortems（无责备复盘）、创建并分派跟进任务、召开事故评审会议**。**只有当所有跟进任务都做完，这次事故才算结束。**
- **在每一步，组织层面对「人与人之间的沟通」与「对系统本身的可见性」的支持都极其重要。**

#### Twelve-Factor Operations（p580）

- **被运维化的应用 = 为生产而构建的应用**。它会与一个**多样化的工具生态**协同工作：**集中式日志处理、健康与进程管理器、作业调度器、分布式追踪系统**等等 —— 这些都在应用的业务差异化功能之外。
- **十二要素宣言描述的是构建生产就绪应用的一套良好、干净的云卫生原则；那么必须有东西来满足契约的另一面 —— 也就是 Andrew Clay Shafer 所说的「十二要素运维（twelve-factor operations）」。** 必须有东西来：**把应用与当作无状态进程运行、提供众所周知的应用生命周期、让配置易于外置、支持日志管理、提供 backing services、让应用易于横向扩展、提供声明式端口绑定**等等。**Cloud Foundry 自然地在支撑这些运维要求方面做得很好。**
- **捕获的是系统的行为，而不仅仅是系统中的各个应用。**

> [!note] 地图不是疆域（p580）
> **正如看曼哈顿地图的保真度远低于真正走一遍曼哈顿，系统有着无法被一张架构图捕获的涌现行为（emergent behavior）。它只能通过有效的、系统级的监控来捕获。**

#### The New Deal（p581）

- 成功把应用部署到生产的要求**没有剧烈变化**；**变化的是：开发者能与运维关切脱节到什么程度而组织仍能繁荣，以及运维能对可能危及系统稳定的应用需求冷漠到什么程度。**
- 过去开发者与运维之间的交接是个**不透明的交付物**（比如一个 Servlet 容器兼容的 `.war`）。运维需要确保一整套支撑基础设施到位，应用才能在生产中享有稳定性：

| 运维关注点 | 具体问题 |
|---|---|
| **进程调度与管理** | 什么组件启动应用并优雅关闭它？**如何确保它不在同一主机上跑两次？** |
| **应用健康与补救** | 运维怎么知道应用跑得好不好？**应用进程死了怎么办？主机本身死了怎么办？** |
| **日志管理** | 运维怎么看从各应用实例涌出的日志？**收集与分析怎么处理？** |
| **应用可见性与透明度** | 运维如何**捕获应用状态、或把应用状态量化为指标（metrics）**，并分析与可视化它们？ |
| **路由管理** | 应用暴露到互联网了吗？负载均衡了吗？**应用在另一台主机上重启时路由会正确更新吗？** |
| **分布式追踪** | **谁在访问系统？处理一笔事务涉及哪些服务、这些请求的延迟是多少？平均调用图长什么样？** |
| **应用性能管理** | 运维如何诊断并处理复杂的应用性能问题？ |

- **W. Edwards Deming: “A Bad System Will Beat a Good Person Every Time.”** —— 他说这话的语境是人，不是分布式系统或运行它的系统，**但我们认为它同样适用**。**如果我们用来管理软件的系统让「做正确的事」变得困难，那人们就不会去做。**
- `> [!tip]` **支持可观测性与这些最佳实践必须尽可能无摩擦**，这样才能**不假思索地在所有服务与项目里一致地引入它**。大小组织都知道那张可怕的 Wiki 页面（**“The 500 Easy Steps to Production”**），满是样板与手工活。
- **Cloud Foundry + Spring Boot 强强联合**：**CF 支撑十二要素运维的要求；Spring Boot（及其自动配置，见第 2 章）把十二要素应用的原则的应用与定制固化下来**。它们**把做正确之事的认知开销降到几乎为零 —— 只需要把它做对一次，然后从那里复用**。**undifferentiated heavy lifting 是速度（velocity）的敌人。**
- 这套基础设施**难做对、开发昂贵，而且非常重要的是 —— 它不是业务差异化功能**。我们相信**有主张的平台（opinionated platforms），如 Heroku 或 Cloud Foundry 的开源发行版，提供了支撑基础设施与易用性的最佳组合**。这些平台对应用做了某些假设（**事务性的、在线 web 应用、遵循十二要素宣言原则编写**）；**这些假设让平台容易满足某些要求，减少了代码库里的可变性表面积，支撑自动化并提升速度。**

#### Observability（p583）

- 单体应用里事情在某些方面更容易：**出错时至少不存在「错在哪」的疑问 —— 错误来自大楼内部！** 分布式系统里事情明显复杂得多，**组件之间的交互使「故障隔离」变得关键**。
- **你不会开一辆没有仪表、量表、车窗提供视野的轿车；又怎么能指望在没有可见性的情况下为数百架飞机做空中交通管制？**
- **改进可见性支撑业务对系统的持续投入与优先级调整。** 运维用良好的可见性**至少把眼睛连到潜在的系统问题上（告警）**，并**辅助事故响应**。某些情况下还能**让事故响应变成自动的，或至少是一键式的**。
- **理想情况下，运维可见性与业务可见性可以被关联起来，用于驱动 single-pane-of-glass（单一面板）体验 —— 一个 dashboard。**
- **历史数据**存在某处一段时间，**可驱动长期业务洞察**；**更新鲜的数据支撑运维遥测、错误分析与调试**。
- `> [!tip]` **你的系统是一台有很多活动部件的复杂机器。很难知道该收集哪些信息、忽略哪些信息 —— 所以宁可谨慎，尽可能多收集。**

#### Push Versus Pull Observability and Resolution（p584）

- 有些监控工具是 **pull-based**（集中式基础设施按间隔从服务拉数据），有些期望**各节点把状态事件 push 给它**。本章很多工具**两种都能工作，有时两者皆可**。
- **对很多组织来说，这是个「分辨率（resolution）」的讨论**：**在动态环境里，东西可能随需而来、随需而去 —— 说到 ad hoc task，一个服务的寿命可能只有几秒或几分钟。**

> [!warning] pull 的盲区
> **如果系统采用 pull-based 监控，两次拉取之间的间隔可能比整个运行中应用的寿命还长！监控基础设施实际上对整段运行中的组件是瞎的，并且可能错过数据里的主要峰谷。** 这是**对这类组件拥抱 push-based 监控的一个强有力理由**。

- **Spring 的灵活性在这里很有帮助：它经常提供我们可以用来触发监控事件的事件。** 读本章时可以自问：**某个方案是 pull 还是 push？如果需要，你怎么把它从 pull 改成 push？**

#### Capturing an Application’s Present Status with Spring Boot Actuator（p585）

- **应用的当前状态**是你会**投影到 dashboard 上、也许投到办公室大屏上给大家看**的那类信息。**你可能会也可能不会把所有这些信息留作后用。**
- **Present-state status 就像汽车里的速度表：它应该尽可能简洁、快速地告诉你是否有麻烦。**
- 内容可能包括：**内存、线程池、数据库连接、处理过的总请求数**；统计可能包括：**每秒请求数（对系统里所有有请求的部分，包括 HTTP 端点与消息队列）、响应时间的 95% 分位、遇到的错误、断路器的状态**。
- **Spring Boot Actuator 提供开箱即用的支持，通过端点（endpoints）把应用信息暴露出来。端点收集信息，有时与其他子系统交互。这些端点可以用多种方式查看（REST 或 JMX），本书聚焦 REST 端点。端点是可插拔的，各个基于 Spring Boot 的子系统常在合适的地方贡献额外的端点。**
- 依赖：**`spring-boot-starter-actuator`**；再加 **`spring-boot-starter-web`** 才能把自定义端点暴露成 REST 端点。

> [!tip] Actuator 这个词（p585，引自 Spring Boot 文档）
> “an actuator is a manufacturing term, referring to a mechanical device for moving or controlling something. **Actuators can generate a large amount of motion from a small change.**”（执行器是一个制造术语，指用于移动或控制某物的机械装置。执行器可以用很小的变化产生大量的运动。）

**Table 13-1. A few of the Actuator endpoints（p586）**

| Endpoint | 用途 |
|---|---|
| `/info` | 暴露关于当前服务的信息 |
| `/metrics` | 暴露关于服务的可量化数值 |
| `/beans` | 暴露 Spring Boot 为你创建的所有对象的图 |

**Table 13-1 其余端点（p586-587）**

| Endpoint | 用途 |
|---|---|
| `/configprops` | 暴露可用于配置当前 Spring Boot 应用的**所有属性**的信息 |
| `/mappings` | 暴露 Spring Boot 在本应用中知道的**所有 HTTP 端点**，以及其它元数据（Spring MVC 映射里指定的 content-types、HTTP 动词等） |
| `/health` | 系统各组件状态的描述：**UP、DOWN** 等；**同时返回 HTTP 状态码** |
| `/loggers` | **显示并修改**应用里的 loggers |
| `/auditevents` | 显示已被 `AuditEventRepository` 记录的所有 `AuditEvent` —— 这些事件**把已认证的 `Principal` 实体与系统中的事件关联起来**；**你也可以捕获并发出自定义事件** |
| `/cloudfoundryapplication` | 供基于 Cloud Foundry 的管理 UI 使用，以 Spring Boot Actuator 信息做增强（例如应用状态页除「running / stopped」外还包含完整的 `/health` 输出）。**该信息是受保护的，需要来自 CF UAA 认证授权服务的有效 token。应用不在 CF 上跑时可用 `management.cloudfoundry.enabled=false` 关掉** |
| `/env` | 返回**所有已知的环境属性**，如操作系统环境变量里的那些、`System.getProperties()` 的结果 |

#### Metrics（p587）

> [!quote] “Everybody generalizes from too few data points. At least I do.” —— Parand Darugar

- **Metrics 就是数字。** Spring Boot Actuator 里有三类：**public metrics**（稍后看）、**gauges**、**counters**。
  - **Gauge**：**一次性记录单个值，不需要累计（tabulation）**
  - **Counter**：**记录一个增量 delta（递增或递减）；是一个随时间到达的值，需要累计**
- 有些指标**只有运维关心**：**主机特定信息**，如 RAM 使用、磁盘空间、每秒请求数。**组织里每个人都会关心语义指标**：最近一小时下了多少订单、下了多少单、有多少新账号注册、卖了哪些产品卖了多少等等。
- 默认暴露在 **`/metrics`**（Example 13-1，p587-588）：`classes`、`heap.committed`、`nonheap.used`、`systemload.average`、`gauge.response.customers.id`、`gc.ps_marksweep.count`、`counter.status.200.customers`、`mem.free`、`instance.uptime`、`counter.customers.read.found`、`threads.peak`、`processors`、`datasource.primary.active`、`httpsessions.active`……
  - **已经记录了请求数、路径与 HTTP 状态码**（`counter.status.200.*` 里的 `200` 就是状态码）
  - 还捕获**系统的其他显著信息**（可用处理器数等）、**JVM 线程、已加载类、已配置 `DataSource` 的信息**
  - **Spring Boot 会根据在场的子系统有条件地注册指标**

**Example 13-2 用 `CounterService` 贡献自定义指标（p588-590）**
```java
@RestController @RequestMapping("/customers")
public class CustomerRestController {
  private final CounterService counterService;
  private final CustomerRepository customerRepository;
  @RequestMapping(method = RequestMethod.GET, value = "/{id}")
  ResponseEntity<?> get(@PathVariable Long id) {
    return this.customerRepository.findById(id).map(customer -> {
      this.counterService.increment(metricPrefix("customers.read.found"));
      return ResponseEntity.ok(customer);
    }).orElseGet(() -> {
      this.counterService.increment(metricPrefix("customers.read.not-found"));
      return ResponseEntity.class.cast(ResponseEntity.notFound().build());
    });
  }
  protected String metricPrefix(String k) { return k; }
}
```
- **`CounterService` 是自动配置好的**；**用 Java 8 会得到比更早 Java 版本性能更好的实现**。用 **`GaugeService`** 捕获绝对值（“有 140 个用户连在聊天室里”）。
- `CounterService` / `GaugeService` **在更新时、在事务内捕获指标**。
- **另一种做法：`PublicMetrics`（p590）** —— 有时**把插桩塞进业务组件的请求路径并不容易，事后补抓会更容易**。`org.springframework.boot.actuate.endpoint.PublicMetrics` 接口支持**集中化指标采集**；Spring Boot 内部就用它来暴露 JVM 环境、Apache Tomcat、已配置 `DataSource` 等信息。

**Example 13-3 `CustomerPublicMetrics`（p590-591）**
```java
@Component
class CustomerPublicMetrics implements PublicMetrics {
  private final CustomerRepository customerRepository;
  @Override
  public Collection<Metric<?>> metrics() {
    Set<Metric<?>> metrics = new HashSet<>();
    long count = this.customerRepository.count();
    metrics.add(new Metric<Number>("customers.count", count));
    return metrics;
  }
}
```

##### Dropwizard Metrics 集成（p591）

- 到目前为止的指标都是**固定时间点（fixed-point-in-time）的量**：**代表你查看那一刻的值**。**它们有用，但没有上下文。** 对某些值而言，**没有历史（时间的视角）的固定时点值毫无意义 —— 很难知道它代表的是改善还是退步。有了时间轴就能推导出统计量：平均值、中位数、均值、百分位等。**
- **Spring Boot Actuator 与 Dropwizard Metrics 库无缝集成**（**Coda Hale** 在 Yammer 时开发）。加 **`io.dropwizard.metrics:metrics-core`**。

**Meter —— 速率（p591-592）**
- **Meter 测量事件随时间的速率**（如「每秒订单数」）。**若 Dropwizard 在 classpath 上，且你用 `CounterService`/`GaugeService` 记录的指标以 `meter.` 为前缀，Actuator 就会委派给 Dropwizard 的 `Meter` 实现来计算与持久化。**
- 引自 Dropwizard 文档：**平均速率（mean rate）** 一般只适合闲聊，**因为它代表的是应用整个生命周期的总速率（处理的总请求数除以进程运行的秒数），不提供「最近」的感觉。幸运的是，meter 还记录三种不同的指数加权移动平均速率：1 分钟、5 分钟、15 分钟移动平均。**
- **Meter 不需要保留它记录的所有值** —— 它用**指数加权移动平均**，随时间保留一组**值的样本**，**即使在很长时间上也内存高效**。
- Example 13-4：继承 `CustomerRestController`，覆盖 `metricPrefix` 返回 `"meter." + k`；Example 13-5 输出 `meter.customers.read.fifteenMinuteRate` / `.meanRate` / `.fiveMinuteRate` / `.oneMinuteRate`。

**Histogram —— 分布（p592-594）**
- **Counter 与 gauge 捕获单个值。Meter 捕获一段时间内值的数量。Meter 不告诉我们数据集中值的频次。Histogram 是数据流中值的统计分布：显示某个值出现了多少次**，让你回答「**百分之多少的订单购物车里有多于一件商品？**」。
- **Dropwizard Histogram 测量 min、max、mean、median，以及百分位：75th、90th、95th、98th、99th、99.9th。**
- `> [!warning]` **为什么不能全量记录**：假设应用每秒 1000 个逻辑事务、每请求 10 个动作 → **一天就是 864,000,000 个值（24×60×60×1000×10）**；Java 里一个 long 8 字节 → **每天超过 6 GB 数据**。
- **解法：reservoir sampling（蓄水池采样）** —— **保留具有统计代表性的测量样本**；随着时间推进，Histogram **创建较旧值的样本并用这些样本推导后续的新样本**。**结果不完美（是有损的），但高效。**
- **只要 Dropwizard 在 classpath 上，Actuator 会自动把通过 `GaugeService` 提交的、key 前缀为 `histogram.` 的值转换成 Dropwizard Histogram。**

**Example 13-6（p593-594）**
```java
@RestController @RequestMapping("histogramuploads")
public class HistogramFileUploadRestController {
  @RequestMapping(method = RequestMethod.POST)
  void upload(@RequestParam MultipartFile file) {
    long size = file.getSize();
    this.gaugeService.submit("histogram.file-uploads.size", size);
  }
}
```
- Table 13-2 样本：`1.png` 8.0K ×2、`2.png` 32K ×5、`3.png` 40K ×3。Example 13-7 输出 `.count`=10、`.snapshot.min`=6347、`.max`=38803、`.median`=29929、`.mean`=27154.2、`.stdDev`=11639.4、`.75th/95th/98th/99th/999thPercentile` 均为 38803。

**Timer —— 时长（p594-596）**
- **Timer 测量某段代码被调用的速率及其耗时的分布**，回答：「某类请求通常要跑多久？非典型的耗时是哪些？」**Actuator 会自动把通过 `GaugeService` 提交的、以 `timer.` 开头的指标转换成 `Timer`。**
- Example 13-8 用 Spring 的 **`StopWatch`** 计时（在 `finally` 里 `sw.stop()` 并 `gaugeService.submit("timer.hello", sw.getLastTaskTimeMillis())`）。Example 13-9 输出 `timer.hello.count`、`meanRate`、`oneMinuteRate`/`fiveMinuteRate`/`fifteenMinuteRate`，以及 `.snapshot.*`（min/max/mean/median/stdDev/各百分位）。

##### Joined-up views of metrics（p596）

- 到目前为止的例子都跑在**单节点/单主机**上。**横向扩展后，把跨所有服务与实例的指标集中起来会变得关键。**
- **TSDB（time series database，时序数据库）**：针对**随时间收集、分析、有时可视化的指标**做过优化的数据库。流行的有 **Ganglia、Graphite、OpenTSDB、InfluxDB、Prometheus**。通常与某个支持绘图的工具配合 —— **最流行的是 Grafana**；其它可视化技术也很多（**Vimeo 的 Graph Explorer、TicketMaster 的 Metrilyx、Square 的 Cubism.js**）。
- **Spring Boot 通过 `MetricsWriter` 接口的实现写出指标**：开箱即可发布到 **Redis 实例、JMX（开发时可能更有用）、Spring 的 `MessageChannel`、或任何说 StatsD 协议的服务**。
  - **StatsD** 最初是 **Etsy** 的人用 Node.js 写的、**作为 Graphite/Carbon 的代理**；协议本身已极其流行，**StatsD 自身也支持多种后端**（Graphite、InfluxDB、OpenTSDB、Ganglia）。
  - 使用方式：**定义一个合适类型的 bean 并标注 `@ExportMetricWriter`**。若 StatsD 不合用或想要更多控制，**Dropwizard 也支持通过其 `*Reporter` 实现发布指标到下游系统**。

##### Metric data dimensions（p597）

- **时序数据库里的数据仍然是数据**，即便其维度看起来很有限：**一个指标至少有一个 key 和一个 value。麻烦就在这里 —— 几乎没有 schema。** 不同 TSDB 提供改进与其它维度，有些提供 **labels / tags** 的概念。**所有 TSDB 唯一共同的维度是 key。**
- **大多数实现用层级化的 key（如 `a.b.c.`）**；**很多 TSDB 支持 glob 查询（如 `a.b.*`）**，返回所有匹配前缀 `a.b` 的指标。
- `> [!tip]` **key 里每个路径组件都应有清晰、定义良好的用途；易变的路径组件应尽量放在层级更深处。设计你的 key 与指标时要考虑到指标数量一定会增长。**
  三个自问：
  1. **如何编码跨不同产品的请求？** → 带上组件名，如 `order-service`
  2. **如何编码不同类型的活动或进程？** HTTP 请求、基于消息的后台请求、后台批处理作业……例如 `order-service.tasks.fulfillment.validate-shipping` 或 `order-service.requests.new-order`
  3. **如何把请求关联到 A/B 测试（或实验）？** —— **一小部分人群走的代码路径与大多数请求不同**。这意味着**同一个指标可能存在于两条不同的代码路径里，一条是另一条的实验性替代**。

##### Shipping metrics from a Spring Boot application（p598）

- **Hosted Graphite** 之类的托管版本很容易集成（**预配置 Graphite、Graphite Composer、Grafana**）。**我们倾向偏好云服务（SaaS）—— 除非我们能靠它卖钱，否则我们不喜欢自己跑软件。**
- 两个选择：**Spring Boot 的 `StatsdMetricWriter`（说 StatsD 协议）**，或**某个原生 Dropwizard Metrics reporter 实现**（本例用它原生连 Graphite）。

**Example 13-10（p598-599）**
```java
@Configuration
class ActuatorConfiguration {
  ActuatorConfiguration() {
    java.security.Security.setProperty("networkaddress.cache.ttl", "60");
  }
  @Bean
  GraphiteReporter graphiteWriter(
    @Value("${hostedGraphite.apiKey}") String apiKey,
    @Value("${hostedGraphite.url}") String host,
    @Value("${hostedGraphite.port}") int port, MetricRegistry registry) {
    GraphiteReporter reporter = GraphiteReporter.forRegistry(registry)
      .prefixedWith(apiKey)
      .build(new Graphite(host, port));
    reporter.start(1, TimeUnit.SECONDS);
    return reporter;
  }
}
```
- **防止 DNS 缓存**（`networkaddress.cache.ttl=60`），**因为 HostedGraphite.com 的节点可能会移动并被映射到新的 DNS 路由**。
- **HostedGraphite 用 API key 做认证，并要求你把它作为 prefix 字段的一部分传输** —— 书里自承这**「多少有点丑陋的 hack，但除此之外没有明显的地方放认证信息」**。

> [!info] 建议复习原书图表：第 600-601 页 - 图 13-1 / 图 13-2
> 图 13-1 是 Graphite Composer dashboard，图 13-2 是 Grafana dashboard。核心结论：**两者都能基于收集到的指标建图；把流量打到 `CustomerRestController` / `MeterCustomerRestController` 就能在图上看到反映。**

#### Identifying Your Service with the /info Endpoint（p602）

- **在持续交付流水线里，每一次提交都可能导致一次推送到生产**（理想情况下一天发生很多次）。**出问题时人们第一个想知道的是：跑的是哪个版本的代码。给你的服务一个用 `/info` 端点标识自身的能力。**
- **`/info` 端点被刻意留白**，是放置**服务自身信息**的天然位置：服务名？**哪次 git 提交触发了最终推送到生产的那次构建？**服务版本？
- **贡献自定义属性**：在环境里**用 `info.` 前缀**的属性（通过 `application.properties`、`application.yml` 等常规渠道）。
- **git 信息**：加 **`pl.project13.maven:git-commit-id-plugin`** Maven 插件（**Spring Boot 的 Maven 父构建里已为 Maven 用户预配置**）。它生成一个 **`git.properties`** 文件，含 **`git.branch`** 与 **`git.commit`** 属性；**`/info` 端点会在它可用时自动去找**（Example 13-11：branch `master`、commit id `407359e`、time `2016-03-23T00:47:09+0100`）。
- **构建期信息**：**Spring Boot 默认的 Maven 插件配置已经设好支持 Maven resource filtering**，可以借此在构建时输出自定义属性，如 **`project.artifactId`** 与 **`project.version`**（Example 13-12）：
  ```properties
  info.project.version=@project.version@
  info.project.artifactId=@project.artifactId@
  ```

#### Health Checks（p604）

- **应用需要一种向基础设施「自愿上报自己健康」的方式。** 一个好的健康检查应**提供一个聚合状态，汇总当前各个在场组件上报的状态**。
- **健康检查常被负载均衡器用来判断一个节点是否可用** —— **负载均衡器可能依据返回的 HTTP 状态码驱逐节点**。
- **`HealthEndpoint`** 收集应用上下文里所有 **`HealthIndicator`** 实现并暴露它们。

**Example 13-14 默认 `/health` 输出（p604）**
```json
{
  status: "UP",
  diskSpace: { status: "UP", total: 999334871040, free: 735556071424, threshold: 10485760 },
  redis:    { status: "UP", version: "3.0.7" },
  db:       { status: "UP", database: "H2", hello: 1 }
}
```
- **Spring Boot 会根据各种自动配置自动注册常见的 `HealthIndicator`**：**JavaMail、MongoDB、Cassandra、JDBC、SOLR、Redis、ElasticSearch、文件系统**等等。**这些都是你的服务所依赖、且可能独立于你的服务而失败的东西。**

**自定义 `HealthIndicator`（p604-607）**
- 契约很简单：**被问到时返回一个带有合适状态的 `Health` 实例**。
- **设计取舍**：可以直接注入相关 `HealthIndicator` 并在每个可能影响其状态的组件里操作它 —— **但这会把大量应用代码耦合到一个次要关注点（健康状态）上**。**替代方案：用 Spring `ApplicationContext` 的事件总线在组件里发布事件，并基于已确认的事件来操作 `HealthIndicator`。**

**Example 13-15 ~ 13-18（p605-607）**
```java
@Component
class EmotionalHealthIndicator extends AbstractHealthIndicator {
  private EmotionalEvent event;
  private Date when;
  @EventListener
  public void onHealthEvent(EmotionalEvent event) { this.event = event; this.when = new Date(); }
  @Override
  protected void doHealthCheck(Health.Builder builder) throws Exception {
    Optional.ofNullable(this.event).ifPresent(evt -> {
      Class<? extends EmotionalEvent> eventClass = this.event.getClass();
      Health.Builder healthBuilder = eventClass.isAssignableFrom(SadEvent.class)
        ? builder.down() : builder.up();
      healthBuilder.withDetail("class", eventClass)
        .withDetail("when", this.when.toInstant().toString());
    });
  }
}
public class SadEvent extends EmotionalEvent { }
public class HappyEvent extends EmotionalEvent { }

@RestController
class EmotionalRestController {
  private final ApplicationEventPublisher publisher;
  @RequestMapping("eventhappy") void eventHappy() { this.publisher.publishEvent(new HappyEvent()); }
  @RequestMapping("eventsad")   void eventSad()   { this.publisher.publishEvent(new SadEvent()); }
}
```
- **Spring 会自动暴露 `ApplicationEventPublisher` 接口的实现供组件代码使用** —— **事实上 Spring 用来跑你应用的那个 `ApplicationContext` 本身大概就已经是一个 `ApplicationEventPublisher`。**
- `> [!tip]` **事件让「支撑运维信息」变得更容易，而不会拖慢那些本来不关心（比如）健康端点的业务逻辑的请求路径。**

#### Audit Events（p608）

- **事件是捕获系统里几乎任何东西的好方式。** Spring Boot 支持用事件支撑审计（auditing）—— **通过 audit events 把应用里的事件与触发它们的已认证用户关联起来。**
- 前提：classpath 上有 **`spring-boot-starter-security`**。

**Example 13-19 `SimpleUserDetailsService`（p608-609）** —— 硬编码用户 `pwebb`、`dsyer`、`mbhave`、`snicoll`、`awilkinson`，**密码统一为 `pw`（书里自嘲：don't try this at home!）**，角色固定 `ROLE_USER`。
- **Spring Boot 自动配置默认用 HTTP BASIC 认证锁住 HTTP 端点。Spring Security 会产生与认证授权相关的事件**：是否有人（成功或不成功地尝试）认证过、是否有人登出等。

**Example 13-20 `GreetingsRestController`（p609-610）**
```java
@GetMapping("/hi")
String greet(Principal p) {
  String msg = "hello, " + p.getName() + "!";
  AuditEvent auditEvent = new AuditEvent(p.getName(), GREETING_EVENT,
    Collections.singletonMap("greeting", msg));
  this.appEventPublisher.publishEvent(new AuditApplicationEvent(auditEvent));
  return msg;
}
```
- 要点：① **注入当前已认证的 `Principal`**；② 用它创建 `AuditEvent`（principal 名 + 一个**任意的但对你的系统有意义的**事件名 + 想要纳入日志的**任何额外元数据**）；③ **用 Spring 应用上下文事件机制、以 `AuditApplicationEvent` 包装后分派。**
- **Example 13-21 `/auditevents` 输出**：既有 Spring Security 自动的 `AUTHENTICATION_SUCCESS`（带 `sessionId`、`remoteAddress`），也有我们自定义的 `GREETING_EVENT`。
- **Spring Boot 有个 `AuditListener` 组件监听事件并用 `AuditEventRepository` 实现记录下来** —— **默认是 in-memory 的，但用某种持久化后备存储来实现它也轻而易举；贡献你自己的实现，Spring Boot 就会改用你的。** 你也可以在自己的代码里用同样的事件监听器机制监听（并响应）audit events（Example 13-22，`@EventListener(AuditApplicationEvent.class)`）。

#### Application Logging（p612）

- **我们身处未来！有自动驾驶的汽车、会跟我们说话的房子，眨眼间能起一千台服务器！然而 venerable 的日志文件依然是我们理解某个节点或系统行为的最好方式之一。日志反映一个进程的节奏、它的活动。**
- **日志需要在代码里加入侵入式语句，但由此产生的日志文件本身却是最解耦的工具之一。整个生态、工具、语言、大数据平台都是围绕着「从日志里有用地挖掘数据」而发展起来的。**
- **日志有两个决策**：**Log output**（输出去哪：文件？控制台？SyslogD 服务？）与 **Log levels**（粒度：每个小嗝都打出来，还是只打可能威胁世界的？）

##### Specifying Log Output（p613）

- **Spring Boot 应用默认把日志打到控制台**。**开发时你想边来边看；在云环境里跑时你不该操心日志被路由到哪 —— 这正是十二要素宣言的信条之一：**
  > **A twelve-factor app never concerns itself with routing or storage of its output stream. It should not attempt to write to or manage logfiles. Instead, each running process writes its event stream, unbuffered, to stdout.**
- **日志收集器 / 日志多路复用器**（如 **Cloud Foundry 的 Loggregator** 或 **Logstash**）**把来自不同进程的日志统一成单一流**，并可能转发到某处做分析。**日志数据应尽可能结构化 —— 使用一致的分隔符、定义分组、并支持某种 log schema。**
- **Logstash** 提供大量插件，可以把来自多个输入源的日志管线化，并连到像 **Elasticsearch**（由 Lucene 驱动的全文本搜索引擎）这样的中央分析系统。
- **Loggregator** 会聚合并转发日志：到你的控制台用 **`cf logs $YOUR_APP_NAME`**，或到**任何符合 SyslogD 协议的服务**（ElasticSearch 经 Logstash、Papertrail、Splunk、Splunk Storm、SumoLogic，或 SyslogD 本身）。**配置一个 log drain 就像配置任何 user-provided service 一样，用 `-l` 表示它是 log drain**：

**Example 13-23 / 13-24（p613-614）**
```bash
cf cups my-logs -l syslog://logs.papertrailapp.com:PORT
cf bind-service my-app my-logs && cf restart my-app
```
- **Loggregator 还通过 websocket 协议发布日志消息** → **编程监听任何 CF 应用的日志非常简单**（**Cloud Foundry Java client 与该 websocket feed 有便捷集成**）。
- **Pivotal Cloud Foundry 还提供 correlated logging**（图 13-3）：**在时间线上展示请求相关的指标，并展示时间线上那些有意思的时间段的日志。**

##### Specifying Log Levels（p615）

- **Spring Boot 内部所有日志用 Commons Logging，但底层日志实现是开放的** —— 为 **JDK logging、Log4J、Log4J2、Logback** 都提供了默认配置，**logger 预配置为控制台输出、可选文件输出**。
- **默认用 Logback**，而 **Logback 能捕获并转发由 Apache Commons Logging、Log4j、Log4J2 等其他日志技术产生的日志** → **classpath 上所有可能产日志的依赖开箱即用**，并以**众所周知的配置格式**抵达控制台：**日期与时间、日志级别、进程 ID、线程名、logger 名、真正的日志消息**（**在控制台看甚至带颜色码**）。
- **可以在 Spring 环境里（`application.properties` 或 Spring Cloud Config Server）指定级别来让 Spring Boot 通用地管理日志级别**。Spring 理解并会映射到底层日志提供者的级别：**`ERROR`、`WARN`、`INFO`、`DEBUG`、`TRACE`**，还可以用 **`OFF`** 静音全部输出。
- **级别按优先级排序**：设成 `ERROR` → 该包下**只有** ERROR 消息可见；设成 `TRACE` → **该包下所有**日志消息可见。**一个级别会显示该级别及其以下所有级别的输出。**
- **级别是层级化的**：把包 `a` 设成 `WARN`，则 `a.b` 也是 `WARN`。**要区分 configured log levels 与 effective log levels。**

**Example 13-25 / 13-26（p615-616）**
```properties
logging.level.demo=error
```
```java
@GetMapping("/log")
public void triggerLog(@RequestParam Optional<String> name) {
  String greeting = "Hello, " + name.orElse("World") + "!";
  this.log.warn("WARN: " + greeting);
  this.log.info("INFO: " + greeting);
  this.log.debug("DEBUG: " + greeting);
  this.log.error("ERROR: " + greeting);
}
```
- **`/loggers` 端点（p617）**：GET 显示应用里**所有已配置的日志级别**（Example 13-27：`effectiveLevel` vs `configuredLevel`，以及 `levels` 数组 `OFF/ERROR/WARN/INFO/DEBUG/TRACE`）。
  - **`loggers{logger}`**（如 `loggersdemo`）查某个具体 logger；**`loggersROOT`** 查根日志级别（它为所有未明确指定的更具体级别兜底）。
  - **POST 更新日志级别**（Example 13-28）：
    ```bash
    curl -i -X POST -H 'Content-Type: application/json' \
     -d '{"configuredLevel": "TRACE"}' \
     http://localhost:8080loggersdemo
    ```
- `> [!note]` **这很有用，但只作用于单个实例。** 云上跑着多个实例时，**对整个已部署应用上调或下调日志级别更有用** —— **用 Pivotal Web Services / Pivotal Cloud Foundry 的话这很简单**（图 13-4 用 AppsManager dashboard 翻阅应用日志；图 13-5 重新配置 Spring Boot 应用的日志级别）。

#### Distributed Tracing（p620）

- **支持理解你的应用与性能画像的选项有很多。** 有**基于 agent 的仪表化技术**，如 **New Relic** 与 **App Dynamics**（**两者都与 Pivotal Cloud Foundry 无缝集成**）—— **用 Java agent 与自动仪表化给你一个应用性能行为的低层视角**。APM 工具能给你**跨语言、跨技术的、从 HTTP 请求一路到低层数据源访问的端到端行为 dashboard**。
- **单体（一个大的、不间断的可部署物，如 .war 或 .ear）里推理问题容易得多**：内存泄漏？在单体里。组件没正确处理请求？在单体里。消息被丢弃？大概也在单体里。**分布改变了一切。**
- **系统在负载下和大规模下表现不同。系统行为的规约（specification）常常偏离系统的实际行为，而实际行为本身又可能在不同上下文里变化。** 因此**必须把请求在穿越系统时置于上下文中（contextualize）**，并能**谈论某个具体请求的性质、理解它相对于过去一分钟/一小时/一天内同类请求的一般行为**（统计上显著的采样区间）。**上下文帮我们判断一个请求是否异常、是否值得关注。**
- `> [!note]` **在为一个系统建立「什么是正常」的基线之前，你无法追踪 bug。多长算长？对某些系统可能是微秒，对另一些可能是秒或分钟。**
- 本节看 **Spring Cloud Sleuth**（分布式追踪）如何帮我们建立这个上下文、更好地理解**系统的实际行为（它的涌现行为），而不仅是它的规约行为**。

##### Finding Clues with Spring Cloud Sleuth（p622）

- **追踪在理论上很简单。当一个请求从系统里一个组件流到另一个、穿过 ingress 与 egress 点时，tracer 在可能的地方加入逻辑 —— 插桩 —— 来延续一个在第一个请求发出时生成的唯一 trace ID。** **当请求到达其旅程中的某个组件时，会为该组件分配一个新的 span ID 并加入 trace。**
  - **Trace = 一次请求的整个旅程**；**Span = 沿途每一跳、每一次请求**
  - **Span 可以包含 tags（元数据）**，用于后续把请求置于上下文中、或把请求关联到某笔具体事务。**常见的 tag 有开始/结束时间戳**；**也很容易关联语义上相关的 tag，如某个业务实体 ID**
- 例子：**两个服务 service-a 与 service-b**。HTTP 请求到达 service-a，它再发消息到 Apache Kafka 给 service-b → **一个 trace ID，两个 span**。第一个 span 带 HTTP 请求的细节，第二个 span 带发到 Kafka broker 的消息细节。
- **Spring Cloud Sleuth（`org.springframework.cloud:spring-cloud-starter-sleuth`）自动仪表化常见的通信通道**：
  - **经由 Apache Kafka / RabbitMQ（或任何有 Spring Cloud Stream binder 的消息系统）的消息请求**
  - **Spring MVC controller 收到的 HTTP headers**
  - **穿过 Netflix Zuul 微代理的请求**
  - **用 `RestTemplate` 发出的请求**
  - **经由 Netflix Feign REST client 发出的请求**
  - ……以及典型 Spring 生态应用可能遇到的**大多数其他类型的请求与响应**

**Example 13-29 Sleuth 的日志格式（p623）**
```
2016-02-11 17:12:45.404 INFO [my-service-id,73b62c0f90d11e06,73b6etydf90d11e06,false]
 85184 --- [nio-8080-exec-1] com.example.MySimpleComponentMakingARequest     : ...
```
- 依次是：**`spring.application.name`、trace ID、span ID**（这里 `my-service-id` / `73b62c0f90d11e06` / `73b6etydf90d11e06`）。**把所有日志与 trace 信息放在一个可查询分析的地方，就能看到请求流经不同服务的路径。**
- **Sleuth 的插桩通常由两个组件构成**：**一个对某子系统做追踪的对象，以及该子系统专用的 `SpanInjector<T>` 实例**。**tracer 通常是某种 interceptor / listener / filter**，可以插进被追踪组件的请求流。**如果某个组件开箱没被覆盖，你可以自己创建并贡献追踪。**

##### How Much Data Is Enough?（p624）

- **哪些请求该被追踪？** 理想上**要有足够数据看出反映真实运行流量的趋势**，但**又不能压垮你的日志与分析基础设施**。**有些组织只保留每一千个、每十个、或每一百万个请求中的一个！**
- **默认阈值是 10%（即 .1）**，可通过配置采样百分比覆盖（Example 13-30）：
  ```properties
  spring.sleuth.sampler.percentage = 0.2
  ```
- 也可以**注册自己的 `Sampler` bean 定义**来决定哪些请求该被采样。

**Example 13-31 `Sampler` 接口（p624-625）**
```java
package org.springframework.cloud.sleuth;
public interface Sampler {
   boolean isSampled(Span s);
}
```
- 传入的 `Span` 代表**当前在飞行中请求在更大的 trace 里的那个 span**，所以**可以做有意思的、请求特定的采样** —— 例如**只采样 HTTP 状态码为 500 的请求**，或忽略成功的请求、检查某组件是否处于错误状态等等。
- `> [!warning]` **务必为你自己与基础设施设定现实的期望**：你的应用使用模式可能需要更敏感或更不敏感的采样才能看出趋势与模式。**这被定位为在线遥测（online telemetry）；大多数组织不会把这些数据仓储超过几天，最多一周。**

##### OpenZipkin: A Picture Is Worth a Thousand Traces（p625）

- **数据采集只是开始，目标是理解数据而不只是收集它。要领会大局，我们必须超越单个事件。**
- **OpenZipkin 是 Zipkin 的开源版本**（图 13-6）。Zipkin **2010 年发源于 Twitter**，**基于 Google Dapper 论文**。
- `> [!note]` 过去 Zipkin 的开源版与 Twitter 内部使用的版本演进节奏不同；**OpenZipkin 代表这两个努力的同步 —— OpenZipkin 就是 Zipkin，本书提到 Zipkin 指的就是 OpenZipkin 里反映的版本。**
- **Zipkin 提供一个客户端直接对话的 REST API，该 API 是用 Spring MVC 与 Spring Boot 写的**；**Zipkin 甚至支持一个基于 Spring Boot 的该 REST API 实现** —— 用起来简单到**直接用 Zipkin 的 `@EnableZipkinServer`**。**Zipkin Server 通过 `SpanStore` 把写操作委派给持久层**；**开箱支持 MySQL 或 in-memory 的 `SpanStore`。**
- **另一种方式（Example 13-32）**：**通过 Spring Cloud Stream binder（RabbitMQ 或 Apache Kafka）发消息给 Zipkin server**。新建一个 Spring Boot 应用，加 **`spring-cloud-sleuth-zipkin-stream`**，然后加 **`@EnableZipkinStreamServer`** —— 它**接收并适配入站的、基于 Spring Cloud Stream 的 Sleuth `Span` 实例到 Zipkin 的 `Span` 类型**，再用配置好的 `SpanStore` 持久化。
```java
@EnableZipkinStreamServer
@SpringBootApplication
public class ZipkinApplication { ... }
```
- 加 **`io.zipkin:zipkin-ui`** 到 classpath 来可视化请求 —— **UI 也在 `http://localhost:9411`（stream server 所在处）**。
- **客户端示例（p626-628）**：两个服务 `zipkin-client-a`（8082）与 `zipkin-client-b`（8081），classpath 上要有 **binder（`spring-cloud-starter-stream-rabbit`）** 与 **`spring-cloud-sleuth-stream`**。
  - `> [!warning]` **客户端（这里是 `RestTemplate`）必须是 Spring bean** —— **Spring Cloud Sleuth 的配置需要知道去哪找这个 bean，才能为流经它的所有请求配置一个 Sleuth-aware interceptor。**
  - `zipkin-client-b`（Example 13-34）**收集 Spring Cloud Sleuth 贡献的所有 header（那些以 `x-` 开头的）**，连同一条唯一消息一起放进 JSON 响应。
- **Example 13-35 采样回复（p628）**
```json
{
  "x-b3-parentspanid" : "9aa83c71878b6cd4",
  "x-b3-sampled" : "1",
  "message" : "Hi, 1493358280026",
  "x-b3-traceid" : "9aa83c71878b6cd4",
  "x-span-name" : "http:",
  "x-b3-spanid" : "668b8e088a35f1db"
}
```

> [!info] 建议复习原书图表：第 630-634 页 - 图 13-7 ~ 图 13-11
> 图 13-7 是 Zipkin 主页的 trace 搜索结果（**可按最近、最长等排序**）；图 13-8 是单条 trace 的各个 span 详情页；图 13-9 是单个 span 的 tags 详情面板；图 13-10 是**服务拓扑可视化（Dependencies tab）**；图 13-11 是拓扑里每个服务的详情（哪些组件用它、已追踪调用次数）。
> 核心结论：**Zipkin 处在一个令人羡慕的位置：它知道服务之间如何交互、知道你系统的拓扑 —— 这本身就是一张「活的架构图」。**

- **云平台侧的配合（p634）**：**如果把应用搬到 Cloud Foundry 这样的云平台，其路由基础设施应该聪明到也能发起或延续 trace headers。Cloud Foundry 确实如此：请求在 cloud router 进入系统时，header 会被添加或延续，传到你的运行中的应用。**

##### Tracing Other Platforms and Technologies（p635）

- **对基于 Spring 的工作负载，分布式追踪再容易不过。然而追踪就其本质而言是所有服务的横切关注点，无论它们用什么技术栈实现。**
- **OpenTracing 计划**是一个**为多种语言与平台标准化现代追踪的词汇与概念**的努力。**OpenTracing API 得到多个超大组织的支持，其负责人之一是 Google Dapper 原始论文的作者之一。** 该努力定义了语言绑定，**已经有 JavaScript、Python、Go 等实现**。**Spring 团队会让 Spring Cloud Sleuth 在概念上与该努力保持兼容并跟踪它。预期（但不保证）这些绑定多半会以 Zipkin 作为后端。**
- `> [!warning]` **OpenTracing 相对还很 nascent** —— **你可能会发现直接用某个其他语言的 OpenZipkin client binding，比用基于 OpenTracing 的实现更容易。**

#### Dashboards（p636）

- 到目前为止我们看的大多是**按节点暴露信息**以及**如何定制这些信息**。**但这只有在能把它们连到关于更大系统的更大图景上时才有意义。**
- **Actuator 发布的是任一给定节点的信息，但它假定有某种基础设施来吸收并整合这些信息** —— 类似 Google 用 **Borg Monitoring（“Borgmon”）** 管理服务的方式：**Borgmon 是 Google 内部使用的集中式管理与监控方案，但它依赖每个节点自己暴露服务信息。Borgmon-aware 的服务通过 HTTP 端点发布信息，即便它们监控的服务本身不是 HTTP 的。**
- 本节看几个支持 **dashboard 体验**的顺手工具 —— **运维与业务都会欣赏**。这些 dashboard **通常建立在前面看过的工具之上，把相关信息呈现在单一的、一眼可看的体验里**。
- **它们依赖服务注册与发现来发现系统里的服务**（见第 7 章路由与 Netflix Eureka）。**本节依赖一个 Eureka registry 可用**；**也可以用 Hashicorp Consul、Apache Zookeeper，或任何有 Spring Cloud `DiscoveryClient` 抽象实现的注册表。**

##### Monitoring Downstream Services with the Hystrix Dashboard（p637）

- **我们无法给别人团队的代码加插桩。我们无法坚持他们用 Cloud Foundry 和 Spring Cloud 这样的最佳技术来构建应用。通常我们也无法让别的团队、别的组织做任何事。我们能做的最多就是保护自己免受下游代码潜在失败的影响** —— **一种做法就是用断路器把可能不稳的服务间调用包起来。**
- Example 13-36 `ShakyRestController`：**随机在调用 `http://google.com` 或 `http://yahoo.com` 时插入失败**（`if (new Random().nextInt(100) > 50) throw new RuntimeException("tripping circuit breaker!")`），两个端点都标 `@HystrixCommand(fallbackMethod = "fallback")`，fallback 返回 `"ONOES"`。
- **每个使用 Hystrix 断路器的节点都会发出一个 server-sent event（SSE）心跳流** —— **`http://localhost:8000/hystrix.stream`**（假定默认配置、上述代码监听 8000 端口）。
  - 该流**持续更新**，包含**流经该电路的流量信息**：**发起了多少请求、电路是 open（请求失败并被转到 fallback handler）还是 closed（尝试的请求成功到达下游服务）**，以及**关于流量本身的统计**。
- **虽然我们无法给别人服务加插桩，但我们可以监控流经我们断路器的请求流，把它当作下游服务的一种「虚拟监视器」。如果断路器是 open、请求过不去，那多半说明下游服务挂了。**
- **Hystrix Dashboard**：新建 Spring Boot 应用 + **`spring-cloud-starter-hystrix-dashboard`** + **`@EnableHystrixDashboard`**；**UI 在 `/hystrix.html`**。
- **但这也只是一个节点。规模上这是站不住的** —— 同一服务多实例、或多个服务时，**单节点感知的 Hystrix Dashboard 没多大用**（你得一个个把 `/hystrix.stream` 地址插进去）。
- **Spring Cloud Turbine** 解决这个：**把所有节点的所有流多路复用成一条流**，再把这条聚合流插进 Hystrix Dashboard。**Turbine 可以通过服务注册与发现（`DiscoveryClient`）聚合服务，也可以通过 RabbitMQ / Kafka 等消息代理（Spring Cloud Stream 抽象）聚合。**

**Example 13-37（p639）**
```java
@EnableTurbineStream
@SpringBootApplication
public class TurbineApplication { ... }
```
- 依赖：`spring-boot-starter-web`、`spring-cloud-starter-stream-rabbit`、`spring-cloud-starter-turbine-stream`。
- **Turbine 启动后会在 `http://localhost:8989/hystrix.stream` 提供流（8989 是默认端口，可用 `turbine.stream.port` 覆盖；书中示例用 8010）。**
- **客户端也要改一点**：加一个 Spring Cloud Stream binding（用 `spring-cloud-starter-stream-rabbit`），再加 **`spring-cloud-netflix-hystrix-stream`** —— **这最后一个依赖把断路器状态更新适配成通过你选的 binder 发送的消息**。此外**Turbine 需要关于本地节点与集群的信息**，最简单的给法就是**服务注册与发现**（加 `spring-cloud-starter-eureka`）。
- `> [!tip]` 用 Eureka 需要它跑在某处（见第 7 章）。**本章后面观察系统（而不只是单个节点）的方式会大量使用服务注册表 —— 照着做的话，你不如起一个并让它一直跑着。**
- 重启客户端，回到断路器 dashboard，插上 Turbine 的 `hystrix.stream` 端点（本书代码是 `http://localhost:8010/hystrix.stream`），结果见图 13-12。
- **平台兜底（p641 TIP）**：Hystrix Dashboard 这类技术重要，但**会增加运维开销；理想上这项能力应由平台管理并自动化。用 Cloud Foundry 的话，服务目录里就有一个已经接好 Spring Cloud Turbine、开箱即用的 Hystrix Dashboard backing service。**

##### Codecentric’s Spring Boot Admin（p642）

- **Spring Boot Admin 是 Codecentric 的人做的项目**：提供**服务的聚合视图**，并支持**下钻到某个 Spring Boot 服务的 Actuator 暴露的端点**（日志、JMX 环境、请求日志等）。
- 需要一个服务注册表（**Netflix Eureka**）。依赖：**`de.codecentric:spring-boot-admin-server`** 与 **`de.codecentric:spring-boot-admin-server-ui`**（本书示例用 **1.5.0**）。

**Example 13-38（p642）**
```java
@EnableDiscoveryClient
@EnableAdminServer
@SpringBootApplication
public class SpringBootAdminApplication { ... }
```
- **用 Spring Cloud 的 `DiscoveryClient` 支持把客户端连到 server**：给 Spring Boot Admin 服务与所有客户端都加 **`spring-cloud-starter-eureka`** 与 **`@EnableDiscoveryClient`** —— **这样客户端不需要显式知道 Spring Boot Admin 的存在**。
- 或者用 **Spring Boot Admin client 依赖 `de.codecentric:spring-boot-admin-starter-client`**，那就需要指定 **`spring.boot.admin.url`** 属性把客户端指向 server。
- `> [!warning]` **客户端也需要 Spring Boot Actuator。Spring Boot 1.5 及以上，Actuator 端点被锁住、需要认证** —— 最简单的绕过办法是**对 management 端点本身禁用认证（`management.security.enabled = false`）**，否则 **Spring Boot Admin 的某些功能不工作**。
- 图 13-13 是列出已注册服务的中央屏幕；图 13-14 是请求枚举（`/trace`）；图 13-15 是详情屏幕。

##### Ordina Microservices Dashboard（p647）

- **Ordina 的 JWorks 部门做的另一个 dashboard**，提供**系统里已注册服务的非常方便的可视化枚举**。同样通过 Spring Cloud 的 `DiscoveryClient` 支持发现服务。

**Example 13-39**
```java
@SpringBootApplication
@EnableDiscoveryClient
@EnableMicroservicesDashboardServer
public class MicroservicesDashboardServerApplication { ... }
```
- **四条泳道（lanes），意在反映系统里组件的层次**（图 13-16）：
  | 泳道 | 内容 |
  |---|---|
  | **UI components** | 用户界面组件，如 Angular directives |
  | **Resources** | 可能取自 Spring Boot Actuator `/mappings` 端点的信息（排除默认 spring 映射），或通过 index controller 在 index resource 上暴露的**超媒体链接** |
  | **Microservices** | 用 Spring Cloud `DiscoveryClient` 抽象发现的服务（**Spring Boot 与否都行**） |
  | **Backends** | 在被发现的微服务上找到的**任何 `HealthIndicator`** —— 服务所依赖的、可能失败的组件 |
- 支持**按节点状态、名称、类型、分组下钻**。可以**添加虚拟节点（virtual nodes）** —— 那些不会被自动发现、但你希望 dashboard 知道的节点；**它们至少可以充当「将来应该在那儿的东西」的占位符，用于规划。**

##### Pivotal Cloud Foundry’s AppsManager（p649）

- **前面两个 dashboard 都依赖 Spring Boot 的 Actuator 来暴露 Java 进程的信息。但归根结底，你要在平台上跑代码，而平台里还有别的活动部件** —— **运行应用进程本身的容器（它自己也有健康要监控）**、backing services 等等。**用 Cloud Foundry 的话，你没理由不能跑 .NET 应用、Python 应用或任何别的技术，它们也各有自己的状态。**
- **可以说最优的 dashboard 应当把系统里所有应用的可见性集中起来。如果有更详细的诊断（如 Spring Boot Actuator 里的那些），那这一层细节分辨率也应当可见。Pivotal Cloud Foundry AppsManager 正好做到了这一点。**
- 图 13-17：某个属于特定 organization 与 space 的用户的所有应用；图 13-18：单个应用的详情（**Spring Boot Actuator 的信息也可见**）。

#### Remediation（p651）

- **到目前为止我们聚焦在暴露系统状态信息、提升可见性。那我们拿这些知识做什么？** 在静态的、云之前的环境中，**提升可见性可用于触发告警，然后（希望）导致寻呼机响起或某人收到邮件。等到告警发生时，大概已经太晚，某人已经在系统上有了糟糕的体验。**
- **云计算（支持用 API 来操纵）改变了这个动态：我们可以用软件解决软件问题。例如系统需要更多容量时，我们不需要去开一张 ITIL 工单；只要发一个 API 请求。我们可以支持自动补救（automatic remediation）。**

> [!abstract] 分布式计算改变了我们对应用实例可用性的思考方式
> **在一个足够分布式的系统里，拥有单个 100% 时间可用的实例变得近乎不可能。相反，焦点必须放在构建一个「服务总能以某种方式被恢复」的系统上；我们必须优化 time to remediation（补救时间）。如果补救时间是零秒，那我们实际上就是 100% 高可用的 —— 但这种做法的转变对系统架构方式有深远影响。我们只有在能对平台本身编程时才能达到这个效果。**

- **平台甚至可以自动为你做基本补救。** 大多数云平台提供健康监控：**你让 Cloud Foundry 起 10 个应用实例，它就会确保至少有 10 个。即便某个实例死了，CF 也会重启它。**
- **自动伸缩（autoscaling）**：**autoscaler 监控容器级信息（RAM、CPU），必要时通过启动新的应用实例来加容量。** 在 **Pivotal Web Services** 上，**只需创建一个 `app-autoscaler` 类型的服务实例并绑定到应用**，然后在 PWS Console 的管理面板里配置它。
  ```
  $ cf marketplace
  service         plans         description
  ..
  app-autoscaler  bronze, gold  Scales bound applications in response to load (beta)
  ..
  ```
- **更进一步的高级补救**：**Netflix 的 Winston、LinkedIn 的 Nurse、Facebook 的 FBAR、开源的 StackStorm**。这些工具让你**轻松定义由功能原子组成的流水线，组合起来为你解决一个问题**；它们**以众所周知的输入事件工作，事件由部署在系统里的监控 agent、sensor 或其它指示器触发**。**在传统架构里这些事件会触发告警（这有用），但对某些类别的问题，也可以触发自动补救流程。**
- `> [!note]` **这些方案大多根植于没有「像 Cloud Foundry 那样提供层层保证」的环境。在我们这里，不需要解决重启服务或负载均衡这类问题，也不需要为心跳检测这种低层事情做告警 —— 平台会替我们管理。**
- **但我们的可见性仍有缺口 —— 那些只有我们自己知道要去找的东西，因为我们知道自己架构的具体细节。不难找到架构中那些「讲述我们系统容量故事」的组件。**
- **Spring Integration** 让处理来自不同事件源的事件、并把组件用 RabbitMQ / Kafka 串起来变得简单；**Spring Cloud Data Flow** 构建在 Spring Integration 之上，**提供 Bash shell 式的 DSL，让你组合任意的处理流，然后把它们编排到 YARN 或 Cloud Foundry 这样的分布式处理底座上**（见第 10 章与第 12 章）。**Spring Cloud Data Flow 是为组装「响应我们自己自定义事件源产生的洞察」的处理流水线而生的工具箱。**

**Example 13-41 按队列深度自动伸缩（p653）**
```
rabbit-queue-metrics
 --rabbitmq.metrics.queueName=remediation-demo.remediation-demo-group |
transform --expression=headers['queue-size'] |
cloudfoundry-autoscaler --applicationName=remediation-rabbitmq-consumer
  --instanceCountMaximum=10  --thresholdMaximum=5
```
- 本章源码里有两个自定义组件：
  - **`rabbit-queue-metrics` source**：监控给定的 RabbitMQ 队列并发布其信息 —— **queue depth（有多少消息还没被处理）、consumer count（另一端有多少客户端在听消息）、queue name**
  - **`cloudfoundry-autoscaler` sink**：响应入站消息（**应该是一个数字**），**为给定应用增加或减少实例，直到该数字落在规定范围内**。范围与该数字的意义由你自己赋予。
- **做法**：注册好这两个自定义 source / sink 后，**取 source 的输出、从中抽出 queue size、再送给 autoscaler sink** —— 就这么简单。
- **例子（p653）**：假设有个消费者响应消息要花不少时间 → **看消息代理里某个队列的吞吐，决定加更多消费者来更高效地排空队列，从而保持在 SLA 之内**。
- 源码里还有一个**监控 Cloud Foundry 应用指标（RAM、硬盘使用）的 Data Flow source 组件**，可以据此构建类似的补救流。

##### Summary（p654）

- **本章只是开始看各种可能性；如果你感到不知所措，那就对了！** 这个主题在云原生系统里**至关重要**，**架构时如果不把可观测性放在心上，只是在招惹灾难**。
- 这些常被称为 **“day two problems”**（第二天问题）—— **你在上生产之前不会意识到自己需要它们。如果在「第一天」就想到这些事，「第二天」的痛苦会小得多。Spring Boot、Spring Cloud 与 Cloud Foundry 正是为此而生，能以最少的仪式快速、轻松地集成并支撑这些要求。**
- `> [!note]` 本章谈到的很多东西是以开源客户端的形式引入的，但**提到的一些 backing services 是托管 SaaS 产品，通常是收费的**。
  **这是一个 feature（特性）**：如前所述，**我们的目标是永不运行我们不能卖钱的软件。** **最好让平台、以及把这些关切作为核心竞争力的第三方来满足这些非功能性需求。**
- **建议：把这些生产导向的需求全部提取到一个独立的 Spring Boot 自动配置里，让你组织内的微服务都基于它构建。你甚至可以创建自己的 starter 依赖与元注解。** 这样**日志、指标、追踪等只需配置一次，之后只要把相应的自动配置加进 classpath**。
- **总结**：**一个应用框架（Spring Boot，支撑十二要素应用）+ 一个平台（Cloud Foundry，支撑十二要素运维）合起来，帮你安全、快速地走向生产。**

---

### Chapter 14. Service Brokers（p655）

> [!abstract] 本章问题
> **Backing service = 应用在运行时通过网络消费的服务**（数据库、消息队列、邮件服务等）。Cloud Foundry 应用通过环境变量 **`VCAP_SERVICES`** 里查找它们的定位符与凭据来消费 backing services。
> **这种简单性是一个特性（feature）：任何语言都能把该环境变量从环境里取出、解析内嵌的 JSON，提取出服务主机、端口、凭据。**
> **应用的代码不应对「这个 backing service 是本地的、还是由平台提供并管理的」做任何区分。这种解耦让应用易于从一个环境迁移到另一个：只要用该环境合适的值重新定义那个环境变量并重启应用。**

- **在 Cloud Foundry 里，应用通过这一层间接与所有服务对话。平台管理一组 backing services 与一组应用。操作员必须指定哪些应用能看到某个特定 backing service 的连接信息 —— 这叫 service binding（服务绑定）。一个应用可绑定多个 backing services，多个应用也可绑定到同一个 backing service。**
- **向 Cloud Foundry 贡献可绑定服务的两种方式：service brokers 与 user-defined services。二者最终都成为 `VCAP_SERVICES` 环境变量里的条目。**
  - **User-defined services**：**想让应用与跑在平台之外的中间件或别的资源对话时用**。对**连到组织里遗留资源**（**Ye Olde Sybase Instance**、大型机，或**就是平台某处跑着的其它 REST API**）特别有价值。
  - **Service broker services**：**如果某个资源被普遍使用且支持多租户，就该用它。** **service broker 本身也是应用**，**负责动态供给中间件实例，并把连接信息提供给平台，平台再把它绑定到应用。**
- **`> [!note]` Service broker = 平台用来按需变出一个新服务实例的配方（recipe）。它还必须处理该服务的生命周期 —— 被要求时创建它、销毁它。平台通过一个所有 service broker 都必须支持的统一 REST API 与它对话。**

#### The Life of a Backing Service（p657）

- **Cloud Foundry 的服务市场（services marketplace）是暴露给平台用户的服务目录。操作员可以以一致的方式从服务目录里供给任何服务。应用与其服务由平台统一供给。**
- **`cf create-service`（缩写 `cf cs`）用于创建新的服务实例**（Example 14-1）：
  ```
  cf create-service SERVICE PLAN SERVICE_INSTANCE [-c PARAMETERS_AS_JSON] [-t TAGS]
  ```
  - 第一个参数是**市场目录里的服务名**。**`cf marketplace`** 取回对给定用户账号有可用 plan 的服务列表。
- **Example 14-2 在 Pivotal Web Services 上看 Redis 服务的 plan**
  ```
  $ cf marketplace -s rediscloud
  service plan   description          free or paid
  100mb          Basic                paid
  250mb          Mini                 paid
  500mb          Small                paid
  1gb            Standard             paid
  2-5gb          Medium               paid
  5gb            Large                paid
  10gb           X-Large              paid
  50gb           XX-Large             paid
  30mb           Lifetime Free Tier   free
  ```
- **Example 14-3 / 14-5**
  ```bash
  cf create-service rediscloud 30mb my-redis
  cf bind-service user-api my-redis
  ```
  （`cf bind-service APP_NAME SERVICE_INSTANCE [-c PARAMETERS_AS_JSON]`）

- **Example 14-6 `cf env user-api`（p658-659）**
  ```json
  {
  "VCAP_SERVICES": {
   "rediscloud": [
    {
     "credentials": {
      "hostname": "pub-redis-9809.us-east-1-3.7.ec2.redislabs.com",
      "password": "not-a-real-password",
      "port": "17709"
     },
     "label": "rediscloud",
     "name": "my-redis",
     "plan": "30mb",
     "tags": ["Data Stores","Data Store","Caching",
              "Messaging and Queuing","key-value","caching","redis"]
    }
   ]
  }
  }
  ```
  - **`VCAP_SERVICES` 描述一个应用的所有服务实例绑定**；`credentials` 由 service broker 提供；`name` 是我们创建的服务实例名；`plan` 是创建时选的 plan。
- 至此我们**用 rediscloud service broker 供给了一个新服务实例并绑定到应用** —— **这与十二要素宣言里 backing service 的定义一致**。也看到了 **service broker 如何通过系统提供的 `VCAP_SERVICES` 环境变量把连接细节注入应用部署**。

#### The View from the Platform（p660）

- **Cloud Foundry 由若干通过 HTTP 通信的 web service 模块组成**，**酷似本书谈过的那些分布式系统架构**。这些服务的组合被暴露成一个无缝的 REST API —— **Cloud Controller API**。**它是客户端触发底层云供应商虚拟基础设施编排的主要接口，是描述 Cloud Foundry 平台功能的主要契约。**
- **Cloud Controller 也为许多领域资源维护一个数据库**：**org(anization)s、spaces、user roles、service definitions、service instances、apps** 等等。**由于 Cloud Controller 同时是 service definitions 与 service instances 的拥有者，正是 Cloud Foundry 的这个模块支撑了外部 service broker 的生命周期管理**（broker 可以是数据库或其它中间件服务）。
- **Service broker API 是一个 REST API，描述 Cloud Controller 对第三方 service broker 应用的期望。** **通常 service broker 不属于 Cloud Foundry 发行版的一部分 —— 它们只在一次 CF 发行被供给之后才被添加进来，作为 backing services 挂上，并且必须注册到 Cloud Controller API。**
- Service broker **描述一个它能提供的服务目录**，这些会**出现在 `cf marketplace` 里**。**目录描述一个或多个 service 及其 plans** —— **plan 对应不同的服务等级，常与不同成本相关**。
- 流程：**操作员用 `cf create-service` 指定服务名 + plan 创建服务实例**（创建出来的服务**可能代表一台被拉起的虚拟机、或一个被初始化的资源**）→ **可选地用 `cf bind-service` 把服务实例绑定到应用**（**此时 service broker 必须提供应用可用于连接该已供给服务的凭据**）→ **service broker 还必须处理删除服务实例与删除服务实例绑定**。

**Table 14-1. Service broker routes（p660-661）**

| 描述 | Route | Method |
|---|---|---|
| 读取描述 service broker 可用 plans 的目录 | `v2/catalog` | GET |
| 删除 service broker 与应用之间的绑定 | `v2/service_instances/{instanceId}/service_bindings/{bindingId}` | DELETE |
| 创建应用与服务之间的新服务实例绑定 | `v2/service_instances/{instanceId}/service_bindings/{bindingId}` | PUT |
| 获取 service broker 上一次执行操作的状态 | `v2/service_instances/{instanceId}/last_operation` | GET |
| 获取一个服务实例 | `v2/service_instances/{instanceId}` | GET |
| 创建新服务实例 | `v2/service_instances/{instanceId}` | PUT |
| 删除服务实例 | `v2/service_instances/{instanceId}` | DELETE |
| 更新服务实例 | `v2/service_instances/{instanceId}` | PATCH |

> [!note] 语料抽取说明
> 上表 Route 在语料里被抽成 `v2catalog`、`v2service_instances` 等（斜杠丢失），此处按 Open Service Broker API 的规范形式还原为 `v2/catalog`、`v2/service_instances/...`。

#### Implementing a Service Broker with Spring Cloud（p662）

- **创建 service broker 是扩展与定制 Cloud Foundry 平台的必要组成部分。** 有各种语言与平台的开源示例；本书用 **Spring Cloud Cloud Foundry Service Broker** 项目**三下五除二搞定构建 service broker 的非本质需求：管理服务实例与服务实例绑定的生命周期。**

##### A Simple Amazon S3 Service Broker（p663）

- **AWS 提供了丰富的服务生态，即便我们不在那个平台上跑也能利用。Amazon S3 对持久化数据非常有用。**
- **云原生应用的一个核心信条是应用实例是无状态的** —— **我们不能信任我们正在跑的虚拟机实例会一直是跑的那个，也不能确定我们实例的文件系统会一直在那儿。S3 提供了一种把数据存储作为 backing service 挂到我们应用上的方式。**
- `> [!warning]` **S3 不是你操作系统所理解的那种文件系统，所以它不能作为 JDK `java.io.File` 的直接替代品。它有自己的 API。** 但**它服务同样的目标**，所以**让它易于对接在把现有应用 forklift 到云上时很有用**。
- `> [!tip]` **Service broker 是集成遗留（但有时必要）服务的好方式**：**FTP、文件系统、email —— 或者你组织里任何支持多租户、但平台上还没有支持的服务。**
- **实现一个 service broker 包含两件事：供给该服务所代表的资源，以及实现 service broker REST API。Spring Cloud Cloud Foundry Service Broker 项目会替我们提供 REST API，只要我们满足三个关键组件：**
  1. **一个 `Catalog` bean 实例** —— 向 cloud controller 描述本 broker 提供的可用服务
  2. **一个 `ServiceInstanceService` 实现** —— 管理创建与销毁服务实例
  3. **一个 `ServiceInstanceBindingService` 实现** —— 管理创建与销毁服务实例绑定

##### The Service Catalog（p664）

- 第一步是**创建一个描述你的 broker 会做什么的服务目录**；目录还**提供一组 service plans，用于描述一个 backing service 将被如何创建与运营的不同方面**。
- 本例 **Amazon S3 broker 只提供一个 plan：一个逻辑上（虽然大概不是财务上！）无限文件存储的 S3 bucket**（Example 14-7）。

**Example 14-7 `CatalogConfiguration`（p664-665）**
```java
@Configuration
class CatalogConfiguration {
  private final String spacePrefix;
  @Autowired
  CatalogConfiguration(@Value("${vcap.application.space_id:${USER:}}") String spaceId) {
    this.spacePrefix = spaceId + '-';
  }
  @Bean
  Catalog catalog() {
    Plan basic = buildBasicPlan();
    ServiceDefinition definition = buildS3ServiceDefinition(basic);
    return new Catalog(Collections.singletonList(definition));
  }
  private ServiceDefinition buildS3ServiceDefinition(Plan basic) {
    return new ServiceDefinition(this.spacePrefix + "1489291412183",
      "s3-service-broker", "Provides AWS S3 access", true,
      Collections.singletonList(basic));
  }
  private Plan buildBasicPlan() {
    Map<String, Object> metadata = Collections.singletonMap("costs",
      Collections.singletonMap("free", true));
    return new Plan(this.spacePrefix + "249722552510577", "basic",
      "Amazon S3 bucket with unlimited storage", metadata, true, true);
  }
}
```
- `> [!warning]` **service broker 的 service 与 plan 必须有一个对你部署到的整个 Cloud Foundry 实例全局唯一的 ID。** 所以这里**做了点体操：把 Cloud Foundry space（或至少用户名）作为前缀，加在那些稳定、静态的 ID 前面**。那两个数值是**预先生成的随机值**。**假定你每个 space 只部署一次该 broker（这是个合理的假设），服务目录就应该是唯一的。**
  **如果你想更新 service broker，使用稳定的 service ID 很有用；否则就用 UUID。**
- **一个 service broker 完全可以承载多个 service definition**（**AWS 目录里每个有意思的服务来一个**）。
- **目录配置这里为简洁硬编码在应用里**，但**没有理由不能放在外部配置里，比如配合 Spring Cloud Config Server**（参见 **分布式配置**）。

##### Managing Service Instances（p666）

**Example 14-8 `ServiceInstanceService` 接口（p666）**
```java
public interface ServiceInstanceService {
  CreateServiceInstanceResponse createServiceInstance(CreateServiceInstanceRequest r);
  UpdateServiceInstanceResponse updateServiceInstance(UpdateServiceInstanceRequest r);
  DeleteServiceInstanceResponse deleteServiceInstance(DeleteServiceInstanceRequest r);
  GetLastServiceOperationResponse getLastOperation(GetLastServiceOperationRequest r);
}
```
- **大多数方法相当直观，例外是 `GetLastServiceOperationRequest`。这个方法用于返回一个异步操作的状态。**
- **默认情况下 service broker 是同步的：调用 REST 端点，工作做完才返回。但并不总是这样** —— 想象一个**供给 Hadoop 集群或 Spark 集群**的 broker，或**在 delete 调用里试图拆除这样一个集群**的 broker。**这类工作所耗时间必然远超给 broker 设的任何合理超时。**
- 本例可以**直接返回「服务调用总是成功」—— 因为调用 AWS 并不昂贵。**

**Example 14-9 `ServiceInstance`（p666-667）** —— 一个 JPA 实体（Lombok `@Data` / `@NoArgsConstructor` / `@ToString` / `@EqualsAndHashCode`），字段 `id`、`serviceDefinitionId`、`planId`、`organizationGuid`、`spaceGuid`、`dashboardUrl`、`username`、`accessKeyId`、`secretAccessKey`；**带三个分别对应 create / delete / update request 的拷贝构造器**。

**Example 14-10（p668）**
```java
interface ServiceInstanceRepository extends JpaRepository<ServiceInstance, String> { }
```
- **创建新的服务实例时，需要用 AWS 提供的 Java SDK 来管理 IAM user 与 S3 bucket 的创建 —— 这是我们这个 broker 的肉（meat）。** 大部分逻辑在代码库里一个叫 **`S3Service`** 的自定义服务实现里，**书里不重印它的代码（是一大堆用 AWS Java SDK 写的乏味逻辑）**。**唯一值得理解的是 AWS Java SDK 需要授权，我们这样配置它**（Example 14-11）：

**Example 14-11 `S3Configuration`（p668-669）**
```java
@Configuration
class S3Configuration {
  @Bean AmazonS3Client amazonS3Client(BasicAWSCredentials credentials) {
    return new AmazonS3Client(credentials);
  }
  @Bean AmazonIdentityManagementClient identityManagementClient(
    BasicAWSCredentials awsCredentials) {
    return new AmazonIdentityManagementClient(awsCredentials);
  }
  @Bean BasicAWSCredentials awsCredentials(
    @Value("${aws.access-key-id}") String awsAccessKeyId,
    @Value("${aws.secret-access-key}") String awsSecretAccessKey) {
    return new BasicAWSCredentials(awsAccessKeyId, awsSecretAccessKey);
  }
  @Bean S3Service s3Service(AmazonIdentityManagementClient awsId, AmazonS3Client s3) {
    return new S3Service(awsId, s3);
  }
}
```
- **需要配置一个 AWS access token 与 AWS access secret** —— **在本书的持续集成环境里，这是作为环境变量提供的。**
- **S3 其实没什么要供给的 —— AWS 已经把 S3 预热好、跑着、随时可用。所以服务实例的大部分工作其实是创建一个 S3 user 并把它的身份持久化下来。**
- **后面把一个应用绑定到这个已供给的 S3 实例时，我们会回想起这些持久化信息并提供给 cloud controller，让它在运行中的应用的环境里暴露出来。这意味着所有被绑定的应用都会拿到相同的凭据。这也许是也许不是你想要的，但如果你信任开发这些应用的相关方，这是一种合理的做法**（Example 14-12）。

**Example 14-12 `DefaultServiceInstanceService`（p669-671）要点**
```java
@Override
public CreateServiceInstanceResponse createServiceInstance(
  CreateServiceInstanceRequest request) {
  if (!this.exists(request.getServiceInstanceId())) {
    ServiceInstance si = new ServiceInstance(request);
    S3User user = s3Service.createS3UserAndBucket(si.getId());
    si.setSecretAccessKey(user.getAccessKeySecret());
    si.setUsername(user.getUsername());
    si.setAccessKeyId(user.getAccessKeyId());
    this.instanceRepository.save(si);
  } else {
    this.error("could not create serviceInstance " + request.getServiceInstanceId());
  }
  return new CreateServiceInstanceResponse();
}
```
- `createServiceInstance` 里**真正的实质只有一行**：**通过我们的 `S3Service` 与 AWS API 交互，创建一个 S3 bucket 和一个有权访问该 bucket 的 `S3User`**；其余都是记账。
- `deleteServiceInstance`：**撤销创建** —— `s3Service.deleteBucket(si.getId(), si.getAccessKeyId(), si.getUsername())`，失败仅 `log.error`，然后仍从库里删除记录。
- `updateServiceInstance`：**对实际已供给的 S3 bucket 或 user 什么都不做，只是更新关于服务实例本身的那份持久化元数据**（先 delete 再 save 新的）。
- `getLastOperation`：直接返回 `new GetLastServiceOperationResponse().withOperationState(OperationState.SUCCEEDED)`（因为调 AWS 不昂贵）。
- 出错统一 `throw new ServiceBrokerException(msg)`。

> [!note] 绑定的本质（p671）
> **一个 backing service 的功能结果是：消费它所需的所有信息都作为环境变量被注入应用的容器。这个过程在 Cloud Foundry 里就叫「绑定到一个服务实例」。**
> **当应用被 staged 进容器并启动时，它就能找到服务实例连接信息的环境变量，然后用这些细节定位并连接到运行中服务的实例。**

##### Service Bindings（p672）

- **判断「某个功能该通过平台作为服务提供，还是在每个应用里各自实现」的分界线常令人困惑。有一条很好的经验法则：**
  > **如果你需要在所有应用里实现同样的功能，那这个功能就应该反过来通过平台作为一个服务来提供。**
- **云原生应用开发的目标是减少花在任何「不属于你应用业务逻辑核心」的开发上的时间。平台不只是一个在云里跑应用的运维工具 —— 它是一台机器，剥掉那些会把应用变成遗留系统的代码，转而把它们作为可替换的服务提供出来。**
  - 例：**架构里很多应用可能需要存文件的能力。提供一个能给应用连到 Amazon S3 bucket 的 service broker，每个应用就不必再花时间操心实现自定义代码来支持存文件。应用的开发者唯一要做的就是绑定到一个服务实例，然后开始存取文件。**
- 在 Spring Cloud Cloud Foundry Service Broker 里，这个功能由 **`ServiceInstanceBindingService`** 的实现提供（Example 14-13）：
```java
public interface ServiceInstanceBindingService {
  CreateServiceInstanceBindingResponse createServiceInstanceBinding(
     CreateServiceInstanceBindingRequest r);
  void deleteServiceInstanceBinding(DeleteServiceInstanceBindingRequest r);
}
```
**Example 14-14 / 14-15（p672-673）** —— 用另一个 JPA 实体 `ServiceInstanceBinding`（字段 `id`、`serviceInstanceId`、`syslogDrainUrl`、`appGuid`）与 `ServiceInstanceBindingRepository extends JpaRepository<ServiceInstanceBinding, String>` 记录绑定信息。

**Example 14-16 `DefaultServiceInstanceBindingService`（p673-675）**
```java
@Override
public CreateServiceInstanceBindingResponse createServiceInstanceBinding(
  CreateServiceInstanceBindingRequest request) {
  String bindingId = request.getBindingId();
  {
    ServiceInstanceBinding binding;
    if ((binding = this.bindingRepository.findOne(bindingId)) != null) {
      throw new ServiceInstanceBindingExistsException(
        binding.getServiceInstanceId(), binding.getId());
    }
  }
  ServiceInstance serviceInstance =
    this.instanceRepository.findOne(request.getServiceInstanceId());
  String username = serviceInstance.getUsername();
  String secretAccessKey = serviceInstance.getSecretAccessKey();
  String accessKeyId = serviceInstance.getAccessKeyId();
  Map<String, Object> credentials = new HashMap<>();
  credentials.put("bucket", username);
  credentials.put("accessKeyId", accessKeyId);
  credentials.put("accessKeySecret", secretAccessKey);
  Map<String, Object> resource = request.getBindResource();
  String appGuid = String.class.cast(
    resource.getOrDefault("app_guid", request.getAppGuid()));
  ServiceInstanceBinding binding = new ServiceInstanceBinding(bindingId,
    request.getServiceInstanceId(), null, appGuid);
  this.bindingRepository.save(binding);
  return new CreateServiceInstanceAppBindingResponse().withCredentials(credentials);
}
```
- 逻辑：**查出已存在的服务实例（在 `ServiceInstanceService` 实现里创建的）** → **返回一个 `Map<K,V>`，里面装对绑定应用有用的信息**。
- `> [!note]` **这个 map 的内容完全是任意的 —— 你想放什么就放什么。它会被转成消费方应用会去读的 JSON 结构。**
- `deleteServiceInstanceBinding`：找不到就抛 `ServiceInstanceBindingDoesNotExistException`，否则删除记录。

> [!warning] 重要提醒（p675 TIP）
> **一旦我们在 broker 上创建了一个 `ServiceInstanceBinding`，Cloud Controller 就成为该绑定的 system of record（记录系统）—— 这使得凭据变成一个不可变对象，只能通过重建绑定来改变。**

##### Securing the Service Broker（p676）

- **Cloud Controller 会期望 S3 service broker 的 API 用 HTTP basic authentication 保护。Cloud Controller 发给 S3 broker 的每个请求都会带一个 `Authentication` header，编码了 broker 必须校验的用户名与密码。**
- 本例用 Spring Security 实现 HTTP BASIC：**用 Spring Boot 自动配置属性 `security.user.name` 与 `security.user.password` 把用户名密码硬编码为 `admin`**；**当然可以用环境变量覆盖，如 `SECURITY_USER_PASSWORD`、`SECURITY_USER_NAME`**。
- 用的是一个**由用户内存表示支撑的 `AuthenticationManager`** —— 这是 classpath 上有 `spring-boot-starter-security` 的几乎全默认 Spring Boot 应用的默认行为。**更复杂的 broker 可能想要一个管理工具，让平台操作员管理存储在数据库里的 broker 设置。**

> [!warning] 安全是创建扩展平台的 service broker 时的重大考量（p676）
> **必须把对 broker API 的访问限制为「只与 Cloud Controller 通信」。由于 Cloud Controller 只支持 HTTP basic authentication，如果 broker 的 API 通过一个公开的主机或路由可达，那就是一个重大的安全漏洞 —— 可能暴露平台所管理的底层基础设施的内部。**

##### Deployment（p677）

##### Releasing with BOSH（p678）

- **BOSH（BOSH outer shell）** 是一个**用于管理部署的发布工程工具**。它可以用各种 **CPI（Cloud Provider Interface）** 与 IaaS 平台通信：**AWS、Google Compute Engine、OpenStack、vSphere、Microsoft Azure**。
  - **CPI 是 BOSH 架构里一个可执行的组件，用作与 IaaS 供应商暴露的 API 通信的翻译层。它把 IaaS 的专有 API 翻译成 BOSH 用来描述复杂部署的通用领域语言。**
- **BOSH 管理 IaaS 平台上的虚拟资源，并确保实际的系统状态符合被描述的状态。** 这正是**它与 Puppet 或 Chef 这类支持 converged infrastructure 的配置管理工具的不同之处**：**后者试图拿已有的节点并把它们修改到符合规定状态；而 BOSH 支持 immutable infrastructure —— 它每次都从虚拟机镜像往上、从零重建整个世界。**
- 核心概念：
  - **Release**：**需要包含源文件、配置文件、安装脚本等 —— 简而言之，可复现地发布某个组件所需的一切。** 一个 Apache Zookeeper release 可能含 Zookeeper 源码、配置默认值、初始化脚本。
  - **Deployment manifest**：**参数化 BOSH release —— 描述需要多少节点、要传给节点上每个资源的配置属性等等。**（集成测试环境 2 个 Zookeeper 节点、生产环境几十个，就靠 manifest 区分。）
  - **Stemcell**：**基础操作系统镜像，BOSH 会在它之上分层堆叠其它一切。** 官方 BOSH 站点维护了众多 stemcell。
- **BOSH 非常适合管理复杂系统的部署。若有变化，改 deployment manifest、创建新 release、然后告诉 BOSH director 有新 release —— 它会按该 release 重新部署整个世界。**

> [!question] 为什么不用 Cloud Foundry 本身来部署这个 broker，而要用 BOSH 发布？（p679）
> **简短答案：取决于你打算用自定义 broker 管理什么样的虚拟化计算资源。**
> - 我们的 broker **通过 REST API 直接与 AWS IaaS 通信**；**它不负责自己拉起一个 S3 实例，只负责跟它对话。**
> - **如果 broker 只需要与单个 IaaS 编排，用该 IaaS 的基于 HTTP 的 API 来管理其资源是完全可以的** —— 这正是我们这个 Amazon S3 broker 的做法，**所以我们不需要创建 BOSH release**。
> - **用 BOSH 的好处在于：它是用来管理「需要与 Cloud Foundry 发行版所跑的那一层 IaaS 编排」的 service broker release 的工具。**
> - **把 broker 打进 BOSH release 的常见理由，是那些需要管理「由大型分布式系统构成的服务实例」的 broker** —— **这类 broker 需要对在 IaaS 层供给的存储设备与网络资源有更细粒度的控制。**
> - **对我们的 S3 broker，因为不需要与 IaaS 层通信，所以可以把它当作一个普通的应用部署、用 Cloud Foundry 的 Cloud Controller API 来运营。**

##### Releasing with Cloud Foundry（p680）

- 前提：**broker 需要一个 MySQL 实例绑定为 `s3-service-broker-db`**。用 PCFDev 或 PWS 的话有 **Pivotal 管理的 `p-mysql`**；**PWS 上与 PCFDev 上的 plan 规格不同**；写作时 PWS 上还有一个叫 **ClearDB** 的 MySQL 服务。
```bash
cf create-service p-mysql 100mb s3-service-broker-db
```
**Example 14-18 `manifest.yml`（p680-681）**
```yaml
---
applications:
- name: s3-service-broker
  path: ./target/s3-service-broker.jar
  buildpack: https://github.com/cloudfoundry/java-buildpack.git
  memory: 1024M
  instances: 1
  timeout: 180
  host: s3-service-broker-${random-word}
  env:
    SPRING_PROFILES_ACTIVE: cloud
    AWS_ACCESS_KEY_ID: replace
    AWS_SECRET_ACCESS_KEY: replace
  services:
    - s3-service-broker-db
```
- **`${random-word}` token 让 Cloud Foundry 生成一串随机词以避免 URI 冲突** —— **在像 PWS 这样的多租户环境里特别有用。**
- **不想把 AWS 凭据硬编码进 `manifest.yml`（我们不怪你！）的话**：**`cf push` 时告诉 CF 不要启动 broker，手动设置环境变量，再启动应用**（Example 14-19）：
```bash
cf push --no-start
cf set-env s3-service-broker AWS_ACCESS_KEY_ID yourvalue
cf set-env s3-service-broker AWS_SECRET_ACCESS_KEY yourvalue
cf start s3-service-broker
```

##### Registering the Amazon S3 Service Broker（p682）

```bash
➜ cf apps
name              requested state   instances memory  disk  urls
s3-service-broker started           1/1       512M    1G    s3-serv..cfapps.io

cf create-service-broker s3-broker admin admin \
 http://s3-service-broker-speckled-swallow.cfapps.io --space-scoped
```
- **默认用户名 `admin`、密码 `admin`。**
- **另一个考量是服务的可见性**：**部署到 PWS 这种你大概没有管理员权限的多租户环境时，你的 broker 只会对同一 space 里的其它应用可见 —— 通过在 `cf create-service-broker` 调用上追加 `--space-scoped` 来声明这一点。用 PCFDev 则不必。**
```
➜ cf marketplace
service           plans   description
...
s3-service-broker basic   Provides AWS S3 access
...
```
> [!tip] 清理 broker 的两个救命命令（p683）
> 有了 broker 后你可能最终会有一团结要解（想删掉它时）。**先试 `cf delete-service-broker`；若失败，有两个非常有用的命令：**
> - **`cf purge-service-offering`** —— 在你已经没有 broker 帮你做这事时，**递归删除给定服务（或给定服务的某个 plan）的所有实例**
> - **`cf purge-service-instance`** —— **强制删除给定服务的一个实例**

##### Creating Amazon S3 Service Instances（p684）
```bash
$ cf create-service amazon-s3 s3-basic s3-service
Creating service instance s3-service in org pcfdev-org / space pcfdev-space as admin
OK
```
- **如果我们在 `s3-broker` 应用上设的 AWS 凭据是正确的，这条命令会成功。若命令无错完成，就意味着在 AWS 账号上创建了一个新的 Amazon S3 bucket 与对应的 IAM user。**
- `> [!note]` **此处语料里服务名写的是 `amazon-s3` / plan `s3-basic`，而前面 `cf marketplace` 里显示的服务名是 `s3-service-broker`、plan 是 `basic`（见 Example 14-22 与 Example 14-25 的 `cf create-service s3-service-broker basic s3-service`）。原文前后不一致，如实标注。**
- 创建失败的话：**是因为提供的 AWS 凭据无效** —— **确保该用户挂了正确的资源策略，以便管理 IAM 用户与 Amazon S3 bucket**（在 AWS Console 用 Identity and Access Management 工具配置策略）。

##### Consuming Service Instances（p685）

- **扩展平台增加新服务时，也应该关注给开发者提供一种在云原生应用里消费这些服务的简单方式。平台工程的很大一块是构建服务，但让这些服务尽可能容易消费同样重要。为此我们需要考虑消费我们新服务的工作负载的不同应用运行时。**
- **写客户端库消费新服务时适用同一条经验法则。对大多数集成服务实例的场景，都会有现成的客户端库或 SDK 可用** —— 消费我们的 Amazon S3 服务实例就是用 **AWS Java SDK** 与 S3 的存储 API 交互。
- `> [!tip]` **开发 JVM 应用来使用 Cloud Foundry 上的自定义服务时，平台工程师应该对「应用开发者如何消费这些服务」采取一种有主张（opinionated）的立场。做有主张的平台工程师还有个额外好处：你免去了架构评审委员会去巡查应用源码以判定合规程度。我们可以通过「对应用框架如何与平台集成持明确主张」来自动化大部分合规性工作。**
  **用 Spring Boot，我们可以像应用框架开发者一样采取同样有主张的做法：提供 Spring Boot starter 项目，自动消费我们通过扩展 Cloud Foundry 提供的服务实例。Spring Boot 的自动配置在这里是理想之选 —— 我们知道 Spring Boot 应用都需要跟我们的 S3 bucket 对话，所以可以把该集成的核心活动部件在一个自动配置里描述一次，然后到处复用。**

**Example 14-24 `S3AutoConfiguration`（p686-687）**
```java
@Configuration
@EnableConfigurationProperties(AmazonProperties.class)
public class S3AutoConfiguration {
  @Bean
  @ConditionalOnMissingBean(AmazonS3.class)
  @ConditionalOnClass(AmazonS3.class)
  public AmazonS3 amazonS3(AmazonProperties awsProps) {
    String rootAwsAccessKeyId = awsProps.getAws().getAccessKeyId();
    String rootAwsAccessKeySecret = awsProps.getAws().getAccessKeySecret();
    AWSCredentials credentials =
      new BasicAWSCredentials(rootAwsAccessKeyId, rootAwsAccessKeySecret);
    AWSSecurityTokenService stsClient = new AWSSecurityTokenServiceClient(credentials);
    AWSCredentialsProvider credentialsProvider =
      new STSSessionCredentialsProvider(stsClient);
    return AmazonS3ClientBuilder.standard().withRegion(Regions.US_EAST_1)
      .withCredentials(credentialsProvider).build();
  }
}
```
- `> [!note]` **`AmazonS3` 依赖一个叫 `BasicSessionCredentials` 的类型，它又需要一个 `Credentials` 对象的值 —— 只要你指定正确的属性（`amazon.aws.access-key-id` 与 `amazon.aws.access-key-secret`），这一切都会为你配置好（**用 AWS 的 secure token services 设施来缩小某个 token 的作用域**）。**
- **`@ConditionalOnMissingBean(AmazonS3.class)`** → **当且仅当应用上下文里没有同类型的既有 bean 时，才提供这个 bean。**
- **消费方应用只需要把这个自动配置加进 classpath，并为两个属性提供值。**

##### An S3 Client Application（p688）

```bash
cf create-service s3-service-broker basic s3-service
cf push
```
- 这个 REST 服务有两个端点：**`s3resources`（HTTP GET）** 与 **`s3resources/{name}`（HTTP POST，multipart 文件上传）**。**上传一个文件，然后检查它是否存在。**

**Example 14-26 `S3RestController`（p688-690）核心**
```java
@PutMapping("/resources/{name}")
ResponseEntity<?> upload(@PathVariable String name, @RequestParam MultipartFile file) {
  if (!file.isEmpty()) {
    ObjectMetadata objectMetadata = new ObjectMetadata();
    objectMetadata.setContentType(file.getContentType());
    PutObjectRequest request = new PutObjectRequest(this.defaultBucket, name,
      file.getInputStream(), objectMetadata)
      .withCannedAcl(CannedAccessControlList.PublicRead);
    PutObjectResult objectResult = this.amazonS3Client.putObject(request);
    URI location = URI.create(urlFor(this.defaultBucket, name));
    return ResponseEntity.created(location).build();
  }
  return ResponseEntity.badRequest().build();
}
@GetMapping("/resources")
List<Resource<S3ObjectSummary>> list() {
  ObjectListing listing = this.amazonS3Client.listObjects(
    new ListObjectsRequest().withBucketName(this.defaultBucket));
  return listing.getObjectSummaries().stream().map(this::from).collect(Collectors.toList());
}
private String urlFor(String bucket, String file) {
  return String.format("https://s3.amazonaws.com/%s/%s", bucket, file);
}
```
- 列表端点**用 Spring HATEOAS 的 `Resource<S3ObjectSummary>` + `Link ... withRel("location")` 为每个对象附上位置链接**（呼应第 6 章 Hypermedia）。

**Example 14-27 双 profile 配置（p690）**
```yaml
spring.profiles.active: development
spring:
  http:
    multipart:
      file-size-threshold: 10MB
      max-file-size: 10MB
      max-request-size: 10MB
server:
  port: 8081
---
spring:
  profiles: cloud
  application:
    name: ${vcap.application.name:s3-sample}
amazon:
  aws:
    access-key-id: ${vcap.services.s3-service.credentials.accessKeyId}
    access-key-secret: ${vcap.services.s3-service.credentials.accessKeySecret}
  s3:
    default-bucket: ${vcap.services.s3-service.credentials.bucket:bucket}
---
spring:
  profiles: development
  application:
    name: s3-sample-app
amazon:
  aws:
    access-key-id: replace
    access-key-secret: replace
```
- **关键机制**：**Backing service 的凭据以一个 JSON 结构存放在环境变量 `VCAP_SERVICES` 里。Spring Boot 把这个 JSON 结构拍平（flatten）成 Spring `Environment` 里以 `vcap.services.service-id` 开头的 key，其中 service-id 是绑定到应用的服务的逻辑名。**
- 本例中我们创建了一个叫 **`s3-service`** 的 S3 服务实例，于是配置里**解引用已供给的 access secret 与 key，以及已供给的 bucket 信息**，来配置 `AmazonS3` 客户端。

##### Seeing It All Come Together（p691）
```bash
curl -v -F file=@/path/to/an/img.png http://s3-sa...cfapps.ios3resources/test
curl -v http://s3-sample-app-...cfapps.ios3resources
```
（语料中 URL 的斜杠被抽取丢失，实际形如 `...cfapps.io/s3/resources/test` 与 `...cfapps.io/s3/resources`。）

##### Summary（p692）

- **本章看了 service broker —— Cloud Foundry 平台的一个基础组成部分。Service broker 为服务供给与消费提供了统一的接口，并简化了运维的工作。Spring Boot 的自动配置在这里是个很好的补充：它为应用开发者提供了一种无摩擦的方式来接入已供给的服务。**
- **Service broker 与自动配置两者最重要的方面都是：它们为一致性（consistency）而优化，而一致性反过来提升速度（velocity）。**
- **Service broker 范式诞生于 Cloud Foundry，但已被其它平台采纳。Open Service Broker API 是一个旨在孵化「跨云产品标准化服务交付」的计划，把 service broker 带到其它云产品上**，参与者包括 **Google、Red Hat、IBM** 等厂商。

---

### Chapter 15. Continuous Delivery（p693）

> [!abstract] 本章动机
> 本书聚焦构建生产级软件 —— 我们非常关心**可交付（shippable）的软件**。也大量讨论了 Cloud Foundry：**引 Andrew Clay Shafer 的话，Cloud Foundry 是 “weaponized infrastructure”（武器化的基础设施），或者说开发者就绪的基础设施，为部署与运行应用而优化。**
> 本章看**采用 Cloud Foundry 与微服务架构的组织层面动机**，并看 **Continuous Delivery（持续交付）的实践**，以及支持持续交付流水线的技术 **Concourse** 的应用。

#### Beyond Continuous Integration（p694）

- **Spring Boot 让搭起生产级服务变得轻而易举，降低了拿到可工作软件的认知（与实际）投入，让组织更快拿到结果。许多组织（谢天谢地）也在用 CI 给开发者关于代码与测试的更快反馈。**
- **但如果供给硬件、部署基础设施要花几天、几周、几个月和无数的 ITIL 工单，那么 CI、Spring Boot、测试驱动开发、敏捷方法论又有什么用？** **如果从概念到生产的工作流在后续任何一个阶段（测试、运维等）被卡住，那么对「写代码这件事」的任何优化又有什么用？**
- **没有人构建微服务是为了把它们手工部署到「跑在按 ITIL 申请的硬件与基础设施上的、收敛过的 WebSphere 实例」上。这充其量是 SOA（面向服务架构），不是微服务。微服务支撑敏捷性。它们是一个价值流（value stream）的一部分，价值流里的每一步都在为交付软件做贡献。你不能一边拥抱微服务一边无视这个更大的语境。**

> [!quote] “IT delivers software faster than we can dream up changes!” —— no businessperson, ever

- **多数组织的价值流长这样**：**业务有个想法 → 让产品管理、用户体验与 IT 去做 → 在（但愿不太遥远的）将来某个时刻，它显现在客户手上。客户是赞助这项工作的任何人：可能是内部用户，也可能是外部付费客户。在客户手上的软件应当代表对你的业务或组织的价值。**
- **业务自然希望我们能把价值流里的一切都精简、加速，但 IT 的传统姿态是：如果我们走得太快，就会引入错误。这暗示着流程的大部分 —— 交付流水线 —— 是手工的，而这就是问题的本质。**

> [!question] 自检：你的交付流水线是手工的吗？（p694-695）
> - 有成群的人**逐个筛代码、乏味地检查错误**吗？
> - 部署需要**人工的、文档驱动的**对生产环境的增量变更吗？
> - **部署很罕见**吗 —— 一个月一次、三个月一次、半年一次？
> - **想到部署日人们就充满恐惧**吗？
> - 部署需要**人们登录到 bridge lines** 吗？
> - 是否**搭了作战室（war rooms）**，每个队友及其表亲都要call in？
> **以上任何一条为真，都是一个失能的组织与一条损坏的交付流水线的症状。**

- **Continuous Delivery 提供了一条更好的前进道路。作为一个追求，它不新鲜；想法很简单：尽可能自动化价值流里的一切。特别是：自动化代码提交之后的一切，使得从提交到生产的路径无需人工干预即可重复。有些组织已经这样做了（或非常接近）几十年。**
- **今天实践的持续交付大量借鉴了精益制造（Lean manufacturing）的思想：确保高质量产品的快速交付，聚焦消除浪费与降低成本。它带来成本与资源的节省、更高质量的产品、以及更快的上市时间。**
- **看似悖论，但把乏味的手工流程从过程中移除，反而能减少缺陷、提高质量。像软件部署这样的事情技术性很强，却又是劳动密集、乏味（无聊！）的工作 —— 这是最阴险的组合；人类天生就不是干这个的。错误与不一致必然冒出来。自动化 —— 自动化一切 —— 根除流程中的错误。**
- **结果是：交付过程对 staging 与生产是一样的。如果流程里有错误，可以在 staging 里解决，省得组织去生产环境里 debug。**
- **以软件形式存在的自动化是一个可版本化的制品，能帮助集中并socialize 部署的工作方式。不再需要「部署专家」—— 任何人都能从版本控制里拿到代码并运行软件，可靠地构建出一个版本的应用。**
- **随着交付速度上升，修复缺陷的成本下降，因为完全可以设想很快就能发一个新版本。速度降低了变更的成本风险，这使得尝试变更更容易。而变更是企业存活的方式。**
- **做得对的话，软件交付应该简单到：从版本控制里挑一个软件版本，然后按下一个大大的绿色「Deploy!」按钮。有些组织更进一步，砍掉「Deploy!」按钮，实践 Continuous Deployment —— 从一次成功的 git push 直达生产（假定所有质量门禁都通过了）。**

##### John Allspaw at Flickr and then Etsy（p697）

- **John Allspaw 帮助 Flickr（后来是 Etsy）拥抱持续交付，并交付一个庞大的单体应用。Etsy 的故事（Network World 上的一篇文章）在过去十年启发了很多组织。**
- **在 SaaS 模型里，不存在「软件的上一版本」。刷新浏览器你就拿到了最新安装的代码。多数组织使用分支的方式 —— 为了处理收缩包装并交付出去的软件里的回归或缺陷 —— 不再适用。**
- **在 Etsy，所有变更都在 master 上发布。如果有需要引入代码库的特性，它们活在 feature flags（特性开关）后面。** 这些开关**让 Etsy 能把特性部署给一定比例的受众**；**这些特性可以活在代码库里、收集信息、活在实际请求的 hot path 里，生产环境因此能监控系统负载。这些信息为容量规划与架构讨论提供依据。等业务宣布一个特性并「发布」它时，那已是反高潮 —— 服务已经开心地跑了数周或数月了。如果真出了岔子，只要用 feature flag 关掉该特性，向前滚（rolling forward）。**
- **Etsy 很快学会了自动化把代码推进生产，在软件与组织本身里内建安全措施来支撑持续交付。他们的目标不是「一天部署很多次」，而是「频繁且安全地部署到生产」。**

> [!quote] “You can’t deploy ten times a day if you go down ten times a day.” —— John Allspaw

##### Adrian Cockroft at Netflix（p698）

- **Adrian Cockroft 从 2009 年起帮助 Netflix 从一个单体的数据库与应用架构走向云原生架构。Netflix 微服务探索中产生的众多洞见之一，是「迭代速度比效率更有价值」这一观念。**
- **一个组织能走多快，比某个服务是否比它能达到的更慢更重要，因为速度帮助保持竞争领先。它控制着赛场。**

> [!quote] Adrian Cockroft（引自 Scale 的访谈）
> “There’s a limit on how big a team you can have to be agile. The limit is probably defined by whatever Etsy is currently doing, because they’re the best people at running a very, very agile monolithic app. It’s an amazing feat, but most people are saying, It’s amazing, but it’s easier to just do things in smaller chunks. **It’s less efficient, but I care more about speed than efficiency.**”

- **速度是一种差异化因素。你能多快迭代？**

##### Continuous Delivery at Amazon（p699）

- **Rob Brigham 在 2015 AWS re:Invent 的演讲 “DevOps at Amazon: a Look at Our Tools and Processes” 里讲了 Amazon 从单体应用转向微服务的故事。**
- **Brigham 解释说，对 Amazon 而言，DevOps 就是任何能减少「在软件交付生命周期中空转（idle）的时间」的效率提升。**
- **Amazon 的交付生命周期分成两边：开发者与客户。要把特性从开发者送到客户，每个变更都要经过 build、test、release 阶段。一旦一次构建被发布，开发者就能监控客户如何与新特性交互。这个反馈回路是必不可少的，因为它给开发者提供洞察，以决定下一步要做什么。**
- **反馈回路让 Amazon 的开发者少猜一些、交付更多客户喜欢用的有价值特性。Amazon 的实践是尽可能快地完成一次反馈回路。**
- **Amazon 的持续交付起源于加快开发者花在 build、test 或 release 代码上的时间 —— 因为这些工作在客户眼里是不可见的。通过最小化花在交付阶段的时间，持续交付减少了让一个变更对客户可见所需的时间。**

#### The Pipeline（p700）

- **谈到持续交付，我们谈的是一个把软件交付到生产环境的自动化过程 —— 一条流水线（pipeline）。流水线广义上指软件从持续集成一直到生产必须走的那段旅程。我们听过另一种说法：“code to cash”（从代码到现金）。**
- **这个自动化过程叫交付流水线。流水线让向客户交付价值的每个方面都透明；业务与 IT 能就工作在价值流中进展到哪一步进行连贯的讨论。它充当所有变更 —— hot fixes、新特性、回归 —— 都必须通过的单一漏斗。开发者与运维都能喂进这个漏斗。**
- `> [!warning]` **任何人都不得绕过（subvert）流水线！如果流水线不能满足所有相关方的需求，那它就无法被信任，因此必须演进。**
- **流水线是一个单一可见的东西，进行中的工作的反馈对所有相关方可见，这样任何错误都能被早早解决。**
- **每条流水线都有一组基本步骤：拿到源码里的一个变更，安全地构建并测试它（就像传统持续集成里做的那样），然后才部署到生产。流水线中的步骤应该被描述在一个本身受版本控制的制品里 —— 这个制品可能是更多的软件、脚本或配置。**
- **持续集成有价值，因为它迫使团队让软件在「除了他们自己机器之外」的某个地方工作。如果跑代码时有任何磕绊，那些差异必须被捕获并加进受版本控制的、自动化的部署里。一个新团队在迭代 #0 就应该做的第一件事，是搭建持续交付流水线。**
- **在持续交付里，软件的变更 —— 通常是向 Git 这类版本控制系统里代码的 master 分支的提交 —— 被 funnel 通过流水线。版本控制系统应该拥有复现该应用及其环境所需的一切。除了生产数据之外的一切都应活在版本控制里，甚至包括流水线定义本身。**
  - 对一个跑在 Cloud Foundry 上的现代 Spring 应用，这可能意味着：**Maven 或 Gradle 构建、Cloud Foundry `manifest.yml`、以及 Spring Cloud Config Server 里任何配置的修订版本。**
- **大多数交付流水线会执行以下步骤，可能还有更多：build and unit tests、integration、release、deployment。**

| 阶段 | 说明 |
|---|---|
| **Build and unit test** | 软件被打包或编译成后续所有步骤都能用的形式。**重要的是：过了这一步之后，基本不再需要源码（也许代码质量分析除外）。应用从一个环境移到另一个环境时，应该使用同一个二进制或同一份打包。这里像 JFrog Artifactory 这样的制品仓库可用于存放成功的产物。** |
| **Integration** | 上一步的制品被部署到一个**类生产环境**然后被运行（exercised）。**Cloud Foundry 让描述并部署从一份简洁 .yml manifest 派生出的、可复现的相同环境变得轻而易举。** 这里的测试可能更详尽、测试端到端行为，**也可能在冒烟测试里验证服务依赖的状态**。**冒烟测试是一种旨在确保应用最重要的功能可用的软件测试。** **人类也很可能想做探索性测试。通过这一步后，软件进入 release 阶段。** |
| **Release** | 一个制品被**打上「可发布」的标记。它不一定要被发布，可能只是在制品仓库里积灰。重要的是：它可以被有信心地部署到生产。若它被自动部署，那就是 Continuous Deployment；若不自动交付，那就是 Continuous Delivery。** |
| **Deployment** | 可发布的软件被**提升（promoted）到生产环境**。在线 SaaS 应用追求**零停机部署**很常见，方法是 **blue-green deploys（蓝绿部署）** 等模式。 |

#### Testing（p702）

> [!quote] “Cease dependence on inspection to achieve quality. Eliminate the need for massive inspection by building quality into the product in the first place.” —— W. Edwards Deming, “14 Points for Total Quality Management”

- **走得快只有安全才有趣。没有人会信任这样的计划：「我们要走得更快，并放弃所有质量控制！速度！但没质量！whatever！」**
- **当一个变更穿过流水线时，它必须通过逐级更详尽（也更慢）的质量门禁。如果在任何一点一个变更弄坏了流水线、使构建失败，那么恢复构建必须是相关团队的最高优先级。在构建恢复健康之前，不允许任何新变更进入流水线。**
- **丰田坚持：任何生产缺陷都应该让生产线停下来，直到缺陷被修复。我们也必须停下生产线（stop the line）。**
- **持续交付以「使用测试作为质量控制门禁」为前提。第 4 章详细讨论过测试在 Spring 应用里的应用（参见 [[Spring Boot]] 测试切片等）。大致要考虑四类测试；如果转向持续交付，你应该尽量利用其中尽可能多的种类。Brian Marick 的“testing quadrants”（图 15-1）阐明了测试的维度。**

> [!info] 建议复习原书图表：第 703 页 - 图 15-1
> Brian Marick 的测试象限（testing quadrants）。核心结论：**测试不是一个维度，而是「面向业务 vs 面向技术」×「支持编程 vs 评判产品」的四个象限；持续交付要求你在这四个象限里都尽可能铺开门禁。**

#### Continuous Delivery for Microservices（p704）

- **软件设计中最重要的考量之一是模块化（modularity）。** 从机械意义上看，系统组件被设计成模块，**在发生机械故障时可以更换**。例如汽车引擎里，**一个火花塞坏了不需要换掉整个引擎**。
- **但在软件里，一个小小的改动之后整个应用被替换掉却很常见。** 因此我们应该庆幸自己是在造软件而不是汽车 —— **今天一些最有价值的公司是用比特与字节、而不是塑料与金属创造出来的。然而尽管有这些进步，仍有汽车公司发布汽车比发布自家软件还快。**
- **为什么给汽车换备胎比改软件应用的一个模块更容易？**
- **模块化还能给开发者一张地图来推理应用的功能。通过可视化并映射出应用源码所编排的复杂流程，开发者与架构师都能更容易地看清该在哪里以外科手术般的精度做修改。**
- **应用的源码是一个不断演进的、由互连的比特与字节构成的系统 —— 一个接一个变更。但随着系统源码的扩张或收缩，小的变更却要求我们构建并部署整个应用。为了在生产环境里做一个小小的代码改动，我们被迫把其它所有我们没改的东西也一起部署。**

> [!tip] 公交比喻（p704-705）
> **在一条共享的部署流水线上把变更发到生产，就像买了一张开往「Production City」的单程公交票。在大城市坐公交是开自己车之外的低成本选择。问题在于，你无法确切选择什么时候被接走。当你只有一条部署流水线时，也是如此。**
> **如果不是等下一班公交，而是你准备好出发时就能召唤公交车呢？这不是新主意！事实上，正是这个主意改变了我们用技术按需出行的方式。那如果我们把这个主意应用到「把变更发到生产」上呢？**
> **持续交付就像用一个按需的网约车服务，按需把你的变更发到生产。**
> **当团队共享一条部署流水线时，他们被迫围绕一个他们几乎无法控制的排期做计划。因此创新被扼杀 —— 人们必须等下一班车才能得到关于自己变更的任何反馈。**
> **微服务的结果是：推送变更到生产的通路越来越多。**

#### Tools（p706）

- 有多种工具可帮助持续交付。**像 Jenkins 这样的工具仍被广泛使用于云上部署。云计算时代虽然出现了几个发布管理的新进入者，许多人还是会觉得用自己熟悉的工具更舒服。较新的工具往往针对软件交付生命周期的不同阶段。本章用 Concourse 来探索云原生持续交付。**

#### Concourse（p707）

- **Concourse 是一个为云原生时代而生（born ready）的工具。该工具链由 Pivotal 创建。它是一个持续集成工具，允许你用 Docker 容器组合简单或复杂的部署流水线。**
- **Concourse 与 Jenkins 或 Travis 这类工具在两点上不同：containers（容器）与 pipelines（流水线）。**

##### Containers（p708）

- **Docker 革新了我们思考在云里打包与分发应用的方式。Docker 起初是一个开源的打包工具，让你把应用的执行环境描述并构建为一个 Linux 容器。描述 Linux 容器最好的方式是：它以为自己是一台虚拟机，实际上它只是一个共享 Linux 内核的文件系统。**
- **Cloud Foundry 很大程度上用 buildpacks 把容器抽象掉了 —— buildpack 会智能地把你的部署制品 stage 进一个容器，而你无需描述执行环境。虽然 Cloud Foundry 用其自己的开源容器管理工具，Concourse 则允许你用 Docker 容器组合流水线。**
- **Docker 是「在可组合的部署流水线里跑任务」的理想选择。Concourse 允许你把短暂的 build、test 与 deployment 环境创建为一条将在 Docker 容器内执行的任务流水线。**

##### Continuously Delivering Microservices（p709）

- 本章要建**两条持续交付流水线**，用这些步骤把代码从源码搬到生产。**交付流水线的一个主要部分是测试**，因此**会复用第 4 章的代码示例**，用 Concourse 构建、测试并部署 Spring Boot 微服务。
- 第 4 章有两个微服务：**Account Microservice 与 User Microservice**（图 15-2：**account 微服务依赖 user 微服务**）。
- **构建微服务的好处是团队能独立地把特性部署到生产。没有共享的部署流水线是这种架构的一大好处。但这伴随着一个代价：责任（responsibility）。团队必须确保他们的消费者不会被破坏。这正是持续集成的主题。有了持续集成，我们希望在把任何变更推到生产之前，尽早且频繁地测试我们的微服务。**
- **一个破坏性变更可以是灾难性的（在出现数据不一致的情况下），也可以是一个不破坏主要功能的轻微缺陷。每个微服务的消费者都需要能够断言自己对所依赖服务的期望。我们要设计一条执行持续集成的持续交付流水线，以确保消费者与生产者之间的期望在破坏性变更进入生产之前保持完好。**
> [!note] p709 末尾有一小段字符乱序的抽取残留（`i i ) i d f h d ' b k j f i li E h`），不影响本节结论的把握。

##### Installing Concourse（p711）

- **安装 Concourse 有多种方式；最快上手的方式是用 Vagrant。最新的安装说明在 Concourse 文档里。**
- **Concourse 有一个 CLI 工具叫 `fly`，以及一个用于可视化流水线状态的 web 界面。**
```bash
fly -t lite login -c http://192.168.100.4:8080
```
**Example 15-1 创建流水线**
```bash
fly -t lite set-pipeline -p account-microservice -c pipeline.yml \
 -l .pipeline-config.yml
```
**Table 15-1. set-pipeline 参数**

| Flag | 参数 | 描述 |
|---|---|---|
| `-p` | `account-microservice` | 你想创建的 Concourse 流水线的名字 |
| `-c` | `pipeline.yml` | 描述新 Concourse 流水线的 YAML 文件路径 |
| `-l` | `.pipeline-config.yml` | **包含 secrets 的 YAML 文件路径**，这些 secrets 将作为新流水线的参数 |

**Example 15-2 销毁流水线**
```bash
fly -t lite destroy-pipeline -p account-microservice
```
- **`> [!note]` 流水线是不可变的（immutable），这意味着随时销毁并重建它们完全没问题。**

##### Basic Pipeline Design（p713）

- **持续交付流水线的基本设计会包含 build、test 与 deploy 三个阶段**（图 15-3：Account Microservice 的流水线）。
- **Concourse 有三个原语用来构建流水线**（Table 15-2）：

| 类型 | 功能 |
|---|---|
| **Resource** | 一个 task 的输入或输出 |
| **Task** | **Tasks 属于一个 job，在 Docker 容器内从 resources 构建出 outputs** |
| **Job** | **Jobs 把一组 tasks 归拢在一起，是流水线最大的构建块** |

- `> [!note]` **图 15-3 里这条流水线没有 integration 阶段 —— account 微服务还没有任何消费者，但它依赖 user 服务。因此我们先设计一条只有 build、test 与 release 阶段的简单流水线。**

**Table 15-3. Concourse jobs for the account microservice（p713-714）**

| Job | Inputs | Outputs | 描述 |
|---|---|---|---|
| **Build** | Current Version, Git Source | Release Artifact, Increments Version | **build job 会 clone 并构建 account 微服务的源码，如果单元测试通过，就准备一个新的带版本号的发布制品** |
| **Release** | Incremented Version, Git Source, Release Artifact | Cloud Foundry Deployment | **Release job 拿发布制品并把新版本部署到 Cloud Foundry** |

- 图 15-4 是 account 微服务源码目录（作为 `set-pipeline` 命令输入的文件）；接下来是 `pipeline.yml`（Concourse 流水线定义）。

##### pipeline.yml：resources 定义（p715-716）

> [!note] Example 15-3 的 `---` 之后先是 `resource_types`，再是 `resources`；`resource_types` 用来引入第三方自定义资源类型（这里是 `maven-resource`）。

```yaml
# Concourse pipeline definition for the account service.
---
resource_types:
- name: maven-resource
  type: docker-image
  source:
    repository: patrickcrocker/maven-resource
    tag: latest
resources:
- name: account-microservice
  type: git
  source:
    uri:
    branch: master
    paths:
    - ./continuous-delivery-basics/account-parent/cd-account-microservice
- name: snapshot
  type: maven-resource
  source:
    url:
    artifact: cnj:cd-account-microservice:jar
    username:
    password:
- name: version
  type: semver
  source:
    driver: git
    initial_version: 1.0.0-RC.0
    uri:
    branch: version
    file: account-microservice
    private_key:
- name: cf-deploy-release
  type: cf
  source:
    api:
    username:
    password:
    organization:
    space:
    skip_cert_check: false
- name: pipeline-tasks
  type: git
  source:
    uri: https://github.com/Pivotal-Field-Engineering/pipeline-tasks
    branch: master
```

| Resource | type | 作用 |
|---|---|---|
| `account-microservice` | `git` | 微服务源码；用 `paths:` 只监听 monorepo 中该子目录的变更 |
| `snapshot` | `maven-resource` | 版本化 Maven 制品（GAV：`cnj:cd-account-microservice:jar`）的上传目标 |
| `version` | `semver` | 语义化版本号；`driver: git` 表示把版本号存回 Git 的一个 `version` 分支上的文件里 |
| `cf-deploy-release` | `cf` | 部署到 Cloud Foundry 的目标（api/org/space/凭据） |
| `pipeline-tasks` | `git` | 复用 Pivotal Field Engineering 的通用任务脚本（生成 `manifest.yml` 等） |

> [!warning] 原文抽取瑕疵：Example 15-3 中所有形如 `{ {repository} }` 的占位符（花括号参数）在抽取时丢失，上面留空。原文说明「花括号表示可用 `fly set-pipeline` 注入的参数和密钥」。

##### pipeline.yml：jobs 与 task 定义（p716-717）

```yaml
jobs:
- name: build
  max_in_flight: 1
  plan:
  - get: account-microservice
    trigger: true
  - task: unit
    file: account-microservice/concourse/unit/unit.yml
  - get: version
    params: { pre: RC }
  - put: snapshot
    params:
      file: release/cd-account-microservice.jar
      pom_file: account-microservice/source/pom.xml
      version_file: version/version
  - put: version
    params: { file: version/version }
- name: release
  serial: true
  plan:
  - get: snapshot
    trigger: true
    passed: [build]
  - get: account-microservice
    passed: [build]
  - get: version
    passed: [build]
  - get: pipeline-tasks
  - task: prepare-manifest
    file: account-microservice/concourse/release/prepare.yml
    params:
      MF_PATH: ../release-output/cd-account-microservice.jar
      MF_BUILDPACK: java_buildpack
  - task: prepare-release
    file: account-microservice/concourse/release/release.yml
  - put: cf-deploy-release
    params:
      manifest: task-output/manifest.yml
```

- **关键约束**：`max_in_flight: 1`（build 不允许并发）；`serial: true`（release 串行执行）；`passed: [build]` 保证 release 只能消费「已经通过 build 的版本」——这是流水线不可绕过性的实现手段。
- `get: version` 的 `params: { pre: RC }` 指定预发布标签前缀，产出 `1.0.0-RC.n`。

> [!info] 建议复习原书图表：第 715 页 - 图 15-4
> account 微服务的源码目录结构（`concourse/unit/unit.yml`、`concourse/release/prepare.yml`、`concourse/release/release.yml` 都放在服务自己的 `concourse` 目录下），它是 `set-pipeline` 的输入。

##### unit task（p717-718）

```yaml
# This task will build and run the unit tests specified in the source code
# of the microservice.
---
platform: linux
image_resource:
  type: docker-image
  source:
    repository: maven
    tag: alpine
inputs:
- name: account-microservice
outputs:
- name: release
run:
  path: sh
  args:
  - -exc
  - |
    cd account-microservice/source \
    && mvn clean package \
    && mv target/cd-account-microservice.jar \
    ../release/cd-account-microservice.jar
```

- 每个 task 都跑在 Docker 容器里（`maven:alpine`），通过挂载 input/output volume 把状态在 task 与 job 之间传递。
- **只有测试通过才会产出 JAR**；该 JAR 随即作为下一环节（snapshot 发布）的输入。

##### 凭据与参数：set-pipeline.sh 与 .pipeline-config.yml（p718-719）

```bash
#!/usr/bin/env bash
fly -t lite set-pipeline -p account-microservice -c pipeline.yml \
 -l .pipeline-config.yml
```

```yaml
# The Cloud Foundry credentials where the microservice will be deployed
cf-url: https://api.run.pivotal.io
cf-username: replace
cf-password: replace
cf-org: replace
cf-space: replace
# The Maven repository where versioned artifacts will be published
artifactory-url: https://cloudnativejava.jfrog.io/cloudnativejava/libs-release-local/
artifactory-username: replace
artifactory-password: replace
# The git repository containing the microservice source code
git-source-repository-url: https://github.com/cloudnative-java/continuous-delivery
# The git repository containing the version file
git-version-repository-url: git@github.com:cloudnative-java/continuous-delivery.git
git-version-private-key: |
  -----BEGIN RSA PRIVATE KEY-----
  REPLACE
  -----END RSA PRIVATE KEY-----
```

> [!tip] 为什么必须提供 `git-version-private-key`：pipeline 每次跑通测试阶段都要把版本文件「bump」到新版本，这需要向 Git 版本仓库推送提交。版本文件同时充当**事件日志**，出错时可据此自动回滚部署。

> [!info] 建议复习原书图表：第 720 页 - 图 15-5
> 示例仓库的 `version` 分支里放了两个版本文件：`account-microservice` 与 `user-microservice`；每条流水线各自独立 bump 自己的文件。

##### Start pipeline / Continuous Deployment（p720-724）

- 在 Concourse Web UI 侧边栏能看到已创建但**未启动**的流水线（图 15-6，蓝色高亮）；启动后，外部触发器（如 Git 新提交）才会让第一个 task 跑起来。
- 触发机制（Example 15-8）：

```yaml
resources:
- name: account-microservice
  type: git
  source:
    uri: https://github.com/cloudnative-java/continuous-delivery
    branch: master
jobs:
- name: build
  plan:
  - get: account-microservice
    trigger: true
  - task: unit
    file: account-microservice/concourse/unit/unit.yml
```

| 元素 | 含义 |
|---|---|
| `type: git` 的 resource | 触发新构建的 Git 资源 |
| `get: account-microservice` | 拉取 master 分支最新提交 |
| `trigger: true` | 任何新提交都会触发这个 task |

- **Continuous Deployment vs Continuous Delivery**：CD(部署) 每次提交后自动 build→test→deploy；CD(交付) 每次提交自动准备好构建，但最后一步等人工按按钮才部署。
- build 阶段界面能直接看到执行构建的 Docker 容器的 stdout 流（图 15-8 输入为源码 + 当前版本；图 15-9 Maven 开始下载依赖）。
- 单元测试通过后产出**带版本的发布制品**并上传到制品库（图 15-10）；失败则 job 变红。

##### Deploy to Cloud Foundry（p726-730）

```yaml
jobs:
- name: release
  serial: true
  plan:
  - get: snapshot
    trigger: true
    passed: [build]
  - get: account-microservice
    passed: [build]
  - get: version
    passed: [build]
  - get: pipeline-tasks            # 用于生成自定义 manifest.yml
  - task: prepare-manifest
    file: account-microservice/concourse/release/prepare.yml
    params:
      MF_PATH: ../release-output/cd-account-microservice.jar
      MF_BUILDPACK: java_buildpack
  - task: prepare-release
    file: account-microservice/concourse/release/release.yml
  - put: cf-deploy-release
    params:
      manifest: task-output/manifest.yml
```

| 步骤 | 说明 |
|---|---|
| `get: snapshot` + `trigger: true` | release 由制品库出现**新版本**触发 |
| `passed: [build]` | release 必须在 build 通过之后才能开始 |
| `get: version` | 取 build job 输出的新版本号 |
| `prepare-manifest` | 生成 Cloud Foundry 所需的自定义 `manifest.yml` |
| `prepare-release` | 把带版本制品移动到 staging 发布目录 |
| `put: cf-deploy-release` | 按 `manifest.yml` 把制品部署到 Cloud Foundry |

> [!tip] 原文 TIP：这次 release **不是零停机部署**。想做零停机蓝绿部署，可以先把新版本制品 stage 起来，再把应用的生产 route 从 production 切到 staging。

> [!info] 建议复习原书图表：第 722/723/725/726/727/730 页 - 图 15-6 ~ 图 15-12
> 依次展示：流水线待启动（蓝色）→ Git 提交触发（脉动黄色描边）→ build 的输入 → Maven 构建 stdout → build 成功输出带版本制品 → release 部署到 CF → release 成功。

##### Continuous Integration（p731）

- account 微服务的流水线只有 build/test/release，**没有任何集成测试**。
- Concourse 可以用来搭复杂的集成环境：端到端测试，或对接 backing service（如数据库）做基础集成测试。
- 下一节为 **user-service**（account-microservice 依赖它）新建流水线，并加入一个 **integration job** 做消费者驱动契约测试。

##### Consumer-Driven Contract Testing（p732）

- 若无制衡机制，持续交付微服务会迅速「变成灾难」——团队会不断发布破坏性变更。
- 做法（第 4 章已介绍 CDC-T，此处是把它落到流水线里）：
  1. 建一个**由被依赖服务（user service）拥有的**契约 stub 仓库；
  2. 每个消费者（account service）把自己写的消费者契约测试**发布**到该仓库；
  3. user service 的流水线在发布前跑这些测试。
- **责任划分**：作为 accounts service 的 owner，我们依赖 user service，因此要主动把消费者测试发布到 user service 的集成仓库；否则 user service 根本无从得知我们的期望。

> [!question] 为什么契约测试要由消费者写、却放在生产者的仓库里？
> 因为期望来自消费者（只有它知道自己依赖哪些字段/行为），但必须在生产者的流水线上执行才能真正阻止生产者发布破坏性变更。

##### User Microservice Pipeline（p733-737）

- 相比 account 流水线，user 流水线多了一个 **integration job**：在打包并上传新制品之前，先跑一遍消费者驱动契约测试。
- 源码目录多出一个存放「消费者发布的契约测试」的目录。

```yaml
# This task will run the integration tests and consumer-driven contract tests of
# the user microservice and its consumers.
---
platform: linux
image_resource:
  type: docker-image
  source:
    repository: maven
    tag: alpine
inputs:
- name: consumer-tests
outputs:
- name: release
run:
  path: sh
  args:
  - -exc
  - |
    cd consumer-tests/user-microservice \
    && mvn clean install -DskipTests \
    && mv target/user-microservice.jar \
      ../../release/user-microservice.jar \
    && cd ../consumer-tests \
    && mvn clean package
```

| 步骤 | 说明 |
|---|---|
| `cd consumer-tests/user-microservice` | 进入 user 微服务的 Spring Boot 应用目录 |
| `mvn clean install -DskipTests` | 把 user 微服务的**契约 stubs** 安装到本地 Maven 仓库 |
| `mv target/user-microservice.jar ../../release/...` | 把 JAR 暂存到 release 输出目录供下一个 task 使用 |
| `cd ../consumer-tests` | 进入消费者测试目录 |
| `mvn clean package` | 针对最新契约 stubs 跑**全部消费者测试** |

- **测试失败 ⇒ 流水线失败 ⇒ 阻止 user 微服务把破坏性变更发到生产**。用流水线自动化这类集成测试，会倒逼服务 owner 在部署前主动与消费者解决破坏性变更。

> [!info] 建议复习原书图表：第 733-736 页 - 图 15-13 ~ 图 15-16
> 图 15-13 user 微服务流水线（多一个 integration job）；图 15-14 源码目录（多一个 consumer-tests 目录）；图 15-15 user 微服务用 Spring Cloud Contract 发布的契约 stub（可被用来起一个模拟 user 服务的嵌入式应用服务器）；图 15-16 account 微服务针对 user 微服务写的消费者测试。

> [!note] 原文 TIP：示例中为可读性简化了目录路径；本书用 monorepo 方便查找，但**生产环境不建议把多个微服务放在同一个 Git 仓库**。

##### Data（p738）

- 蓝绿部署中的**数据库迁移**没有万能方案，只能「抓个表面」。
- Flyway / Liquibase 这类 RDBMS schema 迁移工具会在每个库里维护一份「已应用变更」清单，能确定性地把 schema 从旧版本迁移到新版本。
- **纯追加式变更（加列 / 加表 / 加记录）完全不用担心回滚**——旧数据和旧 schema 都还在。
- 真正的风险是**破坏性变更**（改列、删记录）。对策：

| 做法 | 说明 |
|---|---|
| 墓碑记录（tombstone） | 逻辑删除：把 `DELETED` 列置为 `TRUE` 而保留数据，可随时复活 |
| 双写 / 复制列 | 改列时先把旧列数据复制到新列，两列都保留 |

- **回滚粒度**：不需要支持回滚到每一个历史版本，只要能回滚到**上一个**版本即可。常见节奏：v2 保留 v1 的废弃列与记录；到 v3 才真正执行 v1 本该做的破坏性清理，把迁移永久化。

> [!warning] 原文此处版本号表述有点绕（「roll back to the last known version of a schema, 1」），结合上下文应理解为「回滚到上一个已知版本 v1」，上表按此理解整理。

##### To Production!（p739）

> [!abstract] 「Software being 'Done' is like lawn being 'Mowed.'」— Jim Benson
> cloudnative 应用是为运行在云平台上、并利用该范式而设计的应用；它按设计优化迭代速度与快速反馈，**永远没有「做完」**。本书的目标就是让「概念 → 生产」的每一次循环成本尽可能低，手段即持续交付。

- 延伸阅读：*DevOps at Amazon: A Look at Our Tools and Processes*（2015，YouTube `watch?v=esEFaY0FDKc`）。

#### Part V. Appendix（p740）

##### Appendix A. Using Spring Boot with Java EE（p741）

- 定位：Java EE 是一组 API 的伞形名称（有时也指 Java EE 应用服务器，如 Red Hat WildFly AS，前身 JBoss AS）。
- 本附录讲**如何在 Java EE 应用服务器之外使用这些 API**。
- **今天新建应用不需要本附录**；它主要服务于「功能被锁在应用服务器里、想迁移到微服务架构」的人（整体迁移策略见 Cloud Native Java 第 5 章 forklift）。
- Spring 是 Java EE API 的**消费者**而非依赖者：凡是实用的地方都支持 à la carte（按需）使用，不要求完整的 Java EE 应用服务器；Spring 应用应能在嵌入式 Web 应用、应用服务器、任何 PaaS 之间移植。

##### Compatibility and Stability（p742-743）

| 项 | 结论 |
|---|---|
| Spring 4.2（Spring Boot 1.3+ 的基线） | 支持 Java SE 6+（最低 API level = JDK 6u18，2010 年初） |
| Java SE 6/7 | Oracle 已停止发布更新（安全修复除外）→ **建议迁移到 Java SE 8** |
| Java EE 版本 | Spring 4 支持 Java EE 6+（2009）；Servlet 3.0+ 为主，兼容 Servlet 2.5；**Spring Boot 最好搭配 Servlet 3.1+** |

- 市场主流容器：Apache Tomcat（Pivotal 重度贡献）、Eclipse Jetty、Red Hat WildFly。多数 Java 开发者并不部署到完整 Java EE 容器，所以 Spring 把这些有用的 Java EE API 带给了大多数不在应用服务器上的人。
- Spring/Spring Boot 支持的常用 Java EE API：Servlet API、JSR 330 (`javax.inject`)、JSR 303 (`javax.validation`)、JCache、JDBC、JPA、JMS、JAX-RS 等。

> [!warning] Java EE API 的两难（原书立场）
> - 标准化 API **演进极慢**：JDBC、Servlet 这类「几十年不变」的中间件绑定层是合理的。
> - 但一旦**迫切需要变化**就很尴尬：截至 2017 年中，HTTP 2 在其他平台早已普及多年，**Servlet 规范仍不支持**（只能用底层容器原生 API）；响应式编程要求请求处理链每一环（从 Servlet 请求到 JDBC）都支持 reactive，而当时两者都不支持。Oracle 表示希望在未来的 JDBC 修订中加入响应式支持，Java EE 8 会带 HTTP 2 支持。
> - 结论：*Embrace standards where, and only where, they make sense.*

##### Dependency Injection with JSR 330 (and JSR 250)（p744-745）

- 历史线索：XML 配置 → 组件扫描 + stereotype 注解（`@Component` 及 `@RestController`/`@Service` 等派生注解）→ 2006 年 Spring Java Configuration（`@Bean` 方法即 **bean definition provider methods**）。
- Google 的 Bob Lee 做了 Guice（也有 provider method 概念）；JBoss Seam 团队推 JSR 299 (CDI)；由于 299 与 Spring/Guice 差异太大，**Rod Johnson（Spring）与 Bob Lee（Guice）联合提出 JSR 330**。
- JSR 330 只定义「影响业务组件代码的那部分 DI 表面注解」，把引擎实现留给各家差异化。Spring、Guice、后来的 JSR 299 实现、以及 Dagger（编译期代码生成 / Android）都支持它。**若绝对需要可移植的 DI，就用 JSR 330**（classpath 需 `javax.inject : javax-inject : 1`）。

| JSR 330 注解 | 等价的 Spring 概念 |
|---|---|
| `@Inject` | `@Autowired`，标注可注入的构造器、方法、字段 |
| `@Named` | 各种 stereotype（`@Component`），注册 bean 并可给 String ID |
| `@Qualifier` | Spring 的 `@Qualifier`（按类型或 ID 限定） |
| `@Scope` | Spring 的 `@Scope`（bean 生命周期，如 session scope） |
| `@Singleton` | Spring 的默认单例作用域（显式化以保证所有实现都支持） |

- 唯一接口 `javax.inject.Provider<T>` ≈ Spring 的 `ObjectFactory<T>`：可取多个实例、支持懒加载、打破循环依赖、抽象所在作用域。

> [!tip] JSR 250（来自 Java EE 5）在 classpath 有对应类型时被 Spring 原生支持，如 `@javax.annotation.Resource`。它常见于 EJB 3 代码；从 EJB 3 环境迁移代码时，用 `@Resource` 表达引用解析会比较顺手。除此之外原书作者「几乎没见别处用过」。

##### Using Servlet APIs in a Spring Boot Application（p746-747）

- 引入 `spring-boot-starter-web` 即自动配置 Web 运行时；Spring 5.0 之前是 Servlet 容器（Tomcat / Undertow / Jetty），**Spring Framework 5.0+ 另支持基于 Netty 的 reactive 运行时**。
- 通用属性：`server.port`、`server.context-path`、`server.ssl.*`、`server.compression.*`。

```properties
server.compression.enabled=true
server.compression.mime-types=application/json
```

```bash
> curl http://localhost:8080mvchi
{"greetings":"Hello, world!"}
> curl -H"accept-encoding: gzip" http://localhost:8080mvchi
?VJ/JM-??K/V?R?H????Q(?/?IQT???Ⱦ
> curl -H"accept-encoding: gzip" http://localhost:8080mvchi | gunzip
{"greetings":"Hello, world!"}
```

> [!warning] 原文抽取瑕疵：上面 curl 中的 `http://localhost:8080mvchi` 实为 `http://localhost:8080/mvchi`（抽取丢斜杠），此处按原样保留并说明。

- 静态资源压缩：`spring.resources.chain.gzipped=true`（压缩 `src/main/resources/*` 下的静态资源）；动态 JSON 端点用 `server.compression.*`。
- 容器专属属性（必然互不统一）：

| 容器 | 属性示例 |
|---|---|
| Undertow | `server.undertow.worker-threads=10` |
| Tomcat | `server.tomcat.max-threads=10` |
| Jetty | `server.jetty.acceptors` / `server.jetty.selectors` |

##### EmbeddedServletContainerCustomizer（p747-749）

- 若通用 + 容器专属属性仍不够，可实现 `EmbeddedServletContainerCustomizer` 回调接口，在 Spring Boot 配置容器的过程中拿到容器实现本身；Spring Boot 也提供各容器的专属回调接口。

```java
@Component
class ContainerAnalyzer implements EmbeddedServletContainerCustomizer {
 private final Log log = LogFactory.getLog(getClass());
 @Override
 public void customize(ConfigurableEmbeddedServletContainer c) {
  this.log.info("inside " + getClass().getName());
  AbstractEmbeddedServletContainerFactory base =
   AbstractEmbeddedServletContainerFactory.class.cast(c);
  this.log.info("the container's running on port " + base.getPort());
  this.log.info("the container's context-path is " + base.getContextPath());
  if (UndertowEmbeddedServletContainerFactory.class.isAssignableFrom(c.getClass())) {
   UndertowEmbeddedServletContainerFactory undertow =
    UndertowEmbeddedServletContainerFactory.class.cast(c);
   undertow.getDeploymentInfoCustomizers().forEach(dic -> log.info("undertow deployment info customizer " + dic));
   undertow.getBuilderCustomizers().forEach(bc -> log.info("undertow builder customizer " + bc));
  }
  if (TomcatEmbeddedServletContainerFactory.class.isAssignableFrom(c.getClass())) {
   TomcatEmbeddedServletContainerFactory tomcat =
    TomcatEmbeddedServletContainerFactory.class.cast(c);
   tomcat.getTomcatConnectorCustomizers().forEach(cc -> log.info("tomcat connector customizer " + cc));
   tomcat.getTomcatContextCustomizers().forEach(cc -> log.info("tomcat context customizer " + cc));
  }
  if (JettyEmbeddedServletContainerFactory.class.isAssignableFrom(c.getClass())) {
   JettyEmbeddedServletContainerFactory jetty =
    JettyEmbeddedServletContainerFactory.class.cast(c);
   jetty.getServerCustomizers().forEach(cc -> log.info("jetty server customizer " + cc));
  }
 }
}
```

- 向下转型到抽象基类 `AbstractEmbeddedServletContainerFactory` 才能读到 port/context-path；想贡献自己的 customizer 就往对应 `container#add*` 集合里加。

##### 注册 Filter / Servlet（p749-752）

- Spring Boot 自动用 **Servlet 3.0 编程式注册**把 `DispatcherServlet`、Spring Security 需要的 filter 等装好（无需 `web.xml`）。
- 任何类型为 `javax.servlet.Filter` / `javax.servlet.Servlet` 的 Spring bean（`@Bean` 方法或 stereotype 注解）都会被自动注册。
- 想控制顺序 / URL 映射 / 初始化参数：用 `FilterRegistrationBean` 或 `ServletRegistrationBean`。

```java
@Configuration
public class FilterConfiguration {
 @Bean
 FilterRegistrationBean filter() {
  LoggingFilter filter = new LoggingFilter();
  FilterRegistrationBean registrationBean = new FilterRegistrationBean(filter);
  registrationBean.setOrder(Ordered.HIGHEST_PRECEDENCE);
  registrationBean.addInitParameter("instant-initialized", Instant.now().toString());
  return registrationBean;
 }
}
```

> [!tip] 初始化参数完全可以来自命令行或 Spring Cloud Config Server；Spring 会保证 `init`/`destroy` 在适当时机被调用。

- Servlet 3.0 注解方式：给配置类（最好是 `@SpringBootApplication` 所在类）加 `@ServletComponentScan`，即可让 Spring 管理 `@WebServlet` / `@WebFilter` / `@WebListener` 标注的类，无需再叠加 `@Component` 或注册 bean。

```java
@WebServlet(urlPatterns = "servletshi", asyncSupported = false)
class GreetingsServlet extends HttpServlet {
 @Override
 protected void doGet(HttpServletRequest req, HttpServletResponse resp)
   throws ServletException, IOException {
  this.log.info("doGet(" + req + ", " + resp + ")");
  resp.setStatus(200);
  resp.setHeader("Content-Type", "application/json");
  resp.getWriter().println("{ \"greeting\" : \"Hello, world\"}");
  resp.getWriter().close();
 }
}
```

> [!warning] 原书明确不推荐**新写** Servlet——Spring MVC 能实现同样效果；这套机制只是为了复用存量代码。（另：`urlPatterns = "servletshi"` 抽取丢失斜杠，应为 `/servlets-hi` 之类的路径。）

##### Building REST APIs with JAX-RS (Jersey)（p753-755）

- 用 `spring-boot-starter-jersey` 即可获得 Jersey 2.x 自动配置；想换 REST Easy 之类实现，按上面注册 servlet 的方式装进去即可。

```java
@Named
@Path("/hello")
@Produces({ MediaType.APPLICATION_JSON })
public class GreetingEndpoint {
 @Inject
 private GreetingService greetingService;
 @POST
 public void post(@QueryParam("name") String name) {
  this.greetingService.createGreeting(name);
 }
 @GET
 @Path("/{id}")
 public Greeting get(@PathParam("id") Long id) {
  return this.greetingService.find(id);
 }
}
```

| JAX-RS | Spring MVC 对应 |
|---|---|
| `@Path` | `@RequestMapping`（路由） |
| `@Produces` / `@Consumes` | `@RequestMapping` 的 `produces` / `consumes` 属性（JAX-RS 拆成独立注解） |
| `@GET` / `@POST` | `@RequestMapping` 的 method（JAX-RS 拆成独立注解） |
| `@QueryParam` | `@RequestParam` |
| `@PathParam` | `@PathVariable` |
| `@Inject`（JSR 330） | `@Autowired` |

```java
@Named
public class JerseyConfig extends ResourceConfig {
 public JerseyConfig() {
  this.register(GreetingEndpoint.class);
  this.register(JacksonFeature.class);
 }
}
```

- 必须显式注册 endpoint；Java EE 无内建 JSON 编组 API（**Java EE 8 才 tentative 提供**），所以要用 Jersey 的 `JacksonFeature` 之类的 feature 插件接上 Jackson。
- Spring Boot 自动配置 `org.glassfish.jersey.servlet.ServletContainer` 监听应用根路径下的所有请求。
- JAX-RS 的 `MessageBodyWriter` / `MessageBodyReader` SPI ≈ Spring MVC 的 `HttpMessageConverter` 体系；默认开启的 reader/writer 很少。

##### JTA and XA Transaction Management（p756）

> [!abstract] 事务管理之所以让人困惑，是因为**选项太多**。附录 A 把它分成两层：资源本地事务（默认推荐）与全局事务（JTA/XA，架构异味）。

##### Resource-Local Transactions with Spring's PlatformTransactionManager（p757-761）

- 事务的本质流程一致：begin → 干活 → commit，出错则 rollback 把底层资源状态复位。差异在实现：JMS 客户端创建 transacted `Session` 再 commit；JDBC `Connection` 关闭 auto-commit 即「批处理」，显式指令才 commit。
- **资源本地事务应当是默认选择**。Spring 用 `PlatformTransactionManager` 层次结构把 JMS、JPA、CCI、JDBC，以及 RabbitMQ、Neo4j、Pivotal Gemfire 等各自不同的事务 API 适配成统一 API。

```java
@Configuration
public class TransactionalConfiguration {
 @Bean
 DataSource dataSource() {
  SimpleDriverDataSource dataSource = new SimpleDriverDataSource();
  dataSource.setUrl("jdbc:h2:mem:test;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE");
  dataSource.setDriverClass(org.h2.Driver.class);
  dataSource.setUsername("sa");
  dataSource.setPassword("");
  return dataSource;
 }
 @Bean
 DataSourceInitializer dataSourceInitializer(DataSource ds,
   @Value("classpath:/schema.sql") Resource schema,
   @Value("classpath:/data.sql") Resource data) {
  DataSourceInitializer init = new DataSourceInitializer();
  init.setDatabasePopulator(new ResourceDatabasePopulator(schema, data));
  init.setDataSource(ds);
  return init;
 }
 @Bean
 JdbcTemplate jdbcTemplate(DataSource ds) { return new JdbcTemplate(ds); }
 @Bean
 RowMapper<Customer> customerRowMapper() {
  return (rs, i) -> new Customer(rs.getLong("ID"), rs.getString("FIRST_NAME"),
    rs.getString("LAST_NAME"));
 }
 @Bean
 PlatformTransactionManager transactionManager(DataSource ds) {
  return new DataSourceTransactionManager(ds);
 }
}
```

- 最低层：`TransactionTemplate` + `TransactionCallback`（Java 8 lambda），**显式**划分事务边界：

```java
public Customer enableCustomer(Long id) {
 TransactionCallback<Customer> customerTransactionCallback = (TransactionStatus transactionStatus) -> {
  String updateQuery = "update CUSTOMER set ENABLED = ? WHERE ID = ?";
  jdbcTemplate.update(updateQuery, Boolean.TRUE, id);
  String selectQuery = "select * from CUSTOMER where ID = ?";
  return jdbcTemplate.queryForObject(selectQuery, customerRowMapper, id);
 };
 Customer customer = txTemplate.execute(customerTransactionCallback);
 LogFactory.getLog(getClass()).info("retrieved customer # " + customer.getId());
 return customer;
}
```

- 声明式：`@Transactional`（Spring）、`@javax.ejb.TransactionAttribute`（EJB 3 / Java EE 5）、`@javax.transaction.Transactional`（JTA 1.2）**Spring 都认**。

```java
@Configuration
@ComponentScan
@Import(TransactionalConfiguration.class)
@EnableTransactionManagement
public class TransactionalApplication {
 public static void main(String args[]) {
  new AnnotationConfigApplicationContext(TransactionTemplateApplication.class);
 }
}
@Service
class CustomerService {
 private JdbcTemplate jdbcTemplate;
 private RowMapper<Customer> customerRowMapper;
 @Autowired
 public CustomerService(JdbcTemplate jdbcTemplate, RowMapper<Customer> customerRowMapper) { ... }
 // @org.springframework.transaction.annotation.Transactional
 // @javax.ejb.TransactionAttribute
 @javax.transaction.Transactional
 public Customer enableCustomer(Long id) { ... }
}
```

> [!tip] 三种注解怎么选：**优先 Spring 的 `@Transactional`**。它比 EJB3 的 `@TransactionAttribute` 更强（能表达事务挂起/恢复等 EJB 本身不暴露的语义），且不需要额外的 JTA 或 EJB 依赖。好消息是三种都能工作。
> 用 Spring Boot 时**不需要**加 `@EnableTransactionManagement`——只要定义了一个 `PlatformTransactionManager` bean 就自动生效。
> 上面例子只依赖 JDBC 驱动 + `org.springframework.boot : spring-boot-starter-jdbc`。

##### Global Transactions with the Java Transaction API (JTA)（p764-766）

- **资源本地事务** vs **全局事务**：后者要在一个事务中协调多个事务资源（例如既写数据库、又确认收到一条 JMS 消息）。为保证完整性，**协调者必须独立于被征召的资源**，能重放失败的事务、且自身免疫故障。JTA 必然带来额外复杂度与状态。
- 多数全局事务管理器说 **X/Open XA 协议**，让数据库、消息代理等事务资源能征召（enlist）并参与全局事务；Java EE 侧的 X/Open 中间件就叫 JTA。
- JTA 的两个关键接口：

| 接口 | 说明 |
|---|---|
| `javax.transaction.UserTransaction` | `begin()` / `commit()` / `rollback()` 等，客户端用它开启全局事务 |
| `javax.transaction.TransactionManager` | 更强大：支持子事务、事务挂起与恢复等；Java EE 应用服务器**不强制暴露**，且 JNDI 绑定名不统一，Spring 知道常见服务器的已知上下文并会自动查找 |

- 事务进行期间，JTA 感知的资源（如 JTA-aware JDBC `javax.sql.XADataSource`、JTA-aware JMS `javax.jms.XAConnectionFactory`）可以征召进 JTA 事务，与协调者按协议**原子提交或整体回滚**。是否支持由各资源自行决定。
- 在 Java EE 容器中，`UserTransaction` 必须在 JNDI `java:comp/UserTransaction` 下绑定，Spring 的 `JtaTransactionManager` 因此很容易定位它。

> [!tip] 通常实现 `javax.transaction.UserTransaction` 的那个 bean，**同时也实现了** `javax.transaction.TransactionManager`！

- JTA 也能跑在 Java EE 容器之外：流行的第三方开源实现有 **Atomikos** 和 **Bitronix**，**Spring Boot 两者都提供自动配置**；Atomikos 有商业支持 + 开源基础版。

```java
@Named
@javax.transaction.Transactional
public class GreetingService {
 @Inject
 private JmsTemplate jmsTemplate;
 @PersistenceContext
 private EntityManager entityManager;
 public void createGreeting(String name, boolean fail) {
  Greeting greeting = new Greeting(name);
  this.entityManager.persist(greeting);
  this.jmsTemplate.convertAndSend("greetings", greeting);
  if (fail) {
   throw new RuntimeException("simulated error");
  }
 }
 public void createGreeting(String name) { this.createGreeting(name, false); }
 public Collection<Greeting> findAll() {
  return this.entityManager.createQuery(
    "select g from " + Greeting.class.getName() + " g", Greeting.class).getResultList();
 }
 public Greeting find(Long id) { return this.entityManager.find(Greeting.class, id); }
}
```

- 要点：`@javax.transaction.Transactional` 让该组件所有 public 方法都是事务性的；`JmsTemplate` 操作 JMS 资源；`spring-boot-starter-data-jpa` 让 JPA `EntityManager` 可以用标准 Java EE 的 `@PersistenceContext` 注入；`fail=true` 抛异常触发 JTA 回滚。

```java
@Named
public class GreetingServiceClient {
 @Inject
 private GreetingService greetingService;
 @PostConstruct
 public void afterPropertiesSet() throws Exception {
  greetingService.createGreeting("Phil");
  greetingService.createGreeting("Dave");
  try {
   greetingService.createGreeting("Josh", true);
  } catch (RuntimeException re) {
   Logger.getLogger(Application.class.getName()).info("caught exception...");
  }
  greetingService.findAll().forEach(System.out::println);
 }
}
```

- 验证：三次事务，第三次模拟回滚 → 最终 JDBC `DataSource` 里只有 **2 条**记录，嵌入式 JMS `Destination` 也只收到 **2 条**消息。
- `@PostConstruct`（JSR 250）语义等价于 Spring 的 `InitializingBean`：在 bean 的依赖（构造器参数、JavaBean 属性、字段）都注入完成后回调。

> [!tip] Spring Boot 会根据配置的 `DataSource` 自动装配 JPA；classpath 上有嵌入式数据库（H2 / Derby / HSQL）且未显式定义 `javax.sql.DataSource` 时，Spring Boot 会自动创建一个 `DataSource` bean。

##### 嵌入式 JMS 与 HornetQ（p767-768）

```properties
spring.hornetq.mode=embedded
spring.hornetq.embedded.enabled=true
spring.hornetq.embedded.queues=greetings
```

- 加上 `org.springframework.boot : spring-boot-starter-hornetq` 与 `org.hornetq: hornetq-jms-server` 即可激活对应自动配置，用 Red Hat **HornetQ** 以嵌入式模式创建 JMS `ConnectionFactory`。
- 连非嵌入式实例：`spring.datasource.url`、`spring.hornetq.host` 之类属性，或直接提供对应类型的 `@Bean`。
- 本例用 `org.springframework.boot: spring-boot-starter-atomikos` 来配置 Atomikos 以及 XA 感知的 JMS / JDBC 资源。

> [!warning] 原书立场（架构异味）：在今天的分布式世界里，**应把全局事务管理器视为架构异味**。分布式事务会把一个服务处理事务的能力与另一个服务的节奏绑死；它暗示状态被分散在多个服务里，而理想情况下这些状态应该属于同一个微服务。**服务之间应在 API 层共享状态，而非数据库层**——而且 REST API 根本不支持 X/Open 协议！状态同步应改用围绕消息传递的模式（见本书消息与集成部分）。

##### Deployment in a Java EE Environment（p769-770）

- 替换默认容器（Spring Boot 默认 Apache Tomcat）：把 `spring-boot-starter-tomcat` 显式声明依赖并设 scope 为 `provided`（这样即使被其他依赖传递引入，也不会出现在 classpath），再加 `spring-boot-starter-jetty` 或 `spring-boot-starter-undertow`。Undertow 的支持最初来自第三方 PR，作者很喜欢它**启动极快**。
- 部署到独立应用服务器（Tomcat / Websphere 等）：转成 `.war`，通常三步——Maven packaging 改为 `war`、加一个 Servlet initializer、把容器相关的 Spring Boot starter 设为 `provided` 或排除。**用 Spring Initializr 时直接在 Packaging 下拉框选 `war` 即可跳过这些步骤**。
- 从 fat jar 改造时，需要加一个 Servlet initializer（相当于 `web.xml` 的编程式等价物）：

```java
package demo;
import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.boot.web.support.SpringBootServletInitializer;
public class GreetingServletInitializer extends SpringBootServletInitializer {
 @Override
 protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
  return builder.sources(Application.class);
 }
}
```

> [!warning] 以此方式部署时，**所有嵌入式 Web 容器特性都不生效**：SSL 配置、HTTP 资源压缩、端口管理等。
> 反过来，部署到经典应用服务器时 Spring Boot 可以利用服务器的设施，直接消费 JNDI 绑定的 JMS `ConnectionFactory`、JDBC `DataSource`、JTA `UserTransaction`。

##### Summary（p771-772）

> [!abstract] 附录 A 的结论：Spring 与 Java EE 的服务和 API 配合良好，这些 API 即便在微服务世界也有用武之地；但**不需要 Java EE 应用服务器本身**，它只会拖慢你。

- 对 API 本身的质疑：真的需要分布式多资源事务吗？Spring Data repositories 不仅包含 JPA，还支持 Cassandra、MongoDB、Redis、Riak、Couchbase、Neo4j 等一长串技术；即便目标是「ORM + SQL + RDBMS」，也还有 MyBatis、JOOQ 等优秀选择（都在 Spring Initializr 上）。**底层 API 应该是通往微服务架构的权宜之计，而不是终点**。
- 为何应用服务器不合时宜：
  - 微服务要的是**小而专注、活动部件尽可能少**的服务。
  - 应用服务器诞生于 RAM 昂贵的 1990 年代末，承诺应用隔离、监控与基础设施整合，但今天看来这三件事它都做得不怎么样：除 classloader 外无法隔离竞争（甚至 classloader 隔离也不好，于是才有 Java 9 Project JigSaw 的模块与 OSGi）；无法隔离 CPU、RAM、文件系统；JVM 内一个组件就能饿死其他组件。**让操作系统提供隔离**——操作系统关心的是进程，而不是应用服务器和 classloader。
  - 常见反模式：把应用服务器配置（甚至整个应用服务器）与应用一起签入源码仓库，只为 build-and-bake 出「应用 + 服务器配置」的单一镜像；既然没机会部署到别的应用服务器，为何还要把两个制品当成物理上分离的东西？
  - 过去用应用服务器（或 Tomcat）是因为它提供了**一致的运维负担**；但今天容器（Docker / Cloud Foundry 的 Warden）已经提供了统一的管理界面，里面跑什么完全不透明。
- **容器和云只关心进程**，不假设你的应用一定暴露 HTTP 端点；微服务并不隐含 HTTP 与 REST。改用 `.jar` 部署后，就可以「当且仅当合适时」才用 HTTP 与 Servlet 容器。原书的反诘：如果今天的协议是 FTP 而不是 HTTP，把应用部署进 FTP 服务器你会觉得架构上不可动摇吗？既然不，那为什么还要部署进 HTTP / EJB / JMS / JNDI / XA-Open 服务器？

#### Index（p773-865）

> [!info] 原书 p773-865 为索引（Symbols → A-Z），本节**不逐条照抄**，而是把它重排为「查问题时按主题定位章节」的速查表。原书索引共约 92 页，条目以「术语 → 所在小节名」的形式给出。

| 我想查什么 | 直接翻到 |
|---|---|
| 注解速查（`@RefreshScope`、`@HystrixCommand`、`@LoadBalanced`、`@FeignClient`、`@EnableZuulProxy`、`@StreamListener`…） | p773-776（Symbols + `@` 开头注解表） |
| 认证/授权全套（`AuthenticationManager` / `AuthenticationProvider` / `AccessDecisionManager` / `UserDetailsService` / `GrantedAuthority`） | p781-782 |
| Axon / CQRS / Saga / 事件溯源 | p782、p796-797、p806、p841 |
| Batch（`ItemReader`/`ItemProcessor`/`ItemWriter`、`JobBuilderFactory`、`StepBuilderFactory`、元数据表） | p783-784、p815、p823、p856-857 |
| 断路器 / 隔离失败 / 优雅降级 | p786、p855 |
| Cloud Foundry（buildpacks、route services、Loggregator、`VCAP_SERVICES`） | p788-789、p862-863 |
| Concourse（pipeline/task/job、`fly`、`set-pipeline`） | p791-792、p794-795、p830 |
| 配置（Environment、`PropertyPlaceholderConfigurer`、profiles、Config Server、refresh） | p792-793、p833、p846、p850 |
| 消费者驱动契约测试 / Spring Cloud Contract | p793、p858、p852 |
| 数据集成（CAP、分布式事务、Retry、Saga、CQRS、Data Flow） | p797-798、p859-860 |
| 分布式追踪（Sleuth、trace/span ID、Zipkin、OpenTracing） | p801-802、p846、p851-852、p859-860 |
| Eureka / `DiscoveryClient` / Ribbon / 客户端负载均衡 | p805、p820、p826 |
| Edge service（Feign、Zuul、CORS、限流、OAuth） | p803-804、p827、p840、p865 |
| 指标（Dropwizard Meter/Histogram/Timer、`CounterService`、`GaugeService`、Graphite、StatsD、reservoir sampling） | p796、p803、p817、p824、p856 |
| HTTP 方法 / 状态码 / 内容协商 / `HttpMessageConverter` | p811-812、p838 |
| Java EE 与 Spring Boot（JSR 330/250、Servlet API、JAX-RS、JTA/XA） | p815-816、p819、p847-849、p864-865 |
| 日志（Logback、log4J、log 级别、作为事件流） | p820、p828、p846 |
| 消息（Spring Integration、endpoints、broker、Stream、pub-sub、point-to-point） | p821-823、p852 |
| MongoDB / Neo4j / Redis / JPA / JDBC | p798、p802、p825-826、p835-837、p853-854 |
| REST（成熟度模型、RESTDocs、Swagger、HAL、API 版本化） | p807-808、p810-812、p826、p838-839 |
| Service Broker（catalog、binding、BOSH、Open Service Broker API） | p784、p842-844、p829 |
| 测试（`@SpringBootTest`、`@DataJpaTest`、`@WebMvcTest`、`@JsonTest`、`@RestClientTest`、`@MockBean`） | p776、p804、p814、p825、p855、p858-859 |
| Twelve-Factor 十二条与对应实现 | p790、p800、p806、p831、p860-861 |
| 工作流（BPMN 2.0、Activiti、`CheckForm`、进程变量） | p784、p832、p864 |

##### About the Authors（p866）

- **Josh Long**：Spring Developer Advocate、InfoQ Java 队列编辑、Apress《Spring Recipes（第 2 版）》主要作者；在 TheServerSide Java Symposium、SpringOne、OSCON、JavaZone、Devoxx、Java2Days 等会议演讲过；关注 scalability、BPM、grid processing、mobile computing；博客 `blog.springsource.org` / `joshlong.com`。
- **Kenny Bastani**：Pivotal 的 Spring Developer Advocate，开源贡献者与博主，话题涵盖图数据库到微服务；常在 OSCON、SpringOne Platform、GOTO 演讲；个人博客专注软件架构，提供**事件驱动微服务与无服务器架构**的教程与开源参考示例。

##### Colophon（p867）

- 封面动物：**蓝耳翠鸟**（blue-eared kingfisher，*Alcedo meninting*），分布于印度次大陆至东南亚；栖息于浓荫森林的小溪与水塘，捕食甲壳类、蜻蜓幼虫和鱼。与常见翠鸟的区别是**没有耳纹**；成年雄鸟喙全黑，雌鸟下喙红色。
- 封面图来自 *English Cyclopedia*；封面字体 URW Typewriter 与 Guardian Sans，正文字体 Adobe Minion Pro，标题字体 Adobe Myriad Condensed，代码字体 Dalton Maag 的 Ubuntu Mono。

> [!note] 原书末页（p892）带有下载来源水印：「This book was downloaded from AvaxHome! / www.avxhm.se/blogs/AlenMiler」——非正文内容，此处如实标注。

##### 全书目录回溯（p868-892）

- 前置：Foreword（James Watters）、Foreword（Rod Johnson）、Preface（Who Should Read This Book / Why We Wrote This Book / Navigating This Book / Online Resources / Conventions / Using Code Examples / O'Reilly Safari / How to Contact Us / Acknowledgments）。
- 五大部分与章节（与本文目录一致）：
  - **I. Basics**：1 The Cloud Native Application；2 Bootcamp: Introducing Spring Boot and Cloud Foundry；3 Twelve-Factor Application Style Configuration；4 Testing；5 The Forklifted Application。
  - **II. Web Services**：6 REST APIs；7 Routing；8 Edge Services。
  - **III. Data Integration**：9 Managing Data；10 Messaging；11 Batch Processes and Tasks；12 Data Integration。
  - **IV. Production**：13 The Observable System；14 Service Brokers；15 Continuous Delivery。
  - **V. Appendix**：A. Using Spring Boot with Java EE；Index。

---

## 复习检查清单

1. 能背出 **Twelve-Factor App 的十二条**，并逐条说出 Spring Boot / Spring Cloud 的对应实现（尤其 Config、Backing services、Processes、Logs、Admin processes）。
2. 能解释 Spring Boot **自动配置**的触发链路：`spring.factories` service loader → `@ConditionalOnClass` / `@ConditionalOnSingleCandidate` / `@AutoConfigureAfter` / `@ConditionalOnMissingBean` / `@Primary`，以及 `--Ddebug=true`（或 `DEBUG: "true"`）的 Debug Report 怎么读。
3. 能排出 Spring Boot **属性优先级 8 层**的顺序，并说明 `@ConfigurationProperties` 的松弛绑定（relaxed binding）。
4. 能说清 `PropertySourcesPlaceholderConfigurer` 为什么必须声明为 `static`（`BeanFactoryPostProcessor`）。
5. 能区分**无 profile（永远激活）**与 `default` profile（仅在无其他激活 profile 时激活）。
6. 能画出 Spring Cloud Config 的链路：Config Server（`@EnableConfigServer`、8888）→ `bootstrap.properties` → `${vcap.services...:http://localhost:8888}` → `@RefreshScope` / `/refresh` → Spring Cloud Bus（AMQP、`/busrefresh`）。
7. 能说出四种测试切片 `@JsonTest` / `@WebMvcTest` / `@DataJpaTest` / `@RestClientTest` 各自测什么，以及 **构造器注入优于字段注入**的理由。
8. 能讲清 **Consumer-Driven Contract Testing** 的责任划分：契约由消费者写、放在生产者仓库、在生产者流水线上执行；Spring Cloud Contract 的 Groovy DSL → stubs jar → `@AutoConfigureStubRunner`。
9. 能列出 **Richardson 成熟度模型 Level 0-3**，并说明 HATEOAS / HAL 的作用。
10. 能说出 REST API 三种版本化方式（URL / Header / Accept vendor media type）与 Postel's law（Robustness Principle）的关系。
11. 能写出 `@LoadBalanced RestTemplate` 的六步流程，并说明 Eureka（8761）的三个关键开关 `register-with-eureka=false` / `fetch-registry=false` / `enable-self-preservation=false`。
12. 能讲清 Zuul 四种 filter 类型（pre / routing / post / error），以及限流 filter 的关键实现（`filterType()="pre"`、`setSendZuulResponse(false)`、HTTP 429、Guava `RateLimiter.create(1.0D/10.0D)`）。
13. 能复述 OAuth 2.0 四角色与四种 grant，并说明 Spring Security 的两套对称类型体系（`AuthenticationManager`→`ProviderManager`→`AuthenticationProvider`；`AccessDecisionManager`→`AccessDecisionVoter`）。
14. 能解释 **web 层单 Filter + 虚拟 Filter 链**为何顺序重要（`api/**` 必须在 `/**` 之前），以及 `TokenRelayAutoConfiguration` 如何在 Feign 调用间传播 token。
15. 能说明 Cloud Native Clothing 三个服务为什么选三种存储（Account=MySQL/JPA、Order=MongoDB、Inventory=Neo4j），即 **Polyglot Persistence**。
16. 能说出 Fowler 的三种事件语义（event notifications / event-carried state transfer / event sourcing）及其取舍。
17. 能对比 **publish-subscribe** 与 **point-to-point**（competing consumers、temporal decoupling、桥接非事务资源）。
18. 能说出 Spring Batch 的 Job→Step→`ItemReader`/`ItemProcessor`/`ItemWriter`，`faultTolerant()` 的 skip/retry/`retryLimit(2)`，`@StepScope`，以及 remote partitioning vs remote chunking 的区别。
19. 能解释为什么**分布式事务（JTA/XA 两阶段提交）不推荐**，以及 Spring Retry（`@Retryable`/`@Recover`/`@Backoff`）与断路器（`@HystrixCommand(fallbackMethod=...)`）各自的适用场景。
20. 能讲清 **Saga**（Garcia-Molina 1987、SEC、补偿事务、at-most-once vs at-least-once 幂等）与 **CQRS**（Greg Young、command/query/view model、event sourcing、Axon）。
21. 能列出 Actuator 的关键端点（`/info` `/metrics` `/beans` `/configprops` `/mappings` `/health` `/loggers` `/auditevents` `/env` `/cloudfoundryapplication`）各自用途。
22. 能解释 **push vs pull** 观测的取舍（pull 的盲区）、`Sampler` 与 `spring.sleuth.sampler.percentage`、以及 OpenZipkin（9411）如何呈现服务拓扑。
23. 能说出 Service Broker 的四类路由（catalog / service_instances / service_bindings / last_operation）与 `VCAP_SERVICES` 的作用，以及 BOSH 的 release / manifest / stemcell / CPI。
24. 能画出持续交付流水线的四段（build and unit test / integration / release / deployment），并说明为什么**不可绕过**，以及 Continuous Delivery 与 Continuous Deployment 的区别。
25. 能写出 Concourse 的三种原语（resource / task / job）与 account 微服务流水线的 `trigger: true`、`passed: [build]`、`serial: true`、`max_in_flight: 1` 各自含义。
26. 能说明蓝绿部署下**数据库迁移**的风险与对策（Flyway/Liquibase、纯追加式变更、墓碑记录、只保证回滚到上一个版本）。
27. 能说清附录 A 的结论：Java EE **API 可以用**，但 **Java EE 应用服务器不需要**；资源本地事务是默认选择，全局事务（JTA/XA）是架构异味。

## 相关笔记

- **Cloud Native Java 第 1 章 云原生应用** —— Amazon / Netflix 的故事、平台承诺、Scalability / Reliability / Agility、微服务与拆分单体
- Cloud Native Java 第 2 章 Spring Boot 与 Cloud Foundry 入门 —— Spring Initializr、STS、`cf push`、约定优于配置
- Cloud Native Java 第 3 章 Twelve-Factor 配置 —— Environment 抽象、profiles、Config Server、refresh scope
- **Cloud Native Java 第 4 章 测试** —— `@SpringBootTest`、测试切片、`@MockBean`、端到端与契约测试
- Cloud Native Java 第 5 章 forklift —— 把存量应用搬上云：buildpacks、容器化、软着陆重构、backing services
- Cloud Native Java 第 6 章 REST API —— 成熟度模型、内容协商、Protocol Buffers、错误处理、Hypermedia、RESTDocs
- **Cloud Native Java 第 7 章 路由** —— `DiscoveryClient`、Eureka、客户端负载均衡、CF Route Services
- **Cloud Native Java 第 8 章 边缘服务** —— Feign、Zuul、CORS、限流、OAuth 与 Spring Cloud Security
- **Cloud Native Java 第 9 章 数据管理** —— Spring Data 全家桶、JPA / MongoDB / Neo4j / Redis、Polyglot Persistence
- **Cloud Native Java 第 10 章 消息** —— Spring Integration、消息端点、broker、Spring Cloud Stream
- Cloud Native Java 第 11 章 批处理与任务 —— Spring Batch、远程分区、Spring Cloud Task、Activiti/BPMN 工作流
- **Cloud Native Java 第 12 章 数据集成** —— 分布式事务、Spring Retry、断路器、Saga、CQRS/Axon、Spring Cloud Data Flow
- **Cloud Native Java 第 13 章 可观测系统** —— Actuator、Metrics、健康检查、日志、Sleuth/Zipkin、Dashboard、自动补救
- **Cloud Native Java 第 14 章 服务代理** —— `VCAP_SERVICES`、Open Service Broker API、S3 broker、BOSH
- **Cloud Native Java 第 15 章 持续交付** —— 流水线设计、Concourse、契约测试集成、蓝绿部署与数据迁移
- **Spring Boot 自动配置原理** —— `spring.factories`、条件注解、Debug Report
- Spring Cloud Config 与 Spring Cloud Bus —— 集中式配置与运行时刷新
- Netflix OSS 与 Spring Cloud Netflix —— Eureka / Ribbon / Feign / Zuul / Hystrix
- **分布式系统一致性模式** —— CAP、Saga、CQRS、事件溯源、幂等
- 可观测性三件套：Metrics / Logging / Tracing —— Dropwizard、Loggregator、OpenZipkin
- **持续交付流水线实践** —— Concourse、不可绕过流水线、语义化版本与制品管理

---
