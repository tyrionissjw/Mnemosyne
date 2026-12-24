---
title: "Scrum and XP from the Trenches（2nd edition）"
source: "25aa11bc00b0d29a.txt"
author: "Henrik Kniberg（前言：Jeff Sutherland、Mike Cohn）"
tags:
  - 敏捷/Scrum
  - 敏捷/XP
  - 敏捷/实践
  - 项目管理
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 169
status: 精读完成
rating: 核心必复习
source_chars: 239834
---

# Scrum and XP from the Trenches（2nd edition）

> [!abstract] 全书主线
> 这是一本**纯实操手册**：不讲理论，只讲"我们（Henrik 在斯德哥尔摩的客户团队）到底是怎么做 Scrum 的"。
> **16 个部分（Part）依次覆盖一条完整的 Scrum 落地链**：
> **产品待办列表 → 冲刺规划准备 → 冲刺规划 → 沟通冲刺 → 冲刺待办列表 → 团队空间 → 每日站会 → 冲刺演示 → 冲刺回顾 → 冲刺间缓冲 → 发布规划与固定价格合同 → 与 XP 结合 → 测试 → 多团队 → 分布式团队 → Scrum Master 检查清单**。
>
> 全书反复出现的一句话是：**"This is just one way to do Scrum, not the right way"**——**这只是做 Scrum 的一种方式，不是"正确的方式"**。作者的立场始终是：**实验，然后保留对你有用的。**

> [!tip] 复习建议
> 本书是 *Kanban and Scrum* 的作者 Henrik Kniberg 的成名作（**超过 150,000 名读者**），第 2 版出版于 **2015 年**（初版 8 年后）。
> 高频考点集中在：**第 4 部分（冲刺规划全流程）**、**估算三法（gut feel / velocity / planning poker）**、**focus factor（专注因子）**、**第 10 部分（回顾会议实操）**、**第 12 部分（发布规划与固定价格合同）**、**第 13 部分（Scrum + XP 的 7 个实践）**、**第 15 部分（多团队）**。

> [!info] 页码说明
> 本书 PDF 页码与书内印刷页码**相差 14**（印刷页 1 ≈ PDF 第 15 页）。
> 本笔记标题中的 `pNN` **统一采用语料中的 `<<<PAGE n>>>` 页码**。

## 目录概览（按原书 Part 结构）

| Part | 主题 | 印刷页 / PDF 页 |
|---|---|---|
| 前页 | Acknowledgements / 两篇 Foreword / 两篇 Preface | p7–p13 |
| **PART ONE** | **Intro（含 Disclaimer、But what is Scrum?）** | 1 / **p15** |
| **PART TWO** | **How we do product backlogs** | 5 / **p19** |
| **PART THREE** | **How we prepare for sprint planning** | 11 / **p25** |
| **PART FOUR** | **How we do sprint planning** | 15 / **p29** |
| **PART FIVE** | **How we communicate sprints** | 53 / **p67** |
| **PART SIX** | **How we do sprint backlogs** | 57 / **p71** |
| **PART SEVEN** | **How we arrange the team room** | 69 / **p83** |
| **PART EIGHT** | **How we do daily scrums** | 75 / **p89** |
| **PART NINE** | **How we do sprint demos** | 81 / **p95** |
| **PART TEN** | **How we do sprint retrospectives** | 85 / **p99** |
| **PART ELEVEN** | **Slack time between sprints** | 93 / **p107** |
| **PART TWELVE** | **How we do release planning and fixed-price contracts** | 97 / **p111** |
| **PART THIRTEEN** | **How we combine Scrum with XP** | 105 / **p119** |
| **PART FOURTEEN** | **How we do testing** | 115 / **p129** |
| **PART FIFTEEN** | **How we handle multiple Scrum teams** | 129 / **p143** |
| **PART SIXTEEN** | **How we handle geographically distributed teams** | 157 / **p171** |
| 附录 | **Scrum-master checklist** | 163 / **p177** |
| 结尾 | **Parting words** | 167 / **p181** |

---

## 前页

### Acknowledgements（致谢，p7）

- **这份文档的第一稿只花了一个周末就打完了**，但那确实是一个高强度的周末——**150% focus factor**（专注因子 150%）:o)
- 感谢：**妻子 Sophia 与孩子 Dave、Jenny**（忍受了那个周末他的"不合群"），以及 **Sophia 的父母 Eva 和 Jörgen** 过来帮忙照顾家庭。
- 感谢**斯德哥尔摩 Crisp 的同事**、以及 **Scrum Users Yahoo 小组**上帮忙校对和改进本文的人。
- 最后感谢所有读者持续提供有用的反馈——**作者特别高兴听到本文激发了许多人去尝试敏捷软件开发**。

### Foreword by Jeff Sutherland（前言一，p8）

> [!abstract] 本前言主线
> **Scrum 执行质量 → velocity → 可信的发布日期 → 公司生死。** 这是 Jeff Sutherland 给出的"为什么要认真执行 Scrum"的商业理由。

| 要点 | 说明 |
|---|---|
| **本书定位** | **团队需要知道 Scrum 的基本功**：**如何创建和估算产品待办列表？如何把它变成冲刺待办列表？如何管理燃尽图并计算团队 velocity？** 本书是**帮助团队从"尝试做 Scrum"走向"把 Scrum 执行好"的基础实践入门套件（a starter kit of basic practices）** |
| **Jeff 的现实身份** | **作为一个风险投资集团的敏捷教练** |
| **投资标准** | 该集团的目标是**只投资那些把敏捷实践执行得很好的敏捷公司**。**该集团的资深合伙人会询问所有被投公司：你们知道自己团队的 velocity 吗？**——**他们现在很难回答这个问题**。**未来的投资机会将要求开发团队理解自己的软件生产 velocity** |
| **为什么这么重要（因果链）** | **如果团队不知道 velocity → Product Owner 就无法创建带有可信发布日期的产品路线图 → 没有可靠的发布日期 → 公司可能失败、投资者可能亏掉他们的钱！** |

#### Nokia 测试（Nokia test）—— 本书最硬核的一张验收表（必背）

> [!note] 背景
> Jeff 在伦敦一个会议上讲 Google 的 Scrum 实施时，**问了 135 位听众中有多少人在做 Scrum，30 人给了肯定回答**；然后再问**有多少人在按 Nokia 标准做迭代式开发**。
> **迭代式开发是《敏捷宣言》的基础——尽早且频繁地交付可工作的软件。**
> **经过对数百个 Scrum 团队多年的回顾，Nokia 提炼出了以下标准。**

**迭代式开发的两条标准**：

| # | 标准 |
|---|---|
| 1 | **Iterations must have fixed time boxes and be less than six weeks long.**（**迭代必须有固定的时间盒，且长度少于 6 周**） |
| 2 | **Code at the end of the iteration must be tested by QA and be working properly.**（**迭代结束时的代码必须经过 QA 测试且能正常工作**） |

> **结果：在那 30 个说自己在做 Scrum 的人当中，只有一半满足了《敏捷宣言》第一条原则（按 Nokia 标准）。**

**Scrum 团队的四条标准**：

| # | 标准 |
|---|---|
| 1 | **A Scrum team must have a product owner and know who that person is.**（**Scrum 团队必须有一个 Product Owner，并且知道那个人是谁**） |
| 2 | **The product owner must have a product backlog with estimates created by the team.**（**PO 必须有一个产品待办列表，且其中的估算由团队做出**） |
| 3 | **The team must have a burn-down chart and know their velocity.**（**团队必须有一张燃尽图，并且知道他们的 velocity**） |
| 4 | **There must be no one outside a team interfering with the team during a sprint.**（**在 sprint 期间，团队之外不得有人干扰该团队**） |

> [!warning] 全书最触目惊心的一个数字
> **"Of 30 people doing Scrum, only 3 met the Nokia test for a Scrum team."**
> ——**30 个做 Scrum 的人里，只有 3 个满足了 Nokia 对 Scrum 团队的测试。**
> **这些（满足标准的）团队才是唯一会获得我的风险投资合伙人未来投资的团队。**

> [!note] 本书的价值主张（Jeff 原话）
> **"The value of Henrik's book is that if you follow practices he outlines, you will have a product backlog, estimates for the product backlog, a burn-down chart, and know your team velocity along with many other essential practices for a highly functional Scrum. You will meet the Nokia test for Scrum and be worthy of investment in your work."**
> ——**如果你遵循 Henrik 概述的实践，你将拥有：产品待办列表、产品待办列表的估算、一张燃尽图、以及你团队的 velocity，外加许多其他对高效运转的 Scrum 而言必不可少的实践。你将通过 Nokia 对 Scrum 的测试。**
>
> **落款**：**Jeff Sutherland, Ph.D., co-creator of Scrum（Scrum 的共同创造者）**

### Foreword by Mike Cohn（前言二，p10）

> [!abstract] 本前言主线
> **Scrum 与 XP 都要求团队在每次迭代结束时完成"有形的、可交付的一块工作"**；本书的价值在于**"做"而不是"论"**，以及**"没有最佳实践，只有好实践 + 它的语境"**。

#### Scrum 与 XP 的共同取向

| 要点 | 说明 |
|---|---|
| **共同要求** | **Both Scrum and XP ask teams to complete some tangible piece of shippable work by the end of each iteration.**（**两者都要求团队在每次迭代结束时完成某种有形的、可交付的一块工作**） |
| **迭代特征** | **这些迭代被设计成短期的、有时间盒的** |
| **因此没有时间做什么**（原文三个反面） | **没有时间去搞理论**：**不会去追求在 case tool 里画出完美的 UML 模型**、**不会去写完美的需求文档**、**不会去写那种能够容纳所有可想象的未来变化的代码** |
| **取而代之** | **Scrum 与 XP 团队聚焦于把事情做成（focus on getting things done）** |
| **对错误的态度** | **这些团队接受自己一路可能犯错，但他们也意识到：发现这些错误的最好方式，就是停止在分析/设计这种理论层面思考软件，而是跳进去、把手弄脏、开始构建产品** |

#### 本书为什么有价值（Mike Cohn 的评价）

| 要点 | 说明 |
|---|---|
| **"做"而非"论"** | **正是这种"重做不重论"的取向使本书与众不同**。**Henrik 从一开始就不提供对 Scrum 的长篇描述，而是指引我们去几个简单的网站**；**他直接跳进去，立刻开始描述他的团队如何管理和使用他们的产品待办列表**，然后依次走过一个运转良好的敏捷项目的所有其它元素与实践 |
| **"三无"** | **没有理论化。没有参考文献。没有脚注。而这些都不需要。** |
| **本书不是** | **本书不是对"Scrum 为什么奏效"或"你为什么可能想试试这个那个"的哲学解释** |
| **本书是** | **它是对"一个运转良好的敏捷团队是如何工作的"的描述** |
| **副标题为什么贴切** | **这就是为什么本书的副标题 "How We Do Scrum" 如此贴切**——**它可能不是你做 Scrum 的方式，它是 Henrik 的团队做 Scrum 的方式** |

> [!note] 核心方法论结论（必背）
> **"There is not and never will be a list of Scrum best practices because team and project context trump all other considerations. Instead of best practices, what we need to know are good practices and the contexts in which they were successful."**
>
> ——**不存在、也永远不会有"一份 Scrum 最佳实践清单"，因为团队与项目的语境压倒其它一切考量。**
> **我们需要知道的不是"最佳实践"，而是"好的实践"以及"它们在其中取得成功的语境"。**
> **读足够多的成功团队的故事、看他们是怎么做的，你就能为自己在用 Scrum 和 XP 时遇到的障碍做好准备。**

> [!tip] 落款
> **Mike Cohn**（《Agile Estimating and Planning》与《User Stories Applied for Agile Software Development》的作者）

### Preface: Hey, Scrum worked!（序言一，p12）

> [!note] 原文定位
> **"Scrum worked! For us at least (meaning my current client in Stockholm, who's name I don't intend to mention here). Hope it will work for you too!"**

| 要点 | 说明 |
|---|---|
| **初见成效** | **这是我第一次见到一种开发方法论（抱歉 Ken，是框架）照着书就能直接奏效——Plug 'n' play（即插即用）** |
| **谁都满意** | **我们所有人都对它满意——开发人员、测试人员、经理** |
| **具体成效** | **它帮助我们走出了一个艰难的处境，并使我们能够在剧烈的市场动荡与人员裁减之下保持专注与势头** |
| **作者的坦白** | **我不该说我感到惊讶，但好吧，我确实惊讶。** 在最初消化了几本该主题的书之后，**Scrum 看起来很好，但好得几乎不像真的**（我们都知道那句话："**当某件事好得不像真的……**"）。所以我**有理由地抱有一点怀疑** |
| **一年后的结论** | **但做了一年 Scrum 之后，我印象足够深刻（我团队里的大多数人也是如此），以至于我大概会在新项目中默认继续使用 Scrum，除非有强烈的理由不这么做** |

> [!warning] 术语纠正（原文括号自嘲）
> 作者写"development methodology"后立刻自我纠正：**"sorry, Ken, a framework"**——**Scrum 是框架（framework），不是方法论（methodology）**（Ken Schwaber 语）。

### Preface – 2nd edition（序言二：第 2 版，p13）

| 要点 | 说明 |
|---|---|
| **时间跨度** | **八年过去了，这本书依然非常受欢迎** |
| **作者感受** | **"Wow! I never could have imagined the impact this little book would make!"**——**我仍然到处碰到把这本书当作敏捷软件开发首要指南的团队、经理、教练和培训师** |
| **为什么要更新** | **"But the thing is, I've learned lots since 2007! So the book really needs an update."** |
| **导师团（原文致谢名单）** | **Jeff Sutherland、Mary 与 Tom Poppendieck、Jerry Weinberg、Alistair Cockburn、Kent Beck、Ron Jeffries、Jeff Patton**——"**我想不出更好的一组顾问了！**" |
| **实践广度** | 也有机会帮助很多公司落地这些想法：**既有处于危机中的公司，也有想变得更好的超成功公司** |

> [!tip] 第 2 版的形态（必背）
> **由于本书是一个真实的案例研究，我不能改变这个故事。发生过的事就是发生了。但我可以对它加以评论！**
> **所以第 2 版就是——原书的注释版（an annotated version of the original book）。像导演剪辑版（director's cut）。**
> **把它想象成：我站在你身后，一边看你读这本书，一边对内容做评论、为你加油，偶尔发出笑声或呻吟。**
> **除本序言外，其它一切都是未经修改的原书；而那些带阴影的框就是我为第 2 版写的评论与反思。**
> **另外我还会引入一些其它公司的例子，主要是 Spotify（因为我最近大部分时间都在那里），也有一些其它地方。**

> [!note] 作者态度
> **"When I reread this old book, I'm surprised by how many things I still agree with. But there are also some pages that I'd like to rip out and say 'What the *&€# was I thinking? Don't do it like that! There's a much better way!'"**
> ——**当我重读这本旧书时，我惊讶于自己仍然认同这么多东西。但也有一些页面，我真想把它撕掉说"我当时到底在想什么？别那样做！有更好的方式！"**
>
> **落款**：**Henrik, March 2015**

---

## PART ONE – Intro

> [!tip] 本部分定位
> 只有 4 页，但**确立了全书的语气与立场**：**Scrum 是框架不是方法论 → 它不会告诉你具体怎么做 → 所以我来告诉你我是怎么做的 → 但你不必照抄**。

### 1. Intro（p15）

> [!abstract] 核心立场
> **"In Ken Schwaber's words, Scrum is not a methodology, it is a framework."**
> ——**用 Ken Schwaber 的话说，Scrum 不是一种方法论，它是一个框架。**
> **这意味着：Scrum 并不会真的告诉你具体该做什么。Darn.（见鬼。）**

| 好消息 / 坏消息 | 说明 |
|---|---|
| **好消息** | **我会极其详尽地告诉你我是怎么做 Scrum 的（in painful excruciating detail）** |
| **坏消息** | **嗯，这只是"我"怎么做 Scrum。这并不意味着你应该照同样的方式做。** |
| **作者的补充** | **事实上，如果我遇到一个不同的情况，我很可能会用不同的方式做。** |

> [!note] 核心考点：Scrum 的力量与痛苦同源
> **"The strength and pain of Scrum is that you are forced to adapt it to your specific situation."**
> ——**Scrum 的力量与痛苦都在于：你被迫把它适配到你特定的处境。**

#### 1.1 本书经验的来源（实验矩阵）

| 维度 | 具体内容 |
|---|---|
| **团队规模** | **约 40 人的开发团队**，**一年的 Scrum 实验** |
| **公司处境** | **处境艰难**：**高加班、严重的质量问题、持续的救火、错过截止日期**等。公司已决定使用 Scrum 但**尚未真正完成实施**（这正是作者的任务） |
| **当时的认知** | 对开发团队的大多数人来说，**"Scrum"只是一个他们偶尔在走廊里听到回响的奇怪流行词，与他们日常工作没有任何关系** |
| **实施深度** | **在一年时间里，我们在公司的所有层级实施了 Scrum** |

**他们实验过的变量（原文清单，必背）**：

| 变量 | 试过的取值 |
|---|---|
| **团队规模** | **3–12 人** |
| **Sprint 长度** | **2–6 周** |
| **"Done" 的定义** | 不同方式 |
| **产品待办列表 / 冲刺待办列表的格式** | **Excel、Jira、索引卡** |
| **测试策略** | 不同方式 |
| **做演示的方式** | 不同方式 |
| **同步多个 Scrum 团队的方式** | 不同方式 |
| **XP 实践** | **不同方式的持续构建、结对编程、测试驱动开发等，以及如何将它们与 Scrum 结合** |

> [!note] 结尾定位
> **"This is a constant learning process so the story does not end here."**——**这是一个持续的学习过程，所以故事到此并未结束。**
> **我相信这家公司会继续学习（只要他们坚持做 sprint 回顾），并就如何在其特定语境下最好地实施 Scrum 获得新的洞察。**

### 2. Disclaimer（免责声明，p17）

> [!warning] 原文明确声明（引用时务必带上）
> **"This document does not claim to represent 'the right way' to do Scrum! It only represents one way to do Scrum, the result of constant refinement over a year's time. You might even decide that we've got it all wrong."**
>
> - **本文档并不声称代表做 Scrum 的"正确方式"！它只代表做 Scrum 的一种方式**，是一年时间里持续改进的结果。**你甚至可能认定我们全搞错了。**
> - **本文档中的一切反映的都是我个人的主观意见，绝不代表 Crisp 或我当前客户的官方声明。**
> - **为此，我有意避免提及任何具体的产品或人。**

### 3. Why I wrote this（我为什么写这个，p17）

| 作者的学习路径 | 说明 |
|---|---|
| 读过 | **相关的 Scrum 与敏捷书籍** |
| 钻研过 | **Scrum 的网站与论坛** |
| 拿过 | **Ken Schwaber 的认证** |
| 追着问过 | **向他（Ken）连珠炮式地提问** |
| 花大量时间 | **与同事讨论** |
| **然而最有价值的信息来源之一** | **真实的战争故事（actual war stories）** |

> [!note] 战争故事的价值（原文）
> **"The war stories turn principles and practices into, well, How Do You Actually Do It. They also helped me identify (and sometimes avoid) typical Scrum newbie mistakes."**
> ——**战争故事把原则与实践变成了"那么你到底怎么去做"。它们也帮助我识别（有时是避免）典型的 Scrum 新手错误。**
>
> **"So, this is my chance to give something back. Here's my war story."**（所以，这是我回馈的机会。这是我的战争故事。）

### 4. But what is Scrum?（那 Scrum 到底是什么？p17）

> [!tip] 原文给新人的四个链接（原样保留）
> - http://agilemanifesto.org/
> - http://www.mountaingoatsoftware.com/scrum
> - http://www.xprogramming.com/xpmag/whatisxp.htm
> - **Check out the Scrum Guide as well. It's now the official description of Scrum, maintained by both Jeff Sutherland and Ken Schwaber.** → http://www.scrumguides.org

> **"If you are too impatient to do that, feel free to just read on. Most of the Scrum jargon is explained as we go along so you might still find this interesting."**
> ——如果你太没耐心，尽管继续往下读。**大部分 Scrum 行话我们会在过程中解释**。

---

## PART TWO – How we do product backlogs

> [!abstract] 本部分主线
> **产品待办列表是 Scrum 的心脏**——但**它不是起点**。
> **起点是客户需求与解决它的愿景**；产品待办列表是**把愿景精炼为具体交付物的结果**。
> 本部分给出：**story 的 6 个字段 + 4 个可选附加字段 + 如何保持在业务层面（As X, I want Y, so that Z）**。

### 5. How we do product backlogs（p19）

#### 5.1 产品待办列表的定位

| 要点 | 说明 |
|---|---|
| **常见说法** | **"The product backlog is the heart of Scrum. This is where it all starts."** |
| **作者的纠正** | **"Er, no, the product backlog isn't the starting point."**——**不，产品待办列表不是起点** |
| **真正的起点** | **一个好的产品始于一个客户需求，以及一个关于如何解决它的愿景** |
| **产品待办列表是什么** | **是把那个愿景精炼成具体交付物的结果** |
| **从愿景到待办列表的旅程** | **可能相当复杂**，已经涌现出大量技术来填补这个空白：**用户故事地图（user-story mapping，读 Jeff Patton 的书，很棒！）、lean UX、影响地图（impact mapping）等等** |
| **警告** | **但不要把那当成"大规模前置设计"的借口！**——**让产品待办列表像其它一切一样，迭代地涌现出来** |

> [!note] 定义
> **产品待办列表基本上就是一个有优先级的需求 / 故事 / 特性 / 随便什么（whatevers）的列表**——**是客户想要的东西，用客户的术语来描述**。
> **我们称这些为故事（stories），或者有时就直接叫待办条目（backlog items）。**

#### 5.2 故事的六个字段（核心）

| 字段 | 说明 |
|---|---|
| **ID** | **唯一标识，只是一个自增数字**。**目的是在重命名故事时不至于丢失对它的追踪** |
| **Name** | **故事的简短描述性名称**，例如 "See your own transaction history."。**要清楚到开发人员和 PO 都能大致明白我们在说什么，并且能把它与其它故事区分开**。**通常 2–10 个词** |
| **Importance** | **PO 给这个故事的重要性评分**，例如 10 或 150。**高 = 更重要** |
| **Initial estimate** | **团队对这个故事相对于其它故事"需要多少工作量"的初始评估**。**单位是故事点（story points），通常大致对应"理想人天（ideal man-days）"** |
| **How to demo** | **在 sprint 演示中该如何演示这个故事的高层描述**。**本质上就是一个简单的测试规格（a simple test spec）**："**先做这个，再做那个，然后这个应该发生**" |
| **Notes** | **任何其它信息、澄清、对其它信息来源的引用等**。**通常非常简短** |

> [!warning] 为什么用 Importance 而不是 Priority（原文解释，易考）
> **"I tend to avoid the term 'priority' since priority 1 is typically considered the 'highest' priority, which gets ugly if you later on decide that something else is even more important. What priority rating should that get? Priority 0? Priority -1?"**
> ——**我倾向于避免使用 "priority" 这个词，因为 priority 1 通常被认为是"最高"优先级；如果后来你决定还有别的东西更重要，这就变得很难看——那它该得什么优先级？Priority 0？Priority −1？**

**Initial estimate 的提问模板（原文，必背）**：

> 问团队：**"if you can take the optimal number of people for this story (not too few and not too many, typically two), and lock yourselves into a room with lots of food and work completely undisturbed, after how many days will you come out with a finished, demonstrable, tested, releasable implementation?"**
>
> ——**"如果你们可以为这个故事安排最优的人数（不太少也不太多，通常是两个），把自己锁进一个房间里、备足食物、完全不受打扰地工作，多少天之后你们能带着一个完成的、可演示的、测试过的、可发布的实现走出来？"**
>
> **如果答案是"三个人锁进房间大约需要四天"，那么初始估算就是 12 个故事点。**

> [!note] 核心考点：相对估算 vs 绝对估算
> **"The important thing is not to get the absolute estimates correct (i.e. that a two-point story should take two days), the important thing is to get the relative estimates correct (i.e. that a two-point story should require about half as much work as a four-point story)."**
> ——**重要的不是让绝对估算准确（即一个 2 点故事应该花 2 天），重要的是让相对估算准确（即一个 2 点故事需要的活应该大约是 4 点故事的一半）。**

> [!tip] How to demo 与 TDD 的关系
> **如果你实践 TDD（测试驱动开发），"How to demo" 这段描述可以被用作你验收测试代码的伪代码。**

#### 5.3 产品待办列表示例（原样保留）

| ID | Name | Imp | Est | How to demo | Notes |
|---|---|---|---|---|---|
| **1** | Deposit | **30** | **5** | Log in, open deposit page, deposit €10, go to my balance page and check that it has increased by €10. | Need a UML sequence diagram. No need to worry about encryption for now. |
| **2** | See your own transaction history | **10** | **8** | Log in, click on "transactions". Do a deposit. Go back to transactions, check that the new deposit shows up. | Use paging to avoid large DB queries. Design similar to view users page. |

> [!note] 作者原话
> **"We experimented with lots of other fields, but at the end of the day, the six fields above were the only ones that we actually used sprint after sprint."**
> ——**我们实验过很多其它字段，但到了最后，上面这六个字段是我们一个 sprint 接一个 sprint 真正在用的唯一几个。**

#### 5.4 第 2 版作者的反思（两处"我现在做得不一样"）

> [!warning] 2015 年作者的自我修正（必背）
> **"There are two things I almost always do differently now."**
>
> | # | 2007 年的做法 | 2015 年的做法 |
> |---|---|---|
> | 1 | 有 **"importance" 列**（用数字打分） | **没有 "importance" 列了。我直接给列表排序。** **几乎所有待办列表管理工具都有拖拽重新排序功能（连 Excel 和 Google Sheets 都有，只要你学会那个绝密快捷键组合）。更简单也更快。** |
> | 2 | 用**人天（man-days）**做估算 | **不用人天了。估算用故事点或 T 恤尺码（S/M/L），甚至干脆不做估算。** |

#### 5.5 产品待办列表的载体与管理

| 2007 年的做法 | 说明 |
|---|---|
| **工具** | **一个开启了共享（sharing enabled）的 Excel 文档，即多个用户可以同时编辑** |
| **所有权** | **正式上，PO 拥有这个文档**，但**我们不想把其它用户锁在外面**——**很多时候开发人员想打开文档澄清某件事或修改估算** |
| **存放位置** | **我们不把它放进版本控制库，而是放在一个共享驱动器上**。**这被证明是允许多个人同时编辑、且不引起锁冲突或合并冲突的最简单方式** |
| **其它工件** | **几乎所有其它工件都放在版本控制库里** |

> [!tip] 2015 年作者的反思
> **"Excel, huh? Wow, those were the days. I would never consider using Excel for backlog management today, unless it's a cloudy version."**
> ——**Excel，哈？哇，那真是过去的日子了。我今天绝不会考虑用 Excel 做待办列表管理，除非它是云端版本。**
> **产品待办列表需要活在一个共享的在线文档里，任何人都能轻松访问和并发编辑。**
> **要么是市面上无数待办管理工具之一（Trello、LeanKit、Jira 很流行），要么是一个 Google Spreadsheet（非常实用！）。**

#### 5.6 Additional story fields（附加字段，p22）

> **"Sometimes we use additional fields in the product backlog, mostly as a convenience for the product owner to help him sort out his priorities"**
> ——**有时我们在产品待办列表里使用附加字段，主要是为了方便 PO 梳理他的优先级。**

| 附加字段 | 说明 |
|---|---|
| **Track** | **对这个故事的粗略分类**，例如 "back office" 或 "optimization"。**这样 PO 就能轻松地把所有 "optimization" 条目过滤出来、把它们的优先级设为低**等 |
| **Components** | **通常实现为 Excel 文档里的"复选框"**，例如 "database, server, client"。**团队或 PO 可以在这里标出实现这个故事会涉及哪些技术组件**。**当你有多个 Scrum 团队时（例如一个 back-office 团队和一个 client 团队），这对每个团队决定接哪些故事很有用** |
| **Requestor** | **PO 可能想追踪是哪个客户或干系人最初提出了这个条目**，以便向其反馈进展 |
| **Bug tracking ID** | **如果你有独立的缺陷跟踪系统（就像我们用 Jira 那样），追踪故事与一个或多个已报告缺陷之间的直接对应关系是很有用的** |

#### 5.7 How we keep the product backlog at a business level（如何保持在业务层面，p23）

> [!abstract] 本节主线
> **技术型故事要"连问 but why?"直到挖出底层业务目标，然后用业务目标重写故事；原来的技术描述降级为一条 note。**

**问题场景**：

| 现象 | 说明 |
|---|---|
| **现象** | **如果 PO 有技术背景，他可能会加入像 "Add indexes to the Events table"（给 Events 表加索引）这样的故事** |
| **追问** | **他为什么想要这个？真正的底层目标大概是类似"加快后台的搜索事件表单"这样的东西** |
| **风险** | **结果可能发现：索引根本不是造成表单慢的瓶颈。可能是完全不同的别的东西** |
| **原则** | **团队通常更适合去弄清楚如何解决某个问题，所以 PO 应该聚焦于业务目标** |

**作者的做法（三步）**：

1. **当我看到这类技术导向的故事时，我通常会对 PO 连问一串 "but why?" 问题，直到我们找到底层目标**；
2. **然后我们用底层目标来重写这个故事**（例如"**speed up the search event form in the back office**"）；
3. **原来的技术描述降级成为一条 note**（例如"**Indexing the event table might solve this**"）。

> [!note] 用户故事模板（作者强烈推荐）
> **"There's an old and well-established template for this: 'As X, I want Y, so that Z.'"**
> 例如：**"As buyer, I want to save my shopping cart, so that I can continue shopping tomorrow."**
> （**作为一个买家，我想保存我的购物车，以便我明天能继续购物。**）
>
> **作者的自嘲**：**"I'm really surprised I hadn't heard of that in 2007! Would have been very convenient."**——**我真的很惊讶我在 2007 年竟然没听说过这个！本来会非常方便。**
>
> **评价**：**现在当然有更精巧的模板可用，但这个简单的模板是一个很好的起点，尤其对那些刚接触敏捷的团队而言。**
> **这个模板迫使你问正确类型的问题，并降低陷入技术细节的风险。**

---

## PART THREE – How we prepare for sprint planning

> [!abstract] 本部分主线
> **一条被反复学到的教训：冲刺规划会议之前，务必让产品待办列表处于良好状态（in shipshape）。**
> 本部分澄清"良好状态"**到底意味着什么**——**不是"所有故事都被完美定义、所有估算都正确、所有优先级都固定"**。

### 6. How we prepare for sprint planning（p25）

> **"OK, sprint planning day is coming at us quickly. One lesson we learn over and over is: Make sure the product backlog is in shipshape before the sprint planning meeting."**

> [!warning] 第 2 版作者的强调
> **"Amen to that! I've seen lots of sprint planning meetings blow up because the product backlog is a mess. You know the saying 'shit in = shit out'? Exactly."**
> ——**深表赞同！我见过大量冲刺规划会议因为产品待办列表一团糟而炸掉。你知道那句"垃圾进 = 垃圾出"吗？正是如此。**

#### 6.1 "良好状态"到底意味着什么（三条"不是"与六条"是"）

> **"And what does that mean? That all stories have to be perfectly well defined? That all estimates have to be correct? That all priorities must be fixed? No, no, and no!"**

**"不是"（三条明确否定）**：

| ❌ | 不是 |
|---|---|
| 1 | 所有故事都必须被完美地定义好 |
| 2 | 所有估算都必须正确 |
| 3 | 所有优先级都必须固定下来 |

**"是"（六条具体要求）**：

