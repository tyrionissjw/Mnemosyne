---
title: "Software Architecture for Developers"
source: "ef52f399ab43409d.txt"
author: "Simon Brown"
tags:
  - 软件架构
  - 架构可视化
  - 技术领导力
  - 复习笔记
date: 2026-09-22
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 118837
---

# Software Architecture for Developers

> [!abstract] 全局主线（extract 节选范围）
> Simon Brown 的《Software Architecture for Developers》是一本"对开发者友好的"软件架构指南，核心讲三件事：**架构角色（谁来做）、可视化建模（C4 模型）、文档化（Software Guidebook）**，并贯穿"架构与敏捷如何平衡"这一主线。
> 本笔记基于原书 **Leanpub 节选版（extract）** 语料（约 11.9 万字）提炼，覆盖 Part I–VIII、Ch 1–23 及两个附录（Financial Risk System、techtribes.je 指南书）。节选不等于全书，部分章节可能截断，已如实标注。

## 目录概览

> [!tip] 阅读顺序建议
> Part I（是什么）→ Part II（谁来做）→ Part III（设计驱动力）→ Part IV（可视化 / **C4模型**）→ Part V（文档化）→ Part VI（融入生命周期）→ Appendix（实例）。复习时按 "definition → role → drivers → visualise → document → adopt" 这条链串。

- **前言与成书动机（Preface / About the book，p ii–viii）**
- **Part I　What is software architecture?（p1）**
  - 1 What is architecture?（p2）
  - 2 Types of architecture（p4）
  - 3 What is software architecture?（p6）
  - 4 What is agile software architecture?（p9）
  - 5 Architecture vs design（p12）
  - 6 Is software architecture important?（p14）
  - 7 Questions（p16）
- **Part II　The software architecture role（p17）**
  - 8 Software development is not a relay sport（p18）
  - 9 Questions（p20）
- **Part III　Designing software（p21）**
  - 10 Architectural drivers（p22）
  - 11 Questions（p24）
- **Part IV　Visualising software（p25）**
  - 12 We have a failure to communicate（p26）
  - 13 C4: context, containers, components and classes（p29）
  - 14 Software architecture vs code（p33）
  - 15 Questions（p39）
- **Part V　Documenting software（p40）**
  - 16 The code doesn't tell the whole story（p41）
  - 17 Software documentation as a guidebook（p44）
  - 18 Questions（p49）
- **Part VI　Software architecture in the development life cycle（p50）**
  - 19 The conflict between agile and architecture - myth or reality?（p51）
  - 20 Introducing software architecture（p53）
  - 21 Questions（p58）
- **Part VII　Appendix A: Financial Risk System（p59）**
- **Part VIII　Appendix B: Software Guidebook for techtribes.je（p60）**
  - 22 Introduction（p61）
  - 23 Context（p62）

## 前言与成书动机（Preface / About the book，原书页码 ii–viii）

> [!abstract] 本部分主线
> 前言是全书立场声明：**软件架构名声很坏**（象牙塔、PPT 里一个写着 ESB 的大方框、200 页 Word 文档），但问题出在**做法**而不是学科本身；同时“**敏捷**”被大量团队误读成“不用做任何前置设计”。三个必记住的点：① 架构角色在**最敏捷的团队里依然存在**；② 很多组织把 software architecture 当成**级别（rank）而非角色（role）**；③ 作者的立场是 **happy mid-point**（反对 BDUF，也反对零前置思考）。

### Preface：Software architecture has a bad reputation（p ii）

作者自我介绍时常得到两种反应之一：觉得酷想多了解 / 用眼神说"我想跟真正写代码的人说话，而不是一个画盒子的挥手党（box drawing hand-waver）"。

> [!note] 关键结论
> **"Software architecture plays a pivotal role in the delivery of successful software yet it's frustratingly neglected by many teams."** —— 无论由一个人承担还是团队共享，**软件架构角色在最敏捷的团队里依然存在**；"前期思考 vs 演化式思考"的比例往往反映的是**愿望（aspiration）而不是现实**。

| 业界刻板印象 | 具体表现 | 作者的定性 |
|---|---|---|
| 象牙塔架构师 | 做 **big design up front**，交付巨大 **UML** 模型或 **200 页 Microsoft Word 文档**给毫不知情的开发团队 | 把交付当成**接力赛的第二棒** |
| PPT 架构师 | 一张写着 "Enterprise Service Bus" 大方框的幻灯片，配 ROI / TCO 话术 | **这不叫 software design** |
| 组织层面的误解 | 看到离岸能省成本就把 coding 视为 **commodity（商品）**，于是把本地开发者推进"更高价值"的架构岗 | ① 加剧架构与开发的脱节；② **把人推上没准备好的角色**；③ 把 software architecture 当成 **rank（级别）而非 role（角色）** |

### Preface：Agile aspirations（p ii–iii）

今天开新项目的标配词：self-organising teams、automated acceptance testing、continuous delivery、retrospectives、Kanban boards、**emergent design**。作者认可其价值，但批评团队在赶时髦时 **throw the baby out with the bath water（把孩子连同洗澡水一起倒掉）**。

> [!warning] 易错点：作者点名的三种偷懒话术
> 1. 以 **"Non-functional requirements 听起来不酷"** 为由忽视它们 —— 作者明说这不是理由。
> 2. 用 **YAGNI / evolutionary architecture / last responsible moment** 论证"我们不需要软件架构师"。
> 3. 把 **emergent design** 当成 "foolishly hoping for the best（傻傻地指望一切会好起来）"的遮羞布；或用一句极高层级的 system metaphor 敷衍过去。
> 附作者吐槽：他也不确定 "agile architect" 到底啥意思 —— 大概是"用便利贴代替 UML、用 TDD 代替画图"？

### Preface：So you think you're an architect?（p iii）

作者区分两类"名不副实"：

| 类型 | 表现 | 作者态度 |
|---|---|---|
| **可原谅** | 自称 Enterprise Architect，实际在大企业里做 hands-on 软件架构 | 行业术语本就混乱，可以谅解 |
| **不可原谅** | 被赋予技术领导职责，却**连基本功都没覆盖** | "such irresponsible architects" |

不可原谅者的实绩（作者亲见的公开站点进 UAT 时带着）：一堆**基本安全问题**、**没有基本性能测试**、基本功能问题、**坏掉的超链接**、**完全没有文档**。

> [!warning] 金句
> **"If you're undertaking the software architecture role and you're delivering stuff like this, you're doing it wrong. This isn't software architecture, it's also foolishly hoping for the best."**

### Preface：The frustrated architect（p iii）

> [!note] 前言收尾的 5 个问题 = 全书要解决的主线
> 1. **Does agile need architecture or does architecture actually need agile?**
> 2. Have we forgotten more about good software design than we've learnt in recent years?
> 3. Is foolishly hoping for the best sufficient for the demanding software systems we're building today?
> 4. Does any of this matter if we're not fostering **the software architects of tomorrow**?
> 5. **How do we move from frustration to serenity?**
> ⇒ 第 1 题对应 Part VI 第 19 章，第 4、5 题对应 Part VI 第 20 章引入架构的实操。

> [!note] 作者的自我辩护
> **"Admittedly not all software teams are like this but what I've presented here isn't a 'straw man' either."**（我不是在树稻草人。）很多组织确实就是这么运作的，所以架构的坏名声不奇怪。

### About the book：Why did I write the book?（p iv–v）

三条动机（作者职业路径：从 developer 起步 → 设计小块系统 → 演进到软件架构角色；长期供职 IT consulting 组织）。

| # | 动机 | 要点 |
|---|---|---|
| 1 | **Software architecture needs to be more accessible** | 现有架构书多偏 research / academic；他想写"我当时那个阶段会用到的书"——**给软件开发者的软件架构书** |
| 2 | **All software projects need software architecture** | 敏捷方法**并没说不该做 up front design，却也没明确说要做** ⇒ 人们跳到错误结论；**但 big design up front 同样不是答案**。作者偏好轻量做法：**尽早在项目里放下一些 building blocks，以提高成功概率（stack the odds of success in my favour）** |
| 3 | **Lightweight software architecture practices** | 沉淀多年实践：设计过程、**识别技术风险**、沟通与文档化；已教给数千人 |

> [!tip] 全书定位一句话
> 不是要创建新开发方法，而是在**传统方法的过度前置思考**与**敏捷新手团队的零架构思考**之间找 **happy mid-point**：**"There is room for up front design and evolutionary architecture to coexist."**

**You'll learn（原文 8 条清单）**：
1. The essence of **软件架构**。
2. Why the software architecture role should include **coding, coaching and collaboration**。
3. The things that you really need to think about **before coding**。
4. How to visualise your software architecture using **simple sketches**。
5. A lightweight approach to **documenting** your software。
6. Why there is **no conflict between agile and architecture**。
7. What **"just enough" up front design** means。
8. How to identify risks with **risk-storming**。

> [!warning] 节选范围提示（重要）
> **risk-storming（风险风暴）是本 extract 未包含的内容**，属全书完整版。笔记 `### 21 Questions（p58）` 中"什么是风险／谁来识别与看护技术风险"这类题目**在节选中没有正文对应**，复习时要知道其出处在完整版，不要误以为本书讲过具体做法。

### Software architecture training：判断你是否需要这本书（p vii）

> [!note] 前提立论
> **"with agile methods encouraging collective ownership of the code, it's really important that everybody on the team understands the big picture. And in order to do this, you need to understand why you've arrived at the design that you have."**
> ⇒ **In a nutshell, everybody on the team needs to understand software architecture.**

作者列出的 10 条自述（可当自测清单，命中越多越该读）：
1. 我不确定 software architecture 是什么、跟 design 有什么区别。
2. 我不理解为什么需要 "software architecture"。
3. 经理说我是新项目的 software architect，但我不知道这意味着什么。
4. 我想参与设计软件，但不确定该学什么。
5. 拿到需求要我设计软件，不知从何下手。
6. 要对系统做大改造，不知从何下手。
7. 被要求写一份 software architecture document，不知该包含什么。
8. 不知道该找组织里的谁聊"我们怎么集成"。
9. 我懂什么是软件架构，但不知道在自己项目上怎么下手。
10. 我的项目像一团 chaos：各自为战，没有 shared vision。Help!

> [!info] 培训形式（facilitation 细节）
> 本书也有 1–2 天培训课程；只需要一间能容纳学员的房间 + 投影仪 + 白板/翻页板（whiteboards/flip chart paper）；**建议最大班型 15–20 人**（有场地则灵活）；见 http://www.codingthearchitecture.com/training/ 。内容包含 presentation + discussion + **deliberate practice**。

### 关于作者 Simon Brown（p vi）

住在 **Jersey（海峡群岛中最大的岛）**，独立顾问，专长为 software architecture、technical leadership 与 balance with agility；多次获奖的演讲者，为从**小型初创到全球蓝筹**的欧洲组织提供咨询与培训；**Coding the Architecture** 网站创始人（"a website for hands-on software architects"）；**He still codes too（他仍然写代码）**。
网站 http://www.simonbrown.je ，Twitter @simonbrown。

---

## Part I　What is software architecture?（p1）

> [!abstract] 本部分主线
> 回答"软件架构是什么"：从「架构」一词的多义性入手，区分 application / system / software / enterprise 四类架构，给出"agile 架构"的操作化定义（能响应变化），并用 Grady Booch 的论断厘清 **架构 = 高成本变更的显著设计决策**，最终论证架构的重要性。

### 1 What is architecture?（p2）

> [!note] 关键结论
> 「architecture」一词同时可作**名词**与**动词**，且无论盖楼还是写软件都成立：
> - **As a noun（结构）**：把产品分解为组件/模块 + 交互，需覆盖整体（含基础设施/横切关注点）。
> - **As a verb（过程）**：理解需求 → 建立愿景 → 做设计决策 → **沟通愿景并引入技术领导力**。

作者调研数百人后得到 40+ 个理解（模块/连接/依赖、大图、难改的东西、抽象模型、非功能需求、蓝图、骨架……）。两条共性线索即上述"名词 vs 动词"。

> [!warning] 易错点
> 不要只把架构理解为"画图/蓝图"。书中强调 **架构更是动词（沟通 + 技术领导力）**，否则容易沦为象牙塔"盒子画手"。

#### 1.1 40+ 种答案的分类归纳（p2）

作者问过数百人 "architecture 是什么意思"，得到 40+ 种答案（原文为不排序的散点列表）。为便于记忆，笔记按语义归为 6 类：

| 归类 | 原文答案摘选 |
|---|---|
| **结构 / 构件** | Modules, connections, dependencies and interfaces；Structure (components and interactions)；Building blocks；Systems, subsystems, interactions and interfaces；The relationship between the elements that make up the product |
| **大图 / 抽象** | The big picture；A conceptual model；An abstract view；Design with the bigger picture in mind；The system as a whole；The skeleton/backbone of the product |
| **变更成本** | The things that are expensive to change；The things that are difficult to change；A degree of rigidity and solidity |
| **质量 / 约束** | Satisfying non-functional requirements/quality attributes；Necessary constraints；Awareness of environmental constraints and restrictions；Foundations |
| **决策 / 治理 / 规划** | The outcome of strategic decisions；Governance；A plan；A blueprint；Guiding principles；Standards and guidelines |
| **过程 / 沟通 / 领导力** | The process to achieve a goal；A path from requirements to the end-product；Technical direction；Strategy and vision；**Technical leadership**；Ability to communicate (abstractions, language, vocabulary)；The decomposition of the problem into smaller implementable elements |

> [!question] 自测
> 合上书：**能否说出至少 10 种原文答案？** 能否把它们分别归进"结构（noun）"与"过程/领导力（verb）"两大主题？

#### 1.2 Architecture as a noun —— 关于 structure（p2）

原文定义：**"the decomposition of a product into a collection of components/modules and interactions"**，并且必须 **take into account the whole of the product**。

关键在"整体"二字 —— 它包括 **foundations（地基）与 infrastructure services（基础设施服务）**，这些用来处理横切关注点：

| 领域 | 横切关注点的具体例子 |
|---|---|
| 盖楼（物理建筑） | power / water / air conditioning（电、水、空调） |
| 软件 | security / configuration / error handling（安全、配置、错误处理） |

> [!warning] 易错点
> 名词义里的"结构"**不等于一张图纸**。忽略"基础设施层 + 横切关注点"是新手画架构图最常见的缺失，表现为一堆业务盒子悬在空中、无法上线运行。

#### 1.3 Architecture as a verb —— 关于 process / architecting（p2）

作为动词（这个过程），原文给出五步链条：

1. **Understand** what you need to build —— 必须 based upon requirements
2. **Create a vision** for building it
3. **Make the appropriate design decisions**
4. **Communicate that vision**
5. **Introduce **技术领导力**（technical leadership）** —— 让每个参与构建产品的人**理解愿景，并能以积极方式为成功做贡献**

> [!note] 关键结论：一句反复被本书引用的原文
> **"requirements drive architecture"** —— 所有设计决策必须基于需求；而第 4、5 步才是把"画图"变成"架构"的关键（对应 Part II 的 coding / coaching / collaboration）。

> [!tip] 记忆锚点
> **名词 = structure（结构 + 整体 + 地基/横切）；动词 = vision + decisions + communication + technical leadership。**
> 后续接口：第 5 章 Grady Booch 的 "significance is measured by cost of change" 给"哪些 decision 算显著"定了量化判据。

> [!warning] 易错点
> 不要只把架构理解成"画图 / 蓝图"。书中强调 **架构更是动词（沟通 + 技术领导力）**，否则容易沦为象牙塔里的 "box drawing hand-waver"。

### 2 Types of architecture（p4）

IT 领域常见架构头衔（节选）：Infrastructure / Security / Technical / Solution / Network / Data / Hardware / Enterprise / Application / System / Integration / Database / Information / Process / Business / Software。

> [!note] 关键结论
> 这么多"XX 架构"的**唯一共性 = 都关于 structure（结构）与 vision（愿景）**，与具体领域无关。
> - "solution architect" 在不同组织含义不同：有的=软件架构师同义词，有的指"设计整体方案但不下钻到实现细节"。
> - "technical architecture" 模糊到可指软件/硬件/两者。
> - 讽刺：`software architecture` 常在清单里排最末 —— 反映该词本身的混乱。

