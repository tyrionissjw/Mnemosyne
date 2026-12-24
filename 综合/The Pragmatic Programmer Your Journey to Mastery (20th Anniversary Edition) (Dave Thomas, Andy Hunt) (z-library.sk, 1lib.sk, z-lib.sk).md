---
title: "The Pragmatic Programmer: Your Journey to Mastery（20th Anniversary Edition）"
source: "ec353423c01bd2af.txt"
author: "Dave Thomas, Andy Hunt"
tags:
  - 软件工程
  - 程序员素养
  - 编码实践
  - 架构与设计
  - 并发
  - 测试与重构
  - 复习笔记
date: 2026-09-26
type: review-note
pages: 340
status: 精读完成
rating: 核心必复习
source_chars: 663086
---

# The Pragmatic Programmer: Your Journey to Mastery（20 周年纪念版）

> [!abstract] 全书主线
> 全书不是讲某个语言/框架，而是讲**程序员这个"人"如何在 20 年技术更迭中持续做出正确判断**。骨架是 **9 章 / 53 个 Topic / 100 条 Tip**，外加每章的 **Challenges（开放题）** 与 Exercises（附录给答案）。
>
> 三层递进：
> 1. **对自己负责**（第 1 章：**主动权 Agency**、责任、**软件熵**、**石头汤**、**知识投资组合**、沟通）
> 2. **对代码负责**（第 2-7 章：**ETC 原则**、**DRY 原则**、**正交性**、可逆性、曳光弹、纯文本/工具链、**契约式设计 DBC**、解耦、**并发**、**重构**、**测试**、**安全**）
> 3. **对项目与团队负责**（第 8-9 章：需求、敏捷、团队、自动化、文档、期望管理）
>
> **20 周年版相对第 1 版的三个结构性变化**（Preface, p16）：① 约 **1/3 的 Topic 是全新的**（如 ETC、Property-Based Testing、Stay Safe Out There、Naming Things）；② **删掉了 Resources 附录**（无法保持更新）；③ **重写并发章节**（并行硬件普及但好方法稀缺）、加入函数式惯用法、隐私与安全。作者自称本书是一艘"**忒修斯之船**"。

> [!tip] 复习建议
> 本书的正确用法不是通读，而是**按 Tip 清单自查**。建议把 100 条 Tip 抄成一张卡片（原书封底内页就有一张），每周挑 5 条对照自己本周的代码与行为打勾。
> 每一章末尾的 **Challenges 是全书复习价值最高的部分**——它们是开放题，没有标准答案，本书笔记中为每条给出**思路拆解**而非结论。

---

## 目录结构总览（9 章 / 53 Topic）

| 章 | 主题 | 起始页 | 覆盖 Topic |
|---|---|---|---|
| 1 | A Pragmatic Philosophy | p1 | Topic 1-7 |
| 2 | A Pragmatic Approach | p27 | Topic 8-15 |
| 3 | The Basic Tools | p73 | Topic 16-22 |
| 4 | Pragmatic Paranoia | p103 | Topic 23-27 |
| 5 | Bend, or Break | p129 | Topic 28-32 |
| 6 | Concurrency | p169 | Topic 33-36 |
| 7 | While You Are Coding | p191 | Topic 37-44 |
| 8 | Before the Project | p243 | Topic 45-48 |
| 9 | Pragmatic Projects | p263 | Topic 49-53 |
| — | Postface / Bibliography / Answers / Index | p285 / p289 / p293 / p307 | — |

> [!note] 编号规则（易混淆，务必记牢）
> 原书 **Topic 编号是跨章连续的（1-53）**，而**章内小节编号每章从 1 重新起算**。
> 例：第 2 章第 1 节 "The Essence of Good Design" 章内编号是 1，但 **Topic 编号是 8**。
> 本笔记标题统一用 **Topic 编号**（与原书交叉引用一致），章内编号只在需要时括注。

---

## 前置内容：序 / 前言（p9-p22）

### Foreword 序（Saron Yitbarek，p12-p14）

| 要点 | 内容 |
|---|---|
| 新版的两点改进 | ① **去掉过时的引用与例子**（不再讲循环不变量、构建机），给 DRY 等老概念"重新刷漆"；② 作者用 20 年读者反馈**反思并形成新概念** |
| 开篇第一句话的分量 | 本书以 **"It's your life."** 开篇——强调开发者的 **agency（主动权/能动性）**，比大多数职业都多。这一句定了全书基调 |
| 序作者的核心判断 | "**Programming is about trying to make the future less painful**"——编程是关于让未来不那么痛苦；是关于让同事更轻松、是关于犯错后能弹回来、是关于养成好习惯 |
| 本书不做什么 | **不告诉你编程"应该"是什么样**，不做哲学或道德审判；只说清楚 Pragmatic Programmer 怎么运作，接不接受由你 |

### Preface to the Second Edition 第二版前言（p15-p18）

> [!warning] 20 周年版关键事实（必记）
> - **"20 年对软件来说是许多个生命周期，但对常识毫无影响"（technology changed, people haven't）**——技术变了，人没变。这是本书敢出纪念版的底气。
> - 第 1 版中 **CORBA、CASE 工具、索引循环（indexed loops）** 这类引用已过时 → 全部替换。
> - 作者的选择：不只是更新技术名词，而是**重新检验当年推荐实践背后的假设**。"In the end, we did both."（两件都做了）
> - **约三分之一 Topic 全新**；其余多数被部分或全部重写。
> - **删掉 Resources 附录**：① 无法保持更新；② 现在直接搜索更快。
> - **并发章节重组重写**：当前"并行硬件过剩、而处理它的好方法稀缺"。
> - 新增内容反映：敏捷运动（作者是发起者之一）、**函数式编程惯用法**的被广泛接受、**隐私与安全**的日益增长的需求。
> - 有意思的细节：**这一版两位作者之间的争论比写第 1 版时少得多**——重要的事情更容易识别了。

### How the Book Is Organized 全书组织方式（p16）

| 约定 | 说明 |
|---|---|
| 结构 | 短 Topic 集合，每个自包含，**不必从头读到尾**，可任意顺序读 |
| **Tip nn** | 散落全书的方框，作者本人"每日践行"；封底内页有可撕下的 Tip 汇总卡 |
| **Exercises** | 答案相对直接 → **附录 Possible Answers to the Exercises（p293）给出作者的答案**，"很少只有一个正确答案" |
| **Challenges** | 更开放，可作为小组讨论或高级编程课程的论文题 → **附录不给答案**（这是作者刻意的设计） |
| Bibliography | p289，只列正文明确引用过的书与文章 |

### What's in a Name? 术语说明（p17）

- 行话第一次出现时会定义或给提示；遇到没见过的术语**不要跳过，去查**。
- 作者有时**故意不用现有行话**：因为现有术语被限定在特定问题域或特定开发阶段，而本书的哲学是**这些技术是通用的**（例：模块化同时适用于代码、设计、文档和团队组织）。

### From the Preface to the First Edition 第一版前言（p19-p22）

| 要点 | 内容 |
|---|---|
| pragmatic 词源 | 拉丁语 *pragmaticus*（"skilled in business"）← 希腊语 πραγματικός，意为 **"fit for use"（合用）** |
| 编程是手艺 | 程序员 = 听众 + 顾问 + 译者 + 独裁者的混合体 |
| 核心立场 | **没有最好**的工具/语言/操作系统，**只有在特定环境下更合适**的系统。不要嫁给任何特定技术 |
|  Pragmatic Programmer 的特征 | ① **Early adopter / fast adapter**（快速上手并整合）② **Inquisitive**（爱问问题、搜集小知识的"囤积鼠"）③ **Critical thinker**（"因为一向这么做"就是挑战信号）④ **Realistic**（理解问题的本质难度 → 才有耐力坚持）⑤ **Jack of all trades**（广博，随时能换领域） |
| 关键态度 | "**Theory and practice combine to make you strong.**" 理论（CS 基础）+ 实践（广泛项目）= 强大 |

> [!note] 中世纪大教堂论证（反驳"大团队没有个性空间"）
> 大教堂动辄**数千人年、横跨数十年**，结构工程经验代代相传；但**石匠、木匠、雕刻工、玻璃工都是手艺人**，他们用自己的技艺"诠释"工程要求。
> 原话："**We who cut mere stones must always be envisioning cathedrals.**"（我们这些 merely 切石头的人，心里必须始终装着大教堂。）
> 作者的判断：**100 年后，今天的软件工程会像中世纪建教堂一样过时，但手艺（craftsmanship）仍会被尊重。**

> [!note] Kaizen（持续改善）与伊顿公学的草坪
> 游客问园丁草坪怎么这么完美 → "每天早上刷掉露水、隔天割草、每周滚压一次。这样做 **500 年**，你也会有片好草坪。"
> 伟大的草坪和伟大的程序员都需要**每天一点点照料**。日语 **kaizen（改善）** = 持续做许多小改进。**但程序员不像草坪——几天就能看到结果。**

### Tip 1、Tip 2（写在第一版前言里，p21）

#### Tip 1：Care About Your Craft（关心你的手艺）

> **原文**："We feel that there is no point in developing software unless you care about doing it well."
> **为什么**：这是最基础的一条，其余所有 Tip 都建立在其上。不关心做得好，就没有动力去关心 DRY、正交性、测试。
> **怎么做（可操作检查项）**：
> - [ ] 本周有没有哪段代码，你明知可以更干净却提交了？为什么？
> - [ ] 你能否用一句话说清自己这个月在哪方面变强了？
> - [ ] 你有没有一个"自己不满意但一直没动"的模块？

#### Tip 2：Think! About Your Work（思考你的工作）

> **原文**：挑战你**在做的同时思考自己在做什么**。这不是一次性审计当前实践，而是**每天、每个项目、对每个决策进行持续的批判性评估**。**Never run on auto-pilot.**
> 老 IBM 公司座右铭 **THINK!** 就是 Pragmatic Programmer 的咒语。
> **代价与回报**：会占用你宝贵的时间（本来就极度紧张）。回报是——更主动地参与你热爱的工作、对越来越多主题的掌控感、持续进步的愉悦；长期看，你和团队更高效、代码更好维护、**开会更少**。

> [!warning] 常见误读
> Tip 2 不是"多想想再动手"（那会导致分析瘫痪），而是**边做边实时批判（critiquing your work in real time）**。它和 Tip 13（Prototype）、Tip 12（Tracer Bullets）并不冲突——曳光弹本身就是"带着思考前进"的方法。

---

## 第 1 章 A Pragmatic Philosophy（p23 / 书页 p1）

> [!abstract] 本章主线
> 第 1 章回答的是"**你是谁、你该怎么站着干活**"，而不是任何技术。
> 七节形成一条链：**你拥有主动权（Topic 1）→ 所以要担责（Topic 2）→ 担责就要对抗熵（Topic 3）→ 想推动改变用石头汤（Topic 4）→ 但别被煮青蛙（Topic 4）→ 质量是需求议题不是洁癖（Topic 5）→ 这一切都靠持续投资知识（Topic 6）→ 并说出来（Topic 7）**。
> 本章含 **Tip 3 - Tip 13**（Tip 1/2 在前言）。

> [!tip] 章节引言要点（p23-p24）
> Pragmatic Programmer 的区分点是**一种态度、风格、哲学**：**超越眼前问题，把它放进更大的上下文**。
> "**without this larger context, how can you be pragmatic?**" —— 没有大图景，你根本没法务实地做取舍。

---

### Topic 1：It's Your Life（p2）

> [!note] 核心考点
> 开篇第一句就是 **"It is your life. You own it. You run it. You create it."**
> 本章（也是全书）的立论基础：**软件开发几乎是"你能掌控自己命运"的职业排名榜首**——技能有需求、知识跨国界、可远程、报酬高。

| 开发者常见的抱怨 | 作者的回应 |
|---|---|
| 工作停滞 / 技术把自己甩下了 | "**make time (in your own time) to study new stuff**"——用自己的时间学，因为这是在投资自己 |
| 想去亚洲/欧洲/远程工作 | "**Have you asked? If they say no, then find someone who says yes.**" |
| 不被赏识 / 薪水低 / 团队有毒 | **"Why can't you change it?"** |

#### Tip 3：You Have Agency（p2）

> **原文**：*"Does your work environment suck? Is your job boring? Try to fix it. But don't try forever."*
> **关键引述**：Martin Fowler 的名言——"**you can change your organization or change your organization**"（你可以改变你的组织，或者换一个组织）。这句话的双关是本书对这个问题的全部回答。
> **为什么**：作者明确称这是 **"the most important tip in the book"**（本书最重要的一条 Tip）。
> **怎么做（可操作检查项）**：
> - [ ] 我当前最不满的一件事，我**具体尝试过**什么去改变它？（不是"想过"，是"做过"）
> - [ ] 我给"尝试改变"设了**截止时间**吗？"don't try forever"——试够就走。
> - [ ] 我在**下班后**为自己的能力投过资吗？
> - [ ] 我想要的东西（远程、转岗、涨薪），我**开口问过**吗？

> [!warning] 易错点：Agency ≠ 抱怨的权利
> Agency 是**主动权/能动性**，不是"我有权利不满"。作者的批评对象很明确：**"They hunker down, and hope things will get better... complain that their companies don't train them."** 蜷缩起来、指望变好、抱怨公司不培训——这三条正是 agency 的反面。

**Related Sections**：Topic 4（Stone Soup）、Topic 6（Knowledge Portfolio）。

---

### Topic 2：The Cat Ate My Source Code（p3）

> [!abstract] 本节主线
>  pragmatic 哲学的基石之一：**为自己和自己的行为承担责任**——包括职业发展、学习教育、项目、以及日常工作。
> 题词：*"The greatest of all weaknesses is the fear of appearing weak."* —— J.B. Bossuet, 1709。
> 核心动作：**admit ignorance or error（承认无知与错误）**。事情一定会出错——即使有充分测试、好文档、扎实自动化，交付仍会延期、仍会有未预见的技术问题。

#### Team Trust 团队信任（p3-p4）

| 要点 | 内容 |
|---|---|
| 信任是必需品 | 研究文献表明：团队中的信任对创造力与协作**绝对必要**（引文：*Trust and team performance: A meta-analysis of main effects, moderators, and covariates*, doi 10.1037/apl0000110） |
| 有信任时 | 你可以安全地说出想法、依赖同事，同事也依赖你 |
| 没有信任时 | 作者的类比——高科技忍者小队潜入反派老巢，轮到你架设激光制导网格时你说："**对不起，我没带激光笔，猫在玩红点我把它落家里了。**"这种信任破裂**可能难以修复** |
| 可操作 | 建立信任 = 言出必果 + 出错时**第一时间**承认 |

#### Take Responsibility 承担责任（p4）

责任的定义（逐条拆解）：

1. **Responsibility is something you actively agree to.** 责任是你**主动同意**承担的东西，不是被分配的。
2. 你承诺确保某事被做对，但**不一定对各方面有直接控制权**。
3. 除了尽个人最大努力，还必须**分析那些超出你控制的风险**。
4. **你有权利拒绝承担责任**——当情况不可能完成、风险过大、或道德影响太可疑时。
5. 一旦接受了，**就要预期被问责**。犯错或判断失误时，**诚实承认并提供选项**。

> [!warning] 具体禁令（原书明文）
> **Don't blame someone or something else, or make up an excuse.**
> 不要怪供应商、编程语言、管理层或同事。这些**可能确实起了作用**，但**提供解决方案是你的责任，不是提供借口**。
> 例：如果磁盘熔了、源码全没、**而你没备份**——**那是你的错**。"the cat ate my source code" 过不了关。

#### Tip 4：Provide Options, Don't Make Lame Excuses（p4）

> **原文操作法**（一套可执行流程，务必记住顺序）：
> 1. 在你去找任何人说"做不了/要延期/坏了"之前，**先停下来听自己说**。
> 2. **对着显示器上的橡皮鸭说，或者对着猫说**。你的借口听起来合理还是愚蠢？在老板听来会怎样？
> 3. **在脑子里把对话跑一遍**：对方可能会说什么？会问"你试过……吗""你没考虑过……吗"？你怎么答？
> 4. 在你去说坏消息之前，**还有别的可试的吗**？有时你早就知道对方要说啥——那就**省了他的事**。
> 5. **用选项代替借口**：不要说"做不了"，而是说**做什么可以挽回局面**。

**"可以做什么"的具体清单（原书给出，直接可用）**：

| 选项 | 对应原书交叉引用 |
|---|---|
| 代码必须删掉吗？那就直说，并解释**重构**的价值 | Topic 40, Refactoring, p209 |
| 需要花时间做**原型**来确定最佳路线吗？ | Topic 13, Prototypes and Post-it Notes, p56 |
| 需要引入**更好的测试**吗？ | Topic 41 Test to Code p214；Ruthless and Continuous Testing p275 |
| 需要引入**自动化**防止再发生吗？ | 同上 |
| 需要**额外资源**来完成任务吗？ | — |
| 需要**多花时间和用户在一起**吗？ | — |
| 或者问题在你自己：需要**更深入学习某项技术**吗？一本书或一门课会有帮助吗？ | — |

> [!note] 关键句
> "**Don't be afraid to ask, or to admit that you need help.**"
> **"Try to flush out the lame excuses before voicing them aloud."** —— 在说出口之前先把蹩脚借口冲掉。如果非要讲，**先讲给你的猫听**。

#### Challenges（p5）

| Challenge | 思路拆解 |
|---|---|
| ① 当银行柜员、汽车修理工、店员**给你一个蹩脚借口**时，你作何反应？你因此怎么看待他们和他们的公司？ | 把角色反过来体验一次：蹩脚借口**摧毁的是对你和公司的信任**，而不是让你免除责任。这题的目的是让你**从接收方感受借口的实际成本**。 |
| ② 当你发现自己说"我不知道"时，**务必补上一句"——但我会去查清楚"（—but I'll find out）** | 这是"承认无知 + 像专家一样担责"的标准句式。**"我不知道"结束对话；"我不知道，但我去查"结束的是无知。** 当场就能用。 |

---

### Topic 3：Software Entropy（p6）

> [!abstract] 本节主线
> 软件开发几乎不受任何物理定律约束，**但熵的不可逆增长狠狠打击我们**。
> 熵 = 系统中的"无序度"。热力学定律保证宇宙的熵趋于最大。**当软件中的无序增加时，我们称之为 "software rot"（软件腐烂）。**

| 术语 | 态度 |
|---|---|
| **software rot（软件腐烂）** | 作者的直白说法 |
| **technical debt（技术债）** | 更乐观的说法，暗含"总有一天会还"——作者吐槽：**"They probably won't."（他们大概不会还）** |

> [!warning] 最重要的结论（必背）
> 导致软件腐烂的因素很多，但**最重要的那个是项目上的心理/文化（psychology, or culture）**。
> 即使你是**一个人的团队**，项目的"心理"也可以非常脆弱。
> **"neglect accelerates the rot faster than any other factor."** —— 疏忽比任何其他因素都更快地加速腐烂。

#### Broken Window Theory 破窗理论（p6-p8）

犯罪与城市衰败研究者发现的触发机制：**A broken window（一扇破窗）**。

演化链条（原书顺序，务必按序记）：
1. 一扇破窗，**长时间未修**
2. → 给住户灌输一种"被遗弃感"（**sense of abandonment**）：掌权者不在乎这栋楼
3. → 于是**又一扇窗被打破** → 人们开始乱扔垃圾 → 涂鸦出现 → 严重结构损坏开始
4. → 很短的时间内，建筑损毁到**业主都不想修了**，遗弃感成为现实

**为什么会有这种差别？** 心理学研究表明 **hopelessness can be contagious（绝望会传染）**——像近距离的流感病毒。
**忽视一个明显坏掉的局面**，会强化这些念头：什么都不了能修、没人在乎、一切都完了 —— 这些负面想法会在团队成员间传播，**形成恶性螺旋**。

> [!info] 建议复习原书实验细节（p8）
> 破窗理论的原始实验：**一辆被遗弃的车放了一周无人碰；但一旦有一扇窗被打破，几小时内车就被拆光并掀翻。**
> 核心结论：**破坏不是渐进的，是有阈值的**——第一扇破窗是触发器，不是损坏本身。

#### Tip 5：Don't Live with Broken Windows（p7）

> **原文**：*"Don't leave 'broken windows' (bad designs, wrong decisions, or poor code) unrepaired. Fix each one as soon as it is discovered."*
> **没时间彻底修怎么办？——"board it up"（先用木板封起来）**，原书给的四种临时手段：
> 1. **注释掉**有问题的代码（comment out the offending code）
> 2. 显示 **"Not Implemented"** 消息
> 3. **用假数据（dummy data）**替代
> 4. 采取**任何**能阻止进一步损坏、并表明"你在掌控局面"的行动

> [!note] 反向效应（同样重要）
> 如果你发现自己在一个**代码 pristine beautiful** 的项目上——写得干净、设计良好、优雅——你**会格外小心不去弄脏它**，就像消防员那样。

#### First, Do No Harm 首先，别造成附加伤害（p7-p8）

Andy 一位极其富有的熟人的故事：
- 房子一尘不染，挂满古董和艺术品。
- 一天挂得离壁炉太近的**挂毯着火了**。
- 消防队冲进来救火——**但在把又大又脏的水龙带拖进屋之前，他们停了下来**（火还在烧！），**在门口到火源之间铺了一块垫子**。
- 他们不想弄脏地毯。

> [!note] 故事的寓意
> 消防队显然评估了局势、对自己控制火势有信心，于是**小心不造成不必要的财产损害**。
> 软件同理：**不要因为有某种危机就造成附带伤害（collateral damage）**。
> "**One broken window is one too many.**"（一扇破窗已经太多了。）
> 即使有"大火在烧"（deadline、发布日期、展会演示），**你也别当第一个弄脏的人**。就对自己说：**"No broken windows."**

> [!warning] 最危险的心态（原书点名）
> 在项目有若干破窗时，极易滑入这种心态：**"All the rest of this code is crap, I'll just follow suit."**（反正其他代码都是垃圾，我就照着来吧。）
> 注意：**不管项目此前有多好，这个滑坡都会发生。**

#### Challenges（p8）

| Challenge | 思路拆解 |
|---|---|
| ① **勘察你的项目社区**：选两三扇破窗，和同事讨论问题是什么、能怎么修 | 这是把抽象的"熵"落地的练习。选窗的标准应是**可见度高、修复成本低**的——目的不是还清技术债，而是**切断"没人在乎"的信号链**。 |
| ② **你能察觉一扇窗是什么时候第一次被打破的吗？**你的反应是什么？如果那是别人的决策或管理层的命令造成的，你能怎么办？ | 分两层：(a) 察觉能力——需要 code review + 每日扫一眼 diff；(b) 若是管理层决定——**那就用 "board it up" 而不是硬顶**，同时把它显式记进待办让它不被遗忘。注意这与 Topic 2 的"你有权利拒绝为不可能的情况负责"呼应。 |

---

### Topic 4：Stone Soup and Boiled Frogs（p8）

#### 石头汤的故事（p8-p9）

三个士兵战后返乡，饥饿。村民因长年战乱囤粮，闭门锁窗。
士兵们**烧了一锅水， carefully 放进去三块石头** → 村民出来围观 → 士兵说"这是石头汤" → "**虽然有人说加几根胡萝卜味道更好……**" → 村民跑去拿胡萝卜 → "**加两个土豆会更厚实**" → 又一个村民跑开 → 一小时内陆续加进牛肉、韭菜、盐、香草 → 最后**士兵捞出石头，和全村人一起享用了几个月来第一顿像样的饭**。

> [!note] 故事的两个寓意（作者明确说 "a couple of morals"）
> 1. 村民被士兵**耍了**——士兵利用村民的好奇心拿到食物。
> 2. **更重要**：士兵充当了**催化剂（catalyst）**，把村子聚到一起，**共同产出他们各自做不到的东西——一个协同（synergistic）的结果。最终每个人都赢了。**

#### Be a Catalyst for Change（p9）

适用场景（原书描述，逐条）：
- 你**确切知道需要做什么、怎么做**，整个系统就在你眼前——你知道它是对的。
- 但**去申请做整件事**，你会遇到**拖延和茫然的目光（delays and blank stares）**。
- 人们会**成立委员会**、预算需要审批、事情变复杂。**每个人都会捂紧自己的资源。**
- 这种现象有时被称为 **"start-up fatigue"（启动疲劳）**。

**"掏出石头"的操作步骤（Stone Soup 战术）**：
1. **Work out what you can reasonably ask for.** —— 算清楚什么是你能合理开口要的（小到不会被拒）。
2. **Develop it well.** —— 把它做好（这是关键：它必须真的能跑）。
3. **Once you've got it, show people, and let them marvel.** —— 拿到成果后展示给大家，让他们惊叹。
4. **Then say "of course, it would be better if we added…"** —— 然后轻描淡写地说"当然，如果加上……会更好"。
5. **Pretend it's not important.** —— 假装这并不重要。
6. **Sit back and wait for them to start asking you to add the functionality you originally wanted.** —— 坐等他们主动来要你原本就想加的功能。

#### Tip 6：Be a Catalyst for Change（p9）

> **核心心理学原理**：**"People find it easier to join an ongoing success."**（人们加入一场正在进行的成功，要比加入一个提案容易得多。）
> **"Show them a glimpse of the future and you'll get them to rally around."**（给他们看一眼未来，他们就会聚拢过来。）
> **配套名言**（作者说做这件事时 Grace Hopper 的名言可以安慰你）：**"It's easier to ask forgiveness than it is to get permission."**（求得原谅比获得许可容易。）

#### The Villagers' Side 村民的视角（p10）

同一故事的**反面**：石头汤也是关于**温和而渐进的欺骗**，关于**聚焦得太紧**。村民只想着石头，忘了世界其余部分。**我们都每天上当。事情就是这么悄悄逼近的。**

**症状清单（原书列举的"温水青蛙"症状）**：
- 项目**缓慢而无情地完全失控**
- **大多数软件灾难开始时都小到注意不到**
- **大多数项目超期是一天一天发生的**
- 系统**一个特性一个特性地偏离规格**
- **补丁叠补丁**，直到原始代码一点不剩
- **"It's often the accumulation of small things that breaks morale and teams."** —— 击垮士气和团队的，往往是小事的累积

#### Tip 7：Remember the Big Picture（p10）

> **煮青蛙的寓言**：把青蛙丢进沸水，它会**立刻跳出来**；但把它放进冷水、**慢慢加热**，它**不会察觉缓慢升温**，会待在锅里直到被煮熟。
> **关键区分（原书强调）**：青蛙的问题**不同于** Topic 3 的破窗问题——
> - **破窗**：人们**因为觉得没人在乎**而丧失对抗熵的意愿（**感知到了**但放弃）。
> - **青蛙**：**根本没注意到变化**。
> **行动**：Don't be like the fabled frog. **Keep an eye on the big picture. Constantly review what's happening around you, not just what you personally are doing.**

#### Challenges（p10-p11）

| Challenge | 思路拆解 |
|---|---|
| ① **John Lakos 提出的悖论**：士兵渐进地欺骗村民，但他们催化出的改变**对大家都有益**；而你渐进地欺骗青蛙，是在**伤害它**。当你试图催化变化时，**你能判断自己是在做石头汤还是青蛙汤吗？这个判断是主观的还是客观的？** | 这是本章最锋利的一题。可用的客观判据：**受益者与受影响者是否同一批人、且是否知情并同意**。石头汤里村民既是出资者也是最终受益者，且**他们全程看得见锅**；青蛙汤里被改变者与受益者分离，且**变化被有意隐藏**。所以**判据可以部分客观化**——看"信息是否对称 + 利益是否共享"，剩下的才是主观判断。作者不给答案，但这道题就是在提醒：**催化剂这个工具本身是 morally neutral 的**。 |
| ② **情景意识（situational awareness）练习**：别看，快答——你头顶天花板有几盏灯？房间有几个出口？有几个人？有没有什么**不合时宜、看起来不属于这里**的东西？ | 这是 **Boy Scouts / Girl Scouts 到 Navy SEALs 都在练**的技术。要点是**养成真正去"看"和"注意"周围环境的习惯**，然后**对你的项目做同样的事**。落到项目上：**定期问"有什么东西看起来不属于这里"**——陌生依赖、无人认领的模块、突然变长的构建时间。 |

---

### Topic 5：Good-Enough Software（p11）

> [!abstract] 本节主线
> 题词：*"Striving to better, oft we mar what's well."* —— Shakespeare, King Lear 1.4（一味求好，常把已好的弄坏）。
> **现实**：真实世界不让我们产出多少真正完美的东西，尤其不是无 bug 的软件。**时间、技术、脾气三者合谋对付我们。**

#### 开场笑话（p11）

一家公司向日本厂商订购 **10 万个 IC**，规格里写明不良率 **万分之一（one chip in 10,000）**。
几周后货到了：**一个大箱子装着几千个 IC，一个小箱子只装了十个**。小箱子上贴着标签：**"These are the faulty ones."（这些是不良品。）**

#### 什么是 Good-Enough（p11-p12）

| 要点 | 内容 |
|---|---|
| 出处 | Ed Yourdon 在 *IEEE Software* 的文章 **When good-enough software is best [You95]** |
| 定义 | 训练自己写出 **"good enough"** 的软件——**对你的用户足够好、对未来的维护者足够好、对你自己的内心平静足够好** |
| 收益 | 你**生产力更高**、用户**更开心**，而且**程序可能因为孵化期更短而实际更好** |
| **重要澄清（防误读）** | **"good enough" 并不意味着草率或粗制滥造的代码** |
| 底线 | **所有系统都必须满足用户需求**，并满足**基本的性能、隐私和安全标准** |
| 真正的诉求 | 让**用户参与决定**"你做出来的东西什么时候对他们的需求来说已经足够好了" |

#### Tip 8：Make Quality a Requirements Issue（p12）

> **原文要点**：系统的**范围（scope）和质量（quality）应当作为该系统需求的一部分来讨论**。
> **反直觉事实**：**"many users would rather use software with some rough edges today than wait a year for the shiny, bells-and-whistles version"**——许多用户宁愿今天就用一个有毛边的软件，也不愿等一年拿那个闪闪发光的完整版。
> 而且——**一年后他们需要的东西可能完全不同了**。
> **"Great software today is often preferable to the fantasy of perfect software tomorrow."**（今天的好软件，往往优于明天完美软件的幻想。）
> **配套机制**：早点给用户东西玩，他们的反馈**常常会把你引向更好的最终方案**（见 Topic 12 Tracer Bullets, p50）。

> [!warning] 边界条件（两边都要防）
> - 一边：**为了加新功能或"再把代码打磨一次"而忽略用户的这些要求，是不专业的。**
> - 另一边：**承诺不可能的时间表、为赶工期砍掉基本工程底线，同样是不专业的。**（"We're not advocating panic."）
> **何时没有选择**：起搏器、自动驾驶仪、会被广泛分发的底层库——**要求会更严格，你的选项更有限**。

#### Know When to Stop 知道何时停手（p12-p13）

编程**在某些方面像绘画**：
- 从空白画布和基本原料开始 → 用科学、艺术、手艺的组合决定做什么 → 勾出整体形状 → 画底层环境 → 填细节 → **不断退后一步用批判的眼光看** → 时不时你会**扔掉画布重来**。
- **但画家会告诉你：如果你不知道何时停止，所有辛苦都会毁掉。**
- **"If you add layer upon layer, detail over detail, the painting becomes lost in the paint."**（一层叠一层、细节压细节，画就迷失在颜料里了。）

> [!note] 行动指令
> **"Don't spoil a perfectly good program by overembellishment and overrefinement."**
> Move on, and let your code stand in its own right for a while. 它可能不完美。**别担心：它永远不可能是完美的。**

#### Challenges（p12-p13）

| Challenge | 思路拆解 |
|---|---|
| ① 看看你日常用的工具和操作系统，能找到证据表明这些组织/开发者**乐于发布明知不完美的软件**吗？作为用户，你宁愿：(1) 等他们修完所有 bug，(2) 用复杂软件但接受一些 bug，还是 (3) 选更简单的软件、缺陷更少？ | 这题逼你承认一个事实：**你和你的用户是双标的两端**。作为开发者你觉得"还不够好"，作为用户你**早已接受 (2) 甚至偏爱 (2)**。它同时引向 Topic 5 的结论——**质量是需求议题，所以必须让用户来选**。 |
| ② **模块化对交付的影响**：把一个紧耦合的单体块做到所需质量，与一个由**非常松耦合的模块或微服务**构成的系统相比，哪个花的时间更多/更少？各自优缺点？ | 分析框架：松耦合**并行度高、可独立达标、可分区降级** → 更快达到"每个模块各自 good enough"；代价是**分布式系统复杂度、接口契约、运维与一致性成本**。紧耦合则相反：**局部达标容易，全局达标难**。注意：作者**没有在这里给结论**，这题就是要你自己把 trade-off 摊开。 |
| ③ 你能想到**功能膨胀（feature bloat）**的流行软件吗？——包含远超你会用到的功能，**每个功能都引入更多 bug 与安全漏洞的机会**，还让你真正要用的功能**更难找到和管理**。你自己有掉进这个陷阱的危险吗？ | 三层：识别（外部例子）→ 机制（功能数 ↑ → 攻击面 ↑、认知负荷 ↑）→ **自省**（本项目/本人是否正在 feature bloat）。与 Topic 5 "Know When to Stop" 直接呼应。 |

---

### Topic 6：Your Knowledge Portfolio（p13）

> [!abstract] 本节主线
> 题词：*"An investment in knowledge always pays the best interest."* —— Benjamin Franklin。
> **核心矛盾**：你的知识和经验是**最重要的日常职业资产**，**但它们是有到期日的资产（expiring assets）**。
> **"Your ability to learn new things is your most important strategic asset."**（你学习新事物的能力，是你最重要的战略资产。）

> [!note] expiring asset 的定义（原书脚注，p14）
> 价值随时间递减的东西。例子：**一仓库香蕉**、**一张球赛门票**。
> 你的知识会**随着新技术、语言、环境被开发出来而过时**，市场力量的变化可能让你的经验**作废或不相干**。

#### 金融投资组合 ↔ 知识投资组合（五条准则，p13-p15）

| # | 金融投资准则 | 映射到知识投资 |
|---|---|---|
| 1 | **Serious investors invest regularly—as a habit.**（认真的人定期投资，形成习惯） | **定期投入**，哪怕量很小。**习惯和金额一样重要**；安排**固定的时间和地点，远离干扰** |
| 2 | **Diversification is the key to long-term success.**（分散是长期成功的关键） | **多元化**：知道的东西越多样，你越有价值。**基准线**是你当前所用技术的里里外外，**但不能止步于此**。别忘**非技术**领域的技能 |
| 3 | **Smart investors balance portfolios between conservative and high-risk, high-reward.** | **管理风险**：技术存在于"高风险高回报 ↔ 低风险低回报标准"的**光谱**上。**不要把全部技术鸡蛋放一个篮子** |
| 4 | **Investors try to buy low and sell high.** | **低买高卖**：在新技术流行**之前**学它，难如寻找被低估的股票，但回报同样可观。例子：**Java 刚推出、还无人知晓时学它是有风险的，但后来成为行业支柱时，早期采用者得到了丰厚回报** |
| 5 | **Portfolios should be reviewed and rebalanced periodically.** | **定期回顾与再平衡**：这个行业极度动态，**上个月还在查的热门技术现在可能已经凉透**；也许你该**复习那个很久没用的数据库技术**；也许**试试那个新语言能让你更好地占位那个新职位** |

#### Tip 9：Invest Regularly in Your Knowledge Portfolio（p15）

> **原文定位**：在所有准则中，**最重要的一条是最容易做到的那一条**——**定期投资**。
> **养成法**（原书明写）：这是一种**和任何其他技能一样可以学习的技能**。诀窍是**先强迫自己去做，直到形成习惯**。**Develop a routine which you follow until your brain internalizes it.**（养成一套惯例，坚持到大脑把它内化。）到那时，你会发现自己在**自动吸收新知识**。

#### Goals 七个具体目标（p15-p16，可直接照做）

| 目标 | 原书说明 |
|---|---|
| **每年至少学一门新语言** | 不同语言**用不同方式解决同样的问题**。学几种不同进路能**拓宽思维、避免陷在车辙里**。而且因为自由软件丰富，**学多种语言很容易** |
| **每月读一本技术书** | 网上有泛滥的短文和偶尔可靠的答案，但**要深度理解你需要长篇的书**。养成习惯后**每月一本**。掌握当前技术后，**分支出去学一些与本项目无关的技术** |
| **也读非技术书** | 记住：**计算机被人使用**——你在满足他们的需求；你和**人**一起工作、被**人**雇佣、被**人**黑。别忘了等式中的**人的一侧**（我们讽刺地称之为 soft skills，但**它们其实相当难掌握**） |
| **参加课程** | 本地或在线的大学课程，或者附近的展会/会议 |
| **参与本地用户组和 meetup** | **孤立对职业生涯是致命的**；了解公司外的人在做什么。**不要只是去听——要主动参与** |
| **尝试不同环境** | 只用 Windows → 花时间玩 Linux。只用 makefile + 编辑器 → 试试有前沿特性的高级 IDE，**反之亦然** |
| **保持与时俱进** | 阅读与你当前项目**不同的**技术的新闻和帖子。这是了解**别人正在经历什么、他们用什么行话**的好方法 |

> [!warning] 关键提醒：学了不用也算数
> **"It doesn't matter whether you ever use any of these technologies on a project, or even whether you put them on your resume."**
> **学习的过程本身会扩展你的思维**，为你打开新的可能性和新的做事方式。**思想的交叉授粉（cross-pollination）很重要**。
> 例子：熟悉面向对象 → 你会**用不同的方式写过程式程序**；理解函数式范式 → 你会**用不同的方式写面向对象代码**。

#### Opportunities for Learning 学习机会（p16-p17）

场景：你博览群书、紧跟领域最新进展，然后**有人问你一个问题，而你一点头绪都没有，并且坦然承认了**。

> **不要停在那里。把它当作一个个人挑战去找到答案。**
> 1. 四处问问（Ask around）
> 2. **搜索网络——学术部分也要搜，不只是消费级部分**（"the scholarly parts too, not just the consumer parts"）
> 3. 如果自己找不到答案，**找出谁能找到**
> 4. **Don't let it rest.**（别让它就这么搁着）
> 附加收益：和人交谈会帮你**建立个人网络**，你可能会**惊讶地发现顺带解决了其他不相关的问题**。
> **时间管理**：**Always have something to read in an otherwise dead moment.**（在原本会浪费的碎片时间总有东西可读。）等医生/牙医的时间是好机会——**但要自带电子阅读器**，否则你可能只能翻一本 1973 年关于巴布亚新几内亚的破文章。

#### Critical Thinking 批判性思考（p17-p18）

**为什么需要**：你需要确保投资组合里的知识是**准确的**，并且**不被厂商或媒体炒作所左右**。
**"Beware of the zealots who insist that their dogma provides the only answer"** —— 小心那些坚称自己的教义是唯一答案的狂热分子。
**商业主义的力量不可低估**：
- 搜索引擎把某条结果排在**第一**，**不代表它最匹配**——内容提供商**可以付费买置顶**。
- 书店把某本书摆在显眼位置，**不代表它是好书、甚至不代表它流行**——他们**可能被付费摆放**。

#### Tip 10：Critically Analyze What You Read and Hear（p17）

批判性思考本身是一整个学科，作者鼓励你去专门学习。这里给一个**起步工具箱（五个问题）**：

| 问题 | 说明 |
|---|---|
| **Ask the "Five Whys"（问五个为什么）** |  favorite consulting trick：问"为什么？"**至少五次**。得到答案后**再深挖一层**。像**一个（有礼貌的）四岁小孩**那样重复。这样你也许能**更接近根本原因** |
| **Who does this benefit?（这对谁有利？）** | 听起来愤世嫉俗，但 **follow the money（跟着钱走）** 是很有用的分析路径。别人/别的组织的收益，**可能与你的收益一致，也可能不一致** |
| **What's the context?（上下文是什么？）** | 一切都发生在它自己的上下文里，这就是 **"one size fits all" 方案常常不灵**的原因。看到鼓吹 "best practice" 的文章/书，好问题是：**"best for who?"**（对谁最好？）**前提是什么？短期和长期的后果是什么？** |
| **When or Where would this work?（何时/何处会奏效？）** | 在什么情况下？**是不是太晚了？太早了？**要**用二阶思维（second-order thinking）**：不只想到"接下来会发生什么"（一阶），还要想**"再之后会发生什么"** |
| **Why is this a problem?（为什么这是个问题？）** | 有**底层模型**吗？这个底层模型**是怎么运作的**？ |

> [!note] 结语
> 不幸的是，**现在已经很少有简单的答案了**。但凭借你**广泛的投资组合**，加上对技术文章洪流施加**一些批判性分析**，你**可以理解那些复杂的答案**。

#### Challenges（p18）

| Challenge | 思路拆解 |
|---|---|
| ① **本周开始学一门新语言**。一直用同一种老语言？试试 **Clojure, Elixir, Elm, F#, Go, Haskell, Python, R, ReasonML, Ruby, Rust, Scala, Swift, TypeScript**，或任何吸引你的 | 原书脚注点题：**"Never heard of any of these languages? Remember, knowledge is an expiring asset, and so is popular technology."**（一个都没听说过？记住，知识是会过期的资产，流行技术也是。）**第 1 版列出的热门新语言名单与这一版完全不同，你读到这行时大概又不一样了——这恰恰是持续学习的理由。** |
| ② **开始读一本新书（但先把这本读完！）**。如果你做的是**非常细节的实现和编码**，就去读**设计与架构**的书；如果你做的是**高层设计**，就去读**编码技巧**的书 | 原则：**补你的短板那一侧**，而不是重复强化你已经在做的那一层。 |
| ③ **走出去，和不参与你当前项目、或不在同一家公司的人聊技术**。在公司咖啡厅建立人脉，或去本地 meetup 找同好 | 对抗 Topic 6 明说的 "**Isolation can be deadly to your career**"。 |

---

### Topic 7：Communicate!（p19）

> [!abstract] 本节主线
> 题词：*"I believe that it is better to be looked over than it is to be overlooked."* —— Mae West（被"打量"总好过被"忽略"）。
> **核心判断**：拥有最好的想法、最好的代码、最 pragmatic 的思考，**如果不能与人沟通，终究是不育的（sterile）**。
> **"A good idea is an orphan without effective communication."**（没有有效沟通，好想法就是孤儿。）

**我们在哪些层面沟通**（原书列举）：开会（听与说）、与最终用户工作以理解需求、**写代码**（向机器传达意图 + 为后代开发者记录思考）、写提案与备忘录（申请与论证资源、报告状态、建议新方法）、以及每天在团队内**倡导想法、修改现有实践、提出新实践**。
**"A large part of our day is spent communicating, so we need to do it well."**

#### Tip 11：English is Just Another Programming Language（p20）

> **原文定位**：把英语（或你的母语）当作**又一门编程语言**。
> **写自然语言就像写代码一样**：**遵守 DRY 原则、ETC、自动化，等等**。（DRY 与 ETC 在第 2 章讨论。）

#### 沟通七要素（p20-p23，逐条展开）

| 要素 | 要点与可操作动作 |
|---|---|
| **Know Your Audience（了解受众）** | **"You're communicating only if you're conveying what you mean to convey—just talking isn't enough."** 只说不算沟通。我们都在会上见过开发极客用长篇独白讲某项晦涩技术的优点，**把市场副总裁的眼睛讲得发直**——那**不是沟通，只是说话，而且烦人**。（*annoy* 源自古法语 *enui*，也意为"使厌烦"。）<br>**同一件事对四种受众的四种说法**（原书例子：把远程监控系统改为用第三方消息代理分发状态通知）：<br>• **最终用户**：他们的系统现在能和其他用该代理的服务互操作<br>• **市场部**：可以用这个事实**促进销售**<br>• **开发与运维经理**：这部分的维护**现在是别人的问题了**<br>• **开发者**：可以得到**新 API 的经验**，甚至可能找到消息代理的新用法<br>**技巧**：**主动收集反馈**——别只等提问，要**问出来**；看**肢体语言和面部表情**。NLP 的前提假设之一：**"The meaning of your communication is the response you get."**（你沟通的意义，就是你所得到的回应。） |
| **Know What You Want to Say（知道你要说什么）** | 商务沟通最难的部分往往是**搞清到底要说什么**。小说家会**详细规划全书**，而写技术文档的人却常常乐于坐下、敲下 `1. Introduction` 然后**开始打脑子里冒出来的任何东西**。<br>**做法**：**Plan what you want to say. Write an outline.** 然后自问："**Does this communicate what I want to express to my audience in a way that works for them?**" 反复打磨直到答案为是。<br>**不止用于文档**：重要会议或与大客户的谈话前，**把想传达的要点草草记下**，并**准备几套把它讲出去的策略**。 |
| **Choose Your Moment（选择时机）** | 反面例子：**周五下午六点**，审计员来了一周，**老板的小孩住院，外面下大雨，回家通勤注定是噩梦**——这大概**不是**找她要笔记本内存升级的好时机。<br>**原理**：理解受众需要听什么 → **推导出他们的优先级是什么**。<br>**正面例子**：某经理刚因为源码丢失被她的老板骂了一顿 → 此刻她对"源码仓库"的想法**接受度最高**。<br>**"Make what you're saying relevant in time, as well as in content."**（让你说的话在时间上也相关，而不只是在内容上。）<br>**万能提问**："**Is this a good time to talk about…?**" |
| **Choose a Style（选择风格）** | 按受众调整：有人要**正式的"只讲事实"简报**，有人喜欢**先漫谈一阵再进入正题**。他们的**技能水平和经验**如何？专家？新手？需要**手把手**还是只要一个 **tl;dr**？**不确定就问。**<br>**记住你是沟通交易的一半**：如果对方说"我需要一段话描述某事"而你看不出**几页以内**怎么做到——**那就告诉他们**。**这种反馈本身也是一种沟通。** |
| **Make It Look Good（做得好看）** | **"Your ideas are important. They deserve a good-looking vehicle to convey them."**<br>太多开发者（和他们的经理）只关注内容。**Any chef will tell you that you can slave in the kitchen for hours only to ruin your efforts with poor presentation.**（在厨房累死累活几小时，却因摆盘糟糕毁掉一切。）<br>**今天没有任何借口产出难看的文档**。用 Markdown 或字处理软件都能做出漂亮输出，你只需学**几个基本命令**：用**样式表**保持一致性、学会设置**页眉页脚**、看软件自带的**样例文档**学风格与布局、**先自动后手工**检查拼写。<br>（原书幽默：**"After awl, their are spelling miss steaks that the chequer can knot ketch."** —— 这句本身就是"自动拼写检查抓不到的错误"的示范。） |
| **Involve Your Audience（让受众参与）** | **"the documents we produce end up being less important than the process we go through to produce them."**（产出的文档，常常不如产出它的过程重要。）<br>**尽可能让阅读者参与早期草稿**、**获取反馈、挖他们的脑子**。你会建立**良好的工作关系**，而且**很可能顺带产出更好的文档**。 |
| **Be a Listener（做个倾听者）** | **"There's one technique that you must use if you want people to listen to you: listen to them."**<br>即使你掌握全部信息、即使是你站在 20 个西装面前的正式会议——**如果你不听他们，他们就不会听你**。<br>**做法**：**通过提问鼓励人们说话**，或**请他们用自己的话复述讨论**。**把会议变成对话**，你的观点会更有效地传达。说不定你还能学到点东西。 |
| **Get Back to People（回复别人）** | 你问别人问题，对方不回你会觉得**不礼貌**。但你自己有多少次在收到邮件/备忘录后**没有回复**？<br>**Always respond to emails and voicemails, even if the response is simply "I'll get back to you later."**（永远回复邮件和语音留言，哪怕回复只是"我稍后回你"。）<br>**收益**：让人知情，会让他们**对偶尔的失误宽容得多**，并让他们觉得**你没忘记他们**。 |

#### Tip 12：It's Both What You Say and the Way You Say It（p22）

> **原文**：*"Unless you work in a vacuum, you need to be able to communicate. The more effective that communication, the more influential you become."*
> （除非你在真空中工作，否则你需要能够沟通。**沟通越有效，你的影响力越大。**）

#### Documentation 文档（p22-p23）

**现状批评**：开发者通常不太考虑文档。**最好的情况**是"不幸的必要"；**最坏的情况**被当作低优先级任务，**指望管理层在项目最后忘了它**。

**Pragmatic Programmers 的立场**：把文档**当作整体开发过程的内在组成部分**来拥抱。让写文档变容易的方法：**不重复劳动、不浪费时间、把文档放在手边——放在代码本身里**。事实上，**我们想把全部 pragmatic 原则同样应用到文档上**。

#### Tip 13：Build Documentation In, Don't Bolt It On（p23）

> **做法**：从源码注释生成好看的文档很容易；建议**给模块和导出函数加注释**，让其他开发者来用时有个台阶。
> **但（重要澄清）**：这**不代表**作者同意"每个函数、数据结构、类型声明都要有自己的注释"这种说法——**这种机械的注释写作实际上让代码更难维护：现在你改一次要更新两处**。

| 注释策略 | 规则 |
|---|---|
| **API / 模块 / 导出函数注释** | **要写**（可生成文档） |
| **非 API 的普通注释** | **只讨论 why**——为什么这么做、它的目的和目标是什么 |
| **解释 how 的注释** | **不要写**——**代码已经展示了怎么做，注释它是冗余的，而且违反 DRY 原则** |
| **注释最该记的东西** | 那些**无法在别处记录的项目要素**：**工程取舍、为什么做出这些决策、哪些备选方案被否决了**，等等 |

#### Summary 本章沟通清单（p23）

- [ ] Know what you want to say.（知道你要说什么）
- [ ] Know your audience.（了解受众）
- [ ] Choose your moment.（选择时机）
- [ ] Choose a style.（选择风格）
- [ ] Make it look good.（做得好看）
- [ ] Involve your audience.（让受众参与）
- [ ] Be a listener.（做个倾听者）
- [ ] Get back to people.（回复别人）
- [ ] **Keep code and documentation together.（把代码和文档放在一起）**

#### Online Communication 线上沟通（p25，独立小节）

**为什么同样适用**：我们说的书面沟通的一切，同样适用于 **email、社交媒体帖子、博客**等。**Email 尤其已经演化为公司沟通的支柱**——用来讨论合同、解决纠纷、**并作为法庭证据**。
**但奇怪的是**：那些**绝不会发出破旧纸质文件**的人，却乐于把**难看、语无伦次的邮件**甩到全世界。

**七条线上沟通 tip（原样保留）**：
- **Proofread before you hit SEND.**（点发送前先校对）
- Check your spelling and look for any accidental auto-correct mishaps.（检查拼写，找自动纠错的意外事故）
- Keep the format simple and clear.（格式简单清晰）
- **Keep quoting to a minimum. No one likes to receive back their own 100-line email with "I agree" tacked on.**（尽量少引用。没人喜欢收到自己那封 100 行的邮件被原样发回来，末尾加一句"我同意"）
- 引用他人邮件要**注明出处并内联引用**（而非作为附件）。社交媒体上引用同理。
- **Don't flame or act like a troll unless you want it to come back and haunt you later. If you wouldn't say it to someone's face, don't say it online.**
- **Check your list of recipients before sending.**（发送前检查收件人列表。"在部门邮件里骂老板却没发现老板在抄送列表里"已经成了老梗。**Better yet, don't criticize the boss over email.**）
- 总原则：**"As countless large corporations and politicians have discovered, email and social media posts are forever."**（邮件和社媒帖子是永久的。）

#### Challenges（p24）

| Challenge | 思路拆解 |
|---|---|
| ① 有几本讲团队内沟通的好书，包括 **《The Mythical Man-Month》[Bro96]**、**《Peopleware: Productive Projects and Teams》[DL13]**。在接下来 **18 个月**里务必读一读。另外 **《Dinosaur Brains: Dealing with All Those Impossible People at Work》[BR89]** 讨论我们所有人带进工作环境的情绪包袱 | 这题不是"推荐书单"，而是在说：**沟通能力主要不在技术书里**，而在组织行为与心理学的书里。《Dinosaur Brains》被点名的理由很实在——**沟通失败的根源常常是对方的（和你自己的）情绪包袱**，不是逻辑。 |
| ② 下次你要做演示、或写一份倡导某个立场的备忘录时，**在动笔之前先过一遍本节的这些建议**。**显式地**指出受众是谁、你需要传达什么。合适的话，**事后和受众聊聊**，看看你对他们需求的判断是否准确 | 关键动作是 **"explicitly identify"** —— 写下来，别在脑子里过。事后的校准环节（**feedback loop**）才是把一次性输出变成能力提升的部分，呼应 "The meaning of your communication is the response you get"。 |

## 第 2 章 A Pragmatic Approach（p48 / 书页 p27）

> [!abstract] 本章主线
> 有一类提示与技巧**适用于软件开发的各个层面**、几乎具有公理性，但它们很少被单独写下来——你只在关于设计、项目管理或编码的讨论里看到它们的零星句子。本章把这些想法聚到一起。
> **本章第一 Topic（The Essence of Good Design）是全书的心脏，其余一切都由它推导出来。**
> 本章含 **Tip 14 - Tip 24**（Tip 14 ETC、Tip 15 DRY、Tip 16 Make It Easy to Reuse、Tip 17 Eliminate Effects Between Unrelated Things、Tip 18 There Are No Final Decisions、Tip 19 Forgo Following Fads…）。

> [!tip] 章节引言中的两两配对关系（p48，复习时按对记）
> - **DRY ↔ Orthogonality**：DRY 警告你**不要把知识重复散布在整个系统**；Orthogonality 警告你**不要把任何一块知识拆分到多个组件**。
> - **Tracer Bullets ↔ Prototypes**：曳光弹是"**同时收集需求、测试设计、实现代码**"的开发风格；原型则是**在全力投入之前测试架构、算法、接口和想法**。
> - **Reversibility** 单独一组：让项目**与变化的环境隔离**。

---

### Topic 8：The Essence of Good Design（p28）

> [!abstract] 本节主线
> 世上满是大师和专家，急切地传授"如何设计软件"的智慧：缩写词、清单（似乎**偏爱五个条目**）、模式、图、视频、演讲，以及（互联网嘛）大概还有**用现代舞解释迪米特法则**的酷炫系列。
> 作者坦承自己"也犯了同样的罪"，但想**补赎**——讲一件他们**相当晚才弄明白**的事。

#### Tip 14：Good Design Is Easier to Change Than Bad Design（p28）

> **原文**：*"A thing is well designed if it adapts to the people who use it. For code, that means it must adapt by changing. So we believe in the **ETC principle: Easier to Change**. ETC. That's it."*
>
> **最强断言**：**"As far as we can tell, every design principle out there is a special case of ETC."**（据我们所知，世上每一个设计原则都是 ETC 的一个特例。）

| 设计原则 | 为什么它成立 → 归约到 ETC |
|---|---|
| **解耦（decoupling）** | 因为**隔离关注点**让每一部分**更容易改变** → ETC |
| **单一职责原则（SRP）** | 因为**需求的变化只映射到一个模块的变化** → ETC |
| **命名（naming）** | 因为好名字让代码**更容易读**，而**你必须读它才能改它** → **ETC!** |

> [!warning] ETC is a Value, Not a Rule（**20 周年版新增概念，必考**）
> **Values 是帮你做决策的东西**：我该做这个还是那个？
> ETC **不是一条规则**，而是**一个价值观（value）**——它是一个**向导**，帮你**在路径之间做选择**。
> 应当像其他价值观一样，**漂浮在你的意识思维之后，微妙地把你推向正确的方向**（*"floating just behind your conscious thought, subtly nudging you in the right direction"*）。

#### 怎么把 ETC 变成本能（p28-p29）

**阶段一：刻意强化（initial conscious reinforcement）**
- 你可能需要花**大约一周**时间，
- **刻意地问自己**："**did the thing I just did make the overall system easier or harder to change?**"（我刚做的这件事，是让整个系统更容易改变还是更难改变？）
- **触发时机（原书三个）**：
  1. **当你保存文件时**（when you save a file）
  2. **当你写一个测试时**（when you write a test）
  3. **当你修一个 bug 时**（when you fix a bug）

**ETC 的隐含前提及其补救（重要）**

> [!question] ETC 的隐含前提是什么？猜错了怎么办？
> ETC 隐含一个前提：**人能够判断多条路径中哪一条将来更容易改变**。
> 作者的态度：多数时候常识是对的，你可以做**有根据的猜测（educated guess）**。
> **但有时你毫无头绪。那也没关系（That's OK）。此时作者给两条出路：**

| 出路 | 具体做法 |
|---|---|
| **① 退到终极的"易改"路径：让代码可替换** | 既然你不确定变化会是什么形态，那就**让你写的东西可被替换（replaceable）**。这样无论未来发生什么，这块代码**都不会成为路障**。这听起来极端，但**其实这就是你平时就该做的事**——本质上就是**保持代码解耦且有内聚性** |
| **② 把它当作培养直觉的方法** | 在**工程日记本（engineering day book）**里记下这个情境：**你有哪些选择、以及对变化的一些猜测**；**在源码里留一个标签**。然后，**将来这段代码不得不改的时候**，你就能**回头给自己反馈**。这会在你下次遇到类似岔路时帮上忙 |

> [!note] 收尾断言
> **"The rest of the sections in this chapter have specific ideas on design, but all are motivated by this one principle."**（本章其余各节是关于设计的具体想法，但**全部都由这唯一的原则驱动**。）

#### Challenges（p29-p30）

| Challenge | 思路拆解 |
|---|---|
| ① **想一个你常用的设计原则。它的目的是让东西易于改变吗？** | 这就是在练"归约到 ETC"。拿 SOLID、KISS、YAGNI、Law of Demeter 逐个归约一遍能归的，归不了的（如"性能"）就说明**它本身不是设计原则而是约束**。 |
| ② 想想**语言和编程范式（OO、FP、Reactive 等）**。在帮你写出 ETC 代码方面，有没有哪个有**大的加分项或大的减分项**？有没有哪个两者都有？**编码时你能做什么来消除减分项、强化加分项？** | 典型分析：FP 的不可变数据 → **加分（改动的爆炸半径小）**；OO 的继承层级 → **减分（改基类波及子类，见 Topic 31 Inheritance Tax）**；Reactive → 加分（时间解耦）但减分（调试难）。"能做什么"这一问才是重点：**用组合替继承、把副作用隔离在边界**。 |
| ③ **许多编辑器支持在保存文件时运行命令**（内置或扩展）。**让你的编辑器每次保存时弹出一个 "ETC?" 提示**，用它作为线索去思考你刚写的代码——**它容易改变吗？** | 这是把 ETC 从"价值观"变成"物理触发器"的具体做法。原书脚注的幽默：**"Or, perhaps, to keep your sanity, every 10th time…"**（或者，为了保持你的理智，每第 10 次弹一次……） |

---

### Topic 9：DRY—The Evils of Duplication（p30）

> [!abstract] 本节主线
> 开场梗：**给计算机两个互相矛盾的知识，是 Kirk 船长（James T. Kirk）瘫痪暴走人工智能的首选方法。** 不幸的是，同一个原则在搞垮你的代码方面同样有效。
> **程序员的工作就是收集、组织、维护和驾驭知识**：在规格里记录知识、在运行的 code 里让它活起来、用它提供测试所需的检查。

#### 为什么维护是常态而不是阶段（p30）

| 常见误解 | 作者的纠正 |
|---|---|
| 维护**从应用发布时开始** | 错。**"Programmers are constantly in maintenance mode."** |
| 维护 = 修 bug + 加功能 | 不完整。我们的**理解每天都在变**；**新需求在我们埋头做项目时到达、已有需求在演化**；环境也可能变 |
| 维护是一项**离散的活动** | 错。**"maintenance is not a discrete activity, but a routine part of the entire development process."** |

**知识不稳定的四个来源（原书列举）**：① 与客户开会后你对需求的理解变了；② 政府改了法规、某些业务逻辑过时；③ 测试表明所选算法行不通；④ 环境变化。

#### Tip 15：DRY—Don't Repeat Yourself（p31）

> **完整表述（务必背全句）**：
> **"Every piece of knowledge must have a single, unambiguous, authoritative representation within a system."**
> （每一条知识，在系统内必须有**单一的、无歧义的、权威的**表示。）
>
> **为什么**：**"It isn't a question of whether you'll remember: it's a question of when you'll forget."**
> （这不是"你会不会记得"的问题，而是"你什么时候会忘记"的问题。）
> **地位**：**"one of the most important tools in the Pragmatic Programmer's tool box."**

#### DRY Is More Than Code（p31）—— 20 周年版的自我纠错

> [!warning] 作者承认第 1 版没讲清楚（必须记住这段）
> **"In the first edition of this book we did a poor job of explaining just what we meant by Don't Repeat Yourself. Many people took it to refer to code only: they thought that DRY means 'don't copy-and-paste lines of source.'"**
> 作者的评价：**"That is part of DRY, but it's a tiny and fairly trivial part."**（那是 DRY 的一部分，但是**极小且相当琐碎**的一部分。）
>
> **DRY 真正关于什么**：**知识的重复、意图的重复**。它是关于**用两处、可能以两种完全不同的方式，表达同一件事**。

**DRY 的"酸性测试"（acid test，可直接用来判断）**：
> 当代码中**某个单一的方面**必须改变时，你是否发现自己**要在多处、以多种不同格式**做这个改动？
> 你是不是得**同时改代码和文档**？或者**同时改数据库 schema 和承载它的结构体**？或者……？
> **如果答案是"是"——你的代码就不是 DRY 的。**

#### Duplication in Code 代码中的重复（p32-p34）

原书的例子（先自己找"至少三处"重复）：

```ruby
def print_balance(account)
  printf "Debits:  %10.2f\n", account.debits
  printf "Credits: %10.2f\n", account.credits
  if account.fees < 0
    printf "Fees:    %10.2f-\n", -account.fees
  else
    printf "Fees:    %10.2f\n", account.fees
  end
  printf "         ———-\n"
  if account.balance < 0
    printf "Balance: %10.2f-\n", -account.balance
  else
    printf "Balance: %10.2f\n", account.balance
  end
end
```

> [!note] 原书提醒
> 先忽略"用浮点数存货币"这个新手错误（作者自己点出来了），只找重复。

**重复 1：负数处理的复制粘贴** → 抽出一个函数：

```ruby
def format_amount(value)
  result = sprintf("%10.2f", value.abs)
  if value < 0
    result + "-"
  else
    result + " "
  end
end

def print_balance(account)
  printf "Debits:  %10.2f\n", account.debits
  printf "Credits: %10.2f\n", account.credits
  printf "Fees:    %s\n",     format_amount(account.fees)
  printf "         ———-\n"
  printf "Balance: %s\n",     format_amount(account.balance)
end
```

**重复 2：所有 printf 里重复的字段宽度 `%10.2f`** → 与其引入常量传进去，**不如直接用已有的函数**：

```ruby
def format_amount(value)
  result = sprintf("%10.2f", value.abs)
  if value < 0
    result + "-"
  else
    result + " "
  end
end

def print_balance(account)
  printf "Debits:  %s\n", format_amount(account.debits)
  printf "Credits: %s\n", format_amount(account.credits)
  printf "Fees:    %s\n", format_amount(account.fees)
  printf "         ———-\n"
  printf "Balance: %s\n", format_amount(account.balance)
end
```

**重复 3：标签与数字之间的空格格式** —— 客户要求标签和数字之间多加一个空格，**你得改 5 行** → 再抽一层：

```ruby
def format_amount(value)
  result = sprintf("%10.2f", value.abs)
  if value < 0
    result + "-"
  else
    result + " "
  end
end

def print_line(label, value)
  printf "%-9s%s\n", label, value
end

def report_line(label, amount)
  print_line(label + ":", format_amount(amount))
end

def print_balance(account)
  report_line("Debits",  account.debits)
  report_line("Credits", account.credits)
  report_line("Fees",    account.fees)
  print_line("",         "———-")
  report_line("Balance", account.balance)
end
```

**收敛效果**：改金额格式 → 只改 `format_amount`；改标签格式 → 只改 `report_line`。

> [!warning] 残留的隐式 DRY 违规（作者自己点出，别以为是完美的）
> **分隔线里的连字符个数与金额字段宽度相关**，但**并不精确匹配**——它**目前短一个字符**，所以**尾部的负号会伸出列外**。
> 作者的判断：**这是客户的意图，它与"金额的实际格式化"是不同的意图。** → 所以**不强行合并**。
> **这正说明 DRY 的判据是"意图/知识"而不是"字符"。**

#### Not All Code Duplication Is Knowledge Duplication（p34）—— 最容易搞错的一条

场景：在线葡萄酒订购应用，采集并校验用户**年龄（age）**和**订购数量（quantity）**。站点所有者说：**两者都应是数字，且都大于零**。于是：

```ruby
def validate_age(value):
    validate_type(value, :integer)
    validate_min_integer(value, 0)

def validate_quantity(value):
    validate_type(value, :integer)
    validate_min_integer(value, 0)
```

Code review 时，"万事通"打回这段代码，声称**这是 DRY 违规：两个函数体一样**。

> [!note] 作者的裁决（必背）
> **"They are wrong. The code is the same, but the knowledge they represent is different."**
> 两个函数验证的是**两件不同的事**，只是**恰好有相同的规则**。
> **"That's a coincidence, not a duplication."**（那是巧合，不是重复。）

#### Duplication in Documentation 文档中的重复（p34-p35）

"你应该给所有函数写注释" —— 作者称之为 **"this insanity"（这种疯狂）**，产物如下：

```ruby
# Calculate the fees for this account.
#
# * Each returned check costs $20
# * If the account is in overdraft for more than 3 days,
#   charge $10 for each day
# * If the average account balance is greater that $2,000
#   reduce the fees by 50%
def fees(a)
  f = 0
  if a.returned_check_count > 0
    f += 20 * a.returned_check_count
  end
  if a.overdraft_days > 3
    f += 10*a.overdraft_days
  end
  if a.average_balance > 2_000
    f /= 2
  end
  f
end
```

**问题**：这个函数的**意图被给了两遍**——注释一遍、代码一遍。客户改一笔费用，我们得**改两处**。
**"Given time, we can pretty much guarantee the comment and the code will get out of step."**（只要给时间，我们几乎可以保证注释和代码会脱节。）

**作者的替代方案**：问自己"这段注释给代码增加了什么？"——从我们看，**它只是在弥补糟糕的命名和排版**。那就直接这样：

```ruby
def calculate_account_fees(account)
  fees  = 20 * account.returned_check_count
  fees += 10 * account.overdraft_days
  if account.overdraft_days > 3
    fees /= 2                            if account.average_balance > 2_000
    fees
  end
end
```

> **"The name says what it does, and if someone needs details, they're laid out in the source. That's DRY!"**

> [!warning] 语料标注：此处原文排版可疑
> 原书 p35 这段重构后的代码，缩进与 `if` 块的配对关系在语料中显得错乱（`if account.overdraft_days > 3` 块内先写 `fees /= 2 if account.average_balance > 2_000` 再 `fees`，而对照 p34 的原始版本，半价折扣的条件应是 `average_balance > 2_000`，天数条件应是 `> 3`）。**笔记按语料原样保留，不做修正**；复习时以"**名字说明做什么 + 细节就在源码里**"这一结论为准，不要照抄这段代码的缩进。

#### DRY Violations in Data 数据中的 DRY 违规（p35-p36）

```java
class Line {
  Point  start;
  Point  end;
  double length;
};
```

**初看合理**：线显然有起点和终点，且总有长度（哪怕为零）。**但这里有重复**：**长度由起点和终点定义**——改任一端点，长度就变。

**更好的做法——改为计算字段**：

```java
class Line {
  Point  start;
  Point  end;
  double length() { return start.distanceTo(end); }
};
```

**允许为了性能违反 DRY，但要局部化**（原书明说）：

```java
class Line {
  private double length;
  private Point  start;
  private Point  end;

  public Line(Point start, Point end) {
    this.start = start;
    this.end   = end;
    calculateLength();
  }
  // public
  void setStart(Point p) { this.start = p; calculateLength(); }
  void setEnd(Point p)   { this.end   = p; calculateLength(); }
  Point getStart()       { return start; }
  Point getEnd()         { return end;   }
  double getLength()     { return length; }
  private void calculateLength() {
    this.length  = start.distanceTo(end);
  }
};
```

> [!note] 关键约束
> **"The trick is to localize the impact. The violation is not exposed to the outside world: only the methods within the class have to worry about keeping things straight."**
> （诀窍是**把影响局部化**。**这个违规不暴露给外部世界**：只有**类内部的方法**需要操心保持一致。）
>
> **配套原则**：**"whenever a module exposes a data structure, you're coupling all the code that uses that structure to the implementation of that module. Where possible, always use accessor functions to read and write the attributes of objects."**
> 这对应 Meyer 的 **Uniform Access 原则**（*Object-Oriented Software Construction* [Mey97]）：
> **"All services offered by a module should be available through a uniform notation, which does not betray whether they are implemented through storage or through computation."**
> （模块提供的所有服务都应通过**统一的表示法**提供，且**不泄露它们是通过存储还是通过计算实现的**。）

#### Representational Duplication 表示性重复（p36-p38）

**成因**：你的代码与外部世界接口——通过 API 接其他库、通过远程调用接其他服务、外部数据源等。**几乎每接一次，你就引入某种 DRY 违规**：你的代码必须持有**同样存在于外部事物中的知识**（API、schema、错误码含义……）。
**"This duplication is inevitable, but can be mitigated."**（这种重复不可避免，但**可以被缓解**。）

| 重复类型 | 缓解策略 |
|---|---|
| **内部 API 之间** | 找能让你用**某种中性格式**描述 API 的工具。这类工具通常能生成**文档、mock API、功能测试、以及多种语言的 API 客户端**。**理想情况**是工具把所有 API 存进**中央仓库**，允许**跨团队共享** |
| **外部 API 之间** | 越来越多的公开 API 用 **OpenAPI**（https://github.com/OAI/OpenAPI-Specification）之类做形式化描述 → 你可以**把 API spec 导入本地 API 工具**，更可靠地集成。**找不到规范时，考虑自己写一个并发布**——不仅别人会觉得有用，**你甚至可能得到帮助来维护它** |
| **与数据源之间** | 许多数据源允许你对 schema **做内省（introspect）** → 与其手写存放这些数据的代码，**不如直接从 schema 生成容器**。许多持久化框架会替你干这活。<br>**作者更偏好的另一个选项**：**不要写把外部数据表示为固定结构（struct/class 实例）的代码，而是把它塞进 key/value 数据结构**（你的语言可能叫 **map / hash / dictionary / 甚至 object**）。<br>**但单独这样做有风险**：**你失去了"确切知道自己在处理什么数据"的安全感** → 所以加**第二层**：**一个简单的表驱动（table-driven）验证套件**，校验你建出来的 map **至少包含**你需要的数据、且**格式正确**。你的 API 文档工具也许能生成它 |

#### Interdeveloper Duplication 开发者之间的重复（p37-p38）

> [!warning] 最难检测的一种重复
> **"Perhaps the hardest type of duplication to detect and handle occurs between different developers on a project."**
> **整块功能可能被无意重复，而且这种重复可能多年不被发现**，导致维护问题。
> **真实案例**：**美国某州的政府计算机系统为 Y2K 合规性做审计，审计查出超过 10,000 个程序，每个都含有各自不同版本的社会安全号码（SSN）校验代码。**

| 层级 | 应对 |
|---|---|
| **高层** | 建立**强大、紧密团结、沟通良好**的团队 |
| **模块层（更阴险）** | **那些不属于任何明显职责范围的、被普遍需要的功能或数据，会被反复实现很多遍** |

**作者给出的具体做法**：
1. **鼓励开发者之间积极频繁的沟通**
2. 也许跑一个**每日 scrum 站会**
3. 建立论坛（如 **Slack channels**）讨论共性问题——**非侵入式**的沟通方式，**即使跨多个办公地点**，且**保留所有说过内容的永久历史**
4. **指定一名团队成员担任项目图书管理员（project librarian）**，职责是**促进知识交换**
5. 在源码树里**设一个中央位置**，存放**工具例程和脚本**
6. **务必去读别人的源码和文档**——非正式地，或在 code review 中
7. **"You're not snooping—you're learning from them."**（你不是在偷窥——你是在向他们学习。）**而且访问是相互的**——**别人翻（pawing?）你的代码时你也别别扭**

#### Tip 16：Make It Easy to Reuse（p38）

> **原文要点**：你要做的是**培育一种环境**，在其中**找到并复用已有东西比你自己的写更容易**。
> **"If it isn't easy, people won't do it. And if you fail to reuse, you risk duplicating knowledge."**
> （如果这不容易，人们就不会做。**而如果你复用失败，你就在冒重复知识的风险。**）

---

### Topic 10：Orthogonality（p39）

> [!abstract] 本节主线
> **"Orthogonality is a critical concept if you want to produce systems that are easy to design, build, test, and extend."**
> 但这个概念**很少被直接教授**——它常常是你学到的其他各种方法与技术的**隐含特性**。**"This is a mistake."**
> **一旦你学会直接应用正交性原则，你会立刻注意到你产出的系统质量有改善。**

#### What Is Orthogonality?（p39）

- **几何来源**：两条线**成直角相交**（如坐标轴）就是正交的。
- **向量意义**：两条线**相互独立**。图上 **1 号点往北移动，不改变它向东或向西多远**；**2 号点向东移动，不向北也不向南**。
- **计算中的含义**：表示**一种独立性或解耦**。**"Two or more things are orthogonal if changes in one do not affect any of the others."**
- **典型例子**：设计良好的系统里，**数据库代码与用户界面正交**——你可以**改界面而不影响数据库**，也可以**换数据库而不改界面**。

#### A Nonorthogonal System 反例：直升机（p39-p40）

大峡谷直升机游览，飞行员（"显然犯了午饭吃鱼的错误"）突然呻吟并昏倒。幸好他让你悬停在 **100 英尺**高度。你前一晚恰好读过维基百科，知道直升机**四个基本操控**：
- **cyclic（周期变距杆）**：右手握的杆，往哪推直升机就往哪动
- **collective pitch lever（总距杆）**：左手握，上拉则增大所有桨叶的桨距，产生升力
- **throttle（油门）**：在总距杆末端
- **两个脚蹬**：改变尾桨推力，帮助转向

**你以为**："简单！轻轻放低总距杆就能优雅降落，成为英雄。"
**实际**：机头下坠，你开始**向左螺旋下坠**。你发现你在飞一个**每个控制输入都有二次效应的系统**：
- 放低左手杆 → 需要**给右手杆加补偿性的后拉**，并**踩右脚蹬**
- 而**这些改动又各自影响所有其他控制**
- 结果：你在玩一个**复杂得不可思议**的系统，**每个变化都冲击所有其他输入**。工作量大得惊人：手脚不停地在动，试图平衡所有相互作用的力。

> [!note] 结论句
> **"Helicopter controls are decidedly not orthogonal."**
> （顺带作者的玩笑："**And, if you're a helicopter pilot, don't eat the fish…**"）

#### Tip 17：Eliminate Effects Between Unrelated Things（p40）

> **原文**：我们要设计**自包含（self-contained）**的组件：**独立的**、**有单一且定义良好的目的**（Yourdon 与 Constantine 在 *Structured Design: Fundamentals of a Discipline of Computer Program and Systems Design* [YC79] 中称之为 **cohesion / 内聚**）。
> **"When components are isolated from one another, you know that you can change one without having to worry about the rest. As long as you don't change that component's external interfaces, you can be confident that you won't cause problems that ripple through the entire system."**
> **前提**：**"When components of any system are highly interdependent, there is no such thing as a local fix."**（当系统的组件高度相互依赖时，**根本不存在"局部修复"这回事**。）

#### Gain Productivity 提升生产力（p40-p42）

| 收益 | 说明 |
|---|---|
| **变更被局部化** | 开发时间和测试时间都减少。写**相对小的自包含组件**比写一大块代码容易。简单组件可以**设计、编码、测试、然后忘掉**——加新代码时**不需要不停改已有代码** |
| **促进复用** | 如果组件有**具体、定义良好的职责**，它们**可以被原实现者未曾设想的方式**与新组件组合。**系统耦合越松，越容易重新配置和重新工程化** |
| **组合的乘法效应（相当微妙的一条）** | 假设一个组件做 **M 件**不同的事，另一个做 **N 件**。**如果它们正交，组合后结果能做 M × N 件事**。**如果不正交，就会有重叠，结果能做的不到的 M×N**。<br>**"You get more functionality per unit effort by combining orthogonal components."** |

#### Reduce Risk 降低风险（p42）

- **染病的段落被隔离**：某个模块生病了，**不太可能把症状扩散到系统其余部分**；也**更容易把它切下来，移植进新的健康的东西**
- **系统不那么脆弱**：对某区域做小改动/小修复，**你产生的问题会被限制在该区域**
- **正交系统大概会被测试得更好**，因为**对它的组件设计和运行测试更容易**
- **你不会被某个特定厂商、产品或平台绑得那么紧**，因为**这些第三方组件的接口被隔离在整体开发的较小部分**

#### Design 设计层面（p42-p43）

多数开发者熟悉设计正交系统的需要，尽管他们可能用 **modular（模块化）、component-based（基于组件）、layered（分层）** 这些词来描述。
系统应由**一组协作的模块**组成，**每个模块实现独立于其他模块的功能**。有时这些组件被组织成**层（layers）**，每层提供一个抽象级别。

> [!info] 建议复习原书图表：第 42 页 - 分层示意图
> 该图自下而上列出：**Standard Libraries → Application Framework → User Interface → Container Services → Business Logic → Authorization → Database Access**（按原书竖排顺序）。
> 核心结论：**每一层只使用它下面各层提供的抽象** → 你**在改变底层实现时有很大的灵活性**，且**分层降低了模块间依赖失控的风险**。

**正交设计的简易测试（原书明写）**：
> 一旦你把组件映射出来，问自己：**"If I dramatically change the requirements behind a particular function, how many modules are affected?"**
> **在正交系统中，答案应该是"一个"。**
> 例：**移动 GUI 面板上的一个按钮，不应该要求改数据库 schema**；**加上下文相关帮助，不应该改动计费子系统**。

> [!warning] 原书自己给这条测试打的补丁（p42 脚注，别当成绝对真理）
> **"In reality, this is naive. Unless you are remarkably lucky, most real-world requirements changes will affect multiple functions in the system."**
> 补救说法：**如果你按"功能"来分析这次变更，那么每一个功能性的变更理想上仍应只影响一个模块。**

**供暖工厂监控系统的例子**：原需求要 **GUI**，后改为**增加供工程师监控关键值的移动界面**。在正交设计的系统中，你**只需改那些与用户界面关联的模块**——控制工厂的底层逻辑**保持不变**。事实上，**如果系统结构得当，你应该能用同一套底层代码库同时支持两种界面**。

**另一个自测问题**：**你的设计与现实世界的变化解耦得如何？**
- 你在用**电话号码**作为客户标识符吗？**电话公司重新分配区号时会怎样？**
- **邮政编码、社会安全号码/政府 ID、电子邮件地址、域名**——全部是**你无法控制的外部标识符**，**随时可能以任何理由变更**。
- **"Don't rely on the properties of things you can't control."**

#### Toolkits and Libraries 工具包与库（p43）

选技术时要小心**保持系统的正交性**。引入工具包（或甚至团队其他成员的库）时问自己：**它是否把本不该有的改动强加给你的代码？**

| 判断 | 例子 |
|---|---|
| **正交** | 一个对象持久化方案是**透明的（transparent）** → 正交 |
| **不正交** | 它**要求你以特殊方式创建或访问对象** → 不正交 |
| **副带收益** | **把这类细节与你的代码隔离**，还有个好处：**将来换厂商更容易** |

**EJB 的例子**：在多数面向事务的系统中，应用代码必须**划定每个事务的开始和结束**。而在 EJB 中，这个信息**以声明方式表达为注解（annotations）**，**放在做实际工作的方法之外**。于是**同一份应用代码可以在不同的 EJB 事务环境中运行而无需改动**。
**作者的评价**：在某种意义上，**EJB 是 Decorator 模式的一个例子**——**给事物添加功能而不改变它们**。这种编程风格**几乎在所有编程语言里都能用**，**不一定需要框架或库**，**只需要一点编程时的自律**。

#### Coding 编码层面（p43-p44）：维持正交的四条技术

| 技术 | 说明 |
|---|---|
| **Keep your code decoupled（保持解耦）** | 写 **"shy code"（害羞的代码）**——**不向其他模块暴露任何不必要的东西**、**不依赖其他模块的实现**。试试 **Law of Demeter**（见 Topic 28, Decoupling, p130）。<br>**如果你需要改变一个对象的状态，让那个对象自己去做。** 这样你的代码**与对方的实现保持隔离**，并**增加你保持正交的机会** |
| **Avoid global data（避免全局数据）** | **每次你的代码引用全局数据，它就把自己绑到了共享该数据的其他组件上。** 即使是**你打算只读的全局变量也会惹麻烦**（例如：**如果你突然需要把代码改成多线程**）。<br>**一般原则**：**把所需的上下文显式地传入模块**，代码更易理解和维护。OO 应用中上下文常作为**构造器参数**传入；其他代码里可以**创建包含上下文的结构并传递其引用**。<br>**Singleton 警告**：*Design Patterns* [GHJV95] 的 Singleton 模式确保某类只有一个实例。**许多人把这些单例对象当作一种全局变量使用**（尤其在**Java 这种本身不支持全局概念的语言**里）。**小心单例——它们同样会导致不必要的耦合** |
| **Avoid similar functions（避免相似函数）** | 你常会遇到一组看起来相似的函数——**开头和结尾共享公共代码，但各自有不同的中心算法**。**重复代码是结构性问题的症状。** 去看 *Design Patterns* 里的 **Strategy 模式**，有更好的实现 |
| **持续批判 + 重构** | 养成**持续批判自己代码**的习惯，寻找**重组以改善结构和正交性**的机会。这个过程叫 **重构（refactoring）**，重要到作者单开一节（Topic 40, p209） |

#### Testing 测试层面（p44-p45）

- 正交设计实现的系统**更容易测试**：组件间的交互**被形式化且受限** → **更多的系统测试可以在单个模块级别完成**。**单元测试的规格说明和执行都比集成测试容易得多**。建议**作为常规构建过程的一部分自动执行**（Topic 41, Test to Code, p214）。
- **写单元测试本身就是一次正交性检验**：
  > **"What does it take to get a unit test to build and run? Do you have to import a large percentage of the rest of the system's code? If so, you've found a module that is not well decoupled from the rest of the system."**
- **修 bug 时也是评估正交性的好时机**：修复有多局部？你只改一个模块，还是改动**散落在整个系统**？你做了改动后，是**修好了一切**，还是**其他问题神秘地冒出来**？
  - **自动化建议**：如果你用版本控制系统（读过 Topic 19, Version Control, p84 之后你会用的），**在测试后把 bug 修复签回时打上 tag**。然后你可以**跑月度报告，分析每个 bug 修复所影响的源文件数量的趋势**。

#### Documentation 文档层面（p45）

正交性**也适用于文档**。两个轴是**内容（content）与表现（presentation）**。
真正正交的文档：**你应该能在不改变内容的前提下大幅改变外观**。
- 字处理软件提供**样式表和宏**帮忙。
- **作者个人偏好**：用 **Markdown** 这类标记系统——**写作时只关注内容，把表现交给渲染工具**。

> [!info] 原书脚注（p45）
> **"In fact, this book is written in Markdown, and typeset directly from the Markdown source."**（事实上，本书就是用 Markdown 写的，并直接从 Markdown 源码排版。）

#### Living with Orthogonality（p45）

> **DRY 与 Orthogonality 的分工（必背对比）**：
> - **DRY**：最小化系统**内部**的**重复**
> - **Orthogonality**：减少系统**组件之间**的**相互依赖**
>
> **"if you use the principle of orthogonality, combined closely with the DRY principle, you'll find that the systems you develop are more flexible, more understandable, and easier to debug, test, and maintain."**

**诊断信号**：如果你被带进一个项目，那里**人们拼命挣扎着做改动，而且每个改动似乎都会引发另外四处出错**——**想想那个直升机的噩梦**。这个项目**大概没有正交地设计和编码**。**是时候重构了。**

#### Challenges（p45-p46）

| Challenge | 思路拆解 |
|---|---|
| ① **对比带 GUI 的工具 vs 在 shell 提示符下使用的小而可组合的命令行工具**：哪一组**更正交**，为什么？哪一组**对它被设计出来的那个目的而言**更容易用？哪一组**更容易与其他工具组合**以应对新挑战？哪一组**更容易学**？ | 这是 Unix 哲学题。命令行小工具 **M×N 组合性更强（更正交）**，但**单一用途的易用性和学习曲线**上 GUI 更友好。四问分别指向：正交性 / 单任务易用性 / 可组合性 / 可学性——**正交 ≠ 易用**，这是题目的核心反差点。 |
| ② **C++ 支持多继承，Java 允许一个类实现多个接口，Ruby 有 mixins。使用这些机制对正交性有什么影响？多继承与多接口在影响上有差别吗？用委托（delegation）与用继承之间有差别吗？** | 分析方向：多继承**把多个父类的实现细节一起带进来 → 正交性受损**；多接口只引入**契约**不引入实现 → 影响小得多；**委托优于继承**的理由正在于**它只耦合接口不耦合实现**。与 Topic 31 Inheritance Tax 呼应。 |

#### Exercises（p46）

**Exercise 1**（答案见 p293）：要逐行读一个文件，对每行拆分成字段。下面两组伪类定义，**哪一组更可能正交**？

```ruby
class Split1 {
  constructor(fileName)    # opens the file for reading
  def readNextLine()       # moves to the next line
  def getField(n)          # returns nth field in current line
}
```
或
```ruby
class Split2 {
  constructor(line)        # splits a line
  def getField(n)          # returns nth field in current line
}
```

> **思路**：`Split1` 把**"读文件/推进游标"**与**"拆字段"**两件无关的事绑进同一个类（改文件来源就得改这个类）；`Split2` 只做"拆一行"这一件事，**文件遍历交给调用方** → **`Split2` 更正交**，而且**可复用**（对来自 socket、字符串数组的每一行都能用）。

**Exercise 2**（答案见 p293）：**面向对象语言与函数式语言在正交性上的差别是什么？这些差别是语言本身固有的，还是只是人们使用方式的不同？**

> **思路**：可从"**状态是否被默认共享**"切入——FP 的默认不可变让**组件间隐式耦合更少**（语言层面确实有助力），但**用 OO 语言也能写出高正交代码、用 FP 语言也能写出低正交代码**，所以**大部分差异在使用方式**。原书不给标准答案。

---

### Topic 11：Reversibility（p47）

> [!abstract] 本节主线
> 题词：*"Nothing is more dangerous than an idea if it's the only one you have."* —— Emil-Auguste Chartier (Alain), *Propos sur la religion*, 1938。
> **工程师偏好简单、单一的答案**：能让你自信宣称 **x = 2** 的数学考试，比关于法国大革命无数成因的模糊温暖散文**舒服得多**。**管理层也倾向同意工程师**——单一、简单的答案**很适合放在电子表格和项目计划里**。

> [!note] 核心矛盾
> **"while x is 2 today, it may need to be 5 tomorrow, and 3 next week. Nothing is forever—and if you rely heavily on some fact, you can almost guarantee that it will change."**
> （今天 x 是 2，明天可能需要是 5，下周是 3。没有什么是永恒的——**而且如果你重度依赖某个事实，你几乎可以保证它一定会变**。）

#### 关键决策的不可逆性（p47-p48）

**反面场景（原书对话）**：
> "But you said we'd use database XYZ! We are 85% done coding the project, we can't change now!" —— 程序员抗议
> "Sorry, but our company decided to standardize on database PDQ instead—for all projects. It's out of my hands. We'll just have to recode. All of you will be working weekends until further notice."

**目标的收缩模型**：**每一个关键决策，项目团队都把自己锁定到一个更小的靶子**——一个**选项更少的、更窄的现实版本**。
**"By the time many critical decisions have been made, the target becomes so small that if it moves, or the wind changes direction, or a butterfly in Tokyo flaps its wings, you miss."**

> [!info] 原书脚注（p47）：混沌/非线性系统的类比
> 对一个非线性（混沌）系统的某个输入施加一个微小变化，你可能得到**巨大且常常不可预测**的结果。
> **陈词滥调的"东京的蝴蝶扇动翅膀"可能是最终在德克萨斯生成龙卷风的一系列事件的开端。**
> 原书的反问："**Does this sound like any projects you know?**"（这听起来像不像你认识的某些项目？）

#### Tip 18：There Are No Final Decisions（p48）

> **原文定位**：一旦你决定用这个厂商的数据库、那个架构模式、某种部署模型，你就**承诺了一条无法撤销的行动路线，除非付出巨大代价**。
> **"The problem is that critical decisions aren't easily reversible."**
>
> **如何避免**：本书许多 Topic 都旨在产出**灵活、可适应**的软件。坚持它们的建议——尤其 **DRY（p30）、解耦（p130）、以及外部配置的使用（p166）**——我们**就不必做出那么多关键的、不可逆转的决策**。

**为什么这很重要**：**"we don't always make the best decisions the first time around."** 三个具体翻车场景：
1. 我们承诺了某项技术，结果**招不到足够有相应技能的人**
2. 我们锁定了某个第三方厂商，**就在他们被竞争对手收购之前**
3. **需求、用户和硬件变化的速度，快过我们开发软件的速度**

> [!note] 两个"中途换马"的例子
> ① **数据库**：项目早期选了 A 厂商的关系数据库；性能测试时发现它太慢，而 B 厂商的**文档数据库更快**。常规项目里你倒霉了——**大多数时候对第三方产品的调用缠结在整个代码里**。但**如果你真的把"数据库"这个概念抽象出来了——抽象到它只是"提供持久化即服务"——你就有了中途换马的灵活性**。
> ② **部署形态**：项目开始是**浏览器应用**，后期市场决定他们真正想要的是**移动 app**。理想世界里这**不该对你影响太大，至少服务端是这样**：**你只是剥掉一些 HTML 渲染，换成 API**。
>
> **核心隐喻（必背）**：**错误在于假设任何决策都是刻在石头上的（cast in stone）**——以及在于**没有为可能出现的意外做准备**。
> **"Instead of carving decisions in stone, think of them more as being written in the sand at the beach. A big wave can come along and wipe them out at any time."**
> （别把决策刻在石头上，把它们想成是**写在海滩的沙子上**。一个大浪随时可能过来把它们抹掉。）

#### Flexible Architecture 灵活的架构（p48-p49）

你不仅要在**代码**上保持灵活，还要考虑在**架构、部署、厂商集成**这些方面保持灵活性。

> [!info] 建议复习原书清单：第 48 页 - 21 世纪以来的"最佳实践"服务端架构年表
> 作者写于 **2019 年**。自世纪之交以来被奉为"最佳实践"的服务端架构（原样保留）：
> 1. **Big hunk of iron**（大型机/大铁块）
> 2. **Federations of big iron**（大铁块联邦）
> 3. **Load-balanced clusters of commodity hardware**（商用硬件的负载均衡集群）
> 4. **Cloud-based virtual machines running applications**（云上跑应用的虚拟机）
> 5. **Cloud-based virtual machines running services**（云上跑服务的虚拟机）
> 6. **Containerized versions of the above**（以上各项的容器化版本）
> 7. **Cloud-supported serverless applications**（云支持的无服务器应用）
> 8. **And, inevitably, an apparent move back to big hunks of iron for some tasks**（而且，不可避免的，对某些任务又明显回到了大铁块）
>
> **核心结论（作者原话）**：**"How can you plan for this kind of architectural volatility? You can't."**（你怎么为这种架构易变性做计划？**你做不到。**）
> 作者的感叹：**"it's a miracle that anything ever worked."**（任何东西居然曾经能跑起来，就是个奇迹。）

**那怎么办？** —— **"What you can do is make it easy to change."**
1. **把第三方 API 隐藏在你自己的抽象层之后**
2. **把代码拆成组件**——**即使你最终把它们部署在一台巨大的服务器上**，这条路也比"**拿一个单体应用再去拆分它**"容易得多。（**"We have the scars to prove it."——我们有伤疤为证。**）

#### Tip 19：Forgo Following Fads（p49）

> **原文**：**"No one knows what the future may hold, especially not us! So enable your code to rock-n-roll: to 'rock on' when it can, to roll with the punches when it must."**
> （没人知道未来会怎样，**尤其不是我们**！所以让你的代码能够 **rock-n-roll**：**能摇滚时就摇滚（rock on），必须挨拳时就顺势翻滚（roll with the punches）**。）
> 定位：作者说这条建议"**isn't particularly a reversibility issue**"——它是顺带给出的最后一条忠告。

#### Challenges（p49）

| Challenge | 思路拆解 |
|---|---|
| **薛定谔的猫**。盒子里有一只猫和一个放射性粒子，粒子有**恰好 50% 的概率裂变成两个**，若裂变猫死，否则猫活。那么猫是死是活？按薛定谔的说法，**正确答案是"两者都是"（至少盒子还关着时）**。每次发生有两种可能结果的亚核反应，**宇宙就被克隆一份**：一个里事件发生了，另一个里没发生。**只有当你打开盒子，你才知道自己在哪个宇宙。** | 作者由此说：**"No wonder coding for the future is difficult."**（难怪为未来编程这么难。）<br>把这搬到代码演化：**每一个决策都产生一个不同版本的未来**。作者的四问（这就是本题的答案框架）：<br>1. **你的代码能支持多少种可能的未来？**<br>2. **哪些更可能出现？**<br>3. **到时候支持它们有多难？**<br>4. **你敢打开盒子吗？**<br>它与 Tip 18 的关系：既然你不知道会在哪个宇宙，**就别把决策刻在石头上**。 |

---

### Topic 12：Tracer Bullets（p50）

> [!abstract] 本节主线
> 题词：**"Ready, fire, aim…"** —— Anon。
> 隐喻来源：电影/电视/游戏里机枪扫射时，你会看到子弹在空中留下一道道亮痕——**那些亮痕来自曳光弹（tracer bullets）**。曳光弹**按间隔与普通弹药一起装填**，发射时**磷被点燃**，从枪口到命中处留下一道烟火般的轨迹。**如果曳光弹命中目标，那么普通子弹也命中了。**士兵用曳光弹**修正瞄准**：这是**实际条件下的、实时的、pragmatic 的反馈**。

#### 为什么需要曳光弹（p50-p51）

**"Like the gunners, you're trying to hit a target in the dark."**（像炮手一样，你是在黑暗中试图击中目标。）三重不确定性：
1. **用户从未见过这样的系统** → 他们的**需求可能是模糊的**
2. 你可能在使用**不熟悉的算法、技术、语言或库** → 面对**大量未知**
3. **项目需要时间完成** → **你几乎可以保证你工作的环境会在你完成之前改变**

| 做法 | 描述 |
|---|---|
| **经典做法（作者反对）** | **"specify the system to death"**——产出成令纸的文档，**逐条列出每个需求、拴住每个未知、约束环境**。用**航位推算法（dead reckoning）**开枪：**先做一次大型计算，然后开枪并祈祷** |
| **Pragmatic 做法** | 用**软件的曳光弹** |

#### Tip 20：Use Tracer Bullets to Find the Target（p51）

> **曳光弹为什么有效**（三条特性，是判断"这是不是曳光弹"的标准）：
> 1. **它们在真实环境中、在真实约束下运行**（与真子弹相同）
> 2. **它们快速到达目标** → 炮手**立即得到反馈**
> 3. 从实际角度看，它们是**相对廉价的方案**
>
> **在代码中如何获得同样效果**：找一个**能快速、可见、可重复地把我们从"需求"带到"最终系统的某个方面"**的东西。
> **选材标准（原书三条）**：
> 1. **找出重要的需求**——那些**定义系统**的需求
> 2. **找出你有疑问的领域**，以及**你看到最大风险的地方**
> 3. **然后对开发排优先级，让这些成为你最先编码的领域**

> [!note] 现代项目里的第一条曳光弹（作者亲述，可直接照做）
> **"For us, the very first tracer bullet is simply create the project, add a 'hello world!,' and make sure it compiles and runs. Then we look for areas of uncertainty in the overall application and add the skeleton needed to make it work."**
> （我们的第一条曳光弹就是**创建项目、加一个 "hello world!"、确认它能编译并运行**。然后我们**在整个应用里寻找不确定的区域，加上让它工作所需的骨架**。）
> 原因：**"given the complexity of today's project setup, with swarms of external dependencies and tools, tracer bullets become even more important."**（考虑到当今项目搭建的复杂性——成群的外部依赖和工具——曳光弹变得**更加**重要。）

> [!info] 建议复习原书图表：第 52 页 - 五层架构的曳光弹路径图
> 该图自上而下列出 **User Interface → Authorization → Business Logic → Data Model → Database**，一条**对角线**穿过五层，标出某个简单特性穿过代码的路径；每层只需实现**实心的那一小块**，画着波浪线的部分留待以后（**"Not yet implemented"**）。
> 核心结论：**曳光弹的价值在于"端到端打通"而不是"做完整"**——你只需要让一条完整路径跑通，就能验证**各层的集成假设**。

#### 真实案例：客户端-服务器数据库营销项目（p52）

| 要素 | 情况 |
|---|---|
| 需求 | 能**指定并执行时序查询（temporal queries）** |
| 服务器 | 一系列**关系型和专用数据库** |
| 客户端 UI | 用"随机语言 A"写，通过**用另一种语言写的一组库**提供到服务器的接口 |
| 查询表示 | 用户的查询在服务器上以**类 Lisp 的记法存储**，在执行前才转换为**优化过的 SQL** |
| 困难 | 许多未知、许多不同环境，**没人确定 UI 该如何表现** |

**他们的曳光弹做法**：
1. 开发**前端的框架**
2. 开发**表示查询的库**
3. 开发**把存储的查询转换成特定数据库查询的结构**
4. **然后把它们全接起来，检查它能跑**
5. **初始构建里他们能做的全部事情，只是提交一个"列出表中所有行"的查询**——但它证明了：
   - **UI 能与库对话**
   - **库能序列化和反序列化一个查询**
   - **服务器能从结果生成 SQL**
6. **接下来的几个月**，他们**逐步充实这个基本结构**，**并行地**增补曳光代码的每个组件来添加新功能。UI 加一种新查询类型时，库就长大，SQL 生成就变得更复杂。

#### Tracer code 的关键性质（p53）

> [!warning] 曳光代码**不是一次性的**（最容易搞混的一点）
> **"Tracer code is not disposable: you write it for keeps."**
> 它包含**任何生产代码都有的全部错误处理、结构化、文档和自检**。**它只是功能还不完整**（*simply is not fully functional*）。
> 一旦你在系统各组件之间**取得了端到端的连接**，你就能**检查自己离目标有多近**，必要时调整。**一旦上了靶，加功能就很容易。**
> **"Tracer development is consistent with the idea that a project is never finished."**（曳光开发符合"项目永远不会结束"这一观念——总会有需要的变更和要加的功能。**它是增量式的**。）

**对照：传统的"重型工程"做法** —— 代码被切成模块，**各自在真空中编码**；模块被组合成子组件，子组件再组合……**直到某天你得到一个完整应用**。只有到那时，**整个应用才能被呈现给用户并被测试**。

#### 曳光开发的六条优势（p53-p54）

| 优势 | 说明 |
|---|---|
| **① 用户早早就能看到能跑的东西** | 如果你成功沟通了你在做什么（Topic 52, Delight Your Users, p280），你的用户**会知道他们看到的是不成熟的东西**。**他们不会因功能缺失而失望，反而会因为看到朝他们的系统迈进的可见进展而欣喜若狂。**他们还能**在项目推进中贡献意见，增加他们的 buy-in**。而且**这些用户很可能就是会告诉你"每次迭代离目标有多近"的人** |
| **② 开发者有了一个可工作的结构** | **"The most daunting piece of paper is the one with nothing written on it."**（最令人望而生畏的纸，是那张什么都没写的纸。）如果你已经**把应用的全部端到端交互想清楚并体现在代码里**，你的团队就**不需要凭空捏造那么多东西**。这让所有人**生产力更高**，并**鼓励一致性** |
| **③ 你有了一个集成平台** | 因为系统**端到端连通**，你有了一个环境，**单元测试过的新代码可以直接往上加**。你**不是在做大爆炸式集成**，而是**每天（常常一天多次）集成**。每个新改动的**影响更明显**、**交互更受限**，所以**调试和测试更快更准确** |
| **④ 你有东西可演示** | **项目赞助方和高管总有在最不合时宜的时候想看 demo 的倾向**。有了曳光代码，**你随时有东西可以给他们看** |
| **⑤ 你对进展有更好的感觉** | 曳光开发中，开发者**一个接一个地处理用例**，做完一个就移到下一个。**衡量绩效和向用户展示进展都容易得多。**因为**每个单独的开发都更小**，你**避免了那种"一周又一周报告 95% 完成"的大块代码** |
| **⑥（隐含）低惯性** | 见下节 |

#### Tracer Bullets Don't Always Hit Their Target（p54）

> **"Tracer bullets show what you're hitting. This may not always be the target. You then adjust your aim until they're on target. That's the point."**
> 曳光弹**显示你打中了什么**。这可能**不总是目标**。然后你**调整瞄准直到命中**。这才是重点。
>
> **三种常见的"脱靶"信号**：① 用户说"**那不是我的意思**"；② **你需要的数据在你需要时不可用**；③ **性能问题看起来很可能出现**。
>
> **为什么这时你是幸运的**：**"a small body of code has low inertia—it is easy and quick to change."**（一小坨代码**惯性小**——**改起来容易又快**。）你会**很快、很便宜地收集到反馈并生成一个更新更准确的版本**。
> **而且**，因为**每个主要应用组件都在你的曳光代码里有所体现**，**你的用户可以确信他们看到的是基于现实的，而不只是一份纸上规格说明**。

#### Tracer Code versus Prototyping（p54-p55）—— 必考对比

| 维度 | **Prototype（原型）** | **Tracer Code（曳光代码）** |
|---|---|---|
| 目的 | **探索最终系统的特定方面** | 需要知道**整个应用如何挂接在一起** |
| 产物命运 | **"you will throw away whatever you lashed together"** —— **丢掉**，用学到的教训**重新正确编码** | **"not disposable: you write it for keeps"** —— **保留**，成为最终系统的骨架 |
| 完整性 | 可以忽略不重要的细节 | **lean but complete**（精简但完整），是最终系统骨架的一部分 |
| 适用场景 | UI 布局、算法选型、性能可行性 | 端到端交互、架构骨架 |

**装箱算法的例子（同一项目，两种做法）**：

| 做法 | 具体 |
|---|---|
| **原型** | 用 UI 工具给用户**原型一个界面**，**只写足以让界面对用户操作有反应的代码**；他们同意布局后，**你可能把它丢掉，这次带上业务逻辑、用目标语言重新编码**。<br>算法方面：**用 Python 这种高层宽容的语言写功能测试，用更接近机器的语言写底层性能测试**；一旦做出决定，**你重新开始，在最终环境中编码这些算法，对接真实世界** |
| **曳光** | 构造一个曳光：包含**容器装箱算法的一个平凡实现**（也许是**先到先服务**之类）+ **一个简单但能工作的 UI**。**一旦应用的所有组件都接通了**，你就有了一个框架可以展示给用户和开发者。**随着时间推移**，你**在这个框架上添加新功能、补全被 stub 掉的例程**。**但框架保持完整**，而且你知道**系统会继续以你的第一版曳光代码完成时那样运作** |

> [!note] 原书的总结比喻（必背）
> **"Think of prototyping as the reconnaissance and intelligence gathering that takes place before a single tracer bullet is fired."**
> （把原型看作**在发射第一颗曳光弹之前**进行的**侦察与情报收集**。）

---

### Topic 13：Prototypes and Post-it Notes（p56）

> [!abstract] 本节主线
> 许多行业用原型来试特定的想法——**原型比全规模生产便宜得多**。
> 汽车厂商的例子：为新车型造许多不同原型，**每个都为了测试汽车的某个特定方面**——空气动力学、造型、结构特性等。**老派**可能用**黏土模型**做风洞测试；**艺术部门**可能**轻木 + 胶带模型**就够了；**不那么浪漫的人**在电脑屏幕上或虚拟现实里建模，进一步降低成本。
> **软件原型同理**：**为了分析和暴露风险，并以大幅降低的成本提供纠错机会**。

#### 原型不一定是代码（p56）

> [!tip] 关键提醒
> **"We tend to think of prototypes as code-based, but they don't always have to be."**
> | 原型对象 | 可用材料 |
> |---|---|
> | **动态的东西**（工作流、应用逻辑） | **便利贴（Post-it notes）** 很好用 |
> | **用户界面** | **白板上的一张画**、**用画图程序做的无功能 mock-up**、或**用 interface builder** |

**原型的经济性来源**：原型**只被设计来回答少数几个问题**，所以比投产的应用**便宜得多、快得多**。
**可以忽略什么**：**代码可以忽略不重要的细节**——**对你当下不重要、但后来对用户可能非常重要**的细节。
- 原型做 UI → **你可以用不正确的结果或数据搪塞过去**
- 只研究计算或性能方面 → **你可以用一个相当糟糕的 UI，甚至根本没有 UI**

> [!warning] 何时不该用原型
> **"if you find yourself in an environment where you cannot give up the details, then you need to ask yourself if you are really building a prototype at all."**
> （如果你发现自己所处的环境**不允许你放弃细节**，那你需要问自己：**你到底是不是在建原型？**）
> **此时也许曳光弹式开发更合适**（Topic 12, Tracer Bullets, p50）。

#### Things to Prototype 该原型什么（p56-p57）

**判据（原书四条，任一命中就该原型）**：
1. **任何带有风险的东西**
2. **任何以前没试过的**、或**对最终系统绝对关键**的东西
3. **任何未经证实、实验性的、可疑的东西**
4. **任何你不舒服的东西**

**具体清单（原书六项）**：
- **Architecture（架构）**
- **New functionality in an existing system（既有系统中的新功能）**
- **Structure or contents of external data（外部数据的结构或内容）**
- **Third-party tools or components（第三方工具或组件）**
- **Performance issues（性能问题）**
- **User interface design（用户界面设计）**

#### Tip 21：Prototype to Learn（p57）

> **原文定位**：**"Prototyping is a learning experience. Its value lies not in the code produced, but in the lessons learned. That's really the point of prototyping."**
> （原型是一种**学习体验**。它的价值**不在于产出的代码，而在于学到的教训**。**这才是原型的真正意义。**）

#### How to Use Prototypes：可以省略的四类细节（p57）

| 可省略 | 说明 |
|---|---|
| **Correctness（正确性）** | 合适的地方**你可以用假数据（dummy data）** |
| **Completeness（完整性）** | 原型**可能只在非常有限的意义上工作**，也许**只有一段预先选定的输入数据和一个菜单项** |
| **Robustness（健壮性）** | **错误检查很可能不完整或完全没有**。**如果你偏离预定义路径，原型可能在一场壮观的烟火表演中崩溃烧毁。那也没关系（That's okay）。** |
| **Style（风格）** | **原型代码不应该有多少注释或文档**（尽管**你可能因为这次原型经历而产出成令的文档**） |

**语言选择**：因为原型**忽略细节、聚焦特定方面**，你可能想用**比项目其余部分更高层的脚本语言**实现（也许是 **Python 或 Ruby** 之类），**因为这些语言能让路（get out of your way）**。
**可以继续用原型所用语言开发，也可以换**——**毕竟你本来就要把原型扔掉**。
**UI 原型**：用**让你专注于外观和/或交互、而不必操心代码或标记**的工具。
**脚本语言也擅长当"胶水"**：把底层部件**组合成新的组合**，你可以**快速地把已有组件装配成新配置**，看看事情怎么运作。

#### Prototyping Architecture 原型化架构（p58）

与曳光弹相反：**原型系统中的各个模块都不需要特别有功能**。事实上，**你甚至可能不需要写代码来原型化架构**——**你可以在白板上、用便利贴或索引卡来做原型**。你要找的是**系统作为整体如何挂接在一起**，同样是**推迟细节**。

**架构原型的六个检查项（原书清单，可直接当 checklist 用）**：
1. **主要区域的职责是否定义良好且恰当？**
2. **主要组件之间的协作是否定义良好？**
3. **耦合是否被最小化？**
4. **你能识别出潜在的重复来源吗？**
5. **接口定义和约束是否可接受？**
6. **每个模块在执行期间是否有访问它所需数据的路径？它是否在需要时拥有该访问权？**

> [!note] 第 6 项最重要
> **"This last item tends to generate the most surprises and the most valuable results from the prototyping experience."**
> （最后一项往往**产生最多的意外**，也是原型经历中**最有价值的成果**。）

#### How Not to Use Prototypes 不该怎么用原型（p58-p59）

**在任何基于代码的原型开始前，确保每个人都明白你在写一次性代码。**

> [!warning] 原型具有欺骗性的吸引力
> **"Prototypes can be deceptively attractive to people who don't know that they are just prototypes."**
> **你必须非常清楚地表明：这段代码是一次性的、不完整的、且无法被完成（disposable, incomplete, and unable to be completed）。**
> **风险**：很容易被一个演示出来的原型**表面上的完整性误导**，**项目赞助方或管理层可能坚持部署这个原型（或它的后代）**，如果你没有设定正确的期望。
> **提醒他们的话术（原书）**：**"you can build a great prototype of a new car out of balsa wood and duct tape, but you wouldn't try to drive it in rush-hour traffic!"**
> （你可以用轻木和胶带造出一辆很棒的新车原型，但你**不会**试图在高峰时段的车流里开它！）
>
> **替代方案**：如果你觉得**在你的环境或文化中，原型代码的目的很可能被误解**，**你最好改用曳光弹方法**——**你会得到一个坚实的框架，作为未来开发的基础**。

**原型用得对的价值**：**"Properly used prototypes can save you huge amounts of time, money, and pain"**——通过在开发周期**早期**识别和纠正潜在的问题点，**那时修错既便宜又容易**。

#### Exercises

**Exercise 3**（答案见 p294）：市场部想坐下来和你脑暴几个网页设计。他们在想**可点击的图像映射（clickable image maps）**跳转到其他页面之类。但他们**定不下来图像用哪种模型**——也许是**一辆车、一部电话、或一栋房子**。你有一份目标页面和内容的列表，他们想看几个原型。**对了，你有 15 分钟。你会用什么工具？**

> **思路**：15 分钟 + 还没定图像模型 + 需要看多个变体 → **绝不该写代码**。答案方向：**白板手绘 / 纸和笔 / 便利贴 / 画图程序的静态 mock-up**，把"图像模型"这一未定项**留成一个占位方块**，只验证**布局与跳转结构**。这正是本节"原型不一定是代码"的直接应用。

---

### Topic 14：Domain Languages（p59）

> [!abstract] 本节主线
> 题词：**"The limits of language are the limits of one's world."** —— Ludwig Wittgenstein（语言的边界就是一个人世界的边界）。
> **计算机语言影响你如何思考问题、如何思考沟通。**每种语言都带一串特性——**静态 vs 动态类型、早期 vs 晚期绑定、函数式 vs OO、继承模型、mixin、宏**——**所有这些都可能提示或遮蔽某些解法**。
> **"Designing a solution with C++ in mind will produce different results than a solution based on Haskell-style thinking, and vice versa."**
> **反过来（作者认为更重要）**：**问题领域的语言也可能提示一种编程解法**。

#### Tip 22：Program Close to the Problem Domain（p59）

> **做法**：我们总是**用应用领域的词汇来写代码**（见 Maintain a Glossary, p251）。在某些情况下，Pragmatic Programmers 可以**再上一层，真正用这个领域的词汇、语法和语义——即这个领域的语言——来编程**。

#### 四个真实领域语言例子

**① RSpec**（https://rspec.info，p60-p61）—— Ruby 的测试库，启发了大多数其他现代语言的版本。测试旨在**反映你对代码所期望的行为**：

```ruby
describe BowlingScore do
  it "totals 12 if you score 3 four times" do
    score = BowlingScore.new
    4.times { score.add_pins(3) }
    expect(score.total).to eq(12)
  end
end
```

**② Cucumber**（https://cucumber.io/，p60）—— **编程语言中立**的测试描述方式。你用**与你所用语言对应的 Cucumber 版本**来运行测试。为了支持**类自然语言的语法**，你还必须**编写特定的 matcher 来识别短语并提取测试参数**：

```
Feature: Scoring
  Background:
    Given an empty scorecard
  Scenario: bowling a lot of 3s
    Given I throw a 3
    And I throw a 3
    And I throw a 3
    And I throw a 3
    Then the score should be 12
```

> [!warning] 为什么很多业务用户其实不读 Cucumber features（p61，原书 aside）
> 经典的"**收集需求 → 设计 → 编码 → 发货**"之所以行不通，是因为它**锚定在"我们知道需求是什么"这个概念上**。**但我们很少真的知道。**
> **你的业务用户会有一个模糊的"想达成什么"的想法，但他们既不知道也不关心细节。那正是我们的价值所在：我们揣摩意图并把它转成代码。**
> 所以当你**逼一个业务人员在需求文档上签字，或让他们同意一组 Cucumber features**，你做的相当于**让他们校对一篇用苏美尔语写的文章的拼写**。他们会**为了面子随机改几处，然后签字好把你赶出他们的办公室**。
> **但给他们能跑的代码，他们就能玩起来。那才是他们真实需求浮出水面的地方。**（这与曳光弹/原型的思想一致。）

**③ Phoenix Routes**（https://phoenixframework.org/，p61）—— 许多 web 框架有路由设施，把 HTTP 请求映射到代码里的处理函数：

```elixir
scope "/", HelloPhoenix do
  pipe_through :browser # Use the default browser stack

  get "/", PageController, :index
  resources "/users", UserController
end
```

含义：以 `/` 开头的请求会**先经过一系列适合浏览器的过滤器**；对 `/` 本身的请求由 `PageController` 模块的 `index` 函数处理；`UserController` 实现了**管理通过 URL `/users` 访问的某个资源**所需的函数。

**④ Ansible**（https://www.ansible.com/，p61-p62）—— 配置软件的工具（通常在**一批远程服务器**上）。它**读取你提供的规格说明**，然后在服务器上**做任何需要做的事使它们与该规格一致**。规格可用 **YAML**（https://yaml.org/，一种从文本描述构建数据结构的语言）编写：

```yaml
---
- name: install nginx
  apt: name=nginx state=latest
- name: ensure nginx is running (and enable it at boot)
  service: name=nginx state=started enabled=yes
- name: write the nginx config file
  template: src=templates/nginx.conf.j2 dest=/etc/nginx/nginx.conf
  notify:
    - restart nginx
```

含义：确保我的服务器上**装了最新版 nginx**、**默认已启动**、并且**使用你提供的一个配置文件**。

#### Characteristics of Domain Languages：内部 vs 外部（p62）

| 类别 | 例子 | 机制 |
|---|---|---|
| **内部（internal）领域语言** | **RSpec、Phoenix router** | 用**宿主语言**（Ruby / Elixir）写成。它们使用了**相当刁钻的代码，包括元编程和宏**，但**最终它们作为常规代码被编译和运行**。→ **它们嵌入你所运行的代码中，是你代码词汇的真正扩展** |
| **外部（external）语言** | **Cucumber、Ansible** | 用**它们自己的语言**写成。Cucumber 测试**被转换成要运行的代码或数据结构**；Ansible 规格**总是被转换成一个由 Ansible 自己运行的数据结构**。→ **由代码读取并转换成代码可用的某种形式** |

#### Trade-Offs Between Internal and External Languages（p62-p63）

| | 内部语言 | 外部语言 |
|---|---|---|
| **优势** | **可以利用宿主语言的特性**：你创建的领域语言**更强大，而且这份强大是免费的** | **没有语法限制**。**只要你能写一个解析器就行** |
| **威力示例（原书）** | 用 Ruby 代码自动创建一堆 RSpec 测试： | — |
| **劣势** | **你被那种语言的语法和语义所束缚**。你被迫在"**你想要的语言**"和"**你能实现的语言**"之间妥协。**最终你做的任何东西都必须是目标语言中的合法语法**。有宏的语言（**Elixir、Clojure、Crystal**）给你多一点灵活性，**但终究语法就是语法** | **写解析器大概意味着给你的应用加新的库和可能的工具**，而且**写一个好的解析器不是件小事**。有时你可以用别人的解析器（**如 Ansible 用 YAML**）——**但那样你又回到了妥协**。若你胆气够壮，可以看 **bison、ANTLR** 这类解析器生成器，以及众多 **PEG 解析器框架** |

**内部语言威力的例子**（原书，一行代码生成 100 个测试）：

```ruby
describe BowlingScore do
  (0..4).each do |pins|
    (1..20).each do |throws|
      target = pins * throws
      it "totals #{target} if you score #{pins} #{throws} times" do
        score = BowlingScore.new
        throws.times { score.add_pins(pins) }
        expect(score.total).to eq(target)
      end
    end
  end
end
```

> 原书评论：**"That's 100 tests you just wrote. Take the rest of the day off."**（你刚写了 100 个测试。剩下的今天放假吧。）

#### 选型建议（原书明确的排序，p63）

> **"don't spend more effort than you save."**（**别投入超过你所节省的精力**。）写一门领域语言**会给项目增加成本**，你需要确信**有抵消它的节省**（**可能是长期的**）。
>
> 1. **一般优先：能用现成的外部语言（YAML、JSON、CSV）就用。**
> 2. **不行的话，看内部语言。**
> 3. **只在一种情况下推荐用外部语言：你的语言将由你的应用的用户来编写。**

#### An Internal Domain Language on the Cheap（p63-p64）

**作弊法**：如果你**不介意宿主语言的语法泄漏出来**，创建内部领域语言有个便宜办法——**别做一堆元编程，就写函数来做这件事**。事实上，**RSpec 差不多就是这么做的**：

```ruby
describe BowlingScore do
  it "totals 12 if you score 3 four times" do
    score = BowlingScore.new
    4.times { score.add_pins(3) }
    expect(score.total).to eq(12)
  end
end
```

> **"In this code, describe, it, expect, to, and eq are just Ruby methods."**（在这段代码里，`describe`、`it`、`expect`、`to`、`eq` **只是 Ruby 方法**。）幕后**在对象如何传递方面有一点管道工作**，**但那全是普通代码**。

#### Challenges（p64）

| Challenge | 思路拆解 |
|---|---|
| ① **你当前项目的某些需求能否用一门领域特定语言表达？能否写一个编译器或翻译器，生成大部分所需代码？** | 判断标准：**需求是否"表驱动"**——如果需求本质是**一堆配置项/规则/映射**，DSL + 代码生成就划算；如果是**一批互不相似的用例**，就不划算。与 Topic 32 Configuration（p166）联动。 |
| ② **如果你决定采用迷你语言来更贴近问题域编程，你就接受了实现它们需要一些投入。你能看到为你一个项目开发的框架可以在其他项目中复用的方式吗？** | 这是在问**DSL 的成本摊薄**。DSL 的一次性成本很高，**只有跨项目复用才回本**——否则违反"don't spend more effort than you save"。 |

#### Exercises（p64-p65）

| Exercise | 要求 | 思路 |
|---|---|---|
| **Exercise 4**（答案 p294） | 实现一个**迷你语言**来控制简单的 turtle graphics。语言由**单字母命令**组成，有些后面跟一个数字。**实现解析这段代码的代码**，且**设计上要易于添加新命令**。示例：<br>`P 2` 选笔 2 / `D` 落笔 / `W 2` 向西画 2cm / `N 1` 向北 1 / `E 2` 向东 2 / `S 1` 向南回来 / `U` 抬笔 | 这是**外部 DSL**。"易于添加新命令" → **命令分派表（command dispatch table）**：每个命令一个处理函数 + 一张 `字母 → 函数` 的映射；新增命令只需**加一个函数 + 登记表一项**，不动解析器主体。 |
| **Exercise 5**（答案 p295） | 把上一题的绘图语言**再实现成内部语言**。**别耍聪明：就为每个命令写一个函数**。你可能需要**把命令名改成小写**，并**把它们包在某个东西里以提供上下文** | **内部 DSL**：宿主语言的语法限制（大写标识符通常是常量）逼你改名小写；"包在某个东西里"就是提供**接收者对象/上下文**（如 `turtle.pen 2`、`turtle.west 2`）。 |
| **Exercise 6**（答案 p296） | **设计一个 BNF 文法**来解析时间规格。以下例子都应被接受：**`4pm, 7:38pm, 23:42, 3:16, 3:16am`** | 要点：① **12 小时制 vs 24 小时制**两套产生式；② **分钟可选**；③ **am/pm 在有分钟时也可出现**（`7:38pm`）；④ 24 小时制**不能**带 am/pm。 |
| **Exercise 7**（答案 p297） | 用你选的语言的一个 **PEG 解析器生成器**为上一题的 BNF 实现解析器。**输出应为一个整数，表示午夜过后经过的分钟数** | 输出归一化为"**午夜起的分钟数**"是关键——它把 am/pm、12/24 小时制的差异**吸收进转换逻辑**，下游只需要一个整数。 |
| **Exercise 8**（答案 p297） | **用脚本语言和正则表达式**实现这个时间解析器 | 与上题形成对比：**PEG/BNF 更适合结构化、可扩展**；**正则+脚本更快更短但更难扩展**。 |

---

### Topic 15：Estimating（p65）

> [!abstract] 本节主线
> 开场四问（原书）：
> 1. 华盛顿特区的**国会图书馆**目前有大约 **75 TB** 的数字信息在线。**把这些全部通过一条 1Gbps 网络传完要多久？**
> 2. **一百万个姓名和地址**需要多少存储空间？
> 3. **压缩 100Mb 文本**要多久？
> 4. **交付你的项目要几个月？**
>
> **"At one level, these are all meaningless questions—they are all missing information. And yet they can all be answered, as long as you are comfortable estimating."**
> （在某种意义上这些都是无意义的问题——**它们全都缺少信息**。**然而它们全都可以被回答，只要你习惯于估算。**）
> **而且，在产出估算的过程中，你会开始更多地理解你的程序所栖息的世界。**

#### Tip 23：Estimate to Avoid Surprises（p65）

> **收益**：学会估算，并把这个技能发展到**对事物的量级有直觉手感**的程度，你将能表现出一种**近乎魔法的判断可行性**的能力。
> - 有人说"**我们通过网络连接把备份发到 S3**" → 你**凭直觉就知道这是否可行**
> - 你编码时 → 你**能知道哪些子系统需要优化、哪些可以放着不管**
>
> **彩蛋（作者预告）**：本节末尾会揭示**当任何人向你要估算时，唯一正确的那个回答**。（见下）

#### How Accurate Is Accurate Enough?（p66）

**"To some extent, all answers are estimates."**（在某种意义上，**所有答案都是估算**。）所以**第一个要问自己的问题是：你的答案会被放在什么上下文中被理解？** 他们需要**高精度**，还是在找**一个大概的数字（ballpark figure）**？

> [!note] 单位决定解读（非常实用）
> 如果你说某件事要 **约 130 个工作日**，人们会**期待它非常接近**。但如果你说"**哦，大约六个月**"，他们就知道**在从现在起五到七个月之间的任何时候去找它**。
> **两个数字代表同样的时长**，但"**130 天**"**暗示了比你实际感受更高的精度**。

**推荐的时间估算单位换算表（原书原表，可直接用）**：

| 时长 | 报价单位 |
|---|---|
| **1–15 days** | **Days（天）** |
| **3–6 weeks** | **Weeks（周）** |
| **8–20 weeks** | **Months（月）** |
| **20+ weeks** | **Think hard before giving an estimate**（给出估算前先认真想清楚） |

> **示例**：如果你做完所有必要工作后判断项目需要 **125 个工作日（25 周）**，你应该给出的估算是"**大约六个月**"。
> **同样的概念适用于任何量的估算**：**选择你答案的单位，以反映你想要传达的精度。**

#### Where Do Estimates Come From?（p66-p67）

**所有估算都基于问题的模型。** 但在深入建模技术之前，必须先提一个**总能给出好答案的基本估算技巧**：

> [!tip] 最省事的估算技巧
> **"ask someone who's already done it."**（**问一个已经做过这件事的人。**）
> **在你太投入于建模之前，先四处找找过去处于类似情境的人。看看他们的问题是怎么被解决的。** 你**不太可能找到完全匹配的案例**，但**你会惊讶于有多少次你能成功地借鉴他人的经验**。

#### 估算的六步流程（p67-p68）

| 步骤 | 要点 |
|---|---|
| **① Understand What's Being Asked（理解被问的是什么）** | 除了精度问题，你还需要**把握领域的范围（scope）**。范围常常隐含在问题里，但你要**养成在开始猜之前先想范围**的习惯。你选的范围**常常会成为你答案的一部分**：<br>**"Assuming there are no traffic accidents and there's gas in the car, I should be there in 20 minutes."**（假设不发生交通事故且车里有油，我 20 分钟能到。） |
| **② Build a Model of the System（建立系统模型）** | 这是估算**有趣的部分**。从你对问题的理解出发，**建一个粗糙但现成的、只有骨架的心智模型**。<br>• 估算响应时间 → 模型可能包含**一台服务器 + 某种到达的流量**<br>• 估算项目 → 模型可能是**你的组织在开发期间使用的那些步骤**，外加**系统可能如何实现的一幅很粗糙的图景**<br>**建模的额外价值**：**建模的过程常常导致发现表面上不明显的底层模式和过程**。你甚至可能想**重新审视原问题**："你要的是做 X 的估算。不过看起来 Y（X 的一个变体）大概**能在一半时间内完成，而你只损失一个特性**。"<br>**"Building the model introduces inaccuracies into the estimating process. This is inevitable, and also beneficial."**（建模会给估算引入不精确——**这不可避免，也有益**。）你在**用模型简单性换精度**。**在模型上加倍努力，可能只给你一点点精度提升。你的经验会告诉你何时停止细化。** |
| **③ Break the Model into Components（把模型拆成组件）** | 一旦有了模型，你就可以**把它分解成组件**。你需要**发现描述这些组件如何交互的数学规则**：<br>• 有些组件贡献**一个被加到结果里的单一值**<br>• 有些组件提供**乘数因子**<br>• 有些组件**更复杂**（例如模拟到达某个节点的流量）<br>你会发现**每个组件通常都有影响它如何贡献给整体模型的参数**。**此阶段只需识别每个参数。** |
| **④ Give Each Parameter a Value（给每个参数赋值）** | 你**预期在这一步引入一些误差**。**诀窍是搞清哪些参数对结果影响最大，集中精力把它们搞得大致正确。**<br>**典型规律**：**被加到结果里的参数，不如被乘或被除的参数重要。**<br>例子：**把线路速率翻倍可能让一小时内收到的数据翻倍**，而**加一个 5ms 的传输延迟则没有可察觉的影响**。<br>**你应该有一个可辩护的方式来计算这些关键参数**（不是拍脑袋）：排队例子里，你可能**实测现有系统的实际事务到达率**，或**找一个类似系统来测**；同样你可以**实测当前服务一个请求所需的时间**，或**用本节描述的技术估算**。<br>**事实上你会常常发现自己在把一个估算建立在其他子估算之上——你最大的误差就是从这里溜进来的。** |
| **⑤ Calculate the Answers（计算答案）** | **只有在最简单的情形下估算才会有单一答案**。随着系统变复杂，你会想**对冲你的答案**：**跑多次计算，变动关键参数的值**，直到你搞清**哪些参数真正在驱动模型**。**电子表格能帮大忙。**<br>**然后按这些参数来表达你的答案**："**如果系统有 SSD 和 32GB 内存，响应时间大约四分之三秒；16GB 内存则是一秒。**"<br>（注意"**three quarters of a second**"与"**750ms**"传达的精度感觉完全不同。）<br>**计算阶段你会得到看起来奇怪的答案——不要太快否定它们。如果你的算术是对的，那么你对问题的理解或你的模型大概是错的。这是有价值的信息。** |
| **⑥ Keep Track of Your Estimating Prowess（记录你的估算水平）** | **记录你的估算，好让你看看自己有多接近**。如果整估算涉及计算子估算，**也一并跟踪这些**。常常你会发现自己的估算**相当好**——事实上，**过一阵子你就会开始预期到这一点**。<br>**当估算出错时，不要只是耸耸肩走开——找出为什么。**也许是**你选的某些参数与问题的现实不符**，也许是**你的模型错了**。**不管什么原因，花点时间搞清楚发生了什么。如果你做了，你的下一个估算会更好。** |

#### Estimating Project Schedules 估算项目进度（p68-p70）

**两种降低不确定性的技术**：

**① Painting the Missile（刷导弹）／PERT**

真实世界的估算方式（"刷房子要多久"的回答）：
> "Well, if everything goes right, and this paint has the coverage they claim, it might be as few as **10 hours**. But that's unlikely: I'd guess a more realistic figure is closer to **18 hours**. And, of course, if the weather turns bad, that could push it out to **30 or more**."

**"That's how people estimate in the real world. Not with a single number... but with a range of scenarios."**

| PERT 要点 | 说明 |
|---|---|
| 来源 | 美国海军规划 **Polaris 潜水艇项目**时采用，方法论叫 **Program Evaluation Review Technique（PERT）** |
| 每个任务的三个估算 | **optimistic（乐观）**、**most likely（最可能）**、**pessimistic（悲观）** |
| 做法 | 任务被**排进依赖网络**，然后用**一些简单的统计**识别整个项目的**可能的 best 和 worst 时间** |
| 优点 | **"Using a range of values like this is a great way to avoid one of the most common causes of estimation error: padding a number because you're unsure."**（用值域能避免最常见的估算错误来源之一：**因为不确定而给数字灌水**。）**PERT 背后的统计替你把不确定性摊开**，给出**对整个项目更好的估算** |
| **作者的保留意见** | **"However, we're not big fans of this."** 人们倾向于**做出贴满墙的项目任务图表**，并**隐含地相信：仅仅因为他们用了一个公式，他们就有一个准确的估算**。**他们多半没有——因为他们以前从没做过这件事。** |

**② Eating the Elephant（吃大象）**

> [!note] 核心洞察
> **"We find that often the only way to determine the timetable for a project is by gaining experience on that same project."**（我们常常发现，**确定一个项目时间表的唯一途径，就是在这个项目本身上获得经验**。）
> **"This needn't be a paradox if you practice incremental development"** —— 如果你实践**增量开发**，这不必是个悖论。

**增量循环的四个步骤（用很薄的功能切片重复）**：
1. **Check requirements（检查需求）**
2. **Analyze risk（分析风险，并把最有风险的事项排到更早）**
3. **Design, implement, integrate（设计、实现、集成）**
4. **Validate with the users（与用户验证）**

**迭代的细化过程**：
- 最初你可能**只有模糊的想法**——需要多少次迭代、每次多长。
- **有些方法要求你把它作为初始计划的一部分钉死；但除了最琐碎的项目，这是个错误。**
- **"Unless you are doing an application similar to a previous one, with the same team and the same technology, you'd just be guessing."**（除非你在做一个**与以前类似的应用、用同样的团队、同样的技术**，否则你只是在猜。）
- 所以：**完成初始功能的编码和测试，把它标记为第一次迭代的结束**。**基于那次经验，你可以细化你对迭代次数和每次能包含什么的初始猜测。**细化一次比一次好，**对进度的信心也随之增长**。
- **这种估算通常在每个迭代周期结束时的团队评审中进行。**
- **"That's also how the old joke says to eat an elephant: one bite at a time."**

#### Tip 24：Iterate the Schedule with the Code（p69）

> **管理层的冲突**：**"This may not be popular with management, who typically want a single, hard-and-fast number before the project even starts."**（这在管理层那里可能不受欢迎——**他们通常想要在项目甚至还没开始前就有一个单一的、硬性而确定的数字**。）
> **你的应对**：你必须**帮助他们理解**——**团队、团队的生产力和环境将决定进度**。
> **把它形式化，并把细化进度作为每次迭代的一部分**，你就是在**给他们你能给的最准确的进度估算**。

#### What to Say When Asked for an Estimate（p70）—— 那个"唯一正确的回答"

> [!tip] 唯一正确的回答
> **你（应该）说："I'll get back to you."（我回头给你。）**
> **"You almost always get better results if you slow the process down and spend some time going through the steps we describe in this section."**
> **"Estimates given at the coffee machine will (like the coffee) come back to haunt you."**
> （在咖啡机旁给出的估算，会（像咖啡一样）回来缠着你。—— 双关：咖啡因让你睡不着。）

#### Challenges（p71）

| Challenge | 思路拆解 |
|---|---|
| **开始记一份你的估算日志。对每一条，跟踪你最后的准确度。如果你的误差超过 50%，试着找出你的估算错在哪。** | 这是把上面第⑥步"Keep Track of Your Estimating Prowess"制度化的做法。**50% 是作者给的门槛**——超过就强制复盘。误差来源通常只有两类：**参数错了**（第④步）或**模型错了**（第②步）。 |

#### Exercises（p71）

**Exercise 9**（答案 p297）：有人问你"**哪个带宽更高：一条 1Gbps 的网络连接，还是一个带着装满 1TB 存储设备的口袋在两台计算机之间走路的人？**"**你会给你的答案加哪些约束，以确保你回应的范围是正确的？**（例如，你可能会说**访问该存储设备所花的时间被忽略**。）

> **思路**：这道题的重点**不是算数字，而是先声明范围**（对应第①步 Understand What's Being Asked）。需要显式声明的约束至少包括：① **是否计入把数据拷进/拷出设备的时间**；② **距离是多少**（"两台计算机之间"没给距离）；③ **是否计入人的行走速度、是否需要安检/电梯**；④ **网络是否独享、是否有协议开销**；⑤ **1Gbps 是 bit 而 1TB 是 byte**（**8 倍换算**）。

**Exercise 10**（答案 p298）：**那么，到底哪个带宽更高？**

> **思路（不做原书答案的替代，只给计算框架）**：把两者都换算成**有效吞吐（MB/s 或 GB/小时）**再比。要走完 1TB，网络侧的时间 ≈ 数据量 ÷ 有效速率；人侧的时间 ≈ 距离 ÷ 步行速度 + 装卸时间。**结论对"距离"极度敏感**——这正是 Exercise 9 必须先声明范围的原因。

## 第 3 章 The Basic Tools（p93 / 书页 p73）

> [!abstract] 本章主线
> **"Tools amplify your talent."**（工具放大你的才华。）
> 木匠的比喻：每个匠人都从一套**优质的基本工具**起步（尺、规、锯、刨、凿、钻、槌、夹）。这些工具**被精心挑选、造得耐用、执行特定工作且彼此很少重叠**，而且**在匠人手中"感觉对"**。
> 然后进入**学习与适应**的过程：每个工具**都有自己的个性和怪癖**，需要各自的特殊处理；随着使用而磨损，**握柄会变成匠人手型的模具**，**切削面会与使用角度完美对齐**。到这时，**工具成了从匠人大脑到成品的导管——它们成了双手的延伸**。

| 章节引言给出的工具路线（p93-p94） | 对应 Topic |
|---|---|
| 原材料（你要塑形的东西） | Topic 16, The Power of Plain Text |
| 工作台 / 计算机 | Topic 17, Shell Games |
| 你会用得比任何其他工具都多的工具——**编辑器** | Topic 18, Power Editing |
| 永远不丢工作产物 | Topic 19, Version Control |
| "Murphy 归根结底是个乐观主义者" → 调试 | Topic 20, Debugging |
| 把魔法粘起来的**胶水** | Topic 21, Text Manipulation |
| "**最淡的墨水也胜过最好的记忆**" | Topic 22, Engineering Daybooks |

> [!warning] 章节引言的核心警告（p93-p94）
> **"Many new programmers make the mistake of adopting a single power tool, such as a particular integrated development environment (IDE), and never leave its cozy interface. This really is a mistake."**
> **你需要能够超越 IDE 所施加的限制。**唯一的办法就是**保持基本工具集的锋利和随时可用**。
> **让需求驱动你的工具获取**：如果你遇到一个情境，觉得你当前的工具搞不定，**记一笔，去找不同的、更强大的工具**。

---

### Topic 16：The Power of Plain Text（p74）

> [!abstract] 本节主线
> 作为 Pragmatic Programmers，我们的**基础材料不是木头或铁，而是知识**。我们**把需求当作知识来收集**，然后在**设计、实现、测试和文档**中表达这些知识。
> **"we believe that the best format for storing knowledge persistently is plain text."**（我们相信**持久存储知识的最佳格式是纯文本**。）

#### 二进制格式的根本问题（p74）

> **"The problem with most binary formats is that the context necessary to understand the data is separate from the data itself. You are artificially divorcing the data from its meaning."**
> （大多数二进制格式的问题在于：**理解数据所必需的上下文，与数据本身是分离的**。你**人为地把数据与其含义离婚了**。）
> **"The data may as well be encrypted; it is absolutely meaningless without the application logic to parse it."**（这些数据**跟被加密了没什么两样**——没有解析它的应用逻辑，它绝对毫无意义。）
> 而用纯文本，**你能得到一个自描述的、独立于创建它的应用的数据流**。

#### What Is Plain Text?（p75）

**定义**：纯文本由**可打印字符**构成，以一种**传达信息**的形式存在。它可以简单如一张购物清单：

```
* milk
* lettuce
* coffee
```

也可以复杂如**本书的源码**（"**yes, it's in plain text, much to the chagrin of the publisher, who wanted us to use a word processor**"——出版商想让我们用字处理软件，令他们懊恼的是，它就是纯文本）。

**"信息"这一部分很重要** —— 以下**不是**有用的纯文本：

```
hlj;uijn bfjxrrctvh jkni'pio6p7gu;vh bjxrdi5rgvhj
```

这个也不是：

```
Field19=467abe
```

> 读者**无从知道 467abe 的意义可能是什么**。**"We like our plain text to be understandable to humans."**（我们喜欢我们的纯文本**对人类是可理解的**。）

#### Tip 25：Keep Knowledge in Plain Text（p75）

#### The Power of Text：纯文本的三大好处（p75-p77）

**先澄清**：**"Plain text doesn't mean that the text is unstructured"**——HTML、JSON、YAML 等都是纯文本。**网上的多数基础协议也是**（HTTP、SMTP、IMAP 等）。

| 好处 | 说明 |
|---|---|
| **① Insurance against obsolescence（防止过时的保险）** | **"Human-readable forms of data, and self-describing data, will outlive all other forms of data and the applications that created them. Period."**（人类可读的形式、以及自描述的数据，**会比所有其他形式的数据和创建它们的应用活得更久。句号。**）只要数据存活，你就有机会用它——**可能在写它的原始应用早已废弃很久之后**。<br>**技术原因**：**你可以只用对格式的部分知识就解析这样的文件；而大多数二进制文件，你必须知道整个格式的全部细节才能成功解析。** |
| **② Leverage（借助现有工具）** | **"Virtually every tool in the computing universe, from version control systems to editors to command-line tools, can operate on plain text."**（计算宇宙中几乎每一个工具——从版本控制系统到编辑器到命令行工具——都能操作纯文本。） |
| **③ Easier testing（更易测试）** | 如果你用纯文本创建**合成数据来驱动系统测试**，那么**添加、更新或修改测试数据都很简单，不必为此造任何特殊工具**。同样，**回归测试的纯文本输出**可以**用 shell 命令或简单脚本轻而易举地分析**。 |

> [!info] 两个对比案例（p75-p76，必记）
> **案例一（SSN 抽取）**：你拿到某个遗留系统的数据文件（原书脚注：**"All software becomes legacy software as soon as it's written."**——**所有软件一旦写出来就成了遗留软件**），你知道的不多，只知道它维护着一份客户的社会安全号码列表，你需要找出来并提取。
> - **纯文本 + 有意义的标签**：`<FIELD10>123-45-6789</FIELD10>` → 你**认出了 SSN 的格式**，可以**快速写个小程序提取**——**即使你对文件中其他任何东西都一无所知**。
> - **二进制式**：`AC27123456789B11P`、`XY43567890123QTYL`、`6T2190123456788AM` → **你可能不会那么容易认出这些数字的意义**。
> - **进一步改进**：`FIELD10` 帮不上什么忙；改成 `<SOCIAL-SECURITY-NO>123-45-6789</SOCIAL-SECURITY-NO>` 就让这个练习变成**不用动脑的事**，而且**确保这些数据会比任何创建它的项目活得更久**。
> - **原书的术语区分**：这是 **human readable（人类可读）** 与 **human understandable（人类可理解）** 之间的差别。
>
> **案例二（配置文件）**：假设你有一个大型应用的生产部署，带一个复杂的**站点特定配置文件**。如果这个文件是纯文本，你可以：
> - **把它放进版本控制系统**（Topic 19, p84）→ **自动保留所有变更的历史**
> - 用 **diff / fc** 这类文件比较工具**一眼看出改了什么**
> - 用 **sum 生成校验和**，监控文件是否被**意外（或恶意）修改**

#### The Unix Philosophy（p76，独立小节）

> [!note] Unix 哲学与纯文本的关系
> Unix 著名的设计哲学：**小而锋利的工具，每个都旨在把一件事做好**。
> **这个哲学得以成立，靠的是一个共同的底层格式——面向行的纯文本文件。**
> 用于系统管理的数据库（用户与密码、网络配置等）**全部保存为纯文本文件**。（某些系统还维护某种数据库的二进制形式作为性能优化，**而纯文本版本被保留为二进制版本的接口**。）
> **崩溃恢复场景**：系统崩溃时，你可能**只面对一个最小环境**来恢复它（例如**你可能无法访问图形驱动**）。这种情境**真的会让你感激纯文本的简单**。
> **搜索**：纯文本也更容易搜索。**如果你记不清哪个配置文件管理你的系统备份，`grep -r backup /etc` 就能告诉你。**

#### Lowest Common Denominator（p77）

> **"Even in the future of blockchain-based intelligent agents that travel the wild and dangerous internet autonomously, negotiating data interchange among themselves, the ubiquitous text file will still be there."**
> （**即使在"基于区块链的智能体自主地在狂野危险的互联网上穿行、彼此协商数据交换"的未来，无处不在的文本文件仍会在那里。**）
> 在**异构环境**中，**纯文本的优势可以超过它所有的缺点**。你需要确保所有各方**能用一个共同的标准通信**——**纯文本就是那个标准**。

#### Challenges（p77）

| Challenge | 思路拆解 |
|---|---|
| **设计一个小地址簿数据库**（姓名、电话等），用你选的语言**用一种直接的二进制表示**。**在做本挑战的其余部分之前先做这一步。** 然后：<br>– 用 **XML 或 JSON** 把该格式翻译成纯文本格式<br>– **对两个版本**，都添加一个名为 `directions` 的**新的、变长字段**（你可能会在里面填写去某人家里的路线）<br>关于**版本管理与可扩展性**会出现什么问题？哪种形式更容易修改？**转换已有数据**又如何？ | 这是**体验式**练习，关键是"**先做二进制版再读题**"——目的是让你**亲身撞上**二进制格式的三个痛点：① **变长字段需要长度前缀或分隔符**；② **加字段 = 改格式版本，老数据要迁移**；③ **没有自描述能力，你必须额外维护一份 schema**。而 JSON/XML 版加字段几乎无痛，且**老解析器可以容忍未知字段**。 |

---

### Topic 17：Shell Games（p78）

> [!abstract] 本节主线
> 每个木工都需要一张**好的、结实的、可靠的工作台**。工作台**成为木工房的中心**，匠人在工件成形的过程中一次次回到它那里。
> **对于操作文本文件的程序员，那张工作台就是命令行 shell。**

#### GUI vs Shell（p78-p79）

| 立场 | 内容 |
|---|---|
| 从 shell 提示符能做什么 | 调用**你的全部工具曲目**，用**管道**把它们以**原开发者做梦都没想到的方式**组合起来；**启动应用、调试器、浏览器、编辑器、工具**；**搜索文件、查询系统状态、过滤输出**；**通过给 shell 编程**，为你常做的活动**构建复杂的宏命令** |
| 对 GUI/IDE 一代的质疑 | "难道点来点去不能同样做得好吗？" |
| **作者的回答** | **"The simple answer is 'no.'"** |
| GUI 的长处 | GUI 很棒，对**某些简单操作**更快更方便。**移动文件、读写邮件、构建和部署项目**——这些你可能想在图形环境里做 |
| **只用 GUI 的代价** | **你无法自动化常见任务**；**你无法使用可用工具的全部能力**；**你无法组合你的工具来创建定制的宏工具** |
| **核心双关（必背）** | GUI 的好处是 **WYSIWYG**——**what you see is what you get**。<br>GUI 的坏处是 **WYSIAYG**——**what you see is all you get**（你看到的就是你能得到的全部）。 |

> [!note] 为什么 GUI 必然受限
> **"GUI environments are normally limited to the capabilities that their designers intended. If you need to go beyond the model the designer provided, you are usually out of luck—and more often than not, you do need to go beyond the model."**
> **任何一个工具的范围，通常被限定在该工具被期望执行的任务上。**
> 例子：你需要**把一个代码预处理器集成进你的 IDE**（用来实现契约式设计、多处理 pragma 之类）——**除非 IDE 的设计者显式提供了这个能力的钩子，你做不到**。
> Pragmatic Programmers **不只是**写代码、或开发对象模型、或写文档、或自动化构建过程——**我们所有这些都做**。

#### Tip 26：Use the Power of Command Shells（p79）

> **收益**：**"Gain familiarity with the shell, and you'll find your productivity soaring."**
> **原书实例**（需要列出你的 Java 代码显式导入的所有唯一包名，存到文件 `list`）：

```sh
# sh/packages.sh
grep '^import ' *.java |
  sed -e's/^import  *//' -e's/;.*$//' |
  sort -u >list
```

> **给新手的话**：如果你没花多少时间探索你所用系统的命令 shell 的能力，这可能看起来令人生畏。**但投入一些精力去熟悉你的 shell，事情很快就会开始各就各位。玩一玩你的命令 shell，你会惊讶于它让你多么更有生产力。**

#### A Shell of Your Own 定制你的 shell（p79-p80）

常见改动（原书四项）：

| 改动 | 说明 |
|---|---|
| **设置配色主题** | "**Many, many hours can be spent trying out every single theme that's available online for your particular shell.**"（可以花上许多许多小时，把你这个 shell 在网上能找到的每一个主题都试一遍。） |
| **配置提示符** | 提示符可以配置成**显示几乎任何你想要的信息**（以及一堆你永远不想要的东西）。**个人偏好在这里就是一切**——作者**倾向简单的提示符**，带**缩短的当前目录名、版本控制状态和时间** |
| **别名与 shell 函数** | 把你常用的命令变成简单别名： |

```sh
alias apt-up='sudo apt-get update && sudo apt-get upgrade'
alias rm ='rm -iv'
```

> 第一个别名解决"**永远记不住是先 update 再 upgrade 还是先 upgrade 再 update**"；第二个解决"**用 rm 误删文件的次数刚好比你容忍的多一次**"——让它**以后总是提示**。

| 改动 | 说明 |
|---|---|
| **命令补全** | 多数 shell 会补全命令名和文件名：**打前几个字符、按 tab、它会填上它能填的**。但你可以**更进一步**：配置 shell **识别你正在输入的命令并提供上下文相关的补全**。**有些甚至会根据当前目录定制补全**。 |

> **"You'll spend a lot of time living in one of these shells. Be like a hermit crab and make it your own home."**（你会花很多时间住在这些 shell 之一里面。**像寄居蟹一样，把它变成你自己的家**。）

#### Challenges（p80）

| Challenge | 思路拆解 |
|---|---|
| ① **你现在有没有在 GUI 里手工做的事？**你有没有给同事传递过包含一串"点这个按钮""选这个项"步骤的指示？**这些能被自动化吗？** | 判据很实用：**凡是你要写给别人看的"点击步骤"，本质上就是一段待自动化的脚本**。 |
| ② **每当你换到一个新环境，务必去查明有哪些 shell 可用。看看你能不能把你当前的 shell 带过去。** | 与 Topic 6 的 "Experiment with different environments" 呼应；也降低"环境切换即生产力归零"的风险。 |
| ③ **调研你当前 shell 的替代品。如果你遇到一个你的 shell 解决不了的问题，看看另一个 shell 会不会处理得更好。** | 别把 shell 当信仰——这直接呼应 Topic 11 Reversibility / Tip 19 Forgo Following Fads。 |

---

### Topic 18：Power Editing（p81）

> [!abstract] 本节主线
> **"this applies to editors more than to any other software tool"**（工具是双手的延伸这件事，对编辑器的适用程度**超过任何其他软件工具**）。因为**文本是编程的基本原材料**，你需要能**尽可能不费力地操纵文本**。

#### Tip 27：Achieve Editor Fluency（p81）

> [!note] 20 周年版相对第 1 版的一个立场软化（必记）
> **第 1 版**：我们建议**用单一编辑器做所有事**——代码、文档、备忘录、系统管理等等。
> **第 2 版**：**"We've softened that position a little. We're happy for you to use as many editors as you want. We'd just like you to be working toward fluency in each."**
> （我们**稍微软化了那个立场**。你用多少编辑器我们都无所谓。**我们只希望你在每一个上面都朝着"流利"努力**。）

**收益有多大？** 原书给了一个具体数字：
> **如果你把编辑效率提高 4%，而你每周编辑 20 小时，一年下来你可能真的多获得一周的时间。**

**但那不是真正的收益。**
> **"the major gain is that by becoming fluent, you no longer have to think about the mechanics of editing. The distance between thinking something and having it appear in an editor buffer drop way down. Your thoughts will flow, and your programming will benefit."**
> （**主要的收益是：通过变得流利，你不再需要思考编辑的机械动作**。**从"想到某件事"到"它出现在编辑器缓冲区里"之间的距离大幅缩短。你的思维会流动，你的编程会受益。**）
> 类比：**教过别人开车的人会明白——一个必须思考自己每个动作的人，与一个本能地操控汽车的老司机之间的差别。**

#### What Does "Fluent" Mean? —— 流利度自检清单（p81-p82）

> [!question] 原书给出的挑战清单（逐条自测）
> - [ ] 编辑文本时，能按**字符、词、行、段落**移动和做选区
> - [ ] 编辑代码时，能按**各种语法单元**移动（**匹配的分隔符、函数、模块**……）
> - [ ] 改动后能**重新缩进代码**
> - [ ] 能用**单条命令**注释/取消注释代码块
> - [ ] **撤销与重做**
> - [ ] 把编辑器窗口**分割成多个面板**，并在其间导航
> - [ ] **跳转到指定行号**
> - [ ] **对选中的行排序**
> - [ ] 搜索**字符串和正则表达式**，并能**重复上一次搜索**
> - [ ] **基于选区或模式匹配临时创建多个光标**，并在每个光标处**并行编辑**文本
> - [ ] 在**当前项目中显示编译错误**
> - [ ] **运行当前项目的测试**
>
> **"Can you do all this without using a mouse/trackpad?"**（以上这些，你能**不用鼠标/触控板**做到吗？）
> **"You might say that your current editor can't do some of these things. Maybe it's time to switch?"**

#### Moving Toward Fluency 通往流利的配方（p82）

> [!note] 作者的前提
> **"We doubt there are more than a handful of people who know all the commands in any particular powerful editor. We don't expect you to, either."**
> （我们怀疑**知道某个强大编辑器全部命令的人不超过一把**。我们也不指望你全知道。）
> **更 pragmatic 的做法**：**学那些让你生活更轻松的命令**。

**配方（三步，很简单）**：
1. **观察自己编辑时的样子**。**每当你发现自己在做重复的事，养成习惯去想"一定有更好的办法"。然后找到它。**
2. 一旦发现一个**新的、有用的特性**，你需要**把它装进肌肉记忆**，好让你**不加思考就能用**。
3. **我们知道的唯一方法就是重复**。**有意识地去寻找使用你新超能力的机会，理想情况下一天用很多次。大约一周后，你会发现你不加思考就用上了它。**

#### Growing Your Editor 扩展你的编辑器（p82-p83）

- 大多数强大的代码编辑器**围绕一个基本核心构建，然后通过扩展来增强**。许多扩展**随编辑器附带**，其他**可以后加**。
- **当你撞上你所用编辑器的某个明显限制时，四处搜搜有没有能做这事的扩展。**"**The chances are that you are not alone in needing that capability**"——你很可能不是唯一需要这个能力的人，运气好的话别人已经发布了他们的解法。
- **再进一步**：**钻研你的编辑器的扩展语言**，搞清怎么用它**自动化你做的那些重复的事**。**常常你只需要一两行代码。**
- **有时你会走得更远，发现自己写了一个完整的扩展。如果是这样，把它发布出来：如果你有这个需求，别人也会有。**

#### Challenges（p83）

| Challenge | 思路拆解 |
|---|---|
| ① **No more autorepeat（关掉自动重复）**。每个人都干过：要删掉刚打的最后那个词，就按住退格键等自动重复启动。我们打赌你的大脑干这事太多，已经能**相当精确地判断何时松手**。**所以，关掉自动重复**，改为学习**按字符、词、行、块来移动、选择和删除**的键序列 | 这是把"机械动作"从"等待硬件重复"升级为"**语义化操作**"。关掉 autorepeat 是**强制自己用语义命令**的物理手段。 |
| ② **This one is going to hurt（这个会痛）**。**丢掉鼠标/触控板。整整一周，只用键盘编辑。**你会发现一堆不点不点就做不到的事——**现在正是学的时候**。**把你学到的键序列记笔记**（**我们建议走老派路线，用铅笔和纸**）。**你会有几天的生产力下降。但当你学会手不离开基准键位做事，你会发现你的编辑变得比以往任何时候都更快、更流利** | 原书明确预期：**先掉生产力，再涨回来**。配套动作是"**用纸笔记键位**"——这本身就是 Topic 22 工程日记本的应用。 |
| ③ **寻找集成**。写本章时，Dave 想知道**能不能在编辑器缓冲区里预览最终排版（一个 PDF 文件）**。**一次下载之后，排版就摆在原始文本旁边，全在编辑器里**。**把你想带进编辑器的东西列一份清单，然后去找** | 这是"工具成为双手延伸"的具体化：把**反馈回路**拉进编辑器，减少上下文切换。 |
| ④ **更有野心一点：如果找不到能干你想干的事的插件或扩展，就自己写一个。** Andy 喜欢给他最喜欢的编辑器做**定制的、本地的、基于文件的 Wiki 插件**。**"If you can't find it, build it!"** | 与 Tip 16 "Make It Easy to Reuse"、Topic 18 的"发布你的扩展"一脉相承。 |

---

### Topic 19：Version Control（p84）

> [!abstract] 本节主线
> 题词：**"Progress, far from consisting in change, depends on retentiveness. Those who cannot remember the past are condemned to repeat it."** —— George Santayana, *Life of Reason*。
> **undo 键的延伸**：我们在 UI 里看重 undo 键——**一个原谅我们错误的按钮**。如果环境支持**多级 undo/redo** 更好，你能回到几分钟前。
> **"But what if the mistake happened last week, and you've turned your computer on and off ten times since then?"** → 这就是 VCS 的众多好处之一：**它是一个巨大的 undo 键——一个项目级的时间机器**，能把你送回上周那些**代码还真的能编译能跑**的美好时光。

> [!warning] 但那只是 VCS 的入门用法
> **"For many folks, that's the limit of their VCS usage. Those folks are missing out on a whole bigger world of collaboration, deployment pipelines, issue tracking, and general team interaction."**
> （对许多人来说，那就是他们用 VCS 的全部。**这些人错过了一整个更大的世界：协作、部署流水线、问题跟踪、以及一般的团队互动。**）

#### Shared Directories Are NOT Version Control（p84，独立警示小节）

| 反模式 | 后果 |
|---|---|
| **团队通过网络共享项目源文件**（内部共享或某种云存储） | **"This is not viable."** 这么做的团队**不断搞乱彼此的工作、丢失改动、破坏构建，并在停车场打群架**。<br>**"It's like writing concurrent code with shared data and no synchronization mechanism."**（这就像**写带共享数据、但没有任何同步机制的并发代码**。）→ Use version control. |
| **用了版本控制，但把主仓库放在网络盘或云盘上**（理由是"两全其美：文件随处可访问 + 云端还异地备份"） | **"Turns out that this is even worse, and you risk losing everything."**（结果证明**这更糟，你冒着丢掉一切的风险**。）<br>**原因**：**版本控制软件使用一组相互交互的文件和目录。如果两个实例同时做改动，整体状态可能被破坏，而且说不准会造成多大损害。**<br>**"And no one likes seeing developers cry."** |

#### It Starts at the Source（p85）

**VCS 跟踪你在源码和文档中做的每一个改动** → 你总能回到软件的先前版本。

**但 VCS 远不止撤销错误**。一个好的 VCS 让你**跟踪改动**，回答这些问题：
- 谁在这一行代码里做了改动？
- 当前版本与上周的版本有什么差别？
- 我们在这个发布里改了多少行代码？
- 哪些文件被改动得最频繁？

**"This kind of information is invaluable for bug-tracking, audit, performance, and quality purposes."**

**其他能力**：
- **标识发布**：一旦标识了，你总能回去**重新生成该发布**，不受后来发生的改动影响。
- **中央仓库**：VCS 可能把它维护的文件保存在一个**中央仓库**里——**归档的极佳候选**。
- **并发**：允许**两个或更多用户同时**处理同一组文件，**甚至在同一个文件里做并发改动**。系统随后**在文件被送回仓库时管理这些改动的合并**。**"Although seemingly risky, such systems work well in practice on projects of all sizes."**

#### Tip 28：Always Use Version Control（p85）

> **原文（语气极强，务必记住这个"Always"的范围）**：
> **"Always. Even if you are a single-person team on a one-week project. Even if it's a 'throw-away' prototype. Even if the stuff you're working on isn't source code."**
> **Make sure that everything is under version control**：**文档、电话号码清单、给供应商的备忘录、makefile、构建与发布流程、那个整理日志文件的shell 小脚本——一切**。
> **作者的自述**：**"We routinely use version control on just about everything we type (including the text of this book). Even if we're not working on a project, our day-to-day work is secured in a repository."**

#### Branching Out 分支（p85-p86）

| 要点 | 说明 |
|---|---|
| 是什么 | VCS 让你把**开发的孤岛**隔离到叫做 **branches（分支）**的东西里。**你可以在项目历史的任何一点创建分支**，你**在该分支里做的任何工作都与所有其他分支隔离**。未来某个时刻你可以**把该分支合并回另一个分支**，目标分支就包含了你在你的分支里做的改动 |
| 多人协作 | **多个人甚至可以在同一个分支上工作**——**在某种意义上，分支就像小型的克隆项目** |
| **好处①：隔离** | 你在一个分支开发特性 A，队友在另一个分支开发特性 B，**你们不会互相干扰** |
| **好处②（可能令人意外）：工作流核心** | **"branches are often at the heart of a team's project workflow"** |
| **作者的冷静提醒** | 版本控制分支与测试组织有一个共同点：**外面有成千上万的人告诉你"应该怎么做"，而这些建议大体上毫无意义，因为他们真正说的是"这对我有用"。**<br>→ **用版本控制；如果撞上工作流问题，搜索可能的解法；并记得随着经验积累回顾和调整你正在做的事。** |

#### A Thought Experiment 思想实验（p86）

> **场景**：把一整杯茶（英式早餐茶，加一点牛奶）泼到你的笔记本键盘上。把机器送到"聪明人吧"，让他们啧啧称奇并皱眉。买一台新电脑。带回家。
> **问题**：要把这台机器恢复到**你端起那宿命的一杯之前的那个状态**（所有 SSH 密钥、编辑器配置、shell 设置、已安装应用等等），需要多久？这是作者之一最近面对的问题。
>
> **答案**：**"Just about everything that defined the configuration and usage of the original machine was stored in version control"**，包括：
> - 所有用户偏好和 **dotfiles**
> - 编辑器配置
> - 用 **Homebrew** 安装的软件清单
> - 用来配置应用的 **Ansible 脚本**
> - 所有当前项目
>
> **"The machine was restored by the end of the afternoon."**（**那天下午结束前机器就恢复了。**）

#### Version Control as a Project Hub（p87）

虽然 VCS 在个人项目上极其有用，但**它在团队协作时才真正发挥本色**，而**其中很大一部分价值来自你如何托管你的仓库**。

- 许多 VCS **不需要任何托管**（完全去中心化，开发者**点对点**协作）。但**即使使用这些系统，也值得考虑设一个中央仓库**——因为一旦有了，你就能**利用大量集成让项目流程更顺畅**。
- 许多仓库系统是开源的，你可以在公司里自己装自己跑。**"But that's not really your line of business, so we'd recommend most people host with a third party."**（但那不是你的本行，所以我们建议大多数人用第三方托管。）

**选择托管方时该找的特性（原书清单）**：
- [ ] 良好的**安全性与访问控制**
- [ ] **直观的 UI**
- [ ] 也**能从命令行做所有事**（因为你可能需要自动化它）
- [ ] **自动化构建与测试**
- [ ] 对**分支合并**的良好支持（有时叫 **pull requests**）
- [ ] **问题管理**（**理想情况下集成进 commits 和 merges**，这样你能**保留指标**）
- [ ] **良好的报告**（**看板式的待办问题/任务展示**会非常有用）
- [ ] **良好的团队沟通**：变更时的邮件或其他通知、**wiki** 等

> [!note] 自动部署与回滚
> **"Many teams have their VCS configured so that a push to a particular branch will automatically build the system, run the tests, and if successful deploy the new code into production."**
> **"Sound scary? Not when you realize you're using version control. You can always roll it back."**（听起来吓人？**当你意识到你在用版本控制时就不吓人了。你随时可以回滚。**）

#### Challenges（p87-p88）

| Challenge | 思路拆解 |
|---|---|
| ① **知道能用 VCS 回滚到任何先前状态是一回事，但你真的能做到吗？你知道正确做这件事的命令吗？现在就学会它们，而不是等到灾难降临、你在压力之下时。** | 这是**典型的"别在火灾时学用灭火器"**。回滚命令（revert/reset/checkout 的区别）必须在**无压力时**练熟。 |
| ② **花点时间想想万一灾难发生，如何恢复你自己的笔记本环境。你需要恢复什么？**你需要的许多东西**只是文本文件**。**如果它们不在（托管在你笔记本之外的）VCS 里，想办法加进去。**然后想其他东西：**已安装的应用、系统配置等。你怎么把那些东西也表达成文本文件，好让它们也能被保存？**<br>**一个有趣的实验：一旦你有进展，找一台你不再用的旧电脑，看看你的新系统能不能用来把它配起来。** | 直接呼应 p86 的"泼茶"思想实验。核心方法论：**把环境本身变成纯文本 + 版本控制**（Ansible script、Homebrew 清单、dotfiles）。"用旧电脑验证"是**真正检验备份可用性的唯一方式**。 |
| ③ **有意识地探索你当前 VCS 和托管方那些你没在用的特性。**如果团队没用**特性分支**，试试引入；**pull/merge request** 同理；**持续集成**、**构建流水线**、甚至**持续部署**。也看看**团队沟通工具：wiki、看板之类**。<br>**"You don't have to use any of it. But you do need to know what it does so you can make that decision."**（你不必用其中任何一个。**但你确实需要知道它是干什么的，这样你才能做出那个决定。**） | 关键在最后一句：**知情才能选择**。不知情的"不用"等于没做过决策。 |
| ④ **把版本控制也用在非项目的事情上。** | 对应 Tip 28 的"Even if the stuff you're working on isn't source code"。 |

---

### Topic 20：Debugging（p88）

> [!abstract] 本节主线
> 题词：*"It is a painful thing / To look at your own trouble and know / That you yourself and no one else has made it"* —— Sophocles, *Ajax*。
> **"bug" 这个词自 14 世纪起就被用来描述"令人恐惧之物"**。**Rear Admiral Dr. Grace Hopper**（COBOL 的发明者）被认为**观察到了第一个计算机 bug**——**字面意义上的一只飞蛾**，卡在早期计算机系统的一个继电器里。技术人员报告说系统里有 "a bug"，并**尽职地把它——连翅膀一起——贴进了日志本**。
> **"Regrettably, we still have bugs in the system, albeit not the flying kind."** 但 14 世纪的"**bogeyman（妖怪）**"这个含义，现在**也许比当时更贴切**。

> [!note] 为什么调试占据你一天的大部分
> **"modern computer systems are still limited to doing what you tell them to do, not necessarily what you want them to do."**（现代计算机系统仍然**只限于做你告诉它们去做的事，而不一定是你想要它们做的事**。）
> **"No one writes perfect software, so it's a given that debugging will take up a major portion of your day."**

#### Psychology of Debugging 调试心理学（p89）

调试是**敏感、情绪化**的话题。你可能遇到**否认、指指点点、蹩脚借口、或干脆就是冷漠**，而不是把它当作一个待解的谜题来攻。

> **"Embrace the fact that debugging is just problem solving, and attack it as such."**（接受这个事实：**调试只是解决问题**，并**照此去攻它**。）

#### Tip 29：Fix the Problem, Not the Blame（p89）

> **关于甩锅**：找到别人的 bug 后，你可以花时间和精力**把 blame 加在制造它的那个肮脏的罪人身上**。**在某些工作场所这是文化的一部分，而且可能有宣泄作用。**但**在技术竞技场上，你要把注意力集中在修复问题上，而不是责备上**。
> **"It doesn't really matter whether the bug is your fault or someone else's. It is still your problem."**（这个 bug 是你的错还是别人的错**其实无关紧要**。**它仍然是你的问题**。）

#### A Debugging Mindset 调试心态（p89-p90）

> 题词：*"The easiest person to deceive is one's self."* —— Edward Bulwer-Lytton, *The Disowned*。
> 开始调试前要**采取正确的心态**：**关掉你每天用来保护自我的许多防御**、**屏蔽掉你可能承受的项目压力**、**让自己舒服**。**最重要的，记住调试的第一条规则**：

#### Tip 30：Don't Panic（p89）

> **为什么容易恐慌**：尤其是面临 deadline，或**有个紧张的老板或客户在你试图找 bug 原因时在你脖子后面喘气**。
> **做法**：**"it is very important to step back a pace, and actually think about what could be causing the symptoms that you believe indicate a bug."**

> [!warning] 三条禁令（原书明文）
> ① **"If your first reaction on witnessing a bug or seeing a bug report is 'that's impossible,' you are plainly wrong."**（如果你的第一反应是"这不可能"，**你显然错了**。）**"Don't waste a single neuron on the train of thought that begins 'but that can't happen'"**——因为**很明显它可能、而且已经发生了**。**别在这条思路上浪费一个神经元。**
> ② **Beware of myopia when debugging**（小心调试时的短视）。**"Resist the urge to fix just the symptoms you see"**——**实际的故障很可能离你观察到的东西有好几步远**，并可能牵涉若干其他相关事物。**Always try to discover the root cause of a problem, not just this particular appearance of it.**
> ③ 见下。

#### Where to Start 从哪开始（p90-p91）

**先决条件**：**"Before you start to look at the bug, make sure that you are working on code that built cleanly—without warnings. We routinely set compiler warning levels as high as possible."**
> **"It doesn't make sense to waste time trying to find a problem that the computer could find for you!"**（浪费时间去找一个**计算机本来就能替你找到**的问题，没有意义！）

**数据收集**：解决任何问题时你都需要**收集所有相关数据**。但 **bug reporting 不是一门精确的科学**。**很容易被巧合误导**，而你**浪费不起时间去调试巧合**。**你首先需要在观察上准确。**
**当 bug 报告经由第三方传来时，准确性会进一步降低**——**你可能需要真的去看报告 bug 的那个用户的实际操作**，以获得足够的细节。

> [!info] 真实案例：只会"从左下往右上"画线的程序员（p90-p91）
> 一个大型图形应用临近发布，测试人员报告：**用某支画笔作画时应用每次都崩溃**。负责的程序员争辩说没问题——他试过用它画，**好好的**。这段对话来来回回好几天，**火气迅速上升**。
> 最后把他们弄到同一个房间。测试人员选了画笔工具，**从右上角往左下角画了一笔**。应用炸了。"哦，"程序员小声说，**然后不好意思地承认他只做过从左上到右下的测试笔画，那没有暴露这个 bug。**
>
> **这个故事的两个要点**：
> 1. **你可能需要去采访报告 bug 的用户**，以便收集比你最初得到的更多的数据。
> 2. **人工测试（如程序员那单一的一笔从下到上的笔画）没有把应用练够**。**你必须残酷地测试边界条件以及真实的最终用户使用模式**，而且要**系统地做**（见 Ruthless and Continuous Testing, p275）。

#### Debugging Strategies 调试策略（p91）

#### Reproducing Bugs 复现

**"The best way to start fixing a bug is to make it reproducible. After all, if you can't reproduce it, how will you know if it is ever fixed?"**

> [!note] 但我们要的更多
> **"we want a bug that can be reproduced with a single command."**（我们要的是**能用一条命令复现**的 bug。）
> **"It's a lot harder to fix a bug if you have to go through 15 steps to get to the point where the bug shows up."**

#### Tip 31：Failing Test Before Fixing Code（p91）

> **"Sometimes by forcing yourself to isolate the circumstances that display the bug, you'll even gain an insight on how to fix it. The act of writing the test informs the solution."**
> （有时**通过强迫自己隔离出展示该 bug 的情境，你甚至会获得如何修复它的洞见**。**写测试这个行为本身会启发解法**。）

#### Tip 32：Read the Damn Error Message（p92）

> **场景**：面对 5 万行代码和滴答作响的时钟，先看看问题本身。**它是崩溃吗？**
> **作者的观察**：**"It's always surprising when we teach courses that involve programming how many developers see an exception pop up in red and immediately tab across to the code."**（我们教编程课时总很惊讶：**有多少开发者看到红色异常弹出来，就立刻切到代码那边去**。）
> **原书在此只有四个字**：**'nuf said.**（不用多说了。）

#### Bad Results 坏结果（不出崩溃时）（p92）

1. **用调试器进去，用你的失败测试触发问题**。
2. **在做任何其他事之前，先确认你在调试器里也看到了那个不正确的值**。—— **"We've both wasted hours trying to track down a bug only to discover that this particular run of the code worked fine."**（我们俩都浪费过数小时追一个 bug，最后发现**这一趟运行的代码其实是好的**。）
3. 有时问题很明显：`interest_rate` 是 **4.5** 而应该是 **0.045**。更多时候你得**看得更深**，找出这个值**为什么一开始就是错的**。
4. **确保你知道如何在调用栈上下移动并检查局部栈环境**。
5. **手边放纸笔**：我们常遇到一条线索就追下去，**结果发现没追出结果**。如果没记下开始追的时候我们在哪，**我们可能浪费很多时间才能回到那里**。

#### Sensitivity to Input Values 对输入值敏感（p92）

程序对所有测试数据都正常，在生产环境**体面地存活了第一周**，然后**喂进某个特定数据集时突然崩溃**。
- 你可以**看它崩溃的地方，然后往回推**。
- **但有时从数据入手更容易**：**拿到一份该数据集的副本，喂进本地运行的应用副本，确认它仍然崩溃。然后对数据做二分（binary chop），直到隔离出到底是哪些输入值导致了崩溃。**

#### Regressions Across Releases 跨发布回归（p93）

代码一周前还好好的，现在冒出一个 bug。**"Wouldn't it be nice if you could identify the specific change that introduced it?"** → **Binary chop time.**

#### The Binary Chop 二分（p93-p94）

**原理回顾**（每个 CS 本科生都被迫写过的二分/折半查找）：
- 在有序数组中找某个值。**逐个看**，平均要看到大约一半的条目。
- **更快的是分治**：**取数组中间的值**。若正是要找的，停。否则**把数组砍成两半**：若找到的值**大于**目标，目标必在**前半**；否则在**后半**。**在合适的子数组里重复**，很快就有结果。
- **复杂度**：**线性查找是 O(n)，二分是 O(log n)**（详见 Big-O Notation, p204）。

**调试中的三种应用**：

| 场景 | 做法 |
|---|---|
| **面对巨大的 stacktrace**，想找出到底是哪个函数把值弄错了 | **选一个位于中间的栈帧，看错误是否在那里显现**。若是 → 聚焦**之前的帧**；否则问题在**之后的帧**。**再砍。即使 stacktrace 有 64 帧，这个方法最多六次尝试就给你的答案。** |
| **某些数据集才出现的 bug** | **把数据集一分为二**，看喂进其中一个或另一个时问题是否发生。**不断划分数据**，直到得到**能展示问题的最小取值集合** |
| **团队在一批发布中引入了 bug** | **创建一个能让当前发布失败的测试**。然后**在"现在"与"最后一个已知可用的版本"之间选一个中间的发布**。再跑测试，决定如何缩小搜索。<br>**"Being able to do this is just one of the many benefits of having good version control in your projects. Indeed, many version control systems will take this further and will automate the process, picking releases for you depending on the result of the test."** |

#### Logging and/or Tracing 日志与追踪（p94）

**为什么需要**：**"Debuggers generally focus on the state of the program now."**（调试器一般关注程序**当下**的状态。）有时你需要更多——**观察程序或数据结构随时间的状态**。
**"Seeing a stack trace can only tell you how you got here directly. It typically can't tell you what you were doing prior to this call chain, especially in event-based systems."**（原书脚注：**尽管 Elm 语言确实有一个 time-traveling debugger**。）

**Tracing statements** = 你打印到屏幕或文件里的那些小诊断消息，例如 **"got here"**、**"value of x = 2"**。
> **"It's a primitive technique compared with IDE-style debuggers, but it is peculiarly effective at diagnosing several classes of errors that debuggers can't."**（相比 IDE 式调试器它是个原始技术，但**它对几类调试器无能为力的错误特别有效**。）
> **"Tracing is invaluable in any system where time itself is a factor: concurrent processes, real-time systems, and event-based applications."**（在任何**时间本身是因素**的系统里，追踪是无价的：**并发进程、实时系统、事件驱动应用**。）

**做法要点**：
- 你可以**沿调用树下钻时逐步添加追踪语句**。
- **"Trace messages should be in a regular, consistent format as you may want to parse them automatically."**（追踪消息应采用**规则的、一致的格式**，因为你可能想**自动解析**它们。）
- **例子**：追**资源泄漏**（如**不平衡的文件 open/close**）——你可以**把每一次 open 和每一次 close 都记进日志文件**，然后**用文本处理工具或 shell 命令处理该日志文件**，就能**轻易定位那次肇事的 open 发生在哪里**。

#### Rubber Ducking 橡皮鸭（p94-p95）

**做法**：**把问题解释给别人听**。那个人应该**越过你的肩膀看着屏幕，并不断点头**（像浴缸里上下浮动的橡皮鸭）。**他们不需要说一个字**；**一步一步解释代码"应该"做什么，这个简单的行为常常会让问题从屏幕上跳出来并自我宣告**。

> [!note] 为什么有效 + 词源
> **"in explaining the problem to another person you must explicitly state things that you may take for granted when going through the code yourself. By having to verbalize some of these assumptions, you may suddenly gain new insight into the problem."**
> （在向别人解释问题时，你必须**把你独自看代码时可能视为理所当然的东西明确说出来**。**由于不得不把这些假设 verbalize 出来，你可能突然获得对问题的新洞见。**）
> **如果你没有人，一只橡皮鸭、泰迪熊、或盆栽植物都行。**（原书脚注的玩笑：**"Earlier versions of the book talked about talking to your pot plant. It was a typo. Honest."**——"早先版本说的是跟你的盆栽说话。那是个笔误。真的。"）
>
> **词源**：Dave 在伦敦帝国理工读本科时，和一位叫 **Greg Pugh** 的研究助理一起大量工作（Greg 是 Dave 认识的最好的开发者之一）。**有好几个月 Greg 随身带着一只小黄橡皮鸭，编码时把它放在终端上。**Dave 过了一阵子才鼓起勇气去问……

#### Process of Elimination 排除法（p95-p96）

**你调试的代码可能是三部分的混合**：
1. 你和项目团队其他人写的**应用代码**
2. **第三方产品**（数据库、连接性、web 框架、专用通信或算法等）
3. **平台环境**（操作系统、系统库、编译器）

> **"It is possible that a bug exists in the OS, the compiler, or a third-party product—but this should not be your first thought."**
> **"It is much more likely that the bug exists in the application code under development."**
> **"It is generally more profitable to assume that the application code is incorrectly calling into a library than to assume that the library itself is broken."**
> **"Even if the problem does lie with a third party, you'll still have to eliminate your code before submitting the bug report."**

> [!warning] 真实案例："select is broken"（必记）
> 一个项目里，**一位资深工程师确信 Unix 系统上的 `select` 系统调用坏了**。任何劝说或逻辑都改变不了他的想法（**机器上其他每个网络应用都工作正常这个事实是无关紧要的**）。他**花了几周写 workaround**，**出于某种奇怪的原因，那些 workaround 似乎并没有修好问题**。
> 当他最终被迫坐下来**读 `select` 的文档**时，**他发现了问题，并在几分钟内修正了它**。
> **"We now use the phrase 'select is broken' as a gentle reminder whenever one of us starts blaming the system for a fault that is likely to be our own."**

#### Tip 33："select" Isn't Broken（p95）

> **"Remember, if you see hoof prints, think horses—not zebras. The OS is probably not broken. And select is probably just fine."**
> （**看到蹄印，想马——不要想斑马。**操作系统大概没坏，而 select 大概好好的。）
>
> **反面情况也要考虑**：如果你**"只改了一个东西"**而系统就停止工作了，**那个东西很可能就是原因**，直接地或间接地，**不管这看起来多牵强**。
> **有时那个改变的东西在你的控制之外**：**新版本的操作系统、编译器、数据库或其他第三方软件，可能会把你以前正确的代码搞得天翻地覆**。
> - **新的 bug 可能出现**
> - **你为绕过某个 bug 而写的 workaround，可能在那个 bug 被修好后反而坏掉**
> - **API 会变，功能会变**——**简而言之，这是一场全新的球赛，你必须在新条件下重新测试系统**
> → **"So keep a close eye on the schedule when considering an upgrade; you may want to wait until after the next release."**（考虑升级时**密切注意时间表**；**你可能想等到下一个发布之后再升**。）

#### The Element of Surprise 意外的元素（p96）

> **"When you find yourself surprised by a bug... you must reevaluate truths you hold dear."**
> 在那个折扣计算算法里——那个你**知道是防弹的、绝不可能是这个 bug 的原因**的——**你测试了所有边界条件吗？**那段你用了多年的代码——**它不可能还有 bug。会吗？**
> **"Of course it can."**
>
> **"The amount of surprise you feel when something goes wrong is proportional to the amount of trust and faith you have in the code being run."**（**出错时你感到的惊讶程度，与你对所运行代码的信任和信心成正比。**）

#### Tip 34：Don't Assume It—Prove It（p96）

> **"That's why, when faced with a 'surprising' failure, you must accept that one or more of your assumptions is wrong. Don't gloss over a routine or piece of code involved in the bug because you 'know' it works. Prove it. Prove it in this context, with this data, with these boundary conditions."**
>
> **除了修好它，你还要做的四件事**：
> 1. **确定为什么这个失败没有被更早发现**。考虑**是否需要修改单元测试或其他测试**，使它们**本来能抓住它**。
> 2. **如果这个 bug 是坏数据穿过若干层之后才爆炸的结果**，看看**在这些例程里做更好的参数检查是否能更早隔离它**（见 crashing early p113、assertions p115）。
> 3. **"are there any other places in the code that may be susceptible to this same bug? Now is the time to find and fix them. Make sure that whatever happened, you'll know if it happens again."**——**代码里还有别的地方易受同一个 bug 影响吗？现在就去找并修掉它们。确保不管发生了什么，它再发生时你会知道。**
> 4. **如果修这个 bug 花了很长时间，问问自己为什么。有什么你能做的，让下次修这类 bug 更容易？**也许你可以**内置更好的测试钩子**，或**写一个日志文件分析器**。
>
> **最后**：**如果这个 bug 是某人的错误假设造成的，和整个团队讨论这个问题：如果一个人误解了，那么很可能许多人也误解了。**

#### Debugging Checklist 调试检查清单（p96-p97，直接可用）

- [ ] 被报告的问题，是**底层 bug 的直接结果**，还是仅仅一个**症状**？
- [ ] 这个 bug 真的在你用的**框架**里吗？在**操作系统**里？还是在**你的代码**里？
- [ ] **如果你向同事详细解释这个问题，你会怎么说？**
- [ ] 如果可疑代码**通过了它的单元测试**，那些测试**足够完整吗**？**用这份数据跑这些测试会怎样？**
- [ ] **导致这个 bug 的条件，在系统的其他地方存在吗？**还有没有其他**仍处于幼虫期、正等着孵化**的 bug？

#### Challenges（p97）

| Challenge | 思路拆解 |
|---|---|
| **"Debugging is challenge enough."**（调试本身就够有挑战了。） | 原书在这里**故意不给 Challenge**——这是全书唯一一处用一句话打发的 Challenges 小节。可当成一个幽默注脚记：本节的内容本身（清单 + 二分 + 橡皮鸭）就是给读者的挑战。 |

---

### Topic 21：Text Manipulation（p97）

> [!abstract] 本节主线
> **Pragmatic Programmers 操纵文本，就像木工塑形木头。**
> 前面几节的工具（shell、编辑器、调试器）类似木工的**凿子、锯子、刨子**——**专门把一两件事做好的工具**。但**时不时我们需要执行某种基本工具集不容易处理的变换**。**我们需要一个通用的文本操纵工具。**

> [!info] 路由器比喻（router，注意不是网络设备）
> **文本操纵语言之于编程，就像 router（修边机）之于木工。**
> **它们吵闹、脏乱、有点蛮力。用它们犯错，整件作品都可能被毁。有些人发誓它们不该在工具箱里占位置。**
> **但在对的手里，修边机和文本操纵语言都能极其强大而多才多艺。**你可以快速**把某物修成形、做榫接、做雕刻**。**用得恰当，这些工具有着惊人的细腻与微妙。但它们需要时间才能掌握。**
> （原书脚注明确：**这里的 router 是那个让切割刀片转得非常非常快的工具，不是用来互联网络的设备**。）

#### 语言选择（p97-p98）

| 人群 | 常用工具 |
|---|---|
| Unix 开发者（**包括 macOS 用户**） | 常常喜欢用**命令 shell 的力量**，辅以 **awk 和 sed** 这类工具 |
| 偏好更结构化工具的人 | 可能更喜欢 **Python 或 Ruby** 这类语言 |

> [!note] 为什么这很重要（关键数字）
> **"These languages are important enabling technologies."** 用它们，你能**快速 hack 出工具和原型想法**——**这些工作用常规语言可能要花五到十倍的时间**。
> **"And that multiplying factor is crucially important to the kind of experimenting that we do. Spending 30 minutes trying out a crazy idea is a whole lot better than spending five hours."**
> （**花 30 分钟试一个疯狂的想法，比花 5 小时好太多了。**）
> **投入的边界**：**"Spending a day automating important components of a project is acceptable; spending a week might not be."**（**花一天自动化项目的重要组件是可以接受的；花一周可能就不行了**。）
> **引文**：Kernighan 和 Pike 在 *The Practice of Programming* [KP99] 里**用五种不同的语言构建同一个程序**。**Perl 版本最短（17 行，而 C 是 150 行）**。

#### Tip 35：Learn a Text Manipulation Language（p98）

#### 作者用 Ruby/Python 做的与本书创建相关的事（p98-p99，五个实例）

| 用途 | 做法 |
|---|---|
| **Building the Book（构建本书）** | Pragmatic Bookshelf 的构建系统**用 Ruby 写**。作者、编辑、排版、支持人员**用 Rake tasks** 来协调 PDF 和电子书的构建 |
| **Code inclusion and highlighting（代码引入与高亮）** | 我们认为**书里呈现的任何代码都应该先被测试过**（本书大部分代码都测过）。但按 **DRY 原则**，我们**不想把代码从被测程序复制粘贴进书里**——那意味着**我们在重复代码，几乎保证我们会在对应程序改动时忘记更新某个例子**。有些例子我们也不想**让你看那些让例子能编译能跑所需的全部框架代码**。<br>→ 我们转向 Ruby。**一个相对简单的脚本在我们排版本书时被调用：它提取源文件中一个命名的片段、做语法高亮、并把结果转换成我们使用的排版语言** |
| **Website update（网站更新）** | 一个简单的脚本做**部分书籍构建、提取目录、然后上传到我们网站上的该书页面**。还有一个脚本**提取书的章节并作为样章上传** |
| **Including equations（引入公式）** | 有一个 **Python 脚本把 LaTeX 数学标记转换成排版良好的文本** |
| **Index generation（索引生成）** | **大多数索引是作为独立文档创建的（这使得文档改动时难以维护）。我们的索引标记在正文里本身**，然后**一个 Ruby 脚本整理并格式化这些条目** |

> **"And so on. In a very real way, the Pragmatic Bookshelf is built around text manipulation. And if you follow our advice to keep things in plain text, then using these languages to manipulate that text will bring a whole host of benefits."**
> （**在一种非常真实的意义上，Pragmatic Bookshelf 是围绕文本操纵建起来的。**如果你听从我们的建议**把东西保存在纯文本里**，那么用这些语言操纵那些文本**会带来一大堆好处**。）

#### Exercises（p99）

| Exercise | 要求 | 思路 |
|---|---|---|
| **Exercise 11** | 你在重写一个以前用 **YAML** 作配置语言的应用。你们公司现在标准化到 **JSON**，所以你有一堆 `.yaml` 文件要转成 `.json`。**写一个脚本，接受一个目录，把每个 `.yaml` 文件转换成对应的 `.json` 文件**（`database.yaml` → `database.json`，内容是合法 JSON） | 直接练"**纯文本 + 脚本**"的组合。关键点：① 递归遍历目录；② 用现成的 YAML/JSON 库而不是手写解析；③ **保证输出是 valid JSON**（YAML 的某些特性如锚点/别名在 JSON 里没有对应物，会遇到转换损失）。 |
| **Exercise 12** | 你的团队最初选了 **camelCase** 命名，后来集体改主意换成 **snake_case**。写一个脚本**扫描所有源文件的 camelCase 名字并报告出来** | 先**只报告不改**——这是安全的设计（与 Topic 11 Reversibility 一致）：先看清单，确认没有误报（比如类名、常量、字符串字面量）。 |
| **Exercise 13** | 接着上一题，**增加自动修改一个或多个文件里那些变量名的能力**。**记得保留原始文件的备份，以防事情变得非常非常糟糕** | 备份要求是硬性的。另外要注意**改名必须一致**（声明与所有引用），这就是为什么第 12 题先做"报告"。 |

---

### Topic 22：Engineering Daybooks（p100）

> [!abstract] 本节主线
> Dave 曾在一家小型计算机制造商工作，与电子工程师（有时还有机械工程师）共事。**他们中许多人随身带着一个纸质笔记本，通常在书脊里塞着一支笔。**聊着聊着，他们会**啪地打开笔记本涂几笔**。
> Dave 最终问了那个显而易见的问题。原来**他们被训练要记工程日记本（engineering daybook）**——一种日志，记录**他们做了什么、学到的东西、想法的草图、仪表读数：基本上任何与工作有关的东西**。**笔记本写满后，他们在书脊上写下日期范围，然后把它放到书架上，挨着之前的日记本。**（**也许还有一场温和的竞赛，比谁的一套书占的书架空间最多**。）

#### 我们拿日记本做什么（p100）

**做会议笔记、草草记下自己在做什么、调试时记下变量值、留下"把东西放哪了"的提醒、记录疯狂的想法，有时就只是涂鸦。**
（原书脚注：**有证据表明涂鸦有助于集中注意力并改善认知能力**，参见 *What does doodling do?* [And10]。）

#### 日记本的三个主要好处（p100-p101）

| 好处 | 说明 |
|---|---|
| **① 它比记忆可靠** | 人们可能问"**上周你为电源问题打电话的那家公司叫什么名字？**"，你可以**往回翻一页左右**就把名字和号码给他们 |
| **② 它给你一个存放"眼下不相关"想法的地方** | **"That way you can continue to concentrate on what you are doing, knowing that the great idea won't be forgotten."**（这样你可以**继续专注于你正在做的事，知道那个好点子不会被忘掉**。） |
| **③ 它充当一种橡皮鸭**（见 p94） | **"When you stop to write something down, your brain may switch gears, almost as if talking to someone—a great chance to reflect. You may start to make a note and then suddenly realize that what you'd just done, the topic of the note, is just plain wrong."**（当你停下来写点什么时，**你的大脑可能会换挡**，几乎就像在跟某人说话——**一个反思的好机会**。**你可能刚开始做笔记，然后突然意识到你刚做的那件事——也就是这条笔记的主题——根本就是错的**。） |

**附加好处**：**时不时你可以回头看很久很久以前你在做什么**，想想那些人、那些项目、以及**那些糟糕的衣服和发型**。

#### 具体建议（p101）

> **"So, try keeping an engineering daybook. Use paper, not a file or a wiki: there's something special about the act of writing compared to typing. Give it a month, and see if you're getting any benefits."**
> （**用纸，不要用文件或 wiki：书写这个动作相比打字有某种特别之处。给它一个月，看看你是否得到了好处。**）
> 最后一句玩笑：**"If nothing else, it'll make writing your memoir easier when you're rich and famous."**（**别的都不说，等你又有钱又有名的时候，它会让你写回忆录更容易。**）

## 第 4 章 Pragmatic Paranoia（p122 / 书页 p103）

> [!abstract] 本章主线
> 本章的立场：**你不可能写出完美的软件** → 所以要用"**防御性驾驶**"的态度编码。
> 类比：人人都知道**自己才是地球上唯一的好司机**，其余人都在冲停牌、乱变道、不打转向灯。所以我们**防御性驾驶**：**在麻烦发生前就留意它、预期意外、绝不把自己放进无法脱身的处境**。
> 编程的类比很明显：我们**不断与别人的代码接口**——那些可能配不上我们高标准的代码——并处理**可能有效也可能无效的输入**。所以我们被教导要**防御性编码**：**有疑问就校验**；**用断言检测坏数据**；**不信任来自潜在攻击者或喷子的数据**；**检查一致性、给数据库列加约束**。

> [!warning] Pragmatic Programmers 更进一步：他们连自己都不信任
> **"Pragmatic Programmers take this a step further. They don't trust themselves, either."**
> 知道**没有人能写出完美的代码，包括他们自己**，Pragmatic Programmers **针对自己的错误构建防御**。
> 收尾引语（Woody Allen）：**"When everybody actually is out to get you, paranoia is just good thinking."**（当每个人真的都在算计你时，**偏执只是好的思考**。）

#### Tip 36：You Can't Write Perfect Software（p122）

> **原文开头的三连击**：**"Did that hurt? It shouldn't. Accept it as an axiom of life. Embrace it. Celebrate it."**
> **理由**：**"Because perfect software doesn't exist. No one in the brief history of computing has ever written a piece of perfect software. It's unlikely that you'll be the first."**
> **"And unless you accept this as a fact, you'll end up wasting time and energy chasing an impossible dream."**（除非你接受这个事实，否则**你最终会把时间和精力浪费在追逐一个不可能的梦上**。）

**本章五节的路线（p122-p123）**：

| 节 | 目的 |
|---|---|
| Topic 23, Design by Contract | **客户端与供应方必须就权利与责任达成一致** |
| Topic 24, Dead Programs Tell No Lies | **确保我们在排查 bug 的同时不造成损害**——**经常检查，一旦事情跑偏就终止程序** |
| Topic 25, Assertive Programming | 一种**沿途检查的简单方法**——**写主动验证你假设的代码** |
| Topic 26, How to Balance Resources | 程序越动态，你就越要**同时兼顾系统资源**（内存、文件、设备等） |
| Topic 27, Don't Outrun Your Headlights | **最重要的一节**——**始终坚持小步**，这样我们**不会掉下悬崖** |

---

### Topic 23：Design by Contract（p104）

> [!abstract] 本节主线
> 题词：*"Nothing astonishes men so much as common sense and plain dealing."* —— Ralph Waldo Emerson, *Essays*。
> **"Dealing with computer systems is hard. Dealing with people is even harder. But as a species, we've had longer to figure out issues of human interactions."**
> 几千年来人类想出的解决方案中，有一些**可以应用到写软件上**。确保 plain dealing 的最好方案之一就是**契约（contract）**。

**契约的三要素**：
1. 定义**你的权利与责任**
2. 定义**对方的权利与责任**
3. 此外还有一份关于**任何一方未能遵守契约时的后果（repercussions）**的协议

**例子**：雇佣合同规定了你的工作时间与行为准则；作为回报，公司付你薪水和其他福利。**每一方履行义务，大家都受益。**
**"Can we use the same concept to help software modules interact? The answer is 'yes.'"**

#### DBC 的三个概念（p104-p105）

来源：**Bertrand Meyer** 为 **Eiffel** 语言开发了 Design by Contract（*Object-Oriented Software Construction* [Mey97]；**部分基于 Dijkstra、Floyd、Hoare、Wirth 等人的早期工作**）。
**"What is a correct program? One that does no more and no less than it claims to do."**（什么是正确的程序？**一个不多做也不少做它声称要做的事的程序**。）** documenting 和 verifying 这个声明，就是 DBC 的核心。

| 概念 | 定义 |
|---|---|
| **Preconditions（前置条件）** | **为了使该例程能被调用，什么必须为真**；该例程的**要求**。**当其前置条件会被违反时，该例程永远不该被调用。** **传递好的数据是调用方的责任**（见 p110 的方框） |
| **Postconditions（后置条件）** | **该例程保证会做什么**；例程结束时世界的**状态**。**例程有后置条件这一事实，蕴含了它会结束：无限循环是不允许的** |
| **Class invariants（类不变式）** | **一个类保证：从调用者的视角看，这个条件永远为真**。**在例程的内部处理期间，不变式可能不成立**，但**到例程退出、控制权返回调用者时，不变式必须为真**。<br>**（注意：一个类不能对参与不变式的任何数据成员提供不受限的写访问。）** |

**契约的完整表述（必背）**：
> **"If all the routine's preconditions are met by the caller, the routine shall guarantee that all postconditions and invariants will be true when it completes."**
> （如果调用方满足了该例程的全部前置条件，该例程**应当保证**在它完成时**所有后置条件和不变式都为真**。）

**违约的后果**：如果任一方未能履行契约条款，则**调用一个（先前已约定好的）补救措施**——也许是**抛出一个异常**，或者**程序终止**。**无论发生什么，不要搞错：未能履行契约是一个 bug。** **"It is not something that should ever happen, which is why preconditions should not be used to perform things such as user-input validation."**（这不是应该发生的事，**这就是为什么前置条件不应该被用来做诸如用户输入验证之类的事情**。）

#### 代码示例：Clojure 的前置/后置条件（p105）

```clojure
(defn accept-deposit [account-id amount]
   { :pre [  (> amount 0.00)
             (account-open? account-id) ]
     :post [ (contains? (account-transactions account-id) %) ] }
  "Accept a deposit and return the new transaction id"
  ;; Some other processing goes here...
  ;; Return the newly created transaction:
   (create-transaction account-id :deposit amount))
```

**两个前置条件**：① 金额大于零；② 账户是开放的且有效（由某个叫 `account-open?` 的函数判定）。
**一个后置条件**：该函数**保证新的交易（本函数的返回值，这里用 `%` 表示）能在该账户的交易集合中被找到**。

**违规时的异常**（原样保留）：

```
Exception in thread "main"...
Caused by: java.lang.AssertionError: Assert failed: (> amount 0.0)
```
```
Exception in thread "main"...
Caused by: java.lang.AssertionError: Assert failed: (account-open? account-id)
```

#### 代码示例：Elixir 的 guard clauses（p106）

```elixir
defmodule Deposits do
  def accept_deposit(account_id, amount) when (amount > 100000) do
    # Call the manager!
  end
  def accept_deposit(account_id, amount) when (amount > 10000) do
    # Extra Federal requirements for reporting
    # Some processing...
  end
  def accept_deposit(account_id, amount) when (amount > 0) do
    # Some processing...
  end
end
```

**行为**：用足够大的金额调用会**触发额外的步骤和处理**。**试着用小于等于零的金额调用它，你会得到一个异常告诉你不能**：

```
** (FunctionClauseError) no function clause matching in Deposits.accept_deposit/2
```

> **"This is a better approach than simply checking your inputs; in this case, you simply can not call this function if your arguments are out of range."**
> （这比"只是检查你的输入"更好的做法——**在这种情况下，如果你的参数超出范围，你根本就调用不了这个函数**。）

#### Tip 37：Design with Contracts（p106）

> **与"shy code"的对照**：
> 在 Orthogonality 里我们推荐写 **"shy"（害羞）** 的代码。**这里强调的是 "lazy"（懒）代码**：
> **"be strict in what you will accept before you begin, and promise as little as possible in return."**（**在开始之前对你将接受的东西严格，对回报承诺得尽可能少**。）
> **"Remember, if your contract indicates that you'll accept anything and promise the world in return, then you've got a lot of code to write!"**（如果你的契约表示你会接受任何东西并承诺回报整个世界，那你就有**很多代码要写**了！）
> **"In any programming language, whether it's functional, object-oriented, or procedural, DBC forces you to think."**

#### Class Invariants and Functional Languages（p107）

**"It's a naming thing."** Eiffel 是 OO 语言，所以 Meyer 把这个想法命名为 "class invariant"。**但它其实更一般化——它真正指的是状态（state）**。
- OO 语言中，**状态与类的实例关联**。
- **但其他语言也有状态**。**在函数式语言中，你通常把状态传给函数并接收更新后的状态作为结果。** **不变式的概念在这些情境中同样有用。**

#### DBC and Test-Driven Development（p107，20 周年版新增讨论）

**问题**：在一个开发者已经实践**单元测试、TDD、基于属性的测试、防御性编程**的世界里，还需要 DBC 吗？
**"The short answer is 'yes.'"**

**DBC 相对于具体测试方法的优势（原书五条）**：

| # | 优势 |
|---|---|
| 1 | **DBC 不需要任何 setup 或 mocking** |
| 2 | **DBC 定义了在所有情况下成功或失败的参数**，而**测试一次只能针对一个具体案例** |
| 3 | **TDD 和其他测试只发生在构建周期里的"测试时刻"**；但 **DBC 和断言是永远的**——**贯穿设计、开发、部署和维护** |
| 4 | **TDD 不关注检查被测代码内部的不变式**，它**更偏黑盒风格，只检查公开接口** |
| 5 | **DBC 比防御性编程更高效（也更 DRY）**——在防御性编程里，**每个人都得校验数据，以防别人没做** |

> [!warning] TDD 的陷阱（作者的提醒）
> **"TDD is a great technique, but as with many techniques, it might invite you to concentrate on the 'happy path,' and not the real world full of bad data, bad actors, bad versions, and bad specifications."**
> （TDD 是个好技术，但像许多技术一样，**它可能诱使你专注于"快乐路径"，而不是那个充满坏数据、坏行为者、坏版本、坏规格的现实世界**。）

#### Implementing DBC（p108）

**核心收益（哪怕不写进代码）**：**"Simply enumerating what the input domain range is, what the boundary conditions are, and what the routine promises to deliver—or, more importantly, what it doesn't promise to deliver—before you write the code is a huge leap forward in writing better software."**
（**在写代码之前，仅仅枚举出**输入域范围是什么、边界条件是什么、以及该例程承诺交付什么——**或者更重要的，它不承诺交付什么**——**就是写出更好软件的一大飞跃**。）
**"By not stating these things, you are back to programming by coincidence"**（不陈述这些东西，你就回到了**巧合式编程**，见 p197）——**那正是许多项目开始、结束和失败的地方**。

> **"DBC is, after all, a design technique."**（DBC 归根结底是一种**设计技术**。）
> **"Even without automatic checking, you can put the contract in the code as comments or in the unit tests and still get a very real benefit."**（即使没有自动检查，你可以**把契约作为注释放进代码里、或放进单元测试里**，仍然能得到非常实在的好处。）

#### Assertions 作为 DBC 的部分模拟（p108-p109）

**为什么只是"部分"？** 原书给了四个理由：

| 限制 | 说明 |
|---|---|
| **① OO 语言里断言不会沿继承层次传播** | 这意味着**如果你覆写了基类中一个有契约的方法，实现该契约的断言不会被正确调用**（除非你**在新代码里手工复制它们**）。你**必须记得在退出每个方法前手工调用类不变式（以及所有基类的不变式）**。**基本问题是：契约不是被自动强制执行的。** |
| **② 异常可能被全局关闭或被代码忽略** | "In other environments, the exceptions generated from DBC-style assertions might be turned off globally or ignored in the code." |
| **③ 没有内置的 "old" 值概念** | 即**方法入口处那些值的原样**。如果你用断言强制契约，**你必须在前置条件里加代码保存你打算在后置条件里用到的任何信息**（如果语言允许的话）。**在 DBC 诞生的 Eiffel 语言里，你可以直接用 `old` expression。** |
| **④ 常规运行时系统和库不是为支持契约而设计的** | 所以**这些调用不被检查**。**"This is a big loss, because it is often at the boundary between your code and the libraries it uses that the most problems are detected."**（这是个大损失，因为**问题最常被测到的地方，正是你的代码与它使用的库之间的边界**。） |

#### DBC and Crashing Early（p109）

DBC 与 **crashing early** 的概念契合得很好（Topic 24, p112）。**通过用 assert 或 DBC 机制验证前置条件、后置条件和不变式，你可以早崩溃，并报告关于问题的更准确的信息。**

> **例子（必记）**：假设你有一个计算平方根的方法，它需要一个把定义域限制为正数的 DBC 前置条件。
> - **支持 DBC 的语言**：给 `sqrt` 传一个负数参数 → 你会得到一个**信息丰富的错误**，如 `sqrt_arg_must_be_positive`，**外加一个栈回溯**。
> - **Java / C / C++**：给 `sqrt` 传一个负数 → 返回特殊值 **NaN（Not a Number）**。**可能要过很久，你才试图对 NaN 做某种数学运算，然后得到令人惊讶的结果。**

#### Who's Responsible? 谁负责检查前置条件（p109-p110）

**答案**：**"the answer is neither"**——**前置条件是在调用方调用例程之后、但在例程本身被进入之前，在幕后被测的**。因此，**如果有任何显式的参数检查要做，它必须由调用方执行**，**因为例程本身永远不会看到违反其前置条件的参数**。（对于没有内建支持的语言，你需要**用一个 preamble 和/或 postamble 把被调例程包起来**检查这些断言。）

**例子**：一个从控制台读数字、调用 `sqrt` 计算平方根、并打印结果的程序。`sqrt` 有一个前置条件——**它的实参不能是负数**。如果用户在控制台输入了一个负数，**确保它永远不被传给 `sqrt` 是调用代码的责任**。这段调用代码有很多选择：
1. **终止**
2. **发出警告并读另一个数**
3. **把这个数变成正的，并在 `sqrt` 返回的结果后面附加一个 `i`**

**"Whatever its choice, this is definitely not sqrt's problem."**（不管它选哪个，**这绝对不是 sqrt 的问题**。）

> **"By expressing the domain of the square root function in the precondition of the sqrt routine, you shift the burden of correctness to the caller—where it belongs."**（通过在 sqrt 例程的前置条件里表达平方根函数的定义域，你**把正确性的负担转移到了调用方——它该在的地方**。）然后你就可以**在知道其输入会在范围内的前提下**设计 sqrt 例程。
> **"It's much easier to find and diagnose the problem by crashing early, at the site of the problem."**

#### Semantic Invariants 语义不变式（p110-p111）

**定义**：你可以用**语义不变式**来表达**不可违反的需求**，一种**"哲学契约"（philosophical contract）**。

> [!info] 真实案例：借记卡交易交换机
> 一个主要需求：**借记卡用户绝不该有同一笔交易被重复计入他们的账户**。换句话说，**无论发生什么类型的失败模式，错误都应该偏向"不处理这笔交易"，而不是"处理了一笔重复交易"。**
> **这条直接从需求推导出来的简单法则，在理清复杂的错误恢复场景时证明非常有帮助，并在许多方面指导了详细的设计与实现。**
>
> **如何表述**（原书给的例子）：**"Err in favor of the consumer."**（**出错时偏向消费者。**）
> **"This is a clear, concise, unambiguous statement that's applicable in many different areas of the system. It is our contract with all users of the system, our guarantee of behavior."**

> [!warning] 语义不变式 vs 策略（务必区分）
> **"Be sure not to confuse requirements that are fixed, inviolate laws with those that are merely policies that might change with a new management regime."**
> （**别把"固定的、不可违反的法则"与"那些可能随新管理层而改变的策略"混淆。**）
> **这就是为什么我们用"语义不变式"这个术语——它必须处于一个事物含义的核心，而不受策略心血来潮的支配**（那才是更动态的业务规则该管的事）。
> **做法**：当你找到一个合格的需求，**确保它成为你正在产出的任何文档的众所周知的一部分**——无论是**一式三份签字的需求文档里的一个项目符号**，还是**大家都能看到的公共白板上的一张大纸条**。**试着清楚、无歧义地陈述它。**

#### Dynamic Contracts and Agents（p111，20 周年版新增）

到目前为止我们把契约当作**固定的、不可变的规格**。但在**自主智能体（autonomous agents）**的图景下，**不必如此**。
**按"自主"的定义，智能体可以自由拒绝它们不愿履行的请求。**它们可以**自由地重新协商契约**——"**我不能提供那个，但如果你给我这个，那我也许能提供别的**"。
**"Certainly any system that relies on agent technology has a critical dependence on contractual arrangements—even if they are dynamically generated."**

> **作者的展望与告诫**：想象一下——**有足够多的组件和智能体，它们能在彼此之间协商自己的契约以达成某个目标，我们也许就能通过"让软件自己解决"来解决软件生产力危机。**
> **"But if we can't use contracts by hand, we won't be able to use them automatically. So next time you design a piece of software, design its contract as well."**
> （**但如果我们连手工使用契约都做不到，我们也无法自动地使用它们。所以下次你设计一块软件时，把它的契约也设计出来。**）

#### Challenges（p111）

| Challenge | 思路拆解 |
|---|---|
| **思考点：如果 DBC 这么强大，为什么它没有被更广泛地使用？**是**很难想出契约**吗？它**是否让你去思考那些你宁愿暂时忽略的问题**？它**是否强迫你去 THINK!**？**"Clearly, this is a dangerous tool!"** | 作者列的四个反问其实已经暗示了答案：**DBC 的代价是"迫使你提前思考"**，而多数人宁愿先写后想。最后一句"dangerous tool"是反讽——**它的危险在于它会让你变慢、让你无法装作不知道**。这与 Tip 2（Think! About Your Work）直接呼应。 |

#### Exercises（p111）

**Exercise 14**（答案 p298）：**设计一个厨房搅拌机（blender）的接口。**它最终会是一个**基于 web 的、IoT 化的搅拌机**，但现在**我们只需要控制它的接口**。它有**十档速度（0 表示关）**。**你不能空转它**，而且**你一次只能改变一档速度**（即从 0 到 1、从 1 到 2，**不能从 0 到 2**）。
方法是以下这些，**请添加适当的前置条件、后置条件和一个不变式**：

```java
int getSpeed()
void setSpeed(int x)
boolean isFull()
void fill()
void empty()
```

> **思路**：
> - `getSpeed()`：后置条件 = 返回值 ∈ [0, 10]
> - `setSpeed(int x)`：前置条件 = `0 <= x <= 10` **且** `isFull()` **且** `|x - getSpeed()| == 1`；后置条件 = `getSpeed() == x`
> - `fill()`：前置条件 = `!isFull()`；后置条件 = `isFull()`
> - `empty()`：前置条件 = `isFull()` **且** `getSpeed() == 0`（不能边转边倒）；后置条件 = `!isFull()`
> - **类不变式**：`0 <= speed <= 10` **且** `speed > 0 → isFull()`（**非空的容器不能空转**）
> 关键点：**"一次只能变一档"**这个约束**只能放在 `setSpeed` 的前置条件里**，而**"不能空转"既可以是不变式也可以是 setSpeed 的前置条件**——这正是本题要你权衡的地方。

**Exercise 15**（答案 p299）：**数列 0, 5, 10, 15, …, 100 中有多少个数？**

> **思路**：这是个**经典的 off-by-one（差一错误）**题。项数 = (100 − 0) / 5 + 1 = **21**。常被误答成 20。它出现在 DBC 一节，是提醒你**边界条件**的重要性。

---

### Topic 24：Dead Programs Tell No Lies（p112）

> [!abstract] 本节主线
> **"Have you noticed that sometimes other people can detect that things aren't well with you before you're aware of the problem yourself? It's the same with other people's code."**
> 如果我们某个程序开始跑偏，**有时是库或框架的例程先抓到它**。

**常见的"先被库抓到"的情况**（原书列举）：
- 我们传进去一个 **nil 值**，或一个**空列表**
- 那个 hash 里**有个缺失的 key**，或者**我们以为装着 hash 的值其实装着一个 list**
- 有个**网络错误或文件系统错误**我们没捕获，于是我们拿到了**空的或被破坏的数据**
- **几百万条指令之前的一个逻辑错误**，导致某个 **case 语句的选择器不再是预期的 1、2 或 3**，于是我们**意外地撞上了 default 分支**

> [!note] 一条直接结论
> **"That's also one reason why each and every case/switch statement needs to have a default clause: we want to know when the 'impossible' has happened."**
> （这也是为什么**每一个 case/switch 语句都必须有一个 default 子句**：**我们想知道"不可能"什么时候发生了**。）

#### 别陷入"这不可能发生"的心态（p112-p113）

**"It's easy to fall into the 'it can't happen' mentality."** 我们大多数人都写过这样的代码：**没检查文件是否成功关闭**，或**没检查那条追踪语句是否如我们预期地被写出**。而**在其它条件相同的情况下，我们大概确实不需要**——那段代码在任何正常条件下都不会失败。
**但我们是在防御性地编码。**我们在确保：
- **数据就是我们以为的那个数据**
- **生产环境里的代码就是我们以为的那份代码**
- **依赖的正确版本确实被加载了**

> **"All errors give you information. You could convince yourself that the error can't happen, and choose to ignore it. Instead, Pragmatic Programmers tell themselves that if there is an error, something very, very bad has happened."**
> （**所有错误都给你信息。**你可以说服自己那个错误不可能发生，并选择忽略它。**相反，Pragmatic Programmers 告诉自己：如果有一个错误，那么某件非常非常糟糕的事已经发生了。**）
> **"Don't forget to Read the Damn Error Message"**（见 Coder in a Strange Land, p91）。

#### Catch and Release Is for Fish（p113）

**反模式**：有些开发者觉得**捕获或 rescue 所有异常、在写某种消息之后重新抛出**是好的风格。他们的代码满是这种东西（其中**裸 `raise` 语句重新抛出当前异常**）：

```elixir
try do
   add_score_to_board(score);
rescue InvalidScore
   Logger.error("Can't add invalid score. Exiting");
   raise
rescue BoardServerDown
   Logger.error("Can't add score: board is down. Exiting");
   raise
rescue StaleTransaction
   Logger.error("Can't add score: stale transaction. Exiting");
   raise
end
```

**Pragmatic Programmers 的写法**：

```elixir
add_score_to_board(score);
```

| 偏好的理由 | 说明 |
|---|---|
| **① 应用代码不被错误处理淹没** | "the application code isn't eclipsed by the error handling" |
| **②（也许更重要）代码耦合更少** | 在那个啰嗦的版本里，我们**必须列出 `add_score_to_board` 方法可能抛出的每一个异常**。**如果那个方法的作者加了另一个异常，我们的代码就微妙地过时了**。而**在更 pragmatic 的第二版里，那个新异常被自动传播** |

> 标题双关：**"Catch and Release Is for Fish"** —— "catch and release（钓获后放生）"是**钓鱼**的术语，不是异常处理的。

#### Tip 38：Crash Early（p113）

#### Crash, Don't Trash（p113-p114）

**"One of the benefits of detecting problems as soon as you can is that you can crash earlier, and crashing is often the best thing you can do."**
**继续跑的替代方案可能是**：**把被破坏的数据写进某个至关重要的数据库**，或者**命令洗衣机进入它的第二十个连续脱水循环**。

> [!note] Erlang/Elixir 的哲学与 supervisor（必记）
> **"The Erlang and Elixir languages embrace this philosophy."**
> **Erlang 的发明者、*Programming Erlang: Software for a Concurrent World* [Arm07] 的作者 Joe Armstrong** 常被引用的一句话：
> **"Defensive programming is a waste of time. Let it crash!"**（防御性编程是浪费时间。**让它崩！**）
> **在这些环境里，程序被设计成会失败，但那个失败由 supervisors（监督者）管理。** supervisor 负责**运行代码**，并**知道在代码失败时该做什么**——可能包括**清理善后、重启它**等等。
> **那 supervisor 自己失败了怎么办？** → **它自己的 supervisor 管理那个事件**，于是形成**监督树（supervisor trees）**的设计。
> **"The technique is very effective and helps to account for the use of these languages in high-availability, fault-tolerant systems."**（这个技术非常有效，也是这些语言被用于**高可用、容错系统**的原因之一。）

> [!warning] 不适用"直接退出"的场景，但原则不变
> 在其他环境里，**简单地退出一个正在运行的程序可能不合适**：你可能**已经申请了某些可能不会被释放的资源**，或者你需要**写日志消息、整理未结的事务、或与其他进程交互**。
> **"However, the basic principle stays the same—when your code discovers that something that was supposed to be impossible just happened, your program is no longer viable. Anything it does from this point forward becomes suspect, so terminate it as soon as possible."**
> **"A dead program normally does a lot less damage than a crippled one."**（**一个死掉的程序，通常比一个残废的程序造成的损害小得多。**）

---

### Topic 25：Assertive Programming（p115）

> [!abstract] 本节主线
> 题词：*"There is a luxury in self-reproach. When we blame ourselves we feel no one else has a right to blame us."* —— Oscar Wilde, *The Picture of Dorian Gray*。
> **似乎有一条每个程序员在职业生涯早期都必须背下来的咒语**。它是计算的一个基本信条，一个我们学会应用到需求、设计、代码、注释、几乎我们做的每件事上的核心信念。它是：
> **"This can never happen…"**（这永远不可能发生……）
> 例子：**"这个应用永远不会在国外使用，为什么要国际化？"**、**"count 不可能是负数"**、**"日志不可能失败"**。
> **"Let's not practice this kind of self-deception, particularly when coding."**

#### Tip 39：Use Assertions to Prevent the Impossible（p115）

> **操作指令**：**"Whenever you find yourself thinking 'but of course that could never happen,' add code to check it."**
> **最简单的方式是用断言（assertions）。**在许多语言实现里，你会找到某种形式的 `assert` 来检查一个布尔条件。

```java
assert (result != null);
```

**在 Java 实现里，你可以（而且应该）加一个描述性字符串**：

```java
assert result != null && result.size() > 0 : "Empty result from XYZ";
```

**断言也适用于检查算法的运作**。也许你写了个聪明的排序算法叫 `my_sort`，那就检查它是否真的排好了：

```ruby
books = my_sort(find("scifi"))
assert(is_sorted?(books))
```

> [!warning] 断言 ≠ 错误处理
> **"Don't use assertions in place of real error handling. Assertions check for things that should never happen"** —— 你不会想写出这样的代码：

```ruby
puts("Enter 'Y' or 'N': ")
ans = gets[0] # Grab first character of response
assert((ch == 'Y') || (ch == 'N'))    # Very bad idea!
```

> [!info] 关于断言的实现差异（原书脚注，p115）
> **"In C and C++ these are usually implemented as macros. In Java, assertions are disabled by default. Invoke the Java VM with the `-enableassertions` flag to enable them, and leave them enabled."**
> （在 C 和 C++ 里它们通常实现为宏。**在 Java 里，断言默认是禁用的**。**用 `-enableassertions` 标志启动 JVM 来启用它们，并让它们保持启用。**）

**如果断言失败时你需要释放资源**：**"just because most assert implementations will terminate the process when an assertion fails, there's no reason why versions you write should."** 如果你需要释放资源，**捕获断言的异常或 trap 那个 exit，然后运行你自己的错误处理器**。**只要确保你在那些垂死的毫秒里执行的代码，不依赖于最初触发断言失败的那份信息。**

#### Assertions and Side Effects 断言与副作用（p116）

**"It's embarrassing when the code we add to detect errors actually ends up creating new errors."**（我们为了检测错误而加的代码，最后反而制造了新的错误——**这很尴尬**。）

**反例（别这么写）**：

```java
while (iter.hasMoreElements()) {
  assert(iter.nextElement() != null);
  Object obj = iter.nextElement();
  // ....
}
```

> **问题**：**断言里的 `.nextElement()` 调用有一个副作用——把迭代器移过了正在被取出的那个元素**，于是**这个循环只会处理集合中一半的元素**。
> **正解**：

```java
while (iter.hasMoreElements()) {
  Object obj = iter.nextElement();
  assert(obj != null);
  // ....
}
```

> [!note] 术语：Heisenbug
> **"This problem is a kind of Heisenbug—debugging that changes the behavior of the system being debugged."**
> （这个问题是一种 **Heisenbug**——**调试改变了被调试系统的行为**。）
> **作者的补充**：**"We also believe that nowadays, when most languages have decent support for iterating functions over collections, this kind of explicit loop is unnecessary and bad form."**（如今大多数语言都对"在集合上迭代的函数"有像样的支持，**这种显式循环既不必要也是坏形式**。）

#### Leave Assertions Turned On 让断言保持开启（p116-p117）

**那个常见的误解**（原书完整引用了这段"内心独白"）：
> "断言给代码增加一些开销。因为它们检查的是那些本不该发生的事，它们只会被代码里的 bug 触发。**一旦代码被测试过并发货了，它们就不再被需要，应该被关掉以让代码跑得更快。断言是一种调试设施。**"

**"There are two patently wrong assumptions here."**（这里有两个明显错误的假设）：

| # | 错误假设 | 反驳 |
|---|---|---|
| **①** | 他们假设**测试能找出所有 bug** | **"In reality, for any complex program you are unlikely to test even a minuscule percentage of the permutations your code will be put through."**（现实中，对任何复杂程序，**你连你的代码将被施加的排列组合的极小一部分都测试不到**） |
| **②** | 那些乐观主义者**忘了你的程序运行在一个危险的世界里** | 测试期间，**老鼠大概不会啃穿通信电缆**，**玩游戏的人不会耗尽内存**，**日志文件不会填满存储分区**。**但当你的程序在生产环境里运行时，这些事都可能发生。** |

> [!note] 防御的两个层次 + 那个 memorable 的比喻
> **"Your first line of defense is checking for any possible error, and your second is using assertions to try to detect those you've missed."**
> （你的**第一道防线**是**检查任何可能的错误**，你的**第二道防线**是**用断言去尝试检测那些你漏掉的**。）
> **"Turning off assertions when you deliver a program to production is like crossing a high wire without a net because you once made it across in practice. There's dramatic value, but it's hard to get life insurance."**
> （在把程序交付到生产环境时关掉断言，就像**因为你曾在练习中走过去一次，就在没有安全网的情况下走高空钢丝**。这**有戏剧价值，但你很难买得到人寿保险**。）
>
> **如果确实有性能问题**：**"turn off only those assertions that really hit you."** 上面那个排序的例子可能是你应用的关键部分，需要快——**加那个检查意味着再过一遍数据，这可能不可接受**。**那就把那一个检查做成可选的，但把其余的留下。**

#### Use Assertions in Production, Win Big Money（p117，真实案例）

> Andy 以前的一位邻居**领导一家做网络设备的小型创业公司**。他们成功的秘密之一，就是**决定在生产发布中保留断言**。
> **这些断言被精心制作，能报告导致失败的全部相关数据，并通过一个好看的 UI 呈现给最终用户。**
> **这种来自真实用户、在真实条件下的反馈水平**，让开发者能**堵住漏洞、修掉那些晦涩的、难以复现的 bug**，最终产出**异常稳定、防弹的软件**。
> **这家默默无闻的小公司产品如此扎实，很快被以数亿美元收购。**
> 作者的两字评论：**"Just sayin'."**（我就说说。）

#### Exercises（p117）

**Exercise 16**（答案 p299）：**快速现实检验。下面这些"不可能"的事，哪些可能发生？**
- 一个**少于 28 天**的月份
- 来自系统调用的错误码：**无法访问当前目录**
- 在 C++ 里：`a = 2; b = 3;` 但 **`(a + b)` 不等于 5**
- 一个**内角和 ≠ 180°** 的三角形
- 一个**不是 60 秒**的分钟
- **`(a + 1) <= a`**

> **逐条思路**：
> 1. **少于 28 天的月份** → **历史上发生过**：1582 年儒略历改格里历、1752 年英国及其殖民地改历时，都有被"跳过"的日期；某些历法改革中月份被截短。
> 2. **无法访问当前目录** → **可能**（目录被删除、权限被改、NFS 断连）。
> 3. **C++ 里 `a=2; b=3;` 但 `a+b != 5`** → **可能**：如果 `a`、`b` 是**并发被其他线程修改**的对象，或 **`operator+` 被重载**，或 **`a`/`b` 是 volatile 且被外部修改**，或**整数溢出**（不过这里 2+3 不会溢出）。
> 4. **内角和 ≠ 180° 的三角形** → **可能**：**非欧几何**下（球面上的三角形内角和 > 180°，双曲面上 < 180°）；浮点误差也算。
> 5. **不是 60 秒的分钟** → **可能**：**闰秒**（leap second，会有 61 秒的分钟；理论上也可能 59 秒）。
> 6. **`(a + 1) <= a`** → **可能**：`a` 是**整数最大值时的溢出**；或 `a` 是**浮点数且值足够大**（`a+1 == a`）；或 `a` 是 **NaN**（比较恒为假，但 `<=` 的语义）；或 **`a` 是自定义类型且 `+`/`<=` 被重载**。
>
> **这道题的教育意义**：**"不可能"是一个需要被证明的断言，不是一个可以假设的事实。**

---

### Topic 26：How to Balance Resources（p118）

> [!abstract] 本节主线
> 题词：*"To light a candle is to cast a shadow…"* —— Ursula K. Le Guin, *A Wizard of Earthsea*。
> **我们编码时都在管理资源**：**内存、事务、线程、网络连接、文件、定时器**——**所有可用性有限的东西**。
> **大多数时候资源使用遵循一个可预测的模式：你分配资源、使用它、然后释放它。**
> **然而，许多开发者对资源分配与释放没有一致的计划。**

#### Tip 40：Finish What You Start（p118）

> **含义**：**分配一个资源的函数或对象，应该负责释放它。**

#### 反例：Ruby 里共享文件句柄的坏代码（p118-p119）

原书例子（**为了清晰，省略了错误处理**）——打开一个文件、从中读客户信息、更新一个字段、并把结果写回：

```ruby
def read_customer
  @customer_file = File.open(@name + ".rec", "r+")
  @balance       = BigDecimal(@customer_file.gets)
end
def write_customer
  @customer_file.rewind
  @customer_file.puts @balance.to_s
  @customer_file.close
end
def update_customer(transaction_amount)
  read_customer
  @balance = @balance.add(transaction_amount,2)
  write_customer
end
```

**初看**：`update_customer` 看起来合理，似乎实现了我们要的逻辑。**"However, this tidiness hides a major problem."**
**问题**：`read_customer` 和 `write_customer` **紧耦合**——**它们共享实例变量 `customer_file`**。`read_customer` 打开文件并把文件引用存进 `customer_file`，然后 `write_customer` 用那个存着的引用**在结束时关闭文件**。**这个共享变量甚至没有出现在 `update_customer` 例程里。**

**后果（一个真实的维护场景）**：倒霉的维护程序员被告知规格变了——**只有在新值不为负时才更新余额**。他改了 `update_customer`：

```ruby
def update_customer(transaction_amount)
  read_customer
  if (transaction_amount >= 0.00)
    @balance = @balance.add(transaction_amount,2)
    write_customer
  end
end
```

> **"All seems fine during testing. However, when the code goes into production, it collapses after several hours, complaining of too many open files."**（测试期间一切正常。**但代码进了生产环境后，几小时后它就崩了，抱怨打开的文件太多**。）
> **原因**：**在某些情况下 `write_customer` 没有被调用。当那发生时，文件就没有被关闭。**

**一个非常糟糕的解法**（在 `update_customer` 里处理这个特例）：

```ruby
def update_customer(transaction_amount)
  read_customer
  if (transaction_amount >= 0.00)
    @balance += BigDecimal(transaction_amount, 2)
    write_customer
  else
    @customer_file.close # Bad idea!
  end
end
```

> **为什么糟糕**：这确实能修好问题（无论新余额如何，文件都会被关闭），**但这个修复现在意味着三个例程通过共享变量 `customer_file` 耦合在一起**，而且**追踪文件何时打开何时关闭会开始变得混乱**。**"We're falling into a trap... This is not balanced!"**

#### 正解一：把资源当参数传（p119-p120）

```ruby
def read_customer(file)
  @balance=BigDecimal(file.gets)
end
def write_customer(file)
  file.rewind
  file.puts @balance.to_s
end
def update_customer(transaction_amount)
  file=File.open(@name + ".rec", "r+")          # >--
  read_customer(file)                           #    |
  @balance = @balance.add(transaction_amount,2) #    |
  write_customer(file)                          #    |
  file.close                                    # <--
end
```

> **要点**：**不再持有文件引用，而是把它作为参数传递。**现在**对文件的全部责任都在 `update_customer` 例程里**：**它打开文件，并（完成它所开始的）在返回前关闭它**。这个例程**平衡了文件的使用**：**open 和 close 在同一个地方**，而且**很明显每一个 open 都会有一个对应的 close**。**这次重构还移除了一个丑陋的共享变量。**

#### 正解二：把资源的作用域限定到一个块（p120）

在许多现代语言里，你可以**把资源的生命周期限定到某种封闭的块中**。在 Ruby 里，`File.open` 有个变体**把打开的文件引用传给一个块**（这里显示在 `do` 与 `end` 之间）：

```ruby
def update_customer(transaction_amount)
  File.open(@name + ".rec", "r+") do |file|       # >--
    read_customer(file)                           #    |
    @balance = @balance.add(transaction_amount,2) #    |
    write_customer(file)                          #    |
  end                                             # <--
end
```

> **"In this case, at the end of the block the file variable goes out of scope and the external file is closed. Period. No need to remember to close the file and release the source, it is guaranteed to happen for you."**
> **"When in doubt, it always pays to reduce scope."**（有疑问时，**缩小作用域总是划算的**。）

#### Tip 41：Act Locally（p120）

#### Nest Allocations 嵌套分配（p120-p121）

**基本模式可以扩展到同时需要多个资源的例程**，只需再加两条建议：

| 建议 | 理由 |
|---|---|
| **① 以与分配相反的顺序释放资源** | **"That way you won't orphan resources if one resource contains references to another."**（这样，若一个资源包含对另一个资源的引用，你就不会**孤儿化**资源） |
| **② 在代码的不同地方分配同一组资源时，总是以相同的顺序分配它们** | **"This will reduce the possibility of deadlock."** —— **如果进程 A 已经占了 resource1 并正要占 resource2，而进程 B 已经占了 resource2 并正试图拿 resource1，这两个进程会永远等下去。** |

> **"It doesn't matter what kind of resources we're using—transactions, network connections, memory, files, threads, windows—the basic pattern applies: whoever allocates a resource should be responsible for deallocating it."**

#### Balancing Over Time 随时间平衡（p121，独立小节）

本节主要看**运行中的进程使用的短暂资源**。**"But you might want to consider what other messes you might be leaving behind."**

- **你的日志文件是怎么处理的？**你在**创建数据并消耗存储空间**。**有没有什么东西在做日志轮转（rotate）和清理？**
- **你扔下的那些非正式的调试文件呢？**
- **如果你往数据库里加日志记录了，有没有类似的流程让它们过期？**
- **"For anything that you create that takes up a finite resource, consider how to balance it. What else are you leaving behind?"**

#### Objects and Exceptions 对象与异常（p121-p122）

**分配与释放之间的平衡，让人想起面向对象类的构造器与析构器**：**类代表一个资源，构造器给你该资源类型的一个特定对象，析构器把它从你的作用域中移除**。
如果你用 OO 语言，你会发现**把资源封装进类**很有用：**每当你需要某种资源类型，就实例化那个类的一个对象**。当对象**离开作用域**、或**被垃圾回收器回收**时，**对象的析构器就释放被包装的资源**。
**"This approach has particular benefits when you're working with languages where exceptions can interfere with resource deallocation."**

#### Balancing and Exceptions（p122-p123）

**支持异常的语言会让资源释放变得棘手**：**如果抛出了一个异常，你怎么保证异常之前分配的一切都被收拾干净？**
答案在某种程度上取决于语言支持。**你一般有两个选择**：

| 选择 | 说明 |
|---|---|
| **① 使用变量作用域**（例如 **C++ 或 Rust 里的栈变量**） | 在 C++ 或 Rust 这类语言的常规作用域规则下，**当变量通过 return、块退出或异常而离开作用域时，变量的内存会被回收**。但你也可以**挂到变量的析构器上，以清理任何外部资源**。 |

```rust
{
  let mut accounts = File::open("mydata.txt")?; // >--
  // use 'accounts'                             //    |
  ...                                           //    |
}                                               // <--
// 'accounts' is now out of scope, and the file is
// automatically closed
```

| 选择 | 说明 |
|---|---|
| **② 使用 `try…catch` 块里的 `finally` 子句** | `finally` 子句**确保指定的代码无论 try…catch 块中是否抛出异常都会运行** |

```
try
  // some dodgy stuff
catch
  // exception was raised
finally
  // clean up in either case
```

#### An Exception Antipattern 异常反模式（p123）

**我们常看到人们这么写**：

```ruby
begin
   thing = allocate_resource()
   process(thing)
finally
   deallocate(thing)
end
```

> **"Can you see what's wrong? What happens if the resource allocation fails and raises an exception? The finally clause will catch it, and try to deallocate a thing that was never allocated."**
> （**如果资源分配失败并抛出了异常会怎样？finally 子句会捕获它，并试图去释放一个从未被分配过的东西。**）

**正确的模式**：

```ruby
thing = allocate_resource()
begin
   process(thing)
finally
   deallocate(thing)
end
```

> **差别只有一行**：**把 `allocate_resource()` 移到 `begin` 之外**。

#### When You Can't Balance Resources 当你无法平衡资源（p124）

有时候基本的资源分配模式就是不适用。**常见于使用动态数据结构的程序**：**一个例程分配一块内存，并把它链接进某个更大的结构，它可能在那里待上一段时间**。
**"The trick here is to establish a semantic invariant for memory allocation."**（诀窍是**为内存分配建立一个语义不变式**。）你需要**决定谁负责聚合数据结构中的数据**。**当你释放顶层结构时会发生什么？三个主要选项**：

| 选项 | 说明 |
|---|---|
| **① 顶层结构也负责释放它包含的任何子结构** | 这些结构再**递归删除它们包含的数据**，如此下去 |
| **② 顶层结构只是被释放** | **它指向的任何结构（那些没有在别处被引用的）就成了孤儿** |
| **③ 顶层结构拒绝释放自己，如果它包含任何子结构** | — |

**"The choice here depends on the circumstances of each individual data structure. However, you need to make it explicit for each, and implement your decision consistently."**
**在 C 这类过程式语言里实现这些选项可能是个问题：数据结构本身不是主动的（not active）。** 作者在这类情境下的偏好：**为每个主要结构写一个模块，提供针对该结构的标准分配与释放设施**（**这个模块也可以提供诸如调试打印、序列化、反序列化、遍历钩子之类的设施**）。

#### Checking the Balance 检查平衡（p124-p125）

**"Because Pragmatic Programmers trust no one, including ourselves, we feel that it is always a good idea to build code that actually checks that resources are indeed freed appropriately."**

**做法**：对大多数应用，这通常意味着**为每种类型的资源产出包装器（wrappers），并用这些包装器跟踪所有分配与释放**。
**在代码的某些点上，程序逻辑会规定资源应处于某种状态——用包装器来检查这一点。**
**例子**：一个服务请求的长跑程序，**大概会在其主处理循环的顶端有一个单一的、等待下一个请求到达的点**。**这是个确保"自上次执行循环以来资源使用没有增加"的好地方。**
**"At a lower, but no less useful level, you can invest in tools that (among other things) check your running programs for memory leaks."**（在更低但同样有用的层面上，你可以**投资于那些（除其他外）检查你运行中的程序是否存在内存泄漏的工具**。）

#### Challenges（p124）

| Challenge | 思路拆解 |
|---|---|
| **虽然没有保证你总能释放资源的方法，但某些设计技术在被一致应用时会有帮助。正文里我们讨论了如何为"主要数据结构"建立语义不变式来指导内存释放决策。考虑 Topic 23, Design by Contract（p104）如何能帮助细化这个想法。** | 结合点很直接：**把"谁负责释放"写进契约**——分配函数的**后置条件**可以是"调用方现在拥有该资源并负责释放"；释放函数的**前置条件**是"资源当前被持有"；**类不变式**可以是"不存在孤儿引用"。这样"责任"就从口头约定变成**可被检查的断言**。 |

#### Exercises（p124）

| Exercise | 问题 | 思路 |
|---|---|---|
| **Exercise 17**（答案 p299） | **一些 C 和 C++ 开发者刻意在释放了指针所引用的内存之后，把该指针设为 NULL。为什么这是个好主意？** | 防止**悬垂指针（dangling pointer）**与**重复释放（double free）**。`free(p)` 之后 `p` 仍指向那块已释放的地址；再 `free(p)` 是未定义行为，而 `if (p)` 也无法判断。设为 NULL 后：**重复 `free(NULL)` 是安全的 no-op**，且任何解引用都会**立刻崩溃**（对应 Tip 38 Crash Early），而不是**静默地操作已回收的内存**。 |
| **Exercise 18**（答案 p299） | **一些 Java 开发者刻意在使用完一个对象后，把该对象变量设为 NULL。为什么这是个好主意？** | 与 C 的理由**不同**：Java 有 GC，不存在悬垂指针。这里的目的是**让对象更早变为不可达**，从而**可被 GC 回收**——尤其是在**变量生命周期很长**（如长生命周期的对象字段、或仍在作用域内的局部变量）而对象本身已不再需要时。注意它可能**只对长寿命容器有意义**，对短作用域局部变量基本无用。 |

---

### Topic 27：Don't Outrun Your Headlights（p125）

> [!abstract] 本节主线
> 题词：*"It's tough to make predictions, especially about the future."* —— Lawrence "Yogi" Berra（源自一句丹麦谚语）。
> **夜间山路飙车撞毁的比喻**：州警到场，资深警官悲伤地摇头——**"Must have outrun their headlights."**（一定是**跑得超过了他们的车灯照到的范围**。）

> [!warning] 关键数据（p125，原书引用 NHTSA）
> 那辆双座跑车**比光速还快吗**？不，那个速度上限是牢牢固定的。警官指的是**驾驶员在车灯照明下及时停车或转向的能力**。
> **车灯有一定的有限射程，称为 throw distance。超过那一点，光线的扩散就太弥散而无效。**此外，**车灯只沿直线投射**，**不会照亮任何离轴的东西**，比如**弯路、山坡或路面凹陷**。
> **按美国国家公路交通安全管理局（NHTSA）**：**近光灯平均照射距离约 160 英尺**。不幸的是，**40mph 时的停车距离是 189 英尺**，而 **70mph 时是惊人的 464 英尺**。
> （脚注：**Stopping Distance = Reaction Distance + Braking Distance**，假设**平均反应时间 1.5 秒**、**减速度 17.02 ft/s²**。）
> **"So indeed, it's actually pretty easy to outrun your headlights."**

#### Tip 42：Take Small Steps—Always（p126）

> **"Always take small, deliberate steps, checking for feedback and adjusting before proceeding. Consider that the rate of feedback is your speed limit. You never take on a step or a task that's 'too big.'"**
> （**永远迈出小的、审慎的步伐，在继续之前检查反馈并调整。把"反馈的速率"当作你的速度上限。你绝不承担一个"太大"的步骤或任务。**）
>
> **在软件开发中，我们的"车灯"同样有限**：**我们不能太远地看到未来，而且你越是往离轴的方向看，就越暗。**

**什么是反馈？** —— **"Anything that independently confirms or disproves your action."**（任何**独立地证实或否证你的行动**的东西。）

| 反馈来源 | 反馈内容 |
|---|---|
| **REPL 里的结果** | 反馈你对 **API 和算法**的理解 |
| **单元测试** | 反馈你**上一次代码改动** |
| **用户演示与对话** | 反馈**功能与可用性** |

**什么是"太大"的任务？** —— **任何需要"算命（fortune telling）"的任务**。
**"Just as the car headlights have limited throw, we can only see into the future perhaps one or two steps, maybe a few hours or days at most. Beyond that, you can quickly get past educated guess and into wild speculation."**（就像车灯射程有限，我们**只能看到未来大概一两步、最多也许几小时或几天**。**超过那个范围，你会很快跨过"有根据的猜测"，进入"胡乱推测"**。）

**你可能发现自己正在滑入算命的四种情境**：
1. **估算几个月之后的完成日期**
2. **为将来的维护或可扩展性做设计规划**
3. **猜测用户未来的需求**
4. **猜测未来的技术可用性**

> [!warning] 对"难道我们不该为将来的维护做设计吗？"的回答
> **"Yes, but only to a point: only as far ahead as you can see."**（是的，但**只到某个程度为止：只到你所能看到的那么远**。）
> **"The more you have to predict what the future will look like, the more risk you incur that you'll be wrong."**（你**越要去预测未来长什么样，你就承担越大的"你会错"的风险**。）
> **替代做法**：与其**浪费精力为一个不确定的未来做设计**，你**总是可以退回到"把你的代码设计成可替换的"**。
> **"Make it easy to throw out your code and replace it with something better suited. Making code replaceable will also help with cohesion, decoupling, and DRY, leading to a better design overall."**
> （**让扔掉你的代码、换成更合适的东西变得容易。让代码可替换也会有助于内聚、解耦和 DRY，从而在整体上带来更好的设计。**）<br>—— 这与 Topic 8（ETC）里"不确定时退到 replaceable"的建议**完全一致**。

#### Black Swans 黑天鹅（p126-p127）

> **"Even though you may feel confident of the future, there's always the chance of a black swan around the corner."**
>
> **出处**：Nassim Nicholas Taleb 在 *The Black Swan: The Impact of the Highly Improbable* [Tal10] 中断言：**历史上所有重大事件都来自那些高关注度、难以预测、罕见的、超出正常预期范畴的事件**。这些**离群值虽然统计上罕见，却有不成比例的影响**。此外，**我们自己的认知偏差倾向于让我们对那些在工作边缘悄悄逼近的变化视而不见**（见 **Stone Soup and Boiled Frogs**，Topic 4）。

> [!info] 作者亲历的例子（必记）
> **在第 1 版《The Pragmatic Programmer》出版的时期，计算机杂志和在线论坛上正为一个火烧眉毛的问题激烈辩论："谁会赢得桌面 GUI 大战，Motif 还是 OpenLook？"**
> （脚注：**Motif 和 OpenLook 都是基于 X-Window 的 Unix 工作站的 GUI 标准。**）
> **"It was the wrong question. Odds are you've probably never heard of these technologies as neither 'won' and the browser-centric web quickly dominated the landscape."**
> （**那是个错误的问题。你大概从没听说过这两项技术，因为两者都没有"赢"，而"以浏览器为中心的 web"迅速统治了整个版图。**）

#### Tip 43：Avoid Fortune-Telling（p127）

> **"Much of the time, tomorrow looks a lot like today. But don't count on it."**
> （**大多数时候，明天看起来很像今天。但别指望它。**）

## 第 5 章 Bend, or Break（p147 / 书页 p129）

> [!abstract] 本章主线
> **"Life doesn't stand still. Neither can the code that we write."**（生活不静止。**我们写的代码也不能。**）
> 为了跟上今天近乎疯狂的变化节奏，我们需要**尽一切努力写出尽可能松——尽可能灵活——的代码**。否则我们可能发现**我们的代码很快过时，或者脆到没法修**，并最终**在奔向未来的疯狂冲刺中被抛在后面**。
> 在 Reversibility 里我们讲了**不可逆决策的危险**。**本章讲怎么做出可逆的决策**，好让你的代码**在一个不确定的世界里保持灵活和可适应**。

| 章节引言的路线 | Topic |
|---|---|
| **耦合**——代码各部分之间的依赖；把分离的概念保持分离 | Topic 28, Decoupling |
| **应对真实世界的四种事件处理策略** | Topic 29, Juggling the Real World |
| **函数管道**带来的更灵活、更清晰的风格（**即使你的语言不直接支持**） | Topic 30, Transforming Programming |
| OO 风格的陷阱 → **继承税**及替代方案 | Topic 31, Inheritance Tax |
| **少写代码** = 保持灵活的好办法 → 把细节移出代码 | Topic 32, Configuration |

> **"All these techniques will help you write code that bends and doesn't break."**

---

### Topic 28：Decoupling（p130）

> [!abstract] 本节主线
> 题词：*"When we try to pick out anything by itself, we find it hitched to everything else in the Universe."* —— John Muir, *My First Summer in the Sierra*。
> **"Coupling is the enemy of change, because it links together things that must change in parallel."**（**耦合是变化的敌人**，因为它**把那些必须并行变化的东西绑在一起**。）
> **后果**：这让变化更困难——**要么你花时间追踪所有需要改动的部分**，**要么你花时间纳闷：为什么你改了"仅仅一个东西"、而没改与它耦合的那些东西，事情就坏了**。

> [!info] 桥 vs 链的比喻（p130）
> 当你设计**你想要刚性的东西**（一座桥或一座塔）时，你**把组件耦合在一起**：**这些链节一起工作，使结构刚性**。
> 对比另一种：**这里没有结构刚性：单个链节可以改变，其他链节只是去适应它**。
> **"When you're designing bridges, you want them to hold their shape; you need them to be rigid. But when you're designing software that you'll want to change, you want exactly the opposite: you want it to be flexible."**

> [!warning] 耦合是**传递的**（这是最容易被低估的一点）
> **"coupling is transitive: if A is coupled to B and C, and B is coupled to M and N, and C to X and Y, then A is actually coupled to B, C, M, N, X, and Y."**

#### Tip 44：Decoupled Code Is Easier to Change（p131）

本节讲三种具体的耦合来源：
1. **Train wrecks**——方法调用链
2. **Globalization**——静态东西的危险
3. **Inheritance**——为什么子类化是危险的

> [!note] 耦合的四个症状（原书清单，可直接用来诊断项目）
> - **不相关的模块或库之间存在古怪的依赖**
> - 对一个模块的**"简单"改动，会传播到系统中不相关的模块**，或**破坏系统别处的东西**
> - **开发者害怕改代码，因为他们不确定什么会受到影响**
> - **开会时每个人都必须出席，因为没人确定谁会被一个改动影响**

#### Train Wrecks 火车残骸（p131-p132）

我们都见过（而且大概写过）这样的代码：

```java
public void applyDiscount(customer, order_id, discount) {
  totals = customer
           .orders
           .find(order_id)
           .getTotals();
  totals.grandTotal = totals.grandTotal - discount;
  totals.discount   = discount;
}
```

**问题**：这段代码**穿越了五层抽象**，从 customer 到 total amounts。
**"Ultimately our top-level code has to know that a customer object exposes orders, that the orders have a find method that takes an order id and returns an order, and that the order object has a totals object which has getters and setters for grand totals and discounts. That's a lot of implicit knowledge."**
**"But worse, that's a lot of things that cannot change in the future if this code is to continue to work. All the cars in a train are coupled together, as are all the methods and attributes in a train wreck."**

**后果演示**：假设业务决定**任何订单的折扣都不能超过 40%**。你会把强制这条规则的代码放哪儿？
你也许会说放在刚写的 `applyDiscount` 里。**"That's certainly part of the answer. But with the code the way it is now, you can't know that this is the whole answer."**——**任何地方的任何一段代码都可以设置 totals 对象里的字段**，如果那段代码的维护者没收到通知，它就不会去检查这条新策略。

**换个角度看——责任归属**：**totals 对象理应负责管理 totals。然而它并没有：它真的只是一个装了一堆字段的容器，任何人都可以查询和更新。**

#### Tip 45：Tell, Don't Ask（p132）

> **"This principle says that you shouldn't make decisions based on the internal state of an object and then update that object. Doing so totally destroys the benefits of encapsulation and, in doing so, spreads the knowledge of the implementation throughout the code."**
> （你不该**基于一个对象的内部状态做决定，然后去更新那个对象**。这么做**彻底摧毁了封装的好处**，并**把实现的知识散布到整个代码中**。）

**三步修复（原书逐步演进）**：

```java
// 第一步：把打折委托给 totals 对象
public void applyDiscount(customer, order_id, discount) {
  customer
    .orders
    .find(order_id)
    .getTotals()
    .applyDiscount(discount);
}
```

```java
// 第二步：同样的 TDA 问题存在于 customer 与其 orders 之间
// —— 不该取出它的订单列表再去搜索，而应该直接从 customer 拿到我们要的订单
public void applyDiscount(customer, order_id, discount) {
  customer
    .findOrder(order_id)
    .getTotals()
    .applyDiscount(discount);
}
```

```java
// 第三步：同样的道理适用于 order 与其 totals
// —— 外部世界凭什么要知道一个 order 的实现里用了一个单独的对象来存 totals？
public void applyDiscount(customer, order_id, discount) {
  customer
    .findOrder(order_id)
    .applyDiscount(discount);
}
```

> **"And this is where we'd probably stop."**（大概到这里我们就停了。）
>
> [!warning] TDA 不是自然法则（原书明确）
> 你可能会想，照 TDA 我们应该给 customers 加一个 `applyDiscountToOrder(order_id)` 方法。**"And, if followed slavishly, it would. But TDA is not a law of nature; it's just a pattern to help us recognize problems."**（如果**奴隶般地遵循**它，确实会。**但 TDA 不是自然法则；它只是一个帮我们识别问题的模式。**）
> 在这个例子里，**我们乐于暴露"一个 customer 有 orders"这个事实，也乐于通过向 customer 对象请求来找到其中一个 order**。**"This is a pragmatic decision."**
> **判据**：**"In every application there are certain top-level concepts that are universal. In this application, those concepts include customers and orders. It makes no sense to hide orders totally inside customer objects: they have an existence of their own."**（在每个应用中都有某些通用的顶层概念。**把它们完全藏在 customer 对象内部没有意义：它们有自己独立的存在**。）

#### The Law of Demeter 迪米特法则（p133）

**来源**：**Ian Holland** 在 80 年代末为 **Demeter 项目**写的一组**指导方针**（guidelines），用来帮开发者**保持函数更干净、更解耦**。
**原书的吐槽（脚注）**：**"So it's not really a law. It's more like The Jolly Good Idea of Demeter."**（所以它其实不是一条"法则"。**更像"迪米特的绝妙好主意"**。）

**LoD 的原始内容**：在类 C 中定义的一个方法，只应调用：
- C 中的**其他实例方法**
- **它的参数**
- **它创建的对象**（栈上和堆上）中的方法
- **全局变量**

> [!warning] 20 周年版对 LoD 的态度变化（必记）
> **"In the first edition of this book we spent some time describing the LoD. In the intervening 20 years the bloom has faded on that particular rose."**（第 1 版我们花了一些篇幅描述 LoD。**在这中间的 20 年里，那朵玫瑰已经褪色了。**）
> **两点不满**：
> ① **我们不再喜欢"全局变量"那一条**（理由见下一节）；
> ② **我们发现在实践中很难用它**——**"it's a little like having to parse a legal document whenever you call a method."**（**每次调用一个方法都得解析一份法律文件**，有点像那样。）
> **"However, the principle is still sound."**（**但那个原则仍然是健全的**。）我们只是推荐一种更简单的方式表达几乎同样的东西：

#### Tip 46：Don't Chain Method Calls（p133）

> **规则**：**"Try not to have more than one '.' when you access something."**（访问某物时，**尽量不要出现一个以上的 "."**。）
> **"access something" 也覆盖了使用中间变量的情况**（这很重要——很多人以为拆成变量就没事了）：

```ruby
# This is pretty poor style
amount = customer.orders.last().totals().amount;

# and so is this…
orders = customer.orders;
last   = orders.last();
totals = last.totals();
amount = totals.amount;
```

> [!note] 一点规则的重要例外
> **"the rule doesn't apply if the things you're chaining are really, really unlikely to change."**
> **实践判断**（原书的三级稳定性判断）：
> - **你自己应用里的任何东西** → **都应被视为很可能变化**
> - **第三方库里的任何东西** → **应被视为易变的**，**尤其当那个库的维护者已知会在发布之间改 API**
> - **随语言附带的库** → **大概相当稳定**，所以我们会乐于写出这样的代码：

```ruby
people
.sort_by {|person| person.age }
.first(10)
.map {| person | person.name }
```

> 原书的幽默：**"That Ruby code worked when we wrote the first edition, 20 years ago, and will likely still work when we enter the home for old programmers (any day now…)."**（这段 Ruby 代码在我们 20 年前写第 1 版时能跑，**而且大概在我们住进"老程序员之家"时还能跑**——那一天随时会来……）

#### Chains and Pipelines（p134-p135）

在 Topic 30 Transforming Programming（p147）里我们讨论**把函数组合成管道**。这些管道**转换数据，把它从一个函数传到下一个**。
**"This is not the same as a train wreck of method calls, as we are not relying on hidden implementation details."**（这与方法调用的火车残骸**不是一回事**，因为我们**不依赖隐藏的实现细节**。）

> **但管道确实引入耦合**：**"The format of the data returned by one function in a pipeline must be compatible with the format accepted by the next."**（管道中一个函数返回的数据格式，必须与下一个函数接受的格式兼容。）
> **"Our experience is that this form of coupling is far less a barrier to changing the code than the form introduced by train wrecks."**（**我们的经验是：这种形式的耦合，比起火车残骸引入的那种，对改代码构成的障碍要小得多**。）

#### The Evils of Globalization 全局化的祸害（p135）

**"Globally accessible data is an insidious source of coupling between application components."**（**全局可访问的数据是应用组件之间耦合的一个阴险来源**。）
**"Each piece of global data acts as if every method in your application suddenly gained an additional parameter: after all, that global data is available inside every method."**（每一块全局数据的作用，就好像**你应用里的每个方法都突然多了一个参数**——毕竟那份全局数据在**每个方法内部**都可用。）

**全局造成耦合的两个理由**：
1. **最明显的**：**对全局实现的一个改动，潜在地影响系统中的所有代码**。**"In practice, of course, the impact is fairly limited; the problem really comes down to knowing that you've found every place you need to change."**（当然实践中影响相当有限；**问题真正归结为：你得知道你已经找到了所有需要改的地方**。）
2. **当你想拆分代码时**：**Much has been made of the benefits of code reuse.** 但作者的经验是——**"reuse should probably not be a primary concern when creating code, but the thinking that goes into making code reusable should be part of your coding routine."**（**复用大概不该是创建代码时的首要关注点，但"让代码可复用"背后的那种思考应该成为你编码惯例的一部分。**）当你让代码可复用时，你**给它干净的接口，把它与你其余的代码解耦**。这让你**能抽出一个方法或模块，而不必把其他一切都拖着走**。**而如果你的代码用了全局数据，那么把它从其余部分中拆分出来就会变得困难。**
   **具体表现**：**"You'll see this problem when you're writing unit tests for code that uses global data. You'll find yourself writing a bunch of setup code to create a global environment just to allow your test to run."**（你会看到这个问题：为使用全局数据的代码写单元测试时，**你会发现自己在写一堆 setup 代码，只是为了造出一个全局环境好让测试能跑**。）

#### Tip 47：Avoid Global Data（p135）

#### Global Data Includes Singletons（p135）

上一节作者**小心地说"全局数据"而不是"全局变量"**，因为人们常说："**看！没有全局变量。我把它们全包成了一个单例对象或全局模块里的实例数据。**"

> **"Try again, Skippy. If all you have is a singleton with a bunch of exported instance variables, then it's still just global data. It just has a longer name."**
> （**再试一次吧，Skippy。如果你有的只是一个带一堆导出实例变量的单例，那它仍然只是全局数据。只不过名字更长一点。**）

**改进一点的做法**：把数据藏在方法后面——从 `Config.log_level` 变成 `Config.log_level()` 或 `Config.getLogLevel()`。
**"This is better, because it means that your global data has a bit of intelligence behind it."**——如果你决定改变 log levels 的表示方式，**你可以通过在 Config API 里做新旧映射来保持兼容性**。**"But you still have only the one set of configuration data."**（**但你仍然只有那一套配置数据**。）

#### Global Data Includes External Resources（p135）

**"Any mutable external resource is global data."** 如果你的应用使用一个**数据库、数据存储、文件系统、服务 API** 等等，它**就有落入全局化陷阱的风险**。
**"Again, the solution is to make sure you always wrap these resources behind code that you control."**（解法同样是：确保**总是把这些资源包装在你掌控的代码之后**。）

#### Tip 48：If It's Important Enough to Be Global, Wrap It in an API（p135）

#### Inheritance Adds Coupling（p135）

**"The misuse of subclassing, where a class inherits state and behavior from another class, is so important that we discuss it in its own section, Topic 31, Inheritance Tax, on page 158."**

#### Again, It's All About Change（p136）

> **"Coupled code is hard to change: alterations in one place can have secondary effects elsewhere in the code, and often in hard-to-find places that only come to light a month later in production."**
> （耦合的代码难以改变：**一处改动会在代码别处产生二次效应，而且常常是在那些难以找到的、直到一个月后才在生产环境中暴露出来的地方**。）
> **"Keeping your code shy: having it only deal with things it directly knows about, will help keep your applications decoupled, and that will make them more amenable to change."**

**补充引用**：作者在本节末尾提到他们在 2003 年 *Software Construction* 文章 **The Art of Enbugging**（https://media.pragprog.com/articles/jan_03_enbug.pdf）中讨论过 Tell, Don't Ask。

---

### Topic 29：Juggling the Real World（p137）

> [!abstract] 本节主线
> 题词：*"Things don't just happen; they are made to happen."* —— John F. Kennedy。
> **过去**（作者还有少年俊朗容貌的日子）：计算机不那么灵活，**我们通常基于它们的局限来组织我们与它们交互的方式**。
> **今天**：**"we expect more: computers have to integrate into our world, not the other way around."**（计算机必须**融入我们的世界，而不是反过来**。）而我们的世界是**混乱的**：**事情不断发生、东西被搬来搬去、我们改主意**……而我们写的应用**必须以某种方式搞清楚该做什么**。
> 本节全是关于**编写这些响应式应用**。

#### Events 事件（p137-p138）

**定义**：**"An event represents the availability of information."**（一个事件代表**信息的可用性**。）

| 来源 | 例子 |
|---|---|
| 外部世界 | **用户点击按钮**、**股票报价更新** |
| 内部 | **一个计算的结果就绪**、**一次搜索完成** |
| 甚至微不足道 | **取列表中的下一个元素** |

**为什么按事件写**：**"if we write applications that respond to events, and adjust what they do based on those events, those applications will work better in the real world. Their users will find them to be more interactive, and the applications themselves will make better use of resources."**
**"But how can we write these kinds of applications? Without some kind of strategy, we'll quickly find ourselves confused, and our applications will be a mess of tightly coupled code."**

**四种策略**：
1. **Finite State Machines（有限状态机）**
2. **The Observer Pattern（观察者模式）**
3. **Publish/Subscribe（发布/订阅）**
4. **Reactive Programming and Streams（响应式编程与流）**

#### Finite State Machines 有限状态机（p138-p141）

> [!tip] 作者的态度
> **"Dave finds that he writes code using a Finite State Machine (FSM) just about every week. Quite often, the FSM implementation will be just a couple of lines of code, but those few lines help untangle a whole lot of potential mess."**
> **"Using an FSM is trivially easy, and yet many developers shy away from them. There seems to be a belief that they are difficult, or that they only apply if you're working with hardware, or that you need to use some hard-to-understand library. None of these are true."**（以上三条**都不对**。）

**FSM 的本质**：**"A state machine is basically just a specification of how to handle events."** 它由一组状态组成，其中一个是当前状态。**对每个状态，我们列出对该状态重要的事件。对其中每个事件，我们定义系统的新当前状态。**

**例子：websocket 多部分消息**（原文描述）：
- 起始于 "Initial state"
- 收到 **header** 消息 → 转到 **"Reading message"** 状态
- 在初始状态下收到**任何其他东西**（标着星号的那条线）→ 转到 **"Error"** 状态，结束
- 在 "Reading message" 状态下：可以接受 **data 消息**（继续留在同一状态），或接受 **trailer 消息**（转到 **"Done"** 状态）。任何其他东西 → 转到 error 状态

> [!info] 建议复习原书图表：第 138 页 - 消息解析器状态图
> 状态：**Initial / Reading message / Done / Error**；转移标注为 `header`、`data`、`trailer`、`*`（任意其他）。
> 核心结论：**FSM 的价值在于"非法输入"被显式建模**——每条"其他"边都通往 Error，而不是被忽略。

**FSM 可以纯粹用数据表达**（上述解析器的转移表）：

| State | Header | Data | Trailer | Other |
|---|---|---|---|---|
| **Initial** | Reading | Error | Error | Error |
| **Reading** | Error | Reading | Done | Error |

> **"The rows in the table represent the states. To find out what to do when an event occurs, look up the row for the current state, scan along for the column representing the event, the contents of that cell are the new state."**

**实现代码**（原样保留）：

```ruby
# event/simple_fsm.rb
TRANSITIONS = {
  initial: {header: :reading},
  reading: {data: :reading, trailer: :done},
}

state = :initial

while state != :done && state != :error
  msg = get_next_message()
  state = TRANSITIONS[state][msg.msg_type] || :error
end
```

> **"The code that implements the transitions between states is on line 10. It indexes the transition table using the current state, and then indexes the transitions for that state using the message type. If there is no matching new state, it sets the state to :error."**

**Adding Actions 加动作**：纯 FSM（如上面那个）**是一个事件流解析器，它唯一的输出是最终状态**。我们可以**加在某些转移上被触发的动作**来强化它。

**例子：抽取源文件中的所有字符串**（一个字符串是引号之间的文本，但字符串里的反斜杠会转义下一个字符，所以 `"Ignore \"quotes\""` 是**一个**字符串）：

```ruby
# event/strings_fsm.rb
TRANSITIONS = {
  # current          new state          action to take
  #---------------------------------------------------------
  look_for_string: {
    '"'      => [ :in_string,       :start_new_string ],
    :default => [ :look_for_string, :ignore ],
  },
  in_string: {
    '"'      => [ :look_for_string, :finish_current_string ],
    '\\'     => [ :copy_next_char,  :add_current_to_string ],
    :default => [ :in_string,       :add_current_to_string ],
  },
  copy_next_char: {
    :default => [ :in_string,       :add_current_to_string ],
  },
}
```

**关键设计**：每个表项是**一个二元素列表**，包含**下一个状态**和**一个动作的名字**。另外**增加了指定 default 转移的能力**（当事件不匹配该状态的任何其他转移时走它）。

```ruby
# event/strings_fsm.rb
state = :look_for_string
result = []
while ch = STDIN.getc
  state, action = TRANSITIONS[state][ch] || TRANSITIONS[state][:default]
  case action
  when :ignore
  when :start_new_string
    result = []
  when :add_current_to_string
    result << ch
  when :finish_current_string
    puts result.join
  end
end
```

> **"The result of each transition is both a new state and the name of an action. We use the action name to select the code to run before we go back around the loop."**
> **变体**：**转移表可以用匿名函数或函数指针作为动作**；你可以**把实现状态机的代码包装进一个单独的类，带它自己的状态**；等等。
> **"There's nothing to say that you have to process all the state transitions at the same time."**——如果你在走"用户注册"的流程，随着他们输入详情、验证邮箱、同意那 107 条不同的法定警告……会有若干转移。**把状态保存在外部存储中，并用它来驱动一个状态机，是处理这类工作流需求的好办法。**

#### State Machines Are a Start（p141）

**"State machines are underused by developers, and we'd like to encourage you to look for opportunities to apply them. But they don't solve all the problems associated with events."**

#### The Observer Pattern 观察者模式（p141-p142）

**结构**：有一个**事件源**，叫 **observable**，以及**一份客户列表**，叫 **observers**，他们对那些事件感兴趣。
**流程**：observer **向 observable 注册它的兴趣**（通常通过**传一个将被调用的函数的引用**）。随后，**当事件发生时，observable 遍历它的 observers 列表，调用每个 observer 传给它的那个函数**。事件作为**参数**传给那次调用。

```ruby
# event/observer.rb
module Terminator
  CALLBACKS = []

  def self.register(callback)
    CALLBACKS << callback
  end

  def self.exit(exit_status)
    CALLBACKS.each { |callback| callback.(exit_status) }
    exit!(exit_status)
  end
end

Terminator.register(-> (status) { puts "callback 1 sees #{status}" })
Terminator.register(-> (status) { puts "callback 2 sees #{status}" })
Terminator.exit(99)
```

```
$ ruby event/observer.rb
callback 1 sees 99
callback 2 sees 99
```

> 例子说明：`Terminator` 模块用来终止应用。在这么做之前，**它通知所有观察者应用即将退出**。他们可能用这个通知**清理临时资源、提交数据**等等。
> （原书脚注的幽默：**"Yes, we know that Ruby already has this capability with its at_exit function."**——我们知道 Ruby 本身的 `at_exit` 就有这个能力。）
> **"There's not much code involved in creating an observable: you push a function reference onto a list, and then call those functions when the event occurs. This is a good example of when not to use a library."**（这是**不该用库**的一个好例子。）

> [!warning] Observer 模式的两个问题
> **① 耦合**：**"because each of the observers has to register with the observable, it introduces coupling."**
> **② 性能**：**"because in the typical implementation the callbacks are handled inline by the observable, synchronously, it can introduce performance bottlenecks."**
> **"This is solved by the next strategy, Publish/Subscribe."**

#### Publish/Subscribe 发布/订阅（p142）

**"Publish/Subscribe (pubsub) generalizes the observer pattern, at the same time solving the problems of coupling and performance."**

| 要点 | 说明 |
|---|---|
| 角色 | **publishers** 和 **subscribers** |
| 连接方式 | 通过 **channels（通道）** |
| 通道的实现位置 | **由一段独立的代码体实现**：**有时是一个库，有时是一个进程，有时是一个分布式基础设施**。**所有这些实现细节对你的代码是隐藏的** |
| 命名 | **每个通道都有一个名字**。**订阅者注册对一个或多个具名通道的兴趣**，**发布者往这些通道写事件** |
| 与 observer 的关键差异 | **"Unlike the observer pattern, the communication between the publisher and subscriber is handled outside your code, and is potentially asynchronous."** |
| 是否自己实现 | **"Although you could implement a very basic pubsub system yourself, you probably don't want to."** —— **大多数云服务提供商都有 pubsub 产品**，让你能连接世界各地的应用。**每种流行语言都至少有一个 pubsub 库** |
| 优点 | **"It allows code to be added and replaced, potentially while the application is running, without altering existing code."**（允许**在应用运行中添加和替换代码**，而不改动现有代码） |
| **缺点** | **"it can be hard to see what is going on in a system that uses pubsub heavily: you can't look at a publisher and immediately see which subscribers are involved with a particular message."**（**很难看清一个重度使用 pubsub 的系统里正在发生什么**：你**无法看着一个发布者就立刻看出哪些订阅者与某条特定消息有关**） |

**"Compared to the observer pattern, pubsub is a great example of reducing coupling by abstracting up through a shared interface (the channel). However, it is still basically just a message passing system. Creating systems that respond to combinations of events will need more than this, so let's look at ways we can add a time dimension to event processing."**

#### Reactive Programming, Streams, and Events（p142-p145）

**起点：电子表格**：**"If you've ever used a spreadsheet, then you'll be familiar with reactive programming. If a cell contains a formula which refers to a second cell, then updating that second cell causes the first to update as well. The values react as the values they use change."**

**数据层响应式的框架**：在浏览器领域，**React 和 Vue.js** 是当前的宠儿（**"but, this being JavaScript, this information will be out-of-date before this book is even printed"**——但既然这是 JavaScript，这个信息在本书付印前就会过时）。

**Streams 的作用**：**"It's clear that events can also be used to trigger reactions in code, but it isn't necessarily easy to plumb them in. That's where streams come in."**
**"Streams let us treat events as if they were a collection of data. It's as if we had a list of events, which got longer when new events arrive."**
**好处**：**"we can treat streams just like any other collection: we can manipulate, combine, filter, and do all the other data-ish things we know so well. We can even combine event streams and regular collections. And streams can be asynchronous, which means your code gets the opportunity to respond to events as they arrive."**

**基准**：响应式事件处理的**当前事实标准**定义在 **http://reactivex.io**（定义了一套**语言中立的原则**并文档化了若干常见实现）。书里用 **JavaScript 的 RxJs 库**。

**例子一：zip 两个流**（第一个流是五个动物名的列表；第二个流是一个**每 500ms 生成一个事件的 interval 定时器**。因为两个流被 zip 在一起，**只有在两边都有数据时才产出结果**，所以结果流**每半秒才发出一个值**）：

```javascript
// event/rx0/index.js
import * as Observable from 'rxjs'
import { logValues }   from "../rxcommon/logger.js"

let animals  = Observable.of("ant", "bee", "cat", "dog", "elk")
let ticker   = Observable.interval(500)
let combined = Observable.zip(animals, ticker)

combined.subscribe(next => logValues(JSON.stringify(next)))
```

> **"Notice the timestamps: we're getting one event from the stream every 500ms. Each event contains a serial number (created by the interval observable) and the name of the next animal from the list."**

**例子二：并行抓取远程用户信息**（用公开站点 https://reqres.in 的开放 REST 接口，通过 `GET users/«id»` 获取某个（假）用户的数据；代码抓取 ID 为 3、2、1 的用户）：

```javascript
// event/rx1/index.js
import * as Observable from 'rxjs'
import { mergeMap }    from 'rxjs/operators'
import { ajax }        from 'rxjs/ajax'
import { logValues }   from "../rxcommon/logger.js"

let users = Observable.of(3, 2, 1)

let result = users.pipe(
  mergeMap((user) => ajax.getJSON(`https://reqres.in/api/users/${user}`))
)

result.subscribe(
  resp => logValues(JSON.stringify(resp.data)),
  err  => console.error(JSON.stringify(err))
)
```

> [!info] 运行结果的核心结论（p145）
> **看时间戳：这三个请求（三个独立的流）是被并行处理的。最先返回的是 id 2，用了 82ms，接下来两个分别在 50ms 和 51ms 之后返回。**
> 核心结论：**用 `mergeMap` 把"静态 ID 列表"变成"并发请求流"，你不需要写任何显式的线程/回调管理代码就获得了并行。**

#### Streams of Events Are Asynchronous Collections（p145）

上一个例子里我们的用户 ID 列表（observable `users`）是**静态的**。**但它不必如此。**也许我们想在**用户登录我们站点时**收集这些信息。**我们只需在他们的会话被创建时生成一个包含其用户 ID 的 observable 事件**，并用那个 observable 替代静态的那个。然后我们就会**在收到这些 ID 时去抓取用户的详情**。

> **"This is a very powerful abstraction: we no longer need to think about time as being something we have to manage. Event streams unify synchronous and asynchronous processing behind a common, convenient API."**
> （**事件流把同步与异步处理统一在一个共同的、便利的 API 之后**。）

#### Events Are Ubiquitous（p145）

**"Events are everywhere. Some are obvious: a button click, a timer expiring. Other are less so: someone logging in, a line in a file matching a pattern. But whatever their source, code that's crafted around events can be more responsive and better decoupled than its more linear counterpart."**

#### Exercises（p146）

**Exercise 19**（答案 p300）：FSM 一节提到**你可以把通用的状态机实现移进它自己的类**，那个类**大概通过传入一个转移表和一个初始状态来初始化**。**试着用那种方式实现那个字符串抽取器。**

> **思路**：把 `TRANSITIONS` 表 + `state` 作为类的构造参数，把"查表 + 执行动作"的循环封装成 `process(event)` 方法。收益：状态机**可复用**、**状态可外部存储**（对应"不必一次处理所有转移"那段）。

**Exercise 20**（答案 p300）：**下列情境分别适合用（可能是组合的）哪些技术？**

| 情境 | 思路（选型分析） |
|---|---|
| ① **如果你在五分钟内收到三个"网络接口 down"事件，通知运维人员** | 需要**"时间窗口 + 计数"** → **Reactive / Streams**（`bufferTime` + `filter(count>=3)`）最合适；Observer 或 pubsub 都只能做"单个事件的通知"，做不了"事件组合"。 |
| ② **如果已过日落，且检测到楼梯底部有移动、随后楼梯顶部有移动，就打开楼上的灯** | 需要**"序列 + 条件"** → 这是**FSM**的经典场景（底部→顶部是一个状态转移），同时"已过日落"是一个外部条件；也可以用 **streams 的组合算子**。 |
| ③ **你想通知各个报表系统：一个订单已完成** | 典型的**一对多、且发送方不该知道接收方** → **pubsub**（或 observer）。**这正是原文说 pubsub 的长处：可随时增删订阅者而不改发布者。** |
| ④ **为判断一个客户是否符合车贷资格，应用需要向三个后端服务发请求并等待响应** | 需要**并发 + 汇聚** → **Reactive / Streams 的 `mergeMap` / `forkJoin`**（对应上面 reqres.in 的例子），或者 **actors**。 |

---

### Topic 30：Transforming Programming（p147）

> [!abstract] 本节主线
> 题词：*"If you can't describe what you are doing as a process, you don't know what you're doing."* —— W. Edwards Deming (attr)。
> **"All programs transform data, converting an input into an output. And yet when we think about design, we rarely think about creating transformations."**（**所有程序都转换数据，把输入变成输出。然而当我们思考设计时，我们很少去思考"创造转换"。**）我们反而去操心**类和模块、数据结构和算法、语言和框架**。
> **"We think that this focus on code often misses the point: we need to get back to thinking of programs as being something that transforms inputs into outputs. When we do, many of the details we previously worried about just evaporate. The structure becomes clearer, the error handling more consistent, and the coupling drops way down."**

#### 1970 年代 Unix 程序员的例子（p147-p148）

需求：**列出目录树中五个最长的文件**，其中"最长"=**行数最多**。
你以为他们会打开编辑器开始敲 C。**"But they wouldn't, because they are thinking about this in terms of what we have (a directory tree) and what we want (a list of files). Then they'd go to a terminal and type something like"**：

```sh
$ find . -type f | xargs wc -l | sort -n | tail -5
```

| 命令 | 作用 |
|---|---|
| `find . -type f` | 把当前目录（`.`）及其以下**所有文件（`-type f`）**的列表写到标准输出 |
| `xargs wc -l` | 从标准输入读行，并安排把它们**全部作为参数传给 `wc -l`**。`wc` 的 `-l` 选项**统计每个参数的行数**，并把每个结果写成 `"count filename"` 到标准输出 |
| `sort -n` | **假设每行以一个数字开头（`-n`）**对标准输入排序，结果写到标准输出 |
| `tail -5` | 读标准输入，只把**最后 5 行**写到标准输出 |

**在本书目录下运行的结果**：

```
 470 ./test_to_build.pml
 487 ./dbc.pml
 719 ./domain_languages.pml
 727 ./dry.pml
9561 total
```

> **"That last line is the total number of lines in all the files (not just those shown), because that's what wc does."**（最后一行是**所有文件**（不只显示的那些）的总行数，**因为那是 wc 的行为**。）
> **去掉它的方法**：**向 tail 多要一行，然后忽略最后一行**：

```sh
$ find . -type f | xargs wc -l | sort -n | tail -6 | head -5
     470 ./debug.pml
     470 ./test_to_build.pml
     487 ./dbc.pml
     719 ./domain_languages.pml
     727 ./dry.pml
```

> [!info] 建议复习原书图表：第 149 页 - 图 1 "The find pipeline as a series of transformations"
> 数据流：`name of directory →(find)→ file names →(wc)→ list of #lines and names →(sort)→ list sorted by #lines →(tail)→ last 5 + total →(head)→ last 5`。
> 核心结论：**需求"行数最多的前 5 个文件"被直接翻译成一条数据流管道**——**管道的形状就是需求的形状**，中间不需要任何"控制流"代码。

**原需求"按行数取前 5 个文件"变成了一系列转换**：
```
directory name → list of files → list with line numbers → sorted list → highest five + total → highest five
```

> **"It's almost like an industrial assembly line: feed raw data in one end and the finished product (information) comes out the other. And we like to think about all code this way."**

#### Tip 49：Programming Is About Code, But Programs Are About Data（p148）

#### Finding Transformations 找出转换（p148-p149）

**方法**：**"Sometimes the easiest way to find the transformations is to start with the requirement and determine its inputs and outputs. Now you've defined the function representing the overall program. You can then find steps that lead you from input to output. This is a top-down approach."**

**例子：文字游戏网站**——找出**由一组字母能组成的所有单词**。输入是一组字母，输出是三字母词、四字母词等等的列表：

```
"lvyin"  is transformed to  →  3 => ivy, lin, nil, yin
                               4 => inly, liny, viny
                               5 => vinyl
```

**整体技巧**：我们有一个**按"签名（signature）"给单词分组的字典**，签名的选取使得**所有含相同字母的单词会有相同的签名**。**最简单的签名函数就是单词中字母的排序列表。**然后我们可以通过**为输入串生成一个签名**，再看看字典里哪些单词（如果有）有相同签名，来查表。

**字谜查找器拆成四个转换**：

| Step | 样例数据 | 转换 |
|---|---|---|
| 初始输入 | `"ylvin"` | — |
| **Step 1** | `vin, viy, vil, vny, vnl, vyl, iny, inl, iyl, nyl, viny, vinl, viyl, vnyl, inyl, vinyl` | **三个或更多字母的所有组合** |
| **Step 2** | `inv, ivy, ilv, nvy, lnv, lvy, iny, iln, ily, lny, invy, ilnv, ilvy, lnvy, ilny, ilnvy` | **这些组合的签名** |
| **Step 3** | `ivy, yin, nil, lin, viny, liny, inly, vinyl` | **匹配任一签名的所有字典单词的列表** |
| **Step 4** | `3 => ivy, lin, nil, yin` <br> `4 => inly, liny, viny` <br> `5 => vinyl` | **按长度分组** |

#### Transformations All the Way Down 一路向下都是转换（p149-p150）

Step 1（把一个词变成三个及以上字母的所有组合的列表）**本身可以表达为一个转换列表**：

| Step | 样例数据 | 转换 |
|---|---|---|
| 初始输入 | `"vinyl"` | — |
| **Step 1.0** | `v, i, n, y, l` | 转成字符 |
| **Step 1.1** | `[], [v], [i], … [v,i], [v,n], [v,y], … [v,n,y,l], [i,n,y,l], [v,i,n,y,l]` | 取所有子集 |
| **Step 1.2** | `[v,i,n], [v,i,y], … [i,n,y,l], [v,i,n,y,l]` | 只要长于三个字符的那些 |
| **Step 1.3** | `[vin,viy, … inyl,vinyl]` | 转回字符串 |

**Elixir 实现**（原样保留）：

```elixir
# function-pipelines/anagrams/lib/anagrams.ex
defp all_subsets_longer_than_three_characters(word) do
  word
  |> String.codepoints()
  |> Comb.subsets()
  |> Stream.filter(fn subset -> length(subset) >= 3 end)
  |> Stream.map(&List.to_string(&1))
end
```

#### What's with the |> Operator?（p150-p151）

**"Elixir, along with many other functional languages, has a pipeline operator, sometimes called a forward pipe or just a pipe. All it does is take the value on its left and insert it as the first parameter of the function on its right"**：

```elixir
"vinyl" |> String.codepoints |> Comb.subsets()
# 等同于
Comb.subsets(String.codepoints("vinyl"))
```

>（其他语言可能把这个被管道的值**注入为下一个函数的最后一个参数**——**这很大程度上取决于内建库的风格**。）
> 脚注：**`|>` 作为管道的首次使用似乎可以追溯到 1994 年**，在一次关于 Isabelle/ML 语言的讨论中（https://blogs.msdn.microsoft.com/dsyme/2011/05/17/archeological-semiotics-the-birth-of-the-pipeline-symbol-1994/）。

> [!note] 管道不只是语法糖
> **"You might think that this is just syntactic sugar. But in a very real way the pipeline operator is a revolutionary opportunity to think differently. Using a pipeline means that you're automatically thinking in terms of transforming data; each time you see |> you're actually seeing a place where data is flowing between one transformation and the next."**
>
> **各语言的对应物**：**Elm 和 F# 有 `|>`**；**Clojure 有 `->` 和 `->>`**（工作方式略有不同）；**R 有 `%>%`**；**Haskell 既有管道操作符，也容易声明新的**。**在写作本书时，有人在讨论给 JavaScript 加 `|>`。**

#### Keep on Transforming…（p151-p152）

**Step 2**（把子集转成签名）——又是一个简单转换：

```elixir
defp as_unique_signatures(subsets) do
  subsets
  |> Stream.map(&Dictionary.signature_of/1)
end
```

**Step 3**（把每个签名映射到"同签名的已知单词列表"，若无则 nil；然后去掉 nil 并把嵌套列表展平）：

```elixir
defp find_in_dictionary(signatures) do
  signatures
  |> Stream.map(&Dictionary.lookup_by_signature/1)
  |> Stream.reject(&is_nil/1)
  |> Stream.concat(&(&1))
end
```

**Step 4**（按长度分组，把列表转成一个 map，键是长度，值是该长度的所有单词）：

```elixir
defp group_by_length(words) do
  words
  |> Enum.sort()
  |> Enum.group_by(&String.length/1)
end
```

**Putting It All Together**（主函数）：

```elixir
def anagrams_in(word) do
    word
    |> all_subsets_longer_than_three_characters()
    |> as_unique_signatures()
    |> find_in_dictionary()
    |> group_by_length()
end
```

**运行**：

```elixir
iex(1)> Anagrams.anagrams_in "lyvin"
%{
  3 => ["ivy", "lin", "nil", "yin"],
  4 => ["inly", "liny", "viny"],
  5 => ["vinyl"]
}
```

#### Language X Doesn't Have Pipelines（p153，独立小节）

> **"Pipelines have been around for a long time, but only in niche languages. They've only moved into the mainstream recently, and many popular languages still don't support the concept."**
> **好消息**：**"thinking in transformations doesn't require a particular language syntax: it's more a philosophy of design."**（**用转换的方式思考并不需要特定的语言语法：它更像一种设计哲学。**）你仍然**把代码构造为转换，只是把它们写成一连串赋值**：

```javascript
const content = File.read(file_name);
const lines   = find_matching_lines(content, pattern)
const result  = truncate_lines(lines)
```

> **"It's a little more tedious, but it gets the job done."**（稍微繁琐一点，但能把事办了。）

#### Why Is This So Great?（p153）

**"It's simply a chain of the transformations needed to meet our requirement, each taking input from the previous transformation and passing output to the next. That comes about as close to literate code as you can get."**（**这大概是你所能达到的最接近"文学化代码"的东西了。**）

**更深的一层 —— 与 OO 的对照**：

> **"If your background is object-oriented programming, then your reflexes demand that you hide data, encapsulating it inside objects. These objects then chatter back and forth, changing each other's state. This introduces a lot of coupling, and it is a big reason that OO systems can be hard to change."**

#### Tip 50：Don't Hoard State; Pass It Around（p153）

> **"In the transformational model, we turn that on its head. Instead of little pools of data spread all over the system, think of data as a mighty river, a flow."**
> （**不要把数据当散布在系统各处的小水池，而要把数据想成一条浩荡的河流、一股流。**）
> **"Data becomes a peer to functionality: a pipeline is a sequence of code → data → code → data…. The data is no longer tied to a particular group of functions, as it is in a class definition. Instead it is free to represent the unfolding progress of our application as it transforms its inputs into its outputs. This means that we can greatly reduce coupling: a function can be used (and reused) anywhere its parameters match the output of some other function."**
>
> **"Yes, there is still a degree of coupling, but in our experience it's more manageable than the OO-style of command and control. And, if you're using a language with type checking, you'll get compile-time warnings when you try to connect two incompatible things."**

#### What About Error Handling?（p153-p156）

**问题**：到目前为止我们的转换工作在"什么都不出错"的世界里。**如果我们只能建线性链，怎么加上错误处理所需的那些条件逻辑？**

**基本约定（核心解法）**：
> **"we never pass raw values between transformations. Instead, we wrap them in a data structure (or type) which also tells us if the contained value is valid."**
> （**我们绝不在转换之间传递裸值。相反，我们把它包进一个数据结构（或类型），这个结构还告诉我们被包含的值是否有效。**）
> **命名**：**Haskell 里叫 `Maybe`**；**F# 和 Scala 里叫 `Option`**。

**两种方式**：**在转换内部处理错误检查**，或**在外部（管道层面）处理**。

**① 先选一个表示**：Elixir 没有内建这个支持（"For our purposes this is a good thing, as we get to show an implementation from the ground up"）。Elixir 已有很强的约定：**函数倾向于返回一个元组，包含 `{:ok, value}` 或 `{:error, reason}`**：

```elixir
iex(1)> File.open("/etc/passwd")
{:ok, #PID<0.109.0>}
iex(2)> File.open("/etc/wombat")
{:error, :enoent}
```

**② 在每个转换内部处理**：

```elixir
# function-pipelines/anagrams/lib/grep.ex
def find_all(file_name, pattern) do
  File.read(file_name)
  |> find_matching_lines(pattern)
  |> truncate_lines()
end
```

> **"There's no explicit error checking here, but if any step in the pipeline returns an error tuple then the pipeline will return that error without executing the functions that follow."**
> （原书脚注的诚实补充：**"We've taken a liberty here. Technically we do execute the following functions. We just don't execute the code in them."**——**从技术上说我们**确实**执行了后面的函数。我们只是没执行其中的代码**。）

```elixir
defp find_matching_lines({:ok, content}, pattern) do
  content
  |> String.split(~r/\n/)
  |> Enum.filter(&String.match?(&1, pattern))
  |> ok_unless_empty()
end
defp find_matching_lines(error, _), do: error
# ----------
defp truncate_lines({ :ok, lines }) do
  lines
  |> Enum.map(&String.slice(&1, 0, 20))
  |> ok()
end
defp truncate_lines(error), do: error
# ----------
defp ok_unless_empty([]),     do: error("nothing found")
defp ok_unless_empty(result), do: ok(result)
defp ok(result),    do: { :ok,    result }
defp error(reason), do: { :error, reason }
```

**运行**：

```elixir
iex> Grep.find_all "/etc/passwd", ~r/www/
{:ok, ["_www:*:70:70:World W", "_wwwproxy:*:252:252:"]}
iex> Grep.find_all "/etc/passwd", ~r/wombat/
{:error, "nothing found"}
iex> Grep.find_all "/etc/koala", ~r/www/
{:error, :enoent}
```

> **"You can see that an error anywhere in the pipeline immediately becomes the value of the pipeline."**

**③ 或者在管道层面处理（and_then / bind）**：

**动机**：**"You might be looking at the find_matching_lines and truncate_lines functions thinking that we've moved the burden of error handling into the transformations. You'd be right. In a language which uses pattern matching in function calls, such as Elixir, the effect is lessened, but it's still ugly."**
**"It would be nice if Elixir had a version of the pipeline operator |> that knew about the :ok/:error tuples and which short-circuited execution when an error occurred."**
（脚注：**事实上你可以用 Elixir 的宏机制加一个这样的操作符**——例如 hex 上的 **Monad 库**；你也可以用 Elixir 的 **`with` 构造**——**但那样你就失去了很多"写转换"的感觉**。）

**关键洞察**：**"when an error occurs we don't want to run code further down the pipeline, and... we don't want that code to know that this is happening. This means that we need to defer running pipeline functions until we know that previous steps in the pipeline were successful. To do this, we'll need to change them from function calls into function values that can be called later."**

```elixir
# function-pipelines/anagrams/lib/grep1.ex
defmodule Grep1 do
  def and_then({ :ok, value }, func), do: func.(value)
  def and_then(anything_else, _func), do: anything_else

  def find_all(file_name, pattern) do
      File.read(file_name)
      |> and_then(&find_matching_lines(&1, pattern))
      |> and_then(&truncate_lines(&1))
  end

  defp find_matching_lines(content, pattern) do
      content
      |> String.split(~r/\n/)
      |> Enum.filter(&String.match?(&1, pattern))
      |> ok_unless_empty()
  end

  defp truncate_lines(lines) do
      lines
      |> Enum.map(&String.slice(&1, 0, 20))
      |> ok()
  end

  defp ok_unless_empty([]),     do: error("nothing found")
  defp ok_unless_empty(result), do: ok(result)
  defp ok(result),    do: { :ok, result }
  defp error(reason), do: { :error, reason }
end
```

> **"The and_then function is an example of a bind function: it takes a value wrapped in something, then applies a function to that value, returning a new wrapped value."**
> （**`and_then` 是 bind 函数的一个例子**：它**接受一个被包在某物里的值，然后对该值应用一个函数，返回一个新的被包装的值**。）
> **代价与收益**：**Using the and_then function in the pipeline takes a little extra punctuation**（因为 Elixir 需要被明确告知**把函数调用转成函数值**）——**但那份额外投入被"转换函数变简单了"所抵消**：**每个函数只接受一个值（加任何额外参数）并返回 `{:ok, new_value}` 或 `{:error, reason}`。**

#### Transformations Transform Programming（p156-p157）

> **"Thinking of code as a series of (nested) transformations can be a liberating approach to programming. It takes a while to get used to, but once you've developed the habit you'll find your code becomes cleaner, your functions shorter, and your designs flatter."**
> （**你的代码会更干净、你的函数会更短、你的设计会更扁平（flatter）**。）
> **"Give it a try."**

#### Exercises（p157）

**Exercise 21**（答案 p301）：**你能把下列需求表达为一个顶层转换吗？也就是说，对每个需求，指出它的输入和输出。**
1. 运费和销售税被加到一张订单上
2. 你的应用从一个具名文件加载配置信息
3. 有人登录一个 web 应用

> **思路**：
> 1. **输入** = 订单（含行项目）+ 运费规则 + 税率表；**输出** = 带运费与税的新订单（或含总额的订单）。要点：**"税率表"是输入而不是隐藏的全局**。
> 2. **输入** = 文件名；**输出** = 配置数据结构（或 `{:ok, config} | {:error, reason}`）。要点：**这一步之后就该接 Topic 32 的"配置即服务"**。
> 3. **输入** = 凭据（用户名/密码 或 token）；**输出** = 会话（或 `{:ok, session} | {:error, reason}`）。要点：**登录本质是"凭据 → 会话"的一次转换**，而不是一堆副作用。

**Exercise 22**（答案 p301）：你需要**校验并把一个输入字段从字符串转换成一个 18 到 150 之间的整数**。整体转换描述为：

```
field contents as string → [validate & convert] → {:ok, value} | {:error, reason}
```

**写出构成 validate & convert 的各个转换。**

> **思路**（标准管道）：`String.trim` → `Integer.parse`（可能失败 → `{:error, "not a number"}`）→ `检查 >= 18`（否则 error）→ `检查 <= 150`（否则 error）→ `{:ok, value}`。**每一步都可以短路**，正是上面 `and_then`/bind 模式的直接应用。

**Exercise 23**（答案 p301）：在 Language X Doesn't Have Pipelines（p153）里我们写的是：

```javascript
const content = File.read(file_name);
const lines   = find_matching_lines(content, pattern)
const result  = truncate_lines(lines)
```

许多人写 OO 代码时会把方法调用链起来，可能会想把它写成：

```javascript
const result = content_of(file_name)
               .find_matching_lines(pattern)
               .truncate_lines()
```

**这两段代码有什么差别？你认为我们更喜欢哪个？**

> **思路**：这题是 **Tip 46（Don't Chain Method Calls）+ Train Wrecks** 的直接应用。
> - **赋值式**：每一步的输入/输出**显式可见**，中间结果有名字（可测、可打日志、可复用），而且**不与"某个对象拥有这些方法"这个假设耦合**。
> - **方法链式**：`content_of(file_name)` 的返回值必须**同时**拥有 `find_matching_lines`，其返回值又必须拥有 `truncate_lines`——这是**典型的方法调用火车残骸**，把三个概念绑死在一条实现链上。
> → **作者显然偏好赋值式**（它就是"没有管道语法时的转换式写法"）。

---

### Topic 31：Inheritance Tax（p158）

> [!abstract] 本节主线
> 题词（Joe Armstrong 名言，必背）：**"You wanted a banana but what you got was a gorilla holding the banana and the entire jungle."**（**你想要一根香蕉，但你得到的是一只握着香蕉的大猩猩，以及整片丛林。**）
> **"Do you program in an object-oriented language? Do you use inheritance? If so, stop! It probably isn't what you want to do."**

#### Some Background 历史（p158-p159）

**起源**：**继承首次出现在 1969 年的 Simula 67**。它是**"把多种类型的事件排在同一个列表上"这个问题的优雅解法**。
Simula 的做法叫 **prefix classes**：

```
link CLASS car;
  ... implementation of car
link CLASS bicycle;
  ... implementation of bicycle
```

**"The link is a prefix class that adds the functionality of linked lists. This lets you add both cars and bicycles to the list of things waiting at (say) a traffic light. In current terminology, link would be a parent class."**
**Simula 程序员的心智模型**：**类 `link` 的实例数据和实现被"前置（prepended）"到类 `car` 和 `bicycle` 的实现之前**。`link` 那部分**几乎被看作是一个"携带"着 cars 和 bicycles 的容器**。这给了他们**一种多态形式**：cars 和 bicycles **都实现了 link 接口，因为它们都包含了 link 代码**。

**Smalltalk 的血脉**：**Alan Kay**（Smalltalk 的创造者之一）在 2019 年一个 Quora 回答里描述了为什么 Smalltalk 有继承：
> "So when I designed Smalltalk-72—and it was a lark for fun while thinking about Smalltalk-71—I thought it would be fun to use its Lisp-like dynamics to do experiments with **'differential programming'**（意指：完成"**这个像那个，除了……**"的各种方式）。"
> **"This is subclassing purely for behavior."**（这是**纯粹为了行为**的子类化。）

**两条血脉的分野**：

| 血脉 | 语言 | 观点 |
|---|---|---|
| **Simula 派** | **C++、Java** | 继承是**组合类型**的一种方式 |
| **Smalltalk 派** | **Ruby、JavaScript** | 继承是**行为的动态组织** |

> [!note] 当代的两类继承使用者（作者的犀利总结）
> **"So, now we're faced with a generation of OO developers who use inheritance for one of two reasons: they don't like typing, or they like types."**
> - **不喜欢打字的人**：用继承**把基类里的公共功能加进子类**以省手指 —— 例：`class User` 和 `class Product` 都是 `ActiveRecord::Base` 的子类。
> - **喜欢类型的人**：用继承**表达类之间的关系** —— 例：**a Car is-a-kind-of Vehicle**。
> **"Unfortunately both kinds of inheritance have problems."**

#### Problems Using Inheritance to Share Code（p159-p160）

**"Inheritance is coupling. Not only is the child class coupled to the parent, the parent's parent, and so on, but the code that uses the child is also coupled to all the ancestors."**

```ruby
class Vehicle
  def initialize
    @speed = 0
  end
  def stop
    @speed = 0
  end
  def move_at(speed)
    @speed = speed
  end
end

class Car < Vehicle
  def info
    "I'm car driving at #{@speed}"
  end
end

# top-level code
my_ride = Car.new
my_ride.move_at(30)
```

**"When the top-level calls my_car.move_at, the method being invoked is in Vehicle, the parent of Car."**

**破坏场景**：负责 `Vehicle` 的开发者改了 API —— `move_at` 变成 `set_velocity`，实例变量 `@speed` 变成 `@velocity`。

> **"An API change is expected to break clients of Vehicle class. But the top-level is not: as far as it is concerned it is using a Car. What the Car class does in terms of implementation is not the concern of the top-level code, but it still breaks."**
> （**API 变更破坏 Vehicle 的客户端是预期的。但顶层代码不该被破坏：在它看来它用的是一个 Car。Car 类在实现上做什么不是顶层代码该关心的事，但它还是坏了。**）
> **"Similarly the name of an instance variable is purely an internal implementation detail, but when Vehicle changes it also (silently) breaks Car."**（**一个实例变量的名字纯粹是内部实现细节，但当 Vehicle 改了它，它也（静默地）破坏了 Car。**）
> **"So much coupling."**

#### Problems Using Inheritance to Build Types（p160-p161）

> **"Some folks view inheritance as a way of defining new types. Their favorite design diagram shows class hierarchies. They view problems the way Victorian gentleman scientists viewed nature, as something to be broken down into categories."**
> （他们像**维多利亚时代的绅士科学家看待自然**那样看待问题——**当成某种要被拆分成门类的东西**。）

> [!warning] 语料标注：原书第 160-161 页此处有图，语料中为乱码
> 语料在描述类层次图（`Vehicle / Car / Bicycle` 三层结构图）的位置出现了乱码文本（`Hjadjh / Ykjbf8 / W09uoilkn` 的重复序列）。**此处原图内容无法从语料还原，笔记不编造。** 可确认的是正文结论：这些图会**长成覆盖整面墙的怪物**。

**两个问题**：
1. **"these diagrams soon grow into wall-covering monstrosities, layer-upon-layer added in order to express the smallest nuance of differentiation between classes. This added complexity can make the application more brittle, as changes can ripple up and down many layers."**（层叠层地添加，只为表达类之间最细微的差别。**这种增加的复杂性会让应用更脆弱，因为改动会沿着许多层上下扩散**。）
2. **更糟的是多重继承问题**：**"A Car may be a kind of Vehicle, but it can also be a kind of Asset, InsuredItem, LoanCollateral and so on. Modeling this correctly would need multiple inheritance."**
   **"C++ gave multiple inheritance a bad name in the 1990s because of some questionable disambiguation semantics. As a result, many current OO languages don't offer it. So, even if you're happy with complex type trees, you won't be able to model your domain accurately anyway."**

#### Tip 51：Don't Pay Inheritance Tax（p161）

#### The Alternatives Are Better：三种技术

**"Let us suggest three techniques that mean you should never need to use inheritance again"**：
1. **Interfaces and protocols（接口与协议）**
2. **Delegation（委托）**
3. **Mixins and traits（混入与特质）**

#### ① Interfaces and Protocols（p161-p162）

**"Most OO languages allow you to specify that a class implements one or more sets of behaviors."** 例：一个 `Car` 类实现 `Drivable` 行为和 `Locatable` 行为。

```java
public class Car implements Drivable, Locatable {
  // Code for class Car. This code must include
  // the functionality of both Drivable
  // and Locatable
}
```

> `Drivable` 和 `Locatable` 是 **Java 所说的 interfaces**；**其他语言称之为 protocols**，**有些称之为 traits**（**尽管这不是我们后面要说的 trait**）。

```java
public interface Drivable {
  double getSpeed();
  void   stop();
}
public interface Locatable() {
  Coordinate getLocation();
  boolean    locationIsValid();
}
```

> **"These declarations create no code: they simply say that any class that implements Drivable must implement the two methods getSpeed and stop... This means that our previous class definition of Car will only be valid if it includes all four of these methods."**

**威力所在**：**"What makes interfaces and protocols so powerful is that we can use them as types, and any class that implements the appropriate interface will be compatible with that type."**

```java
List<Locatable> items = new ArrayList<>();
items.add(new Car(...));
items.add(new Phone(...));
items.add(new Car(...));
// ...
void printLocation(Locatable item) {
  if (item.locationIsValid() {
    print(item.getLocation().asString());
  }
  // ...
}
items.forEach(printLocation);
```

#### Tip 52：Prefer Interfaces to Express Polymorphism（p162）

> **"Interfaces and protocols give us polymorphism without inheritance."**

#### ② Delegation（p162-p163）

**问题**：**"Inheritance encourages developers to create classes whose objects have large numbers of methods. If a parent class has 20 methods, and the subclass wants to make use of just two of them, its objects will still have the other 18 just lying around and callable. The class has lost control of its interface."**（**这个类失去了对其接口的控制**。）
**"This is a common problem—many persistence and UI frameworks insist that application components subclass some supplied base class"**：

```ruby
class Account < PersistenceBaseClass
end
```

> **"The Account class now carries all of the persistence class's API around with it."**

**改用委托**：

```ruby
class Account
  def initialize(. . .)
    @repo = Persister.for(self)
  end
  def save
    @repo.save()
  end
end
```

**收益**：
- **"We now expose none of the framework API to the clients of our Account class: that coupling is now broken."**
- **"But there's more. Now that we're no longer constrained by the API of the framework we're using, we're free to create the API we need."** —— 是的，我们以前也能那么做，**但我们始终冒着"我们写的接口可能被绕过、而直接使用持久化 API"的风险**。**"Now we control everything."**

#### Tip 53：Delegate to Services: Has-A Trumps Is-A（p163）

**更进一步**：**"Why should an Account have to know how to persist itself? Isn't its job to know and enforce the account business rules?"**

```ruby
class Account
  # nothing but account stuff
end
class AccountRecord
  # wraps an account with the ability
  # to be fetched and stored
end
```

> **"Now we're really decoupled, but it has come at a cost. We're having to write more code, and typically some of it will be boilerplate: it's likely that all our record classes will need a find method, for example. Fortunately, that's what mixins and traits do for us."**
> （**现在我们真的解耦了，但这是有代价的**：**我们得写更多代码，而且其中一些会是样板代码**——例如**我们所有的 record 类大概都需要一个 find 方法**。**幸运的是，那正是 mixins 和 traits 为我们做的事**。）

#### ③ Mixins, Traits, Categories, Protocol Extensions, …（p163-p164）

> **"As an industry, we love to give things names. Quite often we'll give the same thing many names. More is better, right?"**
> **基本想法很简单**：**"we want to be able to extend classes and objects with new functionality without using inheritance. So we create a set of these functions, give that set a name, and then somehow extend a class or object with them. At that point, you've created a new class or object that combines the capabilities of the original and all its mixins. In most cases, you'll be able to make this extension even if you don't have access to the source code of the class you're extending."**
> （**在多数情况下，即使你拿不到被扩展类的源码，你也能做这个扩展。**）
> **"The important thing is the capability that all these implementations have: merging functionality between existing things and new things."**

**例子一：CommonFinders**

```
mixin CommonFinders {
  def find(id) { ... }
  def findAll() { ... }
end

class AccountRecord extends BasicRecord with CommonFinders
class OrderRecord   extends BasicRecord with CommonFinders
```

**例子二：分层校验**（这是本节最有价值的例子）

一个账户可能有**许多不同层次的校验**：
- 校验**哈希过的密码**与用户输入的匹配
- 校验**用户创建账户时输入的表单数据**
- 校验**管理员更新用户详情时输入的表单数据**
- 校验**由其他系统组件加入账户的数据**
- 校验**数据在持久化前的一致性**

> **常见（而且我们认为不太理想）的做法**：**把所有校验打包进一个类**（业务对象/持久化对象），**然后加 flags 来控制哪些情况触发哪些校验**。
> **更好的做法**：**用 mixins 为适当的情境创建专门的类**：

```
class AccountForCustomer extends Account
  with AccountValidations, AccountCustomerValidations
class AccountForAdmin extends Account
  with AccountValidations, AccountAdminValidations
```

> **"Here, both derived classes include validations common to all account objects. The customer variant also includes validations appropriate for the customer-facing APIs, while the admin variant contained (the presumably less restrictive) admin validations."**
> **"Now, by passing instances of AccountForCustomer or AccountForAdmin back and forth, our code automatically ensures the correct validation is applied."**
> （**通过在代码间传递 `AccountForCustomer` 或 `AccountForAdmin` 的实例，我们的代码自动确保应用了正确的校验。**——校验策略被**编码进类型**，而不是靠 flags 在运行时判断。）

#### Tip 54：Use Mixins to Share Functionality（p164）

#### Inheritance Is Rarely the Answer（p164-p165）

**"We've had a quick look at three alternatives to traditional class inheritance: Interfaces and protocols / Delegation / Mixins and traits."**
**"Each of these methods may be better for you in different circumstances, depending on whether your goal is sharing type information, adding functionality, or sharing methods. As with anything in programming, aim to use the technique that best expresses your intent."**

| 目标 | 首选技术 |
|---|---|
| **共享类型信息（多态）** | **Interfaces and protocols** |
| **添加功能 / 打破框架基类耦合** | **Delegation** |
| **共享方法（样板代码）** | **Mixins and traits** |

> **"And try not to drag the whole jungle along for the ride."**（**别把整片丛林一起拖着走**。——回扣本节开头的香蕉/大猩猩/丛林比喻。）

#### Challenges（p165）

| Challenge | 思路拆解 |
|---|---|
| **下次你发现自己在子类化时，花一分钟检查一下这些选项。你能用接口、委托、和/或 mixins 达到目的吗？这样做你能减少耦合吗？** | 这是一个**即时中断器（interrupt）**：把"要不要继承"从一个无意识反射变成一个需要**花一分钟**的显式决策。判据就是上面那张三行表：**共享类型 → 接口；添加功能 → 委托；共享方法 → mixin**。 |

---

### Topic 32：Configuration（p166）

> [!abstract] 本节主线
> 题词：*"Let all your things have their places; let each part of your business have its time."* —— Benjamin Franklin, *Thirteen Virtues*, autobiography。
> **"When code relies on values that may change after the application has gone live, keep those values external to the app. When your application will run in different environments, and potentially for different customers, keep the environment- and customer-specific values outside the app. In this way, you're parameterizing your application; the code adapts to the places it runs."**

#### Tip 55：Parameterize Your App Using External Configuration（p166）

**应该放进配置数据里的常见东西（原书清单）**：
- [ ] **外部服务的凭据**（数据库、第三方 API 等）
- [ ] **日志级别与目的地**
- [ ] 应用使用的**端口、IP 地址、机器名、集群名**
- [ ] **环境特定的校验参数**
- [ ] **外部设定的参数**，如**税率**
- [ ] **站点特定的格式化细节**
- [ ] **许可证密钥**

> **"Basically, look for anything that you know will have to change that you can express outside your main body of code, and slap it into some configuration bucket."**

#### Static Configuration 静态配置（p166-p167）

| 存放形式 | 说明 |
|---|---|
| **扁平文件** | 趋势是**用某种现成的纯文本格式**。**当前流行 YAML 和 JSON**。有时用脚本语言写的应用会用**专门只装配置的专用源码文件** |
| **数据库表** | **如果信息是结构化的、而且可能被客户改动**（如**销售税率**），**存进数据库表可能更好** |
| **两者兼用** | **"you can use both, splitting the configuration information according to use."** |

> [!warning] 别把配置做成全局
> **"Whatever form you use, the configuration is read into your application as a data structure, normally when the application starts. Commonly, this data structure is made global, the thinking being that this makes it easier for any part of the code to get to the values it holds."**
> **"We prefer that you don't do that. Instead, wrap the configuration information behind a (thin) API. This decouples your code from the details of the representation of configuration."**
> （这直接呼应 **Tip 48**：如果它重要到要全局，那就把它包在 API 后面。）

#### Configuration-As-A-Service 配置即服务（p167）

**"While static configuration is common, we currently favor a different approach. We still want configuration data kept external to the application, but rather than in a flat file or database, we'd like to see it stored behind a service API."**

**四个好处**：
1. **多个应用可以共享配置信息**，并用**认证与访问控制**限制各自能看到什么
2. **配置改动可以全局地做**
3. **配置数据可以通过一个专门的 UI 来维护**
4. **配置数据变成动态的**

> [!note] 最后一点最关键
> **"That last point, that configuration should be dynamic, is critical as we move toward highly available applications."**
> **"The idea that we should have to stop and restart an application to change a single parameter is hopelessly out of touch with modern realities."**（**为了改一个参数就得停掉并重启应用，这个想法与现代现实脱节得无可救药。**）
> **做法**：使用配置服务，**应用的组件可以注册"它们所用参数的更新通知"，而服务可以在这些参数被改动时给它们发送包含新值的消息。**
> **"Whatever form it takes, configuration data drives the runtime behavior of an application. When configuration values change, there's no need to rebuild the code."**

#### Don't Write Dodo-Code 别写渡渡鸟代码（p167-p168）

> **"Without external configuration, your code is not as adaptable or flexible as it could be. Is this a bad thing? Well, out here in the real world, species that don't adapt die."**
> **渡渡鸟**没能适应人类及其牲畜出现在**毛里求斯岛**上，并**迅速灭绝**。（脚注的黑色幽默：**"It didn't help that the settlers beat the placid (read: stupid) birds to death with clubs for sport."**——**定居者为了消遣用棍子把这些温顺（读作：愚蠢）的鸟打死**，这也没帮上忙。）**这是有记载的第一次由人类之手造成的物种灭绝。**
> **"Don't let your project (or your career) go the way of the dodo."**

#### Don't Overdo It 别做过头（p168，20 周年版新增的自我纠错）

> [!warning] 第 1 版的建议被过度执行了（作者自己承认）
> **"In the first edition of this book, we suggested using configuration instead of code in a similar fashion, but apparently should have been a little more specific in our instructions. Any advice can be taken to extremes or used inappropriately, so here are a few cautions"**：

**告诫一：Don't overdo it（别做过头）**
> **我们早期的一个客户决定：他们应用里的每一个字段都应该可配置。**结果：**即使做最小的改动也要花数周**，因为你**既要实现那个字段，又要实现所有用来保存和编辑它的管理代码**。**他们有大约 40,000 个配置变量，以及一场编码噩梦。**

**告诫二：Don't push decisions to configuration out of laziness（别因为懒而把决策推给配置）**
> **"If there's genuine debate about whether a feature should work this way or that, or if it should be the users' choice, try it out one way and get feedback on whether the decision was a good one."**
> （如果对"一个功能该这样工作还是那样工作"、或"是否该由用户选择"**存在真正的争论**，那就**先按一种方式试一下，然后就该决策好不好去收集反馈**。）

## 第 6 章 Concurrency（p187 / 书页 p169）

> [!abstract] 本章主线
> **开篇的两个定义（必背，20 周年版重写并发章节的起点）**：
>
> | 术语 | 定义 |
> |---|---|
> | **Concurrency（并发）** | **两段或更多代码的执行"表现得好像"在同时运行** |
> | **Parallelism（并行）** | **它们确实在同时运行** |
>
> **要并发**：你需要在一个**能在运行时切换执行**的环境里跑代码。通常用 **fibers、threads、processes** 实现。
> **要并行**：你需要**能同时做两件事的硬件**——**一个 CPU 里的多个核、一台计算机里的多个 CPU、或多台连起来的计算机**。
>
> **"Everything Is Concurrent"**：在一个像样的系统里，**几乎不可能写出没有并发方面的代码**。它们可能是显式的，**也可能被埋在某个库里**。**并发是你希望应用能够应对真实世界的一项要求**——那里事情是异步的：**用户在交互、数据在抓取、外部服务在被调用，全都同时发生**。如果你**强迫这个过程是串行的**——一件事发生，然后下一件，如此下去——**你的系统会感觉迟钝，而且你大概也没有充分利用它运行所在硬件的能力**。

**章节引言还提出了另一种耦合**：开发者常说的耦合是**依赖，以及依赖如何使东西难以改变**。**但还有另一种耦合**：
> **"Temporal coupling happens when your code imposes a sequence on things that is not required to solve the problem at hand."**（**时间耦合**发生在：你的代码**对事物强加了一种"解决问题本身并不需要"的顺序**。）
> - 你依赖 "tick" 发生在 "tock" 之前吗？**如果你还想保持灵活，就不该。**
> - 你的代码**顺序地**访问多个后端服务，一个接一个吗？**如果你想留住客户，就不该。**

> [!note] 为什么并发/并行代码这么难写？
> **"One reason is that we learned to program using sequential systems, and our languages have features that are relatively safe when used sequentially but become a liability once two things can happen at the same time."**
> **最大的元凶之一是共享状态（shared state）**：**这不只指全局变量——任何时候两段或更多代码持有对同一块可变数据的引用，你就有共享状态**（Topic 34, Shared State Is Incorrect State）。本节描述了若干变通方法，**但最终它们都容易出错**。
> **"If that makes you feel sad, nil desperandum!"**（如果你因此感到悲伤——**不要绝望**！）有更好的方式：**actor 模型**——**独立的进程，不共享任何数据，通过通道以定义的、简单的语义通信**（Topic 35）。最后看 **Blackboards**（Topic 36）。
> **"Concurrent and parallel code used to be exotic. Now it is required."**（并发与并行代码曾经是稀罕物。**现在它是必需的**。）

---

### Topic 33：Breaking Temporal Coupling（p170）

> [!abstract] 本节主线
> **"It's about time."**（它就是关于时间的。）
> **时间是软件架构中一个经常被忽略的方面。唯一让我们牵肠挂肚的时间是进度表上的时间、距离我们发货还剩的时间——但那不是我们这里要说的。**我们说的是**时间作为软件本身一个设计元素的角色**。对我们重要的时间有两个方面：
> 1. **并发（concurrency）**——事情同时发生
> 2. **顺序（ordering）**——事物在时间中的相对位置

**问题**：**"We don't usually approach programming with either of these aspects in mind. When people first sit down to design an architecture or write a program, things tend to be linear. That's the way most people think—do this and then always do that."**
**后果**：**方法 A 必须总是在方法 B 之前被调用；一次只能跑一个报表；你必须等屏幕重绘完才能收到按钮点击。Tick 必须发生在 tock 之前。**
**"This approach is not very flexible, and not very realistic."**

**目标**：**"We need to allow for concurrency and to think about decoupling any time or order dependencies."** 收益：**灵活性**，并在**工作流分析、架构、设计、部署**多个领域减少基于时间的依赖；结果是**更容易推理的系统，而且潜在地响应更快、更可靠**。

#### Looking for Concurrency（p170-p171）

在许多项目上，我们需要**把应用工作流作为设计的一部分来建模和分析**。我们想找出**什么可以同时发生、什么必须严格按顺序发生**。
**一种做法是用 activity diagram（活动图）这样的记法来捕获工作流。**
（原书脚注：**"Although UML has gradually faded, many of its individual diagrams still exist in one form or another, including the very useful activity diagram."**——尽管 UML 已逐渐淡出，**它的许多单个图仍以某种形式存在**，包括**非常有用的活动图**。参见 *UML Distilled* [Fow04]。）

#### Tip 56：Analyze Workflow to Improve Concurrency（p171）

**活动图的构成（原书定义）**：
- 一组 **actions**，画成**圆角框**
- 从一个 action 出来的箭头，通向**另一个 action**（可以在第一个 action 完成后开始），或通向**一条粗线，叫 synchronization bar（同步条）**
- **一旦所有通向某个同步条的 action 都完成，你就可以沿着离开该同步条的任意箭头继续**
- **没有箭头通向它的 action，可以在任何时候开始**

**用途**：**"You can use activity diagrams to maximize parallelism by identifying activities that could be performed in parallel, but aren't."**

#### 案例：机器人版 pina colada 制作机（p171-p172）

**被告诉的步骤（12 步，串行描述）**：
1. Open blender（打开搅拌机）
2. Open piña colada mix（打开混合饮料）
3. Put mix in blender（把混合料倒进搅拌机）
4. Measure 1/2 cup white rum（量 1/2 杯白朗姆）
5. Pour in rum（倒入朗姆）
6. Add 2 cups of ice（加 2 杯冰）
7. Close blender（盖上搅拌机）
8. Liquefy for 1 minute（液化 1 分钟）
9. Open blender（打开搅拌机）
10. Get glasses（拿杯子）
11. Get pink umbrellas（拿粉色小伞）
12. Serve（上桌）

> **"However, a bartender would lose their job if they followed these steps, one by one, in order. Even though they describe these actions serially, many of them could be performed in parallel."**
>
> **"It can be eye-opening to see where the dependencies really exist."**（**看到依赖究竟存在于何处，会令人大开眼界。**）
> **结论**：**顶层任务（1、2、4、10、11）都可以预先并发进行**。**任务 3、5、6 可以稍后并行进行**。如果你在参加一个 pina colada 制作比赛，**这些优化可能就是全部差别所在**。

#### Opportunities for Concurrency 并发的机会（p172）

**"Activity diagrams show the potential areas of concurrency, but have nothing to say about whether these areas are worth exploiting."**
**例子**：在 pina colada 的例子里，**一个调酒师需要五只手才能同时跑完所有那些潜在的初始任务**。
**这正是设计部分进场的地方**：当我们看这些活动时，我们意识到**第 8 步（liquify）会花一分钟**。**在那段时间里，我们的调酒师可以去拿杯子和伞（活动 10 和 11），大概还有时间再服务另一位顾客。**

> [!info] 真实案例：Faster Formatting（本书的构建流水线，p172）
> 本书用纯文本写成。为了构建待印刷的版本、电子书等，那段文本**被送进一条处理器管道**。有些处理器**查找特定构造**（参考文献引用、索引条目、tip 的特殊标记等）；其他处理器**把文档作为一个整体来操作**。
> **管道中许多处理器必须访问外部信息**（读文件、写文件、通过外部程序管道传输）。**所有这些相对慢速的工作给了我们利用并发的机会**：事实上**管道中的每一步都并发执行，从上一读、向下一写**。
> 另外，过程中有些部分**相对计算密集**——**数学公式的转换**。由于各种历史原因，**每个公式的转换可能要花多达 500ms**。为了加速，我们利用并行：**因为每个公式彼此独立，我们在各自的并行进程里转换每一个，并在结果可用时把它们收回书里。**
> **结果：这本书在多核机器上构建得快得多、快得多。**
> **（而且，是的，我们确实在这一路上发现了我们管道里的若干并发错误……）**
>
> **核心结论**：**"And that's what we're looking for when we're designing for concurrency. We're hoping to find activities that take time, but not time in our code."**（我们想找的是**那些花时间、但"不在我们的代码里花时间"的活动**。**查询数据库、访问外部服务、等待用户输入**：所有这些**正常情况下会让我们的程序停滞直到它们完成**。而**这些全都是"去做点比 CPU 版转大拇指更有生产力的事"的机会**。）

#### Opportunities for Parallelism 并行的机会（p172-p173）

**"Remember the distinction: concurrency is a software mechanism, and parallelism is a hardware concern."**（**并发是软件机制，并行是硬件关切**。）如果我们有多个处理器（本地或远程），那么**如果我们能把工作分摊到它们之间，就能减少总体耗时**。

**最适合这样拆分的工作**：**相对独立的那些**——**每一块都能在不必等待其他块给它任何东西的情况下推进**。
**常见模式**：**拿一大块工作，把它拆成独立的小块，并行处理每一块，然后合并结果。**

> [!info] 真实例子：Elixir 编译器的并行编译（p172-p173）
> **Elixir 语言的编译器启动时，把它正在构建的项目拆成模块，并并行编译每一个。**
> **有时一个模块依赖另一个**，在这种情况下**它的编译会暂停，直到另一个模块的构建结果可用**。
> **当顶层模块完成时，就意味着所有依赖都已被编译。**
> **结果是一个充分利用所有可用核的快速编译。**

#### Identifying Opportunities Is the Easy Part（p173）

**"Back to your applications. We've identified places where it will benefit from concurrency and parallelism. Now for the tricky part: how can we implement it safely. That's the topic of the rest of the chapter."**

#### Challenges（p173）

| Challenge | 思路拆解 |
|---|---|
| **你早上准备上班时并行执行多少个任务？你能用 UML 活动图表达它吗？你能找到某种通过增加并发来更快准备好出门的方法吗？** | 这是把"活动图找并发"的方法**先用在自己身上**——因为日常生活里你不会自动做这个分析，做完会发现**串行执行的多数步骤其实没有真实依赖**（例如"烧水"与"穿衣"）。 |

---

### Topic 34：Shared State Is Incorrect State（p174）

> [!abstract] 本节主线：两个比喻
> **① 餐厅的苹果派**：你在最爱的餐馆，吃完主菜问服务员还有没有苹果派。他回头看了一眼展示柜，看到**一块**，说有。你点了他，心满意足地叹了口气。**与此同时，餐厅另一边，另一位顾客问了他们的服务员同样的问题。**她也看了看，确认有一块，那位顾客也点了。**"One of the customers is going to be disappointed."**（**两位顾客中有一位将会失望。**）
> **② 联名银行账户**：把展示柜换成**联名银行账户**，把服务员换成**销售点终端**。你和你的伴侣**同时**决定买一台新手机，但**账户里的钱只够买一台**。**"Someone—the bank, the store, or you—is going to be very unhappy."**（**某人——银行、商店、或者你们——会非常不高兴。**）

#### Tip 57：Shared State Is Incorrect State（p174）

> **"The problem is the shared state. Each server in the restaurant looked into the display case without regard for the other. Each point-of-sale device looked at an account balance without regard for the other."**

#### Nonatomic Updates 非原子更新（p174-p175）

把餐厅例子当成代码看（**展示柜 `pie_count: 1`**，两个 Waiter 并发执行同一段代码）：

```ruby
if display_case.pie_count > 0
  promise_pie_to_customer()
  display_case.take_pie()
  give_pie_to_customer()
end
```

**执行交错**：Waiter 1 拿到当前 pie count，发现是 1，向顾客承诺了派。**但就在那一刻，Waiter 2 运行了。**她也看到 pie count 是 1，向她的顾客做了同样的承诺。**然后两人中的一个拿走了最后一块派，另一个服务员进入某种错误状态**（大概要连声道歉）。

> [!note] 问题的真正所在（容易说错，务必准确）
> **"The problem here is not that two processes can write to the same memory. The problem is that neither process can guarantee that its view of that memory is consistent."**
> （问题**不在于**两个进程能写同一块内存。**问题在于：两个进程都无法保证它们对那块内存的视图是一致的。**）
> **"Effectively, when a waiter executes display_case.pie_count(), they copy the value from the display case into their own memory. If the value in the display case changes, their memory (which they are using to make decisions) is now out of date."**
> **"This is all because the fetching and then updating the pie count is not an atomic operation: the underlying value can change in the middle."**（**这一切都因为"先取 pie count、再更新它"不是一个原子操作：底层的值可以在中间被改掉。**）

#### Semaphores and Other Forms of Mutual Exclusion（p175-p176）

**"A semaphore is simply a thing that only one person can own at a time."**（**信号量就是一件"一次只能被一个人拥有"的东西**。）你可以创建一个信号量，然后用它**控制对某个其他资源的访问**。

**餐厅的物理信号量**：他们在派柜上放了一个**塑料小妖精（plastic Leprechaun）**。**任何服务员在卖一块派之前，必须把那个小妖精握在手里。一旦他们的订单完成（意味着把派送到了桌上），他们就把小妖精放回原处，继续守卫那些派宝物，准备调解下一单。**

**代码（术语沿革）**：**"Classically, the operation to grab the semaphore was called P, and the operation to release it was called V. Today we use terms such as lock/unlock, claim/release, and so on."**
（脚注：**P 和 V 这两个名字来自荷兰语单词的首字母**。不过**究竟是哪几个词有争议**。该技术的发明者 **Edsger Dĳkstra** 曾建议 **P 是 passering 或 prolaag**，**V 是 vrijgave、也可能是 verhogen**。）

```ruby
case_semaphore.lock()
if display_case.pie_count > 0
  promise_pie_to_customer()
  display_case.take_pie()
  give_pie_to_customer()
end
case_semaphore.unlock()
```

**执行**：假设两个服务员同时执行这段代码。他们都试图 lock 信号量，**但只有一个成功**。拿到信号量的那个继续正常运行。**没拿到的那个被挂起，直到信号量变得可用（那个服务员就等着……）**。当第一个服务员完成订单，他们 unlock 信号量，第二个服务员继续运行。**他们现在看到柜子里没有派了，于是向顾客道歉。**

> [!warning] 这个方法的根本问题
> **"Probably the most significant is that it only works because everyone who accesses the pie case agrees on the convention of using the semaphore. If someone forgets (that is, some developer writes code that doesn't follow the convention) then we're back in chaos."**
> （**它之所以有效，只是因为每个访问派柜的人都同意"使用信号量"这个约定。如果有人忘了（也就是某个开发者写的代码不遵守这个约定），我们就回到混乱。**）

#### Make the Resource Transactional 让资源成为事务性的（p176-p177）

**"The current design is poor because it delegates responsibility for protecting access to the pie case to the people who use it. Let's change it to centralize that control."**（当前设计糟糕，因为**它把"保护对派柜的访问"的责任委托给了使用它的人**。）

**改法**：**改变 API，让服务员可以"在一次调用里既检查数量又拿走一块派"**：

```ruby
slice = display_case.get_pie_if_available()
if slice
  give_pie_to_customer()
end
```

**第一版实现（错的，原书标注 "incorrect code!"）**：

```ruby
def get_pie_if_available()     ####
  if @slices.size > 0             #
    update_sales_data(:pie)       #
    return @slices.shift          #
  else                            #  incorrect code!
    false                         #
  end                             #
end                               ####
```

> **"This code illustrates a common misconception. We've moved the resource access into a central place, but our method can still be called from multiple concurrent threads, so we still need to protect it with a semaphore"**：

```ruby
def get_pie_if_available()
  @case_semaphore.lock()
  if @slices.size > 0
    update_sales_data(:pie)
    return @slices.shift
  else
    false
  end
  @case_semaphore.unlock()
end
```

> [!warning] 连这一版都可能不正确
> **"Even this code might not be correct. If update_sales_data raises an exception, the semaphore will never get unlocked, and all future access to the pie case will hang indefinitely."**（如果 `update_sales_data` 抛出一个异常，**信号量就永远不会被解锁**，**所有未来对派柜的访问都会无限期挂起**。）

```ruby
def get_pie_if_available()
  @case_semaphore.lock()
  try {
    if @slices.size > 0
      update_sales_data(:pie)
      return @slices.shift
    else
      false
    end
  }
  ensure {
    @case_semaphore.unlock()
  }
end
```

> **"Because this is such a common mistake, many languages provide libraries that handle this for you"**：

```ruby
def get_pie_if_available()
  @case_semaphore.protect() {
    if @slices.size > 0
      update_sales_data(:pie)
      return @slices.shift
    else
      false
    end
  }
end
```

#### Multiple Resource Transactions 多资源事务（p177-p178）

餐厅刚装了一个**冰淇淋冰柜**。如果顾客点 **pie à la mode**（派加冰淇淋），服务员需要**同时检查派和冰淇淋都有**。

```ruby
slice = display_case.get_pie_if_available()
scoop = freezer.get_ice_cream_if_available()
if slice && scoop
  give_order_to_customer()
end
```

> **"This won't work, though."** 如果我们拿到了一块派，但去拿一勺冰淇淋时发现没有了会怎样？**我们现在拿着一块没法处理的派**（因为我们的顾客必须有冰淇淋）。**而且我们拿着这块派意味着它不在柜子里，所以它对于那些（作为纯粹主义者）不想加冰淇淋的顾客也不可用。**

**加一个"归还"方法 + 异常处理的版本（原书称其 "less than ideal"）**：

```ruby
slice = display_case.get_pie_if_available()
if slice
  try {
      scoop = freezer.get_ice_cream_if_available()
      if scoop
        try {
          give_order_to_customer()
        }
        rescue {
          freezer.give_back(scoop)
        }
      end
  }
  rescue {
    display_case.give_back(slice)
  }
end
```

> **"Again, this is less than ideal. The code is now really ugly: working out what it actually does is difficult: the business logic is buried in all the housekeeping."**（**业务逻辑被埋在所有的内务处理里**。）
> **两难**：之前我们通过**把资源处理代码移进资源本身**解决了问题。**但这里我们有两个资源。我们该把代码放进展示柜还是冰柜？**
> **"We think the answer is 'no' to both options."**
> **pragmatic 的做法**：说 **"apple pie à la mode" 本身就是一种资源**。我们会**把这段代码移进一个新模块**，然后客户端只要说"**给我一份苹果派加冰淇淋**"，它要么成功要么失败。
> **现实中的扩展**：当然现实世界里**很可能有许多这样的组合菜**，你不会想为每一个都写新模块。相反，你大概会想要**某种菜单项（menu item），其中包含对其组件的引用**，然后有一个**通用的 `get_menu_item` 方法**，对每个组件做那套"资源之舞"。

#### Non-Transactional Updates 非事务性更新（p178-p179）

**"A lot of attention is given to shared memory as a source of concurrency problems, but in fact the problems can pop up anywhere where your application code shares mutable resources: files, databases, external services, and so on. Whenever two or more instances of your code can access some resource at the same time, you're looking at a potential problem."**

> [!info] 真实案例：本书构建时的"当前目录"bug（必记）
> **在写这一版书的时候，我们把工具链更新成用线程做更多并行工作。这导致构建失败——但失败的方式很诡异、位置很随机。贯穿所有错误的一条共同线索是：文件或目录找不到，尽管它们真的就在正确的位置上。**
> **我们追踪到代码里有几处会临时改变当前目录。在非并行版本中，"这段代码之后把目录恢复回去"这个事实已经足够好了。但在并行版本中，一个线程改变了目录，然后——还在那个目录里的时候——另一个线程开始运行。那个线程期望自己在原来的目录里，但由于当前目录是线程间共享的，事实并非如此。**
>
> **"The nature of this problem prompts another tip"**：

#### Tip 58：Random Failures Are Often Concurrency Issues（p179）

#### Other Kinds of Exclusive Access 其他形式的独占访问（p179）

大多数语言都有库支持某种对共享资源的独占访问。它们可能叫 **mutexes（mutual exclusion 的缩写）**、**monitors**、或 **semaphores**。**"These are all implemented as libraries."**
**但有些语言把并发支持内建进语言本身**：
- **Rust** 强制**数据所有权（data ownership）**的概念：**同一时间只有一个变量或参数能持有对某块特定可变数据的引用**。
- 你也可以主张**函数式语言**（倾向于让所有数据不可变）让并发更简单。**"However, they still face the same challenges, because at some point they are forced to step into the real, mutable world."**（但它们**仍然面临同样的挑战**，因为**在某个时刻它们被迫踏入真实的、可变的世界**。）

#### Doctor, It Hurts…（p179-p180）

> **"If you take nothing else away from this section, take this: concurrency in a shared resource environment is difficult, and managing it yourself is fraught with challenges."**
> （如果本节你只能带走一样东西，那就带走这个：**在共享资源环境里的并发是困难的，而自己管理它充满了挑战**。）
>
> **这就是为什么我们要推荐那个老笑话的 punchline**：
> **"Doctor, it hurts when I do this."**（医生，我这样做的时候很痛。）
> **"Then don't do that."**（那就别那样做。）
>
> **"The next couple of sections suggest alternative ways of getting the benefits of concurrency without the pain."**（接下来两节提出**获得并发好处而不必承受痛苦**的替代方式。）

---

### Topic 35：Actors and Processes（p181）

> [!abstract] 本节主线
> 题词：*"Without writers, stories would not be written, Without actors, stories could not be brought to life."* —— Angie-Marie Delsante。
> **"Actors and processes offer interesting ways of implementing concurrency without the burden of synchronizing access to shared memory."**

#### 两个定义（p181）

**Actor（参与者）**：
- 一个**独立的虚拟处理器**，有**自己的局部（且私有的）状态**
- 每个 actor 有一个 **mailbox（邮箱）**
- **当邮箱里出现一条消息、且该 actor 空闲时，它就被激活并处理那条消息**
- **处理完后，它处理邮箱里的另一条消息；如果邮箱为空，它就回去睡觉**
- 处理一条消息时，一个 actor 可以：**创建其他 actor**、**向它知道的其他 actor 发送消息**、以及**创建一个新的状态**，该状态将在处理下一条消息时成为当前状态

**Process（进程）**：**通常是一个更通用的虚拟处理器**，**常常由操作系统实现以促进并发**。**进程可以被（按约定）约束成表现得像 actor**——**我们这里说的就是那类进程**。

#### Actors Can Only Be Concurrent（p181-p182）

**actor 定义里你不会找到的东西**（四条关键性质）：

| # | 性质 |
|---|---|
| ① | **没有任何单一的东西在控制中。**没有东西调度接下来发生什么，或编排信息从原始数据到最终输出的传递 |
| ② | **系统中仅有的状态保存在消息里、以及每个 actor 的局部状态里。**消息**只能被它的接收者读取**才能被查看，而**局部状态在 actor 之外不可访问** |
| ③ | **所有消息都是单向的——没有"回复"的概念。**如果你想要一个 actor 返回响应，**你在发送的消息里包含你自己的邮箱地址**，它会（最终）把响应作为**又一条消息**发到那个邮箱 |
| ④ | **一个 actor 把每条消息处理到完成，且一次只处理一条消息** |

**结果**：**"As a result, actors execute concurrently, asynchronously, and share nothing."**（actors **并发、异步、且不共享任何东西**地执行。）
**"If you had enough physical processors, you could run an actor on each. If you have a single processor, then some runtime can handle the switching of context between them. Either way, the code running in the actors is the same."**

#### Tip 59：Use Actors For Concurrency Without Shared State（p182）

#### A Simple Actor：餐厅的 actor 版实现（p182-p185）

**三个 actor**：**customer（顾客）、waiter（服务员）、pie case（派柜）**。

**消息流**：
1. 我们（作为某种外部的、上帝般的存在）告诉 customer **他们饿了**
2. 作为响应，他们**向 waiter 要派**
3. waiter **向 pie case 请求给这位 customer 一些派**
4. **如果 pie case 有一块可用的**，它会**把那块派发给 customer**，并**同时通知 waiter 把它加到账单上**
5. **如果没有派了**，**case 告诉 waiter**，**waiter 向 customer 道歉**

**实现选择**：用 **JavaScript + Nact 库**（https://github.com/ncthbrt/nact）。作者加了一个小包装层，让你可以**把 actor 写成简单对象**，其中**键是它接收的消息类型，值是收到该消息时要运行的函数**。（**多数 actor 系统都有类似的结构，但细节取决于宿主语言。**）

**customer actor**（能接收三种消息：`hungry for pie`（外部上下文发）、`put on table`（派柜发）、`no pie left`（服务员发））：

```javascript
// concurrency/actors/index.js
const customerActor = {
  'hungry for pie': (msg, ctx, state) => {
    return dispatch(state.waiter,
                    { type: "order", customer: ctx.self, wants: 'pie' })
  },
  'put on table': (msg, ctx, _state) =>
    console.log(`${ctx.self.name} sees "${msg.food}" appear on the table`),
  'no pie left': (_msg, ctx, _state) =>
    console.log(`${ctx.self.name} sulks…`)
}
```

**waiter actor**：

```javascript
const waiterActor = {
  "order": (msg, ctx, state) => {
    if (msg.wants == "pie") {
      dispatch(state.pieCase,
               { type: "get slice", customer: msg.customer, waiter: ctx.self })
    }
    else {
      console.dir(`Don't know how to order ${msg.wants}`);
    }
  },
  "add to order": (msg, ctx) =>
    console.log(`Waiter adds ${msg.food} to ${msg.customer.name}'s order`),
  "error": (msg, ctx) => {
    dispatch(msg.customer, { type: 'no pie left', msg: msg.msg });
    console.log(`\nThe waiter apologizes to ${msg.customer.name}: ${msg.msg}`)
  }
};
```

**pie case actor**（**有状态**：一个装着它所持有所有派块的数组）：

```javascript
const pieCaseActor = {
  'get slice': (msg, context, state) => {
    if (state.slices.length == 0) {
      dispatch(msg.waiter,
               { type: 'error', msg: "no pie left", customer: msg.customer })
      return state
    }
    else {
      var slice = state.slices.shift() + " pie slice";
      dispatch(msg.customer,
               { type: 'put on table', food: slice });
      dispatch(msg.waiter,
               { type: 'add to order', food: slice, customer: msg.customer });
      return state;
    }
  }
}
```

**启动 actors 并传初始状态**（派柜得到它包含的派块初始列表；服务员得到一个指向派柜的引用；顾客们得到一个指向服务员的引用）：

```javascript
const actorSystem = start();

let pieCase = start_actor(
  actorSystem,
  'pie-case',
  pieCaseActor,
  { slices: ["apple", "peach", "cherry"] });

let waiter = start_actor(
  actorSystem,
  'waiter',
  waiterActor,
  { pieCase: pieCase });

let c1 = start_actor(actorSystem,   'customer1',
                     customerActor, { waiter: waiter });
let c2 = start_actor(actorSystem,   'customer2',
                     customerActor, { waiter: waiter });
```

**启动（两个贪心的顾客：customer1 要 3 块，customer2 要 2 块）**：

```javascript
dispatch(c1, { type: 'hungry for pie', waiter: waiter });
dispatch(c2, { type: 'hungry for pie', waiter: waiter });
dispatch(c1, { type: 'hungry for pie', waiter: waiter });
dispatch(c2, { type: 'hungry for pie', waiter: waiter });
dispatch(c1, { type: 'hungry for pie', waiter: waiter });
sleep(500)
  .then(() => {
    stop(actorSystem);
  })
```

**运行结果**（原书注明：**你看到的顺序很可能不同**）：

```
$ node index.js
customer1 sees "apple pie slice" appear on the table
customer2 sees "peach pie slice" appear on the table
Waiter adds apple pie slice to customer1's order
Waiter adds peach pie slice to customer2's order
customer1 sees "cherry pie slice" appear on the table
Waiter adds cherry pie slice to customer1's order
The waiter apologizes to customer1: no pie left
customer1 sulks…
The waiter apologizes to customer2: no pie left
customer2 sulks…
```

> [!note] 关键观察：3 块派、5 个请求 → **没有人拿到"不存在的派"**，也没有任何 lock/semaphore 代码。

#### No Explicit Concurrency（p184-p185）

> **"In the actor model, there's no need to write any code to handle concurrency, as there is no shared state."**（**在 actor 模型里，不需要写任何处理并发的代码，因为没有共享状态**。）
> **"There's also no need to code in explicit end-to-end 'do this, do that' logic, as the actors work it out for themselves based on the messages they receive."**（也不需要写显式的端到端"做这个、做那个"逻辑，**因为 actors 根据它们收到的消息自己把事情理出来**。）
> **"There's also no mention of the underlying architecture. This set of components work equally well on a single processor, on multiple cores, or on multiple networked machines."**（这套组件**在单处理器、多核、或多台联网机器上都同样工作良好**。）

#### Erlang Sets the Stage（p185）

**"The Erlang language and runtime are great examples of an actor implementation (even though the inventors of Erlang hadn't read the original Actor's paper)."**

| Erlang 特性 | 说明 |
|---|---|
| 命名 | **Erlang 把 actors 叫做 processes**，但**它们不是普通的操作系统进程**。就像我们讨论的 actors 一样，**Erlang 进程是轻量的**（**你可以在一台机器上运行数百万个**），并且**通过发送消息通信**。**每个都与其他隔离，所以没有状态共享** |
| **supervision system（监督系统）** | 管理进程的生命周期，**可能在失败时重启一个进程或一组进程**（呼应 Topic 24 的 supervisor trees） |
| **hot-code loading（热代码加载）** | **你可以在不停止系统的情况下替换一个运行中系统的代码** |
| 可靠性 | **Erlang 系统运行着一些世界上最可靠的代码，常常被引用为九个九（nine nines）的可用性** |

> **"But Erlang (and it's progeny Elixir) aren't unique—there are actor implementations for most languages. Consider using them for your concurrent implementations."**

#### Challenges（p186）

| Challenge | 思路拆解 |
|---|---|
| ① **你现在有没有用互斥来保护共享数据的代码？为什么不试着把同样的代码用 actors 写一个原型？** | 这是"Doctor, it hurts → then don't do that"的直接落地：**不是为了替换而替换，而是为了验证"去掉共享状态后这段代码还剩多少"**。多数情况下剩下的才是真正的业务逻辑。 |
| ② **餐厅的 actor 代码只支持点派块。扩展它，让顾客能点 pie à la mode，用独立的 agent 分别管理派块和冰淇淋勺。安排好，使它能处理"其中一个或另一个用完"的情况。** | 这题的难点在于**多资源事务**（p177 那个"两个资源"的问题）。在 actor 模型下的解法方向：**引入一个代表 "pie à la mode" 订单的 actor**（对应作者说的"组合本身就是一种资源"），由它去跟两个资源 actor 交涉；或者**先"预留"再"确认/释放"**（类似两阶段）。注意：**actor 一次只处理一条消息**，所以资源 actor 内部不会出现检查-然后-使用的交错。 |

---

### Topic 36：Blackboards（p187）

> [!abstract] 本节主线
> 题词：**"The writing is on the wall…"** —— Daniel 5 (ref)。
> **侦探破案的比喻**：探长在会议室立起一块大黑板，在上面写下一个问题：
> **"H. Dumpty (Male, Egg): Accident? Murder?"**（**Humpty 真的只是摔下去了，还是被推下去的？**）
> **每个侦探都可以为这桩可能的谋杀谜案做出贡献**——**添加事实、证人陈述、任何可能出现的法医证据**等等。**随着数据积累，某个侦探可能注意到一个关联，并把那个观察或推测也贴上去。**这个过程**跨越所有班次、涉及许多不同的人和 agent**，直到结案。

#### 黑板方法的四个关键特征（原书列举）

| # | 特征 |
|---|---|
| ① | **没有一个侦探需要知道任何其他侦探的存在**——他们**盯着板子看新信息，并添加他们的发现** |
| ② | **侦探们可能受训于不同学科、有不同教育水平和专长、甚至可能不在同一个辖区工作。**他们共享的是**破案的愿望，仅此而已** |
| ③ | **不同的侦探可能在这个过程进行中来来去去，可能上不同的班** |
| ④ | **对"什么可以被放到黑板上"没有限制。**可以是**图片、句子、实物证据**等等 |

> **"This is a form of laissez faire concurrency."**（这是一种**自由放任式（laissez faire）的并发**。）侦探们是**独立的进程、agent、actor** 等等。**有些把事实存到黑板上。另一些把事实从板上取下来，也许组合或处理它们，然后往板上添加更多信息。板子逐渐帮他们得出结论。**
> **历史**：**基于计算机的黑板系统最初用于人工智能应用**——那些待解决的问题又大又复杂：**语音识别、基于知识的推理系统**等等。

> [!info] 建议复习原书图表：第 188 页 - 图 2 侦探黑板
> 板上内容：`H. Dumpty (Male, Egg): Accident? Murder?`、`Photos`、`King's men`、`Eye witness`、`Shell fragments`、`Gambling debts`、`Graffiti on wall`、`Phone logs`、`Wife alibi`；三位侦探：**Holmes / Marple / Spade**。
> 图注的核心结论：**"Someone found a connection between Humpty's gambling debts and the phone logs. Perhaps he was getting threatening phone calls."** —— **黑板的价值在于让"原本没人被指派去发现"的关联自己浮现**。

#### 历史上的黑板系统（p188）

| 系统 | 机制 |
|---|---|
| **Linda**（David Gelernter，最早的黑板系统之一） | **把事实存为带类型的元组（typed tuples）**。应用程序可以**往 Linda 里写新元组**，并用**一种模式匹配**查询已有元组 |
| **JavaSpaces、T Spaces**（后来的分布式类黑板系统） | 你可以**在黑板上存"活动的 Java 对象"——不只是数据**，并通过**字段的部分匹配**（**通过模板和通配符**）或**按子类型**来检索。<br>**例子**：假设你有一个类型 `Author`，它是 `Person` 的子类型。你可以**用一个 lastName 值为 "Shakespeare" 的 `Author` 模板**去搜索一个装着 `Person` 对象的黑板。**你会得到作家 Bill Shakespeare，但不会得到园丁 Fred Shakespeare** |

> **"These systems never really took off, we believe, in part, because the need for the kind of concurrent cooperative processing hadn't yet developed."**（我们相信这些系统从未真正起飞，**部分原因是"那种并发协作式处理"的需求当时还没发展起来**。）

#### A Blackboard in Action 实例：抵押贷款/贷款申请处理（p188-p189）

**背景**：管理这个领域的法律**繁复得令人厌恶**，**联邦、州、地方政府全都有发言权**。贷款方必须**证明他们已经披露了某些事项**，必须**询问某些信息**——但**绝不能问某些其他问题**，如此等等。

**除了这片法律迷雾，我们还要应付以下问题（原书五条）**：

| # | 问题 |
|---|---|
| ① | **响应可以以任何顺序到达。**例如，**信用检查或产权检索的查询可能要花相当多时间**，而**姓名和地址这类项目可能立即可得** |
| ② | **数据收集可能由不同的人做，分布在不同办公室、不同时区** |
| ③ | **有些数据收集由其他系统自动完成。这些数据也可能异步到达** |
| ④ | **尽管如此，某些数据可能仍依赖其他数据。**例如，**在拿到所有权或保险证明之前，你可能无法开始一辆车的产权检索** |
| ⑤ | **新数据的到达可能引发新的问题和策略。**假设信用检查返回了一份不那么光彩的报告；**现在你需要这五份额外的表格，也许还要一份血样** |

**工作流系统的局限**：**"You can try to handle every possible combination and circumstance using a workflow system. Many such systems exist, but they can be complex and programmer intensive. As regulations change, the workflow must be reorganized: people may have to change their procedures and hard-wired code may have to be rewritten."**（随着法规变化，**工作流必须被重组：人们可能不得不改变他们的流程，硬编码的代码可能不得不被重写**。）

#### Tip 60：Use Blackboards to Coordinate Workflow（p189）

> **"A blackboard, in combination with a rules engine that encapsulates the legal requirements, is an elegant solution to the difficulties found here."**
> - **数据到达的顺序无关紧要**：**当一个事实被贴上去时，它可以触发适当的规则**
> - **反馈也很容易处理**：**任何一组规则的输出都可以贴回黑板，并导致又一批适用规则被触发**

#### Messaging Systems Can Be Like Blackboards（p189）

**"As we're writing this second edition, many applications are constructed using small, decoupled services, all communicating via some form of messaging system."**
**这些消息系统（如 Kafka 和 NATS）做的远不止把数据从 A 送到 B**。特别是它们提供：
1. **持久化（以事件日志的形式）**
2. **通过一种模式匹配来检索消息的能力**

> **"This means you can use them both as a blackboard system and/or as a platform on which you can run a bunch of actors."**（**这意味着你既可以把它们当黑板系统用，也可以把它们当"在其上运行一堆 actors"的平台用**。）

#### But It's Not That Simple…（p190）

**"The actor and/or blackboard and/or microservice approach to architecture removes a whole class of potential concurrency problems from your applications. But that benefit comes at a cost."**

| 代价 | 缓解办法 |
|---|---|
| **更难推理**——**"because a lot of the action is indirect"** | 保留一个**消息格式和/或 API 的中央仓库**，**特别是如果这个仓库能为你生成代码和文档** |
| **需要良好的工具来追踪消息和事实在系统中的推进** | **一个有用的技术**：**在某个特定业务功能被启动时加一个唯一的 trace id，然后把它传播给所有涉及的 actors**。**然后你就能从日志文件里重建发生了什么** |
| **部署和管理更麻烦，因为活动部件更多** | **在一定程度上被"系统更颗粒化"所抵消**：**你可以通过替换单个 actor 来更新，而不必替换整个系统** |

#### Exercises（p190）

**Exercise 24**（答案 p302）：**黑板式系统适合下列应用吗？为什么适合，或为什么不适应？**

| 应用 | 思路 |
|---|---|
| **① 图像处理**：你想让**若干并行进程抓取图像的一块块、处理它们、并把完成的块放回去** | **不太适合**。这是**"分块 → 并行处理 → 合并"**的经典模式（见 p172 "Opportunities for Parallelism"），**没有不确定性、没有"新事实引发新规则"、也没有异构参与者**。用简单的并行/管道就够了——黑板会引入不必要的间接性。 |
| **② 群组日程安排**：人们**分散在全球、不同时区、说不同语言**，试图安排一场会议 | **非常适合**。参与者**异构、异步、来去自由**，且**没有任何中央调度者知道全部约束**——正是黑板那四条特征（尤其②"不同学科/不同辖区"和③"来来去去"）的场景。 |
| **③ 网络监控工具**：系统**收集性能统计并收集故障报告，agents 用这些去查找系统中的故障** | **非常适合**。这正是黑板的历史主场（**AI 中的"语音识别、知识推理"**同类）：**数据来源异构、到达异步、且"某个 agent 注意到关联"是核心价值**。 |

#### Challenges（p190）

| Challenge | 思路拆解 |
|---|---|
| **你在现实世界里用黑板系统吗——冰箱旁那个留言板，或者工位上那块大白板？是什么让它们有效？消息是以一致的格式张贴的吗？这要紧吗？** | 这题的要点在后两问：**格式一致性对黑板系统来说不是必需的**（原文特征④明确说"对什么能被放上去没有限制"），但**对机器可读的黑板是必需的**（否则无法模式匹配）。**现实白板之所以有效，恰恰因为人能容忍无格式——这是人机黑板的关键差异。** |

## 第 7 章 While You Are Coding（p192）

> [!tip] 本章定位
> 第 6 章解决的是"代码在时间维度上怎么跑"，第 7 章回到**你敲击键盘的那几分钟**：怎么听直觉、怎么不靠巧合、怎么估算法、怎么重构、怎么写测试、怎么保证安全、怎么命名。全章 8 个 Topic（37-44），是全书**最贴近日常手感**的一章。

**本章导语（p192）**：传统观点认为项目进入编码阶段后，工作基本是"把设计翻译成可执行语句"的机械活。作者认为**这种态度是软件项目失败的最大单一原因**——很多系统最终变得丑陋、低效、结构不良、不可维护，或者干脆就是错的。

> [!note] 核心论断：编码不是机械的
> 如果编码是机械的，那么 1980 年代初人们寄予厚望的那些 **CASE 工具**早就把程序员取代了。**每分钟都有决策要做**——这些决策需要仔细思考和判断，才能让程序享有长久、准确、多产的生命。
>
> 作者用**开车**作比（p193）：大多数人大部分时间可以自动驾驶——我们不会明确命令脚去踩踏板、手去转方向盘，只是想"减速右转"。但**好的、安全的司机会不断审视路况、检查潜在问题、把自己放在有利位置**以应对意外。编码同理：它可能大体上是常规的，但**保持警觉能避免灾难**。

本章 8 个 Topic 的导览（p192-193）：

| Topic | 标题 | 一句话要点 |
|---|---|---|
| **37** | Listen to Your Lizard Brain | 不是所有决策都是**有意识**的；学会 harness 你的直觉 |
| **38** | Programming by Coincidence | 听直觉 ≠ 开自动驾驶。**不主动思考的开发者是在"靠巧合编程"** |
| **39** | Algorithm Speed | 估算代码速度，在问题发生前发现它们 |
| **40** | Refactoring | 随着推进**持续**修正既有代码 |
| **41** | Test to Code | 测试**不是为了找 bug，而是为了拿到反馈**：设计、API、耦合 |
| **42** | Property-Based Testing | 自己测自己的代码会带入偏见→让**计算机**替你做宽范围测试 |
| **43** | Stay Safe Out There | 世界很凶险，有**主动想搞破坏你的人**；写可读、易推理的代码 |
| **44** | Naming Things | 命名是最难的事之一；警惕**语义漂移（semantic drift）** |

### Topic 37：Listen to Your Lizard Brain（p192）

**题记**（Gavin de Becker, *The Gift of Fear*）：
> Only human beings can look directly at something, have all the information they need to make an accurate prediction, perhaps even momentarily make the accurate prediction, and then say that it isn't so.
> （只有人类能直视某物、拥有做出准确预测所需的全部信息、甚至可能一瞬间做出了准确预测——然后说"不是这样的"。）

> [!note] 直觉是什么（核心考点）
> - de Becker 的核心主题：作为" sophisticated 的人类"，我们**学会了忽视自己动物性的一面——本能、蜥蜴脑**。他声称大多数在街上被袭击的人，在袭击前都**意识到自己感到不安或紧张**，只是他们告诉自己"我在犯傻"。然后那个身影从黑暗的门洞里走了出来……
> - **直觉是对打包进非意识大脑的"模式"的响应**。有些是天生的，有些是通过重复习得的。
> - 作为程序员积累经验时，你的大脑在**铺设 tacit knowledge（隐性知识）的层**：什么管用、什么不管用、某类错误的可能成因、你日常注意到的所有东西。
>   - 生动例子：**你和别人停下来聊天时，你的大脑会去按保存键**——即使你没意识到自己在做这件事。
> - **无论来源如何，直觉有一个共同点：它没有语言。直觉让你"感觉"，而不是让你"思考"。**
>   - 所以直觉被触发时，你不会看到闪烁的灯泡和横幅；你会**紧张、反胃、或者觉得"这活儿工作量太大了"**。
> - **诀窍分两步**：① 先**注意到**它正在发生；② 然后**弄清为什么**。

#### Fear of the Blank Page（p193）

每个人都害怕空屏幕、那个被一堆"无"包围的孤独闪烁光标。开始一个新项目（甚至既有项目里的一个新模块）可能是令人不安的体验。我们很多人宁愿推迟做出"开始"这一初始承诺。

作者认为有**两个问题**导致这种恐惧，而且**两者有同一个解**：

| 问题 | 说明 |
|---|---|
| **① 蜥蜴脑在试图告诉你某件事** | 某种**怀疑潜伏在感知表面之下**。这是重要的。有过犹豫或勉强时，可能是你的经验在试图对你说话。** heed it（重视它）**。你可能说不清到底哪里不对，但给它时间，你的怀疑大概会**结晶成某种更扎实、可处理的东西** |
| **② 你只是怕自己会犯错** | 这个恐惧是合理的。开发者**把很多自我投入到了代码里**；我们会把代码里的错误当成对我们能力的评价。可能也有**冒名顶替综合征（imposter syndrome）**的成分：我们觉得这个项目超出我们能力，看不到通往终点的路，走一段就得承认迷路了 |

> **Let your instincts contribute to your performance.**（让直觉为你的表现做贡献。）

#### Fighting Yourself（p193）

有时代码就是"从你的大脑飞进编辑器"：想法变成 bit 似乎毫不费力。

另一些日子，编码感觉像**在泥里上坡行走**：每走一步都要巨大努力，而且每走三步往回滑两步。

但作为专业人士，你坚持走下去，一步又一步泥泞地走：你有工作要做。**不幸的是，这大概恰恰是你应该做的反面。**

> [!warning] 易错点：把"卡住"当成"再加把劲"
> **你的代码在试图告诉你某件事。它在说：这件事比它该有的难度更难。**
> 也许是结构或设计错了，也许你在解决错误的问题，也许你只是在制造**一整座蚂蚁农场那么多的 bug**。
> 不论原因是什么，**你的蜥蜴脑正在从代码里感知反馈**，并且拼命想让你听。
> 此时的正确动作不是"更用力地推"，而是**停下来**。

#### How to Talk Lizard（Tip 61）

#### Tip 61：Listen to Your Inner Lizard（p194）

> **Tip 61：Listen to Your Inner Lizard**

作者说：我们谈了很多"倾听直觉、倾听非意识、倾听蜥蜴脑"，而**技巧总是相同的**，分三级递进：

**第一级：停下来，给大脑时间和空间自我组织**
- 停止思考代码，去做一段时间**不需要动脑的事，且远离键盘**：散步、吃午饭、和人聊天。也许**睡一觉**。
- 让想法**自己 percolate（渗透）上来**：**你无法强迫它**。最终它们可能冒泡到意识层面，你就有了那种 *a ha!* 时刻。

**第二级：把问题外化（externalize）**
- 给你正在写的代码**画涂鸦**；
- 或者向同事解释（**最好是非程序员**）；
- 或者向**你的橡皮鸭**解释。
- 原理：把问题的不同部分**暴露给你大脑的不同区域**，看哪一块能更好地把握困扰你的东西。
- 作者经历：我们数不清有多少次，其中一个人在向另一个人解释问题时突然"噢！当然！"然后中断对话去修了。

**第三级：还不行？该行动了 → 用原型**
- "我们需要告诉你的大脑：你接下来要做的事**不重要**。而我们通过**做原型**来做到这一点。"

#### It's Playtime!（p194-195）—— 对空白页的"大脑黑客"

作者诚实自述：Andy 和 Dave 都曾花数小时盯着空编辑器 buffer。输入一些代码，看天花板，再喝一杯，再输入一些代码，去读一个关于两只尾巴的猫的有趣故事，再输入一些代码，然后全选/删除，重新开始。如此反复。

**多年来他们发现了一个似乎有效的 brain hack**：告诉自己"我需要做一个原型"。

- 如果你面对**空白屏幕**：找项目里你想探索的某个方面。也许你在用一个新框架，想看看它怎么做数据绑定；也许是个新算法，想探索它在边界条件下的表现；也许想试几种不同的用户交互风格。
- 如果你在**改既有代码而它在"推回来"**：把它先 stash 到某处，然后**原型一个相似的东西**。

> [!note] 原型四步法（可直接照做的检查清单）
> 1. **在一张便利贴上写 "I'm prototyping"，贴在屏幕边上。**
> 2. **提醒自己：原型就是注定要失败的。** 再提醒自己：**原型会被扔掉，即使它们没失败。做这件事没有任何 downside。**
> 3. **在空的编辑器 buffer 里，写一句注释**，用一句话描述你想学到/做到什么。
> 4. **开始编码。**
>
> 补充规则：
> - 如果你开始产生怀疑，**看那张便利贴**。
> - 如果编码过程中，那股挥之不去的疑虑**突然结晶成一个实实在在的担忧**，那么**处理它**。
> - 如果你做完了实验**仍然感到不安**，回到"散步 / 讲述 / 抽离时间"重新开始。
> - 但在作者经验里：**在第一个原型的某个时刻，你会惊讶地发现自己正哼着歌、享受创造代码的感觉**。紧张感蒸发了，被一种紧迫感取代：咱们把它做完！
> - 到这一步你就知道该怎么做了：**删掉所有原型代码，扔掉便利贴，用闪亮的新代码填满那个空 buffer。**

> [!question] 自测
> 为什么"原型注定被扔掉"这一条如此关键？因为它**绕过了蜥蜴脑的恐惧**：恐惧的根源是"这段代码会被评判/会留下痕迹/会证明我不行"。当你事先声明"它会被删掉"，大脑就不再把这次编码当作**承诺**，从而**解除抑制**。这也与 **曳光弹** 的区别形成对照（见 Topic 13）：曳光弹是**要保留的骨架**，原型是**要扔掉的一次性探索**。

#### Not Just Your Code（p195）

我们工作的很大一部分是**处理既有代码**，往往是别人写的。那些人的直觉和你不同，所以他们做的决定也不同。**不一定更差；只是不同。**

- **机械读法**：你可以机械地读他们的代码，艰难地跋涉，对看起来重要的东西做笔记。这是苦差事，但**有效**。
- **实验读法（推荐）**：当你发现某些地方做得"很奇怪"时，**记下来**。持续这么做，然后**寻找模式**。如果你能看出**是什么驱使他们那样写代码**，你会发现理解这份代码的工作变得容易得多——你就能**有意识地应用他们 tacitly 应用的那些模式**。而且你可能**顺路学到点新东西**。

#### Not Just Code（p195-196）

学会在编码时倾听直觉是一项重要技能。但它**同样适用于更大的图景**：有时**一个设计就是感觉不对**，或**某个需求让你感到不安**。停下来分析这些感觉。如果你在一个支持性的环境里，**把它们说出来**。探索它们。很可能**有什么东西潜伏在那个黑暗的门洞里**。倾听你的直觉，在问题扑出来之前避开它。

> [!info] Related Sections Include（原书交叉引用）
> Topic 13 Prototypes and Post-it Notes（p56）· Topic 22 Engineering Daybooks（p100）· Topic 46 Solving Impossible Puzzles（p252）

#### Challenges（p196）

| Challenge | 思路拆解 |
|---|---|
| **有没有某件你知道自己该做、却因为感觉有点可怕或困难而一直推迟的事？把本节的技术用上去。给它 time box 一小时，也许两小时，并向自己承诺：铃响时你会删掉你做的东西。你学到了什么？** | 这题的**设计意图**就是让你亲身体会"便利贴 + 注定被扔"这套 hack 的效果。关键在两个约束：**① time box（有界）② 承诺删除（无风险）**。缺少任何一条，蜥蜴脑都不会解除抑制。建议真做一次，并把"学到了什么"记进 **engineering daybook**（见 Topic 22）。 |

---

### Topic 38：Programming by Coincidence（p197）

**开篇比喻——黑白老战争片（p197）**：疲惫的士兵小心翼翼地从灌木丛中前进。前方有一片空地：有地雷，还是可以安全通过？没有任何迹象表明这是雷区——没有标志、铁丝网或弹坑。士兵用刺刀戳前方地面并畏缩，等着爆炸。没有爆炸。于是他继续艰辛地穿过这片区域，边走边戳。最终，确信这片地是安全的，他挺直身子自豪地向前行进——**然后被炸成碎片**。

> **士兵最初的探雷什么也没发现，但这仅仅是运气好。他被引导到了一个错误的结论——结果是灾难性的。**
> 作为开发者，我们也在雷区里工作。**每天有数百个陷阱等着抓我们。** 记住那个士兵的故事，我们应该警惕**得出错误结论**。我们应该避免 **programming by coincidence（靠巧合编程）**——依赖运气和偶然的成功——转而 **programming deliberately（审慎地编程）**。

#### How to Program by Coincidence（p197）

Fred 的例子：Fred 接到一个编程任务。他敲一些代码，试一下，似乎能工作。再敲一些代码，试一下，似乎仍能工作。这样编码几周后，程序突然停止工作，而经过数小时尝试修复，他仍然不知道为什么。Fred 很可能花大量时间绕着这段代码追查，却永远修不好。无论他做什么，它就是似乎无法正常工作。

> [!note] 核心考点：Fred 不知道代码为什么失败，因为**他一开始就不清楚它为什么能工作**
> 在 Fred 所做的有限"测试"下，它似乎能工作——**但那只是巧合**。被虚假的信心鼓舞，Fred 冲进了湮没。
>
> 作者的反问："现在，大多数聪明人可能认识某个像 Fred 这样的人，但我们知道得更好。我们不依赖巧合——**是吧？**"

#### Accidents of Implementation（p198）

**实现的偶然**：仅仅因为代码当前是这样写的，才发生的那些事情。你最终**依赖了未被文档化的错误或边界条件**。

- 假设你用坏数据调用一个例程。该例程以某种特定方式响应，你就基于那个响应写代码。**但作者并不打算让该例程那样工作——那甚至从未被考虑过。** 当该例程被"修复"时，你的代码可能就崩了。
- 最极端的情况：你调用的那个例程**甚至可能被设计成不做你想做的事**，但它似乎工作得还行。**以错误的顺序调用，或在错误的上下文中调用，是相关问题。**

**Fred 的 GUI 渲染代码（原书原样）**：

```java
paint();
invalidate();
validate();
revalidate();
repaint();
paintImmediately();
```

这些例程**从不被设计成这样被调用**；虽然它们似乎能工作，那真的只是巧合。

更糟的是：当场景最终真的画出来时，Fred **不会**回去删掉那些多余的调用——**"它现在能工作了，最好别动它……"**

> [!warning] 为什么必须回头清理"看起来能工作"的代码（原书给出 5 条）
> 1. **它可能并不是真的在工作**——只是看起来像。
> 2. **你所依赖的边界条件可能只是个偶然。** 在不同环境（不同的屏幕分辨率、更多的 CPU 核）下，它可能表现不同。
> 3. **未文档化的行为可能随着库的下一个 release 而改变。**
> 4. **额外的、不必要的调用让你的代码更慢。**
> 5. **额外的调用增加了引入它们自己的新 bug 的风险。**

**对策分两侧**：
- 对你写的、别人会调用的代码：良好的**模块化**基本原则 + 把实现藏在**小的、文档良好的接口**后面都能帮上忙。一份**规格良好的契约**（见 **契约式设计** Topic 23, p104）能消除误解。
- 对你调用的例程：**只依赖文档化的行为**。如果出于某种原因你做不到，那就**把你的假设好好地文档化**。

#### Close Enough Isn't（p199）

> [!note] 核心案例：整个项目因"只差 1"而被废掉
> 作者曾参与的一个大项目：从现场**大量硬件数据采集单元**馈入数据并生成报告。这些单元**跨越多个州和时区**，由于各种后勤和历史原因，**每个单元都被设为本地时间**。
>
> 结果：由于**时区解释冲突**和**夏令时政策不一致**，结果**几乎总是错的，但只差 1**。项目上的开发者养成了习惯：就 **+1 或 -1** 来得到正确答案，理由是"只在这一处差 1"。然后下一个函数看到这个值反方向差了 1，就再把它改回去。
>
> **但"只是有时差 1"这个事实是巧合，它掩盖了一个更深、更根本的缺陷。** 由于没有**正确的时间处理模型**，整个大型代码库随着时间退化成**一堆站不住脚的 +1 和 -1 语句**。最终，其中没有一处是正确的，**项目被废弃了**。
>
> 原书脚注（ battle-scarred 的忠告）：**"UTC is there for a reason. Use it."**（UTC 的存在是有原因的。用它。）

> [!question] 自测
> 这个案例与 **DRY 原则** 是什么关系？表面上那些 +1/-1 不是"重复的知识"，但它们的**根因是同一个缺失的抽象**：一个正确的时间处理模型。DRY 说的"每一条知识必须有单一、明确、权威的表示"——这里缺失的知识就是"时间是什么"。**散落的 +1/-1 是那条缺失知识的低质量代理。**

#### Phantom Patterns（p199）

人类**被设计成会看到模式和因果**，即使那只是巧合。

- 例子：**俄罗斯领导人总是在秃头和多毛之间交替**——近 200 年来，一位秃头（或明显在秃）的俄罗斯国家领导人接替一位不秃（"多毛"）的，反之亦然。（原书脚注给出 Wikipedia 链接：Correlation does not imply causation）
- 你不会写依赖"下一位俄罗斯领导人是秃还是多毛"的代码，**但在某些领域我们一直这样思考**：赌徒在彩票号码、骰子游戏或轮盘赌里想象模式，而事实上这些是**统计独立的事件**。在金融领域，股票和债券交易同样充斥着巧合而非真实可辨的模式。
- **每 1000 个请求显示一次间歇性错误的日志文件**，可能是一个难以诊断的竞态条件，也可能只是一个老式 bug。**在你机器上通过、在服务器上不通过的测试**，可能表明两个环境有差异，也可能只是巧合。
- **Don't assume it, prove it.**（别假设，证明它。）

#### Accidents of Context（p200）

你也可以有"上下文的偶然"。假设你在写一个工具模块：

| 你在无意中依赖了什么？ | 检查项 |
|---|---|
| 只因为你当前在为一个 GUI 环境编码，这个模块就必须依赖 GUI 存在吗？ | ❑ |
| 你依赖用户说英语吗？依赖用户识字吗？ | ❑ |
| 你依赖**当前目录可写**吗？ | ❑ |
| 你依赖某些**环境变量或配置文件**存在吗？ | ❑ |
| 你依赖**服务器上的时间是准确的**吗——在什么容差内？ | ❑ |
| 你依赖**网络的可用性和速度**吗？ | ❑ |
| 当你从网上找到的第一个答案里复制代码时，**你确定你的上下文是一样的吗**？或者你是在构建 **"cargo cult" 代码**——徒具形式而无内容？ | ❑ |

> **Finding an answer that happens to fit is not the same as the right answer.**（找到一个碰巧适用的答案，不等于找到了正确的答案。）
> 原书脚注把 "cargo cult" 指向 Topic 50, *Coconuts Don't Cut It*, p270。

#### Tip 62：Don't Program by Coincidence（p200）

> **Tip 62：Don't Program by Coincidence**（副标题：Implicit Assumptions）

- 巧合**在所有层面**都可能误导——从生成需求一直到测试。
- **测试尤其充满了虚假的因果关系和巧合的结果**。很容易假设 X 导致 Y，但正如 Topic 20 Debugging（p88）所说：**don't assume it, prove it**。
- 在所有层面，人们都带着**许多假设**在操作——但这些假设**很少被文档化，而且经常在不同开发者之间冲突**。
- **不基于确凿事实的假设，是所有项目的祸根（the bane of all projects）。**

#### How to Program Deliberately（p200-201）

目标：少花时间 churn 代码、尽可能早地在开发周期中捕获并修复错误、并且**从一开始就制造更少的错误**。以下 9 条：

| # | 条目 | 要点 |
|---|---|---|
| 1 | **Always be aware of what you are doing** | Fred 让事情慢慢失控，直到像 p8 那只青蛙一样被煮了（呼应 **破窗效应**/Topic 4） |
| 2 | **Can you explain the code, in detail, to a more junior programmer?** | 如果不能，也许你在依赖巧合 |
| 3 | **Don't code in the dark** | 构建一个你没有完全理解的应用，或使用你不理解的技术，你很可能被巧合咬到。**如果你不确定它为什么能工作，你就不会知道它为什么失败** |
| 4 | **Proceed from a plan** | 无论那个计划在你脑子里、在鸡尾酒餐巾背面、还是在白板上 |
| 5 | **Rely only on reliable things** | 不要依赖假设。如果你分辨不出某物是否可靠，**假设最坏情况** |
| 6 | **Document your assumptions** | **契约式设计**（Topic 23, p104）能帮你在自己脑中澄清假设，也能帮你把它们传达给别人 |
| 7 | **Don't just test your code, but test your assumptions as well** | 别猜，**真的去试**。写一个断言来测试你的假设（Topic 25, p115）。**如果断言是对的，你改进了代码里的文档；如果发现假设是错的，那算你走运** |
| 8 | **Prioritize your effort** | 把时间花在重要的方面；**多半这些就是难的部分**。如果基础或基础设施不正确，再出色的花哨功能也无关紧要 |
| 9 | **Don't be a slave to history** | 不要让既有代码决定未来的代码。**所有代码，只要不再合适，都可以被替换**。即使在一个程序内部，也别让已做的事约束你接下来要做的事——**准备好重构**（Topic 40, p209）。这个决定可能影响项目进度。**假设是：影响会小于不做这个改变的代价** |

> [!warning] 原书对第 9 条的自我限制（别走过头）
> 原书脚注：**"You can also go too far here. We once knew a developer who rewrote all source he was given because he had his own naming conventions."**（这方面你也可能走得太远。我们曾认识一位开发者，他会把拿到的所有源码都重写一遍，因为他有自己的命名规范。）

#### Related Sections Include（p202）

Topic 4 Stone Soup and Boiled Frogs（p8）· Topic 9 DRY（p30）· Topic 23 Design by Contract（p104）· Topic 34 Shared State Is Incorrect State（p174）· Topic 43 Stay Safe Out There（p231）

#### Exercises（p202）

**Exercise 25**（答案 p303）：**供应商的数据馈送给你一个表示键值对的元组数组。键 `DepositAccount` 对应的值里存着账号字符串：**
```elixir
[
  ...
  {:DepositAccount, "564-904-143-00"}
  ...
]
```
**它在 4 核开发者笔记本和 12 核构建机器上的测试中工作完美，但在运行在容器里的生产服务器上，你不断拿到错误的账号。发生了什么？**

> 思路：这是 **accidents of context** 的教科书案例。4 核 / 12 核 / 容器三者的差异不是"核数"，而是**容器里的 CPU 核数（以及内存、调度）不同**导致**元组/列表的处理顺序或并发度不同**。账号是字符串 `"564-904-143-00"`，但被当作某种**结构化数值**来解析/排序时，顺序依赖就会暴露。**根因类别：你依赖了"数组顺序"这一没有被契约保证的属性**（比如把"第一个匹配的键"当成权威）。要注意：这是一个"没有中央权威表示"的 **DRY 原则** 违反——账号这一知识的来源顺序不该由运行时环境决定。

**Exercise 26**（答案 p303）：**你在写一个语音告警的自动拨号器，必须管理一个联系人信息数据库。ITU 规定电话号码不超过 15 位，所以你把联系人的电话号码存在一个保证能装下至少 15 位的数值字段里。你在整个北美彻底测试过，一切正常，但突然你开始收到来自世界其他地区的大量投诉。为什么？**

> 思路：**accidents of context** —— 你依赖了"北美号码"这一未文档化的上下文。两类问题：① **前导零**（很多国家号码以 0 开头，数值字段会把它吃掉）；② **`+` 国际前缀 / 国家码**无法用数值表示；③ 15 位"数值"在某些语言/数据库里会溢出或丢精度。**根本教训：电话号码不是数字，是字符串。** 与 Exercise 25 同源——**你依赖了类型的物理表示而非语义**。

**Exercise 27**（答案 p303）：**你写了一个应用，为一家邮轮餐厅（5000 座）按比例放大常用食谱。但你收到投诉说换算不精确。你检查了，代码用的换算公式是 16 cups 等于 1 gallon。这对的吧？**

> 思路：这是 **accidents of context + 单位制** 问题：美制加仑 = 16 美制杯，但**英制（帝国）加仑 = 16 帝国杯，而帝国杯与美制杯容量不同**；更关键的是**杯（cup）本身在不同国家定义不同**（美制 236.588 mL、法制 250 mL、日法制 200 mL）。教训：**不要依赖"看起来显然"的换算常数，把它们显式建模为单位类型**（呼应 Tip 79 Policy Is Metadata：单位换算规则是元数据/策略，不该硬编码成魔法数字）。

---

### Topic 39：Algorithm Speed（p203）

**开篇**（p203）：Topic 15 Estimating（p65）谈的是估算"走过城镇要多久"或"项目要多久完成"。但还有另一种 Pragmatic Programmer 几乎每天都要用的估算：**估算算法使用的资源**——时间、处理器、内存等。

这类估算经常是**关键性的**：
- 在两种做法之间，你选哪个？
- 你知道程序处理 1,000 条记录要跑多久，但它**扩展到 1,000,000 条**会怎样？
- **代码的哪些部分需要优化？**

> 事实证明，这些问题往往可以用**常识**、一些**分析**、以及一种叫做 **Big-O 记法**的近似写法来回答。

#### What Do We Mean by Estimating Algorithms?（p203）

大多数非平凡算法处理某种**可变输入**——排序 n 个字符串、求一个 m×n 矩阵的逆、或用 n-bit 密钥解密一条消息。通常，**输入的大小会影响算法**：输入越大，运行时间越长或使用的内存越多。

- 如果关系**总是线性的**（时间随 n 的值直接成比例增长），这一节就不重要了。
- 然而，**大多数重要算法不是线性的**。
  - **好消息**：很多是**亚线性的（sublinear）**。例如**二分查找**在找匹配时不需要查看每个候选。
  - **坏消息**：另一些算法**比线性差得多**；运行时间或内存需求的增长远快于 n。**一个处理 10 个条目要一分钟的算法，处理 100 个可能要一辈子。**

> [!note] 核心考点：作者的实际工作方式
> **我们发现，每当我们写含有循环或递归调用的东西时，我们会下意识地检查运行时间和内存需求。** 这**很少是一个正式的过程**，而更像是一个快速确认：我们正在做的事在当前情形下是否明智。然而，我们有时确实会发现自己在做更详细的分析。**那就是 Big-O 记法派上用场的时候。**

#### Big-O Notation（p204）

**Big-O 记法，写作 O( )，是一种处理近似的数学方式。**

- 当我们写某个排序例程以 **O(n²)** 时间排序 n 条记录时，我们只是在说：**最坏情况所花的时间将随 n 的平方变化**。记录数翻倍，时间大约增加四倍。
- **把 O 想成 "on the order of"（……的量级）。**

**三个关键性质**：

| 性质 | 说明 |
|---|---|
| **① 上界** | **O( ) 记法给我们所测量之物（时间、内存等）的值加了一个上界。** 如果我们说一个函数耗时 O(n²)，那么我们知道它耗时的上界**不会增长得比 n² 更快** |
| **② 只保留最高阶项** | 有时我们会得出相当复杂的 O( ) 函数，但由于**当 n 增大时最高阶项会主导这个值**，惯例是**去掉所有低阶项** |
| **③ 去掉常数乘因子** | 不去费心显示任何相乘的常数因子 |

原书给出的等价链：

```
O(n²/2 + 3n)   等同于   O(n²/2)   等同于   O(n²)
```

> [!warning] 易错点：Big-O 是 Big-O 的"特性"，不是缺陷
> 这实际上是 O( ) 记法的一个 **feature**——**一个 O(n²) 算法可能比另一个 O(n²) 算法快 1000 倍，但你从记法上看不出来。**
> **Big-O 永远不会给你时间、内存或其他东西的实际数字：它只是告诉你这些值会如何随着输入变化而变化。**

**Figure 3：Runtimes of various algorithms（p205）—— 七种常见复杂度**（原书原表）：

| 复杂度 | 名称与原书说明 | 原书例子 |
|---|---|---|
| **O(1)** | Constant | 访问数组中的元素、简单语句 |
| **O(lg n)** | Logarithmic | 二分查找。**对数的底无关紧要**，所以这等价于 O(log n) |
| **O(n)** | Linear | 顺序查找 |
| **O(n lg n)** | 比线性差，但差得不多 | 快速排序、堆排序的**平均**运行时间 |
| **O(n²)** | Square law | 选择排序、插入排序 |
| **O(n³)** | Cubic | 两个 n×n 矩阵相乘 |
| **O(Cⁿ)** | Exponential | 旅行商问题、集合划分 |

> [!info] 图表索引：建议复习原书 Figure 3（p205）
> 原书 p205 有一张对比各类算法运行时间的**曲线图**，并与上表并列。**一旦超过 O(n²)，事情很快就失控了。**（语料中该图为文本描述，笔记以表格 + 下面的数值对照还原其信息。）

**100 → 1000 记录的时长对照（原书 p204 的经典段落）**：假设你有个例程处理 100 条记录要 1 秒，处理 1000 条要多久？

| 复杂度 | 处理 100 条 = 1 秒 | 处理 1000 条 |
|---|---|---|
| **O(1)** | 1 秒 | **仍然是 1 秒** |
| **O(lg n)** | 1 秒 | **大约 3 秒** |
| **O(n)** | 1 秒 | **10 秒**（线性增长） |
| **O(n lg n)** | 1 秒 | **约 33 秒** |
| **O(n²)** | 1 秒 | **100 秒** |
| **O(2ⁿ)** | 1 秒 | **约 10²⁶³ 年**——"你可能想去冲杯咖啡……让我们知道宇宙是怎么终结的" |

> **O( ) 记法不只适用于时间**；你可以用它表示算法使用的**任何其他资源**。例如，用它建模**内存消耗**经常很有用（见练习）。

#### Common Sense Estimation（p206）

你可以用常识估算很多基本算法的阶。原书给出 5 种模式：

| 模式 | 阶 | 原书例子与说明 |
|---|---|---|
| **Simple loops** | **O(n)** | 如果一个简单循环从 1 跑到 n，那么算法很可能是 O(n)——时间随 n 线性增长。例子：**穷举搜索、找数组中的最大值、生成校验和** |
| **Nested loops** | **O(m × n)** | 如果你把一个循环嵌套在另一个里面，算法变成 O(m × n)，m 和 n 是两个循环的界限。这常见于**简单排序算法，如冒泡排序**：外层循环依次扫描数组每个元素，内层循环算出该元素放在排序结果里的哪个位置。这类排序算法**倾向于 O(n²)** |
| **Binary chop** | **O(lg n)** | 如果你的算法每循环一圈就把所考虑的集合**减半**，那么它很可能是**对数级**的。**有序列表的二分查找、遍历二叉树、找出机器字中第一个置位的 bit**，都可以是 O(lg n) |
| **Divide and conquer** | **O(n lg n)** | 那些**划分输入、独立处理两半、然后合并结果**的算法可以是 O(n lg n)。经典例子是**快速排序**：把数据划分成两半并递归排序每一半。**虽然技术上讲是 O(n²)**（因为喂给它有序输入时行为会退化），但**快排的平均运行时间是 O(n lg n)** |
| **Combinatoric** | **O(n!) 级别 / 爆炸** | 每当算法开始考察事物的**排列**时，运行时间可能失控。因为排列涉及**阶乘**（1 到 5 这五个数字有 5! = 5×4×3×2×1 = 120 种排列）。**给一个组合算法计时：5 个元素；跑 6 个元素要 6 倍长；7 个元素要 42 倍长。** 例子包括许多公认难题的算法——**旅行商问题、把东西最优地装进容器、把一个数字集合划分成几个总和相同的子集**等。经常用**启发式**来降低这类算法在特定问题域中的运行时间 |

#### Algorithm Speed in Practice（p207）

> 在你的职业生涯中，你不太可能花很多时间写排序例程。**你可用的库里的那些，大概会胜过你不付出大量努力所写的任何东西。** 然而，我们前面描述的那几种基本算法**一次又一次地冒出来**。
>
> - 每当你发现自己在写一个**简单循环**，你就知道你有个 **O(n)** 算法。
> - 如果那个循环里含一个**内层循环**，那你面对的是 **O(m × n)**。
>
> **你应该问自己：这些值能变多大？** 如果数字是**有界的**，那你就知道代码要跑多久。如果数字**取决于外部因素**（例如隔夜批处理运行里的记录数，或人员名单里的名字数），那你也许该停下来考虑**大值可能对你的运行时间或内存消耗产生的影响**。

#### Tip 63：Estimate the Order of Your Algorithms（p207）

> **Tip 63：Estimate the Order of Your Algorithms**

你可以采取的一些应对潜在问题的方法：

1. **如果你有个 O(n²) 算法，试着找一个 divide-and-conquer 的方法，把你带到 O(n lg n)。**
2. **如果你不确定代码要跑多久、或要用多少内存，试着运行它，改变输入记录数（或任何可能影响运行时的东西）。然后画出结果图。** 你很快就能对**曲线的形状**有个好概念：它是向上弯的、是一条直线、还是随着输入增大而**趋于平坦**？**三四个点就应该能给你一个概念。**
3. **也考虑你在代码本身里到底在做什么。** 一个**简单的 O(n²) 循环，对于较小的 n，很可能比一个复杂的 O(n lg n) 循环表现得更好**，特别是当那个 O(n lg n) 算法有一个**昂贵的内层循环**时。

> [!warning] 易错点：别忘了实践层面的考量（原书特别强调）
> 在所有这些理论中间，别忘了还有**实际的考量**：
> - 对于**小的输入集**，运行时可能**看起来**是线性增长的。**但喂给代码几百万条记录，随着系统开始 thrash，时间突然就退化。**
> - **如果你用随机输入键测试一个排序例程，你可能在它第一次遇到有序输入时感到惊讶。**
> - 尽量**同时覆盖理论和实践两方面的基础**。
> - **在所有这些估算之后，唯一算数的计时，是你的代码在生产环境中、用真实数据运行的速度。**（这就引出了下一条 Tip）

#### Tip 64：Test Your Estimates（p207）

> **Tip 64：Test Your Estimates**

**如果很难拿到准确的计时，用代码 profiler 来数一数算法中不同步骤被执行了多少次，并把这些数字对输入大小作图。**

#### Best Isn't Always Best（p208）

你在选择合适的算法时也需要**务实**——**最快的那个并不总是最适合这份工作的**：

- 给定一个**小的输入集**，一个**直截了当的插入排序**表现得和**快速排序**一样好，而且**写和调试花的时间更少**。
- 你也需要小心，如果你选的算法有**很高的 setup 成本**。对于小输入集，这个 setup 可能**让运行时间相形见绌**，使该算法不合适。
- 也要**警惕过早优化（premature optimization）**。在投入你宝贵的时间去改进一个算法之前，**先确定它真的是瓶颈**，这总是一个好主意。

#### Related Sections Include（p208）

Topic 15 Estimating（p65）

#### Challenges（p208）

| Challenge | 思路拆解 |
|---|---|
| **每个开发者都应该对算法如何设计和分析有感觉。Robert Sedgewick 写了一系列易懂的书（*Algorithms* [SW11]、*An Introduction to the Analysis of Algorithms* [SF13] 等）。我们建议你的收藏里加一本他的书，并特意去读它。** | 阅读书目型 Challenge。Sedgewick 偏向"可视化 + 实践"，是入门首选。 |
| **对那些想要比 Sedgewick 更细的人，读 Donald Knuth 的权威之作 *The Art of Computer Programming* 系列**（Vol.1 Fundamental Algorithms [Knu98]；Vol.2 Seminumerical Algorithms [Knu98a]；Vol.3 Sorting and Searching [Knu98b]；Vol.4A Combinatorial Algorithms, Part 1 [Knu11]） | 深度型。注意 Vol.3 正对应本 Topic 的排序/查找主题。 |
| **在接下来的第一个练习里我们考察对长整数数组排序。如果键更复杂、键比较的开销很高，影响是什么？键的结构会影响排序算法的效率吗？还是最快的排序永远最快？** | 关键洞察：**比较开销高时，减少比较次数的算法优势被放大**；反之若移动/交换开销高（如大对象），则减少移动的算法（如**链表排序、间接排序/索引排序**）更优。**"最快的排序永远最快"是错的**——它取决于比较成本 vs 移动成本、缓存局部性、以及数据是否已部分有序。这与上面 "Best Isn't Always Best" 直接呼应。 |

#### Exercises（p208）

**Exercise 28**（答案 p303）：**我们用 Rust 写了一套简单的排序例程（源码链接见原书脚注）。在你可用的各种机器上运行它们。你的数字是否符合预期的曲线？关于机器的相对速度你能推断出什么？各种编译器优化设置的影响是什么？**

> 思路：这是 Tip 64 的直接实践——**实测 + 作图**。要注意三个变量必须分离：**机器速度（常数因子，Big-O 看不见）、编译器优化级别（也是常数因子）、以及 n 的量级（决定曲线形状）**。原书强调 Big-O 不给你常数——这道题正是让你亲眼看到**同一个 O(n²) 在不同机器/优化级别下可以差很多倍，但曲线形状不变**。

**Exercise 29**（答案 p304）：**在 Common Sense Estimation（p206）里我们声称二分查找（binary chop）是 O(lg n)。你能证明吗？**

> 思路：每轮把搜索区间减半。从 n 减到 1 需要 k 步满足 n/2ᵏ ≤ 1，即 2ᵏ ≥ n，所以 **k ≥ log₂n**，故为 **Θ(log₂n) = O(lg n)**（底无所谓，见 Exercise 30）。

**Exercise 30**（答案 p305）：**在 Figure 3（p205）里我们声称 O(lg n) 和 O(log₁₀n)（或任意底的对数）相同。你能解释为什么吗？**

> 思路：换底公式 **logₐn = log_b n / log_b a**。对任意两个底 a、b，**log_b a 是一个常数**，而 Big-O **忽略常数乘因子**。因此所有对数阶同属 **O(lg n)**。

---

### Topic 40：Refactoring（p209）

**题记**（H. F. Lyte, *Abide With Me*）：**Change and decay in all around I see...**

随着程序演进，**重新思考早先的决定、返工部分代码**会变得必要。**这个过程是完全自然的。代码需要演进；它不是静态的东西。**

#### 建筑施工隐喻 vs 园艺隐喻（p209-210）

> [!note] 核心考点：为什么"建筑施工"是个坏隐喻
> 不幸的是，软件开发最常见的隐喻是**建筑施工**。**Bertrand Meyer 的经典著作 *Object-Oriented Software Construction* [Mey97]** 使用了"Software Construction"这个术语；甚至本书两位谦卑的作者在 2000 年代初也为 *IEEE Software* 编过 **Software Construction** 专栏。（原书脚注："是的，我们确实对那个名称表达过关切。"）
>
> 但用 **construction** 作为指导性隐喻，意味着以下步骤：
> 1. **建筑师画出蓝图。**
> 2. **承包商挖地基、建上部结构、布线接管、做收尾。**
> 3. **租户搬进去，从此幸福地生活着，有问题就叫楼宇维修来修。**
>
> **软件不太是那样工作的。**

| 维度 | 建筑施工（construction） | **园艺（gardening）** |
|---|---|---|
| 本质 | 混凝土式的、**无机的** | **有机的** |
| 起始 | 一份蓝图定终身 | 你根据一份**初始计划和条件**种下很多东西 |
| 过程中 | 按图施工 | **有些茁壮，有些注定成为堆肥**。你会**移动植株的相对位置**以利用光与影、风与雨的相互作用。**过密的植株被分株或修剪**，**冲突的颜色被挪到更悦目的位置** |
| 维护 | 坏了叫维修 | **你拔草、给需要额外帮助的植株施肥。你持续监控花园的健康，并按需调整（土壤、植株、布局）** |
| 为什么管理者偏爱它 | **看起来更"科学"、可重复、有严格的汇报层级** | 管理者不习惯 |

> [!warning] 作者的关键提醒
> **但我们不是在建摩天大楼——我们不受物理学和现实世界的边界所约束。** 园艺隐喻**更贴近软件开发的现实**。
> - 也许某个例程**长得太大**，或**试图完成太多**——它需要被一分为二。
> - **没按计划进行的那些东西，需要被拔掉或修剪。**
>
> 词汇界定：**重写（rewriting）、返工（reworking）、重新架构（re-architecting）代码，统称为 restructuring（重构/重组）。** 而这项活动中**有一部分子集，已经作为 refactoring（重构）被实践起来**。

#### Refactoring 的定义（Martin Fowler，p210）

> **Refactoring [Fow19] 被 Martin Fowler 定义为：**
> *"a disciplined technique for restructuring an existing body of code, altering its internal structure without changing its external behavior."*
> （一种**有纪律的技术**，用于重组既有的代码体，**改变其内部结构而不改变其外部行为**。）

**这个定义的关键部分有两条**：

1. **这项活动是 disciplined（有纪律的），不是 free-for-all（放任自流）。**
2. **外部行为不改变；这不是加功能的时候。**

> [!note] 核心考点：重构不是什么（20 周年版特别强调）
> **重构不打算成为一项特殊的、高仪式感的、偶尔为之的活动**——像把整个花园犁掉重新种植那样。
> 相反，**重构是一项日常活动，采取低风险的小步骤**，更像**除草和耙地**。
> **它不是对代码库的放任自流的全盘重写，而是一种有针对性的、精确的方法，帮助保持代码易于改变（easy to change）。**
>
> 为了保证外部行为没有改变，你需要**良好的、自动化的单元测试**来验证代码的行为。
> （这正是 **ETC 原则** 的体现：重构的目的就是 **Easier To Change**。）

#### When Should You Refactor?（p211）

> **你在"学到了某些东西"时重构**；当你比去年、昨天、甚至十分钟前**更好地理解了某件事**时。
> 也许你撞上了一个绊脚石，因为代码不太合适了；或者你注意到**两件应该真正合并的东西**；或者任何别的东西让你觉得**"不对"**——**不要犹豫，去改它。没有比现在更好的时机了（There's no time like the present）。**

原书列出 6 类触发重构的情形：

| 触发 | 说明 |
|---|---|
| **Duplication** | 你发现了一处违反 **DRY 原则** 的地方 |
| **Nonorthogonal design** | 你发现了某处可以做得更**正交** |
| **Outdated knowledge** | **事情在变、需求在漂移、你对问题的理解在增加。代码需要跟上。** |
| **Usage** | 随着系统在真实环境下被真实的人使用，你意识到**某些特性比先前认为的更重要**，而那些"必须有"的特性也许并不是 |
| **Performance** | 你需要**把功能从系统的一个区域移到另一个区域**以改善性能 |
| **The Tests Pass** | **是的，认真的。我们确实说过重构应该是一项小规模的、有良好测试支撑的活动。所以当你加了一小段代码，而那一个额外的测试通过时，你现在就有了一个绝佳的机会，一头扎进去收拾你刚写的东西。** |

> [!note] "The Tests Pass" 这条最容易被忽略
> 大多数人把"测试通过"当成**停下来的信号**。作者把它反过来用：**绿灯正是动手整理的最佳时机**——因为此刻改动范围最小、上下文最新鲜、且有测试兜底。这是把 **重构** 变成**日常节奏**而非"专区"的关键。

#### Real-World Complications（p211-212）

**痛苦管理**：重构你的代码——搬动功能、更新早先的决定——**实际上是一项疼痛管理的练习**。

> 让我们面对它：**改动源码可能相当痛苦**：它本来是能工作的，也许"别去动它"更好。**许多开发者不愿意仅仅因为一段代码"不太对"就重新打开它。**
>
> 于是你走到队友或客户面前说：**"这段代码能工作，但我需要再来一周把它彻底重构一遍。"**
> **我们不能把他们的回复印出来。**

> [!note] 医疗类比（原书 p212，对付"时间压力"这个借口的武器）
> **时间压力常被用作不重构的借口。但这个借口站不住脚：现在不重构，将来修复这个问题要投入的时间会大得多**——那时有**更多的依赖要对付**。到那时会有更多时间吗？**不会。**
>
> 你可以用**医学类比**向他人解释这个原则：**把需要重构的代码想成 "a growth"（一个赘生物/肿瘤）。移除它需要侵入性手术。**
> - **你可以现在就进去，在它还小的时候把它取出来。**
> - **或者，你可以等它长大并扩散——但那时移除它既更昂贵也更危险。**
> - **等得更久，你可能会失去整个病人。**

#### Tip 65：Refactor Early, Refactor Often（p212）

> **Tip 65：Refactor Early, Refactor Often**

- **代码中的附带损害（collateral damage）随时间推移同样可能致命**（见 Topic 3 **Software Entropy**, p6）。
- **重构和大多数事情一样，在问题还小的时候更容易做**，作为编码时的**一项持续活动**。
- **你不应该需要"一周来重构"一段代码——那是一次全面重写。**
  - **如果那种级别的破坏是必要的**，那么你可能确实无法立即做到。取而代之：**确保它被排进日程（gets placed on the schedule）。确保受影响代码的使用者知道它被计划重写，以及这可能如何影响他们。**

#### How Do You Refactor?（p212-213）

重构**起源于 Smalltalk 社区**，在本书第 1 版写作时刚开始获得更广泛的受众（大概要归功于第一本关于重构的重要著作：*Refactoring: Improving the Design of Existing Code* [Fow19]，如今已是第 2 版）。

> **在其核心，重构就是重新设计（redesign）。** 你或团队里其他人设计过的任何东西，都可以**根据新的事实、更深的理解、变化的需求等等被重新设计**。但**如果你 proceed 去肆意撕掉大量代码，你可能发现自己比开始时处境更糟。**

**Martin Fowler 的三条简单建议**（关于如何重构而不造成更多伤害）：

| # | Fowler 的建议 | 解读 |
|---|---|---|
| 1 | **Don't try to refactor and add functionality at the same time.** | **不要试图同时重构和加功能。** ——这是定义里"外部行为不改变"的操作化 |
| 2 | **Make sure you have good tests before you begin refactoring. Run the tests as often as possible.** | **开始重构前确保你有良好的测试。尽可能频繁地运行测试。** 这样你会**很快知道你的改动是否弄坏了什么** |
| 3 | **Take short, deliberate steps: move a field from one class to another, split a method, rename a variable.** | **采取短小、审慎的步骤**：把一个字段从一个类移到另一个、拆分一个方法、重命名一个变量。**重构常常涉及做出许多局部改动，这些改动累积成一个更大范围的改动。如果你保持步骤小，并且每步之后测试，你将避免长时间的调试。** |

> [!info] 原书交叉引用：第 3 条是通用好建议
> 原书脚注：**"This is excellent advice in general (see Topic 27, Don't Outrun Your Headlights, on page 125)."** ——小步 + 每步反馈，与"不要跑出车灯照不到的地方"是同一原则。

#### Automatic Refactoring（p213）

> [!note] 20 周年版的"预言应验"标注
> 第 1 版里我们写道：**"这项技术还未出现在 Smalltalk 世界之外，但这很可能改变……"**
> **而它确实改变了**——**自动重构在许多 IDE 中、并且面向大多数主流语言都已可用。**
>
> 这些 IDE 可以：**重命名变量和方法、把一个长例程拆成更小的几个、自动传播所需的改动、拖放来辅助你搬移代码**，等等。

**关于测试**：我们将在 Topic 41 Test to Code（p214）讨论这个层面的测试，在 *Ruthless and Continuous Testing*（p275）讨论更大规模的测试——**但 Fowler 的"维护良好的回归测试"这一点是安全重构的关键。**

> [!tip] 一个实用技巧：故意让构建失败
> **如果你不得不超出重构的范围，最终要改变外部行为或接口，那么"故意让构建失败（deliberately break the build）"会有帮助**：这段代码的**老客户应该无法编译通过**。这样你就知道**什么需要更新**。

**收尾**（p213）：下次你看到一段代码不太对劲时，**修好它**。管理疼痛：**如果现在痛，但以后会更痛，那你不妨现在就把这事了结了。** 记住 Topic 3 Software Entropy（p6）的教训：**不要与破窗共存（don't live with broken windows）。**

#### Related Sections Include（p213）

Topic 3 Software Entropy（p6）· Topic 9 DRY（p30）· Topic 12 Tracer Bullets（p50）· Topic 27 Don't Outrun Your Headlights（p125）· Topic 44 Naming Things（p238）· Topic 48 The Essence of Agility（p259）

---

### Topic 41：Test to Code（p214）

> [!note] 20 周年版对第 1 版的回顾（p214）
> 本书第 1 版写于更原始的时代，**那时大多数开发者不写测试**——何必呢，他们想，反正世界要在 2000 年终结了。
> 在那本书里，我们有一节讲**如何构建易于测试的代码**。**那是一个狡猾的办法，用来劝服开发者真的去写测试。**
>
> **现在是更开明的时代了。如果还有任何开发者不写测试，他们至少知道自己应该写。**
> **但仍然存在一个问题。当我们问开发者为什么写测试时，他们看我们，好像我们刚问他们是不是还在用打孔卡编程，然后他们说"为了确保代码能工作"，末尾还有一句没说出口的"你这笨蛋"。而我们认为这是错的。**

#### Tip 66：Testing Is Not About Finding Bugs（p214）

> **Tip 66：Testing Is Not About Finding Bugs**

> **我们相信，测试的主要收益发生在你思考和编写测试的时候，而不是你运行它们的时候。**

#### Thinking About Tests（p214-215）—— 原书的逐步推演

场景：周一早上，你开始写新代码。你得写个东西去查询数据库，返回在你"世界最搞笑洗碗视频"站点上**每周看超过 10 个视频**的人的列表。

**第 0 步**：你打开编辑器，开始写执行查询的函数：

```elixir
def return_avid_viewers do
  # ... hmmm ...
end
```

**Stop! 你怎么知道你接下来要做的是件好事？** 答案是：**你不可能知道。没人能知道。但思考测试能让它更可能。**

**推演进化的三步（核心考点）**：

| 步骤 | 代码 | 思考测试带来的发现 |
|---|---|---|
| **①** | `def return_avid_viewers do ... end` | —— |
| **②** | `def return_avid_users(db) do` | **你要用测试数据 → 你希望在一个你能控制的数据库里工作。** 有些框架能替你处理（对测试数据库跑测试），但在我们的情形里，这意味着**我们应该把数据库实例传进函数，而不是用某个全局的**——因为这允许我们在测试时替换它。**→ 降低了耦合** |
| **③** | `def return_avid_users(db, qualifying_field_name) do` | 需求说"每周看超过 10 个视频的人"。我们查数据库 schema，在 who-watched-what 表里找到两个可能的字段：**`opened_video` 和 `completed_video`**。要写测试数据，我们得知道用哪个字段。**但我们不知道需求是什么意思，而我们的业务联系人不在。** 于是我们**作弊一下，把字段名作为参数传进去**（这让我们能测试现有的东西，并且以后可能改它）。**→ 增加了灵活性** |

> [!note] 结论：一行代码没写，就改了两次 API
> **我们先从思考测试开始，一行代码都还没写，就已经有了两个发现，并用它们改变了方法的 API。**

#### Tests Drive Coding（p215）

在上面的例子里，**思考测试使我们**：
- **减少耦合**（通过传入一个数据库连接而不是使用全局的）；
- **增加灵活性**（通过把我们要测试的字段名变成参数）。

**思考为方法写测试，使我们从外部看待它，就仿佛我们是代码的客户（client），而不是它的作者。**

#### Tip 67：A Test Is the First User of Your Code（p215）

> **Tip 67：A Test Is the First User of Your Code**

**我们认为这可能是测试提供的最大收益：测试是指导你编码的重要反馈。**

两条推理链：

1. **一个与其他代码紧耦合的函数或方法是难以测试的**，因为**你甚至得先把那一整套环境搭起来才能运行你的方法**。所以**让你的东西可测试，同时也降低了它的耦合**。
2. **在你能测试某物之前，你必须理解它。** 这听起来很傻，但现实中我们所有人都曾基于对"要做什么"的**模糊理解**就投入到一段代码里。我们向自己保证**会随着推进搞明白**。哦，还有**我们以后再加所有支持边界条件的代码**。哦，还有错误处理。**结果代码比它该有的长度长 5 倍，因为它塞满了条件逻辑和特殊情况。**
   - **但把测试的灯光照到那段代码上，事情就变得清晰了。**
   - **如果你在开始编码前就思考边界条件以及如何测试，你很可能会发现那些能简化该函数的逻辑模式。**
   - **如果你思考需要测试的错误条件，你就会据此组织你的函数。**

#### Test-Driven Development（p216）

有一派编程观点说：既然"提前思考测试"有这么多好处，**为什么不干脆也提前把它们写出来？** 他们实践的东西叫做 **test-driven development（TDD）**，你也看到它被称为 **test-first development**。

> [!note] 原书脚注：test-first 与 TDD 的历史关系
> 有些人争辩说 test-first 和 test-driven development 是两个不同的东西，说两者的意图不同。然而，**历史上，test-first（来自 eXtreme Programming）与人们现在所称的 TDD 是同一回事。**

**TDD 的基本循环**（原书 5 步，请逐条记住）：

1. **决定一个你想添加的小功能点。**
2. **写一个测试，该功能实现后它会通过。**
3. **运行所有测试。验证唯一的失败就是你刚写的那个。**
4. **写最少量的代码让测试通过，并验证测试现在干净地跑通。**
5. **重构你的代码**：看看有没有办法改进你刚写的东西（测试或函数）。**确保完成时测试仍然通过。**

> **这个循环应该非常短：几分钟的量级**，这样你就在不断地写测试、然后让它们通过。

**作者看到的 TDD 的收益**：对**刚开始接触测试的人**，TDD 有一大好处。**如果你遵循 TDD 工作流，你就保证了你的代码总有测试。而那意味着你会一直在思考你的测试。**

> [!warning] 易错点：成为 TDD 的奴隶（原书列出 3 种症状）
> 然而，我们也见过**人们变成 TDD 的奴隶**。这表现为以下几种方式：
> 1. **他们花大量时间确保自己总是有 100% 测试覆盖率。**
> 2. **他们有大量冗余的测试。** 例如，**许多 TDD 信徒在第一次写一个类之前，会先写一个仅仅引用该类名字的失败测试**。它失败，然后他们写一个空类定义，它通过了。**但你现在就有了一个什么也不做的测试**；你写的下一个测试也会引用这个类，因此它使第一个变得不必要。**如果以后类名改了，就有更多东西要改。而这还只是个微不足道的例子。**
> 3. **他们的设计倾向于从底层开始、一路向上。**（见 p218 的 *Bottom-Up vs. Top-Down vs. The Way You Should Do It*）
>
> **尽管去实践 TDD。但如果你实践了，别忘了时不时停下来看看大局。很容易被绿色的"tests passed"信息诱惑，写下一大堆实际上并没有让你更接近解决方案的代码。**

#### TDD: You Need to Know Where You're Going（p217）

> 那个老笑话问：**"你怎么吃掉一头大象？"** 包袱是：**"一口一口地吃。"** 这个想法常被吹捧为 TDD 的好处之一。**当你无法理解整个问题时，小步走，一次一个测试。**
> **然而，这种做法可能误导你**，鼓励你**专注于并无休止地打磨那些容易的问题，同时忽略你编码的真正原因**。

**Ron Jeffries 的 Sudoku 案例（2006）**：

- **2006 年，敏捷运动的领军人物 Ron Jeffries 开始了一系列博客文章，记录他用测试驱动的方式编写一个 Sudoku 求解器。**
- **五篇文章之后，他精炼了底层棋盘表示，重构了若干次，直到他对对象模型满意。但然后他放弃了这个项目。**
- **按顺序读这些博客文章很有意思，可以看着一个聪明的人如何被细枝末节带偏，并被"测试通过"的光环所强化。**
- （原书脚注给出链接 https://ronjeffries.com/categories/sudoku ，并"非常感谢 Ron 允许我们使用这个故事"。）

#### Bottom-Up vs. Top-Down vs. The Way You Should Do It（p218）

> [!note] 核心考点：两种经典设计学派，以及为什么都不成立
> 在计算年轻而无忧无虑的年代，有两派设计：**top-down（自顶向下）** 和 **bottom-up（自底向上）**。
>
> **自顶向下派**：你应该从你试图解决的**总体问题**开始，把它**分解成少数几块**。然后把每一块再分解成更小的块，如此下去，直到得到小到可以用代码表达的块。
>
> **自底向上派**：他们像**盖房子**那样构建代码。**从底部开始，产出一层代码，给他们一些更接近其试图解决的问题的抽象。然后再加一层，带有更高层的抽象。他们一直继续，直到最后一层是解决问题的那个抽象。"Make it so…"（就这么办……）**
>
> **两派实际上都不管用，因为两者都忽略了软件开发最重要的方面之一：我们开始时并不知道自己在做什么。**
> - **自顶向下派假定他们能预先表达整个需求**：他们不能。
> - **自底向上派假定他们能构建一列抽象，最终把他们带到一个单一的顶层解决方案**——**但当他们不知道自己要去哪里时，他们怎么能决定各层的功能呢？**

#### Tip 68：Build End-to-End, Not Top-Down or Bottom Up（p218）

> **Tip 68：Build End-to-End, Not Top-Down or Bottom Up**

**我们强烈相信，构建软件的唯一方式是增量式的。构建端到端的小块功能，边做边学习这个问题。把这个学习应用到你继续丰满代码的过程中，每一步都让客户参与，并让他们引导这个过程。**

**对照案例：Peter Norvig 的 Sudoku 解法**（http://norvig.com/sudoku.html）

- Norvig 的做法**在气质上完全不同**：**不是由测试驱动**，他**从对这类问题传统上如何解决（使用约束传播 constraint propagation）的基本理解出发**，然后**专注于精炼他的算法**。
- **他用十几行代码处理棋盘表示，这些代码直接从他对记号的讨论中流出。**

> **测试确实能帮助驱动开发。但就像每一次驾驶一样，除非你心里有个目的地，否则你可能只是在绕圈子。**

#### Back to the Code（p219）—— 软件 IC 与内建自测试

**基于组件的开发（component-based development）长期以来是软件开发的一个高远目标。**（原书脚注：我们至少从 1986 年就在尝试，当时 Cox 和 Novobilski 在他们的 Objective-C 著作 *Object-Oriented Programming: An Evolutionary Approach* [CN91] 中创造了 **"software IC"** 这个术语。）

- 想法是：**通用软件组件应该像常见的集成电路（IC）那样容易获得和组合。**
- **但这只有在你使用的组件是已知可靠的，并且你有共同的电压、互连标准、时序等等时才成立。**

> [!note] 硬件的启示：为测试而设计
> **芯片被设计成可测试的**——不仅在工厂里，不仅在安装时，**还在部署后的现场（in the field）**。
> 更复杂的芯片和系统可能有完整的 **BIST（Built-In Self Test，内建自测试）** 功能，在内部运行一些基础级诊断；或者一个 **TAM（Test Access Mechanism，测试访问机制）**，提供一个测试线束，允许外部环境**提供激励并从芯片收集响应**。
>
> **我们在软件里可以做同样的事。像我们的硬件同事一样，我们需要从一开始就构建可测试性（build testability into the software），并在试图把它们接线到一起之前，彻底测试每一块。**

#### Unit Testing（p219）

- **硬件的芯片级测试大致相当于软件中的单元测试**——在**隔离状态**下对每个模块进行的测试，以验证其行为。
- **一旦我们在受控的（甚至是人为设计的）条件下彻底测试了它，我们就能更好地感觉一个模块在广阔世界里会如何反应。**
- **一个软件单元测试是执行一个模块的代码。** 典型地，单元测试会**建立某种人工环境**，然后**调用被测模块中的例程**。它接着**检查返回的结果**——要么对照**已知值**，要么对照**同一测试以前运行的结果（回归测试）**。
- 之后，当我们把"软件 IC"装配成完整系统时，我们会**有信心各个部件按预期工作**，然后我们可以用**同样的单元测试设施来测试整个系统**（见 *Ruthless and Continuous Testing*, p275）。
- 但在走到那一步之前，我们需要决定**在单元层面测试什么**。**历史上，程序员扔几个随机的数据位给代码，看看 print 语句，就称之为测试过了。我们可以做得更好。**

#### Testing Against Contract（p220）

> **我们喜欢把单元测试想成"针对契约的测试"（见 **契约式设计** Topic 23, p104）。**
> **我们想写的测试用例，要确保给定的单元遵守它的契约。这将告诉我们两件事：代码是否满足契约，以及契约是否意味着我们所认为的意思。**
> **我们想测试该模块在一系列广泛的测试用例和边界条件下，交付它所承诺的功能。**

**平方根例程的例子**（原书原样）：

契约：
```
pre-conditions:
  argument >= 0;
post-conditions:
  ((result * result) - argument).abs <= epsilon*argument;
```

这告诉我们该测什么：

| # | 要测的 |
|---|---|
| 1 | **传入一个负数参数，确保它被拒绝。** |
| 2 | **传入参数 0，确保它被接受**（这是**边界值**）。 |
| 3 | **传入 0 与最大可表达参数之间的值**，验证**结果的平方与原参数之差**小于**该参数的某个小比例（epsilon）**。 |

测试脚本（原书原样）：

```ruby
assertWithinEpsilon(my_sqrt(0), 0)
assertWithinEpsilon(my_sqrt(2.0),   1.4142135624)
assertWithinEpsilon(my_sqrt(64.0),  8.0)
assertWithinEpsilon(my_sqrt(1.0e7), 3162.2776602)
assertRaisesException fn =>  my_sqrt(-4.0) end
```

**组合模块的测试顺序**：假设我们有一个模块 A，它使用一个 `DataFeed` 和一个 `LinearRegression`。按顺序，我们会测试：

1. **`DataFeed` 的契约，完整地**
2. **`LinearRegression` 的契约，完整地**
3. **`A` 的契约**，它**依赖**其他契约但**不直接暴露**它们

> [!note] 这种风格的价值：把调试范围一下子缩小
> **这种技术要求你先测试一个模块的子组件。一旦子组件被验证过了，那么模块本身就可以被测试。**
> **如果 `DataFeed` 和 `LinearRegression` 的测试通过了，但 `A` 的测试失败了，我们可以相当确定问题出在 A，或者在 A 对那些子组件之一的使用方式上。**
> **这个技术是减少调试工作量的好办法：我们可以迅速把注意力集中在模块 A 内部可能的问题源上，而不浪费时间重新检查它的子组件。**
>
> **我们为什么要费这个事？最重要的是，我们想避免制造一个"定时炸弹（time bomb）"**——某个东西悄悄待在那儿，然后在项目后期一个尴尬的时刻爆炸。**通过强调针对契约的测试，我们可以尽量避免那些下游灾难。**

#### Tip 69：Design to Test（p221）

> **Tip 69：Design to Test**

#### Ad Hoc Testing（p221）

**不要和"odd hack"混淆，ad-hoc 测试是指我们手动地去戳我们的代码。** 这可能简单到只是一个 `console.log()`，或者在 debugger、IDE 环境或 REPL 里交互式输入的一段代码。

> **在调试会话结束时，你需要把这个 ad hoc 测试形式化。如果代码坏过一次，它很可能再坏一次。不要把你创建的那个测试扔掉；把它加到既有的单元测试武器库里。**

#### Build a Test Window（p221-222）

即使是最好的测试集也不太可能找到所有 bug；**生产环境那种潮湿温暖的条件，似乎总能把它们从木头缝里引出来。**

这意味着你经常需要在软件**部署之后**测试它——**真实世界的数据流过它的血管**。与电路板或芯片不同，**我们在软件里没有测试引脚**，但我们可以提供**各种进入模块内部状态的视图，而不用 debugger**（在生产应用里 debugger 可能不方便或不可能用）。

原书给出 4 种机制：

| 机制 | 说明与注意点 |
|---|---|
| **① 日志文件（trace messages）** | **日志消息应当采用规则的、一致的格式**；你可能想**自动解析它们**，以推断处理时间或程序走过的逻辑路径。**格式糟糕或不一致的诊断信息不过是"spew（喷涌）"**——难读且不实用 |
| **② "hot-key" 序列 / magic URL** | 当这个特定组合键被按下，或该 URL 被访问，**弹出一个诊断控制窗口**，带状态消息等。**这不是你通常会向最终用户展示的东西**，但对 help desk 可能非常方便 |
| **③ feature switch** | 更一般地，你可以用一个 **feature switch** 为**某个特定用户或某类用户**启用额外诊断 |
| **④（原则）** | 不同于电路板/芯片，我们靠**内建视图**而非物理测试点来观察内部状态 |

> [!warning] 与安全的关系（原书明确交叉引用）
> 原书在 Topic 43（p234 脚注）提醒：**"Make sure any 'test window'（在 p221 讨论的）and runtime exception reporting is protected from spying eyes."** ——**测试窗口本身是攻击面**。见本章 Topic 43 Stay Safe Out There。

#### A Culture of Testing（p222）

**你写的所有软件都会被测试——如果不是被你和你的团队，那就是被最终用户**——所以你不妨计划把它测透。**一点点先见之明，对降低维护成本和 help desk 电话大有帮助。**

**你真正只有几个选择**：

| 选择 | 评价 |
|---|---|
| **Test First** | 包括 Test-Driven Design，**在大多数情形下大概是你最好的选择**，因为它**确保测试发生** |
| **Test During** | 有时 Test First 不那么方便或有用，所以**边写边测是个不错的退路**：写些代码、摆弄它、为它写测试，然后进入下一段 |
| **Test Never** | 最糟的选择常被称为 **"Test Later"**，但你骗谁呢？**"Test Later" 实际上就是 "Test Never"** |

> [!note] 核心论断（呼应 **破窗效应**）
> **测试文化意味着所有测试始终通过。忽略一堆"总是失败"的测试，会让你更容易忽略所有测试，恶性循环就此开始**（见 Topic 3 Software Entropy, p6）。

#### A Confession（Dave 的自白，p223）

> [!note] 20 周年版新增的"反直觉"边栏
> **我（Dave）曾对人说我已经不写测试了。部分是为了动摇那些把测试变成宗教的人的信仰。部分是因为这（在某种程度上）是真的。**
>
> - **我编码 45 年了，写自动化测试超过 30 年。思考测试已经内建进我处理编码的方式。它让我感到舒适。而我的性格坚持：当某件事开始让我感到舒适时，我应该转向别的东西。**
> - **在这个例子里，我决定停写测试几个月，看看它对我的代码有什么影响。令我惊讶的是，答案是"不大"。于是我花时间研究为什么。**
> - **我相信答案是：（对我来说）测试的大部分收益来自"思考测试及其对代码的影响"。而做了这么久之后，我能在不实际写测试的情况下做那份思考。我的代码仍然是可测试的；它只是没被测试。**
> - **但这忽略了"测试也是与其他开发者沟通的一种方式"这一事实，所以我现在确实会为与他人共享的代码、或依赖外部依赖之特性的代码写测试。**
> - **Andy 说我不该收录这个边栏。他担心它会诱惑缺乏经验的开发者不去测试。这是我们的折中：**
>   **你该写测试吗？该。但在你做了 30 年之后，欢迎做点实验，看看收益对你落在哪里。**

**测试代码本身的质量要求**（p223）：**像对待任何生产代码一样对待测试代码。保持它解耦、干净、健壮。** **不要依赖不可靠的东西**（见 Topic 38 Programming by Coincidence, p197），比如：

- **GUI 系统里 widget 的绝对位置**；
- **服务器日志里的精确时间戳**；
- **错误消息的精确措辞**。

**测试这类东西会产生脆弱的测试（fragile tests）。**

#### Tip 70：Test Your Software, or Your Users Will（p223）

> **Tip 70：Test Your Software, or Your Users Will**

**别搞错了，测试是编程的一部分。它不是留给其他部门或其他员工的事。**
**测试、设计、编码——这都是编程。**

#### Related Sections Include（p223）

Topic 27 Don't Outrun Your Headlights（p125）· Topic 51 Pragmatic Starter Kit（p273）

---

### Topic 42：Property-Based Testing（p224）

**题记**（俄罗斯谚语）：**Доверяй, но проверяй —— Trust, but verify（信任，但要验证）**

> [!note] 问题陈述：单元测试的盲点
> 我们建议为你的函数写单元测试。你通过**基于你对被测之物的知识，思考那些可能是问题的典型事物**来做到这一点。
> **但那段话里潜藏着一个小而可能重要的问题。如果你既写原始代码又写测试，有没有可能一个错误的假设在两者中都被表达了？** 代码通过了测试，因为**基于你的理解它做了它该做的事**。
>
> **绕过这个问题的一个办法是让不同的人写测试和测试下的代码，但我们不喜欢这样**：正如我们在 Topic 41 Test to Code（p214）所说，**思考测试的最大收益之一，就是它对你写的代码产生的影响。当测试工作与编码被拆开时，你就失去了这一点。**
>
> **相反，我们偏爱另一种方案：让计算机——它不共享你的先入之见——替你做一些测试。**

#### Contracts, Invariants, and Properties（p224）

- 在 **契约式设计**（Topic 23, p104）里，我们谈过代码有它要满足的**契约**：**你在喂给它输入时满足条件，它会对它产生的输出做出某些保证。**
- 也有**代码不变式（invariants）**：当某块状态被传过一个函数时，保持为真的那些事情。**例如，如果你对一个列表排序，结果的元素个数与原来相同——长度是不变的（invariant）。**
- **一旦我们搞清了契约和不变式（我们打算把它们合在一起称为 properties），我们就可以用它们来自动化我们的测试。我们最终做的就叫做 property-based testing（基于属性的测试）。**

#### Tip 71：Use Property-Based Tests to Validate Your Assumptions（p224）

> **Tip 71：Use Property-Based Tests to Validate Your Assumptions**

**排序列表的例子**（原书完整源码，Python + Hypothesis + pytest）：

```python
from hypothesis import given
import hypothesis.strategies as some

@given(some.lists(some.integers()))
def test_list_size_is_invariant_across_sorting(a_list):
    original_length = len(a_list)
    a_list.sort()
    assert len(a_list) == original_length

@given(some.lists(some.text()))
def test_sorted_result_is_ordered(a_list):
    a_list.sort()
    for i in range(len(a_list) - 1):
        assert a_list[i] <= a_list[i + 1]
```

运行结果：

```bash
$ pytest
sort.py
======================= test session starts ========================
...
plugins: hypothesis-4.14.0
sort.py ..                                                    [100%]
===================== 2 passed in 0.95 seconds =====================
```

> [!note] 关键：幕后发生了什么
> **这里没什么戏剧性。但在幕后，Hypothesis 把我们的两个测试各运行了 100 次，每次传入一个不同的列表。列表长度各异，内容不同。**
> **就好像我们烹制了 200 个单独的测试，用了 200 个随机列表。**

#### Test Data Generation（p225）

像大多数 property-based 测试库一样，**Hypothesis 给你一种微型语言来描述它应该生成的数据**。该语言围绕对 `hypothesis.strategies` 模块中函数的调用构建，我们把它别名成 `some`，**只是因为读起来更顺**。

| 写法 | 含义 |
|---|---|
| `@given(some.integers())` | 测试函数会被运行多次，**每次传入一个不同的整数** |
| `@given(some.integers(min_value=5, max_value=10).map(lambda x: x * 2))` | **得到 10 到 20 之间的偶数** |
| `@given(some.lists(some.integers(min_value=1), max_size=100))` | **最多 100 个元素长的自然数列表**（可组合类型） |

（原书说明：这不是任何特定框架的教程，所以跳过一堆很酷的细节，直接看一个真实世界的例子。）

#### Finding Bad Assumptions（p226-228）—— Warehouse 案例（核心案例，务必完整复习）

**被测试的代码**（原书 `proptest/stock.py`）：

```python
class Warehouse:
    def __init__(self, stock):
        self.stock = stock
    def in_stock(self, item_name):
        return (item_name in self.stock) and (self.stock[item_name] > 0)
    def take_from_stock(self, item_name, quantity):
        if quantity <= self.stock[item_name]:
            self.stock[item_name] -= quantity
        else:
            raise Exception("Oversold {}".format(item_name))
    def stock_count(self, item_name):
        return self.stock[item_name]
```

**基础单元测试，通过**：

```python
def test_warehouse():
    wh = Warehouse({"shoes": 10, "hats": 2, "umbrellas": 0})
    assert wh.in_stock("shoes")
    assert wh.in_stock("hats")
    assert not wh.in_stock("umbrellas")
    wh.take_from_stock("shoes", 2)
    assert wh.in_stock("shoes")
    wh.take_from_stock("hats", 2)
    assert not wh.in_stock("hats")
```

**订单处理函数 + 三个通过的测试**：

```python
def order(warehouse, item, quantity):
    if warehouse.in_stock(item):
        warehouse.take_from_stock(item, quantity)
        return ( "ok", item, quantity )
    else:
        return ( "not available", item, quantity )

def test_order_in_stock():
    wh = Warehouse({"shoes": 10, "hats": 2, "umbrellas": 0})
    status, item, quantity = order(wh, "hats", 1)
    assert status   == "ok"
    assert item     == "hats"
    assert quantity == 1
    assert wh.stock_count("hats") == 1

def test_order_not_in_stock():
    wh = Warehouse({"shoes": 10, "hats": 2, "umbrellas": 0})
    status, item, quantity = order(wh, "umbrellas", 1)
    assert status   == "not available"
    assert item     == "umbrellas"
    assert quantity == 1
    assert wh.stock_count("umbrellas") == 0

def test_order_unknown_item():
    wh = Warehouse({"shoes": 10, "hats": 2, "umbrellas": 0})
    status, item, quantity = order(wh, "bagel", 1)
    assert status   == "not available"
    assert item     == "bagel"
    assert quantity == 1
```

**表面上看一切都好。但在发货前，我们加一些 property 测试。**

**不变式**：库存不可能在我们的交易中凭空出现或消失。**这意味着：如果我们从仓库取走一些物品，我们取走的数量 + 当前在仓库里的数量，应该等于原先在仓库里的数量。**

```python
@given(item     = some.sampled_from(["shoes", "hats"]),
       quantity = some.integers(min_value=1, max_value=4))
def test_stock_level_plus_quantity_equals_original_stock_level(item, quantity):
    wh = Warehouse({"shoes": 10, "hats": 2, "umbrellas": 0})
    initial_stock_level = wh.stock_count(item)
    (status, item, quantity) = order(wh, item, quantity)
    if status == "ok":
        assert wh.stock_count(item) + quantity == initial_stock_level
```

**运行它 —— 炸了**（原书完整输出）：

```bash
$ pytest stock.py
. . .
stock.py:72:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
stock.py:76: in test_stock_level_plus_quantity_equals_original_stock_level
    (status, item, quantity) = order(wh, item, quantity)
stock.py:40: in order
    warehouse.take_from_stock(item, quantity)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
self = <stock.Warehouse object at 0x10cf97cf8>, item_name = 'hats'
quantity = 3
    def take_from_stock(self, item_name, quantity):
      if quantity <= self.stock[item_name]:
        self.stock[item_name] -= quantity
      else:
>
        raise Exception("Oversold {}".format(item_name))
E       Exception: Oversold hats
stock.py:16: Exception
---------------------------- Hypothesis ----------------------------
Falsifying example:
 test_stock_level_plus_quantity_equals_original_stock_level(
       item='hats', quantity=3)
```

> [!note] 核心洞察（复习重点）
> **它在 `warehouse.take_from_stock` 里炸了：我们试图从仓库里拿走三顶帽子，但仓库里只有两顶。**
> **我们的属性测试发现了一个错误的假设：我们的 `in_stock` 函数只检查"至少有一件给定物品在库"。而我们需要的是"确保我们有足够库存来履行这个订单"。**

**修复**（原书 `proptest/stock1.py`）：

```python
def in_stock(self, item_name, quantity):
    return (item_name in self.stock) and (self.stock[item_name] >= quantity)

def order(warehouse, item, quantity):
    if warehouse.in_stock(item, quantity):
        warehouse.take_from_stock(item, quantity)
        return ( "ok", item, quantity )
    else:
        return ( "not available", item, quantity )
```

**现在我们的属性测试通过了。**

#### Property-Based Tests Often Surprise You（p229）

> [!note] 核心考点：PBT 的力量与挫败
> **在前面的例子里，我们用一个属性测试来检查库存水平是否被正确调整。测试发现了一个 bug，但它与库存调整无关。相反，它在我们的 `in_stock` 函数里发现了一个 bug。**
>
> **这既是属性测试的力量，也是它的挫败之处。**
> - **它的力量在于**：你**建立一些生成输入的规则，建立一些验证输出的断言，然后就随它去**。你永远不太清楚会发生什么。测试可能通过；某个断言可能失败；或者代码可能**因为无法处理给它的输入而彻底失败**。
> - **挫败在于**：**要定位到底哪里失败了可能很棘手。**

> [!tip] 原书给出的处理流程（可直接照做）
> **我们的建议是：当一个属性测试失败时，找出它当时传给测试函数的参数，然后用那些值创建一个单独的、常规的单元测试。这个单元测试为你做两件事：**
> 1. **首先，它让你专注于问题，而不受属性测试框架对你的代码发起的所有额外调用的干扰。**
> 2. **其次，那个单元测试充当回归测试。因为属性测试生成的是随机值，传给你的测试，所以不能保证下次运行测试时会用到同样的值。有一个强制使用这些值的单元测试，就能确保这个 bug 不会溜过去。**
>
> （Hypothesis 的 `Falsifying example:` 输出正是为此设计的——它直接给出可复现的最小输入。）

#### Property-Based Tests Also Help Your Design（p229）

- 当我们谈单元测试时，我们说它的一大好处是**它让你思考你的代码：单元测试是你 API 的第一个客户**。
- **属性测试同样如此，但方式略有不同。它们让你从不变式和契约的角度思考你的代码；你思考什么必须不变，什么必须为真。**
- **这种额外的洞察对你的代码有神奇的效果：消除边界情况，并凸显出那些让数据处于不一致状态的函数。**

> **我们相信属性测试是对单元测试的补充：它们处理不同的关注点，各自带来自己的收益。如果你目前没在用它们，试一试。**

#### Related Sections Include（p230）

Topic 23 Design by Contract（p104）· Topic 25 Assertive Programming（p115）· Topic 45 The Requirements Pit（p244）

#### Exercises（p230）

**Exercise 31**（答案 p305）：**回头看仓库的例子。还有别的属性你可以测试吗？**

> 思路（这些都能从上面的不变式推出来）：
> 1. **订单成功后，库存量 `>= 0`**（不能变负）——这是比"数量守恒"更直接的一条。
> 2. **订单失败（"not available"）时，库存量不变**（no side effect on failure）。
> 3. **`order` 返回的 `quantity` 必须等于传入的 `quantity`**（幂等/不篡改）。
> 4. **重复下单直到"not available"，总取走量 = 初始库存**（边界耗尽）。
> 5. **下单不产生新物品种类**：`set(stock.keys())` 是不变式。
> 6. **`stock_count` 对未知物品的行为**应当有明确定义（本例 `self.stock[item_name]` 会抛 `KeyError`——这本身就是个待修的设计问题，呼应 **死程序不说谎**）。

**Exercise 32**（答案 p305）：**你的公司运输机械。每台机器装在一个板条箱里，每个箱子是矩形的。箱子大小各异。你的工作是写代码，把尽可能多的箱子装进卡车的一层里。你的代码输出一个所有箱子的列表。对每个箱子，列表给出卡车里的位置，以及宽和高。输出的哪些属性可以被测试？**

> 思路（这是"装箱问题"，Exercise 28 提到的 combinatoric 类难题，所以只能测**必要不变量**而非最优性）：
> 1. **每个箱子都在卡车边界内**：`x >= 0 && x + width <= truck_width`（对 y/height 同理）。
> 2. **任意两个箱子不重叠**（两两矩形相交面积 = 0）——**这是最重要的一条不变式**。
> 3. **输出的箱子数量 = 输入的箱子数量**（若输出要求列出所有箱子）或 **⊆ 输入集合**（不凭空造箱子）。
> 4. **每个箱子的宽高与输入一致**（不允许旋转，除非显式允许；若允许旋转则需 `(w,h)` 或 `(h,w)`）。
> 5. **所有箱子在同一层**（z = 0 / 同一 layer 标识）。
> 6. **不可测的属性**：**"尽可能多"（最优性）通常不可测**——因为你没有独立的权威答案；这正是 combinatoric 难题的本质。能用 PBT 测的永远是**不变量**，不是最优性。

#### Challenges（p230）

| Challenge | 思路拆解 |
|---|---|
| **想想你当前正在做的代码。它的属性是什么：契约和不变式？你能用属性测试框架来自动验证它们吗？** | 找属性的套路：**① 长度/基数守恒；② 顺序性（排序后单调）；③ 往返（encode→decode == 原值；serialize→deserialize 等价）；④ 幂等（做两次 == 做一次）；⑤ 无副作用（失败路径不改状态）；⑥ 边界包含（结果落在允许的域内）。** 这六条几乎覆盖 80% 的日常属性。 |

---

### Topic 43：Stay Safe Out There（p231）

**题记**（Robert Frost, *Mending Wall*）：**Good fences make good neighbors.**

> [!note] 20 周年版对第 1 版的"认错"（p231，一定要记住这条）
> **在第 1 版关于代码耦合的讨论中，我们做了一个大胆而天真的陈述："我们不需要像间谍或异见者那样偏执。"**
> **我们错了。事实上，你确实需要那样偏执——每一天。**
>
> 当下每日新闻充斥着**毁灭性的数据泄露、被劫持的系统、网络欺诈**。一次被盗数亿条记录，数十亿美元计的损失与补救——**而这些数字每年都在快速增长**。**在绝大多数情况下，不是因为攻击者非常高明，甚至谈不上胜任。是因为开发者粗心大意（careless）。**

#### The Other 90%（p231）

编码时，你可能会经历若干轮"它能工作了！"和"为什么这不行？"，偶尔还有"那不可能发生……"。爬过这个上坡路上的几个山丘和颠簸之后，**很容易对自己说"呼，全都能工作了！"** 然后宣称代码完成。**当然，它还没完成。你完成了 90%，但现在你有另外的 90% 要考虑。**

- **接下来你必须做的是分析代码可能出错的方式，并把它们加进你的测试套件。** 你会考虑诸如**传入坏参数、资源泄漏或不可用**之类的事情。
- **在过去的好日子里，对内部错误的这种评估可能就够了。但今天这仅仅是开始**，因为除了**来自内部原因的错误**，你还需要考虑**一个外部行为者可能如何蓄意搞坏这个系统**。
- 也许你要抗议：**"哦，没人会在意这段代码，它不重要，甚至没人知道这台服务器……"** **这是个很大的世界，而且大部分都连着网。** 无论是**地球另一端一个无聊的小孩、国家支持的恐怖主义、犯罪团伙、企业间谍活动，还是一个复仇心重的前任**——**他们在外面，并且瞄准了你。**
- **一个未打补丁、过时的系统在开放网络上的存活时间，是以分钟计的——甚至更短。**
- **Security through obscurity just doesn't work.（靠隐蔽来保障安全，根本不管用。）**

#### Security Basic Principles（p232）

Pragmatic Programmers 有**健康的偏执**。我们知道自己有过错和局限，也知道外部攻击者会抓住我们留下的任何缺口来攻陷我们的系统。你特定的开发和部署环境会有各自以安全为中心的需求，但**有少数几条基本原则你应该始终牢记**：

1. **Minimize Attack Surface Area**（最小化攻击面）
2. **Principle of Least Privilege**（最小权限原则）
3. **Secure Defaults**（安全默认值）
4. **Encrypt Sensitive Data**（加密敏感数据）
5. **Maintain Security Updates**（维护安全更新）

#### ① Minimize Attack Surface Area（p232）

**一个系统的攻击面面积，是攻击者可以输入数据、提取数据或调用服务执行的所有访问点的总和。**

| 攻击向量 | 原书说明 |
|---|---|
| **Code complexity leads to attack vectors** | **代码复杂性使攻击面更大，带来更多意外副作用的机会。把复杂代码想成让表面更多孔、更易感染。** 再一次，**简单、更小的代码更好。更少的代码意味着更少的 bug、更少的出现致命安全漏洞的机会。更简单、更紧凑、更不复杂的代码更容易推理，更容易发现潜在弱点** |
| **Input data is an attack vector** | **永远不要信任来自外部实体的数据，在把它传给数据库、视图渲染或其他处理之前，始终先做净化（sanitize）。** 有些语言能帮忙：在 Ruby 里，**持有外部输入的变量是 tainted（被污染的）**，这限制了能对它们执行的操作 |
| **Unauthenticated services are an attack vector** | **就其本质而言，世界上任何地方的任何用户都可以调用未认证的服务**，所以**除非你有别的处理或限制，你至少立即创造了一个拒绝服务攻击的机会**。**最近不少高度公开的数据泄露，就是开发者不小心把数据放进了云端未认证的、公开可读的数据存储里** |
| **Authenticated services are an attack vector** | **把授权用户的数量保持在绝对最小。剔除未使用的、旧的或过时的用户和服务。** 许多联网设备被发现含有**简单的默认密码**或**未使用、未受保护的管理员账户**。**如果一个带有部署凭据的账户被攻陷，你的整个产品就被攻陷了** |
| **Output data is an attack vector** | 有个（可能是虚构的）故事，讲一个系统尽职地报告错误消息 **"Password is used by another user"。** **别泄露信息。确保你报告的数据与该用户的授权级别相称。对潜在风险信息（如社保号或其他政府 ID 号）进行截断或混淆** |
| **Debugging info is an attack vector** | **没有什么比在本地 ATM 机、机场自助终端或崩溃的网页上看到完整的堆栈跟踪更"暖心"的了。** **为了让调试更容易而设计的信息，同样能让入侵更容易。** **确保任何"测试窗口"（p221 讨论的）和运行时异常报告都被保护起来，远离窥探的眼睛** |

**Ruby taint 的例子**（原书原样）：

```ruby
puts "Enter a file name to count: "
name = gets
system("wc -c #{name}")
```

一个恶意用户可以这样搞破坏：

```
Enter a file name to count:
test.dat; rm -rf /
```

然而，**把 SAFE 级别设为 1 会污染外部数据**，这意味着它不能被用在危险的上下文里：

```ruby
$SAFE = 1
puts "Enter a file name to count: "
name = gets
system("wc -c #{name}")
```

现在当我们运行它，就被当场抓住了：

```
$ ruby taint.rb
Enter a file name to count:
test.dat; rm -rf /
code/safety/taint.rb:5:in `system': Insecure operation - system (SecurityError)
  from code/safety/taint.rb:5:in `main
```

> [!info] 原书脚注（安全领域的经典梗）
> **"Remember our good friend, little Bobby Tables (https://xkcd.com/327)? While you're reminiscing have a look at https://bobby-tables.com, which lists ways of sanitizing data passed to database queries."**

#### Tip 72：Keep It Simple and Minimize Attack Surfaces（p234）

> **Tip 72：Keep It Simple and Minimize Attack Surfaces**

#### ② Principle of Least Privilege（p234）

另一个关键原则是：**用你能将就的最少量权限，用你能将就的最短时间**。换句话说，**不要自动抓取最高的权限级别**，比如 root 或 Administrator。**如果确实需要那个高级别，拿上它，做最少量的工作，然后迅速放弃你的权限**以降低风险。

> [!note] 这条原则的历史渊源
> **Every program and every privileged user of the system should operate using the least amount of privilege necessary to complete the job.**
> **—— Jerome Saltzer, Communications of the ACM, 1974.**
> （这个原则可以追溯到 1970 年代初。）

**例子**：Unix 系系统上的 `login` 程序。**它最初以 root 权限执行。但一旦它完成对正确用户的认证，它就把高权限降到该用户的权限。**

**这不只是适用于操作系统权限级别**：
- 你的应用实现了不同级别的访问吗？
- 它是一个**粗糙的工具**吗，比如只有"管理员" vs "用户"？
- **如果是，考虑更细粒度的东西**：把你的敏感资源**划分成不同的类别**，而**个别用户只拥有其中某些类别的权限**。

> **这个技术遵循的与"最小化表面积"同一类思路——从时间和权限级别两个维度缩小攻击向量的范围。在这种情况下，少即是多（less is indeed more）。**

#### ③ Secure Defaults（p234）

**你的应用的默认设置，或者你站点上用户的默认设置，应该是最安全的值。这些可能不是最用户友好或最方便的值，但让每个人自己权衡安全与便利之间的取舍，这更好。**

**例子**：密码输入的默认值可能是**把输入的密码隐藏起来，用星号替换每个字符**。如果你在一个拥挤的公共场所输入密码，或者密码被投影给一大群观众，那是个明智的默认。**但有些用户可能想看到密码被拼出来**，也许是为了无障碍访问。**如果几乎没人从他们肩后偷看，那对他们来说是个合理的选择。**

#### ④ Encrypt Sensitive Data（p235）

**不要把个人可识别信息（personally identifiable information）、财务数据、密码或其他凭据以明文形式留下**，无论是在数据库里还是其他外部文件里。**如果数据被暴露，加密提供了额外一层安全保障。**

> [!warning] "一切都进版本控制"的一个重大例外
> 在 *Version Control* 一节我们强烈建议**把项目需要的一切都放进版本控制**。嗯，**几乎所有一切**。这里有一个重大例外：
> **不要把 secrets、API keys、SSH keys、加密密码或其他凭据与你的源码一起签入版本控制。**
> **密钥和 secret 需要被单独管理，通常通过配置文件或环境变量，作为构建和部署的一部分。**

#### ⑤ Maintain Security Updates（p235）

更新计算机系统可能是个巨大的痛苦。**你需要那个安全补丁，但副作用是它弄坏了你应用的某些部分。你可能决定等等，把更新推迟到以后。那是个糟糕的主意，因为现在你的系统对一个已知的漏洞是脆弱的。**

#### Tip 73：Apply Security Patches Quickly（p235）

> **Tip 73：Apply Security Patches Quickly**

**这条 Tip 影响每一个联网设备，包括手机、汽车、家电、个人笔记本、开发者机器、构建机器、生产服务器和云镜像。一切。**
**而如果你认为这其实不重要，只要记住：历史上最大的那些数据泄露，是由那些更新落后的系统造成的。**
**别让它发生在你身上。**

#### Password Antipatterns（p236）—— 反直觉清单，务必逐条记住

> [!note] 核心考点：好安全常常与常识相悖
> 安全的一个根本问题是：**良好的安全常常与常识或常见做法背道而驰。** 例如，你也许认为**严格的密码要求**会提高你的应用或站点的安全性。**你错了。**
> **严格的密码策略实际上会降低你的安全性。**

原书列出的一批**非常糟糕的想法**，以及 NIST 的建议：

| # | 不要做的事 | NIST 的建议 |
|---|---|---|
| 1 | **不要把密码长度限制在 64 字符以下** | NIST 推荐 **256** 作为一个好的最大长度 |
| 2 | **不要截断用户选择的密码** | —— |
| 3 | **不要限制特殊字符**，如 `[]();&%$#` 或 `/` | 见本节前面关于 **Bobby Tables** 的说明。**如果你的密码里的特殊字符会危及你的系统，那你有更大的问题。** NIST 说要接受**所有可打印 ASCII 字符、空格和 Unicode** |
| 4 | **不要向未认证用户提供密码提示**，或提示特定类型的信息（例如"你第一只宠物叫什么名字？"） | —— |
| 5 | **不要在浏览器里禁用粘贴功能** | **残废浏览器和密码管理器的功能并不会让你的系统更安全，事实上它驱使用户创建更简单、更短的密码，而那些密码更容易被攻破。** 美国的 NIST 和英国的 **National Cyber Security Centre** 都特别要求验证方**必须允许粘贴功能**，就是因为这个原因 |
| 6 | **不要强加其他组成规则** | 例如，**不要强制任何特定的大小写、数字或特殊字符组合，也不要禁止重复字符**等等 |
| 7 | **不要武断地要求用户在一段时间后修改密码** | **只在有正当理由时这样做（例如发生了泄露）** |

> **你想鼓励的是长的、随机的、具有高熵（entropy）的密码。施加人为约束会限制熵，并助长糟糕的密码习惯，让你用户的账户容易被接管。**
>
> 原书脚注引用：**NIST Special Publication 800-63B: Digital Identity Guidelines: Authentication and Lifecycle Management**（https://doi.org/10.6028/NIST.SP.800-63b）

#### Common Sense vs. Crypto（p237）

重要的是要记住：**在密码学问题上，常识可能会让你失望。谈到 crypto 时，第一条也是最重要的规则是：永远不要自己动手。**

- 即使简单到密码这件事，**常见做法也是错的**（见 p236 的边栏 Password Antipatterns）。
- **一旦你进入 crypto 的世界，即使是最微小的、看起来最无关紧要的错误，也可能危及一切**：**你那个聪明的、自制的新加密算法，大概能被一个专家在几分钟内破解。你不应该自己做加密。**
- 正如我们在别处所说：**只依赖可靠的东西**——**经过充分审查、被彻底检查过、维护良好、频繁更新、最好是开源的库和框架**。

**超出简单加密任务**，请仔细审视你站点或应用的其他安全相关特性。**以认证为例**：
- 为了实现你自己的密码或生物特征认证登录，你需要理解 **hash 和 salt 如何工作**、破解者如何使用 **Rainbow tables** 之类的东西、**为什么你不该用 MD5 或 SHA1**，以及一大堆其他问题。
- **而即使你把这些全做对了，到头来你仍要负责保管这些数据并保持其安全，还要服从任何新出现的法规和法律义务。**
- **或者，你可以采取 Pragmatic 的做法，让别人去操心这件事，使用第三方认证提供者。** 这可能是一个你在内部运行的现成服务，也可能是云端的一个第三方。**认证服务常常可以从电子邮件、电话或社交媒体提供商那里获得**，这对你的应用可能合适也可能不合适。**无论如何，这些人整天都在保持他们的系统安全，而且他们比你更擅长。**

**Stay safe out there.**

#### Related Sections Include（p237）

Topic 23 Design by Contract（p104）· Topic 24 Dead Programs Tell No Lies（p112）· Topic 25 Assertive Programming（p115）· Topic 38 Programming by Coincidence（p197）· Topic 45 The Requirements Pit（p244）

> [!info] 原书脚注：什么时候你才可以自己做 crypto
> **"Unless you have a PhD in cryptography, and even then only with major peer review, extensive field trials with a bug bounty, and budget for long-term maintenance."**
> （除非你有密码学博士学位，而且即便如此，也要有重大的同行评审、带漏洞赏金的广泛现场试验、以及长期维护的预算。）

---

### Topic 44：Naming Things（p238）

**题记**（Confucius）：**The beginning of wisdom is to call things by their proper name.**（智慧的开端，是以其恰当的名字称呼事物。）

**名字里有什么？当我们编程时，答案是"一切！"**

我们为应用、子系统、模块、函数、变量创建名字——**我们不断创造新事物并赋予它们名字。而那些名字非常、非常重要，因为它们揭示了关于你的意图和信念的很多东西。**

> [!note] 核心原则：按"角色"命名
> **我们相信，事物应该根据它们在你代码中扮演的角色（role）来命名。**
> **这意味着：每当你创造一个东西时，你需要停下来想一想"我创造这个的动机是什么？"**
>
> **这是一个强有力的问题**，因为它**把你从眼前的解题心态里拉出来，让你去看更大的图景**。当你考虑一个变量或函数的角色时，你在思考**它有什么特别之处、它能做什么、它与什么交互**。
> **经常地，我们会发现自己意识到：我们正要做的事根本讲不通——而这一切只是因为我们想不出一个恰当的名字。**

#### Stroop 效应：名字之所以重要，是有科学依据的（p238-239）

事实证明，**大脑读取和理解词语的速度非常快——比许多其他活动都快**。这意味着**当我们试图理解某物时，词语具有某种优先权**。这可以用 **Stroop effect** 来演示（原书引用：*Studies of Interference in Serial Verbal Reactions* [Str35]）。

原书的 Stroop 面板（p239）：

```
MAGENTA   MAGENTA   BLUE
GREEN   RED   GREEN   YELLOW
BLACK   BLACK   RED   YELLOW
YELLOW   GREEN   BLACK   CYAN
MAGENTA   YELLOW   BLUE
GREEN   MAGENTA
```

**挑战第一部分——照着字面念出每个颜色的名字。**
**现在重复一遍，但这次念出用来画这个单词的颜色。**
**更难了，对吧？** 阅读时流畅很容易，但**试图识别颜色就难多了**。

> [!info] 图表索引：建议复习原书 p239 的 Stroop 面板
> 原书有两个版本：一个用不同颜色，一个用灰度。如果黑白印刷或有色觉困难，可访问 https://pragprog.com/the-pragmatic-programmer/stroop-effect 。

> **你的大脑把书面文字当作某种应当被尊重的东西来对待。我们需要确保我们使用的名字配得上这一点。**

#### 三个改名案例（p239-240）

| # | 原写法 | 问题 | 改进 |
|---|---|---|---|
| **①** | `let user = authenticate(credentials)`（一个卖旧显卡做成的珠宝的站点） | **变量叫 user，因为"它一直是 user"。但为什么？它什么也不意味着。** | 改成 **`customer`** 或 **`buyer`**。这样我们编码时会不断收到提醒：**这个人想做什么，以及那对我们意味着什么** |
| **②** | `public void deductPercent(double amount)` | 两处问题：**① `deductPercent` 是"它做什么"而不是"为什么做"；② 参数名 `amount` 往好里说是误导性的——它是绝对金额，还是百分比？** | **`public void applyDiscount(Percentage discount)`**。**方法名现在明确了它的意图。我们还把参数从 `double` 改成了一个我们定义的类型 `Percentage`。** 我们不知道你怎么想，但**处理百分比时我们永远不知道这个值该在 0 到 100 之间还是 0.0 到 1.0 之间。用一个类型来文档化函数所期望的东西。** |
| **③** | 一个处理 Fibonacci 数的模块里，计算序列中第 n 个数的函数，大多数人会叫它 `fib` | 记住**它通常会在其模块的上下文中被调用**，所以调用会是 **`Fib.fib(n)`** | 改成 **`of`** 或 **`nth`**：<br>`Fib.of(0)    # => 0`<br>`Fib.nth(20)  # => 4181` |

> **当你命名事物时，你在不断寻找澄清你意思的方法，而那个澄清的行为会引导你在写代码的过程中对你的代码有更好的理解。**
> **然而，并不是所有名字都必须有资格拿文学奖。**

#### The Exception That Proves the Rule（p240）

**虽然我们追求代码里的清晰，但 branding（品牌/命名）完全是另一回事。**
**有一个久已确立的传统：项目和项目团队应该有晦涩的、"聪明的"名字。** 宝可梦的名字、漫威超级英雄、可爱的哺乳动物、《指环王》角色——你说得出什么就用什么。**真的（Literally）。**

> **Honor the Culture.**（尊重文化。）

#### Honor the Culture（p240-241）—— i、j、k 到底能不能用

> [!note] 反常识考点：单字母变量不总是错的
> **计算机科学里只有两件难事：缓存失效和命名事物。**
> **大多数入门计算机教材会告诫你永远不要使用 `i`、`j`、`k` 这样的单字母变量。**
> **我们认为它们错了。算是错了吧。**
>
> **事实上，这取决于那个编程语言或环境的文化。**
> - **在 C 语言里，`i`、`j`、`k` 传统上被用作循环增量变量，`s` 被用于字符串**，等等。**如果你在那个环境里编程，那就是你习惯看到的，违反那个规范会是刺耳的（因而也是错的）。**
> - **另一方面，在一个不期待该约定的不同环境里使用那个约定，同样是错误的。** 你绝不会干出像这个 Clojure 例子那样令人发指的事——它把一个字符串赋给变量 `i`：
>   ```clojure
>   (let [i "Hello World"]
>           (println i))
>   ```
> - **有些语言社区偏好 `camelCase`（嵌入大写字母），有些偏好 `snake_case`（嵌入下划线分隔单词）。语言本身当然两者都接受，但那不意味着这样做就是对的。尊重当地文化。**
> - **有些语言允许名字里用 Unicode 的子集。在卖萌使用 `ɹǝsn` 或 `εξέρχεται` 这类名字之前，先摸清社区的期待。**

> [!info] 原书脚注：为什么循环变量常用 `i`？
> **"Do you know why i is commonly used as a loop variable? The answer comes from over 60 years ago, when variables starting with I through N were integers in the original FORTRAN. And FORTRAN was in turn influenced by algebra."**
> （60 多年前，在最初的 FORTRAN 里，以 I 到 N 开头的变量是整数。而 FORTRAN 又受到代数的影响。）

#### Consistency（p241）

> **Emerson 有名言："A foolish consistency is the hobgoblin of little minds…"（愚蠢的一致性是小心灵的妖怪……）但 Emerson 不是一个程序员团队的成员。**

**每个项目都有自己的词汇表：对团队有特殊含义的行话词。** "Order"对一个在创建在线商店的团队意味着一回事，对一个其应用绘制宗教团体谱系的团队意味着非常不同的另一回事。**重要的是团队里每个人都知道这些词是什么意思，并且他们一致地使用它们。**

| 办法 | 说明 |
|---|---|
| **鼓励大量沟通** | **如果每个人都结对编程，并且配对频繁轮换，那么行话就会渗透式地传播（spread osmotically）** |
| **维护项目术语表（project glossary）** | 列出对团队有特殊含义的术语。这是一份**非正式文档**，可能维护在 wiki 上，**也可能只是墙上某处的索引卡** |

> **过一阵子，项目行话会有自己的生命。当每个人都对这套词汇感到自在时，你就能把这套行话当作速记来用，准确而简洁地表达大量含义。（这正是 pattern language 的本质。）**

#### Renaming Is Even Harder（p241-242）

> **计算机科学里有两大难题：缓存失效、命名事物，以及差一错误（off-by-one errors）。**

**无论你在前期投入多少努力，事情都会变。代码被重构，用法转移，含义微妙地改变。如果你在推进过程中不警觉地更新名字，你可能很快陷入一场噩梦——比无意义的名字更糟得多的噩梦：误导性的名字（misleading names）。** 你有没有听人解释过代码里的不一致，比如**"那个叫 `getData` 的例程其实是往一个归档文件里写数据"**？

- 正如我们在 *Software Entropy* 里讨论的：**当你发现一个问题时，就在这里、现在修好它。当你看到一个不再表达意图、或具有误导性、或令人困惑的名字时，修好它。你有完整的回归测试，所以你会发现任何你可能漏掉的地方。**

#### Tip 74：Name Well; Rename When Needed（p242）

> **Tip 74：Name Well; Rename When Needed**

> **如果出于某种原因你无法更改那个现在已经错了的名字，那你就有了一个更大的问题：一处 **ETC 原则** 违反（见 *The Essence of Good Design*）。先修那个，然后再改那个冒犯性的名字。让重命名变得容易，并且经常做。**
> **否则你就得向团队里的新人解释 `getData` 其实是往一个文件里写数据——而且你还得板着脸说。**

#### Related Sections Include（p242）

Topic 3 Software Entropy（p6）· Topic 40 Refactoring（p209）· Topic 45 The Requirements Pit（p244）

#### Challenges（p242）

| # | Challenge | 思路拆解 |
|---|---|---|
| 1 | **当你发现一个函数或方法名字过于笼统时，试着把它重命名成能表达它真正做的所有事情的名字。现在它就成了重构的一个更容易的目标。** | 这是**用命名暴露坏设计**的技巧：一个"什么都做"的函数，它的诚实名字会很长很丑（如 `validateAndSaveAndNotifyAndLog`），**那个丑陋本身就是重构的信号**。呼应 **正交性** 与 **DRY 原则**。 |
| 2 | **在我们的例子里，我们建议用更具体的名字，比如用 `buyer` 而不是更传统、更笼统的 `user`。你习惯使用的还有哪些名字可以更好？** | 常见候选：`user` → `customer`/`buyer`/`subscriber`/`operator`；`data` → 具体领域名词；`manager`/`handler`/`processor`/`util`/`helper` → 具体职责；`info`/`item`/`object`/`thing` → 领域名；`flag` → 布尔语义名（`is_active`）。 |
| 3 | **你系统里的名字与来自领域的用户术语一致（congruent）吗？如果不，为什么？这会给团队造成 Stroop 效应式的认知失调吗？** | 直接呼应本 Topic 的 Stroop 论证：**代码里写 `Order` 而用户说"预约"，读代码时大脑会像读 Stroop 面板一样卡顿**。也呼应 Topic 22 领域语言与 Topic 45 The Requirements Pit。 |
| 4 | **你系统里的名字难改吗？你能做些什么来修好那扇特定的破窗？** | 这是 **ETC 原则** 的直接体检：**"名字难改" = 系统不易变更**。修法：提高 IDE 自动重构可用性、补齐回归测试、减少字符串字面量引用（改为常量/类型）、降低跨模块扇出。呼应 **破窗效应**。 |

## 第 8 章 Before the Project（p243）

> [!tip] 本章定位
> 第 8 章从"个人技艺"抬升到"项目启动前必须想清楚的事"：需求从哪来、看似不可能的问题怎么破、怎么和人一起工作、以及**"敏捷"到底是什么意思**。全章 4 个 Topic（45-48），Tip 75-83。

**本章导语（p243）**：

| 问题 | 去向 |
|---|---|
| 在项目最开始，你和团队需要**了解需求**。仅仅被告诉做什么、或倾听用户是不够的 | Topic 45 **The Requirements Pit** |
| **常识与约束管理**是 Topic 46 的主题。无论你在做需求、分析、编码还是测试，难题都会冒出来。**大多数时候，它们并不像初看上去那么难** | Topic 46 **Solving Impossible Puzzles** |
| 当那个"不可能的项目"出现时，我们的秘密武器是 Topic 47 **Working Together**。而"一起工作"不是共享一份庞大的需求文档、狂发抄送邮件或忍受无休止的会议——**我们指的是一边编码一边共同解决问题** | Topic 47 **Working Together** |
| 尽管《敏捷宣言》以"个体与互动 高于 流程与工具"开头，几乎所有"敏捷"项目都以一场讽刺性的讨论开场：用哪个流程、哪个工具。**但无论它思虑多周全、包含多少"最佳实践"，没有任何方法能替代思考。你不需要任何特定的流程或工具，你需要的是 Topic 48 The Essence of Agility** | Topic 48 **The Essence of Agility** |

> **带着这些关键问题在项目启动前解决掉，你就能更好地避免"分析瘫痪（analysis paralysis）"，真正开始——并完成——你成功的项目。**

### Topic 45：The Requirements Pit（p244）

**题记**（Antoine de St. Exupery, *Wind, Sand, and Stars*, 1939）：
> Perfection is achieved, not when there is nothing left to add but when there is nothing left to take away...

#### 为什么"需求采集（requirements gathering）"这个词是错的

> [!note] 核心考点：Requirements 很少躺在表面上
> 许多书和教程把"需求采集"当作项目的一个早期阶段。**"gathering（采集）"这个词似乎暗示着一群快乐的分析师，在田园交响曲轻轻奏响的背景音中，四处觅食那些散落一地的智慧金块。**
> **"Gathering" 暗示需求已经在那儿了——你只需找到它们、放进篮子，然后快乐地上路。**
>
> **事情不太是那样运作的。需求很少躺在表面上。通常，它们被深埋在一层层的假设、误解和政治之下。更糟的是，往往它们根本就不真的存在。**

#### Tip 75：No One Knows Exactly What They Want（p244）

> **Tip 75：No One Knows Exactly What They Want**

#### The Requirements Myth（p244-245）

> [!note] "瀑布式需求"的历史根源（值得记住，用来反驳"先写清楚需求"的直觉）
> 在软件的早期，**计算机比使用它们的人更值钱**（按每小时摊销成本计）。我们通过**试图第一次就把事情做对**来省钱。这个过程的一部分是**试图精确指定我们要让机器做什么**：
> 1. 我们会先拿到一份**需求规格说明（specification of the requirements）**；
> 2. 把它变成**设计文档**；
> 3. 再变成**流程图和伪代码**；
> 4. 最后变成**代码**。
> 5. 在喂给计算机之前，我们还会花时间做**桌面检查（desk checking）**。
>
> **这花了很多钱。而那笔成本意味着：人们只在他们确切知道自己想要什么时，才尝试自动化某件事。** 由于早期机器相当有限，它们解决的问题范围是有界的：**在你开始前就理解整个问题，实际上是可能的。**
>
> **但那不是真实世界。真实世界是混乱的、冲突的、未知的。在那个世界里，对任何东西的精确规格都是罕见的，如果不是完全不可能的话。**
>
> **这就是我们程序员的用武之地。我们的工作是帮助人们理解他们想要什么。事实上，那大概是我们最有价值的属性。**

#### Tip 76：Programmers Help People Understand What They Want（p245）

> **Tip 76：Programmers Help People Understand What They Want**

#### Programming as Therapy（p245-247）—— 完整对话案例

我们把那些请我们写软件的人称为 **clients（客户）**。典型的客户带着一个**需要（need）**来找我们。这个需要可能是战略性的，但也同样可能是个战术性问题：对当前某个问题的回应。

> [!warning] 易错点：新手最常犯的错
> **新开发者常犯的错误，是拿这句"需要的陈述"去实现一个解决方案。**
> **在我们的经验里，这句最初的需要陈述不是一个绝对的需求。客户可能没意识到，但它实际上是一份邀请——邀请你去探索。**

**例子**：你在一家纸质与电子书籍出版社工作。你被给了一个新需求：

> **"所有金额达到或超过 $50 的订单，运费应当免费。"**

停一秒钟，想象自己处在那个位置。**你脑海中浮现的第一件事是什么？** 很可能你有了问题：

| # | 你会问的问题 |
|---|---|
| 1 | **这 $50 含税吗？** |
| 2 | **这 $50 包含当前的运费吗？** |
| 3 | **这 $50 必须是纸质书的金额，还是订单也可以包含电子书？** |
| 4 | **提供哪种运输？优先？陆运？** |
| 5 | **国际订单怎么办？** |
| 6 | **这个 $50 的限额将来会多久变一次？** |

> **这就是我们做的事。当被给予某个看起来简单的东西时，我们通过寻找边界情况并提问来惹恼别人。**
> **很可能客户已经想过其中一些，只是假定实现就会那样工作。问这个问题只是把那份信息冲出来（flush out）。**

**但其他问题很可能是客户此前没考虑过的。那就是事情变得有趣的地方，也是好的开发者学会施展外交手腕的地方。**

原书示范对话（p246）：

> **你**：我们想知道那个 $50 总额。它包含我们通常收取的运费吗？
> **客户**：当然。那是他们付给我们的总额。
> **你**：这对我们的顾客来说通俗易懂，我能看出吸引力。但我能看出一些不那么规矩的顾客会试图钻这个系统的空子。
> **客户**：怎么钻？
> **你**：嗯，假设他们买了一本 $25 的书，然后选择隔夜送达——最贵的选项。那大概是 $30，使整个订单变成 $55。然后我们会把运费免掉，他们就只花 $25 就拿到了一本 $25 书的隔夜送达。
> **（说到这里，有经验的开发者会停下来。交付事实，让客户做决定。）**
> **客户**：哎哟。那肯定不是我的本意；那些订单我们会亏钱。有什么选项？

> [!note] 核心考点：这次对话里开发者的角色
> 而这开启了一场探索。**你在此中的角色是：诠释客户所说的话，并把其后果反馈给他们。**
> **这既是一个智力过程，也是一个创造过程：你在临场思考，并且你在贡献一个很可能比你或客户单独产出的都要更好的解决方案。**
> 注意括号里的那句忠告：**"Deliver facts, and let the client make the decisions."** ——**给事实，不给决定**。这是"编程即治疗"的本质。

#### Tip 77：Requirements Are Learned in a Feedback Loop（p246）

> **Tip 77：Requirements Are Learned in a Feedback Loop**

- **你的工作是帮助客户理解他们所陈述需求的后果。你通过生成反馈来做到这一点，并让他们用那份反馈来精炼他们的想法。**
- 在上面的例子里，反馈很容易用语言表达。**有时情况并非如此。有时你确实对领域了解不够，无法说得那么具体。**
  - 在那些情况下，Pragmatic Programmers 依靠 **"is this what you meant?"（你是这个意思吗？）** 派反馈。**我们制作模型（mockups）和原型（prototypes），让客户玩它们。**
  - 理想情况下，我们做的东西**足够灵活，能在与客户讨论期间改变它们**，让我们能用"那么更像这样？"来回应"那不是我的意思"。
  - 有时这些模型可以在一小时左右拼出来。**它们显然只是为了传达一个想法的 hack。**
- **但现实是，我们做的所有工作实际上都是某种形式的模型（mockup）。**
  - **即使在项目末尾，我们仍在诠释客户想要什么。事实上，到那时我们大概有了更多客户：QA 人员、运维、市场，也许还有测试的顾客群。**
- **所以 Pragmatic Programmer 把整个项目都看作一次需求采集练习。这就是为什么我们偏好短迭代——以直接的客户反馈结束的迭代。这让我们保持在正轨上，并确保如果我们真走错了方向，损失的时间被最小化。**

#### Walk in Your Client's Shoes（p247）

> [!note] 一个用得远远不够的简单技巧：成为客户
> 你在为 help desk 写系统？**花几天时间和一位有经验的支持人员一起监听电话。**
> 你在自动化一个手工库存控制系统？**在仓库里干一周。**
>
> 除了让你洞察系统会被如何使用之外，**你会惊讶于"我可以坐在一旁看你干一周活吗？"这个请求，对建立信任和与客户的沟通基础有多大帮助。**
> **只要记住别碍事！**
>
> 原书脚注：**"一周听起来很长？真的不长"**，特别是当你面对的是**管理层和工人身处不同世界**的流程。**管理层会给你一套关于事情如何运作的看法，但当你下到现场，你会发现一个非常不同的现实**——一个需要时间去吸收的现实。

#### Tip 78：Work with a User to Think Like a User（p247）

> **Tip 78：Work with a User to Think Like a User**

**采集反馈也是开始与你的客户群建立融洽关系（rapport）的时候**——了解他们对你在构建的系统的期望与希望。更多见 Topic 52 Delight Your Users（p280）。

#### Requirements vs. Policy（p248）

假设在讨论一个 HR 系统时，客户说：**"只有员工的主管和人事部门可以查看该员工的记录。"** 这句话真的是一个需求吗？**也许今天是，但它把业务策略嵌入进了一句绝对陈述里。**

| 说法 | 后果 |
|---|---|
| **"只有主管和人事可以查看员工记录"** | 开发者可能最终在应用每次访问这些数据时都**编码一个显式的检查** |
| **"只有被授权的用户可以访问员工记录"** | 开发者大概会**设计并实现某种访问控制系统**。**当策略改变时（而它会改变），只需要更新那个系统的元数据。** |

> **事实上，收集需求采用这种方式，会自然地把你引向一个被良好分解（well factored）以支持元数据的系统。**

#### Tip 79：Policy Is Metadata（p248）

> **Tip 79：Policy Is Metadata**（副标题：Implement the general case, with the policy information as an example of the type of thing the system needs to support.）
> **实现一般情况，把策略信息作为"系统需要支持的这类东西"的一个例子。**

> [!question] 自测：Policy Is Metadata 与其他主题的连接
> 这一条是 **ETC 原则** 的**需求层版本**：把易变的策略从代码里抽出去做数据，就是在让系统 **easier to change**。它与本章 Topic 44 的"名字"/术语表、以及第 2 章的**领域语言**是同一族思想——**把"会变的"外置为可配置数据**。（Exercise 27 的单位换算也是同一类错误：把策略硬编码成魔法数字。）

#### Requirements vs. Reality（p248-249）

**1999 年 1 月《Wired》杂志的一篇文章**（https://www.wired.com/1999/01/eno/）里，制作人兼音乐人 **Brian Eno** 描述了一件不可思议的技术——**终极调音台**。它能对声音做任何能做的事。然而，**它没有让音乐人做出更好的音乐，或更快、更便宜地产出录音，反而碍事；它破坏了创作过程。**

**为什么？** 你得看录音工程师如何工作：**他们凭直觉平衡声音。多年来，他们在耳朵和指尖之间发展出一种天生的反馈回路**——滑动推子、旋转旋钮等等。然而，**这个新调音台的接口没有利用那些能力。相反，它强迫用户敲键盘或点鼠标。** 它提供的功能是全面的，**但被包装成不熟悉的、异域的形式**。工程师需要的功能**有时藏在晦涩的名字后面，或者要用基础功能的非直觉组合才能达成**。

> [!note] 核心考点：工具要适配使用它的手
> **这个例子也阐明了我们的信念：成功的工具会适应使用它们的那双手。成功的需求采集要把这一点考虑在内。**
> **这就是为什么早期的反馈——用原型或**曳光弹**——会让你的客户说"是的，它做了我想要的，但不是我想要的方式"。**

#### Documenting Requirements（p249-250）

> [!note] 核心论断
> **我们相信，最好的需求文档，也许是唯一的需求文档，就是可工作的代码（working code）。**
> **但那不意味着你可以不文档化你对客户想要什么的理解。它只是意味着那些文档不是交付物（deliverable）：它们不是你交给客户签字的东西。相反，它们只是帮助引导实现过程的里程碑（mileposts）。**

**Requirements Documents Are Not for Clients**：

过去，Andy 和 Dave 都参与过产出**极其详尽的需求**的项目。这些厚重的文档把客户最初两分钟的解释扩展开来，**产出一英寸厚、充满图表和表格的杰作**。东西被规定到实现中几乎没有歧义空间的程度。**有了足够强大的工具，那份文档实际上可以就是最终程序。**

**创建这些文档是个错误，有两个原因**：

| # | 原因 |
|---|---|
| **①** | 正如我们讨论过的，**客户并不真的预先知道他们想要什么**。所以当我们把他们说的话扩展成一份几乎是法律文书的东西时，**我们是在流沙上建造一座极其复杂的城堡** |
| **②** | 你也许会说"但接着我们把文档拿给客户，他们签字了。我们在获得反馈。"而这引出了这些需求规格的第二个问题：**客户从不读它们** |

- **客户雇程序员，是因为：客户被解决一个高层的、有些模糊的问题所驱动，而程序员对所有的细节和细微差别感兴趣。**
- **需求文档是为开发者写的，包含的信息和微妙之处，有时对客户来说是不可理解的，且经常是乏味的。**
- **提交一份 200 页的需求文档，客户大概会掂一掂它来判断它是否重到够重要，他们也许会读前几段（这就是为什么前两段总是叫"管理摘要"），然后他们会翻翻其余部分，有时在一张漂亮的图前停下来。**
- **这不是贬低客户。但给他们一份大型技术文档，就像给一个普通开发者一本荷马希腊文的《伊利亚特》，然后让他们据此编码出那个电子游戏。**

**Requirements Documents Are for Planning**：

> **所以我们不相信那种单体式的、重到能砸晕一头牛的需求文档。然而我们确实知道需求必须被写下来**——**仅仅因为团队里的开发者需要知道他们将做什么。**

**采取什么形式？**

> [!tip] 用户故事（user stories）：索引卡
> **我们偏爱某种能放进一张真实（或虚拟）索引卡的东西。这些简短描述通常被称为 user stories（用户故事）。它们从该功能的一个用户的视角，描述应用的一小部分应该做什么。**
>
> **以这种方式书写时，需求可以被放在一块板上并四处移动，以同时显示状态和优先级。**
>
> **你也许认为一张索引卡装不下实现一个应用组件所需的信息。你是对的。而这正是要点的一部分。通过让这份需求陈述保持简短，你在鼓励开发者去问澄清性问题。你在增强客户与编码者之间、在每一块代码创建之前和创建期间的反馈过程。**

#### Overspecification（p250）

产出需求文档的另一个大危险是**过于具体（too specific）**。

> [!note] 核心考点：好需求是抽象的
> 1. **好的需求是抽象的（abstract）。就需求而言，能准确反映业务需要的最简单陈述是最好的。**
> 2. **这并不意味着你可以含糊（vague）——你必须把底层的语义不变式（semantic invariants）作为需求来捕获，并把具体的或当前的工作实践作为策略来文档化。**
> 3. **Requirements are not architecture. Requirements are not design, nor are they the user interface. Requirements are need.**
>    （**需求不是架构。需求不是设计，也不是用户界面。需求是需要。**）

#### Just One More Wafer-Thin Mint…（p251）

> [!note] "再来一片薄荷叶…"（Monty Python 梗：已经撑到快炸了还被劝再吃一片）
> 许多项目失败被归咎于**范围扩大**——也叫 **feature bloat（功能膨胀）、creeping featurism（渐进式功能主义）、requirements creep（需求蔓延）**。**这是 Topic 4 Stone Soup and Boiled Frogs（p8）里煮青蛙综合征的一个方面。**
> **我们能做什么来防止需求悄悄爬到我们身上？**
> **答案（再一次）是反馈。如果你与客户以持续反馈的迭代方式工作，那么客户会亲身体验到"就再加一个功能"的冲击。他们会看到又一张故事卡被贴到板上，并且他们能帮忙选择把另一张卡移进下一个迭代来腾出空间。反馈是双向的。**

#### Tip 80：Use a Project Glossary（p251）

> **Tip 80：Use a Project Glossary**

- **一旦你开始讨论需求，用户和领域专家就会使用某些对他们有特定含义的术语。例如，他们可能会区分 "client" 和 "customer"。那样一来，在系统中随意使用其中任何一个词都是不恰当的。**
- **创建并维护一份项目术语表（project glossary）——一个定义项目中使用的所有特定术语和词汇的地方。项目的所有参与者，从最终用户到支持人员，都应该使用术语表以确保一致性。**
- **这意味着术语表需要被广泛地可访问——这是支持在线文档的一个好理由。**

> **如果一个项目里用户和开发者用不同的名字称呼同一个东西，或者更糟——用同一个名字指代不同的东西，那这个项目很难成功。**

#### Related Sections Include（p251）

Topic 5 Good-Enough Software（p11）· Topic 7 Communicate!（p19）· Topic 11 Reversibility（p47）· Topic 13 Prototypes and Post-it Notes（p56）· Topic 23 Design by Contract（p104）· Topic 43 Stay Safe Out There（p231）· Topic 44 Naming Things（p238）· Topic 46 Solving Impossible Puzzles（p252）· Topic 52 Delight Your Users（p280）

#### Exercises（p251）

**Exercise 33**（答案 p305）：**下列哪些可能是真正的需求？对那些不是的，重新陈述它们使其更有用（如果可能）。**

| # | 原陈述 | 判定 | 重写 |
|---|---|---|---|
| **1** | **The response time must be less than ~500ms.**（响应时间必须小于约 500ms） | **可能是真需求**——但它更像**性能策略**。要注意"~500ms"是否捕获了真实的业务需要；若无语境，它更像一个随意的数字。**若保留，应说明是对哪个操作、在什么负载/数据规模下。** | 可用；但建议补上下文 |
| **2** | **Modal windows will have a gray background.**（模态窗口将有灰色背景） | **不是需求**。这是**用户界面设计**。原书明确说"Requirements are not the user interface"。 | 应改为：**"Modal windows must be visually distinct from the underlying content."**（模态窗口必须在视觉上与底层内容区分开）——把"如何做"留给设计 |
| **3** | **The application will be organized as a number of front-end processes and a back-end server.**（应用将被组织为若干前端进程和一个后端服务器） | **不是需求**。这是**架构**。原书明确说"Requirements are not architecture"。 | 应改为业务需要，例如"系统必须支持 N 个并发用户/必须能在不中断的情况下更新前端" |
| **4** | **If a user enters non-numeric characters in a numeric field, the system will flash the field background and not accept them.**（如果用户在数值字段输入非数字字符，系统将闪烁该字段背景并不接受它们） | **部分是**：**"不接受非数字输入"是需求（语义不变式）**，但**"闪烁背景"是 UI 设计**。这是原书"捕获语义不变式作为需求、把当前工作实践文档化为策略"的正好示范。 | **需求**：数值字段不得接受非数字输入。**策略/UI**：以闪烁背景作为反馈方式 |
| **5** | **The code and data for this embedded application must fit within 32Mb.**（这个嵌入式应用的代码和数据必须装进 32Mb） | **是真需求（也是真实约束）**——它来自硬件现实，不是设计偏好。与第 3 条形成鲜明对比：**架构选择不是需求，物理限制是需求。** | 保留 |

#### Challenges（p251）

| Challenge | 思路拆解 |
|---|---|
| **你能使用你正在写的软件吗？如果不能亲自使用这个软件，有可能对需求有良好感觉吗？** | 直接呼应 Tip 78 "Work with a User to Think Like a User" 和 "Walk in Your Client's Shoes"。**吃自己的狗粮（dogfooding）是最便宜的反馈回路。** 若确实无法使用（如嵌入式/后台系统），替代方案是：**现场跟班、可观测性数据、以及与真实用户的定期回顾**。 |
| **挑一个你当前需要解决的非计算机相关问题。为一个非计算机解决方案生成需求。** | 这是训练**"区分需求与实现"**肌肉的练习：**当你不能默认"写个程序"时，你被迫去追问真正的 need 是什么**。这与 Topic 48 里"最好的解决方案甚至不涉及软件"那段直接呼应。 |

---

### Topic 46：Solving Impossible Puzzles（p252）

**题记**：**Gordius，弗里吉亚的国王，曾打了一个没人能解开的结。据说谁解开了戈尔迪之结之谜，谁就能统治整个亚洲。于是亚历山大大帝来了，用他的剑把那个结砍成了碎片。只是对需求稍微不同的解读，仅此而已……而他确实最终统治了亚洲的大部分。**

#### 戈尔迪之结与真实世界的谜题（p252-253）

时不时的，你会发现自己卷入一个项目中间时，冒出一个**真正棘手的谜题**：某块工程你就是抓不住要领，或者某段代码正变得比你以为的难写得多。**也许它看起来不可能。但它真的有看起来那么难吗？**

想想真实世界的谜题——那些在圣诞礼物或旧货出售里冒出来的、狡猾的小木头/锻铁/塑料玩意儿。**你要做的只是取下那个环，或者把那些 T 形件装进盒子，或者别的什么。**

**于是你拉那个环，或试着把 T 装进盒子，然后很快发现：那些显而易见的解法就是不管用。这个谜题不能那样解。但尽管那是显然的，那并不妨碍人们一遍又一遍地尝试同样的做法——心想一定有办法。**
**当然，没有。解法在别处。**

> [!note] 核心考点：解谜的秘诀
> **解谜的秘诀是：识别出真实的（而非想象的）约束，并在其中找到解法。**
> - **有些约束是绝对的（absolute）；另一些仅仅是先入之见（preconceived notions）。**
> - **绝对约束必须被尊重，无论它们看起来多么令人反感或愚蠢。**
> - **另一方面，正如亚历山大所证明的，一些表面上的约束可能根本不是真正的约束。**
> - **许多软件问题可能同样狡猾。**

#### Degrees of Freedom（p253）

> [!note] "跳出框框思考"其实说错了
> 流行热词 **"thinking outside the box（跳出框框思考）"** 鼓励我们去**识别那些可能不适用的约束并忽略它们**。**但这个说法并不完全准确。**
> **如果那个"box"是约束和条件的边界，那么诀窍是去找到那个框——它可能比你以为的大得多。**
>
> **解谜的关键既在于认识到加在你身上的约束，也在于认识到你所拥有的自由度（degrees of freedom），因为在那些自由度里你会找到你的解法。这就是某些谜题如此有效的原因：你可能太轻易地排除了潜在的解法。**

**原书的例子**（p253）：你能用**三条直线**连接下面这个谜题里的**所有点并回到起点**吗——**笔不离纸、也不走回头路**？（引自 *Math Puzzles & Games* [Hol92]）

> **你必须挑战任何先入之见，并评估它们是否是真实的、硬性的约束。**
> **问题不在于你在框内思考还是框外思考。问题在于找到那个框——识别出真实的约束。**

#### Tip 81：Don't Think Outside the Box—Find the Box（p254）

> **Tip 81：Don't Think Outside the Box—Find the Box**

**当面对一个棘手的问题时，列举出摆在你面前的所有可能的途径。不要排除任何东西，无论它听起来多么不可用或愚蠢。现在逐一过一遍这份清单，解释为什么某条路不能走。你确定吗？你能证明吗？**

- **想想特洛伊木马**——对一个棘手问题的新颖解法。**你怎么把军队送进一座有城墙的城市而不被发现？** 你可以打赌，"从正门进去"最初是被当作自杀而排除的。
- **对你的约束进行分类和优先排序。当木工开始一个项目时，他们先切最长的料，然后从剩余的木料里切出较小的件。同样地，我们想要先识别最具限制性的约束，然后把剩余的约束装进它们里面。**
- （原书提示：**Four Posts 谜题的一个解法在书的末尾 p306。**）

#### Get Out of Your Own Way!（p254-255）

有时你会发现自己在做一个**看起来比你认为的难得多**的问题。也许感觉像走错了路——**一定有比这更容易的方法！** 也许你现在进度落后了，甚至因为"这个特殊问题是不可能的"而绝望于永远搞不定这个系统。

> [!tip] 这是做点别的事的理想时机
> **去做点别的事一段时间。去做不同的工作。去遛狗。睡一觉。**
> **你的意识脑知道这个问题，但你的意识脑其实相当笨（无意冒犯）。所以是时候给你真正的脑——那个潜伏在你意识之下的、了不起的联想神经网络——一些空间了。当你刻意分散自己的注意力时，你会惊讶于答案有多经常就这么跳进你的脑袋。**
>
> **如果这听起来对你太神秘了，它不是。** *Psychology Today* 报道：
> **"To put it plainly—people who were distracted did better on a complex problem-solving task than people who put in conscious effort."**
> （说白了——在复杂的解题任务上，被分散注意力的人比投入有意识努力的人做得更好。）
>
> （这与第 7 章 Topic 37 的"Listen to Your Inner Lizard"是同一套机制：散步 / 讲述 / 睡一觉。）

**如果你还是不愿意把问题放一放**，次好的办法大概是**找个人来解释它**。通常，仅仅是谈论它的那种分心就会引导你走向顿悟。

**让他们问你这样的问题**：

| # | 问题 |
|---|---|
| 1 | **Why are you solving this problem?**（你为什么要解决这个问题？） |
| 2 | **What's the benefit of solving it?**（解决它有什么好处？） |
| 3 | **Are the problems you're having related to edge cases? Can you eliminate them?**（你遇到的问题与边界情况有关吗？你能消除它们吗？） |
| 4 | **Is there a simpler, related problem you can solve?**（有没有更简单、相关的问题你能解？） |

> **这是 Rubber Ducking（小黄鸭调试法）在实践中的又一个例子。**

#### Fortune Favors the Prepared Mind（p255）

**Louis Pasteur 据说说过**：
> *"Dans les champs de l'observation le hasard ne favorise que les esprits préparés."*
> （在观察的领域里，机遇只垂青有准备的头脑。）

**这对解题也是如此。为了有那些 eureka! 时刻，你的非意识脑需要大量的原材料；能够贡献于一个答案的先前经验。**

> **喂养你的大脑的一个好方法，是在你做日常工作时给它关于"什么管用、什么不管用"的反馈。而我们用 Engineering Daybook（Topic 22, p100）描述了一个做到这一点的好方法。**
> **并且永远记住《银河系漫游指南》封面上的那条建议：DON'T PANIC.**

#### Related Sections Include（p255）

Topic 5 Good-Enough Software（p11）· Topic 37 Listen to Your Lizard Brain（p192）· Topic 45 The Requirements Pit（p244）· Andy 就此写了一整本书：*Pragmatic Thinking and Learning: Refactor Your Wetware* [Hun08]

#### Challenges（p255）

| Challenge | 思路拆解 |
|---|---|
| **认真看看你今天卷入的那个困难问题。你能砍断那个戈尔迪之结吗？你必须用这种方式做吗？你必须做它吗？** | 三问层层递进：**① 换解法；② 换路径；③ 干脆不做**。第三问最有力——呼应 Topic 48 里"最好的解决方案甚至不涉及软件"。 |
| **你加入当前项目时，是否被递给了一套约束？它们现在全都仍然适用吗？对它们的解释仍然有效吗？** | **约束会腐烂（constraint rot）**。典型例子："必须兼容 IE6""数据库不能超过 2GB""必须用 Oracle"——当年的绝对约束，今天可能已经消失，但没人去复查。**建议：把项目约束写成一份带日期的清单，每个迭代复查一次。** |

---

### Topic 47：Working Together（p256）

**题记**（Joseph Costello, President of Cadence）：
> I've never met a human being who would want to read 17,000 pages of documentation, and if there was, I'd kill him to get him out of the gene pool.

#### 一个"不可能的项目"（p256）

那是那种"不可能的"项目之一，听起来既令人兴奋又令人恐惧的那种。**一个古老的系统正在接近生命周期终点，硬件正在物理上消失，而一个全新的系统必须被打造出来，去精确匹配（往往是未文档化的）行为。** **数亿美元的别人的钱会流经这个系统**，而**从立项到部署的期限是几个月量级**。

**而那就是 Andy 和 Dave 第一次相遇的地方。** 一个不可能的项目，一个荒谬的期限。**只有一件事使这个项目获得了巨大的成功**：

> [!note] 核心案例：成功的关键不是技术
> **那位管理这个系统多年的专家，就坐在她的办公室里，就在我们那个扫帚间大小的开发区对面。持续可供提问、澄清、决策和演示。**

- 在本书中我们始终建议**与用户紧密合作；他们是你团队的一部分**。
- 在他们第一个一起做的项目上，他们实践的正是现在可能被称为 **pair programming（结对编程）** 或 **mob programming（群体编程）** 的东西：**一个人敲代码，同时一个或多个其他团队成员评论、思考、并一起解决问题。**
- **这是一种强大的共同工作方式，它超越了无休止的会议、备忘录、以及那些重重量甚于有用的、塞得过满的法律文书式文档。**
- **而这才是我们说"working with"的真正意思：不只是问问题、讨论、做笔记，而是在你实际编码的时候问问题、做讨论。**

#### Conway's Law（p257）

**1967 年，Melvin Conway 在 *How do Committees Invent?* [Con68] 中提出了一个想法，后来被称为康威定律**：

> **Organizations which design systems are constrained to produce designs which are copies of the communication structures of these organizations.**
> （设计系统的组织，被约束着去产出这些组织沟通结构的副本。）

- 也就是说，**团队与组织的社会结构和沟通路径，会被镜像在所开发的应用、网站或产品中**。
- 各种研究显示了对这个想法的强有力支持。**我们无数次亲眼见证了它**——例如，**在那些彼此完全不说话的团队里，结果就是筒仓式的（siloed）"烟囱管（stove-pipe）"系统**；或者**被一分为二的团队，结果就是 client/server 或 frontend/backend 的划分**。
- **研究也支持反向原则：你可以刻意按你想要代码长什么样的方式来构建你的团队。** 例如，**地理上分布的团队被显示出倾向于产出更模块化、更分布式的软件**。
- **但最重要的是：包含用户的开发团队，会产出清楚反映那种参与的软件；而那些懒得这么做的团队，也会反映出那一点。**

#### Pair Programming（p257）

结对编程是 **eXtreme Programming** 的实践之一，已在 XP 之外流行起来。**在结对编程中，一个开发者操作键盘，另一个不操作。两人一起处理这个问题，并可以按需交换打字职责。**

**结对编程有很多好处**：

| 收益 | 说明 |
|---|---|
| **不同的背景与经验** | 不同的人带来不同的背景和经验、不同的解题技巧和方法、以及对任何给定问题不同程度的专注 |
| **脑带宽的分工** | **当打字员的那个开发者必须专注于语法和编码风格的低层细节，而另一个开发者可以自由地考虑更高层的问题和范围。** 虽然这听起来像个小差别，**记住我们人类只有那么多脑带宽。摆弄那些编译器会勉强接受的、晦涩的单词和符号，会占掉我们相当一部分处理能力。** |
| **同侪压力** | **第二个人固有的同侪压力，有助于对抗软弱的时刻和把变量命名为 foo 之类的坏习惯。当有人正看着你时，你不太倾向于走那种可能令人尴尬的捷径，这也带来更高质量的软件。** |

#### Mob Programming（p258）

**如果两个脑袋比一个好，那么让一打多样的人同时用同一个键盘（一个打字员）处理同一个问题呢？**

- **Mob programming，尽管名字如此，并不涉及火把或干草叉。** 它是结对编程的扩展，涉及**不止两个开发者**。
- 支持者报告了用 mobs 解决难题的极好结果。
- **Mobs 可以轻易包含通常不被视为开发团队一部分的人，包括用户、项目赞助者和测试人员。**
- 事实上，在他们第一个一起做的"不可能"项目里，**常见的一幕是：我们中的一个在打字，而另一个在与我们的业务专家讨论那个问题。那是一个三个人的小 mob。**
- **你可以把 mob programming 想成"带实时编码的紧密协作"。**

#### What Should I Do?（p258-259）

| 你现在的状态 | 建议 |
|---|---|
| **只做 solo 编程** | 也许试试结对编程。**给它最少两周，一次只几小时，因为它一开始会感觉怪。** 要头脑风暴新想法或诊断棘手问题，也许试一次 mob 编程 |
| **已经在结对或 mobbing** | **谁被包含进来了？只有开发者，还是你也让扩展团队的成员参与：用户、测试人员、赞助者……？** |

**与所有协作一样，你既需要管理技术方面，也需要管理人的方面**。以下是几条起步建议：

| # | 建议 |
|---|---|
| 1 | **Build the code, not your ego.**（构建代码，不是你的自我。）**这不是关于谁最聪明；我们都有状态好和不好的时候。** |
| 2 | **Start small.**（从小开始。）**只用 4-5 个人 mob，或者只用几对开始，做短时段的。** |
| 3 | **Criticize the code, not the person.**（批评代码，不是人。）**"Let's look at this block" 听起来比 "you're wrong" 好得多。** |
| 4 | **Listen and try to understand others' viewpoints.**（倾听并试着理解别人的观点。）**不同不是错。** |
| 5 | **Conduct frequent retrospectives**（频繁做回顾）以图下次改进 |

> [!warning] 别天真地一头扎进去
> **在同一个办公室或远程、独自、结对或 mob——这些都是共同解决问题的有效方式。如果你和你的团队只曾用过一种方式，你也许想试试不同的风格。**
> **但不要带着天真的方法一头扎进去：这些开发风格各有各的规则、建议和指导方针。例如，在 mob programming 里你每 5-10 分钟换一次打字员。**
> **做些阅读和研究，既从教科书也从经验报告，摸清你可能遇到的优势和陷阱。你也许想先拿一个简单的练习起步，而不是直接跳进你最难的生产代码。**

#### Tip 82：Don't Go into the Code Alone（p259）

> **Tip 82：Don't Go into the Code Alone**

---

### Topic 48：The Essence of Agility（p259）

**题记**（Inigo Montoya, *The Princess Bride*）：
> You keep using that word, I do not think it means what you think it means.

#### Tip 83：Agile Is Not a Noun; Agile Is How You Do Things（p259）

> **Tip 83：Agile Is Not a Noun; Agile Is How You Do Things**

**Agile 是一个形容词：它是你做某件事的方式。你可以是一个 agile 的开发者。你可以在一个采用 agile 实践的团队里，一个以敏捷性回应变化和挫折的团队。Agility 是你的风格，不是你。**

> [!note] 20 周年版的观察（p259-260）
> 在《敏捷软件开发宣言》诞生近 20 年后写作本书时：
> - **我们看到非常多开发者成功地在应用它的价值观。我们看到许多出色的团队找到办法，用这些价值观来指导他们做什么、以及他们如何改变自己做的事。**
> - **但我们也看到敏捷的另一面。我们看到渴望现成解决方案的团队和公司：Agile-in-a-Box。我们看到许多顾问和公司非常乐于卖给他们想要的东西。我们看到公司在采用更多层管理、更正式的汇报、更专业化的开发者、以及更多花哨的职位头衔——那些头衔只不过意味着"某个拿着夹纸板和秒表的人"。**
> - **我们觉得许多人已经看不见敏捷的真正含义，我们希望人们回到基本面上来。**（原书脚注推荐 *The Tyranny of Metrics* [Mul18]。）

#### 宣言的价值观（p260，原文照录）

> We are uncovering better ways of developing software by doing it and helping others do it. Through this work we have come to value:
> - **Individuals and interactions** over processes and tools
> - **Working software** over comprehensive documentation
> - **Customer collaboration** over contract negotiation
> - **Responding to change** over following a plan
>
> That is, while there is value in the items on the right, we value the items on the left more.

**任何卖给你某种"提高右边那些东西重要性"的东西的人，显然和我们以及宣言的其他作者不看重同样的东西。**
**而任何卖给你一个"盒装解决方案"的人，根本没读过开头那段陈述。这些价值观是由"不断发现更好的软件生产方式"这一持续的行为所驱动和告知的。这不是一份静态文档。它是一个生成性过程（generative process）的建议。**

#### There Can Never Be an Agile Process（p260-261）

> [!note] 核心论断
> **事实上，无论何时有人说"做这个，你就会敏捷"，他们都是错的。按定义就是错的。**
> **因为敏捷性，无论在物理世界还是软件开发中，全都关乎回应变化，关乎回应你出发后遇到的未知。**
> - **一只奔跑的瞪羚不走直线。**
> - **一个体操运动员每秒做出数百次修正**，以回应他们环境中的变化和脚下位置的微小误差。
>
> **团队和个人开发者也是如此。开发软件时，没有任何单一的计划可以让你遵循。四条价值观里有三条告诉了你这一点。它们全都是关于收集反馈并回应反馈。**
> **这些价值观不告诉你该做什么。它们告诉你在自行决定该做什么时，该去看什么。**
> **这些决策始终是情境性的（contextual）：它们取决于你是谁、你团队的性质、你的应用、你的工具链、你的公司、你的客户、外部世界——数量大得惊人的因素，有些重大，有些琐碎。没有任何固定的、静态的计划能在这种不确定性中存活。**

#### So What Do We Do?（p261）—— 原书给出的"敏捷配方"

**没人能告诉你该做什么。但我们认为我们能告诉你一些关于"你以什么精神去做"的东西。这一切归结为你如何应对不确定性。宣言建议你通过收集反馈并对反馈采取行动来做到这一点。于是这是我们以敏捷方式工作的配方：**

1. **Work out where you are.**（搞清楚你在哪儿。）
2. **Make the smallest meaningful step towards where you want to be.**（朝你想去的地方，迈出**最小的有意义的一步**。）
3. **Evaluate where you end up, and fix anything you broke.**（评估你最终到了哪儿，并修好你弄坏的任何东西。）

**重复这些步骤直到完成。并且在一切事情的每个层面上递归地使用它们。**

> [!note] 核心考点：这个循环在最低层面也适用（原书的变量命名例子，p261）
> ```javascript
> // 现在我的代码需要拿到账户所有者。
> let user = accountOwner(accountID);
> // 嗯……user 是个没用的名字。我把它改成 owner。
> let owner = accountOwner(accountID);
> // 但现在感觉有点冗余。我在这儿到底想做什么？故事说我要给这个人发一封邮件，所以我需要找到他们的电子邮件地址。也许我根本不需要整个账户所有者。
> let email = emailOfAccountOwner(accountID);
> ```
> **通过在非常低的层面（一个变量的命名）应用反馈循环，我们实际上改善了整个系统的设计，减少了这段代码与处理账户的那段代码之间的耦合。**
> （这是 Tip 74 Name Well; Rename When Needed 与 **ETC 原则** 的完美合流。）

**这个反馈循环也适用于项目的最高层面**：我们一些最成功的工作，发生在我们**开始着手一个客户的需求、迈出一步、然后意识到我们正要做的事根本不必要——最好的解决方案甚至不涉及软件**的时候。

**这个循环适用于单个项目范围之外**：**团队应该把它用来审视自己的流程、以及流程运行得有多好。一个不持续对自己的流程做实验的团队，不是一个敏捷团队。**

#### And This Drives Design（p262）

> [!note] 这是把"敏捷"与全书第 2 章的 ETC 原则接上的一段，务必记住
> 在 Topic 8 The Essence of Good Design（p28）里我们断言：**衡量设计的标准，是该设计的结果有多容易改变——好的设计产出的东西比坏的设计更容易改变。**
> **而这段关于敏捷的讨论解释了为什么会是这样。**
>
> **你做一个改动，然后发现你不喜欢它。我们清单里的第 3 步说，我们必须能够修好我们弄坏的东西。为了让我们的反馈循环高效，这个修复必须尽可能无痛。如果不是，我们就会被诱惑去耸耸肩把它留着不修。**
> （我们在 Topic 3 Software Entropy, p6 讨论这个效应。）
> **为了让整个"敏捷"这件事运转起来，我们需要实践良好的设计，因为好的设计让事物容易改变。而如果它容易改变，我们就能在每个层面上毫无犹豫地进行调整。**
>
> **那就是敏捷。**

#### Related Sections Include（p262）

Topic 27 Don't Outrun Your Headlights（p125）· Topic 40 Refactoring（p209）· Topic 50 Coconuts Don't Cut It（p270）

#### Challenges（p262）

| Challenge | 思路拆解 |
|---|---|
| **这个简单的反馈循环不只是给软件用的。想想你最近做过的其他决定。它们中有没有哪些可以通过思考"如果事情没把你带向你正要去的方向，你怎么能撤销它们"而得到改进？你能想到通过收集并对反馈采取行动来改进你所做之事的方法吗？** | 两问：① **可逆性（reversibility）**——呼应 Topic 11 Reversibility（p47）；② **反馈**——呼应本 Topic。**注意这两个概念的差别**：可逆性降低"错了"的代价，反馈降低"错下去"的概率。好的决策同时具备两者。 |

## 第 9 章 Pragmatic Projects（p263）

> [!tip] 本章定位
> 最后一章把视角从"个人/编码"抬到"项目级"：团队怎么组、方法论怎么用（以及怎么别用错）、项目基础设施的三条腿、怎么让用户惊喜、以及最后的职业 pride。全章 5 个 Topic（49-53），Tip 84-97。

**本章导语（p263）**：随着项目启动，我们需要从个人哲学与编码的问题移开，去谈更大的、项目规模的问题。**我们不打算深入项目管理的细节**，但我们会谈少数几个能成就或毁掉任何项目的关键领域。

| 问题 | 去向 |
|---|---|
| 一旦有多于一个人参与项目，你就需要**建立一些基本规则**并相应地分派项目的各部分 | Topic 49 **Pragmatic Teams** |
| 软件开发方法的目的是**帮助人们一起工作**。你和你的团队在做对你们有效的事，还是仅仅在投资那些琐碎的表面工件、而没有得到你应得的真实收益？ | Topic 50 **Coconuts Don't Cut It** |
| 当然，如果你不能持续可靠地交付软件，那些都不重要。那正是**版本控制、测试、自动化**这个神奇三重奏的基础 | Topic 51 **Pragmatic Starter Kit** |
| 归根结底，成功在旁观者眼中——项目的赞助者。**对成功的感知才是算数的** | Topic 52 **Delight Your Users** |
| 本书的最后一条 Tip 是其余所有 Tip 的直接结果 | Topic 53 **Pride and Prejudice** |

### Topic 49：Pragmatic Teams（p264）

**题记**（*The Washington Post Magazine*, June 9, 1985）：
> At Group L, Stoffel oversees six first-rate programmers, a managerial challenge roughly comparable to herding cats.

**即使在 1985 年，"放猫"这个笑话也已经老掉牙了。到世纪之交本书第 1 版时，它简直古老。然而它一直存在，因为它有真实的内核。程序员有点像猫：聪明、意志坚强、有主见、独立，而且经常被网络所崇拜。**

> [!note] 核心问题与答案
> 到目前为止，本书考察的是帮助**个人**成为更好程序员的实用技术。**这些方法对团队也能起作用吗——哪怕是由意志坚强、独立的人组成的团队？**
> **答案是响亮的"能！"** 作为一个务实个体是有好处的，**但如果这个个体是在一个务实的团队里工作，这些好处会成倍地放大。**

**什么才算一个团队？**

> [!note] 团队的定义（尖锐且好记）
> 在我们看来，**一个团队是一个小的、大体稳定的、属于它自己的实体。**
> - **五十个人不是一个团队，他们是一群乌合之众（a horde）。**
> - **那些成员不断被拉去干别的任务、彼此谁也不认识的小组，也不是团队——他们只是在雨中临时共用一个公交站的陌生人。**
>
> **一个务实的团队是小的，大约 10-12 人以下。成员很少进出。每个人都彼此熟悉、互相信任、互相依赖。**
>
> 原书脚注（用 Big-O 解释为什么）：**随着团队规模增长，沟通路径以 O(n²) 的速率增长**，其中 n 是团队成员数。**在更大的团队上，沟通开始崩溃并变得无效。**（呼应第 7 章 Topic 39 **Big-O**。）

#### Tip 84：Maintain Small, Stable Teams（p264）

> **Tip 84：Maintain Small, Stable Teams**

> 在本节我们会简要看看实用技术如何能被应用到团队整体上。**这些笔记只是一个开始。一旦你有一群务实的开发者在一个赋能的环境里工作，他们会很快发展并精炼出对他们有效的、自己的团队动力机制。**
> 让我们把前面的一些章节用团队的语言重述一遍。

#### No Broken Windows（p265）

**质量是一个团队问题。**

> [!warning] 易错点：把最勤勉的开发者丢进一个不在乎的团队
> **最勤勉的开发者被放在一个根本不在乎的团队里，会发现很难维持修复那些小毛病所需的热情。如果团队还积极劝阻该开发者花时间做这些修复，问题会进一步恶化。**
>
> **团队作为一个整体不应该容忍破窗**——那些没人修的小瑕疵。**团队必须承担起产品质量的责任**，支持那些理解我们在 Topic 3 Software Entropy（p6）描述的"无破窗"哲学的开发者，并鼓励那些还没发现它的人。
>
> **有些团队方法论有一个"质量官（quality officer）"——团队把交付物质量的责任委托给某人。这显然是荒谬的：质量只能来自所有团队成员的individual贡献。质量是内建的，不是外挂的（Quality is built in, not bolted on）。**

#### Boiled Frogs（p265）

还记得 Topic 4 Stone Soup and Boiled Frogs（p8）里那个平底锅里的寓言青蛙吗？**它没注意到环境的逐渐变化，最后被煮了。同样的事也会发生在不警觉的个人身上。在项目开发的热度中，很难盯住你的整体环境。**

> [!note] 团队比个人更容易被煮
> **团队作为一个整体被煮则更容易。人们假定别人在处理某个问题，或者假定团队领导一定批准了你的用户正在请求的某个变更。即使是最善意的团队，也可能对项目中的重大变化浑然不觉。**
>
> **与之斗争。鼓励每个人主动监控环境的变化。保持清醒和警觉，注意扩大的范围、缩短的时间尺度、增加的功能、新的环境——任何不在最初理解中的东西。对新需求保留指标（Keep metrics on new requirements）。**
> **团队不必当场拒绝变更——你只需要意识到它们正在发生。否则，在热水里的就是你了。**
>
> 原书脚注：**就此而言，burnup chart（燃起图）比更常见的 burndown chart（燃尽图）更好。用燃起图，你能清楚地看到新增的功能如何移动了球门柱。**

#### Schedule Your Knowledge Portfolio（p266）

在 Topic 6 Your Knowledge Portfolio（p13）里我们看了你应该如何在自己的时间里投资你的个人知识组合。**想要成功的团队也需要考虑他们的知识与技能投资。**

> **如果你的团队对改进和创新是认真的，你需要把它排进日程。试图"在有空的时候"把事情做了，意味着它们永远不会发生。**
> **无论你用的是哪种 backlog、任务列表或流程，不要只把它留给功能开发。团队的工作不止是新功能。**

原书列出的**非功能类工作**示例：

| 类别 | 说明 |
|---|---|
| **Old Systems Maintenance** | 虽然我们喜欢做闪亮的新系统，**但很可能有需要在旧系统上做的维护工作**。我们见过有些团队试图把这些工作塞到角落里。**如果团队被委任做这些任务，那就真的去做。** |
| **Process Reflection and Refinement** | **持续改进只有在你花时间环顾四周、弄清什么管用什么不管用、然后做出改变时才会发生**（见 Topic 48 The Essence of Agility, p259）。**太多团队忙于舀水，以至于没时间去补漏。把它排进日程。修好它。** |
| **New tech experiments** | **不要仅仅因为"大家都在做"，或基于你在某个会议上看到的、或网上读到的东西，就采用新技术、框架或库。用原型刻意地审查候选技术。把尝试新事物和分析结果的任务排进日程。** |
| **Learning and skill improvements** | **个人学习和提升是个很好的开始，但许多技能在团队范围内传播时更有效。计划去做它，无论是非正式的 brown-bag lunch（自带午餐分享会）还是更正式的培训课程** |

#### Tip 85：Schedule It to Make It Happen（p266）

> **Tip 85：Schedule It to Make It Happen**

#### Communicate Team Presence（p267）

> 显然，团队里的开发者必须彼此交谈。我们在 Topic 7 Communicate!（p19）给了一些促进这一点的建议。然而，**很容易忘记：团队本身在组织内部也有一个"存在感（presence）"。团队作为一个实体，需要清晰地与外部世界沟通。**

| 最差的团队 | 最好的团队 |
|---|---|
| **对外部显得阴沉（sullen）和寡言（reticent）** | **有鲜明的个性** |
| **开的会没有结构，没人想说话** | **人们期待与他们的会议，因为他们知道会看到一场准备充分的、让每个人都感觉良好的"演出"** |
| **他们的邮件和项目文档一团糟：没有两份长得一样，每一份都用不同的术语** | **他们产出的文档清晰、准确、一致。团队用一个声音说话。他们甚至可能有幽默感** |

> [!info] 原书脚注：一个声音 ≠ 内部不许吵
> **"The team speaks with one voice—externally. Internally, we strongly encourage lively, robust debate. Good developers tend to be passionate about their work."**
> （团队用一个声音说话——**对外**。**对内**，我们强烈鼓励热烈的、有力的辩论。好的开发者往往对他们的工作充满激情。）

> [!tip] 一个简单营销技巧：给团队做品牌
> **有一个简单的营销技巧能帮助团队作为一个整体去沟通：生成一个品牌（generate a brand）。**
> **当你启动一个项目时，给它起个名字，理想情况下是某种离谱的（off-the-wall）名字。**（过去，我们用诸如**捕食绵羊的杀手鹦鹉、视错觉、沙鼠、卡通角色、神话城市**之类的东西给项目命名。）
> **花 30 分钟想出一个古怪的 logo，然后用它。在与人交谈时大量使用你团队的名字。**
> **这听起来很傻，但它给了你的团队一个可以建设的身份（identity），也给了世界某种可记忆的东西来与你的工作关联。**
> （呼应 Topic 44 Naming Things 里的 "The Exception That Proves the Rule"：项目/团队名可以卖萌，代码名不行。）

#### Don't Repeat Yourselves（p267-268）

在 Topic 9 DRY（p30）里我们谈了消除团队成员之间重复工作的困难。**这种重复导致浪费的精力，并可能造成维护噩梦。这类团队里常见"烟囱管（stovepipe）"或"筒仓式（siloed）"系统，共享很少，而重复的功能很多。**

> [!note] 核心考点：团队级的 DRY 靠"无摩擦沟通"
> **良好的沟通是避免这些问题的关键。而所谓"良好"，我们指的是即时的（instant）和无摩擦的（frictionless）。**
> - **你应该能够向团队成员提一个问题，并得到一个或多或少的即时回复。** 如果团队在同一地点，这可能简单到从格子间墙上或走廊那头探个头。对远程团队，你可能得依赖消息应用或其他电子手段。
> - **如果你必须等一周的团队会议才能问你的问题或分享你的状态，那是相当大的摩擦。**
> - **无摩擦意味着：提问、分享你的进展、你的问题、你的洞见和学习，以及保持对队友在做什么的觉知，都是容易的、低仪式感的。**
>
> **保持觉知以保持 DRY（Maintain awareness to stay DRY）。**

#### Team Tracer Bullets（p268）

一个项目团队必须在项目的不同领域完成许多不同的任务，触及很多不同的技术。**理解需求、设计架构、为前端和服务器编码、测试**——全都得发生。**但一个常见的误解是：这些活动和任务可以分离地、隔离地发生。它们不能。**

> [!note] 核心考点：角色 specialization 制造 gate 和 handoff
> **有些方法论主张团队内各种不同角色和头衔，或者干脆创建独立的专业化团队。但那种做法的问题在于：它引入了闸门（gates）和交接（handoffs）。**
> **现在，不再是团队到部署的平滑流动，你有了人为的闸门——工作在那里停下。必须等待被接受的交接。审批。文书工作。**
> **精益（Lean）的人把这称为浪费（waste），并努力主动消除它。**
>
> **所有这些不同的角色和活动，实际上是同一个问题的不同视图，人为地分离它们会造成一大堆麻烦。**
> 例如：**与其代码的真实用户隔着两三层程序员，不太可能意识到他们的工作被使用的语境。他们将无法做出有依据的决策。**

**解法**：

- 有了 **曳光弹**，我们推荐开发**单独的、端到端穿过整个系统的功能**，无论最初多么小和有限。
- **这意味着你需要团队内具备做这件事的全部技能**：前端、UI/UX、服务器、DBA、QA 等等，**全都彼此舒服且习惯一起工作**。
- 用曳光弹方法，**你可以非常快地实现非常小的功能块，并就你的团队沟通和交付得有多好获得即时反馈。**
- **这创造了一个环境：你可以在其中快速、容易地做出改变，并调整你的团队和流程。**

#### Tip 86：Organize Fully Functional Teams（p268）

> **Tip 86：Organize Fully Functional Teams**
> **Build teams so you can build code end-to-end, incrementally and iteratively.**
> （组建团队，使你能够端到端、增量地、迭代地构建代码。）

#### Automation（p269）

**一个既确保一致性又确保准确性的好方法，是把团队做的每件事都自动化。**

| 反问 | 含义 |
|---|---|
| 为什么要费力地纠结代码格式标准，而**你的编辑器或 IDE 可以自动为你做**？ | 格式 → 工具 |
| 为什么要手工测试，而**持续构建可以自动跑测试**？ | 测试 → CI |
| 为什么要手工部署，而**自动化可以每次都以同样的方式、可重复地、可靠地做**？ | 部署 → 自动化 |

**自动化是每个项目团队的一个基本组成部分。确保团队具备工具构建的技能**，以构建和部署那些自动化项目开发与生产部署的工具。

#### Know When to Stop Adding Paint（p269）

**记住：团队是由个体组成的。给每个成员以他们自己的方式发光的能力。给他们刚好足够的结构来支撑他们、并确保项目交付价值。然后——就像 *Good-Enough Software* 里那位画家一样——抵制住再加一层漆的诱惑。**

#### Related Sections Include（p269）

Topic 2 The Cat Ate My Source Code（p3）· Topic 7 Communicate!（p19）· Topic 12 Tracer Bullets（p50）· Topic 19 Version Control（p84）· Topic 50 Coconuts Don't Cut It（p270）· Topic 51 Pragmatic Starter Kit（p273）

#### Challenges（p269）

| # | Challenge | 思路拆解 |
|---|---|---|
| 1 | **在软件开发领域之外找找成功的团队。是什么让他们成功？他们使用了本节讨论的任何流程吗？** | 用来检验"这些原则是团队通用的还是软件特有的"。**预期发现**：小团队 + 稳定成员 + 无摩擦沟通 + 事后回顾（retrospective），在**外科手术团队、消防队、爵士乐队、厨房班组**里都能找到对应物。 |
| 2 | **下次你启动一个项目时，试着说服人们给它做品牌。给你的组织时间去习惯这个想法，然后做一次快速审计，看看它带来了什么不同——团队内部和外部。** | 与"Communicate Team Presence"直接对应。审计维度建议：**别人是否能说出你的团队在做什么？会议邀请是否被期待？文档术语是否一致？** |
| 3 | **你可能曾被给过这样的题："4 个工人挖一条沟要 6 小时，8 个工人要多久？"但在现实中，如果这些工人是在写代码，什么因素会影响答案？在多少种情境下时间真的被缩短了？** | 这是 **人月神话** 的核心。**影响因素**：沟通路径 O(n²)、新人上手成本（ramp-up）、任务可分解性、领域知识稀缺、代码冲突/合并、以及"没有银弹"的本质复杂度。**在很多情境下时间不但没缩短，反而变长。** |
| 4 | **读 Frederick Brooks 的《The Mythical Man Month》[Bro96]。想拿额外学分，就买两本，这样你能以两倍速度读它。** | 书里的玩笑（买两本不能真的让你读得快一倍）——**这本身就是"向项目加人不能线性加速"的一个幽默自指**。 |

---

### Topic 50：Coconuts Don't Cut It（p270）

#### 货物崇拜（cargo cult）的故事（p270）

> [!note] 原书完整故事（务必记住，这是本章的母题）
> **岛上的原住民此前从未见过飞机，也从未见过这些陌生人这样的人。作为使用他们土地的回报，陌生人在一条"跑道"上提供了整天飞进飞出的机械鸟，给他们岛上的家园带来了难以置信的物质财富。陌生人提到一些关于战争和战斗的事。有一天，一切都结束了，他们全都离开了，带走了他们那些奇异的财富。**
> **岛民急于恢复他们的好运，用当地材料——藤蔓、椰子壳、棕榈叶之类——重建了一个机场、控制塔和设备的仿制品。但不知为何，即使他们把一切都摆到位了，飞机并没有来。**
> **他们模仿了形式，但没有模仿内容。人类学家把这称为 cargo cult（货物崇拜）。**
>
> **太多时候，我们就是那些岛民。**

> [!warning] 易错点：投资表面工件，指望吸引底层的魔法
> **落入货物崇拜陷阱是容易且诱人的：通过投资并搭建那些容易看见的工件，你希望能招来底层的、起作用的魔法。但就像美拉尼西亚最初的货物崇拜一样，一个椰子壳做的假机场不能替代真东西。**

**原书亲历的 Scrum 反例**（p270）：
> 例如，我们亲眼见过声称在用 Scrum 的团队。但仔细一看，结果是**他们每周做一次每日站会**，**四周的迭代经常变成六周或八周**。他们觉得这没问题，因为**他们在用一个流行的"敏捷"排期工具**。
> **他们只投资了表面的工件——而且即便如此，往往也只是名义上的，就好像"站会"或"迭代"是某种给迷信者的咒语。**
> **不出所料，他们也没能招来真正的魔法。**

#### Context Matters（p271）

**你或你的团队掉进这个陷阱了吗？问自己**：

| 问题 |
|---|
| **你到底为什么在用那个特定的开发方法？** |
| **或者那个框架？** |
| **或者那个测试技术？** |
| **它真的适合手头这份工作吗？** |
| **它对你有效吗？** |
| **还是仅仅因为某个最新的互联网成功故事在用，所以被采用了？** |

> [!note] 原书对"照抄大厂"的批评（p271）
> **现在有一股潮流，去采用 Spotify、Netflix、Stripe、GitLab 等成功公司的政策和流程。每一家都有自己对软件开发和管理的独特理解。但考虑一下语境：你处在同一个市场吗？有同样的约束和机会、相似的专长和组织规模、相似的管理、相似的文化吗？相似的用户基础和需求吗？**
> **别上当。特定的工件、表面结构、政策、流程和方法是不够的。**

#### Tip 87：Do What Works, Not What's Fashionable（p271）

> **Tip 87：Do What Works, Not What's Fashionable**

**你如何知道"什么管用"？你依靠那个最基本的 Pragmatic 技术：**

> **Try it.（试一试。）**
>
> **用一个小团队或一组团队试点这个想法。保留那些似乎运作良好的好部分，把其余的当作浪费或开销丢掉。**
> **没有人会因为你的组织运作方式与 Spotify 或 Netflix 不同而给你的组织降级——因为即使他们在成长期间，也没有遵循他们现在的流程。**
> **而多年以后，随着那些公司成熟、转向、继续繁荣，他们又会做些不同的事情。**
> **那才是他们成功的真正秘密。**

> [!note] "Be Like Them!" 边栏（p272，原书原样）
> **We frequently hear software development leaders tell their staff, "We should operate like Netflix" (or one of these other leading companies). Of course you could do that.**
> **First, get yourself a few hundred thousand servers and tens of millions of users...**
> （我们经常听到软件开发领导者对员工说"我们应该像 Netflix 那样运作"……当然你可以那么做。**首先，给自己弄几十万台服务器和几千万用户……**）

#### One Size Fits No One Well（p271-272）

> [!note] 核心论断
> **软件开发方法学的目的是帮助人们一起工作。正如我们在 *The Essence of Agility* 里讨论的，开发软件时没有任何单一的计划可以让你遵循——尤其不是某个别人在另一家公司想出来的计划。**
>
> **许多认证项目实际上甚至更糟：它们的前提是学生能够记住并遵循规则。但那不是你想要的。你需要的是超越既有规则、并利用有利可能性的能力。**
> **那是一种与"但是 Scrum/Lean/Kanban/XP/agile 就是这么做的……"非常不同的心态。**
>
> **相反，你想要从任何特定方法学里取出最好的部分，并改造它们以供使用。没有一种尺寸适合所有人，而当前的方法远非完备，所以你需要看的不止是一种流行方法。**

**例子**：**Scrum 定义了一些项目管理实践，但 Scrum 本身在团队的技术层面、以及领导层的投资组合/治理层面，提供的指导都不够。那你从哪儿开始？**

#### The Real Goal（p272-273）

> [!note] 核心考点：目标不是"做 Scrum"，而是"能随时交付"
> **当然，目标不是"做 Scrum"、"做 agile"、"做 Lean"或什么别的。**
> **目标是处于这样一个位置：能够交付可工作的软件，在用户需要的那一刻给他们带来某些新能力。不是几周、几个月或几年后，而是现在。**
> **对许多团队和组织来说，持续交付感觉像一个高远、不可及的目标，特别是当你被一个把交付限制在几个月甚至几周的流程所拖累时。但就像任何目标一样，关键是持续朝正确的方向瞄准。**

**原书的交付周期演进图（p272，文字还原）**：

```
Years ──→ Months ──→ Weeks ──→ (Daily) ──→ Hours / On demand
   多月至年级迭代          固定短迭代            持续交付
     (Waterfall)            (Scrum)         (Continuous Delivery)
```

> **如果你按年交付，试着把周期缩短到月。从月，把它砍到周。从四周的 sprint，试两周。从两周的 sprint，试一周。然后每天。最后，按需（on demand）。**
> **注意：能够按需交付，并不意味着你被迫在每天的每一分钟都交付。你在用户需要它时、在这样做有商业意义时交付。**

#### Tip 88：Deliver When Users Need It（p273）

> **Tip 88：Deliver When Users Need It**

**为了转向这种持续开发的风格，你需要一个坚如磐石的基础设施**，我们在下一个 Topic —— *Pragmatic Starter Kit* 里讨论它。

- **你在版本控制系统的主干（main trunk）里做开发，而不是在分支里**，并使用诸如 **feature switches（特性开关）** 之类的技术，把测试特性选择性地推给用户。
- **一旦你的基础设施就绪，你需要决定如何组织工作。**
  - **新手也许想从**用 **Scrum** 做项目管理、加上来自 **eXtreme Programming (XP)** 的技术实践**开始**。
  - **更有纪律和经验的团队也许会看向 Kanban 和精益技术**，既用于团队，也许也用于更大的治理问题。
- **但别听我们的，自己去调查并尝试这些方法。不过要小心别做过头。对任何特定方法学过度投资，会让你对替代方案视而不见。你习惯了它。很快，很难再看到别的路。你已经钙化（calcified）了，现在你再也无法快速适应了。**

> **Might as well be using coconuts.（那还不如用椰子呢。）**

#### Related Sections Include（p273）

Topic 12 Tracer Bullets（p50）· Topic 27 Don't Outrun Your Headlights（p125）· Topic 48 The Essence of Agility（p259）· Topic 49 Pragmatic Teams（p264）· Topic 51 Pragmatic Starter Kit（p273）

---

### Topic 51：Pragmatic Starter Kit（p273）

**题记**（Alfred North Whitehead）：
> Civilization advances by extending the number of important operations we can perform without thinking.
> （文明通过扩展我们无需思考就能完成的重要操作的数量而进步。）

> [!note] 福特 Model-T 的类比（p273）
> 在汽车还是新奇事物的年代，**启动一辆福特 Model-T 的说明书有超过两页长**。而现代汽车，**你只需按一个按钮——启动程序是自动的、傻瓜式的**。一个照着说明书列表操作的人可能会淹了发动机（flood the engine），但**自动启动器不会**。
>
> **虽然软件开发仍然是一个处在 Model-T 阶段的行业，但我们承受不起为某个常见操作一遍又一遍地走两页说明书。无论是构建与发布流程、测试、项目文书，还是项目上任何其他重复性任务，它都必须是自动的、并且可在任何有能力的机器上重复的。**
>
> 此外，**我们想确保项目上的一致性（consistency）和可重复性（repeatability）。手工流程把一致性交给运气；可重复性得不到保证，尤其是当流程的某些方面可以被不同的人做不同解释时。**

#### 三条腿（p274）

> [!note] 核心考点：Pragmatic Starter Kit 的三个组成部分
> 在写完《The Pragmatic Programmer》第 1 版后，我们想创作更多帮助团队开发软件的书。我们想应该从头开始：**无论方法论、语言或技术栈如何，每个团队都需要的最基础、最重要的元素是什么？**
> 于是 **Pragmatic Starter Kit** 的想法诞生了，涵盖这三个关键且相互关联的主题：
>
> 1. **Version Control**（版本控制）
> 2. **Regression Testing**（回归测试）
> 3. **Full Automation**（全面自动化）
>
> **这是支撑每个项目的三条腿。**

#### Drive with Version Control（p274）

正如我们在 *Version Control* 里所说，**你想把构建项目所需的一切都置于版本控制之下。这个想法在项目本身的语境中变得更加重要。**

- 首先，**它允许构建机器是短暂的（ephemeral）**。不再是办公室角落里那台神圣的、吱呀作响、没人敢碰的机器，**构建机器和/或集群在云中作为 spot instances 按需创建。**
- **部署配置也在版本控制之下，所以发布到生产可以被自动处理。**
- **而这就是重要的部分：在项目层面，版本控制驱动构建和发布流程。**

#### Tip 89：Use Version Control to Drive Builds, Tests, and Releases（p274）

> **Tip 89：Use Version Control to Drive Builds, Tests, and Releases**

- 也就是说，**构建、测试和部署都是通过对版本控制的 commit 或 push 来触发的**，并**在云中的容器里构建**。
- **发布到 staging 或 production 是通过在你的版本控制系统里使用一个 tag 来指定的。**
- **于是发布变成日常生活中一个低得多的仪式感的部分——真正的持续交付，不绑定于任何一台构建机器或某个开发者的机器。**

#### Ruthless and Continuous Testing（p275）

> [!note] 核心考点：多数开发者"温柔地"测试
> **许多开发者温柔地测试（test gently），下意识地知道代码会在哪里坏，并且避开那些弱点。Pragmatic Programmers 不一样。我们被驱使着现在就找出我们的 bug，这样我们就不必忍受别人以后找出我们的 bug 时的那种羞耻。**

**捕鱼的比喻**（p275，原书完整）：

> [!note] 找 bug 有点像用网捕鱼
> 我们用**细密的、小网眼的网（单元测试）**去抓**小鱼（minnows）**，用**大的、粗网眼的网（集成测试）**去抓**杀手鲨鱼（killer sharks）**。
> **有时鱼会逃脱，所以我们补上任何我们发现的洞**，希望能抓住我们项目池子里游动的、越来越滑的缺陷。

#### Tip 90：Test Early, Test Often, Test Automatically（p275）

> **Tip 90：Test Early, Test Often, Test Automatically**

- **我们想在有代码的那一刻就开始测试。那些小鱼有个讨厌的习惯：很快变成巨大的、吃人的鲨鱼，而抓一条鲨鱼要难得多。**
- 所以我们写单元测试。**很多单元测试。**
- **事实上，一个好的项目很可能有比生产代码更多的测试代码。**
- **产出这些测试代码所花的时间是值得的。从长远看它最终便宜得多，而且你真的有机会产出一个缺陷接近于零的产品。**
- 此外，**知道你已经通过了测试，会给你高度的信心：某块代码"完成了"。**

#### Tip 91：Coding Ain't Done 'Til All the Tests Run（p275）

> **Tip 91：Coding Ain't Done 'Til All the Tests Run**

- **自动构建运行所有可用的测试。重要的是要以"真实地测"为目标**——换句话说，**测试环境应该与生产环境紧密匹配。任何缝隙都是 bug 滋生之处。**
- 构建可能涵盖几大类软件测试：**单元测试；集成测试；验证与确认（validation and verification）；性能测试。**（原书说明：这份清单绝不完备，一些专门的项目还需要各种其他类型的测试。但它给了我们一个好的起点。）

**四类测试**（p275-276）：

| 类型 | 说明 |
|---|---|
| **Unit Testing** | **单元测试是执行一个模块的代码**（我们在 Topic 41 Test to Code, p214 覆盖了这一点）。**单元测试是我们本节要讨论的所有其他测试形式的基础。如果部件本身不能工作，它们大概也不会很好地协同工作。你正在使用的所有模块都必须先通过它们自己的单元测试，你才能继续。** 一旦所有相关模块都通过了各自的测试，你就准备好进入下一阶段：你需要测试所有模块如何在整个系统中使用和交互 |
| **Integration Testing** | **集成测试表明构成项目的主要子系统能够工作并彼此配合良好。有了良好的契约并经过充分测试，任何集成问题都能被轻易发现。否则，集成就会成为 bug 的肥沃滋生地。事实上，它经常是系统中最大的单一 bug 来源。** **集成测试实际上只是我们描述过的单元测试的延伸——你只是在测试整个子系统如何遵守它们的契约** |
| **Validation and Verification** | **一旦你有了一个可执行的用户界面或原型，你就需要回答一个极为重要的问题：用户告诉了你他们想要什么，但那是他们需要的吗？** **它满足系统的功能需求吗？这也需要被测试。一个回答了错误问题的无 bug 系统，不是很有用。** **要意识到最终用户的访问模式，以及它们与开发者测试数据有何不同**（例子见 p90 关于 brush strokes 的故事） |
| **Performance Testing** | **性能测试或压力测试也可能是项目的重要方面。问自己：软件在真实世界条件下是否满足性能需求——以预期的用户数、连接数、或每秒事务数。它是可扩展的吗？** **对某些应用，你可能需要专门的测试硬件或软件来真实地模拟负载** |

#### Testing the Tests（p277）

> [!note] 核心考点
> **因为我们写不出完美的软件，所以我们也写不出完美的测试软件。我们需要测试那些测试。**
> **把我们的测试套件集想象成一套精心设计的安防系统，被设计成当一个 bug 出现时发出警报。有什么比试着闯进去更好的方式来测试一套安防系统？**
>
> **在你写了一个检测某个特定 bug 的测试之后，故意制造那个 bug，并确认测试会报警。这确保了当那个 bug 真的发生时，测试会抓住它。**

#### Tip 92：Use Saboteurs to Test Your Testing（p277）

> **Tip 92：Use Saboteurs to Test Your Testing**

- **如果你对测试真的很认真，就另开一个源码树的分支，故意引入 bug，并验证测试会抓住它们。**
- **在更高层面，你可以使用类似 Netflix 的 Chaos Monkey 的东西**（https://netflix.github.io/chaosmonkey）**来扰乱（即"杀死"）服务，并测试你的应用的韧性（resilience）。**
- **写测试时，确保警报在该响的时候响。**

#### Testing Thoroughly（p277）

一旦你确信你的测试是正确的、并且能找出你制造的 bug，**你怎么知道你是否已经把代码库测得足够彻底？**

> [!note] 短答案是"你不知道"，而且你永远不会知道
> 你也许会去看**覆盖率分析工具**——它们在测试期间监视你的代码，并记录哪些代码行被执行过、哪些没有。**这些工具能帮你对测试的全面程度有个大概感觉，但别指望看到 100% 覆盖率。**
> （原书脚注引用 *Mythical Unit Test Coverage* [ADSS18] ——一篇关于测试覆盖率与缺陷相关性的有趣研究。）

**关键论证：状态 ≠ 代码行**（p277-278，原书完整例子）：

```c
int test(int a, int b) {
  return a / (a + b);
}
```

> [!warning] 易错点：100% 行覆盖率 ≠ 测过所有状态
> **即使你碰巧执行到了每一行代码，那也不是全部图景。重要的是你的程序可能具有的状态（states）的数量。状态不等价于代码行。**
> 例如，假设你有一个函数接受两个整数，每个可以是 0 到 999 之间的数：
> **理论上，这个三行函数有 1,000,000 个逻辑状态，其中 999,999 个会正确工作，而有一个不会（当 a + b 等于零时）。**
> **仅仅知道你执行了这一行代码，并不能告诉你这一点——你需要识别出程序的所有可能状态。**
> **不幸的是，一般来说这是一个非常难的问题。难到"在你解决它之前，太阳会变成一块又冷又硬的石头"。**

#### Tip 93：Test State Coverage, Not Code Coverage（p278）

> **Tip 93：Test State Coverage, Not Code Coverage**

**探索你的代码如何处理意外状态的一个好方法是让计算机生成那些状态**——**使用属性测试技术，根据被测代码的契约和不变式生成测试数据**（详见 Topic 42 Property-Based Testing, p224）。

#### Tightening the Net（p278）

> [!note] 核心考点：测试中最重要的单一概念
> 最后，我们想揭示测试中**最重要的单一概念**。它是个显然的概念，几乎每本教科书都说要这么做。**但出于某种原因，大多数项目仍然不这么做。**
>
> **如果一个 bug 溜过了既有测试的网，你需要加一个新的测试，以便下次抓住它。**

#### Tip 94：Find Bugs Once（p278）

> **Tip 94：Find Bugs Once**

> **一旦一个人类测试者找到了一个 bug，那应该是人类测试者最后一次找到那个 bug。**
> **自动化测试应该从那时起被修改，以检查那个特定的 bug——每一次，没有例外，无论多么微不足道，也无论开发者多么抱怨并说"哦，那再也不会发生了"。**
> **因为它会再发生。而我们只是没有时间去追逐那些自动化测试本可以为我们找到的 bug。我们得把时间花在写新代码上——以及新的 bug 上。**

#### Full Automation（p278-279）

正如我们在本节开头所说，**现代开发依赖脚本化的、自动的流程。无论你用的是像带 rsync 和 ssh 的 shell 脚本那样简单的东西，还是像 Ansible、Puppet、Chef 或 Salt 这样功能齐全的解决方案，就是不要依赖任何人工干预。**

> [!note] 原书亲历的惨案（p279）
> 从前，我们在一个客户现场，**所有开发者都在用同一个 IDE。他们的系统管理员给每个开发者一套安装 IDE 附加包的说明。这些说明写满了好多页——满页的"点这里、滚到那里、拖这个、双击那个，然后再来一遍"。**
> **不出所料，每个开发者的机器都被装得略有不同。当不同的开发者运行同样的代码时，应用的行为出现了微妙的差异。bug 会出现在一台机器上而不出现在别的机器上。追查任何一个组件的版本差异，通常会揭示出一个惊喜。**

#### Tip 95：Don't Use Manual Procedures（p279）

> **Tip 95：Don't Use Manual Procedures**

- **人就是不如计算机可重复。我们也不该期望他们如此。**
- **一个 shell 脚本或程序会一遍又一遍地执行同样的指令、以同样的顺序。它本身也在版本控制之下，所以你也能随时间审视构建/发布流程的变更（"但它以前是能工作的……"）。**
- **一切都依赖自动化。除非构建是完全自动的，否则你无法在一台匿名的云服务器上构建这个项目。如果有手工步骤介入，你就无法自动部署。**
- **而一旦你引入了手工步骤（"就这一步……"），你就打破了一扇非常大的窗户。**
  （原书脚注：**"Always remember Software Entropy. Always."**）

> **有了版本控制、无情的测试、全面自动化这三条腿，你的项目就有了你所需的坚实基础，这样你就能专注于难的部分：让用户惊喜。**

#### Related Sections Include（p279）

Topic 11 Reversibility（p47）· Topic 12 Tracer Bullets（p50）· Topic 17 Shell Games（p78）· Topic 19 Version Control（p84）· Topic 41 Test to Code（p214）· Topic 49 Pragmatic Teams（p264）· Topic 50 Coconuts Don't Cut It（p270）

#### Challenges（p279）

| # | Challenge | 思路拆解 |
|---|---|---|
| 1 | **你的夜间构建或持续构建是自动的，但部署到生产不是？为什么？那台服务器有什么特别的？** | 这道题在逼你给"生产是特殊的"这个信念找理由。**常见真答案**：合规/审计要求人工签核、数据库迁移无法回滚、缺乏 feature switch 所以无法灰度。**注意**：第 1、3 条通常可以用"把策略做成元数据 + 特性开关"消解，第 2 条是真的技术债。 |
| 2 | **你能完整地自动测试你的项目吗？许多团队被迫回答"不能"。为什么？是定义可接受的结果太难吗？这难道不会让向赞助者证明项目"完成"变得困难吗？** | 两问连在一起是重点：**"测不了"往往意味着"结果没被明确定义"，而"结果没被明确定义"意味着你也无法向赞助者证明"完成"。** 呼应 Tip 79 Policy Is Metadata 与 Topic 52 的"你怎么知道我们成功了"。 |
| 3 | **独立于 GUI 测试应用逻辑是否太难？这说明了 GUI 的什么？说明了耦合的什么？** | **这是一道诊断题**：如果业务逻辑离不开 GUI 才能测，说明**表示层与领域层没有分离**——**正交性** 缺失。呼应 Topic 28 Decoupling 与 Topic 41 的"可测试性降低耦合"。 |

---

### Topic 52：Delight Your Users（p280）

**题记**（Guy Kawasaki）：
> When you enchant people, your goal is not to make money from them or to get them to do what you want, but to fill them with great delight.

> [!note] 核心论断
> **我们作为开发者的目标是让用户惊喜（delight users）。这就是我们在这里的原因。不是为了挖掘他们的数据，不是为了数他们的眼球，也不是为了掏空他们的钱包。**
> **撇开那些邪恶的目标不谈，即使及时交付可工作的软件也不够。单凭这一点不会让他们惊喜。**

**用户的真实动机**：

- **你的用户并不是特别受代码驱动。相反，他们有一个需要在他们的目标和预算的语境中被解决的业务问题。**
- **他们的信念是：通过与你的团队合作，他们将能做到这一点。**
- **他们的期望与软件无关。它们甚至不隐含在他们给你的任何规格说明中**（因为那份规格说明在你的团队与他们反复迭代几轮之前，将是不完整的）。

> [!tip] 一个简单问题，用来挖出期望（p280）
> **How will you know that we've all been successful a month (or a year, or whatever) after this project is done?**
> （在这个项目完成后一个月（或一年，或随便多久），你怎么知道我们已经全都成功了？）
>
> **你很可能被答案惊到。**
> - 一个**改进产品推荐**的项目，实际上可能按**客户留存率**被评判；
> - 一个**合并两个数据库**的项目，可能按**数据质量**被评判，也可能是关于**成本节省**。
> - **但真正算数的是这些对业务价值的期望——而不仅仅是软件项目本身。软件只是达成这些目的的手段。**

**现在你已经把项目背后一些潜在的价值期望挖出来了，你可以开始思考如何针对它们交付**：

| # | 做法 |
|---|---|
| 1 | **确保团队里的每个人对这些期望完全清楚。** |
| 2 | **做决策时，思考哪条前进路径更接近那些期望。** |
| 3 | **根据这些期望批判性地分析用户需求。** **在许多项目上我们发现：那个被陈述的"需求"，事实上只是对技术能做什么的一个猜测——它实际上是一份伪装成需求文档的业余实现方案。** **如果你能证明你的建议会让项目更接近目标，不要害怕提出改变需求的建议。** |
| 4 | **在推进项目的过程中持续思考这些期望。** |

> [!note] 开发者的独特位置（p281）
> **我们发现，随着我们对领域的了解增加，我们更有能力就"还能做些什么来解决底层业务问题"提出建议。**
> **我们强烈相信：开发者由于接触一个组织的许多不同方面，常常能看到把业务的不同部分编织在一起的方法——而那些方法对各个单独的部门并不总是显然的。**

#### Tip 96：Delight Users, Don't Just Deliver Code（p281）

> **Tip 96：Delight Users, Don't Just Deliver Code**

> **如果你想让你的客户惊喜，就与他们建立一种关系，让你能主动帮助解决他们的问题。**
> **即使你的头衔可能是"Software Developer"或"Software Engineer"的某种变体，实际上它应该是"Problem Solver"。**
> **那就是我们做的事，那就是一个 Pragmatic Programmer 的本质。**
> **We solve problems.**

#### Related Sections Include（p281）

Topic 12 Tracer Bullets（p50）· Topic 13 Prototypes and Post-it Notes（p56）· Topic 45 The Requirements Pit（p244）

---

### Topic 53：Pride and Prejudice（p282）

**题记**（Jane Austen, *Pride and Prejudice*）：**You have delighted us long enough.**

**Pragmatic Programmers 不逃避责任。相反，我们乐于接受挑战，并乐于让我们的专长被人知晓。如果我们负责一个设计，或一段代码，我们做的是一份我们可以为之骄傲的工作。**

#### Tip 97：Sign Your Work（p282）

> **Tip 97：Sign Your Work**

**更早年代的工匠 proud 地在他们的作品上署名。你也应该如此。**

> [!warning] 易错点：代码所有权会变味
> **然而，项目团队仍然是由人组成的，这条规则可能造成麻烦。在某些项目上，"代码所有权"的想法会造成合作问题。**
> - **人们可能变得有领地意识（territorial），或不愿意在共同的基础组件上工作。**
> - **项目可能最终变成一堆孤立的小封地（insular little fiefdoms）。**
> - **你变得偏袒（prejudiced）自己的代码、反对你的同事。**
>
> **那不是我们想要的。你不该嫉妒地捍卫你的代码、抵御闯入者；同样地，你应该尊重别人的代码。**
> **黄金律（"Do unto others as you would have them do unto you"）以及开发者之间互相尊重的基础，是让这条 Tip 起作用的关键。**

**匿名的危害**（p282）：

> [!note] 核心考点
> **匿名，特别是在大项目上，能为邋遢、错误、懒惰和糟糕的代码提供滋生地。**
> **把自己看成只是轮子上的一个齿轮，在无休止的状态报告里产出蹩脚的借口而不是好代码，变得太容易了。**

**代码必须被拥有，但不必被个人拥有**：

- **事实上，Kent Beck 的 eXtreme Programming**（http://www.extremeprogramming.org）**推荐代码的集体所有权（communal ownership）**——**但这也要求额外的实践，比如结对编程，以防范匿名的危险。**

> [!note] 结语（原书 p283 最后一段，本书正文到此结束）
> **我们希望看到所有权的骄傲。"I wrote this, and I stand behind my work."（这是我写的，我为我的工作背书。）**
> **你的签名应该逐渐被认作质量的标志。人们看到一段代码上有你的名字，就应该期待它是扎实的、写得好的、测过的、有文档的。一份真正专业的作品。由一个专业人士写的。**
> **一个 Pragmatic Programmer。**
>
> **Thank you.**

#### Related Sections Include（p282）

（Topic 2 The Cat Ate My Source Code 在团队层面被引用；本节原书未列 Related Sections）

---

## 后记 Postface（p285）

**题记**（Eleanor Roosevelt）：
> In the long run, we shape our lives, and we shape ourselves. The process never ends until we die. And the choices we make are ultimately our own responsibility.

> [!note] 后记的定位：本书唯一一处谈"伦理"
> **在通向第 1 版的二十年里，我们参与了计算机从"一个外围的奇物"演化为"现代企业的必需品"。而在那之后的二十年里，软件已经超越了单纯的商业机器，真正地接管了世界。但这对我们到底意味着什么？**

**Brooks 的引述**（*The Mythical Man-Month* [Bro96]）：
> "The programmer, like the poet, works only slightly removed from pure thought-stuff. He builds his castles in the air, from air, creating by exertion of the imagination."
> （程序员，像诗人一样，工作在离纯粹的思想素材只有一步之遥的地方。他在空中建造他的城堡，用空气，通过想象力的施展而创造。）

- **我们从一张空白页开始，我们可以创造几乎任何我们能想象的东西。而我们创造的东西可以改变世界。**
- 从 **Twitter 帮助人们策划革命**，到**你车里那个努力让你不打滑的处理器**，到**那个意味着我们不再需要记住烦人的日常琐事的智能手机**——**我们的程序无处不在。我们的想象力无处不在。**
- **我们开发者享有难以置信的特权。我们真的在构建未来。这是非同寻常的力量。而伴随着那种力量，是非同寻常的责任。**

> [!question] 自测（原书的两个反问）
> **我们有多经常停下来思考这一点？我们有多经常——既在我们自己之间、也与更广泛的受众——讨论这意味着什么？**

#### 为什么这是"责任"而不是修辞（p285-286）

- **嵌入式设备使用的计算机数量，比笔记本、台式机和数据中心里使用的多一个数量级。**
- **这些嵌入式计算机经常控制生命攸关的系统**——从**发电厂、汽车到医疗设备**。**即使一个简单的中央供暖控制系统或家用电器，如果设计或实现得糟糕，也可能杀死某人。**
- **当你为这些设备开发时，你承担的是一份惊人的责任。**
- **许多非嵌入式系统同样既能行大善也能作大恶。**
  - **社交媒体可以促进和平的革命，也可以煽动丑陋的仇恨。**
  - **大数据可以让购物更容易，也可以摧毁你可能以为自己还拥有的任何一点隐私。**
  - **银行系统做出改变人们生活的贷款决策。**
  - **而几乎任何系统都可以被用来窥探它的用户。**
- **我们见过乌托邦式未来可能性的迹象，也见过导致噩梦般反乌托邦的意外后果的例子。这两种结果之间的差异，可能比你以为的更微妙。而这一切都在你手中。**

#### The Moral Compass（p286）

> **这种意想不到的力量的代价是警觉（vigilance）。我们的行动直接影响人。**
> **不再是车库里 8 位 CPU 上的业余程序，也不再是数据中心大型机上的孤立批处理业务流程，甚至不再只是台式 PC——我们的软件编织着现代日常生活的根本结构。**

**我们有责任对每一段我们交付的代码问自己两个问题**：

| # | 问题 | 展开 |
|---|---|---|
| **1** | **Have I protected the user?（我保护了用户吗？）** | **我是否尽了最大努力保护这段代码的用户免受伤害？** 我是否为那个简单的婴儿监视器做了应用持续安全补丁的准备？**我是否确保了无论自动中央供暖恒温器如何失效，客户仍然拥有手动控制？** **我是否只存储了我需要的数据，并对任何个人信息做了加密？**<br>**没有人是完美的；每个人都会偶尔漏掉一些东西。但如果你不能诚实地说你曾试图列出所有后果、并确保保护用户免受其害，那么当事情变糟时，你要承担一部分责任。** |
| **2** | **Would I use this myself?（我自己会用这个吗？）** | 这是一个与黄金律相关的判断：**我乐意成为这个软件的用户吗？** **我想让我的详细信息被共享吗？我想让我的行踪被提供给零售店吗？我乐意被这辆自动驾驶汽车载着吗？我做这件事舒服吗？**<br>**一些别出心裁的想法开始试探伦理行为的边界，而如果你参与了那个项目，你和赞助者一样要负责任。** |

#### Tip 98：First, Do No Harm（p286）

> **Tip 98：First, Do No Harm**

#### Tip 99：Don't Enable Scumbags（p287）

> **Tip 99：Don't Enable Scumbags**
> **无论你会用多少层间隔来合理化，有一条规则始终是真的。**

#### Imagine the Future you Want（p287）—— 全书收尾

> **这取决于你。是你的想象力、你的希望、你的关切，提供了构建未来二十年及以后的那种纯粹的思想素材。**
> **你正在为自己和你的后代构建未来。你的职责是让它成为一个我们都愿意居住的未来。**
> **识别出你正在做的违背这个理想的事，并有勇气说"不！"**
> **构想我们本可以拥有的未来，并有勇气去创造它。每天都去建造空中楼阁。**
> **我们都拥有一种了不起的生活。**

> **It's Your Life. Share it. Celebrate it. Build it. AND HAVE FUN!**

#### Tip 100：AND HAVE FUN!（p287）

> **Tip 100：AND HAVE FUN!**
> （这是全书的最后一条 Tip，与第 1 章 Topic 1 的标题 **"It's Your Life"** 首尾呼应。）

---

## 附录 A：原书参考书目 Bibliography（p289）

> [!info] 说明
> 原书 p289-291 为参考书目。以下按原书顺序完整列出（这是本书所有引用文献的清单，复习时可作为延伸阅读的索引）。

| 编号 | 文献 |
|---|---|
| **[ADSS18]** | Vard Antinyan, Jesper Derehag, Anna Sandberg, Miroslaw Staron. *Mythical Unit Test Coverage*. IEEE Software. 35:73-79, 2018.（用于 Tip 93 的覆盖率论据） |
| **[And10]** | Jackie Andrade. *What does doodling do?* Applied Cognitive Psychology. 24(1):100-106, 2010, January.（用于涂鸦/外化的科学依据） |
| **[Arm07]** | Joe Armstrong. *Programming Erlang: Software for a Concurrent World*. The Pragmatic Bookshelf, 2007.（**Actor 模型** 参考） |
| **[BR89]** | Albert J. Bernstein, Sydney Craft Rozen. *Dinosaur Brains: Dealing with All Those Impossible People at Work*. John Wiley & Sons, 1989. |
| **[Bro96]** | Frederick P. Brooks, Jr. *The Mythical Man-Month: Essays on Software Engineering*. Addison-Wesley, Anniversary, 1996.（**人月神话**） |
| **[CN91]** | Brad J. Cox, Andrew J. Novobilski. *Object-Oriented Programming: An Evolutionary Approach*. Addison-Wesley, Second, 1991.（"software IC" 术语出处） |
| **[Con68]** | Melvin E. Conway. *How do Committees Invent?* Datamation. 14(5):28-31, 1968.（**康威定律**） |
| **[de 98]** | Gavin de Becker. *The Gift of Fear: And Other Survival Signals That Protect Us from Violence*. Dell Publishing, 1998.（Topic 37 题记） |
| **[DL13]** | Tom DeMacro, Tim Lister. *Peopleware: Productive Projects and Teams*. Addison-Wesley, Third, 2013. |
| **[Fow00]** | Martin Fowler. *UML Distilled: A Brief Guide to the Standard Object Modeling Language*. Addison-Wesley, Second, 2000.（Fowler 重构三原则的出处） |
| **[Fow04]** | 同上，Third, 2004. |
| **[Fow19]** | Martin Fowler. *Refactoring: Improving the Design of Existing Code*. Addison-Wesley, Second, 2019.（**重构** 定义出处） |
| **[GHJV95]** | Gamma, Helm, Johnson, Vlissides. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1995.（GoF） |
| **[Hol92]** | Michael Holt. *Math Puzzles & Games*. Dorset House, 1992.（Topic 46 的点线谜题出处） |
| **[Hun08]** | Andy Hunt. *Pragmatic Thinking and Learning: Refactor Your Wetware*. The Pragmatic Bookshelf, 2008. |
| **[Joi94]** | T.E. Joiner. *Contagious depression*. Journal of Personality and Social Psychology. 67(2):287–296, 1994. |
| **[Knu11]** | Donald E. Knuth. *TAOCP, Volume 4A: Combinatorial Algorithms, Part 1*. Addison-Wesley, 2011. |
| **[Knu98]** | Knuth. *TAOCP, Volume 1: Fundamental Algorithms*. Third, 1998. |
| **[Knu98a]** | Knuth. *TAOCP, Volume 2: Seminumerical Algorithms*. Third, 1998. |
| **[Knu98b]** | Knuth. *TAOCP, Volume 3: Sorting and Searching*. Second, 1998. |
| **[KP99]** | Brian W. Kernighan, Rob Pike. *The Practice of Programming*. Addison-Wesley, 1999. |
| **[Mey97]** | Bertrand Meyer. *Object-Oriented Software Construction*. Prentice Hall, Second, 1997.（"Software Construction" 隐喻出处） |
| **[Mul18]** | Jerry Z. Muller. *The Tyranny of Metrics*. Princeton University Press, 2018. |
| **[SF13]** | Robert Sedgewick, Phillipe Flajolet. *An Introduction to the Analysis of Algorithms*. Addison-Wesley, Second, 2013. |
| **[Str35]** | James Ridley Stroop. *Studies of Interference in Serial Verbal Reactions*. Journal of Experimental Psychology. 18:643–662, 1935.（**Stroop 效应**） |
| **[SW11]** | Robert Sedgewick, Kevin Wayne. *Algorithms*. Addison-Wesley, Fourth, 2011. |
| **[Tal10]** | Nassim Nicholas Taleb. *The Black Swan: Second Edition: The Impact of the Highly Improbable*. Random House, 2010. |
| **[WH82]** | James Q. Wilson, George Helling. *The police and neighborhood safety*. The Atlantic Monthly. 249[3]:29–38, 1982.（**破窗效应** 原始出处） |
| **[YC79]** | Edward Yourdon, Larry L. Constantine. *Structured Design*. Prentice Hall, 1979. |
| **[You95]** | Edward Yourdon. *When good-enough software is best*. IEEE Software. 1995, May. |

## 附录 B：Possible Answers to the Exercises（p293）

**题记**（Richard Feynman）：
> I would rather have questions that can't be answered than answers that can't be questioned.

> [!info] 原书结构说明
> 原书 p293-306 给出 **Exercises 的可能答案**（注意：**Challenges 故意不给答案**，作者希望读者自己探索）。本笔记在各 Topic 下已给出每题的**思路拆解**，作者答案用于对照。以下摘录几条最能体现作者思维方式、且对复习最有价值的答案。

### Answer 1（对应 Exercise 1, p46，答案 p293）

**作者答案**：在我们看来，**`Split2` 类更正交（more orthogonal）**。它专注于自己的任务——切分行——并忽略诸如"行从哪来"这样的细节。**这不仅让代码更容易开发，也让它更灵活。`Split2` 可以切分从文件读出的行、由另一个例程生成的行、或通过环境传入的行。**

### Answer 2（对应 Exercise 2, p46，答案 p293-294）

**作者答案**（这段是全附录最值得读的一段，因为它给出了**语言层面的耦合分析**）：

> 让我们从一个断言开始：**你几乎可以用任何语言写出好的、正交的代码。** 同时，**每种语言都有诱惑（temptations）**：那些可能导致**耦合增加、正交性降低**的特性。
>
> - **在 OO 语言中**，诸如**多重继承、异常、运算符重载、以及（通过子类化）父方法覆盖**等特性，提供了充分的机会，以不明显的方式增加耦合。
>   **还有一种耦合，因为类把代码耦合到数据。** 这通常是一件好事（**当耦合是好的时候，我们称之为内聚（cohesion）**）。**但如果你没让你的类足够聚焦，它可能导致相当丑陋的接口。**
> - **在函数式语言中**，你被鼓励去写**大量小的、解耦的函数**，并以不同方式组合它们来解决你的问题。**理论上这听起来不错。实践中常常也是如此。但这里也可能发生一种耦合。** 这些函数通常**转换数据**，这意味着**一个函数的结果可以成为另一个函数的输入**。**如果你不小心，改变某个函数生成的数据格式，可能导致转换流下游某处的失败。拥有良好类型系统的语言可以帮助缓解这一点。**

### Answer 3（对应 Exercise 3, p59，答案 p294）

**作者答案**：**低科技来救场！用记号笔在白板上画几张卡通——一辆车、一部电话、一座房子。不必是伟大的艺术；火柴人轮廓就行。把描述目标页面内容的便利贴贴在可点击区域上。随着会议推进，你可以精炼图画和便利贴的位置。**

### Answer 4（对应 Exercise 4, p64，答案 p294）

**作者答案**（表驱动解析器的经典示范，原书代码原样）：

```c
typedef struct {
  char  cmd;              /* the command letter */
  int   hasArg;           /* does it take an argument */
  void (*func)(int, int); /* routine to call */
} Command;

static Command cmds[] = {
  { 'P',  ARG,     doSelectPen },
  { 'U',  NO_ARG,  doPenUp },
  { 'D',  NO_ARG,  doPenDown },
  { 'N',  ARG,     doPenDir },
  { 'E',  ARG,     doPenDir },
  { 'S',  ARG,     doPenDir },
  { 'W',  ARG,     doPenDir }
};
```

主程序相当简单：**读一行、查找命令、如果需要就取参数、然后调用处理函数**：

```c
while (fgets(buff, sizeof(buff), stdin)) {
  Command *cmd = findCommand(*buff);
  if (cmd) {
    int   arg = 0;
    if (cmd->hasArg && !getArg(buff+1, &arg)) {
      fprintf(stderr, "'%c' needs an argument\n", *buff);
      continue;
    }
    cmd->func(*buff, arg);
  }
}
```

> [!tip] 复习要点
> 这个答案同时示范了三件事：**① 表驱动 = 把"命令→行为"的知识放在单一权威位置**（**DRY 原则**）；**② 四个方向命令复用同一个 `doPenDir`**（消除重复）；**③ 新增命令只需加一行表项**（**ETC 原则**）。**注意这与"用 switch/case 加新命令"的对比——后者要求你修改控制流代码，前者只改数据。**

## 附录 C：原书索引（p307起，未展开）

> [!info] 处理方式说明
> 原书 p307 之后为 **Index（索引）**，内容为术语→页码的字母序列表，不包含新的知识内容，本笔记**不展开**。检索请直接使用本笔记内的 `[[术语]]` 双链与文末的复习检查清单。

## 复习检查清单

> [!abstract] 怎么用这份清单
> 本书 100 条 Tip 不是"读完就懂"的知识，而是**需要被反复调用的行为准则**。建议用法：
> **① 每次进入一个新项目/新模块前，扫一遍"哲学 + 方法"两组；② 每次提交 PR 前，扫一遍"编码 + 偏执"两组；③ 每次项目复盘时，扫一遍"项目"组。**

### A. 对自己负责（第 1 章 A Pragmatic Philosophy）

- [ ] **Tip 1 / Topic 1**：我是否把"这是我的生活/职业"当成前提？**我有长期计划吗？我的"知识组合"最近一次再平衡是什么时候？**
- [ ] **Tip 2 / Topic 1**：面对"这不归我管"时，我的反应是提供选项而不是提供借口吗？
- [ ] **Tip 3 / Topic 2（Software Entropy）**：我今天的改动里有没有留下**破窗**？团队里有没有"没人修的小瑕疵"正在被容忍？
- [ ] **Tip 4 / Topic 3（Stone Soup and Boiled Frogs）**：这个"小变更"是不是温水？我有没有主动充当**催化剂**去启动变革？
- [ ] **Tip 5 / Topic 4（Good-Enough Software）**：我知道这个系统的**质量门槛**是什么吗？我是不是在为"再加一层漆"而加？
- [ ] **Tip 6 / Topic 5**：我的**知识组合**是不是在定期投资（学新语言/读非技术书/参与社区）？
- [ ] **Tip 7 / Topic 6（Communicate!）**：我知道**听众**是谁吗？我想让他们**知道/思考/做**什么？

### B. 对代码负责（第 2-4 章）

- [ ] **Tip 8-11 / Topic 7-8（ETC）**：我做这个决定的时候，有没有问一句**"这让它更容易改变了吗？"**
- [ ] **Tip 12-13 / Topic 9（DRY）**：这条知识是不是有**单一、明确、权威**的表示？还是散落在代码 + 注释 + 文档 + 数据库 schema 里？
- [ ] **Tip 14 / Topic 10（Orthogonality）**：改这一个模块，会不会波及无关的模块？我的接口是**"正交"**的吗？
- [ ] **Tip 15-16 / Topic 11（Reversibility）**：如果这个决定错了，我能撤销吗？我有没有把**易变的第三方/决策**藏在稳定接口后面？
- [ ] **Tip 17 / Topic 12（Tracer Bullets）**：这个新项目我是从头搭骨架端到端打通，还是在做一堆**永远不会连起来的组件**？
- [ ] **Tip 18-19 / Topic 13**：这次我到底该做**原型**还是**曳光弹**？做原型时我有没有真的**声明"它会作废"**？我有没有在恰当的时候**丢掉**它？
- [ ] **Tip 20 / Topic 14（Domain Language）**：我在用**用户的词汇**说话吗？
- [ ] **Tip 21-22 / Topic 15（Estimating）**：我给出的估算有没有**单位**？我能不能说清我用的是哪个**模型**？我有没有在开工前**再做一次**？
- [ ] **基础工具（Topic 16-22）**：纯文本 / shell / 编辑器 / 版本控制 / 调试 / 工程日记——这六件里哪一件是我最弱的？
- [ ] **Tip 23-30 / Topic 23-25（DBC / 崩溃 / 断言）**：我的函数有没有说清它的**前置条件、后置条件、不变式**？"不可能发生"的事发生时，程序是**崩溃**还是**悄悄继续**？
- [ ] **Tip 31-32 / Topic 26（资源配平）**：谁分配的资源就由谁释放吗？有没有**跨函数/跨模块的分配与释放**？

### C. 编码当下（第 6-7 章）

- [ ] **并发（Topic 33-36）**：我是在处理**并发（结构）**还是**并行（执行）**？时间耦合在哪里？**共享状态**能不能消除？该用 **actor** 还是 **黑板**？
- [ ] **Tip 61 / Topic 37**：最近一次"卡住"时，我是硬推还是**停下来/外化/做原型**？
- [ ] **Tip 62 / Topic 38**：我能不能**向一个更初级的程序员详细解释**这段代码？我是不是在依赖**未文档化的行为/上下文**？
- [ ] **Tip 63-64 / Topic 39**：我写的循环是什么阶？我**实测并画过曲线**吗？我有没有为小输入集**过度优化**？
- [ ] **Tip 65 / Topic 40**：上次"测试通过"之后，我有没有**趁机整理**刚写的代码？重构和加功能**分开**了吗？
- [ ] **Tip 66-70 / Topic 41**：我在**写测试之前先思考测试**了吗？测试是**契约的第一个客户**吗？失败的 ad-hoc 测试有没有被**形式化**进测试套件？
- [ ] **Tip 71 / Topic 42**：我有没有为这段代码找出**不变式与契约**，并让**计算机替我生成输入**去验证？
- [ ] **Tip 72-73 / Topic 43**：攻击面最小化了吗？权限最小了吗？默认安全吗？**密钥没进版本控制吧？补丁打了吗？密码策略是不是在**降低**安全性？**
- [ ] **Tip 74 / Topic 44**：我给的东西是按**角色**命名的吗？有**误导性名字**吗？**重命名**在我的系统里容易吗？

### D. 对项目与团队负责（第 8-9 章）

- [ ] **Tip 75-80 / Topic 45**：我在**帮助客户理解他们想要什么**吗？我把**策略**当成**元数据**了吗？我有**项目术语表**吗？
- [ ] **Tip 81 / Topic 46**：这个"不可能的问题"里，**哪些约束是绝对的、哪些只是先入之见**？我有没有**找到那个框**？
- [ ] **Tip 82 / Topic 47**：我是一个人钻进代码的吗？团队结构有没有在**复制沟通结构**（**康威定律**）？
- [ ] **Tip 83 / Topic 48**：我是在**做敏捷**还是在**以敏捷的方式做事**？我的反馈循环是"定位 → 最小一步 → 评估修复"吗？
- [ ] **Tip 84-86 / Topic 49**：团队**小于 10-12 人**且稳定吗？是**全功能团队**（能端到端交付）吗？非功能工作（维护/流程/新技术/学习）有没有**排进日程**？
- [ ] **Tip 87-88 / Topic 50**：我采用这个方法是因为**它对我有效**，还是因为**别人在用**？我在往**"按需交付"**靠近吗？
- [ ] **Tip 89-95 / Topic 51**：三条腿齐了吗——**版本控制驱动构建/测试/发布**？**测试是全自动且无情的**？**有没有手工流程**？我知道**状态覆盖率 ≠ 代码覆盖率**吗？
- [ ] **Tip 96 / Topic 52**：我问过客户"**你怎么知道我们成功了？**"吗？
- [ ] **Tip 97 / Topic 53**：我敢在**我写的代码上署名**吗？
- [ ] **Tip 98-100 / Postface**：**First, Do No Harm.** **Don't Enable Scumbags.** **Have Fun.**

### E. 原书图表索引（复习时对照原书看图）

| 图 | 页码 | 内容 |
|---|---|---|
| **Figure 3** | **p205** | Runtimes of various algorithms（七种复杂度的对比曲线，本笔记已用表格 + 100→1000 时长对照还原其信息） |
| **Stroop 面板** | **p239** | 颜色词与颜色不一致的 Stroop 效应演示（两个版本：彩色 / 灰度；在线版 https://pragprog.com/the-pragmatic-programmer/stroop-effect ） |
| **点线谜题** | **p253** | "用三条直线连接所有点并回到起点"（解法见 p306） |
| **Delivery Time 图** | **p272** | Years → Months → Weeks → Hours/On demand 的交付周期演进（本笔记已用 ASCII 还原） |

> [!warning] 语料标注：原书中无法从语料还原的图
> **原书第 160-161 页**有一幅**类层次结构图**，语料中该处为乱码（重复的无意义字符串），**本笔记不编造其内容**。可确认的正文结论是：**过深/过宽的类层次会长成"覆盖整面墙的怪物"**（见第 5 章继承税相关小节）。

## 相关笔记

> [!note] 本书建立的双链概念（点击可跳转 vault 内其他笔记）
> 由本书直接引出、值得单独建链的核心概念：
> - **ETC 原则**（Easier to Change，Tip 14 / Topic 8，20 周年版新增，全书价值锚点）
> - **DRY 原则**（Tip 15 / Topic 9）
> - **正交性**（Tip 17 / Topic 10）
> - **契约式设计**（Design by Contract，Tip 37 / Topic 23）
> - **死程序不说谎**（Crash Early，Tip 38 / Topic 24）
> - **断言式编程**（Assertive Programming，Topic 25）
> - **重构**（Refactoring，Tip 65 / Topic 40）
> - **曳光弹**（Tracer Bullets，Topic 12）
> - **领域语言**（Domain Language，Topic 14）
> - **破窗效应**（Software Entropy / Broken Windows，Topic 3）
> - **算法复杂度**（Big-O，Topic 39）
> - **Actor 模型**（Actors and Processes，Topic 35）
> - **黑板系统**（Blackboards，Topic 36）
> - **时间耦合**（Breaking Temporal Coupling，Topic 33）
> - **共享状态**（Shared State Is Incorrect State，Topic 34）
> - **转换式编程**（Transforming Programming，Topic 30）
> - **继承税**（Inheritance Tax，Topic 31）
> - **康威定律**（Conway's Law，Topic 47）
> - **人月神话**（The Mythical Man-Month，Topic 49 Challenge）
> - **Stroop 效应**（Topic 44）
> - **属性测试**（Property-Based Testing，Tip 71 / Topic 42）
> - **货物崇拜**（Cargo Cult，Topic 50）
> - **正交性** 与 **内聚** 的关系（Answer 2, p293）

> [!tip] 建议的后续阅读路径（均出自本书 Bibliography）
> 1. **Martin Fowler, *Refactoring* [Fow19]** —— 本书 Topic 40 的展开
> 2. **Frederick Brooks, *The Mythical Man-Month* [Bro96]** —— 本书 Topic 49 Challenge 指定
> 3. **Robert Sedgewick, *Algorithms* [SW11]** —— 本书 Topic 39 Challenge 指定
> 4. **Andy Hunt, *Pragmatic Thinking and Learning: Refactor Your Wetware* [Hun08]** —— 本书 Topic 37 / 46 的展开（蜥蜴脑、橡皮鸭、知识组合）
> 5. **Tom DeMarco & Tim Lister, *Peopleware* [DL13]** —— 本书 Topic 49 的展开
> 6. **Gavin de Becker, *The Gift of Fear* [de 98]** —— 本书 Topic 37 题记出处
> 7. **Jerry Muller, *The Tyranny of Metrics* [Mul18]** —— 本书 Topic 48 的警示延伸

> [!info] 本笔记的覆盖度
> - **9 章 / 53 个 Topic / 100 条 Tip**：已全部展开，每条 Tip 单独成节
> - **Exercises**：原书共 **33 道**，本笔记逐题保留题干并给出**思路拆解**；作者答案（p293 起）在附录 B 摘录了 Answer 1-4
> - **Challenges**：原书每节末的 Challenges **作者刻意不给答案**，本笔记逐条给出**思路拆解**而非"标准答案"
> - **20 周年版相对第 1 版的变化**：已在本笔记中显式标注（**ETC 原则** 新增、Tip 61 起编号后移、Topic 43 对第 1 版"不需要那么偏执"的**公开认错**、Topic 41 对"测试是为了找 bug"的**反驳**、Topic 51 对云/容器/CI 的更新、Topic 50 对 Agile-in-a-Box 的批评、自动重构的"预言应验"）

