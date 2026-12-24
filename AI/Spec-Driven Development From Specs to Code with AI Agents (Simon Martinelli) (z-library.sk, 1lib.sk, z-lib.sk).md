---
title: "Spec-Driven Development: From Specs to Code with AI Agents"
source: "Spec-Driven Development From Specs to Code with AI Agents (Simon Martinelli) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Simon Martinelli"
tags:
  - AI
  - Spec-Driven Development
  - 规格驱动开发
  - AI Agent
  - 软件工程
  - 复习笔记
date: 2026-12-19
type: review-note
pages: 167
status: 精读完成
rating: 核心必复习
source_chars: 204591
---

# Spec-Driven Development: From Specs to Code with AI Agents

> [!abstract] 全书主线
> Simon Martinelli 把"规格驱动开发"（Spec-Driven Development）系统化为一个可落地的 **AI Unified Process**：核心命题是**把规格（specification）而非代码作为事实来源（source of truth）**，让 AI Agent 从规格生成代码与测试，人则守住审查与判断这一质量关口。
>
> - **为什么（Ch1-2）**：code-first 与 vibe coding 会迷失；规格是可执行契约。AI Unified Process 的 5 原则（可执行规格 / 极简 / 内建可追溯 / AI 协作 / 一切版本控制）+ 三类工件（需求目录 / 实体模型 / 系统用例）。
> - **怎么写规格（Ch3-4）**：AI 辅助捕获需求 + 人工审查质量关口 → 实体模型 → 系统用例（overview/前置条件/主成功场景/备选流/后置条件/业务规则）→ 可执行规格（可观察行为、一语句一规则、消除歧义）。
> - **规格驱动实践（Ch5-7）**：规格→代码的元素映射、guideline files 作为项目记忆、Skills/Plugins/MCP、变更时先改规格再同步；规格即测试（test trophy 各层、TDD、覆盖率即规格完备度）；工具（Amazon Kiro / GitHub Spec Kit / AI Unified Process Marketplace）——**工具可选，纪律不可缺**。
> - **案例与规模化（Ch8-10）**：Task Manager 十步实战；规模化下瓶颈转向需求工程、用限界上下文扩缩、Kanban 优于 Sprint、规格流水线与仪表盘；最后是最好的实践、陷阱与成熟度演进。

> [!tip] 复习建议
> 本书价值在**可执行的方法与模板**：系统用例的 13 字段结构、use case→代码映射、guideline files、10 步案例的命令序列、test trophy 分层。复习时重点看各章的 before/after 对比、表格与检查清单。与库内《Spec-Driven AI Engineering》(Gem Iroko)、《Spec-Driven Development for Legacy Code》(Teklor) 三本对照读，可见同一主题的不同侧重。

> [!info] 页码口径
> PDF 共 167 页，本笔记 `（pXX）` 一律为 **PDF 物理页码**，与语料中的分页标记一致，可直接回查。

> [!warning] 关于图表与原文问题
> 原书含多张图（AI Unified Process Diagram、用例图、活动图、test trophy、spec dashboard 等）与表格。语料仅保留图注/表格文字、无图像内容，故各图处 `[!info]` 索引均如实标注"语料仅含图注"，并用 1–2 句概括核心结论。原文存在的表格 OCR 损坏、编号不一致、命令笔误等，均在相应处用 `[!warning]` 原位标注，未替原文圆场、未编造。

---

> [!info] 全书结构速查（详细小节见正文，177 条目录逐级展开、零折叠）
> - 卷前 + 第 1 章 为什么规格驱动 / 第 2 章 AI Unified Process 概览
> - 第 3 章 从需求到规格 / 第 4 章 写可执行规格
> - 第 5 章 规格驱动代码 / 第 6 章 规格即测试 / 第 7 章 工具
> - 第 8 章 Task Manager 案例 / 第 9 章 规模化 / 第 10 章 实践、陷阱与展望

---

## 卷前内容（p7–p19）

> [!abstract] 卷前主线
> 本书把「意图」重新放回软件开发中心：用清晰规格描述行为，规格绑定测试，AI 负责写代码，而规格始终是 [[source of truth]]（唯一事实来源）。作者 Simon Martinelli 是 [[AI Unified Process]] 的创造者；全书方法不依赖任何特定框架。

### Contents（p7）

- 卷前：About the Author(p14)、About the Technical Reviewer(p15)、Acknowledgments(p16)、Introduction(p17)。
- 第 1 章 Why Spec-Driven Development?（p20）：为何需要 [[Spec-Driven Development]]。
- 第 2 章 The AI Unified Process in a Nutshell（p32）：方法全景。
- 第 3–6 章：核心方法（需求 → 规格 → 可执行规格 → 测试 → 代码）。
- 第 7 章 工具；第 8 章 任务管理案例；第 9 章 团队规模化；第 10 章 最佳实践与陷阱。

> [!tip] 两套页码
> 目录里印的是**印刷页码**（1、2、3…），本笔记标题用的是 **PDF 页码**（pXX）。二者相差约 19 页（印刷 p1 = PDF p20）。

### About the Author（p14）

- Simon Martinelli：**Java Champion、Vaadin Champion、Oracle ACE Pro**；30 余年软件架构师 / 开发 / 顾问 / 培训师经历。
- [[AI Unified Process]] 创造者，[[Spec-Driven Development]] 的强力倡导者。
- Martinelli LLC 所有者，辅导团队落地 AI 驱动开发；常在国际会议、文章与博客 **Keep IT Simple**（主题：AI、架构、现代 Java）分享见解。
- 瑞士两所大学讲师（软件架构、持久化、DevOps、云原生）；居 Erlach, Switzerland。

### About the Technical Reviewer（p15）

- Neerja Bhatnagar：19 年以上软件工程经验，其中 9 年在某大型科技公司构建大规模后端系统。
- 加州州立大学 Chico 分校计算机科学硕士；现就职于专注 **agent governance** 的早期创业公司。

### Acknowledgments（p16）

一句话带过：感谢 Apress 团队、技术审稿人、试用本书理念的同事 / 客户 / 社区，以及妻子 Lisa；并点明 [[AI Unified Process]] 源自大量真实项目与对话。

### Introduction（p17）

> [!abstract] 全书立论
> 作者 30 余年从 COBOL 到 Java 的体会：「软件的难点很少是代码本身，而是**知道该构建什么、把它写清楚，并让这份共识随系统成长而保持鲜活**。」AI 工具改变了写代码的速度，却没有改变这个难点——反而更难：风险不再是打字慢，而是「快速构建错误的东西，且没有记录说明意图与原因」。

- 方法：把期望行为写成清晰规格；规格绑定测试；AI 做写代码的「重活」；规格始终是 [[source of truth]]，代码从中派生，二者可随时互相校验。
- 思想渊源：[[use case]] 由 [[Ivar Jacobson]] 提出、[[Alistair Cockburn]] 精炼；新意在于把这些思想连接到 AI 工具 + 可用的测试套件，使整个过程保持诚实、同步。
- 适用范围：新项目与大型存量系统（多数人大部分时间花在后者）。

> [!warning] 原文矛盾：第 5/6 章内容对调
> Introduction（p18）写道：「turn those specs into tests (Chapter 5), and then let them drive the code (Chapter 6)」——即「第 5 章 = 规格转测试、第 6 章 = 规格驱动代码」。
> 但目录（p10–p11）写的是：Chapter 5 = **Specs Driving Code in Practice**（规格驱动代码），Chapter 6 = **Specs As Tests**（规格即测试）。二者恰好相反。复习时以目录为准，不要被导言误导。

#### Who This Book Is For（p18）

- 读者：开发者、软件架构师、技术负责人，以及需求工程师、测试人员——想用 AI 工具但不愿失去对系统的控制。
- 不绑定任何单一框架；示例用作者最熟悉的栈，但方法不依赖它。
- 判据：关心清晰需求、可维护代码，以及一年后仍能理解的系统。

#### How This Book Is Organized（p18）

| 章节 | 主题 |
|---|---|
| 第 1 章 | 为何需要 spec-driven，没有它会出什么问题 |
| 第 2 章 | [[AI Unified Process]] 全景（先见森林再见树木） |
| 第 3 章 | 从需求到规格 |
| 第 4 章 | 编写可执行规格 |
| 第 5 章 | 规格驱动代码（实践） |
| 第 6 章 | 规格即测试 |
| 第 7 章 | 支撑该方法的工具 |
| 第 8 章 | 案例研究：逐步构建简单任务管理器 |
| 第 9 章 | 团队中规模化 spec-driven |
| 第 10 章 | 最佳实践与常见陷阱 |

> [!note] 组织原则
> 每章建立在前一章之上，但也可按需跳转。「A note on the approach」（p19）：指导规则是 **keep it simple**——AI-UP 不是重流程；一次只采纳一个实践，从一个 use case 写清楚开始，其余自然生长。

---

## 第 1 章 Why Spec-Driven Development?（p20）

> [!abstract] 本章主线
> Code-first 让代码成为事实上的事实来源，但代码从未被设计用来承载业务意图；结果系统难懂、难调、难维护、难现代化。解法：把 [[可执行规格]] 作为契约置于中心，恢复业务与 IT 之间的清晰。

### From Balcony Architecture to Clarity（p20）

- **balcony architecture（阳台式架构）**：代码像一栋不断加阳台的建筑——每个「快速修复」「紧急需求」就加一个不同风格的阳台；十年后原始结构已不可见，开发者要在深层嵌套条件里搜寻才能理解系统行为。
- 现代化这种系统时，**代码不是事实**：它只是随时间累积的众多决策的结果。要安全重建 / 重构，必须先理解业务规则与真实意图。
- 集成测试 / 单元测试能捕获行为的正确性，却**捕获不了决策本身以及决策的「为什么」**。这些知识应住在规格里，而不是记忆或注释里。

> [!note] 关键结论
> 测试回答「系统做了什么」，规格回答「为什么这么做」。现代化项目缺的往往是后者。

> [!tip] 记忆锚点
> 把「阳台」当成技术债的可视化隐喻：阳台越乱，越说明当初没有清晰的规格作为承重结构。

### My Aha Moment: Losing Track While Vibe-Coding（p21）

> [!abstract] 作者的 aha 时刻
> 作者亲自构建过一个 **volunteer management system（志愿者管理系统）**，用 [[vibe coding]]（向 AI 工具索要代码片段、快速生成功能）。起初很有成就感，几天后却完全失去掌控：**代码存在，但代码背后的推理不存在**——他回答不了「实现了什么、为什么这么实现」这类简单问题。

旁栏（脚注 1，p21–p22，出处 https://unifiedprocess.ai）给出三个轻量工件与三类需求：

- **三个轻量工件**：Requirements Catalog、Entity Model、System Use Cases。
- **三类需求**：
  - Functional requirements：系统应做什么、提供哪些用户能力。
  - Non-functional requirements：性能、安全、可用性等质量属性。
  - Constraints：强制边界，如技术选型、架构规则、法规要求。
- Entity Model 不仅定义核心领域概念及关系，还充当 **glossary（术语表）**，为业务干系人与开发者建立共享、一致的语言。
- System Use Cases 是业务意图与系统行为之间的**主可执行契约**。

> [!note] 转折
> 把全部工件纳入版本控制后，系统重新可追溯：查规格即可知当前状态，并可用已记录的需求校验 [[AI agent]] 生成的代码。项目重新变得可管理。由此沉淀出 [[AI Unified Process]]：**规格为唯一事实来源，代码与测试从属于它**。

> [!warning] 易错点
> vibe coding 的「高效」是错觉：它优化的是**产出速度**，牺牲的是**可解释性**。速度越快，越需要规格来锚定意图。

### The Problem with Code-First（p22）

典型流程：打开 IDE 直接写代码，文档和测试「以后再说」（甚至永远不做）。开头感觉快，长期问题一堆：

| Code-First 的症状 | 根因 |
|---|---|
| 文档迅速过时 | 文档与代码分开编写 |
| 业务规则难发现 / 难解释 | 规则被埋在实现里，散落在条件、service、数据库逻辑中 |
| 维护成本上升、调试变复杂 | 开发者花在「理解现有行为」上的时间超过「写新功能」 |
| 业务与 IT 错位 | 真正的规则只活在代码和少数资深成员脑子里 |
| 新人上手陡峭 | 新人重度依赖资深成员，反过来加重资深成员负担 |
| 说不清「为什么」 | 代码能说明技术上「怎么运作」，却很少说明是哪个业务决策导致该实现 |

> [!info] 建议复习原书图表：第 22 页 - 图 1-1 The Code-First Workflow
> 核心结论：该图揭示 **code 成为 de facto source of truth（事实上的事实来源）**，尽管代码从未被设计用来捕获业务意图。语料仅含图注与标记「1-1」，图像本身未随文本提供，此处结论据图注与相邻正文概括。

![[Pasted image 20261219211756.png|530]]
### What Spec-Driven Means（p23）

- 反转流程：先写**描述期望行为**的规格，在任何实现决策之前定义系统「应该做什么」；代码、测试、文档从规格派生，而非相反。
- 核心一句话：**specification is the contract（规格即契约）**——规格以人类与工具都能理解的清晰结构化方式描述行为、领域概念与规则。

> [!info] 建议复习原书图表：第 23–24 页 - 图 1-2 The Spec-Driven Workflow
> 核心结论：这次转变把代码角色从「做决策的地方」改成「落实决策的地方」。语料仅含图注「Figure 1-2. The Spec-Driven Workflow」与标记「1-2」，图像未随文本提供，结论据相邻正文概括。

![[Pasted image 20261219211904.png|512]]

**用户登录示例（p24）**：三件套共同定义该功能的契约——

| 工件 | 在登录示例中的内容 |
|---|---|
| Use Case | 用户用有效凭据登录 |
| Entity Model | 用户 = 拥有活跃账户的注册个人，以 ID、email、role 等属性标识 |
| Acceptance criteria | 凭据无效时拒绝访问 |

从这份契约出发，[[AI agent]] 可脚手架代码、为成功与失败场景生成测试，并让文档与实际行为保持一致。规格从「实现后补写的描述」变成**驱动全生命周期开发与验证的权威来源**。

### From Requirements to Use Cases（p24）

- [[用户故事]] 擅长表达业务意图（用户想要什么、为什么），但**刻意不描述系统行为**；工作流、规则、边界情况、错误处理常被推给验收标准或非正式讨论。
- [[use case]] 站在意图之上，把需求翻译成**可观察的系统行为**：明确 actor 交互时系统逐步做什么，包括备选流与失败流，把模糊意图变成精确、可测试的行为描述。
- 转变的收益：讨论从实现细节转向行为——「必须发生什么、在什么条件下、得到什么结果」。业务规则变化时**先改 use case**，代码 / 测试 / 文档再以受控、一致的方式适配。
	
### What Agile Left Behind（p25）

- Agile 成功削减了沉重的 upfront 文档，提升了速度与灵活性，但也**移除了对系统行为持久、版本化的描述**。
- 意图散落在 user stories、tickets、comments、wiki 页面，随时间漂移或过时。
- User stories 是很好的「对话起点」，却**不是可执行契约**；验收标准常不完整、不一致，或存在版本控制之外。结果：**没有一个可靠的地方描述系统「今天应该做什么」**。
- [[AI Unified Process]] 补上缺口：把规格当作一等工件，与代码一起存进 Git，随实现共同演进。既保留敏捷性，又恢复清晰性、[[traceability]] 与稳定事实来源，供人类与 AI 工具共同依赖。

### Why Now?（p25）

> [!note] 本节标题位置
> TOC 将 Why Now? 与 What Agile Left Behind 同标在印刷 p6 / PDF p25；内容实际跨 p25–p26，讲「为什么这个想法现在才可行」。

- **spec-first 不是新想法**：model-driven development 曾追求类似目标，但基本失败——记号复杂难学、工具复杂、团队被迫一次性整体采用，入门门槛高，难以融入日常开发。
- **80/20 断点**：实践中约 **80%** 的系统可由模型生成，剩余 **20%** 需手工；而最后这 20% 往往最复杂、最业务特定。混合生成代码与手写扩展 → 复杂度上升、可维护性下降、全自动承诺破产。
- **AI-UP 的务实做法**：规格用纯文本 Markdown 书写，采用清晰结构化语言而非形式化建模记号；无需专门建模工具；可增量采用、从小处起步。
- **变的是可行性而非目标**：生成式 AI 把「几天的功能」压缩到「几分钟」，但风险同步放大——AI 会在需求模糊、不完整甚至错误时**自信地生成代码**，团队能比以前更快地构建错误方案。
- 现代化项目尤其明显：难点不是写新代码，而是理解多年累积的业务规则、约束与决策。没有清晰规格，AI 生成的代码只是**在已经复杂的系统上再叠一层**。
- 现代 AI 已能充分理解结构化自然语言，直接从规格生成代码、测试、图，去掉了复杂建模语言的必要。在 AI 时代，清晰规格不只是有用的文档，而是让 AI 辅助开发**安全、有效、可扩展**的基础。

### Specifications As the Source of Truth（p27）

> [!info] 建议复习原书图表：第 27 页 - 图 1-3 Specifications as the Source of Truth
> 核心结论：规格位于流程中心，驱动实现、验证与文档；反馈可以回流到规格，但**规格始终是权威参照**。语料仅含图注与标记「1-3」，图像未随文本提供，结论据图注与相邻正文概括。

- 规格以精确、共享的方式描述期望行为、规则与约束；代码、测试、文档**不独立定义系统**，而是从同一规格派生的产物，因此彼此一致。
- 图中箭头方向即事实来源方向：规格 → 实现 / 验证 / 文档；来自代码或测试的反馈可能导致规格更新，但规格始终是 source of truth。
- 这保证变更是**有意图、可追溯、与原始业务意图对齐**的。

### Benefits of Spec-Driven Development（p28）

六项收益一览（细节见下方各小节）：

| 收益 | 机制 | 一句话结论 |
|---|---|---|
| Alignment with Business | 规格用自然语言写，所有干系人可读 | 提前对齐意图，避免「正确解决错误问题」 |
| Reduced Rework | 写 use case / 验收标准时提前暴露歧义 | 改规格远比改代码 + 测试 + 文档便宜 |
| Maintainability | 变更从规格开始，再一致派生 | 变更可预测、可控，不必翻代码猜影响 |
| Living Documentation | 规格进版本控制，随行为变化更新 | 文档 by design 保持最新 |
| Efficiency | 工具 / AI 自动生成脚手架、样板、测试桩 | 人专注架构、业务逻辑、边界、质量 |
| Modernization Ready | 规格技术无关，可复用为新栈基础 | 保护业务知识免受技术 churn |

#### Alignment with Business（p28）

- 规格用自然语言（非编程语言）书写，所有干系人都能读、能懂、能跟上。
- 需求、use cases、Entity Model 描述系统「做什么」与「为什么」。业务干系人可**早期评审**、确认意图、给出反馈。
- 减少误解，避免「为错误的问题构建正确的解」。

#### Reduced Rework（p28）

- 规格先行 → 很多错误在实现前就被发现：歧义规则、缺失场景、错误假设在写 use case 与验收标准时即暴露。
- **改规格的成本远低于事后改代码、测试、文档**；问题检测前移，显著减少返工与后期意外。

#### Maintainability（p28）

- 系统不断变化；spec-driven 中变更**从规格开始，而非代码**。需求或业务规则变化时先更新相关规格，再一致地重生成 / 适配代码、测试、文档。
- 变更可预测、可控；团队以最新规格为起点，而不是在代码里挖掘影响范围。

#### Living Documentation（p29）

- 多数项目文档过时，是因为手工编写且与代码分开维护。这里规格是开发流程的一部分并存入版本控制，行为一变就更新。
- 代码与测试从规格派生 → 文档 **by design** 保持最新，成为反映系统真实状态的 **living documentation**。

#### Efficiency（p29）

- 减少重复、低价值工作：清晰规格让工具与 [[AI agent]] 自动生成 scaffolding、boilerplate code、test stubs；开发者聚焦架构、业务逻辑、边界情况与质量。
- 结果：更快开发、更好一致性、更少错误（复杂 / 长周期项目尤甚）。此外，清晰规格改善沟通、减少混乱，并提供无歧义的 source of truth。

#### Modernization Ready（p29）

- 行为、规则、领域概念被记录在**技术无关**的规格里 → 系统不紧耦合于特定框架 / 语言 / 平台。
- 需要新栈时（legacy → 现代架构），既有规格可直接作为基础；不必从旧代码逆向工程业务逻辑，而是用新工具 / 框架 / AI agent 从规格重新生成系统。
- 规格稳定、实现可变 → 降低现代化风险与成本，保护业务知识免受技术 churn，长期演进无需推倒重来。

### Misconceptions（p30）

| 误解 | 反驳 | 本质 |
|---|---|---|
| Specs Slow Us Down | 澄清需求、修正误解、纠正错误实现的时间本来就在花，只是被前移 | 前移更便宜，减少返工与打断 |
| Specs Are Just Documents | 规格是**可执行工件**，驱动代码生成、测试创建与验证 | 是系统的活跃部分，非静态文本 |
| We Have No Time | 时间已花在澄清会议、调试隐藏规则、反复向新人解释上 | 不增加工作，只是把工作移到开头 |

#### Specs Slow Us Down（p30）

- 常见信念：先写规格增加开销、拖慢开发。实际相反。
- 团队总在花时间澄清需求、修正误解、纠正错误实现；spec-driven 只是把这项工作**移到更早、更便宜的节点**。
- 编码前解决开放问题 → 避免返工、减少打断、开发流更顺畅。

#### Specs Are Just Documents（p30）

- 误解：规格只是文档。实际：规格是 **executable artifacts（可执行工件）**。
- use cases、需求、验收标准充当工具与 AI agent 可解释的契约，驱动代码生成、测试创建与验证。
- 规格成为系统的**活跃部分**，而不是很快过时的静态文本。

#### We Have No Time（p30）

- 团队常说「没时间写规格」。真相：时间**已经在花**，只是更隐蔽——澄清行为的会议、理解隐藏规则的调试、向新人反复解释。
- spec-driven 不增加额外工作，只是把工作移到开头，从而降低总体投入、形成长期节省。

### Why This Matters Now（p31）

- 生成式 AI 让「几天的功能」变成「几分钟」，但当意图不清时，更快编码 = 更大风险；AI 会在需求模糊或错误时自信生成代码 → **比以前更快地构建错误方案**。
- 现代化项目说明「速度」不是主要问题：真正的挑战是理解随时间累积的业务规则、约束与决策。没有清晰规格，AI 生成代码只是给本已复杂的系统再叠一层。
- spec-driven 在自动化开始**之前**让意图显式化，从而提供必要结构。AI 时代，清晰规格**不是可选项**，而是让 AI 安全、有效、规模化使用的基础。

### Key Takeaways（p31）

- Code-first 常导致脆弱系统，难以理解、修改、现代化。
- Spec-driven 把规格置于流程中心，作为**主要事实来源**。
- AI 的进步让 [[可执行规格]] 落地：代码、测试、文档可直接从清晰意图派生。
- 收益：更好的业务对齐、更强的可维护性、更高的整体效率。

#### 复习检查清单

- [ ] 1. 用自己的话解释 balcony architecture，以及为什么「代码不是事实」。
- [ ] 2. 作者 vibe coding 志愿者管理系统的 aha 时刻具体是什么？他失去了什么？
- [ ] 3. 三个轻量工件分别是什么？System Use Cases 扮演什么角色？
- [ ] 4. 三类需求（Functional / Non-functional / Constraints）各自定义与例子是什么？
- [ ] 5. 列出 code-first 至少四个长期问题及其根因。
- [ ] 6. 图 1-1 想说明的核心结论是什么？
- [ ] 7. spec-driven 的一句话核心是什么？代码角色发生了什么转变？
- [ ] 8. 登录示例中 use case、entity model、验收标准分别写了什么？
- [ ] 9. User story 与 system use case 的本质区别是什么？
- [ ] 10. Agile「留下了什么缺口」？AI-UP 如何补上？
- [ ] 11. model-driven development 为什么失败？80/20 断点指什么？
- [ ] 12. 图 1-3 中箭头方向代表什么？反馈如何回流？
- [ ] 13. 六项 benefits 分别是什么？各用一句话说明机制。
- [ ] 14. 三条 misconceptions 分别是什么？作者如何逐条反驳？
- [ ] 15. 为什么「更快的 AI 编码」反而让清晰规格更必要？
- [ ] 16. 本章 Key Takeaways 的三条核心结论是什么？