#### 2.1 IT 架构头衔清单（原文 17 项，p4）

Infrastructure / Security / Technical / Solution / Network / Data / Hardware / **Enterprise** / Application / System / Integration / IT / Database / Information / Process / Business / **Software**。

> [!note] 为什么这套术语难定义
> 难在**循环定义**：很多术语要靠彼此来解释。典型如 "solution architecture" —— 它的定义依赖于 "solution" 的定义。

#### 2.2 三个"定义不收敛"的典型（p4）

| 术语 | 含义分歧 |
|---|---|
| **Solution architect** | ① 某些组织里 = software architect 的同义词；② 另一些组织里 = 专门负责设计整体 solution，但**在下探到实现细节之前就停手**的角色 |
| **Technical architecture** | 模糊到可以指 software、hardware，或两者的组合 |
| **Software architecture** | 讽刺的是：作者要求人们列举 IT 架构类型时，**它通常排在清单最末** —— 恰恰反映该词本身的混乱程度 |

> [!warning] 易错点（求职/招聘实用提醒）
> JD 上看到 "solution architect" 时**不要默认等于软件架构师**，必须问清该组织的具体定义：**这个角色是否下钻到 implementation 细节？**

#### 2.3 What do they all have in common?（p4）

除了都带 "architecture / architect" 后缀，**唯一共性是 structure（结构）与 vision（愿景）**。

#### 2.4 案例：跨城办公室组网（p5）—— 作者用它证明"为什么需要 vision"

设想要在国土两端的两个办公室之间建一个网络：

| 方案 | 评价 |
|---|---|
| 找一盘最长的网线，**直线**从一头拉到另一头 | 假设线够长，理论上能 work；但忽略了 **environmental constraints** 与 **non-functional characteristics** → 现实中交付不出满足原始目标的东西 |
| 由**多个组件协作**：routers / firewalls / packet shapers / switches ... | 真实世界的做法 —— **结构由该领域的通用构件来表达** |

> [!note] 关键结论（原文末句，本章题眼）
> **"Regardless of whether you're building a software system, a network or a database; a successful solution requires you to understand the problem and create a vision that can be communicated to everybody involved with the construction of the end-product. Architecture, regardless of the domain, is about structure and vision."**
> ⇒ 一根长电缆是"an approach"，但不是"a good one" —— 愿景的作用就是让结构服从现实约束。

### 3 What is software architecture?（p6）

书中把软件相关架构拆成 4 个由小到大的层次，关系为 **application ⊂ system ⊂ software = application + system**，enterprise 则是另一维度（战略而非代码）。

| 层次 | 抽象级别 | 关注点 / 构件 | 典型描述方式 |
|---|---|---|---|
| **Application architecture** 应用架构 | 低 | 单个技术栈内（如一个 Java Web 应用）的类、组件、设计模式、框架 | classes / components / modules / functions / design patterns |
| **System architecture** 系统架构 | 中 | 跨多层多技术的多个应用 + 部署/集成 | components / services / sub-systems，软硬混合 |
| **Software architecture** 软件架构 | = application+system | 从代码结构到上线部署的一切"显著元素" | 横跨代码与运行环境 |
| **Enterprise architecture** 企业架构 | 最高（广度非深度） | 组织的人/流程/技术如何协同，**不深入技术细节** | 战略、广度 |

> [!note] 关键结论
> - 作者的极简定义：**software architecture = application architecture + system architecture**。
> - 软件架构师要操心的"大图"远不止代码：横切关注点（日志/异常）、安全（认证/授权/保密）、性能/可扩展性/可用性等非功能属性、审计合规、**环境约束**、与其他系统集成、运维支持、代码结构一致性、地基能否支撑目标。

#### 3.1 Application architecture（p6）

- 隐含前提：把 application 视为**通常用单一技术编写**（例如一个 Java web application、一个 Windows 桌面应用）。
- 关注点：把应用分解为 constituent classes and components、确保 design patterns 用得其所、构建或使用 frameworks。
- 定位：**inherently about the lower-level aspects of software design**，且**通常只涉及单一技术栈**（Java、Microsoft .NET 等）。
- 构件（building blocks）**以软件为主**：programming languages and constructs、libraries、frameworks、APIs。
- 描述词汇：**classes / components / modules / functions / design patterns**。
- 一句话概括：**"predominantly about software and the organisation of the code"**。

#### 3.2 System architecture（p6）

- 定位：**比 application architecture 高一档（one step up in scale）**。
- 事实基础：多数软件系统实际**由横跨多个 tier 与技术的多个 applications 组成**。

> [!info] 建议复习原书举例：三层异构实例（p6）
> **.NET Silverlight 客户端 → 调用 Java EE 中间层的 web services → 中间层消费 Oracle database**，其中**每一部分都有自己的 application architecture**。
> 核心结论：**application ⊂ system**；把多个应用"拼起来能用"这件事本身，就是 system architecture 要付的思想成本。

- 额外职责：① 端到端**高层整体结构**；② interoperability / integration with other systems within the environment（因为多数软件系统不是孤岛）。
- 构件：**software 与 hardware 混合**（从编程语言、软件框架一直到 servers and infrastructure）。
- 描述词汇：更高抽象层级 —— **components / services / sub-systems**。

> [!note] 关键结论（务必能复述原话）
> **"you can't have a successful software system without hardware, even if that hardware is virtualised somewhere out there on the cloud."**
> ⇒ 多数 system architecture 的定义**都同时引用 software 和 hardware**；云上的虚拟机也是硬件。

#### 3.3 Software architecture（p7）

- 与另两者不同，这个词**对不同人有不同含义**；作者不去纠缠众多定义的复杂性（complexities and nuances），而是给出极简定义。
- **作者的定义：`software architecture = application architecture + system architecture`。**
- 展开：它是与软件系统**显著元素（significant elements）**相关的一切，范围**从代码的结构与地基，一直到代码成功部署到生产环境（successful deployment into a live environment）**。

> [!note] 关键结论：为什么要 step back
> 当所有人只关心代码 —— object oriented principles、classes、interfaces、inversion of control、refactoring、automated unit testing、clean code 以及无数帮助我们写出更好软件的技术实践 —— 作者反问：**"who is thinking about the other stuff?"**
> 这不意味着低层细节不重要（working software 最终要交付可执行代码）；**但大图是关于对软件的 holistic view：确保你的代码在朝愿景走，而不是跟愿景对着干**。

#### 3.4 "Other stuff" 完整清单（p7）—— 架构师真正要操心的东西

| # | 关注点（原文） | 忽略后的典型后果 |
|---|---|---|
| 1 | **Cross-cutting concerns**：logging、exception handling | 日志口径不一、异常被吞掉难以排错 |
| 2 | **Security**：authentication、authorisation、**confidentiality of sensitive data** | 敏感数据明文、越权访问 |
| 3 | **Performance / scalability / availability** 等 **质量属性**（quality attributes） | 上线即慢、扛不住峰值、无法扩容 |
| 4 | **Audit and other regulatory requirements** | 合规审计过不了 |
| 5 | **Real-world constraints of the environment** | 方案在目标环境根本落不了地 |
| 6 | **Interoperability / integration** with other software systems | 接口对不上、形成孤岛 |
| 7 | **Operational, support and maintenance requirements** | 没人能运维、无监控、无人接手 |
| 8 | **Consistency of structure and approach** across the codebase | 同一个问题在系统里有十种写法 |
| 9 | **Evaluating that the foundations 能否支撑你要交付的东西** | 地基撑不住，中期被迫推倒重来 |

> [!question] 自测（拿你现在的项目逐条打勾）
> 这 9 项里，**每一项都有明确的 owner 吗？** 有几项是完全没人负责的？缺的那几项，正是你项目里最容易出事的地方。

#### 3.5 Enterprise architecture — strategy rather than code（p7）

- 定义：指那些**发生在组织中央、横跨整个组织**的工作；研究如何组织与运用 **people、process、technology**，使组织有效且高效地运转。
- 具体构成：企业如何被拆分成 **groups / departments** → 其上叠加 **business processes** → **technology 支撑这一切**。
- 与软件架构的**根本差异**：它**不一定要深入看技术细节**；它关心的是**如何跨组织用好技术**，而不涉及技术如何运作。

| 维度 | Software architecture | Enterprise architecture |
|---|---|---|
| 抽象层级 | 较低（要下探到代码级细节） | **更高（a higher level of abstraction）** |
| 取向 | Depth（深度） | **Breadth（广度）** |
| 产出性质 | Code / 结构 / 地基 | **Strategy rather than code** |
| 思维方式 | 技术实现细节 | 组织级的人 / 流程 / 技术如何协同（**mindset 完全不同**） |

> [!warning] 易错点（职业路径误解）
> 有些开发者和软件架构师把 enterprise architecture 看成**职业阶梯的下一级**，但作者明确说 **most probably don't**（大多数人并不这么认为）：两者所需 mindset 完全不同，看待技术及其应用的方式也不一样。**转岗前先想清楚：你要的是广度还是深度？**

> [!warning] 易错点
> 若团队人人只盯着代码（OOP、IoC、重构、单测、clean code），**没人看大图**，上述"其他东西"就会缺位 → 系统往往变成 big ball of mud。Enterprise architecture ≠ 软件架构的"升职阶梯"，两者心智模型不同（广度 vs 深度）。

### 4 What is agile software architecture?（p9）

> [!note] 关键结论
> 作者给"agile 架构"的操作定义：**能响应环境变化、随需求演化而调整的架构**。注意区分两层：
> 1. "用敏捷方式交付" ≠ "产出的架构本身敏捷"——很多敏捷团队只顾交付功能、忽视架构，结果反而**不敏捷**。
> 2. ** agility 是相对的、基于时间的**（Steve Adolph 把 John Boyd 的 **OODA loop**——Observe/Orient/Decide/Act——套用到软件开发）：能比环境变化更快交付才算敏捷。

**monolith vs micro-services 的敏捷性对比**：

| 架构风格 | 敏捷性来源 | 代价 |
|---|---|---|
| 微服务（单服务可 <100 行，可整段重写/换语言） | 小而松耦的组件可独立构建/改/测/替换；部署灵活可扩展 | 构建耗时、需纪律；多数团队并不需要这么高适应度 |
| 单体（一起打包单台部署） | 构建简单 | 功能交织，改需求成本高 |

> [!tip] 复习建议
> "你不会免费得到 agility"：按组织变化速度选风格（单体 / 微服务 / 中间态：小且定义清晰的组件但仍单部署，便于日后迁微服务）。

#### 4.0 "agile" 这个词的两种用法（p9）

作者的观察：人们用 "agile" 指两种事 ——

| 用法 | 指什么 | 作者态度 |
|---|---|---|
| ① 敏捷开发方法 | move fast、embrace change、release often、get feedback | 本节讨论的对象 |
| ② 敏捷思维/团队动力学 | team dynamics、systems thinking、psychology、打造高绩效团队 | 他直称后者为 **"the latter 'fluffy stuff'"**，明确撇开不谈 |

#### 4.1 Understanding "agility"：OODA loop 与"敏捷是相对的"（p9）

**作者的操作化定义**：说一个软件架构是 "agile" = **它能对环境中的变化做出反应，适配不断被抛过来的需求变化**。

> [!warning] 易错点（本章最容易考的一句话）
> **"This isn't necessarily the same as the software architecture that an agile team will create. Delivering software in an agile way doesn't guarantee that the resulting software architecture will be agile. In fact, in my experience, the opposite typically happens because teams are more focussed on delivering functionality rather than looking after their architecture."**
> ⇒ **以敏捷方式交付 ≠ 产出的架构是敏捷的**；作者的经验是**反而常常更不敏捷**（团队只顾交付功能、不照看架构）。

**OODA loop（John Boyd，美国空军战斗机飞行员）**：

| 步骤 | 含义 | 空战场景 |
|---|---|---|
| **O**bserve | 观察正在发生什么 | 观察敌机位置与态势 |
| **O**rient | 定位自身处境（如做些分析） | 形成判断 |
| **D**ecide | 决定做什么 | 选定机动动作 |
| **A**ct | 行动 | 执行机动 |

- 它构成**决策过程的基础**；缠斗（dogfight）中这个 loop **必须尽可能快地执行**，否则会被击落。
- Boyd 的关键战术：**get inside their OODA loop**（比对手更快跑完循环）就能 confuse and disorient 对手；**更敏捷的一方胜出**。
- **Steve Adolph（University of British Columbia）** 在论文 **《What Lessons Can the Agile Community Learn from A Maverick Fighter Pilot?》** 中把 OODA 套到软件开发，结论两条：**agility is relative and time-based（相对且基于时间）**。

> [!note] 关键结论
> 判据：**如果你的软件团队交付速度跟不上环境变化，你的团队就不敏捷。**
> - 在一个**大型、行动缓慢、很少变化的组织**里 —— 花几个月交付**仍可能被该组织视为"敏捷"**；
> - 在一个 **lean startup** 里 —— 同样的周期大概率**完全不够**。
> ⇒ "我们够不够敏捷"没有绝对值，取决于**你所在环境的变化速率**。

#### 4.2 A good architecture enables agility：[[微服务]] vs **单体架构**（p10）

为什么讨论 agility？因为 **a good software architecture enables agility（好架构使能敏捷）**。

- 趋势背景：尽管 SOA 在部分组织里因**过度复杂、臃肿、被草率实现（over-complex, bloated and bodged implementations）**成了脏词，但**由 tiny micro-services 构成系统**的做法正在增长。
- 微服务特征：**每个服务只做一件事，并把它做得很好**；**一个微服务典型地可能少于 100 行代码**；需要改动时**可以从零重写，甚至换成另一种编程语言**。

| 敏捷性来源 | 具体表现 |
|---|---|
| 小而松耦合 | 组件/服务可**独立**构建、修改、测试 |
| 可替换 | 可按需求变化**直接拔出换掉（ripped out and replaced）** |
| 部署灵活 | 便于按需 **add and scale** 新的组件/服务（very flexible and adaptable deployment model） |

> [!warning] 易错点：没有免费的午餐
> **"However, nothing in life is ever free."** 构建这样的系统需要**时间、精力与纪律（discipline）**；而**很多人根本不需要这种级别的适应性与敏捷性** —— 所以你会看到大量团队仍然构建**单体架构（monolithic）**系统：everything bundled together and deployed as a single unit。**构建更简单，但功能往往交织在代码库各处，面对变化时适配成本更高。**

#### 4.3 Different software architectures provide differing levels of agility（p11）

作者立场：两种风格**各有优缺点**，选择最终回到 **trade-offs（你愿意接受什么样的取舍）**。

> [!tip] 作者的务实中间态
> 保持 pragmatism：你可以**构建一个由若干小而定义清晰的组件构成、但仍然作为单一单元部署**的系统 —— 这让你**将来更容易迁移到微服务架构**。

#### 4.4 How much agility do you need?（p11）

决策输入：**理解你所在组织/业务的变化速度**，据此决定采用单体 / 微服务 / 中间形态。

> [!tip] 一句话总结第 4 章（复习锚点）
> 敏捷性是**属性 + 代价**：不同架构风格提供**不同档位的敏捷性**；**"You don't get agility for free."**
> 选型前必须搞清楚两件事：**① 环境的变化速率；② 你愿意接受的 trade-off。**

### 5 Architecture vs design（p12）

核心引用 Grady Booch（《On Design》）三句话：

> [!quote] Grady Booch
> - As a noun, design = 解决系统某 force 的命名结构/行为，是**潜在决策空间中的一个点**。
> - **All architecture is design but not all design is architecture.**
> - **Architecture = 塑造系统的显著设计决策，significance 由 cost of change 衡量。**

> [!note] 关键结论
> "显著决策"= 那些你不能轻易在一个下午重构掉的东西：系统形态（C/S、Web、移动、分布式、异步）、软件结构（组件/层/交互）、技术选型（语言/平台）、框架选型（MVC/ORM）、设计方法（性能/可扩展/可用性取向）。
> 可用**架构分层（ORM 等）改变"什么是显著决策"**：引入 ORM 后换数据库可能只需一下午（不再显著），但"引入额外层做解耦"本身成了显著决策。

> [!warning] 易错点
> 架构与设计的界线是模糊的；Booch 定义只是"思考显著性的起点"，现实中需用 cost of change 自行判断，而非机械套用。

