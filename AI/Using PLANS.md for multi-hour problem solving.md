---
title: "Using PLANS.md for multi-hour problem solving"
source: "Using PLANS.md for multi-hour problem solving.pdf"
author: "Aaron Friel"
tags:
  - AI
  - Agentic Coding
  - Codex
  - 提示工程
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 核心必复习
source_chars: 16495
---

# Using PLANS.md for multi-hour problem solving

> [!abstract] 全文主线
> 用 **[[AGENTS.md]]** 定义一个自定义术语 **ExecPlan**（执行计划），再用 **`PLANS.md`（路径 `.agent/PLANS.md`）** 规定这种文档的严格写法；**Codex + gpt-5.2-codex** 据此从**一条 prompt** 出发连续工作 **7 小时以上**完成复杂任务。
> 本质：**把"设计文档"升级成"可被无状态 agent 逐字执行的活文档（living document）"**，让用户在长实现开始前就能先审查方案。

> [!note] 三句话方法论
> 1. 在 `AGENTS.md` 里声明**何时**用计划，并给一个可当 shorthand 的术语（本文叫 **ExecPlan**）；
> 2. 把 `PLANS.md` 加进仓库，逐字规定计划的**格式**与**硬性要求**；
> 3. prompt 时用这个 shorthand 指向该定义，模型就会按规范产出并维护计划。

> [!info] 原文出处
> Aaron Friel，**Oct 7, 2025**，页面含 "View on GitHub / Download raw"（原文为 GitHub 上的 gist/文档）。语料为 1 页 PDF，无目录编号。

---

## 正文

### 1 引言：为什么需要 PLANS.md

| 关键事实 | 数值 / 结论 |
|---|---|
| 适用工具 | [[Codex]] 与 **gpt-5.2-codex** 模型（原文标注 recommended） |
| 适用任务 | 需要大量时间 research / design / implement 的**复杂任务** |
| 已验证成果 | 随文附的这份 `PLANS.md` 与某份真实计划"非常相似"，**使 Codex 从单次 prompt 出发连续工作超过 7 小时** |
| 计划的性质 | **thorough design documents** + **living documents** |
| 用户收益 | 在长实现开始前，用这份文档**验证 Codex 将采取的方案** |

> [!note] 核心考点
> 启用方式是**两步**：先改 `AGENTS.md` 描述何时用 `PLANS.md`，再把 `PLANS.md` 加进仓库。**顺序不能反**——没有 `AGENTS.md` 的指引，模型不知道何时该写计划。

---

### 2 AGENTS.md

> [!tip] 本章定位
> `AGENTS.md` 是给 Codex 之类 coding agent 用的**极简格式**。这里只做两件事：**定义一个术语** + **一条使用规则**。

#### 2.1 ExecPlan 术语

- 术语名（本文）：**ExecPlan**。
- 关键提醒（原文强调）：这是个**任意编造的词（arbitrary term），Codex 没有被训练过它**。
- 作用：作为 **shorthand（速记词）**，在 prompt 里用它把模型指向**你自己的计划定义**。

> [!warning] 易错点
> 不要指望模型"本来就知道" ExecPlan 是什么。**正因为它没被训练过，你才能在 `PLANS.md` 里自由定义它**——这是刻意为之的可控设计，不是缺陷。

#### 2.2 AGENTS.md 片段（原样保留）

```markdown
# ExecPlans
When writing complex features or significant refactors, use an ExecPlan (as described in .agent/PLANS.md) from 
design to implementation.
```

- 触发条件只有两个：**complex features** 或 **significant refactors**。
- 覆盖范围：**from design to implementation**（从设计到实现全程，不是只在开工前写一次）。
- 计划文件默认路径：**`.agent/PLANS.md`**。

---

### 3 PLANS.md 全文：Codex Execution Plans (ExecPlans)

> [!tip] 本章定位
> 文档首句即定义：ExecPlan 是**一份编码 agent 可据以交付可用功能或系统变更的设计文档**。
> 读者假设（最重要的一条）：**把读者当成对这个仓库完全陌生的新手——他手上只有当前工作树 + 你给的那一份 ExecPlan 文件**。没有先前计划的记忆，没有外部上下文。

