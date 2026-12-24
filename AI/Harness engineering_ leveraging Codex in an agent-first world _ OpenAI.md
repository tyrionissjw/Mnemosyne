---
title: "Harness engineering: leveraging Codex in an agent-first world"
source: "Harness engineering_ leveraging Codex in an agent-first world _ OpenAI.pdf"
author: "Ryan Lopopolo（Member of the Technical Staff, OpenAI）"
tags:
  - AI
  - Agentic Coding
  - Codex
  - Agent Harness
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 核心必复习
source_chars: 19370
---

# Harness engineering: leveraging Codex in an agent-first world

> [!abstract] 全文主线
> OpenAI 团队用 **5 个月**做了一个极端实验：**从空仓库开始，产出一个 0 行人工手写代码的产品**——application logic、tests、CI 配置、文档、可观测性、内部工具，**每一行都由 Codex 写成**。
> 核心命题：当团队的首要工作**不再是写代码，而是设计环境（environments）、声明意图（intent）、构建反馈回路（feedback loops）**时，工程师到底该干什么。
> 一句话：**Humans steer. Agents execute.**

> [!note] 三个必须记住的数字
> 1. **约 1/10 的时间**（相对手写代码）
> 2. **约 100 万行代码（a million lines of code）**
> 3. **约 1,500 个 PR**，由**最初 3 名、后来 7 名**工程师驱动，**人均 3.5 PR/天**

> [!info] 原文出处
> OpenAI 官方 Engineering 博客，**February 11, 2026**，作者 **Ryan Lopopolo**（Member of the Technical Staff），音频时长 **18:04**；致谢 **Victor Zhu** 与 **Zach Brock**。语料为 1 页 PDF（含整站导航噪音，已剔除）。

---

## 正文

### 1 引言：实验设定

| 维度 | 设定 |
|---|---|
| 时长 | **过去五个月（five months）** |
| 约束 | **0 行人工手写代码（0 lines of manually-written code）** |
| 产物状态 | **内部 beta** + **外部 alpha 测试者**；有**内部日常用户** |
| 真实度 | **会发货、会部署、会坏、会被修好**（It ships, deploys, breaks, and gets fixed） |
| 由 Codex 写的范围 | **每一行代码**：application logic、tests、CI configuration、documentation、observability、internal tooling |
| 效率 | 约为手写耗时的 **1/10** |

> [!note] 为什么要设这个约束（原文自述）
> **有意选择这个约束，是为了倒逼我们构建出"把工程速度提升几个数量级（orders of magnitude）"所必需的东西。** 我们只有**几周**时间去交付最终达**百万行**的东西。
> → 由此必须回答：当软件工程团队的首要工作**不再是写代码，而是设计环境、声明意图、构建让 Codex agent 可靠工作的反馈回路**时，什么变了。

> [!question] 自测
> 本文真正稀缺的资源是什么？答：**human time and attention（人类的时间与注意力）**——全文所有设计都围绕它做优化。

---

### 2 We started with an empty git repository

#### 2.1 第一个 commit 与初始 scaffold

| 事实 | 内容 |
|---|---|
| 首个 commit 落地时间 | **2025 年 8 月下旬（late August 2025）**，落在**一个空仓库**上 |
| 初始 scaffold 的构成 | **repository structure、CI configuration、formatting rules、package manager setup、application framework** |
| 由谁生成 | **Codex CLI + GPT‑5**，由**一小撮既有模板**引导 |
| 连 `AGENTS.md` 都是谁写的 | **初始 `AGENTS.md`（指导 agent 如何在仓库里工作）本身就是 Codex 写的** |

> [!warning] 反直觉结论
> **没有任何既存人工代码来"锚定"这个系统**。从一开始，**仓库就是被 agent 塑形的（the repository was shaped by the agent）**。

#### 2.2 五个月后的规模（硬数字）

| 指标 | 数值 |
|---|---|
| 代码量 | **on the order of a million lines of code**（约百万行），横跨 application logic / infrastructure / tooling / documentation / internal developer utilities |
| PR 数 | **约 1,500 个** opened and merged |
| 驱动人力 | **最初仅 3 名工程师**驱动 Codex |
| 人均吞吐 | **3.5 PRs / engineer / day** |
| 团队扩到 **7 人**后 | **吞吐反而上升**（surprisingly the throughput has increased） |
| 用途真实性 | **数百名内部用户使用**，其中包括**日常内部重度用户** |