#### 5.1 Making a distinction：Grady Booch 的完整三段论（p12）

出自 Grady Booch《On Design》，三段话要能连起来复述：

> [!quote] 原文三段（照抄，勿改）
> 1. **"As a noun, design is the named (although sometimes unnameable) structure or behavior of an system whose presence resolves or contributes to the resolution of a force or forces on that system. A design thus represents one point in a potential decision space."**
> 2. **"All architecture is design but not all design is architecture."**
> 3. **"Architecture represents the significant design decisions that shape a system, where significance is measured by cost of change."**

> [!info] 原书笔误
> 第 1 段的 "**an system**" 应为 "a system"，属原书排版笔误（见 `## 原文乱码 / 勘误标注`）。

**decision space（决策空间）的含义**：任何一个待解问题，大概有 **a hundred and one** 种解法 —— 不同的 technologies、deployment platforms、design approaches 都可能达成同一目标；而你的团队最终**只选了潜在决策空间中的一个点**。

**由此得到两类事物的区分**：

| | Design（设计） | Architecture（架构） |
|---|---|---|
| 范围 | 创建一个 solution 的一切活动都是设计 | 架构是设计的**子集** |
| 原文关系 | **"All architecture is design"** | **"but not all design is architecture"** |
| 判据 | —— | **significant**，且 significance **measured by cost of change** |

作者列出的**典型"显著"事物（5 类，务必能默写）**：

| 类别 | 例子 |
|---|---|
| The **shape** of the system | client-server、web-based、native mobile client、distributed、asynchronous |
| The **structure** of the software system | components、layers、interactions |
| The choice of **technologies** | programming language、deployment platform |
| The choice of **frameworks** | web MVC framework、persistence/ORM framework |
| The choice of **design approach / patterns** | 面向 performance、scalability、availability 的取向 |

> [!note] 关键结论（原书判据的操作化）
> **"The architectural decisions are those that you can't reverse without some degree of effort. Or, put simply, they're the things that you'd find hard to refactor an afternoon."**
> ⇒ 判断某决策是否"architectural"的实操提问：**"把它重构掉，一个下午够吗？"**

#### 5.2 Understanding significance：ORM 例子里的四级递进（p13）

作者用"关系数据库 + ORM"演示**显著性会转移，但不会消失**：

| 步骤 | 决策 | 是否显著 | 理由 |
|---|---|---|---|
| ① | 选用某个关系数据库 | **是**（初始） | 直接换 DB 需要大量返工 |
| ② | 引入 **ORM**（Hibernate / Entity Framework）把 DB 访问与代码其余部分**解耦** | **是**（新的显著决策） | "引入额外层做解耦"这个动作本身必须显著 |
| ③ | 有了 ORM 之后"换数据库" | **否**（被降为非显著） | DB 访问被隔离，理论上 **can probably be switched in an afternoon** |
| ④ | 再在 ORM 之上加一层隔离业务逻辑 | **又是新的显著决策** | 每加一层 = 又引入 additional **layering、complexity and cost** |

> [!warning] 本章最反直觉的一点
> 引入分层的初衷是"让 X 不再显著"，但 —— **"Whilst the database may no longer be considered a significant decision, the choice to decouple through the introduction of an additional layer should be."**
> 换个自测方式：**把你现在用的 ORM 或 web MVC 框架换成另一个，需要多久？**
> **结论：你无法让"显著决策"彻底消失，但可以用诸如 architectural layering 这样的 tactics 改变"哪些决策是显著的"。 Part of the process of architecting a software system is about understanding what is significant and why.**

> [!question] 自测
> 举你自己项目的一个例子，走完这四级递进：哪个原本显著的决策被某个抽象层"降级"了？而这个抽象层本身，你们能在一个下午内换掉吗？

### 6 Is software architecture important?（p14）

> [!note] 关键结论
> 架构天然存在于每个系统里。**不思考架构的后果**：无清晰结构、实现方式不一致、质量参差、缺共享愿景/技术领导力 → 典型产出 big ball of mud（慢、不安全、脆弱、难部署/维护/改/扩展）。
> **架构的好处**：团队愿景与路线图、技术领导力与协调、促进沟通以回答显著决策/NFR/约束、风险识别与缓解框架、方法标准一致、产品地基、多抽象层级沟通结构。

#### 6.1 六个自检问题：架构缺失会痛在哪里（p14）

先承认一个事实：**既然架构关乎 structure 与 vision，那么它无论如何都存在（"you could say that it exists anyway. And I agree, it does"）**。问题从来不是"有没有架构"，而是"有没有人思考它"。

| # | 自检问题（原文） | 答"否"意味着什么 |
|---|---|---|
| 1 | Does your software system have a **well defined structure**? | 结构靠巧合而非设计 |
| 2 | Is everybody on the team **implementing features in a consistent way**? | 同一功能多种写法 |
| 3 | Is there a **consistent level of quality** across the codebase? | 质量分布斑驳，有的模块没人敢碰 |
| 4 | Is there a **shared vision** for how the software will be built across the team? | 每个人各写各的 |
| 5 | Does everybody on the team have the **necessary amount of technical guidance**? | 缺指导，新人全靠猜 |
| 6 | Is there an **appropriate amount of technical leadership**? | 技术方向没有 owner |

> [!note] 关键结论
> 对其中某些问题答"否"**仍有可能交付成功，但这需要一个非常好的团队 + 大量运气**。
> 若无人思考软件架构，典型产出就是 **big ball of mud** —— 原话冷幽默：**"Sure, it has a structure but it's not one that you'd want to work with!"**
> 其他副作用清单：**too slow、insecure、fragile、unstable、hard to deploy、hard to maintain、hard to change、hard to extend**。
> 作者的收尾反问：**"Since software architecture is inherent in every software system, why don't we simply acknowledge this and place some focus on it?"**

#### 6.2 The benefits of software architecture（p15）

7 条收益（原文逐项，建议按序背）：

1. **A clear vision and roadmap** for the team to follow —— 无论愿景由**单个人**拥有还是**整个团队集体**拥有。
2. **Technical leadership and better coordination.**
3. **A stimulus to talk to people** —— 促使你去提问，回答关于 **significant decisions、non-functional requirements、constraints 与其他 cross-cutting concerns** 的问题。
4. **A framework for identifying and mitigating risk**（识别与缓解风险的框架）。
5. **Consistency of approach and standards** → leading to a **well structured codebase**。
6. **A set of firm foundations** for the product being built。
7. **A structure with which to communicate the solution at different levels of abstraction to different audiences** —— 为 Part IV 的 **C4模型** 埋下伏笔。

#### 6.3 Does every software project need software architecture?（p15）

作者明确拒绝咨询界的套话 —— **"Rather than use the typical consulting answer of 'it depends', I'm instead going to say that the answer is undoubtedly 'yes'"**，但带 caveat：每个项目都应先看 4 个因素，来决定**需要多少架构思考**：

| 因素 | 原文 | 越小/越强 ⇒ 需求如何变化 |
|---|---|---|
| 项目/产品**规模** | the size of the project/product | 规模越大 → 越需要显式思考 |
| 项目/产品**复杂度** | the complexity of the project/product | 越复杂 → 越需要（尤其 NFR 复杂时） |
| **团队规模** | the size of the team | 人越多 → 越需要共享愿景与协调 |
| **团队经验** | the experience of the team | 经验越浅 → 越需要明确的 leadership 与地基 |

> [!tip] 复习建议
> *"how much is just enough" 正是全书余下部分的主题* —— Part III 讲驱动力、Part IV 讲可视化、Part V 讲文档化、Part VI 讲如何融入生命周期。
> 作者在全书最后一句把责任交回给你：**"Only you can decide how much software architecture is just enough."**

> [!tip] 是否每个项目都需要架构？
> 答案="是"，但"需要多少"取决于：**项目规模、复杂度、团队规模、团队经验**。全书后续就在讲"just enough"是多少。

### 7 Questions（p16）

> [!question] 自测（Part I）
> 1. 你能区分 architecture 作为 noun 与 verb 吗？
> 2. 各类 IT 架构的共性是什么？
> 3. 你的团队对"software architecture"有统一定义吗？
> 4. 说一个架构"agile"意味着什么？如何为 agility 设计？
> 5. 能否列出当前项目的架构决策？为何算显著？
> 6. 退后一步看大图，包含了哪些东西？
> 7. 技术晋升路径上 enterprise architecture 适合你吗？
> 8. 架构重要吗？好处有哪些？你们项目是太多还是太少？

> [!tip] 8 题 → 考点映射（复习时当索引用）
> | 题号 | 原文要点 | 考察章节 / 考点 |
> |---|---|---|
> | 1 | 你知道 architecture 是什么吗？团队呢？整个组织呢？ | Ch 1 的 noun / verb 两义；**注意第三问**：是否全组织统一理解 |
> | 2 | IT 领域有这么多架构类型，它们有什么共性？ | Ch 2 → **structure + vision** |
> | 3 | 你和团队对 software architecture 有标准定义吗？能讲给新人吗？跨组织一致吗？ | Ch 3 作者的极简定义 app + system |
> | 4 | 说一个架构 "agile" 是什么意思？如何为 agility 设计？ | Ch 4 OODA / 相对性 / 单体 vs 微服务 / trade-off |
> | 5 | 能列出当前项目的 architectural decisions 吗？为何算显著？ | Ch 5 **cost of change** |
> | 6 | 从代码后退一步，你的系统"大图"里有什么？ | Ch 3 的 9 项 "other stuff" |
> | 7 | 组织里的技术职业路径长啥样？EA 适合你吗？ | Ch 3 breadth vs depth |
> | 8 | 架构重要吗？收益是什么？你项目上的架构是**太多还是太少**？ | Ch 6 的 7 条收益 + 4 个定量因素 |

## Part II　The software architecture role（p17）

> [!abstract] 本部分主线
> 软件架构角色是**generalising specialist（通才专才）**：要 coding、coaching、collaboration。核心反模式是"接力赛式"把设计文档扔过墙（AaaS = Architecture as a Service），应有人**全程拥有大图**。

### 8 Software development is not a relay sport（p18）

> [!note] 关键结论
> - 小/敏捷团队多由 **generalising specialists** 组成，理想下自组织交付全流程；但现实团队更大更乱、只有 specialists，因此需要技术领导角色。
> - 反模式「Solution Architect / Technical Architect」：设计完文档后**扔给开发团队就走人**，甚至称实现是 "an implementation detail"（作者直斥为 **AaaS = Architecture as a Service**）。接收方因 "not invented here" 不认领 → 架构脱离现实。

> [!warning] 易错点（常见反模式）
> "软件交付不是接力赛"：把初始设计产物当**接力棒**在架构师与开发间传递，既低效又丢失决策上下文。**成功交付不是 implementation detail**——必须有人在整个生命周期**拥有并负责大图**（vision 要被创建、沟通、并随程演化）。

#### 8.1 团队人员形态：理想 vs 现实（p18）

| | 理想 | 现实 |
|---|---|---|
| 团队规模/类型 | **smaller and/or agile** | 更大、更混乱（larger, more chaotic） |
| 人员构成 | **generalising specialists** —— 有核心专长，外加更广的通识与经验 | 只有 **specialists** |
| 工作方式 | 自组织团队一起跑完从 requirements capture、architecture 到 coding、deployment 的全流程 | 因此**典型地需要、并且往往也确实有**一个承担 technical leadership 的人 |

#### 8.2 反模式：所谓 "Solution Architects"（p18）

- 画像（多见于大型组织）：自称 **solution architect / technical architect**，做法是 —— **先设计软件并文档化 solution，然后把文档扔过墙给另一个开发团队**。
- "solution 完成"之后：**架构师转去别处重复同样的过程**，甚至**连开发团队进展如何都不屑看一眼（not even taking a cursory glimpse）**。
- 叠加 **"not invented here" 综合征** → 接收方团队**不愿认领（take ownership）这个 solution** → 最初创建的 "architecture" 与**现实脱节（detached from reality）**。

> [!warning] 作者的面试轶事（p18）—— 可直接当判断题素材
> 某大型"蓝筹"咨询公司的架构师自述：给项目创建并记录一份软件架构后就转场。**作者问："你怎么知道你的软件架构是可行的？"** 他被问住了，最后答：**那是个 "an implementation detail"（实现细节）** —— 他把架构视为天然正确，开发团队做不出来是开发团队的问题。
> 作者评价：**"this was an outrageous thing to say and it made him look like an ass"**；并把这种做法命名为 **AaaS —— "Architecture as a Service"（架构即服务，贬义）**。

#### 8.3 Somebody needs to own the big picture（p18）

- **软件架构角色 = generalising specialist 角色**，与典型的 software developer 不同。
- 职责分两段：
  1. **steering the ship at the start**：管理 **非功能性需求**、组装一个对 context 与环境因素（environmental factors）敏感的 software design；
  2. **continuously steering the ship**：因为敏捷已经告诉我们 —— **我们并不必然拥有（也不必然需要）全部前期信息**。

> [!note] 关键结论：为什么"接力赛"一定失败
> 成功的软件交付要求：**vision 在整个软件开发生命周期中被创建、被沟通、并可能被持续演化**。因此"一个人造愿景、另一个团队去交付"讲不通 —— 那套初始设计产物本质上是**在架构师与开发团队之间传递的接力棒（baton）**。
> - **inefficient（低效）、ineffective（无效）**；
> - **文档的交换意味着创建愿景时的决策上下文大量丢失** —— 而开发团队偏偏最需要这份上下文来问出正确的问题（"Let's hope that the development team never needs to ask any questions about the design or its intent!"）。
> - 真正自组织的团队能消解这个问题，**但多数团队还没到这个成熟度** ⇒ **必须有人在整个交付过程中拥有大图，并为软件成功交付负责**。
>
> 作者结论：**"Software development is not a relay sport and successful delivery is not an 'implementation detail'."**

> [!tip] 对照自查三问
> ① 你们团队里"大图"有明确 owner 吗？② 这个 owner 是否在**交付全程**都在场？③ 流程里是否存在"把文档扔过墙"的环节（例如设计文档由某人单独产出后交给开发）？

### 9 Questions（p20）

> [!question] 自测（Part II）
> 1. 软件架构角色与软件开发角色的区别？
> 2. 架构角色具体包含什么？基于现状还是理想团队？
> 3. 做架构角色为何必须懂所用技术？会雇不懂技术的架构师吗？
> 4. 你作为架构师写多少代码？过多还是过少？
> 5. 不能写代码时如何保持对底层参与、技能更新？
> 6. 技术知识的广度与深度为何都重要？
> 7. 软技能够吗？要补哪些？
> 8. 当前项目架构指导/控制够吗？
> 9. 协作为何重要？团队做得够吗？
> 10. 团队 coaching/mentoring 够吗？
> 11. 架构角色如何融入敏捷/自组织团队？
> 12. 你做架构新手时踩过哪些坑？
> 13. 团队/组织有明确定义的架构"terms of reference"吗？

> [!tip] 13 题 → 考点映射
> | 题号 | 考察点 |
> |---|---|
> | 1–2 | 架构角色 vs 开发角色的差异；角色的具体内涵，以及你的定义是**基于现状团队还是理想团队**（若是后者，能做什么去改变） |
> | 3 | 为何必须理解所用技术；**你会雇一个不懂技术的架构师吗** |
> | 4–5 | 你写多少代码？过多/过少？**不能写代码时如何保持对底层的参与、如何更新技能** |
> | 6 | breadth 与 depth 为何同等重要 |
> | 7 | soft skills（软技能）是否够用 |
> | 8 | 架构的 guidance 与 control 是**太少还是太多** |
> | 9 | 协作为什么重要、团队做得够不够 |
> | 10 | coaching / mentoring 是否充足（你是在提供还是接受？） |
> | 11 | 架构角色如何嵌入敏捷项目与自组织团队 |
> | 12 | 你作为架构新手踩过哪些坑 |
> | 13 | 是否有明确的 **terms of reference（职权范围）**，全员是否理解 |
>
> [!warning] 节选范围提示
> 这 13 题里关于**软技能、coaching & mentoring、collaboration** 的具体展开（部分 Part II 内容）在**本 extract 的正文中篇幅极少/未见**（extract 正文 Ch 8 主要讲 relay sport 反模式），详见全书完整版。复习时勿把题目本身当作已讲过的答案。

