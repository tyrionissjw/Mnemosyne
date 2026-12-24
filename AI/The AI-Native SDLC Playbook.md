---
title: "The AI-Native SDLC Playbook"
source: "The AI-Native SDLC Playbook.pdf"
author: "Louis Claxton (Anthropic)"
tags:
  - AI
  - SDLC
  - Claude Code
  - Agentic Coding
  - 工程治理
  - 复习笔记
date: 2026-12-02
type: review-note
pages: 54
status: 精读完成
rating: 核心必复习
source_chars: 67377
---

# The AI-Native SDLC Playbook

> [!abstract] 全文主线
> Anthropic Applied AI 团队把 Claude 嵌入 SDLC 六阶段（Plan → Design → Build → Test → Deploy → Maintain）的**实操手册**。核心论断：**代码不再是瓶颈**——build 塌陷到小时级后，瓶颈移到人速的 plan / review+test / deploy，旧管控与现实脱节。解法不是「加 AI 工具」，而是把流程重构成**循环**：每阶段以**已提交的工件**（`intent.md` → `spec.md` → `plan.md` → diff+tests → PR+review findings → incident record）交接并提交，下一阶段读它；人类注意力上移到**门禁（gates）**，AI 在门禁之内行动、不得越过生产闸门。每个 play 统一按「What changes / Getting started / 具体步骤 / Governance / How to measure（leading + lagging indicator）」五段式写，配有可直接抄的 `CLAUDE.md`、`SKILL.md`、`REVIEW.md`、hooks、YAML 工作流与 `bands.yaml`。

> [!note] 阅读定位
> 原文 54 页，PDF 无内嵌目录（p2 为扁平目录页）。本笔记按正文 9 章 + 6 阶段 play 逐节展开，所有配置/命令/脚本按原文照抄。这是**厂商实践指南**（Anthropic），配置键与产品行为以当时版本为准；p54 列出配套文档链接。

## 目录与卷前（p2）

- 01 Code is no longer the bottleneck（AI-native SDLC 是什么 · The shifts）
- 02 Plays（怎么读一个 play · 依赖图）
- 03 Stage 1 — Plan（Capture as `intent.md`）
- 04 Stage 2 — Design（Requirements and design）
- 05 Stage 3 — Build（Plan mode · Auto mode · `CLAUDE.md` · Skills · Hooks · Parallel sessions）
- 06 Stage 4 — Test（Give Claude a feedback loop · Continuous evals in CI）
- 07 Stage 5 — Deploy（AI in the PR review loop · Hooks as approval gates · CI/CD）
- 08 Stage 6 — Maintain（Closing the loop on metrics · Claude on call with Claude Tag）
- 09 Closing thoughts / Resources and acknowledgments

## 01 Code is no longer the bottleneck（p3）

> [!abstract] 开篇论断
> 组织已能以一年前不可想象的速度用 AI 写代码，但**代码周围的流程没有同步改变**——很多团队仍保留同样的审批门、评审、交接与策略，把 Claude Code 这类 agentic coding 带来的生产力收益卡住（p3）。

- 传统 SDLC 六阶段（plan / design / build / test / deploy / maintain）每阶段由不同角色拥有，靠**文档、工单、签字**流转；流程繁重是为了逐步问责与控制（p3）。
- 传统流程为「写代码是最耗时最贵阶段」的时代优化；PRD、估算仪式、产品安全评审都是为了让长达数周/月/季度的开发保持对齐（p3）。
- 传统管控假设**每一步都由人执行**；价值最大的组织已围绕 agentic AI 重建流程，同时保证 human in the loop（p3）。

### 瓶颈转移与三个后果（p4）

当代码不再是瓶颈、build 跑得比传统 SDLC 允许的更快时，三件事成立：

1. **瓶颈移到 build 左右两侧**——主要是 plan、review/test、deploy，仍以人速运行；
2. **管控与现实脱节、变得棘手**——人工逐行评审在人写代码时合理，agent 写了大部分 diff 后跟不上；
3. **治理成本上升**——例外仍要路由到每周/每月开会的会议与委员会。

- **安全瓶颈实例（p4）**：安全团队按人类产出定编，agent 放大代码产出后，要么评审队列堆积，要么代码评审不足。受监管组织两种都不能接受，所以安全与策略检查必须跟上 agent 速度。
- 结论：传统 SDLC 需要**与实现阶段同等程度的转型**（p4）。

> [!info] 建议复习原书图表：第 4 页 - 图 1 The bottleneck moved
> 核心结论：before agents 所有阶段都是人速；after agents 只有 build 塌陷到小时级，其它阶段长度不变——被回收的周期时间就在 build 两侧。

![[Pasted image 20261215110736.png|552]]
### What is an AI-native SDLC?（p5）

> [!note] 定义
> AI-native SDLC 是**重新构想的流程**：保留旧的控制目标，换新的执行手段（new enforcement）。流程从线性流变成**循环**，AI 嵌入每个点；自动交接与触发后续 play，解决传统阶段交接的手工与笨重（p5）。

> [!info] 建议复习原书图表：第 5 页 - 图 2 The line and the loop
> 核心结论：传统是「线」——一次缓慢的回退就是一个新发布周期；AI-native 是「环」——小时而非周，人类在环之上发起、指挥、治理。

![[Pasted image 20261215110925.png|612]]
### The shifts（p6）

> [!info] 建议复习原书图表：第 6 页 - 传统 SDLC vs AI-native SDLC 对照表
> 核心结论：右列共同的主线是 **committed artifact（已提交工件）**——每阶段以提交结束、下阶段以读取开始；大多数组织落在两列之间。

| 阶段 | Traditional SDLC | AI-native SDLC |
|---|---|---|
| **Plan** | 需求由委员会收集、研讨会与签字提炼、手写 | Claude 直接从源头综合痛点，写入 `intent.md`（人可读、机器可执行） |
| **Design** | spec 由分析师写、设计师解析 | 需求与设计压缩到与 agent 的一次工作会话，由编码为 skills 的标准引导、在 git 中版本化 |
| **Build** | 测试与代码手写，文档在开发后补 | 测试与代码由 AI 生成，机构知识维护为版本化的机器可读 `CLAUDE.md` 与 skills |
| **Test** | QA 门禁在阶段边界 | 连续 evals 织入实现过程 |
| **Deploy** | 人工逐行评审，治理在评审周期中（常不一致） | 多层 agentic review，人工评审保留给受监管与关键代码；治理在 AI 行动时以 hooks 作为审批门执行 |
| **Maintain** | 人盯生产找 bug | agent 监控线上部署；任何控制带越界被诊断并回写为新 `intent.md` |

- **工件链（p7）**：`intent.md`、`spec.md`、`plan.md`、diff 及其测试、带 review findings 的 PR、incident record。早期阶段以 `.md` 为主（产品负责人与 agent 都能读写同一文件）；Build 起工件是代码及其记录。**提交链就是审计轨迹**——谁要求了什么、agent 产出了什么、谁批准了。
- 人类对每个需要判断的决策仍然负责；在 agentic SDLC 中，**人类注意力随待审工件一起移动**（p7）。

> [!note] 原文金句（p7）
> Every stage commits an artifact the next stage can read. Together, the intent, the spec, the plan, the diff and the review findings are the audit trail.

## 02 Plays（p8）

> [!abstract] playbook 的核心
> plays 按六个**非线性**阶段分组（Plan / Design / Build / Test / Deploy / Maintain），覆盖完整生命周期。每个 play 统一五段式（p8）：
> 1. What changes；
> 2. Getting started；
> 3. 具体实施步骤；
> 4. Governance considerations；
> 5. How you measure whether it worked。