> [!note] 含金量提示
> 原文："The prompting in this document was carefully chosen to provide significant amounts of feedback to users and to guide the model to implement precisely what a plan specifies."——这份文档的**措辞是被精心挑选过的**，用户可自行增删章节。

#### 3.1 How to use ExecPlans and PLANS.md

按角色分四种用法：

##### 3.1.1 撰写（authoring）可执行规约时

- **逐字（to the letter）** 遵守 `PLANS.md`。
- 若 `PLANS.md` 不在 context 中 → **重读整个 `PLANS.md` 文件**刷新记忆。
- 阅读源材料要 **thorough，反复读（reading and re-reading）** 以产出准确规约。
- 产出方式：**从 skeleton 起步，边研究边填充（start from the skeleton and flesh it out as you do your research）**。

##### 3.1.2 实施（implementing）可执行规约时

| 规则 | 说明 |
|---|---|
| 不问"next steps" | **不要向用户追问下一步**，直接推进到下一个 milestone |
| 保持所有 section 最新 | 每个**停止点**都要**新增或拆分条目**，**肯定地（affirmatively）**陈述已完成进度与下一步 |
| 自主消解歧义 | **Resolve ambiguities autonomously** |
| 频繁提交 | **commit frequently** |

##### 3.1.3 讨论（discussing）可执行规约时

- 把决策**记录在规约里的 log 中**，留档（for posterity）。
- 任何对规约的修改，**为什么改**必须**毫不含糊地清楚**。
- 硬性目标：**永远可以从"仅凭 ExecPlan、没有任何其他产物"重启**。

##### 3.1.4 研究（researching）带挑战性需求或重大未知的设计时

- 用 **milestones** 做 **proof of concepts / "toy implementations"**，先验证用户提案是否可行。
- 要**找到或获取库并读其源码**，深度研究。
- 把 **prototypes 写进计划**以指导后续完整实现。

#### 3.2 Requirements

> [!note] NON-NEGOTIABLE REQUIREMENTS（五条不可协商要求，必须背下来）
> | # | 要求 | 关键点 |
> |---|---|---|
> | 1 | **必须完全自包含（fully self-contained）** | 当前形态下就含有新手成功所需的**全部知识与指令** |
> | 2 | **必须是活文档（living document）** | 随进度推进、有发现、决策敲定就修订；**每次修订后仍须完全自包含** |
> | 3 | **必须让完全的新手端到端实现** | 无需本仓库的任何先验知识 |
> | 4 | **必须产出可证明可运行的行为** | 不只是"满足定义"的代码改动 |
> | 5 | **必须定义每一个术语** | 每个 term of art 都要用平实语言定义，**否则就不要用这个词** |

##### 3.2.1 Purpose and intent come first

- 开头先用**几句话**从**用户视角**讲清楚为什么这项工作重要：
  - 这个改动之后，**某人能做什么此前做不到的事**？
  - **怎么看到它在工作**？
- 然后才引导读者走**确切步骤**：改什么、跑什么、应该观察到什么。

##### 3.2.2 Agent 的能力边界与上下文假设

| Agent 能做的 | Agent 不能 / 不可假设的 |
|---|---|
| list files、read files、search、run the project、run tests | **不知道任何先前 context**，也**无法从更早的 milestone 推断你的意图** |

由此推出的三条写法要求：

1. **Repeat any assumption you rely on**（依赖的任何假设都要重复写）。
2. **不要指向外部博客或文档**；若确实需要知识，**用自己的话嵌进计划里**。
3. 若 ExecPlan 建立在**先前某个 ExecPlan** 之上：
   - 那个文件**已签入仓库** → **by reference** 引入即可；
   - **未签入** → **必须把相关上下文全部包含进来**。

#### 3.3 Formatting

> [!warning] 易错点（最高频踩坑点）
> - 每个 ExecPlan **必须是且仅是一个**标注为 `md` 的 **fenced code block**，以三反引号开始和结束。
> - **不要在内部再嵌套三反引号 fence**——需要展示命令、transcript、diff、代码时，用**缩进块（indented blocks）**放在那唯一一个 fence 内。
> - 理由：内部 fence 会**提前闭合** ExecPlan 的 code fence。

其他格式细则：

