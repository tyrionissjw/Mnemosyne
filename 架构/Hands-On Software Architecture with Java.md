---
title: "Hands-On Software Architecture with Java"
source: "Hands-On Software Architecture with Java.pdf"
author: "Giuseppe Bonocore"
tags:
  - 架构
  - 软件架构
  - Java
  - 微服务
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 994929
---

# Hands-On Software Architecture with Java

> [!note] 原书信息
> Giuseppe Bonocore《Hands-On Software Architecture with Java》，Packt 出版，2022 年 2 月第一版，ISBN 978-1-80020-730-1。全书以 **Java 生态**为主线讲软件架构，覆盖架构师角色、需求、设计方法、开发实践、架构模式、中间件/框架、集成与自动化、云原生、用户交互、数据、横切关注点、软件生命周期、可观测性、Java 新特性。

> [!abstract] 全书主线
> 一条「**从架构师视角横向串起 Java 技术栈**」的链路：先建立**架构师角色与方法论**（第 1 章）→ 把需求管起来（第 2 章）→ 用 UML / ArchiMate / C4 / arc42 把架构画出来（第 3 章）→ 落到**开发最佳实践**：[[DDD]]、[[TDD]]、**BDD**、用户故事地图（第 4 章）→ 选**开发模型**：瀑布 / 敏捷 / Lean / Scrum / [[DevOps]]（第 5 章）→ 掌握**Java 架构模式**：六边形 / 多层 / MVC / 事件驱动（第 6 章）→ 借助**中间件与框架**：JEE/WildFly/Quarkus/MicroProfile（第 7 章）→ 做**应用集成与业务自动化**：EIP / Camel / 协议 / 流程引擎（第 8 章）→ 上**云原生**：12-factor / 微服务 / Serverless（第 9 章）→ 处理**用户交互**：JSP/JFS/SPA/移动/IVR/全渠道（第 10 章）→ 管理**数据**：RDBMS / KV / NoSQL / 文件系统（第 11 章）→ 补齐**横切关注点**：身份 / 安全 / 弹性（第 12 章）→ 走完**软件生命周期**：SCM / 测试 / 部署 / **CI/CD** / 发布（第 13 章）→ 上**可观测性**：日志 / 指标 / APM / 链路追踪（第 14 章）→ 追**Java 新特性**：**Java 17**（第 15 章）。
> 全书的「骨架」是：**架构不是技术清单，而是一套可复用的风格、原则与决策方法**；作者刻意采用「横向（horizontal）」写法，不钻单一技术，而是给出现实世界里做技术选型时的权衡与思路，充当一本架构师的「手册」。

> [!tip] 复习建议
> - 第 3 章（UML/ArchiMate/C4/arc42 四种建模语言与模板）和第 6 章（架构模式对比）、第 9 章（12-factor / 微服务 / Serverless 权衡）是**概念最密**的三章，建议先画对比表再背。
> - 第 4 章（DDD/TDD/BDD）、第 7 章（Quarkus/MicroProfile）、第 8 章（Camel/EIP）、第 13 章（CI/CD/测试分层）偏**工程实践**，重点记命令、注解、依赖、配置。
> - 第 14 章（日志/指标/追踪）和第 15 章（Java 17）偏**速查**，记住关键工具名与特性清单即可。
> - 每章结尾都有 Case studies / Summary / Further reading，是回顾抓手。

---

## 目录概览

| 章 | 主题 | 页码 |
|---|---|---|
| 1 | **软件架构设计**：架构师角色、设计方法、Java 在云原生中的角色 | p6 |
| 2 | **需求工程**：收集、文档化、管理需求（IEEE 标准、Event Storming） | p28 |
| 3 | 通用架构设计技术：UML / ArchiMate / C4 / arc42 / DMN | p60 |
| 4 | 设计与开发最佳实践：[[DDD]] / [[TDD]] / **BDD** / 用户故事地图 | p86 |
| 5 | 最常用开发模型：瀑布 / 敏捷 / Lean / Scrum / [[DevOps]] | p112 |
| 6 | 必备 Java 架构模式：六边形 / 多层 / MVC / 事件驱动 / 大规模演进 | p146 |
| 7 | 中间件与框架：JEE / WildFly / Quarkus / MicroProfile | p180 |
| 8 | 应用集成与业务自动化：EIP / Camel / 格式 / 协议 / 流程引擎 | p226 |
| 9 | **云原生架构**：云模型 / 12-factor / 微服务 / Serverless | p284 |
| 10 | **用户交互**：JSP/JFS / SPA / 移动 / IVR / 全渠道 | p332 |
| 11 | **数据持久化**：关系库 / KV / NoSQL / 文件系统 | p360 |
| 12 | **横切关注点**：身份管理 / 安全 / 弹性 | p382 |
| 13 | **软件生命周期**：SCM / 测试 / 部署 / **CI/CD** / 发布 | p402 |
| 14 | [[可观测性]]：日志 / 指标 / APM / 链路追踪 | p432 |
| 15 | **Java 17** 新特性与版本演进 | p450 |

## 第 1 章 Designing Software Architectures in Java – Methods and Styles（p6）

> [!abstract] 本章主线
> 开篇建立两个全书基石：① **架构是什么**——它是一组贯穿项目生命周期的「风格 + 指导原则」，目标是为项目计划中出现的问题找到优雅解；② **Java 为何仍重要**——尤其在云原生浪潮下，Java 从「应用服务器 + JEE」正转向「fat jar + 云平台托管」。本章用「草图 → 软件组件图」的演进，引出架构图的基本元素，并以一个**移动支付案例**贯穿后续章节。

### 软件架构师：角色与技能（p6）

- **角色定位**：架构师通常是团队里最资深的技术资源，几乎是开发者的**职业进阶**方向（尤其中大型企业）。
- **为何编码能力重要**：不强制，但「写好代码」对完整理解系统整体运作**至关重要**。
- **其他必备软技能**：创造力（creativity）、综合归纳能力（ability to synthesize）、视野（vision）。
- **最关键的却是经验（experience）**：大量不同项目的一手实战、见过好设计及其演化，是架构师的底层资产。
- **解决方案库**：必须积累庞大的「可复用方案库」，避免重复造轮子——我们常以为自己的问题独一无二，其实极少如此。

> [!note] 本书的方法论定位
> 作者刻意采用 **horizontal（横向）** 写法：不深钻单一技术，而是横向讨论众多主题，给出做现实选型时的思路，充当架构师的「**手册（handbook）**」。

### 架构设计在现代开发中是否仍然重要（p6）

- **Agile 被误读**：《敏捷宣言》2001 年发布，但常识性原则常被曲解。作者 2008 年咨询时的玩笑：「Yes, we do agile. We skip documentation and testing.」
- **结论**：无论 DevOps / 敏捷 / 云原生多火，**架构依然重要**。必须花「正确时长」做规划、在需要时回看并坚持明确的原则；否则就是低质量交付或干脆交付不出。

> [!warning] 反直觉点
> 「敏捷/云原生」**不是跳过文档与设计的借口**。测试与文档在现代方法里依旧高度相关（详见第 5 章）。

### 架构设计的类型：从草图到精确建模（p7）

最朴素的草图由 **boxes + lines + labels + arrows** 构成，直觉但易混淆。要表达清楚，必须学会挑选「层级（layers）」与「视角（points of view）」。

#### 勾勒主要架构组件（p8）

| 元素 | 含义 | 细节 |
|---|---|---|
| **Boxes（方框）** | 软件组件 | 可指整个应用，也可指子组件（package / module） |
| **Lines（连线）** | 组件间关系 | 多为 API 通信；也可表示继承或某种分组；可用箭头表示方向 |
| **Layers（层）** | 虚线/点线分组 | 标识逻辑切片：前端/后端、校验/业务逻辑、网络段（intranet/DMZ）、物理数据中心 |
| **Actors（参与者）** | 用户与系统的交互 | 常画成小人，坐在组件（多为前端/UI）上；也可画笔记本/手机，按行业用 ATM、网点、工厂等表示 |

#### 其他架构图类型（p9）

朴素草图常见四类不准确：组件缩放级别不一致（有时是应用、有时是特性、有时是模块）；部分组件特化（如数据库）而其他不特化；混用用例/信息流与静态组件图；部分视角（如防火墙）与其他网络设定不配套。

> [!info] 建议复习原书图表：第 8–12 页 - 图 1.1~1.4
> 核心结论：**没有一种图能覆盖所有关注点**，必须按目标选图——软件组件图讲「模块与交互」，网络架构图讲「DMZ/防火墙/IP」，物理架构图讲「模块到服务器/机房的映射」。

常见架构图清单：

| 图类型 | 关注点 | 典型内容 |
|---|---|---|
| **Software components（软件组件图）** | 模块及其交互（read/write/listen） | 可细化到通信协议与格式，近似 API 文档 |
| **Network architecture（网络架构图）** | 最「科学/详细」的一类 | 网络段（DMZ、INTRANET）、防火墙、IP 编址 |
| **Physical architecture（物理架构图）** | 软件模块 → 服务器部署的映射 | 硬件型号、多数据中心（机架/机房）、存储、虚拟化（VM↔物理）、云/容器部署 |

### Java 在云原生应用中角色的变化（p13）

#### 为何 Java 今天依然相关（p13）

- **人才可得性**：专家众多（PYPL、Tiobe 等榜单佐证）。
- **生态**：库、资源、工具的数量与质量。
- **迁移成本**：把复杂应用从 Java 重写到别的语言可能要数年，且常「没有理由」这么做。
- **一句话**：Java 就是能跑、极其高效、稳定、久经考验、特性丰富，覆盖企业所需的**事务性、遗留集成、可管理性**。

#### Java 在企业环境中的用途（p14）

| 企业分段 | 特征 | 典型技术 |
|---|---|---|
| **Legacy（遗留）** | 运行核心功能 10~20+ 年；文档/测试差、无自动发布、只能在生产测 | Cobol、PL/SQL、批处理脚本、C/C++ |
| **Web / Mobile** | 重客户面、不容宕机；前端多为 SPA（Angular/Vue/React），后端 REST（Node.js 或 Java） | JavaScript + Java |
| **Business apps（业务应用）** | 弱 Web 中心、不对外；多为内部后台流程（CRM、HR、网点管理） | 各异，无统一模式 |
| **BigData** | 资源消耗巨大（数仓/数据湖/AI） | Java/Scala、R（降）、Python（升）、大量 SQL |
| **Middleware / 基础设施** | 粘合其他应用；同步/异步集成 | ESB、SOA、消息中间件、SSO、IdP |

> [!note] 新语言的定位
> Go 在微服务开发、Rust 在系统编程快速抢占份额；但多是同一类别的「演进/新应用」。**唯一明显退潮的是中间件领域的 SOA**，被更轻量方案取代（见第 7 章）。

#### JEE 的演进与批评（p16）

- **贡献**：把事务性、Web 服务、持久化等常用能力**标准化**为一套 API，多厂商协作提供互操作与参考实现，非常成功。
- **问题**：为保长期稳定与跨厂商兼容，**演进慢**；云与模块化应用需要的可观测性、模块化打包、NoSQL 访问成为刚需，标准/委员会跟不上，开发者转向第三方库与非标准做法。
- **组织因素**：项目捐给 **Eclipse 基金会**、发布频率降低，导致平台流行度下降。
- **PaaS/Kubernetes 的冲击**：把应用服务器的集群、服务注册等能力**下放给平台**，JEE 里这些就重复了。
- **容器化矛盾**：容器强调**不可变（immutability）**；而 JEE 服务器被设计成托管多应用、支持热部署/热改配置——方向相反。
- **运行时取向**：应用服务器为吞吐优化（牺牲启动时间）、通用运行时；云原生要**快速启动 + 最小化运行时**。

#### 云原生 Java：fat jar（p17）

- **fat jar / uber jar**：把依赖全部打进一个可执行 jar（桌面领域 2000 年代初就有），与应用服务器「尽量可配置、支持热部署」恰好相反。
- 采用动机（微服务/容器场景）：
  - **Testability**：只要有兼容 JVM 即可本地跑；接口定义清晰时易 mock、做集成测试。
  - **Ease of installation**：交付只需 `.jar` + 配置文件/环境变量。
  - **Stability across environments**：自包含，避免 works-on-my-machine；开发≈生产（仅配置分离）。这与容器理念同源，是微服务采用此法的最重要原因。

#### 容器分层与 fat jar 的矛盾（p18）

> [!warning] 反直觉：fat jar 与容器优化冲突
> 容器靠**分层（layerization）**：基础镜像（OS+JVM）不变，发布时只换最上层的「应用产物层」。fat jar 一旦改动应用（哪怕依赖没变）也得重建整个 jar 并覆盖 JVM 层，导致**数百 MB 反复拷贝、无法被容器运行时缓存**，拖慢发布。
> 「hollow jar」试验把 app 层与依赖层拆分以避免重打全包，但远未普及。

#### Java 微服务生态的新需求（p19）

离开 JEE 后，原由应用服务器提供的能力需自行补齐：

| 需求 | 原因 |
|---|---|
| **HealthCheck** | 没有应用服务器保活；多 artifact 运行，需监控每个微服务、不健康则重启 |
| **Visibility（可见性）** | 想看清组件间的连接网络与流量 |
| **Resiliency（弹性）** | 调用链某处失败不能级联扩散，常用**断路器（circuit breaker）** |

> [!note] 趋势
> **微服务**是架构界突破性创新，开启云原生时代；**Serverless** 把标准化+水平扩展推到极致——把打包/部署全交给平台，开发者只写代码。Java 因编译+JVM 重量在 Serverless 不出名，但正积累动能（第 9 章）。

### 案例研究：移动支付的架构设计（p21）

贯穿全书的 reference case：**某大银行**想做移动支付，用手机通过「手机账单扣费」完成支付。本质是 **client-server**（客户端=移动 App），既要对接企业内部应用，也要对接运营商外部系统。

#### 白板整体架构（p21）

初版白板识别出这些组件（与用户一起的**移动 App**、**CDN** 服务静态资源、**CMS** 配置下发内容、**mBaaS** 移动后端代理、**业务逻辑**、**Session/Cache**、**Database**、报表/数仓、认证、**Transactional Backend**、**CRM**）。

> [!warning] 朴素草图的固有缺陷
> 1. 混用用例（移动用户 + CMS 管理员），箭头只勉强表达；
> 2. 带项目时间线视角（报表/数仓在第一阶段可选）；
> 3. 点名了 SOAP/REST 等协议，但既非 API 规范也非网络拓扑。

#### 软件组件图（p23）

用更结构化方式重画（近似 **C4** 思路，Context/Containers/Components/Code，第 3 章详述）：

| 对比维度 | 白板草图 | 软件组件图 |
|---|---|---|
| 组件集合 | 基本相同 | 基本相同 |
| 用例焦点 | 强（含用户与功能 recap） | 弱，只聚焦架构组件，更不混乱 |
| 项目阶段 | 有 | 无（单一视角更清晰） |
| 协议 | 点名 SOAP/REST | 不点名，只写高层交互（read/write/API call） |
| 技术组件 | CDN 也在 | 保留 DB，跳过 CDN（更适合网络图表达） |

> [!info] 建议复习原书图表：第 21–23 页 - 图 1.7（白板）/ 图 1.8（软件组件图）
> 核心结论：**先粗后精**——草图用来快速划定边界与集成点、踢开详细分析；组件图用来消除不一致、统一视角。

### 延伸阅读（p25）

- Martin Fowler《Who Needs an Architect?》
- Philipp Hauer《Don't Put Fat Jars in Docker Images》

## 第 2 章 Software Requirements – Collecting, Documenting, Managing（p28）

> [!abstract] 本章主线
> 需求是架构的「原料」。本章给出一条**需求生命周期**：Gathering → Vetting → Analysis → Specification → Validation（可回环迭代），并配套一组**发现技术**（Lean Canvas、Event Storming、问卷、原型、A/B 测试、BI）与**规范标准**（IEEE 830-1998 / ISO-IEEE-IEC 29148）。本章不依赖具体语言，是「软技能」章。

### 引言：需求工程的隐喻（p28）

- **比喻**：算法像菜谱（recipe），而一条软件需求像在餐厅「点的单」——但需求的生命周期更长（要测试、演化、修 bug），不像点餐那样时间盒化。
- **痛点**：常因「谁是需求 owner 不清楚」「里程碑早于范围定义就立下」而仓促开工；软件是无形品，预算审批比建桥更随意，导致项目在未定义完需求/可行性/架构时就被批准——**固有坏实践**。
- **价值**：做好需求收集与文档化，能提升软件质量、理解业务语言、跑起互动式收集会话（如 Event Storming），并在受监管行业（政府/医疗）满足国际标准硬约束。

### FAB：Feature / Advantage / Benefit（p30）

业务方与技术方语言不同，用 **FAB 框架**搭桥：

| 层 | 含义 | 数量关系 |
|---|---|---|
| **Feature（特性）** | 产品固有能力，与「能做什么」强相关 | 直接对应技术实现 |
| **Advantage（优势）** | 用该特性「能得到什么」 | 一个 Feature 可对应多个 Advantage |
| **Benefit（收益）** | 想要该特性的最终理由（再抽象一层） | 一个 Feature 可对应多个 Benefit |

> [!note] 移动支付实例
> Feature=用生物识别（指纹/face ID）授权支付 → Advantage=不用输 PIN/密码、只需一触 → Benefit=支付更快更易**且**更安全（不会被盗 PIN）。业务人员通常从 Benefit/Advantage 倒推，技术方则从 Feature 正推；FAB 还能帮助**按亲和性聚类需求**与**按收益优先级排序**。

### 需求的特征（p32）

一条「有效需求」必须具备：

- **Consistent（一致）**：不与其他需求/既有功能冲突；若有意冲突（移除旧功能），新需求须显式覆盖旧需求。
- **Implementable（可实施）**：可行 + 在合理时间/成本内；要考虑当前项目上下文（创业公司 vs 大企业不同）。
- **Explicit（明确）**：不留解释空间；建议用表格、流程图、界面原型辅助自然语言，用祈使动词、明确数量、不用隐喻。
- **Testable（可测试）**：能转成测试用例，最好可自动化；QA 补校验/失败/错误处理，安全团队测恶意输入（如 SQL 注入）。

### 需求的类型（p32）

| 类型 | 定义 | 示例 |
|---|---|---|
| **Functional（功能性）** | 系统的业务特性、预期行为、要覆盖的用例 | 用户用账号查 profile |
| **Non-functional（非功能性）** | 不绑定具体用例，但系统正常工作所必需 | 性能、安全、可移植性 |
| **Constraints（约束）** | 隐式但强制的外部因素/既成事实 | 法律（GDPR）、行业标准（银行/支付）、OS/浏览器兼容 |

> [!warning] 非功能需求常被忽视
> 非技术员工常忽略安全（会话、未认证用户、登录处理）与性能目标，或给出不切实际的指标。**提前协商并约定预期结果**是防止后期返工的关键。

### 需求生命周期（p34）

每个阶段产出是下一阶段输入，路径可非线性（回环）：

| 阶段 | 做什么 | 产出 |
|---|---|---|
| **Gathering（收集）** | 访谈、草图、头脑风暴、便签、Event Storming；自由流动 | 非结构化需求清单（甚至只是拍墙照） |
| **Vetting（审查）** | 粗析、分类、去重、解决矛盾；常与上一阶段来回 | 仍是清单，但已抛光 |
| **Analysis（分析）** | 深挖影响、完整性（输入范围/边界/校验）、优先级、粗略成本 | 更稳定、精简的子集 |
| **Specification（规范）** | 正式文档化，全程可访问可更新 | 每个需求被登记（文档或工具） |
| **Validation（验证）** | 与用户复核是否覆盖需求，可能回退到 Gathering | 同规范格式，但内容有调整 |

> [!info] 建议复习原书图表：第 36 页 - 图 2.1 软件需求生命周期
> 核心结论：**需求规范本身就是一条独立工作流**，随项目迭代演化，而非软件生命周期里一个一次性的阶段。

### 发现与收集需求（p37）

「房间里的正确的人」：资深技术（lead architect，给可行性/估算）、企业/业务架构师（评估对全局影响、复用既有方案）、质量工程师（把需求转成可测用例）、安全专家（早期评估安全影响）。

#### Lean Canvas（p38）

- 源自创业圈，**Ash Maurya** 在 **Business Model Canvas（Alexander Osterwalder）** 基础上简化而来；一页模板，把商业idea转成解决方案需求。
- 九个板块（按填写顺序编号）：

| # | 板块 | 问题 |
|---|---|---|
| 1 | Problem | 客户用产品解决什么问题 |
| 2 | Customer Segments | 理想用户是谁 |
| 3 | Unique Value Proposition | 与替代方案有何不同 |
| 4 | Solution | 产品如何解决第 1 点的问题 |
| 5 | Channels | 如何触达目标客户 |
| 6 | Revenue Streams | 如何赚钱 |
| 7 | Cost Structure | 建/宣/维成本 |
| 8 | Key Metrics | 监控项目健康的关键数字 |
| 9 | Unfair Advantage | 别人无法复制/购买的优势 |

> [!tip] 用法
> 便签贴白板、团队共创，事后聚类去噪；聚焦「整体可行性」而非功能清单，常用来给投资人做 elevator pitch。

#### Event Storming（p40）

- 由 **Alberto Brandolini** 提出，敏捷互动式发现/设计业务流程与领域；跨团队（业务+IT，可加安全/UX/测试）。
- 物理房间用「墙 + 便签」，步骤：
  1. **Domain Event（领域事件，橙色）**：按时间顺序贴墙上（如「收款人被选定为」）。
  2. **Command（命令，蓝色）**：导致事件的用户交互（如「用户从列表选收款人」），贴事件旁。
  3. **User/Persona（用户，黄色）**：执行命令的人，贴命令旁。
  4. **事件由事件产生**：直接贴在一起（如「选定收款人加入最近联系人」）。
  5. **外部系统（粉色）**：与外部系统交互（如 CRM 识别收款人），贴相关事件旁。
- 收获：共享理解、**聚类出 aggregate（聚合，关联第 4 章 DDD）**、可视化瓶颈与状态间不明链接。通常迭代进行。

#### 其他发现实践（p42）

| 技术 | 适用 | 要点 |
|---|---|---|
| **Questionnaires（问卷）** | 细化已浮现的idea/用例 | 封闭路径，不适合从零开始；适合头脑风暴之后 |
| **Mockups / PoC** | 让非技术干系人尽早接触产品 | 廉价原型/假界面；现代可演进为 alpha 发布、缩短反馈环 |
| **A/B testing** | 生产环境由用户驱动演进 | 多方案上线测表现，最优存活；细节是魔鬼（成本高，常只改细微差异） |
| **Business Intelligence** | 补全/验证视角 | 调研、竞品分析、市场研究；用于 Validation 阶段 |

### 分析需求（p43）

#### 一致性与可行性（p44）

定性逐条交叉核对；抓大矛盾与明显不可行的需求；小妥协即可可行（如实时全量交易列表不可行 → 只显示去年子集或延迟几秒）。

#### 明确性与可测试性（p44）

更系统化：每条需求须以「可判断是否已完成」的方式表达 → **可测试、最好可自动化**；测试明确性引出**完整性**（接受后所有路径都要覆盖，包括 default case）。

#### 非功能需求与约束（p45）

不必也不可能列出全部；但**安全**（会话/未认证用户/登录）与**性能**（约定目标值）对实现影响大，必须在分析阶段考虑，并可带入项目规划（预算/时间约束驱动路线图）。

### 按 IEEE 标准规范需求（p45）

#### IEEE 830-1998（SRS）（p46）

- SRS（Software Requirement Specification）模板。需求规范须满足：**Correct / Unambiguous / Complete / Consistent / Ranked（重要性或稳定性）/ Verifiable / Modifiable / Traceable**。
- 新增概念：**Ranking**（essential / conditional / optional + stability 稳定性）；1998 年就显得「未来主义」地建议用 prototype 辅助收集。
- 建议 SRS 目录：① **Introduction**（scope、purpose、acronyms）；② **Overall description**（约束、外部接口、目标用户技能、产品功能概览）；③ **Specific requirements**（输入+校验、输出、内部计算/算法、DB 设计、对象设计、安全）；④ **Supporting information**（TOC、索引、附录）。

#### ISO/IEEE/IEC 29148（p48）

- 830-1998 的超集，新增 **Verification（验证）** 章节——为 SRS 每个元素定义测试策略。
- 另建议 4 个交付物：
  - **Stakeholder Requirements Specification**：业务视角。
  - **System Requirements Specification**：与被集成系统的技术交互（领域、输入输出）。
  - **System Operational Concept**：用户视角（操作、策略、约束、用户类别、运行模式）。
  - **Concepts of Operations（可选）**：系统整体如何契合客户业务战略（投资计划、业务连续性、合规）。

> [!tip] 实践建议
> 即便不用该模板/粒度，也应把同等信息作为参考提供——标准文档是「完备且详尽」的标杆。

### 收集需求：格式与工具（p49）

#### 需求数据字段（p49）

- **静态属性**：`ID`（唯一，可命名约定或自增）、`Description`、`Precondition`、`Essential`（must/should/nice）、`Priority`、`Source`（最好有名确 owner）、`Group`、`Parent`（可选层级）。
- **跟踪属性**：`Status`（UNASSIGNED/ASSIGNED/DEVELOPMENT/TESTING/COMPLETE）、`Owner`、`Target release`、`Blocker`、`Depends on`。

#### 电子表格 vs 专用工具（p50）

| 维度 | 电子表格/文档 | 专用工具（Jira/Redmine/DOORS） |
|---|---|---|
| 适用 | 小团队/早期 | 大团队/长周期 |
| 优势 | 非技术人熟悉、易上手 | 中央仓库（单一事实源）、审计、通知、报表、校验、SCM 集成 |
| 代表 | Excel | **Jira**（缺陷跟踪起家，可插件扩展）、**Redmine**（开源、自定义字段、关联 Git、甘特）、**IBM Rational DOORS**（商用、中大型、Rational 套件，曾贡献 UML） |

> [!note] 作者结论
> 常见路径是先表格后工具；但**只要有条件就强烈建议上专用工具**——实时中央仓库避免文档来回不同步。

### 验证需求（p53）

- 常被忽略但极重要：所有文档须由干系人**正式 sign-off**。业务确认收益达成，技术确认特性已正确映射为可实施需求。
- 该签字点可视为项目**真正启动**的节点；但之后设计/规划时产品仍会被重塑（可能只实现部分特性）。

### 案例：移动支付 P2P 需求（p53）

- **单需求演化实例**（以「生物识别授权支付」为例走完 5 阶段）：Gathering（草图/ mockup，争论 swipe/PIN/faceID/OTP/指纹）→ Vetting（丢弃 OTP，faceID+指纹归为 biometric）→ Analysis（无硬件时降级 PIN？未授权/无网络/成功后怎么办？引出上下文广告）→ Specification（IEEE 或电子表格，穷举坏路径/边界）→ Validation（全员复核，可能触发新讨论）。
- **Lean Canvas 实例**：Problem=支付繁琐需现金/卡；Customer=有不太旧手机的人（跑步者/午休白领）；UVP=一触安全支付；Solution=生物识别 App；Revenue=手续费+消费画像；Key metrics=活跃用户/日交易数/均额。
- **Event Storming 实例**：识别出 **Identity Management（IDM）** 与 **Backend（余额/交易）** 两个系统；命令/领域事件需迭代以测试 unhappy path 并定义 aggregate。
- **需求电子表格**：从几张便签可派生大量带 precondition 的需求行；是否列全路径看是否有特殊动作（重试/帮助），单纯报错可放测试/验收文档。

## 第 3 章 Common Architecture Design Techniques（p60）

> [!abstract] 本章主线
> 把「草图」升级为「可分享、可理解的架构产物」。依次遍历四种建模体系：**UML**（OO 建模老标准）、**ArchiMate**（企业架构 + TOGAF）、**C4**（轻量、Agile 友好、靠 zoom 分层），以及垂直领域的 **BPMN / DMN / arc42**。选哪种取决于受众与范围。

### marchitectures：营销式示意架构（p60）

- 词源 = **marketing + architecture**；本质是被打磨过的第一章白板草图（同样含糊、不完整、视角混杂）。
- 用途：向预算 owner / 投资人 **pitch 方案、换取赞助与预算**；配合 UI mockup、市场调研、行业趋势。
- **现实**：真实架构往往只部分长这样——细节（认证方式、第三方集成）留到后面再填。

> [!warning] marchitecture ≠ 真实架构
> 它刻意不写技术细节，只为「看起来 rock-solid 又灵活」。别把它当设计文档。

### 熟悉 UML 表示法（p61）

- UML 是 IT 历史级综合标准，面向 **OO 系统建模**；独立于开发方法论（Agile/DevOps 也能用）；除图形外还定义**语义**（人/机都可理解）。
- 三大构建块：**Things（事物）/ Relationships（关系）/ Diagrams（图）**。

#### UML 三大构件（p63）

| 构建块 | 子类 | 说明 |
|---|---|---|
| **Things 事物** | Structural（类、接口）、Behavioral（消息、动作）、Grouping（包）、Annotational（注释） | 抽象系统概念的核心实体 |
| **Relationships 关系** | Dependency / Association / Generalization / Realization | 建模事物间链接 |
| **Diagrams 图** | Structural（静态结构）/ Behavioral（对象交互） | 有意义的「事物集合」，本质是图 |

**四种关系**要点：

| 关系 | 含义 | 移动支付示例 |
|---|---|---|
| **Dependency（依赖）** | client-supplier，supplier 改变 → client 须改 | `PaymentService` 方法变更 → 使用它的 `BackendAPI` 须改 |
| **Association（关联）** | 一个对象持有另一个的引用 | `PaymentTransaction` 关联 `User`（每笔支付≥1 个用户） |
| **Generalization（泛化）** | 父子/继承 | `MobilePayment` 是 `PaymentTransaction` 的子类型 |
| **Realization（实现）** | 接口-实现契约 | `IPaymentService` 接口 + `MobilePayment` 实现 |

#### 类图 Class diagram（p64）

- 由类（字段+方法）、类间关系、接口、继承组成；**强调 multiplicity（多重性，如一对多）**，类似 ER 图。
- 用于突出架构的一个子集（某用例/子域），而非全量。

#### 时序图 Sequence diagram（p65）

- 交互图的一种：对象排成一行，各带**生命线（lifeline）**垂直线；交互画成横穿生命线的水平线。
- 条件/循环/并行用**带 tag 的框**表示：`opt`（可选/if）、`par`（并行/多线程）、`alt`（if-else）、`loop`；`ref` 用于拆分子图；自调用画成曲线。

> [!info] 建议复习原书图表：第 65–66 页 - 图 3.3（类图）/ 图 3.4（时序图）
> 核心结论：**类图标静态结构，时序图标时间序的交互**；时序图用框+tag 表达控制流，是把功能拆成小操作的好工具。

### 探索 ArchiMate（p67）

- 面向**企业架构**的建模；范围比纯软件更广（整个企业技术景观 + 业务流程）。荷兰 2000 年代初创建，后由 **The Open Group**（也管 TOGAF、SUS/POSIX、SOA、XA）治理。

#### Core Framework：3 层 × 3 面（p68）

- **3 层（Layer，自上而下由抽象到具体）**：Business（对外能力/流程/事件/功能）→ Application（向 Business 提供能力的软件组件）→ Technology（支撑软硬件与通信）。
- **3 面（Aspect，按在活动中的角色分类）**：Active Structure（发起动作：actor/device/component）、Behavior（动作本身）、Passive Structure（被动承受动作的对象，如数据对象）。

#### Full Framework（p69）

在 Core 上扩展：

| 新增层 | 位置 | 作用 |
|---|---|---|
| **Strategy** | Business 之上 | 把业务功能/用例关联到战略目标 |
| **Physical** | Technology 子集 | 物料、物理对象、设施 |
| **Implementation and Migration** | — | 建模实施/迁移的过渡阶段 |