## Part III　Designing software（p21）

> [!abstract] 本部分主线
> 设计软件前真正要想的，是 4 类 **architectural drivers（架构驱动力）**：功能需求、质量属性（=非功能需求）、约束、原则。它们缩小可选方案并支撑" informed 设计决策"。

### 10 Architectural drivers（p22）

书中列出驱动/塑造架构的 4 类因素（无论传统计划驱动还是轻量自适应过程都通用）：

| 驱动力 | 含义 | 关键点 |
|---|---|---|
| 1. Functional requirements 功能需求 | 系统要满足的目标/特性 | "Requirements drive architecture"；哪怕粗略的特性/用户故事清单也必不可少，无脑开干= foolish |
| 2. Quality Attributes 质量属性 | = 非功能需求：性能/可扩展/可用性/安全等 | 多为技术、横切，需**烘焙进地基**；事后 retrofit 极难极慢 |
| 3. Constraints 约束 | 现实世界限制（技术选型/部署平台等的"能/不能"） | 组织强加，通常不可商量 |
| 4. Principles 原则 | 你**主动采用**以引入一致性（开发原则如自动测试；架构原则如分层策略/架构模式） | 与 constraints 相对——是自选而非强加 |

> [!note] 关键结论
> 高层理解需求/约束/原则的作用：① 缩小开放选项（尤其复杂 NFR 或部署平台限制时）；② 支撑**知情的设计决策**（informed，而非拍脑袋）。
> 引用 T.S. Eliot：严格框架内想象力被逼到极限反而产出最丰富想法；完全自由则容易 sprawl。

> [!warning] 易错点
> 书中举例：若不先理解金融风控系统的性能（计算复杂度）、可扩展（数据量）、安全、审计需求就动手，可能设计出不达标的方案。**代价高昂的返工来自早期没搞清 drivers**。

#### 10.0 前提：与过程无关（p22）

> [!note] 关键结论
> **Regardless of the process that you follow（traditional and plan-driven vs lightweight and adaptive）**，都存在一组共同的东西在真正 **drive（驱动）、influence（影响）、shape（塑造）** 最终的软件架构。这组东西就是 **架构驱动力 architectural drivers**，共 4 类。

#### 10.1 Functional requirements 功能需求（p22）

- 含义：要设计软件，**你需要知道它必须满足哪些目标（the goals that it needs to satisfy）**。
- 作者的态度很直白：**"If this sounds obvious, it's because it is."** —— 但他确实见过团队在**对软件应向最终用户提供哪些 features 毫无高层理解**的情况下就设计（甚至在构建）软件。

> [!warning] 金句（务必照背）
> **"Some might call this being agile, but I call it foolish."**
> ⇒ **哪怕是一份粗略、简短的 features 或 user stories 清单也是 essential（必不可少）的。重申：Requirements drive architecture.**

#### 10.2 Quality Attributes 质量属性（p22）

- 定义：**由 non-functional requirements 表示**，反映 levels of service —— **performance、scalability、availability、security** 等。
- 性质：**mostly technical in nature**；对最终架构有**巨大影响** —— 尤其当你构建 **"high performance"** 系统，或怀有在 **"Google scale"** 运行的野心时。
- **关键机制：NFR 的技术方案通常是横切的（cross-cutting）→ 因此必须被**烘焙进（baked into）**你要构建的系统的地基（foundations）。**

> [!warning] 本书最重要的时间性论断之一
> **"Retrofitting high performance, scalability, security, availability, etc into an existing codebase is usually incredibly difficult and time-consuming."**
> ⇒ **非功能性需求** 必须**前期**考虑；事后补救极难极慢。这条直接支撑 Part VI 的"just enough up front design"，也解释了为什么 `#### 19.2` 里那些零前置设计的团队会陷入无休止重构。

#### 10.3 Constraints 约束（p23）

- 来源：**"We live in the real world and the real world has constraints."**
- 典型：你所在组织关于**技术选型、部署平台**的一整套"能做什么/不能做什么"的规定（a raft of constraints）。
- 性质：**被强加（imposed upon you）**，通常不可谈判。

#### 10.4 Principles 原则（p23）

- 与约束的根本对照：**"Where constraints are typically imposed upon you, principles are the things that YOU want to adopt"** —— 为的是给最终代码库引入 **consistency（一致性）与 clarity（清晰性）**。

| 原则类别 | 原文例子 |
|---|---|
| **Development principles**（开发原则） | code conventions、use of automated testing |
| **Architecture principles**（架构原则） | layering strategies、architecture patterns |

#### 10.5 Constraints vs Principles —— 一张表记住根本区别

| | Constraints 约束 | Principles 原则 |
|---|---|---|
| 来源 | 外部强加（组织 / 环境 / 现实） | **团队自主采用** |
| 可否协商 | 通常不可 | 可以 |
| 作用 | 划定可行域，减少选项 | 引入**一致性与清晰性** |
| 典型例子 | 允许的部署平台、可选技术清单、时间与预算 | 代码规范、自动化测试策略、分层策略、架构模式 |

#### 10.6 Understand their influence（p23）

**为什么必须在开始新系统（或扩展既有系统）前，就对需求/约束/原则有高层理解？** 作者给两条理由：

1. **减少可选方案** —— "understanding these things can help in **reducing the number of options** that are open to you"，尤其当 drivers 包含复杂 NFR 或 major constraints（如部署平台限制）时。
   > [!quote] T.S. Eliot（注意：原书该处破折号在语料中出现转码乱码，见 `## 原文乱码 / 勘误标注`）
   > **"When forced to work within a strict framework the imagination is taxed to its utmost – and will produce its richest ideas. Given total freedom the work is likely to sprawl."**
   > ⇒ 严格框架**不是创造力的敌人**：它会把想象力逼到极限，反倒产出最丰富的想法；反之**完全自由容易让作品 sprawl（失控蔓延）**。
2. **做出 informed（知情的）设计决策** —— 作者称这是**也许最重要**的一条：在你特定的目标与上下文下做选择。

> [!warning] 反面案例（p23，贯穿全书的 Financial Risk System）
> 如果在**不了解 performance（如 calculation complexity）、scalability（如 data volumes）、security、audit 需求**的情况下就去设计金融风控系统，**你可能设计出一个不满足目标的方案**。
> **结论：早期理解 drivers，才能避免日后 costly rework（代价高昂的返工）。**

> [!note] 与第 5 章的接口（串起全书的逻辑链）
> "Software architecture is about the significant design decisions, where significance is measured by cost of change."
> ⇒ **drivers → significant decisions → architecture**。对 requirements / constraints / principles 的高层理解，**正是那些显著决策的起点**；理解得早，就少付 cost of change。

### 11 Questions（p24）

> [!question] 自测（Part III）
> 1. 影响架构的主要因素有哪些？列出与你系统相关的。
> 2. 非功能需求是什么、为何重要、何时该想？
> 3. 时间与预算是最常被联想的约束，还能列出更多吗？
> 4. 团队有公认的架构原则集吗？大家都理解吗？
> 5. 你们团队的设计过程怎么走？能清晰描述并教会别人吗？

## Part IV　Visualising software（p25）

> [!abstract] 本部分主线
> 业界"忘了怎么可视化软件"：要么抛弃 UML、用含糊的盒子线草图（混抽象层、无图例、缺技术选型），要么堆成一张 uber-diagram。作者给出 **C4模型（C4 model）**——Context / Container / Component / Class 四级抽象 + "共同抽象优先于共同符号"的轻量草图法，并讨论架构图如何与代码对齐。

### 12 We have a failure to communicate（p26）

> [!note] 关键结论
> 我们擅长可视化**过程**（story wall / Kanban / value stream mapping），却不擅可视化**软件本身**。作者凭数千人 architecture katas 经验断言：**会画架构图的人极少**——图常留白过多想象；且几乎没人用正式符号（对比十年前）。

**抛弃 UML 后的草图常见陷阱**（原文逐条列出，须规避）：

| 陷阱 | 说明 |
|---|---|
| 颜色编码未解释或不一致 | colour coding 无 key |
| 图元用途（盒/线样式）未说明 | 不同盒子/连线含义不清 |
| 关键关系缺失或歧义 | 元素间关系不全 |
| 用泛词如 "business logic" | 缺乏具体语义 |
| 省略技术选型 | 图看起来像象牙塔概念图 |
| **混用抽象层级** | 一张图同时画多个 level |
| 试图塞入过多细节 | 过载难读 |
| 缺上下文/逻辑起点 | 不知从哪看起 |

> [!warning] 易错点（反模式）
> 别人拿非正式草图汇报时，问他"你是在讲图上的，还是讲你脑子里的？"——**很多汇报实际靠演讲者脑补填补图的空白**。作者主张：用一组简单图各讲整体故事的一部分，不用 UML 时也务必关注图元并配 key/legend。

#### 12.1 对照：我们擅长可视化"过程"，忘了可视化"软件"（p26）

| | 可视化**过程** | 可视化**软件本身** |
|---|---|---|
| 典型手段 | story wall / **Kanban board**（to-do / in-progress / done）、**value stream mapping** | 架构图 / 设计草图 |
| 成熟度 | **"we've become pretty adept"**（相当擅长） | **"we seem to have forgotten how"**（似乎忘了怎么做） |
| 价值 | **引入 transparency（透明性）**：任何人一眼就能看到当前进展的高层快照 | 团队对齐"我们在建什么" |

> [!note] 关键结论（原文反问）
> 办公室墙上那些架构图：**"do they reflect the system that is actually being built or are they conceptual abstractions that bear no resemblance to the structure of the code?"**
> **"Understanding software architecture is not the same as being able to communicate it."** —— **理解 ≠ 能沟通。**

作者跑了数千人的 **architecture katas**，结论毫不客气：**"visualising the architecture of a software system is a skill that very few people have."** —— 人们会画图，但那些图往往 **leave much to the imagination**（留白到要靠想象补）；而且**几乎没人使用正式的建模符号**（这与他十年前接触软件团队的经验形成鲜明反差）。

#### 12.2 延伸补充：UML 的三种用法（为什么不推荐"蓝图 / 代码生成"，推荐"草图"）

> [!warning] 来源标注（勿与原文混淆）
> 下面这张"三种用法"表是 Martin Fowler《UML Distilled》的经典分类，**本书 extract 并未直接展开该三分法**，此处仅用于帮助理解本书立场，**请勿当作原文考点**。
> 本书中与之直接相关的**原文证据**只有两处：
> ① Ch 13："**Any UML diagrams that I do draw tend to be sketches rather than comprehensive models**"；
> ② Ch 13：拿起 Visio / Rational Software Architect / Sparx Enterprise Architect 这类工具**通常增加复杂度而非让生活更容易**（即作者对"重工具 / 全量模型"路线的批评）。

| 用法 | 含义 | 完整性 | 谁用 / 何时 | 作者立场 |
|---|---|---|---|---|
| **Sketch 草图** | 在白板/纸上有选择地表达部分结构，**故意不完备**，用于沟通与探索 | 不完整 | 协作设计、架构讨论、katas | **推荐**（他画的 UML 都是 sketches） |
| **Blueprint 蓝图** | 完整规格，供他人"照图施工"，需与代码保持同步 | 完整 | 想把职责完整移交出去的场景 | 不推荐（维护成本高、极易腐化） |
| **Executable / code generation 可执行·代码生成** | 模型本身即可产出或约束代码（MDA 路线） | 完整且可执行 | 特定领域 / 专用工具链 | 不推荐（工具复杂度常常大于收益） |

> [!note] 关键结论
> 作者**并非反对 UML**，而是反对"用 UML 做全量模型 / 当作交付物"这一用法。取舍很明确：**宁可画有选择的 sketch，不要 comprehensive model。**

#### 12.3 Abandoning UML（p26）—— 我们丢掉了什么

- 过去：**structured processes** 同时为"软件设计过程"与"如何沟通设计产物"提供了参照点，知名例子 **RUP（Rational Unified Process）**、**SSADM（Structured Systems Analysis And Design Method）**。
- 现实：**我们确实有 UML** —— 一个**用于沟通软件系统设计的正式标准化符号（a formal standardised notation）**。
- 但争论"UML 是否是有效沟通方式"往往是无关的（**often irrelevant**），因为**很多团队已经把 UML 扔掉了，或者压根不认识它**。

> [!warning] 易错点（替换之后没有替代品）
> 弃用 UML 的团队转向 **informal boxes and lines sketches**，但这些图**往往需要配一段详细解说才讲得通 → 最终拖慢团队**。
> 作者给的验证提问：下次有人用草图向你讲设计，问自己 —— **"ask yourself whether they are presenting what's on the sketches or whether they are presenting what's in their head instead."**（他讲的是图上的东西，还是他脑子里的东西？）

#### 12.4 陷阱清单的来处与作者的应对（p27）

上方 8 条陷阱出自 p27 对示例草图（pictured 的一组典型架构草图）的点评。

> [!note] 作者的应对方案（一句话）
> **"My approach is to use a collection of simple diagrams each showing a different part of the same overall story, paying close attention to the diagram elements if I'm not using UML."**
> = 一组简单图，每张只讲同一故事的**一部分**；若不用 UML，就**格外注意图元（diagram elements）**。

#### 12.5 Agility requires good communication（p28）

为什么这一切重要？**在今天的敏捷交付与 lean startup 世界里**，很多软件团队**丧失了沟通"自己在建什么"的能力**；毫不奇怪，这些团队**往往同时缺乏技术领导力、方向与一致性**。

> [!note] 本章题眼（两句）
> - 想确保**所有人都在朝同一个终点目标贡献** → 必须能有效沟通愿景（**communicate the vision**）。
> - 想要**敏捷、能跑得快** → 必须能**高效地**沟通愿景（**communicate that vision efficiently**）。
>
> ⇒ **可视化不是文档作业，而是敏捷交付的前置能力。**

> [!question] 自测
> 把你团队现有的架构图拿出来，逐条对照上方 8 条陷阱表打分：**命中几条？** 命中最多的那条通常就是新人看不懂你们系统的直接原因。

### 13 C4: context, containers, components and classes（p29）

> [!abstract] 本章核心
> **C4模型**（C4 model）是一套**简单分层抽象**：System → Container → Component → Class（OO 语境）。它不是强制标准，而是帮助团队用一组**共同抽象**有效沟通。

**静态结构抽象层次（由大到小）**：

| 层 | 书中定义 | 构件举例 |
|---|---|---|
| System（最高抽象） | 向某类人交付价值的东西；由若干 container 组成 | 金融风控系统、网银、网站 |
| Container | 组件**执行或数据驻留**之处：web/app server、富客户端、DB 等；通常是被启动的可执行体（不必是独立进程） | 每个 Java EE Web 应用 / .NET 网站都算独立 container |
| Component | 一组类（一个或以上）的**逻辑分组**，藏在更高层契约后 | audit 组件、authentication 服务、risk calculator |
| Class | OO 世界最小构件 | —— |

**C4 四级图——元素、关系、受众、画法**（复习重点，必须会画）：

| 层级 | 元素（方框/人） | 关系/连线 | 适用受众 | 画法要点（图例 key） |
|---|---|---|---|---|
| **1. Context（系统上下文图）** | 待建系统（一个大方框）+ **actor（用户/角色）** + 相邻外部系统 | 系统↔用户（谁用）、系统↔相邻系统（依赖谁） | 全员、非技术干系人、高管、客户 | 只画边界与依赖，**不画内部**；方框标系统/人即可 |
| **2. Container（容器图）** | 各类 container（web 服务器、应用、DB、移动客户端、批处理） | 容器间**必须远程接口**：REST / SOAP / Java RMI / WCF / 消息队列等 | 技术人员、开发、运维、架构师 | **标注技术选型** + 容器间通信协议；展示职责如何分布 |
| **3. Component（组件图）** | 单个 container 内的关键逻辑组件 | 组件依赖/调用关系 | 该 container 的开发团队 | **每个 container 各画一张**；显关键组件与关系 |
| **4. Class（可选）** | UML 类 | 继承/关联/组合 | 实现者 | 仅对复杂/团队经验不足处画**少量** UML 草图，非全量模型 |

#### 13.1 为什么不能用"一张 uber-diagram"（p29）

