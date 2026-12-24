---
title: "Kanban and Scrum - making the most of both"
source: "c9fe11acc00eb0e1.txt"
author: "Henrik Kniberg & Mattias Skarin（前言：Mary Poppendieck、David Anderson）"
tags:
  - 敏捷/Scrum
  - 敏捷/Kanban
  - 敏捷/精益
  - 项目管理
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 104
status: 精读完成
rating: 核心必复习
source_chars: 105162
---

# Kanban and Scrum - making the most of both

> [!abstract] 全书主线
> 一句话：**Scrum 和 Kanban 都是"过程工具"，不是信仰。比较工具是为了"理解"，不是为了"评判"；真正该做的是建立一个装满工具的工具箱，并持续改进。**
> - **Part I（第 1-16 章）**：Henrik Kniberg 写的 **Scrum vs Kanban 逐条对比**——把两者拆成"角色 / 迭代 / WIP 限制 / 变更 / 看板 / 跨职能 / 估算 / 价值观"等 16 个维度逐条对照。
> - **Part II（第 17-32 章）**：Mattias Skarin 写的**真实案例**——一个技术支持/运维团队如何从 0 搭起看板、设 WIP、定节奏、做估算、选度量，并观察它如何改变组织。
>
> 全书的隐藏结论：**Scrum 更"规定性"（prescriptive），Kanban 更"适应性"（adaptive）；两者可以且应当混用。**

> [!tip] 复习建议
> 本书共 **104 页、32 章 + 2 篇前言 + 引言 + 结语**，是 InfoQ 的 minibook（免费在线版）。
> 复习价值最高的几章：**第 5 章（WIP 限制机制）**、**第 7 章（迭代内抗变更）**、**第 11 章（估算与 velocity）**、**第 15 章（Scrum 板 vs Kanban 板完整示例）**、**第 16 章（对比总表）**，以及 Part II 的 **第 23-25 章（搭板子 / 设 WIP / 遵守 WIP）** 与 **第 30 章（度量什么）**。

## 目录概览

| 部分 | 章 | 标题 | 页 |
|---|---|---|---|
| 前言 | — | Foreword by Mary Poppendieck | p7 |
| 前言 | — | Foreword by David Anderson | p9 |
| 引言 | — | Introduction / Purpose of this book | p13 |
| **Part I 对比** | 1 | What are Scrum and Kanban anyway? | p19 |
| | 2 | How do Scrum and Kanban relate to each other? | p23 |
| | 3 | Scrum prescribes roles | p27 |
| | 4 | Scrum prescribes timeboxed iterations | p29 |
| | 5 | Kanban limits WIP per workflow state, Scrum limits WIP per iteration | p31 |
| | 6 | Both are empirical | p33 |
| | 7 | Scrum resists change within an iteration | p39 |
| | 8 | Scrum board is reset between each iteration | p41 |
| | 9 | Scrum prescribes cross-functional teams | p43 |
| | 10 | Scrum backlog items must fit in a sprint | p45 |
| | 11 | Scrum prescribes estimation and velocity | p47 |
| | 12 | Both allow working on multiple products simultaneously | p49 |
| | 13 | Both are Lean and Agile | p51 |
| | 14 | Minor differences | p53 |
| | 15 | Scrum board vs Kanban board – a less trivial example | p57 |
| | 16 | Summary of Scrum vs Kanban | p65 |
| **Part II 案例** | 17 | The nature of technical operations | p71 |
| | 18 | Why on earth change? | p73 |
| | 19 | Where do we start? | p75 |
| | 20 | Getting going | p77 |
| | 21 | Starting up the teams | p79 |
| | 22 | Addressing stakeholders | p80 |
| | 23 | Constructing the first board | p83 |
| | 24 | Setting the first Work In Progress (WIP) limit | p87 |
| | 25 | Honoring the Work In Progress (WIP) limit | p89 |
| | 26 | Which tasks get on the board? | p91 |
| | 27 | How to estimate? | p93 |
| | 28 | So how did we work, really? | p95 |
| | 29 | Finding a planning concept that worked | p99 |
| | 30 | What to measure? | p103 |
| | 31 | How things started to change | p107 |
| | 32 | General lessons learned | p113 |
| 结语 | — | Final take-away points | p117 |

> [!info] 页码说明
> 本书 PDF 页码与书内印刷页码**相差 16**（印刷页 1 ≈ PDF 第 17 页）。
> 本笔记标题中的 `pNN` **统一采用语料中的 `<<<PAGE n>>>` 页码**，与目录表中列出的印刷页码（TOC 原文）相差 16。

---

## 前言

### 前言一：Mary Poppendieck（p7）

> [!note] 三句话概括
> 1. Henrik 的本事在于：**从复杂局面中抽出本质**，把核心想法与偶然的干扰分开，给出**极其易读的清晰解释**。
> 2. 本书要讲清：**Scrum 与 Kanban 都只是工具**；你真正需要的是一个**装满的工具箱**——理解每个工具的**优势与局限**，以及**如何都用起来**。
> 3. **重要的不是你从哪个工具起步，而是你如何持续改进对该工具的使用，并随时间扩充你的工具集。**

> [!tip] 关于 Part II 的定位
> Mattias Skarin 的部分通过一个**真实场景**，展示这些工具如何**分别使用与组合使用**来改进软件开发过程。
> 结论：**不存在唯一的"最佳"做法**，你必须**自己思考，根据自己的处境**找出迈向更好开发的下一步。

### 前言二：David Anderson（p9）

> [!abstract] 本前言主线
> Kanban 的**极简内核** + **它是"变更管理方法"而非"开发生命周期"** + **限制 WIP 带来的连锁组织效应**。

#### Kanban 的基本思想（原文定义）

> **"Work In Progress (WIP) should be limited and something new should be started only when an existing piece of work is delivered or pulled by a downstream function."**
> **"The kanban (or signal card) implies that a visual signal is produced to indicate that new work can be pulled because current work does not equal the agreed limit."**

| 要点 | 说明 |
|---|---|
| **核心机制** | **限制 WIP**；只有**已有工作被交付、或被下游拉走**时，才开始新工作 |
| **看板卡（kanban / signal card）的本义** | 一个**可视化信号**，表示"**当前工作量未达约定上限 → 可以拉入新工作**" |
| **反直觉之处** | 听起来一点都不革命性，却**深刻地影响了团队的绩效、文化、能力与成熟度** |

#### Kanban 是一种"变更管理方法"

> [!note] 核心考点（Anderson 的原话级结论）
> **"Kanban is an approach to change management. It isn't a software development or project management lifecycle or process."**
> Kanban 是**向已有的开发生命周期或项目管理方法论"引入变更"的一种方法**。

**Kanban 的三步落地（原文）**：

1. **从你现在正在做的事开始**（start with whatever you are doing now）。
2. **通过映射价值流（mapping the value stream）理解你当前的流程**，然后**就流程中每个阶段的 WIP 上限达成约定**。
3. **开始让工作在系统中流动**——**当出现 kanban 信号时才拉取工作**。

| 适用范围 | 说明 |
|---|---|
| 敏捷团队 | Kanban 对做敏捷开发的团队有用 |
| **传统团队** | 对采用更传统方法的团队**同样在获得牵引力** |
| 组织层面 | 作为 **Lean 举措的一部分**引入，用于**改造组织文化、鼓励持续改进** |

#### 限制 WIP 为什么会"改变一切"

> [!warning] 关键机制（必背）
> **因为 WIP 被限制，任何被阻塞（blocked）的工作项都会堵塞整个系统。**
> **如果有足够多的工作项被阻塞，整个流程就会停摆（grinds to a halt）。**
> 这带来的效果：**让整个团队乃至更广泛的组织都聚焦于解决问题、解除阻塞、恢复流动。**

#### 可视化控制与透明度的升级

| 维度 | 敏捷方法已做到 | **Kanban 更进一步** |
|---|---|---|
| 透明对象 | 对 **WIP、已完成工作、以及 velocity（一个迭代内完成的工作量）等指标**透明 | 对**过程本身及其流动**透明 |
| 暴露的问题 | — | **瓶颈（bottlenecks）、队列（queues）、变异（variability）、浪费（waste）** |
| 影响 | — | 这些都是**影响组织绩效（交付的有价值工作量 + 交付所需周期时间）**的因素 |
| 行为效应 | — | **团队成员与外部干系人能看到自己行动（或不行动）的后果**；案例研究显示 Kanban **改变行为、促进协作**，并**促使团队快速开始改进流程** |

- **可视化手段**：通常用**白板 + 便利贴**，或**电子卡片墙系统**；**最佳实践很可能是两者都用**。

#### 延迟承诺（Delayed Commitment）

- Kanban 通过**拉动系统的本性**，在**新工作的优先级排序**和**已有工作的交付**两方面都**鼓励延迟承诺**。
- **做法**：团队与上游干系人约定一个**优先级节奏（prioritization cadence）**来开会决定下一步做什么；**这些会议可以开得很频繁，因为通常很短**。
- **原文给出的提问模板（可直接照抄）**：
  > "Since our last meeting two slots have become free. Our current cycle time is 6 weeks to delivery. **Which 2 things would you most like delivered 6 weeks from now?**"

| 该提问的两重效果 | 说明 |
|---|---|
| ① | **问一个简单问题 → 通常很快得到高质量的答案**，同时**会议很短** |
| ② | 问题的性质意味着**承诺被推迟到最后负责任的时刻（last responsible moment）** → **管理了期望、缩短了从承诺到交付的周期时间、并消除返工**（因为优先级变动的可能性被最小化） |

#### 限制 WIP 的两大产出 & Kanban 的演进性

- **两大产出**：① **周期时间的可预测性（predictability of cycle time）**、交付物更可靠；② **"停线"（stop the line）方式对待阻碍与缺陷 → 促进极高的质量水平与返工的快速下降**。
- **演进性**：Kanban **鼓励对现有流程的增量演进**，且这种演进**大体与敏捷和精益价值观一致**；**它要求的不是彻底的刮骨革命，而是渐进的改变**——**且这种改变是被工作者与其协作者共识理解并同意的**。

> [!note] 考点：Kanban 的历史与"被发现的"效应
> - Kanban **不是某个下午灵光一现的产物**，而是**历经数年涌现**而成。
> - **许多深刻的心理与社会学效应从未被设想过，而是被"发现"的**；**许多 Kanban 的结果是反直觉的**：
>   **一个看似非常机械的做法（限制 WIP + 拉动工作），实际上对人和协作方式有深刻影响。**
> - Anderson 早在 **2003 年**就明确：他追求的是一种**阻力最小**的变更方式。

#### Kanban 起源的硬数据（案例：微软内部 IT 维护升级团队）

| 时间 | 事件 | 结果 |
|---|---|---|
| **2004** | Anderson 决定**从第一性原理实现拉动系统**；机会来自微软一位经理请他帮忙管理其**内部 IT 应用维护升级团队**的变更 | 首个实现基于**约束理论（Theory of Constraints）的拉动系统方案 Drum-Buffer-Rope** |
| — | 该次实现的成果 | **周期时间下降 92%**；**吞吐量提升 3 倍以上**；**可预测性（按期交付率）达到 98%** |
| **2005** | Donald Reinertsen 说服 Anderson 实施**完整的 Kanban 系统** | — |
| **2006** | Anderson 接管西雅图 **Corbis** 的软件工程部门，获得实施机会 | — |
| **2007-05** | 首次公开报告：芝加哥 **Lean New Product Development Summit** | — |
| **2007-08** | 华盛顿 DC **Agile 2007** 的 open space，**25 人参加，其中 3 人来自 Yahoo!**（Aaron Sanders、Karl Scotland、Joe Arnold） | 他们回去在**已在苦苦挣扎于 Scrum** 的团队实施 Kanban，并发起 Yahoo! 讨论组（写作时**近 800 名成员**） |
| **2009** | Kanban 采纳率真正开始增长 | Anderson 本人**刻意退后**，不去做"Kanban 与敏捷方法对比"，把这个问题留给 Henrik 与 Mattias |

> [!info] 延伸资源（原文给出）
> Kanban 社区网站：**The Limited WIP Society** → http://www.limitedwipsociety.org/

---

## 引言

### Introduction（p13）

> [!abstract] 引言主线
> 用一个**典型对话**引出本书要解决的问题：**一个支持/维护（support & maintenance）团队上了 Scrum 后持续失败 sprint**。

#### 典型困境对话（原文场景，务必能复述）

| 轮次 | 关键句 |
|---|---|
| 起点 | Jim："**Now we've finally gone all-out Scrum!**"（我们终于全面上 Scrum 了） |
| 转折 | Jim："...**but you see we are a support & maintenance team.**"（但我们是支持与维护团队） |
| 症状 | Jim："**We keep failing our sprints**"（我们总是完不成 sprint） |
| 根因 | Jim："**Because we find it hard to commit to a 2 week plan. Iterations don't make too much sense to us, we just work on whatever is most urgent for today.**" |
| 反驳1 | Fred："**Could you commit to 1 week of work? Will you be allowed to focus and work in peace for 1 week?**" → Jim："**Not really, we get issues popping up on a daily basis.**" |
| 反驳2 | Fred："**Do your issues take less than a day to fix?**" → Jim："**No, they sometimes take several days**" |
| 反驳3 | Fred："**So 1-day sprints wouldn't work either. Have you considered ditching sprints entirely?**" |
| 顾虑 | Jim："**Well, frankly, we would like that. But isn't that against Scrum?**" |
| **核心态度** | Fred："**Scrum is just a tool. You choose when and how to use it. Don't be a slave to it!**" |
| 引出 | Fred："**Have you heard of Kanban?**" |
| 收尾 | Jim："**But I really like the rest of Scrum though, do I have to switch now?**" → Fred："**No, you can combine the techniques!**" |

> [!note] 核心考点：这段对话的逻辑骨架
> **缩短迭代长度并不能解决"无法承诺"的问题**——因为问题的本质不是"计划周期太长"，而是**工作的到达是事件驱动的、不可预测的**。
> 依次排除：2 周不行 → 1 周不行 → 1 天也不行（问题本身要几天） → **结论：放弃 sprint，改用流动模型（Kanban）**。

#### Purpose of this book（本书目的，p15）

- 触发问题：**"so what is Kanban, and how does it compare to Scrum?"**
- 要回答的三问：
  1. **两者在哪里互补？（Where do they complement each other?）**
  2. **是否存在潜在冲突？（Are there any potential conflicts?）**
  3. 从而让你能判断：**Kanban 与 Scrum 在你的环境中可能如何发挥作用**。
- 本书目的：**clear up the fog（拨开迷雾）**。

---

## Part I – Comparison（对比篇）

> [!tip] Part I 定位（p17）
> 本部分是对 Scrum 与 Kanban 做**客观且实用的对比**，是 **2009 年 4 月那篇 "Kanban vs. Scrum" 原文的略微更新版**。
> 作者提示：**可以先跳到 Part II 案例篇**，不会介意（"Well, maybe just a little."）。

### 1. What are Scrum and Kanban anyway?（p19）

> [!abstract] 本章主线
> 用**不到 100 词**各总结一个方法。这是全书的"定义锚点"，**建议整段默写**。

#### 1.1 Scrum in a nutshell（Scrum 五句话）

| # | 原文要点 |
|---|---|
| 1 | **把组织拆成小型的、跨职能的、自组织的团队**（small, cross-functional, self-organizing teams） |
| 2 | **把工作拆成一列小的、具体的交付物**；**按优先级排序**，并**估算每项的相对工作量**（relative effort） |
| 3 | **把时间切成短的、固定长度的迭代**（**通常为 1–4 周**），**每个迭代后演示潜在可交付的代码**（potentially shippable code） |
| 4 | **优化发布计划并与客户协作更新优先级**，依据是**每个迭代后检视发布所获得的洞察** |
| 5 | **每个迭代后做回顾（retrospective）来优化过程** |

