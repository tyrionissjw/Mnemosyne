---
title: "The New SDLC with Vibe Coding: From Ad-Hoc Prompting to Agentic Engineering"
source: "The New SDLC with Vibe Coding - From Ad-Hoc Prompting to Agentic Engineering (Addy Osmani, Shubham Saboo etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Addy Osmani, Shubham Saboo, Sokratis Kartakis"
tags:
  - AI
  - Vibe Coding
  - Agentic Engineering
  - SDLC
  - 上下文工程
  - 复习笔记
date: 2026-12-02
type: review-note
pages: 51
status: 精读完成
rating: 核心必复习
source_chars: 64192
---

# The New SDLC with Vibe Coding: From Ad-Hoc Prompting to Agentic Engineering

> [!abstract] 全文主线
> 这是一篇 2026 年 5 月发布的**立场论文**（非技术手册），主张软件工程的核心动作已从「写语法」转向「表达意图」。全文用五个心智模型串起来：① **光谱**——从 vibe coding（随意提示、接受输出）到 agentic engineering（规格 + 测试 + 护栏 + 人类监督）；② **上下文工程**——代码质量取决于给 agent 的上下文而非提示词技巧，六类上下文与静态/动态的取舍；③ **新 SDLC**——AI 只压缩了实现阶段，需求/架构/验证仍是人速， bottleneck 前移后移；④ **工厂模型 + Harness**——开发者的产出是「生产代码的机器」，模型只是引擎，真正决定行为的是包裹它的 harness（规则文件、工具、沙箱、编排、hooks、可观测）；⑤ **经济学与行动建议**——vibe coding 是低 CapEx/高 OpEx（token 燃烧 + 维护税），agentic engineering 相反，并用 TCO 而非速度衡量。开发者角色从 **conductor**（实时手把手）迁移到 **orchestrator**（异步多 agent 委派），80% 问题（最后一公里靠上下文知识）是核心未解难题。

> [!note] 阅读定位
> 原文篇幅短（51 页 / 6.4 万字），但**密度高、断言多、数据多为二手引用**。本笔记逐节展开原文全部 44 条目录条目，所有数字都标注来源语境；原文自我矛盾与脚注错位处用 `[!warning]` 原位标注，**不替作者补全**。

## Introduction（p6）

> [!abstract] 引入的核心断言
> 编程在历史上一直是「翻译」：人话理解问题 → 抽象设计 → 机器语法实现。现在这层摩擦正在坍塌——开发者表达 **what**，机器处理 **how**，人提供意图、架构与判断（p6-7）。

- **时代坐标（p7）**：截至 2026 年初，原文给出 **85% 专业开发者定期使用 AI coding agents、51% 每天使用、约 41% 新代码由 AI 生成**（脚注 1 引 GetPanto / Index.dev 两份行业统计，属二手数据，非一手实验）。
- **演进链（p7-8）**：autocomplete（token 预测）→ inline 建议（补全整函数）→ chat 界面（自然语言描述功能）→ 自主 agent（clone 仓库、规划多文件改动、沙箱执行、跑测试、提 PR，全程无人工敲代码）。
- **光谱的两端（p8）**：
  - `vibe coding`：提示 AI、接受返回，"does it seem to work?" 就完事；
  - `agentic engineering`：AI 是受约束系统中的实现引擎，人类保留对架构、正确性、质量的监督权。
- **措辞的政治性（p8）**：原文特别提醒——对 CTO 说「我们在 vibe coding 支付系统」会（也应该）拉响警报；说「我们在做 agentic engineering，AI 在人类设计的约束下实现、测试覆盖保证正确性」则是完全不同的对话。

> [!info] 建议复习原书图表：第 8 页 - 图 1 From Autocomplete to Autonomy
> 核心结论：自主性是从「补全一行」到「交付一个 PR」的连续谱，不是开关；SDLC 每一阶段都被重塑，但重塑得不均匀。

### Why this paper, why now（p9）

工具和范式每周都在出现，团队需要的是**能活过工具迭代的框架**——不是几个月就过时的快照，而是一组原则和心智模型（p9）。

### Who this paper is for（p9）

面向软件工程师、工程经理、架构师、技术领导者；假设读者熟悉现代软件工程实践，但不要求 AI/ML 细节背景（p9）。

## The shift from syntax to intent（p10）

- 需要用共同语言先把 `AI agent` 和 `vibe coding` 拆清楚——两个词都被用得太宽，已经失去区分力（p10）。
- 真正的转折不是「用不用 AI」，而是 **AI 输出周围有多少结构、验证与人类判断**（p12）。

## AI Agents: A Quick Refresher（p10）

> [!abstract] Agent 的定义
> agent 是**感知目标 → 规划步骤 → 通过工具行动 → 观察结果 → 迭代直到达成目标或命中停止条件**的软件系统。chatbot 产出响应后等待下一个 prompt；agent 自己跑循环，你给顶层目标，它自己决定下一步（p10）。

- **五部件（p11，引 2025-11 Google《Introduction to Agents》白皮书）**：
  1. `model`：推理引擎，读当前上下文，产出下一个想法/工具调用/消息；
  2. `tools`：把模型接到世界——可调用的 API、可执行的代码、可查询的数据库、可委派的其它 agent；
  3. `memory`：状态——回忆过往交互、检索项目规则、跨会话保留上下文，不从空白开始；
  4. `orchestration`：跑循环的代码——为每次模型调用组装上下文、派发工具调用、捕获结果、决定是否继续；
  5. `deployment`：把原型变成服务——托管、身份、可观测、生产基础设施。
- 循环口诀：**get the mission → scan the scene → think it through → take action → observe and iterate**（p11）；全文其余部分都是这个循环的变体。

> [!warning] 原文笔误（p11）
> 正文写 "Every agent ... is built from **five** parts"，列出 5 个部件后紧接着写 "These **four** parts work together in a continuous loop"。数量前后不一致；按实际列举应为 5 个部件，此处如实标注，不替作者改写。

> [!info] 建议复习原书图表：第 10 页 - 图 2 The Agent Loop
> 核心结论：agent 与 chatbot 的分界是「是否自己拥有循环」——循环是 agent 的心脏。