> [!note] 核心考点
> 原文强调：**"this wasn't output for output's sake"**——不是为产出而产出，产品真的在被用。
> 贯穿全程：**人类从未直接贡献任何代码** → 成为团队核心哲学：**no manually-written code**。

---

### 3 Redefining the role of the engineer

> [!tip] 本章定位
> 没有人工写代码之后，涌现出一种**不同的工程工作**，聚焦在 **systems、scaffolding、leverage**。

#### 3.1 早期为什么比预期慢

> [!warning] 关键归因（必考）
> 早期进度**比预期慢**，**原因不是 Codex 能力不够，而是环境被欠规格化了（the environment was underspecified）**。
> agent 缺少**工具（tools）、抽象（abstractions）、内部结构（internal structure）**，无法朝高层目标推进。
> → **工程团队的首要工作变成了：让 agent 能做有用的事（enabling the agents to do useful work）。**

#### 3.2 depth-first 工作法

1. 把**更大目标拆成更小的积木**（design、code、review、test 等）
2. **prompt agent 去构造这些积木**
3. **用这些积木去解锁更复杂的任务**

> [!note] 失败时的正确反应（核心思维模型）
> 出错时，修复方式**几乎从来不是"再努力一点（try harder）"**。因为**唯一的推进途径是让 Codex 去做**，人类工程师总是走进任务里问：
> **"what capability is missing, and how do we make it both legible and enforceable for the agent?"**
> （缺的是什么能力？我们如何让它**既对 agent 可读（legible）、又可强制执行（enforceable）**？）

#### 3.3 人类如何驱动一个 PR 走到完成

- 人类与系统的交互**几乎完全通过 prompts**：描述任务 → 跑 agent → 让它开一个 PR。
- 为了把 PR 推到完成，我们指示 Codex：

| # | 指令 |
|---|---|
| 1 | **在本地 review 自己的改动** |
| 2 | **请求额外的、具体的 agent review**——**本地和云端都要** |
| 3 | **回应任何来自人类或 agent 的反馈** |
| 4 | **循环迭代，直到所有 agent reviewer 都满意** |

> [!note] 原文括注：这实际上就是一个（语料缺失）→ 见下方缺失声明。

- Codex **直接使用我们的标准开发工具**（**`gh`**、**local scripts**、**repository-embedded skills**）来收集上下文，**不需要人类复制粘贴进 CLI**。
- 人类**可以** review PR，但**不是必需的**。随时间的推移，**我们把几乎所有 review 工作量都推向了 agent-to-agent**。

---

### 4 Increasing application legibility

> [!tip] 本章定位
> 随着代码吞吐上升，**瓶颈变成了人类 QA 容量**。由于固定约束是**人类时间与注意力**，我们的做法是把**应用 UI、logs、app metrics 直接变得对 Codex 可读（legible）**。

#### 4.1 让应用 per-git-worktree 可启动 + 接入 CDP

| 做法 | 效果 |
|---|---|
| **应用可按 git worktree 启动**（app bootable per git worktree） | Codex 可以**为每个改动启动并驱动一个独立实例** |
| **把 Chrome DevTools Protocol 接入 agent runtime** | Codex 能直接操作浏览器 |
| **创建处理 DOM snapshots、screenshots、navigation 的 skills** | 使 Codex 能**复现 bug、验证修复、直接推理 UI 行为** |

#### 4.2 可观测性同样做成"对 agent 可读"

- logs、metrics、traces 通过**一个本地可观测性栈**暴露给 Codex，该栈**对任一 worktree 都是短暂的（ephemeral）**。
- Codex 工作在**完全隔离的应用版本**上——**包括它的 logs 与 metrics**，任务完成后即销毁（torn down）。
- 查询语言：**logs 用 `LogQL`，metrics 用 `PromQL`**。
- 有了这些上下文，下面这类 prompt 才变得**可处理（tractable）**：

| 示例 prompt | 含义 |
|---|---|
| `ensure service startup completes in under 800ms` | 服务启动 < 800ms |
| `no span in these four critical user journeys exceeds two seconds` | 四条关键用户路径中任何 span 不超过 2 秒 |