| # | 要求 |
|---|---|
| 1 | **产品待办列表应该存在！**（**"Imagine that?"——想想看？**） |
| 2 | **应该只有一个产品待办列表和一个 PO**（**每个产品**） |
| 3 | **所有重要的条目都应该被赋予重要性评分，且是各不相同的重要性评分** |
| 4 | **实际上，低重要性的条目都取相同的值是没问题的**，因为**它们大概反正也不会在冲刺规划会议上被拿出来讨论** |
| 5 | **任何 PO 认为"有一丁点可能被纳入下一个 sprint"的故事，都应该有一个唯一的重要性级别** |
| 6 | **PO 应该理解每一个故事**（**通常他是作者，但在某些情况下是别人添加的需求**，见下） |

#### 6.2 Importance 评分的使用规则（原文详解）

| 规则 | 说明 |
|---|---|
| **只用做排序** | **重要性评分只用来按重要性对条目排序。所以如果 A 的重要性是 20、B 是 100，那仅仅意味着 B 比 A 重要。它并不意味着 B 比 A 重要 5 倍！** |
| **等价性** | **如果 B 的重要性评分是 21，意思完全一样！** |
| **留空档** | **在数字序列中留出空档是有用的**，以防出现一个比 A 重要但比 B 不重要的条目 C。**当然你也可以给 C 用 20.5，但那样很难看，所以我们改为留空档！** |

> [!tip] 第 2 版作者的评论（对应留空档那条）
> **"Bah, just sort the list and you don't need to fiddle with importance ratings."**
> ——**算了吧，直接给列表排序，你就不需要折腾重要性评分了。**

#### 6.3 PO 对故事的理解要求

| 要点 | 说明 |
|---|---|
| **正常情况** | **PO 应该理解每一个故事**（**通常他就是作者**） |
| **例外情况** | **但在某些情况下，是别人在添加需求** |
| **要求的具体程度** | **PO 不需要知道该如何实现（what needs to be implemented），但他应该理解为什么会有这个故事（he should understand why the story is there）** |
| **注意** | **PO 以外的人也会往待办列表里加东西** |

#### 6.4 待办列表载体的其它尝试（原文评估）

| 方案 | 评估 |
|---|---|
| **用 Jira（他们的缺陷跟踪系统）承载产品待办列表** | **我们的大多数 PO 觉得它点击太多（too click-intensive）** |
| **Excel** | **又好又容易直接操作**。**你可以轻松地上色编码、重排条目、临时加列、加注释、导入导出数据等** |
| **Google Spreadsheets** | **同上。而且它在云端。多用户、并发编辑。（Just sayin'。）** |
| **敏捷过程支持工具**（**VersionOne、ScrumWorks、XPlanner** 等） | **我们还没腾出时间测试其中任何一个，但大概会去测** |

#### 6.5 两条权限铁律（必背）

> [!warning] 谁有权做什么
> **PO 以外的人可以向产品待办列表添加故事，但是：**
> - **他们不可以赋予重要性级别——那是 PO 独有的权利（the product owner's sole right）**；
> - **他们也不可以添加时间估算——那是团队独有的权利（the team's sole right）。**

---

## PART FOUR – How we do sprint planning

> [!abstract] 本部分主线（全书最大的一部分，约 36 页）
> **冲刺规划会议产出 5 样东西；PO 必须参加（因为 scope / importance / estimate 三个变量互相依赖）；质量不可谈判（区分内外部质量）；会议必须时间盒；然后依次展开：会议议程 → sprint 长度 → sprint 目标 → 选故事 → 三种估算技术 → 索引卡 → "done" 定义 → 计划扑克 → 澄清故事 → 拆故事 → 拆任务 → 定站会时间地点 → 技术故事 → 缺陷跟踪 vs 待办列表。**

### 7. How we do sprint planning（p29）

| 评价 | 原文 |
|---|---|
| **作者原判断** | **"Sprint planning is a critical meeting, probably the most important event in Scrum (in my subjective opinion of course). A badly executed sprint planning meeting can mess up a whole sprint."** |
| **第 2 版作者的自我修正** | **"Important? Yes. Most important event in Scrum? No! Retrospectives are waaay more important!"**——**重要吗？是的。Scrum 中最重要的事件吗？不是！回顾会议重要得多！** |
| **理由** | **因为运转良好的回顾会议会帮助修复其它坏了的东西。只要其它东西到位（一个好的产品待办列表、一个投入的 PO 与团队等），冲刺规划往往是相当平凡的。** |
| **补充** | **而且 sprinting 不是唯一的敏捷方式——很多团队用看板代替。我甚至为此写了一本小书："Kanban and Scrum: Making the Most of Both"** → http://www.infoq.com/minibooks/kanban-scrum-minibook |

> [!note] 会议目的（原文）
> **"The purpose of the sprint planning meeting is to give the team enough information to be able to work in undisturbed peace for a few weeks, and to give the product owner enough confidence to let them do so."**
> ——**目的是：给团队足够的信息，使其能够不受打扰地安心工作几周；并给 PO 足够的信心，让他愿意放手让他们这么做。**

#### 7.1 冲刺规划会议的具体产出（5 项，必背）

| # | 产出 |
|---|---|
| 1 | **A sprint goal**（一个冲刺目标） |
| 2 | **A list of team members (and their commitment levels, if not 100%)**（团队成员名单，**以及他们的投入程度，如果不是 100% 的话**） |
| 3 | **A sprint backlog**（= 一个被纳入本 sprint 的故事列表） |
| 4 | **A defined sprint demo date**（一个确定的冲刺演示日期） |
| 5 | **A defined time and place for the daily scrum**（一个确定的每日站会的时间与地点） |

### 8. Why the product owner has to attend（p30）

> [!abstract] 本节主线
> **每个故事包含三个高度相互依赖的变量：scope、importance、estimate。** **前两个由 PO 设定，第三个由团队设定。在冲刺规划会议上，这三个变量通过面对面对话被持续微调。**

#### 8.1 三个变量与归属

| 变量 | 由谁设定 |
|---|---|
| **Scope（范围）** | **PO** |
| **Importance（重要性）** | **PO** |
| **Estimate（估算）** | **团队** |

#### 8.2 会议的典型流程（原文）

1. **通常 PO 以"总结他本次 sprint 的目标和最重要的故事"开场**；
2. **接着团队从最重要的故事开始，逐个做时间估算**；
3. **在做这件事的过程中，他们会提出重要的范围问题**——例如：**"Does this 'delete user' story include going through each pending transaction for that user and canceling it?"**（这个"删除用户"故事是否包括遍历该用户的每一笔待处理交易并取消它？）
4. **在某些情况下，答案会让团队感到意外，从而促使他们改变估算**；
5. **在某些情况下，某个故事的时间估算不是 PO 所预期的。这可能促使他改变该故事的重要性。或者改变该故事的范围，而这又会导致团队重新估算……如此往复。**

> [!note] 核心结论
> **"This type of direct collaboration is fundamental to Scrum and, in fact, all agile software development."**
> ——**这种直接协作对 Scrum、乃至对整个敏捷软件开发而言，都是根本性的。**

#### 8.3 PO 就是不肯来怎么办（四条策略，按序尝试）

> **"Sometimes, product owners are reluctant to spend hours with the team doing sprint planning. 'Guys, I've already listed what I want. I don't have time to be at your planning meeting.' That is a pretty serious problem."**

| 顺序 | 策略 |
|---|---|
| **1** | **试着帮助 PO 理解为什么他的直接参与至关重要，并希望他改变主意** |
| **2** | **试着让团队中某个人自愿在会议期间担任 PO 代理（product-owner proxy）**。告诉 PO：**"既然你不能参加我们的会议，我们会让 Jeff 作为你的代理来代表你。他将被完全授权在会议期间代表你更改故事的优先级和范围。我建议你在会前尽量与他同步。如果你不喜欢 Jeff 当代理，请另提一个人选，只要那个人能全程参加我们的会议。"** |
| **3** | **试着说服管理团队指派一个新的 PO** |
| **4** | **推迟 sprint 启动，直到 PO 找到时间参会。在此期间，拒绝承诺任何交付。让团队每天花时间去做他们认为当天最重要的事** |

> [!tip] 第 2 版作者的补充
> **"Good stuff in this section! <patting myself on the back>"**
> **"Just one thing – I strongly recommend separating backlog refinement (estimation, story splitting, etc.) into a separate meeting so that sprint planning can be more focused. Product owner participation is still crucial though, in both meetings."**
> ——**只有一点：我强烈建议把待办列表精炼（估算、故事拆分等）分到一个单独的会议中，这样冲刺规划可以更聚焦。不过 PO 的参与在两个会议中仍然是至关重要的。**

### 9. Why quality is not negotiable（p32）

> [!abstract] 本节主线
> **作者在上面的三角中故意去掉了第四个变量：质量。并把质量拆成"外部质量"与"内部质量"——外部质量属于 scope（PO 可权衡），内部质量绝不可谈判。**

#### 9.1 内部质量 vs 外部质量

| 类型 | 定义 | 例子 |
|---|---|---|
| **External quality（外部质量）** | **系统用户所感知到的质量** | **一个缓慢且反直觉的用户界面，就是外部质量差的例子** |
| **Internal quality（内部质量）** | **通常对用户不可见、但对系统的可维护性有深远影响的问题** | **系统设计一致性、测试覆盖率、代码可读性、重构等** |

> [!note] 两条不对称的规律（必背）
> 1. **一般而言，一个内部质量高的系统仍然可能有很低的外部质量。**
> 2. **但一个内部质量低的系统，很少会有高的外部质量。**
> 3. **在一个腐烂的地基之上，很难建造出好东西。**

#### 9.2 谁说了算

| 质量类型 | 归属 | 说明 |
|---|---|---|
| **外部质量** | **被当作 scope 的一部分** | **在某些情况下，发布一个界面笨拙且缓慢的版本、之后再发布一个清理过的版本，在商业上完全说得通**。**我把这个权衡留给 PO，因为他负责决定范围** |
| **内部质量** | **不在讨论之列（not up for discussion）** | **在任何情况下维护系统质量都是团队的责任，而这是不可谈判的。永远不可。**（**"Well, OK, almost never."**——好吧，几乎从不。） |

#### 9.3 如何识别 PO 在偷偷把内部质量当变量

**识别信号（原文例子）**：

> PO 说：**"OK guys, I respect your time estimate of six story points, but I'm sure you can do some kind of quick fix for this in half the time if you just put your mind to it."**
> （"好吧各位，我尊重你们 6 个故事点的时间估算，但我确信如果你们用心想，一定能用一半的时间做出某种快速修复。"）

> [!warning] 判断方法（原文）
> **Aha! 他在试图把内部质量当作一个变量。我怎么知道的？**
> **因为他想让我们降低这个故事的估算，却不"付出"降低范围的代价。**
> **"quick fix"（快速修复）这个词组应该在你脑子里触发警报……**

#### 9.4 为什么不许这么做 & 正确的应对

| 要点 | 说明 |
|---|---|
| **理由** | **我的经验是：牺牲内部质量几乎总是一个可怕的、可怕的主意。省下的时间被短期和长期的代价远远压过。一旦一个代码库被允许开始腐化，之后就很难再把它恢复。** |
| **正确应对** | **我试着把讨论引向范围（scope）**：**"既然对你来说早一点拿到这个特性很重要，那我们能不能缩小范围，让它实现得更快些？也许我们可以简化错误处理，把'高级错误处理'作为一个独立故事留到以后？或者我们能不能降低其它故事的优先级，以便我们能聚焦在这一个上？"** |
| **长期效果** | **一旦 PO 认识到内部质量不可谈判，他通常会变得相当擅长转而操纵其它变量** |

> [!tip] 第 2 版作者的 pragmatism（务实修正）
> **"In principle, yes. But in practice I tend to be more pragmatic nowadays."**
> ——**原则上是的。但在实践中，我现在倾向于更务实一些。**
> **有时候短期牺牲质量在商业上完全说得通**——例如：**因为下个 sprint 之后有一个非常重要的贸易展**，或者**我们只需要一个原型来验证一个关于用户行为的假设**。
> **但在这些情况下，PO 需要说清楚我们为什么这么做，并承诺在不久的将来让团队偿还技术债**（**有时团队会在产品待办列表里加一个 "clean up" 故事作为提醒**）。
> **高内部质量应当是常态，例外应当被当作例外来对待。**

### 10. Sprint planning meetings that drag on and on…（p34）

> [!note] 关于冲刺规划会议最难的两件事（原文）
> 1. **People don't think they will take so long time…**
> 2. **...but they do!**

> [!warning] 第 2 版作者的强力反驳
> **"No, they don't! Not if you do backlog refinement in a separate meeting."**
> ——**不，不会！只要你把待办列表精炼放到一个单独的会议里。**
>
> **我见过的很多团队每周开一小时做待办列表精炼，这样冲刺规划就能聚焦于——嗯——冲刺规划本身！**
> **这也给了 PO 更多机会在冲刺规划会议之前讨论和改进产品待办列表，从而使会议更短。**
>
> **指导线（Guideline，必背数值）：**
> **冲刺规划会议通常不应超过"sprint 长度每周一小时"**——**对有经验的团队还要少得多**，**所以一个 3 周 sprint 就是 3 小时或更少。**

#### 10.1 时间盒到了还没得出计划，怎么办？

> **"Everything in Scrum is time-boxed. I love that one, simple, consistent rule. We try to stick to it."**

| 选项 | 作者的做法与评价 |
|---|---|
| **直接砍短？** | ✅ **"usually I brutally cut the meeting short. End it. Let the sprint suffer."**——**通常我残忍地把会议砍短。结束它。让 sprint 受点苦。** |
| **具体话术** | **"So, this meeting ends in 10 minutes. We don't have much of a sprint plan really. Should we make do with what we have, or should we schedule another four-hour sprint planning meeting tomorrow at 8 a.m.?"**（这个会议 10 分钟后结束。我们其实没什么像样的 sprint 计划。我们要么将就着用现有的，要么明天早上 8 点再安排一次 4 小时的冲刺规划会议？）——**你可以猜到他们会怎么回答。**:o) |
| **延长一小时？** | ❌ **我试过让会议拖下去。那通常没有任何成效，因为人们累了。如果他们在 2 到 8 小时（或你的时间盒有多长）之内都没能产出一个像样的 sprint 计划，再给一小时他们大概也做不到。** |
| **改到第二天继续？** | ⚠️ **下一个选项其实相当可以接受：安排第二天开新会。只是人们通常没耐心，想赶紧开始 sprint，不想再花好几个小时做计划。** |

> [!note] 砍短的三重收益
> 1. **团队学到了非常宝贵的一课，下一次冲刺规划会议会高效得多**；
> 2. **当你提出一个他们此前会觉得太长的会议时长时，人们的抵触会小很多**；
> 3. **学会遵守你的时间盒，学会设定现实的时间盒长度。这既适用于会议长度，也适用于 sprint 长度。**

> [!warning] 一个真实反例（必背）
> **我曾遇到一个团队说："我们试过 Scrum，讨厌它，不会再做了！"**
> **问为什么** → "**会议太多！我们从来没做成任何事。**"
> **问哪个会议最花时间** → "**冲刺规划。**"
> **问它花了多久** → "**Two or three days!**（两三天！）"
> **每个 sprint 花两三天做计划？！难怪他们讨厌它！他们漏掉了时间盒规则：先决定你愿意投入多少时间，然后坚持它！**
> **Scrum 就像任何其它工具——你可以用锤子造东西，也可以用锤子砸自己的拇指。无论哪种，都别怪工具。**

### 11. Sprint-planning-meeting agenda（p35）

> [!tip] 作用
> **为冲刺规划会议准备某种初步的日程安排，会降低打破时间盒的风险。**

**典型日程（原样保留）**：

```
Sprint planning meeting: 13:00-17:00（每小时休息 10 分钟）

13:00-13:30  Product owner goes through sprint goal and summarizes product backlog.
             Demo place, date, and time is set.
13:30-15:00  Team time-estimates, and breaks down items as necessary.
             Product owner updates importance ratings as necessary.
             Items are clarified. "How to demo" is filled in for all high-importance items.
15:00-16:00  Team selects stories to be included in sprint.
             Do velocity calculations as a reality check.
16:00-17:00  Select time and place for daily scrum (if different from last sprint).
             Further breakdown of stories into tasks.
```

> [!warning] 第 2 版作者的关键评论（必背）
> **"That bit between 13:30 and 15:00, that's product backlog refinement (I used to call it 'backlog grooming' but learned that grooming means Bad Things in some cultures). Cut that out to a separate meeting and, ta-da, you get shorter and sweeter sprint planning meetings."**
>
> ——**13:30 到 15:00 那一段就是产品待办列表精炼（我以前叫它 "backlog grooming"，但后来了解到在某些文化里 grooming 意味着不好的事情）。把它切出去成为一个单独的会议，当当——你就得到了更短更甜的冲刺规划会议。**
> **当然可能需要一些小的调整，但大部分待办列表精炼应该在冲刺规划之前完成。**

> [!note] 灵活性
> **这个日程绝不是被严格强制执行的。Scrum Master 可以随着会议推进按需延长或缩短各个子时间盒。**

### 12. Defining the sprint length（p36）

> [!abstract] 本节主线
> **短 sprint 好 vs 长 sprint 好 → 是一个折中 → 他们的答案是 3 周 → 一旦选定就长期坚持（形成"公司心跳"）。**

#### 12.1 短 vs 长的利弊对比

| 短 sprint 的好处 | 长 sprint 的好处 |
|---|---|
| **让公司"敏捷"，即能经常改变方向** | **团队有更多时间建立起势头（momentum）** |
| **短反馈周期** | **有更多余地从问题中恢复，且仍能达成 sprint 目标** |
| **更频繁的交付** | **在冲刺规划会议、演示等方面开销更少** |
| **更频繁的客户反馈** | — |
| **更少时间花在朝错误方向奔跑上** | — |
| **学得更快、改进得更快** | — |

> [!note] 立场差异
> **一般而言，PO 喜欢短 sprint，开发人员喜欢长 sprint。所以 sprint 长度是一个妥协。**

#### 12.2 他们的结论与经验数据

| 结论 | 说明 |
|---|---|
| **最喜欢的长度** | **三周（three weeks）**。**我们的大多数团队（但不是全部）做 3 周 sprint** |
| **理由** | **短到足以给我们足够的公司级敏捷性，长到足以让团队达到流动状态（flow）并从 sprint 中出现的问题中恢复** |
| **初期该怎么做** | **初期一定要实验 sprint 长度。不要花太多时间分析，就选一个像样的长度试一两个 sprint，然后改长度** |
| **选定之后** | **一旦你决定了最喜欢多长，就在一段较长的时间里坚持它** |
| **坚持的效果** | **有时它会感觉稍微太长，有时稍微太短。但通过保持相同长度，这就变成了一种"公司心跳"（corporate heartbeat），每个人都舒服地安顿进去。关于发布日期之类不会有争论，因为每个人都知道每三周就有一次发布，句号** |

> [!warning] 经验数值（作者的观察，必背）
> **我遇到的大多数 Scrum 团队（事实上几乎全部）最终做 2 周或 3 周的 sprint。**
> - **一周几乎总是太短**："**我们才刚开始这个 sprint，现在就已经在计划演示了！压力大！我们从来没有真正进入状态并享受开发流动！**"
> - **四周几乎总是太长**："**我们的计划会议是折磨，而且我们的 sprint 不断被打断！**"
> （**只是一个观察。**）

### 13. Defining the sprint goal（p37）

> [!abstract] 本节主线
> **sprint 目标很难想出来，但值得挤出来。差一半的目标也好过没有。**

| 要点 | 说明 |
|---|---|
| **现象** | **几乎每次都会发生：在冲刺规划会议的某个时刻，我问"那么这个 sprint 的目标是什么？"，大家都只是茫然地盯着我，PO 皱起眉头、挠着下巴** |
| **为什么难** | **出于某种原因，想出一个 sprint 目标就是很难** |
| **作者的建议** | **但我发现把它挤出来真的很值。Better a half-crappy goal than none at all.**（**一个烂一半的目标也总比没有好**） |
| **目标的例子** | **"make more money"、"complete the three top-priority stories"、"impress the CEO"、"make the system good enough to deploy to a live beta group"、"add basic back office support"，或随便什么** |
| **关键要求** | **重要的是：它应该用业务术语，而不是技术术语来表达。这意味着用团队之外的人能听懂的术语** |

#### 13.1 如何把它"套"出来

> [!note] 黄金提问（原文）
> **"The sprint goal should answer the fundamental question 'Why are we doing this sprint? Why don't we all just go on vacation instead?'"**
> ——**sprint 目标应该回答那个根本问题："我们为什么要做这个 sprint？我们为什么不干脆都去度假算了？"**
> **事实上，从 PO 那里把 sprint 目标"哄"出来的一种方式，就是字面上问这个问题。**

> [!warning] 有效性检查
> **目标应该是某种尚未被达成的东西。**
> **"Impress the CEO" 可能是个不错的目标，但如果他对系统现在的样子已经很满意了，那就不是了。在那种情况下，所有人都可以回家了，而 sprint 目标仍然会被达成。**

#### 13.2 sprint 目标的价值与第 2 版的修正

| 维度 | 说明 |
|---|---|
| **价值** | **sprint 目标在冲刺规划期间可能显得相当傻气、做作（silly and contrived），但它常常在 sprint 中期派上用场——那时人们开始搞不清自己该做什么** |
| **多团队场景** | **如果你有多个 Scrum 团队（像我们一样）在做不同的产品，能够把所有团队的 sprint 目标列在一个 wiki 页面（或随便什么）上、并放在显著位置，是非常有用的**——**这样公司里的每个人（不只是高层管理）都知道公司在做什么——以及为什么！** |
| **第 2 版的修正** | **Scrum Guide 也同意这一点，说所有 sprint 都应该有 sprint 目标。但我发现"在 sprint 级别有一个目标"并不重要；有一个覆盖若干 sprint 或下一个发布周期的更高层目标，也同样可行。** |
| **真正的底线** | **只要确保一个 sprint 不止是"让我们敲掉一堆故事"就行，否则你可能会发现团队患上了严重的"Boring"（无聊症）。** |

### 14. Deciding which stories to include in the sprint（p38）

> [!note] 定位
> **冲刺规划会议的主要活动之一就是决定把哪些故事纳入 sprint**——**更具体地说，是把产品待办列表里的哪些故事复制到冲刺待办列表。**

> [!info] 建议复习原书图表：第 39 页 - 产品待办列表 → 冲刺待办列表的示意图
> 核心结论：**每个矩形代表一个故事，按重要性排序（最重要的在列表顶部）**；**矩形的大小代表该故事的大小（即以故事点为单位的估算）**；**蓝色花括号的高度代表团队的估算 velocity**，即团队相信下个 sprint 能完成多少故事点。
> **冲刺待办列表（右侧）是产品待办列表中故事的一个快照，代表团队本 sprint 将承诺的故事列表。**

> [!warning] 决策权归属（Nokia 测试相关）
> **"The team decides how many stories to include in the sprint. Not the product owner or anybody else."**
> ——**由团队决定把多少故事纳入 sprint。不是 PO，也不是任何其他人。**

**由此引出两个问题（本节先答第二个）**：
1. How does the team decide which stories to include in the sprint?
2. **How can the product owner affect their decision?**

#### 14.1 How can product owner affect which stories make it to the sprint?（p40）

**场景**：PO 很失望故事 D 没能被纳入 sprint。他在冲刺规划会议上有哪些选项？

| # | 选项 | 机制 |
|---|---|---|
| **1** | **Reprioritize（重排优先级）** | **如果他把 D 赋予最高的重要性级别，团队就有义务先把它加进 sprint**（**在本例中会把故事 C 挤出去**） |
| **2** | **Change the scope（改变范围）** | **缩小故事 A 的范围，直到团队相信故事 D 能塞进 sprint** |
| **3** | **Split a story（拆分故事）** | **PO 可能认定故事 A 的某些方面其实没那么重要，于是把 A 拆成 A1 和 A2 两个故事，并赋予不同的重要性级别** |

> [!note] 结论
> **"As you see, although the product owner normally can't control the estimated velocity, there are many ways in which he can influence which stories make it into the sprint."**
> ——**虽然 PO 通常无法控制估算的 velocity，但他有很多方式可以影响哪些故事能进入 sprint。**

#### 14.2 How does the team decide which stories to include in the sprint?（p41）

**两种技术**：**1. Gut feel（直觉）　2. Velocity calculations（velocity 计算）**

### 15. Estimating using gut feel（p42）

> [!abstract] 本节是一段完整的对话示例，展示"直觉估算法"怎么跑。

**原书对话（重构为步骤）**：

| 轮次 | Scrum Master | 团队 / PO |
|---|---|---|
| 1 | **指着产品待办列表里最重要的条目**："Hey guys, can we finish story A in this sprint?" | **Lisa**："Duh. Of course we can. We have three weeks, and that's a pretty trivial feature." |
| 2 | **指着第二重要的条目**："OK, what if we add story B as well?" | **Tom 和 Lisa（齐声）**："Still a no-brainer." |
| 3 | "OK, what about story A and B and C then?" | **Sam（对 PO）**："Does story C include advanced error handling?" → **PO**："No, you can skip that for now. Just implement basic error handling." → **Sam**："Then C should be fine as well." |
| 4 | "OK, what if we add story D?" | **Lisa**："Hmm...." / **Tom**："I think we could do it." |
| 5 | **追问置信度**："90% confident? 50%?" | **Lisa 和 Tom**："Pretty much 90%." |
| 6 | "OK, D is in then. What if we add story E?" | **Sam**："Maybe." → 追问 → **Sam**："I'd say closer to 50%." / **Lisa**："I'm doubtful." |
| 7 | **收尾**："OK, then we leave it out. We'll commit to A, B, C, and D. We will of course finish E if we can, but nobody should count on it so we'll leave it out of the sprint plan. How about that?" | **Everybody**："OK!" |

> [!tip] 关键技巧（必背）
> **Scrum Master 不是问"能不能做完"，而是问"你有多大信心？"——用 90% / 50% 这样的置信度刻度。**
> **纳入标准：置信度 90% 就进；50% 就出。**
> **对没纳入的故事也要说清楚："We will of course finish E if we can, but nobody should count on it."**

> [!note] 适用范围
> **"Gut feel works pretty well for small teams and short sprints."**
> ——**直觉法对小团队和短 sprint 工作得相当好。**

### 16. Estimating using velocity calculations（p43）

> [!abstract] 本节主线
> **velocity 计算法两步：① 决定估算 velocity；② 计算在不超出估算 velocity 的前提下能加多少故事。**

#### 16.1 Velocity 的定义与性质

| 要点 | 说明 |
|---|---|
| **定义** | **Velocity 是对"已完成工作量（amount of work done）"的一种度量，其中每个条目按其初始估算被加权** |
| **计算口径** | **实际 velocity 基于每个故事的初始估算。sprint 期间对故事时间估算所做的任何更新都被忽略** |
| **常见的质疑（原文替读者问出）** | **"How is this useful? A high or low velocity may depend on a whole bunch of factors! Dimwitted programmers, incorrect initial estimates, scope creep, unplanned disturbances during sprint, etc.!"** |
| **作者的回答** | **我同意，它是一个粗糙的数字。但比起什么都没有，它仍然是一个有用的数字。它给了你一些硬事实："不管原因是什么，这就是'我们以为能做多少'与'我们实际做了多少'之间的大致差距。"** |

> [!warning] 为什么"几乎完成"的故事不给部分点数？（必背）
> **这恰恰是为了强调：Scrum（乃至整个敏捷软件开发与精益制造）是关于把东西彻底地、可交付地完成！**
> **半成品的价值是零（事实上可能是负的）。**
> **想深入了解可读 Donald Reinertsen 的《Managing the Design Factory》或 Poppendieck 夫妇的任何一本书。**

#### 16.2 估算 velocity 的两条路径

**路径 A：Yesterday's weather（昨日天气）**

| 要点 | 说明 |
|---|---|
| **做法** | **一个非常简单的方法是看团队的历史：他们在过去几个 sprint 的 velocity 是多少？然后假设下个 sprint 的 velocity 大致相同** |
| **名称** | **Yesterday's weather** |
| **适用条件** | **只对已经做过几个 sprint（因而有统计数据可用）的团队可行**，且**下个 sprint 会以大致相同的方式进行，团队规模相同、工作条件相同等** |

**路径 B：资源计算 + focus factor**

**原文示例（逐步计算）**：

| 步骤 | 数值 |
|---|---|
| 计划一个 **3 周 sprint（15 个工作日）** | — |
| 团队 **4 人** | — |
| **Lisa 休假 2 天**；**Dave 只有 50% 可用，且休假 1 天** | — |
| **合计可用人天** | **50 man-days** |

> [!warning] 第 2 版作者对此整段的评价（必背）
> **"Warning: here's the part I really hate. I'd like to rip out the next few pages! But go ahead and read it if you are curious, and I'll explain why afterwards."**
> ——**警告：接下来是我真的很讨厌的部分。我真想把这几页撕掉！不过如果你好奇就读下去，之后我会解释为什么。**

#### 16.3 Focus factor（专注因子）

> [!note] 为什么 50 人天 ≠ 估算 velocity = 50
> **因为我们的估算单位是故事点，而在我们的情况下故事点大致对应"理想人天（ideal man-days）"。**
> **一个理想人天是一个完全高效、不受打扰的一天，而这是罕见的。**
> **此外，我们还必须考虑诸如"未计划的工作被加进 sprint"、"人们生病"等事情。**
> **所以我们的估算 velocity 肯定会小于 50。但小多少？我们为此使用术语 "focus factor"（专注因子）。**

| 要点 | 说明 |
|---|---|
| **定义** | **Focus factor 是对"团队有多专注"的一个估算** |
| **低 focus factor 意味着** | **团队预期会有很多干扰，或者预期他们自己的时间估算偏乐观** |
| **最佳确定方式** | **看上一个 sprint（或者更好，取最近几个 sprint 的平均值）** |
| **Actual velocity 的算法** | **上一个 sprint 中所有已完成故事的初始估算之和** |

**完整算例（原文，必背）**：

| 输入 | 数值 |
|---|---|
| 上个 sprint 实际完成 | **18 story points** |
| 当时团队 | **3 人（Tom、Lisa、Sam）**，工作 3 周 = **45 man-days** |
| 下个 sprint | **新来的 Dave 加入**；考虑休假等因素，可用 **50 man-days** |
| **估算 velocity** | **20 story points** |
| **含义** | **团队应该往 sprint 里加故事，直到加总约等于 20** |

**选故事的实际操作**：

| 选项 | 合计 |
|---|---|
| **取前 4 个故事** | **19 story points** ✅（**他们选了这个，因为最接近 20**） |
| **取前 5 个故事** | **24 story points** |

> [!note] 规则
> **"When in doubt, choose fewer stories."**（**拿不准时，选更少的故事。**）
> **由于这四个故事加起来是 19 个故事点，他们本 sprint 的最终估算 velocity 就是 19。**

#### 16.4 Focus factor 的调整与默认值

| 情境 | 调整 |
|---|---|
| **上个 sprint 异常糟糕**（例如大部分人病了一周） | **可以安全地假设你不会再那么倒霉 → 下个 sprint 可以估一个更高的 focus factor** |
| **团队最近装了一套闪电般快的持续构建系统** | **也可以因此提高 focus factor** |
| **有新人在本 sprint 加入** | **需要降低 focus factor，以把他的培训考虑进去** |
| **通用原则** | **只要可能，就回看几个 sprint 并把数字平均，以得到更可靠的估算** |
| **全新团队、没有统计数据** | **看处境相似的其它团队的 focus factor** |
| **连其它团队也没有** | **猜一个 focus factor。好消息是：你的猜测只适用于第一个 sprint。之后你就会有统计数据，可以持续度量并改进你的 focus factor 与估算 velocity** |
| **作者对全新团队使用的默认 focus factor** | **70%**（**因为我们其它大多数团队随着时间推移都落在了那里**） |