- 起点反问：**如果让你向别人解释这个系统怎么工作，你会从代码开始讲吗？**（"would you start with the code?"）作者说不会 —— **"Unfortunately the code doesn't tell the whole story"**。
- 常见冲动：画**一张尽可能在每一层抽象上都包含全部细节**的 uber-diagram。动机可能是**预先回应所有提问**，或**过度关注代码层面的具体实现**。
- 结果：**cluttered、complex and confusing**。
- 工具反效果：拿起 **Microsoft Visio / Rational Software Architect / Sparx Enterprise Architect** 这类工具，**通常是增加复杂度，而不是让生活更容易**。
- 更好的办法：**"A better approach is to create a number of diagrams at varying levels of abstraction."**
  = **"A number of simpler diagrams can describe software in a much more effective way than a single complex diagram that tries to describe everything."**

#### 13.2 A common set of abstractions（p29）

> [!note] 逻辑起点
> **"If software architecture is about the structure of a software system, it's worth understanding what the major building blocks are and how they fit together at differing levels of abstraction."**
> ⇒ 先有一组稳定的抽象，才谈得上画图。

#### 13.3 **容器** Container 的完整定义与关键推论（p30）

原文定义：**"a container represents something in which components are executed or where data resides"**（组件**在其中执行**、或**数据驻留于其中**的东西）。

- 形态举例：**web server / application server / rich client application / database**（从这两端一直延展）。
- 通常形态：**作为整体系统的一部分被启动的可执行体（executables）**，但**不一定要是各自独立的进程**。
- 作者的约定：**每个 Java EE web application 或 .NET website 都当作独立的 container**，即便它们跑在同一个物理 web server 进程里。

> [!warning] Container 层的关键推论（必考）
> **"any inter-container communication is likely to require a remote interface such as a SOAP web service, RESTful interface, Java RMI, Microsoft WCF, messaging, etc."**
> ⇒ 这既解释了为什么 **Container 图必须标出通信协议**，也是"某物算不算一个独立 container"的实用判据：**跨它边界的调用是否需要远程接口？**

#### 13.4 Component 与 Class 的定义（p30）

- **Component**：**"a component can be thought of as a logical grouping of one or more classes"**；例如 **an audit component** 或 **an authentication service**（被其他组件用来判断是否可以访问某资源）；**通常由若干 collaborating classes 组成，整体躲在更高层的 contract 之后**。
- **Class**：**"for most of us in an OO world, classes are the smallest building blocks of our software systems."**
- **System**：最高层抽象，**"represents something that delivers value to somebody"**，由若干独立 container 组成；例子：financial risk management system、Internet banking system、a website。

> [!note] 作者的克制（很重要）
> **"it's easy to see how we could take this further, by putting some very precise definitions behind each of the types of building block ... But I'm not sure that's particularly useful because it would constrain and complicate what it is we're trying to achieve here."**
> ⇒ C4 刻意**不做严谨元模型**，目的只是理解结构 + 提供一组简单抽象来描述它。这也是它区别于 UML/comprehensive 建模标准的关键取舍。

#### 13.5 Classes 层何时画（p31）

作者只在满足以下触发因素时画少量高层 UML 类图（用于解释某个 pattern 或 component **将如何/已经如何**被实现）：

| 触发因素 | 说明 |
|---|---|
| **The complexity of the software** | 软件越复杂，越值得画 |
| **The size of the team** | 团队越大，越需要一份图示对齐 |
| **The experience of the team** | 经验越浅，越需要明确的图示 |

且明确：**"Any UML diagrams that I do draw tend to be sketches rather than comprehensive models."**（呼应 `#### 12.2` 的"草图优先"立场。）

#### 13.6 Common abstractions over a common notation（p31）

> [!note] 本章最重要的主张
> **"For me, a common set of abstractions is more important than a common notation."**
> - **UML** **同时**提供了 common abstractions 和 common notation，但作者**很少见到有团队能有效使用其中任何一个**。
> - 他宁可看到团队**能用共同抽象来讨论系统**，而不是挣扎于"这些符号元素到底在表达什么"。

**地图类比（Maps analogy）**：多数地图都画 **roads、rivers、lakes、forests、towns、churches** 等，但它们在 **colour-coding、line styles、iconography** 上各不相同；理解它们的钥匙恰恰是**角落里的那个 key/legend**。**⇒ 我们的架构图也照做：每张图配一个简单的图例。**

> [!warning] 易错点：informal 草图的代价与对策
> 非正式的 boxes and lines **用牺牲图的"一致性"换取灵活性**（你在发明自己的符号，而不是使用 **UML** 这类标准）。作者的三条对策：
> 1. 对 **colour-coding、line style、shapes** 保持自觉，**让一致的符号在团队内自然演化**；
> 2. **每张图都配一个简单的 key/legend** 解释符号；
> 3. 如果"naming 真的是软件开发里最难的事"，就**避免画一张只有一堆带标签盒子的图** —— **给盒子标注 responsibilities（职责）**，既能消除歧义，又提供"一眼看懂"的效果。

#### 13.7 Diagrams should be simple and grounded in reality（p32）

> [!warning] 常见误解
> **"There seems to be a common misconception that 'architecture diagrams' must only present a high-level conceptual view of the world, so it's not surprising that software developers often regard them as pointless."**
> 作者的反驳：架构图应当 **grounded in reality**，正如软件架构过程应当关于 **coding、coaching 和 collaboration** 而不是象牙塔。

- **包含 technology choices（或 options）通常是迈向正确方向的一步** —— 能让图不再像"一堆概念组件神奇地协作成端到端系统"的象牙塔架构。
- 一张图会很快变得 **cluttered and confused**；而**一组简单图让你能从多个抽象层级有效呈现**，并带来两个实践红利：**画图快（a quick and easy task）**、**保持最新只需极少的持续投入（little ongoing effort）**。

> [!info] 建议复习原书图表：Ch13 的四层示意图（p29–32）
> 核心结论：用**多张不同抽象层级的简图**取代"一张 uber-diagram"；每张图元素少、配 key、标职责与技术选型，才能让人真正读懂，并且**低到足够成本去维护更新**。

> [!question] 自测（C4 实操，建议真做一遍）
> 拿你现在负责的系统，30 分钟内画出 Context + Container 两张图，要求：① Context 只画边界 / actor / 外部系统，不画内部；② Container 标出技术选型与**通信协议**；③ 两张图都带 legend；④ Container 上的盒子都标注**职责**而不只是名字。

> [!note] 关键结论
> - **共同抽象 > 共同符号**：UML 两者都有，但作者少见团队用得好；宁可团队用共同抽象（C4 的四层）沟通，而不是卡在符号含义上。地图同理——都画路/河/镇，配色线型各异，关键是有图例。
> - 图要**接地气（grounded in reality）**：含技术选型，避免象牙塔概念图。

> [!warning] 易错点（反模式）
> **架构图不要混用抽象层次**——一张图同时画 Context 级与 Class 级会又乱又误导。另：别只画一串带标签的盒子，给盒子注**职责（responsibilities）**消除歧义。

### 14 Software architecture vs code（p33）

> [!note] 关键结论
> "just enough 架构"要下钻到**组件/服务/模块级**（各自有明确职责），这是初始分解，不是底层实现细节。好组件同好类：高内聚、低耦合、良定义公开接口、封装好。组件例：risk calculator、audit logger、report generator、data importer。
> 组件图的价值：给系统行为分区、便于跨主要用例追溯，是团队共享愿景的好起点——**但无技术选型时它看起来像象牙塔概念图（危险）**。

**Model-code gap（模型-代码鸿沟）**：人们用"组件"讨论架构，代码却按别的结构组织 → 墙上的架构图说一套、代码说另一套。George Fairbanks《Just Enough Software Architecture》称此为 **"Model-code gap"**。

**代码组织三种方式对比**：

| 组织方式 | 做法 | 优点 | 缺点 / 风险 |
|---|---|---|---|
| **Packaging by layer** 按层 | domain / UI / business services / data access / integration 各一包（Java package / C# namespace） | 易看整体结构；教程主流 | 改一个功能要跨多层；架构视图（组件/服务）与代码对不上 |
| **Packaging by feature / vertical slice** 按特性/纵向切片 | 按业务功能竖向切 | 代码" scream 业务域"（Uncle Bob《Screaming Architecture》） | 有取舍 |
| **Packaging by component** 按组件 | 每个组件独立子包、自带内部分层与配置、内部尽量 package-scoped，可抽成独立 repo | **显式把架构的"组件"映射到代码**；与架构图一致 | 多数团队其实仍建单体，做得较 ad hoc |

> [!note] 关键结论
> 作者偏好 **packaging by component**：让架构图" scream 业务域"在代码里也体现。设计基于组件不是"唯一真理"，但**若你把单体想成由小组件构成，就让你的代码库也反映它**——架构风格必须同时出现在架构图与代码里。

#### 14.1 Responsibility-driven design and decomposition into **组件**（p33）

- 前提：**假设你已经能可视化自己系统的软件架构**（多数团队其实做不到），并正在为一个新系统勾勒想法。
- **"An important aspect of just enough software architecture is to understand how the significant elements of a software system fit together."**
- 落地方式：**下钻到 components / services / modules 这一层，每个都有一组特定的职责（a specific set of responsibilities）**。
- 定性：**这是 performing an initial level of decomposition**，**不是**去理解低层实现细节。

**Component 的定义**（引 Wikipedia 的 Component-based development 页面）：component 可能是 **a risk calculator、an audit logger、a report generator、a data importer** 之类。
最简单的理解：**"a set of related behaviours behind an interface"** —— 可能由一或多个 collaborating classes 实现（假定 OO 语言）。

> [!note] 关键结论
> 好组件与好类共享一组品质：**high cohesion（高内聚）、low coupling（低耦合）、a well-defined public interface（良定义的公开接口）、good encapsulation（良好封装）**。
> 用组件思考的本质收益：**让我们用少量高层抽象来思考和谈论软件**，而不是面对构成多数企业系统的**成百上千个独立类**。

#### 14.2 We often think in terms of components（p34）

培训课上的典型产出：给一个**金融风控系统**（需求 = 拉数据 → 做风险计算 → 生成 **Excel 报告**）做设计，会得到一张包含 **import data / perform risk calculations / generate a report** 相关组件的图。

- 价值：这些组件**为系统边界内的行为分区提供了框架**，并且**应当比较容易把主要 use cases / user stories 追溯到这些组件上**；这是软件开发过程的良好起点，有助于创建 **shared vision**。
- 危险面（必须同时记住）：**没有 technology choices（或 options）时，这张图看起来就像象牙塔架构师的作品**，对很多有技术背景的人来说非常 **"conceptual"（或 "fluffy"，看你的立场）**。

> [!info] 建议复习原书图表：Ch14 培训课上的组件图照片（p33）
> 核心结论：**组件图是"行为分区 + 用例可追溯"的工具** —— 但也正因为缺了技术选型，它容易被当成象牙塔产物。**评判一张组件图是否合格的第一步：看它有没有标注技术选型/候选方案。**

#### 14.3 We talk about components but write classes（p34）

- 现象：**人们口口声声讲 components**（这正是 component-based development 的要点），**但这种结构通常没有反映到代码里**。
- 后果：这是 **software architecture 与 coding 作为两门学科存在脱节的原因之一** —— **"the architecture diagrams on the wall say one thing, but the code says another."**
- 机制：打开代码库，你看到的往往是**另一种结构**（由代码的组织方式决定）⇒ **the architectural view 与 the code 之间的映射常常 very different**。

> [!note] 关键结论：**模型-代码鸿沟** 的出处
> George Fairbanks 在其《Just Enough Software Architecture》中称此为 **"Model-code gap"**。人们因而无视架构图/文档，转称 **"the code is the only single point of truth"**。
> **"The organisation of the codebase can really help or hinder architectural understanding."** —— 代码组织能**极大帮助或极大阻碍**架构理解。

#### 14.4 Packaging code by layer（p35）

- 做法：一个包放 domain classes，一个放 UI stuff，一个放 "business services"，一个放 data access，另一个放 integration points …
  （作者用 Java 的 "package" 术语，**同样适用于 C# 的 namespace** 等。）
- 成因：**我们知道 architectural layering 一般是"a good thing"**；且很多教程（例如搜索 Spring 或 ASP.NET MVC 的示例教程）都教这种打包方式 —— **作者本人职业生涯大部分时间也这么干**。
- 问题：**"this code structure never quite reflects the abstractions that we think about when we view the system from an architecture perspective."**
  反问：用 OO 语言时，架构讨论里你会谈 "objects" 吗？作者的经验是**不会** —— 人们说的是 **components 与 services**。
- 结果：**架构图上的一个 "component"，实际由散落在多个不同 layer 中的若干类共同实现**（例如一半在 "services" 包，另一半在 "data access" 包）。

> [!warning] 易错点（p36）
> 为了让这种跨层组合可行，**低层包（如 "data access"）往往被设为 public 可见性 ⇒ 架构中任何其他层都能直接调用它** —— 组件边界被架空，分层退化成"建议"。

#### 14.5 Packaging by feature / vertical slice（p36）

- 替代方案：**按功能的垂直切片（vertical slices of functionality）组织代码**。
- 出处：**Mark Needham 的博文《Coding: Packaging by vertical slice》**；搜 "package by feature vs package by layer" 有大量同类讨论。
- 论据：在《Screaming Architecture》里 **Uncle Bob Martin 说：看一个代码库时，它应当 scream（尖叫出）某种关于业务领域的信息**。**按 feature 而非 layer 组织代码能做到这一点** —— 但同样有 trade-offs。

#### 14.6 Packaging by component（p37）—— 作者的推荐变体

实例：GitHub 上的 **`je.techtribes.component.tweet`** 包。特征：

| 特征 | 说明 |
|---|---|
| 与 packaging by feature 相似 | 但更接近 Mark Needham 博文里说的 **"micro services"** |
| 每个 `je.techtribes.component` 的子包 = 一个独立组件 | **自带内部的分层与配置**（complete with it's own internal layering and configuration） |
| 可见性控制 | **尽可能把所有内部设为 package scoped** |
| 可抽离性 | 每个组件都可以被**抽出来、放进自己的 project/source code repository 单独版本化** |
| 熟悉感来源 | 若你构建过**显式松耦合**的系统（如由松耦合组件构成的**分布式消息系统**），会觉得这套很眼熟 |

> [!info] 建议复习原书图表：Ch14 的两种打包方式对比（p36–37）
> 核心结论：**按层分包会让一个组件的类被打散到多个包中**，而**按组件分包能让"组件"这个架构概念在代码中显式落地** —— 这是消除 model-code gap 的最直接手段之一。

#### 14.7 Aligning software architecture and code（p38）

- 现状：**Software architecture 与 coding 常被视为互斥学科**，**从架构到代码、以及反向的映射都非常少**。
- 收益链（四级递进）：**有效且高效地可视化架构 → 形成团队内好的 shared vision → 团队走得更快**；
  而 **"Having a simple and explicit mapping from the architecture to the code can help even further"** —— 尤其当你开始考虑 **collaborative design（协作设计）与 collective code ownership（集体代码所有权）** 时。
- 更根本的一点：**它把软件架构牢固地带回开发团队的领地 —— "which is ultimately where it belongs"。**

> [!note] 作者的自知之明（p37–38）
> **"I'm fairly confident that most people are still building something more monolithic in nature though, despite thinking about their system in terms of components."** —— 多数人嘴上讲组件，实际仍在建单体。
> 他承认自己过去在单体代码库里的同类打包也偏 **ad hoc**；原因是**给代码分包这件事很少得到脑力投入（brain-time）**，尤其在我们有重构工具的情况下。

> [!warning] 不要忘记的前提
> **"the style of architecture you're using needs to be reflected on your software architecture diagrams; whether that's layers, components, micro-services or something else entirely."**
> ⇒ 图与代码必须用**同一套风格**对齐，否则对齐无从谈起。

> [!tip] 可操作检查项（本章浓缩）
> 1. 基于组件的设计**不是"the one true way"**，但：**如果你在建单体系统、且把它想成由若干小组件构成 → 让代码库也反映这一点**（用 packaging by component，而不是 layer 或 feature）。
> 2. **"If it's hard to explain the structure of your software system, change it."**（结构难讲清楚，往往是设计本身有问题，改它。）
> 3. 现场检查：**随机挑一个用户需求，你能说出它落在哪个 component（= 哪个包）里吗？** 答不上，说明 **模型-代码鸿沟** 存在。