> [!note] 一句话本质（原文）
> **"So instead of a large group spending a long time building a big thing, we have a small team spending a short time building a small thing. But integrating regularly to see the whole."**
> ——**不是"大团队长时间造大东西"，而是"小团队短时间造小东西"，但通过频繁集成看到整体。**
> （作者自嘲：数下来 **121 词**，"close enough"。）

> [!info] 原文给出的延伸阅读
> - 更多细节见 ***Scrum and XP from the Trenches***（免费在线）：http://www.crisp.se/ScrumAndXpFromTheTrenches.html
> - 更多 Scrum 链接：http://www.crisp.se/scrum

#### 1.2 Kanban in a nutshell（Kanban 三句话）

| # | 原文要点 | 子项 |
|---|---|---|
| 1 | **可视化工作流（Visualize the workflow）** | ① **把工作拆成小块，每项写在一张卡片上贴到墙上**；② **用命名的列（named columns）表示每项在流程中的位置** |
| 2 | **限制在制品（Limit WIP）** | **为每个工作流状态显式指定"同时最多允许多少项在进行中"的上限** |
| 3 | **度量前置时间（Measure the lead time）** | **平均完成一项所需的时间（有时也叫 cycle time）**；**优化流程使 lead time 尽可能小且可预测** |

> [!note] 核心考点：Scrum 与 Kanban 定义层的三点差异
> | 维度 | Scrum 的抓手 | Kanban 的抓手 |
> |---|---|---|
> | 组织 | **拆团队**（跨职能、自组织） | 不规定团队结构 |
> | 工作 | **拆交付物 + 排序 + 估算** | **拆卡片 + 可视化** |
> | 时间 | **切固定迭代（1–4 周）** | **不切迭代，度量 lead time** |
> | 核心约束 | 迭代、角色、事件 | **只有两条：可视化 + 限 WIP** |

> [!info] 原文给出的延伸资源
> Kanban 链接汇总：http://www.crisp.se/kanban

### 2. How do Scrum and Kanban relate to each other?（p23）

> [!abstract] 本章主线
> 建立**比较工具的元方法**：**为理解而比较，不为评判而比较**；**没有工具是完备或完美的**；**工具的价值恰恰在于它限制你的选项**；**Scrum 比 Kanban 更规定性**；**不要把自己限制在单一工具上**。

#### 2.1 Scrum and Kanban are both process tools

| 术语 | 原文定义 |
|---|---|
| **Tool（工具）** | **anything used as a means of accomplishing a task or purpose**（用作达成任务或目的的手段的任何东西） |
| **Process（过程）** | **how you work**（你如何工作） |
| **Process tool** | Scrum 与 Kanban 是过程工具——**在一定程度上告诉你该做什么，从而帮助你更有效地工作** |

- 类比（原文）：**Java 也是工具**（给你更简单的编程方式）；**牙刷也是工具**（帮你够到牙齿以便清洁）。

#### 2.2 Compare tools for understanding, not judgment

- **刀与叉哪个更好？** → **这是一个几乎没有意义的问题**，因为答案**取决于你的语境（context）**。

| 场景 | 更合适的工具 |
|---|---|
| 吃肉丸 | 叉子可能最好 |
| 切蘑菇 | 刀可能最好 |
| 敲桌子打节拍 | 两者都行 |
| **吃牛排** | **你很可能想两个工具一起用** |
| 吃米饭 | 有人用叉子，有人用筷子 |

> [!warning] 易错点（本章第一原则）
> 比较工具时要小心：**为理解而比较，不是为评判而比较**（Compare for understanding, not for judgment）。

#### 2.3 No tool is complete, no tool is perfect

- Scrum 与 Kanban **都不完美、都不完备**：它们**不告诉你所有需要做的事**，只是**提供某些约束与指导方针**。

| 工具 | 它施加的约束（原文举例） |
|---|---|
| **Scrum** | 约束你**必须有时间盒迭代**、**必须有跨职能团队** |
| **Kanban** | 约束你**必须使用可见的看板**、**必须限制队列大小** |

> [!note] 反直觉的核心观点
> **"the value of a tool is that it limits your options"（工具的价值在于它限制你的选项）。**
> **一个让你为所欲为的过程工具没什么用**——我们可以叫它 **"Do Whatever"**，或者 **"Do The Right Thing"**。
> 后者是**保证有效的、是银弹**！因为**如果它没奏效，那你显然没有在遵循这个过程** :o)

**工具与项目成败的四象限（必背）**：

| 组合 | 说明 |
|---|---|
| 项目成功 **because of** 一个好工具 | 工具是成功原因 |
| 项目成功 **despite** 一个烂工具 | 尽管工具烂，项目还是成了 |
| 项目失败 **because of** 一个烂工具 | 工具是失败原因 |
| 项目失败 **despite** 一个好工具 | 尽管工具好，项目还是黄了 |

> [!warning] 易错点
> **很容易混淆"项目成败"与"工具成败"。** 使用正确的工具有助于成功，**但不保证成功**。

#### 2.4 Scrum is more prescriptive than Kanban

| 术语 | 定义 |
|---|---|
| **Prescriptive（规定性）** | **more rules to follow（要遵守的规则更多）** |
| **Adaptive（适应性）** | **fewer rules to follow（要遵守的规则更少）** |
| 100% prescriptive | **你不用动脑子了**——**每件事都有规则** |
| 100% adaptive | **Do Whatever**——**完全没有规则或约束** |
| 评价 | **两个极端都有点荒谬** |

- **敏捷方法有时被称为"轻量级方法"，恰恰因为它们比传统方法更不规定性**；**《敏捷宣言》第一条信条就是"个体与互动 高于 流程与工具"**。
- **Scrum 与 Kanban 都高度适应性，但相对而言 Scrum 比 Kanban 更规定性**——**Scrum 给的约束更多，因此留出的选项更少**。例：**Scrum 规定必须使用时间盒迭代，Kanban 不规定**。

**规定性 / 适应性光谱（原文排序，从最规定到最适应）**：

```
RUP  ──────►  XP  ──────►  Scrum  ──────►  Kanban  ──────►  Do Whatever
最规定性                                            最适应性
```

| 方法 | 规定性程度 | 原文说明 |
|---|---|---|
| **RUP** | **相当规定性** | **超过 30 个角色、超过 20 个活动、超过 70 个工件**——要学的东西多得压垮人。**你本不应该全用，而应该为项目选择合适的子集**，但**实践中这似乎很难**："嗯……我们需要配置审计发现工件吗？需要变更控制经理角色吗？不确定，**所以还是都留着以防万一**"。**这可能是 RUP 实施最终比 Scrum/XP 等敏捷方法重得多的原因之一** |
| **XP（极限编程）** | **比 Scrum 更规定性** | **包含了 Scrum 的大部分 + 一批相当具体的工程实践**，如 **[[TDD]] 测试驱动开发**、**结对编程 pair programming** |
| **Scrum** | **比 XP 更不规定性** | **不规定任何具体的工程实践**；但**比 Kanban 更规定性**，因为它规定迭代、跨职能团队之类 |
| **Kanban** | **几乎一切都是开放的** | **唯一的约束就是"可视化你的工作流"和"限制你的 WIP"**——**距 Do Whatever 只有几英寸，却依然出奇地强大** |

> [!note] 核心考点：Scrum 与 RUP 的"加减法"差异（原文金句）
> **"in RUP you get too much, and you are supposed to remove the stuff you don't need. In Scrum you get too little, and you are supposed to add the stuff that is missing."**
> ——**RUP：给你太多，你要删掉不需要的；Scrum：给你太少，你要补上缺的。**

#### 2.5 Don't limit yourself to one tool!

- 原文立场：**Mix and match the tools as you need!（按需混搭工具）**

| 混搭实例（原文） | 说明 |
|---|---|
| 成功的 Scrum 团队**几乎必然包含 XP 的大部分元素** | "I can hardly imagine a successful Scrum team that doesn't include most elements of XP" |
| **许多 Kanban 团队使用每日站会**（这是一个 **Scrum 实践**） | — |
| **一些 Scrum 团队把部分 backlog 条目写成 Use Case**（这是一个 **RUP 实践**） | — |
| **一些 Scrum 团队限制队列大小**（这是一个 **Kanban 实践**） | — |

> [!tip] 总结原则
> **Whatever works for you.**（管用就行。）

#### 2.6 注意每个工具的约束（ renaming 原则）

> [!warning] 易错点：改了核心就不能再叫 Scrum
> **如果你在用 Scrum，却决定停止使用时间盒迭代（或 Scrum 的任何其它核心方面），那就不要再说你在用 Scrum。**
> 理由：**Scrum 本身已经足够极简**（minimalistic enough as it is）——**如果你删掉东西还叫它 Scrum，这个词就会变得没有意义且令人困惑**。
> 建议命名：**"Scrum-inspired"、"a subset of Scrum"，或者 "Scrumish"** :o)

> [!note] 全书定调引语（17 世纪剑客宫本武藏 Miyamoto Musashi，以双刀流著称）
> > **"Do not develop an attachment to any one weapon or any one school of fighting."**
> > （不要执着于任何一种武器或任何一个流派。）

### 3. Scrum prescribes roles（p27）

> [!abstract] 本章主线
> **Scrum 规定 3 个角色；Kanban 一个角色都不规定。** 但"不规定"≠"不能有"——两者都允许你自行添加所需角色，原则是 **"less is more"（少即是多）**。

#### 3.1 Scrum 的三个规定角色

| 角色 | 职责（原文） |
|---|---|
| **Product Owner** | **设定产品愿景与优先级**（sets product vision & priorities） |
| **Team** | **实现产品**（implements the product） |
| **Scrum Master** | **移除障碍（impediments）并提供过程领导力**（provides process leadership） |

#### 3.2 Kanban 对角色的立场

- **Kanban 完全不规定任何角色。**
- 但这**不意味着你在 Kanban 中不能或不该有 Product Owner 角色**——**只是意味着你不是非有不可**。
- **在 Scrum 和 Kanban 中，你都可以自由添加任何你需要的额外角色。**

> [!warning] 加角色的两条检查
> 1. **确保这些额外角色真的带来价值**；
> 2. **确保它们不与过程中的其它元素冲突。**

**原文举例：要不要 Project Manager 角色？**

| 场景 | 判断 |
|---|---|
| **大项目** | 也许是个好主意——**这个人可能负责把多个团队与多个 Product Owner 彼此同步** |
| **小项目** | **这个角色可能是浪费；更糟的是，可能导致局部优化（sub-optimization）和微观管理（micromanagement）** |

> [!note] 通用心态（必背）
> **"The general mindset in both Scrum and Kanban is 'less is more'. So when in doubt, start with less."**
> ——拿不准时，**从更少开始**。

#### 3.3 本书的术语约定

- 本书后续统一用 **"Product Owner"** 来指代**"那个为团队设定优先级的人"**，**无论使用哪种过程**。

### 4. Scrum prescribes timeboxed iterations（p29）

> [!abstract] 本章主线
> **Scrum 把"计划、过程改进、发布"三件事绑在同一条时间盒节奏上；Kanban 允许你把这三件事解耦成各自独立的节奏（cadence），甚至改成事件驱动。**

#### 4.1 Scrum 的时间盒迭代机制

- **Scrum 基于时间盒迭代**。**你可以选择迭代的长度**，但**核心思想是：在一段时间内保持相同的迭代长度，从而建立起一种节奏（cadence）**。

| 阶段 | 发生什么 |
|---|---|
| **迭代开始** | **创建迭代计划**——团队**基于 Product Owner 的优先级、以及团队认为自己在一个迭代内能完成多少**，**从产品待办列表中拉出特定数量的条目** |
| **迭代期间** | 团队**专注于完成他们所承诺的条目**；**迭代的范围是固定的（the scope of the iteration is fixed）** |
| **迭代结束** | 团队**向相关干系人演示可工作的代码**，**理想情况下这些代码应该是潜在可交付的（测试过、随时可上线）**；然后团队**做回顾（retrospective）讨论并改进他们的过程** |

> [!note] 核心考点（一句话）
> **"a Scrum iteration is one single timeboxed cadence combining three different activities: planning, process improvement, and (ideally) release."**
> ——**Scrum 的一个迭代 = 一条时间盒节奏，同时承载三件事：计划、过程改进、（理想情况下）发布。**

#### 4.2 Kanban 对节奏的立场：三种活动各自独立

- **Kanban 不规定时间盒迭代**。你可以自行决定**何时**做计划、过程改进和发布。
- 两种选择：
  - **定期做**：如"**每周一发布**"；
  - **按需做（on-demand）**：如"** whenever we have something useful to release（只要我们有值得发布的东西就发布）**"。

#### 4.3 三种节奏模式对比（原文三个团队）

| 团队 | 节奏类型 | 具体做法 |
|---|---|---|
| **Team #1** | **单一节奏（single cadence）** | "**We do Scrum iterations**" |
| **Team #2** | **三条节奏（three cadences）** | "**每周**发布所有已就绪可发布的东西；**每两周**开一次计划会议，更新优先级与发布计划；**每四周**开一次回顾会议来微调改进过程" |
| **Team #3** | **基本事件驱动（mostly event-driven）** | "**当我们手头快没活干时就触发一次计划会议**；**当有一组 MMF（Minimum Marketable Features，最小可上市功能）就绪时就触发一次发布**；**当我们第二次撞上同一个问题时，就自发触发一次质量圈（quality circle）**；另外**每四周做一次更深入的回顾**" |

> [!tip] 记忆锚点
> **MMF = Minimum Marketable Features（最小可上市功能）**——Kanban 事件驱动发布的"触发器"。这是本章唯一的新术语，**面试常考**。

### 5. Kanban limits WIP per workflow state, Scrum limits WIP per iteration（p31）

> [!abstract] 本章主线（全书最核心的一章）
> **Scrum 板与 Kanban 板的唯一物理差异就是：Kanban 板的列上多了一个数字（WIP 上限）。**
> **Scrum 间接限制 WIP（按时间单位），Kanban 直接限制 WIP（按工作流状态）。**

#### 5.1 Scrum 板 vs Kanban 板（最简示例）

- **共同点**：两者都在**跟踪一组条目在一条工作流上的推进过程**；示例都选了三个状态：**To Do / Ongoing / Done**。
- **状态可自定**：**有些团队会增加 Integrate、Test、Release 等状态**——但**别忘了 "less is more" 原则**。

| 差异 | 说明 |
|---|---|
| **唯一差异** | **Kanban 板中间列上那个小小的 `2`** |
| `2` 的含义 | "**there may be no more than 2 items in this column at any given moment**"（**任何时刻该列最多只能有 2 个条目**） |

> [!warning] 易错点：Scrum 没有"列级"WIP 限制
> **在 Scrum 中，没有任何规则阻止团队把所有条目同时放进 Ongoing 列！**
> **但存在一个隐式限制**，因为**迭代本身的范围是固定的**——示例中**每列的隐式上限是 4，因为整块板上总共只有 4 个条目**。
> 结论：**Scrum 间接地限制 WIP，而 Kanban 直接地限制 WIP。**

#### 5.2 Scrum 板如何"进化"成 Kanban 板

> **"Most Scrum teams eventually learn that it is a bad idea to have too many ongoing items, and evolve a culture of trying to get the current items done before starting new items. Some even decide to explicitly limit the number of items allowed in the Ongoing column and then – tadaaa! – the Scrum board has become a Kanban board!"**
>
> ——**大多数 Scrum 团队最终都会明白"同时进行太多条目"是个坏主意，并形成"先把手头的做完再开新的"的文化；有些团队甚至显式限制 Ongoing 列的条目数——于是，当当当当！Scrum 板就变成了 Kanban 板！**

#### 5.3 两种 WIP 限制的对照

