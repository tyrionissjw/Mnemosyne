---
title: "Spec-Driven Development（spec-kit / spec-driven.md）"
source: "spec-kit_spec-driven.md at main · github_spec-kit · GitHub.pdf"
author: "github/spec-kit（YNan-varamor, yann lei）"
tags:
  - AI
  - 软件工程
  - Spec-Driven Development
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 25816
---

# Spec-Driven Development（spec-kit / spec-driven.md）

> [!abstract] 全文主线
> 本文主张一次**权力倒置（Power Inversion）**：过去「代码即真理、规格服务于代码」，SDD 下**代码服务于规格**——PRD 不再是实现的指南，而是**生成实现的源头**；技术计划不再是参考文档，而是**能产出代码的精确定义**。因为规格与其派生的实现计划都是可执行的，意图与实现之间的鸿沟被**消除**（而不是被缩小），只留下「变换（transformation）」。
> 维持软件 = 演进规格；调试 = 修正在生成错误代码的规格与实现计划；重构 = 为了清晰而重组。
> 落地抓手有三：`/speckit.specify` → `/speckit.plan` → `/speckit.tasks` 三条命令 + 模板约束 LLM 行为 + 九条不可变**宪法**（`memory/constitution.md`）。

> [!tip] 复习定位
> 这是一篇**方法论宣言 + 工具说明**合一的文档（GitHub README 抓取件，PDF 仅 1 页，无页码）。复习时抓住两条线：① 概念线（为什么规格必须是可执行的一等产物）；② 工程线（三条命令做什么、模板如何约束 LLM、九条宪法如何强制架构纪律）。

---

## 0. 文档元信息与阅读前提

| 项 | 值 |
|---|---|
| 仓库 | `github / spec-kit`（Public） |
| 文件 | `spec-kit / spec-driven.md` |
| Star / Fork | 133k / 11.9k |
| Issues / Pull requests | 144 / 192 |
| 最近提交 | `3cfc81f · 3 months ago`：`docs: clarify project-defined constitution articles (#2994)`（作者 YNan-varamor、yann lei） |
| 语料形态 | PDF 单页抓取，正文段落顺序被打散，本文按 README 目录重建层级 |

> [!warning] 语料形态带来的限制（如实标注）
> 1. 抓取件把**正文段落**与**目录/代码块**拆到两处，代码块（`/speckit.specify` 示例、各 checklist）散落在文末；本文按其归属重新嵌回对应小节。
> 2. PDF 无页码，故标题不带页码，仅保留原文编号。
> 3. 原文未给出 Article IV/V/VI 的**具体内容**（明确说明由项目自行定义），本文不代填。

---

## 1. Specification-Driven Development（SDD）——问题的提出

几十年来 **code has been king**：PRD 用来指导开发、设计文档用来告知实现、架构图用来可视化结构，但三者都**从属于代码**。

| 维度 | 传统开发 | SDD |
|---|---|---|
| 真理源 | 代码（code was truth） | 规格（spec is the source） |
| 规格角色 | 脚手架，编码开始后即被丢弃 | 主要产物（primary artifact） |
| 实现与资产的关系 | 资产（代码）与实现**是同一个东西**，难以并行再做一份实现 | 规格与实现分离，可从规格重新生成多种实现 |
| 鸿沟 | 规格与实现之间存在长期鸿沟 | 鸿沟被**消除**：可执行 ⇒ 只存在「变换」 |
| 演进方式 | 改代码，规格很少跟上 | 改规格，实现计划与代码持续再生成 |

> [!note] 为什么过去那些尝试都失败
> 更好的文档、更细的需求、更严的流程——这些方法**接受了鸿沟不可避免**的前提，只能**收窄**它，永远无法消除。SDD 的做法是让规格与其具体实现计划**可执行**，从源头取消鸿沟。

> [!warning] 反直觉点：AI 是必要条件但不充分
> 转变之所以「现在」可能，是因为 [[LLM]] 能理解并实现复杂规格、能产出详细实现计划；但**裸的 AI 生成没有结构只会产生混乱（chaos）**。SDD 提供的正是那份结构：足够精确、完整、无歧义，**足以生成可工作系统**。

---

## 2. The Power Inversion（权力倒置）

核心命题的一句话表达：

