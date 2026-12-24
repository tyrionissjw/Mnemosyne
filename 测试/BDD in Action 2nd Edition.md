---
title: "BDD in Action, Second Edition"
source: "daed1115f6e25f55.txt"
author: "John Ferguson Smart, Jan Molak（Foreword by Daniel Terhorst-North）"
tags:
  - 测试/BDD
  - 测试/自动化测试
  - 需求工程
  - Gherkin/Cucumber
  - Screenplay模式
  - Serenity BDD
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 470
status: 精读完成
rating: 核心必复习
source_chars: 1074760
---

# BDD in Action, Second Edition

> [!abstract] 全书主线
> 一本书回答三个问题：**我们想要什么（What do I want）** → **我们怎么把它建出来（How do I build it）** → **我们怎么证明它做对了（living documentation / release evidence）**。
> 贯穿全书的骨架是一条 **BDD 六环流**：`Speculate（推测）→ Illustrate（举例说明）→ Formulate（形式化）→ Automate（自动化）→ Implement and verify（实现与验证）→ Demonstrate（演示）→ Validate（确认）`，每一环都有明确的**参与者**和**产出物**（见原书封二图）：
>
> | 环节 | 主要参与者 | 产出物 |
> |---|---|---|
> | Speculate | Business | Product backlog、goals、capabilities、features |
> | Illustrate | Business + Testers + Developers | 带验收条件的 User Stories |
> | Formulate | Testers + Developers | Executable specifications（可执行规格说明） |
> | Automate | Developers + Testers | Passing automated acceptance tests |
> | Implement and verify | Developers | Potentially shippable product increment |
> | Demonstrate / Validate | Users' customers | Learning and feedback |
>
> **一句话定义 BDD**（p4，必须背下来）：BDD is a *collaborative* development approach where teams use **structured conversations about examples and counterexamples** of business rules and expected behavior to build a **deep, shared understanding** of the features that will really benefit the users and the business；很常见的是把这些例子写成**可执行格式**，作为**自动化验收测试**的基础来验证软件行为。
>
> 三条"隐藏主线"：
> 1. **可执行规格说明（executable specification）** —— 不是"写测试"，而是"写规格说明，顺带它是可执行的"。
> 2. **Living Documentation（活文档）** —— 测试报告即产品文档，反向消灭"文档过期"。
> 3. **Deliberate Discovery（刻意发现）** —— 项目真正的约束不是时间/预算/人时，而是**无知**（the knowledge constraint）。

> [!tip] 本书结构与阅读路线
> | 部分 | 页 | 章 | 主题 | 主要读者 |
> |---|---|---|---|---|
> | Part 1 First steps | p1 | 1-3 | BDD 动机、起源、全景实战演练 | 全员 |
> | Part 2 What do I want? | p73 | 4-7 | 需求发现与描述（Speculate / Illustrate / Formulate） | **业务分析师**、Tester |
> | Part 3 How do I build it? | p205 | 8-15 | 编码与自动化（Cucumber / WebDriver / Page Objects / Screenplay / API / Serenity-JS） | Developer、Tester |
> | Part 3 收尾 | p427 | 16 | Living documentation 与发布证据 | PM、全员 |
>
> 技术栈：主体示例用 **Java + Maven + Cucumber + Selenium WebDriver + Serenity BDD**；后半部分（第 14-15 章）用 **TypeScript + Serenity/JS**。源码仓库：`https://github.com/bdd-in-action/second-edition`。

> [!note] 两个必须先对齐的术语（p15，全书贯穿）
> | 术语 | 定义 |
> |---|---|
> | **Unit tests（单元测试）** | 描述并验证**系统单个组件行为**的小型测试，聚焦**系统内部运作**；现代语言里一个组件可能是一个方法或函数。**由开发者写给开发者**。 |
> | **Acceptance tests（验收测试）** | **业务 facing** 的测试，最终用户或业务赞助人可以用它来检查一个 feature 是否按预期工作。 |
> | **Executable specifications（可执行规格说明）** | 可自动化、且**用业务可读格式书写**的验收测试。用**业务领域的术语和概念**写成，设计为让业务方和最终用户容易理解，**由整个团队协同定义**。 |
>
> 二者的分工：**单元测试**描述并记录**低层组件行为**；**可执行规格说明**记录并描述**用户如何与系统交互**。

---

## 目录概览

**Part 1 First steps（p1）**
- 第 1 章 Building software that makes a difference（p3）—— BDD 解决什么问题
- 第 2 章 Introducing Behavior-Driven Development（p14）—— BDD 起源、原则、利弊
- 第 3 章 BDD: The whirlwind tour（p35）—— 从需求到活文档的完整实战

**Part 2 What do I want? Defining requirements using BDD（p73）**
- 第 4 章 Speculate: From business goals to prioritized features（p75）—— 愿景/目标/Impact Mapping/Pirate Canvas
- 第 5 章 Describing and prioritizing features（p113）—— feature / capability / User Story / Real Options / Deliberate Discovery
- 第 6 章 Illustrating features with examples（p136）—— Three Amigos / Example Mapping / Feature Mapping / OOPSI
- 第 7 章 From examples to executable specifications（p164）—— Gherkin 全解、组织方式、表达力与反模式

**Part 3 How do I build it? Coding the BDD way（p205）**
- 第 8 章 From executable specifications to automated acceptance tests（p207）—— Cucumber 项目搭建、glue code、hooks、TestContainers
- 第 9 章 Writing solid automated acceptance tests（p243）—— persona、HOCON、分层
- 第 10 章 Automating acceptance criteria for the UI layer（p257）—— WebDriver 集成
- 第 11 章 Test automation design patterns for the UI layer（p291）—— **Page Object**
- 第 12 章 Scalable test automation with the Screenplay Pattern（p315）—— **Screenplay 模式**
- 第 13 章 BDD and executable specifications for microservices and APIs（p342）—— REST/JSONPath
- 第 14 章 Executable specifications for existing systems with Serenity/JS（p365）—— Journey Mapping
- 第 15 章 Portable test automation with Serenity/JS（p393）—— Domain/Integration 分层
- 第 16 章 Living documentation and release evidence（p427）

---

## 第一部分 First Steps（p1）

### 第 1 章 Building software that makes a difference（p3）

> [!tip] 本章定位
> 动机章。回答「BDD 到底在解决什么问题」。核心是 **two failure modes**：**没把软件做对（not building the software right）** vs **没做对的软件（not building the right software）**，以及它们的根源 —— **the knowledge constraint（知识约束/无知约束）**。
> 本章有三个必须能复述的数字/案例：**$1 billion（美国空军 ECSS）**、**45% 功能从未被使用（Standish CHAOS）**、**$416M + $837M（昆士兰卫生署工资系统）**。

**开篇案例（p3-4，必背）**：2012 年美国空军放弃了一个已耗资 **超过 10 亿美元** 的项目 —— **Expeditionary Combat Support System（ECSS）**。它旨在现代化供应链以节省数十亿美元并满足新的立法要求，但开发 **7 年后** 仍「没有产生任何显著的军事能力」。空军估计：再多花 **11 亿美元** 也只能交付原始范围的 **1/4**，且要到 **2020 年** 才能上线 —— 比 **2017 年的立法截止日期晚 3 年**。

**行业整体失效率（p4）**

| 来源 | 数据 |
|---|---|
| Standish Group CHAOS Report（2011 版） | **42%** 的项目延期、超预算或未交付全部需求功能；**21%** 的项目被完全取消 |
| Scott Ambler 年度 IT 项目成功率调查 | 成功率定义更宽松，但失败率仍有 **30–50%**（取决于所用方法论） |
| 结论 | 数十亿美元被浪费在**最终不会被使用、或没解决原定业务问题**的软件上 |

> [!note] BDD 的一句话定义（p4，全书最重要的一句）
> BDD is a **collaborative** development approach where teams use **structured conversations about examples and counterexamples of business rules and expected behavior** to build a **deep, shared understanding** of the features that will really benefit the users and the business as a whole. Very often they express these examples in an **executable format** that acts as the basis for **automated acceptance tests** that validate the software's behavior.
>
> 拆成 4 个判据：① 协作（collaborative）② 围绕**例子与反例**的结构化对话 ③ 建立**深度共享理解** ④ 例子常被写成**可执行格式**并变成自动化验收测试。

> [!warning] 易错点：BDD 不是方法论
> BDD **不是** 一门独立的软件开发方法论，**不能替代** Scrum / XP / Kanban。它**吸收、构建并增强**这些方法论中的思想。无论你用什么方法论，BDD 都有办法让你的工作更轻松（p5）。

#### 1.1 BDD from 50,000 feet（p5）

**传统开发流程的五次「翻译」（图 1.1，p5）**

| 步 | 谁 | 做什么 | 风险 |
|---|---|---|---|
| 1 | Business owner → BA | 口头描述想要什么 | 信息首次失真 |
| 2 | BA | 写成英文需求文档（Word） | 翻译 1→2 失真 |
| 3 | Developer | 把需求翻成代码 + 单元测试 | 翻译 2→3 失真 |
| 4 | Tester | 把需求翻成测试用例并测试 | 翻译 2→4 失真 |
| 5 | Technical writer | 把软件/代码翻回英文文档 | 翻译 3→5 失真 |

> **核心结论**：每一次「翻译」都是一次信息丢失的机会。最终模块很可能**没做需求要它做的事**，文档也**不反映最初的需求**。

**BDD 团队的流程（图 1.2，p6，对比记忆）**

| 步 | 做法 | 产出 |
|---|---|---|
| 1 | 业务代表与**整个团队**（BA + 开发 + 测试）对话 | 原始需求，**开发/测试亲耳听到** |
| 2 | BA、开发、测试一起讨论需求，用**例子和反例**走查，讲清**业务问题 / 业务目标 / 可能的 feature 与 capability** | 用**结构化、接近英文**的格式写下关键例子与反例 |
| 3 | 开发+测试把「可执行规格说明」变成自动化验收测试 | 自动化验收测试；**指导开发、判定 feature 何时完成** |
| 4 | 自动化验收测试通过 → 团队有**具体证据**证明 feature 做了第 2 步约定的事 | 测试人员以此为起点做**手工/探索性测试** |
| 5 | 自动化测试**即产品文档** | 精确、最新的系统行为示例；Sarah 可看报告判断交付了什么 |

> [!note] 为什么 BDD 有效（原文结论，p7）
> 相比 Chris 的场景，Sarah 的团队**大量使用对话和例子**来减少「翻译中的信息丢失」。**第 2 步之后的所有阶段**都从同一份「结构化但业务可读的规格说明」出发 —— 于是把客户初始需求翻译成代码/报告/文档过程中的**大量歧义被消除**。

#### 1.2 What problems are you trying to solve?（p8）

> [!info] 建议复习原书图表：第 8 页 - 图 1.3
> 二维矩阵：纵轴 = **你在建什么（what）**，横轴 = **你怎么建（how）**。四象限标签原文为：`Well designed but misaligned` / `High-quality software, aligned to business needs` / `Useless rubbish` / `Does the right job poorly`。
> **核心结论**：成功项目必须**同时**在 what 轴和 how 轴上表现好；只在一条轴上做好，产出要么是"精美但没人要"，要么是"要的东西做得很烂"。

##### 1.2.1 Building the software right（p8）

**低质量软件的可见后果**（p8-9）：
- 简单变更请求和新功能交付耗时越来越长；
- 开发者**花越来越多时间修 bug** 而不是做新功能；
- 新开发者上手变慢（代码难懂）；
- 加新功能越来越容易**破坏已有功能**；
- 技术文档（如果有的话）**必然过期**；
- 每个发布都需要**漫长的手工测试和修 bug 周期**。

**采用高质量技术实践的团队的反面证据**（p9）：采用 **[[TDD]]、Clean Coding、**Living Documentation**、[[持续集成]]（Continuous Integration）** 的团队常报告 **低到接近零的缺陷率**，代码更易适配和扩展；自动化回归+功能测试**是免费的**（图 2.2 原话 "Automated regression and functional testing is free"）；加功能的节奏更稳定；应用更易、更便宜地维护。

> [!warning] 易错点：没有魔法公式
> 原文明确（p9）：**构建高质量、易维护软件没有魔法公式**。软件开发是复杂领域，**人为因素大量存在**，TDD / Clean Coding / 自动化测试**不能自动保证好结果**。但研究确实显示 lean/Agile 实践与项目成功率之间有强相关，TDD 与**更少的 bug 数**、**更高的代码质量**之间有相关。

##### 1.2.2 Building the right software（p9）

| 事实 | 数据 / 说明 |
|---|---|
| **45% 的功能从未被使用** | Standish Group CHAOS 研究（p10）：平均约 **45%** 交付到生产环境的功能**从未被使用**；作者见过更近期的内部研究，数字约 **50%** |
| 连"可预测"的项目也有浪费 | 即使是主机系统迁移这类看似可预测的项目，也有一堆需要更新或已不必要的功能 |
| 另一种失败 | 不只交付低价值功能，还**连让项目可行的最小能力都没交付** |
| 最容易被忽视的事实 | **项目早期，你通常不知道"正确的功能"是什么**（p10） |

**昆士兰卫生署工资系统案例（p10，必须能复述）**

| 时间/项 | 事实 |
|---|---|
| 启动 | 2007 年 12 月，为 **85,000 名员工** 做新工资系统 |
| 初始预算 / 交付日 | 约 **$6 million** / 2008 年 8 月 |
| 实际上线 | 2010 年，**晚了约 18 个月**，结果是灾难 |
| 后果 | 数万名公务员**少发、多发、或完全没发工资**；上线后每个发薪周期需要 **1,000+ 名工资人员** 执行约 **200,000 次手工流程** 才能保证工资发出 |
| 2012 独立评审 | 自上线起已花费 **超过 $416 million**，**修复还需额外 $837 million**；其中 **$220 million** 仅用于修复**阻止系统完成"给员工发正确工资"这一核心能力**的直接软件问题 |

##### 1.2.3 The knowledge constraint: Dealing with uncertainty（p11）

**核心命题**：软件开发中真正的约束**不是时间、不是预算、甚至不是程序员人时，而是你对"要建什么、该怎么建"的知识的缺乏**。每个项目都是一次**发现之旅（a journey of discovery）**。

| 要点 | 说明 |
|---|---|
| 需求变化是**正常**的 | 知识随项目推进而**渐进增长** |
| 用户能告诉你什么 | **高层目标**（"我需要一个在线票务系统"），以及应用大致范围 |
| 用户**不能**告诉你什么 | **细节**。用户会很快要求**具体的技术解决方案**，但他们通常**不是判断哪种方案对他们最好、或有哪些方案存在的最佳人选** |
| 团队理解的演化 | 团队对"最优交付方式"和"最优功能集"的集体理解**随项目推进而增长** |
| 学习曲线**非线性、不可预测** | "**你不知道你不知道什么**，所以很难预测你会学到什么" |

> [!info] 建议复习原书图表：第 12 页 - 图 1.4
> 横轴 Time、纵轴 Understanding of what needs to be delivered。三条线：传统方法**假定**理解在分析阶段就快速封顶（"Requirements phase done"/"Analysis phase done" 处打 X）；实际**无知是逐步下降的**；且**下降速率非线性**。
> **核心结论**：现代项目的主要挑战**不是「尽早锁定需求以消除不确定性」**，而是**管理不确定性**，逐步发现并交付与底层业务目标匹配的方案。

> [!note] 记忆锚点（p11）
> 瑞士陆军谚语：**"When the terrain disagrees with the map, trust the terrain."（当地形与地图不符时，相信地形。）**
> 软件工程团队的职责**不是**"知道如何构建解决方案"，而是**"知道如何发现构建解决方案的最佳方式"**。

#### 1.3 Is BDD right for your projects?（p12）

**BDD 与 Scrum/Kanban 的关系**：BDD 与 Scrum 配合良好，也可用于 Kanban 等 lean 方法。**不是独立方法论**，而是一组实践的集合。

**Scrum 团队实践 BDD 时会做的 4 件事**（p12）：
1. 在 **backlog refinement（待办列表精化）** 会议中应用 BDD 实践，以获得更清晰的需求；
2. 更重视 **sprint 内的自动化**，为 sprint 中交付的 feature 编写验收条件的自动化测试；
3. 把 **"passing automated acceptance tests（自动化验收测试通过）"** 加入 User Story 的 **DoD（definition of done）**；
4. 工作方式的其余部分与普通 Scrum 团队**基本一样**。

**适用范围**：green field（全新）项目和已经在进行中的项目都适用；**也适用于既有应用和复杂领域**（作者本人大量时间在大型金融机构的复杂项目上）。判断标准（p13）：**只要需求不平凡、假设需要被挖出来、复杂性和不确定性藏在每张故事卡的下面** —— 这覆盖了几乎所有项目。

#### 1.4 What you will learn in this book（p13）

| 你会学到 | 对应技术 |
|---|---|
| 用协作技术和 Agile 需求发现技术（**Example Mapping、Feature Mapping**）获得对真实用户需求的清晰认识 | 第 4-6 章 |
| 用**可执行格式**（executable specifications）记录需求，可作为自动化测试并集成进构建流程 | 第 7 章 |
| 用 **Java 或 JavaScript** 及 **Cucumber** 等工具自动化这些可执行规格说明 | 第 8-15 章 |
| 用可执行规格说明产出 **living documentation**，同时**验证并文档化**所交付的 feature | 第 16 章 |

**第 1 章 Summary（p13，自测用）**
- 成功项目的开发者需要**既**构建可靠、无 bug 的软件（build the software right），**又**构建为业务交付真实价值的 feature（build the right software）。
- BDD 是协作式方法，用围绕**例子和反例**的结构化对话建立深度共享理解；常把例子写成可执行格式，作为**自动化验收测试**的基础。
- 从业者用**具体例子的对话**建立"哪些 feature 能交付真实价值"的共识。
- 这些例子构成**验收标准**的基础，开发者用它判断 feature 何时 done。

---

### 第 2 章 Introducing Behavior-Driven Development（p14）

> [!abstract] 本章主线
> 三条线索：**① BDD 的起源**（为了让教 TDD 更容易）→ **② BDD 也能做需求分析**（Given-When-Then 演化为 Gherkin）→ **③ BDD 的原则与实践**（7 条原则 + 4 项收益 + 4 个挑战）。

#### 2.1 BDD was originally designed to make teaching TDD easier（p15）

- **发明者**：**Daniel Terhorst-North**，**2000 年代早期到中期**；**TDD** 由 **Kent Beck** 在 Agile 早期发明。
- **动机**：TDD 很有效，但很多团队**难以采用**：开发者**不知道从哪开始、下一个该写什么测试**；有时 TDD 会让人**过于关注细节**，丢失业务目标的大图景；以及**大量单元测试在项目变大后难以维护**。

**TDD 三步循环（图 2.1，p16）**：`Write a failing test` → `Make the test pass` → `Refactor`

| 步骤 | 做法 |
|---|---|
| 1 | 先写一个**失败测试**，作为"代码应该做什么"的例子 |
| 2 | 只写**刚好够**的代码让测试通过 |
| 3 | **重构**：整理代码、改进设计 |

**North 的关键观察（p16）**：几个简单实践就能让测试更有意义 —— 把单元测试**命名成完整句子**、使用 **"should"** 这个词。当你按「**这个类应该做什么**」而不是「**正在测试哪个方法**」来思考时，更容易把精力聚焦在底层业务需求上。

**反例 vs 正例（p15-17，代码必须记住）**

```java
// ❌ 反面：紧耦合到被测方法，看不出期望行为
public class BankAccountTest {
    @Test
    public void testTransfer() {...}
    @Test
    public void testDeposit() {...}
}
```

```java
// ✅ 正面：读起来像规格说明
public class WhenTransferringInternationalFunds {
    @Test
    public void should_transfer_funds_to_a_local_account() {...}
    @Test
    public void should_transfer_funds_to_a_different_bank() {...}
    @Test
    public void should_deduct_fees_as_a_separate_transaction() {...}
}
```

> [!note] 三类问题（原文列举，p15-16）
> 传统单元测试（无论是否用 TDD）常**与代码的特定实现紧耦合**：
> 1. **不描述期望行为**（`transfer()` / `deposit()` 应该做什么说不清）→ 坏了难懂难修；
> 2. **与被测试方法紧耦合** → 重构实现时**测试也得改名**；
> 3. **说不清到底在测什么** → 很难判断"还需要写哪些测试才算完"。
>
> BDD 式命名让测试**更像规格说明**，聚焦于**应用的行为**，测试只是表达和验证行为的手段；而且**意图清晰 → 更易维护**。

#### 2.2 BDD also works well for requirements analysis（p17）

- North 与业务分析师 **Chris Matts** 合作，把上述经验应用到**需求分析**领域。
- 同期 **Eric Evans** 提出 **[[DDD]]（Domain-Driven Design，2003）**，提倡用**业务人员能理解的 ubiquitous language（通用语言）**来描述和建模系统。
- 二人的愿景：创造一种**业务分析师能用来无歧义定义需求**、且**能轻松转成自动化验收测试**的通用语言。做法：把 user story 的验收标准写成**松散结构化的例子**，称为 **"scenarios"**：

```gherkin
Given a customer has a current account
When the customer transfers funds from this account to an overseas account
Then the funds should be deposited in the overseas account
And the transaction fee should be deducted from the current account
```

- 这套记法最终演化为今天通常所说的 **Gherkin**。
- **North 在 2000 年代中期写了第一个专门的 BDD 自动化测试库 JBehave**，此后各种语言涌现出大量工具（单元测试级和验收测试级都有）。

##### BDD by any other name（p18，必背的概念辨析表）

> [!note] 家族总称
> 这些实践都属于同一个家族 —— 今天一些从业者称之为 **Example-Guided Development（例子引导的开发）**。共同点：**具体例子能极大帮助理解用户真正需要什么**，并且**在动手做 feature 之前**尽可能把这些例子自动化成测试。

| 术语 | 定义 / 要点 |
|---|---|
| **ATDD**（Acceptance Test–Driven Development） | 用户与开发者**协作**，在 feature 被构建**之前**编写自动化验收标准。该技术在**至少 1990 年代末**就以各种形式存在；早期常被称为 **Story Test-Driven Development**。Kent Beck 与 Martin Fowler 在 **2000** 年提到该概念，但观察到项目初期**很难用常规单元测试**实现验收标准 |
| **Fit**（Framework for Integrated Tests） | **Ward Cunningham 于 2002 年**发明，让客户**用 Excel** 提供验收标准的例子 |
| **FitNesse** | **Robert C. Martin** 在 Fit 基础上开发，允许用户**用 wiki** 记录验收标准 |
| **SBE**（Specification by Example） | 用**例子和对话**来发现和描述需求的一组实践。**Gojko Adzic** 在其同名书中选这个词，是为了**触达非测试人员** —— 他想强调：尽管 ATDD 这类术语里有 "test" 字样，这些技术**实际上是需求发现实践** |

> [!warning] 易错点 / 核心结论（p18）
> 过去十年这些技术**更多是在趋同而非分化**。它们早已超越"先写测试"，拥抱了**协作式的刻意发现、领域驱动设计、活文档**等一系列实践。**做得好时，它们几乎无法彼此区分。**

> [!info] 建议复习原书图表：第 19 页 - 图 2.2
> 主干链路：`Business goal → Features → Examples → Executable specifications → Living documentation`，并向下分叉出 `Working features`、`Automatic validation`、`Low-level specifications`、`Application code`、`Technical documentation`、`Real-time progress reports`。
> **核心结论**：这些活动**反复、持续地**发生，**不是一次线性的瀑布流程**，而是**你为每一个要实现的 feature 都要走一遍的活动序列**。收益链条原文四句：**"Automated regression and functional testing is free"**、**"Makes the code easier to update and maintain"**、**"How much you have done and how much remains"**、**"This is where the business value lies"**（指向 Business goal）。

#### 2.3 BDD principles and practices（p19）

##### 2.3.1 Focus on features that deliver business value（p20）

- **feature 的定义**：a **tangible, deliverable piece of functionality** that helps the business achieve its business goals（**有形的、可交付的功能块**，帮助业务达成业务目标）。
- 例子：银行业务目标 = "通过为客户提供简单便捷的账户管理方式吸引更多客户"；对应 feature = "Transfer funds between a client's accounts"、"Transfer funds to another national account"、"Transfer funds to an overseas account"。

| BDD 团队的做法 | 相对传统做法的差异 |
|---|---|
| 与最终用户和利益相关者**持续对话**，渐进建立共识 | 一次性把需求钉死 |
| 用户**说明他们需要什么、它如何帮他们达成目标** | 前期就设计好完整方案交给开发者实现 |
| 团队先理解项目**底层业务目标**，只提议**能证明支持该目标**的 feature | 无条件接受用户的功能清单 |

> [!note] 关键词：**proposing only features that can be demonstrated to support these business goals**（只提议能被证明支持业务目标的功能）。这种对业务价值的持续聚焦 = **更早交付更有用的 feature + 更少的浪费**。

##### 2.3.2 Work together to specify features（p20）

- 引语（Stephen Denning, *The Leader's Guide to Radical Management*, 2010）：复杂问题最好由一个**认知多元（cognitively diverse）**的群体解决 —— 这个群体被赋予解决问题的责任、自组织、并协作解决。
- BDD 是**高度协作**的实践：**用户与开发团队之间**、**团队内部**都协作。BA、开发者、测试者**与最终用户一起**定义和规格化 feature。

> [!warning] 传统方式的双重问题（p20-21）
> 如果用户被要求写下他们想要什么，他们通常会给你一套**匹配他们设想解决方案的详细需求** —— 换句话说：**用户不会告诉你他们需要什么，他们会替你设计一个方案**。
> 这么做的问题有两层：
> 1. **无法受益于开发团队在软件设计上的专长**；
> 2. **把开发团队绑死在某个特定方案上**，而这个方案在业务或技术上**可能不是最优的**。此外开发者无法用技术 know-how 交付更优设计，测试者**直到项目末尾**才有机会对规格的**可测试性**发表意见。

**"Transfer funds to an overseas account" 的例子（p21，展示协作价值的问题清单）**
- 如何向客户展示**不断变化的汇率**？
- 手续费**何时、如何**计算并展示给客户？
- 提议的汇率能**保证多久**？
- 如何验证**使用的是正确的汇率**？
> 原文结论：所有这些考量都会影响 feature 的**设计、实现和成本**，并可能**改变 BA 和业务方最初设想的方案**。

##### 2.3.3 Embrace uncertainty（p21）

- BDD 团队**知道**：无论花多长时间写规格说明，他们**不可能一开始就全都知道**。
- 拖慢开发者最主要的事情 = **理解他们需要构建什么**。
- BDD 从业者**假定**需求（更准确地说，**他们对需求的理解**）会在项目生命周期中**演化和变化**。
- 做法：尽早从用户和利益相关者处获取反馈以确认方向正确，并**据此调整（change tack）**，而不是等到项目结束才发现假设错了。
- **最有效的验证方式往往是"尽早做出来给用户看"**。有经验的 BDD 团队会**优先**做这三类 feature：① 能交付价值；② 能提升对"用户真正需要什么 feature"的理解；③ 能帮助理解如何最好地构建和交付这些 feature。

##### 2.3.4 Illustrate features with concrete examples（p21）

```gherkin
Scenario: Transferring money to a savings account
    Given Tess has a current account with $1000
    And she has savings account with $2000
    When she transfers $500 from her current account to her savings account
    Then she should have $500 in her current account
    And she should have $2500 in her savings account
```

| 要点 | 说明 |
|---|---|
| 为什么用例子 | 例子是**传达清晰、精确、无歧义需求的极其有效的方式** |
| 自然语言规格的问题 | 用自然语言写规格**是一种极其糟糕的需求沟通方式** —— 给歧义、假设和误解留下了太大空间 |
| 例子的额外价值 | 是**探索和扩展知识**的好方式：当用户给出一个 feature 行为的例子，团队成员常会要求**更多例子**来展示 corner case、探索 edge case、澄清假设 |
| 谁特别擅长这个 | **测试人员** —— 这正是他们在项目这个阶段参与进来如此有价值的原因 |

##### 2.3.5 A Gherkin primer（p22）

> [!note] Gherkin 是什么（关键定义）
> Gherkin 的设计目标是**既让业务利益相关者容易理解，又容易被 Cucumber / SpecFlow 等专用 BDD 工具自动化**。这样它就**既记录需求，又跑你的自动化测试**。

**结构**：一个 **feature file** 包含一段 feature 的简短描述，后面跟若干 **scenarios**（= 形式化的例子）。

```gherkin
Feature: Transferring money between accounts
  In order to manage my money more efficiently
  As a bank client
  I want to transfer funds between my accounts whenever I need to

  Scenario: Transferring money to a savings account
    Given Tess has a current account with $1000
    And a savings account with $2000.00
    When she transfers $500 from current to savings
    Then she should have $500 in her current account
    And she should have $2500 in her savings account

  Scenario: Transferring with insufficient funds
    Given Tess has a current account with $1000
    And a savings account with $2000.00
    When she transfers $1500 from current to savings
    Then she should receive an 'insufficient funds' error
    Then she should have $1000 in her current account
    And she should have $2000 in her Savings account
```

**Given / When / Then 三件套（必背）**

| 关键字 | 作用 |
|---|---|
| `Given` | 描述场景的**前置条件**，**准备测试环境** |
| `When` | 描述**被测动作** |
| `Then` | 描述**预期结果** |
| `And` / `But` | 用来连接多个 Given / When / Then 步骤，让它们**更易读** |

**Scenario Outline + Examples（p23-24，完整原样保留）**

```gherkin
Scenario Outline: Earning interest
  Given Tess has a <account-type> account with $<initial-balance>
  And the interest rate for <account-type> accounts is <interest>
  When the monthly interest is calculated
  Then she should have earned $<earnings>
  And she should have $<new-balance> in her <account-type> account

  Examples:
  | initial-balance | account-type | interest | earnings | new-balance |
  | 10000           | Current      | 1.0      | 8.33     | 10008.33    |
  | 10000           | Savings      | 3.0      | 25       | 10025       |
  | 10000           | SuperSaver   | 5.0      | 41.67    | 10041.67    |
```

> 该场景会**运行 3 次**（Examples 表每一行一次）。行中的值被插入到 `<...>` 记法标示的占位变量中。好处：**既省打字，又让整个需求一目了然**。

**Data Table（步骤内嵌表格，p24）**

```gherkin
Scenario: Transferring money between accounts within the bank
  Given Tess has the following accounts:
    | account | balance |
    | current | 1000    |
    | savings | 2000    |
  When she transfers 500.00 from current to savings
  Then her accounts should look like this:
    | account | balance |
    | current | 500     |
    | savings | 2500    |
```

> [!warning] 原文此处有一处前后不一致（保留，不代为圆过去）
> p24 结尾写 "We'll look at this notation in much more detail in **chapter 5**"，但目录与正文实际展开表格记法的是**第 7 章**（7.3 Using tables in scenarios）。**此处标注为原文矛盾。**

##### 2.3.6 Don't write automated tests; write executable specifications（p24）

- 验收标准让团队**客观判断 feature 是否被正确实现**；但**手工**为每次代码变更做检查**耗时低效**，还会**拖慢反馈**从而拖慢开发。
- 因此：只要可行，团队就把验收标准变成**自动化验收测试** —— 更准确地说，变成 **executable specifications**。

> [!note] executable specification 的定义（p24）
> An executable specification is an **automated test that illustrates and verifies how the application delivers a specific business requirement**.
> 这些自动化测试**作为构建流程的一部分运行**，每次应用变更时都跑。因此它们**同时**充当：① **验收测试**（判定哪些新 feature 已完成）；② **回归测试**（确保新变更没破坏已有 feature）。

**自动化机制（p25-26，代码原样保留）**

对应步骤文本：
```gherkin
Given Tess has a current account with $1000
```

用 Java + Cucumber 实现：
```java
Client client;

@Given("{client} has a {accountType} account with ${int}")
public void setutAccount(Client client,
                         AccountType accountType,
                         int balance) {
    this.client = client;
    client.opens(BankAccount.ofType(accountType).withBalance(balance));
}
```

> 运行机制：Cucumber 运行场景时会**逐步执行**，用**基本模式匹配**找到与步骤 1 关联的方法；确定方法后，**提取 `accountType`、`balance` 等变量**，然后**执行对应的应用代码**。

| 可执行规格说明 | 传统单元/集成测试或 QA 熟悉的功能测试 |
|---|---|
| 用**接近自然语言**表达 | 用代码表达 |
| 使用**用户和团队成员提议并精炼过的完全相同的例子**，以及**同样的术语和词汇** | 术语由实现方决定 |
| **沟通与验证同等重要**；测试报告**所有项目参与者都能看懂** | 主要面向技术角色 |
| **单一事实来源（single source of truth）** | 需求文档与测试分离 |

> [!warning] 易错点：「单一事实来源」是最关键的收益（p26）
> 如果规格以 Word 文档或 wiki 页面保存（传统项目常见），**需求变更必须同时反映到需求文档和验收测试/测试脚本中** → **高度不一致风险**。
> BDD 团队：**需求和可执行规格说明是同一个东西**；需求变化时，**只在一个地方**直接更新可执行规格说明。

##### 2.3.7 These principles also apply to unit tests（p26）

- BDD **不止于验收测试**。许多核心 BDD 原则也能应用于单元测试。
- **两类规格说明的对照**：

| | 客户 facing 的可执行规格说明 | 开发者 facing 的低层规格说明（单元测试） |
|---|---|---|
| 用什么词 | **业务领域的术语和概念** | 开发者语言 |
| 写给谁 | 业务人员、最终用户 | **开发者写给开发者** |
| 谁定义 | **整个团队协同** | 开发者 |
| 记录什么 | **用户如何与系统交互** | **低层组件行为** |

- **outside-in（由外向内）做法**：开发者实现 feature 时**从验收标准出发，向下推进**，构建让验收标准通过所需的一切。
  - **没有 feature 会被实现**，除非它贡献于一个已识别的业务目标；
  - **没有代码会被编写**，除非它贡献于让一个验收测试通过，从而贡献于实现一个 feature。
- 但在写任何代码之前，BDD 开发者会**先思考这段代码应该做什么**，并把它表达为**低层的、开发者 facing 的可执行规格说明**。开发者**不是**在想"为某个类写单元测试"，而是在想**写描述应用应如何行为的技术规格说明**（例如它应如何响应某些输入、在给定情形下应做什么）。

**JUnit 5 风格的低层可执行规格说明（p27，原样保留）**
```java
@DisplayName("When creating a new bank account")
class WhenCreatingANewAccount {
    @DisplayName("A new account should have an initial balance")
    @Test
    void newAccountBalance() {
        BankAccount account = BankAccount.ofType(AccountType.Savings)
                                         .withBalance(100);
        assertThat(account.getBalance()).isEqualTo(100.0);
    }
}
```
> 其他平台可用 **NUnit**、**Mocha**，或更专门的 BDD 工具 **RSpec**。

> [!info] 建议复习原书图表：第 28 页 - 图 2.5
> 上层是 **High-level acceptance criteria（可执行规格说明形式）**，step definitions 调用应用代码实现步骤；下层是 **Low-level executable specifications（单元测试）**帮助设计详细实现。
> **核心结论**：低层规格说明**自然地由高层规格说明流下来（flow naturally）**；这种写法鼓励**干净的模块化设计**与**模块间定义良好的交互（API）**，并产出**可靠、精确、测试极其充分**的代码。

##### 2.3.8 Deliver living documentation（p29）

- 可执行规格说明产生的报告**不只是给开发者的技术报告**，而是**面向整个团队的产品文档**，用**用户熟悉的词汇**表达。
- 特性：**永远最新**、**几乎不需要手工维护**、**从最新版应用自动生成**；每个 feature 用可读的术语描述，并用**几个关键例子**说明；**Web 应用通常还包含每个 feature 的截图**。

| 角色 | 怎么用活文档 |
|---|---|
| 开发者 | 查看**已有 feature 如何工作** |
| 测试者 / BA | 查看**他们规格化的 feature 是如何实现的** |
| PO / PM | 用**汇总视图**判断项目当前状态、查看进度、决定**哪些 feature 可以发布到生产** |
| 用户 | 看**应用能做什么、怎么工作** |
| 其他开发者 | 低层规格说明 = 极好的**技术文档**，含**可工作的代码示例**，并表达**每条规格说明背后的意图** |

> [!note] 航天飞机案例（p29，说明单元测试早就这么做了）
> IBM Federal Systems Division 在 **1970 年代末**为 NASA 航天飞机编写中央航空电子软件时，其单元测试方法「有令人惊讶的现代感」：
> "During the development activity, specific testing was done to ensure that the mathematical equations and logic paths provided the results expected. These algorithms and logic paths were checked for accuracy and, where possible, compared against results from external sources and against the system design specification (SDS)."
> —— William A. Madden and Kyle Y. Rone, "Design, Development, Integration: Space Shuttle Primary Flight Software System," *Communications of the ACM*（1984 年 9 月）

##### 2.3.9 Use living documentation to support ongoing maintenance work（p30）

- **Robert L. Glass**（*Facts and Fallacies of Software Engineering*, 2002）：**维护占软件成本的 40%–80%**。
- 很多组织里项目上线后交给**另一个维护团队**，这些人**没参与过开发**，需要从零学习代码库 → **有用、相关、最新的功能与技术文档**让这件事容易得多。

**当一次改动导致已有可执行规格说明失败时，只有两种可能原因（p31，必背判断流程）**

| 可能原因 | 处理 |
|---|---|
| ① 被破坏的可执行规格说明**不再反映新的业务需求** | **更新**它；若已不再相关，**删除**它 |
| ② 代码变更**破坏了一个已有需求** | 这是新代码里的 **bug**，**需要修复** |

> [!warning] 易错点：不要神化
> 可执行规格说明**不是**技术文档传统问题的魔法解药。它们**不保证**总是有意义、总是相关 —— 这**需要实践与纪律**。通常还**需要**其他技术、架构、功能文档来补全图景。

#### 2.4 Benefits of BDD（p31）

##### 2.4.1 Reduced waste（p31）
BDD 的核心是**聚焦精力于发现并交付能提供业务价值的 feature，避免那些不能的**。两种浪费：
1. 构建了**与项目底层业务目标不对齐**的 feature → 精力对业务是浪费；
2. 构建了业务需要的 feature，但**方式对业务无用** → 需要**返工（rework）** → 更多浪费。
另外 BDD 通过**更快、更有用的用户反馈**减少浪费，让团队**更早而不是更晚**做变更。

##### 2.4.2 Reduced costs（p32）
减少浪费的**直接后果**。两条路径：① 聚焦构建**有可证明业务价值的** feature（build the right software）→ 降低交付可行产品的成本；② 提升应用代码质量（build the software right）→ **减少 bug 数量** → 减少修 bug 的成本，以及**这些 bug 造成的延期成本**。

##### 2.4.3 Easier and safer changes（p32）
三个来源：① **活文档**用利益相关者熟悉的术语生成 → 更容易理解应用**实际**在做什么；② **低层可执行规格说明**充当开发者的技术文档 → 更容易理解既有代码库并做自己的改动；③ 全面的**自动化验收与单元测试套件** → **降低任何新变更引起回归的风险**。

##### 2.4.4 Faster releases（p32）
全面的自动化测试**大幅加快发布周期**。测试人员**不再需要**在每个新发布前做漫长的手工测试；他们可以**以自动化验收测试为起点**，把时间更高效、更有产出地花在**探索性测试**和其他非平凡的手工测试上。

#### 2.5 Disadvantages and potential challenges of BDD（p32）

##### 2.5.1 BDD requires high business engagement and collaboration（p32）
BDD 实践建立在**对话与反馈**之上 —— 正是对话**驱动并建立**团队对需求的理解。如果**利益相关者不愿意或无法**参与对话与协作，或者**等到项目末尾才给反馈**，就**很难获得 BDD 的全部收益**。

##### 2.5.2 BDD works best in an Agile or iterative context（p33）
BDD 的需求分析实践**假定**很难（甚至不可能）前期完整定义需求，且需求会随团队（和利益相关者）对项目的了解而演化 → **天然更契合 Agile 或迭代式**项目方法论。

##### 2.5.3 BDD doesn't work well in a silo（p33）
- 大型组织里筒仓式开发仍是常态：BA 写详细规格 → 交给（常在外地/离岸的）开发团队；测试交给另一个完全独立的 QA 团队。
- 在这种组织里**仍然可以在编码层面实践 BDD**，开发团队**仍能**期待代码质量显著提升、设计更好、代码更易维护、缺陷更少。
- 但 **BA 团队与开发者之间缺乏互动**，会让用 BDD 实践**渐进澄清和理解真实需求**变得更难。
- **筒仓式测试团队同样是挑战**：QA 团队若等到项目末期才介入或孤立介入，就**错失了早期贡献需求的机会**，导致浪费精力去修本可以更早、更容易发现并修复的问题。如果 QA 团队**参与定义、甚至参与自动化**这些场景，自动化验收标准会**更有价值**。

##### 2.5.4 Poorly written tests can lead to higher test-maintenance costs（p33）
- 创建自动化验收测试（**尤其是复杂 Web 应用**）**需要一定技能**，许多刚开始用 BDD 的团队觉得这是**重大挑战**。
- 如果测试**没有精心设计**（缺少正确的**抽象层次**和**表达力**），就有**脆弱（fragile）**的风险。如果**大量**测试写得不好，**必然难以维护**。

**第 2 章 Summary（p33-34）**
- BDD 最初被构想为让 **TDD** 更容易教/用的一种方式 → 帮助设计并实现**更精确、更高质量**的代码。
- 从业者很快发现 BDD 原则**也能应用于需求发现和业务分析**。
- BDD 从业者用**自顶向下（top-down）**方式实现 feature：以验收标准为**目标**，用**单元测试形式的可执行规格说明**描述每个组件的行为。
- 可执行规格说明可用 **Cucumber 或 SpecFlow** 等工具自动化，产出**自动化回归测试** + **最新的功能文档**。
- BDD 的主要收益：聚焦精力于交付有价值的 feature、减少浪费与成本、让变更更容易更安全、加速发布流程。

---

### 第 3 章 BDD: The whirlwind tour（p35）

> [!abstract] 本章主线
> 用一个**贯穿全章的真实案例**把 BDD 全流程走一遍：**Tracy** 的政府公共交通部门团队要做一个为通勤者提供列车时刻表与实时延误信息的应用。
> 人物表：**Tracy**（team lead / BA 角色）、**Jill**（铁路网络领域专家）、**Tess**（tester）、**Dave**（developer）。示例铁路网是**悉尼铁路网的一部分**（图 3.2，p38）。

#### 3.1 The BDD flow（p36）

| 阶段 | 做什么 | 参与者 | 产出（见封二图/图 3.1） |
|---|---|---|---|
| 1 **Speculate** | 与业务人员对话，识别并理解**高层业务目标**，找出能帮助交付这些目标的**关键 feature** | Business | Product backlog、goals、capabilities、features |
| 2 **Illustrate** | 通过**围绕业务规则和用户旅程的具体例子的对话**，建立对某个 feature 的更深理解 | Business / Testers / Developers | User Stories with acceptance criteria |
| 3 **Formulate** | 把关键例子转成**可执行规格说明**（用业务可读、且能作为自动化测试执行的记法） | Testers / Developers | Executable specifications |
| 4 **Automate** | 把可执行规格说明变成**自动化验收测试**，并用它们**驱动开发过程** | Developers / Testers | Passing automated acceptance tests |
| 5 **Implement and verify** | 实现代码 | Developers | Potentially shippable product increment |
| 6 **Demonstrate** | 通过**的自动化验收测试**作为 feature 被正确实现的**证据**，以及说明当前 feature 及其工作方式的**文档** | — | （团队在此 verify feature 确实做了要求它做的事） |
| 7 **Validate** | 团队与业务**看这些 feature 在真实世界中的表现**，以及是否交付了承诺的业务价值 | Users' customers | Learning and feedback |

> [!info] 建议复习原书图表：第 36 页 - 图 3.1
> Key activities of a BDD team（与封二图相同）。
> **核心结论**：这是一个**环** —— `Validate` 产生的 **Learning and feedback** 会回流到 `Speculate`，所以 BDD **不是一次性的瀑布流程**。

> [!note] 本章的三个作用（p36）
> Scenario 能帮你 **validate 和 extend** 你对问题的理解，也是**极好的沟通工具**。它们是**验收标准的基础**，随后以**自动化验收测试**形式集成进构建流程。与自动化验收测试一起，这些例子**指导开发过程**：帮助设计师准备有效且可用的 UI 设计，帮助开发者发现**为了交付所需 feature 需要实现的底层行为**。

#### 3.2 Speculate: Identifying business value and features（p37）

##### 3.2.1 Identifying business objectives（p38）

| 要点 | 说明 |
|---|---|
| 自测问题 | **你团队的每个成员都能说清项目的业务目标吗？能用几句话说出他们在解决什么业务问题吗？** —— 原文说：你会惊讶地发现有**多少团队做不到** |
| 有共同目标的好处 ① | 更好**对齐**努力，更有效地**应对变化或意外障碍**（例如某 feature 因技术原因无法交付、或比预期贵很多时，可以考虑**能达到同样业务结果**的替代方案） |
| 有共同目标的好处 ② | 团队**更有动力、更投入**，感觉自己是**更大图景的一部分** |

**案例演进（p39）**

| 版本 | 内容 | 问题 |
|---|---|---|
| 项目赞助人初版目标 | "We want to build an application that lets commuters plan their journeys online." | 没解释**通勤者为什么**会用它、它**如何**使他们受益 |
| 背景（任务使命） | 让公共交通对旅客**更有吸引力、更高效**；通勤者**讨厌等待**，想**最小化花在公共交通上的无产出时间**；客户研究显示最大痛点是**错过换乘** | — |
| 最终愿景陈述 | **"The application will help to reduce average travel time for regular commuters by 10% within a year, by allowing them to plan their journeys more effectively."** | ✅ **可度量** |

> [!note] 为什么"可度量"是关键（p39）
> 团队给目标**加了一个数字** → 变得**可度量**。所有通勤者都有在行程开始和结束时刷的**交通卡**，所以**平均行程时间可以相当容易地测量**。这既让团队**知道自己在瞄什么**，也让组织**知道应用是否兑现了承诺**。

##### 3.2.2 Discovering capabilities and features（p39）

- 在 BDD 中我们把初始阶段称为 **Speculate**，因为我们是在**推测（speculating）**哪些 feature 可能帮助组织达成目标。
- **判断标准举例**："在列车晚点时通知通勤者" **有助于**总体目标（让旅客有机会据此改变计划以节省时间）；而"让通勤者给车站打分" **可能价值不高**（对一个赶时间的通勤者提供不了多少可行动信息）。

**Impact Mapping（p39-40，图 3.3）—— 四个基本问题**

| 维度 | 问题 | 本例答案 |
|---|---|---|
| **Why** | Why are we doing this?（业务目标是什么？） | **Reduce travel time on city trains by 10%** |
| **Who** | Whose behavior do we need to change?（关键 actor 是谁？） | **Regular commuters**（绝大多数用户）、**Tourists** |
| **How** | How might their behavior change?（他们行为的什么改变能帮我们达成目标？） | 通勤者：**Make it easier to plan trips**、**Making it easier to adjust plans due to delays**；游客：**Make it easier to get to popular sites** |
| **What** | What software features might support this behavior change? | 见下方清单 |

**团队识别出的两个关键 capability**（p40）：
1. 让通勤者**更容易规划日常通勤**；
2. 让通勤者**能够应对意外延误或中断**。

**最终商定的 essential features（p40，原样保留）**
- Shows the optimal route between two stations
- Allows commuters to record their favorite trips
- Provides real-time train timetable information about service delays to travelers
- Shows real-time information about the location of their train
- Notifies commuters if their train is late

> [!note] 一个重要的优先级判断（p40）
> 虽然**游客和通勤者**都会使用这个服务，但**绝大多数用户是通勤者**，所以**面向这些用户的 feature 对他们想达成的结果影响更大**。

##### 3.2.3 Describing features（p41）

**格式 A：`In order to ... As a ... I want ...`**（p41，注意顺序不可换）

```text
In order to <achieve a business goal or deliver business value>
As a <stakeholder>
I want <to be able to do something>
```

> [!warning] 顺序很重要（原文明确）
> 规划 feature 和 story 时，**首要目标应该是交付业务价值**。**先**说你打算提供什么业务价值，**再**说谁需要你提议的 feature，**最后**说你认为哪个 feature 能支持这个结果。
> 这确保每个 feature **积极贡献于达成业务目标**，从而减少**范围蔓延（scope creep）**的风险；也**不断提醒你当初为什么要实现这个 feature**。

```text
In order to plan my trips more effectively
As a commuter
I want to know the optimal itinerary between two stations
```

**格式 B：`As a ... I want ... So that ...`**（p41）
```text
As a <stakeholder>
I want <something>
So that <I can achieve some business goal>
```
- 目的：帮助开发者**从"谁会用这个 feature、他们期望它为他们做什么"的角度理解需求的上下文**。
- `stakeholder` = 使用 feature 的人，或**对其输出感兴趣的人**；`business goal` = 为什么需要这个 feature、它应提供什么价值。

```text
As a commuter
I want to know the best way to travel between two stations
So that I can get to my destination quickly
```

**格式 B 的增强版：加 "Unlike currently / whereas currently"**（p42）
```text
As a commuter
I want to be able to easily find the optimal route between two stations
So that I can get to my destination quickly
Unlike currently where I need to look up the timetable in a paper booklet
```

> [!tip] 什么时候用哪个格式（p42，经验做法）
> 这些都是便利的约定，**没有义务二选一**，只要记住**清楚表达业务收益**即可。
> 有经验的从业者乐于把 `In order to ... As a ... I want ...` 用于**更高层的 feature**（重点非常放在系统应交付的业务价值上），而在一个 feature 内部更细的 **User Story** 上切换到 `As a ... I want ... So that ...`（此时 story 明确是关于**在该 feature 上下文中为特定用户交付价值**）。

#### 3.3 Illustrate: Exploring a feature with examples（p42）

##### 3.3.1 Discovering the feature（p42）

> [!warning] 为什么要例子（p42）
> 当你听到用户要一个 feature，你会**立刻开始在脑中构建问题的概念模型**。这样做很容易让**隐含的、未说出口的假设**污染你的理解，导致**不准确的心理模型**和后续**错误的实现**。
> **请利益相关者给出具体例子**是检验和确认你对问题理解的好方法。

**"show the optimal route between two stations" 的发现对话（p42-43，完整保留）**

| 人 | 话 |
|---|---|
| Tracy | Can you give me an example of a commuter traveling between two stations? |
| Jill | Sure, how about going from **Epping to Town Hall**? |
| Tracy | And what would that look like? |
| Jill | Well, they'd have to take the **T9 line**. That's a heavily used line, and there are **between 8 and 16 trains per hour**, depending on the time of day. We'd just need to propose the next scheduled trips on that line. |
| Dave | Is the next train that arrives always the best train to take? |
| Jill | Not always; **if the next train is an all-stops train, and the following is an express, then the following one might be better.** |
| Tess | Will there always be a next train? |
| Jill | No; they stop around midnight. **If the last train has already left for the night, we would need to tell the commuter about the night bus options.** |
| Dave | And are there any days the trains don't run at all? |
| Jill | Well, I don't think so, but I would have to check with the timetable people; it might happen on certain lines. |
| Tracy | Could you have a trip where a commuter would have the choice of more than one line? |
| Jill | Yes, a commuter going from **Hornsby to Central** could take the **T9 or the T1**. The trip time will vary from about **37 minutes to around 48 minutes**, and trains from any of these lines typically arrive every couple of minutes, so we'd need to give commuters enough information on departure and arrival times for the trains on both lines. |

**结论（p43）**：即便在这个相对直接的例子里也有微妙之处 —— **不是简单提议"下一班车"就行**，你必须给通勤者**所有已排定即将发车列车的发车和到达时间详情**。

**Example Mapping 的卡片颜色约定（p43，必背）**

| 颜色 | 含义 |
|---|---|
| 黄色（顶部） | 正在讨论的 **feature 或 User Story** |
| **蓝色** | **业务规则（business rules）** |
| **绿色** | 这些规则的**例子和反例（examples and counterexamples）** |
| **粉色** | **现在没有答案的问题（questions）** |

> Example Mapping 由 **Matt Wynne** 发明（https://cucumber.io/blog/example-mapping-introduction/）。同类的引导技术还有 **Feature Mapping**。

> [!info] 建议复习原书图表：第 44 页 - 图 3.4
> Tracy 的 Example Map：顶部黄卡 `Show the optimal route between two stations`；三条蓝卡规则 `Commuters should be told which train will take them to their destination` / `...which train will arrive at their destination first` / `...about night buses if no trains are available`；绿卡例子 `The one where there is only one possible line` / `The one where the last train has already left` / `The one where an express train leaving later arrives first` / `The one where alternative routes are possible`；粉卡问题 `What about public holidays? Are there any days the trains don't run at all?`
> **核心结论**：一张黄卡下挂若干蓝卡规则、每个规则下挂绿卡例子，一旦某个规则下**例子过多或出现粉卡问题**，就说明**这里需要再切分 story 或需要更多信息** —— 这正是 Example Mapping 用来**暴露不确定性和指导切分**的机制。

##### 3.3.2 Slicing the feature into User Stories（p44）

- 这类对话**常会暴露不确定性或复杂性**，从而促使我们**把 feature 切成更小的块**。
- **Scrum 约束**：一个 User Story 需要小到**能在一个 sprint 内交付**。若一个 feature 需要**超过一个 sprint**，最好**切成几个 story**，跨多个 sprint 增量交付 → **团队更早、更频繁地获得反馈**，从而降低出错风险。

**切出来的两个 story（p44-45，原样保留）**

```text
Direct Connections
The one where there is only one possible line
As a commuter traveling between two stations on the same line
I want to know what time the next trains for my destination will leave
So that I can spend less time waiting at the station
```

```text
Alternative Routes
The one where alternative routes are possible
As a commuter traveling between two stations on different lines
I want to know what time the fastest train to my destination will leave
So that I can spend less time waiting at the station or for connecting trains
```

> [!tip] 切分策略（p44）
> 第一个例子卡 "The one where there is only one possible line" **可以作为一个独立的 User Story 交付**。这个简单场景让团队**在没有太多领域复杂性的情况下**先搭起**初始应用架构**。

#### 3.4 Formulate: From examples to executable specifications（p45）

**Given-When-Then 模板（p45）**
```text
Given <a context>
When <something happens>
Then <you expect some outcome>
```

> 这个格式帮助你**按"用户如何与系统交互、结果应该是什么"来思考**。因为你以后可能要自动化这些测试，**格式不那么灵活**：**Given、When、Then 这类词对这些工具有特殊含义，最好把它们当作特殊关键字**。
> 在 BDD 行话里，这些形式化的例子被称为 **scenarios**。

**场景被反复精炼的三轮（p46，展示"写场景即发现需求"的过程，完整保留）**

第 1 轮：
```gherkin
Scenario: Display the next train going to the requested destination
  Given the next train leaves Hornsby at 8:02
  When Travis wants to travel from Hornsby to Chatswood at 8:00
  Then he should be told to take the 8:02 train
```
> Jill 读出来后发现漏洞："**这不太对。从 Hornsby 出发的有两条线，8:02 从 Hornsby 开的车可能去两个方向之一。你需要知道 Travis 坐哪条线、哪个方向。**"

第 2 轮（加上线路名和方向）：
```gherkin
Scenario: Display the next train going to the requested destination
  Given the T1 train to Chatswood leaves Hornsby at 8:02
  When Travis wants to travel from Hornsby to Chatswood at 8:00
  Then he should be told to take the 8:02 train
```
> Jill 仍不满意："**这不太现实。Travis 只有两分钟买票并走到正确站台。他真的需要知道接下来几班车，而不只是下一班。**"

第 3 轮（改成多个时刻）：
```gherkin
Scenario: Display the next train going to the requested destination
  Given the T1 train to Chatswood leaves Hornsby at 8:02, 8:15, 8:21
  When Travis wants to travel from Hornsby to Chatswood at 8:00
  Then he should be told about the trains at: 8:02, 8:15
```

> [!note] 核心结论（p46-47）
> **仅仅是一起把这些场景写下来这个简单动作**，就是**改进我们对所解问题的理解、冲出（flush out）隐藏假设、降低风险**的极好方式。许多团队发现**光是这些对话就显著减少缺陷、提升交付 feature 的质量**。

#### 3.5 Automate: From executable specifications to automated tests（p47）

**BDD 工具一览（p47）**

| 工具 | 语言/平台 |
|---|---|
| **Cucumber** | Java、JavaScript、Ruby 及许多其他语言 |
| **SpecFlow** | .NET |
| **Behave** | Python |

> 这些工具**并非不可或缺**，但它们让以类似 Given-When-Then 的**结构化形式**表达自动化测试更容易 → PO 和测试者**更容易理解和识别**自动化验收标准 → 提升他们对自动化测试及整体方法的信心。

##### 3.5.1 Setting up a project with Maven and Cucumber（p47）

**本章技术栈**：Cucumber + Java，构建用 **Maven**，测试报告用 **Serenity BDD**（`http://serenity-bdd.info`）。

**环境要求（p47）**

| 软件 | 版本 |
|---|---|
| Java JDK | 示例代码用 **OpenJava 12.0.2** 开发，**JDK 1.8 或更高**即可 |
| Maven | **3.6.x 或更高** |
| Git | 若要跟着做并看示例解决方案，还需要一个 GitHub 账号 |

**搭建步骤（p48-50）**

1. 用 GitHub 上的 **Serenity Cucumber Starter** 模板项目（`https://github.com/serenity-bdd/serenity-cucumber-starter`）创建新项目。有 GitHub 账号点 **Use This Template** 创建自己的仓库；没有则点 **Code** 菜单下载 zip。该模板包含**骨架项目结构 + 较新版本的 Cucumber 与 Serenity BDD**。
2. 命名为 `train_timetables`，克隆到本地：
```bash
C:\Users\tess\projects>git clone https://github.com/bdd-in-action-second-edition/train-timetables.git
Cloning into 'train-timetables'...
remote: Enumerating objects: 43, done.
```
3. 导入 IDE。**关键目录/文件**：

| 路径 | 用途 |
|---|---|
| `src` | 主目录，包含应用源码 |
| `src/main/java` | 应用源码 |
| `src/test/java` | 测试的 Java 类 |
| `src/test/resources` | 测试套件需要的其他文件，如 **Cucumber feature 文件** |
| `pom.xml` | Maven 构建脚本 |
| `build.gradle` | 等价的 Gradle 构建脚本 |

4. 跑一次验证（p50）：
```bash
$ cd train-timetables
$ mvn verify
[INFO] Scanning for projects...
…
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
…
[INFO] --------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] --------------------------------------------------------------------
[INFO] Total time:  14.320 s
[INFO] Finished at: 2021-10-09T07:54:04+01:00
[INFO] --------------------------------------------------------------------
```
5. 收尾：把 starter package 重命名为与自己组织和项目相关的名字，**删掉示例代码和示例 feature 文件**。

##### 3.5.2 Recording the executable specifications in Cucumber（p51）

**Listing 3.1 —— 用 Cucumber 表达的验收标准（p51-52，原样保留）**

```gherkin
Feature: Show next departing trains
  As a commuter traveling between two stations on the same line
  I want to know what time the next trains for my destination will leave
  So that I can spend less time waiting at the station

  Scenario: Next train going to the requested destination on the same line
    Given the T1 train to Chatswood leaves Hornsby at 8:02, 8:15, 8:21
    When Travis wants to travel from Hornsby to Chatswood at 8:00
    Then he should be told about the trains at: 8:02, 8:15
```

> 这比前面讨论的例子**只是稍微结构化了一点**。加粗的词（**Feature、Scenario、Given、When、Then**）是**标记 feature 文件结构的关键字**，**其他一切都是纯业务语言**。

**Java 项目的 feature 文件放置约定（p52）**

| 约定 | 说明 |
|---|---|
| 根目录 | `src/test/resources/features` |
| 分组方式 | 在该目录下按**高层 capability 或 theme** 分组 |
| 本例演进出的目录 | `itineraries`（行程计算与时刻表信息）、`commuters`（通勤者个性化行程数据）、`notifications`（延误通知） |
| 本例当前文件 | `src/test/resources/features/itineraries/show_next_departing_trains.feature` |

```text
|____src
| |____test
| | |____resources
| | | |____features
| | | | |____itineraries
| | | | | |____show_next_departing_trains.feature
```

> [!note] 关键认知（p52-53）
> 这**已经算一份可执行规格说明**了。虽然场景背后还没有任何代码让它真的测到东西，**你仍然可以执行它**。执行时测试会**失败**（因为没有代码去实现它们），但 **Serenity BDD 仍会生成一份报告，展示等待实现的场景**。
>
> ```bash
> $ mvn clean verify
> ```
> 会产出一大段难看的错误信息（图 3.9），但也会在 `target/site/serenity` 目录下生成一组报告。打开该目录下的 `index.html`，点击屏幕底部 Test 表中唯一的测试，就能看到**Pending 状态的 Cucumber feature**（图 3.10）。

> [!warning] 这一点的意义（p53）
> 此时这个场景**不再是简单的文本文档；它现在是一份可执行规格说明**。它可以**作为自动化构建流程的一部分运行**，自动判定某个 feature 是否已完成。
> 而且场景中使用的语言**非常接近 Jill 在与团队对话中使用的术语** —— 当场景出现在测试报告里时，这种熟悉的语言让测试者、最终用户和其他非开发者**更容易理解正在测什么 feature、怎么测**。

##### 3.5.3 Automating the executable specifications（p54）

**测试运行器（runner）类（p54，原样保留）**
```java
@RunWith(CucumberWithSerenity.class)
@CucumberOptions(features="src/test/resources/features/",
                 glue="manning.bddinaction"
)
public class AcceptanceTestSuite {}
```
> 配置为运行 `features` 目录下的**所有 feature 文件**。

**待实现的场景（p54）**
```gherkin
Scenario: Next train going to the requested destination on the same line
    Given the T1 train to Central leaves Hornsby at 08:02, 08:15, 08:21
    When Travis wants to travel from Hornsby to Chatswood at 08:00
    Then he should be told about the trains at: 08:02, 08:15
```

**机制说明（p54）**
- 需要为**每一个** Given / When / Then 步骤**写一个方法**。
- Cucumber 用专门的注解（**`@Given`、`@When`、`@Then`**）知道每个场景步骤该跑哪个方法。
- 这些注解使用一种叫 **Cucumber Expressions** 的特殊记法，用来识别场景中代表**测试数据**的部分（例如线路、车站、时间）。
- 我们通常把这段代码称为 **glue code（胶水代码）**，因为它**把场景步骤中的文本绑定到实际的测试自动化代码或应用代码**。

**第一版 glue code（p54）**
```java
@Given("the {line} train to {station} leaves {station} at {times}")
public void theTrainLeavesAt(String line,
                             String to,
                             String from,
                             List<LocalTime> departureTimes) {}
```

**Listing 3.2 —— 基础 Cucumber 场景实现（p55，原样保留）**

```java
package com.bddinaction.traintimetables.stepdefinitions;

import io.cucumber.java.ParameterType;
import io.cucumber.java.en.Given;
import io.cucumber.java.en.Then;
import io.cucumber.java.en.When;

public class DepartingTrainsStepDefinitions {
    @Given("the {} train to {} leaves {} at {}")
    public void theTrainLeavesAt(String line,
                                 String to,
                                 String from,
                                 String departureTimes) {}

    @When("Travis want to travel from {} to {} at {}")
    public void travel(String from, String to, String departureTime) {}

    @Then("he should be told about the trains at: {}")
    public void shouldBeToldAboutTheTrainsAt(String expectedTimes) {}
}
```

> Tess 把这个方法放在 `DepartingTrainsStepDefinitions` 类中，放在**测试运行器类正下方的 `steps` 包**里。
> **对于实践 BDD 的团队，这样的代码是通往生产代码的入口（gateway）**：它精确地告诉你的底层代码需要做什么才能满足业务需求。

> [!warning] 原文此处存在一处不一致（保留，不代为圆过去）
> 同一章中 glue code 出现了**两种写法**：p54 用**具名自定义参数类型** `{line} / {station} / {times}`，p55 的 Listing 3.2 却退化成**匿名占位符** `{}` 且参数类型为 `String`。p56 起又回到具名 `{times}` / `{time}` 并配套 `@ParameterType`。**这是原文的编排不一致，标注如上。**

##### 3.5.4 Implementing the glue code（p55）

> [!tip] 顺序原则（p55）
> BDD 从业者喜欢**从需要获得的结果出发、反向推进** —— 所以 Tess 和 Dave **从 `@Then` 步骤开始**，它表达的就是他们期望的结果。

**第 1 步：在 `@Then` 中定义期望（p55-56，原样保留）**
```java
  @Then("he should be told about the trains at: {times}")
  public void shouldBeToldAboutTheTrainsAt(List<LocalTime> expected) {
    assertThat(proposedDepartures).isEqualTo(expected);
  }

  @ParameterType(".*")
  public LocalTime time(String timeValue) {
    return LocalTime.parse(timeValue, DateTimeFormatter.ofPattern("H:mm"));
  }

  @ParameterType(".*")
  public List<LocalTime> times(String timeValue) {
    return stream(timeValue.split(","))
            .map(String::trim)
            .map(this::time)
            .collect(Collectors.toList());
  }
```
| 要点 | 说明 |
|---|---|
| `{times}` | 引入的**自定义 Cucumber Expression**，表示**期望时间列表** |
| `{time}` / `{times}` | 定义为**把字符串值解析并转换成单个日期或日期列表** |
| `@ParameterType(".*")` | 声明自定义参数类型的方式 |

> 原文强调：这段代码**自然编译不过**。还需要声明 `proposedDepartures` 变量、搞清建议的车次从哪来 —— "**但时候到了自然会有的**"。

> [!note] 为什么"先写可执行规格说明再写代码"有价值（p56）
> 它是**发现并充实交付业务目标所需技术设计**的极好方式：帮你发现**哪些领域类合理、需要哪些服务、服务间如何交互**；还帮你思考**如何让代码易于测试**；而**易于测试的代码就是易于维护的代码**。

**第 2 步：在 `@When` 中发现服务类 API（p56，原样保留）**
```java
  List<LocalTime> proposedDepartures;

  @When("Travis want to travel from {} to {} at {time}")
  public void travel(String from, String to, LocalTime departureTime) {
    proposedDepartures = itineraryService.findNextDepartures(departureTime,
                                                             from, to);
  }

  @ParameterType(".*")
  public LocalTime time(String timeValue) {
    return LocalTime.parse(timeValue);
  }
```
```java
    ItineraryService itineraryService = new ItineraryService();
```
```java
  public class ItineraryService {
public List<LocalTime> findNextDepartures(LocalTime departureTime,
                                              String from, String to) {
        return null;
    }
  }
```

**第 3 步：从验收测试切到单元测试（p57）**

| | 验收测试 | 单元测试 |
|---|---|---|
| 使用的栈 | **完整或接近完整**的应用栈 | **隔离的**单个组件 |
| 作用 | 演示**高层的、端到端的**应用行为 | 更容易**聚焦让某个类工作**、识别它需要的其他服务/组件；更容易**检测和隔离错误或回归** |
| 数量 | 一条验收标准 | **通常需要写许多小的单元测试**才能让一条验收标准通过（图 3.11） |

> **TDD 三步（回顾，p57）**：写一个描述你期望应用如何行为的测试 → 自然失败（还没写代码）→ 写**刚好够**的代码让它通过 → 一旦通过，回头看代码，思考如何整理、重构以改进设计、或 simply 让它下次回来读时更好懂。

| | TDD | BDD |
|---|---|---|
| 共同点 | 都是 **example-driven development** 的例子：都用**具体例子**来说明、讨论、理解要实现的行为 | |
| 中心 | **以开发者为中心（developer-centric）** | **以团队为中心（team-centric）** |
| 层级 | 在**类、方法、API** 的细节层面运作 | 看**业务目标、feature、场景**的大图景 |

**第 4 步：写一个简单的 TDD 测试用例（p58，Listing 3.3，原样保留）**

```java
package manning.bddinaction.itineraries;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import java.time.LocalTime;
import java.util.List;
import static org.assertj.core.api.Assertions.assertThat;

@DisplayName("When finding the next train departure times")
class WhenFindingNextDepatureTimes {
    @Test
    @DisplayName("we should get the first train after the requested time")
    void tripWithOneScheduledTime() {
        // Given
        ItineraryService itineraryService = new ItineraryService();
        // When
        List<LocalTime> proposedDepartures
            = itineraryService.findNextDepartures(LocalTime.of(8:25),
                                                  "Hornsby",
                                                  "Central");
        // Then
        assertThat(proposedDepartures)
            .containsExactly(LocalTime.of(8:30));
    }
}
```

> [!warning] Tess 对这个测试的批评（p59，体现好测试的标准）
> "我不太满意这个测试。我看得出我们想找 8:25 之后从 Hornsby 到 Central 的下一班车，**但它没说清为什么答案是 8:30。我们是不是依赖了可能会变的测试数据？这个时间从哪来的？**"

**第 5 步：重构测试，注入 timetable（p59，原样保留）**
```java
    private LocalTime at(String time) {
    return LocalTime.parse(time, DateTimeFormatter.ofPattern("H:mm"));
    }

    private TimeTable departures(LocalTime... departures) {
         return null;
    }

    @Test
 @DisplayName("should the first after the departure time")
 void tripWithOneScheduledTime() {
    // Given
    timeTable = departures(at("8:10"), at("8:20"), at("8:30"));
    itineraries = new ItineraryService(timeTable);
    // When
    List<LocalTime> proposedDepartures
       = itineraries.findNextDepartures(at("8:25"),"Hornsby","Central");
    // Then
    assertThat(proposedDepartures).containsExactly(at("8:30"));
 }
```

**第 6 步：实现 `ItineraryService`（p60，Listing 3.4，原样保留）**

```java
package manning.bddinaction.itineraries;

import manning.bddinaction.timetables.TimeTable;
import java.time.LocalTime;
import java.util.List;
import java.util.stream.Collectors;

public class ItineraryService {
    private TimeTable timeTable;

    public ItineraryService(TimeTable timeTable) {
        this.timeTable = timeTable;
    }

    public List<LocalTime> findNextDepartures(LocalTime departureTime,
                                              String from,
                                              String to) {
        var lines = timeTable.findLinesThrough(from, to);
        return lines.stream()
               .flatMap(line -> timeTable.getDepartures(line)
                                         .stream())
               .filter(trainTime -> !trainTime.isBefore(departureTime))
               .sorted()
               .limit(2)
               .collect(Collectors.toList());
    }
}
```

| 行 | 作用 |
|---|---|
| `findLinesThrough(from, to)` | 向 timetable 询问**经过出发站和目的站的线路** |
| `getDepartures(line)` | 向 timetable 询问**这些线路上的发车时刻列表** |
| `filter(!isBefore(departureTime))` | **只保留不早于**请求发车时刻的班次 |
| `sorted()` | **早的排前面** |
| `limit(2)` | **只保留前两个**发车时刻 |
| `collect(toList())` | 作为 `List<LocalTime>` 返回 |

> [!note] outside-in（由外向内）是本节的灵魂（p57、p60）
> 实现一个层时，我们会发现它运行所需的其他东西、需要调用的其他服务。我们有两种选择：**立刻构建**它们，或者**先把它们放到一边，建模为接口或哑类，之后再回来**。
> 原文结论：**对简单问题第一种可行；对更复杂的代码，保持专注在手头工作上通常高效得多。**

**第 7 步：由此反推出 `TimeTable` 接口（p61，原样保留）**
```java
public interface TimeTable {
    List<String> findLinesThrough(String from, String to);
    List<LocalTime> getDepartures(String lineName, String from);
}
```
> 以后可能有更多方法，但**从 itinerary service 的角度看，这些就够了**。这正是 outside-in 的收益：他们**精确地识别出了需要的方法以及这些方法应该做什么**。

**第 8 步：完成测试中的 `departures()` 假实现（p61）**
```java
private TimeTable departures(LocalTime... departures) {
    return new TimeTable() {
      @Override
      public List<String> findLinesThrough(String from,
                                           String to) {
        return List.of("T1");
      }
      @Override
      public List<LocalTime> getDepartures(String line, String from) {
        return List.of(departures);
      }
    };
    }
```

**第 9 步：完成 `WhenFindingNextDepatureTimes` 测试类（p62-63，Listing 3.5，原样保留）**

```java
package manning.bddinaction.itineraries;

import manning.bddinaction.timetables.TimeTable;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.util.List;
import static org.assertj.core.api.Assertions.assertThat;

@DisplayName("When finding the next departure times")
class WhenFindingNextDepatureTimes {
    private LocalTime at(String time) {
        return LocalTime.parse(time, DateTimeFormatter.ofPattern("H:mm"));
    }

    private static TimeTable departures(LocalTime... departures) {
        return new TimeTable() {
            @Override
            public List<String> findLinesThrough(String departingFrom,
                                                 String goingTo) {
                return List.of("T1");
            }
            @Override
            public List<LocalTime> getDepartures(String line,
                                                 String from) {
                return List.of(departures);
            }
        };
    }

    TimeTable timeTable;
    ItineraryService itineraries;

    @Test
    @DisplayName("should the first after the departure time")
    void tripWithOneScheduledTime() {
        timeTable = departures(at("8:10"), at("8:20"), at("8:30"));
        itineraries = new ItineraryService(timeTable);
        List<LocalTime> proposedDepartures
            = itineraries.findNextDepartures(at("8:25"),
                                             "Hornsby","Central");
        assertThat(proposedDepartures).containsExactly(at("8:30"));
    }

    @Test
    @DisplayName("should propose the next 2 trains")
    void tripWithSeveralScheduledTimes() {
        timeTable
          = departures(at("8:10"), at("8:20"), at("8:30"), at("8:45"));
        itineraries = new ItineraryService(timeTable);
        List<LocalTime> proposedDepartures
         = itineraries.findNextDepartures(at("8:05"),"Hornsby","Central");
        assertThat(proposedDepartures)
          .containsExactly(at("8:10"), at("8:20"));
    }

    @Test
    @DisplayName("No trains should be returned if none are available").
    void anAfterHoursTrip() {
        timeTable = departures(at("8:10"), at("8:20"), at("8:30"));
        itineraries = new ItineraryService(timeTable);
        List<LocalTime> proposedDepartures
                = itineraries.findNextDepartures(at("8:50"),
                "Hornsby", "Central");
        assertThat(proposedDepartures).isEmpty();
    }
}
```

| 三个测试覆盖的行为 | 断言 |
|---|---|
| 找 8:25 之后的**第一班** | `containsExactly(at("8:30"))` |
| 有多个时刻时**只返回前两个** | `containsExactly(at("8:10"), at("8:20"))` |
| **边缘情况**：没有更多车次 | `isEmpty()` |

**第 10 步：在 `@Given` 中自动化前置条件（p63）**

```gherkin
Given the T1 train to Central leaves Hornsby at 8:02, 8:15, 8:21
```
> 这一步需要准备 itinerary service 要用的 `TimeTable`。虽然**可以用和前面单元测试里一样的假 timetable**，但**像这样的 BDD 场景通常想验证所有系统组件能协同工作**。

Tess 与 Dave 提议新增一个 **`CanScheduleServices`** 接口（p63，原样保留）：
```java
public interface CanScheduleServices{
    void scheduleService(String line,
                         List<LocalTime> departingAt,
                         String departure,
                         String destination);
}
```
> 为什么不直接加到 `TimeTable` 接口？Dave 的理由：**"it feels like a separate concern"（感觉像是一个独立的关注点）**。

重写后的 Given glue code（p63-64）：
```java
    InMemoryTimeTable timeTable = new InMemoryTimeTable();
    ItineraryService itineraryService = new ItineraryService(timeTable);

    @Given("the {} train to {}  leaves {}  at {times}")
    public void theTrainLeavesAt(String line,
                                 String from,
                                 String to,
                             List<LocalTime> departureTimes) {
        List<LocalTime> departureTimes = localTimesFrom(departingAt);
        timeTable.scheduleService(line, departureTimes, from, to);
    }
```

**第 11 步：实现服务（p64）**

空实现（原样保留）：
```java
public class InMemoryTimeTable implements TimeTable, CanScheduleServices {
    @Override
    public void scheduleService(String line,
                                List<LocalTime> departingAt,
                                String departure,
                                String destination) {}
    @Override
    public List<String> findLinesThrough(String from, String to) {
        return null;
    }
    @Override
    public List<LocalTime> getDepartures(String lineName, String from) {
        return null;
    }
}
```

第一个测试（p64，原样保留）：
```java
@DisplayName("When scheduling train services")
class WhenRecordingTrainSchedules {
    // Given
    InMemoryTimeTable timeTable = new InMemoryTimeTable();
    @Test
    @DisplayName("We can schedule a trip with a single scheduled time")
    void tripWithOneScheduledTime() {
        // When
        timeTable.scheduleService("T1", LocalTimes.at("09:15"),
                                  "Hornsby",
                                  "Central");
        // Then
        assertThat(timeTable.getDepartures("T1", "Hornsby")).
            .hasSize(1);
    }
}
```

由此推出的数据结构（p65，原样保留）：
```java
public class InMemoryTimeTable implements TimeTable, CanScheduleServices {
    private Map<String, ScheduledService> schedules = new HashMap<>();
    @Override
    public void scheduleService(String line,
                                List<LocalTime> departingAt,
                                String from,
                                String to) {
        schedules.put(line,
                      new ScheduledService(from, to, departingAt));
    }
}
```
```java
public class ScheduledService {
    private final String departure;
    private final String destination;
    private final List<LocalTime> departureTimes;
    public ScheduledService(String from, String to, List<LocalTime> at) {
        this.departure = from;
        this.destination = to;
        this.departureTimes = at;
    }
       …
}
```

**第 12 步：实现 timetable 查询（p65-66）**
```java
    @Test
    @DisplayName("We can ask which lines go through any two stations")
    void queryLinesThroughStations() {
        // When
        timeTable.scheduleService("T1",
                                  LocalTimes.at("09:15"),
                                  "Hornsby", "Central");
        // Then
        assertThat(timeTable.findLinesThrough("Hornsby",
                                "Central")).hasSize(1);
    }
```

初版实现（可读性差，p66）：
```java
    @Override
    public List<String> findLinesThrough(String from, String to) {
         schedules.entrySet()
                .stream()
                .filter(line -> (line.getValue().getDeparture().equals(from)
                        && line.getValue().getDestination().equals(to)))
                .map(Map.Entry::getKey)
                .collect(Collectors.toList());
         }
```

**第 13 步：重构（p66）** —— 抽出两个辅助方法，让代码表达业务意图：
```java
private Set<String> lineNames() { return  schedules.keySet(); }
private boolean lineGoesThrough(String line, String from, String to){
  return schedules.getOrDefault(line, ScheduledService.NO_SERVICE)
                  .goesBetween(from,to);
}
@Override
public List<String> findLinesThrough(String from, String to) {
  return lineNames().stream()
                    .filter(line  -> lineGoesThrough(line, from, to))
                    .collect(Collectors.toList());
}
```

同步重构 `ScheduledService`（p67，原样保留）：
```java
public class ScheduledService {
  private final String from;
  private final String to;
  private final List<LocalTime> departureTimes;
  public static ScheduledService NO_SERVICE
                   = new ScheduledService("","", Lists.emptyList());
  public ScheduledService(String from, String to, List<LocalTime> at) {…}
  public List<LocalTime> getDepartureTimes() {
    return departureTimes;
  }
  public boolean goesBetween(String from, String to) {
    return this.from.equals(from) && this.to.equals(to);
  }
}
```

另一个测试（p67）：
```java
  @Test
  @DisplayName("Each line can have a number of departure times")
  void trainLinesHaveMoreThanOneDepartureTime() {
    // When
    timeTable.scheduleService("T1",
                LocalTimes.at("09:15","09:45"),
                "Hornsby",
                "Central");
    // Then
    assertThat(timeTable.getDepartures ( "T1", "Hornsby")).hasSize(2);
  }
```

**第 14 步：完成的 `InMemoryTimeTable`（p67-68，Listing 3.6，原样保留）**

```java
package manning.bddinaction.timetables;

import java.time.LocalTime;
import java.util.*;
import java.util.stream.Collectors;

public class InMemoryTimeTable implements TimeTable, CanScheduleServices {
  private Map<String, ScheduledService> schedules = new HashMap<>();

  @Override
  public void scheduleService(String line,
                                List<LocalTime> departingAt,
                                String from,
                                String to) {
      schedules.put(line,
                    new ScheduledService(from, to, departingAt));
  }

  private Set<String> lineNames() { return  schedules.keySet(); }

  private boolean lineGoesThrough(String line, String from, String to) {
    return schedules.getOrDefault(line, ScheduledService.NO_SERVICE)
                        .goesBetween(from,to);
  }

  @Override
  public List<String> findLinesThrough(String from, String to) {
    return lineNames().stream()
                      .filter(line  -> lineGoesThrough(line, from,to))
                      .collect(Collectors.toList());
  }

  @Override
  public List<LocalTime> getDepartures(String lineName, String from) {
    if (!schedules.containsKey(lineName)) {
      throw new UnknownLineException("No line found: " + lineName);
    }
    return schedules.get(lineName).getDepartureTimes();
  }
}
```

> [!note] 完整流程复盘（p55-68）
> `@Then`（期望结果）→ 发现需要 `proposedDepartures` 和 `itineraryService` → `@When` → 发现 `ItineraryService.findNextDepartures()` → 切到**单元测试**用 TDD 驱动实现 → 由此反推 `TimeTable` 接口 → `@Given` → 新增 `CanScheduleServices` 接口 → 实现 `InMemoryTimeTable` → 重构。
> **每一步"卡住"的地方，就是设计信息浮现的地方。**

#### 3.6 Demonstrate: Tests as living documentation（p68）

| 要点 | 说明 |
|---|---|
| 通过的验收测试 = **进度度量** | 一个已实现的测试**要么通过要么失败**。理想情况下，**若一个 feature 的所有验收标准都已自动化并成功运行，你就可以说这个 feature 已完成、可以上生产** |
| 测试状态 = **开发进度指示** | **通过的测试数 / 已规格化的验收标准总数** 的比例，能很好地反映**已完成多少、还剩多少** |
| 跟踪趋势 | 通过跟踪**已完成的自动化验收测试数** 对比 **pending 测试数**，可以看出**随时间推移的进展** |
| 叙事式写法的额外收益 | **每一条自动化验收测试都变成一个"有文档的、可工作的例子"**，说明系统如何被用来解决某个特定业务需求。**Web 测试甚至会沿途附带截图** |

> [!info] 建议复习原书图表：第 69 页 - 图 3.12
> The passing test should now appear in the test reports.
> **核心结论**：报告里**通过的场景与 pending 的场景并存**，一眼就能看出「哪些 feature 已交付、哪些还在待实现」。

> [!warning] 关于「测试通过就自动上生产」（p69）—— 原文的清醒表述
> 当自动化验收测试通过就**自动部署到生产**，需要**极大的纪律**以及对自动化测试**质量和覆盖面的最高信心**。这是一个**值得追求的目标**，也有若干组织做到了，**但对大多数组织来说，事情没那么简单**。
> 在典型企业环境里，测试人员**很可能仍希望**至少做一些**探索性测试**再发布到生产。但如果自动化测试结果**清晰可见**，就能为 QA 团队**省下数天乃至数周**原本花在**回归或基础机械性测试**上的时间，让他们聚焦在更有趣的测试活动上 —— 这反过来**显著加快发布周期**。

#### 3.7 BDD reduces maintenance costs（p70）

- 许多组织里，做初始项目的开发者**不负责**上线后的维护，工作交给 **maintenance / BAU（Business as Usual）团队**。这些人**没参与过开发**，需要从零学习代码库 → 可执行规格说明和活文档是**理顺交接过程**的极好方式。

**维护变更案例：把"下 2 班车"改成"下 4 班车"（p70-71）**

| | 原场景 | 新场景 |
|---|---|---|
| Given | `the T1 train to Central leaves Hornsby at 08:02, 08:15, 08:21` | `the T1 train to Chatswood leaves Hornsby at 08:02, 08:15, 08:21, 8:34, 8:45` |
| When | `Travis wants to travel from Hornsby to Chatswood at 08:00` | 同 |
| Then | `he should be told about the trains at: 08:02, 08:15` | `he should be told about the trains at: 08:02, 08:15, 08:21, 08:34` |

> [!note] 运行新场景 → **它会失败。这是好事！**（p71，原文加粗强调）
> "This is good! It demonstrates that the application doesn't do what the requirements ask of it." —— 它**证明了应用没有做需求要求它做的事**，于是你有了**实现这项修改的起点**。

接着用单元测试**隔离需要变更的代码**（p70-71，原样保留）：
```java
@Test
@DisplayName("should propose the next 4 trains")
void tripWithSeveralScheduledTimes() {
    timeTable
      = departures(
          at("8:10"),at("8:20"),at("8:30"),at("8:45"),at("8:45"));
    itineraries = new ItineraryService(timeTable);
    List<LocalTime> proposedDepartures
       = itineraries.findNextDepartures(at("8:05"), "Hornsby", "Central");
    assertThat(proposedDepartures)
       .containsExactly(at("8:10"), at("8:20"), at("8:30"),at("8:45"));
    }
```

**维护变更的三条通用规则（p71，必背）**

| 变更类型 | 做法 |
|---|---|
| ① 对**已有 feature 的修改** | **更新**自动化验收标准以反映新需求 |
| ② 现有验收标准**没抓到的 bug 修复** | **先写新的自动化验收标准复现该 bug** → **修 bug** → **用验收标准证明 bug 已解决** |
| ③ 变更大到让已有验收标准**变得多余** | **删掉**旧验收标准，**写新的** |

> [!info] 建议复习原书图表：第 71 页 - 图 3.13
> A failing acceptance criterion illustrates a difference between what the requirements ask for and what the application currently does.
> **核心结论**：**失败的验收标准 = "需求要的"与"应用现在做的"之间的差值**，它是**变更工作的精确起点**，而不是"测试坏了要修"。

**第 3 章 Summary（p72）**
- 理解项目的**底层业务目标**能让你发现**可以交付这些业务目标的 feature 和 story**。
- Feature 描述的是**帮助用户和利益相关者达成目标的功能**。
- Feature 可以拆成**更容易一次性构建和交付的 story**。
- **具体例子**是描述和讨论 feature 的有效方式。
- 用**半结构化的 Given-When-Then 记法**表达的例子，可以**以自动化验收标准的形式被自动化**。
- 验收标准**驱动低层实现工作**，帮你**只设计和编写真正需要的代码**。
- 你也可以在**单元测试**中使用 BDD 风格的 Given-When-Then 结构。
- 自动化验收标准还以**活文档**的形式**记录**所交付的 feature。
- 自动化验收标准与 BDD 风格单元测试让**维护变得容易得多**。

## 第二部分 What do I want? Defining requirements using BDD（p73）

> [!abstract] 第二部分主线
> Part 2 聚焦 **BDD 的第一个方面：如何用 BDD 发现和描述你需要构建的 feature**。写作对象是**整个团队**。
> - 第 4 章：BDD 在**高层需求**中的角色 —— 业务动机与价值、讨论 feature 的相对价值、决定**建什么、更重要的：不建什么**。这是 **building the right software 的核心**（p73）。
> - 第 5-6 章：团队如何**协作发现、描述、定义** feature；如何用**对话和具体例子**探索 feature 的范围与详细需求。
> - 第 7 章：把第 6 章讨论的例子**形式化**成清晰无歧义的形式 —— **可执行规格说明**。这也是协作过程：**用更严格的形式表达例子，有助于消除需求中的歧义和假设，并为自动化铺路**（p74）。

### 第 4 章 Speculate: From business goals to prioritized features（p75）

> [!tip] 本章定位
> 回答四个问题：**Speculate 阶段发生什么** / BDD 与 **business agility** / 如何描述**项目愿景与业务目标** / 如何用 **Impact Mapping** 与 **Pirate Canvases** 可视化假设并排定 feature 优先级。
> 本章引入贯穿全书剩余部分的示例客户：**Flying High Airlines（飞得高航空公司）**。

#### 4.1 The Speculate phase（p76）

- Speculate 阶段包含若干在不同时点进行的活动（图 4.1，p77）。最重要的两个是 **Strategic Planning（战略规划）** 和 **Product Backlog Refinement（产品待办列表精化）**。
- **Strategic Planning**：定义关键业务目标，识别可能帮助达成这些目标的**高层 feature**；这些高层 feature 构成团队（或团队们）的 **product backlog**。
- **Product Backlog Refinement**：这些高层 feature 在此被**精化和排优先级**，然后准备好被团队认领开工。

> [!info] 建议复习原书图表：第 77 页 - 图 4.1
> `Business opportunities / Challenges` →（Strategic Planning sessions，参与者 Business representative + Developer + Tester，即 "Three amigos"）→ `Product backlog, goals, capabilities, and features` →（Product backlog refinement）→ `Refined and prioritized features, possibly broken down into User Stories`。
> **核心结论**：Speculate 阶段帮助**团队乃至整个组织**识别并排定**最重要的交付物**的优先级。

##### BDD meets business agility（p76）

**Agile Business Consortium**（https://www.agilebusiness.org/）对 **business agility（业务敏捷性）** 的定义 —— 组织有能力：
1. **Adapt quickly to market changes** — internally and externally（快速适应市场变化 —— 内部和外部）
2. **Respond rapidly and flexibly to customer demands**（快速灵活地响应客户需求）
3. **Adapt and lead change in a productive and cost-effective way without compromising quality**（以高效且符合成本效益的方式适应并引领变化，同时**不牺牲质量**）
4. **Continuously be at a competitive advantage**（持续保持竞争优势）

> [!note] 核心结论（p76）
> Business agility 关乎**价值观、行为和能力的演进的采纳**。这些让企业和个人在面对**复杂性、不确定性和变化**时**更具适应性、创造性和韧性**。
> **BDD 实践是业务敏捷性的基石（a cornerstone of business agility），而利用业务敏捷性是从 BDD 采纳中获得最大价值的先决条件。**
> BDD 给团队提供在**战略层面和团队层面**协作所需的技术和工具；可执行规格说明与活文档帮助**更快、更准确地**就"交付中的 feature"提供反馈。
> **BDD 的核心是交付价值；写出很棒的可执行规格说明，如果它们不解决对业务有用的问题，毫无用处。**

##### 4.1.1 Strategic Planning in a BDD project（p77）

Strategic Planning = **把战略性业务机会或挑战，转化成一堆排好优先级的可交付 feature**。要点（p77）：
- 这些讨论产出的高层 feature 构成团队的 **product backlog**。
- **Strategic Planning 不只发生一次，而是在项目生命周期中反复发生。**
- 活动**同时涉及**高层管理人员、利益相关者，**以及**将要构建和交付这些 feature 的团队成员。
- 业务利益相关者在交付团队成员的支持下，**识别并阐明**最需要解决的业务问题和最值得探索的机会。
- 团队使用 **Pirate Canvases** 和 **Impact Mapping** 等协作实践来识别业务价值与机会、理解哪些 feature 可能交付这个价值、并**凸显假设与风险**。

##### 4.1.2 Strategic Planning is a continuous activity（p78）

| 问题 | 说明 |
|---|---|
| 传统做法 | 高层利益相关者和高管**花大量时间精力**就业务目标达成一致，并绘制**12 个月到 5 年**的详细长期计划 |
| 现实约束 | **超出约 3 个月的时间框架，很难做细致规划** |
| 为什么 | 第 1 章已述：**你很少能在项目开始时就完整或正确地理解需求**，需求和假设在项目生命周期中会变化 |
| 反模式 | 在项目初始阶段（此时你对其了解相对较少）就试图画出详细规格 —— 这只是**为后续返工埋伏笔** |
| 正确做法 | 努力**建立对项目背后业务上下文的深度理解**，以便**对变化做出恰当反应**，并**持续聚焦交付业务期望的价值** |
| Agile 组织的做法 | Strategic Planning 与需求发现是**持续进行的过程**，既发生在项目启动时，也在项目/产品生命周期中**定期进行** |
| 随项目推进 | 考察**市场条件的变化**、吸收**已发布 feature 的经验教训**、相应**调整优先级** |

**节奏（cadence）参考（p78）**

| 方法 | 节奏 |
|---|---|
| 一般经验 | 很多团队发现 **2-3 个月的周期**效果不错 |
| **SAFe** | 该节奏与 **PI（Program Increment）planning** 活动很好地对齐（https://www.scaledagileframework.com/program-increment） |
| **XSCALE**（https://xscalealliance.org） | 更频繁的节奏 |
| 一些团队 | **每周战略会议**，同时有团队代表和高级利益相关者参加 → 团队间协调与对齐更顺畅；**更小、更规律的会议**让**随新信息出现而调整和重新排优先级**更容易 |

##### 4.1.3 Strategic Planning involves both stakeholders and team members（p78）

| | 传统 | Agile |
|---|---|---|
| 参与者 | 高级利益相关者、高管、领域专家、资深架构师 | **仍然包括**高级利益相关者，**还加上**将要真正构建解决方案的团队成员 |
| 产出流转 | 需求写成功能规格，**下发给**开发团队，团队**几乎没有机会提供输入或反馈** | 协作式需求发现 |

> [!note] Agile organizations are learning organizations（p78，原文金句）
> **"The key to better business outcomes is not faster coding; it is faster learning."**（更好的业务成果的关键**不是更快的编码，而是更快的学习**。）
> 你需要**学得更快**，并且**对所学的反应更快**。**更小的反馈循环是敏捷性的命脉（lifeblood）**，无论是在团队层面还是组织层面。

**让团队成员参与的四点收益（p79）**
1. 团队建立对**业务愿景和目标的更深理解**；
2. 能对**所提想法的可行性**提供有价值的反馈；
3. 更深的理解让他们在**寻找达成目标的最佳方式上更有创造力**；
4. 让他们接触**真实世界的用户需求和关切**，是**减少误解和错误假设**的好方法（这些误解和假设会在项目后期造成问题）。

> [!warning] 常见疑虑与回应（p79）
> 让团队成员参与高层需求讨论**起初可能显得奇怪**。但作者合作过的最好的团队，都是**团队成员已建立起深厚、实用的领域知识**，以及**对他们将要面对的技术约束的理解**的团队。
> 开发者和测试者**起初**可能没有足够的业务领域知识来贡献很多 —— **但他们会学到**。

##### 4.1.4 Identifying hypotheses and assumptions rather than features（p79）

> [!note] 为什么叫 "Speculate"（p79，核心定义）
> 之所以把这个阶段叫 **Speculate**，是因为 **"speculate" 这个词提醒我们：任何新 feature 的价值都不是预先得到保证的**。
> 我们倾向于把需求看作**由业务刻在石头上的刚性指令**，几乎没有变更余地；我们倾向于**假设业务人员知道他们想要什么，且他们要求的确实就是他们需要的**。但**我们常常假设得太多**。
> **事实上，任何新 feature 都更像一次下注（a bet）** —— 我们**押上开发时间和精力，赌这个 feature 值得建**。

| 概念 | 说明 |
|---|---|
| **Hypothesis-Driven Development** | **Jeffery L. Taylor 于 2011 年**提出（https://www.drdobbs.com/architecture-and-design/hypothesis-driven-development/229000656）。今天是 **DevOps 和精益创业方法论**中的一个关键概念 |
| 核心观点 | 开发**不被视为一份要实现的功能清单**，而是**一系列用于验证或证伪关于项目问题域的假设的小实验** |
| 作用 | 这些实验帮助我们**渐进地、增量地**增加对问题域的理解 |

**Hypothesis 的流行模板（p80，必背）**
```text
We believe <some capability>
will result in <some outcome>.
We will know this to be true when <some measurable result is observed>.
```

**在线书店的例子（p80）**
> "We believe that if we show products related to a customer's previous purchases on the home page, we will increase engagement and sales. We will know this to be true when we see a **5% increase in sales of related products**."

| 要点 | 说明 |
|---|---|
| 假设为**被证明或证伪**而设计 | 所以要把它们与**成功标准或指标**关联 |
| 思维方式的改变 | 按假设思考鼓励我们**找出证明或证伪每个假设的最简单方式**（例：先实现一个"相关商品"功能的简单版本 —— 展示客户已购作者的其他书 —— 看客户反应） |
| 与 Validate 阶段形成闭环 | feature 部署后，在 **validate 阶段收集相应指标**，这些指标**反馈到下一个 Speculate 阶段**（图 4.2） |
| 建 feature 时就要想着目标 | 这帮你思考**验证产品所需的指标**。因为团队**已经理解并同意**假设目标（此处为"相关商品销售提升 5%"）**并识别了指标**（相关商品销售额），你就能**证明或证伪**初始假设，并**验证**新 feature 是否交付了预期结果 |
| 三种可能的后续决定（p81） | ① 继续开发和增强该 feature；② 用另一个实验调整方向；③ **完全放弃该 feature** |

> [!info] 建议复习原书图表：第 80 页 - 图 4.2
> `Business opportunities / Challenges` → Speculate → ... → `Potentially shippable product increment` → Validate（Users' customers）→ `Learning and feedback` → 回到 Speculate。
> **核心结论**：**Speculate 与 Validate 阶段构成反馈回路**，关于 feature 的**假设和假设**可以在 feature **交付之后**被验证。

#### 4.2 Describing business vision and goals（p81）

##### 贯穿全书的示例客户：Flying High Airlines（p81）

| 项 | 内容 |
|---|---|
| 公司 | **Flying High Airlines**，一家大型商业航空公司，经营**国际和国内**航班 |
| 压力 | 成本上升 + **来自低成本航空公司的竞争** |
| 举措 | 推出**新版 Frequent Flyer（常旅客）计划**，以**留住现有客户并吸引新客户** |
| 权益 | 飞行累积积分；**休息室使用权、更快的登机通道**等专属特权；积分可**轻松用于为自己或家人购买机票及其他商品** |
| 本项目 | 一个新的网站，Frequent Flyer 会员可以**实时查看当前状态、兑换积分、预订航班** |
| 现状痛点 ① | 现有系统**每月向会员寄送纸质账户对账单**，告知累积了多少积分 |
| 现状痛点 ② | **呼叫中心不堪重负** —— 会员只能通过**电话预订**才能享受会员特权并使用积分 |
| 管理层的期望 | 能**直接在线预订**而非电话预订，将鼓励会员**更频繁地与 Flying High 订票** |

##### 4.2.1 Vision, goals, capabilities, and features（p81）

**四层概念（图 4.3，p82，必背）**

| 层级 | 定义 | Flying High 示例 |
|---|---|---|
| **Vision（愿景）** | 最高层。**一段简短陈述，为项目提供高层的指导方向**。确保所有团队成员理解项目的**主要目的和假设** | "Build a loyal base of customers who actively prefer to fly with us"（建立一批**主动偏好与我们同飞**的忠诚客户群） |
| **Business goals（业务目标）** | **执行层概念**，通常涉及**增加收入、保护收入或降低成本**（"业务价值"就来自这里） | "Earn more ticket sales revenue through repeat business from Frequent Flyer members"（通过常旅客会员的重复消费赚取更多机票销售收入） |
| **Capabilities（能力）** | 让你的用户**有能力达成某个目标或完成某项任务**，**与实现无关** | "to be able to cumulate benefits when they fly with us"、"to be able to book flights and benefit from their member privileges while doing so" |
| **Features（功能）** | 你**实际构建**的东西，**交付价值的东西**。与 capability 不同，feature **通常代表可交付的软件功能片段** | "Earn points for each completed flight"、"Book flights online using Frequent Flyer points" |

> [!note] 如何识别 capability —— Liz Keogh 的经验法则（p82）
> **一个能力（capability）可以用 "to be able to"（能够……）来加前缀。**
> 例如：Frequent Flyer 会员需要"**能够**在我们这里飞行时累积权益"、"**能够**预订航班并在预订时享受会员特权"。
>
> **Capability 不隐含特定实现**，甚至**不一定需要用软件完成**（软件可能只是让它更高效）。例如"订机票的能力"可以**在线提供，也可以人工通过电话提供**。

| 层级间的进一步关系 | 说明 |
|---|---|
| Feature → User Story | 一个 feature **常常太大无法一次交付**，交付团队通常把它**切成更好管理的块**，我们称之为 **User Stories**。一个 User Story **交付 illustrating 该 feature 的例子中的一个子集** |
| User Story → Executable specifications | 你可以**把这些例子自动化成可执行规格说明**，以**加快反馈**并**受益于自动化回归测试** |
| Feature → Examples | 要加深对 feature 的理解，可以用**系统在不同情境下应该做什么的具体例子**；这些例子**说明 feature 的关键验收标准** |
| 时机 | **这不是前期做的**，而是在**即将开始做某个 feature 之前**，作为 **Illustrate 阶段**的一部分 |

> [!info] 建议复习原书图表：第 82 页 - 图 4.3
> 五层由上至下：`Vision → Business goals → Capabilities → Features → Acceptance criteria and examples → User Stories → Executable specifications`，左侧标注 Speculate / Illustrate 阶段，右侧三个提问："What do you want to achieve?" / "How does the business benefit?" / "How can we help users or stakeholders achieve these goals?" / "What software deliverables will give our users these capabilities?"。
> **核心结论**：**所有 feature，并最终所有代码，都应该能映射回业务目标和项目愿景**（"All features, and ultimately all code, should map back to business goals and the project vision"）。示例：`Loyal customers who prefer to fly with us` → `Increase ticket sales revenue through repeat business` → `Cumulate benefits when I fly often with Flying High airlines` → `Earn frequent flyer points for completed flights` → `Earning points for economy flights` → 例子"Economy flights in Europe earn 100 points / Business flights in Europe earn 200 points (e.g., a flight from Rome to Paris)"。

##### 4.2.2 What do you want to achieve? Start with a vision（p83）

**电钻比喻（p83，说明"不知道目标就没法做事"）**

| 情境 | 合适的选择 |
|---|---|
| 组装一张有很多螺丝的大床 | 一把**小型、便宜的充电式电钻**，甚至**充电式螺丝刀**就够了；更重的型号只会**笨重碍事** |
| 在车库砖墙上装新架子 | 需要**更大功率的冲击钻（hammer drill）**，外加**一套 masonry 钻头和螺丝锚栓** |
| 车库没有电源插座 | 钻头必须是**更贵的充电式** |

> [!note] 结论（p83-84）
> 要有效地把事情做成，你既需要清楚理解**你试图达成什么**，也需要清楚理解**你工作的最终目标或目的**。
> **研究表明：当成员共享一个可清晰识别的目标时，团队协作显著改善**（Mitkidis et al., "Collective-Goal Ascription Increases Cooperation in Humans," PLoS ONE, vol. 8, no. 5, May 2013）。
> 软件开发同样如此：**如果你要为客户面临的问题交付有效的解决方案，你需要理解底层的业务目标。**

##### 4.2.3 The vision statement（p84）

**定义与作用**：vision statement（愿景陈述）用**几句简洁而有说服力的短语**概述项目的**预期结果和目标**。它让团队理解**他们试图达成什么**，帮助他们**获得动力**并把精力**聚焦在产品的核心价值主张**上。它提供**一盏所有人都能看到的灯塔**，帮助团队**对齐方向**，集中精力构建**积极贡献于项目目标**的 feature。

> [!tip] TIP（原文提示框，p84）
> 愿景陈述应当 **simple, clear, and concise** —— **短到几分钟内就能读完并消化**。它还应当对**整个团队**都**非常熟悉**。
> 事实上，**在迭代进行当中**，当需求**快速而频繁地变化**时，团队**太容易被次要细节带偏**，而愿景陈述能**提醒他们项目的更宏大目标**。

| 好的愿景陈述 | 不好的愿景陈述 |
|---|---|
| 聚焦**项目的目标** | 详述**如何实现**这些目标 |
| 在**项目试图解决的问题的上下文**中呈现项目目标 | 详述**应用什么技术、项目交付应遵守什么时间框架、应运行在什么平台** |

> [!warning] 易错点：写在文档里 ≠ 共享的愿景（p84）
> 大多数传统项目**通常都有某种愿景**。高管们通常**至少在心里**知道他们期望从项目中获得什么业务价值，否则他们不会批准它。**但从其工作性质看，高管通常对"项目预期如何贡献于底线"有非常敏锐的理解**，尽管如此，**他们可能没有以"能轻松与开发团队分享"的方式阐明预期结果**。
> 大型组织通常要求某种**说明项目商业论证和范围的正式文档**，这类文档通常**包含某种愿景陈述**。但它们往往是**枯燥、僵化的文档**，为**遵循本地项目管理流程要求**而写，项目一签字就被**下放到项目管理办公室**。它们是**项目经理和 PMO 的领地**。**在很多情况下，这些文档从未到达开发团队** —— 这实际上**使它们作为 Agile 意义上的愿景陈述变得毫无用处**。
> **原文设问："Indeed, how can a shared vision be useful if not everyone can see it?"（如果并非所有人都能看到它，共享的愿景又怎么可能有用呢？）**

##### 4.2.4 Using vision statement templates（p84）

**Geoffrey A. Moore 的模板**（出自 *Crossing the Chasm: Marketing and Selling High-Tech Products to Mainstream Customers*, Harper Business, 2002）

```text
FOR <target customer>
WHO <needs something>
THE <product name> is a <product category>
THAT <key benefit, compelling reason to buy>
UNLIKE <primary competitive alternative>
OUR PRODUCT <statement of primary differentiation>
```

**Flying High 示例（p85，原样保留）**
```text
FOR travelers
WHO want to be rewarded for traveling with Flying High Airlines
THE Flying High Frequent Flyer program IS A loyalty program
THAT lets members easily and conveniently view and manage their accumulated
   points in real time, and spend their points for real purchases with
   unequaled ease.
UNLIKE other airline Frequent Flyer programs,
OUR PRODUCT lets members use their points easily for any sort of online or
   brick-and-mortar purchase.
```

> 这段短文总结了：**谁是你的目标受众**、**他们想要什么**、**你的产品如何给到他们**、**你的产品如何区别于竞争对手**。
> 当然**没有义务逐字遵循**这个（或任何）模板，但它确实**很好地概括了你的愿景陈述中应该考虑包含的东西**。

**写愿景陈述的实操方法（p85）**：把它想成**设计一份产品宣传单**。简而言之：你的产品做什么？它将如何使你的组织受益？你的目标受众是谁，他们为什么会买你的产品而不是竞争对手的？它的**三个或四个主要卖点**是什么？**与所有关键项目参与者（包括用户、利益相关者和开发团队）讨论这些问题**，然后用 Moore 的模板试着形成愿景陈述。**如果项目团队足够大，可以分成几个跨职能小组，比较结果，反复精炼直到大家达成一致。**

##### 4.2.5 How will it benefit the business? Identify the business goals（p85）

- **业务目标（business goal）** 简洁地定义**项目将如何使组织受益**，或**如何与组织的战略或使命对齐**。
- **所有项目都有业务目标**（否则管理层当初就不会批准）；但**并非所有项目都有清晰定义且可见的业务目标**。
- **目标定义清晰且沟通良好的项目，成功机会大得多。**（引用 Mitkidis et al., "Collective Goal Ascription"：团队对目标有清晰共识时**合作更好、工作更有效**。）

> [!warning] 最重要的判据（p86，必背）
> **如果软件在帮助业务达成其业务目标方面交付了，即使范围和实现与最初设想相差很大，业务也会认为它是成功的。**
> **但如果软件未能达成底层业务目标，那么即使它逐字满足了客户提供的需求，它也理应被视为失败。**
>
> 理解这些目标在**出现意外问题时尤其重要**：技术挑战让某个方案比最初想象的更难实现，或团队意识到他们**误解了需求、需要用不同方式做事**。**如果期望开发者对这类挑战做出恰当反应，他们需要对系统预期产生什么业务价值有扎实的理解。**

##### 4.2.6 Writing good business goals（p86）

**两种写法（p86-87）**

式 A：`Increase ticket sales by 5%.` —— 优点是**澄清了项目的 "why"**：你到底为什么要建这个软件？

式 B：`In order to ... as ... I want to ...`
```text
In order to increase ticket sales by 5% over the next year
As the Flying High Sales Manager
I want to encourage travelers to fly with Flying High rather than with a
rival company
```
> 这是许多项目团队用于故事卡的更传统 `As a ... I want ... so that ...` 形式的**变体**。这个形式**把目标放在最前（"In order to ..."）**，而传统的 User Story 格式把**利益相关者放在首要位置**。

> [!note] 为什么要把目标放前面（p87，重要）
> **把目标放在前面，就把重点放在了预期结果上**，而这个结果**对业务显然有价值**。
> 当**利益相关者放在前面**时，最后一段（"so that ..."）**往往被遮蔽**，你可能发现自己**先提出了高层 capability，然后才艰难地用一个扎实的业务目标去为它们辩护**。
> 这个格式**非常通用**，全书会在**不同抽象层次**上用它来描述需求。

**SMART 标准（p87，必背）** —— 一些业务管理者用 SMART 缩写。业务目标应当是：

| | 含义 | 本书的具体解释 |
|---|---|---|
| **S** — Specific | 具体的 | 首先，目标要明确告诉读者**你具体在试图做什么**（"encourage travelers to fly with Flying High"）。但它还应当描述**你为什么想这么做**，并概述**你通过这么做试图达成的业务收益**（"increase ticket sales"） |
| **M** — Measurable | 可度量的 | 可度量的目标让你**更清楚业务期望**，也帮你**在工作完成后判断是否已达成**。可以通过引入**数量和时间的概念**使其可度量（"Increase ticket sales by 5% over the next year"） |
| **A** — Achievable | 可达成的 | 量化目标会让你**更容易判断如何最好地处理这个问题，或者这个目标到底能不能达成**。**"6 个月内销售增长 200%" 与 "明年增长 5%" 是完全不同的命题。** |
| **R** — Relevant | 相关的 | **可能是一个好目标最重要的属性**。一个目标如果**在当前上下文中、在指定时间框架内将对组织做出积极贡献**，并且**与组织的整体战略对齐**，它就是相关的。**相关的目标 = 会对业务产生影响的目标** |
| **T** — Time-bound | 有时限的 | 知道时间框架（六个月）也让目标**更具体、更聚焦**。在所有这些情形中，**精确的数字有助于管理期望，并确保所有人都在同一页上** |

##### 4.2.7 Show me the money: Business goals and revenue（p87）

**Flying High 更完整的目标清单（p87-88，原样保留）**
- Increase ticket sales revenue by **5% over the next year** by encouraging travelers to fly with Flying High rather than with a rival company.
- Increase the customer base by **10% within a year** by building a positive image of the Frequent Flyer program.
- **Avoid losing existing customers** to the new rival Hot Shots Frequent Flyer program.
- **Reduce hotline costs** by enabling Frequent Flyer members to purchase flights with their points directly online, unlike the current program, where travelers need to call to make a booking.

> [!note] 商业组织的四类业务目标（p88，必背）
> 前面这些目标**似乎都归结为赚更多钱**，要么通过**增加收入**要么通过**降低成本**。**大多数商业组织的目标，按定义，最终都是财务性质的。**
> **几乎所有业务目标都可以归入以下四类之一：**
> 1. **Increasing revenue（增加收入）** —— 例："Increasing ticket sales revenue by 5%" 明确是通过卖更多票增加收入
> 2. **Reducing costs（降低成本）** —— 例："Reduce hotline costs" 明确是降本
> 3. **Protecting revenue（保护收入）** —— 例："Avoid losing existing customers"
> 4. **Avoiding future costs（避免未来成本）** —— 例：实现明年将生效的新合规立法所要求的某些报表。**该 feature 本身不增加任何直接业务价值，但它避免了未来罚款的成本**（"you're investing effort now in order to avoid fines for noncompliance in the future"）
>
> 第二个目标 "Increase the customer base by 10% within a year" 与第一个类似，尽管**与产生收入的联系稍显间接**。

**公共部门 / 非营利组织的目标（p88-89）**

> [!info] 案例：Transport for NSW（新南威尔士州交通局）
> 该政府机构最近实施了一个项目，为 **Google Maps 提供火车和公交的实时调度信息**（如同世界上许多大城市那样）。旅客可以用 Google Maps **查找两地之间的公共交通选项**，还能**查到下一班公交或火车预计何时到达**，这些基于来自公交和火车的**实时数据**。
> **这里没有利润动机**；目的是让公共交通乘客**更高效地使用公共交通网络**，并**减少乘客等待公共交通的时间**。动机可能是**提高客户满意度** —— 更满意的乘客更可能使用这项服务而非任何替代品。**次要目标**可能是**节省人们的时间**，让他们腾出时间做更有生产力的工作，进而**惠及当地经济**。
> **这个项目不会为该政府机构带来任何收入增长。**

**非营利组织的三类业务目标（p89）**
1. **Improving service（改善服务）** —— 替代了商业组织的"增加收入"
2. **Reducing costs（降低成本）**
3. **Avoiding future costs（避免未来成本）**

> 公共部门**不像**商业机构那样关心创造收入，而更关心**向公众提供有价值的服务**。这类组织通常还有**外部设定的预算**；该服务**对纳税人的钱如何花负责**，所以**成本在业务目标中扮演关键角色**。

##### 4.2.8 Popping the "why stack": Digging out the business goals（p89）

**深度共享理解带来三项能力（p89）**
1. **提出更广泛的可能实现方案**；
2. **写出业务人员能理解、能有共鸣的可执行规格说明**，从而实现更好的反馈和沟通；
3. **更有效地适应变化的环境** —— 如果某个方案效果不好或太贵，他们可以**尝试另一种仍能交付同样业务目标的方法**。

> 前提：**团队成员尽可能多地参与需求发现过程**，而不是**二手获取信息**。

**为什么不能照单全收用户需求（p90，两条理由）**

> [!warning] 大型组织的"巨型需求清单"文化（p90）
> 大型组织的利益相关者**常被训练成相信**：他们必须在项目开始时**提供一份所有需求的详细清单**。许多项目中，**需求一旦签字，变更控制流程就会阻碍**用户可能想做的任何修改、更正或补充。
> **一种劝阻性的变更控制流程，往往导致非常庞大的需求集，塞满了利益相关者能想到的一切**，其中**许多 feature 被包含进来仅仅是因为它们"某天可能派上用场"**。而**这种文化被许多组织继承至今，即便它们引入了敏捷实践。**

| 理由 | 说明 |
|---|---|
| **理由 1** | 产出这些需求的人（业务赞助人、最终用户等）**通常不精通**将用于交付解决方案的技术。他们请求的 feature 可能在**技术视角**（可能有更好的完成方式）、**可用性视角**（他们不是 UX 专家）、**财务视角**（你可能可以用不同方法更快更便宜地完成）上都**不是最优的**。**开发团队有职业责任为给定问题提出最合适的解决方案。但如果业务目标没有被清晰表达和理解，你就很难提出可能更合适的方案。** |
| **理由 2（原文说"可能比第一条更重要"）** | **如果你不知道为什么需要以某种特定方式交付一个 feature，当变化发生时你就无法知道这个 feature 是否还有用、是否还相关。** 任何软件项目都是**持续学习的实践**。事情必然会变化，包括假设，甚至团队对"某个 feature 可能如何使业务受益"的理解。**一个以详细技术解决方案形式表达的需求，是嵌入在一张由假设和先入之见构成的织物中的**。你可以肯定**其中一些假设会被证明是错误的，或者会中途改变**，但**很难预测哪些会是错的**。当变化真的发生时，你需要**能够重新评估你正在构建的 feature 的相关性** —— 但**如果你不知道业务为什么想要一个 feature，这会困难得多**。 |

**"Popping the why stack" 的做法（p90）**：反复问 **"why"** 直到得到一个可行的业务目标。**经验法则：五个 why 式的问题通常足以识别底层的业务价值**（图 4.4）。

**完整对话示例：Sam（销售经理）与 Bianca（BA）（p90-92）**

| 轮 | Sam / Bianca | 内容 |
|---|---|---|
| 0 | Sam 的请求 | "We need to integrate our Frequent Flyer with an affiliate program with major credit card vendors." |
| 1 | Bianca | "Can you walk me through this feature? Why is this something our users or stakeholders would value?" |
| 1 | Sam | 我们和信用卡公司做了笔交易，向会员推出**特别版 Flying High 信用卡**，他们消费时赚积分。我们只需要确保积分能记入他们的账户。 |
| 2 | Bianca | "Can you spell out for me how this will benefit our users or stakeholders?"（价值从哪来她还不满意） |
| 2 | Sam | 会员会喜欢他们**不只飞行时、购物时也能获得权益**。 |
| 3 | Bianca | "So... we want to increase the number of Frequent Flyer members by giving them rewards and privileges, and this will hopefully increase the sale of tickets?" |
| 3 | Sam | **"Not exactly（不完全是）。我们把常旅客积分批量卖给发卡的银行。银行希望人们用他们的卡消费，这样他们能从销售额中赚取佣金。持卡人还获得其他权益，比如额外的托运行李，这个我们也向银行收费。"** |
| 4 | Bianca | "Gotcha. So the main business benefit here is from the **sale of Frequent Flyer points**, not from ticket sales. And how will this feature help us realize the business benefit?" |
| 5 | Sam | 我们已和银行伙伴谈好交易，但**在我们的软件系统与他们的系统集成之前，我们实际上无法发卡或销售任何常旅客积分**。 |

> [!note] 结论（p92）
> 通过问这些问题，Bianca 现在**清晰地映射回了一个可度量的业务目标**：**通过向银行出售常旅客积分和其他会员权益来创收**，银行再把这些权益传递给他们的客户。
> **"Popping the why stack" 是一个强大的分析工具，BDD 团队经常用它来更好地理解一个新的 feature 请求。发现并结晶化用户所要求 feature 背后的价值主张，不仅帮你理解他们为什么要这些 feature，还让你处于能够评估它们相对价值、并随环境变化调整它们的位置。**

> [!info] 建议复习原书图表：第 91 页 - 图 4.4
> 五连问示例："I want a Twitter account!" → "How come?" → "So I can talk to Frequent Flyer members online." → "And why would you want to do that?" → "So that I can get them talking about the new Frequent Flyer program!" → "To what end?" → "So that other people will hear them, of course!" → "And how will that help us?" → "They will get excited and want to join the new Frequent Flyer program too!" → "And?" → "These new members will buy tickets with us." → "Okay, got it! So it's about selling more tickets!"
> **核心结论**：**始终重要的是理解你为什么要承接一个项目**（"It's always important to understand why you're undertaking a project"）；表面的"我要一个 Twitter 账号"经过 5 层 why 才落到真正的业务目标"卖更多票"。

> [!note] 客观驱动管理（Objective-driven management，p89，Patton 名言）
> **"Don't tell people how to do things, tell them what to do and let them surprise you with their results."** —— George S. Patton
> 背景：Patton 在新闻发布会上被问如何能从下属那里得到如此出色的能力和忠诚投入。他答："**我从不告诉人们怎么做事情。我告诉他们做什么，但不说怎么做。如果你给人责任，他们会用他们的独创性和可靠性让你惊喜。**"

#### 4.3 Impact Mapping（p92）

- **出处**：Impact Mapping 是 **Gojko Adzic** 的创意，同名著作 *Impact Mapping*（Provoking Thoughts, 2012）。网站：http://impactmapping.org
- **特点**：Impact maps 是**可视化的、直观的**、**画起来快**、**业务和技术人员都能参与**。
- **作用**：帮助绘制**项目背后的业务目标、将受项目影响的 actors、以及将使项目交付预期结果的 feature** 之间的关系图；并且**记录这些目标、凸显其底层的任何假设**。
- **用法**：既是**启动初始需求分析过程**的好方式，也能**获得"你试图达成什么"的高层视图**；还能**随项目推进定义或调整里程碑**。

> [!warning] 关键差异（p92）
> 与**传统需求分析方法**（团队被呈现一份**预先建立好的 feature 或 User Story 清单**让他们去构建）不同，**Impact Mapping 从识别业务目标和需要解决的问题开始**。
> **比地图本身更有趣的是我们如何创建它。** Impact Map 是一张**在利益相关者与开发团队成员之间的对话（或一系列对话）中构建的思维导图**。

**Impact Mapping 的五个问题（p93，必背）**

| 维度 | 问题 |
|---|---|
| **Pain point** | Why are we doing this? What business problem are we solving, and **how can we measure it**? |
| **Goal** | What are we going to do about it? What do we aim to improve, and **by how much**? |
| **Actor** | Who are the key people who interact with our system, and **whose behavior could help or hinder our goals**? |
| **Impact** | How can we help, encourage, or empower these actors to help us achieve our goals? **What changes in behavior do we want to see**? |
| **Deliverables** | What application features might support these changes in behavior? **What can we do as a delivery team to help achieve the impact we are looking for**? |

> [!note] 脚注（p93）：Impact Mapping **惯例上是从业务目标开始的**。Daniel Schrader 在其博客 "Impact Mapping for Business Outcomes"（2017-11-17, https://elabor8.com.au/impact-mapping-for-business-outcomes）中提出**从 pain point 开始**，以帮助识别业务目标和相关指标。**本书采用了这个变体。**

##### 4.3.1 Identify the pain point（p93）

- 第一个问题：**你到底为什么要建这个软件？你在解决什么问题？以及同样重要的：你怎么知道你是否带来了改变？**
- 理解我们想解决的 pain point 有助于**给下一步描述的业务目标提供上下文和背景**。
- **本例（p94）**：航空公司的 pain point 可能是**与竞争航空公司相比客户留存率低**。我们想通过**鼓励旅客再次与我们同飞**来提升销售。**一个好的指标**可能是**与往年同期相比的机票销售总量**。

##### 4.3.2 Define the business goal（p94）

- 业务目标描述**我们打算如何处理 pain point**：我们在试图达成什么？我们认为它会改善多少？
- **每张 Impact Map 都以单一业务目标开始。**
- **本例**：`"Increase ticket sales revenue by 5% over the next year by encouraging travelers to fly with Flying High rather than with a rival company."` —— 这将是你 Impact Map 的**第一个节点**（图 4.6）。

##### 4.3.3 Who will benefit? Defining the actors（p94）

**要问的问题（p94）**：谁是与我们的应用交互的 actors？谁是受项目影响的利益相关者？谁会从结果中受益？如果你在卖东西，谁是你的客户？**谁会处于能够引发或影响你试图达成的结果的位置？谁会阻止你的项目成功？**

| 要点 | 说明 |
|---|---|
| 组织由人组成 | 所有项目最终都以某种方式使组织受益，但**组织是由人组成的**，**将是这些组织内部的人（或与这个组织互动的人）受到项目结果的影响**。这些人就是**利益相关者或 actors** |
| 负面影响要被识别 | 注意：**即使项目整体效果对组织是有益的，项目对个人的影响可能是负面的**。例：在抵押贷款申请流程中增加额外步骤，**对销售抵押贷款的银行职员和申请房屋贷款的客户**都可能被视为**繁琐和恼人**。但**降低坏账风险的净效果**对银行整体而言可能被认为**足够有益，足以压过这些缺点**。**重要的是意识到这些负面影响，并尽可能把它们最小化。** |

**三类利益相关者（p95）**

| 类别 | 说明 | 本例 |
|---|---|---|
| **未来用户** | 最显然的例子；他们的**日常工作将受你的项目影响**，或好或坏 | 当前和未来的 Frequent Flyer 会员；**还有呼叫中心员工** —— 他们必须回答会员关于新计划的问题、能查看客户当前状态和里程，还需要执行网站不支持的更复杂任务（如**在家庭成员之间转移里程、手工补记已获里程**） |
| **不直接使用应用、但直接受项目结果影响或对其感兴趣的人** | 例：**Bill，Flying High 销售总监**，对机票销售负责。**5% 的机票销售收入增长**会帮他达成"提高销售收入"的自身目标。此外**他的预算在支付新网站**，所以**理解并量化这个业务目标给了 Bill 一个用 ROI 论证项目成本的方式** —— 他能看出项目**可能带来多少增量收入**，从而**更清楚他愿意花多少钱**去换取这些增量收益 |
| **不直接受项目影响，但想在项目如何实现上有发言权，且若不满意可能有权力阻止项目的人** | 例：**监管者（regulators）**、**安全领域的工作者**、**系统管理员** | — |

> [!warning] 易错点：用户目标 ≠ 业务目标（p95，关键）
> **未来用户可能并不总是对业务目标直接感兴趣。一个 Frequent Flyer 会员没有任何特别的理由希望看到 Flying High 机票销售增长。**
> **有时用户想要和要求的东西，与原始业务目标关系很小甚至没有关系。**
> 当你思考需要交付哪些 feature 来达成业务目标时，**你需要从"如何鼓励这些利益相关者以帮助你达成目标的方式行事"的角度思考**（图 4.7）。
> 例：你想提供的是**鼓励用户在 Flying High 而非竞争对手处订票的 feature**，从而增加机票销售收入。

> [!info] 建议复习原书图表：第 95 页 - 图 4.7
> 漫画：开发者把"飞行模拟器"放到新 Frequent Flyer 网站上，说"这样会员不出家门就能攒里程！"；另一人问"我不记得需求里有这个啊"；回答"没事，挺酷的。我们知道用户喜欢什么。"
> **核心结论**：**任何新 feature 的最终目的是为组织交付价值。如果它没以某种方式做到这一点，它大概就是浪费**（"The ultimate purpose of any new feature is to deliver value to the organization. If it's not doing this in some way, it is probably waste"）。

> [!note] 最有效的识别方式（p96）
> **各利益相关者在达成业务目标和交付业务价值中的实际角色，经常被忽视。如果用户没有以预期的方式使用应用，软件可能不会实现你期望的收益。**
> 换个角度看：**识别最可能支持业务目标、提供真实价值的 feature 的一个非常有效的方式，是从"改变利益相关者行为"的角度思考。你如何鼓励用户以支持业务目标的方式行事？**

**本例的三个 actor（p96，图 4.8）**：**first-time travelers**、**existing Frequent Flyer members**、**call center staff**。

##### 4.3.4 How should their behavior change? Defining the impacts（p96）

**要问的问题（p96）**：利益相关者和用户**如何**贡献于达成业务目标？他们的**行为或活动如何改变**以更好地满足我们的业务目标并处理 pain points？例如：如果他们是用户，**你如何让他们更容易完成工作**？如果他们是客户，**我们如何鼓励他们偏好我们的产品而非竞争对手的**？或者，**他们或他们的行为可能如何阻止或妨碍这些目标达成并导致项目失败**？

> [!note] 要点（p96）
> 这里你在思考**你想对用户行为产生的影响（the impact you want to have on user behavior）**。你在考虑**系统如何让利益相关者更容易贡献于业务目标**，或者**你如何能影响他们的行为并从其他方面鼓励他们这样做**。
> **你是从利益相关者的视角来表达事物的**，这强调了**你在试图编写会改变人们做事方式的软件，最好是以对业务有利的方式**。

**本例的 impacts（p96-97，图 4.9）**

| Actor | Impact |
|---|---|
| **Existing frequent flyers** | **Buy more tickets** |
| **Existing frequent flyers**（另一路径） | **Feel good about flying with Flying High** |
| **First-time travelers** | **Sign up while still onboard**（还在机上时就注册） |
| **Call center staff** | **Spend less time on phone calls** |

对应的具体思路（p97）：
- 可以通过**鼓励现有会员多买票**、或**让新客户加入计划以便他们可能再次与我们同飞**来增加机票销售收入；
- **首次飞行者**可能被鼓励**还在机上时就注册** Frequent Flyer 计划；
- 对新老会员，可以通过**让他们觉得选择 Flying High 是正确的事**来提高他们与我们同飞的可能性；
- **电话销售耗时且昂贵**。**减少电话售票所需时间**也能通过**减少所需呼叫中心员工数**来贡献于增加销售收入。

##### 4.3.5 What should we do about it? Defining the deliverables（p97）

**要问的问题（p97）**：你的应用**能做什么**来支撑你在前三个阶段列出的 impacts？**有没有不用软件就能达成这些结果的其他方式**？在构建应用的上下文中，"what" 对应**高层交付物**。我们想让用户**有能力做他们以前不能做的事**，或**更容易地做他们能做的事**。

> [!warning] 关键提醒
> 这些能力**常常（但不总是）映射到软件 feature**。根据项目规模，它们可能对应 **epics 或高层 feature，甚至整个项目群举措**。
> **Deliverables 也可以代表非软件的举措或活动。** 例：**鼓励首次飞行者注册 Frequent Flyer 计划的一种方式，可能是"对他们刚完成的这趟航班提供双倍积分，条件是他们在 24 小时内注册"。**

**本例的 deliverables（p97-98，图 4.10）**

| Actor | Impact | Deliverable |
|---|---|---|
| Existing frequent flyers | Buy more tickets | **Purchase flights with Frequent Flyer points**、**Purchase upgrades with Frequent Flyer points**、**Purchase other goods with Frequent Flyer points** |
| Existing frequent flyers | Feel good about flying with Flying High | **"Plant a tree for every 1,000 miles" initiative**、**Carbon offset included in every flight** |
| First-time travelers | Sign up while still onboard | **Bonus points for post-flight sign-ups** |
| Existing frequent flyers | Encourage friends and family to join | **Social media integration** |
| Call center staff | Spend less time on phone calls | **Purchase tickets online with Frequent Flyer points** |

**凸显假设与定义指标（p98，重要）**
> Impact mapping 帮你**可视化 feature 和交付物如何贡献于一个业务目标**，也帮你**凸显你可能正在做的任何假设**。
> 例：你在这里**假设**社交媒体集成**足以让** Frequent Flyer 会员**自豪地发布他们所有的行程**。
> **Impact Mapping 鼓励你不仅勾勒出这些关系和假设，还要定义指标**，以便**在 feature 上线时**用来**检验你的假设是否正确**。此处你可能**跟踪由 Frequent Flyer 会员生成的 Facebook 和 Twitter 帖子数量**，以了解你的新社交媒体集成策略**到底有多有效**。

> [!warning] 易错点：Impact Map 不是计划（p98）
> **Impact Maps 不是计划（not plans）；它们是迭代的、活的文档**，帮你**可视化能力（capabilities）与业务目标之间的假设和关系**。
> **每当你向生产环境交付了什么东西，你应该能够验证某些假设，也可能证明另一些是错的。基于这些反馈，你将能够相应地更新你的 Impact Map 和你的短期计划**（图 4.10）。

##### 4.3.6 Reverse Impact Mapping（p98）

**适用场景（p98-99）**：你已经有一组**被提议的 feature** —— Agile 项目中的 product backlog、一组 use case、或甚至传统需求规格文档中的一组高层需求。而且这些被请求的 feature **来自不同的利益相关者，每个人都确信"他们的" feature 应该先做**。

**做法（p99，作者称其有效）**：
1. **把利益相关者聚到一起**；
2. **把被请求的 feature 放到白板上**；
3. **识别它们将使谁受益、如何受益**，**反向推导回底层业务目标**；
4. 最终你会得到**一张展示若干目标的图**，并**相对清晰地展示哪些 feature 映射到哪些目标**。

> [!note] 收益（p99）
> 这种**对所有目标及支撑 feature 的可视化呈现**，是讨论**每个目标、每个 feature 的相对价值**的**极好起点**，并让**更客观地排定不同 feature 的优先级**变得容易得多。

#### 4.4 Pirate Canvases（p99）

- **来源**：Pirate Canvases 由 **Peter Merel** 创建。它**结合**了 **Impact Mapping** 的元素、来自创业与营销世界的 **pirate metrics**，以及 **Goldratt 的约束理论（Theory of Constraints, North River Press, 1999）**。
- **视角**：采取**广度优先（breadth-first）**的产品设计方法。
- **Ecosystem Thinking（生态系统思维，Peter Merel 用语）**：不仅讨论**立即显而易见的交付物**，还讨论**更广泛的产品与服务生态系统**。它考虑**我们如何能激励生态系统中的各种 actor，以互利的方式行事** —— **不只对我们自己有利，也对他们有利**。这能带来**令人惊讶地富有成果的讨论，揭示此前未被认识但紧迫的优先级，乃至全新的业务机会**。

##### 4.4.1 Pirate Metrics（p99）

**出处（p99）**：**2007 年**，天使投资人 **Dave McClure** 识别出企业（尤其是创业公司）要成功需要聚焦的五个关键指标：**Acquisition、Activation、Retention、Referral、Return** —— 缩写 **AARRR**（图 4.11）。

| 指标 | 定义 | 要点 |
|---|---|---|
| **Acquisition（获取）** | **我们如何把 actors 拉进我们的产品与服务生态系统** | 通常涉及**为潜在用户提供一些小但真实的、他们可以免费使用的好处**，以首先吸引他们使用我们的服务 |
| **Activation（激活）** | **让 actors 与我们的产品或服务产生互动** | 人们**看到了使用你系统的价值**。可能是让他们**试用样品、开始免费试用、观看视频或注册时事通讯**。**当我们在看更广阔的生态系统而非简单的销售漏斗时，activation 是诱导用户表明身份，以便我们有可能为他们的行为向某人（用户自己或某个其他 actor）收费** |
| **Retention（留存）** | **我们如何让人们与我们建立关系** | 如何让用户**回来更多**？如何让他们**留在我们的生态系统里**？例：网站的访客中有多少是**回访者**？他们**多久**回访一次？ |
| **Referral（推荐）** | **我们如何鼓励人们把其他人介绍给我们** | 这是另一种重要的、**可能病毒式**的推动增长的方式。用户**推荐我们的服务给他人吗**？**我们如何激励他们这么做**？可以是**正面评价或评论**，也可以是更刻意的 **refer-a-friend 计划** |
| **Return（回报）** | **我们如何让人们给我们带来实实在在的收益** | 每个用户**为组织产生多少价值**？他们对组织目标**贡献多少**？我们可能在销售组织里衡量**收入**，或在合规/监管的政府部门衡量**风险降低**，甚至在变革举措中衡量**学习** |

> [!warning] 关键提醒（p100）
> **但用户通常不是我们生态系统中唯一的 actor。** 一家咖啡馆需要抓住咖啡爱好者的兴趣，但也需要**与咖啡供应商和咖啡师建立可持续的关系**。一家银行需要考虑客户，但也要考虑**投资者、金融服务提供商（银行可能供应其产品）、会计软件提供商、监管者**等等。
>
> **要有效，Pirate Metrics 应当对应我们可以度量的、对我们的特定领域有意义的、具体的数值。** 通常我们能识别**少量的关键数字**用来跟踪每个指标。**理解这些数字是什么，能帮我们知道我们需要做什么才能产生影响。**

**Flying High Frequent Flyer 计划的 AARRR 指标（p100-101）**

| 指标 | 度量方式 |
|---|---|
| **Acquisition** | **访问我们 Frequent Flyer 网站的访客数量** |
| **Activation** | **注册 Frequent Flyer 卡的用户数量** |
| **Retention** | 注册了 Frequent Flyer 计划**并回来查看最新特惠的用户数量** |
| **Referral** | **社交媒体上的点赞或分享数量**，或**旅游网站上的正面评价数量** |
| **Return** | **来自 Frequent Flyer 会员的机票销售**，或**对整体机票销售的影响** |

> [!note] 每个指标都是一个约束/瓶颈（p101，核心结论）
> **每个指标都度量了通往业务增长道路上的一个约束（constraint）或瓶颈（bottleneck）。**
> **跟踪所有这些指标很重要，这样你才能知道下一个需要解决的最重要的问题在哪里。**
>
> | 诊断 | 瓶颈 | 正确的应对 | 错误的应对 |
> |---|---|---|---|
> | 用户**找不到** Frequent Flyer 网站 | **Acquisition 瓶颈** | 发起**广泛的营销活动**提升客户对 Frequent Flyer 品牌的认知 | — |
> | 用户**看不到产品价值**、在站点停留时间很短 | **Activation 瓶颈** | 解决价值感知问题 | **在营销上花更多钱会是浪费** |
> | 用户**花时间在站点上甚至注册了卡，但很少回访** | **Retention 问题** | 解决留存 | — |
>
> **虽然所有这些指标都有意思，但一般而言我们应当尝试一次只聚焦优化其中一个。**

##### 4.4.2 From Pirate Metrics to Pirate Canvases（p101）

- Pirate Canvas **在 Pirate Metrics 概念上构建和扩展**。它不只在**已有产品或销售漏斗的上下文**中看这些指标，还把它们作为**讨论生态系统增长的约束**的方式。
- **对已有产品和服务**：帮我们**结构化"如何消除瓶颈、改善结果"的对话**。
- **对新机会**：我们也可以用这些指标**发现机会领域** —— 我们可能**构建或集成新产品与服务，填补此前未知的市场空白**。
- **Pirate Canvas 是凸显我们对潜在新产品或服务的市场影响的假设的极好方式**，而这又帮助我们讨论**如何检验这些假设、以及我们应该先做哪些**。

##### 4.4.3 Discovering what sucks（p101）

| 对比项 | Impact Mapping | Pirate Canvas |
|---|---|---|
| 起点 | pain point | **同样是 pain point** |
| 焦点 | 聚焦一个**特定的发布目标** | 采取**广度优先**方式识别**最重要的、值得去做的一系列目标**，帮助我们从**多个不同领域**发现并排定发布目标的优先级 |
| 提问方式 | — | **Peter Merel 不谈 pain point，他喜欢问："What sucks?"（什么烂透了？）** |

**案例：Flying High 想扩大商务旅行市场份额（p101-102）**

| 要素 | 内容 |
|---|---|
| 现状 | Flying High 管理层注意到，他们在**利润丰厚的商务旅行市场的份额**不如他们希望的那么大，想看看如何能从该市场**增加收入份额** |
| 挑战 | 要打入这个竞争激烈的市场，他们需要提供**让 Flying High 区别于其他航空公司**的东西 —— **不只是给商务旅客提供香槟和坚果**，他们想要提供**新东西**。问题是：是什么？ |
| 起点问题 | Carrie（Agile 教练）**不从"商务旅客与 Flying High 同飞有什么烂透了"开始**，而更喜欢从**更一般的问题**开始：**"What sucks about business travel?"（商务旅行本身有什么烂透了？）** |
| 为什么更一般 | **更宽泛的问题导向更宽泛的思考和更具创新性的想法**；它们帮助团队**考虑他们可能带来什么独特的解决方案** |

**工作坊做法（p102）**：从**五个 Pirate Metrics** 出发讨论。Pirate Canvases **通常超越单个 feature 甚至单个应用**，考虑**公司所处的更广阔生态系统**。参与者被鼓励**在其产品和服务所处的整个生态系统中思考问题和机会**。工作坊中，参与者**逐个讨论这些指标，把每个领域中"发臭的（stink）"东西冲出来，并使用前面见过的 five why's 技术找到问题的根本原因**。

**逐列走查（p102-105，完整保留）**

**① Acquisition（p102-103，图 4.13）**

| 人 | 话 |
|---|---|
| Carrie | "记住，Acquisition 是关于把商务旅客带进我们的生态系统，那么**获取商务旅客有什么烂透了？**" |
| Sam（销售） | "首先，**对我们的商务产品根本没那么大兴趣**。根据我们的分析，**我们站点上的预订咨询中只有 5% 来自商务用户**。商务用户就是不来我们的站点。" |
| Carrie | "**你认为这是为什么？**" |
| Mark（市场） | "**他们没有特别的理由来我们的站点。我们更以面向旅游目的地的低成本航空公司著称。**" |
| Sam | "**商务旅客其实根本不想去任何旅行网站。说到头，他们甚至不想旅行。对大多数商务旅客来说，旅行时间被认为是浪费。**" |
| Carrie | "**如果他们不想旅行，他们想要什么？**" |
| Sam | "**他们想做成生意（do deals）。他们真正想要的是更多的时间和机会去做生意。**" |
| Carrie | "**Aha! 所以这里烂透了的地方是：商务旅客不能在他们的航班上做生意？**" |
| Sam | "**Exactly.**" |
| Mark（关于指标） | "**最简单的指标是衡量来自商务旅客的访问数量。我们可以从网站分析里拿到这个数据。**" |

**② Activation（p103-104，图 4.14）**

| 人 | 话 |
|---|---|
| Carrie | "**activation 对我们在这个上下文里意味着什么？记住，这是客户产生 'aha' 时刻、看到我们服务价值的地方。**" |
| Mark | "如果 acquisition 是吸引**想要更多生意机会的商务飞行者**，那么 activation 一定是**让他们想与我们同飞，以便利用新的生意机会，无论它们是什么**。" |
| Sam | "在我们这里，这可能对应**我们的商务旅客正在进行的、有产出的商务对话的数量**。" |
| Carrie | "**那 acquisition 有什么烂透了？**"（原文此处为 Carrie 口误/笔误，上下文应为 activation —— **标注为原文前后不一致**） |
| Mark | "**目前在航班上很难做生意。假设我们搞定了 Activation 阶段，旅客可能知道机上还有谁，但除了跟邻座说话，跟任何人交谈都不切实际，更别说做销售推销了。**" |

**③ Retention（p104）**

| 人 | 话 |
|---|---|
| Carrie | "Retention 是从已获取的客户那里**获得重复业务**。我们可以通过**跟踪商务飞行者的重复预订数量**轻松衡量。但**什么会阻止我们的商务旅客回来更多？**" |
| Sam | "**做成一笔生意通常不止一次对话。而且面对面总是比邮件或电话好。**如果我不能轻松地与机上交谈过的人**重新建立联系**，那会**严重限制这些机上机会的价值**。" |
| Carrie 总结 | "**所以问题是：我们的商务旅客不能利用他们的航班去撬动和维持他们的业务关系。**" |

**④ Referral（p104）**

| 人 | 话 |
|---|---|
| Carrie | "**referral 是我们的客户替我们做营销工作、鼓励其他人加入我们生态系统的方式**" |
| Mark | "**按现状，商务旅客根本没有办法做这件事。他们没有动机去邀请他们的商务联系人与我们同飞。**" |

**⑤ Return（p104-105）**

| 人 | 话 |
|---|---|
| Carrie | "最后一个指标是 return。我们可以**直接衡量来自商务飞行者的销售收入**。或者我们可以想得更宽一些。**如果我们能想办法帮助我们的生态系统成长，并从那种成长中受益呢？**" |
| Mike | "**有很多小公司和创业公司，如果不能派员工去参加活动或拜访客户，可能会错失机会，但它们的差旅预算有限。也许我们可以搞某种创业加速器概念 —— 创业公司用股权换取免费或折扣的商务机票。我们既能给它们成长所需的出行能力，又能让它们登上与其他旅客同飞的航班，那些旅客可能正是它们想做生意的对象。**" |
| Carrie | "好的，我们把这条记为 **'No way to benefit from the deals flyers make'（无法从飞行者做成的交易中获益）**，看看你的创业点子会把我们带到哪里。我们可以通过**跟踪我们获得的股权的市场价值**来衡量这一点。" |

> [!info] 建议复习原书图表：第 105 页 - 图 4.15
> 上半部分 `What sucks? (and why)` + `Metrics`：Acquisition 列（Few business visitors to our site / Site visits from business users）、Activation 列（Travelers can't do business while flying / Business travelers don't get the opportunity to talk to potential customers or partners / Productive conversations）、Retention 列（Business travelers don't come back / Business travelers can't reconnect with travelers on subsequent flights / Repeat bookings from business users）、Referral 列（No incentive for business travelers to encourage others to fly with us / Number of bookings by referred business flyers）、Return 列（No way to benefit from the deals flyers make / Acquired startup equity），顶部贯穿 `Business travelers can't do business when they fly`。
> **核心结论**：Pirate Canvas 的上半部分**按 Pirate Metric 分组识别关键瓶颈与障碍**，每个"什么烂透了"下面都要配**一个可度量的 dial（指标）**。

##### 4.4.4 Building the Epic Landscape（p105）

- **Pirate Canvas 不只旨在凸显问题。更重要的是，它帮助团队就"他们想产生的影响"以及"为产生这种影响需要交付哪些高层交付物"进行更有效的对话。**
- **这些高层交付物通常被称为 Epics**，我们把这种**广度优先的、我们想要交付的 epics 的愿景称为 Epic Landscape** —— 一幅**在我们要解决的业务问题的上下文中，我们需要交付的能力的广阔图景**。

**第一步：为每个指标找到行动计划（p106）**
- 团队**把 pain points 和 metrics 转化成切实的、可度量的目标**；
- 然后从这些目标出发，**采用与 Impact Mapping 类似的方法识别 actors、impacts 和 deliverables**；
- **这些 deliverables 又成为 Epic Landscape 中的 epics**。

> [!warning] 与 Impact Mapping 的关键差异（p106）
> Impact Mapping 可以为任何给定目标产出**大量的 capabilities 和 deliverables**。**Pirate Canvases 做法稍有不同。Pirate Canvas 是广度优先的方法，一片由 impacts 和 deliverables 构成的"森林"会让我们更难聚焦在高影响的交付物上。**
> 所以：**虽然我们可能发现许多潜在的 impacts 和 deliverables，我们要逐一讨论它们，只保留最有价值的那些。**

**示例：Acquisition 列（p106-107）**

| 人 | 话 |
|---|---|
| Carrie | "**让我们把 acquisition 的 pain point 变成一个目标。我们没从商务客户那里得到足够兴趣，我们想修好它。我们需要多少站点访问增长？你怎么知道你的修复有效？**" |
| Sam | "**我们目前访客很少，所以我们需要至少把来自商务旅客的访问翻三倍（triple）才能带来改变。**" |
| Carrie 记录 | **Why — Increase site visits from business travelers by 300%**；**Who — Business travelers** |
| Carrie | "**我们需要采取什么行动来鼓励商务旅客用我们的站点预订商务行程？**" |
| Mark | "我知道！**我们需要一场大型的 'fly business with us' 营销活动。**" |
| Carrie（打断） | "**先别管 what。他们的行为应该如何改变？在担心我们该做什么来促使其发生之前，我们需要先把那个钉死。**" |
| Mark | "**我们希望他们的行为变成：他们来我们的站点是为了在商务航班上寻找生意机会。**" |
| Carrie | "**那我们怎么能做到？**" |
| Sam | "**我们真的需要给他们一个来我们站点的理由。免费给他们一些对他们有价值的小东西。**" |
| Mark | "**如果我们能帮他们让行程更有产出呢？比如，假设我们建立一个商务旅客的在线社区，让他们能知道哪些航班上有潜在客户或合作伙伴同机？**" |

**挑战假设（p107，关键片段）**

| 人 | 话 |
|---|---|
| Dave（开发者） | "**你在 how 上做了一个相当大的假设。我们怎么知道商务旅客真的想做这种事？**" |
| Sam | "**我们可以用一个针对部分商务联系人的调查轻松检验这个概念。不过再想想，那不是风险最大的假设。这个 why 感觉像个 vanity metric（虚荣指标）。站点访问真的是衡量 acquisition 的最佳方式吗？衡量加入商务飞行者社区的人数不是更准确吗？**" |
| Carrie | "**当然可以这么做。但我们也因此需要修订目标、actors 和 impact，确保它们仍然是好的。**" |
| Mark | "**新目标可以是三个月内获取 1,000 名商务飞行者。**" |
| Carrie | "有道理。那样的话其他要素仍然成立。**但我们风险最大的假设似乎是：商务飞行者会带来更多预订。我们如何检验那个假设？**" |
| Sam | "**在给商务旅客建一个新社交网络之前，让我们先检验理论。为什么不在我们自己的销售人员身上试试？我们可以提议一个内部服务，让几位愿意的高管分享他们的航班计划。这样我们能看到人们是否愿意调整行程，以便争取到与他们想影响的高管相处的时间。我们完全不用写任何软件就能试验这个概念。**" |
| Mark | "**如果那进展顺利，我们可以提议一个非常简单的 Business Flyer 计划 —— 商务旅客可以注册查看其他旅客的资料并发送会议请求。**" |
| Sam | "**在实际航班上做生意目前还不太现实，但他们可以事先在休息室见面。这样我们就能检验"这是更广泛的商务旅客会觉得有用的东西"这个假设。**" |

> [!note] 结论（p108）
> **像这样的交付物，带着它们切实的指标，凸显了假设、清晰地阐明了 pain point，并且代表了一个团队现在可以讨论和排定优先级的潜在发布目标。**

**其余指标的成果（p108-110）**

**Activation（p108-109，图 4.17）**
- **Why** — **Thirty percent of flight bookings lead to productive conversations（30% 的航班预订带来有产出的对话）**
- **Who** — **Business flyers**
- **How** — **Business flyers engage easily in conversations with potential clients or business partners**
- **What** — **Conversation-friendly business cabin**、**mini conferences in the lounge**
  > 具体想法（p108-109）：**重新安排商务舱座位**让与不同人交谈更容易；**在大堂发放姓名牌**；甚至**设置人们可以进行讨论或推销其产品/创意的区域，有点像一个小型会议**。指标：Sam 提议 **"30% 的商务预订带来有产出的对话"**，可通过**每次航班后的在线调查**衡量，也许可以**游戏化** —— 商务飞行者在飞行后给对话打分，当对方给好评时商务飞行者获得积分。

**Retention（p110）**
- **Why** — **Eighty percent of new business flyers book again within three months（80% 的新商务飞行者在三个月内再次预订）**
- **Who** — **Business flyers**
- **How** — **Business flyers connect with their new contacts and organize follow-up meetings for subsequent flights**
- **What** — **Business Flyer points program** 和 **social media app**
  > 具体想法（p110）：**"我们希望 80% 的商务旅客再次预订"**；**商务旅客需要跟进他们建立的关系**；**他们因高评分对话赚取的积分可以转成 Frequent Flyer 积分，用于新航班预订**；**一个社交媒体应用可以帮助商务飞行者建立关系并协调与已见面的人的后续航班**。

**Referral（p110）**
- 与其他社交媒体平台集成，让商务飞行者**邀请他们自己的联系人加入计划**；
- 一个新功能：新商务飞行者**可以从通讯录邀请联系人加入计划**，**当新联系人注册时双方各获得奖励 Frequent Flyer 积分**。

**Return（p110，图 4.18）**
- **"Flying incubator" program**：为创业公司提供商务飞行者积分，让它们去见**预先筛选过的服务提供商** —— **让没钱的创业公司更容易飞行，并为其他旅客增加销售机会**；指标：**与创业公司员工的正面评价对话数量增加**、**获得的创业公司股权**。

> [!warning] 两条重要提醒（p110-111）
> 1. **注意这些交付物并不一定涉及软件。Pirate Canvas 鼓励我们超越软件解决方案，去看如何改善更广阔的生态系统。**
> 2. **Pirate Canvas 并不限于每个指标一个 actor、一个 impact、或一个 deliverable。就像 Impact Mapping 一样，我们可能发现许多通往我们追求目标的路径。Pirate Canvas 的角色是绘出我们可以着手的各种可能交付物，以便我们理解它们如何贡献于解决我们的 pain points。把它们并排陈列在它们旨在支撑的业务目标的上下文中，是帮助团队排定优先级、知道下一步该把精力花在哪里的极好方式。**
>
> **Pirate Canvas 把画布的每一阶段都视为通往增长路径上的一个潜在瓶颈或约束。它是一个活的文档：随着我们对瓶颈的理解演化，随着我们实施并交付消除约束的解决方案，动态会改变，优先级需要被重新评估。**

> [!info] 建议复习原书图表：第 111 页 - 图 4.18
> 完整的 Pirate Canvas：顶部 `Business travelers can't do business when they fly`；上半 `What sucks? (and why)` + `Metrics`；下半四行 `Goal (why) / Actor (who) / Impact (how) / Deliverable (what)`；五列 Acquisition / Activation / Retention / Referral / Return 分别是：`Acquire 1,000 business flyers within three months` / `Thirty percent of flight bookings lead to productive conversations` / `Eighty percent of new business flyers book again within three months` / `Increase the number of referred business flyer account creation by 30%` / `Increase the number of positively rated conversations with startup employees`。
> **核心结论**：一张完成的 Pirate Canvas 展示的是 **Epic Landscape —— 在它们旨在消除的瓶颈的上下文中的高层交付物**。

**第 4 章 Summary（p111）**
- **战略性的需求发现是一个持续的过程**，在项目期间**定期进行**，并且**同时涉及高级利益相关者和交付团队成员**。
- **识别并理解你所构建应用背后的根本业务目标**，会让设计和构建有价值的 feature **容易得多**。
- **Impact Mapping** 使你能够**可视化利益相关者、能力、feature 与业务目标之间的关系**。
- **Pirate Metrics** 结合 Impact Mapping，帮助利益相关者**构建 Epic Landscape 的图景**，并**知道他们应该首先聚焦哪些目标**。

### 第 5 章 Describing and prioritizing features（p113）

> [!tip] 本章定位
> 上一章产出的是高层 feature / Epics；本章把它们**描述清楚、切分、并排优先级**。三个核心议题：
> ① **BDD 与 Product Backlog Refinement**；② **feature / capability / User Story / Epic 的词汇辨析**；③ 两个决策原则 —— **Real Options** 与 **Deliberate Discovery**。
> 开篇金句（p113）：**"BDD 的相当一部分收益，仅仅来自于与业务方进行一场对话，用例子去挑战假设、建立对问题空间的共同理解。BDD 的主要收益之一就是鼓励并结构化这类对话。"**

#### 5.1 BDD and Product Backlog Refinement（p114）

- **Product Backlog Refinement（产品待办列表精化）** 是 Speculate 阶段的另一个重要部分：把 Product Backlog 中的 feature **细化到可以被单个团队认领、并在 Illustrate 阶段精化的程度**（图 5.1）。
- **术语来源**：来自 **Scrum**。**Product Backlog 本质上就是项目中需要完成的事情的清单，有点像团队的高层待办清单**。
- **Scrum 指南原文定义**（p114，必背）：*"Product Backlog Refinement is the act of adding detail, estimates, and order to items in the Product Backlog. This is an ongoing process in which the Product Owner and the Development Team collaborate on the details of Product Backlog items"*（https://www.scrumguides.org）

**BDD 团队里 Product Backlog 装的是什么**：第 4 章战略发现会议产出的**高层 feature 或 Epics**。

**Product Backlog Refinement 期间做的事（p114-115）**
1. feature 被**高层估算**；
2. **关键例子和验收标准被识别**；
3. 较大的 feature 可能被**拆成更小的 feature 或 story**，以便更容易讨论和规划；
4. **即将到来的发布和迭代目标被讨论和定义**。

**节奏（p115）**
| 活动的频率 | 说明 |
|---|---|
| 定期 | 有些团队**每周**一次 Product Backlog Refinement 会议；另一些在**每个 sprint 结束前不久**开一次定期会议 |
| 小规模 | 其他精化活动（如**需求发现会议的研究和准备**）也可以**在更小的组内**进行 |
| 参与者 | **不总是涉及所有团队成员**。在涉及多个团队的大型项目中，精化会议可以有**各团队的代表**参加 |
| 可能用到的技术 | **高层 Feature Mapping**（第 6 章会学到），以更好地理解正在讨论的 feature |

> [!info] 建议复习原书图表：第 114 页 - 图 5.1
> `Business opportunities / Challenges` →（Strategic planning sessions，Business representative + Developer + Tester = "Three amigos"）→ `Product backlog, goals, capabilities, and features` →（Product backlog refinement）→ `Refined and prioritized features, possibly broken down into User Stories` →（"Three amigos"）→ `User Stories with acceptance criteria`，然后进入 Illustrate 阶段。
> **核心结论**：这张图把 **Speculate 与 Illustrate 两个阶段的边界**画清楚了 —— **Product Backlog Refinement 是两者之间的桥**。

#### 5.2 What is a feature?（p115）

> [!note] 坦诚承认（p115，原文）
> Agile 项目里开发者用很多不同的词描述他们想建的东西：**Epics、capabilities、themes、requirements、features、use cases、User Stories、tasks**。**Confusing? Guilty as charged.（困惑吗？认罪。）**
> **Agile 社区在"清晰且被普遍理解地定义这些概念"这件事上做得相对较差。** 不同的方法论、不同的团队使用**各不相同 —— 有时互相矛盾 —— 的术语**。
> 尽管 "User Story"、"Epic"、"theme" 这些术语在 Agile 和 Scrum 圈子里有悠久传统，**许多团队仍然浪费大量时间争论他们该用什么术语**，或者某个特定需求应该叫 story、feature、Epic 还是别的什么。

> [!warning] 核心提醒（p116）
> 我们真正想做的只是**描述我们认为用户需要什么**。我们想用**业务利益相关者能理解的方式**表达，以便他们**验证我们的理解、贡献意见、并尽早提供反馈**。
> 我们使用的术语**旨在简化围绕用户需求的讨论**。本质上我们在试图做两件事：
> 1. **以规律的间隔向业务交付切实的、可见的价值**
> 2. **获得规律的反馈，以便我们知道我们是否在朝着正确的方向前进**
>
> **有非常多完全正当的方式来做这件事，对你的团队最有效的那种，取决于你的项目的规模和复杂性，以及你的组织和团队成员的背景与文化。**

**本书统一使用的四个术语（p116，图 5.3）**

| 术语 | 定义 | 例 |
|---|---|---|
| **Capabilities（能力）** | 让用户或利益相关者**有能力实现某个业务目标或执行某项有用的任务**。一个 capability **代表做某事的能力**，**不依赖于特定实现** | "the ability to book a flight"（订机票的能力） |
| **Features（功能）** | 你为了**支撑这些 capabilities 而构建的软件功能** | "Book a flight online" |
| **User Stories（用户故事）** | 当你构建和交付这些 feature 时，你可以用 User Stories **把工作拆成更好管理的块**，并**规划和组织你的工作** | — |
| **Examples（例子）** | 你可以用例子**理解 feature 将如何帮助用户**，并**指导你在 User Story 上的工作**。**例子既可用于理解 feature，也可用于理解单个 User Story** | — |

> [!info] 建议复习原书图表：第 116 页 - 图 5.2
> 漫画：团队争论 "Let's do the Twitter integration story this sprint." → "Can't. That's an Epic, not a story." → "Huh? I thought it was a theme?" → "Isn't it a capability?" → "Actually, it's really a feature." → "I just want to post on Twitter!" → "Have you tried Tweetbot?"
> **核心结论**：**术语之争本身是浪费**；重要的是能**分解、能用用户语言描述、能在每一层获得反馈**。

##### What about Epics?（p117）

| 说法 | 说明 |
|---|---|
| 通用定义 | 在 Scrum 和其他 Agile 方法论中，**Epic 通常指一个无法在单个迭代内交付的大型 User Story**。一个 Epic **应当交付一个 capability**（尽管有时一个 Epic 可能贡献于多个 capability） |
| 与 feature 的重叠 | 一个 feature 也**以某种方式交付或支撑一个 capability**，并且**可能需要超过一个迭代才能交付**，所以**这两个术语有一定重叠** |
| 用法 A | 有些团队用 **Epic** 来指代本章意义上的 **feature** —— **这没问题** |
| 用法 B | 另一些人认为 **Epic 比 feature 更大**，所以一个 Epic 可能包含许多 feature —— **这也很好** |

##### 5.2.1 Features deliver capabilities（p117）

**Feature 的特征（p118）**

| 特征 | 说明 |
|---|---|
| 是什么 | 我们交付给用户的、**用于支撑这些 capabilities** 的东西。**一个有形的（tangible）功能块**，对用户有价值，且**与用户实际要求的东西密切相关** |
| 交付节奏 | **可能也可能无法在单个迭代内交付** |
| 独立性 | **一个 feature 可以相对独立于其他 feature 被交付**，并且**能被最终用户单独测试**。feature **常被用于规划和记录发布（releases）** |
| 语言 | 用**业务术语**、用**管理层能理解的语言**表达。**如果你在写用户手册，一个 feature 大概会有它自己的一节或一小节** |
| 历史类比 | 过去软件装在盒子里卖的时候，**feature 就是印在包装盒侧面的那些东西** |

**Flying High 案例：会员续费（p118，图 5.4）**

| 项 | 内容 |
|---|---|
| 背景 | Flying High 以其新推出的 Frequent Flyer 计划为傲；但**管理层注意到会员流失率很高**，怀疑是因为**繁琐的续费流程** —— 目前会员需要**打电话**给 Flying High，或**通过非电子邮件寄回续费表**来续费 |
| 识别出的 capability | **"Enable members to renew their membership more easily"（让会员能更容易地续费）** |
| 支撑的 feature | **"Allow members to renew their membership online"**、**"Notify members when their membership is due for renewal"** |
| 更具体的 feature | **"Renew membership online"**、**"Notify members that their membership is due for renewal by email"** |

**用 `In order to ... As a ... I want` 描述 feature（p119）**
```text
Feature: Online membership renewal
In order to renew my membership more easily
As a Frequent Flyer member
I want to be able to renew my membership online
```

> [!tip] 时机原则（p119）
> 你**先**给出一个 feature 的**简短摘要或标题**来提供上下文（这正是图 5.4 的 Impact Map 中 "How" 部分提出的文本）。
> **事实上，在你真正排期、设计和实现这个 feature 之前，这段简短概述通常就够用了。你只有在相当确定自己想要（并且准备好）开始做这个 feature 时，才真的需要把细节充实起来。**

**充实细节的三步（p119）**

| 步 | 做法 | 为什么 |
|---|---|---|
| 1 | **概述你认为这个 feature 将支撑哪个业务目标** | 帮你**记住当初为什么要建这个 feature**，并**很好地回接到 impact graph 中的 capability**。还让你对需求做 **sanity check**：自问"**我提议的这个 feature 真的会帮我们达成这个业务目标吗？如果不是，它在支撑哪个业务目标？基于我现在的了解，它还值得建吗？**" |
| 2 | **识别你认为这个 feature 将影响哪些用户，或哪些利益相关者将受益** | 帮你**从将使用这个 feature 的人、或期望从其结果中受益的人的视角看问题** |
| 3 | **描述 feature 本身以及它要做什么** | 聚焦于**用业务术语描述软件做什么**；**不要太纠结技术细节，或过早把自己绑定在某个特定实现上** |

> [!warning] 别忘了一点（p120，图 5.5）
> **你对需求的理解，以及项目背后的业务上下文，都可能自你最初设想这个 feature 以来已经改变**，你可能需要**重新评估这个 feature 到底有多重要**。
> 图 5.5 漫画："Next, we build Twitter notifications." → "So, Bill from marketing was saying that only 2% of members knew what Twitter was." → "So, how's the email notification story going, anyway?" → "Cool!" / "Yeah, I really want to try out the new API."
> **核心结论**：**有时候随着我们对 feature 了解得更多，它们变得不那么重要了。**（这也说明了为什么要推迟细节决策。）

**从"业务的视角"而非"最终用户的视角"来描述（p120）**
```text
Feature: Online membership renewal
In order to reduce lost sales from lapsing memberships
As Flying High sales manager
I want members to be able to renew their membership online
```
> [!note] 这里凸显了一个有趣的点
> **真正希望会员续费（以便他们继续在 Flying High 的飞机上订票）的，其实是 Flying High 的销售经理。在这种情况下，你需要满足的真正利益相关者是销售经理，而不是会员。**
> **也许会员并不总是那么有动力去续费。也许你需要找到诱使他们续费的方法。**

**另一种常见格式 `As a ... I want ... So that ...`（p120）**
```text
Feature: Online membership renewal
As a Frequent Flyer member
I want to be able to renew my membership online
So that I renew my membership more easily
```

> [!tip] 两个格式怎么选（p120）
> `In order to ... As a ... I want` 在 BDD 从业者中流行，因为它**聚焦于 feature 要交付的业务价值或 capability**。
> **如果你是新手，`In order to ... As a ... I want` 格式会帮你保持对业务目标的聚焦**；**但两种形式都有效，传达的信息本质相同。** 有经验的从业者能用两种格式产出高质量、有意义的定义。
> **归根结底，描述 feature 没有对错之分，也没有你必须使用的标准规范格式** —— 尽管**在一个团队或项目内约定一个一致的格式是件好事**。

> [!question] EXERCISE 5.1（p120）
> 看图 5.6 的 Impact Map。你想给**呼叫中心员工**提供"**通过电话更快卖票**"的能力。定义一些能支撑这个 capability 的 feature。
> （图的提示：Why = `Increase ticket sales revenue by 5%`；Who = `Call center staff`；How = `Spend less time on phone sales`；What = 三个待填的 `???`。Call center staff could reduce sales-related costs by spending less time on the phone with customers.）

##### 5.2.2 Features can be broken down into more manageable chunks（p121）

- 描述 feature 时，要**从"能为最终用户交付某种有用 capability 的功能"的角度**思考；构建和交付时，常需**拆成更小、更好管理的块**。
- 在 Agile 项目中，**当你把 feature 拆到小到可以在单个迭代内构建的块时，你就可以把这些块称为 User Stories**。
- **通常需要不止一层分解**，才能从一个真实世界的 feature 到一个合理大小的 User Story（图 5.7）。

**判断标准：什么时候"分解出来的块"不再是 feature（p121-122）**

> [!note] 主观但关键的两条判据（p121）
> 正如前面讨论的，**一个 feature 是用户可以单独测试和使用的东西**。**一个 feature 本身就能交付业务价值；一旦一个 feature 完成，你理论上可以立即把它部署到生产，而不必等任何其他 feature 先完成。**

| 候选 | 是不是 feature？ | 理由 |
|---|---|---|
| **"Online membership renewal"（在线续费）** | ✅ 肯定是 | 如果**单独**把它部署到生产，它**仍有显著业务价值**。但**是否可以通过增量交付这个 feature 的更小部分来更快地提供业务价值，而不是等它完全做完？** —— **这通常是业务利益相关者要回答的问题** |
| **"Renew membership by credit card"（用信用卡续费）** | ❌ 本身不是 | 除非它**包含了整个续费流程**。即便包含，**你仍得问项目赞助人**：他们是否乐意**在没有其他支付方式的情况下**把这个 feature 部署到生产 |
| **"Pay renewal fees with Visa"（用 Visa 支付续费）** 之类 | ❌ 通常太底层 | **尤其当它们只代表少量工作时**。**用 Visa 支付只是"用信用卡续费"的一个方面，单独看几乎没有业务价值**，所以你会用 **User Stories** 而不是 feature 来表示它们 |
| **FinTech 创业公司里的"Accept payments via Visa"** | ✅ 可以是 feature | **如果你在一家 FinTech 创业公司工作，而为每种不同类型的卡接受付款代表着大量工作**，你可能会把它们**视为各自独立的 feature**。这种情况下你可能**在第一个发布中推出 "Accept payments via PayPal"，在后续发布中推出 "Accept payments via Visa"** |

**两种分解策略（p122，必背对比）**

| 策略 | 做法 | 评价 |
|---|---|---|
| **策略 A（推荐，BDD 用这种）** | 把一个 feature 分解成**若干更小的业务流程或任务**（"Renew by credit card"、"Pay with MasterCard" 等）。**用业务目标表达任务**，并**尽量避免在你更了解哪种方案最合适之前就绑定到某个特定实现方案** | **使用这种策略时，Impact Mapping 这类可视化方法也更容易让你把更大的业务目标保持在视野内。这通常是实践 BDD（以及一般 Agile）时效果最好的方法。** |
| **策略 B（有风险）** | **早早决定需要构建什么**，然后**想出 User Stories 来交付所设想的那个技术解决方案** | **这种方法有风险，涉及多得多的前期工作，并带来随之而来的危险。** |

> [!info] 建议复习原书图表：第 122 页 - 图 5.8
> 反例分解：`Capability: Renew membership more easily` → `High-level feature: Online membership renewal` → `Stories: Membership accounts page / Renew membership button / Renewal options page / PayPal button / Confirmation page`，标注 **"Describes a solution, not the requirement（描述的是一个方案，不是需求）"**。
> **核心结论**：**带着某个特定方案在脑子里去分解 feature 是危险的。** —— 你会**失去对真正业务目标的聚焦**，并**错过提供更合适方案的机会**。原文例子：**在图 5.7 中，围绕实现一个基于 PayPal 的方案的所有兴奋之中，"用 Frequent Flyer 积分续费"这个能力被遗忘了。**

##### 5.2.3 A feature can be described by one or more User Stories（p123）

**User Story 的定义（p123）**：**一个用户或利益相关者想要达成的某件事的简短描述，用业务能理解的语言表达。**

```text
Story: Providing a secure password when registering
In order to avoid hackers compromising member accounts
As the systems administrator
I want new members to provide a secure password when they register
```

> 注意：这里用的**格式与前面用于 feature 的完全相同**。

**典型故事卡（图 5.9，p123）**
```text
#120  Providing a secure password when registering
In order to avoid hackers compromising member accounts
As the systems administrator
I want new members to provide a secure password when they register
Priority: HIGH
ESTIMATE: 4
```
> 故事卡还包含其他细节，如**优先级**和**按某种约定度量的粗略规模估算**（估算常用**小时**，也可能用更抽象的 **"story points（故事点）"**）。你**也可以用类似的卡片来表示 feature**。

**卡片背面的初始验收标准（图 5.10，p124，原样保留）**
```text
- Password should be at least eight characters
- Password should contain at least one digit
- Password should contain at least one punctuation mark
- I should get an error message telling me what I did wrong if I enter an insecure password
```

> [!note] 这些验收标准的作用与定位（p124，必背）
> 作用：① **澄清 story 或 feature 的范围与边界**；② **消除歧义、澄清假设、建立团队对 story/feature 的共同理解**；③ **作为测试的起点**。
> **但这些验收标准的目的不是要成为定论或穷尽的清单。期望 PO 或利益相关者在 story 被发现的当下就想出一份确定的验收标准清单，是不合理的。你只需要足够的信息以便向前推进。**
> **你有充足的时间去精炼、扩展、完善它们**，并在**实现该 story 时、甚至更晚当你对需求了解更多时**，添加团队可能需要的任何额外需求文档。

**User Story 与 feature 的区别（p124）**
- User Stories **看起来很像 feature，但往往层次稍低**。
- **一个 User Story 不必能单独交付，但可以聚焦于 feature 的某一个特定方面。**
- **虽然你可能不会把一个 User Story 单独部署到生产，但你可以而且应该把已实现的 story 展示给最终用户和其他利益相关者**，以确保你在正确的轨道上，并**更多地了解实现后续 story 的最佳方式**。

**把 feature 拆成 story 的例子（p124-125）**

Feature：**"Email notification of lapsing membership"（会员资格将到期的邮件通知）** —— 这是一块相当大的工作，可以拆成：
1. **Send notification emails to members whose membership will finish within a month.**（给一个月内会员资格将到期的会员发送通知邮件）
2. **Configure notification message texts.**（配置通知消息文本）
3. **Open a renewal page from the notification email.**（从通知邮件打开续费页面）

> **虽然这些 story 各自以自己的方式增加业务价值，但它们并非被设计成可独立部署到生产的。不过它们确实提供了从利益相关者那里获得有用反馈的极好机会。**

**展示带来的反馈（p125，完整保留这段对话）**

```text
Story: Send notification emails to members whose membership will finish
       within a month
In order to increase retention rates for our Frequent Flyer program
As a sales manager
I want members to be notified a month before their memberships finish
```

| 人 | 话 |
|---|---|
| You | 这就是邮件通知的工作方式。当他们的会员资格即将到期时，他们会收到一封看起来像这样的邮件。 |
| John（销售经理） | 看起来不错。**那后续跟进邮件（follow-up email）呢？** |
| You | 有后续跟进邮件吗？ |
| John | **当然有。市场部的 Bill 想要一封后续跟进邮件，里面包含某种折扣优惠，以鼓励前会员回来。** |
| You | **折扣总是一样的吗？** |
| John | **不，Bill 需要能根据他最新的营销策略来改变它。我们上次讨论过配置消息的事。** |

> [!note] 收益（p125）
> **这类反馈的价值是巨大的。** 你刚刚**发现了一个此前被忽视或被误解的需求的新 story**：**"Send follow-up notification emails to ex-members whose membership has just lapsed."（给会员资格刚刚失效的前会员发送后续跟进通知邮件）**
> 此外，你现在对 **"Configure notification message texts"** story 的期望有了更清楚的理解。

**由此重写的 story（p126，原样保留）**
```text
Story: Include a configurable incentive in the follow-up notifications
In order to increase retention rates for our Frequent Flyer program
As a sales manager
I want to be able to include a configurable text describing incentives to
   rejoin such as discount offers or bonus points in the notification
   message
```

> 原本这个 story 被设想为**开发团队可以在需要时修改、并在下一个发布中交付的一个可配置模板**。但基于这次对话，你现在知道**市场部的人希望能在任何时候配置这条消息**。

> [!warning] Two-sided risk：不能永远拖延（p126，关键概念）
> User stories 让你**把定义详细需求的时点尽可能推迟**。随着时间的推移，你会**越来越多地了解你正在交付的系统** —— **这正是 BDD 所促进的持续对话旨在实现的事**。
> **如果你过早地规定一个 User Story 的细节，你可能错过一些你后来才会学到的重要事实。** 如果你**先**规定 "Configure notification message texts" story 的细节，你会实现一个**业务价值很小的功能**，而且它**根本不符合利益相关者的期望**。
> **但你也不能永远拖着。如果你处理得太晚，在 feature 到期之前你就没有时间与利益相关者交谈并理解详细需求了。这就是我们所说的 the last responsible moment（最后责任时刻）。**
> **这个概念在一个叫 Real Options 的方法中被大量使用**，本章稍后会详细讨论。

> [!question] EXERCISE 5.2（p126）
> 细化你在上一个练习中定义的 feature，把它们拆成**不同大小的 story**，直到得到你认为大小可管理的 story。用 `In order to ... As a ... I want` 格式更详细地描述其中一些。

##### 5.2.4 A feature is not a User Story（p126）

| 对比 | feature | User Story |
|---|---|---|
| 定义 | **你交付给最终用户或其他利益相关者的一块功能，用于支撑他们达成其业务目标所需的 capability** | **一个规划工具，帮你充实"为某个特定 feature 你需要交付什么"的细节** |
| 何时定义 | **可以提前相当多时间定义** | 你想**在 Illustrate 阶段开始为一个 feature 创建 story**，这通常发生在**新 sprint 开始前不久，或开始实现某个 feature 之前** |

> [!note] 可以不做区分吗？（p126）
> **在许多项目中，我们讨论的这些 feature 会被表示为高层 User Stories，有些团队觉得没必要把 feature 拆成更小的 story。这没问题，在较小的项目上会运作良好。**
> **但保持两者之间的区分有一些好处。**

> [!warning] User Stories 本质是"规划制品"（p127）
> **重要的是要记住 User Stories 本质上是规划制品（planning artifacts）。** 它们是**组织"为交付一个 feature 你需要做的工作"的极好方式**，但**最终用户并不真的关心你如何组织事情来把 feature 推出门，只要它被交付了就行**。**未来的开发者更感兴趣的是应用当前做什么，而不是你是怎么把它建出来的。**
> **一旦 feature 被实现，User Stories 就可以被丢弃。** **对 feature 的描述**通常在描述"应用做什么"方面**更有效**。你用来说明 feature 的**例子和规则**在说明"软件实际如何工作"方面做得很好，**你后面要写的自动化验收标准**也是如此。

##### 5.2.5 Release features and product features（p127）

| 概念 | 定义 | 判别方法 |
|---|---|---|
| **Product feature（产品功能）** | 从 BDD 视角看，**支撑一个 capability 的一块功能** | **如果你在软件还装在盒子里卖的年代做软件，这样一个 feature 会重要到足以出现在产品盒子的侧面** |
| **Release Feature（发布功能）** | 在 **XSCALE**（https://xscalealliance.org）、**LeSS**（https://less.works）、**SAFe**（https://www.scaledagileframework.com）等**规模化 Agile 方法论**中，"feature" 一词用法略有不同：feature 描述的是**我们想要发布的新的或修改过的功能**，而**不是绝对意义上的系统行为** | **Release feature 是"你能单独交付且仍能显示某种切实业务收益的最小功能切片"**。**它是可用于发布规划的**。**不必小到能在单个迭代内构建和交付**，所以**常被切成 User Stories**。**一个好的思考方式：它可能出现在你的发布说明（release notes）的一个项目符号列表里** |

> [!warning] 这个差异很微妙但要知道（p127-128）
> **这个用法差异微妙，但值得注意，因为它对我们组织和维护 BDD 可执行规格说明与活文档的方式有影响。**
> **一个 product feature 可能随着产品的生命周期不断改善，因为新的 release features 被交付。事实上，一个 release feature 可以描述对已有 product feature 的改进，或者一个全新的 product feature。**

**FinTech 直接借记（direct debits）案例（p128）**

| 层 | 内容 |
|---|---|
| 业务目标（假设形式） | "We believe that if clients can pay their bills via direct debit with our app, they will be more likely to open an account with us rather than with our competitors who do not have this capability." |
| Capability | **Direct debits** 是你想加到产品里的一个 capability |
| 可能的（低效）实现 | 移动应用发消息给呼叫中心，由某人手工设置直接借记 —— **但这既不高效也不可扩展** |
| 现实约束 | **实现直接借记取决于账户所用的币种。欧元账户的直接借记实现与美元或英镑的相当不同，两者都是非平凡的工作 —— 都无法在单个迭代内交付。** |
| Release / deliverable features | **"Direct debit for Euro accounts"** 和 **"direct debit for USD accounts"** 是**不同的可交付 feature**。当团队准备开工某个可交付 feature 时，他们**定义详细的验收标准并把它拆成 User Stories** |
| 发布决策 | 因为它**本身就有用**，且团队**能从客户反馈中学习**，你决定把 **"direct debit for Euro"** 这个可交付 feature 放进下一个发布。**若干可交付 feature 构成一个发布**。它们**可能来自同一个 Epic，也可能一个发布里有来自若干 Epic 的 feature** |
| Product feature | 但从**整个产品**的视角看，**direct debits 是一个连贯的、封装良好的功能块，它是一个单一的 product feature**。**如果你在写用户手册或规格文档，你会有一章或一节讲直接借记**，最多有一个小节描述不同币种账户需要的不同字段 |
| 对 BDD 的含义 | **从 BDD 视角，把你所有的直接借记例子放在同一个地方是合理的。如果你在用 Cucumber，你会把所有的直接借记场景放在同一个 feature 文件里。** |

##### 5.2.6 Not everything fits into a hierarchy（p128）

- 在真实项目中，**并非所有需求都能装进我们一直在讲的那种整齐的层级结构**。虽然这对许多 User Story 有效，**你有时会遇到一个支撑多个 feature 的 story**。
- 例子：前面讨论的 **"providing a secure password when registering"** story 可能与**两个 feature** 相关：
  - **Join the Frequent Flyer program online**（在线加入 Frequent Flyer 计划）
  - **Keep client data safe**（保护客户数据安全）

> [!note] 为什么会这样（p128）
> 你可能会说 **"join the Frequent Flyer program online" 是这个 User Story 的逻辑父节点**，但它**显然也与那个跨功能的 feature "keep client data safe" 相关**。
> **这在涉及多个利益相关者时经常发生。** 此处：**业务利益相关者**希望旅客能在线加入 Frequent Flyer 计划；**安全利益相关者**希望该 feature 被安全地交付。**可能还有其他利益相关者，如合规、法务、运营等等。**
>
> **解决方案：Tags（标签）是处理这类情况的好方式。** 许多需求管理和报告工具**让你除了使用更传统的父子关系之外，还能用标签来组织需求**。这样你**既能呈现一个相对结构化的主需求层级视图，又能跟踪那些更松散的关系**。（本书第 3 部分会讨论把标签用作活文档的一部分。）

#### 5.3 Real Options: Don't make commitments before you have to（p129）

> [!note] 引入（p129）
> **软件开发是一段发现之旅。项目开始时总有我们不知道的东西，我们在途中发现它们。在软件开发中，重要的是"知道你不知道什么"，并在你的决策中主动管理你的无知。**
> 两个重要的 BDD 概念能帮我们做到这一点：**Real Options** 和 **Deliberate Discovery**。
>
> **2000 年代中期，Chris Matts 识别出一条支撑许多 Agile 实践的基本原则：把决策推迟到 "the last responsible moment（最后责任时刻）"** —— 这个想法**来自精益软件开发**。他把这个原则称为 **Real Options**。
> **理解这个原则会改变你对许多 Agile 实践的看法，并为一些新实践打开大门。**

**金融中的 option（期权）类比（p129）**
> 在金融中，**一个期权给你"在未来某个时候以今天的价格购买某产品"的可能性，但不是义务**。
> 例：假设你很有可能在未来三个月内需要购买大量钢材，而钢材价格目前正在上涨。你**不想现在买**，因为你**不完全确定你会需要**；你预计**在未来两个月内的某个时候能确定**。但**如果你再等几个月，钢材价格可能已经涨上去了**，你就亏钱了。
> 为了走出这个两难，你可以**买一个期权**：在**未来三个月内**的某个时候**以今天的价格**购买钢材。**如果钢价上涨，你仍能按今天的价格买；如果价格下跌，或者你不需要钢材了，你可以选择不行使这个期权。**
> **你需要为这个期权付费，但它只占钢材总价的一小部分。它值得，因为它让你在不确定是否需要之前不必承诺购买。**

**日常生活中的类比：机票（p129-130，算一遍）**

| 选项 | 价格 | 退改 |
|---|---|---|
| 便宜票 | **$600**（悉尼 → 惠灵顿） | **不可退款**（如果你决定不出行） |
| 贵票 | **$800** | **$25 取消费** |

> 算账：**取消航班的这个期权花你额外的 $200。**
> - **如果你很可能会出行**，这可能是一笔为你不太可能用到的期权付出的高价 → 你可能更倾向便宜票；
> - **但如果你认为有 50% 的可能你无法成行**，你可能乐意付这额外的 $200：**如果你取消，你只损失 $225**（额外的 $200 + $25 取消费）；**而如果你选了便宜票后取消，你会损失 $600**。

> [!info] 建议复习原书图表：第 130 页 - 图 5.12
> 漫画："So, do we use iSecure or SecureMe?" → "We don't know enough to say, yet." / "SecureMe has been around longer, though." → "We can start with that. But we will build in the option to switch if we need to." → 三个月后 "SecureMe just got hacked!" → "No worries. We'll just switch over to iSecure." → "But that could take weeks!" → "Nah, I did it while you were talking."
> **核心结论**：**Real Options 通过保持选项开放来降低风险**；**在代码中为"将来切换实现"预留一个小的抽象层，就是"买期权"**。

**Chris Matts 的三条原则（p130，必背）**
1. **Options have value.（期权有价值）**
2. **Options expire.（期权会过期）**
3. **Never commit early unless you know why.（除非你知道为什么，否则不要过早承诺）**
> 出处：Chris Matts and Olav Maassen, "'Real Options' Underlie Agile Practices," InfoQ (2007), http://www.infoq.com/articles/real-options-enhance-agility

##### 5.3.1 Options have value（p130）

- **为什么有价值**：期权让你**在拥有足够知识来决定哪个方案最好之前，不必承诺某个特定方案**。
- **金融业可以精确计算期权价值；软件开发不行**。**但一般而言，你对某个特定问题的最优方案了解得越少，能够保持选项开放的价值就越大。**

> [!note] 期权也有价格（p131）
> 软件开发中的价格 = **为纳入这种灵活性所付出的工作量**。可能包括：**提前讨论可能的选项**、**增加抽象层以便更容易换入不同实现**、**让应用的某些部分可配置**等等。

**可扩展性三选项（p131，必背对比）**

| 选项 | 做法 | 后果 |
|---|---|---|
| **A：不管可扩展性** | 用 **YAGNI（you ain't gonna need it）** 原则，建应用时**完全不考虑可扩展性**，需要时再说 | **如果应用从未扩展，这没问题。但如果它真的扩展了，重构工作将是大量的** |
| **B：一开始就投高可扩展架构** | 从一开始就投资一个**高度可扩展的架构** | **能避免返工，但如果流量一直很低，这就是浪费的精力** |
| **C：买一个"以后再扩展"的期权**（推荐） | **不立即实现完全可扩展的架构**，但**花一点前期时间**看看**要让初始实现在将来需要时容易扩展，需要做些什么** | **如果你不需要扩展，你只投入了一点前期设计时间；如果你需要，你能以更低的成本做到** |

##### 5.3.2 Options expire（p131）

> [!note] 定义（p131）
> **你不能永远保持一个期权开放。在软件开发中，一个期权"过期"（即你不能再使用它）的时刻是：在相关 feature 到期交付之前，你已经没有时间去实现它了。**

**图 5.13 的例子（p131-132，数值必背）**

| 项 | 数值 |
|---|---|
| 你有方案 A 和方案 B 两个实现可选，此时不知道哪个最好 | 于是**加一层代码**，使得**以后能切换到 A 或 B** |
| 实施**方案 A** | 需要 **10 天**集成 → **必须在交付日期前至少 10 天决定**，这就是**方案 A 的期权到期日** |
| 实施**方案 B** | 只需 **5 天** → 你在**选 B 上有更多时间**，这个期权**直到交付日期前 5 天才过期** |

> [!warning] 与金融期权不同的一点（p132）
> **与金融期权不同，你有时有能力把到期日往后推。例如，如果你能找到一种更快集成方案 A 的方法，你就能让那个期权开放得更久。**

##### 5.3.3 Never commit early unless you know why（p132）

- 第三条原则：**简单地推迟承诺某个特定方案（行使期权），直到你对"为什么选那个方案"有足够的了解。**
- **Real Options 给你推迟做决定的可能性，但目标不是系统地拖延到最后可能（或最后责任的）时刻。用 Real Options，你只推迟到你拥有足够的信息可以采取行动为止。一旦你有足够信息，就尽快实施你选择的方案。**

| 情形 | 做法 |
|---|---|
| 推迟是因为**方案 A 正由另一个团队开发**，你想等着看这个库在你的情境下是否好用 | **你可以等到方案 A 的期权到期为止，但不能再久。如果这个库开发得比这更慢，你将被迫把方案 A 从你的选项清单中排除。** |
| 你的团队**能自己构建 A 或 B**，但不知道哪个最合适 | **你可以选择并发地构建两个方案的实验版本。如果你在期权到期前获得了足够的信息以采取行动，那么尽早行动（而不是更晚）是有意义的。** |
| 需要更快地学到足够信息以做出合理的设计和实现决策 | 用 **Deliberate Discovery** |

#### 5.4 Deliberate Discovery（p132）

- **出处**：**最初由 Dan North 提出**（"Introducing Deliberate Discovery," 2010-08-30, http://dannorth.net/2010/08/30/introducing-deliberate-discovery），**由 Liz Keogh 和伦敦 BDD 社区的其他成员发展**。
- **定义**：一种软件开发方法，**鼓励我们承认并拥抱自己的无知**，以及**"我们会随着项目推进而学到东西"这一事实**，这样我们**在项目变化和意外发生时能更好地做出响应**。
- **与 Real Options 的关系（p132）**：**Deliberate Discovery 是 Real Options 的另一面，两个原则相辅相成。**

> [!note] 核心命题（p133，必背）
> **在软件开发中，无知就是约束（ignorance is the constraint）。**
> **关于"构建某个特定解决方案的最佳方式"，你是在把它建完之后才知道得最多 —— 但那时利用你的知识已经太晚了。**
> 你可以**用 Real Options 原则推迟选择某个实现、或推迟实现某个 feature/story，直到你有足够的知识做出合理决定**。但**如果你意识到你不知道最佳方案是什么，你可以主动调查你的选项，以便更早（而不是更晚）做出合理决定**。
> **不确定性代表风险，只要可能你就应该去猎寻并减少不确定性。这就是 Deliberate Discovery 登场的地方。**

**Deliberate Discovery 的起点假设（p133）**

| 两类"你不知道的东西" | 例 |
|---|---|
| 坏的：**你不可能预见到、会在项目某个时点冒出来给你惹麻烦的东西** | — |
| 好的：**一个创新的机会** | **"要是我们早点知道那个技术，我们本来可以用一半的时间建成这个 feature。"** |

**两者的分工（p133）**
> **Real Options 帮你在拥有足够信息行动之前保持选项开放；Deliberate Discovery 帮你获得这些信息。** 如果你**主动尝试在某个特定领域增加你的知识**，你**既能减少不确定性的风险，又能更快地做决定** —— 记住，**一旦你知道得足够多可以承诺某个特定方案，你就可以选择行使或不你的期权**。

**Deliberate Discovery 在排优先级上的应用（p133，重要）**

> [!warning] 反直觉但关键的排序原则（p133）
> 假设你已决定实现某个 feature 并把它拆成了若干 story。**其中一些 story 看起来直截了当，另一些则不那么简单。**
> **自然的倾向是先实现最简单的 story，而且你有很好的理由这么做。但减少你的无知应该排在你的优先级列表的高位。**
> **只要可能，识别出那些涉及最多不确定性的 story，先攻克这些。然后带着你学到的东西、并考虑利益相关者给你的反馈，重新审视剩下的 story。**
> **这个简单的方法在帮你增加在"要紧的领域"的知识和理解上，能走很远。**

#### 5.5 Release and sprint planning with BDD（p133）

> [!note] 总原则（p133）
> **Real Options 和 Deliberate Discovery 告诉我们：在实际工作之前太远、太详细地做规划是浪费。**
> **更有效的是：先在高层次做宽泛的规划，然后当我们确定我们需要它们时，再深入到规划单个 Epic 和 feature。**

**Speculate 与 Illustrate 各阶段的活动与产出（p134，图 5.14）**

| 阶段 / 活动 | 做什么 | 产出 |
|---|---|---|
| **Strategic planning** | 发现并描述**业务目标和支撑它们的 capabilities**；用 **Impact Mapping** 和 **Pirate Canvases** 识别**我们想验证的假设**以及**可能证明或证伪这些假设的交付物**。团队还**给 Epic 排优先级以规划即将到来的发布** | 这些交付物被称为 **Epics 或 Product Backlog items**，进入 **Product Backlog** |
| **Product Backlog refinement** | 团队把**为下一个发布排定的 Epic 拆成 feature**。根据项目规模，这可以发生在**团队层面**（较小项目）或**跨多个团队**（较大项目） | 这些 feature 进入**各个团队的 backlog** |
| **Illustrate 阶段**（下一章） | 团队**从他们的 backlog 里取一个 feature**，**识别并澄清关键的功能性和非功能性验收标准（我们称之为 scenarios）**，并把 feature **拆成 User Stories** | User Stories with acceptance criteria |
| **Formulate 阶段**（第 6 章起） | 把这些 scenario 变成**可执行规格说明**，作为**每个 sprint 或迭代中所做开发工作的基础** | Executable specifications |

> [!info] 建议复习原书图表：第 134 页 - 图 5.14
> 四层结构：`Product in a portfolio` / `Hypothesis in a value stream` / `Feature in a release` / `Story in a sprint`；横轴标注 Speculate → Illustrate → Formulate → Automate；三个活动节点 `Strategic planning`（产出 Business goal → Hypothesis → Epic）、`Product backlog refinement`（产出 Epic → (Release) Feature）、`Three amigos sprint planning`（产出 Story → Scenario）。
> **核心结论**：**这张图不是一个僵化的流程，而是一个"发现和验证业务假设"的框架。反馈循环存在于所有层次** —— 例如，**如果一个假设在 Product Backlog Refinement 期间被证伪，团队可以立即纠正他们的目标和优先级**。
> （脚注：在 XSCALE 中，这种布局被称为 **3D-Kanban**。）

**第 5 章 Summary（p135）**
- **描述和组织 feature，并用例子说明它们，是 BDD 的重要方面。**
- **一个 capability 使某个业务目标得以实现，与实现无关。**
- **一个 feature 是一块可交付的软件功能，为用户提供某种 capability。**
- **你可以把大 feature 拆成更小的 feature，使它们更容易组织和交付。**
- **Agile 项目用 User Stories 来规划和交付 feature，用 feature 来规划和交付发布。**
- **Real Options 原则建议：在你拥有足够信息、能确信某方案是最合适的之前，你不应该承诺某个特定方案。**
- **Deliberate Discovery 指出：任何软件项目最大的风险之一就是你自己无知，并且你应该积极地力求识别并减少一切可能之处的不确定性。**

### 第 6 章 Illustrating features with examples（p136）

> [!abstract] 本章主线
> 在 feature 或 story **开工之前**，Agile 团队聚在一起**走查需求**。有些团队在 Backlog Refinement 或 Sprint Planning 期间做，有些开专属的需求发现工作坊。**目标：理解、定义并就团队打算做的 feature（或 User Story）的验收标准达成一致。**
> **实践 BDD 的团队通过"围绕业务规则的具体例子和反例的对话"来得出这些验收标准。** 这就是 **Illustrate 阶段**（BDD 周期的第二个需求发现环节）。
> 本章学三种促进这类对话的技术：**用表格**、**Example Mapping**、**Feature Mapping**，外加 **OOPSI 模型**。

> [!note] 为什么要专门的技术（p137，原文坦承）
> 理论上这些对话很说得通，**但许多团队发现进行这些对话并不像看上去那么容易。人们不总是问对问题，他们会跑题，会议可能拖得很久却看上去毫无进展。**
> 结果：**许多团队发现很难按应有的频率开这些会，或者发现它们的产出远不如他们希望的那样。**
> 这三种技术**直观、容易向非技术利益相关者解释**，是**让他们参与进来谈论他们的需求**的极好方式。

#### 6.1 The Three Amigos and other requirements discovery workshops（p137）

**三种对话形式的对比（p137）**

| 形式 | 优点 | 缺点 |
|---|---|---|
| **大型需求发现工作坊**（项目早期，整个团队 + 业务利益相关者） | **让沟通尽早发生**的极好方式；给团队**对他们正在构建的 feature 的共同理解**；产出**一组高质量例子** | **难以组织**，且**在人们的时间上代价昂贵** |
| **在 Backlog Refinement 或 Sprint Planning 期间讨论 story 和验收标准** | 是**获得待做工作范围概览**的好方式 | **有时没有足够时间**把所有 story 都覆盖到足够的细节 |
| **Three Amigos（三个伙伴）** | 见下 | — |

**Three Amigos（p137-138，必背）**

> [!note] 定义
> 一种被许多团队使用的流行做法：**一小群具有不同视角的团队成员** —— 常常是**一个开发者、一个测试者、一个业务分析师或产品负责人** —— 聚在一起**讨论一个 feature，并在任何实际实现开始前画出例子**。
> 要运作良好，**三个人都需要对问题空间有合理的熟悉度**，但**每个角色的动态互动往往非常富有产出**。

| 角色 | 贡献 |
|---|---|
| **测试者**（Tester） | 凭借**对细节的高度关注和对验证的聚焦**，会提出**晦涩的边缘情况**，并**经常指出其他团队成员遗漏的场景** |
| **开发者**（Developer） | **指出技术层面的考量** |
| **业务分析师 / PO** | 能够**判断不同场景的相关性和相对价值** |
| 额外收益 | **开发者会逐渐获得比传统项目中通常发生的要深得多的业务需求理解**，而这种理解**随着项目推进变得越来越有用** |

**变体：三人围着电脑一起写自动化场景初稿（p138）**

| 优点 | 缺点 / 适用条件 |
|---|---|
| **降低后续信息丢失的风险** | **在需求发现会议上直接写 Given...When...Then 场景可能很耗时**，并**分散团队成员对更大图景的注意力** |
| 在成熟团队中运作良好 | 条件是：**已有一套成熟的可执行规格说明**，或从业者**对 Gherkin 和业务领域都非常流利** |

> [!warning] 核心原则（p138，必背）
> **因此，许多团队更喜欢在需求发现会议（Illustrate 阶段）中使用更广度优先的实践，如 Feature Mapping 和 Example Mapping，而把 Given...When...Then 留给 Formulate 阶段的一个更小的组去做**（图 6.1）。
>
> **有些团队里，业务分析师更喜欢承担大部分场景编写工作，有问题时再咨询利益相关者，然后交给开发团队实现。有经验的从业者通常不推荐这种做法，因为它不能像前面的策略那样有效地建立共享理解。**
> **可执行规格说明（如 Given...When...Then 场景）应当被视为对话的产出（output），而不是输入（input）。**

> [!info] 建议复习原书图表：第 138 页 - 图 6.1
> `Product backlog, goals, capabilities, and features` → **Illustrate**（Example or Feature Mapping in the Illustrate phase）→ `User Stories with acceptance criteria` → **Formulate**（Developers and testers；We write the Gherkin scenarios in the Formulate phase）→ `Executable specifications` → Automate → Implement and verify。
> **核心结论**：**把"广度优先的探索"与"形式化书写"分成两个阶段**，前者在 Illustrate、后者在 Formulate，是本书推荐的分工。

#### 6.2 Illustrating features with examples（p139）

> [!note] 理论支撑：David Kolb 的经验学习理论（p139，必背）
> 根据 David A. Kolb 的实验学习理论（*Experiential Learning: Experience as a Source of Learning and Development*, Prentice Hall, 1984），**有效的学习是一个四阶段过程**：
>
> | 阶段 | 说明 |
> |---|---|
> | **1. Experience（经验）** | 我们都从**对某些真实世界情境或事件的具体经验**开始学习 |
> | **2. Reflection（反思）** | 当我们**观察并思考一个经验**时，我们**分析并概括那个例子** |
> | **3. Conceptualize（概念化）** | 形成一个**代表我们当前对问题空间理解的心理模型** |
> | **4. Test（检验）** | 最后，我们可以**把这个心理模型对照其他真实世界经验进行测试**，以**验证或证伪**我们的全部或部分理解 |
>
> **BDD 使用非常相似的方法**（图 6.3）：你**讨论应用应该如何行为的具体例子**，**反思这些例子以建立对需求的共享理解**，然后**寻找更多例子来确认或扩展你的理解**。

> [!info] 建议复习原书图表：第 139 页 - 图 6.2
> "The essence of BDD, according to its inventor Dan North"（BDD 的本质，据其发明者 Dan North）。
> **核心结论**：BDD 的本质就是**用例子驱动的四阶段学习循环**（经验 → 反思 → 概念化 → 检验）。

**拼图比喻（p141，原文金句）**
> **把 story 的空间想象成一组拼图块。当你要求一个例子时，你实际上是在要求澄清你对需求的理解。这就像拿起一块拼图并把它放到你认为它应该在的地方。**
> - **如果它吻合** → 你**确认了你的理解**并**扩展了你的心理模型**；
> - **如果它不吻合** → 你**冲出了一个错误的假设**，并可以**在更坚实的基础上前进**。

##### 完整案例：安全密码 story（p139-145）

**起点 story（p139）**
```text
Story: Providing a secure password when registering for the Frequent Flyer program
In order to avoid hackers compromising member accounts
As the systems administrator
I want new members to provide a secure password when they register
```

**Bianca 已准备好的初始验收标准（p140）**
```text
- The password should be at least eight characters.
- The password should contain at least one digit.
- The password should contain at least one punctuation mark.
- I should get an error message telling me what I did wrong if I enter an insecure
  password.
```

> [!warning] 仍然存在的歧义（p140）
> 这些验收标准是个好起点，但**仍有一些潜在的歧义**：
> - **可以全是小写字符吗，还是必须大小写混合？**
> - **数字在密码中的位置重要吗？**
> - **错误消息应该详细到什么程度？**
>
> 为了澄清，团队去找 **Sid（系统管理员）** 谈。Sid 是系统安全专家，非常关心这个问题，因为**在他的经验里，大多数用户自然会使用非常容易被破解的密码**。

**对话逐轮（p141-144，完整保留）**

| 人 | 话 |
|---|---|
| Bianca | 我想确认我理解了你对"安全密码"story 的需求。我们定义的第一个验收标准是关于密码长度的。**如果密码少于八个字符就应该被拒绝？** |
| Sid | **是的。密码需要至少八个字符，以使破解算法更难猜到它们。** |
| Bianca | 那么 `"secret"` 会被拒绝，因为它只有六个字符？ |
| Sid | **正确。** |
| Bianca | 那 `"password"` 呢？它能被接受吗？ |
| Sid | **不能，我们还说过需要至少一个数字。** |
| Bianca | 我们确实说过。那么 `"password1"` 可以吗？ |
| Sid | **不行，实际上那个仍然很容易被破解。它是一个词典里的词：末尾的数字不会让破解算法慢多久。随机字母和标点符号会让它难一点。** |
| Bianca | 那 `"password1!"` 可以吗？它有数字、有感叹号，而且超过八个字符。 |
| Sid | **不行，就像我说的，使用 "password" 这类词典词非常糟糕。即便带数字和标点，破解算法也几乎能瞬间解出来。** |
| Bianca | 那 `"SeagullHedgehog"` 呢？ |
| Sid | **那会好一些。** |
| Bianca | 但里面没有数字或标点啊。 |
| Sid | **当然，有那些会更好。但它仍是一个随机的词序列，会相当难破解。** |
| Bianca | 那 `"SeagullHedgehogCatapult"` 呢？ |
| Sid | **基本无法破解。** |
| Bianca（测试另一个假设） | 好，那 `"aBcdEfg1"` 呢？ |
| Sid | **那个机器破解起来其实相当容易 —— 它只是一串按字母顺序排列的字母加一个数字。序列很容易破解，而且仅仅在末尾加一个数字并不会增加多少复杂度。** |
| Bianca | 那 `"qwertY12"` 呢？ |
| Sid | **那只是键盘上的一串按键。大多数破解算法都知道这个把戏，所以会非常容易猜到。** |
| Bianca | 噢。那么 `"dJeZDip1"` 呢？ |
| Sid | **那有点短，但还行。** |

> [!note] 这次对话发生了什么（p141，关键结论）
> **Bianca 是在刻意检验她的假设**：初始验收标准是否代表了构成一个安全密码的**全部**约束。**每一步她都用不同的例子来验证她对各个规则的理解。**
> 现在她**发现了一个她此前不知道的需求**：**应该避免词典词（dictionary words should be avoided）**。
> 团队又发现了一个新需求：**字母的字母序序列、以及键盘上的空间序列，都是禁忌。**

**Terri（测试者）记录的例子表 —— 第一版（p142）**

| Password | Secure |
|---|---|
| secret | No |
| password | No |
| password1 | No |
| SeagullHedgehog | Yes |
| SeagullHedgehogCatapult | Yes |

> [!warning] 关键转折：David 发现了真正的需求（p142-143）
> | 人 | 话 |
> |---|---|
> | David | Sid，**与其只是告诉我给你的密码是否安全，你似乎是在按"它们有多难被破解"给它们分级** —— 这是有意的吗？ |
> | Sid | 我倒没这么想，但**是的，当然**：**安全密码的全部意义就在于它不被破解，而大多数人使用的密码都相当容易被破解。** 有很多研究和很多算法在度量密码强度。许多网站会给你输入的密码强度提供反馈。**用那些术语说，我们需要密码至少是中等强度。** |
>
> （脚注引用：Dan Goodin, "Anatomy of a hack: Even your 'complicated' password is easy to crack," *Wired*, 2013-05-20；Dan Wheeler, "zxcvbn: Realistic password strength estimation," https://tech.dropbox.com/2012/04/zxcvbn-realistic-password-strength-estimation）

**Bianca 的关键反思（p143，必背）**
> "Sid，我觉得**我们过于聚焦密码验证的详细规则了。走查这些例子似乎表明，规则不像我们最初想的那样界限分明。而且我们描述的这些规则，聚焦在我们试图解决的问题的某一个特定解决方案上：这个 story 的真正价值来自确保用户拥有一个强密码，而不是强制执行一组特定的规则。**"
> **如果我们按"密码强度"而不是按具体规则来推理，也许我们可以把验收标准改写为：**
> ```text
> – The password should be at least of medium strength to be accepted.
> – I should be informed of the strength of my proposed password.
> – If the password is too weak, I should be informed why.
> ```
> Sid: **"是的，听起来没问题。但我们怎么知道什么算是一个中等强度的密码？"**

**Real Options 在对话中的实际应用（p143-144，重要）**

| 人 | 话 |
|---|---|
| David | 在我看来我们有几个选项。**我们要么写自己的密码强度算法，要么用一个现成的。** 每种方式都有利弊，但**用一个现成的库实现起来可能更快**。 |
| Bianca | **让我们保持选项开放；我们还不够了解什么最适合我们，所以现在还不要承诺某个特定方案，让我们尽力去多学一些。** 我们看看能不能找到一个好的现成库并试用它，**但我们应该以一种"如果我们对找到的那个不满意，将来可以容易地切换到另一个库或我们自己的定制方案"的方式来集成它。** |
| David | Sid，**我周四之前应该能用几个可能的库建一个版本给你玩。基于你的反馈，我们可以微调我们选的方案，或者再试另一个。** |
| Terri | **我们可以把这张示例密码表作为验收标准的起点。随着我们对能做什么了解更多，我们后面可能会精炼它或添加新的例子。** |

**例子表 —— 第二版（按强度分级，p144）**

| Password | Strength | Acceptable |
|---|---|---|
| secret | Weak | No |
| password | Weak | No |
| password1 | Weak | No |
| aBcdEfg1 | Weak | No |
| qwertY12 | Weak | No |
| dJeZDip1 | Medium | Yes |
| SeagullHedgehog | Strong | Yes |
| SeagullHedgehogCatapult | Very strong | Yes |

> [!info] 建议复习原书图表：第 143 页 - 图 6.4 / 第 144 页 - 图 6.5
> 图 6.4：一个**密码安全强度计（password security meter）**，通过衡量"一个密码有多容易被破解"来帮助用户提供更安全的密码。
> 图 6.5：xkcd.com 的漫画，"Password strength is not as simple as it seems"。
> **核心结论**：**"密码强度"才是真正的需求，而"至少 8 位 + 至少一位数字 + 至少一个标点"只是实现那个需求的一种（且被证明不够好的）方案** —— 这正是第 5 章"过早绑定方案"的反面教材。

**本节总结（p145）**
> 团队从**一套看起来清晰简单的需求**，走到了**发现真实需求并没有那么显而易见**。
> **最初看起来是"用户要求的业务规则"的东西，结果只是"确保会员拥有安全密码"这个底层业务问题的一种可能解决方案。**
> 团队**识别了几种可能的方法，但推迟选择特定选项，直到他们对将使用什么方案了解更多**。并且**识别了一种团队可以用来从业务方获得有用反馈的策略**，这将帮助他们选择最合适的方案。

#### 6.3 Using tables to describe more complex requirements（p145）

- **涉及处理或转换数据的业务规则**在许多行业都很常见，这类数据**往往容易以表格形式表示和讨论**。
- 协作围绕一组表格例子可以简单到**在白板上写**或**打开一个电子表格**。

**案例：载入此前的 Frequent Flyer 航班（p145）**
```text
Story: Loading previous Frequent Flyer flights
As a new Frequent Flyer
I want my previous flights to be associated with my account
So that I can get more Frequent Flyer benefits sooner
```
> 背景：Flying High 推出特惠 —— **新会员加入时，他们在过去 90 天内完成的航班计入其 Frequent Flyer 积分**。Flying High 能找到每个人的历史航班记录，所以会员注册时这个新功能需要**识别符合条件的航班并相应计入积分**。
> 团队去找 **Fred（Frequent Flyer 计划经理）** 谈。

**表格的逐轮演化（p146-147，完整保留）**

**第 1 版 —— 只考虑时间（p146）**

| Flight Date | Eligible |
|---|---|
| 60 days ago | Yes |
| 100 days ago | No |

> 团队还同意 **90 天期限从午夜开始**。为了确保这条知识不丢失，**他们把它作为一条注释加在表格下方**。

**第 2 版 —— 加上航班号（p146）**

| 人 | 话 |
|---|---|
| Terri | **过去 90 天内的所有航班都符合条件吗？从来没有任何例外吗？** |
| Fred | 当然有**很多例外，但它们都相当明显**。例如，**只有 Flying High 的航班符合条件，合作伙伴或代码共享航班不算**。 |
| David | **我们如何区分 Flying High 航班和其他航班？** |
| Fred | **Flying High 航班的航班号以 "FH" 开头。** |

> [!note] 原文强调（p146）
> **这对团队来说是新闻。很多时候，对用户或业务人员来说显而易见的业务规则，对开发团队成员来说不那么显而易见。**

| Flight Number | Flight Date | Eligible | Reason |
|---|---|---|---|
| FH-99 | 60 days ago | Yes | |
| FH-87 | 100 days ago | No | Too old |
| OH-101 | 60 days ago | No | Not a Flying High flight |

**第 3 版 —— 加上航班状态（p146-147）**

| 人 | 话 |
|---|---|
| Terri | 好，让我们聚焦 Flying High 航班。**有没有哪些 Flying High 航班，即使在正确的时间段内，我们仍可能需要处理、但不符合条件的？** |
| Fred | **如果航班被取消了，它就不算。** |
| Bianca | **已预订但尚未发生的航班呢？** |
| Fred | **不算，你必须完成了一次飞行它才算。** |

| Flight Number | Flight Date | Status | Eligible | Reason |
|---|---|---|---|---|
| FH-99 | 60 days ago | COMPLETED | Yes | |
| FH-87 | 100 days ago | COMPLETED | No | Too old |
| OH-101 | 60 days ago | COMPLETED | No | Not a Flying High flight |
| FH-99 | 60 days ago | CANCELLED | No | Must be completed |
| FH-99 | In 5 days time | CONFIRMED | No | Must have taken place |

> [!note] 为什么需要新增一列（p146）
> 有了这些新规则，Bianca 可以给她的表**再加两个例子**。但**如果她想让它们说得通，她还需要加一个新列来表示航班的状态**。

**表格的局限（p147，承上启下）**
> **表格简单、直观、易用。对于可以用"明确定义的输入和输出"来描述的问题，它们创造奇迹。**
> **但有时候仅仅列出例子是不够的，表格化的、以数据为中心的方法有点过于刚性。对于更复杂的需求，或者不确定性更大的需求，我们需要多一点结构来引导我们的对话。**
> 接下来两节看 **Example Mapping** 和 **Feature Mapping**。

#### 6.4 Example Mapping（p147）

- **出处**：Example Mapping 由 **Matt Wynne** 首创（https://cucumber.io/blog/example-mapping-introduction/）。
- **定义**：一种**简单、低技术含量**的方式，让团队识别**最终将成为可执行规格说明中自动化场景的关键例子和反例**。它是**快速的、广度优先的**方法，**解释起来快、学起来容易**，并且在**把对话引向正确方向**上出奇地有效。
- **形式**：在 Example Mapping 会议中，团队**识别与一个 feature 相关的关键业务规则或约束**，并**为这些规则列出例子和反例**。用**彩色索引卡摆在大桌子上**，或**便利贴贴在墙上/白板上**。**分布式团队可以用远程白板工具如 Miro（https://miro.com）或 MURAL（https://mural.co），甚至 Skype 上的 Excel 或 PowerPoint。**

**四种卡片（Table 6.1，p148，必背）**

| Card | Description | Color |
|---|---|---|
| **User Story** | 正在讨论的 feature 或 User Story | **Yellow（黄）** |
| **Business rule** | 与该 User Story 相关的**约束或已知验收标准** | **Blue（蓝）** |
| **Example** | 该业务规则的**具体例子和反例** | **Green（绿）** |
| **Question** | **会议期间无法回答或确认的不确定性或假设** | **Pink（粉）** |

##### 6.4.1 Example Mapping starts with a User Story（p148）

- 会议以 **PO（或 BA）介绍正在讨论的 User Story** 开始。
- **记住：User Story 不是需求规格说明，而更像是对"一个需要解决的问题"的描述。**
- User Story 放在**板子顶部的黄色索引卡**上。

**本例的 User Story（图 6.6，p148，原样保留）**
```text
Earning Frequent Flyer points from flights
In order to improve customer loyalty
As an airline sales manager
I want travelers to earn Frequent Flyer points when they fly with us
```

**PO 事先已记下的验收标准（p148）**
```text
- Flights within Europe earn 100 points.
- Flights outside Europe earn 1 point per 10 km flown.
- Business flights earn an extra 50%.
```
> 团队讨论该 User Story、提问，并**试图识别与该 story 相关的关键业务规则或约束**。**BA 或 PO 可能在会前已经以验收标准的形式记下了其中一些。**
> 团队**先把这些验收标准作为业务规则写在蓝卡上，放在 User Story 下方**（图 6.7）。

##### 6.4.2 Finding rules and examples（p149）

- 接着团队**讨论这些规则，并为每条规则要一个例子**。
- **例子常用一个以 "The one where ..." 开头的短语来描述。**

> [!note] "Friends episode notation"（p149，有趣且要记）
> 这个记法**最初由 Daniel Terhorst-North 描述**，被称为 **"Friends episode notation"（《老友记》剧集命名法）**，得名于 90 年代同名电视剧。
> 据 Terhorst-North 说，**用过的第一个例子是 "the one where Joey gets his head stuck in a turkey"（乔伊把头卡在火鸡里的那一集）**。

**本例的例子（p149，图 6.8）**
- `"the one where Tara flies economy from Paris to Berlin"` → 对应"欧洲内航班赚 100 分"
- `"the one where Tara flies economy from London to New York"` → 对应"欧洲外航班每 10 km 赚 1 分"
- `Betty flies business from Paris to Berlin => 150 pts` → 对应"商务航班额外 50%"

**例子卡的写法（p149）**
> 你可以在例子卡上加**你需要的任意多细节**，但**通常最好保持它们轻量、简洁**。
> - 如果**结果不明显**，你可以**在卡上用一个箭头（=>）记下结果**；
> - 你也可以**用项目符号**来表示**涉及多个输入或步骤**的例子。

##### 6.4.3 Discovering new rules（p150）

- 团队用这些例子**提问并寻找反例**。他们问以 **"What if ... ?"、"Is this always the case?"、"Are there any examples where this rule does not apply?"** 开头的问题。
- 例：第三条关于商务航班的规则需要澄清 —— **旅客坐商务航班总是赚 150 分吗？** 为澄清这点，可以**再加一个例子：Betty 坐商务舱从巴黎飞香港**。
- **这些问题也能导致发现新规则。** 例：**这些积分规则适用于所有航班吗？还是所有客户？** 这些问题让 PO 想起另一条规则：**Silver Frequent Flyer 会员多赚 25% 积分**。

**新增的规则与例子（p150，图 6.9）**
- 新蓝卡规则：**Silver Frequent Flyer members earn an extra 25%**
- 新绿卡例子（用项目符号表示多个输入）：
  ```text
  - Silvia is a Silver Frequent Flyer
  - Silvia flies economy from Paris to Berlin
  => 125 pts
  ```

> [!tip] 发现的新规则可能超出原 story 的范围（p150）
> **有时这些新规则可能超出原始 story 的范围。这可以帮助澄清 story 的范围，并把 story 切成可管理的块。**
> 例：团队可能决定**把 Frequent Flyer 等级状态留给一个独立的 story**，先只聚焦普通客户。

##### 6.4.4 Surfacing uncertainty（p150）

- **不能立即回答的问题记为粉卡（pink cards）。**
- 例：关于 **"flights within Europe" 的范围** —— 它**只包括欧盟（EU）内的国家**，还是**也覆盖属于欧洲经济区（EEA）的国家如挪威**，还是有别的定义？
- **问题卡可以加在地图上的任何位置**；有时加在**触发它的那个例子或规则附近**合理，有时则**简单地归组到地图的一侧**（图 6.10）。
- 另一些问题可能需要 **PO 去咨询其他利益相关者**，或团队需要**做一些研究或实验**。例：**Frequent Flyer 会员可以用他们赚的积分购买航班；那么他们是否也应该在用积分购买的航班上赚取积分？** —— 这时 **PO 需要去和市场部确认**。

> [!warning] 关键操作原则（p151）
> **问题卡帮助保持对话流动。如果你遇到不知道的东西，不要陷入对它的讨论；简单地记下这个问题然后继续！**

**完成的 Example Map（图 6.11，p152）**

| 类型 | 卡片 |
|---|---|
| User Story（黄） | `Earning Frequent Flyer points from flights / In order to improve customer loyalty / As an airline sales manager / I want travelers to earn Frequent Flyer points when they fly with us` |
| Business rules（蓝） | `Flights within Europe earn 100 points`、`Flights outside Europe earn 1 point every 10 km`、`Business flights earn an extra 50%`、`Silver Frequent Flyer members earn an extra 25%` |
| Examples（绿） | `The one where Tara flies economy from Paris to Berlin`、`The one where Tara flies economy from London to New York`、`Betty flies business from Paris to Berlin => 150 pts`、`- Silvia is a Silver Frequent Flyer / - Silvia flies economy from Paris to Berlin => 125 pts`、`The one where Betty flies business from Paris to Hong Kong` |
| Questions（粉） | `Does this only include flights in the European Union?`、`Do flights purchased with points earn points?` |

##### 6.4.5 Facilitating an Example Mapping session（p151）

| 要点 | 说明 |
|---|---|
| ** facilitator（引导者）** | **有一个人来引导 Example Mapping 会议常常是有用的，尤其当你还不熟悉这项技术时。很容易陷进对话里而忘记记录规则和例子。** |
| **时长** | **Example Mapping 会议应该相当短；25–30 分钟通常足够走完一个 story。** |
| **timebox + 投票** | 一个有用的技术是**给会议设时间盒，并在时间盒结束时让团队成员投票**：他们是否**已经获得了足够的对该 story 的理解可以开工**，还是**需要再来一次会议**。 |
| **定位** | Example Mapping 是**在相对表面的层次上发现和讨论关键业务规则、例子和反例的极好技术**。它是**非常广度优先**的方法，能帮团队**在短时间内覆盖大量地面，而不陷入每个例子的细枝末节**。 |
| **与 Formulate 阶段的分工** | **团队在 Formulate 阶段才去看每个例子的细节，那时他们把关键例子变成 Given...When...Then 场景。** |
| **局限 / 什么时候用 Feature Mapping** | **对于更复杂的需求，如涉及工作流、用户旅程或数据转换的需求，许多团队发现另一种技术更有用** —— **Feature Mapping**。 |

#### 6.5 Feature Mapping（p153）

- 与 Example Mapping 类似，Feature Mapping 是一种**简单、低技术含量**的方式，让团队**发现、探索并深入理解客户需要的 feature**。
- **在 Feature Mapping 会议中，团队走查"一个 feature 应该如何工作"的具体例子，把这些例子分解成步骤和有形的业务结果。**
- **对许多领域，更详细地映射出这些例子能帮助团队成员发现边缘情况、冲出假设、并识别不确定性。**

**六种卡片（Table 6.2，p153-154，必背）**

| Card | Description | Color |
|---|---|---|
| **User story** | 正在讨论的 feature 或 User Story。**Feature Mapping 既适用于高层需求（feature 或 epic 级别），也适用于更细的需求** | **Yellow（黄）** |
| **Business rule** | 与该 User Story 相关的约束或已知验收标准 | **Blue（蓝）** |
| **Example** | 该业务规则的具体例子和反例 | **Green（绿）** |
| **Step** | **每个例子被分解成若干步骤**，放在黄卡上。**步骤可以表示用户执行的任务或动作，也可以是前置条件或输入值** | **Yellow（黄）** |
| **Consequence** | **例子的最后一个或几个步骤代表预期的结果或产出。**我们常在后果卡顶部**用一个箭头标记** | **Mauve（淡紫）** |
| **Question** | 会议期间无法回答或确认的不确定性或假设 | **Pink（粉）** |

> 例子（表 6.2 右侧示例）：User story = `Canceling an existing booking`；Business rule = `Bookings made with points can only be refunded in points`；Example = `The one where Fiona cancels a booking made with Frequent Flyer points`；Steps = `Tara books a flight from London to New York for 500 points` / `Tara chooses to cancel her flight`；Consequence = `=> Tara's account is credited with 500 Frequent Flyer points`；Question = `What if Tara books with points and cash?`

> [!tip] 别被卡片种类吓到（p154）
> **如果一开始觉得要吸收的东西太多，别担心。并非每张卡都会用在每个 Feature Map 里，上下文会让每张卡的用途相当清楚。颜色只是约定，为了让地图一眼就能看懂。实践中，团队常常将就用手头现有的任何颜色。**

##### 6.5.1 Feature Mapping begins with an example（p154）

- **Feature Mapping 可以从一个 feature 或一个 User Story 开始。** 本例从一个相当大的 feature 开始：**我们希望旅客能通过在线预订系统快速轻松地修改他们的预订，而不必与呼叫中心的任何人交谈**（图 6.12）。
- **开始任何需求发现工作坊的好方式是用一个故事（story）。** PO **带着团队走查一个具体的、端到端的例子**：用户会如何使用这个 feature。

**本例的开场故事（p154，原样保留）**
> Tara（一位旅客）预订了**周一**从伦敦飞纽约的航班。但出了点事，现在她必须把行程**往后推几天**。她**在线查看了自己的预订**，决定把它**改到接下来的那个周三**。**机票在同一价格档位，所以没有额外费用。**

> [!note] 为什么用故事开场（p154）
> **像这样的故事让参与者更容易与用户产生共鸣，并思考他们真正想达成什么。**
> **它们刻意不是穷尽的，因为它们的目标是引发提问。** 例：**如果机票不在同一价格档位会怎样？如果所有航班都满员会怎样？**
> **这些问题在工作坊中扮演重要角色，帮助参与者探查需求并冲出歧义或假设。**
> **这些故事可以当场讲，也可以由 PO 或 BA 提前准备。许多团队发现提前准备更容易，能为团队节省时间，并帮助确保故事详细且精确。**

##### 6.5.2 Examples are broken into steps（p154）

- 在 Feature Mapping 中，我们可以**先列出我们知道的业务规则，然后为每条规则走查例子**（就像 Example Mapping 那样）；**或者**，我们可以**从一个具体例子开始，用步骤和结果去探索已知的业务规则和约束，并发现新的**。
- **第二种方式对涉及用户旅程的需求常常运作良好**，因为它**帮助人们聚焦更大的图景，而不陷在特定规则的细节里**。

> [!note] 步骤（Steps）是关键（p155）
> **步骤是 Feature Mapping 的关键部分。步骤卡可以表示前置条件或输入数据、用户旅程中的步骤、用户采取的行动、或工作流中的不同节点。**
> **虽然例子是极好的对话开场白，但把例子分解成步骤能把对话带得更远。步骤帮助我们发现重要的变体和边缘情况，并识别不同的用户旅程或信息流。**

**本例的四步（p155，图 6.13）**
```text
Example: The one where Tara changes her flight to another date
Steps:
  1. Tara books a flight from London to New York on Monday
  2. Tara asks to modify the date of her trip to Wednesday
  3. Tara reviews available seat options
  4. Tara picks a seat in the same price category
```

> [!warning] 每个例子必须有后果（p155）
> **但例子到这里并没有结束。在 Feature Map 中，一个例子总是有一个我们想要达成的目标或结果。或者用 Feature Mapping 的术语说：每个例子都导向至少一个 consequence（后果）。**
> 本例的后果：**Tara 的预订被更新到新日期，且没有额外费用**（`=> Booking updated (no additional cost)`，图 6.14）。

##### 6.5.3 Look for variations and new rules（p155）

- 以这个例子为起点，团队**寻找替代的流程和结果**。他们**对每一步提问**，问诸如 **"这里还可能发生什么？为什么这个细节重要？我们可能预期还有什么其他结果？"**
- 有些问题会**导向新的业务规则和例子**。例：**新座位与原座位同价，所以没有额外费用；但如果新座位更贵呢？或者更便宜呢？**

**发现的新规则与例子（p156-157，图 6.15 / 6.16）**

| Rule（蓝） | Example（绿） | 变体步骤 | Consequence（淡紫） |
|---|---|---|---|
| `There is no extra charge for equivalent seats` | `The one where Tara changes her flight to another date` | `Tara picks a seat in the same price category` | `=> Booking updated (no additional cost)` |
| `Traveler pays the price difference for more expensive flights` | `The one where the new flight is more expensive` | `Tara picks a seat in a more expensive price category` / `Tara pays the price difference of $100` | `=> Booking updated` |
| `Traveler is refunded the price difference for cheaper flights` | `The one where the new flight is cheaper` | `Tara picks a seat in a less expensive price category` | `=> Refund of the price difference is issued` / `=> Booking updated` |

> [!note] 两个要点
> 1. **第二行中的箭头表示：例子这一部分的步骤与上一行相同**（避免重复写步骤卡，图 6.15）。
> 2. **其他变体可能导致额外的或不同的后果。** 例：如果 Tara 选了更便宜航班的座位，**她需要收到差额退款**。我们可以通过**包含一个额外的后果卡**来凸显这个需求（图 6.16）。**一个场景可以有不止一个后果。**

##### 6.5.4 Look for alternate flows（p156）

- **Feature Mapping 非常擅长发现并讨论流程或用户旅程中的变体。发现这些流程的最佳方式是把每一步看成"这里还可能发生什么？"**
- 例：当 Tara 在新出行日查看座位选项时，一个问题是 **"如果没有可用座位怎么办？"** 此时，**为了让我们的常客满意，我们需要提议退款，或者对 Frequent Flyer 会员提议等额 Frequent Flyer 积分的credit**。

**两条替代流程（p156-157，图 6.17 / 6.18）**

| Rule | Example | Steps | Consequence |
|---|---|---|---|
| `If no flights are available, traveler is proposed a refund` | `The one where there are no flights left and Tara wants a refund` | `There are no available flights left` / `Tara is proposed a refund` / `Tara wants a refund` | `=> Refund issued` / `=> Booking cancelled` |
| `Frequent Flyer members can ask for a refund in Frequent Flyer points` | `The one where Fiona wants a voucher instead of a refund` | `Fiona is proposed a refund or a credit in Frequent Flyer points` / `Fiona wants a Frequent Flyer point credit` | `=> Fiona's account is credited in Frequent Flyer points` / `=> Booking cancelled` |

> 注意：**第二个变体引入了一个新 persona —— Fiona，她是 Frequent Flyer 会员。**

##### 6.5.5 Grouping related flows and recording uncertainty（p157）

- **对更大的 Feature Map，有些团队发现按主题或更高层功能给业务规则分组很有用。**
- 例：**"modify an existing booking" 这个 feature 到目前为止发现的所有流程，可以归为两类**：① **旅客成功修改了他们的预订**；② **没有可用座位，所以旅客得到退款**。
- **我们可以视觉上用蓝卡规则来给流程分组，常常给文字加下划线以强调这是一组相关规则的标题。**
- **和 Example Mapping 一样，我们有时想记录不确定性或假设。问题写在粉卡上，其作用与 Example Mapping 中相同。**

**完成的 Feature Map（图 6.19，p158）**

| 分组（蓝卡，加下划线） | 规则（蓝） | 例子（绿） | 后果（淡紫） |
|---|---|---|---|
| **Updating an existing booking** | `There is no extra charge for equivalent seats` | `The one where Tara changes her flight to another date` | `=> Booking updated (no additional cost)` |
| | `Traveler pays the price difference for more expensive flights` | `The one where the new flight is more expensive` | `=> Booking updated` |
| | `Traveler is refunded the price difference for cheaper flights` | `The one where the new flight is cheaper` | `=> Refund of the price difference is issued` / `=> Booking updated` |
| **Refunding a booking** | `If no flights are available, traveler is proposed a refund` | `The one where there are no flights left and Tara wants a refund` | `=> Refund issued` / `=> Booking cancelled` |
| | `Frequent Flyer members can ask for a refund in Frequent Flyer points` | `The one where Fiona wants a voucher instead of a refund` | `=> Fiona's account is credited in Frequent Flyer points` / `=> Booking cancelled` |
| Question（粉） | `Can Tara rebook on a partner airline flight?` | | |

**Feature Mapping 的其他用法与优势（p159）**
- **对前端应用**，团队成员可能探索**用户为达成业务目标与应用的各种交互方式**；**对后端应用**，他们可能看**数据应如何流经系统**，或**需要照顾哪些不同类型的输入**。
- **Feature Maps 不只是用于小而聚焦的 User Story。它们也能非常有效地在高层次使用，用来讨论更大的 feature 或用户旅程。** 这能帮业务利益相关者**看到并讨论一个大型 feature 或 epic 需要达成的主要流程或结果**。**每张卡甚至可能包含更详细的业务规则，这些规则可以在后面用 Example Mapping 或例子表格更详细地探索。**
- **Feature Maps 也很容易转换成高质量、高度可读的验收标准**（下一章会看到）。**这使它们成为 BDD 新手团队、或正在发现一个新领域/复杂领域的团队的不错选择。**

#### 6.6 OOPSI（p159）

- **出处**：OOPSI 由 **Jenny Martin 和 Pete Buckney** 创建（http://mng.bz/m2X4）。
- **含义**：**O**utcome, **O**utputs, **P**rocess, **S**cenarios, **I**nputs。
- **定位**：BDD 家族中另一个有用的协作发现实践，**和 Feature Mapping / Example Mapping 一样，是让团队在 Three Amigos 会议中协作的极好方式**，在他们把例子变成更正式的 Gherkin 场景之前。
- **与 Feature Mapping 的方向差异**：Feature Mapping 是**从流程和例子出发、一路走向每个流程末尾的后果/结果**；**OOPSI 反过来做**：**先识别最高价值的结果（outcomes），然后反向识别对这些结果有贡献的最高价值输出（outputs），然后找到说明并澄清需要做什么的例子和场景。**

**一次遵循 OOPSI 模型的 Three Amigos 会议通常包含五步（p159）**
1. **Outcome**
2. **Outputs**
3. **Process**
4. **Scenarios**
5. **Inputs**

##### 6.6.1 Outcomes（p159）

- **Outcome 指我们需要解决的问题**，通常**对应于 Three Amigos 会议中讨论的 feature 或 User Story**。

```text
Book a flight with Frequent Flyer points
In order to travel to my destination and save some money
As loyal Flying High customer
I want to book a flight using my Frequent Flyer points
```

##### 6.6.2 Outputs（p160）

- **任何 feature 的价值来自它能产生的影响和它产出的输出（outputs）。** 用 OOPSI 模型，我们**先思考该 feature 产出的具体输出**。
- **输出既包括"一切顺利时我们期望发生的"，也包括"出问题时应该发生的"。**

**本例的输出清单（p160，原样保留）**
```text
- The new ticket should be issued.
- A "ticket purchased" message is published.
- A confirmation email should be sent to the frequent flyer.
- The frequent flyer's point balance should be updated.
- If the frequent flyer doesn't have enough points, an appropriate error message
  should be displayed.
```

> [!note] 为什么讨论输出有价值（p160）
> **讨论一个 feature 的输出是深入理解底层需求的极好方式，尤其是当我们用一些具体例子来说明每个输出时。**
> 例：**客户预订时会收到确认邮件吗？它长什么样，提供什么信息？**

##### 6.6.3 Process（p160）

- 下一步是**定义把你带到你的结果的流程**。这部分**与我们在 Feature Mapping 中所做的非常相似** —— 定义**导向各种后果的步骤**。
- **我们通常从最重要的输出开始**，尽管**在许多情况下同一个流程会导向若干相关输出**。

**本例的流程（图 6.22，p161）**
```text
Search flights → Select eligible flight → Confirm seat availability → Confirm purchase using points
   → 产出：New ticket issued / "Ticket Purchase" message published / Frequent Flyer points balance updated
```

##### 6.6.4 Scenarios（p161）

- **像这样一个简单的流程会遗漏很多边缘情况和细微变体。下一步帮我们识别它们。**
- 在 Scenarios 步骤中，团队**提出各种说明"流程中不同走向"的场景**。
- **在 OOPSI 中，"scenarios" 这个词既可以指业务规则或约束，也可以指需要考虑的边缘情况的例子。**

**本例的场景（图 6.23，p161）**
```text
- The one where Fred can book his flight successfully
- The one where Fred has insufficient points
- The one where the flight has no more eligible seats
- Flights can be purchased at a rate of 10 Frequent Flyer points per dollar
```

> [!note] 为什么要把"隐含的东西"写成场景（p161）
> 例：**一班航班上可以用 Frequent Flyer 积分购买的座位数量有限**，所以当旅客选择航班时，**我们需要检查是否还有足够的合格座位**。
> 这一点**隐含地出现在图 6.22 的流程图中**，但**通过把它记为一个场景，我们可以探索它可能如何发生、以及当它发生时我们应该做什么**。

##### 6.6.5 Inputs（p161）

- **上一步中找到的有些场景会不言自明，但常常添加一些具体例子或数据会让事情清楚得多。在 OOPSI 模型中，我们把这些具体例子和数据称为 inputs。**
- **表格常常是表示我们的 inputs 的便利格式。**

**Table 6.3 —— 表格化的航班购买规则例子（p162，原样保留）**

| Point Balance | Flight | Cost | Available FF Seats | Purchase successful | Cost in Points | New Point Balance |
|---|---|---|---|---|---|---|
| 5,000 | London to Paris | $450 | Yes | Yes | 4,500 | 500 |
| 5,000 | London to Athens | $650 | Yes | No | | 5,000 |
| 5,000 | London to Paris | $450 | No | No | | 5,000 |

> [!warning] 语料中的表格抽取存在重复/乱序（标注）
> 第 162 页 Table 6.3 的抽取文本出现了**表头与数据的重复与错位**（例如 "London to Athens / $650 / Yes / 5,000" 与 "5,000 / 5,000 / 5,000 / London to Paris / London to Paris / $450 / $650 ..." 交错）。**上表是按语义还原后的三行数据；原始抽取文本的列序有乱，标注为语料抽取问题，非原书错误。**
> 核心逻辑：**5,000 积分余额、$450 的巴黎航班、有可用积分座位 → 购买成功，花费 4,500 积分（$450 × 10 分/美元），新余额 500**；**$650 的雅典航班需要 6,500 积分 > 5,000 → 失败，余额不变**；**无可用积分座位 → 失败，余额不变**。

**图 6.24（p162）** 展示了完整的 OOPSI 模型：**从 Outcome 和 Outputs 步骤开始，反向推到 Scenarios 和 Inputs 步骤。**

**第 6 章 Summary（p162）**
- **你可以用围绕具体例子和业务规则的对话，来建立对用户需求的更深理解。**
- **你可以相当有效地用表格来描述输入和预期结果的变体**，并就**可能发生的各种边缘情况**展开对话。

### 第 7 章 From examples to executable specifications（p164）

> [!abstract] 本章主线
> 上一章用**对话**得出例子；本章把这些例子**清楚、精确地表达出来**，以便把它们变成 **可执行规格说明**和 **活文档**（图 7.1）。
> 本章目标：让**开发者、BA、测试者和其他感兴趣的团队成员**对"如何读写可执行规格说明"建立**扎实的共享理解**，从而**让自动化变得容易**。
>
> **四条核心实践（p164-165，必背）**
> 1. BDD 从业者把具体例子表达为 **executable scenarios**，使用**半结构化的 Given...When...Then 格式**，对**利益相关者和团队成员都易读**。
> 2. 这个格式**可以用 Cucumber 或 SpecFlow 等 BDD 工具自动化**。
> 3. **表格**可用于**把若干相似例子更简洁地合并进单个场景**，或**更简明地表达测试数据或预期结果**。
> 4. 有经验的 BDD 从业者**谨慎地写好他们的场景步骤**，提供**足够的细节让场景有意义**，但**不要多到让场景的核心业务目标难以找到**。
> 5. 场景**组织在 feature 文件中**，并**可以用标签标注**以指示**跨功能关注点**并**协调测试执行**。

> [!note] 为什么"熟悉记法"很重要（p165）
> **重要的是每个人都要对这些场景所用的记法和结构感到自在**；这样团队成员才能**聚焦讨论需求，而不被你用来表达它们的形式分散注意力**。
> **如同任何语言，有一些反复出现的常见模式和结构（可以说是 idioms／惯用语）**，它们能帮你**更流利地表达你的想法**。

**本章六个要点概览（p178，图 7.3）**
1. **The examples come from conversation.**（例子来自对话）
2. **You can formalize them as scenarios.**（你可以把它们形式化为场景）
3. **The scenarios are executed as part of the build process.**（场景作为构建流程的一部分被执行）
4. **The scenarios become part of the living documentation.**（场景成为活文档的一部分）

#### 7.1 Turning concrete examples into executable scenarios（p165）

**核心概念（p165-166）**：你可以**把重要的具体例子表达成一种形式，它既对利益相关者可读，又可作为你自动化测试套件的一部分执行**。

> [!note] 关键收益（p166，原文）
> **你将用用户的母语编写可执行规格说明，并产出"不是以类和方法为术语、而是以利益相关者请求的 feature 为术语"报告成功或失败的测试结果。**
> **利益相关者将能够看到他们自己的话出现在活文档中**，这**在提升他们"你已经理解他们的问题"的信心方面有奇效**。
> **这正是 Cucumber 这类 BDD 工具带来的东西。**

**形式化来源（p166）**：**Dan North 在 2000 年代中期为这些场景定义了一个规范形式（canonical form）**，围绕简单的 **Given...When...Then** 结构构建，**此后被 BDD 从业者广泛采用**。

**第一个例子（p166，原样保留）**
```gherkin
Feature: Earning Frequent Flyer points from flights
  Scenario: Flights within Europe earn 100 points
    Given Tara is a Frequent Flyer traveler
    When she completes a flight between Paris and Berlin
    Then she should earn 100 points
```
> 来源：Example Map 中的第一个业务规则 "Flights within Europe earn 100 points."，其例子是 "The one where Tara flies economy from Paris to Berlin."（图 7.2）。
> （该文件位于示例项目的 `src/test/resources/features/frequent_flyer/earning_points` 目录下的 `earning_points_from_flights.feature`。）

> [!note] 多语言支持（p167，重要）
> 虽然这个例子比自由文本段落**稍微程式化一点**，**你仍然在说利益相关者的语言**。稍加练习，利益相关者很快就能对这个格式足够自在，能够**提出并讨论**这样的例子。
> **当利益相关者的母语不是英语时，这种方法同样有效 —— 你可以用任何语言写这样的场景。** 法语示例（原样保留）：
> ```gherkin
> #language: fr
> Fonctionnalité: Gagner des points Frequent Flyer en completant des vols
>   Scénario: Les vols en Europe valent 100 points
>     Etant donné que Tara est un member du programme Frequent Flyer
>     Quand elle complete un vol entre Paris and Berlin
>     Alors elle devrait gagner 100 points
> ```
> 像这样的场景**不只非技术人员可读，它们也是可执行的**。**Cucumber 和 SpecFlow 等 BDD 工具能读取并执行这些场景，以验证你的应用行为并生成有意义的测试报告。**

#### 7.2 Writing executable scenarios（p168）

- **Gherkin 是 Cucumber 以及绝大多数基于 Cucumber 的 BDD 工具使用的语言**，包括 **SpecFlow（.NET）**、**Behave（Python）** 等。**另一个较老的基于 Java 的工具 JBehave 也使用非常相似的格式。**
- **场景存储在简单的文本文件中，并按 feature 分组。这些文件顺理成章地被称为 feature files。**

##### 7.2.1 A feature file has a title and a description（p168）

```gherkin
Feature: Earning Frequent Flyer points from flights
  In order to improve customer loyalty
  As an airline sales manager
  I want travelers to earn frequent flyer points when they fly with us

  Scenario: Flights within Europe earn 100 points
    Given Tara is a Frequent Flyer traveler
    When she completes a flight between Paris and Berlin
    Then she should earn 100 points

  Scenario: Flights outside Europe earn 1 point every 10 km
    Given the distance from London to New York is 5500 km
    And Tara is a Frequent Flyer traveler
    When she completes a flight between London and New York
    Then she should earn 550 points
```

**Feature 标题的建议（p168-169，Dan North）**

> [!note] Dan North 建议：**标题应描述一个用户或利益相关者想要执行的活动**。
> **这使工作更容易被界定（contain），范围更容易被钉死（nail down）。**

| 好标题 | 坏标题 |
|---|---|
| **"Earning Frequent Flyer points from flights"** —— 一个**相对界定良好的用户活动**；当它被实现时，Frequent Flyer 会员将能在飞行时赚积分 | **"Frequent Flyer point management"** —— 可能还包括**当会员在合作伙伴公司消费时奖励积分、让会员查看当前积分状态**等等 |

**Feature 描述（p169）**
- 除标题外，**包含一个 feature 的简短描述是个好主意**，这样读者能理解**该文件所包含场景背后的底层业务目标和背景**。
- **标题和第一个场景之间的任何文本都被视为 feature 描述。**

> [!tip] 与工具集成（p169）
> **如果你用 Agile 软件管理工具、甚至 JIRA 这样的问题跟踪系统来电子化存储 feature 描述，你可以配置 Serenity BDD 等报告工具从这些系统抓取该信息并显示在测试报告中**（第 16 章会讲怎么做）。

##### 7.2.2 Describing the scenarios（p169）

```gherkin
Scenario: <a title>
```

| 要点 | 说明 |
|---|---|
| **标题很重要** | 与 BDD 中大多数事情一样，**良好的沟通至关重要**。场景标题应当**用一个简短的、陈述式的句子**概括**这个例子的特别之处**，**有点像一本书的副标题** |
| **在报告中的关键作用** | 场景标题**让活文档报告更易读、更易导航**。**有一份简明的场景标题列表，能让人更容易理解某个 feature 应该做什么，而不必去研读 Given...When...Then 文本的细节**；也**让测试挂掉时更容易隔离问题** |
| **Matt Wynne 的建议（重要）** | **在标题中概括场景的 Given 和 When 部分，避免包含任何预期结果。** 因为**场景基于真实的业务例子，上下文和事件通常相对稳定，但预期结果可能随着组织变化和演进其经营方式而改变**（出处：Matt Wynne and Aslak Hellesøy, *The Cucumber Book*, Pragmatic Bookshelf, 2012） |

**场景描述（Gherkin 允许在场景标题后补充描述，p169-170）**
```gherkin
Scenario: Flights outside Europe earn points based on distance traveled
Normal flights earn 1 point every 10 km
  Given the distance from London to New York is 5500 km
  And Tara is a Frequent Flyer traveler
  When she completes a flight between London and New York
  Then she should earn 550 points
```
> **场景标题之后、第一个 Given 之前的任何内容都被视为描述。**
> **这是添加关于业务规则或计算的额外细节的极好方式，因为这些额外文本会作为活文档的一部分出现。**

##### 7.2.3 The Given . . . When . . . Then structure（p170）

```text
Given <a context>
When <something happens>
Then <we expect some outcome>
```

> [!note] 为什么这个格式好（p170）
> 这是一个**简单却出奇地通用**的格式。它帮你**清晰地定义测试的上下文、被测的动作、以及预期结果应该是什么**。它还帮你**聚焦在"需求意图达成什么"上，而不是"它将如何达成"上**。

| 关键字 | 作用 | 详解（p171-172） |
|---|---|---|
| **Given** | **Preconditions and/or inputs** —— 描述测试的**前置条件** | **它建立测试需要的任何测试数据，并通常把应用置于正确的测试前状态**。**典型包括创建任何所需测试数据，或对 Web 应用而言登录并导航到正确的页面。有时一个 Given 步骤可能纯粹是信息性的，用于提供某种上下文或背景，即便测试实现中不需要任何动作。** |
| **When** | **The action under test** —— 描述你**想要测试的主要动作或事件** | 可以是**用户在网站上执行某个动作**，也可以是**某个其他非 UI 事件**，如**处理一笔交易或处理一条事件消息**。**这个动作会产生某种被观察到的结果，你将在 Then 步骤中验证它。** |
| **Then** | **The expected outcome** —— 把**观察到的结果或系统状态**与**你期望的**做比较 | **结果应当回接到你期望从这个场景所属的 story 或 feature 中获得的业务价值。** |

**Given 的两条平衡原则（p171，必背）**

> [!warning] 别太多，也别太少
> - **你应当小心只纳入与场景直接相关的前置条件。太多的 Given 会让读者更难确切知道场景工作需要什么，并会让场景更难维护。**
> - **但那些本应出现在 Given 步骤中却没有的前置条件，实际上就是假设，它们会在以后导致误解。**

**判断示例（p171-172）**

| 场景片段 | 该不该放进 Given？ | 理由 |
|---|---|---|
| `Given Tara is a Frequent Flyer traveler` | ✅ **该** | 如果这个 feature **只适用于 Frequent Flyer 会员**（非会员改签可能被收费），那么**在 Given 步骤中提到这个事实很重要** |
| `And Tara has logged on to the Frequent Flyer app using tara@email.com` | ❌ **不该** | 这与场景中的**业务逻辑没有直接关系**。此外，**如果 Tara 是常旅客，那么我们可以安全地假设她需要登录才能改签航班**，所以**这个 Given 不应被包含** |

**第一个案例（p171，原样保留）**
```gherkin
Scenario: Change a flight to another date
  Given Tara has booked the following flight:
    | Departure | Destination | Date       | Class   |
    | London    | New York    | 13-01-2020 | Economy |
  When Tara updates the flight date to 15-01-2020
  Then there should be no additional charge
  And the booking should be updated to the following:
    | Departure | Destination | Date       | Class   |
    | London    | New York    | 15-01-2020 | Economy |
```
> 问题：**我们遗漏了一些关于"Tara 是谁"的上下文。** 修正后加上 `Given Tara is a Frequent Flyer traveler`。

##### 7.2.4 Ands and buts（p172）

- **前面任何一种步骤都可以用 and 扩展。Gherkin 也允许你使用同义词 but。**
- **从技术上讲，BDD 工具认为任何以 And 或 But 开头的步骤等同于它前面那个不是 And/But 的步骤。主要目标是让场景读起来更容易。**

> [!tip] 保持简洁、聚焦（p172-173）
> **保持 Given...When...Then 子句简洁、聚焦通常是个好习惯。如果你很想把两个条件放在同一步骤里，考虑把它们拆成两个单独的步骤。这会让场景更易读，并给开发者在场景之间复用步骤的更多自由。**

**拆分示例（p173，原样保留）**

❌ 合并版：
```gherkin
Scenario: Earning extra points in a bonus flyer period
  European flights earn 50 extra points during bonus flyer periods
  Given Tara is a Frequent Flyer traveler
  When she flies from London to Paris in a 'Bonus Flyer' period
  Then she should earn 100 points and 50 bonus points
```

✅ 拆分版（推荐）：
```gherkin
Scenario: Earning extra points in a bonus flyer period
  European flights earn 50 extra points during bonus flyer periods
  Given Tara is a Frequent Flyer traveler
  When she flies from London to Paris in a 'Bonus Flyer' period
  Then she should earn 100 points
  And she should earn 50 bonus points
```

> [!note] 拆分版的三点优势（p173）
> 虽然**稍长一些**，但**每个步骤聚焦于问题的某个特定方面 —— 如果什么东西坏了，或者需求变了，更容易看出需要改什么**。此外，**复用更容易** —— 步骤 1 和 2 也用在其他场景里，所以**复用它们能简化测试的编写和维护**。

##### 7.2.5 Comments（p173）

```gherkin
# This feature is really important for the Marketing team
Feature: Earning Frequent Flyer points from flights
  In order to improve customer loyalty
  As an airline sales manager
  I want travelers to earn frequent flyer points when they fly with us
  Scenario: Flights within Europe earn 100 points
    # Given Tara is a Frequent Flyer traveler
    When she completes a flight between Paris and Berlin
    Then she should earn 100 points
```

- **用 `#` 开头插入注释或注释掉一行。注释可以出现在场景中的任何位置**，常用于**给其他开发者留技术说明**或**临时注释掉一个步骤**。

> [!warning] 关键区别（p174）
> **与你前面看到的叙述性和描述性文本不同，注释不是活文档的一部分。它们不出现在报告中，因此对利益相关者的沟通价值有限。**
> **因此，除了临时注释掉一个步骤之外，注释应当克制使用。**

#### 7.3 Using tables in scenarios（p174）

> [!note] 出发点（p174）
> **场景就像应用代码：你写的时候就应该带着"让可读性和维护变得容易"的意图。如果你把场景用作活文档，它们很可能比开发项目本身活得久得多**，确保它们**将来容易理解和更新**很重要。
> **一种不做这件事的方式是在场景里包含大量重复文本。在编程中，重复是可维护代码最坏的敌人之一，这同样适用于场景。**
> 但如果只用前面讨论过的 Given...When...Then 记法，**有时很难避免充满重复文本的、过于啰嗦的场景**。接下来看如何用表格避免重复、提升可读性、让维护更容易。

##### 7.3.1 Using tables in individual steps（p174）

**案例：家庭成员之间转账积分（p174-175）**

❌ 不用表格（大量重复与杂乱）：
```gherkin
Scenario: Transfer points between family members
Given Danielle and Martin are family members
And Danielle's account has 100000 points and 800 status points
And Martin's account has 50000 points and 50 status points
When Martin transfers 40000 points to Danielle
Then Martin should have 10000 points and 50 status points
And Danielle should have 140000 points and 800 status points
```

✅ 用表格（推荐）：
```gherkin
Scenario: Transfer points between family members
    Given Danielle and Martin are family members
    And they have the following accounts:
      | owner     | points | status points |
      | Danielle  | 100000 | 800           |
      | Martin    | 50000  | 50            |
    When Martin transfers 40000 points to Danielle
      | owner    | points | status points  |
      | Danielle | 140000 | 800            |
      | Martin   | 10000  | 50             |
```

> [!warning] 原文此处有一处值得注意（p175，保留原样）
> 上面 `Then` 部分在原文中**并未显式写出 `Then the accounts should be as follows:` 这一行**，而是直接把表格跟在 `When` 后面。**这是原文排版的一个不完整之处（对照 7.5 节 Listing 7.3 中同类写法是有 `Then the accounts should be as follows:` 的）**。按语义，表格应归属于一个 `Then` 步骤。**标注为原文不一致。**

**表格的三种用法（p175）**

| 用法 | 示例 |
|---|---|
| **① 表示一组记录（集合）** | 上面的账户表格；**表格直接在 Given 和 Then 步骤之后开始，值用竖线（`\|`）分隔**。**每列顶部的表头在这种情况下很有用** |
| **② 表示单条记录** —— **把字段名垂直排在第一列，对应值放在第二列** | ```gherkin<br>Given Daniel is a Frequent Flyer with the following details:<br>  \| Home City     \| London \|<br>  \| Points        \| 100000 \|<br>  \| Status Points \| 50     \|<br>``` |
| **③ 表示一组简单的值列表** | ```gherkin<br>Then Tara should be able to upgrade to one of the following cabin classes:<br>\| Premium Economy \|<br>\| Business        \|<br>\| First           \|<br>``` |

##### 7.3.2 Using tables of examples（p175）

**反例：把一组相关业务规则写成一堆独立场景（Listing 7.1，p176，原样保留）**
```gherkin
Feature: Earning points from past flights
  As a Flying High Frequent Flyer program manager
  I want new members to be credited with points from their recent flights
  So that more people will join the program

Scenario: Eligible flight
  Given Todd has just joined the Frequent Flyer program
  And Todd asks for the following flight to be credited to his account:
    | Flight Number | Flight Date | Status    |
    | FH-99         | 60 days ago | COMPLETED |
  Then the flight should be considered Eligible

Scenario: Old flight
  Given Todd has just joined the Frequent Flyer program
  And Todd asks for the following flight to be credited to his account:
    | Flight Number | Flight Date  | Status    |
    | FH-87         | 100 days ago | COMPLETED |
  Then the flight should be considered Ineligible

Scenario: Not a Flying High flight
  Given Todd has just joined the Frequent Flyer program
  And Todd asks for the following flight to be credited to his account:
    | Flight Number | Flight Date | Status    |
    | OH-101        | 60 days ago | COMPLETED |
  Then the flight should be considered Ineligible

Scenario: Flights must be completed
  Given Todd has just joined the Frequent Flyer program
  And Todd asks for the following flight to be credited to his account:
    | Flight Number | Flight Date | Status    |
    | FH-99         | 60 days ago | CANCELED |
  Then the flight should be considered Ineligible

Scenario: Flights must have taken place
  Given Todd has just joined the Frequent Flyer program
  And Todd asks for the following flight to be credited to his account:
    | Flight Number | Flight Date    | Status    |
    | FH-99         | In 5 days time | CONFIRMED |
  Then the flight should be considered Ineligible
```

> [!warning] 为什么这是坏实践（p176，必背）
> 这开始变得**相当啰嗦**。**用大量相似的场景来描述一组相关的业务规则是一种糟糕的实践；重复让场景更难维护。**
> 此外，**在看过前几个几乎一模一样的场景之后，读者很可能会直接略过后面的场景并错过重要细节**，使它们成为**糟糕的沟通工具**。
> **当你用 BDD 写场景时，一个好的经验法则是 "less is more"（少即是多）。**

**正例：Scenario Outline + Examples（Listing 7.2，p177，原样保留）**
```gherkin
Scenario Outline: Eligible flights in the past 90 days can be claimed.
  Given Todd has just joined the Frequent Flyer program
  And Todd asks for the following flight to be credited to his account:.
    | Flight Number   | Flight Date | Status   |
    | <Flight>        | < Date>     | <Status> |
  Then the flight should be considered <Eligibility>
  Examples:
    | Flight | Date     | Status    | Eligibility | Reason             |
    | FH-99  | -60 days | COMPLETED | Eligible    |                    |
    | FH-87  | -100 days| COMPLETED | Ineligible  | Too old            |
    | OH-101 | -60 days | COMPLETED | Ineligible  | Different airline  |
    | FH-99  | -60 days | CANCELLED | Ineligible  | Must be completed  |
    | FH-99  | +5 days  | CONFIRMED | Ineligible  | Hasn't taken place |
```

| 要点 | 说明 |
|---|---|
| 用哪个关键字 | **在 Cucumber 中需要用 `Scenario Outline` 关键字（而非常规的 `Scenario`）**。`Scenario Outline`（或 **`Scenario Template`**）使用常规的 Given...When...Then 步骤，但**包含将在例子表中定义的变量的占位符** |
| 例子表关键字 | 用 **`Examples`（或 `Scenarios`）** 关键字列出说明我们想描述的业务规则的例子 |
| 执行方式 | **这实际上是把五个场景打包成一个 —— 该场景会运行五次，每次使用例子表中某一行的值**。**表中的数据通过尖括号中的字段名传入每个步骤**：`<Flight>`、`<Date>` 等等 |
| 收益 | **你把四个啰嗦的场景压缩成了一个简洁的场景加一张例子表！** |

> [!note] 用例子表的三个额外好处（p177）
> 1. **以表格形式呈现数据，能更容易发现模式，并获得对问题更整体的视角**；
> 2. **它让描述和探索边界条件与边缘情况变得容易**（前面的例子正是这么做的）；
> 3. **它产出极好的活文档**（图 7.6）。

> [!info] 建议复习原书图表：第 178 页 - 图 7.6
> 1. A Cucumber scenario defined using a table before implementation；2. The same scenario rendered in the test reports after implementation。
> **核心结论**：**表格数据也产出极好的活文档** —— 实现前和实现后的报告对照，说明表格化的例子在报告中能以"一组整齐的行"呈现，利益相关者一眼能看出**哪些情况被覆盖、结果分别是什么**。

##### 7.3.3 Pending scenarios（p178）

**做法**：**有时我们想在验收测试套件中记录一个 feature，在它被充实细节之前**，作为**未来工作的占位符**。你可以**只记录 feature 和场景标题，不填详细步骤**。

```gherkin
Feature: Booking flights with Frequent Flyer points
  As a Frequent Flyer program manager
  I want members to be able to book flights with their points for themselves
  and their families
  So that they will want to earn more points

  Scenario: Booking an individual flight using points
  Scenario: Booking an individual flight using money and points
  Scenario: Booking a flight for more than one passenger
```

> **这个 feature 现在会出现在你的活文档中，作为对尚未完成的工作的提醒。这些场景会被报告为 pending，意思是它们已被记录但尚未实现**（图 7.7）。

#### 7.4 Organizing your scenarios using feature files and tags（p179）

- 在真实项目中，**场景可能变得相当多，保持它们良好组织很重要**。你可能还需要**以不同方式识别和分组场景**；例如，你可能想**把 UI 相关场景与批处理场景区分开**，或**识别与跨功能关注点相关的场景**。

##### 7.4.1 The scenarios go in a feature file（p179）

| 要点 | 说明 |
|---|---|
| 角色 | **一个场景的作用是说明一个 feature**，你把一个 feature 的所有场景放在**单个文件**中，通常用**概括该 feature 的名字**（如 `earning_points_from_flights.feature`） |
| 后缀 | 惯例使用 **`.feature` 后缀**。它们**可以在简单文本编辑器中读写**，不过**大多数现代 IDE 也有插件** |
| 版本控制 | 如第 2 章所见，**这些场景是项目源码的一部分，会被置于版本控制之下**。**许多团队在 "Three Amigos" 需求发现会议之后不久就写 feature 文件，并在会议结束时把它们存进源码仓库** |
| 目录约定 | **Java 项目中常见的约定是使用 `src/test/resources` 下的 `features` 目录**（图 7.8） |

> [!warning] 不要为每个 User Story 建单独的 feature 文件（p180，必背）
> **有些团队为每个 User Story 建单独的 feature 文件。这通常是个坏主意。**
> **记住，story 是短暂的（transitory）规划制品，可以在一个迭代结束时被丢弃；但 feature 是利益相关者能理解和产生共鸣的有价值的功能单元。**
> **按 feature 而不是按 story 组织场景，让生成有意义的活文档更容易。** 在一个迭代期间，**为了规划和报告目的把场景与相应的 story 关联起来是有用的**，但**首要的关联应当是"一个场景"与"它所说明的 feature"之间的关联**。
> （脚注：**用标签或其他元数据把场景与 story 关联起来用于规划和报告，这没有错。**）

##### 7.4.2 A feature file can contain one or more scenarios（p180）

- 如第 5 章讨论的，**你用具体例子说明每个 feature。任何你决定自动化的例子都将在相应的 feature 文件中由单个场景表示。**
- 因此，**feature 文件将包含说明其预期行为的全部例子。这些例子不只说明简单情况，也说明替代路径和边缘情况**，从而**充实该 feature 在不同情境下的行为**。

##### 7.4.3 Organizing the feature files（p181）

- **当你的项目中开始有大量 feature 文件时，以一种让它们易于查找和浏览的方式保持组织很重要。一个好的方法是把它们放进子目录**（图 7.8）
- 当然，**你需要决定哪种目录结构对你的团队最有意义**。有以下几种做法。

##### 7.4.4 Using a flat directory structure（p181）

**完全可以把所有 feature 文件放在同一个目录**（例如 Java 项目中的 `src/test/resources/features` 下）。**但对于任何不是"只有几个 feature 文件的小项目"的情况，这很快会变得混乱。**

##### 7.4.5 Organizing feature files by stories or product increments（p181）

| 做法 | 问题 |
|---|---|
| **每个 User Story 一个 feature 文件** | **表面看起来合理，实践中不理想**。**User Story 是一个规划制品**，旨在帮助组织团队的工作以把 feature 交到用户手中；**而 feature 是一块独立的功能，可能需要好几个 User Story 才能完成**。**而且有时一个新的 User Story 可能改变或替换之前某个 User Story 定义的场景，这使得很难知道某个特定场景应该放在哪里** |
| **按产品发布／迭代分组目录** | **也不理想**。**一个 feature 的开发常常被拆到好几个迭代中**，这**要么让"feature 文件应该放在哪"变得难以判断，要么引入不必要的重复 —— 多个 feature 文件包含实际上与同一个 feature 相关的场景** |

> [!warning] 更根本的问题（p181，必背）
> **这两种做法都有一个更根本的问题：它们把"项目交付"与"产品文档"混为一谈（They confuse project delivery with product documentation）。**
> **Feature 文件及其包含的场景，意图是作为产品文档** —— 它们**描述应用做什么、应用什么业务规则、支持什么用户行为**。
> **这个功能会随着每个新迭代或新发布而演化和成长，但"一个 feature"与"一次发布"之间并不总是有干净的关系，尤其当应用不断演进时。**
> **换句话说，你不会把一本用户手册或一份需求规格文档组织成"每个发布一章"，所以你大概也不该这样组织你的 feature 文件。**

##### 7.4.6 Organizing feature files by functionality and capability（p182）

> [!tip] 推荐做法
> **一般而言，更好的方式是按业务 capability 组织你的 feature 文件。Feature 文件是活文档；它们帮助我们理解应用做什么，所以用"描述这个应用的方式"来组织它们是有道理的。**
> **如果你已经按 capability 组织了你的 feature（如第 3、4 章所述），那么为每个 capability 建一个目录就非常自然。而对于更大的项目，你可能先按更高层的功能组织，然后在这些功能区域内按更细粒度的 capability 分组。**

```text
+ features
    + frequent_flyers
        + account
            + register.feature
            + change_password.feature
            + view_flight_history.feature
        + book_a_flight
            + book_with_points.feature
            + book_with_points_and_cash.feature
        + earn_points
            + earn_points_from_flights.feature
            + earn_points_from_hotel_stays.feature
            + earn_points_from_car_rentals.feature
```

> **如你所见，顶层目录给出了"应用做什么"的概览，有点像需求文档中的各个章节。而如果你想更多地了解某个特定功能区域，你可以下钻到相应目录，看看支持哪些具体 capability。**
> **后面你会看到，Serenity BDD 报告工具（www.serenity-bdd.info）可以被配置为使用这个目录结构，按 feature、capability、标签等对可执行需求进行分组。**

##### 7.4.7 Annotating your scenarios with tags（p182）

- **Gherkin 让你给 feature、场景、甚至例子表加标签。标签可用于过滤报告和测试执行，并在你查看一个 feature 或场景时提供额外上下文。**

```gherkin
@frequentflyer
Feature: Earning Frequent Flyer points from flights
  Scenario: Travelers earn points based on the distance traveled
    …
```

**场景级标签（p183）**
```gherkin
@frequentflyer
Feature: Earning Frequent Flyer points from flights
  @important
  Scenario: Travellers earn points based on the distance traveled
    …
```

**多个标签 / 用途（p183）**
```gherkin
@frequentflyer
Feature: Earning Frequent Flyer points from flights
  @important @ui
  Scenario: Travelers earn points based on the distance traveled
    …
```
> 例：你可能想**标记所有 web 测试**，或**把某些测试标记为 slow**，以便**在自动化构建过程中把它们归组**。**这样在执行测试时，你可以配置一个过滤器只运行带某个特定标签（或不带某个特定标签）的测试**（第 8 章会讲怎么做）。

**标签与问题跟踪系统集成（p183）**
```gherkin
@frequentflyer
Feature: Earning Frequent Flyer points from flights
  @important
  Scenario: Travelers earn points based on the distance traveled
    …
  @issue:FF-123
  Scenario: Travellers extra points in Business class
    …
```
> **标签可以由任何非空白字符组成**，而**一些报告工具利用这一点提供与其他工具的更高级集成**。例如，许多项目把 feature 或 User Story 的细节存在 **Atlassian JIRA** 这样的问题跟踪软件中。**许多团队用标签把一个 feature 或单个场景回指到相应的 issue** —— 既为了提供信息，也**让报告工具能用这些数据创建回指到相应 issue 的链接**。

**Serenity 的标签命名约定（p183，重要）**
```text
@<tag-type>:<tag-name>
```
```gherkin
Feature: Signing up to the Frequent Flyer program
  @component:authentication
  Scenario: Users can sign up online
  @component:accounts
  Scenario: Users can request credits for flights completed in the past three
            months
```
> 用这个约定，**你可以配置 Serenity BDD 按这些组件分组包含测试结果。这给出了每个组件测试覆盖的简明概览**（图 7.9）。**更重要的是，从 BDD 视角，这个概览也给了你一个可以去查某个特定组件文档的地方。**

**Hooks（钩子，p183）**
> **BDD 工具还让你编写 hooks —— 将在带有特定标签的场景执行之前或之后执行的方法。这是为某些类型的测试搭建测试环境、或事后清理的极好方式。**（第 8 章会详细讲）

**标签作为报告工具（p183-185）**
> **你也可以把标签用作强大的报告工具**（图 7.9）。例如，**Serenity BDD 对标签进行报告，允许你按标签或标签类型过滤测试结果** —— 这**提供了一种"基于文件夹的需求层级"之外的替代方案**，并**有助于把注意力聚焦在真正对业务人员重要的功能或组件上**。

##### 7.4.8 Provide background and context to avoid duplication（p185）

**反例：多个场景以相同步骤开头（p185，原样保留）**
```gherkin
Feature: Logging on to the 'My Flying High' website
  Frequent Flyer members can register on the 'My Flying High' website
  using their Frequent Flyer number and a password that they provide

  Scenario: Logging on successfully
    Given Martin is a Frequent Flyer member
    And Martin has registered online with a password of 'secret'
    When Martin logs on with password 'secret'
    Then he should be given access to the site

  Scenario: Logging on with an incorrect password
    Given Martin is a Frequent Flyer member
    And Martin has registered online with a password of 'secret'
    When Martin logs on with password 'wrong'
    Then he should be informed that his password was incorrect

  Scenario: Logging on with an expired account
    Given Martin is a Frequent Flyer member
    And Martin has registered online with a password of 'secret'
    But the account has expired
    When Martin logs on with password 'secret'
    Then he should be informed that his account has expired
    And he should be invited to renew his account
```

**正例：用 Background（p185-186，原样保留）**
```gherkin
Feature: Logging on to the 'My Flying High' website
  Frequent Flyer members can register on the 'My Flying High' website
  using their Frequent Flyer number and a password that they provide

  Background: Martin is registered on the site
    Given Martin is a Frequent Flyer member
    And Martin has registered online with a password of 'secret'

  Scenario: Logging on successfully
    When Martin logs on with password 'secret'
    Then he should be given access to the site

  Scenario: Logging on with an incorrect password
    When Martin logs on with password 'wrong'
    Then he should be informed that his password was incorrect

  Scenario: Logging on with an expired account
    Given the account has expired
    When Martin logs on with password 'secret'
    Then he should be informed that his account has expired
    And he should be invited to renew his account
```

> [!note] Background 关键字（p186）
> **Background 关键字让你指定"将在该 feature 中每个场景之前运行"的步骤。你可以用它避免在每个场景中重复步骤，这也有助于把注意力聚焦在每个场景的重要部分上。**

#### 7.5 Rules and examples（p186）

> [!note] Cucumber 6 引入的新关键字（p186）
> **Cucumber 6 引入了一些新关键字，让你更清晰地定义一个 feature 的业务规则，并为每条业务规则分组例子和反例**（Listing 7.3）。
> - **`Rule` 关键字**表示**在 feature 上下文中的一条业务规则**。在 `Rule` 之下，你**分组一个或多个说明该规则的场景**。
> - **`Example` 关键字**用于指示 `Rule` 的一个**具体例子或反例**。**`Example` 关键字实际上是到此为止我们见过的 `Scenario` 关键字的同义词；你可以互换使用它们。**

**Listing 7.3（p186-187，原样保留）**
```gherkin
Feature: Transferring points between members
  As a Frequent Flyer Member
  I want to transfer points that I don't need to members of my family
  So that the points don't go to waste

  Background:
    Given the following Frequent Flyer members
      | Name  | Surname  | Family Code |
      | Sarah | Sparrow  | FAM-101     |
      | Steve | Sparrow  | FAM-101     |
      | Fred  | Falcon   | FAM-202     |

  Rule: Frequent Flyer members in the same family can transfer points
    Example: Transfer points between existing members
      Given the following Frequent Flyer account balances:
        | owner | points | status-points |
        | Sarah | 100000 | 800           |
        | Steve | 50000  | 50            |
      When Sarah transfers 40000 points to Steve
      Then the accounts should be as follows:
        | owner | points | status-points |
        | Sarah | 60000  | 800           |
        | Steve | 90000  | 50            |

    Example: Transfer points between non-family members
      Given the following Frequent FLyer account balances:
        | owner | points | status-points |
        | Sarah | 100000 | 800           |
        | Fred  | 20000  | 50            |
      When Sarah tries to transfer 10000 points to Fred
      Then the transfer should not be allowed

  Rule: Members cannot transfer more points than they have
    Example: Steve tries to transfer more points than he has
      Given the following Frequent Flyer account balances:
        | owner | points | status-points |
        | Sarah | 100000 | 800           |
        | Steve | 50000  | 50            |
      When Steve tries to transfer 100000 points to Sarah
      Then the transfer should not be allowed
```

> [!warning] 原文笔误（保留，不代为修正）
> 第二个 Example 中原文写作 **`Frequent FLyer`**（大写 L）。**这是原文拼写错误，标注如上。**

#### 7.6 Expressive scenarios: Patterns and anti-patterns（p187）

##### 7.6.1 The art of good Gherkin（p187）

> [!info] 建议复习原书图表：第 187 页 - 图 7.10
> 三个圆：**Business requirements（What should it do?）**、**Executable format / Gherkin（Does it work?）**、**Living documentation（What does it do?）**，交汇处标注"Faster feedback cycles: test-first and example-driven development practices (ATDD, TDD)"和"Always up to date"与"Illustrates how the system actually behaves"。
> **核心结论**：**Gherkin 场景同时是需求规格说明、可执行测试和活文档**（"Gherkin scenarios are simultaneously requirements specifications, executable tests, and living documentation"）。

**为什么可执行格式解决了传统需求文档的问题（p188）**
- **传统需求文档的问题之一是它们很快就过时。**
- **但当它们以可执行格式书写，并且可以针对运行中的应用被测试时，它们就充当活文档。**
- **我们知道它们不只反映软件应该做什么，也反映它实际做什么。而且当它们随每次构建被执行时，我们可以确信它们确实反映了应用的当前行为。**

> [!warning] 写好 Gherkin 不容易（p188，必背）
> **但写好 Gherkin 场景不是一件容易的事。它需要实践和协作才能做对。就像好的散文一样，写出干净、易读的场景是困难的。**
> **一个 Gherkin 场景越容易理解，往往意味着作者为做到这一点付出了越多的努力。**
>
> **而写得糟糕的 Gherkin 场景，不幸地，在野外非常容易找到。许多现有的 Cucumber 测试套件是由没有接触过 BDD 实践的人写的（而且现在还在写），或者他们以为 Cucumber 是一个传统的测试脚本工具，而不是它所是的那种协作与文档工具。**
>
> **写得糟糕的 Gherkin 不只是伤眼睛。它对你的项目也有害！**
> - **可疑的 Gherkin 场景更脆弱（fragile）、更难理解、并且比本着活文档和可执行规格说明精神写出的场景维护成本更高。**
> - **如果它们失败，更难知道哪里出了问题**，这**降低了对整个测试套件的信心**。
> - **它们也往往更难扩展和更新。**
>
> **数据点（p188）**：作者合作过的一个团队报告，当他们**用更声明式的方法重构旧的 Cucumber 测试脚本**后，**编写和自动化新场景所花的时间获得了 80% 的收益（reported gains of 80% in the time taken to write and automate new scenarios）**。

##### 7.6.2 What bad Gherkin looks like（p188）

> **如果好的 Gherkin 像海明威写的东西，糟糕的 Gherkin 就像你在去海滩路上随手拿的一本烂俗小说，或者你洗衣机附带的那本翻译拙劣的说明书。**

**Listing 7.4 —— A poorly written Gherkin scenario（p188-189，原样保留）**
```gherkin
Scenario: End-to-end hotel booking test
  Given I login to the Travel Booking App
  Then I am on the Home Page
  And I click the New Trip tab
  And I click on the Hotels dropdown menu item
  Then I am on the Hotel Search page
  When I Enter "Paris" into the city field
  And I set price range to "Any"
  And I set check-in date to "04-04-2019"
  And I enter number of nights to "2"
  And I set distance to "10"
  When I hit "search" button
  Then the hotels listed are:
    | Hotel Name | Distance | Availability | Price | Pool | Gym |
    | Ritz       | 3.2      | Yes          | 400   | Y    | Y   |
    | Savoy      | 6.9      | Yes          | 500   | N    | Y   |
  When I select "Ritz" from the list
  And I select "Pay with points"
  And check that I have enough points
  And I click "Pay"
  Then verify the message that appears
  And verify that the price is correct
  And I click on logout
```

**这个场景的五宗罪（p189，必背）**

| # | 问题 |
|---|---|
| 1 | **场景又长又密**，是一串**单调乏味的低层 UI 交互**，让人**很难看出它到底想测什么** |
| 2 | **如果按钮或字段变了，即使业务逻辑仍然有效，场景也会坏** |
| 3 | **没有清晰的目标或结果**；场景似乎在**同时检验许多不同的业务规则** |
| 4 | **如果这个场景失败了，很难确切知道什么坏了** |
| 5 | 步骤中"**Then I am on the Home Page**"式的用法 —— **Then 被误用来描述导航中间态，而非预期业务结果** |

##### 7.6.3 Good scenarios are declarative, not imperative（p189）

**语法类比（p189）**

| 风格 | 定义 | 例子 |
|---|---|---|
| **Imperative（祈使/命令式）** | 你**告诉某人做什么**时用 | "**把你的脏衣服从地板上捡起来放进洗衣篮；然后把那些玩具清理干净。**" |
| **Declarative（声明式）** | 聚焦于**你试图达成的结果**，或**你想让什么发生**，而不是给出"做什么"的指示 | "**你的房间需要在晚饭前整洁。**" |
| **餐厅类比** | 命令式："**我想走过房间到右边靠窗的第二张桌子坐下，然后你给我们拿两份菜单。**" | 声明式："**两个人的桌子，靠窗，谢谢。**" |

**编程中的类比（p189-190，Kotlin 示例，原样保留）**

命令式：
```kotlin
val ages = listOf(20,40,50,15,80);
var totalAges = 0
for (age in ages) {
    totalAges = totalAges + age
}
val averageAge = totalAges / ages.size
```

声明式（常与函数式编程语言关联）：
```kotlin
val ages = listOf(20,40,50,15,80);
val averageAge = ages.average();
```
> **在声明式编程风格中，你更多地聚焦于"你想达成什么"，而不是"你将如何达成它"。**

**Gherkin 中"命令式"的含义（p190）**

> [!note] 定义
> 在 Gherkin 中，当我们说一个场景是**用命令式风格写的**，我们是说**它读起来像一串低层指令**。命令式场景**聚焦于用户如何在非常细粒度的层面与应用交互**，而不是描述业务规则和预期结果；**它们聚焦于 how 而不是 what**。
> **它们谈论该点什么按钮、该填什么字段、或该做什么系统调用。**

Listing 7.4 中的典型命令式片段（p190）：
```gherkin
When I Enter "Paris" into the city field
And I set price range to "Any"
And I set check-in date to "04-04-2019"
And I enter number of nights to "2"
And I set distance to "10"
When I hit "search" button
```

**为什么这么糟（p190，必背）**
1. **有这么多点击和选择，很难看出这些步骤合起来在做什么。对细节的聚焦让"就整体流程或业务逻辑给出反馈"变得更难。**
2. **这让场景更笨重、维护工作量更大。Gherkin 场景与实现它的屏幕紧耦合：如果任何用户界面细节变了，场景就需要更新，即使底层业务逻辑没有变化。**

> [!tip] TIP（p190）
> **好的场景建模的是业务行为，而不是系统交互。它们描述用户试图完成的任务，而不是用户为执行这些任务需要做的点击和选择。**
> **如果你遵循前几章学到的、聚焦于描述业务行为和目标的技术，写出高质量的场景就会自然得多。**

**改写成声明式（p191）**
```gherkin
When I look for a hotel with:
    | City   | Check-in Date | Nights | Distance from center |
    | Paris  | 04-04-2019    | 2      | 10 km                |
```
或者：
```gherkin
When I look for a hotel within 10 km of Paris for 2 nights on 04-04-2019
```

**背后的业务规则（p191，原样保留）**
> "When a user searches for hotels in a given location, the system should show all the hotels that have availability on the requested dates and that are no more than the requested distance from the city center."

**管理类比（p191，原文，很好记）**
> **命令式的 Gherkin 有点像一个微观管理（micromanage）她的团队的经理 —— 不只告诉他们需要完成什么任务，还给出详细的、指令性的"怎么做"的指示。对经理来说是大量额外工作，而团队成员没有多少自由去自己决定完成每项任务的最佳方式。**
> **声明式风格更像是经理解释最终目标是什么；由她的人去想出实现它的最佳方式。**
> **在 Gherkin 中，声明式风格在自动化场景时给了我们更多灵活性。例如，酒店搜索这一步可以与一个网页交互、与一个 web service 交互、甚至与系统领域模型交互。从场景的角度看，步骤如何实现不应对业务规则的有效性有任何影响。**

##### 7.6.4 Good scenarios do one thing, and one thing well（p191）

- 上一节我们把六个低层交互步骤转换成了一个更以业务为中心的、捕捉用户真正想做什么的步骤。**但当我们把这些更小的步骤合起来时，我们会意识到这里的业务逻辑实际上相当复杂** —— 我们**同时在按距离搜索和检查酒店可用性**，这**实际上是两件独立的事**。
- **Feature 往往在"场景从简单情况开始、逐步构建到更复杂情况"时更容易理解。**

**先用单一关注点（p191-192）**
```gherkin
When I look for a hotel within 10 km of Paris
```
> **一旦我们确认这个情况正常工作，我们就可以探索涉及地点和可用性日期的更复杂场景。**

> [!tip] TIP（p192）
> **好的场景聚焦于测试单一业务规则。如果一条业务规则很复杂，或者一个场景变得太大、太难读，一个好的技巧是把它拆成更小的、更聚焦的、测试该规则某个特定方面的场景。**

**Listing 7.4 违反"单一规则"的部分（p192，原样保留）**
```gherkin
  When I hit "search" button
  Then the hotels listed are:
    | Hotel Name | Distance | Availability | Price | Pool | Gym |
    | Ritz       | 3.2      | Yes          | 400   | Y    | Y   |
    | Savoy      | 6.9      | Yes          | 500   | N    | Y   |
  When I select "Ritz" from the list
  And I select "Pay with points"
  And check that I have enough points
  And I click "Pay"
  Then verify the message that appears
  And verify that the price is correct
  And I click on logout
```

> [!warning] 这是典型的"手工/端到端测试脚本"（p192，必背）
> **这典型地属于手工测试或所谓的"端到端"测试脚本。它试图把尽可能多的检查塞进单个场景。**
> **但读这个场景引发的疑问远多于它回答的疑问**：
> - **我还可以有哪些其他支付选项，它们会如何改变场景的结果？**
> - **我需要付多少积分，积分与价格之间的关系是什么？**
> - **应该出现什么消息，为什么它重要？**
> - 等等。

**更好的写法（p192-193，原样保留）**
```gherkin
Scenario: Search for available hotels by distance
  Given the following hotels:
    | Hotel Name | Location | Distance from center |
    | Ritz       | Paris    | 3.2                  |
    | Savoy      | Paris    | 6.9                  |
    | Hilton     | Paris    | 12.5                 |
  When I search for a hotel within 10 km of Paris
  Then I should be presented with the following hotels:
    | Hotel Name | Location | Distance from center |
    | Ritz       | Paris    | 3.2                  |
    | Savoy      | Paris    | 6.9                  |
```
> **其他场景会去探索房间可用性、支付选项等方面的业务规则。**

**高层的用户旅程场景（p193）**

> [!note] 什么时候可以有端到端场景
> **在你的场景中放几个完整用户旅程的例子是有用的。然而，这些通常是高层的流程例子，不会深入每一步的细节。** 这种高层场景的例子：
> ```gherkin
> Scenario: Booking a business trip
>   Given Bindi needs to make a business trip to Paris
>   When she books a flight and a hotel on the corporate booking system
>   Then the trip should be placed in her calendar
>   And her corporate credit card should be charged
> ```
> **但绝大多数场景会聚焦于探索特定业务规则的例子和变体。**

##### 7.6.5 Good scenarios have meaningful actors（p193）

- **注意我们是如何从第一人称（"I"）切换到第三人称（"Bindi"）的？这是相当有意为之的，通常能产生更易读的场景。**

**Persona（人物角色）概念（p193）**

> [!note] 定义（p193）
> 如果你曾在实践 **UX（User Experience）设计**的团队工作过，你大概遇到过 **persona（人物角色）** 这个术语。**在 UX 中，一个 persona 是你的系统的一个典型用户的详细的、被图示化的例子。对一个给定产品通常有好几个 persona。**
> - 对一个在线旅行规划器：你可能有 **Jill，区域总监**，她**每周出差**，并且**对规划相对简单的行程要花这么长时间感到沮丧**（图 7.11）。
> - 对一个在线银行应用：你可能有 **Elsa，总是奔波在外的年轻高管**，她需要**快速看到她想要的信息**；以及 **Sam，居家爸爸**，他在笔记本上查阅账户、**密切注意开支**，并且**想看到他账户里发生的一切的所有细节**。
>
> **设计师花大量精力写真实的 persona。它们不只是通用的用户角色；它们是丰富的描述，包括目标、能力和背景信息。** 对在线银行应用，**Elsa 和 Sam 的描述还可能包括关于工作、收入和消费习惯的细节。**
> **设计师和开发团队一般用 persona 来构建能更好响应真实世界用户需求的应用程序。如果你能想象出将使用你的 feature 的那个人，就更容易把握什么对他们有用。**

**Jill 的 persona 海报（图 7.11，p194，原样保留要点）**
| 字段 | 内容 |
|---|---|
| 姓名 / 原型 | **Jill Anderson** / **The Frequent Flyer** |
| Bio | Jill is a Regional Director who travels **4–8 times each month** for work. She has a specific region in which she travels, and she often visits the same cities and stays at the same hotels. |
| Age / Work / Family / Location | **35** / **Regional Director** / **Married, 1 Child** / **Austin, Tx** |
| Goals | To spend less time booking travel；To narrow her options quickly |
| Frustrations | Too much time spent booking - she's busy!；Too many websites visited per trip；Not terribly tech savvy - doesn't like the process |
| 引言 | **"I'm looking for a site that will simplify the planning of my business trips."** |
| 个性 / 偏好渠道 | Organized / Protective / Practical / Hardworking；Chrome；Introvert↔Extrovert、Analytical↔Creative、Passive↔Active、Loyal↔Fickle；Price / Loyalty-Miles / Speed / Convenience / Comfort；Mobile / Traditional Ads / Email |
> （设计与内容由 Xtensio 提供，https://xtensio.com）

**PERSONAS IN USER STORIES（p194）**

❌ 没有 persona（p194，原样保留）：
```text
As a user
I want to see my account details
So that I can know how much money I have in my account
```
> **这个故事的第一行告诉我们的很少，并且没有给我们任何关于"用户可能在寻找什么的细节"的线索。**

✅ 有 persona（p195，原样保留）：
```text
Elsa, the young executive on the go
Wants to view her account balance at a glance
So that she can quickly know whether she needs to transfer money from her savings
account
```
> **这个故事给了我们更多关于"Elsa 可能喜欢哪种设计"的提示。查看用户账户详情有很多方式，但 Elsa 肯定会更喜欢在主页上用醒目的字体看到她主要账户的数字，而不是点三次才看到、并且显示在屏幕左上角。**

**USING PERSONAS IN SCENARIOS（p195）**

❌ 模糊版（p195）：
```gherkin
Scenario: Account home page
    Given I have a savings account
    When I open my accounts home page
    Then I should see details about my account
```
> **这感觉有点模糊。我们没有描述哪些具体的账户细节是相关的，这留给了想象很大的空间。虽然"有选项可以探索"是好事，但一个设计过程需要约束和指导方针才能产出好结果。**

✅ 从 Sam 视角（Sam 紧盯开支；他真正想知道的是**他还剩多少钱可以花**，而且他知道**一个账户的当前余额并不总是反映实际可用金额**）（p195-196，原样保留）：
```gherkin
Scenario: Account owners should be able to see their balance at a glance
    Given Sam has the following accounts:
      | Type    | Number | Current Balance | Pending Transaction |
      | Current | 123456 | $530.00         | $-200.00            |
      | Savings | 234567 | $2500           |                     |
    When he views his account summary
    Then he should see the balance and pending transactions for each account:
      | Type     | Current Balance | Pending Transactions | Available |
      | Current  | $530.00         | $-200.00             | $330.00   |
      | Savings  | $2500           |                      | $2500.00  |
```

> [!note] 对比结论（p196）
> **注意第二个例子丰富了多少？它不仅给出了关于"哪些信息相关且有用"的更多细节，而且直接回应了 Sam 的目标和关切。**

##### 7.6.6 Good scenarios focus on the essential and hide the incidental（p196）

> [!note] 出发点（p196）
> **Gherkin 场景全都是关于沟通的** —— 业务人员与开发团队之间的沟通，以及开发团队成员之间的沟通。**每个场景都有一个信息、一个要讲的故事。然而，当一个场景详细描述每一步时，很容易丢失实际的信息。而这让"进行对话或就业务给出有用反馈"变得更难。**

**去掉无关步骤（p196-197）**

Listing 7.4 的前五行：
```gherkin
Given I login to the Travel Booking App
Then I am on the Home Page
And I click the New Trip tab
And I click on the Hotels dropdown menu item
Then I am on the Hotel Search page
```
> **如果我们的场景是关于"根据可用性和距市中心距离搜索酒店"，我们可以假设我们知道如何登录应用。所以第一步可以安全地假设并在幕后实现。**
> **接下来的四个步骤描述了从主页导航到 Hotel Search 页面。但这个场景的主题不是导航（导航可能会变；如果用户有一个书签直接跳到搜索页面呢？这会改变业务逻辑吗？）。这个场景的主题是：一旦你在 Hotel Search 页面上，你如何搜索酒店。**
> **所有这些步骤都可以被归纳为一个把应用带到所需状态的步骤，例如：**
> ```gherkin
> Given Bindi needs to make a business trip to Paris
> ```

**去掉无关数据（p197）**

Listing 7.4 中的 Then 步骤：
```gherkin
Then the hotels listed are:
  | Hotel Name | Distance | Availability | Price | Pool | Gym |
  | Ritz       | 3.2      | Yes          | 400   | Y    | Y   |
  | Savoy      | 6.9      | Yes          | 500   | Y    | Y   |
```
> **这一步包含大量信息，其中许多与我们所看的场景无关。对于这个场景（聚焦于按距离搜索）的目的，我们真的不需要关于酒店设施（如泳池和健身房）的细节。价格也不相关，因为这个场景我们不关心支付。可用性是重要的，但就此场景而言可以假设对所有酒店都为真。**

精简后：
```gherkin
Then the hotels listed are:
  | Hotel Name | Distance |
  | Ritz       | 3.2      |
  | Savoy      | 6.9      |
```

> [!warning] 但别删过头（p197，关键平衡）
> **我们仍然缺少一些重要信息：这些酒店从哪来？为什么特别是这几家？真实世界的 Gherkin 场景常常落入"依赖生产数据或类生产数据"的陷阱。**
> **好的 Gherkin 场景展示从第一个 Given 语句到最终 When 的逻辑推进，这包括描述和建立场景工作所需的任何初始数据。**
> 在本例中，我们可以在 Bindi 执行搜索之前描述已知的酒店：
> ```gherkin
> Given the following hotels have available rooms:
>   | Hotel Name | Location | Distance from center |
>   | Ritz       | Paris    | 3.2                  |
>   | Savoy      | Paris    | 6.9                  |
>   | Hilton     | Paris    | 12.5                 |
> ```
>
> **在移除场景中的无关细节时，重要的是要记住：我们需要移除足够的细节，让场景聚焦在我们想突出的东西上；但不要移除太多，以免它变得过于泛化和模糊。**

> [!tip] TIP（p197-198）
> **写得好的场景同时描述行为和数据。当一个场景用数据来说明行为时（例如这些搜索相关的场景），它应当描述初始状态和最终状态，并管理或建立测试数据以确保系统处于预期的初始状态。**

**改写后的完整前半段（p198，原样保留）**
```gherkin
Scenario: Search for available hotels by distance
  Given Bindi needs to make a business trip to Paris
  And the following hotels have available rooms:
    | Hotel Name | Location | Distance from center |
    | Ritz       | Paris    | 3.2                  |
    | Savoy      | Paris    | 6.9                  |
    | Hilton     | Paris    | 12.5                 |
  When Bindi searches for a hotel within 10 km of Paris
  Then she should be presented with the following hotels:
    | Hotel Name | Location | Distance from center |
    | Ritz       | Paris    | 3.2                  |
    | Savoy      | Paris    | 6.9                  |
```

**无关细节也会溜进例子表（p198，原样保留反例）**
```gherkin
Scenario Outline: Earning Frequent Flyer points for past flights
    Given Terry joined the Frequent Flyer program on 20-01-2019
    When he asks for this flight to count towards his Frequent Flyer points:
    | Booking Reference | <Booking> |
    | Flight Number     | <Number>  |
    | Flight Date       | <Date>    |
    | Airline           | <Airline> |
    | Departure         | <From>    |
    | Destination       | <To>      |
    Then the flight should be credited: <Credit>
  Examples:
    | Booking | Number | Date       | Airline     | From   | To     | Credit |
    | DDSF245 | FH-101 | 20-12-2018 | Flying High | London | Paris  | Yes    |
    | SFGG345 | FH-201 | 21-10-2018 | Flying High | London | Oslo   | Yes    |
    | DDSF245 | FH-092 | 20-11-2018 | Flying High | London | Paris  | Yes    |
    | SFGG345 | FH-999 | 25-05-2018 | Flying High | London | Berlin | No     |
    | KEGR264 | OA-102 | 20-12-2018 | Other Air   | Paris  | Madrid | No     |
```

> [!warning] 这个表的问题（p198-199，必背）
> **这个场景有大量不必要的附带信息，这使得辨别实际的业务逻辑更难。有很多行数据，但并不能立即看出为什么有些被计入、有些不被计入。这个场景也缺少一些能让它更容易消化的细节。**
> **一般而言，一张表只应包含与所描述的业务规则直接相关的信息。例如，预订参考号（booking reference）对一个航班是否会被计入没有直接影响，所以这个信息可以被藏在实现细节里。**
>
> **一个有用的经验法则：质疑任何"其值完全相同、或其对场景结果没有明显影响"的列的价值。** 例如，在这个表中，**出发城市和目的城市对一个航班是否应计入新会员的 Frequent Flyer 积分没有影响**。这些信息在"知道赚了多少积分"时会重要，**但那不是这个场景的话题**。
>
> **虽然航班号看起来像是附带细节，我们决定保留它，因为在 Flying High Airlines 工作的人对它们非常熟悉。**

**改进版（p199，原样保留）**
```gherkin
Scenario Outline: Earning Frequent Flyer points for past flights
Users can request credits for Frequent Flyer flights completed in the past three months
  Given Terry joined the Frequent Flyer program on 20-01-2019
  When Terry requests credit for flight <Number> on <Date> with <Airline>
  Then the flight should be credited: <Credited>
  Examples:
    | Number | Date       | Airline     | Credited | Notes                |
    | FH-101 | 01-02-2019 | Flying High | Yes      |                      |
    | FH-999 | 20-10-2018 | Flying High | No       | Flight too old       |
    | OA-102 | 01-02-2019 | Other Air   | No       | Not with Flying High |
```
> **在下面的版本中，我们添加了一个 Notes 列，给读者一些关于"每个例子所应用的业务规则"的线索。**

> [!info] 卖鱼人的故事（The story of the fish seller，p199，原文隐喻）
> 一个繁忙市场里的卖鱼人刚漆了一块新招牌，写着 **"Fresh fish sold here."（这里卖鲜鱼）**。
> - 路过的朋友指出："**你会卖臭鱼吗？**" → 改成 **"Fish sold here."**
> - 另一位朋友说："**何必说'sold'？没人指望你白送。**" → 改成 **"Fish here."**
> - 又一位朋友问："**为什么说'here'？它们还能在哪？**" → 改成 **"Fish."**
> - 最后一位朋友说，很合逻辑地："**但大家都看得出你卖鱼啊！**" → 招牌上**最后一个词也消失了**。
>
> **核心结论**：**消除附带（incidental）细节就像这个过程 —— 但要停在"还没变得过于泛化"的地方**。这个故事至少可追溯到 **1890 年**，当时刊登在 *New Haven Register* 上。

##### 7.6.7 Gherkin scenarios are not test scripts（p200）

> [!warning] 核心警告（p200）
> **刚接触 BDD 的团队的一个常见做法，是把传统的测试脚本或手工测试用例转换成 Gherkin 场景。这通常不是个好主意。**
>
> **手工测试与自动化 very different（原文用词：Manual testing works very differently than automated testing）。**
> **在一个手工测试脚本中，你常常试图在一次通过中做尽可能多的测试**，因为**搭建环境和走查各个屏幕要花时间**。你想**充分利用在每个屏幕上的时间，尽可能多测**。
> **但这对自动化验收测试或 BDD 场景不是一个好策略。**
> - **设计良好的自动化验收测试跑起来比手工测试快得多**，但**要有用，它们需要在出问题时给出精确的反馈**。
> - **BDD 场景用例子和反例探索业务规则，用的是业务人员能理解并能给出有用反馈的语言。**
> - **聚焦于单一流程的长测试脚本，让进行这些对话困难得多，并让人更容易漏掉重要的边缘情况或变体。**

**如何识别"被自动化了的手工测试脚本"（p200，必背）**

| 特征 | 例子 |
|---|---|
| **测试脚本风格的名字** | **"End-to-end Hotel Booking Test"**、**"TC1–Hotel Booking–positive test case"** |
| **命令式写法** | **"Check that I have enough points"**、**"Verify the message that appears"** —— **仿佛它们是对人类测试者的指令** |
| **结构特征** | 由**一长串低层或 UI 交互**组成，**Given、When、Then 语句混杂、没有特定顺序** |
| **描述"测试者应该做什么"但不描述实际预期结果** | **"Verify the message that appears"** —— 没有说消息里应该是什么 |

> [!tip] TIP（p200）
> **一个带有 "verify" 或 "check" 这类词的场景，往往是伪装的测试脚本。写得好的场景用无歧义的术语描述它们想要达成的结果，而不是给测试者一般性的指令。**

**反例 vs 正例（p200-201）**

❌ 反例（来自 Listing 7.4）：
```gherkin
When I select "Ritz" from the list
And I select "Pay with points"
And check that I have enough points
```
> **这些步骤作为给人类测试者的指令是可行的**，人类测试者可以合理地解读它们。**然而，对一个自动化验收测试来说，"Check that I have enough points" 太模糊了。**

✅ 正例：用一个独立场景探索"用积分支付"的业务规则（p200-201，原样保留）：
```gherkin
Scenario: Travelers can pay for a hotel booking using points
Frequent Flyers can book rooms using points at a rate of $1 per point
  Given the following hotels have available rooms:
    | Hotel Name | Location | Nightly cost |
    | Ritz       | New York | 500          |
  And Bindi has a balance of 1200 points
  When she books 2 nights at the Ritz
  Then she should be charged a remaining balance of $0
  And she should have 200 remaining points
```

**再用 Scenario Outline 探索"现金+积分"组合支付（p201，原样保留）**
```gherkin
Scenario Outline: Travelers can pay using cash and points
Points are consumed before cash
  Given the following hotels have available rooms:
    | Hotel Name | Location | Nightly cost |
    | Ritz       | New York | 500          |
  And Bindi has a balance of <Available Points> points
  When she books 2 nights at the Ritz
  Then she should be charged a remaining balance of $<Cash cost>
  And she should have <Remaining Points> points remaining
  Examples:
    | Available Points | Cash cost | Remaining Points |
    | 1200             | 0         | 200              |
    | 800              | 200       | 0                |
    | 0                | 1000      | 0                |
```

> [!note] 结论（p201）
> **有一个独立的场景意味着我们可以探索一条特定业务规则的不同方面和反例，而这用端到端测试脚本要难得多。**
> **好的 Gherkin 场景在描述业务规则和行为、以及探索用户旅程不同阶段可能发生什么方面非常有效。这样写就的一组场景，比单个端到端测试脚本给出了更完整的用户旅程图景。**

##### 7.6.8 Good scenarios are independent（p201）

- **正如我们所见，像 Listing 7.4 那样冗长的场景远非理想。步骤很多的场景，尤其是 UI 测试，往往比短小聚焦的场景更慢、更脆（brittle）。**
- **一个脆弱（brittle）的测试是指容易随机失败、且没有明显原因的测试。长时间运行的 web 测试特别容易受这类失败影响；现代异步应用有时很难以可靠的方式自动化，而 web 测试有时也会因为系统负载或网络问题而失败。**

**反模式：把长端到端测试写成"一串相互依赖的场景"（Listing 7.5，p201-202，原样保留）**
```gherkin
Scenario: Step 1 - User navigates to the booking page
  Given I log in to the Corporate Booking App
  When I click on the "Hotels" button
  Then I should see the Hotel search page
Scenario: Step 2 - User looks for a hotel by location
  Given I Enter "Paris" into the city field
  And I set price range to "Any"
  And I set check-in date to "04-04-2019"
  And I enter number of nights to "2"
  And I click on OK
  Then I should see the relevant hotels
Scenario: Step 3 - User pays with points and cash
  Given I select the Ritz hotel
  And I click on Pay with Points and Cash
  Then I should see a dialog asking how many points I want to spend
…
```

> [!warning] 为什么这很糟（p202）
> **第一个场景把用户带到 Hotel 搜索页，第二个在给定地点搜索酒店。第二个场景只有在第一个成功完成时才能工作。同样，第三个场景只有在第二个成功时才能工作。后面还会跟其他类似场景来完成用户旅程。**
> **一串相关的场景肯定比一个有大量步骤的单个场景更易读，但结果可能一样脆弱。如果一个场景失败，后续的场景都会被拖累，使得更难获得应用健康状况的清晰图景。**
>
> **做数据处理或消息应用的团队，在试图让类生产数据流经许多处理阶段时，常有类似问题。测试基础设施难以搭建和维护，步骤往往跑得慢，而且如果一步失败，后续场景也会被拖累。**

> [!note] 但要承认业务价值（p202）
> **尽管如此，业务人员在描述完整用户旅程时常常觉得这种格式有用。许多团队喜欢有几个端到端场景给出更大的图景，然后用更聚焦的场景去探索流程每个阶段的特定业务规则。**

> [!tip] TIP（p202）
> **重要的是要记住：即使场景们住在同一个 feature 文件里，每个场景也应该是独立的。每个场景都应该能独立工作：一个场景不应该依赖前一个场景运行来建立数据或把系统置于某个特定状态。**

**正模式：一串"相关但独立"的场景（Listing 7.6，p202-203，原样保留）**
```gherkin
Scenario: A traveler can look for a hotel by location and price
  Given Bindi needs to travel to New York for business
  And the following hotels have available rooms:
    | Hotel Name | Location | Nightly cost | In policy |
    | Ritz       | Paris    | 400          | Yes       |
    | Hilton     | New York | 600          | Yes       |
    | Conrad     | New York | 800          | No        |
  When she looks for hotels in New York
  Then she should be shown the following hotels:
    | Hotel Name | Location | Nightly cost | In policy |
    | Hilton     | New York | 600          | Yes       |
    | Conrad     | New York | 800          | No        |

Scenario: A traveler books a hotel using their corporate credit card
  Given Bindi is looking for hotels in New York
  When she books a room in the New York Hilton with her corporate card
  Then the booking should be placed on hold
  And the travel plan should be submitted to Logistics for approval

Scenario: Each trip needs to be approved by a logistics officer
  Given Bindi has booked the following trip:
    | Destination | Date       | Nights | Hotel  | Flight |
    | New York    | 15-05-2020 | 3      | Hilton | FH-101 |
  And Logan is a logistics officer
  When Logan reviews his list of tasks
  Then Logan should see the following trips in his inbox:
    | Destination | Date            | Bookings      | Status           |
    | New York    | 15-18 May, 2020 | Flight, Hotel | Pending Approved |

Scenario: Travelers can see their approved upcoming trips
  Given Bindi has booked the following trip:
    | Destination | Date       | Nights | Hotel  | Flight |
    | New York    | 15-05-2020 | 3      | Hilton | FH-101 |
  And the trip has been approved by logistics
  When she reviews her upcoming trips
  Then her upcoming trips should include:
    | Destination | Date            | Bookings      | Status   |
    | New York    | 15-18 May, 2020 | Flight, Hotel | Approved |
```

> [!note] 两个收益（p203）
> 1. **每个场景在语义上建立在前一个之上；你按顺序读它们以获得完整图景。但每个场景都是独立的，并负责建立自己的测试数据。所以，如果一个场景失败，其他的仍然能正确工作。**
> 2. **还有一个更微妙的优势：这些场景中的每一个都是"关于还可能发生什么"的对话的起点。** 例如，**在第三个场景中，Bindi 的行程被批准了。但如果行程没有被批准呢？** —— 这**可能引出另一个完整探索审批流程的 feature 文件**。

#### 7.7 But where are all the details?（p204）

- **你会注意到，我们一直在看的这些场景都非常以业务为中心、非常高层。这正是它们比更细粒度的场景更易维护的原因之一。**
- **不过有时，读者也想知道"用户需要做些什么"的更多细节，才能执行某个特定任务。**
- **在接下来的几章中，你会看到如何在这个层次上编写高层的测试 —— 它们既非常可维护，又仍然为任何需要的人提供所有细枝末节的低层细节。**

**第 7 章 Summary（p204）**
- **你可以通过把例子写成使用 Given...When...Then 格式变体的场景，把它们变成可执行规格说明。**
- **被执行过的场景组织在 feature 文件中。**
- **你可以用内嵌的数据表和表驱动的场景，让场景更简洁、更有表现力。**
- **场景可以用背景信息（Background）和标签来补充。**

---

## 第三部分 How do I build it? Coding the BDD way（p205）

> [!abstract] 第三部分主线
> **Part 2 讲的是对话与协作**；Part 3 **掀开盖子看如何做自动化**。**Part 2 应当被整个团队理解，Part 3 技术性更强，对测试者和开发者更有意义。**
>
> | 章 | 主题 |
> |---|---|
> | 8 | 用工具自动化 Part 2 定义的可执行规格说明 —— 自动化是 BDD 的重要部分，它构成**验证所交付 feature 的自动化验收标准**以及**说明并记录这些 feature 的活文档**的基础 |
> | 9 | 如何结构和组织你的自动化验收标准，让它们**更易理解、更易维护**（和任何代码库一样，自动化验收测试如果写得不好，维护成本会很高） |
> | 10-11 | 为 Web 应用编写自动化验收标准：**为什么以及何时**应把验收标准实现为 web 测试；如何用 **Selenium WebDriver** 写高质量的自动化 web 测试 |
> | 12 | **Screenplay 模式** —— 让你的自动化代码**更灵活、更可扩展**的强大技术 |
> | 13 | 不只是 web 测试：**为纯业务规则和其他不需要通过 UI 验证的需求**实现自动化验收测试的技术 |
> | 14 | 把自动化验收测试引入**既有软件系统**：**Journey Mapping** 帮你识别和可视化高价值工作流与测试场景；**分层架构**帮你设计可扩展的测试自动化框架；示例用 **TypeScript + Serenity/JS** |
> | 15 | 继续探索**测试自动化系统的架构分层**，以及**如何在代码中反映业务词汇**；Serenity/JS 的 API 如何让测试自动化代码**跨测试集成工具可移植**、**易于跨项目和团队共享复用** |
> | 16 | 从自动化验收标准产出**高质量的活文档**；**feature readiness（功能就绪度）** 与 **feature coverage（功能覆盖率）**；以及**写得好的 BDD 单元测试如何充当有效的技术文档** |

### 第 8 章 From executable specifications to automated acceptance tests（p207）

> [!abstract] 第 8 章主线
> 前面几章把验收标准变成了**可执行规格说明（executable specifications）**；本章讲如何写**把这些场景跑起来的测试代码**。
> 关键区分：**场景写好了但还没实现底层代码时 → 报 pending/incomplete（可执行规格说明）；底层代码写好并真正驱动应用、校验结果后 → 才能叫「自动化验收测试（automated acceptance tests）」。**
>
> | 小节 | 内容 |
> |---|---|
> | 8.1 | 自动化场景的基本原理；step definition 的职责 |
> | 8.2 | 用 Java / TypeScript 搭建 Cucumber 项目与目录结构 |
> | 8.3 | 运行器：Java runner 类 + `@CucumberOptions`；JS/TS 命令行 + cucumber.js profile + npm script |
> | 8.4 | glue code：Cucumber 表达式、自定义参数类型、正则表达式、列表与 Data Table |
> | 8.5 | Background 与 Hooks（@Before/@After/@BeforeAll/@AfterAll、tag 表达式、EventListener） |
> | 8.6 | 用 hooks 准备测试环境（内存数据库 H2/HSQLDB） |
> | 8.7 | 虚拟测试环境：Docker + TestContainers（含 SpringBoot `@DynamicPropertySource`） |

> [!note] 本章覆盖范围（原书本章开头 "This chapter covers"）
> - The basic principles of automating your scenario steps
> - The responsibilities of a step definition method
> - Implementing step definitions using Cucumber in Java and TypeScript
> - Setting up virtual environments for your tests
>
> 原书脚注 1：**Gherkin 并不是写可执行规格说明的唯一方式**，只是最常用的一种，所以后续几章的自动化示例都以 Gherkin 为主。

> [!tip] 从可执行规格说明到自动化验收测试的链路（图 8.1，p237）
> `User Stories with acceptance criteria` → **Formulate** → `Executable specifications` → **Automate** →（Developers and testers）→ **Implement and verify** → `Passing automated acceptance tests` / `Potentially shippable product increment`
>
> 图中还有一个 Hornsby 出发的火车示例（T9 / Gordon 方向，7:58、8:05 两班），用于说明表格数据如何进入场景。

Hornsby 出发列车示例（p237，原样保留）：

```gherkin
Given the following departures from Hornsby:
| Line | Direction | Departure |
| T9
| Gordon
| 7:58
|
| T9
| Gordon
| 8:05
|
When Trevor want to travel from Hornsby to Epping at 8:00
Then the following train should be proposed:
| T9 | Northern | 8:05 |
```

> [!warning] 语料抽取问题（非原书错误）
> 上表的三列表格在抽取文本中被拆成了逐行单列（`| T9` / `| Gordon` / `| 7:58`），原书中应为 `| T9 | Gordon | 7:58 |` 与 `| T9 | Gordon | 8:05 |` 两行。复习时以原书 p237 图/表格为准。

> [!info] 补充：持续交付与持续部署（第 8 章开头段落，p237）
> - **持续交付（continuous delivery）**：发布候选版本**通过一系列自动化质量检查**（单元测试、自动化验收测试、自动化性能测试、代码质量指标等）后，**只要业务干系人点头就能立刻推到生产**。
> - **持续部署（continuous deployment）**：与持续交付类似，但**没有人工审批环节**；任何通过自动化质量检查的发布候选版本都会**自动部署到生产**。部署过程本身常用 **Chef、Puppet、Octopus Deploy** 等工具自动化。
> - 两者都要求**对自动化测试套件有极高的信心**。

#### 8.1 Introduction to automating scenarios（p210）

场景只是**松散结构的文本**：它说明你想阐明什么需求、打算如何论证应用满足该需求，但**每一步究竟怎么执行，取决于你的应用与技术选型**。

以第 7 章的场景为例（p210，原样保留）：

```gherkin
Scenario: Flights outside Europe earn points based on distance traveled   
  Given the distance from London to New York is 5500 km       
  And Tara is a Frequent Flyer traveler                       
  When she completes a flight between London and New York     
  Then she should earn 550 points                             
```

四个步骤各自要做的事：

| 步骤 | 文本 | 自动化时要做什么（取决于应用架构） |
|---|---|---|
| 1 | `Given the distance from London to New York is 5500 km` | 配置测试数据库，使 London→New York 的距离为 5500 km。**可以直接往测试库灌数据、调用 web service、或操作 UI**——文本只描述意图 |
| 2 | `And Tara is a Frequent Flyer traveler` | 准备 Tara 这个常旅客对象的状态 |
| 3 | `When she completes a flight between London and New York` | 记录一次 London→New York 的飞行（以便校验积分），具体怎么做需要了解应用与架构 |
| 4 | `Then she should earn 550 points` | 校验结果 |

> [!note] 考点
> **像 Cucumber 这样的工具本身无法把文本场景变成自动化测试，它需要你的帮助**：你必须告诉测试框架每个步骤在你的应用里意味着什么、要如何操作或查询应用。这就是 **step definition（步骤定义）** 存在的理由。
>
> 图 8.2（p239）：**scenario title（场景标题）+ scenario steps（场景步骤）**，其中每个 step 通过 step definition 三要素绑定：① 什么文本触发该 step definition ② step definition 方法 ③ 实现该步骤的代码。

##### 8.1.1 Step definitions interpret the steps（p211）

> Step definitions 本质上是**解释 feature 文件文本、并知道每一步该做什么的代码片段**。

step definition 可用多种编程语言实现，**取决于所用的测试自动化库**；有时**实现 step definition 的语言甚至可以与写应用的语言不同**。

Java（Cucumber，p239，原样保留）：

```java
FlightDatabase flightDatabase = FlightDatabase.instance();
@Given("the distance from {} to {} is {int} km").       
public void recordFlightDistance(String departure,    
                                 String destination,  
                                 int distanceInKm) {  
    flightDatabase.recordTripDistance()             
                  .from(departure)                  
                  .to(destination)                  
                  .as(distanceInKm).kilometres();   
}
```

TypeScript（p240，原样保留）：

```typescript
const flightDatabase = FlightDatabase.instance();
Given('the distance from {} to {} is {int} km',
      function (origin: string, destination: string, distanceInKm: number) {
            flightDatabase.recordTripDistance()
                          .from(departure)
                          .to(destination)
                          .as(distanceInKm).kilometres()
})
```

> [!warning] 原文此处有一处不一致（语料/原书均如此）
> TypeScript 版函数签名第一个参数是 `origin: string`，但方法体里用的是 `departure`（未定义变量）。按语义应为 `origin`。此处照抄原文，仅提示。

C# / SpecFlow（.NET，p240，原样保留）：

```csharp
FlightDatabase flightDatabase = FlightDatabase.instance();
[Given(@"the flying distance between (.*) and (.*) is (.*) km")]
public void DefineTheFlyingDistanceForATrip(string departure,
                                            string destination,
                                            int distance)
{
    flightDatabase.recordTripDistance()
                  .from(departure)
                  .to(destination)
                  .as(distanceInKm).kilometres();
}
```

> [!warning] 原文不一致
> SpecFlow 示例方法参数是 `int distance`，但方法体里用的是 `distanceInKm`；且注解写的是 `the flying distance between`，与 Java/TS 版的 `the distance from` 不同。照抄原文，提示复习时注意。

> [!note] 维护陷阱与对策（p240）
> - 由于 **feature 文件与注解都是自由文本**，改了 feature 文本却忘了改注解（或反之）时，**受影响的场景会重新被标记为 pending**。
> - 现代 IDE（IntelliJ IDEA、Eclipse + Cucumber Eclipse 插件）提供 BDD 插件：可以从场景**跳转到 step definition 代码**，并**高亮没有匹配方法的步骤**。

#### 8.2 Setting up your project（p212）

> [!abstract] 选工具的三个依据
> 1. 团队对某种语言/环境的熟悉程度（以及学习新语言的意愿）；
> 2. 项目正在使用的技术栈；
> 3. BDD 活动的**目标与目标受众**。

本书选用 **Java**（写作时测试自动化中最常用的语言）与 **JavaScript/TypeScript**（增长最快；TypeScript 提供 JS 全部特性 + 类型系统，能减少常见编程错误并让 IDE 更好地理解代码结构）。章末会简要介绍 **.NET 与 Python** 的 BDD 工具。

> [!warning] 核心态度（p213）
> **自动化测试也是代码，和生产代码一样。** 一旦把它们当成「可以随便写写的简单脚本」，麻烦就来了：设计糟糕的验收测试套件会**变成维护负担**——新增功能时修复和更新它们的成本，超过它们给项目带来的价值。

贯穿本章的案例：**Flying High 航空公司 Frequent Flyer（常旅客）应用**——积累与管理积分。

##### 8.2.1 Setting up a Cucumber project in Java or TypeScript（p213）

- Java / Serenity：**Serenity Cucumber Starter** 项目（GitHub：`http://mng.bz/gRKV`），可直接 clone 或在 GitHub 上 **Use as template** 创建自己的项目（图 8.3）。它带有示例配置文件和一个简单 web 测试。
- TypeScript / Serenity/JS：也有若干模板项目（`http://mng.bz/aPp7` 与 `http://mng.bz/yapB`）。

##### 8.2.2 Organizing a Cucumber project in Java（p213）

图 8.4 给出典型 Maven/Gradle Java Cucumber 工程结构（遵循 **Maven 约定**，便于新人阅读）：

| 图中编号 | 位置 | 内容 |
|---|---|---|
| 1 | `src/main` | 应用代码与资源。大型多模块 Maven/Gradle 项目里，**验收测试套件可能只是众多模块之一**，此时 `src/main/java` 里可能根本没有应用代码 |
| 2 | `src/test` | 所有与自动化测试相关的东西，含可执行规格说明 |
| 3 | `src/test/java/.../domain` 等包 | 其他测试自动化框架代码 |
| 4 | `stepdefinitions` 包 | **glue code（胶水代码）**：真正执行 Cucumber 场景步骤的代码 |
| 5 | `AcceptanceTestSuite` | **测试运行器类**，负责执行 feature 文件 |
| 6 | `src/test/resources/features` | **feature 文件目录**（本书遵循此约定）。feature 文件太多时应**按 capability 或其他结构分组**，否则难读 |
| 7 | 构建脚本 | Maven/Gradle 构建脚本 |

##### 8.2.3 Organizing a Cucumber project in TypeScript（p215）

图 8.5 给出典型 Node.js + TypeScript 工程布局：

| 编号 | 位置 | 内容 |
|---|---|---|
| 1 | `src` | 应用代码与资源（Node.js 工程结构远不如 Java 世界统一，取决于作者偏好与所用工具框架） |
| 2 | `features` | feature 文件（Cucumber JS 惯例） |
| 3 | `features/step_definitions`、`features/support` | step definition 库；支撑代码（配置、参数类型定义等） |

> [!note] 重要细节
> **Cucumber JS 默认会在 features 目录下所有 .ts/.js 文件中查找 step definitions**，所以子目录命名只是**约定**——但**很多 IDE 依赖这些约定才能提供代码导航支持**，因此建议遵守。

#### 8.3 Running Cucumber scenarios（p216）

##### 8.3.1 Cucumber test runner classes in Java（p217）

Java 项目需要一个**特殊的运行器类**：里面**没有测试代码，只有配置逻辑**。

Listing 8.1 最简运行器（p217，原样保留）：

```java
package com.manning.bddinaction.frequentflyer;
import net.serenitybdd.cucumber.CucumberWithSerenity;
import org.junit.runner.RunWith;
@RunWith(Cucumber.class)          
public class RunCucumberTest {}     
```

> [!warning] 原文不一致
> Listing 8.1 正文说"这个类会在 `com.manning.bddinaction.frequentflyer` 包及其子目录中查找 feature 文件"，但 import 的是 `net.serenitybdd.cucumber.CucumberWithSerenity`，注解却写 `@RunWith(Cucumber.class)`（未导入 `Cucumber`）。照抄原文。

> [!tip] 缺点
> 这种默认方式会让 feature 文件「藏在包目录里」，**实践中比较混乱、文件难找**。更好的做法是用 `@CucumberOptions` 配置细节。

Listing 8.2 用 `@CucumberOptions` 配置运行器（p217，原样保留）：

```java
package com.manning.bddinaction.frequentflyer;
import io.cucumber.junit.CucumberOptions;
import net.serenitybdd.cucumber.CucumberWithSerenity;
import org.junit.runner.RunWith;
@RunWith(CucumberWithSerenity.class)
@CucumberOptions(
    features = "classpath:features",    
    tags = "@important",                               
    glue = "com.manning.bddinaction.frequentflyer.stepdefinitions",   
    plugin = {"pretty","json:target/cucumber.json"}    
)
public class AcceptanceTestSuite {}
```

`@CucumberOptions` 关键属性：

| 属性 | 作用 |
|---|---|
| `features` | **最重要**：告诉 Cucumber 去哪里找 feature 文件（如 `classpath:features`） |
| `glue` | 告诉 Cucumber 去哪个包找 glue code |
| `tags` | 定义 **tag 或 Cucumber tag 表达式**，只运行测试的一个子集 |
| `plugin` | 增加额外能力，例如把场景**输出到控制台**（`pretty`）、**生成 JSON 测试结果**（`json:target/cucumber.json`） |

##### 8.3.2 Running Cucumber scenarios in JavaScript and TypeScript（p218）

Cucumber JS **不需要运行器类**，直接用命令行，所有配置都作为参数：

```bash
npx cucumber-js \    
    --require-module ts-node/register \   
    --require 'features/**/*.ts' \        
    --tags '@important and not @wip' \     
    'features/**/*.feature'        
```

> [!info] 各参数含义（原书图注）
> - `npx cucumber-js`：调用 cucumber-js 命令行接口
> - `--require-module ts-node/register`：注册 TypeScript 执行支持，**无需先转译成 JavaScript**
> - `--require 'features/**/*.ts'`：扫描所有 .ts 文件以查找 step definitions 与 Cucumber hooks
> - `--tags '@important and not @wip'`：**Cucumber Tag Expression**，决定运行哪些场景
> - 最后的 `'features/**/*.feature'`：告诉 Cucumber 运行哪些 feature 文件

每次都敲这么长很麻烦 → 把它写进项目根目录的 **`cucumber.js`**（Cucumber profile），Cucumber JS 会自动检测该文件：

```javascript
// cucumber.js
module.exports = {
    default: `--require-module ts-node/register --require 
'features/**/*.ts'`,
}
```

于是命令简化为：

```bash
npx cucumber-js 'features/**/*.feature'
```

再进一步，接到 **NPM test script** 上（`package.json`）：

```json
"scripts": {
  "test": "cucumber-js 'features/**/*.feature'"
},
```

之后：

```bash
npm test
```

只跑名字匹配的场景：

```bash
npm test -- --name='Flights outside Europe'
```

只跑匹配 tag 表达式的场景：

```bash
npm test -- --tags='@important and not @wip'
```

> [!note] 双横线 `--` 的含义（p219）
> `--` 是 **NPM 的特殊参数**，指示 NPM 把它后面的参数（`--name`、`--tags` 等）**传给 NPM test 实际执行的脚本**。
> 查看全部可用选项：`npx cucumber-js --help`

#### 8.4 Writing glue code（p219）

Cucumber 的工作方式：**读取 Gherkin 场景 → 为场景中每一行运行对应的代码**；它的职责是判断「这一行该调哪个方法」以及「要传什么测试数据」。

示例场景（p219，原样保留）：

```gherkin
Scenario: Flights within Europe earn 100 points
  Given Tara is a Standard Frequent Flyer member
  When she flies from Paris and Berlin in Economy class
  Then she should earn 100 points
```

> [!warning] 原文疑似笔误
> `When she flies from Paris and Berlin in Economy class` 中的 `and` 按语义应为 `to`（从巴黎飞往柏林）。照抄原文，提示。

Listing 8.3 Java 版最简 step definition（p219，原样保留）：

```java
FrequentFlyerMember member;         
@Given("Tara is a Standard Frequent Flyer member")    
public void aStandardFrequentFlyerMember() {
 member = FrequentFlyerMember.named("Tara")                               
                              .withStatus(FrequentFlyerStatus.Standard);  
}
```

Listing 8.4 TypeScript 版（p219，原样保留）：

```typescript
let member: FrequentFlyerMember;    
Given('Tara is a Standard Frequent Flyer member', function() {
    member = new FrequentFlyerMember({       
        name: 'Tara',
        status: FrequentFlyerStatus.Standard,
    });
});
```

> [!info] 两侧图注
> - Java：把常旅客成员**记录在变量中供后续步骤使用**；用**简单的 builder 方法**创建新成员。
> - TS：**通过把对象字面量注入领域对象构造函数**来创建新成员。

##### 8.4.1 Injecting data with step definition parameters（p220）

上面这段代码能跑但**不灵活**：大量硬编码数据嵌在文本里，加相似场景时会产生**不必要的重复**。例如要写 Silver 会员，就得再写一个方法：

```java
@Given("Tara is a Silver Frequent Flyer member")
public void aSilverFrequentFlyerMember() {
  member = FrequentFlyerMember.named("Tara") 
                              .withStatus(FrequentFlyerStatus.Silver);
}
```

正确做法：**只写一个 step definition 方法，把会员类别作为参数传进去。**

Listing 8.5 带参数的 step definition（p220，原样保留）：

```java
FrequentFlyerMember member;                        
@Given("{word} is a {word} Frequent Flyer member")    
public void aFrequentFlyerMember(String name, String status) {   
    FrequentFlyerStatus statusLevel = FrequentFlyerCategory.valueOf(status);
    member = FrequentFlyerMember.named(name).withStatus(statusLevel);
}
```

> `{word}` 这种占位符记法叫 **Cucumber Expression（Cucumber 表达式）**，表示"一个单词"。

Listing 8.6 用匿名 Cucumber Expression 类型 + 枚举（p220，原样保留）：

```java
FrequentFlyerMember member;                        
@Given("{word} is a {} Frequent Flyer member")    
public void aStandardFrequentFlyerMember(String name,                   
                                         FrequentFlyerStatus status) {  
    member = FrequentFlyerMember.named(name).withStatus(status);
}
```

> [!tip] 匿名类型 `{}`
> `{}` 会**尽力把场景中的文本转换成你在方法签名里声明的参数类型**；**对枚举很好用**，省掉手工 `valueOf`。

**表 8.1 内置 Cucumber Expression 类型（p221，完整保留）**（另见 `http://mng.bz/epzQ`）：

| Parameter Type | Description | Example | Matches |
|---|---|---|---|
| `{int}` | A whole number | `There are {int}` | `There are 5 remaining tasks` |
| `{float}` | A floating-point number | `The box weighs {float} kg` | `The box weighs 7.5 kg` |
| `{word}` | A single word (without whitespace) | `She buys a {word} jersey` | `She buys a blue jersey` |
| `{string}` | A string enclosed in double-quotes | `She flies to {string}` | `She flies to "New York"` |
| `{}` | Matches any expression (works with enums and most basic types) | `She flies to {}` | `She flies to New York` |
| `{biginteger}`（仅 JVM 语言） | A BigInteger parameter | `A population of {biginteger}` | `A population of 5,000,000,000` |
| `{bigdecimal}` | A BigDecimal parameter | `A total value of {bigdecimal}` | `A total value of 99.9876543` |
| `{byte}` | A Byte parameter | `There are {byte} apples` | `There are 500 apples` |
| `{short}` | A Short parameter | `There are {short} apples` | `There are 5,000 apples` |
| `{long}` | A Long parameter | `There are {long} apples` | `There are 50,000,000 apples` |
| `{double}` | A Double parameter | `The box weighs {double} kg` | `The box weighs 7.4987 kg` |

> [!tip] 自动生成 step definition 的两种方式（p249–250）
> 1. **运行测试**：对没有 step definition 的场景运行运行器类，Cucumber 会把**示例代码片段打印到控制台**（`mvn verify` 之后出现 "There were undefined steps. You can implement missing steps with the snippets below:"）：
>
> ```
> $ mvn verify
> …
> There were undefined steps. You can implement missing steps with the 
> ➥ snippets below:
> @Given("Tara is a Frequent Flyer traveler")
> public void tara_is_a_Frequent_Flyer_traveler() {
>     // Write code here that turns the phrase above into concrete actions
> ➥     throw new cucumber.api.PendingException();
> }
> @Then(„she should earn {int} points“)
> public void she_should_earn_points(Integer int1) {
>     // Write code here that turns the phrase above into concrete actions
>     throw new cucumber.api.PendingException();
> }
> …
> ```
> 2. **从 IDE 直接运行**：IntelliJ IDEA 与 Eclipse（Cucumber Eclipse 插件）都支持**直接从 IDE 运行 feature/场景**（写作时只有 IntelliJ IDEA 支持运行单个场景），未定义步骤的片段会输出到控制台；也可以用**右键上下文菜单直接生成 step definition 代码**。
>
> 这些片段只是起点：**通常会漏掉参数**，至少也要**把参数名改得可读**。

##### 8.4.2 Making your Cucumber Expressions more flexible（p222）

> 可执行规格说明首先是**一种文档**，用**业务可读的语言**写成。最好的 Gherkin 场景读起来就像一份普通的规格说明书。

语法细节不到位会分散读者对业务意图的注意力。例如：

```java
@Then("she has been a member for {int} years")
```

能匹配 "for 5 years"、"for 1 years"，但**匹配不了 "for 1 year"**。用括号把字符包起来即可变成**可选**：

```java
@Then("she has been a member for {int} year(s)")
```

> [!tip] 常见可选文本用法（p223）
> 1. **性别灵活**：`@Then("(s)he has been a member for {int} year(s)")` 同时匹配 "she has been a member for 5 years" 与 "he has been a member for 1 year"。
> 2. **同义词**：用**斜杠 `/`** 表示可选的同义单词：
> ```java
> @Then("(s)he has been a member/customer for {int} year(s)")
> ```
> 匹配："she has been a member for 1 year"、"he has been a customer for 5 years"。
>
> **限制**：斜杠这种写法**只对不含空白的单词有效**；更复杂的变体需要用**正则表达式**。

##### 8.4.3 Cucumber Expressions and custom parameter types（p223）

**自定义参数类型（custom parameter types）** 让 step definition 表达式更有意义，同时简化代码：可以用**自己的领域类型**作参数。

原来的写法（匿名类型）：

```java
@Given("{} is a {} Frequent Flyer member")                
public void aFrequentFlyerMember(String name, FrequentFlyerStatus status) {    
    member = FrequentFlyerMember.newMember()
                                .named(name)
                                .withStatus(status);
}
```

定义 `frequentFlyer` 参数类型后，可以直接传 `FrequentFlyerMember`（p223，原样保留）：

```java
@Given("{} is a {frequentFlyer}")
public void aFrequentFlyerMember(String name, FrequentFlyerMember member) {
    this.member = member.named(name);
}
```

Listing 8.7 参数类型定义（p224，原样保留）：

```java
@ParameterType("(Standard|Silver|Bronze|Gold) Frequent Flyer member")   
public FrequentFlyerMember frequentFlyer(String statusName) {            
    FrequentFlyerStatus status = FrequentFlyerStatus.valueOf(statusName);   
    return FrequentFlyerMember.withStatus(status);    
}
```

> [!note] 要点
> - `@ParameterType` 注解标识一个方法：它用**正则表达式**识别场景中要转换的文本并定义允许取值，把它转换成正确的参数类型。
> - **参数类型名默认由方法名派生**（这里是 `frequentFlyer`）；也可以用 `name` 属性显式指定。
> - **ParameterType 方法可以放在 step definition 类里，也可以放在 glue code 包里的任何类中。**
> - 定义好后**极易在其他 step definition 中复用**。

复用示例——场景（p224，原样保留）：

```gherkin
Scenario: 50% bonus points for members who already have 10000 points
  Given Tara is a Silver Frequent Flyer member with 20000 points
  When she completes a flight from Paris to Berlin
  Then she should earn 150 points
```

Listing 8.8 对应 step definition（p224，原样保留）：

```java
@Given("{} is a {frequentFlyer} with {int} points")      
public void aFrequentFlyerMemberWithPoints(String name,
                                           FrequentFlyerMember member,   
                                           int points) {
    this.member = member.named(name).withPoints(points);
}
```

> [!warning] 原文不一致
> 场景标题说 "members who already have **10000** points"，Given 里却是 "with **20000** points"，Then 是 150 分（20000 的 50% 加成对应 Paris–Berlin 100 分 × 1.5 = 150，与 20000 自洽）。标题与步骤数字不一致，照抄原文并标注。

**自定义日期类型**（Cucumber 没有内置日期格式）——场景：

```gherkin
Given Todd joined the Frequent Flyer program on 2020-01-01
```

Listing 8.9 用 `name` 属性定义 `ISO-date` 参数类型（p225，原样保留）：

```java
@ParameterType(name="ISO-date",                 
               value="(\\d{4}-\\d{2}-\\d{2})")    
public LocalDate isoDate(String formattedDate) {
    return LocalDate.parse(formattedDate);
}
```

对应 step definition：

```java
@Given("{} joined the Frequent Flyer programme on {ISO-date}")
public void justJoined(String name, LocalDate date) {…}
```

> [!tip] 正则解释
> `\d{4}-\d{2}-\d{2}`：4 位数字 + 短横线 + 2 位数字 + 短横线 + 2 位数字。用 `name` 属性还能定义**不符合 Java 方法命名规范**的参数类型名（如带短横线的 `ISO-date`）。

##### 8.4.4 Using regular expressions（p225）

Cucumber Expression 不是唯一方式，也可以用**正则表达式（regular expressions）**做字符串模式匹配。

> [!note] 为什么还需要正则
> - **旧版 Cucumber 中，正则是实现 step definition 的唯一方式**，所以老代码库里会看到大量正则；
> - **定义自定义参数类型时也要用正则**。

Listing 8.10 用正则写的 step definition（p225，原样保留）：

```java
@Given("^Tara is a (.*) Frequent Flyer member with (\\d+) points")      
public void aFrequentFlyerMemberWithPoints(FrequentFlyerStatus status, int 
points) {
    member = FrequentFlyerMember.withStatus(status);
    member.setPoints(points);
}
```

> [!warning] 名言警句（p226）
> 正则极其强大，但也出了名地难懂。1990 年代末 Netscape 工程师 **Jamie Zawinski** 的调侃：
> *"Some people, when confronted with a problem, think, 'I know, I'll use regular expressions.' Now they have two problems."*
> 有了 Cucumber Expressions 之后用到正则的机会变少了，但偶尔仍派得上用场；写有效 step definition 所需的正则**范围与复杂度都相对有限**。

**SIMPLE MATCHERS（简单匹配器）**

```java
@Then("^she has been a member for (.*) years")
```

- `.*`：**任意字符（除换行）任意多次**，可匹配 "she has been a member for 5 years"。
- `^`（caret）：表示**字符串开始**，让表达式更少歧义；**某些版本的 Cucumber 用它来判断你是要用正则而不是 Cucumber Expression**。
- `(.*)` 的**括号 = 分组（group）**：Cucumber 靠它知道把文本哪部分转成参数变量。

**MATCHING SPECIFIC TYPES OF CHARACTERS（匹配特定类型字符）**

- `d` 表示数字，`+` 表示"一个或多个"，所以 `d+` 匹配一个或多个数字；字母符号要用反斜杠转义，Java 字符串里写成 `\\d+`：

```java
@Given("^she has been a member for (\\d+) years")
```

**MATCHING SETS OF POSSIBLE VALUES（匹配取值集合）**

用竖线分隔的列表：

```java
@Given ("^Tara is a (Standard|Bronze|Silver|Gold) Frequent Flyer member")
public void aFrequentFlyerMember(FrequentFlyerStatus status) {…}
```

**OPTIONAL CHARACTERS（可选字符）**

Cucumber Expression 里用括号（如 `(s)he`）；正则里用**问号 `?`**：

```java
@Given("^s?he has been a member for (\\d+) years")
```

**NON-CAPTURING GROUPS（非捕获分组）**

有时需要支持多种措辞变体，但**这些变体与要传给方法的参数无关**。用 `?:` 前缀表示**会匹配但不会传给 step definition 方法**：

```java
@Then("^(.*) (?:registers|has registered) on the site")
public void userHasRegistered(String name){…}
```

> 上面可同时匹配 "when Tara registers on the site" 与 "given Tara has registered on the site"。

**表 8.2 Cucumber 场景中常用的正则表达式（p227，完整保留）**

| Regular Expression | Description | Example | Matches |
|---|---|---|---|
| `.*` | Any sequence of characters (including nothing) | `^ (.*) is a frequent flyer` | `Tara is a frequent flyer` |
| `.+` | A sequence of one or more characters | `^ (.+) is a frequent flyer` | `Tara is a frequent flyer` |
| `/d+` | A sequence of one or more digits | `Tara is (/d+) years old` | `Tara is 30 years old` |
| `/d{n}` | A sequence of precisely n digits | `In the year /d{4}` | `In the year 2020` |
| `(a\|b\|c)` | Any one of the listed values | `The status is (red\|amber\|green)` | `The status is red` / `amber` / `green` |
| `?` | An optional character | `s?he purchases a ticket` | `she purchases a ticket` / `he purchases a ticket` |
| `?:` | A non-capturing group | `Tara (?:buys\|has bought) a ticket` | `Tara buys a ticket` / `Tara has bought a ticket` |

> [!warning] 语料抽取问题（非原书错误）
> 表 8.2 中数字正则在抽取文本里被写成 `/d+`、`/d{4}`（正斜杠），原书中应为 `\d+`、`\d{4}`（反斜杠）。表中已按语义保留抽取形式并在此说明。

##### 8.4.5 Working with lists and data tables（p228）

**WORKING WITH SIMPLE LISTS（简单列表）**

单列表格一般可以**自动映射**。场景：

```gherkin
And the available destinations should be:
  | Berlin   |
  | Paris    |
  | New York |
```

step definition 直接接收 `List<String>`：

```java
@Then("the available destinations should be")
public void availableDestinations(List<String> destinations) {…}
```

**WORKING WITH EMBEDDED LISTS（内嵌列表）**

短列表直接写在步骤文本里更可读：

```gherkin
Then the available destinations should be Berlin, Paris, New York
```

做法是定义一个参数类型方法，把文本里的列表转成真正的 List（实际项目中也可以转成枚举列表或领域对象列表）。

Listing 8.11 处理字符串列表的参数类型（p228，原样保留）：

```java
@ParameterType(name = "string-values", value = "(.*)")
public List<String> stringValues(String destinationList) {
    return Stream.of(destinationList.split(","))        
                 .map(String::trim)                 
                 .collect(Collectors.toList());   
}
```

```java
@Then("the available destinations should be {string-values}")
public void availableDestinations(List<String> destinations) {…}
```

**WORKING WITH TABLES（表格）**

场景（p229，原样保留）：

```gherkin
Scenario: Completed flights in the past 90 days can be claimed
  Given Todd joined the Frequent Flyer program on 2020-01-01
  When Todd asks for the following flight to be credited to his account:
    | Flight Number | Date       | Status    |
    | FH-101        | 2019-12-01 | COMPLETED |
    | FH-102        | 2019-12-01 | CANCELED |
    | FH-103        | 2019-08-01 | COMPLETED |
  Then only the following flights should be credited:
    | Flight Number | Date       | Status    |
    | FH-101        | 2019-12-01 | COMPLETED |
```

领域类（Listing 8.12，p229，原样保留）：

```java
import java.time.LocalDate;
public record PastFlight(String flightNumber, 
                         LocalDate scheduledDate, 
                         FlightStatus status) {}
```

默认 Cucumber 用自己的 **`DataTable`** 类传表格。Listing 8.13（p229，原样保留）：

```java
@When("{} asks for the following flight to be credited to his account:")
public void creditFlights(String name, DataTable flights) {   
    List<PastFlight> requestedFlights = flights.asMaps()     
            .stream()
            .map(row -> new PastFlight(                 
                    row.get("Flight Number"),
                    LocalDate.parse(row.get("Date")),
                    FlightStatus.valueOf(row.get("Status"))))
            .collect(Collectors.toList());    
…
}
```

> [!warning] 可读性差
> 这段代码**不够可读，也比 step definition 方法应有的复杂度更高**。更好的做法是把转换逻辑抽到一个用 **`@DataTableType`** 注解的方法里。

Listing 8.14 用 `@DataTableType` 注解（p230，原样保留）：

```java
@DataTableType
public PastFlight mapRowToPastFlight(Map<String, String> entry) {    
    return new PastFlight(entry.get("Flight Number"),               
                          LocalDate.parse(entry.get("Date")),
                          FlightStatus.valueOf(entry.get("Status")));
}
```

于是 step definition 可以直接接收领域对象列表：

```java
@When("{word} asks for the following flight to be credited to his account:")
public void creditFlights(String name, List<PastFlight> requestedFlights) {
    …                        
}    
```

> [!tip] `@DataTableType` 方法放哪都行
> 可以放在使用这些领域对象的 step definition 类里；如果领域对象在很多地方用到，也可以单独成类。

**WORKING WITH MORE COMPLEX TABLES（更复杂的表格）**

真实场景中，同一个领域对象字段很多，而**每个场景只关心其中一部分字段**。

场景（p230，原样保留）：

```gherkin
Scenario Outline: Frequent flyer members are awarded extra points for late 
➥ flights
10 extra points are earned for each hour delayed after 1 hour.
  Given Tracy has traveled on the following flights:
    | Flight Number   | Delayed   | Delayed By   | Extra Points   |
    | <Flight Number> | <Delayed> | <Delayed By> | <Extra Points> |
  When the flight is credited to her account
  Then she should be credited with <Extra Points> additional points
  Examples:
    | Flight Number | Delayed | Delayed By | Extra Points |
    | FH-101        | No      |            | 0            |
    | FH-102        | Yes     | 10m        | 0            |
    | FH-102        | Yes     | 60m        | 10           |
    | FH-103        | Yes     | 2h30m      | 20           |
    | FH-104        | Yes     | 5h         | 50           |
```

扩展后的领域类（Listing 8.15，p231，原样保留）：

```java
public record PastFlight(String flightNumber,
                         LocalDate scheduledDate,
                         FlightStatus status,
                         Boolean wasDelayed,
                         Period delayedBy,
                         String boardingPassNumber) {}
```

难点是**让 step definition 方法能应付不同的表结构**。一种做法是**逐字段检查，未提供时使用合理默认值**（Listing 8.16，p231，原样保留）：

```java
@DataTableType
public PastFlight mapRowToPastFlight(Map<String, String> entry) {
    return new PastFlight(
            optional(entry.get("Flight Number"),"FT-101"),
            LocalDate.parse(optional(entry.get("Date"), "2020-10-01")),
            FlightStatus.valueOf(optional(entry.get("Status"), "COMPLETED")),
            isDelayed(entry),
            delayDurationOf(entry));
}
private <T> T optional(T cellValue, T defaultValue) {
        return Optional.ofNullable(cellValue).orElse(defaultValue);
}
private Boolean isDelayed(Map<String, String> entry) {
        if (entry.get("Delayed") == null) { return false; }
        return (entry.get("Delayed").equalsIgnoreCase("Yes"));
}
private Duration delayDurationOf(Map<String, String> entry) {
    if (entry.get("Delayed By") == null) { return Duration.ZERO; }
    return Duration.parse("PT" + entry.get("Delayed By"));
}
```

> [!warning] 原文不一致（p231）
> Listing 8.16 构造 `PastFlight` 时只传了 5 个参数（flightNumber、scheduledDate、status、wasDelayed、delayedBy），而 Listing 8.15 的 record 有 6 个字段（多一个 `boardingPassNumber`）；且 `delayDurationOf` 返回 `Duration`，而 record 声明的字段类型是 `Period`（应为 `Duration delayedBy`）。照抄原文，仅标注。

> [!info] 现实中的其他做法（p232）
> 有的团队用 **JSON 或 Excel 模板文件**保存默认值，**只更新表格里指定的字段**。

#### 8.5 Setting up and tearing down with backgrounds and hooks（p232）

场景往往需要系统处于特定状态：数据库里有特定记录、用户是特定类型或有特定权限、某些操作已经执行过。

> [!abstract] 三条要求
> 在自动化任何验收标准之前，必须确保系统处于**正确且已知的初始状态**；很多自动化验收标准（尤其端到端的）需要读写数据库、或准备其他格式的输入数据；有些测试还需要文件系统、远程 web service 等资源。**这些都必须能够快速、精确、自动地搭建好。**

> [!info] 建议复习原书图表：第 232 页 - 图 8.6
> **核心结论：自动化数据准备是自动化验收标准的关键组成部分。** 漫画讽刺的场景是——"验收标准都自动化好了！" "它们跑完要三周！" "当然啦，Joe 配数据要 14 天……然后跑 15 分钟。"**如果数据准备不自动化，测试自动化就是空谈。**

##### 8.5.1 Using background steps（p232）

**Background 步骤在每个场景开始前执行**，是放置"对所有场景都成立的上下文/准备信息"的好地方。

Feature（p232，原样保留）：

```gherkin
Feature: Earning Frequent Flyer points from flights
  In order to improve customer loyalty
  As an airline sales manager
  I want travelers to earn frequent flyer points when they fly with us
```

业务规则（p233）：积分取决于**飞行距离、舱位、当前会员等级**；不同航线积分由市场部按其标准决定；**Silver 会员额外加 50%，Gold 会员双倍**。

Background（p233，原样保留）：

```gherkin
Background:
  Given the following flight points schedule:
    | From     | To          | Class    | Points |
    | London   | New York    | Economy  | 550    |
    | London   | New York    | Business | 800    |
    | London   | New York    | First    | 1650   |
    | New York | Los Angeles | Economy  | 100    |
    | New York | Los Angeles | Business | 140    |
    | New York | Los Angeles | First    | 200    |
  And the following flyer types multipliers:
    | Status   | Multiplier |
    | Standard | 1.0        |
    | Silver   | 1.5        |
    | Gold     | 2.0        |
```

建立在此之上的场景（p233，原样保留）：

```gherkin
Scenario: Travelers earn points depending on the points schedule
  Given Stacy is a Standard Frequent Flyer member
  When she flies from London to New York in Economy class
  Then she should earn 550 points
```

```gherkin
Scenario Outline: Travelers earn more points in higher cabin classes
  Given Silvia is a Silver Frequent Flyer member
  When she flies from <From> to <To> in <Cabin> class
  Then she should earn <Points Earned> points
  Examples:
    | From     | To          | Cabin    | Points Earned | Notes             |
    | London   | New York    | Economy  | 550           | International leg |
    | New York | Los Angeles | Business | 800           | Domestic leg      |
    | New York | London      | First    | 1650          | Return trip       |
```

```gherkin
Scenario Outline: Higher frequent flyer status levels earn more points
  Given Tracy is a <Status> Frequent Flyer member
  When she flies from <From> to <To> in Business class
  Then she should earn <Points Earned> points
  Examples:
    | From     | To          | Status   | Points Earned |
    | London   | New York    | Standard | 800           |
    | New York | Los Angeles | Silver   | 210           |
    | New York | London      | Gold     | 1600          |
```

> [!warning] 原文数据可疑（p234）
> 第二个 Outline 里 Silver 会员飞 London→New York Economy 期望 550 分，但正文规则说 **Silver 额外 +50%**（应为 825）；Business 800 分按规则 Silver 应为 1200。第三个 Outline 中 New York→Los Angeles Silver Business 期望 210（140×1.5 = 210 ✓），New York→London Gold Business 期望 1600（800×2 = 1600 ✓）。**第二个 Outline 的数字与 1.5 倍规则不一致**，复习时注意（可能是原书示例本身有意简化，也可能是笔误）。

Listing 8.17 Background 步骤的 step definition（p234，原样保留）：

```java
@DataTableType
public PointsSchedule pointsSchedule(Map<String, String> row) {
    return PointsSchedule.from(row.get("From"))
                         .to(row.get("To"))
                         .flyingIn(CabinClass.valueOf(row.get("Class")))
                         .earns(Integer.parseInt(row.get("Points")));
}
@Given("the following flight points schedule:")
public void theFollowingFlightPointsSchedule(List<PointsSchedule> 
➥ pointSchedules) {
    flightDatabase.addPointSchedules(pointSchedules);
}
```

> [!note] 考点
> **Background 步骤的 step definition 写法与普通步骤完全一样**；对 Cucumber 来说，一个步骤出现在 Background 里还是普通场景里**没有任何区别**。

> [!question] 什么时候不该用 Background？
> 当要做的准备工作**过于技术性、业务读者不关心、或与实现细节强绑定**时，就不该暴露在场景里 → 用 **hooks**。

##### 8.5.2 Using hooks（p234）

> [!abstract] Background vs Hooks
> - **Background 步骤是面向业务、业务可读的**：只应包含业务读者关心的信息。
> - 但有时需要搭建系统其他方面（打开浏览器、建数据库、测试结束后清理测试数据）→ 用 **hooks**。
> - **Hook 是在生命周期的不同时点被调用的方法**，你可以在其中注入自定义代码来维持测试数据和环境。**所有 BDD 工具都支持某种 hook 机制**，细节各异。

**INTERVENING BEFORE AND AFTER A SCENARIO（在场景前后介入）**

Listing 8.18 / 8.19 每个场景前准备数据（p235，原样保留）：

```java
@Before                                    
public void prepareStaticData() {
    FlightDatabase.instance().setupAirports();
    FlightDatabase.instance().initialiseDefaultFlightPlans();
}
```

```typescript
Before(async function () {   
    await FlightDatabase.instance().setupAirports();          
    await FlightDatabase.instance().initialiseDefaultFlightPlans();
});
```

> [!tip] 为什么要每个场景前重置
> 若应用使用数据库，**在每个测试前自动重建 schema 并灌入合理的预定义参考数据**：这样**任何测试都不会因为往库里加了意外数据而破坏另一个测试**，也保证**每个场景相互独立、不依赖其他场景先执行**。
> 好习惯：**让每个场景自己负责自己的测试环境与数据，使其能独立运行。**
>
> **Cucumber 所有 step definition 函数（Given/When/Then 以及 Before/After/BeforeAll/AfterAll）都支持返回 Promise 的异步函数**；TypeScript 里用 `async/await` 简化异步调用。

**GETTING MORE INFORMATION ABOUT THE SCENARIO（获取场景信息）**

Listing 8.20（p236，原样保留）：

```java
@After                                
public void logScenarioResult(Scenario scenario) {    
    System.out.println(scenario.getName() + ":" + scenario.getStatus());
}
```

> 可用于日志与排障：拿到**场景名**、**是否通过**等。

**INTERVENING BEFORE AND AFTER SPECIFIC SCENARIOS（只针对特定场景）**

有些测试是 web 测试需要开浏览器：想在 `@Before` 里打开、`@After` 里关闭，但**不希望不涉及 UI 的场景也开浏览器**。做法：**tag + hook**。

第一步，给场景打 tag（p236，原样保留）：

```gherkin
@web
Scenario: Travelers earn points depending on the points schedule
  Given Stacy is a Standard Frequent Flyer member
  When she flies from London to New York in Economy class
  Then she should earn 550 points
```

Listing 8.21 Java 版（p236，原样保留）：

```java
WebDriver driver;
@Before("@web")
public void prepareDriver() {     
    driver = new ChromeDriver();
}
@After("@web")              
public void closeBrowser() {
    driver.quit();
}
```

Listing 8.22 TypeScript 版（p237，原样保留）：

```typescript
let driver: WebDriver;
Before({ tags: '@web' }, function () {   
    driver = new ChromeDriver();
});
After({ tags: '@web' }, async function () {   
    await driver.close();
});
```

> [!note] 考点
> - 传给注解的参数叫 **tag 表达式**：可以是单个 tag（`@web`），也可以是逻辑组合（`@web and @smoketest`、`@web and not @backend`）。
> - **Cucumber JS 的 tagged hook 用对象字面量作为第一个参数**（`{ tags: '@web' }`）；除 `tags` 外还支持 **`timeout`（毫秒）**，用来覆盖默认 5 秒超时（例如在性能较弱的环境里给 DatabaseContainer 10 秒启动时间）。

**INTERVENING AT THE START AND END OF A FEATURE（在整个测试运行开始/结束时介入）**

> [!warning] 折中
> 多数场景需要**全新的环境**（否则前面场景的结果会干扰后面的场景，导致不可预测的失败）。但有时你只想**在整个测试运行开始时准备一次**环境——例如启动一个 **Docker 实例**，然后给所有场景复用。

Listing 8.23 TypeScript `BeforeAll` / `AfterAll`（p237，原样保留）：

```typescript
let dbContainer: StartedTestContainer;
BeforeAll({ timeout: 10 * 1000 }, async () => {   
    dbContainer = await new DatabaseContainer(dbConfig).start();    
});
AfterAll(async () => {
    await dbContainer.stop();   
});
```

Listing 8.24 Java 版（Cucumber 7 引入 `@BeforeAll` / `@AfterAll`，p237，原样保留）：

```java
@BeforeAll
public void prepareStaticData() {
    TestDatabase.instance().setupAirports();
    TestDatabase.instance().initialiseDefaultFlightPlans();
}
```

> [!warning] 并发陷阱（p238）
> 用静态变量"只初始化一次"的做法在很多情况下没问题，但**取决于代码如何实现，它可能不是线程安全的**：**并行跑测试时可能出问题**（同一段代码被多个线程同时执行）。

**USING CUCUMBER EVENTLISTENERS（用事件监听器）**

另一种在生命周期介入的方式：**Cucumber EventListeners**。多写一点代码，但比静态变量**更干净、更模块化**。

写法：写一个实现 `io.cucumber.plugin.EventListener` 接口的类，该接口只有一个方法 `setEventPublisher()`；在其中为你关心的事件注册处理器（这里是测试运行开始/结束）。

Listing 8.25（p238，原样保留）：

```java
public class DatabaseServerHandler implements EventListener {
    @Override
    public void setEventPublisher(EventPublisher eventPublisher) {
        eventPublisher.registerHandlerFor(TestRunStarted.class,    
                event -> {
                    TestDatabase.instance().startServer();
                    TestDatabase.instance().initialiseDefaultFlightPlans();
                });
        eventPublisher.registerHandlerFor(TestRunFinished.class,     
                event -> {
                    TestDatabase.instance().stopServer();
                });
    }
}
```

注册方式：把监听器类的全路径放进运行器类的 `plugin` 属性。

Listing 8.26（p238，原样保留）：

```java
@CucumberOptions(
        plugin = {"com.manning.bddinaction.plugins.DatabaseServerHandler"}, 
        features = "classpath:features"
)
public class AcceptanceTestSuite {}
```

#### 8.6 Preparing your test environments using hooks（p238）

> 本节看如何用 hook 方法配合开源工具来准备测试数据与测试环境。

##### 8.6.1 Using in-memory databases（p239）

- Hook 最常见的用途之一就是在场景（或一组场景）执行前准备测试数据库。
- 很多团队用**内存数据库 H2 或 HSQLDB** 存测试数据：**创建快、销毁快**，所以**每个场景都能用一套全新的测试数据**。

#### 8.7 Using virtual test environments（p239）

> [!abstract] 为什么需要虚拟环境
> 内存数据库快而方便，但有短板：
> - 有些应用会用到**只有生产数据库才有的特性**（专有数据类型、存储过程）；
> - 许多应用还依赖**消息队列、NoSQL 数据库、分布式缓存**等组件。
>
> 因此很多团队更愿意在**更接近生产的环境**里跑集成与端到端测试。

传统做法的问题：专用测试环境**本地难以复现**、**必须先部署才能测试 → 反馈变慢、形成瓶颈**、环境**不稳定**（还被用于手工/探索性测试，可能被部署或更新打断）。

替代方案：**用虚拟化在本地跑一个生产级环境**，最常用工具是 **Docker**。

> [!info] 建议复习原书图表：第 239 页 - 图 8.7
> **核心结论：用一个 Docker 容器跑数据库实例的简单测试架构。** 测试用例（Test case）→ 被测应用（Application under test）→ PostgreSQL Database（容器内）。容器把应用/服务及其**全部依赖**打包，随取随用；可按需启动 Postgres / MongoDB、Apache Kafka、Elasticsearch，甚至用 **Docker Compose** 起一整套定制服务。

Java 项目里最简单的用法是开源库 **TestContainers**（`https://www.testcontainers.org`）。

##### 8.7.1 Using TestContainers to manage Docker containers for your tests（p240）

- 底层用 Docker（参考 `https://www.docker.com/get-started`），**可以启动任何能被打包成 Docker 容器的应用或服务**；
- **开箱支持**关系型与非关系型数据库、ElasticSearch、Kafka、RabbitMQ 等；
- 更定制化的服务可以**集成 Docker Compose**，或**提供自己的 Docker 配置文件创建自定义镜像**；
- 与 **JUnit、Spock** 等单元测试框架集成良好，是**加速传统集成测试**的好办法。

**THE TESTCONTAINERS DEPENDENCIES（依赖）**

Gradle 示例（PostgreSQL，p240，原样保留）：

```groovy
testCompile "org.testcontainers:testcontainers:1.15.0-rc2"
testCompile "org.testcontainers:postgresql:1.15.0-rc2"
```

> 需要主 `testcontainers` 库 + **你具体要用的容器对应的依赖**。

**STARTING A TESTCONTAINERS INSTANCE（启动实例）**

每个受支持的数据库/应用有自己的类（`PostgreSQLContainer`、`MongoDBContainer`、`KafkaContainer`）；需要任意 Docker 实例时用 `GenericContainer` 类。

Listing 8.27 创建并启动 PostgreSQL 实例（p240，原样保留）：

```java
PostgreSQLContainer container = new PostgreSQLContainer("postgres:13.0")  
        .withDatabaseName("integration-tests-database")   
        .withUsername("sa")                               
        .withPassword("sa");                              
container.start();                    
String jdbcUrl = container.getJdbcUrl();   
```

- `start()` 启动容器，**必要时自动下载镜像**；
- `getJdbcUrl()` 取数据库连接 URL。

Listing 8.28 封装成自己的类（p241，原样保留）：

```java
public class TestDatabase {
    private static PostgreSQLContainer container
            = new PostgreSQLContainer("postgres:11.1")
                    .withDatabaseName("integration-tests-db")
                    .withUsername("sa")
                    .withPassword("sa");
    public static PostgreSQLContainer getInstance() {
        container.start();
        return container;
    }
}
```

> [!note] 性能取舍
> 共享一个数据库实例有时是出于性能考虑，但**启动一个 TestContainers 实例通常快到完全可以每个测试用一个新实例**。

- 在 Cucumber 中可以在 **`@Before` hook 里创建新实例**来做到"每测试一实例"；
- 若想让容器逻辑与 glue code 分离，可以把上面这个类改成**线程安全**——简单办法是用 **`ThreadLocal`** 为每个线程维护独立实例。

Listing 8.29（p241，原样保留）：

```java
public class TestDatabase {
    private static ThreadLocal<PostgreSQLContainer> container
            = ThreadLocal.withInitial(
            () -> new PostgreSQLContainer("postgres:11.1")
                    .withDatabaseName("integration-tests-db")
                    .withUsername("sa")
                    .withPassword("sa")
    );
    public static PostgreSQLContainer getInstance() {
        container.get().start();
        return container.get();
    }
}
```

**INTEGRATING TESTCONTAINERS WITH CUCUMBER AND SPRINGBOOT（与 SpringBoot 集成）**

> [!warning] 真正的难点
> 把 TestContainers **动态生成的服务器地址注入到应用代码里**，让应用指向正确的数据库和服务——这才是最棘手的部分。

若用 SpringBoot，一个实用技巧是用 **`@DynamicPropertySource`** 注解，**以编程方式覆盖 Spring 配置属性**。

Listing 8.30（p242，原样保留）：

```java
@SpringBootTest
@ContextConfiguration
public class EarningPointsStepDefinitions {
    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", 
                     TestDatabase.getInstance()::getJdbcUrl);
        registry.add("spring.datasource.username",
                     TestDatabase.getInstance()::getUsername);
        registry.add("spring.datasource.password",
                     TestDatabase.getInstance()::getPassword);
    }
    
    @Autowired
    PointsScheduleRepository pointsScheduleRepository;
    
    @Given("the following flight points schedule:")
    public void setupFlightPointsSchedule(List<PointsSchedule> 
pointsSchedules) {
        pointsScheduleRepository.deleteAll();
        pointsSchedules.forEach(
                schedule -> pointsScheduleRepository.save(schedule)
        );
    }
}
```

> [!info] TypeScript 做法
> 原书提示：TypeScript 版的对应做法见本书 GitHub 仓库（本章未展开）。

#### 第 8 章 Summary（p242）

- 要运行可执行规格说明，需要用所选语言（本章聚焦 Java 与 JavaScript/TypeScript）**为每个步骤编写自动化测试代码**。
- **Hooks 与 background 步骤**可用于准备测试环境或事后清理。
- 许多团队用 **Docker** 创建和管理虚拟测试环境；**TestContainers** 库是在测试代码里管理 Docker 实例的便捷方式。
- **下一章**：如何编写**驱动 web 界面**的自动化验收测试。

### 第 9 章 Writing solid automated acceptance tests（p243）

> [!abstract] 第 9 章主线
> 第 8 章解决了"怎么把可执行规格说明跑起来"，第 9 章解决"怎么让它**活得久**"。本章关注能帮助你写出 **meaningful（有意义）、reliable（可靠）、maintainable（可维护）** 的自动化验收测试的实践与原则。
>
> 三个核心手法：**industrial-strength 的四条规则** → **persona / known entities 管理测试数据** → **三层抽象隔离变化**。

#### 9.1 Writing industrial-strength acceptance tests（p244）

**写一个简单的自动化测试并不难。** 网上有大量资源教你为各种技术写自动化测试，本书后面也会讲几种。**难的是确保你的测试经得起时间的考验。** 四个灵魂拷问：

1. 几个月后，你的测试**还能继续提供有用的反馈**吗？
2. 随着代码库增长，它们会**变得越来越难维护**吗？
3. 它们会变得 **brittle and fragile（脆弱易碎）**，以至于团队在它们失败时**不愿去修**吗？
4. 许多团队投入巨大精力构建了庞大复杂的测试套件，**最终却弃之不用**——因为发现**维护与更新的成本超过了它们提供的反馈价值**。

> [!note] 健康测试套件的一句话标准
> **一个写得好的自动化验收测试套件中的测试，应该要么 passing，要么 pending。**
> **一个失败的自动化验收测试，应当是一面要求开发团队立即关注的红旗（red flag）。**

[!warning] 最典型的恶性循环（务必记住这条链）
测试因偶发技术问题频繁失败 → **团队失去对测试作为反馈机制的信心**，也就**更没动力去修** → 构建里总有那么几个坏测试 → 团队**麻木**、不再看 → **自动化验收标准不再履行其"提供项目当前健康状况反馈"的首要职责**。

> [!info] 建议复习原书图表：第 244 页 - 图 9.1
> **核心结论**：漫画对白——新人："Dude, the acceptance tests are all broken! It's a disaster!" 老手："Don't sweat it; they've been like that since sprint 3. We just don't look anymore." **验收测试失败太频繁会导致团队麻木（complacency）。**

**前置投入是值得的**：这是一个重要问题，**值得在前期投入一些精力**，确保你为自动化验收标准所花的时间能在项目期间乃至之后**结出全部果实**。

> [!tip] 核心态度（原文金句）
> **自动化测试跟任何其他代码一样——如果你希望它们健壮且易于维护，就需要在设计上花点功夫，并把它们写得清晰易懂。**

**谁该写这些测试？**

> **最好的自动化验收测试，往往是测试人员与开发人员协作的产物。** 写好自动化验收测试**需要与编写优秀生产代码相同的软件工程技能、纪律和工匠精神（craftsmanship）**。

**为什么测试自动化常得不到应有的重视？——历史原因：**

| 原因 | 说明 |
|---|---|
| 历史包袱 | 多年来，**test automation 一直等同于 test scripts（测试脚本）** |
| 投入意愿低 | 团队**不愿意在"写脚本"上投入太多精力**，觉得不如去写生产代码 |
| 工具限制 | 许多较传统的测试工具确实使用脚本语言，这些语言**对标准软件工程实践支持很差，甚至根本不鼓励**——例如**为消除重复代码而重构**、**编写可复用组件**、**以整洁可读的方式写代码** |

**好自动化验收测试必须遵守的四条关键规则（四条都要能背出来）：**

| # | 规则 | 具体含义 |
|---|---|---|
| 1 | **It should communicate clearly**（沟通清晰） | 自动化验收测试**首先是沟通工具**。措辞与语义很重要；测试需要清楚解释它们所演示的业务行为，需要向干系人、BA、测试人员及其他团队成员说明**应用打算支持哪些业务任务**，并**说明它是如何支持的**。理想情况下，这些测试**应当比项目的开发阶段活得更久**，继续帮助**维护团队 / BAU**（business as usual，应用部署上线后负责照看它的团队；在许多组织中这是与开发项目不同的另一个团队）理解项目需求及其实现方式 |
| 2 | **It should provide meaningful feedback**（提供有意义的反馈） | 如果一个测试失败，**开发者应当能够理解其背后的需求在试图达成什么，以及它是如何与应用交互来做到这一点的** |
| 3 | **It should be reliable**（可靠） | 团队要能从测试结果中获得价值，就必须**能信任测试结果**。**当且仅当**应用满足其背后的业务需求时测试应通过，不满足时应失败。**如果测试因技术原因失败，问题应当易于隔离、易于修复。**（这听起来理所当然，但要确保较复杂的测试遵守这条，需要细心与纪律） |
| 4 | **It should be easy to maintain**（易于维护） | 一个在应用更新或修改时频繁失败、或需要持续维护才能保持最新的测试，**很快就会变成开发团队的负债（liability）**。如果这种情况太频繁，**开发者往往会干脆停止更新测试，把它们丢在坏掉的状态**。一旦如此，测试结果带来的任何有用反馈都丢失了，构建测试套件投入的时间也就白费了 |

> [!question] 自测
> 1. 为什么"构建里总有 3 个坏测试"比"全部通过但覆盖不足"更糟？
> 2. pending 与 failing 的区别是什么？为什么 pending 是可接受的？
> 3. 规则 3 里的"if (and only if)"双向约束分别排除了哪两类坏测试？

#### 9.2 Using personas and known entities（p246）

第 7 章讲过用 **fluent builders** 干净可读地描述应用或系统中对象的初始状态。**另一种描述场景初始状态的非常有用的技术是 persona（人物角色）或 known entities（已知实体）。**

> [!note] persona 的定义（来自 UX 领域）
> 在用户体验（UX）领域，**persona 是虚构人物（fictional characters），用来代表将要使用系统的不同类型的人**。一个 persona 通常带有非常详细的描述，**从这个虚构人物的姓名、邮箱地址，到他们的兴趣、爱好与工作习惯，无所不包**。

##### 9.2.1 Working with persona in your scenarios（p246）

**核心机制：persona 把一组精确的数据收纳在一个众所周知的名字之下。** 所以当你在下面这个场景里提到 Jane 时，**团队里的每个人都知道你在说谁**。

```gherkin
Scenario: Registering online for a new Frequent Flyer account
  Given Jane is not a Frequent Flyer member
  When Jane registers for a new account
  Then she should be sent a confirmation email
  And she should receive 500 bonus points
```

**好处：** 每当场景中提到 Jane，测试代码就会去查对应的 persona 详情。例如在第二步（`When Jane registers for a new account`）中，测试代码可以**引用 Jane 的全部详情来填完注册表单，而这些详情不需要出现在场景本身里**。

> [!info] 建议复习原书图表：第 246 页 - 图 9.2
> **核心结论**：persona 卡片的字段样例（Flying High 的 "Casual Flying High Customer: Jane"）——First name: Jane / Last name: Smith / Email: jane@acme.com / DOB: 29/08/1981 / Phone: 0123456789 / Address: 10 Partridge Street, Dandenong；外加 Background（Jane 是墨尔本一家制药公司的客户经理）、Family（已婚，两个孩子）、Preferred communication（邮件与电话）、**Seating preference: Aisle**、Flying profile（每月飞两三次，哪家便宜坐哪家）。

**实现方式的选择（取决于具体应用）：**

| 方式 | 说明 |
|---|---|
| 外部文件 | persona 数据存在外部文件中，如 **JSON 文件**或 **properties 文件** |
| 测试数据库 | 默认 persona 数据存在**测试数据库**中，并在**每个测试开始时初始化** |

##### 9.2.2 Storing persona data in HOCON（p247）

**一种非常便捷的外部文件存储方式：使用 Typesafe config 库**（`https://github.com/lightbend/config`）。这个开源库允许你用 **HOCON** 格式（`https://github.com/lightbend/config/blob/master/HOCON.md`）存储数据。

> [!tip] HOCON 是什么
> **HOCON 是 JSON 的超集**，被许多开源工具用作配置文件格式。**比纯 JSON 更灵活、更易读**，是存储测试数据、表示场景中所出现 persona 的极佳方式。

**Listing 9.1（原样保留）——描述两个 persona（Jane 与 Terry，个人详情不同）：**

```hocon
Jane: {
  firstName: Jane
  lastName: Smith
  email: "jane@acme.com"
  street: 10 Partridge Street
  city: Dandenong
  state: Victoria
  postCode: 3175
  country: Australia
  telephone: "0123456789"
  dateOfBirth: 1981-08-29
}
Terry: {
  firstName: Terry
  lastName: Traveler
  email: "terry@dummy-email.com"
  street: 100 Main Street
  city: Dublin
  country: Ireland
}
```

**场景第一步的 step definition 通过 persona 名字检索对应详情：**

```java
Traveler travelerDetails;
@Given("{} is not a Frequent Flyer member")
public void notAFrequentFlyer(String name) {
    travelerDetails = TravelerPersonas.findByName(name);
}
```

**Listing 9.2（原样保留）——幕后的 `TravelerPersonas` 类用 Typesafe Config API 从 `src/test/resources/testdata` 目录下的 `travelers.conf` 测试文件读取 persona 数据：**

```java
import com.typesafe.config.Config;
import com.typesafe.config.ConfigFactory;
public class TravelerPersonas {
    private static Config travelers 
        = ConfigFactory.load("testdata/travelers");
    public static Traveler findByName(String name) {
        Config travelerDetails = travelers.getConfig(name);
        return new Traveler(
                travelerDetails.getString("firstName"),
                travelerDetails.getString("lastName"),
                travelerDetails.getString("email"),
                travelerDetails.getString("street"),
                travelerDetails.getString("city"),
                travelerDetails.getString("state"),
                travelerDetails.getString("postCode"),
                travelerDetails.getString("country"),
                travelerDetails.getString("telephone"),
                travelerDetails.getString("dateOfBirth")
        );
    }
}
```

> [!tip] 思路推广：known entities
> 同样的做法可用于其它类型的测试数据。**团队定义 known entities（已知实体）——处于众所周知状态的领域对象。** 例如，一个处理**银行对账单文件传输**的银行应用，可以**定义几种标准文件类型，然后只指定在某个场景中取值不同的那些字段**。

#### 9.3 Layers of abstraction（p248）

**问题陈述：自动化验收测试需要稳定可靠。当应用中发生小改动时，你不应该为了维持测试套件能跑而去更新几百个验收测试。维护自动化验收测试永远不该成为你拥抱变化的障碍。**

**然而现实恰恰相反：** 许多团队刚开始自动化验收标准时就是这样——**一个常用 web 页面上的一处小改动，会弄坏一大片测试**，开发者必须**逐个修复**才能让套件重新工作。这是**吃力不讨好、没有产出的工作**，也**丝毫不能鼓励团队去自动化更多的验收测试**。

**解法：应用一条基本的软件工程原则——layers of abstraction（抽象分层）。**

> [!note] 分层如何起作用
> **抽象分层把实现细节藏在函数或对象内部。** 这让**高层更干净、更易理解**，并**把它们与隐藏在低层内部的实现细节变化隔离开来**。

**写自动化验收标准时，用分层可以帮你把测试中更易变的低层实现细节，与更高层、更稳定的业务规则隔离开：**

| 层 | 稳定性 | 变化的驱动来源 |
|---|---|---|
| **高层业务规则** | 相对稳定 | **由业务驱动**（业务改主意或理解演进） |
| **低层实现细节**（屏幕布局、字段名、低层库如何调用） | 变化更频繁 | **由技术约束驱动** |

→ **当低层实现层发生变化时，对自动化验收标准的影响应当是最小的。**

> [!tip] 经验法则
> **有经验的 BDD 实践者通常在其测试中至少使用三层抽象。**

> [!info] 建议复习原书图表：第 249 页 - 图 9.3
> **核心结论**：三层——**Business Rules layer**（Stable / Readable）→ **Business Flow layer** → **Technical layer**（Volatile / Technical，Changes frequently）。 volatileness 与 clarity 两个轴正交：**越往上越稳定、越可读；越往下越易变、越技术化**。

三层分别是（下面 9.3.1–9.3.4 逐一展开）：

1. **Business Rules layer**（9.3.1）
2. **Business Flow layer**（9.3.2）
3. **Business tasks / system interactions**（9.3.3）
4. **Technical layer**（9.3.4）

> [!info] 建议复习原书图表：第 250 页 - 图 9.4
> **核心结论**：以 `Scenario: Registering online for a new Frequent Flyer account` 为例，图上把四行 Gherkin 分别标注为 **"This rule only applies to new members"（Given）**、**"The high-level action under test"（When）**、**"The expected outcomes"（Then / And）**，下方依次是 **Business Rules → Business Flow (glue code) → Business tasks and system interactions → Interaction components (UI locators, REST end-points, …)**。**每一层都使用其下一层的服务来实现一个 scenario。**

> [!info] 建议复习原书图表：第 251 页 - 图 9.5
> **核心结论**：把图 9.4 的代码映射回层次——**Scenarios / Feature files = Business Rules layer**；**Step definitions（"glue code"）= Business Flow layer**；**Business tasks = 业务任务**；**System interactions（UI locators、REST end points、…）= Technical layer**。
> 原文脚注 1 引用：Gojko Adzic, "How to implement UI testing without shooting yourself in the foot", `http://gojko.net/2010/04/13/how-to-implement-ui-testing-without-shooting-yourself-in-the-foot-2/`。

##### 9.3.1 The Business Rules layer describes the expected outcomes（p249）

**Business Rules layer 用高层业务术语描述被测需求。**

| 工具情形 | 表现形式 |
|---|---|
| 使用 Cucumber、SpecFlow 这类 BDD 工具 | 业务规则通常就是 **feature file 中的一个 scenario**，采用**表格或叙述结构**（如本章前面看到的那个） |
| 其它情形 | 也可以用其它测试自动化库来自动化业务规则层，例如 **JUnit / TestNG**（Java）、**NUnit**（.NET）、或**众多基于 NodeJS 的 JavaScript 测试库** |

**示例：**

```gherkin
Scenario: Registering online for a new Frequent Flyer account
  Given Jane is not a Frequent Flyer member      
  When Jane registers for a new account          
  Then she should be sent a confirmation email   
  And she should receive 500 bonus points        
```

> [!note] 这一层为什么最稳定
> 正如第 8 章所见，这类场景**聚焦于需求的业务结果，而不太关心系统如何交付这些结果**。以这种方式表达的需求，**只有在业务改变主意（或其理解发生演进）关于预期结果时，才需要改动**。

##### 9.3.2 The Business Flow layer describes the user's journey（p251）

**定位对比：**

| 层 | 职责 |
|---|---|
| **Business Rules** | 描述业务感兴趣的**业务目标与约束** |
| **Business Flow** | 演示**系统如何帮助用户达成这些目标或遵守这些约束** |

**这一层的目的不是详细描述系统实现，而是从业务角度给出任务或步骤的高层概览。** 三个引导问题：

1. Jane 需要执行哪些**高层动作**才能注册一个新账户？
2. 你如何知道她**收到了确认邮件**？
3. 你会如何**逐步走查应用**来演示这个场景？

**BUSINESS GOALS AND USER JOURNEYS（业务目标与用户旅程）**

这一层**定义并描述用户为达成某个目标所执行的每个业务任务**。这些任务**常常组合起来描述一段用户旅程（user journey）**。**场景中的每个 step 映射到由一个或多个这类任务组成的序列。**

**示例拆解：** 场景第二步 `When Jane registers for a new account` 可以拆成以下活动：

1. Jane 选择在 Frequent Flyer 网站上注册一个新账户。
2. Jane 输入她的姓名与地址。
3. Jane 确认条款与条件并提交她的申请。

**Business Flow 层应当以可读、业务友好的方式表达这些步骤。** 对应的 glue code 可能是这样（**这段代码使用了 Screenplay 模式，我们将在第 10 章更详细地讨论**）：

```java
@When("{actor} registers for a new account")
public void registersForANewAccount(Actor theTraveler) {
    theTraveler.attemptsTo(
            Navigate.toTheFrequentFlyerRegistrationPage(),
            EnterRegistrationDetails.using(travelerDetails),
            Confirms.termsAndConditions()
    );
}
```

> [!warning] 原文前后不一致（照抄并标注）
> 此处正文说"we will look at in more detail in **chapter 10**"，但 **Screenplay 模式实际在第 12 章**（目录：12 Scalable test automation with the Screenplay Pattern, p315）。第 10 章是 Automating acceptance criteria for the UI layer。**原文此处应为 chapter 12。**

**这一层的变化特性：**

- 这些步骤**比核心业务需求更容易变化**，但**只有在应用工作流的某个方面发生变化时才需要改动**。
- 例子：也许你需要**增加一个步骤**，让 Jane 在输入详情时提供额外信息；或者**一项新法律**要求她在注册流程完成前先确认邮箱地址。

> [!tip] Business Flow 层的纪律（关键）
> **Business Flow 层通常从不直接与应用本身交互；它把工作委派给更低层的业务任务与系统交互组件。**
>
> 在上面那段代码里：
> - **我们不谈点击任何按钮或链接**，只是声明"旅客导航到应用的注册部分"；
> - **我们不列出 Jane 输入详情时需要填写的字段**，因为它们在这个故事层次上不相关。
>
> → **我们纯粹聚焦在她"做什么"，"怎么做"留到后面。**

**BIG-PICTURE SCENARIOS（大图景场景）**（p252）

对大型应用，business-flow 步骤可以更高级。例如在线车险：

```gherkin
Scenario: Jane applies for comprehensive insurance online
  Given Jane owns a new Toyota Prius
  When Jane applies for comprehensive car insurance
  Then she should be shown a New Hybrid Car quote
  And she should receive a copy of the quote via email
```

> [!note] 要点
> - 这是**大图景场景**：不关心 Jane 住哪、以前有没有出过事故，只关注**整体流程与高层目标**（这里是把报价送到客户面前促成购买）。
> - 申请车险报价是复杂多步流程，需要很多细节（年龄、地址、车型……），这些**放到更低层的步骤里**。
> - 处理办法：**用 persona 对象保存驾驶员与车辆的合理默认值**，**只改动与当前场景相关的字段**。

对应 glue code（p253，原样保留）：

```java
@Given("{actor} owns a {newOrUsed} {word} {}")
public void ownsACar(Actor theCustomer,
                     NewOrUsed newOrUsed,
                     String make,
                     String model) {
    driverDetails = DriverPersonas.withName(theCustomer.getName())
                                  .withVehicle(Vehicle.thatIs(newOrUsed)
                                                      .ofMake(make)
                                                      .ofModel(model));
}
```

> [!warning] 原文前后不一致（照抄并标注）
> 前面场景里写的是 **Jane** applies for comprehensive insurance online，此处正文却说 "When **Dave** asks for a quote for his car"。**同一例子中主角名字前后不一致**，原文如此，照抄不做修改。

下一步走完整个申请流程，但**只展示大步骤**（Dave 申请车险报价：先填车的信息——品牌型号、购买年份、停放在哪；再填个人信息——住址、驾驶记录；最后确认所填信息准确）：

```java
@When("{actor} applies for comprehensive car insurance")
public void appliesForComprehensiveCarInsurance(Actor theDriver) {
    theDriver.attemptsTo(
            ApplyForAutomobileInsurance.forASingleCar(),
            ProvideDetails.from(driverDetails).aboutTheirCar(),
            ProvideDetails.from(driverDetails).aboutThemselves(),
            Conforms.theApplicationDetails()
    );
}
```

> [!tip] 为什么高层任务更稳（p253）
> - **高层任务比低层实现细节更稳定**：客户永远需要"申请车险 → 选择某个产品 → 填写相应信息"；**具体要填哪些个人信息可能随应用演进而变化，但"需要提供个人信息"这件事不会变**。
> - **高层任务易于复用重组**：例如另一个场景要买摩托车险，可以**换掉"选择产品"的任务，复用"填写个人资料"和"确认申请"的任务**：
>
> ```java
>     theDriver.attemptsTo(
>             ApplyForAutomobileInsurance.forAMotorcycle(),
>             ProvideDetails.from(driverDetails).aboutTheirMotercycle(),
>             ProvideDetails.from(driverDetails).aboutThemselves(),
>             Conforms.theApplicationDetails()
>     );
> ```
>
> - **只有在每个任务内部才真正与应用交互**，所以"如何交互"只需在每个任务里维护一次。
> - 这种 **actor 中心的编码风格称为 Screenplay（见第 12 章）**；它只是团队用来给代码分层的众多方式之一。

> [!warning] 原文拼写错误
> `aboutTheirMotercycle()` 应为 `aboutTheirMotorcycle()`。照抄原文并标注。

##### 9.3.3 Business tasks interact with the application or with other tasks（p254）

设计良好的测试代码是分层实现的：**任意一层包含上一层步骤的实现**，而实现方式就是**指定（编排）下一层该做什么**。

- Business Flow 层的任务被拆解为**更细粒度的业务任务**或**与应用的直接交互**；
- 有些任务操作 web 页面，有些调用 **REST API** 或查询数据库。

以前面注册 Frequent Flyer 账号为例：导航到注册页 → 打开浏览器、点击 Register 按钮；填写注册信息 → 大概率要与多个页面交互。

> [!tip] 并非所有交互都走页面（p254）
> 很多场景中，部分或全部步骤用 **REST API 调用、数据库查询、消息队列**等非 UI 方式执行会更高效：
> - "And she should receive a confirmation email" → 可用 **mock web server 或邮件测试服务**实现（市面工具如 **TestMail、MailSlurp、MailHog**）。
> - "And she should receive 500 bonus points" → 可以是**调用一个 REST 端点查询该旅客当前积分余额**。

##### 9.3.4 The Technical layer interacts with the system（p254）

Technical 层由**以某种方式直接与应用交互的组件**构成。技术组件通常结合两样东西：① **关于要与应用哪部分交互的领域/应用特定细节**；② **执行实际交互的工具或库**。

例如"导航到注册页"（p255，原样保留）：

```java
public static Performable toTheFrequentFlyerRegistrationPage() {
    return Task.where("{0} opens the Frequent Flyer registration page",    
            Open.url("https:/ /frequent-flyer.flying-high.com"),     
            Click.on(MenuBar.REGISTER)   
    );
}
```

- 使用了两个技术组件：**`Open` 类**（用特定 URL 打开浏览器）和 **`Click` 类**（点击页面上指定元素）；
- 二者都属于 **Serenity Screenplay** 库，**底层用 Selenium WebDriver** 执行实际交互；
- 测试代码以参数形式把应用相关细节传给这些组件：第一个 action 用**应用 URL**，第二个用 **WebDriver locator 对象**指定点击位置，locator 存在单独的类里：

```java
public class MenuBar {
    public static final By REGISTER = By.partialLinkText("Register Now");
}
```

> [!note] 考点：把 locator 单独放一个类的意义（p255）
> 这是一种**把变化影响最小化的技术**。设计良好的技术组件**把其他层与低层变化隔离开**：注册页改版（HTML 结构、字段名变化）**既不会改业务规则，也不会改工作流**，只需更新**封装该页面的 page object** 内部代码，且**对所有用到该页面的场景都生效**。
>
> 另一个收益：**UI 还没实现时，就可以先实现 Business Rules 层与 Business Flow 层**——前两层是与测试人员和业务分析师协作写出来的，可作为开发工作的指南；**只有 UI 相对稳定后才实现技术组件**。

#### 第 9 章 Summary（p256）

- 好的自动化验收测试应当**沟通清晰**、失败时**提供有意义的反馈**，并且**可靠**且**为可维护性而设计**。
- 在测试场景中使用 **persona** 是**更有表现力地描述系统状态**的好办法。
- **抽象分层**通过**在多个层次上把 what 与 how 分离**，让自动化验收标准更健壮。
- **下一章**：如何编写**驱动 web 界面**的自动化验收测试。

### 第 10 章 Automating acceptance criteria for the UI layer（p257）

> [!abstract] 第 10 章主线
> 前面几章讲的是**如何给自动化验收测试分层**；从本章起，连续几章聚焦**如何实现 Technical 层**，**从用户界面开始**。
>
> | 小节 | 内容 |
> |---|---|
> | 10.1 | 何时、以及应该如何测试 UI |
> | 10.2 | UI 测试在测试自动化策略中的位置；哪些场景该做成 UI 测试；Selenium WebDriver 入门 |
>
> 本章覆盖（原书 "This chapter covers"）：
> - Why and when you should write automated UI tests
> - Using tools like Selenium WebDriver in Java to automate web tests
> - Finding and interacting with page elements in your tests
> - Design patterns to write more maintainable web tests

> [!note] 本章的几个基本判断（p258）
> 1. **自动化 web 测试非常擅长**测试用户与 UI 的交互、展示端到端的用户交互；但如果**设计糟糕，或用来测那些用非 UI 测试更合适的东西**，web 测试就会**变成维护负担**。
> 2. **Selenium WebDriver** 是流行的开源库，可用 **Java、JavaScript、Ruby、C#、Python** 等多种语言编写自动化 web 测试，是**大量开源工具的基础**。
> 3. **WebDriver 不是唯一选择**；本章还会介绍 **Cypress**——来自 JavaScript 世界的、**更新近**的替代方案。
>
> 补充价值：**自动化 web 测试的截图对测试人员很有帮助**，也是**用图文说明应用行为**的绝佳方式。
>
> 迁移性：本章虽聚焦 web 测试，但很多工具与方法也适用于其他 UI——例如移动应用可用 **Appium**（`http://appium.io/`，基于 WebDriver 的移动应用自动化库）；**设计模式与最佳实践适用于任何类型的 GUI**。

#### 10.1 When and how should you test the UI?（p258）

> [!question] 关键问题
> 要写出有效的自动化 web 测试，你不仅要知道**如何**做好 web 自动化，还要知道**何时应该、何时不应该**用 web 测试来自动化场景。

Web 测试相对其他测试类型的**显著优势**（p258）：

| 优势 | 说明 |
|---|---|
| 很好地复现最终用户行为 | 非 UI 测试擅长描述和记录业务规则，而 **UI 测试更贴近真实用户行为**；许多干系人因此**天然更信任它们** |
| 是向干系人演示特性、记录应用工作方式的绝佳方式 | — |
| 有些应用行为与逻辑**只发生在 UI 层**，**别无他法**可以测试 | — |
| 更接近测试人员手工测试的内容 | 因此**可以减少手工 UI 测试的需求**（手工 UI 测试对测试人员是很大的开销） |

> [!note] 补充（p259）
> Web 测试按定义是验证 UI 行为的；但作为**端到端测试**，它也是**说明和检验系统各组件如何协同工作**的有效手段。用作**活文档**时，web 测试往往能很好地记录"用户如何使用系统达成某个目标"，也能**让业务分析师、测试人员和干系人对自动化验收测试更有信心**。

#### 10.2 Where does UI testing fit in your test automation strategy?（p259）

> [!abstract] 核心判断
> UI 测试显然有用，但**你很少需要用 UI 测试去覆盖系统的每个方面，而且这么做通常不是好主意**。事实上在典型的 BDD 项目中，**相当大比例的自动化验收测试是非 UI 测试实现的**（图 10.1）。

非 UI 测试可以有很多形态（见第 11 章），包括传统上被归为**集成测试或单元测试**的那些。**许多自动化验收标准——尤其与业务规则或计算相关的——直接用应用代码或通过 REST API 来测，比通过用户界面更高效**；非 web 测试**更快、更精确**地测试具体业务规则，而且**在开发开始前就更容易自动化**。

> [!info] 建议复习原书图表：第 259 页 - 图 10.1
> **核心结论：典型的 BDD 项目中，非 UI 的自动化验收测试远多于 UI 测试。** 三层分布：`UI executable specifications (e.g., web tests)` 最少 → `Service-level executable specifications (e.g., API tests)` 居中 → `Low-level executable specifications (e.g., BDD-style unit tests)` 最多。

##### 10.2.1 Which scenarios should be implemented as UI tests?（p260）

判断某个验收测试该做成 web 测试、非 web 测试、还是两者结合，往往很棘手。一个简单的做法是记住：**你真正需要 web 测试的只有四件事**：

1. **Illustrating key user journeys through the system**（展示系统中的关键用户旅程）
2. **Illustrating or checking what information is presented in the user interface in different circumstances**（展示/检查不同情境下 UI 呈现了什么信息）
3. **Showing how information is rendered in the user interface**（展示信息在 UI 中如何渲染）
4. **Documenting and verifying screen-specific business logic**（记录并验证**特定屏幕**上的业务逻辑）

##### 10.2.2 Illustrating user journeys（p260）

许多高层 BDD 场景展示用户旅程，称为 **journey scenarios**（旅程场景）。例如（p260，原样保留）：

```gherkin
Scenario: Tara books a flight from London to New York
  Given Tara is a registered Frequent Flyer member
  And she has searched for one-way flights from London to New York in Economy
  When she books the first available flight
  Then she should be informed that her booking was successful
  And the booking should appear in her My Booking section
```

这类场景通常是 **UI 测试的好候选**，因为它们很好地说明了**用户如何与系统交互以达成某个业务目标**。但**不需要太多**——**不必展示系统中每一条可能路径，只展示重要的那些**；更穷尽的测试交给**跑得更快的测试**。

> [!tip] Bullet point Gherkin（项目符号式 Gherkin，p260）
> 有人觉得对旅程场景来说 Given…When…Then 有点笨拙、造作，更想直接从用户视角把发生的事一口气讲完。Gherkin 的**项目符号记法**可以让它更可读：
>
> ```gherkin
> Scenario: Tara books a flight from London to New York
>   * Tara is a registered Frequent Flyer member
>   * She searches for one-way flights from London to New York in Economy
>   * She books the first available flight
>   * She should be informed that her booking was successful
>   * The booking appears in her My Booking section
> ```
>
> **在幕后，Cucumber 把这些步骤与 Given…When…Then 版本完全同等对待**，所以用哪种风格**纯粹是个人偏好或团队约定**。

> [!tip] 混合 UI 与后端交互以精简高层场景（p261）
> 如果"注册"这个特性已经在别的场景里测过了，那么第一步 `Given Tara is a registered Frequent Flyer member` 就可以**用 API 调用实现**，而不必通过 web 界面注册一遍。

##### 10.2.3 Illustrating business logic in the user interface（p261）

Web 测试也能说明**业务规则如何反映在 UI 上**。例如：预订航班时 Frequent Flyer 会员应被给予选座选项（非会员没有）——这是自动化 web 测试的好候选。

> [!question] 判断法则
> 问自己：我是在说明**用户如何与应用交互**，还是在说明**与 UI 无关的业务逻辑**？

具体例子（p261，原样保留）：**检查注册时邮箱是否已存在**——这不是完整旅程，而是**在特定屏幕上检查特定业务规则**，逻辑上应通过 UI 实现。

```gherkin
Rule: Duplicate usernames are not allowed
  Example: Someone tries to register with an email that is already used
  Mike Smith is an existing Frequent Flyer member.
  His wife Jenny Smith does not have a Frequent Flyer account
    Given Mike Smith is a Frequent Flyer member with the following details:
      | username | smiths@example.org |
      | password | correct-password |
    When Jenny tries to register with a username of "smiths@example.org"
    Then she should be presented with an error message containing "Email 
➥ exists, please try another name"
    And she should also be presented with a "Forgot your password?" link
```

> [!note] 并非所有情况都一刀切——密码强度例子（p261–262）
> 假设注册特性的验收标准包含两条约束：
> 1. **用户输入密码时应收到表示密码强度的反馈** → 这条关系到用户与网页的交互，需要说明**登录页上如何给出反馈** → **适合自动化 web 测试**。
> 2. **只接受强密码** → 这条是关于"什么算强密码、允许用户输什么密码"。虽然可以反复提交不同密码走 UI 来测，但**很浪费**；你真正要检查的是**密码强度算法** → **应用代码层的测试更合适**。

##### 10.2.4 Documenting and verifying screen-specific business logic（p262）

有时需要对特定屏幕做更细粒度的 UI 测试，包括那些**对典型 BDD 场景来说过于细节**的场景，例如检查某个页面上所有字段是否都正确渲染。

示例（p262，原样保留）：

```gherkin
Rule: The unique username should be a valid email address
  Scenario Outline: Only correctly structured emails should be accepted
    Given Candy does not have a Frequent Flyer account
    When she tries to register with a username of "<username>"
    Then she should be told "Not a valid email format"
    Examples:
      | username     |
      | not-an-email |
      | notemail.com |
      | candy@#.com  |
```

> [!warning] 反模式警示（p262）
> 无效邮箱格式显然**还有很多很多**例子。**不要把它们全通过 UI 测**——那会产生大量 web 测试**拖慢测试套件**，却**增加不了多少信心**。更高效的方式是**在更低的层次检查其余用例**：设计良好的应用里，**只需通过 UI 检查少量例子**；一旦确立了"输入无效邮箱会得到错误信息"，其余用例就用非 UI 测试覆盖。

许多团队对这类更细的场景**用单独的 Cucumber 场景**（p262，原样保留）：

```gherkin
Scenario: Email addresses need to be well formed
  Given Candy does not have a Frequent Flyer account
  When she wants to register a new Frequent Flyer account
  Then the following emails should not be considered valid:
    | Email        | Reason Rejected    |
    | not-an-email | Missing @ section  |
    | wrong.com    | Missing @          |
    | wrong@       | Mission domain     |
    | wrong@#.com  | Invalid characters |
    |              | Cannot be empty    |
```

> [!tip] 效率对比（p263）
> 这类场景**打开/导航到某个页面，然后在这个页面上检查一批相关用例**（这里逐个检查每个无效邮箱被拒绝，**而不为每个用例单跑一个 web 测试**）——**比前面用 Scenario Outline 的方式更高效**，代价是 **step definition 代码里要多写一点循环逻辑**（本章示例代码有实现）。
>
> 也可以用**更底层的单元测试库**。通常**只有在认为 Cucumber 是记录这些规则的最佳方式、且业务方足够在意、需要它出现在活文档中时**，才会用 Cucumber。

> [!warning] 原文拼写错误（p262）
> 表格中 `| wrong@ | Mission domain |` 应为 `Missing domain`。照抄原文并标注。

##### 10.2.5 Showing how information is rendered in the user interface（p263）

有时要检查更细致的 UI 行为：某个页面所有字段是否渲染正确、表单里哪些字段是必填。

> Gherkin 并不总是描述必填字段最方便的格式，但可以做到。

```gherkin
Rule: Registering members need to complete all the mandatory fields
  Scenario: Mandatory fields for registration
    Given Candy does not have a Frequent Flyer account
    When she wants to register a new Frequent Flyer account
    Then the following information should be mandatory to register:
      | Field     | Error Message If Missing     |
      | email     | Please enter your email      |
      | password  | Please enter your password   |
      | firstName | Please enter your first name |
      | lastName  | Please enter your last name  |
      | address   | Please enter your address    |
      | country   | Please enter a valid country |
  Scenario: Customers must agree to the registration terms and conditions         
    Given Candy does not have a Frequent Flyer account
    When she tries to register without approving the terms and conditions
    Then she should be told "Please confirm the terms and conditions"
```

##### 10.2.6 Automating web-based acceptance criteria using Selenium WebDriver（p263）

**Selenium WebDriver** 是流行的开源 **web 浏览器自动化库**，也是**许多更高层 web 测试工具的基础**。本章聚焦 **Java**（第 11 章讲 JavaScript），但这些原则与技术**普遍适用于任何基于 WebDriver 的测试**。

> [!note] WebDriver 能做什么（p264）
> - 它是**浏览器自动化工具**：可以写测试来**启动并与真实浏览器交互**——从简单的点击按钮/链接，到**悬停、拖放**等更复杂的鼠标操作；
> - 通过**检查浏览器中页面状态**来校验测试结果；
> - **可以沿途截图**，截图可用于**测试报告或活文档**。

> [!info] 建议复习原书图表：第 264 页 - 图 10.2
> **核心结论：WebDriver 架构总览。** 测试代码可用多种语言（Java / Ruby / Python / C#，原书图中列的是 Java、Ruby、Python、C#）→ **语言特定的 Selenium client libraries 把指令转换成标准 JSON 格式（JSON Wire Protocol）** → **浏览器特定的 Selenium drivers** → 各种浏览器（Firefox、Chrome、Microsoft Edge 等）。**WebDriver 对所有浏览器提供统一 API**。
>
> - 客户端库与浏览器驱动之间的通信格式由 **W3C WebDriver Specification**（`https://w3c.github.io/webdriver/`）定义；大多数主流浏览器（Chrome、Firefox、Internet Explorer、Microsoft Edge）都有驱动。
> - **同一协议也适用于远程浏览器**：可用 **Selenium Grid** 搭建服务器网络，控制真实或虚拟远程机器上的浏览器，**通过并行运行来扩展测试套件**。许多商业服务（**SauceLabs、BrowserStack**）也提供托管 Selenium Grid 的服务。

> [!tip] 生态（p265）
> WebDriver API 强大而灵活，但各平台都有开源库帮你在 WebDriver 之上**更高效、更具表现力**地写 web 测试：
> - Java：**Serenity BDD、Selenide**
> - JavaScript：**Serenity/JS、Protractor、Webdriver.io**
> - Ruby：**Watir**
> - Groovy：**Geb**
>
> 本章大部分内容用 **Java 与 JavaScript**（写作时最常见的两种选择）。

##### 10.2.7 Getting started with WebDriver in Java（p265）

示例应用仍是 **Flying High Frequent Flyer 网站**。

> [!info] 示例代码结构（p265）
> - `flying-high-app` 目录：示例网站（见 sidebar）；
> - `chapter-09` 目录下的子目录（`java`）：本章讨论的 WebDriver 示例代码。
>
> **运行示例网站的步骤（原样保留命令）：**
> 1. 从 Node.js 官网（`http://nodejs.org/`）下载安装 Node.js（无需了解 Node.js，照做即可）；
> 2. 进入 `flying-high-app` 目录下的 `server` 子目录，安装项目依赖：
> ```bash
> $ npm install
> ```
> 3. 启动网站：
> ```bash
> $ nest start
> ```
> 4. 打开浏览器访问 `http://localhost:3000`，应看到类似图 10.3 的页面。
>
> 说明：这是一个**简单的独立 JavaScript web 应用**，可部署到任意 web 服务器或独立运行。

> [!warning] 原文不一致（p265）
> 正文说示例代码在 `chapter-09` 目录，但本章是第 10 章；推测是原书章节编号早期为 9 时的遗留。照抄原文并标注。

登录特性的场景（p266，原样保留）：

```gherkin
Business Need: Authentication
  Registered Frequent Flyer members can access their account using their 
➥ email
  and password
  @webtest
  Example: Tracy successfully logs on to the Frequent Flyer app
    Given Tracy is a registered Frequency Flyer member
    When Tracy logs on with a valid username and password
    Then she should be given access to her account
```

> [!warning] 原文拼写错误
> `Given Tracy is a registered Frequency Flyer member` 应为 `Frequent Flyer member`（本书中此拼写错误已多次出现，如第 7 章 Listing 7.3 的 `Frequent FLyer`）。照抄原文并标注。
>
> 另注：此处用的是 **`Business Need:`** 而非 `Feature:`，并用 **`Example:`** 而非 `Scenario:`（Cucumber 6 的 `Rule`/`Example` 写法，见第 7 章）。

> [!info] 建议复习原书图表：第 265 页 - 图 10.3 / 第 266 页 - 图 10.4
> - **图 10.3 核心结论**：Flying High 常旅客**用邮箱地址 + 密码**标识自己（登录页）。
> - **图 10.4 核心结论**：会员输入**匹配的邮箱与密码**后，会**进入会员区并看到友好欢迎消息**——这正是上面场景 `Then she should be given access to her account` 要验证的结果。

##### 10.2.8 Setting up a WebDriver driver（p267）

任何 Selenium web 测试要做的第一件事就是**启动一个浏览器**。Selenium WebDriver 提供**标准 API**来与不同类型的浏览器交互。

第一步是**声明一个新的 WebDriver 实例**——这个实现 `WebDriver` 接口的对象是**所有与应用交互的起点**，每种浏览器有各自的实现类：

```java
  WebDriver driver = new ChromeDriver();
```

```java
   WebDriver driver = new FirefoxDriver();
```

> [!note] driver binary（p267）
> 这段代码需要一个 **WebDriver driver binary**：每种浏览器需要**特定的驱动（一个知道如何控制并与该浏览器交互的可执行文件）**。
> - 方案 A：从下表地址下载对应 binary 并**放到系统 PATH 上**——**不够稳健**，会让测试**依赖本地环境安装**。
> - 方案 B（本书示例采用）：用 **WebDriverManager** 库（`https://github.com/bonigarcia/webdrivermanager`），它**自动为你下载正确的 binary 驱动**：
> ```java
> WebDriverManager.chromedriver().setup();
> ```
>
> 原书脚注 1：**较新版本的 Selenium 已把这个特性集成进 Selenium 库本身**，不再需要手动配置驱动。

**表 10.1 各浏览器 WebDriver 驱动下载地址（p267，完整保留）**

| Browser | WebDriver implementation | Download site |
|---|---|---|
| Firefox | Geckodriver | `https://github.com/mozilla/geckodriver/releases` |
| Chrome | ChromeDriver | `https://chromedriver.chromium.org/downloads` |
| Internet Explorer | InternetExplorerDriver | `https://github.com/SeleniumHQ/selenium/wiki/InternetExplorerDriver` |
| Microsoft Edge | edgedriver | `https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/` |
| Opera | OperaDriver | `https://github.com/operasoftware/operachromiumdriver/releases` |
| Safari | SafariDriver | `https://developer.apple.com/documentation/webkit/testing_with_webdriver_in_safari` |

**配置浏览器**（p268）：每个浏览器有自己的配置类。Chrome 用 `ChromeOptions`（`http://chromedriver.chromium.org/capabilities`），作为构造参数传给 `ChromeDriver`：

```java
ChromeOptions options = new ChromeOptions();
options.addArguments("start-maximized",
                     "headless",
                     "disable-extensions",
                     "disable-popup-blocking",
                     "disable-infobars");
WebDriver driver = new ChromeDriver(options);
```

##### 10.2.9 Integrating WebDriver with Cucumber（p269）

用 **`@Before` hook** 定义一个方法，在**每个涉及 UI 测试的场景（用 tag 标识）之前**运行（原样保留）：

```java
   public class AuthenticationStepDefinitions {
       WebDriver driver;        
       @Before("@webtest")        
       public void setupWebdriver() {                
           WebDriverManager.chromedriver().setup();    
           driver = new ChromeDriver();       
       }
    @After("@webtest")
    public void closeWebdriver() {
        driver.quit();    
    }
}
```

##### 10.2.10 Sharing WebDriver instances between step definition classes（p269）

> [!warning] 上面的示例过于简单
> 现实中我们通常需要**在多个 step definition 类之间共享 WebDriver 实例**。
> - 把 WebDriver 实例存在 **static 字段**里可以做到，但**一旦想并行运行 feature 或场景就不行了**。
> - 更好的办法是用 **`ThreadLocal` 对象**：一个在**给定线程内创建的所有对象之间共享的 static 字段**。由于**每个场景跑在自己的线程里**，这种做法**为每个场景创建独立的 WebDriver 实例**，同时**又能让同一场景内的所有 step definition 共享该实例**。

```java
public class WebTestSupport {
    private static ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
    @Before("@webtest")
    public void setupDriver() {
        WebDriverManager.chromedriver().setup();
        WebDriver driver = new ChromeDriver(options);
        DRIVER.set(driver);
    }
    public static WebDriver currentDriver() {
        return DRIVER.get();
    }
    @After("@webtest")
    public void closeDriver() {
        DRIVER.get().quit();
    }
}
```

##### 10.2.11 Interacting with the web page（p270）

以 `When Tracy logs on with a valid username and password` 为例，这一步要做三件事：① **在正确的页面上打开浏览器**；② **输入 Tracy 的登录信息**；③ **点击 Login 按钮并进入首页**。

测试用户 Tracy（"Given Tracy is a registered Frequent Flyer member"）是**启动服务器时自动创建的测试用户**。上一章讲过用配置文件保存这类测试用户数据；这里用**更简单的方式——一个枚举**来保存测试用户的邮箱与密码（p270，原样保留）：

```java
public enum FrequentFlyer {
    Tracy("tracy@flyinghigh.com","trac3");
    public final String email;
    public final String password;
    FrequentFlyer(String email, String password) {
        this.email = email;
        this.password = password;
    }
}
```

把它作为 step definition 方法的参数：

```java
FrequentFlyer frequentFlyer;
@Given("{} is a registered Frequency Flyer member")
public void frequentFlyerMember(FrequentFlyer frequentFlyer) {
    this.frequentFlyer = frequentFlyer;
}
```

> [!warning] 原文拼写错误
> 注解中 `Frequency Flyer` 应为 `Frequent Flyer`。照抄原文并标注。

用 driver 对象操作浏览器（p270）：

- 打开某个 URL：`driver.get("http:/ /localhost:3000");`
- 与页面元素交互前，先用 **`findElement()`** 找到它（下一节详述各种定位策略）。它返回 **`WebElement`** 对象，提供操作与查询该元素的方法。
- 按链接文本定位登录链接：

```java
  WebElement loginLink = driver.findElement(By.linkText("Login"));
```

- 拿到元素后用 **`click()`** 与 **`sendKeys()`**（分别用于点击、输入文本）：

```java
  loginLink.click();
```

完整方法（p271，原样保留）：

```java
@When("{} logs on with a valid username and password")
public void logsOnWithAValidUsernameAndPassword()
  WebDriver driver = WebTestSupport.currentDriver();
  driver.get("http:/ /localhost:3000");               
  driver.findElement(By.linkText("Login")).click();       
  driver.findElement(By.id("email")).sendKeys(frequentFlyer.email);       
  driver.findElement(By.id("password")).sendKeys(frequentFlyer.password); 
  driver.findElement(By.id("login-button")).click();    
}
```

> [!warning] 原文排版不完整
> 上面方法声明缺少 `{`（应为 `public void logsOnWithAValidUsernameAndPassword() {`）。照抄原文并标注。
>
> 另注：URL 在抽取文本中写作 `http:/ /localhost:3000`（斜杠间有空格），原书中应为 `http://localhost:3000`（PDF 抽取时为避免被识别成链接而插入空格）。本书后续出现的 `https:/ /...` 同理。

最后校验 Tracy 登录后进入了正确的页面——**检查菜单栏里的邮箱地址**（p271，原样保留）：

```java
@Then("he/she should be given access to his/her account")
public void shouldBeGivenAccessToTheAccount() {
    WebDriver driver = WebTestSupport.currentDriver();
    String currentUser = driver.findElement(By.id("current-
➥ user")).getText();
    assertThat(currentUser).isEqualTo(frequentFlyer.email);
}
```

> [!tip] 注意 `Then` 的写法
> 注解写成 `"he/she should be given access to his/her account"`，用斜杠同时支持 he/she、his/her 两种性别措辞（见 8.4.2 的可选/同义文本技巧）。

##### 10.2.12 How to locate elements on a page（p272）

**定位页面元素是编写自动化 web 测试最基础的技能之一。** 在 WebDriver 中，任何你想检查或操作的对象都由 **`WebElement`** 类表示，用 **`findElement()`** 方法查找。该 API 是**流式（fluent）API**，可读性很好。

> [!info] 建议复习原书图表：第 272 页 - 图 10.5
> **核心结论：用 WebDriver API 定位页面元素。** `driver.findElement(By.name("email")).sendKeys("jane.smith@acme.com");` 的四个组成部分：① 从 driver（或另一个 WebElement）开始 → ② 怎么找？（`By.name(...)`）→ ③ 找什么名字？（`"email"`）→ ④ 找到后做什么？（`sendKeys("jane.smith@acme.com")`）。

```java
driver.findElement(By.id("login-button")).click();
```

```java
    String currentUser = driver.findElement(By.id("current-
➥ user")).getText();
    assertThat(currentUser).isEqualTo(frequentFlyer.email);
```

> [!tip] API 易用性（p272）
> 这个 API 不仅可读性高，而且**非常易用**：现代 IDE 的**自动补全**可以列出 WebDriver API 中各类对象的可用方法（图 10.6）——**对新手容易学，对熟手效率高**。

**IDENTIFYING ELEMENTS BY ID OR NAME（按 id 或 name 定位）**

- 用 HTML 的 **id 和 name 属性**识别元素是**常见策略**：简单方便，且**页面结构或样式变化时这些属性不太可能变**。
- **好习惯：确保页面中所有语义上重要的元素都有唯一的 id 或 name。**
- 真实应用并不总是这么理想，WebDriver 提供了许多其他方式。

**IDENTIFYING ELEMENTS USING DATA ATTRIBUTES（用 data 属性定位）**

> [!note] 为什么 id/name 还不够好（p273）
> 虽然 id 和 name 在页面布局变化时不太会变，但它们**仍然与页面实现耦合得比较紧**，尤其在用了 JavaScript 框架时：**id 常与 JS 事件处理绑定，name 常用于 HTML 表单**。
>
> **如果你能控制 HTML 源码，一种更独立的策略是使用 HTML data 属性**——它专门设计用来**在标准 HTML 元素里存额外信息，而不覆盖传统 HTML 属性的既有用途**。
>
> 流行的约定是 **`data-testid`** 属性。

Listing 10.1 用 data 属性标识字段（p273–274，原样保留）：

```html
<div class="login-container">
    <form [formGroup]="form" (submit)="login(form)">
        <mat-form-field appearance="fill">
            <mat-label>Email</mat-label>
            <input id="email" data-testid="email">
        </mat-form-field>
        <br>
        <mat-form-field appearance="fill">
            <mat-label>Password</mat-label>
            <input id="password" data-testid="password">
        </mat-form-field>
        <br>    
        <button type="submit" data-testid="login”>Login</button>
    </form>
</div>
```

> [!warning] 原文排版错误
> 最后一行 `data-testid="login”>` 使用了中文/弯引号 `”` 而非直引号 `"`。照抄原文并标注。

**IDENTIFYING ELEMENTS BY LINK TEXT（按链接文本定位）**

> [!info] 建议复习原书图表：第 274 页 - 图 10.7
> **核心结论：超链接常常可以通过它们包含的文本来识别。** 示例欢迎页上用户可选择 Search（搜索航班）、查看当前预订、查看账户详情。

这类链接可能没有 name、id 或 data 属性可用，那就**用链接自身的文本**：

```java
driver.findElement(By.linkText("Search")).click();
```

也可以做**部分匹配**（点击 My Bookings 链接）：

```java
driver.findElement(By.partialLinkText("Bookings")).click();
```

> [!note] 评价
> 按文本内容识别链接**简单、直观、相对健壮**；但**一旦展示文本被修改，测试显然会挂**。

**IDENTIFYING ELEMENTS USING CSS（用 CSS 选择器定位）**

CSS 选择器本是**为格式化与样式而设计的模式**，但也是**识别页面元素的通用好办法**，比 id/name 更灵活。

例如图 10.7 中欢迎消息文本**只能靠 CSS class 识别**：

```java
driver.findElement(By.cssSelector(".welcome-message"));
```

（也可以用 `By.className()`。但）**CSS 选择器的价值体现在**：元素没有干净的 id/name，或**元素嵌套在其他元素内部**时。例如页面上有多个欢迎消息，要定位 `welcome-container` 里的那个：

```java
driver.findElement(By.cssSelector(".welcome-container .welcome-message"));
```

**表 10.2 有用的 CSS 选择器（p275–276，完整保留）**

| Selector | Example | Notes |
|---|---|---|
| `.class` | `.navbar` | Matches all elements with the class navbar |
| `#id` | `#welcome-message` | Matches the element with an id of welcome-message |
| `tag` | `img` | Matches all the `<img>` elements |
| `element element` | `.navbar a` | Matches all the `<a>` elements inside an element with the class navbar |
| `element > element` | `.navbar-header > a` | Matches `<a>` elements directly under an element with the class navbar-header |
| `[attribute=value]` | `a[href="#/book"]` | Matches `<a>` elements with an href value of `#/book` |
| `[attribute^=value]` | `a[href^="#"]` | Matches `<a>` elements with an href value that **starts with** `#` |
| `[attribute$=value]` | `a[href$="book"]` | Matches `<a>` elements with an href value that **ends in** book |
| `[attribute*=value]` | `a[href*="book"]` | Matches `<a>` elements with an href value that **contains** book |
| `:nth-child(n)` | `.navbar li:nth-child(3)` | Matches the third `<li>` inside an element of class navbar |

实战例子（p276，原样保留）：

```gherkin
Scenario: Displaying featured destinations
Given Jane has logged on
When Jane views the home page
Then she should see 3 featured destinations
And the featured destinations should include Singapore
```

渲染出的 HTML（原样保留）：

```html
<div id="featured">      
    <div class="featured-destination"...>     
        <img src="img/singapore.png"></img>             
        <span class="destination-title">Singapore</span>    
        <span class="destination-price">$900</span>
    </div>
    <div class="featured-destination">...</div>   
    <div class="featured-destination">...</div>   
</div>
```

统计数量（原样保留）：

```java
List<WebElement> destinations                                         
    = driver.findElements(By.cssSelector(".featured-destination"));   
assertThat(destinations).hasSize(3);     
```

> [!note] `findElement()` vs `findElements()`
> **`findElements()` 返回匹配元素的列表**（而非单个），然后用 **AssertJ** 库（`https://assertj.github.io/doc/`）检查列表长度，让测试更可读。

只数数量还不够，要检查标题就得再往下钻。**CSS 选择器很灵活**，可以直接取所有 `destination-title` 元素：

```java
driver.findElements(By.cssSelector(".destination-title"));
```

> [!warning] 健壮性问题（p277）
> 这能工作但**可能不够健壮**：如果页面别处也用了 destination title，就会**取到过多的标题**。**更安全的做法是把搜索限定在包含所有 featured destinations 的那个 `<div>` 内部**：

```java
driver.findElements(By.cssSelector("#featured .destination-title"));
```

拿到 WebElement 列表后，要转成字符串列表才能校验（原样保留）：

```java
List<WebElement> destinations                                              
  = driver.findElements(By.cssSelector("#featured .destination-title"));   
List<String> destinationTitles = new ArrayList<String>();          
for(WebElement destinationElement : destinations) {        
    destinationTitles.add(destinationElement.getText());   
}                                                          
assertThat(destinationTitles).contains("Singapore");    
```

> [!tip] 步骤拆解
> ① 取匹配的 WebElement 列表 → ② 用 **`getText()`** 循环取出每个元素的文本内容 → ③ 断言目的地标题确实包含 "Singapore"。
>
> 本书只是浅尝 CSS 选择器，它们**对现代基于 jQuery 的 UI 框架非常有用**；更多细节见 W3 网站（`http://www.w3.org/TR/CSS21/selector.html`）。**大多数现代浏览器对 CSS 选择器有出色的原生支持，所以用 CSS 选择器的测试通常很快。**

**IDENTIFYING ELEMENTS USING XPATH（用 XPath 定位）**

CSS 选择器灵活优雅，但**偶尔会碰到极限**。更强大的替代是 **XPath**——一种**为在 XML 文档中选择元素而设计的查询语言**。XPath 表达式是**类路径结构**，**根据相对位置、属性值、内容**描述页面内的元素。

```java
driver.findElement(By.xpath("//h3[@id='welcome-message']"));
```

> [!note] XPath vs CSS 权衡（p278）
> - XPath **比 CSS 需要更多文档结构知识**，也不具备 CSS 选择器内置的对 HTML 的"亲密理解"，所以**简单选择器写起来比 CSS 更啰嗦**：
> ```java
> driver.findElements(By.cssSelector(".destination-title"));
> ```
> 等价的 XPath：
> ```java
> driver.findElements(By.xpath("//span[@class='destination-title']"));
> ```
> - **XPath 的劣势**：表达式**通常更啰嗦、可读性更差**；**写得不好会很脆弱**；**Internet Explorer 对 XPath 没有原生支持**，在其上使用 XPath 的测试**可能跑得非常慢**。
> - **XPath 的优势**：**比 CSS 更强大**，有些情况下**只有 XPath 能可靠定位你要的元素**。

**表 10.3 有用的 XPath 表达式（p278–279，完整保留）**

| XPath expression | Example | Notes |
|---|---|---|
| `node` | `a` | Matches all of the `<a>` elements |
| `//node` | `//button` | Matches all of the `<button>` elements somewhere under the document root |
| `//node/node` | `//button/span` | Matches `<span>` elements situated directly under a `<button>` element |
| `[@attribute=value]` | `//a[@class='navbar-brand']` | Matches `<a>` elements whose class attribute is **exactly equal to** navbar-brand |
| `[contains(@attribute,value)]` | `//div[contains(@class,'navbar-header')]` | Matches `<div>` elements whose class attribute **contains** the expression navbar-header |
| `node[n]` | `//div[@id='main-navbar']//li[3]` | Matches the third `<li>` inside the `<div>` with an id of main-navbar |
| `[.=value]` | `//h2[.='Flying High Frequent Flyers']` | Matches the `<h2>` element with text contents equal to Flying High Frequent Flyers |

> [!warning] 原文不一致（p278）
> 正文说"有用 XPath 表达式列表见 **table 8.3**"，但实际表格编号是 **Table 10.3**（应为第 10 章的表）。照抄原文并标注。

进阶用法（p279，原样保留）：

```java
driver.findElements(By.xpath("//*[@class='destination-title']"));
```

> [!warning] 精确匹配的陷阱
> 上面找的是 **class 属性值恰好等于 `destination-title`** 的元素。**现代 web 应用有时会给 class 属性追加额外的 class，所以不能依赖精确匹配。更可靠的做法是用 XPath 的 `contains()` 函数**：

```java
driver.findElements(By.xpath("//*[contains(@class,'destination-title')]"));
```

> [!tip] XPath 的真正威力：按内容定位（CSS 目前不支持）
> HTML（原样保留）：
> ```html
> <div class="featured-destination"...>
>     <img src="img/singapore.png"></img>
>     <span class="destination-title">Singapore</span>
>     <span class="destination-price">$900</span>
> </div>
> <div class="featured-destination">...</div>
> ```
> 找到包含文本 Singapore 的 `<span>`：
> ```
> //span[.='Singapore']
> ```
> 更进一步——**要找 Singapore 这个 featured destination 显示的价格**：XPath 支持用 `..` 表示相对路径，于是可以定位相邻的、class 为 destination-price 的 `<span>`：
> ```
> //span[.='Singapore']/../span[contains(@class,'destination-price')]
> ```

**USING NESTED LOOKUPS（嵌套查找）**（p279–280）

> 写 WebDriver 自动化测试时，**保持表达式尽可能简单可读很重要**：更简单的表达式**更易理解、更易维护，而且在很多情况下更可靠**。一个有用的策略就是**嵌套查找**。

到目前为止都是用 WebDriver 实例查找元素；但**也可以直接在 `WebElement` 实例上调用 `findElement()` / `findElements()`**。例如页面多处有 Book 链接，而你要点主菜单里的那个：

```java
driver.findElement(By.id("main-navbar"))    
      .findElement(By.linkText("Book"))     
      .click();   
```

> [!tip] 好处
> 这种做法**清晰直观，而且往往比用复杂的 XPath 表达式或 CSS 选择器更少出错**。

##### 10.2.13 Interacting with web elements（p280）

与 web 元素交互通常比较直观，涉及的方法数量不多：

| 方法 | 用途 |
|---|---|
| `click()` | 模拟鼠标点击（**可用在任何 web 元素上，不只是按钮和链接**） |
| `sendKeys()` | 模拟用户输入 |
| `getAttributeValue()` / `getAttribute()` | 取属性值 |
| `getText()` | 取 web 元素的文本内容 |

> [!info] 建议复习原书图表：第 281 页 - 图 10.8
> **核心结论：Frequent Flyer 注册页**包含大量可演示上述操作的字段（title、first name、last name、email、password、country、seat preference 等）。

要自动化的场景（p280，原样保留）：

```gherkin
Rule: Customers must register to be able to use the Frequent Flyer members 
➥ area
Example: Trevor registers as a Frequent Flyer member
  Given Trevor does not have a Frequent Flyer account
  When he registers as a Frequent Flyer member
  Then Trevor should be able to log on to the Frequent Flyer application
  And he should have a Frequent Flyer account with:
    | Status Level | STANDARD |
    | Points       | 0        |
```

**PREPARING THE TEST DATA（准备测试数据）**

第一步只是定义本场景使用的 persona（第 9 章讲过）：

```gherkin
Given Trevor does not have a Frequent Flyer account
```

step definition 使用名为 `Traveler` 的 persona 类（p281，原样保留）：

```java
Traveler newMember;
@Given("{} does not have a Frequent Flyer account")
public void notAFrequentFlyerMember(String name) {
    newMember = TravelerPersonas.findByName(name);
}
```

实际值定义在 **HOCON 配置文件**中（p281，原样保留）：

```hocon
Trevor: {
  firstName: "Trevor"
  lastName: "Traveler"
  email: "trevor@traveler.com"
  password: "tr3vor"
  title:"Mr"
  address: "10 Partridge Street, Dandenong"
  country: "Australia"
  seatPreference: "Aisle"
}
```

**WORKING WITH TEXT FIELDS（文本框）**

```java
driver.findElement(By.id("email")).sendKeys(newMember.getEmail());
```

> [!note] 关键区别（p282）
> **`sendKeys()` 不是设置字段的值，而是模拟用户把文本"敲"进字段**。如果字段**已有值，需要先调用 `clear()`** 再输入新值。
>
> 偶尔需要模拟特定键盘动作（Enter、Tab），用 Selenium 的 **`Keys`** 类提供的特殊键值。例如选择国家时，输入国家名后按 Tab：
> ```java
>     driver.findElement(By.id("country")).sendKeys(newMember.getCountry(), 
>                                               Keys.TAB);
> ```

**READING VALUES FROM TEXT FIELDS（读取字段值）**

当前值存在 input 元素的 **`value` 属性**里，用 `getAttribute()` 取（p282，原样保留）：

```java
String email = driver.findElement(By.id("email")).getAttribute("value");
```

> 这对**任何其他使用 value 属性的表单字段**同样有效，例如复选框或 HTML5 新增的 email、date 等输入类型。**例外是 `<textarea>` 字段——它没有 value 属性，要用 `getText()` 取其内容。**

**RADIO BUTTONS AND CHECK BOXES（单选按钮与复选框）**

最简单的方式是**找到想要的单选按钮并点击**。这有点棘手，因为 **name 属性不唯一，id 属性未必定义、也未必与取值直接相关**。

注册表单里单选按钮的 HTML（p282，原样保留）：

```html
<input type="radio" id="aisle" formcontrolname="seatPreference"
       name="seatPreference" value="aisle" data-testid="seat-aisle">
<label for="aisle">Aisle</label>
<input type="radio" id=" window" formcontrolname="seatPreference"
       name="seatPreference" value="window" data-testid="seat-window">
<label for="window">Window</label>
```

> [!warning] 原文排版错误
> 第二个 input 的 `id=" window"` 多了一个前导空格。照抄原文并标注。

三种处理方式（p283，原样保留）：

```java
driver.findElement(
    By.cssSelector("input[name='seatPreference'][value='aisle']")
).click()
```

```java
driver.findElement(By.xpath("//label[.='Window']")).click()
```

也可以**根据传入 step definition 的 persona 属性动态拼出 XPath 选择器**：

```java
String seatPreference = String.format("//label[.='%s']",
                                      newMember.getSeatPreference());
driver.findElement(By.xpath(seatPreference)).click();
```

> **复选框行为完全相同，这套做法同样适用。**

**DROP-DOWN LISTS（下拉列表）**

下拉列表可能是传统的 HTML `SELECT` 元素，也可能是**框架特定的 JavaScript 组件**。

对 `SELECT` 元素，WebDriver 提供了便利的辅助类 **`Select`**——它**包装表示下拉列表的 web 元素**，增加下拉特有的方法：`selectByVisibleText()`、`selectByValue()`、`selectByIndex()`。

在预订页把舱位设为 "Business"（p283，原样保留）：

```java
WebElement travelClassElt = getDriver().findElement(By.id("travel-class"));
new Select(travelClassElt).selectByVisibleText("Business");
```

> `Select` 类还提供了解下拉当前状态的方法：**`getFirstSelectedOption()`** 与 **`getAllSelectedOptions()`**。

##### 10.2.14 Working with modern UI library components（p283）

现代应用常**用非标准 HTML 标签实现 UI 组件**。示例应用用的是 **Angular Material** 库（`https://material.angular.io/`）。

> [!info] 建议复习原书图表：第 284 页 - 图 10.9
> **核心结论：许多现代 web 应用中都能见到的非标准 HTML UI 组件示例**——注册页上的 Title 下拉列表。它**看起来像 HTML SELECT，但对应的 HTML 完全不同**，用的是 `mat-select` 标签。

```html
<mat-select role="listbox" id="title" data-testid="title">
    ...
</mat-select>
```

点击下拉框后，**会动态往 DOM 里加一批 HTML 元素**来显示选项（p284，原样保留）：

```html
<div class="mat-select-panel-wrap">
    <div class="mat-select-panel mat-primary" id="title-panel">
        <mat-option role="option" value="Mr" class="mat-option">
            <span class="mat-option-text">Mr</span>
        </mat-option>
        <mat-option role="option" value="Ms" class="mat-option">
            <span class="mat-option-text">Ms</span>
        </mat-option>
        <mat-option role="option" value="Mrs" class="mat-option">
            <span class="mat-option-text">Mrs</span>
        </mat-option>
    </div>
</div>
```

选择某个值要**两步**：① 点击 `mat-select` 元素；② 再点击对应的 `mat-option` 条目。

```java
    driver.findElement(By.id("title")).click();
```

第二步有两种选择——用 `value` 属性：

```java
    driver.findElement(By.cssSelector("mat-option[value='Mr']")).click();
```

或者**避开 value 标签（它未必在所有情况下都是人类可读的值），改用显示的文本**（用 XPath）：

```java
driver.findElement(By.xpath("//*[@class='mat-option-
➥ text'][.='Mr']")).click();
```

最后，让表达式**依赖于测试数据**（与 seat preference 的做法类似，p285，原样保留）：

```java
    String titleOption = String.format("mat-option[value='%s']",
                                       newMember.getTitle());
    driver.findElement(By.cssSelector(titleOption)).click();
```

> [!warning] 尚未考虑的一点：时序（p285）
> **下拉列表可能不会立刻出现**——它可能**从后端服务取列表，需要一小段时间才显示**。这种情况下上面的代码会失败，因为**它要找的下拉条目还没被填充**。下一节讲如何处理这类等待问题。

##### 10.2.15 Working with asynchronous pages and testing AJAX applications（p285）

大多数现代 web 应用都以某种方式使用 AJAX。AJAX 改善了可用性与用户体验，但**异步特性给自动化 web 测试带来挑战**。

> [!note] 根本区别（p285）
> - **传统 web 应用**：点击链接或提交表单 → 发一个 HTTP 请求 → 返回一个新页面。此时 **WebDriver 会自动等待新页面加载完成再继续**。
> - **AJAX 应用**：页面**向服务器发查询并直接更新页面，不重新加载**。此时 **WebDriver 不知道是否需要等待、要等多久**，这**可能导致测试意外失败**。

> [!warning] 即使不涉及数据加载也会有时序问题（p286）
> 许多 UI 组件库使用**动画**；流行的 **Toastr** 库（`https://codeseven.github.io/toastr/`）就对非阻塞通知消息使用**淡入淡出动画**。本章前面的注册场景里就用到了：
> ```gherkin
> Then Trevor should be able to log on to the Frequent Flyer application
> ```
> Trevor 登录新账号时，**一条通知消息会短暂出现（图 10.10），淡入几秒后淡出**。该步骤要检查消息出现并包含正确的邮箱地址。**但如果在刚完成登录时就去找这条通知消息，测试会失败——消息还没出现。我们必须告诉 Selenium 等它出现。**

> [!info] 建议复习原书图表：第 286 页 - 图 10.10
> **核心结论：用户登录应用时，绿色对话框消息会短暂出现。** 它是一条**非阻塞通知消息，只显示几秒**——这正是需要显式等待的典型场景。

**EXPLICIT AND FLUENT WAITS（显式等待与流式等待）**

方法一：**显式等待（explicit waits）**，用 **`WebDriverWait`** 与 **`ExpectedConditions`** 类等待特定事件。`WebDriverWait` 建立等待框架——**等到某条件满足，或超时**：

```java
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(5));
```

> 这个对象本身不会做任何事，**你得告诉它等什么**——这就是 `ExpectedConditions` 类的职责：它提供**大量有用的预定义条件**，包括等待元素出现（或不出现）、可见（或不可见）、可点击等等。

等待 Toastr 成功消息可见（p287，原样保留）：

```java
    wait.until(
        ExpectedConditions.visibilityOfElementLocated(
            By.cssSelector(".toast-success")
        )
    );
```

> 这段代码会**最多等 5 秒，或直到 Toastr 成功消息出现**（以先发生者为准）。

> [!tip] 实用小技巧（p287）
> **`WebDriverWait` 的方法会把你等的元素作为结果返回**，所以**找到后可以直接与该 web 元素交互**。下面等消息出现后直接取其文本内容做断言，并用 **static import** 让代码更流畅：

```java
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(5));
    String successMessage =  wait.until(visibilityOfElementLocated(
                                        By.cssSelector(".toast-success")))
                             .getText();
    assertThat(successMessage).isEqualTo("Logged in as "
                                         + newMember.getEmail());
```

**表 10.4 有用的 WebDriver 等待条件（p287–288，完整保留）**

| Method (with example) | Purpose |
|---|---|
| `visibilityOfElementLocated(By.id("#elt"))` | Wait for an element to be both on the page and visible. |
| `visibilityOfNestedElementsLocatedBy(By.id("#parent"),By.id("#elt"))` | Wait for a child element to be both on the page and visible. |
| `textToBePresentInElementLocated(By.id("elt"),"expected text")` | Wait for a specified text to be present in a specified element. |
| `invisibilityOfElementLocated(By.id("#elt"))` | Wait for an element to disappear. |
| `invisibilityOfElementWithText(By.id("#elt"),"Disappearing text")` | Wait for an element containing some specified text to disappear. |
| `numberOfElementsToBeMoreThan(By.id("#list"), 3)` | Wait for the number of elements matching a specified locator to appear. |
| `titleContains("some title")` | Wait until the page title contains some specified value. |
| `urlContains("/search")` | Wait until the URL contains some value. |
| `alertIsPresent()` | Wait until a JavaScript Alert dialog appears. |
| `and(visibilityOfElementLocated(By.id("#elt-1")), visibilityOfElementLocated(By.id("#elt-2")))` | Wait until several conditions are met. |

> [!note] 注意（p287）
> 原书正文写的是 "static import from the **ExceptedConditions** class"，类名应为 `ExpectedConditions`（原文笔误）。照抄原文并标注。

**FluentWait**（p288）：预定义条件覆盖了多数常见情况，但偶尔需要更特定的等待。**`FluentWait`** 类允许**用可读的流式 API 即时创建任意等待参数**（原样保留）：

```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))          
    .pollingEvery(Duration.ofSeconds(1))           
    .ignoring(NoSuchElementException.class);     
```

- `withTimeout(...)`：最多等 30 秒；
- `pollingEvery(...)`：每秒检查一次页面；
- `ignoring(...)`：元素还没找到时**不要失败**。

你可以把这个 wait 对象**配合 `ExpectedConditions` 里的预定义条件使用，也可以自己写条件**。条件的形式是 **Java 8 `Function` 对象**，通常返回 **`WebElement`**（等某个 web 元素可用）或 **`Boolean`**（等某个更一般的条件）。

例如等到 Toastr 通知消息包含某种格式的邮箱地址（原样保留）：

```java
    wait.until(driver 
                 -> driver.findElement(By.cssSelector(".toast-success"))
                          .getText()
                          .contains("@traveler.com")
    );
```

> **Fluent wait 写起来稍复杂，但在"等待任意事件"方面提供了无限可能。**

#### 10.3 Test-friendly web applications（p288）

> [!abstract] 核心观点
> **你的 web 应用代码的风格与质量，对"好不好测"有重大影响。**
> - **HTML 干净、页面上所有重要元素都有标识符 / 名称 / CSS class** 的应用 → 测试**更容易、更可靠**；
> - **HTML 混乱或不一致** → 元素难以识别 → **选择器逻辑更复杂、更脆弱**；
> - 反之亦然：正如我们所见，**仅仅使用测试专用属性（如 `data-testid`）就能大幅提升测试的健壮性**。

> [!warning] 技术栈对可测试性的影响（p289）
> **你选择的技术栈会对可测试性产生重大影响。限制你对渲染后 HTML 控制权的框架，是困难的主要来源。**
> - 例如 Java web 开发中，**有些框架会自动生成元素标识符供自己使用**，导致**难以使用最简单、最快的 WebDriver 选择器**（**许多基于 JSF 的框架属于此类**）。
> - 使用 **Flash、Silverlight** 这类插件技术的应用，对 WebDriver 等测试工具是**不透明的**，也让测试**非常困难**。

#### 10.4 Next steps（p289）

到目前为止我们学的都是直接与 WebDriver API 打交道的方式。**但这种编码风格其实不适合超出简单教学项目之外的任何东西。** 回看本章早先实现的一个 step definition（p289，原样保留）：

```java
@Then("{} should be able to log on to the Frequent Flyer application")
public void shouldBeAbleToLoginAs(String name) {
    WebDriver driver = WebTestSupport.currentDriver();   
    driver.get("http:/ /localhost:3000/login");   
    driver.findElement(By.id("email")).sendKeys(newMember.getEmail());       
    driver.findElement(By.id("password")).sendKeys(newMember.getPassword()); 
    driver.findElement(By.id("login-button")).click();                       
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(5));  
    String successMessage                                                   
       = wait.until(visibilityOfElementLocated(                             
                        By.cssSelector(".toast-success"))                   
                    ).getText();                                            
    assertThat(successMessage)                                            
               .isEqualTo("Logged in as " + newMember.getFirstName());    
}
```

> [!warning] 四个问题（即便这么简单的例子，代码也已经相对冗长、难以维护）（p289–290）
> 1. **在测试逻辑里暴露了 WebDriver API** → 测试**与 WebDriver 实现紧耦合**。想重构测试（例如改用 API 调用或换一种测试技术）就**需要大改代码**。
> 2. **导航到的登录页 URL 是硬编码的** → **难以在远程服务器上运行该测试**。
> 3. **locator 嵌在测试代码里** → 如果这些元素也被其他 step definition 方法用到，就**需要在多处维护**。
> 4. **代码里包含实现细节**，例如要等 Toastr 通知消息出现——**这些细节与测试意图无关**。

对比：**用 Screenplay Pattern（第 12 章）**写的版本，更好地表达了这一步的意图，并把实现细节**隐藏到其他类里，更容易找到和维护**（p290，原样保留）：

```java
@Then("{} should be able to log on to the Frequent Flyer application")
public void shouldBeAbleToLoginAs(Actor frequentFlyer) {
    frequentFlyer.attemptsTo(Login.usingTheirCredentials());
    frequentFlyer.should(
            seeThat(the(LOGIN_NOTIFICATION_MESSAGE), 
                    containsText("Logged in as " + frequentFlyer.getName()))
    );
}
```

#### 第 10 章 Summary（p290）

- 可以用 **Selenium WebDriver** 在 Java 中**为基于 web 的应用自动化 UI 验收测试**。
- 自动化 web 测试是**强大的测试工具**，但**应节制使用**，以免**把测试套件拖得太慢**。
- **Selenium WebDriver 是最常见、最成熟的开源浏览器自动化库之一。**
- **把可测试性构建进应用**（例如为关键元素提供**有意义的 id 或 css class**），能让编写**可靠、可持续**的测试自动化代码容易得多。
- 测试异步应用时，可以用**不同类型的等待条件**（如**显式等待与流式等待**），**等到应用处于预期状态后再继续测试**。
- **后续章节**会介绍一系列让你的测试自动化代码**更易维护、更健壮**的技术。

### 第 11 章 Test automation design patterns for the UI layer（p291）

> [!abstract] 第 11 章主线
> 上一章学了用**基础 Selenium WebDriver 代码**自动化一个 web 页面；本章学**如何组织与结构化 UI 测试代码**，让它**更易扩展、更易维护**。
>
> 本章覆盖（原书 "This chapter covers"）：
> - The limitations of unstructured test scripts
> - Page Objects and Page Component Objects
> - Modeling user interfaces and user behavior
> - Action classes and DSLs

#### 11.1 The limitations of unstructured test scripts（p291）

前面用非常简单的代码演示了 WebDriver API——这些例子适合说明各个 WebDriver 方法，但**你不会想为真实的自动化测试写这样的代码**。例如登录 Frequent Flyer 网站的代码（p291–292，原样保留）：

```java
@When("he/she logs on with a valid username and password")
public void logsOnWithAValidUsernameAndPassword() {
    WebDriver driver = WebTestSupport.currentDriver();
    driver.get("http:/ /localhost:3000");
    driver.findElement(By.linkText("Login")).click();
    driver.findElement(By.id("email")).sendKeys(frequentFlyer.email);
    driver.findElement(By.id("password")).sendKeys(frequentFlyer.password);
    driver.findElement(By.id("login-button")).click();
}
```

> [!warning] 这段代码无法扩展（三个问题）
> 1. **每个涉及用户登录的场景都要重复相同或相似的行**；这段逻辑一旦变化，**所有用到它的地方都要改**。
> 2. **把选择器逻辑（如 `By.id("email")`）与传给它的测试数据（`frequentFlyer.email`）混在了一起**——把两件东西放在一起，**改其中一个就有动到另一个的风险**。
> 3. 如果想在测试别处与这个字段交互（例如在另一个场景里输入不同的或无效的 email 值），**就得重复 locator 逻辑** → 更多维护工作；比如 email 字段的 ID 变了，**要改的地方更多**。

#### 11.2 Separating location logic from test logic（p292）

更好的做法：**把选择器逻辑重构成一个地方，以便在多个测试中复用**（p292，原样保留）：

```java
public class LoginPage {
    private static final By EMAIL_FIELD = By.id("email");          
    private static final By PASSWORD_FIELD = By.id("password");    
    private static final By LOGIN_BUTTON = By.id("login-button");  
    private final WebDriver driver;     
    public LoginPage(WebDriver driver) {  
        this.driver = driver;
    }
    public void open() {        
        driver.get("http:/ /localhost:3000/login");
    }
    public void signinWithCredentials(String email, String password) {   
        driver.findElement(EMAIL_FIELD).sendKeys(email);        
        driver.findElement(PASSWORD_FIELD).sendKeys(password);  
        driver.findElement(LOGIN_BUTTON).click();               
    }
}
```

> [!note] 要点
> - 把前面那些代码行**包成一个方法 `signinWithCredentials()`**，并提供 **`open()`** 方法进入正确的页面。
> - 类需要一个 **WebDriver 实例，通过构造函数传入**。

使用方（p293，原样保留）：

```java
@When("he/she logs on with a valid username and password")
public void logsOnWithAValidUsernameAndPassword() {
    LoginPage loginPage = new LoginPage(driver);
    loginPage.open();                                     
    loginPage.signinWithCredentials("jane.smith@acme.com", "s3cr3t";    
}
```

> [!warning] 原文排版错误
> `signinWithCredentials("jane.smith@acme.com", "s3cr3t";` 缺少右括号，应为 `"s3cr3t");`。照抄原文并标注。

> [!tip] 不再硬编码 locator 的两个好处（p293）
> 1. **locator 集中在一处** → 需要更新时**更容易找到**；
> 2. **用可读的常量名** → 读代码时可以**聚焦于"要找哪个元素"，而不是"怎么定位这个元素"**。
>
> 这一原则在使用 `LoginPage` 类时同样成立：**让测试代码聚焦于测试数据与动作意图，而不是单个 web 元素如何被找到和操作。**

#### 11.3 Introducing the Page Objects pattern（p293）

**Page Object 是一个为某一部分用户界面建模的类，它提供一组更面向业务的方法供测试使用，让测试不必关心实际 HTML 页面的实现细节。**

> [!abstract] Page Object 的两大职责
> 1. **把页面的技术实现与测试隔离开** → 测试代码更简单、更易维护。
> 2. **把与某个页面（或 Page Component）交互的代码集中起来** → 网页被修改时，**测试代码只需在一处更新**。

结构良好的自动化验收测试套件通常**至少三层**（p293）：

| 层 | 职责 |
|---|---|
| Business Rules layer | 描述**期望的业务结果** |
| Business Flow layer | 讲述**用户在应用中的旅程** |
| Interaction layer | **直接与系统交互** |

> [!info] 建议复习原书图表：第 294 页 - 图 11.1
> **核心结论：Page Objects 位于 Interaction layer（交互层）。** 它们**向 Business Flow 层提供业务友好的服务**，并**用 WebDriver API 实现与 web 页面的交互**。

> [!note] 原书脚注 1
> 在某些做法中（如本书后面会讲的 **Action classes 与 Screenplay Pattern**），这个概念被推向极致——**定位元素成为 Page Object 类的唯一职责**。

##### 11.3.1 Page Objects are responsible for locating elements on a page（p293）

> Page Object 的首要职责是**知道页面上的东西在哪里、以及如何与它们交互**——即**负责定位测试代码需要交互的元素**。它**知道用什么 locator 策略，并把它们存放在容易找到与更新的地方**。

这样做**避免重复**：web 元素变了，**只需在一处修改 locator 策略**。

```java
public class LoginPage {
    private static final By EMAIL_FIELD = By.id("email");            
    private static final By PASSWORD_FIELD = By.id("password");        
    private static final By LOGIN_BUTTON = By.id("login-button");
  …   
```

> [!info] 建议复习原书图表：第 295 页 - 图 11.2
> **核心结论：Frequent Flyer 应用的菜单栏**——几乎出现在每个屏幕顶部（Book Flights、My Bookings、My Account、Logout 等按钮）。它适合**用单个 Page Object 建模并在多处复用**。

locator 逻辑有时可以更精巧。做法一：为每个按钮各写一个 locator（p295，原样保留）：

```java
public class MenuBar {
    private static final By BOOK_FLIGHTS_BUTTON               
        = By.xpath("//button[contains(.,'Book Flights')]");   
    private static final By MY_BOOKINGS_BUTTON                
        = By.xpath("//button[contains(.,'My Bookings')]");    
    private static final By MY_ACCOUNT_BUTTON                 
        = By.xpath("//button[contains(.,'My Account')]");     
    private static final By LOGOUT_BUTTON                     
        = By.xpath("//button[contains(.,'Logout')]");         
    …
```

> [!question] 问题
> 每个链接的 HTML 结构与对应 XPath locator **非常相似**，这感觉像是在做重复工作。

做法二（更灵活）：**所有按钮共用一套 locator 策略，只把按钮名参数化**（p295–296，原样保留）：

```java
public class MenuBar {
    private WebDriver driver;
    public MenuBar(WebDriver driver) { 
        this.driver = driver; 
    }
    private static By buttonWithLabel(String label) {            
        return By.xpath("//button[contains(.,'" + label + "')]");    
    }                        
    public void navigateToBookFlights() {
        driver.findElement(buttonWithLabel("Book Flights")).click();  
    }
    public void navigateToMyBookings() {
        driver.findElement(buttonWithLabel("My Bookings")).click();   
    }
    public void navigateToMyAccount() {
        driver.findElement(buttonWithLabel("My Account")).click();    
    }
    public void logout() {
        driver.findElement(buttonWithLabel("Logout")).click();        
    }
}
```

> **定位逻辑再次被隐藏在类内部，任何修改都只需在一处完成。**

##### 11.3.2 Page Objects represent objects on a page, not an entire page（p296）

> [!note] 重要澄清
> **尽管名字叫 Page Object，它通常并不代表整个页面。** 现代 web 应用**太丰富太复杂，无法用单个对象表示**——想想一个页面上通常有多少东西：菜单栏、导航元素、搜索框、搜索结果……
> **如果把这些全放进同一个类，代码会迅速变得庞大笨重、难读难懂。**
>
> 更准确的说法是 **Page Component Objects**，因为它们表示的是**页面上某个可复用的组件**。
>
> **Martin Fowler** 在他 2013 年那篇关于 Page Objects 的开创性文章中说：*"Despite the term 'page' object, these objects shouldn't usually be built for each page, but rather for the significant elements on a page"*（`https://martinfowler.com/bliki/PageObject.html`）。

例如：可以用一个 Page Object 表示**出现在每个屏幕上的主菜单栏**，或**在多个地方出现的 featured destinations 列表**。

> [!info] 建议复习原书图表：第 297 页 - 图 11.3
> **核心结论：web 页面通常包含许多彼此独立的组件**（图中示例：`SearchForm`、`MatchingFlightsList`、`MenuBar`、`CurrentUser`）。

##### 11.3.3 Page Objects tell you about the state of a page（p296）

Page Object 还能**用业务术语报告它在页面上看到什么**，**隐藏这些信息是如何定位的细节**。这既**让 WebDriver 逻辑不暴露给测试代码**，又**更容易表达测试意图**。

上一章实现 "Then she should be given access to her account" 的方式（p296，原样保留）：

```java
@Then("he/she should be given access to his/her account")
public void shouldBeGivenAccessToTheAccount() {
    String currentUser = driver.findElement(By.id("current-user"))   
                               .getText();        
    assertThat(currentUser).isEqualTo(frequentFlyer.email);   
}
```

> [!warning] 问题（p296–297）
> 这里**直接与 WebDriver API 交互，同时做了很多件事**：定位元素、取文本、与 email 值比较。**全堆在一起让代码更难读**；也让**代码更难维护**——即便这么简单的例子，也有很多理由导致它要改：
> - **当前用户字段的 locator 可能变**（实现细节）；
> - **可能改成显示用户名字 + 友好欢迎语**（如 "Welcome, Amy!"）而不是枯燥的邮箱地址（**业务逻辑变化**）。
>
> **第二种是业务逻辑的变化，应当反映在 step definition 代码里；第一种只是"如何从屏幕上取到用户描述"的实现细节，它变化时 step definition 代码不应受影响。**

> [!tip] 核心规则
> **使用 Page Object 模型（或本书推荐的其他模式）时，永远不要在 step definition 方法内部直接与 web 元素交互。** 而是**与其他类（如 Page Object）交互**，使用**更可读、以业务为中心的方法名**，让测试代码的意图更明显。

重构后（p297–298，原样保留）：

```java
public class CurrentUserPanel {
    private WebDriver driver;
    public CurrentUserPanel (WebDriver driver) {
        this.driver = driver; 
    }    
    private static final By CURRENT_USER = By.id(“current-user”);   
    public String label() {
        return driver.findElement(CURRENT_USER).getText();   
    }
}
```

```java
@Then(“he/she should be given access to his/her account”)
public void shouldBeGivenAccessToHisAccount() {
    CurrentUserPanel currentUserPanel = new CurrentUserPanel(driver);    
    assertThat(currentUserPanel.label()).isEqualTo(frequentFlyer.email);  
}
```

> [!warning] 考点（p298）
> 注意这里**返回的是字符串，而不是把 `WebElement` 本身暴露出去**——**没有 `getCurrentUserElement()` 这样的方法**。
> **Page Object 绝不应暴露它所封装的页面或组件的实现细节**：Page Object 方法的**入参和返回值应当是字符串、日期、布尔值或领域特定对象等简单类型**，**绝不能暴露 `WebDriver` 或 `WebElement` 类**。
>
> 另注：上面代码中的引号在抽取文本里是弯引号 `“ ”`（原文应为直引号 `"`）。照抄并标注。

##### 11.3.4 Page Objects perform business tasks or simulate user behavior（p298）

Page Object **隐藏 WebDriver 实现，对外呈现更业务友好的门面**。我们通常**不会**写成"返回 WebElement 让外部代码去操作"（p298，原样保留）：

```java
loginPage.getEmailField().sendKeys(frequentFlyer.email);
loginPage.getPasswordField().sendKeys(frequentFlyer.password);
loginPage.getLoginButton().click();
```

有时可以写成逐个元素的独立方法：

```java
loginPage.enterEmail(frequentFlyer.email);
loginPage.enterPassword(frequentFlyer.password);
loginPage.clickLoginButton();
```

> [!tip] 但更常见的是合并为业务动作（p298）
> 本例中"登录"是**一个单独的业务动作**——我们**永远不会只输入 email 而不点登录按钮**，所以与其拆成三个独立步骤，**不如合并成一个更业务友好的方法**：
>
> ```java
>     loginPage.signinWithCredentials(frequentFlyer.email, 
>                                     frequentFlyer.password);
> ```
>
> `signinWithCredentials()` **聚焦于这个动作的业务意图，把如何实际操作各字段的细节隐藏在方法内部**。

> [!info] 建议复习原书图表：第 299 页 - 图 11.4
> **核心结论：飞行搜索表单。** From、To、Travel class 是**必填字段（Mandatory fields）**，**没填完时搜索按钮是禁用的**；**必填字段未填时显示为红色**；还有一个**可选字段（Optional field）**；**按钮在所有必填字段完成后变为可用**。

对应场景（p299，原样保留；另见 `http://mng.bz/aMjz`）：

```gherkin
Background:
  Given Amy is a registered Frequency Flyer member
  And she has logged on with a valid username and password
Rule: Travellers must provide at least departure, destination and travel 
➥ class
  Scenario Template: Missing mandatory fields should be highlighted
    When she tries to search for flights with the following criteria
      | From   | To   | Travel Class   | 
      | <From> | <To> | <Travel Class> | 
    Then the search should not be allowed
    And the <Missing Field> field should be highlighted as missing
    Examples:
      | From   | To        | Travel Class | Missing Field |
      |        | Hong Kong | Economy      | From          |
      | Sydney |           | Economy      | To            |
      | Sydney | Hong Kong |              | Travel class  |
```

> [!warning] 原文拼写错误
> `Frequency Flyer` 应为 `Frequent Flyer`（本书反复出现的拼写问题）。照抄原文并标注。
>
> 另注：这里用了 **`Scenario Template`**（JBehave 风格关键字）而非 `Scenario Outline`，见第 7 章。

**方案 A：每个输入字段一个方法**（p300，原样保留）：

```java
@When("she/he tries to search for flights with the following criteria")
public void searchBy(FlightSearch search) {
    menuBar.navigateToBookFlights();
    searchForm.setDeparture(search.from());
    searchForm.setArrival(search.to());
    searchForm.setTravelClass(search.travelClass());
}
```

`SearchForm` Page Object（p300，原样保留）：

```java
public class SearchForm {
    private WebDriver driver;
    public SearchForm (WebDriver driver) { this.driver = driver; }
    public void setDeparture(String departure) {
        driver.findElement(By.id("departure")).sendKeys(departure);    
    }
    public void setDestination(String destination) {
        driver.findElement(By.id("destination")).sendKeys(destination);   
    }
    private By optionWithLabel(String label) {
        return By.xpath("//mat-option[normalize-space(.)='" + label + "']");
    }
    public void setTravelClass(TravelClass travelClass) {
        driver.findElement(By.id("travel-class")).click();        
        driver.findElement(optionWithLabel(travelClass.getLabel())).click();
    }
}
```

> [!note] 价值（p300）
> 这种做法**呈现了业务可读的信息表示，同时隐藏了值实际如何被录入页面的实现细节**：departure 与 arrival 是文本框，而 travel class 是 **JavaScript 下拉组件**，需要更复杂的 WebDriver 代码才能完成。**所有这些细节都被藏在可读、友好的方法之后。**

**方案 B：单个方法一次性录入所有条件**（p300，原样保留；适用于"即便在负面测试里某些条件为空，也总是全部录入"的偏好）：

```java
    searchForm.enterSearchCriteria("Sydney", "London", TravelClass.ECONOMY);
```

完整 step definition（p300–301，原样保留）：

```java
@When("she/he tries to search for flights with the following criteria")
public void searchBy(FlightSearch search) {
    menuBar.navigateToBookFlights();
    searchForm.enterSearchCriteria(search.from(), 
                                   search.to(), 
                                   search.travelClass());
}
```

##### 11.3.5 Page Objects present state in business terms（p301）

Page Object 还应**把页面状态信息转换成业务术语**。例如图 11.4 的搜索表单里，**字段未填完时高亮为红色，搜索按钮被禁用**。

检查搜索按钮是否被禁用（p301，原样保留）：

```java
public boolean searchIsEnabled() {
    return driver.findElement(By.id("search-button")).isEnabled();
}
```

```java
@Then("the search should not be allowed")
public void searchShouldNotBeAllowed() {
    assertThat(searchForm.searchIsEnabled()).isFalse();
}
```

> **注意：如果检查搜索按钮状态的逻辑变了，我们的 step definition 方法保持不变。**

检查"高亮的字段标签"更棘手：可以检查 CSS 颜色属性，但**那会把你的代码绑死在美术设计师的喜好上**。**更好的办法是找一个把文本标签标识为"未完成"的 CSS 选择器**——本例中**未完成的字段被打上了 `mat-form-field-invalid` class**（见图 11.4 的 HTML 片段）。

```java
public List<String> missingFields() {
    return driver.findElements(By.cssSelector(".mat-form-field-invalid")). 
            .stream()
            .map(label -> label.getText().trim().replace(" *","")).   
            .collect(Collectors.toList());  
}
```

```java
    assertThat(searchForm.missingFields()).containsExactly(“From”);
```

> [!note] 步骤拆解（p301）
> ① 找出所有显示为红色的匹配输入字段 → ② 提取字段标签并**去掉结尾的 `*` 字符** → ③ 把这些标签作为**字符串列表**返回。
> **Page Object 把这些细节对测试代码隐藏起来，把结果暴露为易于消费的字段名列表。**

##### 11.3.6 Page Objects hide wait conditions and other incidental implementation details（p302）

> [!abstract] 原则
> 测试中常常需要**等待某些条件满足后才能继续**。但**等待条件这类细节绝不应直接出现在测试里**：它们**与测试要演示的业务逻辑几乎无关**，只会**给测试代码增加噪音**。**Page Object 方法是隐藏这些实现细节的绝佳场所。**

> [!info] 建议复习原书图表：第 330 页 - 图 11.5
> **核心结论：在 Flying High 应用里搜索航班时会出现一个 spinner（加载指示器）。** 第一步之后**必须等 spinner 消失才能检查真正的搜索结果**——但**这是实现细节**：也许明天搜索结果就用别的方式返回了、不再有 spinner，**但这不应影响我们的场景或 step definition 代码**。

给 `SearchForm` 增加 `submitSearch()` 方法——**点击 Search 按钮并等待 spinner 消失**（p303，原样保留）：

```java
private static final By SEARCH_BUTTON = By.id("search-button");       
private static final By SPINNER = By.cssSelector(".block-ui-spinner");   
public void submitSearch() {
    driver.findElement(SEARCH_BUTTON).click();      
    Wait<WebDriver> wait = new FluentWait<>(driver)
            .withTimeout(Duration.ofSeconds(10))
            .pollingEvery(Duration.ofMillis(100));
    wait.until(invisibilityOfElementLocated(SPINNER));   
}
```

```java
@When("she/he searches for flights with the following criteria")
public void performSearch(FlightSearch search) {
    this.searchCriteria = search;
    menuBar.navigateToBookFlights();
    searchForm.enterSearchCriteria(search.from(), 
                                   search.to(), 
                                   search.travelClass());
    searchForm.submitSearch();
}
```

> **这样 step definition 代码就可以完全专注于这一步涉及的用户交互。**

场景（p302，原样保留）：

```gherkin
Rule: Travelers can search by departure, destination and travel class
  Scenario Outline: Searching for flights by travel class
    When she searches for flights with the following criteria
      | From   | To   | Travel Class   |
      | <From> | <To> | <Travel Class> |
    Then the returned flights should match the travel class <Travel Class>
    Examples:
      | From   | To        | Travel Class    |
      | Sydney | Hong Kong | Economy         |
      | London | New York  | Premium Economy |
      | Seoul  | Hong Kong | Business        |
```

##### 11.3.7 Page Objects do not contain assertions（p303）

> [!warning] 核心规则
> **Page Object 报告页面状态，但不对该状态是否符合预期做出判断**——换言之，**Page Object 里不应该包含断言**。
> **把断言逻辑埋进 Page Object 代码会让 Page Object 更大更复杂，也会让"一个测试究竟在测什么"更难看清。**

正确示例（p304，原样保留）：

```java
@Then("he/she should be given access to his/her account")
public void shouldBeGivenAccessToHisAccount() {
    CurrentUserPanel currentUserPanel = new CurrentUserPanel(driver);    
    assertThat(currentUserPanel.label()).isEqualTo(frequentFlyer.email);    
}
```

> [!note] 关注点分离很清楚
> **step definition 代码描述我们期望什么（以断言的形式），Page Object 告诉我们它在屏幕上看到什么。**

> [!warning] 反模式（p304）
> 永远不要把断言逻辑放进 Page Object 自身，例如下面这段**违反了"把 UI 交互代码与测试逻辑分离"的关注点分离原则**：
>
> ```java
> public void checkThatUserEmailDisplayedIs(String expectedEmail) {   
>     assertThat(driver.findElement(CURRENT_USER).getText())          
>               .isEqualTo(expectedEmail);                            
> }
> ```
>
> 这会**给 Page Object 类增加不必要的复杂度**（想象一下：每个要做的检查都得加一个断言方法！），并且**让人更难知道每个测试到底在测什么**。

##### 11.3.8 WebDriver Page Factories and the @FindBy annotation（p304）

> 虽然可以完全手写 Page Object，但**为每个交互调用 WebDriver 方法很快就会变得重复**。幸运的是 WebDriver 提供了另一个选项：**`PageFactory` 类 + `@FindBy` 注解**，二者结合可以**更高效地定位 web 元素**。
> - **`@FindBy`** 让你指定**如何定位 Page Object 需要的各个 web 元素**；
> - **`PageFactory`** 会**扫描你的类里带注解的 web 元素并配置它们**，使它们**在你与之交互时按需用正确的 locator 策略取出**。

用这种方式重写前面的 `LoginPage`（为简洁省略了 `open()` 方法，p304–305，原样保留）：

```java
public class LoginPage {
    @FindBy(id="email")       
    WebElement emailField;    
    @FindBy(id="password")       
    WebElement passwordField;    
    @FindBy(id="login-button")      
    WebElement loginButton;         
    public LoginForm(WebDriver driver) {
        PageFactory.initElements(driver, this);   
    }
    public void signinWithCredentials(String email, String password) {
        emailField.sendKeys(email);          
        passwordField.sendKeys(password);    
        loginButton.click();                 
    }
}
```

> [!note] 工作原理（p305）
> - `@FindBy` 告诉 WebDriver **如何查找一个 `WebElement` 字段**；
> - 在构造函数里调用 **`PageFactory.initElements()`** 来**为你实例化这些字段**；
> - **每次使用这些字段时，WebDriver 都会执行一次等价于 `driver.findElement(By...)` 的调用**，把它们绑定到页面上对应的元素；
> - `@FindBy` **支持 `driver.findElement(By...)` 可用的全部选择器方法**（见表 11.1）。

**表 11.1 `@FindBy` 注解的各种用法（p305，完整保留）**

| @FindBy expression | Description |
|---|---|
| `@FindBy(id="welcome-message")` | Find by ID |
| `@FindBy(name="email")` | Find by name |
| `@FindBy(className="typeahead")` | Find by CSS class name |
| `@FindBy(css=".typeahead li")` | Find by CSS selector |
| `@FindBy(linkText="Book")` | Find by link text |
| `@FindBy(partialLinkText="Book")` | Find by partial link text |
| `@FindBy(tagName="h2")` | Find by HTML tag |
| `@FindBy(xpath="//span[.='Singapore']")` | Find by XPath expression |

> [!tip] 可以省略注解（p305–306）
> **如果 Page Object 里 `WebElement` 字段的名字与对应 HTML 元素的 name 或 ID 一致，就可以完全不用 `@FindBy`**：
>
> ```java
> public class LoginForm {
>     WebElement email;        
>     WebElement password;     
>     
>     @FindBy(id="login-button")
>     WebElement loginButton;
>     …
> ```
>
> 此时 WebDriver 会自动实例化 `email` 与 `password` 字段。以 email 为例，它**等价于先尝试 `@FindBy(id="email")`，失败则尝试 `@FindBy(name="email")`**。

##### 11.3.9 Finding collections（p306）

`@FindBy` **不限于单个字段，也可以用来取 web 元素的集合**。

场景（p306，原样保留）：

```gherkin
Rule: Travelers can search by departure, destination and travel class
  Scenario Outline: Searching for flights by travel class
    When she searches for flights with the following criteria
      | From   | To   | Travel Class   |
      | <From> | <To> | <Travel Class> |
    Then the returned flights should match the travel class <Travel Class>
    Examples:
      | From   | To        | Travel Class    |
      | Sydney | Hong Kong | Economy         |
      | London | New York  | Premium Economy |
      | Seoul  | Hong Kong | Business        |
```

> [!info] 建议复习原书图表：第 334 页 - 图 11.6
> **核心结论：匹配航班的列表（The list of matching flights）**——每条结果是一个"卡片"，包含 departure、destination、travel class 等信息。

定义 `MatchingFlightsList` Page Object，用 `@FindBy` 取出对应各条匹配航班的 web 元素列表（p307，原样保留）：

```java
@FindBy(css = ".flight-container .card")
private List<WebElement> matchingFlights;
```

但**要返回的不应是 `WebElement` 列表，而是业务友好的格式**。用 **Java record（Java 14+ 的语言特性）** 给搜索结果条目建模：

```java
  public record MatchingFlight(String departure, 
                               String destination, 
                               TravelClass travelClass) {}
```

用 Java 8 streams 把 web 元素转换成 `MatchingFlight` 对象（p307，原样保留）：

```java
matchingFlights.stream()
        .map(element -> new MatchingFlight(
                element.findElement(By.cssSelector(".departure")).getText(),
                
element.findElement(By.cssSelector(".destination")).getText(),
                TravelClass.withLabel(
                        element.findElement(
                                By.cssSelector(".travel-class")
                        ).getText())
        )).collect(Collectors.toList());
```

重构后的完整类（p307–308，原样保留）：

```java
public class MatchingFlightsList {
    private WebDriver driver;
    public MatchingFlightsList(WebDriver driver) {
        this.driver = driver;
        PageFactory.initElements(driver, this);
    }
    @FindBy(css = ".flight-container .card")    
    private List<WebElement> matchingFlights;   
    private final static By DEPARTURE = By.cssSelector(".departure");       
    private final static By DESTINATION = By.cssSelector(".destination");   
    private final static By TRAVEL_CLASS = By.cssSelector(".travel-class"); 
    public List<MatchingFlight> matchingFlights() {
        return matchingFlights.stream()             
                .map(element -> new MatchingFlight(              
                        element.findElement(DEPARTURE).getText(),       
                        element.findElement(DESTINATION).getText(),     
                        TravelClass.withLabel(                          
                            element.findElement(TRAVEL_CLASS).getText() 
                        )
                )).collect(Collectors.toList());            
    }
}
```

最后一块拼图：取出 `MatchingFlight` record 列表，**检查每一条都匹配期望的舱位**（p308，原样保留）：

```java
@ParameterType("Economy|Premium Economy|Business")   
public TravelClass travelClass(String value) {       
    return TravelClass.withLabel(value);             
}
@Then("the returned flights should match the travel class {travelClass}")
public void shouldMatchTravelClass(TravelClass expectedClass) {
    assertThat(matchingFlightsList.matchingFlights())   
            .isNotEmpty()                        
            .allMatch(flight -> flight.travelClass() == expectedClass,   
                      "should have a travel class of " + expectedClass   
    );
}
```

##### 11.3.10 Page Objects in Serenity BDD（p308）

> 后续几章的代码示例会**使用 Serenity BDD 内置的 WebDriver 支持**（`http://serenity-bdd.info/`）。**我们要讨论的东西不用 Serenity BDD 也都能做**，但它让我们**用更少的样板代码和设置**写出更多自动化代码。

Serenity BDD 带来的便利（p308–309）：

| 便利 | 说明 |
|---|---|
| 自动管理 WebDriver 实例 | **Serenity BDD 负责建立与关闭 WebDriver 实例**，你不用自己做 |
| 增强 WebDriver API | 主要通过 **`PageObject`** 与 **`WebElementFacade`** 类 |
| `type()` 方法 | **扩展了 `WebElement` 的 `sendKeys()`**：**确保字段就绪并在发送键值前先清空它** |

用 Serenity BDD 实现前面的 `LoginPage`（p308–309，原样保留）：

```java
@DefaultUrl("/login")      
public class LoginPage extends PageObject {     
    @FindBy(id="email")
    WebElementFacade email;     
    
    @FindBy(id="password")
    WebElementFacade password;
    
    @FindBy(id="login-button")
    WebElementFacade loginButton;
    public void signinWithCredentials(String emailValue, 
                                      String passwordValue) {
        email.type(emailValue);          
        password.type(passwordValue);    
        loginButton.click();
    }
}
```

- `@DefaultUrl("/login")`：定义该 Page Object 被 open 时使用的**相对或绝对 URL**；
- **所有 Serenity BDD Page Object 都继承 `PageObject` 类**；
- **`WebElementFacade`** 是可选的增强类，增强了 WebDriver 的 `WebElement`。

**Serenity 还会自动为你实例化测试里的 Page Object 字段**，所以不用显式创建（p309，原样保留）：

```java
LoginPage loginPage;   
@When("^s?he (?:logs|has logged) on with a valid username and password$")
public void logsOnWithAValidUsernameAndPassword() {
    loginPage.open();
    loginPage.signinWithCredentials(frequentFlyer.email, 
                                    frequentFlyer.password);
}
```

> [!note] 正则解读
> `^s?he (?:logs|has logged) on with a valid username and password$`：`s?` 让 she/he 都匹配；`(?:...)` 是**非捕获分组**，让 "logs" 与 "has logged" 两种措辞都匹配但**不作为参数传入**；`^` 与 `$` 锚定首尾。

#### 11.4 Going beyond Page Objects（p309）

> [!abstract] Page Object 的两个局限（p309）
> 1. **Page Object 天然聚焦于用户界面**。如果**只有 Page Object**，就会有**一切都通过 UI 测试的诱惑**，从而**错失用更快更可靠的 API 调用来实现某些步骤、精简测试的机会**。
> 2. **Page Object 会变得庞大臃肿**，**把业务导向的逻辑**（如"搜索航班"）**与 UI 实现细节**（如"从下拉菜单里选舱位"）**混在一起**。很多人掉进的陷阱是：**写出与用户界面结构高度同构、甚至重复的 Page Object**，这会**让 Page Object 类更复杂、更脆弱**。

解决办法：**在 step definition 与交互层之间再引入一层抽象**。对更大更复杂的应用，这有几个好处（p310）：

- **Cucumber 场景里业务导向的步骤（the what）与这些步骤如何实现的细枝末节（the how）之间，分离得更干净**；
- **在不同场景之间复用业务步骤的选择更多**，而**不必给 Page Object 增加复杂度**。

> [!note] 术语
> 这种做法有时被称为 **DSL（domain-specific language，领域特定语言）**，因为它**以非常可读的方式对业务领域建模**。我们把实现这一层的类和对象称为 **actions（动作类）**（以便与 Page Object 区分）。

##### 11.4.1 Action classes（p310）

场景（p310，原样保留）：

```gherkin
Example: Amy successfully logs on to the Frequent Flyer app
  Given Amy is a registered Frequency Flyer member
  When she logs on with a valid username and password
  Then she should be given access to her account
```

用 Page Object 的 step definition（p310，原样保留）：

```java
@When("he/she logs on with a valid username and password")
public void logsOnWithAValidUsernameAndPassword() {
    LoginPage loginPage = new LoginPage(driver);
    loginPage.open();                                   
                                                       
    loginPage.signinWithCredentials(frequentFlyer.email,    
                                    frequentFlyer.password)    
     
}
```

> [!warning] 问题（p310）
> 这段代码**与用户界面实现高度耦合**：第一步**显式打开一个页面并输入凭据**。这本身没问题，但意味着**我们只能通过 UI 执行这一步**。如果我们想精简（例如**通过 Cookie 提供认证信息，或用别的认证机制**），**就得重写整个步骤**。
>
> 设想：如果有一个类，**它的职责是从业务视角对整个登录过程建模——不是登录页面，而是登录过程整体，无论我们是通过 UI 还是别的机制登录**？

用 Action class（p311，原样保留）：

```java
@Steps            
Login login;   
@When("^s?he (?:logs|has logged) on with a valid username and password$")
public void logsOnWithAValidUsernameAndPassword() {
    login.as(frequentFlyer);                        
}
```

`Login` 类实现 `as()` 方法，知道如何打开登录页并输入正确的用户凭据（复用前面定义的 Page Object 类）。登录涉及两步：打开登录页 + 输入正确凭据（p311，原样保留）：

```java
public class Login {
    LoginForm loginForm;    
    @Step("Login as {0}")                    
    public void as(FrequentFlyer frequentFlyer) {
        loginForm.open();
        loginForm.enterCredentials(frequentFlyer.email, 
                                   frequentFlyer.password);
        loginForm.submit();
    }
}
```

> [!note] 概念与注解
> - **`Login` 类就是一个 Action class**：**封装某个特定业务任务或动作的类**。Action class **知道需要与哪些页面（或 API）交互，但不需要知道"如何定位页面上某个元素"这类实现细节。**
> - **`@Steps`**（Serenity BDD 注解）：**自动实例化该类及其嵌套的 Page Object**。
> - **`@Step("Login as {0}")`**（Serenity BDD 注解）：**让这个方法调用在测试报告中显示为一个步骤**；**`{0}` 代表方法的第一个参数**（本例中是 frequent flyer）。
> - `LoginForm` 字段会**由 Serenity BDD 自动初始化**。

##### 11.4.2 Query classes（p311）

另一种 Action class，有时称为 **Query class**，**专注于读取系统状态并以业务友好的术语返回给测试代码**。

用 Page Object 方法的写法（p311，原样保留）：

```java
@Then("he/she should be given access to his/her account")
public void shouldBeGivenAccessToHisAccount() {
    CurrentUserPanel currentUserPanel = new CurrentUserPanel(driver);    
    assertThat(currentUserPanel.email()).isEqualTo(frequentFlyer.email);    
}
```

> [!warning] 问题（p311–312）
> 这**会给 Page Object 类增加不必要的复杂度**，尤其是**不同测试需要从同一页面获取不同信息时**。它**也把测试类绑死在实现上**：如果我们决定**显示用户的名字而不是邮箱地址**会怎样？步骤的意图（"他/她应当被授予对其账户的访问权限"）**依然成立，但实现会崩**。

改为**专门的 query class**，负责判断当前用户是否为期望的用户（p312，原样保留）：

```java
public class CurrentUser extends UIInteractionSteps {   
    public boolean isConnectedAs(FrequentFlyer frequentFlyer) {
        return frequentFlyer.email.equals(textOf("#current-user"));   
    }
}
```

```java
@Then("he/she should be given access to his/her account")
public void shouldBeGivenAccessToHisAccount() {
    assertTrue("the current user should be shown as " + frequentFlyer,   
               currentUser.isConnectedAs(frequentFlyer));       
}
```

> [!note] 说明（p312）
> - **`UIInteractionSteps`** 是 Serenity BDD 的基类，供**与用户界面交互的 Action 或 Query 类**使用。
> - **`textOf()`** 方法**返回由给定 locator 定位到的元素的文本值**。
> - `assertTrue` 的**（可选）额外文本参数**有助于**更清楚地描述我们在断言什么**。
> - 现在 step definition **只需检查当前用户是否以期望身份登录，而不必知道这是怎么做到的**。

##### 11.4.3 DSL layers and builders（p312）

> [!abstract] 价值
> **用 Action class 对业务流程建模给了我们很大灵活性**：可以写出**高度富有表现力、可读的应用代码，为用户与系统的行为建模**，从而让测试代码**更易写、更易理解、维护成本更低**。

搜索场景（p312，原样保留）：

```gherkin
Scenario Outline: Searching for flights by travel class
  When she searches for flights with the following criteria
    | From   | To   | Travel Class   |
    | <From> | <To> | <Travel Class> |
  Then the returned flights should match the travel class <Travel Class>
  Examples:
    | From   | To        | Travel Class    |
    | Sydney | Hong Kong | Economy         |
    | London | New York  | Premium Economy |
    | Seoul  | Hong Kong | Business        |
```

> [!question] 挑战（p312）
> 用 Page Object 的实现对这个特定场景很好用。**但如果我们还有其他场景，比如往返行程（return trip）或多段行程（multistop journey）呢？**

**Fluent Interface（流式接口）**——**一种用方法链（method chaining）提升可读性的 API**（p313，原样保留）：

```java
@When("she/he searches for flights with the following criteria")
public void performSearch(FlightSearch search) {
    searchFlights.from(search.from())
            .to(search.to())
            .inTravelClass(search.travelClass())
            .andViewResults();
}
```

往返行程——**只需给 API 加一个条件**（原样保留）：

```java
@When("she/he searches for return flights with the following criteria")
public void performSearch(FlightSearch search) {
    searchFlights.from(search.from())
            .to(search.to())
            .inTravelClass(search.travelClass())
            .withAReturnTrip()
            .andViewResults();
}
```

多段行程（原样保留）：

```java
    searchFlights.from("London")
            .to("New York")
            .thenTo("Los Angeles")
            .inTravelClass(TravelClass.ECONOMY)
            .withAReturnTrip()
            .andViewResults();
```

实现方式之一——**复用已有的 Page Object**，在类的每个方法里调用一个或多个 Page Object（p313–314，原样保留）：

```java
public class SearchFlights extends UIInteractionSteps {
    @Steps
    Navigate navigate;
    SearchForm searchForm;
    public SearchFlights from(String departure) {
        navigate.toTheBookFlightsPage();
        searchForm.setDeparture(departure);
        return this;
    }
    public SearchFlights to(String destination) {
        searchForm.setDestination(destination);
        return this;
    }
    public SearchFlights inTravelClass(TravelClass travelClass) {
        searchForm.setTravelClass(travelClass);
        return this;
    }
    public void andViewResults() {
        searchForm.submitSearch();
    }
}
```

> [!note] 注解（p314）
> 原书称"编写 DSL 本身值得单独写一本书"（writing DSLs is a topic worth a book in its own right）。这是一个**非常简单的 Fluent Interface 示例**——一种让我们**在 step definition 里写出更灵活、更可读代码**的编码风格。

#### 第 11 章 Summary（p314）

- 可以用 **Page Objects** 让 UI 场景的 step definition 代码**更可维护**。
- 可以用 **Action classes 与 Fluent Interfaces** 把 step definition 代码**与 WebDriver API 隔离开**。
- **下一章**：一种更高级的 step definition 编写方式——**Screenplay Pattern**。

### 第 12 章 Scalable test automation with the Screenplay Pattern（p315）

> [!abstract] 第 12 章主线（p315）
> 随着测试自动化框架成长，你会很快意识到**最大的问题不是"如何自动化每一个新场景"，而是"能否在添加新场景的同时保持代码库简单可维护"**。当测试套件要与**不同 UI 组件、API、数据库**等交互时，**保持代码简单一致会越来越难**。
>
> **Screenplay Pattern 就是一种在框架成长过程中把这种复杂度控制住的方法**：它是**一种以 actor 为中心的可执行规格说明建模方法**，**用函数式组合（functional composition）帮助捕获领域语言、表示系统需要支持的各种工作流**，让**技术的和非技术的受众都容易理解**。
>
> 本章覆盖（原书 "This chapter covers"）：
> - Actor-centric testing and the Screenplay Pattern
> - Interacting with the application with Screenplay Interactions
> - Querying the state of the system with abilities and questions
> - Grouping interactions together to model higher-level business tasks
> - Integrating Screenplay code with Cucumber

#### 12.1 What is the Screenplay Pattern, and why do we need it?（p315）

第 8、9、10 章讲了几种保持测试自动化代码整洁的方法，Page Object 是其一——它**把底层 WebDriver 代码与 step definition 代码分离**，**减少重复、简化 step definition 代码**。

> [!warning] 但 Page Object 随应用成长会带来两个主要问题（p316）
> 1. **过度依赖 Page Object 的测试，往往把过多注意力放在"用户界面是如何构建的"上**：花大量篇幅描述**哪些字段在哪些页面上、如何从一页导航到另一页**，让人**难以退一步看清用户真正在业务上想达成什么**；更不用说 **Page Object 天生只建模与图形用户界面的交互**，这意味着**把 API、批处理或基于数据库的交互纳入测试会显得别扭、与基于 UI 的交互不一致**。
> 2. **可维护性问题**：对大型应用，**Page Object 类常常试图做太多事**——例如**把太多不相关的字段或页面元素塞进同一个类，仅仅因为它们出现在应用的同一页上**；或者**用复杂的类层次结构去模仿实际应用中页面的组织方式**。

解决思路：**在我们场景描述的业务行为（the what）与代码为交付该行为必须做的事（the how）之间，增加一层不同的抽象**。这**让 Page Object 更简单易懂**，并**让测试代码把更多精力放在用户旅程与业务任务上**。

> 第 11 章讲的 **Action classes 模式**就是实现这种分离的一种方式：**行为被建模为方法或函数，每个方法描述一个特定的业务任务**。

示例场景（p317，原样保留）：

```gherkin
Rule: Travelers can search by departure, destination, and travel class
  Scenario Outline: Searching for flights by travel class
    Given Amy is logged on as registered Frequency Flyer member
    When she searches for flights with the following criteria
      | From   | To   | Travel Class   |
      | <From> | <To> | <Travel Class> |
    Then the returned flights should match the travel class <Travel Class>
  
  Examples:
      | From   | To        | Travel Class    |
      | Sydney | Hong Kong | Economy         |
      | London | New York  | Premium Economy |
      | Seoul  | Hong Kong | Business        |
```

> [!info] 建议复习原书图表：第 317 页 - 图 12.1
> **核心结论：Frequent Flyer 应用的搜索页面**接受若干需要我们录入的搜索条件（From、To、Travel class 等）。

用 Action class（`SearchFlights`）实现的 `When` 步骤（p317，原样保留）：

```java
@Steps
SearchFlights searchFlights;
@When("she/he searches for flights with the following criteria")
public void performSearch(FlightSearch search) {
    searchFlights.from(search.from())
                 .to(search.to())
                 .inTravelClass(search.travelClass())
                 .andViewResults();
}
```

`SearchFlights` 类内部与应用交互的代码（Serenity BDD，p318，原样保留）：

```java
public void to(String destination) {
    $("#destination").type(destination);    
    waitingForNoLongerThan(1).second()      
        .find("/span[contains(.,'{0}')]", destination)   
        .click();            
  
}
```

> [!warning] Action class 方式的三个局限（p318）
> 这种方式干净、可读，对简单场景很好用。但：
> 1. **复用性不如我们所愿**：上面这段**下拉框逻辑在应用中任何遇到类似下拉字段的地方都要重复一遍**。
> 2. **隐含假设只有一个外部 actor 与系统交互**——当**涉及多个 actor** 时，"工作流各部分之间的边界会变得模糊，事情会变棘手"。
>    - **现实项目中很多场景确实需要多个 actor**：复杂业务应用常要演示**多用户工作流**——例如**贷款申请需要客户提出申请，然后由一个或多个银行员工审核并批准或拒绝**；**聊天系统与游戏**也是多个 actor 相互交互的常见例子。
> 3. **复用的另一重限制**：**单个方法容易复用，但如果想把一串方法（如 search flights → select a flight → book the flight）组合成一个任务（如 make a booking），就得为它新建一个方法** → 导致 **Action class 越来越大、方法越来越多**。

**Screenplay Pattern 提出的是一种不同的思路**——许多人觉得它**更灵活、更优雅**：**以 actor 为中心**，**建模与应用交互的 actor，以及这些 actor 为达成目标而执行的任务**。**任务一旦写好，就特别容易复用和组合**，所以这个模式**很适合大型应用**。

用 Screenplay 自动化上面场景的第二步（p318，原样保留）：

```java
@When("{actor} searches for flights with the following criteria")
public void performSearch(Actor traveler, FlightSearch searchCriteria) {
    traveler.attemptsTo(                                     
            SearchFlights.matchingCriteria(searchCriteria).  
    );
}
```

`SearchFlights` 类封装了该搜索表单的逻辑，把交互细节藏在业务可读的门面之后（p319，原样保留）：

```java
public class SearchFlights {
    public static Performable matching(FlightSearch searchCriteria) {
        return Task.where("Search for matching flights",  
                Navigate.toBookFlights(),               
                Type.theValue(searchCriteria.from())    
                    .into(SearchFlightsForm.FROM),                      
                Type.theValue(searchCriteria.to())      
                    .into(SearchFlightsForm.TO),
                Select.option(searchCriteria.travelClassName())      
                      .from(SearchFlightsForm.TRAVEL_CLASS_DROPDOWN),
                Click.on(SearchFlightsForm.SEARCH_BUTTON),          
                WaitUntil.the(SearchResultsList.SEARCH_RESULTS,isVisible())
                         .forNoMoreThan(5).seconds()   
        );
    }
}
```

> [!note] Screenplay 的精髓（p319）
> **即便不理解这个模式的细节，这段代码依然非常可读**：每一步都描述了 **actor 在做什么、在与哪个元素交互**。**在每一层，我们都专注于描述"该层发生了什么"，而把"怎么做"留给下一层**——这在很多方面就是 Screenplay Pattern 的精髓。
>
> **Page Object 架构用"解决方案的语言"（页面、UI 元素等）描述事物；而 Screenplay 用"业务或问题领域的语言"建模**——因此 **Screenplay Pattern 与行为驱动的验收测试编写方式天然契合**。

> [!info] Screenplay Pattern 的起源（原书侧栏，p319）
> 它近年才流行起来，但**并不是新想法——核心概念已经存在一段时间了**：
> - 一切始于 **2007 年的 Agile Alliance Functional Testing Tools workshop（AAFTT）**。**Kevin Lawrence** 的演讲 **"In Praise of Abstraction"** 启发 **Antony Marcano** 实现了一个流式 DSL——基于 Kevin 的想法，**用交互设计师的语言来建模验收测试中的抽象层**。
> - 一年后（**2008**），在 **Andy Palmer** 的帮助下，这个流式 DSL 变成了 **JNarrate**。
> - **2012 年底**，Antony 与 Andy 联手 **Jan Molak**。他们**对 Kevin 模型的实验**，加上**弥补 Page Object 模式缺陷、把 SOLID 设计原则应用于验收测试**的愿望，在 **2013 年**催生了 **screenplay-jvm**（`https://github.com/screenplay/screenplay-jvm`）。
> - **2015 年**，Antony、Andy 与 Jan 开始与 **John Ferguson Smart** 合作，**后来被称为 Screenplay Pattern 的东西进入了 Serenity BDD**，并由此传播到更广阔的测试自动化社区。

#### 12.2 Screenplay fundamentals（p320）

> [!note] 名字的由来
> **尽管名字里有 "screen"，Screenplay Pattern 与电脑屏幕毫无关系**——相反，它是**一种通用的方法，用来为"以用户为中心的、与我们系统的任何外部接口交互的验收测试"建模**。
>
> 名字的灵感来自**电影制作**：在那里，**screenplay（剧本）描述参与演出的 actors、他们的对白、以及他们执行的各种任务**。在测试自动化世界里，**我们用 actors 代表系统的用户**，**把他们的行为和微目标建模为 tasks**，**tasks 指示 actors 要执行哪些活动、检查哪些东西**。这些**用你创建的领域特定测试语言来表达、由你定义的各个 actor 执行的活动序列，就成了 screenplays（剧本）**。

好处：**更清晰地描述用户与系统行为**、**更容易把行为封装成可复用代码**，并**引导我们走向干净、设计良好的抽象层**，让代码库**更易理解与维护**。**这种对用户与用户行为的关注使 Screenplay Pattern 非常契合许多 BDD 场景。**

> [!abstract] Screenplay Pattern 的五个要素（p320）
> | 要素 | 说明 |
> |---|---|
> | **Actors** | 代表**与我们的系统交互的用户与外部系统** |
> | **Interactions** | 代表 **actor 在我们的系统中能执行的最基本活动**，如点击按钮、向 API 发送请求 |
> | **Abilities** | **使 actor 能够通过系统的各种接口与之交互**的能力 |
> | **Questions** | **被 actor 回答后，提供关于系统状态的信息** |
> | **Tasks** | 让我们**把一系列 interaction 或其他 task 分组、组合、复用** |
>
> **这五个元素组合起来，就能表达任何我们需要的功能验收测试，无论多复杂或多简单。**

> [!info] 建议复习原书图表：第 321 页 - 图 12.2
> **核心结论：Screenplay Pattern 是一个以 actor 为中心的模型。** `Actor` —Performs→ `Tasks`；`Tasks` —Made up of→ `Interactions`；`Actor` —Has→ `Abilities`；`Abilities` —Enables→（actor 与 system under test 的）`Interactions` 与 `Questions`；`Questions` —Answers→ `Actor` —About the state of→ `System under test`。

#### 12.3 What is an actor?（p320）

> [!note] 要点
> Screenplay Pattern 是**以用户为中心的模型**，因此 **actor 是其关键要素、是我们编写的每个测试场景的起点**。**一个 actor 代表与被测系统交互的某人或某物**——例如一个用户，**甚至一个外部系统**。
> **Actor 也可以对应我们在第 7 章引入的 persona**（见 7.6.5 节），也就是我们一直在 Gherkin 场景里使用的那些角色。
> **当 actor 代表用户 persona 时，我们常给他们起好记的名字**，如 **Tracy the Traveler** 或 **Amy the Account Manager**。

用 Serenity BDD 在 Java 中定义一个新的 Screenplay actor（p320，原样保留）：

```java
    Actor tracy = Actor.named("Tracy");
```

#### 12.4 Actors perform tasks（p321）

> [!note] 隐喻（p321）
> 定义 actor 只是开始——**一个从不上台的明星算不上明星；actor 只有在电影里扮演角色时才变得有趣**。同理，在 Screenplay 场景中，我们要**看到我们的 actor 行动起来，执行业务任务、把事情做成**。
>
> **和电影里的真实演员一样，Screenplay actor 在测试里有一个角色要扮演**：他们有**明确的业务目标**（购买机票、开具发票、批准贷款），为达成这些目标，他们需要**执行一系列业务任务**（搜索航班、定位客户、做信用检查）。
>
> **这些任务用业务或领域语言来表达，建模的是 actor 在业务层面需要做什么，而不是用屏幕、按钮或 API 来表达。** 例如 actor（比如 Tracy）想订机票，她需要做的其中一件事就是**搜索可用航班**。
>
> **这些任务又可能由子任务组成**：例如要开具发票，actor 需要**找到客户信息并提供销售明细**；而找到客户信息又要**使用 CRM 系统、搜索客户**等等。

用 task 建模（p322，原样保留）：

```java
tracy.attemptsTo(
    BookAFlight.from("London")
               .to("New York")
               .inClass(Business) 
               .departingIn(2).days()
);
```

> [!note] 关键（p322）
> 注意我们**努力使用业务的语言**——这个任务**没有指定任何具体实现，可以用很多种方式实现**。这里的关键是：**我们用业务术语表达了 actor 需要做什么**。

#### 12.5 Interactions model how actors interact with the system（p322）

**Tasks 代表 actor 如何看待世界，独立于任何特定实现。但要执行任务，actor 必须反过来与被测系统交互，才能达成这些目标。**

> [!info] 建议复习原书图表：第 323 页 - 图 12.3
> **核心结论：Actors 通过 Interaction 类与被测系统交互。** 关系与图 12.2 相同，但强调 **Interactions —Invoke→ System under test**。

交互可以有多种形式：actor 可能需要**导航到某个 URL**、**点击按钮**、**往字段里输入值**，或者**向 REST API 发送 HTTP 请求**。

> [!note] 统一模式与 "attemptsTo" 的措辞（p323）
> **无论与什么系统交互，Screenplay Pattern 中都使用同一模式：`actor.attemptsTo()` 方法，然后给出我们希望 actor 执行的活动列表。**
> 之所以说 **"attempts to"（尝试去做）** 而不是更有信心的 "performs" 或 "does"，是因为**这毕竟是一个测试，事情可能会出错**。

假设我们想让 Tracy 点击图 12.1 中的搜索图标（可用 CSS 表达式 `#search-button` 标识），Screenplay 代码（p323，原样保留）：

```java
tracy.attemptsTo(Click.on("#search-button"));
```

或者用更显式的 Selenium locator 风格：

```java
tracy.attemptsTo(Click.on(By.id("search-button")));
```

> [!note] 两种情况下我们都在使用 **`Click` interaction 类**做实际工作。**在底层，这个类会找到该 actor 的 WebDriver 实例，并为我们执行相应的 Selenium 命令。**
> **`Click` 只是 Serenity BDD 等 Screenplay 库开箱提供的数百个内置 interaction 类之一**，所以**你通常不必自己实现底层交互**。

##### 12.5.1 Actors can perform multiple interactions（p323）

通常一个 actor 要做不止一件事才能达成目标。例如 Tracy 登录应用时，需要**输入邮箱地址和密码，然后点击 Login 按钮**（图 12.4）。

> [!info] 建议复习原书图表：第 323 页 - 图 12.4
> **核心结论：Frequent Flyers 登录页**（email、password 字段 + Login 按钮）。

写法一：重复调用 `attemptsTo()`（p323–324，原样保留）：

```java
tracy.attemptsTo(Open.url("http:/ /localhost:3000/"));
tracy.attemptsTo(Click.on("//button[normalize-space()='Login']");
tracy.attemptsTo(Enter.theValue("tracy@traveler.com").into("#email"));
tracy.attemptsTo(Enter.theValue("secretPassword").into("#password"));
tracy.attemptsTo(Click.on("#login-button"));
```

> [!warning] 问题
> 这会**变得重复，并分散对动作流程的注意力，让代码更难读**。

写法二（更干净）：**单次调用 `attemptsTo()`，传入一个活动序列**（p324，原样保留）：

```java
tracy.attemptsTo(
    Open.url("http:/ /localhost:3000/"),    
    Click.on("//button[normalize-space()='Login']"),   
    Enter.theValue("tracy@traveler.com").into("#email"),     
    Enter.theValue("secretPassword").into("#password"),     
    Click.on("#login-button")      
);
```

> [!warning] 原文排版错误
> 写法一第 2 行 `tracy.attemptsTo(Click.on("//button[normalize-space()='Login']");` 缺少一个右括号。照抄原文并标注。
>
> 另注：**`Enter` interaction 类等价于 Selenium 的 `sendKeys()` 方法**——把一个文本值输入到指定字段。

> [!tip] 生态
> 这类 interaction 类的设计目标是**让与用户界面的交互简单直观**。**Serenity BDD**（`http://serenity-bdd.info`、`https://serenity-bdd.github.io`）与 **Serenity/JS**（`https://serenity-js.org`）等 Screenplay 实现通常**自带大量面向不同场景的 interaction**。

**表 12.1 常见的 Screenplay UI Interaction 类（p324–325，完整保留）**

| Interaction | Usage | Example |
|---|---|---|
| `Clear` | Clear a text field | `Clear.field("#email")` |
| `Click` | Click on an element | `Click.on("#login-button")` |
| `Enter` | Type a value into a field | `Enter.theValue("secretPassword").into("#password")` |
| `Open` | Open a given URL (in Serenity BDD) | `Open.url("https:/ /www.google.com")` |
| `Navigate` | Open a given URL (in Serenity/JS) | `Navigate.to("https:/ /www.google.com")` |
| `Scroll` | Scrolls the browser to the specified element | `Scroll.to("#login-button")` |
| `SelectFromOptions` | Select a dropdown list value (in Serenity BDD) | `SelectFromOptions.byVisibleText("Economy").from("#travel-class")` |
| `Select` | Select a dropdown list value (in Serenity JS) | `Select.option("Economy").from(travelClass)` |

##### 12.5.2 Interactions are objects, not methods（p325）

> [!note] 一个容易第一眼忽略的重要细节（p325）
> 上面代码里的**每一个 interaction 都不是某个类的方法，而是一个独立的对象**。这是 **Screenplay 的核心原则**，也正是**这个模式灵活性的重要来源**。

对比传统 WebDriver 代码（p325–326，原样保留）：

```java
WebElement loginButton = driver.findElement(By.id("#login-button"));   
loginButton.click();    
```

Screenplay 的做法（原样保留）：

```java
tracy.attemptsTo(              
    Click.on("#login-button")  
);
```

> [!note] 表面相似，本质不同（p326）
> 表面上两段代码很像——都是在点击按钮；**但我们不是调用 `click()` 方法，而是创建并传递一个 `Click` 类的新实例给 `attemptsTo()` 方法**。
>
> 这带来**更灵活的架构**：
> - **想加新行为时不必修改现有类**，只需**创建一个新的 interaction 类**；
> - **不必大量改动现有代码，就降低了无意中破坏某些东西的风险**。
>
> 举例：**`WebDriver` 类没有执行双击的方法**。要用双击，就得引入 WebDriver 的 `Actions` 类并换一种编码风格：
> ```java
> WebElement loginButton = driver.findElement(By.id("#login-button"));
> Actions action = new Actions(driver);
> action.doubleClick(loginButton).perform();
> ```
> 而在 Screenplay 中，我们**只需换一个 interaction 类**：
> ```java
> tracy.attemptsTo(
>     DoubleClick.on("#login-button")
> ); 
> ```
>
> **Screenplay 库通常自带大量面向各种场景的 interaction 类，但自己写也很容易**（本章后面会讲）。

> [!note] 原书脚注（技术细节）
> **严格来说，每个 interaction 都实现了一个名为 `performable` 的特殊 Screenplay 接口，而 `attemptsTo()` 方法接受一个 performable 对象列表作为参数。**

##### 12.5.3 Interactions can perform waits as well as actions（p326）

> 与现代应用打交道时，我们经常需要**等待某些事情发生**：等 API 调用把结果返回到屏幕、等后端系统更新某条记录的状态、或等我们的应用收到某个消息或事件。
> **Screenplay Pattern 给了我们一种优雅的方式来等待某个特定状态。**

例如搜索航班时需要**等服务器返回结果**——视觉上表现为一个 spinner（图 12.5）。在 Serenity BDD 里可以用 `WaitUntil` interaction 等 spinner 消失（p326，原样保留）：

```java
tracy.attemptsTo(
       WaitUntil.the(".block-ui-spinner", isNotVisible())   
                .forNoMoreThan(10).seconds()    
   )
```

或者等新页面上的搜索结果可见（p327，原样保留）：

```java
tracy.attemptsTo( 
       WaitUntil.the(".flight-container", isVisible())    
                .forNoMoreThan(10).seconds()    
   )
```

> [!info] 建议复习原书图表：第 326 页 - 图 12.5
> **核心结论：等待搜索结果（Waiting for the search results）**——搜索进行中显示 spinner，结果返回后 spinner 消失、结果列表出现。**Screenplay 的等待可以"等 spinner 消失"或"等结果可见"两种写法。**

> [!note] 匹配器来源
> **`isNotVisible()` 与 `isVisible()` 来自 `WebElementStateMatchers` 类**，其中包含许多类似方法（见表 12.2）。

也可以用 **Selenium 的 `ExpectedConditions` 类**访问大量等待条件（p327，原样保留）：

```java
tracy.attemptsTo( 
        WaitUntil.the(titleIs("Search Results"))    
                 .forNoMoreThan(Duration.of(3, SECONDS))   
    );
```

甚至可以用 `Wait` 类**等到某个任意函数完成**（原样保留）：

```java
tracy.attemptsTo(
        Wait.until(() -> fileIsProcessed()).    
            .forNoMoreThan(Duration.of(3, SECONDS))   
    );
```

**表 12.2 等待条件与用法（p327，完整保留）**

| Wait Conditions | Usage | Example |
|---|---|---|
| `isVisible()` | Wait until the element is rendered | `WaitUntil.the(".flight-container", isVisible())` |
| `isNotVisible()`（原注 a） | Wait until the element is not rendered | `WaitUntil.the("#login-button", isNotVisible())` |
| `isEnabled` | Element is enabled | `WaitUntil.the("#search-button", isEnabled())` |
| `isPresent` | Element is present in the DOM | `WaitUntil.the("#search-button", isPresent())` |
| `containsText` | A given element contains the specified text value | `WaitUntil.the(".status-message", containsText("Done"))` |

> 原注 a：**大多数等待条件都有一个 not 版本**（如 `isNotVisible()`、`isNotEnabled()` 等）。

> [!info] Screenplay Actors 与 Interactions 使用了 Command 模式（原书侧栏，p326）
> 在面向对象设计中，**Command 模式**（Erich Gamma 等，《Design Patterns: Elements of Reusable Object-Oriented Software》，Addison-Wesley, 1994）是一种**把"包含执行某动作所需全部信息的对象"传给"能执行该动作的函数或方法"**的设计模式。
> **有点像在餐厅里：服务员记下你点的菜（写在纸上——那个对象），把这张纸传到厨房，厨房据此准备你的餐点。**
> 同样地，**Interaction Object 只包含"actor 应该做什么"的指令，真正执行它们的是 actor。**

##### 12.5.4 Interactions can also interact with REST APIs（p328）

> 到目前为止我们聚焦的是通过 UI 与应用交互。但 **Screenplay Pattern 的一大优点是灵活**：**actor 可以通过 Selenium WebDriver、Webdriver.io、Playwright 或其他技术与浏览器交互**（取决于他们选择使用哪些 interaction 类），**也可以用其他方式与系统交互**。

假设要注册一个新用户，有两种选择：① 打开网站 → 进注册页 → 填详情 → 提交表单；② 使用 **REST API**（p328，原样保留）：

```java
Traveler trevor = new Traveler("trevor@traveler.com","secret");   
actor.attemptsTo(
        Post.to("/users")                            
            .with(request -> request.body(trevor))  
);
```

> **下一章会更详细地讨论与 REST API 的交互（用与不用 Screenplay 两种方式）。**

#### 12.6 Abilities are how actors interact with the system（p328）

> [!abstract] 概念
> 我们看到 actor 可以与被测系统交互以达成目标——为此他们可能需要**用 web 浏览器、调用 API、查询数据库、或与大型机交互**，可能性无穷无尽。**那么这到底是怎么实现的？这就是 abilities（能力）概念的用武之地。**
>
> **Abilities 是使 actor 能够与所有这些不同系统交互的东西**——可以说，**它们赋予我们的 actor 各自的"特殊能力"**。

> [!info] 建议复习原书图表：第 328 页 - 图 12.6
> **核心结论：我们给 actor 赋予 abilities，使其能够与系统交互。** 图中关系：`Actor` —Has→ `Abilities`；`Abilities` —Enables→（actor 的）`Interactions` 与 `Questions`。

在 Serenity BDD 与 Serenity/JS 中，用 **`BrowseTheWeb`** ability 让 actor 具备通过 WebDriver 与浏览器交互的能力（p329，原样保留）：

```java
WebDriver driver = new ChromeDriver();    
Actor sally = Actor.named("Sally");   
sally.can(BrowseTheWeb.with(driver));   
```

类似地，可以让 actor 具备查询 REST 端点的能力（原样保留）：

```java
    sally.can(CallAnApi.at("http:/ /my.api.server:8000"));
```

> [!note] 要点（p329）
> - **每个 actor 可以有自己的浏览器实例**，所以我们要告诉 actor 应该用哪个浏览器。
> - 一旦赋予了 ability，actor 就可以**用这个 ability 执行 interaction 或提出 question**。
> - **`BrowseTheWeb` ability 为每个 actor 分配一个独一无二的 WebDriver 实例**；可以用静态方法 **`BrowseTheWeb.as()`** 访问该实例：
> ```java
>   String currentUrl = BrowseTheWeb.as(actor).getDriver().getCurrentUrl();
> ```
> - **这让 Screenplay 成为一个非常可扩展的模型**：**你可以轻松添加新的 ability，而不必为每一个需要交互的新系统去修改 actor 的实现。**

> [!info] Abilities 是 Adaptor 模式的实现（原书侧栏，p329）
> 如果你熟悉面向对象设计模式，**一个 ability 就是 Adaptor 模式的一个实现**（Erich Gamma 等）。**Adaptor 是一个薄接口，让两个系统能够协同工作，而不必改动任一系统中的代码。** 因此，**ability 是对某个更低层、特定于接口的客户端（web 浏览器驱动、HTTP 客户端、数据库客户端等）的薄包装**。当你需要借助外部系统完成某项任务时，**就调用这个接口与该系统交互**。

#### 12.7 Writing our own interaction classes（p329）

> **actor 拥有 ability 的目的，就是在 interaction 与 question 类中使用它们，从而与被测系统交互并从中获取信息。**
> 大多数 Screenplay 实现通常自带**满足大多数标准场景所需的全部 interaction 类**。
> **Interaction 类很容易编写。** 在 Serenity BDD 中，最简单的做法是使用 **`Interaction.where()`** 方法——它允许我们**用 Java 8 lambda 表达式动态创建一个新的 Interaction 类**。

示例：用 Screenplay interaction 类实现"切换到另一个窗口"（WebDriver 里用 `switchTo()` 方法）（p330，原样保留）：

```java
public class SwitchTo {
    public static Interaction parent() {
        return Interaction.where("{0} switches to the parent frame",
            theActor -> {                                             
                WebDriver driver = BrowseTheWeb.as(theActor).getDriver();  
                driver.switchTo().parentFrame();  
            }
        );
    }
}
```

```java
sally.attemptsTo(SwitchTo.parent());
```

> [!note] 代码解读（p330）
> ① 把 actor **传入一个闭包（closure）以执行底层 UI 动作**；② 用 **`BrowseTheWeb` 类取出该 actor 的浏览器**；③ 用该 actor 的浏览器**切换到父 frame**。

#### 12.8 Questions allow an actor to query the state of the system（p330）

> [!abstract] 概念（p330）
> **断言是任何测试的重要组成部分，而在 Screenplay 中，questions（问题）就是我们写断言的方式。**
> **Actor 可以回答关于系统状态的问题**，这样我们就能**判断该状态是否符合预期**。
> **Question 类利用 actor 的 abilities，从 actor 的视角查询系统状态。** 例如，如果一个 actor 有使用 WebDriver 与 web 应用交互的能力，Question 类就可以**用这个能力报告该 actor 所看到的网页内容**。

> [!info] 建议复习原书图表：第 330 页 - 图 12.7
> **核心结论：Actor 可以利用其 abilities 回答关于系统状态的问题。** 关系：`Questions` —Answers→ `Actor` —About the state of→ `System under test`；`Abilities` —Enables→ `Questions`。

##### 12.8.1 Questions query the state of the system（p331）

> [!info] 建议复习原书图表：第 331 页 - 图 12.8
> **核心结论：读取 Frequent Flyer 应用账户页上的当前积分余额（point balance）与状态等级（status level）。**（原书图 12.8 的图注在抽取文本中误写为 "We give actors abilities that enable them to interact with the system."，与图 12.6 重复——应为关于账户页/积分余额的说明。照此标注。）

与前面看到的 interaction 类一样，**Screenplay question 也由类和对象表示**；而且**Screenplay 库通常自带一系列预定义的 Question 类**供你查询应用状态。

在 Serenity BDD 中，查询 status level 文本值的 question（p331，原样保留）：

```java
   Text.of("[test-dataid='status-level']")   
```

> [!tip] 类型转换方法
> **Question 类带有一系列转换方法，可以把值转换成你需要的类型。** 例如把积分余额取为数值：
> ```java
>    Text.of("[test-dataid='point-balance']").asInteger()   
> ```
> 或者用 `Visibility` question 类**问"积分余额是否可见"**：
> ```java
> Visibility.of("[test-dataid='point-balance']")
> ```

> [!warning] 关键点：question 本身不会做任何事（p331）
> 上面这些都是 Screenplay question 的例子，但**它们自己干不了什么**。**Screenplay 中的一个 Question 类有点像在线投票：如果你不让任何人来回答这些问题，你得不到什么信息。**
> **要拿到真实信息，我们需要请一个 actor 来回答这个问题，用 `answeredBy()` 方法**（p332，原样保留）：

```java
String statusLevel = Text.of("[test-dataid='status-level']")   
                         .answeredBy(sally);   
```

```java
   Integer pointBalance = Text.of("[test-dataid='point-balance']")   
                              .asInteger()         
                              .answeredBy(sally);    
```

```java
   boolean balanceIsVisible = Visibility.of("[test-dataid='point-balance']")
                                        .answeredBy(sally);                           
```

**表 12.3 Serenity BDD 中常用的 Screenplay question 类（p332，完整保留）**

| Question | Usage | Example |
|---|---|---|
| `Attribute` | Find a specific HTML attribute value for a given element | `Attribute.of(".item-details-link").named("href")` |
| `Disabled` | Check whether a given field is disabled | `Disabled.of("#login-button")` |
| `Enabled` | Check whether a given field is enabled | `Enabled.of("#login-button")` |
| `SelectedValue` | The value of the selected element in a dropdown list | `SelectedValue.of("#travel-class")` |
| `Text` | The text value of an element | `Text.of("[test-dataid='name']")` |
| `Value` | The value of a form field (from the "value" CSS attribute) | `Value.of("#firstName")` |
| `Visibility` | Check whether an element is visible on the page | `Visibility.of(".error-message")` |

##### 12.8.2 Domain-specific Question classes make our code more readable（p333）

自己写 Question 类也很容易——**为了对用户界面做更复杂的查询，或者查询被测系统的其他部分**。有时，**你可能仅仅为了更好的可读性而写一个自定义 question 类**。

例如把"读取积分余额并转成整数"封装起来（p333，原样保留）：

```java
public class Account {
    public static Question<Integer> pointBalance() {
        return Text.of(("[test-dataid='point-balance']").asInteger();
    }
}
```

```java
   int pointBalance = Account.pointBalance().answeredBy(sally);            
```

> [!warning] 原文排版错误
> `return Text.of(("[test-dataid='point-balance']").asInteger();` 括号不匹配（多了一个左括号、少一个右括号）。照抄原文并标注。

##### 12.8.3 Actors can use questions to make assertions（p333）

我们还可以**用这些信息做断言、描述我们期望的结果**。

用传统断言库检查 Sally 当前积分余额是 1,000（p333，原样保留）：

```java
sally.attemptsTo(Click.on("#my-account"));     
   int pointBalance = Account.pointBalance().answeredBy(sally);     
   Assert.assertEquals(1000, pointBalance);     
```

或者**用 Screenplay 库的特性让断言更流畅、更可读**——在 Serenity BDD 中用 **`Ensure` 类把断言织入正常的交互流程**（原样保留）：

```java
sally.attemptsTo(
  Click.on("#my-account")      
  Ensure.that(Account.pointBalance()).isEqualTo(1000)    
);
```

> [!note] `Ensure` 类（p334）
> **Serenity BDD 的 `Ensure` 类提供流式接口，用于对 question 或其他值做断言，所以你能用的断言方法取决于你所问的 question 的类型**：如果 question 返回 `String`，就可以做字符串相关断言；如果返回整数，就可以做数值断言。
>
> ```java
> Ensure.that(Account.statusLevel()).isEqualTo(UserLevel.BRONZE)       
> ```
>
> **其他 Screenplay 库也有类似能力**——例如 **Serenity/JS 也有 `Ensure` 类**，只是语法略有不同：
> ```java
> Ensure.that(Account.pointBalance(), equals(1000))      
> ```
>
> **`Ensure` 类是一个很好的例子，说明 Screenplay Pattern 如何帮助我们让代码更可读、更具表现力，并更清晰地阐明我们动作背后的业务意图。**

#### 12.9 Tasks model higher-level business actions（p334）

> [!abstract] 为什么需要 tasks
> 我们已经看到 actor 可以用 interactions 调用被测系统、用 questions 查询其状态。**但只用这些低层构造来表达测试场景，相比直接调用 WebDriver 或 REST client API 并不会有多大改进**；而且**会导致测试冗长**，**更高层的业务特定概念在"actor 点按钮、发 HTTP 请求"的噪音中难以辨认、容易遗漏**。
> 正如我们所见，**Screenplay Pattern 提供了一个叫 tasks 的构造来建模这些更高层的抽象**。本质上，**tasks 表示 actor 为达成某个微目标而需要执行的一系列 interaction**。

> [!info] 建议复习原书图表：第 335 页 - 图 12.9
> **核心结论：Tasks 让我们把 interaction 分组为有意义、可复用的块。** 关系：`Tasks` —Made up of→ `Interactions`；`Actor` —Performs→ `Tasks`。

##### 12.9.1 Simple tasks improve readability（p334）

**有些 task 可以极其简单，只用一个 interaction 就能建模。** 做法是**用 `Task.where()` 方法，提供 task 的描述以及组成该 task 的 interaction 或其他 task**。

例如引入一个"打开应用首页"的 task（复用本章前面的 `Open.url()` interaction）（p334，原样保留）：

```java
  public class Navigate {
    public static Performable toTheHomePage() {
      return Task.where("{0} goes to the login page",                   
                  Open.url("https:/ /www.frequent-flyers.bddinaction.com") 
      );
    }
  }
```

```java
sally.attemptsTo(
  Navigate.toTheHomePage()
);
```

> [!warning] 原文不一致（p334）
> 方法名是 `toTheHomePage()`，但任务描述写的是 `"{0} goes to the login page"`（登录页），URL 用的却是应用首页。照抄原文并标注。

> [!tip] 三个收益（p335）
> 1. **帮助我们引入更高层的抽象、封装可复用的行为片段**——现在**其他每个 actor 也都能导航到首页，而不必记住要打开哪个 URL**。
> 2. **即便是这么小的 task，也能帮我们避免重复 URL、元素选择器等信息**，而是**提供单一的地方来维护和更新这些细节**。
> 3. **每个自定义 task 都有自己的描述**，这有助于**生成信息量远大于"罗列所有 click 和元素选择器"的测试执行报告**。
>
> **但这还不是全部。Tasks 的主要目的不只是提升可读性，而是让我们的代码更可复用、更不脆弱。**

##### 12.9.2 More complex tasks enhance reusability（p335）

**Tasks 真正的威力在于把一串其他 interaction 和 task 组合成可复用的业务功能块。**

在 `Navigate` 类里新增 `toTheLoginPage()` 方法（p336，原样保留）：

```java
  public class Navigate {
    …
    public static final By LOGIN_BUTTON 
      = By.xpath("//button[normalize-space()='Login']");   
        
    public static Performable toTheLoginPage() {
      return Task.where("{0} goes to the login page",
              Navigate.toTheHomePage(),               
              Click.on(LOGIN_BUTTON)     
    );
  }
```

> [!note] 说明（p336）
> - **我们常常用这样的常量来放 locator，以提升可读性**。
> - 该 task 先**用前面定义的 `Navigate.toTheHomePage()` task 打开首页**，然后**在首页上打开登录页**。

把"输入邮箱密码并点击登录"组合成一个可复用 task（p336，原样保留）：

```java
  public class Login {
    public static Performable usingCredentials(String username, 
                                               String password) {
      return Task.where("{0} logs in as " + username,
                Navigate.toTheLoginPage(),
                SendKeys.of(username).into("#email"),
                SendKeys.of(password).into("#password"),
                Click.on("#login-button")
      );
    }
  }
```

```java
tracy.attemptsTo(
  Login.usingCredentials("tracy@traveler.com","secretpassword")
;
```

> [!warning] 原文排版错误
> `tracy.attemptsTo(Login.usingCredentials(...)` 缺少右括号 `);`。照抄原文并标注。

> [!abstract] 复用性是 Screenplay Pattern 的核心（p336）
> 在测试自动化中，我们通常把复用性理解为**页面上交互的 locator 与字段**、或**所执行的底层 interaction** 的复用。
> **但 Screenplay 把复用性的概念推进得更远**：**Screenplay 让你可以轻松定义由其他 task 和 interaction 组成的可复用 task，并用这些 task 既执行测试、又构建出更高层的 task。**

把所有元素组合起来，我们得到**更简洁、更可读、更清晰地反映业务流程与预期结果**的测试代码。完整示例（p337，原样保留）：

```java
  WebDriver driver;
  @Before
  public void openBrowser() {
    driver = new ChromeDriver();   
  }
  @Test
  public void viewAccountBalance() {
    Actor sally = Actor.named("Sally")
                       .whoCan(BrowseTheWeb.with(driver));  
    sally.attemptsTo(
      Login.usingCredentials("sally@flying-high.com","secretpassword"),  
      Navigate.toMyAccount(),      
      Ensure.that(Account.pointBalance(), isEqualTo(1000)),             
      Ensure.that(Account.statusLevel()).isEqualTo(UserLevel.BRONZE).   
    );
    @After
    public void closeBrowser() {
      driver.quit();          
    }
  }
```

> [!warning] 原文排版问题
> 上面示例中 `@After` 方法被嵌在 `@Test` 方法内部（大括号层级错误），且 `Ensure.that(Account.pointBalance(), isEqualTo(1000))` 与 `Ensure.that(...).isEqualTo(...)` 两种风格混用。照抄原文并标注。
>
> 图注要点：① `@Before` 里**打开新浏览器**；② 用 **`whoCan(BrowseTheWeb.with(driver))`** 给 Sally 分配浏览器；③ Sally 登录 → ④ 查看账户详情 → ⑤ 校验期望值；⑥ **在 `@After` 方法中关闭浏览器，以确保即使测试失败也会执行**。

#### 12.10 Screenplay and Cucumber（p337）

> [!question] 衔接问题
> 前面的代码里我们**知道 actor 是谁**——我们**在测试代码里直接给 actor 起名字**：
> ```java
>     Actor tracy = Actor.named("Tracy");
> ```
> **但在 Cucumber 场景中，actor 的名字通常是在场景文本里宣布的，而不是在测试代码里。** 那怎么办？

示例场景（p337–338，原样保留）：假设我们对场景使用**预定义用户**——**在每次测试运行开始时就把他们建好**。例如 **Stan 是一个有 0 积分的 Standard 常旅客会员**。

```gherkin
Scenario: Stan checks his balance
  Stan is a standard frequent flyer member with 0 points
  Given Stan has logged into his account
  When he views his account details
  Then his account status should be:
    | Point Balance | Status Level |
    | 0             | STANDARD     |
```

> [!note] 挑战（p338）
> 在这个场景里 **Stan 是我们的 actor**，但在其他场景里我们可能用 **Silvia（Silver 会员）**或 **Bryony（Bronze 会员）**。换言之，**actor 的名字需要成为一个我们传给场景的变量**。
> **由于 actor 的名字会变，我们需要在设置 actor 之前把名字传给 step definition 方法。**

##### 12.10.1 Actors and casts（p338）

最简单的做法：传入 actor 名字，用前面见过的 `Actor.named()` 方法创建新 actor（原样保留）：

```java
  @Given("{} has logged into his/her account")
  public void memberHasLoggedIntoTheirAccount(String actorName) {
    Actor actor = Actor.named(actorName);
    actor.can(BrowseTheWeb.with(driver);
    …
  }
```

> [!warning] 问题与对策（p338）
> 但与自包含的 Screenplay 测试用例不同，**这个 actor 需要在其他 step definition 方法（可能在其他类里）中被使用，所以我们得在这些步骤之间跟踪这个 actor**。
>
> 幸运的是，**Screenplay 库提供了让这件事变简单的机制：Cast（演员阵容）**。**Cast 让我们管理参与 Screenplay 场景的各个 actor**——我们可以**定义他们的 abilities 并按名字引用他们**，这样**就不必在步骤之间自己跟踪 `Actor` 对象**。
>
> 我们可以在场景开始前用 **`OnStage.setTheStage()`** 方法设置 Cast；也可以用特殊的 **`OnlineCast`** 类，得到**一个 actor 的 Cast，其中每个 actor 都配备了自己的 WebDriver 实例**，从而可以使用本章前面看到的 WebDriver interaction 类（p338，原样保留）：

```java
    @Before                         
    public void setTheStage() {
      OnStage.setTheStage(new OnlineCast());   
    }
```

> [!warning] 原文排版错误
> `actor.can(BrowseTheWeb.with(driver);` 缺少一个右括号。照抄原文并标注。

##### 12.10.2 The Screenplay stage（p338）

舞台搭好之后，**可以随时用 `OnStage.theActorCalled()` 方法召唤一个 actor**（原样保留）：

```java
  @Given("{} has logged into his/her account")
  public void memberHasLoggedIntoTheirAccount(String actorName) {
    Actor actor = OnStage.theActorCalled(actorName);
    actor.attemptsTo(…);
  }
```

场景的第二步是 "When he views his account details"——**这里没有显式点名 actor，只用了代词**。

> [!tip] 代词处理（p338–339）
> **像 Serenity BDD 和 Serenity/JS 这样的库会识别常见代词**，所以下面的 step definition 代码**会假定 "he" 指的是 Stan——本场景中最后一个被提及的 actor**（原样保留）：
>
> ```java
> @When("{} views his/her account details")
> public void viewsAccountSummary(String actorName) {
>   OnStage.theActorCalled(actorName).attemptsTo(Navigate.toMyAccount());
> }
> ```
>
> **在某些情况下我们需要间接引用 actor，而步骤里根本没提到 actor 的名字**——此时可以用 **`OnStage.theActorInTheSpotlight()`** 方法，它会**取回当前场景中最后一个活跃的 actor**。

##### 12.10.3 Defining a custom parameter type for actors（p339）

**为 actor 定义自定义参数类型**，可以让 Screenplay step definition 代码**更简洁、更具表现力**（原样保留）：

```java
@ParameterType(".*")
public Actor actor(String actorName) {
    return OnStage.theActorCalled(actorName);
}
```

于是 **actor 可以在 Cucumber 场景里按名字（或代词）被引用，并自动转换成 step definition 代码里的 `Actor` 参数**（原样保留）：

```java
@Given("{actor} has logged into his/her account")
public void memberHasLoggedIn(Actor actor, String actorName) {   
  actor.attemptsTo(…);       
}
```

> [!info] 图注要点（p339）
> - **actor 现在作为参数被传入 step definition**；
> - 因此 **actor 可以直接在 step definition 代码里使用**。

##### 12.10.4 Defining persona in enum values（p339）

有时我们需要知道场景中 actor 的更多细节——例如前面场景里需要知道 **Stan 的名字、邮箱地址和密码**才能让他登录；如果其他场景用别的 actor，也需要知道他们的详情。

做法很多，**一种非常简单的做法是定义一个枚举，包含各 actor 的名字及其凭据**（p339–340，原样保留）：

```java
public enum FrequentFlyer {
    Stan("stan@flyinghigh.com", "secret"),
    Bryony("bryony@flyinghigh.com", "secret"),
    Silvia("silvia@flyinghigh.com", "secret");
    public final String email;
    public final String password;
    FrequentFlyer(String email, String password) {
        this.email = email;
        this.password = password;
    }
}
```

```java
@Given("{} has logged into his/her account")
public void memberHasLoggedIntoTheirAccount(FrequentFlyer member) {
    theActorCalled(member.name()).attemptsTo(
            Login.usingCredentials(member.email, member.password)
    );
}
```

##### 12.10.5 Screenplay assertions in Cucumber（p340）

**在 Cucumber 里做 Screenplay 断言与在自包含场景中做断言没什么不同**，唯一区别是**期望结果通常来自场景文本**。

场景最后一步：

```gherkin
Then his account status should be:
  | Point Balance | Status Level |
  | 0             | STANDARD     |
```

与前面几章见过的其他 Cucumber 自动化风格一样，**可以定义一个 `@DataTableType` 方法把表格数据转换成更方便的领域对象**（p340，原样保留）：

```java
@DataTableType
public AccountStatus accountStatus(Map<String, String> statusValues) {
    Integer points = Integer.parseInt(statusValues.get("Point Balance"));
    UserLevel level =  UserLevel.valueOf(statusValues.get("Status Level"));
    return new AccountStatus(level, points);
}
```

此时需要**用 `OnStage.theActorInTheSpotlight()` 方法取回 actor**（因为他在场景里没有被直接提到）。最终的 step definition（p340，原样保留）：

```java
@Then("his/her account status should contain:")
public void accountStatusShouldContain(AccountStatus expected) {
  OnStage.theActorInTheSpotlight().attemptsTo(
      Ensure.that(MyAccount.statusLevel())
            .isEqualTo(expected.userLevel()),               
      Ensure.that(MyAccount.pointBalance())
            .isEqualTo(expected.pointBalance())
    );
}
```

> [!note] 结论（p340–341）
> **用 Screenplay Pattern 编写 Cucumber step definition，与编写自包含的 Screenplay 场景差别不大。真正的区别只有：使用 Cast 与 OnStage 类来搭建和管理场景中的 actor。**

#### 第 12 章 Summary（p341）

- 可以用 **Screenplay Pattern** 编写**更可复用、更具表现力**的测试代码。Screenplay 是一种**以 actor 为中心**的方法：**actor 通过 tasks 与 interactions 与被测系统交互，并通过 questions 查询系统状态**。
- **Actors 建模我们的应用用户。**
- **Actors 拥有 abilities**，这让他们**能以不同方式与系统交互**（例如打开浏览器、调用 API）。
- **Actors 用这些 abilities 执行与应用的 interactions。** Interactions 让我们**把 actor 行为描述并建模成可复用对象的形式**。
- **Actors 可以提问（questions）以查询系统状态。** 我们**用 questions 做断言**，判断应用行为是否符合预期。
- 我们可以**把 interactions 和 tasks 组合成更高层的 tasks**，从而**在需要时以更高抽象层次来思考测试代码，同时在必要时仍能查看与系统的详细交互**。
- **Screenplay 也能很好地集成进 Cucumber：actor 通过 Cast 对象动态提供，并通过 OnStage 类在各场景步骤之间管理。**
- **下一章**：探索这些原则（以及 BDD 的一般概念）**如何应用于 API 与 web services 的世界**。

### 第 13 章 BDD and executable specifications for microservices and APIs（p342）

> [!abstract] 第 13 章主线
> 到目前为止我们聚焦的是**驱动用户界面**的自动化。但正如第 10 章讨论的，**UI 测试不该是你自动化验收测试工具箱里的唯一工具**——重要的是知道**何时该用、何时该另寻策略**。本章讲**不涉及 UI 的验收测试自动化方式**。
>
> 本章覆盖（原书 "This chapter covers"）：
> - API and Microservice-based architectures and how to test them
> - The difference between broader user journey requirements and more specific business rule requirements, and how user journey requirements can often be automated using API interactions
> - Using RESTAssured to interact with REST APIs
> - Using JSONPath to query the responses returned by REST API calls

**Web 测试的价值（p343）**：擅长模拟用户在系统中的旅程、说明与应用的交互、记录应用的关键特性；**干系人容易与之产生共鸣**（**高度可视化、直观、贴近用户体验**）；可用于**演示新特性**（**提升对测试的信心**的好办法）；而且**是有效测试直接实现在 UI 内的业务逻辑的唯一方式**。

> [!warning] 但 Web 测试的代价（p343）
> - **端到端 web 测试的执行速度明显慢于不涉及 UI 的测试**：**与浏览器交互在执行时间与系统资源上都带来显著开销**。
> - **依赖真实浏览器的 web 测试更容易受到难以控制的技术或环境相关问题影响**：例如**测试机上装了错误版本的浏览器**、**站点响应慢**、**浏览器崩溃**。
> - **因与应用逻辑无关的原因而失败的测试，浪费开发时间与资源，并会降低团队对测试套件的信心。**

> [!note] 四条结论（p343）
> 1. **大多数应用需要 UI 自动化测试与非 UI 组件自动化测试的明智组合。**
> 2. **非 UI 测试可以在应用的不同层次上工作**，包括**直接检验应用代码中实现的业务规则**的测试，以及**与远程服务打交道**的测试。
> 3. **非 UI 测试也可用于验证非功能需求**，例如**性能**。
> 4. **实现非 UI 验收测试（以及相应的应用代码）本身，也是发现"你的应用需要哪些组件"、并设计出干净有效的内部 API 的绝佳方式。**

> 另外，理解 **BDD 场景在微服务架构中的角色**也很重要——**微服务是大型应用越来越流行的做法，而这些架构的构建方式会极大地影响我们如何定义和测试运行于其上的特性**。

#### 13.1 APIs and how to test them（p343）

> [!note] 定义（p343）
> **API 是 Application Programming Interface 的缩写**；**API 描述一个应用如何以编程方式与另一个应用交互**。换言之，**API 定义了你可以如何写代码来与某个底层应用或服务交互**——它描述**你可以执行的动作、你可以提出的查询、以及你可以向应用发送和从应用接收的数据结构**。
> 你可能遇到的常见 API 架构包括 **SOA（service-oriented architectures）与微服务**（原书脚注 1 推荐：**José Peralta《Microservice APIs》(Manning, 2022)** 与 **Chris Richardson《Microservice Patterns》(Manning, 2018)**）。

> [!tip] 权衡（p344）
> **用 API 测试应用比通过 UI 测试更技术性、也要求对应用架构有更深的理解，但它带来了比仅用 UI 更快、更健壮、更全面的测试可能性。**

#### 13.2 Defining a feature using a web UI and a microservice（p344）

场景：旅客注册为常旅客时，会打开 Flying High 网站并导航到注册页（也可能点击市场部邮件里的链接）。两种情况都会**进入注册页填写详情**。填完之后，**他们会收到一封邮件，里面有一个链接，点击即可确认邮箱地址**；这会**激活他们的账户，让他们可以登录并访问账户详情**。

> [!info] 建议复习原书图表：第 344 页 - 图 13.1
> **核心结论：Frequent Flyer membership service 提供一个 REST API，允许常旅客查看积分历史，并在首次注册时确认邮箱地址。** 链路：`Franny the frequent flyer` → `Register` → `Rest API` → `Membership service` → `Members database`；`Email confirmation` → `Confirms email address with single-use token`。

##### 13.2.1 Understanding the requirements（p344）

开发团队在开工前与市场部的 **Marcus** 一起过一遍这个需求。经过一次简短的 **Example Mapping** 会议，团队得出一组业务规则与示例（图 13.2），发现以下细节：

| # | 细节 |
|---|---|
| 1 | **该特性的主要目标**是让旅客能在 Flying High 网站上注册为常旅客 |
| 2 | 新常旅客需要提供**姓名、地址、邮箱** |
| 3 | 如果某邮箱已有账户，应**向用户提供重置密码的选项** |
| 4 | **拥有有效邮箱特别重要**（Marcus 想给会员发促销与营销材料），所以**新常旅客必须先验证邮箱，账户才能被激活** |
| 5 | **合规与法务要求**新常旅客在加入前**同意条款与条件** |
| 6 | 验证邮件可能丢失或被忽略，所以**若邮箱在一定时间后仍未验证，应自动发出跟进邮件** |
| 7 | 会员注册时应**收到一封欢迎邮件**；**邮件的内容与时序由市场部用专门软件管理** |

> [!info] 建议复习原书图表：第 345 页 - 图 13.2
> **核心结论：注册特性的 Example Map。** User Story：**"Register for a Frequent Flyer account / In order to benefit from its many privileges / As a regular traveler / I want to enroll in the Frequent Flyer program"**。
> **业务规则（Business rules）**：Travelers can register as Frequent Flyer members / Travelers must confirm their email before their account is created / Travelers must approve the T&C before joining / New members should receive a welcome email message。
> **示例（Examples）**：Tracy 注册为新常旅客；Tracy 没提供足够信息（→ 必须提供 name、password、address、email）；确认邮件丢失或被遗忘（→ 跟进邮件）；Lucy the law student 想在注册前审阅 T&C；该邮箱已有账户（→ 建议重置密码）；提供的邮箱不正确；Tracy 忘了同意 T&C。

##### 13.2.2 From requirements to executable specifications（p346）

> [!question] 关键观察
> 前面讨论的需求是**三类的混合**：① **高层用户旅程**（如"旅客可以注册为新会员"）；② **更细粒度的需求**（如"旅客必须在加入前同意条款与条件"、"旅客必须提供有效邮箱地址"）；③ **涉及团队范围之外系统的需求**（如"新会员加入时应收到欢迎邮件"）。

**EXECUTABLE SPECIFICATIONS THAT GIVE US THE BIG PICTURE（给出大图景的可执行规格说明）**（p346）

> **在深入细节之前，先用几个简洁易读的场景把关键业务结果记下来，总是一个好主意。** 这有助于**更清楚地记录特性的意图，并把注意力保持在真正重要的业务结果上。**

图 13.2 的第一个例子就是典型（原样保留）：

```gherkin
Rule: Travelers can register as new members on the Flying High website
  Example: Tracy registers as a new Frequent Flyer
    Given Tracy does not have a Frequent Flyer account
    When she registers for a new Frequent Flyer account with valid details
    And she confirms her email address
    Then she should have a new Standard tier account with 0 points
```

> [!note] 要点（p346）
> - 这类场景**给出整体用户旅程的概览**，以及**用户需要与之交互的 UI 各部分**。它们可以**针对已部署、正在运行的应用来测试**（但理想情况下开发人员也应能在本地运行它们）。
> - 这个场景**可以用基于 UI 的场景来演示**（如前面几章那样）。**但仔细观察会发现：这些步骤没有一个需要与 UI 交互**——我们可以**直接与 membership service 交互**来注册新账户、**用服务器提供的链接确认邮箱**、以及**检查新账户的存在与状态**。
> - 换言之，**对于这类业务旅程场景，我们可以选择自动化 UI 交互，也可以选择执行一串 API 交互**——**尤其是当我们已有其他场景更详细地探索 UI 时**。本章后面会看到如何不用 UI 测试来自动化这样的场景。

**EXECUTABLE SPECIFICATIONS THAT EXPLORE THE USER JOURNEY（探索用户旅程的可执行规格说明）**（p347）

有了大图景场景后，可以更详细地探索用户旅程。例如第二条规则（"旅客必须在账户被创建前确认邮箱"）把"注册并验证邮箱"的过程拆解开（本章源码见 `http://mng.bz/710m`，原样保留）：

```gherkin
Rule: Travelers must confirm their email before their account is created
  
  Example: Tracy's account is initially pending activated
    Given Tracy does not have a Frequent Flyer account
    When Tracy registers for a new Frequent Flyer account
    Then she should be sent an email with an email validation link
    And her account should be pending activation
  Example: Tracy cannot access her account before having activated her 
➥ email
    Given Tracy has registered for a new Frequent Flyer account
    But she has not yet confirmed her email
    When she attempts to access her Frequent Flyer account details
    Then she should be invited to first confirm her email address
  Example: Tracy confirms her email
    Given Tracy has registered for a new Frequent Flyer account
    When she confirms her email address
    Then her account should be activated
```

> [!tip] 有意的省略（p347）
> **注意第三个场景里我们没有加"And she should be able to log in"这类子句来展示确认邮箱的效果。** 虽然可以加，但**并非必要**（我们已经在前面的 "Tracy registers as a new Frequent Flyer" 场景中演示过用户确认邮箱后可以登录），**而且多加这一步会让场景更慢、也可能更不稳定**。

更细的场景（负面例子："the one where the provided email is correct"）：表面上是简单的字段格式检查，但 **Marcus 非常看重为营销活动获取高质量销售线索**，所以**除了基本语法检查，他还要求邮箱来自有效域名、且不是一次性（disposable）邮箱地址**。

```gherkin
A granular business rule implemented at the API level
Rule: Travelers mush provide a valid email address
  Scenario Outline: Emails must be correctly formed and non-disposable
    Given Tracy does not have a Frequent Flyer account
    When she registers with an email of <email>
    Then the email address should be <Accepted/Rejected> with the message 
"<Reason>"
    Examples: Correctly-formed emails should be accepted
      | email                  | Accepted/Rejected | Reason |
      | sarah@example.org      | Accepted          |        |
      | sarah-jane@example.org | Accepted          |        |
    Examples: Invalid emails should be rejected
      | email                       | Accepted/Rejected | Reason                 |
      | example.com                 | Rejected          | email must be an email |
      | #@%^%#$@#$@#.com            | Rejected          | email must be an email |
      | email@example..com          | Rejected          | email must be an email |
      | email@inexistant-domain.com | Rejected          | Invalid email address  |
```

> [!warning] 原文拼写错误
> `Rule: Travelers mush provide a valid email address` 中的 `mush` 应为 `must`。照抄原文并标注。
>
> [!note] 要点
> 用户会在注册页上看到 Reason 列里的错误消息（与其他字段校验错误一样）。**但真正的邮箱校验是在服务器端完成的，所以这个场景可以通过 API 调用实现，不需要涉及用户界面。**

**EXECUTABLE SPECIFICATIONS THAT FOCUS ON UI BEHAVIOR（聚焦 UI 行为的可执行规格说明）**（p348）

其他场景可以在更隔离的上下文中测试。例如第二个例子里的大多数字段校验规则**可以用 UI 组件测试隔离地测试**（原样保留）：

```gherkin
Rule: New members need to complete all the mandatory fields and approve the 
➥ terms & conditions
  Scenario: Candy fails to enter to enter a mandatory field
    Given Candy does not have a Frequent Flyer account
    When Candy wants to register a new Frequent Flyer account
    Then the following information should be mandatory to register:
      | email     |
      | password  |
      | firstName |
      | lastName  |
      | address   |
      | country   |
```

```gherkin
Example: Tracy forgets to agree to the Terms and Conditions
    Given Tracy does not have a Frequent Flyer account
    When Tracy tries to register without approving the terms and conditions
    Then she should be told "Please confirm the terms and conditions to 
➥ continue"
```

> [!warning] 原文排版错误
> `Scenario: Candy fails to enter to enter a mandatory field` 中 "enter to enter" 重复。照抄原文并标注。

**混合型场景（UI 交互 + API 服务准备数据/校验结果）**（p348）：当用户用已存在的邮箱注册时，应被给予重置密码的选项。核心业务需求是**避免重复账户**（原样保留）：

```gherkin
Rule: Duplicate accounts with the same email address are not allowed
  Example: Someone tries to register with an email that is already used
  Trevor is an existing Frequent Flyer member.
  His wife Candy does not have a Frequent Flyer account
    Given Harry Smith has registered as thesmiths@example.org
    When Candy tries to register with the same email
    Then she should be informed that this email address is already in use
    And she should be presented with the option to reset her password
```

> [!note] 分析（p349）
> 这是**同时涉及 API 与 UI 交互的好例子**：
> - **第一步**（Harry 已注册）**通常通过 API 调用实现**——我们已经演示过用户如何与注册页交互来注册，**在这里重复那些交互没什么价值**；
> - **后面的步骤**展示 Candy 试图输入同一邮箱但无法注册、反而被给予重置密码选项——**这是非常聚焦于 UI 的流程**（Candy 填写注册表单、被重定向到相应的密码重置页）。
>
> 另注：叙述部分提到 "Trevor is an existing Frequent Flyer member" 与 "His wife Candy"，但 Given 步骤里写的是 **Harry Smith** ——**原文前后不一致**，照抄并标注。

**EXECUTABLE SPECIFICATIONS THAT ILLUSTRATE HOW SYSTEMS INTERACT（说明系统之间如何交互的可执行规格说明）**（p349）

其他场景可能需要**与外部服务交互**。例如图 13.2 的第二条业务规则讨论"新常旅客必须在账户激活前验证邮箱"：

```gherkin
Rule: Travelers must confirm their email before their account is created
  Example: Tracy's account is initially pending activated
    Given Tracy does not have a Frequent Flyer account
    When Tracy registers for a new Frequent Flyer account
    Then she should be sent an email with an email validation link
    And her account should be pending activation
    Example: Tracy cannot access her account before having activated her 
➥ email
      Given Tracy has registered for a new Frequent Flyer account
      And she has not yet confirmed her email
      Then she should be invited to confirm her email address when she 
➥ attempts to login
  Example: Tracy confirms her email
    Given Tracy has registered for a new Frequent Flyer account
    When she confirms her email address
    Then her account should be activated
```

> [!tip] 效率考量（p350）
> **让 Tracy 通过 UI 注册来跑这些场景会又慢又浪费**（我们已经在别处演示过那个用户旅程）。**更高效的做法是：对这两个场景，直接通过 API 调用注册 Tracy 的账户。**
>
> 再假设**邮件由我们团队范围之外的独立服务发送**：**真的去检查 Tracy 的收件箱有没有收到确认邮件是低效的**，尤其当邮件服务不在我们工作范围内、或完全是由另一家公司开发的外部系统时。**相反，我们只需确保正确的消息被发给了邮件服务**（下一节会看到具体做法）。

#### 13.3 Automating acceptance tests for microservices（p350）

> [!abstract] 核心原则
> 正如我们所见，**即便一个简单的特性也会引出一系列需求与验收标准**，而**其中很多验收标准可以在几乎或完全不引用 UI 的情况下被自动化和验证**。
>
> **自动化场景时，我们希望逐个案例地、以最有效的方式来做**：有些场景可能需要 UI 交互，有些可能完全通过 API 调用完成，还有一些可能需要 UI 与 API 调用的组合——**这都没问题**。
> **这一阶段的焦点不是测试应用的某个特定层次，而是用业务术语说明应用应该做什么。** 一旦我们理解了应用应该做什么、以及哪些行为示例能让我们确信特性按预期工作，**我们再考虑如何演示这些示例**。

> [!note] "API 测试" vs "用 API 测试"（原书侧栏，p350）——**重要概念**
> **传统的测试自动化思维鼓励我们按应用层次思考**：端到端测试、UI 测试、API 测试、集成测试、单元测试等等，**每一层所用的测试库与技术之间有清晰的分隔**。
>
> **但在编写与自动化可执行规格说明时，我们的思维方式需要有所不同**：**目标是说明并自动化一个业务用例或业务规则的示例，而不是去检验应用的某个特定层次（如 UI 或某个 API）。**
>
> 换言之，**虽然我们的自动化测试会与系统的各种接口（包括 UI 与 API 组件）交互，但它们的目的不是测试这些接口本身**；**它们的目标是确保我们的系统支持某个给定的业务场景、且业务规则成立。与接口交互只是达成目的的手段，而非目的本身。**

#### 13.4 The microservice architecture under test（p351）

本节演示**如何只用 API 交互**来自动化前面看到的场景。

> [!info] 建议复习原书图表：第 351 页 - 图 13.3
> **核心结论：Frequent Flyer membership 架构。** 完整链路：
> 1. 新常旅客在注册页注册（1）；
> 2. 向 Frequent Flyer 端点发送 **POST 请求**，带上新会员详情（2）；
> 3. Frequent Flyer 服务在 membership 数据库里新增一个**待激活（pending）**的常旅客账户（3），并向 **token service** 请求一个**一次性令牌（single-use token）**（4）；
> 4. 该令牌用于构造发给新会员的**邮箱确认消息**。这发生在**独立的服务——email service** 里，由**另一个团队**维护；
> 5. 应用采用**基于事件的架构**来协调和发送这些邮件：**Frequent Flyer 服务向消息代理（message broker）上的专用频道发布 `NewFrequentFlyerEvent` 事件**（5）；**关心该事件的其他服务（如 email service）可以订阅这些事件**；
> 6. 于是每当有新常旅客注册，email service 就会准备并发送一封**带含一次性令牌链接**的确认邮件到相应地址（6）；
> 7. 新会员收到确认邮件后点击链接确认邮箱（7），这会**向 email confirmation 端点发送 POST 请求**（8），**把会员账户状态更新为 active**。
>
> 图中涉及的端点：**`POST /api/frequent-flyer`**、**`POST /api/frequent-flyer/email-confirmation`**、**`GET /api/tokens/frequent-flyer/{id}`**、**`GET /api/frequent-flyer`**、**`GET /api/user/authenticate`**；涉及的服务：**Email service**、**Authentication service**、**Token service**、**Membership service**、**Members database**、**Membership registration events**、**API gateway**、**Message broker**；涉及的页面：**Frequent Flyer registration page**、**Email confirmation page**、**Frequent Flyer login page**。

> [!note] 后续（p352）
> Tracy 现在可以通过登录页登录账户——**登录页使用 authentication service 端点校验她的邮箱与密码**（10），然后**用 membership service 提供账户概览**（11）。
> 本章测试套件的完整源码见 GitHub 示例代码仓库的 `chapter-13/api-acceptance-tests` 目录：`https://github.com/bdd-in-action/second-edition.git`。

要自动化的第一个场景（原样保留）：

```gherkin
  Example: Tracy registers as a new Frequent Flyer
    Given Tracy does not have a Frequent Flyer account
    When she registers for a new Frequent Flyer account
    And she confirms her email address
    Then she should have a new Standard tier account with 0 points
```

##### 13.4.1 Preparing the test data（p352）

第一步：准备准常旅客会员 Tracy。简单做法是**把 Tracy 的详情存在 HOCON 文件里**（原样保留）：

```hocon
Tracy: {
  email: "tracy@example.org"
  password: "trac1"
  firstName: "Tracy"
  lastName: "Traveler"
  address: "10 Pinnack Street, Reading"
  country: "United Kingdom"
  title:"Mrs"
}
```

在 Java 代码里用 **Java Record** 表示（原样保留）：

```java
public record TravelerRegistration(String firstName, 
                                    String lastName,
                                    String title, 
                                    String email, 
                                    String password,
                                    String address, 
                                    String country) {}
```

假设详情存在 `travelers.conf` 文件里，用 **TypeSafe Config 库**（`https://github.com/lightbend/config`）加载（p352–353，原样保留）：

```java
public class TravelerRegistrationConfig {
    public static TravelerRegistration forTravelerNamed(String name) {
        Config travelerDetails
            = ConfigFactory.load("travelers").getConfig(name);
        return new TravelerRegistration(
                travelerDetails.getString("firstName"),
                travelerDetails.getString("lastName"),
                travelerDetails.getString("title"),
                travelerDetails.getString("email"),
                travelerDetails.getString("password"),
                travelerDetails.getString("address"),
                travelerDetails.getString("country")
        );
    }
}
```

于是第一个 step definition 就是**捕获旅客名字并从配置文件加载对应注册详情**（p353，原样保留）：

```java
TravelerRegistration newMember;
@Given("{} does not have a Frequent Flyer account")
public void has_no_frequent_flyer_account(String name) {
    newMember = travelerRegistrationConfig.forTravelerNamed(name);
}
```

> [!info] 建议复习原书图表：第 353 页 - 图 13.4
> **核心结论：注册一个常旅客会员。** 链路：`Tracy, traveler` → `Register`（Frequent Flyer registration page）→ `POST /api/frequent-flyer`（经 API gateway）→ `Membership service` → `Members database`；同时发布 `NewFrequentFlyerEvent` → `Membership registration events` → `Message broker`。
> 请求体（JSON）：`firstName: "Tracy"`、`lastName: "Traveler"`、`title: "Ms"`、`email: "tracy@example.org"`、`password: "secret"`、`address: "Transitville"`、`country: "USA"`。
> 响应体（JSON）：`isActivated: false`、`tier: "STANDARD"`、`statusPoints: 0`、`firstName`、`lastName`、`title: "Mrs"`、`email`、`address: "10 Pinnack Street, Reading"`、`country: "United Kingdon"`、以及 **`frequentFlyerNumber : 1000018`**。
>
> [!warning] 原文数据不一致
> 请求体里 title 是 `Ms`、address 是 `Transitville`、country 是 `USA`，而响应体里 title 是 `Mrs`、address 是 `10 Pinnack Street, Reading`、country 拼作 `"United Kingdon"`（少一个 m）。照抄原文并标注。

##### 13.4.2 Performing a POST query: Registering a Frequent Flyer member（p353）

第二步首次与 Membership API 的端点交互：**需要向 `api/frequent-flyer` URL 发送 POST 查询，并取回服务返回的常旅客编号**（后续步骤要用）。**在幕后，这会在 membership 数据库里记录一个新的常旅客账户，并向消息代理发布 `NewFrequentFlyerEvent`。**

> [!tip] 分层原则（p353）
> **在 step definition 方法里直接与应用各层（UI 或 API）交互不是好做法。** 这正是前几章我们**用 action classes 与 Screenplay tasks 为 step definition 代码创建更可读、更可复用的抽象层**的原因。**对 API 层也可以做同样的事。**

设想一个专门的类 **`MembershipAPI`**，包含与 Frequent Flyer membership API 各端点交互的方法（p353–354，原样保留）：

```java
MembershipAPI membershipAPI = new MembershipAPI();        
@When("he/she registers for a new Frequent Flyer account")
public void registers_for_a_new_frequent_flyer_account() {
    newFrequentFlyerNumber = membershipAPI.register(newMember);    
}
```

> `register()` 方法执行真正的 API 交互：更精确地说，**执行 POST 请求并从响应中提取常旅客编号**。

**执行 POST 请求可以用任何你喜欢的 REST client 库**，但**在写测试自动化代码时，Rest Assured（`https://rest-assured.io/`）是一个非常好的选择**——**它提供了可读的 DSL，既能与 REST API 交互，又能从响应中提取数据并对响应做断言**。

> 默认测试应用跑在 **3000 端口**，所以本地运行时 API 端点在 `http://localhost:3000/api`（原书脚注 2：**真实应用与 GitHub 示例项目里这个地址是可配置的**，以便与不同环境交互；本章代码示例为简洁起见不展示）。

Rest Assured 提交 POST 请求的代码（p354，原样保留）：

```java
Response response = RestAssured.given()           
        .contentType(ContentType.JSON)            
        .body(newMember)                    
        .post("http:/ /localhost:3000/api/frequent-flyer");    
```

可以在测试用例开头指定 **`RestAssured.baseURI`** 属性来简化（原样保留）：

```java
RestAssured.baseURI = "http:/ /localhost:3000/api";        
Response response = RestAssured.given()
        .contentType(ContentType.JSON)
        .body(newMember)
        .post("/frequent-flyer");
```

> [!note] 代码解读（p354）
> - **所有 Rest Assured 查询都从对 `RestAssured` 类的静态调用开始**；
> - 需要**指定要 POST 的数据格式**（`ContentType.JSON`）；
> - **RestAssured 会自动把我们的 Java record 转换成 JSON 格式**；
> - **`post()` 方法提交 POST 查询并返回一个 `Response` 对象**，其中包含返回的数据与状态码；
> - `RestAssured.baseURI` **定义了该测试中所有 RestAssured 查询使用的 base URL**。

若想在多个类似 API client 之间复用配置逻辑，可以建一个基类，**从 `serenity.conf` 配置文件读取 base URL**（p355，原样保留）：

```java
public class ConfigurableAPIClient {
    public ConfigurableAPIClient() {
        RestAssured.baseURI = Serenity.environmentVariables()       
                                      .getProperty("base.url",         
                                           "http:/ /localhost:3000/api");  
    }
}
```

`serenity.conf` 使用简单的 **HOCON 格式**，通常包含项目配置细节（如 web 测试用的 driver 及其他报告选项）。本项目里它只包含 `base.url` 属性（原样保留）：

```hocon
base.url = "http:/ /localhost:3000/api"
```

> [!info] 原书脚注 3
> **在 Serenity BDD 项目中，测试配置数据存放在 `serenity.conf` 文件里，你可以在 `src/test/resources` 目录中找到它。**

创建新常旅客账户时，端点会返回完整的 JSON 结构（p355，原样保留）：

```json
{
    "isActivated": false,
    "tier": "STANDARD",
    "statusPoints": 0,
    "firstName": "Tracy",
    "lastName": "Traveler",
    "title": "Mrs",
    "email": "tracy@example.org",
    "address": "10 Pinnack Street, Reading",
    "country": "United Kingdom",
    "frequentFlyerNumber": 1000036
}
```

> [!tip] 只取需要的字段（p355）
> 本例中我们只需要 **frequent flyer number**。请记住：**我们是通过 API 测试功能，而不是在测试 API 本身**（那会有别的测试），所以**更有意义的做法是只从响应中提取 `frequentFlyerNumber` 字段**。**把自己限制在单个字段上，可以减少我们对 JSON 响应结构的依赖**——例如**如果结构里新增了另一个字段，我们的测试不会失败**。

在 RestAssured 中，我们用 **JSONPath** 从 JSON 响应中提取数据。**JSONPath 类似于 XPath，但用于 JSON 文档**；**它允许用复杂的查询从复杂 JSON 结构中取回单个值或值的集合**。

本例中 `frequentFlyerNumber` 属性在 JSON 结构的**顶层**，所以可以按名字取（p356，原样保留）：

```java
response.jsonPath().getString("frequentFlyerNumber")
```

完整的 `MembershipAPI` 类（p356，原样保留）：

```java
public class MembershipAPI extends ConfigurableAPIClient {
  public String register(TravelerRegistration newMember) {
      RestAssured.baseURI = "http:/ /localhost:3000/api";
      Response response = RestAssured.given()           
            .contentType(ContentType.JSON)
            .body(newMember)
            .post("/frequent-flyer");
      return response.jsonPath().getString("frequentFlyerNumber");    
  }
}
```

> [!note] 不一致提示
> 这里的 `MembershipAPI` 继承 `ConfigurableAPIClient`，但方法内又硬编码了 `RestAssured.baseURI`（与基类的可配置逻辑重复）。照抄原文并标注。

##### 13.4.3 Querying JSON responses with JSONPath（p356）

假设某个 API 调用返回部分常旅客账户详情**以及其历史航班列表**（Listing 13.1，p356–357，原样保留）：

```json
{
  "frequentFlyerNumber": 1000036,
  "firstName": "Tracy",
  "lastName": "Traveler",
  "email": "tracy@example.org",
  "flightHistory": [
    {
      "from": "London",
      "to": " Paris",
      "date": "2021-12-15"
    },
    {
      "from": "Paris",
      "to": " London",
      "date": "2021-12-21"
    }
  ],
  "passport": {
    "number": "12345678",
    "country": "United Kingdom"
  }
}
```

**READING TOP-LEVEL FIELD VALUES（读取顶层字段值）**

顶层字段值**可以直接按名字引用**：

```java
String lastName = response.jsonPath().getString("lastName");
```

也可以**把值转换成其他类型**（例如把常旅客编号取为整数）：

```java
int number = response.jsonPath().getInt("frequentFlyerNumber");
```

**READING NESTED FIELD VALUES（读取嵌套字段值）**

用**点号记法**访问嵌套字段（读取 Tracy 的护照号码）：

```java
int passport = response.jsonPath().getInt("passport.number");
```

**READING PARTS OF A STRUCTURE AS AN OBJECT（把结构的一部分读成对象）**

有时我们想**把一组字段取成一个 Java 领域对象**。例如用下面的 record 表示 Tracy 的护照信息（p358，原样保留）：

```java
public record Passport(int number, String country) {}
```

可以调用 **`getObject()`** 方法并指定要存入的类，**直接从 JSON 响应中读出这个对象**：

```java
Passport passport = response.jsonPath().getObject("passport",
                                                  Passport.class);
```

**READING COLLECTIONS OF OBJECTS（读取对象集合）**

JSONPath **不限于提取单个值或对象**——有时我们想**读取匹配某个路径的所有条目**。例如 **`flightHistory.to` 这个 JSONPath 表达式会匹配航班历史列表中每个航班的目的地字段**，可以用 **`getList()`** 方法一次全取：

```java
List<String> cities = response.jsonPath().getList("flightHistory.to");
```

也可以**把一组条目取成对象列表**。假设有这样一个 record（p358，原样保留）：

```java
public record Flight(String from, String to, String date) {}
```

只需指定 record 类即可从 JSON 响应加载 `Flight` record 列表（p358，原样保留）：

```java
List<Flight> flights 
               = response.jsonPath().getList("flightHistory",Flight.class);
```

> [!tip] JSONPath 的价值（p358）
> **JSONPath 是一个强大的工具，让我们能只提取某个场景真正需要的信息。通过只取真正需要的信息、忽略附带字段，我们可以让测试自动化代码更灵活、更健壮。**

##### 13.4.4 Performing a GET query: Confirming the frequent flyer address（p357）

场景的下一步是 Tracy 确认邮箱地址。

> [!info] 建议复习原书图表：第 358 页 - 图 13.5
> **核心结论：确认邮箱地址的流程。**
> 1. email service **从消息代理收到 `NewFrequentFlyerEvent`**（1）；
> 2. email service **从 token service 取一个一次性令牌**（2）；
> 3. **给 Tracy 发送一封邮件**，其中包含她可以用来确认邮箱地址的链接（3）；
> 4. Tracy 点击链接（4）→ **email confirmation 页面向 Membership API 发送 POST 请求**（5），消息体包含 **Tracy 的邮箱、常旅客编号以及一次性令牌**。
>
> 请求体示例：`{ "email": "tracy@traveler.com", "frequentFlyerNumber": 12345678, "emailToken": "2c9cc14b41ac4ac87778a34bd6a3d2f4e5..." }`；端点：`POST /api/frequent-flyer/email-confirmation` 与 `GET /api/tokens/frequent-flyer/{id}`。

> [!note] 关键洞察（p359）
> **对我们的测试场景来说，只需要关注最后一步。** 生成并发送邮件由 **email service** 完成，而它由**另一个团队**开发。**这种解耦架构的优势之一就是让工作更容易独立、并行地推进**：**我们不需要一个能工作的 email service 就能实现邮箱确认逻辑；我们只需要就"一次性令牌服务如何工作"达成一致。**

具体来说，第三步（"when she confirms her email address"）需要做两件事：

1. **从 Token API 取一次性令牌**；
2. **用 Membership API 确认邮箱地址**。

这两步与不同端点交互。**可以把所有逻辑放在同一个类里，但把 Token API 逻辑与 membership API 代码分开会更干净、更可维护**——为此创建新的 **`TokenAPI`** 类（p359，原样保留）：

```java
TokenAPI tokenAPI = new TokenAPI();
@When("he/she confirms her email address")
public void confirms_email_address() {
    emailToken = tokenAPI.getEmailToken(newFrequentFlyerNumber);
    membershipAPI.confirmEmail(newFrequentFlyerNumber, 
                               newMember.email(), 
                               emailToken);
}
```

**FETCHING THE SINGLE-USE TOKEN（获取一次性令牌）**

`getEmailToken()` 用 GET 请求取回一次性令牌（p359，原样保留）：

```java
public class TokenAPI extends ConfigurableAPIClient {
    public String getEmailToken(String frequentFlyerNumber) {
        return RestAssured.given()                    
                          .pathParam("id", frequentFlyerNumber)        
                          .get("/tokens/frequent-flyer/{id}")        
                          .getBody().asString();            
    }
}
```

> [!note] 代码解读（p359）
> - **定义一个 "id" 变量**，供路径表达式使用；
> - **执行 GET 操作，把常旅客编号注入 `{id}` 占位符**；
> - **把返回值作为字符串取回**。
>
> **许多 GET 操作会返回更复杂的 JSON 结构，需要我们处理或转换成 Java 类或 record；但由于这个 API 返回的是简单字符串表达式，我们可以直接返回并在代码中使用这个值。**

**CONFIRMING THE EMAIL ADDRESS（确认邮箱地址）**

最后一步是确认邮箱：需要发送一个**包含三个字段（name、frequent flyer number、email address）的简单 JSON 结构**。最简单的做法之一是用 Java record（p359，原样保留）：

```java
public record EmailValidation(String frequentFlyerNumber,
                              String email,
                              String token){}
```

```java
public void confirmEmail(String frequentFlyerNumber, 
                         String email, 
                         String token) {
    RestAssured.given()
        .contentType(ContentType.JSON)
        .body(new EmailValidation(frequentFlyerNumber, email, token))    
        .post("/frequent-flyer/email-confirmation")            
        .then().statusCode(201);                    
}
```

> [!warning] 原文不一致
> 正文说"包含三个字段：**name**、frequent flyer number、email address"，但 record 定义的是 `frequentFlyerNumber`、`email`、`token`（没有 name，多了 token）。照抄原文并标注。
>
> 代码解读：① 该对象**会被转换成 JSON 文档并在请求体中提交**；② 提交 POST 请求；③ **检查响应状态码，若不是期望值则抛出异常**。

##### 13.4.5 Partial JSON Responses: Checking the new Frequent Flyer account details（p360）

场景最后一步要**检查新的常旅客账户已成功创建并激活**：

```gherkin
Then she should have a new Standard tier account with 0 points
```

**Checking outcomes with the then() method（用 `then()` 方法检查结果）**（原书侧栏，p360）

> **最后一行的 `then()` 方法是检查响应、确保操作成功的便捷方式。** 该方法让我们**用简单值和更复杂的 Hamcrest 匹配器来检查响应的状态与内容**。例如检查状态码为 201、`frequentFlyerNumber` 字段等于我们传入的值、`token` 字段非空：
>
> ```java
> RestAssured.given()
>         .contentType(ContentType.JSON)
>         .body(new EmailValidation(frequentFlyerNumber, email, token))
>         .post("/frequent-flyer/email-confirmation")
>         .then()
>         .statusCode(201)
>         .body("frequentFlyerNumber", equalTo(frequentFlyerNumber))
>         .body("token", not(emptyOrNullString()));
> ```
>
> 也可以用 **JSONPath 表达式对对象集合做断言**。例如检查航班历史里的目的地列表：
> ```java
> RestAssured.when()
>            .get("/frequent-flyer/{id}/history", id)
>            .then()
>            .body("flightHistory.to", hasItems("Paris", "London"));
> ```

> [!info] 建议复习原书图表：第 361 页 - 图 13.6
> **核心结论：获取会员详情（Retrieving membership details）。** 通过 **`GET /api/frequent-flyer/{id}`** 查询，返回 JSON 文档：`isActivated: true`、`tier: "STANDARD"`、`statusPoints: 0`、`firstName`、`lastName`、`title: "Mrs"`、`email`、`address`、`country: "United Kingdon"`、`frequentFlyerNumber: 1000018`。

读取当前会员详情：向 `/api/frequent-flyer/{id}` 端点发 GET 查询并指定会员的常旅客编号，返回如下 JSON（p361，原样保留）：

```json
{
  "isActivated": true,
  "tier": "STANDARD",
  "statusPoints": 0,
  "firstName": "Tracy",
  "lastName": "Traveler",
  "title": "Mrs",
  "email": "tracy@example.org",
  "address": "10 Pinnack Street, Reading",
  "country": "United Kingdon",
  "frequentFlyerNumber": 1000018
}
```

> [!note] 设计取舍（p361）
> **随着应用成长，这个数据结构也会成长**，为其他需求增加更多字段。**但对我们的测试来说，真正需要的只有三个字段**：**`isActivated`**（激活状态）、**积分数量**、**会员等级**。

可以用 Java record 提取（原样保留）：

```java
public record TravelerAccountStatus(int statusPoints,
                                     MembershipTier tier,
                                     boolean isActivated) {}
```

> [!warning] 坑（p361）
> **默认情况下，Rest Assured 会试图为 JSON 文档中的每个字段找一个属性，找不到就抛错。** 为了绕开这个限制，可以用 **`@JsonIgnoreProperties`** 注解（p362，原样保留）：

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record AccountStatus(int statusPoints,
                            MembershipTier tier,
                            boolean isActivated) {}
```

现在可以提交 GET 请求、取回完整账户状态 JSON 结构，并**把结果转换成只包含我们关心字段的 `AccountStatus` 对象**（p362，原样保留）：

```java
public AccountStatus getMemberStatus(String frequentFlyerNumber) {
    return RestAssured.given()
                    .get("/frequent-flyer/{number}", frequentFlyerNumber)  
                    .jsonPath()                
                    .getObject(".", AccountStatus.class);        
}
```

> [!note] 不一致提示
> record 名在前面定义时是 `TravelerAccountStatus`，这里注解版本改叫 `AccountStatus`，而 step definition 里又用 `TravelerAccountStatus`。照抄原文并标注。

在 step definition 方法中，用 `getMemberStatus()` 取回数据并与期望值比较（p362，原样保留）：

```java
@Then("he/she should have a new {tier} tier account with {int} points")
public void should_have_a_new_account_with_points(MembershipTier tier, 
                                                  Integer points) {
    TravelerAccountStatus accountStatus 
        = membershipAPI.getMemberStatus(newFrequentFlyerNumber);
    assertThat(accountStatus.statusPoints()).isEqualTo(points);
    assertThat(accountStatus.tier()).isEqualTo(tier);
}
```

> [!note] 还差一件事（p362）
> 场景结束后，**我们需要删除刚创建的常旅客会员，把系统恢复到初始状态**。

##### 13.4.6 Performing a DELETE query: Cleaning up afterward（p362）

在典型的 REST API 中，可以用 **HTTP DELETE 命令**从系统删除一条记录。membership API 服务也不例外：**向 `/api/frequent-flyer/{id}` 端点发送 DELETE 请求即可删除一个常旅客账户**。

> [!tip] 不要在每个场景的最后一步都做这件事（那样难以维护）。**更简单的办法是用 Cucumber 的 `@After` 注解**——**带 `@After` 的方法会在每个场景结束时执行**（p362，原样保留）：

```java
@After
public void deleteFrequentFlyerAccount() {
    membershipAPI.deleteFrequentFlyer(newFrequentFlyerNumber);
}
```

实现很简单（p363，原样保留）：

```java
public void deleteFrequentFlyer(String frequentFlyerNumber) {
    RestAssured.when()
               .delete("/frequent-flyer/{id}", frequentFlyerNumber)    
               .then().statusCode(200);                
}
```

> **把 `@After` 注解与 REST 端点配合使用，往往是在场景结束后清理测试数据的快速有效方式。**

#### 13.5 Automating more granular scenarios and interacting with external services（p363）

> [!abstract] 比例原则
> 前面看到的场景是**映射完整注册过程的高层用户旅程场景**，但**这类旅程场景只应占我们验收标准的很小一部分**。**验收标准的主体应是更小、更细粒度、更灵活、用于探索用户旅程中特定业务规则的场景。**

我们写的第二个场景就是这种更细粒度示例的典型（原样保留）：

```gherkin
  Example: Tracy's account is initially pending activated
    Given Tracy does not have a Frequent Flyer account
    When she registers for a new Frequent Flyer account
    Then she should be sent an email with an email validation link
    And her account should be pending activation
```

> [!note] 复用（p363）
> 自动化这类场景时，**通常可以用与上一节非常相似的技术，而且往往可以复用我们为前面的步骤写过的 API client 代码**。本例中**前两步与前面的场景完全相同**，我们只需要关注第三、四步。

第三步有意思：**我们不能简单地调用自己的某个服务端点**——这一步需要**检查邮箱验证消息确实被发给了这位新常旅客**。

> [!question] 几种做法（p363）
> - 可以**搭建一个邮件服务器并监控这位常旅客的收件箱**（原书脚注 4：甚至有 **Mailinator**（`https://www.mailinator.com/`）这样的公司，**提供可以以真实方式测试邮件与短信的测试基础设施**）。**在某些场景下，其重要性或涉及的风险可能使这个策略成为有用的选择。**
> - 但在其他情况下，**这些服务可能由其他团队或部门实现与管理**。
> - **如果我们用的是事件驱动架构（如本例的 Frequent Flyer 应用），简单地监听相应的事件可能就足够了，无需检查真实的邮件投递。**

> [!tip] 原则（p364）
> **无论哪种情况，step definition 方法中的自动化代码都应尝试表达这一步的意图，而不是实现。** 例如可以创建一个 **`EmailMonitor`** 类来封装这段逻辑，把细节藏在命名恰当的方法里（原样保留）：

```java
@Steps
EmailMonitor emails;
@Then("he/she should be sent an email with an email validation link")
public void shouldBeSentAnEmailWithAnEmailValidationLink() {
    assertThat(
      emails.newAccountConfirmationMessageSentTo(newMember.email()))
    .isTrue();
}
```

> **`EmailMonitor` 类可以自由选择去查询事件总线日志、订阅某种特定消息类型，或用外部服务监控发出的邮件消息。**

#### 13.6 Testing the APIs or testing with the APIs（p364）

> [!warning] 关键区分
> **到目前为止我们看到的场景，是为了通过 API 来定义和探索业务规则与行为，而不是为了测试 API 本身。**
> **测试 API 设计的细节（例如包含哪些字段、返回什么错误码），通常用单元或集成测试工具、并使用与开发相同的技术栈来做会更容易。**

#### 第 13 章 Summary（p364）

- 我们可以**描述并测试那些涉及与微服务及其他 API 层交互的业务需求**。
- **用 API 调用往往比通过 UI 交互更快、更可靠地测试许多业务需求**——**即便是用户旅程场景，也常常可以完全通过 API 交互来自动化**。
- **Rest Assured** 是一个开源库，我们可以用它**在自动化验收测试中执行各种 REST API 调用**。
- **JSONPath** 是一种查询语言，我们可以用它**查询 API 调用返回的响应，并检查其中包含预期结果**。
- **实践 BDD 的团队还可以用跨团队 API 发现会议（cross-team API discovery sessions）等 BDD 技术，来探索每个 API 究竟应提供哪些服务。**
- **下一章**：离开 Java，看如何为 **JavaScript 项目**实施 BDD 实践与测试自动化技术。

### 第 14 章 Executable specifications for existing systems with Serenity/JS（p365）

> [!abstract] 第 14 章的前提与任务
> 到目前为止，你学到的是**把自动化验收测试当作设计工具**——帮助团队在**对系统需要实现的规则与需要支持的业务场景的理解不断加深**的同时，**渐进地演化软件系统**。
> 但**你未必总有幸在一个全新的绿地项目上从头开始**：你可能会发现自己需要**在既有的、或已部分存在的系统上补上验收测试**，之后才能用它们来指导新特性的开发。
>
> 为了帮你为此做准备，**本章假设 Flying High Airlines 系统的大部分已经建成、且没有任何验收测试覆盖**。典型情况是：**我们的首要任务是在系统的关键部分周围创建一张自动化测试安全网**，使开发团队**能够引入改进，并降低这些改进导致回归（对既有功能产生负面影响）的风险**。
>
> 本章覆盖（原书 "This chapter covers"）：
> - Using Journey Mapping to identify and visualize high-value workflows and test scenarios
> - Using layered architecture and Serenity/JS to design scalable test automation systems

> [!tip] 不要"写尽可能多的测试脚本"（p366）
> 虽然**你可能会想通过编写或生成尽可能多的测试脚本来完成任务，但有一种远为有效的方法**。本章你将学到 **Journey Mapping（旅程地图）**——一种强大的**引导技术**，用来**识别高价值工作流、可视化高优先级测试场景**；然后我们会探讨**用分层架构设计可扩展的测试自动化系统**，并开始探索 **Serenity/JS 测试自动化框架**，让你对**基于 Java 与 JavaScript 的工具**都有一个概览，以支持团队采纳 BDD。
> - Serenity/JS 官网：`https://serenity-js.org`
> - 示例与参考实现：`https://github.com/serenity-js`

#### 14.1 Navigating an uncharted territory with Journey Mapping（p366）

> [!warning] 既有系统的自动化常犯的错（p366）
> **为既有软件系统做自动化，常常感觉像是走进一片未知领域**：你可能**走了一条比必要长得多的路线**、**错过一条捷径**、**被意外障碍绊倒**，或者**在试图辨别方向时原地打转**。
> 具体表现为：
> - **把自动化局限在针对"完整组装并部署好的系统"运行的端到端测试上**；
> - **错过把测试与编程式 API 集成的机会**；
> - **对系统运行所在的上下文关注不够**；
> - **没有把业务优先级与风险纳入考量**。

> [!abstract] 总体思路（p366）
> **尽管到目前为止学到的 BDD 技术通常用于指导新特性与新功能的开发，你也可以用它们来指导既有系统的自动化测试开发。**
> **由于我们面对的是一个已经建成的系统，总体方法（图 14.1）是把焦点从"发现应该交付哪些特性"转移到"发现既有特性是如何被使用的、以及哪些特性位于 actor 达成目标的 critical path（关键路径）上"。**

> [!info] 建议复习原书图表：第 367 页 - 图 14.1
> **核心结论：为既有系统创建 Journey Map 的总体流程（自左向右）**：
> `Actors`（Identify actor(s) → Determine their goal(s)）→ `Goals` → `Workflows`（Identify required workflows）→ `Features`（Associate workflows with features）→ `Scenarios`（Find the simplest possible scenarios to complete a workflow）→ `Consequences`（Identify consequences of each scenario；Identify negative and more complex scenarios）→ `Tasks`（Determine tasks that lead to those consequences）→ `Executable specifications`（Automate）

##### 14.1.1 Determine actors and goals to understand the business context（p366）

> [!note] 首要原则（p366）
> **在为既有系统编写任何自动化测试之前，关键是要不只从技术视角、更重要的是从业务视角理解系统。** 这意味着你需要**理解系统运行所处的业务上下文**——**不只是系统是如何构建的，还有系统是什么、为谁而建**。
>
> **很好地理解"促使系统被创建的原因"、"系统预期支持的最重要工作流"以及"预期服务的受众"，对于帮助你更有效地排定自动化工作的优先级、聚焦于最重要的工作流至关重要。**

具体做法（p367）：**首先探索促使系统被创建的业务需求、系统力图解决的业务问题**。还需要**很好地理解系统所支撑的关键工作流，以及依赖这些工作流按预期工作的受众**。

> 举例：一个在线商店的业务目的可能是**把商品卖给客户，让他们不必去实体店**。这里最重要的工作流可能是**客户找到并购买感兴趣的商品**，以及**对不符合预期的商品申请退款或更换**。**虽然典型的在线商店还会有很多附加功能（星级评分、评论、推荐等），但如果"找到合适的商品并完成购买"这个核心功能不工作，整个系统不如不存在。**

> [!info] Beginner's mind（初学者之心，原书侧栏，p368）
> 乍一看，**问业务发起方"系统的目的是什么"似乎是徒劳的**——毕竟，系统为什么存在难道不是显而易见的吗？我们难道不就是他们雇来的专家吗？我们难道不该本来就懂吗？
>
> **即便我们过去做过类似类型的系统，重要的是以"初学者之心"来对待我们的任务——放下我们的假设、期待、以及关于"系统在我们看来应该/不应该做什么"的先入之见。**
>
> **询问每位干系人他们的视角**，会**帮助我们更好地理解系统的业务上下文**，并**更早地凸显任何不一致与矛盾**；还能让我们有机会**以客观、不指责的方式把它们捕获并可视化**，从而**更早建立对系统及其目标的共同理解**。

> [!info] 建议复习原书图表：第 368 页 - 图 14.2
> **核心结论：Journey Map 上的 Actors 与其 Goals。** 示例：**`Traveler`** → **`Book a flight`**。（**随着你对被测系统理解的扩展，可以添加更多 actor 与 goal。**）

"Flying High Airlines 应用的业务目的是什么？"——代表 Flying High Airlines 的业务发起方可能会说：**航班预订系统的主要目的是让旅客能够预订航班**。这帮助我们识别出**第一个 actor——traveler（旅客）**，以及**他们的 goal——book a flight（预订航班）**。

> [!note] 规模提示（p368）
> **当然，大多数软件系统会支持多类 actor，每类又有多个目标**；**随着你对系统理解的扩展，把其他 actor 加到 Journey Map 上可能会有用**。为保持简单，这里**只保留一类 actor（travelers）和一个目标（book a flight）**。

##### 14.1.2 Determine what workflows support the goals of interest（p368）

现在你理解了系统为何存在、主要受众是谁，**你需要进一步理解这类受众的代表会如何完成他们预订航班的目标**——你需要**一个 actor 为达成其目标而需完成的任何工作流的高层视图**。

例如你会了解到：**要预订航班，旅客需要先找到感兴趣的航班，然后进行预订**。

> [!info] 建议复习原书图表：第 369 页 - 图 14.3
> **核心结论：可视化"达成某个目标所需的工作流"，有助于从使用系统的人的视角识别系统的关键能力。** 示例：`Traveler` → `Book a flight` → 两个工作流：**`Find a flight`** 与 **`Make a booking`**。

> [!note] 边界很重要（p369）
> **即便我们才刚开始做 Journey Map，我们已经在用它识别高层工作流各部分之间的边界。** 本例中，我们可以把"完成预订航班目标所需的工作流"看作**两个相互独立、合理分离的活动序列**：**找航班**与**做预订**。
> **之所以要把它们分开想，是因为"actor 在找航班"并不意味着他们想预订**——他们可能只是想**查看出发与到达时间**，或**比较价格**。**航班预订工作流同理**：actor 可能预订用 flight-finder 找到的航班，**也可能是在点了广告或新闻通讯里的链接后直接进入预订工作流，从而完全绕过 flight finder**。

> [!note] 原书 NOTE：理解不同工作流之间的边界在哪里，对设计可复用的测试代码至关重要。

> [!question] 还要问前置条件（p369）
> 一旦理解了达成某个目标所需的工作流，**总是值得再问一问：actor 在开始第一个工作流之前还需要执行哪些其他活动（即他们需要满足哪些前置条件）**。
> **这类知识在设计自动化测试时非常宝贵**，因为它帮助你**更好地理解需要考虑的测试数据与运行时依赖**。

> [!tip] 探问技巧（p369）
> **了解对其他工作流的依赖的一个好办法，是请业务干系人或给你做系统概览的人，一步一步地演示他们自己会如何启动第一个工作流。**
> **如果你听到"需要跟第三方协调"、"要锁定测试环境以免被其他测试人员干扰"、"要跑一个隔夜批处理来准备测试数据"这类说法，你立刻就知道需要把解决这些问题纳入你的测试自动化方案。**

> [!info] 建议复习原书图表：第 370 页 - 图 14.4
> **核心结论：把前置工作流加到 Journey Map 上，有助于识别自动化测试将需要执行的额外步骤。** 示例：`Traveler` → `Book a flight` → 工作流：**`Sign up`** → **`Sign in`** → **`Find a flight`** → **`Make a booking`**（Flying High 系统**只支持已认证的旅客**：未认证的旅客需要先登录，没有账户的旅客需要先注册）。

> [!note] 两个收益（p370）
> 1. **从"actor 完成各种工作流"的视角思考系统**，能帮助你**快速建立对"系统试图解决什么问题、用什么方式解决、以及需要哪些依赖"的理解**，也能帮你**识别业务关键工作流，把自动化测试场景聚焦在对干系人最重要的那些部分上**。
> 2. 这一方法还**帮助你设计可复用的测试代码，并更早发现优化机会**。例如：**虽然测试 actor 必须先完成注册与登录工作流才能找航班和预订，但也许他们可以用更高效的方式完成（如 API 调用，或直接往测试数据库播种数据），而不是用更慢的浏览器方式。**（下一章 15.1.5 节讲 **blended testing** 时会详谈。）

##### 14.1.3 Associate workflows with features（p370）

一旦识别出达成 actor 目标所需的高层工作流，**下一步是把这些工作流按逻辑分组，并与支撑它们的高层系统特性关联起来**。

> [!info] 建议复习原书图表：第 371 页 - 图 14.5
> **核心结论：系统特性与它们所支撑的工作流之间的关联。** 示例：`Flying High Airlines' flight booking system` 下的 **Feature**：`Registration`、`Authentication`、`Flight finder`、`Bookings`；对应 **Workflow**：`Sign up`、`Sign in` → `Registration`/`Authentication`；`Find a flight` → `Flight finder`；`Make a booking` → `Bookings`。
> **注意：为达成一个目标，actor 通常需要与多个系统特性交互。**

> [!note] 价值（p370）
> **把"以 actor 为中心的工作流"与"以系统为中心的特性"（如 registration、authentication、flight finder、bookings）之间的高层关联可视化**，有助于你**更好地理解"为某个工作流提供充分覆盖所需的自动化测试范围"**，也**为你可能想在测试策略中纳入的其他类型与层次的测试（自动化的与探索性的）划出便利的边界**。

> [!info] 建议复习原书图表：第 372 页 - 图 14.6
> **核心结论：典型的软件系统支持多个 actor、多个目标，并提供支撑数十个工作流的特性。不要在 upfront 就试图把整个系统都画出来，而是先聚焦在你已识别的、支撑高优先级 actor 目标的那些工作流。**
>
> 图中要点：
> - **Typically, a feature enables multiple workflows**（一个特性通常支撑多个工作流）：如 Authentication 支撑 `Sign in with email`、`Sign in with Google`、`Sign in with Apple`、`Reset password`。
> - **Some workflows might offer alternatives**（有些工作流提供替代方案）：`Sign up with email` / `Sign up with Google` / `Sign up with Apple`。
> - **Some workflows might depend on other workflows**（有些工作流依赖其他工作流）。
> - 其他示例：`Flight finder` → `Compare flights`、`Remember favorite destination`；`Bookings` → `Add services`、`Reschedule booking`、`Request refund`；其他 actor 如 **`Travel search engine`**（多个 goals）。

> [!tip] 广度与深度的平衡（p371）
> 就像你发现的任何新 actor 与新 goal 一样，**把这些额外工作流加到 Journey Map 上可能有用**；但**要在这个发现练习的广度与深度之间保持恰当的平衡，注意不要试图 upfront 就把系统支持的每一条工作流都画出来**。
>
> **如图 14.1 所示，一个好的做法是：从一个或少数几个 actor 及其目标开始，只识别达成这些目标所需的关键工作流，完成一轮自动化周期，然后再回来迭代 Journey Map。** 另一个特别有助于你保持在正轨上的技术是**建立 steel thread（钢索）**——我们下面就来研究它。

##### 14.1.4 Establish a steel thread of scenarios that demonstrate the features（p372）

> [!warning] 复杂度陷阱（p372）
> **通常，任何给定的高层特性都支撑多个 actor 工作流；每个使用该特性的工作流又有多个使用场景；而这些场景往往又支撑众多业务规则。**
> **由于我们创建的软件系统固有的这种复杂性，很容易陷入细节泥潭**，并**花大量时间为那些未必位于"actor 达成目标的关键路径"上的特性开发自动化测试**。
> **为了确保你保持在正轨上，从一条 steel thread 开始实现我们的自动化测试套件会很有用。**

> [!info] Steel thread 的比喻（p372）
> **就像造桥工人过去在山谷间架桥时所做的那样：你不会先造整座桥的一小段 5 英尺——那样桥没有支撑会塌。你是先从一根简单的钢索（a steel thread）拉过山谷，然后用它把第一根窄梁拉过去，接着往这根梁上附加其他部件，直到你有一座桥。**

> [!note] 在既有系统中的对应做法（p373）
> 这与为既有系统实现验收测试时的做法类似，但**这里我们不是在造桥，而是聚焦于在每个特性中只演练"actor 达成其目标所需的绝对最小场景集"**。
>
> **同样重要的是，这些场景要端到端地演练系统。但请注意——与流行观点相反——这里的"端到端"并不意味着"通过 web 界面、针对一个完整组装并部署好的系统来跑测试"。远非如此。**
> **当我们谈端到端时，我们指的是工作流的两个端点，关注其广度而非深度。** 虽然你会想**从头到尾地演练工作流**（本例中是：从用户注册 → 登录 → 找航班 → 到预订），但**你可以选择针对其 API（而非 Web UI）执行部分甚至整个工作流，或者针对内存数据库（而非类生产的 DB 服务器）来执行**。

> [!tip] steel thread 的收益（p373）
> 这种建立 steel thread 的技术**在软件架构中广为人知，在测试自动化中也有很多好处**：
> - 它**让你看到自己对"系统应该如何工作"的整体理解是否正确**，并**帮助浮现你与团队可能（常常是没有意识到地）在做的假设**；
> - 它**帮助你看到团队或业务发起方可能没有意识到的依赖**，而且**由于你早点发现它们，你就有更多时间去做点什么**；
> - 所有这些**提升你测试自动化工作成功的机会**——它**为你创造更早反应、在风险变成问题之前加以应对的机会**，也**帮你争取时间去修改测试套件架构或被测系统本身**；
> - 这个**早期反馈机制还能帮你避免一个不幸却常见的场景：依赖数周甚至数月未被发现，直到最后一刻才浮现**——例如你发现，尽管你建了一个最先进的测试自动化系统，**但它运行所需的测试数据准备是一个手工过程，要花几周，而且必须由你无法掌控的另一个团队来执行**。

> [!question] 如何确定最小场景集？
> **用 Feature Mapping 的一个变体**（该技法你首次见于 6.5 节）——**从"在每个特性中找到能让 actor 朝其预订目标推进的最简单成功场景"开始**。
>
> 例如：
> - **最容易走通 sign-up 工作流的方式**：用**有效的旅客详情**注册，并且**使用基于邮件的注册工作流**，而不是需要与第三方交互的那种；
> - **要顺利走通 sign-in 工作流、不被任何表单校验规则打扰**：actor 需要提供**有效的认证凭据**；
> - **要找到一个能让 actor 预订的航班**：actor 需要搜索**最简单的行程配置**，例如**经济舱的单程直飞**。

> [!info] 建议复习原书图表：第 374 页 - 图 14.7
> **核心结论：建立"达成给定目标所需的最简单场景"的 steel thread。** `Traveler` → `Book a flight`；工作流与对应场景：`Sign up` → **`Sign up using valid traveler details`**；`Sign in` → **`Sign in using valid credentials`**；`Find a flight` → **`Find available one-way journey in economy class`**；`Make a booking` → **`Book the cheapest flight`**。（标注：**Simplest possible successful scenario**）

> [!note] 只覆盖 happy path 是可接受的起点（p374）
> 你可能已经注意到，**到目前为止我们的 steel thread 只覆盖最简单的 happy path 场景**（那些在提供有效输入时确认系统按预期工作的正面用例）。**当然，这只给了我们非常初级的覆盖。但尽管如此，这是一个很好的起点**，它**让我们更容易演进自动化测试套件，同时确保始终有一张围绕最关键工作流的可靠安全网**。
>
> **这种方法的另一个优势是它提供了一种心智模型，帮助我们避免被"actor 在系统中可能走的所有路径的组合爆炸"压垮**；相反，**我们会在每个单独特性的更可控范围内来考虑这种变化性。我们不会在验收测试中忽略 unhappy path 场景——稍后会谈如何纳入它们。**

##### 14.1.5 Determine verifiable consequences of each scenario（p374）

走完"确立被测系统目的 → 识别与之交互的 actor → 他们想达成的目标 → 支撑这些目标的工作流 → 一条贯穿关键特性的 steel thread 场景"这一整套练习之后，**是时候思考 actor 会执行的具体活动了**。

> [!tip] 从结果倒推（p375）
> **捕获一个工作流（以便随后转成自动化测试）最容易的方法，可能有点反直觉：我们从结果开始，然后往回推。**
> - 我们如何知道某个工作流成功了？**我们需要验证哪些后果（consequences）才能确定？**
> - 反过来，**我们如何知道某个工作流没有成功？**
>
> **回答这些问题，帮助我们建立一个"系统将对 actor 提供的刺激产生哪些可观察响应"的心智模型**，也**帮助我们思考自动化测试需要执行哪些断言**。

> [!info] 建议复习原书图表：第 375 页 - 图 14.8
> **核心结论：用 Feature Mapping 的约定来可视化一个工作流。** 卡片颜色约定（与第 6 章 6.5 节 Feature Mapping 相同）：
> - **白色卡片（Workflows，板子左侧）**：表示工作流；
> - **绿色卡片（Scenarios）**：描述场景；
> - **紫色卡片（Consequences）**：描述后果；
> - **黄色卡片（Tasks，中间）**：目前只含粗略笔记，**很快会扩展为描述 actor 为达成某结果需执行的具体活动**。
>
> 示例：`Sign up`（workflow）→ `Sign up using valid traveler details`（scenario）→ `Some activities (TBC)`（task，TBC = to be confirmed）→ 后果：`=> Account created`、`=> Sign-in allowed`。

> [!note] sign-up 的预期后果（p375）
> **当旅客的账户被创建、且 actor 可以继续进入 sign-in 工作流时，该工作流才算成功完成**（图 14.8）。**由于我们还不确定 actor 究竟需要执行哪些具体任务才能得到这个结果，我们在 Journey Map 上加一张占位卡片并标为 TBC（to be confirmed）。**

> [!warning] 不要忽略 unhappy path（p375）
> **重要的是要看到：虽然到目前为止我们聚焦在少数 happy path 场景上，我们的 Journey Map 也不应忽视所谓的 unhappy path 场景**——那些**出错、发生错误、actor 被阻止达成其目标**的负面用例。
> 例如，**正面注册场景的一个负面变体**是：actor **不被允许进入 sign-in**（可能是因为他们提供了无效的注册详情）。此时**注册表单的校验规则应当生效、账户不应被注册、且 actor 应被告知如何修正其注册中的问题**（图 14.9）。
>
> **就像在 Feature Mapping 中一样，这里我们也用蓝色索引卡记录沿途发现的任何业务规则，用粉色卡片捕获任何未解答的问题或需在探索性测试中考虑的主题。**

> [!info] 建议复习原书图表：第 376 页 - 图 14.9
> **核心结论：同时可视化 happy 与 unhappy path 场景，以凸显它们不同的后果。**
> - `Sign up using valid traveler details` → `Some activities (TBC)` → `=> Account created`、`=> Sign-in allowed`；
> - `Sign up using invalid traveler details` → `Other activities that involve providing invalid details (TBC)` → `=> Account not created`、`=> Sign-in not allowed`、`=> Actor advised of what details to correct`。

> [!tip] 捕获业务规则的两个好处（p376）
> 1. **在 Journey Map 上捕获业务规则，能让我们感知某个工作流的复杂度，而"场景卡 : 规则卡"的比例是其变化性的指示。**
> 2. 它还提供了另一个优势——**让我们有机会在实现自动化测试时"按规则拆分（split by rule）"**。
>    **这意味着：与其试图一次性自动化某个工作流的全部场景，不如按它们所支撑的业务规则来划分，以小得多的批次、一次一个业务规则地实现**（图 14.10）。

> [!info] 建议复习原书图表：第 377 页 - 图 14.10
> **核心结论：可视化业务规则帮助我们衡量一个工作流的复杂度，并发现"按业务规则拆分自动化工作"的机会。** 图中除前述场景外还有：`Sign up using duplicate email address` → `Actor provides an email address that's already in use (TBC)` → `=> Account not created`、`=> Sign-in not allowed`、`=> Actor offered to reset their password`；业务规则卡：**`Registered account required to use the system`**、**`Email address uniquely identifies a frequent flyer`**；问题卡（Question）：**`Can a registered member change their email address?`**

> [!note] 阶段重点（p377）
> **你可能已经注意到，我们还没有深入 actor 为达成某个后果所需执行的活动细节，而是先满足于一些粗略笔记（见黄色 task 卡片）。但这正是我们在这个阶段所需要的**——**此时我们关心的是枚举某个工作流内的场景及其后果，并发现它们需要遵守的任何业务规则。**至于 actor 究竟如何达成每个场景的结果，我们接下来研究。

##### 14.1.6 Using task analysis to understand the steps of each scenario（p376）

现在我们理解了某个工作流应导向什么结果，**下一步是分析 actor 为达成这些结果所需执行的高层活动**。**要对既有系统做这件事，我们需要对它做点实验，了解它如何响应我们提供的刺激。**

> [!tip] 实用技巧（p377）
> **在处理基于 web 的用户界面时，把你喜欢浏览器的开发者工具控制台（developer tools console）开着也是个好主意，可以看到前端与后端组件之间交换的请求**（图 14.11）。**这会帮助你发现让测试直接与 API 交互的机会**（第 15 章讲 blended testing 时会详谈）。

> [!info] 建议复习原书图表：第 378 页 - 图 14.11
> **核心结论：提交注册表单会产生一个从 Web UI 到后端的 POST 请求。这提示我们：自动化测试也可以直接向服务器发送一个 HTTP 请求来得到同样的结果，而不必填写表单。**

> [!info] 建议复习原书图表：第 379 页 - 图 14.12
> **核心结论："Sign up using valid traveler details" 场景由一个"通过 Web UI 注册"的高层任务构成；当三个子任务都成功完成时，旅客即可进入 sign-in 工作流。**
> - `Sign up`（workflow）+ 业务规则 `Registered account required to use the system` + 场景 `Sign up using valid traveler details`
> - 任务与子任务：**1. Sign up via Web UI** → **1.1 Locate registration form**、**1.2 Fill out registration form**、**1.3 Submit registration form**；后果 `=> Account created`、`=> Sign-in allowed`；**Next workflow enabled by the current one: 2. Sign in**。

> [!note] 层级分解（p378–379）
> 在 Flying High 应用中，我们研究的 sign-up 工作流相当简单，**只需要 actor 执行一个高层任务——通过 web UI 注册**（图 14.12）。**该任务由若干子任务组成**：**找到注册表单**、**填写它**、**提交它**，同时**确保提交成功**。**如果显示了确认操作成功的通知，actor 就可以假定自己能继续进入 sign in 工作流。**
>
> **当然，构成"注册"任务的每个活动都可以用同样的模式进一步分解**——**每个更高层活动成为一串更低层活动的"小目标（the what）"，而那些更低层活动是"怎么做（the how）"**：
> - **"找到注册表单、填写它、提交它、确认提交成功"** 让 actor 达成**注册账户**的目标；
> - **"导航到 Flying High 首页并点击注册链接"** 让 actor 达成**找到注册表单**的目标；依此类推。
>
> **如果我们从"注册"这个高层领域特定概念，一路沿着同样的模式向下，直到"点击按钮、往表单字段输入文本"这些低层实现特定交互，我们可能得到如图 14.13 那样的 Journey Map 片段。**

> [!info] 建议复习原书图表：第 379–380 页 - 图 14.13（语料抽取严重错乱，此处按可辨读内容整理）
> **核心结论：把工作流中的活动以"任务与子任务的层级"呈现**（这种方法的学名见下文 HTA）。可辨读的层级：
> - **1. Sign up via Web UI**
>   - **1.1 Locate registration form** → 1.1.1 Navigate to home page；1.1.2 Click on link to register
>   - **1.2 Fill out registration form via Web UI** → 1.2.1 Specify email address；1.2.2 Specify password；**1.2.3 Specify salutation**（→ 1.2.3.1 Expand dropdown；1.2.3.2 Select option from dropdown）；1.2.4 Specify first name；1.2.5 Specify last name；1.2.6 Specify address；1.2.7 Specify country；1.2.8 Specify seat preference；1.2.9 Toggle newsletter subscription；1.2.10 Toggle terms and conditions
>   - **1.3 Submit registration form** → 1.3.1 Confirm no validation errors；1.3.2 Click Register button；1.3.3 Confirm submission successful
> - 后果：`=> Account created`、`=> Sign-in allowed`；下一工作流：**2. Sign in**
>
> 原书图注还说明：**为了放进一页，该工作流的任务是纵向而非横向排列的；两种布局都有效，你可以根据手头的介质（实体/虚拟白板、电脑屏幕、墙上的便利贴）互换使用。**

> [!warning] 语料抽取问题（非原书错误）
> 图 14.13 在抽取文本中出现了大量重复错乱的卡片文字（第 20347–20708 行附近），上面按可辨读部分整理。建议以原书 p379–380 图 14.13 为准。

> [!note] HTA（层级任务分析）（p379）
> **这种把工作流中涉及的活动呈现为"任务与子任务层级"的做法，基于用户体验研究领域中一种称为 HTA（Hierarchical Task Analysis，层级任务分析）的技术。**
>
> **正如你所见，即便是像 sign up 这样短工作流里的一个相对简单的场景，也可能涉及相当多的低层活动**。如果我们把每个具体任务都像图 14.13 里 "specify salutation" 那样展开，**最终会有十几个低层交互！**
>
> **当然，让自动化测试至少通过一次基于 web 的界面来演练这个工作流是完全合理的**——毕竟**这是与我们系统交互的真实最终用户会使用的界面**。**但是，在每个"需要测试 actor 已注册"的场景里都完整地演练一遍，则相当浪费。**

> [!tip] 关键发现（p379–380）
> **幸运的是，我们手工执行该工作流时开着开发者工具控制台，因此我们知道"注册账户"这同一个结果可以用简单得多的手段达成**：我们观察到**系统的前端组件用一个 HTTP POST 请求把填好的表单提交给注册 API**。
> **这正是我们的自动化测试在那些"我们只关心 actor 被注册这个结果、而不关心把他带到那里的 web 交互"的场景里可以做的事**（图 14.14）。
>
> **这个"同一结果可以通过与被测系统的不同接口交互来达成"的观察，在第 15 章讨论 blended testing 时会很有用。**

> [!info] 建议复习原书图表：第 381 页 - 图 14.14
> **核心结论："注册"任务可以通过向旅客注册 API 提交单个 POST 请求来完成。** 对比图 14.12：任务从 **1. Sign up via Web UI**（3 个子任务）变成 **1. Sign up via API**（1.1 Submit registration details as JSON；1.2 Confirm success），后果不变（`=> Account created`、`=> Sign-in allowed`）。

#### 14.2 Designing scalable test automation systems（p381）

> [!abstract] 思维方式决定结果（p381）
> 现在我们对"需要自动化的第一批工作流"以及"系统可供我们交互的不同接口"有了很好的理解，下面谈**如何着手测试自动化这件事本身**。
> **我们的最终目标是得到一个测试套件，帮助我们验证系统是否满足并持续满足以测试场景形式表达的验收标准**；此外，**我们希望这个套件能提供一个基础，帮助我们未来测试驱动任何新增到系统的功能**。
>
> **然而就像生活中许多其他事情一样：我们如何看待自动化测试，就会如何对待它们；而我们如何对待它们，它们就会变成什么样子。** 由于我们的目标是**快速、可靠、高质量、支持而非阻碍我们工作的测试**，我们必须**摆脱开发人员和测试人员通常看待它们的方式**。
>
> **业界仍然普遍持有的观点是：自动化验收测试不过是一堆不成熟的脚本**——**它们看起来像一堆低层交互的意大利面代码、缺乏业务领域含义，也没关系**。可悲的是，**即便使用 Cucumber 这类可执行规格说明工具的团队，也常常试图直接在 step definition 库里实现这类低层交互序列，结果得到缓慢、不稳定的测试，更不用说难以理解和复用的测试代码，无法收获可靠测试自动化的好处。**

> [!tip] 替代方案：从"写测试"转向"创建测试自动化系统"（p381）
> **更好的做法不是从"写测试"的视角、而是从"创建一个测试自动化系统"的视角来看待设计可靠测试自动化这项任务**——即**一个我们开发的、专门用于验证和记录被测系统行为的支撑系统**。
> 为此，**我们需要把测试场景看作一个更大整体中的一块，并在其运行的上下文中考虑它们**，**包括它们使用的框架与库，以及把所有东西集成到一起的任何自定义胶水代码**。
>
> **为什么有益？因为一旦我们开始以"系统"的方式思考，我们就应该看到它与我们作为行业已经在软件系统架构、领域建模、函数式组合、设计模式方面学到的东西之间的平行关系。** 把那些经验应用到你如何结构化测试自动化系统上，**会帮助你和你的团队创建快速、可靠的测试，并设计高质量、易维护、可扩展到不只支持你团队、还支持组织内其他团队的测试代码**。

##### 14.2.1 Using layered architecture to design scalable test automation systems（p382）

> **就像设计生产系统那样，设计测试自动化系统的一个好方法是遵循一套定义明确的原则**——**一套帮助我们决定如何组织代码、以及在不同组件职责之间在哪里划界的指导方针**。
> **一种很适合设计测试自动化系统的软件架构风格叫做 layered（分层）或 n-tier（n 层）架构**（图 14.15）。**在典型生产系统中，这些层可能代表用户界面层、应用逻辑层、数据层；而基于 Serenity/JS 的测试自动化系统通常有三层：**

> [!abstract] Serenity/JS 测试自动化系统的三层
> | 层 | 职责 |
> |---|---|
> | **Specification layer**（规格说明层） | **负责捕获干系人认为重要的工作流、业务规则与使用示例**。**它是测试自动化系统与"验收被测系统功能的人"之间的接口。** 虽然 Serenity/JS 允许我们用 **Mocha、Jasmine、Playwright** 等流行 test runner 来实现该层，**但使用 Cucumber 让我们更容易捕获关于某个特性业务上下文的附加信息**；它还**通过提供一种便捷方式让规格说明用英语之外的语言表达（如法语、西班牙语、德语），提升了自动化测试的可及性（accessibility）** |
> | **Domain layer**（领域层） | **使用来自 Integration layer 的代码与 Serenity/JS Screenplay Pattern API，并引入额外的抽象来建模"完成 Specification layer 中表达的工作流所需的确切活动"。** 它还**负责把业务含义赋予低层活动序列**（第 15 章会看到） |
> | **Integration layer**（集成层） | **架起业务领域与技术领域之间的桥梁。它把 Domain layer 中表达的 actor 活动翻译成与被测系统特定外部接口的确切低层交互。** 这包括**与测试工具的集成、识别可交互元素、准备测试数据、测试报告**等等 |

> [!note] 分层架构的本质原则与价值（p382–383）
> - **原则：任何给定层的元素只依赖同一层的其他元素，或直接位于其下层的元素。**
> - **价值：每一层专门处理测试自动化系统的某一个方面；这种专门化让每个方面的设计更有内聚性，也让这些设计更容易理解。**

> [!warning] 常见设计错误（p383）
> **在许多测试套件中常见的设计错误是跳过 Domain layer，直接在 Specification layer 里调用低层集成 API（如 Selenium WebDriver API）。** 这**把 Specification layer 与特定于接口的交互和工具绑死**，并**成为引入 blended testing 或可复用测试代码等更高级技术的障碍**。
>
> 为了帮你更好地理解这种分层在实践中如何运作，**我们将继续用由外向内（outside-in）的方式，把 Journey Map 上的第一个工作流变成一套可执行规格说明，然后再谈如何把它们演化成一个测试自动化系统。**

> [!info] 建议复习原书图表：第 383 页 - 图 14.15
> **核心结论：基于 Serenity/JS 的典型测试自动化系统的分层及其内容。**
> - **Specification layer**：**描述工作流、场景与业务规则的 feature 文件**；**调用领域层代码的 step definition 库**；
> - **Domain layer**：**描述与系统交互的 persona 的 Actors**；**以业务领域为中心的、建模 actor 活动的 tasks**；
> - **Integration layer**：**Serenity/JS Screenplay Pattern API**；**特定于接口的客户端库**；**报告库**。

##### 14.2.2 Using actors to link the layers of a test automation system（p383）

> [!note] Actors 是连接各层的纽带（p383）
> **Screenplay Pattern 以"actor 为达成目标所需执行的任务"来建模被测系统的预期行为**，它**深深嵌入在 Serenity/JS 的设计哲学以及基于该框架的可执行规格说明与测试自动化系统中**。
> **Actors 代表与被测系统交互的外部用户、系统与流程。** 而**从设计分层测试自动化系统的视角看，有意思的是：actors 也是连接所有这些层的纽带——他们执行活动、并提供把 Selenium WebDriver 或 HTTP 客户端等低层集成工具抽象掉的 abilities。**
>
> **与 Serenity BDD 类似，在 Serenity/JS 中我们也用 Cast 的概念来告诉框架要启用哪些 actor**（更技术地说，**我们告诉 Serenity/JS 用哪个实现了 cast 接口的工厂类来配置 actors**）。

**泛型 Cast（所有 actor 都一样）**（Listing 14.1，p384，原样保留）：

```typescript
import { BeforeAll, AfterAll } from '@cucumber/cucumber'
import { configure, Cast } from '@serenity-js/core'
import { BrowseTheWebWithPlaywright } from '@serenity-js/playwright'
import * as playwright from 'playwright'
let browser: playwright.Browser
BeforeAll(async () => {     
  browser = await playwright.chromium.launch({    
    headless: true,
  })
    
  configure({                   
    actors: Cast.whereEveryoneCan( 
      BrowseTheWebWithPlaywright.using(browser),   
    ) 
  })
})
AfterAll(async () => {    
  await browser.close()
})
```

> [!note] 代码解读（p384）
> - **用 `BeforeAll` 建立框架**（**确保我们配置 Serenity/JS actors 恰好一次，且在任何测试场景运行之前**）；
> - **实例化浏览器或其他依赖**；
> - **配置 Serenity/JS**；
> - **用合适的 abilities 把 actors 与集成库关联起来**；
> - **用 `AfterAll` 释放任何依赖**。
>
> Listing 14.1 使用了名为 **Playwright** 的 web 集成库，并**依赖 Serenity/JS 的 Playwright 集成模块提供 Screenplay Pattern 的 ability——`BrowseTheWebWithPlaywright`**。**这个 ability 是 Playwright 的一层包装，并围绕其 API 提供了一层抽象。**
>
> **Serenity/JS 提供了若干 web 集成模块，提供包装 Playwright、WebdriverIO、Selenium WebDriver 等流行集成工具的 abilities。更重要的是，它们还提供一致的 Screenplay Pattern 风格编程接口，使你的测试场景可以在当前与未来的 web 集成工具之间移植。**

##### 14.2.3 Using actors to describe personas（p384）

在 Flying High Airlines 应用的例子里，**我们希望 actors 代表不同的 persona，具有不同的用户详情与不同的认证凭据**。这意味着**Listing 14.1 中那个"假设所有 actor 都一样"的 Cast 泛型实现就不够用了**。在这种稍微复杂一点的情况下，**我们可以给 Serenity/JS 提供一个自定义的 Cast 实现**（Listing 14.2，p385，原样保留）：

```typescript
import { BeforeAll, AfterAll } from '@cucumber/cucumber'
import { 
  Actor, configure, Cast, TakeNotes, Notepad
} from '@serenity-js/core'
import {
  BrowseTheWebWithPlaywright, PlaywrightOptions
} from '@serenity-js/playwright'
import { CallAnApi } from '@serenity-js/rest'
import * as playwright from 'playwright'
class Actors implements Cast {
  constructor(
    private readonly browser: playwright.Browser,   
    private readonly options: PlaywrightOptions,
  ) {
  }
  prepare(actor: Actor): Actor {
    return actor.whoCan(         
      
      BrowseTheWebWithPlaywright.using(this.browser, this.options),
      
      CallAnApi.at(this.options.baseURL),
      
      TakeNotes.using( 
        Notepad.with<TravelerNotes>({
          travelerDetails: TravelerDetails.of(actor.name),
        }),
      ),
    );
  }
}
BeforeAll(() => {
  // ... initializing the browser omitted for brevity
  configure({
    actors: new Actors(browser, {      
      baseURL: 'http:/ /localhost:3000/') 
    })
  })
})
```

> [!note] 三种 ability（p385–386）
> 1. **`BrowseTheWebWithPlaywright`**——与 Listing 14.1 相同；
> 2. **`CallAnApi`**——由 **Serenity/JS REST 模块**提供，**是 HTTP 客户端的一层包装**，**将帮助我们在第 15 章与 REST API 交互**；
> 3. **`TakeNotes`**——**接收一个 notepad（记事本），其中保存 actors 在执行"注册账户"或"登录"等活动时将使用的初始数据**。**除了读取这个初始状态，actors 还可以在测试场景过程中用他们的记事本记录感兴趣的信息以供后续使用。**
>
> 代码解读：**依赖与配置通过构造函数注入**；**actors 可以有多个 abilities**；**用自定义 Actors 类替代泛型 Cast**。

**TravelerNotes**（Listing 14.3，p386，原样保留）：

```typescript
export interface TravelerNotes {
    travelerDetails: TravelerDetails
}
```

**TravelerDetails 工厂类**（Listing 14.4，p386，原样保留）：

```typescript
export abstract class TravelerDetails {
  title: string;  
  firstName: string;      
  lastName: string;
  email: string;          
  password: string;
  address: string;        
  country: string;
  seatPreference: 'window' | 'aisle';
  static of(actorName: string): TravelerDetails {
    return {
      title: 'Mx',    
      firstName: actorName,  
      lastName: 'Traveler',
      email: `${ actorName }.Traveler@example.org`,
      password: 'P@ssw0rd',            
      address: '35 Victoria Street, Alexandria', country: 'Australia',
      seatPreference: 'window'
    }    
  }
}
```

> [!note] 说明（p386）
> - **actor 的个人详情（由 `TravelerDetails` 描述）正是把 actor 与其应代表的 persona 关联起来的东西。** 虽然这些信息**可以从 JSON 或 CSV 文件、甚至数据库中读取**，但**为了演示"动态生成"的模式，这里用一个简单的工厂类**。
> - **TypeScript 结构化类型系统（structural type system）**：调用静态方法 `TravelerDetails.of(actorName)` 返回的是**一个带有 firstName、lastName、email、password 等字段的普通 JavaScript 对象**。**值得注意的是，这个返回的对象与 `TravelerDetails` 抽象类的接口兼容，尽管它并不继承自它。**
>   **这能成立是因为 TypeScript 使用结构化类型系统（`http://mng.bz/m2wM`），字段类型相同的对象被认为是兼容的，即便它们并不继承同一个基类。**
>   **这与 Java 不同——Java 的标称类型系统（nominal type system）使枚举这类结构更合适**（见第 11 章）。（原书脚注 a：Benjamin J. Evans and David Flanagan, *Java in a Nutshell*, 6th edition, O'Reilly Media, Inc., 2014, chapter 4。）

#### 14.3 Capturing business context in the Specification layer（p387）

> [!abstract] Specification layer 的定位
> **Specification layer 充当测试自动化系统与其受众（负责规定被测系统预期行为的人）之间的人性化接口。**
> **使用 Cucumber.js 这样的工具，让我们可以轻松地用业务词汇表达场景，并用额外的上下文来丰富它们**——这通常包括**一个特性背后的动机**，甚至**指向外部文档、图表等的超链接**。

> [!tip] 可及性（accessibility）（p387）
> 此外，**Gherkin（Cucumber 的语言）支持用英语之外的 70 多种语言表达测试场景**（`https://cucumber.io/docs/gherkin/languages/`），**包括西班牙语、法语、德语、日语、阿拉伯语**。**这是一个值得记住的重要特性，因为它可以极大地提升我们的场景对非英语母语者的可及性，并帮助他们保持参与。**

> [!tip] 可理解性（comprehensibility）（p387）
> 除可及性外，**另一个大幅提升业务受众参与场景创建与评审之可能性的重要因素是可理解性**。**由于我们的目标受众通常只有非常有限的时间来评审测试场景并给出反馈，确保这些场景简洁、只突出直接影响结果的重要步骤就很重要。**
>
> **帮助我们创建这类场景的一个好办法，是确保场景的步骤与 Journey Map 上的高层任务相对应。**

**正面场景**（Listing 14.5，p388，原样保留）——**只用两个步骤**，对应图 14.12 中"注册"与"登录"两个高层任务：

```gherkin
Feature: Sign up
  Customers must sign up to the Frequent Flyer program to book flights
  that earn them Frequent Flyer points.
  Rule: Registered Frequent Flyer account is required to use the system
    Scenario: Sign up using valid traveler details
      When Tracy signs up using valid traveler details
      Then she should be able to sign in
```

**负面场景**（Listing 14.6，p388，原样保留）——**最多四个步骤**（图 14.10 中提到：旅客试图用已被注册的邮箱地址注册）：

```gherkin
Feature: Sign up
  # ...
  
  Rule: Duplicate usernames are not allowed
    Scenario: Sign up using duplicate email address
      Mike Smith is an existing Frequent Flyer member.
      His wife Jenny Smith does not have a Frequent Flyer account.
      Given Mike has signed up using the following details:
        | email | smiths@example.org |
       When Jenny tries to sign up using:
        | email | smiths@example.org |
       Then she should be advised of an error: "Email exists"
        And she should be presented with an option to reset password
```

> [!note] 要点（p388）
> **Listing 14.5 与 14.6 中的两个场景都只突出影响最终结果的重要步骤，并使用场景描述与 Rule 名称形式的元数据提供额外上下文。**
>
> **在幕后，Cucumber feature 文件中捕获的每个高层步骤，都对应 Journey Map 上的一个（或最多几个）高层任务，而每个任务由一个 Screenplay Pattern task 表示。** 下面我们看 Cucumber 步骤与 Screenplay 任务之间的这个映射是如何完成的。
>
> **与 Cucumber JVM 类似，Cucumber.js 也用 step definition 的概念把场景步骤（如 "When Tracy signs up using valid traveler details"）映射到执行与被测系统必要交互的可执行代码。**

**step definition 示例**（Listing 14.7，p389，原样保留）：

```typescript
// "When Tracy signs up using valid traveler details"
When('{actor} signs up using valid traveler details', (actor: Actor) =>     
  actor.attemptsTo(                                                         
    SignUp.using(                                                           
      notes<TravelerNotes>().get('travelerDetails')                         
    ),
    VerifySubmission.succeededWith('registered successfully')
  ));
```

> [!note] 逐行解读（p389）
> 1. **我们使用一个 Cucumber 表达式**（`https://github.com/cucumber/cucumber-expressions`）**来定义 Cucumber 用来把场景步骤匹配到我们 step definition 的模式**。Cucumber 还会**把 `{actor}` 这个 token（称为 Cucumber expression parameter）替换成一个 Serenity/JS actor**——这要感谢**自定义 Cucumber 表达式参数类型定义**。
> 2. 接着我们用 **`actor.attemptsTo(…activities: Activity[])`** API **在 Cucumber 步骤与一串 Screenplay Pattern 任务之间建立映射**——**这告诉 actor 它应该执行哪些活动来完成这一步**。
> 3. 我们通过静态工厂方法 **`SignUp.using`** 实例化一个自定义任务 `SignUp`（第 15 章会详细研究）。
> 4. 我们用**一条关于 `travelerDetails` 的 note** 给 `SignUp` 任务提供参数——**这条 note 从 actor 的记事本中取出执行注册任务所需的数据**（该构造首次见于 Listing 14.2）。
> 5. 最后，我们提供**另一个自定义任务来校验表单提交是否成功**。

> [!info] 建议复习原书图表：第 389 页 - 图 14.16
> **核心结论：一个场景步骤被转换并映射到 Screenplay Pattern 任务。** 三步转换：
> ① 场景步骤 `"When Tracy signs up using valid traveler details"` **匹配 step definition 中的 Cucumber 表达式** `"{actor} signs up using valid traveler details"`；
> ② **`{actor}` 参数通过自定义 Cucumber 表达式参数类型转换成一个 Serenity/JS Actor 实例**：
> ```typescript
> defineParameterType({
> name: 'actor',
> regexp: /[A-Z][a-z]+/,
> transformer: (name: string) =>
> actorCalled(name),
> });
> ```
> ③ **step definition 主体把步骤映射到 Screenplay 任务**：
> ```typescript
> (actor: Actor) =>
> actor.attemptsTo(
> SignUp.using(
> notes<TravellerNotes>().get('travellerDetails')
> ),
> ConfirmSubmission.succeededWith('registered successfully'),
> )
> ```
> （注：图注中写的是 `ConfirmSubmission...`，正文中是 `VerifySubmission.succeededWith(...)`——**原文前后不一致**，照抄并标注。）

**用代词引用最近使用的 actor**（Listing 14.8，p390，原样保留）：

```typescript
Then('{pronoun} should be able to sign in', async (actor: Actor) => {
    const details = notes<TravelerNotes>().get('travelerDetails')
    await actor.attemptsTo(
        SignIn.using(details.email, details.password),
    )
})
```

> [!note] 说明（p390）
> **由于把 `SignIn` 任务想成只需要两个参数（邮箱与密码）更自然，Listing 14.8 中提取了一个变量 `travelerDetails` 来避免代码重复，然后把所需参数逐个传给该任务。**
>
> **你可能已经注意到，`SignUp` 与 `SignIn` 这些高层任务还没实现。** 事实上，**在使用 Serenity/JS 时，一个常见做法是：设计任何这类自定义的、领域特定的任务，与设计测试自动化系统其余部分的方式完全相同——从外向内（outside-in）**。

**Cucumber 参数类型与 Serenity/JS actors**（原书侧栏，p390，原样保留）：

```typescript
import { defineParameterType } from '@cucumber/cucumber'
import { actorCalled, actorInTheSpotlight } from '@serenity-js/core'
defineParameterType({
    name: 'actor',
    regexp: /[A-Z][a-z]+/,
    transformer: (name: string) => actorCalled(name)
})
defineParameterType({
    name: 'pronoun',
    regexp: /he|she|they|his|her|their/,
    transformer: () => actorInTheSpotlight()    
})
```

> [!note] 说明（p390）
> - **默认情况下，Cucumber.js 无法解释我们 step definition 中的 `{actor}` 与 `{pronoun}` token，因为它们不属于其标准词汇表。** 要扩展它，需要**定义自定义参数类型**（`http://mng.bz/5meD`）。
> - **自定义参数类型 `{actor}` 让 Cucumber.js 调用 Serenity/JS 的 API `actorCalled(name)`**：**该方法取回已实例化的 actor，或实例化一个新的，并把它传给我们实现的 Cast 接口**——在那里 **actor 被配置上 abilities 与 Notepad 的初始状态**。
> - **另一个自定义参数类型 `{pronoun}` 只是取回最近被访问过的 actor。**
> - **注意：这些正则表达式适用于用英语表达的场景，若要支持你与受众可能想用的其他语言，需要相应调整。**

> [!abstract] 由外向内的一致性（p390–391）
> **正如我们为业务受众的阅读体验优化 Cucumber 场景一样，我们也为我们自定义的 Serenity/JS 任务优化阅读体验，并降低技术受众的认知负荷。**
> **这种贯穿测试自动化系统所有层的、一致的由外向内做法**，**让我们的代码不只更易读、易懂、易维护；它还有助于提升内聚、降低耦合，并让代码更容易复用**（第 15 章讨论实现 Domain layer 时会详谈）。

**异步 step definition 的实现模式**（原书侧栏，p391）

> [!note] 前提
> **Serenity/JS 全面拥抱 JavaScript 的异步特性，因此框架提供的所有 API 默认都是异步的。**
> **这在实践中的含义是：`actor.attemptsTo(...)` API 返回一个 Promise（`http://mng.bz/69p6`）。这个 Promise 需要被返回给任何调用 Serenity/JS 代码的 test runner（本例中是 Cucumber.js），以便它能正确同步其执行。**

| 模式 | 适用 | 示例 |
|---|---|---|
| **箭头函数表达式**（`http://mng.bz/o5wv`） | **简单的、只需调用一次 `actor.attemptsTo(...)` 的 step definition** | `Given('{actor} has signed up', (actor: Actor) => actor.attemptsTo(/* activities */) )` —— **这种最简、无花括号的箭头函数帮助我们避开等价但冗长得多的传统匿名函数的语法噪音**：`Given('{actor} has signed up', function (actor: Actor): Promise<void> { return actor.attemptsTo(/* activities */) })` |
| **async/await**（`http://mng.bz/new4`） | **更复杂的 step definition（多个 actor、或引入额外变量）** | 见下方代码 |

```typescript
// When Alice sends a message "hello!" to Bob
When('{actor} sends a message {string} to {actor}', 
  async (sender: Actor, messageText: string, receiver: Actor) => {
    await sender.attemptsTo(
      SendMessage.with(messageText).to(receiver.name)
    )    
    await receiver.attemptsTo(
      Ensure.that(Messages.received(), contain(messageText)),
    )
  } 
)
```

> **第二种模式要求函数使用 `async` 关键字、必须有花括号，并且函数体内任何异步调用都要使用 `await` 关键字。**

#### 第 14 章 Summary（p392）

- **Journey Mapping 是一种可视化技术，帮助建立"系统所支撑工作流"的心智模型，并把它们与外部 actor 及其目标关联起来。**
- **Journey Mapping 可用于识别待用自动化测试演练的候选工作流，并影响"先做哪些"。**
- **Specification layer 是测试自动化系统的顶层**，**负责捕获干系人认为重要的工作流、业务规则与使用示例**，并且**应当用干系人能理解、读起来舒服的语言来表达**。
- **Domain layer 是测试自动化系统的中间层**，**建模完成 Specification layer 中所表达工作流所需的确切活动**；**基于 Serenity/JS 的测试自动化系统用 Screenplay Pattern API 来建模 actors 执行的任务。**
- **Integration layer 是测试自动化系统的底层**，**架起业务领域与技术领域之间的桥梁**：**把 Domain layer 中表达的 actor 活动翻译成与被测系统特定外部接口的确切低层交互，并管理这些接口的低层客户端**（如 HTTP 客户端或 web 浏览器驱动）。
- **一个端到端测试场景执行一个完整的工作流，但不必针对一个完整组装并部署好的系统来运行。**
- **按规则拆分（Splitting by rule）帮助我们避免大批量的测试自动化工作，并允许我们一次一个业务规则地自动化场景。**
- **Serenity/JS Screenplay Pattern 任务可以被参数化，以支持工作流中的变体。**
- **Actors 使用 Notepad 与 `TakeNotes` ability 来管理场景相关数据。**
- **所有 Serenity/JS API 都与原生 JavaScript Promise 兼容，并为语言的异步特性提供一流支持。**
- **在本章的仓库中试验这套测试自动化系统，可以学到更多。**

### 第 15 章 Portable test automation with Serenity/JS（p393）

> [!abstract] 第 15 章主线
> 第 14 章学了**遵循分层架构模式如何支持你设计可扩展的测试自动化系统**，以及**引入 Specification layer 如何帮你捕获业务上下文及其规则、工作流与场景，以及与系统交互的 actors 和他们试图达成的目标**。
> **本章继续探索"给测试自动化系统的架构分层"这一思路**：我们会研究**如何在测试自动化代码中反映来自业务领域的概念与词汇**，以及**哪些模式能帮助我们让实现聚焦于建模业务流程、并把较低层的测试集成工具抽象掉**。
>
> 本章覆盖（原书 "This chapter covers"）：
> - Designing the Domain layer of a test automation system
> - Design patterns supporting portable test automation
> - Leveraging non-UI interactions with blended testing
> - Test code encapsulation and reuse patterns
>
> **在我们的探索中，我们会识别能让测试代码可移植（portable）的 Serenity/JS API**。你还会看到**带着可移植性来设计，如何帮助你创建可在不同上下文中复用、并能扩展支持不只项目内多个测试套件、还有组织内多个团队的可复用测试代码**。
>
> 本章示例测试自动化系统可在本书 GitHub 仓库找到，也可从 Manning 网站下载。

#### 15.1 Designing the Domain layer of a test automation system（p394）

> [!note] 对比两种系统（p394）
> **典型的企业系统负责表现业务领域的概念：关于业务状况的信息。但更重要的是，它负责确保任何通过其外部接口与它交互的外部 actor，都按照其业务规则、并遵循受支持的用例来交互。** 例如航班预订系统会**建模航班、航班时刻表、预订等业务领域概念**，**存储业务状况信息**（当前有哪些航班及其详情），并**确保外部 actor（如旅客）不会预订过去日期的票或不存在的航班**（那违反其业务规则）。
>
> **而测试自动化系统的目的，是帮助把被测系统引导演化到这一阶段**：**验证其实际行为的正确性，并确保它需要遵守的业务规则得到遵守。**
>
> 为有效做到这一点，**测试自动化系统必须与被测系统交互，模拟外部 actor 的活动，并验证被测系统如何响应**。这类交互通常**通过被测系统暴露的外部接口**实现（Web UI、移动应用、或 REST 等编程式 API）。**但是，把外部接口本身当作我们验收测试的主题是一个错误**（那会有别的测试来做）——**外部接口是测试自动化系统与被测系统所实现业务逻辑交互的手段，是测试得以与业务领域概念交互的"门"。**
>
> **注意这与真实外部 actor 感知我们企业系统接口的方式相似：旅客使用 Web UI 的原因是为了订机票，而不是为了跟 UI 交互而交互。**

> [!abstract] Domain layer 的职责（p394）
> **由于测试自动化系统是为模拟外部 actor 的活动而开发的，其 Domain layer 聚焦于建模这些活动，并把业务领域含义赋予它们。**
> **就像在现实世界中，我们不会把真实旅客执行的活动理解成一串无意义的点击；我们的验收测试也不应该。** 一个真实的旅客会**搜索航班、调整出发日期、填写注册表、挑最便宜的航班**等等。
>
> **当然，那些更高层活动由更低层活动组成，更低层活动又由更更低层活动组成，一直到最低层的、特定于接口的交互**——如点击按钮、往表单字段输入值、或发送 HTTP 请求。**尽管如此，那些低层活动只是实现细节，是更重要的 what（做什么）的 how（怎么做），以及更加重要的 why（为什么）。**

##### 15.1.1 Modeling business domain tasks（p394）

**为了在 why、what、how 之间实现平滑过渡，我们需要把较高层任务逐步分解成较低层任务，一次一层抽象。**

以"注册"任务为例（第 14 章图 14.12 已可视化，此处在**图 15.1** 中带更多细节重复）：

> [!info] 建议复习原书图表：第 395 页 - 图 15.1
> **核心结论：通过 Web UI 注册的任务，当三个子任务全部成功完成时，允许旅客进入 sign-in 工作流；根据所提供的旅客详情不同，执行该任务会导致正面或负面的场景后果。**
> - **Task**：`1. Sign up via Web UI`；**Subtasks**：`1.1 Locate registration form`、`1.2 Fill out registration form`、`1.3 Submit registration form`
> - **Task argument（任务实参）**：`Valid traveler details` / `Invalid traveler details`；**Task parameter（任务形参）**：`Traveler details`
> - **Scenario**：`Sign up using valid traveler details`（Positive scenario）/ `Sign up using invalid traveler details`（Negative scenario）
> - **Positive scenario consequences**：`=> Account created`、`=> Sign-in allowed`
> - **Negative scenario consequences**：`=> Account not created`、`=> Sign-in not allowed`、`=> Actor advised what details to correct`
> - **Next workflow enabled upon success or prevented upon failure**：`2. Sign in`

> [!note] 关键观察与函数式类比（p396）
> **如图 15.1 所示，影响"注册"任务结果的唯一因素是 actor 提供了什么样的旅客详情**：**提供有效详情 → 任务成功；提供无效详情 → 任务失败。**
>
> **如果我们用函数式编程的类比，把"注册"任务想成一个函数，那么"旅客详情"是这个函数的一个参数（parameter），而"有效或无效旅客详情的具体实例"则是函数实参（argument）。** 这个区分在下一节讨论如何实现 Serenity/JS Screenplay Pattern 任务时会派上用场。

##### 15.1.2 Implementing business domain tasks（p395）

**与 Serenity BDD 一样，定义自定义 Serenity/JS Screenplay Pattern 任务最简单的方式是使用 `Task.where` API。** 其签名：

```typescript
Task.where(description: string, ...activities: Activity[]): Task
```

> [!note] 两个有趣的性质（p396）
> 1. **它使用 rest 参数语法**（见 MDN "Rest Parameters"：`http://mng.bz/neK2`）**接受一个或多个 "activities"**，这让**从子任务或 interaction 快速组合出任务**变得容易。
> 2. **如果省略 activities，该方法产生的 Task 对象在被 actor 执行时会抛出 `ImplementationPendingError`，而 Serenity/JS 会把发生这种错误的场景报告为 pending implementation（待实现）。**
>    **这是定义"我们还不确定如何实现"的空任务的一种简单方式，并让测试执行报告指出它们在我们的测试场景中的位置。**

Listing 15.1 实现"注册"任务及其三个子任务（p396，原样保留）：

```typescript
import { Task } from '@serenity-js/core'
const LocateRegistrationForm = () =>
    Task.where('#actor locates registration form')
const FillOutRegistrationForm = (travelerDetails: TravelerDetails) =>
    Task.where('#actor fills out registration form')
const SubmitRegistrationForm = () =>
    Task.where('#actor submits registration form')
const SignUp = (travelerDetails: TravelerDetails) =>
    Task.where('#actor signs up',
        LocateRegistrationForm(),
        FillOutRegistrationForm(travelerDetails),
        SubmitRegistrationForm(),
    )
```

> [!note] 说明（p397）
> - 这里**用箭头函数表达式**（你在 14.3 节首次遇到）**定义产生各任务的函数**；**它们都省略了子任务列表，因此会被报告为待实现**。
> - 我们还定义了**产生"注册"任务的函数，它接受一个旅客详情的任务参数**（详见 Listing 14.4）。
> - **即便我们的任务还没做任何有意义的事，它们已经帮我们捕获了业务领域概念与词汇**（如 traveler details、signing up）。**这种用业务领域词汇命名任务的模式，有助于建立业务人员与技术人都共享的一致术语与统一语言（ubiquitous language）**（原书脚注 1：**Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley Professional, 2003, pp. 32–35**）。
> - **即便只有这个初级实现，也让我们能继续用由外向内（outside-in）的方式实现测试自动化系统**——特别是**我们已经可以把 Listing 15.1 的任务接入 Cucumber step definition**：

```typescript
When('{actor} signs up using following details:',
    (actor: Actor, data: DataTable) =>
        actor.attemptsTo(
            SignUp(data.rowsHash()),
        )
);
```

> [!tip] 抽象层次原则（p397）
> **在这个抽象层次上，我们尽量避免在任务名中使用任何特定于集成接口的词汇**；**Listing 15.1 中"注册"任务的实现对技术受众与非技术受众都仍然完全可以理解。**
> **下一步是再深入一层抽象，研究 how——让任务执行与被测系统的真实交互的方式。**

##### 15.1.3 Composing interactions into tasks（p397）

> [!note] 概念（p397）
> **与 Serenity BDD 类似，一个 Serenity/JS 任务要向被测系统提供刺激，就需要委托给一个 interaction。**
> **Serenity/JS interactions 是直接调用 actor abilities 上方法的低层活动**；**那些方法进而调用低层的、特定于外部接口的集成工具**，如 web 浏览器驱动或 HTTP 客户端。
>
> **Serenity/JS 集成模块，如 `@serenity-js/web`（`https://www.npmjs.com/package/@serenity-js/web`）与 `@serenity-js/rest`（`https://www.npmjs.com/package/@serenity-js/rest`），提供了几十个这样的低层 interaction。** 本节你会看到如何把它们组合成有意义的任务。

Listing 15.2 "找到注册表单"任务——由"导航到首页"与"点击写着 Register 的按钮"两个 interaction 组合而成（p398，原样保留）：

```typescript
import { Task } from '@serenity-js/core'
import { Click, Navigate } from '@serenity-js/web'
const LocateRegistrationForm = () =>
    Task.where(`#actor locates the registration form`,
        Navigate.to('/'),
        Click.on(Form.buttonCalled('Register')),
    )
```

> [!note] 要点（p398）
> - **Listing 15.2 中用于点击与导航的 interaction 来自 Serenity/JS Web 模块。这个模块对所用的低层集成工具是不可知（agnostic）的。**
>   更具体地说，**它提供了一层一致的抽象，与 Playwright、WebdriverIO、Selenium WebDriver 配合都一样好用——尽管当直接使用这些 web 浏览器集成工具时，它们提供的接口与编程模型各不相同。**
> - 另一点值得注意：**那个叫 `Form` 的自定义辅助类**，它**让识别 Flying High Airlines 应用用户界面的表单字段变得更容易**。我们会在 15.2 节讨论实现 Integration layer 时详细研究它。

##### 15.1.4 Using an outside-in approach to enable task substitution（p398）

> [!tip] 由外向内的额外好处：任务替换（task substitution）
> **在讨论实现 Integration layer 之前，让我们指出由外向内做法的又一个好处**：**从外部 actor 的视角定义验收测试任务，并按"它们帮助达成的业务领域目标"来命名任务，而不是按它们怎么做来命名。**
>
> **当被一致地使用时，这种由外向内的做法使得"用一个任务替换另一个任务而不影响依赖它的测试"成为可能**——当然，**前提是这些任务达成同一个目标**。

例如：**用两个 interaction 定义"找到注册表单"任务是正确的**（一个导航到首页、一个点击注册按钮，如 Listing 15.2）；**但定义一个替代实现、用单个"直接导航到注册页"的 interaction 也可以接受**——它**达成同一个目标，但会快一点**（Listing 15.3，p398–399，原样保留）：

```typescript
import { Task } from '@serenity-js/core'
import { Navigate } from '@serenity-js/web'
const LocateRegistrationForm = () =>
  Task.where(`#actor locates the registration form`,
      Navigate.to('/register'),
  )
```

> [!note] 同时保留多个替代实现（p399）
> **但有些场景可能要求我们不只是为了性能之类的原因把一种实现整体替换成另一种，而是同时保留同一个任务的多个替代实现**——**典型情况是我们需要表示"达成同一目标的不同手段"。**
>
> 在这些情况下，**把某个任务的多个替代实现归到同一个类里、并以该任务帮助达成的目标命名这个类，会很有用**。本例中这个类可以叫 **`LocateRegistrationForm`**，**其方法名指出各替代实现的差异所在**（例如 **`LocateRegistrationForm.viaHomePage`** 或 **`LocateRegistrationForm.viaDirectNavigation`**）。

Listing 15.4（p399，原样保留）：

```typescript
import { Task } from '@serenity-js/core';
import { Click, Navigate } from '@serenity-js/web';
export class LocateRegistrationForm {
    static viaHomePage = () =>
        Task.where(`#actor locates registration form via home page`,
            Navigate.to('/'),
            Click.on(Form.buttonCalled('Register')),
        );
    static viaDirectNavigation = () =>
        Task.where(`#actor registration form via direct navigation`,
            Navigate.to('/register'),
        );
}
```

> **"用一个达成同一目标的任务替换另一个"这个 idea 在所有抽象层次上都成立，并且是 blended testing（混合测试）的基础——我们接下来就讨论它。**

##### 15.1.5 Leveraging non-UI interactions with blended testing（p398）

> [!warning] 前提（p398）
> **虽然 Serenity/JS 提供了大量机制让与 web 界面交互更容易，但总值得记住：一般而言，与 web UI 交互往往比直接与这些 UI 所使用的后端服务交互要慢得多、也更棘手。**
> 本节我们看 **blended testing（混合测试）**：**在同一个场景中与被测系统的不同外部接口交互，以发挥各自的强项。**

> [!note] 两种外部接口（p399–400）
> **一个基于 web 的系统通常提供至少两类主要的外部接口：web UI 与基于 HTTP 的编程式 API（如 REST 或 GraphQL）。**
> **由于 web UI 是为"人与之交互的体验"而优化的，它们常常应用一些用户体验模式，这些模式会让自动化测试难以与之交互**：
> - **一份冗长的保险理赔表单可能被拆到许多页面上**，以帮助用户搞清楚自己在流程中的位置；
> - **一个在线支付系统可能引入人为延迟**，让用户觉得交易"花了更长时间"因此更安全；
> - **UI 使用动画让交互更有吸引力**也很常见；等等。
>
> **以上每一种模式都会增加自动化测试与 UI 交互所需的时间。**

> [!tip] Flying High 的例子（p400）
> **在 Flying High Airlines 应用中，每个旅客都需要注册账户才能使用系统。当然，让自动化测试至少填写一次基于 web 的注册表、以确保注册流程对用户按预期工作，是完全合理的。但是，为了做测试数据准备，而在测试套件的每一个场景里都这么做，则是浪费。**
>
> **更好的做法是利用你在图 14.11 中可能还记得的注册 API。用后端 API 注册测试用户账户，会大幅加快那些"需要已注册账户、但并不在意该账户如何被创建"的 UI 测试场景。**

**一个很好用的简单约定**（p400）：

| 关键词 / 语态 | 含义 | 示例 |
|---|---|---|
| **`When` + 主动语态** | 用于**需要演示某一步是怎么做的**步骤 | `When Tracy signs up` |
| **`Given` + 被动语态** | 用于**只关心某事已被完成的**步骤 | `Given Tracy has signed up` |

> 按此约定，下面的步骤描述的是一个**前置条件**，**并不关心 Tracy 是怎么注册的，只要她已经注册了**：
> ```gherkin
> Given Tracy has signed up
> ```
> 而下面这个描述**一个动作**并用主动语态表达的步骤，**演示了我们想要演示的那部分场景**：
> ```gherkin
> When Tracy signs up
> ```

**由于这些步骤用两种语法语态表达，在实现其 step definition 时很容易区分**——**它们用不同的 Cucumber 表达式来匹配步骤**。**前置条件步骤可以委托给"用编程式 API 注册 actor"的任务，而动作步骤则委托给"通过 web 界面注册 actor"的任务**（p400–401，原样保留）：

```typescript
Given('{actor} has signed up', (actor: Actor) =>
    actor.attemptsTo(
        SignUp.viaApiUsing(
            notes<TravelerNotes>().get('travelerDetails'),
        ),
    ))
```

```typescript
When('{actor} signs up', (actor: Actor) =>
    actor.attemptsTo(
        SignUp.using(
            notes<TravelerNotes>().get('travelerDetails'),
        ),
    ))
```

Listing 15.5 `SignUp` 任务的两个变体（p401，原样保留）——**`SignUp.viaApiUsing(travelerDetails)` 使用 `@serenity-js/rest` 模块提供的 HTTP interaction**：

```typescript
import { Answerable, QuestionAdapter, Task } from '@serenity-js/core'
import { Send, PostRequest } from '@serenity-js/rest'
import { Ensure, equals } from '@serenity-js/assertions'
class SignUp {
  using =(travelerDetails: QuestionAdapter<TravelerDetails>) =>
    Task.where(`#actor signs up`,
      LocateRegistrationForm(),
      FillOutRegistrationForm.using(travelerDetails),
      SubmitRegistrationForm(),
    )
  viaApiUsing = (travelerDetails: QuestionAdapter<TravelerDetails>) =>
    Task.where(`#actor signs up (via API)`,
      Send.a(PostRequest.to('/api/auth/register')
          .with(travelerDetails)),
      Ensure.that(LastResponse.status(), equals(201)),
    )
}
```

> [!tip] 没有现成 API 时怎么办（p401）
> **值得注意的是，并非所有系统都提供可供测试自动化随时使用的 HTTP 或类似 API。** 在这些情况下，**值得考虑创建测试专用的编程式 API，来帮助完成测试专用的任务**——例如**注册测试账户、准备测试数据、或访问那些通过用户界面拿不到的被测系统状态信息**。

**System-level tests versus component tests（系统级测试 vs 组件测试）**（原书侧栏，p401）

> **在决定测试自动化方案时考虑 blended testing 这类模式时，同样重要的是要考虑：为了让测试提供有意义的结果、并让我们对"某特性按预期工作"有足够信心，系统需要被组装到什么程度。**
>
> **一个常见的错误是：只针对部署到类生产环境的、完整组装的系统来执行所有验收测试。**
> **一个好的替代方案是：对那些不需要整个系统都在场的场景，限制其组装层次**——因此**它们可以针对连接到 mock web services 的 web UI 来执行**，或**针对用 Storybook、Playwright Component Tests 这类工具渲染出来的单个 web UI 组件来执行**。

##### 15.1.6 Using tasks as a mechanism for code reuse（p401）

> [!abstract] 复用的原理（p401–402）
> **由于"找到注册表单"所需的活动被封装在单个任务里，任何其他依赖它的任务（如"注册"任务）都不必关心其实现细节，只需知道它能帮 actor 达成"找到注册表单"这个小目标。**
> **当然，如果需要区分两种找表单的方式，我们可以轻松地把它们捕获成两个独立的任务（如 Listing 15.4）。**
>
> **这种"聚焦于用不同抽象层次的任务来建模验收测试"的设计方法，让我们的代码更容易理解。当这些任务的名字使用我们受众所用的同一套领域特定词汇时，我们的代码甚至对不习惯编程或测试自动化的受众也变得可理解。**
>
> **此外，任务让我们的代码更容易复用**：**一个"注册"任务可以被插入任何需要已注册用户的的工作流，而任何复用该任务的测试都不必关心那个用户是如何找到注册表的、甚至不必关心他到底有没有用过 web 浏览器。** 对我们的测试自动化系统中**只需要复用工作流的一部分**的其他部分（也许是**为了模拟错误条件**）来说，也是如此。

**重复邮箱场景**（Listing 15.6，p402，原样保留；最初见 Listing 14.6）：

```gherkin
Feature: Sign up
  Rule: Duplicate usernames are not allowed
    Scenario: Sign up using duplicate email address
      Mike Smith is an existing Frequent Flyer member.
      His wife Jenny Smith does not have a Frequent Flyer account.
      Given Mike has signed up using the following details:
        | email | smiths@example.org |
       When Jenny tries to sign up using:
        | email | smiths@example.org |
       Then she should be advised of an error: "Email exists"
```

> [!note] 说明（p403）
> **第一步，我们希望名叫 Mike 的 actor 拥有一个已注册的 Frequent Flyer 账户，以便在下一步验证"不允许重复邮箱地址"这条业务规则在 Jenny 试图用同一邮箱注册时得到遵守。**
>
> 原书 NOTE：**虽然从技术上讲，我们可以让两个 actor 的 traveler notes 里定义相同的邮箱地址、且在 feature 文件里完全不提它，但在场景本身中突出这个地址，能更好地把要点讲清楚，并把读者的注意力吸引到这个关键细节上。**

Listing 15.1 中定义的"注册"任务**已经接受一个 `TravelerDetails` 任务参数**，因此**看起来很适合在重复邮箱场景中复用**：

```typescript
const SignUp = (travelerDetails: TravelerDetails) =>
    Task.where('#actor signs up',
        LocateRegistrationForm(),
        FillOutRegistrationForm(travelerDetails),
        SubmitRegistrationForm(),
    )
```

已有的 Cucumber step definition 也允许把场景中用 data table 定义的旅客详情传给该任务：

```typescript
When('{actor} signs up using following details:',
    (actor: Actor, data: DataTable) =>
        actor.attemptsTo(
            SignUp(data.rowsHash()),
        )
)
```

> [!warning] 问题（p403）
> **然而，我们当前的 step definition 要求一次性提供全部旅客详情。这不理想**，因为**那会严重地把 feature 文件弄乱、分散读者对重要细节的注意，更不用说在需要相同配置的多个场景之间会造成数据重复**：
>
> ```gherkin
>     Scenario: Sign up using valid traveler details
>       When Tracy signs up using following traveler details:
>         | firstName      | Tracy                          |
>         | lastName       | Traveler                       |
>         | email          | Tracy.Traveler@example.org     |
>         | password       | P@ssw0rd                       |
>         | title          | Mx                             |
>         | address        | 35 Victoria Street, Alexandria |
>         | country        | Australia                      |
>         | seatPreference | window                         |
>       Then she should be able to sign in
> ```

> [!tip] 更好的三点做法（p404）
> 从**代码复用**与**可读性**两个角度看，更好的做法是：
> 1. **给每个 actor 提供一份描述其应代表的 persona 的数据集**；
> 2. **实现我们的 Cucumber step definition，使其在调用任务时把这个默认数据集作为任务实参注入**；
> 3. **在需要模拟错误条件的场景中，部分地覆盖该默认数据集。**

第 1 点通过**给每个 actor 一个 `TakeNotes` ability** 来实现（你首次见 14.2.3 节）——必要的 cast 配置在此重复（p404，原样保留）：

```typescript
class Actors implements Cast {
  constructor(
    private readonly browser: playwright.Browser,
    private readonly baseURL: string,
  ) {
  }
  prepare(actor: Actor): Actor {
    return actor.whoCan( 
      BrowseTheWebWithPlaywright.using(this.browser, {
        baseURL: this.baseURL
      }),
      
      CallAnApi.at(this.baseURL),
      
      TakeNotes.using(
        Notepad.with<TravelerNotes>({
          travelerDetails: TravelerDetails.of(actor.name),
        }),
      ),
    );
  }
}
```

**`TravelerDetails` 类**（最初见 Listing 14.4）**根据 actor 的名字动态生成有效的旅客详情**，**这帮助我们不必在 feature 文件里显式指定它们**（p404–405，原样保留）：

```typescript
export abstract class TravelerDetails {
  title: string;     
  firstName: string;      
  lastName: string;  
  email: string;          
  password: string;  
  address: string;        
  country: string;   
  seatPreference: string;
  static of(actorName: string): TravelerDetails {
    return {
      title: 'Mx',    
      firstName: actorName,  
      lastName: 'Traveler',
      email: `${ actorName }.Traveler@example.org`,
      password: 'P@ssw0rd',            
      address: '35 Victoria Street, Alexandria', country: 'Australia',
      seatPreference: 'window'
    }    
  }
}
```

> [!warning] 需要一处改动：`QuestionAdapter`（p405）
> **然而，要把来自 actor 记事本的旅客详情用作我们 Cucumber step definition 中的任务实参，我们需要对当前实现做一个改动。**
> **现在我们的任务接受的是一个静态、同步的 `TravelerDetails` 数据结构：**
> ```typescript
> const SignUp = (travelerDetails: TravelerDetails) => Task
> ```
> **虽然在所有数据都已预先知道并提供的情况下这足够了，但这个签名与从 Notepad 返回的数据不兼容**——因为**记事本使用动态且异步的数据结构，以便你用一致的 API 同时处理静态与动态/懒加载的数据结构**。为此，**记事本会创建一个叫做 `QuestionAdapter` 的代理对象来包装返回的数据结构**。这要求我们**把任务签名改为**：
> ```typescript
> import { QuestionAdapter, Task } from '@serenity-js/core'
> const SignUp = (travelerDetails: QuestionAdapter<TravelerDetails>) => Task
> ```
>
> **方便的是，所有内置 Serenity/JS Screenplay API 都接受静态与动态参数。** 签名更新后，我们就可以定义一个"用记事本中的信息注册旅客"的 Cucumber 步骤（p405，原样保留）：

```typescript
When('{actor} signs up using valid traveler details', (actor: Actor) =>
    actor.attemptsTo(
        SignUp.using(
            notes<TravelerNotes>().get('travelerDetails')
        ),
    ));
```

也可以定义一个**部分覆盖默认详情**以支持模拟错误条件的步骤。这里用 **`Question.fromObject`** API——**它允许我们合并静态、动态或部分动态的数据结构，并产生一个 `QuestionAdapter`**（p406，原样保留）：

```typescript
import { Actor, Question } from '@serenity-js/core'
import { When, DataTable } from '@cucumber/cucumber'
When('{actor} tries to sign up using:', (actor: Actor, data: DataTable) =>
    actor.attemptsTo(
        SignUp.using(
            Question.fromObject<TravelerDetails>(
                notes<TravelerNotes>().get('travelerDetails'),
                data.rowsHash() as Partial<TravelerDetails>,
            )
        )
    ));
```

> [!tip] 价值（p406）
> **正如你所见，参数化的任务为代码复用提供了极佳的机制，而任务实参则为在测试所演练的工作流中引入变体提供了便捷方式。**
>
> **此外，`QuestionAdapter` API 允许我们引用被代理对象的字段与方法，并像处理常规静态数据结构那样使用它。我们引用的任何字段也会被递归地包装成这样的代理对象，从而提供一致的编程模型。**
>
> 这意味着我们可以**简单地定义"填写注册表"任务**，只引用旅客详情的相关部分并传给子任务（p406，原样保留）：

```typescript
export const FillOutRegistrationForm =
  (travelerDetails: QuestionAdapter<TravelerDetails> | TravelerDetails) =>
    Task.where(`#actor fills out the registration form`,
      SpecifyEmailAddress(travelerDetails.email),
      SpecifyPassword(travelerDetails.password),
      SpecifySalutation(travelerDetails.title),
      SpecifyFirstName(travelerDetails.firstName),
      SpecifyLastName(travelerDetails.lastName),
      SpecifyHomeAddress(travelerDetails.address),
SpecifyCountryOfResidence(travelerDetails.country),
SpecifySeatPreference(travelerDetails.seatPreference),
ToggleNewsletterSubscription.off(),
ToggleTermsAndConditions.on(),
) 
```

**Implementing similar Cucumber steps（实现相似的 Cucumber 步骤）**（原书侧栏，p406–407）

> **在寻找代码复用的机会时，重要的是同时寻找我们已经写过与将要写的代码和 step definition 之间的相似点与差异点。**
> 例如，"使用非默认邮箱地址注册"这一步是用 data table 定义的：
> ```gherkin
>   Given Mike has signed up using the following details: 
>        | email | smiths@example.org |
> ```
> 它看起来与我们已有的步骤非常相似：
> ```gherkin
>   When Tracy signs up using valid traveler details
> ```
> **虽然这个新步骤要求 actor 使用非默认邮箱地址，所有其他详情（如 first name、last name、seat preference）都应保持默认值。**
>
> **你可能还注意到，我们的新步骤使用的是 Cucumber data table（`http://mng.bz/vXV4`），而不是更传统的内联指定步骤参数的方式**（如 `Given Mike has signed up using email address of "smiths@example.org"`）。
> **使用 data table 的原因是：它让我们在需要时也能轻松改动其他默认参数，并且可以同时指定多个覆盖值，而不必为每个覆盖值定义一个单独的 Cucumber 步骤。**
>
> ```gherkin
>   Given Mike has signed up using the following details:
>     | firstName      | Michael            |
>     | seatPreference | aisle              |
>     | email          | smiths@example.org |
> ```
>
> **用 data table 而不是内联步骤参数，让这个步骤更灵活**，因为**我们可以根据场景覆盖不同的详情，而不必创建超出必要的更多 Cucumber step definition。**

##### 15.1.7 Implementing verification tasks（p406）

> [!question] 尚未讨论的一面
> **自动化测试中我们还没讨论的一个方面是：如何让它们验证"系统的实际状态是否是我们在场景某个阶段所期望的状态"。**
> **与 Serenity BDD 类似，Serenity/JS 也提供了一个与 Screenplay Pattern 兼容的断言库来帮助做到这一点，它作为 `@serenity-js/assertions` 模块的一部分提供**（`https://www.npmjs.com/package/@serenity-js/assertions`）。

以重复邮箱场景为例（图 15.2）：

> [!info] 建议复习原书图表：第 408 页 - 图 15.2
> **核心结论：重复邮箱场景中显示的错误消息是一个 toast（一条简短的、临时性的通知），在 actor 提交表单时显示，并在之后不久消失。** 这种用户体验设计意味着，要验证显示给 actor 的提示（错误消息的文本），我们必须做四件事（见下）。

由于消息会淡入淡出，要验证它需要做四件事（p407–408）：

1. **触发错误状态**——提交一个含系统中已存在邮箱地址的注册表。**可以用我们的 `SignUp` 任务，用一个包含重复邮箱地址的 `TravelerDetails` 实参来参数化它**；
2. **等待错误消息出现在屏幕上**（**在一段短动画之后**）；
3. **验证消息文本符合我们的预期**；
4. **最后，通过消除（dismiss）该消息，避免被迫等待过渡动画。**

toaster 组件生成的 HTML 结构（p408，原样保留）：

```html
<div class="ngx-toastr toast-error">
    <div class="toast-message">
        Email exists, please try another name
    </div>
</div>
```

> [!note] Page Element（页面元素）（p408–409）
> **Serenity/JS 用 page element 的概念来表示测试场景与之交互的 web 元素。一个 page element 用一个元素选择器标识**（如 `By.css`、`By.xpath` 等），**并可选地给定一个自定义描述，用于报告与该元素的交互。** 可以这样定义表示 toaster 消息的 page element（p409，原样保留）：

```typescript
import { By, PageElement } from '@serenity-js/web'
const ToasterMessage = () =>
    PageElement.located(By.css(`.ngx-toastr > .toast-message`))
        .describedAs('toaster message')
```

> 原书 NOTE：**虽然 Serenity/JS 的 `By` 选择器被设计成提供与你在 Selenium WebDriver 等框架中熟悉的"观感"相似的东西，但它们是集成工具不可知的。这意味着无论你决定使用哪种底层集成工具，都可以使用同样的 page element 定义。**（15.2.2 节会详细研究这个设计。）

要实现的最后一个场景步骤：

```gherkin
Then she should be advised of an error: "Email exists"
```

需要的 API：**`Wait.until`**（让 actor 等到给定期望被满足）、**`Ensure.that`**（验证 toaster 消息的文本是否是预期的）、**`Click.on`**（消除该消息）。

**写法一：直接在 step definition 里用这些 API**（p409，原样保留）：

```typescript
import { Actor, Wait } from '@serenity-js/core'
import { Click } from '@serenity-js/web'
import { Ensure, includes, isPresent, not } from '@serenity-js/assertions'
Then('{pronoun} should be advised of an error: {string}',
  (actor: Actor, expectedMessage: string) =>
    actor.attemptsTo(
      // wait for the message to appear
      Wait.until(ToasterMessage(), isPresent()),
      // verify the message
      Ensure.that(Text.of(ToasterMessage()), includes(expectedMessage)),
      // dismiss the message
      Click.on(ToasterMessage()),
      // wait for the message to disappear
      Wait.until(ToasterMessage(), not(isPresent())),
  )
)
```

> [!warning] 这能工作，但远不理想（p410）
> **它违反了我们在 14.2.1 节讨论过的设计原则：Specification layer 的组件（Cucumber step definition）不应直接调用 Interface-specific 的 Integration layer 的组件（低层 web interaction）。**
>
> **为避免违反该原则，我们可以遵循 15.1.3 节讨论过的同一模式：把低层 interaction 组合成更高层、业务领域特定的验证任务。** 改进后的实现可以是：

```typescript
Then('{pronoun} should be advised of an error: {string}', 
  (actor: Actor, expectedMessage: string) =>
    actor.attemptsTo(
      VerifySubmission.failedWith(expectedMessage),
  )
)
```

> [!tip] 收益（p410）
> - **这类更高层、业务领域特定的验证任务，为在代码中反映业务特定概念提供了很好的方式**——**比较一下"确认提交失败并带有所期望的消息"与"等待、检查、点击、等待"这一串低层交互，哪个更清晰。**
> - **把断言（`Ensure.that`）与任何相关的同步语句（`Wait.until`）组合成更高层任务的另一个优势是：它为跨 Cucumber 步骤与其他任务的代码复用提供了便捷机制。**
> - 此外，**我们可以应用 Listing 15.4 首次出现的那个模式，把某个验证任务的各种变体归到一个类里**。于是我们得到一个表示"验证提交"任务的高层类，带有验证成功与验证失败两种变体：

```typescript
class VerifySubmission {
  static succeededWith(expectedMessage: string): Task {
    /* … */
  }
  static failedWith(expectedMessage: string): Task {
    /* … */
  }
}
```

把它接入"用有效详情注册"的步骤（p410，原样保留）：

```typescript
When('{actor} signs up using valid traveler details', 
  (actor: Actor) =>
    actor.attemptsTo(
      SignUp.using(
        notes<TravelerNotes>().get('travelerDetails')
      ),
      VerifySubmission.succeededWith('registered successfully'),
    )
)
```

也可以在 Listing 15.6 中检查显示给用户错误消息的步骤里使用失败变体（p411，原样保留）：

```gherkin
Then she should be advised of an error: "Email exists"
```

```typescript
Then('{pronoun} should be advised of an error: {string}', 
  (actor: Actor, expectedMessage: string) =>
    actor.attemptsTo(
      VerifySubmission.failedWith(expectedMessage),
    )
)
```

> [!note] 设计理由（p411）
> **毕竟，显示给用户的错误消息构成了与客户业务沟通的重要组成部分，所以把围绕它们的验收标准提升到 Specification layer 是有用的。**

Listing 15.7 验证注册表单提交成功/失败的任务的完整实现（p411–412，原样保留）——**成功与失败两个变体都由三个子任务组成：验证消息、验证其通知状态（表现为加到组件上并影响其颜色的 CSS class）、以及消除它**：

```typescript
import {
  Ensure, equals, includes, isPresent, not
} from '@serenity-js/assertions';
import { Task, Wait } from '@serenity-js/core';
import { Click, Text } from '@serenity-js/web';
import { Toaster } from './Toaster;'
export class VerifySubmission {
  static succeededWith(expectedMessage: string) {
    return Task.where(`#actor confirms successful form submission`,
      VerifySubmission.hasMessage(expectedMessage),
      VerifySubmission.hasStatus('success'),
      VerifySubmission.dismissMessage(),
    );
  }
  static failedWith(expectedMessage: string) {
    return Task.where(`#actor confirms failed form submission`,
      VerifySubmission.hasMessage(expectedMessage),
      VerifySubmission.hasStatus('error'),
      VerifySubmission.dismissMessage(),
    );
  }
  private static hasMessage(message: string) {
    return Task.where(`#actor confirms notification includes ${ message }`,
      Wait.until(Toaster.message(), isPresent()),
      Ensure.that(Text.of(Toaster.message()), includes(expectedMessage)),
    );
  }
  private static hasStatus(status: 'success' | 'error') {
    return Task.where(`#actor confirms form submission ${ status }`,
      Wait.until(Toaster.message(), isPresent()),
      Ensure.that(Toaster.status(), equals(status)),
    );
  }
  private static dismissMessage() {
    return Task.where(`#actor dismisses the message`,
      Wait.until(Toaster.message(), isPresent()),
      Click.on(Toaster.message()),
      Wait.until(Toaster.message(), not(isPresent())),
    );
  }
}
```

> [!note] 三点观察（p412）
> 1. **来自 Serenity/JS Assertions 模块的期望（如 `isPresent()`、`equals()`、`includes()`）是互相兼容的，可以既与同步语句（`Wait.until`）又与验证语句（`Ensure.that`）一起使用。** **Serenity/JS 在框架的各个部分都使用这一模式，以便在"需要根据某个期望是否被满足来做决定"时提供一致的编程体验。** 正如你将在 15.2 节看到的，**期望也是 Serenity/JS Page Element Query Language 的基础**，它**为你提供了一种可移植的方式来识别感兴趣的页面元素**。
> 2. **Serenity/JS 的同步语句（如 `Wait.until(value, expectation)` 或 `Wait.for(duration)`）属于 Serenity/JS Core 模块，并不与 web 测试绑定。** 这意味着**你可以用它们来持续轮询一个 REST API，直到它返回符合你期望的响应**——**在测试异步处理数据的批处理系统时，这个模式很有用**。
> 3. **Listing 15.7 引用了一个叫 `Toaster` 的类**（表示 toaster 组件），**它的两个公开方法 `Toaster.message` 与 `Toaster.status` 分别表示该组件可交互的元素 / 关于它的信息**。**这个类叫做 Lean Page Object（精益页面对象）**，**在实现可移植的基于 web 的验收测试时，这个模式会很重要，因为它帮助架起业务 Domain layer 与 Integration layer 之间的桥梁。**（下面接着讨论。）
>
> [!warning] 原文排版/命名不一致
> - import 行 `import { Toaster } from './Toaster;` 缺少右引号；
> - `hasMessage(message: string)` 内部使用的是 `expectedMessage`（应为 `message`）；
> - Listing 15.6 中场景重复出现时少了 `And she should be presented with an option to reset password` 这一步。
> 照抄原文并标注。

#### 15.2 Designing a portable Integration layer（p412）

> [!abstract] Integration layer 的职责（p412–413）
> **测试自动化系统的 Integration layer 负责把它与被测系统的外部接口集成起来**——这些接口通常涉及 **web 界面、移动应用、或 REST/GraphQL 等编程式 API**。
> **但除了被测系统之外，测试自动化系统还需要与它的测试执行环境、测试基础设施集成；而且可能有点反直觉的是，还要与执行测试并分析其结果的人与流程集成。**
> 本节讨论与这些集成相关的一些常见挑战，并提出能帮助你在项目中克服它们的解决方案。

##### 15.2.1 Writing portable tests for the web interfaces（p412）

> [!warning] Web 测试的挑战（p412）
> **基于 web 的测试可以说是最具挑战性的集成测试类型之一。** 部分原因是**被测范围往往很广**（尤其是基于工作流的验收测试）；**也往往很深**，因为**并非每个系统都允许其用户界面层与后端组件隔离地测试**，这**可能导致这些后端组件造成干扰或管理开销**。

> [!warning] 工具互不兼容（p413）
> 除此之外，**各种流行的 web 测试集成工具——Selenium WebDriver、WebdriverIO、Puppeteer、Playwright、Cypress——尽管各自都很棒，但每一种都使用不同的编程模型与不同的 API。这种跨工具的不兼容性，使得为一种测试集成工具写的测试代码无法用于另一种。**
>
> **这种不兼容性在我们希望测试代码能在"一个典型系统所拥有的各种测试套件之间"可移植时，也会成为问题**：
> - 例如，**我们可能想用 Playwright 来实现 UI 组件测试**，与**在隔离环境中运行的 UI widget** 交互；
> - **我们也可能想用 Playwright 作为冒烟测试（针对已部署系统执行的基本工作流测试，确保关键特性按预期工作）的集成工具**。**这个工具选择往往很合适**，因为 **Playwright（`https://playwright.dev/`）提供快速执行、良好的开发者体验，并支持现代渲染引擎**。
> - **然而，一个典型的基于 web 的系统（尤其在较大的组织中）需要支持的不只是现代渲染引擎，还包括一些以前的版本。由于这不是 Playwright 支持的用例，这意味着对于那些高层的、以跨浏览器兼容性为重点的测试，我们需要使用不同的集成工具。**
> - **许多组织还投资了内部或第三方的 Selenium grid，以集中管理测试中使用的 web 浏览器。在这些情况下，像 Selenium WebDriver 或 WebdriverIO 这样的集成工具更合适**——因为**得益于它们对 WebDriver 协议（`https://www.w3.org/TR/webdriver/`）的原生支持，它们为在远程 web 浏览器 grid 上运行跨浏览器测试提供了出色支持。**

> [!tip] 解决方案：抽象层（p413）
> **正如你可能已经猜到的，与其编写大量各自绑死在特定测试集成工具上的测试套件，一种可移植得多的设计是在集成工具与测试自动化系统其余部分之间引入一个抽象层。**
> **这个抽象层能让我们的代码跨较低层集成工具可移植，从而允许为给定上下文选择最合适的集成工具。** 在我们的例子里，**我们可以用 Playwright 做组件测试、用 WebdriverIO 做跨浏览器测试，而不必改动测试代码**（**同时使用 Playwright 与 WebdriverIO 的演示见本章代码仓库：`http://mng.bz/49Yj`**）。
>
> **在较低层集成工具与测试自动化系统其余部分之间引入抽象层，还能帮我们避免集成工具锁定（lock-in）。** **这对拥有数百或数千个测试的大型软件项目尤为重要**，因为**它缓解了"某个集成工具的维护者停止支持它"这一场景的风险**（原书脚注 2：**广受欢迎的 Angular Protractor 就是这种情况——它在 2020 年收到最后一次提交，并随着预计 2023 年夏发布的 Angular v16 正式结束生命周期**：`https://blog.angular.io/the-state-of-end-to-end-testing-with-angular-d175f751cb9c`）。**这是因为：一个为可移植性而设计的 Integration layer，让我们可以切换到另一种集成工具，而不必重写已有的所有测试。**
>
> **不过，要让 web Integration layer 可移植，它需要把底层测试集成工具抽象掉，并提供一套能在各种实现之间一致、可靠地使用的编程模型与 API。** 下面我们看 Serenity/JS 提出的可移植性机制，以及如何用它们让你的测试自动化系统与集成工具无关。

##### 15.2.2 Identifying page elements（p414）

**Serenity/JS web 模块（`https://serenity-js.org`）提供用于与 web 界面交互的 Screenplay Pattern API。** 其**与定位 web 元素相关的主要抽象**有四个：

| 抽象 | 说明 |
|---|---|
| **`Page`** | 建模**一个 Web 浏览器标签页** |
| **`PageElement`** | 建模**单个 web 元素**（`http://mng.bz/Qnzv`） |
| **`PageElements`** | 建模**一组 web 元素的集合**，并提供 **Page Element Query Language** API（见 15.2.6 节） |
| **`By` selector** | 提供**围绕"用 CSS 或 XPath 查询定位感兴趣元素"的通用抽象** |

> [!note] 要点（p414）
> **虽然 Serenity/JS 的 `By` 选择器实现（如 `By.css`、`By.deepCss`、`By.xpath`、`By.id`）被设计成给用过基于 Selenium WebDriver 框架的开发者提供熟悉的观感，但它们每一个都是集成工具不可知的。**
> **这意味着无论你用哪种集成工具，它们的工作方式都一样，因为 Serenity/JS 会在内部把这些选择器翻译成等价的工具特定版本。**

toaster widget 在注册成功时显示消息（图 15.3）。它生成的 HTML（Listing 15.8，p415，原样保留）——**与 15.1.6 节你已熟悉的几乎相同，只是这里 widget 呈现的是成功消息，表现为容器元素上的 `toast-success` CSS class**：

```html
<div class="ngx-toastr toast-success">
    <div class="toast-message">
        User: alice@example.org registered successfully
    </div>
</div>
```

> [!info] 建议复习原书图表：第 414 页 - 图 15.3
> **核心结论：toaster widget 显示一条确认注册成功的消息。**（成功时容器 class 为 `toast-success`，失败时为 `toast-error`。）

**Serenity/JS 提供两种主要方式来标识一个特定的 web 元素**（如 toast-message）：

**方式一：用相对于当前浏览上下文（浏览器标签页或其中的 frame）的 `By` 选择器**（p415，原样保留）：

```typescript
import { By, PageElement } from '@serenity-js/web'
const ToasterMessage = () =>
    PageElement.located(By.css(`.ngx-toastr > .toast-message`))  
        .describedAs('toaster message')
```

**方式二：相对于另一个包含它的元素来描述该 page element**（p415，原样保留）：

```typescript
import { By, PageElement } from '@serenity-js/web'
const Toaster = () =>                            
    PageElement.located(By.css(`.ngx-toastr`))  
        .describedAs(`toaster`)
const ToasterMessage = () =>
    PageElement.located(By.css(`.toast-message`))    
        .of(Toaster())             
        .describedAs('message')
```

> [!info] 图注要点（p415）
> - **CSS selector 标识元素**；
> - **父 page element / 子 page element**；
> - **`.of(...)` 在子元素与父元素之间建立关系**。

> [!tip] 链式组合的两种用途（p415）
> **你可以把这两种方法结合起来，动态地定义一条 `PageElement` 对象链，或组合不同类型的选择器。** 这在以下情况特别有用：
> 1. **某个 web 元素可能在给定页面上出现多次，我们需要根据其包含元素来区分各个实例**；
> 2. **宿主元素只有在运行时才知道，我们需要动态注入它**：
>
> ```typescript
> import { By, PageElement } from '@serenity-js/web'
> const Toaster = () =>                            
>     PageElement.located(By.css(`.ngx-toastr`))                           
>         .describedAs(`toaster`)
> const ToasterMessage = () =>
>     PageElement.located(By.css(`.toast-message`))                        
>         .of(Toaster())
>         .describedAs(‘message')
> const NotificationsSection = () =>
>     PageElement.located(By.id(`notifications`)   
>       .describedAs(`notifications section`)
> const SpecificMessage = ToasterMessage()
>     .of(NotificationsSection())        
> ```
>
> **当然，逐个定义每个 page element 很快就会变得笨重，所以我们接下来看一些结构型设计模式，帮我们把 page element 组织成表示 widget 或 widget 集合的类。**
>
> [!warning] 原文排版问题
> `PageElement.located(By.id(`notifications`)` 缺少右括号；`.describedAs(‘message')` 使用了弯引号。照抄原文并标注。

##### 15.2.3 Implementing Lean Page Objects（p416）

> [!note] 经典 Page Object 的两大职责（回顾第 11 章 11.3 节）（p416）
> 1. **提供一种定位感兴趣的 web 元素的方式**；
> 2. **建模某个 web 页面或 widget 上可用的交互**。
>
> **由于 Serenity/JS 遵循你在第 12 章学到的 Screenplay Pattern，该框架鼓励你把焦点放在与被测系统交互的 actors 上，并用 tasks 与 interactions 等概念来描述这些 actors 如何达成其目标。** 这意味着**在这个世界里，表示 web widget 的对象角色被简化了**：**Serenity/JS 的 Lean Page Objects 不再同时建模结构与行为，而是只有单一职责——提供关于该 widget 的信息。**

Listing 15.9 表示 toaster widget 的 Lean Page Object（p416–417，原样保留）：

```typescript
import { By, CssClasses, PageElement } from '@serenity-js/web'
import { QuestionAdapter } from '@serenity-js/core'
export class Toaster {
    private static component = () =>
        PageElement.located(By.css(`.ngx-toastr`))
            .describedAs('toaster')
    static message = () =>
        PageElement.located(By.css(`.toast-message`))
            .of(Toaster.component())  
            .describedAs('message')
    static status = () =>
        CssClasses.of(Toaster.component())   
            .filter(cssClass => cssClass.startsWith('toast-'))   
            .map(cssClass => cssClass.replace('toast-', ''))
            .slice(0, 1)[0]
            .describedAs('toaster status') as QuestionAdapter<string>   
}
```

> [!note] 关键转换（p416）
> **你还可以在这里看到 `CssClasses.of(pageElement)` API 产生的 `QuestionAdapter` 如何让我们把"CSS class"这个低层概念，转换成"widget 的 success 或 error 状态"这个有意义得多的概念。**
>
> 图注要点：**`PageElement` 相对于另一个 page element 定位**；**`QuestionAdapter` 包装一个 CSS class 数组**；**对异步返回值执行被代理的操作**；**用于报告的自定义描述**。

##### 15.2.4 Implementing Companion Page Objects（p417）

> [!note] 背景（p417）
> **尽管 Screenplay Pattern 最初是作为 Page Objects Pattern 的替代方案被提出的**（原书脚注 3：**Antony Marcano, Andy Palmer, John Ferguson Smart, and Jan Molak, "Page Objects Refactored: SOLID Steps to the Screenplay Pattern", 2016, `https://dzone.com/articles/page-objects-refactored-solid-steps-to-the-screenp`**），**但同时应用两个模式的学习成果可能是有益的**——**特别是在设计与 UI widget 库共享的测试代码时**。

> [!tip] Companion Page Object 的做法（p417）
> - **为了让开发者更容易发现与某个 widget 相关的测试代码，我们可以创建测试专用的 companion（伴随）Page Object，与 widget 一起放在同一个模块中发布。**
> - **这类 companion Page Object 提供与该 widget 交互并返回其状态信息的测试方法。**
> - 此外，**我们可以重构 Listing 15.9 的原始代码，让宿主元素由调用方注入，使设计更灵活**。
>
> **如下实现看起来与常规 Page Object 相似。但重要的区别在于：companion Page Object 的所有方法都返回 tasks 与 question adapters，以便把它们的结果轻松组合成更高层的类型。**

Listing 15.10（p417–418，原样保留）：

```typescript
import { By, Click, CssClasses, PageElement } from '@serenity-js/web'
import { QuestionAdapter, Task, Wait } from '@serenity-js/core'
import { isPresent, not } from '@serenity-js/assertions'
export class Toaster {
  constructor(private readonly hostElement: QuestionAdapter<PageElement>) {}
  message = () =>
    PageElement.located(By.css(`.toast-message`))
      .of(this.hostElement).describedAs('message');
  status = () =>
    CssClasses.of(this.hostElement)
      .filter(cssClass => cssClass.startsWith('toast-'))
      .map(cssClass => cssClass.replace('toast-', ''))
      .slice(0, 1)[0]
      .describedAs('toaster status') as QuestionAdapter<string>
  dismissMessage = () =>
    Task.where(`#actor dismisses the message`,
      Wait.until(this.message(), isPresent()),
      Click.on(this.message()),
      Wait.until(this.message(), not(isPresent())),
    )
}
```

##### 15.2.5 Implementing portable interactions with Page Elements（p418）

> [!warning] Simon Stewart（Selenium WebDriver 的创造者）的名言（p418）
> **"If you have WebDriver APIs in your test methods, you're doing it wrong."**
> **他指出的是：在测试中直接调用你的 web 界面集成工具的底层 API，会让那些测试变得脆弱、难以维护。**
>
> **他提出的解决方案是：应用那些能帮助封装此类低层 API 调用、并把它们藏在领域友好抽象之后的设计模式**（我们在第 11 章看过若干这样的模式）。
> **Serenity/JS 把"抽象低层 API 调用"这个思路又推进了一步——它让你能通过提供一套标准化的 web interaction 接口，把整个 web 界面集成工具抽象掉**（**同时在需要时仍允许访问底层 API**）。
> **这在实践中的含义是：由于 Serenity/JS 充当了围绕 Selenium WebDriver、WebdriverIO、Playwright 等较低层集成工具的抽象层，你的测试可以对这些工具之间细微的与不那么细微的差异都保持不可知，同时仍与它们全部兼容。**

> [!note] `@serenity-js/web` 提供的内容（p418）
> - **Interactions**：`Navigate.to(url)`、`Click.on(element)`、`Scroll.to(element)`、`Enter.the(value).into(input)` 等；
> - **Questions**：`Text.of(element)`、`Value.of(input)`、`CssClasses.of(element)` 等——**与 interaction 一样，这些 API 提供了集成工具不可知的方式，通过 web 界面获取系统状态信息**。
>
> **Serenity/JS 的 web interaction 与 question 是为与你在 15.2.2 节学到的 `PageElement` 对象做函数式组合而设计的**（p419，原样保留）：

```typescript
Click.on(Toaster.message())
```

```typescript
Text.of(Toaster.message())
```

```typescript
Ensure.that(Toaster.message(), isPresent())
Ensure.that(Text.of(Toaster.message()), includes('registered 
➥ successfully'))
```

> **注意：就像 `PageElement` API 返回 `QuestionAdapter<PageElement>` 一样，`Text.of` API 返回 `QuestionAdapter<string>`，两者都与验证任务 `Ensure` 兼容。**

##### 15.2.6 Using Page Element Query Language to describe complex UI widgets（p418）

> [!question] 挑战（p418–419）
> **自动化与复杂 web 界面交互的测试时，一个特别的挑战是找到正确的选择器，使我们能唯一标识感兴趣的可交互元素——理想情况下，是那种不必随着 web UI 每次最微小的变化而改动的选择器。**
> **如你在第 10 章所见，Selenium 等工具提供了 `By.id`、`By.css`、`By.xpath` 等一些基本定位策略。由于 Serenity/JS Web 模块是围绕 Selenium WebDriver、WebdriverIO、Playwright 等 web 集成工具的抽象层，它也支持这些基本定位策略。**
> **除此之外，它还提供了一个集成工具不可知的 Page Element Query Language（页面元素查询语言），在与更复杂的 web 界面打交道时很有用。**

> [!info] 建议复习原书图表：第 419 页 - 图 15.4 / 第 420 页 - 图 15.5
> - **图 15.4 核心结论：Flying High 账户注册表单**（用流行的 **Angular Material** 框架 `https://material.angular.io/` 构建）。
> - **图 15.5 核心结论：Flying High 账户注册表单中的一个表单字段 widget**（带 label 的 mat-form-field）。

> [!note] 设定（p419）
> **让我们暂时假设我们的 web UI 没有任何测试友好的 HTML 标识符（如 `data-test-id` 属性），因此我们需要根据其 `<label>` 元素的文本来找到 input 元素。虽然理想情况下你应该能够修改被测系统的界面来添加这些友好的测试标识符，但这未必总是可能或可取的。**

该 widget 生成的 HTML 结构（p421，原样保留；**去掉了一些与本例无关的 CSS class**）：

```html
<mat-form-field>
    <div class="mat-form-field-wrapper">
        <div class="mat-form-field-flex">
            <div class="mat-form-field-infix">
                <input name=”email”>
                <span>
                    <label for="email" aria-owns="email">
                        <mat-label>Email</mat-label>
                    </label>
                </span>
            </div>
        </div>
        <div>
            <mat-error>Please enter your email</mat-error>
        </div>
    </div>
</mat-form-field>
```

> 可用浏览器开发者工具查看（**用 Chrome DevTools 检查元素：`https://developer.chrome.com/docs/devtools/open/`**）。

**第一步：定义如何识别"表单字段"**。本例中，用 angular material 生成的表单字段 widget 使用自定义 HTML 标签 **`mat-form-field`**。我们**用你在 15.2.2 节首次遇到的 `PageElements` API，把所有带该标签名的 page element 定义为表单字段**（p421，原样保留）：

```typescript
import { PageElements, By } from '@serenity-js/web'
class Form {
    public static fields = () =>
        PageElements.located(By.css('mat-form-field'))
            .describedAs('form fields')
    // ...
}
```

**第二步：描述如何识别单个 label**——angular material UI 用另一个自定义 HTML 标签 **`mat-label`** 渲染它（p421，原样保留）：

```typescript
import { PageElement, By } from '@serenity-js/web'
class Form {
    public static label = () =>
        PageElement.located(By.css('mat-label'))
            .describedAs('label')
    // …
}
```

**第三步：定义 `Form.fieldCalled(name)`**——**用 Page Element Query Language 找到具有期望 label 文本的表单字段**（p422，原样保留）：

```typescript
import { Text } from '@serenity-js/web'
import { isPresent, equals } from '@serenity-js/assertions'
class Form {
    private static fieldCalled = (name: string) =>
        Form.fields()
            .where(Form.label(), isPresent())         
            .where(Text.of(Form.label()), equals(name))   
            .first()  
    // ...
}
```

> [!note] 图注要点（p422）
> **该 Page Element Query Language 依赖于你用来定义断言、同步与流程控制子句的同一套期望（expectations），并且你可以用自己的期望与 question 来扩展它。**
> - **查找"有 label 的"字段**；
> - **查找"label 文本等于期望文本"的字段**；
> - **返回第一个满足我们期望的元素**。

**找到正确的字段后，引用它的 `<input>` 元素就变得很简单**——可以用你在 15.2.2 节认识的 `.of` API（p422，原样保留）：

```typescript
class Form {
    // ...
    static inputFor = (name: string) =>
        Form.input()
            .of(Form.fieldCalled(name))
            .describedAs(`the "${ name }" field`)
}
```

**有了 `Form` 类提供的便捷方式来识别感兴趣的字段，像 `SpecifyEmailAdress` 这样的任务就变成了简单的一行**（p422，原样保留）：

```typescript
export const SpecifyEmailAddress = (emailAddress: Answerable<string>) =>
    Task.where(`#actor specifies their email address`,
        Enter.theValue(emailAddress).into(Form.inputFor('Email')))
```

> [!warning] 原文拼写
> `SpecifyEmailAdress` 应为 `SpecifyEmailAddress`（正文中的拼写与代码清单不一致）。照抄原文并标注。

Listing 15.11 使用 Page Element Query Language 的完整 `Form` 类（p422–423，原样保留）：

```typescript
import { matches, includes, isPresent } from '@serenity-js/assertions'
import { By, PageElement, PageElements, Text } from '@serenity-js/web'
export class Form {
    static buttonCalled = (name: string) =>
        Form.buttons()
            .where(Text, includes(name))
            .first()
            .describedAs(`the "${ name }" button`)
    static inputFor = (name: string) =>
        Form.input()
            .of(Form.fieldCalled(name))
            .describedAs(`the "${ name }" field`)
    static errorMessageFor = (name: string) =>
        Text.of(
            Form.errorMessage()
                .of(Form.fieldCalled(name))
                .describedAs(`the error message for "${ name }" field`)
        )
    private static fieldCalled = (name: string) =>
        Form.fields()
            .where(Form.label(), isPresent())
            .where(Text.of(Form.label()), matches(new RegExp(name, 'i')))
            .first()
    public static buttons = () =>
        PageElements.located(By.css('button'))
            .describedAs('buttons');
    public static fields = () =>
        PageElements.located(By.css('mat-form-field'))
            .describedAs('form fields');
    public static label = () =>
        PageElement.located(By.css('label > mat-label, label > span'))
            .describedAs('label')
    private static input = () =>
        PageElement.located(By.css('input'))
    private static errorMessage = () =>
        PageElement.located(By.css('mat-error'));
}
```

> [!note] 不一致提示
> 正文中 `fieldCalled` 用的是 `equals(name)`，而 Listing 15.11 最终版用的是 `matches(new RegExp(name, 'i'))`（不区分大小写的正则匹配）。照抄原文并标注。

##### 15.2.7 Configuring web integration tools（p423）

> [!note] 服务提供者框架架构（p423）
> **如你所知，`@serenity-js/web` 模块提供 Screenplay Pattern API，让 actors 能与被测系统的 web 界面交互。但该模块本身既不依赖、也不直接与任何测试集成工具（Playwright、Selenium WebDriver、WebdriverIO 等）交互。**
> **相反，它遵循 service provider framework（服务提供者框架）架构**（原书脚注 4：**Joshua Bloch, *Effective Java*, 2nd edition, Addison-Wesley, 2008**）。**这意味着它依赖其他 Serenity/JS 模块（如 `@serenity-js/playwright` 或 `@serenity-js/webdriverio`）来提供 `Page`、`PageElement` 等概念的实现，并与各自的测试工具集成。**
>
> **但是，你不会在测试中直接调用那些模块提供的 `WebdriverIOPage` 或 `PlaywrightPageElement` 之类的类。相反，你会使用服务访问 API，如 `Page.current()` 或 `PageElement.located(By.css('.selector'))`，来获取适合你当前执行上下文的某个服务类的实例。**
> **正是这个机制，让你的基于 Serenity/JS 的测试与测试自动化系统能够对底层测试集成工具不可知，并跨各种实现可移植。**

> [!question] 那么 Serenity/JS 怎么知道该用哪个集成工具？
> **如果你的所有测试代码都是集成工具不可知的，Serenity/JS 如何知道要用哪个测试集成工具？答案是：有一部分不是不可知的——那就是特定于工具的 `BrowseTheWeb` ability 实现**，如 **`BrowseTheWebWithWebdriverIO`** 或 **`BrowseTheWebWithPlaywright`**（你首次见第 14 章 14.2.2 节）。
> **在你配置 Serenity/JS actors 的 Cast 时提供的这个特定于工具的实现，负责实例化 `Page`、`PageElement` 等服务类的合适版本、与测试集成工具交互、并提供一致的 API**（p424，原样保留）：

```typescript
import { actorCalled, configure, Cast } from '@serenity-js/core'
import { BrowseTheWebWithPlaywright } from '@serenity-js/playwright'
import * as playwright from 'playwright'
const browser: playwright.Browser = await playwright.chromium.launch()   
    
configure({
  actors: Cast.whereEveryoneCan(                               
    BrowseTheWebWithPlaywright.using(browser)   
  ) 
})
actorCalled(‘William’).attemptsTo(
  Click.on(PageElement.located(By.css(‘.selector’)),   
)
```

> [!info] 图注要点（p424）
> - **获取测试集成工具的实例**；
> - **使用特定于工具版本的 `BrowseTheWeb` ability**；
> - **工具不可知的 interaction 与 `PageElement`**。
>
> **要亲眼看看 Serenity/JS Web 模块及其相关工具特定插件如何让同一份测试代码既能用 WebdriverIO 又能用 Playwright 执行，请探索本章的代码仓库。**

##### 15.2.8 Sharing test code across projects and teams（p424）

> [!abstract] 组织级问题
> **一致的 Screenplay Pattern API、对 JavaScript 异步特性的一流支持、以及集成工具不可知的编程模型，让基于 Serenity/JS 的测试自动化代码能在一个软件系统可能拥有的各种测试套件之间轻松复用。然而，一致性、可移植性、可预测性这些特征还能帮你解决一个常见的组织问题。**
>
> **更具体地说，做大型项目的软件交付组织的一个常见模型是：设立专门的团队负责开发共享组件。** 这些共享组件（如 **web UI widget 或 REST API**）**随后被消费方团队当作积木，组装成软件系统**。**这种组织模式在一些公司中很普遍，例如那些构建基于仪表盘的应用、并设有中央组件团队生产 UI widget 与配套后端服务以确保所有仪表盘外观一致的公司。**

> [!warning] 该模型的常见问题（p424–425）
> - **即便组件团队可能已经把自己的工作成果测试自动化到了最高标准，消费方团队在编写与这些共享组件交互的端到端测试时，通常一点都享受不到这个成果。**
> - 此外，**消费方团队通常最终要做大量额外工作**，因为他们必须**自己去发现如何让测试与共享组件配合，或该用什么选择器定位 web UI widget 中感兴趣的元素**。
> - **更糟的是，消费方团队必须让自己的较高层测试与组件团队对 UI widget 或配套服务的结构/行为所做的任何改动保持同步。**
>
> **这里的问题不只是代码与工作的重复。还有一个固有风险：组件团队在对共享组件引入改动时，可能在不知情的情况下破坏其他团队的测试。** 这通常发生在 **UI 组件团队改动其组件的 HTML 结构**，或 **API 团队改动其 API 支持的某个数据结构的形状**时。**虽然后者可以在一定程度上用契约测试（contract tests）缓解，但代码与工作重复的问题依然存在。**

> [!tip] 解决方案（p425）
> **假设相关团队都能接受用 JavaScript 兼容语言（如 TypeScript）来实现组件级与较高层测试，那么这套编程模型加上像 Companion Page Objects 与 Screenplay tasks 这样的代码复用模式，就能为这个问题提供解决方案。**
> **要在我们的场景中用它，组件团队需要把他们已经用来独立测试组件的、基于 Serenity/JS 的测试代码发布出来**，并**让消费方团队容易地把这些测试代码与它所适用的组件版本关联起来**。
> **一个运作良好的共享 UI widget 相关测试代码的机制是：把它作为发布 widget 的同一个 Node 模块的一部分发布，但放在单独的入口点（entry point）下，以避免共享测试代码与生产代码互相干扰。**

#### 第 15 章 Summary（p425）

- **在自动化验收测试中，被测系统的外部接口是测试自动化系统与业务逻辑交互的手段，而不是焦点。**
- **Tasks 是子任务或 interaction 的聚合体。**
- **任务参数（task parameters）使任务后果产生变化。**
- **任务实参（task argument）是任务形参的具体值**（例如：如果旅客详情是任务形参，那么传给任务的一个有效旅客详情的具体实例就是任务实参）。
- **Interactions 是低层活动，直接调用 actor abilities 上的方法。**
- **由外向内的做法支持任务替换（task substitution）——用一个达成同一目标的任务替换另一个。**
- **Blended testing 是一种帮助在本来聚焦于 UI 的工作流测试中利用非 UI 交互的方法。**
- **Serenity/JS Page Element Query Language 为 XPath 等低层元素选择器提供了一种可复用、可移植的替代方案。**
- **Serenity/JS Lean Page Objects 定义 web UI widget 的可交互元素及其描述。**
- **Companion Page Objects 是 Page Objects 模式的 Screenplay Pattern 风格变体，旨在支持 Web UI widget 库的跨项目测试代码复用。**
- **`@serenity-js/web` 模块遵循的 service provider framework 架构，使你基于 Serenity/JS 的测试自动化系统能对底层测试集成工具（如 Playwright 或 WebdriverIO）不可知。**
- **所有 Serenity/JS API 都与原生 JavaScript Promise 兼容，并对语言的异步特性提供一流支持。**
- **Serenity/JS 提供一致、易学的编程模型，你可以把它作为实现跨项目、跨团队代码复用的基础。**
- **学习 Serenity/JS 的最佳方式是动手试试！在本章仓库中试验示例测试自动化系统以了解更多。**
- **下一章（第 16 章）**：**活文档与发布证据（Living documentation and release evidence）**。

### 第 16 章 Living documentation and release evidence（p427）

> [!abstract] 第 16 章主线
> **活文档（living documentation）是 BDD 流程的关键组成部分**，三类人各有用法：
> - **业务干系人**用它审阅某个 feature 做什么，确认它符合业务需要与约束；
> - **测试人员**把它当作**探索式测试的起点**，省掉对基础功能做常规手工测试的时间；
> - **开发人员**用它理解某个既有功能做什么、如何运作。
>
> 许多组织还用 BDD 产出的**业务可读测试报告**来记录某个发布包含哪些功能、关联哪些业务规则、如何被测。这可能只是为了与干系人沟通，也可能是**审计或合规**要求。为这个目的产出的活文档报告，我们常称为 **release evidence（发布证据）**。
>
> 本章要学的是：如何生成与组织有效的活文档，以及可以用来简化自己项目的工具与技术。

#### 16.1 Living documentation: A high-level view（p428）

**BDD 报告不只是"通过/失败"的测试清单。** 它的层次是：

| 层次 | 内容 |
|---|---|
| 第一层 | **记录并描述应用被期望做什么**，并报告应用是否正确地执行了这些操作 |
| 第二层（下钻） | **从用户视角说明某个功能/特性是如何被完成的** |

[!note] 活文档（living document）的严格定义
**A living document is a document that is always up to date and that always reflects the current state of the system.**（一份始终最新、始终反映系统当前状态的文档。）

概念链路（务必背住这条链）：

```
与客户/Product Owner 协作编写 feature files
        → 创建的是 executable specifications（可执行规格说明）
        → 用 Cucumber 之类的工具把这些规格说明自动化
        → 它们就变成 living documentation（活文档）
```

> [!tip] "活文档"这个词指两个东西
> 1. **feature files 本身**（前提是它们被自动化并被执行）；
> 2. **执行这些测试时生成的测试报告**。
>
> 两种含义在本书中都被使用，读到时要按上下文判断。

**活文档面向广泛的受众**：

> [!info] 建议复习原书图表：第 428 页 - 图 16.1
> **核心结论**：开发过程**同时产出可工作的软件与活文档**。三方各问一个问题——
> - **Business analyst**：Does it do what we agreed?（是否符合我们约定的？）
> - **User / 业务干系人**：Does it do what I need it to do?（是否做了我需要它做的事？）
> - **Tester**：Does it work?（它能工作吗？）
>
> 图上以 Flying High 的用户故事为例：`In order to encourage travelers to book with Flying High Airlines more frequently / As the Flying High sales manager / I want travelers to earn Frequent Flyer points when they fly with us`。

**BDD 报告完成了一个闭环**：BDD 鼓励团队协作用具体实例/场景/可执行规格说明来定义验收标准，这些反过来指导开发与交付；功能交付后，活文档把功能**回溯关联到原始需求**，确认交付的东西与团队当初讨论的一致。

[!tip] 为什么这个闭环对"拿到业务干系人的 buy-in"特别有效
参与过需求对话的干系人、BA、测试人员，会在生成的报告里**看到他们当时的对话与举过的例子原样出现**。当业务干系人看到自己的贡献逐字出现在活文档中，他们往往会**更积极、更主动地继续贡献**。

> [!info] 建议复习原书图表：第 429 页 - 图 16.2
> **核心结论**：**Conversation → Features → Scenarios → Executable specifications → Living documentation** 是一条链。因为报告是**自动**从可执行规格说明生成的，一旦搭好，**提供反馈又快又省事**。

**活文档的其他两类收益：**

| 受众/场景 | 收益 |
|---|---|
| **测试人员** | 用活文档补充自己的测试活动，理解功能是如何实现的，并据此判断**探索式测试应聚焦在哪些区域** |
| **新团队成员** | 组织得当的活文档是让新人**快速上手**的极佳方式——不仅知道应用"应该做什么"，还知道它"怎么做" |
| **项目移交** | 对"上线后把项目移交给另一个团队"的组织，光这一项收益就可能值回搭建活文档投入的时间 |

**活文档不止于描述已建成的功能**：很多团队还把 BDD 报告与**Agile 项目管理 / issue 跟踪系统**集成，从而能聚焦某个发布计划中包含的功能的状态。做这件事的团队，如果发布报告不是自动生成的，通常会**依赖活文档来产出发布报告**。

> [!note] 本章的示例工具与原则的关系
> 书中大量原则用 **Serenity 报告**和几个类似工具来演示，但**这些原则并不绑定任何特定工具集**。换成 Cucumber Reports、SpecFlow+ 等一样成立。

#### 16.2 Reporting on feature readiness and feature coverage（p430）

**feature readiness（功能就绪度）是 BDD 的核心概念之一。** 此处的 feature 就是"干系人在意的功能块"：

- 有些团队用 **user story** 充当这个角色；
- 另一些团队更喜欢把 user story 与更高层的 **feature** 区分开。

> [!tip] 两种做法，同一个原则
> **当开发团队汇报进展时，干系人对"哪个单独测试通过/失败"兴趣不大，他们更关心的是哪些功能已经可以部署到生产环境。**

##### 16.2.1 Feature readiness: What features are ready to deliver（p431）

**BDD 意义上的"ready / done"判定标准（一句话定义）：**

> **一个 feature 可以被认为 ready（或 done），当且仅当它的所有验收标准都通过。**

如果你能把每条验收标准都自动化，那么自动化测试报告就能给你一个**简单、精炼的视图**展示正在构建的功能的状态。在这个层次上，**你更关心一个 feature 关联的所有 scenario 的整体结果，而不是单个 scenario 是否通过**。

| 工具 | feature readiness 报告能力 |
|---|---|
| **Serenity BDD** | 直接从底层 Cucumber feature files 提供 **feature 级报告**，另有**简洁、可邮件发送**的汇总报告版本，可发给团队成员与关键干系人 |
| **标准 Cucumber** | 开箱只有**基础**的 feature 报告 |
| **Cucumber Reports**（SmartBear 提供的免费在线报告服务） | 可在线发布与分享任何 Cucumber 测试的报告：`https://cucumber.io/blog/open-source/cucumber-reports/` |

> [!info] 建议复习原书图表：第 431 页 - 图 16.3
> **核心结论**：Serenity BDD 报告**按需求（requirements）组织**测试结果，给出摘要；每个 feature 的状态由其 scenario 的整体结果决定。

> [!info] 建议复习原书图表：第 432 页 - 图 16.4
> **核心结论**：Cucumber Reports 是**在线发布**的，因此**非常容易分享**；同样按 feature 聚合 scenario 结果。

> [!tip] 为什么需要这类精炼报告
> 像 16.3 / 16.4 这样的简洁报告，是获取当前开发中功能状态概览的好办法——**不会淹没在每个 scenario 的细节里**。

**如何开启 Cucumber 报告发布（三种方式，任选其一）：**

```bash
# 方式 1：环境变量
CUCUMBER_PUBLISH_ENABLED=true
```

```properties
# 方式 2：在 src/test/resources 下创建 cucumber.properties
cucumber.publish.enabled=true
```

```java
// 方式 3：在测试 runner 类的 @CucumberOptions 注解中设置 publish 属性
@CucumberOptions(publish = true)
```

> [!note] 实践建议
> **通常只在持续集成（CI）构建任务中生成并发布这些报告**是比较有用的，因此**使用环境变量是最常见的选项**。

##### 16.2.2 Feature coverage: What requirements have been built（p433）

**feature readiness 可以、也应该更进一步：把尚未实现、且没有任何自动化测试的需求也纳入考量。** 这种更全面的形式，作者称之为 **feature coverage（功能覆盖率）**。

feature coverage 告诉你两件事：

1. 每条需求**已定义并已自动化了多少条验收标准**；
2. **哪些需求根本没有自动化验收标准**。

**示例（Listing 16.1 The Authentication feature file）：**

```gherkin
Business Need: Authentication
  Registered Frequent Flyer members can access their account using their 
  email and password
  Rule: 1) Frequent Flyers can authenticate by entering their credentials 
  on the login page
    Scenario: Trevor successfully logs on to the Frequent Flyer app    
      Given Trevor has registered as a Frequent Flyer member
      And he has confirmed his email address
      Then he should be able to log on to the Frequent Flyer application
  Rule: 2) Frequent Flyers can sign in with SSO using their Google or 
  Facebook account
    Example: Trevor logs in using his Google credentials     
    Example: Trevor logs in using his Facebook credentials   
```

原文对这个例子的注解：
- 第一个 scenario（Trevor 登录成功）**已完整定义**；
- 后两个 `Example`（Google / Facebook SSO）**被列为验收标准但尚未实现**。

> [!tip] 关键语法点（易忽略）
> **Cucumber 允许定义空的 scenario 或空的 example**，用来表示"这部分还没实现"。

> [!info] 建议复习原书图表：第 434 页 - 图 16.5
> **核心结论**：Authentication 这个 feature 里**所有已实现的自动化验收标准都通过（全绿）**，但因为 3 个 scenario 中还有 2 个未实现，**feature coverage 只有约 33%**。也就是说——**测试全绿 ≠ 功能完成**，这个 feature 只完成了约三分之一。

[!warning] feature coverage ≠ code coverage（概念辨析，高频考点）
| 维度 | code coverage（代码覆盖率） | feature coverage（功能覆盖率） |
|---|---|---|
| 度量对象 | 单元/集成测试期间**被执行了多少行代码** | **已定义并自动化了多少条验收标准**、哪些需求**没有**自动化验收标准 |
| 用处 | 告诉开发者代码库中哪些部分**没被测好** | 给出比"只报测试结果"**更公平的项目进展全貌** |
| 局限 | **无法**告诉你应用是否被有效测试，也**无法**告诉你应用是否做了它该做的事——只能告诉你测试执行了多少代码 | 报告只会有它"知道"的那些需求那么全面 |

> [!warning] feature coverage 的天然 caveat（原文明确承认）
> feature coverage 报告**只会有它所知道的整体需求数量那么彻底**。BDD 实践者、以及 Agile 项目总体上**避免提前定义超出必要范围的详细需求**：通常只有**当前迭代**才有 story 和 scenario，再往后 product backlog 里一般只有更高层的 feature 和 Epic。
> → 所以 feature coverage **不能**被当作"整个项目完成度"的绝对指标。

> [!question] 自测
> 1. 一个 feature 全绿但 coverage 33%，说明了什么？该不该发布？
> 2. 为什么代码覆盖率 90% 仍然不能说明"应用做了它该做的事"？
> 3. 空的 `Example:` 在 Cucumber 里有什么语义用途？

#### 16.3 Integrating a digital product backlog（p435）

**为什么必须集成？** 要产出 16.2 那种高层报告，BDD 报告工具需要**超出测试报告所能提供的、关于应用需求的知识**：

> **测试结果能告诉你哪些功能被测过，但无法告诉你哪些功能根本没有测试。**

实现这一点最流行的做法是：**把 BDD 报告过程与数字化产品待办列表（digital product backlog）集成**。

**从实体任务板说起：**

> [!info] 建议复习原书图表：第 435 页 - 图 16.6
> **核心结论**：任务板是项目当前活动的可视化表示。例子中板名 `Iteration 3: Earning Frequent Flyer points`，列为 **Not started yet / In progress / Ready for testing / Done**。
> - 卡片代表不同阶段的 User Story 或 task；
> - 卡片随进展**从一列移到另一列**；
> - 列代表开发过程的不同阶段。
>
> ⚠️ 原文标注：**任务板通常只聚焦当前迭代（Task boards typically only focus on the current iteration）**。

**任务板的运作方式：** 初始计划会议上把工作拆成当前迭代要交付的 user story / task 等；每个任务按状态放进某一列；每天团队成员在板前集合讨论各自任务状态，可能把卡片从一列移到另一列。**主要好处是让整个团队一眼看到每个人在做什么，更容易协调工作、排查阻塞。**

**实体板的三个局限 → 引出 digital product backlog：**

| 局限 | 说明 |
|---|---|
| 不适合**非同地（not co-located）**的团队 | 远程团队看不見墙 |
| **维护耗时** | 手工搬卡片 |
| 许多有用的**指标**难以追踪与可视化 | 电子化后可由工具自动计算 |

因此有些团队选择在某种 issue 跟踪 / Agile 项目管理系统中记录工作（**即使他们仍然用实体板做日常组织与可视化**）。一些实践者称之为 **digital product backlog**——本书沿用该术语，"因为比'Agile 项目管理软件'好说多了"。

**digital product backlog 的收益：**

- 自动计算并报告 **burndown chart（燃尽图）**等指标。（燃尽图：Scrum 项目中常用的图形化表示，**把冲刺中剩余工作量与计划工作量做对比**。）
- **更容易给卡片附加额外信息**，而不会把板面弄乱。

**典型协作流程：** 由某位团队成员（例如 Scrum 团队中的 scrum master）**根据每天在实体板前的站立会结果，去更新 digital product backlog 条目**。

**与 BDD 工具集成的价值分层：**

| 集成深度 | 说明 |
|---|---|
| 最简形式 | 只是在活文档里包含**指向 Agile 项目管理软件中对应卡片的链接** |
| 更进一步（如 Serenity BDD） | **双向集成**：可以根据被执行的测试结果去**更新 JIRA user story 的状态** |

**具体做法：用 tag 把 Cucumber scenario 与 backlog 条目关联起来。** 功能与 user story 被记录在 product backlog 工具中，各自有唯一编号；验收标准以 BDD feature files 形式存储；在 feature files 中你**用一个特定 tag 指明 backlog 中对应条目的编号**。

**Serenity BDD 使用 `@Issue` tag** 把活文档中的 features、rules、examples 链接到 issue 跟踪系统中对应的 issue。

**示例：把 Listing 16.1 的认证需求映射到 JIRA。** 假设该需求在 JIRA 中是 **Epic `FHFF-3`**，其中包含两个 user story（**`FHFF-1`** 与 **`FHFF-4`**）分别代表两条 rule：

```gherkin
@Issue:FHFF-3                   
Business Need: Authentication
Registered Frequent Flyer members can access their account using their 
email and password
  @Issue:FHFF-1       
  Rule: 1) Frequent Flyers can authenticate by entering their credentials 
  on the login page
    Example: Trevor successfully logs on to the Frequent Flyer app
      Given Trevor has registered as a Frequent Flyer member
      And he has confirmed his email address
      Then he should be able to log on to the Frequent Flyer application
  @Issue:FHFF-4                                                  
  Rule: 2) Frequent Flyers can sign in with SSO using their Google or 
  Facebook account
    Example: Trevor logs in using his Google credentials
    Example: Trevor logs in using his Facebook credentials
```

三级链接关系（原文注解）：

| tag | 链接目标 |
|---|---|
| `@Issue:FHFF-3`（在 `Business Need` 上） | 把**整个 feature** 链接到 JIRA **Epic** FHFF-3 |
| `@Issue:FHFF-1`（在 Rule 1 上） | 把**第一条 rule** 链接到 JIRA **User Story** FHFF-1 |
| `@Issue:FHFF-4`（在 Rule 2 上） | 把**第二条 rule** 链接到 JIRA **User Story** FHFF-4 |

> [!info] 建议复习原书图表：第 437 页 - 图 16.7
> **核心结论**：三步——① 需求存为 JIRA Epic，含两个 User Story；② issue 编号可用 `@issue` tag 引用；③ **含有 issue tag 的 features、rules、scenarios/examples 会被反向链接回对应的 JIRA issue**。

> [!tip] 配置（原文 NOTE）
> 你可以让 Serenity BDD 与 Serenity/JS 在报告中包含指向 JIRA issue 的链接，只需在 `serenity.conf` 文件中指定 `jira.url` 属性：
>
> ```hocon
> jira.url = https://myorg.atlassian.net
> ```

#### 16.4 Leveraging product backlog tools for better collaboration（p438）

[!warning] Gherkin 作为协作工具的一个固有缺点
**feature files 必须存在版本控制系统（如 Git）里。** 虽然用 Serenity BDD 这类报告工具发布活文档相对容易，但**编写与编辑 feature files 本身，仍然在开发环境里做更方便**。
→ 这就**给非开发人员制造了障碍**：他们更难参与编写或更新可执行规格说明。

**面向这个问题的商用工具：**

| 工具 | 做法 |
|---|---|
| **Cucumber Studio** | 提供**在线环境**，团队可以在其中协作做需求发现、编写 Cucumber scenario |

> [!info] 建议复习原书图表：第 438 页 - 图 16.8
> **核心结论**：**Cucumber Studio 让在线跑 Example Mapping 会议变得容易**（把第 6 章的卡片工作坊搬到线上）。

| 工具 | 做法 |
|---|---|
| **Behave Pro** | 可以**直接在 JIRA 里用 Gherkin 编写验收标准**，并让它们**自动与你的版本控制系统同步** |

> [!info] 建议复习原书图表：第 439 页 - 图 16.9
> **核心结论**：现在有些工具允许你**直接从 JIRA 这类 issue 跟踪软件里操作 feature files**。

**两类工具的共同点**：都能**与测试执行集成**，使测试结果可以回流到工具中，并**与可执行规格说明并排显示**。

> [!warning] 原文对这类工具的保留态度（不要盲目引入）
> **这些工具仍然相对新且不成熟，并且常常缺乏对最新 Gherkin 特性的支持。** 不过它们演进很快，**当你需要确定活文档策略时，值得为自己的项目评估一下**。

#### 16.5 Organizing the living documentation（p440）

**前提：如果活文档要对整个团队有用，就必须以易于理解、易于导航的方式呈现。** 对大型项目，**扁平的 feature 列表很快就会变得难以驾驭**。

本书给出两种最常见的组织方式：

1. **按项目的需求层次结构组织**活文档；
2. **按跨职能关注点（cross-functional concerns）用 tag 组织**活文档。

> [!note] 这两个选择**并不互斥**
> 一套好的活文档应当是**灵活的**，应该能根据项目与读者的需要，轻松地以不同方式展示文档。

##### 16.5.1 Organizing living documentation by high-level requirements（p440）

**按 Epics 或 capabilities 这类高层需求对 feature 分组**，是扁平列表的一个好替代。

> [!info] 建议复习原书图表：第 440 页 - 图 16.10
> **核心结论**：Serenity BDD 报告中，高层报告**按 capability 或 Epic 汇总 feature 状态**。
> **当活文档报告与电子化 product backlog 集成时，这种做法效果很好**——因为活文档的结构会**自动反映 backlog 工具中使用的结构**。

> [!warning] 局限性（原文提示）
> 有时这种层次化组织产生的结构**有点过于刚性（a little too rigid）**——这就引出下一节的 tag 方案。

##### 16.5.2 Organizing living documentation using tags（p441）

**什么时候需要更自由形式的分组？** 例如你想检视：

- 所有与某个**非功能需求**（如 security 或 performance）相关的 features；
- 所有需要与某个**特定外部系统集成**的 features。

**Tag 是识别这类非功能 / 跨职能需求的简便方式。** 示例——下面这条被标记为"安全相关的非功能需求"：

```gherkin
@Issue:FHFF-4
@security:sso      
Rule: 2) Frequent Flyers can sign in with SSO using their Google or Facebook 
account
  Example: Trevor logs in using his Google credentials
  Example: Trevor logs in using his Facebook credentials
```

原文注解：`@security:sso` **标识该业务规则及其所包含的 example 属于 Security/SSO 非功能需求**。

> [!tip] 复用第 7 章的 tag 语法
> 这里用的是 `<tag-type>:<tag-name>` 形式（`@security:sso`），与 `@Issue:FHFF-4` 同构——**前缀即类别**。这让报告工具可以按类别出专页。

##### 16.5.3 Living documentation for release reporting（p441）

**问题：大型项目中，从需求视角看全项目状态，信息量可能有点让人受不了。** 因此**能够聚焦当前迭代正在进行的工作，屏蔽掉已完成的工作和排给未来发布的工作**，是很有用的。

**最简单的做法之一：用 tag 把 feature 或单个 scenario 与特定迭代关联起来。**

```gherkin
Feature: Earning Points
  Frequent Flyers earn status points each time they fly.
  As they earn more points, their status level increases and they get more 
  benefits.
  
  @release:iteration-1
  Rule: Members achieve new status levels when they earn sufficient points
    Scenario Outline: Earning status levels from points earned for status 
    level <Status Level>
      Given Stan is a new Frequent Flyer Member
      When he earns between <Min Points> and <Max Points> points
      Then his status should become <Status Level>
      Examples:
        | Min Points | Max Points | Status Level |
        | 0          | 999        | STANDARD     |
        | 1000       | 1999       | BRONZE       |
        | 2000       | 4999       | SILVER       |
        | 5000       |            | GOLD         |
```

用法（两种）：

1. **单独跑一批**只包含 `@release:iteration-1` tag 的验收测试——**只聚焦本迭代计划的功能**；
2. 或者**直接查看该 tag 专属的报告页面**。

> [!info] 建议复习原书图表：第 442 页 - 图 16.11
> **核心结论**：**发布报告只聚焦于已排入某个发布或迭代的需求**。报告的这部分只含为本发布计划的 scenario 与 feature，从而**更清楚地展现应用离发布就绪还差多少**。

> [!tip] 不要只坚持一种组织方式（原文明确建议）
> 实践中，团队**常常为不同目的、不同受众混用多种策略**：
>
> | 组织方式 | 更适用于 |
> |---|---|
> | **基于需求**（requirements-based） | 记录**应用整体做什么、怎么做** |
> | **基于发布**（release-focused） | **汇报进展、准备发布说明** |

##### 16.5.4 Low-level living documentation（p443）

**活文档并不止步于高层需求。** [[TDD]] 把单元与集成测试写成**低层可执行规格说明**的形式，它们构成 BDD/TDD 项目中**技术文档的主要部分**。

> [!note] 技术型活文档的重心不同
> 对技术活文档而言，**花哨的报告能力不如代码的可读性与清晰性重要**。技术文档的主要受众是**日后要维护这段代码的开发者**。开发者习惯读代码，因此**组织良好、可读、带注解的代码样例**就足以帮他们理解代码库的细节。
>
> 许多团队会再用**轻量的高层架构文档**来补充低层活文档，存放在例如项目 wiki 上。

##### 16.5.5 Unit tests as living documentation（p443）

**现代单元测试工具让把单元测试写成活文档变得容易。**

- **Java**：第 3 章演示过用 **JUnit 5** 编写非常可读的单元与集成测试（见 Listing 3.3）。
- **JavaScript**：同样有大量工具可以轻松写出清晰、自文档化的单元测试：

```javascript
describe('FrequentFlyerController', () => {
    ...
    describe('When creating a new account', () => {
        it('should generate a new number for each account', async () => {
            const result = await controller.create(newFrequentFlyer);
            expect(result.frequentFlyerNumber).toBeDefined()
        })
        it('new Frequent Flyer accounts should be Pending', async () => {
            const result = await controller.create(newFrequentFlyer);
            const frequentFlyerNumber = result.frequentFlyerNumber;
            const frequentFlyerAccount = 
controller.findByFrequentFlyerNumber(frequentFlyerNumber)
            expect(frequentFlyerAccount.isActivated).toBeFalsy()
        });
        it('should return an error if the email is invalid ', async () => {
            const result = 
controller.create(frequentFlyerWithAnInvalidEmail);
            await expect(result).rejects.toThrow("Invalid email address");
        })
    });
    ...
});
```

**C# 的 NSpec 例子**（原文说它"同样很好地解释了它在描述什么功能，并说明了 API 应当如何使用"）：

```csharp
public class WhenUpdatingStatusPoints : nspec
{
    FrequentFlyer member;
    void before_each()
    {
        member = new FrequentFlyer();
    }
    void earning_status_points()
    {
       context["When cumulating Frequent Flyer points"] = () =>
       {
          it["should earn points for each flight"] = () =>
          {
             member.earnStatusPoints(100);
             member.earnStatusPoints(50);
            member.getStatusPoints().should_be(150);
          };
          it["should upgrade status when enough points are earned"] = () =>
          {
              member.earnStatusPoints(300);
              member.getStatus().should_be(Status.Silver);
          };
       };
    };
};
```

> [!tip] 核心态度（原文金句）
> **写出能当好技术文档的单元测试，靠的更多是一种态度（attitude），而不是某个特定工具。**

**组织方式的争论：测试包结构是否应镜像应用结构？**

| 观点 | 内容 |
|---|---|
| **传统做法** | 把单元测试组织成**镜像应用结构的包结构**；优点是更容易找到某个类对应的测试类 |
| **对传统做法的反驳 1** | 今天的开发环境里"找出代码库中某个类被用到的所有地方"非常容易，这个优势**远不如从前有说服力** |
| **对传统做法的反驳 2（历史成因）** | 该做法源自单元测试早期：**同一 package 内的 Java 类可以访问其它类的 protected 字段**，所以测试类放在被测类同包下就能在测试中访问 protected 字段 |
| **对传统做法的反驳 3（BDD 视角，最关键）** | BDD 风格的单元测试应当提供**如何使用一个类、以及该类预期行为如何的可用示例（worked example）**。**如果你需要访问 protected 变量，你可能把测试代码与实现绑得太紧**，有让单元测试**变脆**的风险 |
| **对传统做法的反驳 4** | 该做法还假设**被测类与它们实现的功能（行为）之间耦合非常紧**。可是如果你**重构一个类、改名、或把它拆成几个更小的类**，这些类实现的**需求不应该改变** |
| **对传统做法的反驳 5** | 为每个生产类配一个测试类**也会妨碍重构**。现代 IDE 一眼就能告诉你某个方法/类是否在别处被使用；除非它是给外部客户端的 API，否则**从未被使用的方法一般可以删掉**，从而减少后续要维护的代码 |

> [!tip] 折中实践（原文给出的现实答案）
> 出于上述全部原因，**许多组织采用更松散的测试类与生产类的关联方式**：例如有些团队发现，**按功能切片（functional slices）组织测试包或目录**通常更易于导航——**尤其是当你长时间之后回到某个代码库时**。

#### 16.6 Living documentation for legacy applications（p445）

**问题背景：** 许多组织有大量**仍在使用、仍需定期维护、更新与发布的遗留应用**。它们往往：

- 单元/集成测试很少，**测试覆盖率低**；
- **缺乏技术文档与功能文档**。

**后果：** 缺少自动化测试 → **快速交付新功能或缺陷修复变得更难、风险更高**；发布被**漫长的测试周期**和**回归问题**拖延。但**对许多组织而言，重写整个应用并不是可行的方案**。

**BDD 能提供的缓解路径（两大策略）：**

| 策略 | 内容与价值 |
|---|---|
| **① 用高层验收测试回填（retrofit）遗留应用** | 这是**许多团队采用的流行策略**：（对 web 应用）通常是 **web 测试**。这些验收测试**同时描述并记录了既有系统**，并**降低引入新功能时回归的风险**。写法与本书其它地方的自动化验收标准**风格相同**，也**常用同样的 BDD 工具（Cucumber、SpecFlow）**。这些工具的 **BDD 报告能力是记录并沟通"人们认为应用应当如何表现"的极佳方式** |
| **② 用 BDD 单元测试补充** | **回填单元测试传统上很难做得有效**——因为**在代码写完之后太久才写的单元测试往往相当肤浅**。BDD 单元测试**规定这些应用中类与组件的行为**，而且**常常是这些行为被记录的唯一地方**。当这些规格说明不存在时，**事后凭空发明它们会很困难**，因为这需要深入理解每个类或组件被期望如何表现 |

> [!tip] 遗留系统上的推进顺序（原文给出的实操建议）
> 尽管困难，**BDD 单元测试仍可为遗留应用提供出色的技术文档**。一些拥有**关键任务遗留应用、且仍需频繁大幅改动**的团队，会**先用 BDD 测试记录应用中最高危或最关键的部分，再扩展到不那么关键的功能**。单元测试的编写**本着"记录当前应用行为、为如何使用每个类提供代码样例"的精神**——这是为应用更关键部分提供技术文档、并**逐步建立高质量测试覆盖率**的好办法。

#### 第 16 章 Summary（p446）

- **活文档（Living documentation）**是一种自动报告**应用意图做什么、以及它如何做**的方式。
- 活文档除了提供单个测试结果之外，**还提供关于功能与需求的信息**。
- **如果你把需求存放在数字化 product backlog 工具中**，把来自自动化验收标准的 BDD 报告与来自 backlog 工具的需求集成起来，是很有用的。
- 活文档**可以有很多种组织方式**，取决于需要检索什么信息。
- 活文档**也可以用来记录系统中较低层的技术组件**。
- 活文档**同样适用于遗留系统**——在遗留系统上，它是**同时记录并测试既有应用**的一种非常有效的方式。

## 附录：原书索引（未展开）

> [!info] 说明
> 原书第 447–489 页为 **index（索引）**，第 490 页为封底/简介。索引条目不逐条展开。
> 索引本身透露的本书技术关键词密度（可作为复习重点参考）：`@After` / `@Before` hook、`@backend` tag、`@CucumberOptions`、`@DynamicPropertySource`（p241）、`@FindBy`（p304–306）、`@Issue` tag（p436）、`[@attribute=value]`（p278）、`@JsonIgnoreProperties`（p361）等。

## 复习检查清单

> [!question] 第一部分：BDD 基础（第 1–3 章）
> 1. 能背出 BDD 的**六个阶段**及每阶段的参与者与产物吗？
> 2. 「executable specification」「automated acceptance test」「living documentation」三者的区别与联系？
> 3. BDD 与 [[TDD]]、**ATDD**、SBE、Fit/FitNesse 的关系？为什么说 BDD 是 TDD 的"外延"而非替代？
> 4. Given-When-Then 各自对应什么语义？`And` / `But` 何时用？
> 5. 第 3 章列车时刻表例子：从 `ItineraryService` 到 `InMemoryTimeTable` 的实现顺序是怎样的？`mvn clean verify` 在哪个环节跑？
> 6. 自定义参数类型（`@ParameterType` / `{line}` `{station}` `{times}`）相比正则 `(\d+)` 的好处是什么？

> [!question] 第二部分：定义需求（第 4–7 章）
> 1. **Impact Mapping**（Gojko Adzic）五个要素？什么是 **Reverse Impact Mapping**？
> 2. **Pirate Metrics / AARRR** 五个字母分别是什么？Pirate Canvas 每个格子问什么问题？
> 3. **Real Options**（Chris Matts）三条核心信条？用钢铁/机票例子解释"期权的价值"与"期权会过期"。
> 4. **Deliberate Discovery**（Dan North、Liz Keogh）要解决什么问题？
> 5. capability / feature / user story / Epic 四者的层次关系与粒度差异？
> 6. **Example Mapping**（Matt Wynne）四色卡片各是什么？时间盒多长？超过时间盒说明什么？
> 7. **OOPSI**（Jenny Martin & Pete Buckney）五个字母各是什么？
> 8. **Three Amigos** 是哪三个角色？为什么缺一个就会有盲区？
> 9. 完整写出 Gherkin 的全部关键字：`Feature` / `Rule` / `Background` / `Scenario` / `Scenario Outline`（`Scenario Template`）/ `Examples`（`Scenarios`）/ `Example` / Data Tables / Doc Strings / Tags / `#` 注释 / `#language:`。
> 10. **declarative vs imperative** 风格的 Gherkin 区别？为什么 imperative 是反模式？
> 11. 为什么 `End-to-end` 这种场景名是反模式？scenario 独立性如何保证？
> 12. persona（Jill / Sam / Elsa）在 Gherkin 中怎么用？soap-opera persona 又是什么？

> [!question] 第三部分：编码实现（第 8–16 章）
> 1. 一个 Cucumber（Java）项目的标准结构：feature 文件放哪、glue 放哪、runner 类怎么配 `features` / `glue`？
> 2. Cucumber Expression 与 Regex 两种 step 匹配方式各自的取舍？
> 3. Data Table 的 `rowsHash()` / `asLists()` / `asMaps()` 分别在什么场景用？
> 4. Background 与 hook（`@Before` / `@After`）的边界：什么该放 Background、什么该放 hook？
> 5. `@backend` tag 这类"技术性 tag"的作用与风险？
> 6. 测试金字塔与测试象限（四象限）？为什么 UI 测试过度是首要反模式？
> 7. Page Object 的问题是什么？**Screenplay 模式** 如何用 Actor / Ability / Task / Interaction / Question 解这个问题？
> 8. **blended testing** 是什么？为什么 `Given X has signed up`（被动式）与 `When X signs up`（主动式）要分流到不同 step definition？
> 9. **task substitution** 与 **outside-in** 的关系？`LocateRegistrationForm.viaHomePage` vs `viaDirectNavigation` 属于哪种模式？
> 10. Serenity/JS 的 **Lean Page Objects** 与 **Companion Page Objects** 区别？**Page Element Query Language** 解决什么痛点？
> 11. REST/API 层做 BDD 时，为什么有时要写**测试专用 API**？
> 12. **feature readiness** 与 **feature coverage** 的区别？为什么全绿也可能只有 33% coverage？
> 13. `@Issue:FHFF-3` 这类 tag 如何把活文档回链到 JIRA？`serenity.conf` 里要配什么？
> 14. 遗留系统引入 BDD 的推荐顺序是什么？为什么"事后补单元测试"往往很肤浅？
> 15. BDD 在 CI 中的位置：哪些测试该进流水线、报告如何发布（`CUCUMBER_PUBLISH_ENABLED` / `cucumber.properties` / `@CucumberOptions(publish=true)`）？

> [!warning] 最容易踩的坑（汇总）
> 1. **把小节折叠合并**——原书有多少级标题就展开多少级，绝不为省事合并。
> 2. **只写"介绍了 X 的概念"**——必须写出具体论点、参数、代码、命令、对比表。
> 3. **UI 测试过度**——慢、脆、维护成本高；应通过 **Page Object**/Screenplay 与非 UI 交互（blended testing）降低 UI 依赖。
> 4. **scenario 复用滥用**——过度抽象 step 会让 feature 文件失去可读性，让业务方读不懂。
> 5. **feature 文件不进版本控制就难协作**，进版本控制又给非开发人员设障——这是 16.4 讨论的固有张力。
> 6. **把 code coverage 当 feature coverage**——前者只说明执行了多少代码，不说明是否做了该做的事。
> 7. **测试类必须镜像生产类结构**——这是历史包袱，BDD 视角下按功能切片往往更好。

## 相关笔记

- [[图解大模型：生成式AI原理与实战]]（同库 AI 主题笔记，风格对齐参考）
- **BDD** / **行为驱动开发**
- **Gherkin** — Feature / Rule / Scenario Outline / Examples / Background / Tags
- **Cucumber** — Cucumber Expressions、`@ParameterType`、glue code、`@CucumberOptions`
- **JBehave** — 与 Cucumber 的对比（第 1 章工具全景）
- **Serenity BDD** — feature readiness / feature coverage、`@Issue` tag、`serenity.conf`
- [[Serenity/JS]] — Screenplay Pattern、Lean Page Objects、Page Element Query Language
- **Screenplay 模式** — Actor / Ability / Task / Interaction / Question、task substitution
- **Page Object** — 及其在 Screenplay 下的 Companion Page Objects 变体
- [[TDD]] / **ATDD** — 与 BDD 的关系与边界
- **可执行规格说明** / **Living Documentation** — 活文档、发布证据、feature coverage
- [[持续集成]] — CI/CD 中的 BDD、报告发布、TestContainers
- **Example Mapping** / **Deliberate Discovery** — 需求发现技法
- **业务分析师** — Three Amigos 中的业务视角
- [[DDD]] — 领域词汇表（ubiquitous language）与 BDD 共享词汇的关系