#### 4.3 单次运行的时长

> [!note] 核心考点
> **我们经常看到单次 Codex run 在单个任务上工作 6 小时以上（upwards of six hours）——而且常常是在人类睡觉的时候。**

---

### 5 We made repository knowledge the system of record

> [!tip] 本章定位
> **Context management 是让 agent 胜任大型复杂任务的最大挑战之一。**

> [!note] 最早学到的一课（一句话，必背）
> **give Codex a map, not a 1,000-page instruction manual**
> （给 Codex 一张地图，而不是一本 1000 页的说明书。）

#### 5.1 "one big AGENTS.md" 为什么失败

> [!warning] 四种可预测的失败（必考，逐条能复述）

| # | 失败模式 | 机制 |
|---|---|---|
| 1 | **Context is a scarce resource** | 巨型指令文件会**挤掉任务、代码与相关文档** → agent 要么**漏掉关键约束**，要么**开始优化错误的约束** |
| 2 | **Too much guidance becomes non-guidance** | 当**一切都"重要"时，就没有什么是重要的**；agent 退化成**局部模式匹配（pattern-matching locally）**，而非**有意图地导航** |
| 3 | **It rots instantly** | 单体手册变成**陈旧规则的墓地**：agent 分不清什么还成立，人类停止维护，**文件悄悄变成一个"诱人的麻烦"（attractive nuisance）** |
| 4 | **It's hard to verify** | 单个 blob **不适合机械校验**（coverage、freshness、ownership、cross-links）→ **漂移（drift）不可避免** |

#### 5.2 正确定位：AGENTS.md 是目录，不是百科全书

| 对象 | 定位 | 规模 |
|---|---|---|
| **`AGENTS.md`** | **table of contents（目录）**——注入 context，**主要充当一张地图**，指向别处更深的 source of truth | **约 100 行（roughly 100 lines）** |
| **结构化的 `docs/` 目录** | **system of record（记录系统）**——仓库的知识库本体 | — |

#### 5.3 In-repository knowledge store layout（知识库构成）

| 内容 | 说明 |
|---|---|
| **Design documentation** | 被编目与索引，包含 **verification status** 与一组 **core beliefs**（定义 agent-first 的运作原则） |
| （语料缺失文档名） | **提供 domains 与 package layering 的顶层地图** |
| **Quality document** | 给**每个 product domain 与 architectural layer 打分（grades）**，**随时间跟踪 gaps** |
| **Plans（一等公民）** | **小的改动用 ephemeral lightweight plans**；**复杂工作**捕获在（语料缺失文档名）中，**带 progress 与 decision logs，并签入仓库** |
| **版本化与共置** | **active plans、completed plans、known technical debt** 都**被版本化并放在一起**，使 agent **无需依赖外部 context** 即可运作 |

> [!note] 核心考点
> 这套布局实现了 **progressive disclosure**：agent **从一个小而稳定的入口出发**，并被**教会下一步去哪看**，而不是一上来就被淹没。

#### 5.4 机械强制 + doc-gardening agent

- **我们机械地强制这一点**：专门的 **linters** 与 **CI jobs** 校验知识库是否**最新、交叉链接正确、结构正确**。
- 一个**周期性运行的 "doc-gardening" agent**：扫描**不能反映真实代码行为的陈旧/过时文档**，并**开出修复 PR**。

---

### 6 Agent legibility is the goal

> [!tip] 本章定位
> 仓库**完全由 agent 生成**，因此**首先为 Codex 的 legibility 做优化**。类比：**就像团队努力让新入职工程师更容易导航代码一样**，人类工程师的目标是**让 agent 能直接从仓库推理出完整的业务领域**。

#### 6.1 不可见即不存在

> [!warning] 核心原理（必考）
> **从 agent 的视角，任何它在运行时无法在 context 中访问到的东西，就等于不存在。**
> - **不可见**：Google Docs、聊天记录、人们脑子里的知识
> - **唯一可见**：**仓库内、版本化的产物**（code、markdown、schemas、executable plans）

- 结论：**随时间推移，我们需要把越来越多的 context 推进仓库里。**
- 原文例证：那场让团队就某个架构模式达成一致的 **Slack 讨论**——**如果它对 agent 不可发现，它就和"三个月后才入职的新人不知道它"一样，是不可读的（illegible）**。