> [!warning] 易错点（反模式，原有要点保留）
> 按层分包时，低层（如 data access）常为 public 可见、被任意层直接调用 → 破坏组件边界。**架构图与代码不一致 = 失去架构意义**；"代码是唯一真相"是模型-代码鸿沟下的无奈说法，不是好实践。

### 15 Questions（p39）

> [!question] 自测（Part IV）
> 1. 你能在多个抽象层级解释系统如何工作吗？用哪些概念/层级？
> 2. 用 UML 可视化吗？有效吗？不用则用什么符号？
> 3. 团队都能看懂你用的符号与图吗？
> 4. 技术选型应画进架构图还是省略？
> 5. 你理解自己系统的架构图吗？如何让它更有效？
> 6. 架构图是否反映代码库里的抽象？如何改？

## Part V　Documenting software（p40）

> [!abstract] 本部分主线
> "Working software over comprehensive documentation" 被误读成"不写文档"。作者主张把补充文档当作**旅行指南书（guidebook）**而非静态历史：用 Maps/Sights/History/Practical 四类比，落到一份 **Software Guidebook 的 13 节模板**，且**每系统一份（product 级）**而非按 project 散落。

### 16 The code doesn't tell the whole story（p41）

> [!note] 关键结论
> 代码自解释/自注释仍有其限：新人不靠人带，只能从子项目/目录/包/命名约定猜架构。例：从某网银（ib.web、ib.middletier.*、WCF Service References）可推出是分布式系统、.NET 平台、中间件暴露服务——但**代码的意图（intent）它不讲**。

**代码无法回答的问题（须由补充文档覆盖）**：

| 维度 | 例子 |
|---|---|
| 系统定位 | 如何融入现有系统版图？为何选这些技术？整体结构？ |
| 运行态 | 组件部署在哪、如何通信？web 层怎么"知道"中间层在哪？ |
| 横切 | 日志/配置/异常处理是否一致？安全如何跨栈实现？可扩展如何达成？ |
| 演进 | 如何加新功能？与其他系统接口怎么工作？ |

> [!warning] 易错点
> "你不知识就不知道你不知道"——纯读代码能走一段，但终要靠问团队。**代码之上是另一层补充信息（complementary），应落到轻量补充文档**，否则团队在代码海里迷航、变慢。

#### 16.1 Where do you start?（p41）

- 共识前提：**写好代码很重要**；refactoring 促使我们把方法写得更小、更可复用、更自我说明（self-documenting）；有人说注释是坏的、应当追求自注释代码。
- **但：the code doesn't tell the whole story.**
- 场景设定：你加入一个**已进行中**的项目 —— 主要构件已就位、部分功能已交付。你启动开发机、从源码控制系统下载代码、load 进 IDE。**下一步干什么？怎么开始产出？**
- 若没人有时间带你过一遍代码库，你只能基于有限知识自行假设，来源有四：① 你对项目的有限了解；② 对业务域的了解；③ 你对"团队怎么建软件"的预期；④ 你对所用技术的知识。

> [!info] 建议复习原书图表：Ch16 的 Visual Studio 静态截图（p41–42）
> 核心结论：**仅凭一张 IDE 静态截图就能推断出平台、分层、命名约定与分布式形态，但推断不出"为什么"** —— 这正是定位与意图（intent）的区别：代码给得出前者，给不出后者。

**从截图能推断出什么（作者以匿名 Internet banking system 为例）**：

| 观察到的线索 | 推断出的结论 |
|---|---|
| 语言/平台 | 系统用 **C# on the Microsoft .NET** 编写 |
| solution 结构 | 拆成若干 VS project；有一个 .NET web application 叫 **"ib.web"**（"ib" = Internet Banking） |
| 分层线索 | 有 "ib.web" 与 "ib.middletier" → **似乎由若干 architectural tiers 组成**，但**不知道是物理分层还是逻辑分层** |
| 命名约定 | "ib.middletier.authentication.lib"、"ib.middletier.messaging.lib"、"ib.middletier.bankingsystem.lib" 等 class libraries → 它们是**类的逻辑分组，还是更高层的 components/services？无法确定** |
| 技术细节 | "ib.web" 下有个 **Service References** 文件夹 = **WCF（Windows Communication Foundation）service references**，本质上是 web service clients；其命名与中间层 class libraries 对应 → 推断：**这是个分布式系统，中间层暴露了若干 well-defined services** |

#### 16.2 The code doesn't portray the intent of the design（p42）

深挖代码可以证实或推翻上面的假设，但**几乎肯定还会留下一大堆问题**。就算你高层理解了"系统做什么"，你仍不会理解（原文逐条）：

| # | 代码答不上来的问题 |
|---|---|
| 1 | 系统**如何融入既有的 system landscape** |
| 2 | **为什么**选这些技术 |
| 3 | 系统的**整体结构** |
| 4 | 各组件**运行时部署在哪、如何通信** |
| 5 | web tier **怎么"知道"去哪里找 middle tier** |
| 6 | 日志 / 配置 / 错误处理采用什么方案，**是否跨代码库一致** |
| 7 | 代码库里是否使用了**通用的 patterns 与 principles** |
| 8 | **如何、在哪里新增功能** |
| 9 | **安全如何跨整个 stack 实现** |
| 10 | **可扩展性如何达成** |
| 11 | **与其他系统的接口怎么工作** |
| 12 | etc. |

> [!warning] 作者的经验之谈 + 一句箴言
> 作者评审过**毫无文档**的系统："You can certainly gauge the answers to most of these questions from the code but it can be hard work."
> **"Reading the code will get you so far but you'll probably need to ask questions to the rest of the team at some point. And if you don't ask the right questions, you won't get the right answers — you don't know what you don't know."**
> ⇒ 真正的困难是**元认知盲区**：你不知道自己不知道什么，所以连"该问什么"都提不出来。

#### 16.3 Supplementary information（p43）

- 任何软件系统之上都存在**另一层信息（another layer of information sitting above the code）**，它能回答上述 12 类问题甚至更多。
- 这层信息**与代码互补（complementary）**，应当被记录下来 —— 例如写成 **轻量补充文档（lightweight supplementary documentation）**，用来描述代码自身讲不出来的那部分。

> [!note] 本章题眼
> **"The code tells a story, but it doesn't tell the whole story."**（代码讲了一个故事，但没讲完整个故事。）
> ⇒ 承接 Part V 第 17 章：**用 Software Guidebook 承载这层补充信息**。

### 17 Software documentation as a guidebook（p44）

> [!note] 关键结论
> 敏捷宣言那句被大量团队曲解成"别写文档"。作者：很多团队（尤其外包/离岸交付）交付零文档软件，原开发一走，接手者无法 sympathetic 地理解/增强系统——对客户也不公道。
> 用**旅行指南书**类比，补充文档应包含四类信息：

| 类比 | 指南书要素 | 软件对应 |
|---|---|---|
| **Maps** 地图 | 定位、缩放看全局 | 少量简图各表一部分/抽象层（作者用 **C4模型** 总结静态结构，也可用 **UML**） |
| **Sights** 景点 | 必看要点清单 | 不必图解每行代码；列要点（web 页模式、数据访问策略、安全/可扩展如何做） |
| **History & culture** 历史文化 | 为何如此（如城堡二战改建） | 历史/文化/ rationale，帮新人懂"为何这么设计" |
| **Practical info** 实用信息 | 货币/电力/法律/交通 | 代码在哪、怎么构建/部署、团队遵循的原则 |

> [!note] 关键结论（Software Guidebook 13 节模板）
> 一份 product 级指南书建议包含以下 13 节（顺序即模板）：

1. **Context** 上下文
2. **Functional Overview** 功能概览
3. **Quality Attributes** 质量属性（非功能）
4. **Constraints** 约束
5. **Principles** 原则
6. **Software Architecture** 软件架构
7. **External Interfaces** 外部接口
8. **Code** 代码
9. **Data** 数据
10. **Infrastructure Architecture** 基础设施架构
11. **Deployment** 部署
12. **Operation and Support** 运维与支持
13. **Decision Log** 决策日志（= 轻量 **架构决策记录** ADR）

> [!tip] 复习建议
> - **Product vs Project 文档**：作者强烈建议**每系统一份 software guidebook（product 级）**，project 级文档仍可有，但产品现状/演进应有一处可查；每次变更只是小的 delta。
> - 保持简短（keep it short, keep it simple）：技术细节技术人自会去代码里找，文档给"起步 + 加速探索"即可。

#### 17.0 从一个被误读的宣言条款说起（p44）

- 原文：**"Working software over comprehensive documentation"** 是敏捷宣言的原文。
- 现实：**"it's incredible to see how many software teams have interpreted those five words as 'don't write any documentation'."**
- 宣言的本意：**真正可运行的软件对最终用户远比一摞全面文档有价值** —— 但这**不是**"不写文档"的许可证。后果：**缺少复杂软件系统的补充信息来源会拖慢团队在代码库中摸索的速度**。

> [!warning] 交付伦理（外包/离岸场景尤其重要）
> 作者说他坚信**很多软件团队有义务随代码库交付一些补充文档**，尤其是**按外包/离岸合同建软件**的团队。他见过 IT 咨询组织向客户交付**极其复杂的软件系统却没有任何支撑文档**（往往因为团队自己也没有）。
> 三个追问：① 原开发者离职后，新团队能理解这个软件是什么、怎么建的、如何以**同情原架构（sympathetic to the original architecture）**的方式增强它吗？② 那个可怜的客户怎么办？③ **只交付一份能跑的代码库，对他们公平吗？**

**为什么没人愿意写文档**：团队一想到文档，想到的就是**基于 1990 年代 software architecture document 模板的巨型 Microsoft Word 文档** —— 里面还有"为**每一个 use case** 画 UML 类图"的章节。**很少有人喜欢读这种文档，更别说写它了。**
⇒ **我们需要不同的方法：把补充文档看成不断变化的旅行指南书（an ever-changing travel guidebook），而不是一份全面的静态历史（comprehensive static piece of history）。**

#### 17.1 Maps（p44–45）：Jersey 七张图讲清"分层抽象"

设想你被传送到世界某处一条安静、绿意盎然的乡间小路（picture 1）。**你在哪？怎么搞清楚答案？**

| 尝试 | 评价 |
|---|---|
| 大声呼救（shout for help） | 只在附近有人时才有效 |
| 一直走，直到认出什么或遇到文明（可以问路） | 可行，但慢 |
| 掏出手机地图 App 用 GPS 定位（picture 2） | 知道位置了，但**缩放太近（too "zoomed in"）**，看不出全局 |
| 继续缩小（picture 3） | 看到自己被传送到了 **Jersey 的一条乡村小路** |
| 关掉卫星影像（picture 4） | 卫星图细节过多，掩盖了主要道路与地名；**去掉卫星层（抽象一层）反而看清岛屿主要结构元素** |
| 继续缩小到 big picture（picture 5 / 6 / 7） | 看到 **Jersey 在欧洲的位置** |

> [!note] 关键结论
> **All of these images show the same location from different levels of abstraction, each of which can help you to answer different questions.**
> 软件完全同理：打开复杂系统的代码库、**随机高亮一行代码**，探索很有趣，但**要很久才能搞清楚自己身处何处、这行代码如何嵌进整个系统**。
> - 多数 IDE 能按 **namespace / package / folder** 浏览代码，但**代码的物理结构常与逻辑结构不同**（多个类构成一个 component，多个 component 构成一个 deployable unit）。
> - **Diagrams can act as maps to help people navigate a complex codebase** —— 这是补充文档**最重要的部分之一**。
> - 理想形态：**少量简单图，每张展示系统的不同部分或不同抽象层级**；作者用 **C4模型** 总结静态结构，其他方案（含 **UML**）也可以。

> [!info] 建议复习原书图表：Ch17 的 picture 1–7（Jersey 地图逐层缩小，p44–45）
> 核心结论：**同一对象、不同抽象层级的一组图，各自回答不同的问题** —— 这正是 C4 存在的理由，也是"一张 uber-diagram 讲不清问题"的直接证据。

#### 17.2 Sights（p46）

- 游客地图**不画每一栋建筑**，而是抽象视图；即便 Jersey 很小，摊开的地图仍令初来者望而生畏 ⇒ 你真正需要的是**主要景点清单（a list of the major points of interest and sights to see）**，这正是人们带旅行指南书度假的原因。
- 代码库同理：**把每一行代码都画出来、描述一遍，价值极低**；真正需要的是**列出 points of interest**，让人把精力集中在理解软件的**主要元素**上，而不被细节淹没。

> [!note] 关键结论（web 应用的例子）
> 多数 web 应用其实相当无聊：与其去理解 200+ 个页面各自怎么工作，**作者更想看到"要点"** —— 例如：**实现 web 页面所用的 patterns、data access strategies，以及 security 与 scalability 是如何被处理的**。

#### 17.3 History and culture（p46）：Elizabeth Castle 的隐喻

- 泽西岛南岸有座 16 世纪的美丽花岗岩城堡 **Elizabeth Castle**；走到高处会看到一个与周边精巧石工**格格不入的大型混凝土圆柱**。
- 现场解说牌告诉你：**城堡在二战德国占领期间被重新加固（refortified）** —— **历史解释了它为什么长成这样**。
- 代码库同理：**了解 history、culture 与 rationale，能极大帮助理解"为什么系统被设计成这样"**，**对新加入既有团队的人尤其有用**。

#### 17.4 Practical information（p47）

旅行指南书的实用性信息 = **currency、electricity supplies、immigration、local laws、local customs、how to get around** 等杂项。

软件系统的对应项：**源代码在哪、怎么构建、怎么部署、团队遵循的 principles** —— 即**能帮助开发团队有效干活的一切**。

#### 17.5 Keep it short, keep it simple（p47）

- 探索很有趣，**但终归要花时间，而我们常常没有**。
- 既然代码讲不全故事，补充文档**很有价值** —— 尤其在**把软件交接给别人**，或**团队成员频繁进出**的时候。
- 作者建议：把补充文档当成 **guidebook**，**给到人们足够起步的信息、加速探索过程**即可。
- **务必克制写太多技术细节的冲动**：能看懂那个细节程度的技术人，**本来就知道怎么去代码库里找**。⇒ 与一切事物一样，**存在某个 happy mid-point**。

#### 17.6 Product vs project documentation（p47）

> [!warning] 组织级常见病灶
> 作者合作过的组织里有**接近 20 年历史**的软件系统：**project 级文档一大堆，却没有任何东西讲述"这个产品如何工作、如何演进"**。
> 典型结构：**一个 product（软件系统）+ 每个大变更都作为一个独立 project** ⇒ 20 年下来变更巨大，要理解现状就得**消化海量的 project 级文档**。
> 这样的环境里，**新人往往被期望只读代码，并通过追查各 project 团队产出的文档去填空** —— 说得委婉点是极费时间。

作者的建议：**为每个软件系统创建一份 software guidebook**。

| | Project documentation | Product (guidebook) documentation |
|---|---|---|
| 视角 | 某一次变更 / 某一个项目 | **产品本体及其演进** |
| 数量 | 随 project 数量线性增长 | **每系统一份** |
| 变更后 | 又多一份新文档 | **只是一个小的 delta** |
| 对新人 | 需要跨文档拼图 | **一处可查当前状态，也是未来探索的起点** |

> [!note] 关键结论
> 这**并不意味着不该写 project 级文档**；而是说必须有**一个单一位置**记录产品如何工作、如何随时间演进。
> **"Once a single software guidebook is in place, every project/change-stream/timebox to change that system is exactly that - a small delta."**

#### 17.7 Software Guidebook 13 节模板的"逐节要回答的问题"（p47）

上方 [!note] 已给出 13 节顺序；下表给每节配上**它应当回答的问题**，便于照抄落地：