- 规格**不**服务于代码；**代码服务于规格**。
- PRD **不是**实现的指南，而是**生成实现的源头**。
- 技术计划**不是**告知编码的文档，而是**产出代码的精确定义**。
- 通用语（lingua franca）上移一层：开发团队的意图用**自然语言**（intent-driven development）、设计资产、核心原则与指南表达；代码是**最后一公里（last-mile）**。

> [!note] 开发节奏被重写为 `0 -> 1, (1', ..), 2, 3, N`
> 因为规格与实现解耦，加新特性或**另起一份并行实现**不再是重写，而是「回到规格 + 新建实现计划」。团队因此可以把精力放在**创造力、实验、批判性思考**上。

---

## 3. The SDD Workflow in Practice（工作流）

```mermaid
flowchart LR
    A[模糊想法] --> B[与 AI 迭代对话]
    B --> C[完整 PRD：澄清问题/边界情况/验收标准]
    C --> D[AI 生成实现计划：需求 → 技术决策]
    D --> E[一致性校验：歧义/矛盾/缺口]
    E --> F[代码生成：领域概念→数据模型，用户故事→API，验收场景→测试]
    F --> G[生产指标/事故/性能瓶颈/安全漏洞]
    G --> C
```

| 阶段 | 传统耗时 | SDD 下发生什么 |
|---|---|---|
| 想法 → PRD | 数天的会议与文档 | 数小时的**聚焦规格工作**；AI 主动追问澄清、识别边界情况、定义精确验收标准 |
| 需求/设计 | 离散阶段 | 变为**持续活动**（continuous activities），支持团队流程：评审、版本化、分支、合并 |
| 研究 | 人工查资料 | research agents 全程收集上下文：库兼容性、性能基准、安全影响；组织约束（数据库标准、认证要求、部署策略）**自动融入** |
| 计划 | 手写技术文档 | 从 PRD 生成，**每个技术选择都有 documented rationale，每个架构决策都回溯到具体需求** |
| 测试 | 代码之后补写 | 验收场景**就是规格的一部分**，同时生成实现与测试 |

> [!note] 关键考点：一致性校验不是一次性闸门
> AI 对规格做**歧义 / 矛盾 / 缺口**分析，是 **ongoing refinement** 而非 one-time gate。

> [!note] PM 与架构师的联动
> PM 改验收标准 ⇒ 实现计划**自动标出受影响的技术决策**；架构师发现更好的模式 ⇒ PRD 反向更新以反映新可能。这是双向的。

> [!warning] 「稳定」≠「完整」
> 代码生成在规格与实现计划**足够稳定**时即可开始，**不必完整**；早期生成可以是探索性的——检验规格在实践中是否说得通。

---

## 4. Why SDD Matters Now（三条趋势）

| # | 趋势 | 论据 | 对 SDD 的含义 |
|---|---|---|---|
| 1 | **AI 能力跨过阈值** | 自然语言规格已能可靠生成可工作代码 | 不是替代开发者，而是**自动化「规格 → 实现」的机械翻译**来放大效能；可轻松「推倒重来」，支持加、减与批判性思考 |
| 2 | **复杂度指数增长** | 现代系统集成数十个服务、框架、依赖 | 人工维护「与原始意图对齐」越来越难；SDD 用**规格驱动的生成**提供系统性对齐；框架可能演化为 **AI-first**（而非 human-first）支持，或围绕可复用组件架构 |
| 3 | **变化速度加快** | pivoting 不再是例外而是常态 | 传统开发把变化当**干扰**：要么慢而谨慎（牺牲速度），要么快而鲁莽（积累技术债）。SDD 把变更变成**系统性再生成** |

> [!note] 变更传播的具体链路（背下来）
> 改 PRD 中的核心需求 ⇒ 受影响的实现计划自动更新；改一条 user story ⇒ 对应 API endpoint 重新生成。

> [!info] 原文给出的 what-if 示例（务必记住其形态）
> 「如果为了多卖 T 恤，需要重新实现或改造应用，我们会怎么实现并做实验？」——SDD 支持这类 **what-if / simulation 实验**，因为换实现不等于重写。

---

## 5. Core Principles（七条核心原则）