> [!note] onboarding 类比
> 给 Codex 更多 context = **组织和暴露正确的信息让 agent 能推理**，而非**用一堆临时指令淹没它**。就像给新队友 onboarding **产品原则、工程规范、团队文化（连 emoji 偏好都算）**——给了这些信息，输出就更对齐。

#### 6.2 boring technology 与"自己实现子集"

| 取舍 | 理由 |
|---|---|
| **偏好能被完整内化、可在仓库内推理的依赖与抽象** | agent 能看懂 |
| **常被形容为 "boring" 的技术更容易被 agent 建模** | 三个原因：**composability（可组合）、api stability（API 稳定）、training set 中的representation（训练语料里的代表性）** |
| **有时让 agent 重新实现部分功能，比绕开上游库的不透明行为更便宜** | 见下例 |

> [!note] 真实案例（原样保留关键细节）
> **我们没有引入一个通用的 p-limit 风格的包，而是自己实现了 map-with-concurrency helper**：
> - 与我们的 **OpenTelemetry instrumentation 紧耦合**
> - **100% 测试覆盖**
> - **行为完全符合我们 runtime 的预期**
>
> 结论：把系统更多部分变成**agent 可检查、可验证、可直接修改**的形态，能提升杠杆——**不只是对 Codex，也对其他跑在同一代码库上的 agent（例如（语料缺失））**。

---

### 7 Enforcing architecture and taste

> [!tip] 本章定位
> **光有文档不足以让一个完全由 agent 生成的代码库保持连贯。** 做法是：**强制 invariants，而不是微管理实现（enforcing invariants, not micromanaging implementations）**——让 agent 快速发货而不破坏地基。

#### 7.1 刚性架构模型（最重要的一张图）

> [!note] 前提判断
> **Agent 在（语料缺失：某种环境特征）中最有效**，因此我们把应用围绕一个**刚性架构模型**构建。

**分层规则（原样保留）：**

```
每个 business domain（例如 App Settings）内，代码只能"向前"依赖一组固定层：

Types → Config → Repo → Service → Runtime → UI

跨切面关注点（auth、connectors、telemetry、feature flags）
    → 只能通过单一显式接口进入：Providers

其他一切依赖均被禁止，并机械强制执行
```

| 元素 | 内容 |
|---|---|
| 固定层序列 | **Types → Config → Repo → Service → Runtime → UI** |
| 依赖方向 | **只能 forward（向前）** |
| 跨切面（cross-cutting） | **auth、connectors、telemetry、feature flags** |
| 唯一入口 | **Providers**（单一显式接口） |
| 强制手段 | **custom linters（当然也是 Codex 生成的）+ structural tests** |

> [!warning] 反直觉结论（必考）
> 这种架构**通常是你拖到有几百名工程师之后才做的**。但**有了 coding agent，它是早期的前置条件**：
> **"the constraints are what allows speed without decay or architectural drift."**
> （正是这些约束，让速度得以不伴随衰败与架构漂移。）

#### 7.2 taste invariants（机械强制的"品味"）

- **结构化日志（structured logging）**
- **schema 与 type 的命名约定**
- **文件大小上限（file size limits）**
- **平台特定的可靠性要求**
- 均通过 **custom lints** 静态强制。

> [!note] 一个巧妙设计（必考）
> **因为 lint 是自定义的，我们把错误message写成"把补救指令注入 agent context"。**
> 即：报错即教学，agent 一看到 lint 失败就知道怎么改。

#### 7.3 集中强制边界、局部放权自治

- 类比：**领导一个大型工程平台组织**——**边界集中强制，局部允许自治**。
- 你极度关心：**boundaries（边界）、correctness（正确性）、reproducibility（可复现性）**。
- 在这些边界之内：**允许团队——或 agent——在如何表达解决方案上有相当大的自由**。

> [!warning] 关于"代码风格"（反直觉）
> **产出的代码并不总是符合人类的风格偏好，而这没关系（that's okay）。**
> 判定标准只有三条：**correct（正确）、maintainable（可维护）、legible to future agent runs（对未来 agent 运行可读）**——满足即达标。

#### 7.4 人类品味如何回流进系统