---

## 第 2 章 The AI Unified Process in a Nutshell（p32）

> [!abstract] 本章主线
> [[AI Unified Process]] 受 [[RUP]] 启发但为现代工作流重设计：以规格为唯一事实来源，用少量工件、持续迭代、AI 辅助精化，取代重型建模。给出五原则、三工件、五步生命周期与三者「现在才可行」的原因。

### Why a Process at All?（p32）

- 现代开发仍受需求不清、规格缺失之苦；Agile 提升了速度，却没解决意图碎片化、过时的问题。
- AI 能快速生成代码，但没有精确规格，它只是**更快地生成错误的东西**。
- AI-UP 的解答：让规格成为**单一事实来源**，从而带来结构。
- 它受 [[RUP]] 启发，但为现代工作流重设计：**没有重型建模**，只有简单工件、持续迭代、AI 辅助精化。

### Core Principles of the AI Unified Process（p33）

五条原则（外加一张总图）一览：

| 原则 | 核心要求 | 关键判据 |
|---|---|---|
| Executable Specifications | 规格写到可直接驱动自动化 | 「可读」不算完成，要精确可生成代码 / 测试 / 验证 |
| Minimalism | 只创建真正需要的工件 | 每个工件必须增加清晰性或支撑自动化，否则删掉 |
| Traceability by Design | 从一开始内建可追溯性 | 稳定唯一 ID 贯穿工件、代码、测试、commit |
| AI Collaboration | AI 辅助，人类掌控 | AI 在规格边界内工作，人类始终评审与决策 |
| Version-Controlled Everything | 一切进 Git | 每次变更可见、可评审、可回滚 |

#### Executable Specifications（p33）

- 规格按「可直接用于自动化」来写：**只是可读不算完成**，必须精确到位，能驱动代码生成、测试脚手架或验证。
- System use cases 以清晰步骤与结果描述**可观察的系统行为**，因此适合作为可执行契约。
- 可执行性**不要求形式化语言**：结构化文本、清晰意图、无歧义行为即可。

#### Minimalism（p33）

- 只创建真正需要的工件；每个工件必须增加清晰性或支撑自动化，否则不应存在。
- 聚焦**三个核心工件并固定顺序**：requirements → entity model → system use cases。
- 避免文档过载、保持低维护成本；让 AI-UP 易采用、可持续。

#### Traceability by Design（p33）

- [[traceability]] 从一开始就内建：需求与 use cases 使用**稳定且唯一的 ID**，这些 ID 被跨工件、代码、测试、commit 引用。
- 形成「业务意图 → 实现 → 再回到意图」的清晰路径；追溯不是事后由工具补上，而是从规格书写与链接方式中自然涌现。

#### AI Collaboration（p34）

- AI 辅助工作，但**人类保持掌控**：AI 可汇总工作坊结果、起草需求、扩展为 use cases、检查一致性。
- 清晰规格降低歧义并有效引导 AI：AI 不再靠猜，而是在规格定义的**显式边界**内工作。
- **人类始终评审并最终决定**。

#### Version-Controlled Everything（p34）

- 所有 AI-UP 工件像源码一样放进 Git。需求、实体模型、use cases 随实现共同演进。
- 每次变更可见、可评审、可回滚 → 防止文档过时，支撑自动化、协作与长期可维护性。
- 合起来：规格成为**活的、可执行的契约**，在不引入重流程 / 复杂工具的前提下指导开发。

#### The AI Unified Process Diagram（p34）

> [!info] 建议复习原书图表：第 34–35 页 - 图 2-1 The AI Unified Process
> 核心结论：AI-UP 是**持续过程**，不是线性阶段——团队在短周期内迭代：specify（需求 / 实体模型 / use cases）→ 用 AI 生成代码 / 测试 → 对照规格 validate → 团队 review → 同时 refine 规格与实现。语料仅含图注「Figure 2-1」与标记「2-1」，图像未随文本提供，结论据相邻正文概括。

![[Pasted image 20261222093426.png]]
### The AI Unified Process Artifacts（p36）

三件核心工件合称 **Specification Core**：

| 工件 | 用途 | 稳定 ID / 形式 |
|---|---|---|
| Requirements Catalog | 捕获意图 | FR-### / NFR-### / C-### |
| Entity Model | 描述领域 + 保证共享语言 | Mermaid / PlantUML，实体名即引用 |
| System Use Cases | 定义行为 | UC-xxx，独立 Markdown 文件 |

#### Requirements Catalog（p36）

- 需求以轻量表格存储，带稳定 ID；三类：
  - **Functional Requirements（FR-###）**：系统能力与面向用户的行为。
  - **Non-Functional Requirements（NFR-###）**：性能、可用性、安全等质量属性。
  - **Constraints（C-###）**：强制边界，如技术选型、架构规则、法规。
- 每条需求有稳定 ID → 形成「意图 → 规格 → 代码 → 测试」的 [[traceability]] 链。
- Functional Requirements 通常写成 [[用户故事]]（捕获业务意图），再由 [[use case]] 扩展为可执行规格。

#### Entity Model（p37）

- 定义核心领域概念及关系，捕获系统的「名词」，为需求与 use cases 提供共享结构。
- 刻意保持简单，聚焦要事而非技术细节；同时充当 **glossary（术语表）**。
- 用 **diagrams-as-code**（如 [[Mermaid]]、[[PlantUML]]）可视化，轻量易读易维护。
- 实体名在需求与 use cases 中一致使用 → **隐式可追溯性**，无需额外 ID；帮助人类与 AI 理解行为与领域数据的关系。

#### System Use Cases（p37）

- 以结构化、可观察的方式描述行为：actor 交互时系统做什么，含主流、备选流、错误情形 → 行为显式化，而非藏在代码或便签里。
- 每个 use case 回链一个或多个需求，并按名字引用相关实体 → 打通业务意图、领域概念、系统行为。
- 是 AI-UP 的**主可执行规格**，为 AI 与开发者生成代码、测试、验证提供所需精度。
- 每个 use case 有稳定 **UC-xxx** ID，存为独立 Markdown 文件：小、聚焦、版本控制、易评审演进。

#### User Stories vs. System Use Cases（p38）

| 维度 | User Stories | System Use Cases |
|---|---|---|
| 职责 | 捕获业务意图（why） | 定义系统行为（what / how 表现） |
| 形式 | 「As a … I want … so that …」 | flows / conditions / results |
| 特点 | 短、易读、适合早期讨论 | 精确、可执行、供生成与验证 |
| 在 AI-UP 中 | express intent，开启对话 | define behavior，把对话形式化为契约 |

> [!warning] 易错点（原文笔误）
> p38 原文写「This format helps stakeholders' express goals」——`stakeholders'` 应为 `stakeholders`（多余撇号），不影响语义。

### Version Control and Traceability（p38）

- 所有 AI-UP 工件都是以 Markdown 存于 Git 的文件，ID 稳定，形成追溯链。
- **ID 格式（p39）**：FR-###（功能）、NFR-###（非功能）、C-###（约束）、UC-###（系统 use case）→ 跨规格、代码、测试的持久链接。

#### Version Control Practices（p39）

- 全部工件以纯 Markdown 存于 Git 仓库 → 规格成为日常开发流程的一部分，与源码同等纪律对待；Markdown 人类可读、易 diff、工具与 AI 支持好。
- 典型目录结构：

```text
/specs
  entity_model.md
  requirements_catalog.md
  use_cases.puml
  /usecases
    UC-001_assign_task.md
    UC-002_complete_task.md
```

- 该结构让工件易查找，支撑「需求 → 实体模型 → 系统 use cases」的清晰流转。
- Git 版本化规格的收益：
  - 每次变更的完整历史（谁、在何时、改了什么、为什么）。
  - 易分支与合并，团队可协作演进规格。
  - commit、PR 与规格更新直接关联。
  - AI 工具可分析 diff，检测不一致、过时行为或缺失更新。

### Traceability（p40）

- [[traceability]] 确保**每个行为都能回链到意图**，把干系人想要的东西与系统实际做的事连接起来；它不是事后 / 手工活动，而是从一开始内建于规格结构。
> [!info] 建议复习原书图表：第 40–41 页 - 图 2-2 Traceability Map
> 核心结论：追溯路径双向可达——从 user goal → 链接的 Use Case → 相关代码与测试；反向亦然，代码一变即可看出哪些行为与业务意图受影响。语料仅含图注「Figure 2-2」与标记「2-2」，图像未随文本提供，结论据相邻正文概括。
- 通过稳定引用实现：
  - 每个 system use case 列出相关需求 ID。
  - 实体在 use case 内按名字引用。
  - 测试与代码注释回链到 use case ID。
- 链接显式且机器可读 → [[AI agent]] 可自动：验证覆盖率 / 检测缺失实现；代码演进时识别过时规格；生成追溯矩阵或合规报告。
- 轻量却强大：让代码可回溯到原始意图，使规格、实现、业务目标持续对齐。


![[Pasted image 20261219213245.png|590]]

### The AI Unified Process Life Cycle（p42）

> [!info] 建议复习原书图表：第 42 页 - 图 2-3 AI Unified Process Life cycle
> 核心结论：生命周期是五步短循环（Specify → Generate → Validate → Review → Refine），没有阶段与交接，只有持续学习与改进。语料仅含图注「Figure 2-3」与标记「2-3」，图像未随文本提供，结论据相邻正文（p43）概括。

![[Pasted image 20261222094122.png|434]]

| 步骤 | 做什么 | 要点 |
|---|---|---|
| **Specify** | 捕获意图与结构：更新需求目录、精化 use cases、调整实体模型 | 目标不是完备，而是「足够清楚描述下一步」；简单结构化语言，人 / AI 都懂 |
| **Generate** | AI 以规格为输入生成代码脚手架、测试桩、图 | 重速度与一致性；生成物是起点而非终稿，反映当前规格 |
| **Validate** | 用规格校验生成及既有代码；测试验证 use case 流与业务规则 | 可在 CI 中自动化，保证代码 / 规格变更不破坏既定行为 |
| **Review** | 人类评审规格与生成物：正确性、可读性、架构质量 | AI 辅助，但决策、权衡、最终批准由人负责 |
| **Refine** | 据 validate / review 反馈同时更新规格与代码 | 消歧义、澄清规则、补边界；任何东西都不孤立修改 |

> [!note] 循环效果
> 生命周期不断重复：每迭代一次，规格更精确、实现更稳定、误解与返工风险更低。

### How the AI Unified Process Compares to Rational Unified Process（p44）

> [!info] 建议复习原书图表：第 44 页 - 表 2-1 RUP vs. AI Unified Process
> 核心结论：概念上一一对照——RUP 重（UML 文档、重型工具、四阶段、多工件多角色、人工一致性检查），AI-UP 轻（结构化规格、Git/docs-as-code、持续迭代、精简互联工件、ID 内建追溯、AI 辅助、低门槛增量采用）。


> [!warning] 原文表格提取残缺
> 语料中的表 2-1 文本被 PDF 提取打散（出现孤立字母 S、H、A、P、E、L、R 及断裂词 "diagram-as-­"、"Four phases (Inception, … Transition)"）。下表为**基于可辨识片段 + 相邻正文的谨慎重构**，个别单元格（如 RUP 的 Tools、AI-UP 的 Style 值）原文残缺，复习时请核对原书 p44 表格。

| 方面 | Rational Unified Process（RUP） | AI Unified Process |
|---|---|---|
| Style | UML documents（UML 文档） | 结构化规格（原文该格残缺） |
| Tools | 重型建模工具（原文该格残缺） | Git、docs-as-code、diagram-as-code |
| Structure | 四阶段（Inception、Elaboration、Construction、Transition） | 持续迭代（Continuous iteration） |
| Artifacts | Many artifacts and roles（多工件多角色） | Minimal, interconnected artifacts（精简互联工件） |
| Consistency | 人工一致性检查（manual consistency checking） | 通过 ID 内建的 [[traceability]]（Built-in through ID） |
| AI assistance | 无 | 增量采用、低入门门槛（Incremental, low barrier to entry） |

### Why the AI Unified Process Works Now（p45）

> [!abstract] 三因素
> 作者直言：AI-UP **20 年前行不通**——spec-first 的思想早已存在，但环境未就绪。今天有三项根本变化让它可行且有效。

1. **AI Can Interpret Structured Natural Language**：现代 AI 能高精度理解结构化自然语言；用简单精确散文写的需求与 use cases 不再只给人看，[[AI agent]] 可读、可推理、可作为生成与验证输入 → 摆脱难写、难维护、与开发脱节的 UML 等重型形式化建模语言。
2. **Automation Is Ubiquitous**：CI pipelines、自动化测试、质量检查已是几乎每个项目的标配。AI-UP 把规格直接接入这些工作流：每次变更都能自动校验规格、检查一致性、与代码比对 → 规格成为活工件而非静态文档。
3. **Lightweight Tools Replace Heavy Modeling**：用开发者日常已在用的工具替代专门建模工具——
   - Doc-as-Code：[[Markdown]] 或 AsciiDoc。
   - Diagram-as-Code：[[PlantUML]] 与 [[Mermaid]]。
   - 版本控制：追踪与协作。
   - AI assistants：生成、验证、重构。
   
   这些工具简单、基于文本、易集成，降低门槛，支持增量采用。

> [!note] 经济学改变
> 三者共同改变了规格的「经济学」：[[可执行规格]] 不再昂贵，即使小团队、快节奏项目也能实用、可得、可持续。

### Summary（p46）

- AI-UP 为 [[Spec-Driven Development]] 提供简单而强大的结构：清晰与纪律，但不引入不必要的复杂。
- 明确的原则规定规格如何书写、版本化、充当可执行契约 → 意图在实现前被捕获并长期可见。
- 三个核心工件：Requirements（意图）、Entity Model（领域 + 共享语言）、System Use Cases（行为），构成完整而轻量的规格集。
- 迭代生命周期让规格与实现对齐：specify / generate / validate / review / refine 短循环，**没有阶段与交接**，只有持续学习改进。
- 内建 [[traceability]] 连接一切：稳定 ID 链接需求、use cases、代码、测试 → 易知「为何存在、影响什么、需求变了要改什么」。
- 务实且 AI-ready：规格用 AI 可读的结构化自然语言书写，AI 辅助生成与验证，**人类掌控决策与质量**。
- 下一章：把概念变成真实规格，附带可直接用于项目的示例、模板与图。

#### 复习检查清单

- [ ] 1. 为什么需要一个 process？没有精确规格时 AI 生成会怎样？
- [ ] 2. 五条核心原则分别是什么？各自的关键判据是什么？
- [ ] 3. Executable Specifications 中「可执行」的准确含义是什么？需要形式化语言吗？
- [ ] 4. Minimalism 的三个核心工件按什么固定顺序排列？
- [ ] 5. Traceability by Design 为什么是「内建」而非「事后补」？
- [ ] 6. AI Collaboration 中人类与 AI 的职责边界在哪里？
- [ ] 7. 图 2-1 展示的循环包含哪五步？是线性的吗？
- [ ] 8. 三个工件（Specification Core）分别是什么？各自作用？
- [ ] 9. 三类需求 ID（FR-### / NFR-### / C-###）各代表什么？use case 的 ID 格式呢？
- [ ] 10. Entity Model 为什么能实现「隐式可追溯性」？用了哪些 diagrams-as-code？
- [ ] 11. User Stories 与 System Use Cases 的职责区别是什么？
- [ ] 12. 写出典型的 /specs 目录结构，并说明 Git 版本化规格的四项收益。
- [ ] 13. 图 2-2 的追溯链如何双向导航？AI 能基于它做哪三件事？
- [ ] 14. 生命周期五步中 Specify 的目标为什么是「足够清楚」而非「完备」？
- [ ] 15. Validate 步骤为什么能放进 CI？Review 步骤为什么不能省？
- [ ] 16. AI-UP 与 RUP 的六方面对比分别是什么？
- [ ] 17. 为什么作者说 AI-UP「20 年前行不通」？三项根本变化是什么？
- [ ] 18. 本章 Summary 的六条结论中，哪条强调「人类掌控决策与质量」？

## 第 3 章 From Requirements to Specs（p47）

> [!abstract] 本章主线
> 规格驱动开发的第一步，是把工作坊里非正式、易变、甚至互相矛盾的对话，变成**可评审、可版本化、可演进**的书面规格。[[AI Unified Process]] 用三件核心制品承接这一步：[[需求工程|Requirements]]（系统必须达成什么 + 约束）、[[实体模型]]（领域概念与共享语言）、[[系统用例]]（具体、可观察的行为步骤）。三者合起来就是**可执行规格套件**——足够精确以驱动开发与 AI，又足够轻量以保持可读可维护。AI 负责总结、提取、结构化，人负责意图、正确性与最终批准。

> [!tip] 本章定位
> 第 3 章回答「规格长什么样、怎么写出来」；第 4 章回答「怎样写到一个字都不用猜」。本章的产出（需求目录、实体模型、系统用例）是第 4 章「可执行化」的原料。

### From Ideas to Specifications（p47）

- 每个项目都始于对话：干系人抛出目标、想法、顾虑、有时互相矛盾的期望；这些输入**非正式、不稳定、频繁变化**。
- SDD 的第一项任务：把原始输入转成**清晰规格**，使其可评审（reviewed）、可版本化（versioned）、可随时间演进（evolved）。
- 从「讨论」到「书面规格」的转变，**在写代码之前**就建立共识、消除歧义。

| 三件核心制品 | 回答的问题 | 作用 |
|---|---|---|
| Requirements（[[需求工程]]） | 系统必须达成什么、适用哪些[[约束]] | 业务目标与边界 |
| Entity Model（[[实体模型]]） | 领域里的「名词」是什么 | 建立共享语言，取代术语表 |
| System Use Cases（[[系统用例]]） | 系统如何以具体、可观察的步骤行动 | 成为驱动代码/测试/校验的主规格 |

> [!note] 关键结论
> 三者合称 **executable specification suite（可执行规格套件）**：精确足够指导开发者与 AI 工具，简单足够保持可读可维护。代码、测试、文档由此**一致地生成与校验**。

### Gathering Requirements with the Help of AI（p48）

> [!abstract] 分工边界
> 工作坊仍是领域知识的主来源；AI 的角色**从工作坊之后才开始**。直接的人人互动（业务专家 ↔ 开发团队）才是洞见的主要产生地，工具无法替代。

- **工作坊方法**：[[领域故事讲述|Domain Storytelling]]、[[事件风暴|Event Storming]]——让工作流可见、暴露[[业务规则]]、高亮异常、浮现干系人真正使用的术语，建立工具无法单独产生的**共享心智模型**。
- **AI 的输入**：transcripts（逐字稿）、notes（笔记）、白板照片、已记录的故事。
- **AI 的产出**：总结讨论、提取候选需求、识别规则与约束、把结果结构化成需求目录 / 实体模型 / 用例的**初稿**。
- **人的责任**：评审、纠正、批准最终规格。AI 减少手工劳动、加速整合，但最终规格由团队负责。

> [!warning] 易错点
> 不要把「AI 结构化得快」误当成「AI 可以负责正确性」。AI 无法为意图（intent）、正确性、共享理解负责——只有团队能。

#### AI-Assisted Requirement Capturing（p48）

需求捕获从工作坊产出开始。这类工作坊是协作式发现（discovery）会话，常受[[领域驱动设计|DDD]]启发：

| 格式 | 关注点 |
|---|---|
| [[领域故事讲述|Domain Storytelling]] | 干系人把日常工作描述为**一连串动作**（sequences of actions） |
| [[事件风暴|Event Storming]] | 在时间线上探索**领域事件、命令、策略**（domain events, commands, policies） |

**四步流水线**（原文 p49 明确顺序）：

1. **总结（Summarization）**：AI 把原始材料浓缩成清晰可读的陈述列表；删冗余解释、缩短长讨论、保留核心信息。产出：候选需求 + 观察项，不丢上下文。
2. **提取（Extraction）**：AI 分析总结后的文本，区分目标与具体规则，侦测质量期望（性能/安全），高亮显式或隐式约束，确保非功能方面与边界不被漏掉。
3. **分类（Classification）**：把提取项分组为 [[功能需求]]、[[非功能需求]]、[[约束]]；每项分配稳定 ID，放入[[需求目录]]，使其可追溯、可用于后续写用例与测试。
4. **（人工）评审**：见下一节，是整个流程**最关键**的一步。

> [!info] 建议复习原书图表：第 49 页 - Figure 3-1 Requirements Capturing
> 语料中只有图注、无图像内容（PDF 文本层未提取到图）。核心结论：**需求捕获是「工作坊 → 总结 → 提取 → 分类」的流水线**，AI 承接中间三步，人负责工作坊与最终评审。

![[Pasted image 20261222095338.png|499]]
#### Human Review As the Critical Quality Gate（p50）

> [!note] 核心考点：人工评审不可选
> 这是整个 AI 辅助需求流程中**最关键**的一步。AI 能高效总结、提取、结构化，但**不能**为正确性、意图、共享理解负责。评审不是校对（proofreading），而是**刻意的对齐（deliberate alignment）**：确认书面需求真正反映「讨论过、达成同意、意图表达」的内容，分歧在当下解决——此时修复成本最低。

评审时的具体动作：

- 合并重复项（duplicates merged）
- 消解矛盾（contradictions resolved）
- 补上缺失规则（missing rules added）
- 重写含糊措辞（unclear/ambiguous wording rewritten）
- 挑战假设、把意图显式化（assumptions challenged, intent made explicit）

**跳过或草率评审的五种典型后果**（原文逐条列出，p50–p51）：

| 后果 | 机制 |
|---|---|
| **错误信心** False confidence | 规格看起来结构化、专业，却含细微误解；因已被写入文档并被默认信任，后期更难发现 |
| **隐藏矛盾** Hidden contradictions | AI 保留不同工作坊输入中的冲突陈述；冲突流入用例、测试、代码，造成行为不一致 |
| **行为含糊** Ambiguous behavior | 人类本会在对话中澄清的模糊措辞留在规格里；AI 仍会据此生成代码，但每次生成对歧义的解释可能不同 |
| **错位的自动化** Misaligned automation | AI agent 严格照书面规格执行；规格错/不全/不清，自动化就**更快、更大规模**地稳定产出错误结果 |
| **共享理解流失** Loss of shared understanding | 工作坊的真正价值是讨论中形成的共享心智模型；不评审，这份理解进不了书面制品，知识仍隐式且脆弱 |

**评审后需求集应满足的五条判据**（p51）：

1. 正确且无歧义（Correct and unambiguous）
2. 共享且已达成一致（Shared and agreed upon）
3. 内部一致（Internally consistent）
4. 可评审、可版本控制（Reviewable and version-controlled）
5. 可安全用作用例、测试与 AI 驱动代码生成的输入（Safe to use as input）

> [!warning] 反直觉结论
> 没有人工评审，[[Spec-Driven Development]] 会**退化成「自动化的猜测」（automated guesswork）**；有了它，规格才成为 AI Unified Process 其余部分可安全依赖的稳定基座。

#### Example Requirements Catalog（p52）

每条需求获得**唯一且不可变**的 ID（遵循第 2 章约定），ID 支撑跨用例、代码、测试的[[可追溯性]]。

| ID | Title | Description |
|---|---|---|
| FR-001 | Task Assignment | Tasks can be assigned so that work can be distributed. |
| NFR-001 | Task Response Time | Task operations must complete in under one second. |
| C-001 | Platform Constraint | Backend must run on Java 21 and PostgreSQL. |

> [!warning] 语料 OCR 损坏（Table 3-1）
> 语料把该表的 ID/标题打散成「FR / A / Task A / N R / Task R / C-001 / P」等碎片。上表 ID 由同章「Linked Requirements: FR-001, NFR-001, C-001」与元数据示例交叉确认；NFR-001 的「under one second」在第 4 章 p68 再次出现。描述文字为按语义补全，**请以原书为准**。

> [!note] 三类需求的区分
> [[功能需求]]=系统要做什么；[[非功能需求]]=做得多好（如响应时间 < 1 秒）；[[约束]]=不可协商的技术/平台边界（如 Java 21 + PostgreSQL）。分类的目的之一是让非功能方面与边界不被遗漏。

### Entity Models As Foundations（p52）

- [[实体模型]]定义系统的**名词**，为需求与系统用例提供共享语言。
- 在 AI Unified Process 中，实体模型**取代传统术语表（glossary）**：每个实体名就是一个领域术语，可选简短描述澄清含义、避免误解。
- 系统用例与需求**按名字引用实体**，术语一致性自动维持，无需单独维护术语表。
- 效果：规格保持精简（minimal），同时为人类与 AI 工具提供清晰词汇。

> [!info] 建议复习原书图表：第 53 页 - Figure 3-2 Entity Model
> 语料中只有图注、无图像内容。核心结论：**实体模型是「共享语言中枢」**——用例与需求按名字引用实体，从而测试与实现使用相同术语，避免同一概念多种叫法。

**两个实体的属性与校验规则**（Table 3-2 / Table 3-3，p53）：

**User 实体属性**

| Attribute | Data type | Length | Validation rules |
|---|---|---|---|
| ID | UUID | 36 | Required, unique, immutable |
| name | String | 100 | Required, not empty |
| email | String | 255 | Required, unique, valid email format |
| active | Boolean | – | Required, default true |

**Task 实体属性**

| Attribute | Data type | Length | Validation rules |
|---|---|---|---|
| ID | UUID | 36 | Required, unique, immutable |
| description | String | 500 | Required, not empty |
| dueDate | Date | – | Optional, must be today or in the future |
| Status | Enum | – | Required, allowed values: OPEN, ASSIGNED, DONE |

**实体简述**（原文）：

- **User**：A registered person who can create and be assigned tasks.（可创建任务、可被分配任务的注册用户）
- **Task**：A unit of work with a description, due date, and status.（带描述、截止日期、状态的工作单元）

> [!tip] 记忆锚点
> 这套详细度「简单但精确」：足以支撑**校验（validation）、数据库设计、AI 辅助生成**。注意 `active` 默认 true、`Status` 枚举只有 OPEN / ASSIGNED / DONE 三个值——第 4 章的业务规则 BR-012/BR-013 正是围绕它们展开。

#### From Requirements to System Use Cases（p54）

- [[功能需求]]在**高层**表达用户意图：用户想达成什么，不定义详细行为。
- [[系统用例]]把这层意图**展开为结构化、可测试的行为**。

| 层级 | 示例 |
|---|---|
| Requirement | FR-001: User can assign a task.（用户能分配任务） |
| Use Case | UC-001: Assign Task（分配任务） |

- 用例描述**具体交互步骤、备选情形、错误情形**，是驱动代码、测试、校验的主可执行规格。

> [!note] 分工一句话
> 需求说「为什么/要什么」，用例说「怎么做、有哪些岔路、结果如何验证」。

### Writing Clear Use Cases（p54）

- 一个 [[系统用例]]描述**外部 actor 与系统之间的一次交互**，且该交互导向一个**有意义的结果**。

> [!warning] 易错点
> 「一次交互 = 一个有意义的成果」。若一个用例塞进多个目标，就拆成多个用例（见 Writing Good Flows 的「One goal per use case」）。

#### Use Case Diagram（p54）

- AI Unified Process 用 **UML [[用例图]]** 从用户视角展示系统范围。
- **用 PlantUML 写，不用 Mermaid**——因为 Mermaid 没有用例图类型。好处：可存入 Git、可在 PR 中评审、可一致地重新生成。
- [[用例图]]给出「哪些 actor 与系统交互、系统有哪些能力」的快速总览，**不进入工作流细节**。

| 视角 | 回答的问题 | 载体 |
|---|---|---|
| [[用例图]] | 「系统提供什么」一目了然 | PlantUML 图 |
| 每个系统用例 UC-### | 主流程 + 备选流 + 异常的详细可测试行为 | 规格文件 |

- 实践中，图常**由用例列表生成或更新**，从而与规格文件保持对齐。

> [!info] 建议复习原书图表：第 55 页 - Figure 3-3 Use Case Assign Task
> 语料中只有图注、无图像内容。核心结论：**图回答「what the system offers」，用例回答「how it behaves in detail」**；二者互补，图从用例列表派生以保持同步。

### Structure of a System Use Case（p55）

[[系统用例]]的字段结构（Table 3-4，p55–p56）——这是第 4 章「把每部分写可执行」的骨架：

| Field | Purpose |
|---|---|
| ID | 唯一标识（如 UC-001），提供稳定[[可追溯性]] |
| Title | 目标的简短描述 |
| Actor(s) | 与系统交互的外部角色 |
| Goal | 预期结果（expected outcome） |
| Status | Draft / Reviewed / Approved |
| Preconditions | 交互**开始前**必须为真的条件/状态 |
| Trigger | 启动交互的事件（event that starts the interaction） |
| Main Success Scenario | 主成功路径的逐步步骤 |
| Alternate Flows | 仍以成功结束的变体（variations that still end in success） |
| Exception Flows | 失败或错误路径（failures or error paths） |
| Postconditions | 交互成功完成后必须为真的条件/状态 |
| Business rules | 约束行为的规则，可被多用例引用 |
| Linked requirements | 关联的 FR / NFR / C |

> [!warning] 语料 OCR 损坏（Table 3-4）
> 语料中 Trigger、Main Success Scenario、Business rules、Linked requirements 四行被压成「E M O」「M O A」「R」「I R N R」等碎片；上表对应文字按上下文语义补全，**请以原书为准**。其余字段（ID/Title/Actor/Goal/Status/Preconditions/Alternate/Exception/Postconditions）原文清晰。

> [!note] 结构即测试性
> 第 3 章 Summary 明确：正是这个结构让用例**可测试**——[[前置条件]]定义起点、主流程描述成功路径、备选/异常流描述变体与失败、[[后置条件]]定义可观察结果，合起来就是明确的[[验收标准]]。

### Example Use Case（p56）

原文完整用例模板（UC-001 Assign Task，p56–p57）——**逐字保留**，作为后续「好写法」的对照基准：

```text
Use Case: UC-001 Assign Task
Actor: User
Goal: Assign a task to another active user
Status: Documented
Preconditions:
  - User is authenticated
  - Task exists and is unassigned