| 原则 | 含义 | 落地表现 |
|---|---|---|
| **Specifications as the Lingua Franca** | 规格是主要产物，代码只是其在某语言/框架下的**表达** | 维护软件 = 演进规格 |
| **Executable Specifications** | 规格必须**精确、完整、无歧义到能生成可工作系统** | 消除意图与实现之间的鸿沟 |
| **Continuous Refinement** | 一致性校验**持续进行**，不是一次性闸门 | AI 持续分析歧义/矛盾/缺口 |
| **Research-Driven Context** | research agents 全程收集技术选项、性能影响、组织约束 | 上下文进入规格而非留在大脑里 |
| **Bidirectional Feedback** | 生产现实反哺规格 | 指标、事故、运维经验成为规格精化输入 |
| **Branching for Exploration** | 同一规格生成**多份实现** | 分别优化性能 / 可维护性 / UX / 成本 |
| （隐含）**Source of Truth 唯一** | 规格是真理源，代码是**服务于**规格的生成产物 | 与第 2 节 Power Inversion 一致 |

> [!warning] 易错：性能瓶颈与安全漏洞的处理位置
> 它们**不是**打个 hotfix 就完了：性能瓶颈 ⇒ 变成新的**非功能需求**；安全漏洞 ⇒ 变成约束，影响**未来所有生成**。

---

## 6. Implementation Approaches（今天的落地方式）

当前实践 SDD 需要**自行拼装现有工具 + 全程保持纪律**：

1. **AI assistants** —— 迭代式规格开发
2. **Research agents** —— 收集技术上下文
3. **Code generation tools** —— 规格 → 实现的翻译
4. **Version control systems** —— 改造为 specification-first 工作流
5. **Consistency checking** —— 用 AI 分析规格文档

> [!note] 一句话总结本节
> 关键不在工具，而在**把规格当真理源、把代码当服务于规格的生成输出**——这个方向不能反过来。

---

## 7. Streamlining SDD with Commands（三条命令）

> [!abstract] 本节主线
> SDD 方法论由三条命令把 `specification → planning → tasking` 串起来：`/speckit.specify`、`/speckit.plan`、`/speckit.tasks`。

### 7.1 The `/speckit.specify` Command

把一句简单的 feature 描述（user-prompt）变成完整结构化规格，并自动管理仓库：

1. **Automatic Feature Numbering**：扫描已有 specs，决定下一个 feature 编号（如 `001, 002, 003, …, 1000`，**超过 3 位自动扩展**）
2. **Branch Creation**：从描述生成语义化分支名并**自动创建**
3. **Template-Based Generation**：复制并按你的需求定制 feature specification 模板
4. **Directory Structure**：建立 `specs/[branch-name]/` 目录结构，承载所有相关文档

### 7.2 The `/speckit.plan` Command

feature 规格存在后，生成全面实现计划：

1. **Specification Analysis**：读取并理解 feature 需求、user stories、验收标准
2. **Constitutional Compliance**：确保与项目 constitution 及架构原则对齐
3. **Technical Translation**：把业务需求转成技术架构与实现细节
4. **Detailed Documentation**：生成 data models、API contracts、test scenarios 等支撑文档
5. **Quickstart Validation**：产出 quickstart 指南，捕捉关键验证场景

### 7.3 The `/speckit.tasks` Command

计划生成后，分析计划及相关设计文档，产出**可执行任务清单**：

| 步骤 | 内容 |
|---|---|
| 1. Inputs | 读 `plan.md`（必需），以及若存在的 `data-model.md`、`contracts/`、`research.md` |
| 2. Task Derivation | 把 contracts、entities、scenarios 转成具体任务 |
| 3. Parallelization | 标记独立任务 `[P]`，并给出安全的并行分组 |
| 4. Output | 在 feature 目录写 `tasks.md`，供 Task agent 执行 |

### 7.4 Example: Building a Chat Feature

> [!info] 建议复习原文对照表：Traditional Approach vs SDD with Commands Approach
> 核心结论：传统方式**约 12 小时纯文档工作**，SDD 方式**15 分钟**拿到同等产出；差别不在「写得更快」，而在**模板强制的完备性**。

**传统方式（~12 小时）**