| 维度 | Scrum | Kanban |
|---|---|---|
| **限制依据** | **按时间单位（per unit of time）** | **按工作流状态（per workflow state）** |
| **机制** | 团队度量 **velocity**（每个迭代完成多少条目或 story points）；**一旦团队知道了自己的 velocity，它就变成了他们的 WIP 上限（或至少是指导线）** | **每个工作流状态显式设定上限**；示例中 **"Ongoing" 状态任何时刻最多 2 项，与任何节奏长度无关** |
| **举例** | **平均 velocity 为 10 的团队，通常不会往一个 sprint 里拉入超过 10 个条目（或故事点）** | — |
| **是否需要选** | — | **你需要自己决定"对哪些状态施加多大的上限"**；**总的原则是：限制所有工作流状态的 WIP，沿价值流尽可能早地开始、尽可能晚地结束** |

#### 5.4 为什么限制 WIP → 就能预测 lead time

1. **一旦 WIP 限制到位，我们就可以开始度量和预测 lead time**——即**一个条目走完整块板所需的平均时间**。
2. **有了可预测的 lead time，我们就可以对 SLA（service-level agreements，服务级别协议）做出承诺**，并**制定现实的发布计划**。

#### 5.5 关于"输入队列"也要限 WIP

- 示例中**应当考虑给 "To do" 状态（或你所谓的输入队列）也加一个 WIP 上限**。

#### 5.6 条目大小差异的处理（三条可选策略）

| 策略 | 说明 |
|---|---|
| ① **用 story points 定义 WIP 上限** | **如果条目大小差异很大，可以考虑用故事点（或你所用的任何规模单位）来定义 WIP 上限** |
| ② **把条目拆成大致相同大小** | **有些团队投入精力把条目拆成大致等大**，从而**避免这些考量并减少花在估算上的时间** |
| ③ **甚至认为估算是浪费** | **"you might even consider estimation to be waste"** |

> [!note] 结论
> **如果条目大小大致相等，就更容易创建一个流动平滑的系统。**（It's easier to create a smooth-flowing system if items are roughly equal-sized.）

### 6. Both are empirical（p33）

> [!abstract] 本章主线
> **过程没有"直接旋钮"（想要高产能、低周期、高质量、高可预测性，并不能直接调参实现）；我们拥有的只是一堆"间接控制"。** 因此 **Scrum 与 Kanban 都是经验性的（empirical）**——**你必须做实验**。

#### 6.1 没有直接控制，只有间接控制

- 假想：**如果这些仪表上有旋钮**，"我要高产能、低 lead time、高质量、高可预测性，所以把旋钮分别调到 10、1、10、10"——**那该多好？**
- 现实：**不存在这样的直接控制**。我们拥有的是**一堆间接控制（a bunch of indirect controls）**。

#### 6.2 经验性 = 必须实验

> [!note] 定义（原文）
> **Scrum 与 Kanban 都是经验性的，意思是：你要被期望去对过程做实验，并针对你的环境做定制。事实上，你必须做实验。**
> **两者都不提供全部答案——它们只给你一组基本的约束，用以驱动你自己的过程改进。**

**三个"不知道，去实验"的例子（必背）**：

| 方法说什么 | 未回答的问题 | 答案 |
|---|---|---|
| Scrum 说你应该有**跨职能团队** | 那**谁该在哪个团队**？ | **不知道，去实验** |
| Scrum 说**团队自己决定拉多少活进 sprint** | 那**该拉多少**？ | **不知道，去实验** |
| Kanban 说你应该**限制 WIP** | 那**上限该是多少**？ | **不知道，去实验** |

> [!warning] 关键权衡
> **Kanban 的约束比 Scrum 少 → 你得到的参数更多、可拧的旋钮更多。**
> **这可能是劣势也可能是优势，取决于你的语境。**（类比：打开软件的配置对话框，你希望有 3 个选项可调还是 100 个？**可能介于两者之间**，取决于你要调多少、以及你对工具理解多深。）

#### 6.3 反馈循环（Feedback Loop）

**改进循环**：**改变某物 → 观察结果（产能、lead time、质量、可预测性如何变化）→ 从结果中得出结论 → 再改变一些东西**，持续改进。

| 这个循环的各种名字 | 出处 |
|---|---|
| **Kaizen（改善）** | Lean 术语——**持续改进** |
| **Inspect & Adapt（检视与调整）** | Scrum 术语 |
| **Empirical Process Control（经验性过程控制）** | — |
| **The Scientific Method（科学方法）** | — |

> [!note] 核心考点
> **其中最关键的元素是反馈循环：Change something ⇒ Find out how it went ⇒ Learn from it ⇒ Change something again.**
> **一般而言，你希望反馈循环尽可能短**，以便快速调整过程。

#### 6.4 Scrum + XP 的反馈循环层次

- **Scrum 中，基本的反馈循环是 sprint**；**如果与 XP 结合，还有更多**。

| 循环 | 周期 | 回答的问题 |
|---|---|---|
| **内层：结对编程（pair programming）** | **几秒钟**——**缺陷在被创造出来的几秒内就被发现和修复**（例："嘿，那个变量不是应该是 3 吗？"） | **"are we building the stuff right?"**（我们**做对了**吗？） |
| **外层：sprint** | **几周** | **"are we building the right stuff?"**（我们**做的是对的东西**吗？） |

#### 6.5 Kanban 提供的实时度量（两个）

> [!tip] 首先：上面那些反馈循环，无论你是否使用 Kanban，都可以（而且可能应该）放进你的过程。
> Kanban 额外给你的是**几个非常有用的实时度量**：

| 度量 | 说明 |
|---|---|
| **平均 lead time** | **每当一个条目到达 "Done"（或你叫最右列的任何名字）时就会更新一次** |
| **瓶颈（Bottlenecks）** | **典型症状：X 列塞满了条目，而 X+1 列是空的**；**在你的板上寻找"气泡"（air bubbles）** |

> [!warning] 反馈循环长度的双刃剑
> **太长的反馈循环** → **你的过程改进会很慢**；
> **太短的反馈循环** → **过程可能没时间在每次改变之间稳定下来**，从而**引起抖动（thrashing）**。
> **事实上，"反馈循环的长度"本身就是你可以拿来做实验的东西之一——有点像一个元反馈循环。**

#### 6.6 实例：在 Kanban 中实验 WIP 上限（完整推演，必看）

**设定：4 人团队。**

**实验 1：WIP = 1**

| 现象 | 结论 |
|---|---|
| 一开始做一个条目，**在它完成之前不能开新的** → **它会非常快地做完** | 单项通过 Ongoing 的速度极快 |
| 但**通常不可能让 4 个人同时做同一个条目**（在此示例语境中）→ **有人闲着** | **如果只是偶尔发生，没问题**；**如果经常发生，后果是平均 lead time 会上升** |
| **根因分析** | **WIP=1 意味着条目一旦进入 Ongoing 会过得非常快，但它们会在 To Do 里停留得比必要的更久** → **贯穿整个工作流的总 lead time 会不必要地偏高** |

**实验 2：WIP 提高到 8**

| 现象 | 结论 |
|---|---|
| **一段时间里效果更好** | **WIP=8 只是一个上限，进行中的条目更少是完全没问题的！** |
| **发现规律：平均而言，结对（working in pairs）把工作做得最快** | **所以 4 人团队通常任何时刻有 2 个进行中的条目** |

**实验 3：集成服务器故障（WIP=8 暴露问题太晚）**

| 步骤 | 现象 |
|---|---|
| 1 | 集成服务器出问题，**导致任何条目都无法真正完成**（因为我们的 "Done" 定义包含集成） |
| 2 | 由于 D、E 完不成，**我们开始做 F**；F 也集成不了，**又拉入 G** |
| 3 | 一段时间后**撞上 Kanban 上限——Ongoing 里有 8 个条目** |
| 4 | **此时不能再拉入任何条目** → "**我们最好去修好那该死的集成服务器！**" |
| **正面结论** | **WIP 上限促使我们去反应并修复瓶颈，而不是堆积一大堆未完成的工作** |
| **负面结论** | **但如果 WIP 上限是 4，我们会反应得早得多，从而得到更好的平均 lead time** → **这是一个平衡（balance）** |

**最终做法**：**度量平均 lead time，并持续优化我们的 WIP 上限，以优化 lead time。**

**实验 4：给 To Do 列也加 WIP 上限**

- 一段时间后可能发现**条目在 "To do" 里堆积** → **也许是时候也给那里加个 WIP 上限了**。

> [!question] 自测：为什么还需要 "To do" 列？
> **如果客户总是随叫随到、能随时告诉团队下一步做什么，那 "To do" 列就不需要了。**
> 但**在本例中客户有时不可用**，所以 **"To Do" 列给团队提供了一个小小的缓冲（buffer）**，让他们在此期间有活可拉。

> [!info] 建议复习原书图表：第 34-38 页 - WIP 实验系列图
> 核心结论：**WIP 太低 → 人闲置、总 lead time 上升；WIP 太高 → 阻塞反应滞后、在制品堆积。** 最优 WIP 只能靠**度量平均 lead time 并持续实验**得到，不存在理论最优值。

> [!note] 本章收尾口号
> **"Experiment! Or, as the Scrumologists say, Inspect & Adapt!"**

### 7. Scrum resists change within an iteration（p39）

> [!abstract] 本章主线
> **同一个场景（有人要插一个 E 进来），Scrum 团队与 Kanban 团队的回答完全不同**——这直接决定了**响应时间（response time）**。

#### 7.1 场景与两种回答

**场景**：Scrum 板上有 A、B、C、D；这时有人想加一个 E 到板上。

| 方法 | 回答 |
|---|---|
| **Scrum 团队** | "**No, sorry, we've committed to A+B+C+D this sprint. But feel free to add E to the product backlog. If the product owner considers it to be high priority we will pull this into next sprint.**" |
| **Kanban 团队** | "**Feel free to add E to the To Do column. But the limit is 2 for that column, so you will need to remove C or D in that case. We are working on A and B right now, but as soon as we have capacity we will pull in the top item from To Do.**" |

> [!note] Scrum 侧的原理（原文）
> **"Sprints of the right length give the team just enough focused time to get something done, while still allowing the product owner to manage and update priorities on a regular basis."**
> ——**合适长度的 sprint 给了团队刚好足够的专注时间去把事情做完，同时仍允许 PO 定期管理和更新优先级。**

#### 7.2 响应时间对比（必背数值）

| 方法 | 响应时间 | 依据 |
|---|---|---|
| **Kanban** | **产能空出来所需的时间** | 遵循 **"one item out = one item in"（出一个、进一个）**原则，**由 WIP 上限驱动** |
| **Scrum** | **平均为 sprint 长度的一半** | — |

#### 7.3 谁能改板：权限差异

| 方法 | 规则 |
|---|---|
| **Scrum** | **Product Owner 不能碰 Scrum 板**，因为**团队已经对迭代中的一组特定条目做出了承诺** |
| **Kanban** | **你必须自己制定"谁可以改板上的什么"的基本规则（ground rules）** |
| **Kanban 的典型做法** | **给 PO 在最左边留一列**，名字可以是 **"To Do" / "Ready" / "Backlog" / "Proposed"**，**在那里他可以随时做改动** |

#### 7.4 两种方法并非互斥

> [!tip] 三条"跨界"可能性（原文明确）
> 1. **一个 Scrum 团队可以决定允许 PO 在 sprint 中途改变优先级**（**尽管这通常会被视为一种例外**）；
> 2. **一个 Kanban 团队可以决定增加关于"何时可以改优先级"的限制**；
> 3. **一个 Kanban 团队甚至可以决定使用时间盒的、固定承诺的迭代，就像 Scrum 一样。**

### 8. Scrum board is reset between each iteration（p41）

> [!abstract] 本章主线
> **Scrum 板在每个 sprint 结束后被清空重来；Kanban 板是持久的，不需要重置。**

| 维度 | Scrum 板 | Kanban 板 |
|---|---|---|
| **生命周期** | **每个 sprint 结束时，板被清空——所有条目被移除**；**新的 sprint 开始，sprint 计划会议后得到一块新的 Scrum 板**，最左列放上新的条目 | **板通常是一件持久的东西——你不需要重置它、重新开始** |
| **是否浪费** | **技术上讲这是一种浪费（waste）** | 无此开销 |
| **心理效应** | **对有经验的 Scrum 团队来说这通常不会花太长时间，而且"重置板"的过程能带来一种很好的成就感与收尾感** | — |

> [!note] 原文金句（类比）
> **"Sort of like washing dishes after dinner – doing it is a pain but it feels nice afterwards."**
> ——**有点像饭后洗碗：洗的时候很烦，洗完之后感觉很好。**

### 9. Scrum prescribes cross-functional teams（p43）

> [!abstract] 本章主线
> **Scrum 板由唯一一个跨职能团队拥有；Kanban 中跨职能团队是可选的，一块板对应一条工作流，而不一定对应一个团队。**

| 维度 | Scrum | Kanban |
|---|---|---|
| **团队形态** | **必须跨职能**——团队**包含了完成所有条目所需的全部技能** | **跨职能团队是可选的** |
| **板的所有权** | **一块 Scrum 板由恰好一个 Scrum 团队拥有**（owned by exactly one Scrum team） | **一块板不需要被某个特定团队拥有** |
| **可见性/编辑权** | **Scrum 板通常对所有感兴趣的人可见，但只有拥有它的团队可以编辑**——**这是他们用来管理本迭代承诺的工具** | — |
| **板对应什么** | 一个团队 | **一条工作流（one workflow），不一定是一个团队** |

> [!tip] Kanban 的两个示例（原文 Example 1 / Example 2）
> **例 1**：**整块板由一个跨职能团队服务**——**就和 Scrum 一样**。
> **例 2**：**PO 在第 1 列设定优先级**；**一个跨职能开发团队做开发（第 2 列）和测试（第 3 列）**；**发布（第 4 列）由一个专家团队完成**。
> **能力上有轻微重叠，所以如果发布团队成为瓶颈，某个开发人员会去帮他们。**

> [!note] Kanban 的落地要求
> **在 Kanban 中，你需要建立一些关于"谁使用这块板、如何使用"的基本规则，然后对这些规则做实验以优化流动。**

### 10. Scrum backlog items must fit in a sprint（p45）

> [!abstract] 本章主线
> **两者都基于增量开发（把工作拆小）；但 Scrum 有一条硬规则"条目必须能塞进一个 sprint"，Kanban 没有——Kanban 靠"最小化 lead time 与拉平流动"间接激励拆小。**

| 维度 | Scrum | Kanban |
|---|---|---|
| **共同基础** | **两者都基于增量开发（incremental development）——把工作拆成更小的块** | 同左 |
| **条目大小规则** | **Scrum 团队只承诺他们认为能在一个迭代内完成的条目**（基于 "Done" 的定义）。**如果某条目太大塞不进 sprint，团队与 PO 会设法把它拆成更小的块，直到能塞进去** | **没有显式规则规定条目必须小到能塞进某个时间盒** |
| **后果 / 现象** | **如果条目倾向于很大，迭代就会更长**（**尽管通常不超过 4 周**） | **在同一块板上，可能同时存在一个要花 1 个月完成的条目和一个只要 1 天的条目** |
| **拆小的动力来源** | 规则强制 | **团队试图最小化 lead time 并拉平流动（level the flow）→ 这间接创造了把条目拆成相对较小块的动力** |

> [!warning] 易错点
> **"Scrum 迭代最长 4 周"** 是原文给出的经验上限（第 1 章也写 1–4 周）。**条目太大 → 迭代变长 → 但一般不超过 4 周**，之后必须改为拆条目。

### 11. Scrum prescribes estimation and velocity（p47）

> [!abstract] 本章主线
> **Scrum 规定"估算 + velocity"；Kanban 不规定估算——想要可预测性，你必须自己选择提供方式（三条可选路径）。**

#### 11.1 Scrum 的估算与 velocity 机制