另加第 4 面 **Motivation（动机）**：用 value / goal / stakeholder 表达架构选择背后的战略理由。

#### 语言树（p70）

`model`（概念集合）→ `concept`（element 或 relationship）→ element 可映射到层（Behavior/Active/Passive，也可属 Motivation），可组合（composite）。relationship 分 Structural / Dependency / Dynamic / Other；**Relationship connectors** 用 And/Or 逻辑连接同类关系。

#### ArchiMate vs UML（p72）

- UML 严格围绕 OO；ArchiMate 不绑定范式。
- ArchiMate 显式定义 Business 层与 Motivation/Strategy（UML 一般没有）。
- UML 是一组**固定图**；ArchiMate 是**组件/面的调色板**，用来按需构建 view/视点。

#### ArchiMate vs TOGAF（p73）

- **TOGAF**：完整框架，标准化「定义/建模/实施架构」；核心是 **ADM（Architecture Development Method）**——8 步 + 预备阶段 + 需求收集。
- 互补：TOGAF 无表示法、ArchiMate 无流程；ADM 各阶段可映射到 ArchiMate 层（Phase B 业务架构→Business 层；Phase F 迁移规划→Implementation and Migration 层）。

### C4 模型（p73）

- 轻量，Simon Brown 2006 年创建，2018 年 CC 许可上线；受 UML 启发但更 lean，**Agile 团队最爱**。关键词 = **zoom（缩放）**。

#### 四个层级（p73）

| 层级 | zoom | 内容 |
|---|---|---|
| **Context（上下文）** | 最外 | 系统画成一个 box，展示与用户/其他系统的交互 |
| **Container（容器）** | 下一层 | 可**独立部署/启停**的东西（后端应用、DB、文件系统） |
| **Component（组件）** | 再下一层 | 一组代码（若干类）实现某功能；未必一对一映射 Java package |
| **Code（代码）** | 最深，可选 | 直接表示源码；通常用 UML 类图；难维护 → 尽量自动生成 |

#### 元素与补充图（p75）

- **元素**：Software system（顶层中心）、Container、Component、Relationship（带文字说明+协议）、Person（人）。
- **不规定图形/配色**，只要求一致（同一元素同形状）、每图加图例、尽量注释。
- **补充图**：System landscape（整个企业上下文）、Dynamic（编号交互，类似时序图但更不刻板）、Deployment（容器→基础设施：物理机/VM/Linux 容器）。

> [!note] 对比记忆
> UML 重「固定图 + 语义」，ArchiMate 重「企业层/面 + 视点」，C4 重「zoom 分层 + 轻量」；三者覆盖从代码到企业的不同粒度。

### 其他建模技术（p77）

#### BPMN（p77）

- **OMG** 维护（同 UML），ISO 认可；专攻**业务流程建模**，类似 UML 活动图但符号不同。目标：业务与 IT 的共同语言，业务人员画的图可直接导入 BPMN 引擎执行。
- 四类构件：flow objects（**task** 通用活动、**start/end 事件**、**gateway** 条件/并行分支）、connecting objects（sequence/message/association）、swimlanes（按 actor 分组）、artifacts（注释等）。

#### DMN（p78）

- OMG，比 BPMN 年轻；是 BPMN 的**补充**——专攻**业务规则**（常作为 BPMN 的一个 task）。核心是**决策表（decision tables）** + **FEEL（Friendly Enough Expression Language）**。

#### arc42（p79）

- **不是建模语言**，而是**模板/脚手架**——指导「架构文档该记什么、怎么记」。由 Dr. Peter Hruschka 与 Dr. Gernot Starke 创建，开源、商用免费。
- 章节含 introduction、runtime view、cross-cutting concepts、**architectural decisions（架构决策）** 等；用 UML/C4 的内容去填。

> [!tip] 实践建议
> UML/C4 类图贴近代码、难维护；作者折中：**不必全量文档化**，但至少手绘核心类与接口，便于影响分析与重构；可用 IDE / Maven 插件**自动生成**类图。

### 案例：移动支付的图（p79）

- **UML 类图**：`MobilePayment` 是 `Payment` 的子类（泛化）；`Payment` 实现 `Auditable` 接口（实现）；`Payment` 关联 `User`，多重性「1 用户 → n 笔支付」（类似 ER 表关系）。
- **C4 四级**：Context（系统是大 block，标外部系统/参与者/协议）→ Container（虚线框内可独立部署的进程，如事务后端）→ Component（业务逻辑容器内拆出 Mobile Application Backend / Data Mapper / Integration）→ Code（用前面的 UML 类图作为 Data Mapper 的部分 code 图，闭环）。

## 第 4 章 Best Practices for Design and Development（p86）

> [!abstract] 本章主线
> 把架构「落到代码」的几种经典技法：**DDD**（Eric Evans 2003，应对「软件核心的复杂性」）、**TDD**、**BDD**、**用户故事地图 + Value Slicing**。DDD 偏架构（领域建模、分层、限界上下文），TDD/BDD 偏日常驱动开发，故事地图偏发布规划——三者互补而非替代。

### 理解 DDD（p87）

- 来源于 Eric Evans 2003 年同名书（副标题 *Tackling Complexity in the Heart of Software*）；背后支撑了微服务等现代方法。
- 核心思想：让软件模型**镜像真实世界问题**；提供一套模式/最佳实践的「工具箱」。复杂域效果最好，小项目可能过度工程；可部分采纳。

#### 贫血领域模型 anemic domain model（p87）

- Martin Fowler 定义的**反模式**：对象只有数据 + getter/setter，行为全塞进独立的 service 对象 → 滑向「过度设计的面向过程」。
- 简单 CRUD（直曝表）尚可；模型一大就暴露问题：数据对象雷同、service 方法膨胀、兼有过程式与 OO 的缺点而无其优点。DDD 追求的恰是**富行为的 OO 设计**。

#### 通用语言 ubiquitous language（p88）

- 业务方（领域专家）与开发者之间的**共享词典**，是 DDD 首要概念；建议用 **UML 类图 + 书面文档**承载，但格式不限。
- 一旦达成共享理解（可能多轮），必须**严格遵守**：在代码、分析文档、测试计划、会议中一致命名；核心是「如何恰当地命名模型中的概念」，而非 Java 类或业务流程本身。

#### 分层架构 layered architecture（p89）

把应用分成**松耦合的层**，领域模型放在其中一层，技术细节封装在其他层，避免技术变更（查询优化/UI 改动）污染领域模型。常见四层：

| 层 | 职责 | 备注 |
|---|---|---|
| **Presentation 表现层** | 向用户呈现/收集数据；含机器间交互（API 调用） | 移动 App 属此 |
| **Application 应用层** | 无状态代理、无业务逻辑；协调表现层与下层 | 可存会话、做基本编排（聚合/排序）；**可选**，但省略会紧耦表现层，滥用会渗入业务逻辑 |
| **Domain 领域层** | DDD 核心；完整业务模型（对象/状态/行为） | 不依赖邻近层以保持技术独立 |
| **Infrastructure 基础设施层** | 各层「胶水」；持久化等用原生协议/库 | 经典功能：persistence |

> [!warning] 层 ≠ 部署单元
> 这种分层只是「职责分组」，不要求每层各自部署为独立进程/制品。

#### 领域模型 domain model（p91）

领域模型是贫血模型的反面，强调对象的**表达力与行为**。四大构件：

##### Entities（实体，p92）

- 关键词 = **identity（身份）**：有身份与贯穿生命周期的历史。
- 例：人（同名同姓≠同一人，用税号/账号区分）；银行账户（IBAN 可能因合并变更 → 是否用 UUID 桥接，取决于领域）。
- 身份独立于属性值；即便持久化后再加载，仍指向现实同一对象。

##### Value objects（值对象，p93）

- 字段里的**数据**比身份重要；只搬运信息，易共享/拷贝/复用。例：地址。
- **必须不可变（immutable）** → 多线程免锁、传参安全、生命周期好管。
- 比实体轻且安全，可内嵌于实体（person → address）；但**只用值对象会退回贫血模型**，需平衡。

##### Services（服务，p94）

- 不属于任何单一对象的**横切行为**（涉及多类型或含糊）。例：P2P 支付放付款方还是收款方都不合适 → 抽成 `PaymentService`，作为领域整体动作，并桥接基础设施层 CRUD。

##### Aggregates（聚合，p94）

- 本质是**事务边界**：按数据变更把 entities/value objects 编成组，作为整体看待。
- 有 **root entity（根实体）** 作为唯一入口，所有变更须经 root；天然映射到 **DB 事务**。构造复杂 → 引出 Factory 模式。

#### DDD 模式（p95）

##### Factory（工厂）

- 用工厂（而非构造函数）**编程式控制对象/聚合的创建**；在 root 上调工厂可协调创建 root + 关联对象，并对创建施加**事务性**；也可从 DB 重建对象。

##### Repository（仓储）

- DDD 里的「登记处」，保存已实例化/持久化对象的引用；提供 add/remove/find。
- 作为 **domain ↔ infrastructure 的桥梁**，隐藏持久化实现（可在 infra 层用复杂/厂商专属查询包装成有领域含义的操作，甚至从外部 web 服务取数）。

#### 限界上下文 Bounded Context（p96）

- 每个领域模型周围的**边界**；边界内 **ubiquitous language 才有效**（比喻：国家 ↔ 官方语言）。
- 通常归属一个团队，含代码子集 + 技术子集（一组 DB 表）；两个 BC **不能共享对象、不能互调任意方法**，须走定义好的接口。
- **Context Map** 在 BC 间做概念翻译，四种模式：

| 模式 | 关系 | 要点 |
|---|---|---|
| **Shared kernel（共享内核）** | 共享模型子集 | 直观但难维护（双方须同意改动、回归风险高） |
| **Customer supplier（客户-供应方）** | 非对称 | supplier 拥有接口、customer 提需求；同步简化但优先级冲突仍在 |
| **Conformity（遵从）** | 非对称 | customer 完全采用/导入 supplier 子集模型，**不能改**共享模型 |
| **Anti-corruption layer（防腐层）** | 翻译层 | 在 BC 间设「DMZ」翻译层，防止对象/行为泄漏；**常用于对接遗留系统** |

> [!warning] DDD 三大常见错误（p97）
> 1. 退回**贫血领域模型**（最主要）；2. 技术考量（尤其持久化层）渗入领域，照抄 DB 表结构；3. **不与领域专家协作**就自行建模。

### TDD（p97）

- 核心：**没有测试覆盖的代码不应存在**。倒置顺序——先写测试用例（初始必然失败/调空函数），再实现到全绿。
- 不保证质量/优雅（甚至可以硬编码骗过测试）；但副产品是「无法跳过测试」。
- 注意：外部系统用 mock（代表性下降）；UI/设备难自动化；feature 间有依赖 → 用 setup/teardown 结构化；**粒度要从「测代码段」转向「测应用行为」**——引出 BDD。

### BDD（p99）

- 扩展 TDD 并借用 DDD 概念；工作流相同，但**改变测试写法**：聚焦用例的「预期行为」而非单函数；用 ubiquitous language 描述行为，使业务用例 ↔ 自动化测试显式映射。

**用户故事结构（BDD 同款）**：
- `As a <角色>` → `I want <功能>` → `So that <收益>`

**场景（= 验收标准，可转自动化）**：
- `Given <初始条件>` → `When <发生某事>` → `Then <预期结果>`

> [!note] 价值
> 对非技术人员可读，对技术人员易转自动化；从行为规格反向驱动实现，给业务直接反馈「哪些用例已完成」。

#### DDD vs TDD vs BDD（p100）

- **DDD** 偏建模/架构（模块化、分层、团队如何协作）；**TDD/BDD** 偏日常开发驱动、保证可测试性与覆盖。DDD 不是 TDD/BDD 的前提。

### 用户故事地图 user story mapping（p101）

- 给 product backlog「加维度」，把用户故事放进上下文来规划发布；被称为「类固醇版 backlog」。
- 顶层是 **user story**（As a/I want/So that），按**重要性与时间顺序**横排；每个 story → **tasks/activities**（子特性）→ **subtasks**（更易映射代码）。
- 不必给 task 排优先级（迟早都要做），而是给 **subtask 排优先级**，逐发布提升每个 task 的完整度。

#### Value slicing 与 MVP（p102）

- **Value slicing**：挑若干 subtask（部分实现 tasks→stories）组成一个发布，渐进交付价值，面向 **MVP**。
- **MVP（最小可行产品）**：最大化价值/ROI，同时最小化构建风险与投入；低投入低风险却可能大受欢迎；含「有意义的特性子集」——太多浪费、太少不能代表完整产品；核心是尽早从早期用户拿反馈。

### 案例：移动支付（p103）

- **领域模型**：`User`（实体）、`Payment`（实体，监管须唯一标识每笔）、`PaymentService`（P2P 支付桥接 infra CRUD）、`ExchangeRate`（值对象：不可变、货币符号+汇率，可多支付共享）。
- **分层**：Presentation（移动 App 视图子集）↔ Application（无状态代理，依赖 Domain）↔ Domain（ubiquitous language 主导，不依赖邻层）↔ Infrastructure（`UserRepo` 中介 IDM/DB/CRM，`TransactionDataAdapter` 抽象 DB/遗留；Presentation 不直接连 Infra，全经 Application）。
- **BDD**：用户故事「Making a payment」+ Given/When/Then 场景（注册→登录→选支付→输收款人/金额→点支付→创建交易+发通知）。
- **Value slicing**：Release 1 = 建用户、登录（非社交）、支付（无通知），无找回密码/争议；Release 2 = 补全找回密码 + 争议处理。

## 第 5 章 Exploring the Most Common Development Models（p112）

> [!abstract] 本章主线
> 把开发模型按「结构化程度」排成光谱：**Code and Fix（无政府）→ Waterfall（顺序）→ Agile（宣言/原则）→ Lean（消除浪费）→ Scrum（角色/事件/制品）→ DevOps（你构建你运维）**。核心课：**没有银弹**，方法论只是给项目定节奏与职责切分的建议，技术债/质量/排期终究是团队的责任。

### Code and Fix（p112）

- 根本不是模型，近似「无政府」：跳过需求/架构/建模，**直接写代码，出错再修**。
- **缺点**：产生技术债（technical debt）、在无效功能上浪费精力、协作困难（aka cowboy coding）、难以估算。
- 仍普遍的原因：小团队无专职角色、缺技能、缺时间（借口）。
- 仅对**不需维护演进的小原型/短寿命项目**可部分正当化。

> [!warning] 方法论不是成功保证
> 用 Scrum/DevOps 不等于能避开技术债；能否正确落地、不遗留技术债/质量/排期问题，是项目团队（及架构师）的责任。

### Waterfall 模型（p113）

- 结构化、**顺序**模型：每阶段在前一阶段结束后才开始。源于建筑/制造业 PM，由 **Winston Royce** 文章提出，被美国国防部正式认可。
- 五个阶段：**Requirement management**（规格完成并经正式接受才进下一阶段）→ **Analysis/design**（需求→解决方案架构，交付蓝图/图/伪代码须被正式接受）→ **Implementation**（写代码）→ **Testing**（贯穿整体，通常指用户验收测试 UAT）→ **Operations/maintenance**。

| 优点 | 缺点 |
|---|---|
| 阶段清晰 → 易规划；顺序流动 | 缺乏灵活性：须完整收集需求+设计才能动手（现实罕见） |
| 鼓励团队间正式交接 + 阶段验收 → 强控制 | 软件直到实现完才被看到/测试 → 反馈极晚（可能太晚） |

> [!note] 演化
> 后续变体通过缩短反馈环、阶段间回跳（实现中加需求、测试中管缺陷）来缓解，但更灵活的方法论已成主流。

### Agile 方法论（p116）

- 「星系」级最佳实践集合；官方起点是 **2001 年《敏捷宣言》**。
- **四价值观**（左侧自由 vs 右侧纪律，宣言强调「右也有价值，但更看重左」——**不是无政府**）：
  1. 个体与交互 > 过程与工具
  2. 可工作软件 > 详尽文档
  3. 客户协作 > 合同谈判
  4. 响应变化 > 遵循计划
- **前提**：客户（付费方）须知情并愿意参与，否则无法采用 Agile。

**十二原则要点**（p117）：最高优先级是**早期且持续交付**有价值软件；欢迎变更需求（即便晚期）；**频繁交付**（数周~数月，偏好更短）；业务与开发每日协作；围绕有动力的个体构建、信任他们；**面对面**是最高效沟通；可工作软件是进度首要度量；可持续节奏；持续关注技术卓越与好设计；**简洁——最大化未完成的工作量**；最佳架构/需求/设计出自自组织团队；定期反思并调整。

### Lean 软件开发（p119）

源自 **Toyota Production System**（作者 Mary Poppendieck 有制造业背景）。四大要点：

#### 消除浪费（p119）

浪费 = 消耗资源却不给成品带来价值。七类浪费：

| 浪费 | 说明 |
|---|---|
| **Partially done work（半成品）** | 未发布功能累积代码却无用户价值；Ron Kohavi 论文：仅 1/3 功能有正向影响 |
| **Extra Processes（多余流程）** | 官僚/审批；可简化或自动化（如用自动化测试替代手工答安全问卷） |
| **Extra features（多余功能）** | 无脑堆叠/顺手加没人要的功能 → 维护负担与潜在 bug |
| **Task switching（任务切换）** | 上下文切换耗时（环境/规范/团队动态） |
| **Waiting（等待）** | 环境就绪、分析完成等；自动化缓解技术等待 |
| **Motion（流转）** | 团队间交接（不仅工件还有知识）越多越浪费 |
| **Defects（缺陷）** | 提升测试覆盖（含代码分析）以早发现有 bug |

> [!tip] 工具：Value Stream Mapping
> 纸笔画出「需求从构想→生产发布」的所有步骤与**等待时间**（time to market）；通常发现多数时间耗在等待/浪费上，再用执行赞助去简化审批、自动化手工步骤。

#### 尽可能晚决策（p121）

- 推迟昂贵/难逆转的决定，等更多信息；Knuth 名言「**过早优化是万恶之源**」。
- 手段：用 stubs 替代真系统、模块化选项、feature flags；避免规划数年，近期细、远期粗。

#### 尽快交付（p121）

- 小批量交付、固定发布节奏、**push → pull**；关键是**别让团队过载**，留余量提升效率。

#### 优化整体（p122）

- 别只优化子环节而损全局（如砍测试→修 bug 更久；压缩磁盘→读取更慢）。

#### 优缺点（p122）

- 优：更灵活、团队自由度、反馈环更短（更快 time to market）。
- 缺：是原则集而非结构化方法 → 结果不可预测；不适合低成熟度团队；大项目难追踪全局；晚决策可能导致返工。

### Scrum（p123）

- Ken Schwaber & Jeff Sutherland 1995 年论文；与敏捷宣言关联。**all-or-nothing**：接受并实践所有关键组件。橄榄球 scrum = 跨职能凝聚团队。

#### 团队三角色（p124）

| 角色 | 职责 |
|---|---|
| **Development team** | 扁平（无层级）、跨职能（含安全/DBA 等）；技术选择自主，**整体**对结果负责 |
| **Product Owner** | 掌控节奏；从 Product Backlog 选项、定优先级、最大化吞吐 |
| **Scrum Master** | Scrum 的赞助者/导师；移除阻碍；**须与 PO 不同人** |

#### Scrum Events（p126）

| 事件 | 要点 |
|---|---|
| **Sprint** | 递归迭代，time-box **2–4 周**，目标固定，mini-project |
| **Sprint planning** | 全员从 Product Backlog 选 Sprint goal → Sprint Backlog |
| **Daily Scrum** | 每日 **15 分钟**站会（standup），开发团队主导；回顾昨日/计划今日/暴露风险 |
| **Sprint review** |  Sprint 末演示，业务干系人参与，Q&A、谈优先级 |
| **Sprint retrospective** | review 后、下个 planning 前，数小时；聚焦**过程/工具/交互（how）**= 持续改进（Kaizen）；业务可不参与 |
| **Backlog refinement** | 持续；PO+开发团队细化条目与估算，占 **<10%** 容量 |

> [!note] review vs retrospective
> review 看**做了什么（产品）**，有演示、业务在场；retrospective 看**怎么做（团队/流程）**，聚焦改进。

#### Scrum Artifacts（p128）

- **Product Backlog**：唯一的 truth source（功能/缺陷/改进/重构）；含描述、唯一 ID、优先级、effort；PO 负责；「无限滚动」；User Story Mapping 是其演进。
- **Sprint Backlog**：Sprint goal + 从 Product Backlog 选的条目 + 实现计划。

#### 优缺点（p129）

- 优：角色职责清晰（少冲突）、有可预测的同步节点、易规划与可见性。
- 缺：事件对资深团队/长期项目显冗长；多 Scrum 团队协作复杂；**>9 人**效果不佳（须拆小队）。

### 其他 Agile 实践（p130）

#### Kaizen（p130）

- 源自丰田，日语「持续改进」；人性化、小步常变（非 big-bang）、消除浪费、内外反馈、全员参与。
- 五阶段循环：**Observe（观察）→ Plan（定可度量目标）→ Do（执行）→ Check（对比实际与预期）→ Act（调整并重启环）**（书称 OPDCA loop）。

#### Planning Poker（p131）

- 估算技术（Scrum 可选）。参与者：estimators（开发团队）+ moderator + responsible（PO/PM）。
- 用 **Fibonacci 数列**（数字越大数据越离散→更慎重）或 t-shirt size（S/M/L/XL）。
- **同时亮牌**避免互相影响；无共识时最高/最低解释，再投至共识。

#### Kanban board（p132）

- 可视化流转，源自 Value Stream Map / 丰田。最简：TO DO / DOING / DONE（便签）；可加列（DOING 拆 Design/Code/Test）与横向 swimlane（优先级/紧急快车道）。
- 两概念：**WIP（在制数）**须限制以防上下文切换；**pull**（团队按自己节奏拉取，避免塞爆、最大化吞吐）vs push。

#### Burndown chart（p134）

- 纵轴=任务(=所需effort 之和)，横轴=时间；理想线从左上到右下；定期打点。实际线**高于理想=落后，低于=超前**；偏差小=健康。

> [!info] 建议复习原书图表：第 113/130/132/134 页 - 图 5.1~5.4
> 核心结论：这些图分别为瀑布阶段流、OPDCA 改进环、Kanban 看板、燃尽图——**看板重 WIP/pull，燃尽图重实际 vs 理想进度偏差**。

### DevOps 及其变体（p135）

- 被过度炒作但确有价值；是 Agile 的扩展（采用 Agile 是先决条件），也是微服务的必要条件。
- 核心：角色间协作 → **小团队含全部技能，既构建又在生产中维护**。

#### 团队规模与责任（p136）

- 约 **≤10 人**（「two pizzas team」两张披萨喂饱）；10 人 = 90 条内部链接，过多交互伤效率。
- 模糊 Dev/Ops 责任：**you build it, you run it**——从「技能视角」转为「产品视角」，消除部门交接。

#### 技术影响（p137）

- **Pervasive automation / Infrastructure as Code**：环境定义声明式、入 Git 版本化、可重复；避免漂移、快速恢复；向 **SRE** 实践偏移。
- **Shifting quality into dev**：把生产反馈嵌入开发——增强可观测性、提升测试、自动回滚、自动扩缩、模块化发布。

#### DevSecOps / BizDevOps / NoOps（p137）

| 变体 | 含义 |
|---|---|
| **DevSecOps** | 把安全嵌入所有阶段（而非发布前才测）；自动化安全测试 + 持续合规；受监管行业（银行/政府/医疗）欢迎 |
| **BizDevOps** | 业务方进团队；技术↔业务 **KPI 交叉可见**（技术看预算/用户数/销售，业务看团队规模/变更数） |
| **NoOps** | 彻底去掉 Ops；作者认为**死路**（至少可预见未来），仅在小场景（serverless）减少 Ops，本质是外包 |

#### Spotify 模型（p139）

- 大规模 DevOps 实践：矩阵组织——**squads/tribes**（产品交付）+ **chapters/guilds**（同技能知识共享）。要点是**灵活性**，没有模型能开箱即用。

#### 优缺点（p139）

- 优：高性能、频繁高质量交付、契合云/微服务、对成员有挑战性与成长。
- 缺：范式转变难（传统组织需跳出舒适区）、须打破部门孤岛、要求高技能高动力（长期可能高压）。

### 案例：移动支付的 Product Backlog（p140）

- 字段：ID + DESCRIPTION（链需求文档）、CATEGORY（feature/fix/enhancement/technical）、DEPENDENCIES、EFFORT。
- 与第 2 章需求模板目标相似但**细节层级不同**（两者在项目周期中目的不同）。

## 第 6 章 Exploring Essential Java Architectural Patterns（p146）

> [!abstract] 主线
> 本章把"需求"翻译成"易开发、易维护的软件组件"的一组**正交于开发模型**的架构模式：从封装/六边形架构（encapsulation 的实践落地），到多层架构、MVC、事件驱动与响应式，最后落到"大规模采纳"的性能与可扩展性设计。这些模式可以叠加在任意开发模型（瀑布/敏捷/DevOps）之上。

### 封装与六边形架构（p146）

- **封装（encapsulation / information hiding）的本质 = 模块化（modularization）**：用稳定的、通用的"契约（contract）"让对象互相通信。只要契约（方法签名、接口）稳定，内部实现可替换而不破坏整体功能；接口（interface）即"超级契约"。
- 封装延伸到 API、微服务（见第 9 章），核心理念一脉相承。

#### 六边形架构 Hexagonal / Ports and Adapters（p146，Alistair Cockburn 2005）

核心是将应用组件画成**六边形**（形状只是图形表示，**不限制 6 个端口/适配器**）。

| 层次 | 含义 | 典型映射 |
|---|---|---|
| **Core（核心）** | 真正解决业务问题的部分 | 领域模型（domain model，见第 4 章 DDD） |
| **Port（端口）** | 领域模型与外部组件（模块/系统/DB/基础设施）通信的边界 | 用例（send payment），也可技术性解释（persist to DB） |
| **Adapter（适配器）** | 端口之外的层，充当两侧"翻译器" | 按每个 port 定义，把领域模型↔外部世界互译 |

> [!note] 六边形 vs Onion（洋葱架构）
> 洋葱架构用**分层**建模：内层 Domain → 外层 repository / services / presentation，每层只与"上一层"通信。六边形强调"角色（core/port/adapter）"而非层。

#### 六边形 ↔ DDD / 微服务（p148）

- 六边形 **Core ≈ DDD 领域模型**；**Adapter ≈ DDD 基础设施层（Infrastructure）**——抽象底层技术细节。
- DDD 更完整（含通用语言、跨边界上下文映射等），六边形更**实用、即插即用**，只解决"结构化封装"，不碰"如何定义核心对象"。
- 封装是**微服务的基础**：微服务是可丢弃（disposable）、通过明确定义 API 互操作、独立伸缩的组件。

> [!info] 建议复习原书图表：第 147 页 - 图 6.1 Hexagonal architecture schema；第 171 页 - 图 6.7 Hexagonal 实例（Payment/PaymentService + Soap/Rest/GraphQL Adapter）

### 多层架构 Multi-tier / n-tier（p149）

**Tier（层）= 组件的逻辑分组，通常也反映在物理部署上**。按层数分类：

| 类型 | 形态 | 说明 |
|---|---|---|
| 单层 single-tier | 所有组件同一层 | = 单体 monolithic，最简单也最无用 |
| 两层 two-tier | 客户端-服务器 | 一层给终端用户（GUI/文本 UI），一层后端（业务规则+事务） |
| 三层 three-tier | 表现层 + 业务逻辑层 + 数据层 | 最常用；业务层暴露 API 给表现层，数据层持久化（DB/磁盘） |
| >3 层 | 业务层的特化 | 命名/角色可变，如第 4 章 DDD 四层 |

**优势**（与模块化类似）：
- **可扩展性**：各层独立伸缩（垂直加资源 / 水平加实例），互不影响 → 整体稳定性提升。
- **可测试性**：层间必须定义清晰 API，便于按层单独测试。
- **模块化**：同层可有多个 actor（如 web GUI + 移动 App 共用同一后端）。
- **并行开发**：子团队互不干扰，层可独立发布，降低 big-bang 风险。

> [!warning] 缺点——追踪困难（tracing）
> 一笔事务在层间 1→N 映射时，端到端路径难还原。缓解：注入**唯一 ID** 关联调用，做 tracing / observability（见第 9、14 章）。

> [!info] 建议复习原书图表：第 149 页 - 图 6.2 Multi-tier architectures

### MVC 模型-视图-控制器（p151）

> [!warning] 关键区分
> **MVC 是设计模式（design pattern），不是架构风格（architectural style）**。三层架构把表现/业务/数据拆成**不同可部署制品**（甚至不同语言、不同服务器）；MVC 三者常**共存于同一应用层**。

| 组件 | 职责 |
|---|---|
| **Model** | 抽象数据访问，**不含逻辑** |
| **View** | 与用户/外部系统交互 + 数据可视化 |
| **Controller** | 接收命令（常经 View 中介），更新 Model/View，是"胶水" |

- 交互形态差异：三层架构是**线性**的（表现层不直接碰数据层）；MVC 是**三角**的（三者可互访）。
- **服务端 MVC**：JEE 经典实现——JavaBeans=Model、JSP=View、Servlet=Controller（负责绑定/会话/路由）。Spring MVC 同理。
- **客户端 MVC**：JavaScript 主导，≈ 单页应用 SPA——模板语言做 View、浏览器本地存储或远程 API 做 Model、Controller 管导航与会话。

> [!info] 建议复习原书图表：第 151 页 - 图 6.3 MVC components；第 153 页 - 图 6.4 MVC with JEE

### 事件驱动与响应式（p155）

#### 事件 / 命令 / 消息三概念（p155）

| 概念 | 定义 | 受众 |
|---|---|---|
| **Event（事件）** | 某事物**状态改变**（新信息，抽象） | 宽泛（多消费者 pub/sub） |
| **Message（消息）** | 信息在系统中**如何传播** | — |
| **Command（命令）** | 明确要求某下游**执行动作** | 通常**定向**到特定系统 |

- 事件驱动 ≈ 消息驱动（常混用）。二者都靠"契约（消息格式）"实现**松耦合**，可随时热替换生产者/消费者、零停机。

#### 事件驱动模式与架构（p157）

- 最简单形式（嵌入式系统）：**无限循环轮询**事件源（队列），收到消息即执行——**与编程风格正交**（命令式/OOP 皆可）。
- OOP 实例：Swing 控件的事件 handler；Servlet 对 HTTP 请求作出反应；try-catch 是对异常事件的响应。
- 作为**架构风格**：所有组件交互都经由事件（或命令），由**中央消息系统（broker/bus）**中介。优势：松耦合、可扩展、更自然的用例表达、可见性（可检视消息数/内容）、可管理性与高可用（启停/替换组件互不影响）。

> [!warning] 事件驱动五大挑战（p157）
> 1. **消息内容**：尽量轻量（类型 + 引用），下游可能需回查 DB 补全；元数据（header/attachment，如 JMS）也需权衡。
> 2. **消息格式**：需定义 schema + 校验 + schema repository。
> 3. **事务行为**：消费消息 + 写 DB 需**两阶段提交（two-phase commit）**，性能损耗大、难排障。
> 4. **追踪**：消息多跳后难还原端到端事务 → 传播**事务 ID** + 合理日志。
> 5. **安全**：连接认证、目的地访问控制、消息签名。

#### 事件驱动与领域模型（p158）

- 事件驱动几乎总在**不同 bounded context 间**交换信息；常用**共享内核（shared kernel）**——定义一个"最小信息量"的事件格式对象供各上下文通信（非完美但够用）。

#### Actor 模型（p159）