## What is vibe coding?（p11）

- **词源（p11-12）**：Andrej Karpathy 2025 年 2 月的描述——"fully give in to the vibes, embrace exponentials, and forget that the code even exists"：用自然语言描述想要的东西、接受 AI 输出、出错就把报错复制回 prompt 让 AI 修。
- **为什么 viral**：许多开发者早已这样工作，只是没有名字；但随即被泛化到「任何 AI 辅助开发」，词义被稀释（p12）。
- **纠偏（p12）**：到 2026 年初，Karpathy 本人承认原始框定过窄，提出 `agentic engineering` 描述光谱上更自律的一端（脚注 3/4）。

### The spectrum: vibe coding to agentic engineering（p12）

> [!info] 建议复习原书图表：第 13 页 - 表 1 The Spectrum from Vibe Coding to Agentic Engineering
> 核心结论：区分两端的**不是用不用 AI，而是输出周围的验证机制**。下表按原文六维照抄。

| 维度 | Vibe Coding | Structured AI-Assisted Coding | Agentic Engineering |
|---|---|---|---|
| 意图规格 | 随意自然语言提示 | 带例子与约束的详细提示 | 正式规格、架构文档、记忆文件 |
| 验证 | "看起来能跑？" | 手动测试、抽查 | 自动测试套件、CI/CD 门禁、LM judges |
| 代码库理解 | 极少；开发者可能不读生成代码 | 只审查关键路径 | 全面审查架构；AI 处理实现细节 |
| 错误处理 | 复制报错回 AI | 开发者诊断根因，AI 实现修复 | agent 在界定范围内自诊断；人类处理架构问题 |
| 适用场景 | 原型、脚本、个人项目、hackathon | 既有代码库中的功能 | 生产系统、团队规模开发 |
| 风险画像 | 高；一次性代码可接受 | 中等；关键检查点有人类判断 | 低；每阶段系统性验证 |

- **最大分水岭是验证机制（p14-15）**：
  - `tests` 验证**确定性**部分：给定输入 → 产生输出；
  - `evals` 验证**非确定性**部分：agent 是否走了正确的轨迹、选对工具、最终答复达标；由标注数据集、评分 rubric、LM judge 检查。
  - 原文断言：**没有这两者，无论提示词多精巧，实践都仍是 vibe coding**（p15）。

> [!tip] Applied Tip（原文 p14）
> 光谱上的正确位置取决于**赌注大小**：周末原型可以纯 vibe coding；处理金融交易的生产 API 必须用 agentic engineering。多数真实工作落在中间，技能体现在「为每个任务划那条线」。

> [!warning] 原文笔误（p13）
> 表 1 "Appropriate scope" 一列 "team-scale **evelopment**" 缺首字母 d，应为 development。另 p19 段落结尾有多余引号 `delivered."`。均为语料原样，照录标注。

## Context engineering: the real skill（p15）

> [!note] 核心洞察
> AI 生成代码的质量，**更少取决于提示词有多聪明，更多取决于提供的上下文有多好**（p15）。上下文工程 = 给 agent 提供关于代码库、架构、约定、意图的丰富、结构化信息。

- **六类上下文（p15）**：
  1. `Instructions`：agent 的核心角色、目标、运行边界；
  2. `Knowledge`：检索到的文档、架构图、领域数据；
  3. `Memory`：短期会话日志（刚发生了什么）+ 长期持久状态（项目是什么）；
  4. `Examples`：few-shot 行为示范、代码库参考模式；
  5. `Tools`：可调用的 API、脚本、外部服务的**精确定义**；
  6. `Guardrails`：硬约束、格式规则、安全校验。
- **静态 vs 动态上下文（p16）**：
  - 静态：`system instructions`、规则文件（`AGENTS.md` / `CLAUDE.md` / `GEMINI.md`）、全局记忆、persona；**每次交互都付费**，与设计者是否相关无关；
  - 动态：任务匹配触发的 skill、执行中检索的工具结果、RAG 拉取的文档、窗口化会话历史；**只在需要时付 token 成本**。
  - 工程权衡：静态过多 → 浪费 token、稀释信号；过少 → agent 忘掉关键规则。原文主张把这条边界当作**一等架构决策**，像其它配置一样 review 与 version（p16）。
- **Agent Skills 是管理动态上下文最强的模式（p17-18）**：结构化、可移植的过程性知识包，agent 只在任务需要时加载；核心机制是 **progressive disclosure**——启动时只看轻量元数据，任务匹配时加载完整指令，明确需要时才拉取深度参考材料。这样 agent 可以携带几十种专业能力，却只为正在用的那种付 token。
- **Skills 解决的四个老问题（p18）**：① 提示词过载导致的 context rot；② LLM 缺少过程性记忆；③ 多 agent 架构的运维开销；④ 跨工具/跨厂商的可移植性需求。
- **从「提示工程」到「上下文工程」的深层含义（p18-19）**：问题不是「怎么骗 AI 写出好代码」，而是「一个优秀新同事需要知道什么才能有效贡献，我如何把这些知识编码成 AI 可用的形式」。

> [!info] 建议复习原书图表：第 17 页 - 图 4 Context Engineering — Static vs. Dynamic
> 核心结论：上下文工程 = 决定「哪些常驻、哪些按需」；这个决定直接决定 token 成本与信号密度。

> [!note] 系列的延伸阅读（原文 p18）
> 同一系列的 Day-3 论文《Context Engineering: Sessions, Skills & Memory》覆盖会话设计、skill 编写与评估、跨交互持久记忆、生产系统 token 经济学；Day-5 论文覆盖 spec-driven 开发、结构化代码审查、护栏、沙箱、zero-trust 开发。

## The new software development life cycle（p19）

### The traditional SDLC under pressure（p19）

- 过去二十年企业已从瀑布转到迭代模型（Agile sprints、CI、DevOps、快速发布），缩短了反馈环（p19）。
- AI **压缩得不均匀**：曾经数周的实现现在几小时，但需求、架构、验证仍顽固地保持人速。结果不是「旧 SDLC 加快版」，而是**新工作流**——阶段边界模糊、迭代从周到分钟、开发者从主要实现者变为系统设计者与质量仲裁者（p19）。

