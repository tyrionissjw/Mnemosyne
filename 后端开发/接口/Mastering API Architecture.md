---
title: "Mastering API Architecture — Design, Operate, and Evolve Robust API Programs"
source: "Mastering API Architecture.pdf"
author: "James Gough, Daniel Bryant, Matthew Auburn"
tags:
  - 后端开发
  - 接口
  - API架构
  - REST
  - GraphQL
  - gRPC
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 237
status: 精读完成
rating: 核心必复习
source_chars: 583276
---

# Mastering API Architecture

> [!abstract] 全书主线（复习时先看这一块）
> 本书不是"教你怎么写一个 REST 接口"，而是回答**「如何把 API 当作架构演化的杠杆，用一整套基础设施（网关 / 服务网格 / 发布策略 / 安全 / 认证）支撑一个可持续演进的系统」**。
> 主线可以压缩为一条链：
> 1. **API 是实现的抽象 + 一份引入类型的规范 + 有明确语义的信息交换**（Introduction，pxxiv）——不是为了"暴露数据库"，而是为了**面向消费者建模**。
> 2. **API 分进程内 / 进程外**；本书专注**进程外**，因为进程外才能带来解耦与独立演进（pxxiv）。
> 3. 进程外交互产生两类流量：**南北向（north–south，入口/ingress，客户端→系统）** 与 **东西向（east–west，服务间）**（pxxix–xxx）。前者交给 **API网关**，后者交给 **服务网格** / Kubernetes。
> 4. 于是全书四部分依次展开：
>    - **Part I 设计、构建、测试**（第 1–2 章）：选 API 风格 → 用 [[OpenAPI]]/[[gRPC]] 定契约 → **版本化** → **契约测试** / 组件测试 / 集成测试 / E2E。
>    - **Part II 流量管理**（第 3–4 章）：**API网关** 管入口，**服务网格** 管服务间。
>    - **Part III 运维与安全**（第 5–7 章）：部署与发布解耦（金丝雀 / 流量镜像 / 蓝绿）、威胁建模 **STRIDE**、[[OAuth 2]] / **JWT** / **OIDC**。
>    - **Part IV 演化式架构**（第 8–10 章）：用 API 作为"接缝（seam）"重构遗留系统 → 上云 / **零信任** → 组织与 **康威定律**。
> 5. 全书用一个**贯穿案例（Conference System，会议系统）**把抽象概念落地：从三层单体 → 拆出 Attendee 服务 → 上网关 → 上服务网格 → 上云 → 接外部 CFP 系统。
> 6. 每个关键决策都配 **ADR Guideline（架构决策记录指南）**：不说"it depends"就完事，而是说清楚**取决于什么**。

> [!note] 关于书名副标题
> 用户任务单给出的副标题是 *Design, Operate, and Evolve Robust API Programs*；**原书封面/版权页（PDF 第 1、3、4 页）实际副标题为 _Design, Operate, and Evolve API-Based Systems_**。此处显式标注差异，笔记中按原书内容为准。

> [!tip] 复习顺序建议
> - 第一次快速复习：只看每章开头的 `> [!abstract]` + 所有 `> [!note]`（核心考点）+ `> [!warning]`（易错点）。
> - 第二次深度复习：逐节看表格与代码，重点在 **第 1 章版本化**、**第 2 章契约测试**、**第 3 章网关职责与陷阱**、**第 7 章 OAuth2 授权码流程**。
> - 面试/方案评审前：重点看 **API 风格选型矩阵**、**网关 vs 服务网格 vs 代理选型**、**OAuth2 grant 选型**、**威胁建模 STRIDE 六步**。

---

## 目录概览（原书结构，页码为书页）

| 部分 | 章 | 标题 | 起始页 |
|---|---|---|---|
| 前言 | — | Foreword（Sarah Wells） | xiii |
| 前言 | — | Preface | xv |
| 导读 | — | Introduction（案例 + C4 + ADR） | xxiii |
| **Part I 设计、构建与测试 API** | 1 | Design, Build, and Specify APIs | 3 |
| | 2 | Testing APIs | 27 |
| **Part II API 流量管理** | 3 | API Gateways: Ingress Traffic Management | 55 |
| | 4 | Service Mesh: Service-to-Service Traffic Management | 87 |
| **Part III API 运维与安全** | 5 | Deploying and Releasing APIs | 125 |
| | 6 | Operational Security: Threat Modeling for APIs | 145 |
| | 7 | API Authentication and Authorization | 167 |
| **Part IV 用 API 做演化式架构** | 8 | Redesigning Applications to API-Driven Architectures | 191 |
| | 9 | Using API Infrastructure to Evolve Toward Cloud Platforms | 209 |
| | 10 | Wrap-up | 225 |
| 附录 | — | Index | 239 |

> [!info] 页码换算说明（重要，避免复习时找不到原文）
> 语料中的 `<<<PAGE n>>>` 是 **PDF 物理页码**，与书页不一致：
> - 正文（阿拉伯页码）区域：**书页 = PDF 页 − 38**（已用三处交叉验证：PDF 41 = 书 p3 = 第 1 章开头；PDF 65 = 书 p27 = 第 2 章开头；**PDF 93 = 书 p55 = 第 3 章开头**；PDF 263 = 书 p225 = 第 10 章开头）。
> - 前置部分（罗马页码）区域：**PDF 页 − 2 = 罗马页码序号**（PDF 25 = xxiii）。
> 本笔记所有 `（pXX）` 标注均为**书页**。

---

## 前言与导读

> [!abstract] 本部分定位
> 交代三件事：**本书为什么写 / 给谁看 / 不写什么**（Preface），以及**全书的方法论骨架：Conference 案例 + C4 图 + ADR**（Introduction）。
> 导读里出现的 4 个概念是后面 10 章的公共语言：**进程内/进程外 API**、**南北向/东西向流量**、**C4 四层图**、**ADR 四段式**。

### 前言 Preface（pxv）

#### 为什么写这本书（pxv）

- 起源：2020 年初 O'Reilly Software Architecture（纽约）大会，Jim 与 Matt 做 API 工作坊 + API 网关演讲；三人在 hallway track 被参会者反复追问"我们的 API 之路该怎么走"。
- 目标：提供 **designing / operating / evolving** 的完整图景，而不是零散技巧。
- 配套 GitHub 仓库：`https://github.com/masteringapi`。

#### 本书的三类读者画像（pxvi）

| 画像 | 特征 | 他关心什么 |
|---|---|---|
| **Developer（开发者）** | 写过几年代码，熟悉常见模式与实践；发现 SOA / 云让"构建和运维 API"变成核心技能 | 如何设计有效 API、如何测试；同步 vs 异步等实现选型；如何提出正确问题并评估方案 |
| **Accidental Architect（偶然架构师）** | 资深开发，实际承担团队 lead / 事实上的架构师（不一定有 title）；理解高内聚低耦合 | 如何把自研系统与第三方 SaaS 组合起来满足客户需求；**API网关**、**服务网格** 等支撑技术；如何运维与保护 API 系统 |
| **Solutions / Enterprise Architect（解决方案/企业架构师）** | title 里有 architect，负责大型组织交付全局 | 演化式模式；API 设计与实现选择如何影响演化；跨职能的 "-ilities"：**usability、maintainability、scalability、availability**，以及安全 |

> [!tip] 复习提示
> 三个画像对应三种"读法"。做架构评审时先判断对方是哪种画像——**偶然架构师最容易被"技术炫技"带偏**，企业架构师最容易被"治理流程"拖死。

#### 你会学到什么 / 能做到什么（pxvii）

**理解（understand）：**
1. REST API 基础，以及如何最好地 **build / version / test** API；
2. 构建 API 平台所涉及的**架构模式**；
3. 入口流量与服务间流量管理的**差异**，以及如何应用 **API网关** 与 **服务网格** 等模式和技术；
4. API 的**威胁建模**与关键安全考量：**认证、授权、加密**；
5. 如何把既有系统演化为 API 化，并迁移到不同目标部署环境（如云）。

**能够（be able to）：**
1. 设计、构建、测试 API 驱动的系统；
2. 从架构视角帮助实施并推动组织的 **API program**；
3. 部署、发布、配置 API 平台的关键组件；
4. 基于案例部署网关与服务网格；
5. 识别 API 架构中的漏洞并实施**有分寸的（measured）**安全缓解措施；
6. 参与新兴 API 趋势与相关社区。

#### 本书不覆盖什么（pxviii）

> [!warning] 易错点：别把这本书当"云迁移专著"或"语言框架教程"
> 原书明确列出**不写**的范围：
> - **不是纯粹的云技术书**。会覆盖迁移/现代化的应用模式并利用云平台，但也照顾**混合架构**与**纯自建数据中心**的读者。
> - **不绑定具体语言**。只有轻量示例，代码在配套仓库；重点是**方法（approach）**而非代码本身。
> - **不偏好某一种架构风格**。但会讨论"某种架构方式可能给 API 供给带来限制"的情形。

> [!note] 排版约定（pxviii）
> | 约定 | 含义 |
> |---|---|
> | *Italic* | 新术语、URL、邮箱、文件名、扩展名 |
> | `Constant width` | 程序清单，以及段落中的变量/函数/数据库/数据类型/环境变量/语句/关键字 |
> | **`Constant width bold`** | 用户应**逐字输入**的命令或文本 |
> | *`Constant width italic`* | 应由用户提供或由上下文确定的值 |

> [!info] 原书配套资源
> - 代码仓库：`https://github.com/masteringapi`
> - 书籍主页（errata / 示例）：`https://oreil.ly/Mastering-API-Architecture`
> - 技术问答邮箱：`bookquestions@oreilly.com`
> - ISBN：`978-1-492-09063-2`；第一版 **2022-10-17 First Release**，版权 © 2023。
> - 本书献给 **Alex Blewitt**（出版前不幸去世）。

#### 技术评审与致谢要点（pxix）

- 技术评审：Sam Newman、Dov Katz、Sarah Wells、Antoine Cailliau、Stefania Chaplin、Matt McLarty、Neal Ford。
- 前言作者 **Sarah Wells**（QCon London 联席主席、前 FT 技术总监）的核心观点（pxiii–xiv）：
  - 十年前她在 FT 做第一批 API 时，是**单体架构、API 只给外部第三方取内容**；现在 **API 无处不在，是系统成功的核心**。
  - 变化来自两点：① 技术（云的自助按需供给、CI/CD 自动化、容器与编排让大量小型独立服务成为分布式系统）；② 研究显示**成功的软件组织=松耦合架构 + 自治赋能团队**（以市场份额、生产力、盈利能力衡量）。
  - 她对 API 的三条要求：**discoverable（可发现）、consistent（一致）、即使意外变更或消失也不坑消费者**。
  - 她对本书的评价重点：不是抽象架构，而是**如何在组织内应用架构**；采纳网关/服务网格属于"难撤销的决策"，应谨慎评估；案例**渐进演化**——不需要一次性做完。

> [!note] 关键结论
> Sarah Wells 给"架构"下的定义值得背：**架构 = 那些既重要又难以改变的决策**。这解释了为什么本书反复用 ADR：因为网关、服务网格、API 风格都是**难撤销**的。

### 导读 Introduction（pxxiii）

> [!abstract] 导读主线
> 导读要交付 4 件东西，它们是后面所有章节的公共词汇表：
> ① **API 的工作定义（4 条）**；② **Conference System 贯穿案例 + C4 三张图**；③ **南北向 / 东西向流量**；④ **ADR 与 ADR Guideline 格式**。

#### 架构之旅：Architecture Is a Journey Without a Destination（pxxiii）

- 核心隐喻："**架构是一场没有终点的旅程**"，你无法预测技术与架构方式会怎么变（例如没人预测到服务网格会如此广泛）。
- 引 *Building Evolutionary Architectures*（Neal Ford, Rebecca Parsons, Patrick Kua）：
  > 架构师喜欢为未来做战略计划，但不断变化的软件开发生态让这很困难。**既然无法避免变化，就要利用变化。**
- **演化式架构（evolutionary architecture）** 的定义：以**增量方式改变架构**的方法，关注**变更的速度**与**降低负面冲击的风险**。
- **API-First 设计**：开发者与架构师先考虑服务功能，再**以消费者为中心（consumer-centric）**设计 API。消费者可能是移动 App、另一个服务、甚至外部客户。
  - 反面模式（原书点名）：很多开发者构建"只关注单一功能"的服务，**没有从消费者角度考虑更广泛的 API 复用**。
- 起点无关紧要：**存量技术资产**可用演化技术推进；**全新项目**可直接吸收经验与决策要素。

#### API 的简要定义（pxxiv）

> [!note] 核心考点：本书对 API 的四条定义（必须能默写）
> 1. **API 代表对底层实现的抽象**（abstraction of the underlying implementation）。
> 2. **API 由一份"引入类型（introduces types）"的规范来表示**；开发者可理解规范，并用工具**生成多语言代码**来实现 API consumer（消费 API 的软件）。
> 3. **API 有明确的语义/行为（defined semantics or behavior）**，用于有效建模信息交换。
> 4. **有效的 API 设计能够向客户或第三方扩展，用于业务集成（business integration）**。

> [!tip] 为什么第 2 条最关键
> "规范引入类型"直接决定了**能不能做代码生成、能不能做契约测试、能不能做 breaking change 检测**——这是第 1 章 OpenAPI/gRPC 与第 2 章契约测试的全部理论基础。没有 machine-readable 的规范，后面的一切自动化都无从谈起。

**进程内 vs 进程外（in-process vs out-of-process）**

| 维度 | 进程内（in-process） | 进程外（out-of-process） |
|---|---|---|
| 判定标准 | 调用由**发起调用的同一个 OS 进程**处理 | 调用由**另一个外部进程**处理 |
| 例子 | Java 中一个类调用另一个类的方法 | .NET 应用用 HTTP 库调用外部 REST-like API |
| 是否跨网络 | 否（通常） | 是：本地网络 / VPC / 互联网 |
| 类型安全时机 | **编译期安全（compile-time safe）**，由编程语言强制 | 运行期；依赖规范与契约测试 |
| 本书关注点 | 架构师常需要**把进程内 API 改造为进程外 API** | **本书主线** |

> [!warning] 易错点
> 进程外化带来的最大损失是**编译期安全消失**。补偿手段只有两个：**规范（specification）+ 测试（尤其契约测试）**。这就是为什么第 1 章讲规范、第 2 章讲契约测试，两者是因果关系而非并列关系。

#### 贯穿案例：Conference System（pxxv）

选择会议系统的原因：**领域容易被理解（easily recognizable）**，同时**又足够复杂**到能建模演化式架构。

业务功能：外部客户用它 **创建参会者账号（attendee account）**、**浏览可用的会议场次（sessions）**、**预订参会（book attendance）**。

##### C4 Context 图（Figure I-1，pxxv）

> [!info] 建议复习原书图表：第 xxv 页 - 图 I-1（C4 conference system context diagram）
> 该图把 Conference System 作为**一个整体黑盒**，外围是 Customer（外部客户）与之交互。
> 核心结论：**先给技术和非技术受众设定"上下文"**，再谈细节——架构讨论最常见的失败是**直接跳进低层细节而漏掉高层交互的上下文**；context 画错可能要用**数月工作**来纠正一个误解。

##### C4 Container 图（Figure I-2，pxxvi）

> [!info] 建议复习原书图表：第 xxvi 页 - 图 I-2（C4 container diagram）
> 展开黑盒后得到主要技术构件：**Customer → Web Application → Conference Application（API）→ Database（SQL）**。
> 核心结论：**从 API 视角看，最有趣的功能都在 Conference Application 这个容器内部**；数据流是 Web 应用调用 API、Conference 应用用 SQL 查后端数据库。

> [!note] 原书的一处"自我约定"（pxvi 页侧栏）
> 图 I-2 中 Conference Application 容器只标为 **"software（软件）"**，而通常 C4 container 会写清类型（如 "Java Spring Application"）。
> 原书刻意**避开技术细节**，除非技术细节有助于演示特定方案——理由是 **API 与现代应用的一大优势是解决方案空间的灵活性**。（复习时注意：这与"不要绑定语言"的前言承诺一致。）

##### C4 Component 图（Figure I-3，pxxvii）

> [!info] 建议复习原书图表：第 xxvii 页 - 图 I-3（C4 component diagram）
> Conference Application 容器内部有 **4 个主要组件 + 数据库**：**API Controller / Attendee / Booking / Session** + DB。
> 核心结论：**API Controller 是 front controller（前端控制器）模式的实现**——所有入站流量都先经过它，由它决定把请求路由到哪里，并负责**从线上网络表示（on the wire）marshaling 成代码中的对象**。**第 3 章的主题正是把这个 controller 挪到进程外（out of process）**，即演化为 API 网关。

四个组件职责：

| 组件 | 职责 |
|---|---|
| **API Controller** | 面对所有来自 UI 的入站流量，决定路由；负责网络表示 → 代码对象的 marshaling；是 in-process routing 的枢纽（junction point） |
| **Attendee** | 把请求翻译成查询，对 DB 执行 SQL（out of process 到数据库） |
| **Booking** | 同上，处理预订 |
| **Session** | 同上，处理场次 |
| **Database** | 重要组件，**可能强制实施关系约束**（例如 bookings 与 sessions 之间的约束） |

> [!warning] 易错点：数据库里的约束会"偷偷"变成跨服务耦合
> 原书特意指出数据库"可能强制关系（例如 booking 与 session 之间的约束）"。当第 8 章把 Attendee / Session 拆成独立服务时，**这些 DB 层约束就是最难拆的部分**。这是"拆单体先拆数据库约束"这一经验法则的来源。

##### 案例中的 API 类型（pxxvii）

| 交互 | 类型 | 说明 |
|---|---|---|
| Web Application → API Controller | **进程外** | 跨进程/跨网络 |
| API Controller → Attendee Component | **进程内** | 同一进程内的方法调用 |
| Conference Application 边界内的所有交互 | **进程内** | 由实现语言定义与约束，**编译期安全** |

##### 改造动因：三个业务诉求（pxxviii）

会议系统所有者提出 3 项改进，驱动架构变更：

1. **要做一个移动应用（mobile application）**；
2. **要做全球化**——一年办**几十场**会议而不是一场；为此要**集成外部 CFP（Call for Papers）系统**来管理演讲者与投稿；
3. **要下线下自建数据中心**，改在**有全球覆盖的云平台**上运行。

> [!note] 核心约束（一句话）
> 目标是在**不影响现有生产系统**、**不一刀切重写（not rewriting everything in one go）**的前提下完成迁移。
> 这条约束直接决定了第 8 章为什么选 **绞杀者模式**（Strangler Fig）而不是 big-bang 重写。

##### 从分层架构到 API 建模（pxxviii）

- 起点是典型**三层架构（three-tier）**：UI + 服务端处理层 + 数据存储。
- 要讨论演化式架构，需要一个**对"API 请求如何被组件处理"的抽象模型**，且该模型要同时适用于：**公有云 / 数据中心虚拟机 / 混合方式**。
- 抽象出流量之后，就能讨论 **API consumer 与 API service（也称 API producer）**之间的进程外交互。
- 对 **SOA** 与 [[微服务]] 架构而言，**建模 API 交互至关重要**：能否理解 API 流量与组件间通信风格，**决定了你得到的是"增强的解耦"还是"一场维护噩梦"**。

> [!note] "traffic patterns" 在本 book 中的特指（原书侧栏，pxxviii）
> 数据中心工程师用 traffic pattern 描述**数据中心内、底层应用之间**的网络交换；本书借用该词，但指的是**应用/API 层面的流量模式**——即**应用组之间的流（flows between groups of applications）**。

##### 案例演进第一步：把 Attendee 拆成独立服务（pxxviii）

> [!info] 建议复习原书图表：第 xxviii–xxix 页 - 图 I-4（C4 conference system context—evolutionary step）
> 把 Attendee 组件从"遗留 Conference 系统内的一个 package/module"重构成**独立服务**，于是系统出现**两条流量**：① 客户 ↔ 遗留 Conference 系统；② 遗留系统 ↔ Attendee 系统。
> 核心结论：**一次小小的演进步骤，就足以让"南北向 / 东西向"这两类流量同时出现在系统里**，从而引出两类完全不同的基础设施（网关 vs 服务网格）与安全要求。

**North–south traffic（南北向流量，pxxix）**

- 定义：客户（用 UI）经互联网发请求给遗留 Conference 系统的交互，代表 **ingress（入口）流**。
- 特征：这是**暴露在公网的点**。
- 安全要求：**任何处理南北向流量的组件都必须对客户端身份做具体检查（concrete checks about client identity），并在放行前包含适当的挑战（appropriate challenges）**。
- 对应章节：第 7 章详细讲南北向 API 流量的安全。

> [!warning] 原书脚注（pxxix，脚注 1）——一个很容易被忽略的真实风险
> 原书原文脚注：**"The intention is it will be the UI accessing the ingress point. However, it is open for potential exploit."**
> 即：**"设计意图是只有 UI 访问这个入口点，但它实际上是开放的，存在被利用的可能。"**
> 教训：**"只有我们自己的 App 会调"不是安全边界**。任何公网入口都必须假设会被任意客户端调用——这正是第 6 章威胁建模要破除的思维定式。

**East–west traffic（东西向流量，pxxx）**

- 定义：本例中"遗留 Conference 系统 ↔ Attendee 服务"的新交互，属于**服务到服务（service-to-service）**的通信，位于一组应用**内部**。
- 信任假设：**多数东西向流量（尤其源头在你更广泛的基础设施之内）可以在一定程度上被信任（trusted to some degree）**。
- 但原书紧接着强调：**即便可以信任流量来源，仍然有必要考虑保护东西向流量**（第 9 章 **零信任** 会进一步推翻"内网可信任"这一假设）。

**API 基础设施与流量模式（pxxx）**

| 流量类型 | 由谁控制 | 对应章节 |
|---|---|---|
| **North–south** | 一般由 **API网关** 控制 | 第 3 章 |
| **East–west** | 常由 [[Kubernetes]] / **服务网格** 等基础设施组件处理 | 第 4 章 |

- Kubernetes 与服务网格使用**网络抽象**来路由到服务，因此**要求服务运行在被管理的环境内**（managed environment）。
- 有些系统里东西向流量**由应用自身管理**，用**服务发现（service discovery）**技术定位其他系统。

> [!note] 核心考点：为什么"环境要求"是选型的关键
> 网关可以在应用外部署（对应用无侵入）；而服务网格/Kubernetes 要求**你的服务跑进被管理的环境**。这是第 4 章"要不要上服务网格"的决策分水岭，也是很多遗留系统**上不了服务网格**的根因。

##### 案例路线图（pxxx–xxxi）

| 章 | 案例里发生什么 |
|---|---|
| 第 1 章 | 设计与**规格化（specify）Attendee API**；讲**版本化**与**为性能建模交换（modeling exchanges）** |
| 第 2 章 | 用**契约测试 + 组件测试**验证 Attendee 服务行为；用 **Testcontainers** 做集成测试 |
| 第 3 章 | 用 API 网关把 Attendee 服务**暴露给消费者**；在 Kubernetes 上用网关演进会议系统 |
| 第 4 章 | 用服务网格把 **sessions 功能**从遗留系统中重构出来；网关/网格如何帮助**路由、可观测性、安全** |
| 第 5 章 | **特性开关（feature flagging）**避免"部署与发布耦合"；用 **Argo Rollouts** 为 Attendee 服务做发布 |
| 第 6 章 | 对 Attendee 服务做**威胁建模**，缓解 **OWASP** 相关风险 |
| 第 7 章 | Attendee 服务的**认证与授权**实现 |
| 第 8 章 | 确立 **Attendee 服务领域边界**，不同服务模式如何帮忙 |
| 第 9 章 | 云的采用：把 Attendee 服务**迁移上云**并考虑 **replatforming** |

> [!question] 自测
> 案例在第 8 章"确立 Attendee 领域边界"，但第 1 章就已经把它拆成独立服务了——为什么顺序是这样？
> 提示：**先拆（解耦部署），再定边界（解耦领域模型）**。物理拆分先行、领域边界随后澄清，是演化式架构的现实路径，而不是先画完美的限界上下文再动手。

#### 使用 C4 图（pxxxi）

原书立场：**C4 是向多样化干系人传达架构、上下文与交互的最佳文档标准**。

**为什么不用 UML？**

| 对比项 | UML | C4 |
|---|---|---|
| 表达力 | 提供**庞大的方言（extensive dialect）** | 提供**一组简化图**，作为不同细节层次的指南 |
| 现实问题 | 架构师与开发者**没把大部分 UML 记在脑子里**，很快退化成方框/圆/菱形 | 图的结构本身不需要先学一套语法 |
| 沟通成本 | 讨论技术内容之前，先要花力气搞懂图的结构 | 直接看图即懂 |
| 留存 | 很多图**只有在有人误用永久马克笔（而不是白板笔）时才被留在项目历史里** | 四层结构天然可归档 |

C4 三层（本书用到前三层）：

| 层次 | 图 | 受众 / 用途 | 本例 |
|---|---|---|---|
| 1 | **Context（上下文）** | **技术 + 非技术**受众；设定上下文，避免直接跳进低级细节 | 图 I-1 |
| 2 | **Container（容器）** | 技术性；描述架构中主要参与者的技术拆分。C4 中 container 定义为**"为了让整个系统工作而必须运行着的东西"**（例如 conference database） | 图 I-2 |
| 3 | **Component（组件）** | 定义每个容器内的**角色与职责**，以及内部交互；也是**代码库的地图**（新人入职时极有用） | 图 I-3 |
| 4 | Code（代码） | 本书未使用（为保持技术无关，用 package/module 一词） | — |

> [!tip] 一条值得记住的"上下文图价值论"
> 原书：**"考虑一下把系统上下文图搞错的后果——正确的概括可能省下数月的工作去纠正一个误解。"**（pxxxi）

#### 使用 **架构决策记录** ADR（pxxxii）

- 动机：软件架构中总有大量"必须绕开建"的约束（原书用英国 M62 高速公路绕过 Scott Hall Farm 的轶事说明：当地传说是地主"stubborn"不肯搬，50 年后的纪录片揭示真正原因是**地下的地质断层**）。
  - **寓意：当人们猜测"为什么这么做"时，就会出现谣言、笑话和批评。**
- 引 Michael Nygard（ADR 概念提出者）：*项目生命周期中最难追踪的事情之一，就是某些决策背后的动机。*

**ADR 的四个关键部分**

| 部分 | 内容 |
|---|---|
| **Status** | 创建时是 **proposed**，经讨论后通常变为 **accepted** 或 **rejected**；也可能后来被新 ADR **superseded** |
| **Context** | 设定场景，描述问题或决策所处的边界。**不是博客文章**，也不是详细描述（可先写博客再从 ADR 链接过去） |
| **Decision** | 明确写出**你打算做什么、怎么做** |
| **Consequences** | 所有决策都有后果或权衡（trade-offs），**有些后果搞错会极其昂贵** |

> [!note] 核心考点：ADR 的实践要点
> - 评审 ADR 时，要看的是：**你同不同意这个决策**，或者**是否存在没被考虑的替代方案**（有则可能导致 ADR 被 reject）。
> - **被拒绝的 ADR 也有很大价值**；多数团队选择**保持 ADR 不可变（immutable）**，以捕捉视角的变化。
> - ADR 最好放在**关键参与者能看到、能评论的地方**，以便推动其走向 accepted。
> - 何时写 ADR：最好**先有讨论，ADR 是团队集体思考的结果**；向更广泛社区发布可以获得团队之外的反馈。

##### 案例 ADR：ADR001 把 Attendee 从遗留会议系统拆出（表 I-1，pxxxiii）

| 字段 | 内容（原表要点） |
|---|---|
| **Status** | Proposed |
| **Context** | 会议所有者提出两个新重大特性，需要**在不扰动现有系统**的前提下实现：移动应用 + 与外部 CFP 系统集成。**移动应用与外部 CFP 系统都需要访问 attendees，以把用户登录到第三方服务**。 |
| **Decision** | 按图 I-4 做一次演进式拆分：把 Attendee 组件**拆成独立服务**。这样可以对 Attendee 服务做 **API-First 开发**，并允许该 API 被遗留 conference 服务调用；同时支持**未来让外部 CFP 系统直接访问** Attendee 服务获取用户信息。 |
| **Consequences** | ① 对 Attendee 服务的调用**变成进程外调用，可能引入延迟，需要测试**；② Attendee 服务**可能成为架构中的单点故障**，需要采取措施缓解；③ 由于规划了**多消费者模型**，必须保证良好的**设计、版本化与测试**，以减少意外的破坏性变更。 |

> [!warning] 原书笔误标注（表 I-1 Consequences）
> 原文写作 *"The call to the Attendee service will **not** be out of process and may introduce a latency..."*。
> 结合上下文（以及 Decision 明确说"拆成 standalone service"），此处 **`not` 应为衍文/笔误**，正确含义是"**该调用将是进程外调用**"。
> 本笔记按"是进程外调用"理解。**复习时以原书为准并注意这一处矛盾。**

> [!note] 三条后果恰好预告了后面三章
> - "引入延迟、需要测试" → 第 2 章（测试）+ 第 5 章（可观测性/发布）
> - "单点故障" → 第 3 章网关失败管理、第 5 章发布策略
> - "多消费者 + 破坏性变更" → 第 1 章版本化 + 第 2 章契约测试

#### Mastering API：ADR Guideline 格式（表 I-2，pxxxiv）

| 组成 | 含义 |
|---|---|
| **Decision** | 描述你在考虑本书某个方面时**可能需要做的决策** |
| **Discussion Points** | 帮助你识别做该决策时**应该开展的关键讨论** |
| **（经验/背景）** | 揭示一些可能影响该决策的作者经验，帮你识别**做决策所需的关键信息** |
| **Recommendations** | 给出**具体建议**，并解释**为什么**给出该建议 |

> [!tip] ADR Guideline 与 ADR 的关系
> - **ADR** 是*记录*（status/context/decision/consequences）。
> - **ADR Guideline** 是*清单*：当答案其实是"it depends"时，告诉你**它取决于什么**。
> 本书各章共出现约 10 处 ADR Guideline（第 1、2、3、4、5、7 章等），复习时可把它们单独抽出来当**选型 checklist**。

#### 导读小结（pxxxv）

- 架构是无终点的旅程，**API 可以在推动其演化中扮演重要角色**。
- API 是实现的抽象，可进程内也可进程外；架构师常处于**向进程外 API 演化**的位置——这是本书后续焦点。
- Conference 案例用于描述与解释概念；导读中已完成**一次小的演进步骤**（拆出 Attendee 服务）以响应即将到来的业务需求。
- 看到了 **C4 前三层的图**及其在分享/沟通架构中的重要性。
- **ADR** 提供有价值的决策记录，在项目生命周期中**兼具当下价值与历史价值**。
- 看到了全书将使用的 **ADR Guideline 结构**。

---

## Part I 设计、构建与测试 API

> [!abstract] Part I 主线
> Part I 回答两个问题：**API 长什么样（第 1 章：风格、规范、版本化）** 与 **怎么证明它是对的（第 2 章：测试策略与契约测试）**。
> 一句话：**用规范把"形状"固化下来，用测试把"语义/行为"固化下来**——规范只描述 shape，语义必须靠测试（尤其契约测试）来保证。

### 第 1 章 Design, Build, and Specify APIs（p3）

> [!abstract] 第 1 章主线
> 现代框架让"建一个服务"极快，但**建一个耐久（durable）的方案需要深思**。本章围绕 Attendee API 依次展开：
> **REST 基础 → Richardson 成熟度模型 → RPC/gRPC → GraphQL（简述）→ REST 标准与结构（集合/分页/过滤/错误）→ OpenAPI 规范与工具链 → 版本化（语义化版本 + 兼容性检测）→ 交换建模与格式选型 → 多规范并存的陷阱**。
> 最后的结论是**反直觉**的：**不是 REST vs gRPC，而是"给定情境下哪个更合适"**；并且**不要把 RPC 表示与 REST 表示互相生成**。

> [!tip] 章节定位
> 本章是全书的"词汇与规范基础"。后面所有章节都建立在本章的两个产出上：**一份机器可读的规范（OAS / .proto）** 与 **一套版本化规则**。

#### 案例：设计 Attendee API（p3）

- 导读中已决定把遗留会议系统向 API 驱动架构迁移；**第一步是新建一个 Attendee 服务，暴露配套的 Attendee API**。
- 设计时必须更广泛地考虑 **producer（生产者）与 consumer（消费者）之间的交换**，更重要的是**谁是生产者、谁是消费者**。
- Attendee team 拥有 producer，并维护**两种截然不同的关系**：

| 关系 | 归属 | 协作特征 | 设计含义 |
|---|---|---|---|
| **关系 A** | attendee team 拥有 producer，**遗留 conference team 拥有 consumer** | 两个团队关系紧密，结构变更**容易协调**；**强内聚（strong cohesion）**是可以达成的 | 可以容忍更紧的耦合、更快的协同变更 |
| **关系 B** | attendee team 拥有 producer，**外部 CFP 系统团队拥有 consumer** | 团队间有关系，但**任何变更都必须协调以免破坏集成**；需要**松耦合（loose coupling）**，**破坏性变更必须被谨慎管理** | 必须严格版本化、契约测试、向后兼容 |

> [!note] 核心考点：**耦合强度由"团队关系"决定，而不是由技术决定**
> 同一个 Attendee API，对内部遗留系统可以是"强内聚"的（可以 RPC、可以更紧耦合），对外部 CFP 则必须"松耦合"（REST + 严格版本化）。**同一服务对不同消费者采用不同耦合策略是合理的**——这是本章反复 "compare and contrast" 的轴心。

#### Introduction to REST（p4）

**REST = REpresentational State Transfer**，是一组**架构约束（architectural constraints）**，最常以 **HTTP** 作为底层传输协议来应用。完整定义见 Roy Fielding 的博士论文 *"Architectural Styles and the Design of Network-based Software Architectures"*。

> [!note] 核心考点：被视为 RESTful 必须满足的 5 条（原书 p4 列举，务必能默写）
> 1. **Producer-to-consumer 交互被建模**：producer 建模出**资源（resources）**，consumer 与之交互。
> 2. **请求是无状态的（stateless）**：producer **不缓存前一次请求的细节**；要在一给定资源上串起一串请求，**consumer 必须自己把所需信息发给 producer**。
> 3. **请求是可缓存的（cachable）**：producer 可以在合适处**向 consumer 提供提示（hints）**；在 HTTP 中通常由 **header** 中的信息提供。
> 4. **向 consumer 传达统一接口（uniform interface）**：动词（verbs）、资源（resources）等模式。
> 5. **分层系统（layered system）**：抽象掉 REST 接口背后的系统复杂性——**consumer 不应该知道也不应该关心它是在跟数据库还是其他服务交互**。

> [!warning] 易错点：无状态 = 服务端不保存客户端状态
> 原书侧栏强调：REST 实现起来相对直接，正因为 **client 与 server 的关系是无状态的——服务端不持久化任何客户端状态**。**客户端必须在后续请求中把上下文传回服务端**；例如 `http://mastering-api.com/attendees/1` 才会取到某个具体 attendee 的更多信息。
> 推论：**无状态 ⇒ 每个请求都要自带足够上下文 ⇒ 请求会变大、重复传输**，这正是后面讨论"gRPC/有状态 RPC 换取性能"的对照面。

#### Introduction to REST and HTTP by Example（p4）

原书约定：**`---` 分隔符之上是请求，之下是响应**。

```http
GET http://mastering-api.com/attendees
Accept: application/json
---
200 OK
Content-Type: application/json
{
    "displayName": "Jim",
    "id": 1
}
```

要点：

- `GET` 是 **method / verb（动词）**，描述对特定资源要执行的动作；本例资源是 `attendees`。
- **`Accept` header** 定义消费者希望取回的内容类型。REST 定义了 **body 中的表示（representation）** 概念，并允许**在 header 中定义表示元数据（representation metadata）**。
- 响应包含 **status code + message**，使 consumer 能判断服务端资源上操作的结果。本例 `200 OK` = 请求被 producer 成功处理。
- 响应 body 中返回包含 conference attendees 的 **JSON 表示**。

> [!warning] 易错点：内容类型要"可被消费者解析"，不是"技术上合法"就行
> 原书明确：很多内容类型从 REST 返回都是**合法**的，但必须考虑**该内容类型能否被 consumer 解析**。例如返回 `application/pdf` 是合法的，但**它无法被另一个系统轻易消费**。
> 判断标准不是"能不能返回"，而是"**消费者能不能程序化地用它**"。

#### The Richardson Maturity Model（p5）

来源：Leonard Richardson 在 **2008 年 QCon** 的演讲，总结了他审阅大量 REST API 的经验；Martin Fowler 也在博客上介绍过这套成熟度启发式（heuristics）。

> [!info] 建议复习原书图表：第 5 页 - 表 1-1（Richardson maturity heuristics）
> 该表把 REST API 的成熟度分为 **Level 0 HTTP/RPC → Level 1 Resources → Level 2 Verbs(Methods) → Level 3 Hypermedia Controls** 四级。
> 核心结论：**向 Level 2 迈进**能向消费者投射一个**可理解的资源模型 + 对该模型的恰当动作**，从而**降低耦合、隐藏后端服务的全部细节**；而 **Level 3 在现代 RESTful HTTP 服务中很少使用**。

| Level | 名称 | 内容（原表要点） | Attendee 例子 |
|---|---|---|---|
| **Level 0** | **HTTP / RPC** | API 建立在 HTTP 之上，但**只有一个 URI**，不用动词表达意图。**本质上是"跑在 REST 协议上的 RPC 实现"** | 只有一个 `/attendees` 端点做交换 |
| **Level 1** | **Resources** | 引入**资源**的概念，开始在 URI 上下文中建模资源。Martin Fowler 把它类比为面向对象世界里**引入 identity（标识）** | 增加 `GET /attendees/1` 返回特定 attendee |
| **Level 2** | **Verbs（Methods）** | 正确建模**多个资源 URI**，并**根据对服务端资源的影响**用不同的请求方法（HTTP 动词）访问。Level 2 的 API **可以保证 GET 不影响服务端状态**，并在**同一资源 URI 上呈现多个操作** | 增加 `DELETE /attendees/1`、`PUT /attendees/1` |
| **Level 3** | **Hypermedia Controls** | REST 设计的**典范（epitome）**：通过 **HATEOAS（Hypertext As The Engine Of Application State）** 实现**可导航的 API** | `GET /attendees/1` 的响应里**包含对该对象可执行的所有动作**（更新/删除 attendee，以及客户端要调用什么才能做到） |

**为什么 Level 3 很少被用（原书明确列举）：**

- 虽然导航对**灵活的 UI 风格系统**有益，但**不适合服务间（interservice）API 调用**；
- 使用 HATEOAS 会变成**chatty（啰嗦/多次往返）的体验**；
- 而且常被**"在编程时预先拿到一份完整的可能交互规范"**这一做法**短路（short-circuited）**掉。

> [!note] 关键结论（p5 末）
> - 设计 API 交换时**必须考虑** Richardson 的各成熟度等级。
> - **向 Level 2 迈进** ⇒ 可理解的资源模型 + 恰当动作 ⇒ **减少耦合 + 隐藏后端细节**；后面会看到**这个抽象如何被应用到版本化上**。
> - 选型落地：
>   - **消费者是 CFP 团队** ⇒ 建模成**低耦合**并投射 **RESTful 模型**是个好起点。
>   - **消费者是遗留 conference 团队** ⇒ 也可以选 RESTful，但**还有 RPC 这个选项**。

#### Introduction to Remote Procedure Call (RPC) APIs（p6）

**RPC 定义**：在一个进程中调用一个方法，但让**代码在另一个进程中执行**。

| 对比 | REST | RPC |
|---|---|---|
| 暴露什么 | 投射**领域模型（model of the domain）**，向 consumer 提供**对底层技术的抽象** | **把一个进程中的方法暴露出来**，允许被另一个进程**直接调用** |
| 状态 | **按定义是无状态的** | **取决于实现**，某些 RPC 集成会在交换中**累积状态（build up state）** |
| 建模粒度 | 资源 + 统一接口 | **方法级（method level）**的精确功能 |
| 耦合 | 较低 | 状态可选性可能导致 **producer/consumer 之间耦合更高** |

> [!note] 关键结论：耦合不总是坏事
> 原书原话：**"Coupling is not always a bad thing, especially in east–west services where performance is a key consideration."**
> 累积状态带来**高性能的便利**，代价是**可靠性与路由复杂性的潜在损失**。**东西向服务里性能是关键考量时，紧耦合是可接受的权衡。**

**gRPC**（p6）：

- 现代的、**开源**、**高性能** RPC；由 **Linux Foundation** 托管；是**跨大多数平台的 RPC 事实标准**。

> [!info] 建议复习原书图表：第 6 页 - 图 1-1（Example C4 component diagram using gRPC）
> 该图展示**遗留 conference 服务调用 Attendee 服务上的远程方法**：Attendee 服务启动后**在指定端口暴露一个 gRPC server**；客户端侧（遗留 conference 服务）用 **stub** 把"发起远程调用"的复杂性抽象进库里。
> 核心结论：**gRPC 要求一份 schema 来完整覆盖 producer 与 consumer 之间的交互**——没有 schema 就没有 stub，也就没有跨语言调用。

#### A Brief Mention of GraphQL（p7）

原书对 GraphQL 的定位：**补充性技术（complementary technology），也可视为构建整个 API 生态的一种完整方案**。

**它解决什么问题：**

- RPC：提供对 producer **一系列独立函数**的访问，但**通常不向消费者扩展模型或抽象**。
- REST：为 producer **单个 API** 扩展出资源模型。可以用 API 网关在同一 base URL 上提供多个 API（第 3 章详述），但这样**消费者必须顺序查询**才能在客户端拼出状态，且**必须理解所有参与查询的服务的结构**。
- 如果消费者**只关心响应中字段的一个子集**，这种做法是**浪费的**。
- **移动设备受限于更小的屏幕与网络可用性 ⇒ GraphQL 在这种场景下极佳。**

**GraphQL 的机制：**

- 在既有服务、数据存储与 API 之上**引入一个技术层**，提供**查询语言**以跨多个来源查询。
- 客户端可以**精确要求所需字段**，包括**跨多个 API 的字段**。
- 使用 **GraphQL schema language** 规定各 API 中的类型**以及 API 之间如何组合**。
- **一大优势：引入 GraphQL schema 后可以在所有 API 之上提供"单一版本（a single version）"，从而消除消费侧可能很复杂的版本管理需求。**

**适用场景（原书列举）：**

| 适用 | 说明 |
|---|---|
| 消费者需要对**广泛互联的服务**做**统一的 API 访问** | schema 提供连接并**扩展领域模型**，让客户**精确指定所需** |
| **建模用户界面** | 效果极好 |
| **报表系统 / 数据仓库型系统** | 效果极好 |
| **大量数据分散在不同子系统中** | GraphQL 能**理想地抽象掉内部系统复杂性** |

> [!tip] 一条重要的实践建议（p7）
> 可以把 GraphQL 放在既有遗留系统之上作为 **facade 隐藏复杂性**；但**把 GraphQL 架在一层"设计良好的 API"之上，往往让这个 facade 更容易实现和维护**。
> 反过来说：**GraphQL 不是糟糕 API 的遮羞布**——底层 API 质量差，facade 会很难写、很难养。

> [!info] 原书推荐延伸阅读
> *Learning GraphQL*（O'Reilly）与 *GraphQL in Action*（O'Reilly）。

#### REST API Standards and Structure（p8）

**为什么需要标准？** REST 规则非常基础，**实现与设计基本留给开发者自行发挥**。例如：错误该怎么传达？分页怎么实现？**如何避免不小心建出一个兼容性频繁被破坏的 API？**

- 原书选择 **Microsoft REST API Guidelines** 作为讨论设计的依据——它是一套**被开源出来的内部指南**。
- 该指南使用 **RFC-2119** 定义的术语：**MUST / SHOULD / SHOULD NOT / MUST NOT** 等，让开发者判断要求**是可选还是强制**。
- 原书在 GitHub 页面维护了一份**开放的 API 标准清单**，欢迎 PR 补充。

> [!note] 核心考点：RFC-2119 术语是"可执行的标准语言"
> 用 MUST/SHOULD 写规范的好处是**评审与合规检查可以机械化**：MUST 违反 = 不合格；SHOULD 违反 = 需要书面理由。这是把"风格指南"变成"可检查的契约"的关键。

##### 创建资源：POST 与 Location（p9）

```http
POST http://mastering-api.com/attendees
{
    "displayName": "Jim",
    "givenName": "James",
    "surname": "Gough",
    "email": "jim@mastering-api.com"
}
---
201 CREATED
Location: http://mastering-api.com/attendees/1
```

- **新增资源用 POST**；`Location` header 揭示**服务端新建资源的位置**；本 API 建模了一个**用户唯一 ID**。
- 也可以用 `email` 当唯一 ID，但 **Microsoft REST API Guidelines 第 7.9 节建议：PII（个人可识别信息）不应出现在 URL 中**。

> [!warning] 易错点：为什么 PII 不能进 URL
> 原书侧栏给出的理由：**路径（path）或查询参数（query parameter）可能被无意中缓存在网络中——例如服务端日志或其他地方**。
> 一旦进了 URL，就会进入：浏览器历史、CDN 缓存、代理日志、APM/链路追踪、Referer 头……**这是"设计阶段决定泄露面"的典型例子**。

##### 命名（Naming，p9）

- 命名困难的原因：正如"API Versioning"（p15）将讨论的，**改一个名字这么简单的事就可能破坏兼容性**。
- Microsoft 指南给出一份**应该使用的标准名称的短清单**；但**团队应当扩展它，形成一份通用领域数据字典（common domain data dictionary）来补充标准**。
- 组织层面：**在多个 API 之间提供一致性**能呈现一种**统一性（uniformity）**，使消费者能够理解并连接响应。
- **某些领域可能已有广为人知的术语——直接用它们！**

> [!tip] 实践建议
> "统一命名 + 领域数据字典"是**跨 API 一致性**的地基。它带来的收益与 GraphQL 的 schema 类似：**让消费者能把不同 API 的响应拼起来**。

##### Collections and Pagination（p10）

**方案 A：直接返回原始数组**

```http
GET http://mastering-api.com/attendees
---
200 OK
[
    {
        "displayName": "Jim",
        "givenName": "James",
        "surname": "Gough",
        "email": "jim@mastering-api.com",
        "id": 1,
    },
    ...
]
```

**方案 B（推荐）：把数组嵌套进对象**

```http
GET http://mastering-api.com/attendees
---
200 OK
{
    "value": [
        {
            "displayName": "Jim",
            "givenName": "James",
            "surname": "Gough",
            "email": "jim@mastering-api.com",
            "id": 1,
        }
    ],
    "@nextLink": "{opaqueUrl}"
}
```

> [!note] 核心考点（务必记住这一条）
> **为什么一开始就要把数组包进对象？** 因为这样才能建模**更大的集合与分页（pagination）**。
> 分页 = **返回部分结果 + 提供"消费者如何请求下一批结果"的指示**。
> 这是**事后诸葛亮的收益**：如果一开始返回数组，后来为了加一个 `@nextLink`（标准推荐的做法）而**从数组改成对象，就会破坏兼容性**。
> ⇒ **结论：集合响应一开始就返回对象（如 `{"value":[...]}`），为分页预留扩展位。**

> [!warning] 易错点
> 注意 `@nextLink` 的值是 **`{opaqueUrl}`（不透明 URL）**——消费者**不应该解析它**，只应该原样使用。这样服务端才能自由改变分页实现（游标/offset/加密 token）而不破坏消费者。**把分页游标做成"不透明字符串"是防兼容破裂的关键设计。**

##### Filtering Collections（p10）

- 当集合变大，**除了分页还需要过滤**。
- 过滤标准在 REST 内提供一套**表达式语言（expression language）**，基于 **OData 标准**来标准化过滤查询的行为。

```http
GET http://mastering-api.com/attendees?$filter=displayName eq 'Jim'
```

- **不必一开始就实现全部过滤与搜索功能**；但**按标准设计 API，可以让开发者在不破坏消费者兼容性的前提下支持不断演进的 API 架构**。
- 原书补充：**过滤与查询是 GraphQL 非常擅长的领域**，尤其当**跨多个服务的查询与过滤**变得相关时。

##### Error Handling（p11）

> [!note] 核心考点：错误契约的三条原则
> 1. **错误标准应提前定义并与各 producer 共享，以提供一致性**。
> 2. **错误必须向消费者准确描述请求到底哪里出了问题**——这样才能**避免为 API 增加所需的支持成本**。
> 3. 指南原话：**"For non-success conditions, developers SHOULD be able to write one piece of code that handles errors consistently."**
>    （对于非成功条件，开发者**应该能够只写一段代码**就一致地处理错误。）

**状态码语义（原书 p11 列举）**

| 状态码段 | 含义 | 消费者行为 |
|---|---|---|
| **2xx** | 成功 | — |
| **3xx** | 重定向 | **一些消费库实现会主动跟随（actively followed）**，使 provider 能够重定位并访问外部资源 |
| **4xx** | **客户端错误** | 此时 **message 字段的内容对开发者/终端用户极其有用** |
| **5xx** | **服务端失败** | **一些客户端库会对这类失败自动重试** |

> [!warning] 易错点 1：不要用 2xx 包裹错误
> 原书点名批评：**"我们见过很多 API 在 body 里返回错误，同时用一个表示成功的 2xx 响应。"**
> 为什么必须提供准确状态码：**消费者经常会围绕响应中的状态码构建逻辑**。用 2xx 包错误会直接击穿所有基于状态码的通用错误处理、重试与监控。

> [!warning] 易错点 2：必须明确"意外失败时到底发生了什么"
> 原书举例：**在支付系统里，一个 500 到底意味着"支付已经成功"还是"没有成功"？**
> ⇒ 在设计阶段就要**考虑并文档化**这一点。这是**错误语义（semantics）而非错误格式**的问题——规范描述不了它，只能靠设计与文档。

> [!warning] 易错点 3：不要把堆栈等敏感信息回给外部消费者
> 原书侧栏：**确保发回外部消费者的错误消息不包含 stack trace 和其他敏感信息**——这些信息会帮助企图攻破系统的黑客。
> 折中做法：Microsoft 指南的错误结构里有 **`InnerError`** 的概念，**可用于放置更详细的堆栈/问题描述**，这对调试极有帮助，但**必须在对外之前被剥离（stripped）**。

##### ADR Guideline: Choosing an API Standard（表 1-2，p12）

| 组成 | 内容 |
|---|---|
| **Decision** | 我们应该采用哪个 API 标准？ |
| **Discussion Points** | • 组织内**是否已有其他标准**？我们能把它们**扩展到外部消费者**吗？<br>• 我们是否正在使用**需要暴露给消费者的第三方 API**（例如身份服务），而它们**已有标准**？<br>• **没有标准**对消费者的影响是什么样的？ |
| **Recommendations** | • 选择**最匹配组织文化**以及**你已有的 API 存量格式**的 API 标准。<br>• 准备好**演进并补充**任何领域/行业特定的修订。<br>• **尽早开始**，以免之后为了一致性而不得不破坏兼容性。<br>• **批判性审视既有 API**：它们的格式是消费者能理解的，还是需要付出更多努力才能提供内容？ |

> [!tip] 这张表的最佳用法
> 把它当作**"组织级 API 标准立项"checklist**。第 4 条（"批判性审视既有 API"）最容易被跳过——**把历史 API 当标准，等于把技术债固化成规范**。

#### Specifying REST APIs Using [[OpenAPI]]（p12）

**背景与动机：**

- **API marketplace（API 市场）**：向消费者提供**公开或私有**的 API 列表。开发者可以浏览文档，**在浏览器里快速试用 API**以探索其行为与功能。公开/私有 API 市场把 REST API **显著地推到了消费者面前**。
- REST API 的成功由**技术格局**以及**客户端与服务器的低准入门槛**共同驱动。
- 随着 API 数量增长，**很快就需要一种机制把 API 的形状（shape）与结构（structure）共享给消费者**。这就是 **OpenAPI Initiative** 由 API 行业领袖成立、并制定 **OpenAPI Specification（OAS）** 的原因。
- **Swagger 是 OpenAPI 规范最初的参考实现**；现在大多数工具已**收敛到使用 OpenAPI**。

> [!note] 核心考点：OAS 里到底有什么（原书 p12 列举）
> OAS 是 API 的 **JSON 或 YAML 表示**，描述：
> 1. **结构（structure）**；
> 2. **交换的领域对象（domain objects）**；
> 3. **API 的任何安全要求（security requirements）**；
> 4. 除结构外的**元数据**：**法律/许可要求（legal or licensing requirements）**；
> 5. **文档与示例（documentation and examples）**，对消费 API 的开发者很有用。
>
> 原书强调：**OAS 是围绕现代 REST API 的一个重要概念，许多工具与产品都围绕它的使用而被构建出来。**

#### Practical Application of OpenAPI Specifications（p13）

原书建议参考 **OpenAPI.Tools** 上记录的完整开源/闭源工具清单。

##### Code Generation（p13）

- OAS 最有用的特性之一：**生成消费 API 的客户端代码**。因为 OAS 里可以包含**服务器的完整信息、安全信息以及 API 结构本身**，据此可以生成一系列 **model 与 service 对象**来表示并调用 API。
- **OpenAPI Generator** 项目支持广泛的语言与工具链：
  - Java：可选 **Spring** 或 **JAX-RS**；
  - TypeScript：可选 **TypeScript + 你喜欢的框架**。
- **也可以从 OAS 生成 API 实现端的服务端 stub。**

> [!question] 自测：规范优先（spec-first）还是代码优先（code-first）？
> 原书提出这个重要问题："**应该先有规范还是先有服务端代码？**"
> 原书的回答倾向（结合 p13 与第 2 章）：**OAS 单独的局限在于它只传达 API 的"形状"（shape），并不完整建模 API 在不同条件下的语义（semantics）或期望行为（expected behavior）**。
> 因此：**如果要对外提供 API，必须对"行为的范围"进行建模并测试**，以免之后不得不大幅改动 API。

> [!note] 核心结论：抽象的价值在于"能随意重构背后实现"
> 原书原话要点：**API 应从消费者视角设计，并考虑"抽象底层表示以减少耦合"这一要求。重要的是能够在幕后自由重构组件而不破坏 API 兼容性，否则 API 抽象就失去了价值。**
> ⇒ 这条也是**契约测试**存在的理由（第 2 章）。

##### OpenAPI Validation（p13）

- 用途：**校验交换内容**，确保 **request 与 response 符合规范预期**。
- 初看似乎没必要（"代码都生成了，交换难道还会错？"）——但**一个实际应用是在保护 API 与 API 基础设施**：
  - 很多组织采用**分区架构（zonal architecture）**，用 **DMZ（隔离区）** 来 Shield 网络免受入站流量影响；
  - **一个有用的特性是在 DMZ 里检查消息，如果不符合规范就终止（terminate）流量**。（第 6 章详述安全。）

**工具：Atlassian 开源的 `swagger-request-validator`**

- 能校验 **JSON REST 内容**；
- 项目带有适配器，可**与多种 mocking 与测试框架集成**，以确保测试时 **API 规范被遵守**；
- 提供 **`OpenApiInteractionValidator`**，用于对一次交换生成 **`ValidationReport`**。

```java
// 用规范的位置创建一个"交互校验器"
// base path override 很有用：当校验器运行在会改写路径的网关/代理之后时需要它
final OpenApiInteractionValidator validator = OpenApiInteractionValidator
        .createForSpecificationUrl(specUrl)
        .withBasePathOverride(basePathOverride)
        .build;                      // 注：原文如此（缺少 ()，实际调用应为 .build()）
// Request 与 Response 对象可以被转换，或用 builder 创建
final ValidationReport report = validator.validate(request, response);
if (report.hasErrors()) {
    // 捕获或处理错误信息
}
```

> [!warning] 原书代码笔误标注
> 上述代码片段中 `.build` **缺少括号**；`OpenApiInteractionValidator` 的 Builder 用法实际应为 `.build()`。此处按原文保留并标注。

> [!note] 关键结论：规范校验可以下沉到基础设施
> 把 OAS 校验放在 **DMZ / 网关**层，意味着**不符合规范的请求在到达业务服务之前就被拒绝**。这把"输入校验"从应用代码提升为**平台能力**——是第 3 章"网关职责"与第 6 章"安全"的交叉点。

##### Examples and Mocking（p14）

- OAS 可以为规范中的各 path **提供示例响应**；示例对文档很有用，帮助开发者理解**期望的 API 行为**。
- 一些产品开始**用示例让用户查询 API 并从 mock 服务返回示例响应**——这在 **developer portal（开发者门户）**这类功能里非常有用：开发者可以浏览文档并调用 API。
- mock 与示例的另一大用途：**在承诺构建服务之前，让 producer 与 consumer 之间共享想法**。
  - 原书金句：**"能够'试用'API，往往比试图评审一份规范是否满足你的需求更有价值。"**

> [!warning] 易错点：示例是"字符串"，会悄悄腐化
> OAS 中 examples 这一段**本质上是一个字符串**（为了能建模 XML/JSON 等），因此**示例可能与它所对应的 request/response 组件不一致**。
> 解决方案：**`openapi-examples-validator`** 会校验示例是否与对应组件的 OAS 匹配。

##### Detecting Changes（p15）

- OAS 还可以**帮助检测 API 的变更**；作为 **DevOps 流水线的一部分**极其有用。
- **检测向后兼容性（backward compatibility）非常重要**——但首先需要更深入地理解 API 版本化。

> [!tip] 完整工具链（第 1 章可落地清单）
> | 环节 | 工具 | 作用 |
> |---|---|---|
> | 代码生成 | **OpenAPI Generator** | 从 OAS 生成客户端 SDK / 服务端 stub（Spring、JAX-RS、TypeScript 等） |
> | 运行时校验 | **swagger-request-validator**（Atlassian） | DMZ 中校验 request/response 是否符合 OAS |
> | 示例校验 | **openapi-examples-validator** | 校验 OAS 中的 examples 是否与 schema 一致 |
> | 变更检测 | **openapi-diff**（OpenAPITools） | 对比两份 OAS，判定是否破坏向后兼容 |
> | 规范转换 | **openapi2proto** / **grpc-gateway** | OAS ↔ .proto 互转（**有坑，见后文**） |
> | 工具索引 | **OpenAPI.Tools** | 全部开源/闭源 OAS 工具清单 |

#### API Versioning（p15）

**问题起点**：共享 OAS 带来了集成速度的优势；但当**多个消费者**开始基于该 API 运行时，**API 发生变更、或某个消费者要求新增特性**时会怎样？

**先做一个对照**：如果这是一个**编译期打包进应用的库**，那么库的任何变更都会被打包成**新版本**；**在代码被重新编译并针对新版本测试之前，生产应用不会受影响**。
而 **API 是运行中的服务**，因此变更时有三个立即可用的升级选项：

| 选项 | 做法 | 对消费者 | 对生产者 |
|---|---|---|---|
| **① 发布新版本并部署到新位置** | 老应用继续跑在老版本 API 上 | **友好**：只有需要新特性的消费者才升级到新位置/新 API | **负担重**：API 所有者必须**维护和管理多个版本的 API**，包括任何必要的补丁与缺陷修复 |
| **② 发布向后兼容的新版本** | 允许**追加式（additive）**变更，不影响现有用户 | **无需改动** | 需要考虑**升级期间新旧版本的停机或可用性**；**哪怕只是修正一个错误字段名这么小的 bugfix，也会破坏兼容性** |
| **③ 破坏与旧 API 的兼容性，所有消费者必须升级** | lockstep 变更 | 会在生产环境**意外地出问题** | 可能**无法避免**；这类变更会触发**需要协调停机时间的全系统 lockstep 变更** |

> [!warning] 原书脚注（p15，脚注 1）
> 针对选项 ③，原书脚注：**"We have been in this situation many times, usually first thing on a Monday!"**（我们多次身处这种境地，通常还是在周一早上！）
> 这是**作者的真实经验吐槽**：破坏兼容性最典型的后果就是**周一早上生产事故**。

> [!note] 核心结论（p15 末）
> 三种升级选项**各有优点，也都给消费者或生产者带来缺点**。**现实是我们希望能够同时支持这三种选项的组合**，为此必须**引入关于版本化以及如何向消费者暴露版本的规则**。

##### Semantic Versioning（语义化版本，p16）

语义化版本给出一个可用于 REST API 的方案，以实现上述三种升级选项的**组合**。

**规则（必须能默写）：**

| 版本位 | 定义 | 消费者行为 |
|---|---|---|
| **Major（主版本）** | 引入**与之前版本不兼容的变更** | 在 API 平台中，**升级到新主版本是消费者的主动决策**；很可能需要**迁移指南（migration guide）**并**跟踪各消费者的升级进度** |
| **Minor（次版本）** | 引入**向后兼容的变更** | 在 API 服务平台中，**消费者可以无条件接收次版本，无需在客户端做主动变更** |
| **Patch（补丁版本）** | **不改变也不引入新功能**，仅用于对既有 Major.Minor 功能做 **bug fix** | 无需变更 |

- 格式：**`Major.Minor.Patch`**。例：`1.5.1` = 主版本 1、次版本 5、补丁升级 1。
- **第 5 章会把语义化版本与 API 生命周期（API lifecycle）和发布（releases）联系起来。**

> [!tip] 与"三种升级选项"的映射
> - 选项 ①（新位置新版本）⇔ **Major**
> - 选项 ②（向后兼容）⇔ **Minor**（以及 Patch）
> - 选项 ③（破坏兼容）⇔ **Major**，但用**迁移指南 + 跟踪**来把 lockstep 变成渐进

##### OpenAPI Specification and Versioning（p16）

用 **Attendee API 规范**演示**破坏性变更**与**非破坏性变更**；对比工具选用 **`openapi-diff`**（OpenAPITools）。

**破坏性变更：把 `givenName` 改名为 `firstName`**（消费者期望解析 `givenName`，而不是 `firstName`）

```bash
$ docker run --rm -t \
   -v $(pwd):/specs:ro \
   openapitools/openapi-diff:latest /specs/original.json /specs/first-name.json
==========================================================================
...
- GET    /attendees
  Return Type:
    - Changed 200 OK
      Media types:
        - Changed */*
          Schema: Broken compatibility
          Missing property: [n].givenName (string)
--------------------------------------------------------------------------
--                                Result                                --
--------------------------------------------------------------------------
                 API changes broke backward compatibility
--------------------------------------------------------------------------
```

**非破坏性变更：给 `/attendees` 返回类型新增一个 `age` 字段**

```bash
$ docker run --rm -t \
 -v $(pwd):/specs:ro \
 openapitools/openapi-diff:latest --info /specs/original.json /specs/age.json
==========================================================================
...
- GET    /attendees
  Return Type:
    - Changed 200 OK
      Media types:
        - Changed */*
          Schema: Backward compatible
--------------------------------------------------------------------------
--                                Result                                --
--------------------------------------------------------------------------
                   API changes are backward compatible
--------------------------------------------------------------------------
```

> [!note] 核心考点：向后兼容性规则（从上面两个例子 + gRPC 部分归纳）
> **✅ 向后兼容（可走 Minor）：**
> - 在响应中**新增字段**（如新增 `age`）
> - （gRPC）新增 service、新增 method、给 message **新增非必填字段**
>
> **❌ 破坏兼容（必须走 Major）：**
> - **重命名字段**（`givenName` → `firstName`）
> - **删除字段**
> - **修改字段数据类型**
> - **把新增字段设为必填**（gRPC 场景）
> - **（gRPC）改变字段编号（field number）**——因为字段编号用于在线上标识字段
> - **（REST）把数组改成对象**以加分页（这正是为什么一开始就该用对象）

> [!warning] 易错点：工具的 OpenAPI 版本敏感性（原书侧栏，p17）
> 原书明确警告：**"工具通常是 OpenAPI 版本特定的，因此务必检查工具是否支持你正在使用的规范版本。在前面的例子里，我们用一份更早版本的规范跑 diff 工具，结果没有检测到破坏性变更。"**
> 另一条脚注（p17，脚注 2）：**运行时的 OpenAPI 规范校验有助于实施更严格的（greater strictness）约束。**
> ⇒ **教训：把 openapi-diff 接进 CI 之前，先验证它对你的 OAS 版本（2 vs 3）确实生效**，否则 CI 会给你虚假的安全感。

#### Implementing RPC with gRPC（p18）

- **东西向服务（如 Attendee）往往流量更高**，可以实现为跨架构使用的微服务。
- **gRPC 可能比 REST 更适合东西向服务**，原因是**更小的数据传输量与生态内的速度**。
- **但：任何性能决策都必须被度量（measured）后才能形成判断。**

> [!warning] 易错点：不要凭信仰选型
> 原书在这里的态度非常克制：**"Any performance decisions should always be measured in order to be informed."** 不要因为"gRPC 快"就全量替换 REST。

**用 Spring Boot Starter 快速创建 gRPC server：**

```protobuf
syntax = "proto3";
option java_multiple_files = true;
package com.masteringapi.attendees.grpc.server;

message AttendeesRequest {          // 空请求
}
message Attendee {
  int32 id = 1;                     // 字段编号 1 —— 决定线上布局，不可随意改
  string givenName = 2;
  string surname = 3;
  string email = 4;
}
message AttendeeResponse {
  repeated Attendee attendees = 1;  // repeated = 列表
}
service AttendeesService {
  rpc getAttendees(AttendeesRequest) returns (AttendeeResponse);
}
```

- `attendees` .proto 定义了**一个空请求**并返回**一个 repeated Attendee 响应**。
- **在用于二进制表示的协议中，位置与顺序（position and order）是关键的**，因为它们**决定消息的布局（layout of the message）**。

**gRPC 的兼容性规则（务必记住）：**

| 操作 | 是否向后兼容 | 说明 |
|---|---|---|
| 新增 service | ✅ 兼容 | — |
| 新增 method | ✅ 兼容 | — |
| 给 message 新增字段 | ✅ 兼容（**但有限制**） | **新增字段绝不能是必填字段（mandatory）**，否则破坏向后兼容 |
| 删除字段 | ❌ 破坏 | — |
| 重命名字段 | ❌ 破坏 | — |
| 修改字段数据类型 | ❌ 破坏 | — |
| **修改字段编号** | ❌ 破坏 | **字段编号用于在线上标识字段（identify fields on the wire）** |

> [!note] 核心考点：gRPC vs OpenAPI 的"严格度"差异（原书 p19 明确对比）
> - **gRPC 编码的限制意味着定义必须非常具体（very specific）**。
> - **REST 与 OpenAPI 则相当宽容（quite forgiving），因为规范只是一份指南（only a guide）**：**额外的字段与顺序在 OpenAPI 中都无关紧要**。
> - ⇒ **正因为 OpenAPI 宽容，版本化与兼容性在 gRPC 中更重要**（即 gRPC 侧更容易一改就坏）。
> - 原书脚注（p19，脚注 2）：**运行时的 OpenAPI 规范校验有助于实施更严格的约束**（即可以用运行时校验来弥补 OAS 的宽容）。

**Java 服务端实现（在生成的 gRPC server 类上实现行为）：**

```java
@GrpcService
public class AttendeesServiceImpl extends
    AttendeesServiceGrpc.AttendeesServiceImplBase {
    @Override
    public void getAttendees(AttendeesRequest request,
        StreamObserver<AttendeeResponse> responseObserver) {
          AttendeeResponse.Builder responseBuilder
              = AttendeeResponse.newBuilder();
          //populate response
          responseObserver.onNext(responseBuilder.build());
          responseObserver.onCompleted();
    }
}
```

**调试与调用：**

- **gRPC 无法直接从浏览器查询**（需要额外库）；但可以安装 **gRPC UI** 用浏览器测试。
- **`grpcurl`** 提供命令行工具：

```bash
$ grpcurl -plaintext localhost:9090 \
    com.masteringapi.attendees.grpc.server.AttendeesService/getAttendees
{
  "attendees": [
    {
      "id": 1,
      "givenName": "Jim",
      "surname": "Gough",
      "email": "gough@mail.com"
    }
  ]
}
```

> [!note] 关键结论（p20）
> gRPC 给了我们另一种查询服务的方式，并**为消费者定义了一份规范以便生成代码**。**gRPC 的规范比 OpenAPI 更严格（more strict），并要求消费者理解方法/内部细节（methods/internals）。**

#### Modeling Exchanges and Choosing an API Format（p20）

出发点：**流量模式（traffic patterns）是决定"针对当前问题该用哪种 API 格式"的重要因素**。
当我们**对微服务架构内的服务与交换拥有完全控制权**时，就可以做出**面对外部消费者时无法做出的妥协（compromises）**。

> [!note] 核心考点：为什么东西向性能比南北向更关键
> - **南北向交换**：流量源自 producer 环境之外，通常**经由互联网**；**互联网引入高度延迟**，API 架构必须始终考虑**每个服务的复合效应（compounding effects）**。
> - **在微服务架构中，一个南北向请求很可能牵涉多次东西向交换**。
> - ⇒ **高东西向流量交换必须高效，以避免级联减速（cascading slow-downs）传播回消费者。**

##### High-Traffic Services（p20）

- 本例中 **Attendees 是一个中心服务**：在微服务架构里，各组件会保存 `attendeeId`；提供给消费者的 API 可能会去 Attendee 服务取数据；**在规模上它会是一个高流量组件**。
- 如果服务间交换频率高，**payload 大小带来的网络传输成本**，以及**一种协议相对另一种协议的局限**，**会随着使用量增长而更加显著**。
- 成本可能表现为：**每次传输的金钱成本**，或**消息到达目的地所花费的总时间**。

##### Large Exchange Payloads（p20）

- **大 payload** 也会成为 API 交换中的挑战，并且**容易降低跨线路的传输性能**。
- **JSON over REST 是人类可读的，并且往往比固定或二进制表示更冗长（more verbose），从而推高 payload 大小**。

> [!warning] 反直觉结论：别再拿"人类可读"当用 JSON 的理由（原书侧栏，p21）
> 原书明确点名这是一个**常见误解（common misconception）**：
> - "人类可读性"常被当作在数据传输中使用 JSON 的**首要理由**；
> - 但**"开发者需要读一条消息的次数" vs "性能考量"** 这个权衡，**在现代 tracing 工具面前并不成立**；
> - 而且**大型 JSON 文件很少会被从头读到尾**；
> - **更好的日志与错误处理就能化解"人类可读"这一论据**。
>
> ⇒ **结论：可读性是运维手段（日志/tracing）解决的问题，不是传输格式该承担的成本。**

- 另一个因素：**组件把消息内容解析成语言级领域对象所花的时间**。**解析数据格式的性能随服务实现语言差异巨大**；例如**许多传统服务端语言处理 JSON 相比二进制表示会更吃力**。
- ⇒ **选型时应把"解析开销"纳入考量**。

##### HTTP/2 Performance Benefits（p21）

HTTP/2 通过支持**二进制压缩与分帧（binary compression and framing）**改善交换性能：

- **二进制分帧层对开发者是透明的**，但在幕后会把消息**切分并压缩成更小的块**。
- **分帧的优势：允许在单个连接上对完整的请求与响应进行多路复用（multiplexing）。**
- 原书举例：**要取 20 个不同 attendee**——如果用 **HTTP/1** 逐个请求，就需要**创建 20 个新 TCP 连接的开销**；而**多路复用允许我们在单个 HTTP/2 连接上完成 20 个独立请求**。

- **gRPC 默认使用 HTTP/2**，并通过**二进制协议**减小交换体积。**如果带宽是顾虑或成本，gRPC 会带来优势，尤其当内容 payload 显著增大时。**
- **若 payload 带宽是累积性的顾虑，或服务交换大量数据，gRPC 可能比 REST 更有利。**
- 如果**大量数据交换很频繁**，也值得考虑 **gRPC 的一些异步能力**。

> [!info] HTTP/3 预告（原书侧栏，p21）
> 原书：**"HTTP/3 is on the way and it will change everything. HTTP/3 uses QUIC, a transport protocol built on UDP."** 推荐阅读 *HTTP/3 explained*。
> （第 10 章会再次回到 HTTP/3。）

##### Vintage Formats（p21）

- **并非架构中所有服务都是现代设计**。**第 8 章会讨论如何隔离与演进"老式（vintage）组件"**——对演化式架构而言，**较老的组件会是一个需要主动考虑的因素**。
- **参与 API 架构的人必须理解引入 vintage 组件带来的整体性能影响。**

##### Guideline: Modeling Exchanges（表 1-3，p22）

| 组成 | 内容 |
|---|---|
| **Decision** | 我们应该用什么格式来为服务建模 API？ |
| **Discussion Points** | • 该交换是**南北向还是东西向**？**我们是否掌控消费者代码？**<br>• 是**跨多个服务存在强业务领域**，还是**希望允许消费者自己构造查询**？<br>• 我们需要考虑哪些**版本化**因素？<br>• **底层数据模型的部署/变更频率**是怎样的？<br>• 这是否是一个**已提出带宽或性能顾虑的高流量服务**？ |
| **Recommendations** | • **如果 API 被外部用户消费**：REST **准入门槛低**且提供**强领域模型**；外部用户通常也意味着**松耦合、低依赖**的服务更可取。<br>• **如果 API 在两个都由生产者密切掌控的服务之间交互，或者该服务已被证明是高流量的**：考虑 **gRPC**。 |

> [!tip] 这张表是"REST vs gRPC"选型的最终裁决表
> 三条决定性输入：**① 南北向还是东西向；② 是否掌控消费者代码；③ 是否高流量/大 payload**。

#### Multiple Specifications（p22）

**最终问题："我们能提供所有格式吗？"**
答案是：**可以**——我们可以支持一个同时具有 **RESTful 呈现 + gRPC 服务 + 接入 GraphQL schema** 的 API。**但这并不容易，而且可能不是正确的事。**

##### Does the Golden Specification Exist?（p22）

- `.proto` 文件与 OpenAPI Specification **看起来差别不大**：包含相同字段，都有数据类型。
- **能否用 `openapi2proto` 从 OAS 生成 `.proto`？** 可以：

```bash
$ openapi2proto --spec spec-v2.json
```

- **但有个致命问题**：输出时**字段默认按字母顺序排列**。这在"不新增字段"时没问题；**一旦我们向 OAS 新增一个向后兼容的字段，所有字段的 ID 会突然改变，从而破坏向后兼容性。**

```protobuf
message Attendee {
    string a_new_field = 1;   // 新增字段被按字母序排到最前
    string email = 2;         // 原编号被顶掉 → 二进制格式变化 → 破坏既有服务
    string givenName = 3;
    int32 id = 4;
    string surname = 5;
}
```

> [!warning] 核心陷阱（必须记住）
> **在 gRPC 中，字段编号（field number）是线上契约。** 按字母序自动编号意味着"**在 OAS 里做一个向后兼容的新增字段**"会在 gRPC 侧变成"**一次彻底的破坏性变更**"。
> ⇒ **"黄金规范（Golden Specification）"不存在**：两种规范的兼容性模型根本不同，不能无损互转。

> [!note] 工具版本坑（原书侧栏，p23）
> 其他工具也能解决规范转换问题，但**值得注意：有些工具只支持 OpenAPI Specification 版本 2**。
> **在 OAS 版本 2 与 3 之间迁移所耗的时间，导致许多产品不得不**同时支持两个版本的 OAS**。

**另一种选择：`grpc-gateway`**

- **生成一个反向代理，在 gRPC 服务前面提供 REST facade**。
- 该反向代理**在构建期针对 `.proto` 文件生成**，会产生一个**尽力而为（best-effort）的 REST 映射**，类似 `openapi2proto`。
- 也可以在 `.proto` 文件里**提供扩展（extensions）**，把 RPC 方法映射成 OAS 中漂亮的表示：

```protobuf
import "google/api/annotations.proto";
//...
service AttendeesService {
  rpc getAttendees(AttendeesRequest) returns (AttendeeResponse) {
    option(google.api.http) = {
      get: "/attendees"
    };
  }
}
```

- **缺点**：`grpc-gateway` 涉及若干命令与一套**只有熟悉 Go 语言或构建环境的开发者才熟悉**的搭建方式。

##### Challenges of Combined Specifications（p23）

> [!note] 核心考点：为什么"规范互转"本质上是错的
> 原书要我们**退一步想想我们到底在做什么**：
> - **从 OpenAPI 转换时**：我们实际上是在把 **RESTful 表示**转换成 **gRPC 的一系列调用**——即试图**把一个扩展的超媒体领域模型（extended hypermedia domain model）转换成更低层的函数到函数调用**。这是**对 RPC 与 API 之差异的潜在混淆（potential conflation）**，很可能**导致与兼容性反复缠斗（wrestling with compatibility）**。
> - **从 gRPC 转 OpenAPI 时**：目标变成"**把 gRPC 做得像一个 REST API**"，这在**演进服务时很可能制造一连串棘手问题**。
>
> **版本化问题**：一旦规范被合并或互相生成，**版本化就成为挑战**。必须留意 **gRPC 与 OpenAPI 两份规范如何各自维护自己的兼容性要求**。
>
> **决策点**：应**主动决定**"**把 REST 领域耦合到 RPC 领域**"是否说得通、是否带来整体价值。

> [!tip] 原书给出的正解（也是案例的选择）
> **与其从南北向生成东西向的 RPC，更有意义的做法是：把微服务架构（RPC）通信与 REST 表示各自独立地精心设计，让两个 API 都能自由演进。**
> 这是 **conference 案例所采用的选择**，并应**在项目里记录为一份 ADR**。

#### 第 1 章 Summary（p24–25）

> [!note] 核心考点：第 1 章 8 条 takeaways（原书逐条列出）
> 1. 在大多数技术栈里，**构建 REST 与 RPC 型 API 的门槛都很低**；但**仔细考虑设计与结构是一项重要的架构决策**。
> 2. 在 REST 与 RPC 模型之间选择时，要考虑 **Richardson 成熟度模型**以及 **producer 与 consumer 之间的耦合程度**。
> 3. **REST 是一个相当宽松的标准**。构建 API 时，**遵循一套约定的 API 标准**能确保 API **一致**并**对消费者具备预期行为**。API 标准还能帮助**短路（short-circuit）那些可能导致不兼容 API 的潜在设计决策**。
> 4. **OpenAPI 规范是共享 API 结构、并自动化许多编码相关活动的有用方式**。你应当**主动选择 OpenAPI 特性**，并决定**哪些工具或代码生成特性将被应用到项目中**。
> 5. **版本化是一个给生产者增加复杂度、但对消费者易用性必不可少的主题**。**对暴露给消费者的 API 不做版本化规划是危险的。版本化应当成为产品特性集中的一项主动决策**，并且**"如何向消费者传达版本"应成为讨论的一部分**。
> 6. **gRPC 在高带宽交换中表现极好，是东西向交换的理想选择**。gRPC 工具链强大，为建模交换提供了另一种选项。
> 7. **建模多份规范开始变得相当棘手**，尤其是**从一种规范生成另一种**时。**版本化让事情更复杂**，但它是**避免破坏性变更的重要因素**。团队在**把 RPC 表示与 RESTful API 表示结合**之前应当仔细思考，因为**在用法与对消费者代码的掌控方面存在根本差异**。
> 8. **根本立场的重申：不是 REST 对决 gRPC，而是"给定情境下，哪个最适合建模这次交换"。**
> 9. API 架构的挑战在于：**从消费者业务视角满足需求、围绕 API 创造出色的开发者体验、并避免意外的兼容性问题**。第 2 章将探讨**测试**——它是确保服务达成这些目标的必要手段。

#### 第 1 章补充：API 风格对比矩阵（基于本章内容综合）

> [!abstract] 综合对比：REST / RPC(gRPC) / GraphQL
> 下表把本章散落各处的对比汇总。**注意：本书第 1 章只系统讨论了 REST、RPC(gRPC) 与 GraphQL（简述）**，未涉及其他风格。

| 维度 | **REST（+OAS）** | **RPC / gRPC（.proto）** | **GraphQL** |
|---|---|---|---|
| 抽象层次 | **资源模型 + 统一接口** | **方法/函数** | **跨源的查询语言 + schema** |
| 传输 | HTTP（**HTTP/2 也可**） | **HTTP/2（默认）** | 本书未展开（通常为 HTTP） |
| Schema | **OpenAPI（JSON/YAML）**——宽容，"只是一份指南" | **`.proto`**——严格，字段编号即线上契约 | **GraphQL schema language** |
| 状态 | **按定义无状态** | **取决于实现**，可累积状态 | 本书未展开 |
| 缓存 | 有 cachable 约束（header 提示） | 本书未展开 | 本书未展开 |
| 版本化 | **Major.Minor.Patch 语义化版本**；新增字段兼容 | **字段编号即版本**；新增非必填字段兼容；改编号/删字段/改类型均破坏 | **一大优势：可在所有 API 上提供单一版本**，消除消费侧复杂版本管理 |
| 耦合 | 低耦合，适合外部消费者 | 更紧耦合（**东西向可接受**） | 消费者可精确指定所需字段 |
| 代码生成 | OpenAPI Generator（多语言） | `.proto` → 多语言 stub | 本书未展开 |
| 典型场景 | **南北向 / 外部消费者 / 需要强领域模型与低门槛** | **东西向 / 高流量 / 大 payload / 带宽敏感** | **移动设备（小屏+弱网）/ UI 建模 / 报表与数仓 / 跨多服务统一查询** |
| 主要取舍 | payload 冗长、JSON 解析开销 | 浏览器不能直接调（需 gRPC UI / grpcurl）；要求消费者理解 methods/internals | 作为 facade 时，架在"设计良好的 API"之上才好维护 |

> [!warning] 关于任务单中提到的其他风格（AsyncAPI / Webhooks / SOAP 等）
> **本书第 1 章并未讨论 AsyncAPI、Webhooks、SOAP、WebSub 等风格**；相关主题只在第 10 章以"Async Communication"作为**未来趋势**被简短提及（见第 10 章笔记）。
> 因此本笔记**不杜撰**这些风格的对比内容；如需复习，请另建专题笔记。
> 同理，**URI / Header / Query / 媒体类型等"版本化承载方式"的具体对比表，本书第 1 章也未给出**——本章只讲**语义化版本**与"**版本化应作为产品特性被主动决策、且要有向消费者传达版本的机制**"。这点在复习时容易误以为本书讲过 URI 版本化，需特别注意。

> [!question] 第 1 章自测（3 题）
> 1. 为什么集合响应一开始就该返回对象而不是数组？
> 2. gRPC 里"新增一个字段"在什么情况下会破坏向后兼容？
> 3. 为什么原书反对用 `openapi2proto` 从 OAS 生成 `.proto` 并长期维护？

### 第 2 章 Testing APIs（p27）

> [!abstract] 第 2 章主线
> **测试是构建 API 的核心**：它提供"服务按预期工作"的高度信心。
> 本章结构：**测试策略（测试象限 + 测试金字塔）→ 契约测试（最重要）→ 组件测试 → 集成测试（stub/录制/Testcontainers）→ 端到端测试**。
> 一句话结论：**契约（contract）是"已达成一致的交互"的黄金来源（golden source）**；组件测试验证行为，集成测试验证边界，E2E 验证核心用户旅程。

> [!note] 为什么必须测试（原书开篇 p27，务必记住这三条"赶客"原因）
> 1. **API 不应返回任何与文档不同的东西**（呼应第 1 章 p12 OpenAPI）。
> 2. **API 引入破坏性变更**会让消费者崩溃。
> 3. **因返回结果耗时长导致网络超时**。
> 原书断言：**这类问题会把客户赶走，而且完全可以通过围绕 API 服务创建高质量测试来预防。**
> 任何已建成的 API 都应准备好满足一系列要求，包括：**向提供错误输入的用户发送有用的反馈、是安全的、并在基于双方约定的 SLI 所确定的 SLO 之内返回结果**。

> [!info] 原书的两个脚注（p27，值得一记）
> - 脚注 1（mouthguard 类比）：构建 API 与制造任何产品一样，**唯一能验证产品按预期工作的方法就是测试它**。以护齿（mouthguard）为例，这可能意味着**拉伸、敲击、推、拉，甚至运行模拟**。（Matthew 的朋友开护齿公司，向他抱怨过验证产品完整性的繁琐流程——**没人想要一个只在比赛时才被测试的护齿**。）
> - 脚注 2：**SLO 与 SLI 将在第 5 章更详细地讨论。**

#### Conference System Scenario for This Chapter（p28）

> [!info] 建议复习原书图表：第 28 页 - 图 2-1（Scenario for the chapter）
> 该图展示 Attendee API 被**外部 CFP 系统**与**遗留 conference 系统**共同使用。
> 核心结论：**把 Attendee API 拆出来引入了新的交互**，本章要覆盖的正是**验证"遗留会议系统 ↔ Attendee API"之间交互**所需的测试。

- 原书经验之谈：**我们见过足够多的 API 在发布新版本时变得不一致、或产生意外的破坏性变更，而这主要是因为缺乏测试。**
- 对新 Attendee API 而言，重要的是**确保它避免这些陷阱、提供"总会返回正确结果"的信心**——而**唯一的途径就是投资于正确层次的测试**。
- 测试可以应用在 API 的不同层次：**从构成服务的各个构建块（building blocks）开始，一直到验证它在整个生态系统中正常工作**。

#### Testing Strategies（p29）

- 测试很重要——它确保你在构建一个**能工作的应用**。但你想要的**不只是"能工作"，还要"行为正确"（the right behavior）**。
- 现实约束：**写测试的时间与资源是有限的**，所以要确保**不把周期浪费在几乎或完全不提供价值的测试上**。
  - 理由：**对客户的价值产生于你在生产环境运行的时候**。
  - 因此要**聪明地决定测试覆盖率与各类测试的比例**。
- **要避免**：**无关的测试、重复的测试、以及任何花费的时间与资源超过其提供价值的测试（即 flaky tests）**。
- **并非所有引入的测试都必须实现才能发布 API**——由于时间限制与业务需求，这可能不可行。

> [!tip] 三条"不要写"的测试
> 1. **irrelevant tests（无关测试）**
> 2. **duplicating tests（重复测试）**
> 3. **flaky tests（不稳定测试）**——维护成本 > 收益

##### Test Quadrant（测试象限，p29）

- 起源：**Brian Marick** 在其敏捷测试博客系列中首次提出；在 **Lisa Crispin 与 Janet Gregory** 的《Agile Testing》（Addison-Wesley）中被普及。
- **两种视角**：
  - **技术侧**关心：API 是否被**正确地构建**（各组成部分如函数或端点是否按预期响应）、是否**有韧性**、在**异常情况下**是否继续保持行为。
  - **业务侧**关心：**是否在开发正确的服务**（本例中即 Attendee API 是否提供了正确的功能）。
  - 原书对 "the business" 的澄清：**指对产品以及应被开发的功能特性有清晰理解的人；他们不需要具备技术理解。**

> [!info] 建议复习原书图表：第 30 页 - 图 2-2（Agile Test Quadrants，来自《Agile Testing》）
> 四象限布局：**左（Q1,Q2）支持产品 / 右（Q3,Q4）批评产品；上（Q2,Q3）外部质量 / 下（Q1,Q4）技术面向**。
> 核心结论：**测试象限不表示任何顺序**——象限的编号只是为了方便，这是 Lisa 在博客中特别澄清过的常见困惑点。

| 象限 | 内容 | 验证方式 |
|---|---|---|
| **Q1** | **面向技术的单元与组件测试**。验证已创建的服务能工作 | **自动化测试** |
| **Q2** | **与业务一起的测试（tests with the business）**。确保正在构建的东西是有用的 | **自动化测试**，也可包含**手工测试** |
| **Q3** | **为业务而做的测试（testing for the business）**。确保功能需求被满足，也包括**探索性测试**。图 2-2 最初创建时这类测试是手工的；**现在这一领域也可以执行自动化测试** | 手工 + 自动化 |
| **Q4** | **确保已有的东西从技术角度看能工作**。从 Q1 你知道"建出来的东西能工作"；但当产品被使用时，**它的表现是否符合预期？** 例子包括：**安全强制（security enforcement）、SLA 完整性（SLA integrity）、自动扩缩容（autoscaling）** | 技术面向 |

**两轴的读法：**

| 轴 | 一侧 | 另一侧 |
|---|---|---|
| **左右** | **左侧（Q1、Q2）：支持产品（supporting the product）**——帮助引导产品并**预防缺陷（prevent defects）** | **右侧（Q3、Q4）：批评产品（critiquing the product）**——**发现缺陷** |
| **上下** | **顶部（Q2、Q3）：产品的外部质量**——确保**满足用户期望**；**这是业务侧看重的** | **底部（Q1、Q4）：面向技术的测试**——维护应用的**内部质量** |

> [!note] 关键结论
> **测试象限并不告诉你"应该从哪里开始测试"**；它帮助你引导出**你可能想要的测试**。这必须由你根据**对你重要的因素**来决定。
> 原书举例：**一个票务系统必须应对巨大的流量尖峰**，所以最好**从确保票务系统有韧性开始（例如性能测试）**——这属于 **Q4**。

##### Test Pyramid（测试金字塔，p31）

- 又名 **test automation pyramid**；由 **Mike Cohn** 在《Succeeding with Agile》中首次提出。
- 阐明：**在给定测试领域应投入多少时间**、其**相应的维护难度**，以及**它在"额外信心"方面提供的价值**。
- 结构（核心至今未变）：**底部 unit tests / 中部 service tests / 顶部 UI tests**。

> [!info] 建议复习原书图表：第 31 页 - 图 2-3（The test pyramid, showing the proportion of tests desired）
> 金字塔自下而上：unit → service → UI(E2E)，宽度递减。
> 核心结论：**测试自动化金字塔展示的是 confidence、isolation、scope 三者之间的权衡**。
> **测小部分代码 ⇒ 隔离性好、速度快，但无法确信整个应用在正常工作；测整个应用及其生态 ⇒ 信心更足，但 scope 大、维护更难、更慢。**

| 层 | 定义 | 成本/特性 | 对应象限 |
|---|---|---|---|
| **Unit tests（单元测试）** | **金字塔底部，是测试的地基**。测试**小的、隔离的代码单元**以确保你定义的单元按预期运行（OO 语言中典型 unit 是一个 class）。若测试要逃出单元边界，可用 **test doubles** | **数量应多于任何其他类型**；推荐用 **TDD**（先写测试再写逻辑） | **Q1**（为应用内部提供质量） |
| **Service tests（服务测试）** | **金字塔中层**。比单元测试**更能让你确信 API 工作正常**，但**更昂贵**（scope 更大、隔离更少 ⇒ 更高的维护与开发成本）。包括：验证**多个单元协同工作**、**行为是否符合预期**、**应用本身是否有韧性** | 中等 | **Q1、Q2、Q4** |
| **UI / End-to-end tests** | **金字塔顶部**。过去 Web 应用多是 LAMP 栈，唯一能从前端到后端测试应用的途径就是 Web UI；**现在 API 也有 UI，只是它不是图形化的**，所以这类测试改称 **end-to-end tests**。它们覆盖同样的范围（请求从起点流到终点），但**不必然假设流量源自 Web UI** | **最复杂、scope 最大、运行最慢**，但**能验证整个模块协同工作 ⇒ 提供大量信心** | **Q2、Q3、Q4** |

**术语定义（原书脚注，务必准确）：**

> [!note] test doubles 的两类
> - **stubs**：看起来像外部实体的真实实现，**只是返回硬编码的响应**。
> - **mocks**：看起来像预编程对象的真实实现，但**被用来验证行为（verify behavior）**。
>
> TDD 延伸阅读：Kent Beck《Test Driven Development: By Example》（Addison-Wesley）。

> [!warning] 易错点：冰淇淋筒反模式（ice cream cone）
> 原书明确警告：**很诱人的做法是忽略测试金字塔、把精力集中在端到端测试上（因为它给的高度信心最强）。但这是一个谬误（fallacy），它带来的是"这些高层测试比单元测试质量/价值更高"的虚假安全感。**
> 这个谬误催生了 **ice cream cone（冰淇淋筒）**——**测试金字塔的反面**。
> 延伸阅读：Steve Smith 的博客 **"End-to-End Testing considered harmful"**；Martin Fowler 也写过一篇关于 testing shapes 的更新文章，论述为什么他认为**任何非测试金字塔形状指导出来的测试都是不正确的**。

> [!note] 原书对"单元测试不再展开"的说明
> 本章**不会进一步覆盖单元测试**，因为焦点是**从外部消费者视角验证 API**，而不是 API 的内部实现。

##### ADR Guideline for Testing Strategies（表 2-1，p34）

| 组成 | 内容 |
|---|---|
| **Decision** | 构建 API 时，**应该把哪种测试策略纳入开发流程**？ |
| **Discussion Points** | • **所有对 API 有 stake 的相关方**是否有**时间与可用性**来定期讨论 API 应该如何工作？**如果无法与干系人有效沟通，你可能陷入停滞，等待一个决策被做出。**<br>• 是否有**技能与经验**来有效使用这些测试策略？并非每个人都用过这些实践，需要权衡**是否有时间资源培训所有人**。<br>• 工作场所内**是否有其他被推荐且应当使用的实践**？有时组织内会有**对组织有效、或因业务性质而必需**的内部软件开发策略。 |
| **Recommendations** | • **推荐使用测试象限与测试金字塔。**<br>• **测试象限**在确保"客户拿到正确的产品"上非常有价值；**测试象限 + 测试金字塔结合**能帮你建出优秀的 API。<br>• 我们承认：**"最纯粹形式"的测试象限要求随时有一位业务方人员来指导测试，这并不总是可行。**但**至少要使用测试金字塔**——它集中了测试象限中**可自动化的那一侧**，至少能确保你在开发周期早期就发现 bug。<br>• **无论如何，你永远需要有人来帮助引导产品方向。** |

#### **契约测试** Contract Testing（p34）

> [!abstract] 契约测试主线
> **契约测试有两个实体：consumer（消费者）与 producer（生产者，也称 provider）**。
> - **consumer**：向 API 请求数据的一方（例如 web 客户端、终端 shell）。
> - **producer**：响应 API 请求的一方，即它在**生产数据**（例如一个 RESTful web 服务）。
> - **契约（contract）**：**consumer 与 producer 之间一次交互的定义**。它是一个声明：**如果 consumer 发出的请求匹配契约中的请求定义，那么 producer 将返回匹配契约中响应定义的响应。**
>
> 在 Attendee API 的例子中：**Attendee API 是 producer，遗留 conference 系统是 consumer**（因为它调用 Attendee API）。
> 原书脚注补充：**一个服务也可能同时是 producer 和 consumer。**

##### Why Contract Testing Is Often Preferable（p34）

| 理由 | 说明 |
|---|---|
| ① **保证 API 响应符合规范** | 如第 1 章 p12 所学：**API 应有规范，且你的 API 响应必须符合你定下的 API 规范**。有一份**书面的交互定义**且**生产者必须遵守**，可确保消费者能继续使用你的 API |
| ② **可以生成测试** | 契约定义了 request 与 response 应该长什么样，这些**可被用来验证 producer（API）是否在履行契约** |
| ③ **破坏契约 = 破坏消费者** | **如果你破坏了一个契约测试，那就意味着 producer 不再履行契约，也就意味着消费者会被弄坏** |
| ④ **可以生成 stub server** | 由于契约含有响应定义，**可以生成一个 stub server**（**可在本地运行、返回预设 canned 响应的服务**）。消费者可用它**验证自己能正确调用 producer 并解析其响应** |
| ⑤ **可本地执行、无需启动额外服务** | 契约测试**可以在本地执行**——**不需要启动额外服务**，这使它成为 **service tests** 的一部分 |
| ⑥ **持续集成最新契约** | **契约会演进，consumer 与 producer 会在变更可用时各自接收这些变更**，从而确保双方能**持续与最新契约集成** |
| ⑦ **生态成熟** | 有**成型的方法论**指导契约应该是什么，也有**框架与测试集成**来生成契约并提供有效的分发方式 |
| ⑧ **性价比最高** | 原书结论：**其他测试也重要且应当实现，但契约测试提供了最高的性价比（the most bang for the buck）** |

> [!warning] 关键辨析：契约测试 ≠ Schema 校验（原书侧栏，p35，高频考点）
> **契约测试并不等同于"说一个 API 符合某个 schema"。**
> - **一个系统要么与 schema（如 OpenAPI Spec）兼容，要么不兼容**——这是二元的；
> - **而契约是关于各方之间一次"被定义的交互"，并且提供示例（examples）。**
> 延伸阅读：**Matt Fellows, "Schema-based contract testing with JSON schemas and Open API (Part 1)"**。

##### How a Contract Is Implemented（p35）

契约示例：对端点 `/conference/{conference-id}/attendees` 的一个 GET 请求契约。它声明**期望响应有一个叫 `value` 的属性，其中包含一个关于 attendees 的值数组**。

```groovy
Contract.make {
  request {
    description('Get a list of all the attendees at a conference')
    method GET()
    url '/conference/1234/attendees'
    headers {
      contentType('application/json')
    }
  }
  response {
    status OK()
    headers {
      contentType('application/json')
    }
    body(
        value: [
            $(
                id: 123456,
                givenName: 'James',
                familyName: 'Gough'
            ),
            $(
                id: 123457,
                givenName: 'Matthew',
                familyName: 'Auburn'
            )
        ]
    )
  }
}
```

> [!info] 建议复习原书图表：第 36 页 - 图 2-4（Generated stub server and tests from a contract）
> 一份契约产出**两个东西**：**给 consumer 用的 stub server** 与 **给 producer 用的测试**。
> 核心结论：**契约是"单一事实来源"，同时驱动消费者侧的开发与生产者侧的验证**——这正是它比"手写 stub + 手写断言"高效得多的原因。

> [!warning] 易错点：不要用契约做场景测试（原书侧栏，p37）
> 很诱人地想用契约做 scenario tests，例如：
> 1. 给会议添加一个 attendee；
> 2. 获取会议的 attendee 列表并检查该 attendee 是否被正确添加。
>
> **框架支持这样做，但不鼓励。契约是关于"定义交互"的；如果你想测试这类行为，请用组件测试（component tests）。**

> [!note] 核心考点：契约的最大价值是**解耦开发与促成讨论**
> - **一旦 producer 同意实现一份契约，就解耦了"构建 consumer"与"构建 producer"之间的依赖。**
>   - consumer 有 stub server 可用于开发；producer 有测试确保自己在构建正确的交互。
>   - **契约测试流程节省时间：当 consumer 与 producer 都被部署时，它们应当能无缝集成。**
> - 原书经验：**我们用生成的 stub server 给干系人跑过演示**。这很有用，因为 **producer 还在实现逻辑，但已经同意了契约**。
> - **CDC 的价值很大一部分来自"这场讨论"**：双方讨论问题是什么，并用契约来断言"这是双方都接受与同意的东西"。

> [!warning] 实践要点（原书侧栏，p38）
> **生成的测试需要针对你正在运行的 API（producer）执行。** 当你的 API 启动时，**应对外部依赖使用 test doubles**——**你不希望在"针对消费者的生成式契约测试"中去测试与其他服务的集成。**

##### 两种契约方法论

**① Producer contracts（生产者契约，p37）**

- 定义：**producer 定义自己的契约**。
- 适用场景：**当你的 API 被用于你的直属组织之外（即外部第三方）时**。
- 理由：**面向外部受众开发 API 时，API 需要维护其完整性（integrity），因为接口不能在没有迁移计划的情况下做出破坏性变更**（呼应第 1 章 p15 版本化）。
  - **虽然交互会被更新和改进，但任何单个消费者都不太可能要求影响整个 API 的变更并迅速得到响应**，因为这些变更需要被**精心编排（carefully orchestrated）**。
- **真实案例：Microsoft Graph API**——微软拥有**来自全球公司的数千个消费者**。让各公司或个人按他们认为的契约样子去调整 Graph API 的契约**是不可行的**。这不是说不应向微软提出变更建议（当然可以提），但**即便变更被同意，也不会很快做出，因为该变更需要被仔细验证和测试**。
- 对 Attendee API 的含义：**如果 Attendee API 要对公众开放消费，同样的顾虑就会出现。重要的是用契约来确保交互不发生偏离（do not diverge），且返回的数据是一致的。**
- **另一个使用 producer contracts 的理由：更容易起步**——是把契约引入 API 的好方式。**有契约远比没契约有益。**
- **但当 consumer 与 producer 在同一组织内时，我们建议你使用 consumer-driven contracts 方法论。**

**② Consumer-driven contracts（CDC，消费者驱动契约，p38）**

- 定义：**由 consumer 驱动他们希望在交互中看到的功能**。
- 流程：**消费者提交契约（或对契约的变更）给 producer，以请求新的或额外的 API 功能** → 当新/更新的契约被提交给 producer 时，**一场关于该变更的讨论开始** → 结果是**接受或拒绝该变更**。
- **CDC 是一个高度互动与社交化的过程**：consumer 与 producer 的应用所有者**应当在可及范围内（例如彼此在同一组织内）**。
- 当消费者想要一个新交互（如 API 调用）或想更新一个交互（如新增一个属性）时，就**提交对该特性的请求**。

**案例：应用 CDC（p38）**

- 情形：**从遗留 conference 系统向新的 Attendee API 服务提交一个 pull request**。
- 然后该新交互请求被评审，并**就该新功能展开讨论**。讨论的目的是确保**这是 Attendee 服务应当且将会履行的东西**。
- 原书举例：**如果有人为一个 PUT 请求提出契约，就可以展开讨论，因为也许做成 PATCH 请求更好。**
- **契约很大一部分价值正来自这里**：**双方就"问题是什么"进行讨论，并用契约来断言"这就是双方接受与同意的东西"。**
- **一旦契约被同意，producer（Attendee 服务）就把契约作为项目的一部分接受下来，并开始履行它。**

**两种方法论对比**

| 维度 | Producer contracts | Consumer-driven contracts (CDC) |
|---|---|---|
| 谁来定义契约 | **producer 自己** | **consumer 提交** |
| 适用场景 | **API 面向组织外部/公众** | **consumer 与 producer 在同一组织内** |
| 变更节奏 | 慢，需精心编排与验证 | 快，通过讨论快速收敛 |
| 起步难度 | **更容易起步**（推荐入门） | 需要社交流程与协作文化 |
| 本案例 | 若 Attendee API 对外开放 | 遗留 conference 系统 → Attendee API（**同组织**） |

> [!tip] 原书建议的演进路径
> **先有契约 > 没有契约。** 内部 API **理想是走向 CDC**；**哪怕必须先从 producer contracts 起步、再逐步演进到 CDC 也可以。**

##### Contracts methodology overview（方法论总览，p39）

- 上述流程**不应被当作福音（gospel）**，因为**具体步骤确实存在变体**：
  - 变体 A：**消费者在编写契约时，也创建一份 producer 代码的基础实现**来履行该契约。
  - 变体 B：**消费者先 TDD 出他们需要的功能，再创建契约，然后才提交 PR**。
- **具体落地流程可能因团队而异**。**一旦理解了 CDC 的核心概念与模式，具体流程只是实现细节（implementation detail）。**

> [!warning] 成本提示（原书明确）
> **如果要开始引入契约，请注意是有成本的**：① **把契约纳入项目的搭建时间**；② **编写契约的成本**。
> 值得关注**能基于 OpenAPI 规范为你创建契约的工具**。
> 原书脚注 9（p39）：**在写作时有一些项目可用，但没有一个在积极维护，因此很难推荐任何一个。**

##### Contract testing frameworks（p39）

| 框架 | 特点 |
|---|---|
| **Pact** | **已成为默认的契约测试框架**，因其**围绕它建立的生态**以及**支持的语言数量之多**。**Pact 是有主张的（opinionated）：它强制要求你执行 CDC，并且就是为此而设计的。** 由 consumer 写测试，**该测试生成一份契约**，其形式是**交互的一种中间表示（intermediate representation）**；**这种与语言无关的中间表示正是 Pact 能支持如此广泛语言的原因。** |
| **Spring Cloud Contracts** | **对 CDC 或 producer contracts 没有强主张，两者都能实现**。因为**契约是手写的，而不是生成的**。虽然通过**容器化版本**它是语言无关的，但要**充分利用它需要你在 Spring / JVM 生态里**。 |
| 其他协议 | **也有面向其他协议的契约测试选项；契约测试并不专属于 HTTP 通信。** |

> [!info] Pact 的自我对比
> 原书脚注 10：**Pact 在把自己与其他契约框架对比方面做得很好**（建议参考其官方对比文档）。

##### API contracts storage and publishing（契约的存储与发布，p40）

三种选项：

| 选项 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **① 与 producer 代码一起存在版本控制里**（如 Git），或**随构建发布到制品库**（如 Artifactory） | 契约与代码同源 | 简单 | **在大型组织中，很难找到所有使用契约的 API 服务** |
| **② 集中存放**（可以是一个 Git 仓库） | **提供对所有可用 API 交互的可见性** | 可发现性好 | **除非组织与设置得当，契约很可能被推进一个 producer 根本没打算履行的模块里** |
| **③ 使用 broker**（Pact 有 **Pact Broker** 产品） | **broker 能展示所有已被 producer 验证过的契约**（producer 会发布那些已被履行的契约）；**还能看到谁在使用某份契约，从而生成网络图（network diagram）**；**与 CI/CD 流水线集成**；提供更多信息 | **这是可用的最全面（most comprehensive）的解决方案** | 需要引入 broker |

> [!note] 存储的硬性要求
> **契约最终必须能让 producer 与 consumer 都拿得到**；**存储点还必须允许新契约的提交**。
> **producer 应当掌控哪些契约被接受进项目**，并能确保**不做不想要的变更、不添加额外的契约**。

##### ADR Guideline: Contract Testing（表 2-2，p40）

| 组成 | 内容 |
|---|---|
| **Decision** | 构建 API 时**是否应使用契约测试**；如果是，**应使用 CDC 还是 producer contracts**？ |
| **Discussion Points** | **先判断是否准备好把契约测试纳入 API 测试：**<br>• 你是否愿意**增加一层开发者需要学习的测试**？<br>• 如果**以前没用过契约**，那么**决定如何使用它们需要时间**。<br>• **契约应该集中化还是放在项目里？**<br>• 是否需要**额外的工具与培训**来帮助人们使用契约？<br>**如果决定使用契约，那么用哪种方法论——CDC 还是 producer contracts？**<br>• **你知道谁会使用这个 API 吗？**<br>• **这个 API 只会在你的组织内被使用吗？**<br>• **该 API 是否有愿意与你互动、帮助驱动你功能的消费者？** |
| **Recommendations** | • **我们推荐在构建 API 时使用契约测试。即便存在开发者学习曲线、且你是第一次决定如何搭建契约，我们也认为这值得付出努力。被定义且被测试的交互，在把服务集成到一起时能节省大量时间。**<br>• **如果你把 API 暴露给大量外部受众，使用 producer contracts 很重要。拥有有助于确保 API 不破坏向后兼容性的"已定义交互"是至关重要的。**<br>• **如果你在构建内部 API，理想是朝 CDC 努力，哪怕你必须从 producer contracts 起步再演进到 CDC。**<br>• **如果契约测试不可行，那么对 producer 而言，你需要替代方案来确保 API 符合你们已达成一致的交互，并提供一种让消费者可以测试的方式。**这意味着**你必须非常小心地编写测试，让请求与响应与预期相匹配——这可能很棘手且耗时。** |

#### API Component Testing（p41）

**定义与定位：**

- 组件测试用于**验证多个单元协同工作**，并**应用于验证行为（validate behavior）**——它们是**测试金字塔中的 service tests**。
- 一个组件测试的例子：**向你的 API 发送请求并验证响应**。
- **高层面上它需要应用能够**：**读取请求 → 执行认证与授权 → 反序列化 payload → 执行业务逻辑 → 序列化 payload → 响应**。
  - **这是很多单元被一起测试，因此很难精确定位 bug 到底在哪。**

> [!note] 核心考点：组件测试 vs 契约测试（原书 p42 明确对比）
> | 维度 | 契约测试 | 组件测试 |
> |---|---|---|
> | 检查什么 | **只检查响应的形状（shape）** | **检查服务是否有正确的行为** |
> | 例子 | 响应是否符合契约 | 如果是"创建一个新 attendee"，你要**验证服务确实调用了（被 mock 的）数据库** |
> | 速度 | — | **因为验证多个单元一起工作，通常比单元测试慢** |
> | 外部依赖 | 用 test doubles | **不应调用外部依赖；与契约测试一样，不用它来验证外部集成点** |
> | 在金字塔中的位置 | service tests | service tests |

**组件测试应覆盖的 API 用例（原书 p41–42 清单）：**

| # | 用例 |
|---|---|
| 1 | **发出请求时是否返回正确的状态码？** |
| 2 | **响应是否包含正确的数据？** |
| 3 | **如果传入 null 或空参数，入站 payload 是否被拒绝？** |
| 4 | **当发出一个 accept 内容类型为 XML 的请求时，数据是否返回期望的格式？** |
| 5 | **如果一个没有正确权限（entitlements）的用户发出请求，响应会是什么？** |
| 6 | **如果返回空数据集会发生什么？是 404 还是一个空数组？** |
| 7 | **创建资源时，location header 是否指向新创建的资产？** |

> [!note] 组件测试跨越两个象限
> 从上述用例可以看出它们**渗入测试象限的两个区域**：
> - **Q1**：确认正在构建的 API 能工作（**它在产生结果**）；
> - **Q2**：测试以**验证 Attendee API 的响应是正确的**。

**Contract Testing Versus Component Testing（p42）**

> [!warning] 易错点
> **如果契约测试不可用，你应该使用 API 组件测试来验证你的 API 是否符合你们已达成一致的交互（即你的 API 规范）。**
> **但用组件测试来验证 API 是否符合一次交互并不理想**——首先，它**更容易出错（error-prone）**，而且**写起来很乏味（tedious）**。
> **你应当让契约成为"已达成一致交互"的黄金来源（golden source）**，因为**生成的测试能确保你的 API 形状是准确的**。

##### Case Study: Component Test to Verify Behavior（p42）

端点：`/conference/{conference-id}/attendees`（返回某会议活动的 attendee 列表）。
本组件测试用一个 **mock** 代表外部数据库依赖——如图 2-5 所示，**本例中即 DAO**。

> [!info] 建议复习原书图表：第 42/43 页 - 图 2-5（API Component test with mocked DAO）
> 外部数据库依赖被替换为 mock DAO，测试只覆盖"API 内部 + mock"这一边界。
> 核心结论：**组件测试用 test double 切断外部依赖，把"行为验证"限制在单个服务内部**——这是它与集成测试的分界线。

**要测的三件事：**

1. **成功的请求响应 200（OK）**；
2. **没有足够访问权限的用户返回 403（Forbidden）**；
3. **当会议没有 attendees 时，返回一个空数组**。

**用 REST-Assured 实现：**

```java
@Test
void response_for_attendees_should_be_200() {
    given()
        .header("Authorization", VALID_CREDENTIAL)
    .when()
        .get("/conference/conf-1/attendees")
    .then()
        .statusCode(HttpStatus.OK.value());
}

@Test
void response_for_attendees_should_be_403() {
    given()
        .header("Authorization", INVALID_CREDENTIAL)
    .when()
        .get("/conference/conf-1/attendees")
    .then()
        .statusCode(HttpStatus.FORBIDDEN.value());
...
}
```

> [!note] 工具提示（原书脚注 11，p43）
> **包装了请求客户端的库或测试框架非常有用**。这类测试库通常**带有 DSL**，并使分析 API 响应变得容易。
> - **Java：RestAssured**（REST 测试框架）；
> - **Go：`httptest` 包开箱可用**。
> 根据你使用的语言或框架，应该都有可用的东西；否则，**在标准客户端外面包一层薄封装**，在写测试时可以让响应的集成容易很多。

#### API Integration Testing（p44）

**定义**：**集成测试（在本定义下）是跨越"正在开发的模块"与"任何外部依赖"之间边界的测试**。集成测试是 **service tests 的一种**。

**要验证的两件事：**

1. **确保一次交互被正确发起**——例如对 RESTful 服务，这可能包括**指定了正确的 URL**，或 **payload body 是正确的**；
2. **与外部服务交互的那个单元，能否处理被返回的响应？**

**本案例**：**遗留 conference 系统需要验证它能向新的 Attendee API 发出请求，并能解释其响应。**

##### Using Stub Servers: Why and How（p44）

- **首选方案**：如果你在用契约测试，**生成的 stub server 可用于验证 consumer 能否与 producer 通信**。遗留 conference 系统拥有一份生成的 stub server 并可以据此测试。这**让测试保持本地化，且 stub server 是准确的**——**这是测试外部边界的首选选项**。

- **但生成的 stub server 并不总是可用**，此时需要其他选项，例如：测试**一个外部 API（如 Microsoft Graph API）**，或**组织内没有使用契约**的情况。
  - **最简单的一种是手搓（hand roll）一个 stub server**，模仿你所交互服务的请求与响应。这**确实是一个可行的选项**——在你选定的语言与框架里，开发者通常很容易创建出一个**带 canned 响应**并能与测试集成的 stub server。

> [!warning] 易错点：手写 stub 的关键风险是"不准确"
> 手搓 stub server 时**关键考量是确保 stub 是准确的**。很容易犯错，例如**把 URL 表现错了**，或**在响应的属性名与值上出错**。
> 原书给了一个练习题——下面这份手工敲进去的响应里，你能看出错误吗？

```json
{
    "values": [
        {
            "id":  123456,
            "givenName": "James",
            "familyName": "Gough"
        },
        {
            "id":  123457,
            "givenName": "Matthew",
            "familyNane": "Auburn"      // 拼写错误：应为 familyName
        },
        {
            "id":  123456,              // id 重复（与第一条相同）
            "givenName": "Daniel",
            "familyName": "Bryant"
        }
    ]
}
```

> 原书脚注 12（p44）给出的两处错误：**① `id` 值重复；② 拼错的 `familyNane`（原文标注 sic）。**
> 另外注意属性名是 **`values`**——而契约里定义的是 **`value`**，这是第三处不一致。
>
> **但这不应让你却步——这仍是一个好方案**。原书作者之一曾因项目需求**手搓过一个登录服务的 stub server，效果很好**。

**用 recorder（录制器）避免不准确：**

- **一种避免这些不准确、并确保"对 URL 的请求被准确捕获且响应也准确"的方法是使用 recorder（录制器）**。
- 可以用一个工具**录制对某端点的请求与响应，并生成可用于 stubbing 的文件**。

> [!info] 建议复习原书图表：第 45 页 - 图 2-6（How a consumer of the Attendee API would use a recorder to capture a request/response for test data）
> 录制器拦截真实的 request/response，生成 mappings 文件；测试时启动一个能读取 mappings 的 stub server，请求进来时**与 mappings 中的预期请求做匹配，匹配成功则返回被映射的响应**。
> 核心结论：**因为不是手搓的，这些生成的文件在"生成的那一刻"保证是准确的**——这是录制法相对手写法的根本优势。

- 工具举例：**WireMock**（可**作为独立服务运行，因此语言无关**；由于它用 Java 编写，也有一些特定的 Java 集成可用）。其他语言也有类似能力的工具，例如 **camouflage**（TypeScript 编写）。

> [!warning] 录制法的两个注意事项
> 1. **录制产生的 stub 比手搓更准确**；但如果用录制，**必须确保它们保持更新与同步（stay updated and in sync）**。
> 2. **如果你对生产环境做录制，需要注意不要把 PII 存进 mapping 文件里。**

##### ADR Guideline: Integration Testing（表 2-3，p46）

| 组成 | 内容 |
|---|---|
| **Decision** | 是否应把集成测试加入 API 测试？ |
| **Discussion Points** | **如果你的 API 要与任何其他服务集成，应使用什么层次的集成测试？**<br>• **你是否确信只要 mock 响应就够了、不需要做集成测试？**<br>• **为创建一个用于测试的 stub server，你能否准确地构造请求与响应，还是应该录制它们？**<br>• **你能否让 stub server 保持最新，并识别出某次交互是否不正确？**<br>**如果你的 stub 不正确或过时，就可能出现"测试对着你的 stub server 通过，但部署到生产后你的服务却无法与另一个 API 交互，因为它已经变了"。** |
| **Recommendations** | • **我们推荐使用契约测试生成的 stub server。但如果这不可用，那么次优选项是使用"交互录制"的集成测试。**<br>• **拥有能在本地运行的集成测试，能给你"这个集成会工作"的信心，尤其是在重构一个集成时——它能帮助确保任何变更都没有破坏任何东西。** |

> [!warning] 集成测试的固有缺陷（原书明确）
> 集成测试是个非常有用的工具；**但这些交互的定义存在问题**。**主要问题是它们是"时间点快照（point-in-time snapshots）"。这些定制化的搭建不会随着变更而更新。**

##### Containerizing Test Components: **Testcontainers**（p47）

- 背景：**把应用构建成容器镜像已很常见，这意味着你的服务将要集成的许多应用也有容器化方案**。这些镜像**可以在你本地机器上作为测试的一部分运行**。
- 价值：**使用本地容器不仅允许你测试与外部服务的通信，而且你可以运行与生产环境相同的镜像**。
- **Testcontainers** 是一个**与你的测试框架集成以编排容器**的库：**它会启动、停止并总体管理你在测试中使用的容器的生命周期**。

##### Case Study: Applying Testcontainers to Verify Integrations（p47）

**用例 1：gRPC stub 容器化**

- Attendee API 服务**将同时支持 gRPC 接口与 RESTful 接口**；**gRPC 接口在 RESTful 接口之后开发**，但有急切的开发者想立刻开始针对 gRPC 接口测试。
- 决策：**提供一个 gRPC 接口的 stub server**，它提供少量 canned 响应。为此做了一个**极简（bare-bones）应用**来达成该目标，然后**把该 gRPC stub 打包、容器化并发布**。
- 结果：**开发者可以用这个 stub 跨边界测试**——即在他们的测试里**对这个 stub server 发起真实调用**，而这个容器化 stub server **可以在他们本机运行**。

**用例 2：外部数据库集成**

- Attendee API 服务连接一个外部数据库，这是一个要测试的集成。
- 测试数据库集成边界的选项对比：

| 选项 | 问题 |
|---|---|
| **mock 掉数据库** | **你可能 mock 错了返回值，或做出错误假设** |
| **内存数据库（如 H2）** | **你在假设其实现与真实数据库一致** |
| **用 Testcontainers 跑一个本地版数据库** | **使用依赖的真实实例，且是与生产运行相同版本 ⇒ 跨边界的可靠测试，确保上线时该集成会工作** |

> [!info] 建议复习原书图表：第 47 页 - 图 2-7（Testcontainers DAO test）
> 用 Testcontainers 拉起真实数据库容器，测试 DAO 与该数据库的跨边界集成。
> 核心结论：**"与生产相同版本的真实实例"是集成测试可信度的来源**——mock 与内存库都无法提供这一点。

- **其他受益于 Testcontainers 的常见外部服务：Kafka、Redis、NGINX。**
- **代价**：**这类方案会增加测试运行时间**；但**集成测试通常数量较少，而它提供的额外信心，往往值得用额外时间来换。**

> [!question] 两个必须能回答的问题（原书 p48 提出并回答）
> **Q1：用 Testcontainers 算集成测试还是端到端测试（毕竟测的是另一个服务的真实实例）？**
> **A1：只要它停留在集成边界内，就不算 E2E。** 原书举例：**如果我发出一条"向 Kafka broker 发布消息"的语句，我不应该再去订阅该 topic 检查发布的条目是否正确。我应该信任 Kafka 在做它的工作，订阅者会收到消息。** 如果你想验证这个行为，**把它放进你的端到端测试**。
> ⇒ **这就是为什么"你在测什么的边界"很重要**：**DAO → 数据库这个例子不是端到端测试，因为只验证了跨边界的交互。**
>
> **Q2：既然能用真实版本的服务，为什么不直接用它替代契约？**
> **A2：Testcontainers 与"和真实服务集成"是一大福音、能为测试增加很多价值，但它们不是契约的替代品。**
> 与真实实例打交道是好的，**但契约提供的远不止一个 stub server——它提供全部的测试、集成与协作（all the testing, integration, and collaboration）。**

#### End-to-End Testing（p49）

- **本质**：**把服务及其依赖放在一起测试，以验证它们按预期协同工作。**
- **重要的是验证**：当一个请求被发出、**到达前门（front door，即请求到达你的基础设施）**时，**请求能一路贯穿流动，且消费者得到正确的响应**。这种验证给出"所有这些系统按预期协同工作"的信心。
- 本案例：**把遗留 conference 系统、新的 Attendee 服务、以及数据库一起测试。**

##### Automating End-to-End Validation（p49）

- 本节聚焦**自动化 E2E 测试**。**自动化是为了节省时间**，所以只呈现我们认为能给你最佳价值的自动化测试。
- **你永远需要验证你的系统能协同工作**——不过**你也可以在把软件发布到生产之前，在测试环境里手工做这件事**。

> [!warning] 侧栏忠告（p49）：不要复制第三方 UI
> **如果你在构建一个对外 API，且有多个第三方在消费它，不要试图复制第三方 UI 并复现它的工作方式。那样做意味着你要花巨量时间去复现一个你领域之外的东西。**

**边界与 stub 的取舍：**

- **理想情况是运行你服务的真实版本并让它们互相交互**；但**有时这不可行**。因此**可以把系统中那些"在你组织领域之外、由外部方提供"的实体 stub 掉**。
- 假设案例：**如果 Attendee 服务需要使用 AWS S3**。依赖外部实体会引入**网络问题、甚至外部 provider 不可用**等顾虑。
- **另外，如果你的测试不会用到某个实体，就没有必要让它可用于你的测试。**
  - 例如：**对 Attendee 服务的 E2E 测试，需要启动数据库与 Attendee 服务，但不需要遗留 conference 系统，因为它是多余的（superfluous）。**
  - **这就是为什么 E2E 测试有时需要边界。**

> [!info] 建议复习原书图表：第 49 页 - 图 2-8（End-to-end test scope）
> 展示了一次 E2E 测试的边界划定：哪些服务必须真实启动、哪些可以 stub、哪些完全不需要。
> 核心结论：**E2E 测试也要划边界**——把"领域外的外部方"stub 掉、把"与本次旅程无关的服务"排除掉，才能在可信度与可维护性之间取得平衡。

- **管理与协调多个系统并不容易自动化，E2E 测试可能很脆弱（brittle）。** 但**在本地运行 E2E 测试正变得更容易**（容器化允许你在本地拉起多个系统）。**即便如此，仍应遵循测试金字塔——E2E 在金字塔顶部是有原因的。**

> [!warning] 易错点：E2E 测试必须使用真实的 payload
> 原书经验：**我们见过一些案例，测试使用小而精简的 payload；然后当调查 API 为什么崩溃时，发现消费者经常发送非常大的 payload——大到超过缓冲区支持的大小。**
> ⇒ **这就是为什么你的 E2E 测试必须代表消费者使用 API 的方式（representative of the way that a consumer uses your API）。**

##### Types of End-to-End Tests（p50）

| 类型 | 说明 | 象限 |
|---|---|---|
| **Scenario testing（场景测试）** | **E2E 测试的常见形式**，用于**测试典型的用户旅程（typical user journeys）**，提供"服务表现正确"的信心。**可基于单个动作或多个动作。重要的是只测试核心用户旅程，不要测边界情况或异常测试。** 可用 **BDD（Behavior Driven Development）** 来编写用户故事 | **Q3** |
| **Performance testing（性能测试）** | 应**部署到与生产环境 like-for-like（对等）的环境**。**如果两者不同，你得到的结果就不能指示你的服务实际如何工作。** 这意味着你需要把服务部署到这种代表性硬件上——取决于资源与环境，这可能很棘手 | **Q4** |
| **Security（安全性）** | **作为 E2E 测试的一部分，你还应确保安全到位（即 TLS 已开启、适当的认证机制已就位）。安全不应为这些测试而关闭**，因为那样**不能代表用户旅程，也会歪曲指标** | Q4 相关 |

**场景测试的例子（conference 系统）**：**当一位参会者注册了一场会议演讲后，再次检索该会议演讲信息时，参会者计数应当已增加。**

**场景测试的一个好处**：**你不会太关心某个组件是否比生产环境慢**——被检验的是**正确的行为与预期的结果**。

**性能测试的两个目标（原书明确）：**

1. **确保你仍在目标 SLO 内服务请求**——希望这些测试显示**你没有给服务引入突然的延迟**（例如不小心加入了一些阻塞代码）；
2. **如果容量（volume）重要**，验证**你的服务能处理你预期的负载**。

**性能测试工具**：**Gatling、JMeter、Locust、K6**（还有其他许多不同语言的工具）。**你想要的性能数字应由业务需求驱动。**

> [!warning] 性能测试的前置条件
> **性能测试必须部署到与生产对等的（like-for-like）环境**，否则结果不具指示性。
> 需要权衡：**如果这会让你的测试变得 flaky，或花费的开发时间超过"信心回报"，就应当考虑进去。但这不应让你却步——我们见过这类 E2E 测试取得成功。**

##### ADR Guideline: End-to-End Testing（表 2-4，p51）

| 组成 | 内容 |
|---|---|
| **Decision** | 作为测试搭建的一部分，**是否应使用自动化 E2E 测试**？ |
| **Discussion Points** | • 确定**启用 E2E 测试的搭建复杂度**。<br>• 你是否**清楚自己需要哪些 E2E 测试、哪些能提供价值**？<br>• 是否有**任何特定需求或更高级的 E2E 测试**应该被加入？ |
| **Recommendations** | • **我们建议至少对核心用户旅程执行 E2E 测试。这会在开发周期中尽早给出"用户可能受到所做变更影响"的反馈。**<br>• **理想情况下你能在本地运行这些 E2E 测试；如果不能，那它应该成为你构建流水线的一部分。**<br>• **E2E 测试很有价值，但必须与你为让它跑起来所需的时间投入相平衡。**<br>• **如果无法做自动化 E2E 测试，那么你需要有一份手工测试的 run book，在发布到生产前对测试环境执行。**<br>**这类手工测试会显著拖慢你的生产发布以及向客户交付价值的能力。** |

#### 第 2 章 Summary（p52）

> [!note] 核心考点：第 2 章 5 条 takeaways
> 1. **坚持测试的基本功，把单元测试作为你 API 的核心。**
> 2. **契约测试可以帮助你开发一个一致的 API，并与其他 API 一起测试。**
> 3. **在你的组件上执行 service tests，并隔离各个集成，以验证入站与出站流量。**
> 4. **使用 E2E 测试复现核心用户旅程，以帮助验证你的 API 全部正确集成。**
> 5. **使用 ADR Guidelines 来判断你是否应为 API 增加不同的测试。**

> [!tip] 收尾的两句重要提醒
> - **本章给出的工具远非穷尽列表**，鼓励自行研究测试框架与库以做出知情决策。
> - **无论前期做了多少测试，都不如看到应用在生产的真实运行情况。** 第 5 章会讲 **testing in production**；第 3 章转向**用 API 网关在生产环境中暴露与管理 API**。

> [!question] 第 2 章自测（4 题）
> 1. 契约测试与"API 符合 schema"有什么本质区别？
> 2. 什么时候该用 producer contracts，什么时候该朝 CDC 走？
> 3. 用 Testcontainers 跑真实数据库，为什么仍然算集成测试而不是 E2E？
> 4. 为什么 E2E 测试里不能用小而精简的 payload？

---

## Part II API 流量管理

> [!abstract] Part II 主线
> Part II 讲**流量怎么管**：
> - **第 3 章**：**外部**发起、进入系统的流量（**ingress / north–south**）→ **API网关**。
> - **第 4 章**：**内部**发起、跨服务流动的流量（**service-to-service / east–west**）→ **服务网格**。
> 两章的结构是严格对称的：**Is X the Only Solution? → 案例 → What is X → What functionality → Where deployed → How integrates → Why use X → Evolution/history → Taxonomy → 案例实操 → 失败管理 → 常见陷阱 → 如何选型 → Summary**。复习时按这个骨架记忆非常高效。

### 第 3 章 API Gateways: Ingress Traffic Management（p55）

> [!abstract] 第 3 章主线
> 定义：**API 网关是位于系统"边缘（edge）"、介于消费者与一组后端服务之间的管理工具，作为一组已定义 API 的单一入口点（single point of entry）**。
> 本章覆盖 **why / what / where** + **历史** + **分类学** + **部署失败管理** + **常见陷阱** + **如何选型**。

#### Is an API Gateway the Only Solution?（p55）

- **问题**："API 网关是把用户流量送到后端系统的唯一解决方案吗？"
- **短答案：不是。** 但有更多细微差别（nuance）。
- 需求背景：
  - 许多软件系统需要**把消费者的 API 请求 / ingress 流量从一个外部源头路由到一个内部后端应用**。
  - Web 系统中，消费者的 API 请求常源自**终端用户通过浏览器或移动 App**与后端系统交互；也可能源自**部署在互联网别处的外部系统（常为第三方）**向 API 发请求。
  - **除了提供"从 URL 到后端系统的路由机制"，提供 ingress 的方案通常还需要提供可靠性（reliability）、可观测性（observability）和安全性（security）。**
- **但 API 网关不是唯一能提供这些的技术**——例如**简单的代理或负载均衡器实现**也可以。
- **原书立场**：**我们相信它是最常用的解决方案，尤其在企业级语境中；并且随着消费者与提供者数量增加，它通常是最具可扩展性、可维护性、安全性的选项。**

##### Guideline: Proxy, Load Balancer, or API Gateway（表 3-1 / 表 3-2，p56）

> [!info] 建议复习原书图表：第 55–56 页 - 表 3-1（Comparing reverse proxies, load balancers, and API gateways）
> 该表按功能逐项打星：**Single Backend（三者都有）、TLS/SSL（三者都有）、Multiple Backends（LB + 网关）、Service Discovery（LB + 网关）、API Composition（仅网关）、Authorization（仅网关）、Retry Logic（仅网关）、Rate Limiting（仅网关）、Logging and Tracing（仅网关）、Circuit Breaking（仅网关）**。
> 核心结论：**反向代理只能做"单后端 + TLS"；负载均衡器多了多后端与服务发现；只有 API 网关才提供 API 组合、授权、重试、限流、日志追踪、熔断这一整套"跨功能（cross-functional）"能力。**

| 能力 | 反向代理 | 负载均衡器 | API 网关 |
|---|---|---|---|
| Single Backend | ✅ | ✅ | ✅ |
| TLS / SSL | ✅ | ✅ | ✅ |
| Multiple Backends | — | ✅ | ✅ |
| Service Discovery | — | ✅ | ✅ |
| **API Composition** | — | — | ✅ |
| **Authorization** | — | — | ✅ |
| **Retry Logic** | — | — | ✅ |
| **Rate Limiting** | — | — | ✅ |
| **Logging and Tracing** | — | — | ✅ |
| **Circuit Breaking** | — | — | ✅ |

**表 3-2 ADR Guideline: Proxy, load balancer, or API gateway**

| 组成 | 内容 |
|---|---|
| **Decision** | 你应该用**代理、负载均衡器还是 API 网关**来路由 ingress 流量？ |
| **Discussion Points** | • 你是否想要**简单路由**（例如从单个端点到单个后端服务）？<br>• 你是否有**跨功能需求**，需要**更高级的特性**，例如**认证、授权或限流**？<br>• 你是否需要 **API 管理功能**，例如 **API keys/tokens** 或**变现/计费（monetization/chargeback）**？<br>• 你是否**已经有方案在位**，或者**是否有组织级强制要求**：所有流量必须经过你网络边缘的某些组件？ |
| **Recommendations** | • **始终使用满足你需求的最简单方案**，同时**着眼不远的未来与已知需求**。<br>• **如果你有高级的跨功能需求，API 网关通常是最佳选择。**<br>• **如果你的组织是企业，推荐使用支持 API Management（APIM）特性的 API 网关。**<br>• **始终在组织内做尽职调查（due diligence）**，了解已有的强制要求、方案与组件。 |

#### Case Study: Exposing the Attendee Service to Consumers（p57）

- 背景：会议系统自上线以来使用量可观，所有者希望**让参会者能通过一个新的移动应用查看自己的详细信息**。
- 需求：**Attendee 服务的 API 必须对外暴露**，以便移动 App 查询这些数据。
- 约束：**由于 Attendee 服务包含 PII（个人可识别信息），该 API 除了可靠与可观测之外，必须是安全的。**
- 选项对比（原书的思考路径）：

| 方案 | 问题 |
|---|---|
| 简单地用代理或负载均衡器暴露 API，并用**语言或框架特定特性**实现附加需求 | 要自问：**这个方案能扩展吗？可复用吗（可能要支持用不同语言和框架实现的额外 API）？这些挑战是否已在现有产品或技术中被解决？** |
| **API 网关方案** | 本案例已知**未来计划暴露更多 API**，且**可能使用更多语言与框架**来实现 ⇒ **采用基于 API 网关的方案是合理的** |

> [!info] 建议复习原书图表：第 57 页 - 图 3-1（Using an API gateway to route to the Attendee service running independently from the monolith）
> 在遗留单体之外新增一个 API 网关，把外部流量直接路由到独立运行的 Attendee 服务。
> 核心结论：**网关让"新服务"与"单体"可以并存并被统一暴露**——这是绞杀者模式在流量层的具体落地。

#### What Is an **API网关** API Gateway?（p58）

- **一句话定义**：API 网关是**位于系统边缘、在消费者与一组后端服务之间的管理工具**，充当**一组已定义 API 的单一入口点**。
- **消费者可以是**：终端用户应用或设备（单页 Web 应用、移动 App）、**另一个内部系统**、**第三方应用或系统**。
- **两个高层基础组件**：

| 组件 | 职责 |
|---|---|
| **Control plane（控制平面）** | **运维人员与网关交互的地方**：定义**路由（routes）、策略（policies）与所需的遥测（telemetry）** |
| **Data plane（数据平面）** | **控制平面所指定的全部工作实际发生的地方**：**网络包被路由、策略被强制执行、遥测被发出** |

> [!tip] 复习提示
> 控制平面 / 数据平面分离是现代网关与服务网格的通用架构（第 4 章服务网格同样如此）。**判断一个产品是否"云原生"，看它是否明确区分这两层。**

##### What Functionality Does an API Gateway Provide?（p58）

- **网络层面**：API 网关通常充当**反向代理**，**接受来自消费者的所有 API 请求**，**调用并聚合**为满足这些请求所需的**各种应用级后端服务（以及可能的外部服务）**，并**返回适当的结果**。
- **跨功能需求（cross-cutting requirements）**：
  - **用户认证（user authentication）**
  - **请求限流（request rate limiting）**
  - **超时/重试（timeouts/retries）**
  - 并可提供 **metrics、logs、trace 数据**，以支持系统内可观测性的实现。
- **许多网关还提供附加特性，使开发者能够：**
  - **管理 API 的生命周期**；
  - **协助使用 API 的开发者的入职与管理**（例如**提供开发者门户**以及相关的**账户管理与访问控制**）；
  - **提供企业治理（enterprise governance）**。

> [!note] 术语：Proxy / Forward Proxy / Reverse Proxy（原书侧栏，p58，必背）
> | 概念 | 定义 | 保护谁 |
> |---|---|---|
> | **Proxy server（代理服务器，也称 forward proxy 正向代理）** | 一个中间服务器，**把多个客户端对内容的请求转发到互联网上不同的服务器** | **用于保护客户端（protect clients）**。例如企业用代理**路由并过滤员工访问公网的流量** |
> | **Reverse proxy（反向代理）** | 一类代理服务器，**通常位于私有网络的防火墙之后**，**把客户端请求路由到适当的后端服务器** | **用于保护服务器（protect servers）** |

##### Where Is an API Gateway Deployed?（p59）

- API 网关**通常部署在系统的边缘（edge）**，但此处"系统"的定义可以相当灵活。

| 组织类型 | 部署形态 |
|---|---|
| **创业公司与多数中小企业（SMB）** | 常部署在**数据中心或云的边缘**。可能**只有一个 API 网关**（**以多实例部署运行以实现高可用**），充当**整个后端资产的前门（front door）**，并通过这单一组件提供本章讨论的全部边缘功能 |
| **大型组织与企业** | 通常部署在**多个位置**：常作为**数据中心外围的初始边缘栈**的一部分；**额外的网关可能作为每个产品、业务线或组织部门的一部分**部署。这些网关**更典型地是彼此独立的实现**，且**可能根据地理位置（如所需的治理）或基础设施能力（如运行在低功率边缘计算资源上）提供不同的功能** |

> [!info] 建议复习原书图表：第 59 页 - 图 3-2（A typical startup/SMB API gateway deployment）
> 客户端经互联网与 API 网关交互，网关后面是后端系统。
> 核心结论：**SMB 场景下单一网关 = 整个后端资产的唯一前门**，因此其可用性直接等于系统可用性。

> [!info] 建议复习原书图表：第 59–60 页 - 图 3-3（A typical large/enterprise API gateway deployment）
> API 网关常位于**公网互联网**与**私有网络的 DMZ（隔离区）**之间。
> 核心结论：**企业场景是"多层边缘 + 多个网关"**，网关位置决定了它能拿到多少网络上下文。

> [!warning] 原书提醒（p60）
> **API 网关的定义与所提供功能在不同实现之间并不总是一致**，因此上述图示应被视为**更偏概念性**，而非精确实现。

##### How Does an API Gateway Integrate with Other Technologies at the Edge?（p60）

- **边缘（edge）是消费者与用户首次与后端交互的地方**，因此**许多横切关注点最好在这里解决**。
- **现代边缘技术栈（edge stack）**提供一系列满足 API 应用**基本跨功能需求**的功能。
  - **有些边缘栈中，每一块功能由一个单独部署与运维的组件提供**；
  - **另一些则把功能和/或组件合并在一起**。
- **不应把这些层当作一个单体组件**——它们**通常被分开部署，并可能由各自的团队或第三方服务提供商拥有与运维**。
- **有些 API 网关提供边缘栈内的全部功能；有些只专注于 API 网关功能与 API 管理。**
- **在云环境中，云厂商提供一个可与 API 网关集成的负载均衡器也很常见。**

> [!info] 建议复习原书图表：第 60–61 页 - 图 3-4（A modern edge stack）
> 展示现代边缘栈的关键层次（CDN、WAF、负载均衡、API 网关等）。
> 核心结论：**边缘栈是"多层、多团队、可拆分"的**——不要把网关当成能吞掉所有边缘功能的单体。

#### Why Use an API Gateway?（p61）

> [!abstract] 六大理由（本章的核心骨架）
> 现代软件架构师的很大一部分工作是**就设计与实现提出尖锐问题**。在 API 与流量管理上也不例外——**你要在短期实现与长期可维护性之间取得平衡**。
> 你可能有的 API 相关横切关注点包括：**可维护性、可扩展性、安全性、可观测性、产品生命周期管理、变现（monetization）**。**API 网关能帮助解决全部这些！**

| # | 理由 | 小结 |
|---|---|---|
| ① | **Reduce Coupling：在前端与后端之间使用 adapter/facade** | 降低耦合 |
| ② | **Simplify Consumption：聚合/转换后端服务** | 简化消费 |
| ③ | **Protect APIs from Overuse and Abuse：威胁检测与缓解** | 防护滥用 |
| ④ | **Understand How APIs Are Being Consumed：可观测性** | 了解消费情况 |
| ⑤ | **Manage APIs as Products：API 生命周期管理** | 产品化管理 |
| ⑥ | **Monetize APIs：账户管理、计费与支付** | 变现 |

##### ① Reduce Coupling: Adapter/Facade Between Frontends and Backends（p62）

**三个基本概念（每个架构师都应在职业早期学会）：**

| 概念 | 定义 | 收益 |
|---|---|---|
| **Coupling（耦合）** | — | **松耦合**便于**替换不同实现**，在测试系统时尤其有用（**松耦合的依赖更容易被 mock 和 stub**） |
| **Cohesion（内聚）** | — | **高内聚**促进**可理解性**（一个模块/系统中的全部代码都服务于一个中心目的），以及**可靠性与可复用性** |
| **Information hiding（信息隐藏）** | **把软件系统中最可能变化的设计决策隔离（segregation）出来的原则** | **如果该设计决策发生变化，能保护系统其他部分免于大范围修改** |

- 原书经验之谈：**API 往往是系统中"架构理论遇上现实"的地方；API 无论从字面上还是比喻上，都是其他工程师要集成的接口。**
- **API 网关可以充当单一入口点、以及 facade 或 adapter**，从而**促进松耦合与内聚**。

> [!note] facade vs adapter（定义要分清）
> - **Facade（外观）**：为系统**定义一个新的、更简单的接口**。
> - **Adapter（适配器）**：**复用一个旧接口**，目标是**支持两个既有接口之间的互操作性（interoperability）**。

- **效果**：**客户端与"暴露在网关处的 API"集成；只要维护好已达成一致的契约，后端组件就可以改变位置、架构与实现（语言、框架等）而把影响降到最低。**

> [!info] 建议复习原书图表：第 62–63 页 - 图 3-5（An API gateway providing a facade between frontends and backends）
> 网关作为客户端请求进入后端 API 与服务的单一入口。
> 核心结论：**"契约稳定 ⇒ 后端可自由重构"**——这正是第 1 章"抽象的价值"在基础设施层的兑现。

##### ② Simplify Consumption: Aggregating/Translating Backend Services（p63）

- **常见情形**：你想暴露给前端系统的 API，**与某个后端（或后端组合）当前提供的接口不同**。
- **聚合的动机**：把**由多个所有者拥有的若干后端服务的 API 聚合为一个面向消费者的 API**，以
  - **简化前端工程师的心智模型**；
  - **简化数据管理**；
  - **隐藏后端架构**。
- **原书明确：GraphQL 常常正是因为上述理由而被使用。**
- **代价**：**很容易把 API 网关内的逻辑与后端服务的业务逻辑高度耦合（highly couple）。**

**Orchestrating Concurrent API Calls（编排并发 API 调用）**

- 定义：**网关编排并协调多个独立后端 API 的并发调用**。
- 动机：**通常你希望并行（in parallel）而不是顺序（sequentially）调用多个独立且非耦合的 API，以节省为消费者收集结果的时间。**
- 收益：**在网关中提供这一点，就免去了在每个消费者里各自实现该功能的必要。**
- 权衡：
  - **业务逻辑会散布在 API 网关与后端系统之间**；
  - **还要考虑运维耦合问题（operation coupling issues）**：**网关中一个改变了 API 调用顺序的实现变更，会影响预期结果，尤其在后端调用不是幂等（not idempotent）的情况下。**

> [!warning] 易错点：网关聚合 + 非幂等后端调用 = 隐患
> **改调用顺序就可能改变结果**——这提示：**网关层做编排时，必须确认后端调用的幂等性**，否则一次"网关配置优化"就是一次生产语义变更。

**Protocol translation（协议转换）**

- **在企业语境中，协议转换是常见需求**：例如你有若干 **"heritage"（遗留/传统）系统只提供 SOAP-based API**，但你只想向消费者暴露 **REST-like API**。
- **API 网关可以提供这种聚合与转换功能，但这种用法要谨慎**：
  1. **有设计、实现与测试成本**，用于**确保转换具有正确的保真度（correct fidelity）**；
  2. **有计算资源成本**来实现转换，**在请求量很大时可能很昂贵**。

> [!info] 建议复习原书图表：第 63–64 页 - 图 3-6（An API gateway providing aggregation and translation）
> 网关聚合后端服务调用并进行协议转换（如 SOAP → REST）。
> 核心结论：**聚合与转换是网关的合法职责，但它们是"成本中心"——保真度与 CPU 开销都要计入。**

##### ③ Protect APIs from Overuse and Abuse: Threat Detection and Mitigation（p64）

- **系统边缘是用户首次与应用交互的地方，也往往是坏人与黑客首次遭遇你系统的地方。**
- 分层现状：**绝大多数企业组织的边缘栈有多个安全导向的层**，例如 **CDN、WAF**，甚至**外围网络与专用 DMZ**；**但对许多较小的组织而言，API 网关可能就是第一道防线。**
- **因此许多 API 网关包含安全导向功能：**

| 安全功能 |
|---|
| **TLS termination（TLS 终止）** |
| **Authentication / Authorization（认证/授权）** |
| **IP allow/deny lists（IP 白/黑名单）** |
| **WAFs（内置或通过外部集成）** |
| **Rate limiting 与 load shedding（限流与负载卸载）** |
| **API contract validation（API 契约校验）** |

> [!info] 建议复习原书图表：第 64–65 页 - 图 3-7（API gateway overuse and abuse）
> 展示 allow/deny list 与 rate limiting 如何用于缓解 API 滥用。
> 核心结论：**"检测滥用（无论意外还是故意）"的前提是实现一套全面的可观测性策略**——没有观测就无法区分滥用与正常峰值。

##### ④ Understand How APIs Are Being Consumed: Observability（p65）

- **理解系统与应用的表现，对确保业务目标被达成、客户需求被满足至关重要。**
- 两类指标：

| 类型 | 例子 |
|---|---|
| **KPI（关键绩效指标）**，用于衡量**业务目标** | **客户转化（customer conversion）、每小时营收（revenue per hour）、每秒开播数（stream starts per second）**等 |
| **SLI（服务级别指标）**，用于观测**基础设施与平台** | **延迟（latency）、错误（errors）、队列深度（queue depth）**等 |

- **为什么边缘是可观测性的关键点**：**因为绝大多数（如果不是全部）用户请求流经系统边缘**，这里是
  - **捕获顶层 ingress 指标**（**错误数、吞吐量、延迟**）的理想位置；
  - **识别并标注（annotating）请求**（可能带上**应用特定元数据**）的关键位置，这些标注会随请求一路流向系统上游。
- **Correlation identifiers（关联标识符）**：**通常由 API 网关注入到一个请求中，然后被每个上游服务传播（propagated）**。这些标识符随后**可用于跨服务与系统关联日志条目与请求追踪**。
  - 原书脚注 2：**参见 OpenZipkin 的 b3 headers。**
  - 延伸阅读：**Cindy Sridharan 的《Distributed Systems Observability》（O'Reilly）**。

> [!note] 关键结论
> **尽管在系统层面发出与收集可观测数据很重要，你还必须仔细考虑如何把这些数据加工、分析并解读为可据以驱动决策的可行动信息。**
> **为可视化展示与操作创建 dashboards，以及定义 alerts，对成功的可观测性策略至关重要。**

##### ⑤ Manage APIs as Products: API Lifecycle Management（p66）

- **现代 API 常被设计、构建、运行为"产品"，被内部系统与第三方共同消费，因此必须按产品来管理。**
- 组织层面：**许多大型组织把 API 视为关键且战略性的组件**，因此会**创建 API program 战略，并设定清晰的业务目标、约束与资源**。
- **战略既定后，日常战术方法通常聚焦在 API 生命周期管理上。**
- **Full lifecycle API Management（APIM）跨越 API 的整个寿命**：**从规划阶段开始，到 API 退役时结束**。
- **生命周期中的许多阶段与 API 网关所提供的实现紧密耦合 ⇒ 如果你要支持 APIM，选择合适的 API 网关是一个关键决策。**

> [!note] 核心考点：Axway 的 API 生命周期模型（原书推荐，3 大组件 + 10 个阶段）
> **3 个关键组件：Create（创建）、Control（管控）、Consume（消费）**
> **10 个顶层阶段：**

| # | 阶段 | 内容 |
|---|---|---|
| 1 | **Building** | **设计与构建你的 API** |
| 2 | **Testing** | **验证功能、性能与安全预期** |
| 3 | **Publishing** | **把你的 API 暴露给开发者** |
| 4 | **Securing** | **缓解安全风险与顾虑** |
| 5 | **Managing** | **维护与管理 API，确保它们可用、最新、并满足业务需求** |
| 6 | **Onboarding** | **让开发者快速学会如何消费已暴露的 API**。例如**提供 OpenAPI 或 AsyncAPI 文档**，并**提供门户与沙箱（portal and sandbox）** |
| 7 | **Analyzing** | **启用可观测性并分析监控数据，以理解使用情况并发现问题** |
| 8 | **Promoting** | **向开发者宣传 API**——例如**在 API 市场（marketplace）中列出** |
| 9 | **Monetizing** | **对 API 的使用进行收费与营收归集**（下一节单独展开） |
| 10 | **Retirement** | **支持 API 的弃用（deprecation）与移除**，原因可能包括**业务优先级转移、技术变更、安全顾虑** |

> [!tip] 注意：本书在这里是**唯一一次明确提到 AsyncAPI** 的地方
> 在 **Onboarding** 阶段，原书写道"**offering OpenAPI or AsyncAPI documentation and providing a portal and sandbox**"。
> 但**本书并未展开 AsyncAPI 规范本身**（没有讲 AsyncAPI 的字段、channel、operation 等）。复习时不要误以为本书讲过 AsyncAPI 的细节。

> [!info] 建议复习原书图表：第 66–67 页 - 图 3-8（API gateway lifecycle management）
> 展示 API 生命周期管理如何与 API 网关及后端服务集成。
> 核心结论：**生命周期的多数阶段都"重耦合"到网关实现** ⇒ **网关选型一旦错了，APIM 全流程都会受限**。

##### ⑥ Monetize APIs: Account Management, Billing, and Payment（p68）

- **计费/变现型 API 的话题与 API 生命周期管理紧密相关。**
- 暴露给客户的 API **通常必须被设计为产品**，并通过**开发者门户**提供，**该门户还要包含账户管理与支付选项**。
- **许多企业 API 网关包含变现（monetization）功能**（原书脚注 3 举例：**Apigee Edge 与 3Scale**）。
- **这些支付门户通常与支付方案集成**，例如 **PayPal 或 Stripe**，并**支持配置开发者套餐（developer plans）、限流（rate limits）以及其他 API 消费选项**。

#### A Modern History of API Gateways（p68）

> [!abstract] 为什么要学历史
> 引 Mark Twain（据称）：**"History doesn't repeat itself, but it often rhymes."**（历史不会重演，但常常押韵。）
> **架构风格与模式在软件开发史中以各种"周期"反复出现，运维方法亦然。周期之间通常有进步，但我们要小心别错过历史提供的教训。**
> 目的：**通过回望，在坚实基础上建设、理解基本需求，并尽量避免重犯同样的错误。**

| 时期 | 代表技术 / 事件 | 关键驱动 |
|---|---|---|
| **1990s 起** | **硬件负载均衡器**；Tim Berners-Lee 于 1980 年代末提出 WWW；1990 年代中期进入公众视野；**Netscape Navigator 1994 年底发布**；**Apache Web Server 1995 发布**；**F5 成立于 1996**；dot-com 泡沫与破灭 | Web 1.0：用户用浏览器发 HTTP 请求，**目标页面的整个 HTML 文档在响应中返回**；动态部分用 **CGI + Perl/C 脚本**实现（**这可以说是今天 "FaaS" 的第一形态**） |
| **2000s 初起** | **软件负载均衡器与通用代理**：**HAProxy 2001 发布、NGINX 2002 发布**；同时 **CDN** 与 **WAF** 兴起（**开源 ModSecurity 项目**与 Apache Web Server 的集成，**可以说推动了 WAF 的大规模采用**）；大企业拥抱 **SOA** 与 **WS-* 规范** | 用户数增长 → web 服务器承压 → 需要**分散负载 + 容错**；硬件负载均衡器**昂贵且不灵活**成为约束；内容分享、电商、企业系统集成需求上升 |
| **2000s 中** | **应用交付控制器（ADC）**——术语由 F5 Networks、Citrix、Cisco 等既有网络厂商提出；**BlackBerry 引领手机上网；2007 年第一代 iPhone 发布**；**Web 2.0 + XMLHttpRequest + Ajax** | **Ajax 把数据交换层与表现层解耦**，网页可动态改变内容而无需整页刷新；同时要求**承载更多 SSL 流量、更大（富媒体）payload、不同优先级的请求** |
| **2010s 初** | **第一代 API 网关**：**Twilio**（Jeff Lawson："我们把整个混乱复杂的电话世界简化为五个 API 调用"）、**Google Ads API**、**Stripe**、**Mashape（2007 年底成立）**→ 副产品是**基于 OpenResty 与开源 NGINX 构建的 Kong**；其他：**WSO2 Cloud Services Gateway、Sonoa Systems/Apigee、Red Hat 3Scale Connect** | API 经济兴起；**目标用户首次扩展到开发者**（不仅是平台团队与 sysadmin）；**关注 API 的 SDLC 与系统集成功能**（端点、协议连接器、转换模块）；**开发者门户兴起**；焦点从 **OSI 第 4 层（IP/端口）转向第 7 层（HTTP 元数据：path-based / header-based 路由）** |
| **2015 起** | **第二代 API 网关**：**Netflix Zuul（2013 年中发布，JVM-based，支持服务发现 + 运行时注入 Groovy 脚本）**→ **Spring Cloud Gateway 建于其上**；**Docker 2013 年 3 月发布；Kubernetes 2015 年 7 月 v1.0**；**Envoy Proxy 由 Lyft 工程团队 2016 年开源** → **Ambassador Edge Stack（基于 CNCF Emissary-ingress）、Contour、Gloo Edge**；其他：**Kong、Traefik、Tyk** | 微服务进入主流（Netflix/AWS/Spotify 分享经验）；容器与 Kubernetes 改变运行时；**关注点分离更清晰、更强调开发者自助服务（developer self-service）**；**多语言（polyglot）栈 ⇒ "microservice gateways" 兴起，以语言无关方式提供横切功能** |

**第一代 vs 第二代的关键差异点（原书明确）：**

> [!note] 核心考点
> - **第一代**：大量关注 **API 的 SDLC** 与**系统集成功能**（端点、协议连接器、转换模块）；**由于功能范围广，绝大多数第一代 API 网关是用软件实现的**；**开发者门户**大量出现，支持文档化与结构化共享 API，并提供访问控制、用户/开发者账户管理、发布控制与分析。理论目标是**让 API 易于变现并管理"API 即产品"**。
> - **第一代的一个典型现象**：**功能性与跨功能性关注点（路由、安全、韧性）常常既在边缘做、也在应用与服务内部做。**
> - **第二代**：**目标用户大体相同，但关注点分离更清晰、更强调开发者自助服务**；**从第一代到第二代，功能性与跨功能性需求在网关中的整合程度提高**。
> - 一个张力：尽管 **James Lewis 与 Martin Fowler 的 "smart endpoints and dumb pipes（智能端点、哑管道）"** 被广泛接受，但**多语言栈的普及使得提供语言无关横切功能的"微服务网关"还是出现了**。

> [!warning] 云时代的术语混淆（原书专门提出，p72）
> 引 **Christian Posta** 的博客 *"API Gateways Are Going Through an Identity Crisis"*：
> | 概念 | 定位 |
> |---|---|
> | **API Gateway** | 提供某种形式的 **API 管理**——从**运行在应用层（OSI 第 7 层）的简单适配器式功能**（提供基本横切关注点），一直到**完整的全生命周期 API 管理** |
> | **Edge Proxy（边缘代理）** | **更通用的流量代理或反向代理**，运行在**网络层与传输层（分别是 OSI 第 3 层与第 4 层）**，提供**基本的横切关注点**，**往往不提供 API 特定的功能** |
> | **Ingress Controller** | **Kubernetes 特有的技术**，控制**什么流量进入集群以及这些流量如何被处理** |

#### Current API Gateway Taxonomy（p73）

> [!note] 前提
> **在软件开发行业，术语常常没有精确的一致意见。对"该技术应提供什么功能"有广泛共识，但行业的不同细分有不同需求，因此对 API 网关有不同看法。这导致了若干 API 网关子类型的出现。**

##### Traditional Enterprise Gateways（p73）

- 目标用例：**暴露与管理面向业务的 API**。
- 通常**与完整的 API 生命周期管理方案集成**——这是**在规模上发布、运维与变现 API 时的必要需求**。
- **多数此类网关可能提供开源版本，但通常强烈偏向使用其 open core / 商业版。**
- **运维负担**：这些网关**通常需要部署与运维依赖服务，例如数据存储（data stores）**。**这些外部依赖必须以高可用方式运行**以维持网关的正确运作，**这必须计入运行成本与 DR/BC（灾难恢复/业务连续性）计划。**

##### Microservices / Micro Gateways（p73）

- 主要用例：**把 ingress 流量路由到后端 API 与服务**。
- 与传统企业网关相比：**通常不提供太多 API 生命周期管理特性**。
- **常作为开源提供且功能完整，或作为传统企业网关的轻量版提供。**
- **倾向于作为独立组件部署与运维**，并**常利用底层平台（例如 Kubernetes）来管理任何内部状态**，如 **API 生命周期数据、限流计数（rate limiting counts）、API 消费者账户管理**。
- **由于微服务网关通常使用现代代理技术（如 Envoy）构建，它们与服务网格（尤其是用相同代理技术构建的服务网格）的集成能力通常很好。**

##### Service Mesh Gateways（p74）

- **服务网格自带的 ingress/API 网关，通常被设计为只提供"把外部流量路由进网格"这一核心功能。**
- **因此它们常常缺少一些典型企业特性**，例如**与认证和身份提供方（identity provider）方案的全面集成**，以及**与其他安全特性（如 WAF）的集成**。
- **服务网格网关通常使用自己的内部实现或平台（如 Kubernetes）提供的机制来管理状态。**
- **这类网关还与被关联的服务网格（及其运维需求）隐式耦合 ⇒ 如果你还不打算部署服务网格，那么它很可能不是一个好的首选 API 网关。**

> [!warning] 易错点
> **别因为"服务网格自带网关"就直接用它当企业网关**——它缺少 IdP/WAF 等企业级集成，且**会强制你引入整个服务网格**。

##### Comparing API Gateway Types（表 3-3，p74）

> [!info] 建议复习原书图表：第 74–75 页 - 表 3-3（Comparison of enterprise, microservices, and service mesh API gateway）
> 按 6 个重要标准（Primary Purpose / Publishing Functionality / Monitoring / Handling and Debugging Issues / Testing / Local Development / User Experience）对比三类网关。
> 核心结论：**三类网关的分野不在"路由能力"，而在"谁发布配置、关注什么指标、怎么调试、怎么做本地开发、以及给谁用的 UX"**。

| 标准 | **传统企业 API 网关** | **微服务 API 网关** | **服务网格网关** |
|---|---|---|---|
| **Primary Purpose（主要目的）** | **暴露、组合并管理内部业务 API 及关联服务** | **暴露、组合并管理内部业务服务** | **暴露网格内的内部服务** |
| **Publishing Functionality（发布方式）** | **API 管理团队或服务团队通过管理 API 注册/更新网关**（在成熟组织中通过交付流水线实现） | **服务团队通过声明式代码，作为部署过程的一部分注册/更新网关** | **服务团队通过声明式代码，作为部署过程的一部分注册/更新网格与网关** |
| **Monitoring（监控关注点）** | **面向管理与运维**，例如**按消费者计量 API 调用数、报告错误（如内部 5XX）** | **面向开发者**，例如**延迟、流量、错误、饱和度** | **面向平台**，例如**利用率、饱和度、错误** |
| **Handling and Debugging Issues（问题处理与调试）** | **L7 错误处理（如自定义错误页）**；排障时**用额外日志运行网关/API，并在 staging 环境中调试问题** | **L7 错误处理（自定义错误页、failover 或 payload）**；调试时**配置更详细的监控，并启用流量影子（traffic shadowing）和/或金丝雀（canarying）来复现问题** | **L7 错误处理（自定义错误页或 payload）**；排障时**配置更详细监控和/或使用流量"tapping"来查看与调试特定的服务间通信** |
| **Testing（测试）** | **为 QA、staging、production 运维多个环境**；**自动化集成测试与有门禁的 API 部署**；**使用消费者驱动的 API 版本化来保证兼容性与稳定性（如 semver）** | **支持金丝雀路由与暗发布（dark launching）用于动态测试**；**使用契约测试进行升级管理** | **支持金丝雀路由用于动态测试** |
| **Local Development（本地开发）** | **本地部署网关**（通过安装脚本、Vagrant 或 Docker），并**尽量弥合与生产的基础设施差异**；**使用语言特定的网关 mock 与 stub 框架** | **通过服务编排平台（如容器或 Kubernetes）本地部署网关** | **通过服务编排平台（如 Kubernetes）本地部署服务网格** |
| **User Experience（用户体验）** | **基于 Web 的管理 UI、开发者门户、服务目录** | **IaC 或 CLI 驱动**，配**简单的开发者门户与服务目录** | **IaC 或 CLI 驱动**，配**有限的服务目录** |

#### Case Study: Evolving the Conference System Using an API Gateway（p75）

> [!note] 本章用到的模式
> 本节演示如何用流行的 **绞杀者模式 "strangler fig" pattern**（详见第 8 章 p203）**随时间把系统从单体演化为基于微服务的架构——通过逐步把既有系统的各个部分抽取成可独立部署与运行的服务**。
> 原书脚注 4 给出 Martin Fowler 的 *StranglerFigApplication*。

> [!info] 建议复习原书图表：第 75–76 页 - 图 3-9（Using an API gateway to route to a new Attendee service running independently from the monolith）
> 加入 API 网关后，会议系统架构把外部流量按路径分发到单体与新 Attendee 服务。
> 核心结论：**网关是绞杀者模式在流量层的实现装置**——每抽出一个服务就加一条路由规则。

> [!warning] 反模式警告：不要用单体来做路由（原书 p76，明确反对）
> 许多组织开始这类迁移时，**把服务抽出来了，却让单体应用去承担对外服务的路由以及其他横切关注点**。
> 为什么这是"容易的选择"：**单体本来就早已要为内部功能提供这些能力**。
> 但它导致：
> 1. **单体与服务之间紧耦合**，**所有流量都流经单体应用**，且**配置节奏由单体的部署频率决定**；
> 2. 从流量管理视角看，**单体上增加的负载**以及**一旦失败时更大的爆炸半径（blast radius）**，意味着**运维成本可能很高**；
> 3. **由于发布列车（release train）缓慢或部署失败，导致无法更新路由信息或横切配置，会让你无法快速迭代**。
>
> **因此，我们一般不推荐用单体以这种方式路由流量，尤其当你计划在较短时间内抽取很多服务时。**
>
> **正解**：**只要网关被部署为高可用，并且开发者拥有直接（自助式）访问来管理路由与配置，那么把应用路由与横切关注点抽取并集中到 API 网关，就能同时提供安全性与速度。**

##### Installing Ambassador Edge Stack in Kubernetes（p76）

- 由于会议系统部署在 Kubernetes 集群中，可以**用标准的 Kubernetes 原生方式安装 API 网关**，例如**应用 YAML 配置或使用 Helm**，此外还可以使用命令行工具。
- 例如 **Ambassador Edge Stack** 可以用 **Helm** 安装。
- **部署并配置好网关后，可以按照 Host configuration 教程轻松地从 LetsEncrypt 获取 TLS 证书。**

> [!note] 关键收益（原书 p77 明确列举）
> **一旦 API 网关运行起来并提供 HTTPS 连接，会议系统应用就不再需要关心终止 TLS 连接或监听多个端口。**
> **同样，认证与限流也可以轻松配置，而无需重新配置或部署你的应用。**
> ⇒ 这就是**把横切关注点从应用下沉到基础设施**的直接收益。

##### Configuring Mappings from URL Paths to Backend Services（p77）

**把域名根路径映射到 `legacy` 命名空间中的 `conferencesystem` 服务（端口 8080）：**

```yaml
---
apiVersion: getambassador.io/v3alpha1
kind: Mapping
metadata:
  name: legacy-conference
spec:
  hostname: "*"                        # 匹配所有主机名
  prefix: /                            # 要匹配的路径前缀（此处为根）
  rewrite: /                           # 转发前重写路径
  service: conferencesystem.legacy:8080  # 格式：service-name.namespace:port
```

**再添加一条 Mapping，把 `/attendees` 路径的流量路由到新抽取的（`nextgen`）attendees 微服务：**

```yaml
---
apiVersion: getambassador.io/v3alpha1
kind: Mapping
metadata:
  name: legacy-conference              # 注：原文此处 name 仍为 legacy-conference（疑为笔误，见下方标注）
spec:
  hostname: "*"
  prefix: /attendees                   # 匹配 /attendees 前缀
  rewrite: /                           # 重写为 /，即剥离 /attendees 前缀
  service: attendees.nextgen:8080
```

> [!warning] 原书笔误标注
> 第二段 Mapping 的 `metadata.name` 原文仍写作 **`legacy-conference`**，与上一段重复。按 Kubernetes 语义（以及原书"Another Mapping can be added"的表述），此处**应为另一个名字**（例如 `attendees`）。此处按原文保留并显式标注矛盾。

**`rewrite` 的作用**：**在向目标 Attendee 服务发起调用之前，"重写"URL 元数据中匹配到的前缀路径**。这让 **Attendee 服务看起来请求是以 `/` 路径发起的**，**实际上剥离了路径中的 `/attendees` 部分**。

> [!tip] 演进模式（原书 p78）
> **每从遗留应用抽出一个新微服务就新增一条 Mapping——这个模式可以持续下去。**
> **匹配前缀可以嵌套（例如 `/attendees/affiliation`），也可以使用正则表达式（例如 `/attendees/^[a-z].*"`）。**
> **最终遗留应用变成只剩少数几个功能的小外壳，其他所有功能都由微服务处理，每个微服务都有自己的 Mapping。**

##### Configuring Mappings Using Host-based Routing（p78）

**多数 API 网关也支持基于主机的路由**（例如 `host: attendees.conferencesystem.com`）。**当你需要创建新域名或子域名来承载新服务时很有用。**

```yaml
---
apiVersion: getambassador.io/v3alpha1
kind:  Mapping
metadata:
  name:  attendees-host
spec:
  hostname: "attendees.conferencesystem.com"
  prefix: /
  service: attendees.nextgen:8080
```

- **许多现代 API 网关还支持基于路径或查询字符串的路由。**
- **无论你有什么需求、当前基础设施有什么限制，你都应该能轻松路由到既有应用与新服务。**

> [!warning] 反模式：Avoid Routing on Request Payloads（p78 侧栏，必背）
> **有些 API 网关支持基于请求的 payload 或 body 进行路由，但通常应避免使用**，有两个理由：
> 1. **这常常把高度耦合的领域特定信息泄漏进 API 网关配置**（例如 **payload 往往遵循一个可能在应用中变化的 schema/contract，而网关现在必须与它同步**）；
> 2. **反序列化并解析一个大 payload 以提取路由所需信息，可能在计算上昂贵（且耗时）**。

#### Deploying API Gateways: Understanding and Managing Failure（p79）

> [!note] 为什么这一节至关重要
> **无论部署模式与网关数量如何，API 网关通常处在进入你系统的多数（甚至全部）用户请求的关键路径（critical path）上。**
> - **部署在边缘的网关中断 ⇒ 通常导致整个系统不可用**；
> - **部署在更上游的网关中断 ⇒ 通常导致某个核心子系统不可用**。

##### API Gateway as a Single Point of Failure（p79）

**标准 Web 系统中的单点故障顺序（原书列举，复习时按序记忆）：**

| 顺序 | 组件 | 说明 |
|---|---|---|
| 1 | **DNS** | **第一个明显的单点故障**；通常外部管理，但它一失败你的站点就不可用 |
| 2 | **全局与区域第 4 层负载均衡器** | — |
| 3 | **安全边缘组件**（取决于部署位置与配置） | 例如**防火墙或 WAF** |
| 4 | **API 网关** | **你依赖网关内的功能越多，风险越大、中断影响越大** |

- 另一个风险放大因素：**由于 API 网关常参与软件发布，其配置也在持续更新**。
- ⇒ **能够快速检测并解决问题、并缓解风险至关重要。**

> [!warning] 易错点：安全组件可能"fail open"（原书侧栏，p79）
> **取决于产品、部署与配置，某些安全组件可能"fail open（失败即放行）"——即如果该组件失败，流量会被直接透传给上游组件或后端。**
> - **对某些以可用性为最高目标的场景，这是期望行为**；
> - **但对另一些场景（例如金融或政府系统），这很可能不是。**
> ⇒ **务必挑战你当前安全配置中的假设。**

##### Detecting and Owning Problems（p79）

- **检测问题的第一阶段：确保你正在收集并能访问来自监控系统的适当信号——即来自 metrics、logs 与 traces 的数据。**
- **任何关键系统都应有一个明确定义的、拥有它并对任何问题负责的团队。**
- **团队应当沟通 SLO（服务级别目标），这些 SLO 可被编入（codified into）SLA（服务级别协议），用于内部与外部客户。**

> [!info] 延伸阅读（原书侧栏，p80）
> - 可观测性方法：**Brendan Gregg 的 USE 方法（utilization, saturation, errors）**、**Tom Wilkie 的 RED 方法（rate, errors, duration）**、**Google 的四个黄金信号（four golden signals of monitoring）**。
> - 组织目标与流程：**Google 的《Site Reliability Engineering》（SRE）书**。

##### Resolving Incidents and Issues（p80）

- **首要原则：在你的系统中运行的每个 API 网关都需要一个所有者（owner），当该组件出问题时该所有者要负责。**
  - **小组织**：可能是**同时也负责底层服务的开发者或 SRE 团队**；
  - **大组织**：可能是**专门的基础设施团队**。
- **由于 API 网关处在请求的关键路径上，该拥有团队的一部分人应当按需 on-call（可能是 24/7/365）。**
- **on-call 团队面临的棘手任务：既要尽可能快地修复问题，又要收集足够信息（或定位并隔离系统与配置）以弄清到底出了什么问题。**
- **事故之后**：**组织应努力进行 blameless postmortem（无指责复盘），并记录与分享全部学习所得。** 这些信息
  - **可用于防止该问题再次发生**；
  - **对正在学习该系统的工程师、以及处理类似技术或挑战的外部团队非常有用**。
  - 延伸：**Learning from Incidents 网站**（原书脚注 5 推荐）。

##### Mitigating Risks（p80）

- **任何处在处理用户请求关键路径上的组件，都应在与成本和运维复杂度相称的前提下做到尽可能高可用。**
- **在 API 网关领域，高可用通常从运行多个实例开始：**
  - **本地/托管（on-premise/co-lo）实例** ⇒ **运行多个（冗余的）硬件设备，理想情况下分布在不同地点**；
  - **云上** ⇒ **在多个可用区/数据中心与区域中设计与运行 API 网关实例**。
- **如果在 API 网关实例前面部署了（全局）负载均衡器，那么必须用健康检查与故障转移流程进行适当配置，并且这些流程必须被定期测试。**
  - **当 API 网关实例以 active/passive 或 leader/node 模式运行时，这一点尤其重要。**

**故障转移事件中的常见问题（原书列举）：**

| 问题 | 描述 |
|---|---|
| **用户客户端状态管理问题** | **后端状态没有被正确迁移**，导致 **sticky sessions（粘性会话）失败** |
| **性能不佳** | **客户端没有被基于地理因素重定向**（例如**当东海岸数据中心可用时，欧洲用户却被重定向到美国西海岸**） |
| **意外的级联失败（cascading failure）** | 例如**一个有故障的 leader election 组件导致死锁，进而使所有后端系统不可用** |

#### Common API Gateway Implementation Pitfalls（p81）

> [!abstract] 三大陷阱
> **没有任何技术是银弹；而当你手里有一把技术锤子时，一切都容易看起来像钉子。** API 网关这把"锤子"有几个常见陷阱/反模式，**你应始终设法避免**。

##### 陷阱 1：API Gateway Loopback（p81）

- **起因（往往是善意的）**：**当组织只有少量服务时，通常不值得安装服务网格**，但**又需要服务网格功能的一个子集，特别是服务发现（service discovery）**。
- **"容易的实现"**：**把所有流量都经由边缘/API 网关路由**，由网关**维护所有服务位置的官方目录**。此时该模式看起来像一个 **"hub and spoke（星型/轮辐）"网络图**。
- **挑战以两种形式出现：**
  1. **当所有服务间流量都先离开网络、再经由网关重新进入**，这会带来**性能、安全与成本顾虑**（**云厂商通常对 egress 与跨可用区流量收费**）；
  2. **该模式无法扩展到超过少数几个服务**——**网关会过载并成为瓶颈**，并且**它成为一个真正的单点故障**。
  - 此外：**这也会给可观测性增加复杂性，因为多次往返（multiple cycles）会让理解每次调用发生了什么变得困难。**

> [!warning] 案例中的具体表现（原书 p82）
> 看看当前配置了两条 Mapping 的会议系统，就能看到这个问题正在浮现：
> **任何外部流量（如用户请求）都被 API 网关正确路由到目标服务；但遗留应用如何发现 Attendee 服务的位置？**
> - **常见的第一反应**：**把所有请求都路由回那个可公开寻址的网关**（例如**遗留应用去调用 `www.conferencesystems.com/attendees`**）；
> - **正确做法**：**遗留应用应当使用某种内部服务发现机制，并把所有内部请求保持在内部网络之内。**
> （第 4 章会讲如何用服务网格实现这一点。）

##### 陷阱 2：API Gateway as an ESB（p82）

- **绝大多数 API 网关支持通过创建插件或模块来扩展其开箱即用的功能**：
  - **NGINX 支持 Lua 模块**（**OpenResty 与 Kong 借此发力**）；
  - **Envoy Proxy 最初用 C 支持扩展，现在支持 WebAssembly filters**；
  - **Netflix Zuul 最初通过 Groovy 脚本支持扩展**。
- **这些插件实现的许多用例极其有用**，例如 **authn/z、过滤（filtering）与日志（logging）**。
- **但把这些插件当成放业务逻辑的地方是很诱人的——这是把你的网关与服务/应用高度耦合的一条路。**
- **后果**：
  - **导致一个潜在脆弱的系统**——**单个插件中的一处变更会在整个组织中泛起涟漪**；
  - **或者在发布时增加额外摩擦**，因为**目标服务与插件必须以 lockstep（步调一致）方式部署**。

> [!warning] 易错点
> **网关插件里放业务逻辑 = 把网关变成 ESB（企业服务总线）**。判断标准很简单：**如果改插件必须和改业务服务同步发布，那你已经踩坑了。**

##### 陷阱 3：Turtles (API Gateways) All the Way Down（p82）

- **"如果一个 API 网关是好的，那更多一定更好，对吧？"**
- **常见现象**：在大型组织中发现**多个 API 网关**被部署，**常呈层级式（hierarchical）**，或**用于划分网络或部门**。
- **意图通常是好的**：**要么为内部业务线提供封装，要么为每个网关做关注点分离**（例如"这是传输安全网关，这是认证网关，这是日志网关……"）。
- **常见的坑在"变更成本过高"时露出头来**：
  - **为了发布一个简单的服务升级，你必须与大量网关团队协调**；
  - **出现可理解性问题**（"谁拥有 tracing 功能？"）；
  - **或者性能受影响——因为每一次网络跳数自然都会带来成本**。

#### Selecting an API Gateway（p83）

##### Identifying Requirements（p83）

- **任何新的软件交付或基础设施项目的第一步之一，就是识别相关需求。**
- **这看似显而易见，但太容易被闪亮的技术、神奇的营销或漂亮的销售文档分散注意力！**
- 可回到本章前文的 **"Why Use an API Gateway?"（p61）** 一节，详细探讨选型过程中**应该考虑的高层需求**。
- **重要的是提出既聚焦当前痛点、也聚焦你未来路线图的问题。**

##### Build Versus Buy（p83）

- **常见讨论**：选择 API 网关时的 **"造还是买"** 困境。
- 为何在网关上尤其容易出现这种想法：**网关所提供的功能会让一些工程师倾向于认为——他们能比现有厂商做得"更好"，或者他们的组织 somehow "很特殊"、会从定制实现中受益。**
- **原书总体立场**：**我们认为 API 网关组件已经足够成熟，因此通常最好是采用一个开源实现或商业方案，而不是自己造。**
- **三个常见挑战：**

| 挑战 | 说明 |
|---|---|
| **低估总拥有成本（TCO）** | **许多工程师会低估：工程化一个方案的成本、持续的维护成本、以及持续的运维成本** |
| **没有考虑机会成本（opportunity cost）** | **除非你是云或平台厂商，否则一个定制 API 网关极不可能给你带来竞争优势。把功能建在离你整体价值主张更近的地方，能为客户交付更多价值。** |
| **不了解当前的技术方案/产品** | **开源与商业平台组件领域变化都很快，保持最新是有挑战的——但这正是技术领导者角色的核心部分。** |

##### ADR Guideline: Selecting an API Gateway（表 3-4，p84）

| 组成 | 内容 |
|---|---|
| **Decision** | 我们应该如何为组织选择 API 网关？ |
| **Discussion Points** | • 我们是否**识别并排定了**与选择 API 网关相关的**全部需求的优先级**？<br>• 我们是否**识别了组织内已在这一领域部署的当前技术解决方案**？<br>• 我们是否**知道全部团队与组织约束**？<br>• 我们是否**探索了与该决策相关的未来路线图**？<br>• 我们是否**诚实地计算了"造 vs 买"的成本**？<br>• 我们是否**探索了当前技术版图、并了解全部可用方案**？<br>• 我们是否在分析与决策中**咨询并告知了所有相关干系人**？ |
| **Recommendations** | • **特别关注你在以下方面的需求**：降低 API/系统耦合、简化消费、保护 API 免于过度使用与滥用、理解 API 如何被消费、把 API 当产品管理、变现 API。<br>• **要问的关键问题包括**：**是否已有 API 网关在用？是否已拼装了一组技术来提供类似功能（例如硬件负载均衡器 + 一个执行认证与应用级路由的单体应用）？当前你的边缘栈由多少组件构成（例如 WAF、LB、边缘缓存等）？**<br>• **关注团队内的技术技能水平、可投入 API 网关项目的人力、可用资源与预算等。**<br>• **重要的是识别所有可能影响流量管理与网关其他功能的规划变更、新特性与当前目标。**<br>• **计算所有当前"类 API 网关"实现与潜在未来方案的 TCO。**<br>• **咨询知名分析机构、趋势报告与产品评测，以了解全部当前可用方案。**<br>• **选择与部署 API 网关会影响许多团队与个人**，务必咨询**开发者、QA、架构评审委员会、平台团队、InfoSec** 等。 |

#### 第 3 章 Summary（p85）

> [!note] 核心考点：第 3 章 5 条 takeaways
> 1. **API 网关是迁移与演进系统的非常有用的工具**；并已**动手**用它路由到从 conference 系统中抽取出来的 Attendee 服务。
> 2. **探索了当前 API 网关的分类学与部署模型**，这使你能够**思考如何管理"所有用户流量都经由边缘网关路由"这种架构中的潜在单点故障**。
> 3. **在"在系统（ingress）边缘管理流量"的概念之上，你学习了服务到服务通信，以及如何避免常见陷阱，例如把 API 网关部署成一个功能更少的 ESB。**
> 4. **所有这些知识的结合，使你具备了做出有效选择所需的关键思考点、约束与需求。**
> 5. **与软件架构师或技术领导者要做的大多数决策一样，没有唯一正确答案，但往往会有不少糟糕的方案需要避开。**

> [!question] 第 3 章自测（4 题）
> 1. 反向代理、负载均衡器、API 网关在能力上的分界线分别在哪几项？
> 2. 三类网关（企业 / 微服务 / 服务网格）在"谁来发布配置"和"监控关注点"上有何不同？
> 3. 为什么"网关回环（loopback）"既贵又危险？
> 4. 为什么不建议用请求 payload 做路由？

### 第 4 章 Service Mesh: Service-to-Service Traffic Management（p87）

> [!abstract] 第 4 章主线
> 第 3 章解决了**外部流量进入系统（ingress / 南北向）**的问题；本章解决**内部 API 的流量——即服务到服务通信（东西向）**，目标同样是**可靠、可观测、安全**。
> 一句话定义：**服务网格是一种"管理分布式软件系统内所有服务到服务（或应用到应用）通信"的模式。**
> 原书的克制态度值得记住：**"即便这个技术选择也不是 slam dunk；与所有架构决策一样，存在权衡；当你扮演架构师角色时，没有免费午餐。"**

#### Is Service Mesh the Only Solution?（p87）

- **几乎每个基于 Web 的软件应用都需要发起"类服务到服务"的调用**，哪怕只是一个单体应用与数据库交互。
- **因此，管理这类通信的方案早已存在。**
- **最常见的方案是使用语言特定的库**，例如 **SDK 库或数据库驱动**。这些库**把应用级调用映射到服务 API 请求**，并**管理相应的流量**，通常通过 **HTTP 或 TCP/IP 协议**。
- 随着现代应用设计**拥抱面向服务的架构**，**服务到服务调用的问题空间扩大了**。**一个服务常常需要调用另一个服务的 API 来满足用户请求。**
- **除了提供路由机制，你通常还需要可靠性、可观测性与安全性。**
- **库方案与基于服务网格的方案往往都能满足你的服务到服务通信需求。**
- **原书立场**：**我们看到了服务网格的快速采用，尤其在企业语境中；并且随着消费者与提供者数量增加，它通常是最具可扩展性、可维护性、安全性的选项。因此本章主要聚焦服务网格模式。**

##### Guideline: Should You Adopt Service Mesh?（表 4-1，p88）

| 组成 | 内容 |
|---|---|
| **Decision** | 你应该用**服务网格还是库**来路由服务流量？ |
| **Discussion Points** | • 你的组织内**是否使用单一编程语言**？<br>• 你是否**只需要为 REST 或类 RPC 通信提供简单的服务到服务路由**？<br>• 你是否有**跨功能需求**，需要**更高级的特性**，例如**认证、授权或限流**？<br>• 你是否**已经有方案在位**，或者是否有**组织级强制要求**：所有流量必须经过你网络内的某些组件？ |
| **Recommendations** | • **如果你的组织强制使用单一编程语言或框架，你通常可以利用语言特定的库或机制来做服务到服务通信。**<br>• **始终使用满足需求的最简单方案，同时着眼不远的未来与已知需求。**<br>• **如果你有高级的跨功能需求，尤其是跨使用不同编程语言或技术栈的服务，服务网格可能是最佳选择。**<br>• **始终在组织内做尽职调查**，了解已有的强制要求、方案与组件。 |

#### Case Study: Extracting Sessions Functionality to a Service（p88）

**需求**：会议所有者要求支持一个核心新特性——**通过移动应用查看与管理参会者的会议场次（sessions）**。

**表 4-2：ADR501 把 sessions 从遗留会议系统中分离**

| 字段 | 内容 |
|---|---|
| **Status** | Proposed |
| **Context** | 会议所有者提出了另一个新特性。**市场团队相信：如果参会者能通过移动应用查看会议场次的详情并表明他们的兴趣，参会者的参与度会提高。**市场团队还希望**能看到有多少参会者对每场场次感兴趣**。 |
| **Decision** | 采取一个演进式步骤，**把 Session 组件拆分为独立服务**。这将允许**对 Session 服务做 API-First 开发**，并允许该 API **被遗留 conference 服务调用**；这也将允许 **Attendee 服务直接调用 Session 服务的 API**，以便**向移动应用提供场次信息**。 |
| **Consequences** | • **遗留应用在处理所有与场次相关的查询时（无论既有功能还是新功能）都会调用新的 Session 服务。**<br>• **当用户想查看、添加或移除他们在某会议上感兴趣的场次时，Attendee 服务将需要调用 Session 服务。**<br>• **当会议管理员想查看谁在参加每场场次时，Session 服务将需要调用 Attendee 服务**以确定谁在参加每场场次。<br>• **Session 服务可能成为架构中的单点故障**，我们可能需要采取措施缓解运行单个 Session 服务的潜在影响。<br>• **由于参会者在会议直播活动期间查看与管理场次的行为会急剧增加，我们还需要应对巨大的流量尖峰**，以及**一个或多个 Session 服务变得过载或以降级方式运行**的可能性。 |

> [!info] 建议复习原书图表：第 89 页 - 图 4-1（C4 Model showing the extraction of the Session service from the conference system）
> 展示把 Session 服务从会议系统抽取出来的 C4 模型。
> 核心结论：**本例出现了双向依赖（Attendee → Session 且 Session → Attendee）**——这类循环依赖是抽取服务时的经典信号，也是**必须用服务网格做服务级授权**的现实理由。

> [!warning] 关键提醒：不要用网关来暴露这个内部服务（原书 p90 明确）
> **注意：尽管新的 Session 服务不需要对外暴露，你本可以轻易地通过 API 网关暴露它、并配置遗留系统与 Attendee 服务都经由网关的外部地址来调用它，从而满足上述 ADR 中的路由与可靠性要求。**
> **但这正是第 3 章 p81 学过的 "API gateway loopback" 反模式。** 该反模式**会导致本应留在内部的流量可能离开你的网络**，从而带来**性能、安全与（云厂商）成本**方面的影响。

> [!info] 原书脚注 1（p90）
> **Linkerd 项目源自 Twitter 的 Finagle 技术**，后者是**为构建 Twitter 分布式应用的开发者提供通信框架**而建的。**Linkerd 现已演进为一个已毕业的 CNCF（Cloud Native Computing Foundation）项目。**

#### What Is **服务网格** Service Mesh?（p90）

**定义**：从根本上说，**"服务网格"是一种管理分布式软件系统内所有服务到服务（或应用到应用）通信的模式。**

**与 API 网关模式的重叠与两大差异：**

| 差异 | 说明 |
|---|---|
| ① **优化的流量方向** | **服务网格实现被优化用于处理集群或数据中心内部的服务到服务（东西向）流量** |
| ② **通信发起方** | 由此推论：**通信的发起方通常是一个（某种程度上）已知的内部服务**，而**不是用户设备**，也**不是运行在你应用之外的系统** |

**服务网格模式聚焦提供**：**流量管理（路由）、韧性（resilience）、可观测性（observability）与安全性（security）**，用于服务到服务通信。

> [!note] 时间线考点
> **"service mesh" 这个词是 2016 年由 Buoyant 团队创造的**，用于解释他们的 **Linkerd** 技术的功能。
> 这与 **Google 赞助的 Istio** 等相关技术的引入一起，使得 "service mesh" 一词在**云计算、DevOps 与架构**领域被快速采用。

> [!warning] 易错点：Service Mesh ≠ Mesh Networking（原书侧栏，p90）
> **不要把服务网格与 mesh networking（网状网络）混淆**——后者是**一种更低层的网络拓扑**，在 **IoT** 语境中以及**在偏远或挑战性场景（如灾难救援）中实现移动通信基础设施**时日益普遍。
> **服务网格实现是构建在既有网络协议与拓扑之上的。**

**与 API 网关相同的高层结构：控制平面 + 数据平面**

| 组件 | 服务网格中的职责 |
|---|---|
| **Control plane** | **运维人员与服务网格交互的地方**：定义**路由、策略与所需遥测** |
| **Data plane** | **控制平面所指定的全部工作实际发生的地方**：网络包被路由、策略被强制执行、遥测被发出 |

> [!note] 与 API 网关的关键区别
> **在服务网格中，这两个组件总是被分开部署（always deployed separately）**；而 API 网关中"通常可以打包在一起或分开部署"。

**Kubernetes 中的配置流程（原书逐步描述）：**

1. **人工运维人员先用 Custom Resource 配置定义路由与策略**——例如本案例中"**指定 Attendee 服务可以调用 Session 服务**"；
2. 然后通过**命令行工具（如 `kubectl`）或持续交付流水线**把它 **"apply" 到集群**；
3. **运行在 Kubernetes 集群内的 service mesh controller 应用充当控制平面**，**解析该配置**；
4. 控制平面**指示数据平面**——通常是**一系列与每个 Attendee 和 Session 服务并排运行的 "sidecar" 代理**——**去执行这些配置**。

> [!info] 建议复习原书图表：第 91 页 - 图 4-2（Topology of services and control plane and data plane of a service mesh，以 Istio 为例）
> 展示服务与服务网格控制平面、数据平面的拓扑。
> 核心结论：**集群内所有服务到服务流量都经由 sidecar 代理路由，通常是透明地（底层应用并不知道有代理参与）**——这使得全部流量都能被按需路由、观测与保护。

**Sidecars and Proxies（术语辨析，p91）**

> [!warning] 易错点："sidecar" 与 "proxy" 不能简单互换
> 在服务网格语境中你常看到 "sidecars" 和 "proxies" 被**互换使用**，但**这在技术上不正确**：
> - **"sidecar" 是一个通用的模式**，在服务网格中**通常是用一个 proxy 来实现的**；
> - **因此任何 "sidecar" 的用法都应加上 "proxy" 后缀（例如 "sidecar proxy"）。**
>
> **Sidecar 模式的来源与定义**：**灵感来自摩托车的挎斗（motorcycle sidecar）**，包括**把一个应用或服务的功能隔离（segregating）成一系列独立的进程，这些进程运行在同一个网络与进程命名空间内**。
> 在软件架构中，**sidecar 附着在一个父应用上，并以松耦合方式扩展/增强其功能**。
> **这个模式允许你为应用添加大量能力，而无需使用语言特定的库或其他技术。**

##### What Functionality Does a Service Mesh Provide?（p92）

- **在网络层面，服务网格代理充当 full proxy（全代理）**：**接受来自其他服务的所有入站流量，也发起对其它服务的所有出站请求**。这包括**所有 API 调用以及其他请求与响应**。
- **与 API 网关的关键区别**：**服务网格数据平面到服务的映射通常是一对一（one-to-one），这意味着服务网格代理不会跨多个服务聚合调用。**
- **提供的横切功能**：**用户验证（user verification）、请求限流、超时/重试**；并可提供 **metrics、logs、trace 数据**以支持可观测性。
- **这正是演进本案例（抽取 Session 服务，并从遗留会议系统与 Attendee 服务两处调用它）所需要的功能。**

> [!note] 核心考点：Full Proxy vs Half Proxy（原书侧栏，p93）
> **典型地，所有服务网格代理都以 "full proxies" 方式运作**，因为它们需要**观测与操纵流经网格的全部流量**。
> | 对比 | 说明 |
> |---|---|
> | **Full proxy（全代理）** | **处理客户端与服务器之间的全部通信**。根本区别在于：**全代理维护两个不同的网络栈——一个在客户端侧，一个在服务端侧——并且对两侧都做完整代理**。**由于代理处在全部通信的中间，就可以对两侧、两个方向上的流量进行操纵、丢弃、观测以及做任何需要做的事。** |
> | **Half proxy（半代理）** | 相对而言不处理全部通信 |
>
> **代价**：**这种能力与灵活性当然伴随着权衡——全代理需要更多资源，并可能给通信引入更多开销/延迟。**

- **少数服务网格（相比 API 网关不那么常见）也提供使开发者能管理 API 生命周期的附加特性**：例如**关联的服务目录（service catalog）**可协助**使用服务 API 的开发者的入职与管理**；或**开发者门户**提供**账户管理与访问控制**。**一些服务网格还提供策略与流量管理的审计（auditing），以满足企业治理要求。**

##### Where Is a Service Mesh Deployed?（p93）

- **服务网格部署在内部网络或集群之内。**
- **大型系统或网络通常通过部署多个服务网格实例来管理，通常每个网格跨越一个网络分段或业务域。**

**Is a Service Mesh Deployed at the Edge?（p93）**

- **尽管部署在集群内，服务网格也可能向网络 DMZ 内、向外部系统、或向额外的网络或集群暴露端点。**
- **这通常通过一个被称为 "mesh gateway"、"terminating gateway" 或 "transit gateway" 的代理来实现。**
- **这类外部网关通常不提供面向外部的 API 网关常见的那种功能水平。**
- **关于"涉及这些服务网格网关的流量管理到底算南北向还是东西向"存在一些争论**，而**这可能影响需求与所需的安全策略等。**

> [!info] 建议复习原书图表：第 93–94 页 - 图 4-3（A typical service mesh topology, deployed across two clusters）
> 展示跨两个集群部署的典型服务网格拓扑（实线箭头表示服务网格流量）。
> 核心结论：**单个网格通常跨越一个网络分段或业务域；跨集群/跨网的场景需要 mesh/terminating/transit gateway 这类特殊代理**。

##### How Does a Service Mesh Integrate with Other Networking Technologies?（p94）

- **现代网络栈可能有很多层**，**尤其在云技术中，虚拟化与沙箱化发生在多个层面**。
- **服务网格应当与这些其他网络层和谐共处**，但**开发者与运维人员也需要意识到潜在的交互与冲突**。

> [!info] 建议复习原书图表：第 94–95 页 - 图 4-4（OSI model showing that a service mesh operates between layers 3 and 7）
> 把服务网格放在 OSI 模型第 3 层与第 7 层之间。
> 核心结论：**服务网格横跨 L3/L4 与 L7**——它既能做 IP/端口级的策略，也能做 L7 的负载均衡与身份/授权，这正是它区别于传统网络层设施的地方。

**以 Kubernetes 为例的层次关系：**

| 层 | 机制 | 层级 |
|---|---|---|
| 寻址 | **一个 Service 可以通过一个映射到 IP 地址的既定名称来定位与寻址同集群内的另一个 Service** | — |
| 基本流量控制安全策略 | **NetworkPolicies**，**在 IP 地址与端口级别控制流量** | **OSI 第 3 或 4 层** |
| 额外策略控制 | **通常由集群的 CNI（Container Networking Interface）插件提供** | — |
| **服务网格** | **可以覆盖默认的 CNI "服务名→IP 地址"解析与路由**，并提供额外功能 | **L3/4 与 L7** |

**服务网格能提供的额外功能（原书列举）：**

1. **透明的跨集群路由（transparent routing across clusters）**；
2. **第 3/4 层与第 7 层安全的强制执行**（例如**用户身份与授权**）；
3. **第 7 层负载均衡**（**如果你在使用多路复用的 keepalive 协议如 gRPC 或 HTTP/2，这很有用**）；
4. **服务到服务级别以及贯穿整个网络栈的可观测性**。

> [!tip] 为什么 L7 负载均衡对 gRPC 特别重要
> gRPC/HTTP/2 用**单条长连接多路复用多个请求**，传统 L4 负载均衡会把所有请求都打到同一个后端实例上（连接级均衡而非请求级均衡）。**只有 L7 负载均衡才能把 multiplexed keepalive 连接上的请求真正分散开。**

#### Why Use a Service Mesh?（p96）

> [!abstract] 五大理由
> 与决定是否部署 API 网关类似，决定是否采用服务网格也是一个**多面（multi-faceted）**话题——**你要在短期实现收益与成本、和长期可维护性需求之间取得平衡**。
> 你可能对每个或所有内部服务都有的 API 相关横切关注点包括：**产品生命周期管理（增量发布服务的新版本）、可靠性、多语言通信支持、可观测性、安全性、可维护性、可扩展性**。**服务网格能帮助解决全部这些。**

| # | 理由 |
|---|---|
| ① | **Enable fine-grained control of service routing, reliability, and traffic management** |
| ② | **Improve observability of interservice calls（提供透明可观测性）** |
| ③ | **Enforce security：transport encryption、authentication、authorization** |
| ④ | **Support cross-functional communication requirements across a variety of languages** |
| ⑤ | **Separate ingress and service-to-service traffic management** |

##### ① Fine-grained Control of Routing, Reliability, and Traffic Management（p96）

**问题复杂度**：在分布式微服务系统中路由流量**可能比初看起来更有挑战性**：
- 通常**一个服务会有多个实例**被部署到环境中，目标是**同时改善性能（跨服务做负载均衡）与可靠性（提供冗余）**；
- 此外，**许多现代基础设施平台构建在"商用硬件（commodity hardware）"上**，表现为**短暂的计算资源，可能随时关机、重启或消失**；这意味着**服务的位置可能每天都在变（或每分钟都在变！）**。

**为什么不能对每个内部服务都前置一个 API 网关（原书明确）：**

> [!note] 核心考点
> 你当然可以**采用第 3 章学到的路由技术与相关方法**。但这里的挑战是：
> - **内部服务与 API 的数量，通常远多于你的应用对外暴露的外部 API 数量**；
> - 而且**内部系统及其对应 API 与功能的变化节奏通常快得多**。
> ⇒ 因此，**如果你在每个内部服务前面都部署一个 API 网关，运维成本会急剧上升**——**无论是所需的计算资源，还是人力维护成本**。

**Transparent routing and service name normalization（p97）**

- **从根本上说，路由是为网络内、或多个网络之间/跨网络的流量选择一条路径的过程。**
- 在 Web 应用中，**网络级路由历来在 TCP/IP 栈与相关网络基础设施内处理（OSI 第 3/4 层）**——这意味着**只需要连接目标方与发起方的 IP 地址与端口**。
- **前云时代、以及常有本地数据中心的场景**：**内部服务的 IP 地址往往固定且众所周知**。**即便 DNS 被广泛用于把域名映射到 IP，遗留应用与服务仍在使用硬编码 IP 地址** ⇒ **服务位置的任何变更都需要重新部署所有调用它的服务。**
- **云的采用与基础设施的短暂性**：**计算实例及其对应服务的 IP 地址会定期变化** ⇒ **硬编码 IP 与端口就必须频繁修改**。**随着微服务架构流行，重新部署的痛苦随应用中服务数量增加而增加。**
- **早期微服务采用者的解法**：**实现外部的 "service discovery" 目录或注册表**，**包含服务名到 IP 地址（们）与端口的动态映射**（原书脚注 3：**Airbnb 的 SmartStack 是最早的外部微服务服务发现实现之一**）。

**服务网格的解法（两大收益）：**

| 收益 | 说明 |
|---|---|
| **动态查找** | 服务网格**可以在服务外部处理"服务名 → 位置"的动态查找，并且是透明地**——**无需修改代码、重新部署或重启** |
| **命名归一化（normalize naming）** | 服务网格可以**利用 "environment awareness（环境感知）" 结合"存储在应用外部的配置"，跨环境归一化命名** |

**具体例子（原书给出，务必记住这个映射方式）：**

| 环境 | 代码级服务名 | 被透明映射到的环境特定位置 |
|---|---|---|
| **production（部署到生产的服务网格会识别出自己运行在 production）** | `sessions-service` | `AWS-us-east-1a/prod/sessions/v2` |
| **staging（同样代码 + 适当配置的服务网格）** | `sessions-service` | `internal-staging-server-a/stage/sessions/v3` |

> 查找来源是**一个服务注册表（service registry）**，它**可能与网格集成，或在网格外部运行**。

**Reliability（p97）**

- **现代计算与集群环境的短暂性，除了位置变化外还带来可靠性挑战。**
- 例子：**每个服务都必须正确处理与它正在交互的另一个服务的通信问题**——包括**某个服务的连接被中断、某个服务暂时不可用、或某个服务响应缓慢**。
- **这些挑战可以在代码中用众所周知的可靠性模式来处理**，例如：**retries（重试）、timeouts（超时）、circuit breakers（熔断）、bulkheads（舱壁）、fallbacks（回退）**。
  - 延伸阅读：**Michael Nygard 的《Release It! Design and Deploy Production-Ready Software》（第二版）**。
- **但在代码中实现这些功能通常会导致不一致的行为，尤其在不同语言与平台之间**（详见后文"跨语言支持"一节）。
- **由于服务网格参与发起并管理每一次服务到服务通信，它提供了统一实现这些可靠性模式的理想位置**，以提供**容错（fault-tolerance）与优雅降级（graceful degradation）**。
- **根据实现不同，服务网格还能检测问题并在整个网格中共享这些信息**，使网格内每个服务都能**就如何路由流量做出适当决策**——例如**如果某服务的响应延迟在上升，所有调用该目标服务的服务都可被指示改为启动它们的回退动作（fallback actions）**。

> [!info] 案例中的可靠性设计（原书 p98 详述，值得完整记住）
> 服务网格让你能够定义**与新 Session 服务通信时如何处理任何失败**。
> 场景：**想象几千名参会者刚看完上午的主题演讲，想查看他们当天的日程**。**这股突发的流量尖峰可能导致 Session 服务行为降级。**
> - **对大多数用例，你会定义适当的超时与重试**；
> - **你也可以定义一个触发应用行为的熔断（circuit-breaking）动作**：例如，**如果从 Attendee 服务到 Session 服务、用于获取参会者当日场次日程的 API 调用反复失败，你可以在服务网格中触发一个熔断器，让所有对该服务的调用快速失败（以便该服务恢复）**；
> - **在移动应用中，你很可能通过"回退"来处理这个失败——渲染整个会议的场次日程，而不是个人日程。**

**Advanced traffic routing: Shaping, policing, splitting, and mirroring（p98）**

| 概念 | 定义 | 要点 |
|---|---|---|
| **Traffic shaping（流量整形）** | **一种带宽管理技术：延迟部分或全部网络流量，以匹配一个期望的流量轮廓（desired traffic profile）**。**用于优化或保证性能、改善延迟、或通过延迟某些类型的流量来增加另一些类型流量的可用带宽** | **最常见的类型是 application-based traffic shaping**：**先用 fingerprinting（指纹识别）工具识别出感兴趣的应用，再让它们受制于整形策略**。**在东西向流量中，服务网格可以生成或监控这些指纹**，例如**服务身份（service identity）或其代理指标**，或**一个包含相关元数据的请求头**——例如**一个请求是来自会议应用的免费层用户还是付费客户** |
| **Traffic policing（流量监管）** | **监控网络流量是否符合某个流量策略或契约，并采取措施强制执行该契约的过程**。**违反策略的流量可能被立即丢弃、被标记为不合规、或保持原样，取决于管理策略** | 用途：**防止一个发生故障的内部服务发起 DoS 攻击**；或**防止一个关键或脆弱的内部资源被流量过度饱和（例如一个数据存储）**。<br>**在云技术与服务网格出现之前，内部网络中的流量监管通常只在企业语境中用专用硬件或软件设备（如 ESB）实现。云计算与 SDN 通过安全组（SGs）与网络访问控制列表（NACLs）使流量监管技术更容易被采用。** |
| **Splitting / Mirroring** | 服务网格**允许对流量整形、拆分（splitting）与镜像（mirroring）进行细粒度控制**，从而**可以逐步把流量从目标服务的一个版本迁移到另一个版本** | 详见**第 5 章 p131 "Release Strategies"**，会看它如何用于**促进"构建"与"发布"的分离**，用于基于流量的发布策略 |

> [!note] 服务内部也可以配合
> **在管理东西向通信时，网络或集群边界内的服务可能会意识到某个流量契约，并在内部应用流量整形以确保其输出保持在契约之内。**
> 例如：**你的 Attendee 服务可以实现一个内部限流器，防止在特定时间段内对 Session 服务 API 发起过多调用。**

##### ② Provide Transparent Observability（p99）

- **运维任何分布式系统（如微服务应用）时，观测终端用户体验与任意内部组件的能力，对故障识别与调试相应问题至关重要。**
- **历史上，采用系统级监控需要在应用内集成高度耦合的运行时 agent 或库**，这**要求在初次上线时部署所有应用，并在未来每次升级时都如此**。
- **服务网格可以提供所需的部分可观测性**（**特别是应用层 L7 与网络层 L4 指标**），**并且是透明地提供**。**任何遥测收集组件或服务网格本身的相应更新，都不应要求重新部署所有应用。**
- **但服务网格能提供的可观测性是有局限的**，**你还应当使用语言特定的指标与日志发送库来 instrumentation 你的服务。**

> [!note] 分工原则（案例）
> **服务网格会提供 Session 服务 API 调用的"数量、延迟与错误率"指标**；而**你通常还会决定记录这些 API 调用的业务特定指标与 KPI**。
> ⇒ **网格看通信，应用看业务**——两者互补，不可互相替代。

##### ③ Enforce Security: Transport Security, Authentication, and Authorization（p100）

**历史上（语言库方案）的四个痛点：**

| 痛点 | 说明 |
|---|---|
| 证书管理不一致 | **在内部网络实现传输级加密是相当常见的需求，但不同语言的库处理证书管理的方式不同，这增加了部署与轮换（rotating）证书的运维负担** |
| 身份管理困难 | **管理服务（机器）身份与用户（人）身份以用于认证与授权，在不同语言之间也很困难** |
| 容易被绕过 | **而且，常常很容易因为不包含所需的库而意外（或故意）绕开任何安全实现** |
| 高度耦合 | 这些高度耦合的方案带来同样的缺点与细微差别 |

**服务网格的解法**：**由于服务网格的数据平面被包含在系统内任何流量的路径上，强制执行所需的安全轮廓就相对容易。**

- 例如：**服务网格数据平面可以管理服务身份（例如使用 **SPIFFE**）与加密证书**，从而启用 **mTLS**，以及**服务级认证与授权**。
- **这使我们能够在案例中轻松实现 mTLS，而无需修改代码。**

##### ④ Supporting Cross-Functional Communication Across Languages（p100）

- **当你创建或抽取服务、并从进程内通信转向进程外通信时，你需要考虑路由、可靠性、可观测性与安全方面的变化。**
- **处理这些所需的功能可以在应用代码内实现，例如作为一个库。**
  - **但如果你的应用或系统使用多种编程语言——而多语言（polyglot）方式在微服务系统中相当常见——这意味着你必须为每种使用的语言实现各自的库。**
- **由于服务网格通常用 sidecar 模式实现——所有服务通信都通过"服务外部的、但运行在同一个网络命名空间内"的网络代理路由——所需的功能可以在代理中实现一次，并在所有服务间复用。**
- **你可以把这理解为"基础设施依赖注入（infrastructure dependency injection）"。**
- **在本案例中，这将使我们能用另一种语言重写 Attendee 服务（也许是为了满足新的性能要求），同时仍然可以依赖"服务到服务通信的横切方面被一致地处理"。**

##### ⑤ Separating Ingress and Service-to-Service Traffic Management（p101）

- 回顾导读 pxxviii：**南北向 = 从外部位置进入（ingressing）你系统的流量；东西向 = 在系统到系统、服务到服务之间内部传输的流量。**
- **定义会变得棘手**：当你进一步审视"你的系统"的定义时——**这个定义是否延伸到仅由你的团队、你的部门、你的组织、或你的可信第三方设计与运维的系统？**
- **包括 Kong 的 Marco Palladino 在内的若干 API 领域贡献者认为：南北向/东西向的用法在很大程度上无关紧要，它更多是上一代计算机网络（那时系统之间的边界更清晰）遗留下来的执念。**
  - **第 9 章会更详细探讨这个论点**，因为它涉及 **API as a product（含 API 生命周期管理）**以及 **OSI 第 7 层与第 4 层的服务连接性**。

**表 4-3：ingress 与服务到服务属性的差异（p101，重要对比表）**

| 属性 | **Ingress（南北向）** | **Service-to-service（东西向）** |
|---|---|---|
| **Traffic source（流量来源）** | **外部（用户、第三方、互联网）** | **内部（在信任边界之内）** |
| **Traffic destination（流量目的地）** | **公开或面向业务的 API，或网站** | **服务或领域 API** |
| **Authentication（认证）** | **聚焦于 "user"（现实世界实体）** | **聚焦于 "service"（机器实体）与 "user"（现实世界实体）** |
| **Authorization（授权）** | **"user" 的角色或能力级别** | **聚焦于 "service" 身份或网络分段**，以及 **"user" 角色或能力级别** |
| **TLS** | **单向（one-way），常被强制（例如协议升级）** | **双向（mutual），可被设为强制（strict mTLS）** |
| **Primary implementations（主要实现）** | **API 网关、反向代理** | **服务网格、应用库** |
| **Primary owner（主要所有者）** | **网关/网络/运维团队** | **平台/集群/运维团队** |
| **Organizational users（组织内使用者）** | **架构师、API 管理者、开发者** | **开发者** |

> [!note] 关键结论（p102）
> **如图所示，管理两类流量的属性与相关需求往往相当不同。**
> 例如：**处理发往产品 API 的外部终端用户流量，与处理发往内部业务/领域/组件 API 的内部服务到服务流量，有着根本不同的需求。**
> **在实践中这意味着：API 网关与服务网格的控制平面必须提供不同的能力**，以支持各自数据平面的配置。
>
> **案例中的体现**：
> - **Session 服务开发团队可能想要指定"该服务只能被遗留 conference 应用与 Attendee 服务调用"**；
> - 而 **Attendee 服务团队通常不会去指定哪些外部系统可以或不可以调用公开 API——那将是相关网关或网络团队的责任。**

#### Evolution of Service Mesh（p102）

> [!abstract] 演进主线
> **尽管 "service mesh" 一词是 2016 年才被创造的，但 Twitter、Netflix、Google、Amazon 等早期"独角兽"组织从 2000 年代末与 2010 年代初就在其内部平台中创建并使用相关技术。**
> **看起来行业正在"回到原点"：服务网格能力正被推回共享库中（如 gRPC），或被加入 OS 内核（如 eBPF）。**

**关键时间线：**

| 时间 | 事件 |
|---|---|
| 2011 | **Twitter 创建其基于 Scala 的 Finagle RPC 框架并开源** |
| 2012 | **Netflix 创建并发布其 "OSS" Java 微服务共享库**，包括 **Ribbon、Eureka、Hystrix** |
| 之后 | **Netflix 团队发布了 Prana sidecar**，使**非 JVM 服务**也能利用这些库 |
| — | **Finagle 库的创建与 sidecar 的采用最终催生了 Linkerd**——**可以说是最早的基于 sidecar 的服务网格，也是 CNCF 成立时的初始项目之一** |
| — | **Google 迅速跟进，发布了 Istio 服务网格**，它**构建在 Lyft 工程团队孵化的 Envoy Proxy 项目之上** |

> [!warning] 原书脚注 4（p102）
> **你应该注意：Finagle RPC 框架与 Netflix OSS 库现在都已被弃用（deprecated），不建议在现代生产系统中使用。**
> 但**快速巡礼它们的演进是有用的，因为这也凸显了使用服务网格模式的若干挑战与限制，其中一些至今仍然存在。**

##### Early History and Motivations（p103）

> [!note] 核心考点：分布式计算的 8 个谬误（The 8 Fallacies of Distributed Computing）
> **1990 年代，Peter Deutsch 与 Sun Microsystems 的其他人编纂了这套谬误**，列出工程师在分布式系统中倾向于做出的假设。他们指出：**尽管这些假设在更原始的网络架构或理论模型中可能成立，但它们在现代网络中并不成立**：
>
> | # | 谬误 |
> |---|---|
> | 1 | **The network is reliable（网络是可靠的）** |
> | 2 | **Latency is zero（延迟为零）** |
> | 3 | **Bandwidth is infinite（带宽是无限的）** |
> | 4 | **The network is secure（网络是安全的）** |
> | 5 | **Topology doesn't change（拓扑不会变）** |
> | 6 | **There is one administrator（只有一个管理员）** |
> | 7 | **Transport cost is zero（传输成本为零）** |
> | 8 | **The network is homogeneous（网络是同构的）** |
>
> **Peter 与团队指出：这些谬误"从长远看全部被证明是错的，并且全部会引发大麻烦与痛苦的学习经历"。工程师不能忽视这些问题；他们必须显式地处理它们。**

> [!warning] 侧栏忠告（p104）：别把 8 谬误当古董
> **因为这些谬误是 1990 年代提出的，很容易把它们视为计算史遗迹——但那将是个错误！**
> **就像 70、80 年代推导出的许多其他永恒的计算定律与模式一样，即便技术在变，问题依旧。**
> **当你扮演架构师角色时，必须不断提醒你的团队：这些谬误中捕捉到的许多网络挑战在今天依然成立，你必须据此设计系统！**

**从谬误到服务网格的推导链：**

- 2010 年代分布式系统与微服务架构流行后，**James Lewis、Sam Newman、Phil Calçado** 等创新者**意识到构建"承认并抵消这些谬误"的系统的重要性**，**超出标准网络栈所提供的功能**。
- **在 Martin Fowler 最初的 "Microservice Prerequisites" 基础上，Phil 创建了 "Calçado's Microservices Prerequisites"，并把 "standardized RPC（标准化 RPC）" 作为一个关键前提纳入**——它**封装了他从分布式计算谬误中学到的许多实践教训**。
- **Phil 在 2017 年的博客中说**：*"虽然几十年前开发的 TCP/IP 栈与通用网络模型仍然是让计算机相互通信的强大工具，但更精密的[微服务]架构引入了另一层需求，而这些需求再一次必须由工作在此类架构中的工程师来满足。"*
  - 延伸阅读：**Fowler 的 "Microservice Prerequisites"、Calçado 的 "Microservices Prerequisites"、Phil 的博客 "Pattern: Service Mesh"**。

##### Implementation Patterns（p104）

> [!note] 前提
> **尽管今天最广泛部署的服务网格实现使用基于代理的 "sidecar" 部署模型，但情况并非一直如此，未来也可能不是。**

**① Libraries（p104）**

- **许多技术领导者认识到在微服务系统中需要一层新的网络功能，但也理解实现这些技术并非易事；他们同样认识到大量工作会被重复——既在组织内，也跨组织。**
- **这导致了面向微服务的网络框架与共享库的出现**——**可以一次构建、重复使用，先在组织内复用，后来开源供更广泛使用**。
- **Phil Calçado 评论说：即便是服务发现与熔断这样的核心网络功能，正确实现起来也很有挑战性。** 这催生了**像 Twitter 的 Finagle 与 Netflix OSS 栈这样庞大而复杂的库**。它们非常流行，因为**避免了在每个服务里重写同样的逻辑**，也**成为集中共享精力以确保正确性的项目**。
- **一些较小的组织自己承担了编写所需网络库与工具的重担，但成本通常很高，尤其从长期看。**
  - **有时成本是显性且清晰可见的**——例如**被指派到 dedicated 工具团队的工程师成本**；
  - **但更常见的是，真实开销难以完全量化**——它表现为**新开发者学习专有方案所需的时间、运维维护所需的资源**，或**其他从面向客户产品中抽走时间与精力的形式**。
- **Phil 还观察到：使用通过语言绑定或 SDK 暴露功能的库，会限制你可以用于微服务的工具、运行时与语言。**
  - **微服务库通常是为特定平台编写的**，无论是编程语言还是像 JVM 这样的运行时。
  - **如果你使用的平台不是该库支持的那个，你很可能就需要自己把代码移植到新平台，而你的成本会随着语言数量增加而增加。**

> [!warning] 多语言（polyglot）的代价（原书侧栏，p105）
> **许多组织采用多语言方式编写应用**，**为一个服务选择最合适的语言以达成需求**（例如**用 Java 写长驻业务服务、Go 写基础设施服务、Python 做数据科学**）。
> **如果你采用基于库的方式实现服务网格，你要注意：你将必须 lock-step（步调一致）地构建、维护与升级你所有的库**，以避免兼容性问题或为某些语言提供次优的开发者体验。
> **你还可能发现不同语言平台实现之间的细微差异，或只影响特定运行时的 bug。**

**② Sidecars（p105）**

- **2010 年代初，许多工程师在拥抱多语言编程**，**一个组织有多个用不同语言编写并部署到生产的服务并不罕见。**
- **"只写或维护一个库来处理全部所需网络抽象"的愿望，催生了作为独立进程运行在服务外部的库。微服务的 "sidecar" 就此诞生。**

| 时间 | 事件 |
|---|---|
| **2013** | **Airbnb 撰文介绍 "Synapse and Nerve"**——**其服务发现 sidecar 的开源实现** |
| **2014（一年后）** | **Netflix 引入 Prana**，**一个为非 JVM 应用暴露 HTTP 接口的 sidecar**，使其能**与 Netflix OSS 生态集成以获得服务发现、熔断等功能** |
| — | **核心概念：一个服务不直接连接其下游依赖，而是所有流量都经过 Prana sidecar，由它透明地加上所需的网络抽象与特性** |

- **随着微服务架构风格的使用增加，出现了新一代足够灵活的代理**。**这一领域第一个广为人知的系统是 Linkerd**（**由 Buoyant 创建，基于其在 Twitter 微服务平台上的工程经验**）。**不久之后，Lyft 工程团队发布了 Envoy Proxy**，**遵循类似原则，并很快被 Google 的 Istio 服务网格采用**。
- **使用 sidecar 模式时，你的每个服务都会有一个伴随的代理进程，独立运行在你的应用旁边。这个 sidecar 通常共享相同的进程、文件与网络命名空间，并提供特定的安全保证**（例如**与"本地"网络的任何通信都与外部网络隔离**）。
- **由于服务之间只通过 sidecar 代理通信，我们得到一个类似图 4-6 的部署。**

> [!info] 建议复习原书图表：第 105–106 页 - 图 4-6（Service mesh proxies forming a higher-level networking abstraction）
> 每个服务旁一个 sidecar 代理，服务间只经由 sidecar 通信。
> 核心结论（引 Phil Calçado 与 Buoyant 的 William Morgan）：**这种 sidecar 代理集成最强大的方面，是它让你从"把代理视为孤立组件"转向"承认它们所形成的网络本身就是有价值的东西"。**

**向集中式控制平面的演进（p106）**

- **2010 年代中期，组织开始把微服务部署迁移到更精密的运行时**，如 **Apache Mesos（配 Marathon）、Docker Swarm、Kubernetes**，并**开始使用这些平台提供的工具来实现服务网格**。
- **这导致从"一组独立工作、彼此隔离的代理"（如 Synapse 与 Nerve）转向"使用集中式控制平面"。**
- **如果从上往下看这个部署模式**：**服务流量仍然直接在代理之间流动，但控制平面知晓并能影响每一个代理实例**。
- **控制平面使代理能够实现那些需要跨服务协作与协调的特性**，例如**访问控制（access control）与指标收集（metrics collection）**。

> [!info] 建议复习原书图表：第 106–107 页 - 图 4-7（Controlling and coordinating a service mesh data plane）
> 控制平面在上方协调每个 sidecar 代理。
> 核心结论：**流量是 proxy→proxy 直连的，但"需要跨服务协调"的能力（访问控制、指标汇总）只能由集中控制平面提供**——这就是控制平面的不可替代性。

- **基于 sidecar 的方式是当今最常用的模式，也很可能是我们会议系统的好选择。**
- **部署基于 sidecar 的服务网格的主要成本在于：初始安装、持续的运维维护，以及运行所有 sidecar 所需的资源**——**由于我们的可扩展性需求目前不大，运行 sidecar 代理应该不需要大量计算能力。**

> [!warning] 大规模运行 sidecar 的成本（原书侧栏，p108，含具体数字）
> **当今许多流行的服务网格方案要求你为集群内运行的每个服务或应用添加并运行一个代理 sidecar 容器**，如 **Envoy、Linkerd-proxy 或 NGINX**。
> **即便在一个相对较小的环境——比如 20 个服务，每个跑 5 个 pod，分布在 3 个节点上——你也会有 100 个代理容器在运行。无论代理实现多小多高效，代理的这种纯粹重复都会影响资源。**
>
> **根据服务网格配置的不同，每个代理使用的内存可能随"它需要能与之通信的服务数量"增加而增加。**
> **Pranay Singhal 写过他把 Istio 的消耗从每个代理约 1 GB 降到更合理的 60–70 MB 的经验。**
> **然而，即便在这个"100 个代理分布在 3 个节点"的假想小环境中，这个优化后的配置仍需要每节点约 2 GB。**

**③ Proxyless gRPC libraries（p108）**

- **在一个看起来"我们可能回到了原点"的演进中，Google Cloud 在 2021 年初开始推广 "proxyless gRPC"**——**网络抽象再次被移回一个语言特定的库**（**尽管这个库由 Google 与一个大型 OSS 社区维护**）。
- **这些 gRPC 库被包含在每个服务内，并充当服务网格中的数据平面。**
- **这些库需要访问一个外部控制平面以进行协调**，例如 **Google Traffic Director 服务**。
- **Traffic Director 使用开源的 "xDS APIs" 直接在应用内配置 gRPC 库。**
- **这些 gRPC 应用充当 xDS 客户端**，**连接到 Traffic Director 的全局控制平面**，后者**为服务网格与负载均衡用例提供全局路由、负载均衡与区域故障转移**。
- **Traffic Director 甚至支持 "hybrid（混合）" 运行模式**，包括**同时包含基于 sidecar 代理的服务与 proxyless 服务的部署**。

> [!info] 建议复习原书图表：第 108–109 页 - 图 4-8（Example network diagram of services using both sidecars and proxyless communication）
> 展示同时使用 sidecar 与 proxyless 通信的服务网络图。
> 核心结论：**xDS 协议把"控制平面"与"数据平面形态"解耦——同一控制平面可同时管理 sidecar 代理与 proxyless gRPC 库**。

> [!warning] 本案例为什么不用 proxyless（原书 p109 明确）
> **由于我们的会议系统除了 gRPC API 之外还使用 REST API，这目前会排除这种服务网格实现选择。**
> **如果我们在内部对 REST API 的使用被弃用，或者 gRPC 库被增强以提供对非 gRPC 通信的支持，那么可以重新评估使用这种方式。**

**Google Cloud 团队指出的 proxyless 部署有益用例（p109）：**

| 用例 |
|---|
| **大规模服务网格中的资源效率：因无需运行额外的 sidecar 进程而节省资源** |
| **高性能 gRPC 应用：减少网络跳数与延迟** |
| **适用于无法部署 sidecar 代理的环境的服务网格**：例如**第二个进程无法被执行，或 sidecar 无法操纵所需的网络栈** |
| **从"带代理的服务网格"迁移到"无代理的网格"** |

**④ Sidecarless: Operating system kernel (eBPF) implementations（p110）**

- **另一种新兴的替代服务网格实现，是基于把所需的网络抽象推回操作系统（OS）内核本身。**
- **这之所以成为可能，得益于 eBPF 的兴起与广泛采用**——**一种允许自定义程序在内核中以沙箱方式运行的内核技术**。
- **eBPF 程序是响应 OS 级事件而运行的**，**可以挂载的事件有数千个**，包括：**进入或退出内核或用户空间中的任何函数**、**"trace points" 与 "probe points"**，以及——**对服务网格而言重要的——网络包的到达**。
- **由于每个节点只有一个内核，节点上运行的所有容器与进程共享同一个内核。如果你把一个 eBPF 程序加到内核中的某个事件上，无论哪个进程触发该事件它都会被触发**——**无论该进程运行在应用容器中还是直接运行在主机上**。
- **这应该能消除任何绕过服务网格的尝试，无论是意外的还是故意的。**
- **基于 eBPF 的 Cilium 项目提供了保护与观测容器工作负载之间网络连接的能力。Cilium 把这种 "sidecarless" 模型带入服务网格世界。**
  - **使用 Cilium 可以降低服务调用之间的延迟**，因为**某些功能可以由内核提供，而无需进行一次到 sidecar 代理的网络跳数**。
  - **除了传统的 sidecar 模型，Cilium 还支持用"每节点单个 Envoy Proxy 实例"来运行服务网格数据平面**，**减少资源使用**。
  - 延伸阅读：**"How eBPF will solve Service Mesh—Goodbye Sidecars"**。

> [!info] 建议复习原书图表：第 110–111 页 - 图 4-9（Using Cilium, eBPF, and a single Envoy Proxy per node to implement service mesh functionality）
> 展示两个服务如何借助 Cilium 与每节点一个 Envoy Proxy 通信。
> 核心结论：**eBPF 把数据平面下沉到内核 + 每节点单代理，兼顾"不可绕过"与"低延迟/低资源"**——这是 sidecarless 路线的核心价值主张。

##### Service Mesh Taxonomy（表 4-4，p111）

> [!info] 建议复习原书图表：第 111 页 - 表 4-4（Comparison of library-, proxy-, and OS/kernel-based service meshes）
> 按 5 个维度对比三种服务网格实现风格。
> 核心结论：**三者的分野是"功能跑在哪里"——应用内（库）、应用旁（sidecar）、内核里（eBPF）；这直接决定了语言支持、升级方式、可观测深度与安全威胁模型。**

| 维度 | **Library-based（及 "proxyless"）** | **Sidecars, Proxy-based** | **OS/kernel-based** |
|---|---|---|---|
| **Language/platform support** | **单语言库，平台无关** | **语言无关，广泛的平台支持** | **语言无关，OS 级支持** |
| **Runtime mechanism** | **打包并在应用内运行** | **作为独立进程与应用一起运行** | **作为 OS 内核的一部分运行，可完全访问用户空间与内核空间** |
| **Upgrading service mesh components** | **需要重建并重新部署整个应用** | **需要重新部署 sidecar 组件（常常可以零停机）** | **需要内核程序更新/打补丁** |
| **Observability** | **对应用与流量有完整洞察，且易于传播上下文** | **仅洞察流量；传播上下文需要语言支持或 shim** | **仅洞察流量；传播上下文需要语言支持或 shim** |
| **Security threat model** | **库代码作为应用的一部分运行** | **Sidecar 通常与应用共享进程与网络命名空间** | **应用通过 syscall 直接与 OS 交互** |

#### Case Study: Using a Service Mesh for Routing, Observability, and Security（p111）

> [!note] 原书说明
> 本节用 Kubernetes 演示（**因为这是服务网格最常见的部署平台**），但**演示的概念适用于每个服务网格所支持的所有平台与基础设施**。
> **尽管我们建议在你的应用技术栈中只选择并采用一种服务网格实现，但出于教学目的，我们将用三种不同的服务网格演示会议系统的配置。**

##### Routing with Istio（p112）

**安装与注入：**

```bash
# Istio 可以用 istioctl 工具安装到你的 Kubernetes 集群
# 使用 Istio 的主要前提是：为集群内运行的所有服务启用代理 sidecar 的自动注入
$ kubectl label namespace default istio-injection=enabled
```

**两个主要 Custom Resource：**

| CR | 定义 |
|---|---|
| **VirtualService** | **定义当某个 host 被寻址时要应用的一组流量路由规则**——例如 `http://sessions` |
| **DestinationRule** | **定义在路由发生之后，应用于"发往某服务的流量"的策略**。这些规则指定**负载均衡配置、来自 sidecar 的连接池大小、以及 outlier detection（离群检测）设置，用于从负载均衡池中检测并驱逐不健康的主机** |

**为 Session 与 Attendee 服务创建 VirtualServices：**

```yaml
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: sessions
spec:
  hosts:
  - sessions
  http:
  - route:
    - destination:
        host: sessions
        subset: v1
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: attendees
spec:
  hosts:
  - attendees
  http:
  - route:
    - destination:
        host: attendees
        subset: v1
```

**创建 DestinationRules（注意 attendees 有两个版本，这是为 v2 启用金丝雀路由的基础）：**

```yaml
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: sessions
spec:
  host: sessions
  subsets:
  - name: v1
    labels:
      version: v1
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: attendees
spec:
  host: attendees
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

> [!note] 原书点评
> **安装好 Istio 并配置好上述 VirtualServices 与 DestinationRules 之后，你就可以开始在 Attendee 与 Session 服务之间路由流量与 API 调用了。起步真的就这么容易——尽管在生产环境中配置与维护 Istio 可能更复杂。**
> **Istio 会处理路由，也会为每个连接生成遥测数据。**

##### Observing Traffic with Linkerd（p113）

- **Linkerd 可以按 "Getting Started" 说明安装到 Kubernetes 集群。**
- **Linkerd 的遥测与监控特性是自动启用的，无需你对默认安装做任何配置变更。**

**可观测特性（原书列举）：**

| 特性 |
|---|
| **记录顶层（"golden"）指标**（**请求量、成功率、延迟分布**），适用于 **HTTP、HTTP/2 与 gRPC 流量** |
| **记录 TCP 级指标**（**bytes in/out 等**），适用于其他 TCP 流量 |
| **按服务、按 caller/callee 对、或按 route/path（配合 Service Profiles）报告指标** |
| **生成拓扑图（topology graphs），展示服务之间的运行时关系** |
| **实时的、按需的请求采样（Live, on-demand request sampling）** |

**消费这些数据的方式：**

| 方式 |
|---|
| **通过 Linkerd CLI**，例如 **`linkerd viz stat`** 与 **`linkerd viz routes`** |
| **通过 Linkerd dashboard 与预置的 Grafana dashboards** |
| **直接从 Linkerd 内置的 Prometheus 实例** |

```bash
# 只需安装 viz 扩展并用本地浏览器打开 dashboard，即可访问 Linkerd 的可观测特性
linkerd viz install | kubectl apply -f -
linkerd viz dashboard
```

> [!info] 建议复习原书图表：第 114 页 - 图 4-10（Using Linkerd viz to observe traffic flow between services）
> 展示服务图中流量从 webapp 流向 book 与 authors 服务。
> 核心结论：**服务网格能在不改变应用代码的前提下给出"运行时真实的调用拓扑与流量分布"**——这是文档与静态架构图无法提供的。

> [!info] 建议复习原书图表：第 114–115 页 - 图 4-11（Viewing the Linkerd viz Grafana dashboards）
> 用预置 Grafana 面板查看顶层流量指标。
> 核心结论：**golden metrics（量、成功率、延迟）是判断服务间健康度的第一道指标**，配合 per route/path 维度可定位到具体端点。

> [!tip] 一个实用用法（原书 p115）
> **使用服务网格为你的应用提供可观测性，在开发与生产两个阶段都有用。**
> **尽管你应当始终在生产环境中自动检测非法的服务到服务流量，但你也可以使用这套服务网格可观测工具来识别内部 API 或服务正在被错误地调用的情况。**

##### Network Segmentation with Consul（p115）

- **可以按 "Getting Started with Consul Service Mesh for Kubernetes" 指南安装与配置 Consul 作为服务网格。**
- **在微服务之前，服务间通信的授权主要通过防火墙规则与路由表来强制实施。**
- **Consul 通过 intentions（意图）简化了服务间授权的管理**——**允许你按服务名定义服务到服务的通信权限**。

**Intentions 的工作机制：**

1. **Intentions 控制哪些服务可以彼此通信，并由 sidecar 代理在入站连接上强制执行**；
2. **入站服务的身份由其 TLS 客户端证书验证**，而 **Consul 为每个服务提供一个被编码为 TLS 证书的身份**；该证书**用于建立与接受与其他服务的连接**；
3. **sidecar 代理随后检查是否存在一个 intention 授权该入站服务与目标服务通信**；
4. **如果入站服务未被授权，连接将被终止。**

> [!note] 原书脚注 9（p116）
> **该身份按 SPIFFE X.509 Identity Document 编码在 TLS 证书中**，这**使 Connect 服务能够与其他兼容 SPIFFE 的系统建立与接受连接**。

**一个 intention 有四个部分：**

| 部分 | 内容 |
|---|---|
| **Source service** | **指定发起通信的服务**。可以是**服务全名**，或 **`*`（指代所有服务）** |
| **Destination service** | **指定接收通信的服务**。这将是**你在服务定义中配置的 "upstream"（上游服务）**。可以是**服务全名**，或 **`*`** |
| **Permission** | **定义源与目的地之间的通信是否被允许**。可设为 **allow** 或 **deny** |
| **Description** | **可选的元数据字段，用于把一个描述关联到该 intention** |

**第一步：把默认的 "allow all" 改成 "deny all"**

```yaml
apiVersion: consul.hashicorp.com/v1alpha1
kind: ServiceIntentions
metadata:
  name: deny-all
spec:
  destination:
    name: '*'          # 通配符：作用于所有目的地服务
  sources:
    - name: '*'        # 通配符：作用于所有来源服务
      action: deny
```

> [!note] 核心考点：默认策略语义
> - **"allow all" 策略**：**所有流量都被允许，除非在特定规则中被拒绝**；
> - **"deny all" 策略**：**所有流量都被拒绝，只有特定连接被启用**。
> ⇒ **先 deny-all，再逐条 allow，是零信任式的最小权限落地顺序**（第 9 章会展开）。

**第二步：为每一条必需的服务交互定义 ServiceIntentions CRD**

```yaml
---
apiVersion: consul.hashicorp.com/v1alpha1
kind: ServiceIntentions
metadata:
  name: legacy-app-to-attendee
spec:
  destination:
    name: attendee
  sources:
    - name: legacy-conf-app
      action: allow
---
apiVersion: consul.hashicorp.com/v1alpha1
kind: ServiceIntentions
metadata:
  name: legacy-app-to-sessions
spec:
  destination:
    name: sessions
  sources:
    - name: legacy-conf-app
      action: allow
---
apiVersion: consul.hashicorp.com/v1alpha1
kind: ServiceIntentions
metadata:
  name: attendee-to-sessions
spec:
  destination:
    name: sessions
  sources:
    - name: attendee
      action: allow
---
apiVersion: consul.hashicorp.com/v1alpha1
kind: ServiceIntentions
metadata:
  name: sessions-to-attendee
spec:
  destination:
    name: attendee
  sources:
    - name: sessions
      action: allow
```

> [!note] 效果（原书 p117）
> **把这个配置应用到 Kubernetes 集群，将启用这些交互——且仅启用这些服务到服务交互。任何其他交互都将被阻止，该 API 调用或请求会被丢弃。**

> [!tip] 另一个选项
> **除了 Consul 的 intentions，Open Policy Agent（OPA）项目也是在服务网格内实现类似功能的热门选择。** 可在 **"OPA Tutorial documentation"** 中找到在 Istio 内用 OPA 配置服务到服务策略的示例。

#### Deploying a Service Mesh: Understanding and Managing Failure（p118）

> [!warning] 为什么同样关键
> **无论部署模式与运行实例数量如何，服务网格通常处在流经你系统的多数（如果不是全部）用户请求的关键路径上。**
> **一个集群或网络内某个服务网格实例的中断，通常会导致该网络爆炸半径内的整个系统不可用。**

##### Service Mesh as a Single Point of Failure（p118）

- **服务网格常常处在所有流量的热路径（hot path）上**，这在**可靠性与故障转移**方面可能是一个挑战。
- **显然，你依赖服务网格内的功能越多，风险越大、中断影响越大。**
- **由于服务网格常被用于编排应用服务的发布，其配置也在持续被更新。**
- **能够快速检测并解决问题、并缓解任何风险至关重要。**
- **第 3 章 p79 "API Gateway as a Single Point of Failure" 中讨论的许多要点，都可以应用于理解与管理服务网格的故障。**

##### Common Service Mesh Implementation Challenges（p118）

> [!note] 原书态度
> **由于服务网格技术相比 API 网关技术更新，一些常见的实现挑战尚未被发现并广泛分享。不过，有一组核心的反模式需要避免。**

**① Service Mesh as ESB（p118）**

- **随着服务网格插件或流量过滤器、以及 Web Assembly（Wasm）等支撑技术的出现，越来越容易把服务网格想象成提供 ESB 式的功能**，例如 **payload 转换与翻译（payload transformation and translation）**。
- **基于本书已讨论的全部理由，我们强烈不鼓励把业务功能或过多"智能"与平台或基础设施耦合。**

**② Service Mesh as Gateway（p119）**

- **由于许多服务网格实现提供某种形式的 ingress 网关，我们见过一些组织本想采用 API 网关，却选择部署一个服务网格并只使用其网关功能。**
- **这个动机可以理解**：**组织里的工程师意识到他们很快就会想采用类服务网格的功能，但他们最大的痛点是管理 ingress 流量。**
- **然而，大多数服务网格网关所提供的功能，相比一个成熟的 API 网关并不那么丰富。**
- **你还很可能遭遇"运行一个服务网格的安装与运维成本，却没有得到任何收益"的情况。**

**③ Too Many Networking Layers（p119）**

- **我们见过一些组织提供了一套丰富的网络抽象与特性，足以满足当前的服务到服务通信需求，但开发团队要么不知道这一点，要么出于某种原因拒绝采用。**
- **当开发团队试图在既有网络技术之上再实现一个服务网格时，额外的问题就出现了：**
  - **不兼容性**（例如**既有的网络技术会剥离 header**）；
  - **延迟增加**（**由于多次代理跳数**）；
  - **或功能在网络栈中被重复实现**（例如**熔断在服务网格与更低层网络栈中同时发生**）。
- **为此，我们始终建议所有相关团队就服务网格方案进行协调与协作。**

#### Selecting a Service Mesh（p119）

##### Identifying Requirements（p119）

- 与选择 API 网关一样，**任何新基础设施项目最重要的步骤之一就是识别相关需求**。
- 可回到本章 **"Why Use a Service Mesh?"（p96）** 一节详细探讨选型时应考虑的高层需求。
- **重要的是提出既聚焦当前痛点、也聚焦未来路线图的问题。**

##### Build Versus Buy（p120）

- **与 API 网关的"造 vs 买"决策相比，服务网格的相关讨论不太可能在一开始就被摆上桌面，尤其是那些有 heritage 或遗留系统的组织。**
- **这部分可归因于服务网格是一个相对较新的技术品类。**
- **在我们的经验中，在大多数稍微分布式的 vintage 系统（例如不只是 LAMP 栈）里，服务网格的部分实现会散落在组织各处**——例如**有些部门用语言特定的库、有些用 ESB、有些用简单的 API 网关或简单代理来管理内部流量**。
- **总体而言：如果你已决定采用服务网格模式，我们认为通常最好是采用并标准化到一个开源实现或商业方案，而不是自己造。**

**四个常见挑战：**

| 挑战 | 说明 |
|---|---|
| **低估 TCO** | 许多工程师会低估工程化成本、持续维护成本与持续运维成本 |
| **未考虑机会成本** | **除非你是云或平台厂商，否则一个定制服务网格极不可能给你带来竞争优势。你不如把功能建在与你核心价值主张对齐的地方，为客户交付更多价值。** |
| **运维成本** | **不理解维护多个"解决同样问题"的不同实现所带来的入职与运维成本** |
| **技术方案意识** | **开源与商业平台组件领域变化都很快，保持最新有挑战；但保持觉察与知情是技术领导者角色的核心部分。** |

##### Checklist: Selecting a Service Mesh（表 4-5，p120）

| 组成 | 内容 |
|---|---|
| **Decision** | 我们应该如何为组织选择服务网格？ |
| **Discussion Points** | • 是否**识别并排定了**与服务网格选择相关的**全部需求的优先级**？<br>• 是否**识别了组织内已在这一领域部署的当前技术解决方案**？<br>• 是否**知道全部团队与组织约束**？<br>• 是否**探索了与该决策相关的未来路线图**？<br>• 是否**诚实地计算了"造 vs 买"的成本**？<br>• 是否**探索了当前技术版图、并了解全部可用方案**？<br>• 是否在分析与决策中**咨询并告知了所有相关干系人**？ |
| **Recommendations** | • **特别关注你在以下方面的需求**：降低内部 API/系统耦合、简化消费、保护 API 免于过度使用与滥用、理解 API 如何被消费、把 API 当产品管理。<br>• **要问的关键问题包括**：**是否已有服务网格在用？是否已拼装了一组技术来提供类似功能**——例如**开发者是否创建了服务到服务通信库，或平台/SRE 团队是否已部署 sidecar 代理**？<br>• **关注团队内的技术技能水平、可投入服务网格项目的人力、可用资源与预算等。**<br>• **重要的是识别所有可能影响内部流量管理与服务网格其他功能的规划变更、新特性与当前目标。**<br>• **计算所有当前"类服务网格"实现与潜在未来方案的 TCO。**<br>• **咨询知名分析机构、趋势报告与产品评测**，了解全部当前可用方案。<br>• **选择与部署服务网格会影响许多团队与个人**，务必咨询**开发团队、QA、架构评审委员会、平台团队、InfoSec** 等。 |

#### 第 4 章 Summary（p121–122）

> [!note] 核心考点：第 4 章 9 条 takeaways
> 1. **从根本上说，"服务网格"是一种管理分布式软件系统内所有服务到服务通信的模式。**
> 2. **在网络层面，服务网格代理充当全代理（full proxy），接受来自其他服务的所有入站流量，也发起对其他服务的所有出站请求。**
> 3. **服务网格部署在内部网络或集群之内。大型系统或网络通常通过部署多个服务网格实例来管理，通常每个网格跨越一个网络分段或业务域。**
> 4. **服务网格可能向网络 DMZ 内、向外部系统、或向额外网络或集群暴露端点，但这通常通过一个 "ingress"、"terminating" 或 "transit" 网关来实现。**
> 5. **你可能对每个或所有内部服务都有许多 API 相关的横切关注点**，包括：**产品生命周期管理（增量发布服务新版本）、可靠性、多语言通信支持、可观测性、安全性、可维护性、可扩展性。服务网格能帮助解决全部这些。**
> 6. **服务网格可以用以下方式实现**：**语言特定的库、sidecar 代理、proxyless 通信框架（gRPC）、或像 eBPF 这样的内核技术。**
> 7. **服务网格最脆弱的组件通常是控制平面。它必须被保护、被监控，并作为高可用服务来运行。**（⚠️ 此条出现在 Summary 中，但正文未单列小节展开——复习时注意这是原书在 Summary 里补充的关键点。）
> 8. **服务网格使用上的反模式包括：service mesh as ESB、service mesh as gateway、以及使用过多网络层。**
> 9. **选择是否实现服务网格、以及选择用什么技术来做，都是 Type 1 决策。必须进行研究、需求分析与适当的设计。**（**"Type 1 决策"详见第 10 章 p233**。）
> 10. **如果你已决定采用服务网格模式，我们认为通常最好是采用并标准化到一个开源实现或商业方案，而不是自己造。**

> [!question] 第 4 章自测（4 题）
> 1. 服务网格与 API 网关在"数据平面到服务的映射"上有什么根本差异（一对一 vs 聚合）？
> 2. 全代理（full proxy）与半代理的根本区别是什么？代价是什么？
> 3. 三种服务网格实现（库 / sidecar / eBPF）在"升级方式"和"可观测深度"上有何差异？
> 4. 为什么"用服务网格只当网关用"是反模式？

---

## Part III API 运维与安全

> [!abstract] Part III 主线
> **第 5 章**：用 **API 生命周期**部署与发布 API，并覆盖可观测性与"有主张的平台（opinionated platform）"。
> **第 6 章**：**威胁建模**——学会像攻击者一样思考。
> **第 7 章**：**认证与授权**。
> 一句话：**把"变更"变成可控制、可观测、可回滚的动作，并把安全前置（shift left）。**

### 第 5 章 Deploying and Releasing APIs（p125）

> [!abstract] 第 5 章主线
> 从"设计、构建、测试"走向"在目标环境中运行"。
> 起点问题（原书 p125）：**遗留会议系统只有一个 UI 与一个服务端应用——升级服务端或 UI 很可能意味着某种停机。部署动作与发布动作很可能是紧耦合甚至不可分割的；如果部署出问题，回滚也可能耗时。**
> 本章四步：**① 分离部署与发布（特性开关）→ ② 用流量管理建模发布（API 生命周期 + semver）→ ③ 发布策略（金丝雀/流量镜像/蓝绿 + Argo Rollouts）→ ④ 监控与可观测性 + 应用级决策（缓存/头传播/日志）+ 有主张的平台**。

#### Separating Deployment and Release（p126）

> [!note] 核心考点：Deployment vs Release 的定义（必须分清）
> | 概念 | 定义 |
> |---|---|
> | **Deployment（部署）** | **把一个特性一路带到生产环境**，因为**此时你的系统中已有一个正在运行的进程**。**虽然已部署，但新特性并未被激活，也不会因与生产系统的交互而被执行。** |
> | **Release（发布）** | **以受控的方式激活新特性**，允许你**控制引入新特性的风险**。 |

**Thoughtworks Technology Radar（2016）的经典表述（原书引用）：**

> 实施持续交付对许多组织而言仍是挑战，因此仍然值得强调一些有用的技术，例如**把部署与发布解耦**。
> **我们建议严格使用术语 Deployment 来指代"把一次变更部署到应用组件或基础设施"这一动作。**
> **术语 Release 应当用于"一个特性变更被发布给终端用户、并带有业务影响"之时。**
> **借助特性开关（feature toggles）与暗发布（dark launches）等技术，我们可以在不发布特性的情况下更频繁地向生产系统部署变更。**
> **更频繁的部署降低了与变更相关的风险，同时业务干系人保留了对"何时把特性发布给终端用户"的控制权。**

- **向 API 架构迁移的一个优势**：**解耦的本质使团队能够快速发布变更。**
- **但要实现这个收益，必须考虑**：**确保系统之间耦合保持低位的机制**，以及**把发布导致失败的风险降到最低**。

> [!warning] 原书侧栏（p126）
> **我们见过一些团队迁移到 API 架构却没有分离部署与发布。这对高度耦合的服务可以奏效，但如果发布必须跨多个团队编排，就会迅速给多个服务带来压力与停机。**
> 本章后续会用 **API 版本化与生命周期**来帮助避免这一点。

##### Case Study: Feature Flagging（p126）

> [!info] 建议复习原书图表：第 126–127 页 - 图 5-1（Conference application container diagram for attendees and feature flags）
> 遗留的 attendees 系统与数据库 **与新式的基于 API 的服务并存**；**通过特性开关，controller 现在可以在代码级决定：这次查询是对内部（遗留）还是对外部 API 服务执行**。
> 核心结论：**特性开关让"新旧两套实现并存"成为可能，从而把"切换"变成一个可在运行时做出的、可回滚的决策**，而不是一次部署。

**特性开关的机制：**

- **特性开关通常托管在运行应用之外的一个配置存储（configuration store）中**，并**允许代码在"特性关闭"的状态下被部署**。
- **一旦团队（或产品负责人）准备好启用该特性，他们就可以把开关打开（toggle on），这会导致应用执行另一条代码分支。**
- **粒度可以是按用户级别（per-user），也可以更粗，比如只是全局启用某个选项。**

**示例伪代码（使用流行的 Java 特性开关工具 LaunchDarkly）：**

```java
LDUser user = new LDUser("jim@masteringapi.com");
boolean newAttendeesService =
    launchDarklyClient.boolVariation("user.enabled.modern", user, false);
if (newAttendeesService) {
  // 从 modern store 检索 attendee
}
else {
  // 从 legacy store 检索 attendee
}
```

- **收益**：**这种方法允许你把一小批用户迁移到新系统，并测试该功能对这批用户是否继续正常工作。如果迁移过程中出了任何问题，开关可以简单地被切回；否则就继续推进，直到达到 100% 迁移。**

> [!warning] 易错点 1：特性开关服务本身可能是单点故障
> **像其他横切应用的服务一样，如果管理不当，特性开关服务中的一次故障会是灾难性的，并且是一个潜在的单点故障。**
> **缓解手段：使用缓存中的最后已知值优雅降级（degrading gracefully using the last known value in a cache），或提供默认值（providing default values）。**

> [!warning] 易错点 2：特性开关必须清理（原书侧栏，p127，含真实事故）
> **特性开关有助于促进代码部署与发布之间的分离。你必须清理特性开关，并且始终用唯一的名字创建特性开关。迁移完成之后，特性开关代码应当被完全移除。**
> **关于特性开关因此出问题的例子，只需看看 Knight Capital（骑士资本）——复用一个特性开关，加上一次失败的部署，最终导致每秒损失数千美元，最终总损失达 4.6 亿美元（$460 million）。**

#### Traffic Management（p128）

- **转向 API 架构的一个好处**：我们可以**快速迭代并向 Attendee 服务部署新变更**；同时**架构中已现代化的部分已经建立了流量与路由的概念**。
- **这使得我们可以在两个地方操纵流量**：**① API 网关的 ingress；② 服务网格中定义的用于整形流量的构造（constructs）**。

**Kubernetes / 服务网格系统的部署流程（原书 4 步）：**

1. **为应用所需的变更创建一个 pull request；一旦 PR 被批准并合并，自动触发部署构建**；
2. **构建流水线用 Docker 或 Open Container Initiative 创建一个新镜像**；
3. **把新镜像推送到容器注册表（container registry）**；
4. **触发把该镜像新部署到目标环境**。

- **默认情况下，Kubernetes 会用一个新的 deployment 替换正在运行的 deployment。**
- **本章后面会看一些技术，用来分阶段引入一个新 pod 的发布，以主动分离部署与发布。**
- **一旦部署就位，"部署代码"的工作就完成了；随后针对运行系统的发布配置，会有一组不同的指令。**
- **该配置也可能有多个阶段（multiple stages），而这是一种我们可以用来设置不同发布策略的机制。**

#### Case Study: Modeling Releases in the Conference System（p129）

- 呼应第 1 章 p16 的**语义化版本（semver）**：**在考虑发布时，把 semver 的思想与 API Lifecycle 结合起来会很有帮助。**

##### API Lifecycle（表 5-1，p129）

> [!note] 来源与定位
> **API 领域变化很快，但关于版本生命周期最清晰的表示之一来自现已归档的 PayPal API standards。**
> 原书据此改编出表 5-1 的生命周期模型。

| 阶段 | 内容（原表要点） |
|---|---|
| **Planned（计划中）** | **从技术角度暴露一个 API 相当直接，但一旦它被暴露并在生产环境中上线，你就有多个需要被管理的 API 消费者。规划阶段要做的就是宣告你正在构建一个 API，并从消费者那里收集关于该 API 设计与形状的初始反馈。这允许就该 API 及其范围展开讨论，使任何早期设计决策都能被纳入。** |
| **Beta** | **发布一个版本的 API 让用户开始集成；但这通常是为了获取反馈与改进 API。在此阶段，生产者保留破坏兼容性的权利，因为它还不是一个带版本的 API。这有助于在定下结构之前从消费者那里快速获得关于 API 设计的反馈。一轮反馈与变更使生产者能够避免在该 API 生命周期之初就产生许多 major 版本。** |
| **Live（已上线）** | **该 API 现在已带版本并在生产环境中上线。从这一刻起的任何变更都将是带版本的变更。应当永远只有一个 live API，它标记着最新的 major/minor 版本组合。每当一个新版本发布时，当前的 live API 就转为 deprecated。** |
| **Deprecated（已弃用）** | **当一个 API 被弃用时，它仍可使用，但不应基于它进行重要的新开发。**<br>• **当新 API 的一个 minor 版本发布时，一个 API 只会被弃用很短一段时间，直到新 API 在生产中被验证完成。新版本成功验证后，旧 minor 版本转为 retired，因为新版本是向后兼容的，并且能处理与前一个 API 相同的功能。**<br>• **当 API 的一个 major 版本发布时，旧版本变为 deprecated。这很可能会持续数周或数月，因为必须给消费者迁移到新版本的机会。很可能会有与消费者的沟通、一份迁移指南，以及对已弃用 API 的指标与使用情况的跟踪。** |
| **Retired（已退役）** | **该 API 从生产环境中退役，不再可访问。** |

> [!note] 核心考点：semver + 生命周期 ⇒ 消费者只需关心 major 版本
> **生命周期帮助消费者充分理解一次 API 变更会带来什么。**
> **把语义化版本与 API 生命周期结合起来，消费者只需要知道 API 的 major 版本。minor 与 patch 版本会被接收而无需消费者侧更新，并且不会破坏兼容性。**

> [!info] 一张"改版本 → 生命周期迁移"的速查表
> | 发布类型 | 旧版本进入 | 停留时长 | 之后 |
> |---|---|---|---|
> | **新 minor** | deprecated | **很短**（直到新版本在生产中被验证完成） | → **retired**（因为向后兼容，新版本能处理相同功能） |
> | **新 major** | deprecated | **数周或数月**（给消费者迁移机会） | 需要沟通 + 迁移指南 + 跟踪指标与使用情况 |
> | **patch** | — | — | 不改变也不引入新功能，仅 bug fix |

##### Mapping Release Strategies to Lifecycle（p130）

> [!note] 三类变更 → 三种发布方式（核心考点）
> **Major 变更对 API 消费者影响最大。为了使用新版本软件，消费者必须主动升级他们与该 API 交互的软件。**
> **正如生命周期所定义的，这意味着我们需要同时运行一个 live 与一个 deprecated 版本的 API，持续相当长的时间，以允许消费者升级与迁移。这让消费者可以就"何时升级"做出显式选择。**

| 变更类型 | 承载方式 | 原书给出的两种做法 | 评价 |
|---|---|---|---|
| **Major** | 需要**同时运行 live 与 deprecated** | **① 在 URL 中加入版本：`GET /v1/attendees`** | **实用且对消费者清晰可见。但它不是资源的一部分，在一些群体中被认为不符合 RESTful。** |
| | | **② 用一个描述 major 版本的 header，它会影响集群入口处的路由：`GET /attendees` + `Version: v1`** | 替代方案 |
| **Minor** | **不受 major 变更所受的约束** | **可以先部署一个新的 minor 版本而不接受生产流量，然后用一种发布策略来引入新版本。这类变更不需要消费者做任何代码改动。** | — |
| **Patch** | **遵循与 minor 类似的模式**，因为**它们根本不改变 API 规范的形状** | 同上 | — |

> [!warning] 关键前提：必须防止"意外的破坏性变更"混进 minor/patch
> **为了让这类"透明发布"成为可能，值得考虑在构建过程中加入额外的控制，以确保破坏性变更不会被意外引入。**
> 呼应第 1 章 p16 的 **`openapi-diff`**：**如果规范不是向后兼容的，构建应当失败并阻止破坏性变更进入架构——除非有一处有意识的 override。**
> **对 API 的大多数发布将是 minor 变更或 patch 变更，此时松耦合是生产者与消费者的首要关注点。**

> [!tip] 什么时候可以不管版本化
> **如果消费者与生产者紧耦合、由同一团队拥有、并且总是一起变更，那么 API 版本化与生命周期就不那么关键。**
> **在这种情况下，重要的是考虑一种"允许同时发布两个组件、且流量在入口被控制"的发布策略。通常 blue-green 模型很适合这种场景。**

##### ADR Guideline: Separating Release from Deployment（表 5-2，p131）

| 组成 | 内容 |
|---|---|
| **Decision** | 你如何着手**把发布与部署分离**？ |
| **Discussion Points** | • **在今天正在运行的既有系统中，是否有可能分离部署与发布？**<br>• **系统中消费者与生产者之间的耦合程度如何？**<br>• **你是否有一个构建流水线，可以在其中强制"流量托管型 API"的松耦合要求，确保兼容性被测试？** |
| **Recommendations** | • **从"分离既有软件的部署与发布"开始。这将有助于实现演化式架构，并简化既有系统。**<br>• **特性开关是创建这种分离的好方法。如果公司以前没用过特性开关，务必review 推荐实践并避开与开关相关的陷阱。**<br>• **如果不小心，特性开关有可能成为一个单点故障。**<br>• **审视架构中 API 之间的耦合类型，并为该情境决定正确的发布策略。** |

#### Release Strategies（p131）

> [!abstract] 发布策略的共同原理
> **一旦你充分分离了部署与发布，你就可以考虑控制"特性渐进式发布"的机制。**
> **重要的是选择一种能让你降低生产环境风险的发布策略。**
> **降低风险是通过"用一小部分流量执行测试或实验，并验证结果"来实现的。当结果成功时，触发向全部流量的发布。**
> **某些策略比其他策略更适合特定场景，并且需要不同程度（varying degrees）的额外服务与基础设施。**

##### Canary Releases（金丝雀发布，p131）

- 原书脚注 1：**命名源自"先被送进煤矿以（致命地）识别危险气体是否存在的金丝雀"。**
- **定义：金丝雀发布引入一个新版本软件，并把一小部分流量（a small percentage of the traffic）流向该金丝雀。**

> [!info] 建议复习原书图表：第 131–132 页 - 图 5-2（Deploying the Attendee service using a canary approach）
> **before 阶段**：网关 + 遗留 conference（v1.0）+ Attendee 服务（v1.0），且已存在"遗留 conference 服务与 Attendee 服务之间的流量切分"概念（具体形式取决于目标平台）。
> **deployment 阶段**：**新的 Attendee v1.1 被部署**；**release 阶段**：开始把一部分流量导向 v1.1 服务。
> 核心结论：**金丝雀 = 部署时不动流量，发布时才动流量**——这正是"部署与发布分离"的可视化。

**为什么纯 Kubernetes 很难做小比例金丝雀（原书明确指出）：**

> [!note] 核心考点
> **在 Kubernetes 中，流量切分可以通过"针对一个 service 引入一个新 pod"来实现。**
> **但要控制一个很小的百分比相当困难——也就是说，如果你想要 1%，你就需要运行 99 个 v1 pod 和 1 个 v2 pod。对大多数情况来说这是不切实际的。**
>
> **在服务网格与 API 网关中，流量转移（traffic shifting）使"逐步把流量从一个版本迁移到另一个版本"成为可能。**
> 例如：**新版本 v1.1 可以与原始 v1.0 一起部署。流量转移使你能够金丝雀测试或金丝雀发布你的新服务——起初只把一小部分用户流量（比如 1%）路由到 v1.1，然后随时间把全部流量转移到新服务。**

**金丝雀能观察两类信号：**

| 类型 | 例子 |
|---|---|
| **技术问题** | **延迟上升或错误率上升** |
| **期望的业务影响** | **KPI 上升**，例如**客户转化率（customer conversion ratio）**或**平均购物结账金额（average shopping checkout value）** |

- **流量拆分还能让你运行 A/B 测试或多变量测试**：**把发往目标服务的流量在多个版本之间划分**。例如 **50/50 拆分 v1.0 与 v1.1，看一段时间内哪个表现更好**。
- **由于服务网格参与所有服务到服务通信，你可以在应用内的任何服务上实施这些发布与实验技术。**
  - 例子：**金丝雀发布一个新版本的 Session 服务，该版本实现了对"参会者会议场次日程"的内部缓存。你会同时监控业务 KPI（例如用户查看与交互其场次日程的频率）与运维 SLI（例如服务内 CPU 使用率的下降）。**

> [!tip] 侧栏：Canary All-the-Things（p132）
> **随着渐进式交付（Progressive Delivery）的兴起（以及在此之前持续交付中的高级需求），能够分离一个服务（及对应 API）的部署与发布，是一种强大的技术。**
> **能够金丝雀发布服务或运行 A/B 测试，可以在两方面为你的业务提供竞争优势：① 降低一次糟糕发布的风险；② 更有效地理解客户需求。**
> （第 9 章会进一步展开。）

**金丝雀的权衡（原书 p133 明确概括）：**

| 优点 | 缺点 / 前提 |
|---|---|
| **暴露给金丝雀的流量百分比被高度控制** | **系统必须有良好的监控，以便能快速识别问题并在必要时回滚（这可以被自动化）** |
| **金丝雀还有一个额外的优势：只需要启动一个新实例**；而在蓝绿这类策略中，**需要一整套完整的服务副本** | ⇒ **这可以节省成本，以及并行运行两个环境的运维复杂度** |

##### Traffic Mirroring（流量镜像，p133）

- **除了用流量拆分来跑实验，你也可以使用流量镜像来复制（copy or duplicate）流量，并把它发送到一个额外的位置或一系列位置。**
- **流量镜像中，被复制请求的结果通常不会返回给调用方服务或终端用户。**
- **相反，响应会被带外（out-of-band）评估其正确性**，例如**比较一个重构后服务与既有服务产生的结果**；或者**观察一组运维属性，如一个新服务版本处理该请求时的响应延迟或所需 CPU。**

> [!note] 核心考点：dark launch / dark release
> **使用流量镜像使你能够"暗发布（dark launch）"或"暗发布服务（dark release）"——用户对这次新发布被蒙在鼓里（kept in the dark），但你可以在内部观察所需的效果。**
> **主要区别在于镜像流量的能力**——**在实验/发布阶段把请求复制到 attendees v1.1 服务。**
> **在图 5-3 中，before 与 deployment 阶段与金丝雀发布完全相同；因此暗部署常被称为一种专门的金丝雀（a specialized canary）。**

> [!info] 建议复习原书图表：第 133–134 页 - 图 5-3（Deploying the Attendee service using a traffic mirroring approach）
> 与金丝雀相同的部署，但请求被复制一份发往 v1.1，其响应不返回给用户。
> 核心结论：**镜像让你评估"运维性能"但不能评估"业务影响"**——因为用户从未真正接触新版本。

- **在系统边缘实现流量镜像多年来日益流行，而如今服务网格使其能够在内部服务之间有效且一致地实现。**
- **继续前面"发布一个实现了内部缓存的 Attendee 新版本"的例子：暗发布这个服务可以让你评估该发布的运维性能，但不能评估业务影响。**

##### Blue-Green（蓝绿，p134）

- **蓝绿通常在架构中使用路由器、网关或负载均衡器的那个点上实现，其后是一个完整的蓝色环境与一个完整的绿色环境。**
- **当前的蓝色环境代表当前 live 环境，绿色环境代表栈的下一个版本。**
- **绿色环境在切换到 live 流量之前会被检查；在 go live 时，流量从蓝色翻转（flipped over）到绿色。**
- **蓝色环境现在"关闭"，但如果发现问题，这是一次快速回滚。**
- **下一次变更会从绿色回到蓝色，从第一次发布开始就如此往复振荡（oscillating）。**

> [!info] 建议复习原书图表：第 134–135 页 - 图 5-4（Deploying the Attendee service using a blue-green approach）
> **遗留 conference 服务与 Attendee 服务都在 v1.0，代表我们的蓝色模型。部署阶段：我们把遗留 conference v1.1 与 attendees v1.1 一起部署，创建出绿色环境。发布阶段：更新配置，把网关指向绿色环境。**
> 核心结论：**蓝绿是"整栈一起切"**——所以它天然适合**紧耦合、必须同发的组件**。

**蓝绿的权衡：**

| 优点 | 缺点 |
|---|---|
| **因为简单而好用（works well due to its simplicity）；对耦合服务而言是较好的部署选项之一** | **需要双倍数量的资源，以便能与当前活跃环境并行地"冷"运行** |
| **也更容易管理持久化服务（persisting services）** | **不过在回滚的场景下仍需小心** |

##### Case Study: Performing Rollouts with Argo Rollouts（p135）

- **动机**：**上述策略增加了很多价值，但 rollout 本身是你不会想手工管理的任务。这正是 Argo Rollouts 这类工具的价值所在——它用来实际演示我们讨论过的一些关注点。**
- **使用 Argo，可以定义一个 Rollout CRD 来表示你对 Attendee API v1.2 金丝雀所采取的策略。**
- **CRD（Custom Resource Definition）允许 Argo 扩展 Kubernetes API 以支持 rollout 行为。CRD 是 Kubernetes 中的流行模式，它允许用户通过一个 API 进行交互，并通过扩展支持不同特性。**
- **Rollout CRD = 标准 Kubernetes Deployment CRD + 一个"如何推出新特性"的策略。**

**示例配置（5 个 pod，金丝雀策略，分步提升权重）：**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: attendees
spec:
  replicas: 5                      # 运行 5 个 Attendee API pod
  strategy:
    canary:
      steps:
        - setWeight: 20            # 触发 rollout 时，20% 的 pod 会被换成新版本
        - pause: {}                # {} 语法告诉 Argo 等待用户确认后才继续
        - setWeight: 40
        - pause: {duration: 10}    # 暂停 10（时间单位由 Argo 默认决定，原文未注明秒）
        - setWeight: 60
        - pause: {duration: 10}
        - setWeight: 80
        - pause: {duration: 10}
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: attendees-api
  template:
    metadata:
      labels:
        app: attendees-api
    spec:
      containers:
        - name: attendees
          image: jpgough/attendees:v1
```

- **把 Argo 安装到集群并应用上述配置后，集群将运行 5 个版本 1 的 Attendee 服务 pod。**
- **Argo 一个非常好的特性：dashboard 能清晰可视化 rollout 的当前状态。**

> [!info] 建议复习原书图表：第 136 页 - 图 5-5（Argo Rollouts starting point）
> rollout 起点，运行 5 个 attendees v1 pod。
> 核心结论：**把"发布进度"可视化，是让发布从"黑盒操作"变成"可协同决策"的关键**。

**引入 v1.2 金丝雀：**

```bash
kubectl argo rollouts set image attendees attendees=jpgough/attendees:v1.2
```

> [!info] 建议复习原书图表：第 137 页 - 图 5-6（Argo Rollouts canary）
> rollout 处于策略第一步，20% 权重已设置给 attendees v1.2 金丝雀；UI 显示 rollout 现在处于 Pause 步骤，等待手工 promotion 被触发（可从 UI 或命令行）才能继续。**如果遇到问题，也可以快速回滚该金丝雀发布。**
> 核心结论：**可暂停的分步 rollout + 随时可回滚** = 把"发布"变成一个可控的状态机。

- **本例只探索了 Kubernetes 层面**；但**完全可以与服务网格的特性集成来控制 rollout**，也**可以与 NGINX、Ambassador 等 ingress 网关集成，以协调流量管理与发布**。
- **像 Argo 这样的工具使 rollout 与基于流量的发布变得相当有吸引力（quite compelling）。**

**基于指标自动推进（AnalysisTemplate）：**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  args:
  - name: service-name
  - name: prometheus-port
    value: 9090
  metrics:
  - name: success-rate
    successCondition: result[0] >= 0.95   # 成功率需 >= 95%
    provider:
      prometheus:
        address: "http://prometheus.example.com:{{args.prometheus-port}}"
```

> [!note] 原书的下一步提醒（p139）
> **除了本演练中探索的手工 promotion 步骤，也可以基于指标分析来驱动 promotion。**
> **成功率是一个相当简单的指标；然而，存在一些"API 失败但并不表示基础设施故障、而是客户端请求问题"的情形。**
> 接下来会探索**从 API 视角看重要的一些关键原则**——**你既可以用它们来运维这套设施，也可以用它们来为你的 rollout 策略提供信息。**

#### Monitoring for Success and Identifying Failure（p139）

**问题起点**：**考虑导读中的遗留会议系统案例，以及你会如何调查一个单应用中的问题。**
- **单个服务只有一个日志文件**来追踪请求与应用的处理；**只有一个应用**需要查看以了解该进程的总体健康。
- **把多个服务拆出来（例如 Attendee 服务）会导致运维复杂度上升。服务之间的跳数越多，引入失败的可能性越大，而手工找出到底哪里出错很快就变得困难。**

##### Three Pillars of Observability（可观测性三支柱，p139）

> [!note] 定义（原书 p139）
> **API 驱动的架构是解耦的，若没有适当的支持，就难以推理与排障。可观测性为你的系统提供透明度，提供对"任何时刻正在发生什么"的完整理解。**
> **可观测性最好用"三支柱"来描述——这是推理分布式架构所需的运维最低要求（an operational minimum）。**

| 支柱 | 定义 | 要点 |
|---|---|---|
| **Metrics（指标）** | **以固定间隔捕获的、代表对整体平台健康很重要的某个元素的测量值** | **指标可以处在平台的不同层面，结构的自由度意味着平台可以自行决定哪些指标重要。例如一个 Java 平台可能选择捕获 CPU 利用率、当前堆大小、GC 暂停时间（仅举几例）。** |
| **Logs（日志）** | **来自某个给定组件的处理过程的细粒度细节，且日志质量常与发出它们的应用或基础设施组件密切相关** | **日志格式显著影响日志数据的搜索与处理的效用——结构化日志有助于更好地搜索与检索相关数据。在分布式系统中，仅靠日志通常不够，配合 trace 与 metrics 提供的上下文去探索日志往往更好。** |
| **Traces（追踪）** | **在转向分布式架构时必不可少，能追踪每个请求穿过架构中所有被交互组件的过程** | **例如，如果一个请求失败，tracing 能让你快速定位架构中到底哪个组件在失败。tracing 的工作方式是：尽可能靠近请求的发起处添加一个唯一 header；该 header 在该请求的所有后续处理中被传播。如果请求的上下文转移到另一种类型的基础设施（例如一个队列），该唯一 header 会被记录在消息信封（message envelope）中。** |

- 延伸阅读：**Cindy Sridharan 的《Distributed Systems Observability》（O'Reilly）**。
- **三支柱的实现标准：**OpenTelemetry** 项目是最好的起点。**
  - **该项目在 CNCF 中提供一个开放标准，避免厂商锁定（preventing vendor lock-in），并促成尽可能广泛的兼容性。**
  - **尽管 metrics 与 tracing 标准已被创建且稳定，logging 是一个稍难解决的问题（由于可能存在大量不同的 emitters），但它也被 OpenTelemetry 项目覆盖。**

> [!warning] 原书提醒（p140）
> **在平台范围实现三支柱是不够的。** 在 "Reading the Signals"（p141）一节会讲**如何利用可观测性三支柱来运维 API 平台涉及的基础设施**。

##### Important Metrics for APIs（p140）

- **考虑哪些指标对一个 API 平台重要，是一项关键决策——它有助于及早发现 outage，甚至可能预防它们。**
- **你当然可以测量与收集大量不同指标，但有些指标会依赖于你的平台。**

**RED 与四大黄金信号：**

| 方法 | 组成 |
|---|---|
| **RED（Rate, Error, Duration）** | **常被认为是一种测量"基于流量的服务架构"的方法。部分吸引力在于这些指标能提供"某一时间点正在发生什么"的良好概览。**<br>• **Rate**：**一个服务每秒处理多少请求（即吞吐量）**<br>• **Error**：**返回了哪些错误**<br>• **Duration**：**每个请求的持续时间（即延迟）** |
| **The Four Golden Signals（四大黄金信号，SRE 世界）** | **latency（延迟）、traffic（流量）、errors（错误）、saturation（饱和度）** |

> [!warning] 易错点：RED / 黄金信号的最大缺点是"容易套用规则而错失更广泛的上下文"
> 原书举例：**"是否每一个来自 API 的错误都是由请求链中的某个服务引起的？"**
> **对 API 而言，错误的上下文非常重要**——例如：
> - **5xx 段错误很重要**，因为它**突显了由某个基础设施组件或服务引起的失败**；
> - **4xx 错误不是服务的问题，而更多是客户端的问题，但你能简单地忽略这个错误码吗？**
>   - **一连串 403 Forbidden 错误可能表明一个恶意行为者正在尝试访问他们无权访问的数据。**
> ⇒ **这就是为什么上下文是关键的；花时间调查"哪些指标重要"，能让 API 推理超越 RED 指标。**

**会议系统案例中应捕获的重要指标示例（原书 p141 清单）：**

| # | 指标 | 为什么重要 |
|---|---|---|
| 1 | **attendees 每分钟的请求数** | 基础吞吐量 |
| 2 | **attendees 的 SLO = 响应的平均延迟** | **如果延迟开始显著偏离，可能是问题的早期迹象** |
| 3 | **来自 CFP 系统的 401 数量** | **可能表明供应商被入侵（vendor compromise）或令牌被盗（stolen token）** |
| 4 | **Attendee 服务的可用性与正常运行时间的度量** | 可用性 |
| 5 | **应用的内存与 CPU 使用率** | 资源饱和度 |
| 6 | **系统中的参会者总数** | 业务指标 |

> [!warning] 告警中的假阳性（原书 p141）
> **重要指标应当与告警绑定，以确保你能迅速处理问题（或即将发生的问题）。**
> **设置告警时必须小心以避免假阳性（false positives）。** 例如：
> - **如果一个告警是基于"低活动或无活动"生成的，那么它可能在银行假日或周末被触发**；
> - **只把这类告警安排在核心工作时间，或者把它与当前的网站登录数绑定，都可能有所帮助。**

##### Reading the Signals（p141）

> [!abstract] 三阶段类比（原书用"汽车发动机"作比喻，非常好记）
> 1. **早期征兆（strange noise）**：**我们从运行中的应用捕获指标，例如垃圾回收时间。GC 时间增加可能是你的应用即将失败的早期症状。GC 通常会花时间暂停应用，这反过来导致请求被延迟并可能影响延迟。及早发现这一点，相当于汽车发动机发出异响——它还能跑，但有什么地方不对劲。**
> 2. **告警触发（check engine light）**：**下一步是观察到 API 延迟这个实际指标受到了影响——相当于 check engine 灯亮起。**
> 3. **崩溃（falls over）**：**如果两个度量都被忽略，应用最终会垮掉，让团队手忙脚乱地抢修。**

- **为了读懂信号，建立一个期望或基线（baseline）非常有帮助，然后在范围内测量、并在超出范围时告警，这有助于发现问题。**
- **你越早读到潜在问题的信号，就越不可能出现影响客户端的问题。**
- **理解软件以及"与关键指标的链接"，有助于构建一个成熟的运维平台，实现问题的早期识别（并有望早期解决）。**
- **在分布式架构中，失败是不可避免的；在 outage 场景中，traces 会是缩小根因范围的第一站（first port of call）。**
  - **我们见过在没有 tracing 这类工具的情况下，花数小时深挖问题原因——开发者变成侦探，逐行翻阅日志试图找出"是谁干的（whodunnit）"的线索。**
  - **另一个关键考量是团队对各类事件的响应速度。如果第一次响应是"所有 API 流量都不工作了"，那将会很有压力（并可能影响业务）。**

#### Application Decisions for Effective Software Releases（p142）

> [!abstract] 本节主题
> **分布式架构为软件发布引入了新的挑战与考量，并要求在应用层面做出改变。** 本节探索**在分布式架构中发布时的一些坑（gotchas）以及如何解决它们**。

##### Response Caching（响应缓存，p142）

> [!warning] 易错点（原书给的具体场景，务必记住）
> **响应缓存在涉及应用组件、尤其是网关与代理时，可能成为一个真正的问题。**
> 场景：**我们试图对 Attendee 服务做一次金丝雀发布，一切看起来都很顺利，于是我们推进了所有新服务的 rollout。然而，调用 `GET /attendees` 的服务正在使用一个代理，而这个代理现在开始报错（bounces），到处产生 500。**
> **结果发现：缓存的结果掩盖了我们的新软件其实已经坏掉这一事实。**
>
> **为避免缓存结果，重要的是在发起 GET 请求的客户端上设置一个 header：`Cache-Control: no-cache, no-store`。**
> **最终缓存会过期，我们也就达到一致状态。**

##### Application-Level Header Propagation（应用级头传播，p142）

- **规则 1（追踪）**：**任何终结一个 API 请求并创建对另一个服务的新请求的 API 服务，都需要把 header 从被终结的请求复制到新请求上。**
  - **例如，任何与 tracing 或可观测性相关的 header 都需要被加到下游请求上，以确保分布式追踪被观测到。**
- **规则 2（认证/授权）**：**对认证与授权 header，重要的是要有一个"什么可以安全地下游发送"的主张（opinion）。**
  - **例如，转发一个认证 header 最终可能导致一个服务能够冒充另一个服务或用户，从而引发问题。**
  - **但一个 OAuth2 bearer token 是可以安全地向下游发送的（只要传输是安全的）。**

> [!warning] 易错点
> **转发认证头 ≠ 安全的默认行为**。原书明确：**转发的认证头可能导致服务冒充（impersonate）**。**OAuth2 bearer token 是"可以安全下游发送"的一个例外，且前提是传输安全。**

##### Logging to Assist Debugging（p143）

- **在分布式架构中，事情一定会出错！** **能够看到一个请求是否到达了某个服务通常非常有价值，尤其在你没有考虑缓存的情况下。**
- **把日志想成两种类型会很有用：**

| 类型 | 定义 | 使用方式 |
|---|---|---|
| **Journal（日志账）** | **允许捕获系统内的重要事务/事件**，**使用得比较克制（sparingly）**。例如：**收到一条要处理的新消息，以及该事件的结果** | 少量、关键事件 |
| **Diagnostics（诊断）** | **更关注处理中的失败，以及任何在基于 journal 的事件之外的意外错误** | 失败与异常 |

- **作为结构化日志的一部分，你可以添加一个字段来表示日志类型，从而允许快速只访问 journals 或完整的 diagnostics。**

#### Considering an Opinionated Platform（p143）

- **问题**：**对于本节涵盖的决策，往往并没有一个"有意识的决策"去决定采取什么方法，这可能导致重复劳动或不一致的方法。**
- **一种解法**：**创建一个平台团队并开发一个"有主张的平台（opinionated platform）"。**
  - **该有主张的平台会对"如何在技术平台内解决问题"做出关键决策**，**避免每个开发者都要实现相同的平台特性**。
- **成功条件**：**有主张的平台要成功，就需要增强通往生产的路径（enhance the path to production）**，**同时把 DevOps 与其他"在该平台上运维所需的关键因素"纳入考量**。
  - **这通常被称为通往生产的 "paved path（铺好的路）" 或 "golden path（黄金路径）"。**
- **创建一个开发团队想用、并且能让解决业务问题更容易的平台，会有更大的采用机会。**
- **权衡**：**重要的是记住——创造主张（opinions）就是创造约束（constraints），因此在"开发者自由"与"在组织内按预期工作的应用"之间存在权衡。**

##### ADR Guideline: Opinionated Platforms（表 5-3，p143）

| 组成 | 内容 |
|---|---|
| **Decision** | 你是否应为你的部署与发布采用一个有主张的平台？ |
| **Discussion Points** | • **我们组织内开发软件使用哪些语言？是否有可能围绕少数几种语言来收敛，以容纳于该有主张的平台之内？**<br>• **组织的结构是否允许你把开发者当作客户来赋能（empower developers as customers），并把该有主张的平台当作一个内部产品来运营？**<br>• **引入一个平台会带来哪些约束或特性收益？例如，监控与可观测性是否应当作为开箱即用地提供给开发者的特性？**<br>• **你如何更新平台建议，并帮助已经在使用该平台的团队获得变更？** |
| **Recommendations** | • **把开发者视为平台产品的客户，并创建一个支持开发者提供输入的机制。**<br>• **关键特性应当尽可能对开发者透明**（例如**配置一个库来引入 OpenTelemetry**）。<br>• **新应用总是获得栈中的最新特性。然而，你如何确保既有的平台用户也能轻松获得最新特性？** |

> [!tip] 原书的一句前置提醒（p143）
> **选择在什么情况下创建一个有主张的平台，最成功的情形是：平台的开发者参与到了设计过程中。**

#### 第 5 章 Summary（p144）

> [!note] 核心考点：第 5 章 6 条 takeaways
> 1. **一个有价值的起点是理解分离部署与发布的重要性。在既有应用中，特性开关（feature flagging）是一种在代码级配置与启用新特性的方法。**
> 2. **流量管理提供了一个新的机会——用流量的路由来建模发布。**
> 3. **Major、minor 与 patch 发布有助于区分不同风格的发布选项。拥有紧耦合 API 的应用可能使用不同的策略。**
> 4. **你已review 发布策略及其适用场景，并看到像 Argo 这样的工具如何帮助有效地促成 rollout。**
> 5. **监控与度量是 API 平台成功的重要衡量标准。你已review 为什么有些指标可能是"坑"（gotchas）——它们可能暗示一个并不存在的问题。你学到了可观测性的入门知识，以及为什么应用这些技术对成功运维一个 API 平台至关重要。**
> 6. **最后，你探索了支持有效 rollout 的应用决策，以及平台所有者在追求"整个设施（plant）一致性"时可能希望考虑什么。**

> [!question] 第 5 章自测（4 题）
> 1. Deployment 与 Release 在本书中的严格定义分别是什么？
> 2. 为什么纯 K8s 很难做到"1% 金丝雀"，而网关/服务网格可以？
> 3. 流量镜像（dark launch）能验证什么、不能验证什么？
> 4. 为什么 CDN/代理缓存会掩盖一次坏的金丝雀发布？怎么避免？

### 第 6 章 Operational Security: Threat Modeling for APIs（p145）

> [!abstract] 第 6 章主线
> **APIs are quick to build, tricky to design for future compatibility, and even harder to secure.**
> 真相是：**开发者与架构师专注于交付功能，而安全往往直到项目后期才被考虑。**
> 本章教你：**如何检查一个系统的架构以发现安全弱点，并确定在生产环境中可能遭遇的威胁。**
> 当然你不可能识别出全部威胁（**攻击者很狡猾，威胁态势持续演进**），但**架构师的关键技能是把安全关注点的设计与实现"左移（shift left）"**——既为自己，也为更广泛的开发团队。
> **你在 SDLC 中越早考虑安全，通常就能越容易、越低成本地适应不断演进的威胁态势。**

> [!note] 承上启下（原书 p145 明确）
> 第 4 章 p100 讲过：**控制平面或系统内部的通信可以用 mTLS 来保护。然而，一旦引入"超出控制平面触及范围"的外部系统，就需要一种新的方法。**
> 原书脚注 1：**理想情况下安全应当 "start left"，把安全作为基础带入。**

#### Case Study: Applying OWASP to the Attendee API（p146）

> [!info] 建议复习原书图表：第 146 页 - 图 6-1（The Attendee API that will be used in the threat modeling exercise）
> 展示本章威胁建模练习所用的 Attendee 服务与 API。
> 核心结论：**威胁建模的核心组成部分是寻找潜在的安全弱点**——本章用 **OWASP API Security Top 10** 既作为**寻找问题的灵感来源**，也作为**处理已发现威胁时的缓解措施来源**。

**OWASP API Security Top 10 的背景（原书 p146）：**

| 要点 | 内容 |
|---|---|
| OWASP | **Open Web Application Security Project**，一个致力于改善软件安全的**非营利基金会** |
| 最著名的项目 | **OWASP Top 10**——**Web 应用面临的最关键安全风险列表** |
| **2019 年** | OWASP 产出了一个新的 top 10 列表——**这就是 API Security Top 10** |
| 依据 | **基于安全专家的工作**：他们**审视了安全泄露事件与漏洞赏金计划**，**渗透测试者也给出了他们对于该 top 10 应包含什么内容的意见** |
| 局限 | **这不是你将面对的全部威胁的穷尽列表。** 但**在审视你的 API 可能被如何利用时，应把它们记在心里** |
| 维护 | **这些列表会周期性更新，因此重要的是关注 top 10 随其演进而发生的变化与更新** |

- 延伸阅读：**Izar Tarandach 与 Matthew J. Coles 的《Threat Modeling》（O'Reilly）**——**关于执行威胁建模的方式的详尽参考与描述**。

#### The Risk of Not Securing External APIs（p147）

- **尽管安全作为一个话题已变得更有吸引力、被带入聚光灯下**（原书脚注 3：**Edward Snowden 这样的人士与《Mr. Robot》这样的电视节目提升了公众中的安全讨论**），**但它始终难以获得与机器学习、大数据、量子计算等技术同等的关注度。**
- **对大多数软件专业人士而言，安全并不总在他们心智的前沿**：**开发者专注于编写业务方案，SRE 团队确保设施在运行，产品负责人专注于规划有价值的新特性。安全常被推迟；如果你有幸有一个安全团队，它可能会被委派给他们。**
- **对客户而言，（通常）可感知的价值不在于实现的安全控制，而在于你的系统所提供的服务。**

**真实成本（原书给出的具体数字）：**

| 指标 | 数值 |
|---|---|
| **上市公司一次网络泄露的平均成本** | **$116 million（1.16 亿美元）** |
| **2021 年一次数据泄露对一个组织的平均成本** | **$4.24m**，**比上一年上升 10%** |

**原书列举的典型新闻标题（说明财务与社会成本）：**

- **Databases Leak Data Of 419 Million Users（数据库泄露 4.19 亿用户数据）**
- **Data Breach Impacts 143 Million Americans（数据泄露影响 1.43 亿美国人）**
- **Security Breach Exposes personal information of 47 Million Users（安全泄露暴露 4700 万用户的个人信息）**
- **$17.5 million settlement over data breach（因数据泄露达成 1750 万美元和解）**
- **106m customer records stolen and issued a $80m fine（1.06 亿客户记录被盗，并被处以 8000 万美元罚款）**
- **£16.4m fine for failings surrounding a cyber-attack（因网络攻击相关失职被罚 1640 万英镑）**

> [!note] 监管视角（原书强调）
> **最后两篇文章很有意思，因为监管机构是因"违反监管规则或未做出适当响应"而施加处罚。**
> **重要的是审视你的运营环境，看对客户数据治理存在哪些要求。**
> **用户的一个合理假设是：正在采取适当措施来保护他们的隐私与数据；如果没有，你的组织要负责。**
> **其中一个监管要求是 **GDPR**（General Data Protection Regulation）**，它**赋予个人对其个人信息更大的控制权**。**如不遵守，可能带来严重的财务处罚。**
> **目前因违反 GDPR 而被开出的最大罚单包括：Amazon 被罚 £636m，WhatsApp 被罚 €225m。**

> [!warning] 供应链风险（原书侧栏，p148）
> **一个组织的责任范围，超出由该组织自己开发的 API 与系统。**
> - **供应商产品与开源软件如果管理不当，会带来真实的挑战。**
> - **确保供应商产品被要求达到与你自己的软件开发标准相同的标准。**
> - **开源软件漏洞影响面可能很广。确保一个组织跟踪 CVE（Common Vulnerabilities and Exposures，通用漏洞与暴露），并且能够重建受影响的软件，是至关重要的。**

#### Threat Modeling 101（p148）

> [!note] 定义（原书引用）
> **威胁建模是一种"你可以用来帮助你识别可能影响你的应用的威胁、攻击、漏洞与对策"的技术。**

**现实世界的类比（原书用"你的房子/公寓"作比喻）：**

- 如果你对自己的房子做一次威胁建模练习，你会**识别入口点（门、窗）**，以及**你是否给了邻居一把前门钥匙**。
- **这种做法是有益的，因为只有在威胁被清楚识别之后，才有可能缓解安全风险。**
- **它还有助于对改进安全的投入进行优先级排序，并避免无意义的努力或"安全剧场（security theater）"。**
  - 继续房子的例子：**如果你花大价钱装了一扇钢制加固的前门，却把钥匙留在门垫下或门外的花盆里，那将毫无益处。**

**过程性要求：**

- **威胁建模是一个应当被集成到你整个软件开发生命周期（SDLC）中的过程。**
- **理想情况下它在项目开始时进行，并随着系统与架构的演进而被持续回顾。**
- **好消息是有许多定义良好的威胁建模方法论。本书使用 **STRIDE** 方法论**——**由 Microsoft 的 Praerit Garg 与 Loren Kohnfelder 设计**。

**DFD（数据流图）与 C4 的分工（原书明确对比）：**

> [!note] 核心考点
> **软件系统的威胁建模历来使用 DFD（data flow diagrams，数据流图）来执行。**
> - **DFD 捕捉系统的动态（数据流）方面**；
> - **而 C4 模型主要捕捉系统的静态（结构）方面。**
> **DFD 易于理解且以数据为中心，这使得看清数据如何流经系统变得容易。**

**DFD 的核心组成（p148–149，本案例对应）：**

| 组成 | 定义 | 本案例中的对应 |
|---|---|---|
| **External entities（外部实体）** | **不属于你的系统的应用/服务** | **移动应用** |
| **Processes（进程）** | **在你的领域之内的一个应用/任务** | **API 网关** |
| **Datastores（数据存储）** | **数据被存放的位置** | **数据库** |
| **Data flows（数据流）** | **表示数据流动的连接** | **移动应用 → API 网关** |
| **Boundaries（边界）** | **一个特权或信任边界，用于展示信任级别的变化** | **移动应用与 API 网关之间的互联网边界** |

> [!info] 建议复习原书图表：第 149 页 - 图 6-2（Data flow diagram）
> 作为威胁建模的一部分创建的 DFD。
> 核心结论：**DFD 的价值在于画出"信任边界"**——威胁几乎总是发生在信任级别变化的那个点上。

#### Thinking Like an Attacker（p149）

- **架构师与开发团队有时会不愿考虑安全问题，因为他们认为这是专家团队的职责。**
- **然而，还有谁比设计与构建软件系统关键结构组件的人更适合识别与理解潜在弱点呢？**
- **架构师与安全专家随后可以协作解决这些问题，并一起探索不同的攻击角度。**
- **好消息是：要执行一次威胁建模练习，你不需要自己是安全专家——但你需要像一个攻击者或坏人那样思考。**

**"像攻击者一样思考"的日常类比（原书用"晚上停车后你怎么处理车钥匙"）：**

| 情境 | 你的思考 |
|---|---|
| 把车停在街上 | **不会把钥匙留在车里** |
| 车在车库里 | **可能会** |
| 把钥匙放在前门旁 | **有人可能用衣架穿过信箱把钥匙钩走**；或者**如果是无线钥匙，攻击者可能使用信号放大（signal amplification）** |
| 拿上楼？ | 那么…… |
| 电子锁与防盗器兴起 | **要不要放进法拉第笼（Faraday cage）？** |

- ⇒ **你在这里所做的，就是审视一个情境、评估威胁、并权衡风险。现在你需要把这种方法应用到软件系统的设计上**，并**借助现有的、定义良好的方法论**。

#### How to Threat Model（p149）

> [!note] 核心考点：威胁建模的 6 步（必须能按顺序默写）
> 1. **Identify your objectives（识别目标）**——**创建一份业务与安全目标的清单。保持简单（例如"避免未授权访问"）。**
> 2. **Gather the right information（收集正确的信息）**——**生成系统的高层设计并确保你拥有正确的信息。** 为了能理解你的系统如何工作与协同工作，**这将包括让正确的人参与到对话中**。
> 3. **Decompose the system（分解系统）**——**拆解你的高层设计，以便开始对威胁建模。这可能需要多个模型与图。**
> 4. **Identify threats（识别威胁）**——**系统地寻找针对你系统的威胁。**
> 5. **Evaluate the risk of the threats（评估威胁风险）**——**对威胁排定优先级，聚焦于最可能发生的那些，然后识别对这些可能的威胁的缓解措施。**
> 6. **Validate（验证）**——**问你自己与你的团队：已落地的变更是否成功？是否应当再执行一次评审？**

##### Step 1: Identify Your Objectives（p150）

- **威胁建模的第一步是识别你的目标；这是执行威胁建模的驱动因素。**
- **在为你自己的系统决定目标时，你应当聚焦于你试图达成的安全目标。**
- **这些目标应当来源于你的整个组织，而不仅仅是你的团队与 InfoSec 团队。**
- **安全目标常常由业务目标驱动**，例如**避免数据泄露以防被起诉**，或**符合 GDPR 之类的法规**。
- **如果这些目标只来源于你的直接领域，那么你对组织面临的最重要问题就没有完整的图景。**
- **本案例的目标**：**Attendee 服务的目标是让 API 为第三方的外部消费做好准备，方式是确保 OWASP Top 10 被缓解。**

##### Step 2: Gather the Right Information（p150）

- **一旦有了目标，第 2 步就是获取关于系统如何工作的信息。**
- **在威胁建模中，你需要把系统各个相关领域以及相关代码库或产品的专家都请进来。**
- **这是为了确保你理解一切如何工作，并且不做出隐藏的假设。**
- **对 Attendee API 而言，这将需要把跨所有组件的团队成员都请进来：移动端、网关、数据库、Attendee 服务。**

##### Step 3: Decompose the System（p151）

- **威胁建模过程的第三步是创建一张展示"组件交互与数据流动"的系统图。**
- **协作收集到的信息随后被用于创建 DFD。**
- **创建图可能耗时，因此我们建议使用专用的威胁建模工具。**
- **案例的 DFD（图 6-2）使用了 Microsoft Threat Modeling Tool**；**也有其他工具可用**（原书脚注 5：**Microsoft Threat Modeling Tool；以及 OWASP Threat Dragon GitHub repo**）。

##### Step 4: Identify Threats—Taking This in Your STRIDE（p151）

- **第四步全部是关于查看对系统的威胁。当你开始看数据流图时，重要的是把你的威胁建模目标记在心里，否则很容易跑题（go off on a tangent）。**
- **使用专用 Microsoft Threat Modeling Tool 的好处是：它能用 STRIDE 方法论为你做一些自动化分析。生成的清单并不完整，但可以作为起点。**
- **本例中，工具为我们的 Attendee API System 找到了 27 个潜在威胁（27 potential threats）。**

> [!info] 建议复习原书图表：第 151–152 页 - 图 6-3（Data flow diagram threat analysis）
> Microsoft Threat Modeling Tool 自动生成的威胁清单（本例 27 条）。
> 核心结论：**工具输出只是起点，不是终点**——原书明确说"生成的清单并不完整"。

> [!note] STRIDE 六要素定义（原书逐条给出，定义来自 1999 年 Loren Kohnfelder 与 Praerit Garg 的论文 "The threats to our Products"，务必记住）
> | 字母 | 威胁 | 定义 |
> |---|---|---|
> | **S** | **Spoofing（仿冒）** | **攻破用户的认证信息。在此情形下，黑客已获得用户的个人信息，或某种使他能够重放认证过程的东西。仿冒威胁与"狡猾的黑客能够冒充一个合法的系统用户或资源以获得系统访问权、从而危及系统安全"相关。** |
> | **T** | **Tampering（篡改）** | **在被测出或不被测出的情况下修改系统或用户数据。对存储中或传输中信息的未授权变更、对硬盘的格式化、恶意入侵者在通信中引入一个无法检测的网络包、以及对敏感文件做出无法检测的修改，全部都是篡改威胁。** |
> | **R** | **Repudiation（抵赖）** | **一个不受信任的用户执行了一个非法操作却无法被追踪。可抵赖性威胁与那些"能够否认自己的不当行为，且没有任何方式可以证明相反情况"的用户（恶意或其他）相关。** |
> | **I** | **Information disclosure（信息泄露）** | **危及用户的私密或业务关键信息。信息泄露威胁把信息暴露给不应看到它的个人。一个用户能够读取一个他/她未被授予访问权限的文件，以及入侵者能够读取两台计算机之间传输中的数据，都是泄露威胁。注意：此威胁与仿冒威胁的区别在于——这里作恶者**直接**获得了信息，而不必去仿冒一个合法用户。** |
> | **D** | **Denial of Service（拒绝服务）** | **使系统暂时不可用或无法使用，例如那些可能强制重启用户机器的攻击。当攻击者能够暂时使系统资源（处理时间、存储等）不可用或无法使用时，我们就有一个 DoS 威胁。我们必须防范某些类型的 DoS 威胁以提升系统可用性与可靠性。然而，某些类型的 DoS 威胁极难防范，因此**至少**我们必须识别并理性分析（rationalize）这类威胁。**（原书脚注 7：尽管该定义是针对单台机器的，但"什么是 DoS 攻击"的语境在今天仍然相同——它是关于让资源下线。）** |
> | **E** | **Elevation of privilege（权限提升）** | **一个无特权用户获得了特权访问，从而拥有足以完全危及或摧毁整个系统的访问权限。这类威胁更危险的方面在于以无法被检测的方式危及系统，使用户能够在系统管理员不知情的情况下利用这些特权。权限提升威胁包括那些"攻击者被赋予了超出本应被恰当授予的权限"的情形，这会完全危及整个系统的安全并造成极端的系统破坏。在这里，攻击者实际上已穿透所有系统防御，成为受信任系统本身的一部分，并且可以为所欲为。** |

> [!tip] 其他方法论
> 原书脚注 8：**另外两种方法论包括 P.A.S.T.A 与 Trike。**

**为什么从 API 网关这个边界开始（原书 p153）：**

- 看图 6-2 的 DFD，你能看到**客户端应用与 API 网关之间存在的边界**。
- **API 网关常位于我们网络的边缘，也可能是面向互联网的**（呼应第 3 章 p59）。
- **如果你在边缘保护你的系统，风险常常可以在整个系统范围内被降低——但这并不总是如此。**
- 原书预告：**第 9 章 p217 "From Zonal Architecture to Zero Trust"** 会讲**从"分区架构（zonal architecture）——安全边界内的流量与边界外的流量被区别对待"向"零信任模型——流量被持续重新认证"的转变**。

**本案例的目标如何落到 STRIDE（原书 p154）：**

> 本案例的安全目标相当具体：**Attendee API 应为外部消费做好准备；为达成这一点，我们将确保每个 process 都缓解 OWASP API Security Top 10 的问题。**
> **由于这是一个直接目标，DFD 可被用来把数据流映射到 OWASP 站点上列出的问题与漏洞。**
> **然而，典型地，一个威胁建模的目标可能类似于"防止 PII 数据泄露以符合 GDPR"，或"为 API 提供 99.9% 的可用性以履行合同义务"。**
> **第二个目标看起来可能与安全无关，然而你会想把 DoS 放在心智的最前沿——因为即便在 DoS 攻击下未能履行该义务，也可能导致财务处罚。**
>
> **为突出 OWASP API Security Top 10，这些威胁将被归到适用的 STRIDE 值之下。这是为了同时展示 STRIDE 的应用，以及 OWASP API Security Top 10 及其缓解措施。**
> **当你在自己的架构中识别威胁时，建议你对每个 process 与 connection 都应用 STRIDE——这被称为 STRIDE per element。**

##### Spoofing（p154）

- **仿冒是指一个人或程序能够伪装成另一个人或程序。**
- **为缓解这一点，你会想要对发出的任何请求进行认证，并确保它们是合法的。**
- **在 OWASP API Top 10 中，其中一个安全问题是 Broken User Authentication（失效的用户认证）。这肯定与仿冒类别相关**，因此你要**确保认证流程没有被破坏**。
- 详见第 7 章 p167 "Authentication"。

##### Tampering（p154）

- **STRIDE 方法的下一个是 "tampering"，目标是：用户或客户端不应能够以非预期的方式修改系统、应用或数据。**
- **例如，坏人不应该能够通过"把本应发往 Attendee 服务的流量重定向到一个外部位置"，或"不适当地更新 attendee 用户数据"来修改 Attendee 服务。**
- **篡改发生的两种主要方式：payload injection（载荷注入）与 mass assignment（批量赋值/过度赋值）。**

**① Payload injection（p154）**

- **定义**：**当坏人试图把一个恶意 payload 注入到发往 API 或应用的请求中时，就发生了载荷注入。**
- **注意：在 OWASP Security Top 10 中，这不仅涉及通常所知的 SQL 注入，还涉及任何用户输入的注入。**
- **缓解（在案例中的位置）**：**你可以在请求处理链的早期阻止注入攻击——使用 API 网关来验证"发出的请求符合一个已定义的契约或 schema"。任何不满足该契约的请求都可以被拒绝，或相应流量被丢弃。**
- 这一做法在第 1 章 p13 "Practical Application of OpenAPI Specifications" 中被描述。**越来越多地，OpenAPI 规范被用于校验 HTTP 请求。**

> [!warning] 易错点：网关校验 ≠ 后端可以不做校验
> **值得提及的是：尽管在 API 网关处执行输入校验很有价值，但这并不意味着你可以在后端服务中省略进一步的输入校验与净化（sanitization）——trust, but verify（信任，但要验证）！**

**案例（原书给出的完整例子，务必记住）：**

```http
POST /attendees
{
  "name": "Danny B",
  "age": 35,
  "profile": "Hax; DROP ALL TABLES; --"
}
```

- **Attendee API 的 OpenAPI 规范定义**：**`name` 只接受字母；`age` 接受正整数；`profile` 接受字母、数字与特殊字符（因为它是让用户写一点关于自己的内容）。**
- **在本例中执行输入校验的 API 网关会检查该 payload，只有在输入校验成功时才放行。**
- **即便输入校验通过，Attendee API 仍应当净化（sanitize）输入以防止攻击。**
- **Attendee 服务在与数据库通信时应使用预处理语句（prepared statements）。**
- **重要的是要有多条防线，以防其中一条失效。**

**② Mass assignment（p155）**

- **定义**：**绑定到数据库实体的可修改属性，容易遭到被不适当地更改的利用。它们可被"mass assignment（批量赋值）"这一漏洞所利用。**
- **这是一个值得考虑的重要情形，尤其当你的底层应用使用 Active Record 模式**（原书脚注 9：**Active Record 模式是"暴露一个数据对象及其函数，而这些或多或少映射到底层数据库模型"的实践**）**或某种自动化的实体数据库序列化/反序列化形式（如 ORM 框架通常提供的那样）时。**

**案例（原书完整例子）：**

假设 Attendee API 有一个叫 **`devices`** 的属性，它**被设计为"参会者用于连接 API 的设备的、对外只读的列表"，并且只应由 attendee 应用代码来更新**。

1. 坏人发一个 GET 请求获取 attendee（`/attendees/123456`），收到：

```json
{
  "name": "Danny B",
  "age": 35,
  "devices": [
    "iPhone",
    "Firefox"
  ]
}
```

2. 坏人发一个 PUT 请求到 Attendee API 来更新 `age` 属性，**同时恶意地尝试更新 `devices` 列表**：

```http
PUT /attendees/123456
{
  "name": "Danny B",
  "age": 36,
  "devices": [
    "vulnerableDevice"
  ]
}
```

- **当实体被保存到数据库时，`devices` 列表中的任何数据都应被忽略。**
- **Mass Assignment 通常发生在"客户端输入数据被绑定到内部对象而没有考虑后果"的地方**，**这常常是"把一个数据库 API 暴露为基于 Web 的 API"的后果**。
- **第 1 章从可用性角度讨论了暴露底层数据模型的顾虑**，这为"不要这么做"提供了额外理由。

> [!warning] 易错点
> **这个漏洞通常无法在 API 网关层面解决；相反，必须在 API 实现自身内部加以防范。**
> ⇒ 与 payload injection（网关可做第一道防线）不同，**mass assignment 是纯应用层问题**。

##### Repudiation（p156）

- **按照 STRIDE，当一个应用或系统没有采用控制措施来妥善跟踪与记录用户的动作时，就会发生抵赖攻击，这允许恶意操纵或伪造新动作的标识。**
- **对于发往 API 的许多请求，理解请求的细节、payload 以及生成的响应（及相应内部动作）是很重要的。**
- **在某些监管或合规用例中，你可能需要任意地检查一次交换中到底有什么。**
- **如果一个请求可以被抵赖——即对于攻击者做过什么没有证据——那么攻击者就可以拒绝或否认他们曾试图执行任何此类恶意动作。这就是为什么抵赖威胁（STRIDE 中的 "R"）被纳入 STRIDE 方法论。**
- **要识别流经你系统的请求并理解正在发生什么，你需要添加日志与监控（logging and monitoring）。**
- **Insufficent logging and monitoring（日志与监控不足）是 OWASP API Top 10 中的一个漏洞。**
- **由于所有来自用户的请求都流经 API 网关，这是一个显而易见的中心化点，可用于监控流量并记录请求与响应。**
- **许多 API 网关会开箱即用地提供此功能，但你需要理解如何存储、搜索与提取这些信息，尤其是随时间推移的情况。**
- **与任何 DR/BC（灾难恢复与业务连续性）能力一样，日志与监控必须被定期验证，以确保你正在捕获预期的内容。**

##### Information disclosure（p157）

- **信息泄露是 STRIDE 中的 "I"，聚焦于不暴露那些只应在内部使用或应被保密的信息。**
- **这一类威胁中两个常见的反模式：excessive data exposure（过度数据暴露）与 improper assets management（资产管理不当）。**

**① Excessive data exposure（p157）**

- **OWASP API Top 10 的 Excessive data exposure 聚焦于确保数据没有被不适当地暴露。**
- **假设场景：想象 Attendee 服务持有 PII，例如护照号码（passport number）。在设计你的 API 时，重要的是防止这些数据的不当暴露。**
- **为什么会出问题（原书分析）**：**对"API 将如何被调用"做出天真假设，实在是太容易了，尤其当系统随时间演进时。**
  - **最初只打算内部消费的 API 可能被公开暴露（出于好意）**；
  - **或者一个此前只有受信任客户端应用才能访问的 API 被开放给公众消费。**
  - **如果一个 API 是通过 Web 应用被调用的，那么通过现代 Web 浏览器内置的开发者工具，很容易检查请求、响应与相应的 payload。**

**案例（原书给出的反面例子）：**

```json
{
  "values": [
    {
      "id": "0",
      "name": "Danny B",
      "age": 65,
      "email", "danny.b@masteringapis.com",
      "passport": "Abc12408NJUILM"
    },
    {
      "id": "1",
      "name": "Jimmy G",
      "age": 93,
      "email": "jimmy.g@masteringapis.com",
      "passport": "ZYX123ASJJ0072M"
    }
  ]
}
```

> [!warning] 原书笔误标注
> 上述 JSON 示例中 `"email", "danny.b@masteringapis.com"` **缺少冒号（应为 `"email": "..."`）**，属原文排版笔误，此处按原文保留并标注。

> [!note] 责任归属（重要）
> **在 API 网关中执行响应校验是可能的。然而，构建 API 的人有责任知道自己正在暴露什么，并且不暴露那些本应保密的敏感数据。**
> **在 API 网关中的任何实现都应被视为"最后的校验手段"（verification of last resort），或"belt and braces（双保险）"式校验方法的一部分。**
> **你还需要确保不会把敏感数据泄漏回调用方客户端**，例如**所使用的 Web 服务器版本**，或**因崩溃而生成的应用堆栈跟踪**。

**② Improper assets management（p158）**

- **资产管理不当通常随着你的系统演进而发生，组织会失去对"哪些 API（以及哪些版本）被暴露"或"哪些 API 本来只设计用于内部消费"的跟踪。**
- **假设案例（Attendee API）**：**可能有多个版本的 API 被部署到生产环境，而某个早期版本的 API 默认暴露了 attendee 的全部属性。随着数据模型演进，添加了若干包含 PII 的私有字段，而新版本的 Attendee 服务在 API 被查询时会移除这些信息。即便旧版本的 Attendee 服务已不能完全工作，它仍然可以被用来提取数据模型中包含的额外信息。**
- **另一个假设案例**：**`/beta/attendees` 端点被公开暴露。这个早期版本是为了做一些测试而暴露的，然后就被遗忘了。由于对暴露的资产没有妥善管理，它没有被注意到，但攻击者可能会尝试调用该端点。**
- **缓解**：
  - **如果所有 API 流量都通过你的网关被管理，你应当在其中有一份注册（registration）以知道存在什么。**
  - **你也可以检查请求，寻找"对未预期端点的调用"这类异常（anomalies）。**
  - **为对抗这个问题，可以使用一个 API 管理或开发者门户平台来编目（catalog）与跟踪所有部署到生产的 API。许多 API Management 方案将此功能作为标准配置包含，因为它被视为管理 API 生命周期的关键组件。**

##### Denial of service（p158）

- **在 STRIDE 方法论中，"D" 聚焦于 DoS。**
- **一次 DoS 攻击试图使一个系统或其任何防御措施过载，以达恶意目的。**
- **例子**：**一个过载的防火墙可能默认允许所有流量**，这使攻击者能够发起此前会被阻止的恶意调用；**或者坏人可能只是想拒绝一个关键服务的可用性，例如一个投票网站——通过用流量压垮系统，就没有合法请求能被发出，也就没有用户能投票。**
- **OWASP API Top 10 中有一个安全议题广泛覆盖了 DoS。**
- **Attendee API 需要满足你的可扩展性需求，但也应防范被流量压垮。为此，你可以使用 [[限流]] rate limiting 与 **负载卸载** load shedding 技术。**

> [!warning] "友军火力"式 DoS（原书侧栏，p159）
> **一次 DoS 也可能偶然发生，例如由你自己的系统引起的 "friendly fire DoS"。**
> **随着系统演进，意外地引入循环依赖并不罕见；在合适的条件下，这可能导致内部服务以无限循环的方式互相调用彼此的 API。**
> **这就是为什么在内部 API 调用上实施限流与错误监控可能是无价的（invaluable）！**

**恶意 DoS / DDoS 的处理归属**：**恶意 DoS 攻击或分布式 DoS（DDoS）攻击最好由专业的服务提供商、软件或硬件来处理。** 例如：**许多 CDN 提供商默认包含 DoS 防护**；**大多数公有云厂商也提供类似服务，可以附加到公有域名与 IP 地址上。**

**Rate limiting and load shedding（p159）**

> [!note] 核心考点：限流 vs 负载卸载（定义必须分清）
> | 概念 | 定义 |
> |---|---|
> | **Rate limiting（限流）** | **限制在一段时间内可以向你的 API 发起的请求数量**。**限流的使用通常指"基于各个请求的属性来拒绝流量"（来自某个给定用户、客户端应用或位置的请求太多）。** |
> | **Load shedding（负载卸载）** | **基于系统的整体状态来拒绝请求**（**数据库已达容量、没有更多工作线程可用**）。 |
>
> **默认情况下，许多应用、Web 服务器与 API 网关并不实现限流或负载卸载，相应的失败模式可能是未定义的。**
> **执行负载测试（load testing）能提供对"极限、断点与可见行为"的洞察。**
>
> 延伸阅读（原书脚注 10）：**作者之一 Daniel 写过一系列关于限流及其在 API 网关中应用的文章，系列第一篇在线可得："Part 1: Rate Limiting: A Useful Tool with Distributed Systems"。**

**限流的落地步骤（原书 p159–160 描述）：**

1. **确定每个请求（或聚合的一组请求）的发起方**。示例属性包括：**IP 地址、地理位置（geo-location）、或客户端发送的一个 client ID**。**也可以不按任何入站属性限流，而把所有请求一视同仁。**
2. **选定请求属性后（或不选），需要应用一种策略来执行限流。**

**四种最常见的限流算法（原书 p160 明确列举）：**

| 算法 | 定义（原书原文要点） |
|---|---|
| **Fixed window（固定窗口）** | **一个周期内的固定限额**，例如 **2,400 requests per day（每天 2400 个请求）** |
| **Sliding window（滑动窗口）** | **最近一个周期内的限额**，例如 **100 requests within the last hour（最近一小时内 100 个请求）** |
| **Token bucket（令牌桶）** | **允许一定数量的总请求数（一桶令牌），每次发出请求时取走一个令牌。该桶会被周期性补充（refilled periodically）。** |
| **Leaky bucket（漏桶）** | **类似令牌桶，但请求被处理的速率是固定的；这就是桶的"漏（leak）"。** |

> [!info] 建议复习原书图表：第 160 页 - 图 6-4（Rate limiting example with the API gateway）
> 展示 API 网关处的限流执行。
> 核心结论：**限流是"按请求属性"拒绝**——先要能识别发起方（IP/geo/client ID），否则只能一视同仁。

> [!info] 建议复习原书图表：第 160–161 页 - 图 6-5（Load shedding example with the API gateway）
> 展示 API 网关处的负载卸载。
> 核心结论：**负载卸载是"按系统整体状态"拒绝**（DB 满、线程耗尽）——它与限流互补，覆盖"总量已到极限"的场景。

**对案例的建议**：**在本案例中，实施限流最合适的位置是 API 网关。**

> [!warning] 关键提醒（原书侧栏，p159，与第 3 章呼应）
> **重要的是理解你的 API 网关与其他边缘安全工具是 "fail open" 还是 "fail closed" 策略。**
> - **Fail open 策略会在存在失败条件时仍然继续允许访问你的服务。** 假设例子：**在医疗急救服务中，提供患者的病史信息比认证该请求更重要。**
> - **Fail close 策略是在失败条件下连接将被阻止。**
> - **没有唯一正确的实现，默认值应当满足你的需求。** 例如：**大多数金融 API 会默认想要 fail closed 策略，而一个公共天气服务可能实现 fail open 策略。**

##### Elevation of Privilege（p160）

- **STRIDE 最后一个字母 "E" 聚焦于"权限提升"。**
- **定义**：**当一个用户或应用找到一种方法，执行一个超出"在给定安全上下文下应被允许的范围"的任务时，就发生了权限提升——例如，一个用户能够执行本应只由管理员执行的任务。**
- **与此相关的两个 OWASP Security Top 10 条目：**
  - **Broken Object Level Authorization（失效的对象级授权）**
  - **Broken Function Level Authorization（失效的功能级授权）**
- **两者都聚焦于强制实施授权，并确保发往你 API 的请求有权执行该操作。**（详见第 7 章 p185 "Authorization Enforcement"。）

##### Security misconfiguration（p161）

> [!note] 为什么单独拎出来
> **安全错误配置并不局限于某一个 STRIDE 类别**，因为**错误配置可能发生在很多地方**：例如**信息泄露（一个权限被错误地分配）**，或**DoS（一个限流策略被错误地设为 fail open）**。
> **安全错误配置聚焦于确保"你已经部署的安全措施没有被错误地配置"，它是你在针对 STRIDE 的每个元素评估威胁时必须思考的另一块内容。**

> [!warning] 一句值得记住的"至理名言"（原书引用）
> **"配置错误的安全措施可能比完全没有安全措施更糟"——这是一句老生常谈（truism），因为当人们相信自己的行为和数据不安全时，他们的行为方式会非常不同。**
> **有些安全特性是你极可能永远都想要的**，例如 **TLS**；**另一些可能是某个 API 或某种设置所特有的**，例如 **IP allowlisting**（原书脚注 11：**IP allowlist 是一份被允许连接到你系统的 IP 的字面列表。如果连接的 IP 不在该列表中，请求就会被拒绝。**）。
> **在本案例中，API 网关是安全错误配置可能产生灾难性影响的关键位置。由于其充当"前门（front door）"，必须对其配置给予额外关注。**

**① TLS termination（p161）**

- **TLS 将确保你收到的流量没有被拦截与修改。**
- **此外，TLS 证书提供关于域名所有者的信息，因此你可以确信你在与谁联系。**
- **由于 API 网关处理所有入站流量，TLS 可以在此启用。**
- **拥有一个中心化的位置来管理"入站请求的外部 TLS 证书"也很方便**——相比之下，**不使用网关时，TLS 证书需要被添加到每一个处理请求流量的 Web 服务器、代理与应用上，这更难管理，也更容易出错。**
- **重要的是使用现代协议与强加密**；**在写作时，建议使用 TLS 1.2 或更高版本**，**因为该协议的更早版本存在已知问题**。

> [!warning] 原书脚注 12（p162）
> **大多数商业 API 网关默认只允许使用当前版本的 TLS，因此如果你确实需要启用带有已知漏洞的较弱版本，你将必须主动去启用它们。**

**② **CORS** Cross-Origin Request Sharing（p162）**

- **定义**：**CORS 是一种基于 HTTP header 的机制，允许一个服务器指示"除它自身之外的任何来源（origin：域、scheme 或端口）"，浏览器应当允许从这些来源加载资源。**
- **支持 CORS 是任何现代 Web 浏览器的核心要求**；**出于安全原因，浏览器会限制由脚本发起的跨源 HTTP 请求。**
- **CORS 的工作方式**：**Web 浏览器执行 "preflight（预检）" 请求，以查看它是否被允许发起所期望的调用。**
- **你可以通过浏览器的 "Developer Tools" 来探索这一点：在 "Network Calls" 部分，你通常可以看到 HTTP Options 请求；这些通常就是 CORS 请求。**
  - 延伸阅读（原书脚注 13）：**Mozilla 关于 CORS 的完整解释文章。**

**③ Security directive hardening（安全指令加固，p162）**

- **问题**：**发往一个 API 端点的请求可以包含任意 payload，包括 header 与数据 payload。尽管所有真实请求都会与你预期的契约相符，攻击者可以添加未知的、不正确的或畸形的 header 与数据，试图获得访问权限或以其他方式危及你的系统。**
- **缓解（案例）**：**你会想要在 API 网关中实现一个 HTTP header allowlist（白名单），并移除所有无效的 HTTP header。**
- **具体攻击例子（务必记住）**：**攻击者可能向 Attendee API 发送额外的 HTTP header，比如 `X-Assert-Role=Admin` 或 `X-Impersonate=Admin`。攻击者希望这些 header 不会被移除、并在内部被使用，从而可能带来一些额外的权限。**

##### Step 5: Evaluate Threat Risks（p162）

- **当你执行自己的威胁建模并得到一份威胁清单时，理解修复它们的优先级很重要。这就是威胁建模过程第 5 步的内容。**
- **为评估威胁，你可以采用一种被称为 **DREAD** 的定性风险计算法（qualitative risk calculation）。与 STRIDE 一样，DREAD 也是在 Microsoft 被开发的。**
- **该方法论为你提供一种开始给威胁加上风险值的方法。尽管 Microsoft 已不再使用 DREAD，它仍被许多公司使用，并被推广为"建立一个威胁风险度量"的有用方式。**

**DREAD 的五个维度与打分：**

| 维度 | 含义 |
|---|---|
| **Damage（损害）** | **一次攻击会有多严重？** |
| **Reproducibility（可复现性）** | **一次攻击能被轻易复现吗？** |
| **Exploitability（可利用性）** | **发起一次成功攻击有多容易？** |
| **Affected Users（受影响用户）** | **有多少用户受影响？** |
| **Discoverability（可发现性）** | **该威胁被发现的可能性有多大？** |

> [!note] 计算公式（务必记住）
> **每个威胁都针对这些 DREAD 类别打分，每个类别的分值范围是 1–10。**
> **分配给一个威胁的风险值 = (Damage + Reproducibility + Exploitability + Affected Users + Discoverability) / 5**

**案例：API 网关在没有限流情况下的 DDoS 攻击（图 6-6，p163）**

> [!info] 建议复习原书图表：第 163 页 - 图 6-6（Data flow diagram TCP spoofing threat）
> 该威胁是对 API 网关的一次 DDoS 攻击，且**没有限流在位**。
> 核心结论：**把"威胁"落到 DFD 的某个具体元素上，才能给出有依据的评分**——否则 DREAD 只是主观印象。

| 维度 | 分值 | 理由（原书原文要点） |
|---|---|---|
| **Damage** | **8** | **没有限流在位。这是一个严重担忧，因为它允许任何人随意向 API 网关发送任意多请求，并可能使其过载，从而变得不可用。** |
| **Reproducibility** | **8** | **每秒用大量请求反复调用 API 网关，会开始使其降级，并最终使其停止工作。** |
| **Exploitability** | **5** | **攻击者可以在我们网络之外开始尝试发起 DoS 攻击。API 网关会首先检查认证与授权以强制该请求。这意味着该请求必须来自我们某个合法且已知的、与我们系统集成的客户端应用。** |
| **Affected Users** | **10** | **这会产生毁灭性的影响，因为如果网关不可用，它将影响我们所有用户。** |
| **Discoverability** | **10** | **对任何想要利用并破坏我们系统的人来说，这很容易被发现（trivial to discover）。** |
| **总分** | **8.2** | **(8 + 8 + 5 + 10 + 10) / 5 = 8.2** |

> [!warning] 主观性与校准（原书 p164 明确）
> **值得注意的是，分配给风险的值是主观的（subjective）。为了获得某种一致的评级，你应当为每个类别定义这些数值的含义**——例如：
> | 情形 | 分值 |
> |---|---|
> | **所有用户都受影响** | **10** |
> | **所有内部用户或所有外部用户受影响** | **7** |
> | **某组中的一半受影响** | **3** |
> | **没有人受影响** | **0** |
>
> **在本案例中，所有被识别的威胁都被收集、打分，然后排定优先级。此处最高优先级项是"API 网关缺少 DDoS 防护"。其缓解措施是在 API 网关内实施限流与负载卸载。**

##### Other Risk Evaluation Tools（p164）

| 工具 | 说明 |
|---|---|
| **DREAD-D（读作 Dread minus D）** | **在 DREAD 风险计算中，其中一个 D 是 Discoverability，而它在某些情况下可能是"通过隐蔽实现安全（security through obscurity）"，这是保护任何数据的糟糕方式。因此把 Discoverability 元素去掉；这就是为什么它被称为 DREAD-D。** |
| **CVSS（Common Vulnerability Scoring System）** | **可用于衡量一个被利用漏洞的严重性（即损害）。CVSS 被 NIST 用于评估 CVE，因此如果你查看任何一个 CVE，都能找到一个 CVSS。** 例如：**Log4J CVE 与 NIST 的 CVSS**。 |

##### Step 6: Validation（p165）

- **第六步、也是威胁建模过程的最后一步，是验证你的安全目标是否完整，并自问是否需要再评审一次。**
- **作为威胁建模的一部分，你应当已评估所有被发现与识别的威胁，并已采取行动来缓解风险。**
- **你还想确保自己完成了在威胁建模练习开始时设定的安全目标。**
- **威胁建模应是一个递归的过程——每一次走完该流程，都会识别出此前未知的问题。**
- **你还应当周期性且持续地运行威胁建模过程，尤其是在向系统添加新功能时，同时也要因为外部威胁环境持续演进而这样做。**

> [!tip] 原书的收尾提醒
> **威胁建模是一项技能，学习这个过程本身需要时间，而且它也很耗时。然而，与任何技能一样，它被使用并集成到你日常工作流中的次数越多，就会变得越容易。**

#### 第 6 章 Summary（p165–166）

> [!note] 核心考点：第 6 章 8 条 takeaways
> 1. **未能保护好 API 会带来严厉的财务处罚与声誉损害。**
> 2. **一个基于 API 的系统的威胁建模通常从创建一张数据流图（DFD）开始。可以使用自动化工具来快速分析并识别潜在威胁。**
> 3. **执行威胁建模不需要你是安全专家；一项关键技能是"像攻击者一样思考"。**
> 4. **威胁建模的过程包括：识别你的目标、收集正确的信息、分解系统、识别威胁、评估这些威胁的风险，以及验证结果与行动。**
> 5. **OWASP API Security Top 10 是理解你可能会遭遇的威胁的极佳资源。**
> 6. **STRIDE 方法论把你的行动聚焦在以下威胁上：spoofing（仿冒）、tampering（篡改）、repudiation（抵赖）、information disclosure（信息泄露）、denial of service（拒绝服务）、elevation of privilege（权限提升）。**
> 7. **DREAD 方法论可用于计算一个定性的风险度量，帮助你排定"先缓解哪些威胁"的优先级。**
> 8. **在一个基于 API 的系统中，API 网关常常能为已识别的风险提供高层面的缓解。然而，随着系统变得更加分布式，你应当始终考虑各个服务的实现以及服务间通信。**

> [!question] 第 6 章自测（4 题）
> 1. STRIDE 六个字母分别对应什么威胁？各自的定义是什么？
> 2. payload injection 与 mass assignment 分别能在哪一层缓解？
> 3. rate limiting 与 load shedding 的区别是什么？四种限流算法各自的定义？
> 4. DREAD 的五个维度与计算公式是什么？为什么会有 DREAD-D？

### 第 7 章 API Authentication and Authorization（p167）

> [!abstract] 第 7 章主线
> **Authentication（认证）告诉我们 callee（调用方）是谁；Authorization（授权）告诉我们他们被允许做什么。**
> 本章路径：**认证（终端用户 token / 系统到系统 API Key）→ 为什么不能把 Key 与 User 混在一起 → [[OAuth 2]]（角色、授权服务器、JWT、grant 流程、scope）→ 授权强制实施 → **OIDC** → **SAML** 2.0**。
> 案例目标：**让 Attendee API 为 CFP 系统的外部使用做好准备。**

> [!note] 原书对 OAuth2 的定位
> **OAuth2 是一个基于令牌的授权框架（token-based authorization framework），自 2012 年起存在。它是 OAuth 的替代品（OAuth 仍存在，但只在极少地方被使用）。**
> **OAuth2 允许用户同意（consent）一个第三方应用可以代表他们访问其数据。用户给出的这个同意就是"授权"——他们在允许或拒绝该访问。**
> **OAuth2 免除了用户把凭据交给第三方的必要，这让用户对自己的数据拥有控制权。**

#### Authentication（p167）

- **定义**：**认证是验证一个身份的动作（the act of verifying an identity）。**
- **对用户而言**：**最传统的方法是用户以"用户名 + 密码"的形式出示其凭据。现在越来越常见的是让 MFA（Multi-Factor Authentication，多因素认证）成为标准登录流程的一部分。MFA 有助于提供更高的保证，确认用户就是他声称的那个人。**
- **对机器到机器认证而言**：**凭据可以是密钥（keys）或证书（certificates）的形式。**
- **通过验证所出示凭据的身份，我们就知道谁在试图与我们的系统通信。**

**落到 Attendee 服务（原书 p168）：**

- **Attendee API 包含 PII，例如姓名与电子邮件地址，用户期望这些信息被保护。**
- **为保护这些信息，第一步是对 API 的调用方进行质询（challenge）与识别。断言（asserting）这个身份被称为认证。**
- **一旦调用方被认证，Attendee API 就要确定该调用方被允许访问与检索什么——这类权限检查（entitlement checking）就是授权。**

> [!info] 建议复习原书图表：第 168 页 - 图 7-1（Securing our case study）
> **移动应用经由 API 网关连接并查询 Attendee API**；**另一条交互遵循类似路径，来自 CFP 系统，但 CFP 系统为第三方所有。**
> 核心结论：**本案例同时存在两类认证需求**：① **终端用户认证**（移动应用用户、CFP 系统里的演讲者）；② **系统到系统认证**（CFP 系统本身）。

##### End-User Authentication with Tokens（p169）

**基于 token 的认证流程：**

1. **移动应用代表参会者行事，检索并展示关于参会者的信息。**
2. **在基于令牌的认证中，用户输入其用户名与密码，它们被交换为一个 token（令牌）。**
3. **发出的 token 取决于实现，但在最简单的情况下它可能是一个不透明字符串（opaque string）。**
4. **该 token 在 REST 请求中作为 Authentication Bearer header 的一部分被发送。**
5. **Token 是敏感的，因此 REST 请求通过 HTTPS 发送以保护传输中的信息，这一点很重要。**
6. **一旦 token 作为请求的一部分被收到，它会被检查以确认该 token 的有效性。**

> [!info] 建议复习原书图表：第 169 页 - 图 7-2（Server-side token lookup verification process）
> 历史上典型的 token 查找过程：**token 被存放在数据库中**，服务端每次收到 token 都要查库验证。
> 核心结论：**服务端查库式 token 的两大缺点**——① 性能（每次都要查库）；② 后面会讲到的"用户必须把用户名密码交给第三方应用"。

**token 的关键属性：**

- **token 应当有一个有限的生命周期——例如一小时（an hour）——token 过期后，用户需要获取一个新的 token。**
- **token 的优势：像密码这样的长期凭据（long-lived credentials）不会为了访问资源的每个请求而在网络上传输。**

> [!warning] 易错点：token 方案的两个主要缺点（原书 p169 明确）
> 1. **用户必须把用户名与密码输入到那个"正在调用 API 以检索其数据"的应用中**（即第三方应用）。
> 2. **当一个 token 被放入存储时，每次查找该 token 以检查其有效性可能成为一个性能顾虑，并需要被缓解。**
>
> **更可取的做法是使用一种"具有完整性（integrity）并且可以在进程内被验证（validated in-process）"的 token。** ⇒ 这正是 **JWT** 的动机。

> [!warning] 关于 HTTP Basic（原书侧栏，p170）
> **可以使用 HTTP Basic 访问 API，然而，如果一个第三方应用请求代表你访问一个 API，那就意味着交出你的用户名与密码。**
> **我们建议你不要允许使用 HTTP Basic 来访问你的 API。**（规范见 RFC 7617。）

##### System-to-System Authentication（p170）

- **在某些情形中，交互不涉及终端用户，需要的是系统到系统通信。**
- **一种选择是使用 **API Key**，它不遵循任何特定标准。**

**API Key 的安全要求（原书 p170，务必记住具体数值）：**

| 要求 | 具体规定 |
|---|---|
| 生成方式 | **必须使用密码学安全的随机数生成器（cryptographically secure random number generator）生成** |
| 长度 | **不可猜测的长度（unguessable length）** |
| 典型长度 | **API key 通常是 32 个字符长的字符串（256 bits）** |
| 风险 | **如果 API key 可被猜测（短且确定性的），这就造成一个"客户端被黑"的漏洞** |

- **使用方式**：**要带着 API key 访问一个 API，你只需把 API key 加入一个请求头并把它发送到端点。**
  - 原书脚注 2：**请求头要么是自定义头（例如 `X-API-KEY: My_super_secret_API_Key`），要么是 authorization 头。**
- **识别能力**：**API key 与一个应用或项目关联，因此可以识别请求方。**
- **本质**：**使用 API key 与使用密码非常相似。**

> [!info] 建议复习原书图表：第 170–171 页 - 图 7-3（External CFP system calling Attendee API with an API key）
> 外部 CFP 系统用 API key 调用 Attendee API。
> 核心结论：**API key 只识别"哪个应用/项目"，不识别"哪个终端用户"**——这正是下一节问题的根源。

##### Why You Shouldn't Mix Keys and Users（p171）

> [!warning] 核心考点：API Key 无法断言"代表谁"
> **考虑这个场景：一位演讲者正在使用由第三方拥有的 CFP 系统，而 CFP 正在请求更新与该用户数据关联的电子邮件地址。**
> **仅仅因为 CFP 系统在使用一个 API key 并且可以被识别，并不意味着这个第三方系统就应当能够断言终端用户是谁、或它代表谁行事。这等于把整个系统的信任交到第三方手中。**
>
> **一种"解法"**：**CFP 系统同时也把用户的用户名与密码（用 HTTP Basic）连同 API key 一起传递，以让 Attendee 服务认证该用户。**
> **但正如我们已经警告过的，这意味着用户必须把他们用于 Attendee 服务的用户名与密码交给 CFP 系统，这是不可取的。**
>
> **理想场景**：**CFP 系统可以调用 Attendee 服务，但 CFP 系统代表用户执行的任何请求都不需要共享凭据，并且是在用户的明确批准下完成的。**
> **这个问题的解决方案，本质上就是使用 OAuth2。**

#### [[OAuth 2]]（p171）

> [!note] 核心考点：OAuth2 的四个角色（定义直接取自 OAuth2 规范，务必能默写）
> | 角色 | 定义（原书原文要点） |
> |---|---|
> | **Resource Owner（资源所有者）** | **能够授予对一个受保护资源的访问权限的实体。当资源所有者是一个人时，它被称作终端用户（end-user）。** |
> | **Authorization Server（授权服务器）** | **在成功认证资源所有者并获得授权之后，向客户端签发访问令牌的服务器。大多数身份提供方（identity provider），例如 Google 或 Auth0，都是 OAuth2 授权服务器。** |
> | **Client（客户端）** | **代表资源所有者、并在其授权之下发起受保护资源请求的应用。** |
> | **Resource Server（资源服务器）** | **托管受保护资源的服务器，能够使用访问令牌来接受并响应受保护资源请求。** |

##### Authorization Server Role with API Interactions（p172）

- **授权服务器有两个端点：**

| 端点 | 用途 |
|---|---|
| **Authorization endpoint（授权端点）** | **当资源所有者需要授权对受保护资源的访问时被使用** |
| **Token endpoint（令牌端点）** | **客户端用它来获取一个访问令牌（access token）** |

**谁可以是 resource server（原书的重要澄清）：**

- **如果 Attendee 服务被客户端直接调用，那么 Attendee 服务就是资源服务器，因为它托管着受保护的资源。**
- **然而，资源服务器不需要是一个单独的应用；它可以代表一个完整的系统。**
- **一种流行的模式是把 API 网关用作资源服务器**（图 7-4）：
  - **两个客户端——移动应用与 CFP 系统——经由一个 API 网关调用 Attendee 服务。**
  - **API 网关背后可能有多个服务，但对客户端而言，API 网关仍然是资源服务器，因为它托管着受保护的资源。**
  - **本例中的两个资源所有者是：使用移动应用的参会者（attendees），以及使用 CFP 系统的演讲者（speakers）。**

> [!info] 建议复习原书图表：第 172 页 - 图 7-4（API gateway as the resource server）
> 网关作为资源服务器，客户端只见网关。
> 核心结论：**资源服务器可以是"网关"这一整层，而不必是单个后端服务**——这让"在网关做 scope 校验"成为自然设计（见后文）。

##### **JWT** JSON Web Tokens（p173）

- **JWT 是一种 RFC 标准化的 token 格式，是 OAuth2 的事实标准 token。**
- **一个 JSON Web Token（也称作 JWT，发音 "jot"）由 claims（声明）组成，而这些 claims 拥有关联的值。**
- **JWT 使用标准进行结构化与编码，以确保 token 不可被修改（unmodifiable），并且还可以被加密。**
- **它们在"空间受限的环境（space constrained environments）中传输信息"时尤其有用，例如 HTTP Authorization headers。**

**示例 JWT（原书给出）：**

```json
{
    "iss": "http://mastering-api/",
    "sub": "18f913b1-7a9d-47e6-a062-5381d1e21ffa",
    "aud": "Attendee-Service",
    "exp": 1618146900,
    "nbf": 1618144200,
    "iat": 1618144200,
    "jti": "4d13ba71-54e4-4583-9458-562cbf0ba4e4"
}
```

**保留 claim（reserved claims）逐条释义（原书 p173–174，必背）：**

| Claim | 名称 | 含义（本例） |
|---|---|---|
| **iss** | **Issuer（签发者）** | **签发该 token 的权威机构。通常是一个身份提供方（例如 Google 或 Auth0）。** 本例：`http://mastering-api/` |
| **sub** | **Subject（主体）** | **用于识别 JWT 主体（principal）的唯一标识符。在代表用户行事的移动应用这一情形中，这将是 attendee（例如 Matthew Auburn）；如果是服务器到服务器连接，这可能是那个应用（例如 CFP System）。**<br>**subject 的值不遵循任何格式；如果你在定义 subject 应该是什么，你必须决定它应在你的系统内唯一，还是全局唯一（例如使用 UUID）。** |
| **aud** | **Audience（受众）** | **该 token 是发给谁的。** 本例：`Attendee-Service` |
| **exp** | **Expiration time（过期时间）** | **token 何时过期（本例中是签发后 45 分钟）。** |
| **nbf** | **Not before（生效时间）** | **在该时间之前不应使用该 token（本例中与签发时间相同）。** |
| **iat** | **Issued at（签发时间）** | **该 token 被签发的时间。** |
| **jti** | **JWT ID** | **该 JWT 的唯一标识符。** |

> [!note] 原书脚注 4（p173）
> **电子邮件或用户名通常不是一个好选择，因为用户会随时间修改它们。拥有一个一致的标识符更易于管理。**

> [!note] 其他可放入 token 的信息（原书侧栏，p174）
> **token 可以包含更多信息，例如用户的 preferred name、email、关于签发方的 claims，以及哪个应用请求了该 token。**
> **对高安全性 API 而言，常见做法是把"对授权服务器的认证方法"作为一个 claim，这可被用来检查资源所有者是否使用了 MFA 来认证自己。**

**两种编码机制：**

| 机制 | 特性 |
|---|---|
| **JWS（JSON Web Signatures）** | **为一个 JWT 提供完整性（integrity）。** **token 的内容对任何收到该 token 的人都是可见的；然而，这些 claims 被数字签名，这确保了如果 token 的内容被改动，该 token 立即失效。** |
| **JWE（JSON Web Encryption）** | **提供完整性，但同时被加密。这意味着 token 的内容无法被查看。** |

> [!tip] 术语约定
> **一般而言，当说 JWT 时，暗示的是"使用 JWS 的 JWT"；而"加密的 JWT（Encrypted JWT）"意味着"使用 JWE 的 JWT"。**

**JWS 的工作方式（最常用）：**

- **数字签名使用一个私钥（private key）执行。**
- **公钥（public key）被 token 的接收方用来验证该 token 是由特定签发方签署的。**
- **公钥可自由共享给任何需要验证 token 完整性的方。**

> [!warning] 易错点（原书侧栏，p175）
> **如果你使用 JWT with JWS，你不应当把机密数据放进 claim 的值里。JWS 为 claims 提供完整性；然而，任何拥有该 JWT 的人都能读取这些 claims。要确保 JWT 无法被读取，请使用 JWE。**

**为什么 JWT 适合做 access token（原书 p175）：**

- **JWT 是 token 格式的一个绝佳选择。API 服务消费 JWT，通过验证签名来验证它，而不需要在数据库中查找 token。**
- **由于该访问令牌将来自一个（很可能）在你掌控之下的授权服务器，你可以把你期望/要求的全部信息都加到你的 JWT 中。**

**收到 JWT 时要验证什么（原书 p175，必背清单）：**

1. **首先检查签名**，以确认**它是由预期方签发的，并且没有被修改或篡改**；
2. **然后验证 token 中的其他 claims**，例如**检查 token 是否尚未过期（`exp` claim）**，或**该 token 是否在其被允许使用之前就被使用（`nbf` claim）**；
3. **所有被签发的 token 都应当是短生命周期的（short-lived）；长期 token 一旦丢失或被盗就是一种风险。**

> [!note] 核心考点：token 生命周期的具体建议（原书引用 NIST）
> **NIST（National Institute of Standards and Technology）Digital Guidelines 指出：**
> > **"Long-lived assertions have a greater risk of being stolen or replayed; a short assertion lifetime mitigates this risk."**
> > （长期断言有更大的被盗或重放风险；较短的断言生命周期可缓解这一风险。）
>
> **关于"短生命周期"或"长生命周期"的 token 应当有效多久，并没有官方标准。**
> | 类型 | 典型建议时长 |
> |---|---|
> | **短生命周期 token** | **1 到 60 分钟之间** |
> | **长生命周期 token** | **1 年到 10 年** |
> **建议：让 token 的生命周期尽可能短。**

##### Terminology and Mechanisms of OAuth2 Grants（p175）

- **OAuth2 被设计为可扩展的。官方 OAuth2 规范于 2012 年发布，带有四种 grant；此后又有额外的 grant 与修改被批准，以扩展其使用。**
- **这之所以可能，是因为 OAuth2 呈现了一个抽象协议（abstract protocol）**，如图 7-5：

> [!info] 建议复习原书图表：第 175–176 页 - 图 7-5（Abstract protocol flow）
> 六步抽象流程：**A 客户端向资源所有者请求授权 → B 资源所有者批准/拒绝 → C 客户端向授权服务器请求访问令牌 → D 授权服务器签发访问令牌 → E 客户端带访问令牌向资源服务器请求资源 → F 资源服务器在令牌有效时返回资源**。
> 核心结论：**每一步都是隔离的，不需要前一步的信息**——这正是"为什么不同的场景会有不同的 grant"的根本原因：**它们各自有自己的实现，以确保这些步骤在该环境中是安全的。**

**抽象协议六步（原书逐条，务必记住）：**

| 步骤 | 内容 |
|---|---|
| **A** | **客户端向资源所有者请求授权。** |
| **B** | **资源所有者将批准或拒绝客户端对其资源的访问。** |
| **C** | **客户端就它已被授予的授权，向授权服务器请求一个访问令牌。** |
| **D** | **如果客户端已被资源所有者授权，授权服务器将签发一个访问令牌。** |
| **E** | **客户端向资源服务器（本例中即 API）发起对资源的请求。该请求将把访问令牌作为请求的一部分发送。** |
| **F** | **如果访问令牌有效，资源服务器将返回该资源。** |

> [!note] 关键解读（原书 p176）
> - **这个关于 OAuth2 grant 应如何工作的抽象协议，突显了"资源所有者对自己资源拥有控制权"。**
> - **客户端是在向资源所有者请求授权**——即"**我（这个应用）可以代表你访问你的资源吗？**"
> - **授权以何种方式给出并不重要。重要的是：资源所有者有机会批准或拒绝访问。**
> - **当从资源服务器请求资源（即调用 API）时，客户端如何获得访问令牌并不重要。只要请求包含一个有效的访问令牌，资源服务器就会发出资源。**

##### ADR Guideline: Should I Consider Using OAuth2?（表 7-1，p176）

| 组成 | 内容 |
|---|---|
| **Decision** | **是否应当使用 OAuth2，或者对于该运营环境，是否存在另一个更受偏好的认证与授权标准？** |
| **Discussion Points** | 当你开始使用 API 时，你有机会决定或影响它们的安全机制：<br>• **审视当前的安全需求，以及事情可能如何变化。例如：API 是仅在控制平面内使用，还是也在控制平面之外/可能与第三方一起使用？**<br>• **你被期望支持什么安全模型？是否有外部集成方要求你使用某种特定的安全模型？**<br>• **你是否需要支持多种认证与授权模型？如果你正打算从既有认证模型迁移到另一个，这一点很重要。** |
| **Recommendations** | **使用 OAuth2 将提供与其他 API 使用者的最大兼容性。它是一个有文档与客户端库来简化集成的行业标准。OAuth2 同时支持终端用户场景与系统到系统场景。** |

##### Authorization Code Grant（授权码模式，p177）

- **Authorization Code Grant（Auth Code Grant）是一个 OAuth2 grant 的实现；它是图 7-5 中抽象协议的一个实现。**
- **这是最广为人知的 grant**，**你很可能已经在不知情的情况下用过它。**
  - 原书脚注 5 的典型场景：**当你在使用 LinkedIn 时，LinkedIn 请求访问你的 GMail 联系人。LinkedIn 把你重定向到 Google，你登录你的 Google 账号。然后你会看到一条消息："LinkedIn would like to access your email contacts."（LinkedIn 希望访问你的邮件联系人。）在你接受之后，LinkedIn 就可以访问你的邮件了。**
- **典型用例**：**一个由服务器支撑的网站，且该服务器不对互联网公开（即它能够保护一个 secret）。**
- **术语**：**一个能够保护 secret 的客户端应用被称为 confidential client（机密客户端）。**

**流程（原书逐步，图 7-6）：**

| 步骤 | 内容 |
|---|---|
| **A** | **客户端应用把 Web 浏览器（图中 User Agent 即 Web 浏览器）引导到授权服务器。重定向到授权服务器时将包含客户端的标识（一个 client ID），并且作为重定向的一部分，它还带有正在使用哪个 grant（本例中 Authorization Code Grant 被称为 `code`）。** |
| **B** | **授权服务器要求资源所有者（终端用户）表明身份。授权服务器需要知道资源所有者是谁，因此资源所有者需要向授权服务器进行认证。授权服务器随后就能在资源所有者是否授予客户端应用授权时获得其同意（consent）。**（**Auth Code Grant 的步骤 A 与 B 全部是关于"授权请求"的；这在图 7-5 的抽象协议中被显示为单一步骤 (A)。**） |
| **C** | **假定授权被授予，一个授权码（authorization code）经由 User Agent 被传递给客户端应用。**（**此步骤对应抽象协议中"授权许可被返回"的步骤 B。**） |
| **D** | **客户端随后向授权服务器出示该授权码，请求一个访问令牌。授权服务器不能随便接受任何人的授权码。客户端应用必须通过使用一个"授权服务器与客户端应用都知晓的 secret"来向授权服务器认证自己。**（**在抽象协议中，这是步骤 C：授权许可被送到授权服务器以进行交换。**） |
| **E** | **如果客户端应用成功认证并出示了一个有效的授权码，它就被授予一个访问令牌。**（**此步骤与抽象协议中"访问令牌被签发"的步骤 D 对齐。**） |

> [!info] 建议复习原书图表：第 177–178 页 - 图 7-6（Authorization Code Grant）
> 展示授权码模式的完整流程（A–E）。
> 核心结论：**"授权码 + 客户端 secret"双重校验**——授权码经浏览器传递（可能被截获），但换 token 时必须再出示只有客户端与授权服务器知道的 secret，因此截获授权码者无法换到 token。

**为什么 SPA 不能直接用 Auth Code Grant（原书 p178）：**

- **这个方案工作得非常好，并且曾是 Web 应用的默认模型。**
- **然而，网站的世界已经演进，如今存在单页应用（SPA，Single Page Application）。**
- **SPA 网站是基于 JavaScript 的，运行在用户的浏览器中，这意味着源代码对用户完全可见。**
- **这也意味着一个 OAuth2 客户端 SPA 无法保护一个 secret，被称为 public client（公共客户端），因此按原样使用 Auth Code Grant 是不可能的。**

##### Authorization Code Grant (+ PKCE)（p178）

- **这就是你会使用 Authorization Code Grant + **PKCE** 的场景，它允许你为 SPA 应用使用 OAuth2。**
- **PKCE 代表 Proof Key for Code Exchange，被用于缓解拦截攻击（interception attacks）。**

**两个额外参数：**

| 参数 | 定义 |
|---|---|
| **code_verifier** | **由客户端生成的一个密码学随机字符串（cryptographically random string）** |
| **code_challenge** | **code_verifier 的哈希值（the hashed value of the code_verifier）** |

**机制：**

1. **当客户端应用向授权服务器发起请求时，它发送 `code_challenge`**（用于**授权请求**）；
2. **当请求访问令牌时，授权码与 `code_verifier` 一起被出示**（用于**访问令牌请求**）；
3. **授权服务器可以对 `code_verifier` 做哈希，以检查它是否与"用于发起该令牌请求"的 `code_challenge` 匹配。**
4. **这个扩展使该 grant 更安全，因为只有原始客户端才应当拥有 `code_verifier`；这防止了"授权码被拦截并被换成访问令牌"的攻击。**

**流程（图 7-7，原书逐步）：**

| 步骤 | 内容 |
|---|---|
| **A** | **发出授权请求，`code_verifier` 被送到授权服务器。图中 `t(code_verifier)` 表示从 code_verifier 到 code_challenge 的变换，`t_m` 是变换方法（如前所述，这是一个哈希）。** |
| **B** | **与 Authorization Code Grant 中一样，返回一个授权码。** |
| **C** | **客户端通过发送授权请求来请求访问令牌，该请求是授权码 + code_verifier。不发送客户端 secret，因为这是一个 public client。** |
| **D** | **访问令牌随后被签发给客户端应用。** |

> [!info] 建议复习原书图表：第 178–180 页 - 图 7-7 / 图 7-8（Authorization Code Grant + PKCE；以及应用于本案例）
> 图 7-8 展示外部 CFP 系统与移动应用请求访问令牌并用其访问 Attendee 服务的步骤，**并突出说明：使用 PKCE 并不会改变所采取的高层步骤或用户的旅程。**
> 核心结论：**PKCE 只在第一步（授权请求）多带一个 code_challenge，在换 token 时多带一个 code_verifier——用户旅程完全不变，但拦截攻击被阻断。**

> [!warning] 原书提醒（p180）
> **PKCE 必须被用于 public clients（公共客户端）。然而，你也可以把 PKCE 用于 confidential clients（机密客户端），作为额外的保护。**

**案例：Attendee API 的两个客户端（原书 p180 明确区分）**

| 客户端 | 类型 | 能否保护 secret | 使用哪个 grant |
|---|---|---|---|
| **External CFP system（外部 CFP 系统）** | **confidential client** | **可以维护一个 secret** | **Authorization Code Grant** |
| **Mobile application（移动应用）** | **public client** | **无法维护 secret** | **必须使用 Authorization Code Grant + PKCE** |

> [!note] 延伸（原书脚注 6，p181）
> **如果你希望进一步研究"为客户端应用获取访问令牌"增加更多安全性，参见 RFC 8705。该规范使用 Mutual TLS（双向 TLS）而不是 secret 字符串来获取访问令牌。**

##### Refresh Tokens（刷新令牌，p181）

- **签发短生命周期 token 是良好实践；然而，要求用户重新输入用户名与密码很快就会变成一种令人不快的体验（a jarring experience）。**
- **定义**：**refresh token（刷新令牌）是一个长期令牌，被客户端用来在前一个访问令牌过期时请求额外的访问令牌。**
- **获取时机**：**refresh token 是作为授权请求的一部分被请求的，这意味着终端用户不参与后续访问令牌的请求。**

> [!note] 核心考点：refresh token 的四条实践要点
> 1. **按照最新的安全最佳实践：检测到一个 refresh token 被使用两次，立即撤销（revoke）当前活跃的 refresh token。**
> 2. **refresh token 是一个额外的凭据，而且是长期的，因此重要的是它们必须被妥善保管且不泄露。**
> 3. **如果在任何时刻需要拒绝一个客户端的访问（包括资源所有者不希望该客户端继续访问其资源），该 refresh token 可以被撤销。下次客户端应用请求新的访问令牌（它们是短生命周期的）时，就会被拦住。**
> 4. **这确实意味着可能存在一个"客户端持有一个有效访问令牌但不应当拥有访问权限"的窗口——这就是为什么使用短生命周期 token 很重要。**

##### Client Credentials Grant（客户端凭证模式，p181）

- **Client Credentials Grant 的客户端是一个 confidential client，因为它需要维护一个 secret。**
- **由于这是用于机器到机器通信，连接是提前建立的，而访问权限（客户端被授权做什么）应当是预先安排好的（pre-arranged）。**

**流程（图 7-9，原书逐步）：**

| 步骤 | 内容 |
|---|---|
| **A** | **客户端应用向授权服务器认证并请求一个访问令牌。客户端还标识正在使用的 grant，即 `client_credentials`。** |
| **B** | **如果客户端应用成功认证，授权服务器返回一个访问令牌。** |

> [!note] 为什么没有额外步骤
> **没有额外步骤，因为没有资源所有者需要给予许可。客户端是代表它自己行事的，因此只需要标识它自己。**

**案例：CFP 系统用 Client Credentials Grant 访问 Attendee API（原书 p182）**

- **外部 CFP 系统每三个月（every three months）生成一份报告，显示有多少参会者进而提交了演讲并成为演讲者。**
- **这份报告的生成不是代表某个 attendee，而是为外部 CFP 系统本身发生的。**
- **客户端（外部 CFP 系统）被注册进授权服务器。**
  - 原书脚注 7：**一个客户端可以为多种 grant 类型注册；被叫方的 subject 会因使用的 grant 而不同。正如我们在 client credentials 中看到的，subject 是发起请求的客户端，而不是代表某个资源所有者。**
- **在 Attendee 服务中，该客户端被加入"可以访问该服务的客户端列表"，并被配置为能够读取参会者信息并查询哪些用户提交了演讲——这就是预先安排好的访问（the pre-arranged access）。**
- **当客户端想要访问 Attendee API 时，它会向授权服务器请求一个访问令牌，然后在调用 Attendee API 时使用该访问令牌。**

> [!warning] 原书提醒（p182）
> **refresh token 不与 Client Credentials Grant 一起使用；相反，客户端会请求一个新的访问令牌。**

##### Additional OAuth2 Grants（p182）

**其他已标准化的 grant（原书列举但不展开）：**

| Grant | 说明 |
|---|---|
| **Device Authorization Grant（设备授权模式）** | **用于输入能力受限或缺少浏览器的设备。这使它对 IoT 设备很有用**，例如**你的智能冰箱或一个 Raspberry Pi 项目** |
| **Implicit Grant（隐式模式）** | **曾常用于 SPA，但已被 Authorization Code Grant + PKCE 取代** |
| **Resource Owner Password Credentials Grant（资源所有者密码凭证模式）** | **历史上被用作从 HTTP Basic 过渡到让客户端应用起步使用 OAuth2 的垫脚石。建议不要使用此 grant。** |

##### ADR Guideline: Choosing Which OAuth2 Grants to Support（表 7-2，p183）

| 组成 | 内容 |
|---|---|
| **Decision** | **应当支持哪些 OAuth2 Grants？** |
| **Discussion Points** | **确定将与你的 API 交互的客户端类型：**<br>• **你是否需要支持 IoT 设备以及 Device Authorization Grant？**<br>• **你是否有只支持 Implicit Grant 的、较老的 SPA 客户端？**<br>• **你是否应当 outright（直接）禁止使用 Resource Owner Password Credential Grant？**<br>**如果你已经有一个用于认证与授权的安全模型，你是否应当迁移到 OAuth2？**<br>• **哪个 grant 最能代表你的交互模型？**<br>• **这些客户端能否迁移到该 grant？如果它们在你的掌控之下，或者你只有少量第三方，那么开始让第三方迁移会显著更容易。**<br>• **是否所有新接入的客户端都应使用新的 OAuth2 Grant？** |
| **Recommendations** | • **我们推荐你使用 OAuth2，并且只使用你需要的 grant，在需要时再增加。**<br>• **如果你已有一个可用的安全模型，并且有许多付费客户，强制他们迁移到 OAuth2 可能并不可行。**<br>• **然而，你可能需要演进你的安全架构以使用 OAuth2，从而变得更标准化**——因为这**也可能是第三方提出的要求，这样他们就不必为你的安全模型构建定制的交互**。<br>• **从 Client Credentials Grant 起步，往往是把一个 API 系统引入 OAuth2 的最简单方式。** |

> [!tip] 落地建议
> 原书给出的**渐进路径**：**先 Client Credentials（机器到机器，最简单）→ 再 Authorization Code (+PKCE)（有终端用户）**。

##### OAuth2 Scopes（p183）

- **Scope 是 OAuth2 中的一种重要机制，实际上被用于"限制一个代表用户行事的客户端"的访问。**
- **当用户首次认证时，终端用户会收到一个同意屏幕（consent screen），它会说明客户端正在请求访问什么。** 例如：**"Application would like to read appointments in your calendar"（应用希望读取你日历中的约会）** 与 **"Application would like to book meetings in your calendar"（应用希望在你的日历中预订会议）**。
- **终端用户处于控制地位，并且可以限制客户端能代表他们执行哪些动作。**

**案例：为 Attendee API 应用 scope（原书三级递进，务必理解这个设计过程）**

**第 0 级：端点清单**

| API | 端点 |
|---|---|
| **Attendee API** | `GET /attendees`（获取参会者列表）<br>`GET /attendees/{attendee_id}`（获取某参会者详情）<br>`POST /attendees`（注册新参会者）<br>`PUT /attendees/{attendee_id}`（更新参会者信息） |
| **Legacy Conference API** | `GET /conferences`（获取会议列表）<br>`POST /conferences`（创建新会议） |

**第 1 级：按 API 分离（粗粒度）**

> 外部 CFP 应用只需要访问 Attendee API，**作为资源所有者你不希望外部 CFP 访问会议信息。应当有一种分离，使你能把外部 CFP 系统只授权到 Attendee API。**

| API | HTTP Method – endpoint – scope |
|---|---|
| Attendee API | `GET – /attendees – Attendee`<br>`GET – /attendees/{attendee_id} – Attendee`<br>`POST – /attendees – Attendee`<br>`PUT – /attendees/{attendee_id} – Attendee` |
| Legacy Conference API | `GET – /conferences – Conference`<br>`POST – /conferences – Conference` |

**第 2 级：进一步区分读与写**

| HTTP Method – endpoint – scope |
|---|
| `GET – /attendees – AttendeeRead` |
| `GET – /attendees/{attendee_id} – AttendeeRead` |
| `POST – /attendees – AttendeeAccount` |
| `PUT – /attendees{attendee_id} – AttendeeAccount` |

> [!warning] 原书笔误标注
> 第 2 级表格中 `PUT – /attendees{attendee_id}` **缺少斜杠**（第 1 级写作 `PUT – /attendees/{attendee_id}`）。此处按原文保留并标注。

> [!note] scope 的三条实践要点（原书 p184）
> 1. **scope 没有定义好的标准（no defined standard）**，**然而它们通常被用作一个 API 内的粗粒度分离（coarse-grained separation）。**
> 2. **scope 必须对终端用户有意义**，因为**他们将需要同意（consent）其使用**。
> 3. **一旦资源所有者授予了对某资源的授权，该信息需要被资源服务器用来强制执行这一点。**

**在 JWT 中携带 scope：**

- **当使用 JWT 格式的访问令牌时，通常会向 JWT 添加一个 claim**，例如：**`"scope": "AttendeeRead AttendeeAccount"`**（原书脚注 8：**这可能是一个数组——以逗号分隔，或者像本例那样以空格分隔**）。
- **这将包含所有已被授权的 scope 的列表。**
- **scope 对 OAuth2 而言不是强制性的（not mandatory），但它非常有用，是你应当考虑的粗粒度授权手段。**

#### Authorization Enforcement（p185）

> [!abstract] 为什么授权必须被强制实施
> **授权需要被强制实施，因为这是 API 安全的根本。**
> **OWASP API Security Top 10 中列出的两个最常见的授权安全问题是：**

| 问题 | 定义 |
|---|---|
| **BOLA（Broken Object Level Authorization，失效的对象级授权）** | **当一个用户能够请求一个他们本不应有访问权限的对象的信息时**，**这通常是通过篡改一个资源 ID 而被发现的** |
| **Broken Function Level Authorization（失效的功能级授权）** | **当用户能够执行他们未被授权执行的任务时**，例如**以一个普通用户身份执行一个仅管理员可执行的端点** |

- **授权通常基于某种形式的 entitlements（权限/权益）。这普遍通过 RBAC（Role Based Access Control，基于角色的访问控制）来强制实施。**
  - **尽管具体的权限选择只是一个细节，某种访问控制应当存在，并且重要的是每个端点在履行请求之前都要有一次授权检查。**
- **Scope 对 API 网关很有用：可用于强制实施 scope 授权，并在客户端不具备访问某 API 的正确 scope 时拒绝请求。**

> [!warning] 核心考点：scope ≠ 用户对数据的全部访问权（原书 p185，配合图 7-10）
> **当你带着 OAuth2 看授权时，必须记住：scope 用于指定"资源所有者就客户端可执行动作的范围所声明的内容"。**
> **这并不意味着客户端就应当有权访问全部终端用户数据。**
>
> **对 Attendee 服务而言，可能存在不同的可能动作**，例如**管理参会者的管理员权限（admin rights）**与**对参会者的只读权限（view-only rights）**。
> **一个参会者可能只有读取参会者简介描述的权限；然而，一个客户端可能请求"读取参会者信息并管理参会者"的权限。**
> **用户可以授予客户端代表他们执行这些任务的访问权限；然而，该用户自己可能并没有该访问权限。**
>
> ⇒ **这种授权的重叠（overlap of authorization）在图 7-10 中被突出显示。**

> [!info] 建议复习原书图表：第 185–186 页 - 图 7-10（Venn of authorization）
> 用韦恩图展示"用户自己的权限"与"客户端被授予的 scope"两个集合的重叠关系。
> 核心结论：**最终有效权限 = 用户自身权限 ∩ 客户端被授予的 scope**。只校验 scope 而不校验用户自身权限，就是 BOLA 的成因。

#### Introducing **OIDC**（p186）

**问题**：**OAuth2 为客户端提供了一种使用认证与授权来访问 API 的机制。一个常见需求是客户端需要知道资源所有者的身份。**
**考虑外部 CFP 系统：它需要存储关于演讲者的数据，但 OAuth2 的 grant 并没有提供获取终端用户身份的方式。**

**OIDC 的定位与机制：**

| 要点 | 内容 |
|---|---|
| **目的** | **OpenID Connect（OIDC）提供一个身份层（identity layer）** |
| **与 OAuth2 的关系** | **该层构建在 OAuth2 之上，方式是让 OAuth2 授权服务器实现额外的功能。所需的功能把 OAuth2 授权服务器同时变成一个 OpenID provider（OpenID 提供方）。** |
| **如何请求身份** | **客户端现在可以通过使用一个名为 `openid` 的特殊 scope 来请求关于用户的信息。该 scope 与访问令牌所需的任何 scope 一起被请求。** |
| **返回什么** | **使用 `openid` scope 会为客户端提供一个 ID token，它是一个包含关于用户的 claims 的 JWT。** |

**ID token 的信息量：**

- **仅使用 `openid` scope 时返回的 ID token 包含关于用户的非常有限的信息。**
- **唯一标识用户的 claim 是 subject claim**，**它是用户的一个唯一 ID 且必须永不改变（通常这是一个 UUID）**。
- **仅有关于用户的一个唯一 ID 通常对客户端来说不够。这就是为什么 OIDC 规定了可以添加到请求中的额外 scope，以在 ID token 中获取信息：**

| Scope | 提供的信息 |
|---|---|
| **profile** | **name, family_name, given_name, middle_name, nickname, preferred_username, profile, picture, website, gender, birthdate, zoneinfo, locale, updated_at** |
| **email** | **email 与 email_verified** |
| **address** | **address** |
| **phone** | **phone_number 与 phone_number_verified** |

**OIDC 的三种 flow（原书 p187）：**

> **OIDC 声明了三种 flow：Authorization Code Flow、Implicit Flow 与 Hybrid Flow。**
> **OIDC 规范把"获取一个 ID token 的步骤"称为 "flows"。**
> **推荐使用 Authorization Code Flow——理由与 Authorization Code Grant (+ PKCE) 相同——它更安全。**

> [!warning] 高频考点：OAuth2 与 OIDC 不是一回事
> **许多人认为 OAuth2 与 OIDC 是同一个东西，并且会说用 OIDC 来访问 API。**
> **现实是它们并不相同；它们是两个不同的东西。OIDC 有它自己的角色——向客户端提供用户身份；然而，它并不提供对 API 的访问。**
> **如果 OIDC 是你需要的，那么你应当确信你的身份提供方支持它。不要试图构建你自己的身份层。**

> [!warning] 高频考点：绝不要用 ID token 替代 access token
> **绝不要用 ID token 替代 access token。这是非常危险的做法，因为 ID token 并不是为此目的而设计的。**
> **它们是长期 token，其目的是向客户端提供关于用户的信息。它们不是用来访问资源的。**

> [!note] 另一个区别
> **这些 scope（profile/email/address/phone）是在 ID token 的语境中使用的——你不会在你的访问令牌中看到这些 scope**（如第 183 页 "OAuth2 Scopes" 所示）。

#### **SAML** 2.0（p187）

- **在企业环境中，使用 SAML 2.0 很常见，通常就简称 SAML。**
- **定义**：**SAML（Security Assertion Markup Language，安全断言标记语言）是一个传输断言（assertions）的开放标准。**
- **常见用途**：**它常用于单点登录（single sign on），被传输的断言是用户身份。**
- **为什么在企业中流行**：**SAML 在企业世界中很流行，因为它被用于允许员工登录外部应用。**
- **与 API 的关系**：**SAML 在其原始形态下并不适合被 API 使用。**
- **但存在一个 OAuth2 扩展**：**《Security Assertion Markup Language (SAML) 2.0 Profile for OAuth 2.0 Client Authentication and Authorization Grants》。**
  - **该扩展允许一个客户端使用 SAML 请求一个访问令牌，前提是授权服务器已实现该功能。**
  - **如果 SAML 是你迁移到 OAuth2 过程中需要用到的一部分，你应当了解这一点。**

#### 第 7 章 Summary（p188）

> [!note] 核心考点：第 7 章 6 条 takeaways
> 1. **认证确立资源所有者的身份，在 API 中这要么是一个终端用户，要么是一个执行系统到系统通信的应用。**
> 2. **OAuth2 是保护 API 的事实标准，并且常把 JWT 用作 bearer header 的一部分。JWT 令牌常被编码与签名，以确保它们不会被篡改（tamper free）。**
> 3. **不同的 OAuth2 grant 支持不同的场景。最常见的是 Authorization Code Grant + PKCE 与 Client Credentials Grant。**
> 4. **Refresh token 有助于平滑"不断要求用户输入用户名与密码"这一终端用户体验问题。**
> 5. **OAuth2 scope 有助于提供粗粒度授权，并允许终端用户配置一个客户端的访问权限。**
> 6. **当客户端需要关于终端用户的信息时使用 OIDC。OIDC 提供关于已认证用户的基本信息，并可选择提供额外的详细信息。**

> [!question] 第 7 章自测（5 题）
> 1. OAuth2 的四个角色分别是什么？resource server 可以是一个网关吗？
> 2. JWT 的 7 个保留 claim 分别是什么含义？JWS 与 JWE 的区别？短生命周期 token 的建议时长？
> 3. 为什么 SPA 必须用 PKCE？code_challenge 与 code_verifier 的关系是什么？
> 4. 为什么"仅凭 API key"不能断言终端用户身份？OAuth2 如何解决这个问题？
> 5. 为什么不能用 ID token 当 access token？scope 与用户自身权限的关系是什么？

---

## Part IV 演化式架构（Evolutionary Architecture with APIs）

> [!abstract] Part IV 主线
> 前三部分解决的是「如何设计、保护、运维一个已经存在的 API」，而**真实系统几乎必然会持续演化**——客户需求变化、基础设施老化（硬件报废）、框架升级、第三方服务变更。本部分回答一个更本质的问题：**如何用 API 作为杠杆，把遗留单体逐步、可控地演化成 API 驱动的服务化架构，并最终迁移到云平台**。
> 演进链条：**第 8 章（用 API 重构应用：内聚/耦合/信息隐藏 → 目标 → 适应度函数 → 模块化/接缝 → 绞杀者等模式 → 识别痛点）→ 第 9 章（用 API 基础设施做云迁移：6R 策略 → 网关做位置透明 → N/S 与 E/W 界限模糊 → 分区架构走向零信任 → 服务网格 + NetworkPolicy 微隔离）→ 第 10 章（回看案例、康威定律、决策类型、未来技术、如何持续学习）**。
> 一句话：**API 是系统里天然的边界、抽象与（被封装的）入口，因此它是架构师做演化时最有力的杠杆。**

#### Part IV 开篇（Part IV 分隔页，无书页页码；PDF 第 227 页，位于 p188 与 p191 之间）

原书 Part IV 的导语原文要点（不编号，属分隔页）：

- 本部分探索如何**使用 API 演化一个系统或一系列系统的架构**。
- 包含两方面：① 把遗留应用演化成 API 驱动的、面向服务的架构；② 使用 API 基础设施演化或 **replatform**（重新平台化）一个系统，以便有效部署到云环境。
- 第 8 章：探索把单体应用重新设计成 API 驱动架构。
- 第 9 章：学习如何用 API 基础设施把现有系统演化到云平台。
- 第 10 章：总结全书关键教训，并给出继续演化案例研究与提升 API 架构学习能力的方式。

> [!note] Part IV 与前三部分的定位差异
> Part I–III 讨论的是「**架构静止时**如何把事情做对」（设计、测试、网关、网格、发布、安全）；Part IV 讨论的是「**架构必须动起来时**如何不出事」。第 8 章明确说：全书案例研究里你其实**已经在不知不觉中应用了第 8 章的技能**（抽 Attendee、加网关、加网格、加特性开关……），第 8 章只是把这些做法背后的原理显式化。

---

### 第 8 章 Redesigning Applications to API-Driven Architectures（把应用重新设计为 API 驱动架构）（p191）

> [!abstract] 第 8 章主线
> 变更软件是困难的，若软件具备三个特征则更难：**大量用户、设计上固有的复杂性、与多个其他系统紧密集成**——而这三者恰恰是「被广泛采用、满足用户需求、成为组织关键流程一部分」的系统的必然结果。多数「遗留」系统还是以一种**随意（ad hoc）方式**演化出来的，大量临时变通、快速修复、捷径被固化进了系统设计。
> 本章主线：**为什么需要变更 → 用 API 提高内聚（抽象） → 用 API 明确领域边界、降低耦合 → 信息隐藏 → 先想清楚终态架构选项（单体/SOA/微服务/函数） → 管理演化过程（目标 → 适应度函数 → 模块化 → 接缝 → 变更杠杆点 → 持续交付与验证） → 演化的架构模式（绞杀者无花果 / 门面与适配器 / API 千层糕） → 识别痛点与机会（升级维护问题 / 性能问题 / 打破高度耦合的依赖）**。

#### 8.1 Why Use APIs to Evolve a System?（为什么用 API 演化系统）（p192）

**核心论断**：作为架构师，API 能帮你演化系统。**API 可以是一个模块或组件的边界（boundary），这使 API 成为确保系统「高内聚、松耦合」时天然的杠杆点（natural point of leverage）。**

> [!note] 演化是常态，不是例外
> 原书引用 *Building Evolutionary Architectures*（O'Reilly）的定义：**演化式架构支持跨多个维度的、有引导的、增量的变更**。无论你是否打算正式采纳该定义，现实是**几乎每个成功的系统都必须随时间演化**，以：
> - 满足新的用户需求；
> - 响应不断变化的环境（市场条件）；
> - 承受基础设施变化（例如硬件故障与报废）；
> - 承受底层应用框架变化；
> - 承受第三方服务变化。
>
> 「一个企业或组织不根据客户反馈或市场变化调整其产品」是罕见的；「一个长期运行的系统不受基础设施/框架/第三方影响」也是不寻常的。

**为什么「变更」本身这么难**：三个放大因素 + 历史包袱。

| 放大因素 | 为什么它是「成功」的副产品 |
|---|---|
| 大量用户 | 系统被良好采用、满足用户需求 |
| 设计上固有的复杂性 | 系统成为组织工作流的关键部分，功能必然增长 |
| 与多个其他系统紧密集成 | 成功系统必然要对接上下游 |

> [!warning] 易错点：不要把「遗留」等同于「设计糟糕」
> 原文强调多数遗留系统是以 **ad hoc（随意）方式**演化的，大量 **temporary workarounds / quick fixes / shortcuts** 变成了系统设计的嵌入式部分。这意味着**痛点往往不是某个人写错了，而是无数次合理妥协的累积**——所以第 8 章末尾强调「识别并编目问题组件」而不是「骂前人」。

#### 8.2 Creating Useful Abstractions: Increasing Cohesion（创建有用的抽象：提高内聚）（p192）

**定义**：**内聚（cohesion）** 指系统内部各元素「彼此归属」的程度（the degree to which the elements inside a system belong together）。

**实现高内聚的 API 与系统，会让 provider 与 consumer 双方都更容易演化**：

| 角色 | 高内聚带来的演化自由 |
|---|---|
| **Provider（提供方）** | 可以修改服务**内部**：改算法、为性能重构代码、更换数据存储——**只需要避免以破坏向后兼容的方式修改外部接口** |
| **Consumer（消费方）** | 可以更自信地修改与伸缩自己的服务，因为集成点清晰易懂 |

> [!tip] 「汽车 vs 航天飞机」抽象层级类比（本章最值得记的类比）
> - 开**汽车**：你交互的是仪表盘、踏板、方向盘。
> - 开**航天飞机**：控制面板里有更多细粒度的仪表、操纵杆和按钮。
>
> 航天飞机的控制「对内聚于手头任务」而言是合适的，但**它提供的控制层级与复杂度，在设计一辆汽车时并不合适**。
> **API 设计同理**：人们很容易设计出「航天飞机控制面板」级别的 API——尤其是在以「future-proofing（面向未来）」为名的时候——而实际上你的底层业务服务只相当于「开汽车」。
> **考点**：抽象层级要与业务复杂度匹配；过度细粒度的控制面不是「更未来化」，而是「更难用、更难演化」。

> [!abstract] 旁注：Aim for APIs with High Cohesion（追求高内聚的 API）
> - 高内聚 API 更容易被架构师**理解、建立心智模型、进行推理**。
> - 高内聚 API **不违反「最小惊讶原则」（principle of least surprise）**。
> - 高内聚 API 能成为系统内**聚焦的变更点**：一系列相关变更可能只需修改**一个** API；而低内聚系统中，修改一个系统可能需要修改**一系列** API。
> - 结论：**始终追求并向高内聚系统演化**。

> [!warning] 反例：不要造「utils API」
> 假设在案例研究中创建一个 **“utils” API**，暴露一组可跨所有 conference 实体使用的便利函数。这极易导致：改了 Attendee API 背后的代码，**还需要同步改另一个 utility API**。
> 除非你是这些 API 的原作者，或拥有非常好的文档与测试，否则**很容易漏掉这一点，使系统留下不一致或不兼容的行为**。
> **考点**：`utils` / `common` / `misc` 这类跨领域 API 是内聚的反模式，是「耦合的藏身之处」。

> [!note] 内聚不是单一维度（原文列出 7 种内聚类型）
> 虽然内聚常被当成可在一维上度量，架构师应意识到有若干种内聚。原文举例说「系统可以以多种方式耦合（coupled）」并列出：
> 1. **Functional cohesion**（功能内聚）
> 2. **Sequential cohesion**（顺序内聚）
> 3. **Communicational cohesion**（通信内聚）
> 4. **Procedural cohesion**（过程内聚）
> 5. **Temporal cohesion**（时间内聚）
> 6. **Logical cohesion**（逻辑内聚）
> 7. **Coincidental cohesion**（偶然内聚）
>
> 深入可读 Joseph Ingeno 的 *Software Architect's Handbook*（Packt Publishing）。
>
> > [!warning] 原书表述瑕疵：此句主语是「cohesion（内聚）」，却写成了 "systems can be **coupled** in a number of ways"（系统可以以多种方式**耦合**）——按上下文应为 "**cohesive**"。属原书笔误，复习时以「内聚的多种类型」理解。
>
> **考点**：从「功能内聚」（最强）到「偶然内聚」（最弱）是一个谱系；越靠后越应被重构掉。

#### 8.3 Clarifying Domain Boundaries: Promoting Loose Coupling（明确领域边界：促进松耦合）（p194）

**松耦合系统有两个性质**：

1. 组件之间**弱关联（weakly associated，关系可打破）**：一个组件的变化**不影响**另一个组件的功能或性能。
2. 系统的每个组件对其他独立组件的**定义知之甚少或一无所知**。

由此可得：松耦合系统中的组件**可被提供相同服务的替代实现替换**，并且**较少受限于同一平台、语言、操作系统或构建环境**。

| 角色 | 松耦合 API 的收益 |
|---|---|
| **Provider** | 最大化服务在整个组织内的采用度——既易集成，又支持易变更 |
| **Consumer** | 更容易替换组件（**甚至可能在运行时**替换）、更易测试、降低管理依赖的成本 |

> [!abstract] 旁注：Loose Coupling Enables Easier Mocking and Virtualizing When Testing
> - 按松耦合设计的 API，在做**集成测试与端到端测试**时通常**容易得多地被 mock 或虚拟化**：provider 实现可被轻松替换。
> - 测试 consumer 时，可把 provider API 实现换成**返回所需响应的简单 stub 或虚拟服务**。
> - 相比之下，**高度耦合的 API 往往根本无法 mock 或 stub**——你只能把 API provider 作为测试集的一部分跑起来，或尝试使用轻量级/嵌入式版本。
>
> **考点（与第 2 章呼应）**：这正好解释了第 2 章「契约测试 + WireMock/Testcontainers」为何可行——**可测试性是松耦合的直接结果，而不是额外努力**。

#### 8.4 Case Study: Establishing Attendee Domain Boundaries（案例：确立 Attendee 领域边界）（p194）

**反事实推演**：假设 Attendee 服务与底层数据存储**高度耦合**，并且**以底层数据 schema 的格式暴露数据**。那么作为 provider，当你想换掉 datastore 时，只有两条路：

| 选项 | 做法 | 代价 |
|---|---|---|
| **A. 适配（adapt）** | 实现一个新系统，在旧格式与新格式之间适配所有创建/检索的数据 | 需要**复杂且易错的转换代码** |
| **B. 改外部 API** | 修改外部 API，并让**所有 consumer 跟着改** | **不要低估**对一个被广泛采用的服务做这件事的难度 |

> [!tip] 结论
> 正确做法是**在 API 边界上就切断与 datastore schema 的耦合**：API 应暴露**业务/领域导向**的模型，而不是存储模型。这样换库只是 provider 内部实现变更（见 8.2 的 provider 演化自由）。

#### 8.5 The Power of Information Hiding（信息隐藏的力量）（p195）

**定义**：当你把 API 设计为**既高内聚又松耦合**时，你就获得了**信息隐藏（information hiding）**原则的收益——即**把「最可能变化的实现决策」隔离出去（segregation of implementation decisions that are most likely to change）**。

**机制**：提供一个**稳定的接口**，保护系统其余部分免受底层（可变的）实现改动的影响。

**落到 API 上**：信息隐藏 = **阻止 provider 的某些方面被 consumer 访问到**的能力。实现手段：

- **只使用业务/领域聚焦的 API 端点**；
- **不泄露内部抽象**；
- **不泄露实现相关的数据模型或 schema**。

> [!warning] 信息隐藏 vs 8.4 案例的关系
> 8.4 的「把 datastore schema 直接暴露出去」正是**违反信息隐藏**的典型。二者是同一件事的正反两面：**领域边界（8.3）+ 信息隐藏（8.5）共同保证了「换实现不动契约」**。

#### 8.6 End State Architecture Options（终态架构选项）（p195）

> [!abstract] 为什么要先想终态
> 演化与重新设计单体应用/API 时，**你必须清楚自己希望系统在这些变更后能做什么**。否则《爱丽丝梦游仙境》里这段著名对话就会成真：
> > “Would you tell me, please, which way I ought to go from here?” “That depends a good deal on where you want to get to,” said the Cat. “I don't much care where—” said Alice. “Then it doesn't matter which way you go,” said the Cat. “—so long as I get SOMEWHERE,” Alice added as an explanation.
>
> **考点**：**没有目标 → 迁移变成开放式（open-ended）→ 消耗资源却不产生价值、并打击士气**（这一后果在 8.7.1 与第 8 章 Summary 中被再次强调）。

##### 8.6.1 Monolith（单体）（p195）

- 近几年单体架构风格**名声不好**，但这主要是因为「monolith」一词已变成 **“big ball of mud（大泥球）”**的同义词。
- **真实定义**：单体只是**全部由一块组成、作为单进程自包含应用运行**的软件系统。
- **单体架构本身没有根本性错误**。对很多系统——尤其是 **PoC 应用**，或**正在寻找产品市场契合点（product market fit）**期间创建的系统——这种风格能让你**在项目初期跑得最快**，因为**只有一个东西可看、可推理、可改动**。

> [!warning] 单体里做 API 的真实挑战
> 在单体应用中实现 API 时，**更容易意外创建出高度耦合的设计**——而这**只有在你未来做修改时才会显现出来**。
> 缓解：遵循最佳实践，如 **领域驱动设计（DDD）**，以及可能采用**六边形架构（hexagonal architecture）**，会在后期带来回报。

##### 8.6.2 Service-Oriented Architecture（SOA，面向服务架构）（p196）

- **定义**：一种软件设计风格，服务由应用或服务**通过网络通信**提供给其他组件。
- **「经典 SOA」名声不好的原因**：早期 SOA 使用了**重量级技术**（**SOAP、WSDL、XML**）以及**厂商驱动的中间件**（**ESB**、消息队列）；并且**聚焦网络、使用「smart pipes（智能管道）」通信**，把**业务逻辑放进了中间件**。
- **演化到 SOA 是有益的，但要小心**：避免使用**促进高耦合或低内聚**的框架/厂商中间件。

> [!warning] SOA 最重要的一条禁令（高频考点）
> **永远不要在 API 网关或企业服务总线（ESB）里添加业务逻辑。**（这与第 3 章「网关不要退化成 ESB」的陷阱完全一致。）

**SOA 最大挑战**：把**服务的规模与所有权做“正确”**——即在以下三者间取得良好平衡：

1. API 的内聚性；
2. 组织内**清晰的代码所有权**；
3. 拥有很多服务所带来的**设计期与运行期成本**。

##### 8.6.3 Microservices（微服务）（p196）

- **定义**：微服务是 **SOA 的最新实现**——软件由**通过良好定义的 API 通信的小型独立服务**组成。
- **与经典 SOA 的区别**：使用 **“smart endpoints and dumb pipes（智能端点 + 哑管道）”**，避免使用**会与你的服务高度耦合的重量级中间件**。
- **核心演化原则**：创建**松耦合、高内聚、API 驱动**的服务。
- **推荐技术**：微服务 API 理想上应使用**鼓励松耦合的轻量级技术**——本书已探索过的 **REST、[[gRPC]]**，以及轻量级事件驱动/消息技术如 **AMQP、STOMP、WebSockets**。

> [!tip] 微服务与 SOA 的「最大挑战相同」
> 与经典 SOA 一样，用微服务架构设计 API 时最大挑战仍是**把 API 与底层服务的边界（及内聚性）做对**。
> **强烈建议先做 DDD 的**：**context mapping（上下文映射）**与 **event storming（事件风暴）**——在构建或演化到微服务**之前**做，会极大回报你未来的努力。

##### 8.6.4 Functions（函数/函数即服务）（p197）

- 虽然「函数是微服务的下一轮演化」这一最初承诺**并未完全实现**，但该架构在各类组织中**有很好的采用度**。
- **适用场景**：如果你有**高度事件驱动的系统**，这是一个有用的目标态。例子：
  - **基于市场的交易系统**：对新闻与市场事件高度反应；
  - **图像处理系统**：有一套标准化的转换流水线要应用、有报告要生成。
- **最大挑战**：通常与**把耦合做对**有关。

> [!warning] 函数架构的典型陷阱
> 太容易设计出**过于简单**的函数/服务，以至于**必须把很多个编排在一起**才能提供任何业务价值。此时这些服务及其 API 往往会**变得高度耦合**。
> **在「可复用性」与「可维护性」之间的平衡很难**，因此**不要在未认识到「你和团队可能需要时间适应」的前提下选择这种架构风格**。

##### 8.6.5 终态架构选项对比表（自测用）

| 选项 | 书页 | 本质 | 主要优点 | 主要风险 / 挑战 | API 设计含义 |
|---|---|---|---|---|---|
| **Monolith** | p195 | 单进程自包含应用 | 初期最快；只有一个东西可看/推理/改 | 易**意外产生高耦合**，且**未来才暴露** | 需用 DDD / 六边形架构预防耦合 |
| **SOA（经典）** | p196 | 服务经网络通信 | 服务化复用 | 重量级（SOAP/WSDL/XML）、ESB/MQ 厂商中间件、**业务逻辑进中间件**、smart pipes | **禁止**在网关/ESB 写业务逻辑；平衡规模与所有权 |
| **Microservices** | p196 | SOA 的最新实现；小型独立服务 + 良定义 API | smart endpoints + dumb pipes；松耦合高内聚 | **边界与内聚做对很难** | 先做 DDD 的 context mapping / event storming；用 REST/gRPC/AMQP/STOMP/WebSockets |
| **Functions** | p197 | 高度事件驱动的函数 | 对事件驱动系统（交易、图像处理）很合适 | 函数过小 → 需大量编排 → **反而高度耦合**；可复用性 vs 可维护性难平衡 | 团队需时间适应；警惕过度拆分 |

> [!question] 8.6 自测（3 题）
> 1. 为什么原书说「单体本身没有根本性错误」？它真正的问题是什么？
> 2. 「smart endpoints and dumb pipes」是微服务相对于经典 SOA 的哪个改进？经典 SOA 被诟病的重量级技术有哪些？
> 3. 函数式架构为什么会「反而变得更耦合」？它适合的场景是什么？

#### 8.7 Managing the Evolutionary Process（管理演化过程）（p197）

> [!abstract] 前提
> **演化一个系统必须是一项被有意识管理的活动（a consciously managed activity）。** 下面是在对 API 做变更时需要盯住的东西。

##### 8.7.1 Determine Your Goals（确定你的目标）（p197）

- 在尝试演化系统之前，**必须清楚变更背后的动机**。
- 目标应被**编目（catalogued）**，并与团队和组织**清晰沟通**。
- **在变更过程早期识别错误的假设与目标，比到了开始写代码时才发现的代价更低。**

**目标大体分两类**：

| 类别 | 别名 | 定义 | 典型驱动者 | 侧重点 |
|---|---|---|---|---|
| **Functional（功能性）演化目标** | — | 特性或功能变更请求 | **终端用户或业务干系人** | 可能需要重构，但重点是**写更多代码 / 集成更多系统** |
| **Cross-functional（跨功能）目标** | **非功能目标（nonfunctional）** | 聚焦 **“ilities”**：可维护性、可伸缩性、可靠性等 | 可维护性：**技术领导团队**；可伸缩性：**业务干系人**（预测用量增长）；可靠性：减少失效数量与影响 | 重点是**重构既有系统**或**引入新的平台/基础设施组件** |

> [!note] 三类「ility」的驱动者对照（易考）
> - **Maintainability（可维护性）**：技术领导想减少工程师理解/修复/变更系统所花的时间。
> - **Scalability（可伸缩性）**：业务干系人预测用量增长或需求上升。
> - **Reliability（可靠性）**：减少系统内失效的数量与影响。

**引出下一节**：设定跨功能需求很有道理，但「我们如何为想要做的变更设定清晰目标？又如何知道我们成功了？」——这就是**适应度函数（fitness functions）**的作用。

##### 8.7.2 Using Fitness Functions（使用适应度函数）（p198）

**动机**：想要一个**不会迅速变成遗留系统**的架构，需要**主动的（active）决策**来防止随时间退化。

**定义**：定义**适应度函数**是一种机制，提供**对构成系统的架构与代码产物的持续审问（constant interrogation）**。

> [!tip] 类比（务必记住）
> 把一个 fitness function 想成**架构的某种单元/集成测试**——它**以可量化的度量来评估架构的 “ilities”**。
> 并且：**fitness function 被纳入构建流水线（build pipeline）**，从而为系统目标提供**持续的保证（constant assurance）**。

**Table 8-1. Categories of fitness functions（适应度函数类别，p198）**——原书引自 Thoughtworks 关于 fitness functions 的博客：

| 类别 | 原书要点（精简重排） |
|---|---|
| **Code Quality（代码质量）** | 很多团队某种程度上**已经具备**：执行测试可在发布到生产前度量代码质量。还值得考虑**额外度量**，例如确保**循环复杂度（cyclic complexity）最小化**。 |
| **Resiliency（韧性）** | 初始测试：把系统部署到**预生产环境**，灌入**样本（或合成）流量**，观察**错误率低于某阈值**。可用 **API 网关或服务网格向系统注入故障**，以测试对特定场景的韧性与可用性。 |
| **Observability（可观测性）** | 确保服务**符合（且不回退）**可观测平台所要求的度量类型，并发布这些度量。第 5 章「Important Metrics for APIs」（p140）给出的那组 API 度量，就可被一个**持续的 fitness function 度量并强制**。 |
| **Performance（性能）** | 性能测试**常被当成事后想法**；但如果能设定**延迟与吞吐目标**，这些**可以在构建流水线中被度量**。最难的部分往往是**拿到类生产数据**来让性能测试有意义（详见 p206「Performance Issues」）。 |
| **Compliance（合规）** | 非常**业务/组织特定**，取决于什么是必须监控的。可包括**审计或数据要求**，用于持续提供「业务按预期运行」的证据。 |
| **Security（安全）** | 方面很多（见第 6、7 章）。一个可能的 fitness function：**分析项目依赖库**，检查**已知漏洞**。另一个：**对代码库跑自动化扫描**，确保不存在 **OWASP 风格**的漏洞。 |
| **Operability（可运维性）** | 很多应用被构建、投产、然后开始演化，用户上来之后问题才开始。决定**运维平台的最低要求集合**是保证「工厂持续运转」的关键。**从评估监控与告警是否到位开始**。 |

> [!abstract] 旁注：为 fitness function 写 ADR
> 原书建议：**为「你想引入的 fitness functions」创建 ADR 是一个很好的起点**。因为**要立刻实现上表全部内容可能很棘手**。
>
> > [!note] 不可逆决策不是坏事
> > 有些决策**难以逆转**，重要的是**尽可能识别出这类决策**。
> > **一个不可逆的决策本身不是坏事；但「未经仔细思考的不可逆决策」是坏事。**
> > **ADR 的价值**：回答常见的 “What were they thinking…?” 式疑问，并**共享历史上下文**。
> > **通过 ADR 与公开讨论集体做出的决策，会带来具有长久生命力的架构。**
> >
> > **考点**：这与第 10 章「Type 1 / Type 2 决策」直接呼应——选网关/服务网格这类 API 使能技术**非常像 Type 1 决策**。

> [!warning] 易错点：fitness function ≠ 一次性审计报告
> 关键词是 **constant（持续）** 与 **纳入 build pipeline**。如果只是「季度做一次架构评审」，那不是 fitness function。

##### 8.7.3 Decomposing a System into Modules（把系统分解为模块）（p199）

**问题场景**：你是否曾在被（自己或他人）骂成「单体」的代码库上工作过？一位作者曾工作在**四百万行、有 24 年技术债（据 SonarQube）**的代码库上。其代码结构**从许多不同类随意（ad hoc）地连接**，在应用内造成**高度的、不受控的耦合**。重构应用任何一部分都困难——**常常修一个 bug 会造出其他意外的 bug**。

> [!tip] 关键归因（高频考点）
> **这些问题都不是由于系统的「单体性质」造成的，而是由于缺乏代码组织与设计（a lack of code organization and design）。**
> 换句话说：**「单体」不是病，「没有模块边界」才是病。**

**解法：用模块（modules）拆分软件应用**。设计模块化组件有助于：

- 定义**清晰的边界**；
- 基于**功能内聚**做**逻辑分组**；
- 模块旨在形成**定义良好的边界以隐藏实现细节（hide implementation details）**。

> [!note] 「模块」的粒度选择
> 在哪里设定模块的定义可能是个复杂问题。在 Java 这类语言中，可选：**method、class、package、module**。
> 每一种构造都允许**不同程度的信息隐藏**，并与面向对象的封装构造相重叠。
> **本章的讨论约定**：把 module 视为**比方法和单个类更大尺度的**一种架构分区（architectural partitioning）。

**Sam Newman 的建议（原文引用）**——出自 *Monolith to Microservices*（O'Reilly）：

> Personally, I adopt the approach of **exposing as little as possible** from a module (or microservice) boundary. **Once something becomes part of a module interface, it's hard to walk that back. But if you hide it now, you can always decide to share it later.**
>
> （就我个人而言，我采取的做法是：从模块（或微服务）边界**尽可能少地暴露**。一旦某个东西成了模块接口的一部分，就**很难收回**；但如果你现在把它藏起来，你**随时可以以后再决定共享它**。）

> [!info] 建议复习原书图表：第 200 页 - 图 8-1
> **图 8-1. Proposal for module breakdown in the conference case study（会议系统案例的模块拆分建议）**
> **核心结论**：在案例研究里引入三个模块层——**controller（暴露 RESTful 端点，由承载应用的 web server 暴露）→ service（controller 背后的业务逻辑所在，向 controller 暴露清晰接口）→ DAO（service 背后的数据访问对象所在，向 service 暴露清晰接口）**。**模块分层很常见，而达到「模块之间清晰的单向依赖」是模块化的一次良好应用。**

**模块化的收益**：

1. 有了清晰分离后，**每个模块都能采用隔离测试该模块主体的策略**。
2. 另一优势：**开发者能够在一个模块内推理与测试**。

**作者实战案例**：最近一个项目中，一位作者为与数据库交互创建了 **DAO 模式**作为应用的一个模块；**一个接口**向应用其他模块暴露其功能，使与该模块的交互清晰。后来做了一个决定：把业务逻辑拆成三个模块，这些模块**把 DAO 当作库来用**，进而拆分为独立服务——**一次「单体优先（monolith first）」的演化**。三个新模块干净地分离成了各自的服务。**设计良好的模块使独立演化与演化决策成为可能。**

> [!tip] C4 与模块的关系
> **用 C4 图表达软件是在组件（component）层面定义系统内组件关系的轻量方法**。导论中首次讨论的**组件图（component diagram）**，提供了**审查关系**的机制，并**有助于定义模块化结构**。
>
> **收尾建议**：在应用内定义模块是很好的设计步骤，但实现模块化的方式有很多。**应使用语言级支持来帮助强制模块**，并**在团队内就哪种方式最适合你们的技术栈达成一致**。

##### 8.7.4 Creating APIs as "Seams" for Extension（把 API 创建为可扩展的「接缝」）（p201）

**来源**：**“seams（接缝）”**概念最早由 **Michael Feathers 2004 年的 *Working Effectively with Legacy Code*（Pearson）**提出。

**定义**：一个 seam 是**功能被缝合在一起的点**——可被视为**一个「考察主体（subject under consideration）」与另一个交互的点**。

> [!note] 术语：subject under consideration
> 原书脚注 3：**在此上下文中，“subject under consideration” 是一个类或一组类。**

**实现手段**：通常通过**依赖注入（dependency injection）**等技术实现——**注入协作者（collaborator）并针对接口执行，从而实现可替换性（substitutability）**。

**为什么可替换性重要**：它使得**无需运行整个系统就能有效测试**（例如使用 mock 或 test doubles）。

> [!warning] 设计不良时的后果
> 如果应用当初**没有良好的设计**，那么 **seam 的定义可能会很复杂**，并**难以理解其全部行为范围**。在处理遗留代码时，这会**使代码难以拆解和重构成更模块化的方式**。

**Nicolas Carlo 的「拆解遗留代码接缝」配方（recipe，5 步）**——前提是**测试尚不存在**：

1. **Identify change points（识别变更点 / seams）**
2. **Break dependencies（打破依赖）**
3. **Write the tests（写测试）**
4. **Make your changes（做你的变更）**
5. **Refactor（重构）**

> [!tip] 从 seam 升级为跨服务 API 的判据
> 设计变更时，考虑**为两个（或更多）协作者如何连接而创建一个 API 设计**。
> **如果该 seam 的定义有可能被「考察主体」之外使用，那么一个 interservice API（服务间 API）会是很棒的选择。**
> 例：如果这个 seam 是代码库中许多不同部分都存在的相似执行，且目标是**把一个服务拆成更小的、基于服务的架构**，那么这就是**定义跨服务复用**的机会。

##### 8.7.5 Identifying Change Leverage Points within a System（识别系统内的变更杠杆点）（p202）

- 有时架构师或开发者**很容易识别「变更杠杆点（change leverage points）」**——即那些**明显适合重构与变更、以使系统在某方面“更好”（更高性能、更可扩展、更安全）**的代码与服务。
- 如果你从业超过几年，你一定遇到过：代码库中**某个特别棘手的部分**，或**一个不断变化、churn（翻搅）不断的模块**——而且**这两个问题常常是相关的**——你会想花时间好好解决它。
- **但这些杠杆点并不总是明显的**，尤其是当你**接手（inherited）了一个代码库或系统**时。

**工具与书目**：

| 目的 | 推荐 |
|---|---|
| 理解你的代码与应用 | Adam Tornhill 的 ***Your Code as a Crime Scene***（Pragmatic Bookshelf） |
| 定位代码库中**不断变化的部分** | **版本控制系统的 churn detection（churn 检测）工具** |
| 分析代码库/服务的**软件复杂度** | **软件复杂度度量工具**，在**每次构建流水线运行时**分析 |

##### 8.7.6 Continuous Delivery and Verification（持续交付与验证）（p202）

- 第 5 章已回顾**自动化部署与发布松耦合系统**的重要性。
- **随着我们部署得更多，持续验证系统的需求，对于实现演化式架构是关键的（critical）。**

> [!note] 与第 5 章的接口
> 本节极短（仅 2 句），本质是**把第 5 章的结论接到第 8 章**：**没有持续交付与自动化验证，演化式架构就只是纸面想法**——因为你无法安全地、频繁地做小步变更。

#### 8.8 Architectural Patterns for Evolving Systems with APIs（用 API 演化系统的架构模式）（p202）

> [!abstract] 前提
> API 为「把系统演化到现代架构」以及「引入新特性与变更」提供了**强大的抽象**。如第 3、4 章所见，**网关与基于服务网格的构造允许借助网关进行操作性的迁移（operational migration）**。
> **在做演化变更时，演化期内的主要考量是：降低演化的风险，并尽快最大化收益。**

##### 8.8.1 Strangler Fig（绞杀者无花果 / 绞杀者模式）（p203）

**自然现象来源**：strangler fig 是众多热带无花果属植物的一种，它**环绕着一棵既有的树生长**。虽然绞杀者无花果常常**窒息并胜过其宿主**，但也有证据表明**被绞杀者无花果包裹的树更可能在热带风暴中存活**，说明这种关系**在某种程度上可以是互利（mutualistic）的**。

> [!tip] 隐喻（务必记）
> 这**正是演化式架构的目标**——**支撑一个正在变化的系统，其结果可能是把先前存在的东西完全移除**。
> 实现方式：**在旧机制仍然在位的同时，引入应用的新组件**。目标是**逐步迁移到新的、基于 API 的做法**。

**两种实施模型**：

| 模型 | 机制 | 适用 | 局限 |
|---|---|---|---|
| **① 特性开关（feature flag）** | 见 p126「Case Study: Feature Flagging」：用 feature flag 决定是查询遗留服务，还是调用新的基于 API 的服务 | **适用于那些先前作为进程内（in-process）交互存在的 seams**，用来把新 API 引入一个服务 | **如果已经有很多 consumer 在进程外与该服务交互**，那么期望所有 consumer 都实现并控制一个 feature flag 是**不现实的** |
| **② 代理/网关前置（facade via proxy）** | 用**代理或网关**前置 API 交互，把请求路由到**遗留实现**或**新实现** | consumer 越多、越不可控时越适用 | 见下方陷阱 |

> [!info] 建议复习原书图表：第 203 页 - 图 8-2
> **图 8-2. Conference application container diagram for attendees and feature flags（attendees 与特性开关的会议应用容器图）**
> **核心结论**：用 C4 容器图展示「同一份 attendees 功能存在 legacy 实现与 new API 实现两个容器，由 feature flag 决定走哪条路径」——这是**绞杀者在「进程内 seam」场景下的形态**。

**② 网关前置型（facade using a proxy）的语义**：这是**一种使用代理的门面（facade）**——**API consumer 使用同一个 API，并且不知道背后正在发生从一个服务到另一个服务的迁移**。

> [!warning] 绞杀者模式的四个陷阱（高频考点）
> 1. **后台管理绞杀者模式可能很棘手（tricky）**。
> 2. **引入的新组件可能成为单点故障或瓶颈**，**除非对此加以缓解**（呼应第 3 章网关 failure management）。
> 3. **代理不应承担业务逻辑**，否则**在迁移结束时会难以移除**（呼应 8.6.2「禁止在网关/ESB 写业务逻辑」）。
> 4. **遗留进程与现代进程并行运行是一个挑战**，需要**确保两个服务之间的数据一致性（data coherency）**。
>
> 更多应对指导见 *Monolith to Microservices*。

##### 8.8.2 Facade and Adapter（门面与适配器）（p204）

- **门面（facade）与适配器（adapter）**都是**众所周知的模式**，可协助迁移到现代服务。
- **绞杀者无花果模式是一种门面**：它**拦截 API 调用，并隐藏幕后的复杂性**。

**Adapter 的典型场景（老旧协议转换）**：

- 常见情形存在于**已经在使用某种 API 形式的大规模分布式应用**中：也许**服务间通信是基于 SOAP-RPC 或另一种 vintage（老式）协议**驱动的。
- **适配器可以通过引入一个组件，把给定的 SOAP 请求转换为新的 RESTful API 调用**，从而帮助演化架构。
- **但协议重写（protocol rewriting）要正确实现是有挑战性的。**

> [!warning] 适配器使用的红线
> 此处要小心，**避免降低内聚或引入耦合**。

**Adapter 不只用于遗留场景**：第 1 章探讨了 **[[gRPC]]** 作为**东西向通信**流行且有效的技术。使用 **grpc-gateway 项目**，可以**呈现一个 RESTful JSON 端点，并在后台把它转换为 gRPC 表示**。

**Facade 与 Adapter 的区别（对比表）**：

| 维度 | Facade（门面） | Adapter（适配器） |
|---|---|---|
| 共同点 | **都是「挡在路上」（get in the way）的中间组件** | 同左 |
| 复杂度 | **通常比 adapter 简单** | 更复杂 |
| 职责 | **传统 API 网关只是路由 API 请求** | **负责转换成目标应用能理解的表示（representation）** |
| 耦合影响 | 低 | **更高**（要做转换，就必须理解双方模型） |

> [!warning] 最关键的一条判据（必考）
> **如果一个 API 网关从「门面模式」越界到了「适配器模式」，耦合会立刻上升。一定要问自己：你是否还在用正确的组件来做这件事！**
>
> （原文："If an API gateway steps over the line from acting as a facade pattern to the adapter pattern, the coupling immediately increases. Be sure to ask if you are still using the right component for the task!"）

##### 8.8.3 API Layer Cake（API 千层糕 / 分层 API）（p205）

**来源**：企业语境中被大量谈论的一种 API 迁移模式，叫 **“Layered APIs”** 或 **“API Layer Cake”**，它建立在传统企业单体应用中常见的**「关注点分离（separation of concerns）」分层模式**之上。

**2000 年代的背景实践**：在 Java 或 .NET 企业应用中，把应用功能实现在一系列**分层 tier**中被认为是最佳实践，例如 **presentation（表现）、application（应用）、domain（领域）、datastore（数据存储）** 各层。

**核心思想**：每个进入应用的用户请求**依次向下流经、再向上流回每一层/tier**。

**权衡（trade-off）**：该模式允许**对每层特有的功能进行抽象与复用**，但代价是——**一个端到端的功能切片往往要修改很多层**，即：**每层内部的内聚，是以「层与层之间为提供一个业务功能单元而高度耦合」为代价换来的**。

**现代 API 版本**：见于 **Gartner 的 Pace-Layered Application Strategy（节奏分层应用策略）**。每个 API 或微服务层换了新名字：

| 传统分层 | Gartner Pace-Layered 对应 |
|---|---|
| **Presentation（表现层）** | **Systems of Engagement（SoE，交互系统）** |
| **Application（应用层）** | **Systems of Differentiation（SoD，差异化系统）** |
| **Datastore（数据存储层）** | **Systems of Record（SoR，记录系统）** |

> [!warning] 原书的明确结论：**一般建议避免使用此模式**
> 随时间推移，该模式**名声变差**，尤其是实现了它的遗留系统**越来越难以演化**。它会**鼓励架构师与开发者走捷径**，例如：
> 1. **在多个层之间复制功能**，以避免调用额外的一层；
> 2. **绕过层**处理请求，例如**表现层直接与数据存储层通信**。
>
> **我们一般建议避免使用这个模式。**（原文："We generally recommend avoiding the use of this pattern."）

##### 8.8.4 三种演化模式对比（自测表）

| 模式 | 书页 | 一句话 | 适用 | 主要风险 |
|---|---|---|---|---|
| **Strangler Fig** | p203 | 新旧并存、逐步切换、最终移除旧的 | 遗留单体 → API 服务；有进程内 seam（用 feature flag）或有大量外部 consumer（用网关前置） | 新组件成 SPoF/瓶颈；代理里长业务逻辑导致难拆除；**新旧并存的数据一致性** |
| **Facade** | p204 | 中间层只做**路由**，consumer 用的是同一 API、不知情 | 最简单的迁移面 | 少 |
| **Adapter** | p204 | 中间层**做表示/协议转换**（SOAP→REST、REST/JSON→gRPC） | 异构协议、老式协议（SOAP-RPC） | **耦合立刻上升**；协议重写难正确；可能降低内聚 |
| **API Layer Cake** | p205 | 按 SoE/SoD/SoR 分层 | — | **原书明确建议避免**；易导致跨层复制与跨层绕过 |

> [!question] 8.8 自测（4 题）
> 1. 特性开关式绞杀者与网关前置式绞杀者，各自的适用前提与不适用场景是什么？
> 2. 绞杀者模式有哪四个陷阱？其中哪一条与第 3 章「网关不要变成 ESB」是同一条禁令？
> 3. Facade 与 Adapter 的核心区别是什么？「网关越界」的判据原文怎么说的？
> 4. 为什么原书**建议避免** API Layer Cake / Pace-Layered？

#### 8.9 Identifying Pain Points and Opportunities（识别痛点与机会）（p205）

> [!abstract] 心态前提
> 人们常常**倾向于回避**系统或代码库中**名声不好**的部分——无论是因为代码质量差、复杂度高，还是只是频繁故障。**有些痛点在你遇到严重停机之前并不总是明显的。**
> 但——**never let a good crisis go to waste（不要浪费一次好的危机）**：**识别并编目（cataloguing）系统内有问题的组件**，能帮助跟踪并改进已知问题。

##### 8.9.1 Upgrade and Maintenance Issues（升级与维护问题）（p205）

**做法**：识别**升级与已报告 bug 出现在整体系统中的位置**，可以帮助创建一个 **“hit list（打击清单）”**。

**需要留意的问题信号（watch list）**：

- **某个特定子系统的变更失败百分比很高（High change fail percentage）**
- **针对某系统提出的支持问题（support issues）数量很大**
- **系统或代码库某个特定部分有大量 churn（大量翻搅/反复改动）**
- **高复杂度**（通过**静态分析与圈复杂度 cyclomatic complexity** 识别）
- **当被问到「某个必需变更的难易程度」时，开发团队给出的信心水平很低**

> [!tip] 处置建议
> 考虑**加入代码质量度量（code quality metrics）**，因为这可以提供**对潜在底层问题的粗略指引**。
> 一个**维护问题或子系统问题**，可能是**引入一个 API 抽象、把功能抽出来、并用绞杀者模式推动改进**的好机会。
> 它也可能是一个**代码异味（code smell）**，说明**良好的编码原则没有被遵循**。
> **预告**：第 9 章还会考虑「在向新基础设施上的 API 架构迁移时，我们如何对待应用」。

##### 8.9.2 Performance Issues（性能问题）（p206）

- **SLA（服务级别协议）是极好的上界（upper bound）**，用来**跟踪和监控性能表现**。
- 第 5 章已回顾**有助于发出 API 服务问题信号的监控与度量**。
- **现实是：许多应用并没有内建针对「问题引入」的主动防护（proactive protections）。**

> [!warning] 「第一次听说性能问题是来自客户」= 已经处于劣势
> 如果团队**第一次听说性能问题**是来自**直接的客户反馈**，或来自**生产监控**（例如**某个边缘系统已经耗尽了用户请求-响应延迟预算**），那么团队在**应对这个问题时立刻就处于劣势**。

**性能问题的性质**：性能问题**可以是架构性的**——例如，**你是否有一个服务在调用位于不同区域（region）或跨互联网的服务？**

**正确做法（四步）**：

1. **对现有系统做一次测量（Take a measurement）**；
2. **就「性能可以在哪里改进」建立一个假设（hypothesis）**；
3. **然后测试并验证（test and verify）**；
4. **重要的是把系统当作一个整体来考虑**，而不是**试图孤立地优化某个特定组件**。

**自动化**：**把测量过程自动化**，可以让你**把性能测量作为构建过程的一部分引入**（呼应 8.7.2 Table 8-1 中 Performance 类 fitness function 的「最难的是拿到类生产数据」）。

##### 8.9.3 Breaking Dependencies: Highly Coupled APIs（打破依赖：高度耦合的 API）（p206）

**前提**：走向分布式架构**只有在架构的各部分能够独立演化时才会带来回报**。

> [!warning] 需要特别留意的反模式
> **系统不同部分之间「发布的同步协调（synchronized coordination of releases）」。**
> **这是「API 可能高度耦合」的一个信号**，而**打破它可能是一个进一步复用、减少发布摩擦（release friction）的机会。**

**被忽视的关键技能：有效地处理遗留代码（working effectively with legacy code）**

- 这门技能在培训课程和团队中**经常被忽视**。开发者常常**不确定如何引入那些有助于打破依赖的变更**。
- **如果一个服务主要是遗留的，那么「处理遗留代码」是一项必须培养的关键技能。**
- **在代码库复杂区域做 coding katas（编程套路练习）或结对编程（pair programming）**，有助于**在团队内推广理解**。
- **Sandro Mancuso 在 YouTube 上有一个很好的视频**，本书几位作者都用它来理解处理遗留代码的实用方法。

**两个打破依赖的具体技术**：

| 技术 | 出处 | 做法 | 适用 |
|---|---|---|---|
| **Sprout（发芽/抽芽）** | Michael Feathers 2004 年的 ***Working Effectively with Legacy Code*** | 很难对「当初不是为测试而构建」的代码做单元测试。**Sprout 的做法是：在别处创建新功能，对它做测试，然后把它加到一个遗留方法中**——这个遗留方法被称为**插入点（insertion point）** | 新增功能可以独立实现时 |
| **Wrap（包裹）** | 同上 | **用与旧方法同名、同签名的方式创建一个新方法**。**把旧方法改名，并从新方法中调用它**，在调用遗留方法**之前**加入任何额外逻辑 | 需要在既有调用点前后插入逻辑时 |

> [!note] 两个技术的本质
> 二者都是「**在不改动（或最小改动）遗留代码的前提下，为新逻辑创造可测试、可替换的接缝**」——与 8.7.4 的 seam 概念一脉相承。

#### 8.10 Summary（第 8 章小结）（p207）

> [!abstract] 本章四条结论（原文 Summary 精简重排）
> 1. **API 常常在系统内提供天然的抽象或「接缝」，支持服务的分解，以及支持逐步变更的门面（facades）。因此，在演化一个系统时，它们是架构师工具箱中一股强大的力量。**
> 2. **用 API 演化系统时要理解的关键概念包括耦合（coupling）与内聚（cohesion）。带着这些普适的架构概念去设计与构建系统，会让系统的演化、测试与部署更容易、更安全。**
> 3. **演化系统时，你应当始终对自己的当前目标与约束保持清晰。若没有清晰地确立并共享这些，迁移可能变成开放式的（open-ended），一边消耗资源却不产生什么价值，还可能影响士气。**
> 4. **成熟的模式——例如绞杀者无花果（strangler fig）——可以提高演化一个系统的速度与安全性，并避免重复造轮子。**
>
> **下一章承接**：下一章在本章焦点之上，**把演化式架构的范围扩展到「迁移到云基础设施」**。

> [!question] 第 8 章自测（6 题）
> 1. 为什么「大量用户 / 高复杂性 / 紧密集成」这三个让变更变难的特征，恰恰是系统成功的必然结果？
> 2. 「汽车 vs 航天飞机」类比说明了 API 抽象层级的什么原则？`utils` API 为什么是反例？
> 3. 松耦合的两个性质是什么？它如何**直接决定**了可 mock / 可虚拟化（呼应第 2 章）？
> 4. 四种终态架构（Monolith / SOA / Microservices / Functions）各自的最大挑战分别是什么？
> 5. Fitness function 是什么？Table 8-1 的七个类别分别是什么？为什么说它是「架构的单元测试」？
> 6. Facade 与 Adapter 的区别是什么？为什么原书建议避免 API Layer Cake？

---

### 第 9 章 Using API Infrastructure to Evolve Toward Cloud Platforms（用 API 基础设施向云平台演化）（p209）

> [!abstract] 第 9 章主线
> 第 8 章讲的是**架构层面**如何演化；本章讲**同样重要但节奏不同**的另一件事：**底层基础设施、平台与硬件**。它们往往按自己的节奏演化——硬件故障、公司与技术被合并或收购、组织级 IT 策略要求基础设施升级。但也**有时是 API 项目本身驱动基础设施变更**，尤其与**现代化（modernization）和向更「云化」（software-defined，软件定义）的基础设施迁移**有关。
> 本章主线：**案例（把 Attendee 服务迁云）→ 选迁移策略（AWS 六 R）→ 逐条套用到案例 → API 管理的角色 → N/S 与 E/W 界限模糊 → 从边缘开始向内推进 → 跨网络路由 → 从分区架构走向零信任（分区四区 → 零信任八原则 → 服务网格在零信任中的角色 → 用 NetworkPolicy 增强服务网格 → 微隔离）**。
> 一句话：**API 网关提供「位置透明（location transparency）」，让你能先把服务部署到云上、再把流量逐步从既有服务切过去，而对 consumer 影响有限甚至没有。**

#### 9.0 章首引入（p209）

原书要点：

- 上一章概述了演化 API 及其支撑服务时可用的架构方法；**同样值得考虑的是底层基础设施、平台与硬件**。
- 基础设施常按自身节奏变化：硬件损坏、公司与技术被合并或收购、组织级 IT 策略要求升级。
- **但有时是 API 项目驱动基础设施变更**，特别是与现代化和迁往更「云化/软件定义」基础设施相关时。
- 本章在前面几章的架构基础之上，探索如何**使用 API 基础设施（API 网关、服务网格、开发者门户）在迁往基于云的环境时演化一个系统**。
- 你将学会区分 **“lift and shift（直接搬迁）”**、**“replatform（重新平台化）”** 与 **“refactor or re-architecture（重构或重新架构）”**，并**掌握在具体上下文下判断哪种最合适**的技能。
- 配套案例将展示**既有 API 网关与 Attendee 服务如何迁移到云**。
- **API 网关的使用可以为「被服务的服务与 API」提供位置透明**，这使得：**把服务部署到云上 → 流量从既有服务逐步切到新服务 → 对 consumer 影响有限（或没有）**。
- 还将探索**新兴的迁移选项**：**使用服务网格的多位置/多集群（multilocation/cluster）功能**把服务迁到云。

#### 9.1 Case Study: Moving the Attendee Service to the Cloud（案例：把 Attendee 服务迁到云）（p210）

**背景与动机**：

- 案例研究的下一步演化聚焦**把 Attendee 服务迁到某云厂商的基础设施**。
- **主要动机**：会议系统所有者希望**最终摆脱运营自有数据中心的负担**。
- 最终这将涉及把**所有新服务、单体应用、中间件（如 API 网关）以及数据存储**都迁到云。
- **为什么先迁 Attendee 服务**：① 它是**最新的组件**；② 它也是**接收流量最多的服务之一**。

> [!info] 建议复习原书图表：第 210 页 - 图 9-1
> **图 9-1. C4 model showing the extracted Attendee service（展示已抽取出的 Attendee 服务的 C4 模型）**
> **核心结论**：已被抽取出来的 Attendee 服务**运行在会议系统主应用上下文之外**（独立进程/独立部署单元）——这是迁移的**前提**：先有独立服务，才谈得上单独迁云。

> [!note] 承接关系
> 本章会展示**把该服务及支撑基础设施迁到云的多种做法**。在深入具体机制之前，先探索**在决定迁移策略之前应考虑的选项**。

#### 9.2 Choosing a Cloud Migration Strategy（选择云迁移策略）（p211）

**来源脉络**：

- 建立在 **Gartner 2010 年文章** *“Migrating Applications to the Cloud: Rehost, Refactor, Revise, Rebuild, or Replace?”* 之上；
- **AWS 在 2016 年发表了一篇博客**，提出云迁移的 **“six Rs（六个 R）”**（原书脚注 1：见 “6 Strategies for Migrating Applications to the Cloud”）。
- 如果你被指派去评估或领导现有架构与系统向云迁移，这些文章是**很好的起点**。

> [!tip] 为什么 API 在迁移决策中必须被特别对待
> 因为 **API 往往是最贴近用户的、由业务驱动的组件**，并且**是绝大多数请求的关键入口点**。因此在决定迁移方式时，**应特别关注 API**。

**六个 R 构成一个从「什么都不做」一直到「完全重建或退役」的光谱**：

1. **Retain or Revisit**（保留或重新审视）
2. **Rehost**（重新托管）
3. **Replatform**（重新平台化）
4. **Repurchase**（重新采购）
5. **Refactor/Re-architect**（重构/重新架构）
6. **Retire**（退役）

##### 9.2.1 Retain or Revisit（保留或重新审视）（p211）

- 即 **“do nothing (for now)”**（暂时什么都不做）策略。
- 虽然人们很容易轻视这种做法，但**许多架构师（包括本书作者）会建议你「pick your battles（选择你要打的仗）」**——**有时迁移某个 API 这场仗并不值得你付出的努力**。
- 当然，该决策**应基于合理的业务与技术评估**；并且你应当**在内部与外部（如适用）沟通「不采取行动」这个决定**。

> [!tip] ADR 在这里的作用
> **这正是 ADR 大放异彩的地方**——它提供**决策的书面轨迹（paper trail）与理由（rationale）**，供未来参考。

> [!abstract] 旁注：Communicating Change and Deprecations（沟通变更与废弃）（p212）
> - 对当前 API 或系统的业务与技术评估，**可能让你决定「当前不演化该系统」**。
> - 但即使如此，**仍然必须沟通「必须采取行动的任何已知日期」**。例如：
>   - 某业务单元将在**已知日期关停**；
>   - 某系统将到达 **EOL（end-of-life，生命周期结束）**；
>   - 某个**关键软件或数据存储许可证**将在**已知时间到期**。
> - 这些都应当**作为 deprecation warning（废弃警告）沟通给 consumer**。
> - **你很可能在合同与 SLA 里已经内置了「要求的废弃通知期」**，因此**务必查阅这些约定**。

> [!warning] 迁移到云时的一个关键考量：延迟
> **在演化步骤中，两个服务之间会引入延迟。** 如果你有一个**高流量服务**，那么**每次跨越网络边界时都会产生一次减速（slowdown）**。
> **确保「这种退化看起来是什么样」被充分理解**是重要考量；**如果这违反了 SLA，那么迁移该服务可能就不是一个可选项。**
> 参见 p20「Modeling Exchanges and Choosing an API Format」——**在跨边界时，如何选择协议与设计 API 是重要考量**。

**对本案的适用性**：**Retaining 不是可行策略**——那只是 **“kicking the can down the road（把罐子往前踢 / 拖延问题）”**，推迟了迁云目标。

##### 9.2.2 Rehost（重新托管 / lift-and-shift）（p212）

- 又称 **“lift-and-shift（直接搬迁）”**：**把系统与工作负载迁移到云平台，不做任何重新架构**。
- 适用场景：如果你想**整合工作负载**，或**只是必须从当前基础设施迁走**，这通常是一种**有效策略**。
- **但要意识到：云基础设施的行为并不总是与本地（on-premise）硬件相同**，因此要**识别并确认你所做的任何假设**。

> [!abstract] 旁注：Be Cautious with Specialist Systems and Bespoke Hardware（对专用系统与定制硬件要谨慎）（p212）
> - 虽然很多 lift-and-shift 项目按预期工作，**但有些不会**。
> - **对专用定制系统与定制硬件尤其如此**。例如：
>   - **较老的专用系统可能假设「系统内所有通信都通过本地总线或专用网络连接发生」**——**这在云里并不成立**；
>   - **某些数据存储技术会假设底层块存储系统的特定硬件特性（或保证）**。
> - **有疑问时，去做调研（do your research）。**

**对本案的适用性**：**Rehosting 本可以是可行做法**，但作者选择了 **replatforming**，以便**利用一些云特性**。

##### 9.2.3 Replatform（重新平台化 / lift-tinker-and-shift）（p213）

- 有时被称为 **“lift-tinker-and-shift（搬-改-移）”**。
- 与 rehosting 非常相似，但**还利用了那些只需要极少返工（minimal re-work）的云服务**。

**典型例子**：

| 场景 | 做法 |
|---|---|
| **数据存储替换** | 把作为系统组件运行的既有 datastore，**换成协议兼容的云服务**：原生 MySQL → **MySQL 兼容的 AWS RDS / Azure Database / GCP Cloud SQL** |
| **运行时替换** | 更新或改变**特定语言的应用服务器或容器** |

**对本案的适用性**：**这正是案例研究选择的做法**——既**避免大规模返工**，又能在迁离现有本地基础设施的过程中**利用新的云服务**。

##### 9.2.4 Repurchase（重新采购）（p213）

- 主要涉及**转向一个不同的产品**——例如**订阅一个基于 SaaS 的邮件发送服务**，而不是继续**内部运营一台邮件服务器**。

**对本案的适用性**：会议系统主要由**定制应用与标准数据存储**组成，因此**没有 repurchase 的选项**（除非购买一个现成的会议管理系统，但这超出本次迁移范围）。

##### 9.2.5 Refactor/Re-architect（重构/重新架构）（p213）

- **定义**：**对应用的架构与开发方式做一次重新想象（re-imagining）**，通常**使用云原生特性**。
- 与任何重构一样：**应用或系统的核心（外部）功能不应改变**，但**功能在内部如何完成一定会改变**。
- **驱动因素**：通常是由**强烈的业务需求**驱动——**增加特性、伸缩能力或性能**，而这些**在现有环境下很难实现**。
- 例子：如果组织已决定**把既有单体应用分解为微服务**，那么**采用云原生模式**往往也会被一并考虑。

> [!note] 成本与收益
> **这种模式往往是实施成本最高的**；但**如果你有良好的产品-市场契合（product-market fit），且正被现有技术选型所限制，它也可能是收益最大的。**

**对本案的适用性**：**没有显式选择这种做法**，因为**全书过程中你已经在重新架构会议系统了**（Attendee 已抽取、Session 已抽取、网关/网格已引入）。

> [!tip] 本章最重要的一条「API 视角」论断
> 需要考虑的重要一点是：**API 基础设施与设计会通向一种更「云原生」的思维方式**。
> - 第 1 章讨论的**定义与建模 API**，**为在 refactor/re-architecture 期间表示服务提供了一种利落的机制**；
> - **同样关键的是：许多基于云的服务或交互本身也是基于 API 的**；
> - **在重新架构时，围绕 API 的策略，与「你计划在云上使用的服务和系统」同样重要。**
>
> 结论：**重架构既已完成 → 最合理的做法是「先 replatform 上云」，再对架构做更多改动。**

##### 9.2.6 Retire（退役）（p214）

- **“Retiring” 在迁移期间就是：把系统除掉（get rid of them）。**
- 在作者参与过的许多大型迁移中，**往往至少有一个「已不再使用、只是被遗忘了」的既有系统**。既然**不再需要该功能**，系统就可以**直接退役（decommissioned）**，**硬件资源被释放或回收**。

**对本案的适用性**：会议系统**相对小巧且内聚**，因此**暂时还没有任何部分可以退役**。总体目标之一是**退役遗留会议系统**——**一旦 replatforming 与 refactoring 完成，就可以推进这件事**。

##### 9.2.7 六个 R 对比总表（必背）

| 策略 | 书页 | 别名 | 本质 | 案例系统是否适用 | 理由 |
|---|---|---|---|---|---|
| **Retain / Revisit** | p211 | do nothing (for now) | 不动，记录 ADR；**仍需沟通已知 EOL/关停日期** | ❌ | 等于「kicking the can down the road」，推迟迁云目标 |
| **Rehost** | p212 | **lift-and-shift** | 原样搬到云，不重新架构 | ⚠️ 可行但**未选** | 想利用云特性，所以选了 replatform |
| **Replatform** | p213 | **lift-tinker-and-shift** | 极少返工 + 用上云服务（MySQL→RDS、换应用服务器/容器） | ✅ **已选** | 避免大返工，同时用上云服务（如 DBaaS） |
| **Repurchase** | p213 | 换产品 / SaaS 化 | 转向不同产品（如 SaaS 邮件服务） | ❌ | 系统由定制应用 + 标准存储组成，无可采购替代品 |
| **Refactor / Re-architect** | p213 | 重新想象架构 | 用云原生特性重做内部，**外部功能不变** | ⚠️ 未显式选 | **全书已在做重架构**，故本次只 replatform |
| **Retire** | p214 | 退役 | 停用并回收资源 | ❌（暂不） | 系统小而内聚，暂无可退役部分；**最终目标是把遗留单体退役** |

> [!question] 9.2 自测（4 题）
> 1. 六个 R 分别是什么？哪个是「什么都不做」、哪个成本最高？
> 2. 为什么「API 往往是最贴近用户的业务驱动组件」这一事实，决定了迁移时要特别关注 API？
> 3. Rehost 与 Replatform 的区别是什么？对专用系统/定制硬件做 lift-and-shift 有什么风险？
> 4. 跨网络迁移时，为什么「延迟」可能直接否决一次迁移（与 SLA 的关系）？

#### 9.3 Case Study: Replatforming the Attendee Service to the Cloud（案例：把 Attendee 服务 replatform 到云）（p214）

**在给定上下文下做的决策**（排除法推演）：

| 选项 | 结论 | 理由 |
|---|---|---|
| Retain / Retire | ❌ 无效 | 需求就是要向云迁移 |
| Repurchase | ❌ 无意义 | 上下文里没有可采购的替代品 |
| Refactor / Re-architect | ❌ 不合适 | **已在全书过程中把 attendees 功能抽取成了服务**（重架构已完成） |
| Rehost | ⚠️ 可行但**未选** | 作者**更希望用上基于云的 DBaaS**，而不是「lift and shift」自己的 MySQL 实例 |
| **Replatform** | ✅ **已选** | 迁移 Attendee 服务 + 同时把 API 网关迁到云 |

> [!note] 未来仍可能重架构
> **当你在未来给会议系统增加新功能时**，「重新架构系统（可能抽取一个服务）并把它迁到云」**是一个值得强烈考虑的选项**。

> [!info] 建议复习原书图表：第 214 页 - 图 9-2
> **图 9-2. Infrastructure diagram showing extracted API gateway and Attendee service（展示已抽取的 API 网关与 Attendee 服务的基础设施图）**
> **核心结论**：**replatforming 的做法提供了一个良好基础**，使你能**在把更多服务迁到云的过程中继续迁移**；而**现在就把 API 网关迁到云**，还有助于**支撑 API 流量从既有本地位置增量式地路由到云**。

#### 9.4 Role of API Management（API 管理的角色）（p215）

> [!abstract] 定位
> **无论你的演化旅程采取哪种策略，API 管理都能在迁移中扮演关键角色，并且能在组织内部甚至外部解锁 API 的价值。**

**API Manager 的本质与能力**：

- **本质上，API manager 就是「一个被加持过的（supercharged）网关」**——在核心是网关的同时，**为发布与控制 API 提供了大量附加特性**。
- **API manager 提供策略（policies）**，使边缘关注点得以实现，例如：**OAuth2 challenge、内容校验（content validation）、限流（rate limiting）、节流（throttling）**，以及**网关里典型的许多其他特性**。
- 此外它们还能提供**开发者门户（developer portals）**，其中包含**开发者在构建消费所提供 API 的系统时可使用的「所有 API 的市场（marketplace）」**。
- 组织还可用 API 管理来**对访问 API 收费变现（monetize）**——既可对**外部客户**，也可用于**内部「chargebacks（内部计费/摊派）」**，后者在**企业与跨部门部署中很常见**。
- **分类归属**：在 p73「Current API Gateway Taxonomy」给出的网关分类法中，**API 管理属于 enterprise gateway（企业网关）类别**。

> [!tip] API 管理最重要的一点
> **最重要的是：它能提供一个「发现 API 的中心点」，而你在幕后继续做变更。**
>
> 例如：**可以用一个 API 前置遗留会议系统，同时提供新的、已拆分出来的 Attendee API**。
> 对会议组织者而言，他们甚至可以**提供一个「conference management as a service（会议管理即服务）」的 API**，让**其他会议**使用它，或**以受控方式与外部 CFP 系统对接**。
> **假设 API 上的契约不变，那么在一个 API 管理层之后进行演化是可能的。**

> [!note] API First（与第 1 章呼应）
> 组织常谈 **API First** 概念：**系统之间的所有交互都被仔细设计并建模为 API**（第 1 章已探索）。
> **遵循良好的设计原则并追求 “API-First” 设计**，能让你**通过 API 管理这类工具，在组织外部（对客户）与内部（在更大的组织内）都解锁价值**。

> [!warning] 用外部 API 管理的前提：重新审视流量模式
> 要**现代化并迁移应用**，以便能利用**外部 API 管理**这类工具，**你需要重新考虑流量模式（traffic patterns）**。
> **当架构演化成「跨越不同网络与部署形态」的混合（hybrid）架构时，关于流量的想法也必须受到挑战。**
> → 这直接引出下一节。

#### 9.5 North–South Versus East–West: Blurring Lines of Traffic Management（南北向 vs 东西向：流量管理界限的模糊化）（p216）

**前提**：我们已完成 API 基础设施迁移的各种可用选项的巡览，现在探索**所选的 replatforming 方式将如何影响演化中的会议系统的 API 流量管理**。

- 因为我们选择了**增量式迁移服务**（而非冒「大爆炸（big bang）」的风险），**服务运行在多个云环境与本地数据中心**确实**带来了额外挑战**。
- 与许多增量式云迁移一样，**流量需要穿越多个网络**，才能满足用户发出的一个 API 请求。

##### 9.5.1 Start at the Edge and Work Inward（从边缘开始，向内推进）（p216）

**本案例的选择**：**从边缘开始——把 API 网关连同单个服务一起迁到云。**

**这样做的好处**：

- 能让迁移团队有机会**先建立起一个全新的云环境，而不打断既有系统**。
- 例如：**可以把当前 API 网关的一个副本部署到云上，同时让既有网关照原样继续运行**。
- 这使你能够**增量式地配置云上的 API 网关**，**以最小化风险**，而**不打断既有生产系统**。

> [!tip] 实践建议
> **先在云内 purely（纯粹地）构建一个隔离的 PoC 通常是明智的**；**只有当它被验证之后**，才开始**试验把流量路由进出云环境**。
> **设计基于云的架构，从设计视角看往往是一次范式转换（paradigm shift）。不要低估学习与理解新基础设施所需的时间。**

##### 9.5.2 Crossing Boundaries: Routing Across Networks（跨越边界：跨网络路由）（p217）

**前提**：在云迁移可以上线之前，**往往必须确保新旧系统能跨不同网络交互**。

**可选方案取决于规模**（呼应第 3、4 章）：

| 情形 | 方案 |
|---|---|
| **单个单体应用 + 少量简单路由** | **最简单**：从新 API 网关**临时路由到旧的**，**可能用一个简单的 HTTP redirect** |
| **大量路由要跨网络**，或**流量一旦进入网络就不能再离开** | 必须考虑其他选项：**VPN peering（虚拟专用网络对等）或 endpoints**，或**多集群服务网格（multicluster service mesh）** |

> [!warning] 必须拉 InfoSec 团队进来
> **由于 API 流量要穿越多个网络，你很可能需要咨询你们的 InfoSec 团队**——因为这会**打破传统的边界防御（perimeter defenses）与分区架构（zonal architecture）做法**。
> → 引出下一节：**向零信任网络的迁移如何提供帮助**。

#### 9.6 From Zonal Architecture to Zero Trust（从分区架构到零信任）（p217）

> [!abstract] 本节目标
> 在学习现代 API 网关与服务网格如何帮你实现零信任网络之前，**先探索传统的分区网络架构（zonal network architecture）做法**。

##### 9.6.1 Getting in the Zone（进入分区）（p217）

**历史由来**：随着商业互联网普及，**越来越多受监管行业开始提供应用访问**。这意味着**新系统与既有内部系统都被变成了面向用户的**。

**分区架构（zoning）的出现**：成为一种**设计安全网络的最佳实践**。

**分区的作用**：通过**把基础设施服务切分成「具有相同网络安全策略与安全要求」的逻辑分组**，来**降低「完全开放或扁平网络」的风险**。

> [!tip] Log4Shell 例子：blast radius（爆炸半径）
> 考虑 **Log4Shell（CVE-2021-44228）**——一个零日漏洞，对使用了受影响 Log4J 库的 Java 应用构成重大风险。攻击者利用该漏洞**可以获得网络中一台主机的访问权并开始恶意活动**。
> **受影响的范围与服务集合，被称为该攻击的 blast radius（爆炸半径）。**
> **如果所有不受信任的请求都进入一个「只能访问极少高价值信息」的分区，那么爆炸半径就被最小化，安全运营有时间采取行动，防止严重停机。**
> **分区往往是级联（cascade）的**——**每一次穿越进入下一个分区，都会应用更多的纵深防御（defense-in-depth）缓解措施，以挑战入站流量。**

**分区之间的隔离手段**：分区由 **perimeters（边界）**隔开，这些边界被称为 **Zone Interface Points（分区接口点）**，通过**安全与网络设备**实现。

**分区是一种逻辑设计方法**：用于**只按安全策略，把访问与数据通信流控制、限制到那些组件与用户**。

> [!info] 建议复习原书图表：第 218 页 - 图 9-3
> **图 9-3. A typical zonal architecture, taken from the Canadian government's ITSG-22（典型分区架构，取自加拿大政府 ITSG-22）**
> **核心结论**：**四个典型分区级联排列**，不可信流量从最外层（Public Zone）逐层向内穿越，每穿越一次都被施加更多纵深防御挑战——目的就是**压缩爆炸半径**。

**四个典型分区**（原书脚注 2：想更深入了解分区架构，可读加拿大政府的 *Network Security Zoning*）：

| 分区 | 全称 | 定义 | 书页 |
|---|---|---|---|
| **PZ** | **Public Zone（公共区）** | **完全开放**，包括公共网络如**公共互联网、公共交换电话网（PSTN）**，以及其他**公共运营商骨干网与服务** | p218 |
| **PAZ** | **Public Access Zone（公共访问区）** | **在运营系统与 Public Zone 之间调解访问**，**常常包含一个 DMZ（非军事区）** | p218 |
| **OZ** | **Operations Zone（运营区）** | **常规运营的标准环境**，**末端系统有适当的安全控制**。可能适合处理**敏感信息**；但**一般不适用于「大量敏感数据存储库」或「关键应用」**，除非有**超出本指南范围的、强且可信的额外安全控制** | p219 |
| **RZ** | **Restricted Zone（受限区）** | 提供**受控的网络环境**，**通常适用于业务关键 IT 服务或大量敏感信息存储库**；并**支持来自 Public Zone 的系统经由 PAZ 与 OZ 访问** | p219 |

> [!warning] 分区架构的根本问题：「城堡与护城河」
> 这种**基于边界的网络设计方法**在某种程度上类似古老的 **“castle and moat（城堡与护城河）”** 防御：**攻击者在入口点（ingress point）最吃力，但一旦进入城墙之内，通常就能更容易地四处游走。**
> **这在很大程度上是因为：对于任何源自系统边界、网络或位置内部的通信，都做了（信任的）假设。**
>
> **而云基础设施会挑战这些假设**：
> - 在许多云平台中，**底层基础设施的地理位置与网络位置被抽象掉了，或不可用**；
> - 即使有集群提供商提供的防护，**仍然存在供应链攻击（supply chain attack）的风险**——**软件在构建时被注入恶意内容**；
> - 另一种可能是**基础设施提供商现场存在一个恶意用户，从平台层访问信息**。
>
> **跨不同类型的部署运行不同类型的安全是可行的**，但**更同质化（homogeneous）的做法能降低「做出假设」的风险，以及「学习不同安全技术」的需求**。
> **基于分区的架构中内建了固有信任（inherent trust），这促成了一个新做法的演化：零信任。**

##### 9.6.2 Trust No One and Verify（不信任任何人并验证）（p219）

**零信任的定义**：**零信任安全模型**（又称 **zero trust architecture（零信任架构）**或 **perimeterless security（无边界安全）**）描述的是**设计与实现现代网络系统的一种方法**。

**核心理念**：**“never trust, always verify（从不信任，始终验证）”**——**设备不应被默认信任**，**即使它们连接到一个被许可的网络（如企业 LAN）**，**即使它们之前已被验证过**。

**为什么需要零信任**：传统做法——**信任一个名义上的「企业边界」内的设备，或**通过 VPN 连接的设备**——**在企业网络这种复杂环境中已不再适用**。

**零信任主张什么**：

- **双向认证（mutual authentication）**；
- **检查设备的身份与完整性，且「不因其位置而区别对待」（without respect to location）**；
- **基于「设备身份 + 设备健康度」的可信度，并结合用户认证**，来**提供对应用与服务的访问**。

**零信任八项原则**（原书表述：「我们的指南中列出的八项原则将帮助你在企业环境中实现自己的零信任网络架构」）：

1. **Know your architecture, including users, devices, services, and data.**（了解你的架构，包括用户、设备、服务与数据）
2. **Know your user, service, and device identities.**（了解你的用户、服务与设备身份）
3. **Assess your user behavior, device, and service health.**（评估你的用户行为、设备与服务健康度）
4. **Use policies to authorize requests.**（使用策略来授权请求）
5. **Authenticate and authorize everywhere.**（处处认证与授权）
6. **Focus your monitoring on everything in regard to access: users, devices, and services.**（把监控聚焦到与访问有关的一切：用户、设备与服务）
7. **Don't trust any network, including your own.**（不信任任何网络，包括你自己的）
8. **Choose and design services for zero trust.**（为零信任选择并设计服务）

> [!warning] 八项原则与分区架构的冲突
> 这八项原则**完全合理**，但**在分区架构中要考虑它们非常棘手**。
> **「一个分区的信任假设」这一概念会挑战其中许多条。** 例如：**分区架构常常只在系统边缘认证用户一次，而边界内的所有网络默认被信任。**

##### 9.6.3 Role of Service Mesh in Zero Trust Architectures（服务网格在零信任架构中的角色）（p220）

- **NIST 于 2020 年发布的 *Zero Trust Architecture*** 是定义零信任及关键架构考量的**极佳文档**。
- **服务网格与 API 网关相结合**，为**实现基于零信任的架构**提供了**极佳的平台**。

**服务网格如何支撑零信任**：

| 能力 | 作用 |
|---|---|
| **同构建模（homogeneous modeling）** | 使用服务网格有助于**对你的架构组件如何被表示、以及它们之间的流量如何流动，提供一种同质化的建模** |
| **进程身份与证书** | 底层技术使**「运行中的进程身份」的具体模型**成为可能，**证书管理有助于断言与证明身份** |
| **主动追踪与监控集成** | 使得**在平台的所有点上都能进行分析**——**既针对用户，也针对底层服务与 Kubernetes pod 健康度** |
| **入口强挑战** | **所有入站流量必须有强挑战**，通常**用 OAuth2 断言该请求**（见第 7 章） |
| **集群内 mTLS** | **集群内的流量可用 mTLS**，以**强断言认证与授权** |

> [!warning] 「Don't trust any network, including your own」对服务网格的挑战
> 在多数服务网格模型中，**sidecar 与服务/应用紧密耦合**，通过经由 sidecar 路由来实现流量管理与安全。
> 但**这种部署的简单性意味着：你无法对「你运行在什么平台上」做出具体断言（concrete assertions）**。
> **位于应用与 sidecar 之下的东西，必须被加固，以便不做基于信任的假设。**

##### 9.6.4 Augmenting Service Mesh with Network Policies（用网络策略增强服务网格）（p221）

> [!abstract] 核心论点
> **平台安全（platform security）支撑着你在应用层面所做的任何假设。因此你需要下移一层，才能获得完整的零信任。**

**Kubernetes 的手段**：K8s 有 **NetworkPolicies** 概念，允许使用**网络插件（如 Calico）**。这些控制让你**把 pod 与它们所运行的平台隔离开来**。

**第一步：默认全拒（零信任的默认姿态）**

下面的策略会**锁定一个给定 pod 的所有入站与出站流量**。对于零信任架构，**这应当是 pod 的默认状态**；应用该规则后，**该 pod 变成完全隔离**：

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}          # 空选择器 = 选中该命名空间下所有 pod
  policyTypes:
  - Egress                 # 同时限制出站
  - Ingress                # 同时限制入站
```

**第二步：放行受控的少数场景（DNS）**

服务网格实现**常常依赖用中心 DNS 系统查找服务名**——**连这个也被锁住了**。你需要**在平台上开始启用少数受控场景，使其保持锁定，但仍允许服务网格运行**。

下面的策略**允许在遗留会议系统上做 DNS 查询**，以便它**能定位 Attendee 服务**：

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector:
    matchLabels:
      app: legacy-conference
  policyTypes:
  - Egress
  egress:
    - ports:
      # allow DNS resolution
      - port: 53
        protocol: UDP
---
```

**第三步：为服务网格的每条路由规则补一条 allow**

到此时，**服务网格的遗留会议服务可以通过 sidecar 发现 attendees 在哪里，但请求本身会被阻断**。

> [!tip] 关键操作原则（必考）
> **服务网格里的每一条路由规则（routing rule），都需要在 network policy adapter 中有一条对应的 allow 规则。**

最后一个例子：打开**遗留会议系统与 Attendee 服务通信**的规则：

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-conference-egress
spec:
  podSelector:
    matchLabels:
      app: legacy-conference
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: attendees   # 只允许出站到 attendees 命名空间
```

**Ingress 也要做**：**为了让 ingress 工作，你还需要添加「从服务网格网关到目标服务」的入站规则。**

> [!note] 与「有主张的平台（opinionated platform）」的接口
> 参见 p142「Application Decisions for Effective Software Releases」中给出的**应用层面的决策**。
> **确保这些规则与配置在发布时以一致的方式被应用**，是**考虑采用有主张的平台（opinionated platform）**的**另一个理由**。

**成果：微隔离（microsegmented architecture）**

> [!abstract] 结论
> **通过使用服务网格与网络策略，你已经学会了如何创建一个「微隔离架构」（microsegmented architecture）。**
> **这种做法的好处是：你可以拥有一个场景——在「云」与「原先基于分区的环境」并存的混合架构中，安全性是一致的。**

> [!info] 建议复习原书图表：第 222 页 - 图 9-4
> **图 9-4. Multicluster service mesh peering（多集群服务网格对等）**
> **核心结论**：**一个正在兴起的常见模式是「用服务网格桥接不同的（多集群）网络」**——通过**在各集群之间把服务网格对等方式互联（peering service meshes together across the clusters）**，**把本地与云的数据平面置于一个「合并后的控制平面」的管辖之下**（原书脚注 3：具体机制因服务网格实现而异）。图中**服务网格负责所有路由，并能跨网络提供零信任架构**。

**走这条路的优势**：

- 它带来**安全的演化式架构**与**同质化的安全环境**；
- **通过让本地「像云一样工作」，现在就有了一条把剩余服务演化进云的容易路径。**

> [!question] 9.6 自测（5 题）
> 1. 四个典型分区（PZ / PAZ / OZ / RZ）分别是什么？Log4Shell 例子说明了分区的什么价值？
> 2. 为什么「城堡与护城河」式的分区架构在云里会失效？列举原书给出的三个理由。
> 3. 零信任八原则是什么？哪一条与分区架构「边缘认证一次、内部默认信任」直接冲突？
> 4. 服务网格如何支撑零信任？为什么「sidecar 模型」本身无法对平台做出断言？
> 5. 三段 NetworkPolicy 分别做了什么？为什么说「服务网格的每条路由规则都需要一条对应的 allow 规则」？

#### 9.7 Summary（第 9 章小结）（p223）

> [!abstract] 本章五条结论（原文 Summary 精简重排）
> 1. **把一个基于 API 的系统演化或迁移到云，有若干种做法**：从 **retain（“什么都不做”）**，到 **rehost、replatform、repurchase、refactor/re-architect（重写以利用云基础设施）**，以及 **retire**。
> 2. **在把一个 API 应用迁移到云时，你常常会发现：南北向（ingress）与东西向（服务到服务）流量管理之间的界限变得模糊（blurs）。**
> 3. **API 网关可以被当作迁移工具使用**，因为它**能够封装功能，并作为「运行在来自不同环境与网络的多个后端系统」的门面（facade）**。
> 4. **业界正在从分区网络架构转向“零信任”系统，而服务网格技术可以促进这一转变。**
> 5. **采用零信任使你能把零信任与分区架构结合起来**，这有助于**在迁移期间桥接云与本地系统**。
>
> **收尾**：你的 API 架构版图之旅已近完成，**最后一章将总结关键概念，并展望该领域的未来**。

> [!question] 第 9 章自测（5 题）
> 1. 六个 R 中，本书案例最终选了哪一个？为什么没选 rehost 和 refactor？
> 2. API manager 与 API 网关的关系是什么？它能提供哪些附加能力？属于哪种网关分类？
> 3. 「从边缘开始、向内推进」的迁移顺序为什么能最小化风险？PoC 应该在哪里先做？
> 4. 跨网络路由时，什么情况下用简单 HTTP redirect 就够，什么情况下必须上 VPN peering 或多集群服务网格？
> 5. 微隔离（microsegmentation）是怎么用「服务网格 + NetworkPolicy」共同实现的？它带来的最大好处是什么？

---

### 第 10 章 Wrap-up（收尾）（p225）

> [!abstract] 第 10 章主线
> 前九章走完了「设计 → 实现 → 保护 → 运维」的旅程，**焦点一直在架构上**；但**同样重要的是你如何在自己的组织内应用架构**。
> 本章做四件事：① **回看案例研究的完整演化路径（图 10-1 ~ 图 10-9）**；② **点出 API 与组织的关系（**康威定律**）**；③ **用贝索斯的 Type 1 / Type 2 决策框架提醒「选网关/网格是重大不可逆决策」**；④ **展望未来三项技术（异步通信 / HTTP/3 / 平台化网格）+ 给出持续学习 API 架构的六条实践路径**。
> 一句话：**任何基于 API 的系统本质上都是社会-技术系统（socio-technical system），你必须把「社会（socio）」这一面和「技术」这一面同等纳入考量。**

#### 10.1 Chapter 10 开篇（p225）

原书要点：

- 前九章的旅程覆盖了从**设计 API** 到**实现、保护与运维**它们的一切。
- **焦点一直是架构，但「你如何在组织内应用架构」同样重要。**
- 在这最后一章，你将：① 探索**可能在未来扮演更大角色的新兴 API 技术**；② 学习作者们**如何跟上这些不断变化的最佳实践、工具与平台**。

#### 10.2 Case Study: A Look Back on Your Journey（案例：回看你的旅程）（p225）

> [!abstract] 总览
> 全书一直在做**演化步骤**，更新并完善从导论开始的会议系统架构用例。**起点见图 10-1。**
> 案例研究的焦点一直是：**凸显你与团队在一个典型系统演化为 API/服务化系统的过程中必须做出的关键决策点**。
> 从**「一个跑在本地的单服务 + 单数据库」的简陋起点**，走到**「跨云与本地运行的多服务系统」**，你学到了：**最终实现带来的灵活性提升，同时也伴随着架构与基础设施复杂性的权衡（trade-offs）。**

> [!info] 建议复习原书图表：第 225 页 - 图 10-1
> **图 10-1. Original conference system architecture（原始会议系统架构）**
> **核心结论**：**起点 = 一个单体会议系统 + 单一数据库，全部运行在本地**——全书所有演化的基线。

**抽取 Attendee 服务的决策回顾**：

- 如图 10-2 所示、并在导论中讨论过的那样，作者**基于会议系统干系人的需求**做出决策：**把 attendees 功能抽取成一个基于 API 的服务，作为独立于遗留会议系统的独立进程运行**。

> [!info] 建议复习原书图表：第 226 页 - 图 10-2
> **图 10-2. Extracting the Attendee service from the conference system（从会议系统抽取 Attendee 服务）**
> **核心结论**：**第一次演化 = 从单体里把 attendees 抽成独立进程 + 独立 API**——这是全书后续一切（网关、网格、特性开关、迁云）的前提。

**逐章演化对照表（全书案例研究时间线，务必能默写）**：

| 章节 | 架构是否变化 | 演化动作 | 对应图 | 图所在页 |
|---|---|---|---|---|
| **第 1、2 章** | **架构保持静态** | 探索如何**设计并测试 Attendee API 与服务** | — | — |
| **第 3 章** | ✅ 第一次大的演化步骤 | **在终端用户客户与「既有会议系统 + 新服务」之间引入 API 网关** | **图 10-3** | p227 |
| **第 4 章** | ✅ 更进一步 | **从遗留会议系统中抽取 conference session 功能为新的 Session 服务**，并**引入服务网格处理服务到服务的 API 流量** | **图 10-4** | p227 |
| **第 5 章** | ✅（部署形态） | 聚焦**增量发布**基于 API 的服务：**创建内部版与外部版两个 Attendee 服务**，用**特性开关**决定用户请求路由到哪个 | **图 10-5** | p228 |
| **第 6 章** | **架构保持静态** | 聚焦安全：引入**一个调用会议系统的移动应用**这一概念，以便提供**一个真实场景来进行威胁建模** | **图 10-6** | p229 |
| **第 7 章** | ✅（外部系统） | 向架构中**加入一个外部 CFP 系统**，这需要实现**面向外部（用户面向）的认证与授权** | **图 10-7** | p230 |
| **第 9 章（前半）** | ✅ | 聚焦**把 Attendee 服务与 API 网关迁移到云平台** | **图 10-8** | p231 |
| **第 9 章（后半）** | ✅ | 提供一个**向零信任架构迁移的潜在模型**：**统一的部署、路由与安全方式** | **图 10-9** | p232 |

> [!info] 建议复习原书图表：第 227 页 - 图 10-3 / 图 10-4
> **图 10-3. Adding an API gateway to the conference system（向会议系统添加 API 网关）**
> **核心结论**：**客户现在经由 API 网关向会议系统发请求**；网关为**流向遗留会议系统或新 Attendee 服务的流量**提供**抽象与单一入口点**。这一步**引入了门面（facade）模式**，使你能**控制何时调用遗留服务、何时调用现代服务**。
> **图 10-4. C4 Model showing the extraction of the Session service from the conference system（从会议系统抽取 Session 服务的 C4 模型）**
> **核心结论**：**Session 服务被抽出 + 服务网格接手东西向流量**——南北向归网关、东西向归网格的分工在此成型。

> [!info] 建议复习原书图表：第 228 页 - 图 10-5
> **图 10-5. C4 model showing two Attendee services being routed to via feature flags（通过特性开关路由到两个 Attendee 服务的 C4 模型）**
> **核心结论**：**两个 Attendee 服务（内部版 / 外部版）在静态架构图中并排存在，由特性开关决定路由**——这是「部署 ≠ 发布」与绞杀者模式在进程内 seam 上的落地形态。

> [!info] 建议复习原书图表：第 229 页 - 图 10-6
> **图 10-6. C4 architecture showing a mobile app interacting with the conference system（移动应用与会议系统交互的 C4 架构图）**
> **核心结论**：引入移动应用是**为了让第 6 章的威胁建模有一个真实场景**——新客户端类型 = 新的攻击面与新的信任边界。

> [!info] 建议复习原书图表：第 230 页 - 图 10-7
> **图 10-7. External system communicating with the conference system（外部系统与会议系统通信）**
> **核心结论**：外部 CFP 系统的引入，**强制要求实现面向外部（用户面向）的认证与授权**——这正是第 7 章 OAuth2/OIDC/scope 的现实动因。

> [!info] 建议复习原书图表：第 231 页 - 图 10-8
> **图 10-8. Cloud migration to conference system（会议系统的云迁移）**
> **核心结论**：**Attendee 服务与 API 网关一起迁到云平台**——网关在云侧提供位置透明，使流量可从本地逐步切到云。

> [!info] 建议复习原书图表：第 232 页 - 图 10-9
> **图 10-9. Cloud migration to conference system using multicluster service mesh（使用多集群服务网格的会议系统云迁移）**
> **核心结论**：**在演化旅程继续向云的期间，混合架构（云 + 本地）的一种可选形态**——多集群服务网格把两边的数据平面统一在一个控制平面之下，并提供一致的零信任安全。

> [!tip] 原书的收尾鼓励
> 虽然本书对案例研究的演化到此结束，**我们鼓励你去实验：创造新的需求、设计新的 API、抽取更多的服务。**

#### 10.3 APIs, Conway's Law, and Your Organization（API、康威定律与你的组织）（p232）

> [!abstract] 定位声明
> **这不是一本关于组织设计的书**，但作者想指出**组织设计对于设计、构建与运行 API 的重要性**。
> **“**康威定律**（Conway's Law）”在微服务社区中非常有名，这个概念也适用于 API 架构。**

**原文引用**：

> Any organization that designs a system (defined broadly) will produce a design whose structure is a copy of the organization's communication structure.
> —Melvin Conway in *How Do Committees Invent?*
>
> （任何设计系统（广义定义）的组织，所产生的设计结构都是该组织沟通结构的副本。）

**更简洁的表述**：**“如果你有四个小组在做一个编译器，你会得到一个四趟（4-pass）编译器。”**

> [!tip] 作者们在 API 世界的观察（玩笑但真实）
> **“如果你有四个小组在做微服务系统，你会得到四层 API。”**

> [!note] 作者推荐的三本书（组织设计 / 数字化转型）
> 本书无法以应有的深度覆盖组织设计，因此推荐阅读：
> 1. ***Team Topologies***（IT Revolution Press）
> 2. ***Agile IT Organization Design: For Digital Transformation and Continuous Delivery***（Addison-Wesley）
> 3. ***The Art of Scalability***（Addison-Wesley）
>
> **如果你正打算进行一次重大的组织变革或「数字化转型」，强烈建议参考上述著作。**

> [!warning] 本章最重要的一句话（必考）
> **任何基于 API 的系统本质上都是一个社会-技术系统（socio-technical system），因此你应当始终把「socio（社会）」这一面，与技术那一面同等纳入考量。**

#### 10.4 Understanding Decision Types（理解决策类型）（p233）

**来源**：亚马逊创始人 **Jeff Bezos** 关于 **Type 1 决策与 Type 2 决策**的讨论。

| 决策类型 | 定义 | 决策方式 |
|---|---|---|
| **Type 1** | **不容易可逆（not easily reversible）** | **必须非常谨慎地做** |
| **Type 2** | **容易改变** | **“like walking through a door—if you don't like the decision, you can always go back.”（就像走过一扇门——如果你不喜欢这个决定，你总可以退回来）** |

**常见误用**：通常这个概念是用来讲**把两者搞混**——**用 Type 1 的流程去做 Type 2 的决策**：

> “The end result of this is **slowness, unthoughtful risk aversion, failure to experiment sufficiently, and consequently diminished invention.** We'll have to figure out how to fight that tendency.”
> （最终结果是**迟缓、未经思考的风险规避、实验不足，进而导致发明创造减少**。我们必须想办法对抗这种倾向。）

> [!warning] 但对 API 而言，方向相反（本章关键论断）
> **然而在大多数情况下——尤其是在大型企业语境中——选择像 API 网关或服务网格这样的「API 使能技术」，非常像一个 Type 1 决策。**
> **请确保你的组织据此行动（Ensure your organization acts accordingly）！**
>
> **考点**：贝索斯原意是警告「别用重流程做轻决策」；本书作者反其道提醒「**选网关/网格恰恰是重决策，不能用轻流程**」——必须配套 ADR、充分评估、集体讨论（呼应 8.7.2「不可逆决策不是坏事，但未经思考的不可逆决策是坏事」）。

#### 10.5 Preparing for the Future（为未来做准备）（p233）

> [!abstract] 定位
> 写书必然是在**一个固定时间点**捕捉经验与知识，**总会有新的发展在涌现**。
> 以下是**三个作者认为还不足以单独成节、但值得关注其未来对 API 架构影响**的主题。

##### 10.5.1 Async Communication（异步通信）（p234）

- **异步 API 非常流行，通常分为两类**：
  - **client-server（客户端-服务器）**：例如用 **[[gRPC]]** 这类技术实现；
  - **client-broker（客户端-代理）**：使用**中间技术**实现，如 **Kafka**。
- 如第 1 章所学，**[[OpenAPI]] Specification 对于一致地描述与规约 REST API 一直是关键的**。
- **AsyncAPI 是一个令人兴奋且正在发展中的标准，旨在为异步 API 提供规范。**

> [!warning] 异步 API 的挑战与定位
> **异步 API 的一个挑战是：要支持多种协议格式与广泛的技术。**
> **随着事件驱动架构的流行、以及对「定义交换（define exchanges）」的需求成为一个快速增长的空间，它绝对值得关注（definitely one to watch）。**

> [!note] 原书对 AsyncAPI 的覆盖程度（如实标注）
> 全书对 **AsyncAPI** 只有**两处提及**：① p152（API 生命周期 Onboarding 阶段：「offering OpenAPI or AsyncAPI documentation」）；② 本节 p234（作为「值得关注的新兴标准」）。
> **原书并未给出 AsyncAPI 规范的字段结构、channel/operation/message 等具体要素，也未给出扩展示例。** 复习时若需要 AsyncAPI 的规范细节，需另找专门资料——**本笔记不代为编造**。

##### 10.5.2 HTTP/3（p234）

**定义**：**HTTP/3 是用于在万维网上交换信息的超文本传输协议的第三个主要版本**，与 HTTP/1.1 和 HTTP/2 并列。

**关键事实（对比表）**：

| 维度 | HTTP/1.1 / HTTP/2 | HTTP/3 |
|---|---|---|
| **HTTP 语义** | **跨版本一致**：**相同的请求方法、状态码与消息字段**通常适用于所有版本 | 同左（语义一致） |
| **差异所在** | 差异在于**这些语义到底层传输协议的映射（mapping）** | 同左 |
| **传输层** | 都使用 **TCP**（即 TCP/IP） | 使用 **QUIC**——一种**使用 UDP 的传输层网络协议** |

**切换到 QUIC 的目的**：**修复 HTTP/2 的一个重大问题——「队头阻塞（head-of-line blocking）」**，该问题**尤其影响需要加载多个资源的网站**。

> [!warning] 落地代价与现状
> **HTTP/3 承诺了潜在的巨大速度提升，但由于底层传输协议发生了变化，这将需要对入站代理（ingress proxies）与其他网络组件进行升级。**
> **好消息是：截至写作时，HTTP/3 已获得超过 70% 在运行中的网页浏览器的支持。**
>
> **考点**：HTTP/3 的收益在**传输层**，但成本落在**基础设施（ingress proxy / 网关 / 网格数据平面）**——与第 3、4 章「网关与网格必须理解所处 OSI 层次」直接相关。

##### 10.5.3 Platform-based Mesh（平台化网格）（p234）

- 如第 4 章所暗示，**许多信号指向「服务网格正在与现代平台产品融合（being merged with modern platform offerings）」**。
- **如果这一趋势持续，采用你所选择的厂商技术栈中「已集成的网格」可能是明智的。**

> [!tip] 类比（务必记住）
> **就像大多数采用云厂商 Kubernetes 栈的组织不会去替换容器（OCI）或网络（CNI）实现一样，未来在服务到服务通信这一层很可能也是同样的情形。**

**建议**：**作为这一演化的一部分，建议持续关注该空间的相关标准，例如 Service Mesh Interface（SMI）。**

> [!abstract] 结论
> **扎实接口的涌现与被采纳，无疑指向「通信栈的这一层正在被同质化（homogenized）」。**

#### 10.6 What's Next: How to Keep Learning About API Architecture（下一步：如何持续学习 API 架构）（p235）

**开篇回顾**：本书开头提到，三位作者的旅程**始于 2020 年 2 月的 O'Reilly Software Architecture Conference（SACON）**。我们都热爱学习，**参加活动是我们持续获取新技能与新知识的重要方式**。

> [!note] 本节要回答的问题
> 我们最常被问到的一个通用问题是：**我们如何学习并实验新技术**。本节将分享作者们的**实践、洞见与习惯**。

##### 10.6.1 Continually Honing the Fundamentals（持续打磨基本功）（p235）

- 我们都坚信：**不断重温你想掌握的任何技能的基本功，是至关重要的**。
- **这在软件与运维这样一个「由潮流驱动（fad-driven）」的行业里尤其重要。**
- 在浏览网站、读书、参会时，我们会**主动寻找「基本功的既有与最新覆盖」**。

> [!tip] 具体做法
> - 在许多架构会议上，你会看到**涵盖内聚与耦合这类主题的场次**；我们都有过这种经历：**学到或被提醒了某个概念，第二天带回办公室就用上了**。
> - **除了读最新的云平台书籍，我们也会读对传统主题的新解读**，例如 **Gregor Hohpe 的 “The Architect Elevator: The Transformation Architect.”**
>
> **结论**：**“what's old is new（旧的就是新的）”是我们行业的陈词滥调；而那些以略微不同的形式不断重复的技术周期，可以被「不断提醒自己基本功」的架构设计师更有效地驾驭。**

##### 10.6.2 Keeping Up-to-Date with Industry News（跟上行业新闻）（p235）

**建议**：**整理并不断精炼一份网站与社交媒体站点清单**，它们覆盖架构与 API 领域的最新新闻。**每周读一次**，有助于**校准你对新兴趋势与技术的感知**。

原书举例：

- **InfoQ**
- **DZone**
- **The New Stack**
- **Software Architecture Reddit**

> [!tip] 补充手段
> - 除这些通用新闻站与聚合站外，你还会发现**某些组织或个人会写关于新兴主题的有用博客**。
> - **使用 RSS 阅读器（如 Feedly）**可以让你**汇总这些来源，并按周或按月回顾**。
> - **Twitter 可以是获得洞见与对新兴技术评论的强大工具**；**关注兴趣相近、并为开源项目做贡献的个人**，是**尽早获知新特性**的好方法。

##### 10.6.3 Radars, Quadrants, and Trend Reports（雷达、象限与趋势报告）（p236）

**建议**：**虽然你始终应当自己做实验与 PoC，但也建议通过分析师站点跟上具体技术趋势。**

> [!note] 这类内容的适用场景
> **当你正为某个问题苦战，或已经确定了一个解决方案、但需要一个「许多厂商都提供」的特定技术**时，这类内容**尤其有用**。

**推荐来源**：

- **ThoughtWorks Technology Radar**
- **Gartner Magic Quadrant for Full Life Cycle API Management**
- **Cloud Native Computing Foundation (CNCF) Tech Radar**
- **InfoQ Trends Reports**

> [!warning] 使用这类对比的注意事项
> 一些组织与个人也会发布**周期性的技术对比表格**，这对**简单的「纸面评估（paper evaluations）」以筛出要实验的产品**很有用。
> **但要检查这些对比中的偏倚（bias）——厂商经常赞助这类工作；并确保发布日期相对较新。**

##### 10.6.4 Learning About Best Practices and Use Cases（学习最佳实践与用例）（p236）

**建议**：**持续留意与你手头工作相关的最佳实践与用例。** 许多组织喜欢分享他们所做事情的 **why / what / how**。

**理解其动机很重要**，但通常**是利他主义、吹嘘资本、销售意识与招聘的混合体**。

> [!warning] 学用例时必须保持谨慎（必考）
> **你在学习用例时始终必须谨慎，因为其中大多数都偏向正面报道**，**可能略过了最初失败的尝试、出错的事情，或仍在出错的事情。**
> **但所提供的上下文能让你把问题与解决方案「模式匹配（pattern match）」到你的组织与团队上。**
> **有时这会确认你所选择的技术栈或做法；有时这会促使你重新思考！**

**形式建议**：用例与最佳实践**常以文字与演示两种形式出现**。**一般建议两种都找**；**会议演讲的优势是：你可以在演讲后与演讲者聊天以了解更多。**

**作者常参加的会议清单**：

- **QCon conference series**
- **CraftConf**
- **APIDays**（API 聚焦）
- **KubeCon**（平台相关）
- **Devoxx / JavaOne**（语言相关）
- **O'Reilly online events**

##### 10.6.5 Learning by Doing（在做中学）（p237）

> [!abstract] 核心信念
> **我们相信架构师应当保持「执业软件工程师」的身份。**
> 你可能不会每天都往生产推代码，但**建议在日程中划出时间，定期与你团队里的一位工程师结对（pair）**，或**做研究并实验最新技术**。

**不这么做的后果**：

- **如果不定期做，架构师对开发者的同理心很容易消退（fade）。**
- 做这些工作还能让你**理解新的摩擦点（friction points）**，或**采用新技术所引入的苦役（toil）**。

> [!tip] 例证（容器技术的教训）
> **一个轶事：我们发现许多架构师最初误解了容器技术会对开发者工具链产生的影响。**
> **除非你有过「构建容器镜像并推送到远端镜像仓库」的经验，否则很容易低估这些动作对你日常「构建与维护 API」工作流的影响。**

##### 10.6.6 Learning by Teaching（在教中学）（p237）

- 正如本书希望能体现的，**我们也通过「教」这个行为学到很多**。
- **无论是写书、教课，还是在会议上演讲，没有什么比得上「为教一个概念而组织所需信息」的那种体验。**
- **在这个过程里，我们常常发现自己并没有真正理解某个概念**；或者**当被学生问到一个问题时，我们突然意识到自己的理解里有一个缺口（gap）。**

> [!abstract] 结论
> **我们认为架构师的另一个核心角色就是「教」。**
> **无论是教育开发者基本功，还是分享新的最佳实践，「教」这个行为会持续强化你的技能组合，并在更大的团队中确立你的可信度（credibility）。**
>
> **全书最后一句**：*Best of luck on your journey to mastering API architecture.*（祝你 mastering API architecture 的旅程顺利。）

> [!note] 原书结构说明
> 第 10 章**没有** “Summary” 小节（全书以 p237 的这句话收尾）。**p239 起为 Index（索引）**，本笔记不复述索引内容。

> [!question] 第 10 章自测（5 题）
> 1. 会议系统案例从第 1 章到第 9 章共经历了哪几次架构变化？每次对应图 10-几、在哪一页？
> 2. 康威定律原文是什么？作者们在 API 世界的玩笑版是什么？为什么 API 系统是「社会-技术系统」？
> 3. Type 1 / Type 2 决策的区别是什么？贝索斯原意警告什么？本书作者为什么反过来提醒「选网关/网格是 Type 1」？
> 4. 未来三项技术（异步通信 / HTTP/3 / 平台化网格）各自的核心点、收益与代价是什么？
> 5. 持续学习 API 架构的六条路径分别是什么？其中「学用例」时必须注意什么？

---

## 复习检查清单（15-25 条自测）

> [!question] 全书自测：回答不上来就回去翻对应页码
> **【Part 0 导论与方法】**
> 1. 本书对 API 的**四条定义**分别是什么？「进程内 API」与「进程外 API」的区别是什么？
> 2. 南北向（north–south）与东西向（east–west）流量分别指什么？各自主要由 **API网关** 还是 **服务网格** 负责？
> 3. C4 模型与 UML 相比的定位是什么？三层（Context / Container / Component）各自回答什么问题？
> 4. ADR 的四个组成部分（Status / Context / Decision / Consequences）是什么？ADR Guideline 格式（Decision / Discussion Points / Recommendations）又是什么？
>
> **【第 1 章 设计、构建与规约 API】**
> 5. REST 的**五条约束**是什么？Richardson 成熟度模型 L0–L3 分别是什么？
> 6. 何时选 [[REST]]、何时选 [[gRPC]]、何时选 [[GraphQL]]？三者在传输、模式、缓存、版本化上的差异是什么？
> 7. [[OpenAPI]] 的**四类配套工具**分别是什么（代码生成 / 校验 / 示例与 mock / 变更检测）？各自的代表工具与命令？
> 8. 语义化版本 Major/Minor/Patch 分别对应什么变更？**向后兼容规则**是什么（哪些改动是破坏性的）？
> 9. 同一个业务模型同时暴露成 REST 与 gRPC 时，会遇到哪三个具体挑战（`openapi2proto` 的字段重排问题是什么）？
>
> **【第 2 章 测试】**
> 10. 测试象限 Q1–Q4 的两个维度是什么？测试金字塔三层是什么？「冰淇淋筒」反模式指什么？
> 11. **契约测试**与「生产者契约」「消费者驱动契约（CDC）」的区别是什么？Pact 与 Spring Cloud Contract 的差异？为什么契约测试优于 E2E？
> 12. 组件测试、集成测试、E2E 测试各自的边界与工具是什么？Testcontainers 解决了什么问题、代价是什么？
>
> **【第 3 章 API 网关】**
> 13. 正向代理 / 反向代理 / 负载均衡器 / API 网关的能力边界是什么（原书对比表）？
> 14. 使用 API 网关的**六个理由**是什么？其中「降低耦合」与「简化消费」分别通过什么手段实现？
> 15. API 网关的**三代/五阶段演化史**（1990s → 2000s → 2006 → 2010s → 2015+）分别是什么？三代网关（企业 / 微服务 / 服务网格网关）在七个维度上的差异？
> 16. 网关部署与失效管理：为什么网关容易成为 SPoF？fail-open 与 fail-closed 的取舍？三个实施陷阱（loopback / 网关变 ESB / turtles all the way down）分别是什么？
>
> **【第 4 章 服务网格】**
> 17. 服务网格的定义是什么？**控制平面与数据平面为什么总是分离的**？sidecar 与 proxy 的术语差别？
> 18. 使用服务网格的**五个理由**是什么？「透明路由 / 名称归一化」的例子说明了什么？
> 19. 四种实现模式（库 / sidecar / proxyless gRPC+xDS / eBPF-Cilium sidecarless）在五个维度上的差异？
> 20. 服务网格的三个反模式是什么？「把网格当网关」「层太多」分别错在哪？
>
> **【第 5 章 部署与发布 / 可观测性】**
> 21. 「部署」与「发布」的区别是什么？特性开关的价值与三类风险（Knight Capital、开关清理、SPoF）？
> 22. API 生命周期五个阶段（Planned / Beta / Live / Deprecated / Retired）分别是什么？主版本演进用 URL 还是 Header？
> 23. 三种发布策略（金丝雀 / 流量镜像 / 蓝绿）各自的机制与代价？Argo Rollouts 的 `setWeight` 与 `AnalysisTemplate` 怎么工作？
> 24. 可观测性**三支柱**是什么？RED 指标与**四个黄金信号**分别是什么？为什么 4xx 与 5xx 要结合上下文看？
>
> **【第 6 章 威胁建模与安全】**
> 25. 威胁建模的**六个步骤**是什么？DFD 的五个组成元素是什么？
> 26. **STRIDE 六个字母**分别是什么？各自对应 OWASP API Top 10 里的哪一项？
> 27. **DREAD 五个维度**与计算公式是什么？书中案例的得分是多少？DREAD-D 与 CVSS 的定位？
> 28. 四种限流算法（固定窗口 / 滑动窗口 / 令牌桶 / 漏桶）的机制与参数是什么？限流与 load shedding 的区别？fail-open vs fail-close？
> 29. 安全错误配置的三类具体加固项是什么（TLS / CORS / 头部 allowlist）？书中举的 `X-Assert-Role=Admin` 说明什么？
>
> **【第 7 章 认证与授权】**
> 30. 「认证」与「授权」的区别？为什么**不能把 API key 与终端用户身份混用**？
> 31. [[OAuth 2]] 的**四个角色**是什么？授权端点与令牌端点的分工？网关可以充当 resource server 吗？
> 32. **JWT** 的**七个保留 claim**是什么？JWS 与 JWE 的区别？短期/长期令牌的生命周期建议？
> 33. 四种主要 grant（授权码 / 授权码+PKCE / 刷新令牌 / 客户端凭证）分别适用什么场景？SPA 为什么必须 PKCE？
> 34. scope 的作用是什么？**BOLA 与 BFLA 的区别**？为什么 scope 不等同于用户自身的权限？
> 35. **OIDC** 与 OAuth2 的关系是什么？**为什么不能用 ID token 当 access token**？SAML 2.0 的定位？
>
> **【第 8 章 演化式架构（重构）】**
> 36. 「内聚」与「松耦合」的定义分别是什么？松耦合的两个性质是什么？为什么松耦合直接决定了可 mock / 可虚拟化？
> 37. 四种终态架构（Monolith / SOA / Microservices / Functions）各自的最大挑战是什么？「smart endpoints and dumb pipes」指什么？
> 38. **fitness function 是什么**？Table 8-1 的七个类别分别是什么？为什么它被称作「架构的单元测试」？
> 39. 「seam（接缝）」是什么？Nicolas Carlo 拆解遗留代码的五步配方是什么？Sprout 与 Wrap 两个技术分别怎么做？
> 40. 绞杀者无花果模式的两种实施模型与四个陷阱？**Facade 与 Adapter 的区别**与「网关越界」的判据？为什么原书建议避免 API Layer Cake？
>
> **【第 9 章 云迁移与零信任】**
> 41. 云迁移**六个 R** 分别是什么？本书案例选了哪一个、为什么排除了另外几个？
> 42. 为什么「从边缘开始、向内推进」能最小化风险？跨网络路由在什么情况下用 HTTP redirect 就够、什么情况下必须上 VPN peering 或多集群服务网格？
> 43. 分区架构的**四个区（PZ / PAZ / OZ / RZ）**分别是什么？为什么「城堡与护城河」在云里失效？
> 44. **零信任八项原则**是什么？服务网格如何支撑零信任？为什么 sidecar 模型无法对平台做出断言？
> 45. 三段 NetworkPolicy（default-deny-all / allow-dns / allow-conference-egress）分别做了什么？「服务网格每条路由规则都要配一条 allow」这句话的含义？
>
> **【第 10 章 收尾与组织】**
> 46. 全书案例从第 1 章到第 9 章的**完整演化时间线**（图 10-1 到 10-9）是什么？
> 47. **康威定律**原文是什么？为什么 API 系统是「社会-技术系统」？
> 48. **Type 1 / Type 2 决策**的区别？为什么「选 API 网关 / 服务网格」是 Type 1 决策？
> 49. 未来三项技术（**AsyncAPI** 异步通信 / HTTP/3+QUIC / 平台化网格+SMI）的核心点是什么？
> 50. 持续学习 API 架构的六条路径是什么？学「用例分享」时必须注意什么偏倚？

> [!tip] 建议的复习顺序（针对考试/面试）
> 1. **先把第 3、4 章的「网关 vs 网格」对照表背下来**（南北向 / 东西向 + 三代网关 + 四种网格实现模式）——这是全书骨架。
> 2. **再攻第 6、7 章**（STRIDE / DREAD / 限流四算法 / OAuth2 四角色与四种 grant / OIDC vs OAuth2）——这是最高频考点。
> 3. **然后第 1、2 章**（REST 约束 / Richardson / OpenAPI 工具链 / 契约测试）——这是设计基本功。
> 4. **最后第 5、8、9、10 章**（发布策略 / 演化模式 / 六个 R / 零信任 / 康威定律）——这是架构师视角的加分项。

---

## 相关笔记

> [!note] 同主题笔记（本库内）
> - [[WebService.md]] —— WebService / SOAP / WSDL 体系，与本书第 1 章的 RPC 谱系、第 8 章的「适配器把 SOAP 转 REST」直接互补。
> - [[JAX-WS]] —— Java 的 JAX-WS 栈，是本书所说「经典 SOA 的重量级技术（SOAP / WSDL / XML）」在 Java 生态的具体落地。
> - [[OpenAPI]] —— OpenAPI 规范本身，本书第 1 章的「规范优先 + 代码生成/校验/mock/变更检测」工具链以此为核心。
> - [[REST]] —— REST 约束与成熟度模型，本书第 1 章的起点。
>
> [!note] 本书内部高频概念索引（按主题）
> - **流量治理**：**API网关** · **服务网格** · [[限流]] · **服务发现** · **零信任** · **mTLS** · **SPIFFE**
> - **规约与契约**：[[OpenAPI]] · **AsyncAPI** · [[GraphQL]] · [[gRPC]] · **契约测试** · **版本化**
> - **安全**：[[OAuth 2]] · **OIDC** · **JWT** · **JWS** · **JWE** · **PKCE** · **SAML** · **STRIDE** · **DREAD** · **CVSS** · **CORS** · **GDPR**
> - **架构方法与组织**：**架构决策记录** · **绞杀者模式** · **康威定律** · [[Kubernetes]] · **Testcontainers** · **OpenTelemetry**
>
> [!warning] 本书**未覆盖**（但常被一起考察）的主题 —— 如实标注，未代为编造
> 以下内容经全文检索确认**在本书中未出现或仅一笔带过**，若需掌握请另找资料：
> 1. **BFF（Backend for Frontend）模式** —— 全文检索无 “Backend for Frontend” / “BFF” 字样。本书第 3 章只讲了网关的**聚合/翻译后端服务**（aggregating and translating backend services，p63）与面向 UI 的 GraphQL，**未展开 BFF 分层**。
> 2. **Problem Details（RFC 7807）错误契约** —— 全文无 “Problem Details” / “7807”。本书的错误处理基于 **Microsoft REST API Guidelines 的错误结构**（状态码语义 + `InnerError`，第 1 章）与 OWASP 视角（第 6 章）。
> 3. **幂等键（Idempotency Key）与重试语义** —— 全文仅在第 3 章 p63 出现一次 “are not idempotent”（讨论网关聚合时后端调用是否幂等），**未把幂等键作为一种错误契约/重试机制来展开**。
> 4. **OAuth 2.1** —— 本书讲的是 **OAuth2（2012 年发布）**，并提到 **RFC 8705（mTLS 客户端认证）**；全书无 “OAuth 2.1” 字样。
> 5. **Webhooks** —— 全文无此词。异步通信只在第 10 章 p234 被概括为 **client-server（如 gRPC）** 与 **client-broker（如 Kafka）** 两类。
> 6. **版本化的承载方式对比表**（URI / Header / Query / 媒体类型 / 无版本演进）—— 本书只在第 5 章 p130-131 给出 **URL 版本（`GET /v1/attendees`）** 与 **Header 版本（`Version: v1`）** 两种，**未给出完整对比表**。
> 7. **AsyncAPI 规范字段** —— 全书仅两处提及（p152、p234），**未给出 channel / operation / message 等规范要素或扩展示例**。
>
> [!warning] 阅读时必须自行修正的原书笔误/矛盾（已在本笔记相应位置标注）
> 1. **Table I-1 / ADR001 Consequences**：原文 “The call to the Attendee service will **not** be out of process…” 中的 **`not` 是多余/笔误**（上下文明确是**出进程**调用），应按 “will be out of process” 理解。
> 2. **第 2 章 OpenAPI 校验 Java 示例**：`OpenApiInteractionValidator … .build` **少了 `()`**，应为 `.build()`。
> 3. **第 6 章 OAS 过度数据暴露 JSON 示例**：`"email", "danny.b@masteringapis.com"` **少了冒号**。
> 4. **第 7 章 scope 表格**：`PUT – /attendees{attendee_id}` **少了 `/`**。
> 5. **第 3 章 Ambassador Mapping 示例**：第二段 `metadata.name: legacy-conference` 与第一段**重名**，疑为笔误。
> 6. **第 8 章内聚类型列表**：该句主语是 “cohesion（内聚）”，却写成了 “systems can be **coupled** in a number of ways”（应为 **cohesive**）。
> 7. **第 2 章手写 stub 的 JSON 错误**（`familyNane` 拼错、重复 `id`、`values` vs `value`）——**这是原书刻意保留的教学示例**，不是笔误；其中第三条是原书承认的**第三处不一致**。
> 8. **第 4 章 Summary 提到「最脆弱的组件通常是控制平面」**，但正文无对应小节——属 Summary 独有补充。
>
> [!note] 书名副标题差异
> 任务给定的副标题为 *“Design, Operate, and Evolve **Robust API Programs**”*；而语料原文（封面 / 版权页 / ISBN 978-1-492-09063-2，2022-10-17 第一版）的实际副标题为 *“Design, Operate, and Evolve **API-Based Systems**”*。本笔记 frontmatter 的 `title` 按任务给定的写法保留，**此处如实标注差异**，以免日后检索时困惑。