| # | 步骤 | 耗时 |
|---|---|---|
| 1 | 写 PRD 文档 | 2-3 小时 |
| 2 | 创建设计文档 | 2-3 小时 |
| 3 | 手工搭项目结构 | 30 分钟 |
| 4 | 写技术规格 | 3-4 小时 |
| 5 | 创建测试计划 | 2 小时 |
| — | **总计** | **~12 小时文档工作** |

**SDD 方式（15 分钟）**

```bash
# Step 1: Create the feature specification (5 minutes)
/speckit.specify Real-time chat system with message history and user presence
# This automatically:
# - Creates branch "003-chat-system"
# - Generates specs/003-chat-system/spec.md
# - Populates it with structured requirements

# Step 2: Generate implementation plan (5 minutes)
/speckit.plan WebSocket for real-time messaging, PostgreSQL for history, Redis for presence

# Step 3: Generate executable tasks (5 minutes)
/speckit.tasks
# This automatically creates:
# - specs/003-chat-system/plan.md
# - specs/003-chat-system/research.md (WebSocket library comparisons)
# - specs/003-chat-system/data-model.md (Message and User schemas)
# - specs/003-chat-system/contracts/ (WebSocket events, REST endpoints)
# - specs/003-chat-system/quickstart.md (Key validation scenarios)
# - specs/003-chat-system/tasks.md (Task list derived from the plan)
```

15 分钟拿到的产出（原文列举，逐条对得上）：

1. 完整的 feature specification（含 user stories 与验收标准）
2. 详细实现计划（含技术选择及其 rationale）
3. 可用于代码生成的 API contracts 与 data models
4. 覆盖自动化与手工测试的测试场景
5. 全部文档在 feature branch 中**正确版本化**

> [!note] 命令的四个隐性收益
> 1. **No Forgotten Details**：模板保证从非功能需求到错误处理都被考虑
> 2. **Traceable Decisions**：每个技术选择都能回溯到具体需求
> 3. **Living Documentation**：规格与代码同步，因为代码由它生成
> 4. **Rapid Iteration**：改需求后**几分钟**重新生成计划，而非几天

---

## 8. The Power of Structured Automation

命令把规格视为 **executable artifacts** 而非静态文档，于是规格工作从「必要的恶」变成**开发的驱动力**。

> [!warning] 别把本节理解成「省时间」
> 真正的力量不在自动化本身，而在**模板如何引导 LLM 行为**——模板是「精密的 prompt」，以有生产力的方式**约束** LLM 输出。

---

## 9. Template-Driven Quality: How Structure Constrains LLMs for Better Outcomes

> [!abstract] 本节是全文最硬的部分
> 模板把 LLM 从「有创造力的写手」改造成「有纪律的规格工程师」。七条约束如下，**一条都不能少**。

### 9.1 1. Preventing Premature Implementation Details

feature specification 模板显式规定：

```markdown
- ✅ Focus on WHAT users need and WHY
- ❌ Avoid HOW to implement (no tech stack, APIs, code structure)
```

> [!note] 为什么这条最重要
> 它强制 LLM 维持**正确的抽象层级**。LLM 天然会跳到「用 React + Redux 实现」，模板把它按回「用户需要数据的实时更新」。**规格因此能在实现技术更替时保持稳定**。

### 9.2 2. Forcing Explicit Uncertainty Markers

两个模板都强制使用 `[NEEDS CLARIFICATION]` 标记：

```markdown
When creating this spec from a user prompt:
1. **Mark all ambiguities**: Use [NEEDS CLARIFICATION: specific question]
2. **Don't guess**: If the prompt doesn't specify something, mark it
```

示例形态：`[NEEDS CLARIFICATION: auth method not specified - email/password, SSO, OAuth?]`

> [!warning] 它防的是哪种 LLM 通病
> 防止 LLM 做出**看似合理但可能错误的假设**（例如默认 login 系统用 email/password）。必须标记为待澄清，而不是猜。

### 9.3 3. Structured Thinking Through Checklists

模板内置清单，充当规格的「单元测试」：

```markdown
### Requirement Completeness
- [ ] No [NEEDS CLARIFICATION] markers remain
- [ ] Requirements are testable and unambiguous
- [ ] Success criteria are measurable
```

> [!note] 机制
> 清单迫使 LLM **系统性自审**，堵住本来会漏掉的缺口——等于给 LLM 一套 QA 框架。