> [!info] 建议复习原书图表：第 20 页 - 图 5 Traditional SDLC vs. AI-Driven SDLC
> 核心结论：各阶段压缩幅度不同 —— 实现塌陷、其它阶段不变，因此瓶颈必然转移。

> [!warning] 时效性声明（原文 p20）
> 作者明确写道：本节的阶段图反映的是 **2026 年中**状态，变化非常快；已有团队在试验「直接从 spec 到 review」，由 agent 在后台完成实现、测试、部署。12 个月后边界可能完全不同；不变的是人类判断、品味与验证 AI 输出的能力。

### How AI transforms each phase（p21）

#### Requirements and planning（p21）

- 需求阶段是「意图 vs 实现」历史上鸿沟最宽的地方；把业务需要翻译成技术规格长期是手工、易错的过程（p21）。
- AI 可直接参与需求精炼：从 product brief 生成 user story、发现人类遗漏的边界情况、从自然语言描述产出 API schema、从规格文档生成交互原型（p21）。
- **需求不再是交接文档，而是人与 AI 的对话**——同时产出规格与初始实现，把「需求→原型」反馈环压到接近零（p21）。

#### Design and architecture（p21）

- 架构是最顽固地以人为中心的阶段，而且**有充分理由**：架构决策本质是权衡（一致性 vs 可用性、复杂度 vs 灵活性、build vs buy），依赖业务语境、组织约束、长期战略，AI 无法完全把握（p21）。
- AI 擅长的是**执行已做出的架构决策**：给定清晰架构文档，可 scaffold 整个应用、跨模块生成一致模式、确保新代码符合既有约定。开发者角色从写样板代码转为**做出并记录那些样板所实现的结构决策**（p22）。

#### Implementation（p22）

- 现代 coding agent 能从自然语言生成完整功能、实现复杂算法、产出协同工作的多文件改动（p22）。
- **收益数据（原文脚注 7）**：行业调研称 25–39% 生产力提升，某些任务更高；脚注 9 又引 Deloitte 预测全流程 30–35% 提升（p22 / p49-50）。
- **反证（原文脚注 8 / 10）**：METR 研究发现**资深开发者**使用 AI 助手在**某些任务上反而慢 19%**，主要花在验证、调试、纠正 AI 输出上（p22）。原文明确说"picture is more nuanced than headline numbers suggest"——AI 不是消除实现工作，而是把它从「写」变成「审查、引导、验证」。

> [!note] 两组数据的读法
> 25–39% 与 -19% 并不必然矛盾：前者多为受控任务/自报调研，后者是资深开发者在熟悉仓库上的实测。**结论是「取决于任务与验证成本」**，而不是简单站队。

#### Testing and quality assurance（p22）

- 测试 AI 生成代码既要评**产物**，也要评**过程**：
  - `output evaluation`：最终产物是否编译、测试是否通过；
  - `trajectory evaluation`：完整工具调用序列与中间推理。
- 原文的关键判断：**一个流畅但跳过了验证步骤的输出，比有可见错误的输出更危险**（p22）。
- agent 也能生成测试（边界用例、property-based tests），更重要的是**测试与 eval 成为向 agent 传达意图的主要机制**——好的 eval suite 告诉 AI "correct" 的定义并提供自动验证（p23）。
- **持续质量飞轮（p23）**：对 benchmark suite 评估 → 聚类根因诊断失败 → 优化造成失败的提示词或工具 → 用回归套件验证修复 → 监控生产流量发现新失效模式。每一圈都在复利。

#### Code review and deployment（p23）

- AI 作为**首轮审查者**：在人工看到代码前识别潜在 bug、风格违规、安全漏洞、性能问题；但不能替代人工——依赖上下文的设计、可维护性、战略一致性判断仍需人类（p23）。
- 部署管线也在变成 AI-aware：agent 监控部署健康度、自动回滚有问题的发布、基于改动性质与范围预测部署风险；部署平台与 AI 可观测性集成，形成「生产行为 ↔ 开发决策」反馈环（p23）。

#### Maintenance and evolution（p24）

- 被**低估**的转变在维护：过去新人无法穿透的遗留代码库，现在可以借 AI 导航、理解、修改（p24）。
- 技术债含义：过去「太危险不能碰」（只有原作者懂）的代码现在可安全重构、现代化、扩展；agent 可系统性迁移框架、更新废弃 API、现代化测试套件——这些过去因为枯燥且高风险而**根本不会发生**（p24）。

### The factory model: building the system that builds software（p24）

> [!abstract] 工厂模型
> 开发者的主要产出**不是代码，而是生产代码的那个系统**（p24）。这句话是全文的枢纽：后面所有 Harness、上下文工程、经济学讨论都从这里展开。

- 系统的五个组成部分（p24，脚注 8 引 Osmani 博客）：
  1. 定义要构建什么的**规格与上下文**；
  2. 把规格转成实现的 **agent**；
  3. 验证正确性的**测试与质量门禁**；
  4. 把失败回送给 agent 纠正的**反馈环**；
  5. 约束 agent 到安全、可预测行为的**护栏**。
- 类比（p25）：工厂经理不亲手组装每个零件，而是设计装配线并保证质量控制。现代开发者设计开发系统并保证其产出达标。成功来自**给 agent 成功标准而非逐步指令**，然后让它迭代。

> [!info] 建议复习原书图表：第 25 页 - 图 6 The Factory Model
> 核心结论：开发者设计系统 → agent 生产代码 → 测试验证输出；角色从「工人」上移到「工厂经理」。

> [!tip] 关键追问（原文 p25）
> 工厂里的中央机器是什么？即在装配线内部真正干活的 agent 长什么样？——引出下一节 Harness Engineering。

## Harness Engineering: What surrounds the model（p26）

> [!note] 反直觉断言
> 「新模型出来 agent 就变聪明、旧模型就变差」这种直觉**是错的**，会导致错误的投资方向。模型只是运行中的 agent 的**一个输入**，其余一切——提示词、工具、上下文策略、hooks、沙箱、子 agent、可观测——都是 `harness`：包裹模型、让它真正完成工作的脚手架（p26）。