> [!warning] 第 2 版作者的强烈反对（必背，这是全书最明确的"我现在不这么做了"之一）
> **"Bla bla bla. Bunch of math mumbo jumbo. Just use yesterday's weather (or gut feel if you don't have data) and ignore this focus factor nonsense."**
> **"OK, that's the end of the painful section. I never use focus factor any more because it takes time, gives a false sense of accuracy, and forces you to estimate stories in ideal man-days."**
>
> **我不再使用 focus factor 的三个理由：**
> 1. **它花时间**；
> 2. **它给人一种虚假的精确感（a false sense of accuracy）**；
> 3. **它迫使你用"理想人天"来估算故事。**
>
> **另外，focus factor 携带了一个假设：人越多 = velocity 越高。有时这是对的，有时不是。**
> - **如果我们给团队加一个新人，velocity 通常会在头一两个 sprint 下降**，因为**人们要花时间带新人上手**；
> - **如果一个团队变得太大（比如 10+ 人），velocity 肯定会下降**；
> - **而且"focus factor"这个短语暗示：小于 100% 的值就意味着团队不专注——这给管理层传递了非常误导的信息。**

> [!tip] 第 2 版作者推荐的做法（直接用）
> **跳过所有 focus factor 和人天这套东西。**
> 1. **就看看过去几个 sprint 你完成了多少**——**数故事点，或者如果你根本没有估算，干脆就数故事的个数**；
> 2. **然后大致抓那么多个故事放进这个 sprint**；
> 3. **如果本 sprint 有已计划的干扰（比如两个人去上了一门课），就去掉几个故事，直到感觉刚刚好**；
> 4. **你的历史数据越少，就越需要依赖直觉。**
>
> **这样做，你的冲刺规划会议会更短、更有效、更有趣。而且反直觉的是：你的计划最终可能会更准确。**

### 17. Which estimating technique do we use?（p47）

| 技术 | 说明 |
|---|---|
| 1 | **Gut feeling（直觉）** |
| 2 | **Velocity calculation based on yesterday's weather（基于昨日天气的 velocity 计算）** |
| 3 | **Velocity calculation based on available man-days and estimated focus factor（基于可用人天与估算 focus factor 的 velocity 计算）** |

**他们的实际做法（2007）**：

1. **通常在一定程度上结合所有这些技术。其实花不了多长时间**；
2. **看上个 sprint 的 focus factor 与实际 velocity**；
3. **看本 sprint 的总资源可用情况，并估算一个 focus factor**；
4. **讨论这两个 focus factor 之间的差异，并按需做调整**；
5. **一旦有了初步的待纳入故事列表，我做一次"直觉检查"**——**请团队暂时忽略数字，只想一想：这感觉是不是一个现实的、可以咬下的一块？如果感觉太多，我们就去掉一两个故事。反之亦然。**

> [!note] 目的与手段的区分（原文结论）
> **"At the end of the day, the goal is simply to decide which stories to include in the sprint. Focus factor, resource availability, and estimated velocity are just a means to achieve that end."**
> ——**说到底，目标只是决定把哪些故事纳入 sprint。focus factor、资源可用性和估算 velocity 都只是达成该目的的手段。**

### 18. Why we use index cards（p48）

> [!abstract] 本节主线
> **用投影仪 + Excel 的做法"通常很烂"；改用"索引卡贴到墙上（或大桌子上）"是一个远胜的用户界面。**

#### 18.1 默认做法为什么糟

| 步骤 | 现象 |
|---|---|
| **做法** | **团队默认会打开投影仪、显示基于 Excel 的待办列表，然后由一个人（通常是 PO 或 Scrum Master）拿着键盘，嘟嘟囔囔地过每一个故事并请大家讨论。当团队和 PO 讨论优先级与细节时，那个拿键盘的人直接在 Excel 里更新故事** |
| **评价** | **Sounds good? Well it isn't. It usually sucks.**（听起来不错？嗯，不是。它通常很烂。） |
| **更糟的是** | **团队通常直到会议快结束、意识到自己还没能过完整个故事列表时，才会注意到它很烂** |

#### 18.2 索引卡方案的五个优势（必背）

| # | 优势 |
|---|---|
| 1 | **People stand up and walk around => they stay awake and alert longer.**（**人们站起来、走来走去 ⇒ 他们保持清醒和警觉的时间更长**） |
| 2 | **Everybody feels more personally involved**（**每个人都感觉更亲身参与**），**而不只是那个拿键盘的人** |
| 3 | **Multiple stories can be edited simultaneously.**（**多个故事可以被同时编辑**） |
| 4 | **Reprioritizing is trivial – just move the index cards around.**（**重排优先级是小事一桩——只需把索引卡挪来挪去**） |
| 5 | **After the meeting, the index cards can be carried right off to the team room and be used as a wall-based task board**（**会后索引卡可以直接被拿到团队房间，当作基于墙面的任务板使用**） |

> [!tip] 制作方式
> **你可以手写，或者（就像我们通常做的那样）用一个简单的脚本直接从产品待办列表生成可打印的索引卡。**
> **P.S. 该脚本在我的博客上提供：http://blog.crisp.se/henrikkniberg**
> **找到该脚本最简单的方式是 google "index card generator"。**

> [!note] 第 2 版作者的补充
> **"Can't believe that old hack is still going strong! Some kind people have helped port it to Google Spreadsheets as well. Any decent backlog management tool will have a print function like this. Experiment with different tools and find what works best in your context."**
> **"Just make sure you are adapting the tool to your process, and not vice versa."**（**确保你在把工具适配到你的流程，而不是反过来。**）

#### 18.3 会后同步与 Importance 字段的处理

| 要点 | 说明 |
|---|---|
| **会后同步** | **冲刺规划会议之后，我们的 Scrum Master 会手工把物理故事索引卡上所做的任何更改更新回基于 Excel 的产品待办列表**。**是的，这有一点管理上的麻烦，但考虑到用物理索引卡能让冲刺规划会议高效得多，我们觉得这完全可以接受** |
| **卡上的 Importance 字段** | **这是打印时 Excel 产品待办列表中指定的重要性**。**把它印在卡上，便于按重要性物理排序**（**通常我们把更重要的放左边，不那么重要的放右边**） |
| **上墙之后** | **然而，一旦卡片上了墙，你就可以忽略那个重要性评分，转而用墙上的物理顺序来表示相对重要性。如果 PO 交换了两个条目，别浪费时间更新纸上的重要性评分。只要确保会后更新 Excel 产品待办列表里的重要性评分就行** |
| **第 2 版作者** | **"Or just skip importance ratings. Oops, I already said that a few times. Am I repeating myself? Am I repeating myself?"**（**或者干脆跳过重要性评分。哎呀，我已经说过好几次了。**） |

#### 18.4 用索引卡做任务分解

> [!tip] 术语说明（原文趣闻）
> **"Time estimates are usually easier to do (and more accurate) if a story is broken down into tasks. Actually, we use the term 'activity' because the word 'task' means something completely different in Swedish. :o)"**
> ——**我们用 "activity" 这个词，因为 "task" 在瑞典语里意思是完全不同的东西。**

- **做法**：**你可以让团队分成两人一组，并行地各自分解一个故事**；
- **物理实现**：**在每个故事下面加小便利贴（Post-it notes），每张便利贴代表该故事中的一个任务**。

**为什么不把任务分解同步回 Excel（两条理由）**：

| # | 理由 |
|---|---|
| 1 | **任务分解通常是相当易变的**——**它们在 sprint 期间被频繁更改和精炼**，所以**让产品待办列表 Excel 保持同步太麻烦** |
| 2 | **PO 反正不需要在这个细节层级上参与** |

> **正如故事索引卡一样，任务分解的便利贴可以直接被复用在冲刺待办列表中。**

### 19. Definition of "done"（p51）

> [!abstract] 本节主线
> **PO 与团队必须对 "done" 的定义达成一致——非常重要（"VERY important!"）。**

| 要点 | 说明 |
|---|---|
| **问题** | **一个故事在"所有代码都签入了"时就完成了吗？还是只有在它被部署到测试环境、并由集成测试团队验证之后才算完成？** |
| **他们的首选定义** | **只要可能，我们使用 "ready to deploy to production"（可以部署到生产环境）** |
| **退而求其次** | **有时我们不得不将就使用 "deployed on test server and ready for acceptance test"（已部署到测试服务器、可以进行验收测试）** |
| **早期做法** | **一开始，我们为此准备了详细的清单** |
| **后来简化为** | **"a story is done when the tester in the Scrum team says so"（一个故事在 Scrum 团队里的测试人员说它完成了时就完成了）**。然后**由测试人员负责确保 PO 的意图被团队理解，并确保该条目"完成"到足以通过已接受的 done 定义** |

> [!warning] 第 2 版作者的修正（必背）
> **"OK, that's a bit lame. A concrete checklist is more useful – just make sure it isn't too long. Treat it as a default, not Holy Scripture."**
> ——**好吧，那有点弱。一张具体的清单更有用——只要确保它不太长。把它当作默认值，而不是圣经。**
> **聚焦于人们容易忘记的事情**（例如 "**update the release notes**"、"**no added technical debt**"、"**get real user feedback**"）。

> [!note] 另一个重要认识：不能一刀切
> **"We've come to realize that all stories cannot be treated the same."**
> **一个叫 "Query users form" 的故事与一个叫 "Operations manual"（运维手册）的故事会被非常不同地对待。**
> **在后者的情况下，"done" 的定义可能就只是"被运维团队接受"。**
> **这就是为什么常识常常比正式清单更好。**
>
> **如果你经常在 done 的定义上遇到困惑（我们一开始就是这样），你大概应该在每个单独的故事上都有一个 "definition of done" 字段。**

> [!tip] 关联概念
> **"definition of ready"（就绪定义）**——见第 20 节：它是**"一个故事什么时候可以被拉进 sprint"的清单**，与 "definition of done"（**什么时候算完成**）相对。**非常有用。**

### 20. Time estimating using planning poker（p52）

> [!abstract] 本节主线
> **为什么估算要是团队活动 + 计划扑克的完整流程 + 牌面数字为什么非线性 + 特殊牌含义。**

#### 20.1 为什么要每个人都估算每个故事（四条理由，必背）

| # | 理由 |
|---|---|
| 1 | **在做计划时，我们通常不知道究竟谁会实现哪些故事的哪些部分** |
| 2 | **故事通常涉及多个人和不同类型的专长**（**用户界面设计、编码、测试等**） |
| 3 | **为了给出一个估算，团队成员需要对这个故事是关于什么的有所理解。通过要求每个人都估算每个条目，我们确保每个团队成员都理解每个条目是关于什么的**。这**提高了团队成员在 sprint 期间互相帮忙的可能性**，也**提高了关于故事的重要问题被早早提出的可能性** |
| 4 | **当要求每个人都估算一个故事时，我们经常会发现分歧——两个不同的团队成员对同一个故事给出了截然不同的估算。这类事情早发现早讨论比晚发现晚讨论好** |

> [!warning] 锚定效应（计划扑克要解决的问题）
> **"If you ask the team to provide an estimate, normally the person who understands the story best will be the first one to blurt one out. Unfortunately, this will strongly affect everybody else's estimates."**
> ——**如果你让团队给出一个估算，通常最理解该故事的那个人会第一个脱口而出。不幸的是，这会强烈影响其他所有人的估算。**

#### 20.2 计划扑克流程（逐步）

| 步骤 | 做法 |
|---|---|
| 0 | **每个团队成员拿到一副 13 张的牌** |
| 1 | **每当要估算一个故事时，每个团队成员选一张代表他的时间估算（以故事点为单位）的牌，牌面朝下放在桌上** |
| 2 | **当所有成员都放好后，桌上的牌被同时翻开** |
| 3 | **这样，每个团队成员都被迫独立思考，而不是依赖别人的估算** |
| 4 | **如果两个估算之间存在很大分歧，团队讨论这些差异，并试图就该故事所包含的工作建立一个共同的图景。他们可能会做某种任务分解** |
| 5 | **之后，团队重新估算。这个循环被重复，直到时间估算收敛（converge）——即该故事的所有估算大致相同** |

> [!note] 出处趣闻（原文）
> **计划扑克（planning poker）这个技术"是 Mike Cohn 造的词，我想"**。
> **但 Mike 说他是跟 James Grenning 学的，而 James 大概会说他的点子又来自别人。没关系，我们都站在巨人的肩膀上。**

> [!tip] 商业信息（原文原样保留）
> **我们在 planningpoker.crisp.se 卖这些牌。它们现在比照片上更酷，不过你 google 一下大概能找到更便宜的。**
> **在那个站点上，我们还卖一种很酷的东西叫 Jimmy Cards，是我的同事 Jimmy 做的（是的，我们给这个牌起名字时遇到了困难）。**

#### 20.3 三条关键规则

> [!warning] 规则一：估算的是"总量"不是"自己那部分"
> **"It is important to remind team members that they are to estimate the total amount of work involved in the story. Not just their part of the work. The tester should not just estimate the amount of testing work."**
> ——**必须提醒团队成员：他们要估算的是这个故事所涉及的工作总量，而不只是他们自己那部分工作。测试人员不应该只估算测试工作量。**

> [!note] 规则二：数字序列是非线性的
> **注意这个数字序列是非线性的。例如 40 和 100 之间什么都没有。为什么？**
> **这是为了避免对大的时间估算产生虚假的精确感。如果一个故事被估为大约 20 个故事点，去讨论它到底应该是 20 还是 18 还是 21 是没有意义的。我们所知道的全部只是：这是一个大故事，而且它很难估算。所以 20 就是我们的大致猜测。**
> **想要更详细的估算？那就把故事拆成更小的故事，然后去估算那些更小的故事！**

> [!warning] 规则三：不许拼牌
> **"And no, you can't cheat by combining a 5 and a 2 to make a 7. You have to choose either 5 or 8; there is no 7."**
> ——**不，你不能靠把一张 5 和一张 2 拼成 7 来作弊。你必须选 5 或 8；没有 7。**

#### 20.4 特殊牌的含义（必背）

| 牌 | 含义 |
|---|---|
| **0** | **"This story is already done"（这个故事已经完成了）**，或 **"this story is pretty much nothing, just a few minutes of work"（这个故事基本不算什么，就几分钟的活）** |
| **?** | **"I have absolutely no idea at all. None."（我完全没有概念。一点都没有。）** |
| **Coffee cup（咖啡杯）** | **"I'm too tired to think. Let's take a short break."（我累得想不动了。我们休息一会儿吧。）** |

> [!tip] 另一副更酷的牌（原文提及）
> **另一家公司做出了更酷的一副牌：No Bullshit estimation cards（estimation.lunarlogic.io）。它只有三张牌：**
> - **1（one）**
> - **TFB（too f*cking big）**
> - **NFC（no f*cking clue）**
>
> **相当酷！我希望那是我想出来的。不过咖啡杯那张牌我确实要认领版权。**

### 21. Clarifying stories（p55）

> [!abstract] 本节主线
> **"最糟的情况是：团队在冲刺演示上自豪地演示一个新特性，PO 皱起眉头说'嗯，那是挺漂亮，但那不是我要的！'"**

| 要点 | 说明 |
|---|---|
| **能否完全避免误解** | **你如何确保 PO 对一个故事的理解与团队的理解一致？或者每个团队成员对每个故事的理解一致？嗯，你做不到。但有一些简单的技术可以识别最明显的误解。** |
| **最简单的技术** | **就是确保每个故事（更具体地说，每个重要性高到足以被本 sprint 考虑的故事）的所有字段都被填上了** |
| **这个叫什么** | **有人称之为 "definition of ready"（就绪定义）。所以 "definition of done" 是"一个故事何时算完成"的清单，而 "definition of ready" 是"一个故事何时可以被拉进 sprint"的清单。非常有用。** |

#### 21.1 两个真实案例（必看）

**Example 1：缺"估算"字段暴露的误解**

| 步骤 | 经过 |
|---|---|
| 1 | **团队和 PO 对 sprint 计划很满意，准备结束会议。Scrum Master 说："等一下。这个叫 'Add user' 的故事没有估算。我们来估一下！"** |
| 2 | **经过几轮计划扑克，团队一致同意是 20 个故事点** |
| 3 | **PO 愤怒地站起来："Whaaaat?!"（什么？！）** |
| 4 | **经过几分钟激烈讨论，发现团队误解了 "Add user" 的范围**——**他们以为这意味着"一个漂亮的 Web GUI，可以添加、移除、删除和搜索用户"，而 PO 只是想说"通过手工对 DB 执行 SQL 来添加用户"** |
| 5 | **他们重新估算，落在 5 个故事点** |

**Example 2：缺"How to demo"字段暴露的误解**

| 步骤 | 经过 |
|---|---|
| 1 | **同样：团队和 PO 对 sprint 计划很满意，准备结束会议。Scrum Master 说："等一下。这个叫 'Add user' 的故事，该怎么演示？"** |
| 2 | **一阵嘟囔之后，过了一分钟有人站起来说："嗯，首先我们登录网站，然后……"** |
| 3 | **PO 打断了他**：**"Log in to the website?! No, no, no, this functionality should not be part of the website at all. It should be a silly little SQL script only for tech admins."**（**登录网站？！不不不，这个功能根本不应该是网站的一部分。它应该只是一个给技术管理员用的、傻乎乎的小 SQL 脚本。**） |

> [!note] "How to demo" 的写法要求
> **一个故事的 "how to demo" 描述可以（而且应该）非常简短！否则你无法按时结束冲刺规划会议。**
> **它基本上就是一段高层的大白话描述，讲如何手工执行最典型的测试场景："做这个，然后做那个，然后验证这个。"**
> **我发现这个简单的描述经常能揭示出对故事范围的重要误解。早发现它们，对吧？**

> [!tip] 第 2 版作者的补充
> **我仍然喜欢这个技术，并且在一个故事感觉含糊时就使用它。它让事情变具体。**
> **一个替代方案是画一张线框草图（wireframe sketch），或列一份验收标准清单。**
> **把故事想成一段高层的问题陈述，把 "definition of done" 想成"做完后它可能长什么样"的一个具体例子。**

### 22. Breaking down stories into smaller stories（p57）

> [!abstract] 本节主线
> **故事不该太小也不该太大。目标区间：2–8 人天；一个 sprint 5–15 个故事。**

#### 22.1 太大与太小的危害

| 情形 | 危害 |
|---|---|
| **一堆 0.5 点的故事** | **你大概会成为微观管理（micromanagement）的受害者** |
| **一个 40 点的故事** | **有很高风险最终只能部分完成**，**这对你的公司不产生任何价值，只是增加管理工作** |
| **规划困难的情形** | **如果你的估算 velocity 是 70，而你优先级最高的两个故事各重 40 个故事点，计划就变得有点困难。你必须在"承诺不足（只取一个条目）"与"承诺过度（两个都取）"之间做选择** |

> [!note] 原则
> **"I find that it is almost always possible to break a large story into smaller stories. Just make sure that the smaller stories still represent deliverables with business value."**
> ——**我发现把一个大故事拆成更小的故事几乎总是可能的。只要确保那些更小的故事仍然代表有业务价值的交付物。**

#### 22.2 目标区间（必背数值）

| 指标 | 数值 |
|---|---|
| **单个故事的目标大小** | **2 到 8 人天（two to eight man-days）** |
| **典型团队的 velocity** | **通常约 40–60** |
| **由此得到** | **每个 sprint 大约 10 个故事。有时少到 5 个，有时多达 15 个** |

> [!warning] 一个 sprint 的故事数：5–15 条指导线（必背）
> **"Five to 15 stories in a sprint is useful guideline."**
> - **少于 5 个**：**通常意味着故事相对于 sprint 的规模太大了**；
> - **多于 15 个**：**通常意味着团队拉进来太多了、完成不了所有东西**（**或者故事太小，导致了微观管理**）。

### 23. Breaking down stories into tasks（p57）

> [!abstract] 本节主线
> **stories vs tasks 的区分 + 前置任务分解的五个观察 + 依赖识别的价值。**

#### 23.1 Stories 与 Tasks 的区分（必背）

> **"Stories are deliverable stuff that the product owner cares about. Tasks are non-deliverable stuff, or stuff that the product owner doesn't care about."**
>
> - **Stories** = **PO 在乎的可交付的东西**；
> - **Tasks** = **不可交付的东西，或者 PO 不在乎的东西**。

#### 23.2 前置任务分解的五个观察（必背）

| # | 观察 |
|---|---|
| 1 | **新的 Scrum 团队往往不愿意花时间像这样把一堆故事前置分解成任务。有些人觉得这是一种 waterfall 式（waterfall-ish）的做法** |
| 2 | **对于那些被清楚理解的故事，前置做这个分解和之后再做一样容易** |
| 3 | **这种分解常常揭示出额外的工作，导致时间估算上升，从而给出一个更现实的 sprint 计划** |
| 4 | **这种前置分解使每日站会明显更高效** |
| 5 | **即使分解不准确、一旦开工就会变，上述优点依然成立** |

> [!note] 时间盒的处理
> **所以我们尽量让冲刺规划的时间盒足够长以容纳这件事，但如果时间用完了，我们就让它掉出去**（见下节 "Where to draw the line"）。

#### 23.3 任务分解的另一个大价值：识别依赖

> [!warning] 依赖必须早发现
> **任务分解是识别依赖的绝佳机会**——例如 **"we'll need access to the production logs"（我们需要访问生产日志）** 或 **"we'll need help from Jim in HR"（我们需要 HR 的 Jim 帮忙）**——**并想出处理这些依赖的办法**。**也许给 Jim 打个电话，看看他能否在 sprint 期间为我们预留时间。**
> **你越早发现一个依赖，它炸掉你的 sprint 的可能性就越小！**

> [!tip] TDD 下的任务结构（原文）
> **我们实践 TDD，这实际上意味着几乎每个故事的第一个任务是 "write a failing test"（写一个失败的测试），最后一个任务是 "refactor"（重构 = 提升代码可读性并消除重复）。**

### 24. Defining time and place for the daily scrum（p59）

> [!warning] 为什么这个产出不能忘（必背）
> **"One frequently forgotten output of the sprint planning meeting is 'a defined time and place for the daily scrum'. Without this, your sprint will be off to a bad start."**
> ——**没有这个，你的 sprint 就会有一个糟糕的开局。**
> **第一次每日站会本质上就是启动会（kickoff），在那儿每个人决定从哪里开始干活。**

#### 24.1 上午还是下午（原文利弊对照）

| 选项 | 缺点 |
|---|---|
| **下午站会** | **当你早上来上班时，你必须努力回忆你昨天跟别人说的"今天要做什么"** |
| **上午站会** | **当你早上来上班时，你必须努力回忆你昨天做了什么，以便汇报** |

> [!note] 作者的判断
> **"My opinion is the first disadvantage is worse, since the most important thing is what you are going to do, not what you did."**
> ——**我认为第一个缺点更糟，因为最重要的是你要做什么，而不是你做了什么。**
> 作者的偏好：**我更喜欢早晨的会议。但必须承认，我们其实没有真正试过在下午或中午开每日站会。**

> [!tip] 第 2 版作者的更新
> **"Now I have. Works fine. Let the team decide. If unsure, experiment. Most teams prefer mornings though."**
> ——**现在我试过了。下午开也行。让团队决定。拿不准就实验。不过大多数团队偏好早晨。**

#### 24.2 选时间的具体做法

> **"Our default procedure is to select the earliest time at which nobody in the team groans. Usually 9:00, 9:30, or 10:00."**
> ——**我们的默认做法是：选出团队中没有人抱怨（groans）的最早时间。通常是 9:00、9:30 或 10:00。**
> **最重要的是：这是一个团队中每个人都能真心接受的时间。**

### 25. Where to draw the line（p59）

> [!abstract] 本节主线
> **时间要到了，冲刺规划里想做的事该砍掉哪些？作者给出一个 7 级优先级清单。**

| 优先级 | 内容 | 说明 |
|---|---|---|
| **Priority 1** | **A sprint goal and demo date**（一个 sprint 目标与演示日期） | **这是启动一个 sprint 所需要的最起码的东西。团队有一个目标、一个结束日期，他们可以直接照着产品待办列表干活。这很糟，是的，你应该认真考虑明天再安排一次新的冲刺规划会议；但如果你真的需要把 sprint 开起来，这样大概也够用。说实话，我从来没有真的用这么少的信息启动过一个 sprint** |
| **Priority 2** | **List of which stories the team has accepted for this sprint**（团队本 sprint 接受了哪些故事的列表） | — |
| **Priority 3** | **"Estimate" filled in for each story in sprint**（sprint 中每个故事的"估算"字段被填好） | — |
| **Priority 4** | **"How to demo" filled in for each story in sprint**（sprint 中每个故事的"如何演示"字段被填好） | — |
| **Priority 5** | **Velocity and resource calculations, as a reality check**（velocity 与资源计算，作为对 sprint 计划的现实性检查）。**包括团队成员名单及其承诺（否则你无法计算 velocity）** | 见下 |
| **Priority 6** | **Specified time and place for daily scrum**（确定的每日站会时间与地点） | **决定它只需要一会儿；但如果时间用完了，Scrum Master 可以在会后直接决定并邮件通知所有人** |
| **Priority 7** | **Stories broken down into tasks**（故事被分解成任务） | **这个分解可以改为每天在每日站会时做，但会稍微打乱 sprint 的流动** |

> [!tip] Priority 5 的简化做法（原文）
> **保持简单、保持高层，最多花五分钟。问："From a staffing perspective, is there anything majorly different about this sprint than past sprints?"（从人员配置的角度看，本 sprint 与过去的 sprint 相比有什么重大不同吗？）**
> **如果没有，就用 yesterday's weather。如果有，就据此做调整。**

### 26. Tech stories（p60）

> [!abstract] 本节主线
> **技术故事（tech stories）的处理是个复杂议题。结论：优先转成普通故事 → 其次作为某个故事内的任务 → 都不行才作为 tech story 单列。**

#### 26.1 什么是 tech story

> **"I can't help giggling whenever someone talks about 'non-functional requirements'. Sounds too much like 'things that shouldn't function'. :o)"**
> ——**每当有人谈起"非功能性需求"，我就忍不住偷笑。听起来太像"不该起作用的东西"了。**

**定义**：**我指的是那些需要去做、但不可交付、不与任何具体故事直接相关、且对 PO 没有直接价值的事情。我们称之为 "tech stories"。**

**四个例子（含"为什么需要去做"，必背）**：

| Tech story | Why it needs to be done（为什么需要去做） |
|---|---|
| **Install continuous-build server**（安装持续构建服务器） | **因为它为开发人员节省了大量时间，并降低了在迭代末期出现"大爆炸式集成"问题的风险** |
| **Write a system design overview**（写一份系统设计概览） | **因为开发人员不断忘记整体设计，从而写出不一致的代码。需要一份"big picture"文档让大家在设计上保持一致** |
| **Refactor the DAO layer**（重构 DAO 层） | **因为 DAO 层已经变得非常混乱，并由于困惑和不必要的 bug 而让大家付出时间代价。清理代码会为所有人节省时间并提升系统的健壮性** |
| **Upgrade Jira (bug tracker)**（升级 Jira） | **当前版本太多 bug 且太慢。升级会为所有人节省时间** |

#### 26.2 实验过的做法与结论

| 做法 | 结果 |
|---|---|
| **把它们当作一等故事（first-class stories），和其它故事一样对待** | **That was no good.**（那不行。）**当 PO 给产品待办列表排优先级时，就像在拿苹果和橘子比较。事实上，出于显而易见的原因，tech stories 常常被赋予低优先级，理由类似："是的各位，我确信持续构建服务器很重要之类的，但我们先做一些能带来收入的特性好吗？然后你们后面再加你们的'技术糖果'，好吗？"** |
| **对这种判断力的评价** | **在某些情况下 PO 是对的，但常常不是。我们的结论是：PO 并不总是有资格做这个权衡。** |

#### 26.3 他们的三步处理法（必背）

| 步骤 | 做法 |
|---|---|
| **1** | **尽量避免 tech stories。努力寻找把一个 tech story 转化为一个"具有可度量业务价值的普通故事"的方法。这样 PO 有更好的机会做出正确的权衡** |
| **2** | **如果我们无法把一个 tech story 转化为一个普通故事，就看看这项工作能否作为另一个故事内部的一个任务来完成。例如："重构 DAO 层"可以是故事"编辑用户"内部的一个任务，因为那个故事涉及 DAO 层** |
| **3** | **如果以上两条都失败了，就把它定义为一个 tech story，并保留一份独立的此类故事列表。让 PO 能看到但不能编辑它。使用 "focus factor" 与 "estimated velocity" 这两个参数与 PO 协商，在 sprint 中挤出一些时间来实现 tech stories** |

> [!tip] 第 2 版作者的做法（推荐）
> **我仍然觉得 tech stories 是一个很好的模式，并且经常用它。**
> - **较小的 tech stories 就直接嵌入到日常工作中**；
> - **较大的故事则被写下来，放进一个 tech backlog（技术待办列表），对 PO 可见但由团队管理**；
> - **团队与 PO 就一条指导线达成一致，例如："我们 10–20% 的时间花在 tech stories 上"**；
> - **不需要像 focus factor 或工时报告那样精细的跟踪方案，就用直觉（gut feel）。在回顾时问一句："我们这个 sprint 的产能大概有多少花在了 tech stories 上，这个比例感觉合适吗？"**

#### 26.4 一段真实的协商对话（原文，值得背诵）

| 轮次 | 内容 |
|---|---|
| **Team** | **我们有一些内部技术工作需要做。我们希望为它预算 10% 的时间，即把 focus factor 从 75% 降到 65%。这样可以吗？** |
| **PO** | **Hell no! We don't have time!**（绝对不行！我们没时间！） |
| **Team** | **那么，看看上个 sprint。（所有人的头转向白板上潦草地写着的 velocity。）我们的估算 velocity 是 80，而实际 velocity 是 30，对吧？** |
| **PO** | **Exactly! So we don't have time to do internal tech stuff! Need new features!**（正是！所以我们没时间做内部技术活！需要新特性！） |
| **Team** | **嗯，我们 velocity 之所以这么差，是因为我们花了太多时间试图拼凑出一致的发布供测试。** |
| **PO** | **Yes, and?（是，然后呢？）** |
| **Team** | **如果我们不做点什么，我们的 velocity 大概会继续这么差。** |
| **PO** | **Yes, and?（是，然后呢？）** |
| **Team** | **所以我们提议：从本 sprint 拿出大约 10% 来搭建持续构建服务器以及其它能消除集成痛苦的东西。这大概会让此后每个 sprint 的 velocity 提高至少 20%，而且是永远！** |
| **PO** | **Oh really? Why didn't we do this last sprint then?!（哦真的吗？那我们上个 sprint 为什么没做？！）** |
| **Team** | **Er, because you didn't want us to....（呃，因为你不让我们做……）** |
| **PO** | **Oh, um, well, fine – sounds like a good idea to do it now then!（哦，嗯，好吧——那听起来现在做是个好主意！）** |

> [!warning] 关于"绕过 PO"的态度
> **当然，另一个选项是把 PO 排除在循环之外，或者给他一个不可谈判的 focus factor。但是，不去先尝试达成共识是没有任何借口的。**

> [!note] 信任原则（原文，价值观级结论）
> **如果 PO 是一个称职且讲理的人（我们在这一点上很幸运），我建议让他尽可能知情，并让他来做整体优先级。透明度是 Scrum 的核心价值之一，对吧？**
> **如果你无法与 PO 就 tech stories、质量、技术债这类事情进行坦率的对话，那你有一个更深层的、真正需要被解决的问题！**
> **一个症状是：如果你发现自己故意对 PO 隐瞒信息。**
> **你不必让 PO 参与每一次对话，但这种关系真的应该建立在信任与尊重之上；没有这个，无论你在构建什么，都不太可能成功。**

### 27. Bug tracking system vs. product backlog（p63）

> [!abstract] 本节主线
> **Excel 很适合做产品待办列表，但你仍然需要一个缺陷跟踪系统（他们用 Jira）。如何把 Jira 里的 issue 带进冲刺规划会议？四种策略。**

**四种策略（原文）**：