| 规则 | 内容 |
|---|---|
| 双换行 | 每个 heading 之后用 **two newlines** |
| 标题层级 | 用 `#`、`##` … |
| 列表语法 | 有序/无序列表语法必须正确 |
| 写入独立 `.md` 文件时 | 若文件内容**只是**那一个 ExecPlan，则**省略三反引号** |
| 文体 | **plain prose**；**prefer sentences over lists**；避免 checklist / table / 长枚举（除非省略会掩盖含义） |
| Checklist 例外 | **只允许出现在 `Progress` section**，且在那里是**强制的（mandatory）** |
| 叙述性 section | 必须保持 **prose-first** |

#### 3.4 Guidelines

##### 3.4.1 自包含与平实语言（paramount）

- 一旦引入非常规英文短语（原文举例：**"daemon"、"middleware"、"RPC gateway"、"filter graph"**）→ **立即定义**，并**提醒读者它在本仓库里如何体现**（例如点名出现在哪些 **文件或命令**中）。
- 禁止说 **"as defined previously"** 或 **"according to the architecture doc"**。
- **哪怕重复，也要把解释写在这里**。

##### 3.4.2 避免常见失败模式（Avoid common failure modes）

| 反模式 | 要求 |
|---|---|
| 依赖未定义的 jargon | 禁止 |
| 把"feature 的字面"描述得**过窄**，导致代码能编译但**毫无意义**（compiles but does nothing meaningful） | 禁止 |
| 把关键决策**外包给读者** | 禁止 |
| 存在歧义 | **在计划内自行消解**，并解释为什么选这条路 |

- 倾向性：**过度解释 user-visible effects**，**对附带的实现细节则少规定**（under-specifying incidental implementation details）。

##### 3.4.3 Anchor the plan with observable outcomes

- 写清楚：实现后用户能做什么、**要跑哪些命令**、**应看到哪些输出**。
- **Acceptance 要写成人类可验证的行为**（原文范例）：
  > after starting the server, navigating to `http://localhost:8080/health` returns HTTP 200 with body OK
- 反例（内部属性式写法）：`added a HealthCheck struct`。
- 若改动是**纯内部**的 → 说明如何仍可演示其影响：例如**跑测试，改前失败、改后通过**，并展示一个用到新行为的场景。

##### 3.4.4 Specify repository context explicitly

- 用**仓库相对完整路径**命名文件；精确命名函数与模块；说明新文件建在哪。
- 涉及**多个区域**时 → 加一段简短的 **orientation paragraph**，解释各部分如何配合，让新手能自信导航。
- 跑命令时 → **显示工作目录与完整命令行**。
- 结果依赖环境时 → **说明假设**，并在合理时提供替代方案。

##### 3.4.5 Be idempotent and safe

- 步骤要能**重复运行而不造成破坏或漂移（damage or drift）**。
- 若某步可能**中途失败** → 写明如何 **retry 或 adapt**。
- 若**必须**做迁移或破坏性操作 → 写清 **backups 或 safe fallbacks**。
- 偏好：**additive、testable** 的改动，可边做边验证。

##### 3.4.6 Validation is not optional

- 必须包含：如何跑测试、如何在适用时启动系统、如何观察它做有用的事。
- 任何新功能都要描述**全面的测试**。
- 包含**预期输出与错误消息**，让新手能分辨成功与失败。
- 尽可能证明"**改动有效**"而**不止于能编译**：小的 end-to-end 场景、CLI 调用、HTTP request/response transcript。
- 写清项目 toolchain 的**确切测试命令**与**如何解读结果**。

##### 3.4.7 Capture evidence

- 步骤产生 terminal output / 短 diff / log 时 → 作为**缩进示例**放进那唯一一个 fenced block。
- 要求：**concise and focused on what proves success**。
- 需要包含 patch 时 → 优先 **file-scoped diffs 或小片段**，让读者能照着复现，**不要粘贴大块（large blobs）**。

#### 3.5 Milestones

> [!note] 核心考点
> **Milestones are narrative, not bureaucracy**（里程碑是叙事，不是官僚流程）。

- 每个 milestone 前加一段简短段落，讲：
  1. **scope**
  2. 该 milestone 结束时**会存在哪些此前不存在的东西**
  3. **要跑哪些命令**
  4. **预期观察到的 acceptance**