- **原始模型 ≠ agent**（p27）：模型一旦被 harness 赋予状态、工具执行、反馈环、可强制约束，才成为 agent。
- 原文点名的体验差异来源：**Claude Code、Cursor、Codex、Antigravity、Aider、Cline** 的行为主要由 harness 做什么决定，而不只是底层是哪个模型（p27）。

> [!info] 建议复习原书图表：第 27 页 - 图 7 Harness Anatomy | Agent = Model + Harness
> 核心结论：公式 `Agent = Model + Harness`。p26 末尾写 "A useful equation:" 但**语料中公式本身缺失**（只在图注中出现），此处如实标注，未补造公式。

> [!warning] 原文缺失（p26-27）
> "A useful equation:" 之后正文未给出公式，下一页直接是 "A raw model is not an agent..."。公式只在图 7 的图注里以 `Agent = Model + Harness` 形式出现。按原文标注，不臆造其它表达式。

### What's in the harness（p28）

- `Instructions and Rule Files`：定义 agent 是谁、关心什么、被禁止做什么——`AGENTS.md`、`CLAUDE.md`、`GEMINI.md`、skill 文件、子 agent prompts（p28）。
- `Tools`：可调用的函数、MCP servers、API，**加上告诉模型何时/如何调用它们的文字说明**（p28）。
- `Sandboxes and execution environments`：代码实际在哪运行、能访问什么、不能触达什么（p28）。
- `Orchestration logic`：子 agent 派生、模型路由、专家间 handoff、触发规则（p28）。
- `Guardrails or Hooks`：在特定生命周期点运行的**确定性代码**——工具调用前、文件编辑后、commit 前。原文强调：**hooks 是放「agent 不应忘记却经常忘记」的事的地方**（p28）。
- `Observability`：日志、轨迹、evals、成本与延迟计量；没有可观测就无法判断 agent 是在变好还是在悄悄漂移（p28）。
- 原文自问自答：表面积确实很大，而且**这是团队的表面积，不是模型供应商的**（p28）。

### Harness in SDLC（p29）

> [!note] 核心原则
> 模型决定「如何完成任务」，harness 提供执行所需的工具、沙箱、编排。因此**每个有 agent 运行的阶段都必须有 harness**（p29）。

#### 1. Requirements, Planning, & Architecture (Configuring the Harness)（p29）

- 这是**配置与校准** harness 的地方：在 AI 写任何生产代码之前，开发者必须先搭好 agent 环境（p29）。
- 动作：提供指令与规则文件（如创建 `AGENTS.md`、定义架构约束）供 harness 加载；定义 agent 可用的工具（特定 API、数据库 schema）；设定 agent 不能打破的根本规则（p29）。

#### 2. Implementation (Running the Harness)（p29）

- 活跃编码期，harness 是让模型保持聚焦、安全、高产的**边界**（p29）。
- 使用的组件：沙箱、执行环境、工具。模型生成代码后在 harness 的隔离沙箱中执行；需要读文件或搜索网页时使用 harness 提供的工具（p30）。

#### 3. Testing & QA (The Feedback Loop)（p30）

- 测试**高度依赖 harness** 来实现自主纠错（p30）。
- 使用组件：编排逻辑 + 护栏。agent 写函数时，harness 提供执行环境（如沙箱终端）跑自动测试；测试失败时编排逻辑捕获错误输出、**回送模型让它重试**。harness 创造了自动的 `think → act → observe` 循环（p30）。

#### 4. Code Review, Deployment, & Maintenance (Observing the Harness)（p30）

- 代码写完后 harness 仍要保证 agent 在真实/近真实环境中安全运行（p30）。
- 使用组件：hooks + 可观测。harness 运行确定性 hooks（如 agent 试图 push 硬编码密码时**阻断 commit**）；可观测层追踪 token 成本、延迟、agent 漂移，让工程师能审计「agent 为何做出某个部署决策」（p30）。

> [!warning] 引文残缺（p30）
> 该段结尾引号未闭合：`...creates this automated 'think -> act -> observe' loop."`。原文如此，照录。

> [!note] 区分 vibe coding 与 agentic engineering 的真正标准（p31）
> **不是工具**——同一个 agent 既能被 vibe code 也能用于 agentic engineering。区别在于**你多刻意地配置与运用 harness**：vibe coding 依赖最少或隐含的脚手架、只为快速实现；agentic engineering 依赖清晰、广泛的 harness 抽象，从第一份计划文档一路引导到生产监控。

> [!tip] 量化证据（原文 p31）
> - **Terminal Bench 2.0**：某团队**只改 harness、不换模型**，把 coding agent 从 Top 30 之外提升到 **Top 5**。
> - **LangChain 研究**：固定模型，只调整 system prompt、工具、middleware，同一基准得分提高 **13.7 分**。
> - 日常含义：agent 出错时第一反应总是怪模型，但多数失败实际是**缺工具、规则含糊、没有护栏、上下文窗口塞满噪声**——大多数 agent 失败本质上是**配置失败**。

## The developer's evolving role: conductors and orchestrators（p31）

> [!abstract] 两种模式
> 随着 AI 承担更多实现，开发者在两种模式间**流动切换**：`conductor`（指挥家，实时手把手）与 `orchestrator`（编排者，异步多 agent 委派）。这不是能力高低，而是任务适配（p31-32）。

> [!info] 建议复习原书图表：第 32 页 - 图 8 Conductor vs. Orchestrator
> 核心结论：两种工作模式不是替代关系，而是同一天的不同工具选择；区分维度是「是否逐行看着代码产生」。

### The conductor: hands-on, real-time direction（p32）

- 定义：开发者与 AI pair-programmer **实时共事**——在 IDE 里看着代码出现，用提示与修正引导 AI，对写出的每一行保持细粒度控制。AI 是强大乐器，开发者主动指挥每个动作（p32）。
- 典型场景：复杂逻辑、棘手调试、不熟悉的代码库（开发者需要理解每个改动）（p33）。
- 代表工具（p33）：GitHub Copilot、Google Gemini Code Assist、Cursor、Windsurf——通过 inline completion、chat 面板、edit-in-place 支持该模式。
- **风险（p33）**：对传统背景开发者很自然，保留理解与控制感；但**可能成为瓶颈**——如果一个人指挥每次击键，AI 带来的吞吐提升有限。