- 步骤是**模块化**的，组织可按需优先改造不同阶段；每个 play 在 "Prerequisites" 下列依赖，依赖图进一步说明（p8）。
- **闭环触发链（p8）**：接受的 `intent.md` → 触发需求与设计 pass；批准的 `spec.md` → 触发 plan mode；合并的 PR → 触发 pipeline；生产中控制带越界 → 写下下一个 `intent.md`，循环继续。
- 起步时人工逐步提示，终态是**每个被接受的工件触发下一道门**的循环；人类注意力集中在门禁上，审查 agent 标记的东西，而非每阶段从零开始（p9）。

> [!info] 建议复习原书图表：第 9 页 - 图 3 The play dependency graph
> 核心结论：列按阶段分组，**箭头给出采用顺序**，两者不是一回事。从任何 "clay play" 起步（没有箭头指向它，所以不依赖任何前置）；其它 play 的所有入边就是必须先采用的 play。

![[Pasted image 20261215112928.png|692]]

> [!warning] 原文笔误与图缺失（p9）
> "Start with any **clay** play" 中 "clay" 疑为 "play" 的笔误（PDF 文本抽取如此），此处照录。图 3 在语料中仅剩图注，实际箭头细节未抽出——依赖顺序无法从语料还原，未补造。

## 03 Stage 1 — Plan: Capture as `intent.md`（p10-13）

> [!abstract] 阶段目标（p10）
> 想法不再等待有人把它写下来。意图**一次捕获**，用提出者自己的话，成为版本控制的工件，下一阶段可直接行动。

### 捕获路径与 `intent.md`（p11）

- 意图的进入路径：人有想法、工单被创建、或告警暴露事件（见 Stage 6 Maintenance）（p11）。
- 人有想法时：与 Claude brainstorm，产出 markdown **proto-spec**；传统流程中同一人还得说服产品团队成员代为记录。
- proto-spec 人可读、版本受控、下一阶段可立即消费，保存为 `intent.md`。**无论来源是事件触发还是 agent，产品负责人都要在提交前审阅并纠正 agent 写的 `intent.md`**（p11）。
- 重复流程编码为 skills（p11）。

> [!info] 建议复习原书图表：第 11 页 - Traditional vs AI-NATIVE 对照
> 核心结论：传统路径要穿过 backlog 条目、user story、story point、refinement 会议，每次交接都丢失提出者原意；AI-native 让提出者直接写出包含 what/why/constraints 的 `intent.md`。

![[Pasted image 20261215113032.png|594]]
### Getting started（p12）

- **Prerequisites**：无。
- **Infrastructure**：非工程师也要有 Claude 访问（claude.ai 或 Cowork）；约定好的 `intent.md` 模板；产品负责人关注的、共享且版本受控的意图存放处。单产品最简单是产品仓库里的 `intent/` 目录，让工件链紧邻由它派生的代码。仅当意图跨多仓库时独立 intent repo 才值得开销；monorepo 中就是一个目录（p12）。
- 一次性搭建由平台/工程团队完成：技术成员建好 intent home 并决定写入权限（贡献者来自全组织）。仓库建好后，不懂 git 的贡献者也无需直接用 git——通过版本控制系统连接器（如 GitHub），Claude 可从 claude.ai / Cowork 代他们提交 markdown（p12）。

### How to execute it（p12）

1. 提出者用自己的话向 Claude 描述问题——今天不能做什么、谁受影响、什么算更好、什么不在范围内；**不需要正式语言**；
2. brainstorm 到想法具体化——Claude 会问分析师会问的问题：范围、用户、约束、成功标准；
3. 让 Claude 用组织模板写成 `intent.md`（模板可编码为 skill，由技术成员建立、lead 签字）：问题、期望结果、受影响用户与系统、约束、未决问题；
4. 提出者纠正 Claude 误解的地方；
5. 提交到共享 home——作者与时间戳进入记录，产品负责人从此接手。

### What it looks like: `intent.md`（p13）

```markdown
# Intent: claims status self-service
Author: J. Ortiz (claims operations). Status: draft.

## Problem
Customers phone the contact center to ask where their claim is.
Handlers spend roughly a third of call time on status-only queries.

## Proposed outcome
Customers see claim status, next step and expected date in the portal.

## Affected users and systems
Claims handlers, portal team, claims-core API.

## Constraints
No new PII in the portal session. Existing authentication only.

## Open questions
Do third-party loss adjusters need access too?
```

### Governance considerations（p13）

- 证据是**已提交的 `intent.md`**——列出作者、时间戳、完整修订历史，记录在 intent home 的 git history；
- 产品负责人批准；送进 Stage 2 的 accept/reject 决策记为 merge 或 closing review。

### How to measure it（p13）

- **Leading indicator**：从第一次对话到 `intent.md` 提交的时间（从 git history 读作者与时间戳）；预期从数周的需求引导与 refinement  cycle 降到**小时**。
- **Lagging indicator**：survival rate——产品负责人接受进入 Stage 2 而非关闭的 `intent.md` 比例；决策记为工件 merge 或 review 关闭。此外统计同一变更首个 `spec.md` 提交之后仍对 `intent.md` 做的修改次数。

## 04 Stage 2 — Design: Requirements and design（p14-17）

> [!abstract] 阶段目标（p14）
> 需求与设计**压缩成一次会话**；策略在写 spec 时就被应用，而不是几周后的评审中才发现。

- 产品负责人批准 `intent.md` 后，Claude 接受它并产出 requirements and design spec，受组织的 brand / security / compliance / UX skills 引导（p15）。
- 产品负责人**审但不写** spec；目标是产出工程团队可据此计划的 spec，并**标记关注区域**（p15）。
- 前端是最清晰的例子：`intent.md` 被接受后，产品负责人在 Claude Design（beta）中 mock 设计、迭代，再导出到 Claude Code 构建（p15）。

> [!info] 建议复习原书图表：第 15 页 - Traditional vs AI-NATIVE 对照
> 核心结论：传统上需求与设计由不同团队分阶段执行（为问责，但慢且有损）；AI-native 在一次提示会话中完成，由组织 skills 约束并标记关注点。

### Getting started（p15-16）

- **Prerequisites**：写好 `intent.md`，并把 brand / security / compliance / UX 策略写成 skills。
- **Infrastructure**：有 Claude 访问的产品负责人；不需要工程技能。

### How to execute it（p16）

1. 产品负责人开启带组织 skills 的会话，附上 `intent.md`；
2. 提示词指向 `intent.md`、点名约束、要求标记关注点。先手工跑，再固化为组织级 slash command。进而把 intent home 中 `intent.md` 的接受设为触发器，用非交互 job 在 merge 时启动、加载组织 skills 跑 pass、把 `spec.md` 作为 PR 提交（CI/CD 接线见 Stage 5）。此后产品负责人首次介入就是评审（p16）；
3. 产品负责人对照想法审 spec：是否解决所述问题、`intent.md` 的未决问题是否被回答或结转；
4. **先处理标记的关注点**——那是分析师会升级的点；产品负责人在工程看到 spec 前与每个策略负责人解决（p16）；
5. 把 `spec.md` 与 `intent.md` 一起提交——文件对记录「要求了什么」与「决定了什么」；
6. 产品负责人决定 spec 与 intent 是否进入 build；组织定义为较高风险的事项咨询技术 lead。**这个决定永远由人类做出**；接受 spec 才启动 Stage 3 的 plan mode play（p16）。

### What it looks like: 设计提示词（p16）