| # | 策略 |
|---|---|
| **1** | **PO 把最高优先级的 Jira 条目打印出来，带到冲刺规划会议，把它们和其它故事一起贴到墙上**（**从而隐式地指定这些条目相对于其它故事的优先级**） |
| **2** | **PO 创建引用 Jira 条目的故事**。例如：**"Fix the most critical back-office reporting bugs: Jira-124, Jira-126, and Jira-180."** |
| **3** | **把修 bug 视为 sprint 之外的事**，即**团队保持一个足够低的 focus factor（例如 50%）以确保他们有时间修 bug**。于是**就简单地假定团队每个 sprint 会花一定的时间修 Jira 报告的 bug** |
| **4** | **把产品待办列表放进 Jira（即放弃 Excel）。把 bug 当作任何其它故事一样对待** |

> [!note] 结论（原文 + 第 2 版）
> **"We haven't really concluded which strategy is best for us; in fact, it varies from team to team and from sprint to sprint. I tend to lean towards the first strategy though. It is nice and simple."**
> ——**我们并没有真正得出结论哪种策略对我们最好；事实上，它因团队而异、因 sprint 而异。不过我倾向于第一种策略。它又好又简单。**
> **第 2 版（八年后）："Eight years later I can only agree. There's no single best practice; each strategy above can be fine depending on the context. Experiment until you find what works best for you."**

### 28. Sprint planning meeting is finally over!（p64）

> [!note] 作者的两句感慨（互为镜像）
> 1. **"Wow, I never would have thought this chapter on sprint planning meetings would be so long! I guess that reflects my opinion that the sprint planning meeting is the most important thing you do in Scrum. Spend a lot of effort getting that right, and the rest will be so much easier."**
> 2. **"Or vice versa – get the other stuff right and sprint planning is a piece of cake. :o)"**（**或者反过来——把其它东西弄对了，冲刺规划就是小菜一碟。**）

> [!tip] 成功的判据（原文，很有画面感）
> **"The sprint planning meeting is successful if everyone (all team members and the product owner) exit the meeting with a smile, and wake up the next morning with a smile, and do their first daily scrum with a smile."**
> ——**如果所有人（所有团队成员和 PO）离开会议时是带着微笑的、第二天早上醒来时是带着微笑的、做第一次每日站会时也是带着微笑的，那么这个冲刺规划会议就是成功的。**
> **当然，之后一路上各种事情都可能变得非常糟糕，但至少你不能怪这份 sprint 计划。**:o)

---

## PART FIVE – How we communicate sprints

> [!abstract] 本部分主线（只有 3 页）
> **让全公司知情。否则人们会抱怨，或者更糟——会对正在发生的事情做出错误的假设。**

### 29. How we communicate sprints（p65）

#### 29.1 Sprint info page（冲刺信息页）

| 要点 | 说明 |
|---|---|
| **作用** | **我们用一张 "sprint info page"（冲刺信息页）来做到这一点** |
| **可选内容** | **有时我们也会把"每个故事将如何被演示"的信息包含进去** |
| **何时创建** | **冲刺规划会议之后，Scrum Master 尽快创建这个页面，把它放到 wiki 上，并给全公司发一封"垃圾邮件"（spam）** |

#### 29.2 三层传播机制

| 层 | 做法 |
|---|---|
| **① Wiki 仪表板** | **我们在 wiki 上还有一个 dashboard page（仪表板页），链接到所有当前正在进行中的 sprint** |
| **② 贴在墙上** | **此外，Scrum Master 把 sprint info page 打印出来，贴在团队房间外的墙上。这样任何路过的人都可以看这张冲刺信息页，了解那个团队在做什么。由于它包含了每日站会与冲刺演示的时间和地点，他就知道该去哪里了解更多** |
| **③ 到期提醒** | **当 sprint 接近尾声时，Scrum Master 提醒所有人即将到来的演示** |

> [!note] 结论
> **"Given all this, nobody really has an excuse not to know what's going on."**——**有了这一切，真的没人有借口不知道正在发生什么了。**
> **第 2 版作者自嘲**：**"Hey, what a great idea! I should do that more often!"**

---

## PART SIX – How we do sprint backlogs

> [!abstract] 本部分主线
> **冲刺待办列表的最佳格式 = 基于墙面的任务板（wall-based task board）。** 本部分依次讲：**任务板格式 → 任务板如何运作 → 燃尽图如何运作 → 任务板预警信号 → 可追溯性 → 估算用天还是小时。**

### 30. How we do sprint backlogs（p69）

| 要点 | 说明 |
|---|---|
| **时机** | **既然我们已经完成了冲刺规划会议、并向全世界宣告了我们闪亮的新 sprint，现在就该由 Scrum Master 来创建冲刺待办列表了**。**这需要在冲刺规划会议之后、第一次每日站会之前完成** |
| **试过的格式** | **Jira、Excel、以及墙上的物理任务板**。**一开始我们主要用 Excel**；**有很多公开可用的冲刺待办列表 Excel 模板，包括自动生成燃尽图之类的东西** |
| **作者的态度** | **我可以讲很多我们如何精炼基于 Excel 的冲刺待办列表。但我不会讲。我甚至不会在这里放一个例子。** |
| **他要讲的** | **相反，我要详细描述我们发现对冲刺待办列表最有效的格式——一个基于墙面的任务板！** |

> [!note] 核心推荐（必背）
> **"Yep, wall-based task boards (a.k.a. Scrum boards) are always my first tool of choice! Surprisingly powerful."**
> ——**是的，基于墙面的任务板（又称 Scrum 板）永远是我的第一选择工具！出奇地强大。**
> **对于分布式团队**：**使用一个提供 Scrum board 视图的工具（几乎所有工具都有），并在每个站点把它投到大屏幕上。在每日站会时，每个人站在那个"墙屏"前，通过 Skype（或同类工具）交谈。**

#### 30.1 任务板的物理搭建

| 步骤 | 做法 |
|---|---|
| 1 | **找一面没被使用、或者上面挂着无用之物（公司 logo、旧图表、难看的画）的大墙。把墙清空**（**只有在万不得已时才去征求许可**） |
| 2 | **贴上一大张、很大张的纸（至少 2x2 米；大团队用 3x2 米）** |
| 3 | **然后照原书图示那样做**（语料中该图为图像页） |

> [!tip] 白板 vs 墙
> **你当然可以用白板。但那有点浪费。如果可能，把白板留给设计涂鸦（design scrawls），用非白板的墙面来做任务板。**
> **或者更好：把你们的墙都贴满白板。这是一项值得的投资！**

> [!warning] 实战提醒
> **注意：如果你用便利贴做任务，别忘了用真正的胶带把它们贴牢，否则某天你会发现所有便利贴整齐地堆在地上。**
> **或者直接买超粘性便签（super-sticky notes），稍贵一点但它们不会掉下来！**（**不，我没有被赞助，真的。**）

### 31. How the task board works（p72）

> [!note] 关于加列的原则
> **你当然可以添加各种额外的列。例如 "Waiting for integration test"，或者 "Cancelled"。**
> **然而，在你把事情复杂化之前，请深思：这个增加真的、真的有必要吗？**
> **我发现简单性对这类东西极其有价值，所以我只在"不这么做的代价太大"时才增加额外的复杂性。**

#### 31.1 Example 1：第一次每日站会之后

> [!info] 建议复习原书图表：第 73 页 - 第一次每日站会后的任务板
> 核心结论：**三个任务被"签出（checked out）"**——即**团队今天将在这些条目上工作**。

> [!warning] 常见问题与对策
> **有时（对较大的团队）一个任务会卡在 "Checked out"，因为没人记得是谁在做它。**
> **如果这在某个团队里经常发生，他们通常会引入一些策略，例如给每个被签出的任务标上签出它的人的名字。**

> [!tip] 第 2 版作者：Avatars（头像磁贴）的做法
> **如今几乎所有团队都用头像（avatars）。每个团队成员挑选自己的头像（一个 South Park 小人之类的），打印出来，贴在磁铁上。这是看清"谁在做什么"的好办法。**
> **而且，如果每个人只有大概两个磁铁，这就间接地限制了在制品（WIP）与多任务处理（multitasking）。**
> **"WTF, I'm out of avatars!"（靠，我的头像用完了！）→ 是的，那就别再开始新任务了，去把任务做完！**

#### 31.2 Example 2：几天之后

> [!info] 建议复习原书图表：第 74 页 - 几天后的任务板
> 核心结论（原文解读）：
> - **Deposit 故事已经完成**（**即它已被签入源码库、测试过、重构过等**）；
> - **Migration Tool 部分完成**；
> - **Backoffice Login 已开始**；
> - **Backoffice User Admin 尚未开始**；
> - **右下角可以看到我们有三个"未计划的条目（unplanned items）"**——**这一点在做冲刺回顾时值得记住**。

> [!note] 关于"板会变乱"
> **这是一个接近 sprint 尾声时的真实冲刺待办列表示例。随着 sprint 推进它确实会变得相当乱，但这没关系，因为它是短命的。每个新 sprint，我们都创建一张干净的新冲刺待办列表。**

### 32. How the burn-down chart works（p75）

> [!info] 建议复习原书图表：第 75 页 - 燃尽图
> 核心结论（原文逐条）：
> - **在 sprint 的第一天，8 月 1 日，团队估算还剩大约 70 个故事点的工作要做。这实际上就是整个 sprint 的估算 velocity。**
> - **在 8 月 16 日，团队估算还剩大约 15 个故事点的工作。虚线趋势线显示他们大致在轨道上，即按这个速度他们将在 sprint 结束时完成所有事情。**

| 要点 | 说明 |
|---|---|
| **X 轴处理** | **我们跳过周末，因为周末很少干活。我们以前包含周末，但这会让燃尽图稍微令人困惑——因为它会在周末"变平"，看起来就像一个警告信号** |

> [!warning] 第 2 版作者：燃尽图可能已经过时了
> **Scrum 最初是为"做一个月 sprint、并用 Excel 跟踪任务"的团队设计的。在那种情况下，burn-up chart（燃起图）确实是一个非常有用的可视化摘要。**
> **但现在，大多数团队做更短的 sprint，并拥有高度可视化的 Scrum 板。所以他们越来越多地完全跳过燃尽图——因为往 Scrum 板看一眼就能得到他们需要的信息。**
> **试试跳过燃尽图，看看你会不会想念它！**

### 33. Task-board warning signs（p76）

> [!note] 原则
> **往任务板快速瞄一眼，应该能让任何人了解到 sprint 进展得如何。**
> **Scrum Master 负责确保团队对诸如下列预警信号采取行动。**

> [!warning] 语料缺失标注
> 语料中 p76–p77 **"Task-board warning signs" 的具体条目列表为图像页，文字未抽取出来**。
> **原文此处清单缺失**，不作补写。

### 34. Hey, what about traceability?!（p78）

> [!abstract] 本节主线
> **在这个（物理任务板）模型里，我能提供的最好的可追溯性就是每天给任务板拍一张数码照片。如果你非要的话。**

| 要点 | 说明 |
|---|---|
| **作者的做法** | **我有时这么做，但从来没有发现有必要去翻出那些照片** |
| **如果可追溯性对你非常重要** | **那么也许任务板方案不适合你** |
| **作者的建议** | **但我建议你真的去估一下"详细的 sprint 可追溯性"的实际价值。一旦 sprint 结束、可工作的代码已交付、文档已签入，真的有人在乎"第 5 天完成了多少个故事"吗？真的有人在乎"为 Deposit 写一个失败的测试"的时间估算是多少吗？** |

> [!note] 第 2 版作者的结论（必背）
> **"I still find traceability hugely overrated."**（**我仍然觉得可追溯性被极大地高估了。**）
> **有些工具提供那类数据，但人们基本上从来不用它。**
> **你的代码版本控制系统会给你大部分你所需要的（"WTF? Who made this change?!"）。**
> **再加上一些简单的约定，例如在提交注释里写上故事 ID，那么对大多数语境而言，你得到的可追溯性就绰绰有余了。**

### 35. Estimating days vs. hours（p79）

> [!abstract] 本节主线
> **大多数 Scrum 书籍里任务按小时估算，他们以前也这么做（1 有效人天 = 6 有效人小时），但现在改用"人天"（对外叫故事点），理由是三条。**

#### 35.1 放弃小时估算的三条理由（必背）

| # | 理由 |
|---|---|
| 1 | **人小时估算粒度太细**；**这往往会鼓励产生太多 1–2 小时的微小任务，从而导致微观管理** |
| 2 | **结果发现每个人反正都是按人天在思考，只是在写下来之前乘了个六**：**"嗯……这个任务大概要一天。哦，我得写小时。那我就写 6 小时吧。"** |
| 3 | **两种不同的单位会造成混淆**：**"那个估算到底是按人天还是按人小时？"** |

#### 35.2 现在的做法

| 要点 | 说明 |
|---|---|
| **单位** | **所以现在我们用"人天"作为所有时间估算的基础（**尽管我们把它叫做故事点**）** |
| **最小值** | **我们的最小值是 0.5**，即**任何小于 0.5 的任务要么被移除、要么与别的任务合并、要么就留着 0.5 的估算**（**稍微高估一点没什么大害**）。**又好又简单** |

> [!tip] 第 2 版作者更进一步
> **更简单：完全跳过对任务做估算！**
> **大多数团队最终都会学会如何把工作拆成"大致一个人到两个人一天"的任务。**
> **如果你能做到这一点，你就不必为任务估算费心了，这会消除大量浪费。**
> **燃尽图仍然可以用（如果你非用不可）——在那种情况下，就只数任务个数，而不是把小时加起来。**

---

## PART SEVEN – How we arrange the team room

> [!abstract] 本部分主线
> **三个空间原则：设计角（design corner）→ 让团队坐在一起（SEAT THE TEAM TOGETHER!）→ 把 PO、经理与教练保持适当距离。**

### 36. The design corner（p82）

| 要点 | 说明 |
|---|---|
| **观察** | **我注意到许多最有趣、最有价值的设计讨论，都是自发地在任务板前发生的** |
| **做法** | **为此，我们试着把这个区域安排成一个明确的"design corner"（设计角）**。**这真的相当有用** |
| **为什么有用** | **没有比站在设计角、扫一眼两面墙、再扫一眼电脑、并试一下系统的最新构建（**如果你幸运地拥有持续构建的话**）更好的方式来获得对系统的概览了** |
| **"design wall"（设计墙）是什么** | **就是一块大白板，上面有最重要的设计涂鸦，以及最重要的设计文档的打印件**（**时序图、GUI 原型、领域模型等**） |

> [!info] 建议复习原书图表：第 83 页 - 在上述"角"里进行的每日站会
> 核心结论：**站会发生在任务板/设计角前**。
> **作者的调侃**：**"Hmm… that burndown looks suspiciously nice and straight, doesn't it? But the team insists that it is real. :o)"**（**嗯……那条燃尽线看起来可疑地又漂亮又直，不是吗？但团队坚持说它是真的。**）
> **"The Evil Coach provides fake burn-down rulers."**（**邪恶教练提供假的燃尽图尺子。**）→ http://blog.crisp.se/2013/02/15/evil-coach/fake-burndown-ruler

### 37. Seat the team together!（p83）

> [!warning] 全书语气最强烈的一条建议（原文三次重复 + 八年后大写一次）
> **Seat the team together!**
> **To clarify that a bit, what I'm saying is: Seat the team together!**
> **After eight years of helping companies with Scrum, I'd like to add: SEAT THE TEAM TOGETHER!**

#### 37.1 为什么难 & 作者的强硬态度

| 要点 | 说明 |
|---|---|
| **阻力** | **人们不愿意搬。至少在我工作过的地方是这样。他们不想收拾所有东西、拔掉电脑、把全部家当搬到新桌子、再全部插上。距离越短，越不情愿**：**"Come ON, boss, what's the point of moving just five meters?"**（**拜托老板，就挪五米有什么意义？**） |
| **然而** | **在构建高效的 Scrum 团队时，没有替代方案。就把团队聚到一起。即使你必须亲自威胁每一个人、帮他们搬所有装备、擦掉他们旧咖啡渍。** |
| **没空间怎么办** | **如果团队没有空间，那就造出空间来。某个地方。即使你必须把团队放到地下室。挪桌子、贿赂办公室经理、做任何必要的事。就把团队聚到一起。** |
| **回报** | **一旦你把团队聚到一起，回报会是立竿见影的。仅仅一个 sprint 之后，团队就会同意搬到一起是个好主意**（**这是基于个人经验说的——没有什么能保证你的团队不会倔强到不肯承认**） |

#### 37.2 "Together" 的三条判据（必背）

| 判据 | 定义 |
|---|---|
| **Audibility（可听性）** | **团队中任何人都可以与任何其他人交谈，无需喊叫，也无需离开自己的座位** |
| **Visibility（可见性）** | **团队中每个人都能看到其他所有人。每个人都能看到任务板。不一定要近到能读清它，但至少能看到它** |
| **Isolation（隔离性）** | **如果你们整个团队突然站起来、投入一场自发而热烈的设计讨论，团队之外没有任何人近到会被打扰。反之亦然** |

> [!note] "Isolation" 的澄清
> **"隔离"并不意味着团队必须完全被隔离。在一个格子间（cubicle）环境里，可能只要你的团队拥有自己的格子间、且有足够高的格子间墙壁来滤掉大部分来自非团队元素的噪音，就足够了。**

> [!warning] 分布式团队怎么办
> **那么如果你有一个分布式团队呢？嗯，那你就不走运了。**
> **尽可能多地使用技术手段来把损害降到最低——视频会议、网络摄像头、桌面共享工具等。**

### 38. Keep the product owner at bay（p85）

| 维度 | 2007 年的建议 | 第 2 版作者的彻底反转 |
|---|---|---|
| **建议** | **PO 应该离得足够近，以便团队可以溜达过去问他点什么，他也能溜达过来看任务板。但他不应该和团队坐在一起。** | **"Well, guess what. I was wrong! Dead wrong."**（**你猜怎么着。我错了！大错特错。**） |
| **理由（2007）** | **因为十有八九他无法阻止自己去插手细节，而团队将无法好好地凝聚（gel）（即达到一个紧密的、自我管理的、超高效的状态）** | **我见过的最好的团队都是把 PO 嵌入其中的。当 PO 离得太远时，团队会遭受很多痛苦，而这是一个比"离得太近"大得多的问题。** |
| **作者的诚实** | **"To be honest, this is speculation. I haven't actually seen a case where the product owner is sitting with the team, so I have no actual empirical reason to say that it is a bad idea. Just gut feeling and hearsay from other Scrum masters."**（**说实话，这是猜测。我实际上没见过 PO 与团队坐在一起的案例，所以我没有任何实际经验理由说那是个坏主意。只是直觉和从其他 Scrum Master 那里听来的传闻。**） | **不过 PO 需要在"团队"与"干系人"之间平衡他的时间，所以他不应该把所有时间都花在团队上。但一般而言，越近越好。** |

### 39. Keep the managers and coaches at bay（p85）

> [!abstract] 本节主线
> **作者本人既是经理又是教练，因此这一节是自我剖析：作为教练要尽可能贴近地参与，但只在有限时间内；然后退出来让团队凝聚与自我管理。**

#### 39.1 作者的自述处境

| 身份 | 行为 |
|---|---|
| **教练面** | **我的工作就是尽可能贴近地与团队一起工作。我组建团队、在团队之间走动、与人们结对编程、辅导 Scrum Master、组织冲刺规划会议等** |
| **经理面** | **但，我同时也是（*响起达斯·维达的音乐*）开发总监，一个职能经理角色** |
| **副作用** | **这意味着当我进入一个团队时，它会自动变得不那么自我管理**：**"Heck, boss is here. He probably has lots of opinions on what we should be doing and who should be doing what. I'll let him do the talking."**（**见鬼，老板在这儿。他大概对"我们该做什么、谁该做什么"有很多意见。我让他来说吧。**） |
| **回顾评价** | **事后看来，大多数人认为这是一件好事，因为我在敏捷软件开发方面有一些经验** |

#### 39.2 作者给出的做法（必背）

| # | 做法 |
|---|---|
| 1 | **如果你是 Scrum 教练（可能同时也是经理），请尽可能贴近地参与进去。但只在一段有限的时期内。然后退出来，让团队凝聚并自我管理。** |
| 2 | **时不时（不要太频繁）检查一下团队**：**参加冲刺演示、看看任务板、旁听早晨的站会** |
| 3 | **如果你看到一个改进点，把 Scrum Master 拉到一边单独辅导他。不要在团队面前做。** |
| 4 | **另一个好主意是参加冲刺回顾**——**前提是团队对你的信任足以让他们不会因为你的在场而沉默（clam up）** |
| 5 | **至于运转良好的 Scrum 团队，确保他们得到他们需要的一切……** |

> [!note] 全章最凝练的一句管理建议（原文 + 第 2 版评价）
> **"…then stay the hell out of the way (except during sprint demos)."**
> **第 2 版**：**"That last sentence is still the best overall advice I have for managers in an agile context."**（**这最后一句仍然是我给敏捷语境中的经理们最好的总体建议。**）
>
> **好的经理是一个关键的成功因素，但作为经理，你应该努力让自己变得多余（make yourself redundant）。**
> **你大概不会真的成功做到，但"尝试"这个行为本身就会把你推向正确的方向。**
> **问："What does this team need in order to manage itself?"（这个团队需要什么才能管理好自己？），而不是 "How can I manage this team?"（我该怎么管理这个团队？）**
>
> **他们需要的东西包括**：**透明度（transparency）**、**清晰的目标（clear purpose）**、**一个有趣且有激励性的工作环境**、**空中掩护（air cover）**、**以及一条障碍升级路径（an escalation path for impediments）**。

---

## PART EIGHT – How we do daily scrums

> [!abstract] 本部分主线
> **每日站会的形式要点（准时、同地、站着、15 分钟）+ 三个问题（Scrum Guide 已更新）+ 如何更新任务板 + 迟到怎么办 + "我今天不知道该做什么"的四步处理法。**

### 40. How we do daily scrums（p88）

| 要点 | 说明 |
|---|---|
| **总体** | **我们的每日站会基本照本宣科（pretty much by the book）** |
| **时间地点** | **它们准时开始，每天在同一地点** |
| **地点的演变** | **一开始，我们会去一个单独的房间做 sprint 规划（那是我们还用电子冲刺待办列表的日子）；然而现在我们在团队房间里、就在任务板正前方做每日站会。没有什么能比得上这个（Nothing can beat that）** |
| **姿势** | **我们通常站着开会，因为这会降低超过 15 分钟的风险** |

> [!warning] 站会的双刃性
> **每日站会真的很重要！它是大部分同步发生的地方，也是团队提出重要障碍的地方。**
> **然而，如果做得糟糕，它们可能会非——常——无聊——一群人絮絮叨叨，而没人在真正听。**

#### 40.1 三个问题（Scrum Guide 更新版，必背）

> **"The Scrum Guide recently updated the three questions to counter this:"**

| # | 问题 |
|---|---|
| 1 | **What did I do yesterday that helped our team meet the sprint goal?**（**我昨天做了什么来帮助我们的团队达成 sprint 目标？**） |
| 2 | **What will I do today to help our team meet the sprint goal?**（**我今天将做什么来帮助我们的团队达成 sprint 目标？**） |
| 3 | **Do I see any impediments that prevent me or our team from meeting the sprint goal?**（**我是否看到任何阻碍我或我们团队达成 sprint 目标的障碍？**） |

> [!note] 关键变化（必背）
> **注意其中对 sprint goal 的聚焦——团队共享的高层目标！**
> **如果你的每日站会开始变得单调乏味（drab），试试这些问题！**
> **或者试试 Dan North 的版本**：问 **"What's the best 'today' we can have?"（我们能拥有的最好的"今天"是什么？）**，然后是开放讨论。
> **无论你做什么，不要让每日站会一直无聊下去。持续实验！**

### 41. How we update the task board（p88）

#### 41.1 他们的做法

| 动作 | 时机 |
|---|---|
| **更新任务板** | **我们通常在每日站会期间更新任务板** |
| **具体** | **当每个人描述他昨天做了什么、今天要做什么时，他把便利贴在任务板上挪来挪去。当他描述一个未计划的条目时，就为它贴上一张便利贴。当他更新他的时间估算时，就把新的时间估算写在便利贴上、并把旧的划掉** |
| **替代** | **有时由 Scrum Master 在大家说话时做这些便利贴的事情** |
| **另一种策略** | **有些团队有一个策略：每个人应在每次会议之前更新任务板。这也工作得很好。只要定下一个策略并坚持它** |

> [!warning] 第 2 版作者：别在站会上花时间改数字
> **许多团队在每日站会期间花过多的时间更新便利贴上的数字。浪费！**
> **每日站会的目的是取得同步，所以我通常发现最好是"实时"（即在工作日期间，事情发生时）更新板子，并完全跳过任务估算。**
> **这样，每日站会就被用来真正地沟通，而不是做管理工作。**

#### 41.2 为什么要让全员参与维护（Scrum Master 独揽的两大弊端）

> **无论你的冲刺待办列表是什么格式，尽量让整个团队都参与保持冲刺待办列表的更新。**
> **我们试过让 Scrum Master 作为冲刺待办列表的唯一维护者、每天到处去问人们剩余时间估算的做法。其弊端是：**

| # | 弊端 |
|---|---|
| 1 | **Scrum Master 花了太多时间做管理工作，而不是支持团队和移除障碍** |
| 2 | **团队成员不清楚 sprint 的状态，因为冲刺待办列表不是他们需要关心的东西。这种反馈的缺失降低了团队整体的敏捷性与专注度** |

> **如果冲刺待办列表设计得好，每个团队成员自己更新它应该同样容易。**

#### 41.3 燃尽图的更新时机

> **每日站会结束后立刻，有人把所有的时间估算加总（当然忽略那些在 "done" 列里的），并在 sprint 燃尽图上描出一个新点。**

### 42. Dealing with latecomers（p89）

> [!tip] "罚款罐"做法
> **有些团队有一个装着硬币和钞票的罐子。当你迟到时——哪怕只迟到一分钟——你就往罐子里加一笔固定金额。不问任何问题。**
> **如果你在会前打电话说你会迟到，你仍然得付。**
> **只有当你有一个好的理由时才能免罚**，例如**看医生，或者你自己的婚礼**之类的。
> **罐子里的钱用于社交活动。例如我们开游戏之夜时买汉堡包。**:o)

> [!note] 适用范围与原则
> **这很有效。但它只对那些人们经常迟到的团队才是必要的。有些团队不需要这类方案。**
> **团队会用各种方案来互相"挤兑"着准时出席（如果需要的话）。只要确保这个方案是团队自己想出来的；不要从上面或团队外部强加一个方案。并且保持有趣。**
> **例如有一个团队里，迟到者必须唱一首傻乎乎的歌。如果你第二次迟到，你还必须配上相应的舞蹈动作。**:o)

### 43. Dealing with "I don't know what to do today"（p90）

> [!abstract] 本节是全书最细致的一段"现场处置"指导，给出四级递进的处理手段。

**问题场景**：**有人说出"昨天我做了 bla bla bla，但今天我完全不知道该做什么"，这并不罕见。现在怎么办？**

#### 43.1 第一级：过一遍任务板

| 步骤 | 做法 |
|---|---|
| 1 | **如果我是 Scrum Master，我就继续让下一个人说，但记下哪些人没事可做** |
| 2 | **在每个人都说过之后，我和整个团队一起从上到下过一遍任务板**，**检查一切是否同步、每个人是否知道每个条目的含义等**。我**邀请大家添加更多便利贴** |
| 3 | **然后我回到那些不知道该做什么的人那里**：**"既然我们已经过了一遍任务板，你们对今天能做什么有什么想法了吗？"** |

#### 43.2 第二级：结对编程

> **如果不行，我考虑这里有没有结对编程的机会。**
> **假设 Niklas 今天要实现后台的用户管理 GUI。那么我会礼貌地建议：也许 Joe 或 Lisa 可以和 Niklas 结对该任务。这通常管用。**

#### 43.3 第三级：用 sprint 目标反问（原文对话）

| 轮次 | 内容 |
|---|---|
| **Scrum Master** | **OK, who wants to demonstrate the beta-ready release to us?（假设那就是 sprint 目标）** |
| **Team** | **（困惑的沉默。）** |
| **Scrum Master** | **Aren't we done?（我们不是做完了吗？）** |
| **Team** | **Um... no.（呃……没有。）** |
| **Scrum Master** | **Oh darn. Why not? What's left to do?（哦该死。为什么没有？还剩下什么要做？）** |
| **Team** | **Well we don't even have a test server to run it on, and the build script is broken.（我们甚至没有一台测试服务器来跑它，而且构建脚本是坏的。）** |
| **Scrum Master** | **Aha.（往任务墙上加两张便利贴。）Joe and Lisa, how can you help us today?（Joe 和 Lisa，你们今天能怎么帮我们？）** |
| **Joe** | **Um.... I guess I'll try to find some test server somewhere.** |
| **Lisa** | **And I'll try to fix that build script.** |

> [!tip] 如果这时候 sprint 目标**已经达成了**（在 sprint 中期就完成了）
> **如果你运气好，有人会真的演示出你要的那个 beta 就绪发布。太好了！你们已经达成了 sprint 目标。**
> **但如果你处在 sprint 中期呢？很简单：**
> 1. **祝贺团队做得好**；
> 2. **从任务板右下角的 "next" 区抓一两个故事**；
> 3. **把它们移到左边的 "not checked out" 列**；
> 4. **然后重做一次每日站会**；
> 5. **通知 PO 你们往 sprint 里加了些条目。**
>
> **或者利用这段时间去偿还一些技术债，或做一些技术探索（technical exploration）。不过要让 PO 保持在循环内。**

#### 43.4 第四级：最后手段（四条，作者明说"没一条是好听的"）

| 策略 | 话术 |
|---|---|
| **Shame（羞耻）** | **"Well, if you have no idea how you can help the team, I suggest you go home, or read a book or something. Or just sit around until someone calls for your help."** |
| **Old school（老派）** | **Simply assign them a task.（直接给他们派一个任务。）** |
| **Peer pressure（同伴压力）** | **"Feel free to take your time, Joe and Lisa, we'll all just stand here and take it easy until you come up with something to do that will help us reach the goal."** |
| **Servitude（仆役）** | **"Well, you can help the team indirectly by being butlers today. Fetch coffee, give people massages, clean up some trash, cook us some lunch, and whatever else we may ask for during the day."**（**你今天可以通过当管家来间接帮助团队：去取咖啡、给大家按摩、清理垃圾、给我们做午饭，以及我们白天可能要求的任何其它事情。**） |

> [!note] 效果
> **你可能会惊讶于 Joe 和 Lisa 多快就能想出有用的技术任务来。**:o)

#### 43.5 再往上：个人的长期处理

| 情形 | 做法 |
|---|---|
| **如果某个人经常迫使你走到这一步** | **你大概应该把那个人拉到一边，做一些认真的辅导（serious coaching）** |
| **如果问题依然存在** | **你需要评估这个人对你的团队是否重要** |
| **如果他不太重要** | **试着把他从你的团队里移除** |
| **如果他很重要** | **那就试着把他与另一个可以充当他的"牧羊人（shepherd）"的人配对。Joe 可能是个很棒的开发和架构师，只是他真的更希望别人告诉他该做什么。好啊。那就把做 Joe 的常任牧羊人这项职责交给 Niklas。或者你自己承担这个职责。如果 Joe 对你的团队足够重要，这么做就是值得的。我们有过多起这样的案例，而且或多或少都起作用了** |

> [!warning] 最重要的一句自我警醒（必背）
> **"The 'I don't know what to do today' problem is typical for teams that are new to Scrum, and are used to having other people decide things for them. As they get more experienced with self-organization, the problem disappears. People learn to figure out what to do."**
>
> **所以，如果你是 Scrum Master，并且发现自己过于频繁地诉诸上述那些技巧，你应该考虑退后一步。**
> **尽管你的意图是帮忙，但你可能是团队最大的障碍（the team's biggest impediment），正在阻止他们学会如何自组织！**