### The orchestrator: async, multi-agent delegation（p33）

- 定义：开发者在更高抽象层操作——定义目标、分配给 agent、审查结果，**不逐行看代码产生**。agent 可在后台并行工作于代码库不同部分；开发者周期性 check in、审输出、给修正方向（p33）。
- 典型场景：定义良好的任务——bug 修复、遵循既有模式的功能实现、代码库迁移、测试生成（p33）。
- 代表工具（p33）：Google Jules、GitHub Copilot agent mode、Cursor background agents、Claude Code——通过异步任务执行，通常在沙箱环境中拥有对仓库、构建工具、测试套件的完整访问。
- **所需技能栈的迁移（p33-34）**：从语法与语言惯用法深度专长，转为
  1. `Specification`：把任务定义得足够精确，agent 可无歧义执行；
  2. `Decomposition`：把大任务拆成适合 agent 执行的粒度；
  3. `Evaluation`：快速判断 agent 输出是否达标；
  4. `System design`：设计让 agent 保持高产的约束、测试、反馈环。

### The 80% problem（p34）

> [!note] 全文最重要的未解难题
> `80% problem`：AI agent 能快速生成一个功能约 **80%** 的代码，但剩下 **20%**——边界情况、错误处理、集成点、微妙的正确性要求——需要当前模型缺乏的深度上下文知识（p34）。

- **错误性质的演化（p34）**：从简单语法错误变成更阴险的**概念性失败**：
  - 对业务逻辑的错误假设；
  - 需求模糊时不主动澄清；
  - 遗漏边界情况；
  - 制造长期维护负担的架构决策。
  - 这些错误更难发现，**因为代码「看起来对」，甚至可能通过基础测试**。
- **有效应对姿态（p34）**：用 AI 做它擅长的（明确定义的任务快速实现），把自己的注意力留给 AI 不擅长的（模糊需求、架构权衡、正确性验证）。原文强调：**不是靠接受 AI 的一切来变快，而是靠把专长集中在最重要的地方来变快**。

> [!info] 建议复习原书图表：第 34 页附近的 Applied Tip / 80% Problem 论述
> 核心结论：80% 不是「再提示一次就能补上」的问题，而是上下文知识缺口；补法是把 human attention 重新分配到规范与验证。

> [!warning] 引用编号错位（p34-38）
> 正文把 80% 问题标为脚注 14，但 Endnotes 第 14 条是 Lawfare 的 AI 生成代码安全风险文章，而 "The 80% Problem in Agentic Coding" 实际是第 **16** 条；同理 p37 "Agents CLI ...¹⁴" 指向的应是 ADK / Agents CLI 相关条目（第 17–18 条附近）。原文脚注编号与文内标注存在系统性错位，此处按原文照录并标注，**不替作者重排**。

## Coding agents in practice（p35）

> [!abstract] 务实转向
> 从这一节起论文从「心智模型」转向「今天怎么用」。作者观察：构建一个 agent 的大部分工作现在**从终端完成、用自然语言**，一年前这意味着框架、SDK、云控制台（p35）。

### Where coding agents fit in the developer's day（p35）

> [!info] 建议复习原书图表：第 35–36 页 - coding agents 出现的三个位置
> 核心结论：三个位置不是「自治阶梯」，而是**任务适配**；大多数开发者同一天三个都用。

| 位置 | 形态 | 典型例子 | 适合的任务 |
|---|---|---|---|
| **In the editor**（p35） | inline completion、chat 面板、整库感知 IDE | GitHub Copilot、Cursor、Windsurf、JetBrains AI Assistant | 写码中途要建议、快速编辑、解释，不离开心流 |
| **In the terminal**（p36） | 命令行给定目标，跨代码库工作，完整文件系统访问、多文件编辑、跑工具与测试并迭代 | Antigravity CLI、Claude Code、Codex CLI、Open Code、Cline | 多文件工作、探索陌生代码库、需要运行代码并对观察结果反应 |
| **In the background**（p36） | 云端沙箱自主运行数小时，产出 PR | Google Jules、Copilot agent mode、Cursor background agents、AlphaEvolve | 能用一段话描述清楚、可以走开的任务：已知 bug、生成测试套件、框架迁移 |

- 原文强调：**正确的起点取决于任务，不取决于哪个类别在自治阶梯上站位更高**（p36）。

### Vibe Coding Production-ready Agents（p36）

> [!note] 从「用 agent 写代码」到「写的东西本身就是 agent」
> 客服退款 bot、交叉引用来源并产报告的 research assistant、监控合规并标记异常的内部工具——这些不是终端里 coding agent 能一次解决的任务，而是**需要自己的工具、记忆、评测、部署基础设施的产品**（p37）。

- 同一套终端工作流现在延伸到**生产 agent**：构建、评测、部署一个真正规模的 agent（持久记忆、治理、可观测）已经从「框架 + 云控制台任务」变成「在同一个终端里、跟同一个 coding agent 说话」（p37）。
- 何时需要这套基底（p37）：跨会话持久记忆、工具与数据的**作用域权限**、发布前捕获回归的 eval 覆盖、能追踪 agent 实际做了什么的可观测。一次性脚本或个人自动化用普通 coding agent 足够——**agent 是终点**；服务真实用户的大规模 agent 中——**agent 是产品，需要下方的基底**。
- **Google Agents CLI 示例（p37-38）**：一次性安装后，coding agent 获得覆盖 ADK 全生命周期的 **7 个 skills**——scaffold 项目、写 agent 代码、评测、部署到 Agent Runtime、接可观测；开发者不必学新 SDK，只需描述需求。等价的裸命令：`agents-cli create` / `agents-cli playground` / `agents-cli eval` / `agents-cli deploy`。

```
# One-time setup
uvx google-agents-cli setup

# Then in your coding agent:
> Build a support agent that answers questions from our docs.
> evaluate it on the FAQ dataset
> Deploy it to Agent Engine
```