- 回流渠道：**review 评论、重构 PR、用户可见的 bug** → 被捕获为**文档更新**，或**直接编码进工具**。
- **文档不够用时 → 把规则升级为代码（promote the rule into code）。**

> [!note] 强制性举例（原文）
> 我们**要求 Codex 去（语料缺失）**，但**不规定它怎么做**（模型似乎喜欢 **Zod**，但**我们没有指定这个具体库**）。→ **强制结果，不强制手段。**

---

### 8 Throughput changes the merge philosophy

> [!warning] 反直觉结论（必考）
> 随着 Codex 吞吐上升，**许多常规工程规范反而变得有害（counterproductive）**。

| 做法 | 说明 |
|---|---|
| **minimal blocking merge gates** | 仓库以**极少的阻塞式合并门禁**运作 |
| **PR 短命（short-lived）** | 不让 PR 长期挂着 |
| **flaky test 用 follow-up runs 处理** | **而不是无限期阻塞进度** |

**权衡逻辑：**
- 在**agent 吞吐远超人类注意力**的系统里：**修正很便宜，等待很昂贵**（corrections are cheap, and waiting is expensive）。
- 原文自评：**"This would be irresponsible in a low-throughput environment. Here, it's often the right tradeoff."**
  （在低吞吐环境下这是不负责任的；在这里，它常常是正确的取舍。）

---

### 9 What "agent-generated" actually means

#### 9.1 Agents 生产的东西（原文完整清单，8 项）

1. **Product code and tests**
2. **CI configuration and release tooling**
3. **Internal developer tools**
4. **Documentation and design history**
5. **Evaluation harnesses**
6. **Review comments and responses**
7. **Scripts that manage the repository itself**
8. **Production dashboard definition files**

> [!note] 强调：**everything in the codebase**，一个不落。

#### 9.2 人类的新角色（工作在不同的抽象层）

| 人类做什么 | 不做/不再做什么 |
|---|---|
| **排定工作优先级（prioritize work）** | 不手写代码 |
| **把用户反馈翻译成验收标准（translate user feedback into acceptance criteria）** | — |
| **验证结果（validate outcomes）** | — |
| **agent 卡住时，把它当成信号**：识别缺什么（**tools、guardrails、documentation**），反馈回仓库，**且总是让 Codex 自己写这个修复** | 不亲自上手改 |

- Agent **直接使用我们的标准开发工具**：**拉取 review 反馈、inline 回应、推送更新**，并且**常常自己 squash and merge 它们的 PR**。

---

### 10 Increasing levels of autonomy

> [!tip] 里程碑
> 随着**开发循环（testing、validation、review、feedback handling、recovery）被越来越多地直接编码进系统**，仓库最近**跨过了一个有意义的阈值**：**Codex 可以端到端地驱动一个新功能**。

**给定一条 prompt，agent 现在可以（11 步，按原文顺序）：**

| # | 能力 |
|---|---|
| 1 | **Validate the current state of the codebase** |
| 2 | **Reproduce a reported bug** |
| 3 | **Record a video demonstrating the failure**（录视频演示失败） |
| 4 | **Implement a fix** |
| 5 | **Validate the fix by driving the application** |
| 6 | **Record a second video demonstrating the resolution**（录第二段视频演示修复） |
| 7 | **Open a pull request** |
| 8 | **Respond to agent and human feedback** |
| 9 | **Detect and remediate build failures** |
| 10 | **Escalate to a human only when judgment is required** |
| 11 | **Merge the change** |

> [!warning] 适用范围限制（原文自限，不要外推）
> **"This behavior depends heavily on the specific structure and tooling of this repository and should not be assumed to generalize without similar investment—at least, not yet."**
> （这种行为高度依赖本仓库的特定结构与工具；**在没有类似投入的情况下，不应假定它可以泛化——至少目前不行**。）

---

### 11 Entropy and garbage collection

> [!tip] 本章定位
> **完全的 agent 自治也带来了新问题**：Codex 会**复制仓库里已有的模式——哪怕那些模式参差不齐或次优**，久而久之**不可避免地产生漂移（drift）**。

#### 11.1 最初的人工解法为什么不 scale

| 做法 | 结果 |
|---|---|
| 团队**每周五**花时间清理 **"AI slop"**，占用 **一周的 20%** | **毫不意外地，这不 scale（that didn't scale）** |