```text
Read the attached intent.md and produce a requirements and design spec for
integrating it into our existing codebase. Apply the skills available to you
so the plan conforms to our brand guidelines, security policies and UX
standards. Document the spec fully as spec.md, ready to hand to the
engineering team. Describe clearly any areas of concern, especially where you
cannot satisfy contradicting policies.
```

### Governance considerations（p17）

- live policy 在写 spec 时**被读取并应用**，而不是几周后评审才发现问题；
- 组织 skills 作为对 spec 的约束；spec、产出它的提示词、**当时生效的 skill 版本**都记录在版本控制中；
- 产品负责人签核 spec，标记的关注点路由给具名策略负责人；
- 文件对 `intent.md` + `spec.md` 都在版本控制中（p17）。

### How to measure it（p17）

- **Leading**：同一变更从 `intent.md` 提交到 `spec.md` 提交的耗时（两个 git 时间戳），与旧的需求+设计周期对比。
- **Lagging**：build 开始后的需求返工——统计同一变更在首个 `plan.md` 提交之后仍发生的 `spec.md` 提交次数（`git log` 直接给出）。

## 05 Stage 3 — Build（p18-29）

> [!abstract] 阶段目标（p18）
> **没有接受的计划就不实现任何东西**。机构知识变成 agent 读取的文件，护栏以代码运行而非依赖习惯。

### Claude Code plan mode 作为默认起点（p19）

- 工程师以 **plan mode** 开启 Claude Code 会话，给 Claude 已批准的 `spec.md`，让它**反过来采访工程师**，迭代计划直到满意（p19）。
- plan mode 中 Claude **可以读代码库但不能改任何文件**；工程师在写代码前纠正计划，批准版本提交为 `plan.md`，供后续阶段核对（p19）。
- 对照：传统做法中「怎么改、改哪些文件、哪些测试」只在工程师脑子里或工单评论里，审查者先看到的是完成的 diff，返工已慢；AI-native 先有书面计划（p19）。

**How to execute it（p19-20）**

1. 以 plan mode 开启会话；
2. 给 Claude `intent.md` 与 `spec.md`，要求实现计划**点名改动文件、工作顺序、证明用的测试**；
3. 质询计划：这个改动可能破坏什么？哪一步最危险？Claude 选择不做的其它方案是什么？
4. 迭代到「一个没看过这段对话的工程师也能只靠计划实现」；
5. 把批准的计划提交为 `plan.md`——进入审计轨迹，Stage 5 的 PR review play 会据此核对最终 diff；
6. 接受计划让 Claude 实现——计划扎实时常**一次通过**；
7. 实现偏离计划时，**在同一个 commit 中更新 `plan.md`**；考虑用 hook 强制二者同步（p20）。

**`plan.md` 示例（p20）**

```markdown
# Plan: claims status self-service (from intent.md 2026-06-02)

## Files that change
portal/src/claims/StatusPanel.tsx (new), claims-api/routes/status.py,
claims-api/tests/test_status.py

## Order of work
1. Add the status endpoint behind existing auth.
2. Panel against the endpoint.
3. Wire into the portal nav.

## Risks
The claims-core API rate-limits at 50 rps; the panel must cache.

## Proof
test_status.py covers the four claim states; screenshot matches the
approved mock.
```

- **Governance（p20）**：设计评审在任何代码生成**之前**，此时改方向只是改文档；plan mode 自身强制这一点（工程师接受前 Claude 不能编辑文件）。计划及修订与「谁接受」一起记录。常规改动由工程师批准，组织定义的较高风险项给 tech lead / architect。
- **How to measure（p21）**：Leading = 首次实现通过即合并的改动占比 + 从计划批准到 PR 合并的时间（数据在 PR metadata）；Lagging = 每变更的返工轮次 + 合并后的 diff 仍与提交的 `plan.md` 相符的频率。

### Claude Code on auto mode（p21）

- auto mode：工程师批准计划后，Claude 应用每次改动**不再逐次询问**（p21）。
- 当后续 plays 的护栏成熟——调好的 `CLAUDE.md`、编码策略的 skills、阻止不安全动作的 hooks、Claude 能运行的测试套件——**auto-accept 成为常规工作的默认**：紧凑的 `spec.md`、小的 blast radius、测试已覆盖的代码（p21）。
- 转移：从「看 agent 编辑并审查每个动作」转向**更长自治会话之后的工件审查**（p21）。
- auto-accept 配合 worktrees 支持个人与团队并行，是自治运行 SDLC、闭合 Stage 6 循环的基础（p21）。

### SIDEBAR：遗留系统与唯一真相源（p22）

> [!warning] 适用范围
> 此 sidebar 适用于流程产生的**每一个工件**（p22）。

- 既有 SDLC 已有工件跟踪，只是不在 markdown：工单在 Jira、需求在带监管追溯的工具、设计在 Figma、变更审批在 change board。这些系统难取代——审计员与监管方已接受、其它团队依赖——AI-native SDLC **必须绕着它们适配**（p22）。
- 转型时**为每个工件指定一个系统作为 source of truth**，其它只保存副本或链接。三种配置：
  1. **repo 作为真相源**：markdown 工件是权威记录，遗留系统引用 commit 内的文件。对工程主导的组织最干净——所有记录在一个工具、一个时间戳权威（p22）。
  2. **遗留系统作为真相源**：Jira / ServiceNow / 需求工具持权威记录，markdown 是工作副本。Claude 会话开始时读取记录，并在产出 spec / plan 的同一会话内通过 **MCP connector** 写回（p22）。
  3. **链接作为最低门槛**：所有工件记录 record ID，所有遗留记录含 markdown 文件的 commit SHA。接受「两个真相源」的过渡态（p22）。
- 两者可共存，只要有链接或声明其一为真相源（p22）。

### The `CLAUDE.md`（p23-24）

- `CLAUDE.md` 给 Claude **新同事入职所需上下文**：约定、命令、架构、团队最常见的错误。过去在人的脑子里和 wiki 上的知识变成 agent 每次会话开始读取的文件，由全团队维护、每次犯错就迭代（p23）。

**Getting started（p23）**

- Prerequisites：无。Infrastructure：一个仓库、装好 Claude Code、一位熟悉代码库的工程师。
1. 在仓库运行 `/init`——Claude 从所见内容生成起始 `CLAUDE.md`；
2. **精简到新人第一天需要的内容**：保留 build/test/lint 命令、重要约定、Claude 反复出错的点；
3. 提交到仓库根，全团队共享一份、改动像代码一样 review；
4. 工作规则：**Claude 同一个错误犯两次，修正就写进 `CLAUDE.md`**；
5. **保持在一页以内**——Claude 会话开始读全部内容，陈旧内容白白占用上下文。

**示例 `CLAUDE.md`（p24）**

```markdown
# Payments service

## Commands
- Build: make build
- Test: make test (unit), make itest (integration, needs docker)
- Lint: make lint (runs in CI; fix before pushing)

## Conventions
- Java 21, Spring Boot 3. No new Lombok.
- Money is always BigDecimal, never double.
- Every endpoint needs an integration test in src/itest.

## Architecture
- api/ holds REST controllers, core/ holds domain logic,
  adapters/ talks to external systems.
- Kafka events are defined in schemas/; never edit generated classes.

## Things Claude gets wrong
- Do not bump dependency versions; the platform team owns them.
- The legacy v1/ package is frozen; changes go in v2/.
```