> [!info] 建议复习原书图表：第 38 页 - Snippet 1: Agents CLI Setup and Build
> 核心结论：一条自然语言指令背后，coding agent 依次完成模板 scaffold → ADK 代码 → evalset 生成 → 运行评测 → 部署 Agent Runtime → 回报结果。原型与生产 agent 的运行栈首次合一。

- **多 agent 扩展（p38-39）**：ADK 提供 graph-based workflows、multi-agent workflows，以及共享会话状态、LLM 驱动委派、显式调用等交互机制。协调方式：简单场景用**共享 session state**，工具访问用 **MCP**，跨 agent 委派用 **A2A**。
- **规模化实证（p39）**：Anthropic 工程团队 2026 年初的实验——运行在这类架构上的 agent 团队**两周内用 Rust 写出了一个可工作的 C 编译器**，人类只设定方向与审查输出、不写实现。瓶颈从写代码移到「说明它该做什么」和「验证它做了什么」。

> [!warning] 段落引文错位（p38-39）
> "Snippet 1" 代码块在语料中出现在 p38 正文之后、p37 末尾指令之前（PDF 文本抽取顺序导致），此处按语义归位。另 "without a rewrite" 后的多 agent 段落引文未闭合。均为原文/抽取问题，照录标注。

## The Economics of AI Development（p39）

> [!abstract] 经济视角
> 讨论 AI 对 SDLC 的影响时，话题常止于 developer velocity（写得多快）；但对工程领导者，更关键的指标是 **TCO（总拥有成本）**——即工作在 **CapEx**（前期投入）与 **OpEx**（运行、修复、维护的持续成本）之间如何转移。在 AI 时代，**OpEx 很大程度由 token 经济决定**（p39）。

> [!info] 建议复习原书图表：第 40 页 - 图 9 The Economics of AI Development
> 核心结论：两种工作流的差异不在速度，而在成本结构——vibe coding 把成本推到后期与持续项，agentic engineering 把成本前置并摊薄边际成本。

### The Hidden Debt of Vibe Coding (Low CapEx, High OpEx)（p40）

表面看 vibe coding 极其划算：门槛基本为零（月度订阅 + 几句随意提示），CapEx 可忽略，因为完全依赖模型的基线能力、不在系统设计上投入时间（p40）。**隐藏的复利式 OpEx 负担**：

- **Token Burn Rate（p40）**：每次与 LLM 交互都按 input/output token 计费。vibe coding 中开发者常把大量无结构文件塞进上下文窗口，反复让模型修自己未经验证的错误，形成**低首次成功率的昂贵 prompting loop**。
- **Maintenance Tax（p41）**：ad-hoc 提示写出的代码常缺结构一致性。六个月后出 bug 时，人类工程师要花数天**逆向工程**无结构的 AI 生成 "spaghetti" 代码。
- **Security Remediation（p41）**：没有自动 eval harness，快速生成代码等于快速生成漏洞；生产环境修安全缺陷的成本比设计阶段发现高**指数级**。

### The Investment of Agentic Engineering (High CapEx, Low OpEx)（p41）

- agentic engineering **翻转**这个经济模型：在生成第一行生产代码之前，就需要刻意的前期工程投入（p41）。
- CapEx 包括：设计 API schema、构建确定性测试套件，最重要的是**结构化 agent 的上下文**（p41）。
- 回报：前期成本更高，但交付与维护一个功能的**边际成本大幅下降**——AI 在严格治理的「工厂」内运行，输出结构健全、预先测过、符合公司标准（p41）。

### Context Engineering as a Financial Lever（p41）

- 在 token 经济中，上下文工程不只是技术技能，而是**财务策略**：LLM 为你发送的每个信息片段收费，把整个 10 万 token 的仓库塞进每次提示在规模上是财务上不可行的（p41）。
- 有效上下文工程让模型收到**密集、高信号的载荷**（精确的 `AGENTS.md`、架构护栏），而非 sprawling、noisy 的一大坨；前期给对上下文，agent 首次成功率大幅提高，避开 vibe coding 特有的昂贵试错环（p42）。

### Scaling Efficiency via Dynamic Context and Skills（p42）

- 要真正优化 OpEx，高级 agentic engineering 依赖**动态上下文**：skills 或 tool calling（如 MCP servers）；细节见同系列 Day-3 论文（p42）。

### Intelligent Model Routing（p42）

- vibe coding 工作流中，开发者倾向于**每个交互都用同一个巨型前沿模型**——只为了改个 typo 或生成基础单测也付 premium token 价格（p42）。
- 设计良好的工厂模型避免这种浪费：
  - 复杂任务（需求、架构、初始实现）→ 大型高级模型；
  - 确定性、低复杂度任务（测试生成、代码审查、CI/CD 监控）→ 更小、更快、显著更便宜的模型。
- 结果：通过编排多模型生态，在保持输出质量峰值的同时系统性压低运营 token 成本（p42）。

## Where to start（p43）

> [!note] 总原则（原文 p43）
> 从语法到意图的转变不是未来状态，而是今天的工作。无论个人 builder 还是思考团队/组织采用的领导者，同一条底层原则成立：**AI 放大它所落地的工程文化**。

### For individual developers（p43）

1. **建立 `AGENTS.md`（或等价物）**（p43）：选与所用 coding agent 匹配的约定；从十行开始——技术栈、约定、硬规则、工作流；**agent 每次做了不该再做的事，就加一条规则**。
2. **安装一套 skills**（如 Agents CLI）（p43）：用来构建、评测、部署、优化 agent。
3. **选一个重复工作流做第一个 agent**（p43）：research 工作流、代码审查流程、周期性报告、定期产出的内容。先用 coding agent 做原型，证明有价值后通过 Agents CLI 升级为生产 agent。原文断言：**端到端做一个 agent 学到的东西超过读一百篇相关材料**。
4. **先写测试与 eval，再生成代码**（p43）：二者合起来是「与 AI 的合同」。好的 test + eval 套件比任何自然语言提示都更精确地传达意图，把 AI 辅助开发从 vibe coding 变成 agentic engineering。
5. **逐行审查将要发布的 agent 输出**（p43）：对看起来「很聪明」的东西保持怀疑；检查 import 是否为真实包；验证错误处理覆盖现实失败模式。团队不理解的代码会变成付不起的调试成本。
6. **保持自己的开发者技能**（p44）：AI 处理例行工作，让人聚焦难题——这只在基础技能（调试、系统设计、性能与正确性直觉）保持锋利时才成立。把 AI 当作**在更大尺度上运用专长的手段，而非专长的替代品**。