Trigger:
  - User selects "Assign Task"
Main Flow:
  1. System displays the task details and list of active users.
  2. User selects a target user.
  3. System validates the target user is active.
  4. System assigns the task.
  5. System notifies the target user and confirms success.
Alternate Flow:
  3a. Target user is inactive
Exception Flow:
  4a. Database unavailable
Postconditions:
  - Task is assigned to the selected active user.
  - Target user is notified.
Linked Requirements: FR-001, NFR-001, C-001
```

> [!warning] 原文状态值不一致
> 示例用例写 `Status: Documented`，但 Table 3-4 规定状态取值为 `Draft / Reviewed / Approved`。原文未解释这一差异，复习时留意，别把 `Documented` 当成合法枚举值。

> [!note] 对照要点
> 备选流 `3a` 指向主流程第 3 步（验证 active），异常流 `4a` 指向第 4 步（分配）——这正是 Writing Good Flows 强调的「引用步骤号」；后置条件只有成功态，第 4 章会补上失败态。

### Activity Diagram of the Main Flow（p57）

- 主流程可进一步画成 [[活动图]]（Activity Diagram），把主成功场景的步骤可视化为顺序活动。

> [!info] 建议复习原书图表：第 58 页 - Figure 3-4 Activity Diagram of Main Flow
> 语料中只有图注、无图像内容。核心结论：**图把「主流程的有序可观察步骤」画出来**，让 actor 动作与 system 响应的交替节奏一目了然；它是文本用例的可视化补充，不替代文本规格。

![[Pasted image 20261223100302.png|448]]
### Writing Good Flows（p59）

写出好流程的四条建议（原文逐条）：

| 建议 | 具体做法 | 反例/后果 |
|---|---|---|
| **步骤可观察** Keep steps observable | 每步描述从系统外部**可见或可验证**的东西；写系统做什么/显示什么，不写怎么实现 | 内部实现细节不可测 |
| **主动语态** Use active voice | 明确谁执行：「System displays …」「User selects …」 | 含糊措辞对人类和 AI 都造成歧义 |
| **引用步骤号** Reference step number | 备选流/异常流必须指回**分岔的准确步骤** | 无法判断哪个条件改变了正常行为 |
| **一用例一目标** One goal per use case | 聚焦单一有意义成果；多个目标就拆分 | 用例变大、难测难维护 |

> [!note] 可观察性判据
> 「若一句话无法通过观察系统外部来验证，它大概就不该出现在用例里。」（第 4 章 p67 再次强调）

### Relationships Between Use Cases（p59）

[[用例图]]中的三种关系（Table 3-5，p59–p60）：

| Relationship | Meaning | Example |
|---|---|---|
| Include | 被多个用例复用的子流程 | Authenticate User included in many flows |
| Extend | 增加步骤的可选行为 | Add 2FA extends Login |
| Generalization | 父用例的特化版本 | Submit Order → Submit Bulk Order |

> [!warning] 原文明确警告
> 「Relationships in use case diagrams are sometimes hard to understand. **Only use relationships when they add clarity.**」——关系难懂，只在确实增进清晰时才用，别为画而画。

### Metadata and Traceability（p60）

用例的元数据以 YAML 形式承载，把 ID / actor / 关联需求 / 实体 / 后置条件串成[[可追溯性]]链：

```yaml
id: UC-001
name: Assign Task
actors:
  - User
linkedRequirements:
  - FR-001
  - NFR-001
  - C-001
entities:
  - User
  - Task
postconditions:
  - Task assigned to target user
  - Target user notified
```

- `linkedRequirements` 把用例接回需求；`entities` 把用例接到[[实体模型]]；`postconditions` 给出可测结果——三者共同支撑「行为 / 代码 / 测试 → 原始业务意图」的反向追踪。

> [!info] 建议复习原书图表：第 61 页 - Figure 3-5 Traceability Chain
> 语料中只有图注、无图像内容。核心结论：**稳定 ID + 显式引用把需求→用例→代码→测试串成链**，任何行为都能追溯到业务意图。

### AI Assistance in Writing and Validating Use Cases（p61）

AI 在用例编写与校验中的支持（Table 3-6，p62）：

| Activity | AI support |
|---|---|
| Drafting | 从需求生成用例初稿（OCR 缺失，按语义补全） |
| Validation | Checks coverage of linked requirements（检查关联需求的覆盖度） |
| Consistency | Detects duplicates or overlaps（侦察重复或重叠） |
| Diagramming | Generates PlantUML |

> [!warning] 语料 OCR 损坏（Table 3-6）
> 语料把 Drafting / Consistency / Diagramming 三行压成单字母碎片「E」「A」「P UM M R」，「Detects duplicates or overlaps」单独成行。上表为按语义补全，**请以原书为准**。

> [!note] 不变的人机边界
> 原文收尾一句话：**Humans remain in control and verify intent and correctness.**（人始终掌控并校验意图与正确性。）

### Summary（p62）

> [!abstract] 三件制品如何合成一个规格集
> **Requirements** 描述意图（达成什么 + 约束），不写详细行为，提供业务目标与边界；**[[系统用例]]** 在意图之上描述行为，把抽象目标变成具体、可观察、可测试的工作流，含备选与错误情形；用例的**结构**使其可测试（前置条件 / 主流程 / 备选与异常流 / 后置条件 = 可验证的[[验收标准]]）。

- **[[实体模型]]** 补上共享结构：定义需求与用例一致使用的领域概念与词汇；用例按名字引用实体 → 测试与实现使用相同术语、验证相同行为（p63）。
- 三者合起来是 AI Unified Process 的**可执行规格套件**：精确足够指导开发者与 AI 工具，轻量可读给人。
- **AI 的角色**：通过总结、提取、一致性检查、生成来辅助捕获/精炼/校验规格；**人**始终掌控意图与决策。
- **内置[[可追溯性]]**：通过稳定 ID 与显式引用把一切接回业务目的，使行为、代码、测试始终可追溯到原始意图。
- 下一章：如何把这些规格变成**可执行契约**。

#### 复习检查清单（p62）

- [ ] 1. AI Unified Process 的三件核心规格制品是什么？各自回答什么问题？
- [ ] 2. 「可执行规格套件」精确与简单两方面分别指什么？
- [ ] 3. 工作坊为什么不能被 AI 替代？AI 的角色从哪里才开始？
- [ ] 4. Domain Storytelling 与 Event Storming 分别关注什么？
- [ ] 5. AI 辅助需求捕获的「总结→提取→分类」三步各做什么？
- [ ] 6. 为什么说人工评审是整个流程最关键的一步？它不是校对而是什么？
- [ ] 7. 跳过人工评审的五种典型后果是什么？
- [ ] 8. 评审后需求集应满足哪五条判据？
- [ ] 9. 三类需求（FR / NFR / C）各举例说明其区别。
- [ ] 10. 实体模型为什么能取代传统术语表？「按名字引用实体」带来什么好处？
- [ ] 11. 默写 User 与 Task 实体的属性、数据类型、长度与校验规则要点。
- [ ] 12. 功能需求与系统用例的关系是什么？（用 FR-001 / UC-001 说明）
- [ ] 13. 用例图为什么用 PlantUML 而不用 Mermaid？图与用例如何分工、如何保持同步？
- [ ] 14. 默写系统用例的字段结构（至少 10 个字段及其用途）。
- [ ] 15. 默写 UC-001 Assign Task 示例的 precondition、主流程 5 步、备选流、异常流、后置条件、关联需求。
- [ ] 16. 写出好流程的四条建议，并说明「引用步骤号」为何重要。
- [ ] 17. 用例的 Include / Extend / Generalization 三种关系各是什么？原文对使用关系有何警告？
- [ ] 18. 元数据 YAML 中 `linkedRequirements` / `entities` / `postconditions` 各支撑什么？

---

## 第 4 章 Writing Executable Specifications（p64）

> [!abstract] 本章主线
> 用例只有在「不同人读后得出相同理解」时才有用。可执行规格是**契约，不是代码**：它用足够精确的语言描述**可观察行为**，使实现与验证无需猜测即可跟上。歧义不会消失，只会向下游转移成代码评审、失败测试、生产缺陷与冗长澄清会。本章的核心纪律：用显式规则替换含糊措辞（「normally / quickly / usually / should」），一条陈述只写一条规则，并坚持「just enough specification」——精确到能走对下一步，但不比必要更大。

> [!tip] 复习建议
> 本章是全书「可执行性」的规格写作手册。把第 3 章的 UC-001 模板当作输入，逐节对照「弱写法 vs 强写法」表格复习，效果最好。

### What Executable Really Means（p65）

> [!note] 可执行 ≠ 形式化
> Executable **不**等于形式化记号、生成的代码、机器专用语法，也不要求专门的建模语言；很多项目里**纯 Markdown 就够了**。

**判断用例是否可执行的三条测试**（p65）：

1. 若两个人读它、想象出**不同结果** → 还不可执行。
2. 若测试人员**无法从中导出验收标准** → 还不可执行。
3. 若 AI 工具必须**自己发明缺失规则**才能生成代码 → 还不可执行。

> [!info] 建议复习原书图表：第 65 页 - Figure 4-1 Readable vs. Executable
> 语料中只有图注、无图像内容。核心结论：**「可读」不等于「可执行」**——一句话听着清楚，仍可能把关键决定留白；规格的质量门槛是「能驱动行动」，不只是「能读懂」。

![[Pasted image 20261223100432.png|770]]

**反例剖析**：「The system assigns a task to a user.」可读，但留下太多问题（p66）：

- 谁有权分配？任务能否重新分配？
- 目标用户必须处于 active 吗？
- 任务不存在时怎么办？
- 成功后保证什么结果、失败后什么保持不变？

> [!abstract] 核心思想
> **「A good specification removes assumptions instead of depending on them.」**——好规格是**消除假设**，而不是依赖假设。可执行版本通过前置条件、主流程、备选情形、保证结果显式回答上述问题。

### Observable Behavior As the Core Principle（p66）

写系统用例最重要的纪律：聚焦**可观察行为**——actor 做什么、系统如何以外部可见/可验证/可测试的方式响应。

| 应该写（可观察行为） | 不该写（内部实现细节） |
|---|---|
| The actor selects a task | The database transaction is opened |
| The system displays the task details | A repository method is called |
| The actor chooses a target user | A message is published internally |
| The system confirms the assignment | The UI framework refreshes a component tree |

> [!info] 建议复习原书图表：第 67 页 - Figure 4-2 Observable vs. Internal
> 语料中只有图注、无图像内容。核心结论：**规格描述「系统做什么」而非「怎么做」**，这样代码被重构/重新生成/模块化/迁移时，可观察行为保持稳定。

> [!warning] 实用判据
> 「若一句话无法通过观察系统外部来验证，它大概就不属于用例。」长期系统里代码会被重构、再生成、模块化、迁移——只有可观察行为应跨这些变化保持稳定。

### Making Specifications Unambiguous（p68）

> [!abstract] 歧义是头号风险
> 歧义是 SDD 中最大的风险。**AI 不制造歧义，但放大歧义**：需求含糊时，AI 仍会生成看起来合理、结构良好的东西，但它基于**解释（interpretation）**而非**意图（intent）**。

**危险词**：`normally` / `quickly` / `usually` / `if possible` / `as needed`，有时甚至 `should`——它们往往掩盖尚未做出的决定。以「The system normally assigns the task.」为例：什么算 normal？哪些情况下不分配？例外是技术性、业务性还是权限性？谁决定？

**含糊措辞 → 显式规则**的替换规则（p68）：

| 含糊说法 | 显式替换 |
|---|---|
| 「系统响应很快」 | 引用**可测量的非功能需求**（如 NFR-001 < 1 秒） |
| 「用户可以分配任务」 | 定义**允许分配的条件**及条件不满足时发生什么 |
| 「无效输入被适当处理」 | 写明**可观察结果**（显示错误消息、且不持久化任何变更） |

> [!note] 金句
> **Specificity is what makes a specification strong, not abstraction.**（让规格变强的是具体性，不是抽象性。）

**完整对照：弱句 vs 可执行版本**（p68–p69）

弱句（初稿）：
> "The system should normally allow a user to assign a task to another user quickly, and handle invalid input appropriately."

它至少藏了四个未定决定：① `normally` 何时不适用？② `quickly` 多快？③ `another user` 指谁？④ `appropriately` 对无效输入意味着什么？

可执行版本（逐字保留）：

```text
Precondition: The acting user is authenticated and has the role Team Member.
Main flow:
  1. The user selects a task with status OPEN.
  2. The user selects a target user from the list of active team members.
  3. The system assigns the task to the target user and sets the status to ASSIGNED.
  4. The system shows a confirmation message and notifies the target user.
Alternative flow A1 (target user is inactive):
  1. The system does not assign the task.
  2. The system shows the message "The selected user is not active and cannot receive tasks."
Business rules:
  - BR-012: A task can only be assigned if its status is OPEN.
  - BR-013: A task can only be assigned to a user whose active flag is true.
Linked non-functional requirement:
  - NFR-001: Task operations must complete in under one second.
Postconditions (success):
  - The task has status ASSIGNED.
  - The task references the target user.
  - The target user has received a notification.
```

| 对比维度 | 弱句 | 可执行版本 |
|---|---|---|
| 实现空间 | 很多种实现都「讲得通」 | 不留解释空间 |
| 两名开发者 | 各自理解可能不同 | 得出**相同理解** |
| AI agent | 结果不可预测 | 产出**可预测** |
| 测试人员 | 无从下手 | 可直接从流程/备选/后置条件导出用例 |

> [!warning] 编号差异（非矛盾，但留意）
> 本节用 `BR-012 / BR-013`，而 Writing Explicit Business Rules（p76）用 `BR-001 / BR-002`。它们是不同示例中的编号，不是同一条规则冲突；复习时以「每条规则有唯一 ID 且可引用」这一原则为准。

### One Rule per Statement（p70）

> [!note] 核心规则
> 一句话含多个决定，就更难验证、更容易误解。含 `and` / `or` 的句子常把**本应独立书写**的多条规则藏在一起。

**拆分示例**（原文逐字）：

```text
# 反例：合了两个行为
The system validates the user and assigns the task.

# 正例：验证与分配分开
1. The system validates that the selected target user is active.
2. The system assigns the task to the selected user.
```

- 验证（validation）与分配（assignment）不是一回事：可能**失败原因不同、触发消息不同、导致不同的测试用例**。
- 长期演进收益：规则写成更小、更显式的单元 → 后续变更产生**更小的 diff**，更易评审、更易同步到代码与测试。规格不是静态文档，会持续演进，小单元让演进可管理。

> [!tip] 复习口诀
> 看到 `and` / `or` 就警惕：问自己「这里是不是藏了两条可以分别失败、分别测试的规则？」

### System Use Cases As Executable Contracts（p71）

- 在 AI Unified Process 中，[[系统用例]]是**主可执行规格制品**：
  - 需求解释「为什么重要」；
  - [[实体模型]]定义领域的共享语言；
  - 用例描述「系统如何行动以达成目标」——因此处于流程**中心**。
- 用例定义 actor 与系统之间**一次有意义的交互**：起点、正常成功路径、相关备选、保证结果，把干系人意图变成**显式行为契约（[[行为契约]]）**。

| 角色 | 从用例得到什么 |
|---|---|
| 业务干系人 | 验证行为是否符合预期 |
| 开发者 | 导出实现任务 |
| 测试人员 | 导出[[验收标准]] |
| AI 工具 | 从稳定契约出发，而非猜测用户「大概」的意思 |

> [!abstract] 本章焦点
> 第 3 章已介绍用例结构；本章聚焦**如何把每一部分写得更可执行，而非仅仅描述性**。

### Writing the Use Case Overview Well（p71）

概览（overview）赋予用例身份与意图：

| 字段 | 写法要求 |
|---|---|
| ID | 建立稳定[[可追溯性]] |
| Name | 清楚、具体地描述目标 |
| Primary actor | 指出谁发起交互 |
| Goal | 从 actor 视角描述**成功结果** |

> [!warning] 常见弱点：把目标写成动作
> `Assign task` 只是**动作名**；`Assign a task to another active user` 才描述了**成功结果**，而且已暗示一条重要业务条件：目标用户必须 active。

> [!note] 概览的定位
> 概览应让读者**快速定位**，不必解释整个流程；那是主场景与备选流的职责。

### Writing Good Preconditions（p72）

- [[前置条件]]定义用例**开始前**必须已为真的东西：它们是界定起跑线的**假设（assumptions）**，不是流程内部的验证。

正确示例（p72）：

- The actor is authenticated.
- The task exists.
- The task is currently unassigned.

- 这些陈述澄清用例有效的上下文；若其中任一条不成立，用例就不会按所描述的形式启动——要么适用另一个用例，要么必须指定一条备选业务流。

| 误用方式 | 后果 |
|---|---|
| 完全省略前置条件 | 制造隐藏假设 |
| 把普通验证逻辑塞进前置条件 | 使流程不完整 |

> [!note] 单一判据
> 好的前置条件只回答一个问题：**在所描述交互的第一步发生之前，什么必须已经为真？**

### Writing a Strong Main Success Scenario（p72）

- 主成功场景描述从 actor 第一个动作到成功结果的**正常成功路径**：是**有序的可观察步骤序列**，不是叙述性摘要。
- 每步应：有序（ordered）、外部可见（externally visible）、主动语言（active language）、聚焦单一行为（one behavior）。

**强写法**（actor 动作与 system 响应交替，p73）：

```text
1. The actor opens the task details.
2. The system displays the task details and a list of active users.
3. The actor selects a target user.
4. The system validates that the selected user is active.
5. The system assigns the task to the selected user.
6. The system confirms the assignment.
```

**弱写法（第一稿）与逐条解剖**（p73–p74）：

```text
1. The user opens the assignment screen.
2. The system processes the request and loads the necessary data.
3. The user picks someone and submits the form.
4. The system validates the input, checks permissions, applies business rules, and updates the database.
5. The task is assigned successfully.
```

| 弱步骤 | 问题 | 为何影响可执行性 |
|---|---|---|
| Step 2「processes the request」 | 不可观察，描述内部工作 | 测试人员无法对它写断言 |
| Step 3「picks someone」 | 隐藏决定：哪些用户可选？非 active 用户是否出现？选择时显示什么？ | 条件未定 |
| Step 4 | 把**四条独立规则**（验证、权限、业务规则、持久化）合成一步 | 任一变更时不知改哪步；备选/异常流无法引用精确步骤号 |
| Step 5「is assigned successfully」 | 被动陈述，描述结果但不说明 actor 如何知晓 | 无确认消息、无可见状态变化、无通知 |

> [!abstract] 差异不是风格问题
> 弱主流程让备选流更难写、测试更难导出、AI agent 有过多解释空间；强主流程定义一个**能挺过实现变更的稳定契约**。写得好的主流程，测试人员已经能据此起草测试用例。

### Writing Useful Alternative Flows（p74）

- [[备选流]]描述对主成功场景的**预期偏离**：不是随机边界案例，而是**必须刻意处理的、有意义的业务变体**。
- 例：目标用户 inactive 不是技术失败，而是**与业务相关的备选**，应在规格中可见。

**好写法**（p75）：

```text
A1. Selected user is inactive
Trigger: At step 4, the selected user is inactive.
Flow:
  1. The system informs the actor that the selected user cannot receive tasks.
  2. The system does not assign the task.
  3. The use case ends without changes to the task assignment.