### 9.4 4. Constitutional Compliance Through Gates

实现计划模板用 **phase gates** 强制架构原则：

```markdown
### Phase -1: Pre-Implementation Gates
#### Simplicity Gate (Article VII)
- [ ] Using ≤3 projects?
- [ ] No future-proofing?
#### Anti-Abstraction Gate (Article VIII)
- [ ] Using framework directly?
- [ ] Single model representation?
```

> [!note] 闸门失败怎么办
> LLM 不能悄悄绕过：必须在 **"Complexity Tracking"** 段记录理由，为架构决策**建立问责**。闸门的作用是**防止过度工程**。

### 9.5 5. Hierarchical Detail Management

```markdown
**IMPORTANT**: This implementation plan should remain high-level and readable.
Any code samples, detailed algorithms, or extensive technical specifications
must be placed in the appropriate `implementation-details/` file
```

> [!warning] 解决的问题
> 防止规格退化成不可读的**代码倾倒（code dumps）**。主文档保持可导航，复杂度外提到独立文件。

### 9.6 6. Test-First Thinking

实现模板强制 test-first 的**文件创建顺序**：

```markdown
### File Creation Order
1. Create `contracts/` with API specifications
2. Create test files in order: contract → integration → e2e → unit
3. Create source files to make tests pass
```

> [!note] 顺序约束的意义
> 迫使 LLM 在实现之前先想**可测试性与契约**，产出更稳健、更可验证的规格。注意顺序：`contract → integration → e2e → unit`，**unit 排在最后**。

### 9.7 7. Preventing Speculative Features

```markdown
- [ ] No speculative or "might need" features
- [ ] All phases have clear prerequisites and deliverables
```

> [!warning] 每个 feature 都必须能回溯到**有明确验收标准的具体 user story**，否则就是投机性功能，一律劝退。

### 9.8 七条约束的复合效果（Compound Effect）

| 目标属性 | 由哪条约束保证 |
|---|---|
| **Complete** | Checklists（9.3） |
| **Unambiguous** | Forced clarification markers（9.2） |
| **Testable** | Test-first thinking（9.6） |
| **Maintainable** | 正确抽象层级（9.1）+ 信息层级（9.5） |
| **Implementable** | 清晰阶段与具体交付物（9.4、9.7） |

---

## 10. The Constitutional Foundation: Enforcing Architectural Discipline

> [!abstract] 宪法 = 系统的架构 DNA
> SDD 的核心是 **constitution（宪法）**：一组**不可变原则**，管辖规格如何变成代码，存放于 `memory/constitution.md`。它保证每次生成的实现都维持一致性、简单性与质量。

### 10.1 The Nine Articles of Development

| 条款 | 名称 | 硬性要求 |
|---|---|---|
| **Article I** | Library-First Principle | 每个 feature **必须**先作为**独立库**存在，无例外 |
| **Article II** | CLI Interface Mandate | 每个库**必须**通过 **CLI** 暴露功能 |
| **Article III** | Test-First Imperative | **NON-NEGOTIABLE**：严格 [[TDD]]，测试未失败前不得写实现 |
| **Article IV / V / VI** | Project-Defined Governance | 由各项目自己的 constitution 定义（见下） |
| **Article VII** | Simplicity | 与 VIII 结对，对抗过度工程（Phase -1 的 Simplicity Gate 强制执行） |
| **Article VIII** | Anti-Abstraction | 与 VII 结对，为每一层复杂度提供理由 |
| **Article IX** | Integration-First Testing | 优先真实环境测试，而非隔离的单元测试 |

#### 10.1.1 Article I: Library-First Principle

```markdown
Every feature in Specify MUST begin its existence as a standalone library.
No feature shall be implemented directly within application code without
first being abstracted into a reusable library component.
```

> [!note] 目的
> 从一开始就强制 **模块化设计**：LLM 生成实现计划时，必须把 feature 组织成**边界清晰、依赖最小**的库，而不是单体应用。

#### 10.1.2 Article II: CLI Interface Mandate

All CLI interfaces MUST：

- Accept text as input（via stdin, arguments, or files）
- Produce text as output（via stdout）
- Support **JSON** format for structured data exchange