- **Governance（p24）**：文件版本受控 → agent 依循的指令可审查可审计；团队约定通过文件应用，改动记录在 git history，code owner 在 PR review 中批准。
- **How to measure（p24）**：Leading = Claude 重复犯 `CLAUDE.md` 本应防住错误的频率（修正/改动在 git history 中追踪）；Lagging = 新成员到首个 PR 合并的时间（来自 PR history）。

### Skills as institutional knowledge（p25-26）

- skills 让机构知识**可操作**：指令显式、版本受控、广泛适用、策略变化时集中更新（p25）。
- 经验法则：**必须为「需要一致执行」的机构知识写 skill；不要为属于 `CLAUDE.md` 或提示词的内容写 skill**（p25）。
- Prerequisites：无（有 `CLAUDE.md` 有帮助，但 skill 不依赖它）。Infrastructure：一个有具名 owner 和书面真相源的策略。

**How to execute it（p25）**

1. 挑一条当前执行不一致的知识——安全标准、API 设计约定、品牌规则；
2. 写为 skill：一个含 `SKILL.md` 的文件夹，frontmatter 说明**何时触发**，正文说明**做什么**；工程师依据策略 owner 的真相源、借 Claude 协助撰写；
3. 放入仓库 `.claude/skills/<name>/` 随代码交付，或通过 plugin 全组织分发；
4. **测试触发**：用不同方式让 Claude 做相关任务，确认每次都加载；
5. 策略变化时改 skill，由策略 owner 签字；
6. 工程师下次会话自动拿到新版本。

**示例 `.claude/skills/secure-api-review/SKILL.md`（p26）**

```markdown
---
name: secure-api-review
description: Apply the API security standard. Use whenever creating or
modifying an external-facing endpoint, reviewing API code, or
generating an OpenAPI spec.
---

# Secure API review

When you create or change an API endpoint:

1. Authentication: every endpoint requires the gateway JWT;
   no anonymous routes outside /health.
2. Input validation: validate request bodies against the OpenAPI
   schema and reject unknown fields.
3. Audit: every state-changing endpoint emits an audit event with
   actor, action, entity and timestamp.
4. Data classification: fields tagged pii in the schema must never
   appear in logs or error messages.

Run scripts/check-endpoints.sh and include its output in your summary.
```

> [!warning] 关键边界（p26）
> skill 是**建议性控制（advisory control）**——它让 Claude 在写代码时**很可能**应用策略，但**没有任何东西强制会话遵守**。必须始终成立的策略需要 skill 背后有确定性机制：阻止动作的 hook，或在 PR 重新检查策略的 review pass。**skill 让违规变少，hook 让违规近乎不可能。** skill 调用记录在 session trace 中，策略 owner 像审代码一样审 skill 改动。

- **How to measure（p26）**：Leading = 从策略 owner 批准变更到更新后的 skill 合并的时间（skill 文件夹的 PR）；Lagging = 引用该策略的 PR review findings 数——skill 生效后应趋近零；若不降，说明 skill 没触发或文本已偏离正式策略。

### Hooks as build-time guardrails（p27）

- skill 是建议性控制，**hook 是其背后的确定性层**。实现阶段 Claude 的动作大多是文件编辑与 shell 命令，所以 build 阶段是 hooks 触发最频繁之处（p27）。
- build-phase hooks 可以：
  - **阻止**对受保护路径（generated classes、frozen package）的编辑；
  - 文件编辑后**运行 formatter 与 linter**，让漂移不累积；
  - 让 credential 不进入 diff。
- **任何必须无例外成立的 policy skill 都要有 hook 兜底**（p27）。
- hook 每次匹配动作都运行 → build-phase hooks 应**快速且限定在改动文件**；重检查（完整测试套件）放在 commit 或 PR（p27）。
- **需要人工批准的 hook 属于 Stage 5 的 gates**——build 中的审批提示会让人重新回到所有并行会话的关键路径上（p27）。

### Parallel sessions and subagents（p27-29）

- **Parallel session** = 另一个完整的 Claude Code 实例，在自己的 git worktree 中做独立任务；各会话互不知情，工程师是唯一共享点（p27）。
- **Subagent** = 单个会话内、有自己上下文窗口与工具限制的作用域助手，适合在多个任务中重复出现的job（如验证应用按预期运行）（p27）。
- 二者作用不同：parallel sessions 提高一名工程师**在飞任务数**；subagents 让每个会话**聚焦自己的任务**（p28）。
- 对照：传统一人一次一任务、大量时间花在 build/test/等待评审；AI-native 一人同时跑多个会话（各在 worktree），重复工作变成有独立上下文与工具限制的 subagent，工程师转为 orchestrating、进而构建并监控循环（p28）。

**Getting started（p28-29）**

- Prerequisites：`CLAUDE.md`（所有会话都读）；Stage 4 的反馈循环也有帮助（会话能自查则少需监督）。
- Infrastructure：git 仓库（隔离来自 worktrees），权限调好——组织认为安全的命令不让会话等审批提示。
1. 用 plan mode 的 plan 判断独立性，把工作拆成**触碰不同文件**的任务；共享文件的任务放在单个会话里顺序执行；
2. 每个并行任务一个 worktree，例如 `claude --worktree feature-auth` 与 `claude --worktree fix-rate-limit` 分在两个终端；worktree 是独立分支上的独立 checkout，防止会话撞文件；
3. **2–3 个会话是合理起点**；实际上限是一个人能好好审查的流数——只在审查跟得上时增加；
4. 把重复 job 变成 subagents，定义在 `.claude/agents/` 的 markdown 中，每个含 name、何时使用的描述、可用的 tools。例子：主 agent 完成后剥离不必要复杂度的 code simplifier、运行应用检查行为的 verifier、探索代码库并回报而不淹没主上下文的 researcher。定义提交进 git 全团队共享（p29）。

**示例 `.claude/agents/verifier.md`（p29）**

```markdown
---
name: verifier
description: Runs the app and checks the change works before the session
reports done
tools: Bash, Read
---

Start the app with make run. Exercise the changed behavior and the two
nearest neighboring flows. Report what you ran, what you saw, and any
behavior that does not match plan.md. Do not fix anything; report only.
```

- **Governance（p29）**：更多会话意味着更多产出，控制必须来自仓库中的配置——hooks 与权限设置适用于所有会话；会话行为被记录并归因到运行它的工程师。
- **How to measure（p29）**：Leading = 审查质量不下降前提下的每工程师并发会话数（从 OpenTelemetry export 计数）+ 一天中用于指挥而非等待的比例；Lagging = 每工程师每周合并变更数，与 PR history 得出的返工率一起读。

## 06 Stage 4 — Test（p30-35）

> [!abstract] 阶段目标（p30）
> 每个会话在人类看到之前**检查自己的工作**；引导 agent 的配置要像它写的代码一样做回归测试。

### Give Claude a feedback loop（p31）

> [!note] 核心原则
> 永远给 Claude 验证自己工作的手段——测试、构建或截图 diff。会话在人看到之前自查并自修（p31）。

- **反馈循环 ≠ verifier subagent**（p31）：
  - 反馈循环**贯穿整个任务**，按需运行多次；
  - verifier subagent 是**最终检查的一种打包方式**——会话自认为完成后用**全新上下文窗口**跑一次，使结论不被产出代码的假设污染。
- 对照：传统信号来得晚（CI 几分钟、测试员几天、生产几周）；agent 产出代码时延迟信号意味着人必须检查全部输出，**人成为瓶颈**。AI-native 让会话自查，交到工程师手上的已通过检查（p31）。
- Prerequisites：无。Infrastructure：测试套件与构建各一条命令本地可跑；UI 工作还需要 Claude 能看到结果——浏览器工具或通过 MCP 接的截图工具（p31）。