```

> [!note] 为什么比「error is shown」强
> 它把**条件（trigger）、响应（flow）、最终状态（ends without changes）**都显式化了。每个备选流都应以**绑定到主场景具体步骤的清晰触发**开头。

> [!warning] 常见错误：业务备选与技术失败混为一谈
> - 业务相关备选：inactive user、missing permission、already completed task。
> - 技术处理：database outage、network timeout——不应主导业务用例。用例从**业务视角**定义预期系统行为。

### Writing Clear Postconditions（p75）

- [[后置条件]]定义用例完成后**保证什么**，用来锚定结果；没有它，流程看似合理而实际结果不清。
- 成功后置条件：成功完成后必须为真。失败后置条件：用例未成功完成时**保证保持为真**的东西。

分配示例（p76）：

```text
Success: The task is assigned to the selected active user.
Failure: The task assignment remains unchanged.
```

> [!note] 直接改善测试
> 好测试不只检查「消息是否显示」，还检查**最终状态是否匹配后置条件**。若后置条件难写，通常说明用例**仍规格不足（underspecified）**。

### Writing Explicit Business Rules（p76）

- [[业务规则]]应当**可见且可复用**，不要埋在散文里；有了自己的 ID 和清晰措辞，才能被多个用例、测试、评审讨论引用。

示例：

- BR-001: Only active users can receive task assignments.
- BR-002: A completed task cannot be reassigned.

- 这些规则**短、精确、独立**。隐藏规则是缺陷的常见来源：用例看似完整，但关键约束只在段落深处的句子里，人和 AI 都容易漏掉。

> [!tip] 评审时的自检问句
> 「如果这条规则重要，我能**直接指到它**吗？」指不到，它就该变成一条显式规则。

### From Use Cases to Acceptance Criteria（p77）

> [!abstract] 验收标准不是另起炉灶
> [[验收标准]]不是脱离用例单独发明的，而是**从用例派生**的。这条派生链让测试与意图保持一致。

| 用例部分 | 派生出的验收标准 |
|---|---|
| 主成功场景 | happy-path 标准（快乐路径） |
| 备选流 | 场景专属标准（scenario-specific） |
| [[业务规则]] | 规则级断言（rule-level assertions） |
| [[后置条件]] | 最终状态检查（final-state checks） |

- 用例定义**契约**；验收标准验证对该契约的遵守；自动化测试成为这些标准的可执行版本。
- 避免敏捷团队常见问题：需求、验收标准、测试各自独立撰写而**彼此漂移**。在 AI Unified Process 中它们**由设计相连**——写得好的用例已包含「几乎无需解释即可产出验收标准」的素材。

### Just Enough Specification, Not Big Design Up Front（p77）

> [!abstract] 核心原则
> 最大的误解是可执行规格必须**详尽无遗**。AI Unified Process 遵循 **just enough specification（[[just enough specification]]）**：规格要精确足够走对**下一步**，但不要比必要更大。

**过度规格化的反例**（为简单任务管理器写任务分配时，团队可能想一次覆盖，p77–p78）：

- 分配给一个 or 多个用户
- 立即分配 or 定时分配
- 委托链（delegation chains）
- 临时分配过期（temporary assignment expiration）
- 基于工作量的分配建议
- 重新分配通知
- 审计导出（audit export）
- team leads 与 administrators 的权限模型

> [!warning] 结果不是更清晰，而是「充满猜测的文档」
> 若当前需求只是「一个用户能把一个 open 任务分配给另一个 active 用户」，上面大部分细节都是**过早的（premature）**。

**just-enough 用例**（p78–p79，逐字保留）：

```text
Use Case ID: UC-001
Use Case Name: Assign Task
Primary Actor: User
Goal: Assign an open task to another active user
Preconditions:
  - The actor is authenticated.
  - The task exists.
  - The task is open.
Main Success Scenario:
  1. The actor opens the task details.
  2. The system displays the task details and available active users.
  3. The actor selects a target user.
  4. The system validates that the selected user is active.
  5. The system assigns the task to the selected user.
  6. The system confirms the assignment.
Alternative Flows:
  A1: Selected user is inactive
  Trigger: At step 4, the selected user is inactive.
  Flow:
    1. The system informs the actor that the selected user cannot receive tasks.
    2. The system does not assign the task.
Postconditions:
  Success: The task is assigned to the selected active user.
  Failure: The task assignment remains unchanged.
Business Rules:
  - Only active users can receive task assignments.
  - Completed tasks cannot be assigned.
```

> [!note] 边界判断
> 这已足够实现与测试：精确、可评审、有边界。它**不猜测**未来的委托规则、批量分配、调度行为；若那些需要成真，应作为**新需求 + 新/扩展用例**出现。

> [!warning] just enough ≠ 含糊
> 它意味着**有纪律**：对今天的行为显式，拒绝推测明天。实用信号：团队能否已导出[[验收标准]]？不能，就说明用例还不够清楚——正确做法是**精炼规格**，而不是开始猜。

### Executable Specifications and AI（p80）

> [!abstract] AI 时代为何更需要可执行规格
> AI 擅长**转换**：快速起草代码、测试、迁移、UI 结构、文档；但它不擅长**缺失的意图**。规格留下重要问题时，AI 用「看似合理」的假设填空，而那并不符合真正意图。

- 可执行规格通过**消除歧义**减少[[幻觉]]（hallucination）。
- 所有生成制品从**同一契约**派生，提升一致性。
- 人可把代码/测试与**稳定行为参照**比对，评审更容易。
- 实践转变：不再是「让 AI 发明行为」，而是「让 AI 实现明确定义的行为」——把 AI 从**猜测型协作者**变成**有边界的执行伙伴（bounded execution partner）**。

> [!tip] 一句话记忆
> 「clarity matters more now, not less」（清晰现在更重要，而不是更不重要）。

### Key Takeaways（p80）

> [!abstract] 本章要点浓缩
> 可执行规格用足够精确的语言描述**可观察行为**，使实现与验证无需猜测；目的不是「听起来正式」，而是**消除解释空间**。

- [[系统用例]]是中心可执行制品：把干系人意图变成显式[[行为契约]]。写好它的每层要求（p80）：

| 层次 | 要求 |
|---|---|
| Goal | 描述**结果**（outcomes），不是动作 |
| Preconditions | 定义**起跑线** |
| Flows | 有序、可观察的步骤 |
| Alternative flows | 让偏离显式 |
| Postconditions | 锚定结果 |
| Business rules | 可见且可复用 |

- **[[just enough specification]]** 保护团队免于[[大设计前置]]（big design up front）：好规格把当前行为定义到足以实现、测试、评审、演进，但不试图捕获未来所有变体（p81）。
- 有 AI 参与时，这条纪律更重要：清晰的可执行规格创造**边界**，使 AI 输出更可靠、更可预测、更易校验。
- 下一章：这些可执行规格如何开始**直接驱动代码**。

#### 复习检查清单（p80）

- [ ] 1. 「可执行」不是指什么？纯 Markdown 够不够？
- [ ] 2. 判断用例是否可执行的三条测试是什么？
- [ ] 3. 为什么「可读」不等于「可执行」？歧义会向下游转移到哪里？
- [ ] 4. 可观察行为的判据是什么？举出两个应写、两个不该写的例子。
- [ ] 5. 为什么规格要描述「做什么」而非「怎么做」？这与长期系统演进有何关系？
- [ ] 6. 哪些危险词会掩盖未做的决定？「AI 放大歧义」是什么意思？
- [ ] 7. 默写含糊句 → 显式规则的三种替换方式。
- [ ] 8. 默写「BR-012 / BR-013 / NFR-001」可执行版本的关键结构。
- [ ] 9. 「One rule per statement」为什么重要？用验证+分配的例子说明。
- [ ] 10. 系统用例为什么是主可执行制品？四类角色各从中得到什么？
- [ ] 11. 如何写好 overview？为什么 goal 要写结果而非动作？
- [ ] 12. 好的前置条件回答哪个单一问题？两种常见误用是什么？
- [ ] 13. 默写强主成功场景的 6 步，并指出弱写法第四步藏了哪四条独立规则。
- [ ] 14. 好备选流为何比「error is shown」强？业务备选与技术失败如何区分？
- [ ] 15. 成功/失败后置条件各怎么写？为什么说难写后置条件=规格不足？
- [ ] 16. 业务规则为什么要显式、要有 ID？评审自检问句是什么？
- [ ] 17. 验收标准如何从用例四部分派生？这避免了敏捷团队的什么问题？
- [ ] 18. just enough specification 的含义是什么？过度规格化列举了哪些过早细节？可执行规格如何减少 AI 幻觉、把 AI 变成「有边界的执行伙伴」？默写 Key Takeaways 中「写好用例每层要求」的六条映射。

---

## 相关笔记

- [[需求工程]]
- [[实体模型]]
- [[系统用例]]
- [[用例图]]
- [[活动图]]
- [[可执行规格]]
- [[验收标准]]
- [[业务规则]]
- [[AI Unified Process]]
- [[Spec-Driven Development]]
- [[功能需求]]
- [[非功能需求]]
- [[约束]]
- [[可追溯性]]
- [[领域驱动设计]]
- [[前置条件]]
- [[后置条件]]
- [[just enough specification]]

## 第 5 章 Specs Driving Code in Practice（p82）

> [!abstract] 本章主线
> 前几章产出的规格（需求、[[实体模型]]、[[系统用例]]）如果只是「写得好、存进 Git」，仍可能退化成被动文档。本章把 [[AI Unified Process]] 的执行模型讲透：**系统用例是日常开发的入口**——开发者不再用开放提示词让 AI「加点校验」「做个表单」，而是要求「实现 UC-012」「把代码与更新后的 UC-012 同步」。Agent 以用例为主输入，叠加[[需求]]、实体模型、[[guideline files|guideline file]]、既有代码与 [[MCP]] 技术上下文，在**有界上下文（bounded context）**里工作；结果作为普通代码变更进入评审。核心命题：规格不是描述，而是**变更控制点**。

> [!tip] 本章定位
> 本章用一个完整运行示例 [[UC-012]] Assign Task 串起「首次实现 → 评审 → 规则变更 → 同步 → 再评审」。第 6 章把同一用例投影成测试，第 7 章讨论支撑这套流程的工具。**先掌握执行模型，工具细节留到第 7 章。**

### From Passive Specs to Active Specs（p83）

| 维度 | Passive Specification（被动规格） | Active Specification（主动规格） |
|---|---|---|
| 状态 | 描述了系统，但**不驱动工作** | 是实现的**起点**，先定义「要改什么」再碰代码 |
| 存储 | 可能写得很好，甚至存在 Git 里 | 同样版本化，但被**实际引用**为指令目标 |
| 开发者行为 | 改系统时忽略它，退回 ad hoc prompting | 明确引用某个已批准的用例 |
| Agent 依据 | 最新一条提示词 | 已批准的行为契约（用例边界） |
| 结果 | 两周后代码与规格不一致，无人知道哪个对 | 变更可追溯、可评审、可同步 |

**指令形态对比**（原文给出的原句）：

```text
❌ Add validation to the task assignment form.
✅ Implement UC-012.
✅ Synchronize the implementation with the updated UC-012.
```

- 第一条是 **open-ended**：Agent 必须自行猜测范围、术语、规则和预期结果。
- 第二、三条指向 **approved behavioral contract**：Agent 读取用例，在用例边界内工作。

> [!note] 关键结论
> [[Spec-Driven Development]] 的实践含义只有一句：**规格是变更的控制点（control point for change）**，不只是描述。指令从「做点改进」变成「实现/同步某个具体用例」，这是性质上的改变，不是措辞优化。

### The Running Example: UC-012 Assign Task（p83）

团队已写好并评审过下面这份 [[系统用例]]，它是本次变更的 **source of truth**。原文 p84–p85 的字段逐项重构如下：

| 字段 | 内容 |
|---|---|
| Use Case ID | UC-012 |
| Use Case Name | Assign Task |
| Primary Actor | User |
| Goal | Assign an open task to another active user |
| Status | **Approved** |
| Linked Requirements | `FR-004` Assign task to user；`NFR-002` Task operations complete within one second；`C-001` Backend uses Java and PostgreSQL |
| Preconditions | 用户已认证；任务存在；任务处于 open 且尚未分配 |
| Business Rules | `BR-012-1` Only active users can receive tasks；`BR-012-2` An assigned task must have exactly one assignee |

**Main Success Scenario（7 步，原文顺序）**：

1. User opens the task details.
2. System displays the task and a list of active users.
3. User selects a target user.
4. User confirms the assignment.
5. System validates that the target user is active.
6. System assigns the task to the selected user.
7. System confirms that the task was assigned.

**Alternative Flow A1: Target user is inactive**

- Trigger：所选目标用户为 inactive。
- Flow：系统拒绝分配；显示「only active users can receive tasks」；任务保持不变。

**Postconditions**

| 结果 | 内容 |
|---|---|
| Success | Task is assigned to the selected active user；Task status is **ASSIGNED** |
| Failure | Task remains unchanged |

> [!note] 为什么它「稳定到足以驱动代码」
> 用例只描述**可观察行为**：不写数据库 schema、不提 [[Vaadin]] 组件、service 类、SQL 查询或 controller 方法。这些是实现关注点。正因为它不绑定实现细节，才不会因为框架变化而失效，能长期充当驱动代码的契约。

> [!warning] 易混淆点
> `Status: Approved` 是硬门槛：用例**先被评审批准**，才允许 Agent 实现。跳过批准直接实现，等于把「行为正确性」的决定权交给了提示词。

#### What the Agent Reads Before Writing Code（p85）

Agent 并非只读用例。它把用例作为**主输入**，同时读取仓库中的周边上下文。原文列出的典型文件：

```text
/docs/requirements.md
/docs/entity-model.md
/docs/use-cases/UC-012-assign-task.md
CLAUDE.md or AGENTS.md
src/main
src/test
```

| 输入 | 提供什么 | 缺失时的后果 |
|---|---|---|
| System use case | 要实现什么**行为** | Agent 不知道该实现什么 |
| `/docs/requirements.md` | 意图与约束（如 `NFR-002` 1 秒、`C-001` 技术约束） | 丢失设计意图与边界 |
| `/docs/entity-model.md` | 领域术语，统一共享语言 | 术语不一致 |
| `CLAUDE.md` / `AGENTS.md` | 适用于每次交互的**项目规则** | 忽略项目约定 |
| `src/main` / `src/test` | 当前实现结构与既有测试 | 生成物与现有应用不融合 |

> [!note] 核心考点：bounded context
> 这些输入合起来构成**有界上下文**，而不是一条孤立提示词。规格驱动开发的可靠性来自「用例 + 需求 + 实体模型 + guideline + 既有代码/测试」的组合，而非某条写得特别聪明的 prompt。

### Implementing the Use Case for the First Time（p86）

批准之后，开发者发出命令式请求（命令名本身不重要，结构才重要）：

```text
/implement UC-012
```

Agent 不是被要求「发明一个功能」，而是被要求**实现指定用例**。对 Assign Task，实现可能横跨多个部分：

- 一个 [[Vaadin]] view：显示任务详情与目标用户。
- 一个 application service：执行分配。
- 一条 [[jOOQ]] query：加载可分配用户。
- 校验逻辑：拒绝 inactive 用户。
- 测试：覆盖 main flow 与 alternative flow。

> [!info] 建议复习原书图表：第 87 页 - Figure 5-1 Workflow
> 语料中只有图注、无图像内容（PDF 文本层未提取到图）。核心结论：**用例是输入，Agent 加上项目规则与技术知识后产出横跨 view/service/query/validation/tests 的变更**；判断标准不是「改了哪些文件」，而是「每处改动都能回溯到用例」。

![[Pasted image 20261224165559.png]]
> [!warning] 双向评审红线
> - 生成了 **UC-012 没描述的行为** → 问题。
> - **漏掉了 UC-012 里的业务规则** → 同样是问题。
> 用例是评审的参照物（reference for review），不是灵感来源。

### How Use Case Elements Map to Code（p88）

系统用例的结构天然映射到实现关注点。原文 p88 的映射表在 PDF 文本层中被拆成单字母（首列如 `P`、`BR`，单元格如 `A` + `IGNE` = `ASSIGNED`）；下表按 UC-012 正文与 p101 Key Takeaways 的明确映射补全，**不引入新行为**：

| Use case element（UC-012） | Implementation consequence |
|---|---|
| Preconditions（任务存在 / open / 未分配） | 检查 task exists、is open、is not already assigned |
| Main flow step 2 | 显示任务详情与 active users 列表 |
| Main flow step 5 | 校验所选用户是 active |
| Main flow step 6 | 将任务分配给所选用户（该单元格原文提取残缺，按主流程原文还原） |
| Alternative Flow A1（target inactive） | 拒绝分配、提示「only active users can receive tasks」、任务不变 |
| Success postcondition | 持久化 assignee，并把 task status 置为 **ASSIGNED**（原文 `A` + `IGNE`） |
| Failure postcondition | Leave the task unchanged |
| `BR-012-1` | Only active users can receive tasks → 显式校验逻辑 |
| `BR-012-2` | An assigned task must have exactly one assignee → 唯一 assignee 约束 |

**通用映射法则**（p101 Key Takeaways）：前置条件 → checks；主成功场景步骤 → happy-path 实现；备选流 → branches / validation behavior；后置条件 → expected outcome；业务规则 → explicit logic and assertions。

> [!note] 评审方式的变化
> 评审不再是「对生成代码的整体印象」，而是**逐节对照行为契约**：代码检查前置条件了吗？UI 支持主流程吗？service  enforce 业务规则了吗？失败路径保持任务不变了吗？这就是[[可追溯性]]落地为代码审查的方式。

> [!warning] 提取残缺标注
> 原表首列与部分单元格在 `corpus10/sda_c.txt` 中被逐字符拆散（如 `A A A R`、`BR A BR E`）。上表仅依据同章 UC-012 正文与 Key Takeaways 中**有明确表述**的映射重建；被拆掉的精确措辞无法从语料核实，未做臆测性补足。

### Guideline Files As Project Memory（p89）

用例定义「系统必须做什么」；Agent 还需要知道「**这个项目怎么建**」。这类信息放在仓库根目录的 [[guideline files]]——`CLAUDE.md` 或 `AGENTS.md`。书中示例栈的规则原文如下：

```markdown
# Project Guidelines
- Use Java, Spring Boot, Vaadin, jOOQ, and PostgreSQL.
- Implement business logic in application services.
- Do not put SQL queries into Vaadin views.
- Use jOOQ for database access.
- Keep Vaadin views thin.
- Reference the use case ID in generated tests.
- Do not regenerate existing code when synchronizing a use case.
- Keep changes scoped to the requested use case.
```

> [!note] 关键结论：executable project memory
> 这些规则**不属于 UC-012**（并非任务分配特有），而是跨项目普遍适用。guideline file 充当**可执行的项目记忆**：给 Agent 稳定的、每次任务都要遵守的规则，避免在每个提示词里重复架构决定。存进 Git 后，架构规则变更也像其他重要变更一样被评审。

> [!warning] 长度红线
> guideline file **必须保持短**。太长会让 Agent 每次请求都处理过量信息，也难以评审维护。只适用于某一个工作流的规则，应放进 skill 或任务专用指令，**不要塞进全局 guideline file**。

#### Skills and Plugins As Repeatable Workflows（p90）

`/implement UC-012` 不只是「更好看的提示词」，它代表一个**可重复工作流**。命令背后是一个 [[Skills|skill]]：可复用的能力，告诉 Agent 如何做某一类工作——它定义「读什么、产出什么、遵守什么约束」。

**Skill 示例（原文列举）**：

- Expand a requirement into a system use case
- Implement a use case
- Generate a Flyway migration from an entity model change
- Derive [[Karibu]] tests from use case flows
- Create [[Playwright]] tests for an end-to-end scenario

**Plugin 让流程落到具体技术栈**.[[AI Unified Process]] 本身不依赖 Java / [[Vaadin]] / [[jOOQ]] / Spring Boot，这些是**实现选择**。stack plugin 把通用流程接到具体技术栈。书中 Vaadin + jOOQ plugin 会：

- 从用例创建 Vaadin view
- 为实体模型生成 jOOQ queries
- 按项目结构写 application services
- 为 Vaadin views 生成 Karibu tests
- 为完整系统行为生成 Playwright tests

| 维度 | Skill | Stack Plugin |
|---|---|---|
| 本质 | 可复用的过程知识单元 | 把稳定流程接到具体技术生态的**扩展点** |
| 关注 | 「如何做某类工作」 | 「在本技术栈里怎么做」 |
| 举例 | 需求→用例、实现用例、生成测试骨架 | `aiup-vaadin-jooq`：`implement`、`flyway-migration`、`browserless-test`、`playwright-test` |
| 可移植性 | 方法论稳定 | 换栈只换 plugin，方法不变 |

> [!note] 为什么分离很重要
> **规格应当比框架和工具活得更久**。今天写的系统用例，在团队换成别的 UI 框架后仍应有用。变的是 implementation plugin，行为定义仍留在规格里。

#### MCP Servers for Technical Accuracy（p91）

规格定义「系统必须做什么」，但不定义框架 API 的每个细节。UC-012 说「显示任务详情与 active users 列表」，但没说如何配置 [[Vaadin]] Grid、如何绑定 ComboBox、如何写 [[jOOQ]] query。这里需要**技术上下文**。

- 现代 Agent 见过很多框架，但知识可能**不完整或过时**：API 会变、best practices 会变、组件会演进。只靠训练数据会生成「看起来合理但与当前库版本不匹配」的代码。
- [[MCP]]（Model Context Protocol）server 在**生成时**给 Agent 提供结构化技术文档与工具。

**UC-012 的四类输入与分工**：

| 输入 | 回答的问题 |
|---|---|
| Specification（UC-012） | active users **必须被显示**（what） |
| Vaadin documentation（经 MCP） | **如何正确实现** UI（current API） |
| jOOQ documentation（经 MCP） | **如何正确写** query（current API） |
| Project guideline file | 代码**该放在哪里**（project structure） |

```text
Specification = what the system must do
Guidelines     = how this project is structured
MCP            = how the current technical API works
```

> [!warning] 边界不可颠倒
> MCP **不替代规格**，它只支持实现。规格始终是行为的 source of truth。把 API 文档当行为契约，等于让框架决定业务规则。

> [!note] 效果
> 三者互补可**降低幻觉**：Agent 不必猜当前 Vaadin / jOOQ API 怎么用，而是查询相关技术上下文。

#### Version Control As the Safety Net（p92）

所有规格制品、guideline files、代码、测试都在**同一个仓库**——这是硬性前提。UC-012 的典型实现发生在 branch 上，PR 把用例与所有生成/修改的代码作为一个单元呈现：

```text
/docs/use-cases/UC-012-assign-task.md
src/main/...
src/test/...
```

**正确评审顺序（原文 5 步）**：

1. Review the specification.
2. Confirm the behavior is correct.
3. Review the implementation.
4. Check that the code matches the specification.
5. Check that tests cover the specified flows and rules.

> [!warning] 顺序错位的代价
> 如果**先看代码**，团队可能在还没就「行为应该是什么」达成一致前，就意外批准了一个实现。先规格后实现，是安全网的逻辑起点。

> [!note] 安全网语义
> 版本控制让 AI 产出可控：生成结果错误就**丢弃 branch**，坏生成的成本被限制；**没有任何东西未经评审进入 main branch**。

#### Synchronizing Code When a Use Case Changes（p93）

首次实现只是开始，多数真实工作发生在行为变化之后。业务把分配规则改了：原先只有 active users 能接收任务；后来决定 **Team Lead 在特殊情况下可分配给 inactive users**。**先改用例**：

```text
旧：BR-012-1: Only active users can receive tasks.
新：BR-012-1: Active users can receive tasks.
    BR-012-2: Inactive users can receive tasks only if the assigning
              user has the Team Lead role.