| 步骤 | 说明 |
|---|---|
| 1 | **团队估算他们所承诺的每个条目的相对规模（relative size = 工作量）** |
| 2 | **在每个 sprint 结束时，把所有已完成条目的规模加总，就得到 velocity** |
| 3 | **Velocity 是一种产能度量（a measure of capacity）——每个 sprint 能交付多少东西** |

- **原文示例**：一个**平均 velocity 为 8** 的团队。

> [!note] velocity 的价值（原文）
> **"Knowing that the average velocity is 8 is nice, because then we can make realistic predictions about which items we can complete in upcoming sprints, and therefore make realistic release plans."**
> ——知道平均 velocity 是 8 很好，因为**这样我们就能对"未来 sprint 能完成哪些条目"做出现实的预测**，进而**制定现实的发布计划**。

#### 11.2 Kanban 的三条可预测性路径（不规定估算）

| 路径 | 做法 | 度量什么 |
|---|---|---|
| **① 照搬 Scrum** | **做估算并度量 velocity，就像 Scrum 一样** | velocity |
| **② 跳过估算，等大拆分** | **跳过估算，但设法把每个条目拆成大致相同大小的块** | **直接度量"每单位时间完成了多少个条目"**（例如 **"features per week"**） |
| **③ MMF + SLA** | **把条目分组为 MMF（Minimum Marketable Features），度量每个 MMF 的平均 lead time** | **用平均 lead time 来确立 SLA（服务级别协议）**——例如 **"when we commit to an MMF it will always be delivered within 15 days"（我们承诺的 MMF 总会在 15 天内交付）** |

> [!tip] 原文对 Kanban 发版规划技术的态度
> **"There's all kinds of interesting techniques for Kanban-style release planning and commitment management – but no specific technique is prescribed so go ahead and Google away and try some different techniques until you find one that suits your context. We'll probably see some 'best practices' emerge over time."**
> ——**没有任何特定技术被规定**，去找、去试，直到找到适合你语境的那一个；**"最佳实践"大概会随着时间浮现**。

### 12. Both allow working on multiple products simultaneously（p49）

> [!abstract] 本章主线
> **"Product Backlog" 这个名字起得不好——它暗示所有条目必须属于同一个产品。实际上应当把 Scrum 的产品待办列表理解为"团队待办列表"。**

#### 12.1 多产品的两种组织方式（Scrum）

| 情形 | 做法 |
|---|---|
| **两个产品，各自有自己的产品待办列表和团队** | 绿色产品和黄色产品，各走各的（原文图示） |
| **只有一个团队** | **把 Product Backlog 想成 Team Backlog**：**它列出的是某个（或某组）团队在未来迭代中的优先级**。**如果这个团队要维护多个产品，就把两个产品合并成一个列表** |

> [!note] 合并成一个列表的好处（原文）
> **"That forces us to prioritize between the products, which is useful in some cases."**
> ——**这迫使我们在产品之间做优先级排序，这在某些情况下是有用的。**

**两种实践策略**：

| 策略 | 做法 |
|---|---|
| **策略 A** | **让团队每个 sprint 专注于一个产品** |
| **策略 B** | **让团队每个 sprint 同时做来自两个产品的特性** |

#### 12.2 Kanban 中的多产品

- **Kanban 同理**：**我们可以让多个产品在同一块板上流动**。
- **区分方式（两种）**：
  1. **使用不同颜色的卡片**；
  2. **使用"泳道"（swimlanes）**。

### 13. Both are Lean and Agile（p51）

> [!abstract] 本章主线
> **两者都很好地契合精益思想与敏捷宣言**，书中给出三条对应；并回答"**Scrum 算不算精益**"这个常被质疑的问题。

#### 13.1 三条对应关系（必背）

| # | 共同特征 | 对应的精益/敏捷原则 |
|---|---|---|
| 1 | **Scrum 与 Kanban 都是拉动式排程系统（pull scheduling systems）** | 对应精益的 **JIT（Just In Time，准时制）库存管理原则**。**含义：团队自己选择何时以及承诺做多少工作——他们"准备好时才拉"工作，而不是让工作从外面被"推"进来**。**就像打印机只在准备好要打印时才拉入下一页**（尽管它可从中拉取的纸有一个小的、有限的批量） |
| 2 | **两者都基于持续的、经验性的过程优化** | 对应精益的 **Kaizen（改善）原则** |
| 3 | **两者都强调"响应变化 高于 遵循计划"** | **敏捷宣言四大价值观之一**（**不过 Kanban 通常允许比 Scrum 更快的响应**） |

#### 13.2 "Scrum 不够精益"这个质疑怎么答

> [!warning] 易错点 / 辩证点
> **从一个角度看，Scrum 可以被视为"不那么精益"，因为它规定把条目分批（batching）装进时间盒迭代。**
> **但这取决于你的迭代有多长，以及你在跟什么比**：
> - **与"一年只集成发布 2–4 次"的传统过程相比**，一个**每 2 周产出可交付代码**的 Scrum 团队**是极度精益的**；
> - **但如果你不断把迭代缩短，你本质上就在逼近 Kanban**。**当你开始讨论把迭代缩短到 1 周以下时，你可能就该考虑彻底放弃时间盒迭代了。**

> [!note] 本章收尾（作者反复强调的口号）
> **"Experiment until you find something that works for you! And then keep experimenting :o)"**

### 14. Minor differences（p53）

> [!abstract] 本章主线
> 三处"相对不那么重要、但值得知道"的差异：**优先化产品待办列表（Scrum 规定）**、**每日站会（Scrum 规定）**、**燃尽图（Scrum 规定）**。Kanban 三者都不规定，但**都不禁止**。

#### 14.1 Scrum prescribes a prioritized product backlog

| 维度 | Scrum | Kanban |
|---|---|---|
| **优先级机制** | **优先级排序总是通过对产品待办列表排序来完成**；**优先级的变更在下一个 sprint 生效（不是当前 sprint）** | **你可以选择任何优先级方案（甚至不排序）**；**变更在产能空出来时就生效（而不是在固定时刻）** |
| **是否有产品待办列表** | 必须有 | **可能有也可能没有；可能被排序也可能没有** |

> [!note] 实践结论（原文）
> **"In practice, this makes little difference. On a Kanban board the left-most column typically fulfills the same purpose as a Scrum product backlog."**
> ——**实践中差别很小：Kanban 板的最左列通常就起到了 Scrum 产品待办列表的作用。**

**决策规则（decision rules）——不管列表是否排序，团队都需要某种"先拉哪个"的规则。原文 6 个例子**：

| # | 决策规则 |
|---|---|
| 1 | **Always take the top item.**（永远取最上面的） |
| 2 | **Always take the oldest item**（所以每个条目都带时间戳） |
| 3 | **Take any item.**（随便取） |
| 4 | **把大约 20% 花在维护条目上、80% 花在新特性上** |
| 5 | **在 A 产品与 B 产品之间大致平均分配团队产能** |
| 6 | **Always take red items first, if there are any.**（只要有红色条目就先取红色的） |

> [!tip] 反向也成立
> **在 Scrum 中，产品待办列表也可以用 Kanban 式的方式使用**：**我们可以限制它的大小**，并**为它该如何排序创建决策规则**。

#### 14.2 In Scrum, daily meetings are prescribed

| 维度 | 内容 |
|---|---|
| **Scrum 规定** | **团队每天在同一时间、同一地点开一个短会（最多 15 分钟）** |
| **会议目的（三条）** | ① **传播"正在发生什么"的信息**；② **计划当天的工作**；③ **识别任何重大问题** |
| **别名** | **daily standup（每日站会）**——**因为它通常是站着开的（为了保持简短并维持高能量水平）** |
| **Kanban** | **不规定每日站会，但大多数 Kanban 团队似乎照做不误**。**这是个很棒的技术，无论你用哪个过程** |

**两种站会形式的差异（重要）**：

| 形式 | 说明 | 评价 |
|---|---|---|
| **Scrum：以人为导向（people-oriented）** | **每个人挨个汇报** | — |
| **Kanban：以板为导向（board-oriented）** | **聚焦于瓶颈和其它可见的问题** | **这种方式更具可扩展性（more scalable）**：**如果有 4 个团队共用一块板、一起开每日站会，只要我们聚焦板上的瓶颈部分，就不一定非要听每个人发言** |

#### 14.3 In Scrum, burndown charts are prescribed

**Sprint burndown chart（sprint 燃尽图）**：

| 要素 | 说明 |
|---|---|
| **内容** | **按天显示当前迭代中还剩多少工作** |
| **Y 轴单位** | **与 sprint 任务所用的单位相同**——**通常是小时或天**（如果团队把待办条目拆成任务）**或故事点**（如果团队不拆）。**不过变体很多** |
| **地位** | **在 Scrum 中，sprint 燃尽图是跟踪迭代进度的主要工具之一** |
| **变体** | **有些团队还使用 release burndown chart（发布燃尽图）**——**格式相同但处在发布层级**，**通常显示每个 sprint 之后产品待办列表中还剩多少故事点** |
| **根本目的** | **尽早、尽可能容易地发现我们是落后于还是领先于计划，以便我们做出调整** |

**Kanban 的立场**：**不规定燃尽图**——**事实上不规定任何特定类型的图表**。**但你当然可以用任何你喜欢的图表（包括燃尽图）。**

#### 14.4 Cumulative Flow diagram（累积流图，CFD）

> [!info] 建议复习原书图表：第 55 页 - Cumulative Flow diagram
> 核心结论：**累积流图能漂亮地说明"你的流动有多平滑"以及"WIP 如何影响 lead time"**——**垂直与水平箭头直接刻画了 WIP 与 lead time 的关系**：**更高的 velocity 缩短 lead time，更高的 WIP 拉长 lead time**。

**CFD 的画法（原文逐步说明）**：

1. **每天把 Kanban 板上每一列的条目数加总**；
2. **把这些数在 Y 轴上堆叠起来**；
3. **从最右列开始数**：原文示例第 4 天板上共 **9 个条目**——**Production 1 个、Test 1 个、Dev 2 个、Backlog 5 个**；
4. **每天都描点并连线**，就得到那张图。

**CFD 能读出什么（三个结论）**：

| 读法 | 结论 |
|---|---|
| **水平箭头** | **第 4 天加入 backlog 的条目，平均要花 6 天才能到达 production**；**其中大约一半时间花在 Test**。→ **如果限制 Test 和 Backlog 的 WIP，就能显著缩短总 lead time** |
| **深蓝色区域的斜率** | **表示 velocity（每天部署的条目数）**。**随时间推移可以看到：更高的 velocity → 缩短 lead time；更高的 WIP → 拉长 lead time** |
| **队列状态 vs 工作状态** | **如果区分"排队状态"（如 waiting for test）和"工作状态"（如 testing），图会更清晰**——**我们要绝对最小化"闲置在队列里"的条目数** |

> [!warning] 反直觉的核心结论（本章最有价值的一句）
> **"Most organizations want to get stuff done faster (= reduce lead time). Unfortunately many fall into the trap of assuming that this means getting more people in or working overtime. Usually the most effective way to get stuff done faster is to smooth out the flow and limit work to capacity, not add more people or work harder."**
>
> ——大多数组织想更快地把事做完（= 缩短 lead time）。**不幸的是，许多组织陷入一个陷阱：以为这意味着"加人"或"加班"。**
> **通常最有效的提速方式是：理顺流动、把工作量限制在产能之内，而不是加人或更拼命。**
> **这类图表说明了为什么，从而提升了团队与管理层有效协作的可能性。**

### 15. Scrum board vs. Kanban board – a less trivial example（p57）

> [!abstract] 本章主线
> 用一个**不再那么平凡的示例**，把 Scrum 的"两层结构（产品待办列表 + sprint 待办列表）"与 Kanban 的"一整条工作流在同一块板上"做完整对比，并给出**板设计的四问**与**单件流（one-piece flow）**的理想态。

#### 15.1 Scrum 的两层结构

| 层 | 内容 | 谁能改 |
|---|---|---|
| **Sprint backlog** | **只是整幅图景的一部分——展示团队在当前 sprint 期间在做什么** | **PO 可以看，但不能碰** |
| **Product backlog** | **PO 希望在未来 sprint 完成的事情的列表** | **PO 可以随时改，但改动要到下一个 sprint 才生效**（即改变正在进行的工作） |

**发布在哪里？**

- sprint 结束时，团队**"交付潜在可交付的代码"给 PO**。团队完成 sprint、做 sprint review，**自豪地向 PO 演示特性 A、B、C、D**。
- **PO 此时可以决定是否发布（ship）。**
- **最后这一步——真正发布产品——通常不包含在 sprint 内，因此在 sprint 待办列表中不可见。**

> [!warning] 易错点：Scrum 板上"看不见"的部分
> **"实际发布"通常不在 sprint 内，所以在 sprint backlog 上不可见**；而 **Kanban 板可以把整条工作流（含发布）都放在同一块板上**。这正是"发布节奏与迭代节奏解耦"的直观体现。

#### 15.2 Kanban 板的设计（示例逐列说明）

| 列 | 作用 | WIP 上限 / 规则 |
|---|---|---|
| **Backlog** | **只是一个通用的愿望清单**，**没有特定顺序** | PO 可随时改 |
| **Selected** | **包含高优先级条目** | **Kanban 上限为 2**——**任何时刻只能有 2 个高优先级条目**。**团队准备好开新条目时，从 "Selected" 取最上面那个**。**PO 可以随时改 Backlog 和 Selected 两列，但不能改其它列** |
| **Dev（拆成两个子列）** | **显示当前正在开发的内容** | **Kanban 上限为 3** |
| └ **Ongoing / Done 两个子列** | **为什么要把 Dev 拆成两列？** → **为了让生产（上线）团队知道他们可以把哪些条目拉进生产** | **Dev 的上限 3 由两个子列共享** |

> [!tip] 网络比喻（原文给出的绝佳记忆锚点）
> **"In network terms, the Kanban limit corresponds to 'bandwidth' and lead time corresponds to 'ping' (or response time)."**
> ——用网络术语打比方：**Kanban 上限 ↔ 带宽（bandwidth）**；**lead time ↔ ping（响应时间）**。

**共享上限的妙处（原文推演）**：

- 假设 **"Done" 里有 2 个条目** → 那么 **"Ongoing" 里只能有 1 个**。
- 后果：**会出现过剩产能**——**有开发人员本可以开新条目，但因为 Kanban 上限而不被允许**。
- 效果：**这给了他们强烈的激励去集中精力帮忙把东西推进生产、清空 "Done" 列、最大化流动**。
- **这个效应是漂亮且渐进的**：**"Done" 里的东西越多，"Ongoing" 里允许的东西就越少**——**帮助团队把注意力放在正确的事情上**。

#### 15.3 One-piece flow（单件流）

> [!note] 定义（原文）
> **单件流是一种"完美流动"的场景**，**一个条目在板上流动，从不会卡在队列里**。这意味着**每一刻都有人在处理那个条目**。

- 示例态：**B 正在被开发，A 正在被放入生产**。**每当团队准备好处理下一个条目，他们就问 PO 哪个最重要，并立即得到答复**。
- **如果这个理想场景持续下去，我们就可以去掉 "Backlog" 和 "Selected" 两个队列，得到真正短的 lead time！**

> [!note] Cory Ladas 的金句（原文引用）
> **"The ideal work planning process should always provide the development team with best thing to work on next, no more and no less".**
> ——**理想的工作计划过程，应当总是为开发团队提供"下一件最该做的事"，不多也不少。**

> [!warning] 易错点：WIP 上限在理想态下是"不用"的
> **"The WIP limits are there to stop problems from getting out of hand, so if things are flowing smoothly the WIP limits aren't really used."**
> ——**WIP 上限的存在是为了防止问题失控；如果一切流动顺畅，WIP 上限其实并不会被用到。**