#### 11.2 golden principles（直接编码进仓库）

> [!note] 定义
> **opinionated、mechanical 的规则**，让代码库**对未来 agent 运行保持可读与一致**。原文给的两条：

| # | 原则 | 说明 |
|---|---|---|
| 1 | **prefer shared utility packages over hand-rolled helpers** | 偏好**共享工具包**而非手搓 helper，以**让 invariants 集中化** |
| 2 | **don't probe data "YOLO-style"** | **不要 YOLO 式地试探数据**——**校验边界（validate boundaries）**或**依赖 typed SDK**，使 agent **不可能在猜测出来的数据形状上继续构建** |

#### 11.3 把清理变成垃圾回收（GC）

- 做法：**按固定节奏跑一组后台 Codex 任务**：扫描偏离 → 更新 quality grades → 开出**有针对性的重构 PR**。
- **大多数这类 PR 可以在 1 分钟内 review 完并 automerge**。
- 比喻：**This functions like garbage collection.**
- **技术债 = 高息贷款（a high-interest loan）**：
  - **几乎总是**"**以小额持续偿还**"优于"**让它复利式累积、然后痛苦地集中处理**"。
  - **人类品味只捕获一次，然后在每一行代码上被持续强制执行。**
  - 效果：**每天发现并解决坏模式**，而不是让它们在代码库中扩散数天或数周。

---

### 12 What we're still learning

| 已知 | 未知 |
|---|---|
| 这套策略**直到内部发布与在 OpenAI 内部的采用为止**都运作良好 | **一个完全由 agent 生成的系统，其架构连贯性在数年尺度上如何演化**——不知道 |
| **为真实用户构建真实产品**，帮助我们把投资锚定在现实里，并引向长期可维护性 | **人类判断在哪里带来最大杠杆**，以及**如何把这种判断编码下来使之可复利**——仍在学 |
| — | **随着模型持续变强，这套系统会如何演化**——不知道 |

> [!note] 结论三句
> 1. **构建软件仍然需要纪律，但这份纪律更多体现在 scaffolding（脚手架）而非代码本身。**
> 2. 让代码库保持连贯的 **tooling、abstractions、feedback loops** 正变得**越来越重要**。
> 3. **当前最困难的挑战，集中在设计环境、反馈回路与控制系统**，以帮助 agent 达成目标：**规模化地构建并维护复杂、可靠的软件**。

---

### 13 元信息与致谢

| 项 | 内容 |
|---|---|
| 标题 / 栏目 | **Harness engineering: leveraging Codex in an agent-first world**，栏目 **Engineering** |
| 日期 | **February 11, 2026** |
| 作者 | **Ryan Lopopolo, Member of the Technical Staff** |
| 音频 | **Listen to article — 18:04** |
| 致谢 | **Victor Zhu**、**Zach Brock** 对该文有贡献，以及**构建这个新产品的整个团队** |

> [!warning] 语料缺失声明（如实标注，未做任何编造）
> PDF 抽取时**若干超链接的锚文本丢失**，原文中以空白形式出现，本笔记用"（语料缺失）"标注。涉及位置如下：
> 1. 第 3.3 节："…until all agent reviewers are satisfied (effectively this is a ＿)" —— 缺失名词（推测为某种 review loop 的链接，但**不予补全**）
> 2. 第 5.1 节："We tried the 'one big ＿' approach" —— 依上下文几乎可以确认为 **`AGENTS.md`**（第 5.2 节紧接着说"不再把 AGENTS.md 当百科全书"），**此处按上下文标注为 AGENTS.md，但原文该处为链接锚文本**
> 3. 第 5.3 节："＿ provides a top-level map of domains and package layering" —— 缺失文档名
> 4. 第 5.3 节："complex work is captured in ＿ with progress and decision logs" —— 缺失文档名（对比 [[Using PLANS.md for multi-hour problem solving]] 中的 ExecPlan 概念，但**原文此处未给出名称，不作推断**）
> 5. 第 7 节开头："we require Codex to ＿, but are not prescriptive on how that happens (the model seems to like Zod…)" —— 缺失被强制的动作（可推测与"校验/schema 校验"有关，**不补全**）
> 6. 第 7.1 节："Agents are most effective in environments with ＿" —— 缺失环境特征描述
> 7. 第 6.2 节："…but for other agents (e.g. ＿) that are working on the codebase" —— 缺失其他 agent 名称
> 8. 第 12 节末："…helps you reason about where to invest your effort so ＿" —— 句子被截断