**How to execute it（p32）**

1. 若今天检查工作需要一串命令加环境知识，把它包成单一 target（如 `make test` / `npm test`），**失败时非零退出**；
2. 在 `CLAUDE.md` 的 Commands 段列出每个命令及**健康输出的样例**；
3. **声明可量化的目标**，让 Claude 无需问人就能自查：「`test_status.py` 中所有测试通过」「截图与附上的 mock 一致」「端点返回 200 且含新字段」；
4. **bug 修复先写失败测试**：让 Claude 把 bug 复现成测试、运行、确认因预期原因失败，提交该测试；**然后**才让 Claude 在不改测试的前提下让它通过，由最后一步的 test-file hook 强制。修复前就存在、且 agent 无法改写的测试，是 bug 已消失的证据（p32）；
5. UI 工作用视觉检查闭环：给 Claude 浏览器/截图工具与 mock，让它迭代——实现、截图、比较、调整；2–3 轮正常，结果应逐轮变好；
6. 把验证纳入「done」：写进 `CLAUDE.md`——报告任务完成前跑测试并展示输出；
7. **保护循环本身**——修代码的 agent 不能削弱对该代码的检查。用 hook 在 fix 任务期间阻止编辑测试文件；替代方案是在 review 中查 diff、拒绝任何触碰测试的改动（p32）。

**`CLAUDE.md` 验证块示例（p33）**

```markdown
## Verifying your work
- Build: make build (must finish with "Build succeeded")
- Test: make test (all green; never skip or delete a failing test)
- Lint: make lint (zero warnings)

Run all three before reporting any task complete, and paste the output.
If a test fails, fix the code, not the test.
```

**Governance（p33）**

- **What is enforced**：任务报告完成前的验证、fix 期间禁止 agent 编辑测试文件——组织要求保证的地方用 hooks 实现；
- **Evidence**：`make test` 的字面输出、构建日志、Claude 运行并粘贴的截图 diff——证据来自工具链；
- **Where logged**：session transcript（OpenTelemetry export 转发到组织可观测栈）+ PR 的 check run，审查者与后续审计者都能看到；
- **Who approves**：审查 PR 的 code owner——机械证据已附，他可以专注意图与风险。

- **How to measure（p33）**：Leading = agent 编写改动的首次 CI 通过率（CI 已支持）；Lagging = 每个 PR 的审查时间（应随测试接管 reviewer 原本抓的东西而下降）+ 来自 incident tracker 的变更失败率。

### Continuous evals in CI（p34-35）

- evals 是 AI-native 对应 stage-gate QA 的东西：一套**在 agent 配置变化时运行**的套件。换模型或重写提示词时，eval suite 回答「agent 是否仍以同样标准完成工作」（p34）。
- evals 应视为**活套件**：模型进步后曾经有区分度的 case 不再有区分度，必须从持续监控中新增 case（p34）。
- 视用例不同，有些团队更愿意按固定节奏离线跑，而不是每次变更都跑；以下步骤针对持续评测（p34）。
- Prerequisites：`CLAUDE.md` + 反馈循环。Infrastructure：能非交互运行 Claude Code 的 CI，以及有 eval 运行预算的 API key。

**How to execute it（p34-35）**

1. 平台工程师从近期工作中收集 **20–50 个真实任务**及其期望/接受结果；
2. 每个任务写成一个 eval：提示词 + 定义可接受的标准（测试通过、lint 干净、行为不变、遵循策略）；
3. 套件在 CI 中**按计划**且**在 `CLAUDE.md` / skills / hooks 变更时**非交互运行——这些配置在引导 agent，值得像代码一样回归测试；
4. **以结果门禁配置变更**——skill 变更导致通过率下降则先审后合；
5. **每次生产事故生成一个 eval**，由事故负责团队编写，作为回归测试永久留在套件中（p35）。

**`.github/workflows/agent-evals.yml`（p35）**

```yaml
name: Agent evals
on:
  pull_request:
    paths: ['CLAUDE.md', '.claude/**']
  schedule:
    - cron: '0 2 * * *'

jobs:
  evals:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g @anthropic-ai/claude-code
      - name: Run eval suite
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          for eval in evals/*.json; do
            claude -p "$(jq -r '.prompt' $eval)" \
              --allowedTools "Read,Edit,Bash(make test)" \
              --output-format json > result.json
            ./evals/check.sh "$eval" result.json
          done
```

- **Governance（p35）**：evals 给出跟得上 agent 产出的 QA 门禁；通过率阈值作为 merge check 强制；运行留下日志供跨时间比较；配置变更由所属团队批准。
- **How to measure（p35）**：Leading = evals 通过率随时间的变化（每次运行报告）+ 生产事故变成永久 eval 的耗时；Lagging = CI 捕获的回归数与生产发现的回归数（来自 incident tracker）对比。

## 07 Stage 5 — Deploy（p36-46）

> [!abstract] 阶段目标（p36）
> **评审双向运行**（Claude 既给评审也收评审），治理在 agent 行动时执行。Agent 做**直到生产闸门为止的一切，闸门之后一步不做**。

### AI in the PR review loop（p37）

- Claude 既评审进来的 PR（按组织策略），也处理自己 PR 上的评审意见。工程师可把 PR 评审注意力上移到**行为层面**——判断意图与风险（p37）。
- 对照：传统评审容量按人类产出来规划，PR 等人读完全部、评审质量随 reviewer 负载波动、作者追着催而积压增长。AI-native：所有 PR 得到**完全相同的一组评审 pass**，findings 按严重度排序；人类注意力上移一层——改动是否实现了 plan 的意图、风险是否可接受（p37）。

**Getting started（p37）**

- Prerequisites：Stage 3 更新过的 `CLAUDE.md`；评审 pass 若执行书面策略则配 skills；定义好的 subagents。
- Infrastructure：装了 Claude 集成的仓库——管理员启用的 managed Code Review（research preview），或在自己 CI 中跑 `claude-code-action`（需要时经 AWS Bedrock / Google Vertex / Microsoft Foundry 路由模型调用）；还值得配要求 code owner 批准的 branch protection。

**How to execute it（p38）**

1. 最快起步是 managed Code Review 服务：管理员启用并选仓库。需要控制流水线或用自有云协议路由 API 调用时，用自己的 CI 跑 `claude-code-action`（p38）；
2. tech lead 把评审策略写成仓库根的 `REVIEW.md`，分成组织关心的 pass：bugs 与逻辑错误；security 与漏洞；对 spec（`spec.md`）、实现计划（`plan.md`）与设计原则的合规。同时定义什么算 Important 而非 Nit、什么跳过（p38）；
3. tech lead 设定人类阈值：findings 本身不批准也不阻断 PR，branch protection 仍要求 code owner 批准。想以 findings 门禁 merge 的平台工程师可以读 check run 发布的机器可读严重度计数（p38）；
4. 评审者或作者在任何评审意见上 `@claude`，Claude 处理意见并推修复，PR thread 记录请求与改动。此修复循环走 `claude-code-action`；managed 服务中 `@claude review` 请求一次新评审。对 Claude 自己开的 PR，可以进一步让它 **babysit PR 直到合并**：团队把循环包成自定义 slash command，扫过未解决的评审意见与失败检查、处理并推修复，直到 PR 全绿、只等 code owner 批准（p38）；
5. **评审 findings 回灌 `CLAUDE.md`**：同一错误被评审标记第二次时，修正作为该次评审的一部分写入 `CLAUDE.md`——因为评审读 `CLAUDE.md`，从下一个 PR 起就会被抓住。评审也会标记某个改动使 `CLAUDE.md` 过时（p38）；
6. 每月 tech lead 通过给 findings 评级来调优评审器，并在 `REVIEW.md` 中限制 Nit 数量；生成路径与 CI 已强制的内容排除在外（p38）。