| # | 章节 | 应该回答的问题 |
|---|---|---|
| 1 | **Context** | 系统是什么？边界在哪？谁用？依赖哪些外部系统？（= C4 Context 图 + 说明） |
| 2 | **Functional Overview** 功能概览 | 它为用户提供什么能力？（features / user stories 的高层清单） |
| 3 | **Quality Attributes** **质量属性** | 性能/可扩展/可用性/安全等目标是多少？为什么是这个数？ |
| 4 | **Constraints** **架构驱动力** 之约束 | 有哪些被强加的限制（平台、技术、环境、时间与预算）？ |
| 5 | **Principles** | 团队自主采用了哪些约定（代码规范、测试策略、分层策略）？ |
| 6 | **Software Architecture** | 高层结构是什么？组件/容器如何划分？（= C4 Container / Component 图） |
| 7 | **External Interfaces** | 与外部系统的接口怎么工作（协议、数据格式、契约）？ |
| 8 | **Code** | 代码在哪、如何组织（packaging 策略）、如何构建？ |
| 9 | **Data** | 数据模型、存储方案、数据归属与流向？ |
| 10 | **Infrastructure Architecture** | 硬件 / 网络 / 云基础设施长什么样？ |
| 11 | **Deployment** | 怎么部署到各个环境？各环境拓扑是什么？ |
| 12 | **Operation and Support** | 怎么运维、监控、排障、支持？ |
| 13 | **Decision Log** | 关键决策是什么？当时的上下文与理由是什么？（= 轻量 **架构决策记录** ADR） |

> [!tip] 复习建议：把两个"清单"对照记忆
> - Part III 的 4 类 **architectural drivers ↔ 模板 #2–#5**：Functional Overview ↔ functional requirements；**Quality Attributes ↔ NFR**；Constraints ↔ Constraints；Principles ↔ Principles。
> - Ch 5 的 **significant decisions ↔ #13 Decision Log**：显著决策（cost of change 高的那些）正是需要被记录的东西。
> ⇒ **指南书模板 = 从 drivers 到 decisions 的产物。**

### 18 Questions（p49）

> [!question] 自测（Part V）
> 1. 自解释代码讲全故事了吗？缺什么？
> 2. 你给系统写文档吗？为何写/不写？
> 3. 项目级文档多、产品级少时，新人怎么懂系统？
> 4. 你环境下最低限度的补充文档是哪些？
> 5. 补充文档存哪（源码库/共享盘/SharePoint/wiki）？对受众最优吗？

## Part VI　Software architecture in the development life cycle（p50）

> [!abstract] 本部分主线
> 全书收尾：澄清"敏捷 vs 架构"**并非真冲突**（敏捷项目也需要架构），给出两类冲突假象（团队结构、过程产出），并给出在团队里**引入 just enough 架构**的实操建议（教育/回顾会/DoD/分配角色/架构 kata），强调"lead by example、 baby steps"。

### 19 The conflict between agile and architecture - myth or reality?（p51）

> [!note] 关键结论
> **没有冲突**：除非最精简初创且真不知方向，否则哪怕最敏捷的项目也有架构关注点，且应**前置思考**。"敏捷需要架构"与"过去十年对敏捷的布道"看似矛盾，但本质不冲突——冲突来自两种假象：

| 冲突假象 | 根源 |
|---|---|
| **Conflict 1: Team structure** 团队结构 | 传统架构=专属架构师→象牙塔独裁者刻板印象；敏捷推崇去交接、增协作、小团队通才→"don't need no stinkin' architects" |
| **Conflict 2: Process and outputs** 过程与产出 | 敏捷=小批频繁交付价值、拥抱变化；BDUF=写蓝图前先定下一切。敏捷宣言"响应变化 > 遵循计划"被误读成"别做分析"，于是用 emergent design / evolutionary architecture 当借口，甚至称 TDD 抵消了架构需求 |

> [!warning] 易错点（反模式）
> 为避 BDUF 而"零前置设计"，易陷入**无休止重构循环**。要区分"重要 vs 不重要"：定高层结构放愿景=重要；写无数类图再写码=大概率不重要；搞清棘手性能需求=重要；定每列数据库宽度=不重要。

#### 19.1 Conflict 1: Team structure（p51）

- 传统做法的结果：**一个专职的 software architect**，这触发了"**象牙塔独裁者、远离软件构建过程**"的联想。
- 刻板印象的具体内容：**"solution architects" 给开发团队交付大型设计文档后跑路去别处制造混乱** ⇒ 反弹：**敏捷开发团队反对设置专职架构师**。
- 敏捷侧的正当诉求：**减少通过文档交接带来的沟通开销（overhead）**、**增加协作、减少浪费**；组织偏好小型的 **generalising specialists** 团队。
- 但因为敏捷被那样布道，**产生了一种普遍认知：敏捷团队必须由跨学科（cross-discipline）成员组成，并任其自组织**。

> [!warning] 结果（原文金句）
> **"The result? Many agile teams will tell you that they 'don't need no stinkin' architects'!"**
> ⇒ 注意：这是一种**对"专职角色"的情绪反弹**，**并不是**"项目不需要架构思考"的论证 —— 这正是作者要拆穿的第一处偷换。

#### 19.2 Conflict 2: Process and outputs（p51）

| | Agile | Big up front design（人们谈"架构"时通常实际指代的东西） |
|---|---|---|
| 关键目标 | **频繁、小块地交付客户价值** | **在开始前就把需要交付的一切都确定下来** |
| 风格 | move fast、get feedback、**embrace change** | 产出一份 **blueprint**（通常外加一份 plan） |
| 对计划的立场 | 敏捷宣言：**"responding to change" over "following a plan"** | 计划先行 |

> [!warning] 易错点（三种典型误读）
> 1. 宣言的价值观**并不意味着不该做计划**，但**有些敏捷团队似乎害怕做任何 "analysis"**。
> 2. 为了躲避 BDUF → **干脆做零前置设计**，并用 **emergent design / evolutionary architecture** 为其辩护。
> 3. 作者甚至听过团队宣称**采用了 TDD 就免除了"架构"的必要性** —— **"but these are often the same teams that get trapped in a constant refactoring cycle at some point in the future."**（即陷入持续重构循环的风险）

#### 19.3 Separating architecture from ivory towers and big up front design（p52）

- 这些假象冲突造成的结果：**缺乏适量技术领导的混乱团队** ⇒ 产出**看起来像 big balls of mud 的**系统，和/或**不满足关键 architectural drivers（如 NFR）**的系统。
- 重申定位：**架构是关于难改或贵改的东西；是大的/"显著的"决策，那些你无法在一个下午轻松重构掉的决策**。具体包括：
  - **the core technology choices**
  - **the overall high-level structure（the big picture）**
  - **an understanding of how you're going to solve any complex / risky / significant problems**
- 而 **Big up front design 通常覆盖这些架构关注点，但也往往走得太远（often unnecessarily so）**。**诀窍在于区分 what's important from what's not。**

**作者给的四组对照（务必能复述）**：

| ✅ 重要 = 架构该管的 | ❌ 不重要 = BDUF 的过度部分 |
|---|---|
| **Defining a high-level structure to put a vision in place**（定下高层结构，把愿景立起来） | **Drawing a countless number of detailed class diagrams before writing the code**（写代码前画无数详细类图） |
| **Understanding how you're going to solve a tricky performance requirement**（搞清棘手的性能需求怎么解决） | **Understanding the length of every database column**（搞清每个数据库列的宽度） |

> [!note] 本章结论（两句原文背下来）
> - 开头立论：**"unless you're running the leanest of startups and you genuinely don't know which direction you're heading in, even the most agile of software projects will have some architectural concerns and these things really should be thought about up front ... there is no conflict between agile and architecture because agile projects need architecture."**
> - 结尾收束：**"Agile and architecture aren't in conflict. Rather than blindly following what others say, software teams need to cut through the hype and understand the technical leadership style and quantity of up front design that they need given their own unique context."**

> [!question] 自测
> 在你的项目上，**哪一种假象冲突更常出现**？是"没人愿意当架构师（conflict 1）"，还是"没人敢做一点前置分析（conflict 2）"？第一次试着把这四组 important/not important 对照套到你最近一个需求上。

### 20 Introducing software architecture（p53）

> [!abstract] 本章速览（要点概览，逐条展开见下方 20.1–20.4）
> **引入架构的 5 条实操建议**：① **Educate people** 办工作坊：讲清什么是架构、为何重要、要采用的实践（让全员说同一种语言）；② **Talk about architecture in retrospectives** 回顾会加入架构议题：重构过度 / 有 NFR 问题 → 采纳对应架构实践，过度思考 → 评估价值可否砍；③ **Definition of done** 把架构加进 DoD：保证考量架构影响与对模式 / NFR 的符合；④ **Allocate the software architecture role** 分配角色给某人（初期一人负责，经验足再共享；有些团队改叫 architecture owner），coaching + collaboration 是关键；⑤ **Architecture katas** 短 kata：小团队就简单需求协作架构、出图沟通，体验"前置设计 ≠ 低抽象全设计"。
>
> **推动改变的两种方式**：**Reactively 被动** —— 多数团队只有坏事发生（部署连败 / 严重故障）才改，业内主流；**Proactively 主动** —— 看出可改进便 preempt，往往本是不需改的好团队。
>
> **争取管理层买不动时**：作者给两条路 —— ① 清晰呈现现状 / 风险 / 后果给决策者，让其权衡；② **lead by example**：找具体问题（配置多套方案、无高层文档、组件结构混乱）动手修，"baby steps"、抽几分钟渐进演化。**"It's easier to ask forgiveness than it is to get permission."**
>
> [!note] 关键结论
> 架构学科难推，因要与行业 shiny new things 竞争，且开发者缺实践机会（你职业生涯架构过几个系统？）。**架构须 accessible、接地气**：连管理者也要懂其本质，别一上来就讲架构描述语言 / 评估方法。

#### 20.1 Software architecture needs to be accessible（p53）

起手命题：**"A little software architecture discipline has a huge potential to improve the success of software teams, essentially through the introduction of technical leadership."**
⇒ 于是最后一个问题是：**如何让团队采纳 just enough 的软件架构**？现实里它往往变成"如何**重新引入**软件架构"。

**为什么推不动？作者给的五条诊断**：

| 障碍 | 具体表现 |
|---|---|
| 注意力竞争 | 架构在跟软件行业**看似每天都在产生的 shiny new things** 竞争 |
| 实践机会稀缺 | **多数软件开发者没有机会经常练习 architecting** —— 作者反问：**"How many software systems have you architected during your own career?"** |
| 材料与日常脱节 | 作者转岗时**弄不清书里读到的东西跟自己日常该做什么的关系**；既有图书多为 research / academic 导向 |
| 术语壁垒 | 反问两连：**"How would you explain to a typical software developer what a 'logical view' is?"**；**"When we refer to the 'physical view', is this about the code or the physical infrastructure?"** |
| **缺的不是时间** | **"People have limited time and energy for learning but a lack of time isn't often the reason"** —— 真正原因是不理解 / 用不上 |

> [!warning] 易错点：管理者同样需要被教育
> 作者见过有团队被管理层要求 **"stop doing software architecture and get on with the coding"**。根源往往是误解：**采用敏捷就必须放弃所有前置设计活动**。
> 而这些团队通常正承受巨大的交付压力 —— **恰恰是这种情况下，一些前置思考是帮忙而不是添乱**。
> ⇒ 教育顺序：**先让全体人员（含非技术方）理解架构的本质、以及不思考它的后果，再谈 architecture description languages 与 evaluation methods。**

> [!note] 另一条现实约束
> **"Simply saying that all software teams need to think about software architecture isn't enough to make it happen."** —— 光讲道理不够，需要可操作的引入路径（见 20.2 / 20.3）。

#### 20.2 Some practical suggestions：5 条落地动作（p54）

1. **Educate people** —— 办 workshops，可面向 developers **或** non-developers，目的是**让全员说同一种语言**。最低限度应覆盖：① What software architecture is；② Why software architecture is important；③ The practices you want to adopt。
2. **Talk about architecture in retrospectives** —— 把架构加入回顾会议题。
   - 正向信号：**不断在重构软件架构**、或**遇到非功能特性方面的问题** ⇒ 考虑采纳相应架构实践；
   - 反向信号：**在架构 / 前置设计上花太多时间** ⇒ 评估这些工作的价值，**能否砍掉或替换某些实践**。
3. **Definition of done** —— 把软件架构写进 DoD：确保每个工作项都考量了**架构影响**，以及**实现对期望架构模式 / 规则与非功能目标的符合性（conformance）**。
4. **Allocate the software architecture role to somebody** —— 明确指定一个人。可以多个人分担，但作者认为**最初最好由一人 ownership**，待团队更有经验后再共享；**有些团队不喜欢 "software architect" 这个词，改叫 architecture owner**。核心始终是 **coaching and collaboration**。
5. **Architecture katas** —— 短时 kata：小团队针对一组简单需求**协作**做出架构方案，并产出一张或多张图来可视化与沟通。目的：**让人切身体验到"前置设计 ≠ 把所有东西设计到很低的抽象层级"**，同时练习沟通软件架构。**"Words alone are not enough and the skeptics need to see that architecture is not about big design up front."**

#### 20.3 Making change happen（p55）

作者的常见咨询场面（可直接当素材）：团队说 ——

> "I understand the need for software architecture but our team just doesn't have the time to do it because we're so busy coding our product. Having said that, we don't have consistent approaches to solving problems, etc. Our managers won't give us time to do architecture. If we're doing architecture, we're not coding. How do we introduce architecture?"

**先问 4 个问题确认需求与紧迫性**：

| # | 问题 |
|---|---|
| 1 | 缺架构**现在**在造成什么问题？ |
| 2 | 缺架构**未来**可能造成什么问题？ |
| 3 | **这些问题会不会导致更严重的后果**（声誉、业务、客户、金钱损失）？ |
| 4 | **是不是已经出过事了？** |

**平衡原则**（架构时间与日常开发的取舍）：

- 只写代码 ⇒ **"that big picture stuff doesn't get done"**；
- 花太多时间在 "software architecture" ⇒ **永远写不出代码**，"**pretty diagrams are no use to end-users**"。

**团队改变工作方式的两条路径**：

| 路径 | 触发条件 | 说明 |
|---|---|---|
| **Reactively（被动）** | 必须有 catalyst：一连串失败的部署、或一次严重的系统故障（管理层施压） | **"This approach unfortunately appears to be in the majority across the software industry."** |
| **Proactively（主动）** | 尚未出坏事，但看到改进空间以预防前述情形 | 讽刺的是**这往往是本来较好的团队**（他们理解持续改进的收益） |

**买不动管理层时的两条路（作者亲用的两种）**：

1. **清晰简洁地呈现现状 + 不改行为的 issues / risks / consequences**（面向关键决策者、项目 sponsor、管理层）→ 让他们权衡是否值得。**这需要 influencing skills，有时很难卖出去**，尤其当你刚加入一个 dysfunction 的团队。
2. **Lead by example** —— 找一个具体问题去解决：缺技术文档、解决问题的方式不一致、**架构层数过多**、**组件配置不一致**等。**有时需要先埋下改变的种子，大家才会理解投入的回报**（类比：人们第一次看到 automated unit testing 时的反应）。

> [!tip] 实操要点（原文末段）
> **不要停工几周** —— "we all know that trying to sell a three month refactoring effort to your management is a tough proposition"。
> 正确做法是 **baby steps**：**把问题拆开、一次解决一小块，每天抽出几分钟**专注这些事，不知不觉就产生了巨大差异。
> 作者引的一句：**"It's easier to ask forgiveness than it is to get permission."**

#### 20.4 The essence of software architecture（p57）

收尾立论：**既然很多团队已在用 agile/lean 且更多在跟进，所采用的任何软件架构实践都必须 add real value（带来真正的价值），否则团队就是在浪费时间与精力。**

> [!note] 全书最后两句：责任回到你自己
> **"Only you can decide how much software architecture is just enough and only you can decide how best to lead the change that you want to see in your team. Good luck with your journey!"**

### 21 Questions（p58）

> [!question] 自测（Part VI）
> 1. 敏捷与架构真冲突吗？
> 2. 你敏捷团队的架构关注点想过吗？
> 3. 团队技术领导力够吗？
> 4. 多少前置设计算够？何时停？全员共识吗？
> 5. 开发者做 coding kata，架构技能如何练（拿需求+白纸出设计）？
> 6. 风险是什么？风险都相等吗？
> 7. 谁识别/谁看护技术风险？非技术 PM/ScrumMaster 看护合适吗？
> 8. 忽视技术风险会怎样？如何主动应对？
> 9. 需要把架构引入团队吗？怎么引？