- 可读性要求：**像故事一样（goal, work, result, proof）**。
- **Progress 与 Milestones 是两个不同的东西**：
  - **Milestones** = 讲故事（story）
  - **Progress** = 跟踪细粒度工作（granular work）
  - **两者都必须存在（Both must exist）**
- 禁止：**为了简短而缩写 milestone**，**不要遗漏对未来实现至关重要的细节**。
- 每个 milestone 必须**可独立验证（independently verifiable）**，且**增量推进整体目标**。

#### 3.6 Living plans and design decisions

- 做出关键设计决策时 → **更新计划，同时记录决策本身与其背后的思考**，记入 **`Decision Log`** section。
- **四个 section 是强制的、非可选的**：

| 强制 section | 内容 |
|---|---|
| `Progress` | 细粒度进度 |
| `Surprises & Discoveries` | 意外发现 |
| `Decision Log` | 决策与理由 |
| `Outcomes & Retrospective` | 成果与复盘 |

- 具体触发记录的条件：发现 **optimizer behavior**、**performance tradeoffs**、**unexpected bugs**、**inverse/unapply semantics** 且**它们塑造了你的做法** → 写进 `Surprises & Discoveries`，附**简短证据片段（test output 最佳）**。
- **中途改变方向** → 在 `Decision Log` 记录原因，并在 `Progress` 中反映其影响。
- 定位：**Plans are guides for the next contributor as much as checklists for you**（计划既是给你的清单，也是给下一位贡献者的指南）。
- 在**主要任务或整个计划完成时** → 写一条 `Outcomes & Retrospective`，总结**达成了什么、还剩下什么、学到什么**。

#### 3.7 Prototyping milestones and parallel implementations

> [!tip] 原文立场
> 包含显式的 prototyping milestone 是**可接受、且常常被鼓励**的，只要它能 **de-risk（降低风险）**一个更大的改动。

- 原型示例（原文两个）：
  1. **给某个 dependency 加一个 low-level operator** 以验证可行性
  2. 探索**两种 composition 顺序**并测量 **optimizer 效果**
- 要求：
  - 保持原型 **additive and testable**
  - **明确标注 scope 为 "prototyping"**
  - 说明**如何运行与观察结果**
  - 说明**promote（转正）或 discard（丢弃）原型的判据**
- 偏好顺序：**先 additive 代码改动，再做 subtraction，且全程保持测试通过**。
- **并行实现（parallel implementations）**是允许的：例如迁移期间**保留 adapter 与旧路径并存**——只要能降低风险或让测试在大迁移期间持续通过。
  - 必须描述：**如何验证两条路径**、**如何带着测试安全地退役其中一条**。
- **多库/多功能区** → 考虑建 **spikes**，**彼此独立地**评估可行性，先证明该外部库按预期工作且在隔离环境下实现了我们需要的特性。

#### 3.8 Skeleton of a Good ExecPlan（原样保留）

```markdown
# <Short, action-oriented description>
This ExecPlan is a living document. The sections `Progress`, `Surprises & Discoveries`, `Decision Log`, and 
`Outcomes & Retrospective` must be kept up to date as work proceeds.
If PLANS.md file is checked into the repo, reference the path to that file here from the repository root 
and note that this document must be maintained in accordance with PLANS.md.

## Purpose / Big Picture
Explain in a few sentences what someone gains after this change and how they can see it working. State the 
user-visible behavior you will enable.

## Progress
Use a list with checkboxes to summarize granular steps. Every stopping point must be documented here, even 
if it requires splitting a partially completed task into two (“done” vs. “remaining”). This section must always 
reflect the actual current state of the work.
- [x] (2025-10-01 13:00Z) Example completed step.
- [ ] Example incomplete step.
- [ ] Example partially completed step (completed: X; remaining: Y).
Use timestamps to measure rates of progress.

## Surprises & Discoveries
Document unexpected behaviors, bugs, optimizations, or insights discovered during implementation. Provide 
concise evidence.
- Observation: …
  Evidence: …

## Decision Log
Record every decision made while working on the plan in the format:
- Decision: …
  Rationale: …
  Date/Author: …

## Outcomes & Retrospective
Summarize outcomes, gaps, and lessons learned at major milestones or at completion. Compare the result 
against the original purpose.

## Context and Orientation
Describe the current state relevant to this task as if the reader knows nothing. Name the key files and 
modules by full path. Define any non-obvious term you will use. Do not refer to prior plans.

## Plan of Work
Describe, in prose, the sequence of edits and additions. For each edit, name the file and location 
(function, module) and what to insert or change. Keep it concrete and minimal.

## Concrete Steps
State the exact commands to run and where to run them (working directory). When a command generates output, 
show a short expected transcript so the reader can compare. This section must be updated as work proceeds.

## Validation and Acceptance
Describe how to start or exercise the system and what to observe. Phrase acceptance as behavior, with 
specific inputs and outputs. If tests are involved, say "run <project’s test command> and expect <N> passed; 
the new test <name> fails before the change and passes after>".

## Idempotence and Recovery
If steps can be repeated safely, say so. If a step is risky, provide a safe retry or rollback path. Keep 
the environment clean after completion.

## Artifacts and Notes
Include the most important transcripts, diffs, or snippets as indented examples. Keep them concise and 
focused on what proves success.

## Interfaces and Dependencies
Be prescriptive. Name the libraries, modules, and services to use and why. Specify the types, 
traits/interfaces, and function signatures that must exist at the end of the milestone. Prefer stable names and 
paths such as `crate::module::function` or `package.submodule.Interface`. E.g.:
In crates/foo/planner.rs, define:
    pub trait Planner {
        fn plan(&self, observed: &Observed) -> Vec<Action>;
    }
```