- 更严格的事件驱动实现：**actor = 最小计算单元**，封装状态+行为，仅通过消息通信，可创建其他 actor。无共享状态 → **无需显式锁/同步**，天然适合并发。
- Java 实现：Akka（最著名）、Vert.x（借鉴其原则）。
- 缺陷：对大型用例过于教条；会话管理、关系型 DB 访问与其逻辑不匹配（仍可实现，但常混合更宽松方案）。

#### 流式 Streaming（p160，Kafka / Pulsar）

- 与消息的关键差异：**消息持久化一段时间/数量，无论是否被消费** → 形成滑动窗口，消费者可**回放（rewind）**，需维护游标（cursor）。
- 能力：合并/过滤流、把逻辑**下推到消费者** → 高吞吐低延迟、近实时。
- **事件溯源（Event Sourcing）**：通过重放消息序列重建数据状态 → 提升韧性、灾备恢复；这也是微服务中 streaming 流行的主因。

#### 响应式编程 Reactive Programming（p161）

- 可理解为"事件驱动应用于数据流"（过度简化）。工具：RxJava、Vert.x、BaconJS。
- 三要素：**数据流为首要构造** + **声明式/函数式**（filter/map/join 声明结果而非步骤）+ **背压（backpressure）**——消费者来不及处理时通知上游，采取减速 / 缓冲 / 丢弃。

> [!note] 响应式宣言 Reactive Manifesto（2014）
> 四大特质：**Responsive**（可预测低延迟）、**Resilient**（组件失败优雅降级）、**Elastic**（随负载自适应、响应时间恒定）、**Message-driven**（消息驱动通信）。
> **响应式系统 ≠ 响应式编程**：宣言不规定具体实现手段；响应式编程本身不保证达成全部四目标。

> [!info] 建议复习原书图表：第 155 页 - 图 6.5 Event-driven approach

### 大规模采纳设计（p163）

#### 性能目标 Performance Goals（p163）

| 指标 | 含义 | 业务关联 |
|---|---|---|
| **Throughput 吞吐** | 单位时间处理事务数 | 越高越省硬件/云成本，业务方秒懂 |
| **Response time 响应时间** | 加载页面/完成事务耗时 | 客户满意度；常写进 SLA（≤x ms） |
| **Elapsed time 耗时** | 完成一段批量工作的总时间 | 大数据/批处理；可能有硬性截止 |

#### 针对性优化（p163）

- **提升吞吐 = 并行化（parallelize）**：尽量用线程拆分调用、主线程 join 结果；总耗时 = **最长子调用**（而非各子调用之和）。
- **物理隔离服务**（按负载/性能期望，容器与微服务极大便利）：把关键 API 独立出来动态分配更多资源。
- **改善响应时间 = 异步**：尽快做轻量校验 + 返回 ack，后续用邮件/通知/webhook 等异步通道告知进度；优化数据访问（缓存、预计算、去重）。
- **优化耗时**：并行化 + 专用基础设施（云上弹性硬件、I/O 优化），最大化可并行工作量、必要时复制信息。

> [!info] 建议复习原书图表：第 165 页 - 图 6.6 Sequential versus parallel（顺序 vs 并行）

#### 无状态 Stateless（p167）

- 类比：工作站是 **stateful**（换机要迁移本地数据/设置）；ATM 是 **stateless**（插卡前为空，会话结束即复位，坏了重启即可）。
- 实现方式：①**把状态推给客户端**（cookie、JWT token，每次请求可路由到任意实例）；②**把状态推给外部系统**（分布式缓存，实例按需加载会话）。
- **凤凰（phoenix）理念**：能从灰烬中快速重建数据 → 最大化伸缩、附带提升可用性与灾备；事件溯源可重放重建。
- > [!warning] 警惕 **stickiness（会话粘滞）**：初期省事，但会导致基础设施失衡、丧失扩展性。

#### 数据优化（p168）

| 手段 | 要点 |
|---|---|
| **Sharding 分片** | 按地域/字母序等拆分数据到不同 schema/file；常用 **hashing** 定位；跨片访问复杂且风险高（谨慎复制） |
| **Consistency point 一致性时点** | 不必每次都持久化，可内存暂存 + **批量持久化**；崩溃可能丢数据，但"部分不一致"未必优于"无数据"；streaming 可恢复 |
| **Caching 缓存** | 内存访问远快于磁盘；实现：微服务堆内（heap）/ 外部 Infinispan、Redis / 前置 Nginx、Varnish 缓存 API |

#### 伸缩 Scaling（p170）

| 方式 | 说明 | 评价 |
|---|---|---|
| **Vertical 垂直** | 给基础设施加资源 | 传统；DB/缓存/有状态系统仍适用；有阻塞上限、不动态、常需停机；不适合秒级吸收流量尖峰 |
| **Horizontal 水平** | 再起一个实例 | 云/PaaS 主流，是 stateless/sharding 的基础；越小越快启动越好（微服务）；**缩容到零 = serverless** |
| **Reactive 反应式** | 按指标（请求数/内存/CPU）即时伸缩 | 资源即用即付；突增时若新实例启动慢会吃亏 |
| **Proactive 主动式** | 预判尖峰（黑五、报税季）提前扩容 | 随时就绪；若高估流量会浪费资源 |

> [!tip] 第 12 章（Cross-Cutting Concerns）会再深入性能；第 9 章讲云原生伸缩与 scaling-to-zero。

### 案例：移动支付（p171）

- **六边形落地（Java）**：Core = 领域模型（Payment 实体、PaymentService、值对象，全是 POJO）；Port = 接口（enquire/notify/store，解耦业务与技术）；Adapter = 接口实现（SoapAdapter / RestAdapter / GraphQLAdapter）。**基数任意**（非 6 个），每 port 可映射多个 adapter，便于用 mock 替换测试（无需真队列/DB 即可测通知/持久化）。
- **多层架构演化**：三层可作 MVP / 原型（Martin Fowler **Monolith First**）——先理解业务边界再拆。三层→微服务**无硬边界**，常先"混合架构"（tiers 旁并排若干微服务），再渐进把 tier 部分缩小、微服务部分扩大（见图 6.8 Tier segmentation evolution）。
- **性能与可扩展性**：吞吐=更低单笔成本；响应时间=客户满意度；常见 **timeout（如 >10s 判失败丢弃）** 限制不满与过载。
  - 事务行为：收窄事务边界（支付请求 + 资金检查放同事务），通知/CRM 等非关键系统**移出事务、失败重试**。
  - 不为极端小概率牺牲常见路径（小额支付可跳过反欺诈实时检查）。
  - 异步：仅"必须同步"的才同步（如授权支付的用户位置校验），CRM 位置更新可入队异步。
  - 越 stateless 越好：每步携带所需数据（客户/事务 ID），多实例可随时接管，避免粘滞导致单实例故障牵连用户。

> [!info] 建议复习原书图表：第 173 页 - 图 6.8 Tier segmentation evolution（三层→微服务演化）

## 第 7 章 Exploring Middleware and Frameworks（p178）

> [!abstract] 主线
> 中间件从 **JEE（Jakarta EE）** 标准说起，讲 WildFly 应用服务器与常用 JEE API（CDI/JAX-RS/WebSocket/JMS/JPA）；然后指出 JEE 在云原生时代的短板，引出 **MicroProfile** 标准与 **Quarkus** 框架——后者是容器/K8s 优先、编译期优化、支持 GraalVM 原生的云原生方案。

### 引入 JEE 标准（p180）

- **JVM Ecosystem Report 2021（Snyk）**：生产应用约 **37% 用 JEE**（Java EE 老版本仍占多数）、**Spring Boot 57%**、**Quarkus 10%**（增长中）。
- **2017 年 Oracle 把 Enterprise Edition 捐给 Eclipse 社区**，改名 **Jakarta EE**（社区投票）；规范流程由 **JCP → EFSP（Eclipse Foundation Specification Process）**，更开放。核心概念不变：**JSR**（定义新特性）、**TCK**（技术兼容包，认证合规）。
- Jakarta 从 **v8**（基于 Java EE 8）起步，写书时 Jakarta EE 9 已发布；本章示例按 **JEE 8** 测试（也兼容 9）。

### JEE 实现（p181）

- TCKs 认证；JEE 有 **full profile** 与 **web profile**（后者的子集，更轻）。
- 主流服务器：**WildFly**（开源，商业版 JBoss EAP）、**WebSphere / Open Liberty**（IBM）、**WebLogic**（Oracle，仅 full profile）、**Payara / GlassFish**；**Tomcat / Jetty** 非全量认证（实现大部分 API，靠外部依赖补齐）。

### WildFly 应用服务器（p182）

- 由 **JBoss** 改名（EJB+OSS → EJBoss → JBoss，后因 EJB 商标改 WildFly，2014 社区投票）；**JBoss EAP = 冻结某一版本的 WildFly**，仅为稳定性/认证/商业支持，无隐藏特性。
- **架构**：2011 年 JBoss AS 7 彻底重构——模块化、懒加载、统一单配置文件；**v22 约 1 秒启动**。两种模式：
  - **standalone**（单 Java 进程）vs **domain**（单点集中管理一队实例）。
  - > [!warning] domain ≠ 集群/高可用，二者正交；可多 standalone 组成集群，也可 domain 管理非集群实例。同一机器可用 **port offset** 跑多实例。
