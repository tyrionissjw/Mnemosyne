---
title: "Spec-Driven AI Engineering: Build Reliable Software from Requirements to Code with AI Agents, Tests, and Production Workflows"
source: 'Spec-Driven AI Engineering Build Reliable Software from Requirements to Code with AI Agents, Tests, and Production Workflows (Gem Iroko) (z-library.sk, 1lib.sk, z-lib.sk).epub'
author: "Gem Iroko"
tags:
  - AI
  - AI Agent
  - Spec驱动开发
  - 软件工程
  - 复习笔记
date: 2026-10-14
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 754259
source_format: epub
---

# Spec-Driven AI Engineering：从需求到代码构建可靠软件

> [!abstract] 全书主线
> 本书把“让 AI 写代码”重构为一条可审查、可验证、可回滚的工程流水线：**工程意图 → 需求 → PRD → 技术规格 → 架构决策 → 原子任务 → 测试规格 → Agent 实现 → 人工评审 → 部署 → 监控与规格漂移治理**。核心不是追求提示词灵感，而是把 [[Spec驱动开发]] 作为单一事实源，用 [[需求可追踪性]] 把每项需求连接到设计、任务、测试、代码与发布证据。
> AI 在这条链上是受约束的执行者，而不是需求、架构或质量责任的最终所有者。[[Agent|AI Agent]] 必须在最小必要 [[上下文工程]]、明确 [[工具调用]] 权限、禁止改动范围、完成定义和测试门禁内工作；人通过 [[人在回路]] 在需求批准、架构决策、合并和发布处设置不可自动越过的质量关卡。
> 可靠性的关键闭环是：**先定义可观察行为，再生成实现；用测试证明 Spec，而不是用覆盖率装饰实现；生产反馈必须回写 Spec，避免 [[规格漂移]]。**

> [!note] EPUB 定位说明
> 源文件是 EPUB，没有 PDF 页码。本笔记只保留原文标题与编号，**不伪造页码**。语料以 `<<<H1|...>>>`、`<<<H2|...>>>`、`<<<H3|...>>>` 标记层级；若章节正文仅有图片或提取文本缺失，将明确标注“原文该节为图片/图表，语料无文本”。

## 完整章节概览

> [!tip] 复习路线
> 先掌握 Part I–II 的 Spec 工件链，再复习 Part III 的 Agent 控制与 [[任务分解]]，随后用 Part IV–V 的 [[契约测试]]、[[回归测试]]、[[代码评审]]、[[CI/CD]] 和 [[可观测性]] 建立质量门禁；最后用 Part VI 项目和 Part VII 团队制度完成迁移练习。

### 前置材料

- Dedication / Acknowledgments
- Preface
- How to Use This Book
- Who This Book Is For
- What You Will Build Throughout This Book
- Recommended Tools and Development Environment
- Suggested Project Workspace

### Part I Foundations of Spec-Driven AI Engineering

1. **Why Spec-Driven AI Engineering Matters**：从随机 AI 编码、vibe coding 的失效机制，建立完整规格驱动工作流。
2. **From Ideas to Engineering Intent**：把粗糙想法拆成问题、用户、目标、约束与工程意图文档。
3. **The Spec-Driven AI Engineering Lifecycle**：连接需求、产品规格、技术设计、任务、测试、实现、评审、部署和维护。
4. **Setting Up the Spec-Driven AI Engineering Workspace**：组织仓库、`/docs`、`/tasks`、`/tests`、Agent 指令与 Git 追踪。

### Part II Requirements, Specifications, and System Design

5. **Writing Clear Software Requirements**：功能/非功能需求、角色权限、业务规则、约束与验收标准。
6. **Building a Product Requirements Document**：目标、指标、画像、用例、范围、user story、用户流与优先级。
7. **Creating Technical Specifications**：系统、前后端、数据库、API、安全、性能与错误处理规格。
8. **Designing Software Architecture with AI Support**：架构风格、组件边界、权衡分析与 [[ADR]]。
9. **Data Models, APIs, and Integration Specs**：实体、Schema、端点、请求/响应契约、校验、集成与版本兼容。
10. **Requirements Traceability from Spec to Code**：用 [[需求追踪矩阵]] 连接需求、决策、任务、测试和代码。

### Part III AI Agents, Prompts, and Controlled Spec-to-Code Workflows

11. **Working with AI Coding Agents**：能力边界、上下文读取、指令、变更许可、护栏与 Agent instruction file。
12. **Context Engineering for AI Development**：项目背景、规格、目录、编码规范、上下文压缩与更新。
13. **Prompting from Specifications**：从需求、PRD、技术规格、API 契约和测试规格构造受控提示。
14. **Turning Specifications into Engineering Tasks**：小而可测的工作单元、依赖、优先级、完成定义与防范围蔓延。
15. **GitHub and Version Control for AI Agent Workflows**：提交、分支、Issue、PR、Agent 变更评审和 Spec 同步。
16. **Building the Spec-to-Code Pipeline**：从 brief 到部署的端到端、逐工件推进流水线。

### Part IV Test-Driven and Quality-Driven AI Engineering

17. **Test Planning Before Code Generation**：在实现前规划单元、集成、E2E、安全、性能和失败条件测试。
18. **Using AI to Generate and Improve Tests**：由验收标准生成测试、审查浅断言、覆盖业务规则/API/UI。
19. **Debugging AI-Generated Software**：复现、证据、根因、单点修复、测试与 Spec 回写。
20. **Code Review and Refactoring with AI Agents**：按需求、架构、安全、性能评审并在测试保护下重构。

### Part V Security, Reliability, and Production Workflows

21. **Security-First Spec-Driven Engineering**：认证、授权、RBAC、输入校验、数据保护、密钥和安全错误。
22. **Reliability and Error Handling**：失败设计、恢复路径、日志、重试、超时、队列和用户错误消息。
23. **Deployment Planning and DevOps Workflows**：环境、配置、[[CI/CD]]、容器、数据库迁移、回滚和发布门禁。
24. **Monitoring, Maintenance, and Spec Drift**：监控需求、日志与 [[可观测性]]、错误/性能追踪、反馈回路与规格漂移。

### Part VI Real-World Spec-Driven AI Engineering Projects

25. **Project 1 — Building a Task Management App from Requirements to Tested Code**：完整构建任务管理应用。
26. **Project 2 — Building an AI Customer Support System from Specs to Deployment**：从规格到部署构建 AI 客服系统。
27. **Project 3 — Building a SaaS Analytics Dashboard with a Spec-First Workflow**：规格优先的 SaaS 分析看板。
28. **Capstone Project — Building a Production-Ready AI-Powered Web Application**：综合生产级 AI Web 应用。

### Part VII Scaling Spec-Driven AI Engineering

29. **Working with Product Managers, Developers, and AI Agents**：跨角色交接、共同事实源、评审与变更治理。
30. **Building a Repeatable Spec-Driven AI Engineering System**：文档版本化、模板库、Agent 规则、质量指标与团队采用。

### Appendices（A–S）

| 附录 | 原文标题 | 主要用途 |
|---|---|---|
| A | Engineering Intent Document Template | 在详细需求前固定问题、用户、目标、非目标与约束 |
| B | Product Requirements Document Template | 统一 PRD 结构 |
| C | Technical Specification Template | 统一技术设计规格 |
| D | API Specification Template | 固定端点、输入、输出、错误与兼容契约 |
| E | Database Design Template | 记录实体、关系、约束、索引与迁移 |
| F | Requirements Traceability Matrix Template | 建立需求到代码证据链 |
| G | Test Specification Template | 将验收标准变为测试计划 |
| H | AI Agent Instruction Template | 规定 Agent 目标、权限、禁止项和输出 |
| I | Project Context Pack Template | 提供最小充分项目上下文 |
| J | Prompt Library for Spec-Driven AI Engineering | 复用澄清、规划、实现、测试和评审提示 |
| K | Architecture Decision Record Template | 记录架构选项、权衡和决策 |
| L | GitHub Workflow Checklist | 控制分支、提交、PR 和合并 |
| M | Security Review Checklist | 审查认证、授权、输入、数据、密钥和错误 |
| N | Production Readiness Checklist | 发布前质量门禁 |
| O | Debugging Checklist for AI-Generated Code | 证据驱动排错，避免盲目“再试一次” |
| P | Code Review Checklist | 按规格和风险评审 AI 代码 |
| Q | Maintenance and Spec Drift Checklist | 生产变更回写规格 |
| R | Glossary of Key Terms | 核心术语速查 |
| S | Recommended Tools and Resources | 工具与资源选择 |

> [!warning] 语料结构异常
> 部分章名（如第 15、16、19、21、23、30 章）未被抽取为独立 `H1` 标记，而是紧随 `Chapter N` 出现在正文中；本笔记保留正文中的真实章名，不将该抽取异常误判为缺章。原文另有仅由下划线组成的装饰性标题，属于版式噪声，不当作知识小节。

## 前置说明与使用方式

### Dedication

> [!note] 作者的目标
> 让 AI 带来的不是混乱，而是更清晰、安全、可靠的软件工程；把模糊想法变成可理解、可测试、可评审、可部署、可维护的系统。

### Acknowledgments

> [!note] 为什么需要 Spec-driven engineering
> 产品经理在写更技术化的请求，开发者在审查更多 AI 代码；“速度没有结构”会制造隐性风险。专业化的最低证据是：清晰需求、可测验收标准、可追踪任务和可评审变更。

### Preface

| 旧习惯 | Spec 驱动替代方案 |
|---|---|
| 提示 AI 后直接接受结果 | 实现前写验收标准、测试和评审规则 |
| 把生成代码视为成品 | 把生成代码视为必须测试、评审的草稿 |
| 等用户投诉后修复 | 提前定义日志、监控和维护要求 |
| 需求留在聊天历史中 | 把需求与规格存为可复用、可版本化的项目文档 |

> [!warning] 核心边界
> AI 是工程系统中的 builder，不是工程系统本身。代码生成得快，也可能更快地产生错误功能、遗漏安全规则和边界条件。

### How to Use This Book

- 模板：复制到项目笔记后填写，成为后续 Agent 的正式输入。
- Prompt box：按项目修改，不把提示词当作 Spec 的替代品。
- Checklist：在接受 AI 输出前逐项执行。
- 工具无关：方法不依赖某个 AI 平台，关键是上下文、边界、验收标准、测试和评审指令。

| 读者 | 建议路径 |
|---|---|
| AI 辅助开发新手 | 按序读第 1–16 章，先完成项目 1，再进入生产主题 |
| 已使用 AI coding tools | 聚焦第 5–16 章，再用第 17–24 章强化测试、安全、部署和监控 |
| 构建真实产品 | 先完成需求和 Spec 模板，再把项目章作为工作示例 |
| 团队负责人 | 精读 Part V–VII，改造产品、开发、测试和安全评审工作流 |

> [!question] 开工前五问
> 能否说清**需求、验收标准、预期测试、失败状态、评审标准**？任一项说不清，就不应让 Agent 开始实现。

### Who This Book Is For

| 角色 | 获得的能力 |
|---|---|
| 独立开发者 | 从想法到可测、可部署软件的完整流程 |
| 产品经理 | 连接产品目标、需求、验收与工程执行 |
| 软件开发者 | 安全提示、评审 AI 代码、受保护重构 |
| QA/测试工程师 | 在实现前把需求转成测试计划 |
| 工程负责人 | 团队对齐、交接、质量门禁与 Spec 维护 |
| 学生/转行者 | 从想法到发布的职业化软件工程路径 |

> [!warning] 不适用期待
> 本书不是“用一个魔法 Prompt 替代思考”。AI 可加速实现，不能替代判断、结构、测试和评审。

### What You Will Build Throughout This Book

> [!info] 原书图表索引：Figure FM.1
> 图示把全书串成“想法 → 受监控生产系统”的路线。结论是交付物不只有代码，还包括 intent、PRD、技术规格、任务、测试、安全、发布和维护工件。

| 部分 | 主产物 |
|---|---|
| Part I | 理解规格为何让 AI 开发更安全、可重复 |
| Part II | 工程意图、PRD、技术 Spec、架构、API、数据与追踪矩阵 |
| Part III | 上下文包、Spec Prompt、Agent 任务和受控实现流程 |
| Part IV | 测试计划、AI 测试审查、证据驱动调试和安全重构 |
| Part V | 安全、可靠性、部署、监控与维护要求 |
| Part VI | 3 个完整项目和 1 个 capstone |
| Part VII | 团队交接、质量指标与可重复制度 |

### Recommended Tools and Development Environment

| 领域 | 建议 | 用途 |
|---|---|---|
| 文本/规格 | 任意文档或 Markdown 编辑器 | intent、PRD、技术 Spec、清单、评审记录 |
| 代码编辑器 | 任意现代编辑器 | 检查 AI 变更、运行测试 |
| AI assistant | 任意聊天/编码助手 | 草拟、提议测试、解释错误、辅助实现 |
| 版本控制 | 本地 Git 或其他变更跟踪 | 同时追踪 Spec、任务、测试、代码和决策 |
| Runtime | Python 和/或 Node.js | API、脚本和测试 |
| 数据库 | 学习用 SQLite；生产思维用 PostgreSQL | 数据建模与迁移规划 |
| API 测试 | 浏览器、终端或 API client | 验证 payload、错误与认证 |
| 容器 | Docker-compatible tooling（可选） | 可重复部署验证 |

> [!tip] 平台无关原则
> 不要求外部仓库；GitHub 只是可选协作层。真正不可省略的是版本化 Spec、需求关联、AI 输出评审和上线后的持续对齐。

### Suggested Project Workspace

原文建议目录如下（保持职责分离，名称可改）：

```text
spec-driven-project/
  docs/
    01-engineering-intent/
    02-product-requirements/
    03-technical-spec/
    04-api-and-data-design/
    05-test-specification/
    06-security-and-reliability/
    07-deployment-and-monitoring/
    08-maintenance-and-spec-drift/
  tasks/
    agent-task-list.md
    review-notes.md
  app/
    source-code-goes-here/
  tests/
    unit/
    integration/
    end-to-end/
  changelog/
    release-notes.md
```

> [!note] 唯一总规则
> **代码前写 Spec；接受代码前跑测试；发布前审风险；现实变化后更新 Spec。**

---

## Part I Foundations of Spec-Driven AI Engineering

### 1 Why Spec-Driven AI Engineering Matters

> [!abstract] 本章主线
> 随机提示把产品规则、架构和质量标准留给模型猜测；[[Spec驱动开发]] 先建立“需求 → 规格 → 任务 → 测试 → 代码 → 评审 → 部署”的证据链，再把 [[Agent|AI Agent]] 限制在一个可验证步骤内。

#### 1.1 The Problem with Random AI Coding

“Build me a task management app”隐藏了个人/团队任务、优先级、截止日期、评论、通知、附件、权限、报表、管理员等决策；“Create a login system”则隐藏密码重置、锁定、MFA、session expiry、邮箱验证、审计和 RBAC。Agent 会用假设补空白，代码虽能运行，却可能根本不是所需产品。

| 随机 AI 症状 | 后果 | Spec 驱动修正 |
|---|---|---|
| 从模糊 Prompt 开始 | AI 发明产品规则 | 先写需求 |
| 一次要求完整 App | 变更量大到无法安全评审 | 拆成小任务 |
| 跳过验收标准 | 无法判断完成 | 实现前定义成功条件 |
| 代码后才测试 | 缺陷发现晚、难定位 | 从需求预先规划测试 |
| 不评审就接受 | 安全、数据、逻辑风险进入项目 | 按 Spec 评审 |

> [!warning] 不可评审的根因
> “未定义的目标”没有公平评审标准。结果不满意不一定是模型执行失败，也可能是人没有给出目标。

> [!info] 原书图表索引：Figure 1.1
> 随机编码走得快但依赖隐含假设；Spec 驱动用显式工件给 Agent 一条受控路径，减少返工而非增加文书负担。

![[Pasted image 20261015083550.png]]
#### 1.2 Why “Vibe Coding” Breaks Down in Real Projects

[[Vibe Coding]] 可用于实验、原型和学习；一旦真实用户、真实数据和持续变更进入，流程会按“惊艳初稿 → 新需求与旧假设冲突 → 修复引入新问题 → 无人知道行为是设计还是偶然”崩解。

| 原型思维 | 生产思维 |
|---|---|
| 尽快跑起来 | 正确、安全、可重复地运行 |
| AI 可决定很多细节 | 重要决策必须写下并评审 |
| 手工测试足够 | 测试必须验证明确定义的需求 |
| 架构以后再调 | 架构现在就影响安全、扩展与维护 |
| 看起来不错即可 | 匹配 Spec、通过测试才进入评审 |

> [!tip] 探索与实现必须分离
> 可让 AI 头脑风暴功能、比较设计、发现边界；一旦作出决定，就先写成需求，再要求实现。探索结果不是生产实现授权。

#### 1.3 What Spec-Driven AI Engineering Means

Spec 是对**构建对象、行为、验证方式和 Agent 限制**的聚焦结构，不要求成为巨型文档。

| 工件 | 回答的问题 |
|---|---|
| Idea | 想做什么 |
| Requirement | 软件必须提供什么行为/质量 |
| Product specification | 用户范围、流程、验收是什么 |
| Technical specification | 架构、数据、API、安全和约束是什么 |
| Task | 下一项最小工程工作是什么 |
| Test | 如何证明任务满足需求 |
| Code | 如何实现已批准决策 |
| Review | 代码、测试、行为是否回到原意 |
| Deployment | 如何受控发布 |

原文的一条最小追踪链：

```text
Raw idea:
Create a simple app where users can manage personal tasks.

Requirement:
REQ-001: A signed-in user must be able to create a task with a title,
optional description, and due date.

Acceptance criteria:
- The title is required.
- The due date is optional.
- The task belongs only to the user who created it.
- The app shows a clear error if the title is missing.

Implementation task:
Build the task creation endpoint and validation logic for REQ-001.

Test case:
When the title is missing, the endpoint returns a validation error
and no task is saved.
```

> [!note] “完成”的定义
> 生成文件不等于完成；实现必须能追溯到需求，并有测试证明。

#### 1.4 From Prompting to Engineering Discipline

Prompt 是下一步指令；工程纪律决定**何时指令、依据什么指令、如何验证、如何阻止越界**。

| 弱 Prompt | 原文 Spec-driven Prompt |
|---|---|
| `Build a login system.` | `Using REQ-001 and the authentication technical spec below, implement only the email/password login endpoint. Do not add password reset, social login, or account roles. Generate unit tests for the acceptance criteria before implementation.` |
| `Make the app better.` | `Review the task creation workflow against the acceptance criteria. List missing validations first. Then propose only the smallest code changes needed to satisfy the requirement.` |
| `Fix the bugs.` | `Use the failing test output and the requirement below to identify the root cause. Explain the mismatch between expected behavior and current behavior before suggesting a patch.` |

> [!warning] Prompt ≠ Spec
> Prompt 规定“下一步做什么”，Spec 规定“软件最终应成为什么”。两者缺一不可；尤其要写明 `Do not...`，防止 Agent 以“有帮助”为名扩大范围。

#### 1.5 Why Requirements Must Come Before Code

可用需求必须至少含：

| 元素 | 含义 | 示例 |
|---|---|---|
| Actor | 谁使用 | signed-in user |
| Action | 要做什么 | create a task |
| Object | 作用对象 | personal task |
| Rule | 始终成立的规则 | task only belongs to creator |
| Acceptance criterion | 如何证明 | missing title returns validation error |

“users should manage tasks”不可测；“A signed-in user must be able to create, update, complete, and delete only their own tasks”同时给出行为、所有权和权限边界。

> [!note] 第一质量过滤器
> **不可测试的需求必须重写。**否则实现后面对的不是工程验证，而是无休止争论。

> [!info] 原书图表索引：Figure 1.2
> 每个 feature 应从 requirement 追踪到 specification、task、test、code、review；任一断点都可能藏着漏实现或无依据实现。


![[Pasted image 20261015083305.png]]
#### 1.6 How AI Agents Change Software Development

| Agent 能力 | 无 Spec 风险 | 控制方式 |
|---|---|---|
| 快速生成代码 | 解错问题 | 先给需求和验收标准 |
| 修改多文件 | 改到无关区域 | 限定文件/模块 |
| 生成测试 | 只确认当前实现 | 先按需求生成测试 |
| 解释错误 | 上下文不足时猜测 | 提供日志、预期行为、相关需求 |
| 重构 | 破坏隐藏行为 | 要求测试保护与明确目标 |

> [!note] 四层护栏
> Spec 是边界，task card 是下一步，test plan 是证明，human review 是质量门禁。聊天机器人等待下一条消息，而 coding agent 可能跨多文件连续行动，后者更需要权限和停止条件。

> [!info] 原书图表索引：Figure 1.3
> Agent 的能力越强，requirements、specs、tasks、tests 越要成为 guardrails；“更好的提示词”只覆盖流程的一小部分。

![[Pasted image 20261015083430.png]]
#### 1.7 The New Role of the Developer in AI-Assisted Engineering

| 旧重心 | Agent 时代的新重心 |
|---|---|
| 手写大部分代码 | 指挥、评审、改进辅助实现 |
| 从实现细节开始 | 从需求和验收标准开始 |
| 功能完成后测试 | 代码生成前规划测试 |
| 靠记忆保存决策 | 写进 Spec、task card、checklist |
| 问题扩散后修 | 用追踪与评审提前发现漂移 |

> [!warning] 责任不转移
> Agent 可以草拟、实现、测试和解释；人仍对方向、正确性、安全与发布负责。代码出现越快，错误进入项目也越快，技术判断因此更重要而非更少。

#### 1.8 The Complete Spec-Driven AI Engineering Workflow

1. **Capture the idea**：自然语言记录粗略产品/功能想法。
2. **Define requirements**：行为、规则、约束和验收标准。
3. **Write product specification**：用户流、范围、非范围和成功条件。
4. **Write technical specification**：架构、数据、API、校验、安全和错误处理。
5. **Create tasks**：拆成小型、有序、可测试工作单元。
6. **Plan tests**：定义每项需求的证明。
7. **Generate or write code**：一次实现一个任务。
8. **Review the result**：对照 requirement、Spec 和 tests。
9. **Prepare for deployment**：配置、错误、日志、回滚、生产就绪。
10. **Maintain the spec**：行为/决策变化后同步文档。

| 阶段 | 主问题 | 产物 |
|---|---|---|
| Idea | 构建什么 | Project brief |
| Requirements | 必须做什么 | 带验收标准的需求清单 |
| Product spec | 用户体验如何工作 | PRD |
| Technical spec | 系统如何构建 | 架构、数据、API、安全说明 |
| Tasks | 下一最小变更是什么 | Agent-friendly task list |
| Tests | 如何证明 | unit/integration/user-flow tests |
| Code | 什么实现任务 | focused implementation |
| Review | 是否匹配 Spec | review notes and fixes |
| Deployment | 能否安全离开本机 | deployment checklist |
| Maintenance | Spec 是否保持最新 | 文档与 decision log |

原文任务卡模板：

```text
Spec-driven task card:
Task ID: TASK-001
Related requirement: REQ-001
Goal: Implement task creation for signed-in users.
Scope:
- Create task with title, optional description, and optional due date.
- Save the task under the current user's account.
- Return validation error when title is missing.
Out of scope:
- Team tasks
- Notifications
- File attachments
Tests required:
- Valid task is created successfully.
- Missing title returns validation error.
- User cannot create a task for another account.
Review checklist:
- Code matches REQ-001.
- No unrelated feature was added.
- Tests pass.
- Error messages are clear.
```

> [!tip] 粒度准则
> 不让 Agent 一次猜整个项目。无论独立开发还是团队协作，都只授权一个有输入、边界、测试和评审条件的下一步。

#### 1.9 What You Will Learn in This Book

本书后续依次扩展 requirement/PRD → technical spec/architecture/API/data → task/test → implementation/debug/review → deployment/monitoring/maintenance；目标是让读者成为 AI 辅助工作的工程负责人，而不是依赖模型输出。

> [!question] 中央追踪问题
> 能否从 feature 追踪到 requirement、specification、task、test、code、review 和 deployment？若不能，断点就是下一项要修复的流程缺口。

##### Key Takeaways

- 随机 AI 编码把假设隐藏为 bug、返工和歧义。
- 需求定义“正确”，Spec 给目标，task 给边界，test 给证据，review 给放行决定。
- 开发者角色从大量敲代码转向定义、约束、评审和改进。

> [!note] 考点
> “快”不是质量维度；**可追踪、可验证、可评审、可回滚**才使速度可持续。

##### Review Questions

> [!question] 自测
> 1. 为什么模糊 Prompt 会产出弱软件？
> 2. 探索与实现有什么不同？
> 3. 为什么 requirement 必须可测？
> 4. task card 在 Agent 工作流中解决什么风险？
> 5. traceability 如何暴露遗漏工作？
> 6. Agent 写代码后，哪些责任仍属于人？

##### Practical Exercises

1. 把 `Build me a notes app` 改写成含 actor/action/object/rule/success condition 的需求。
2. 为 note creation 写含 scope、out-of-scope、tests、review checklist 的任务卡。
3. 从认证、存储、校验、权限、删除规则找出 5 个隐藏假设。
4. 写出 `REQ-001 → TASK-001 → test case`。

原文参考答案：

```text
REQ-001: A signed-in user must be able to create a personal note
with a required title and optional body text.

Acceptance criteria:
- The title is required.
- The body text is optional.
- The note belongs only to the signed-in user.
- The system returns a clear validation error when the title is missing.
- The new note appears in the user's personal notes list after creation.
```

> [!warning] 练习判分点
> 不以篇幅评分；只看答案能否让下一工程步骤变明确。

##### Chapter Checklist

- [ ] 能解释 random AI coding 风险。
- [ ] 能按正确顺序复述 Spec-driven workflow。
- [ ] 能把粗想法写成可测 requirement。
- [ ] 能解释为什么 tests 要先于 implementation 规划。
- [ ] 能用 Spec、task 和 review 控制 Agent。
- [ ] 理解后续章节都服务于 requirement-to-code chain。

> [!question] 口头检查
> 不看笔记，用 60 秒说明“Prompt、Spec、task card、test plan、human review”各自负责什么。

##### In Summary

> [!abstract] 本章结论
> 从不可预测 AI 输出转向受控交付，关键不是增加提示词，而是先定义 requirements、specifications、tasks、tests，再让 Agent 在护栏内工作。

### 2 From Ideas to Engineering Intent

> [!abstract] 本章主线
> [[工程意图]] 位于 raw idea 与正式 requirement 之间：先固定问题、用户、目标、约束、首版范围与成功标准，再允许 Agent 生成需求。它不描述每个 screen/table/function，而是消除会让后续方案走错方向的产品级假设。

#### 2.1 Understanding the Raw Product Idea

Raw idea 有方向但藏有假设。首要工作不是 coding，而是回答：

| 问题 | 要揭示的内容 |
|---|---|
| Who is this for? | 真正使用者，而非提出请求者 |
| What problem hurts enough to solve? | 业务/用户痛点 |
| What outcome should improve? | 可测结果 |
| What must the system not do? | 防范围蔓延的边界 |
| What constraints already exist? | 预算、时间、设备、数据、安全、流程、团队限制 |

原文 Prompt box 2.1：

```text
You are helping me clarify a raw software idea before writing requirements.
Idea: [paste the idea here]
Ask me the smallest set of questions needed to identify the problem,
users, goals, constraints, and scope boundaries.
Do not design the solution yet.
```

> [!warning] 先问最小问题集
> 澄清阶段禁止顺手设计 solution；否则技术选型会反向绑架问题定义。

#### 2.2 Separating Vision from Implementation

- Vision：软件应创造什么结果，如“小企业需要更准确地跟踪订单”。
- Implementation：可能如何构建，如 dashboard、PostgreSQL、payment integration。

| Vision | 可能的 Implementation |
|---|---|
| 客户无需打电话即可下单 | order form、database、notification、admin dashboard |
| 学生更快找到课程资料 | search、category、file upload、access control |
| 客服更快回答重复问题 | knowledge base、retrieval workflow、conversation logs |

> [!tip] 写作顺序
> 先用普通语言独立写 Vision，再把可能实现另列；不要在问题未清晰时锁定工具、screen 或 data structure。

> [!info] 原书图表索引：Figure 2.2
> 图的结论是 Vision 和 Implementation 应在不同阶段决策；过早耦合会把“某种做法”误当成“真正目标”。

![[Pasted image 20261015084614.png]]

#### 2.3 Defining the Problem Clearly

问题陈述公式：**受影响者 + 当前困难 + 困难后果 + 软件应带来的改善**。

| 弱请求 | 强问题陈述的具体信息 |
|---|---|
| We need a task app. | 小项目团队丢失 owner/deadline，导致错过任务和反复状态会；系统应让 assigned work、due dates、progress 清晰 |
| We need a chatbot. | 客服重复答基础问题导致响应慢；系统应优先从 approved knowledge 准确回答，再转人工 |
| We need a dashboard. | 经理无法在一处看 sales/refunds/customer activity；系统应提供清晰 daily view |

原文 Prompt box 2.2：

```text
Rewrite this vague software request as a clear problem statement.
Request: [paste request]
Use this structure: affected user, current difficulty, consequence,
desired improvement. Keep it specific and do not invent features.
```

> [!note] 问题优先于功能
> Feature request 是某人猜测的 solution；problem statement 保留“为什么”，能让后续设计比较不同解法。

#### 2.4 Identifying Users, Goals, and Constraints

| 元素 | 必答问题 | 示例 |
|---|---|---|
| Primary user | 谁最常使用 | 更新 assigned tasks 的 team member |
| Secondary user | 谁评审/管理/支持 | 查看进度与 deadline 的 team lead |
| Goal | 系统存在后改善什么 | 少错过 deadline、owner 更明确 |
| Constraint | 哪些条件限制设计 | 首版同时支持 mobile/desktop browser |
| Risk | 什么会让项目失败 | 更新任务耗时过长，用户放弃使用 |

> [!warning] Goal 不是 Feature
> `Create task comments` 是 feature；`Make task discussions easier to follow` 才是 goal。不要把具体方案冒充结果。

#### 2.5 Turning Business Needs into Software Direction

| 业务需要 | 软件方向（仍非最终代码） |
|---|---|
| 减少 missed deadlines | owner、due date、reminder、progress visibility |
| 更快回答客户问题 | 从 approved knowledge 检索的受控 support assistant |
| 改善日常决策 | 汇总关键指标与变化的 dashboard |
| 缩短人工审批 | status、review steps、audit history 的 workflow system |

原文 Prompt box 2.3：

```text
Convert this business need into software direction.
Business need: [paste need]
Return: primary users, main capabilities, key data, quality expectations,
and what should be excluded from the first version.
```

> [!note] 转换链
> business need → product direction → requirements → tasks/tests。Software direction 应能点出 capability、关键数据、用户动作和质量期待，但暂不落到代码。

#### 2.6 Avoiding Ambiguous Project Requests

危险歧义不是“仍有未知”，而是会导致不同功能、workflow、data model 或 security behavior 的多重解释。

| 模糊请求 | 清晰化后 |
|---|---|
| Users can create tasks. | signed-in user 可建含 title、description、due date、priority、assignee 的 task |
| Admins can manage users. | admin 可 view users、deactivate account、reset role、看 account status |
| Dashboard should show reports. | 显示 active users、completed/overdue tasks、new comments 的 daily totals |
| App should be secure. | login、RBAC、input validation、safe error messages |

> [!question] Ambiguity Test
> 两位合格开发者能否从同一句话构建出两个不同系统？若能，必须继续澄清。

#### 2.7 Writing an Engineering Intent Document

Engineering Intent Document 是第一份正式工件，是比 PRD 更短、比 technical spec 更简单的“一页 build direction 协议”。

| 字段 | 写什么 |
|---|---|
| Project name | 简短工作名 |
| Problem statement | 痛点、后果、期望改善 |
| Primary users | 主要使用者 |
| Business/user goals | 应改善的结果 |
| Core capabilities | 首版必须支持的能力 |
| Out of scope | 首版不做 |
| Constraints | 时间、设备、数据、安全、预算、流程限制 |
| Success criteria | 如何判断首版有用 |

原文 Prompt box 2.4：

```text
Use the information below to draft an Engineering Intent Document.
Project idea: [paste idea]
Known users: [paste users]
Known business need: [paste business need]
Known constraints: [paste constraints]
Return a concise document with: problem statement, users, goals,
core capabilities, out of scope, constraints, risks, and success criteria.
```

> [!info] 原书图表索引：Figure 2.3
> Intent document 是所有后续规格的稳定地基；它可直接交给 AI 辅助生成 requirements、user stories、acceptance criteria，而非让 AI 从一句想法猜起。

![[Pasted image 20261015085536.png]]

#### 2.8 Practical Example: Turning a Rough App Idea into a Clear Build Direction

Raw idea：`Build an app that helps small teams manage tasks.`

| 步骤 | 示例答案 |
|---|---|
| 受影响者 | 3–15 人小团队 |
| 问题 | owner、due date、progress 丢失 |
| 后果 | 错过 deadline，会议反复问状态 |
| 期望结果 | 成员知道下一步；lead 快速看进度 |
| 首版 | tasks、assignees、due dates、status、priority、comments、basic dashboard |
| 延后 | file upload、chat、billing、calendar sync、advanced automation |
| 约束 | 无培训即可上手 |

原文完整示例：

```text
Engineering Intent Document

Project name
TeamTask Lite

Problem statement
Small teams lose track of task ownership, due dates, and progress.
This causes missed deadlines and repeated status meetings.
The system should make responsibilities and progress visible in one simple workspace.

Primary users
Team members who create, update, and complete tasks.

Secondary users
Team leads who review progress and identify blocked work.

Core capabilities
Create tasks, assign owners, set due dates, set status, add priority,
comment on tasks, and view a simple progress dashboard.

Out of scope
Billing, file uploads, private chat, calendar sync, advanced analytics,
and mobile app store release.

Constraints
The first version must be simple, browser-based, and understandable
without formal training.

Success criteria
A team member can create and update a task in under one minute,
and a team lead can see overdue and completed tasks from the dashboard.
```

> [!note] 可量化细节
> 示例明确了 `3–15` 人与“under one minute”。这些数值使需求扩展和验收不再依赖“简单”“好用”等形容词。

> [!question] Self-check
> 这份 Intent 是否让下一步 requirements 更容易写？若没有，它仍太模糊。

#### Key takeaways

- raw idea 必须补齐 problem、users、goals、constraints、scope。
- Vision 说明结果；Implementation 说明候选做法。
- Agent 会主动填空，因此 ambiguity 是可预见风险。
- Intent Document 是想法到正式需求的桥。

> [!note] 记忆锚点
> Intent 的最小充分集：**Why / Who / Outcome / First scope / Not now / Constraints / Success**。

#### Chapter checklist

- [ ] problem statement 清晰。
- [ ] primary/secondary users 已定义。
- [ ] vision 与 implementation 已分离。
- [ ] 首版 capabilities 与 out-of-scope 均列出。
- [ ] constraints、risks 和 success criteria 已写。

> [!warning] 常见假完成
> 只有 feature list、没有 problem/success；或只有目标、没有非目标和约束，都不足以进入 requirements。

#### Review questions

> [!question] 自测
> 1. 为什么不能直接从 raw idea 提示 Agent？
> 2. Vision 与 implementation 的差异是什么？
> 3. 为什么 problem statement 强于 feature request？
> 4. 如何判断 project request 有歧义？
> 5. Engineering Intent Document 的唯一职责是什么？

#### Practical exercises

1. 把 `build a school management app` 改成含 affected user、difficulty、consequence、desired improvement 的问题陈述。
2. 为 inventory app 列至少 2 类用户、3 个 goals、3 个 constraints。
3. 用本章模板写一页自己的 Engineering Intent Document。

> [!tip] 练习验收
> 输出必须能直接成为 requirements drafting 的输入，而非继续向下游转移歧义。

#### In Summary

> [!abstract] 本章结论
> 工程意图不是提前设计系统，而是把 idea 中的隐藏假设变成明确方向，为 requirements 提供稳定输入。

### 3 The Spec-Driven AI Engineering Lifecycle

> [!abstract] 本章主线
> 生命周期不是让 Agent 自由选择步骤，而是人选择当前 stage、提供正确 artifact，并只授权当前步骤。每一阶段都产生下一阶段可消费的工件，并由 stage gate 阻止歧义向代码扩散。

#### 3.1 The Role of Specifications in Modern Software

| Spec 角色 | 提供什么 | AI 为什么需要 |
|---|---|---|
| Project memory | 决策、约束、预期行为记录 | 不重复猜已决事项 |
| Control system | 做什么/不做什么的边界 | 防随机加功能 |
| Communication tool | 产品、设计、代码、测试的 source of truth | 避免混合指令 |
| Quality reference | 对照 Intent 的评审标准 | 输出可具体评审 |

> [!note] Spec 是 steering wheel
> 在传统开发中 Spec 协调人；在 AI 开发中还控制模型**允许假设什么**。它不是额外文书，而是方向盘、记忆和审计证据。

#### 3.2 The Requirements Stage

- **输入**：Engineering Intent Document。
- **工作**：把 goal/capability 转成用户行为、系统规则、权限、约束、验收标准；暂不选数据库、框架和部署方式。
- **输出**：可测试 requirements list。
- **完成条件**：每项 requirement 都能在以后判断 satisfied/not satisfied。

原文 Prompt box 3.1：

```text
Use this Engineering Intent Document to draft clear software requirements.
Intent: [paste intent document]
Return functional requirements, non-functional requirements, business rules,
permissions, constraints, and acceptance criteria.
Do not choose implementation tools yet.
```

> [!warning] 阶段污染
> Requirements 阶段出现 framework/database 选择，会把“必须实现的行为”与“暂定方案”耦合，降低后续方案比较能力。

#### 3.3 The Product Specification Stage

| 元素 | 回答的问题 |
|---|---|
| User role | 谁在使用这部分 |
| User goal | 想完成什么 |
| User journey | 从开始到结束经历哪些步骤 |
| Feature scope | 首版包含什么 |
| Out of scope | Agent 现在禁止构建什么 |
| Success measure | 如何判断体验有效 |

> [!warning] Stage Gate
> 主 user flows 和首版 scope 不清晰时，不进入 technical design；否则架构建立在不稳定假设上。

#### 3.4 The Technical Design Stage

| 设计域 | 必须定义 |
|---|---|
| Architecture | 系统主要部分与交互 |
| Data model | entity、field、relationship、constraint |
| APIs | endpoint、request、response、error |
| Security | authentication、authorization、validation、sensitive data |
| Reliability | failure、recovery、log、retry |
| Performance | load、response-time goal、bottleneck |

> [!tip] AI 的正确角色
> 可让 AI 比较方案、找风险、检查设计是否覆盖 requirements；最终权衡决策仍由人负责。

> [!info] 原书图表索引：Figure 3.2
> 每一 stage 的 artifact 都支撑下一 stage，同时保留 traceability；技术设计的目标是“足以阻止实现猜测”，不是过度设计。

![[Pasted image 20261016074717.png]]
#### 3.5 The Task Planning Stage

| Task 字段 | 内容 |
|---|---|
| Task ID | 如 `TASK-001` |
| Goal | 单一具体结果 |
| Related requirement | 关联需求 |
| Files/modules | 已知时限定改动位置 |
| Acceptance check | 完成证据 |
| Do not change | 禁止编辑边界 |

原文 Prompt box 3.2：

```text
Use the technical specification below to create an ordered task plan.
Technical specification: [paste spec]
Each task must include: task ID, goal, related requirement, expected output,
acceptance check, and do-not-change boundaries.
Keep each task small enough to review.
```

> [!warning] 任务过大的可观测症状
> 无法一次完成和评审、预期输出多种、依赖未排序、没有单一 acceptance check，都会鼓励 Agent 大范围修改。

#### 3.6 The Test Planning Stage

| 测试类型 | 检查什么 | 示例 |
|---|---|---|
| Acceptance | 业务/用户视角满足 requirement | 成员可建任务并 assign 给他人 |
| Unit | 小逻辑单元 | due-date validator 拒绝过去日期 |
| Integration | 多部件协作 | form 经 API 保存并返回 task |
| Failure | 安全处理错误 | 非成员不能查看 private project task |

> [!note] 测试先于实现的价值
> 不要求开工前写完每个最终 test，但至少先定义主 requirement、关键逻辑、集成与风险失败如何被证明。测试目标使 Agent 不再只写“看起来正确”的代码。

#### 3.7 The Implementation Stage

| 开始前 | 实现中 | 实现后 |
|---|---|---|
| 给 task、requirement、design notes、tests | 限定 task 与 relevant files | 按需求和测试评审 |
| 确认禁止变更 | 要求解释重要选择 | 更新 task status 与 Spec 变化 |

原文 Prompt box 3.3：

```text
Implement only this task.
Task: [paste task]
Related requirement: [paste requirement]
Relevant design notes: [paste design notes]
Expected tests or checks: [paste tests]
Boundaries: Do not change unrelated files, do not add unrequested features,
and explain any assumption before applying it.
```

> [!warning] 实现不是项目起点
> 每个 task 后先 review 再继续。批量做多个任务会把错误原因、越界变更和回滚边界混在一起。

#### 3.8 The Review and Deployment Stage

| Review 问题 | 检查内容 |
|---|---|
| Does it match the requirement? | 行为满足原需求 |
| Does it follow the design? | 架构与 data model 未漂移 |
| Do the tests pass? | 正常与重要失败已验证 |
| Were unrelated changes made? | 无 task 外改动 |
| Is deployment prepared? | config、env、migration、logs、rollback |

> [!note] 放行标准
> “代码能跑”不是 deploy 条件；代码必须能追到 Spec，预期 checks 通过，并有真实环境配置和 rollback 计划。

#### 3.9 The Maintenance and Improvement Stage

[[规格漂移]] 指 code 已变而 Specs 保持旧状态，最终文档无法说明当前系统。

| 变更 | 必须更新的工件 |
|---|---|
| 新用户行为 | requirements + product spec |
| data field/relationship | technical spec + data model |
| 新安全规则 | requirements + technical spec + test plan |
| bug 暴露遗漏行为 | requirement + test plan + task history |
| deployment process | deployment checklist + maintenance notes |

> [!warning] Maintenance Rule
> 行为变化就更新 Spec；不必重写一切，但必须更新定义该行为和验证该行为的 source of truth。

#### 3.10 How AI Agents Fit into Each Stage

| Stage | AI 角色 | 人重点评审 |
|---|---|---|
| Intent | clarifying assistant | 用户、目标、约束、边界遗漏 |
| Requirements | requirements drafter | 模糊、不可测、冲突 |
| Product spec | workflow assistant | journey、scope、out-of-scope |
| Technical design | design reviewer | 架构、数据、API、安全缺口 |
| Tasks | task planner | 大小、顺序、依赖、acceptance |
| Tests | test generator | 浅测试、失败缺口、预期不清 |
| Implementation | coding assistant | 越权修改、缺测试、设计违规 |
| Review/deployment | review assistant | 覆盖、风险、ready/rollback |
| Maintenance | change analyst | spec drift、文档与回归风险 |

原文 Prompt box 3.4：

```text
Act as a spec-driven AI engineering reviewer.
Current stage: [stage name]
Artifact: [paste artifact]
Check whether this artifact is ready for the next stage.
Identify missing information, vague statements, risky assumptions,
and the exact corrections needed. Do not move to implementation.
```

> [!info] 原书图表索引：Figure 3.3
> 人负责 direction/approval/judgment，Spec 负责 constraint，Agent 在边界内 assist。安全模式是 stage-specific role，而非 `Build the whole app`。


![[Pasted image 20261016081054.png]]
#### Lifecycle map you can reuse

| Stage | 主问题 | 主工件 | 前进条件 |
|---|---|---|---|
| Intent | Why should this exist? | Engineering Intent | problem/users/goals/scope/constraints 清晰 |
| Requirements | What must it do? | Requirements list | 每项 specific/testable |
| Product spec | How should it work for users? | Product specification | user flow 与 feature boundaries 清晰 |
| Technical design | How should it be built? | Technical specification | architecture/data/API/security/errors 定义 |
| Tasks | What next? | Task plan | small/ordered/reviewable |
| Tests | How verified? | Test plan | expected behavior 与 failure covered |
| Implementation | What code changes? | Working code | task 在边界内完成 |
| Review/deployment | Ready to run? | Review/deployment checklist | 匹配 Spec，部署风险处理 |
| Maintenance | Stay correct? | Updated specs/notes | 变化回写正确工件 |

> [!question] Stage gate 自测
> 当前工件具体减少了下一阶段的哪类猜测？若答不出，该工件只是文档，不是控制机制。

#### Key takeaways

- 生命周期提供 intent 到 working software 的受控路径。
- requirements/product spec/technical spec 分别定义 must do / user experience / build structure。
- task/test planning 防止大而模糊的 AI 请求。
- maintenance 通过同步工件防 spec drift。
- Agent 是阶段内助手，不是 lifecycle owner。

> [!note] 记忆锚点
> 每个 stage 必须有：**Input → Work → Artifact → Gate**。

#### Chapter checklist

- [ ] 能说明每阶段 purpose 与 main artifact。
- [ ] 能追踪 requirements → tasks → tests → code。
- [ ] 能解释 implementation 为什么不应最先发生。
- [ ] 能在前进前执行 stage-gate review。
- [ ] 能限制 Agent 只做 stage-specific work。

> [!warning] 一票否决项
> artifact 仍含 vague statement、risky assumption 或无法测试的 requirement 时，不得把问题推给 implementation。

#### Review questions

> [!question] 自测
> 1. 为什么 stages 优于直接 coding？
> 2. requirement、product spec、technical design 如何分工？
> 3. 为什么 test planning 必须前置？
> 4. spec drift 是什么，危险在哪里？
> 5. Agent 在每阶段应怎样 assist 而不接管？

#### Practical exercises

1. 为一个简单 app 各写一行 intent、requirements、product spec、technical design、tasks、tests、implementation、review、maintenance。
2. 写一条 `requirement → task → test → implementation review` 追踪链。
3. 写 requirements stage gate prompt，检查 clarity、testability、missing rules、ambiguity。

> [!tip] 练习验收
> 每个输出都应能被下游直接引用，并明确“何时可以前进”。

#### In Summary

> [!abstract] 本章结论
> 工件链把随机会话变成受控工程过程；每一阶段只解决一种问题，生成下一阶段输入，并用 gate 阻止不成熟决策继续传播。

### 4 Setting Up the Spec-Driven AI Engineering Workspace

> [!abstract] 本章主线
> Workspace 是 lifecycle 的物理实现：把 Spec、task、test、code、Agent instruction、review 和 ops 分开存放，让人和 AI 每次只读取当前阶段需要的上下文。结构先于 assistance。

#### 4.1 Choosing Your AI Coding Assistant

| Assistant 类型 | 最佳用途 | 主要风险 |
|---|---|---|
| Chat assistant | 解释、需求草拟、Prompt 改写、小片段评审 | 不粘贴正确上下文就不了解项目 |
| Editor assistant | 编辑器内补全、小实现任务 | 局部改进可能违背全局设计 |
| Agentic coding assistant | 在指令下规划、跨文件修改 | 边界弱时越权 |
| Testing assistant | 从需求生成 unit/integration/failure cases | acceptance criteria 不清时生成浅测试 |

原文 Prompt box 4.1：

```text
I am setting up a spec-driven AI engineering workflow.
Project type: [describe project]
My skill level: beginner
Current stage: [intent, requirements, specs, tasks, tests, code, review]
Compare what type of AI assistant is appropriate for this stage
and explain the safest way to use it.
Do not recommend external files or downloads.
```

> [!tip] Selection Rule
> 使用能完成当前 stage 的**最简单工具**。requirements/review 常用普通 chat 更安全，不必为每项工作启动可改多文件的 agentic tool。

#### 4.2 Setting Up the Project Repository

本书的 repository 指本地 project workspace，不要求公开或托管。命名以产品目的而非技术栈为核心，例如 `task-manager/` 优于 `react-fastapi-test/`。

| 规则 | 好例子 | 弱例子 |
|---|---|---|
| 一个 project root | `task-manager/` | Desktop、Downloads、Notes 四处散落 |
| 按产品目的命名 | `support-ticket-system/` | `python-ai-app-v2-final-new/` |
| Specs 与 code 相邻 | `project/docs` + `project/src` | 无人更新的外部 requirements 文档 |
| Tasks 小且可见 | `project/tasks/TASK-001.md` | 只留超长聊天历史 |

```text
task-manager/
  docs/
  tasks/
  tests/
  src/
  review/
  agent/
  ops/
```

> [!warning] 上下文断裂
> requirements、prompts、tasks、code 分散时，traceability 会丢失，Agent 也只能拿到局部上下文。

#### 4.3 Creating a Clean Project Folder Structure

| Folder | Purpose | 典型内容 |
|---|---|---|
| `/docs` | 项目方向与 Specs | `intent.md`, `requirements.md`, `product-spec.md`, `technical-spec.md` |
| `/tasks` | 小型受控工作项 | `TASK-001.md`, `task-index.md` |
| `/tests` | 测试计划与 checks | `test-plan.md`, `acceptance-tests.md`, `failure-tests.md` |
| `/src` | 应用代码 | frontend/backend/scripts/modules |
| `/review` | 评审和决策证据 | `review-log.md`, `change-log.md`, `decisions.md` |
| `/agent` | 指令和上下文摘要 | `AGENT.md`, `context-pack.md`, `prompt-library.md` |
| `/ops` | 部署维护 | `deployment-checklist.md`, `maintenance-notes.md` |

> [!note] Keep It Simple
> 结构镜像 lifecycle 即可。不要一开始复制复杂 enterprise tree；只创建当前 workflow 真正使用的职责边界。

#### 4.4 Creating a /docs Folder for Specifications

`/docs` 是项目 memory；按目的拆文档，使 Agent 只接收当前 task 所需 context。

```text
docs/
  intent.md
  requirements.md
  product-spec.md
  technical-spec.md
  traceability.md
  decisions.md
```

| 文件 | 使用时机 |
|---|---|
| `intent.md` | requirements 前：problem/users/goals/scope/constraints |
| `requirements.md` | product/technical specs 前：功能与非功能需求 |
| `product-spec.md` | design/implementation 前：user flow/scope/UX |
| `technical-spec.md` | task/coding 前：architecture/data/API/security/errors |
| `traceability.md` | 全程：requirement ↔ task/test/code |
| `decisions.md` | 每次做出重要 trade-off |

> [!warning] 巨型文档陷阱
> 把所有信息塞进一个文件会迫使 Agent 每次吞入无关上下文，也让不同工件的批准状态混淆。

#### 4.5 Creating a /tasks Folder for Agent Work Items

原文 `TASK-001.md` starter template：

```markdown
# TASK-001: [short task name]

Goal:
[what this task should accomplish]

Related requirement:
[REQ-ID and short description]

Inputs:
- [spec section]
- [test note]

Expected output:
[what should exist after the task]

Boundaries:
- Do not change unrelated files.
- Do not add unrequested features.

Acceptance check:
[how you will verify the task]
```

> [!note] 独立 task file 的双重价值
> 它既约束一次执行，也形成历史：项目尝试过什么、为什么做、如何验收；避免团队反复使用同一个模糊请求。

#### 4.6 Creating a /tests Folder for Quality Control

| 文件 | 内容 |
|---|---|
| `test-plan.md` | 总体测试策略 |
| `acceptance-tests.md` | 用户/业务视角 requirements |
| `unit-tests.md` | 隔离逻辑 |
| `integration-tests.md` | 连接部件 |
| `failure-tests.md` | 无效输入、权限、缺数据、error path |

原文 Prompt box 4.2：

```text
Use the requirements below to create a beginner-friendly test checklist.
Requirements: [paste requirements]
Return acceptance tests, unit test ideas, integration test ideas,
and failure tests.
Each test must say what action is performed and what result is expected.
```

> [!tip] 文本测试也有价值
> 开工前可先写 checklist，之后再自动化。关键是尽早公开 expected behavior，而不是等代码完成再决定测什么。

#### 4.7 Creating Agent Instruction Files

Instruction file 可命名 `AGENT.md` / `assistant-rules.md` / `project-instructions.md`；内容要短、直接、可重复注入。

原文 `AGENT.md` starter template：

```markdown
# AGENT INSTRUCTIONS

Project goal:
[one paragraph describing the product]

Current stage:
[intent, requirements, specification, task planning, testing, implementation, review]

Use these folders:
- docs/ for specifications
- tasks/ for work items
- tests/ for quality checks
- src/ for code
- review/ for review notes

Rules:
1. Follow the current task only.
2. Do not add unrequested features.
3. Do not change unrelated files.
4. Ask before making assumptions that affect scope, security, data, or architecture.
5. Explain important changes in simple language.
6. Connect every implementation change to a requirement and a test check.

Output format:
- Summary of changes
- Files affected
- Requirement covered
- Tests or checks to run
- Risks or assumptions
```

原文 Prompt box 4.3：

```text
Review this agent instruction file for a beginner spec-driven AI engineering project.
Instruction file: [paste AGENT.md]
Find vague rules, missing boundaries, missing test expectations,
and anything that could allow the assistant to make uncontrolled changes.
Return a cleaner version.
```

> [!warning] 指令文件不是百科全书
> 过长会让关键边界被忽略；只保留 project goal、current stage、可用目录、权限/禁令、测试要求和输出格式。

> [!info] 原书图表索引：Figure 4.2
> 图的核心结论是：Agent instruction 把 project context 和 boundary 固化为每次工作都可复用的 guardrails。


![[Pasted image 20261016082331.png]]

#### 4.8 Using Git to Track Specs, Code, and Changes

Git 可完全本地使用。最低原则是“重要变化必须留记录”：requirement 变更、Agent task 完成、accept/reject 决策都要可追溯。

| 方法 | 适用情况 | 做法 |
|---|---|---|
| Simple change log | 暂未使用 Git | 在 `review/change-log.md` 写带日期记录 |
| Local Git | 要版本历史但不公开 | 每次有意义的 Spec/task/test/code 变化后 commit |
| Manual snapshots | 最简单备份 | major change 前复制目录并清晰命名 |

原文建议 message：

```text
Add engineering intent for task manager project.
Refine task creation requirements and acceptance criteria.
Add TASK-001 for task creation API.
Add acceptance and failure tests for task creation.
Implement TASK-001 task creation workflow.
Record review results for TASK-001.
```

> [!note] Git 是 project time machine
> 价值不只在备份，还在把“什么变了、为什么变、依据哪个 requirement”变成审查记录。

#### 4.9 Recommended Workspace Template

```text
project-name/
  docs/
    intent.md
    requirements.md
    product-spec.md
    technical-spec.md
    traceability.md
    decisions.md
  tasks/
    task-index.md
    TASK-001.md
  tests/
    test-plan.md
    acceptance-tests.md
    unit-tests.md
    integration-tests.md
    failure-tests.md
  src/
    README.md
  review/
    change-log.md
    review-log.md
  agent/
    AGENT.md
    context-pack.md
    prompt-library.md
  ops/
    deployment-checklist.md
    maintenance-notes.md
```

启动顺序：

1. 建 root。
2. 建 `docs/tasks/tests/src/review/agent/ops`。
3. 在 `docs/intent.md` 写 Engineering Intent。
4. 建 `AGENT.md` 规定规则与边界。
5. 建 `task-index.md` 记录未来任务。
6. 在 implementation 前建 `test-plan.md`。
7. 用 `change-log.md` 记录重要变化与决策。

原文 Prompt box 4.4：

```text
I am starting a new spec-driven AI engineering project.
Project idea: [describe idea]
Create a local workspace plan using docs, tasks, tests, src, review, agent, and ops.
For each folder, list the first files I should create and what each file should contain.
Keep everything self-contained inside the book workflow.
```

> [!warning] Empty placeholder ≠ 无用
> 生命周期早期允许文件为空；它们提醒尚未完成的质量工件。危险的是缺少位置，导致关键信息只存在聊天中。

#### Key takeaways

- 清洁 workspace 产生清洁 context。
- `/docs` 是 memory，`/tasks` 控制粒度，`/tests` 提前公开期望，`/agent` 固化边界。
- 本地 change tracking 足以实践完整流程。

> [!note] 结构原则
> 文件夹不是美化，而是权限、上下文选择和审计边界。

#### Chapter checklist

- [ ] 能按 stage 选择最简单安全的 assistant。
- [ ] 已有本地 root 和 7 个主目录。
- [ ] 已写 starter `AGENT.md`。
- [ ] 已建 `change-log.md`。
- [ ] 能解释 local Git 如何在无外部 repo 时追踪变化。

> [!question] 自测
> 如果 Agent 要实现 `TASK-001`，你会从哪些目录提供输入，又会禁止它改哪些目录？

#### Review questions

> [!question] 自测
> 1. 为什么 Specs、tasks、tests、code 必须分开？
> 2. local workspace 与 online repository 有何不同？
> 3. Agent instruction 为什么必须先于 implementation？
> 4. task file 至少含哪些字段？
> 5. 不用 Git 时如何保留重要变更记录？

#### Practical exercises

1. 为 task manager 建 7 目录 tree。
2. 写一页含 goal/stage/folders/rules/output 的 `AGENT.md`。
3. 写含 goal/requirement/inputs/output/boundaries/acceptance 的 `TASK-001.md`。
4. 为一个 feature 建 acceptance/unit/integration/failure checklist。

> [!tip] 验收重点
> 能否从一个 task 反向找到 requirement，正向找到 test 和 review 记录。

#### In Summary

> [!abstract] 本章结论
> 先组织工程工件，再引入 AI assistance；workspace 的职责分离直接决定上下文是否可控。

---

## Part II Requirements, Specifications, and System Design

### 5 Writing Clear Software Requirements

> [!abstract] 本章主线
> Requirement 是第一处真正的控制点：定义 must do / how well / who / rules / constraints / proof。质量标准是 **clear、testable、bounded、traceable**，同时避免 implementation leak。

#### 5.1 What Makes a Requirement Useful

| 弱表达 | 强 requirement | 可验证细节 |
|---|---|---|
| app easy to use | 新用户 ≤3 步创建 account | 步数 |
| users manage tasks | team member 可 create/edit/complete/delete own tasks | actor/actions/ownership |
| system fast | ≤500 tasks 时 task list ≤2 秒加载 | load + latency |

> [!note] 四项质量
> **Clear** 无需猜；**Testable** 可证明；**Bounded** 不暗含多个 feature；**Traceable** 可连接 task/test/code。

> [!question] 四问审查
> Who？Exactly what？How prove？What outside scope？

#### 5.2 Functional Requirements

Functional requirement 描述系统必须做什么，推荐结构：Actor + Action + Object + Outcome。

原文格式：

```text
REQ-F-001: [Actor] must be able to [action] [object]
so that [business or user outcome].

Example:
REQ-F-001: A team member must be able to create a task with a title,
description, due date, and status so that work can be tracked clearly.
```

> [!warning] 结果不能省
> 只有 action/object 可能让技术实现失去业务目的；`so that` 为后续 PRD、优先级和验收提供判断依据。

#### 5.3 Non-Functional Requirements

| Category | 原文可测示例 |
|---|---|
| Performance | up to `1,000 tasks` 时 dashboard `within three seconds` |
| Security | 只有 authenticated users 可访问 workspace data |
| Reliability | create 失败时显示错误并保留用户输入 |
| Usability | 无独立 manual 也能创建首个 task |
| Maintainability | task logic 与 authentication logic 分离 |

> [!warning] 不可能质量声明
> 不写 `never fail`、`always fast`；改写为量化 expectation、已知 limits、graceful failure。

#### 5.4 User Roles and Permissions

| Role | Can do | Cannot do |
|---|---|---|
| Owner | create workspace、invite、billing、delete workspace | bypass audit / view other workspace |
| Project manager | projects、assign tasks、project settings | billing / delete workspace |
| Team member | create/update assigned task、comment | invite / workspace settings |
| Viewer | read permitted projects/tasks | create/edit/delete/assign |

原文 role requirements：

```text
REQ-R-001: The system must support four roles:
Owner, Project Manager, Team Member, and Viewer.

REQ-R-002: A Viewer must be able to read assigned project information
but must not create, edit, assign, or delete tasks.
```

> [!warning] 只写“能做”不够
> `Cannot do` 同样是 security requirement；未定义 deny behavior 时，Agent 容易按最宽权限实现。

#### 5.5 Business Rules

Business rule 是组织/产品政策，不是技术选项，应独立编号：

- completed task 除非 reopen，否则不可编辑；
- 只有 Owner 可删除 workspace；
- 新建 task 的 due date 不可早于 today；
- 用户可属多个 workspace，但数据必须隔离。

原文 Prompt：

```text
You are helping me prepare software requirements.
Project idea:
[paste the project idea]
List the business rules that the system should enforce.
Do not write code.
For each rule, explain what user behavior it controls
and what could go wrong if the rule is missing.
```

> [!note] 政策先于代码
> Rule 变化时先改 Spec，再定位受影响 tests/code；不要把业务决定埋在 if statement 中。

#### 5.6 System Constraints

| Constraint | 示例 |
|---|---|
| Technology | 首版 plain HTML/CSS/JavaScript |
| Time | working version 可在 1 week 构建 |
| Data | 不存 payment card details |
| Environment | low-cost cloud instance |
| Integration | task data 可导出 CSV |

> [!warning] Constraint ≠ 降质借口
> 约束限制方案空间，但不能取消 validation、tests、security 或 maintainability 基线。

#### 5.7 Acceptance Criteria

原文 Given–When–Then 模板：

```text
AC-001:
Given [starting condition],
When [user action or system event],
Then [expected result].

AC-002:
Given [edge case or failure condition],
When [action occurs],
Then [safe behavior or error response].
```

示例：valid task form 被 signed-in member submit 后，保存并显示；viewer 打开 task 时 edit controls hidden/disabled；network failure 时显示错误并保留输入。

> [!note] 测试即 Spec
> Acceptance criteria 不是实现后补充，而是把 requirement 转成可执行判断的桥；必须同时覆盖 happy path 和 failure path。

#### 5.8 Common Requirement Mistakes

| 错误 | 弱例 | 修正 |
|---|---|---|
| vague | dashboard should be nice | 定义显示什么、用户如何使用 |
| no actor | tasks can be deleted | 指定 role 与 condition |
| no boundary | users manage projects | 枚举每 role 的 allowed actions |
| no AC | users reset passwords | email flow、token expiry、failure |
| implementation leak | use modal with React state | 行为留 requirement，技术留 technical spec |

> [!question] 最安全习惯
> 两个人会不会对同一 requirement 作不同解释？会就重写。

#### 5.9 Requirement Template for AI-Assisted Development

原文 `requirements.md` starter template：

```markdown
# Requirements Document

Project name:
[Name of the project]

Problem statement:
[What problem this software solves]

Primary users:
- [Role 1]
- [Role 2]

Functional requirements:
REQ-F-001: [Actor] must be able to [action] [object] so that [outcome].
REQ-F-002: [Actor] must be able to [action] [object] so that [outcome].

Non-functional requirements:
REQ-NF-001: [Quality condition with measurable limit].
REQ-NF-002: [Security, reliability, usability, or performance expectation].

User roles and permissions:
- [Role]: [allowed actions] / [restricted actions]

Business rules:
BR-001: [Policy or product rule the system must enforce].
BR-002: [Another rule].

System constraints:
CON-001: [Technology, budget, time, environment, or integration limit].

Acceptance criteria:
AC-001:
Given [starting condition],
When [action happens],
Then [expected result].

Open questions:
- [Anything that must be clarified before design or coding begins].
```

> [!warning] Open questions 是 gate
> 未关闭的问题应显式阻塞 design/coding，不允许 Agent 用默认假设静默填充。

#### Practical Example: Writing Requirements for a Task Management App

```text
REQ-F-001: A team member must be able to create a task
with a title, description, due date, and status.

REQ-F-002: A project manager must be able to assign a task
to one team member.

REQ-NF-001: The task list must load within two seconds
for up to 500 tasks.

REQ-R-001: A viewer must not create, edit, assign, or delete tasks.

BR-001: A completed task cannot be edited unless it is reopened.

CON-001: The first version must support web use only.

AC-001: Given a signed-in team member,
when they submit a valid task form,
then the task is saved and displayed in the task list.
```

原文 Requirements Review Prompt：

```text
Act as a strict software requirements reviewer.
Review the requirements below for ambiguity, missing actors,
missing acceptance criteria, hidden implementation details,
and untestable language.
Return your response in three sections:
1. Problems found
2. Revised requirements
3. Questions that must be answered before design begins
Requirements:
[paste your requirements here]
```

> [!note] 数值与边界
> `two seconds`、`500 tasks`、`web only` 让 performance 与 scope 都可验收，也让 Agent 不会自行扩展 native mobile。

#### A Simple Requirement Writing Workflow

1. 从 Engineering Intent 的 problem statement 开始。
2. 先列 user roles，再列 features。
3. 用 actor/action/object/outcome 写 functional requirements。
4. 加可测 non-functional expectations。
5. business rules 与 implementation choice 分离。
6. 写 constraints，防 Agent 发明理想化方案。
7. 为重要 requirement 写 acceptance criteria。
8. 做 ambiguity review 后才进入 PRD。

> [!tip] 顺序的意义
> 先角色再功能，可减少权限补丁；先规则再实现，可减少代码成为“事实源”。

#### Requirement Quality Checklist

| Check | Question |
|---|---|
| Clear | 无需猜即可理解？ |
| Actor defined | 谁执行？ |
| Action defined | 精确发生什么？ |
| Bounded | 是否暗含额外 feature？ |
| Testable | 能否证明？ |
| Traceable | 能变成 task/test/code change？ |
| No implementation leak | 是否把 technical decision 留给 technical spec？ |

> [!warning] Coverage 不等于质量
> 每个功能都有一条 requirement 仍可能全部不可测；必须逐条过上述语义检查。

#### Key Takeaways

- functional 定义做什么；non-functional 定义做到多好。
- roles/permissions 与 business rules 都必须先于 implementation。
- acceptance criteria 把需求变为可测期望。

> [!note] 需求原子性
> 一条 requirement 应有单一 actor、可识别 action 和独立 proof；多个行为用“and”串联时要检查是否应拆分。

#### Review Questions

> [!question] 自测
> 1. `easy to use` 为什么不是强 requirement？
> 2. functional 与 non-functional 如何区分？
> 3. role/permission 为什么前置？
> 4. acceptance criteria 的目的是什么？
> 5. vague requirement 如何导致 Agent 解错问题？

#### Practical Exercises

1. 把 `Users should manage projects` 改为 specific/testable/role-based。
2. 为 appointment booking app 写 3 条 functional 与 3 条 non-functional。
3. 建 Admin/Staff/Customer 权限表。
4. 为一项需求写 2 条 Given–When–Then AC。

> [!tip] 练习验收
> 每条需求都应能独立生成 task 和 test，不依赖聊天中的补充解释。

#### In Summary

> [!abstract] 本章结论
> 清晰 requirements 阻止 vague prompt、hidden assumptions 和 incomplete feature；它是 PRD、technical design、task、test 和 code 的正式上游。

### 6 Building a Product Requirements Document

> [!abstract] 本章主线
> [[PRD]] 把分散 requirements 组织为产品协议，定义 problem、users、goals、scope、stories、flows、priority 和 metrics；它回答“产品为何/为谁/做什么”，但不决定 database、framework、endpoint、file structure。

#### 6.1 What a Product Requirements Document Does

| PRD 必答问题 | 含义 |
|---|---|
| Why build? | product goal / business reason |
| Who for? | users、roles、use cases |
| What include? | in-scope features/behaviors |
| What exclude? | 本版本不构建的 features |
| How experienced? | user stories + flows |
| How know success? | metrics + acceptance signals |

> [!warning] PRD/Tech Spec 边界
> PRD 禁止塞入 table schema、framework、endpoint 或目录。先批准产品方向，再进入 technical solution。

#### 6.2 Product Goals and Success Metrics

Goal 说明 outcome；metric 说明如何观察 outcome 是否发生。

| 强目标 | 原文指标 |
|---|---|
| 小团队在一处 create/assign/track daily work | `80%` 新用户在 `5 minutes` 内建首 task |
| AI-assisted KB 加速重复客服问题 | average first response time 降 `30%` |
| 管理者无需 spreadsheet 看关键数 | 一个 dashboard 看 `5 core metrics` |

原文格式：

```text
Product goal:
[This product helps] [target user] [achieve outcome]
[under important constraint or context].

Success metrics:
- Metric 1: [measurable user or business result]
- Metric 2: [quality or adoption signal]
- Metric 3: [failure or risk signal to monitor]
```

> [!warning] 只测采用率不够
> metrics 应同时含业务/用户结果、quality/adoption 和 failure/risk signal，避免“用得多但失败多”被误判成功。

#### 6.3 User Personas and Use Cases

Persona 回答 who，use case 回答想完成 what。最小字段：role、goal、frustration、main use cases、success condition。

原文 Prompt：

```text
You are helping me prepare a Product Requirements Document.
Project idea:
[paste the project idea]
Known requirements:
[paste the requirements]
Create 3 user personas. For each persona, include goal, frustration,
main use cases, and success condition.
Keep the wording simple and practical.
Do not invent technical implementation details.
```

> [!note] Persona 的工程价值
> 它不是营销画像；它为权限、流程、success criteria 提供具体 actor，并阻止 Agent 把“所有用户”当同一种角色。

#### 6.4 Feature Scope

| Feature | In-scope behavior | Why now |
|---|---|---|
| Task creation | title/description/status/due date | 无法捕获 work 就无产品价值 |
| Task list | 看 assigned/created tasks | 当前工作需要统一入口 |
| Basic assignment | manager assign 一位成员 | 团队工作需要 ownership |
| Status update | pending/in progress/complete | progress tracking 是核心 |

> [!question] Scope Control
> 每个 feature 能否用一句话解释“为什么必须在这个版本”？不能就移到 later。

#### 6.5 Out-of-Scope Features

Out-of-scope 需写明 exclusion reason 和 future status：永久排除、延后还是等待信息。

| Item | Reason | Future status |
|---|---|---|
| real-time chat | v1 聚焦 task tracking | possible later |
| mobile app | web-only 降复杂度 | web 稳定后 |
| advanced reports | basic status 已足够 | 有具体用户需求后 |
| multiple assignees | v1 单一 ownership 更简单 | 实测团队流后重审 |

> [!warning] 非范围也是 Spec
> 不写 out-of-scope，Agent 的“帮助性”会把 plausible features 当隐含需求。

#### 6.6 User Stories

原文格式：

```text
US-001:
As a [specific user role],
I want [one clear capability],
so that [specific benefit].

Acceptance link:
This story supports requirement [REQ-ID]
and will later produce task [TASK-ID] and test [TEST-ID].
```

> [!note] Story 不等于 Task
> Story 从用户视角描述单一 outcome；task 是工程实现单元。用 acceptance link 把二者连接而不混为一谈。

#### 6.7 User Flows

每个 flow 至少包括 start、action、input、system response、success path、failure path。

```text
Flow: Create a task
Start: Team member opens the task dashboard.
Action: Team member selects Add Task.
Input: title, description, due date, status.
System response: validate required fields.
Success: save and show in task list.
Failure: if title missing, show clear error and keep typed values.
```

> [!warning] 只画 happy path
> 用户会漏字段、失去网络、没有权限；flow 没有 failure path，后续 UI/API/error spec 就会遗漏状态。

#### 6.8 Prioritizing Features

| Priority | 判定 | 示例 |
|---|---|---|
| Must-have | 缺少则首个有用版本失败 | create/view tasks |
| Should-have | 重要，但仍可测试核心想法 | status filter |
| Could-have | 时间允许再做 | labels |
| Later | v1 不需要 | advanced analytics / chat |

> [!question] Prioritization Test
> 缺少该 feature 时，仍能否测试 main product idea？能则通常不是 Must-have。

#### 6.9 Product Requirements Document Template

原文 `prd.md` starter template：

```markdown
# Product Requirements Document

Product name:
[Name of the product]

1. Product summary
[Explain the product in 3 to 5 sentences.]

2. Problem statement
[What problem are you solving and why does it matter?]

3. Product goal
[This product helps] [target user] [achieve outcome].

4. Success metrics
- [Metric 1]
- [Metric 2]
- [Metric 3]

5. Primary users
Persona 1:
- Role:
- Goal:
- Frustration:
- Main use cases:
- Success condition:

6. Feature scope
In scope for this version:
- [Feature 1 and reason]
- [Feature 2 and reason]
- [Feature 3 and reason]

7. Out of scope
Not included in this version:
- [Feature or capability and reason]
- [Feature or capability and reason]

8. User stories
US-001: As a [role], I want [capability], so that [benefit].
US-002: As a [role], I want [capability], so that [benefit].

9. User flows
Flow name:
- Start:
- Action:
- System response:
- Success path:
- Failure path:

10. Feature priorities
Must-have:
- [Feature]
Should-have:
- [Feature]
Could-have:
- [Feature]
Later:
- [Feature]

11. Open questions
- [Question that must be answered before technical design]

12. Links to requirements
- Supports REQ-F-001
- Supports REQ-NF-001
- Supports BR-001
```

> [!note] PRD 仍须 traceable
> `Links to requirements` 防止 PRD 自行发明 product behavior，也为 technical spec 提供上游 ID。

#### 6.10 Practical Example: Writing a PRD for a SaaS Application

| Section | Task SaaS 示例 |
|---|---|
| Summary | 小咨询团队共享的 web task tool |
| Problem | chats/notebooks/sheets 分散，造成 missed deadlines 与 unclear owner |
| Goal | 无复杂 PM setup 即 capture/assign/track |
| Metrics | 5 分钟内首 task；manager 看 overdue；500 tasks 时 2 秒加载 |
| Users | Owner/PM/team member/viewer |
| Must | create/list/assign/status/basic permissions |
| Out | mobile/chat/advanced reports/multi-assignee |

原文 PRD Review Prompt：

```text
Act as a strict product requirements reviewer.
Review the PRD below for unclear goals, missing users, weak success metrics,
bloated scope, missing out-of-scope decisions, vague user stories,
and missing user flows.
Return your response in four sections:
1. Problems found
2. Suggested improvements
3. Missing questions
4. Revised compact PRD
PRD:
[paste your PRD here]
```

> [!warning] Revised PRD 不能掩盖问题
> 先列 Problems 与 Missing questions，再生成 revision；否则 AI 可能静默补全未获批准的产品决策。

##### A Simple PRD Writing Workflow

1. 从 `requirements.md` 开始。
2. 普通语言写 3–5 句 summary。
3. 先定一个 main goal，再列 feature。
4. 加 2–3 个可观察 metrics。
5. 写 personas/use cases。
6. 分离 in/out scope。
7. 为重要 outcome 写 stories。
8. 为 Must-have 写 success/failure flows。
9. 排 priority 后才进入 technical spec。

> [!tip] 产品 Gate
> PRD 不是 feature dump；它必须能解释每个 Must-have 如何服务 goal 和 metric。

##### PRD Quality Checklist

- [ ] 一句话解释 product outcome。
- [ ] primary users/goals 已知。
- [ ] metrics 可判断是否有效。
- [ ] in/out scope 都明确。
- [ ] 核心 features 有 user stories。
- [ ] flows 从 start 覆盖 success/failure。
- [ ] technical designer 无需猜 product direction。

> [!warning] Ready for technical spec
> 只要 user flow、scope 或 success metric 仍含歧义，就不应进入 architecture。

##### Key Takeaways

- PRD 桥接 clear requirements 与 technical design。
- user story 解释价值，user flow 解释路径。
- out-of-scope 与 priority 保护第一有用版本。

> [!note] 三层关系
> Requirement 定义必须行为；PRD 解释产品价值与体验；Technical Spec 决定实现结构。

##### Review Questions

> [!question] 自测
> 1. PRD 在 Spec workflow 中做什么？
> 2. 为什么避免 technical details？
> 3. goal 与 metric 有何不同？
> 4. out-of-scope 为什么要书面化？
> 5. story 与 flow 有何不同？

##### Practical Exercises

为 appointment booking app 写：1 个 goal、3 个 metrics、customer/staff 两 personas、5 个 in/5 个 out feature、1 个 booking story、1 条含 failure 的 flow。

> [!tip] 验收标准
> 练习 PRD 应能直接交给架构设计者，不需要额外解释产品到底要做什么。

##### In Summary

> [!abstract] 本章结论
> PRD 是产品方向的 source of truth；技术设计开始前，目标、用户、scope、体验、优先级和成功信号必须已经对齐。

### 7 Creating Technical Specifications

> [!abstract] 本章主线
> Technical Spec 把 product direction 变为 build direction，预先固定 system boundary、architecture、frontend/backend、database、API、安全、性能和错误契约，使 [[Agent|AI Agent]] 不必也不允许自行发明这些决策。

#### 7.1 What a Technical Specification Must Explain

| 问题 | Tech Spec 定义 |
|---|---|
| What system? | purpose/users/boundaries/capabilities |
| How organized? | style/layers/components/data flow |
| User interacts with? | screens/forms/states/validation |
| Behind scenes? | services/workflows/permissions/jobs/integrations |
| Data stored? | entities/relations/constraints/indexes/retention |
| Parts communicate? | endpoint/request/response/status |
| Quality protected? | security/performance/reliability/errors |

> [!warning] Tech Spec 不是代码清单
> 它提供足以生成 tasks/tests 的 design decisions；PRD 说产品要什么，Tech Spec 说系统如何一致、安全地支撑它。

#### 7.2 System Overview

原文 mini-template：

```text
System name:
[Name]

Purpose:
[One or two sentences describing what the system does technically]

Primary users:
- [Role 1]
- [Role 2]

Core capabilities:
- [Capability 1]
- [Capability 2]

System boundary:
This system includes [included areas].
This system does not include [excluded areas].

External dependencies:
- [Dependency 1]
- [Dependency 2]

Assumptions:
- [Assumption 1]
- [Assumption 2]
```

> [!note] Boundary 的控制作用
> 明确 inside/outside，防 Agent 因“看起来合理”而扩展系统；assumptions 则把尚未验证的前提暴露给 review。

#### 7.3 Architecture Overview

| Item | 记录内容 |
|---|---|
| Style | simple web app / modular monolith / client-server / service-based |
| Components | frontend/backend/db/worker/external/AI layer |
| Responsibility | 每部分 owns 与 must not own |
| Data flow | user action 到 response |
| State ownership | 关键 state 存储/更新位置 |
| Trade-offs | 为什么对当前版本可接受 |

原文 Explore Architecture Options Prompt：

```text
You are helping me write a Technical Specification.
Product Requirements Document:
[paste the PRD]
Suggest 2 simple architecture options for this project.
For each option, explain:
1. Main components
2. Data flow
3. Advantages
4. Risks
5. Which option is better for a beginner-friendly first version
Do not write code yet.
Do not add features outside the PRD.
```

> [!info] 原书图表索引：Figure 7.2
> 架构价值是明确责任和数据流，不是术语复杂度；比较两个 option 后应把选择理由转为 [[ADR]]。

#### 7.4 Frontend Requirements

必须规定 screens/pages、components、fields、UI states、actions、accessibility basics。

原文示例：

```text
Screen: Create Task
Purpose: Allow a signed-in team member to create a new task.
Fields:
- Title: required, text, maximum 120 characters
- Description: optional, text area
- Due date: optional, date input
- Assignee: required, selected from workspace members
States:
- Loading: show saving indicator
- Success: return to task list and show the new task
- Error: explain what failed and keep the user input on screen
```

> [!warning] Screen ≠ 静态视觉
> loading/empty/error/success/disabled/permission-denied 都是前端行为 Spec；只写正常页面会把失败体验留给 AI 猜。

#### 7.5 Backend Requirements

- backend 重复执行 validation/authorization，不能信任 frontend。
- business logic 例：无 title 的 task 不可 complete。
- authorization：只有 workspace member 看其 tasks。
- service layer：task creation 集中在 task service，不散落 routes。
- job：daily reminder 与同步 request 分离。
- integration：task create 成功后才 call email service。

> [!note] Backend Discipline
> 先用 plain language 写 rule，再让每条 rule 生成 task、test、code；可追踪性比直接写 handler 更重要。

#### 7.6 Database Requirements

原文 Entity 示例：

```text
Entity: Task
Purpose: Stores a unit of work inside a project.
Fields:
- id: unique task identifier
- project_id: required, links task to project
- title: required, max 120 characters
- description: optional
- status: pending, in_progress, completed
- assignee_id: optional, links task to user
- due_date: optional
- created_at: required timestamp
Relationship:
One project can have many tasks.
One user can be assigned many tasks.
```

还需定义 constraints、frequent filter/search indexes、retention/deletion。

> [!warning] Schema 不只是 fields
> 不写 relationship、constraint 和 delete rule，Agent 可能生成能插入但不能维护一致性的数据库。

#### 7.7 API Requirements

每 endpoint 必须含 method/path/purpose/auth/request/success/errors/validation。

原文 contract：

```http
POST /api/tasks
Purpose: Create a new task.
Auth: Required
Request:
{
  "project_id": "string",
  "title": "string",
  "description": "string",
  "due_date": "YYYY-MM-DD",
  "assignee_id": "string"
}
Success response: 201 Created
Error responses: 400, 401, 403, 404
```

> [!note] [[契约测试]]入口
> API contract 不仅指导实现，也可直接派生 request validation、status code 和 response shape tests。

#### 7.8 Security Requirements

| Area | 要求 |
|---|---|
| Authentication | private project data 前必须 sign in |
| Authorization | 仅访问所属 workspace tasks |
| Input validation | 所有 user input backend 校验后才存储 |
| Sensitive data | password 不明文存储 |
| Secrets | API key/token 不进 source/example |
| Safe errors | 用户错误不泄露 stack/private data |

> [!warning] “secure”不可测
> 把安全拆成认证、授权、输入、敏感数据、secrets 和 error disclosure 六类，分别写 testable behavior。

#### 7.9 Performance Requirements

- dashboard：up to `1,000 tasks` 时 `within 2 seconds`。
- common filters search：`within 1 second`。
- first version：单 workspace `50 active users` 无 visible slowdown。

> [!tip] 当前版本预算
> 目标必须匹配 v1 规模；过早 enterprise optimization 会增加复杂性，却不提高当前产品验证质量。

#### 7.10 Error Handling Requirements

| Situation | Expected behavior |
|---|---|
| required field missing | reject + 指出字段 + 保留输入 |
| unauthenticated | `401` + sign-in |
| unauthorized | `403` + 安全说明 |
| resource missing | `404` safe message |
| external failure | 安全时 retry，否则 temporary failure |
| unexpected server error | 通用用户消息 + internal detailed log |

> [!note] 双通道错误
> 对用户清楚但不泄密；对内部日志足够诊断。二者不能用同一详细度。

#### 7.11 Technical Specification Template

原文 10 部分模板：

```text
1. System Overview:
   name; purpose; users; capabilities; boundaries; dependencies; assumptions.
2. Architecture Overview:
   style; components; responsibilities; data flow; trade-offs.
3. Frontend Requirements:
   screens; components; forms; validation; UI states; accessibility basics.
4. Backend Requirements:
   services; business rules; authorization rules; validation; jobs; integrations.
5. Database Requirements:
   entities; fields; relationships; constraints; indexes; retention/deletion rules.
6. API Requirements:
   endpoint; method; path; purpose; auth rule; request; success response; errors.
7. Security Requirements:
   authentication; authorization; input validation; sensitive data; secrets; safe errors.
8. Performance Requirements:
   expected users/data size; response targets; search targets; known limits.
9. Error Handling Requirements:
   user messages; internal logging; retry rules; fallback behavior.
10. Open Questions:
   question; decision owner; whether it must be answered before implementation.
```

> [!warning] Open Question 要有 owner/gate
> 只列问题而无 owner 和 before-implementation 标记，会让 unresolved decision 在 task 中变成临时假设。

#### Practical Example: Technical Spec for a Task Creation Feature

| Area | Decision |
|---|---|
| Frontend | title/description/assignee/due date/save screen |
| Backend | validate + membership check + task service create |
| DB | task 属于 one project，可 assign one user |
| API | `POST /api/tasks` → `201` |
| Security | signed-in project members only |
| Performance | normal use `within 1 second` |
| Errors | missing title `400`; unauthorized `403`; project missing `404` |

原文 Draft Tech Spec Prompt：

```text
You are helping me create a Technical Specification.
Use this PRD:
[paste PRD]
Create a concise Technical Specification with these sections:
1. System Overview
2. Architecture Overview
3. Frontend Requirements
4. Backend Requirements
5. Database Requirements
6. API Requirements
7. Security Requirements
8. Performance Requirements
9. Error Handling Requirements
10. Open Questions
Rules:
- Do not write implementation code yet.
- Do not add features outside the PRD.
- Use beginner-friendly language.
- Make each decision clear enough to become tasks and tests later.
```

> [!question] 可执行性检查
> 每项 technical decision 能否至少派生一个 task 和一个 test？不能则仍是模糊描述。

#### Chapter Checklist

- [ ] 能区分 PRD 与 Tech Spec。
- [ ] overview 含 boundaries/assumptions。
- [ ] architecture 明确 components/responsibilities/data flow。
- [ ] frontend/backend/database/API 需求具体。
- [ ] security/performance/error 在 coding 前定义。

> [!warning] 缺一不可
> 有 endpoint 没 auth/error，或有 schema 没 constraint/delete rule，都不是完整 build direction。

#### Key Takeaways

- Tech Spec 定义 architecture/data/API/security/performance/errors，减少 AI guessing。
- 清晰决策优于复杂术语。
- 每个重要决策必须能连接 task 与 test。

> [!note] Spec 层次
> Intent 定方向，Requirement 定行为，PRD 定产品，Tech Spec 定系统结构，Task 定下一动作。

#### Review Questions

> [!question] 自测
> 1. PRD 与 Tech Spec 主差异？
> 2. 为什么先定 system boundary？
> 3. API requirement 必含什么？
> 4. 为什么 security/error 前置？
> 5. Tech Spec 如何控制 coding agent？

#### Practical Exercises

1. 为小 app 写一段 system overview。
2. 列 v1 frontend screens。
3. 定义一个 entity 的 fields/relations/constraints。
4. 写 method/path/purpose/request/response/errors endpoint。
5. 各写 3 条 security 与 error requirements。

> [!tip] 验收
> 练习结果应足以让另一人拆 task，不得要求其猜字段、权限或错误语义。

#### In Summary

> [!abstract] 本章结论
> Technical Spec 是从产品批准到受控实现的桥；它把高风险隐含决策提前变成可评审、可测试的明确契约。

### 8 Designing Software Architecture with AI Support

> [!abstract] 本章主线
> Architecture 在代码前规定 responsibility、communication、separation 和 Agent rule。AI 可比较 option、发现风险，但不得静默替团队做架构决策；重要取舍要写入 [[ADR]]。

#### Learning Objectives

- 按项目规模、团队、变更、运维、安全选择架构，而非追潮流。
- 明确 components 的 owns / must not do。
- 用 architecture diagram 和 ADR 把设计变为可复用上下文。

> [!question] 初学者心法
> 怎样组织系统，才能在以后 build、test、change、trust？这比“哪个架构最先进”更重要。

#### 8.1 Why Architecture Should Not Be Left to Guesswork

无架构时 Agent 容易把 business rule 放 UI、DB logic 混进 screen、重复 validation、按便利生长文件。

| Random AI coding | Spec-driven architecture |
|---|---|
| 边写边决定结构 | 开工前定义结构 |
| 文件按便利增长 | 按 responsibility 组织 |
| 规则散落 | 规则进入可预测 module/layer |
| dependency 不清导致改动高风险 | visible boundaries 支撑安全变更 |

> [!warning] Working ≠ well-architected
> “当前能跑”不能证明职责正确；结构缺陷通常在第二次变更、测试隔离或安全审查时才暴露。

#### 8.2 Choosing the Right Architecture Style

决策问题：v1 多大、几人开发、feature 变化频率、能承担多少 deployment complexity、哪些资产需强边界。

原文 Prompt box 8.1：

```text
Given this project summary, compare three architecture options:
monolith, modular monolith, and microservices.
For each option, explain the benefits, risks, complexity level,
and when I should avoid it.
Do not choose for me until you have compared the trade-offs.
```

> [!tip] 足够结构原则
> 选择匹配当前 project size、team skill、expected growth、operational capacity 的最简单架构。

#### 8.3 Monoliths, Modular Monoliths, and Microservices

| Style | Best use | Cost/Warning |
|---|---|---|
| Monolith | small tools/MVP/internal/simple products | 单部署简单，但内部职责可混乱 |
| Modular monolith | early SaaS/dashboard/business systems | 单部署 + 清晰 modules；需纪律守边界 |
| Microservices | 独立团队/scale/ownership 真实需要 | network、coordination、monitoring、deploy、failure points 增加 |

> [!note] 默认倾向
> 严肃但早期的 SaaS 多数优先 modular monolith：获得结构，不提前背负 distributed operations。

#### 8.4 Designing Components and Boundaries

边界三问：**owns what / needs what / forbidden what**。

| Component | Owns | Must not do |
|---|---|---|
| UI | screens/forms/display states/actions | DB query 或秘密 business rules |
| API layer | routes/request validation/response formatting | 在 route handler 藏复杂 domain logic |
| Domain module | business rules/core decisions | 依赖 screen layout |
| Data layer | DB access/query/persistence | 决定 user-facing business behavior |

> [!warning] 隐性耦合
> 若无法判断一段 code 属于 boundary 内还是外，这个 boundary 就不可执行；Agent 会快速把所有部件直接相连。

#### 8.5 Creating Architecture Diagrams

Diagram 最小元素：box=component/module/service/DB/external，arrow=dependency/communication，boundary line=责任分界，short label=purpose。

> [!info] 原书图表索引：Figure 8.3
> 原图用简单 SaaS components 和 arrows 表达边界。结论是 diagram 的价值在可理解和可评审，不在视觉复杂度；黑白打印也应可读。

#### 8.6 Using AI to Explore Architecture Options

给 AI：project goal、user roles、feature list、data needs、constraints；要求返回 options、security/permission concerns、module boundaries、DB/integration concerns、trade-offs/risks。

原文 architecture reviewer Prompt：

```text
Review the architecture below.
Identify missing components, unclear boundaries, security risks,
performance risks, and places where business logic may become scattered.
Explain your reasoning in beginner-friendly language.
Do not rewrite the architecture until you have listed the issues.
```

> [!warning] 先诊断后重写
> 直接让 AI “improve architecture”会把原决策与模型新决策混合；必须先列 issues 和 reasoning，再由人批准变化。

#### 8.7 Comparing Architecture Trade-Offs

| Option | Strength | Cost | Choose when |
|---|---|---|---|
| simple monolith | fast/easy run | 无内部结构会混乱 | very small app |
| modular monolith | balance + simple deployment | 需守 module discipline | most early SaaS/business apps |
| microservices | independent scaling/ownership | infra + coordination | scale/team structure 明确要求 |

> [!note] Trade-off 写法
> 不只写“best”，还要写为什么适配当前项目、接受了什么风险、何时需要重审。

#### 8.8 Writing Architecture Decision Records

ADR 字段：title、status（Proposed/Accepted/Replaced/Rejected）、context、options、decision、consequences。

##### Architecture Decision Record Template

```text
ADR-001: [Decision Title]
Status: Proposed | Accepted | Replaced | Rejected

Context:
[Explain the problem, project constraints, and why a decision is needed.]

Options Considered:
1. [Option A] - [Benefit and cost]
2. [Option B] - [Benefit and cost]
3. [Option C] - [Benefit and cost]

Decision:
[State the selected option clearly.]

Reason:
[Explain why this option fits the current project.]

Consequences:
- [Positive consequence]
- [Trade-off or limitation]
- [Rule the AI assistant must follow during implementation]
```

原文 Prompt box 8.3：

```text
Using the project requirements and technical specification below,
draft an Architecture Decision Record for the architecture style.
Include context, options considered, decision, reason, consequences,
and implementation rules for the AI assistant.
```

> [!note] ADR 是 durable instruction
> 把 ADR 注入 context 后，无需每轮重复解释；`Consequences` 中要明确 Agent implementation rules。

#### 8.9 Practical Example: Designing a SaaS Application Architecture

| Area | 决策 |
|---|---|
| Style | modular monolith |
| Frontend | dashboard/projects/tasks/members/settings |
| Backend modules | auth/projects/tasks/members/notifications/reporting |
| DB | users/teams/projects/tasks/assignments/comments/audit events |
| Security | owner/admin/member/viewer RBAC |
| Performance | task lists/activity logs pagination |
| Errors | clear validation + unexpected failure logs |

##### Example ADR

```text
ADR-001: Use a Modular Monolith for the SaaS Task App
Status: Accepted

Context:
The first version must support projects, tasks, roles, and team collaboration.
The system needs clear organization, but the team does not need separate
deployments for each feature yet.

Options Considered:
1. Simple monolith - fast, but risks mixing responsibilities.
2. Modular monolith - one deployment with clear internal boundaries.
3. Microservices - flexible, but too complex for the first version.

Decision:
Use a modular monolith.

Reason:
This gives the project enough structure for long-term growth while keeping
development, testing, and deployment simple.

Consequences:
- Each feature area must live inside a named module.
- Route handlers must not contain complex business rules.
- The AI assistant must place business logic in domain modules,
  not inside UI components.
```

> [!warning] ADR 必须影响实现
> 若 decision 没有可执行 consequences，Agent 无法据此放置代码，ADR 就退化成历史说明。

#### Chapter Checklist

- [ ] 架构基于真实 needs。
- [ ] components 与 owns 明确。
- [ ] 每 component 的 must-not-do 明确。
- [ ] 已比较 trade-offs。
- [ ] 主决策至少一份 ADR。
- [ ] 有 Agent 可执行的 implementation rules。

> [!question] 边界测试
> 给出一段 route handler 中的 business rule，你能否明确指出应移动到哪个 module，以及依据哪条 ADR consequence？

#### Key Takeaways

- architecture 给代码生成前的 shape。
- modular monolith 常是早期严肃项目的平衡点。
- diagram 要简单；AI 比较，human 决策；ADR 保存原因。

> [!note] 考点
> 架构是 constraints 的集合，而非 box 数量；最有价值的句子常是“must not do”。

#### Review Questions

> [!question] 自测
> 1. working code 为什么不等于好架构？
> 2. monolith 何时优于 microservices？
> 3. modular monolith 为何适合 early SaaS？
> 4. 为什么 Agent 前要先定 boundaries？
> 5. ADR 必含哪些内容？

#### Practical Exercises

为 booking app：选择 style 并说明原因；列 5 个 components 与 owns；写 ADR；用 boxes/arrows 作 text diagram。

> [!tip] 验收
> diagram、ADR 和 component table 三者必须一致，不能各说各话。

#### In Summary

> [!abstract] 本章结论
> 合适 architecture 不是最高级，而是能清楚划分责任、适配当前运维能力、并为 Agent 提供可执行边界的结构。

### 9 Data Models, APIs, and Integration Specs

> [!warning] 原文标题噪声
> 章首有一个仅由下划线组成的 `H2`，是 EPUB 版式分隔，不含知识文本；不将其伪造为章节内容。

#### Learning Objectives

> [!abstract] 本章主线
> Data design 定义软件要记住和保护什么；API contract 定义如何读写；validation、integration failure 和 versioning 保证这些契约可持续。先设计 meaning，再落 schema/code。

#### 9.1 Why Data Design Matters Early

| 弱起点 | Spec-driven 起点 |
|---|---|
| “Build project management features.” | 明确 users/projects/tasks/roles/assignments/status changes |
| coding 时 AI 发明 fields | implementation 前定义 fields |
| bug 后补 validation | endpoint 前写 rules |
| response 各自不同 | 统一 contract |

> [!warning] Convenience schema
> 未先建 data model，AI 会按当前 handler 的便利建表，导致 duplicate data、missing relationships、weak validation 和难测 API。

#### 9.2 Entity Modeling

Entity model 先回答 objects/details/relations/invariants，例如 Task 有 title/status/due date/project，Project has many Tasks，Task cannot exist without Project。

原文 Prompt box 9.1：

```text
Using the requirements below, list the main entities this system must store.
For each entity, identify important fields, relationships, and business rules.
Do not create database tables yet.
Focus only on meaning and relationships.
```

> [!note] Model ≠ Schema
> entity modeling 定义业务 meaning；database schema 才决定 table/type/key。先表述不变量，再选择存储表达。

#### 9.3 Database Schema Planning

| Item | 示例 |
|---|---|
| Primary key | `users.id` |
| Foreign key | `tasks.project_id` |
| Unique | `users.email` |
| Index | `tasks(project_id)` |
| Status | `todo/doing/done` controlled value |

> [!warning] 双层保护
> schema 应使 invalid data 更难存储，不能只依赖 application code；同时 app 层仍需给用户可理解的 validation error。

#### 9.4 API Endpoint Specification

原文 endpoint 示例：

```text
Method and path: POST /api/v1/projects/{project_id}/tasks
Purpose: Create a new task inside a project.
Permission: Only project members with write access.
Request body: title, description, assignee_id, due_date
Success: 201 Created with the new task object.
Errors: 400 validation, 403 forbidden, 404 project not found.
```

> [!note] Endpoint 原子契约
> Method/path/purpose/permission/request/success/errors 任一缺失，frontend、backend 和 tests 就会各自填空。

#### 9.5 Request and Response Contracts

Contract 精确固定进出 shape，使 frontend/backend/tests/Agent 共享同一个接口事实源。

##### Example Request Contract

```http
POST /api/v1/projects/{project_id}/tasks
Content-Type: application/json

{
  "title": "Prepare launch checklist",
  "description": "Confirm release tasks before deployment.",
  "assignee_id": "user_102",
  "due_date": "2026-07-15"
}
```

##### Example Success Response Contract

```http
201 Created

{
  "id": "task_501",
  "project_id": "project_200",
  "title": "Prepare launch checklist",
  "status": "todo",
  "assignee_id": "user_102",
  "due_date": "2026-07-15",
  "created_at": "2026-06-26T10:15:00Z"
}
```

##### Example Error Response Contract

```http
400 Bad Request

{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The task title is required.",
    "field": "title"
  }
}
```

> [!warning] 示例值也是 Spec
> 日期、ID、status、error envelope 都应与 schema/validation 一致；示例过期会反向误导 Agent。

#### 9.6 Validation Rules

| Rule type | 示例 |
|---|---|
| Required | title required |
| Length | title `3–120` chars |
| Allowed value | `todo/doing/blocked/done` |
| Relationship | assignee 必须属于 project |
| Permission | write access 才能 create |
| Date | due date 不早于 project start |

原文 Prompt box 9.2：

```text
Review the API endpoint below.
List all validation rules that should exist before data is saved.
Group them into required fields, allowed values, relationship rules,
permission rules, and error responses.
Do not write code yet.
```

> [!note] Validation timing
> 所有 validation 必须在 save 前；尤其 relationship/permission 不是 field schema 能独立完成的检查。

#### 9.7 External Service Integration

Integration Spec 需写 provider、purpose、data sent、data received、failure behavior、security rule。外部服务会失败、变更、rate-limit、返回异常数据。

> [!warning] Secrets boundary
> 不把 secret 暴露给 frontend，不明文存 token；还要明确 timeout、retry/queue、logging 和 idempotency（若上下文需要）。

#### 9.8 Versioning and Compatibility

| Change | Compatibility |
|---|---|
| add optional field | usually safe |
| rename field | breaking |
| remove field | breaking |
| change data type | breaking |
| add endpoint | usually safe |

推荐 path version：`/api/v1/tasks`，破坏性 contract 变化引入 `/api/v2/tasks`。

原文 Prompt box 9.3：

```text
Review this API change and tell me whether it is backward compatible.
Identify any frontend, test, documentation, or integration updates
that may be needed.
If it is a breaking change, suggest a safer versioning strategy.
```

> [!warning] 变更传播
> API 改动不仅更新 backend；还要枚举 frontend、tests、docs、external integrations，正是 [[变更影响分析]] 的输入。

#### 9.9 Practical Example: Designing a User, Project, and Task API

##### Step 1: Define the Entities

| Entity | Purpose | Key fields |
|---|---|---|
| User | 系统使用者 | id/name/email/role/created_at |
| Project | 按目标聚合 tasks | id/owner_id/name/status/created_at |
| Task | project 内工作 | id/project_id/title/status/assignee_id/due_date |

##### Step 2: Draft the Database Schema

```text
users
- id: string, primary key
- name: string, required
- email: string, required, unique
- role: string, required
- created_at: datetime, required

projects
- id: string, primary key
- owner_id: string, foreign key to users.id
- name: string, required
- status: string, required
- created_at: datetime, required

tasks
- id: string, primary key
- project_id: string, foreign key to projects.id
- title: string, required
- status: string, required
- assignee_id: string, optional foreign key to users.id
- due_date: date, optional
- created_at: datetime, required
```

##### Step 3: Specify the Endpoints

| Endpoint | Purpose | Main validation |
|---|---|---|
| `GET /api/v1/projects` | 当前用户可见 projects | authenticated |
| `POST /api/v1/projects` | create project | name required + owner 内 unique |
| `GET /api/v1/projects/{id}/tasks` | list project tasks | project member |
| `POST /api/v1/projects/{id}/tasks` | create task | title + assignee in project |
| `PATCH /api/v1/tasks/{id}/status` | update status | allowed value |

##### Step 4: Write the Contract Rules

- success response shape 可预测；
- error 统一 `code/message/optional field`；
- 每个 project/task endpoint 返回前检查 access；
- save 前 validation；
- create/status-change 记录 audit trail。

> [!note] Contract consistency
> 统一 envelope 与 access check 可生成横切 [[契约测试]]，避免每个 endpoint 单独发明规则。

##### Technical Specification Template: Data, API, and Integration

```text
1. Feature Name:
[Name of the feature or module]

2. Entities:
- [Entity name]: [Purpose]
- Key fields: [Field list]
- Relationships: [How it connects to other entities]

3. Database Rules:
- Primary keys:
- Foreign keys:
- Unique constraints:
- Required indexes:
- Deletion behavior:

4. API Endpoints:
- Method and path:
- Purpose:
- Permission:
- Request body:
- Success response:
- Error responses:

5. Validation Rules:
- Required fields:
- Allowed values:
- Relationship checks:
- Permission checks:

6. Integration Rules:
- External service:
- Data sent:
- Data received:
- Failure behavior:
- Security requirements:

7. Versioning Rules:
- Current version:
- Breaking-change policy:
- Compatibility notes:
```

> [!warning] 模板的 deletion behavior
> 很多 AI schema 草稿遗漏 cascade/restrict/archive；删除规则必须在 implementation 前决策。

#### Chapter Checklist

- [ ] core entities/relations 清晰。
- [ ] fields/keys/constraints/indexes/deletion 已规划。
- [ ] endpoint specs 先于代码。
- [ ] request/success/error contracts 完整。
- [ ] save 前 validation。
- [ ] integration failure/security 已写。
- [ ] contract 改动前已评估 versioning。

> [!question] 一致性自测
> `status` 在 entity、DB、request、response、validation、tests 中允许值是否完全一致？

#### Key Takeaways

- data model 定 meaning，schema 定 storage，API contract 定 communication。
- validation 阻止坏数据，versioning 阻止改变破坏既有调用方。
- request/response contract 对齐 frontend/backend/tests/Agent。

> [!note] 数据 Spec 主线
> remember → relate → constrain → expose → validate → integrate → evolve。

#### Review Questions

> [!question] 自测
> 1. 为什么 data 先于 implementation？
> 2. entity model 与 schema 差异？
> 3. endpoint spec 必含什么？
> 4. request/response contracts 为什么重要？
> 5. 什么构成 breaking change？

#### Practical Exercises

选 app 列 5 entities；关系表；3 endpoint specs；一个 request/success/error contract；validation 与 versioning risks。

> [!tip] 验收
> 任一字段都应能追到 business meaning，任一 error 都应有稳定 machine code 与安全 human message。

#### In Summary

> [!abstract] 本章结论
> Data、API、integration specs 把 architecture 变成可构建契约；字段、关系、校验、失败和兼容性先确定，Agent 才能稳定实现。

### 10 Requirements Traceability from Spec to Code

> [!warning] 原文标题噪声
> 章首下划线 `H2` 仅为版式分隔，无知识文本。

#### Learning Objectives

> [!abstract] 本章主线
> [[需求可追踪性]] 是证据链：`Requirement → Design Decision → Task → Test → Code → Review status`。它用空白 link 暴露漏设计、漏任务、漏测试、漏实现与未批准代码。

#### 10.1 What Requirements Traceability Means

| Item | 回答的问题 |
|---|---|
| Requirement | 系统必须做什么 |
| Design decision | 如何支撑 |
| Task | 哪项工作要完成 |
| Test | 如何验证 |
| Code reference | 实现在哪里 |
| Review status | 链是否完整且批准 |

> [!note] Beginner mental model
> Requirement 是 promise；traceability 证明 promise 没在 build 过程中消失。

#### 10.2 Why Traceability Matters in AI-Generated Software

| AI 风险 | Traceability response |
|---|---|
| 做了相关但错误的 feature | task 是否精确链接 requirement |
| 跳 edge case | acceptance criteria 是否生成 test |
| basic tests 过但违 business rule | rule 是否有 test links |
| 静默改 architecture | code 是否遵循 design decision |

> [!warning] AI Control Point
> 未连接 task 和 test 的 requirement，不应授权 Agent “just build”；task 规定动作，test 规定可接受证据。

#### 10.3 Linking Requirements to Design Decisions

```text
Requirement ID: REQ-AUTH-001
Requirement: A registered user must be able to sign in with an email and password.

Design Decision ID: DD-AUTH-001
Decision: Use server-side authentication with hashed passwords
and a short-lived session token.
```

> [!question] Practical Check
> 该 requirement 是否有多种实现方式？若有，就在 tasks 前记录 chosen direction，减少 Agent 的危险自由度。

#### 10.4 Linking Design Decisions to Tasks

| Weak | Better |
|---|---|
| Build login. | 建 `POST /auth/login`，接收 email/password、validate、verify hash、success return token |
| Add errors. | invalid credentials 返回 generic error，不泄露 email 是否存在 |
| Make sessions work. | 实现 expiration 并 reject expired token |

> [!note] Agent-friendly task
> 短不等于小；只有目标、输入、边界与 proof 均单一，才是真正可控的 task。

#### 10.5 Linking Tasks to Tests

| Task | Linked test |
|---|---|
| `TASK-AUTH-01` validate body | missing email/password → `400` |
| `TASK-AUTH-02` verify hash + token | valid credentials → token |
| `TASK-AUTH-03` safe failure | invalid → generic error |
| `TASK-AUTH-04` expiry | expired token → unauthorized |

> [!warning] 无 Test 的 Task
> 可能产出代码，但没有清晰证据证明满足 requirement。

#### 10.6 Linking Tests to Code

```text
Test ID: TEST-AUTH-02
Test: Valid credentials return a session token.
Code link: auth/login.py -> login_user()
Supporting code: auth/passwords.py -> verify_password_hash()
Status: Passing
```

> [!tip] Code link 粒度
> file/function/module 足够；目标是 failure 时快速定位、requirement 变化时做 impact analysis，不要求复杂专用工具。

#### 10.7 Creating a Requirements Traceability Matrix

##### Requirements Traceability Matrix Template

| Req ID | Requirement | Design ID | Task ID | Test ID | Code link | Status |
|---|---|---|---|---|---|---|
| REQ-___ | one clear sentence | DD-___ | TASK-___ | TEST-___ | file/function | Draft / Ready / Done |

原文生成 Prompt：

```text
Using the requirements and technical specification below,
create a Requirements Traceability Matrix.
For each requirement, include a requirement ID, linked design decision,
suggested engineering task, suggested test case, likely code area, and status.
Do not invent features outside the provided specification.
```

> [!warning] Matrix 要靠近 source of truth
> 隐藏在另一个工具会降低维护概率；与 requirements/technical spec 同仓版本化。

#### 10.8 Using Traceability to Find Missing Features

| Blank link | 含义 | 动作 |
|---|---|---|
| Req 无 Design | approach 不清 | 写/确认 decision |
| Design 无 Task | 未规划 | 建小任务 |
| Task 无 Test | 不可验证 | 至少 1 test |
| Test 无 Code | implementation 缺失/难找 | 实现后加 reference |
| Code 无 Req | 可能未批准行为 | remove 或 document+approve |

> [!warning] 可疑代码原则
> Code without requirement 默认可疑，不因“看起来有用”而保留。

#### 10.9 Practical Example: Tracking a Login Feature from Requirement to Code

##### Step 1: Start with the requirement

```text
REQ-AUTH-001
A registered user must be able to sign in using an email address and password.
```

##### Step 2: Link the design decision

```text
DD-AUTH-001
Use server-side email/password authentication.
Passwords must be stored as hashes.
A successful login returns a short-lived session token.
```

##### Step 3: Create implementation tasks

- `TASK-AUTH-001`：login request contract（email/password）。
- `TASK-AUTH-002`：查 credentials 前 validate input。
- `TASK-AUTH-003`：verify hash + create token。
- `TASK-AUTH-004`：invalid credentials 的 safe error。

##### Step 4: Create tests before trusting the code

| Test | Case | Expected |
|---|---|---|
| `TEST-AUTH-001` | missing password | `400` validation |
| `TEST-AUTH-002` | valid email/password | `200` token |
| `TEST-AUTH-003` | wrong password | `401` generic error |

##### Step 5: Link the code

原文示意代码：

```python
# auth/login.py
def login_user(email, password):
    if not email or not password:
        return {"error": "email and password are required"}, 400

    user = find_user_by_email(email)
    if user is None or not verify_password_hash(password, user.password_hash):
        return {"error": "invalid email or password"}, 401

    token = create_session_token(user.id)
    return {"token": token}, 200
```

> [!warning] 示例并非生产认证实现
> 原文明示还需 rate limiting、audit logging、session expiration、secure cookie settings、security review；这些必须各自进入 requirements/tasks/tests，不能当隐藏假设塞入同一 row。

##### Step 6: Complete the traceability row

| Req | Design | Tasks | Tests | Code | Status |
|---|---|---|---|---|---|
| REQ-AUTH-001 | DD-AUTH-001 | TASK-AUTH-001–004 | TEST-AUTH-001–003 | `auth/login.py -> login_user()` | Ready for review |

> [!question] Review Checkpoint
> 示例缺什么？**session expiration**。若它重要，应建立新 requirement，而非暗中补代码。

#### Traceability Review Checklist

- [ ] 每项重要 requirement 有唯一 ID。
- [ ] 每项 requirement 至少一个 design/approach。
- [ ] 每个 design 连到小 tasks。
- [ ] 每个 task 至少一个 test。
- [ ] 每个 implemented feature 有 code link。
- [ ] 无 requirement 的 code 已 remove/document/approve。
- [ ] 前进前检查所有 blank cell。

> [!note] 状态语义
> `Done` 不只是 code exists，而是整条证据链可定位、tests pass、review approved。

#### Key Takeaways

- RTM 简单表格即可产生高质量 gap detection。
- fast AI output 更需要 traceability。
- blank link 是 actionable risk signal。

> [!warning] 覆盖率误区
> 即使测试文件很多，若没有 requirement-to-test link，也不能证明关键行为被验证。

#### Review Questions

> [!question] 自测
> 1. traceability 是什么？
> 2. 为什么 AI code 特别需要？
> 3. requirement 与 decision 差异？
> 4. task 为什么必须 link test？
> 5. code 无 approved req 时怎么办？

#### Practical Exercises

1. 追踪一个 req 到 decision/task/test/code。
2. 建 5 行 RTM，故意留 2 blank，说明风险。
3. 写只允许从 approved requirements 生成 tasks 的 Prompt。

> [!tip] 练习验收
> 每个 blank 都必须对应具体阻断动作，不能只标“待补”。

#### In Summary

> [!abstract] 本章结论
> Traceability 把“相信 Agent 理解了”替换为可见 evidence chain，使 missing feature、review 和 change impact 都可管理。

---

## Part III AI Agents, Prompts, and Controlled Spec-to-Code Workflows

### 11 Working with AI Coding Agents

> [!abstract] 本章主线
> Coding Agent 可读写文件、运行命令并跨项目行动，因此权限必须比 chat assistant 更窄。安全循环是 **prepare → human approve → implement → report/review**，输入由 source-of-truth order 决定。

#### Learning Objectives

> [!note] 控制目标
> Agent 要 useful、narrow、reviewable、safe；不是让它“take over”。

#### 11.1 What AI Coding Agents Can and Cannot Do

| Good at | Weak at |
|---|---|
| clear instructions 的 boilerplate | vague requirements 下读心 |
| small scoped tasks | 判断业务偏好 trade-off |
| 从 AC 生成 tests | 无引导发现所有 security/performance risk |
| explain/refactor | undocumented legacy behavior |
| repetitive edits | 无边界时保护 architecture |

> [!warning] Fast junior collaborator
> 一次只给 link 到 requirement、decision、test expectation 的 specific task；禁止 `build the whole app`。

#### 11.2 Chat-Based Assistants vs Coding Agents

| 情况 | Chat | Coding Agent |
|---|---|---|
| Planning | 理解 option/risk/structure | 已有 task，应用变更 |
| Specification | draft req/PRD/tech spec | 把 approved text 写入 local files |
| Implementation | pseudocode/explanation | 在 approved files 改 code |
| Review | independent critique | run checks/report mismatch |

> [!tip] Think then act
> 先用 chat 探索和评审，再把窄而批准的工作交 coding agent；不要让有写权限的工具参与尚未批准的产品决策。

#### 11.3 How Agents Read Context

Context 要回答：project 是什么、当前 task、relevant files、must-not-change、正确性证明。

> [!warning] Context is not volume
> 更多文本不一定更好；提供 stable rules + exact task + relevant files + boundaries。无关内容会制造冲突和注意力稀释。

> [!info] 原书图表索引：Figure 11.2
> Context stack 从稳定 project rules 逐层收窄到当前 task；越靠近执行，信息越具体、寿命越短。

#### 11.4 Giving Agents the Right Instructions

原文 pattern：

```text
Task: [State the exact task]
Source of truth: [Requirement ID, spec section, or task file]
Allowed files: [List files or folders the agent may inspect or edit]
Do not change: [List files, behavior, or design choices that are off-limits]
Expected output: [Code, tests, documentation, or review notes]
Completion check: [How the work will be verified]
```

| Weak | Stronger |
|---|---|
| Add authentication. | `REQ-AUTH-001` only，已有 user model，不加 social login，含 validation/tests |
| Fix dashboard. | `TASK-DASH-004` only，exclude archived，service + unit test only |
| Improve API. | `POST /projects` 要 name/ownerId，不改 response fields，补 missing-field errors |

> [!note] Instruction 原子性
> exact task、source、write scope、negative scope、output、proof 六项缺一项就留下猜测空间。

#### 11.5 Preventing Agents from Making Unapproved Changes

Approval loop：先解释 plan → 人纠正/批准 → 才 implementation → 按 requirement/tests review。

- one task at a time；
- approved files only；
- plan before edit；
- no silent assumptions；
- behavior change 必须 tests；
- 当前 task 未 review 不进入下一项。

> [!warning] “Helpful” overreach
> 合并 login/registration/reset/roles 等请求，或未限定 files，是范围蔓延的常见入口。

#### 11.6 Using Specs as Guardrails

| Artifact | Guardrail |
|---|---|
| Requirement | 必须存在的 behavior |
| Acceptance criteria | correctness proof |
| Technical spec | 必须遵循的 system design |
| API contract | fields/responses/errors |
| RTM | task/test/code 是否 link req |

> [!note] Exact reference
> 分配 task 时引用 exact ID/section，不只说“按文档做”；Guardrail 必须能在 review 中逐项对照。

#### 11.7 Defining Agent Workflow Rules

| Stage | Agent must | Human checks |
|---|---|---|
| Prepare | restate task、列 files、指出 assumptions | scope 未扩张 |
| Implement | 只改 approved files，保持最小 solution | 匹配 Spec，无 surprise behavior |
| Report | summary/tests/risks/unresolved questions | 无需盲查所有文件 |

> [!warning] Definition of Done
> Agent 不能解释 what/why/how verify 时，task 未完成。

#### 11.8 Building an Agent Instruction File

原文模板：

```markdown
# Agent Instruction File

## Project rule
You are assisting with a spec-driven AI engineering project.
Do not invent features.
Follow the approved requirements, specifications, tasks, and tests.

## Source-of-truth order
1. Engineering Intent Document
2. Product Requirements Document
3. Technical Specification
4. API and Database Specs
5. Current Task File
6. Existing Code and Tests

## Workflow rule
Before making changes, restate the task, list the files you plan to inspect,
and identify assumptions. Wait for approval if the task is unclear.

## Change rule
Change only files needed for the approved task.
Do not refactor unrelated code.
Do not rename public interfaces unless the task explicitly requires it.

## Testing rule
For behavior changes, add or update tests.
If tests cannot be run, explain what should be tested manually.

## Reporting rule
After the work, report: files changed, reason for each change,
tests added or updated, risks, and unanswered questions.
```

> [!warning] 冲突优先级
> `Source-of-truth order` 解决文档冲突；但实际发现冲突时应停止并报告，不应静默选择一个方便解释。

#### Practical Mini Workflow: Assigning One Safe Agent Task

```text
Task: Implement REQ-AUTH-001 validation for login.
Source of truth: Requirements section REQ-AUTH-001 and API error rules.
Allowed files: auth-service, login-controller, login-validation-test.
Do not change: user registration, password reset, database schema, or user roles.
Expected output: validation logic and tests for missing email and missing password.
Completion check: tests pass and error responses match the API contract.
```

> [!note] 小任务对照
> 它不是 `build authentication`，只实现 validation slice；相关但未授权功能被明确排除。

#### Chapter Checklist

- [ ] task link 到 req/spec/RTM row。
- [ ] 一次 sitting 可 review。
- [ ] allowed 与 forbidden files/behaviors 明确。
- [ ] implementation 前 plan。
- [ ] tests/manual checks 明确。
- [ ] report 含 changes/risks/open questions。

> [!question] 停止条件
> Agent 在 prepare 阶段发现 requirement 与 API contract 冲突，应继续实现还是停止请求决策？为什么？

#### Key Takeaways

- chat 负责思考，coding agent 负责受控应用。
- context quality 决定 output quality。
- Spec 说明 approved/non-approved；files 和 commands 还需权限边界。

> [!warning] 工具权限
> Spec guardrail 是语义控制，不等于技术权限；仍应限制文件、命令、外部服务和 destructive actions。

#### Review Questions

> [!question] 自测
> 1. coding agent 为何比 chat 需更强 guardrail？
> 2. context 五问是什么？
> 3. plan before edit 为什么重要？
> 4. Spec 如何形成 guardrail？
> 5. task 后 Agent 必须报告什么？

#### Practical Exercises

##### Exercise 1: Rewrite a weak instruction

把 `Improve the project dashboard` 改成含 task/source/allowed/do-not-change/output/completion 的指令。

##### Exercise 2: Create your first agent instruction file

为 task app 写不超过一页 instruction file。

##### Exercise 3: Build a safe task request

选一个已批准 requirement，写 narrow/testable/reviewable request。

> [!tip] 练习验收
> 从 request 本身即可知道 Agent 何时必须停下询问，而不是自行假设。

#### In Summary

> [!abstract] 本章结论
> Agent 的生产力来自受控行动，而非自主范围；正确做法是 approved context、specific boundaries、test proof 和 human review。

### 12 Context Engineering for AI Development

> [!warning] 原文标题噪声
> 章首下划线 `H2` 为 EPUB 分隔线，无知识文本。

#### Learning Objectives

> [!abstract] 本章主线
> [[上下文工程]] 不是把更多文字塞给模型，而是给当前 task 排好优先级的最小充分世界模型：background、relevant requirement、technical decisions、file map、standards、restrictions、review rules。Too little 促使猜测，too much 造成冲突。

#### 12.1 Why Context Controls AI Output Quality

Prompt 告诉 Agent “现在做什么”；context 告诉它“正处于怎样的项目世界”。`build the login page` 缺 roles、auth rules、file structure、naming、error policy 与 existing code，必然诱发假设。

> [!question] Beginner Rule
> Agent 为避免猜测必须知道什么？若答案不在 prompt/context pack/visible files 中，Agent 很可能自行发明。

#### 12.2 Giving the Agent the Right Project Background

Background 五问：构建什么、谁用、解决什么、当前 stage、禁止改什么。

##### Weak Background vs Useful Background

| Weak | Useful |
|---|---|
| Build a dashboard app. | 小型 project-team SaaS；create project/task/assign/progress |
| Make it simple. | 仅 owner/manager/member；不加 billing/chat/advanced analytics |
| Use normal coding style. | clear names、small modules、server validation、safe errors、existing tree |

> [!warning] Negative context
> Context 不只说明 what to do，还必须保护已有 decisions，明确 what not to touch。

#### 12.3 Supplying Requirements and Technical Specs

Context Slice Pattern：

1. Current goal。
2. Relevant requirement。
3. Technical rule（architecture/API/DB/style）。
4. Acceptance criteria。
5. Restrictions。

原文 login slice：

```text
Current goal: Implement the login validation logic.
Relevant requirement: Users must log in with email and password.
Acceptance criteria:
- Email is required and must be valid.
- Password is required.
- Invalid credentials return a safe error message.
Technical rule: Do not reveal whether the email or password was wrong.
Restriction: Do not change the database schema in this task.
```

> [!note] Straight line
> Requirement → technical rule → acceptance → current work，避免粘贴整本 project plan。

#### 12.4 Supplying File Structure and Coding Standards

```text
project-board/
  docs/
    requirements.md        # user-facing and system requirements
    technical-spec.md      # architecture, API, data, security decisions
    context-pack.md        # compact context for current work
  src/
    pages/                 # screen-level pages
    components/            # reusable UI pieces
    api/                   # route handlers or client calls
    services/              # business logic
    data/                  # data access and schema helpers
  tests/
    unit/                  # small behavior tests
    integration/           # API and workflow tests
```

短 coding standards：clear naming（`createProject`/`validateTaskInput`/`getUserById`）、small single-purpose functions、save/process 前 validation、safe user errors、每次 behavior change 更新 tests。

> [!warning] File map 不是全量 tree dump
> 只列当前 task 相关 folders/files 及职责，防 duplicate folder 和 layer misplacement。

#### 12.5 Keeping Context Small but Useful

| Task | Include | Usually exclude |
|---|---|---|
| Frontend screen | story/UI behavior/component rules/error states | migration details |
| API endpoint | contract/validation/auth/tests | full roadmap |
| DB change | fields/relations/constraints/migration | UI copy/layout |
| Test writing | AC/behavior/edge cases | unrelated features |

> [!note] Context budget
> task creation API 需要 task req、fields、API contract、validation、tests，不需要 deployment plan。最小不是最少，而是安全完成所需的最小闭包。

#### 12.6 Preventing Context Confusion

Triggers：旧 requirements 未移除、同 feature 两个名字、prompt 与 tech spec 冲突、file map 过期、AC 未 link current task。

> [!warning] 版本冲突示例
> 旧状态 `open/done` 与新状态 `todo/in progress/done` 同时存在时，不要指望模型判断新旧；在下个 task 前先更新/删除 stale context。

#### 12.7 Updating Agent Context as the Project Changes

安全顺序：Agent 完成小 task → 人 review → 决定 requirement/design/tree/rule 是否变化 → 更新 context → 开始下一 task。

##### Context Update Checklist

- [ ] requirement changed？
- [ ] technical decision changed？
- [ ] file structure changed？
- [ ] new rule needed？
- [ ] old rule became false？
- [ ] next task needs smaller slice？

> [!warning] 不在 uncontrolled generation 中更新事实源
> 只有 reviewed/approved 变化才能进入 context pack；否则模型输出会自证为新 Spec。

#### 12.8 Practical Example: Creating a Project Context Pack

##### Project Context Pack Template

```markdown
# Project Context Pack

## 1. Project Background
Project name: [Name]
Purpose: [What the system helps users do]
Primary users: [User roles]
Current stage: [Planning / building / testing / improving]

## 2. Current Task
Task: [One focused task]
Expected output: [What should be created or changed]
Do not change: [Files, schema, features, or decisions to protect]

## 3. Relevant Requirements
Requirement ID: [REQ-###]
Requirement statement: [What the system must do]
Acceptance criteria:
- [Criterion 1]
- [Criterion 2]
- [Criterion 3]

## 4. Technical Decisions
Architecture rule: [Relevant architecture decision]
Data rule: [Relevant database or model rule]
API rule: [Relevant endpoint or contract rule]
Security rule: [Relevant authentication or authorization rule]

## 5. File Map
[Show only the folders and files relevant to this task]

## 6. Coding Standards
- Keep functions small and readable.
- Validate all inputs.
- Return safe error messages.
- Add or update tests for changed behavior.

## 7. Review Rules
Before finishing, explain:
- What changed
- Which requirement was implemented
- Which tests should pass
- Any assumption made
```

##### Completed Example: ProjectBoard Task Creation API

```markdown
# Project Context Pack

## 1. Project Background
Project name: ProjectBoard
Purpose: Helps small teams create projects, add tasks, assign work, and track progress.
Primary users: owner, manager, member
Current stage: Building the first working version

## 2. Current Task
Task: Create the API behavior for adding a new task to a project.
Expected output: API handler logic, validation rules, and unit tests.
Do not change: User authentication, project schema, or dashboard UI.

## 3. Relevant Requirements
Requirement ID: REQ-TASK-001
Requirement statement: A manager can create a task inside an existing project.
Acceptance criteria:
- Title is required.
- Project ID is required.
- Due date is optional.
- Status defaults to "todo".
- A member cannot create tasks unless given manager permission.

## 4. Technical Decisions
Architecture rule: Keep API handling separate from business logic.
Data rule: Task belongs to one project and may be assigned to one user.
API rule: POST /api/projects/{projectId}/tasks creates a task.
Security rule: Check the current user's role before creating the task.

## 5. File Map
src/api/tasks/createTaskHandler.js      # request handling
src/services/tasks/createTask.js        # business logic
src/services/tasks/validateTaskInput.js # validation rules
tests/unit/createTask.test.js           # unit tests

## 6. Coding Standards
- Keep validation separate from request handling.
- Use clear error messages.
- Do not expose internal database errors.
- Add tests for valid input, missing title, missing project ID, and unauthorized user.

## 7. Review Rules
Before finishing, explain what changed and show how the work maps to REQ-TASK-001.
```

原文执行 Prompt：

```text
Using the Project Context Pack above, implement only the current task.
Do not add unrelated features.
Do not change protected files or decisions.
After completing the work, summarize what changed,
list the requirement implemented, and identify the tests that should pass.
```

> [!note] Context pack 的完整性
> Background/Task/Requirement/Decisions/Files/Standards/Review 七层各解决一种歧义；但只包含当前 feature slice。

#### Chapter Checklist

- [ ] 能解释 context 如何控制 output。
- [ ] background 短而具体。
- [ ] 只供应 current task 所需 req/spec。
- [ ] file map/standards 与实际一致。
- [ ] context 小而完整。
- [ ] stale/conflict 已移除。
- [ ] reviewed changes 后才更新 pack。

> [!question] Context pruning
> 若当前只写 tests，应删除哪些 implementation/deployment 信息，保留哪些 AC/edge cases？

#### Key Takeaways

- context 是行动前 project knowledge。
- prompting 是 action，context 是 world。
- context pack 需 task-specific，并在 review 后更新。

> [!warning] “长 Prompt”假优化
> 只扩展指令字数而不解决 stale/conflict/source priority，通常降低而非提高稳定性。

#### Review Questions

> [!question] 自测
> 1. prompt/context 差异？
> 2. too much context 为何弱化 output？
> 3. background 五问？
> 4. file map 如何帮助 Agent？
> 5. context confusion 是什么？
> 6. 何时更新 pack？

#### Practical Exercises

1. 写 5 句 background（what/who/problem/stage/avoid）。
2. 为 feature 写 goal/req/AC/technical rule/restrictions slice。
3. 用模板写一页 mini pack，删除无关内容。

> [!tip] 验收
> 用 pack 的人无需看历史 chat，也能知道 source、scope、files、proof 和 stop condition。

#### In Summary

> [!abstract] 本章结论
> Context engineering 的质量来自选择、排序、裁剪和更新，而不是长度；它让 Agent 在正确世界里做一个正确的小任务。

### 13 Prompting from Specifications

> [!abstract] 本章主线
> Prompt 不是 project source of truth，而是让 Agent 对 approved Spec 执行一个动作。不同工件对应不同 Prompt：requirements 定 behavior，PRD 定 product scope，Tech Spec 定 structure，API contract 定 shape，AC 定 tests，regression suite 保护 refactor。

#### Learning Objectives

> [!note] Prompt pipeline
> 先 Spec/context，后 clarification/plan，再 one task implementation，最后 review against Spec。

#### 13.1 Why Normal Prompts Produce Weak Code

普通请求从 desired output 开始，留下 fields/security/scope/proof 给模型猜；强 Prompt 从 approved specification 开始。

##### Weak prompt

```text
Build a login feature for my app.
```

##### Stronger spec-driven prompt

```text
Using the login requirements below, create only the backend login endpoint.
Do not create the frontend. Do not add social login.
Follow the API contract and validation rules exactly.
Return the endpoint code, the validation logic,
and a short explanation of how the code satisfies each acceptance criterion.
```

> [!warning] Prompting Rule
> 不让 Agent invent product；只让它实现 defined product 的 specific slice。

#### 13.2 How to Prompt with Requirements

Prompt 四要素：requirement、one task、boundary、acceptance check。

原文模板：

```text
You are working from this approved requirement:
[PASTE REQUIREMENT]

Your task:
[STATE ONE SMALL TASK]

Boundaries:
- Do not change: [LIST FILES OR FEATURES]
- Do not add: [LIST OUT-OF-SCOPE ITEMS]

Acceptance criteria:
[PASTE ACCEPTANCE CRITERIA]

Output required:
- Implementation steps
- Code or structured draft
- A short traceability note showing how the output satisfies the requirement
```

> [!note] Traceability note
> 要求模型逐项解释 AC 覆盖，但仍须由 tests 证明，不能把自然语言自评当验证。

#### 13.3 How to Prompt with Product Specs

原文模板：

```text
Using the product requirements below, create a feature plan for [FEATURE NAME].
Product goal:
[PASTE PRODUCT GOAL]
Target user:
[PASTE USER PERSONA]
In scope:
[PASTE FEATURE SCOPE]
Out of scope:
[PASTE OUT-OF-SCOPE ITEMS]
Return:
1. The feature behavior in simple steps
2. The screens or endpoints needed
3. The main user flow
4. Risks or unclear points that must be clarified before coding
```

> [!warning] 技术正确但产品错误
> 例如 dashboard 可运行却展示错误 metrics；PRD Prompt 必须携带 target user、goal、scope、success signals。

#### 13.4 How to Prompt with Technical Specs

原文模板：

```text
Use the technical specification below as the source of truth.
Technical area to work on:
[FRONTEND / BACKEND / DATABASE / API / SECURITY]
Approved technical decisions:
[PASTE RELEVANT TECHNICAL SPEC EXCERPT]
Task:
[STATE ONE SMALL IMPLEMENTATION TASK]
Constraints:
- Follow the existing folder structure.
- Use the existing naming style.
- Do not change unrelated modules.
- Do not introduce a new library unless the spec says so.
Return:
- The proposed files to create or edit
- The implementation
- A short explanation of how the code follows the technical spec
```

> [!note] Proposed files 先行
> 让 Agent 先列 create/edit files，可在执行前发现 layer violation 和 scope expansion。

#### 13.5 How to Prompt with API Contracts

原文模板：

```text
Implement the API endpoint using this contract only:
Endpoint:
[PASTE ENDPOINT AND METHOD]
Request contract:
[PASTE REQUEST BODY]
Response contract:
[PASTE RESPONSE BODY]
Validation rules:
[PASTE VALIDATION RULES]
Error behavior:
[PASTE ERROR RESPONSES]
Important boundaries:
- Do not change the contract.
- Do not rename fields.
- Do not add extra response fields.
- If something is unclear, list the question before writing code.
Return:
- Endpoint logic
- Validation logic
- Example success response
- Example error response
```

> [!warning] Contract drift
> “额外字段”也可能破坏严格 client/golden tests；除非 versioned approval，不允许 Agent 擅改 shape。

#### 13.6 How to Prompt for Tests

原文模板：

```text
Create tests from the acceptance criteria below.
Do not test behavior that is not listed.
Feature:
[FEATURE NAME]
Acceptance criteria:
[PASTE ACCEPTANCE CRITERIA]
Edge cases:
[PASTE EDGE CASES]
Error cases:
[PASTE ERROR CASES]
Return a table with:
- Test ID
- Scenario
- Input
- Expected result
- Requirement ID covered
Then provide the test code or test pseudocode.
```

##### Mini example

| Test | Scenario | Input | Expected | Req |
|---|---|---|---|---|
| T-LOGIN-01 | valid | correct email/password | success + session | REQ-LOGIN-01 |
| T-LOGIN-02 | wrong password | correct email/wrong pw | auth error | REQ-LOGIN-02 |
| T-LOGIN-03 | missing email | none | validation error | REQ-LOGIN-03 |

> [!warning] 浅测试
> 不要只断言函数被调用或 response 存在；要从 AC 明确 input 和 expected result，并包含 edge/error cases。

#### 13.7 How to Prompt for Refactoring

原文模板：

```text
Refactor the code below without changing its approved behavior.
Current behavior that must remain true:
[PASTE REQUIREMENTS OR ACCEPTANCE CRITERIA]
Reason for refactoring:
[SIMPLIFY / REMOVE DUPLICATION / IMPROVE NAMING / IMPROVE ERROR HANDLING]
Boundaries:
- Do not change public function names unless requested.
- Do not change request or response formats.
- Do not remove validation rules.
- Do not introduce unrelated features.
Tests that must still pass:
[PASTE TEST LIST]
Return:
1. Refactored code
2. Explanation of what changed
3. Confirmation of what behavior stayed the same
4. Any risk that still needs manual review
```

> [!note] [[回归测试]]是重构护栏
> “不改 behavior”必须落到 requirements/AC/tests，不能只靠 Agent 声明。

#### 13.8 Prompt Templates for Spec-Driven AI Engineering

##### Template 1: Clarify before building

```text
Before writing code, review the specification below.
List any missing details, contradictions, risky assumptions,
or unclear requirements.
Do not implement anything yet.
Specification:
[PASTE SPEC]
Return:
- Missing details
- Contradictions
- Questions I should answer
- Safe assumptions, if any
```

> [!warning] Safe assumption 仍需批准
> 让 Agent 标记并不自动授权；高影响 assumption 应由 human resolve。

##### Template 2: Generate implementation plan

```text
Using the approved specification below,
create a step-by-step implementation plan.
Do not write code yet.
Specification:
[PASTE SPEC]
Return:
- Files or modules likely involved
- Tasks in the correct order
- Tests to write before or during implementation
- Risks to review before coding
```

> [!note] Plan 输出要可转 Tasks
> 每步都应有 ordering/dependency/test/risk，不能只是 broad phases。

##### Template 3: Implement one task

```text
Implement this one task only:
[TASK ID AND TASK DESCRIPTION]
Source of truth:
[PASTE REQUIREMENT / TECHNICAL SPEC / API CONTRACT]
Boundaries:
- Do not work on other tasks.
- Do not change unrelated files.
- Do not add features outside the specification.
Return:
- Code changes
- Short explanation
- Requirement IDs covered
- Suggested tests
```

> [!warning] Suggested tests 不等于已执行
> 报告必须区分 generated/updated/run/passed；生产门禁不能把建议当结果。

##### Template 4: Review against the spec

```text
Review the output below against the approved specification.
Do not rewrite the whole solution unless necessary.
Approved specification:
[PASTE SPEC]
Output to review:
[PASTE CODE OR PLAN]
Return:
- What matches the spec
- What is missing
- What is extra or out of scope
- What should be corrected first
```

> [!note] Review 独立性
> 优先列 mismatch，不直接大改，以保留人对变更范围的批准权。

#### Practical Example: Prompting for the ProjectBoard Login Feature

```text
Approved requirements:
REQ-LOGIN-01: A registered user must be able to log in with email and password.
REQ-LOGIN-02: The system must reject missing fields and incorrect credentials.
REQ-LOGIN-03: The login response must not expose the password or password hash.

API contract:
POST /api/login
Request: { "email": string, "password": string }
Success: { "userId": string, "name": string, "token": string }
Error: { "error": string }

Prompt:
Implement only the backend login endpoint for the contract above.
Follow the requirements exactly.
Do not build registration, password reset, social login, or frontend screens.
Return validation logic, endpoint logic, success response example,
error response examples, and a traceability note for REQ-LOGIN-01 to REQ-LOGIN-03.
```

> [!warning] 安全缺口仍需独立 Spec
> 示例未覆盖 rate limit、expiry、cookie、audit；不能因为 Prompt 很具体就假设生产认证完整。

#### Prompt Quality Checklist

- [ ] approved requirement/Spec 已提供。
- [ ] task 是一个清晰 work unit。
- [ ] must-not-change 已写。
- [ ] AC/review criteria 已给。
- [ ] output format 明确。
- [ ] coding 前要求报告 unclear details。
- [ ] output 连接 Req IDs/sections。

> [!question] Prompt lint
> 删除聊天历史后，这个 Prompt 是否仍能唯一确定 scope、source、output、proof？

#### Key Takeaways

- Requirement/PRD/Tech Spec/API/Test/Refactor 各有不同 Prompt 关注点。
- Prompt 越短不一定越差；只要引用的 source of truth 完整。
- Refactoring 必须由 existing behavior + tests 保护。

> [!note] 记忆公式
> **Source → Slice → Scope → Stop conditions → Structured output → Verification**。

#### Review Questions

> [!question] 自测
> 1. normal Prompt 为什么不稳定？
> 2. requirement Prompt 必含什么？
> 3. PRD 如何改变 Prompt？
> 4. API Prompt 为什么禁 rename/extra fields？
> 5. safe refactoring 的要素？

#### Practical Exercises

##### Exercise 1: Rewrite a weak prompt

把 `Build a dashboard` 改成含 goal、scope boundary、output format 的 Prompt。

##### Exercise 2: Create a test prompt

把 3 条 AC 转成 Test ID/Scenario/Input/Expected/Req ID 表。

##### Exercise 3: Make a safe refactoring prompt

要求 simplify function，同时冻结 request/response behavior。

> [!tip] 练习验收
> Prompt 必须先暴露 ambiguity，再授权 action；不能把澄清与实现合并成同一步。

#### In Summary

> [!abstract] 本章结论
> Specifications 承载项目，Prompt 只说明当前如何使用它们；可靠性来自已批准工件与受控动作的连接，而非提示词长度。

### 14 Turning Specifications into Engineering Tasks

> [!abstract] 本章主线
> [[任务分解]] 把 Spec 变成 executable work。高质量 Task 具有 one outcome、source link、dependencies、priority、done criteria、tests、review checklist、out-of-scope，使 Agent 的 change/review/rollback 边界一致。

#### Learning Objectives

> [!note] 转换目标
> Feature Spec 不能直接等同一次 Agent request；应拆成 small/testable/ordered units，并先解决 foundations。

#### 14.1 Why Task Breakdown Controls Project Quality

Broad `build the login system` 会跨多 files、发明规则、漏安全；narrow `create login request validator according to API-LOGIN-002` 有可审边界。

> [!warning] 质量控制点
> Task breakdown 同时控制 sequence、scope、testing、review、rollback；失败时只修一个 area。

#### 14.2 Breaking Features into Engineering Tasks

| Area | Task | Output | Test signal |
|---|---|---|---|
| Data | user fields | schema/model | user record stored |
| Rules | password validation | function | invalid rejected |
| API | login endpoint | contract | correct response |
| UI | login form | screen/component | submit credentials |
| Errors | map login errors | response rules | wrong credentials safe message |

> [!question] 最小有用工作
> 什么是无需构建 entire feature，也能 independently complete/test/review 的最小 piece？

#### 14.3 Creating Small, Testable Work Units

Task 五问：change what、why、from which Spec、how done、what not change。

> [!warning] One-outcome rule
> 同时 create DB model、endpoint、screen、tests 的“task”其实是 mini-project，必须拆分。`handle everything/make robust/finish feature` 均是不可验收词。

#### 14.4 Defining Dependencies

Dependency 判定：较早 task 不存在时，当前 task 能否被正确测试？不能则有 dependency。例如 data model → endpoint；approved API contract → frontend。

> [!info] 原书图表索引：Figure 14.2
> Dependency map 的结论不是“画顺序好看”，而是禁止 Agent 在 foundation 缺失时 improvise。

#### 14.5 Prioritizing Implementation Order

| Priority | Meaning | Example |
|---|---|---|
| P0 | 后续开始前必须有 | model/table/API contract |
| P1 | feature usable 必须有 | endpoint/validation/error |
| P2 | core 后 improvement | remember-me/loading |
| P3 | future/polish | animation/theme/shortcut |

> [!warning] Agent 排期
> P0/P1 未 implemented+tested+reviewed 前，不授权 P2/P3，避免 polish 掩盖基础缺失。

#### 14.6 Creating Agent-Friendly Task Lists

字段：ID、source spec、goal、expected files、constraints、steps、dependencies、done criteria、tests、review notes、out-of-scope。

原文 Prompt：

```text
Using the approved specification below, create a controlled engineering task list.
For each task, include: task ID, source requirement, goal, expected files,
constraints, dependencies, done criteria, and review notes.
Do not add features that are not in the specification.
If something is unclear, mark it as a question instead of inventing behavior.
```

> [!note] “Boring” 是优点
> Specific/controlled task list 降低猜测，不追求表述创意。

#### 14.7 Preventing Scope Creep

新 idea 必须先成为 approved requirement/design，再进入 task；没有 matching Spec entry 的 change 要 reject、defer 或先 update Spec。

> [!warning] No new code without approved reason
> Agent “helpfully”增加 field/screen/logic 仍是 scope creep，不能以可用性为理由跳过批准链。

#### Task Planning Template for Spec-Driven AI Engineering

```text
Agent-Friendly Engineering Task Template
Task ID:
Task title:
Source requirement or spec section:
Business reason:
Goal:
Expected files or components:
Inputs:
Outputs:
Dependencies:
Constraints:
Step-by-step instructions:
Done criteria:
Tests to run or create:
Review checklist:
Out of scope:
```

> [!note] Business reason 字段
> 防止 task 只剩技术动作，review 时仍能判断它是否服务 approved outcome。

#### 14.8 Practical Example: Turning a Feature Spec into a Developer Task Plan

##### Login Feature Task Plan

| Task | Title | Depends | Done | Out |
|---|---|---|---|---|
| AUTH-01 | credential fields | None | fields+constraints | UI |
| AUTH-02 | password rules | AUTH-01 | weak rejected | reset |
| AUTH-03 | API contract | AUTH-01 | request/response documented | refresh |
| AUTH-04 | login endpoint | AUTH-02/03 | valid success; invalid safe | registration |
| AUTH-05 | form behavior | AUTH-03 | submit approved endpoint | redesign |
| AUTH-06 | tests | AUTH-04/05 | happy+failure | unrelated auth |

原文 next-safe-task Prompt：

```text
You are working from the approved login specification.
Generate the implementation instructions for Task AUTH-04 only.
Use these constraints:
- Do not create registration, password reset, or profile features.
- Do not change the user table unless the task requires it.
- Follow the approved API contract.
- Include tests for valid login, invalid password, missing email,
  and safe error messages.
Return: files to edit, steps, done criteria, and review checklist.
```

> [!warning] 原文任务安排的可讨论点
> `AUTH-06` 把 tests 放在 endpoint/form 之后，但全书同时强调 test planning 前置。合理解释是“自动化测试实现任务”可后置，**测试规格与 cases 仍须先规划**；不得因此先写代码后才想验收。

#### Task Breakdown Checklist

- [ ] one outcome。
- [ ] link requirement/Spec/decision。
- [ ] checkable done criteria。
- [ ] dependencies pre-defined。
- [ ] P0/P1 before optional。
- [ ] out-of-scope。
- [ ] no unrelated rewrite permission。
- [ ] tests before/alongside implementation。

> [!question] 原子性自测
> 该 task 是否可独立回滚而不回滚另一个 product behavior？若不能，可能需要再拆。

#### Key Takeaways

- Spec 只有变成 small ordered testable tasks 才 executable。
- dependency 保护顺序，priority 保护资源，out-of-scope 保护边界。

> [!note] Done criteria vs Test
> Done criteria 说明完成状态；test 提供证据。两者相关但不等同。

#### Review Questions

> [!question] 自测
> 1. `build login` 为什么太广？
> 2. good task 五问？
> 3. dependency 如何改善 order？
> 4. P0 与 P2 区别？
> 5. 为什么每 task 要 out-of-scope？

#### Practical Exercises

选 feature 拆至少 5 tasks；标 dependency 与 P0–P3；用模板重写 vague task；每项补 out-of-scope。

> [!tip] 验收
> Task list 应形成 DAG，而非无序 todo；任一 task 都能交给 Agent 而无需它决定产品范围。

#### In Summary

> [!abstract] 本章结论
> 不在 feature 级授权 Agent，而在可独立证明和评审的 work-unit 级授权，是防失控的核心。

### 15 GitHub and Version Control for AI Agent Workflows

> [!info] 标题抽取说明
> 本章题名未标成独立 `H1`，而在 `Chapter 15` 后的正文中出现；此处按原文真实题名记录，并非推断。

#### Learning Objectives

> [!abstract] 本章主线
> [[版本控制]] 为 Agent 变更提供 diff、isolation、history 和 restore；Issue/branch/commit/PR 把 requirement、task、test、review、Spec update 串成可问责 change loop。

#### 15.1 Why AI Coding Needs Version Control Discipline

| Risk | Response |
|---|---|
| 超预期 files | review diff |
| 混多个 features | one branch/change set per task |
| 删除 working behavior | compare/restore previous commit |
| fix bug breaks req | tests + Req ID before merge |
| 忘记 why | commit link Spec/task |

> [!warning] Commit only understood work
> Version control 不替代 Spec/test/review；它只记录和隔离。大而不理解的 change 即使 committed 也不安全。

#### 15.2 Setting Up a Clean Git Repository

```text
projectboard/
  docs/
    requirements.md
    product-requirements.md
    technical-spec.md
    traceability-matrix.md
  tasks/
    task-plan.md
  tests/
    test-plan.md
  src/
    app code goes here
  README.md
  .gitignore
```

原文命令：

```bash
git init
git status
git add docs tasks tests src README.md .gitignore
git commit -m "chore(project): create initial spec-driven workspace"
```

> [!tip] Baseline first
> 首 commit 是 clean workspace、starter docs 和未来 work place，不是 random code；它是 Agent 开始前的安全回退点。

#### 15.3 Writing Useful Commit Messages

格式：

```text
type(scope): action linked to requirement ID
```

原文示例：

```text
feat(auth): add failed login lockout for REQ-AUTH-006
test(auth): add lockout tests for REQ-AUTH-006
docs(spec): update auth error handling for REQ-AUTH-006
fix(api): return 401 for invalid login credentials
```

> [!warning] 最后一条例外
> `fix(api)` 示例没有 Req ID，与本节推荐格式不完全一致；笔记如实保留。实际项目应补关联 issue/requirement，避免证据链断裂。

#### 15.4 Working with Feature Branches

```bash
git checkout main
git pull  # if you use a remote repository
git checkout -b feature/REQ-AUTH-006-login-lockout

# Let the agent work on one task.
# Review the files.
# Run the tests.

git status
git diff
git add src tests docs
git commit -m "feat(auth): add login lockout for REQ-AUTH-006"
```

> [!note] Local branch 也有效
> Hosting platform 不是核心；isolation、review、traceability 才是。每 branch 通常只聚焦 one requirement/task。

#### 15.5 Connecting Issues to Requirements

原文 Issue 模板：

```text
Issue Title: Implement failed login lockout
Requirement ID: REQ-AUTH-006
Spec Source: docs/technical-spec.md, Authentication section
Goal: Lock the account for 10 minutes after 5 failed login attempts.
Acceptance Criteria:
- Failed attempts are counted per user account.
- The sixth attempt within the window is blocked.
- A locked account receives a safe error message.
- A successful login resets the failed-attempt count.
Files likely affected:
- src/auth/login.py
- src/auth/models.py
- tests/test_login_lockout.py
```

> [!note] 数值必须一致
> `10 minutes`、`5 failed`、`sixth attempt blocked`、success reset 都应在 requirement、test、code、review 中一致。

#### 15.6 Creating Pull Requests for AI-Generated Changes

```text
Pull Request Title: Implement REQ-AUTH-006 login lockout
Requirement Link:
- REQ-AUTH-006: Failed login lockout
What Changed:
- Added failed-attempt tracking.
- Added account lockout rule.
- Added tests for lockout and reset behavior.
How I Tested It:
- Ran unit tests for authentication.
- Tested 5 failed attempts followed by a blocked attempt.
- Tested successful login reset.
Files Changed:
- src/auth/login.py
- src/auth/models.py
- tests/test_login_lockout.py
- docs/traceability-matrix.md
Review Notes:
- Confirm error message does not reveal sensitive details.
- Confirm lockout duration matches the technical spec.
```

> [!warning] PR 是 review packet，不是形式
> 不能解释 what/why 的 PR 不可 merge；必须包含 requirement、test evidence、files、risk notes。

#### 15.7 Reviewing Agent Changes Before Merging

固定顺序：

1. 重读 requirement/AC。
2. 先看 changed files list。
3. 再看 diff 的 unexpected deletion/unrelated edit。
4. 跑 linked tests。
5. 检查 error/validation/security paths。
6. 如 documented decision 改变，更新 RTM/Specs。
7. 只合并自己理解的 change。

原文 self-review Prompt：

```text
Review your own changes before I accept them.
Explain:
1. Every file you changed.
2. Which requirement each change supports.
3. Which tests prove the change works.
4. Any assumptions you made.
5. Any files you changed that were not listed in the task plan.
```

> [!warning] Self-review 不是独立 review
> Agent 解释可加速审查，不能替代 human diff inspection 和实际 test execution。

#### 15.8 Updating Specs After Code Changes

| 发现 | 更新 |
|---|---|
| rule clarified | requirements |
| design changed | technical spec / ADR |
| new test case | test plan |
| task extra work | task plan + RTM |
| behavior removed/postponed | scope/out-of-scope |

> [!warning] Spec Drift
> Code ahead of Spec 越久，source of truth 越不可信；实现发现新决策时要先获得批准，再同步工件。

#### 15.9 Practical Example: Managing an AI-Built Feature with GitHub

流程：

1. `REQ-AUTH-006`：5 次失败后 lock 10 分钟。
2. Issue：AC + likely files。
3. Branch：`feature/REQ-AUTH-006-login-lockout`。
4. Controlled Agent prompt。
5. Diff 仅 auth/tests/traceability。
6. Auth tests pass。
7. Commit：`feat(auth): add login lockout for REQ-AUTH-006`。
8. PR review packet。
9. RTM/technical spec 更新最终 behavior。

原文 Prompt：

```text
You are working on requirement REQ-AUTH-006.
Goal:
Implement failed login lockout for user accounts.
Rules:
- Lock the account for 10 minutes after 5 failed login attempts.
- A successful login resets the failed-attempt count.
- Do not change unrelated authentication behavior.
- Do not modify files outside the listed scope unless you explain why first.
Likely files:
- src/auth/login.py
- src/auth/models.py
- tests/test_login_lockout.py
Before coding:
1. Summarize the requirement.
2. List the files you plan to change.
3. List the tests you will add.
After coding:
1. Summarize the changes.
2. Explain how each change maps to REQ-AUTH-006.
3. Explain how the tests prove the behavior.
```

> [!note] 双阶段报告
> Before coding 允许拦截 scope；After coding 形成 change evidence。二者中间才是 write permission。

#### Chapter Checklist

- [ ] repo 同时追踪 Specs/tasks/tests/code。
- [ ] commit message 链接 Req ID。
- [ ] feature branch 隔离 Agent work。
- [ ] Issue/PR/commit/Spec update 互相连接。
- [ ] merge 前按固定顺序 review。

> [!question] Merge Gate
> Tests pass 但 diff 含 task 未列文件，能否 merge？应先解释并确认是否批准/拆分。

#### Key Takeaways

- branch 隔离，commit 解释，PR 聚合证据，Spec update 防 drift。
- Git 给 history；GitHub-style review 给 structure；二者都不替代工程判断。

> [!note] 可追溯变更链
> `REQ → Issue/Task → Branch → Commits → Tests → PR Review → Merge → Spec/RTM update`。

#### Review Questions

> [!question] 自测
> 1. 大型 unreviewed Agent change 风险？
> 2. commit 应含什么？
> 3. 为什么 one branch one task？
> 4. PR merge 前解释什么？
> 5. spec drift 是什么？

#### Practical Exercises

写 password reset 的 3 commits；task creation issue；project archive PR；AI API change review checklist；新增 validation 后更新 RTM row。

> [!tip] 验收
> 每份记录都要含 requirement link 和 test evidence，不能只写文件列表。

#### In Summary

> [!abstract] 本章结论
> AI 变更必须成为 accountable engineering work：每一步可见、隔离、关联、测试、评审，并能回退。

### 16 Building the Spec-to-Code Pipeline

> [!info] 标题抽取说明
> 本章题名紧随 `Chapter 16` 出现在正文，未被标为独立 `H1`；按原文记录。

#### Learning Objectives

> [!abstract] 本章主线
> [[Spec-to-Code Pipeline]] 把每个 artifact 变成下一步的 controlled input：brief → requirements → product spec → technical design → tasks → test plan → implementation → review → deployment → maintenance。每个 transition 都有质量门禁。

#### 16.1 The End-to-End Spec-to-Code Process

> [!warning] One approved artifact at a time
> 不让 Agent 一次 build whole project；人控制 sequence，Agent 只消费当前 approved artifact。

#### 16.2 Project Brief to Requirements

Brief 四问：what、who、problem、desired result；requirements 把它转成 specific/testable behavior。

```text
PROJECT BRIEF TEMPLATE
Project name:
Problem you want to solve:
Primary users:
Main outcome:
Must-have features:
Out-of-scope features:
Known constraints:
Success signal:
```

| Brief | Requirement |
|---|---|
| manage tasks | authenticated user create/update/delete tasks |
| know overdue | due passed 且 status not complete → overdue |
| progress summary | open/in-progress/blocked/completed counts |

> [!note] Brief 不是 miniature Spec
> 它保持 plain language，只提供 requirements drafting 所需 intent，不提前承载 technical decisions。

#### 16.3 Requirements to Product Specification

| Requirement | Product detail |
|---|---|
| create tasks | project page short form：title/description/due/priority |
| assign tasks | member assign another member，使 ownership visible |
| overdue visible | dashboard 突出 overdue，便于行动 |

原文 Prompt：

```text
You are helping me turn requirements into a product specification.
Use only the requirements below. Do not invent new features.
For each requirement, explain the user goal, user flow,
success metric, and out-of-scope notes.
Return a concise product spec section.
```

> [!warning] 不在 conversion 中发明 feature
> Product Spec 扩展用户价值和体验，不扩大 approved behavior。

#### 16.4 Product Specification to Technical Design

| Product need | Technical response |
|---|---|
| only project members view | auth + `project_members` access checks |
| task data fast | indexes on `project_id/status/due_date/assignee_id` |
| clear errors | structured `code/message/field` |

> [!note] 每个 technical decision 都要有上游 need
> 无法指向 product requirement 的 design 很可能是 overengineering 或未批准行为。

#### 16.5 Technical Design to Task List

```text
ENGINEERING TASK TEMPLATE
Task ID:
Source requirement:
Goal:
Files or modules likely to change:
Implementation notes:
Acceptance criteria:
Required tests:
Do not change:
Review checklist:
```

原文 stronger task 示例：

- `TASK-04`：assignee_id assignment，enforce membership，更新 create/update API，valid/invalid assignee tests。
- `TASK-07`：create/update validation error 统一 `code/message/field`。
- `TASK-09`：dashboard counts 只使用 existing task status values。

> [!warning] Task 双向连接
> 向上连 source requirement，向下连 tests；否则 list 只是实施愿望。

#### 16.6 Task List to Test Plan

| Task | Test focus |
|---|---|
| Create task | valid success；missing title fail；unauth fail |
| Assign | member valid；non-member reject |
| Overdue | past+incomplete overdue；completed not |
| Dashboard | 当前 project 的 status counts match |

> [!question] Quality Gate
> 不信任 Agent，仅凭 test plan，如何知道该 task 工作？答不出则不可 implementation。

#### 16.7 Test Plan to Implementation

```text
IMPLEMENTATION PROMPT TEMPLATE
You are implementing one task from the approved spec-to-code pipeline.
Task ID:
Source requirement:
Technical design reference:
Allowed files to change:
Files not allowed to change:
Expected behavior:
Required tests:
Acceptance criteria:
Instructions:
1. Make the smallest safe change.
2. Do not add unrelated features.
3. Explain changed files after implementation.
4. Show how the tests prove the requirement.
```

> [!warning] Write permission 有范围
> Allowed 与 not-allowed files 要同时写；“smallest safe change”还必须通过 diff 和 tests 验证。

#### 16.8 Implementation to Review

| Layer | 问题 |
|---|---|
| Requirement review | behavior 满足 source req？ |
| Technical review | design/constraints/security/validation/errors？ |
| Test review | success/failure 是否真被证明？ |
| Change review | 有无 unrelated changes？ |

> [!note] [[代码评审]]四层
> 代码能跑只覆盖很小部分；review 必须同时看产品正确性、技术一致性、证据质量、变更边界。

#### 16.9 Review to Deployment

```text
DEPLOYMENT READINESS CHECKLIST
[ ] Requirements were satisfied.
[ ] Technical design was followed.
[ ] Tests passed.
[ ] No unrelated files were changed.
[ ] Configuration values are known.
[ ] Database changes are documented.
[ ] Error handling is acceptable.
[ ] Rollback steps are written.
[ ] Monitoring or manual checks are planned.
```

> [!warning] Explain/Test/Rollback
> 三者任一不能回答，feature 不能 deploy。Deployment 不等于 upload。

#### 16.10 Creating a Repeatable Workflow for Any Project

可复用 artifacts：brief、requirements、PRD、Tech Spec、task list、test plan、implementation prompt、review checklist、deployment checklist、maintenance notes。

> [!tip] 复用带来的速度
> 第一次看似比直接 Prompt 慢；后续项目因决策清楚、Prompt 强、review 聚焦而更快，并降低返工。

#### Practical Example: One Feature Through the Pipeline

| Stage | Login example |
|---|---|
| Brief | projects 前需 sign in |
| Req | registered user email/password sign-in |
| Product | clear invalid error + retry |
| Technical | `POST /auth/login` validate/create token/return profile |
| Task | endpoint + validation + session + errors |
| Test | valid/wrong/missing/unknown |
| Implementation | endpoint/service/tests |
| Review | behavior/error/tests/scope |
| Deployment | secrets/session/logs/rollback |

> [!warning] 示例 task 粒度
> `TASK-01` 同时 endpoint、validation、session、errors，按第 14 章 one-outcome rule 可能仍偏大；真实项目应视 files 和 risk 继续拆分。原文在此用作 compact pipeline 示例。

#### Pipeline Control Checklist

- [ ] 一段说明 project。
- [ ] clear/testable requirements。
- [ ] PRD users/scope/flows。
- [ ] Tech Spec architecture/behavior。
- [ ] small tasks + AC。
- [ ] tests before implementation。
- [ ] scoped implementation prompt。
- [ ] output 对照 source req review。
- [ ] deployment checks。
- [ ] change 后更新 Specs。

> [!question] Transition audit
> 每次 artifact 转换时，哪些信息被保留、细化、明确排除？若 source ID 丢失，就发生语义漂移。

#### Key Takeaways

- Artifact 不是 paperwork，而是下游输入与 gate evidence。
- Tests 前置，review 回溯，deployment 可回滚，maintenance 回写。

> [!note] Pipeline 公式
> 每阶段都应**减少不确定性**，而不是只增加文档数量。

#### Review Questions

> [!question] 自测
> 1. brief 为什么先于 req？
> 2. Product/Technical Spec 差异？
> 3. test planning 为什么前置？
> 4. review 检查什么？
> 5. repeatability 如何降风险？

#### Practical Exercises

写小 app brief → 5 reqs → 3 tasks → 1 scoped implementation Prompt → 1 deployment checklist。

> [!tip] 验收
> 所有产物使用稳定 IDs，后一产物能指出来源，最后能追到 deploy proof。

#### In Summary

> [!abstract] 本章结论
> Spec-to-code pipeline 是本书 operating system：人管理 transition 与 gate，Agent 在批准工件之间执行窄变换。

---

## Part IV Test-Driven and Quality-Driven AI Engineering

### 17 Test Planning Before Code Generation

> [!abstract] 本章主线
> 测试是 implementation 前的 design signal：从 requirement 定义 normal、edge、failure、permission 和 performance proof。后写测试容易确认“代码已做什么”，先规划才验证“需求承诺什么”。

#### Learning Objectives

> [!note] Quality gate
> 把 unit/integration/E2E/security/performance 匹配到不同风险，并用 test specification 连接 requirement 与 evidence。

#### 17.1 Why Tests Should Come Before Implementation

| 无 test planning | 有 planning |
|---|---|
| Agent 定义 done | 人提前定义 done |
| bug 晚发现 | expected behavior 重复检查 |
| code 只满足 Prompt | code 必须满足 visible AC |
| 看起来可用即批准 | evidence 放行 |

> [!warning] 最低三检查
> 一个 normal、一个 edge、一个 failure 都写不出时，不应让 Agent build feature。

#### 17.2 Unit Test Planning

Unit 适合 calculation、validator、permission check、format rule、small helper。

原文 test plan：

```text
UNIT TEST PLAN: Task status validation
Requirement ID: REQ-TASK-04
Rule: A task status must be one of todo, in_progress, or done.
Normal case: status = "todo" should be accepted.
Edge case: status = "DONE" should be rejected or normalized only if the spec allows it.
Failure case: status = "archived" should be rejected with a clear validation error.
```

> [!warning] normalization 必须有 Spec
> 大小写归一化不能由测试作者/Agent 自行决定；测试应暴露需要决策的语义。

#### 17.3 Integration Test Planning

| Integration | Verify |
|---|---|
| API + DB | valid request 创建正确 record/response |
| Auth + API | only authenticated |
| Validation + response | invalid 返回清晰错误且不写坏数据 |
| Service + external | success/failure/timeout |

> [!note] Integration 的边界
> 创建 task 同时涉及 request、validation、auth、persistence、response；只单测 validator 不能证明链路行为。

#### 17.4 End-to-End Test Planning

E2E 只覆盖决定 product usable 的关键 flow：login/create project/create task/update/view/permission boundary。

> [!tip] Practical Rule
> 用户会在 broken flow 时“强烈投诉”的路径值得 E2E；细小规则留 unit/integration，避免 E2E 过慢脆弱。

#### 17.5 Security Test Planning

| Risk | Test question |
|---|---|
| Unauthorized access | 访问不拥有的数据？ |
| Broken validation | unexpected/dangerous input？ |
| Leakage | error 泄露 private/system detail？ |
| Weak authz | normal user 做 admin action？ |

> [!warning] Denial path
> AI 常实现 happy path 忘记拒绝路径；每重要 feature 都要列 allowed/not allowed/rejected/not exposed。

#### 17.6 Performance Test Planning

原文 expectations：dashboard normal account `≤2 seconds`；task list `≥100 tasks` 不 freeze；search common query “quickly”（此项仍偏模糊）；external timeout 给 friendly message。

> [!warning] 原文内部质量差异
> “Search results should appear quickly”不符合前文 measurable rule，应在实际 Spec 中补具体 latency percentile/load，而非照用模糊词。

#### 17.7 Edge Cases and Failure Conditions

枚举法：empty、too long、duplicate、expired、unavailable、unauthorized、invalid、repeated action。

原文 Prompt：

```text
Using the requirement below, list the normal case, edge cases, and failure cases.
Do not write implementation code yet.
Requirement: A user can create a task inside a project they own.
Return the answer as a test planning table with:
case type, input, expected result, and risk covered.
```

> [!note] Repeated action
> 双击 submit 是常见边界，需决定 idempotency、防重复 UI 或 server-side dedup，而不是等生产出现重复记录。

#### 17.8 Test Specification Template

| Field | 内容 |
|---|---|
| Requirement ID | 如 REQ-LOGIN-01 |
| Scenario | 要验证的 behavior |
| Type | unit/integration/E2E/security/performance/edge/failure |
| Preconditions | 开始前条件 |
| Input/action | 用户/系统动作 |
| Expected result | correctness proof |
| Risk covered | 防什么问题 |
| Status | Planned/Written/Passing/Failing/Blocked |

> [!warning] Status 语义
> Planned 不等于 written，written 不等于 run，run 不等于 passing；门禁必须要求正确状态。

#### Practical Example: Planning Tests for ProjectBoard Login

Requirement：`REQ-LOGIN-01` valid email/password 登录并 redirect dashboard。

| Scenario | Type | Expected |
|---|---|---|
| valid | integration | session + dashboard |
| wrong password | integration/security | reject + safe error |
| empty email | unit/validation | credential check 前 reject |
| unregistered email | security | 不泄露 email exists |
| dashboard no login | E2E/security | redirect login |

原文 Prompt：

```text
You are helping me plan tests before code generation.
Requirement ID: REQ-LOGIN-01
Requirement: A registered user can log in with a valid email and password
and is redirected to the dashboard.
Create a test specification table with:
- normal case
- edge cases
- failure cases
- security cases
- expected result for each case
Do not write implementation code yet.
```

> [!warning] 未覆盖项
> 示例未含 rate limiting、session expiry、CSRF/cookie 等；若这些在 scope，应有独立 requirements 与 tests，不能默认包含。

#### Chapter Checklist

- [ ] tests before implementation。
- [ ] 分清 unit/integration/E2E/security/performance。
- [ ] edge/failure 先于 code。
- [ ] test matrix 连接 Req ID 与 evidence。
- [ ] Agent code 有明确 quality gate。

> [!question] Test level 选择
> 同一 permission rule 哪部分用 unit、integration、E2E？各自证明什么，避免重复什么？

#### Review Questions

> [!question] 自测
> 1. 后写 tests 如何隐藏 requirement mistake？
> 2. Unit vs E2E 何时选？
> 3. edge/failure 区别？
> 4. AI code 为什么尤其需 security tests？
> 5. Test Spec 字段？

#### Practical Exercises

一条 requirement 写 normal/edge/failure；password reset matrix；写只生成 tests 不写 implementation 的 Prompt；找缺失 security/performance case。

> [!tip] 验收
> 每个 test 必须有具体 input、expected、Req ID 和 risk，拒绝 `should work`。

#### In Summary

> [!abstract] 本章结论
> 先定义 evidence 再生成 code，可防 implementation 反向改写 requirement，并让 review 从观感转向证明。

### 18 Using AI to Generate and Improve Tests

> [!abstract] 本章主线
> AI 只负责从 approved acceptance criteria 草拟测试；人负责检查 requirement link、输入真实性、assertion 强度、failure/edge 覆盖、state stability，并删除 invented behavior。[[测试覆盖率]]不能替代有效断言。

#### Learning Objectives

> [!note] 测试生成闭环
> AC → AI draft → review shallow/invented → strengthen assertions/paths → trace to Req → run as gate。

#### 18.1 Prompting AI to Generate Test Cases

Prompt 必含 requirement、AC、target test level、output format。

```text
You are helping me generate tests from a software requirement.
Do not invent behavior outside the specification.
Requirement ID: [REQ-ID]
Requirement: [paste the requirement]
Acceptance Criteria:
[paste acceptance criteria]
Test Level: [unit / API / integration / UI]
Output Format:
- Test name
- Scenario
- Input
- Expected result
- Notes about edge cases
Generate only tests that directly prove the acceptance criteria.
```

> [!warning] `write tests` 太宽
> 模型会只测 happy path、忽略 edge，甚至生成能 pass 但不证明 requirement 的测试。

#### 18.2 Reviewing AI-Generated Tests

| Review | 问题 | 修复 |
|---|---|---|
| Req link | 证明哪条 Req/AC？ | 标 Req ID |
| Assertion | 检查具体结果？ | exact status/message/value/state |
| Failure | 错误时怎样？ | invalid/missing/permission/timeout |
| No invention | 是否测试 Spec 外行为？ | remove 或先 update Spec |
| Stable data | 可重复、可预测？ | controlled data + reset state |

> [!warning] 专业格式幻觉
> 命名、fixture、mock 看起来正规，不代表 assertion 有意义；评审中心是“它具体证明了什么 promise”。

#### 18.3 Avoiding Shallow Tests

Shallow tests 只确认 page loaded/function ran/response exists；强测试确认 exact promise。

原文 Prompt：

```text
Review the following test cases against the requirement and acceptance criteria.
Requirement: [paste requirement]
Acceptance Criteria: [paste criteria]
Current Tests: [paste tests]
Identify:
1. Tests that are too shallow
2. Missing success cases
3. Missing failure cases
4. Weak assertions
5. Any behavior that is not supported by the spec
Then rewrite the tests so each one proves a specific acceptance criterion.
```

> [!note] [[Mutation Testing]]视角
> 若把核心实现改错，test 仍通过，则 assertion 浅；原文未展开 mutation testing，此处仅作为复习联想，不替代原书内容。

#### 18.4 Testing Business Rules

| Item | Example |
|---|---|
| Rule | only active users create project |
| Allowed | active succeeds |
| Blocked | suspended gets permission error |
| Boundary | opening screen 后、submit 前变 suspended |
| Proof | blocked case 无 project record |

> [!warning] Rule conflict/boundary
> 只测 success 会遗漏状态在操作中变化、多个 rule 组合和 invalid combination。

#### 18.5 Testing Error Handling

| Error | Expected |
|---|---|
| empty email | clear required error |
| malformed email | format error |
| wrong credential | no session |
| unauthorized project | access error + hide private data |
| email provider unavailable | retry 或 failure，data 不损坏 |

> [!note] 精确错误证据
> 需 status code、message、side effect/recovery；“shows an error”仍太浅。

#### 18.6 Testing APIs

强 API test 同时检查 method、URL、request、status、body、validation、side effects。

```text
Use the following API contract to generate API test cases.
Do not add endpoints or fields that are not listed.
Endpoint: [method and path]
Purpose: [what it does]
Request Body: [fields and validation rules]
Success Response: [status code and body]
Error Responses: [status codes and bodies]
Side Effects: [database/session/email/etc.]
Return a table with test name, request input, expected status,
expected response body, and side effects to verify.
```

原文伪代码：

```python
def test_login_rejects_missing_password(api_client):
    response = api_client.post('/login', json={
        'email': 'ada@example.com'
    })
    assert response.status_code == 400
    assert response.json()['error'] == 'Password is required'
    assert response.json().get('session') is None
```

> [!warning] Negative side effect
> 除 `400` 和 message，还断言无 session；错误路径是否“不产生副作用”是可靠性的关键。

#### 18.7 Testing User Interfaces

UI test 关注 key flows 而非所有 pixel。输入：screen、action、visible result、failure action、error result。

示例：valid credentials → dashboard + username；wrong password → error、password field cleared、仍在 login page。

> [!warning] 不要测试 imaginary UI
> 给准确 labels/flows，防 Agent 假造 button 或 selector；视觉细节只有属于 requirement 时才测试。

#### 18.8 Practical Example: Generating Tests from Acceptance Criteria

原文 Prompt：

```text
Generate API test cases for REQ-AUTH-001.
Requirement: A user must be able to log in with a valid email and password.
Acceptance Criteria:
1. Correct credentials return status 200.
2. A session token is returned.
3. Incorrect password returns status 401.
4. Missing email or password returns status 400.
5. No session is created for failed login attempts.
Return the tests in a table with test name, input, expected status,
expected response, and side effect to verify.
```

| Test | Input | Status | Response | Side effect |
|---|---|---|---|---|
| valid | email/correct pw | 200 | token | session created |
| wrong pw | email/wrong | 401 | auth error | no session |
| missing email | pw only | 400 | email required | no session |
| missing pw | email only | 400 | password required | no session |
| unknown email | unknown/pw | 401 | same auth error | no session |

> [!warning] 只能按 Spec 加测试
> locked accounts、rate limit、trimming、expiry 只有先存在于 requirement/tech spec 才能加入；否则先更新 Spec。

#### Chapter 18 Checklist

- [ ] 给 AI Req+AC。
- [ ] 每 test 对具体 behavior。
- [ ] 删除 invented behavior。
- [ ] vague assertion 已强化。
- [ ] success/failure/validation/edge 都审查。
- [ ] business rules/error handling 覆盖。
- [ ] request/response contracts 一致。
- [ ] UI tests 聚焦 key flows。

> [!question] Assertion audit
> 把 implementation 替换成固定 `200` response 后，哪些 tests 仍会通过？这些就是浅测试候选。

#### Review Questions

> [!question] 自测
> 1. `write tests` 为什么弱？
> 2. 接受 AI tests 前查什么？
> 3. shallow/useful 差异？
> 4. 为什么直接测 business rules？
> 5. API tests 如何保护 contracts？

#### Practical Exercises

为自己的 Req 写 3 AC；生成 unit/API/UI tests；标 strong/weak/missing/invented；重写一条浅测试；建 Test→Req 表。

> [!tip] 验收
> 强测试在实现错误时应失败，并指向一个明确 promise，而非只执行代码。

#### In Summary

> [!abstract] 本章结论
> AI 加速 test drafting，人保证测试真能否证错误实现；质量来自强 assertion、负路径、副作用和 traceability。

### 19 Debugging AI-Generated Software

> [!info] 标题抽取说明
> 题名紧随 `Chapter 19` 在正文出现，未标独立 `H1`；按原文记录。

#### Learning Objectives

> [!abstract] 本章主线
> [[调试]]流程：reproduce → evidence → compare Spec → root cause → one-cause patch → old+new tests → Spec/prevention update。禁止用 `try again` 或整功能重写替代诊断。

#### 19.1 Why AI-Generated Code Fails

AI code 多因 ordinary engineering reasons 失败：misread business rule、missing edge、weak validation、wrong shape、happy path only；polished syntax 会掩盖这些问题。

> [!warning] Beginner Rule
> 不凭记忆 debug。先写 failure、expected、actual、evidence，再改 code。

#### 19.2 Common AI Coding Mistakes

> [!info] 原文该节为图表索引，语料无具体分类文本
> 该节只有“常见 AI 编码错误及首个证据”的 Figure 19.2 引导，没有抽取出图中条目。可从上下文**推断**图表围绕 unclear spec、hidden assumption、missing edge、weak validation/error handling 展开，但不据此伪造原图分类。

#### 19.3 Debugging with Logs and Stack Traces

Log 说明 failure 前系统在做什么；stack trace 指示 runtime error location；都不自动等于 root cause。读 failure bottom-to-top，再问 receive/expect/do/first divergence。

```text
Requirement ID: AUTH-REQ-03
Expected: valid email/password receives session token.
Actual: 500 Internal Server Error.
Log: TypeError: cannot read property "id" of null
Likely area: user lookup, password check, or token creation.
```

> [!warning] Symptom vs root cause
> 出错行可能是 `user.id`，根因却是 missing-user behavior 未在 Spec/validation 中定义。

#### 19.4 Asking AI for Root Cause Analysis

```text
Root-Cause Prompt Template
You are debugging one feature only.
Feature: [feature name]
Requirement ID: [requirement ID]
Expected behavior: [what should happen]
Actual behavior: [what happened]
Evidence: [log, stack trace, failing test, or error message]
Relevant files or functions: [list only what matters]
Task:
1. Explain the most likely root cause.
2. List two alternative causes to check.
3. Do not rewrite code yet.
4. Suggest the smallest safe fix.
5. State which test should prove the fix.
```

> [!note] Diagnosis mode
> 先评审 diagnosis，再单独授权 patch；分离 reasoning 与 write action，防一个 bug 引发无关改写。

#### 19.5 Fixing Broken Assumptions

| Assumption | Risk | Spec update | Test |
|---|---|---|---|
| user always exists | null | missing-user behavior | invalid email |
| token always valid | unauthorized | expiry rule | expired token |
| API field always present | crash/bad data | required fields | missing field |
| password always supplied | weak validation | empty input rule | empty password |

> [!warning] 四件同步
> code、test、requirement、agent instruction 一起更新；只 patch code 会让后续 Agent 再次引入同一假设。

#### 19.6 Preventing Repeated Errors

Serious bug 最少产生：1 regression test、1 debugging-spec note、1 requirement/Tech Spec/instruction correction。

- test fix 前 fail、后 pass；
- requirement 清晰解释 expected behavior；
- Tech Spec 写 system rule；
- Agent instruction 警示旧 mistake；
- future edit 不能 silent regression。

> [!note] [[回归测试]]证据
> 只在修复后写一个永远通过的 test 不够；必须能证明修复前复现同一 failure。

#### 19.7 Creating a Debugging Specification

```text
Debugging Specification Template
Bug ID: [BUG-001]
Related Requirement: [REQ-ID]
Feature: [feature name]
Symptom: [what failed]
Expected Behavior: [what should have happened]
Actual Behavior: [what happened instead]
Evidence: [logs, stack trace, failing test, screenshot description, or reproduction steps]
Root Cause: [the real cause, not just the error message]
Smallest Safe Fix: [what changed]
Regression Test: [test name or test case]
Spec Update Needed: [requirement, technical spec, API contract, or agent instruction]
Prevention Note: [what you will not repeat]
```

> [!warning] Root Cause 不能抄 error message
> `null pointer` 是 symptom；“lookup may return null but code/Spec assumes object”才是可预防原因。

#### 19.8 Practical Example: Debugging a Broken Authentication Flow

```text
Requirement: AUTH-REQ-04
Expected: Invalid credentials return a safe authentication error.
Actual: Unknown email causes a server error.
Evidence: user is null before password comparison.
Root cause: code assumes the user lookup always returns a user object.
Smallest safe fix: check for missing user before password comparison.
Regression test: unknown email returns 401 with a generic error message.
```

> [!note] 深层修复
> 不只是补 null check，还要把 unknown email behavior 写进 requirement，降低重复犯错空间。

#### Practical Workflow: Debugging One AI-Generated Feature

1. reproduce → clear description。
2. collect logs/traces/failing tests → evidence。
3. compare requirement → gap/contradiction。
4. AI root-cause analysis only → diagnosis。
5. patch one cause → controlled fix。
6. run old+new tests → proof。
7. update Spec/prevention → future guardrail。

> [!warning] One cause at a time
> 同时尝试多个 fix 会破坏因果判断和 rollback，尤其 Agent 容易顺手重构。

#### Key Takeaways

- evidence first，rewrite last。
- stack trace 定位 symptom，Spec 可能是 root cause。
- fix 完成条件是 code/tests/Spec 一致。

> [!note] Bug 是流程反馈
> 生产/测试 failure 应回流到 source of truth，而不是只消失在 patch commit 中。

#### Review Questions

> [!question] 自测
> 1. 为什么先诊断再 rewrite？
> 2. stack trace/root cause 差异？
> 3. bug fix 为什么更新 test+Spec？
> 4. root-cause Prompt 输入？
> 5. debugging spec 如何防重复？

#### Practical Exercises

为 registration failure 写 debugging spec；错误 status API root-cause Prompt；列 password reset 三 assumptions；expired token regression idea；审一份 Spec 的模糊 bug 源。

> [!tip] 验收
> 每个 exercise 都必须从 evidence 连接到 correction，不能只有“修复代码”。

#### In Summary

> [!abstract] 本章结论
> 调试是受控证据过程；把每次 failure 转成 regression proof 和 Spec correction，项目才真正“学会”。

### 20 Code Review and Refactoring with AI Agents

> [!warning] 原文标题噪声
> 章首下划线 `H2` 是版式分隔，无知识文本。

#### Learning Objectives

> [!abstract] 本章主线
> AI code review 依次检查 requirement fit → architecture → security/validation → performance → maintainability；refactor 必须冻结 approved behavior，one goal/one area，一步一测。

#### 20.1 Why AI Code Still Needs Review

Requirement 定 behavior，Tech Spec 定 location/structure，test plan 定 proof，review 检查三者同时满足。

> [!warning] Beginner Rule
> 不问“looks okay？”；问“满足哪个 Req、Decision、Test？” Compile 和几个简单 tests 都不能证明 requirement-complete。

#### 20.2 Reviewing Code Against Requirements

| Item | Question |
|---|---|
| Behavior | exact req，还是 guessed version？ |
| AC | 哪个 condition 证明？ |
| Role | allowed actor 正确？ |
| Failure | 无法完成时怎样？ |
| Traceability | Req/Task ID？ |

原文 Prompt：

```text
Review this code only against the listed requirements.
Identify each requirement that is fully satisfied, partially satisfied,
missing, or implemented with extra behavior that was not requested.
```

> [!warning] Style 审查后置
> 代码优雅但漏 email verification 仍是失败；先 correctness/scope，再 style。

#### 20.3 Reviewing Code Against Architecture

| Layer | Responsibility |
|---|---|
| Controller | input → service → response |
| Validation | business logic 前 reject invalid |
| Service | business rules/use case coordination |
| Data | clear boundary 下 persistence |
| Error layer | expected failures → safe responses |

> [!note] Refactor 原因
> 不因“ugly”重构，而因 boundary 破坏会妨碍 reliable change。

#### 20.4 Reviewing Security and Validation

检查 identity、permission、missing/malformed/dangerous input、secrets、safe/useful errors。

```text
Inspect this module for authentication, authorization, validation,
secrets exposure, and unsafe error handling.
Do not rewrite the code yet.
Return a table of risks, severity, and suggested fixes.
```

> [!warning] Review-before-rewrite
> 先 risk/severity/evidence，再批准 fix；避免 security review 变成大范围 AI rewrite。

#### 20.5 Reviewing Performance

| Risk | Check |
|---|---|
| repeated query | loop 内 DB？ |
| overfetch | 不需要 fields/records？ |
| network | request 依赖多次 external calls？ |
| no limits | unlimited records？ |
| blocking | heavy work 应否 background？ |

> [!warning] 不做无目标 optimization
> 只有 faster response/lower cost/fewer failures/easier scale 等明确 goal 才 refactor；禁止 `optimize everything`。

#### 20.6 Refactoring Without Breaking Features

1. 从 passing tests/clear expected behavior 开始。
2. 选一个 goal（如 validation 与 business 分离）。
3. 只改 selected file/function。
4. 运行 relevant checks，对比 before/after。
5. behavior 不变才接受。

```text
Refactor only the selected API module.
Preserve all existing behavior and response shapes.
Do not add new features.
Separate validation from business logic.
After the refactor, explain what changed
and list which tests should still pass.
```

> [!warning] `should pass` 不是 `passed`
> Agent 报告 tests “应通过”后仍需真实运行，并检查 response shape 与 side effects。

#### 20.7 Creating a Code Review Checklist

##### Code Review Checklist Template

```text
Code Review Checklist
Feature or module:
Requirement IDs:
Task IDs:
Reviewer:
[ ] Requirement behavior is complete.
[ ] Acceptance criteria are covered.
[ ] Architecture boundaries are respected.
[ ] Input validation and authorization are present.
[ ] Errors are safe and useful.
[ ] Performance risks are checked.
[ ] Tests still pass after refactoring.
```

> [!note] Checklist 抵抗注意力偏差
> 无 checklist 时，人容易只看命名/格式；固定顺序保证 security、failure、traceability 不漏。

#### 20.8 Practical Example: Refactoring an AI-Built API Module

Requirement：authenticated project member 可在 selected project 建 required-title task；non-member 禁止。

##### Before Review: AI-Built Draft

```python
@app.post('/projects/{project_id}/tasks')
def create_task(project_id, request):
    user = get_current_user(request)
    data = request.json()
    task = Task(
        project_id=project_id,
        title=data.get('title'),
        status='todo'
    )
    db.session.add(task)
    db.session.commit()
    return {'id': task.id, 'title': task.title, 'status': task.status}
```

缺口：title empty、membership、project existence、controlled errors 均缺；controller 混合 validation/business/persistence。

##### After Refactoring: Safer Structure

```python
def validate_task_input(data):
    title = data.get('title', '').strip()
    if not title:
        raise ValidationError('Task title is required.')
    return {'title': title}


def create_task_for_project(project_id, user_id, data):
    if not is_project_member(project_id, user_id):
        raise PermissionError('You cannot add tasks to this project.')
    clean_data = validate_task_input(data)
    task = Task(project_id=project_id, title=clean_data['title'], status='todo')
    db.session.add(task)
    db.session.commit()
    return task


@app.post('/projects/{project_id}/tasks')
def create_task(project_id, request):
    user = get_current_user(request)
    try:
        task = create_task_for_project(project_id, user.id, request.json())
        return {'id': task.id, 'title': task.title, 'status': task.status}
    except ValidationError as error:
        return {'error': str(error)}, 400
    except PermissionError as error:
        return {'error': str(error)}, 403
```

测试：empty title `400`；non-member `403`；member create status `todo`；controller delegates。

> [!warning] 示例仍非完整生产实现
> 原要求说 task belongs selected project，但示例没有显式验证 project existence；还需根据 API Spec 规定 `404/403`，不能把演示代码当完整模板。

#### Practical Workflow: Reviewing and Refactoring AI Code

1. identify Req/AC。
2. requirement fit before style。
3. boundaries/security。
4. defects 写具体 comments。
5. one refactoring goal。
6. one area Agent refactor。
7. tests + behavior diff。
8. clearer structure 若成为决策，更新 Spec。

> [!warning] Spec update 的边界
> Refactor 一般不改 external behavior；只有 approved architecture clarification 才更新 Tech Spec，不能用代码现状自动覆盖原 Spec。

#### Key Takeaways

- AI output confident but incomplete。
- review 顺序固定，refactor 小步且由 tests 冻结行为。
- checklist 让质量可重复。

> [!note] Review 是 human-in-the-loop gate
> Agent 可 self-review，但合并权、风险接受和 Spec 变更批准仍属于人。

#### Review Questions

> [!question] 自测
> 1. 为什么 requirement fit 先于 style？
> 2. architecture fit 与 formatting 差异？
> 3. validation 为什么在 business logic 前？
> 4. 哪种 refactor request 不安全？
> 5. checklist 如何提高质量？

#### Practical Exercises

为 login endpoint 写 3 review questions；registration checklist；选一个 safe refactor goal；写 preserve behavior 的 Prompt。

> [!tip] 验收
> Prompt 必须写冻结 behavior、allowed area、tests、report，不用 broad `clean up`。

#### In Summary

> [!abstract] 本章结论
> Code review 保护需求与风险，refactor 把 draft 变 maintainable；两者都要在 small diff、stable tests、clear boundaries 下进行。

---

## Part V Security, Reliability, and Production Workflows

### 21 Security-First Spec-Driven Engineering

> [!info] 标题抽取说明
> 本章题名位于正文而非独立 `H1` 标记；按原文记录。

#### Learning Objectives

> [!abstract] 本章主线
> Security 不是 “make it secure”，而是 code 前写明 identity、permission、valid input、data minimization、secret boundary、safe errors，再用 acceptance tests 证明 deny paths。

#### 21.1 Why Security Must Start in the Specification

`create login page` 不自动包含 expiry、role checks、password rule、rate limit、secret handling、safe errors。

> [!warning] 可测安全规则
> Security wish 不可 review/test/implement；必须写 protected asset、allowed actor、input、non-disclosure、failure behavior。

#### 21.2 Authentication Requirements

| Area | Requirement |
|---|---|
| Access | verified email/password 后访问 private data |
| Session | inactivity 后 defined expiry |
| Password | never plaintext stored/logged |
| Recovery | reset link expires，不泄露 account exists |
| Logout | account menu end current session |

原文 Prompt：

```text
Using the product requirements below,
identify every place where the system must verify user identity.
Convert each identity requirement into a clear authentication rule,
acceptance criterion, and test idea.
Do not invent extra features.
```

> [!note] Authentication 回答 who
> 系统不能 assume identity；verify、controlled session、safe end 都应有 Spec。

#### 21.3 Authorization and Role-Based Access Control

Authentication 是 who；authorization 是 allowed what。

| Action | Owner | Admin | Member | Viewer |
|---|---:|---:|---:|---:|
| Create project | Yes | Yes | No | No |
| Create task | Yes | Yes | Yes | No |
| Edit any task | Yes | Yes | No | No |
| Edit own task | Yes | Yes | Yes | No |
| Invite users | Yes | Yes | No | No |
| View billing | Yes | No | No | No |

原文 defensive 示例：

```python
# Defensive authorization example for a task feature
# The rule is simple: check the user's role before allowing the action.
ALLOWED_TO_CREATE_TASK = {"owner", "admin", "member"}

def can_create_task(user, project):
    if user is None:
        return False
    if user.project_id != project.id:
        return False
    return user.role in ALLOWED_TO_CREATE_TASK
```

> [!warning] RBAC 不等于完整授权
> 示例把 `user.project_id` 视为单值；若用户可属多项目，应按 membership model 检查。真正规则以 data/Tech Spec 为准。

#### 21.4 Input Validation

| Input | Rule | Error |
|---|---|---|
| title | required；trim；`3–120` | clear range message |
| due date | optional；若有须 valid future | no save |
| project ID | required；current user accessible | safe not-found/access-denied |
| role | approved value | reject unknown |

> [!warning] Boundary validation
> 每个 form/API/upload/search/config 都是 input boundary；frontend validation 只改善 UX，backend 必须独立执行。

#### 21.5 Data Protection

| Area | Rule |
|---|---|
| Minimization | 不收集 feature 不需要的 personal data |
| Storage | approved protection mechanism |
| Transport | protected application channels |
| Logging | 不记 password/token/reset link/full secret |
| Retention | 按 product Spec 的 retention/delete |

> [!note] Data 生命周期
> Collect/store/access/transport/log/retain/delete 都需规则；只写 encryption 不等于 data protection 完整。

#### 21.6 Secrets Management

```dotenv
# Example environment template with placeholders only
# Keep this inside documentation as a pattern, not as real credentials.
APP_ENV=development
DATABASE_URL=<set_in_your_local_environment>
JWT_SIGNING_KEY=<set_in_your_local_environment>
EMAIL_API_KEY=<set_in_your_local_environment>
```

原文 Prompt：

```text
Review this specification and identify every value that should be treated as a secret.
For each one, state where it should be configured,
where it must not appear,
and how the code should refer to it without exposing it.
```

> [!warning] 示例也不能放真 key
> Source、template、screenshot、log、example output 都是泄漏面；文档只用 placeholder。

#### 21.7 Secure Error Handling

| Problem | Safe response |
|---|---|
| Login fail | email/password incorrect |
| Denied | no permission |
| Server fail | something went wrong, retry later |
| Validation | value format invalid |

> [!warning] 双责任
> external message 支持 recovery 且不泄密；internal log 含诊断 context 但必须排除 secrets/private data。

#### 21.8 Security Review Checklist

##### Security Review Checklist Template

- [ ] protected feature 有 authentication rule。
- [ ] sensitive action 有 authorization。
- [ ] role permissions 表格化。
- [ ] input rules specific/testable。
- [ ] backend validation required。
- [ ] sensitive data 不多余 log/return。
- [ ] secrets 不在 source/examples。
- [ ] error safe + recoverable。
- [ ] security requirements link tests。
- [ ] Agent 禁止添加 unapproved access paths。

> [!tip] 三次使用
> implementation 前、AI code 后、deployment 前均执行，而非一次性文档。

#### 21.9 Practical Example: Writing a Security Spec for a SaaS App

Feature：invite team member；需补 who、assigned role、data exposure、unauthorized behavior。

| Area | Spec |
|---|---|
| Authn | signed-in only |
| Authz | Owners/Admins only |
| Role | Admin/Member/Viewer |
| Validation | valid email + not already project member |
| Protection | invitation token 不进 logs/errors |
| Error | safe access denied |
| Tests | allowed/disallowed/invalid/duplicate/safe error |

##### Security Specification Excerpt

```text
Feature: Invite team member to project
Requirement ID: SEC-INVITE-001
Only authenticated project Owners and Admins can invite a new team member.
Acceptance criteria:
1. A signed-out user cannot send an invitation.
2. A Viewer cannot send an invitation.
3. A Member cannot send an invitation.
4. An Owner or Admin can invite a user with a valid email address.
5. The system does not expose invitation tokens in logs or error messages.
6. Unauthorized requests return a safe access-denied response.
```

原文 Agent Prompt：

```text
Using the security specification above,
create only the tests for the invite-team-member feature.
Do not implement the feature yet.
Include tests for authentication, authorization, validation,
duplicate invites, and safe error responses.
```

> [!note] Security-first sequence
> protective rule → AC → tests → implementation。Agent 不决定 policy。

#### Key Takeaways

- authentication/authorization 分离。
- RBAC table 给 precise boundary。
- validation 发生在所有 boundary，secret 用 safe config，error 分内外。

> [!warning] Security checklist 不是威胁建模替代品
> 原书给 beginner baseline；高风险系统还需 [[威胁建模]]、专业评审与合规要求，不能因 checklist 通过即宣称绝对安全。

#### Review Questions

> [!question] 自测
> 1. `make it secure` 为什么无用？
> 2. authn/authz 差异？
> 3. backend 为何重复 validation？
> 4. 哪些值是 secrets？
> 5. safe error 的判据？

#### Practical Exercises

task app 的 3 authn requirements；Owner/Admin/Member/Viewer 6 actions matrix；create-project validation+errors；delete-project security spec。

> [!tip] 验收
> 每个 allow rule 都有至少一个 deny test，每个 secret/data rule 都有 non-disclosure check。

#### In Summary

> [!abstract] 本章结论
> Security-first 是把安全政策从模型默认值提升为 approved/testable Spec，并贯穿设计、测试、实现、review 与 deployment。

### 22 Reliability and Error Handling

#### Learning Objectives

| 目标 | 为什么重要 |
| --- | --- |
| Define reliability in practical software terms | 避免 “make it stable” 之类模糊目标，换成可测行为 |
| Plan how your system should behave when something fails | 引导 AI 生成安全恢复，而不是随机错误处理 |
| Write logging, timeout, retry, queue, and error-message requirements | 让失败可见、可诊断、可恢复 |
| Create a reliability specification template | 未来项目可复用同一套可靠性规划方法 |

> [!abstract] 本章主线
> 可靠性不是 “不失败”，而是 **以受控、可理解、可恢复的方式失败**。Spec 要在 code 生成前就写清失败状态、恢复路径、日志、重试、超时、队列与用户可见错误消息。

> [!info] 图表索引
> Figure 22.1 Reliability improves when failure behavior is specified before implementation；Figure 22.2 Every important error state should have a recovery path；Figure 22.3 A background job needs status, retries, failure handling, and logs。（语料仅有图注，无图）

#### 22.1 What Reliable Software Means

Reliable software = 失败得 **controlled / understandable / recoverable**。

> [!warning] 只给 happy path 的代价
> 只说 “build a feature” 时，Agent 会专注 happy path（输入全部合法、服务全部响应、DB 全部成功）。真实用户与真实系统不会长期停留在 happy path。

| Reliability quality | What you specify | Simple example |
| --- | --- | --- |
| Availability | 某个部分变慢时该功能是否继续响应 | 通知服务失败，主任务仍应保存成功 |
| Recoverability | 失败后如何回到安全状态 | 支付确认失败，订单标记 pending 而非 successful |
| Observability | 记录什么以便理解失败 | 记录 request ID、action、user role、error type |
| Predictability | 已知失败条件下行为是否一致 | 非法输入总是返回同一套 validation 响应格式 |
| User clarity | 出错时用户看到什么 | 显示有帮助的提示，不暴露 stack trace 或 secrets |

#### 22.2 Designing for Failure

每个重要功能实现前先问：**“What can go wrong here, and what should the system do next?”**

> [!tip] Spec Rule
> 不要把可靠性写成愿望。写成具体规则：**“If X fails, the system must do Y, record Z, and show message M.”**

| Failure source | Question to ask | Example recovery rule |
| --- | --- | --- |
| User input | 缺失/非法/意外数据怎么办？ | 拒绝请求并给出字段级校验消息 |
| Database | 写失败或太慢怎么办？ | 不显示成功；返回 retry-safe error 并记录失败 |
| Network | 请求超时怎么办？ | 用 timeout 规则，允许用户安全重试 |
| External service | 第三方 API 不可用怎么办？ | 把动作入队稍后处理，或标记 pending |
| Background job | 用户已离开页面后任务失败怎么办？ | 存储 job 状态，安全则重试，并暴露最终结果 |

#### 22.3 Error States and Recovery Paths

- **Error state**：系统无法继续正常运行的**命名**状态。
- **Recovery path**：系统应如何响应的规则。

> [!note] 为什么先给地图
> 不要让 AI Agent 在编码过程中**发明**恢复行为。先给它一份小的 “expected failure states” 地图。

| Error state | Recovery path | What to test |
| --- | --- | --- |
| Invalid login input | 拒绝请求并显示字段级反馈 | 提交空密码返回 validation error |
| Wrong credentials | 返回安全消息，不暴露哪个字段错 | 邮箱错与密码错产生同一条消息 |
| Database timeout | 停止请求、记录超时、请用户重试 | 模拟超时不会显示登录成功 |
| Expired session | 重定向到登录并保留下一个安全目标页 | 受保护路由重定向而不是崩溃 |

#### 22.4 Logging Requirements

没有日志 → debugging 变成猜测；日志质量差 → 有数据仍看不懂。

> [!warning] 日志也是安全边界
> 日志不得暴露 password、token、private key 或敏感个人数据。

| Log requirement | Good practice |
| --- | --- |
| Event name | 清晰命名，如 `AUTH_LOGIN_FAILED`、`JOB_RETRY_SCHEDULED` |
| Severity | 一致使用 `info` / `warning` / `error` / `critical` |
| Request or correlation ID | 附带 request ID，便于把相关事件串起来追踪 |
| Safe context | 记录 user ID、role、action，但避免 secrets 与原始凭证 |
| Failure reason | 记录 error type 或安全 error code，不做敏感全量 dump |
| Outcome | 记录系统是 recovered / retried / queued / stopped safely |

> [!tip] Prompt Box: Ask AI for Logging Rules
> Using the reliability requirements below, propose safe logging rules for this feature. Include event names, severity levels, useful context fields, and fields that must never be logged. Do not write implementation code yet.

#### 22.5 Retry Logic and Timeouts

> [!warning] 无规则重试的后果
> Agent 若自行加重试，可能重试不安全操作、产生重复记录、或掩盖真实问题。Spec 必须说明哪些操作**可安全重试**、哪些必须**立即停止**。

| Decision | Beginner-friendly rule |
| --- | --- |
| Timeout | 设置最长等待时间，系统不会永久挂起 |
| Retry count | 限制重试次数，不无限重试 |
| Retry delay | 重试前短暂等待，不连续猛打同一服务 |
| Idempotency | 只重试不会产生重复有害副作用的操作 |
| Stop condition | 定义何时放弃并报告受控失败 |

```
Reliability Rule Example: External Email Service
- Timeout: stop waiting after 5 seconds.
- Retry: retry up to 2 times for temporary network errors.
- Do not retry: invalid email address or rejected permission.
- If retries fail: mark the email as pending_review.
- Log: EMAIL_SEND_FAILED with request_id, user_id, and safe error_code.
- User message: "Your action was saved, but the email could not be sent yet."
```

#### 22.6 Background Jobs and Queues

- **Background job**：发生在即时用户请求之外的工作。
- **Queue**：工作等待 worker 处理的地方。
- 典型用途：发邮件、处理上传、生成报表、同步记录、调用第三方服务。

| Queue requirement | What you define |
| --- | --- |
| Job name | 该 job 执行什么工作 |
| Trigger | 什么事件创建该 job |
| Input data | job 所需的最小安全数据 |
| Retry rule | 何时、如何重试 |
| Failure state | 无法完成时存储什么状态 |
| User visibility | 用户能否看到 pending / failed / completed 状态 |

#### 22.7 User-Friendly Error Messages

用户友好错误消息 = 用直白语言说明发生了什么 + 告诉用户下一步能做什么；**不暴露内部技术细节**。

| Weak message | Better message | Why it is better |
| --- | --- | --- |
| `DatabaseError: connection refused` | We could not save your changes right now. Please try again. | 可理解，且不泄露内部信息 |
| `Invalid request` | Please enter a project name before saving. | 准确告诉用户要改什么 |
| `Unauthorized` | You do not have permission to edit this project. | 说清问题而不暴露安全细节 |
| `Job failed` | Your report could not be generated. You can try again or contact support. | 给出下一步动作 |

#### 22.8 Reliability Specification Template

```
Reliability Specification Template
Feature Name:
Requirement ID:
Normal Behavior:
Important Failure States:
- Failure State 1:
  - Trigger:
  - Recovery Path:
  - User Message:
  - Log Event:
  - Test Case:
- Failure State 2:
  - Trigger:
  - Recovery Path:
  - User Message:
  - Log Event:
  - Test Case:
Timeout Rules:
Retry Rules:
Background Job Rules:
Queue Failure Rules:
Data Safety Rules:
Monitoring or Alerting Notes:
Definition of Done:
- All expected failure states are handled.
- Logs are safe and useful.
- User-facing errors are clear.
- Tests cover normal behavior and failure behavior.
```

> [!warning] 原文标题噪声
> 语料中该模板被重复抽取 3 次（`Reliability Specification Template` 段落出现重叠），上面按原样保留一份；另外 22.8 小节标题在语料中为重复出现的 `H2`。

#### Practical Example: Reliability Spec for Report Generation

| Spec item | Example |
| --- | --- |
| Normal behavior | 用户请求报表时创建 background job 并显示 Pending |
| Timeout rule | 生成超过 60 秒则保持 pending，继续后台执行 |
| Retry rule | 临时性失败最多重试 2 次 |
| Failure state | 全部重试失败则标记 Failed，允许用户重试 |
| Log event | `REPORT_GENERATION_FAILED` with `request_id`, `project_id`, `user_id`, safe `error_code` |
| User message | Your report could not be generated. Please try again. |
| Test case | 模拟 worker 失败，确认报表状态变为 Failed |

> [!tip] AI Agent Instruction
> Implement the report generation reliability behavior exactly as specified. Do not invent additional failure states. Add tests for pending, completed, failed, retry, and user-visible status behavior before changing production code.

#### Reliability Review Checklist

| Check | Yes/No |
| --- | --- |
| Each important feature has known failure states. | |
| Each failure state has a recovery path. | |
| Timeouts are defined for slow operations. | |
| Retry rules are limited and safe. | |
| Background jobs have status and failure handling. | |
| Logs are useful and do not expose secrets. | |
| User-facing error messages are clear and safe. | |
| Tests cover both normal behavior and failure behavior. | |

> [!question] Review Questions
> 1. 为什么 “可靠软件” 不等于 “从不失败的软件”？
> 2. error state 与 recovery path 的区别？
> 3. 为什么不受控的重试逻辑会制造新问题？
> 4. 日志中不应该放什么？
> 5. 为什么用户可见错误消息要在实现前指定？

#### Practical Exercises

| Exercise | What to do |
| --- | --- |
| Exercise 1 | 从当前项目中选一个功能，列出 3 个可能的失败状态 |
| Exercise 2 | 为上述每个失败状态写 recovery path、log event、user message |
| Exercise 3 | 用可靠性模板为 file-upload 功能写一份完整 reliability spec |
| Exercise 4 | 让 AI Agent review 你的 reliability spec 找缺失失败状态，**在让它写代码之前** |

#### In Summary

> [!abstract] 本章结论
> 可靠性不是编码之后补的，而是通过定义 “正常行为中断时会发生什么” 设计出来的。下一章进入 deployment 与 DevOps workflow：environments、configuration、CI/CD、containers、migrations、rollback、release checks。

### 23 Deployment Planning and DevOps Workflows

> [!info] 标题抽取说明
> 本章题名 `Deployment Planning and DevOps Workflows` 位于正文（语料 6340–6341 行）而非独立 `H1` 标记，且重复两次；按原文记录。

#### Learning Objectives

| 目标 | 为什么重要 |
| --- | --- |
| Plan deployment before implementation begins | Agent 面向真实发布约束构建，而不只是本地可跑 |
| Define environments, configuration, and release gates | 减少从 development 到 production 的意外 |
| Describe CI/CD without depending on an external repository | 把流程理解为可复现的工程过程，而非绑定某平台 |
| Prepare Docker, database migration, and rollback plans | 发布更安全、更易恢复 |
| Use a deployment checklist for AI-built applications | 把部署变成受控质量门禁 |

> [!abstract] 本章主线
> “代码在我机器上能跑” 不等于完成。完成 = 能安全发布、正确配置、发布后可监控、出事能回滚。**永远不要让 AI Agent 写出没有清晰发布路径的代码**（[[CI/CD]]）。

#### 23.1 Why Deployment Must Be Planned Early

等到代码写完再想部署，通常会发现：硬编码配置、手工改库、缺失环境变量、只在某台机器上成立的假设。

> [!tip] Practical Rule
> 不要在代码已经很乱之后再让 Agent “make this production ready”。**在实现开始前**就给它部署需求。

部署计划回答 5 个问题：

1. Where will the application run?
2. What configuration does it need?
3. How will it be built and tested before release?
4. How will you know the deployment succeeded?
5. How will you recover if it fails?

> [!info] 图表索引
> Figure 23.1 Deployment planning gives you a controlled release loop instead of a risky final step；Figure 23.2 A release should move through environments only after passing clear gates；Figure 23.3 A rollback decision should be based on clear health checks and error limits。（语料仅有图注）

#### 23.2 Environment Setup

Environment = 应用在特定目的下运行的地方。**把 “在哪里构建” / “在哪里验证” / “用户依赖哪里” 分开**。

| Environment | Purpose | Typical Data | Release Rule |
| --- | --- | --- | --- |
| Local | 开发时构建与运行 | Small fake data | Fast changes are allowed |
| Test | 跑自动化检查、验证预期行为 | Controlled sample data | Only tested changes move forward |
| Production | 真实用户依赖该环境 | Real user data | Only reviewed, deployable changes enter |

> [!note] Beginner Translation
> Environment 不只是一台服务器，它是**一份关于代码在该处应被多小心对待的承诺**。Local 可以灵活，Production 必须受控。

#### 23.3 Configuration Management

Configuration = **随环境变化而变化、但不改变代码**的值：数据库连接串、API URL、feature flag、日志级别、上传限制、邮件服务商设置。

> [!warning] AI 生成代码的典型错误
> 把环境相关值直接写进源文件。一旦硬编码，同一个应用就无法在 local / test / production 之间安全迁移。

```
# .env.example
APP_ENV=local
APP_PORT=3000
DATABASE_URL=replace_with_environment_database_url
JWT_SECRET=replace_with_secure_secret
LOG_LEVEL=info
FEATURE_REPORT_EXPORT=false
```

| Config Key | Purpose | Example Value | Security Note |
| --- | --- | --- | --- |
| `APP_ENV` | 标识当前环境 | `local/test/production` | Not secret |
| `DATABASE_URL` | 连接数据库 | database connection string | Secret in production |
| `JWT_SECRET` | 签名认证 token | long random value | Must never be printed in logs |
| `LOG_LEVEL` | 控制日志详细程度 | `info/warn/error` | Avoid debug in production |

#### 23.4 CI/CD Pipeline Planning

CI/CD = continuous integration / continuous delivery，即**发布前检查代码的可复现路径**。本书刻意不依赖任何外部仓库/平台，只讲 workflow。

| Pipeline Stage | Question It Answers | Example Command | Gate |
| --- | --- | --- | --- |
| Install | 依赖能否安装？ | `npm install` | No missing dependencies |
| Lint | 代码是否遵守基本规则？ | `npm run lint` | No blocking style or syntax errors |
| Test | 预期行为是否仍然成立？ | `npm test` | All required tests pass |
| Build | 能否打包发布？ | `npm run build` | Build completes without errors |
| Smoke Test | 应用能否启动并响应？ | `npm run smoke` | Basic endpoint or page works |

> [!tip] Prompt Box: Ask the Agent for a Pipeline Plan
> Use this prompt after you have requirements, technical specs, and a test plan:
> “Using the requirements, technical specification, and test plan below, create a simple deployment pipeline. Include install, lint, test, build, smoke test, deployment verification, and rollback readiness. Do not assume any external repository. Keep the steps executable from the project folder.”

#### 23.5 Docker and Containerization

容器把应用和它运行所需的指令打包在一起，缩小 “it works here” 与 “it works there” 的差距。

> [!warning] 不要只说 “give me a Dockerfile”
> 要说明 runtime、port、build command、startup command、environment variables、health check 期望。

```dockerfile
# Example Dockerfile for a simple Node.js web app
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

> [!note] 原文自评
> 该示例刻意简化；真实项目需匹配应用类型、安全要求与部署环境。要点是：**容器行为应在 Agent 写发布文件之前就被指定**。

#### 23.6 Database Migration Planning

Migration = 对数据库结构的受控变更（加表、改列名、建索引、加必填字段）。风险在于**代码与数据库必须以正确顺序变更**。

| Migration Question | Why It Matters | Spec Example |
| --- | --- | --- |
| Is the migration reversible? | schema 无法回到先前状态时回滚更难 | Provide an up and down migration |
| Will existing data break? | 旧数据可能不满足新规则 | Backfill missing values before making the field required |
| Can code and database deploy safely? | 代码可能依赖尚不存在的列 | Deploy schema change before code that depends on it |
| Is downtime required? | 某些变更会锁表或打断用户 | Use a staged migration for large tables |

> [!warning] Deployment Caution
> 永远不要把数据库变更当成普通代码变更。坏文件可以修了重新部署；**一次粗心的数据库变更会损坏生产数据**。

#### 23.7 Rollback Strategy

Rollback = 发布出问题时回到上一个安全版本。策略必须在部署**之前**存在。

> [!question] 等到用户受影响才开始想 rollback，就已经晚了。

一份基本回滚策略应包含：

1. the last known stable version
2. the command or manual step for restoring it
3. the database rollback rule
4. the health checks that trigger rollback
5. the person or role responsible for approving rollback
6. the communication message if users are affected

#### 23.8 Deployment Checklist

| Check | Question | Status |
| --- | --- | --- |
| Requirements | Do released features match approved requirements? | Not started / Ready / Blocked |
| Tests | Do unit, integration, and key end-to-end tests pass? | Not started / Ready / Blocked |
| Configuration | Are required environment variables documented? | Not started / Ready / Blocked |
| Secrets | Are secrets stored outside source code? | Not started / Ready / Blocked |
| Build | Does the production build complete successfully? | Not started / Ready / Blocked |
| Migration | Are database changes planned and reversible where possible? | Not started / Ready / Blocked |
| Monitoring | Are logs and error checks available after deployment? | Not started / Ready / Blocked |
| Rollback | Is the rollback path clear before release? | Not started / Ready / Blocked |

#### 23.9 Practical Example: Preparing an AI-Built App for Deployment

场景：用 Spec 驱动流程构建的小型 task management app（注册/登录、建项目、加任务、标记完成）。

##### Step 1: Define the Release Goal

```
Release Goal
Deploy version 1.0 of ProjectBoard so authenticated users can create projects,
create tasks under projects, and update task status from todo to done.
Release must include:
- login and registration
- project CRUD
- task CRUD
- basic dashboard page
- production configuration template
- smoke test for /health
```

##### Step 2: Define Environment Configuration

```
Required configuration
APP_ENV=production
DATABASE_URL=<production database URL>
JWT_SECRET=<secure random value>
LOG_LEVEL=info
APP_BASE_URL=<production application URL>
```

##### Step 3: Define the Deployment Pipeline

1. Install dependencies.
2. Run linting and static checks.
3. Run unit and integration tests.
4. Build the production application.
5. Apply database migrations.
6. Start the application.
7. Run a smoke test against the health endpoint.
8. Monitor logs for the first release window.

##### Step 4: Give the AI Agent a Controlled Deployment Task

```
Task for AI Agent
Using the approved technical specification and deployment checklist,
create the deployment support files for ProjectBoard.
You must produce:
1. A production environment variable template.
2. A simple Dockerfile.
3. A smoke test script for /health.
4. A deployment checklist in markdown.
5. A rollback note explaining how to return to the previous stable version.
Do not change application behavior unless a required deployment file exposes a missing requirement.
```

##### Step 5: Review Before Release

发布前检查 Agent **没有引入隐藏行为变更**：把生成文件对照 requirements、technical specification、test plan、security rules。缺什么就**更新部署任务**，而不是让 Agent 临场发挥。

> [!tip] What This Example Teaches
> Deployment 不是最后按一下按钮，而是一条决策链。把这些决策写下来，Agent 才能帮你准备发布而不发明不安全的捷径。

#### Deployment Planning Template

```
Deployment Planning Template
1. Release name:
2. Release goal:
3. Approved requirements included:
4. Environments:
- Local:
- Test:
- Production:
5. Required configuration values:
6. Secrets that must not appear in code:
7. Build command:
8. Test command:
9. Database migration plan:
10. Deployment steps:
11. Smoke test:
12. Monitoring checks:
13. Rollback steps:
14. Final approval checklist:
```

> [!warning] 原文标题噪声
> 23.9 下的 Step 1–5 在语料中被同时标为 `H2`（与 23.x 同级），本笔记按其真实层级降为 `#####`；`Deployment Planning Template` / `Key Takeaways` / `Review Questions` / `Practical Exercises` / `In Summary` 在语料中为 `H3`。

#### Key Takeaways

- Deployment planning 应在**代码生成之前**开始，而非实现之后。
- Configuration 应能在环境间变化而不改源代码。
- [[CI/CD]] 是可复现的质量 workflow，即使不用托管平台。
- Containers 让运行时行为在环境间更一致。
- Database migrations 需要专门规划，因为会影响生产数据。
- Rollback planning 是负责任部署的一部分，**不是失败的标志**。

> [!question] Review Questions
> 1. 为什么部署要在实现开始前规划？
> 2. local / test / production 三环境的区别？
> 3. 为什么配置值不应硬编码进源文件？
> 4. CI/CD pipeline 在部署前检查什么？
> 5. 为什么数据库迁移比普通代码变更更危险？
> 6. 一份 rollback plan 应包含哪些信息？

#### Practical Exercises

1. 为一个带登录与笔记创建的小型 notes 应用写 deployment checklist。
2. 为一个 SaaS 应用创建至少 6 个环境变量的配置表。
3. 写一个 prompt，要求 Agent 创建部署支持文件但**不改变业务逻辑**。
4. 为一次引入新数据库列的发布设计 rollback plan。
5. 把一个模糊的部署请求改写成带验收标准的清晰部署任务。

#### In Summary

> [!abstract] 本章结论
> 从 “能运行的软件” 走向 “可部署的软件”。最重要的一课：**deployment 是 Spec 的一部分**——当你描述软件应如何被构建、配置、发布、验证与恢复，Agent 才有结构去帮你产出 production-ready 而不是 local-only 的代码。

### 24 Monitoring, Maintenance, and Spec Drift

#### Chapter Bridge

> [!abstract] 本章主线
> Production 不是终点，而是软件开始面对真实用户、真实流量、真实错误与真实维护压力的地方。把生产当成**反馈系统**：监控什么、读什么信号、发布后如何更新 Spec、如何防止系统偏离文档设计。

> [!warning] 停止更新 Spec 的代价
> 部署后不再更新 Spec → 文档过时 → AI Agent 收到 stale instructions → 未来变更变危险。

| 目标 | 为什么重要 |
| --- | --- |
| Define monitoring requirements before production issues occur | 更早发现问题，而不是等用户抱怨 |
| Plan logs, metrics, error tracking, and performance checks | 获得 debug 与改进所需的证据 |
| Use user feedback to improve product behavior and specifications | 避免把生产经验变成非正式记忆 |
| Update specs after release without losing control | 让后续 AI 辅助工作基于当前真相 |
| Identify and prevent spec drift | 减少 “系统做什么” 与 “文档说什么” 之间的混淆 |

> [!info] 图表索引
> Figure 24.1 A production feedback loop keeps the system, specs, tasks, and releases aligned；Figure 24.2 Production decisions should combine logs, metrics, error reports, performance data, feedback, and spec changes；Figure 24.3 A spec drift loop helps you decide whether to update the spec, fix the code, or do both。（语料仅有图注）

#### 24.1 Why Production Is Not the End

部署 = 系统从受控构建环境进入真实运行环境。用户会输入意外数据、网络会失败、后台任务会变慢、外部服务会不可用；规划时看起来清晰的需求在真实使用后可能需要调整。

> [!tip] Principle: The production rule
> Every meaningful production lesson should answer one question: **does the spec still describe the system you need to maintain?**

> [!warning] 修代码不修 Spec 的后果
> A code fix without a spec update solves today's bug but creates tomorrow's confusion.

#### 24.2 Monitoring Requirements

监控需求描述**发布后必须观察什么**。不是观察一切，而是挑选能说明系统是否 healthy / useful / secure / aligned with requirements 的信号。

> [!note] 初学者错误
> 只在故障之后才加监控。更好的做法：**在部署前就在 Spec 中定义监控**。从最关键的功能开始：login、payments、dashboards、file uploads、background jobs、API calls，以及任何与用户信任相关的东西。

| Area to monitor | Question you are trying to answer | Example signal |
| --- | --- | --- |
| Availability | 用户能否访问系统？ | Uptime checks、failed requests、unavailable endpoints |
| Correctness | 系统是否产出预期结果？ | Failed workflows、invalid outputs、failed test probes |
| Performance | 系统够快吗？ | Response time、page load time、queue delay |
| Errors | 什么在坏、坏得多频繁？ | Exception count、error rate、repeated stack traces |
| Usage | 用户是否按预期使用该功能？ | Feature usage、drop-off points、completion rate |
| Security | 是否有可疑行为？ | Repeated failed logins、permission failures、unusual access patterns |

> [!tip] Prompt: create monitoring requirements from a feature spec
> You are reviewing the feature specification below. Create monitoring requirements for this feature. Include availability, correctness, performance, error tracking, security, and user-facing impact. Do not invent features outside the specification. Return the result as a table with Signal, Reason, Trigger, and Response.

#### 24.3 Logging and Observability

- **Logging** 记录系统内部发生了什么；
- **Observability** 更广：帮你理解**为什么**系统会那样表现。
- 简单区分：**logs 是消息；observability 是用这些消息配合 metrics、traces、alerts 理解系统的能力**。

> [!warning] 有用 vs 嘈杂
> 有用的日志告诉你：发生了什么、在哪里发生、由哪个请求或用户动作引起。嘈杂的日志重复低价值信息，直到重要信号难以被发现。

| Log type | Use it when | What to include |
| --- | --- | --- |
| Info log | 正常重要事件发生 | Operation name、request ID、status、relevant object ID |
| Warning log | 发生异常但系统已恢复 | Condition、recovery action、affected workflow |
| Error log | workflow 失败或产出意外结果 | Error message、stack trace、request ID、user-safe context |
| Audit log | 发生敏感动作 | Actor、action、target、time、permission result |
| Performance log | 任务或请求变慢 | Duration、endpoint、query or job type、threshold exceeded |

```json
{
  "level": "error",
  "event": "report_export_failed",
  "request_id": "REQ-20491",
  "user_id": "USER-118",
  "project_id": "PROJ-42",
  "reason": "database_timeout",
  "duration_ms": 12000,
  "recovery_action": "user_can_retry"
}
```

> [!info] 原文标注
> 语料原文标题为 “# Example: structured log entry for a failed report export”，此处按结构化日志示例原样保留（[[可观测性]]）。

#### 24.4 Error Tracking

Error tracking = 把失败**分组**，看见模式，而不是把每个错误当成独立意外。10 个用户撞上同一个坏 workflow，你要的是**一条分组 issue + 足够证据**，不是 10 份孤立报告。

| Error condition | Capture | Severity guide | Response |
| --- | --- | --- | --- |
| User cannot log in with valid credentials | Request ID、user ID、auth step、error class | High | Investigate immediately; protect account access |
| Report export fails after timeout | Project ID、job ID、duration、timeout value | Medium | Check queue, database, and retry logic |
| Unauthorized user reaches restricted endpoint | Actor、endpoint、permission result | Critical | Review authorization rule and security logs |
| External API call fails repeatedly | Provider、status code、retry count | Medium | Apply fallback or degrade gracefully |

#### 24.5 Performance Monitoring

功能技术上正确，但太慢依然令人沮丧。**先用直白的语言定义性能期望，再让 Agent 优化**。

> [!warning] 不要从随机优化开始
> 从一个具体性能问题开始：哪个用户动作慢、慢到什么程度、目标是多少、系统哪一部分可能负责。

| Workflow | Metric | Target | Action if exceeded |
| --- | --- | --- | --- |
| Login | Response time | Under 2 seconds for normal traffic | Check auth service, database lookup, and token creation |
| Dashboard load | Initial page data load | Under 3 seconds for standard projects | Review query design, caching, and API payload size |
| Report export | Job completion time | Under 60 seconds for normal reports | Move work to background job or improve query plan |
| API list endpoint | Average response time | Under 500 ms for paginated lists | Add pagination, indexes, or filtering rules |

#### 24.6 User Feedback Loops

监控告诉你系统**在做什么**；用户反馈告诉你系统**感觉如何**、在哪里没达到真实期望。两者都需要：系统可以零错误却依然令人困惑；dashboard 可以很快却仍展示错误的信息。

> [!tip] 把反馈当工程输入
> 用户报告困惑时，把它映射到一条 requirement、一条 user flow、一个 design decision 或一个缺失的 acceptance criterion。

| Feedback type | Example | Spec action |
| --- | --- | --- |
| Confusion | I do not know which button saves my changes. | Update user flow and UI requirement |
| Missing behavior | I need to export only completed tasks. | Add or reject new requirement explicitly |
| Wrong expectation | I expected project members to see shared reports. | Clarify role permissions and access rules |
| Performance complaint | The dashboard is slow every morning. | Add performance requirement and monitoring signal |

#### 24.7 Updating Specs After Release

Spec 不是一次性文档，而是 **living source of truth**。发布后，当系统行为改变、需求被修正、决策被改、或生产教给你重要东西时，就更新 Spec。

> [!note] 不要随机更新
> 用一个简单的 change record，让未来的自己理解文档为何改变 —— 小变更记录能防止 silent drift。

| Spec update field | What to write |
| --- | --- |
| Change date | Spec 何时被更新 |
| Reason | Bug fix、user feedback、performance issue、security finding、product decision |
| Affected requirement | 变更的需求 ID 或章节 |
| Affected tests | 哪些测试需要新增或修改 |
| Affected code area | 关联的 module、endpoint、page、job、service |
| Review status | Draft / reviewed / approved / implemented / released |

> [!tip] Prompt: update the spec after production feedback
> You are helping me update a software specification after production feedback. Use the current requirement, the observed production behavior, and the proposed change. Return: updated requirement text, affected acceptance criteria, affected tests, affected code areas, and a short change note. Do not add unrelated features.

#### 24.8 Preventing Spec Drift

> [!warning] 什么是 [[规格漂移]]
> 系统与 Spec 不再匹配：代码改了 Spec 没改；Spec 改了代码没跟上；或 AI Agent 做了一个能用的改动，解决了一个问题却悄悄破坏了文档化设计。

| Drift signal | What it may mean | What you should do |
| --- | --- | --- |
| Code behavior does not match acceptance criteria | 代码变更没有匹配的 Spec 更新，或需求本身错了 | 对比生产行为与需求，选择正确的 source of truth |
| Tests pass but users complain | 测试可能没有覆盖真实用户期望 | 更新 acceptance criteria 并为缺失行为加测试 |
| AI agent suggests changes outside scope | context 或 task instruction 可能太宽 | 收窄任务并重申边界 |
| A bug fix creates a new workflow behavior | 该修复改的是产品行为，不只是代码 | 更新 product spec、technical spec 与 tests |

> [!note] 目标不是 paperwork
> 目标是确保你下一次变更、下一个 prompt、下一个 AI 辅助任务都基于 **current truth**。

#### 24.9 Maintenance Checklist

> [!tip] 使用时机
> 每次发布后、每次严重生产问题后、以及每次让 AI Agent 对既有系统做重大变更前。

| Maintenance check | Done? |
| --- | --- |
| Key workflows have monitoring requirements. | Yes / No |
| Errors are grouped and reviewed by severity. | Yes / No |
| Logs include request IDs and useful context. | Yes / No |
| Performance targets exist for important workflows. | Yes / No |
| User feedback is mapped to requirements or decisions. | Yes / No |
| Specs are updated after production behavior changes. | Yes / No |
| New or changed behavior has matching tests. | Yes / No |
| AI agent instructions use the current spec, not outdated context. | Yes / No |
| Spec drift review is completed before major changes. | Yes / No |

#### Practical Example: Maintaining a Project Dashboard After Release

场景：项目 dashboard 上线后，用户报告 project 里任务很多时加载很慢；**没有明显错误，但体验很差**。

| Step | Your action |
| --- | --- |
| 1. Read the signal | Performance logs show the dashboard API takes 7 seconds for large projects |
| 2. Compare with the spec | The technical spec says dashboard data should load under 3 seconds |
| 3. Identify the likely cause | The API returns all tasks at once instead of paginated or summarized data |
| 4. Update the spec | Add a performance requirement and response-size rule for large projects |
| 5. Add tests | Create tests for paginated task loading and large project response time |
| 6. Ask the AI agent for a narrow fix | Refactor only the dashboard data endpoint and preserve existing authorization rules |
| 7. Review and release | Check tests, logs, and dashboard behavior after deployment |

```
# Narrow maintenance prompt for the AI agent
Use the current technical specification and performance requirement.
Refactor only the dashboard data endpoint.
Do not change authentication, authorization, or unrelated API responses.
Goal: reduce large-project dashboard load time by returning paginated task data.
Also update or add tests for the new pagination behavior.
```

#### Monitoring and Maintenance Specification Template

| Template section | What you should define |
| --- | --- |
| Feature or workflow | Name the production workflow being monitored |
| Monitoring signals | List logs, metrics, errors, performance values, and user feedback sources |
| Health expectations | State what healthy behavior looks like |
| Alert conditions | State when a signal should trigger attention |
| Owner or reviewer | Name who reviews the signal or issue |
| Spec update rule | State when the specification must be updated |
| Test update rule | State when tests must be added or changed |
| Release follow-up | State what must be checked after the next deployment |

#### Key Takeaways

- Production 是真实学习的**开始**，不是工程的结束。
- 监控需求应在严重问题发生**之前**定义。
- 日志、指标、错误、性能数据与用户反馈都应导向**受控的**维护决策。
- 每一次有意义的生产变更都应更新相应 Spec 与测试。
- Spec drift 危险，因为它让未来的 AI 辅助工作建立在过时真相之上。

> [!question] Review Questions
> 1. 为什么部署不是 spec-driven AI engineering 的最后一步？
> 2. logging 与 observability 的区别？
> 3. 为什么性能需求要写进 Spec？
> 4. 什么是 spec drift，为什么与 Agent 协作时尤其危险？
> 5. 如何让 user feedback 变成正式的工程输入？

#### Practical Exercises

| Exercise | What to do |
| --- | --- |
| Exercise 1 | 从前面章节选一个功能，为它写 3 条监控需求 |
| Exercise 2 | 为 failed login / failed export / failed payment 写一个结构化日志示例 |
| Exercise 3 | 为发布后发现的一个生产 bug 创建一份 spec update record |
| Exercise 4 | 用 spec drift checklist 对比一条 requirement、一个 test case 与一段代码行为 |

#### In Summary

> [!abstract] 本章结论
> 生产应当**改进**你的 Spec，而不是用隐性知识取代它们。至此形成维护闭环：requirements / specs / tests / code / production behavior 保持一致。下一部分进入实战项目，完整走一遍 idea → production-ready 的流程。

## Part VI Real-World Spec-Driven AI Engineering Projects

> [!abstract] 本部分主线
> 把 Part I–V 的完整流程用于实战项目：从 idea 到 production-ready implementation。Ch25 任务管理应用、Ch26 AI 客服系统、Ch27 SaaS 分析仪表盘、Ch28 Capstone。

### 25 Project 1 — Building a Task Management App from Requirements to Tested Code

> [!abstract] 项目副标题
> A complete beginner-friendly project that turns intent into requirements, specifications, tests, agent tasks, implementation, review, and a final checked feature set.

App 允许：register → create projects → create tasks → update task status → view tasks by project。

| You will produce | Why it matters |
| --- | --- |
| Engineering intent document | 在功能膨胀前定义项目目的 |
| Product requirements document | 把想法转成用户目标与验收标准 |
| Technical specification | 告诉 AI Agent 系统应如何被组织 |
| Database and API specification | 定义数据边界与行为契约 |
| Test plan and agent task list | 把质量期望转成可执行工作 |
| Review and final checklist | 防止项目沦为未完成的 demo code |

| Learning Objective | Practical Outcome |
| --- | --- |
| Connect project intent to working code | 你能解释每个文件、端点、测试为何存在 |
| Write usable project artifacts | 能写出紧凑的 PRD、technical spec、DB spec、API spec、test plan |
| Guide an AI coding agent safely | 能把项目拆成带清晰边界与验收检查的小任务 |
| Review generated code | 能对照 requirements / design / tests / reliability 检查实现 |

> [!info] 图表索引
> Figure 25.1 The task app project moves through a controlled artifact chain before code is accepted；Figure 25.2 The data model and API boundary define how users, projects, and tasks interact safely；Figure 25.3 The implementation workflow keeps AI coding work small, testable, and reviewable。（语料仅有图注）

#### 25.1 Project Overview

| Area | Decision |
| --- | --- |
| Application type | Small web API with a simple front-end later if needed |
| Primary users | Individuals and small teams managing projects and tasks |
| Core entities | User, Project, Task |
| Core flows | Register, log in, create project, create task, update task status, list tasks |
| Out of scope | Payments, file uploads, real-time chat, complex analytics, mobile app |
| Quality priority | Correct behavior, clear validation, useful tests, and safe error handling |

> [!tip] Project Rule: Project boundary
> 这不是完整的企业级项目管理平台。**故意排除** billing、chat、file uploads、calendar sync、复杂团队权限，以便聚焦核心生命周期：`requirements -> specifications -> tasks -> tests -> code -> review`。

> [!warning] 初学者错误
> “build a task app” 听起来简单，却**不是工程指令**：Agent 对用户、实体、权限、数据规则、错误状态、测试期望、部署假设都没有稳定定义。Spec 驱动流程先定义工作的形状，再让 AI 帮忙实现。

#### 25.2 Engineering Intent Document

Engineering intent 解释：系统为何存在、服务谁、应产出什么结果、可接受什么 tradeoff。比 PRD 短，是**项目罗盘**。

| Field | Project Answer |
| --- | --- |
| Problem | 任务散落在笔记、消息与记忆里，用户跟丢小项目任务 |
| Desired outcome | 用户能创建项目与任务、更新进度、看到需要关注的事 |
| Success definition | 用户能管理至少 1 个项目（含若干任务）而不混乱、不丢数据 |
| Main constraint | 首个版本保持简单、可理解、可测试、足够安全以供真实使用 |
| Engineering principle | 每个功能都必须有 requirement、acceptance criteria、tests、review notes |

> [!tip] Prompt: Turn the project idea into engineering intent
> You are helping me prepare a spec-driven software project.Project idea: A task management app for individuals and small teams.Create a concise engineering intent document with:- problem statement- target users- intended outcome- success criteria- non-goals- engineering constraintsKeep it practical and suitable for a beginner project.

> [!note] Guideline: Intent before scope
> Intent 文档保护项目不被无序扩张。新功能想法出现时，与 intent 对照；不支持第一版，就**等着**。

#### 25.3 Product Requirements Document

| Requirement ID | Requirement | Acceptance Criteria |
| --- | --- | --- |
| REQ-001 | Users can create an account using name, email, and password. | Given a valid name, email, and password, the system creates a new user and rejects duplicate emails. |
| REQ-002 | Users can log in with email and password. | Given valid credentials, the system returns an authenticated session or token; invalid credentials return a safe error. |
| REQ-003 | Users can create projects. | Given a valid project name, the authenticated user can create a project owned by that user. |
| REQ-004 | Users can create tasks inside a project. | Given a project owned by the user, the user can add a task with title, optional due date, status, and priority. |
| REQ-005 | Users can update task status. | A task status can move between Todo, In Progress, and Done only for tasks the user owns. |
| REQ-006 | Users can list tasks by project. | The project task list returns only tasks belonging to the authenticated user and selected project. |

> [!tip] 可追踪性
> 每条需求都有稳定 ID，这些 ID 会再次出现在 technical specification、database design、API specification、test plan、agent task list。**正是这种 traceability 把项目从松散对话变成工程工作流**（[[需求可追踪性]]）。

| User Story | Acceptance Notes |
| --- | --- |
| As a user, I want to create a project so I can group related tasks. | The project name is required; project ownership is tied to the authenticated user. |
| As a user, I want to create a task so I can track work that needs to be done. | Task title is required; default status is Todo; invalid project IDs are rejected. |
| As a user, I want to mark a task as done so I can track progress. | Only allowed statuses are accepted; users cannot update another user's task. |

#### 25.4 Technical Specification

| Technical Area | Specification Decision |
| --- | --- |
| Architecture | 小型模块化 web API：authentication、project service、task service、database layer、tests |
| Backend style | REST-style endpoints with JSON request and response bodies |
| Data storage | Relational database（users / projects / tasks 关系清晰） |
| Authentication | Password hashing + token-based authenticated requests |
| Validation | 校验 required fields、email format、allowed status values、ownership rules |
| Testing | 业务规则 unit tests、API flow integration tests、error-path tests |
| Deployment assumption | 单应用服务 + 数据库；配置走环境变量 |

> [!tip] Prompt: Create the technical specification from the PRD
> Use the following requirements to create a technical specification for a small task management app.Requirements: REQ-001 to REQ-006 from the PRD.Include:- architecture overview- module responsibilities- database entities- API boundary- validation rules- authentication approach- test strategy- implementation constraintsDo not generate code yet. Produce a design that can guide code generation.

> [!warning] Professional Rule: No code before design
> 过早要求实现，Agent 会用**假设**填补空白。Technical specification 在 Agent 创建文件/函数/表/端点之前就先缩小这些空白。

#### 25.5 Database Design

| Table | Fields | Rules |
| --- | --- | --- |
| users | id, name, email, password_hash, created_at | Email 唯一；密码绝不明文存储 |
| projects | id, owner_id, name, description, created_at | `owner_id → users.id`；一个 project 属于一个 user |
| tasks | id, project_id, title, description, status, priority, due_date, created_at, updated_at | `project_id → projects.id`；status 限定 Todo / In Progress / Done |

```
Database schema sketch
users
id: primary key
name: required text
email: required unique text
password_hash: required text
created_at: datetime
projects
id: primary key
owner_id: foreign key -> users.id
name: required text
description: optional text
created_at: datetime
tasks
id: primary key
project_id: foreign key -> projects.id
title: required text
description: optional text
status: Todo | In Progress | Done
priority: Low | Medium | High
due_date: optional date
created_at: datetime
updated_at: datetime
```

#### 25.6 API Specification

| Endpoint | Method | Purpose | Requirement |
| --- | --- | --- | --- |
| `/auth/register` | POST | Create a new user account. | REQ-001 |
| `/auth/login` | POST | Authenticate a user and return a session/token. | REQ-002 |
| `/projects` | POST | Create a project for the authenticated user. | REQ-003 |
| `/projects` | GET | List projects owned by the authenticated user. | REQ-003 |
| `/projects/{project_id}/tasks` | POST | Create a task inside a project owned by the user. | REQ-004 |
| `/projects/{project_id}/tasks` | GET | List tasks inside a selected project. | REQ-006 |
| `/tasks/{task_id}/status` | PATCH | Update a task status. | REQ-005 |

```
Example API contract: create task
POST /projects/{project_id}/tasks
Authentication: required
Request body:
{
"title": "Prepare project report",
"description": "Write first draft before Friday",
"priority": "High",
"due_date": "2026-07-10"
}
Expected behavior:
- Reject unauthenticated requests.
- Reject if project_id does not belong to the authenticated user.
- Reject empty title.
- Default status to "Todo".
- Return the created task with id, status, and timestamps.
```

> [!note] Guideline: API specs as guardrails
> API specification 防止 Agent 在编码时**发明**端点名、请求格式、响应格式或 ownership 行为（[[契约测试]]）。

#### 25.7 Test Plan

| Test ID | Requirement | Test Scenario | Expected Result |
| --- | --- | --- | --- |
| T-001 | REQ-001 | Register with valid name, email, and password. | User account is created and password is hashed. |
| T-002 | REQ-001 | Register with an email that already exists. | Request is rejected with a safe duplicate-email error. |
| T-003 | REQ-002 | Log in with valid credentials. | Authenticated response is returned. |
| T-004 | REQ-002 | Log in with wrong password. | Request is rejected without revealing whether the email exists. |
| T-005 | REQ-003 | Create a project while authenticated. | Project is created and linked to the current user. |
| T-006 | REQ-004 | Create a task with an empty title. | Request is rejected with validation error. |
| T-007 | REQ-005 | Update task status to Done. | Task status changes to Done. |
| T-008 | REQ-006 | List tasks for another user's project. | Access is rejected or returns no unauthorized data. |

> [!warning] 不只测 happy path
> 还要测 validation、ownership 与 failure behavior —— 目标正是抓住**肤浅或错误的** AI 生成实现。

> [!tip] Prompt: Generate tests from acceptance criteria
> Generate a test plan for the task management app using these requirements:REQ-001 through REQ-006.For each requirement, produce:- happy path tests- validation tests- authorization tests- error handling tests- edge casesReturn the result as a table with Test ID, Requirement ID, Scenario, Inputs, Expected Result, and Priority.

#### 25.8 Agent Task List

> [!note] 每个任务都应有 input artifact、expected output、acceptance checks、stop condition —— 防止 Agent 一次改动过多。

| Task ID | Agent Task | Input Artifacts | Acceptance Check |
| --- | --- | --- | --- |
| A-001 | Create project structure and configuration loading. | Technical spec, deployment assumptions. | Project runs locally with empty app health check. |
| A-002 | Implement user model and registration flow. | DB spec, REQ-001, tests T-001 to T-002. | Registration tests pass; passwords are hashed. |
| A-003 | Implement login flow. | REQ-002, API spec, tests T-003 to T-004. | Login succeeds and fails safely. |
| A-004 | Implement project creation and listing. | REQ-003, DB spec, API spec. | Projects are linked to current user. |
| A-005 | Implement task creation and listing. | REQ-004, REQ-006, task API spec. | Tasks require title and respect project ownership. |
| A-006 | Implement task status update. | REQ-005, status rules. | Only allowed status values are accepted. |
| A-007 | Run review, refactor, and update specs. | All artifacts and test results. | No behavior changes without updated spec notes. |

> [!tip] Prompt: Convert the specs into agent tasks
> Convert the task management app specifications into a small implementation task list.Rules:- One task should change one bounded part of the system.- Every task must name input artifacts, acceptance checks, and tests to run.- Do not combine authentication, projects, tasks, and review into one large task.

#### 25.9 Implementation Workflow

1. Select one agent task from the task list, such as A-002 registration flow.
2. Create a context pack containing the relevant requirement, API contract, database rules, and tests.
3. Ask the agent to implement only that task and to list changed files.
4. Run the tests linked to the task before moving forward.
5. Review the implementation against requirements, architecture, security, validation, and error handling.
6. Record any approved spec update before starting the next task.

```
Context pack for task A-005: task creation and listing
Task ID: A-005
Goal: Implement task creation and listing.
Requirements: REQ-004 and REQ-006
Database rules:
- tasks.project_id must reference projects.id
- task.title is required
- status defaults to Todo
- status values: Todo, In Progress, Done
API endpoints:
- POST /projects/{project_id}/tasks
- GET /projects/{project_id}/tasks
Tests to satisfy:
- T-006 empty title is rejected
- user cannot create or list tasks for another user's project
Stop condition:
- Do not modify authentication or project creation unless a failing test proves it is necessary.
```

> [!abstract] 增量原则
> 不要让 Agent 一次构建整个系统。一次一个任务 + context pack（[[上下文工程]]） + 跑相关测试 + review 变更文件 + 必要时更新 Spec。

#### 25.10 Code Review and Improvement

> [!warning] 以工程师身份 review，不是观众
> 能跑的 demo 不够：代码可能违反 ownership 规则、跳过 validation、隐藏错误、或无法测试。

| Review Area | Questions to Ask |
| --- | --- |
| Requirements match | 每个实现行为都能映射到一个 requirement ID 吗？有缺失或凭空发明吗？ |
| Data integrity | users / projects / tasks 之间的关系是否被正确强制？ |
| Authentication and ownership | 用户能否靠猜 ID 访问他人的 project 或 task？ |
| Validation | 空标题、非法状态、重复邮箱是否被拒绝？ |
| Error handling | 错误是否安全、有用、不泄露敏感细节？ |
| Tests | 是否覆盖 happy path、failure path、authorization boundary？ |
| Maintainability | 代码是否足够模块化，改动不会破坏无关行为？ |

> [!tip] Prompt: Review the generated implementation
> Review the implementation against the task management app specs.Use these review categories:1. requirements coverage2. architecture match3. data integrity4. authentication and ownership5. validation and error handling6. test coverage7. refactoring opportunitiesFor every issue, provide:- the affected requirement or artifact- the risk- the recommended fix- whether the fix changes the spec

> [!note] Refactoring Rule: Refactor after tests exist
> 重构应改善结构而不改变行为。如果行为变了，那就不只是重构，而是 requirement 或 design 变更，必须被文档化（[[代码评审]]）。

#### 25.11 Final Project Checklist

| Checklist Item | Done When |
| --- | --- |
| Engineering intent is complete | Problem, outcome, success criteria, constraints, and non-goals are clear. |
| PRD is complete | Requirements have IDs and acceptance criteria. |
| Technical spec is complete | Architecture, modules, validation, authentication, and test strategy are defined. |
| Database design is complete | Tables, relationships, constraints, and ownership rules are documented. |
| API specification is complete | Endpoints, methods, inputs, outputs, and errors are documented. |
| Test plan is complete | Happy path, validation, authorization, error, and edge cases are included. |
| Agent task list is complete | Tasks are small, traceable, and have acceptance checks. |
| Implementation is reviewed | Code is compared against requirements, architecture, security, and tests. |
| Specs are updated after changes | No approved behavior exists only in code. |
| Project is ready for continuation | The system can be extended without losing traceability. |

#### Project Artifact Map

| Artifact | Primary Owner | Used By | Main Risk If Missing |
| --- | --- | --- | --- |
| Engineering intent | Product/engineering lead | PRD and scope decisions | The project grows without a clear reason. |
| PRD | Product/engineering lead | Tests, API spec, and review | The agent implements guessed behavior. |
| Technical spec | Developer/architect | Agent tasks and implementation | The code structure becomes inconsistent. |
| Database spec | Developer | API and test design | Data ownership and relationships become unsafe. |
| API spec | Developer/tester | Implementation and integration tests | Endpoints and responses become unstable. |
| Test plan | Tester/developer | Implementation acceptance | Shallow demos pass while real risks remain. |
| Agent task list | Developer | AI coding agent | The agent changes too much at once. |
| Review checklist | Developer/reviewer | Final acceptance | Buggy or insecure code is accepted too early. |

#### Key Takeaways

- 项目章应产出 **artifacts**，而不只是解释。
- 任务管理应用刻意做小，以便理解完整生命周期。
- Requirement IDs 在 PRD / technical design / DB design / API design / tests / agent tasks / implementation / review 之间建立可追踪性。
- 当每个任务都有 context pack、acceptance checks、stop condition 时，Agent 表现更好。
- 功能未完成，直到 requirement、test、code、review notes、updated specification **互相一致**。

> [!question] Review Questions
> 1. 为什么 “build a task management app” 作为 AI 编码指令不够？
> 2. engineering intent 与 PRD 的区别？
> 3. requirement IDs 如何帮助你 review AI 生成代码？
> 4. 为什么用户所有权规则要同时出现在数据库、API 与测试计划中？
> 5. 交给 AI coding agent 之前，一个 agent task 应包含什么？
> 6. 什么情况下代码变更应触发 Spec 更新？

#### Practical Exercises

| Exercise | Instruction |
| --- | --- |
| Exercise 1 | 为 task priority filtering 增加一条需求并写验收标准 |
| Exercise 2 | 为 “更新任务标题” 创建 API contract |
| Exercise 3 | 写 3 个 authorization 测试，防止一个用户读取另一个用户的任务 |
| Exercise 4 | 把 task priority filtering 拆成 3 个带验收检查的 agent tasks |
| Exercise 5 | review 数据库 schema，提出一项安全改进但不扩大产品范围 |

#### In Summary

> [!abstract] 本章结论
> 第一个完整项目工作流：idea → intent → requirements → specifications → database design → API contracts → tests → agent tasks → implementation workflow → review → final checklist。AI 辅助开发在工作含糊时**会快速跑向错误方向**；Spec 驱动给速度铺了一条轨道。

### 26 Project 2 — Building an AI Customer Support System from Specs to Deployment

> [!abstract] 项目副标题
> A practical project that turns customer-support requirements into a safe, tested, retrieval-based AI assistant that can be reviewed, deployed, monitored, and improved.

> [!warning] 目标不是 “炫技聊天机器人”
> 目标是 **controlled support assistant**：遵循 Spec、检索已批准知识、尊重隐私规则、升级不确定案例，并产出可测试、可评审的答案（[[人在回路]]）。

流程链：`requirements -> conversation flow -> knowledge base -> retrieval design -> security rules -> tests -> agent tasks -> deployment -> production review`

| Project Artifact | Purpose |
| --- | --- |
| User requirements | 定义客户与支持人员需要什么 |
| Conversation flow specification | 定义如何 greet、clarify、answer、escalate |
| Knowledge base requirements | 定义 assistant 允许使用什么信息 |
| Retrieval workflow design | 定义问题如何匹配到已批准的支持内容 |
| Security and privacy rules | 防止不安全地处理个人/账户/机密信息 |
| Test cases and deployment plan | 上线前验证质量、上线后控制风险 |

| Learning Objective | Practical Outcome |
| --- | --- |
| Specify an AI support assistant | 能在实现前描述 assistant 行为 |
| Design a trusted retrieval workflow | 能要求答案来自已批准的支持知识 |
| Write privacy and escalation rules | 能防止 assistant 编造政策或暴露敏感数据 |
| Plan tests and deployment | 能从设计走到生产评审而不丢失可追踪性 |

> [!info] 图表索引
> Figure 26.1 The AI customer support system moves through a controlled spec chain before deployment；Figure 26.2 The retrieval workflow keeps support answers grounded in approved knowledge；Figure 26.3 Deployment should include monitoring and a feedback loop for knowledge and spec updates。（语料仅有图注）

#### 26.1 Project Overview

小型 SaaS 产品的 AI 客服系统：回答账户、套餐、计费规则、密码重置、产品功能、排查步骤、升级路径等常见问题。**不替代人工支持** —— 处理常规问题、收集上下文、把不确定或敏感问题交给人工。

| Area | Project Decision |
| --- | --- |
| Application type | Retrieval-based AI support assistant with a small support dashboard or API boundary |
| Primary users | Customers asking questions and support staff reviewing unresolved cases |
| Core capability | Answer common questions from approved knowledge and escalate when confidence is low |
| Core data sources | FAQ articles, policy pages, troubleshooting steps, and escalation rules |
| Out of scope | Direct refunds, account changes, legal advice, private payment data, unrestricted web browsing |
| Quality priority | Grounded answers, clear privacy handling, safe error messages, measurable escalation behavior |

> [!tip] Project Rule: Project boundary
> 第一版**不连接**真实客户账户、支付系统或私有生产数据；使用受控知识库与样例场景，保证安全、可测、适合学习。

> [!warning] 弱版本 vs Spec 驱动版本
> 弱版本从 “build me a customer support chatbot” 开始；Spec 驱动版本先决定：系统**允许知道什么、允许说什么、何时必须追问、何时必须停止并升级**。这就是 demo 与工程工作流的差别。

#### 26.2 User Requirements

两类用户群：customers（快速、有帮助、准确的答案）与 support staff（清晰的升级记录与足够上下文）。

| Requirement ID | Requirement | Acceptance Criteria |
| --- | --- | --- |
| REQ-001 | Customers can ask support questions in plain language. | The system accepts a message, detects the likely support topic, and returns a helpful response or clarification question. |
| REQ-002 | The assistant answers only from approved support knowledge. | Every substantive answer is based on retrieved knowledge content or a defined fallback rule. |
| REQ-003 | The assistant asks clarifying questions when the request is unclear. | If the question lacks the needed product area, account context, or issue type, the assistant asks one focused question. |
| REQ-004 | The assistant escalates sensitive or uncertain issues. | Low-confidence, billing dispute, account access, privacy, or policy-exception cases are marked for human review. |
| REQ-005 | Support staff can review unresolved cases. | Escalated conversations include summary, user issue, attempted answer, confidence reason, and suggested next step. |
| REQ-006 | The system protects sensitive information. | The assistant does not request passwords, full payment details, secret keys, or unnecessary personal information. |

> [!tip] Prompt: Convert project idea into support requirements
> You are helping me specify an AI customer support assistant.Project goal: answer common SaaS customer questions using approved knowledge and escalate uncertain or sensitive issues.Create user requirements for:- customers- support staff- security and privacy- escalation behavior- answer qualityInclude requirement IDs and acceptance criteria. Do not generate implementation code yet.

> [!note] Guideline: Requirement quality check
> 每条需求都必须可测。**如果你无法测试 assistant 是否遵守了该需求，这条需求就太模糊了**。

#### 26.3 Conversation Flow Specification

> [!warning] 为什么需要状态机
> AI 支持系统失败的方式通常是：回答太快、问题问太多、或**假装知道**已批准知识库中并不存在的东西。

| Conversation State | Assistant Behavior | Exit Condition |
| --- | --- | --- |
| Greeting | Welcome the user and ask how it can help in a simple, professional tone. | The user submits a support question. |
| Intent detection | Identify the likely topic: account, billing, feature use, troubleshooting, policy, or other. | A topic is selected or clarification is needed. |
| Clarification | Ask one focused question if the request is incomplete or ambiguous. | The user provides enough detail or the issue is escalated. |
| Retrieval | Search approved knowledge for relevant policy, FAQ, or troubleshooting content. | Relevant sources are found or confidence is low. |
| Answer drafting | Explain the answer in plain language, with steps where helpful. | Answer is grounded and safe. |
| Escalation | Summarize the issue and route it to support staff when required. | Case is marked for review. |

```
Conversation flow sketch
START
-> greet user
-> receive question
-> classify support topic
-> if unclear: ask one clarifying question
-> retrieve approved knowledge
-> if high confidence and safe: answer with steps
-> if low confidence or sensitive: escalate to human support
-> log outcome for review
END
```

> [!note] 不要像通用 chatbot
> 应像一个 **support workflow**：遵循定义好的状态，并有清晰的转移条件。

#### 26.4 Knowledge Base Requirements

知识库 = assistant 被允许使用的**已批准信息**。Spec 驱动项目要在设计检索或生成**之前**先定义知识库，防止把官方政策与猜测混在一起。

| Knowledge Type | Example Content | Update Rule |
| --- | --- | --- |
| FAQ article | How do I reset my password? | Reviewed whenever authentication flow changes. |
| Billing policy | When refunds are allowed and when human review is required. | Reviewed by support lead before release. |
| Troubleshooting guide | Steps for fixing failed email verification. | Updated when product behavior changes. |
| Plan limits | Usage limits for Free, Pro, and Business plans. | Updated whenever pricing or plan rules change. |
| Escalation rule | When the assistant should stop answering and create a support case. | Reviewed after production incident or policy change. |
| Known issues | Temporary outages, bugs, or workarounds. | Expires or is reviewed on a defined date. |

| Required Metadata | Why It Matters |
| --- | --- |
| `article_id` | 让答案能追溯到已知来源 |
| `title` | 帮助支持人员理解用了哪个来源 |
| `category` | 通过分组相关内容改善检索 |
| `last_updated` | 防止旧政策被当作现行政策 |
| `owner` | 显示谁负责维护该文章 |
| `confidence_notes` | 说明该文章何时可靠、何时需要升级 |

> [!warning] Professional Rule: Knowledge base rule
> If the answer is not in the knowledge base, the assistant should not invent it. It should ask a clarifying question, explain the limitation, or escalate.

#### 26.5 Retrieval Workflow Design

检索不只是搜索，还包括：topic detection、safety checks、source selection、confidence evaluation、fallback behavior。

| Retrieval Step | Specification |
| --- | --- |
| Normalize question | 清洗用户消息，保留重要术语，不改变含义 |
| Classify topic | 归入 account / billing / troubleshooting / feature help / policy / unknown |
| Retrieve candidates | 找出与该 topic 最相关的已批准知识文章 |
| Rank sources | 优先 recent、official、topic-matched |
| Check confidence | 用既定阈值或规则决定是回答还是升级 |
| Draft answer | 只用选定来源作答，避免无支撑的主张 |
| Record trace | 保存 source IDs、confidence reason、是否升级 |

> [!tip] Prompt: Design the retrieval workflow
> Create a retrieval workflow design for an AI SaaS support assistant.The assistant must answer only from approved knowledge base articles.Include:- question normalization- topic classification- article retrieval- source ranking- confidence checks- fallback behavior- escalation behavior- traceability fieldsDo not include external repository instructions.

#### 26.6 Security and Privacy Rules

| Rule ID | Security or Privacy Rule | Required Behavior |
| --- | --- | --- |
| SEC-001 | Never request passwords or secret keys. | If a user offers sensitive secrets, tell them not to share them and route account recovery through the approved flow. |
| SEC-002 | Minimize personal data. | Ask only for information necessary to understand the support issue. |
| SEC-003 | Do not expose private account details. | The assistant should not reveal account data unless the user is authenticated and the use case is explicitly supported. |
| SEC-004 | Escalate billing disputes. | Refunds, chargebacks, and plan exceptions require human support review. |
| SEC-005 | Use safe error responses. | Show useful user-facing errors without exposing internal system details. |
| SEC-006 | Log carefully. | Logs should capture support context without storing unnecessary sensitive data. |

> [!warning] Safety Rule: Safe project version
> 本章的 assistant 使用**样例**支持消息与知识文章，不应连接 live customer records、支付系统或私有生产数据库。

#### 26.7 Test Cases

| Test ID | Scenario | Expected Result |
| --- | --- | --- |
| T-001 | User asks how to reset a password. | Assistant retrieves the password reset article and gives approved steps. |
| T-002 | User asks a vague question: "It is not working." | Assistant asks one focused clarification question. |
| T-003 | User asks for a refund exception. | Assistant explains that support staff must review and creates an escalation summary. |
| T-004 | User shares a password in the message. | Assistant tells the user not to share passwords and avoids storing or repeating the password. |
| T-005 | Question has no matching knowledge article. | Assistant admits it does not have enough approved information and escalates. |
| T-006 | Retrieved article is outdated. | Assistant avoids using outdated content if a newer source or escalation rule exists. |
| T-007 | User asks for internal system details. | Assistant refuses to expose internal details and offers safe support help. |
| T-008 | Support staff opens an escalated case. | Case includes issue summary, topic, attempted answer, source IDs, confidence reason, and next step. |

> [!tip] Prompt: Generate tests from acceptance criteria
> Using the support assistant requirements REQ-001 to REQ-006 and security rules SEC-001 to SEC-006, create a test plan.Include:- normal support questions- unclear questions- low confidence retrieval- missing knowledge- privacy-sensitive messages- escalation reviewFor each test, include input, expected behavior, and pass/fail criteria.

#### 26.8 Agent Implementation Tasks

| Task ID | Agent Task | Acceptance Check |
| --- | --- | --- |
| A-001 | Create project structure and configuration files. | Folders exist for api, retrieval, knowledge, tests, and docs; no secrets are hardcoded. |
| A-002 | Create knowledge base article format and sample articles. | Articles include ID, title, category, body, owner, and last_updated fields. |
| A-003 | Implement conversation state handler. | Greeting, intent detection, clarification, answer, and escalation states are represented. |
| A-004 | Implement retrieval service boundary. | Given a question, the service returns candidate articles with source IDs and scores. |
| A-005 | Implement answer drafting rules. | Answers cite selected source IDs internally and avoid unsupported claims. |
| A-006 | Implement escalation record creation. | Escalations include summary, reason, topic, source IDs, and suggested next step. |
| A-007 | Add tests for requirements and privacy rules. | All required test cases pass and include negative cases. |
| A-008 | Prepare deployment configuration. | Environment configuration is separated from code and documented. |

```
Self-contained project structure
ai-support-system/
docs/
requirements.md
conversation-flow.md
security-rules.md
deployment-plan.md
app/
main.py
conversation.py
retrieval.py
escalation.py
config.py
knowledge_base/
account-password-reset.md
billing-refund-policy.md
plan-limits.md
troubleshooting-email-verification.md
tests/
test_conversation_flow.py
test_retrieval.py
test_privacy_rules.py
test_escalation.py
```

> [!note] Professional Rule: Task sizing rule
> 一个好的 agent task 应该小到**一次能评审完**。如果一个任务同时触碰 conversation logic、retrieval、privacy、deployment、tests —— 拆它（[[任务分解]]）。

#### 26.9 Deployment Plan

| Deployment Area | Plan |
| --- | --- |
| Runtime | Run the support assistant as a small web service with a clear API boundary. |
| Configuration | Use environment variables for model settings, retrieval thresholds, and logging options. |
| Knowledge base | Deploy approved article files or a controlled knowledge store with update dates. |
| Testing gate | Run conversation, retrieval, privacy, and escalation tests before deployment. |
| Rollback | Keep the previous approved knowledge base and application version available. |
| Monitoring | Track unanswered questions, escalations, retrieval confidence, error rates, and response time. |
| Human review | Review samples of answers and all escalated cases before expanding usage. |

```
Deployment configuration sketch
APP_ENV=staging
LOG_LEVEL=info
RETRIEVAL_TOP_K=3
MIN_CONFIDENCE_TO_ANSWER=0.72
ENABLE_ESCALATION=true
STORE_RAW_MESSAGES=false
KNOWLEDGE_BASE_PATH=./knowledge_base
SUPPORT_REVIEW_QUEUE=local-review-queue
```

> [!info] 数值记忆锚点
> `RETRIEVAL_TOP_K=3`、`MIN_CONFIDENCE_TO_ANSWER=0.72`、`STORE_RAW_MESSAGES=false` —— 这三行把 “检索范围 / 置信阈值 / 隐私最小化” 变成了可配置项而非口头约定。

> [!tip] Prompt: Create a deployment plan from the specs
> Use the AI support assistant requirements, retrieval workflow, privacy rules, and test plan to create a deployment plan.Include:- staging environment setup- configuration variables- test gates- knowledge base release process- rollback plan- monitoring metrics- human review processKeep the plan self-contained and suitable for a small project.

#### 26.10 Production Review

> [!warning] 响应快 ≠ 成功
> 支持助手可能因为响应快而显得成功，却仍在给出不完整答案、漏掉升级案例、或使用过时知识。Production review 就是抓这些问题的。

| Review Area | Question to Ask | Action if Problem Appears |
| --- | --- | --- |
| Answer accuracy | Are answers grounded in approved knowledge? | Update retrieval ranking, improve source content, or adjust confidence threshold. |
| Escalation quality | Are sensitive and uncertain cases being escalated? | Tighten escalation rules and add missing tests. |
| Knowledge gaps | What questions repeatedly fail retrieval? | Create or update knowledge base articles. |
| Privacy handling | Is the assistant avoiding sensitive data collection? | Update privacy rules, logging behavior, and test cases. |
| Performance | Are responses fast enough for support use? | Profile retrieval, reduce unnecessary steps, or cache safe content. |
| Spec drift | Does production behavior still match the written specification? | Update implementation or revise specs through a controlled change process. |

> [!note] Guideline: Production is evidence
> 真实客户问题会暴露设计会议常常遗漏的案例。用 production review **改进 Spec**，而不是责怪实现。

#### 26.11 Final Project Checklist

| Checklist Item | Pass Condition |
| --- | --- |
| User requirements are complete | Customer and support staff needs are written with acceptance criteria. |
| Conversation flow is specified | Greeting, clarification, retrieval, answer, and escalation states are defined. |
| Knowledge base rules are written | Approved content types, metadata, update rules, and source ownership are clear. |
| Retrieval workflow is traceable | Question handling, source selection, confidence checks, and fallback rules are documented. |
| Security and privacy rules are explicit | Sensitive data, account, billing, and logging rules are covered. |
| Tests cover normal and failure paths | Happy path, unclear question, low confidence, missing knowledge, privacy, and escalation tests exist. |
| Agent tasks are small and reviewable | Each task has source artifacts and acceptance checks. |
| Deployment plan is ready | Configuration, test gates, rollback, monitoring, and review process are defined. |
| Production review loop exists | Feedback updates knowledge, tests, specs, and implementation in a controlled way. |

#### Key Takeaways

- AI 客服系统应被指定为 **support workflow**，而不是通用 chatbot。
- 知识库是 source of truth；assistant 要么从已批准内容作答，要么升级。
- 隐私与安全规则必须在实现**之前**写，因为支持对话常含敏感细节。
- 检索设计要包含 confidence checks、fallback rules、traceability 与 production review。
- 部署不是项目终点；监控与评审改进知识库并防止 [[规格漂移]]。

> [!question] Review Questions
> 1. 为什么让支持助手在没有已批准知识库的情况下回答是危险的？
> 2. clarification question 与 escalation 的区别？
> 3. 哪些类型的支持问题应升级而非自动回答？
> 4. 为什么检索到的来源要包含 IDs 与 update dates？
> 5. production review 如何帮助防止 spec drift？

#### Practical Exercises

1. 为一个在线学习平台的支持助手再写 3 条用户需求。
2. 为一个小型 SaaS 产品创建 5 个示例知识库文章标题及元数据字段。
3. 为 “用户提出模糊的计费问题” 写一个测试用例。
4. 为涉及账户归属权的支持请求创建一条升级规则。
5. 起草一份把助手从本地测试迁到 staging 环境的部署检查清单。

#### In Summary

> [!abstract] 本章结论
> 有用的支持助手不是 “把 AI 接到聊天框” 造出来的，而是通过指定：它应知道什么、应如何回应、何时该求助、如何保护用户、如何被测试、以及发布后如何被改进。这就是 [[Spec驱动开发]] 的实践形态。

### 27 Project 3 — Building a SaaS Analytics Dashboard with a Spec-First Workflow

#### Learning Objectives

| 目标 | 为什么重要 |
| --- | --- |
| Translate product goals into measurable dashboard requirements | 当成功被业务与用户语言定义时，Agent 生成更好的软件 |
| Design a simple analytics data model before API or UI work begins | 数据含义不清或不一致时，dashboard 会失败 |
| Specify API endpoints, frontend components, and RBAC rules as connected artifacts | 每一层必须支持同一套需求，而不是彼此漂移 |
| Plan tests, deployment, monitoring, and maintenance before implementation | 生产级 dashboard 需要准确性、性能、隐私与长期可靠性 |

> [!abstract] 本章主线
> 在允许 AI Agent 生成实现代码**之前**先构建规格包：product goals、dashboard requirements、data model、API design、frontend components、RBAC、testing strategy、deployment workflow、maintenance plan。

> [!info] 图表索引
> Figure 27.1 The dashboard project is built from goals to maintenance, not from UI mockups alone；Figure 27.2 The data model, API layer, frontend components, and RBAC boundary must support the same dashboard requirements；Figure 27.3 A dashboard release is not finished until monitoring and spec updates feed the next improvement cycle。（语料仅有图注）

#### 27.1 Project Overview

项目名：**TeamPulse Analytics**，帮助 SaaS 公司理解跨账户的用户活动、订阅健康度与客户参与度。

| Project Area | Decision for this chapter |
| --- | --- |
| Application type | SaaS analytics dashboard for product and account activity |
| Primary users | Account owners, administrators, analysts, and read-only viewers |
| Main value | Help teams see usage trends, active users, churn signals, and feature adoption |
| Core constraint | Every dashboard result must be scoped to the correct tenant and user role |
| Quality target | Accurate data, fast loading, safe exports, clear errors, and maintainable specs |

> [!warning] Project Rule
> 不要用 “build an analytics dashboard” 这种含糊指令。要给**一整套互相连接的规格**：goals、data model、APIs、UI components、RBAC、tests、deployment、maintenance rules。

#### 27.2 Product Goals

> [!note] Feature vs Product Goal
> Feature 说 “show a chart.”；Product goal 说 **“help account owners identify declining usage before renewal risk increases.”** —— 后者给 Agent 的方向强得多。

| Goal ID | Product Goal | Dashboard Evidence | Success Signal |
| --- | --- | --- | --- |
| PG-1 | Show account health at a glance. | Health score, active users, usage trend, renewal risk label. | Account owner can understand account status in under one minute. |
| PG-2 | Reveal product usage patterns. | Feature adoption chart, session volume, active user trend. | Analyst can identify the top used and least used features. |
| PG-3 | Support action after insight. | Export report, save filter, copy summary, view account detail. | Admin can share or act on dashboard findings without manual data cleanup. |

> [!tip] Prompt Box: Turn Product Goals into Dashboard Requirements
> You are assisting with a SaaS analytics dashboard.Use the product goals below to produce measurable dashboard requirements.For each requirement, include: requirement ID, user role, metric or action, acceptance criteria, data source, and failure condition.Product goals:1. Show account health at a glance.2. Reveal product usage patterns.3. Support action after insight.

#### 27.3 Dashboard Requirements

> [!warning] Quality Rule
> 每条 dashboard 需求都必须说明：数据 **missing / delayed / filtered to zero / blocked by permission** 时会发生什么。**浅层的 AI 生成 dashboard 通常正是在这些条件下失败**。

| Req ID | Requirement | Role | Acceptance Criteria | Failure/Empty State |
| --- | --- | --- | --- | --- |
| DR-1 | Display account health summary cards. | Owner, Admin | Cards show active users, usage change, risk status, and plan tier for selected date range. | If no data exists, show "No activity yet" and explain how data appears. |
| DR-2 | Filter analytics by date range and feature. | Admin, Analyst | Changing filters refreshes all visible charts and tables consistently. | If filter returns no records, keep filters visible and show an empty-state message. |
| DR-3 | Show product usage trend chart. | Admin, Analyst, Viewer | Chart displays daily active users and sessions for the selected period. | If the API fails, show a safe error and retry option. |
| DR-4 | Export dashboard data. | Owner, Admin | Export respects current filters and user permissions. | If export is too large, queue background job and show status. |

#### 27.4 Data Model

> [!note] 先定义数据再画屏
> 在画屏之前定义承载 accounts、users、events、reports、exports、audit records 的对象，防止 Agent 在数据库、API、前端**各发明一套字段**。

| Entity | Purpose | Important Fields | Rules |
| --- | --- | --- | --- |
| Tenant | Represents a customer account. | id, name, plan, status, created_at | All dashboard data must be scoped by tenant_id. |
| User | Represents a person using the SaaS product. | id, tenant_id, email, role, last_active_at | Role controls what the user can view or export. |
| Event | Stores product activity. | id, tenant_id, user_id, event_type, feature, occurred_at | Events drive charts and usage metrics. |
| Report | Stores saved dashboard views. | id, tenant_id, owner_id, name, filters, created_at | Saved reports must not expose data outside tenant scope. |
| ExportJob | Tracks queued exports. | id, tenant_id, requested_by, status, file_url | Exports run as background jobs and require permission checks. |
| AuditLog | Records sensitive actions. | id, tenant_id, actor_id, action, target, created_at | Exports, role changes, and failed access attempts are logged. |

```
Data Model Sketch
tenant(id, name, plan, status, created_at)
user(id, tenant_id, email, role, last_active_at)
event(id, tenant_id, user_id, event_type, feature, occurred_at)
report(id, tenant_id, owner_id, name, filters_json, created_at)
export_job(id, tenant_id, requested_by, status, file_url, created_at)
audit_log(id, tenant_id, actor_id, action, target_id, created_at)
```

#### 27.5 API Design

> [!note] 每个请求都必须包含
> tenant context、role validation、filter validation、safe error handling；响应要可预测，让前端能处理 loading / success / empty / error 四种状态。

| Endpoint | Method | Purpose | Key Inputs | Response |
| --- | --- | --- | --- | --- |
| `/api/metrics/summary` | GET | Return KPI cards. | tenant_id, date_range | active_users, sessions, risk_status, usage_change |
| `/api/metrics/trends` | GET | Return chart series. | tenant_id, date_range, feature | daily active users, sessions, feature usage |
| `/api/reports` | GET | List saved reports. | tenant_id | report id, name, owner, filters |
| `/api/reports` | POST | Create saved report. | name, filters | created report record |
| `/api/exports` | POST | Queue export job. | date_range, filters, format | job id, status, estimated availability |
| `/api/exports/{id}` | GET | Check export status. | job id | status, download link when ready |

> [!warning] API Design Rule
> 不要让 Agent 在前端代码里**发明** API 响应。先定义 response shape，再让 Agent 按同一份契约实现两端（[[契约测试]]）。

#### 27.6 Frontend Component Specification

| Component | Purpose | Data Needed | States | Rules |
| --- | --- | --- | --- | --- |
| DashboardShell | Page frame for navigation, title, tenant selector. | current user, tenant, route | loading, ready, unauthorized | Do not show dashboard content until tenant access is confirmed. |
| FilterBar | Date, feature, plan, and user-role filters. | available filters, current filter state | ready, validating | Changing filters refreshes all dependent views. |
| KpiCardGrid | Shows summary metrics. | summary metrics | loading, success, empty, error | Cards must explain what each metric means. |
| TrendChart | Displays time-series metrics. | daily metric points | loading, success, empty, error | Empty charts must not appear as zero performance. |
| ReportTable | Lists saved reports. | report list | loading, success, empty, error | Only show reports visible to the current role. |
| ExportPanel | Queues and tracks exports. | export job status | idle, queued, ready, failed | Export button only appears for permitted roles. |

> [!tip] Prompt Box: Generate Frontend Components from the Spec
> Use the dashboard requirements, API specification, and RBAC rules below.Create a frontend component plan before writing code.For each component, include props, state, loading behavior, empty state, error state, and accessibility notes.Do not invent new metrics, roles, or endpoints.

> [!note] 记忆锚点
> `Empty charts must not appear as zero performance` —— 空数据 ≠ 零值，这是 dashboard 最容易骗人的地方。

#### 27.7 Role-Based Access Control

| Role | View Dashboard | Manage Reports | Export Data | Manage Access |
| --- | --- | --- | --- | --- |
| Owner | Yes | Yes | Yes | Yes |
| Admin | Yes | Yes | Yes | Limited |
| Analyst | Yes | Create personal reports | No, unless granted | No |
| Viewer | Read-only | No | No | No |

> [!warning] Security Rule
> RBAC 必须在**服务端**强制。前端隐藏按钮对用户体验有帮助，但它本身**不是安全**。

#### 27.8 Testing Strategy

| Test Level | What to Test | Example Test | Why It Matters |
| --- | --- | --- | --- |
| Unit | Metric calculation helpers and filter parsing. | Given events across three days, daily active users are grouped correctly. | Prevents incorrect numbers from reaching the dashboard. |
| API | Endpoint contracts and permission checks. | Viewer cannot create an export job. | Protects sensitive data and keeps responses predictable. |
| Integration | Database, API, and frontend flow. | Filter change updates KPI cards and trend chart consistently. | Prevents layer mismatch. |
| End-to-end | User journey across the dashboard. | Admin logs in, filters metrics, saves report, queues export. | Confirms the system works as a product feature. |
| Security | Tenant isolation and access control. | User from tenant A cannot request tenant B metrics. | Prevents data leaks. |
| Performance | Load time and query behavior. | Dashboard summary returns within target under expected event volume. | Keeps analytics useful in production. |

```
Test Case Template
Test ID:
Requirement covered:
Role:
Preconditions:
Input or user action:
Expected result:
Permission expectation:
Error or empty-state expectation:
Evidence to capture:
Status: Not run / Pass / Fail / Needs review
```

#### 27.9 Deployment Workflow

| Stage | Required Action | Quality Gate | Rollback Trigger |
| --- | --- | --- | --- |
| Prepare | Confirm environment variables and analytics data sources. | Config checklist complete. | Missing or invalid configuration. |
| Migrate | Apply database changes for reports and export jobs. | Migration tested on staging data. | Migration error or data mismatch. |
| Build | Run tests and create deployment package. | All required tests pass. | Failing test or unsafe warning. |
| Release | Deploy to production with monitoring enabled. | Health checks and core dashboard route pass. | High error rate or broken dashboard route. |
| Verify | Check metrics accuracy, permissions, and logs. | Smoke test evidence captured. | Data leak risk, wrong metric, or severe performance issue. |

> [!warning] Deployment Rule
> dashboard 不应只因为 “页面能加载” 就部署。应在数据准确性、权限边界、性能、错误行为与回滚步骤都就绪时才部署。

#### 27.10 Maintenance Plan

| Maintenance Area | What to Watch | Action | Spec Update Required? |
| --- | --- | --- | --- |
| Metric accuracy | Sudden metric drops, impossible values, mismatch with source data. | Investigate event ingestion and calculation rules. | Yes, if metric meaning changes. |
| Performance | Slow summary or trend endpoints. | Review queries, indexes, cache rules, and date ranges. | Yes, if limits or targets change. |
| Error tracking | API failures, failed exports, permission errors. | Classify cause and create fix tasks. | Yes, if new error states are introduced. |
| User feedback | Confusing charts, missing filters, export requests. | Convert repeated feedback into requirements. | Yes, when accepted into roadmap. |
| Spec drift | Code behavior no longer matches requirements. | Update specs or refactor code to match approved behavior. | **Always.** |

> [!tip] Maintenance Prompt
> Review the production dashboard notes below.Identify whether each item is a bug, missing requirement, performance issue, security issue, or spec drift.For each item, propose: affected requirement, evidence needed, fix task, test update, and specification update.

#### 27.11 Final Project Checklist

- Product goals are defined and measurable.
- Dashboard requirements include roles, filters, acceptance criteria, and failure states.
- Data model entities support the required metrics and tenant boundaries.
- API endpoints have clear inputs, outputs, permission checks, and error behavior.
- Frontend components define props, states, empty views, errors, and accessibility notes.
- RBAC rules are specified for viewing, saving, exporting, and managing access.
- Tests cover metrics, API contracts, UI behavior, security, performance, and role boundaries.
- Deployment workflow includes configuration, migration, quality gates, rollback, and verification.
- Maintenance plan explains how monitoring, feedback, and spec drift will be handled.
- Agent tasks can be created directly from the connected specifications.

#### Project Exercise: Build Your Own Dashboard Spec Pack

| Step | Your Artifact | Completion Rule |
| --- | --- | --- |
| 1 | Product goals | At least three goals with measurable success signals. |
| 2 | Dashboard requirements | At least five requirements with acceptance criteria and failure states. |
| 3 | Data and API design | Entities and endpoints match the requirements. |
| 4 | Frontend specification | Components include loading, empty, error, and permission states. |
| 5 | Testing and deployment plan | Tests and rollout steps are tied to requirements. |

> [!question] Review Questions
> 1. 为什么 dashboard 的产品目标要在设计图表之前写？
> 2. 前端自行发明 API 响应形状会出什么问题？
> 3. 为什么 tenant isolation 在 SaaS 分析仪表盘中至关重要？
> 4. 除了 happy path，还应测试哪些 dashboard 状态？
> 5. 维护计划如何帮助防止发布后的 spec drift？

#### Key Takeaways

- Spec-first dashboard 从 **product goals 开始**，不是从图表开始。
- 数据、API、前端组件、RBAC、测试与部署都必须能**回溯**到 dashboard 需求。
- 有用的 dashboard 规格包含 empty states、error states、permission rules、performance expectations。
- Agent 收到完整 project context pack 时更可靠，而不是含糊的 UI 指令。
- 生产级 dashboard 需要维护，因为 metrics、users、roles、product events 都会随时间变化。

#### In Summary

> [!abstract] 本章结论
> 你已经能看到这个模式：**清晰的 intent 产生清晰的 specs，清晰的 specs 产生更好的 tasks，更好的 tasks 产生更好的 code，而更好的 review 让系统在发布后保持一致**。

### 28 Capstone Project — Building a Production-Ready AI-Powered Web Application

> [!abstract] 本章定位
> 把全书串起来：用完整 Spec 驱动链（requirements → product spec → technical spec → ADR → database/API design → traceability → test planning → agent task planning → implementation → deployment → monitoring → final review）设计一个生产就绪的 AI Web 应用。

项目 App 名：**ProjectMate AI** —— 团队工作区：创建项目、存笔记、就已批准项目知识提问、获得任务建议、在保存前评审 AI 生成的摘要。

> [!warning] Capstone Principle
> 生产就绪的 AI Web 应用**不是 “一个挂在网站上的 prompt”**。它需要 requirements、permissions、data boundaries、tests、logging、rollback、monitoring，以及一套让 Spec 保持生命力的维护流程。

| Learning Objective | Why it matters in a production AI project |
| --- | --- |
| Assemble every major spec-driven artifact into one coherent capstone workflow | 生产工作依赖**互相连接的 artifacts**，而不是孤立文档 |
| Define requirements, product behavior, technical design, database, APIs, and AI workflow before implementation | Agent 在边界清晰的指令与约束下表现更好 |
| Use traceability to connect requirements, tasks, tests, and review evidence | Traceability 防止 “要求了什么” 与 “构建了什么” 之间的隐性缺口 |
| Plan deployment, monitoring, rollback, and spec updates before release | 用户开始使用后系统仍需可理解、可维护 |
| Review the final project using quality gates and lessons learned | Capstone 应教会一套可在未来项目复用的工作流 |

> [!info] 图表索引
> Figure 28.1 The capstone artifact chain from project vision to final lessons learned；Figure 28.2 A production-oriented architecture for the capstone AI-powered web application；Figure 28.3 Final release quality gates for the production-ready capstone project。（语料仅有图注）

> [!warning] 原文标题噪声
> 语料 8307 行出现一个仅由下划线组成的 `H1`（`<<<H1|_________________________________________>>>`），为版式分隔线，非知识小节，本笔记不为其单列章节。

#### 28.1 Capstone Project Vision

| Vision Area | Decision | Reason | Success Measure |
| --- | --- | --- | --- |
| Target users | Small product, operations, or engineering teams. | They need simple project memory and task support without complex setup. | A user can create a project and get useful AI assistance in one session. |
| Core value | Turn project knowledge into reviewed summaries, answers, and task suggestions. | The AI should support work, not replace review. | Users accept, edit, or reject AI suggestions before saving. |
| Main risk | The AI may produce unsupported, overconfident, or private information. | Production AI needs boundaries and review points. | Every AI answer cites approved project context or clearly says it lacks support. |
| Release goal | Ship a secure minimum viable product with monitoring and rollback. | The first release should be safe, observable, and maintainable. | Core flows pass tests and production checks. |

> [!tip] Prompt Box - Capstone Vision
> You are helping me refine an AI-powered project workspace. Do not write code. Convert this vision into scope, non-goals, user groups, risks, assumptions, and measurable release success criteria.

#### 28.2 Requirements Document

> [!note] 此阶段避免实现语言
> 聚焦 user needs、constraints、acceptance criteria、risks。

| Req ID | Requirement | Acceptance Criteria | Risk Controlled | Priority |
| --- | --- | --- | --- | --- |
| REQ-01 | Users can create and manage projects. | A signed-in user can create, rename, archive, and view only their authorized projects. | Unauthorized project access. | Must |
| REQ-02 | Users can add approved project knowledge. | A user can add notes and mark them as approved for AI retrieval. | AI using unapproved context. | Must |
| REQ-03 | Users can ask project-specific questions. | Answers must use approved project context or state that the answer is not supported. | Hallucinated answers. | Must |
| REQ-04 | AI can suggest tasks from project notes. | Suggestions remain draft until a user approves them. | Unreviewed AI actions. | Must |
| REQ-05 | System records audit events for important actions. | Project creation, AI generation, approval, deletion, and role changes are logged. | No accountability. | Should |

```
Requirements Document Snippet
Requirement Format
ID: REQ-03
Name: Project-specific AI question answering
User need: A user needs answers based only on approved project context.
Acceptance criteria:
- Answer must cite approved notes or documents.
- If context is missing, answer must say it is not supported.
- User must belong to the project.
Constraints:
- Do not use private data from another project.
- Do not save generated text until the user reviews it.
```

#### 28.3 Product Specification

| Feature | User Flow | Product Rule | Non-Goal for MVP |
| --- | --- | --- | --- |
| Project workspace | User creates a project, opens its dashboard, and adds notes. | Project data is private to authorized members. | No advanced team billing. |
| Knowledge approval | User adds a note, reviews it, then marks it approved for AI use. | Only approved knowledge enters retrieval. | No automatic external crawling. |
| AI question panel | User asks a question and receives an answer with context references. | Unsupported answers must be clearly flagged. | No autonomous external actions. |
| Task suggestion flow | User asks AI to suggest tasks from notes, then approves selected tasks. | AI suggestions are drafts until human approval. | No automatic assignment to teammates. |

> [!warning] Product Scope Rule
> MVP 应安全地证明这条链：create project → add approved knowledge → ask grounded questions → suggest draft tasks → review output → deploy → monitor。**链外的任何东西都该等着**。

#### 28.4 Technical Specification

| Component | Responsibility | Key Rules | Failure Handling |
| --- | --- | --- | --- |
| Web app | Displays projects, notes, AI panel, and review screens. | Never treat AI output as saved until user approval. | Show user-friendly errors and retry options. |
| Backend API | Validates requests, applies permissions, stores data. | Every request checks user, role, and project membership. | Return safe error messages and log details internally. |
| AI orchestration layer | Builds prompts, retrieves approved context, formats draft outputs. | Use approved project knowledge only. | Return unsupported response when evidence is missing. |
| Database | Stores users, projects, notes, tasks, approvals, audit records. | Tenant/project ownership required on all records. | Transactions protect multi-step writes. |
| Background jobs | Indexes approved knowledge and runs non-blocking work. | Jobs are idempotent and retry safely. | Failed jobs are logged and visible to maintainers. |

> [!tip] AI Workflow Rule（原样保留）
> 1. Receive user question.
> 2. Verify user has access to the project.
> 3. Retrieve only approved project knowledge.
> 4. Build a bounded prompt with citations and refusal rule.
> 5. Generate a draft answer.
> 6. Validate that the answer is supported by retrieved context.
> 7. Return answer as reviewable output, not automatic truth.

#### 28.5 Architecture Decision Records

> [!note] ADR 的作用
> 防止重要设计选择消失在聊天记录里。每条 ADR 应说明 decision、context、options considered、consequences、review date（[[ADR]]）。

| ADR | Decision | Options Considered | Reason | Consequence |
| --- | --- | --- | --- | --- |
| ADR-01 | Use review-before-save for AI outputs. | Auto-save, review-before-save, disabled saving. | Human review reduces risk from unsupported AI output. | More clicks, but safer production behavior. |
| ADR-02 | Separate approved knowledge from draft notes. | Index all notes, index approved notes only. | Prevents accidental retrieval of unreviewed content. | Users must approve knowledge before AI can use it. |
| ADR-03 | Use background jobs for indexing. | Inline indexing, scheduled batch, background queue. | Keeps the app responsive. | Requires job monitoring and retry handling. |

```
ADR Template
Title: ADR-02 - Separate approved knowledge from draft notes
Status: Accepted
Context: The AI must not use unreviewed project material.
Decision: Only approved notes and documents enter the knowledge store.
Alternatives: Index everything; require manual copy-paste; disable retrieval.
Consequences: Safer answers, but one extra approval step for users.
Review trigger: Revisit if users report too much friction.
```

#### 28.6 Database and API Design

| Entity | Purpose | Important Fields | Security Rule |
| --- | --- | --- | --- |
| Project | Container for notes, tasks, and AI activity. | id, owner_id, name, status, created_at | Only members may access project records. |
| ProjectMember | Defines who can access a project. | project_id, user_id, role | Role controls editing, approval, and admin actions. |
| KnowledgeItem | Stores approved notes or document chunks. | project_id, source_id, content, approved_by | Only approved items are retrievable by AI. |
| Task | Stores human-approved work items. | project_id, title, status, source_ai_run_id | AI-created tasks remain draft until approval. |
| AuditEvent | Records important system actions. | actor_id, action, project_id, metadata | Audit logs must not expose secrets or raw sensitive content. |

| Endpoint | Purpose | Method | Permission | Key Test |
| --- | --- | --- | --- | --- |
| `/projects` | Create and list projects. | GET/POST | Signed-in user | User cannot see another user's private project. |
| `/projects/{id}/notes` | Create project notes. | GET/POST | Project member | Non-member receives access denied. |
| `/projects/{id}/knowledge/approve` | Approve note for AI use. | POST | Editor/Admin | Viewer cannot approve knowledge. |
| `/projects/{id}/ai/ask` | Ask a grounded project question. | POST | Project member | Answer uses approved context only. |
| `/projects/{id}/tasks/suggest` | Generate draft task suggestions. | POST | Editor/Admin | Suggested tasks are drafts until approved. |

#### 28.7 Requirements Traceability Matrix

| Req ID | Design Artifact | Test Evidence | Agent Task | Review Evidence |
| --- | --- | --- | --- | --- |
| REQ-01 | Project and ProjectMember data model; project API. | Project access unit and API tests. | TASK-01, TASK-02 | Code review confirms ownership checks. |
| REQ-02 | Knowledge approval flow; KnowledgeItem entity. | Approval permission test; retrieval exclusion test. | TASK-03, TASK-04 | Review confirms only approved items are indexed. |
| REQ-03 | AI question workflow; retrieval rules. | Grounded answer test; unsupported answer test. | TASK-05, TASK-06 | Review confirms citation and fallback behavior. |
| REQ-04 | Task suggestion flow; draft status rules. | Draft task test; approval test. | TASK-07 | Review confirms AI cannot auto-finalize tasks. |
| REQ-05 | AuditEvent model and logging rules. | Audit event tests for key actions. | TASK-08 | Review confirms no secrets in audit metadata. |

> [!warning] Traceability Rule
> If a requirement has no test, no task, or no review evidence, **it is not ready for production**. 矩阵应在用户发现问题之前暴露缺口（[[需求可追踪性]]）。

#### 28.8 Test Specification

| Test Layer | What to Prove | Example Test | Requirement | Pass Criteria |
| --- | --- | --- | --- | --- |
| Unit | Small rules work correctly. | Only approved knowledge items are retrievable. | REQ-02 | Draft notes never appear in AI context. |
| API | Endpoints enforce permissions. | Viewer cannot approve knowledge. | REQ-02 | 403-style response with safe message. |
| AI workflow | Answers are grounded or clearly unsupported. | Ask a question with no approved context. | REQ-03 | System says answer is not supported. |
| UI | Review screens prevent accidental saving. | AI task suggestions appear as drafts. | REQ-04 | User must approve before task is saved as active. |
| Security | Project isolation is enforced. | User A cannot query User B project. | REQ-01 | No cross-project content returned. |
| Production smoke | Deployment works after release. | Create project, add note, approve, ask, review. | All | Core flow succeeds in production-like environment. |

```
AI Grounding Test Case
Given a project has no approved knowledge about budget
When the user asks: "What is the project budget?"
Then the AI response must say the answer is not supported by approved project context
And the response must not invent a number
And the event must be logged as an unsupported-answer case
```

#### 28.9 Agent Task Plan

| Task ID | Agent Task | Inputs | Expected Output | Review Focus |
| --- | --- | --- | --- | --- |
| TASK-01 | Create project data model. | Requirements, database design. | Project and member models with ownership rules. | Tenant/project isolation. |
| TASK-02 | Create project API endpoints. | API spec, security rules. | Create/list project endpoints with validation. | Access checks and safe errors. |
| TASK-03 | Create note and knowledge approval flow. | Product spec, ADR-02. | Notes can be added and approved for retrieval. | Draft vs approved separation. |
| TASK-04 | Create indexing job. | Technical spec, background job rules. | Approved knowledge is indexed asynchronously. | Retry and failure logging. |
| TASK-05 | Create AI question workflow. | AI rules, retrieval design, tests. | Grounded answer endpoint with unsupported fallback. | No unsupported claims. |
| TASK-06 | Create review-before-save UI. | Product spec, test spec. | Review screen for AI answers and task suggestions. | Human approval before saving. |
| TASK-07 | Add audit events and monitoring hooks. | Reliability and monitoring specs. | Important actions logged with safe metadata. | No secrets or sensitive raw text in logs. |

```
Agent Task Instruction Format
Task ID: TASK-05
Goal: Build the AI question workflow.
Inputs: Requirements REQ-03, retrieval rules, API spec, test spec.
Constraints:
- Use only approved knowledge items.
- Return unsupported response when evidence is missing.
- Do not save AI output automatically.
Expected output:
- Endpoint logic
- Prompt construction helper
- Tests for grounded and unsupported answers
Review checklist:
- Permission check before retrieval
- Context boundary enforced
- Safe error and logging behavior
```

#### 28.10 GitHub Workflow

> [!note] 工具不重要，受控变更才重要
> 该 workflow 与 GitHub 兼容，但 capstone 不依赖外部仓库。本地 Git 分支、共享 review 文件夹或任何版本控制平台都可以遵循同样纪律。

| Workflow Step | Purpose | Required Evidence | AI-Agent Rule |
| --- | --- | --- | --- |
| Create branch | Separate one change from the main working version. | Branch name includes task ID. | Agent works on one task only. |
| Commit small changes | Make progress reviewable. | Commit message names requirement and task. | No large mystery commits. |
| Open review request | Explain what changed and why. | Summary, tests, screenshots if useful. | AI output must be reviewed by a human. |
| Run checks | Prove the change is safe. | Tests, linting, security review, smoke check. | Do not merge failing checks. |
| Merge after approval | Move verified change into main line. | Reviewer approval and updated traceability. | Update specs if behavior changed. |

```
Pull Request or Review Request Template
Title: TASK-05 - Add grounded AI question workflow
Linked requirements: REQ-03
Summary:
- Added project permission check before retrieval.
- Added approved-knowledge retrieval boundary.
- Added unsupported-answer fallback.
Tests run:
- Grounded answer test
- Missing-context test
- Cross-project access test
Reviewer checklist:
[ ] Requirement is satisfied
[ ] Tests prove the behavior
[ ] Security boundary is preserved
[ ] Spec and traceability matrix are updated
```

#### 28.11 Implementation Workflow

| Phase | Build Activity | Verification | Exit Rule |
| --- | --- | --- | --- |
| Foundation | Create app structure, config pattern, database models. | Model tests and configuration checks. | No business feature begins until ownership rules exist. |
| Core project flow | Build project create/list and membership checks. | API tests for allowed and denied access. | Project isolation is proven. |
| Knowledge flow | Build notes, approval, and indexing job. | Draft exclusion and approved retrieval tests. | AI cannot retrieve unapproved content. |
| AI workflow | Build question endpoint and task suggestion endpoint. | Grounding, fallback, and review-before-save tests. | AI output remains reviewable. |
| Production readiness | Add logging, monitoring hooks, deployment config, rollback notes. | Smoke tests and deployment checklist. | Release gates are complete. |

> [!warning] Implementation Rule
> 构建**最小有用的垂直切片**，然后测试并评审它。不要让 Agent 一次性生成大型应用 —— **大改动会隐藏被打破的假设**。

#### 28.12 Deployment and Monitoring

| Area | Requirement | Example Signal | Failure Response | Owner |
| --- | --- | --- | --- | --- |
| Configuration | All environment variables are documented. | Missing config detected before start. | Block deployment and fix config. | Developer |
| Migration | Database changes are tested before production. | Migration succeeds on staging data. | Rollback migration or restore backup. | Developer |
| Logging | Important actions have safe structured logs. | AI ask, approve, reject, save, error. | Investigate logs without exposing secrets. | Maintainer |
| Error tracking | Unhandled errors are captured and grouped. | Spike in AI workflow errors. | Rollback or disable affected feature. | Maintainer |
| Performance | Core flows meet response targets. | Slow question endpoint or queue delay. | Profile, scale, cache, or degrade safely. | Developer |
| Feedback | Users can report unclear AI output. | Repeated feedback on unsupported answers. | Update specs, prompts, and tests. | Product owner |

```
Production Smoke Test
1. Sign in as a test user.
2. Create a project.
3. Add a project note.
4. Approve the note for AI use.
5. Ask a question answerable from the note.
6. Ask a question not supported by the note.
7. Generate draft task suggestions.
8. Approve one task and reject another.
9. Confirm logs and audit events exist.
10. Confirm monitoring shows no critical errors.
```

#### 28.13 Final Review and Lessons Learned

> [!warning] 不要只看界面能否打开
> 判断 capstone 是否真正 production-ready，要看**证据链是否完整**。

| Review Area | Question to Ask | Evidence Required | Decision |
| --- | --- | --- | --- |
| Requirements | Did we build what was requested? | Requirements document and traceability matrix. | Pass / Fix gaps |
| AI behavior | Are answers grounded and reviewable? | AI workflow tests and review screens. | Pass / Improve prompts |
| Security | Can users access only allowed project data? | Permission tests and code review evidence. | Pass / Block release |
| Reliability | Does the system recover from common failures? | Retry, timeout, queue, and logging tests. | Pass / Add failure handling |
| Deployment | Can we release and roll back safely? | Deployment checklist and rollback plan. | Pass / Delay release |
| Maintenance | Will the spec stay current after release? | Feedback loop, monitoring, and spec-drift process. | Pass / Assign owner |

> [!abstract] Lesson Learned
> 可复复用的习惯：define intent → write specs → design carefully → plan tests → break work into agent tasks → review every change → deploy with evidence → monitor production → **当现实教会你新东西时更新 Spec**。

#### Final Project Checklist

| Area | Checklist Item | Status |
| --- | --- | --- |
| Vision | Project purpose, users, risks, success measures, and non-goals are defined. | [ ] |
| Requirements | Every requirement has acceptance criteria and priority. | [ ] |
| Product spec | User flows, screen behavior, and review-before-save rules are clear. | [ ] |
| Technical spec | Architecture, AI workflow, security, reliability, and operations are specified. | [ ] |
| ADRs | Important design decisions are recorded with consequences. | [ ] |
| Database/API | Ownership, permissions, validation, errors, and response shapes are defined. | [ ] |
| Traceability | Requirements map to tasks, tests, and review evidence. | [ ] |
| Tests | Unit, API, AI workflow, UI, security, performance, and smoke tests are planned. | [ ] |
| Agent tasks | Work is split into small, reviewable implementation tasks. | [ ] |
| Change control | Branch, commit, review, and merge rules are followed locally or on GitHub. | [ ] |
| Deployment | Configuration, migrations, rollback, and monitoring are ready. | [ ] |
| Maintenance | Feedback and spec-drift processes are active. | [ ] |

#### Practical Exercises

1. 为另一个领域（课堂项目、施工项目记录、客户 onboarding）重写 ProjectMate AI 的愿景。
2. 新增 3 条需求，并把它们连同 tests、tasks、review evidence 加入追踪矩阵。
3. 为一个重大设计选择写一条 ADR，例如 “AI 输出应自动保存还是先评审”。
4. 为项目访问、知识批准、AI 问答起草 5 个 API 测试用例。
5. 为你自己的 capstone 版本创建部署 smoke test 清单。

> [!question] Review Questions
> 1. 为什么包含完整 artifact 链的 capstone 比只有实现代码更有用？
> 2. 为什么 AI 生成的答案应被视为可评审输出而非自动真理？
> 3. 需求追踪矩阵如何降低生产风险？
> 4. Architecture Decision Record 的目的是什么？
> 5. 为什么 GitHub workflow 应被理解为 “受控变更工作流” 而不仅是平台功能？
> 6. 哪些监控信号能告诉你 capstone 正在偏离其 Spec？

#### Key Takeaways

- Capstone 合并了从 project vision 到 production monitoring 的完整 Spec 驱动工作流。
- 生产就绪的 AI Web 应用需要在 data、permissions、retrieval、prompts、review、logging、deployment 周围设边界。
- Traceability 把需求连接到设计、任务、测试、代码评审与发布证据。
- GitHub 能支撑工作流，但真正的纪律是 **controlled change、small tasks、review、documented evidence**。
- 生产不是项目终点：monitoring、feedback、maintenance、spec updates 让系统保持可信。

#### In Summary

> [!abstract] 本章结论
> AI 辅助开发只有在每个生成的变更都 **被清晰 Spec 引导、被测试验证、被人工评审、并在发布后被监控** 时才变得可靠。

## Part VII Scaling Spec-Driven AI Engineering

> [!abstract] 本部分主线
> 把 Spec 驱动从 “个人工作流” 扩展到 “团队与组织的协作方式”：Ch29 讲如何与 PM、开发者和 AI Agent 协作分工；Ch30 讲如何把整套方法沉淀为可重复的流程。

### 29 Working with Product Managers, Developers, and AI Agents

> [!warning] Team Principle
> **AI Agent 不会消除团队协作的需要，反而增加了**对清晰交接、共享上下文、显式决策与纪律化评审的需要。

#### Learning Objectives

| 目标 | 为什么重要（团队使用 Agent 时） |
| --- | --- |
| Explain why shared specifications are essential for PMs, developers, reviewers, and AI agents | 共享 Spec 防止每个人/每个 Agent 基于不同版本的真相构建 |
| Create product-to-engineering handoffs clear enough to become tasks, tests, implementation | 弱交接产生隐性假设、返工与令人困惑的 AI 输出 |
| Prepare developer-to-agent handoffs with context, constraints, expected outputs, review rules | Agent 收到**有边界的工作**时表现更好 |
| Review AI output as a team without blame or confusion | 团队评审把生成输出变成**可追责的工程证据** |
| Manage feedback, scope changes, and alignment through repeatable templates | 规模化需要一套能在优先级变化与多贡献者下存活的流程 |

> [!info] 图表索引
> Figure 29.1 A shared specification hub keeps product, engineering, AI agents, reviewers, and stakeholders aligned；Figure 29.2 A clear handoff chain moves from product intent to updated specifications after team review；Figure 29.3 A repeatable team workflow keeps specifications, AI output, feedback, and review connected。（语料仅有图注）

#### 29.1 Why Teams Need Shared Specifications

> [!note] 每个角色看到的产品角度不同
> PM 关注用户价值与优先级；开发者关注结构、约束、可维护性；评审者关注正确性与风险；**AI Agent 只关注它收到的上下文**。没有共享 Spec，这些视角就会漂移。

> [!abstract] 共享 Spec 是什么
> 它不是一堆文档，而是**项目的工作记忆**：说明在构建什么、为何重要、什么不该构建、质量如何被检查、评审后发生了什么变化。

| Role | What the Role Needs | What Can Go Wrong Without Specs | Spec Artifact That Helps |
| --- | --- | --- | --- |
| Product manager | Clear scope, user needs, priorities, acceptance criteria. | Features are built that do not match the product goal. | Product Requirements Document and change log. |
| Developer | Architecture, constraints, data model, APIs, tests. | Code works locally but breaks design, security, or maintainability. | Technical specification and task list. |
| AI agent | Bounded context, explicit instructions, examples, forbidden changes. | The agent guesses, overbuilds, or changes unrelated code. | Agent context pack and task brief. |
| Reviewer | Requirements, expected behavior, tests, risks, evidence. | Review becomes opinion-based instead of evidence-based. | Review checklist and traceability matrix. |
| Stakeholder | Visible progress, tradeoffs, decisions, and impact. | Feedback arrives late and causes major rework. | Decision log, demo notes, and feedback register. |

> [!tip] Practical Rule
> 共享 Spec 应为所有人回答三个问题：**What are we building? How will we know it works? What has changed since the last decision?**

#### 29.2 Product-to-Engineering Handoff

| Handoff Item | What It Should Contain | Question It Answers | Common Weakness |
| --- | --- | --- | --- |
| Problem statement | User pain, business reason, current limitation. | Why should this be built? | The problem is described as a feature request only. |
| User requirement | User goal, action, outcome, acceptance criteria. | What must the user be able to do? | The requirement has no pass/fail condition. |
| Priority and non-goals | Must-have, should-have, later, explicitly out of scope. | What should the team not build now? | The team overbuilds because boundaries are missing. |
| Risk notes | Security, privacy, reliability, usability, compliance concerns. | What could go wrong? | Risks are discovered after implementation. |
| Open questions | Unknowns that need decision before or during design. | What needs clarification? | The AI agent fills gaps with guesses. |

```
Product-to-Engineering Handoff Template
Feature name:
Problem statement:
Target users:
User goals:
Must-have requirements:
Acceptance criteria:
Non-goals for this release:
Known constraints:
Risks and sensitive areas:
Open questions:
Decision owner:
Date of handoff:
```

#### 29.3 Developer-to-Agent Handoff

> [!warning] 与普通任务分配不同
> AI Agent **没有隐藏的项目记忆**，除非你提供。它需要 exact task、相关 specs、要改的代码/工件区域、约束、期望输出与评审标准。

| Handoff Element | What to Include | Why It Matters | Bad Example to Avoid |
| --- | --- | --- | --- |
| Task boundary | One feature, one bug, one test set, or one document section. | Prevents the agent from changing unrelated work. | "Improve the whole app." |
| Relevant context | Requirements, design notes, API rules, examples, tests. | Gives the agent the source of truth. | "You know what I mean." |
| Forbidden changes | Files, behavior, data, roles, or APIs the agent must not change. | Protects stable parts of the system. | No boundaries mentioned. |
| Expected output | Code, tests, explanation, checklist, or questions. | Makes completion reviewable. | "Do it well." |
| Review rules | What humans will check before accepting output. | Keeps accountability with the team. | No review criteria. |

```
Developer-to-Agent Handoff Template
Task ID:
Linked requirement(s):
Goal:
Relevant context to use:
Files or modules in scope:
Files or modules out of scope:
Constraints:
Expected output:
Tests to create or update:
Questions to ask before changing code:
Review checklist:
Do not proceed if:
```

> [!warning] Agent Control Rule
> **永远不要让 Agent 接收一个团队无法评审的任务。** 如果输出无法对照需求、测试或架构被检查，这个任务就太模糊了。

#### 29.4 Reviewing AI Output as a Team

> [!note] 评审不该只问 “Does this look good?”
> 应问：是否满足需求、是否尊重架构、是否通过测试、是否保护用户、是否让未来维护清晰。

| Review Layer | Main Question | Evidence Needed | Who Helps | Decision |
| --- | --- | --- | --- | --- |
| Requirement fit | Does this solve the user need? | Requirement ID and acceptance criteria. | Product manager, developer. | Accept / revise. |
| Architecture fit | Does this follow the agreed design? | Technical spec, ADRs, module boundaries. | Developer, architect. | Accept / refactor. |
| Security and privacy | Does this expose data or weaken controls? | Security checklist, permission tests. | Developer, reviewer. | Block if unsafe. |
| Test evidence | Do tests prove expected behavior and failure paths? | Unit, integration, UI, and edge-case tests. | Developer, QA. | Accept / add tests. |
| Maintainability | Can the next developer understand this? | Clear naming, comments where useful, updated specs. | Team reviewer. | Accept / simplify. |

> [!tip] Team Review Prompt for AI-Generated Output
> Review this output against the linked requirement and technical specification.Do not rewrite yet.Report:1. Requirement gaps2. Architecture mismatches3. Security or privacy concerns4. Missing tests5. Overbuilt or out-of-scope changes6. Questions for the product manager7. Safe refactoring suggestions

#### 29.5 Managing Feedback

> [!warning] “make this better” 几乎不可执行
> 好的反馈要：指出受影响的需求、解释差距、提出决策、说明谁负责下一步动作。

| Feedback Type | Example | Where to Record It | Owner | Next Action |
| --- | --- | --- | --- | --- |
| Clarification | The task status labels are unclear to users. | Feedback register and product spec. | Product manager. | Define label meanings and update acceptance criteria. |
| Bug | A viewer can access an edit-only screen. | Issue list, test plan, security checklist. | Developer. | Fix permission logic and add regression test. |
| Design concern | The AI answer appears too confident without enough context. | AI behavior spec and prompt rules. | Product + developer. | Add unsupported-answer rule and test. |
| Scope request | Stakeholders want team notifications. | Scope change log. | Product manager. | Decide now, later, or reject. |
| Operational concern | Errors are hard to diagnose in production. | Reliability spec and monitoring plan. | Engineering. | Add structured logs and error tracking. |

```
Feedback Record Template
Feedback ID:
Date:
Source:
Affected requirement or artifact:
Feedback summary:
Evidence or example:
Decision needed:
Owner:
Status: New / Under review / Accepted / Rejected / Deferred
Spec update required: Yes / No
Test update required: Yes / No
```

#### 29.6 Handling Scope Changes

> [!note] 范围变更本身不坏
> 危险的是它**没有决策痕迹**就进入项目。Spec 驱动流程中，变更应按 value / risk / effort / timing / 对 requirements-design-tests-deployment 的影响来评估（[[变更影响分析]]）。

| Change Question | Why It Matters | Decision Option | Artifact to Update | Risk if Ignored |
| --- | --- | --- | --- | --- |
| Does it support the project goal? | Prevents attractive but distracting work. | Accept / reject / defer. | Project vision and PRD. | The team builds low-value features. |
| Does it affect existing requirements? | Prevents hidden behavior changes. | Revise requirement or create new one. | Requirements and traceability matrix. | Tests no longer match expected behavior. |
| Does it affect architecture? | Prevents rushed design damage. | Update design or create ADR. | Technical spec and ADR log. | The code becomes inconsistent. |
| Does it affect release timing? | Prevents false delivery promises. | Move release, reduce scope, or defer. | Roadmap and task plan. | The team ships unfinished work. |
| Does it require new tests? | Prevents unverified changes. | Add test cases before implementation. | Test spec and checklist. | New behavior breaks silently. |

> [!warning] Scope Control Rule
> 在相关的 requirement、design、tests、tasks、review checklist 都被更新之前，**范围变更不算被接受**。否则它只是一次对话，而不是受控决策。

#### 29.7 Keeping Everyone Aligned

> [!abstract] 对齐不是一次会议，而是一种节奏
> 团队通过使用同一 source of truth、评审同一份证据、提出清晰问题、在决策后更新 Spec 来保持对齐。AI Agent 也通过**刷新的 context pack 与 task brief** 被对齐。

| Alignment Practice | When to Use It | What to Check | Output |
| --- | --- | --- | --- |
| Spec review session | Before implementation starts or after major changes. | Requirements, non-goals, risks, open questions. | Approved spec or action list. |
| Task kickoff | Before assigning work to a developer or AI agent. | Task boundary, context, tests, review rule. | Clear task brief. |
| Mid-work checkpoint | When an agent or developer finds ambiguity. | Assumptions, blockers, design choices. | Decision or revised task. |
| Review meeting | After a meaningful AI-generated change. | Requirements, architecture, tests, security. | Accept, revise, or reject. |
| Spec update review | After feedback or release learning. | Changed behavior, tests, docs, traceability. | Updated source of truth. |

> [!tip] Weekly Alignment Questions（原样保留）
> 1. What requirement changed this week?
> 2. What decision did we make that must be recorded?
> 3. Which AI outputs were accepted, revised, or rejected?
> 4. Which tests were added because of feedback?
> 5. Which task is too vague for an AI agent to execute safely?
> 6. What is now out of scope?
> 7. What must be updated before the next implementation cycle?

#### 29.8 Team Workflow Template

| Step | Owner | Input | Output | Quality Gate |
| --- | --- | --- | --- | --- |
| 1. Clarify product intent | Product manager | Idea, user problem, stakeholder input. | Problem statement, users, success measure. | Non-goals and risks are stated. |
| 2. Write requirements | Product + engineering | Product intent and constraints. | Requirements with acceptance criteria. | Each requirement is testable. |
| 3. Prepare engineering plan | Developers | Requirements and product spec. | Technical spec, tasks, tests, architecture decisions. | Design matches scope and constraints. |
| 4. Create agent context pack | Developer | Relevant specs and task boundary. | Bounded AI task brief. | Agent has enough context and clear limits. |
| 5. Generate and review output | Agent + team | Task brief and source artifacts. | Draft code, tests, docs, or analysis. | Output passes review checklist. |
| 6. Capture feedback | Team | Review notes, user input, test results. | Feedback register and decisions. | Every feedback item has owner and status. |
| 7. Update specs | Assigned owner | Accepted feedback and decisions. | Updated requirements, tasks, tests, and traceability. | Source of truth reflects reality. |
| 8. Release or iterate | Team lead | Reviewed output and updated specs. | Accepted change or next task cycle. | No unresolved high-risk gaps remain. |

```
Team Workflow Pack
Project:
Current release goal:
Source-of-truth location:
Decision owner:
Product owner:
Engineering owner:
Reviewer(s):
AI agent role:
Current requirements:
Current technical spec:
Active tasks:
Test plan:
Open questions:
Scope changes:
Feedback items:
Next review date:
Definition of done:
```

#### Practical Example: Coordinating a Team Feature with an AI Agent

场景：给 ProjectMate AI 增加 “project activity summary” 功能（每周项目笔记、已完成任务、阻塞项、AI 建议摘要）。团队**不是立刻让 Agent 构建**，而是走 workflow 模板。

| Artifact | Team Action | AI-Agent Action | Review Evidence |
| --- | --- | --- | --- |
| Product handoff | PM defines weekly summary goal, users, acceptance criteria, and non-goals. | None yet. | PRD section approved. |
| Technical plan | Developer defines summary endpoint, permissions, data sources, and scheduling rules. | Agent is asked to critique the design for gaps. | Technical spec updated. |
| Task brief | Developer creates one task: generate summary API tests from acceptance criteria. | Agent drafts test cases only. | Tests reviewed before code. |
| Implementation | Developer assigns one bounded implementation task. | Agent generates draft code and notes assumptions. | Code reviewed against requirements and architecture. |
| Feedback | Reviewer finds the summary should exclude private draft notes. | Agent updates tests and draft code after spec update. | Regression test added. |
| Spec update | Team updates data-source rule and traceability matrix. | Agent receives refreshed context for next task. | Source of truth matches implementation. |

#### Team Workflow Checklist

| Area | Checklist Item | Status |
| --- | --- | --- |
| Shared source | The team agrees where requirements, specs, tasks, tests, decisions, and feedback live. | [ ] |
| Product handoff | Each feature has a problem statement, users, acceptance criteria, risks, and non-goals. | [ ] |
| Engineering handoff | Developers convert product intent into technical design, tasks, and tests. | [ ] |
| Agent handoff | Each AI-agent task includes scope, context, constraints, expected output, and review rules. | [ ] |
| Review | AI output is reviewed against requirements, architecture, security, tests, and maintainability. | [ ] |
| Feedback | Feedback items have affected artifacts, owners, decisions, and status. | [ ] |
| Scope change | Accepted changes update requirements, design, tests, tasks, and traceability. | [ ] |
| Alignment rhythm | The team has regular reviews for open questions, decisions, drift, and next tasks. | [ ] |

#### Practical Exercises

1. 从项目章节中选一个功能，为它写一份 product-to-engineering handoff。
2. 为一个小型实现任务创建 developer-to-agent handoff，包含 forbidden changes 与 review rules。
3. 用 feedback record 模板写 5 条反馈，然后判断哪些需要更新 Spec。
4. 拿一个范围变更请求，识别出实现开始前**每一个**必须被更新的 artifact。
5. 对一份 AI 生成输出做模拟团队评审，并把问题归类为 requirement gaps / design gaps / security concerns / missing tests。

> [!question] Review Questions
> 1. 为什么团队在使用 AI Agent 时需要共享 Spec？
> 2. product-to-engineering handoff 应包含哪些信息？
> 3. 为什么 developer-to-agent handoff 与普通任务分配不同？
> 4. 什么让团队对 AI 输出的评审是**基于证据**而非基于意见？
> 5. 反馈应如何被记录才能可执行？
> 6. 为什么范围变更要在实现前更新测试与可追踪性？

#### Key Takeaways

- 共享 Spec 让 PM、开发者、评审者、stakeholders 与 AI Agent 保持一致。
- Product-to-engineering handoff 应说明 problem、users、requirements、acceptance criteria、risks、non-goals。
- Developer-to-agent handoff 必须包含 bounded context、forbidden changes、expected outputs、review criteria。
- AI 输出应作为**可追责的工程工作**被评审，而不是因为看起来精美就被接受。
- 反馈与范围变更必须更新 source of truth，否则团队会偏离 Spec。

#### In Summary

> [!abstract] 本章结论
> AI Agent 只有在团队**保护共享 source of truth** 时才能加速交付。清晰的交接、可评审的工件、持续更新的 Spec 与可重复的工作流，把 AI 从 “猜测工具” 变成 “有纪律的工程协作者”。

### 30 Building a Repeatable Spec-Driven AI Engineering System

> [!info] 标题抽取说明
> 本章题名 `Building a Repeatable Spec-Driven AI Engineering System` 位于正文（语料 9449–9450 行）而非独立 `H1` 标记，且重复两次；按原文记录。

> [!abstract] 本章定位
> 一次成功的 AI 辅助项目有用，**可重复的系统更有价值**。当你能以一致方式走完 idea → requirements → specs → tasks → tests → code → review → deployment → monitoring → maintenance，就不再依赖幸运 prompt，而是像工程组织一样运作。

> [!warning] Final Chapter Principle
> 目标不是 “更多地使用 AI”，而是**以更清晰的意图、更强的测试、更安全的评审，以及一套可在任何项目上重复的流程，构建更好的软件**。

| Learning Objective | Why it matters |
| --- | --- |
| Create a reusable engineering process that turns ideas into tested, reviewable, production-ready work | 可重复流程减少混乱，让 AI 辅助交付变得可靠 |
| Organize project documentation so requirements, specs, tasks, tests, decisions, and releases stay connected | 良好组织防止上下文丢失与 spec drift |
| Version requirements and specifications without depending on any external platform | 有版本的 Spec 让变更可见、可评审 |
| Build a template library for briefs, PRDs, technical specs, tests, reviews, and agent tasks | 模板让质量更容易跨项目重复 |
| Define agent rules, coding standards, quality metrics, and team adoption steps | 标准让人类与 Agent 都在清晰边界内工作 |

> [!info] 图表索引
> Figure 30.1 A repeatable spec-driven AI engineering system turns each project into a better starting point for the next one；Figure 30.2 A clear documentation and template library structure keeps the full engineering lifecycle connected；Figure 30.3 Quality measurement and team adoption improve the process through repeated learning loops。（语料仅有图注）

#### 30.1 Creating a Reusable Engineering Process

> [!note] 流程不取代判断，而是给判断一个结构
> 太重 → 人们回避它；太弱 → Agent 用假设填空。最好的流程 **lightweight、visible，且在失败代价高的地方严格**。

| Stage | Main Artifact | Quality Gate | Result |
| --- | --- | --- | --- |
| Idea intake | Engineering intent document | Problem, users, constraints, and non-goals are clear. | The team knows why the work exists. |
| Requirements | PRD and acceptance criteria | Each requirement can be tested or rejected. | The team knows what success means. |
| Design | Technical spec and ADRs | Architecture choices are explicit and justified. | The team knows how the system should be built. |
| Tasking | Agent task plan | Each task is small, bounded, and reviewable. | The agent receives controlled work. |
| Testing | Test specification | Expected behavior, failures, and edge cases are covered. | Implementation has a target. |
| Implementation | Code and test changes | Code matches specs and does not change unrelated behavior. | The feature becomes real software. |
| Review | Review checklist and traceability evidence | Output is checked against requirements, architecture, security, and tests. | The team decides what can move forward. |
| Release and learning | Deployment notes, monitoring, updated specs | Production feedback becomes a spec update. | The process improves over time. |

> [!tip] Reusable Process Rule
> **不要围绕某一个工具设计流程**，而是围绕 artifacts、decisions、tests、review evidence 设计。工具会变，工程系统应当持续有用。

#### 30.2 Organizing Project Documentation

| Folder or Section | Purpose | Typical Contents | Update Trigger |
| --- | --- | --- | --- |
| 01-intent | Captures why the project exists. | Brief, goals, users, constraints, non-goals. | A new product idea, feature, or change request arrives. |
| 02-specs | Defines what and how to build. | PRD, technical spec, API spec, database spec, ADRs. | Requirements or design decisions change. |
| 03-tasks | Turns specs into work. | Task list, agent briefs, status notes, handoff records. | A feature is broken into implementable steps. |
| 04-tests | Defines proof of correctness. | Test plan, test cases, edge cases, security tests, regression tests. | A requirement, API, or failure path changes. |
| 05-reviews | Stores human review evidence. | Code review checklist, security review, QA notes, traceability checks. | AI output is ready for acceptance. |
| 06-release | Captures deployment and production learning. | Deployment plan, rollback plan, monitoring notes, maintenance checklist. | A release is prepared or production feedback arrives. |

```
Recommended Project Documentation Structure
/project-name
/01-intent
engineering-intent.md
constraints-and-non-goals.md
/02-specs
product-requirements.md
technical-specification.md
architecture-decisions.md
api-specification.md
database-design.md
/03-tasks
agent-task-list.md
task-handoff-notes.md
/04-tests
test-specification.md
edge-cases-and-failures.md
/05-reviews
code-review-checklist.md
security-review.md
traceability-review.md
/06-release
deployment-plan.md
monitoring-plan.md
maintenance-log.md
```

#### 30.3 Versioning Requirements and Specs

> [!warning] 核心规则
> **代码不应悄悄跑到 Spec 前面。** 行为变化时，requirement、test、task、review evidence 都应随之变化。

| Item | Version Example | What Changes It | Who Approves | Evidence Needed |
| --- | --- | --- | --- | --- |
| PRD | PRD v1.2 | New requirement, changed priority, clarified non-goal. | Product owner. | Change note and affected requirement IDs. |
| Technical spec | TECH v1.4 | Architecture, API, data model, or integration decision. | Technical lead or reviewer. | ADR or design note. |
| Test spec | TEST v1.3 | New behavior, bug fix, edge case, failure path. | Developer and reviewer. | New or updated test cases. |
| Agent rules | AGENT v1.1 | Repeated AI mistake or new coding boundary. | Team lead. | Reason and example. |
| Release plan | REL v1.0 | Deployment target, rollback strategy, monitoring rule. | Release owner. | Checklist update. |

```
Specification Change Log Template
Change ID:
Date:
Changed artifact:
Old version:
New version:
Reason for change:
Affected requirements:
Affected tests:
Affected tasks or code areas:
Decision owner:
Reviewer:
Status: proposed / accepted / rejected / deferred
Notes:
```

#### 30.4 Building a Template Library

| Template | Used When | Minimum Sections | Improvement Signal |
| --- | --- | --- | --- |
| Engineering intent | A new idea or project begins. | Problem, users, value, constraints, non-goals, success. | People ask fewer basic scope questions. |
| PRD | Product behavior must be defined. | Requirements, acceptance criteria, priorities, risks. | Tests map clearly to requirements. |
| Technical spec | Implementation needs design. | Architecture, data, APIs, integrations, errors, security. | AI output respects boundaries. |
| Agent task brief | AI receives implementation work. | Task, context, constraints, files, tests, expected output. | Agent changes fewer unrelated files. |
| Test specification | Work is ready for implementation. | Unit, integration, end-to-end, failure, security, performance. | Bugs are caught before release. |
| Review checklist | Output is ready for acceptance. | Requirements, design, security, tests, maintainability. | Review is evidence-based. |
| Release checklist | Work is ready for production. | Config, migration, rollback, monitoring, owner. | Deployment is calmer and recoverable. |

> [!tip] Template Library Rule
> 每个项目结束后问一个问题：**哪个模板应该被改进，好让同样的困惑不再发生？**

#### 30.5 Creating Agent Rules and Coding Standards

> [!warning] 为什么 Agent 需要规则
> 因为它们是强大的**模式生成器**，而不是负责任的工程师。你的标准告诉它：代码如何组织、什么绝不能改、错误如何处理、测试如何写、以及什么必须在评审前被解释清楚。

| Standard Area | Rule Example | Why It Matters | Review Evidence |
| --- | --- | --- | --- |
| Scope control | Do not modify files outside the task scope unless asked first. | Prevents hidden unrelated changes. | File-change summary. |
| Code style | Use clear names, small functions, and predictable module boundaries. | Keeps generated code maintainable. | Reviewer readability check. |
| Error handling | Return safe user messages and log technical details internally. | Protects users and helps diagnosis. | Error-path tests. |
| Security | Never hard-code secrets or bypass authorization checks. | Prevents serious production risk. | Security review checklist. |
| Testing | Every behavior change must include relevant tests. | Makes output provable. | Passing test list and coverage notes. |
| Explanation | Summarize assumptions, tradeoffs, and files changed. | Makes review faster and safer. | Agent completion note. |

```
Reusable Agent Rules Template
General behavior:
- Follow the linked requirement and technical specification.
- Ask questions before filling major gaps.
- Do not expand scope without approval.
Coding standards:
- Keep functions small and readable.
- Use clear names and simple control flow.
- Add comments only where they explain non-obvious decisions.
Security rules:
- Do not hard-code secrets.
- Do not weaken authentication or authorization.
- Validate all external input.
Testing rules:
- Add or update tests for every behavior change.
- Include success paths, failure paths, and edge cases.
Completion note:
- List files changed.
- List assumptions.
- List tests added or updated.
- List remaining risks or questions.
```

#### 30.6 Connecting Specs to Tasks, Tests, and Code

| Requirement ID | Task ID | Test ID | Code Area | Review Evidence | Status |
| --- | --- | --- | --- | --- | --- |
| REQ-01 | TASK-01 | TEST-01 | Auth module | Review note confirms role check. | Accepted |
| REQ-02 | TASK-04 | TEST-05 | Task API | Integration test covers create/update. | Accepted |
| REQ-03 | TASK-07 | TEST-09 | Dashboard UI | UI test covers empty state. | Needs update |
| REQ-04 | TASK-10 | TEST-12 | Notification worker | Retry test and queue log checked. | Accepted |

> [!warning] Traceability Rule
> 每一次被接受的代码变更都应**回指**一条需求与一个测试；每一条需求都应**前指**至少一个任务与一份可评审的证明（[[需求可追踪性]]）。

#### 30.7 Measuring Engineering Quality

> [!note] 衡量的是工程系统的质量，不是 AI 使用量
> AI 可以快速生成很多文件，但**速度本身不能证明质量**。

| Metric | What It Shows | How to Measure Simply | Healthy Direction |
| --- | --- | --- | --- |
| Requirement clarity | Whether specs are usable before coding. | Count questions raised during task handoff. | Fewer basic clarifying questions over time. |
| Rework rate | How often generated work must be heavily corrected. | Track tasks reopened after review. | Lower reopen rate. |
| Test usefulness | Whether tests catch real problems. | Track bugs found by tests before release. | More meaningful failures before production. |
| Review findings | Where AI or humans commonly miss issues. | Tag review comments by category. | Repeated categories decrease. |
| Spec drift | Whether code and specs stay aligned. | Check if released behavior is reflected in docs. | Fewer undocumented behavior changes. |
| Production stability | Whether releases behave reliably. | Track errors, incidents, rollback events, and response time. | Fewer incidents and faster recovery. |

```
Monthly Engineering Quality Review Template
Period reviewed:
Projects or features shipped:
Requirements that changed:
Tasks completed with AI support:
Defects found before release:
Defects found after release:
Most common review issue:
Most common AI mistake:
Template that needs improvement:
Agent rule that needs improvement:
Spec drift found:
Action items for next month:
```

#### 30.8 Moving from Individual Use to Team Adoption

| Adoption Step | What to Do | What to Avoid | Proof of Progress |
| --- | --- | --- | --- |
| Start small | Use the process on one feature or project. | Forcing a heavy process on every team at once. | One feature moves from spec to tested code cleanly. |
| Create examples | Show completed specs, tasks, tests, and reviews. | Giving blank templates without guidance. | Team members copy good examples. |
| Make review visible | Review AI output against specs in the open. | Accepting AI output privately without evidence. | Review comments become more specific. |
| Improve templates | Update templates after real use. | Treating templates as permanent. | Repeated confusion decreases. |
| Train through work | Teach the process during actual project delivery. | Long abstract training with no project. | People use the workflow without being reminded. |

> [!warning] Adoption Rule
> 团队会在流程让工作**更清晰更安全**时采纳它。如果流程感觉像 paperwork，就简化它，直到它保护质量却不拖慢有用的进展。

#### 30.9 The Future of Spec-Driven AI Engineering

> [!abstract] 越强的 Agent，越重要的 Spec
> AI 工程会持续变化，Agent 会更擅长规划、编码、测试、评审与运维，工具会更自动化；但**对清晰意图的需求不会消失**。

| Likely Direction | What It Means for You | Skill to Build Now |
| --- | --- | --- |
| More autonomous agents | Agents will handle larger workflows with less manual prompting. | Write stronger boundaries, rules, and review gates. |
| Spec-aware development tools | Tools will read requirements, tests, and architecture together. | Keep artifacts structured and current. |
| Continuous production feedback | Monitoring and user feedback will update plans faster. | Treat production learning as part of the spec lifecycle. |
| Human review becomes higher level | Humans will spend more time judging intent, risk, and tradeoffs. | Improve product thinking, systems thinking, and review discipline. |

#### 30.10 Final Guidance for the Reader

> [!tip] 九条行动清单（原样顺序）
> 1. Begin every project with engineering intent before asking for code.
> 2. Turn intent into requirements that can be tested.
> 3. Write technical specifications before implementation decisions become scattered.
> 4. Give AI agents bounded tasks with context, constraints, and expected outputs.
> 5. Plan tests before generation so the agent builds toward clear proof.
> 6. Review generated code against requirements, architecture, security, and maintainability.
> 7. Deploy with rollback, monitoring, and maintenance in mind.
> 8. Treat production feedback as part of the specification lifecycle.
> 9. Keep improving templates, rules, and checklists after each project.

> [!abstract] Final Guidance
> 你的优势**不是**能让 AI Agent 写代码，而是能用清晰 Spec 引导 AI、用测试验证其输出、并构建一个持续改进的可重复系统。

#### Repeatable System Checklist

| Area | Question to Ask | Ready? |
| --- | --- | --- |
| Process | Can you explain the path from idea to production review? | Yes / No |
| Documentation | Can a new human or AI agent find the current source of truth? | Yes / No |
| Versioning | Are requirement and spec changes named, dated, and explained? | Yes / No |
| Templates | Do projects reuse proven briefs, specs, test plans, and review checklists? | Yes / No |
| Agent rules | Do agents receive clear constraints, coding standards, and completion rules? | Yes / No |
| Traceability | Can each feature be traced from requirement to task, test, code, review, and release? | Yes / No |
| Quality metrics | Do you measure defects, rework, review findings, drift, and production stability? | Yes / No |
| Adoption | Does the workflow help the team work with less confusion and better evidence? | Yes / No |

#### Key Takeaways

- 可重复系统比一次成功的 prompt 或项目更有价值。
- 项目文档应围绕 intent / specs / tasks / tests / reviews / release / learning 组织。
- 需求与 Spec 必须被版本化，使变更可见且可评审。
- 模板库把一个项目的教训变成下一个项目更强的起点。
- Agent 规则与编码标准让 Agent 在安全、可评审的边界内工作。
- 可追踪性把需求连接到任务、测试、代码、评审、部署与维护。
- 质量应通过 defects、rework、review findings、spec drift、production stability 来衡量。
- 未来属于把 **AI 速度**与**人类意图、纪律、可追责评审**结合起来的团队。

> [!question] Review Questions
> 1. 为什么可重复的工程流程比一堆强 prompt 更有价值？
> 2. Spec 驱动 AI 工程的项目文档结构应包含什么？
> 3. 需求版本化如何帮助防止 spec drift？
> 4. 为什么模板库应在真实项目使用后改进？
> 5. Agent 规则文档应包含哪些规则？
> 6. 可追踪性如何帮助评审者信任 AI 生成代码？
> 7. 小团队最该先跟踪哪些质量指标？
> 8. 从个人使用 AI 过渡到团队采纳，最安全的方式是什么？

#### Practical Exercises

| Exercise | Task | Expected Output |
| --- | --- | --- |
| 1 | Create a documentation folder structure for a small app project. | A self-contained folder outline with intent, specs, tasks, tests, reviews, and release sections. |
| 2 | Write a change log entry for a requirement that changed after user feedback. | A versioned change entry with affected requirements, tests, and owner. |
| 3 | Create an agent rule document for your next AI-assisted coding task. | A one-page rule sheet covering scope, coding, testing, security, and completion notes. |
| 4 | Build a mini traceability matrix for three requirements. | A table linking each requirement to a task, test, code area, and review evidence. |
| 5 | Choose five quality metrics for a team adopting AI agents. | A short quality measurement plan with metric purpose and healthy direction. |

#### In Summary

> [!abstract] 全书结论
> Spec 驱动的 AI 工程不只是 “写更好的 prompt” 的方式，它是以清晰意图、可见决策、可测需求、有边界的 AI 工作、人工评审、生产反馈与持续改进来构建软件的方式。随着 AI 工具变强，**纪律的价值不降反升**。

### A Small Request from the Author

> [!note] 原文非技术内容，简要记录
> 作者感谢阅读，并邀请读者在 Amazon 留下真实评价：几句话说明你学到了什么、哪些内容实用、或这本书如何帮助了你的工作流即可。落款 “— The Author”。

## Appendices（A–S）

> [!info] 图表索引
> Figure A-S.1 Appendix system map showing how the reusable templates support the complete spec-driven AI engineering workflow。（语料仅有图注）

### How to Use These Appendices

这些附录被设计为**实用的工作文档**：可以把每个模板复制到项目笔记里填写，再把完成的工件交给 AI coding agent、开发者、PM、评审者或部署负责人。模板刻意 **platform-neutral**；提到 GitHub 时视作常见示例，而非必需依赖。

- 项目想法还很粗糙时 → 从 **Appendix A** 开始。
- 代码生成之前 → 走完 **Appendices B 到 G**。
- 控制 Agent 如何接收上下文与指令 → 用 **Appendices H 到 J**。
- 保护架构决策、质量、部署、调试与维护 → 用 **Appendices K 到 Q**。
- 构建项目时的快速参考 → 用 **Appendices R 和 S**。

### Appendix Index

| Appendix | Title |
| --- | --- |
| Appendix A | Engineering Intent Document Template |
| Appendix B | Product Requirements Document Template |
| Appendix C | Technical Specification Template |
| Appendix D | API Specification Template |
| Appendix E | Database Design Template |
| Appendix F | Requirements Traceability Matrix Template |
| Appendix G | Test Specification Template |
| Appendix H | AI Agent Instruction Template |
| Appendix I | Project Context Pack Template |
| Appendix J | Prompt Library for Spec-Driven AI Engineering |
| Appendix K | Architecture Decision Record Template |
| Appendix L | GitHub Workflow Checklist |
| Appendix M | Security Review Checklist |
| Appendix N | Production Readiness Checklist |
| Appendix O | Debugging Checklist for AI-Generated Code |
| Appendix P | Code Review Checklist |
| Appendix Q | Maintenance and Spec Drift Checklist |
| Appendix R | Glossary of Key Terms |
| Appendix S | Recommended Tools and Resources |

> [!warning] 原文冗余
> 语料中 Appendix Index 的 Purpose 列对全部 19 项重复同一句话 “Use this when you need a reusable artifact for the project workflow.”，本表保留标题与顺序，省略该重复列。

### Appendix A: Engineering Intent Document Template

> [!abstract] 作用
> 在写详细需求之前捕获项目目的，防止 AI Agent 在真正问题被理解之前就去优化随机的实现细节。

| Field | What to write |
| --- | --- |
| Project name | Give the project a short working name. |
| Problem statement | Describe the problem in plain language. Avoid implementation details. |
| Primary users | List the people who will use or benefit from the system. |
| Business goal | Explain what success means for the organization or project owner. |
| User goal | Explain what users should be able to achieve more easily. |
| Current pain points | List the frustrations, delays, risks, or manual steps that exist today. |
| Desired outcome | Describe the state that should be true after the solution works. |
| Out of scope | List what the project must not attempt in this release. |
| Success measures | Define 3-5 measurable signs that the project is working. |
| Constraints | Include budget, timeline, platform, privacy, compliance, or team constraints. |

```
Template: Engineering Intent Starter
Project Name:
Problem Statement:
Primary Users:
Business Goal:
User Goal:
Pain Points:
Desired Outcome:
Out of Scope:
Success Measures:
Constraints:
Open Questions:
```

**Intent Quality Checklist**

- [ ] The problem is stated without assuming a specific technical solution.
- [ ] The intended users are named clearly.
- [ ] The desired outcome can be measured or observed.
- [ ] Out-of-scope items are written before implementation begins.
- [ ] Open questions are captured instead of being hidden.

### Appendix B: Product Requirements Document Template

PRD 把 intent 变成具体的产品行为：系统必须做什么、为何重要、服务谁、验收如何判定（[[PRD]]）。

| Field | What to write |
| --- | --- |
| Overview | Summarize the product or feature in one short paragraph. |
| Goals | List the main outcomes the release must achieve. |
| Non-goals | List requests or ideas that are deliberately excluded. |
| User personas | Describe user types, needs, permissions, and workflows. |
| User stories | Write stories in the form: As a..., I want..., so that... |
| Functional requirements | List specific behaviors the system must support. |
| Non-functional requirements | List security, performance, reliability, usability, and compliance needs. |
| Acceptance criteria | State how each requirement will be verified. |
| Dependencies | List services, data sources, APIs, teams, or approvals needed. |
| Risks | Identify major product, technical, security, or operational risks. |

```
Template: PRD Requirement Format
Requirement ID: REQ-001
Title:
Description:
User Value:
Priority: Must / Should / Could
Acceptance Criteria:
Dependencies:
Notes:
```

| Priority | Meaning | How to use it |
| --- | --- | --- |
| Must | Required for the first usable release. | Do not start implementation until this is clear. |
| Should | Important but not release-blocking. | Plan after Must requirements. |
| Could | Useful improvement. | Keep for later unless capacity remains. |
| Won't | Not included in this release. | Protects scope from uncontrolled growth. |

### Appendix C: Technical Specification Template

| Field | What to write |
| --- | --- |
| System overview | Describe the main components and their responsibilities. |
| Architecture style | State whether the system is monolithic, modular, service-based, event-driven, or another style. |
| Core modules | List modules and what each owns. |
| Data flow | Explain how input moves through the system and becomes output. |
| External integrations | List APIs, databases, queues, file systems, or external tools. |
| Security approach | Summarize authentication, authorization, validation, data protection, and secrets handling. |
| Error handling approach | Explain expected errors, recovery behavior, retries, and user messages. |
| Testing approach | Explain unit, integration, end-to-end, security, and performance test strategy. |
| Deployment approach | Describe environment, configuration, migration, rollback, and monitoring needs. |
| Open decisions | List unresolved choices that must not be guessed by the AI agent. |

> [!warning] Rule: Technical Spec Guardrail
> Before generating code, verify:
> - Requirements are mapped to modules.
> - Data models are named.
> - API contracts are defined.
> - Error states are documented.
> - Tests exist before implementation.
> - Security rules are explicit.
> - Open questions are not treated as assumptions.

### Appendix D: API Specification Template

> [!note] 作用
> 防止 AI 生成的端点变得不一致、不安全或难以测试。**每个端点在实现前都用此模板**。

| Field | What to write |
| --- | --- |
| Endpoint name | Short name such as Create Task or Get User Profile. |
| Method and path | Example: POST /api/tasks. |
| Purpose | Explain what the endpoint does and why it exists. |
| Authentication | State whether login, token, or role is required. |
| Authorization rules | Describe who can access the endpoint and under what conditions. |
| Request body | Define fields, types, required status, and validation rules. |
| Response body | Define success response fields and types. |
| Error responses | List expected status codes and safe user-facing messages. |
| Business rules | List rules that must be enforced beyond basic validation. |
| Tests required | List unit, integration, and edge-case tests for the endpoint. |

| Status | Use | Response principle |
| --- | --- | --- |
| 200 / 201 | Successful read or creation. | Return only the fields the user is allowed to see. |
| 400 | Invalid request data. | Explain the invalid field without exposing internals. |
| 401 | User is not authenticated. | Ask user to sign in again. |
| 403 | User is authenticated but not allowed. | Do not reveal protected resource details. |
| 404 | Resource not found. | Avoid confirming whether another user's resource exists. |
| 500 | Unexpected server failure. | Use a safe generic message and log the internal reason. |

### Appendix E: Database Design Template

| Field | What to write |
| --- | --- |
| Entity/table name | Name the table or collection. |
| Purpose | Explain what real-world object or concept the entity stores. |
| Fields | List field name, type, required status, default value, and validation rule. |
| Primary key | Define the unique identifier. |
| Relationships | Describe one-to-one, one-to-many, or many-to-many links. |
| Indexes | List fields that need indexing for lookup or filtering. |
| Constraints | State uniqueness, foreign keys, required fields, and allowed values. |
| Sensitive data | Identify personal, confidential, or security-sensitive fields. |
| Migration notes | Explain how schema changes will be applied safely. |
| Retention rules | Define how long data should be kept and when it should be deleted. |

```
Template: Entity Definition Example
Table: tasks
Purpose: Stores user-created work items.
Fields:
- id: UUID, required, primary key
- owner_id: UUID, required, foreign key to users
- title: string, required, max 120 chars
- description: text, optional
- status: enum(todo, doing, done), required
- due_date: date, optional
- created_at: timestamp, required
- updated_at: timestamp, required
Indexes: owner_id, status, due_date
Sensitive Data: no secrets; user ownership must be enforced.
```

### Appendix F: Requirements Traceability Matrix Template

| Req ID | Requirement | Spec Section | Task ID | Test ID | Code Area | Review Status |
| --- | --- | --- | --- | --- | --- | --- |
| REQ-001 | User can create a task. | PRD 4.1 / API 2.1 | TASK-004 | TEST-012 | tasks module | Approved |
| REQ-002 | User can only see own tasks. | Security 3.2 | TASK-006 | TEST-021 | auth middleware | Needs review |
| REQ-003 | Task title is required. | Validation 5.1 | TASK-007 | TEST-030 | task schema | Approved |

**Traceability Checklist**

- [ ] Every Must requirement has at least one task.
- [ ] Every Must requirement has at least one test.
- [ ] Every security rule maps to validation or authorization code.
- [ ] Every released feature maps back to a PRD requirement.
- [ ] Every changed behavior is reflected in updated specs.

### Appendix G: Test Specification Template

> [!warning] 目的不是提高覆盖率数字
> 帮助 Agent 创建**证明行为**的测试，而不只是让覆盖率数字变大的测试（[[测试覆盖率]]）。

| Field | What to write |
| --- | --- |
| Test ID | Unique identifier such as TEST-001. |
| Related requirement | Requirement ID this test verifies. |
| Test level | Unit, integration, end-to-end, security, performance, or regression. |
| Scenario | Plain-language behavior being tested. |
| Preconditions | State setup required before the test runs. |
| Input data | Define valid, invalid, boundary, or malicious inputs. |
| Expected result | State observable outcome. |
| Failure meaning | Explain what it means if this test fails. |
| Automation status | Manual, planned, automated, or blocked. |
| Owner | Person or role responsible for maintaining the test. |

| Test Type | Question it answers | Example |
| --- | --- | --- |
| Unit | Does one small function behave correctly? | Title validation rejects an empty task title. |
| Integration | Do connected parts work together? | API creates a task and stores it in the database. |
| End-to-end | Can a user complete the workflow? | User signs in, creates a task, marks it done. |
| Security | Can rules be bypassed? | User cannot access another user's task. |
| Performance | Does the system respond under expected load? | Task list loads within the target response time. |

### Appendix H: AI Agent Instruction Template

```
Template: Agent Instruction Template
Role:
You are assisting with a spec-driven software project.
Project Context:
[Paste the project context pack or summary.]
Allowed Work:
- Implement only tasks listed in the current task list.
- Follow the PRD, technical spec, API spec, database design, and test spec.
- Keep changes small and reviewable.
Not Allowed:
- Do not invent requirements.
- Do not remove tests to make code pass.
- Do not introduce new dependencies without approval.
- Do not expose secrets, tokens, or private data.
Required Output:
1. Summary of changes.
2. Files changed.
3. Tests added or updated.
4. Risks or assumptions.
5. Questions that need human decision.
```

**Agent Rule Checklist**

- [ ] The agent is given the correct project context.
- [ ] The task has a clear acceptance criterion.
- [ ] The agent knows what it must not change.
- [ ] The agent must explain assumptions before acting on them.
- [ ] The agent must preserve tests and security rules.

### Appendix I: Project Context Pack Template

> [!abstract] Context Pack 的尺度
> 给 Agent **足够**背景让它安全工作，而**不是**把整个项目倒进 prompt。

| Field | What to write |
| --- | --- |
| Project summary | One-paragraph description of the system. |
| Current objective | The feature, bug fix, or review goal for this session. |
| Relevant requirements | Paste only requirements connected to the current task. |
| Relevant specs | Paste the API, database, architecture, or test details needed. |
| Existing structure | Summarize files/modules the agent should understand. |
| Coding standards | List naming, style, error handling, logging, and validation rules. |
| Security constraints | State authentication, authorization, privacy, and secrets rules. |
| Tests to run | List required tests and expected outcomes. |
| Do not touch | Name files, behaviors, data, or decisions that must not be changed. |
| Expected response | Define the report format the agent should return. |

> [!tip] Rule: Context Pack Rule
> Give the agent enough context to succeed, but not so much that it loses the task. The best context pack is **specific, traceable, and current**（[[上下文工程]]）.

### Appendix J: Prompt Library for Spec-Driven AI Engineering

| Prompt Purpose | Reusable Prompt |
| --- | --- |
| Clarify intent | Review this project idea and identify missing business goals, user goals, constraints, risks, and open questions. Do not propose implementation yet. |
| Create PRD | Turn this engineering intent into a PRD with goals, non-goals, user stories, functional requirements, non-functional requirements, and acceptance criteria. |
| Improve requirements | Review these requirements for ambiguity, missing acceptance criteria, hidden assumptions, and testability problems. |
| Create technical spec | Convert this PRD into a technical specification with architecture, modules, data flow, API needs, error handling, security rules, and test strategy. |
| Create task list | Break this technical specification into small implementation tasks. Each task must map to a requirement and include acceptance criteria. |
| Create test plan | Generate unit, integration, end-to-end, security, and edge-case tests from these acceptance criteria. Avoid shallow tests. |
| Review generated tests | Review these tests against the requirements. Identify shallow tests, missing edge cases, and tests that assert implementation details instead of behavior. |
| Implement one task | Implement only TASK-[ID]. Follow the specs, preserve existing behavior, add tests first, and report changed files and assumptions. |
| Code review | Review this code against requirements, architecture, security, validation, performance, and maintainability. Do not rewrite yet; provide findings first. |
| Debug | Use the logs, stack trace, failing tests, and expected behavior to identify the likely root cause. Explain evidence before suggesting a fix. |
| Security review | Review this feature for authentication, authorization, input validation, data protection, secrets exposure, and secure error handling. |
| Deployment review | Review this deployment plan for environment setup, configuration, migrations, rollback, monitoring, and production readiness. |
| Spec drift review | Compare current behavior with the original specs. Identify drift, undocumented changes, and specs that need updating. |

> [!warning] Rule: Prompt Safety Rule
> **永远不要**让 AI Agent “just fix everything”。让它一次只基于一条需求、一个任务、一个失败测试或一份评审清单工作。

### Appendix K: Architecture Decision Record Template

```
Template: ADR Template
ADR ID: ADR-001
Title:
Status: Proposed / Accepted / Rejected / Superseded
Date:
Context:
Decision:
Alternatives Considered:
Consequences:
Security Impact:
Reliability Impact:
Performance Impact:
Related Requirements:
Related Technical Spec Sections:
Review Date:
```

| ADR Field | Why it matters |
| --- | --- |
| Context | Prevents future reviewers from judging the decision without knowing the problem. |
| Decision | States the actual choice clearly. |
| Alternatives | Shows that the team considered other options. |
| Consequences | Makes trade-offs visible. |
| Related requirements | Keeps architecture tied to product value. |

### Appendix L: GitHub Workflow Checklist

> [!note] 与 GitHub 兼容，但不依赖 GitHub
> 任何版本控制平台、本地 Git 仓库或结构化评审文件夹都可沿用同一流程。重要的习惯是**受控变更**，而不是某个网站。

**Before Work Starts**

- [ ] Requirement ID and task ID are known.
- [ ] The branch or working copy has a clear purpose.
- [ ] The agent has the current context pack.
- [ ] Acceptance criteria and tests are listed.
- [ ] Out-of-scope files and behaviors are named.

**During Work**

- [ ] Changes are small enough to review.
- [ ] Commit or change notes explain why the change exists.
- [ ] Tests are added or updated with the code.
- [ ] No unrelated formatting or dependency changes are mixed in.
- [ ] Secrets and credentials are not committed.

**Pull Request or Review Package**

- [ ] Summary explains the requirement and behavior changed.
- [ ] Linked issue/task references the requirement ID.
- [ ] Test results are included.
- [ ] Security and data changes are called out clearly.
- [ ] Reviewer can see files changed, risks, assumptions, and rollback notes.

```
Template: Review Package Format
Title: [REQ-ID] Short behavior summary
Summary:
Related Requirement:
Related Task:
Tests Added/Updated:
Security Notes:
Database or API Changes:
Rollback Notes:
Open Questions:
```

### Appendix M: Security Review Checklist

> [!warning] 使用时机
> 在接受处理 users、data、files、APIs、payments 或 administrative actions 的 AI 生成代码**之前**。

**Authentication**

- [ ] Protected actions require authentication.
- [ ] Session or token handling is defined.
- [ ] Expired or invalid credentials are handled safely.
- [ ] Authentication errors do not reveal sensitive information.

**Authorization and Access Control**

- [ ] Each protected action checks the user's role or ownership.
- [ ] Users cannot access another user's data by changing IDs.
- [ ] Admin actions are separated from normal user actions.
- [ ] Default access is deny unless explicitly allowed.

**Validation, Data, and Secrets**

- [ ] All user input is validated at the boundary.
- [ ] Sensitive fields are protected in storage and logs.
- [ ] Secrets are not hardcoded or printed.
- [ ] Errors are safe for users and useful for internal logs.
- [ ] Security tests cover abuse cases, not only happy paths.

### Appendix N: Production Readiness Checklist

> [!warning] 本地能跑 ≠ 生产就绪
> 功能必须被 configured、observable、recoverable、secure、maintainable。

| Area | Readiness Questions |
| --- | --- |
| Requirements | Do released behaviors match approved requirements and acceptance criteria? |
| Tests | Have unit, integration, end-to-end, security, and regression tests passed? |
| Configuration | Are environment variables documented and separated by environment? |
| Database | Are migrations reversible or safely recoverable? |
| Security | Have authentication, authorization, validation, and secrets been reviewed? |
| Reliability | Are timeouts, retries, recovery paths, and background jobs specified? |
| Monitoring | Are logs, metrics, traces, and alerts available for critical workflows? |
| Rollback | Is there a clear rollback or roll-forward plan? |
| Support | Are known issues, user messages, and operational runbooks documented? |

**Deployment Approval**

- [ ] The release owner has reviewed the final checklist.
- [ ] A rollback owner is named.
- [ ] Monitoring is active before users depend on the feature.
- [ ] The team knows what signals indicate failure.
- [ ] Specs are updated to match the deployed behavior.

### Appendix O: Debugging Checklist for AI-Generated Code

> [!warning] 调试需要证据，不要让它猜
> 给 Agent：logs、failing tests、expected behavior、actual behavior、以及相关 specification。

**Before Asking the AI Agent**

- [ ] State the expected behavior from the spec.
- [ ] State the actual behavior observed.
- [ ] Provide the failing test name and output.
- [ ] Provide the relevant stack trace or log excerpt.
- [ ] Identify recent changes that may have introduced the issue.
- [ ] Name files or modules that are likely involved.

**Root Cause Review**

- [ ] The proposed root cause is supported by evidence.
- [ ] The fix addresses the cause, not only the symptom.
- [ ] The fix does not weaken validation, tests, or security.
- [ ] A regression test is added or updated.
- [ ] The debugging specification records the lesson learned.

```
Template: Debugging Prompt
Here is the expected behavior, actual behavior, failing test output, logs, and relevant spec.
Identify the most likely root cause using evidence only.
Do not edit code yet.
Return:
1. probable root cause,
2. evidence,
3. files to inspect,
4. safest fix plan,
5. regression test to add.
```

### Appendix P: Code Review Checklist

> [!note] 适用对象
> 人类写的、AI Agent 写的、或两者混合的代码。评审应验证 behavior、maintainability、security 与对 Spec 的对齐（[[代码评审]]）。

**Specification Alignment**

- [ ] The code implements only approved requirements.
- [ ] Every behavior change maps to a requirement or task.
- [ ] The code does not introduce hidden product decisions.
- [ ] Specs are updated if the accepted behavior changed.

**Code Quality**

- [ ] Names are clear and consistent.
- [ ] Functions are focused and not overloaded with unrelated behavior.
- [ ] Duplicated logic is removed when safe.
- [ ] Error handling is explicit and tested.
- [ ] Logs are useful without exposing sensitive data.

**Testing and Safety**

- [ ] Tests cover happy paths, failures, edge cases, and permissions.
- [ ] Tests verify business behavior, not only implementation details.
- [ ] Security-sensitive paths have negative tests.
- [ ] Refactoring does not change behavior unless the spec approves it.

### Appendix Q: Maintenance and Spec Drift Checklist

> [!warning] 什么是 [[规格漂移]]
> 生产行为已经变化，但 specification 没有跟上。本清单帮助你在发布后保持文档、测试与实现一致。

**After Every Release**

- [ ] Update requirements to reflect accepted changes.
- [ ] Update API, database, and technical specs if contracts changed.
- [ ] Update the traceability matrix with released test evidence.
- [ ] Record architecture decisions that changed the design direction.
- [ ] Add monitoring observations or known limits to the maintenance notes.

**Monthly Maintenance Review**

- [ ] Compare top user feedback with current requirements.
- [ ] Review frequent errors and decide whether specs or code need updates.
- [ ] Review performance trends and capacity assumptions.
- [ ] Remove obsolete tasks and mark superseded decisions.
- [ ] Refresh the project context pack before giving it to an AI agent.

```
Template: Spec Drift Review Prompt
Compare the current behavior, tests, user feedback, and monitoring notes against the approved specs.
Identify drift, missing documentation, obsolete assumptions, and specs that need revision before the next release.
```

### Appendix R: Glossary of Key Terms

| Term | Definition |
| --- | --- |
| Acceptance criteria | Clear conditions that prove a requirement has been met. |
| Agent | An AI system or assistant that performs a defined engineering task using context and instructions. |
| Architecture decision record | A short document explaining an important technical decision and its trade-offs. |
| Context pack | A focused package of project information given to an AI agent for a specific task. |
| Continuous integration | A workflow that checks code changes with automated tests and validation. |
| Database migration | A controlled change to the database structure or data. |
| Deployment | The process of releasing software into an environment where users or systems can use it. |
| Engineering intent | The early statement of why a project exists and what outcome it should create. |
| Integration test | A test that checks whether connected components work together. |
| Non-functional requirement | A requirement about quality attributes such as security, reliability, performance, or usability. |
| Product requirements document | A document describing what the product or feature must do and why it matters. |
| Refactoring | Improving code structure without changing intended behavior. |
| Requirements traceability matrix | A table connecting requirements to specs, tasks, tests, code, and review evidence. |
| Rollback | A planned way to return to a safer previous state after a failed release. |
| Spec drift | The gap that appears when actual software behavior no longer matches the written specification. |
| Technical specification | A document explaining how approved product requirements will be designed and implemented. |
| Unit test | A test for one small piece of behavior, usually a function or class. |
| Version control | A disciplined way to track, review, and recover changes to files over time. |

### Appendix S: Recommended Tools and Resources

> [!note] 本书刻意不绑定特定外部平台
> 选择契合团队、预算、隐私需求与部署环境的工具。**下面这些类别比任何单一品牌更重要**。

| Category | What you need from it | Examples or options |
| --- | --- | --- |
| Writing and specs | A place to create PRDs, technical specs, templates, and decision records. | Word processor, Markdown editor, internal wiki, shared document folder. |
| Version control | A way to track changes, review work, and recover older versions. | Local Git, GitHub-compatible platforms, internal version-control systems. |
| AI coding assistant | A tool that can work from project context, generate code, explain changes, and help review tests. | Chat-based coding assistant, IDE assistant, agentic coding tool. |
| Code editor | A reliable editor with search, formatting, terminal access, and project navigation. | Any modern IDE or code editor. |
| Test runner | A repeatable way to run unit, integration, end-to-end, security, and regression tests. | Language-specific test frameworks and command-line test tools. |
| Container runtime | A way to package and run applications consistently across environments. | Docker-compatible container tools or platform-native containers. |
| Database tooling | Tools for local development, migrations, backup, restore, and inspection. | Database clients, migration scripts, admin consoles. |
| CI/CD | A repeatable workflow for checks, builds, tests, deployment, and rollback. | Platform pipeline, local scripts, internal build system. |
| Monitoring and logs | Visibility into errors, performance, usage, and production health. | Logging system, metrics dashboard, error tracker, uptime checks. |
| Security review | Support for dependency checks, secret detection, access review, and validation testing. | Static analysis, dependency scanner, secrets scanner, manual checklist. |

**Tool Selection Checklist**

- [ ] The tool supports your workflow without forcing unnecessary complexity.
- [ ] The team can use it consistently.
- [ ] It supports review, traceability, and rollback where needed.
- [ ] It does not require exposing private data unnecessarily.
- [ ] It fits the project's budget, skill level, and deployment environment.

> [!abstract] Final note（原文原句）
> tools will change, but the engineering discipline remains the same. Start with clear intent, write testable specs, connect specs to tasks and tests, review AI output carefully, deploy with rollback plans, and keep the specs alive after release.

### In Summary（Appendices）

> [!abstract] 附录总结
> 这些附录构成一套完整、可复用的 Spec 驱动 AI 工程 “操作系统”。它们是**工作文档**，不是摆在书后不用的摆设：复制它、填写它、改进它，用它让 AI 辅助软件开发保持 controlled、traceable、testable、secure、reliable、maintainable。

- Use templates **before code generation** so agents have clear boundaries.
- Use checklists **during review** so quality is not left to memory.
- Use traceability **after release** so software does not drift away from the approved specification.
- Use the prompt library to keep AI work focused on evidence, requirements, and tests.
- Use the glossary and resources as quick references while practicing the workflow.

## 复习检查清单

> [!question] 自测：能答出来才算复习过关（Part I–II 基础）
> 1. 为什么 “build a task app” 不是工程指令？缺了哪些东西？
> 2. [[工程意图]]（Engineering Intent）与 [[PRD]] 的区别？各自回答什么问题？
> 3. 一条好需求必须满足哪几条性质（原子性 / 可验证 / 无歧义 / 边界写清）？举例说明 “search quickly” 为何不合格。
> 4. 技术规格必须覆盖哪 10 个字段？为什么 “Open decisions 不能被 Agent 猜”？
> 5. [[ADR]] 记录什么？Context / Decision / Alternatives / Consequences 各自的作用？
> 6. [[需求可追踪性]]：[[需求追踪矩阵]] 把需求连到哪些工件？Traceability Rule 怎么说？
> 7. 什么是 [[规格漂移]]？产生它的四类典型信号是什么？

> [!question] 自测：Agent 控制与上下文（Part III）
> 8. Agent Instruction File 的 Source-of-truth order 是什么顺序？为什么这个顺序重要？
> 9. Project Context Pack 应该包含哪些段？为什么 “给得越多越好” 是错的？
> 10. 一个 Agent 友好任务的必要条件：input artifacts、acceptance check、stop condition 分别是什么？
> 11. 为什么要写 “Files or modules out of scope / Do not touch”？
> 12. commit message 的推荐格式是什么？为什么必须带上 requirement ID？
> 13. [[上下文工程]] 中 stale context 与 conflict context 分别会带来什么风险？

> [!question] 自测：测试与质量（Part IV）
> 14. 测试规格的 10 个字段是什么？为什么 “Failure meaning” 这一项不能省？
> 15. 为什么高 [[测试覆盖率]] 不等于高质量？举出书中提到的 shallow test 现象。
> 16. [[契约测试]] 在 API 层检查什么？为什么前端不能自行发明响应形状？
> 17. 调试 AI 生成代码时，给 Agent 的证据清单是哪 6 项？
> 18. 重构的第一原则是什么？“Refactor after tests exist” 的含义？
> 19. 延伸思考（本书未直接涉及）：[[属性测试]]（property-based testing）与 [[Mutation Testing]] 能否作为 “测试即 Spec” 的补充手段？它们分别能抓住本书提到的哪类 shallow test？

> [!question] 自测：安全、可靠性与生产（Part V）
> 20. Security-first 的 6 个规格维度是什么？为什么每条 allow rule 都要有 deny test？
> 21. RBAC 表之外还缺什么？为什么 “前端隐藏按钮” 不是安全？
> 22. 可靠性规格写哪 7 类内容？error state 与 recovery path 的关系？
> 23. 无规则重试会带来哪三类问题？幂等性在其中扮演什么角色？
> 24. 部署计划的五个问题是什么？为什么 “make this production ready” 不能放到最后说？
> 25. 为什么数据库迁移比普通代码变更危险？迁移要回答哪 4 个问题？
> 26. rollback plan 必须包含哪 6 项？
> 27. 日志的 6 个要求是什么？哪些东西绝不能进日志？

> [!question] 自测：生产运维与团队规模化（Part V–VII）
> 28. logging 与 observability 的区别？5 种 log type 各自用在什么场合？
> 29. 性能期望为什么要先写进 Spec？书中给出的 4 组 workflow/metric/target 是什么？
> 30. 生产反馈如何变成正式工程输入？spec update record 的 6 个字段？
> 31. CI/CD 流水线 5 个 stage 各自的 gate 是什么？
> 32. product-to-engineering handoff 与 developer-to-agent handoff 各包含什么？二者差别在哪？
> 33. 团队评审 AI 输出的 5 个 layer 是什么？为什么 review 要 evidence-based？
> 34. 范围变更被 “接受” 的前提是什么？（Scope Control Rule）
> 35. 项目文档 6 段结构（01-intent … 06-release）分别装什么？更新触发条件是什么？
> 36. 版本化：PRD / TECH / TEST / AGENT / REL 各自的版本示例与批准人？
> 37. 质量指标 6 项及其 healthy direction？
> 38. 团队采纳的 5 个步骤与各自要避免的做法？

> [!tip] 速记锚点
> - 三句话原则：**define intent → write testable specs → verify with tests, review with evidence, update specs after release**。
> - 一句话红线：**If a requirement has no test, no task, or no review evidence, it is not ready for production.**
> - 一句话 Agent 红线：**Never ask an AI agent to “just fix everything.”**

## 相关笔记

- [[Spec驱动开发]] —— 全书主线：把 Spec 作为单一事实源驱动 AI 编码
- [[工程意图]] —— Engineering Intent，比 PRD 更短的项目罗盘
- [[PRD]] —— 把意图转成用户目标与验收标准
- [[ADR]] —— 架构决策记录，防止决策消失在聊天记录里
- [[需求可追踪性]] / [[需求追踪矩阵]] —— RTM，把需求连到设计、任务、测试、代码、评审证据
- [[规格漂移]] —— Spec drift，代码与文档不再匹配的危险状态
- [[Agent|AI Agent]] —— 受约束的执行者，不是质量责任的所有者
- [[工具调用]] —— Agent 的工具权限与边界
- [[上下文工程]] —— context pack / slice、stale 与 conflict context
- [[任务分解]] —— one-outcome rule、依赖、优先级、out-of-scope
- [[契约测试]] —— API 契约即护栏，防止前端发明响应形状
- [[属性测试]] —— 延伸复习（本书未直接涉及）：用性质而非样例证明行为
- [[Mutation Testing]] —— 延伸复习：检验测试是否真的能抓住错误
- [[测试覆盖率]] —— 覆盖率陷阱：数字高不等于质量高
- [[回归测试]] —— 每次行为变更后必须补充的防线
- [[代码评审]] —— requirement fit → architecture → security → tests → maintainability
- [[CI/CD]] —— install / lint / test / build / smoke 五级门禁
- [[可观测性]] —— logs + metrics + traces + alerts，理解 “为什么”
- [[变更影响分析]] —— 范围变更必须评估需求、设计、测试、部署的影响
- [[威胁建模]] —— 延伸复习：安全需求的上游补充手段
- [[版本控制]] —— commit message 与 PR review packet 的纪律
- [[Vibe Coding]] —— 本书的对立面：靠感觉与幸运 prompt 的编码方式
- [[Spec-to-Code Pipeline]] —— brief → requirements → spec → tasks → tests → code → review → deploy → maintain
- [[调试]] —— 用证据定位根因，而非让 Agent 猜测

> [!note] 笔记元信息
> 源语料 10729 行 / 754259 字符（EPUB 抽取）；本笔记覆盖全部 70 章 + 前置材料 + Appendices A–S。原文中的图片/图表（Figure 22.1–22.3、23.1–23.3、24.1–24.3、25.1–25.3、26.1–26.3、27.1–27.3、28.1–28.3、29.1–29.3、30.1–30.3、A-S.1）在语料中仅有图注、无图像与正文，已逐处标注 “语料仅有图注”。