> [!info] 建议复习原书图表：第 60-62 页 - "One day in Kanban-land" 系列图
> 语料中该系列图（p60/61/62）**仅有页面标记而无文字**，属**图像页**。
> 核心结论：**Kanban 板不是静态的**——**一天之内卡片随拉动不断右移，WIP 上限迫使团队在"卡住"时去修瓶颈而不是继续拉新活**。

#### 15.4 Kanban 板必须长成这样吗？（板设计四问）

> **No, the board above was just an example!（不，上面的板只是个例子！）**
> **Kanban 唯一规定的就是：工作流必须是可视化的，且 WIP 必须被限制。**
> **目的是：创造贯穿系统的平滑流动，并最小化 lead time。**

因此你需要**定期提出以下问题**：

**问题 1：我们应该有哪些列？**

- **每一列代表一个工作流状态，或两个工作流状态之间的一个队列（缓冲）**。
- **从简单开始，按需增加列。**

**问题 2：Kanban 上限应该是多少？**

| 信号 | 判断 | 该做什么 |
|---|---|---|
| **当"你那一列"的 Kanban 上限已满而你没事可做** | — | **开始寻找下游的瓶颈（即板上右侧堆积的条目）并帮忙修复瓶颈** |
| **如果没有瓶颈** | **这是一个信号，表明 Kanban 上限可能太低了**——因为**设这个上限的初衷就是为了降低"喂给下游瓶颈"的风险** | 考虑调高 |
| **如果你注意到很多条目长时间静止不动、没人处理** | **这是一个信号，表明 Kanban 上限可能太高了** | 考虑调低 |

> [!note] 两条对称的口诀（必背）
> - **Too low kanban limit => idle people => bad productivity**（上限太低 ⇒ 人闲置 ⇒ 产能差）
> - **Too high kanban limit => idle tasks => bad lead time**（上限太高 ⇒ 任务闲置 ⇒ lead time 差）

**问题 3：Kanban 上限有多严格？**

| 态度 | 做法 |
|---|---|
| **严格规则派** | 有些团队把它们当作**严格规则**（**团队不得超越上限**） |
| **指南/讨论触发器派** | 有些团队把它们当作**指导方针或讨论触发器**（**打破 kanban 上限是允许的，但应该是一个有具体理由的、经过有意思考的决定**） |

> **"So once again, it's up to you. I told you Kanban wasn't very prescriptive right?"**（再说一次，这取决于你。我说过 Kanban 不那么规定性的，对吧？）

### 16. Summary of Scrum vs. Kanban（p65）

> [!abstract] 本章是 Part I 的收官对比总表，**建议整表默写**。

#### 16.1 Similarities（共同点，8 条）

| # | 共同点 |
|---|---|
| 1 | **Both are Lean and Agile.**（两者都是精益且敏捷的） |
| 2 | **Both use pull scheduling.**（两者都使用拉动式排程） |
| 3 | **Both limit WIP.**（两者都限制 WIP） |
| 4 | **Both use transparency to drive process improvement.**（两者都用透明度驱动过程改进） |
| 5 | **Both focus on delivering releasable software early and often.**（两者都聚焦于尽早且频繁地交付可发布软件） |
| 6 | **Both are based on self-organizing teams.**（两者都基于自组织团队） |
| 7 | **Both require breaking the work into pieces.**（两者都要求把工作拆成小块） |
| 8 | **In both, the release plan is continuously optimized based on empirical data (velocity / lead time).**（两者中，发布计划都基于经验数据持续被优化——velocity / lead time） |

#### 16.2 Differences（差异表，13 条对照）

| # | **Scrum** | **Kanban** |
|---|---|---|
| 1 | **Timeboxed iterations prescribed.**（规定时间盒迭代） | **Timeboxed iterations optional.**（时间盒迭代可选）**可以为计划、发布、过程改进设置各自独立的节奏；可以是事件驱动而非时间盒** |
| 2 | **Team commits to a specific amount of work for this iteration.**（团队对本迭代承诺一个特定工作量） | **Commitment optional.**（承诺可选） |
| 3 | **Uses Velocity as default metric for planning and process improvement.** | **Uses Lead time as default metric for planning and process improvement.** |
| 4 | **Cross-functional teams prescribed.** | **Cross-functional teams optional. Specialist teams allowed.**（允许专家团队） |
| 5 | **Items must be broken down so they can be completed within 1 sprint.** | **No particular item size is prescribed.** |
| 6 | **Burndown chart prescribed**（规定燃尽图） | **No particular type of diagram is prescribed** |
| 7 | **WIP limited indirectly (per sprint)**（间接限制 WIP，按 sprint） | **WIP limited directly (per workflow state)**（直接限制 WIP，按工作流状态） |
| 8 | **Estimation prescribed**（规定估算） | **Estimation optional**（估算可选） |
| 9 | **Cannot add items to ongoing iteration.**（不能往进行中的迭代加条目） | **Can add new items whenever capacity is available**（只要产能可用就可以加新条目） |
| 10 | **A sprint backlog is owned by one specific team**（sprint 待办列表由某个特定团队拥有） | **A kanban board may be shared by multiple teams or individuals**（kanban 板可由多个团队或个人共享） |
| 11 | **Prescribes 3 roles (PO/SM/Team)** | **Doesn't prescribe any roles** |
| 12 | **A Scrum board is reset between each sprint**（每个 sprint 之间重置） | **A kanban board is persistent**（持久存在） |
| 13 | **Prescribes a prioritized product backlog**（规定有优先级的产品待办列表） | **Prioritization is optional.**（优先级排序可选） |

> [!note] Part I 收尾（原文）
> **"There. That's it. Now you know the differences. But it ain't over yet, now it's time for the best part! Put on your boots, it's time to jump into the trenches with Mattias and see what this looks like in practice!"**
> ——**穿上靴子，跟 Mattias 一起跳进战壕，看看这在实践中长什么样！**

---

## Part II – Case study（案例篇）

> [!tip] Part II 定位（p69）
> 副标题：**"Kanban in real life"**。这是一个**我们如何学着用 Kanban 改进的故事**。
> **起步时资料很少，连 Google 博士都让我们空手而归。**

> [!note]  disclaimer（作者唯一的免责声明）
> **"Whatever solution you deploy, make sure they address your specific problems."**
> ——**无论你部署什么解决方案，确保它们针对的是你自己的具体问题。**
>
> **延伸阅读建议（原文）**：强烈推荐看看 **David Anderson 的工作，例如关于 "classes of service"（服务类别）**。
> /Mattias Skarin

### 17. The nature of technical operations（p71）

> [!abstract] 本章主线
> 讲清**技术运维（technical operations）工作的特殊性质**——这是后面所有 Kanban 设计决策的约束来源。

| 特征 | 说明 |
|---|---|
| **7×24 on-call 的责任感** | **如果你曾经 7×24 待命过，你就能体会到管理生产环境所感受到的那份责任** |
| **半夜也要顶上** | **不管你是不是问题的制造者，你都被期望在半夜把状况处理掉**。没有人知道是谁的锅，**所以他们才打电话给你** |
| **你不是系统的创造者** | **硬件、驱动、操作系统或定制软件都不是你写的** |
| **可选项很有限**（四条） | ① **缩小问题范围**；② **限制影响**；③ **保存重现问题所需的证据**；④ **等待造成麻烦的负责人来重现并解决你刚目睹的问题** |

> [!note] 核心结论
> **"For technical operations, the speed and accuracy of both the responsiveness and the problem-solving are key."**
> ——**对技术运维而言，响应速度与问题解决的速度与准确性，两者都是关键。**

> [!warning] 为什么这对方法选择是决定性的
> 运维工作的到达是**事件驱动的、不可预测的**——这正是第 13 页引言中那支团队"**无法承诺 2 周计划**"的根本原因，也是后文选择 Kanban（而非 Scrum 迭代）的**情境依据**。

### 18. Why on earth change?（p73）

> [!abstract] 本章主线
> **开发侧先做了 Scrum 改进 → 软件开始流动、性能提升 → 压力被放大到下游的技术运维 → 运维成为瓶颈 → 必须两边一起改进。**

#### 18.1 变更的背景链条

| 时间 / 阶段 | 发生了什么 |
|---|---|
| **2008 年** | 我们的一家客户（**一家斯堪的纳维亚的游戏开发组织**）经历了**一整套过程改进** |
| 改进内容之一 | **把 Scrum 推广到开发组织**，并**逐块清除那些阻碍开发团队交付软件的障碍** |
| 直接后果 | **软件开始流动、性能提升** |
| **放大效应** | **这放大了下游技术运维身上的压力** |
| 运维角色的转变 | **以前技术运维团队多半只是站在旁边看着**，**现在他们越来越多地作为开发过程中的一个积极参与方被卷入** |

> [!info] 建议复习原书图表：第 73 页 - 图 1（技术运维的组织构成）
> 核心结论：**技术运维由三支团队组成——DBA（数据库管理员）、系统管理员（system administrators）、二线支持（second line support）。**
> 这个"**三支专业团队而非一个跨职能团队**"的结构，是后面板设计与 WIP 设计必须绕开的现实约束。

#### 18.2 为什么要改（两条理由）

| # | 理由 |
|---|---|
| 1 | **只帮开发团队已经不够了。如果我们继续只关注开发团队，这会导致由技术运维团队负责的关键基础设施改进发生延迟** → **两个领域都需要改进** |
| 2 | **开发团队的进展意味着经理们被越来越多地要求帮忙做分析和对想法给反馈** → **他们用于实时任务优先级排序和问题解决的时间变少了**。**管理团队意识到，他们必须在局势变得不可收拾之前采取行动** |

> [!note] 考点：一个典型的"局部优化"陷阱
> **只优化开发而不优化运维 → 交付链条在下游被堵住，整体交付反而更慢。** 这正是约束理论（TOC）中"**优化非瓶颈环节等于什么都没优化**"的现实版本。

### 19. Where do we start?（p75）

> [!abstract] 本章主线
> **起点是去问客户**——即开发团队（他们是技术运维的客户）。本章给出**开发看运维**与**运维看开发**两边的"原话"。

#### 19.1 提问方式

- **一个好的起点是去问开发团队**（他们是技术运维的客户）。
- 问题：**"What are the top three things that come to mind when you think about 'operations'?"**（**当你想到"运维"时，脑子里最先冒出来的三件事是什么？**）

#### 19.2 Development's view of operations（开发眼中的运维）

| 原话（原文列举） |
|---|
| **"Variable knowledge"**（知识水平参差） |
| **"Their workflow system sucks"**（他们的工作流系统很烂） |
| **"Very competent when it comes to infrastructure"**（在基础设施方面非常能干） |
| **"What are the guys doing?"**（那帮家伙到底在干嘛？） |
| **"They want to help, but actually getting help is hard"**（他们想帮忙，但实际获得帮助很难） |
| **"Needs many emails to do simple stuff"**（做点简单的事要发好多封邮件） |
| **"Projects take too long"**（项目耗时太长） |
| **"Difficult to contact"**（很难联系上） |

> [!note] 一句话总结（原文）
> **"In brief, that was development's view of operations."**
> 核心矛盾：**能力被认可（基础设施很能干），但"可见性"和"可获得性"极差——不知道他们在干嘛、很难联系、要发很多邮件。**
> **这正是 Kanban 要解决的问题类型：可视化 + 限制 WIP + 缩短 lead time。**

#### 19.3 Operations view of development（运维眼中的开发）

| 原话（原文列举） |
|---|
| **"Why aren't you using the existing platform's advantages?"**（你们为什么不好好利用现有平台的优势？） |
| **"Let's make releases a less heavy affair!"**（让发布别那么沉重吧！） |
| **"We are hurt by your bad quality!"**（我们被你们糟糕的质量所伤害！） |

> [!warning] 核心发现（原文）
> **"They ought to change" – was a common theme in the arguments from both sides.**
> ——**"他们才该改"是双方争论中共同的主题。**
> **显然，如果我们想在解决共同问题上取得进展，这种心态必须改变。**

> [!note] 积极的一面与作者的判断
> 积极信号：**"very competent when it comes to infrastructure"（在基础设施方面非常能干）**——**这表明对其核心能力存在信任**。
> 作者的结论：**这让我相信，如果我们创造出合适的工作条件，"我们对他们"（us vs. them）的心态是可以被修复的**。
> **一个可行的选项是：消除过度劳累（overwork），并聚焦于质量。**

### 20. Getting going（p77）

> [!abstract] 本章主线
> **选方法的决策过程**：Scrum 还是 Kanban？答案是 Kanban——**因为运维每天都要重排优先级，sprint 装不下**。

#### 20.1 起步时的唯一确定性

> **"The only thing we knew for certain: where we start won't be where we end up."**
> ——**我们唯一确定的一件事是：起点不会是终点。**

#### 20.2 顾问的自我定位（方法论上的重要态度）

| 要点 | 说明 |
|---|---|
| **作者背景** | **我是开发出身，所以我当然对运维的工作性质知之甚少** |
| **不当做法** | **我不打算"冲进去然后开始改东西"（storm in and start changing things）** |
| **需要的方式** | **一种不那么对抗性的方式**，它仍需**教会我们相关的东西、丢弃不相关的东西，并且易学** |

#### 20.3 两个候选方案的评估

| 候选 | 评估 |
|---|---|
| **1. Scrum** | **这在开发团队中运行良好** |
| **2. Kanban** | **新的、未经检验的**，但**与我们当时所欠缺的精益原则很契合** |

#### 20.4 决策与理由

- **在与经理们的讨论中，Kanban 与精益原则似乎契合我们试图解决的问题。**
- **从他们的角度看，sprint 不会很合适，因为他们每天都在做重新优先级排序。**
- **所以 Kanban 是合乎逻辑的起点，即使它对我们所有人来说都是一只新动物。**

> [!note] 考点：为什么运维选 Kanban 而不选 Scrum（一句话）
> **运维的优先级重排是"每天"发生的（daily basis），而 sprint 要求在一个迭代内范围固定** → **结构性不匹配**。
> 这与第 13 页引言中"我们总是完不成 sprint"的诊断是一致的。

### 21. Starting up the teams（p79）

> [!abstract] 本章主线
> **如何启动团队？**——先办一场**半天工作坊（half-day workshop）**，用 **Fist of Five** 做共识投票。

#### 21.1 风险与两难

| 风险 | 说明 |
|---|---|
| **没有手册** | **当时外面没有关于如何上手的手册** |
| **做错的代价** | **做错了风险很大**——**除了错过改进之外，我们面对的是一个生产平台，上面的人是高度专业化、技能高超且难以替代的** |
| **绝对不能做的事** | **疏远他们（Alienating them）是个非常糟糕的主意** |

**两个选项**：

1. **直接开干，后果出现了再处理？**
2. **还是先办一场工作坊？**

> **"It was obvious to us - we should do the workshop first."**（对我们来说答案很明显——我们应该先办工作坊。）

#### 21.2 工作坊的设计约束与决定

| 约束 / 决定 | 说明 |
|---|---|
| **难点** | **要让整个技术运维团队都参加工作坊是个挑战——谁来接电话呢？**（who answers if someone calls?） |
| **最终决定** | **办一场半天工作坊**，并且**保持简单、以练习为基础（keep it simple and exercise-based）** |

#### 21.3 工作坊的收益与做法

| 收益 | 说明 |
|---|---|
| **收益 1** | **帮助我们把问题尽早暴露出来（surface our problems early）** |
| **收益 2** | **提供了一个高信任的环境，在其中可以直接与团队成员讨论各种影响** |

- **现实情况**：**并不是每个人都对改变当前的工作方式特别热心**，但**大多数团队成员愿意尝试**。
- **做法**：**我们执行了一场工作坊，演示了最重要的原则，并做了一个缩小版的 Kanban 模拟（a scaled-down Kanban simulation）。**

#### 21.4 Fist of Five（共识投票法）