### For engineering leaders（p44）

1. **把上下文工程变成团队的一等工程实践**（p44）：把 `AGENTS.md`、system prompts、eval suites、skill libraries **当代码对待**——在 PR 中 review、与项目一起版本化、有具名工程师负责。否则 harness 会漂移，agent 行为在团队内不可复现。
2. **门槛设在 eval，不设在 demo**（p44）：能跑的 demo 证明 agent 成功过一次；通过的 eval suite 证明它可靠地成功。但 **eval 没有清晰 rubric 就什么也测不到**——明确打分对象：任务成功、工具使用质量、轨迹合规、幻觉、响应质量。把带显式 rubric 的 eval 覆盖作为 agent 进入共享工作流的前提，就像测试覆盖率门禁服务部署一样。
3. **重塑面向 AI 生成代码的代码审查**（p44）：生成代码需要**同等或更严格**的审查，特别关注幻觉依赖、不充分的错误处理、一眼看去正确但微妙的正确性缺口。培训审查者了解生成代码的失败模式，相应调整审查清单。
4. **在团队规范中区分原型工作与生产工作**（p45）：探索用 vibe coding 是正确的速度，生产用 agentic engineering 是正确的纪律。把边界明确化——哪些项目、哪些分支、哪些环境用哪种模式。边界模糊的团队会产出「意外上线」的原型。
5. **把 harness 组件当团队共享资产投资**（p45）：可复用 system prompts、skill libraries、MCP server 连接、evaluation harnesses 跨项目复利。把它们当基础设施：有文档、有维护、有刻意改进。从 AI 辅助开发中复利最多的团队，是那些**建一次 harness、反复精修**的团队。

### For organizations（p45）

1. **把 AI 辅助开发当工程投资，不是生产力功能**（p45）：收益最大的团队把 AI 工具与 eval 覆盖、可观测、清晰架构标准配套。没有脚手架就铺 coding agent，产出的是「没有质量的速度」，其累积技术债快于任何团队的偿还速度。
2. **规模化之前先投资生产基底**（p45）：笔记本上的 vibe-coded 原型不是生产系统。让它毕业的是周围的运维纪律——CI 中的 trajectory eval 与 final-response eval、每次 agent 运行的 trace、每个 agent 的作用域权限、针对生成代码失败模式 tuned 的安全审查。**在第一个生产 agent 发布之前**建好基底，而不是之后。
3. **工具与 agent 间通信采用开放标准**（p45）：**MCP** 用于工具访问、**A2A** 用于跨 agent 委派，二者正在收敛为多智能体系统的连接组织。现在选择它们可以保留混用厂商与框架的选项，避免日后重新平台化。
4. **规划人与 agent 的混合团队**（p46）：不是纯人工或纯 agent 工作流。过去一年最强的生产结果来自「人类设方向、agent 做实现、清晰交接协议治理边界」的架构。代码审查流程、on-call 轮值、团队结构都要演进，以反映 agent 现在是**参与者，不只是工具**。
5. **招聘与技能发展围绕判断力，而不只是实现**（p46）：实现更快更自动化后，瓶颈转移到规格、评测、架构判断、审查。刻意按这些技能招聘与培养。未来几年最有价值的工程师是**能指挥 agent 的人，而不是能写最多代码的人**。

## Conclusion: Intent as the new Interface（p47）

> [!abstract] 收束
> 从语法到意图不是未来预测，而是当下现实：开发者已经在花更多时间描述「要什么」而不是「怎么做」。SDLC 已被 AI 压缩、重构、重新想象。问题不是转变是否发生，而是个人、团队、组织**导航得有多有效**（p47）。

- 全文提供的心智模型集合（p47）：vibe coding → agentic engineering 的**光谱**；conductor → orchestrator 的**角色模型**；ambient / workflow / autonomous agent 的**分类法**；软件生产的**工厂模型**。工具会变，这些模型仍有解释力。
- **三条持久原则（p47-48）**：
  1. **结构会规模化，氛围不会**（Structure scales, vibes don't）。vibe coding 对探索、原型、个人项目有效；但对组织依赖的软件，agentic engineering 的纪律——规格、测试、护栏、人类对架构的监督——不是可选项。「看起来能跑」和「在所有条件下正确运行」之间的缝隙，正是生产事故、安全漏洞、维护噩梦的栖身之处。
  2. **AI 放大你的工程文化**。有强测试实践、清晰架构标准、健康审查流程的组织，从 AI 辅助开发中获得的价值远高于没有的。AI 是力量倍增器——**既倍增优点，也倍增弱点**。
  3. **人的角色在演进，不是在萎缩**。理解架构、能定义精确规格、批判性评估输出、设计有效约束与反馈环的 builder 比以往更有价值。重要的技能从实现转向判断、从写代码转向设计生产代码的系统。
- **结语（p48）**：更小的团队能处理更大的问题；个人能构建和维护过去需要整个部门的系统；软件创造门槛持续下降。蓬勃发展的团队会是那些**既把 AI 当强大工具、又维持可靠软件一贯所需工程纪律**的团队。软件工程的未来不是「人类专长 vs AI 能力」二选一，而是设计一个两者各展所长的系统。

> [!tip] 全文最值得记住的一句（p48）
> **Generation is solved. Verification, judgment, and direction are the new craft.**（生成已解决；验证、判断、方向是新手艺。）

## Endnotes（p49-51）

> [!note] 索引结构说明
> 原书 Endnotes 为 **32 条**编号参考文献（p49-51），多为行业统计、作者博客、Google agent 白皮书系列、协议官网。此处按主题抽样列出关键条目与其原文编号；**不逐条展开**，并保留原文编号错位现状（见 p34 的 warning）。