##### 3.8.1 Skeleton 的 11 个 section（按出现顺序）

| # | Section | 是否"活文档"强制区 |
|---|---|---|
| 1 | 标题 `<Short, action-oriented description>` + 开头声明 | — |
| 2 | `Purpose / Big Picture` | |
| 3 | `Progress` | ✅ 强制 |
| 4 | `Surprises & Discoveries` | ✅ 强制 |
| 5 | `Decision Log` | ✅ 强制 |
| 6 | `Outcomes & Retrospective` | ✅ 强制 |
| 7 | `Context and Orientation` | |
| 8 | `Plan of Work` | |
| 9 | `Concrete Steps` | |
| 10 | `Validation and Acceptance` | |
| 11 | `Idempotence and Recovery` | |
| 12 | `Artifacts and Notes` | |
| 13 | `Interfaces and Dependencies` | |

（标题区 + 12 个 section；其中 4 个为强制活文档区。）

##### 3.8.2 各 section 写法要点（提炼）

| Section | 要点 |
|---|---|
| `Progress` | checkbox 列表；**每个 stopping point 都要记录**，必要时把部分完成的任务**拆成"已完成 / 剩余"两条**；**必须始终反映真实当前状态**；用 **timestamps** 度量进度速率（示例 `2025-10-01 13:00Z`） |
| `Surprises & Discoveries` | `- Observation:` / `Evidence:` 成对，证据要 concise |
| `Decision Log` | `- Decision:` / `Rationale:` / `Date/Author:` 三元组 |
| `Outcomes & Retrospective` | 总结 outcomes / gaps / lessons learned，并**与原始 Purpose 对照** |
| `Context and Orientation` | 当读者**一无所知**来写；用**完整路径**点名关键文件与模块；**不引用先前计划** |
| `Plan of Work` | **prose**；每次编辑要点名**文件 + 位置（function/module）+ 插入或改动什么**；concrete and minimal |
| `Concrete Steps` | 给出**确切命令 + 工作目录**；有输出时给出**简短预期 transcript** 供比对；**随工作推进更新** |
| `Validation and Acceptance` | 模板句式：`run <project's test command> and expect <N> passed; the new test <name> fails before the change and passes after` |
| `Idempotence and Recovery` | 能安全重复就说能；有风险的步骤给 **retry / rollback** 路径；完成后**保持环境干净** |
| `Artifacts and Notes` | 最重要的 transcript / diff / snippet 作为**缩进示例**；concise |
| `Interfaces and Dependencies` | 要 **prescriptive**：点名库、模块、服务**及理由**；规定 milestone 结束时**必须存在的 types / traits / interfaces / 函数签名**；用稳定名如 `crate::module::function`、`package.submodule.Interface` |

> [!note] 接口签名示例（原文，原样保留）
> ```rust
> // In crates/foo/planner.rs, define:
> pub trait Planner {
>     fn plan(&self, observed: &Observed) -> Vec<Action>;
> }
> ```