```

备选流同步改为两条：

| Flow | Trigger | Flow 内容 |
|---|---|---|
| A1: Target user is inactive **and assigner is not Team Lead** | 目标用户 inactive；分配者**没有** Team Lead 角色 | 拒绝分配；提示「inactive users can only receive tasks from a Team Lead」；任务不变 |
| A2: Target user is inactive **and assigner is Team Lead** | 目标用户 inactive；分配者**有** Team Lead 角色 | 允许分配；记录此次分配由 Team Lead 做出；确认任务已分配 |

规格变更**先完成并评审**，然后才允许实现变更；开发者的请求是：

```text
/implement UC-012
```

> [!warning] 同步 ≠ 重新生成
> **Regeneration** = 从零再造实现，通常产生大 diff：既有结构被重写、自定义重构丢失、评审被大量无关改动淹没。**Synchronization** = 只应用更新用例所描述的**行为变更**。

Agent 比较 UC-012 的前后版本，识别到规则变化后，只更新受影响部分：

- Validation logic
- Role check
- UI feedback message
- Tests for inactive users
- 若更新后的 postconditions 要求，可能还有 audit logging

**其他一切保持不变。** 规格的小变化 → 实现的小而可评审的变化，这是 [[Spec-Driven Development]] 最重要的实践收益之一。

#### Regeneration vs. Synchronization（p95）

原文表格（跨 p95–p96）在 PDF 文本层中被拆成 `N`/`G T`、`O should change`、`P R`、`E modified`、`R care` 等碎片；下表只保留可从上下文确认的行：

| Situation | Better approach | Reason |
|---|---|---|
| No existing implementation（新用例） | Generate / Regenerate | Nothing to preserve（没有既有实现需保留） |
| Small behavior change in existing use case | **Synchronize** | Only behavior should change |
| Existing implementation is stable（如只动一个字段） | **Synchronize** | Preserve existing structure and decisions |
| Major architectural reset | Regenerate（with care） | Not a normal change（需格外谨慎） |

> [!note] 默认策略
> 在长生命周期系统里，**synchronization 通常是更安全的默认**：它保护既有设计决定、让 diff 保持小。**AI 尤其需要这条纪律**——AI 能极快产出大量代码，没有同步纪律，一个小行为变化就会膨胀成一次大重写，让评审更难、更容易发生意外漂移。

> [!warning] 表格提取残缺
> 原表中「Long-term preservation does not matter / modified / Synchronize」一行因文本层断裂无法完整还原，未纳入上表。结论不受影响：原文明确写道 "In long-living systems, synchronization is usually the safer default."

#### Tests Follow the Same Use Case（p96）

测试从**同一个用例**派生：主成功场景 → happy-path test；备选流 → 额外测试场景；业务规则 → assertions。

**UC-012 第一版可能的测试**：

- Assigning an open task to an active user succeeds
- Assigning a task to an inactive user fails
- Failed assignment leaves the task unchanged
- Successful assignment changes the task status to ASSIGNED

**规则变更后的测试**：

- Assigning an inactive user as a normal user fails
- Assigning an inactive user as a Team Lead succeeds
- Failed assignment still leaves the task unchanged
- Assignment by a Team Lead is recorded if the use case requires it

> [!note] 关键结论
> 测试不是独立发明的，它们是**同一行为契约的验证视图（verification view）**。这让代码与测试都对齐规格，并在其他用例后续变化时提供[[回归保护]]。第 6 章展开这一主题。

#### Reviewing Specification and Code Together（p97）

人工评审不可替代。AI 能生成实现、更新测试、遵守项目规则，但**不能为业务正确性负责**。评审必须查两件事：

1. **规格是否正确**：用例是否描述了预期行为？规则是否显式？备选流是否清晰？后置条件是否足够强？
2. **实现是否匹配规格**：生成代码应当「no more and no less」地做用例所说的事。

**UC-012 的实用审查问句（清单）**：

1. 代码是否只分配 open 且 unassigned 的任务？
2. 是否按**当前规则**拒绝 inactive users？
3. 分配失败时是否保持任务不变？
4. UI 是否显示正确反馈？
5. 测试是否覆盖 main success scenario 与 alternative flows？
6. 每个有意义的改动是否都能回溯到用例？

> [!tip] 评审对话的变化
> 不再问「代码看起来好吗（looks good）」，而是问「代码是否满足已批准的行为」。后者是强得多的问题。

#### Human Responsibility Does Not Disappear（p98）

[[Spec-Driven Development]] 不会把开发者移出流程，而是**改变判断力最值钱的位置**。

| 角色 | 职责 |
|---|---|
| Developers / Architects | 定义边界；编写与评审规格；决定什么行为正确；定义项目规则；评审生成的 diff；确保实现可理解、可维护 |
| AI | 做规格→代码/测试的**机械翻译**——重复、易错，因此有价值 |
| 不变的部分 | **意义（meaning）的责任仍在人** |

> [!note] 最重要的决定被前移
> 关键决策发生在用例被编写、评审、批准的时刻——那是**歧义修复成本最低**的地方。规格错了，AI 会快速实现错误的东西；规格清晰，AI 才能一致地实现它。

#### A Complete Change Flow（p99）

> [!info] 建议复习原书图表：第 99 页 - Figure 5-2 Complete Workflow；第 100 页 - Figure 5-3 Synchronization Workflow
> 语料中两处都只有图注、无图像内容（PDF 文本层未提取到图）。核心结论：**规格先变 → 代码与测试跟随 → 评审保证闭环**；同步工作流复用同一节奏，只是把「从零实现」换成「按用例 diff 做局部同步」。原文 p100 一句话概括：*"The specification changes first. Code and tests follow. Review keeps the loop safe."*

**AI Unified Process 的日常节奏（完整变更流）**：

1. 用例变更（先改规格并评审批准）。
2. Agent 同步实现与测试（只改受影响部分）。
3. 在同一 PR 中评审规格 + 代码 + 测试。
4. 通过后合入 main；出错则丢弃 branch。

### Key Takeaways（p100）

> [!abstract] 第 5 章落点
> 规格只有在**主动驱动开发**时才有价值。系统用例不是文档，而是实现与变更的入口。

- 开发者不要求 AI 做含糊改进，而是引用 `UC-012` 要求**实现或同步**该行为。
- Agent 读取的不止用例：还有 linked requirements、[[实体模型]]、guideline files、既有代码，以及 [[MCP]] 等技术上下文——合起来是**有界且可靠的工作上下文**。
- 用例元素自然映射到代码：前置条件→checks，主流程→happy-path，备选流→branches/validation，后置条件→outcome，业务规则→logic/assertions。
- `CLAUDE.md` / `AGENTS.md` 是**可执行项目记忆**；[[Skills]] 定义可复用工作流，stack plugins 把流程适配到具体技术栈，方法论保持稳定。
- 新用例可以从零生成；**既有行为通常应同步**——diff 小、保留设计决定、评审更安全。
- 版本控制是安全网：规格、代码、测试、guideline 同仓；PR 同时展示行为变化与实现变化。
- 人工评审仍 essential：AI 能把清晰规格翻译成代码与测试，但**不能决定行为对业务是否正确**。
- 下一章把同一原则用于测试：**代码是用例的实现视图，测试是它的验证视图**。

#### 复习检查清单（p100）

- [ ] 1. Passive spec 与 active spec 的本质差别是什么？默写两种指令形态的原句。
- [ ] 2. 为什么「bounded context」比「一条好 prompt」更可靠？列出 Agent 读取的 6 类输入。
- [ ] 3. 默写 UC-012 的 ID、Goal、Status、3 条 Linked Requirements 与 2 条 Business Rules。
- [ ] 4. UC-012 主成功场景共几步？第 5、6、7 步分别是什么？
- [ ] 5. A1 备选流的 trigger 与三个 flow 动作是什么？失败后置条件是什么？
- [ ] 6. 用用例元素→代码映射表说明：前置条件、主流程、备选流、后置条件、业务规则分别落到哪里。
- [ ] 7. guideline file 为什么必须短？哪类规则不该放进去？默写 8 条示例规则中的任意 5 条。
- [ ] 8. Skill 与 stack plugin 的区别是什么？`aiup-vaadin-jooq` 能做什么（第 7 章会再考）？
- [ ] 9. 写出 Specification / Guidelines / MCP 的三行分工等式；MCP 为什么不替代规格？
- [ ] 10. 正确的五步评审顺序是什么？为什么「先看代码」有风险？
- [ ] 11. 规则变更后，UC-012 的 A1 / A2 分别如何触发？哪些代码部分会被同步？
- [ ] 12. Regeneration 与 Synchronization 各适合什么情形？为什么长生命周期系统默认同步？
- [ ] 13. 规则变更后测试清单如何变化？为什么「每个有意义改动都要回溯到用例」？
- [ ] 14. AI 与人分别在变更流中承担什么？为什么说最重要的决策被前移？

---

## 第 6 章 Specs As Tests（p102）

> [!abstract] 本章主线
> 第 5 章让规格成为代码入口；本章把同一逻辑应用到测试。在 [[AI Unified Process]] 里，测试**不是独立活动，也不是后期质量门**，而是同一行为契约的**验证视图**：代码是实现视图，测试是验证视图，二者同源、同流程演进。测试还有第二个作用——让「受控演进」成为可能的**护栏（guardrail）**。核心模型是 [[test trophy]]：业务应用的测试重心在 service + DB 的集成层，而不是传统 [[test pyramid]] 的窄腰。

> [!tip] 本章定位
> 先记住一句判断式：**测试保护可观察行为，不保护内部结构**。这一句同时解释了「为什么重构安全」「为什么同步可行」「为什么覆盖要按规格算」。

### Why Testing Matters Even More in the AI Era（p102）

生成式 AI 大幅提高产出速度：新用例几分钟就能 scaffold，一次同步可触及几十个文件，过去要几天的重构现在很便宜。速度有用，但**放大了错误的代价**：

- 没有强测试，快速生成变得脆弱：小规格变更可能**悄悄破坏无关行为**。
- 同步可能引入难以追踪的[[回归]]。
- 重构可能在**生产环境才暴露**业务规则被改动。

**[[Spec-Driven Development]] 中测试的三重角色**：

1. 验证实现满足**当前规格**。
2. 在其他用例变化时捕获**意外副作用**。
3. 防止「规格所说」与「软件所做」之间的**漂移（drift）**。

> [!note] 关键结论
> 测试是对生成速度的**平衡力（counterbalance）**。AI 越快，[[回归保护]]越不能省。

### From Specification to Executable Guardrail（p103）

系统用例已经包含写测试所需的一切；测试不是和规格**并列发明**，而是从规格**派生**：

| 用例元素 | 派生的测试 |
|---|---|
| Preconditions | 测试所需的 setup |
| Main success scenario | primary positive test（happy path） |
| Alternative flows | 各自独立的 scenario |
| Exception flows | negative test |
| Postconditions | 成功运行后的 guarantees / 断言 |
| Business rules | 贯穿用例的显式 assertions |

> [!info] 建议复习原书图表：第 104 页 - Figure 6-1 Protected by Test Firewall
> 语料中只有图注、无图像内容（PDF 文本层未提取到图）。核心结论：[[可执行规格]]派生出的测试形成一道**测试防火墙**——改 UC-012 时，其余用例的测试负责挡住意外破坏。原文强调这是**结构性属性，不是偶然的运气**。

### Regression Protection（p104）

**具体场景**：系统有 10 个已实现用例，各有派生测试。改 UC-012 时，规格更新，Agent 同步实现与相关测试。**其余 9 个由它们自己的测试保护**：若对 UC-012 的改动意外破坏了 UC-007 定义的行为，UC-007 的测试立刻失败。

- 多数系统不是一次建成：业务规则被澄清、合规要求到来、边缘情况浮现、性能约束收紧。每次变更**意图局部，影响可能全局**。
- 关键属性：spec-driven tests 保护**可观察行为（observable behavior）**，不是内部结构。
  - 测试绑在**实现细节**上 → 每次重构都要重写测试，痛苦。
  - 测试绑在**规格定义的行为**上 → 重构安全，只要可观察结果正确，内部可自由重排。

> [!note] 为什么这让同步可行
> 没有[[回归保护]]，你只能**重新生成**而不敢同步——因为你永远无法确信一次定向改动没有破坏别处。有了它，变更才从「冒险」变成**刻意（deliberate）**。

### Test Layers and Strategy: The Test Trophy（p105）

| 模型 | 形状 | 适用背景 | 本书立场 |
|---|---|---|---|
| [[test pyramid]] | 底部大量单元测试 → 中部较少集成 → 顶部极少 E2E | 浏览器 E2E 昂贵的传统架构 | 不匹配业务应用实际 |
| [[test trophy]] | 底部静态分析 → 少量纯逻辑单元 → **大量集成（宽腰）** → 较小 E2E 层 | 行为主要住在 service 与 DB 交互里 | **推荐**：用真实基础设施测那一层，既可信又没有全浏览器自动化的脆弱 |

> [!info] 建议复习原书图表：第 105–106 页 - Figure 6-2 Test Trophy
> 语料中图注文字完整、图像未提取。图注原文要点：*"Static analysis at the base, a small layer of unit tests for pure logic, a large layer of integration tests for services and repositories, and a smaller layer of end-to-end tests at the top. The wide middle is intentional."* 核心结论：**把集成层做宽是刻意设计**，因为业务应用的有趣行为在 service 与数据库交互，而非孤立函数或浏览器里。

![[Pasted image 20261224173641.png|395]]
**按用例决定主测试类型（原文决策规则）**：

| 用例形态 | 主测试 | 理由 |
|---|---|---|
| **有 UI** | Browserless test（无浏览器） | 从 view 一路跑到 DB 的完整流程，但不需要浏览器 |
| **无 UI**（REST API / background job） | Integration test | 直接调用 service 或 endpoint 并断言结果 |

> [!note] 决策粒度
> 规格告诉你适用哪种情况。**不需要逐测试纠结，而要逐用例判断**（think per use case, not per test）。

#### Static Analysis（p107）

位于 trophy **基座**，在任何测试运行前捕获问题：**即时、无需基础设施**。

| 工具           | 作用                        |
| ------------ | ------------------------- |
| SonarQube    | 静态质量分析                    |
| Checkstyle   | 代码风格                      |
| FindBugs     | 缺陷模式                      |
| NullAway     | 空值问题                      |
| [[ArchUnit]] | 在 Spring Boot 项目里直接强制架构规则 |

**ArchUnit 可强制的规则示例**：

- services 不依赖 web layer；
- 只有 repositories 访问数据库。

#### Unit Tests（p107）

- 覆盖**隔离状态下的业务逻辑**：快、无基础设施依赖。
- 直接映射到单条业务规则或后置条件。
- 原文例子：`a task title must not be empty`、`a discount above 30% requires manager approval`。
- 应当**数量多**，但**不是 trophy 的主层**。

#### Integration Tests（p107）

[[集成测试]]是业务应用 test trophy 的**核心层**：针对**真实数据库**测试 application services 与 repositories。

- [[Testcontainers]] 为测试启动数据库容器。
- 测试调用 service 方法，断言**数据库状态**或返回值。
- 验证 persistence、transactions、constraint enforcement 是否如用例预期协同工作。
- 基线：**每个 main success scenario 一条集成测试**；涉及 DB 约束或校验的 exception flows 另加。

原文片段（PDF 文本层仅提取到骨架，方法体为空，此处按原文保留、不补造实现）：

```java
@SpringBootTest
@Transactional
class TaskServiceIT {
    var task = taskService.assignTask(activeUserId, taskId);
}
```

> [!warning] 代码残缺标注
> 语料中 `TaskServiceIT` 的方法签名与断言行未被提取（仅有 `var task = taskService.assignTask(activeUserId, taskId);` 与右花括号）。这里不臆造测试方法名或断言内容；复习时以「调 service + 断言 DB 状态/返回值」的规则为准。

#### End-to-End Tests: Two Approaches for Vaadin（p108）

[[端到端测试]]覆盖可观察 UI 行为。对 [[Vaadin]] 应用，两种工具各司其职：

| 维度        | [[Browserless Testing]]                                          | [[Playwright]]                                                 |
| --------- | ---------------------------------------------------------------- | -------------------------------------------------------------- |
| 运行方式      | 无浏览器的 **headless server-side simulation**，直接操作服务端 component tree | 驱动**真实浏览器**                                                    |
| 本质        | **不是浏览器测试**                                                      | 是浏览器测试                                                         |
| 速度 / 基础设施 | 快、稳定，任何 CI 都能跑，无需 display 配置                                     | 较慢，需要更多基础设施                                                    |
| 适用        | navigation、form validation、component state、完整用例流程                | rendered HTML、CSS、keyboard interaction、file downloads、依赖浏览器的行为 |
| 数量        | Most (per use case)                                              | Selective                                                      |

> [!warning] 高频易错点
> Browserless tests 是「从 UI 层到 DB 的完整用例测试」，但**不是 browser tests**。它把 E2E 的覆盖范围与接近集成测试的速度/可靠性结合起来。不要因为它叫「end-to-end」就以为需要浏览器。

原文 Browserless 片段（提取有缩进残缺，保留可核实语句）：

```java
class TaskViewTest extends BrowserlessTest {
    var assign = _get(Button.class, spec -> spec.withText("Assign"));
    expectNotifications("User is not active");
}
```

> [!note] 选择原则
> **不是每个用例都需要两种测试**。没有实质浏览器专属行为的用例，不需要 Playwright 测试。规格告诉你哪些层适用（specification tells you which layers apply）。

##### Trophy Overview（p109）

原文 Table 6-1 Test Layers（首列/单元格部分被拆为 `A`、`P` 等碎片，下表按同章表述还原）：

| Layer | Speed | Browser | Scope | Quantity |
|---|---|---|---|---|
| Static analysis | Instant | No | Code rules | All |
| Unit tests | Fast | No | Business logic | Many |
| Integration tests | Medium | No | Services + DB | Most (per use case) |
| Browserless Testing | Medium | No | Full UI flow | Most (per use case) |
| Playwright | Slow | Yes | Browser behavior | Selective |

> [!warning] 表格提取残缺
> 原表 Static analysis 的 Quantity 单元格在语料中为单字母 `A`（按上下文应为 All），Playwright 行为 `P Slow Yes Browser behavior Selective`。除这两处还原外，其余单元格与原文一致。

### Where Test-Driven Development Fits（p110）

[[TDD]] 仍有角色，但**不是首要组织原则**：在 AIUP 工作流中，系统用例**先行**，[[TDD]] 退居这个大流程内部的**局部设计技术**。

**明确顺序**：

1. Clarify and update the use case（先澄清并更新用例）。
2. Decide where test-first design helps（再决定哪里适合 test-first）。
3. Implement（最后实现）。

规格定义 **what must happen**；TDD 帮助塑造 **how a particular rule / service / API 在代码中实现**。

| 层级 | TDD 适配度 | 理由 / 做法 |
|---|---|---|
| Business logic | **最自然** | 规则确定、与 UI 无关、可写成前置/后置条件、易隔离验证。经典 red-green-refactor：写一个失败测试编码一条规则 → 最小实现 → 保持绿灯重构 |
| Application services / APIs | 也受益 | 先写测试定义 accepted input、expected output、validation、side effects；API 从外部定义请求、校验、响应、status codes、错误表示。实现随后跟随契约，保留到用例 ID 的 traceability |
| UI | **不适合 test-first** | UI 测试必须假设组件存在、布局已定、交互点已定义；UI 之前没有可测对象，先写测试只会产生随后要重写的脆弱 stub。这是**技术与层级不匹配**，不是纪律不足 |

> [!note] UI 的正确顺序
> Specify the observable behavior → implement the UI → then write the tests. 不要**统一地**套用 TDD，而要用在与构建对象性质契合的地方。

### Test Generation Workflow with AI（p111）

从用例派生测试的**机械部分**非常适合 AI：用例已含 flows、rules、preconditions、postconditions，Agent 能快速生成第一版测试骨架。**重要的不是生成速度，而是评审质量**。

**Service / repository 测试的典型请求**：生成 [[JUnit 5]] + Spring Boot + [[Testcontainers]] 测试；**一个 test method 对应一个 flow、一条 business rule**。生成的方法应：

- 以所覆盖的 flow / rule 命名；
- 通过注解引用 use case ID；
- 用 **postconditions 作 assertions**；
- **避免检查内部实现细节**。

**Vaadin UI 测试**：AIUP Marketplace 提供 `/browserless-test` slash command——输入用例与相关 view class，生成基于 flows 中可观察 UI 行为的 Browserless Testing 骨架，保持与套件其余部分一致的约定（Marketplace 见第 7 章）。

**接受生成测试前的三问审查**：

1. Assertion 是否匹配用例中的 postcondition？
2. Setup 是否只反映声明的 preconditions？
3. 规则被违反时，测试**真的会失败**吗？

> [!warning] 第三问必须实证
> 第三问要求**拿一个故意破坏的实现去跑测试**。如果移除某条 validation check 后测试不失败，测试就没有守住那条规则。

**用例变化时**：传入用例 diff + 现有测试类，Agent 提出增删改；对**每一个变更的方法**重复三问，**不只是新增的**。业务规则措辞的细微变化，可能产出「结构完全相同但断言错误」的测试。

### Coverage As Specification Completeness（p112）

| 覆盖率口径 | 问的问题 | 局限 |
|---|---|---|
| 传统代码覆盖 | 执行了多少行代码？ | 有用，但不够 |
| [[Spec-Driven Development]] 覆盖 | **规格的哪些部分被真正验证了？** | 目标是**完整规格覆盖** |

**完整规格覆盖的判据**：

- 每个 main success scenario → 对应 happy-path test。
- 每个 alternative / exception flow → 在重要处被覆盖。
- 每条 business rule → 在套件某处被断言。
- **未覆盖的代码行或许可以接受；未覆盖的业务规则是系统保护上的缺口。**

**让可追溯性在测试代码里显式化**：测试类名包含用例 ID 与名称，如 `UC002CreateFormTest`；测试方法指向它验证的 flow / rule；Java 中用专用注解结构化记录引用：

```java
@Test
@UseCase(id = "UC-02", scenario = "A1")
void create_form_without_title_shows_validation_error() {
}
```

> [!note] 覆盖报告的重心转移
> 从「代码执行」转向「规格验证」：哪些预期行为被保护、哪些仍缺失，一目了然。因为链接是显式的，AI Agent 也能在**规格层面**（而不只是代码层面）推理覆盖缺口。

> [!warning] 编号差异说明
> 本节的示例 ID 写作 `UC-02` / 类名 `UC002CreateFormTest`，与第 5 章运行示例 `UC-012` 不一致。这是原书用于示范注解写法的另一编号，不代表同一用例；不要混记为 UC-012 的测试。

### When Use Cases Change（p113）

规格驱动测试的价值在行为演进时显现。例子：用例原本只允许 active users 被分配任务；后来业务决定**管理员（administrators）**可在特殊情况下分配给 inactive users。

变更顺序：

1. 规格先动：更新 business rule、增加 alternative flow、评审批准。
2. 同步运行：实现变更，相关测试随之更新。
3. **其余系统的护栏启动**：
   - 新规则误让**所有用户**（而非仅管理员）分配给 inactive users → business-rule tests 失败。
   - 另一个用例隐式依赖旧限制 → 它的测试失败。
   - UI 反馈与新流不一致 → UI tests 失败。
4. 每次失败都指向**真实的对齐问题**，不是误报。

> [!warning] 跨章措辞不一致（需留意的矛盾）
> 第 5 章同一规则变更用 **Team Lead role**（`BR-012-2` 与 A1/A2）；第 6 章 p113–p114 用 **administrators** 描述同类变更。两处机制完全相同（规格先改 → 同步 → 护栏拦截），**角色名称不一致**，原文未统一。复习时按各自章节原文记忆，不要替它圆成同一套术语。

> [!note] 结论
> 没有派生测试，这些[[回归]]可能直到生产才被发现；有了它们，在同步阶段就被捕获。

### AI Generates Tests but Cannot Validate Them（p114）

AI 能做的事：从规格生成测试、用例变化时更新、帮助发现缺失覆盖。随着系统增长，保持规格与测试对齐越来越难，这些能力很有价值。

**AI 不能做的事**：判断生成的测试是否反映**预期行为**。测试可能看起来合理，却：

- 断言了错误的 postcondition；
- 编码了被误解的业务规则；
- 验证了根本没有干系人想要的东西。

因此生成的测试**必须人工评审**：断言对照规格、业务规则对照干系人意图、变更过的测试与**新生成的同等谨慎**。AI 加速机械工作，人工评审保护正确性。

### Key Takeaways（p115）

> [!abstract] 第 6 章落点
> 测试从系统用例派生：main / alternative / exception flows 与 business rules 直接映射为可执行检查，保护**可观察行为**而非实现细节——这正是重构与同步安全的前提。

- 业务应用的正确心智模型是 [[test trophy]]，**不是 [[test pyramid]]**；[[集成测试]]是核心层。
- Vaadin 应用的 E2E 两层：[[Browserless Testing]] 跑完整 UI 流程（含 navigation/validation），接近集成测试速度；[[Playwright]] 只留给真正要测浏览器行为的场景。
- [[TDD]] 仍有角色，但在 spec-first 流程内部；比 UI 更适合业务逻辑、service 与 API。
- 覆盖按**规格**判断，不只看代码执行；命名约定与注解让 traceability 可见且机器可读。
- AI 能高效生成与更新测试，**只有人工评审能确认测试表达了预期行为**。
- 有了稳固测试套件，下一问题是：哪些工具支持这种工作方式？第 7 章从 Markdown + Git 到 AIUP Marketplace 逐一讨论。

#### 复习检查清单（p115）

- [ ] 1. AI 时代测试的三重角色是什么？为什么说测试是对速度的反平衡？
- [ ] 2. 用例的六类元素分别派生出什么测试？默写映射表。
- [ ] 3. 「测试防火墙」保护其余 9 个用例的机制是什么？为什么是结构性属性？
- [ ] 4. 为什么测试必须绑在**可观察行为**而非内部结构上？这与同步可行性什么关系？
- [ ] 5. [[test trophy]] 与 [[test pyramid]] 的四/三层的形状差异是什么？为什么「宽腰」是刻意的？
- [ ] 6. 有 UI 与无 UI（REST/job）的用例，主测试各是什么？决策粒度是逐测试还是逐用例？
- [ ] 7. 列出 trophy 基座的 5 个静态分析工具；[[ArchUnit]] 在 Spring Boot 中能强制哪两条规则？
- [ ] 8. 单元测试为什么「数量多但不是主层」？默写原文两个业务规则例子。
- [ ] 9. 集成测试为什么是核心层？[[Testcontainers]] 起什么作用？基线的测试数量是多少？
- [ ] 10. Browserless 与 Playwright 的本质区别是什么？各自适用哪些场景？
- [ ] 11. UI 行为为什么不适合 test-first？UI 的正确三步顺序是什么？
- [ ] 12. AI 生成测试的三条验收审查问题是什么？第三问如何用实验验证？
- [ ] 13. 规格覆盖与传统代码覆盖问的问题有何不同？未覆盖的业务规则意味着什么？
- [ ] 14. 用例变化时，护栏会在哪三类地方报警？为什么说每次失败都是真实对齐问题？
- [ ] 15. 第 5 章与第 6 章对同类规则变更使用的角色名有何不一致？（提示：Team Lead vs administrators）

---

## 第 7 章 Tools for Spec-Driven Development（p116）

> [!abstract] 本章主线
> 一个常见误解是：[[Spec-Driven Development]] 需要专门工具、建模环境或专有平台。**并不需要**——文本编辑器 + Git + AI Agent 就够，因为核心制品简单、可评审、可版本化，没有私有格式。工具能让流程更容易一致地执行，但**纪律来自规格，不来自工具**。本章对比 [[Amazon Kiro]]、[[GitHub Spec Kit]] 与 [[AI Unified Process Marketplace]]，并给出选择标准与未来工具的四条判据。

> [!tip] 本章定位
> 把前三章的「方法论」映射到「可执行脚手架」。重点不是记产品特性，而是记住**共同洞察**：AI 在结构化制品上工作，比在含糊提示词上工作更可靠。

### Tools Are Optional, Discipline Is Not（p117）

| 场景 | 最低可行配置 |
|---|---|
| Solo developer / 小团队 | Markdown 文件 + AI Agent；规格提供纪律 |
| 团队变大、AI 使用频繁、开始出现不一致 | 工具变得有用 |

工具的职责**不是替代方法**，而是让方法更容易被**一致地**遵循。这条在任何规模都成立（holds at any scale）。

> [!note] 一句话记忆
> *The discipline comes from the specifications, not from tooling.*（p123 再次强调）

### A Shift in the Industry（p117）

AI 辅助开发的重心正在移动：

| 阶段 | 焦点 |
|---|---|
| 早期工具 | autocomplete 与 code generation |
| 较新工具 | 把**结构、可评审性、工作流纪律**重新放回中心 |

两个代表：[[Amazon Kiro]] 与 [[GitHub Spec Kit]]。风格与范围不同，但核心共识相同：**AI 应该从规格工作，而不是从措辞松散的提示词里发明行为**。这不是新思想，只是现在被写进商业产品与开源工作流。

### Amazon Kiro（p117）

[[Amazon Kiro]] 是一个强调 spec-driven development 与结构化实现指导的 **AI coding environment**。规格与项目 guidance 存放在**纯 Markdown**中。典型工作流使用三件制品：

| 制品 | 内容 |
|---|---|
| `Requirements.md` | 捕获 intent 与 acceptance criteria |
| `Design.md` | 记录架构方向与决策 |
| `Tasks.md` | 把 design 转成 Agent 可执行的步骤 |

这让 AI 交互更可预测：Agent 不是被简单要求「build a feature」，而是沿着 **requirements → design → tasks** 的**制品链**执行。

> [!note] 与 AIUP 的关系：兼容而非竞争
> [[AI Unified Process]] 以**系统用例**为可执行行为契约；Kiro 以 **requirements → design → tasks** 工作流为中心。实践中，**系统用例可以在更宽泛的 Kiro 式流程内部提供行为精度**（behavioral precision）。

### GitHub Spec Kit（p118）

[[GitHub Spec Kit]] **不是 IDE**，而是一套用于结构化、规格驱动 AI 开发的 toolkit + workflow：

- `specify` CLI tool；
- `.specify` directory：面向 AI 的项目记忆；
- slash commands：强制**工作流顺序**。

**显式生命周期（5 步）**：

1. Constitution
2. Specification
3. Planning
4. Tasks
5. Implementation

每一步产出**版本化的 Markdown 制品**。强项是 **workflow enforcement**：减少 prompt chaos，代之以围绕**命名制品 + 有序步骤**的可预测交互；让团队更难跳过「代码生成前本该发生的思考」。

> [!note] 与 AIUP 的侧重差异
> AIUP 侧重**行为精度与可追溯性**；Spec Kit 侧重**围绕既定生命周期的纪律化编排（disciplined orchestration）**。

### The AI Unified Process Marketplace（p119）

[[AI Unified Process Marketplace]] 是作者为实现这套方法打包的**实践实现**，**不是必需产品**。它把 spec-driven 工作流、guidance 与 stack-specific 能力打包给真实项目使用；作者之所以做它，是因为现有工具没能按真实项目所需的方式打包流程与 stack guidance。

- 目前为 **Claude Code** 打包（提供安装模型与 slash-command 工作流），但底层 **skills 不限于 Claude Code**，方法论与 skill 概念是**可移植的**。
- Skill = 可复用的结构化能力，引导 Agent 完成一个明确任务：写需求、建实体模型、起草用例、在特定栈实现用例。

**Marketplace 提供三类内容**：

- Core AI Unified Process skills
- Stack-specific skills
- MCP server integrations

仓库地址（原文核实）：`https://github.com/AI-Unified-Process/marketplace`