> [!note] 目的
> 强制**可观测性与可测试性**：功能不能藏在不透明的类里，一切都可通过**文本接口**访问与验证。

#### 10.1.3 Article III: Test-First Imperative

**NON-NEGOTIABLE**，所有实现必须严格 TDD。在以下三步完成前，**不得写任何实现代码**：

1. Unit tests are written
2. Tests are validated and approved by the user
3. Tests are confirmed to **FAIL**（Red phase）

> [!warning] 与常规 AI 写代码流程完全相反
> 不是「先生成代码再祈祷它能跑」，而是**先生成定义行为的全面测试 → 获批 → 确认其失败（红）→ 才生成实现**。

#### 10.1.4 Articles IV, V & VI: Project-Defined Governance

> [!warning] 原文缺失处（如实标注，不代填）
> 这三条**由每个项目自己的 constitution 定义**，Spec Kit **不**规定其内容。constitution 模板只提供**占位槽（placeholder slots）**与示例关注点：**integration testing、observability、versioning、breaking changes**；团队用符合自身系统与组织的原则**替换**这些占位。
> 因此本文无法给出 IV/V/VI 的具体条文——**原文没有**。
> 值得注意：本次抓取对应的提交 `3cfc81f`（PR #2994）标题正是 `docs: clarify project-defined constitution articles`，即**专门澄清了这一点**。

> [!note] 这样设计的好处
> 九条结构保持稳定，同时每个项目可编码自己的**不可谈判标准**。例如：某项目的 Article IV 管安全与访问边界，另一项目的 Article IV 则定义集成测试要求。`/speckit.analyze` 命令会评估**项目里那份具体的 constitution**，因此这些自定义条款**同样参与合规检查**，与内置示例地位相同。

#### 10.1.5 Articles VII & VIII: Simplicity and Anti-Abstraction

这两条**成对**工作，对抗过度工程：当 LLM 天然倾向创造精巧抽象时，它们强制其为**每一层复杂度给出理由**。实现计划模板的 **"Phase -1 Gates"** 直接执行这两条原则。

##### 10.1.5.1 Section 7.3: Minimal Project Structure

- Maximum **3 projects** for initial implementation
- Additional projects require **documented justification**

##### 10.1.5.2 Section 8.1: Framework Trust

- Use framework features **directly** rather than wrapping them

> [!warning] 反模式
> 把框架 API 再包一层「以防将来换框架」= 未来证明（future-proofing），被 Simplicity Gate 与 Anti-Abstraction Gate 同时拦下。

#### 10.1.6 Article IX: Integration-First Testing

Tests MUST use **realistic environments**：

- Prefer **real databases** over mocks
- Use **actual service instances** over stubs
- **Contract tests mandatory before implementation**（**契约测试** 先于实现）

> [!note] 目的
> 优先真实世界测试而非隔离单元测试，确保生成的代码**在实践里能跑**，而不只是理论上能跑。

### 10.2 Constitutional Enforcement Through Templates

实现计划模板用**具体检查点（checkpoints）**把条文操作化：

```markdown
### Phase -1: Pre-Implementation Gates
#### Simplicity Gate (Article VII)
- [ ] Using ≤3 projects?
- [ ] No future-proofing?
#### Anti-Abstraction Gate (Article VIII)
- [ ] Using framework directly?
- [ ] Single model representation?
#### Integration-First Gate (Article IX)
- [ ] Contracts defined?
- [ ] Contract tests written?
```

> [!note] 机制类比
> 这些闸门是架构原则的**编译期检查**：LLM 要么通过闸门，要么在 "Complexity Tracking" 段记录**合理论证的例外**，否则无法继续。

### 10.3 The Power of Immutable Principles

宪法之力来自其**不可变性**：实现细节可以演进，核心原则不变。带来四点：

1. **Consistency Across Time**：今天生成的代码与明年生成的遵循同样原则
2. **Consistency Across LLMs**：不同 AI 模型产出**架构上兼容**的代码
3. **Architectural Integrity**：每个 feature 强化而非削弱系统设计
4. **Quality Guarantees**：test-first、library-first、simplicity 共同保证可维护性

### 10.4 Constitutional Evolution

原则不可变，但**其应用方式可以演进**：宪法以**带日期的修正案（dated amendments）**展示自身演化，说明原则如何基于真实世界经验被精炼。