- **做法**：**工作坊结束时，我们做了一次 "fist of five" 投票，以检查团队是否愿意真的尝试一下**。
- **结果**：**此时没有人提出反对，因此我们获得了继续推进的许可。**

> [!note] Fist of Five 的完整定义（原文括号注释，必背）
> **Fist of Five 是一种建立共识的技术**：**每位参与者用 1–5 根手指表示自己的同意程度**。
>
> | 手指数 | 含义 |
> |---|---|
> | **5** | **强烈同意** |
> | **3** | **同意但有所保留** |
> | **1** | **强烈不同意** |
>
> **共识成立的条件：小组中每个人都至少举起 3 根手指。**

### 22. Addressing stakeholders（p81）

> [!abstract] 本章主线
> **干系人也会受影响——因为团队会开始"说不"了。** 必须**提前沟通**，尤其要处理**支持团队（support team）**这个特殊干系人。

#### 22.1 为什么必须提前谈

- **干系人很可能也会受到 Kanban 实施的影响**。
- **尽管如此，这些改变会是往好的方向**：它意味着团队会开始
  1. **对他们无法完成的工作说"不"**；
  2. **开始为质量挺身而出**；
  3. **从团队的待办列表中移除低优先级条目**。
- **尽管如此，事先讨论总是一个好主意。**

#### 22.2 三类干系人的不同态度

| 干系人 | 态度 | 原因 |
|---|---|---|
| **最近的两类干系人：一线支持（first-line support）与部门经理** | **已经对推进持积极态度** | **因为他们参加了工作坊** |
| **开发团队** | **同样积极** | **他们本来就多少预期会有改进** |
| **支持团队（the support team）** | **情况不同** | 见下 |

#### 22.3 支持团队的特殊情况（重点）

| 要点 | 说明 |
|---|---|
| **最显著的问题** | **他们工作过载（overloaded with work）** |
| **业务性质** | **他们处理客户问题，且公司承诺对所有问题都要响应（a commitment to respond to all issues）** |
| **冲突点** | **如果我们实施 Kanban 并开始强制执行 WIP 上限，这种情况很可能会改变** |

#### 22.4 沟通做法与结果

- **我们与关键干系人会面，陈述了我们的意图、预期收益与可能的后果。**
- **结果**：**令我宽慰的是，我们的想法普遍被很好地接受了**，有时还会得到"**如果我们终于能把这些问题了结掉就太好了**"这样的评语。

> [!warning] 易错点：公司"对所有问题都要响应"的承诺 vs WIP 上限
> **这是一个真实冲突**：**WIP 上限意味着"产能满时不接新活"**，而**公司承诺"所有问题都响应"**。
> 原文给出的解法是**提前沟通 + 设立 overflow 区（见第 25 章）**，而不是单方面硬推。

### 23. Constructing the first board（p83）

> [!abstract] 本章主线
> **搭板方法：标准做法是先做价值流图（value-stream map），但他们用了更简单的办法——与经理一起在纸上画一块样板 Kanban 板。**

#### 23.1 两种起步方式

| 方式 | 说明 |
|---|---|
| **标准做法** | **一个开始构建 Kanban 板的好方法是做价值流图（value-stream map）**。**它基本上是价值链的可视化**，**提供对工作状态、流动以及穿过系统的时间（周期时间 cycle time）的洞察** |
| **他们实际的做法** | **我们从更简单的开始**：**与经理一起在纸上画一块样板 Kanban 板**，**评审了几次，然后就开干了** |

#### 23.2 此阶段提出的四个问题（必背）

1. **What types of work do we have?**（我们有哪些类型的工作？）
2. **Who handles it?**（谁来处理？）
3. **Should we share responsibility across different work types?**（我们是否应该跨不同工作类型共享责任？）
4. **How do we deal with shared responsibility given specialized skills?**（在技能专业化的前提下，我们如何处理共享责任？）

> [!note] 关键设计决定
> **因为不同类型的工作有不同的服务级别协议（SLA），让每支团队自己控制自己板的设计，感觉是很自然的。**
> **列和行是他们自己定出来的。**

#### 23.3 是否跨工作类型共享责任

| 选项 | 说明 |
|---|---|
| **方案 A（分离）** | **"我们是否应该让团队中固定的一部分人处理直接的问题（反应式工作 reactive work），而让团队其余的人专注于项目（主动式工作 proactive work）？"** |
| **方案 B（共享，最终选择）** | **我们最初决定尝试共享责任** |
| **选择 B 的关键理由** | **我们已经识别出：团队成员的自组织、持续学习与知识传递，对维持增长是必不可少的** |
| **方案 B 的缺点** | **可能对每个人造成干扰（potential disruptions for everybody）**，但**这是我们当时能想到的最好的起步方案** |
| **补充观察** | **当我们办工作坊时，团队实际上已经围绕这个问题自组织了**：**他们让一个人处理即时请求，其余人处理更大的问题** |

#### 23.4 第一块 Kanban 板的布局（非典型布局）

> [!info] 建议复习原书图表：第 84 页 - 图 2（第一版 Kanban 板模型）
> 核心结论：**这块板的流向是"向上"的（像水中的气泡 bubbles in water），而不是更典型的"从左到右"**；**优先级从左到右排列**。
> **WIP 的计法是：把"work in progress"行里的任务总数加起来（图中以黑圈标出）。**
> 该模型受到了 **Linda Cook** 所报告经验的影响。

> [!info] 建议复习原书图表：第 85 页 - 图 3（系统管理团队的第一块 Kanban 板）
> 语料中该图为**图像页，无文字**；核心结论：**不同团队的板长得不一样——"并非所有 Kanban 板都长一个样。所有板都从一张简单的草图开始，并在过程中演进。"**

#### 23.5 行（工作流状态）的定义

| 行 | 定义方式 |
|---|---|
| **Backlog** | **经理判定为"需要做的"那些故事（stories）** |
| **Ready for WIP** | **已经估算过、并被拆分为最大 8 小时的任务的那些故事** |
| **Work in progress** | **带有 WIP 上限的那一行**。**我们开始时用的上限是 `2 × teamsize − 1`（−1 是为了协作）**。**所以一个 4 人团队的 WIP 上限是 7** |
| **Done** | **用户可运行（Runnable by user）** |

#### 23.6 列（工作类型）的定义

| 列 | 定义方式 |
|---|---|
| **Release** | **帮助开发团队发布软件** |
| **Support** | **来自其它团队的较小请求** |
| **Unplanned** | **未预料到、需要去做但没有明确归属者的工作**，例如**较小的基础设施改进** |
| **Project A** | **较大的技术运维项目**，例如**更换 staging 环境的硬件** |
| **Project B** | **另一个较大的项目** |

> [!note] 结论（原文）
> **"Not all of the Kanban boards looked the same. All started out with a simple sketch and evolved along the way."**

### 24. Setting the first Work In Progress (WIP) limit（p87）

> [!abstract] 本章主线
> **第一个 WIP 上限给得很宽松（2n−1），并且明确接受"猜不准"——靠看板来逐步调。**

#### 24.1 起步策略

| 要点 | 说明 |
|---|---|
| **第一个 WIP 上限相当宽松（quite generous）** | — |
| **理由** | **通过可视化流动，我们就能看到并亲身经历发生了什么**；**而我们不太可能从一开始就猜出最佳上限** |
| **调整机制** | **随着时间的推移，每当我们找到充分的理由，就会调整 WIP 上限**——**而我们要做的只是指着板子（all we needed to do was point at the board）** |

#### 24.2 第一个 WIP 上限公式：2n−1

- **公式**：**`2n − 1`**，其中 **n = 团队成员数**，**−1 是为了鼓励合作（cooperation）**。
- **为什么用这个公式？** 原文坦承：**"Simple, we had no better idea ☺"**（很简单，我们没有更好的主意）。**而且它作为起点似乎不具争议性。**

> [!note] 这个公式的真正用途：对外解释
> **该公式给任何试图把工作推给团队的人提供了一个简单且合乎逻辑的解释：**
> **"…so given that each team member can work on at most two things at the same time, one active and one waiting, why would you expect them to take on more?"**
> ——"**既然每个团队成员最多只能同时做两件事（一件在做的、一件在等的），你凭什么指望他们接更多？**"

> [!tip] 回顾性结论（原文）
> **"Looking back, any generous limit would have worked for starters. By monitoring the Kanban board it is easy to figure out the right limits along the way."**
> ——**回头看，任何宽松的上限用于起步都可以。通过盯 Kanban 板，很容易在过程中摸出正确的上限。**

#### 24.3 两条重要的实践观察

| 观察 | 结论 |
|---|---|
| **用故事点定义 WIP 上限是没用的** | **"it was useless to define the WIP limit in story points. That was just too hard to keep track of."**——**唯一容易跟踪的上限就是简单地数条目数（= 并行任务数）** |
| **支持团队改用"按列"定义 WIP** | **对支持团队，我们使用按列定义的 WIP**，**因为当上限被突破时我们需要更快的反应** |

> [!info] 建议复习原书图表：第 87 页 - 图 4（DBA 与系统管理团队的 WIP 上限施加方式）
> 核心结论：**对这两支团队，WIP 是"跨工作类型只设一个上限"（one limit across work types）**——即**整个 Work in progress 行共用一个上限**，而不是每列各设一个。

### 25. Honoring the Work In Progress (WIP) limit（p89）

> [!abstract] 本章主线
> **遵守 WIP 上限"理论上听起来容易，实践上是件难事"——因为它意味着在某个阶段要说"不"。** 本章给出**两个应对手段**。

> [!warning] 核心难点（原文原话）
> **"While respecting a WIP limit sounds easy in theory, it's a tough deal to honor in practice. It means saying 'no' at some stage."**

#### 25.1 手段一：在板前讨论（Discuss at the board）

| 要点 | 说明 |
|---|---|
| **触发** | **如果发现了一次违规（violation）** |
| **做法** | **我们会把干系人带到板前，问他们想达成什么** |
| **早期最常见的原因** | **仅仅是缺乏经验（inexperience）** |
| **另一类原因** | **有些情况下我们发现是优先级观点不同**，**典型案例是某个在特定领域工作的专家型团队成员** |
| **效果** | **这些是我们唯一经历到摩擦（friction）的时候**；**大多数时候，问题在板前讨论时就当场解决了** |

#### 25.2 手段二：设置 overflow（溢出）区

**适用条件**：**如果说"不"太对抗性，且移除条目很难**。

**做法**：**当 WIP 上限被突破时，把低优先级条目移到板上的一个 "overflow" 区**。

**适用于 overflow 任务的两条规则**：

1. **They have not been forgotten; whenever we have time we will deal with them.**
   （**它们没有被遗忘；只要我们有时间就会处理它们。**）
2. **If we drop them, you will be informed.**
   （**如果我们把它们砍掉，会通知你。**）

> [!warning] 反直觉的真实结果（必背）
> **"After just two weeks it was obvious that the overflow items wouldn't get dealt with ever, so with the support of the team manager these could be finally be removed."**
>
> ——**仅仅两周之后就很明显了：overflow 里的条目永远不会被处理**；**于是，在团队经理的支持下，这些条目最终可以被移除。**
>
> 结论：**overflow 区不是一个"暂存区"，而是一个"优雅地让低优先级工作自然死亡并公开透明地通知干系人"的机制。**

> [!info] 建议复习原书图表：第 90 页 - 图 5（支持团队的 Kanban 板草图）
> 核心结论：**overflow 区位于板的最右侧**——**物理位置本身就传达了"这些是最不可能被做的"。**

### 26. Which tasks get on the board?（p91）

> [!abstract] 本章主线
> **不是所有工作都上板**——**只有大于 1 小时的任务才上板**，其余视为"白噪声（white noise）"。

| 决策 | 说明 |
|---|---|
| **决定** | **我们很早就决定不把团队做的所有工作都加到板上** |
| **理由** | **如果把"接个电话""去倒杯咖啡"这类事也监控起来，会把 Kanban 变成一个管理怪物（administrative monster）** |
| **原则** | **"We were here to solve problems, not create problems ☺"**（我们是来解决问题的，不是来制造问题的） |
| **具体规则** | **只把大于 1 小时的任务贴上板**；**小于 1 小时的一切都被视为"白噪声"（white noise）** |
| **效果** | **这个 1 小时界限实际上运行得相当好，并且是为数不多的、一直没变过的东西之一** |
| **伏笔** | **（我们后来不得不修正关于"背景噪声有多大影响"的假设，但那是以后的事了）** |

> [!info] 建议复习原书图表：第 91 页 - 图 6（起步时对总产能消耗的假设）
> 核心结论：**起步时假设总产能主要被两类工作消耗——较大的（项目）与较小的（支持）**；
> **跟踪项目的 velocity 可以在需要时给出交付日期的指示**；
> **"白噪声"（小于 1 小时的小支持、会议、倒咖啡、帮同事）被假定为总会存在**。
> **这个假设后来被修正（见第 31 章）。**

### 27. How to estimate?（p93）

> [!abstract] 本章主线
> **估算方式没有唯一答案**——原文列出 5 种流派；他们**起步选了故事点**，但**团队实际上把故事点当成"人小时"用**；后来**经理们逐渐不再要求前置估算**。

#### 27.1 五种估算流派（原文列举）

| # | 流派 |
|---|---|
| 1 | **Estimate regularly.**（定期估算） |
| 2 | **Estimate when there is need to.**（有需要时才估算） |
| 3 | **Use ideal days/story points for estimates.**（用理想日 / 故事点估算） |
| 4 | **Estimates are uncertain, use T-shirt sizes (Small, Medium, Large).**（估算是不确定的，用 T 恤尺码：S/M/L） |
| 5 | **Don't estimate, or estimate only when there is a cost of delay that justifies it.**（不估算，或只在"延迟成本"值得时才估算） |

> [!note] 原文定位
> **"This is an ongoing topic; and there is certainly more than one answer"**——这是一个持续性的话题，肯定不止一个答案。

#### 27.2 他们的选择与演变

| 阶段 | 做法 |
|---|---|
| **起步** | **略受 Scrum 影响**（毕竟我们是从那里来的），**决定从故事点开始** |
| **实践中的偏差** | **但在实践中，团队把故事点等同于人小时（man-hours）**（**这对他们来说感觉更自然**） |
| **早期** | **所有故事都被估算** |
| **演变后** | **随着时间的推移，经理们学到：只要他们把并行项目数保持在低位，就不会让干系人干等**。他们还学到：**万一发生突发变化，他们可以重排优先级并处理问题** |
| **结果** | **"估算一个交付日期"的需求不再是大事** → **这导致经理们不再要求前置估算（up-front estimates）**；**他们只在担心会让人干等时才要求** |

#### 27.3 一个真实案例：板子如何当场推翻经理的承诺

| 步骤 | 经过 |
|---|---|
| 1 | 早期某次，**一位经理在电话的压力下，承诺一个项目"本周末前"交付** |
| 2 | **由于该项目在 Kanban 板上，估算进度很容易（数一下完成了多少个故事）** |
| 3 | **结论：一周后大约完成了 25%** |
| 4 | **因此还需要额外三周** |
| 5 | **面对这个事实，经理改变了该项目的优先级，停掉了并行的工作，从而使交付成为可能** |

> [!note] 金句
> **"Always check with the board ☺"**（永远先跟板子核对一下）

#### 27.4 估算的规模代表什么：lead time 还是 work time？

| 问题 | 答案 |
|---|---|
| **他们的故事点代表什么？** | **代表工作时间（work time）**——**即我们预期这个故事需要多少小时的不受打扰的努力**；**不是 lead time（也不是日历时间或等待的小时数）** |
| **那怎么得到 lead time？** | **通过度量每周到达 "done" 的故事点数（velocity），我们就可以推导出 lead time** |
| **是否重估？** | **每个新故事只估算一次，在执行过程中不修改故事估算** → **这样可以最小化团队花在估算上的时间** |

### 28. So how did we work, really?（p95）