> [!note] 定位
> 它把 AIUP 知识打包成**可复用、可版本化**的组件，可被一致地安装与执行。但**底层思想比具体实现更重要**。

### Core vs. Stack Plugins（p119）

Marketplace 的关键架构决策：**方法论与执行分离**（separation between methodology and execution）。方法论保持稳定，执行层随技术栈变化。

#### Core Plugin（p120）

`aiup-core` 是 **stack-agnostic** 的，提供核心规格制品的 skills，在 Claude Code 中以 slash commands 形式可用：

```text
requirements
entity-model
use-case-diagram
use-case-spec
```

- 只操作 `/docs` 制品。
- 理解：requirements conventions、system use case structure、[[可追溯性|traceability rules]]、ID consistency、observable behavior enforcement。
- **不懂**任何 framework、database 或 UI library——这正是方法论保持稳定的原因。

#### Stack Plugins（p120）

书中例子用 `aiup-vaadin-jooq` plugin，能力包括 Flyway migration 生成、用例实现、browserless testing、Playwright testing。在 Claude Code 中调用形式：

```text
flyway-migration
implement
browserless-test
playwright-test
```

**Stack plugin 是把稳定流程模型接到具体技术生态的扩展点**：一个团队用 [[Vaadin]] + Spring Boot + [[jOOQ]] + Flyway，另一个可用 React、.NET 或完全不同的栈；**新增栈无需改动 AIUP 本身**。

> [!warning] 易错点
> Core 与 Stack 的边界是**是否绑定技术栈**：`use-case-spec` 属于 core（只处理 `/docs`），`implement UC-001` 属于 stack plugin（要产出具体框架代码）。不要把它们混为同一层。

### Skills and Slash Commands（p121）

- **Skill** = 过程知识的可复用单元。
- 在 Claude Code 中，**slash command 只是 skill 的调用形式**。

```text
/use-case-spec UC-001
/implement UC-001
/browserless-test UC-001
```

这些**不是 ad hoc prompts**，而是对结构化 skill 的直接调用：AI 不是从零即兴，而是遵循**打包好的过程知识**。因为 skills 不绑定 Claude Code，同一过程知识可适配其他 Agent 环境——两者区别**主要是概念上的，而非操作上的**。

### MCP Integration（p121）

[[MCP]]（Model Context Protocol）是把 AI 应用连接到外部系统与工具的**开放标准**。Marketplace 可以集成它。

**为什么需要**：Agent 进入实现步骤时需要准确技术知识。仅靠训练数据的问题——有 cutoff date、包含错误、随 API 变化而过时——会产出「看起来合理但编译不佳、用了废弃方法、猜错 API」的代码。

**实践方式**：

- 不猜复杂查询的 [[jOOQ]] DSL 模式 → 查 **jOOQ MCP server**。
- 不发明 browserless testing 方法 → 问 **Vaadin MCP source** 当前 API 与签名。
- 结构化来源包括：Vaadin API documentation、jOOQ DSL references、Vaadin testing patterns、Playwright automation documentation。

**MCP sources 可暴露的知识类型**：framework documentation、DSL references、testing patterns、API schemas、company-internal coding standards、architecture guidelines。合适的组合取决于项目——这也是 Marketplace 被设计成**层（layer）而非封闭产品**的原因之一。

```text
Specifications define what the code should do.
MCP helps the agent do it correctly in the chosen stack.
```

> [!note] 二者合起来
> 规格提供**行为指导**，MCP 提供**技术落地依据**（technical grounding）。

### The Marketplace As a Process Layer（p122）

传统工具试图成为「工作发生的主要场所」；AIUP Marketplace 采取不同角色：

- **不**锁定 IDE；
- **不**要求特定 AI Agent；
- **不**强制私有格式；
- 提供可被不同 Agent、不同环境使用的**打包过程知识**。

可与不同 AI Agent 一起使用，可与 [[Amazon Kiro]] 或 [[GitHub Spec Kit]] 组合，也可独立使用。它标准化的是「AI Agent 如何与规格交互」。

> [!tip] 关键心智模型
> 把它理解成**process layer（过程层）**，而不是又一个开发工具。它不与 Kiro / Spec Kit 竞争，而是可叠加在两者之上。

### Choosing the Right Tool（p123）

选择取决于**团队规模、AI 使用程度、需要多少工作流强制**：

| 情形 | 推荐 | 理由 |
|---|---|---|
| Solo / 小团队，刚开始 AI 辅助开发 | **不需要专门工具**：Markdown + Git + `CLAUDE.md`/`AGENTS.md` + Agent | 纪律来自规格；零工具成本 |
| 团队增长、多人并行用 Agent，提示风格不一、步骤被跳过、规格质量参差 | [[GitHub Spec Kit]] | 轻量、CLI-based、强制工作流顺序；适合已用 GitHub、不想换 IDE 的团队 |
| 偏好完整 IDE，希望 AI 在编辑器内贴近结构化制品工作 | [[Amazon Kiro]] | 三制品结构自然映射 AIUP 阶段；IDE 集成让流程对全员可见 |
| 要跨项目 AI 行为一致、stack guidance 打包成 skills、可换 Agent 而不重写流程 | [[AI Unified Process Marketplace]] | 可叠加在上述任一工具之上；提供可复用、可版本化的过程知识 |

> [!note] 核心判断
> Marketplace **不替代** Kiro 或 Spec Kit，而是补上「跨项目一致、栈专用指导、Agent 可替换」这一层。

### How the Tools Compare（p123）

> [!info] 建议复习原书图表：第 123–124 页 - Figure 7-1 / Table 7-1 Tool Comparison
> 语料中 Figure 7-1 只有图注、无图像；Table 7-1 的首列与部分单元格在 PDF 文本层被拆成单字母（`A L`、`A I E`、`P`、`R`、`S M P M` 等）。下表按同章正文的明确描述还原；核心结论：**四种方案都用纯 Markdown，差异在于「在 Markdown 之上构建了什么」以及采用成本。**

| Option | Primary role | Integration style | Workflow enforcement | Main point |
|---|---|---|---|---|
| Plain Markdown + AI agent | Team discipline（靠团队纪律） | AI agent | Manual / none | 最灵活、零工具；小团队起点 |
| [[Amazon Kiro]] | Structured workflow | Dedicated AI environment | High | IDE 内三制品链（requirements→design→tasks） |
| [[GitHub Spec Kit]] | CLI workflow enforcement | CLI（GitHub-oriented） | High | 有序生命周期 + `.specify` 项目记忆 |
| [[AI Unified Process Marketplace]] | Process layer + stack guidance | Skills / plugins / MCP（可叠加） | Configurable | 可复用、可版本化过程知识；Agent 可换 |

**四种方案都用 plain Markdown 的原因**（不是巧合）：人和 AI 都可读、Git 可版本化、无需专有工具。差异全在**建在这层地基之上的东西**。

**采用成本（表格未体现，原文补充）**：

| 方案 | 采用成本 |
|---|---|
| Amazon Kiro | 需要**换 IDE** |
| GitHub Spec Kit | 需要学一个 CLI 工具与一套新生命周期 |
| AIUP Marketplace | 需要装插件、理解 skill 模型 |
| Plain Markdown | 只需要**纪律** |

> [!tip] 采用原则
> *Start with the least you need, and add tooling when you feel the pain that the tool solves.* 从最少配置开始，感到痛点了再加工具。

### What to Expect from Future Tools（p124）

工具格局变化很快：Amazon Kiro 与 GitHub Spec Kit 两年前还鲜为人知；下一代工具会同样快速出现，今天的部分工具会大变或消失。**选工具不是押注赢家，而是理解哪些属性重要**：

| 属性 | 含义 | 为什么重要 |
|---|---|---|
| **Open artifact formats** | 规格以开放格式（如 plain Markdown in Git）存储 | 私有格式造成 lock-in；应用变了/消失了就读不到自己的规格。Markdown = 可读、可版本化、可移植的保证 |
| **Agent independence** | 不绑定单一模型/供应商，把 Agent 当**可替换组件** | 模型在进步、供应商改价、新 Agent 出现；AIUP 天生 agent-independent |
| **Reviewability** | 让 AI 行为更**可预测、可见**，不隐藏生成过程 | SDD 的价值来自「每个重要决定都经过可评审制品」；隐藏 AI 行为的工具方向错误 |
| **Incremental adoption** | 允许从工作流的一部分开始，逐步扩展 | 要求一次全改的工具不会被采用；可只用 use case specifications 就获得大部分收益 |

> [!note] 结论
> 这四条比任何短期功能列表都重要——它们区分「为长期、可维护的 AI 辅助开发而造」与「只为一个好看的 demo 而造」。

### Key Takeaways（p126）

> [!abstract] 第 7 章落点
> 规格驱动开发依赖**纪律化的规格**，不依赖工具。[[Amazon Kiro]]、[[GitHub Spec Kit]]、[[AI Unified Process Marketplace]] 都把结构化制品、版本化与工作流顺序放在中心；风格与范围不同，共识相同：**AI 从规格工作，结果更好**。

- Marketplace 展示了一种落地方式：**过程知识可被打包、版本化、复用**，让 AI 行为跨项目、跨团队、甚至跨不同 Agent 保持一致。底层思想比具体实现更重要。
- 选择取决于团队规模、AI 使用程度与所需的工作流强制性；从 Markdown + Git 起步即可。
- 四种方案都基于 plain Markdown；差别在 IDE / CLI / skills+MCP 等上层建筑与采用成本。
- 评估未来工具看四条：开放制品格式、Agent 独立性、可评审性、增量采用。
- 下一章用一个简单 task manager 把全流程走通：需求 → 用例规格 → 实体模型 → 实现 → 测试。

#### 复习检查清单（p126）

- [ ] 1. 为什么说 spec-driven development 不需要专门工具？「纪律来自哪里」的原句是什么？
- [ ] 2. AI 辅助工具的重心发生了什么转变？两个代表产品是什么？
- [ ] 3. [[Amazon Kiro]] 的三件 Markdown 制品是什么？它与 AIUP 如何互补？
- [ ] 4. [[GitHub Spec Kit]] 不是 IDE 是什么？写出五步生命周期与 `specify`/`.specify`。
- [ ] 5. Spec Kit 与 AIUP 的侧重差异分别是什么？
- [ ] 6. Marketplace 是否为必需产品？它目前为哪个环境打包，skills 是否可移植？仓库地址是什么？
- [ ] 7. Marketplace 提供哪三类内容？为什么说思想比实现重要？
- [ ] 8. Core 与 Stack plugin 边界在哪？默写 `aiup-core` 的四个 slash commands 与 `aiup-vaadin-jooq` 的四个。
- [ ] 9. Skill 与 slash command 是什么关系？举出三个调用实例并说明它们为何不是 ad hoc prompts。
- [ ] 10. MCP 解决什么问题？在 UC-012/实现步骤中如何查 jOOQ 与 Vaadin 知识？MCP sources 可暴露哪些知识类型？
- [ ] 11. 为什么 Marketplace 被称作 process layer 而非工具？它能否与 Kiro / Spec Kit 叠加？
- [ ] 12. 四种选择情形分别推荐什么工具？各自采用成本是什么？
- [ ] 13. 默写工具对比表的四列；为什么四种方案都用 plain Markdown？
- [ ] 14. 未来工具的四条判据是什么？为什么它们比短期功能列表重要？

---

## 相关笔记

- [[Spec-Driven Development]]
- [[AI Unified Process]]
- [[AI Unified Process Marketplace]]
- [[系统用例]]
- [[UC-012]]
- [[需求]]
- [[实体模型]]
- [[业务规则]]
- [[guideline files]]
- [[CLAUDE.md]]
- [[AGENTS.md]]
- [[Skills]]
- [[Plugins]]
- [[MCP]]
- [[Amazon Kiro]]
- [[GitHub Spec Kit]]
- [[可执行规格]]
- [[可追溯性]]
- [[回归保护]]
- [[test trophy]]
- [[test pyramid]]
- [[TDD]]
- [[端到端测试]]
- [[集成测试]]
- [[Browserless Testing]]
- [[Playwright]]
- [[Testcontainers]]
- [[ArchUnit]]
- [[JUnit 5]]
- [[Vaadin]]
- [[jOOQ]]
- [[Karibu]]

## 第 8 章 Case Study: Building a Simple Task Manager（p127）

> [!abstract] 本章主线
> 用一个"小而完整"的 Task Manager 仓库，把 [[Spec-Driven Development]] + [[AI Unified Process]] + Claude Code 的全流程走一遍：vision → requirements → [[实体模型]] → [[用例图]] → scaffold → migration → 用例规格 → 实现 → UI 单元测试 → [[端到端测试]]，共 10 步，每步对应一个 Git tag。目标是"能被复用"而非"功能丰富"（p127）。项目是 learning sandbox，不是生产系统（p146）。

> [!tip] 本章读法
> 先记住一句话：**一份规格，三份派生产物**（实现、单元测试、E2E 测试）（p145）。10 步都是这句话的展开；最后"先改规格再同步"的迭代段落才是本章真正的考点（p145）。

**技术栈（p127）——业务应用导向，不是通用要求：**

| 层次 | 技术 | 角色 |
|---|---|---|
| 应用框架 | [[Spring Boot]] | 应用骨架与运行时 |
| 前端 | [[Vaadin]] | UI 视图 |
| 数据库访问 | [[jOOQ]] | 类型安全查询 |
| 数据库 | [[PostgreSQL]] | 持久化 |
| 本地数据库 | [[Testcontainers]] | 本地自动拉起 PostgreSQL |

> [!note] 项目定位（p127）
> 原文："It is not trying to be the ultimate task manager. It exists to show how specifications, code, and tests can evolve together without drifting apart."（p127）

### Project Setup（p127）

#### Local Setup（p128）

| 前置条件 | 版本 / 来源 | 关键说明（p128） |
|---|---|---|
| Java | **25 或更高**；任意 JDK 发行版 | Eclipse Temurin（https://adoptium.net/en/temurin）；Linux/macOS 可用 https://sdkman.io 管理版本 |
| Docker | https://www.docker.com/get-started | 启动应用前必须处于运行状态 |

> [!warning] Docker 未启动的失败模式（p128）
> 原文明确："If Docker is not running, Testcontainers cannot start PostgreSQL and the application will fail with a connection error." 这是本地环境最常见的假性"应用 bug"。

#### Get the Code（p128）

```bash
git clone https://github.com/ai-unified-process/task-manager.git
cd task-manager
./mvnw spring-boot:test-run
```

`./mvnw spring-boot:test-run`（p128）以 **test classpath** 启动应用，通过 [[Testcontainers]] 拉起 [[PostgreSQL]]，并在浏览器中打开应用。

> [!info] 建议复习原书图表：第 129 页 - Figure 8-1 Login Screen
> 语料中仅保留图注 "Figure 8-1. Login Screen"，PDF 提取文本未包含图像内容，**无图可复核**。核心结论：应用启动后首先呈现登录界面，这是验证 Java 25 + Docker + Testcontainers 环境已就绪的可观察信号。

#### Steps（p129）

> [!note] 10 步 = 10 个 Git tag（p129-130）
> 每步可用 `git checkout <tag>` 停在该时刻的精确状态。原文表格中 Step 7–10 的 Tag 写作缩写，正文 checkout 命令使用完整名——这是语料中的不一致，见下方 warning。

| Step | Tag（p129-130 表） | Tag（正文 checkout） | Description（原文表） | 产物 |
|---|---|---|---|---|
| 1 | `init` | `init` | Vision and initial project setup | `docs/vision.md` |
| 2 | `requirements` | `requirements` | R（截断） | `docs/requirements.md` |
| 3 | `entity_model` | `entity_model` | E（截断） | `docs/entity-model.md` |
| 4 | `use_cases_diagram` | `use_cases_diagram` | U（截断） | `docs/use_cases.puml` |
| 5 | `scaffolding` | `scaffolding` | P（截断） | 应用骨架 |
| 6 | `database_migration` | `database_migration` | D（截断） | Flyway 脚本 |
| 7 | `spec_U` | `spec_UC-006` | First use case specification | 首个用例规格 |
| 8 | `implement_U` | `implement_UC-006` | U（截断） | 实现 |
| 9 | `test_U` | `test_UC-006` | Browserless tests | UI 单元测试 |
| 10 | `e2e_U` | `e2e_UC-006` | E / P（截断） | Playwright E2E |