**`REVIEW.md` 示例（p39）**

```markdown
# Review instructions

## Passes
Run three passes and tag each finding with its pass:
- Bugs: logic errors, broken edge cases, subtle regressions
- Security: injection risks, authentication gaps, PII in logs
- Compliance: the change matches spec.md, plan.md and our design principles

## What Important means here
Reserve Important for findings that would break behavior, leak data
or breach a policy. Style and naming are nits.

## Cap the nits
Report at most five nits per review; summarize the rest as a count.

## Do not report
Generated files under src/gen/ and anything CI already enforces.
```

- **Governance（p39）**：职责分离得以保持——**写代码的 agent 无法批准自己的代码**。`REVIEW.md` 策略应用于所有 PR；findings、修复、评级、批准都记在 PR history，PR 即审计记录。批准来自人类的 branch protection，由 findings 提供信息。
- **How to measure（p39）**：Leading = 到首次评审的时间（应降到分钟）+ 无需人碰分支就解决的评审意见比例（数据直接存在 Git 上）；Lagging = merge 前捕获的缺陷与漏洞 vs 逃逸到生产的（来自 PR history 与 incident tracker）。

### Hooks as approval gates（p40-44）

- build 阶段的 hooks 是护栏（允许/阻止，无人参与）；hook 也可以**询问**——暂停动作直到特定人批准，这正是发布门禁所需（p40）。
- 放在 Deploy 章是因为发布门是最清晰的例子，但 hooks **并非 deploy 专用**——Claude 行动的任何地方都运行（如 Stage 3 阻止无 change ticket 时编辑 migrations / infra，Stage 4 阻止 fix 任务中编辑测试文件）（p40）。
- Prerequisites：无。Infrastructure：一份书面的、变更流程所需审批清单。

**How to execute it（p40）**

1. 工程领导层与变更管理、合规一起列出必须保留的人工审批门——变更管理签字、发布授权、受保护路径编辑；
2. 平台工程师把每个门表达成一个 hook：**在 Claude 行动前运行的脚本，可 allow / ask / block**；
3. 团队 hooks 放 `.claude/settings.json` 进 git；不可协商的 hooks 放在平台/IT 管理员拥有的 **managed settings** 中，个人工程师无法关闭；
4. **block 必须自我解释**——hook 阻止动作时，原因与审批路径要出现在 Claude 的输出中。

**`.claude/settings.json` 与 `production-gate.sh`（p41）**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/production-gate.sh"
          }
        ]
      }
    ]
  }
}
```

```bash
#!/bin/bash
# Production deploys require a named release authorization
cmd=$(jq -r '.tool_input.command' < /dev/stdin)
if [[ "$cmd" == *"deploy"* && "$cmd" == *"production"* ]]; then
  if [ -z "$RELEASE_APPROVAL" ]; then
    echo "Production deploys need a release authorization." >&2
    exit 2   # exit 2 blocks the action; the message goes to Claude
  fi