> [!abstract] 本章主线
> **Kanban 本身几乎不约束你怎么工作**。他们的做法是**安排两个定期事件：每日站会 + 每周迭代计划**。

#### 28.1 Kanban 的自由度与两种取向

> **"Kanban is really very unconstrained, you can work in all sort of ways."**
> - **取向 A**：**让团队按"基于时间的活动"工作**；
> - **取向 B**：**你也可以选择"当势头积累到足以证明值得做时才做某项活动"**。

> [!info] 建议复习原书图表：第 95 页 - 图 7（事件触发的规划/估算）
> 核心结论：**当 backlog 里到达 3 个任务时，就触发一次规划/估算事件**——这是**事件驱动而非时间驱动**的节奏设计示例。

#### 28.2 他们选择的两个定期事件

| 事件 | 频率 | 目的 |
|---|---|---|
| **Daily standup（每日站会）** | 每天 | **团队在板前开会，目的是暴露问题，并帮助对其他团队成员的任务形成共同视图** |
| **Weekly iteration planning（每周迭代计划）** | 每周 | **用于规划与持续改进** |

> **"This worked well for us."**（这对我们很有效。）

#### 28.3 每日站会的具体机制

| 要点 | 说明 |
|---|---|
| **形式** | **与 daily scrum 类似** |
| **时序** | **在每日的 "Scrum of Scrums" 会议之后进行**，**该会议有所有团队（开发、测试、运维）参加** |
| **Scrum of Scrums 的输入价值** | **给 Kanban 团队提供了重要输入**，例如**哪些问题应该先处理**、**哪个开发团队此刻最痛苦** |
| **经理参与度的演变** | **一开始经理们经常参加这些每日站会，提出解决方案并做优先级决策**；**随着时间的推移，随着团队越来越善于自组织，经理们参加得越来越少**（**但需要时并不远**） |

> [!note] 考点：经理参与度下降是"成功的信号"
> **经理从"常驻站会做决策"→"渐少出席但随叫随到"**，这本身就是**团队自组织能力成熟**的标志。

#### 28.4 每周迭代计划的机制

| 要点 | 说明 |
|---|---|
| **为什么固定每周一次** | **我们把它固定在每周的固定时间，因为我们发现：如果不把它计划进去，那段时间就会被其它优先级吃掉 ☺** |
| **另一个动机** | **我们也需要更多的团队交流** |

**典型议程（4 项）**：

1. **更新图表和板子**（**已完成的项目被移到 "Wall of Done"（完成之墙）**）；
2. **回顾上一周：发生了什么？为什么会这样？可以做些什么来改进？**；
3. **重新调整 WIP 上限（如果需要）**；
4. **任务分解与新项目的估算（如果需要）**。

> [!note] 本质定位
> **"Basically the iteration planning was a combined estimation and continuous improvement pulse."**
> ——**本质上，迭代计划是一个"估算 + 持续改进"的合体脉冲。**

#### 28.5 Team impediments（团队障碍）机制

**背景**：**中小型问题在一线经理的支持下当场就能解决**。但**要在复杂的基础设施类问题上保持推进力则是一场更艰难的考验**。

**做法**：**我们引入了让团队把最多 2 个 "team impediments"（团队障碍）指派给他们的经理的能力。**

**三条规则（必背）**：

| # | 规则 |
|---|---|
| 1 | **Manager can work on two slots at any single point of time.**（**经理在任何时刻只能处理 2 个槽位**） |
| 2 | **If both are full, you can add a new one as long as you remove the less important one.**（**如果两个都满了，你可以加一个新的，前提是你移除掉较不重要的那个**） |
| 3 | **Team decides when issue is solved.**（**由团队决定问题何时算解决**） |

> [!tip] 这套机制的效果（原文）
> **这是一个积极的变化。突然之间，团队能看到经理们正在努力帮他们解决哪怕是棘手的问题。他们可以指着障碍问"进展如何？"它们不会被遗忘，也不会被新的高优先级战略所压过。**

#### 28.6 一个真实障碍的完整处理过程

| 步骤 | 经过 |
|---|---|
| **问题** | **运维在怀疑有 bug 时，得不到他们所需要的开发人员的帮助**。**他们需要一个开发人员来帮忙定位系统哪一部分在造成问题**，但**由于开发人员正忙于 sprint 中开发新东西，问题不断堆积** |
| **影响** | **不出所料，运维觉得开发人员对质量不够上心** |
| **升级路径** | **这个障碍浮出水面后，先被升级到直线经理（line manager），然后进一步升级到部门经理（department manager）** |
| **解决** | **他安排了一次与开发负责人的会议。在随后的讨论中，经理们同意把质量放在第一位。他们设计出一个轮值（round-robin）支持方案——每个 sprint，有一个开发团队"on call"，随时可用来帮助运维** |
| **落地** | **在获得其经理们的支持后，开发负责人把一份联系人名单交给了支持团队** |
| **验证** | **他们立即对这个方案进行测试，怀疑这个计划行不通。但这次是真的——这次必要的准备工作已经做好了，该障碍被视为已解决。这给运维团队带来了极大的宽慰** |

> [!note] 核心结论
> **"impediment 机制"的价值不只是"把问题上抛"，而是**：① **限流（经理同时只处理 2 个）**；② **由团队判定是否解决（不被经理单方面关闭）**；③ **让"经理在帮我们"这件事变得可见**。

### 29. Finding a planning concept that worked（p99）

> [!abstract] 本章主线
> **计划扑克（planning poker）式的全员估算会议在运维团队中不奏效**——**通过实验，各团队独立演化出两种不同的估算流程**。

#### 29.1 一个转折点的故事（A story）

| 经过 | 说明 |
|---|---|
| **场景** | 我正和他们一起参加**第二次估算会议**。**团队卡在一个他们不知道该如何估算的项目上** |
| **卡点** | **未知因素太多，整个估算会议陷入停顿** |
| **顾问的选择** | **我没有介入并接管，而是请他们去改进这个流程以找到更好的解决方案** |
| **结果** | **在他们的经理带领下，他们接受了这个挑战，开始设计自己的解决方案** |
| **意义** | **这个事件是一个重要的转折点，一次重要的"胜利"（an important "win"）**，**他们由此发展成一个有信心的团队**。此后**他们演进得如此之快，以至于我们不得不让开道** |

**两个月后的回访（金句）**：

> 他们的经理在一次回顾之后找到我。"**I have a problem**" 他说，指着他们团队的 Kanban 板。"**We have no real problems, what shall we do?**"
> ——"**我们没有真正的问题了，我们该做什么？**"

> [!note] 顾问方法论考点
> **"不要介入接管（stepping in and taking charge），而是请团队自己改进流程"**——这是把"解决问题的方法"而不是"某个解法"留给团队。

#### 29.2 为什么计划扑克式估算不奏效（三条原因）

> **"Planning poker estimation sessions involving all team members did not work well for any of the operations teams."**

| # | 原因 |
|---|---|
| 1 | **Knowledge was spread too unevenly within the team.**（团队内知识分布太不均匀） |
| 2 | **Most often only one person was speaking.**（大多数时候只有一个人在说话） |
| 3 | **Team members wanted to address urgent issues which they had left at their desks.**（团队成员想去处理他们搁在工位上的紧急问题） |

> [!tip] 结果
> **但通过实验，各团队独立地提出了两种不同的估算流程。每一种对相应的团队都运作良好。**

#### 29.3 Approach 1 – Shifting and reviewing（轮转与评审）

| 步骤 | 做法 |
|---|---|
| 1 | **对每个项目/故事，指派一个"资深 + 初级"配对来估算它**（**即一个很了解该故事的人 + 一个不了解的人**）。**这有助于传播知识** |
| 2 | **其余团队成员选择他们想帮忙估算哪个故事**（**但每个故事上限 4 人，以保持讨论有效**） |
| 3 | **每个估算小组对自己的故事做任务分解，并在需要时进行估算** |
| 4 | **然后各小组交换故事，互相评审对方的工作**（**每组留一个人"留下来"向评审者解释本组的工作**） |
| 5 | **Done!** |

**效果**：**通常整个迭代计划会议大约花 45 分钟，且会议全程能量水平都很高**。**当故事被轮换、被新的眼睛评审时，通常会做出 1–2 处调整。**

#### 29.4 Approach 2 – senior high level pass, then estimation（资深者先做高层评审，再估算）

| 步骤 | 做法 |
|---|---|
| 1 | **两名资深团队成员在规划前先对该故事/项目做一次高层评审** |
| 2 | **他们会分析架构方案，并就问题选定一个方案** |
| 3 | **一旦定下来，团队就介入，以该方案为起点把故事分解成任务** |

> [!info] 建议复习原书图表：第 101 页 - 图 8（迭代计划中的任务分解与跨团队同行评审）
> 核心结论：**任务分解由"另一个团队做同行评审（peer-review by another team）"**——把评审环节**跨团队**化，是这套流程的关键设计。

### 30. What to measure?（p103）

> [!abstract] 本章主线
> **可度量的东西很多（cycle time、velocity、队列、燃尽图……），重要的问题是"哪些度量可以用来改进过程"。** 原文给出**四类候选度量的优缺点表**，并说明他们**实际选用了哪两个**。

#### 30.1 候选度量的 Pro / Con 对照表（必背）

| 候选度量 | **Pro（优点）** | **Con（缺点）** |
|---|---|---|
| **Cycle time**（周期时间：从需求被发现到需求被满足的时间） | **易度量**；**不需要估算**；**以客户为起点和终点** | **不考虑规模大小** |
| **Total velocity（aggregated across all work types）**（总 velocity，跨所有工作类型聚合） | **一个粗略但容易的指标**，用于看**改进方向与波动** | **不能帮助预测特定工作类型的交付日期** |
| **Velocity per work type**（按工作类型的 velocity） | **比总 velocity 更精确** | **要有用，必须从客户需求开始一直算到交付**；**相比总 velocity 跟踪起来要花更长一点时间** |
| **Queue lengths**（队列长度） | **需求波动的快速指示器**；**易于可视化** | **不能告诉你是"需求不均"还是"产能不均"造成的**；**队列为零反而可能表示产能过剩** |

> [!warning] 两条重要经验（原文）
> 1. **"We learned that burndown charts were overkill for any projects shorter than 4 weeks."**——**我们学到：对任何短于 4 周的项目，燃尽图都是杀鸡用牛刀（overkill）。**
> 2. **整体进度只需看 Kanban 板就能判断**（**backlog 里还有多少故事、done 了多少**）。

#### 30.2 他们实际选用的两个度量

| 选用度量 | 理由 |
|---|---|
| **Velocity per work type** | **容易度量且能胜任（simple to measure and does the job）** |
| **Queue lengths** | **是很好的领先指标（good leading indicators）**，因为**一旦你知道去哪里找，它们能被立刻发现** |

#### 30.3 关于累积流图（CFD）：他们没用

> [!note] 原文的两处表述（需注意——**存在轻微不一致，显式标注**）
> - p104：**"We didn't use a cumulative flow diagram, but that would have been interesting."**（**我们没有用累积流图，但那本来会很有意思。**）
> - p105：**"We did not use cumulative flow diagrams since the Kanban board and velocity chart gave us sufficient information, at least in our early phases of maturity."**（**我们没有用累积流图，因为 Kanban 板和 velocity 图已经给了我们足够的信息，至少在我们成熟度的早期阶段是这样。**）
>
> **两处结论一致（都没用），但理由的表述角度不同**：一处说"本来会很有意思（暗示有点遗憾）"，另一处说"板和 velocity 图已足够（暗示没必要）"。**复习时按"早期阶段不用 CFD，板和 velocity 图已够用"记忆。**

> [!info] 建议复习原书图表：第 104 页 - 图 9（Bottlenecks and opportunities）
> 核心结论：**黑色区域显示队列已经堆积，暴露出一个测试瓶颈**；**而 support 列的 backlog 中没有任何队列，表明新支持工作没有等待时间——这是高水平客户服务的好迹象。**
> 一句话：**看"哪里堆了"找瓶颈，看"哪里不堆"找过剩产能。**

> [!note] 后续补充
> **瓶颈、不均衡与过度劳累仍然可以容易地被识别出来，而解决这些问题让我们在前六个月里一直很忙。**

### 31. How things started to change（p107）

> [!abstract] 本章主线
> **引入 Kanban 三个月后的实际变化**：系统管理团队被评为 IT 部门"最佳表现团队"，并入选公司回顾的"正面体验"前三；同时揭示 **"one operations contact per team"** 这一关键自组织设计，以及**成熟度演进带来的新领导力挑战**。

#### 31.1 三个月后的硬结果（原文数据）

| 时间 | 结果 |
|---|---|
| **引入 Kanban 三个月后** | **系统管理团队被管理层评为 IT 部门的 "best performing team"（最佳表现团队）** |
| **同时** | **系统管理团队还被票选为公司回顾（company retrospective）中"正面体验"（positive experiences）的前三名之一** |
| **背景** | **公司回顾是一个全公司范围的活动，每 6 周举行一次**；**这是第一次有团队出现在前三名榜单上！** |
| **对比** | **而就在 3 个月前，这些团队还是大多数人在抱怨的瓶颈** |

**结论**：**服务质量（Quality of service）明显提升了。那这是怎么发生的呢？**

#### 31.2 关键转折：所有人开始往一处使劲

> [!note] 原文给出的原因
> **"The essential moment was when everyone started pulling together. Managers provided a clear focus and protected the team from work that didn't belong there, and the teams took responsibility for quality and deadlines."**
>
> - **经理们**：**提供了明确的焦点**，并**保护团队免受不属于那里的工作的干扰**；
> - **团队们**：**对质量和截止期限负起责任**。
>
> **这大约花了三到四个月才浮现出来，但之后就流动顺畅了。**

> [!warning] 诚实的边界（原文）
> **"It's not like every problem in the world was gone (that would put us all out of work, right? ☺) - but we faced new challenges such as 'how do we keep a team motivated to improve (when they are no longer the bottleneck)?'"**
> ——并不是世界上所有问题都消失了（那样我们都要失业了），**但我们面临了新的挑战**，例如：**"当一个团队不再是瓶颈时，如何保持他们持续改进的动力？"**

#### 31.3 关键设计："one operations contact per team"（每个团队一个运维对接人）

| 要点 | 说明 |
|---|---|
| **做法** | **给每个开发团队在运维内部指定其专属的支持对接人（personal support contact）** |
| **为什么 Kanban 使之成为可能** | **Kanban 让运维团队成员能够围绕工作自组织，防止过度劳累，并支持持续改进** |
| **Before（之前）** | **一个随机的人从队列里拉出工作，尽其所能力解决，然后开始下一个**。**任何沟通不畅都意味着要从一个全新的支持请求重新开始** |
| **After（之后）** | **当一对一模式部署后，支持团队突然就有了机会：当糟糕的输入和质量问题威胁到系统时，能够快速响应** |

**沟通协议的快速演化（原文细节）**：

| 场景 | 沟通方式 |
|---|---|
| 与**熟悉的**开发人员 | **即时消息（instant messaging）** |
| 与**写比说好**的人 | **电子邮件** |
| 当这是**最快的**解决方式时 | **电话** ☺ |

> [!info] 建议复习原书图表：第 108 页 - 图 10（Before）
> 核心结论：**一线经理是团队的主要接触点，任何重要的、需要办成的事都要经过他**；**较小的问题（通常是开发人员的问题）通过问题跟踪系统接收**；**人与人之间的直接互动很少**。

> [!info] 建议复习原书图表：第 109 页 - 图 11（After）
> 核心结论：**开发团队直接与运维中一个明确的对接人对话，人与人之间的互动大量增加**；**运维团队成员用 Kanban 板自组织他们的工作**；**经理的重心转移到"为较大的项目排优先级"与"在棘手问题出现时提供后备支持"。**