```bash
git checkout <tag>
```

> [!warning] 两处文本残缺/不一致（p129-130）
> ① Tag 表中的 Step 2–6、8–10 描述只剩单个字母（R/E/U/P/D），系 PDF 文本抽取截断；本表按正文步骤标题补全。② Step 7–10 的 tag 在表中为 `spec_U`/`implement_U`/`test_U`/`e2e_U`，正文 checkout 命令却是 `spec_UC-006`/`implement_UC-006`/`test_UC-006`/`e2e_UC-006`。以正文命令为准。

### Using the AI Unified Process Tools（p130）

> [!note] 工具不是前提（p130）
> - 最小可用配置：**一个 capable AI agent + Markdown 文件 + Git + 清晰规格**。
> - 可选工具与 slash commands 文档：https://unifiedprocess.ai/tools.html
> - 工具只提供 templates、structure、guardrails，"**do not change the workflow**"（不改变工作流）。
> - 本章斜杠命令只是示例，"there to illustrate a disciplined way of working, not to suggest that the process depends on specific command names"。

> [!tip] 复习建议（p130）
> 不要背命令名。考的是"命令背后的产物与顺序"——命令名是可替换的接口，规格优先的顺序才是纪律。

### The Case Study Repository（p130）

> [!note] 中心规则（p130）：`/docs` 文件夹持有系统行为的权威描述，即 [[单一事实来源]]
> ```text
> /docs
> ├── vision.md
> ├── requirements.md
> ├── entity-model.md
> └── use-cases
>     ├── UC-001-create-task.md
>     ├── UC-002-view-task-list.md
>     └── ...
> ```
> 实现代码与测试位于 `src/main` 与 `src/test`（p131）。

> [!warning] 命名不一致（p130-131 与 p139）
> 目录示例中用例文件名是 `UC-001-create-task.md`、`UC-002-view-task-list.md`（连字符 + 小写描述），而 Step 7 正文写作 `UC-View_Team_Tasks.md`（下划线 + 驼峰），后续又统一为 `UC-006`。语料未解释该差异，复习时以 **UC-### 编号 + 追踪性** 为要点。

### Step 1: Start with the Vision（p131）

- 文件：`docs/vision.md`；**没有 slash command**，由人基于对问题与用户的理解手写（p131）。
- 刻意只支持少量流程（p131）：Create a task / List tasks / Complete a task / Handle basic validations and statuses —— 足以演示"想法到实现"的完整闭环。

**Vision 原文要点（p131）：**

| 字段 | 内容 |
|---|---|
| 名称 | **Simple Task Manager** — collaborative web application，帮助团队清晰可控地管理任务 |
| 三个聚焦 | **observable behavior**、**clear rules**、**traceability** from requirements to code and tests |
| 用途 | 作为 case study 演示 [[Spec-Driven Development]] with the [[AI Unified Process]] |
| 目标 | "not to be feature-rich, but to be **well specified**" |

**Business Goals（p132）四条：**

1. Enable teams to create, assign, and complete tasks
2. Ensure users see and change only tasks they are allowed to access
3. Enforce clear task workflows and business rules
4. Keep specifications, implementation, and tests consistent over time

```bash
git checkout init   # 输出提示 detached HEAD 状态（p132）
```

> [!tip] 为什么 vision 要短（p131）
> "deliberately small and easy to review" —— 第一步的成功标准是**可评审**，不是完备。

### Step 2: Write the Initial Requirements（p132）

- 产物：`docs/requirements.md`（p132）。
- 编号约定（全书通用）：

| 前缀 | 含义 |
|---|---|
| `FR-###` | 功能需求（functional requirements） |
| `NFR-###` | 非功能需求（non-functional requirements） |
| `C-###` | 约束（constraints） |

- 此时需求只记录 **intent，不写详细交互流**：定义系统**必须支持什么**，让后续用例描述**该行为如何工作**（p132）。

**三条 FR 示例（p133）：**

| ID | Title | User Story |
|---|---|---|
| FR-001 | Create Task | As a team member, I want to create tasks so that I can capture work items for my team. |
| FR-002 | Assign Task | As a team lead, I want to assign tasks to team members so that work is distributed clearly. |
| FR-003 | Complete Task | As a team member, I want to mark tasks as complete so that progress is visible to the team. |

```bash
/requirements          # 基于 vision 提议初始需求集，结果仍需人工评审（p133）
git checkout requirements
```

> [!note] 轻量但已具备三性（p133）
> "already versioned, reviewable, and traceable" —— 这是需求目录与口头需求的分界线。

### Step 3: Define the Entity Model（p133）

- 产物：`docs/entity-model.md`；命令 `/entity_model`（p133）。

**四个核心概念（p134）：** `Team`、`Task`、`TeamMembership`、`TaskAudit`

**Task 实体的九个属性（p134）：** `id`、`team_id`、`title`、`description`、`status`、`assigned_to`、`created_by`、`created_at`、`updated_at`

> [!note] 实体模型是共享词汇，不是数据库草图（p134）
> "It is the shared vocabulary of the system." 这里定义的名字会在**规格、schema 变更、代码、测试**中复用。

> [!warning] 先模型后 schema（p134）
> "the database schema should not invent concepts that were never agreed on in the model." 若迁移脚本出现模型里没有的概念，说明流程被绕过。

```bash
git checkout entity_model
```

### Step 4: Create the Use Case Diagram（p135）

- 产物：`docs/use_cases.puml`，[[用例图]] 用 PlantUML 描述；命令 `/use-case-diagram`（p135）。
- 两个用途（p135）：
  1. 给干系人快速展示**系统范围**；
  2. 充当"哪些用例还缺详细规格"的 **checklist**。

> [!info] 建议复习原书图表：第 136 页 - Figure 8-2 Use Case Diagram
> 语料中仅保留图注 "Figure 8-2. Use Case Diagram"，**未包含图像内容**。核心结论：先画高层用例图定边界，再写详细用例；图本身即"详细规格待办清单"，能防止用例遗漏。

```bash
git checkout use_cases_diagram
```

### Step 5: Scaffold the Project（p137）

- 目的：在核心规格就位后建立技术起点（application skeleton），让 vision / requirements / entity model / use case diagram 有地方"变成可执行"（p137）。
- 本案例用 [[Spring Boot]] + [[Vaadin]] + [[jOOQ]]；原文强调这"reflects the stack used throughout the example, **not a general requirement** of spec-driven development"（p137）。
- 生成方式：Spring Initializr 或已含 Vaadin UI + jOOQ 的模板（p137）。
- **没有专用 slash command 是 intentional**：项目 bootstrapping 强依赖技术栈，用生态标准生成器/模板处理更好（p137）。
- 验收标准：项目能成功构建，成为后续迁移、用例实现、测试派生的基础（p137）。

> [!note] 关键句（p137）
> "The scaffold is not the outcome of the process. It is only the foundation that allows the real work to begin." 换团队换栈，workflow 不变：**specifications still come first**。

```bash
git checkout scaffolding
```

### Step 6: Database Migration（p138）

- 命令 `/flyway-migration`；基于 Step 3 的 [[实体模型]] 创建 [[Flyway]] 迁移脚本（p138）。
- 生成的表：`teams`、`tasks`、`team memberships`、`task audit records`（p138）。
- 版本化脚本示例：`V002__create_team.sql`、`V003__create_team_membership.sql` …（p138）；schema 以受控、可重复的方式演进。
- 规格驱动含义：脚本由模型派生，不是 ad hoc 发明；属性名、类型、关系与 `docs/entity-model.md` 一致（p138）。

```sql
create table task
(
    ...
    constraint fk_task_team foreign key (team_id) references team (id),
    ...
);
```

> [!warning] SQL 主体缺失（p138-139）
> `create table task` 的字段定义在语料中大面积空白，仅上述外键约束可读。复习时抓住"**模型 → 迁移**的字段/关系直接映射"这一结论，不要臆造字段列表。

```bash
git checkout database_migration
```

### Step 7: Write the First Use Case Specification（p139）

- 系统用例位于 `docs/use-cases/`（p139）。
- **每个系统用例包含六部分（p140）：**

| # | 组成 |
|---|---|
| 1 | Preconditions |
| 2 | Main success scenario（带编号步骤） |
| 3 | Alternative flows（带明确触发条件） |
| 4 | Postconditions |
| 5 | Explicit business rules |
| 6 | References to linked requirements（FR / NFR / C） |

- 选 **UC-006: View Team Tasks** 的理由：简单到能演示完整流程，又丰富到能展示 filtering、data display 和 role-based behavior（p140）。
- 命令 `/use-case-spec UC-006`（marketplace skill，内含 [[用例规格]] 模板）（p140）。

**UC-006 规格节选（p140-141）：**

```text
Use Case: View Team Tasks
Overview
  Use Case ID: UC-006
  Use Case Name: View Team Tasks
  Primary Actor: Team Member
  Goal: View all tasks belonging to a team to understand the team's workload
  Status: Documented

Preconditions
  - User is authenticated

Main Success Scenario
  1. User navigates to the team tasks view.
  2. System determines the teams the user belongs to.
  3. If the user belongs to exactly one team, the system selects it.
  4. If the user belongs to multiple teams, the system shows a team selector
     and the user selects a team.
     - If the user has multiple teams, the system selects the last used team
  5. System retrieves tasks for the selected team.
  6. System displays the task list.

Business Rules
  BR-001: Team Membership Required
  Only users who are members of a team can view that team's tasks.
```

> [!warning] 两处规格矛盾/缺失（p140-141）
> ① 主成功流第 4 步说"多团队时显示选择器由用户选"，其下子项又说"系统选择上次使用的团队"——**到底自动选还是用户选，原文未澄清**。② 此处只列 BR-001，但 Step 9 测试注释出现 BR-002（All Team Tasks Visible）与 BR-003（Task List Ordering，按 `updated_at DESC` 排序），规格节选未展示它们。

```bash
git checkout spec_UC-006
```

### Step 8: Implement the Use Case（p141）

- 流程从 "Specify" 切换到 "Generate"：agent 读规格生成 **[[Vaadin]] view、service classes、[[jOOQ]] queries、translations**（p141）。
- 核心原则：**code is derived from the specification, not invented**（p141）。字段名、校验规则、流程步骤与用例文档一一对应；规格说可按 status 过滤，生成的 view 就有 status filter。
- 生成的 UI 逻辑示例（p142）：

```java
statusFilter.addValueChangeListener(event ->
    taskGrid.setItems(taskService.findTasks(teamId, event.getValue())));
```

- [[CLAUDE.md]] guardrails 在此兑现：agent 遵循 scaffold 阶段已定义的包结构、命名约定、架构模式（p142）。

```bash
/implement UC-006
git checkout implement_UC-006
```

> [!note] 一份规格驱动三份产物（p145）
> 实现、UI 单元测试、E2E 测试都由同一规格驱动："**one spec, multiple derived artifacts**"。

### Step 9: Write UI Unit Tests（p142）

- 测试从同一用例规格派生；**Browserless Testing**：快速、内存中的 Vaadin view 单元测试，**无需启动浏览器**（p142）。
- 映射规则：main success scenario → happy-path test；alternative flows → 额外测试用例（p142-143）。
- 测试注释明确追踪到用例与业务规则（p142-143）：

```text
UC-006 Main Success Scenario: User with single team Steps 1-3:
User navigates to view, system determines teams, auto-selects single team
BR-001: Team Membership Required
BR-002: All Team Tasks Visible
BR-003: Task List Ordering (sorted by updated_at DESC)
```

- 测试骨架（语料部分字符缺失，保留可读结构）（p143）：

```java
@Test
void user_with_single_team_sees_tasks() {
    // Given: User with access to exactly one team
    // When: User navigates to the team tasks view
    getCurrent().navigate(TaskView.class);
    // Then: System auto-selects the single team
    // ... ComboBox withLabel("Team")
    // And: Team selector is read-only
    assertSoftly(softly -> { ... });
}
```

```bash
/browserless-test UC-006
git checkout test_UC-006
```

> [!note] 测试存在的原因（p143）
> "this test exists because the behavior exists in the use case, **not because someone later remembered to add it**." —— 覆盖度是规格的派生属性，不是人的记性。

### Step 10: Write End-to-End Tests（p144）

- 用 [[Playwright]] 写 [[端到端测试]]：真实浏览器 + 完整应用栈（含数据库）（p144）。
- 与 browserless 互补：验证完整系统而非单个组件，捕获单元测试发现不了的集成问题（p144）。
- 示例骨架（语料部分缺失）（p144）：

```java
@Test
void user_with_single_team_sees_tasks() {
    // Given: User with access to exactly one team
    // Then: System auto-selects the single team
    // teamSelector = ... .filter(new Locator.FilterOptions().setHasText("Team"));
    assertThat(teamSelector.isVisible()).isTrue();
}
```

```bash
/playwright-test UC-006
git checkout e2e_UC-006
```

> [!warning] 语料笔误（p144-146）
> 原文写作 "browerless tests"（拼错）；迭代段出现 `/browerless-test UC-006` 与 `/playwright_-est UC-006`，与 Step 9/10 的正确命令 `/browserless-test`、`/playwright-test` 不一致。以 Step 9/10 为准。

### Iteration: Change the Spec First, Then Sync（p145）

> [!abstract] 本节是第 8 章的核心考点（p145-146）
> 场景：干系人要求 UC-006 的任务列表增加 **priority 列并定义排序规则**。传统做法是直接改代码、测试后补或不补 → 文档与实现漂移。AI Unified Process 的顺序永远相同。

**固定四步顺序（p145-146）：**

| # | 动作 | 细节 |
|---|---|---|
| 1 | **Update the specification** | 在 [[实体模型]] 加 priority 属性；在用例加新列 + 排序 [[业务规则]]；趁修改成本还低时与干系人评审 |
| 2 | **Generate a migration if needed** | 模型变了 → `/flyway-migration`；只改业务规则 → 跳过 |
| 3 | **Re-run `/implement UC-006`** | agent 读更新后的规格**调整现有代码，不从头开始** |
| 4 | **Re-run browserless + Playwright 测试** | 新规则产生新测试用例；未变行为的既有测试保持不变 |

- **Bug 修复同理**：bug 意味着规格不完整，或代码与规格不符。先查规格；规格对 → 重跑实现命令；规格错 → 先修规格（p146）。
- 价值：防止"代码能跑但没人能解释"；让 AI 更有效，因为 agent 读的是更新后的规格而不是猜测模糊指令（p146）。
- 结论：**加功能、改规则、修 bug，workflow 不变；命令不变，只有规格变**（p146）。

> [!tip] 迭代口诀（p145-146）
> **Change the spec first, then sync.** 规格优先顺序是防止漂移的唯一闸门。

### Key Takeaways（p146）

> [!abstract] 第 8 章要点（p146-147）
> | # | 要点 |
> |---|---|
> | 1 | `/docs` 是 [[单一事实来源]]；vision、requirements、entity model、system use cases 永远先于代码 |
> | 2 | 业务规则变化时**规格先变**，代码与测试跟随 |
> | 3 | [[系统用例]] 承担主要工作：以精确结构化形式描述[[可观察行为]]，同一文档驱动实现、单元测试、E2E 测试（**one spec, three derived artifacts**） |
> | 4 | 结果是 controlled evolution：变化小、可追踪、与已记录意图对齐 |
> | 5 | 下一章：系统变大、多团队并行时，[[限界上下文]] 如何保持规格可管理，AI 接管机械工作后工程师角色如何变化 |

#### 复习检查清单（p146-147）

- [ ] 1. Task Manager 的五项技术栈是什么？各自承担什么角色？
- [ ] 2. 本地运行需要哪两个前置条件？Docker 未启动会出现什么错误？
- [ ] 3. 克隆仓库并启动验证的三条命令是什么？`test-run` 做了什么？
- [ ] 4. 10 个步骤分别对应哪些 Git tag？Step 7–10 的 tag 在表格与正文中有何差异？
- [ ] 5. AI Unified Process 工具的定位是什么？为什么"流程不依赖具体命令名"？
- [ ] 6. `/docs` 目录结构包含哪些文件？实现代码与测试放在哪里？
- [ ] 7. Vision 的四个 Business Goals 是什么？为什么 vision 要 "deliberately small"？
- [ ] 8. 编号约定 `FR`/`NFR`/`C` 分别代表什么？Step 2 的三条 FR 示例是什么？
- [ ] 9. 实体模型包含哪四个概念？Task 的九个属性是什么？
- [ ] 10. 为什么说实体模型是 "shared vocabulary" 而非数据库草图？
- [ ] 11. 用例图用什么格式存储？它的两个用途是什么？
- [ ] 12. Step 5 为什么说没有专用 slash command 是 intentional？
- [ ] 13. Flyway 迁移脚本的命名示例是什么？它如何从实体模型派生？
- [ ] 14. 一个系统用例规格必须包含哪六部分？
- [ ] 15. 为什么选 UC-006: View Team Tasks 作为首个详细用例？其主成功流六步是什么？
- [ ] 16. UC-006 规格中存在哪处内部矛盾？BR-002/BR-003 出现在哪里？
- [ ] 17. 迭代时"先改规格再同步"的四步顺序是什么？Bug 修复如何套用？

---

## 第 9 章 Scaling Spec-Driven Development（p148）

> [!abstract] 本章主线
> 规格驱动开发对个人/小团队自然成立；规模化时瓶颈从"编码"转移到"**意图清晰**"。保护清晰的结构机制是 [[限界上下文]]，配套小团队、[[限界所有权]]、轻量但严格的治理、[[Kanban]] 流、独立 [[DevOps]] pipeline 与 [[规格仪表盘]]（p148）。一句话："If specifications are the single source of truth, then scaling depends on keeping them small enough to understand."

> [!tip] 本章定位
> 第 9 章不谈新工具，谈**结构**：架构边界、团队边界、流程边界、可见性边界。复习时把每一节都还原成"范围太大 → 用什么边界切小"这一条主线。

### Scaling Changes the Bottleneck（p148）

| 维度 | 传统开发 | 规格驱动 + AI（p148-149） |
|---|---|---|
| 规模化手段 | **加人** | 保持规格小到可理解 |
| 主要瓶颈 | 编码速度与协调开销 | **意图清晰度（clarity of intent）** |
| AI 能做 | — | scaffold、同步、大部分机械实现、派生测试、安全重构 |
| AI 不能做 | — | 澄清歧义行为、解决冲突业务规则、设计合理架构边界 |
| 复杂度增长 | 随会议/文档层/交接逐步累积 | 没有边界时**立刻蔓延** |

> [!note] 核心结论（p148-149）
> "When AI speeds up implementation, unclear intent becomes visible much faster. Clear boundaries and precise specifications keep the system under control. Without them, complexity does not grow slowly. It spreads immediately."

### Requirements Engineering As the New Bottleneck（p149）

> [!note] 定义（p149）
> [[需求工程]] = 理解系统应做什么 + 把理解显式化 + 随系统演进而保持一致。它不是新学科，几十年来一直被研究和实践，只是在传统项目里**重要性被隐藏**。

**为什么被隐藏、现在又暴露（p149）：**

| 阶段 | 传统项目 | AI 加速后 |
|---|---|---|
| 编码周期 | 数月 | 数分钟 |
| 需求缺口 | 开发者在实现中发现、测试者在测试中发现 | **立即暴露** |
| 成本吸收 | 返工 + 延迟掩盖上游问题 | 缓冲消失 |
| 模糊用例后果 | 延迟后得到平庸实现 | **立刻得到错误实现** |

**交付速度的新限制（p149-150）：** 团队多快能把意图显式化并解决歧义。AI 可以建议用例模板、生成草稿、检查明显缺口；但**决定系统应做什么、解决干系人利益冲突、在竞争的业务规则间取舍，需要人类判断和领域知识**。

**规模化加剧（p150）：** 每个 [[限界上下文]] 都需要自己的需求工程；Order Management 的业务规则可能与 Billing 的假设矛盾；Customer Portal 的变更可能影响另两个上下文的数据暴露。有人必须检测并解决这些**横切关注点**——上下文分得再好，这项工作只会变得更有结构，不会消失。

**对工程师的要求（p150）：** 理解干系人需求**不能是一次性阶段**，必须贯穿项目；工程师需要直接访问领域专家；定期 refinement sessions 不是可选而是必需。

> [!warning] 反馈循环缩短是双刃剑（p149）
> "The feedback loop is shorter, but the consequences of unclear intent arrive faster too." 最有价值的成员不再是写得最快的人，而是**能与干系人坐下来、问对问题、发现矛盾、把模糊需求转成精确系统用例的人**（p150）。

### Team Size in the AI Era（p150）

> [!note] 反直觉结论（p150-151）：最优团队规模**变小**
> 大团队常常不是为写功能而存在，而是为**补偿清晰度缺失**。

**"大团队"实际在做的歧义驱动工作（p150-151）：**

- 开发者对同一需求给出不同解释
- 测试者意外"重新发现"业务规则
- 架构师从代码反向重建意图
- 集成团队解决本就没被正确分离的模块冲突

**SDD 下这些工作为何消失（p151）：** 行为锚定在显式 [[系统用例]]、需求版本化、AI 从这些产物同步代码与测试 → 对齐存在于规格核心，而不是靠沟通循环重建。

> [!warning] 前提条件（p151）
> "reduced team size only works when the architecture supports it. That is where bounded contexts come in." 不能脱离架构谈减人。AI 不替代工程师，只是**意图已清晰时所需工程师更少**。

### Bounded Contexts As the Structural Scaling Mechanism（p151）

> [!note] 定义与来源（p151）
> [[限界上下文]] 来自 Eric Evans 的 [[领域驱动设计]]：一个清晰划定的业务能力，拥有自己的 requirements catalog、entity model、system use cases、version history、architectural responsibility。在 [[Self-Contained System]] 架构中，每个上下文拥有自己的 **UI、逻辑、数据**，独立演进（原文脚注 [^1]）。

**为什么它是结构性机制（p151）：**

| 限制来源 | 表现 | 限界上下文的解法 |
|---|---|---|
| 人类认知有限 | 数百用例 + 数百实体压垮所有人 | 每次只看一个业务能力 |
| AI 上下文窗口有限 | 大仓库吞噬 prompt | prompt 聚焦、同步更准确 |
| 评审质量 | 规格太大无法独立评审 | 规格保持可评审 |
| 合并冲突 | 大量相互依赖产物 | 规格核心分离，冲突减少 |

- 扩展方式："You add new bounded capabilities rather than enlarging a single monolith."（p151）
- **上下文不隔离**：通过 events、APIs、shared identifiers 交互；这些是**显式契约**，不是隐藏依赖。在单个上下文内工作的人/AI 只需理解与邻居的契约，无需理解其内部（p152）。
- 真正的规模限制："people and AI can only work well when the scope stays understandable"；一个规格不能独立理解，就是太大或太纠缠（p152）。

> [!info] 建议复习原书图表：第 151 页 - 限界上下文结构（仅文字，无图）
> 本片语料在 p151 未出现图注或图像，只有 Self-Contained System 的文字论述与脚注标记 [^1]。核心结论：扩容的上限不是流程多少，而是"范围能否被独立理解"，所以用架构边界而非更多层级/会议来扩容。

> [!warning] 脚注正文缺失（p151）
> 原文引用 [^1] Self-Contained System architecture，但语料中未包含脚注正文。复习时自行补充该概念：**每个上下文自含 UI + 逻辑 + 数据**。

> [!tip] 关键判据（p152）
> "Keeping each artifact small and focused enough to remain understandable, reviewable, and executable matters more than any process improvement." —— 尺子不是流程成熟度，而是**单件规格能否被独立理解**。

### Bounded Ownership and Team Responsibilities（p152）

> [!note] 所有权边界 = 业务能力边界（p152）
> "A team does not own parts of a monolith. It owns a business capability." 规格是 **owned, not handed over**。

**团队在边界内的五项全生命周期责任（p152）：**