| 原文编号 | 来源 | 主题 |
|---|---|---|
| 1 | GetPanto / Index.dev | AI coding assistant 采用率与生产力统计（支撑 p7 的 85% / 51% / 41%） |
| 2 | Karpathy, "Vibe Coding"（2025-02） | vibe coding 词源 |
| 3 | Osmani, "Agentic Engineering" | agentic engineering 术语 |
| 4 | Karpathy / The New Stack | 从 vibe coding 到 agentic engineering |
| 7 | GroovyWeb / EPAM | SDLC in the AI Era（支撑 25–39% 生产力提升） |
| 8 / 10 | METR, "Uplift Update"（2026-02） | 资深开发者特定任务慢 19% |
| 9 | Deloitte | 全流程 30–35% 生产力提升预测 |
| 11 | Google, "Introduction to Agents"（2025-11） | agent 五部件、agent loop |
| 12 | Osmani, "From Conductors to Orchestrators" | 角色模型来源 |
| 13 | Google Jules 发布博客 | background agent 代表工具 |
| 16 | Lawfare | AI 生成代码安全风险（但正文把 80% 问题误标为 14） |
| 17 | Google, "Introduction to Agents" 多智能体章节 | A2A / 多 agent 模式 |
| 18 | Google ADK 文档 / Kartakis 指南 | Agents CLI 与 ADK 生命周期 |
| 19 | Google A2A Protocol | Agent2Agent 协议 |
| 24 | Google, MCP 互操作白皮书 | MCP 用于工具访问 |
| 25 | Google, "Agent Quality" / "Prototype to Production" | agent 质量与上线 |
| 28 | Osmani, *Beyond Vibe Coding*（O'Reilly） | 本系列姊妹书 |
| 29 | Shubham Saboo, awesome-llm-apps | 配套资源 |

## 相关笔记

- [[Vibe Coding]]
- [[Agentic Engineering]]
- [[上下文工程]]
- [[Harness Engineering]]
- [[Agent Skills]]
- [[AGENTS.md]]
- [[MCP]]
- [[A2A]]
- [[工厂模型]]
- [[80%问题]]
- [[轨迹评测]]
- [[Evals]]
- [[生产化]]
- [[AI编程]]
- [[SDLC]]
- [[Beyond Vibe Coding]]
- [[Claude Code 工程化实战]]

## 全书复习检查清单

- [ ] 1. 原文给「AI agent」下的定义包含哪五个环节？它与 chatbot 的关键区别是什么？（p10）
- [ ] 2. agent 的五个部件分别是什么？各自负责什么？（p11）
- [ ] 3. 原文中 "five parts" 与 "four parts" 的矛盾出现在哪里？应如何理解？（p11，warning）
- [ ] 4. vibe coding 的词源是什么？Karpathy 后来为什么提出 agentic engineering？（p11-12）
- [ ] 5. 表 1 从哪六个维度区分 vibe coding / structured AI-assisted / agentic engineering？（p13）
- [ ] 6. tests 与 evals 分别验证什么？为什么两者缺一不可？（p14-15）
- [ ] 7. 上下文工程的六类上下文是什么？（p15）
- [ ] 8. 静态上下文与动态上下文的区别、各自代价与权衡是什么？（p16）
- [ ] 9. Agent Skills 的 progressive disclosure 三层加载机制是什么？解决哪四个老问题？（p17-18）
- [ ] 10. 为什么说从「提示工程」到「上下文工程」是深层转变？（p18-19）
- [ ] 11. AI 对 SDLC 的压缩为什么是「不均匀」的？结果是什么？（p19）
- [ ] 12. 需求阶段在 AI 时代发生了什么变化？（p21）
- [ ] 13. 为什么架构仍是最顽固地以人为中心的阶段？AI 擅长什么？（p21-22）
- [ ] 14. 行业调研的 25–39% 提升与 METR 的 -19% 如何共存？（p22）
- [ ] 15. output evaluation 与 trajectory evaluation 的区别是什么？为什么后者更关键？（p22）
- [ ] 16. 持续质量飞轮包含哪五步？（p23）
- [ ] 17. 工厂模型的五个组成部分是什么？（p24）
- [ ] 18. 「Harness」的定义是什么？为什么说模型≠agent？（p26-27）
- [ ] 19. 图 7 给出的公式是什么？原文正文的公式缺失如何标注？（p26-27）
- [ ] 20. harness 的六个组成部分分别是什么？hooks 适合放什么？（p28）
- [ ] 21. Harness 在 SDLC 四个阶段中分别如何使用？（p29-30）
- [ ] 22. 区分 vibe coding 与 agentic engineering 的真正标准是什么？（p31）
- [ ] 23. Terminal Bench 2.0 与 LangChain 的量化证据分别是什么？（p31）
- [ ] 24. conductor 模式的定义、典型场景、代表工具与风险是什么？（p32-33）
- [ ] 25. orchestrator 模式需要哪四项新技能？（p33-34）
- [ ] 26. 80% 问题的本质是什么？AI 错误的四种概念性失败是什么？（p34）
- [ ] 27. coding agent 出现在开发者一天的哪三个位置？各适合什么任务？（p35-36）
- [ ] 28. 什么时候需要把 agent 当产品来构建？需要哪些基底？（p37）
- [ ] 29. Agents CLI 提供什么？等价的裸命令有哪些？（p37-38）
- [ ] 30. 简单/工具访问/跨 agent 委派三种协调机制分别是什么？（p38-39）
- [ ] 31. vibe coding 的隐藏 OpEx 有哪三类？（p40-41）
- [ ] 32. 为什么上下文工程是财务杠杆？（p41-42）
- [ ] 33. 智能模型路由如何降低 token 成本？（p42）
- [ ] 34. 个人开发者的六条起步建议是什么？（p43-44）
- [ ] 35. 工程领导者的五条建议是什么？「门槛设在 eval」怎么落地？（p44-45）
- [ ] 36. 组织层的五条建议是什么？为何要采用 MCP / A2A 开放标准？（p45-46）
- [ ] 37. 全文给出的三条持久原则是什么？（p47-48）
- [ ] 38. 原文结语中「新的手艺」指什么？（p48）
- [ ] 39. 本文与《Beyond Vibe Coding》在主题上如何互补？（相关笔记）
- [ ] 40. 原文脚注编号有哪些错位？标注原则是什么？（p34-38 warning）