---

## PART NINE – How we do sprint demos

> [!abstract] 本部分主线
> **冲刺演示（sprint demo）/ 冲刺评审（sprint review）是被低估的重要环节。本部分讲：为什么坚持每个 sprint 都以演示结束 → 演示检查清单 → 如何处理"无法演示"的东西。**

### 44. How we do sprint demos（p93）

| 要点 | 说明 |
|---|---|
| **定位** | **冲刺演示（有些人称之为 sprint review）是 Scrum 的一个重要部分，而人们往往低估它** |
| **典型的抵触（原文三句吐槽）** | **"Oh do we really have to do a demo? There really isn't much fun to show!"** / **"We don't have time to prepare a &%$# demo!"** / **"I don't have time to attend other team's demos!"** |

> [!warning] 术语纠正（第 2 版作者，必背）
> **"I can't understand why I called it the 'sprint demo'! What the heck was I thinking? The official term is the 'sprint review', and that's a much better term."**
>
> - **Demo 暗示单向沟通**："**here you go, this is what we built**"（拿去吧，这是我们造的）；
> - **Review 暗示双向沟通**："**here's what we built, what do you think?**"（这是我们造的，你觉得怎么样？）
>
> **Sprint review 全部是关于反馈的！所以当你下面读到 "demo" 时，请想成 "review"，好吗？**

### 45. Why we insist that all sprints end with a demo（p94）

> [!note] 一次执行良好的 sprint 演示，尽管看起来可能平淡无奇，却有深远的影响（5 条，必背）

| # | 影响 |
|---|---|
| **0** | **团队因他们的成就而获得认可（get credit）。他们感觉良好** |
| 1 | **其他人了解到你的团队在做什么** |
| 2 | **演示吸引来自干系人的重要反馈** |
| 3 | **演示是（或应该是）一个社交场合，不同团队可以在此相互交流并讨论他们的工作。这很有价值** |
| 4 | **做一次演示会迫使团队真正把东西做完并发布它（即使只是发布到测试环境）。没有演示时，我们不断得到一大堆"99% 完成"的东西。有了演示，我们可能完成更少的条目，但那些条目是真的完成了——在我们看来，这比拥有一大堆"算是完成了"并将污染下一个 sprint 的东西要好得多** |

> [!warning] 反直觉机制：糟糕的演示是"苦口良药"
> **如果一个团队或多或少是被迫做 sprint 演示的，即使他们没什么真正能工作的东西，这次演示也会是令人难堪的。团队在做演示时会结结巴巴、磕磕绊绊，之后的掌声也是有气无力的。人们会有点同情这个团队，有些人可能会因为浪费时间去了一个糟糕的演示而感到恼火。**
>
> **这很伤人。但这种效果就像一剂苦味的药。**
> **下一个 sprint，团队会真正努力把东西做完！他们会觉得："好吧，也许下个 sprint 我们只能演示两样东西而不是五样，但该死的，这次它一定要能跑起来！"**
> **团队知道无论如何他们都必须做一次演示，这显著提高了"会有有用的东西可演示"的可能性。我见过这种情况发生好几次。**

> [!note] 多团队情境下更关键
> **这在多团队情境中格外关键。每个相关的人都需要定期看到集成的产品成形。集成问题总会存在，但你越早发现它们，就越容易解决。**
> **自组织只有在有透明度和反馈循环的情况下才能奏效，而一次执行良好的 sprint review 同时提供了这两者。**

### 46. Checklist for sprint demos（p95）

| # | 检查项 |
|---|---|
| 1 | **Make sure you clearly present the sprint goal.**（**确保你清楚地呈现 sprint 目标。**）**如果演示现场有人对你的产品一无所知，花几分钟描述一下这个产品** |
| 2 | **Don't spend too much time preparing the demo, especially not on flashy presentations. Cut the crap out and just focus on demonstrating actual working code.**（**不要花太多时间准备演示，尤其不要花在华丽的演示文稿上。把废话砍掉，只聚焦于演示真正可工作的代码。**） |
| 3 | **Keep a high pace**（**保持快节奏**），即**把准备的重点放在让演示"节奏快"上，而不是"漂亮"上** |
| 4 | **Keep the demo on a business-oriented level. Leave out the technical details.**（**保持在业务导向的层面。略去技术细节。**）**聚焦于 "what did we do"（我们做了什么），而不是 "how did we do it"（我们是怎么做的）** |
| 5 | **If possible, let the audience try the product for themselves.**（**如果可能，让观众自己试用一下产品。**） |
| 6 | **Don't demonstrate a bunch of minor bug fixes and trivial features.**（**不要演示一堆小 bug 修复和琐碎特性。**）**提一下它们就好，不要演示，因为那通常太耗时，并且会把注意力从更重要的故事上引开** |

> [!tip] 第 2 版作者：两场评审的做法
> **有些团队做两场 review：一场面向外部干系人的简短公开评审，随后是一场包含更多细节、以及一路上的关键挑战与技术决策等内容的内部评审。**
> **这是在团队之间传播知识的好方法，同时也让干系人免于接触他们并不关心的技术细节。**

### 47. Dealing with indemonstrable stuff（p96）

> [!abstract] 本节用一段对话说明：没有"无法演示"的故事，只有"还没找到演示方式"的故事。

**原文对话（重构）**：

| 轮次 | 内容 |
|---|---|
| **Team member** | **I'm not going to demonstrate this item, because it can't be demonstrated. The story is "Improve scalability so system can handle 10,000 simultaneous users". I can't bloody well invite 10,000 simultaneous users to the demo can I?**（**我不会演示这个条目，因为它没法演示。故事是"提升可扩展性，使系统能处理 10,000 个并发用户"。我总不能真请 10,000 个并发用户来演示吧？**） |
| **Scrum master** | **Are you done with the item?（你做完这个条目了吗？）** |
| **Team member** | **Yes, of course.（当然做完了。）** |
| **Scrum master** | **How do you know?（你怎么知道的？）** |
| **Team member** | **I set the system up in a performance-test environment, started eight load servers, and pestered the system with simultaneous requests.（我把系统搭在一个性能测试环境里，启动了八台负载服务器，然后用并发请求去折腾这个系统。）** |

| 轮次 | 内容 |
|---|---|
| **Scrum master** | **But do you have any indication that the system will handle 10,000 users?（但你有任何迹象表明这个系统能处理 10,000 个用户吗？）** |
| **Team member** | **Yes. The test machines are crappy, yet they could handle 50,000 simultaneous requests during my test.（有。那些测试机很破，但它们在测试中能处理 50,000 个并发请求。）** |
| **Scrum master** | **How do you know?（你怎么知道的？）** |
| **Team member（沮丧）** | **Well, I have this report! You can see for yourself. It shows how the test was set up and how many requests were sent!（嗯，我有这份报告！你可以自己看。它显示了测试是怎么搭的、发了多少请求！）** |
| **Scrum master** | **Oh, excellent! Then there's your "demo". Just show the report and go through it with the audience. Better than nothing right?（哦，太好了！那这就是你的"演示"。就把报告展示出来、跟观众过一遍。总比什么都没有强，对吧？）** |
| **Team member** | **Oh, is that enough? But it's ugly. I need to polish it up.（哦，那样就够了吗？但它很丑。我得把它润色一下。）** |
| **Scrum master** | **OK, but don't spend too long. It doesn't have to be pretty, just informative.（可以，但别花太久。它不必漂亮，只要有信息量就行。）** |

> [!note] 核心结论
> **"演示"不等于"现场跑一遍功能"。任何能证明故事已完成的可检验证据（测试报告、截图、日志）都可以作为演示。**

---

## PART TEN – How we do sprint retrospectives

> [!abstract] 本部分主线（全书第二重要的部分）
> **回顾会议是 Scrum 中"最重要"的事件（第 2 版作者把它的排位从第 2 提升到第 1）。** 本部分讲：**为什么要坚持做 → 怎么组织（三列白板 + 点投票）→ 如何在团队间传播经验 → 要不要改 → 四个典型议题与对应行动。**

### 48. Why we insist that all teams do retrospectives（p98）

> [!note] 第一原则（必背）
> **"The most important thing about retrospectives is to make sure they happen."**
> ——**关于回顾，最重要的事情是确保它们真的发生。**

| 观察 | 说明 |
|---|---|
| **现象** | **出于某种原因，团队似乎并不总是倾向于做回顾。如果没有温和的敦促，我们的大多数团队经常会跳过回顾，直接进入下一个 sprint** |
| **作者的猜测（2007）** | **这可能是瑞典的一种文化现象。我不确定** |
| **第 2 版的修正** | **"Nope, I've seen it in lots of countries, so it's just human nature."**——**不对，我在很多国家都见过，所以这就是人性。我们总是想赶紧去做下一件事** |

> [!warning] 反直觉的核心论点（必背）
> **"Ironically, the more stressed you are, the more likely you are to want to skip the retrospective. But the more stressed you are, the more badly you need the retrospective!"**
> ——**讽刺的是：你压力越大，就越可能想跳过回顾。但你压力越大，就越迫切需要回顾！**
> **有点像："I'm in such a hurry to chop down trees, I don't have time to stop and sharpen my saw!"**（**我忙着砍树，连停下来磨锯子的时间都没有！**）
> **所以 Scrum Master 真的应该坚持做回顾！**

#### 48.1 时间盒建议（必背数值）

| 类型 | 时长 |
|---|---|
| **常规回顾（2 周 sprint）** | **时间盒设为 1 小时（time-box the retrospective to one hour）** |
| **长回顾** | **但每隔几个月做一次更长的（半天或整天）回顾**，以便处理那些更棘手的问题（the thornier issues） |
| **他们的实际做法** | **根据预期讨论量，分配 1 到 3 小时** |

#### 48.2 重要性排序（2007 vs 2015，必背）

| 版本 | 排序 |
|---|---|
| **2007** | **"I'd say the retrospective is the second-most-important event in Scrum (the first being the sprint planning meeting) because this is your best chance to improve!"** |
| **2015（第 2 版）** | **"Exactly. And that's why the retrospective is the number-one-most-important thing in Scrum, not the second most important!"** |

> [!note] 为什么"来自团队"的想法更容易被接受
> **当然，你不需要一个回顾会议才能想出好点子——你可以在家里的浴缸里想出来！但团队会接受你的点子吗？也许会。**
> **如果这个点子是"来自团队的"（即是在回顾中、在每个人都得以贡献并讨论这些想法时涌现出来的），那么获得团队认同的可能性要高得多。**
> **没有回顾，你会发现团队一遍又一遍地犯同样的错误。**

### 49. How we organize retrospectives（p99）

#### 49.1 组织方式（逐步）

| # | 做法 |
|---|---|
| 1 | **根据预期讨论量，分配 1 到 3 小时** |
| 2 | **参与者：PO、整个团队、以及我自己** |
| 3 | **我们挪到一个封闭的房间、一个舒适的沙发角、屋顶露台，或类似的地方。只要能进行不受打扰的讨论就行** |
| 4 | **我们通常不在团队房间里做回顾，因为人们的注意力往往会游移** |
| 5 | **指定某人做记录（secretary）** |
| 6 | **Scrum Master 展示冲刺待办列表，并在团队的帮助下总结这个 sprint。重要事件与决策等** |
| 7 | **我们做"轮流发言"（the rounds）。每个人都有机会不被打断地说出：他们认为什么是好的、他们认为什么本可以更好、以及下个 sprint 他们想做得有什么不同** |
| 8 | **我们看估算 velocity 与实际 velocity。如果有很大差异，我们试着分析为什么** |
| 9 | **当时间快到时，Scrum Master 试着总结出关于"下个 sprint 我们能做得更好"的具体建议** |

> [!note] 底层主题
> **我们的回顾通常不那么结构化。但 underlying theme 始终是一样的："What can we do better next sprint?"（下个 sprint 我们能做得更好的是什么？）**

#### 49.2 白板三列（必背）

> [!info] 建议复习原书图表：第 100 页 - 回顾白板示例
> 三列：

| 列 | 定义 | 时间指向 |
|---|---|---|
| **Good**（好） | **If we could redo the same sprint again, we would do these things the same way.**（**如果我们能重做同一个 sprint，这些事情我们会照同样的方式做。**） | 过去 |
| **Could have done better**（本可以做得更好） | **If we could redo the same sprint again, we would do these things differently.**（**如果我们能重做同一个 sprint，这些事情我们会用不同的方式做。**） | 过去 |
| **Improvements**（改进） | **Concrete ideas about how we could improve in the future.**（**关于我们未来如何能改进的具体想法。**） | **未来** |

> **所以第一列和第二列看向过去，而第三列看向未来。**

#### 49.3 Dot voting（点投票）

| 步骤 | 做法 |
|---|---|
| 1 | **在团队把所有便利贴头脑风暴出来之后，他们用"点投票"（dot voting）来决定下个 sprint 聚焦于哪些改进** |
| 2 | **每个团队成员得到三个磁铁（three magnets），并受邀为他们希望团队在下个 sprint 优先处理的改进投票** |
| 3 | **每个团队成员可以随意分配这些磁铁，甚至把三个全放在同一个问题上** |
| 4 | **基于此，他们选出了五个要聚焦的过程改进项，并将在下一次回顾中跟进** |

> [!warning] 关键原则
> **"It is important not too get overambitious here. Focus on just a few improvements per sprint."**
> ——**重要的是不要在这里过于野心勃勃。每个 sprint 只聚焦于少量几项改进。**

> [!tip] 第 2 版作者：变换形式 & 最简版本
> **做回顾有很多花哨的方式。变换形式，这样会议才不会变得陈腐。你会在《Agile Retrospectives》一书里找到很多点子。Retromat（一个随机回顾生成器）也很有趣**（**www.plans-for-retrospectives.com**）:o)
> **然而，我注意到自己总是回到上面描述的那个简单格式。它对大多数情况都有效。**
> **或者甚至更简单：来一次 20 分钟的咖啡休息，带两个讨论话题——"What to keep"（保留什么）与 "What to change"（改变什么）。有点浅，但总比没有强！**

### 50. Spreading lessons learned between teams（p101）

> [!abstract] 本节主线
> **回顾中产生的信息通常极其有价值，而且其影响超出本团队。他们用一个"知识桥梁"人来解决。**

**例子（原文）**：

| 层次 | 内容 |
|---|---|
| **现象** | **这个团队很难保持专注，因为销售经理不断"绑架"程序员去销售会议上充当"技术专家"** |
| **这是重要信息** | **也许其它团队也有同样的问题？** |
| **浅层解法** | **我们是不是应该多教一些产品管理的人了解我们的产品，让他们自己做销售支持？** |
| **更好的解法** | **或者更好：把销售经理请来开会，了解他们的需求，并一起讨论可能的解决方案！** |

> [!note] 结论
> **"A sprint retrospective is not only about how this one team can do a better job during next sprint; it has wider implications than that."**
> ——**一次 sprint 回顾不只是关于"这单个团队在下个 sprint 如何能做得更好"；它的影响比那更广。**

#### 50.1 他们的做法：知识桥梁（knowledge bridge）

| 要点 | 说明 |
|---|---|
| **做法** | **我们处理这个问题的策略非常简单。由一个人（在本例中是我）参加所有的 sprint 回顾，并充当知识桥梁（knowledge bridge）。相当不正式** |
| **试过的替代方案** | **另一个替代方案是让每个 Scrum 团队发布一份 sprint 回顾报告。我们试过，但发现没有多少人读这类报告，而据此采取行动的人更少。所以我们改用这个简单的方式** |

**"知识桥梁"这个人的四条重要规则（必背）**：

| # | 规则 |
|---|---|
| 1 | **He should be a good listener.**（**他应该是一个好的倾听者。**） |
| 2 | **如果回顾太沉默，他应准备好提出简单但切中要害的问题，以激发小组内的讨论。例如："If you could rewind time and redo this same sprint from day one, what would you do differently?"（如果你能把时间倒回去、从第一天开始重做同一个 sprint，你会有什么不同的做法？）** |
| 3 | **He should be willing to spend time visiting all retrospectives for all teams.**（**他应该愿意花时间参加所有团队的所有回顾。**） |
| 4 | **He should be in some kind of position of authority**（**他应该处于某种权威位置**），**以便他能对那些超出团队控制范围的改进建议采取行动** |

> [!tip] 第 2 版作者补充的更好模式
> **"Trading facilitators is a nice pattern. Like 'I'll facilitate for your team retrospective if you facilitate for mine.'"**
> ——**交换引导者是一个不错的模式。比如"如果你来给我的团队引导回顾，我就去给你的团队引导"。**
> **这让知识传播变成简单的双向流动，同时也让你作为 Scrum Master 能够完全参与你自己团队的回顾（而不是去引导它）。**

### 51. To change or not to change（p102）

> [!abstract] 本节主线（反直觉）
> **在许多情况下，仅仅清楚地识别出一个问题，就足以让它在下个 sprint 自动解决。因此，在引入改变之前，先考虑"什么都不做"。**

**例子**：**假设团队得出结论："我们团队内部沟通太少，所以我们不断踩到彼此的脚趾、搞乱彼此的设计。"**

| 该做什么？ | 评价 |
|---|---|
| 引入每日设计会议？ | **Well, maybe. But then again, maybe not.**（也许吧。但也可能不。） |
| 引入新工具以方便沟通？ | 同上 |
| 添加更多 wiki 页面？ | 同上 |

> [!note] 核心论点
> **"We've found that, in many cases, just identifying a problem clearly is enough for it to solve itself automatically next sprint."**
> ——**我们发现在许多情况下，仅仅清楚地识别出一个问题，就足以让它在下个 sprint 自动解决。**
> **尤其是如果你把 sprint 回顾贴在团队房间的墙上**（**这一点我们总是忘记去做——羞愧！**）。
> **你引入的每一个改变都有某种成本，所以在引入改变之前，考虑一下"什么都不做"、并希望问题自动消失（或变小）。**
> **上面那个例子（"我们团队内部沟通太少……"）就是一个典型例子——它可能最好通过"什么都不做"来解决。**

> [!warning] 另一个重要副作用
> **如果每次有人抱怨什么你就引入一个新改变，人们可能会变得不愿意透露较小的问题领域，那将是可怕的。**

### 52. Examples of things that may come up during retrospectives（p102）

> [!abstract] 本节给出四个典型议题及其典型行动（typical actions）。

#### 52.1 "We should have spent more time breaking down stories into sub-items and tasks"

| 维度 | 内容 |
|---|---|
| **现象** | **这相当常见。在每日站会上，团队成员每天发现自己说"我真的不知道今天该做什么"。于是每次每日站会之后你都要花时间去找具体的任务。通常前置做会更有效** |
| **Typical actions** | **None.（什么都不做。）团队大概会在下一次冲刺规划中自己解决这个问题。如果这种情况反复发生，就增加冲刺规划的时间盒** |

#### 52.2 "Too many external disturbances"（外部干扰太多）

**Typical actions（四条）**：

| # | 行动 |
|---|---|
| 1 | **请团队在下个 sprint 降低他们的 focus factor，以便他们有一个更现实的计划** |
| 2 | **请团队在下个 sprint 更好地记录干扰。谁干扰了、花了多长时间。这将使以后解决该问题更容易** |
| 3 | **请团队试着把所有干扰都引流（funnel）到 Scrum Master 或 PO 那里** |
| 4 | **请团队指定一个人作为"goalkeeper"（守门员）。所有干扰都被路由给他，以便团队其它人可以专注。可以是 Scrum Master，也可以是一个轮值的职位** |

> [!tip] 第 2 版作者的评价
> **"The rotating goalkeeper pattern is extremely common and usually works well. Try it!"**
> ——**轮值守门员模式极为常见，而且通常很有效。试试看！**

#### 52.3 "We overcommitted and only got half of the stuff done"（承诺过度，只做了一半）

| 维度 | 内容 |
|---|---|
| **Typical actions** | **None. 团队下个 sprint 大概不会过度承诺了。或者至少不会过度承诺得那么严重** |

> [!warning] 重要术语变更（2014，必背）
> **"By the way, as of 2014, the term 'sprint commitment' is gone entirely from the Scrum Guide. Instead, it's been renamed 'sprint forecast'."**
> ——**顺带一提，从 2014 年起，"sprint commitment"（冲刺承诺）这个词已从 Scrum Guide 中彻底消失。取而代之，它被更名为 "sprint forecast"（冲刺预测）。好得多！**
>
> **理由**：**"commitment" 这个词造成了太多的误解。许多团队以为 sprint 计划是某种承诺（有点傻，因为敏捷四大核心价值观之一就是"响应变化 高于 遵循计划"）。**
> **sprint 计划不是承诺，它是一个预测（forecast）和一个假设（hypothesis）——"This is how we think we best can reach the sprint goal."（这是我们认为了达成 sprint 目标所能采取的最佳方式。）**

> [!tip] 如果"持续交付得比预测的少"确实是个问题
> **那就严格应用 yesterday's weather：只拉入上个 sprint 完成的那么多故事点**（**或者如果你想讲究一点，取最近三个 sprint 的平均值**）。
> **这个简单而强大的技巧通常能让问题就此消融，因为你的 velocity 会变成自我调节的（self-adjusting）。**

#### 52.4 "Our office environment is too noisy and messy"（办公环境太吵太乱）

**Typical actions（两条）**：

| # | 行动 |
|---|---|
| 1 | **试着创造一个更好的环境，或者把团队搬到公司外（move the team offsite）。租一间酒店房间。随便什么。参见第 55 页"How we arrange the team room"** |
| 2 | **如果做不到，就让团队在下个 sprint 降低他们的 focus factor，并明确说明这是因为嘈杂和混乱的环境。希望这会让 PO 开始就此事去纠缠高层管理** |

> [!note] 作者的态度
> **幸运的是，我从来不必威胁把团队搬到公司外。但如果有必要我会的。**:o)

---

## PART ELEVEN – Slack time between sprints

> [!abstract] 本部分主线
> **在现实生活中，你不可能一直冲刺。你需要在 sprint 之间休息。如果你总是冲刺，你实际上只是在慢跑（jogging）。**

### 53. Slack time between sprints（p106）

> [!note] 核心比喻（必背）
> **"In real life, you can't always sprint. You need to rest between sprints. If you always sprint, you are in effect just jogging."**

> [!tip] 第 2 版作者把这条推广到人生
> **"That applies to life too, not just Scrum!"**（**这适用于生活，不只是 Scrum！**）
> **举例：如果我的生活中没有 slack，这本书就不会存在（第 2 版也不会，我的其它任何书、文章、视频等也不会）。**
> **Slack 对生产力与个人幸福感都极其重要！**
> **如果你是那种日历永远被排满的人，试试这个：打开你的日历，每周划出半天，写上 "slack" 或 "unbookable" 或类似的字。不要提前决定你要用那段时间做什么，就看看会发生什么。**:o)

> [!warning] 为什么 sprint 特别需要 slack
> **Scrum 与软件开发总体上同理。Sprint 是相当高强度的。作为开发人员，你从来无法真正松懈；每天你都得站在那个该死的会议上告诉大家你昨天完成了什么。**
> **很少有人会倾向于说："我大部分时间把脚搁在桌上，浏览博客、啜饮卡布奇诺。"**

#### 53.1 除了休息本身，另一个理由（信息消化）

> **"In addition to the actual rest itself, there is another good reason to have some slack between sprints."**
> ——**除了实际的休息之外，还有另一个在 sprint 之间留出 slack 的好理由：**
> **在 sprint 演示和回顾之后，团队和 PO 都会充满有待消化（digest）的信息和想法。**
> **如果他们立刻跑去开始规划下一个 sprint，很可能没人有机会消化任何信息或经验教训，PO 也没有时间在 sprint 演示之后调整他的优先级，等等。**

#### 53.2 三种排布：Bad / Better / Even better（+ Best?）

| 档次 | 排布 |
|---|---|
| **Bad（差）** | **sprint 回顾与随后的冲刺规划会议在同一天** |
| **Better（较好）** | **我们试着在启动新 sprint 之前引入某种 slack**（**更具体地说，是在 sprint 回顾之后、下一次冲刺规划会议之前的这段时间**）。**不过我们并不总是成功** |
| **最低要求** | **至少，我们努力确保 sprint 回顾与随后的冲刺规划会议不在同一天发生。每个人在启动新 sprint 之前至少应该睡一个"无 sprint 的好觉"（a good night's sprintless sleep）** |
| **Even better（更好）** | **在两个 sprint 之间放一个 "lab day"（实验日）** |

#### 53.3 Lab days（实验日）

| 要点 | 说明 |
|---|---|
| **是什么** | **"lab days"（或你随便叫它什么）——即那些允许开发人员基本上做任何他们想做的事的日子（好吧，我承认这是受 Google 启发）** |
| **可以做什么** | **例如：研读最新的工具与 API、为认证而学习、与同事讨论极客话题、写一个业余项目等** |
| **目标** | **我们的目标是在每个 sprint 之间有一个实验日。这样你能在 sprint 之间得到自然的休息，并且你的开发团队会有现实的机会保持他们的知识与时俱进。此外，这是一项相当有吸引力的雇佣福利** |
| **他们的实际频率** | **目前我们每月一次实验日。具体是每个月的第一个星期五** |
| **为什么不放在 sprint 之间？** | **因为我觉得全公司在同一时间过实验日很重要。否则人们往往不会认真对待它。而由于我们（到目前为止）没有让所有产品的 sprint 对齐，我不得不选择一个与 sprint 无关的实验日间隔** |
| **将来** | **也许有一天我们会试着让所有产品的 sprint 同步（即所有产品与团队有相同的 sprint 起止日期）。在那种情况下，我们一定会把一个实验日放在每个 sprint 之间** |

> [!tip] 第 2 版作者：Spotify 的做法
> **在 Spotify 经过大量实验之后，我们最终做的是全公司范围的 hack weeks（黑客周）。**
> **一年两次，我们做整整一周的"想做什么就做什么"，周五有演示和派对。**
> **全公司，不只是技术人员。它所激发的创新量简直惊人！**
> **而且因为每个人都在同一时间做，团队不太可能因依赖而被打乱（derailed）。**
> **我做了一个关于 Spotify 工程文化的视频，描述了黑客周和许多其它事情。可以在 http://tinyurl.com/spotifyagile 查看。**

---

## PART TWELVE – How we do release planning and fixed-price contracts

> [!abstract] 本部分主线
> **有时我们需要一次规划不止一个 sprint——典型场景是固定价格合同（fixed-price contract）。**
> **四步法：定义验收阈值 → 对最重要的条目做时间估算 → 估算 velocity → 汇总成发布计划（并持续调整）。**

### 54. How we do release planning and fixed-price contracts（p110）

| 要点 | 说明 |
|---|---|
| **为什么需要** | **有时我们需要一次向前规划不止一个 sprint**——**典型地，是配合一份固定价格合同，此时我们必须提前规划，否则就要冒"签下我们无法按时交付的东西"的风险** |
| **典型的发布规划要回答的问题** | **"when, at latest, will we be able to deliver version 1.0 of this new system"（我们最迟何时能交付这个新系统的 1.0 版）** |
| **作者的建议（谦逊）** | **如果你真的想学习发布规划，我建议你跳过这一章，改去买 Mike Cohn 的书《Agile Estimating and Planning》。我真希望我早点读过那本书（我是在我们自己摸索出这些东西之后才读到的……）。我的发布规划版本有点过于简化，但应该可以作为一个不错的起点** |
| **另一本推荐** | **也去看看 Eric Ries 的《Lean Startup》。一个大问题是：大多数项目倾向于累积到一次"大爆炸式发布"，而不是交付小的增量并度量以确认方向是否正确。精益创业如果被正确应用，会从根本上降低失败的风险与成本** |

### 55. Define your acceptance thresholds（p110）

> [!abstract] 本节主线
> **除了通常的产品待办列表，PO 还要定义一份"验收阈值（acceptance thresholds）"清单**——**它是对"产品待办列表中的重要性级别在合同上到底意味着什么"的简单分类。**

**示例规则（原样保留，必背）**：

| 重要性区间 | 含义 |
|---|---|
| **>= 100** | **All items with importance >= 100 must be included in version 1.0, or else we'll be fined to death.**（**必须包含在 1.0 版中，否则我们会被罚到死**） |
| **50–99** | **should be included in version 1.0, but we might be able to get away with doing them in a quick follow-up release**（**应该包含在 1.0 版中，但我们也许能靠"一个快速的后续发布"蒙混过去**） |
| **25–49** | **are required, but can be done in a follow-up release 1.1**（**是需要的，但可以在后续发布 1.1 中做**） |
| **< 25** | **are speculative and might never be needed at all**（**是投机性的，可能永远都不需要**） |

**对应的示例产品待办列表（原样保留）**：

| Importance | Name | 分类 |
|---|---|---|
| 130 | banana | **Red** |
| 120 | apple | **Red** |
| 115 | orange | **Red** |
| 110 | guava | **Red** |
| 100 | pear | **Red** |
| 95 | raisin | **Yellow** |
| 80 | peanut | **Yellow** |
| 70 | donut | **Yellow** |
| 60 | onion | **Yellow** |
| 40 | grapefruit | **Green** |
| 35 | papaya | **Green** |
| 10 | blueberry | **Green** |
| 10 | peach | **Green** |

> - **Red = must be included in version 1.0（banana 到 pear）**
> - **Yellow = should be included in version 1.0（raisin 到 onion）**
> - **Green = may be done later（grapefruit 到 peach）**

> [!note] 判读
> **所以如果我们在截止日期前交付了从 banana 到 onion 的所有东西，我们就安全了。**
> **如果时间不够，我们也许可以靠跳过 raisin、peanut、donut 或 onion 蒙混过去。onion 以下的一切都是额外奖励（bonus）。**

> [!tip] 第 2 版作者
> **当然，你也可以在没有数字重要性评分的情况下做这个分析！只要给列表排序就行。不过你已经懂这个了。**

### 56. Time-estimate the most important items（p111）

| 要点 | 说明 |
|---|---|
| **为什么需要估算** | **为了做发布规划，PO 需要估算——至少对所有被包含在合同中的故事** |
| **协作性质** | **就像冲刺规划时一样，这是 PO 与团队之间的合作性工作**——**团队做估算，PO 描述条目并回答问题** |
| **估算的价值梯度** | **一个时间估算如果结果接近正确，就是有价值的；如果结果偏差了（比如说）30% 那么多，价值就较低；而如果它与现实毫无联系，就完全一文不值** |

> [!note] 关于"时间估算价值 vs 谁来计算 & 花多长时间"的三条结论（必背）
> **"All that was just a long-winded way of saying:"**（上面那一大段绕来绕去，其实就是在说：）
> 1. **Let the team do the estimates.**（**让团队来做估算。**）
> 2. **Don't make them spend too much time.**（**不要让他们花太多时间。**）
> 3. **Make sure they understand that the time estimates are crude estimates, not commitments.**（**确保他们理解：时间估算是粗糙的估算，不是承诺。**）

#### 56.1 估算会议的典型做法

| 步骤 | 做法 |
|---|---|
| 1 | **通常 PO 把整个团队召集到一个房间里，提供一些茶点，并告诉团队本次会议的目标是对产品待办列表中前 20 个（或随便多少个）故事做时间估算** |
| 2 | **他把每个故事过一遍，然后让团队开工** |
| 3 | **PO 留在房间里，按需回答 questions 并澄清每个条目的范围** |
| 4 | **就像做冲刺规划时一样，"how to demo" 字段是降低误解风险的非常有用的方式** |

> [!warning] 两条约束（必背）
> 1. **这个会议必须被严格时间盒化，否则团队往往会花太多时间、只估算了太少的故事。**
> 2. **如果 PO 希望在这上面花更多时间，他就简单地之后再安排一次会议。团队必须确保这些会议对他们当前 sprint 的影响对 PO 是清晰可见的，以便他理解：他们做时间估算的工作不是免费的。**

**估算结果示例（故事点，原样保留）**：