- [ ] 1. 定义与精炼需求
- [ ] 2. 维护 [[实体模型]] 作为领域共享语言
- [ ] 3. 编写与评审描述[[可观察行为]]的 [[系统用例]]
- [ ] 4. 用例演进时同步实现
- [ ] 5. 保护上下文的架构边界

**收益（p152-153）：**

- 没有独立的规格团队、编码团队、测试团队 → 减少 handover、翻译损失、协调开销。
- 十个人碰同一套规格 → 少数工程师完全拥有一个上下文。
- 并行开发自然发生，因为**规格核心不重叠**。
- 小团队是 [[限界所有权]] 的结果，不只是 AI 的副作用（p153）。

### What Engineers Actually Do（p153）

**工作重心转移（p153）：**

| 更多投入 | 更少投入 |
|---|---|
| 与干系人澄清可观察行为 | 重复 scaffold |
| 确保所写内容反映业务意图 | boilerplate |
| 与领域专家共同开发系统用例 | 低层重构 |
| 精炼用例、发现缺失/歧义规则 | 规格→实现的机械翻译 |
| 评审 AI 生成的 diff | — |
| 检查架构一致性 | — |

**日常三个判断问题（p153）：**

1. Is this use case complete enough to implement?
2. Does this AI-generated diff match what we actually specified?
3. Is this new feature pulling behavior across a boundary it should not cross?

> [!note] 结论（p153）
> "The focus shifts toward specification integrity and clear ownership." 分析师/开发者/测试者的经典分工在边界内变得不那么有用，成员共同承担整个行为生命周期。

### Parallel Development Without Coordination Explosion（p154）

**结构性并行示例（p154）：**

| 团队 | 负责上下文 | 动作（各自独立） |
|---|---|---|
| A | Order Management | 更新自己的规格核心、本地评审行为、AI 同步代码、独立部署 |
| B | Billing | 同上 |
| C | Customer Portal | 同上 |

- 跨系统集成通过**显式契约**（APIs / events）；隐藏的数据库耦合消失（p154）。
- 规格核心分离 → 团队很少冲突；agent 无需摄取整个企业仓库 → 上下文可管理、同步更准确（p154）。
- 结论："**Architecture and AI scalability reinforce each other.**"（架构可扩展性与 AI 可扩展性互相强化）

### Governance: Lightweight but Strict（p154）

> [!note] 四条原则（p154）——少而严
> 1. 行为变更必须**先更新对应规格**，无例外。
> 2. [[稳定标识符]] 是持久引用，**永不复用**。
> 3. [[系统用例]] 只描述[[可观察行为]]，不描述隐藏实现细节。
> 4. 每个 [[限界上下文]] 拥有自己的规格核心。

- 这些原则写入版本化 guideline 文件，**与源代码同等严肃对待**：变更时评审，违反时可见（p155）。
- "Governance stays lightweight but is **never informal**."（p155）

> [!warning] 治理误区（p154）
> 规模化不需要更重流程。"clarity does not disappear because there are too few rules. It disappears because the essential rules are not applied consistently." 一致性来自**无例外地执行少量清晰规则**，不是更多会议或文档。

### Flow Over Sprints: Why Kanban Fits Better（p155）

| 维度 | Sprint | [[Kanban]]（规格驱动下） |
|---|---|---|
| 进度单位 | 两周迭代批次 | **单个用例** |
| 节奏作用 | 用固定节奏补偿意图不清 | 反馈循环内建在规格流程本身 |
| 边界 | 固定 sprint 边界 | 就绪即流动（as soon as it is ready） |
| 发布 | sprint-gated，已验证用例也要等两周 | 每个上下文独立 pipeline，随时发布 |
| 适用 | 需要规划/对齐/反馈节奏时仍有用 | 意图已显式可评审时更贴合 |

**[[Kanban]] 状态序列（p155）：**

```text
Draft → Review → Approved → Implemented → Verified → Deployed
```

> [!note] 关键判断（p155）
> "A use case that is fully verified should not wait two weeks for a sprint boundary." [[规格仪表盘]] 持续显示 status / coverage / regression stability，无需 sprint review 才知道什么完成、什么在漂移。
> 唯一值得保留的 Scrum 实践：**定期干系人协作精炼用例**——每周或每两周一次短会即可，不需要 sprint 仪式（p156）。

### DevOps and the Specification Pipeline（p156）

> [!note] CI pipeline 每次 commit 验证的不只是编译（p156）
> 它验证**行为仍匹配规格**：
> - 单元测试覆盖每个用例的业务规则
> - [[端到端测试]] 确认可观察流程
> - [[回归测试]] 套件确保先前验证过的用例未被破坏
>
> 测试失败时，pipeline 识别的不是泛泛的 "broken build"，而是**某个行为已偏离规格的具体用例**。

- 每个 [[限界上下文]] 有自己的 pipeline → 部署无需跨团队协调；用例验证通过即部署（p156）。
- 模型：pipeline 在每次变更时检查"已实现行为是否仍匹配规格行为"（p156）。

### Progress Tracking and the Spec Dashboard（p156）

| 维度 | 传统进度跟踪 | [[规格仪表盘]]（p156-158） |
|---|---|---|
| 计量单位 | 关闭的 ticket、story points、velocity | **行为层面的结构性完整度** |
| 完成定义 | ticket 关闭 | 意图写入已评审用例 + 用例已实现 + 派生测试验证 |
| 核心问题 | "Did we finish the task?" | "Is the intended behavior specified, implemented, and verified?" |
| 可见性 | sprint review | dashboard 持续显示 |

- 稳定标识符与显式 [[追踪性]]（requirements ↔ system use cases ↔ code ↔ tests）让对齐**可观测**（p157）。
- 可度量：多少需求结构性集成、多少用例完全验证、规格核心是否漂移（p157）。

> [!info] 建议复习原书图表：第 157 页 - Table 9-1 High-Level Progress
> 一句话概括：进度按**结构完整度**计算，不是代码行数。原文数据：功能需求 12 总 / 8 完成 / 2 进行中 / 2 未开始 / **67%**；系统用例 10 / 7 / 2 / 1 / **70%**；完全测试覆盖用例 10 / 6 / 3 / 1 / **60%**；回归稳定性行显示 "Stable"。核心结论："A requirement is complete when it is linked to an approved system use case that is implemented and fully verified."

> [!info] 建议复习原书图表：第 158 页 - Table 9-2 Use Case Tracking
> 一句话概括：逐用例追踪 Linked FR / UC status / Code / Unit / E2E / Regression / Integrity 七列。UC-001、UC-002 全 ✔ 且 Integrity=**Strong**；UC-003 Code ✔、Unit ✕、E2E ✕、Regression ✔ → **Partial**；UC-004 Draft、全 ✕ → **Weak**。核心结论：完整性由多列共同判定，**只有 Code 不等于完成**。

> [!warning] 表格文本提取残缺（p157-158）
> Table 9-1 第 4 行与 Table 9-2 的 "Linked FR" 列在语料中被截断为孤立字符 "R"、"—"、"FR"，无法确认完整类别名/需求 ID。上表按可读部分重建，复习时以原书表格为准。

**逐列定义（p158）：** `Code` = 实现存在且与规格同步；`Unit` = 业务逻辑已验证；`E2E` = 行为在全系统可用；`Regression` = 新增/修改该用例未破坏先前验证的行为。

> [!note] 回归稳定性的含义（p158）
> 回归 = **先前实现行为的意外破坏**。新增用例或改动已有用例时，回归套件检查早先用例是否仍按规格工作；全部自动化测试通过 → 稳定性强；先前通过的测试开始失败 → 系统已回归。

> [!tip] 生成便宜 ≠ 对齐自动（p158）
> AI 可在数分钟生成数千行代码，但没有纪律时，更快生成只会增加**隐藏不一致**的风险。进度由"意图、行为、实现、验证的贴合度"衡量，不是代码量。

### Key Takeaways（p159）

> [!abstract] 第 9 章要点（p159）
> 1. 限制因素不再是编码速度，而是把行为定义得足够清晰，让人类与 AI 基于同一理解工作。
> 2. [[限界上下文]] 使规模化可管理：规格核心小到人类与 AI 都能理解，减少协调开销，让小团队完全拥有业务能力。
> 3. 扩容靠**增加新的限界能力**，而非扩大一个共享规格核心。
> 4. 工程师更少做"意图 → 样板代码"的翻译，更多做澄清行为、评审变更、保护边界。
> 5. 不需要重治理：少量规则一致执行即可——规格先改、用例只写可观察行为、保留稳定标识符、每个上下文拥有自己的规格核心。

#### 复习检查清单（p148-159）

- [ ] 1. 规模化时瓶颈从什么转移到什么？AI 能与不能做哪些事？
- [ ] 2. 为什么 [[需求工程]] 成为新瓶颈？"AI 移除缓冲"具体指什么？
- [ ] 3. 多限界上下文下，哪些跨切面问题必须由人类解决？
- [ ] 4. 为什么 AI 时代最优团队规模变小？其前提条件是什么？
- [ ] 5. [[限界上下文]] 的定义与来源是什么？它各自拥有哪些资产？
- [ ] 6. [[Self-Contained System]] 架构中上下文拥有哪三层？上下文之间通过什么交互？
- [ ] 7. [[限界所有权]] 下团队的五项全生命周期责任是什么？
- [ ] 8. 工程师日常要问的三个判断问题是什么？
- [ ] 9. Order Management / Billing / Customer Portal 三团队例子如何体现结构性并行？
- [ ] 10. 轻量但严格治理的四条原则是什么？为什么不需要更重流程？
- [ ] 11. [[Kanban]] 的用例状态序列是什么？为什么比 Sprint 更适合规格驱动？
- [ ] 12. [[DevOps]] pipeline 每次 commit 验证哪三类测试？失败时提供什么信息？
- [ ] 13. 传统进度指标与 [[规格仪表盘]] 指标有何不同？"完成"的新定义是什么？
- [ ] 14. Table 9-1 中三类指标的 coverage 分别是多少？Table 9-2 中 UC-003 与 UC-004 的 Integrity 分别是什么？

---

## 第 10 章 Best Practices, Pitfalls, and the Road Ahead（p160）

> [!abstract] 本章主线
> 开篇故事：作者用 AI 几周做出一个"看起来能用"的志愿者管理系统，却无法解释为何这样工作、做过什么假设、行为是否匹配意图。**"Speed without intent is not productivity. It is just faster confusion."**（p160）本章总结：纪律而非复杂流程、失败模式、评审不可自动化、渐进成熟、何时不用、未来方向（p160）。

> [!tip] 本章读法
> 这是全书"收口"章：每一节都是一条可执行的纪律或一条禁止事项。复习时重点背**清单**：失败模式表、治理规则、起步步骤、三个 Protect。

### Discipline over Complexity（p160）

- 方法本身不复杂（p160）：**写规格 → 从规格派生代码与测试 → 行为变更时先改规格，其余跟随**。
- 难点是"**在压力下保持一致**"（p161）。

**三个看似不起眼的错误（p161）：**

| 错误 | 后果 |
|---|---|
| 开发者直接在代码里修 bug，不更新系统用例 | 规格失去权威 |
| 业务规则在会议中改变，但从未写回规格 | 隐性决策累积 |
| 需求 ID 因方便被复用 | [[追踪性]] 断裂 |

> [!note] 结构性规则（p161）
> "every behavior change starts in the specification, **without exception**." 漂移不始于大事故，而始于**一个没人注意的小例外**。

### Where the Discipline Pays Off the Most（p161）

| 系统类型 | 是否需要结构化用例 | 原因（p161） |
|---|---|---|
| 短期原型 / 一次性脚本 | 不需要 | 开销不合理，探索速度更重要 |
| 长期演进的业务应用 | 需要 | 变难不是因为规模，而是累积**隐藏决策、未记录规则、无人理解的本地修复** |

- 系统用例的作用：显式写下[[可观察行为]]（preconditions / main flow / alternatives / postconditions），新开发者或评审者无需从代码逆向工程意图（p161）。
- AI **强化**而非削弱这个论点（p161）："AI reduces the cost of writing code dramatically, but it does not reduce the cost of misunderstood intent." 规格模糊 → AI 更快地产生模糊/不一致结果。

### How Spec-Driven Development Fails in Practice（p162）

> [!note] Table 10-1 五类失败模式（p162）——按可读关键词重建
> | Failure mode | How it starts | How to fix it |
> |---|---|---|
> | **Vagueness**（含糊） | 规格中出现 "normally"、"should"、"as needed"；AI 各自解释 | 用显式规则；定义 outcomes 与 **observable postconditions** |
> | **Implementation-focused specification**（实现细节化规格） | 用例漂移成描述 database schemas、UI、内部结构 | 只写可观察行为；**不能从系统外部验证的就不属于规格**；否则架构一变就脆弱 |
> | **Weakened traceability**（追踪性弱化） | [[稳定标识符]] 被忽略；需求、行为、代码之间联系断裂 | 把 ID 当作**结构连接器**而非标签；在所有产物中追踪同一个 ID |
> | **AI without specs**（无规格的 AI 提示） | 让 agent "improve this" 而不引用用例；code-first 思维从后门回来 | 要求 agent 引用具体 **Use Case ID**；有意图、基于 diff |
> | **Frozen specifications**（冻结的规格） | 代码变更但用例未更新；规格失去权威成为过时文档 | **规格先更新**，再实现 |

> [!warning] Table 10-1 文本严重残缺（p162）
> 语料中该表大量单元格只剩首字母（"R"、"D"、"O"、"AI"、"S"、"I"）或断裂短语。上表按可读关键词重建，原文措辞请以原书为准；五类失败模式与其修法是考点，不要死记残缺字母。

### Review Cannot Be Automated Away（p163）

> [!note] 自动化加快执行，不让意图正确（p163）
> 三处必须人工：
> 1. 规格评审——clarity、completeness、domain accuracy；
> 2. 生成代码对照**行为契约**检查；
> 3. 测试验证规格**实际所说**，而非开发者/agent 以为的意思。

- 测试保护可观察行为、防回归、给变更信心；但**测试只能检查它被写成检查的东西**（p163）。
- 若规格不完整或错误，**完美生成的测试套件仍会强化错误行为**（p163）。
- AI 能做：检测产物间不一致、派生可能的测试用例、指出缺失条件；**不能承担领域正确性责任**（p163）。
- "only a person can decide whether the intended behavior is actually right for the business."（p163）

> [!note] 责任转移而非减少（p163）
> "Spec-driven development does not reduce human responsibility. It moves that responsibility to **where it is the cheapest**: at the level of intent, before misunderstandings reach code, tests, and production."

### Scaling Without Losing Coherence（p163）

- AI 处理 scaffold、同步、重复实现 → 编码能力不再是瓶颈，**清晰度是瓶颈**（p163）。
- 清晰度不能无限扩展：人的注意力有限，AI 上下文窗口有限；规格核心大到无法舒适阅读评审时，**评审质量与可理解性一起崩塌**（p163）。
- 解法：每个 [[限界上下文]] 拥有自己的 Requirements Catalog、Entity Model、system use cases；规格小到可评审、稳定到可治理（p164）。
- 扩容 = 增加新的限界能力（各有清晰规格与所有权），而非延伸一个没人能完全理解的规格核心（p164）。
- 结论："Architectural boundaries are therefore not only a design concern. They are a **precondition for maintaining clarity**."（p164）

### Introducing the Practice（p164）

**可预测的反应（p164）：**

- 开发者先打开 IDE，会一开始觉得慢；
- 交付压力下先写用例再写代码很陌生；
- 习惯非正式需求的干系人视为额外工作。
- 这些反应不说明方法错，只说明"人们需要先看到它生效才信任"。

**建立信任最快的方式（p164）：** 从**行为已有争议或不清楚**的部分开始。"One hour spent clarifying a use case, compared to several days spent fixing a misunderstanding later, makes the value visible very quickly."

**首批用例准则（p164）：**

- [ ] 1. 保持小：一个清晰主流程、少数备选流、显式后置条件
- [ ] 2. 团队一起评审，而非孤立编写
- [ ] 3. 起步目标不是完美规格，而是"**写意图在实现之前**"的习惯

### Maturity Develops Gradually（p165）

| 阶段 | 状态 | 特征（p165） |
|---|---|---|
| 1 | 实现后补规格 | 至少部分意图显式化 |
| 2 | 规格先于实现 | **真正的转变** |
| 3 | 新行为从更新的 System Use Case 开始 | 测试从它派生；AI 从结构化产物而非模糊提示工作 |
| 4 | 工作流自我强化 | 不再依赖孤立时刻的自律 |

> [!note] 成熟度度量（p165）
> "not measured by the number of documents a team produces. It is measured by whether intent and implementation remain aligned." 少量维护良好的用例 > 大量无人信任的文档。

### When Not to Apply Full Discipline（p165）

- 不适用：短期原型、快速实验、将丢弃的脚本——探索速度比长期清晰重要（p165）。
- 判定问题（p165）："**will this system be maintained, extended, or handed over to others?**" 是 → 早显式化意图降低成本；否（真正临时）→ 轻量即可。
- "The method is **pragmatic, not dogmatic**."（p165）

> [!tip] 与 "Where the Discipline Pays Off" 呼应（p161/p165）
> 两节给出同一把尺子：**未来模糊成本**决定纪律强度。要被维护/扩展/交接 → 严格；否则 → 从简。

### The Road Ahead（p166）

- 代码生产成本持续下降：AI 数秒生成 scaffold、tests、boilerplate 与多种实现；逐行手写代码的价值继续下降（p166）。
- 规格不是更不重要，而是**更重要**：它们是 AI 辅助开发的**控制面（control surface）**（p166）。不给 agent 模糊描述，而是给稳定行为契约，并对照契约评审结果。
- 更好的工具会来：验证规格、检测产物间不一致、强制追踪、标记欠规格行为（p166）。
- 边界："Tools can reinforce clarity. They cannot replace it."（p166）

### Where to Start（p166）

**可直接执行的起步清单（p166-167）：**

- [ ] 1. 选一段你熟悉系统里的行为：不需大或复杂；要有清晰 actor、清晰 goal、至少一条曾引起困惑或争论的规则
- [ ] 2. 写系统用例：定义前置条件 → 逐步写主成功场景 → 至少加一个备选流 → 说明完成时什么必须为真 → 短到别人评审不疲劳
- [ ] 3. 找一个**没写它的人**一起评审：假设浮出、看似显然的术语需要定义、以为达成一致的规则原来有两种解释
- [ ] 4. 用例评审通过后实现；在代码与测试中引用 **Use Case ID**
- [ ] 5. 行为变化时**先更新用例**
- [ ] 6. "One use case is enough to start." 第二个的价值在看过第一个后更容易看到

### Final Reflection（p167）

> [!abstract] 全书收束（p167）
> - 核心问题不是代码产出不够快，而是"**在开始生产代码前没有把意图说得足够清楚**"。
> - [[Spec-Driven Development]] 直接解决：在自动化开始前让行为显式；用共享可评审契约替代隐含假设；把变更锚定在人类与 AI 都能跟随的版本化产物上。
> - 开篇实验给了代码但没给信心：能看到结果，却不能解释、验证、安全扩展；[[AI Unified Process]] 由此而生。
> - 三个保护：**Protect bounded contexts. Protect stable identifiers. Protect observable behavior.**
> - "Clarity is not a nice extra. It is the constraint that determines whether software can evolve sustainably."

> [!warning] 卷尾范围说明
> 本片 TOC 共 44 条，最后一条为 Final Reflection（p167）。语料中**未包含 Index、Colophon 或 References 的 TOC 条目，也无对应正文**，故不虚构条目；若原书卷尾另有索引，不在本片范围内。

#### 复习检查清单（p160-167）

- [ ] 1. 开篇志愿者管理系统的故事说明了什么？"Speed without intent" 的原话是什么？
- [ ] 2. "Discipline over Complexity" 的结构性规则是什么？哪三个小错误会造成漂移？
- [ ] 3. 哪类系统需要严格纪律、哪类不需要？判定问题是什么？
- [ ] 4. Table 10-1 的五类失败模式是什么？各自如何修？
- [ ] 5. 为什么评审不能被自动化？AI 能与不能做哪些事？
- [ ] 6. 为什么完美生成的测试套件仍可能强化错误行为？
- [ ] 7. 规模化的真正瓶颈是什么？为什么清晰度不能无限扩展？
- [ ] 8. 引入该实践时团队与干系人的可预测反应有哪些？如何最快建立信任？
- [ ] 9. 首批用例应遵循什么准则？起步目标是什么？
- [ ] 10. 成熟度如何分阶段演进？成熟度如何度量？
- [ ] 11. 什么时候不该应用完整纪律？
- [ ] 12. "The Road Ahead" 中规格的角色是什么？工具的边界是什么？
- [ ] 13. 从哪一段行为起步？完整的起步步骤是什么？
- [ ] 14. 全书最后三个 "Protect" 是什么？clarity 的定位是什么？

---

## 相关笔记

- [[Spec-Driven Development]]
- [[AI Unified Process]]
- [[限界上下文]]
- [[限界所有权]]
- [[需求工程]]
- [[系统用例]]
- [[用例规格]]
- [[用例图]]
- [[实体模型]]
- [[业务规则]]
- [[可观察行为]]
- [[稳定标识符]]
- [[单一事实来源]]
- [[追踪性]]
- [[规格仪表盘]]
- [[Kanban]]
- [[DevOps]]
- [[CI/CD Pipeline]]
- [[领域驱动设计]]
- [[Self-Contained System]]
- [[TDD]]
- [[回归测试]]
- [[端到端测试]]
- [[Browserless Testing]]
- [[Playwright]]
- [[Testcontainers]]
- [[Flyway]]
- [[Spring Boot]]
- [[Vaadin]]
- [[jOOQ]]
- [[PostgreSQL]]
- [[CLAUDE.md]]

---

## 全书综合复习检查清单

> [!tip] 合上书能答出以下问题，才算真正掌握规格驱动开发

### 心智模型（Ch1-2）
- [ ] 1. 什么是规格驱动开发？为什么说规格是"事实来源"而非代码？
- [ ] 2. AI Unified Process 的 5 条核心原则是什么？
- [ ] 3. 三类工件（需求目录 / 实体模型 / 系统用例）各起什么作用？
- [ ] 4. 系统用例与传统 user story 的区别？可追溯性如何设计？

### 写规格（Ch3-4）
- [ ] 5. AI 辅助需求捕获中，人工审查这道"质量关口"为什么关键？
- [ ] 6. 系统用例的 13 个字段结构是什么？
- [ ] 7. 什么是"可执行规格"？可观察行为、一语句一规则如何体现？
- [ ] 8. 主成功场景 / 备选流 / 后置条件 / 业务规则各怎么写好？

### 实践与测试（Ch5-7）
- [ ] 9. use case 元素如何映射到代码？UC-012 / UC-006 的映射说明了什么？
- [ ] 10. guideline files 作为"项目记忆"解决什么问题？Skills/Plugins/MCP 各扮演什么角色？
- [ ] 11. 用例变更时如何同步代码？regeneration vs synchronization 的区别？
- [ ] 12. "规格即测试"的含义？test trophy 分哪几层？覆盖率如何当作规格完备度？
- [ ] 13. 为什么"AI 能生成测试但不能验证测试"？
- [ ] 14. 三款工具（Amazon Kiro / GitHub Spec Kit / AI Unified Process Marketplace）的对比？为何"工具可选，纪律不可缺"？

### 案例与规模化（Ch8-10）
- [ ] 15. Task Manager 案例的 10 个步骤是什么？"先改规格再同步"的迭代如何做？
- [ ] 16. 规模化后瓶颈为什么转向需求工程？限界上下文如何作为结构性扩缩机制？
- [ ] 17. 为什么 Kanban 比 Sprint 更适合规格驱动？规格流水线与仪表盘追踪什么？
- [ ] 18. 五类常见失败模式是什么？为什么"审查无法被自动化掉"？
- [ ] 19. 什么时候不该上全套纪律？成熟度如何渐进演进？

---

## 相关笔记

- [[Spec-Driven Development]]
- [[Spec-Driven AI Engineering]]
- [[规格驱动开发]]
- [[AI Unified Process]]
- [[可执行规格]]
- [[系统用例]]
- [[entity model]]
- [[guideline files]]
- [[test trophy]]
- [[限界上下文]]
- [[Kanban]]
- [[MCP]]
- [[TDD]]