> [!info] 图表索引
> 原文提到一张关键图：**分层依赖规则图**（"The diagram below shows the rule…"）。
> 一句话概括：每个 business domain 内代码只能**沿 Types → Config → Repo → Service → Runtime → UI 单向向前依赖**，跨切面只能经 **Providers** 单一接口进入；核心结论是**约束（而非自由度）才是 agent 高速产出却不产生架构漂移的前提**。

> [!info] 语料说明
> 语料为 1 页 PDF，仅一个 `<<<PAGE 1>>>` 标记，无目录、无原始小节编号；本笔记章节编号（1–13）依据**原文小标题与段落主题**归纳。页面开头的 OpenAI 全站导航菜单（Research / ChatGPT / Sora / API Platform…）与页脚版权（OpenAI © 2015–2026）为 UI 噪音，已剔除。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 实验的三个核心数字（时间比例 / 代码量 / PR 数与人效）？
> 2. "Humans steer. Agents execute." 在本文具体怎么落地？
> 3. 首个 commit 的时间与初始 scaffold 的 5 项内容？连 `AGENTS.md` 是谁写的？
> 4. 团队从 3 人扩到 7 人，吞吐发生了什么？为什么这很反直觉？
> 5. 早期进度慢的**真正原因**是什么？（不是什么？）
> 6. depth-first 工作法的三步？
> 7. 出错时的标准提问是什么？（原句）
> 8. 驱动一个 PR 到完成的 4 条指令？
> 9. 人类 review 是必需的吗？review 工作量的走向？
> 10. 瓶颈从什么变成了什么？"legibility" 指的是让什么对谁可读？
> 11. per-worktree 启动 + CDP + 三类 skill 各自解决什么？
> 12. 可观测性栈的两个查询语言？两个示例 prompt 的具体阈值？
> 13. 单次 Codex run 最长多久？通常在什么时候发生？
> 14. "give Codex a map, not a 1,000-page instruction manual" 原句？
> 15. 大 AGENTS.md 的**四种失败**分别是什么（能复述机制）？
> 16. 正确的 AGENTS.md 定位与行数？system of record 在哪？
> 17. 知识库包含哪几类内容？plans 的两种形态？为什么 active/completed/debt 都要版本化共置？
> 18. 如何机械强制知识库不腐烂？doc-gardening agent 做什么？
> 19. "不可见即不存在"的含义？哪些知识形态不可见？
> 20. 为什么偏好 "boring" 技术？三个理由？
> 21. 为什么自己实现 map-with-concurrency 而不用 p-limit 式包？它的三个特征？
> 22. 固定的分层序列是什么？跨切面有哪些？唯一入口叫什么？
> 23. 强制手段是什么？为什么"通常几百工程师才做的架构"在 agent 场景是早期前置条件？
> 24. taste invariants 强制了哪四类东西？
> 25. lint 错误message 的巧妙用法？
> 26. 关于 Zod 的例子说明了什么原则？
> 27. 为什么"代码不符合人类风格偏好"是可以接受的？达标三条标准？
> 28. merge philosophy 的三条做法？"corrections are cheap, and waiting is expensive" 怎么理解？
> 29. agent 生产的 8 类产物？
> 30. 人类的三项新职责？agent 卡住时的处理方式？
> 31. 端到端自主的 11 步（能按顺序说出至少 8 步）？
> 32. 该自主能力的适用范围限制原句？
> 33. AI slop 的人工清理占比？为什么不 scale？
> 34. 两条 golden principles 分别是什么？
> 35. "技术债 = 高息贷款"的比喻与 GC 机制的具体做法？
> 36. 文末承认的**三个未知**是什么？

## 相关笔记

- [[Agent Harness]]
- [[Codex]]
- [[Agentic Coding]]
- [[AGENTS.md]]
- [[上下文工程]]
- **渐进式披露**
- **git worktree**
- **Chrome DevTools Protocol**
- **LogQL**
- **PromQL**
- **OpenTelemetry**
- **结构化日志**
- **Custom Linter**
- **技术债**
- **Agent Legibility**
- **Zod**