| Imp | Name | Estimate |
|---|---|---|
| 130 | banana | 12 |
| 120 | apple | 9 |
| 115 | orange | 20 |
| 110 | guava | 8 |
| 100 | pear | 20 |
| 95 | raisin | 12 |
| 80 | peanut | 10 |
| 70 | donut | 8 |
| 60 | onion | 10 |
| 40 | grapefruit | 14 |
| 35 | papaya | 4 |
| 10 | blueberry | （空） |
| 10 | peach | （空） |

> [!warning] 第 2 版作者的术语纠正（必背）
> **"Very confusing to call those 'time estimates'. Call them 'size estimates' instead."**
> ——**把它们叫"时间估算"非常容易混淆。改叫"规模估算（size estimates）"吧。**
> **我不知道 "banana" 要花多久，但我相当肯定它比 "apple" 长一点、比 "orange" 短很多。**
> **宁可大致正确，也不要精确错误（Better to be roughly right than precisely wrong!）**

### 57. Estimate velocity（p113）

| 步骤 | 数值 |
|---|---|
| **前提** | 我们已经对最重要的故事有了某种粗糙的时间估算 |
| **下一步** | **估算我们每个 sprint 的平均 velocity** |
| **这意味着** | **我们需要决定我们的 focus factor**（参见 p24 "How does the team decide which stories to include in the sprint"） |
| **第 2 版作者的反应** | **"Oh no, not that darn focus factor again…."**（哦不，又是那个该死的 focus factor……） |

#### 57.1 Focus factor 的含义

> **"Focus factor is basically 'how much of the team's time is spent focusing on their currently committed stories'."**
> ——**focus factor 基本上就是"团队有多少时间是花在专注于他们当前已承诺的故事上"。**
> **它永远不会是 100%，因为团队会在以下事情上损失时间**：
> **做未计划的条目、做上下文切换、帮助其它团队、查邮件、修他们坏掉的电脑、在厨房里争论政治**等等。

#### 57.2 完整算例（原样保留）

| 输入 | 数值 |
|---|---|
| **团队 focus factor** | **50%**（**相当低——我们通常在 70% 左右徘徊**） |
| **sprint 长度** | **3 周（15 天）** |
| **团队规模** | **6 人** |
| **每个 sprint 的总人天** | **90 man-days** |
| **由于 50% focus factor，可预期完成** | **45 man-days 的故事量** |
| **估算 velocity** | **45 story points** |

> [!tip] 第 2 版作者的替代做法
> **"Skip focus factor. Ask the team to stare at the list and make an educated guess of how far they can get in one sprint. Count up the points. That will be faster than focus factor, and about as accurate/inaccurate."**
> ——**跳过 focus factor。让团队盯着列表，凭经验猜一下他们一个 sprint 能走多远。把点数加起来。这会比 focus factor 更快，而且准确/不准确程度大致相当。**
> **宁可大致正确，也不要……——哦等等，我已经说过了。**

> [!note] 换算
> **如果每个故事的时间估算都是 5 天（它们并不是），那么这个团队每个 sprint 大约能产出 9 个故事。**

### 58. Put it together into a release plan（p114）

> [!note] 做法
> **既然我们有了时间估算和一个 velocity（45），我们就可以轻易地把产品待办列表切成若干 sprint。**

| Imp | Name | Estimate | Sprint |
|---|---|---|---|
| 130 | banana | 12 | **Sprint 1**（12+9+20 = 41） |
| 120 | apple | 9 | **Sprint 1** |
| 115 | orange | 20 | **Sprint 1** |
| 110 | guava | 8 | **Sprint 2**（8+20+12 = 40） |
| 100 | pear | 20 | **Sprint 2** |
| 95 | raisin | 12 | **Sprint 2** |
| 80 | peanut | 10 | **Sprint 3**（10+8+…） |
| 70 | donut | 8 | **Sprint 3** |
| 60 | onion | 10 | **Sprint 3** |
| 40 | grapefruit | 14 | **Sprint 4** |
| 35 | papaya | 4 | **Sprint 4** |
| 10 | blueberry | 10 | **Sprint 4** |

> [!warning] 语料说明
> 上表最后一行 `peach` 的重要性与估算值在 PDF 抽取中残缺，原文该处表格排版被打散（只能确认它排在 blueberry 之后），故本表未列出其数值，不做推测。

装填规则（原文原话，必背）：

> Each sprint includes as many stories as possible without exceeding the estimated velocity of 45.

结论换算链（必背）：

| 量 | 值 |
| --- | --- |
| 完成所有 must have + should have 需要 | 3 个 sprint |
| 3 个 sprint = | 9 个日历周 = 2 个日历月 |
| 实际承诺给客户的交付期 | **3 个月**（多留 1 个月 reserve 作缓冲） |

缓冲用途：抵御糟糕的时间估算、意外问题、意外需求。

#### 58.1 备选做法：velocity 估成区间 + All / Some / None 三列（p115）

与其给一个点估计，不如把 velocity 估成**区间**（例：30–50 点），再把 backlog 切成三个列表：

| 列表 | 含义 |
| --- | --- |
| **All** | 即使 velocity 只有下限（30），这些故事**全部**会做完 |
| **Some** | 这些故事**会做一部分**，但不是全部 |
| **None** | 即使 velocity 达到上限（50），这些故事也**一个都不做** |

> [!tip] 为什么这个做法"很漂亮"（原文 nice thing）
> 每三周就能给客户演示一个可用的东西，并邀请他边看边改需求（当然取决于合同怎么签）。把"固定日期 vs 固定范围"的两难，转化成了"优先级分层"的问题。

#### 58.2 Adapting the release plan（调整发布计划，p115）

> [!note] 核心考点：一句话原则
> "Reality will not adapt itself to a plan, so it must be the other way around."（现实不会去适配计划，只能是计划去适配现实。）

每个 sprint 之后的调整流程（步骤化）：

1. 看该 sprint 的**实际 velocity**。
2. 若实际值 vs 估算值差异很大 → **修订后续 sprint 的估算 velocity**，并更新发布计划。
3. 若因此陷入麻烦，PO 有两条路：
   - 与客户谈判（砍范围）；
   - 与团队一起想办法提 velocity / 提 focus factor —— 例如移除 sprint 中识别出的某个严重 impediment。

原文给的客户沟通话术（原样保留要点）：

> "Hi, we're running a bit behind schedule but I believe we can make the deadline if we just remove the embedded Pac-Man feature that takes a lot of time to build. We can add it in the follow-up release three weeks after the first release if you like."

> [!note] 这段话背后的取舍模型（易考）
> 给客户的是**诚实 + 早期选择权**："按时交付最重要的东西" vs "晚点交付全部东西"。原文评价："Usually not a hard choice."（通常不难选。）

> [!info] 延伸资源（原文给出）
> 作者做过一个 15 分钟视频 "Agile Product Ownership in a Nutshell"，讲发布计划与 backlog 管理：<http://tinyurl.com/ponutshell>

---

## PART THIRTEEN – How we combine Scrum with XP（p117）

> [!abstract] 本部分主线
> Scrum 管**管理与组织实践**，XP 管**编程实践**——两者互补，所以能天然结合。作者逐个过了一遍 XP 实践在他团队的落地情况：结对编程、TDD、增量式设计、持续集成、集体代码所有权、信息化工作空间、编码规范、可持续节奏。

### 59. How we combine Scrum with XP（p117）

> [!note] 核心考点：为什么 Scrum 与 XP 能结合（一句话）
> "Scrum focuses on management and organization practices while XP focuses mostly on actual programming practices. That's why they work well together – they address different areas and complement each other."

> [!info] 必背八卦/史料（Jeff Sutherland 口述，作者转述）
> 最早的 Scrum **其实做了全部 XP 实践**。是 Ken Schwaber 说服 Jeff Sutherland 把工程实践从 Scrum 里拿掉，目的是让模型保持简单、把技术实践交给团队自己负责。
> 代价：Scrum 因此传播得更快，但**大量团队因为缺少支撑可持续敏捷的技术实践而受苦**。

#### 59.1 与 Scrum 重叠的 XP 实践（怎么取舍，p118）

| XP 实践 | 处理方式 |
| --- | --- |
| Whole team（全队） | 直接采用 Scrum 的对应做法 |
| Sit together（坐在一起） | 同上 |
| Stories（故事） | 同上 |
| Planning game（计划游戏） | 同上 |

> [!warning] 易错点
> 作者明说"并非所有团队都采纳了所有实践"，他只是在**总体上**实验过 XP/Scrum 组合的大部分方面。不要把这本书的 XP 部分读成"必须全做"。

#### 59.2 Pair programming（结对编程，p118）

作者团队状态：只有一个团队在认真做，做了几个 sprint 之后效果不错，作者因此想去辅导更多团队尝试。

> [!note] 核心考点：结对编程的 10 条结论（逐条背，高频）

| # | 结论（原文要点） |
| --- | --- |
| 1 | 确实**提升代码质量** |
| 2 | 确实**提升团队专注度**（例：背后的人问"这东西对本 sprint 真的必要吗？"） |
| 3 | 令人意外的是，很多强烈反对结对的人**其实根本没试过**；一旦试了，很快就喜欢上 |
| 4 | 结对**很累**，不该整天做 |
| 5 | **频繁换搭档**是好事 |
| 6 | 确实**加快知识在组内扩散**，而且快得惊人 |
| 7 | 有些人就是不舒服；**不要**因为一个人不适应结对就把优秀的程序员扔掉 |
| 8 | **代码评审（code review）是结对的可接受替代方案** |
| 9 | **Navigator**（不碰键盘那个人）也该**有自己的一台电脑**：不是用来开发，而是做小 spike、在 driver 卡住时查文档 |
| 10 | **不要强推**；鼓励 + 提供合适工具，让大家按自己的节奏实验 |

> [!question] 自测
> 有人说"结对编程会浪费一半人力"，用上表哪几条反驳？（提示：结论 1/2/6，以及"整天做"的否定——结论 4）

#### 59.3 Test-driven development（TDD，p118）

> [!note] 核心考点：TDD 的 10 秒总结（必背原文定义）
> "…you write an automated test, then you write just enough code to make that one test pass, then you refactor the code primarily to improve readability and remove duplication. Rinse and repeat."
> 三步循环：**写自动化测试 → 写刚好让这一个测试通过的代码 → 重构（主要为提升可读性、消除重复）→ 重复**。

> [!warning] 必背：作者对 TDD 的态度在两版之间发生了反转
> | | 第 1 版（2007） | 第 2 版（2015） |
> | --- | --- | --- |
> | 态度 | "Amen! … more important than both Scrum and XP"，近乎宗教式狂热 | "TDD 是个相当小众的技术，很少人有耐心掌握它" |
> | 做法 | 会想方设法把它塞进团队 | 教技术，但**让团队自己决定做多少、什么时候做** |
>
> 结论句（必背）："Test automation is crucial, but TDD is optional."（**测试自动化是关键，TDD 是可选的**。）

##### 59.3.1 关于 TDD 的四点反思（p120）

| # | 反思 |
| --- | --- |
| 1 | **TDD 很难**，程序员要花一段时间才能"get it"。很多时候无论怎么教、怎么辅导、怎么演示都没用——**唯一有效的办法是让他和一个擅长 TDD 的人结对**。一旦 get 到，通常会被"严重感染"，再也不想用别的方式工作 |
| 2 | TDD 对**系统设计**有深刻的正面影响 |
| 3 | 在新产品里把 TDD（尤其**黑盒集成测试**）跑起来需要时间，但**投资回报很快** |
| 4 | 一定要投入时间让"写测试"这件事变容易：找对工具、培训人、提供合适的工具类/基类 |

##### 59.3.2 不强推 TDD 时，作者辅导的四条原则（p120，必背）

1. **每个关键特性至少有一个端到端验收测试**，通过 GUI 或紧贴 GUI 之下与系统交互。
2. **任何复杂或业务关键的代码都要有单元测试覆盖**。
3. 这样总会留下一些未被覆盖的代码 —— **没关系**，但要**清楚知道哪些没被覆盖**，确保这是**有意的权衡**而不是单纯的疏忽。
4. **边写边测**，不要攒到以后（"you'll be just as busy later as you are now"）。

> [!note] 必背数值
> 按上述四条做，由于**收益递减定律**，测试覆盖率通常落在 **70% 左右**。

##### 59.3.3 TDD 工具箱（原样保留，p121）

| 工具 | 用途 |
| --- | --- |
| `jUnit` / `httpUnit` / `jWebUnit` | 单元 / HTTP / Web 测试（当时在考虑 `TestNG` 和 `Selenium`） |
| `HSQLDB` | 嵌入式**内存数据库**，用于测试 |
| `Jetty` | 嵌入式**内存 Web 容器**，用于测试 |
| `Cobertura` | 测试**覆盖率**度量 |
| `Spring framework` | 装配不同类型的 test fixture（带 mock / 不带 mock / 外部数据库 / 内存数据库 等） |

> [!tip] 他们最成熟的做法（值得抄）
> **自动化黑盒验收测试**：在内存中启动整个系统（含数据库和 Web 服务器），只通过系统的**公开接口**（例如 HTTP）访问它。
> 好处链（必背）：极快的 develop-build-test 循环 → 形成安全网 → 开发者有信心**频繁重构** → 系统长大的同时设计保持干净简单。

##### 59.3.4 TDD on new code（新代码上的 TDD，p121）

> [!note] 结论
> **所有新开发都做 TDD**，即使这意味着项目初始搭建更慢（需要更多工具与测试脚手架支持）。原文称这是 "a bit of a no-brainer"——收益大到没有任何借口不做。

##### 59.3.5 TDD on old code（老代码上的 TDD，p121）

> [!warning] 核心考点：难度对比
> TDD 很难；但在一个**从一开始就不是用 TDD 建起来的**代码库上尝试 TDD —— **那才是真的难**。

> [!note] 遗留系统自动化的失败案例 + 教训（p122，高频实践题）
> 背景：一个年代久远、状态极糟、**完全没有测试**的复杂系统（游戏系统）；每次发布都靠一支专职测试团队做大量手工回归 + 性能测试，严重拖慢开发发布周期。
> 尝试 A（失败）：花几个月硬做测试自动化 → "banging our heads against the wall"，几乎没有进展。
> 尝试 B（成功）：承认暂时甩不掉手工回归测试，改问"**怎么让手工测试更省时间？**" → 测试团队大量时间花在琐碎的准备上（在后台逛来逛去配置赛事、干等定时赛事开始）→ 于是做了一些小工具/快捷脚本来做这些苦活。
>
> **Lesson learned（必背）**：
> 如果你被手工回归测试困住、想把它自动化掉 —— **别直接做**（除非真的很容易）。先**造出让手工回归测试更轻松的东西**，之后再考虑把测试本身自动化。

> [!info] 延伸资源（原文给出）
> - 作者说要写 "TDD from the Trenches"，**最终没写成**（原文自嘲 "Never got around to writing that…"）。
> - 遗留代码经典书：Michael Feathers《Working Effectively with Legacy Code》。
> - 技术债文章：<http://blog.crisp.se/tag/technical-debt>

#### 59.4 Incremental design（增量式设计，p122）

> [!note] 定义（必背）
> **从一开始就保持设计简单，并持续改进它**；而不是"一开始就把设计做对，然后冻结它"。

自评：做得还不错 —— 花合理时间重构和改进现有设计，**很少做大型前置设计**。
失败模式（原文承认）：有时会让一个摇摇欲坠的设计"扎得太深"，导致重构变成一个大工程。

> [!tip] 关键因果（考点）
> "Continuous design improvement is mostly an automatic side effect of doing TDD." —— **持续的设计改进，基本上就是做 TDD 的自动副作用**。这条把 59.3 和 59.4 串起来了。

#### 59.5 Continuous integration（持续集成，p122）

工具栈：**Maven + QuickBuild**。作者评价："extremely valuable and timesaving"。

> [!note] 核心考点：CI 解决什么问题
> 它是老问题 "**hey, but it works on my machine**" 的终极解药。持续构建服务器充当"**裁判**/参照点"，用来判定所有代码库的健康度。

CI 的两种触发（步骤化，必背）：

| 触发 | 行为 |
| --- | --- |
| **每次有人签入代码** | 服务器被唤醒 → 在共享服务器上**从零构建**全部内容 → **跑所有测试** → 若失败就**发邮件通知全团队**，邮件里带上"是哪次改动搞坏了构建"的信息、测试报告链接等 |
| **每天晚上** | 从零重建产品 → 发布二进制包（ear/war 等）、文档、测试报告、测试覆盖率报告、依赖报告到内部文档门户；某些产品还会**自动部署到测试环境** |

> [!tip] 成本评价
> "Setting this up was a lot of work, but worth every minute."（搭建很费功夫，但每一分钟都值。）

##### 59.5.1 再往前一步：持续交付（p123）

> [!note] 定义
> **每个 commit 都是一个发布候选，发布是一个单击操作**（single-click operation）。
> 作者立场：现在越来越多团队这么做，他**所有个人项目**都这么做；建议在**任何新产品的开头**就搭起来 —— "Pays off almost immediately"。
> 推荐阅读：《Continuous Delivery》。

#### 59.6 Collective code ownership（集体代码所有权，p124）

现状：鼓励，但**并非所有团队都采纳**。

> [!note] 核心考点：一条因果链
> **结对编程 + 频繁轮换搭档 → 自动带来高水平的集体代码所有权 → 团队非常健壮**（例如：某个关键人物生病，sprint 也不会因此死掉）。

> [!tip] Spotify 模式（第 2 版补充）
> **"internal open source"（内部开源）**：所有代码放在内部 GitHub 上，任何人都可以 clone 仓库、发 pull request，就跟公共开源项目一样。

#### 59.7 Informative workspace（信息化工作空间，p124）

- 所有团队都有白板和空白墙面，用得还不错；大多数房间里墙上贴满产品与项目的各种信息。
- **最大的问题**：墙上的旧垃圾会堆积 —— 作者考虑在每支团队里引入一个 "**housekeeper**"（保洁员）角色。
- 鼓励使用**任务板**，但并非所有团队都采纳（交叉引用 pg. 55 "How we arrange the team room"，见本笔记第 36 节）。

#### 59.8 Coding standard（编码规范，p124）

> [!note] 时机反思
> 最近才开始定编码规范，"Very useful, wish we had done it earlier"。
> 做法要点（必背）：**几乎不花时间** —— 从简单开始，让它慢慢长大；**只写下对所有人来说不那么显而易见的东西**；能链接到既有材料就链接。

> [!tip] 为什么需要编码规范（原文论证）
> 每个程序员都有自己鲜明的风格：怎么处理异常、怎么写注释、什么时候返回 `null`……有些差异无所谓，有些则会导致**严重不一致的系统设计和难读的代码**。规范只要聚焦在"真正重要的东西"上就很有用。

##### 59.8.1 他们的编码规范条目（原样保留，p125）

前置声明：**这些规则都可以违反，但必须有充分理由并写下来。**

| 条目 | 内容 |
| --- | --- |
| 默认规范 | 采用 Sun code conventions：<http://java.sun.com/docs/codeconv/html/CodeConvTOC.doc.html> |
| 异常处理（最狠一条） | **"Never, ever, ever catch exceptions without logging the stack trace or re-throwing."** —— `log.debug()` 也行，就是别把堆栈丢了 |
| 解耦 | 用 **setter 注入**把类彼此解耦（当然，紧耦合是想要的除外） |
| 命名 | 避免缩写；众所周知缩写如 `DAO` 可以接受 |
| 返回值 | **返回 Collection 或数组的方法不应返回 `null`**，返回空集合 / 空数组 |

> [!info] 不重复造轮子
> 作者直接推荐抄 Google 的：<http://google-styleguide.googlecode.com>

#### 59.9 Sustainable pace / energized work（可持续节奏，p125）

> [!note] 核心考点（与大量敏捷书一致）
> 长期加班在软件开发中是**反生产力**的。作者"经过一些非自愿的实验"后完全同意。

> [!warning] 必背案例（p125–126）
> - 一年前，最大的那个团队在**疯狂加班**；既有代码库质量极差，大部分时间在救火；测试团队（也在加班）根本没机会做正经的质量保证；用户在生气，小报在"生吞活剥"他们。
> - 几个月后把工时降到正常水平（除了项目冲刺期偶尔加班）→ **生产率和质量都明显提升**。
> - 作者克制声明：降工时**绝不是**改善的唯一因素，但大家确信它占了很大一部分。

> [!note] 底层原理（必背）
> 在软件开发（以及任何复杂、创造性的工作）中，**投入的小时数与交付的价值之间几乎没有相关性**。真正起作用的是 **focused, motivated hours**（专注、有动力的小时）。
> 典型体验：周六早上来办公室，安静地干两小时，干出**差不多一整周**的活。
> 结论：**不要逼人加班**，除非是极少数、短期内真正需要的例外。"Plus, burning people out is Evil."

> [!question] 自测
> 为什么"加班"在软件项目里常常是净负收益？用本节的因果链回答：加班 → 代码质量差 → 救火 → 测试没时间 → 用户愤怒 → 更多救火。

---

## PART FOURTEEN – How we do testing（p127）

> [!abstract] 本部分主线
> 这是**最难的一部分**（作者原话：不确定它是 Scrum 最难的部分，还是整个软件开发最难的部分）。核心议题：验收测试阶段能不能取消？测试人员在 Scrum 团队里到底是什么角色？sprint 节奏与验收测试节奏如何错开？
> 第 2 版重大反转：作者**否定了自己第 1 版"甩不掉验收测试阶段"的结论**（详见 60.1 的标注）。

### 60. How we do testing（p127）

> [!tip] 为什么测试做法在各组织间差异最大（原文列举的 6 个变量）
> ① 有多少测试人员；② 测试自动化程度；③ 系统形态（纯服务端 + Web 应用 vs 要发盒装软件）；④ 发布周期长度；⑤ 软件的关键程度（blog 服务器 vs **飞行控制系统**）；⑥ 等等。

#### 60.1 You probably can't get rid of the acceptance-test phase（p128）

> [!note] 理想 Scrum 的推论（先立靶子）
> 理想 Scrum 世界里，一个 sprint 产出一个**潜在可部署**的版本 —— 那就直接部署呗？

> [!warning] ⚠️ 原文内部矛盾：第 1 版结论 vs 第 2 版自我否定（必背考点）
> | 版本 | 立场 |
> | --- | --- |
> | 第 1 版（2007） | "Our experience is that this usually doesn't work. There will be nasty bugs. If quality has any sort of value to you, **some kind of manual acceptance testing phase is required**." |
> | 第 2 版（2015） | "**What a load of crap!** I can't believe I wrote that! … Shame on me! Baaaad author, don't do that again! *slap*" |
>
> 作者修正后的立场：**手工测试确实重要、某种程度上不可避免，但它应该由团队在 sprint 内做掉**，而不是甩给某个独立小组、或攒到一个未来的测试阶段 —— "That's why we ditched the waterfall model, remember?"

##### 60.1.1 "acceptance-test phase" 的准确定义（p129）

> [!note] 必背定义
> 指的是**测试 + 调试 + 重新发布**的**整段时期**，一直持续到出现一个足够好、可以上生产的版本为止。

##### 60.1.2 独立测试团队模式（第 1 版描述的做法，p129）

| 环节 | 内容 |
| --- | --- |
| 谁测 | 不属于 Scrum 团队的**专职测试人员** |
| 测什么 | Scrum 团队**想不到** / **没时间做** / **没硬件做**的那些测试 |
| 怎么测 | 以**与最终用户完全相同的方式**访问系统 → 因此（假设系统面向人类用户）**必须手工** |
| 结果 | 测试团队找 bug → Scrum 团队出 bug-fix 版本 → 最终向用户发布修好的 1.0.1，而不是摇摇欲坠的 1.0.0 |

#### 60.2 Minimize the acceptance-test phase（p129）

> [!note] 第 2 版立场
> 验收测试阶段让人痛苦、"明显很不敏捷"。作者现在的看法：**能去掉就去掉**。他见过真正敏捷的公司通过**取消独立验收测试阶段、把这部分工作并进 sprint**，既提速又提质量。
> 如果你觉得不可避免，可能是被现状蒙住了眼睛（作者亲承自己当年就是）。
> **但**：本章仍提供了一些有用的模式，作为在"并进 sprint"之前的**临时措施**。

> [!tip] 核心考点：最小化验收测试阶段的两条路径（必背）
> 目标是**最小化验收测试阶段所需的时长**，做法是：
> 1. **最大化 Scrum 团队交付代码的质量**；
> 2. **最大化手工测试工作的效率**（找最好的测试人员、给他们最好的工具、让他们报告那些可以被自动化的浪费时间任务）。

##### 60.2.1 提升交付质量的两个最有效的办法（p130）

| 办法 | 说明 |
| --- | --- |
| **把测试人员放进 Scrum 团队** | 见 60.3 |
| **每个 sprint 少做一点**（Do less per sprint） | 见 60.4 |

#### 60.3 Increase quality by putting testers in the Scrum team（p130）

> [!note] 必背：作者先堵两个反对意见
> | 反对意见 | 作者的回应（要点） |
> | --- | --- |
> | "这不是显而易见吗？Scrum 团队本来就该是跨职能的！" | ——（作者同意，但要澄清"tester"的含义） |
> | "Scrum 团队应该是无角色的！我们不能有个只做测试的人！" | 关键澄清：这里的 "tester" 指的是"**主要技能是测试**的人"，而不是"**角色是只做测试**的人" |
>
> 补充论证（必背）：**"跨职能"不等于"每个人都懂一切"**，只意味着**每个人都愿意做超出自己本行的事**。我们要的是**专业化与跨职能的良好混合**：整个团队对产品质量集体负责，几乎每个人都会参与测试；而 tester 负责**引导**这项工作、与开发者**结对做测试自动化**、并亲自做更复杂的手工测试。

> [!warning] 一句大实话（考点）
> "Developers are often quite lousy testers. Especially developers testing their own code."（开发者常常是很烂的测试者，尤其是测试自己的代码时。）

##### 60.3.1 The tester is the "sign-off guy"（签字放行的人，p131）

> [!note] 机制（必背）
> 除了"只是团队成员"之外，tester 还有一项重要工作：**在他签字之前，sprint 里的任何东西都不算 "done"**。
> 理由：开发者经常在东西其实没完成时说"做完了"——即使 done 的定义非常清楚（见第 19 节 / pg. 32），开发者也会频繁忘记；程序员是没耐心的人，想尽快奔向下一项。

Mr. T 判定 done 的操作步骤（原样保留）：

1. **先测**（surprise）—— 很多情况下会发现开发者认为"done"的东西**根本没法测**：没签入、没部署到测试服务器、起不来等等。
2. 测完功能后，与开发者**一起过一遍 "done" 清单**（如果有）。
3. 逐条核对：例如 done 的定义要求有 release note，Mr. T 就检查有没有 release note；若有更正式的规格说明（他们很少），也一并核对。

> [!tip] 副作用
> 团队因此有了一个**最适合组织 sprint demo** 的人。

> [!warning] ⚠️ 第 2 版反转（必背）
> "I'm not a big fan of the sign-off guy pattern any more." 理由：**它引入瓶颈，把太多责任压在一个人身上**。作者承认在某些情境下仍有用（当时确实有用），并补一句：**如果有人该为质量签字，那应该是一个真实用户**。

##### 60.3.2 What does the tester do when there is nothing to test?（p131）

> [!note] 问题场景
> 团队可能要一周才完成第一个 story，这期间 Mr. T 干什么？

按优先级的处理顺序（步骤化）：

1. **为测试做准备**：写测试规格、准备测试环境等 —— 这样开发者一有东西可测，Mr. T 就能**立刻扑上去**，不用等。
2. **若团队在做 TDD**：从第一天起就有人在写测试代码 → tester 应与写测试代码的开发者**结对**。
3. **若 tester 完全不会编程**：仍然结对，只是**只做 navigator，让开发者敲键盘**。理由（必背）：**一个好的测试者想出的测试类型，和一个好的开发者想出的不一样，二者互补**。
4. **若没做 TDD，或写测试用例填不满 tester 的时间**：他就**做任何能帮助团队达成 sprint 目标的事**，和其他成员一样。此时团队需要在 sprint 计划会上**识别出所有非编程任务**。

> [!tip] 考点：为什么要在 sprint 计划会上专门找"非编程任务"
> 团队在把 story 拆成 task 时**倾向于只关注编程任务**，但通常 sprint 里有大量非编程任务要做。花时间识别它们，Mr. T 即使不会编程、当下也没东西可测，也能贡献很多。

sprint 中常见的非编程任务清单（原样保留，p132）：

| 非编程任务 |
| --- |
| 搭建测试环境 |
| 澄清需求 |
| 与运维讨论部署细节 |
| 写部署文档（release notes、RFC，或你们组织用的任何形式） |
| 对接外部资源（例如 GUI 设计师） |
| 改进构建脚本 |
| 进一步把 story 拆成 task |
| 收集开发者的关键问题并把它们问清楚（去拿答案） |

##### 60.3.3 反过来：Mr. T 成了瓶颈怎么办？（p132）

> [!note] 场景
> sprint 最后一天，突然一大堆东西都"完成"了，Mr. T 根本测不过来。
> **解法**：让**全团队都变成 Mr. T 的助手** —— 他决定哪些必须自己亲测，把"苦力测试"**委派给团队其余人**。
> 作者点评（必背）："That's what cross-functional teams are all about!"（跨职能团队的意义就在这儿。）

> [!tip] 一句总结（p133，值得背）
> "So yes, Mr. T does have a special role in the team, but he is still allowed to do other work, and other team members are still allowed to do his work."
> 作者点评：这也是看待团队里**其他所有专长**的好方式。

#### 60.4 Increase quality by doing less per sprint（p133）

> [!note] 核心考点（一句话）
> 回到 sprint 计划会：**别往 sprint 里塞太多 story**。如果有质量问题、或验收测试周期很长 → 每个 sprint 少做一点。

收益链（必背，几乎自动发生）：

| 少做一点 → | 更高质量 |
| --- | --- |
| → | 更短的验收测试周期 |
| → | 更少的 bug 影响到最终用户 |
| → | **长期更高的生产率**（团队能一直专注做新东西，而不是反复修一直坏掉的旧东西） |

> [!tip] 必背金句（第 2 版作者再次强调 "This is just so totally true! I keep seeing it over and over again"）
> "It is almost always cheaper to build less, but build it stable, rather than to build lots of stuff and then have to do panic hot fixes."
> （做得少但做得稳，几乎总是比做一大堆然后再去搞救火式热修复更便宜。）

#### 60.5 Should acceptance testing be part of the sprint?（p133）

现状（原文自述 "We waver a lot here"）：有些团队把验收测试放进 sprint，**大多数团队没放**，两个理由：

| # | 理由 |
| --- | --- |
| 1 | **sprint 是时间盒**，而验收测试（按作者定义含调试与重新发布）**极难时间盒化**。时间到了还剩一个严重 bug 怎么办？带严重 bug 上生产？还是等到下个 sprint？**多数情况下两种都不可接受** → 所以他们把手工验收测试放在 sprint 之外 |
| 2 | **多个 Scrum 团队做同一个产品时**，手工验收测试必须针对**两个团队成果的合并结果**来做。如果两个团队都在 sprint 内各自做了手工验收，你仍然需要一个团队来测最终发布版（即两个团队工作的集成构建） |

> [!note] 但作者的最终立场（必背）
> "This is by no means a perfect solution but good enough for us in most cases."
> 紧接着：**"Again, strive to make acceptance testing part of each sprint."** 做到这一点需要时间，但你不会后悔；**即使永远做不到，"尝试"这个行为本身就会促使你对工作方式做大量改进**。

#### 60.6 Sprint cycles vs. acceptance-test cycles（p134）

> [!note] 理想图景（"perfect McScrum world"）
> 每个 Scrum 团队每个 sprint 后都发布一个**可上生产**的新版本 → 根本不需要验收测试阶段。