fi
exit 0
```

- **Governance（p41）**：hooks 就是审批门——门条件对每次、对每个人都强制；allow / block 决策带时间戳记录；门还定义「什么算批准」——批准的 change ticket 或 release manager 签字。

**WORKED EXAMPLE：受监管企业的 managed settings（p42）**

由平台团队经 MDM 或 admin console 下发，工程师无法编辑或覆盖任何部分：

```json
{
  "permissions": {
    "deny": ["Read(.env*)", "Read(./secrets/**)", "WebFetch", "Bash(curl *)", "Bash(wget *)"],
    "allow": ["Bash(git *)", "Bash(make build)", "Bash(make test)", "Bash(make lint)"],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true,
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "network": {
      "allowedDomains": ["git.internal.example.com", "registry.npmjs.org"]
    },
    "credentials": {
      "files": [
        { "path": "~/.ssh", "mode": "deny" },
        { "path": "~/.aws/credentials", "mode": "deny" }
      ],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  },
  "allowManagedHooksOnly": true,
  "disableSideloadFlags": true,
  "allowManagedMcpServersOnly": true,
  "strictKnownMarketplaces": [
    { "source": "github", "repo": "example-corp/approved-plugins" }
  ],
  "requiredMinimumVersion": "2.1.193"
}
```

> [!info] 建议复习原书图表：第 43 页 - 「每一行买到什么控制」逐项解释
> 核心结论（按原文 p43 逐条）：
> - `permissions.deny` 让 secret 不进 agent 上下文、阻断任意网络出口；`permissions.allow` 预批准安全内循环，避免 deny 列表造成 prompt fatigue；
> - `disableBypassPermissionsMode` + `allowManagedPermissionRulesOnly` → 任何工程师、项目文件、命令行标志都不能放宽规则；
> - `sandbox` 补上 permissions 补不了的洞：工具级 deny WebFetch 挡不住 shell 命令联网，OS 级域名 allowlist 直接断网；
> - `failIfUnavailable` + `allowUnsandboxedCommands` 让沙箱成为门——沙箱起不来 Claude Code 拒绝启动；沙箱内失败的命令不能到沙箱外重试；
> - `credentials` 补上 deny 规则的洞：`permissions.deny` 只管 Claude 的文件工具，沙箱内 shell 默认仍能读 `~/.ssh` / `~/.aws/credentials`——此块拒绝这些读取并从每个沙箱命令环境中剥离具名 secret；
> - `allowManagedHooksOnly` → 只有本 play 的审批 hooks 运行，本地不能添加或替换；
> - `disableSideloadFlags` + `strictKnownMarketplaces` → 工程师机器上的每个 skill、agent、hook、MCP server 都来自组织批准的插件市场，而非家目录；
> - `allowManagedMcpServersOnly` → agent 的工具面是平台团队拥有的 allowlist；
> - `requiredMinimumVersion` 拒绝低于批准基线的版本，确保控制由组织实际评估过的构建执行。
>
> 原文提醒：这是**起点，不是照抄的推荐**——每个 deny 都以能力为代价，正确平衡取决于仓库的数据分级。

**How to measure（hooks 本身，p44）**

- Leading = 每个审批门的等待时间——每次 hook 决策带时间戳与 allow/block 结论写入 OpenTelemetry export，等待按门可见；
- Lagging = 事故追踪器中 hook 前后到达生产的违规门次数。

### CI/CD integration and deployment（p44-46）

- 在 CI/CD 流水线中非交互运行 Claude Code；沙箱化执行让长时 agent 安全运行；通过 MCP 集成暴露部署能力；**在 agent 真需要之前演练回滚路径**（p44）。
- 对照：传统流水线跑确定性脚本，凡需判断的都等人（triage flaky test、写 changelog、查构建为何坏）；部署与回滚是人在压力下照 runbook 操作。AI-native：Claude 在沙箱中带作用域 credential 非交互处理判断步骤；部署工具通过 MCP 暴露给 agent，写了改动并测试过的工作流也能发布和回滚，在组织按环境定义的门内（p44）。
- Prerequisites：PR review loop 与 hooks as approval gates 就位——**门必须先存在，自动化才能加速通过它们**。
- Infrastructure：装了 `claude-code-action` 的 CI 平台或任何能调 `claude -p` 的 runner；API 或 Bedrock / Foundry / Vertex 的模型访问（流量须留在组织云协议内时用后者）；部署目标的 MCP servers；agent job 的沙箱 profile，且**没有常驻生产 credential**（p44）。

**How to execute it（p45）**

1. 平台工程师从**只读的判断步骤**开始：用 `claude -p` 在 pipeline job 中 triage 失败构建、总结 flaky test、起草 changelog；
2. 在既有门后加写步骤：修 lint、更新生成的文档、通过 `@claude` 处理评审意见。agent 写的一切都以 PR 形式经过 branch protection，**agent 没有直接推 main 的路径**；
3. 执行沙箱化：agent job 在容器里跑，带网络策略与短时作用域 token，**默认不持生产 credential**；
4. **通过 MCP 暴露部署**：deploy / status / rollback 变成工具，按环境限定作用域——agent 的部署能力是 allowlist，不是带 credential 的 shell 脚本；
5. **按环境分级自治**：开发环境 agent 自由部署；生产环境 agent 准备发布、release manager 授权，hook 强制生产门；staging 居中；
6. **回滚应是流水线中演练最多的路径**——一条 agent 可运行的命令，定期在 staging 执行。Stage 6 的闭合循环 play 在控制带越界时会调用回滚，所以必须提前验证（p45）。

**Pipeline step 示例（p45）**

```yaml
- name: Triage failed build
  if: failure()
  run: >
    claude -p "Read the build log at out/build.log. Identify the most
    likely cause, say whether the failure looks flaky or real, and write a
    three-line summary for the PR thread." >> triage.md
```

- **Governance（p46）**：治理原则——**agent 可以行动到生产门，但不能越过**。branch protection 把 agent 写的一切变成 PR、无直达 main 路径；生产部署 hook 阻断发布直到具名 release manager 授权；每次非交互运行在 agent 自己的身份下执行，流水线日志区分 agent 与触发它的工程师；按环境权限层设定 agent 到门之前能做什么。
- **How to measure（p46）**：Leading = 无需呼 human 就被 triage 的流水线失败比例（CI/CD 日志）；Lagging = DORA 指标（CI 系统与部署工具已输出）。

> [!note] 原文金句（p46）
> The agent may act up to the production gate, and cannot pass it.

## 08 Stage 6 — Maintain（p47-52）

> [!abstract] 阶段目标（p47）
> **循环闭合**：触发器调用 Claude，调用路径中无人；它发现的东西以 `intent.md` 重新进入流水线。

### Maintenance and closing the loop（p48）

- 前面各阶段都需要人启动初始步骤；本阶段转为**自治运行 Claude 以闭合循环**（p48）。
- 例：持续运行的监控 agent 在 bug 工单被创建后生成 `intent.md`，然后流经需求、计划、构建、测试、评审各阶段（p48）。
- Stage 6 **headless 运行**，阶段之间有独立的**置信门（confidence gate）**——确定性检查或对抗性评审 agent——决定上阶段输出是继续还是升级给人（p48）。
- 对照：传统维护是反应式的——工单/事故等人行动并重启流程，凌晨 3 点的告警可能被漏、工单可能烂在 backlog、事后行动可能因下一个火情而根本没进代码库。AI-native：控制带越界、工单、频道消息或定时计划触发 Claude，**路径中无人**；Claude 诊断、仅通过有门路线行动、把发现写成 `intent.md` 走上述阶段；人做 triage 与评审，**不再需要启动工作**（p48）。

### Closing the loop（p49-51）

> [!note] 核心模式
> **检测保持确定性（detection stays deterministic）**——脚本用均值/标准差与规则检测越界；只在越界后调用 Claude，tier 决定它能做什么（p49 / p51）。

- Prerequisites：`intent.md`（给循环结构化输出以重启）；Claude 加速的 PR review；hooks 作为动作边界；CI/CD 的回滚路径（最高自治 tier 会调用它）（p49）。
- Infrastructure：检测脚本可查询的 metrics store（Prometheus、CI 系统 API 或同类）、仓库读权限、在 CI 中非交互运行 Claude Code 的方式，或接收 webhook 的 Agent SDK 服务（p49）。

**How to execute it（p49-50）**

1. 服务 owner 或平台工程师选一个**有稳定滚动基线的指标**——CI 测试失败率、部署后 5xx 率、PR 周期时间；
2. 写检测脚本：通常是滚动窗口的均值 + 标准差，配规则（Western Electric 或同类），让控制带既能抓尖峰也能抓缓慢漂移。脚本版本受控、单元测试；**检测完全确定性，不涉及模型**（p49）；
3. 响应 tier 写在版本控制配置中（`bands.yaml`）：**1σ 仅记录；2σ 调 Claude 只读诊断；3σ 允许行动，但只能开 PR 进评审门或触发预批准的 runbook**（p49）；
4. 触发层可以是 GitHub / GitLab 的定时任务、现有监控栈的 webhook、或网络内的 Cron Job。Claude **无状态**运行——CI runner 上的非交互步骤或沙箱容器中的 Agent SDK 服务。因为无状态、非交互，循环可以无人启动、无人结束（p50）；
5. agent 按 Stage 1 格式把诊断写成 `intent.md`：异常及其证据、期望结果、受影响系统、未决问题。之后发现像其它工件一样走流水线（p50）；
6. 服务 owner 或 on-call 工程师 triage 队列：产品相关发现路由给产品负责人；现在修 / 排期 / 驳回。**驳回用于调控制带、降噪**（p50）；
7. 修复上线后为该事故加一个 eval（continuous evals play），确保以后有防护（p50）。

**`bands.yaml` 示例（p50）**

```yaml
metric: ci_test_failure_rate
baseline: rolling_30d
rules: western_electric
tiers:
  1sigma: { action: log }
  2sigma: { action: diagnose, tools: "Read,Grep,Bash(gh run view *)" }
  3sigma: { action: propose, routes: [pull_request, runbook:rollback-deploy] }
```

- **Governance（p50）**：tier 边界由版本控制配置强制，权限与 managed settings 拒绝生产访问；调用、发现、triage 决策带时间戳记录；服务 owner triage 并批准发现；变更走正常 PR 评审门；agent 可触发的 runbook 事先批准。
- **How to measure（p51）**：Leading = 从控制带越界到 triage 队列中出现 `intent.md` 的时间，对比旧的「从事故到事后行动」时间（检测脚本日志记录越界时间戳与 tier）；Lagging = 发现变成已合并修复的比例（triage 队列 vs 实际 PR history）+ 同类事故复发（应随修复给 eval 套件加 case 而下降）。
- **三个例子（p51）**：① CI 测试失败率越 3σ → agent 隔离 flaky test 或开 revert PR，由评审门决定；② 部署后 5xx 率越 3σ 且窗口内有部署 → agent 触发既有回滚流水线；③ PR 周期时间触发漂移规则 → agent 给工程领导层写报告——说明 harness 对流程指标同样有效。

### Claude on call with Claude Tag（p52）

- 事故也可经工作沟通应用（Slack / Teams）进入——如晚上 10 点事故频道里的一条紧急修复消息，现在可立即处理（p52）。
- **Claude Tag**（Slack 公测）让 Claude 以**自己的身份**成为频道成员，每个新事故都有 first responder，响应本身成为循环与未来事故记忆的一部分（p52）。
- 对话与机构知识留在频道里，频道中任何人都能引导与行动响应；任何成员可实时测试假设、探索选项、调查，频道历史增加可审计性（p52）。
- 通过 MCP，Claude 验证指标回到基线并在 thread 中确认；把 post-mortem 写到版本控制的 lessons 文件，供未来调查读取（p52）。
- 不止事故：在工单上被 @（经 MCP）或在频道被问，Claude 同样 triage。小而边界清晰的修复以 PR 形式经过评审门；更大的写成 `intent.md` 送进 Stage 1——循环开始自我供给（p52）。

> [!info] 建议复习原书图表：第 52 页 - 图 4 A first responder in the incident channel
> 核心结论：频道即审计轨迹——请求、诊断、人工授权、修复都留在事故处理发生的地方。原文对话示例：22:04 报 checkout 5xx 上升并 @claude → 22:07 诊断新 cache key 丢了 tenant id 并请求回滚授权 → 22:08 人答 "Go" → 22:12 回滚完成、指标回带、post-mortem 写入 `lessons/2026-06-checkout-cache.md`。

## 09 Closing thoughts（p53）

- 模型与 harness 已更先进，使组织不仅能改造**代码生产方式**，还能改造**整个 SDLC**（p53）。
- 转型让人类判断保持在流程中心，并考虑大型企业的治理与监管要求（p53）。
- 本指南汇集 Applied AI 团队每天为客户执行的真实最佳实践，定位为实用、可操作的资源（p53）。
- 收束语：**The loop keeps running. Human judgement stays above it.**（p53）

## Resources and acknowledgments（p54）

> [!note] 索引结构说明
> 原文 p54 是**文档链接清单**（非书目索引），按平台团队落地控制的顺序排列。此处按主题照抄关键链接；不逐条展开。

| 主题 | 原文链接 |
|---|---|
| 组织级 Claude Code 设置（admin decision map，从这里开始） | `code.claude.com/docs/en/admin-setup` |
| Settings 参考与优先级（含所有 managed-only 键） | `code.claude.com/docs/en/settings` |
| Server-managed settings（admin console） | `code.claude.com/docs/en/server-managed-settings` |
| Permissions | `code.claude.com/docs/en/permissions` |
| Sandboxing（OS 级文件系统与网络隔离） | `code.claude.com/docs/en/sandboxing` |
| Hooks guide / reference | `code.claude.com/docs/en/hooks-guide` / `code.claude.com/docs/en/hooks` |
| Skills | `code.claude.com/docs/en/skills` |
| Plugins 与私有市场（全组织分发 skills / hooks） | `code.claude.com/docs/en/plugin-marketplaces` |
| Managed MCP（集中控制 agent 工具面） | `code.claude.com/docs/en/managed-mcp` |
| 企业部署（Bedrock / Vertex / Foundry） | `code.claude.com/docs/en/third-party-integrations` |
| 企业网络配置 | `code.claude.com/docs/en/network-config` |
| 监控（OpenTelemetry）/ analytics dashboard | `code.claude.com/docs/en/monitoring-usage` / `code.claude.com/docs/en/analytics` |
| Compliance API（活动流、chat 检索与删除） | `platform.claude.com/docs/en/manage-claude/compliance-api` |
| Security model | `code.claude.com/docs/en/security` |

- 致谢：Jim Blackhurst、Will Steuk、Jamal Arif 的贡献；本指南受他们此前工作启发并建基于其上（p54）。

## 相关笔记

- [[AI-Native SDLC]]
- [[SDLC]]
- [[Claude Code 工程化实战]]
- [[Claude Code]]
- [[AGENTS.md]]
- [[CLAUDE.md]]
- [[Skills]]
- [[SKILL.md]]
- [[Hooks]]
- [[权限系统]]
- [[沙箱]]
- [[MCP]]
- [[Evals]]
- [[OpenTelemetry]]
- [[变更管理]]
- [[The New SDLC with Vibe Coding]]
- [[Beyond Vibe Coding]]

## 全书复习检查清单

- [ ] 1. 为什么代码不再是瓶颈？瓶颈转移到哪三步？（p3-4）
- [ ] 2. 瓶颈转移的三个后果是什么？（p4）
- [ ] 3. AI-native SDLC 的定义是什么？与线性流程的区别？（p5）
- [ ] 4. 六个阶段在 Traditional 与 AI-native 下分别怎么做？（p6 对照表）
- [ ] 5. 工件链包含哪些文件？为什么说提交链是审计轨迹？（p7）
- [ ] 6. 每个 play 的五段式结构是什么？（p8）
- [ ] 7. 闭环触发链的四条边是什么？（p8）
- [ ] 8. 依赖图怎么读？「clay play」笔误怎么标注？（p9）
- [ ] 9. Stage 1 中 `intent.md` 从哪三种路径进入？谁必须审阅？（p11）
- [ ] 10. intent home 放哪里？不懂 git 的贡献者如何提交？（p12）
- [ ] 11. `intent.md` 模板含哪五个部分？（p13）
- [ ] 12. Stage 1 的 leading / lagging indicator 分别是什么？（p13）
- [ ] 13. Stage 2 为什么产品负责人「审但不写」？（p15）
- [ ] 14. 设计提示词如何要求标记关注点与策略冲突？（p16）
- [ ] 15. 为什么接受 spec 的决定必须由人做出？（p16）
- [ ] 16. Stage 2 的治理证据是什么？如何度量需求返工？（p17）
- [ ] 17. plan mode 与传统「计划只在脑子里」的差别是什么？（p19）
- [ ] 18. 质询计划的三个问题是什么？如何定义计划可接受？（p19-20）
- [ ] 19. 实现偏离计划时应该怎么做？（p20）
- [ ] 20. auto mode 在什么条件下成为常规默认值？（p21）
- [ ] 21. 遗留系统的三种 source of truth 配置分别是什么？（p22）
- [ ] 22. `/init` 后为什么要精简 `CLAUDE.md`？「犯两次就写进去」规则是什么？（p23）
- [ ] 23. skill 与 `CLAUDE.md` 的边界经验法则是什么？（p25）
- [ ] 24. skill 为什么是建议性控制？必须成立的策略需要什么兜底？（p26）
- [ ] 25. build-phase hooks 能做什么？为什么要快且限定文件？（p27）
- [ ] 26. parallel session 与 subagent 的区别是什么？（p27-28）
- [ ] 27. 为什么从 2–3 个会话起步？worktree 的作用是什么？（p28）
- [ ] 28. 反馈循环与 verifier subagent 的区别是什么？（p31）
- [ ] 29. bug 修复为什么要先写失败测试并提交？（p32）
- [ ] 30. 为什么必须保护反馈循环本身？（p32）
- [ ] 31. 持续 evals 为什么要在配置变更时跑？收集多少个真实任务？（p34）
- [ ] 32. 生产事故如何变成永久 eval？（p35）
- [ ] 33. `REVIEW.md` 的三类 pass 与 Nit 上限是什么？（p39）
- [ ] 34. 为什么写代码的 agent 无法批准自己的代码？（p39）
- [ ] 35. `production-gate.sh` 中 exit 2 的含义是什么？（p41）
- [ ] 36. managed settings 中 `allowManagedHooksOnly` / `allowManagedMcpServersOnly` / `requiredMinimumVersion` 各买到什么控制？（p42-43）
- [ ] 37. CI/CD 中为什么要先从只读判断步骤开始？（p45）
- [ ] 38. 为什么部署能力要通过 MCP 暴露而非 shell 脚本？（p45）
- [ ] 39. 「agent 可行动到生产门但不能越过」由哪三个控制实现？（p46）
- [ ] 40. `bands.yaml` 的 1σ / 2σ / 3σ 分别做什么？检测为何必须确定性？（p49-51）
- [ ] 41. Claude Tag 如何让事故频道成为审计轨迹？（p52）
- [ ] 42. 全文收束语是什么？人类判断处于什么位置？（p53）