## Part VII　Appendix A: Financial Risk System（p59）

### Appendix A 原文：全部内容（p59）

> [!quote] 原书 Appendix A 全文（本 extract 中仅此一段，未再展开）
> "This is the financial risk system case study that is referred to throughout the book. It is also used during my Software Architecture for Developers training course and 'Agile software architecture sketches' workshop."

> [!warning] 原文此处缺失（重要，勿脑补）
> 本 extract 中 Appendix A **没有任何架构图、需求清单或文档样例**，只有上面这句引导语。想看完整的 Context / Container / Component 图及其 Software Guidebook，需购入全书。

### Appendix A：从正文各章节反推的案情要点（笔记整理，非附录原文）

> [!info] 用法说明
> 下表收集的是散落在本 extract **正文中关于该案例的明确提及**，全部有正文出处；除此之外的一切细节（完整组件清单、技术选型、具体性能指标）**本 extract 未提供，不做推测**。

| 出处 | 关于 Financial Risk System 的已知内容 |
|---|---|
| Ch 10 `#### 10.6`（p23） | drivers 里的关键 NFR：**performance（calculation complexity，计算复杂度）**、**scalability（data volumes，数据量）**、**security**、**audit** |
| Ch 14 `#### 14.1`（p33） | 典型组件举例：**risk calculator**（核心计算组件） |
| Ch 14 `#### 14.2`（p34） | 培训 kata 的需求三句话：**pull in some data → perform some calculations → generate an Excel report as the output** |
| Ch 13 `#### 13.4`（p30） | 被列为 System 层抽象的典型例子：a financial risk management system |

> [!question] 自测（把学到的套到这个案例上）
> 1. 用 **C4模型** 画出它的 Context / Container / Component 三层，各层分别需要回答什么问题？
> 2. "计算复杂度 + 海量数据"这两条 NFR，会如何影响你的组件划分与容器间通信方式？
> 3. 为什么这些 NFR 必须"烘焙进地基"而不能事后 retrofit？（答案见 `#### 10.2`）

> [!info] 节选说明
> 全书的案例研究对象（金融风控系统），作者在培训课与 "Agile software architecture sketches" 工作坊中使用。本书 extract **仅含此一句引言**，未展开具体架构图与文档——原文此处缺失详细内容，欲深学须购全书。它贯穿前文多处举例（如 risk calculator 组件、性能/可扩展/安全/审计驱动）。

## Part VIII　Appendix B: Software Guidebook for techtribes.je（p60）

> [!info] 节选说明
> 作者 side-project（泽西岛 tech/IT/数字行业聚合站点）的**样例 Software Guidebook**，代码已开源在 GitHub。本 extract 仅含 **Ch 22 Introduction + Ch 23 Context**，未含后续 13 节模板的具体展开。

### 22 Introduction（p61）

> [!abstract] 本章速览（原文四句，逐条展开见 22.1）
> 该指南书覆盖四块：① 网站背后的需求/约束/原则；② 软件架构（高层技术选型与结构）；③ 基础设施架构与部署；④ 运维与支持。这是 Part V 13 节模板的**实例落地**。

#### 22.1 原书 Introduction 全文要点（p61）

> [!quote] 原文四句（p61）
> "This software guidebook provides an overview of the techtribes.je website. It includes a summary of the following:
> 1. The requirements, constraints and principles behind the website.
> 2. The software architecture, including the high-level technology choices and structure of the software.
> 3. The infrastructure architecture and how the software is deployed.
> 4. Operational and support aspects of the website."

> [!note] 关键结论
> 这四条正好**顺序对应 Part III 的 drivers（需求/约束/原则）→ Part IV 的架构（高层技术选型 + 结构）→ 基础设施与部署 → 运维支持**，等于把 Ch 17 的 13 节模板**压缩成 4 块**的实例落地。

#### 22.2 Part VIII 的元信息（p60）

> [!quote] 原文（p60）
> "This is a sample software guidebook for the techtribes.je website, which is a side-project of mine to provide a focal point for the tech, IT and digital sector in Jersey. The code behind the techtribes.je website has been open sourced and is available on GitHub."

> [!warning] 原文此处缺失
> 本 extract 在 Ch 23 Context（p62–64）之后**被截断**，因此 Ch 17 模板中余下的 12 节（Functional Overview、Quality Attributes、Constraints、Principles、Software Architecture、External Interfaces、Code、Data、Infrastructure Architecture、Deployment、Operation and Support、Decision Log）**在本 extract 中均无对应正文**。需要对照时，可去看 GitHub 上的 techtribes.je 开源代码。

### 23 Context（p62）

#### 23.1 The purpose of the website（p62–63）

> [!quote] 原文（p62）
> "The techtribes.je website provides a way to find people, tribes (businesses, communities, interest groups, etc) and content related to the tech, IT and digital sector in Jersey and Guernsey. At the most basic level, it's a content aggregator for local tweets, news, blog posts, events, talks, jobs and more."

**站点的两个目的（p63）**：
1. **Consolidate and share local content**，helping to promote it inside and outside of the local community（整合与分享本地内容，在本地社群内外推广）。
2. **Encourage an open, sharing and learning culture** within the local community（在本地社群内鼓励开放、分享与学习的文化）。

> [!abstract] techtribes.je 上下文
> 为泽西岛（Jersey）与根西岛（Guernsey）的 tech/IT/数字行业提供**内容聚合器**：聚合本地 tweets、新闻、博客、活动、演讲、招聘等，帮人找 people / tribes（企业·社群·兴趣组）/ content。

**目标**：① 整合分享本地内容、内外推广；② 鼓励开放共享学习文化。

#### 23.2 Users（p63）

> [!note] 关键结论
> 原文明说 **"The techtribes.je website has three types of user"** —— 这正是 **C4模型** Context 图里 **actor（用户/角色）** 的标准写法示范：**按权限/角色分类，而不是按人名。**

**三类用户（actor）**：

| 用户类型 | 权限 |
|---|---|
| Anonymous 匿名 | 任意浏览器可看内容 |
| Authenticated 已认证 | 被聚合内容的人/部落可用 Twitter ID 登录，改自己基础资料 |
| Admin 管理员 | 超级用户，管理被聚合的 people/tribes/content |

#### 23.3 External Systems（p64）

> [!note] 关键结论
> 原文明说 **"There are three types of systems that techtribes.je integrates with. These are represented by dashed grey boxes on the context diagram."**
> ⇒ **这是 Part V 模板第 1 节 Context 的标准画图约定：外部系统用虚线灰框表示**，从而在视觉上与"内部的东西"区分开。

**三类外部系统（上下文图中以虚线灰框表示）**：

| 外部系统 | 集成方式 / 用途 |
|---|---|
| Twitter | 拉取 people/tribes 的资料与 tweet 聚合；并用于 Twitter ID 登录 |
| GitHub | 若注册了 GitHub ID，拉取代码仓库概要 |
| Blogs | 经 RSS 或 Atom feed 拉取博客内容聚合 |

> [!info] 建议复习原书图表：Appendix B - Context 图（p62）
> 核心结论：这是 Part V 模板第 1 节 Context 的**标准范本**——一个系统方框 + 三类 actor + 三个虚线外部系统，干净展示了边界与依赖，正是 **C4模型**（C4 model）第 1 层 Context 图的写法示范。

---

## 原文乱码 / 勘误标注

> [!warning] 语料编码问题（非内容错误）
> - **唯一一处乱码**：第 10 章（p23）引用 T.S. Eliot 处出现 `â€“`（应为破折号 `–` 的 UTF-8 误解码），见于语料第 907 行，属 OCR/转码瑕疵，不影响语义。已在 `#### 10.6` 按正确字符呈现。
> - 另：本 extract 为 **Leanpub 节选（SDD Conference 2014 版）**，**Appendix A 仅留引导语、Appendix B 仅含 Introduction + Context**，Ch 17 模板余下 12 节未展开，已如实标注"原文此处缺失"。

### 原书排印笔误（照抄原文时发现，非语料问题）

| 位置 | 原文 | 应为 |
|---|---|---|
| p13，Ch 5 引 Booch | "the structure or behavior of **an system**" | a system |
| p45，Ch 17 Maps | "which were **perviously** getting obscured" | previously |
| p53，Ch 20 | "related to what I **should doing** on a daily basis" | should be doing |
| p56，Ch 20 | "striving for **continouous** improvement" | continuous |

### 本 extract 明确缺失的内容（复习时勿脑补）

| 缺失项 | 说明 |
|---|---|
| **Appendix A 的图与文档** | 只有一句引导语，风控系统的 Context/Container/Component 图与 Software Guidebook 全部缺失，见 `### Appendix A 原文` |
| **Appendix B 的 12 节** | 指南书模板中 Functional Overview ~ Decision Log 余下 12 节无对应正文，见 `#### 22.2` |
| **risk-storming（风险风暴）** | About the book 的 "You'll learn" 第 8 条提到，但节选中无正文；Ch 21 的风险类题目同理，见 `### About the book` |
| **Part II 的软技能 / coaching / collaboration 细节** | Ch 9 题目涉及，但 Ch 8 正文主要讲 relay sport 反模式，详见全书完整版 |

### 语料中提到但 extract 中**没有图像**的关键图（图表索引）

| 图 | 页码 | 核心结论（缺图也不影响理解的部分） |
|---|---|---|
| 示例软件架构草图（一组） | p27 | 用于逐条数落 8 类草图陷阱（颜色编码无解释、混抽象层、缺技术选型等），见 `### 12` |
| 培训课组件图照片 | p33 | 展示"数据导入 → 风控计算 → 生成 Excel 报告"的组件切法，**缺技术选型则显象牙塔**，见 `#### 14.2` |
| Visual Studio 静态截图（ib.* 网银） | p41–42 | 说明"代码能推断结构与形态，但推断不出 intent"，见 `#### 16.1` |
| Jersey 七张地图（picture 1–7） | p44–45 | 同一地点不同抽象层级，各答不同问题 → C4 的存在理由，见 `#### 17.1` |
| 两种打包方式对比图 | p36–37 | 按层 vs 按组件分包的结构差异，见 `#### 14.6` |
| techtribes.je Context 图 | p62 | 一方框 + 三类 actor + 三个虚线灰框外部系统的标准范例，见 `#### 23.3` |

---

## 复习检查清单

> [!abstract] 全书一句话总结（答不出就回对应章节）
> **架构 = 结构 + 愿景**（`### 1`~`### 3`）+ **显著决策，significance 由 cost of change 度量**（`### 5`）+ **由 drivers 塑造**（`### 10`）+ **用 **C4模型** 沟通**（`### 13`）+ **落到代码与指南书**（`### 14`~`### 17`）+ **与 **敏捷** 不冲突，适量即可**（`### 19`~`### 20`）。

> [!question] 自测 A：概念与定义（合上书能答出来才算过关）
> 1. 「architecture」同时作哪两个词性？各自含义是什么？（`#### 1.2` / `#### 1.3`）
> 2. 各类 IT 架构的**唯一共性**是什么？作者用"跨城组网"这个例子想说明什么？（`#### 2.3` / `#### 2.4`）
> 3. application / system / software / enterprise 四类架构的抽象层级与关注点如何区分？作者给 software architecture 的极简定义是什么？（`#### 3.1`~`#### 3.5`）
> 4. 为什么说两种 assistants 角色定义要小心 "solution architect"？（`#### 2.2`）
> 5. 除了代码，架构师要操心的"other stuff" 9 项是什么？（`#### 3.4`）
> 6. Enterprise architecture 与 software architecture 的四个维度差异？（`#### 3.5`）

> [!question] 自测 B：敏捷性、架构 vs 设计、重要性
> 7. 说一个软件架构 "agile" 指什么？**"以敏捷方式交付 ≠ 产出的架构敏捷"** 怎么解释？
> 8. OODA loop 四步是什么？谁提出的、谁把它引入软件界、论文标题叫什么？为什么说明 "agility is relative and time-based"？（`#### 4.1`）
> 9. 微服务 vs 单体各自的敏捷性来源与代价是什么？作者推荐的**中间态**是什么？（`#### 4.2`~`#### 4.4`）
> 10. Grady Booch 三句话如何界定 architecture vs design？"significance" 用什么衡量？判据原句怎么说的？（`#### 5.1`）
> 11. ORM 例子里显著性如何"转移但不消失"？四步讲清楚。（`#### 5.2`）
> 12. 缺架构的 6 个自检问题是什么？7 条收益是什么？"每个项目都需要架构吗"的答案与 4 个定量因素？（`#### 6.1`~`#### 6.3`）

> [!question] 自测 C：角色、驱动力、可视化
> 13. 反模式 **AaaS（Architecture as a Service）** 指什么？作者面试轶事的关键一句是什么？为何"软件交付不是接力赛"？（`#### 8.2` / `#### 8.3`）
> 14. 4 类 architectural drivers 是哪 4 个？**constraints 与 principles 的根本区别**？（`#### 10.3`~`#### 10.5`）
> 15. 为什么 NFR 必须"烘焙进地基"而不能 retrofit？原句怎么说？（`#### 10.2`）
> 16. T.S. Eliot 那段引文想说明什么？（`#### 10.6`）
> 17. 抛弃 **UML** 后的盒子线草图有哪些陷阱（至少列 6 条）？如何验证别人是在"讲图还是在讲脑子"？（`### 12` / `#### 12.3`）
> 18. **UML** 的三种用法是什么？作者推荐哪一种、为什么？（`#### 12.2`）
> 19. **C4模型（C4 model）** 四级分别是什么？每级的图元、关系、受众、画法要点各是什么？（`### 13`）
> 20. Container 的定义，以及"为什么 container 间的通信必须说明远程接口"？（`#### 13.3`）
> 21. 为何"共同抽象 > 共同符号"？地图类比说明什么？informal 草图的三条对策？（`#### 13.6`）
> 22. Class 层何时才值得画？三个触发因素是什么？（`#### 13.5`）

> [!question] 自测 D：代码对齐、文档化、生命周期
> 23. 什么是 **Model-code gap（模型-代码鸿沟）**？谁在哪本书里提出的？（`#### 14.3`）
> 24. packaging by layer / feature / component 三种代码组织，各自的单元、优点、副作用与作者评价？（`#### 14.4`~`#### 14.6`）
> 25. 按层分包为什么会让组件边界失效？作者给出的最后一条硬建议是什么？（`#### 14.7`）
> 26. 代码讲不全故事的 12 类问题中，至少说出 6 类？（`#### 16.2`）
> 27. "you don't know what you don't know" 在文档语境下指什么困难？（`#### 16.2`）
> 28. Software Guidebook 的 **13 节模板按顺序**是什么？每节应回答什么问题？（`#### 17.7`）
> 29. **为何要 product 级而非 project 级文档**？project:product 的四项对比？（`#### 17.6`）
> 30. Maps / Sights / History / Practical 四个类比各自对应软件的什么？（`#### 17.1`~`#### 17.4`）
> 31. 敏捷与架构的两类"冲突假象"是什么？为何作者说"没有冲突"？（`#### 19.1` / `#### 19.2`）
> 32. 区分 important / not important 的四组对照是什么？（`#### 19.3`）
> 33. 引入 just enough 架构的 5 条实操建议是什么？管理者"别做架构去写代码"该怎么反驳？（`#### 20.2`）
> 34. 推动团队改变的两条路径（reactive / proactive）与买不动管理层时的两条路分别是什么？baby steps 那句原文是什么？（`#### 20.3`）
> 35. techtribes.je 的 Context 图范本里：三类 actor、三个外部系统分别是什么？外部系统用什么图元表示？（`#### 23.2` / `#### 23.3`）
> 36. 本 extract **缺失**了原书哪些内容？为什么不能把它们当成已学内容？（见 `## 原文乱码 / 勘误标注`）

---

## 相关笔记

- **软件架构**
- **C4模型**
- **UML**
- **架构决策记录**
- **非功能性需求**
- [[微服务]]
- **企业架构**
- **敏捷**
- **技术领导力**
- **组件**
- **容器**
- **模型-代码鸿沟**
- **领域驱动设计**
- **技术债务**
- **代码组织**
- **架构驱动力**
- **单体架构**
- **质量属性**
- **软件指南书**