> [!tip] 第 2 版补充：这不是幻想
> 作者见过真实团队**每天发布到生产，有时一天好几次**。当 Scrum 培训师对他们说"每个 sprint 结束时你必须有一个经过充分测试的、潜在可发布的增量"时，他们的反应是："Huh? 为什么要等那么久？"
> 做法（步骤化）：**卷起袖子 → 找出是什么阻碍你每个 sprint 都拿到可发布的代码 → 一个问题一个问题修掉**。无论你现在的发布周期是月还是年，**渐进但持续地缩短它**。

##### 60.6.1 更现实的图景（必背的恶性循环，p135–136）

| 时点 | 发生了什么 |
| --- | --- |
| Sprint 1 之后 | 发布了一个有 bug 的 1.0.0 |
| Sprint 2 期间 | bug 报告涌入，团队大部分时间在调试，**被迫在 sprint 中途做一次 bug-fix 发布 1.0.1** |
| Sprint 2 结束时 | 发布新的特性版本 1.1.0 —— **当然更烂**，因为这次因为上次的干扰，能把它做对的时间更少 |
| …… | 如此循环（原文：Sprint 2 里的**红色对角线象征混乱**） |

> [!warning] 易错点：有验收测试团队也解决不了这个问题
> 唯一区别是 bug 报告**来自测试团队而不是愤怒的最终用户**。从商业角度看这是巨大差别，但对开发者来说**几乎是一回事**（只是测试人员通常没最终用户那么有攻击性）。
> 作者坦承：**"We haven't found any simple solution to this problem."**

> [!note] 第一原则
> 再次强调：**最大化 Scrum 团队交付代码的质量** —— 在 sprint 内、早期发现和修复 bug 的成本，与事后发现修复的成本相比**极其低**。

##### 60.6.2 Approach 1："Don't start building new stuff until the old stuff is in production"（p136）

| 项 | 内容 |
| --- | --- |
| 直觉 | 听起来很棒（"Did you also get that warm fuzzy feeling?"） |
| 实践 | 他们几次差点采纳，还画过 fancy 模型，但每次都在意识到**下侧面**后改主意 |
| 下侧面（第 1 版理由） | 必须在 sprint 之间加一段**非时间盒的发布期**，只做测试和调试直到能上生产。这会**打破常规的 sprint 心跳**——再也不能说"每三周开一个新 sprint"；而且它并不能完全解决问题（发布期里仍会时不时来紧急 bug） |
| 第 2 版反驳（必背） | **如果你的 done 定义是"已上生产"，那你可以立刻开始下一个 sprint** —— 因为上个 sprint 的代码已经在生产里了（它在 sprint 期间就被持续发布了）。"A bit extreme, yes, but it can be done." |
| 第 2 版补充 | 即使做到持续发布，**仍然需要应对紧急 bug 的机制**；最好的办法是在 sprint 里**留一点 slack** |

##### 60.6.3 Approach 2："OK to start building new stuff, but prioritize getting the old stuff into production"（p137）

> [!note] 必背：这是作者当前的**首选方案**（"This is our preferred approach. Right now at least."）

机制（步骤化）：

1. sprint 结束 → **直接进入下一个 sprint**（不停下来）。
2. 但**预期**会在下一个 sprint 里花一部分时间修上个 sprint 的 bug。
3. 若下一个 sprint 因为修旧 bug 被严重破坏 → **复盘为什么、如何提升质量**。
4. 确保 **sprint 足够长**，能扛住相当数量的来自上个 sprint 的 bug 修复。

> [!tip] 长期演进（观察结果）
> 几个月下来：修上个 sprint bug 的时间**逐渐减少**；而且出 bug 时需要卷进来的人**更少**（不再每次都惊动整个团队）。

##### 60.6.4 如何用计划参数吸收 bug 修复时间（p138）

| 做法 | 说明 |
| --- | --- |
| 第 1 版：调低 focus factor | 在 sprint 计划会上把 focus factor 设得**足够低**，以留出预期用于修上个 sprint bug 的时间；时间久了团队对这块估算变得相当准。velocity 指标帮助很大 |
| 第 2 版：直接用 yesterday's weather | 只拉入**上个 sprint 完成的点数**，或**最近三个 sprint 完成点数的平均值** |

> [!note] 必背论证（yesterday's weather 为什么自动解决问题）
> 这样 sprint 就**自动内置了应对干扰和热修复的 slack**，你就**自动把工作量限制在了产能之内**，结果反而**更快**（作者：想被说服就读任何一本讲精益或排队理论的书 —— 让 sprint 超载是个坏主意）。

##### 60.6.5 Bad approach: "Focus on building new stuff"（p138）

> [!warning] 必背反模式
> 实际含义是"专注做新东西，**而不是**把旧东西推进生产"。作者坦承早期经常犯这个错，并称其为"**压力相关的疾病**"。
> 根源：很多经理并不真正理解——**当所有代码写完时，你通常离生产发布还很远**（至少对复杂系统是这样）。于是经理/PO 让团队继续加新东西，而那**背包里"差不多可以发布的旧代码"越来越重**，拖慢一切。

> [!tip] 必背数据（第 2 版，极强的论据）
> 解法简单到只有一句：**限制在制品（进行中的项目/特性）的数量**。
> 作者见过有的公司因此** literally 快了 7 倍** —— 交付的东西一样多，但快 7 倍，**既没有更努力也没有多招人**，而且因为**反馈回路更短**，质量还更好。"Crazy but true."
> 作者感慨："I'm consistently amazed by how many companies get stuck in this trap."

#### 60.7 Don't outrun the slowest link in your chain（p139）

> [!note] 核心考点：约束理论（TOC）在 Scrum 里的应用
> 假设**验收测试是最慢的一环**（测试人员太少，或代码质量太差导致验收期很长）：

| 角色 | 吞吐 |
| --- | --- |
| 验收测试团队 | 最多 **3 个特性/周**（作者声明不真用"特性/周"这个指标，仅为举例） |
| 开发团队 | **6 个新特性/周** |

> [!warning] 易错点（必背）
> 经理/PO（甚至团队自己）会很想按 **6 个/周** 排开发计划 —— **"Don't! Reality will catch up to you one way or another, and it will hurt."**
> 正确做法：**按 3 个/周 排新特性**，把剩下的时间用于**缓解测试瓶颈**。

缓解瓶颈的 6 种手段（原样保留，p139）：

| # | 手段 |
| --- | --- |
| 1 | 让几个开发者转做测试（"oh, they will love you for that..."） |
| 2 | **实现让测试更容易的工具和脚本** |
| 3 | **增加自动化测试代码** |
| 4 | 延长 sprint 长度，把验收测试纳入 sprint |
| 5 | 把某些 sprint 定义为"**test sprint**"，整个团队充当验收测试团队 |
| 6 | 招更多测试人员（哪怕意味着减少开发人员） |

> [!tip] 必背结论
> 除了第 6 条他们都试过。**最好的长期方案是第 2 和第 3 条**（更好的工具脚本 + 测试自动化）。
> 补充：**回顾会议是识别"最慢一环"的好场合**（呼应 PART TEN）。
> 第 2 版补充：如果验收测试被纳入 sprint 而不是单独做，这件事会**自动调节** —— 试试**把验收测试放进 done 的定义**，看长期会发生什么。

#### 60.8 Back to reality（p140）

> [!note] 作者的诚实收尾（必背，防止把本书当"最佳实践清单"）
> "Well, we don't." —— 他们**并没有**在所有 Scrum 团队里都配测试人员，也没有为每个产品配一支庞大的验收测试团队、每个 sprint 后发布等等。
> 他们**有时**做到了，并看到了正面效果，但**离可接受的质量保证流程还很远**，仍有很多要学。第 2 版补一句自嘲："Indeed, we did have a lot to learn. :o)"

---

## PART FIFTEEN – How we handle multiple Scrum teams（p141）

> [!abstract] 本部分主线
> 多个 Scrum 团队做**同一个产品**时，很多事情会难得多 —— 但作者强调这个问题是**普适的，跟 Scrum 本身没关系**："More developers = more complications."
> 两个关键问题：**拆几个团队？** / **人怎么分？** 外加：如何让团队彼此同步。

### 61. How we handle multiple Scrum teams（p141）

> [!info] 规模背景数据
> 他们实验过的最大规模：**约 40 人**做同一个产品。
> 第 2 版补充：作者此后大量做规模化，推荐《Lean from the Trenches》（风格与本书类似，讲一个 **60 人的政府项目**如何用 Scrum + Kanban + XP 组合来跑）：<https://pragprog.com/book/hklean/lean-from-the-trenches>

#### 61.1 How many teams to create?（p142）

先立靶子：既然多团队这么难，为什么不干脆把所有人放进一个团队？

> [!note] 必背：他们最大的**单** Scrum 团队 ≈ 11 人，"worked, but not too well"，具体症状（4 条）

| # | 症状 |
| --- | --- |
| 1 | 每日站会**容易拖过 15 分钟** |
| 2 | 团队成员不知道其他成员在干什么 → 出现混乱 |
| 3 | Scrum master 很难让所有人朝目标对齐 |
| 4 | 很难抽出时间处理所有被上报的障碍 |

拆成两个团队就一定更好吗？**Not necessarily.**

> [!note] 必背：拆队的三个前置条件（同时满足才建议拆）
> 1. 团队**有经验、对 Scrum 感到自在**；
> 2.  roadmap 有**合乎逻辑的方式**拆成两条清晰的 track；
> 3. 这两条 track **不会同时碰同一份源代码**。
> 否则，尽管大团队有缺点，**还是维持一个团队**。

> [!tip] 必背原则（一句话）
> "it is better to have **fewer teams that are too big** than to have **many small teams that keep interfering with each other**. Make small teams only when they don't need to interfere with each other!"
> （宁可有少数偏大的团队，也不要有许多互相干扰的小团队。）

##### 61.1.1 Virtual teams：判断拆队决策对错的观察法（p143）

> [!note] 核心考点：怎么知道大团队 vs 多团队 的取舍做对了没？
> 睁大眼睛观察，**"虚拟团队"**会自然浮现。

| 例子 | 观察结果 | 含义 |
| --- | --- | --- |
| 例 1：你选了**一个大团队** | 但看 sprint 中"谁跟谁说话"，发现团队**实际已经分裂成两个子团队** | —— |
| 例 2：你选了**三个小团队** | 但发现团队 1 和团队 2 一直在互相说话，团队 3 在**孤立工作** | —— |

判定规则（必背）：

- 虚拟团队看起来是**永久性**的 → **你的团队划分策略是错的**（Yes）。
- 虚拟团队看起来是**临时性**的 → **划分没错**（No）。

再看例 1（单大团队）：若两个虚拟子团队**偶尔变动**（人在子团队间流动）→ 保留为单个 Scrum 团队是对的；若两个虚拟子团队**整个 sprint 都固定不变** → 下个 sprint 应该拆成两个真团队。

再看例 2（三个小团队）：若团队 1 和 2 全程互相说话、团队 3 孤立 → 下个 sprint 把 1 和 2 **合并**；若前半个 sprint 是 1 和 2 聊、后半个 sprint 变成 1 和 3 聊 → 考虑**三队合一**，或者**就保持三队不动**，把这个问题拿到 sprint 回顾会上让团队自己决定。

> [!tip] 作者给的心法（必背）
> "Team division is one of the really hard parts of Scrum. **Don't think too deeply or optimize too hard.**" —— 去实验、持续观察虚拟团队、并确保在回顾会上**花大量时间**讨论这类问题。迟早会找到适合你具体情境的解法。**重要的是团队感到舒服、不会经常互相绊倒。**

> [!info] 第 2 版补充：进阶技巧 "super-team" / "dynamic sub-teams"
> 让团队**按需动态重组**。适用条件：**12–16 人**、坐得近、彼此熟悉、做同一个产品。
> 做法：**一个共享的 product backlog** → 人们围绕单个 story 自发形成小簇（"Pat、Tom 和我现在做 story X"）→ story 做完后**动态重新集结**。需要一些引导才能落地。
> 适用情境（必背）：当你**既不想要一个大团队、又找不到一致的方式**把它们拆成小团队时，这招最合适。

#### 61.2 Optimal team size（最佳团队规模，p144）

| 来源 | 建议规模 |
| --- | --- |
| 大多数书 | **5–9 人** |
| 作者自己的观察 | **3–8 人**（"In fact, I believe it is worth taking some pains to achieve teams of that size."——值得为此付出一些代价） |

> [!note] 必背：三个情境推演（p145）

| 情境 | 建议 |
| --- | --- |
| 一个 10 人的单 Scrum 团队 | 考虑把**最弱的两名成员请出团队**（第 1 版原文，第 2 版作者自嘲 "LOL. How the heck did I get away with that?"） |
| 两个产品、各一个 3 人团队，都太慢 | 合并成一个 **6 人团队**同时负责两个产品；此时**让两个 PO 中的一个离开**（或转为顾问角色） |
| 一个 12 人单团队，因为代码库太烂没法拆 | **下大力气修代码库**（而不是做新特性），一直修到能拆队为止 —— 这项投资很可能回本很快 |

> [!warning] 易错点：为什么"有人休假时大团队反而更快"
> 通常**不是**因为缺席的人是弱成员，而是因为**团队规模变得更可控，沟通与混乱的开销降低了**。

> [!note] 第 2 版重点强调（与康威定律呼应，必背）
> "If you struggle with finding the right team structure, **the real culprit is often the system architecture**."
> **好的架构**让团队能快速、独立地前进；**坏的架构**让团队互相绊倒、被依赖拖住。所以你要**持续地质疑并演进架构和团队结构这两样东西**。

#### 61.3 Synchronized sprints – or not?（p145）

> [!note] 他们走过的弯路（必背）
> **最初方案：sprint 交错（overlapping）**。听起来很美：任何时刻都有一个 sprint 快结束、另一个快开始；PO 的工作量在时间上均匀分布；发布持续流出；每周都有 demo。"Hallelujah."

转折点：作者考 Scrum 认证时有机会跟 **Ken Schwaber** 聊，后者指出这是个**坏主意**，**同步 sprint 好得多**。（作者坦承不记得他的具体理由，但讨论后自己被说服了。）从此一直用同步方案，**从未后悔**。

> [!tip] 必背：同步 sprint 的三条优势

| # | 优势 |
| --- | --- |
| 1 | **有了一个天然的重组团队的时点 —— sprint 之间**。交错的 sprint 下，你没法在不打断至少一个团队的情况下重组团队 |
| 2 | 所有团队可以在一个 sprint 里**朝同一个目标努力，并一起开 sprint 计划会** → 团队间协作更好 |
| 3 | **更少的管理开销**：更少的 sprint 计划会、sprint demo、发布 |

> [!info] 第 2 版补充：Spotify 的反例（必背，说明这是 contextual）
> Spotify 曾经用同步 sprint，后来改为**每个团队按自己的节奏、自选 sprint 长度**（有些团队干脆用看板而不是 sprint）。当团队间依赖很多时，他们做**每日 scrum-of-scrums 式同步会** + **每周一次集成产品的 demo**，与各团队自己的节奏无关。
> 作者结论："**Can't say which pattern is best, though – it's contextual.**"

#### 61.4 Why we introduced a "team lead" role（p147）

> [!note] 问题场景（必背：先说清楚它在解决什么）
> 一个产品、三个团队：1 个 PO（图中红色 P）+ 3 个 Scrum master（黑色 S）+ 队员。由此产生的敏感问题：
> - **谁决定谁在哪个团队？** PO？三个 SM 一起？还是每人自选？（那如果所有人都想进团队 1 怎么办？）
> - 后来发现这个代码库根本撑不住 3 个团队并行，要改成 **2 个 9 人团队**（而不是 3 个 6 人团队）→ 那就只需要 **2 个 SM** → **现在三个 SM 里谁被摘掉头衔？**

> [!warning] 为什么不该让 PO 来做这件事
> 很容易想让 PO 来做人员分配与再分配，但那**不是 PO 的活**。PO 是**领域专家**，负责告诉大家该往哪个方向跑，不该陷入细枝末节。（第 1 版还用了"chicken and pig"隐喻说 PO 是 chicken；第 2 版作者明确表示**讨厌这个愚蠢的隐喻**，认为把 PO 当成某种不投入的外部人"very offensive"。但结论不变：**PO 不该主导团队结构，因为 PO 这份工作本身已经够难了**。）

> [!note] 解法："team lead" 角色（必背定义）
> 对应别处的叫法：**scrum-of-scrums master / the boss / main Scrum master**。
> - 他**不必领导任何单一团队**；
> - 他负责**跨团队问题**：谁当各团队的 Scrum master、人怎么分队等。
> 命名自嘲："team lead" 是他们能想到的**最不糟糕**的名字。

> [!tip] 第 2 版补充（现实情况）
> 在作者见过的大多数其他公司里，**团队结构由职能经理（line manager）负责**，不需要 team lead 这个角色（何况这名字容易让人误以为只有一个团队）。但**最好的经理会想办法帮助团队自组织出合适的结构，而不是自上而下指派结构**。

#### 61.5 How we allocate people to teams（p148）

两种通用策略：

| 策略 | 说明 |
| --- | --- |
| 1. 指定一个人来分配 | 例如上面说的 team lead、PO，或**参与度足够高、能做出好决策**的职能经理 |
| 2. 让团队自己想办法分配 | —— |

> [!note] 必背结论
> 他们三种都试过（策略 1、策略 2、**以及两者的组合**）——"Three? Yeah." —— **组合方式效果最好**。第 2 版："after many more years of experimenting with this, I can only agree."

组合方式的具体流程（步骤化，p149）：

1. **sprint 计划会之前**：team lead 召集 **team-allocation meeting**，参加者 = PO + 所有 Scrum master。
2. 会上聊**上个 sprint**，决定是否需要重组团队（合并两个队？把一些人从一个队挪到另一个队？）。
3. 定下方案，**写成一份"提议的团队分配"**，带到 sprint 计划会。
4. **sprint 计划会第一件事**：过一遍 product backlog 的最高优先级条目。
5. Team lead 宣布提议（原文话术）："Hi, everyone. We suggest the following team allocation for next sprint. As you see, this would mean a **reduction from four to three teams**. We have listed members for each team. Please group up and grab yourself a wall section."
6. （人们走动分组，形成几组人，各站在一块空墙面前）
7. Team lead 补一句关键话（**必背**）："**Now, this team division is preliminary!** It is just a starting point, to save time. As the sprint planning meeting progresses, you are **free to wander off to another team** instead, split your team into two, combine with another team, or whatever. Use common sense based on the product owner's priorities."

> [!tip] 模式总结（必背）
> **先有一定程度的集中控制，随后有一定程度的分散优化。**（"A certain level of centralized control initially, followed by a certain level of decentralized optimization afterwards."）

> [!info] 第 2 版修正与补充
> - 与 sprint 计划会合在一起做**只是方式之一，而且不总是最好的**。作者现在**通常把重组工作坊与 sprint 计划会分开办**，好让计划会更聚焦（计划时团队结构和 backlog 都已稳定）。
> - **但**大型项目里，**在同一个大房间里同时开所有团队的 sprint 计划会**很有用：有时一个棘手的依赖，只要某个人**临时或长期换个团队**就解决了。

#### 61.6 Specialized teams – or not?（p150）

设定：技术栈由**三个主要组件**构成（例如 client / server / DB）；有 15 人做这个产品，不想作为一个单 Scrum 团队跑。

##### 61.6.1 Approach 1: Component-specialized teams（按组件专业化，p150）

| 项 | 内容 |
| --- | --- |
| 做法 | 建 client team、server team、DB team |
| 评价 | **这是他们的起点，"Doesn't work too well"** —— 至少在**大多数 story 都横跨多个组件**时不行 |
| 反例（必背） | story "Notice-board where users can post messages to each other" 需要：改 client 的 UI + 加 server 的逻辑 + 加 DB 的表 → **三个团队必须协作才能做完这一个 story**。"Not too good." |
| 作者点评 | "A surprisingly common problem in many companies!" |

##### 61.6.2 Approach 2: Cross-component teams（跨组件团队，p152）

| 项 | 内容 |
| --- | --- |
| 做法 | 团队**不绑定任何特定组件** |
| 适用条件 | 如果很多 story 都横跨多个组件，这种划分**效果更好** |
| 好处（必背） | 每个团队都能**端到端实现一个完整的 story**（含 client 部分、server 部分、DB 部分）→ 团队之间能**更独立**地工作 → "a Good Thing" |
| 实证 | 他们推行 Scrum 时做的**第一批事情之一**就是打散组件团队、建立跨组件团队 → **"we can't complete this item because we are waiting for the server guys to do their part" 这类情况明显减少** |

> [!note] 第 2 版升级表述（必背）
> 从组件团队改组为**特性团队（feature teams）**可能相当有破坏性，但**收益巨大**——"Same story with almost every company I've worked with."
> 但他们**有时**也会在有强烈需要时临时组建组件专业化团队。

> [!tip] 必背：判断该不该用组件团队的"测试问题"
> 问团队："**谁是我们的客户？我们能在不阻塞于其他团队的前提下满足他们的需求吗？**"
> 大多数情况下：**特性团队能通过，组件团队通不过**。
> 最常见的**例外**：**内部-facing 团队**，例如工具团队、平台团队（如 server-infrastructure 团队）——它们应该**非常字面意义上地把特性团队当作自己的客户**。大公司通常最终形成**对外的特性团队 + 对内的组件团队**的混合。
> 收尾句："There's no silver bullet though, so just keep experimenting!"

#### 61.7 Rearrange teams between sprints – or not?（p153）

> [!note] 观察（必背金句）
> 每个 sprint 通常都很不一样（取决于当时哪些类型的 story 优先级最高），因此**最优团队配置每个 sprint 都可能不同**。
> 作者自述：几乎每个 sprint 他们都会说"这个 sprint 不太正常，因为（bla bla bla）……"，后来干脆**放弃了"正常的 sprint"这个概念** —— "**There are no normal sprints.** Just like there are no normal families or normal people."

> [!warning] 易错点：重组的代价是 "team gel"（团队默契）
> Scrum 的一个关键方面是 **team gel**：一个团队一起工作**多个 sprint** 之后通常会变得非常紧密，学会达成**群体心流（group flow）**，达到惊人的生产率水平 —— 但**这需要几个 sprint 才能达到**。如果你老换团队，**永远无法形成真正强的 team gel**。

> [!tip] 决策规则（必背）
> 想重组团队时，先问：**这是长期变化还是短期变化？**
> - **短期变化** → **考虑跳过它**；
> - **长期变化** → **放手去做**。

> [!note] 例外（必背）
> **第一次**带着一个大团队开始做 Scrum 时，值得**多实验几种团队细分方式**，直到找到大家都舒服的方案。要确保每个人都明白：**前几次搞砸完全没关系，只要你在持续改进**。

> [!note] 必背经验法则（Rule of thumb，p154）
> 几个 sprint 之后，团队结构应当**相当稳定**：对任一团队而言，其成员**至少保持一个季度不变**（不增不减）。变动比这更频繁，他们大概永远达不到 Scrum 所追求的那种**超高产出状态**。
> **但是**：**来自内部的变动**（由团队成员自己发起）通常比**自上而下强加的变动**破坏性小。
> → 给经理的建议（必背）：**努力克制插手的诱惑**。让人们专注、鼓励团队稳定，但也**允许人们在觉得有需要时换团队**。"You will probably be amazed by the results!"

#### 61.8 Part-time team members（兼职团队成员，p154）

> [!note] 立场（必背）
> "having part-time members of a Scrum team is generally not a good idea" —— 第 2 版补一句："…as in, **it usually totally sucks!**"

引入兼职成员前的**必问清单**（步骤化，p154）：

| # | 问题 |
| --- | --- |
| 1 | 你**真的需要** Joe 在团队里吗？ |
| 2 | 你确定**拿不到 Joe 的全职**吗？ |
| 3 | 他还有哪些其他承诺？ |
| 4 | 能不能由别人接管 Joe 的其他承诺，让 Joe 对那件事转为**更被动的支持角色**？ |
| 5 | Joe 能不能**从下个 sprint 起全职加入**，同时在此期间把其他职责移交出去？ |

> [!tip] 唯一可接受的正当理由（原文实例）
> "You desperately need Joe because **he is the only DBA in the building**, but the other teams need him just as badly so he will never be allocated full time to your team, and the company can't hire more DBAs." —— **这正是他们真实遇到的情况**。
> 但作者强调：**每次都要真的做一遍这个评估**。
> 偏好（必背）："In general I'd rather have **a team of three full-timers** than **eight part-timers**."

> [!note] home team 机制（p154）
> 如果一个人要把时间分给多个团队（如上面的 DBA），**仍然应该把他主要指派给某一个团队**：找出最可能需要他的那个团队，作为他的 **home team**。没别人把他拉走时，他参加这个团队的每日站会、sprint 计划会、回顾会等。

> [!warning] 必背：全职/兼职的量化定义（Rule of thumb）

| 投入本团队的比例 | 定性 |
| --- | --- |
| **≥ 90%** | **Full time** |
| **50–90%** | **Part time**（"这是我的 home team，但我还有别的承诺"） |
| **< 50%** | **不算团队成员**（"我可以时不时支持你们，但我不是你们团队的人，你们不能总指望我"） |

补充规则（必背）：

- 团队里**只有一个兼职者**、其余全职 → **不用担心**。
- 有**多于一个兼职者** → 应考虑重组，或**减少在制品总量**，让部分兼职者变成全职。
- 收尾金句："**Multitasking is a beast that kills productivity, motivation, and quality**, so keep it at an absolute minimum!"

#### 61.9 How we do scrum-of-scrums（p154）

> [!note] 定义
> Scrum-of-scrums 基本上就是一个**所有 Scrum master 聚在一起开会**的定期会议。

> [!info] 他们的规模背景（理解两级 SoS 的来源）
> 一度有 **4 个产品**：其中 3 个产品各只有 1 个 Scrum 团队，最后一个产品有 **25 人**、分成若干 Scrum 团队 → 于是有**两级 scrum-of-scrums**：
> - **产品级 SoS**（Product D 内所有团队）
> - **公司级 SoS**（所有产品）

##### 61.9.1 Product-level scrum-of-scrums（p156）

| 项 | 内容 |
| --- | --- |
| 频率 | **每周一次**，有时更频繁 |
| 时长 | 分配 **30 分钟**，但经常超时（备选是每天开，但他们没试过） |
| 议题 | 集成问题、团队平衡问题、为下个 sprint 计划会做准备等 |

议程（原样保留）：

1. **轮一圈**：每个人描述自己的团队上周完成了什么、本周计划完成什么、有什么障碍（impediments）。
2. **任何其他需要提出的跨团队问题**，例如集成问题。

> [!tip] 作者的态度（必背）
> "The agenda for scrum-of-scrums is **not really important** to me; the important thing is that **you have regular scrum-of-scrums meetings**."

> [!info] 第 2 版：Spotify 的做法（"daily sync"，必背）
> - 形式：涉及同一件事的团队之间的**每日同步**，短会，**通常最多 15 分钟**。
> - 议程聚焦**依赖**，**而不是状态汇报**。
> - 每个团队出一个人，讲：需要其他团队提供什么、是否被阻塞、等等。
> - 有时用一个**简单的便利贴板**跟踪未解决的跨团队依赖。
> - 会议变成了一个**小型"集市"（marketplace）**，用来识别哪里需要同步；**真正的同步在会后进行** —— 会议只是帮大家搞清楚"谁需要跟谁谈"来解决当前的依赖问题。

##### 61.9.2 Corporate-level scrum-of-scrums（p156）

> [!note] 他们的演变（必背）
> 这个会他们叫 **"the pulse"**，试过各种形式和参与者；**后来整个概念被废除**，替换成一个**每周 all-hands**（所有参与开发的人），**15 分钟**。

all-hands pulse 的会议格式（原样保留，p157）：

1. **开发负责人（chief of development）的新闻与更新**（例如 upcoming events 的信息）。
2. **Round robin**：每个产品组出一人汇报上周完成什么、本周计划做什么、有什么问题；其他一些人（CM lead、QA lead 等）也汇报。
3. **其他任何人**可以自由补充信息或提问。

> [!tip] 15 分钟为什么能成立
> 定位（必背）："This is a forum for **brief information, not discussion or reflection**." 守住这条，15 分钟通常够；有时会超，**但极少超过 30 分钟**。如果出现有意思的讨论 → **主持人暂停它**，邀请感兴趣的人会后留下来继续。

> [!note] 为什么从公司级 SoS 改成 all-hands（必背理由）
> 他们发现公司级 SoS **mostly about reporting**，那个组里**很少有真正的讨论**；而且组外很多人也渴望这类信息 —— 基本上**团队想知道别的团队在干什么**。既然反正要开会互相通报，干脆**让所有人都能参加**。

> [!warning] 作者吐槽（考点：反"僵尸 Scrum"）
> "As you see, the setup of scrum-of-scrums is **very contextual**. There's definitely no one-size-fits-all."
> 他有时震惊于某些公司能每周（甚至每天！）开同一个**无聊到让人麻木、毫无成效**的会：眼神呆滞盯着地板、像念稿一样嘟囔状态更新。
> "**Don't be a Scrum zombie! Change something! Experiment!**" —— 不断互相追问：这个会真的在增加价值吗？能不能更有价值？要改什么才能更有价值？"**Life is too short for boring meetings.**"

#### 61.10 Interleaving the daily scrums（p157）

> [!note] 问题
> 如果一个产品下有多个 Scrum 团队，**都在同一时间开每日站会**，那你就有麻烦了：PO（以及作者这样的好事者）**一天只能参加一个团队的站会**。
> 解法：**要求团队避免把每日站会安排在同时段**。

示例排程背景：那时他们各团队在**独立房间**（而不是团队区）开站会；会议通常 15 分钟，但**每个团队在房间里分到 30 分钟的时段**，以防略微超时。

> [!tip] 两条好处（必背）

| # | 好处 |
| --- | --- |
| 1 | PO 和作者这样的人可以**在一个上午跑完所有团队的站会** —— "There's no better way to get an accurate picture of how the sprint is coming along, and what the key threats are." |
| 2 | **团队之间可以互相旁听站会**。不常发生，但偶尔两个团队在做相似领域，会有几个成员串门听会以保持同步 |

> [!warning] 第 2 版修正（必背，防止误用）
> 下侧面：团队**少了自由度**，不能随意选站会时间（但他们没觉得这是问题）。
> 但作者现在对此有点介意：**每日站会的首要目的是团队成员之间互相同步**，他们应该**挑一个对自己合适的时间**；让好事者（如作者）保持知情是**次要的**。
> 结论："So yes, it's nice to have non-overlapping daily scrums. **But don't impose that on the teams.**"

#### 61.11 Firefighting teams（救火团队，p158）

> [!note] 问题场景（必背：恶性循环）
> 一个大产品**无法采用 Scrum**，因为他们花太多时间**救火**（panic-fixing 一个过早发布的系统的 bug）。
> 恶性循环：**忙着救火 → 没时间主动防火**（改进设计、自动化测试、建监控工具、告警工具等）→ 更多火。

> [!tip] 解法：拆成两支队伍（p158–159）

| 队伍 | 职责 |
| --- | --- |
| **Scrum 团队** | 在 PO 的许可下，努力**稳定系统**，实质上是**防火** |
| **Firefighting 团队**（他们实际称之为 "support"） | ① **救火**；② **保护 Scrum 团队免受各种干扰** —— 包括挡掉那些不知从哪冒出来的临时特性请求 |

##### 61.11.1 三个关键设计细节（必背）

| 细节 | 做法与理由 |
| --- | --- |
| **座位安排** | 救火团队**坐在离门最近**的地方，Scrum 团队**坐在房间后排** → 救火团队能**物理上**保护 Scrum 团队免受干扰（热切的销售人员、愤怒的客户） |
| **人员配置** | **两个团队都放资深开发者**，避免一方过度依赖另一方的核心能力 |
| **本质** | 这是为了解决一个 **"Scrum bootstrapping problem"**：如果团队连一天以上的工作计划都做不了，怎么开始做 Scrum？策略就是**把这一组人拆开** |