#### 10.4.1 Section 4.2: Amendment Process

修改宪法需要：

- **Explicit documentation of the rationale for change**（明确记录变更理由）
- **Review and approval by project maintainers**（维护者评审与批准）
- **Backwards compatibility assessment**（向后兼容性评估）

> [!warning] 宪法是「规则书」也是「哲学」
> 四条价值排序（背下来）：
> **Observability Over Opacity**（一切可通过 CLI 检视）
> **Simplicity Over Cleverness**（从简单开始，仅在被证明必要时加复杂度）
> **Integration Over Isolation**（在真实环境测试，而非人造环境）
> **Modularity Over Monoliths**（每个 feature 都是边界清晰的库）

---

## 11. Beyond Rules: A Development Philosophy

> [!abstract] 收束
> SDD 不是要取代开发者或自动化创造力，而是**通过自动化机械翻译来放大人的能力**；它创造一个紧密反馈环，让规格、研究与代码**共同演进**，每一轮迭代都带来更深的理解与意图—实现之间更好的对齐。

把原则嵌入规格与计划流程后，生成的代码不只是「能跑」，而是**可维护、可测试、架构健全**。宪法把 AI 从「代码生成器」变成「架构伙伴」——**尊重并强化**系统设计原则的伙伴。

---

## 12. The Transformation

软件开发需要更好的工具来维持**意图与实现的对齐**；SDD 给出的方法论是：**可执行的规格直接生成代码**，而不是仅仅指导代码。

> [!question] 一句话自测
> 能不能不看笔记说出：SDD 与传统开发的**权力方向**哪里反了？三条命令各自产出哪些文件？九条宪法中哪三条是项目自定义的？

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. SDD 的权力倒置具体反在哪三处（PRD / 技术计划 / 通用语）？
> 2. 为什么「更好的文档、更细的需求、更严的流程」都失败？
> 3. 「消除鸿沟」的前提是什么？（规格与实现计划可执行）
> 4. 调试、重构、维护在 SDD 下分别被重新定义成什么？
> 5. 工作流图中，生产指标/事故/安全漏洞回流到哪里？
> 6. 三条使 SDD 成为必需的趋势各是什么？第 2 条提到的框架演化方向是什么（AI-first）？
> 7. 七条核心原则中，哪一条规定了一致性校验**不是**一次性闸门？
> 8. `/speckit.specify` 的四步是什么？feature 编号超过 3 位怎么办？
> 9. `/speckit.plan` 的五步是什么？哪一步做 constitutional compliance？
> 10. `/speckit.tasks` 的输入文件有哪些（哪些可选）？`[P]` 标记代表什么？
> 11. Chat 示例：传统方式 5 个步骤及各自耗时？总计多少？SDD 三步各自几分钟？
> 12. `specs/003-chat-system/` 下会生成哪 6 类文件？
> 13. 模板约束 LLM 的 7 条分别对应哪个产物属性（Complete/Unambiguous/Testable/…）？
> 14. 测试文件的创建顺序是什么？为什么 unit 在最后？
> 15. `[NEEDS CLARIFICATION]` 标记的防的是什么 LLM 通病？请写出一个完整示例。
> 16. 九条宪法中，哪三条由项目自定义？模板给的 4 个示例关注点是什么？
> 17. Article II 对 CLI 的三条硬性要求是什么？
> 18. Article III 的 Red 阶段之前必须先完成哪三件事？
> 19. Section 7.3 与 Section 8.1 的具体数值/要求是什么？
> 20. Article IX 的三条要求是什么？为什么它反对 mocks/stubs？
> 21. Phase -1 三个 Gate 各自的检查项是什么？失败后必须做什么？
> 22. 宪法不可变性带来哪四个一致性/保证？
> 23. Section 4.2 修宪流程的三项要求是什么？
> 24. 四条价值排序（Observability/Simplicity/Integration/Modularity over …）分别是什么？

## 相关笔记

- **Spec-Driven Development**
- **PRD**
- **测试驱动开发**
- **契约测试**
- **集成测试**
- **模块化设计**
- **CLI**
- [[LLM]]
- [[Agent|AI Agent]]
- **WebSocket**
- **PostgreSQL**
- [[Redis]]
- **版本控制**