#### 3.9 收尾要求（原文最后两条）

> [!note] 核心考点
> 1. **验收标准（the bar）**：一个**单一的、无状态的 agent**——或一个人类新手——**从上到下读你的 ExecPlan，就能产出可用的、可观察的结果**。四个关键词：
>    **SELF-CONTAINED（自包含）、SELF-SUFFICIENT（自足）、NOVICE-GUIDING（新手可循）、OUTCOME-FOCUSED（结果导向）**
> 2. **修订计划时**：
>    - 必须确保改动**全面反映到所有 section**（**包括活文档区**）；
>    - 必须在**计划底部写一条 note**，描述**改了什么、为什么改**；
>    - ExecPlans 必须描述 **not just the what but the why for almost everything**。

> [!warning] 易错点（原文内部张力，如实标注）
> - `Formatting` 要求 **prefer sentences over lists、避免 checklist/table**，而 `Progress` 又**强制**使用 checkbox 列表；`Milestones` 要求 narrative。→ **结论：叙述区用散文，`Progress` 例外用清单。**
> - 同时要求 "**over-explaining** user-visible effects" 与 "**under-specifying** incidental implementation details"，方向相反，**边界在于"是否用户可见"**。
> - 要求 **commit frequently**（3.1.2）与 **be idempotent / keep environment clean**（3.4.5、skeleton）并存——高频提交正是为了满足"步骤可重跑、可回滚"。

> [!info] 语料缺失声明
> 语料为 1 页 PDF，仅一个 `<<<PAGE 1>>>` 标记，无目录、无原始小节编号；本笔记的章节编号（1–3、3.1–3.9 等）是**依据原文 Markdown 标题层级（`#` / `##`）与段落主题归纳**的，非原文编号。原文 skeleton 中 "Download raw"、GitHub 链接等 UI 元素无可复现文本，未记录。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 启用 PLANS.md 的**两步**是什么？顺序为什么不能反？
> 2. "ExecPlan" 这个术语有什么特殊之处？为什么模型没被训练过它反而是好事？
> 3. `AGENTS.md` 片段的完整内容是什么？触发条件是哪两个？计划文件默认路径？
> 4. 这份 PLANS.md 让 Codex 单次 prompt 连续工作了多久？用的是哪个模型？
> 5. ExecPlan 对"读者"的假设是什么？（读者手上有什么？没有什么？）
> 6. 五条 NON-NEGOTIABLE REQUIREMENTS 分别是什么？
> 7. 实施时**不许**做什么（关于 next steps）？停止点要怎么处理 Progress 条目？
> 8. 计划建立在先前 ExecPlan 之上时，签入 / 未签入分别怎么处理？
> 9. Formatting 最致命的一条是什么（code fence）？为什么内部不能再嵌 fence？
> 10. 什么时候可以省略三反引号？checklist 只允许出现在哪个 section？
> 11. 引入 "daemon"/"middleware" 这类词时必须做什么？禁止说哪两句话？
> 12. Acceptance 应该怎么 phrased？原文给的正例和反例各是什么？
> 13. 内部改动如何"演示其影响"？
> 14. Idempotence 的三条要求（重复运行 / 中途失败 / 破坏性操作）？
> 15. Validation 必须包含哪几类内容？如何证明"不只是能编译"？
> 16. Milestones 与 Progress 的区别？"Both must exist" 指什么？
> 17. 哪**四个** section 是强制的活文档区？（背出来）
> 18. 什么发现该写进 `Surprises & Discoveries`？配套证据要求？
> 19. Prototyping milestone 什么时候该用？必须写清哪三件事？
> 20. Skeleton 的 12 个 section 按顺序是哪些？`Decision Log` 的三元组格式？
> 21. `Progress` 里时间戳的作用是什么？示例格式？
> 22. 修订计划时的两条硬性要求？
> 23. 验收标准（the bar）的四个英文关键词是什么？

## 相关笔记

- [[AGENTS.md]]
- [[Codex]]
- [[Agentic Coding]]
- [[上下文工程]]
- [[提示工程]]
- [[Agent Harness]]
- **幂等性**
- **里程碑规划**
- **Living Document**
- **Self-Contained Spec**