> [!note] 效果（必背）
> 效果不错：Scrum 团队有了主动工作的空间，终于能把系统稳定下来；与此同时救火团队**完全放弃了提前规划的想法**，纯被动工作，来一个紧急问题就修一个。
> 几个月后系统足够稳定 → **撤销救火团队**，改建更多 Scrum 团队；"The firefighters were quite happy to park their battered helmets and join Scrum teams instead."

> [!warning] 第 2 版两点修正（必背）
> 1. "I definitely would have used **kanban** for the firefighting team, if I had known about it at the time."（救火团队用**看板**更合适）
> 2. "**This is a great pattern, but only as a temporary crisis-management strategy.**" 正常情况下你**不需要**独立的救火团队 —— **如果你把其他团队与火隔离，他们就学不会防火**！
>    推荐做法：让**每个团队自己想办法**处理偶尔进来的 bug 和火情，大多数团队最终会在团队内部搞一个**轮值的 firefighter 角色**。"Simple and effective. **And it gives them a clear incentive to write code that doesn't catch fire!**"

#### 61.12 Splitting the product backlog – or not?（p160）

> [!note] 问题
> 一个产品、两个 Scrum 团队 → 该有几个 product backlog？几个 PO？他们评估过**三种模型**；这个选择对 sprint 计划会怎么开**影响很大**。

##### 61.12.1 Strategy 1: One product owner, one backlog（p160）

> [!tip] 这是他们的**首选模型**，作者称之为 **"There Can Only Be One" model**。
> 好处：你可以让团队**根据 PO 当前的最高优先级**自行组队；PO 可以只关注"我需要什么"，**把工作怎么分留给团队决定**。

具体的 sprint 计划会流程（步骤化，必背，p161）：

1. sprint 计划会在**外部会议中心**举行。
2. 会前，PO **指定一面墙为 product-backlog 墙**，把 story（索引卡）按**相对优先级**顺序贴上去，一直贴满那面墙（通常远超一个 sprint 所需的条目数）。
3. 每个 Scrum 团队**选一块空墙面**作为自己的**团队墙**，贴上队名。
4. 每个团队**从 product backlog 墙上最高优先级开始**取 story，把索引卡**拉到自己的团队墙上**（图中用黄色箭头表示卡片从 backlog 墙流向团队墙的流动）。
5. 会议进行中，PO 和团队就这些索引卡**讨价还价（haggle）**：在团队之间挪动卡片、上下移动改优先级、**拆成更小的条目**等等。
6. 大约一小时后，每个团队的墙上都有了一个 **sprint backlog 的第一版候选**。之后各团队**独立工作**，做时间估算和任务拆分。

> [!note] 作者评价（必背）
> "It's messy and chaotic and exhausting, but also effective and fun and social." 时间到时，所有团队通常都已获得足够信息来开始他们的 sprint。

> [!info] 第 2 版补充（规模化背景）
> 这个模式越来越常见，甚至被内建进一些较新的敏捷框架，如 **SAFe（Scaled Agile Framework）**。
> 作者最近在 **LEGO** 做过一次 **130+ 人、为期两天**的计划活动。
> 有时这个计划技术只作为**半年左右的临时措施**使用，直到找到能让各团队更独立地开 sprint 计划会的**团队结构和架构**。

> [!info] 建议复习原书图表：第 148 页 - 团队墙与 product backlog 墙之间的索引卡流动图
> **核心结论**：多团队共享**一个** backlog 时，计划会的物理形态就是"**一面 backlog 墙 + 每队一面团队墙**"，团队按优先级**拉卡片**，PO 与团队在会上实时讨价还价、拆分、重排优先级。这是"一个 PO + 一个 backlog"模型能跑起来的关键机制。

##### 61.12.2 Strategy 2: One product owner, multiple backlogs（p163）

| 项 | 内容 |
| --- | --- |
| 做法 | PO 维护**多个 product backlog**，每个团队一个 |
| 实践状态 | **他们没有真正试过**，但差点就用了 —— 这是策略 1 失败时的**后备方案** |
| 弱点（必背） | PO 要**把 story 分配给团队**，而这件事**团队自己做大概更好**；典型后果是 **PO 成为瓶颈** |

##### 61.12.3 Strategy 3: Multiple product owners, one backlog per owner（p164）

| 项 | 内容 |
| --- | --- |
| 做法 | 类似策略 2（每队一个 backlog），但**每个团队还有一个自己的 PO** |
| 实践状态 | "We haven't done this, and **we probably never will**." |
| 风险（必背） | 如果两个 product backlog **涉及同一个代码库**，两个 PO 之间**很可能会产生严重的利益冲突** |

> [!note] 第 2 版补充：策略 3 何时是合理的
> 如果两个 backlog 涉及**各自独立的代码库**，那实质上等同于**把整个产品拆成若干子产品、各自独立运作** —— 于是又回到了"**一个产品一个团队**"的简单情形。

> [!info] Spotify 用的就是策略 3（第 2 版实证）
> **70+ 个团队，每个团队有自己的 PO 和 product backlog**。也有些地方混用了策略 1（一个 backlog 由多个团队共享），但大部分是"一队一 PO 一 backlog"。
> - **好处**：几乎不需要开大型计划会。
> - **坏处**：必须**投入大量精力去解耦架构**，才能做到这一点。
> 作者自嘲："Like with everything, there are always advantages and disadvantages. So just keep… uh…（本来想说 keep experimenting，但已经说太多次了）"

#### 61.13 Code branching（代码分支，p165）

> [!note] 定位
> 多个团队工作在同一个代码库上，**不可避免地**要处理 SCM 系统里的分支。作者声明这方面他没有新颖或革命性的东西可加（相关书籍文章很多），只总结他们团队迄今**最重要的几条经验教训**：

| # | 教训（必背） |
| --- | --- |
| 1 | **严格要求 mainline（trunk）保持一致状态**。至少要做到：**一切都能编译、所有单元测试都通过**；**任何时刻都能创建一个可工作的发布**。最好是持续构建系统**每晚构建并自动部署到测试环境** |
| 2 | **给每次发布打 tag**。无论发布到验收测试还是生产，都要确保 mainline 上有一个版本 tag 标明**究竟发布了什么** —— 这样未来任何时候都能回到那个点**创建维护分支** |
| 3 | **只在必要时才建新分支**。经验法则：只有当"**不使用已有代码线就无法不破坏该代码线的策略**"时，才开出新代码线。**有疑问时就不要建分支**。为什么？**每条活跃分支都要付出管理和复杂性的代价** |
| 4 | **用分支 primarily 来隔离不同的生命周期**。你可以选择让每个 Scrum 团队在自己的代码线上编码，也可以不；但**如果你把短期修复和长期改动混在同一条代码线上，你会发现短期修复极难发布** |
| 5 | **经常同步**。在分支上工作时，**只要有了能构建的东西就往 mainline 同步**；**每天上班时先从 mainline 同步到你的分支**，让你的分支跟上其他团队的改动。如果这带来了 merge-hell，**接受这个事实 —— 拖着不同步只会更糟** |

> [!tip] 第 2 版更新（必背）
> 这些建议**依然强力成立**，唯一例外是"经常打 tag"—— 现在的系统基本自动帮你做了。
> 有了现代版本控制系统（如 **GIT**），**没有任何借口**不做到：经常提交、保持 trunk 干净、经常发布、让分支**短命**。
> 相关文章："Version Control for Multiple Agile Teams"：<http://www.infoq.com/articles/agile-version-control>
> 作者的吐槽：像 GIT 这样的系统被宣传为"**去中心化**"版本控制系统，有点好笑 —— 因为**几乎每个项目里仍然有一个中央 repo 和 master 分支**，所有人往那儿推、从那儿发布。"Same but different. :o)"

#### 61.14 Multi-team retrospectives（多团队回顾，p166）

> [!note] 问题
> 多个团队做同一个产品时，sprint 回顾怎么开？

##### 61.14.1 第 1 版做法（p166）

步骤化：

1. **sprint demo 之后立刻**（鼓掌和寒暄之后），**每个团队各自**去一个自己的房间，或去办公室外某个舒服的地方，按 pg. 67 描述的方式做自己的回顾。
2. 在 **sprint 计划会**上（因为同一产品内 sprint 同步，所以所有团队都参加），**第一件事**是让每个团队的一名发言人站起来**总结本队回顾的关键点**（**每队约 5 分钟**）。
3. 然后**开放讨论约 10–20 分钟**。
4. 然后**休息**。
5. 然后才开始真正的 sprint 计划。

> [!warning] 这个做法的最大缺点（作者自己指出）
> **回顾部分之后、计划部分之前没有 slack time**（参见 pg. 73 "Slack time between sprints"，本笔记第 53 节）。第 2 版补："Exactly! **And that's a pretty big disadvantage!**"

##### 61.14.2 第 2 版首选做法（p166–167）

> [!tip] 现在作者的做法（多团队 + 有依赖的场景，必背）
> 把**回顾总结作为回顾本身的一部分**来做：

1. 每个团队**分头去做自己的回顾**；
2. **大约一小时后**，所有人**重新聚到一个大房间**；
3. 每个团队总结本队回顾的**关键产出**，并**列出本队最重要的未解决障碍**；
4. 听完各队后，通常会变得很清楚：**障碍 X 是我们最大的跨团队障碍**（例如"各团队 done 的定义不一致"或"trunk 老是坏"）；
5. 这正是一个**围绕它开一个小型工作坊**的绝佳机会，或者**找几个志愿者**（例如每队出一人 + 经理）去把方案想出来。

> [!note] 排期建议
> 有时他们**几个小时内**就能想出方案，所以**把 sprint 计划会安排在第二天**会很有用。
> **单团队产品**：sprint 计划会上**不做任何回顾总结** —— 没必要，因为所有人当时都在回顾会现场。

##### 61.14.3 规模化的收尾原则（p167，必背）

> "**Context is king**… But with scaling that's particularly true! There really isn't a one-size-fits-all – just about any approach can be highly successful or a total failure depending on the context."

作者找到的几个**强共性分母**（规模化下依然成立）：

| 共性 |
| --- |
| 在**跨职能团队**里工作 |
| **可视化**一切 |
| **经常交付** |
| 让**真实用户**参与 |
| **自动化**测试与发布流程 |
| **大量实验** |

作者点评："The basic agile principles, really."

---

## PART SIXTEEN – How we handle geographically distributed teams（p169）

> [!abstract] 本部分主线
> Scrum 和 XP 的很多"魔法"建立在**同地、紧密协作、结对、每天面对面**之上。分布式的应对之道只有一句：**用一切能想到的手段，最大化物理分离的团队成员之间的"沟通带宽"**（不只是 Mbps）。

### 62. How we handle geographically distributed teams（p169）

现状：他们有一些地理上分离的团队，也有时不时在家的成员。

> [!note] 核心考点：沟通带宽的 6 个维度（必背，"wider sense"）
> 作者强调他说的 bandwidth 是**广义**的（不只是兆比特每秒，虽然那当然也重要）：

| # | 能力 |
| --- | --- |
| 1 | 能**一起结对编程** |
| 2 | 能在**每日站会上面对面** |
| 3 | 能在**任何时间**面对面讨论 |
| 4 | 能**物理见面并社交** |
| 5 | 能和**整个团队**开**自发的**会议 |
| 6 | 能看到**同一份视图**：sprint backlog、sprint 燃尽图、product backlog 以及其他信息辐射器 |

##### 62.0.1 已实施（或正在实施）的具体手段（p170，必背）

| 手段 | 说明 |
| --- | --- |
| **每个工位配摄像头和耳麦** | —— |
| **支持远程的会议室** | 配摄像头、会议麦克风、**永远在线随时可用**的电脑、桌面共享软件等 |
| **"Remote windows"（远程窗）** | 每个地点放**大屏幕**，永久显示其他地点的画面，像两个部门之间的**一扇虚拟窗**。你可以站在那儿挥手；能看到谁在座位上、谁在跟谁说话。目的是营造"**Hey, we're in this together**"的感觉 |
| **交流计划（exchange programs）** | 各地的人**定期**互相出差拜访 |

> [!note] 效果与态度
> 用上这些（以及更多）技术，他们正在**缓慢但确实**地摸清怎么做跨地域的 sprint 计划会、demo、回顾、每日站会。

> [!tip] 第 2 版立场（必背结论）
> - 分布式团队**无处不在**（作者玩了个 pun："everywhere"）。大多数**开源项目**就是完全分布式的团队建的 → **毫无疑问能做得到**。
> - 但**没有什么能比得上一个小的、跨职能的、坐在同一个房间里、100% 聚焦于单一共同目标的团队的生产率**。
> - **第一优先级**永远是：**先努力创造那样的环境，或尽量接近它**。如果实在避免不了异地，上面那些工具和技术是**很好的减损手段**。
> - "So **don't be stingy, get the best tools money can buy!** You'll never be as productive as a collocated team, but **you might get close**."
> - 收尾（呼应经验主义）：一切照旧是 **inspect → adapt → inspect → adapt → …** 的循环。

#### 62.1 Offshoring（离岸外包，p171）

> [!note] 两种策略（必背）
> | 策略 | 说明 |
> | --- | --- |
> | ① **separated teams**（团队分离） | 各地各自成为完整团队 |
> | ② **separated team members**（成员分离） | 一个团队的人分散在两地 |

策略 ① 很有吸引力，**但他们从策略 ② 起步**，有四条理由（必背）：

| # | 理由 |
| --- | --- |
| 1 | 希望**团队成员彼此熟悉起来** |
| 2 | 希望两地之间有**极好的沟通基础设施**，并**给团队强烈的动机去把它建起来** |
| 3 | 一开始**离岸团队太小**，不足以自己组成一个有效的 Scrum 团队 |
| 4 | 在建立独立的离岸团队之前，希望有一段**高强度的知识共享期** |

长期看，他们很可能会转向"团队分离"策略。

> [!tip] 第 2 版补充（必背论证）
> 这是个不错的总体策略。**长期来说你真的想要同地团队**，因为分布式团队**达不到同样的 "teaminess"**。即使一开始是分布式团队，也要**持续寻找办法在每个地点建立起各自独立、清晰的团队**。
> - 你仍需处理两个团队之间的依赖和沟通问题，但**那个问题更容易处理**。
> - 除了日常沟通的改善，**一大收获是士气/动力**："**Having your teammates in the same room is fun!** And motivated people build better stuff, faster."

#### 62.2 Team members working from home（在家办公，p172）

> [!note] 矛盾点（必背）
> 在家办公有时**真的很好** —— "Sometimes you can get more programming done in one day at home than a whole week at work. **At least, if you don't have kids.** :o)"
> 但 **Scrum 的一个基本原理是整个团队应该物理同地**。怎么办？

> [!tip] 他们的处理方式
> - **把"何时、多频繁可以在家办公"交给团队自己决定**。有些人因为通勤时间长而定期在家办公。
> - 但他们**鼓励团队"大部分"时间物理同地**。
> - 在家办公时，用 **Skype 语音**（有时视频）参加每日站会，**整天挂着即时通讯**。"Not as good as being in the same room, but good enough."
> - 工具推荐（第 1 版）：**Double Robotics**（<http://doublerobotics.com>）—— 基本就是"棍子上的 iPad + 轮子"，像打 Skype 电话但**你能开着到处跑**。作者用得越来越多，"it really feels like teleporting to another location!"

##### 62.2.1 Focus day 实验（p173）

> [!note] 做法
> 曾试过把**周三**定为 **focus day**：含义是"如果你想在家办公，没问题，但**放在周三**，并且**跟团队说一声**"。
> 试的那个团队效果不错：**多数人周三待在家，做了很多事，同时协作也还行**；因为只有一天，成员之间**不会太脱节**。
> 但不知为何，这个做法**没在其他团队推广开**。
> 总体结论：**在家办公对他们来说基本不是问题**。

> [!note] 背后的原则（必背）
> Scrum 的一个关键思想是**自组织团队**，其重要性**再怎么强调都不过分**。团队应被赋予**尽可能多的责任**，包括**工作时间**和**在家办公政策**这类事情。
> "**Self-organization is the key to creativity, motivation, innovation, and many other Good Things!**"
> 有些经理担心团队会滥用这份信任 —— 作者："but **I rarely see that happen in practice**. As long as the team is **clearly accountable** for the product they deliver, they tend to act responsibly."

---

## PART SEVENTEEN – Scrum-master checklist（p175）

### 63. Scrum-master checklist（p175）

> [!tip] 本章定位
> 这是他们的 Scrum master **"checklist"**，列出最常见的**行政性例行事务**（"Stuff that is easy to forget"）。像"为团队移除障碍"这种显而易见的事情**被略去**。
> 另推荐官方（非官方）的 Scrum Checklist：<https://www.crisp.se/gratis-material-och-guider/scrum-checklist>
> 作者玩笑："It is officially the unofficial Scrum checklist, but it has become so widely used that you might say it has **unofficially become the official** Scrum checklist. :o)"

#### 63.1 Beginning of sprint（sprint 开始时，p176）

| # | 事项 |
| --- | --- |
| 1 | sprint 计划会之后，**创建一个 sprint info 页面** |
| 2 | 在 wiki 的 dashboard 上**加一个指向该页面的链接** |
| 3 | **把页面打印出来**，贴在你团队路过能看到的墙上 |
| 4 | **发邮件给所有人**宣布新 sprint 开始了，邮件里包含 **sprint goal** 和 **sprint info 页面的链接** |
| 5 | **更新 sprint 统计文档**：加入你的**估算 velocity、团队规模、sprint 长度**等 |

#### 63.2 Every day（每天，p176）

| # | 事项 |
| --- | --- |
| 1 | 确保**每日站会按时开始、按时结束** |
| 2 | 确保 **story 按需被加入/移出 sprint backlog**，以保持 sprint 按计划进行 |
| 3 | 确保 **PO 被通知到**这些变更 |
| 4 | 确保 **sprint backlog 和燃尽图由团队保持更新** |
| 5 | 确保**问题/障碍被解决**，或**上报给 PO 和/或开发负责人** |

#### 63.3 End of sprint（sprint 结束时，p177）

| # | 事项 |
| --- | --- |
| 1 | **做一次开放的 sprint demo** |
| 2 | **提前一两天**通知所有人 demo 的事 |
| 3 | **与整个团队和 PO 一起做 sprint 回顾**；**也邀请开发负责人**参加，这样他能帮助**传播经验教训** |
| 4 | **更新 sprint 统计文档**：加入**实际 velocity** 和**回顾的关键点** |

> [!warning] 必背：checklist 之上的元原则（"让自己变得多余"）
> "Although over time, as Scrum master, **try to make yourself redundant**. **Coach the team to do these things without you.**"
> - 即使你没能成功让自己多余，**尝试本身就会引导你去做正确的事**。
> - 有些 Scrum master 因为太想取悦团队，最后变成了 **Scrum admin 或 Scrum slave**。**如果团队过度依赖你，你实际上是在妨碍他们自组织的能力**。
> - 一开始（团队刚接触 Scrum、需要你帮助时）这样没问题；但**随着时间推移，你应该慢慢从行政事务中退出**，把越来越多的责任交给团队。
> - 这样**省下你的时间去追障碍**，或去做非 Scrum master 的事（写代码、测试等）。

---

## PART EIGHTEEN – Parting words（p179）

### 64. Parting words（p179）

> [!note] 作者的收尾原话要点
> - "Whew! Never thought it would get this long."
> - **核心立场（必背）**："Since Scrum **must be tailored specifically to each environment**, it is hard to argue constructively over best practices at a general level."
>   → 所以他不跟你争"通用最佳实践"，而是邀请你反馈：**你的做法跟他哪里不同**、怎么改进。
> - 联系邮箱：henrik.kniberg@crisp.se（第 2 版自嘲"Oh, THAT explains why I get so much email…"）

#### 64.1 作者给的资源（p180）

| 资源 | 地址/说明 |
| --- | --- |
| 邮件列表 | scrumdevelopment@yahoogroups.com |
| 博客 | <http://blog.crisp.se/henrikkniberg/>（第 2 版：现在上面有大量文章和视频，"It's a gold mine, honestly!"） |
| Twitter | @henrikkniberg |
| 个人主页 | <http://www.crisp.se/henrikkniberg> |

> [!tip] 最后一句（金句）
> "Oh, and don't forget... **It's just a job right?**"

#### 64.2 Recommended reading（p181）

> [!warning] 语料缺失说明
> 原文在此处有一个推荐书单（"Here are some books that have provided me with lots of inspiration and ideas. Highly recommended!"），但**该页在抽取中只有标题、没有具体书目**。第 2 版作者的批注也承认该更新但没做："I should really update this. I've read so many interesting books since 2007! But that'll have to be a separate post sometime. #cliffhanger"
> 因此本笔记**不列出具体书名**（避免编造）。

#### 64.3 About the author（p182）

> [!note] 作者履历要点（理解本书经验来源）
> - Henrik Kniberg，斯德哥尔摩 **Crisp** 的顾问，专精 Java 与敏捷软件开发。第 2 版自述现在更像是**管理顾问 / 组织研究者 / 精益敏捷教练**："Basically, I help **refactor, debug, and optimize companies**."（业余仍写代码，"It's just too fun!"）
> - 作为 **Goyada 的联合创始人兼 CTO（1998–2003）**，在建设和管理一个技术平台与 **30 人开发团队**的过程中，有大量机会实验 **TDD** 等敏捷实践。
> - **2005 年底**，受聘为一家瑞典游戏公司的**开发负责人**，当时公司处于**危机**中（紧迫的组织与技术问题）。他用 **Scrum + XP** 作为工具，在全公司各层面推行敏捷与精益原则，帮公司走出危机。
> - **2006 年 11 月的一个周五**，他发烧卧床，决定给自己记点笔记，写下过去一年学到的东西。一开始写就停不下来 —— **三天疯狂打字和画图之后**，最初的笔记长成了一篇 **80 页的文章 "Scrum and XP from the Trenches"**，最终成了这本书。（第 2 版："Still surprised I managed to write just about the whole darn thing in a weekend! Other authors hate me for it."）
> - 在东京长大，现居斯德哥尔摩；业余是活跃的乐手（作曲、在 local bands 弹贝斯和键盘）。

---

## 复习检查清单

> [!question] 自测 1
> Scrum 与 XP 为什么能天然结合？作者从 Jeff Sutherland 那里听来的、关于"最初的 Scrum 其实包含全部 XP 实践"的取舍代价是什么？

> [!question] 自测 2
> 结对编程的 10 条结论，你能默写出几条？其中"navigator 也该有自己的电脑"是为了什么？"不要强推"的原话怎么说的？

> [!question] 自测 3
> TDD 的 10 秒总结（三步循环）是什么？作者对 TDD 的态度在第 1 版和第 2 版之间发生了什么反转？最终结论句是什么？

> [!question] 自测 4
> 不强推 TDD 时，作者辅导的四条原则是什么？按这些原则做，测试覆盖率通常落在多少？为什么？

> [!question] 自测 5
> 他们的 TDD 工具箱包含哪些工具，各自用途是什么？他们最成熟的"自动化黑盒验收测试"是怎么做的，带来什么好处链？

> [!question] 自测 6
> 遗留系统上做测试自动化失败了，他们改成什么做法？那条 lesson learned 原文怎么说的？

> [!question] 自测 7
> 增量式设计的定义是什么？它与 TDD 的因果关系是什么？

> [!question] 自测 8
> 持续集成解决的是什么老问题？"每次签入"和"每晚"两种触发分别做什么？再往前一步的持续交付定义是什么？

> [!question] 自测 9
> 集体代码所有权是怎么被"自动"带出来的？带来什么健壮性好处？Spotify 的 internal open source 是什么？

> [!question] 自测 10
> 他们的编码规范有几条？最狠的一条（异常）原话是什么？返回集合的方法有什么规定？

> [!question] 自测 11
> 可持续节奏那一节的论证链是什么？作者引用的"周六早上两小时"说明了什么原理？

> [!question] 自测 12
> 关于"能不能取消验收测试阶段"，第 1 版和第 2 版的立场分别是什么？第 2 版作者是怎么骂自己的？

> [!question] 自测 13
> "acceptance-test phase" 的准确定义是什么？最小化它的两条路径是什么？

> [!question] 自测 14
> 把测试人员放进 Scrum 团队时，作者如何澄清 "tester" 的含义？"跨职能"不等于什么？

> [!question] 自测 15
> "sign-off guy" 机制的操作步骤是什么？第 2 版为什么不再喜欢它？

> [!question] 自测 16
> 没东西可测时，Mr. T 该做什么（按优先级）？sprint 里常见的非编程任务有哪些（至少列 5 条）？Mr. T 成为瓶颈时怎么办？

> [!question] 自测 17
> "每个 sprint 少做一点"能带来哪四条收益？那句"做得少但做得稳"的金句是什么？

> [!question] 自测 18
> 他们为什么（第 1 版）不把验收测试放进 sprint？两个理由分别是什么？作者最终立场又是什么？

> [!question] 自测 19
> 描述"Sprint 1 发布 1.0.0 → Sprint 2 中途出 1.0.1 → 发布 1.1.0 更烂"的恶性循环。为什么有验收测试团队也解决不了它？

> [!question] 自测 20
> 处理"旧东西还没进生产就开新东西"的两种做法（Approach 1 / 2）分别是什么？哪个是作者首选？第 2 版对 Approach 1 的下侧面有什么反驳？

> [!question] 自测 21
> "Focus on building new stuff" 为什么是反模式？作者引用的"7 倍"数据是怎么来的（前提动作是什么）？

> [!question] 自测 22
> "Don't outrun the slowest link" 的算例是什么？缓解测试瓶颈的 6 种手段中，作者认为最好的长期方案是哪两个？

> [!question] 自测 23
> 他们最大单 Scrum 团队约多少人？有哪些症状？拆分团队的三个前置条件是什么？那条"宁可…"的原则原话是什么？

> [!question] 自测 24
> 什么是 "virtual teams"？用例子 1 和例子 2 说明如何判断团队划分决策的对错。判定的时间维度规则是什么？

> [!question] 自测 25
> 最佳团队规模：书里一般说多少？作者说多少？"有人休假时大团队反而更快"的真正原因是什么？

> [!question] 自测 26
> 如果一直找不到合适的团队结构，作者说真正的罪魁祸首通常是什么？好的/坏的架构分别导致什么？

> [!question] 自测 27
> sprint 同步 vs 交错：他们最初选了哪个、被谁劝改、改后的三条优势是什么？Spotify 后来的选择和配套机制是什么？

> [!question] 自测 28
> 为什么要引入 "team lead" 角色？他负责什么、不负责什么？第 2 版补充：大多数公司由谁负责团队结构？最好的经理怎么做？

> [!question] 自测 29
> 人员分配的两种策略及"组合策略"的具体流程是什么？team lead 在宣布提议时那句关键的话（preliminary…）是什么？

> [!question] 自测 30
> 组件团队 vs 跨组件（特性）团队：各自的适用条件与问题是什么？判断该不该用组件团队的"测试问题"是什么？最常见的例外是什么？

> [!question] 自测 31
> 什么是 "team gel"？重组团队的决策规则是什么？团队结构稳定的经验法则（时间长度）是多少？

> [!question] 自测 32
> 兼职团队成员的立场是什么？引入前的 5 个必问问题？全职/兼职的量化分界（90% / 50-90% / <50%）？

> [!question] 自测 33
> scrum-of-scrums 的定义？产品级 SoS 的频率/时长/议程？作者说"议程不重要，重要的是什么"？Spotify 的 daily sync 在议程上有什么本质区别？

> [!question] 自测 34
> 公司级 SoS（"the pulse"）后来被什么替代？15 分钟 all-hands 的三段格式是什么？为什么 15 分钟能成立？改成 all-hands 的两条理由？

> [!question] 自测 35
> 救火团队模式：两支队伍各自的职责？三个关键设计细节？它本质在解决什么问题？第 2 版说它只适合什么场景、推荐替代做法是什么？

> [!question] 自测 36
> 多团队 backlog 的三种策略分别是什么？各自的做法、实践状态、弱点/风险？哪个是首选？Spotify 用的是哪个，代价是什么？

> [!question] 自测 37
> 代码分支的 5 条教训是什么？第 2 版说哪一条已经过时了、为什么？作者对 GIT"去中心化"宣传的吐槽是什么？

> [!question] 自测 38
> 多团队回顾：第 1 版做法的步骤是什么？它最大的缺点是什么？第 2 版首选做法是什么？为什么建议把计划会放到第二天？

> [!question] 自测 39
> 分布式的"沟通带宽"6 个维度是什么？他们实施了哪些手段？第 2 版对"分布式 vs 同地"的最终立场是什么？

> [!question] 自测 40
> 离岸的两种策略是什么？他们为什么从"成员分离"起步（4 条理由）？长期目标是什么、主要收益是什么？

> [!question] 自测 41
> 在家办公与"团队应物理同地"的矛盾怎么处理？focus day 实验是什么、结果如何？背后关于自组织的论证是什么？

> [!question] 自测 42
> Scrum master checklist 的三个时段（Beginning / Every day / End of sprint）各有哪些条目？

> [!question] 自测 43
> checklist 之上的元原则是什么？"Scrum admin / Scrum slave"是怎么形成的、为什么有害？

> [!question] 自测 44
> 全书反复出现的一条元方法是什么？（提示：inspect → adapt；以及作者对"没有 normal sprint"的说法）

> [!question] 自测 45
> 哪些地方第 2 版明确推翻了第 1 版？至少说出 5 处并说明新立场。

---

## 相关笔记

- **Scrum** —— 3 角色 / 3 工件 / 5 事件 / 5 价值观的骨架，本书是其"一线操作手册"
- **看板** —— WIP 限制、累积流图；作者说救火团队本该用看板
- **XP** —— 结对编程、TDD、持续集成等工程实践，本书 PART THIRTEEN
- **结对编程** —— 10 条结论、navigator 要有自己的电脑、不要强推
- [[TDD]] —— 三步循环、四条辅导原则、70% 覆盖率、遗留代码的坑
- [[持续集成]] —— Maven + QuickBuild、每晚构建、失败邮件、持续交付
- [[单元测试]] —— jUnit/httpUnit/jWebUnit/HSQLDB/Jetty/Cobertura
- **测试自动化** —— 黑盒验收测试、安全网与重构信心的因果链
- **用户故事** —— backlog 六字段、"As X, I want Y, so that Z"、INVEST 式拆分
- **故事点** —— 相对估算、故事点 vs T 恤尺码、估算权属团队
- **计划扑克** —— 特殊牌（0 / ? / 咖啡杯）、三条规则、为什么比直接估算好
- **速度** —— yesterday's weather、velocity 区间估算、All/Some/None 三列
- **专注因子** —— focus factor 定义、默认 70%、第 2 版为何强烈反对
- **燃尽图** —— 更新时机、跳过周末、谁负责维护
- **看板任务板** —— 实体墙 vs 电子工具、头像贴纸、警示信号
- **迭代计划会** —— 5 项产出、13:00–17:00 议程、时间盒 ≤1 小时/周
- **每日站会** —— 三个问题（含 Dan North 版本）、交错排程的取舍
- **Sprint评审** —— demo vs review 的术语纠正、checklist 六条
- **回顾会议** —— 白板三列、dot voting、知识桥梁、多团队回顾
- **完成的定义** —— DoD / Definition of Ready、sign-off guy 与它的关系
- **产品负责人** —— 重要性归 PO、估算归团队的两条权限铁律
- **Scrum Master** —— checklist 与"让自己变得多余"
- **规模化敏捷** —— scrum-of-scrums、team lead、SAFe、Spotify 模型
- **累积流图** —— 与看板篇对照阅读
- **技术债** —— 遗留系统、TDD 缺失的代价
- [[KanbanAndScrumInfo]] —— 同作者另一本，Scrum 与看板的 8 相似 / 13 差异
- **xUnit 测试模式与实践** —— 与本书 PART THIRTEEN/FOURTEEN 的测试实践互补
- **精益** —— 排队理论与"不要在制品超载"的论证依据