- 关键目录：`bin`（脚本）、`modules`（系统依赖）、`standalone`（configuration/data/tmp/log/**deployments** 放 .war 即 drop-in 部署）、`domain`（无 deployments 文件夹，不支持 drop-in）。

### 运行 WildFly（p184）

```bash
/bin/standalone.sh        # 启动
./jboss-cli.sh --connect  # CLI 连接
deploy /pathToArtifact/myArtifact.war
exit
```

> [!info] 建议复习原书图表：第 184 页 - 图 7.1 Initializing WildFly；第 187 页 - 图 7.2 CDI scopes

### 常用 JEE API（p185）

#### 依赖注入 / CDI（p185）

- DI 实现 **IoC（控制反转）**：由容器（IoC container）挑选实现，提升灵活与解耦；`@Inject` 标注字段/setter/构造器。
- 选择实现：自定义 **@Qualifier**、**@Named**（按名）、**@Default / @Alternatives**（后者可排优先级）。
- **作用域（scopes）**：

| 注解 | 生命周期绑定 |
|---|---|
| `@ApplicationScoped` | 整个应用（单例） |
| `@Dependent` | 默认，随注入者创建/销毁 |
| `@SessionScoped` | HTTP 会话（存用户/会话信息） |
| `@RequestScoped` | 单次 HTTP 请求 |
| `@TransactionScoped` | 事务边界期间 |

- 生命周期钩子：`@PostConstruct` / `@PreDestroy`。

#### Jakarta RESTful Web Services / JAX-RS（p188）

- 声明式 JSON-over-HTTP：`@Path`（类/方法路径）、`@Produces/@Consumes`（JSON）、`@GET/@POST/@DELETE/@PUT/@HEAD`、`@PathParam/@QueryParam/@HeaderParam`。**JSON-B** 自动 POJO↔JSON 映射。
- REST 客户端：`ClientBuilder` → `WebTarget` → 发请求取 JSON。
- **SSE（Server Sent Events）**：客户端发起、保持长连接、服务端单向推送事件，免轮询、实时。注入 `@Context Sse` 与 `SseEventSink`；`SseBroadcaster` 实现广播（多客户端收同消息）。客户端用 JS `EventSource` 或 Java `SseEventSource`。

#### WebSocket（p192）

- 全双工、基于 **TCP**（兼容 HTTP 握手，走 80/443）→ 兼容多数网络。后端 `@ServerEndpoint("/path")` + `@OnMessage/@OnOpen/@OnClose/@OnError`；`Session` 对象用于发消息。

#### 消息 / JMS（p194）

- 保持代码简洁、配置外置到应用服务器（清晰、可移植、可测）。发送：`@Resource` 注入 `Queue` + `@Inject JMSContext` → `createProducer().send()`。
- 消费主流方式 **MDB（Message Driven Bean）**：`@MessageDriven` + `@ActivationConfigProperty`（destinationLookup/destinationType）实现 `MessageListener` 的 `onMessage`，消息到达即异步触发。默认连接工厂 `java:/ConnectionFactory`。

#### 持久化 / JPA（p195）

- ORM：类↔表映射。`@Entity`、`@Id`、`@GeneratedValue(strategy=IDENTITY)`、`@Table(name=)`、`@Column(name=)`（默认类名/字段名）。
- `EntityManager`（`@PersistenceContext` 注入）+ JPA 查询语言（类 SQL）；事务 `em.getTransaction().begin()/commit()`。

> [!warning] JEE 缺失（p196）—— 这正是 MicroProfile 要补的
> - **Observability**：仅 JMX / JDK Mission Control；缺 tracing、Prometheus/Grafana 指标栈、health/readiness 探针。
> - **Security**：有角色访问控制，但缺 MFA、OpenID Connect、JWT。
> - **Fault tolerance**：无断路器等标准手段（仅普通异常处理）。
> - **OpenAPI**：无 REST 契约定义标准。
> - 另缺 NoSQL、streaming/AMQP 等。

> [!note] JEE 优势（p198）
> 厂商生态（长期稳定+商业支持）、运维友好（线程池/超时/认证等配置点统一）、企业级久经考验（分布式事务、遗留连接器、健壮部署标准）。

### 超越 JEE：fat JAR（p199）

- **fat/uber JAR**：把依赖打包进单个 .jar，自包含不可变部署（Dropwizard、Spring Boot、Quarkus）。
- 优点：部署只需拷 jar；各环境行为一致；构建期锁定依赖版本。
- 缺点：配置**不那么标准**；每次部署/扩容都要携带依赖（网络/编译耗时）；可支持性控制前移到**构建期**。
- > [!tip] 容器出现后，分层镜像只需打包上层应用代码，fat JAR 不再是必需（本地测试仍方便）。

### 引入 MicroProfile（p200）

- 为微服务扩展 JEE，由 **IBM/Red Hat/Oracle/Microsoft**  backing，Eclipse 基金会，**发布频繁（每 3–6 个月）**、流程更轻。
- 两条并行路线：**Jakarta EE**（长期稳定/企业特性）vs **MicroProfile**（云原生/频繁发布）。
- **MicroProfile 规范（p201）**——精准补 JEE 短板：

| 规范 | 作用 |
|---|---|
| **Config** | 配置与代码分离，支持不重启改配置 |
| **Fault Tolerance** | 断路器、重试、fallback 编排失败反应 |
| **OpenAPI** | REST 契约（类比 SOAP 的 WSDL） |
| **OpenTracing** | 分布式调用链，传递 ID，span/trace 概念 |
| **Health** | 标准化 liveness/readiness 探针 |
| **Metrics** | 导出可监控值（容量规划/性能） |

- MicroProfile 同时**包含** JEE 规范（JAX-RS、JSON-B、CDI）；不规定打包方式（Helidon/Quarkus 用 fat jar，OpenLiberty/WildFly 传统服务器方式）。

### Quarkus（p202）

- 云原生、容器/K8s 优先；团队来自 Hibernate、Vert.X、RESTEasy。
- **性能优势**：减少反射；**尽可能把工作移到构建期**（类路径扫描/配置预编译为字节码，启动快、内存小）；可选 **GraalVM Substrate 原生可执行**（进一步降启动/内存）。
- **Developer joy**：dev mode 热重载（改代码/配置无需重编译，`quarkus:dev`）；扩展（extension）机制；Panache 简化 ORM。

> [!info] 建议复习原书图表：第 203 页 - 图 7.3 Quarkus starting；第 205 页 - 图 7.4 Maven plugin；第 207 页 - 图 7.5 native 构建

#### 构建与运行（p204）

```bash
mvn io.quarkus:quarkus-maven-plugin:1.12.2.Final:create   # 脚手架
./mvnw compile quarkus:dev                                 # 开发模式
mvn clean package                                          # 默认 fast-jar
java -jar ./quarkus-app/quarkus-run.jar
mvn clean package -Dquarkus.package.uber-jar=true          # uber-jar
./mvnw package -Pnative                                    # 原生可执行（GraalVM，无则走容器构建 Podman/Docker）
```

#### 配置管理（p207）

- `@ConfigProperty(name="test.myProperty", defaultValue="myDefault")`。
- **配置源优先级（高→低）**：System properties（`-D`）> 环境变量 > `.env` > `config/application.properties` > `src/main/resources/application.properties`。
- **Profile**：`%{profile}.mykey=value`；内置 **dev / test / prod**；用 `quarkus.profile` 或 `QUARKUS_PROFILE` 激活。

#### 常用 Quarkus 扩展（p208）

| 扩展 | 要点 |
|---|---|
| **CDI** | 基于 ArC，构建期发现/注入；非完全合规（无 decorator/conversation scope） |
| **REST/JAX-RS** | RESTEasy（`quarkus-resteasy`），与 JEE 几乎一致 |
| **WebSockets** | `undertow-websockets`；Undertow 自 WildFly 8 起取代 Tomcat 作内嵌 Web 容器 |
| **Messaging** | JMS 预览：`quarkus-artemis-jms` / `quarkus-qpid-jms`（AMQP 线协议）；无 `JMSContext` 注入、无 MDB，需手动 `ConnectionFactory` + 线程内 `receive()` |
| **Persistence** | Hibernate/JPA（`quarkus-hibernate-orm` + JDBC 驱动：db2/Derby/H2/MariaDB/MSSQL/MySQL/PostgreSQL）；`quarkus.datasource.*` |

- **Panache（p212）**：去样板 CRUD。两种模式：
  - **Active Record**：实体 `extends PanacheEntity`，直接用 `persist()` / `findById()`。
  - **Repository**：实体标准 JPA + 类 `implements PanacheRepository<T>`，`find("myField", x).firstResult()`；复杂查询用 HQL。

#### Quarkus 与 MicroProfile 3.2（p214）

- 已含 Config、CDI、JAX-RS；Fault Tolerance / OpenAPI / Health / OpenTracing / Metrics（第 9 章详述）；另含 JWT Auth、Common Annotations、JSON-B、JSON-P。

### 案例：移动支付（p215）

- **H2** 数据库（嵌入式单连接 → `jdbc:h2:tcp://localhost/~/test` 允许多连接）；建 `payment` 表（id uuid、date、currency、sender、recipient、signature、amount）。
- **JEE + WildFly**：`@Entity Payment` + `PaymentRepository`（`@PersistenceContext EntityManager`）+ `PaymentResource`（`@Path("/payments")`、`@GET/@POST`、`@PathParam`）；`@ApplicationPath("rest")` 激活 REST；改 `standalone.xml` 的 JDBC 串与 `persistence.xml` 的 JNDI `java:jboss/datasources/ExampleDS`；部署 .war 到 `deployments/`，curl 测试。
- **Quarkus**：`code.quarkus.io` 或 maven 插件选 JAX-RS/Jackson/Hibernate-Panache/JDBC-H2；`application.properties` 配 `quarkus.datasource.*`；`./mvnw clean compile quarkus:dev`；加 `quarkus-smallrye-openapi` 暴露 **/q/openapi** 与 **/q/swagger-ui/**；Repository 改 `implements PanacheRepository<Payment>` 免手动 EntityManager。

> [!info] 建议复习原书图表：第 216 页 - 图 7.6 H2 login form

## 第 8 章 Designing Application Integration and Business Automation（p226）

> [!abstract] 主线
> 中间件不止应用服务器，还有**应用集成**（连接异构系统）与**业务自动化**（规则/工作流）。本章讲集成的两种拓扑（点对点 vs 集中 ESB）、**企业集成模式（EIP）**、消息中间件（队列/主题/QoS）、数据格式与协议（XML/JSON/YAML/Protobuf、SOAP/REST/gRPC/GraphQL）、数据集成（ETL/CDC），以及用 Drools/jBPM/Kogito 做业务规则与工作流，最后划定"集成层 vs 自动化层"的边界。

### 集成：点对点 vs 集中（p226）

- **Point-to-point**：集成能力内嵌在各组件，组件直接对话。
- **Centralized**：中央集成层做中介，屏蔽各组件技术细节。
- > [!note] 集成层自身也分单体（集中）与模块化（点对点/云原生），与应用的层解耦无关。

#### SOA 与 ESB（p228）

- **SOA**：广义行业趋势，构建可复用服务；依赖 SOAP、ESB、UDDI 注册中心、安全/治理。
- **ESB（企业服务总线）**：消息为核心单元。消息 = **header**（元数据 key-value：ID、时间戳、发送者）+ **body**（payload，可按 schema 校验）。三大构件：**Connectors**（连 DB/文件/SaaS）、**Formats**（.json/.xml/.csv，校验/转换）、**Patterns**（内容路由、拆分、聚合）。
- **Route（路由）** = source(s) + destination(s) + steps；通常顺序执行，也可选步骤/并行。集成**可同步也可异步**；异步靠 message broker 解耦生产者/消费者。
- ESB 产品：Red Hat Fuse（基于 Apache Camel）、Tibco BusinessWorks、MuleSoft。

#### 云原生时代的集成（p230）

- 微服务下集中 ESB 成反模式：A、B 都耦合到 ESB（技术+组织），引入 SPOF，还需跨团队开 ticket。
- 但彻底移除 ESB → "胶水"埋进服务，**污染业务领域模型**、同一用例多种实现、难去中心化（服务发现/可观测/安全更难分布）。
- 折中：可复用集成组件（按能力组织、项目内复用）；共享最佳实践/代码片段（PR 回流）；**小边界 ESB**（按部门/项目，逻辑租户或不同技术）。

> [!note] Citizen integration / IPaaS（p232）：非技术用户用向导/拖拽自建集成；非银弹，仅覆盖子集场景，后端连接与安全是挑战。

### 企业集成模式 EIP（p232）

三大类：**Message routing**（路由）、**Message transformation**（转换）、**System management**（系统管理）。

#### 消息路由（p233）

| 模式 | 作用 |
|---|---|
| **Message filter** | 丢弃不符合策略的消息（Bool 判定） |
| **Content-based router** | 按内容分发到 2+ 目的地（非 Bool，多结果） |
| **Aggregator** | 有状态：收集多消息合成复杂消息（需考虑崩溃恢复） |
| **Splitter** | 复杂消息拆成多个，常接 content-based router |
| **Routing slip** | 消息附元数据列明后续步骤，由注册表关联到目标组件 |

#### 消息转换（p236）

- **Message translator**：操作 body 改格式（连 DB↔REST、遗留↔SaaS）。
- **Content filter**：丢弃消息中**部分**内容，只留相关部分（区别于整条丢弃的 filter）。
- **Content enricher**：借助外部仓库（DB）给消息加数据（替换/固定值/复杂逻辑）。
- **Canonical data model**：ESB 内定义中立格式（各系统格式的超集），每个系统用 translator 与规范模型互转。
- **Normalizer**：对每外部系统用单一端点 + router 识别格式，路由到对应 translator。

#### 系统管理模式（p238）

| 模式 | 作用 |
|---|---|
| **Detour** | 条件触发走特殊路径（调试/测试/校验）；云原生断路器等由此引申 |
| **Wiretap** | 复制一份消息到旁路通道做监控计数 |
| **Message history** | 每步在 header 打系统标识，审计/调试用 |
| **Message store** | 持久化消息（含中间态），审计可用 WORM 防篡改 |
| **Test message** | 注入特殊消息做路由健康检查（末端 content-based router 识别并送监控系统） |

#### Apache Camel（p242）

- 最著名开源集成框架，**按设计实现 EIP**，数百连接器，可 standalone 或跑在 Quarkus 等运行时；可作 ESB（集中）或内嵌（分布）。
- **Camel DSL**（Java fluent API 或 XML）：`from(...).unmarshal().json(...).marshal().jacksonxml().to(file(...))`。

> [!info] 建议复习原书图表：第 229 页 - 图 8.1 Integration route；第 233-241 页 - 图 8.2~8.15（各 EIP 模式）

### 消息中间件（p243）

- **Broker**：生产者把消息推入中间系统，再分发给消费者。技术：ActiveMQ、Kafka、RabbitMQ。
- **Queue vs Topic**（JMS 经典区分）：
  - **Queue（点对点）**：store-and-forward，消费者断连也存储；**Competing Consumer**（排他消费，可水平扩展）。
  - **Topic（发布订阅）**：广播给当前所有订阅者；订阅前消息丢失。
- **QoS（服务质量）**（p244）：

| 级别 | 语义 | 典型场景 |
|---|---|---|
| **At most once** | 可能丢但不重复 | 汇率（高频、重复更糟） |
| **At least once** | 不丢但可能重复 | IoT 现场数据（重复可下游去重） |
| **Exactly once** | 不丢不重复（理想但最贵，需加锁） | 金融支付 |

- **Zero message loss**（p246）：消息持久化（落盘/DB 后才 ack）+ 消息副本（复制到备份 broker 实例）。二者都有性能代价。
- 其他概念：**DLQ**（无法处理/超时的消息重定向）、**TTL**（过期丢弃）、**Duplicate checks**（唯一 ID+存储判重）、**Priority**（header 优先级）、**Bridge**（broker 间传递）、**Filters**（broker 端内容路由）、**Chunking**（大消息分块+序号）、**Schema**（XSD 校验）。

### 数据格式（p250）

| 格式 | 要点 |
|---|---|
| **XML** | prolog+root+element+attribute+正确嵌套+转义实体；**XSD** 校验、**XPath/XQuery** 查询、**XSLT** 转换；Java 用 **SAX**（流/事件，省内存）或 **JAXB**（直接映射 POJO↔元素，最常用） |
| **JSON** | JS 原生、比 XML 简洁；**JSON Schema** 校验、**JSONPath** 查询；NoSQL 文档库基础；Java 用 Jackson（注解/同名映射） |
| **YAML** | JSON 的**超集**（空格缩进、可注释），K8s/Quarkus/Spring 配置格式 |
| **Protobuf** | Google 二进制协议，`.proto` + `protoc` 生成代码；字段带数字索引，高效，跨语言（gRPC 默认序列化） |

### 通信协议（p257）

| 协议 | 要点 |
|---|---|
| **SOAP** | XML envelope(header/body)，**WSDL** 定义方法签名/校验；verbose、不灵活 |
| **REST** | 架构风格（非正式协议），HTTP 动词作用于 URI 资源，常 JSON；安全/会话/校验靠外部库 |
| **gRPC** | CNCF，默认 **Protobuf** 序列化，双向流/全双工、安全、流控；Netflix/Spotify/Dropbox 用于微服务间高性能通信；`ServerBuilder`+`awaitTermination`、`ManagedChannel`+stub |
| **GraphQL** | Facebook/Linux Foundation；**客户端指定所需字段**（适合移动端、减少传输）；query 语法；内嵌服务（Netflix DGS/graphql-java）或独立（Apollo/Hasura） |

### 数据集成（p263）

- 关注**静态数据（data at rest）**（区别于集成的瞬时数据）。
- **ETL**（抽取-转换-加载到目标库）、**Data virtualization**（不复制，用"伪目标库"把请求翻译回源系统查询）、**Change Data Capture（CDC）**（监听源变更，轮询或解析事务日志，经 Kafka 传播给消费者）。
- > [!warning] 作者不建议滥用数据集成（尤其绿地项目）：易产生陈旧数据、耗时不可预测、扩展性差、数据主源不清晰。

### 业务自动化（p265）

- 把易变的业务逻辑从代码剥离为 **Rules（规则）** 与 **Workflows（工作流）**。
- 两大理由：变更更快更安全（支持热重载，影响面小）；业务方可直接编辑（DMN/BPMN 图形化、人类可读）。部署同样分**集中（server/集群，统一管理但 SPOF）** vs **内嵌（embedded，扩展好但缺治理）**。

#### 业务规则与 CEP（p266）

- 规则：电商促销、反欺诈等。
- **CEP（Complex Event Processing）**：引入时间维度——决策受"时间窗（如最近 1 小时）/事件窗（如最近 10 笔）"内历史事件影响。
- **Drools**（p267）：开源规则引擎，KIE 家族（含 jBPM）；支持 DRL、DMN；可内嵌/服务器模式（含 Quarkus）。
- **DMN**（p267）：决策建模语言，基于 XML；工具可视化（Kogito tooling / dmn.new）；组件 = Input Data + Decision（字面表达式 / 决策表）。

#### 业务工作流（p268）

- 建模整个流程，步骤间可持久化（passivation 到 DB）等待完成；步骤可全自动化（调 REST/发消息）或人工任务（需确认）。
- 价值：提供流程性能/统计洞察（多少被批准、每步耗时）。
- **BPMN** 标准建模；**jBPM**（KIE）轻量 BPMN 引擎，内嵌/独立（WildFly/Quarkus）。

### 集成 vs 自动化：边界（p271）

- 重叠：工作流与集成路由都能顺序/条件调用外部系统。
- 作者经验法则：自动化层别塞技术集成（非 REST/队列的连接器）；集成路由别塞业务专属条件。
- 判定线索：大量人工任务 → 工作流；技术驱动（重试、协议细节）→ 集成路由；业务相关且需指标 → 工作流；无需持久化/直通（straight-through）→ 集成路由。
- 组合用法：**集成层**封装第三方技术细节、暴露高层复合 API；**工作流层**编排这些 API + 人工任务 + 实例持久化 + 流程指标。

### 案例（p273）

- **结算集成（Camel+Quarkus）**：`platformHttp` 收 JSON → `unmarshal().json()` → `setHeader` → `marshal().jacksonxml()` → `to(file)` 写 XML。加 **filter**（`${header.amount} > 10` 才结算）；加 **content-based router**（`choice().when().otherwise()`）。
- **客户 onboarding（Kogito）**：DMN 年龄校验规则（FEEL 表达式）→ VALID/INVALID；BPMN 工作流以 DMN 为一步，REST 触发，可加持久化查询实例状态。

> [!info] 建议复习原书图表：第 263-279 页 - 图 8.16~8.31（QoS/DLQ/Bridge/Chunking 及 DMN、BPMN 实例）

## 第 9 章 Designing Cloud-Native Architectures（p284）

> [!abstract] 主线
> 云原生架构的三大目标：**可扩展性（Scalability）**、**模块化（Modularity）**、**韧性（Resiliency）**。实现路径 = **PaaS/容器/Kubernetes**（运行时与编排）+ **十二要素应用**（模块化最佳实践）+ **云原生模式（MicroProfile 容错）**（韧性）。随后讨论分布式事务（幂等/Saga）、编排 vs 编排（orchestration/choreography）、是否该上微服务，以及现代化方法论（5R、绞杀者模式）。

### 为何创建云原生应用（p284）

| 目标 | 含义 | 业务收益 |
|---|---|---|
| **Scalability** | 吸收负载、低流量时缩容降本、跨环境（on-prem/多云）运行 | 成本随请求量线性伸缩，总体更省 |
| **Modularity** | 自包含模块，可互操作、可替换 | 可维护性↑、TTM↓、更易测试 |
| **Resiliency** | 应对崩溃/bug/下游故障/基础设施故障/流量尖峰 | 可用性↑、客户体验↑ |

> [!tip] 落地三件套：PaaS（可扩展基础设施）、十二要素（模块化应用）、云原生模式（韧性，见 MicroProfile）。

### 云服务模型（p286）

- **IaaS**：按需计算资源（VM/物理机），不含 OS 之上任何东西。
- **PaaS**：抽象基础设施，提供运行时/存储/安全/serverless/CI-CD，按容器供货，能上下伸缩；最常见的 PaaS 实现基于**容器**。
- **SaaS**：再上一层，面向最终用户或开发者（通过 API 嵌入的现成服务）。

### 容器与 Kubernetes（p288）

- **容器**：用 Linux 技术（runc、cgroups）让应用"以为自己独占一台机器"；结果是**不可变镜像**（可签名）。优势：可移植、减少环境差异、配置与代码隔离、统一打包/部署/管理、比 VM 更轻。
- 警告：规模上来后必须靠**编排器** → **Kubernetes（K8s）**。

#### K8s 基本对象（p290）

| 对象 | 作用 |
|---|---|
| **Pod** | 最小单元，≥1 容器 + 元数据（CPU/内存/网络/配置） |
| **Namespace** | 逻辑分组（项目/环境 dev/test/prod），可限权 |
| **Service** | 负载均衡 + DNS，隐藏 Pod IP，默认内部可外暴露 |
| **Volume** | 给 Pod 挂持久存储（容器默认临时存储） |
| **ConfigMap / Secret** | 注入配置；Secret 默认 Base64（非真加密，可加密） |
| **ReplicaSet / StatefulSet / DaemonSet** | 副本数 / 有状态有序启动单实例 / 每节点一实例（监控代理） |
| **Deployment** | 定义滚动发布与回滚策略 |
| **Label** | 标识/选择对象（如 Service 用 label 选 Pod） |

#### K8s 架构（p293）

- **Master（控制平面，HA 建议 3 副本）**：etcd（KV 存期望状态）、API server（JSON/HTTP）、Scheduler（选 worker）、Controller manager（对账实际 vs 期望）。
- **Worker（可弃）**：container runtime（containerd/Docker/CRI-O 经 CRI）、kubelet（注册+上报健康）、kube-proxy（网络）。

#### K8s 作为 PaaS（p295）

- K8s 本身更接近 **CaaS（容器即服务）**，需补工具才成 PaaS：Runtime（CRI/网络/存储）、Provisioning（Ansible/Terraform、Harbor/Quay 镜像库）、Security（OPA/Falco/Clair/Vault）、Observability（**Prometheus** 指标、**Fluentd** 日志、**Jaeger/OpenTracing** 追踪、**Grafana** 面板）、Endpoint 管理（**service mesh** Istio/Linkerd 用 sidecar；API 管理 3scale/Kong）、Application 管理（Helm/Operator、Tekton/Jenkins CI-CD）。均收录于 **CNCF landscape**。

> [!info] 建议复习原书图表：第 286 页 - 图 9.1 IaaS vs PaaS vs SaaS；第 290-294 页 - 图 9.2 Pod / 9.3 Service / 9.4 Master-worker

### 十二要素应用（p297）

| # | 要素 | 要点 |
|---|---|---|
| 1 | **Codebase** | 一应用一 repo（Git），不同应用不共享 repo |
| 2 | **Dependencies** | 显式声明并隔离依赖（容器天然满足） |
| 3 | **Config** | 配置与代码严格分离，存环境变量（避免按环境分组） |
| 4 | **Backing services** | 数据库/队列等视为"附加资源"，可换而不改代码；纯微服务理论：每服务自有 DB、不直接跨库访问 |
| 5 | **Build/Release/Run** | 三阶段严格分离，无状态可重复（CI-CD），每次发布有唯一 ID |
| 6 | **Processes** | 无状态、不共享，状态外置；**禁止 sticky session** |
| 7 | **Port binding** | 应用自带依赖直接绑端口（如 Quarkus 内嵌 Undertow），无需外部应用服务器 |
| 8 | **Concurrency** | 靠水平扩展进程（最小单位=进程）应对并发 |
| 9 | **Disposability** | 快启动 + 优雅关闭，容忍硬杀；Phoenix 式重建 |
| 10 | **Dev/prod parity** | 缩小环境差异，DevOps 协作，release early/often |
| 11 | **Logs** | 日志当作事件流打到 stdout，平台负责存储/聚合 |
| 12 | **Admin processes** | 管理任务用同一 runtime/依赖/repo 运行 |

> [!note] 要素 ↔ K8s 映射（p303）：ConfigMap、Service、Deployment、容器无状态、probes+SIGTERM/SIGKILL、Fluentd/Kafka 日志等均有对应。

### 云原生常见难题（p305）

#### 容错模式（MicroProfile，厂商无关）（p306）

| 模式 | 注解 | 作用 |
|---|---|---|
| **Circuit breaker** | `@CircuitBreaker(requestVolumeThreshold=4, failureRatio=0.5, delay=10000)` | 4 次调用 50% 失败→断路 10s，快速失败、给下游恢复时间；也可在 service mesh 层做 |
| **Fallback** | `@Fallback(fallbackMethod="...")` | 异常时走兜底方法（默认值/备用服务） |
| **Retry** | `@Retry(maxRetries=3, delay=2000)` | 间歇失败时重试 |
| **Timeout** | `@Timeout(300)` | 调用超时（毫秒），避免响应时间不可预测 |

> [!warning] 以上模式核心目的：避免**故障级联（failure cascading）**。

#### 事务性（p309）

- 单体 ACID 易得；分布式（跨进程/容器/服务器）传统事务不可行（网络不可靠）。
- **幂等动作（Idempotent）**：同输入多次调用结果正确。常见做法：对 payload 算 hash 作 key 存入仓库，重复 key 即 no-op，设过期。
- **Saga 模式**：每个写操作配一个补偿（compensation/undo）操作；顺序调用各服务，某步失败则对前面服务调补偿，回到一致态；系统视为**最终一致（eventually consistent）**；可用 **CDC（change data capture）** 监听 DB 事务日志触发后续/补偿。

#### 编排 vs 编排（p312）

- **Orchestration（编排）**：有"指挥"，集中控制调用顺序。
- **Choreography（舞编）**：各服务响应外部事件（类似第 6 章事件驱动）。
- 编排位置：**前端聚合**（简单但耦合前端、逻辑散落多前端、粒度不匹配）vs **后端聚合**（API gateway 仅能做简单聚合/协议转换；**custom aggregator** 灵活但需解决 SPOF/HA；可结合 **BFF（Backend for Frontend）** 每客户端一个聚合实例）。聚合组件务必加容错模式。

> [!info] 建议复习原书图表：第 307-309 页 - 图 9.5 无断路器 / 9.6 有断路器

### 采用微服务与演进（p315）

- 采用理由排序：**发布频率**（每周+）、**可扩展性**（千级并发、10× 峰值）、**数据完整性**（必须接受最终一致/短暂不一致）、**DevOps 团队**（前提）、**自助式基础设施（K8s）**、**可替换性**。
- > [!warning] 别因 FOMO 上微服务；若不符合上述条件，可 mix-and-match（部分强一致、部分灵活）。

#### 超越微服务（p318）

- **Miniservices**：微服务与单体之间的折中——可共享 DB（耦合更紧需谨慎）、提供更高层 API（少聚合）、共享部署基础设施。
- **Serverless / FaaS**：专注代码、不操心基础设施；**scale-to-zero**（无请求即关停，按用量付费）；FaaS 限制语言；状态外置；难调试、锁仓风险高；适合批处理/胶水代码，**不适合完整复杂应用**。

### 重构为微服务 / Serverless（p320）

- **Green-field**（从零）vs **Brown-field**（遗留约束）。
- **5R（Gartner）现代化方法论**：

| R | 做法 | 改动 |
|---|---|---|
| **Rehost** | 平移到新基础设施（IaaS），lift-and-shift | 代码/架构不动 |
| **Refactor** | 迁到 PaaS，享自动伸缩/自愈 | 代码不动 |
| **Revise** | PaaS + 少量代码改动（session/持久化/接口） | 增强型单体/n-tier |
| **Rebuild** | 彻底重写（微服务），高投入高风险 | 几乎全新 |
| **Replace** | 丢弃/退役 或 换 SaaS/现货（build vs buy） | 运行成本↓ |

- **绞杀者模式 Strangler（p324，Martin Fowler）**：新架构与旧系统并存、逐步"绞杀"替代。控制入口路由（负载均衡器/API 管理/feature flags）；从**隔离自包含的功能（bounded context）**开始；新旧现代化与现代功能打包并行；用 canary/A-B 测试导流，可回滚；迭代直到旧实现全弃。
- 现代化要点（p327）：先补**测试套件**、数据一致性（NoSQL/改 schema/CDC 或 API 迁移）、会话外部化（共享内存库）、排障（唯一调用 ID + 文档治理）、培训、端点（尽量保持 API 相似、沟通计划）。

> [!info] 建议复习原书图表：第 325 页 - 图 9.7 Strangler pattern；第 321-323 页 - 表 9.1 / 9.2 五 R 特征与收益

## 第 10 章 Implementing User Interaction（用户交互实现，p332）

> [!abstract] 章节定位
> 用户交互层是架构中最"直观"的一层：即使后端再好，糟糕的 UI 也会毁掉整体体验；反过来，UI 也能用一些技巧掩盖后端问题（如性能问题）。本章覆盖 Java 应用最常用的交互技术：JEE 时代的 JSP/JSF、现代 SPA（React）、移动端、IVR/聊天机器人/语音助手，以及企业级 Omnichannel（全渠道）策略。

### 10.1 用户界面架构——后端 vs 前端（p332）

UI 看似"肯定在前端"，但"UI 从哪里开始、到哪里结束"很难画清。一个 UI 通常由三类组件构成：

| 组件 | 含义 | 典型技术/放置位置 |
|------|------|------------------|
| **Assets（静态文件）** | 要发给客户端的内容：HTML、JS、图片/CSS/视频，甚至完整自包含 App（移动 App） | 前端（CDN/静态服务器） |
| **Data（数据）** | 用 assets 展示的内容，需要一种取更新的方式（通常是 Web Service） | 后端提供，前端拉取 |
| **Behavior（行为）** | UI 如何响应输入与事件，含 4 个子项：交互（interactivity）、校验（validation）、导航（navigation）、安全（security） | 可在客户端或服务端实现 |

> [!info] 核心争议点
> 同一功能（导航、校验、安全）到底放客户端还是服务端，不同实现差异巨大。本章看 Java 生态里最常见的几种排布方式。注意：**行为逻辑放错地方（如把业务/SQL 塞进前端）是架构腐化的源头**。

### 10.2 Web UI：Jakarta Server Pages（JSP）（p333）

JSP（原 Java Server Pages）本质是一种**模板技术**：把 Java 写的动态内容和 HTML 静态内容混在一起，由应用服务器渲染成网页。在第六章服务端 MVC 里，JSP 扮演 **View**，Servlet 扮演 **Controller**。

**Servlet 与 JSP 的关系（关键）**：
- Servlet 是实现 `Jakarta Servlet API` 的特殊类，简化 client-server（通常 HTTP）通信。
- 生命周期方法：`init()`（加载时）、`destroy()`（卸载前）；HTTP 方法：`doGet()`、`doPost()`。
- **JSP 文件本身本质上就是 Servlet**——运行时由应用服务器把每个 JSP 翻译成一个 Servlet，再由它输出 HTML。所以要跑 JSP 必须有一个（部分）兼容 JEE 规范的应用服务器（如 Tomcat）。

**JSP 语法要点**（保留原样便于复习）：
- `<% ... %>` —— scriptlet（脚本片段，含任意 Java 代码，请求时执行）
- `<%= ... %>` —— expression（表达式，页面加载时求值并拼进 HTML）
- `<%@ ... %>` —— directive（指令，配置页面元数据、import 包）
- 示例：

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import = "java.util.Date" %>
<%@ page import = "java.text.SimpleDateFormat" %>
<html>
  <head><title>Simple JSP page</title></head>
  <%
    SimpleDateFormat sdf = new SimpleDateFormat("dd-MM-yyyy HH:mm:ss");
    String date = sdf.format(new Date());
  %>
  <body><h1>Hello world! Current time is <%=date%> </h1></body>
</html>
```

**JSTL（Jakarta Standard Tag Library）**：用 `<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>` 引入，提供 Core（流程控制/异常处理）、SQL（数据库访问）、XML（解析）、Formatting（按 locale 格式化日期/字符串）等标签，意图减少 JSP 中的 Java 代码。

> [!warning] JSP 已是遗留技术——七大缺点（p337）
> 1. **Java 与 HTML 混杂**：presentation 与 business logic 混在一起，大项目变成难读难维护的"意大利面"。
> 2. **前后端团队难以协作**：HTML 归前端设计师、Java 归后端，同一文件互相踩踏。
> 3. **开发循环笨重**：改完要重新 build 成 `.war` 再 redeploy（exploded deployment 各服务器实现不同且有 OOM 风险）。
> 4. **必须依赖应用服务器**（Tomcat+JVM），比纯静态文件服务器更重、需更细的安全调优。
> 5. **组件难在页面/应用间共享**，标签本身也偏繁琐。
> 6. **性能整体逊于 SPA**：JSP 通常整页渲染下载，而 SPA 首次下载后只交换数据。
> 7. **架构复杂**：JSP 里能写 Java → 能直连 DB、调后端服务，导致"胖前端"，业务和数据操作蔓延到展示层。

### 10.3 Web UI：Jakarta Server Faces（JSF）（p338）

JSF 比 JSP **更完整也更复杂的框架**，实现 MVC 且高度"opinionated（强主张）"，提供**以组件为中心（component-centric）**的视图（可复用表格/表单/输入/校验组件）。

| MVC 角色 | JSF 实现 | 说明 |
|----------|----------|------|
| View | **Facelets**（基于 XML 的模板，已取代早期 JSP 模板） | 组件化视图 |
| Controller | **FacesServlet**（特殊 Servlet） | 资源初始化、生命周期、请求处理 |
| Model | **Managed Beans**（含属性/getter/setter 的 Java 类） | 绑定页面、校验输入、处理事件；作用域有 session / request / application |

- 知名实现：**Mojarra**（Oracle 背书）、**RichFaces**（Red Hat，已停更）、**IceFaces**、**PrimeFaces**。

> [!warning] JSF 几乎被全面抛弃——四大缺点（p340）
> 1. **难学**：页面生命周期、有状态会话等黑盒机制难以掌握，易误用或只用一小部分功能 → 杀鸡用牛刀。
> 2. **难测**：视图层（Facelets）逻辑几乎无法剥离，自动化测试困难。
> 3. **难排错**：变量绑定在背后自动完成，出错（变量不更新、性能问题）时极难定位根因。
> 4. **关键小特性缺位**：AJAX（局部刷新）、friendly URLs（SEO 友好 URL）支持晚、不完整、非标准 → 整体僵化。
> 结论：新项目不应采用 JSF，本书不提供 JSF 代码示例。

> [!info] 建议复习原书图表：第 349 页 - Figure 10.1 The evolution of frontend development in Java
> 结论：Servlet（最早，仍作底层支撑）→ JSP（稍后，仍有少量使用）→ JSF（短暂流行后基本放弃，仅遗留系统）→ SPA/React（当前主流）。技术演进方向是"前后端解耦 + 客户端化"。

### 10.4 单页应用 SPA 与 React（p341）

**SPA 定义**：把所有启动交互所需的 assets 打包进**一个 HTML 文档**发给客户端；之后的取数据、回传、加载其他资源都在页内用 JavaScript 完成。特点：
- 最小化 client-server 通信、避免整页刷新、架构模型更简单。
- 前端只需**静态文件服务器**（Apache HTTPD / NGINX），**不需要 Java 应用服务器**。
- 前后端交互几乎只剩 JSON over REST，从前端直接写 SQL 等被强烈劝阻。
- **最大缺点：无标准化**——各框架（React/Angular/Vue/Svelte）互不兼容，无法平滑迁移。

**JavaScript 生态基础**（Java 开发者视角）：
- JS 生于 1995，用于浏览器内编程；**解释执行、动态类型**（Java 是编译成 bytecode、静态类型）。标准化为 **ECMAScript**。
- **Node.js**：脱离浏览器的独立 JS 引擎，可做服务端；更关键的是它演化为 JS 开发的"全套工具箱"——含 **npm**（依赖管理，类比 Maven）、本地开发服务器（支持热重载）、各 SPA 框架的 CLI 工具。

**React 框架**：
- 用 **Components（组件）** 概念；高效源于 **Virtual DOM**——构建 DOM 的局部表示，框架比较 DOM 与 Virtual DOM 后只做必要更新。
- 通过 **React Native** 还能写原生移动端（Android/iOS）和桌面端（Win/macOS）应用。

**JSX（JavaScript Syntax Extension）**：类 HTML 的语法，把 JS 与 HTML 混写，类似模板技术（如同 JSP→Servlet，JSX→JS 产出 HTML）。**在 JSX 里混写不是反模式**（逻辑多为前端行为），且**默认防注入攻击**（输出自动 sanitize）。

**React 组件**：是 JS 函数或类，默认接收 `props` 参数（传入的属性对象）。

```jsx
// 函数式组件
function HelloWorld(props) {
  return <h1>Welcome to our payment system, {props.fullName}</h1>;
}
// 类组件
class HelloWorld extends React.Component {
  render() { return <h1>Welcome, {this.props.fullName}</h1>; }
}
// 使用：<HelloWorld fullName="Giuseppe Bonocore"/>
```

- 类组件可用 `constructor(props)` 初始化、`this.state` 存本地状态、`this.setState()` 通知 React 更新视图；生命周期钩子如 `componentDidMount`。

**React 应用结构**：`npx create-react-app myAppName` 生成脚手架。
| 文件/目录 | 作用 |
|-----------|------|
| `node_modules/` | JS 依赖 |
| `package.json` | 项目元数据与依赖 |
| `public/index.html` | 页面模板 |
| `src/index.js` | 入口文件 |
| `src/App.js` | 汇总所有组件的宏组件 |
| `src/components/*.js` | 自定义组件（首字母大写，如 `Counter.js`） |

- 组件文件：`import React from "react";` 开头，`export default Counter;` 结尾；在 `App.js` 里 `import Counter from "./components/Counter";` 后以 `<Counter/>` 使用。
- 运行：`npm start` → 浏览器打开 `http://localhost:3000/`。
- **调 REST API**：常用 **axios** 库——`npm install axios` → `import axios from 'axios'` → `axios.get('http://localhost:8080/rest/payments/find/1').then(...)`。

> [!info] 建议复习原书图表：第 349 页 - Figure 10.1（前端演进时间线）
> 结论：企业前端已从"服务端渲染 + 强耦合后端"走向"客户端 SPA + 独立静态服务器 + 纯 REST 后端"。

### 10.5 移动应用开发（p350）

**重要性**：约 70 亿移动用户；移动端受监管环境（应用商店、权限）约束反而提升稳定性与标准化；便携；自带传感器（GPS/相机/麦克风）可做一体化体验 → 默认应"mobile-first"。

**挑战（碎片化）**：
| 维度 | 具体问题 |
|------|----------|
| Form factor | 屏幕大小/比例各异，横竖屏、平板增加变体 |
| 硬件资源 | 低端机渲染复杂动画/强交互会卡 |
| 连接 | 带宽低或中断时需处理离线/弱网 |
| 传感器/权限 | 需处理"允许/拒绝"两种路径 |
| 生态分裂 | Google 与 Apple 两套分发、通知、语言（Swift/ObjC vs Java/Kotlin） |

**三种开发选型**（权衡单代码库 vs 性能 vs 原生能力）：

| 方案 | 做法 | 优点 | 缺点 |
|------|------|------|------|
| **移动优化 Web App** | 用 HTML5/CSS3 响应式，完全不碰原生 | 单一代码库、绕过应用商店审核、跨设备一致 | 性能差（尤其游戏/重交互）、离线能力弱、入口不便捷、无商店曝光 |
| **Hybrid 混合 App** | Web App 包进原生 shell（全屏浏览器桥接） | 可上架商店、能访问更多原生特性、可用 React Native | 性能与原生硬件访问仍受限 |
| **Native 原生 App** | Apple 用 Swift/ObjC、Android 用 Java/Kotlin | 完全控制设备能力、榨干资源 | 两条独立开发线、技能/构建流水线重复、成本翻倍 |

- 测试挑战：靠**模拟器（simulators）**或云上真机租赁服务跑测试套件。

### 10.6 IVR、聊天机器人、语音助手（p353）

> [!abstract] 共同目标
> 提供更多客户接触渠道 → 触达更广、满意度高、减少人工坐席（昂贵且低效）。三者本质是"同一概念在不同介质上的变体"。

| 渠道 | 介质 | 交互模型 | 关键技术/实现 | 备注 |
|------|------|----------|---------------|------|
| **IVR**（Interactive Voice Response） | 电话 | **树遍历**：root→子节点→leaf；DTMF 按键音或语音识别选分支 | 电话集成、媒体播放、speech-to-text、text-to-speech | 几乎都买现成方案：**Asterisk**（开源 PBX）或 SaaS；自研不值 |
| **Chatbot** | 文本聊天 | 树或自由输入 + **NLP**（关键词/整句语义解析） | 框架众多，常作为 **Serverless** 典型用例 | 比 IVR 不侵入（无需电话基础设施）；多用 SaaS/打包方案 |
| **Voice Assistant** | 智能音箱 | IVR + Chatbot 的混合体验 | 厂商专有 SDK（Google Home / Amazon Alexa），云端驱动（AWS/GCP） | 仍处早期，需专有技能 |

### 10.7 企业全渠道（Omnichannel）策略（p355）

企业常需**同时提供多个渠道**，且用户期望"无论用哪个渠道，信息和体验一致"。

- **统一后端 + 中介层（BFF，Backend for Frontend）**：所有渠道共用同一套服务（用户识别、查数据），再用 BFF 针对特定设备优化输入输出 → 保证结果一致。
- **Multichannel（多渠道）**：同一功能在不同渠道/设备上可用（因设备限制做小改）。
- **Omnichannel（全渠道，更进一步）**：用户在**一笔复杂交易过程中可跨渠道无缝切换并继续**。经典例子——房贷申请：IVR 咨询发起 → Web 填资料 → 异步审批 → 移动 App 收通知并完成。

> [!info] 全渠道实现要点
> - 用**状态机/业务工作流**（见第 8 章）保存多步交易的状态与细节。
> - 各渠道通过 mediator / BFF 模式与 workflow 交互。
> - 用**业务规则**判断"哪一步适合哪个渠道"：IVR 难可靠识别客户（仅靠号码+PIN），生物识别更适合移动端，2FA 更适合 Web。

> [!question] 自查
> - JSP 与 Servlet 到底是什么关系？为什么说"JSP 文件本身就是一个 Servlet"？
> - JSF 的 MVC 三角色分别由什么承担？为何它被建议彻底回避？
> - SPA 相比 JSP 在架构上的根本改变是什么（服务器类型、通信方式）？
> - Virtual DOM 解决了什么性能问题？JSX 默认如何预防注入攻击？
> - 移动端三种选型（Web/Hybrid/Native）的核心权衡是什么？
> - IVR、Chatbot、Voice Assistant 三者本质联系与介质差异？
> - Multichannel 与 Omnichannel 的关键区别是什么？BFF 在其中做什么？

---

---

## 第 11 章 Dealing with Data（数据处理 / 持久化选型，p358）

> [!abstract] 本章主线
> 任何应用最终都要落到**持久化**上。本章把「数据怎么用」拆成四类存储并给出**选型依据**：**关系型数据库**（强结构 + **ACID** 事务）、**键值存储**（内存 + 按 key 取，用于缓存/会话）、**NoSQL**（文档 / 图 / 宽列，牺牲一致性换扩展与性能，见 **CAP定理**）、**文件系统**（大批量数据交换与中间件 journal）。结论落在 **多层存储策略 multi-tier storage**：现代架构不再「一个库打天下」，而是**按用例给每块数据选最合适的存储**。

> [!tip] 复习定位
> 本章概念密度高但**几乎没有代码**（全书唯一几乎不给示例的章），复习方式是记「对比表 + 选型决策树」：*我的数据形状固定吗？要不要 ACID？读多写少还是大批量？查询是按主键还是按内容/图算法？*

### 章节引言：数据建模为何是架构问题（p358）

- **基本判断**：无论应用做什么（支付、社交发帖），数据不被**存储、检索、聚合、修改**就没有价值。
- **与第 4 章 [[DDD]] 的衔接**：领域建模做错 → 应用「弱」，难开发、难维护；本章在建模之上再进一步，讨论**对象与值怎么存**。
- **关键术语**：
  - **Data at rest（静态数据）**：已经落到存储里的数据（本章主题）。
  - **Data in motion（动态数据）**：仍在应用代码中被操作的数据（第 8 章集成/消息的主题）。

> [!note] 作者的总体判断
> 与开发模型、JEE 一样，**旧技术没被淘汰，而是被新技术补充**。关系库仍是最常用选项，只是不再「通吃」。

### 11.1 关系型数据库（Exploring relational databases，p360）

- **起源**：1970 年由 **Edgar F. Codd** 提出关系模型（本书略去其数学基础）。
- **核心映射**（与第 7 章 Persistence / [[JPA]] 呼应）：

| 关系模型概念 | 业务模型对应 | 说明 |
|---|---|---|
| table（表） | 一个对象/实体类 | 一张表 ≈ 业务模型里的一个对象 |
| column（列） | 对象字段 | 列映射对象属性 |
| row / record（行/记录） | 对象实例 | 一行 = 一个实例 |

#### 11.1.1 键与关系（Keys and relationships，p360）

- **Primary key（主键）**：能唯一标识每行的一个字段（或一组字段）。
  - 主键本质上是一种 **constraint（约束）**：插入表的数据必须遵守的规则，表与记录才有「valid state」。
  - 除主键外，关系库通常还支持其它约束，具体数据库可实现**非常复杂的校验公式**。

- **关系（relations）的三种基数**：

| 基数 | 定义 | 书中例子 |
|---|---|---|
| **One-to-one（1:1）** | 一条记录只映射到另一张表的**唯一**一条记录 | 用户记录 → 另一表中的居住地址 |
| **One-to-many（1:N）** | 一条记录映射到另一张表的**一组**记录；反向不成立（非对称） | 用户 vs 支付：一个用户有 1+ 笔支付，每笔支付只属一个用户 |
| **Many-to-many（M:N）** | 两表的多行可互相关联 | 电影 vs 演员：一部电影多个演员，一个演员演多部电影 |

> [!info] 建议复习原书图表：第 361 页 - 图 11.1（Table relationships）
> 该图用三组示例画出三种基数：**Person↔Address（1:1，一个人只有一个主要家庭住址）、Person↔Transaction（1:N，一个人多笔支付）、People↔Devices（M:N，一人多设备、一设备多人）**；
> 核心结论是**关系基数完全可以在 Java 对象模型里同构表达**，因此数据库 schema 可以由对象模型反推（反之则不行）。

- **Java 侧如何表达同样的关系**（随后由 [[JPA]] 传播到 SQL 数据库，见第 7 章）：
  - 1:1 → 类中持有目标类型的一个字段。
  - 1:N → 类中持有目标类型的 `List` / `Set` 字段。
  - M:N → 在 1:N 基础上，目标类也持有源类型的 `List` / `Set`（双向互引）。

> [!warning] 易错点：不要「从数据库反推领域模型」
> 过去（现在仍有）常见做法是**先设计数据库、再由库反推应用的对象模型**。作者明确批评这种简化做法：它**无法表达继承、接口等面向对象构造**，只适用于非常简单的场景。正确方向是**领域模型 →（JPA）→ 数据库 schema**。

#### 11.1.2 事务性（Transactionality，p362）

关系库最被依赖的能力，用 **ACID** 四个特性支撑数据完整性（尤其在故障场景）：

| 字母 | 特性 | 书中定义（要点） |
|---|---|---|
| **A** | Atomicity 原子性 | 一个事务（对一/多张表的增改删集合）被当作**单一单元**：要么整体成功，要么整体失败（回到事务开始前的状态） |
| **C** | Consistency 一致性 | 事务只能把数据库从**一个有效状态变到另一个有效状态**，且始终保持既有约束（如主键） |
| **I** | Isolation 隔离性 | 并发事务互不干扰：**并行执行 N 个事务的最终效果 = 串行执行它们的效果** |
| **D** | Durability 持久性 | 已提交事务在系统故障后仍可检索：数据必须落到**非易失存储**（磁盘等） |

> [!warning] 事务性与分布式架构的冲突（作者原话级结论）
> **事务性通常并不适合重度分布式环境**，例如微服务与云原生架构——跨服务的 ACID 事务会变成性能与可用性的枷锁。相关讨论见第 9 章《Designing Cloud-Native Architectures》（该章 Transactionality 一节讲 Saga 等补偿思路）。
> 复习时把这条当成**选型分水岭**：*要强一致 → 关系库；要水平扩展 → 放弃 ACID，改用最终一致性/补偿*。

#### 11.1.3 存储过程（Stored procedures，p363）

- **是什么**：多数主流数据库都能运行复杂程序；**没有标准**，语言通常是 SQL 的扩展（条件、循环等）；少数数据库系统还支持 **Java / .NET** 等通用语言。
- ** motivations（动机）**：**data locality（数据局部性）** —— 代码在数据库里执行，系统对执行与事务行为（如**锁机制**）有完全控制，因此**批处理、海量数据计算**可能拿到非常好的性能。
- **作者的反面判断**（很直接）：

| 优点 | 缺点（作者列举） |
|---|---|
| 小幅性能提升；对执行/事务/锁的完全控制 | 架构上「ugly」、难维护 |
| 批处理/大数据量计算友好 | **把业务逻辑放进数据层从来不是好设计** |
| — | 专用过程化语言只会让事情更糟 |
| — | **几乎不可能在不同数据库间移植** → 与特定技术强耦合，换库代价极高 |

> [!tip] 作者的硬性建议
> **Unless it's really needed, avoid stored procedures at all costs.**（除非确实必需，否则尽一切可能避免存储过程。）

#### 11.1.4 常见关系型数据库实现（p364）

| 产品 | 关键事实 | 适用场景/备注 |
|---|---|---|
| **Oracle** | 厂商名几乎成了数据库同义词；提供集群、嵌入式缓存等变体；企业事实标准，多数商业软件包兼容 | 存储过程支持 **Java** 与 **PL/SQL**（专有语言） |
| **Microsoft SQL Server** | 功能完整、与微软生态贴近；可用 **.NET 语言**写存储过程 | 近年已支持 **Linux** 服务器，云场景用例扩大 |
| **MySQL** | 最早的开源数据库之一，功能接近商业库；被 Oracle 收购后产生若干 fork，最重要的是 **MariaDB** | 通用 Web/互联网场景 |
| **PostgreSQL** | 开源，发布时间仅晚于 MySQL 首版；**至今独立**（未被大厂收购），功能完整；大量第三方提供商业支持与扩展（集群、监控） | 作者着墨较多，强调「独立 + 功能完整」 |
| **H2** | **Java 编写**，以 `.jar` 发布 | 易做**内存模式**：嵌进开发流水线 / Maven 任务，可随时编程销毁、创建、启动 → **测试场景首选**；**通常认为不适合生产**；另一常见用途是随应用发布提供 demo 模式（提示上线前换成真库） |
| **SQLite** | **C 编写**，**只有嵌入式一种部署方式**，缺少部分高级 SQL 特性 | 凭健壮性与极佳性能**广泛用于生产**：Firefox / Chrome、Adobe Photoshop、以及大量 **Android 应用** |

> [!note] H2 vs SQLite 对比记忆
> 两者都是嵌入式，但**定位相反**：H2 = Java + 内存 + 开发/测试（不进生产）；SQLite = C + 文件 + 可进生产（客户端/移动端海量部署）。

#### 11.1.5 关系型数据库的优缺点（Advantages and disadvantages，p366）

**优点**
1. **事务性是最核心优势**：需要可靠、一致地存结构化数据时，关系库在性能与功能上通常都是**最优解**（其它存储只能「配置出类似 ACID 的特性」）。
2. **SQL 表达力强**：检索、组合、操作数据的能力对大量用例是刚需。

**缺点**
1. **必须预先定义刚性结构**（表、关系、约束），这是技术固有的。后续变更可行但**副作用大**（性能下降、潜在约束冲突），因此**代价高、影响大**；而 NoSQL 改结构更容易。
2. **不适合「数据形状未知」的场景**。
3. **复杂查询与索引维护成本高**：
   - 索引用来提速，但需长期维护（如**碎片整理 defragmentation**，具体随实现而异）；维护不到位会严重拖累性能。
   - 即便索引正常，**复杂查询仍可能很慢**——多数实现需要跨多表**join** 合并与过滤；数据库会尝试优化但**不保证**每种情况都好（尤其表多、行多时）。
   - 复杂查询还可能**没能正确用上索引**，而且**对一条正常查询做微小改动就可能掉进这个坑**。

> [!tip] 作者的实操建议
> 在复杂应用环境中，**上线前务必与 DBA 一起复核查询**——他们有工具与经验，能在问题溜进生产前识别出来。

### 11.2 键值存储（Introducing key/value stores，p367）

**适用场景**：只需要**临时存储**、且访问方式简单（用已知的**唯一 key** 关联对象）。

- **访问模型**：几乎所有 KV 存储都提供「按 key 取数据」的 API —— 基本等同于 **Java 的 hash table**，因此**性能最高**。
- **序列化**：简单值常用 **strings**；另一个常见选择是 **Protobuf**（见第 8 章序列化技术）。
- **持久化**：**不一定提供**（不是典型用例）。数据通常**只放内存以优化性能**；现代实现折中——**异步**把数据序列化到磁盘或外部存储（如关系库），以降低对访问/保存耗时的影响。
- **可靠性靠复制（replication）**：
  - 多个 **node** 以集群方式运行（互相通信）；可同机，**更好是跨地点**以进一步提高可靠性。
  - 每次变更（增/删/改）可传播到若干节点（也可以是全部）；某节点失败时数据仍在其它节点。
  - **同步复制**：丢数据可能性更小，但**每次写延迟更高**；**异步复制**：反过来（延迟低，丢数据风险高）。

#### 11.2.1 数据缓存技术（Data caching techniques，p368）

KV 存储的典型用例是**缓存**：集中存放可丢弃（disposable）但访问极快的数据；即使 KV 不可用或没有该数据，也能从其它途径（如关系库）取回。

- **Cache hit（命中）**：性能好，且避开可能慢/过载/昂贵的其它存储。
- **Cache miss（未命中）**：仍有其它途径拿到数据。

| 模式 | 谁负责与持久层同步 | 时机 | 优点 / 风险 |
|---|---|---|---|
| **Cache aside** | **应用程序自己**决定哪些数据进 KV、哪些进持久库、两者如何同步 | 应用控制 | 灵活性最大；但**管理复杂** |
| **Read-through / Write-through** | **KV 存储自己**完成同步（可只读、只写、或两者） | **同步** | 应用只与 KV 交互，变更由 KV 传播到持久层 |
| **Read-behind / Write-behind** | 同上 | **异步** | 性能更好；但**可能有不一致**——其它应用直接读持久库会看到旧/错数据 |
| **Write-around** | 应用从 KV 读（read-through 或 read-behind），**直接写持久层**；写也可能由其它应用完成 | 混合 | **危险**：应用可能从 KV 读到不正确的数据 |

> [!warning] Write-around 的补救：CDC
> 解法是把持久层的任何变更**通知给 KV 存储**——可以由写数据的应用发出，也可以由持久层自己发出（若该技术提供此能力），这个模式叫 **change data capture（CDC，变更数据捕获）**。
> KV 收到通知后可以**更新**该条数据，也可以**直接从缓存视图删除**（强制应用下次查同一 key 时回源）。

#### 11.2.2 数据生命周期（Data life cycle，p369）

KV 重度使用内存，数据量大时不能什么都留在内存；当**访问模式可预测**时尤其应该用驱逐策略。

| 驱逐策略 | 判据 | 备注 |
|---|---|---|
| **Least recently used（LRU）** | 记录**最后一次访问时间**，淘汰超过设定时长未被访问的 | 最常用 |
| **Tenure** | LRU 的变体，改用**创建时间**而非最后访问时间 | — |
| **Least frequently used（LFU）** | 统计每条记录的**访问次数**，需要释放内存时删除访问最少的 | — |
| **Most recently used（MRU）** | LRU 的**反面**：删除**最近**被访问的 | 适用于「同一 key 短期内不太可能被二次访问」的场景（如顺序扫描） |

> [!note] 为什么 KV 产品这么多
> KV 存储**缺少 SQL 这样的标准语言**，因此它是一个很大的产品/库家族，且往往提供的能力**不止 KV 管理本身**。

#### 11.2.3 常见键值存储实现（p370）

| 产品 | 定位 | 关键特性 |
|---|---|---|
| **Redis** | 目前最著名的 KV 存储，开源 | 成功原因之一：**默认配置就足够好用**，采用成本极低；几乎每种语言都有客户端（含 Java）；高级特性：**集群、事务、内嵌脚本（Lua）**；可纯内存运行，也可用**可配置方式**落盘以平衡性能与可靠性 |
| **Oracle Coherence** | 广泛使用的**商业** KV 存储 | 常与其它 Oracle 产品（尤其是数据库）配合使用；提供完整 API 与**自定义查询语言**；**2020 年起提供开源社区版** |
| **Memcached** | 简单、轻量、易运维 | **缺少持久化**等特性；**只支持 cache-aside**，其它场景需自己实现 |
| **Infinispan** | 开源 | 提供**持久化、事件、查询、缓存**；支持**嵌入式**与 **client/server** 两种部署；嵌入式形态正是 **WildFly JEE 应用服务器**为 Java 企业应用提供缓存服务的组件（回看第 7 章） |

#### 11.2.4 键值存储的优缺点（The pros and cons，p370）

**优点**
1. **性能**是最大优势：尤其纯内存模式，访问时间可以极快 → 适合**低延迟**应用。
2. **简单**：架构上可以简单到「一个暴露 get/put/delete API 的应用」；使用上大多只需 **get / put / delete** 这类原语。

**缺点**
1. 一旦要求**可靠**（故障时尽量少丢数据），就不得不引入**复杂的多节点 + 持久化**方案，反而可能带来**数据不一致**，需要应用层处理。
2. **数据通常没有结构**：只能按 key 检索（这也是最合适的场景）；即便某些实现支持，对 value 做**复杂查询往往困难、耗性能，甚至不可能**——这与 SQL 形成鲜明对比。

> [!note] 与云原生的关系
> 数据缓存技术与对象生命周期这些考量，之所以越来越常见于企业环境，是因为它们对**性能和可伸缩性**的正向影响**天然契合云原生架构**。

### 11.3 NoSQL 存储库（Exploring NoSQL repositories，p371）

- **NoSQL 是 umbrella term（伞形术语）**，涵盖一堆差异极大的存储技术；这个词**多半是为了营销**而造出来与关系库区分；**有些 NoSQL 数据库甚至支持类 SQL 查询语言**。
- **性能承诺的来源**：NoSQL 声称在性能上胜过关系库，但这个保证**是靠妥协换来的**——通常牺牲**事务性与可靠性**。

#### 11.3.1 CAP 定理（The CAP theorem，p372）

- **历史**：**Eric Brewer 于 1998 年提出**，**2002 年由 Seth Gilbert 与 Nancy Lynch 形式化证明**。
- **适用范围**：针对**分布式数据存储**，与底层技术无关 → 关系库跑在**多服务器（多进程 + 网络通信，用于集群/高可用）**时同样适用。
- **关注点是 network split（网络分区）**：系统被切成两个（或更多）因断网而**无法互相通信**的子集。

| CAP 字母 | 含义 |
|---|---|
| **C** Consistency 一致性 | 保持存储数据**完整、最新、形式正确** |
| **A** Availability 可用性 | 提供对数据存储全部功能的访问，**尤其是读写** |
| **P** Partition tolerance 分区容错 | 服务器间网络故障时系统仍能**正确运行** |

- **定理结论**：**分区发生时，只能在 C 与 A 之间保住一个**。
  - **保 A**：两个冲突操作（同一数据两个不同值的写）分别落到两个无法通信的分区 → 两台服务器**都接受**，结果是**数据不一致**。
  - **保 C**：分区期间**不能接受会改变数据状态的操作**（以免冲突破坏一致性）→ **牺牲可用性**。

> [!warning] 别把 CAP 当「三选二」死记 —— 作者给的缓解手段
> 定理是理解分布式存储边界的**基础**，但**必须结合具体场景**：
> 1. 很多企业环境可以把**网络分区做得极不可能发生**（例如每台服务器提供多条网络连接）。
> 2. 常见做法是分区时**选举 primary partition**：通常取**存活节点数更多的那一半**（所以**通常建议节点数为奇数**）；该分区继续正常工作，另一半**关闭或降级**（如切为**只读**）。
> 核心结论：**理解 CAP 的边界很重要，但更要理解「绕开其后果」的多种工程手段**。

- **NoSQL 的取舍**：传统关系库聚焦 **C + A**，因此**往往难以以重度分布式方式运行**；NoSQL 则**在水平分布式架构下表现更好**，偏向**可扩展性、吞吐、性能**，代价是牺牲 **A**（分区时变只读）或 **C**（不提供 ACID 事务）。
- **最终一致性（eventual consistency）**：多数 NoSQL 虽不提供完整事务性，仍可用该模式提供一定数据完整性；代价是**可能存在数据不一致的时间窗**（**在两个不同节点查询同一数据可能得到两个不同结果**）。

> [!tip] 作者的经验结论（复习重点）
> 技术上**可以**把 NoSQL 调优到强一致 + 完整事务（像关系库那样），但作者的个人经验是：**由此带来的性能与可用性损失不值得**。
> → **如果你要的是事务性与数据一致性，通常就该用关系型数据库。**

#### 11.3.2 NoSQL 数据库分类（p374）

| 类别 | 核心模型 | 代表产品 | 适用信号 |
|---|---|---|---|
| **Key/value stores** | 按 key 存取（见 11.2） | Redis、Memcached 等 | 水平可扩展、重性能轻事务、**不完全兼容 SQL** |
| **Document stores** | 存 **document**（常序列化为 **JSON / XML**）而非行 | **MongoDB、Couchbase、Elasticsearch** | 每条文档可有**不同字段集** → **无需预先定义严格 schema**；可**按内容检索** |
| **Graph databases** | 围绕 **graph** 建模，查询能力针对 **nodes 与 vertex** 优化 | **Neo4j** | 道路、链接、社交关系等图结构；需要图算法（如**最短路径**） |
| **Wide-column databases** | 类似关系库，但**同一张表里每行可有不同数量/名称/类型的字段** | **Apache Cassandra、Apache Accumulo** | 海量写入 + 灵活列 |

### 11.4 文件系统存储（Looking at filesystem storage，p374）

- **定位**：这是个**边界概念（borderline）**——它几乎不提供其它存储系统那样的 API、schema 与高级特性，但**仍然是很多应用中非常相关的一层**，而且出现了一些提供高级能力的新存储基础设施。
- **本质**：持久化存储系统，背后是具体硬件（**机械盘 spinning 或固态盘 SSD**）；**文件系统本身就是一种协议**，用来把读写操作从具体硬件抽象出来。
- **能力**：创建/更新/删除文件、目录组织；高级特性如 **journaling（日志，降低数据损坏风险）**、**locking（锁，提供独占访问）**。

| 类型 | 例子 | 说明 |
|---|---|---|
| 单机文件系统 | **NTFS**（Windows）、**ext**（Linux） | 为单机设计 |
| 网络文件系统 | **NFS** | 一族提供网络访问文件/目录的协议；NFS 是最著名例子，提供**多服务器共享文件系统** |
| 文件传输协议 | **FTP / SFTP** | 虽已过时，仍被广泛使用 |
| 对象存储 | **Amazon S3** | 技术上属于 object filesystem：通过 **API** 存取文件；最初是 AWS 上的专有实现，**此后成为事实标准**，出现大量**开源与商业的 S3 兼容实现**（本地与云皆可） |

#### 11.4.1 文件系统的优缺点（p375）

> [!note] 为什么难谈缺点
> 文件系统是**每个应用的基础需求**，而且在可预见的未来都会是，所以很难说它「不好」。但仍然要**具体场景具体分析**。

**优点 —— 大数据量交换的便利**
- 应用通过**共享文件系统**交互，在交换**大量数据**时特别方便。
- 银行系统（尤其遗留系统）常见做法：把**大批量的操作（如支付）**以**巨大的 `.csv` 文件**形式批量交换。
- 优势：文件可以**安全分块（chunked）、签名（signed）**，并**高效地在网络上传输**。

**缺点**
1. **通常不提供原生索引与全文检索** → 这些能力必须**在其上自行实现**。
2. **性能可能很差**，尤其是**并发访问**与**文件加锁**场景；**网络文件系统**尤甚。

### 11.5 现代做法：多层存储策略（Modern approaches – a multi-tier storage strategy，p376）

> [!abstract] 本节结论（全章落点）
> 一句话看似显然但值得强调：**现代架构倾向于同时使用多种数据存储方案，为不同用例匹配最合适的技术。**
> 过去：先定持久化策略（通常是关系库或别的遗留持久化系统），再围绕它搭功能。现在不再如此。

- **云原生带来的观念变化**：[[微服务]] 发展出「**每个微服务拥有自己的数据**」，可进一步扩展为「**每个微服务可以选择自己的持久化存储技术**」，以贴合该业务域及用例的特性——**有的服务重性能，有的服务重事务性与一致性**。
- 即便架构不那么激进，**也值得**重新评估持久化选型。作者的讨论要点：

| 存储 | 什么时候选 |
|---|---|
| **关系型数据库** | 数据**结构预先确定且不常变**；需要 **ACID 事务**时通常也是最高效的方案 |
| **键值存储（尤其内存模式）** | ① **用户会话存储**（Web/移动重度交互 → 要求高性能与高可用；一致性与可靠性相对不重要，最坏情况就是用户被登出重登录）；② **数据库卸载 database offloading**（read-through / write-through 等，用缓存条目提升整体性能、降低数据库负载） |
| **NoSQL 文档库** | 架构中某些实体**表示可变 / 非结构化** |
| **图数据库** | 需要**图算法**的场景（如**最短路径计算**） |
| **文件系统** | 几乎总是基础设施：某些**中间件（如消息代理）写 journal** 需要它；应用也可显式用作**大数据量交换区**（尤其对接遗留系统） |

> [!note] 全章收束
> 选对数据存储技术，对「应用设计得好、跑得快」是**关键（crucial）**；**依赖不止一种技术**来满足不同部分的不同需求，是常见做法。

### 小结与延伸阅读（p377-378）

- **Summary（p377）**：从传统 SQL 数据库到更现代的替代方案做了全景；重点复习关系库的**利弊**、KV / NoSQL / 文件系统这些替代方案，以及**存储选型如何影响应用设计与性能**。
- **Further reading（p378）**：
  - 《Database Systems: Concepts, Languages, & Architectures》— Paolo Atzeni, Stefano Ceri, Stefano Paraboschi, Riccardo Torlone
  - 《Relational Databases 101: Looking at the Whole Picture》— Scott W. Ambler（http://www.agiledata.org/essays/relationalDatabases.html）
  - NoSQL database list – Edlich（https://hostingdata.co.uk/nosql-database/）
  - 《Making Sense of NoSQL: A guide for managers and the rest of us》— Dan McCreary, Ann Kelly

> [!question] 自查（第 11 章）
> 1. 主键为什么本质上是一种**约束**？1:1 / 1:N / M:N 在 Java 类里分别怎么表达？
> 2. 为什么说「先设计数据库再反推领域模型」是简化且有害的？
> 3. ACID 四条各自保证什么？哪一条与并发直接相关？
> 4. 作者为什么强烈反对存储过程？它的唯一正当理由是什么？
> 5. H2 与 SQLite 都是嵌入式，为什么一个不进生产、一个大量进生产？
> 6. 关系库复杂查询慢的两个根因是什么？作者的排查建议是什么？
> 7. cache aside / read-through / write-behind / write-around 四者**谁负责同步、同步时机**各是什么？write-around 用什么模式补救？
> 8. LRU / Tenure / LFU / MRU 的判据差异？MRU 适合什么场景？
> 9. CAP 在分区时为什么只能在 C 与 A 间保一个？「奇数节点 + 选举 primary partition」缓解了什么？
> 10. 最终一致性意味着什么？作者对「把 NoSQL 调成强一致」的态度是什么？
> 11. NoSQL 四大类别各自的数据模型与代表产品？
> 12. 多层存储策略下，会话存储、图算法、批量对账文件分别该选什么？

---

---

## 第 12 章 Cross-Cutting Concerns（横切关注点：身份 / 安全 / 弹性，p380）

> [!abstract] 本章主线
> 无论用什么架构风格，都有三类**绕不开**的横切关注点：① **身份管理**（认证 Authentication / 授权 Authorization / IAM）；② **安全**（代码内在安全 + 应用整体安全 + 合规标准）；③ **弹性/可靠性**（SLA、集群、HA、DR、RTO/RPO、物理部署层级）。作者的核心主张是：**这些必须做成公司级统一能力，而不是每个应用各造一套**，并且要 **shift-left**（从需求阶段就介入）。

> [!tip] 复习定位
> 本章的「可考性」集中在三组数值与对比：*认证三因素 / RBAC vs PBAC*、*加密 vs 哈希 + 盐*、*MTBF / MTTR / Mean time to repair*、*Hot vs Cold Standby*、*RTO vs RPO*、*五个物理部署层级*。

### 章节引言（p380）

- **为什么是横切**：前面各章覆盖了从需求到框架/中间件的技术面；但**无论构建什么应用、选什么架构风格**，这些关注点都要考虑。
- **统一化的价值**：正确实现身份管理、安全、弹性，既在**架构层面**带来优雅、可扩展、可复用的方案，也在**功能层面**避免重复造轮子、以标准化方式处理问题。

### 12.1 身份管理（Identity management，p382）

- **两件事**：**识别用户**（谁在请求资源/功能）+ **检查关联权限**（是否被允许）。
- **为什么必须统一**：如果功能由不同组件提供（如 [[微服务]] 架构），每个组件都要做同样的检查；**为每个应用各建一套身份基础设施被视为 antipattern**（复杂企业环境尤甚），因为大家目标相同。
- **常见做法**：定义**公司级（company-wide）身份管理策略**，在包括**离岸/off-premises 与微服务架构**在内的所有应用中采用。

- **两个主概念**：

| 概念 | 回答的问题 |
|---|---|
| **Authentication 认证** | 请求访问资源（或执行动作）的人，**确实是**他所声称的那个人吗？ |
| **Authorization 授权** | **谁**可以访问哪个资源、执行哪个动作？（可涉及已认证实体与未认证实体，后者称 **anonymous access 匿名访问**） |

> [!info] 建议复习原书图表：第 382 页 - 图 12.1（Authentication）与第 383 页 - 图 12.2（Authorization）
> 两张图分别画出「用户名 + 密码」的认证流程和「主体 → 资源」的授权判定；核心结论是**认证只解决「你是谁」，授权才解决「你能做什么」，二者必须分离且都由集中式设施提供**。

- **两种交互场景**：
  - **Machine to machine（也称 server to server）**：请求方是应用，例如批处理计算等不直接涉及人交互的流程。
  - **Interactive / user**：人直接与资源交互，因此请求认证与授权。

#### 12.1.1 认证（Authentication，p383）

**认证因素三分类**（区分点是"用户出示什么"）：

| 类别 | 内容 | 例子 |
|---|---|---|
| **Something the user knows**（所知） | 秘密 | 密码、PIN、手机解锁序列 |
| **Something the user has**（所持） | 物理设备或软件制品 | 工牌 badge、硬件 token；证书、软件 token |
| **Something the user is**（所是） | 生物特征 | 指纹、人脸识别；签名 |

**必须记住的三个注意点**
1. **公开信息（如 username）可与认证因素关联**：多个用户可能共享同一个因素（如相同的密码或同一张工牌），靠 username 区分。**无意**共享（两人碰巧选了同密码）可能无害；**有意**共享（多人共用一张工牌）则是安全事件。
2. **组合多个因素是最佳实践**，即 **MFA（multi-factor authentication）**；某些行业（如银行）可能**由法规强制**。其中 **strong authentication（强认证）**特指**至少使用两个属于不同分组的因素**（例如"所知 + 所持"）。
3. **因素可受策略约束**：最常见是**密码规则**（长度、复杂度）与**过期策略**（在可行的情况下强制用户在一定时间后更换因素）。

**用户/密码存在哪**

| 存储方式 | 评价 |
|---|---|
| **LDAP**（Lightweight Directory Access Protocol） | 事实上的**唯一被广泛采用的标准**（1990 年代起）。可视为另一种 datastore：用**连接 URL** 连接，再用属性查询条目；能以多种方式加密密码。对 LDAP 服务器的认证操作叫 **Bind**。著名实现是 **Microsoft Active Directory**（严格说是 LDAP 的扩展，提供多于标准的服务） |
| **关系型数据库** | 常见，但**几乎全是自定义方式**——存用户名/密码的表与列的**命名与格式都没有标准** |
| **文件** | **不可扩展也不高效**，只适合少量用户或测试；常见格式是 **`.htpasswd`**（源自 Apache httpd 认证用的扁平文件，存用户名与密码） |

**密码必须加密存储 —— 而且优选哈希**

- 通用原则：**绝不明文存密码**。若服务器被攻陷，攻击者不应拿到可用密码。
- **对称加密（如 AES）**：用密钥把密码变不可用、再用同一密钥解回来。缺点：**密钥必须安全保存**——攻击者同时拿到密文与密钥就能还原明文。
- **哈希（书中表述为 asymmetrical encryption）**：把密码变成加密串，**（在使用合适算法的前提下）无法在合理时间内反向还原**。好处是**不需要保存任何密钥**；校验时对用户输入的密码施加**同一个哈希算法**再比较结果。即便用户存储被拖走，加密后的密码也基本无用。

> [!warning] 哈希 ≠ 100% 安全（原文 Important Note）
> 理论上不可逆，但仍有技术尝试还原：
> - **暴力破解 brute-force**：拿字典或随机串大量试、逐个哈希后与已知哈希比对。
> - **彩虹表 rainbow tables**：预计算好的「密码 → 哈希」表，效率更高。
>
> **防御手段**：使用**更长、更复杂**的密码，以及 **salting（加盐）**——为哈希后的密码增加随机性。

#### 12.1.2 授权（Authorization，p386）

- **最基本形态**：**没有授权** —— 简单系统里允许已认证用户做任何事。
- **更好的做法**：**细粒度权限**，按用户类型区分 → 引出 **role（角色）** 概念。
  - 角色 = **一组用户**与**一组权限**之间的**链接**；通常映射到**岗位职能或部门**；由权限清单定义（可访问的资源 + 可用的功能）。
  - 用户被关联到角色 → **继承**该角色的权限。

**RBAC（Role-Based Access Control）**
- 视实现不同，一个用户可被赋予**多个角色**，组合方式各异。
- **策略通常是 additive（叠加）**：属于多个角色 → 拿到所有角色的权限并集。
- 但可能有细微变化，**尤其当权限冲突时**；极端情况下某些实现**禁止一个用户关联多于一个角色**。
- **角色继承**：部分实现引入**角色层级**——一个角色可继承其父角色的权限集合，从而形成**模块化**系统。

> [!note] Java 企业界的对应标准
> **JAAS（Java Authentication and Authorization Service）** 是 Java 企业世界里认证与授权的实现标准，可视为**基于 RBAC 的安全系统的参考实现**。

**PBAC（Policy-Based Access Control）** —— RBAC 的替代
- 权限是**针对一组属性用布尔逻辑计算**出来的，形式就是 if-then 语句，多个属性可用 AND / OR 等逻辑运算组合。
- 属性可以**与用户相关**（如用户是否属于某个组），也可以是**其它条件**（如**当前时段、源 IP、地理位置**）。
- **SELinux** 是 PBAC 的常见实现（它是某些 Linux 变体——包括 Android——底层的 Linux 安全模块）。

#### 12.1.3 身份与访问管理 IAM（Identity and Access Management，p387）

**定义**：为客户端应用提供**认证、授权及其它身份安全服务**的系统；其作用是**统一实现**这些特性，使每个应用直接复用并获得足够的安全水平。

**IAM 除认证/授权外还提供**

| 能力 | 说明 |
|---|---|
| **解耦用户存储（decoupling the user store）** | 用户名/密码等可存放在自选技术（LDAP 或数据库）中，**客户端应用无需知道实现细节**；IAM 还能把**多个存储系统统一为一个视图**；更换存储（如 LDAP → 数据库）或新增存储时**客户端应用无需改动** |
| **联邦其它认证系统（federation）** | 可联邦更多 IAM 系统；在**需要跨多个组织访问**的共享系统中特别有用——日常体验就是用 Google / Facebook 第三方登录 |
| **SSO（Single Sign-On 单点登录）** | 只需登录（与登出）**一次**，即可直接访问 IAM 中配置的一整套应用 |

**落地 IAM 的三个关键步骤**（标准与细节随具体 IAM 产品而异）
1. **为 IAM 管理的每个应用做 provisioning 与接入**：通常是把应用配置成指向 IAM。在 **Java 世界**，常见做法是配置一个 **servlet filter** 拦截所有请求；替代方案是 **agent 软件**或**反向代理**实现同样的拦截功能。
2. **检查进入每个应用的每个请求**：若某请求需要认证（访问受保护资源或受限操作），检查客户端是否已认证；**未认证则重定向到认证系统**（如登录表单）。
3. **识别用户**：客户端提供有效凭据后，必须被赋予一个**唯一标识**（相当于用户的"身份证"），用于跨请求识别（并在 SSO 场景下登录其它应用）。实现上通常给客户端一个 **session token**，由客户端保存（如放 cookie），**通常有有限生命周期**。

> [!note] 标准协议
> 实现上述场景的标准方式是 **OAuth** 协议（第 13-15 章不再展开，复习时可结合 [[OAuth]] / OIDC 单独补）。

### 12.2 安全（Security，p388）

> [!warning] 本章最重要的态度：**shift-left security**
> 安全很复杂也很基础。除非安全就是你的主责（对负责整体架构的人来说通常不是），你多半会有安全专家配合；**但必须从软件实现的一开始**（需求收集、设计、开发）就考虑安全的基本影响，避免"架构与开发都做完了才过安全检查，结果发现要改一大堆"（带来成本与延期）。
> 这种做法被称为 **shift-left security**，是 [[DevOps]] 团队的常见实践。

#### 12.2.1 软件内在安全（Intrinsic software security，p389）

- **问题来源**：代码本身可能存在安全漏洞，常因 **bug 或软件测试不足**；主要场景是**畸形或恶意构造的输入**导致软件行为异常。

| 常见漏洞 | 机制 |
|---|---|
| **SQL injection** | 恶意参数被拼进 SQL 字符串 → 应用执行了非预期的 SQL 操作 → 攻击者可访问未授权数据甚至破坏现有数据 |
| **Unsafe memory handling** | 故意构造的错误参数被复制到特定内存区，服务器把它当**可执行代码**解释 → 执行未授权指令；著名实例是 **buffer overflow（缓冲区溢出）** |
| **Cross-site scripting（XSS）** | Web 应用特有问题：攻击者注入**客户端脚本（如 JavaScript）**，被执行后用来窃取数据或执行未授权操作 |

**缓解手段**
1. **Input sanitizing（输入净化）**：检查每个输入的特殊字符与一切不必要内容；**同时检查格式与长度**。
2. **以本地机器上权限受限的用户运行**（权限越少越好）：出现意外安全问题时影响范围可被限制。
3. **Sandboxing（沙箱）**：让应用在**受限环境**中运行，是上一点的延伸；具体技术随应用技术而异——**JVM 本身就是一种 sandbox**，**容器**是另一种实现方式。

> [!note] 作者提醒
> 上述清单**很关键但并不详尽（not exhaustive）**——还必须从应用与系统的**整体安全**角度再看一层。

#### 12.2.2 应用整体安全（Overall application security，p390）

| 手段 | 要点 |
|---|---|
| **网络防火墙 Network firewalls** | 企业安全策略的组成部分，对开发/架构往往**完全透明**（直到你发现某些连接因缺少网络规则而失败）。首要职责：**阻断所有网络连接，除非显式允许**（按端口、协议、IP 等规则）。现代防火墙已能**检查应用层协议**，且**不只部署在基础设施前沿，也部署在各组件之间**。部分编排工具（**Kubernetes**，以及公有云厂商）提供 **network policies**，本质就是充当网络防火墙的 **ACL**。形态可以是硬件（Cisco、Check Point 等）或软件发行版（**PFSense、Zeroshell**） |
| **IPS / IDS（入侵防护/检测系统）** | 防火墙的**扩展**：不只识别授权/未授权路由，还能**检查数据包**，识别已知攻击的**签名 signature**（如 SQL 注入等行为的重复模式）。还能检查网络之外的一面：访问**应用日志**、**运行时检查应用行为**，以识别并阻断恶意行为——这点上类似于工作站上的杀毒软件。常见实现：**Snort、Suricata** |
| **源代码检查（static software analysis）** | 分析代码中的已知 bug；虽是通用技术，可聚焦到安全议题。多数情况下**作为每个发布的标准步骤集成进软件交付周期**；叫"静态"是因为**在软件不运行时**检查（看源码） |
| **依赖版本检查** | 检查应用依赖的版本（如 **Maven 依赖**），对照数据库核对**该版本已知的漏洞**；属于"保持软件持续打补丁与升级"这一通用建议的一部分 |

#### 12.2.3 安全标准与法规（Security standards and regulations，p391）

- **背景**：安全在金融、国防、医疗、公共部门等行业是核心，但其实是**任何场景都不能忽视的跨领域概念**；因此存在一套套**有时由法律或行业标准（如银行协会）强制**的法规。

| 标准 | 性质 | 要点 |
|---|---|---|
| **PCI DSS**（Payment Card Industry Data Security Standard） | 信用卡支付 IT 系统的**极广泛**标准 | 目标：减少欺诈、为持卡人建立最大程度的信任与安全。规则**既约束系统本身**（访问控制、网络安全），**也约束 IT 人员如何操作这类系统**（定义角色与职责） |
| **Common Criteria（CC）** | 国际标准 **ISO/IEC 15408** | 认证一套用于检验 IT 系统安全性的测试；由**授权机构**执行，通过认证的系统登记在**官方列表**上 |
| **OWASP**（Open Web Application Security Project） | 开放、分布式倡议（不是集中式认证机构） | 提供应用安全（尤其 **Web 应用安全**）的工具、测试与最佳实践，并维护**已知安全问题清单**。分发 **Dependency-Check**（识别易受攻击的软件依赖）与 **Dependency-Track**（监控与检查依赖使用情况） |

> [!tip] 复习抓手
> PCI DSS = 支付行业强制；CC = 产品/系统级认证（ISO/IEC 15408）；OWASP = 开发者日常可自助使用的工具与清单（Dependency-Check / Dependency-Track 直接接进 CI）。

### 12.3 弹性（Resiliency，p392）

- **与安全的分工**：安全防的是**欺诈、数据窃取等不当行为**；但应用还会因为**流量峰值过载、软件 bug、硬件故障**而宕机或降级。
- **核心（且常被低估的）概念是 SLA**（Service Level Agreement 服务等级协议）：试图**量化**（并通常以合同约束）服务应遵守的若干核心指标。

#### 12.3.1 Uptime（可用时长，p392）

- **最常用的 SLA**，度量系统可用性；对提供**基础组件**（连接性、存储访问）的服务很有意义。
- **复杂系统里难定义**：如整个应用或一组应用（微服务架构），应用可能**依然"可用"，却返回错误内容，或只显示静态页面**（所谓 **courtesy page**，说明系统当前不可用）。
- → **正确做法**：把 uptime **限定到具体功能**，并定义这些功能的**期望行为**（例如这些功能应提供哪些数据）。
- **度量方式**：按既定周期的百分比，例如 **99.9% per year**。

**两类中断**

| 类型 | 成因 | 应对 |
|---|---|---|
| **Planned downtime（计划内）** | 维护或其它可预测操作，如部署 | 减少发布次数可降低计划内停机——但**对现代系统不切实际**，因为会降低敏捷性、拉长上市时间；替代方案是 **rolling releases** 等技术在发布/维护期间**继续提供服务（可以是降级模式）** |
| **Unplanned downtime（计划外）** | 不可预测事件：系统崩溃、硬件故障 | 本章后续技术（尤其云原生架构下）用于提升 uptime |

**计划外停机的三个子指标（sub-metrics）**

| 指标 | 定义 | 读数高/低意味着什么 |
|---|---|---|
| **Mean time between failures（MTBF）** | 两次服务中断之间的平均时间（中断定义可宽可严：从完全宕机到响应错误） | **时间短** → 即便总体 uptime 达标，也应视为**不稳定**，需要修复或加固 |
| **Mean time to recovery（MTTR）** | 从宕机到**恢复运行**的平均时间（含任何绕行方案/人工修复，被视为**临时**修复） | **高** → 可能需要更好的支撑工具，或团队需要更好的培训 |
| **Mean time to repair** | 与上一个类似，但度量**彻底解决**问题 | 与 recovery 的差异**微妙且主观**；**高** → 可能意味着系统设计不佳，或缺乏良好的排障工具 |

> [!note] 其它可纳入 SLA 的指标
> 例如 **API 响应时间**（可写成"90% 的调用应在 X 内响应"）、**错误率**（每天成功调用的百分比）等。
> **原文标注**：书中给出的示例数值是 "**90% of the calls should respond in under 1 millisecond**"（90% 调用 1 毫秒内响应）。对跨网络的 API 而言 1 毫秒是**极其苛刻**的量级，疑为笔误（常见写法应为 1 second / 数百毫秒）。此处**如实保留原文数值并标注存疑**，不代为改写。

#### 12.3.2 提升系统弹性（Increasing system resiliency，p394）

**集群 Clustering —— 最常用（有时被滥用）的手段**
- **定义**：一组**以镜像方式并发工作**的组件；集群内有机制在 **2 个或更多实例之间持续共享系统状态**，从而在其中一个系统发生（计划内或计划外）停机时保持服务运行。
- 集群还可以**对每个子系统（网络、存储等）做冗余实现**，以在支撑基础设施故障时进一步提升弹性。
- **代价与约束**：搭建通常复杂；可靠性提升**有性能代价**（状态复制的开销）；还有若干限制，如**网络延迟**与**服务器（节点）数量**。

> [!warning] 集群与 CAP 的关系
> 集群内的数据可视为**分布式存储**，因此**必须服从 CAP 定理**（见第 11 章 NoSQL 一节）。

- **流量入口**：集群通常依赖网络设备（**网络负载均衡器**）指向每个节点，故障发生时把请求重定向到仍存活的节点，恢复系统完整可用性。
- **节点通信**：使用专门协议，通称 **heartbeat protocol（心跳协议）**，通常通过网络或文件系统交换特殊消息。**Java 中实现心跳与 leader election 的广泛使用库是 JGroups**。

**Split-brain（脑裂）与 quorum（法定人数）**
- **Split-brain**：集群被分成两个（或更多）**无法通过心跳互通**的子集，通常因两个子集间网络中断（物理断线、误配置等）。此时**一方无法判断**另一方是"还活着但心跳不可见"还是"已经挂了"。
- **后果**：为保持**数据一致性**（CAP 中的 C），集群可能**停止运行**（或至少**停止写功能**），以避免在两个互不通信的部分处理冲突操作。
- **Quorum**：集群正常运行所需的节点数，**通常固定为"半数节点 + 1"**；通常用于**选举集群 leader**（leader 可能是集群中唯一运行的成员，或更常见地承担集群协调职责，如宣告集群是否完全可用）。
- **为什么用奇数节点**：为正确处理 split-brain，集群通常由**奇数个节点**组成 —— 一旦分裂成两个子集，**必然有一个是多数派**（继续运行），另一个是少数派（关闭，或至少拒绝写操作）。

> [!tip] quorum 的替代方案：witness（见证节点）
> 集群可以用**偶数**节点实现，再加一个**特殊节点**（通常放在云上或远程位置）充当 **witness**。发生分裂时，见证节点**能连通每个子集**，从而决定哪一半继续运行。

#### 12.3.3 其它提升可靠性的技术（p395）

**HA（High Availability 高可用）**
- 与集群类似，**关键区别**是：正常状态下**并非所有节点都在服务请求**；通常由**一个（或少量）primary 节点**运行并服务，外加**一个或多个 failover 节点**待命，在 primary 故障时接管。
- 恢复时间取决于实现与**需要恢复的数据量**：

| 形态 | 状态 | 恢复速度 |
|---|---|---|
| **Hot Standby** | 接管系统**已启动运行**，且与 primary 基本对齐 | 快 |
| **Cold Standby** | 故障转移服务器通常**关机且缺数据** | 慢（需要一些时间才能完全可用） |

**DR（Disaster Recovery 灾难恢复）**
- **Cold Standby 的极端形态**；**常由法律强制**；部署在**远程地理位置**，**周期性对齐**。
- 「多远」与「多久对齐一次」是**随系统关键程度与预算变化**的参数。
- 用途：整个数据中心**完全损毁**时恢复（**火灾、地震、洪水**等）。这类事件虽罕见，但**不做准备就意味着巨额损失或系统无法重建**。

**Backup and Restore（备份与恢复）**
- 持续备份**数据与配置**对在灾难或意外数据丢失（人为错误、bug）后重建系统**至关重要**。
- 备份数据还应**周期性做恢复测试**以校验数据完整性，**尤其在（被建议的）数据加密情况下**。

**两个关键指标**

| 指标 | 定义 | 典型取值 |
|---|---|---|
| **RTO**（Recovery time objective） | primary 节点失败后，**failover 节点接管所需的时间** | 集群场景可接近 **0**（节点都已运行）；DR 场景可以很高（可接受，因为灾难概率极低） |
| **RPO**（Recovery point objective） | **可接受丢失的数据量**：可按时间（距上次同步的分钟/小时/天）、记录数等度量 | 集群可接近 **0**；DR 可以相当高（例如 **24 小时**） |

**物理部署层级（从最强到最弱，成本也随之下降）**

| 层级 | 能抵御 | 成本 / 代价 |
|---|---|---|
| **不同物理数据中心**（云厂商常称 **availability zones**，并按地理区域分组以说明与用户的距离） | **最高等级弹性**，尤其当数据中心彼此相距很远时 | 最贵：跨中心连接**昂贵且延迟高** |
| **同一数据中心的不同房间** | 房间之间可高度独立（**专用供电线路、不同网络设备、独立空调**）；但**地震/洪水/火灾会同样影响所有房间** | 比多中心便宜，房间之间连通性很好 |
| **不同机架 rack** | 只影响单个机架的局部问题（**本机架网络硬件故障、电源适配器故障**）；**停电或空调缺陷几乎必然影响全部实例** | 更便宜；但对重大灾难**弹性很差**，**完全不适合用来实现真正的 DR** |
| **同一机架的不同机器** | 仅**本地硬件故障**（磁盘、内存、CPU） | 更便宜；连"电源适配器故障"这种小问题都几乎必然影响集群可用性 |
| **同一物理机（容器 / 服务器虚拟化）** | **不提供任何硬件故障保护**；唯一提升是对**软件崩溃**有一定隔离 | 最容易、最便宜 |

> [!note] 现代演进（与云原生对接）
> - 上述手段**在云原生应用出现之前**就已存在；但一些**现代演进**（如第 9 章讲过的 **saga pattern**）更契合微服务这类现代应用。
> - **可靠性责任在转移**：过去可靠性**只在基础设施层**处理（高可用硬件、冗余网络连接）；如今更常见的是设计**"知道自己运行在哪里、有多少实例在并发运行"的应用架构**，从而可以在检测到其它节点故障时使用**混合策略提供降级功能**（例如**只读模式**），把整体中断时间压下来。
> - **功能分级 tiering**：给不同功能/微服务按**严重程度与所需 SLA** 打标签 → 部分功能部署在**高弹性、昂贵、地理分布**的系统上；另一些被视为**可牺牲/不那么重要**的功能部署在**更便宜**的基础设施上，接受它们在某些情况下会被中断波及。

> [!question] 架构师的取舍
> 即便你永远不会去完整设计一个（或多个）数据中心的可用性方案，**了解应用可用性的基础知识仍然有益**——它能让你设计出「正确」的应用（尤其是云原生、微服务形态的），从而**大幅提升系统整体可用性**。

### 小结与延伸阅读（p399）

- **Summary（p399）**：概览了影响软件架构的各类横切关注点及其支撑系统与工具——① 应用内（尤其多组件/微服务架构下）**身份管理**的多种方式；② 设计与实现应用时需要考虑的安全事项（**内在安全 + 整体安全**），在 **shift-left** 思路下这也是 DevOps 场景管理安全的方式；③ **应用弹性全景**：集群是什么、用集群的代价、以及 HA / DR 等替代方案。
- **Further reading（p399）**：
  - Neil Daswani, Christoph Kern, Anita Kesavan：《Foundations of Security: What Every Programmer Needs to Know》
  - Keycloak 社区：Keycloak OpenSource IDM（https://www.keycloak.org）
  - Evan Marcus, Hal Stern：《Blueprints for High Availability: Timely, Practical, Reliable》

> [!question] 自查（第 12 章）
> 1. 认证三因素是什么？**strong authentication** 与一般 MFA 的区别？
> 2. 为什么密码**哈希**优于**对称加密**存密码？哈希后又靠什么抵御暴力破解与彩虹表？
> 3. LDAP / 关系库 / 文件三种用户存储的取舍？Bind 指什么？Active Directory 与 LDAP 什么关系？
> 4. RBAC 与 PBAC 的判定依据有何不同？JAAS、SELinux 分别对应哪一个？
> 5. IAM 除认证授权外还提供哪三件东西？Java 应用接入 IAM 的常见技术手段是什么？
> 6. 三类代码内在漏洞（SQLi / 内存不安全 / XSS）的机制与三种缓解手段？
> 7. 防火墙与 IPS 的能力差异？Kubernetes network policies 本质是什么？
> 8. PCI DSS / Common Criteria（ISO/IEC 15408）/ OWASP 三者性质差异？OWASP 的两个依赖工具叫什么？
> 9. MTBF、Mean time to recovery、Mean time to repair 三者的区别与"读数异常"说明什么？
> 10. 什么是 split-brain？quorum 通常怎么定？为什么建议奇数节点？witness 解决什么问题？
> 11. Hot Standby / Cold Standby / DR 三者的关系？RTO 与 RPO 分别度量什么？
> 12. 五个物理部署层级各自的防护边界与成本排序？哪一层"完全不适合做 DR"？

---

---

## 第 13 章 Exploring the Software Life Cycle（软件生命周期，p402）

> [!abstract] 本章主线
> 一条完整的**交付流水线**：**版本控制**（Git / 分支策略 / 语义化版本）→ **测试**（单元 / 集成 / 端到端 / 性能 / UAT，以及 mock、临时环境、覆盖率）→ **部署**（构建 / 制品仓库 / 落地运行）→ **CI/CD**（pipeline 步骤与工具）→ **发布**（蓝绿 / 滚动 / 金丝雀 / A/B / 流量影子）→ **维护**（四类维护与技术债）。
> 复习时要能**从上到下把 pipeline 每一步说出来**，并说清「**部署 ≠ 发布**」这一关键区分。

> [!tip] Technical requirements（p402）
> 本章源码：https://github.com/PacktPublishing/Hands-On-Software-Architecture-with-Java/tree/master/Chapter13

### 13.1 源代码管理 SCM（Source Code Management，p402）

- **SCM 是任何软件项目（含极小项目）的必备项**；如今 SCM 基本就是 **Git** 的同义词，历史替代包括 **CVS（Concurrent Versions System）** 与 **Apache Subversion（SVN）**。
- **基本功能**：**备份、共享、版本化**源代码 —— 但这些功能有很多细微之处。

#### 13.1.1 Git 入门（Introducing Git，p402）

- **出身**：由 Linux 之父 **Linus Torvalds** 创造，用于支撑 Linux OS 自身的开发。
- **成为事实标准的三个特性**：

| 特性 | 含义 |
|---|---|
| **重度去中心化** | 每个开发者都能用**本地仓库**工作，即使没有远程服务器（如断网环境）也能版本化、分支等；同时**性能上非常可扩展** |
| **密码学哈希 ID** | 每个版本关联一个**密码学哈希 ID** → 文件历史易于重建，且**难以篡改** |
| **复用成熟协议** | 依赖 **HTTP、SSH、FTP** 等常用协议 → 易于在既有环境中使用 |

- **必记命令**：

```bash
git init [local folder]        # 在本地初始化一个新仓库
git clone [repository]         # 创建已有仓库的本地副本
git add [files to be added]    # 把一批文件加入 staging area（提交前的中间步骤）
git commit -m [commit message] # 把暂存区的文件提交到仓库
git branch [branch name]       # 创建新分支
git tag [tag name]             # 创建新标签
git push [remote] [branch]     # 把本地变更推送到远程仓库的指定分支
```

- **branch（分支）**：一种把「可能对其余系统产生影响的一组实现（如新的大版本）」**隔离存放**的区域，之后可与主开发合并。
- **tag（标签）**：与分支类似，但**基本不可变**；常用来标记代码中的**重要事件（如一次发布）**，便于识别那一刻的代码状态并**可能重建它**。

> [!warning] 克隆认证的安全建议
> 认证方式之一是把用户名密码放进 URL（`git clone https://username:password@remote`），但**更好的选择（如使用 token）更可取**。

#### 13.1.2 Git Flow（p404）

- **定位澄清**：尽管名字叫 Git Flow，它**并不是 Git 的前置要求**，理论上也可以用其它 SCM 工具实现；只是**通常与 Git 一起使用**。它是一种**管理/存放开发、创建发布、结构化处理代码方式的完整套路**。
- **常驻分支模型**：

| 分支 | 角色 |
|---|---|
| **Main** | 存放代码的核心线，**开发者不应直接在上面工作** |
| **Dev / develop** | 从 Main 创建，存放 work in progress |
| **Feature** | 开发者从 Dev 复制出来的分支，用于承载**某个具体特性** |
| **Release** | 特性足够多后从 Dev 创建，用于发布 |
| **Hotfix** | 生产出问题时从 Main 创建，用于生产修复 |

- **流程**：
  1. 特性完成 → 合并回 Dev。理论上同时在开发的特性不多，合并不会太难；**现实中常有多个特性并行**，合并回 Dev 会稍难。
  2. 特性足够多 → 从 Dev 建 **Release** 分支，进行 **feature freeze（特性冻结）**：此后提交到该分支的代码**只能服务于发布，不得新增特性**；测试进行期间开发者只提交 **bug fix**；发布需要的其它文件（文档、脚本）也加在这里。
  3. 发布就绪 → 在该分支上**打 tag**（冻结到特定版本），然后 **Release 合并回 Main 与 Dev**，以便下个版本开发开始。
  4. 生产出问题 → 从 **Main** 建 **Hotfix** 分支做修复，**尽快合并回 Main 与 Dev**。

> [!info] 建议复习原书图表：第 404 页 - 图 13.1（Feature development in Git Flow）、第 405 页 - 图 13.2（Release management）、第 405 页 - 图 13.3（Hotfix development）
> 三张图分别展示 Feature→Dev、Dev→Release→（Main+Dev）、Main→Hotfix→（Main+Dev）的合并路径；核心结论是**Git Flow 用"多分支 + 频繁合并"换取发布过程的可控与可追溯**，代价是**合并成本高、节奏慢**。

> [!warning] 作者的评价
> Git Flow 需要**很多不同的分支与合并操作**，略显复杂；而且**被认为不太适合现代应用开发方式（如 CI/CD 与 DevOps）**。对这类场景，**trunk-based development 是更好的选择**。

#### 13.1.3 Trunk-based development（p406）

- **做法**：比 Git Flow 简单得多 —— 基本**所有开发者都在同一个分支（通常是 main）上工作**；允许为本地开发建分支，但建议**生命周期尽可能短**，并**尽快（至少每天）合并回主分支**，以保证开发一致、测试通过、不破坏项目其它部分。
- **与 CI/CD 是绝配**：可以有自动化流程**持续检查主分支的完整性**（如每次合并后）；测试失败时**可以回滚变更**，或由团队某人（通常是提交者）专注修复。
- **发布**：主分支**可以随时发布到生产**（承载全部最新开发）；**每次发布前打 tag**，以保证发布的可追溯性与可复现性。

| 优点 | 缺点 |
|---|---|
| 更易实现与维护 | 要求每个项目贡献者**有很高的经验与投入** |
| 变更管理成本低：**合并更小、更频繁** | **bug 或其它坏代码溜进主干（乃至生产）的可能性增加** |

#### 13.1.4 语义化版本（Semantic versioning，p406）

- **背景**：每次发布时源码被冻结（通常用 tag）并**唯一标识**以便维护；如何选这个唯一标识符有很多理论，作者认为**语义化版本**尤其优雅有效。
- **格式 `x.y.z`（如 1.2.3）**，每位递增都有精确含义：

| 位 | 名称 | 递增含义 |
|---|---|---|
| x | **major** 主版本 | 重大更新：新特性、重新架构、技术变更；最重要的是**可能有破坏性变更（含对外暴露 API 的变更）** |
| y | **minor** 次版本 | 新功能（也可以不小），但**应向后兼容**，即不改动对外暴露的 API |
| z | **patch** 补丁版本 | **仅 bug fix**；不应包含新特性（除非极小），当然也不能有 API 破坏性变更 |

- **归零规则**：major 递增 → minor 与 patch 归零（`1.2.3` 破坏性变更 → `2.0.0`）；minor 递增 → patch 归零（`1.2.3` 加向后兼容特性 → `1.3.0`）。
- **可进两位**：每位可以到两位数且不影响其它位（`1.9.3` 的 minor 递增 → `1.10.0`）。
- **可选标签**：

| 标签 | 含义 |
|---|---|
| **RELEASE** | 标识已发布到生产的版本 |
| **ALPHA** | 初步版本，**不面向生产** |
| **RC**（Release Candidate） | 接近生产，但可能还需要更多测试 |

- **约定**：把 **major 置为 0** 用来标识**项目初稿**（如原型，不打算稳定）。

### 13.2 测试（Testing，p407）

> [!note] 与第 4 章的关系
> 第 4 章讲 [[TDD]] 时已快速触及单元测试概念；本章做更深入的考量，并补回此前被视为理所当然的一些话题。

#### 13.2.1 单元测试（Unit testing，p407）

- **定义**：为**最小可识别软件单元**提供（通常是自动化的）测试；在 Java 世界即**类与方法级别**。做法是：用一组既定输入调用方法，并**用断言检查输出是否符合预期（包括预期的失败）**。
- **优点**：每个方法被单独测试 → 测试可以**简单且普遍**；bug 能被**早发现、且定位到引入它的确切位置**（至少精确到方法）。
- **局限**：**不易发现**由**边界条件**、**复杂系统之间的交互**、或**与外部系统交互**引起的 bug。

**JUnit（Java 单元测试的事实标准，写作时版本为 5）**
- 提供定义单元测试并集成进 **Maven / Gradle** 等常见工具链的标准与设施；也易于从常见 IDE（如 **IntelliJ**）运行。
- **Maven 目录约定**：测试类放 **`src/test/java`**，应用代码放 **`src/main/java`**。测试类可**镜像相同的包结构**；发布阶段测试类可被丢弃、不进入发布产物。
- **识别规则**：JUnit 自动考虑（并运行）**类名以 `Test` 开头或结尾**的类中包含的测试。
- **注解与断言**：

| 元素 | 作用 |
|---|---|
| `@Test` | 标识每个测试方法 |
| `@BeforeAll` / `@BeforeEach` | 测试前准备资源（`@BeforeAll` 全部测试前执行一次；`@BeforeEach` 每个测试方法前执行） |
| `@AfterAll` / `@AfterEach` | 测试后清理（安全关闭数据库连接、清理数据 ID 等） |
| `@Order` | 控制测试执行顺序 |
| `AssertEquals` / `AssertTrue` / `AssertFalse` | 检查预期结果的断言工具方法 |

- **执行**：通常作为一步集成进构建链（Maven 构建的一环或更复杂的 pipeline），可持续看到什么在跑通、什么在失败，常以**红绿灯**形式可视化构建报告。

**示例（原书 p408-411，`HelloWorld` + `HelloWorldTest`）**

```java
// src/main/java/it/test/HelloWorld.java
package it.test;
public class HelloWorld {
    private String who;
    public HelloWorld() {
        this.who = "default";
    }
    public String getWho() { return who; }
    public void setWho(String who) { this.who = who; }
    public String doIt() {
        return "Hello " + this.who;
    }
}
```

```java
// src/test/java/it/test/HelloWorldTest.java
package it.test;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import io.quarkus.test.junit.QuarkusTest;   // 原书保留了该 import（示例来自 Quarkus 工程，但本类未直接使用）
public class HelloWorldTest {
    HelloWorld hello;
    @BeforeEach
    public void buildHello() {
        this.hello = new HelloWorld();
    }
    @Test
    public void testConstructor() {
        Assertions.assertEquals(this.hello.getWho(), "default");
    }
    @Test
    public void testGetterSetter() {
        String name = "Giuseppe";
        this.hello.setWho(name);
        Assertions.assertEquals(this.hello.getWho(), name);
    }
    @Test
    public void testDoIt() {
        String name = "Giuseppe";
        String expected = "Hello " + name;
        this.hello.setWho(name);
        Assertions.assertEquals(this.hello.doIt(), expected);
    }
}
```

**这段代码要记住的四个点**
1. 测试类与实现类**同包（`it.test`）** —— 因为实现在 `src/main/java`、测试在 `src/test/java`；测试阶段两者都算源文件夹，**构建产物时可丢弃测试文件夹**。同包让我们**可以访问被测试类的 protected 字段与方法**。
2. 类名**以 `Test` 结尾** → 提示 JUnit 该类包含测试。
3. `@BeforeEach buildHello()` 在每个测试方法前执行；真实世界里这里要做很多有意义的事（**初始化假数据、连接外部系统**）。`@BeforeAll` 在所有测试前执行一次；`@AfterEach` / `@AfterAll` 用于 **teardown**（关闭数据库连接、清理必要的数据 ID）。
4. 每个测试方法用 `@Test`，并用 `Assertions.assertEquals` 断言；`assertTrue` / `assertFalse` 也可用。可用 **static import** 让代码更可读。

> [!note] 原文标注
> 示例中 `import io.quarkus.test.junit.QuarkusTest;` 被保留但**该注解并未使用**（类是纯 JUnit 测试），推测为从 Quarkus 示例工程复制遗留，**如实标注，未作删改**。

**运行与结果处理**
- 运行命令（原书示例）：**`mvn clean test`** → 构建成功并给出已执行测试的回顾。
- **测试失败则默认构建失败**。若明知某个测试会失败（如 [[TDD]] 中方法尚未实现），可用 **`@Disable`** 跳过该测试，或跳过整个测试阶段（**通常不建议**）。
- 大项目里测试结果通常**被保存并归档**：简单做法是保存带测试回顾的控制台输出；用广泛的 Maven 插件 **Surefire** 可以很方便地把测试结果存为 **`.xml` 或 `.html`** 文件（更完整的商业测试套件也能做类似的事）。

> [!info] 建议复习原书图表：第 411 页 - 图 13.4（Test execution in the command line）
> 命令行执行 `mvn clean test` 的结果截图；核心结论是**测试执行被当作构建链的一环，测试失败即构建失败**，从而让质量门禁自动化。

#### 13.2.2 超越单元测试（Beyond unit testing，p412）

单元测试是最基础、最底层的一步；要捕捉更复杂的类间交互 bug，需要更多测试技术：**integration、end-to-end、performance、UAT**。

**① 集成测试 Integration testing（p412）**
- 单元测试测最原子的模块（方法、类），集成测试聚焦于**这些模块彼此之间的交互**（而不是整个系统）：把类放在一起互相调用，检验更复杂的测试场景；**每个测试涉及多于一次方法调用，通常来自不同的类**。
- 粒度没有固定规则；**有些人干脆放弃集成测试、只做端到端**。作者建议：**至少为较复杂的功能加集成测试**，尽量涉及**两三个类**，模拟核心特性或**最受变更/问题影响**的部分。
- 有专为集成测试设计的库（如 **arquillian**），但 **JUnit 完全可用且被广泛使用**（复用同样的断言与 setup 设施），区别只在于：不为每个方法/类写测试，而是**链式调用方法、把不同类接在一起**来构造更复杂的交互。

**② 端到端测试 End-to-end testing（p413，也称 system testing）**
- 把集成测试的思路再推一步：测试**每个功能整体**，**包括外部系统（如数据库）**——这些外部系统通常作为测试工作的一部分被**专门提供并维护**。"功能"可有很多定义方式，如今通常**等同于 API** 的概念。
- **做法**：调用一个 API（或以其它方式触发功能），传入已知输入，然后检查预期输出；**除 API 响应外，还要检查本应被改变的外部系统的状态**（如数据库中被修改的东西，或本应被联系到的外部系统，如发送邮件）。
- **视角差异**：系统**从外部被测试**；而前述技术更聚焦源码（更像从项目内部看）。

| 优点 | 缺点 |
|---|---|
| 对系统整体行为有良好把握 | **不如单元/集成测试稳定**：某个方法的小改动可能导致依赖它的大量端到端测试失败（而这些改动在单元/集成测试中可能未被发现或影响更小） |
| — | **粒度更粗** → 更难理解问题出在哪、为什么坏 |

- **工具形态**：多为**独立平台**，而非 JUnit 这类库/框架；且端到端测试**基本与语言无关**（入口是 API 或 UI）→ Java 项目通常不需要专门的测试工具，任何能在该层面交互的工具都可用。
- 常见方案：**LoadRunner**（商业，原由 HP 构建、现属 **Micro Focus**，某些项目中的标准）、**SmartBear** 测试套件，以及免费套件 **JMeter、Cypress、Karate、Gatling、Selenium**；**后两者（Gatling、Selenium）更专注于自动化 UI 交互**——提供模拟真实用户操作 Web 浏览器的基础能力，从而检查全部预期行为。

**③ 性能测试 Performance testing（p414）**
- 是端到端测试的**特例**：不（只）关注每个 API/功能是否正确实现（这被视为既定前提），而关注**系统容量**与**不同负载下的响应时间**；工具可与端到端类似，但**最终目标不同**。
- 度量指标见第 6 章 Designing for large-scale adoption 一节：**throughput（吞吐）、response time（响应时间）、elapsed time（耗时）**。

| 场景 | 定义 | 目的 |
|---|---|---|
| **Load testing 负载测试** | 按**既定负载**测性能，负载通常接近生产预期（或夸张版，如把预期并发用户数**翻倍**） | 验证常态/高峰表现 |
| **Spike testing 尖峰测试** | 常与上者一起跑；模拟**流量的突然变化** | 检验**可伸缩性**与**突增后的恢复时间**：允许流量突增后**轻微变慢**（预期系统会用 autoscaling 适应），但要**测量恢复需要多久** |
| **Stress testing 压力测试** | 把前两类推到极端 | 通过测量系统能正确处理的**最大流量**来给系统做基准测试 |

> [!tip] 压测的观测建议
> 无论工具与目标如何，强烈建议在压测时**观测系统整体**：包括 **OS 参数（内存、CPU、网络）**与**外部系统（如数据库）**，以发现瓶颈并理解系统如何调优得更好。

**④ 用户验收测试 UAT（p414）**
- 技术上与端到端测试相近（同样聚焦功能整体），但**关键差异**在于：**测试应由功能分析师、业务人员或项目出资方主导**——不是说要他们亲自跑测试，而是**测试结构（验收标准、被测功能的优先级）应由这些团队设定**，且通常从**最终用户视角**出发（这也是这一阶段名字的由来）。
- 允许一部分**手工**完成（用户像最终用户那样直接浏览功能）；更确定的做法是**用类似端到端的自动化工具跑 UAT**；即使如此，通常仍会保留一小部分手工，即 **smoke test（冒烟测试）**——结构化程度更低，目的是对应用行为有个总体印象。

> [!note] UAT 与其它测试的核心区别
> **测试必须围绕业务能力（business capabilities）设计** —— 每个测试用例应关联到**一个具体需求**，以证明该需求在当前版本中已实现。这正好接上第 2 章「每个软件需求都应当是可测试的」。
> **UAT 成功执行是生产发布的大门（gateway）**（这就是 acceptance 的含义）。小问题出现时可能仍带已知问题上生产；问题太多或涉及关键特性 → 必须修复，发布可能被取消或延期。

> [!warning] 别只靠 UAT
> UAT 是**最高级别**的测试，但必须**对前面每一种测试技术都有策略**，否则软件很可能测试不全、易出错。

#### 13.2.3 更多关于测试的考量（Further testing considerations，p415）

**① 与外部系统交互（p416）**
- 多数测试阶段（有时甚至单元测试）都会涉及外部系统：数据库、邮件服务器、Web 服务。
- **方案一：mock** —— 实现专门的自定义类来**模拟**与这些系统的交互，而不是只提供假值。Java 中极广泛使用的 mock 库是 **Mockito**（简单但非常完整，能编排方法以可编程方式响应请求，模拟外部系统行为）。
  - 优点：主要由代码驱动、**维护量极小**。
  - 缺点：**有效性有限**——只测了交互的一小部分，**常忽略与外部系统的连接（以及那里可能出错的地方）**，且不是针对真实（或接近真实）系统测试。
- **方案二：用简化版真实外部系统** —— 最常见的是用 **H2**（第 7 章的嵌入式数据库）替代完整数据库系统；理由是真实系统可能更难、更贵，而简化工具更易在测试环境中自动化使用。
- **作者的边界**：按第 9 章 12-factor 应用的 **backing services** 概念，**在测试中使用与生产不同的外部服务应被视为潜在的不稳定来源**（行为可能与真实系统不同）→ 尤其**端到端测试与 UAT 阶段，强烈建议使用尽可能接近生产的外部系统**。

**② 临时测试环境 Ephemeral testing（p416）**
- **做法**：按需创建完整测试环境 —— 测试所需的整套组件（含应用与外部系统）**在每次测试运行前按需创建**，并**填充测试执行所需的数据与配置**；**跑完即可销毁**，避免闲置时浪费计算资源。
- 特别适合 **IaaS 与 PaaS** 环境（便于环境创建与销毁的脚本化和自动化）；它们还能**重建外部服务（如数据库）**，因此是克服 mock 局限的好办法。
- **Testcontainers**（www.testcontainers.org）：非常适合此场景的开源框架；支持 JUnit（及其它测试框架），提供**即用即弃的容器化测试设施实例**（常见数据库、Selenium 浏览器等）。

**③ 代码覆盖率 / 测试覆盖率与维护（p417）**

| 概念 | 定义 | 度量方式 |
|---|---|---|
| **Code coverage 代码覆盖率** | **每一行代码**（包括 if 条件、循环等之后才到达的行）都至少被一个测试用例命中 | 靠外部工具；最常用技术是 **bytecode instrumentation**（利用 JVM 的特殊特性在测试运行时逐行检查代码执行情况）；常用库 **Cobertura、JaCoCo** |
| **Test coverage 测试覆盖率** | 作者认为**更不"科学"**：代码覆盖率可精确度量（测试执行到的代码行数 / 总行数），而测试覆盖率围绕多种视角 | 见下 |

> [!warning] 代码覆盖率的局限
> 它是测试完整性的**基线**：必须定义阈值，低于阈值应视为测试不完整（**尤其新增功能与模块时**）。
> 但**代码覆盖率不能保证所有功能都被测到**，也不能保证测试数据**完整且足够多样** —— 因此才需要 test coverage。

**Test coverage 的常见视角**
- **Features coverage**：被测功能数 / 应用总功能数。
- **Requirements coverage**：有效被测的需求数 / 软件实现的总需求数。
- **Device coverage**（对 Web/移动应用尤其有意义）：被测的**不同配置数**（不同移动设备、多个 OS 版本、多个浏览器版本等）。
- **Data coverage**：被测的不同输入与配置；组合可能真的无限、极难穷尽，但**输入越多样，越能防住意外行为**。

**持续改进的闭环**
- 两者都应**持续度量并尽量改进**：覆盖新特性新增的代码；对照**当前软件版本发现的 bug**，思考能否改进测试覆盖以便未来捕获同类 bug。
- **客户报错报告特别有用**：很多应用（尤其移动应用）在出错后让用户把错误详情发给应用团队 → 团队得以查看**该次错误的特定条件（所用输入、所用设备、软件版本）**，并可能**扩展测试套件（从而提高测试覆盖率）**来覆盖类似场景。

**何时跑什么测试**
- 跑完整测试套件（含人工操作员执行的验收测试）可能**昂贵且耗时** → 常见做法是**不同场景跑不同套件**（修个小 bug 或加个小功能时，可能只跑一个子集）。
- 但随着**测试自动化越来越普及**、云让**即用即弃的测试环境**成为可能，**建议尽可能多测，尤其性能测试** —— 这样更容易判断被测版本是否引入了性能问题。
- 极端形式叫 **continuous testing（持续测试）**：**每次代码或配置变更（哪怕最小）之后都以自动化方式运行完整测试套件**。

### 13.3 部署（Deploying，p419）

> [!note] 本章对 deployment 的界定
> "部署"是个很宽的词，可泛指从开发到上生产的整个生命周期；本章特指**软件被编译、被恰当打包、应用正确配置**的那一阶段；软件随后被运行并让用户可访问，那属于 **releasing**（发布）。

#### 13.3.1 构建代码（Building the code，p419）

- **本质**：编译并打包成可部署产物（Java 是 **`.jar` / `.war` / `.ear`**），由 **JDK 自带工具（尤其 `javac`）**完成。
- 现实中还至少包含**依赖管理**，以及**代码格式化、资源/配置文件解析、执行单元测试**等诸多步骤。
- **Apache Maven**（全书反复使用）值得架构师关注的特性：
  1. **用标准方式（`pom.xml`）定义构建指令**：pom 收集**依赖列表**（含仅测试期需要、仅开发期需要的依赖），还能**指定编译与打包步骤**并为每步提供配置。
  2. **基于 plugin 的可扩展系统**：可找到（或自行实现）不同插件来跑测试、生成文档、生成代码等部署时有用的步骤。
  3. **可定义项目间层级**，并用 **GAV（Group, Artifact, Version）坐标标准**唯一标识每个软件产物：

| 坐标 | 含义 |
|---|---|
| **GroupId** | 项目的命名空间 / 包 |
| **ArtifactId** | 项目的标识名 |
| **Version** | 版本 |

- **其它构建工具**：
  - **Ant**：若干年前广泛使用，**更像脚本、不够灵活**，因**冗长**与依赖管理上的若干缺陷被逐步抛弃。
  - **Gradle**：Maven 的现代替代，**主要流行于 Android 应用开发**场景。

#### 13.3.2 管理制品（Managing artifacts，p420）

- 软件制品既作为更大组件的**依赖**，也用于**直接部署**（例如到生产环境）。直接放文件系统目录可行，但**最好放在专门优化的系统里**，即 **artifact repository（制品仓库）**。
- 制品仓库常见高级特性：

| 特性 | 说明 |
|---|---|
| **Web 界面** | 简化制品搜索与管理 |
| **RBAC 与认证访问** | 对不同制品提供差异化访问：某些制品只能被特定组修改、某些只读、某些完全无权限 |
| **其它安全特性** | 如**检查已知漏洞**（呼应第 12 章安全） |
| **依赖版本管理** | 含**按可配置策略清理旧版本** |
| **镜像与层级** | 可查询互联网上的其它制品仓库来查找本地没有的依赖并**镜像**下来，避免不必要的重复下载；著名的公共仓库是 **Maven Central** |

- 两个非常著名的 Maven 制品仓库实现：**JFrog Artifactory** 与 **Sonatype Nexus**。

> [!note] 容器镜像与 Java 制品的关系（重要观点）
> 容器技术常被视为 Java 制品的**扩展而非替代**：容器镜像包含**完整的应用组件**（含 OS 级依赖、JVM 与其它中间件）；而且**容器镜像不可变、可唯一标识**（用版本与签名），因此**与 Java 制品非常相似，并带来类似的管理需求**。
> → 制品仓库的思路可以扩展到**容器仓库**；并非巧合，**Artifactory 与 Nexus 都有用于处理容器的扩展**；流行的在线容器仓库包括 **Docker Hub 与 Quay.io**。

#### 13.3.3 完成部署（Completing the deployment，p421）

目标是**把制品安装到正确的位置、执行一些配置、并运行软件**；具体步骤随技术差异很大：

| 技术环境 | 部署动作 |
|---|---|
| **传统 Java（应用服务器，如 WildFly，见第 7 章）** | 各应用服务器有定制方式；常见是**把应用制品拷到特定文件夹**，或**调用命令行工具触发部署流程**；还可能需要配置数据库连接等（改配置文件或下发命令） |
| **fat `.jar`（Spring Boot / Quarkus），非容器化** | 通常只是**把 fat jar 拷到指定位置并用一条命令运行**；可用 shell 脚本串起其它步骤（清理旧版本、修改配置文件） |
| **容器化环境** | 基本就是**拷贝容器**（Kubernetes 与 Docker 通常被配置为可访问远程容器仓库）并执行若干命令让它跑起来；**在 Kubernetes 里几乎全部通过 `kubectl` 完成** |

> [!tip] 为什么需要统一编排
> 若还要配置外部系统（数据库、IaaS/PaaS 系统等），**最好用统一的方式编排这些步骤** —— 这正是 **CI/CD** 的特征之一。

### 13.4 持续集成 / 持续交付（与持续部署）（CI/CD，p422）

- **定义**：把前面看到的大多数步骤（有时更多）**自动化**，从而**拉直流程并获得全局视图**。由于包含许多**基本顺序执行**的步骤，提供该能力的工具常被称为 **pipeline（流水线）**。
- **典型 CI 步骤**（顺序执行）：
  1. **构建代码**。
  2. **测试** —— 通常**只限于静态代码检查、单元测试、以及有限的集成测试**；因为**此时尚未部署，端到端测试无法在这一阶段进行**。
- **CD 的进一步步骤**（同样顺序执行）：
  1. 仓库中**软件制品的版本化**。
  2. **从仓库把制品部署到测试环境**（含所有必要配置）；可以在 **ephemeral 环境**中做。
  3. 在这些环境中执行**端到端测试**。
  4. **部署到其它非生产环境**，用于 **UAT 和/或性能测试**。

> [!info] 建议复习原书图表：第 423 页 - 图 13.5（A sample pipeline）
> 简化流水线示例；核心结论是**并非所有步骤都串行**——`Automated tests` 与 `Artifact archiving` 可**并行**，且 **Staging Deployment 与 Prod Deployment 之间可以插入 UAT 与人工审批**这类动作。

- **CD 的进一步延伸**：包含**部署到生产环境**；可以是**完全自动化（无人工干预）**，也可以要求**发布经理人工审批**（更传统的环境）。
- **任一步失败通常意味着流水线停止、发布失败**。
- **关键区分**：部署到生产**并不一定意味着软件已发布、用户可访问**（见下一节）。

#### 13.4.1 常见 CI/CD 软件实现（p423）

- **Jenkins**：谈 CI/CD 几乎不可能不提它 —— 完整的自动化服务器，**基本就是 CI/CD 流水线的同义词**。
  - **Java 编写**，部署在 servlet 容器（通常是 **Tomcat**）中。
  - 用**领域特定语言（DSL）**定义流水线，逐步描述及所需参数。
  - 通过**插件体系**可完成很多事：**用 Maven 编译、执行 SSH 命令、跑测试套件**。
  - 能展示流水线执行结果、归档结果，并可选择性发送通知（例如构建失败时）。
  - **批评**：**单体架构**（虽然部分步骤可委派给 agent）、**资源占用高**。
- **更现代的替代**：**Jenkins X** 与 **Tekton** —— 设计理念更现代、云环境下性能更好；虽用不同语言/框架实现，但**共同点是把每个步骤实现在容器里**，从而改善**水平伸缩**与**可复用性**。
- **其它著名实现**：**Travis、GitLab**，以及较新的云方案如 **GitHub Actions**。

### 13.5 发布（Releasing，p424）

- **定位**：通常是完整 CI/CD 流水线的**最后一步**；在简单环境中可与"部署到生产"一起完成。
- **现代趋势**：**把 deployment 与 releasing 拆成两个独立步骤**，从而支持更精细（通常也更安全）的向最终用户发布方式。
- **最基本的原料**：
  1. **同一时间在生产中存在软件的不同版本**；
  2. 能按不同标准**把用户路由到每个版本**（做法是**在网络层操作，把每个请求路由到期望的目标版本**）。

| 发布技术 | 机制 | 特点 / 风险 |
|---|---|---|
| **Blue-green deployment**（p424） | 两套完整生产环境（**含数据库与其它外部系统**）都在生产里：待发布版本（称为 blue 或 green）与上一个版本（另一个颜色）。候选版本可在**真实环境**中被测试；一切正常后**网络流量被路由到新版本** | **任何时刻都可以轻松回滚**；下次发布时替换上一个版本并**交换颜色标识**。见图 13.6 |
| **Rolling releases**（p425） | 应用组件跑在**一组相同实例**（VM 或容器）上。发布时：新版本装到**新实例**上并开始导流 → 关掉一个**旧实例**（可选先 drain 掉待处理连接）→ 循环直到所有实例都跑新版本 | 与蓝绿相比差别微妙；可视为一种**减少发布停机时间的技术技巧**，但**回滚保障更少**；且**新旧实例会共存一段时间**，应用与外部系统（如数据库）都可能出问题。见图 13.7 |
| **Canary releases**（p425） | 蓝绿的变体：不整体切流，而是**渐进切流**（如先 1% 用户，再 2%……直到全部） | 发布更平滑、更易发现问题（并可选回滚）而**不影响全部客户群**。名字来自矿工用**金丝雀**探测瓦斯泄漏：让**一小部分用户先"踩雷"**，从而在影响更多用户之前停下发布。见图 13.8 |
| **A/B testing**（p426） | 技术上与蓝绿**完全相同**；关键差异是**评估两个备选版本** —— 不是"上一版 vs 下一版"，而是业务想让真实用户测试的**同一软件的两个略有差异的变体**（通常是 UI 或其它特性的小改动） | 业务目的是**衡量这些改动在真实世界的表现**。最常见例子是**在线商店**：业务想验证购买流程的改动（颜色、按钮位置、步骤数）是否提升商业表现。表现较差的变体通常被丢弃。用户分配可**随机**、**按百分比**（如各 50%），或按特定标准（**地理位置、用户年龄**）。见图 13.9 |
| **Traffic shadowing**（p427） | 新版本发布到生产，**用户继续使用旧版本，而新版本获得全部生产流量的一份副本** | 对**大版本的负载测试**非常有用；但**某些场景不适用**，必须评估具体影响 —— 例如**若会发送邮件通知，必须确保旧系统与新系统不会都发**，以免影响用户。见图 13.10 |

> [!info] 建议复习原书图表：第 424-427 页 - 图 13.6 至图 13.10
> 五张图依次展示蓝绿（双环境整切）、滚动（逐实例替换）、金丝雀（1%→100% 渐进）、A/B（两个变体按比例分配）、流量影子（新版本只收流量副本）。
> 核心结论是：**只要"多版本并存 + 网络层可路由"这两个前提成立，发布就可以从"一次性赌博"变成"可控、可回滚的渐进过程"**。

> [!note] 这些技术并不新
> 这些发布技术（尤其较简单的）**在云与微服务架构之前**就能做；但在传统环境中需要与网络管理等外部团队协调。现代架构（公有云、IaaS/PaaS）提供了大得多的灵活性：**可以即时创建新实例**，并借 **software-defined networking（SDN）** 更轻松地改变网络配置。

### 13.6 维护（Maintenance，p428）

> [!abstract] 为什么维护值得架构师关心
> 维护通常占据软件生命周期的**很大一部分**。作者经验：项目**全力活跃开发（大量新特性）约 2 年**，随后是**多年维护**（聚焦修 bug、保活，**不再发布新特性**）。
> **维护期可能比建设期更贵**；但从纯经济视角看，企业往往更容易为"**新建**应用"批预算（被视为赚钱、或与业务举措挂钩），而"维护与现代化**老**应用"被视为 **IT for IT**（无业务影响、纯成本）。

**按内容分两类**

| 类别 | 说明 |
|---|---|
| **Bug fixes** | 修复软件缺陷：可能是代码既有问题，也可能是**因外部不可预见情况**导致代码行为异常 |
| **RFE（Requests For Enhancement）** | 覆盖**原先未计划的新用例** |

**按性质分四类**（独立于上面两类）

| 类型 | 定义 |
|---|---|
| **Corrective 纠错性维护** | 作为对**已发生问题与被报告问题**的反应（经典 bug 修复） |
| **Adapting 适应性维护** | 让软件在**变化的环境**中继续正确工作（如应用需要适配**更新的 JVM 版本**，或**新浏览器发布**） |
| **Perfecting 完善性维护** | 让应用变得"更好"：**性能、资源使用、可维护性**或其它增强（如更好的用户体验）。常被忽视，因为它是**主动活动**，短期不做也不会出事；但它可能有**很大正向影响**（也能省钱，因为能预防未来问题）。不做意味着**技术债（technical debt）**增长：调优、重构、提升测试覆盖等任务越堆越多，越来越难管理、越来越贵 |
| **Preventive 预防性维护** | 与上者很相似，但围绕**修复已识别的问题（如已知 bug），在它们变成实际问题之前**。同样有被忽视的风险，处理不当也会造成技术债 |

**维护的多重影响**
1. **直接成本**：需要有人去做。
2. **对可用性的影响**：各类维护常涉及**软件发布或配置变更** → 可能影响应用可用性，**对已建立的 SLA 有负面影响**；甚至可能有**法律协议**把维护活动限定在明确的时间窗内，或只允许解决高严重性问题。
3. **间接影响**：增强与修 bug 都可能**改变应用行为**，某些情况下甚至**改变对外暴露的 API** → 迫使用户适配变更，或迫使开发者规划实现**向后兼容**。

> [!tip] 作者的结论
> 应用维护**绝不应被忽视**，而应**从项目一开始就规划（并获得资金）**，并随时间持续调整。维护不当的项目会遭遇**安全问题、客户不满**，或单纯**丧失市场吸引力** —— 这会让设计与实现阶段付出的全部努力**归零**。

### 小结与延伸阅读（p429-430）

- **Summary（p429）**：从 SCM（Git 事实标准）→ 开发模型（重点是与 CI/CD/DevOps 项目契合的 **trunk-based development**）→ **语义化版本**（从版本号读出变更预期）→ 测试阶段（**单元测试与 JUnit**，再到集成、端到端、UAT）→ 部署（编译与运行，**Apache Maven 与制品管理**）→ **CI/CD 与流水线** → 发布（部署好的软件如何交付给最终用户，**蓝绿与金丝雀**等）→ 维护（bug fix 与增强，及其对项目整体成功的关键性）。
- **Further reading（p430）**：
  - Richard E. Silverman：《Git Pocket Guide》
  - Konrad Gadzinowski：Trunk-based Development vs. Git Flow（https://www.toptal.com/software/trunk-based-development-git-flow）
  - Hardik Shah：Why Test Coverage is an Important Part of Software Testing?（https://www.simform.com/blog/test-coverage/）
  - Himanshu Sheth：Code Coverage vs Test Coverage – Which Is Better?（https://dzone.com/articles/code-coverage-vs-test-coverage-which-is-better）

> [!question] 自查（第 13 章）
> 1. Git 成为事实标准的三个特性分别是什么？`git tag` 与 `git branch` 的本质差别？
> 2. Git Flow 的五个分支各起什么作用？为什么作者说它**不适合 CI/CD**？
> 3. Trunk-based development 的分支纪律（多久合并一次）与它和 CI/CD 的关系？
> 4. `1.2.3` 破坏性变更 / 加向后兼容特性 / 只修 bug 后分别变成什么？`1.9.3` 加特性呢？RELEASE / ALPHA / RC 各指什么？
> 5. 单元测试的**局限**是什么（哪三类 bug 抓不到）？Maven 的测试目录约定有什么额外好处（protected 访问）？
> 6. JUnit 的生命周期注解（`@BeforeAll` / `@BeforeEach` / `@AfterAll` / `@AfterEach`）分别在什么时候跑？测试失败对构建的默认影响？怎么跳过？
> 7. 集成测试 vs 端到端测试的边界？端到端测试为什么**不稳定**、为什么**难定位**？
> 8. Load / Spike / Stress 三种性能测试的目标差异？压测时建议额外观测什么？
> 9. UAT 与其它测试的两个核心区别（谁主导、围绕什么设计）？UAT 与第 2 章"需求可测试"如何闭环？
> 10. mock 的局限是什么？为什么 E2E/UAT 阶段要用**接近生产**的外部系统？Testcontainers 解决什么？
> 11. 代码覆盖率如何度量（bytecode instrumentation + 哪些库）？它保证不了什么？测试覆盖率的四个视角？
> 12. Maven 的 **GAV** 三坐标是什么？制品仓库的五类高级特性？容器镜像为什么可视为 Java 制品的扩展？
> 13. CI 阶段为什么**做不了端到端测试**？CD 的四步是什么？
> 14. Jenkins 的两个主要批评是什么？Jenkins X / Tekton 的共同设计点是什么？
> 15. **蓝绿 / 滚动 / 金丝雀 / A/B / 流量影子** 五种发布技术的机制与各自风险？"部署 ≠ 发布"意味着什么？
> 16. 维护的四类（corrective / adapting / perfecting / preventive）分别是什么？哪两类不做会积累技术债？

---

---

## 第 14 章 Monitoring and Tracing Techniques（可观测性：日志 / 指标 / 健康检查 / 追踪 / APM，p432）

> [!abstract] 本章主线
> 五层可观测能力逐层叠加：**日志**（事件流 + 聚合）→ **指标 metrics**（应用暴露、外部 pull 的快照值）→ **健康检查**（live / ready / started 三种开关量，驱动自愈）→ **链路追踪 tracing**（用传播 ID 重建调用树）→ 上面三者合起来才是 **APM**；最后落到 **Service monitoring**：把**业务 KPI 与技术指标关联起来**。

> [!warning] 作者开章的态度纠正
> 作为开发者和架构师，容易**忽视应用在生产发布之后发生了什么**，以为那只是 sysadmin 与运维的事 —— **这是错误的观点**。
> 理解应用在生产中的行为，能从**代码与架构两个视角**给出大量洞察（什么在工作、什么不在）；而按第 13 章的说法，维护对项目成功至关重要，**近距离观察生产运行情况正是理解"有什么可改进"的最佳途径**。
> 再叠加第 5 章的 [[DevOps]]：**职责分离必须被打破**，开发与架构团队**同样要对服务的运营负责**。

- **本章主题**：Log management / Collecting application metrics / Defining application health checks / Application Performance Management / Service monitoring
- **目标**：不只是概览这些主题与用途，还要理解**正确的设计与实现**会对这些主题产生什么影响。
- **Technical requirements（p432）**：源码 https://github.com/PacktPublishing/Hands-On-Software-Architecture-with-Java/tree/master/Chapter14

### 14.1 日志管理（Log management，p432）

> [!note] Java 日志的历史包袱（必记时间线）
> - 最初 Java 平台**没有提供标准**；
> - 后来平台加入了标准 **JUL（Java Util Logging，1.4 版本引入）**，但此时**替代框架已经存在**：**Apache Commons Logging** 与 **Log4j**；
> - **写作时（2022）：Log4j 已被弃用，由 Log4j2 与 logback 取代**；
> - 尽管 JUL 已在平台中存在多年，**logback 与 Log4j2 等替代框架仍极为广泛**（因为特性与性能）。
>
> 但无论选哪个实现，都有一些**共同概念**。

#### 14.1.1 日志框架的公共概念（p433）

**① Levels（级别）** —— 用于在**运行时**配置日志详细程度，带有**层级**含义：**启用某个级别，则该级别及其之上的所有日志条目都会被记录**。

| 层级位置 | 级别 | 用途与运维建议 |
|---|---|---|
| INFO 之上 | **WARNING**、以及类似的 **ERROR、FATAL** | 报告**异常或不正确的行为** → **几乎总是保持启用** |
| 基准 | **INFO** | 平均详细度：记录有助于理解"正在发生什么"的基本信息；想减少日志量、或已足够熟悉应用行为时可以丢弃 |
| INFO 之下 | **DEBUG、TRACE** | 获取应用内部细节；通常**只在有限时间内开启**；也用于排查时收集数据、以及在非生产环境为开发目的收集数据 → **生产环境不鼓励开启**（会产生大量条目并可能影响性能） |

**② Appenders（输出器）** —— 定义**报告日志条目所用的技术**（各实现各不相同）。

- 常见：**CONSOLE**（控制台）、**FILE**（文件）；其它可选：输出到**数据库**、输出到**其它外部系统**（如写 socket）。
- **性能影响**：写文件可能比写控制台慢 → appender 通常提供**异步替代**，先把日志条目**缓存在内存中**再写入目标系统。
- **代价**：若应用在条目被转发到目标系统（文件或数据库）之前崩溃，**丢数据的风险上升**。

#### 14.1.2 作者给出的 8 条日志实践建议（p434-436）

1. **避免字符串拼接**（如 `"My log is " + variable + " !"`）
   - 除了难看，还有性能影响：**即使该日志因级别被禁用而根本不会输出，拼接操作依然会发生**。
   - 多数框架提供**占位符**替代：`"My log is {} !", variable`。
   - 较新的 Java 版本会在**编译期**自动把字符串拼接替换为更高效的替代（如 `StringBuilder`）来缓解，但**仍建议避免**。
2. **按内容类型区分日志目的地**（几乎所有框架都允许多个 appender）
   - **业务信息**（应用从业务视角表现如何：用户信息、使用的产品）→ 写入**特定数据库表**（之后可聚合与出报表）。
   - **技术信息**（用于排查或检查应用健康）→ 写入**文件**，便于 SysOps 快速访问。
   - 也可以**按日志级别**分（INFO 走某个 appender，其它级别走别的）。
   - **差异化服务质量（QoS）**：业务日志可走**异步** appender（应用出问题时丢一点数据可接受）；**技术日志必须走同步 appender**（要排查故障时不能承受丢失）。
3. **Log rotation（日志轮转）是必备项，但仍常被遗忘**（尤其老应用）
   - 可用日志框架本身或外部脚本/工具实现；主要针对 **file appender**，定义日志如何**归档**（重命名、移动、可选压缩）。
   - 作用：让当前日志**足够小**（便于阅读与搜索）、便于按历史日期查找、**节省磁盘空间**。
   - 避免"因轮转策略配置不当而**填满磁盘**"——这类问题常常要 SysOps 来收拾。
4. **每条消息都应提供有意义的信息**（p435）
   - 别假设读日志的人有足够上下文 —— 日志很可能被**不了解该应用的人（如一线支持人员）在紧急场景（生产排查）**中读到。
   - 拿不准时**尽量清晰**（不一定冗长，但要保证像样的信息量）。
5. **日志级别应被标准化定义**（p435）
   - 尤其在由**许多微服务/应用**构成的大项目里，应该**良好地文档化**：什么该记为 INFO、什么更高、什么更低 → 各模块**统一设置**，从而**预期得到同类信息**。
6. **日志格式同理**（p435）
   - 几乎所有日志库都支持定义 **pattern**：除消息本身外还要写入哪些信息（**日期、时间、日志级别**等）。
   - **格式最好在所有组件之间统一**，便于阅读、也便于用工具（甚至最基础的 `grep`）解析。
   - **强烈建议**：配置日志库输出**产生该日志的类**的信息 —— 计算上通常略贵（往往可忽略），但**绝对值得**。
7. **尽早与安全/法务顾问讨论**（p435-436）
   - 明确哪些信息**可以、必须、不应该**出现在日志里。
   - 有些信息（**个人信息、信用卡数据**）可能**被禁止**出现在日志中（或需要**匿名化**）；有些信息（**审计信息**）则**被法律要求必须记录**。
8. **日志存储与归档的法律要求**（p436）
   - 承接上一点：多数应用有法律（或其它）要求 —— 可能需要**保存很多年，有时要求不可变方式**存储 → 因此需要日志轮转，以及**专门的软硬件**。

#### 14.1.3 日志聚合（Log aggregation，p436）

- **理论基础**：第 9 章十二要素应用讲过 —— **日志可被视为事件流**，应由支撑平台**捕获、存储，并让其在跨应用之间可用、可搜索**（当时提到 **Fluentd** 是常见方案）。这正是日志聚合要做的事。

| 组成 | 作用 | 常见选型 |
|---|---|---|
| **采集 agent** | 从控制台（或文件）以**事件流**形式收集日志 | **Fluentd**（常见选择，但有已知局限：**性能**问题，以及**边界情况下可能丢日志**）；替代：**Filebeat、collectd** |
| **持久化** | 存储、索引、检索日志条目 | **Elasticsearch**（实际上就是该领域的标准） |
| **前端** | 浏览与监控日志条目 | **Kibana、Grafana** |

> [!info] 建议复习原书图表：第 436 页 - 图 14.1（Kibana UI home）
> Kibana 主界面截图；核心结论是**日志在被集中存储与索引之后，才真正具备"跨应用可搜索"的能力**——这也正是 12-factor 把日志当事件流外抛的原因。

> [!tip] 云原生下的定位
> **日志聚合在云原生架构中应被视为"必备（must）"** —— 重度分布式的微服务应用意味着出问题时需要监控与排查的系统非常多；有了日志聚合策略，就有了**集中访问日志的方式**，一切都会容易一些。

### 14.2 采集应用指标（Collecting application metrics，p437）

- **Metrics（也称 telemetry 遥测）**：给源码**埋点（instrument）**，以提供**实时洞察**。

| 对比维度 | 日志 Log | 指标 Metric |
|---|---|---|
| 数据流向 | 信息**被推送**到文件 / 控制台 / 其它 appender | 值是**由应用暴露**的，由关心它的一方**来拉取（pull）** |
| 内容形态 | **顺序记录**的"正在发生什么" | **那一瞬间**应用行为的**快照**，汇总为若干众所周知的值（**线程数、已分配内存**等） |
| 自定义 | — | 可定义**自定义指标**（对本用例有意义的数字，如**支付笔数、交易数**） |

- **Java 生态**：**Micrometer**（开源 **façade** 实现）；商业方案 **New Relic、Datadog**；作者认为**最有意思的成果之一是 MicroProfile 标准中的那一部分**（第 7 章讲 Quarkus 时介绍过 MicroProfile）。

**MicroProfile Metrics 示例（原书 p437-438）**

```java
@GET
@Path("/hello")
@Produces(MediaType.TEXT_PLAIN)
@Counted(name = "callsNumber", description = "How many calls received.")
@Timed(name = "callsTimer", description = "Time for each call",
       unit = MetricUnits.MILLISECONDS)
public String hello() throws InterruptedException {
    int rand = (int)(Math.random() * 30);
    Thread.sleep(rand * 100);
    return "Hello RESTEasy";
}
```

通过 REST 查询暴露出来的指标值（OpenMetrics / Prometheus 文本格式）：

```
# HELP application_it_test_MetricsTest_callsNumber_total How many calls received.
# TYPE application_it_test_MetricsTest_callsNumber_total counter
application_it_test_MetricsTest_callsNumber_total 4.0
...
# HELP application_it_test_MetricsTest_callsTimer_seconds Time for each call
# TYPE application_it_test_MetricsTest_callsTimer_seconds summary
application_it_test_MetricsTest_callsTimer_seconds_count 4.0
...
```

> [!note] 要点
> - `@Counted` → **counter**；`@Timed` → **summary**（含 count）。
> - **最小值 / 最大值 / 平均值**等其它指标**由框架自动计算**（原书输出中省略）。

**指标端点（MicroProfile 规范定义）**

| 端点 | 含义 |
|---|---|
| **`/metrics/application`** | 应用自定义指标（**Quarkus 中为 `/q/metrics/application`**） |
| **`/metrics/vendor`** | 厂商专有指标 |
| **`/metrics/base`** | 有意义的**预定义子集** |
| **`/metrics`** | 全部可用指标 |

base 指标示例（原书 p438-439）：

```
# HELP base_memory_usedHeap_bytes Displays the amount of used heap memory in bytes.
# TYPE base_memory_usedHeap_bytes gauge
base_memory_usedHeap_bytes 9.4322688E7
# HELP base_thread_count Displays the current number of live threads including both daemon and non-daemon threads
# TYPE base_thread_count gauge
base_thread_count 33.0
```

**谁来收集**：**Prometheus**（**CNCF** 项目）
- 能从各种系统收集指标（包括 **OpenMetrics 兼容**的端点，类似上面示例暴露的端点）；
- 把指标存进 **TSDB（Time Series Database）** —— 一种**为按时间尺度存储事件而优化**的数据库；
- 提供**查询指标与告警**能力；自带图形界面，并与 **Grafana** 集成。

### 14.3 定义应用健康检查（Defining application health checks，p439）

- **定位**：是**指标收集的一个特例** —— 不暴露用于评估性能趋势的数值，而是提供**简单的开/关（on/off）信息**：应用健康与否。
- **为什么重要**：在**云与 PaaS 环境（如 [[Kubernetes]]）**中尤其有用，因为它可以支撑**自愈（self-healing，例如重启）**。

**OpenMetrics 当前定义三种健康检查（概念源自 Kubernetes）**

| 检查 | Kubernetes 用它做什么 |
|---|---|
| **live（liveness）** | 知道应用是否 **up and running**，**不健康就重启它** |
| **ready（readiness）** | 知道应用**是否准备好接收请求**，并据此**把连接转发给它** |
| **started（startup）** | 标识**启动阶段是否成功完成** |

> [!warning] ready 与 started 的细微差别（易混）
> 两者非常相似，但 **started 关乎应用的首次启动**（可能很慢），而 **ready 可能涉及"暂时无法处理请求"**（例如流量峰值或其它临时性变慢）。

**Quarkus 实现（smallrye-health 扩展）**
- 探针默认暴露在 **`/q/health/live`、`/q/health/ready`、`/q/health/started`**，结果格式为 **JSON**。
- 用注解实现：

```java
@Liveness
public class MyLiveHealthCheck implements HealthCheck {
    @Override
    public HealthCheckResponse call() {
        // do some checks
        return HealthCheckResponse.up("Everything works");
    }
}

@Readiness
public class MyReadyHealthCheck implements HealthCheck {
    @Override
    public HealthCheckResponse call() {
        // do some checks
        return HealthCheckResponse.up("Ready to take calls");
    }
}

@Startup
public class MyStartedHealthCheck implements HealthCheck {
    @Override
    public HealthCheckResponse call() {
        // do some checks
        return HealthCheckResponse.up("Startup completed");
    }
}
```

- **API 非常简单**；提供这些功能的对象**默认是单例**。
- 真实应用里可以做更复杂的检查，例如**测试数据库连接**。
- 检测到失败时可以用 **`down()`** 方法返回否定响应。
- 其它有用特性：**多个检查可串联**（**只有每个检查都 up，累积答案才是 up**）、以及**能在响应中附带 metadata**。

### 14.4 实现 OpenTracing（p441）

> [!abstract] 为什么必须有 tracing
> 当你有**很长的调用链**（例如一个微服务调用其它微服务，再调下去……）时 —— 也就是**通过调用大量内部或外部服务来组合出一个答案** —— tracing 就是关键的监控技术。

- **典型场景**：一次调用进入应用（来自 REST web service 或 Web UI 上的某个操作，后者又转成一次或多次 REST 调用）→ 由**许多不同的微服务**共同服务 → 最终被组装成一个唯一答案。
- **痛点**：你可能**丢失对"到底发生了什么"的追踪**；很难把**入口调用与每一个具体的子调用关联起来** —— 这在排查问题、甚至只是理解正在发生什么上，都是个大麻烦。
- **Tracing 的做法**：**在每个子系统中传播一个标识符（identifier code）**，以此识别每个请求走过的路径 → 帮助**记录并重建实现该用例的调用树**，既用于排查，也用于其它目的（例如**审计日志**）。
- **OpenTracing**：是一个标准，属于 **CNCF** 家族；在 Quarkus 中由 SmallRye 项目的 **smallrye-opentracing** 库提供。
- **额外能力**：OpenTracing 还支持**计算每个子调用所花费的时间**。

**示例（原书 p442-443）**

```java
@Path("/trace")
public class TracingTest {
    @Inject
    NameGuessService service;

    @GET
    @Produces(MediaType.TEXT_PLAIN)
    public String hello() {
        String name = service.guess();
        return "Hello " + name;
    }
}
```

> [!note] 关键观察
> 这个 REST 端点里**没有任何与 tracing 相关的特定代码** —— **REST 端点的 tracing 基本由框架自动提供**，只要项目里有 **smallrye-opentracing** 扩展就够了。

```java
@ApplicationScoped
@Traced
public class NameGuessService {
    public String guess() {
        Random random = new Random();
        String[] names = {"Giuseppe", "Stefano", "Filippo", "Luca", "Antonello"};
        return names[random.nextInt(names.length)];
    }
}
```

- 唯一值得注意的是方法上的 **`@Traced`** 注解 —— **框架需要被显式告知该方法是否必须被追踪**。

**用 Jaeger 落地（p443-444）**
- 最常见也最有用的用法是配一台 **Jaeger** 服务器：它暴露若干服务，用来**收集并图形化展示**应用中正在发生什么。
- 基本概念是 **span（跨度）= 一次端到端的方法调用**；本例中一个 span 是 REST 调用，另一个 span 是被注入服务的子调用。
- 本地快速起 Jaeger（装了容器引擎如 Docker 的笔记本）：

```bash
sudo docker run -p 5775:5775/udp -p 6831:6831/udp -p 6832:6832/udp \
  -p 5778:5778 -p 16686:16686 -p 14268:14268 jaegertracing/all-in-one:latest
```

- 运行应用并挂到 Jaeger：

```bash
./mvnw compile quarkus:dev -Djvm.args="-DJAEGER_SERVICE_NAME=testservice \
  -DJAEGER_SAMPLER_TYPE=const -DJAEGER_SAMPLER_PARAM=1"
```

  - 这些参数以命令行参数形式给出，**也可以放在 properties 文件中**；这里指定了**服务名**与**采样方式**（测试用默认参数即可）。
- 访问若干次 `http://127.0.0.1:8080/trace` 产生流量，然后打开 Jaeger UI（默认 `http://localhost:16686/`）。

> [!warning] 原文不一致（如实标注，未代为统一）
> 启动参数里写的是 `-DJAEGER_SERVICE_NAME=testservice`，但正文描述 UI 操作步骤时说要"**select the test-opentracing service**"。**两者服务名不一致**，推测为示例工程名与运行参数未同步。原书如此，此处保留原文矛盾。

> [!info] 建议复习原书图表：第 444 页 - 图 14.2（Jaeger UI home）与图 14.3（Jaeger UI spans）
> 图 14.2 显示每次调用及其**总体响应时间**（示例中为几毫秒）；图 14.3 点开一次调用后显示**两个 span** —— 主 span 是 REST 调用，更小的 span 是被注入服务的子调用。
> 核心结论：**tracing 的价值不在"看到一次调用"，而在"看到调用树 + 每个子调用的耗时"**，从而把微服务场景下的排障从"猜"变成"看"。
> 示例只有一个微服务、两个方法，但同一概念可以轻松扩展到**多个互相调用的微服务**。

### 14.5 应用性能管理 APM（p445）

- **关系**：**tracing 与 metrics 属于更大的概念 APM（Application Performance Management）**。
- **特点**：APM 是在生产中运行应用的一个**宽泛且非常重要**的方面；涉及很多不同技术；围绕日志聚合、指标收集、整体监控等常有**未知/模糊地带**；每个厂商或监控技术栈对「APM 是什么」的理解与实现都**略有不同**。
- **从目标出发理解 APM**：目标是
  1. **洞察一组应用的表现如何**；
  2. 理解**底层参数（内存使用、数据库指标等）对最终用户体验（UI 响应性、响应时间等）有什么影响**。
- 要实现这样宽泛有用的目标，往往需要**堆叠许多不同的工具与框架**：

| 输入 | 提供什么 |
|---|---|
| **日志** | 理解应用在做什么 |
| **指标** | 理解资源消耗，并收集其它 KPI（如调用次数） |
| **健康检查** | 快速看到哪个服务是 up 的 |
| **tracing** | 理解每个具体调用是如何执行的（含所有子调用） |
| **JVM 参数** | 内存、CPU 消耗等有用参数 |
| **Java agents** | 对**未被原生埋点的代码**（如没有用上述框架提供指标的老代码），可用**更侵入的方式**采集 —— Java agent 是作用于 JVM 的底层配置，用来理解代码中的每个方法**何时、如何**被调用 |

- 因此，除开源标准与工具外，也涌现出**商业方案**（**Dynatrace、Datadog、Splunk**），提供**开箱即用**的技术栈。

> [!warning] APM 的三个坑（p446，必记）
> 1. **可能影响性能**：多数方案已被设计为用**异步、非阻塞**技术把影响降到最低；但尤其使用 **Java agents** 这类较老方式时，**影响可能很显著**。而且**APM 往往正是在应用变慢时才最有需要** → APM 必须尽可能轻量，**避免给已经满载的系统再加压力**。
> 2. **需要不小的维护成本**：数据量可能**非常巨大** —— 每笔交易产生一堆指标（耗时、错误码、消耗资源）+ 若干行日志 + tracing 信息；再乘以成百上千笔交易，会变得难以维护。而且每类信息（日志、指标、检查）由**不同的技术栈**管理 → 最终可能要用**不同的服务器、存储与配置**。
> 3. **收集到的信息可能难以关联**：出问题时，你想弄清"某笔具体交易是否导致了问题、系统当时表现如何"。tracing 让交易与每个子调用/子系统易于关联，但**把 tracing 信息与日志、指标、健康检查关联起来仍然麻烦**；而且比较不同类型的数据（**时间跨度 vs KPI vs 消息**）很难，尤其在 UI 层面。

> [!tip] 最后的关键
> **把平台信息与它所实现的相关功能关联起来，是至关重要的**（这正是下一节的主题）。

### 14.6 服务监控（Service monitoring，p446）

- **核心问题是「监控什么」**：
  - 一方面，尽可能多地收集指标与 KPI 很重要（可能揭示有趣趋势，且在意外发生时非常有用）；
  - 另一方面，**业务用户主要关心另一类指标与信息**：每秒（/每小时/每天）交易数、**流经平台的资金量**、**并发用户数**等。

| KPI 类别 | 内容 | 用途 |
|---|---|---|
| **Technical information 技术信息** | **已用内存、线程数、连接数**等 | 用于**容量规划与伸缩（sizing and scaling）**，预测系统是否会表现良好、或是否需要干预 |
| **Business information 业务信息** | 取决于应用领域，通常包括**平均交易时间、并发用户数、新用户数**等 | 业务视角的价值 |

- **技术上可以用同一套框架**（尤其指标收集框架）**同时采集技术与业务信息**。
- **但非常重要（且不容易做到）的是：把一类指标与另一类关联起来。**

> [!tip] 落地做法：维护一张"映射地图"
> 可以是一张地图，甚至**一份简单的网页文档**即可 —— 记录**每个功能 hosted 在哪里**，以及**特定业务信息如何与一组技术信息关联**。
>
> **例子**：若有一个关于某个功能**交易时间**的业务 KPI，就要搞清楚**哪些服务器提供该功能**、**具体是哪一组微服务/应用实现了它**。
> 这样就能把**业务指标（交易时间）**关联到一组**技术指标**（这些 JVM 的已用内存、已用线程；运行这些 JVM 的服务器上的 CPU 消耗等）。
> 进而可以把该功能**性能上的变化**（交易变慢）关联到**一个特定的技术信息子集**（比如某台服务器 CPU 使用率上升）→ 有助于排查并**快速修复生产问题**（如对受影响系统扩容）。

- **业务指标的额外价值**：对某些用户本身就很有价值 —— 可用于**预测平台的经济表现、预期增长**等参数；因此常见做法是把它们存到**专门的数据存储**（如 **big data 或 data lakes**），与其它信息关联后做进一步分析研究。

### 小结与延伸阅读（p448）

- **Summary（p448）**：回顾 Java 日志的一些基本概念，以及为什么**日志聚合在微服务与云原生应用中是件好事**；然后是**指标与健康检查**，以及应用如何实时提供模块性能与健康数据；接着是 **tracing**（对排查与管理分布式应用极其重要）；再是 **APM**（把指标、健康检查、日志等信息整合起来形成应用洞察的全景）；最后是 **service monitoring**（把业务信息与背后的技术 KPI 关联起来，以支撑排障并从数据中挖掘更多洞察）。
- **Further reading（p448）**：
  - Hanif Jetha：How To Set Up an Elasticsearch, Fluentd and Kibana (EFK) Logging Stack on Kubernetes（DigitalOcean 社区教程）
  - Himanshu Shukla：#Microservices : Observability Patterns（Medium）
  - MicroProfile Metrics（https://download.eclipse.org/microprofile/microprofile-metrics-2.3/microprofile-metrics-spec-2.3.html）
  - The OpenTracing project（https://opentracing.io/）

> [!question] 自查（第 14 章）
> 1. Java 日志的时间线：JUL 何时进平台？Log4j 现在是什么状态？为什么 logback/Log4j2 仍广泛？
> 2. 日志级别的**层级**含义是什么？哪些级别几乎总是启用、哪些在生产不鼓励、为什么？
> 3. appender 的异步替代**换来什么、牺牲什么**？
> 4. 为什么**避免字符串拼接**写日志（即使日志被禁用）？占位符写法长什么样？
> 5. 业务日志与技术日志在 appender 选择上应有什么 QoS 差异？
> 6. 日志聚合三件套各是什么？Fluentd 的已知局限？为什么云原生下它是 must？
> 7. **日志 vs 指标**的三点区别（推送/拉取、顺序 vs 快照、自定义）？
> 8. MicroProfile 的四个 metrics 端点分别是什么（Quarkus 前缀是什么）？`@Counted` / `@Timed` 各产生什么类型？
> 9. Prometheus 把指标存在什么里？TSDB 是什么？
> 10. 三种健康检查（live / ready / started）各自驱动 K8s 做什么？**ready 与 started 的差别**？
> 11. 为什么 REST 端点里的 tracing "不需要写代码"？`@Traced` 是干什么用的？span 是什么？
> 12. APM 的目标是什么？它整合哪四类信息？对未埋点的老代码用什么方式采集？
> 13. APM 的**三个坑**分别是什么？
> 14. 技术 KPI 与业务 KPI 各举三例？为什么必须做二者的映射？

---

## 第 15 章 What's New in Java?（Java 版本与 Java 17 新特性，p450）

> [!abstract] 本章主线
> 全书收尾：先讲清 **Java 的版本号与发布节奏**（1.x → Java 5+；JRE/JDK 合并；6 个月一个大版本；LTS 约每 2-3 年），再讲 **厂商生态**（OpenJDK 是参考实现与各发行版谱系），最后是 **Java 17（LTS，2021 年 9 月发布）** 的新特性清单：**sealed classes、switch 模式匹配（预览）、强封装 JDK 内部**，以及 macOS/AArch64、伪随机数生成器、外部函数与内存 API、反序列化过滤器、applet 与 security manager 弃用、Vector API。

### 15.1 Java 版本体系（Java versioning，p450）

| 维度 | 演变 |
|---|---|
| **版本号 scheme** | 早期用 **1.x**，**1.3** 基本是第一个被广泛使用的版本；**自 1.5 起丢弃 1.x 前缀** → Java 5、6…… |
| **平台命名** | 最早叫 **JDK**（Java Development Kit）；**1.2 到 5** 期间叫 **J2SE**（Java 2 Standard Edition）；**自 Java 6** 起称 **Java SE**（Java Standard Edition） |
| **JRE / JDK** | **直到 Java 8**，平台有**两个**发行版：**JRE**（JDK 的精简版，**缺少 javac 编译器等所有开发工具**）与 **JDK**；**自 Java 8 起官方只分发 JDK** |
| **发布节奏** | 老版本间隔**长且不统一，1 到 3 年**不等；**自 Java 9 起，遵循 6 个月一个大版本**的发布时间线 |
| **LTS** | 大约**每 2 或 3 年**有一个版本被视为 **LTS（Long-Term Support）** → **更长的官方支持周期（视厂商可达 10 年）**，且**会加入更多特性**；非 LTS 版本通常新特性更少、更简单 |
| **小版本** | 每个大版本（LTS 与非 LTS）还会带一系列**小版本**，发布**补丁、bug 修复与安全修复** |

> [!info] 建议复习原书图表：第 451 页 - 图 15.1（Version support life cycle for some Java releases）
> 若干重要 Java 版本的支持生命周期图；核心结论是**LTS 与非 LTS 的支持窗口差异巨大**——选型时不要只看"版本号新不新"，而要看**该版本是否 LTS、还剩多久支持**。

### 15.2 厂商生态（Vendor ecosystem，p451）

- **出身**：Java 由（**现已不存在的 Sun Microsystems**）发布；最初被设计为一种**面向客户端**的语言，以及后来被称为 **IoT（物联网）**的场景。
  - **讽刺之处**：如今 Java 在这些场景**很少被使用**，反而**大量用于服务端企业应用** —— 这很可能不是设计 Java 时首先想到的用例。
- **开源与归属**：**2006 年 Sun 以 GPL 许可把 Java 技术开源**；Sun 后来倒闭，**2010 年被 Oracle 收购**；此后 Java 生态**主要由 Oracle 治理**。
- **TCK（Technology Compatibility Kit）**：用于**测试某个 Java 发行版与特定版本中所含规范的兼容性**的测试套件；**Java 发布使用它来做认证**。
- **OpenJDK**：是最重要的项目 —— 是**许多广泛使用的 JDK 实现的源码主仓库**（**包括 Oracle Java 发行版**）；Oracle 在 OpenJDK 社区内主导 Java 的开源开发；**OpenJDK 本质上就是 Java 技术的参考实现**。
- **Oracle 的两条产品线**：**Oracle OpenJDK**（**免费、无商业支持**）与 **Oracle JDK**（**付费订阅下的商业支持**）。

#### 15.2.1 OpenJDK 发行版谱系（p452）

所有发行版都**从 OpenJDK 开源代码库出发**构建，彼此差异很小：

| 发行版 | 特点 |
|---|---|
| **AdoptOpenJDK** | **多厂商项目**，分发 **vanilla（原味）OpenJDK** 构建（https://adoptopenjdk.net） |
| **Red Hat** build | 支持 **RHEL**，并带一些附加组件，如 **Shenandoah GC** 实现 |
| **Azul Technology** | 商业支持实现，含**一些专有 GC 特性** |
| **AWS Corretto** | 为**在 AWS 云基础设施上运行**而设计的 OpenJDK 构建 |
| **IBM OpenJ9** | 最初为**大型机（mainframe）技术**开发，现已在 OpenJDK 伞下可用于**其它架构** |
| **GraalVM** | 构建在 OpenJDK 之上的有趣概念（**第 7 章讲 Quarkus 原生编译时已见过其部分特性**）；源自 **Oracle Labs** 的经验，带来很多不同且有趣的东西：包括**原生编译模块**，以及 **polyglot（多语言）模块**（可运行 **Python、JavaScript、Ruby** 等代码） |

> [!tip] 选型建议
> 除非你在找某个非常特定的特性，发行版的选择**主要取决于具体情形**（如**既有支持合同、商业定价**）。**没有特定需求时，AdoptOpenJDK 通常是个好的起点**。

- **Snyk《JVM Ecosystem Report 2021》**（https://snyk.io/jvm-ecosystem-report-2021）的两个数据点：
  - **AdoptOpenJDK 构建最受欢迎，约 44%**，其次是 Oracle 发行版的各种版本（商业与非商业）。
  - **Java 11 的采用率在增长，正在从 Java 8 迁移**；Java 17 的采用会如何增长有待观察（写作时）。

### 15.3 Java 17 有什么新东西（p453）

> [!note] Java 17 的基本事实
> **Java 17 是一个 LTS 版本** —— 视厂商不同将获得 **5 年以上（某些情况可达 10 年）** 的支持；**2021 年 9 月发布**。

#### 15.3.1 密封类（Sealed classes，p453）

- **历史**：**Java 15 引入**，**Java 17 正式支持（officially supported）**。
- **作用**：提供一种**声明式**方式定义类与接口，同时**限制哪些对象可以继承它 / 实现它**。
- **价值**：在定义 **API** 等特定场景特别有用 —— 可以在**设计期**就控制 API 使用的某些方面。

```java
public sealed class Payment permits Instant, Wire, CreditCard { … }

public sealed interface Payment permits Instant, Wire, CreditCard { … }
```

- 上例中只有 **Instant、Wire、CreditCard** 可以扩展/实现 `Payment`；这里假设它们与 `Payment` **在同一包**中，也可以**显式声明完整包名**放到别处。
- **接口语法完全相同**。
- **编译期保障**：若执行了不被允许的操作（如用**未声明的类型**去继承该类），**会抛出编译期错误** → 让代码**更稳定、更可测试**。

#### 15.3.2 switch 语句的模式匹配（Pattern matching for switch statements，p454）

> [!warning] 这是**预览特性（preview feature）**
> 必须通过**给 JVM 传命令行参数**来启用，且**未被正式完全支持**（具体支持边界由各厂商定义）。潜在用例很多，更多会在后续版本中被 refine 与 finalize。

**三个主要用例**

**① Type checking（类型检查）** —— switch 可以像 `instanceof` 运算符那样**按类型**判断：

```java
switch (o) {
    case Instant i    -> System.out.println("It is an instant payment");
    case Wire w       -> System.out.println("It is a wire transfer");
    case CreditCard c -> System.out.println("It is a credit card transaction");
    default           -> System.out.println("It is another kind of payment");
};
```

**② Null safety（空安全）** —— 以前的实现中，若被求值的对象为 `null`，switch 表达式会抛 **`NullPointerException`**；有了这个新特性，**可以显式检查 null 分支**：

```java
switch (s) {
    case "USD", "EUR" -> System.out.println("Supported currencies");
    case null         -> System.out.println("The String is null");
    default           -> System.out.println("Unsupported currencies");
}
```

**③ Refining patterns（精炼模式）** —— 可以用语法在**一个 switch 分支里表达多于一个条件**：

```java
switch (o) {
    case Instant i && i.getAmount() > 100 -> System.out.println("It is an high value instant payment");
    case Instant i -> System.out.println("It is a generic instant payment");
    case Wire w    -> System.out.println("It is a wire transfer");
    …
}
```

- 这是个不错的特性，让代码**紧凑且可读**。

#### 15.3.3 强封装 JDK 内部（Strongly encapsulating JDK internals，p455）

- **自 Java 9 起**，逐步推进**限制访问 JDK 内部（internals）**，意在**打消直接使用 `sun.*`、`com.sun.*`、`jdk.*` 等包中类**的念头。
- **两个目标**：① **减少对特定 JVM 版本的耦合**（从而让 JVM 开发者可以自由演进这些类，**必要时甚至引入破坏性变更**）；② **增强安全性**。
- **JDK 的配套做法**：逐步提供**替代方案**。
- **参数演变**：
  - **自 Java 9 起到 Java 16**：使用这些内部类与方法的源码在编译时**必须传入 `--illegal-access` 参数**，可配置为 **permit / deny / warn**（warn 会打印带使用细节的警告）。
  - **Java 17 中该参数不再可用**；改为可以使用 **`--add-open`** 参数，用来**声明允许使用的特定包**。
- **趋势判断**：普遍认为**即便 `--add-open` 这种可能性也会在未来版本中被逐步禁止**，最终**完全禁止**在自定义代码中显式使用 JDK 内部。

#### 15.3.4 Java 17 的其它变更（p455-456）

| 变更 | 说明 |
|---|---|
| **支持 macOS/AArch64** | 允许在运行 **M1 芯片**的 Mac 机器上**编译与执行** Java 代码 |
| **Enhanced pseudo-random number generators** | 对伪随机数生成工具做**部分重构**：包括**删除重复代码**，以及**不同算法的可插拔性** |
| **Foreign function and memory API** | **孵化中**的特性集（尚不稳定、会继续演进），旨在**简化并保护**对 **JVM 之外**资源（代码与数据）的访问 —— 访问不由 JVM 管理的内存位置、调用不在 JVM 中实现的方法；以前必须用 **JNI（Java Native Interfaces）**类，通常被认为**更不安全、更复杂** |
| **Context-specific deserialization filters** | 若干版本前开始的一项工作的延续：为**代码反序列化定义校验**。序列化/反序列化**通常被视为潜在安全问题**（精心构造的 payload 可执行任意不安全操作）；该特性允许定义过滤器，在反序列化操作中**预校验允许的代码类型** |
| **Applet API 弃用（for removal）** | Applet 已很久不用（性能与安全等原因），且**现代浏览器基本都不再支持** → 被弃用并将**从 JDK 中完全移除** |
| **Security manager 弃用（for removal）** | 主要配合 applet 使用，**Java 1.0 发布**；因**复杂性与性能问题**，加上 applet 不再常用而被逐步放弃 → 现已弃用，将在后续 JDK 版本移除 |
| **Vector API** | **孵化阶段**的新 API（会继续演进），定义**向量计算**的新 API；除易用外，它被设计为**针对所支持 CPU 架构上的可用优化来编译代码**，从而在可能的情况下**提升性能** |

### 小结与延伸阅读（p457）

- **Summary（p457）**：看了 Java 平台最新版本（17）引入的一些新东西；回顾了 **Java 版本 scheme 与发布计划**；快速概览了 **Java 厂商生态**（写作时的一个演进中的快照）；**平台自身的最新功能同理**（有些特性本身很亮眼，但许多在不久的将来还会被进一步修改）。
- 作者结语：至此完成了这段「用 Java 做云原生架构」的旅程。
- **Further reading（p457）**：
  - Oracle, JDK 17 Release Notes（https://www.oracle.com/java/technologies/javase/17-relnote-issues.html）
  - Java Magazine, Mitch Wagner：Is Java SE open source software? The short answer is 'yes.'

> [!question] 自查（第 15 章）
> 1. Java 版本号从 1.x 到 Java 5 的转折在哪一版？平台名称 JDK → J2SE → Java SE 的分界版本？
> 2. **JRE 与 JDK 的区别**，以及从哪一版起官方只分发 JDK？
> 3. 自 Java 9 起的发布节奏？LTS 大约多久一个、支持期多久？
> 4. TCK 是什么？OpenJDK 与 Oracle JDK / Oracle OpenJDK 的关系？
> 5. 六个常见 OpenJDK 发行版各有什么独门特性？Snyk 报告里 AdoptOpenJDK 的占比？
> 6. Java 17 何时发布、是不是 LTS、支持多久？
> 7. sealed classes 解决什么问题？**违反 permits 时会发生什么**？
> 8. switch 模式匹配的三个用例分别是什么？为什么它是**预览特性**？
> 9. `--illegal-access` 与 `--add-open` 的演变与背后两个目标？
> 10. Foreign function and memory API 要替代什么（JNI）？反序列化过滤器防的是什么攻击？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 软件架构师的**三类角色技能**是什么？架构设计从**草图到精确建模**分哪几个层次，什么时候该停在草图、什么时候必须精确建模？
> 2. 需求的**特征与类型**如何划分？**FAB**（Feature / Advantage / Benefit）三要素各回答什么问题？按 **IEEE 830-1998 / 29148** 规范需求应含哪些字段，"可验证性"为什么是硬指标？
> 3. 四种建模表示法 **UML / ArchiMate / C4 / arc42（+ BPMN / DMN）** 各自的抽象层次与受众？**C4 四层**分别给谁看、每层回答什么问题？ArchiMate 与 UML、与 TOGAF 的差异？
> 4. **DDD / TDD / BDD** 的关注点与产出物差异？聚合、值对象、仓储、限界上下文各自解决什么？用户故事地图与 **value slicing / MVP** 解决什么痛点？
> 5. 开发模型对比：**Code and Fix / 瀑布 / 敏捷 / Lean（消除浪费-尽晚决策-尽快交付-优化整体）/ Scrum（三角色-五事件-三工件）/ DevOps** 的核心区别与适用条件？Spotify 模型与 DevSecOps/BizDevOps/NoOps 变体？
> 6. Java 常见架构模式：**六边形架构 / 多层（n-tier）/ MVC / 事件驱动与响应式** 的依赖方向差异？六边形如何做到"业务不依赖框架"？事件 / 命令 / 消息三者的区别？Actor 模型与流式、响应式各自适用场景？
> 7. 大规模采纳设计：**性能目标**怎么定？**无状态**为什么是伸缩前提？数据层与**伸缩**手段有哪些？
> 8. **Jakarta EE（原 JEE）/ WildFly** 与 **fat JAR** 两条路线的取舍？CDI / JAX-RS / WebSocket / JMS / JPA 各自的关键注解？**MicroProfile** 与 **Quarkus** 解决什么问题、关键扩展与配置方式？
> 9. 集成：**点对点 vs 集中式（SOA / ESB）**？**EIP** 中消息路由、消息转换、系统管理三类常用模式？**Apache Camel** 的角色？XML / JSON / Protobuf 与 SOAP / REST / gRPC / GraphQL 的选型标准？
> 10. 业务自动化：**业务规则 / CEP / 业务工作流**各自适用？**集成与自动化**的边界怎么画？
> 11. **云原生**的动机与 **IaaS / PaaS / SaaS / FaaS** 服务模型？**容器与 Kubernetes** 的基本对象与架构？**十二要素应用**逐条是什么、Java 传统应用迁移时哪几条最容易违反？
> 12. 云原生难题与演进：**容错模式**（MicroProfile）、**事务性**、**编排 vs 编排**？从单体**重构为微服务 / Serverless** 的顺序与风险（**5R、strangler 模式**）？miniservices 是什么？
> 13. 用户交互：**JSP / JSF / SPA（React）/ 移动（Web-Hybrid-Native）/ IVR-Chatbot-Voice** 的架构差异？SPA 相比 JSP 在**服务器角色与通信方式**上的根本改变？**Virtual DOM** 解决什么问题、JSX 默认如何防注入？**Multichannel 与 Omnichannel** 的关键区别与 **BFF** 职责？
> 14. 关系型数据库：**主键为什么本质是一种约束**？1:1 / 1:N / M:N 在 Java 类里各怎么表达？**ACID** 四条各保证什么、为什么不适合重度分布式环境？作者为什么**极力反对存储过程**？H2 与 SQLite 的定位差异？复杂查询慢的两个根因？
> 15. 键值存储与 NoSQL：**cache aside / read-through / write-behind / write-around** 谁负责同步、时机如何、write-around 用什么模式补救？**LRU / Tenure / LFU / MRU** 判据？**CAP** 在分区时为什么只能保 C 或 A，"奇数节点 + 选举 primary partition"缓解了什么？**最终一致性**意味着什么？NoSQL 四类与代表产品？文件系统的优缺点与 **S3** 的定位？**多层存储策略**下会话、图算法、批量对账文件各选什么？
> 16. 身份管理：认证**三因素**与 **strong authentication**？密码**哈希 + 盐**防的是什么（对比对称加密）？LDAP / 关系库 / 文件三种存储取舍？**RBAC vs PBAC**（JAAS、SELinux 各属哪个）？**IAM** 的三个额外能力与 Java 侧接入方式（servlet filter / agent / 反向代理）？
> 17. 安全：**SQLi / 不安全内存处理 / XSS** 的机制与三种缓解手段？防火墙与 **IPS**（Snort/Suricata）的能力差异、K8s **network policies** 本质是什么？静态代码分析与依赖版本检查？**PCI DSS / Common Criteria（ISO/IEC 15408）/ OWASP** 三者性质差异？什么是 **shift-left security**？
> 18. 弹性：**SLA / uptime** 怎么定义才不算自欺（courtesy page 问题）？**MTBF / Mean time to recovery / Mean time to repair** 的区别？集群的代价、**heartbeat**、**split-brain** 与 **quorum（半数 + 1）**、**witness**？**Hot Standby / Cold Standby / DR**？**RTO 与 RPO**？五个**物理部署层级**的防护边界与成本排序？
> 19. 软件生命周期：**Git** 的三个立身特性与七个基础命令？**Git Flow 五分支**与 **trunk-based** 的取舍？**语义化版本 x.y.z** 的递增含义与归零规则（RELEASE/ALPHA/RC）？单元测试的**局限**与 JUnit 5 注解？**集成 / E2E / 性能（Load-Spike-Stress）/ UAT** 的边界？mock 的局限与 **Testcontainers**？**代码覆盖率 vs 测试覆盖率**（四个视角）？**Maven GAV** 与制品仓库能力？**CI 为什么做不了 E2E**、CD 四步？**蓝绿 / 滚动 / 金丝雀 / A/B / 流量影子**五种发布技术与"**部署 ≠ 发布**"？维护**四类**与**技术债**？
> 20. 可观测性与 Java 17：日志**级别层级**与 **appender 异步**的取舍、日志聚合三件套？**日志 vs 指标**（推送 vs 拉取）与 MicroProfile 四个 metrics 端点、**Prometheus / TSDB**？三种**健康检查**（live / ready / started，含 ready 与 started 的差别）？**OpenTracing / span / @Traced / Jaeger**？**APM 的三个坑**与业务 KPI ↔ 技术 KPI 的映射？Java 版本体系（**1.x → Java 5、JRE/JDK 合并、6 个月节奏、LTS**）、**OpenJDK 发行版谱系**、**sealed classes**、**switch 模式匹配三用例**、**`--illegal-access` → `--add-open`**？

## 相关笔记

- **软件架构**
- **架构师**
- **SOLID**
- **设计原则**
- **领域驱动设计**
- [[TDD]]
- **BDD**
- **用户故事地图**
- **UML**
- **C4模型**
- **ArchiMate**
- **六边形架构**
- **多层架构**
- [[MVC]]
- **事件驱动架构**
- **Jakarta EE**
- **MicroProfile**
- **Quarkus**
- **WildFly**
- [[企业集成模式]]
- **消息中间件**
- [[云原生]]
- **十二要素应用**
- [[Kubernetes]]
- [[Docker]]
- [[微服务]]
- **Serverless**
- **SPA**
- [[React]]
- **BFF**
- **敏捷开发**
- **Scrum**
- [[DevOps]]
- **Omnichannel**
- **数据持久化**
- **关系型数据库**
- **ACID**
- **键值存储**
- [[缓存]]
- **NoSQL**
- **CAP定理**
- **最终一致性**
- **文件系统**
- **对象存储**
- **身份管理**
- **RBAC**
- [[OAuth]]
- **单点登录**
- **LDAP**
- **OWASP**
- **Shift-Left**
- **SLA**
- **高可用**
- **集群**
- **灾难恢复**
- **版本控制**
- **Git**
- **语义化版本**
- [[单元测试]]
- **JUnit**
- [[Maven]]
- **CI/CD**
- **Jenkins**
- **蓝绿部署**
- **金丝雀发布**
- [[可观测性]]
- **日志管理**
- **Prometheus**
- **链路追踪**
- **Java 17**