#### 31.4 对团队绩效的影响（两张 velocity 图）

> [!info] 建议复习原书图表：第 110 页 - 图 12（系统管理团队：总 velocity 与项目 velocity）
> 度量口径：**每周"完成"的故事点**。Total = 所有列之和；Project velocity = 用于"项目"（较大的工作，例如升级硬件平台）的部分。
> 核心结论：**团队呈现总体正向趋势**；**图中的两次下跌分别对应 ① 几乎所有团队成员都在出差的一周、② 开发侧的一次重大发布**。
> **同时，团队在知识共享上投入巨大——使用的是结对编程（pair programming）。**

> [!info] 建议复习原书图表：第 111 页 - 图 13（DBA 团队：总 velocity 与小支持任务数）
> 核心结论：**总 velocity 呈上升趋势，尽管波动显著**。
> **正是这种波动幅度促使团队去监控"小支持任务"（那些通常小到上不了 Kanban 板的任务）的数量**。
> **图中显示：小支持任务的数量与总 velocity 之间存在明显的负相关（inverse correlation）。**
> （图中部的下跌对应**圣诞节**。）

> [!note] 考点：这张图修正了第 26 章的假设
> 第 26 章把 <1 小时的任务称为"白噪声"、不上板；**图 13 证明"白噪声"实际上显著侵蚀了 velocity**——这正是原文所说的"**我们不得不修正关于背景噪声影响的假设**"。
> **支持团队开始做 Kanban 比另外两支团队晚，所以还没有太多可靠数据。**

#### 31.5 Maturity growth（成熟度演进）

| 阶段 | 变化 |
|---|---|
| **起步时** | **找到问题区域很容易，但定位"最大的改进机会"很难** |
| **Kanban 板带来的改变** | **给了我们一个全新的透明度层级**。不仅**更容易精确定位问题**，而且**关于流动、波动与队列的重要问题被提了出来** |
| **演进** | **我们开始把队列当作发现问题的工具**。**开始做 Kanban 四个月后，经理们已经在追猎那些正在伤害团队的各种波动来源** |
| **新挑战** | **随着团队从"个体"演进为"自组织单元"，经理们意识到他们面临一套新的领导力挑战**——**他们需要更多地处理人的问题：处理抱怨、定义共同目标、解决冲突、协商约定** |
| **评价** | **这不是一个无痛的过渡**——**他们坦率地说，学习这些需要技巧和精力**。**但他们接受了这个挑战，并最终成为了更好的领导者** |

### 32. General lessons learned（p113）

> [!abstract] 本章三条经验：**① 随着 WIP 下降，约束会浮现；② 板子会一路变化，别把布局刻在石头上；③ 别怕实验和失败。**

#### 32.1 As work in progress decreases, constraints emerge

| 阶段 | 发生了什么 |
|---|---|
| **起步** | **所有团队一开始的 WIP 上限都相当宽松**；**那时大部分精力都花在创造流动、并确保组织得到它所需要的支持上** |
| **几周内** | **起初经理们想让多个项目同时运行，但几周之内就很明显：没有足够的产能去处理那些低优先级的项目**。**只需往板子上快速看一眼就能发现：低优先级的东西从来没有开工过** → **这促使经理们减少每支团队的项目数** |
| **收紧 WIP** | **随着时间推移，当高优先级工作的流动变得更稳定，我们开始收紧 WIP 上限**。**做法是把进行中的项目（列）数从三个减到两个，再减到一个** |
| **约束浮现** | **就在这个过程中，团队之外的约束开始浮现**。**团队成员开始报告他们没有及时从他人那里获得帮助** → **经理们转而把注意力放在处理这件事上** |

> [!note] 核心机制（必背）
> **WIP 收紧 → 团队内部瓶颈被消灭 → 约束转移到团队外部（跨部门依赖）→ 管理层介入解决。**
> 这正是约束理论中"**约束会移动，要重新定位**"的实践版。

**另一类浮现的问题**：**来自其它团队的"糟糕输入"对本团队绩效的影响**。

| 要点 | 说明 |
|---|---|
| **问题** | **当进来条目不断需要被修正时，很难维持平滑且快速的流动** |
| **关键洞察** | **这些问题在我们开始之前并非不可见。真正的问题是"我们该先处理哪个问题"——以及就此达成共识** |
| **Kanban 板的作用** | **有了 Kanban 板，每个人都能看到某个具体问题是如何影响流动的，这使得跨组织边界凝聚动力去处理该问题变得更容易** |

#### 32.2 Board will change along the way, don't carve layout in stone

| 要点 | 说明 |
|---|---|
| **事实** | **所有 Kanban 板都在过程中改变了** |
| **典型次数** | **通常要经历两到三次重新设计，团队才能找到一块好用的板** |
| **推论** | **所以在第一版布局上投入大量时间很可能是浪费** |
| **要求** | **确保你能轻松地重新排布板子** |

**两种可重排的板的做法（原文）**：

| 做法 | 说明 |
|---|---|
| **黑色胶带条（stripes of black tape）** | **他们用的方式**——**易于重新排布，并且既可用于墙面也可用于白板** |
| **用粗马克笔画板的网格线** | **但确保它们能被擦掉！** ☺ |

**一个典型的布局优化（原文案例）**：

- **早期优先级变化很频繁**，**为了避免不得不把一整列便利贴来回挪动**，
- **团队改为在每一列上方贴一个优先级数字（priority number）**。

> [!info] 建议复习原书图表：第 115 页 - 图 14（早期 Kanban 板，用贴纸表示当前优先级）
> 核心结论：**用"优先级数字贴纸"代替"物理挪动整列便利贴"**——**当优先级频繁变动时，重排成本必须趋近于零**。

#### 32.3 Don't be afraid to experiment and fail

> [!note] 原文结论（金句）
> **"The lesson I drew from this adventure is that there is really no end point. We fail the moment we perceive there is one. There is only endless experimentation and learning. Never failing means not learning."**
>
> - **我从这次冒险中得出的教训是：真的没有终点。我们一旦认为有终点，那一刻我们就失败了。**
> - **有的只是无止境的实验与学习。从不失败就意味着没有在学习。**
> - **我们一路上失败过好几次**（**糟糕的板设计、估算、多余的燃尽图等等**），**但每一次我们都学到了新的、重要的东西**。
> - **如果我们停止尝试，那我们还怎么学习呢？**

> [!tip] 扩散效应
> **Kanban 的成功现在已激励管理层团队与 Scrum 开发团队也开始尝试 Kanban 板。**

---

## Final take-away points（结语，p117）

> [!abstract] 两条最终建议：**① 从回顾开始！② 永远不要停止实验！**

### 第一条：Start with retrospectives!（从回顾开始）

| 要点 | 说明 |
|---|---|
| **作者替你做了一个决定** | **如果你还没有定期做回顾（retrospectives），就从那个开始！** |
| **关键要求** | **并确保它们能带来真正的改变（make sure they lead to real change）** |
| **建议** | **必要时请一位外部引导者（external facilitator）** |
| **为什么** | **一旦你有了有效的回顾，你就已经开始了迈向"为你的语境演化出恰好合适的过程"的旅程**——**无论它基于 Scrum、XP、Kanban、这些的组合，还是别的什么** |

### 第二条：Never stop experimenting!

> [!note] 核心金句（必背）
> **"Kanban or Scrum is not the goal, continuous learning is."**——**Kanban 或 Scrum 不是目标，持续学习才是。**
> **"One of the great things about software is the short feedback loop, which is the key to learning. So use that feedback loop! Question everything, experiment, fail, learn, then experiment again."**
> **"Don't worry about getting it right from the beginning, because you won't! Just start somewhere and evolve from there."**
> **"The only real failure is the failure to learn from failure. But hey, you can learn from that too."**

### 附：关于作者（p119）

| 作者 | 要点 |
|---|---|
| **Henrik Kniberg 与 Mattias Skarin** | **斯德哥尔摩 Crisp 的顾问**。喜欢帮助公司在软件开发的**技术面与人的一面**双双成功，**已帮助数十家公司把精益与敏捷原则落地** |
| **Henrik Kniberg** | **过去十年中担任过 3 家瑞典 IT 公司的 CTO**；**Certified Scrum Trainer**；**与 Jeff Sutherland、Mary Poppendieck、David Anderson 等精益/敏捷先驱定期合作**。上一本书 ***Scrum and XP from the Trenches*** **拥有超过 150,000 名读者**。在东京长大，现居斯德哥尔摩 |
| **Mattias Skarin** | **精益教练（Lean coach）**，**指导从开发人员到管理层的各个层级**。**曾帮助一家游戏开发公司把游戏开发时间从 24 个月缩短到 4 个月**，**重建了整个开发部门的信任**，**并且是最早的 Kanban 先驱之一**。**作为创业者，曾共同创立并经营两家公司**。**质量管理理学硕士**，**在任务关键型系统领域做过 10 年开发人员** |

> [!note] 落款
> **/Henrik & Mattias, Stockholm 2009-06-24**

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Scrum 用不到 100 词怎么概括？五条分别是什么？Kanban 的三条呢？
> 2. "为理解而比较，不为评判而比较"出自哪一章？刀叉类比说明了什么？
> 3. 为什么说"工具的价值在于它限制你的选项"？什么是 "Do Whatever" / "Do The Right Thing" 过程？
> 4. 工具与项目成败的四象限是什么？
> 5. 规定性光谱上 RUP → XP → Scrum → Kanban 的顺序与各自的理由？
> 6. "RUP 给你太多要删，Scrum 给你太少要补"——这是哪两种方法的对比？
> 7. Scrum 的三个角色及各自职责？Kanban 规定几个角色？加角色的两条检查是什么？
> 8. "less is more" 在角色问题上的应用？本书对 Product Owner 的术语约定是什么？
> 9. Scrum 的一个迭代同时承载哪三件事？迭代开始/期间/结束各发生什么？
> 10. 三个团队的节奏模式（single / three cadences / event-driven）分别是什么？**MMF 是什么**？
> 11. Scrum 板与 Kanban 板在**最简示例**上的唯一物理差异是什么？
> 12. "Scrum 间接限 WIP，Kanban 直接限 WIP"——各自的机制与举例？
> 13. velocity 如何变成 Scrum 团队的 WIP 上限（举例：平均 velocity 10）？
> 14. 条目大小差异很大时有哪三条应对策略？
> 15. 为什么说两者都是 empirical？举出三个"不知道，去实验"的例子。
> 16. 反馈循环的四种叫法分别是什么？循环的四步是什么？
> 17. Scrum + XP 的内层/外层反馈循环分别是什么、周期多长、各回答什么问题？
> 18. Kanban 的两个实时度量是什么？瓶颈的典型症状怎么描述（air bubbles）？
> 19. 反馈循环太长/太短各有什么后果？
> 20. WIP=1 与 WIP=8 各自的失败模式是什么（4 人团队推演）？集成服务器故障的例子说明什么？
> 21. 为什么还需要 "To do" 列？
> 22. 有人要插一个 E 进来时，Scrum 团队与 Kanban 团队分别怎么回答？
> 23. **Scrum 的响应时间是多少？Kanban 的响应时间由什么决定？**
> 24. PO 在 Scrum 与 Kanban 中改板的权限分别如何？
> 25. Scrum 板在每个 sprint 后如何处理？原文用什么比喻？
> 26. 板的所有权：Scrum vs Kanban？Kanban 板对应什么？
> 27. "条目必须能塞进一个 sprint"是哪一方规定？条目太大时怎么办？迭代长度上限？
> 28. velocity 的定义与价值？Kanban 提供可预测性的三条路径分别是什么？
> 29. Kanban 的 SLA 举例（MMF 多少天）？
> 30. 多产品场景：为什么应把 Product Backlog 理解为 Team Backlog？两种策略？Kanban 区分多产品的两种方式？
> 31. 两者共有的三条精益/敏捷对应关系？
> 32. "Scrum 不够精益"的质疑怎么回应？迭代缩短到多少就该考虑放弃时间盒？
> 33. 六条"先拉哪个"的决策规则是什么？
> 34. Scrum 每日站会的时长上限与三个目的？Scrum 与 Kanban 站会形式的差异？哪种更 scalable？
> 35. sprint 燃尽图的 Y 轴单位与根本目的？release 燃尽图显示什么？
> 36. **累积流图怎么画？水平箭头、斜率各说明什么？队列状态 vs 工作状态？**
> 37. "想更快完成工作"时最常见的错误做法是什么？正确做法是什么？
> 38. 一块 Kanban 板的 Backlog / Selected / Dev(Ongoing+Done) 各列的作用与 WIP 上限？
> 39. "Kanban 上限 ↔ 带宽；lead time ↔ ping"这个比喻怎么说？
> 40. Dev 列上限被两个子列共享会产生什么激励效应？
> 41. 什么是 one-piece flow？Cory Ladas 那句话怎么说的？
> 42. 板设计四问？"上限太低/太高"的两条口诀？
> 43. Kanban 上限可以有多严格？两种态度？
> 44. **Part I 总结：8 条共同点 + 13 条差异（能默写出差异表）**
> 45. 案例：技术运维的三支团队是什么？运维工作的四个可选项是什么？
> 46. 为什么开发侧的 Scrum 改进反而给运维带来压力？"us vs. them" 心态怎么破？
> 47. 为什么运维选 Kanban 而不是 Scrum？
> 48. Fist of Five 的手指含义与共识成立条件？
> 49. 支持团队为什么是特殊干系人（公司承诺 vs WIP 上限的冲突）？
> 50. 第一块板的四行（Backlog / Ready for WIP / WIP / Done）与五列（Release/Support/Unplanned/Project A/B）？
> 51. "Ready for WIP" 的定义中任务最大多少小时？
> 52. **第一个 WIP 上限的公式是什么？为什么 −1？**
> 53. 为什么用故事点定义 WIP 上限"没用"？支持团队为什么按列设 WIP？
> 54. 遵守 WIP 上限的两个手段？overflow 区的两条规则？两周后的真实结果？
> 55. 多大的任务才上板？小于 1 小时的叫什么？
> 56. 五种估算流派？他们起步用什么、团队实际把它当成什么？
> 57. 经理承诺"本周末交付"那个案例：一周后完成百分之多少？还需几周？
> 58. 故事点代表 work time 还是 lead time？怎么推导 lead time？是否重估？
> 59. 他们安排的两个定期事件是什么？每周迭代计划的四项议程？
> 60. team impediments 的三条规则？那个"运维得不到开发帮助"的例子最后怎么解决的？
> 61. 为什么计划扑克式全员估算在运维团队行不通（三条原因）？
> 62. 两种自创估算流程（Approach 1 / Approach 2）分别怎么走？Approach 1 一场会多久？
> 63. 四类候选度量的 Pro/Con 表？他们实际选了哪两个？
> 64. 燃尽图对多短的项目是 overkill？
> 65. 引入 Kanban 三个月后系统管理团队获得了什么评价？
> 66. "one operations contact per team" 的 Before / After 对比？
> 67. 图 13（DBA）揭示的**负相关**是什么？它修正了第 26 章的什么假设？
> 68. 收紧 WIP 后约束会往哪里转移？
> 69. 板子平均要重新设计几次？两种可重排的板做法？
> 70. 结语的两条建议是什么？"Kanban or Scrum is not the goal, ____ is"？

## 相关笔记

- **Scrum**
- **Kanban**
- **看板方法**
- **WIP限制**
- **累积流图**
- **燃尽图**
- **速率velocity**
- **前置时间lead time**
- **循环时间cycle time**
- **自组织团队**
- **跨职能团队**
- **每日站会**
- **回顾会议**
- **计划扑克**
- **故事点**
- **价值流图**
- **精益思想**
- **敏捷宣言**
- **XP极限编程**
- **结对编程**
- [[持续集成]]
- **MMF最小可上市功能**
- **SLA服务级别协议**
- **约束理论**
- **Scrum of Scrums**

