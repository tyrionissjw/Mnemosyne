---
title: "Building effective agents"
source: "Building Effective AI Agents _ Anthropic.pdf"
author: "Erik S. and Barry Zhang（Anthropic）"
tags:
  - AI
  - Agent
  - Anthropic
  - Agentic Coding
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 核心必复习
source_chars: 18587
---

# Building effective agents

> [!abstract] 全文主线
> Anthropic 与**数十个团队**合作构建 [[LLM]] [[Agent]] 后的经验总结：**最成功的实现用的是简单、可组合的模式（simple, composable patterns），而不是复杂框架**。
> 全文结构：先区分 **Workflows（预定义代码路径编排）** 与 **Agents（LLM 自主决定流程与工具）**，再给出从 **augmented LLM** 这一积木出发、逐级加复杂的 **5 种 workflow + 1 种 agent**，最后落到**三原则**与**两个附录（实践场景 / 工具提示工程）**。

> [!warning] 时效性声明（原文顶部 Note，必须记住）
> 原文顶部明确写道：**"Much of the tooling landscape described in this post has changed since December 2024. For our current approach, see how we built Claude Managed Agents and the Managed Agents documentation."**
> → 本文的**模式与原则**仍有效，但**工具生态描述已过时**，当前做法要看 **Claude Managed Agents** 与其文档。

> [!info] 原文出处
> **Engineering at Anthropic**，Published **Dec 19, 2024**，Written by **Erik S. and Barry Zhang**。语料为 1 页 PDF，无目录编号。

---

## 正文

### 1 引言：核心观察

| 观察 | 结论 |
|---|---|
| 过去一年与**数十个（dozens）团队**、跨行业构建 LLM agent | 最成功的实现**没有**用复杂框架或专门库 |
| 他们用什么的？ | **simple, composable patterns**（简单、可组合的模式） |
| 常见失败 | 用复杂框架、堆抽象层 |

---

### 2 What are agents?

#### 2.1 两种常见定义

| 定义方 | 怎么定义 "Agent" |
|---|---|
| 一部分客户 | **完全自主的系统**：长时间独立运行，用各种工具完成复杂任务 |
| 另一部分客户 | **更 prescriptive 的实现**：遵循预定义 workflow |
| **Anthropic 的做法** | 把所有这些变体统一归为 **agentic systems**，但**在架构上严格区分 workflows 与 agents** |

#### 2.2 Workflows vs Agents（最重要的一张对比表）

| | Workflows | Agents |
|---|---|---|
| 编排方式 | LLM 与工具通过**预定义代码路径（predefined code paths）**编排 | LLM **动态地主导自己的流程与工具使用** |
| 控制权 | 在代码手里 | 在模型手里（**maintaining control over how they accomplish tasks**） |
| 适用 | 定义良好的任务 → **predictability + consistency** | 需要 **flexibility + model-driven decision-making at scale** |
| 预测子任务 | 可预测 | 不可预测 |

> [!note] 核心考点
> Anthropic 的分类学：**agentic systems = workflows ∪ agents**。区分标准只有一条：**"流程是代码写死的，还是 LLM 自己决定的？"**

---

### 3 When (and when not) to use agents

> [!tip] 决策顺序（原文强烈建议）
> **找尽可能最简单的方案，只在需要时才增加复杂度**——"这可能意味着**根本不构建 agentic system**"。

| 层级 | 方案 | 何时用 |
|---|---|---|
| 0 | 优化**单次 LLM 调用**（加 retrieval + in-context examples） | **对多数应用，这通常就够了** |
| 1 | **Workflows** | 任务定义明确，要**可预测性 + 一致性** |
| 2 | **Agents** | 需要**灵活性 + 规模化下的模型驱动决策** |

> [!warning] 反直觉结论（必考）
> 原文："Agentic systems often trade **latency and cost** for better task performance."
> → 上 agent 是**拿延迟和成本换任务表现**，必须判断这笔交易是否划算。原文立场偏保守：**only increasing complexity when needed**。

---

### 4 When and how to use frameworks

框架举例（原文点名 4 个）：

| 框架 | 说明 |
|---|---|
| **Claude Agent SDK** | Anthropic 自家 |
| **Strands Agents SDK by AWS** | AWS |
| **Rivet** | drag and drop GUI LLM workflow builder |
| **Vellum** | 另一个用于构建与测试复杂 workflow 的 GUI 工具 |

框架**简化了哪些低层任务**：calling LLMs、defining and parsing tools、chaining calls together。

> [!warning] 框架的两个副作用（必考）
> 1. 增加**额外抽象层**，会**遮蔽底层的 prompts 与 responses**，使调试变难（harder to debug）。
> 2. **诱使**你在"更简单的配置就够用"时仍去增加复杂度。

**Anthropic 的建议（两条）：**

1. **先用 LLM APIs 直接写**：许多模式**几行代码**就能实现。
2. 如果确实用框架，**确保你理解底层代码**——**"对引擎盖下面是什么的错误假设，是客户出错的常见来源（a common source of customer error）"**。

> [!info] 补充
> 原文提到 **cookbook** 有示例实现（sample implementations），但语料未给出具体链接。

---

### 5 Building blocks, workflows, and agents

> [!tip] 本章定位
> 从**基础积木 augmented LLM** 起步，逐级加复杂：**简单组合式 workflows → 自主 agents**。

#### 5.1 Building block: The augmented LLM

- 定义：**agentic systems 的基本积木 = 被 retrieval、tools、memory 等增强的 LLM**。
- 当前模型能**主动使用**这些能力：**自己生成 search queries、挑选合适的工具、决定保留哪些信息**。
- 实现上要聚焦**两件事**：
  1. 把这些能力**裁剪（tailoring）**到你的具体用例
  2. 确保它们**为 LLM 提供简单、文档良好的接口**
- 一种实现途径：**Model Context Protocol（MCP）**——用简单的 client 实现即可接入不断增长的第三方工具生态。
- **本文余下部分默认：每次 LLM 调用都能访问这些增强能力。**

> [!info] 建议复习原文图表：The augmented LLM
> 一句话概括：该图展示 LLM 不再孤立工作，而是外接 **retrieval / tools / memory** 三类能力；核心结论是**"增强后的 LLM"才是所有 agentic 模式的共同基座**，后续所有 workflow 都是它的编排方式。

#### 5.2 Workflow: Prompt chaining

- 机制：把任务**分解为一系列步骤**，**每次 LLM 调用处理上一次的输出**。
- 可选加固：在任意中间步骤加**程序化检查（programmatic checks，图中称为 "gate"）**，确保流程仍在正轨。

| 项目 | 内容 |
|---|---|
| 何时用 | 任务能**轻松、干净地分解为固定子任务** |
| 主要目标 | **用延迟换准确率（trade off latency for higher accuracy）**——让每次 LLM 调用变成一个更容易的任务 |
| 例 1 | 先生成 marketing copy，再翻译成另一种语言 |
| 例 2 | 先写文档大纲 → **检查大纲是否满足某些标准** → 再据此写文档 |

> [!info] 建议复习原文图表：The prompt chaining workflow
> 一句话概括：链式调用之间可以插入 **gate** 做程序化校验；核心结论是**"多一次调用 = 每步更简单 = 更准"，代价是延迟**。

#### 5.3 Workflow: Routing

- 机制：**对输入分类，然后导向专门的后续任务（specialized followup task）**。
- 价值：**separation of concerns**，可以为每类输入**构建更专门的 prompt**。
- 不做 routing 的后果：**优化某一类输入会损害其他输入上的表现**（optimizing for one kind of input can hurt performance on other inputs）。

| 项目 | 内容 |
|---|---|
| 何时用 | 复杂任务 + **存在明显不同、最好分开处理的类别** + **分类本身能被准确完成**（LLM 或更传统的分类模型/算法都行） |
| 例 1 | 把不同类型的客服 query（**general questions / refund requests / technical support**）导向不同的下游流程、prompt 与工具 |
| 例 2（成本优化） | **简单/常见问题 → 更小更省的模型**（如 **Claude Haiku 4.5**）；**困难/罕见问题 → 更强模型**（如 **Claude Sonnet 4.5**），以此优化到最佳性价比 |

> [!warning] 原文内部时间线矛盾（如实标注，不替它圆）
> 页面标注 **Published Dec 19, 2024**，但 routing 举例中出现 **Claude Haiku 4.5 / Claude Sonnet 4.5**（这两个型号晚于该发布日期）。结合顶部 "tooling landscape ... has changed since December 2024" 的 Note，可判断**页面在发布后被更新过**。复习时以"**按难度分流模型**"这一模式为准，**型号名只是当时的示例**。

#### 5.4 Workflow: Parallelization

- 机制：**让 LLM 同时处理一个任务，输出再以程序化方式聚合**。
- **两种变体**：

| 变体 | 含义 |
|---|---|
| **Sectioning（切分）** | 把任务拆成**独立子任务并行跑** |
| **Voting（投票）** | **同一任务跑多次**以获得多样输出 |

| 项目 | 内容 |
|---|---|
| 何时用 | ① 子任务可并行以**提速**；② 需要**多视角/多次尝试**以提高置信度 |
| 附加洞见 | **对有多种考量（multiple considerations）的复杂任务，让每次 LLM 调用只处理一个考量，表现通常更好**——注意力更聚焦 |

##### 5.4.1 Sectioning 示例

| 场景 | 做法 |
|---|---|
| **Guardrails** | 一个模型实例处理用户 query，**另一个同时筛查**不当内容/请求 |
| 效果 | **比让同一次 LLM 调用既管 guardrails 又管核心回答表现更好** |
| **自动化 evals** | 每次 LLM 调用评估模型在某 prompt 上表现的**一个不同方面** |

##### 5.4.2 Voting 示例

| 场景 | 做法 |
|---|---|
| 代码漏洞审查 | **多个不同 prompt** 分别审查并标记问题 |
| 内容不当判定 | 多个 prompt 评估**不同方面**，或要求**不同的投票阈值（vote thresholds）**以**平衡 false positives 与 false negatives** |

> [!note] 核心考点
> Voting 的价值不只是"多跑几次"，而是**用阈值调节假阳性/假阴性的权衡**——这是一个可调旋钮。

#### 5.5 Workflow: Orchestrator-workers

- 机制：**一个中央 LLM 动态拆解任务 → 委派给 worker LLM → 综合它们的结果**。

| 项目 | 内容 |
|---|---|
| 何时用 | 复杂任务且**你无法预测需要哪些子任务**（例如 coding：需要改多少文件、每个文件改什么，都取决于任务本身） |
| 与 Parallelization 的关键区别 | **拓扑相似，但 orchestrator-workers 更灵活——子任务不是预先定义的，而是由 orchestrator 根据具体输入决定** |
| 例 1 | **每次都要对多个文件做复杂修改**的 coding 产品 |
| 例 2 | 需要从**多个来源**收集并分析信息以寻找相关内容的 search 任务 |

> [!warning] 易错点（最易混淆的一对）
> **Parallelization（sectioning）** = 子任务**预先定义**好；**Orchestrator-workers** = 子任务**运行时由 orchestrator 决定**。判断口诀：**"子任务清单能不能提前写出来？"**

#### 5.6 Workflow: Evaluator-optimizer

- 机制：**一次 LLM 调用生成响应，另一次提供评估与反馈，形成循环**。

| 项目 | 内容 |
|---|---|
| 何时用 | ① **有清晰的评估标准**；② **迭代精化能带来可度量的价值** |
| **适配的两个标志（原文明确列两条）** | 1. 当人类**表述出反馈**时，LLM 的响应**能被证明地变好**；<br>2. **LLM 自己能够提供这样的反馈** |
| 类比 | 人类作家打磨一份文档的迭代写作过程 |
| 例 1 | **文学翻译**：translator LLM 初次可能抓不到细微差别，evaluator LLM 能给出有用的批评 |
| 例 2 | **需要多轮搜索与分析的复杂搜索任务**，由 evaluator 决定是否值得继续搜索 |

> [!question] 自测
> 判断能否上 evaluator-optimizer 的两个必要条件是什么？答：**人能给反馈且反馈确实能改善输出** + **LLM 自己能产出这种反馈**。缺一就不成立。

#### 5.7 Agents

- 出现背景：LLM 在**关键能力上成熟**——理解复杂输入、进行推理与规划、可靠使用工具、**从错误中恢复**。
- 运行形态（完整流程）：

```
人类下达命令 / 交互式讨论 → 任务明确
    → agent 自主规划并操作
        → 执行每一步都要从环境获取 "ground truth"（tool call 结果 / 代码执行）来评估进展
        → 可在 checkpoint 或遇到 blocker 时暂停，向人类要反馈或判断
    → 任务完成终止；也常设 stopping conditions（如 maximum number of iterations）以保持控制
```

> [!note] 核心考点
> - **"ground truth" from the environment** 是 agent 判断进展的依据（如 tool call 结果、代码执行结果）。
> - **实现上往往很简单**：**"typically just LLMs using tools based on environmental feedback in a loop"**。
> - 因此**关键在工具集及其文档的设计**（详见附录 2）。
> - **停止条件（stopping conditions）**是保持控制的手段：**最大迭代次数**等。

> [!info] 建议复习原文图表：Autonomous agent / High-level flow of a coding agent
> 一句话概括：agent = **LLM + 工具 + 环境反馈**构成的循环；核心结论是**每一轮都必须从环境拿到 ground truth 来评估进展**，否则循环无法收敛。

##### 5.7.1 When to use agents

| 适用 | 代价与防护 |
|---|---|
| **open-ended problems**：难以或不可能预测所需步数，**无法硬编码固定路径** | **成本更高**（autonomy 使然） |
| LLM 可能运行**很多轮**，你必须对其决策有**一定程度的信任** | **compounding errors（错误累积）的潜在风险** |
| 自治性使其**适合在可信环境中规模化任务** | 对策：**在沙箱环境中充分测试** + **适当的 guardrails** |

##### 5.7.2 Examples（Anthropic 自家实现）

| 例子 | 说明 |
|---|---|
| **Coding Agent 解 SWE-bench 任务** | 根据任务描述**编辑许多文件** |
| **"computer use" reference implementation** | Claude 使用计算机完成任务 |

#### 5.8 Combining and customizing these patterns

> [!note] 核心考点
> - 这些积木**不是规定（not prescriptive）**，是**常见模式**，开发者可以**塑造并组合**以适配不同用例。
> - 成功的关键（同任何 LLM 功能一样）：**衡量性能（measuring performance）+ 迭代实现**。
> - 原文重复强调（"To repeat:"）：**只有在复杂度能被证明改善结果时，才应考虑增加复杂度**。

---

### 6 Summary

> [!tip] 结论一句话
> **成功不在于构建最复杂的系统，而在于构建符合你需求的正确的系统。** 从简单 prompt 起步 → 用**全面评估**优化它 → **只有当更简单方案不够用时**才加多步 agentic 系统。

**实现 agents 的三条核心原则（必背）：**

| # | 原则 | 要点 |
|---|---|---|
| 1 | **Maintain simplicity in your agent's design** | 保持设计简单 |
| 2 | **Prioritize transparency by explicitly showing the agent's planning steps** | **显式展示 agent 的规划步骤**以保证透明 |
| 3 | **Carefully craft your agent-computer interface (ACI)** | 通过**详尽的工具文档与测试**精心打造 ACI |

> [!note] 关于框架的最后态度
> 框架能帮你快速起步，但**走向生产时不要犹豫去减少抽象层、用基础组件自己搭**。
> 遵循三原则 → 得到的不只是强大的 agent，还是**可靠、可维护、被用户信任**的 agent。

---

## 附录

### 附录 1: Agents in practice

> [!tip] 定位
> 与客户合作中**两个特别有前景**的应用方向。两者共同点：agent 在**既需要对话又需要行动**、**有清晰成功标准**、**能形成反馈闭环**、**可纳入有意义的人类监督**的任务上价值最大。

价值最大的四个条件（原文并列）：

1. 需要 **conversation + action**
2. 有 **clear success criteria**
3. 能形成 **feedback loops**
4. 能整合 **meaningful human oversight**

#### A. Customer support

- 形态：**熟悉的 chatbot 界面 + 通过工具集成增强的能力**。
- 天然适合更 open-ended 的 agent，原因有 4 条：

| # | 原因 |
|---|---|
| 1 | 支持交互**天然遵循对话流**，同时需要访问外部信息与执行动作 |
| 2 | 工具可集成进来拉取**客户数据、订单历史、知识库文章** |
| 3 | **退款、更新工单**等动作可**程序化处理** |
| 4 | 成功可通过**用户定义的解决方案（user-defined resolutions）**清晰度量 |

- 商业验证：若干公司采用 **usage-based pricing**——**只对成功解决收费（charge only for successful resolutions）**，以此显示对 agent 有效性的信心。

#### B. Coding agents

- 能力演进：**code completion → 自主解决问题**。
- agent 特别有效，原因 4 条：

| # | 原因 |
|---|---|
| 1 | **代码方案可通过自动化测试验证** |
| 2 | agent 可以用**测试结果作为反馈**迭代方案 |
| 3 | **问题空间定义良好且结构化** |
| 4 | **输出质量可客观度量** |

> [!note] 实证与保留意见
> Anthropic 自家的 agent **仅凭 PR 描述**就能在 **SWE-bench Verified** benchmark 上解决**真实 GitHub issue**。
> 但：**自动化测试能验证功能，人类评审对于确保方案符合更广泛的系统需求仍然至关重要（human review remains crucial）**。

> [!warning] 易错点
> 别把"能通过测试"等同于"方案正确"——原文明确把**人工评审**列为保证项。

### 附录 2: Prompt engineering your tools

> [!tip] 定位
> 无论你构建哪种 agentic system，工具都很可能是重要组成部分。工具让 Claude **通过在 API 中指定其确切结构与定义**来与外部服务/API 交互；Claude 若打算调用工具，响应中会包含 **tool use block**。
> 核心主张：**工具定义与规约，应当得到与整体 prompt 同等的提示工程关注**。

#### A. 同一动作可以有多种表达（格式很重要）

| 动作 | 格式选项 | 难度差异 |
|---|---|---|
| 指定文件编辑 | 写 **diff** vs **重写整个文件** | 写 diff **更难**：**在写新代码之前**就必须知道 chunk header 里要改多少行 |
| 结构化输出 | 代码放在 **markdown** 里 vs 放在 **JSON** 里 | JSON **更难**：换行与引号需要**额外转义** |

> [!warning] 反直觉结论（必考）
> 在软件工程视角下，这些差异是 **cosmetic**（表面差异，可以无损互相转换）；但**对 LLM 而言，某些格式难写得多**。判断标准不是"人觉得等价"，而是"**模型写起来是否费劲**"。

#### B. 选择工具格式的三条建议

1. **给模型足够的 token 去"思考"，别让它把自己写进死角**（before it writes itself into a corner）。
2. **让格式接近模型在互联网文本中自然见过的样子**。
3. 确保**没有格式"开销"（formatting overhead）**，例如：
   - 必须**精确统计数千行代码的行数**
   - 必须对它写的代码做**字符串转义**

#### C. ACI 与 HCI 的类比（一条经验法则）

> [!note] 核心考点
> **One rule of thumb**：想想你在 **HCI（人机界面）**上投入多少精力，就**计划投入同样多**的精力去创造好的 **ACI（agent-computer interface，智能体-计算机界面）**。

#### D. 打造好 ACI 的四条做法

| # | 做法 | 具体化 |
|---|---|---|
| 1 | **Put yourself in the model's shoes** | 看着描述和参数，用法是否**显而易见**？如果需要仔细想，那模型大概率也一样。好的工具定义通常包含：**example usage、edge cases、input format requirements、与其他工具的清晰边界** |
| 2 | 改参数名/描述使其更明显 | **当成给团队里一位 junior developer 写一份出色的 docstring**；**在使用很多相似工具时尤其重要** |
| 3 | **测试模型如何使用你的工具** | 在 **workbench** 里跑大量示例输入，看模型犯什么错，然后迭代 |
| 4 | **Poka-yoke（防呆）你的工具** | **改参数，让犯错变得更难** |

> [!note] 真实案例（SWE-bench agent）
> - 事实：**构建 SWE-bench agent 时，我们花在优化工具上的时间，比花在整体 prompt 上的还多**。
> - 问题：agent **移出根目录后**，使用**相对文件路径**的工具会出错。
> - 修复：把工具改成**始终要求绝对文件路径（absolute filepaths）**。
> - 结果：**模型此后 flawlessly（无瑕疵地）使用了这个方法**。

> [!info] 建议复习原文图表：各 workflow 示意图（prompt chaining / routing / parallelization / orchestrator-workers / evaluator-optimizer / autonomous agent / coding agent flow）
> 一句话概括：6 张模式图的差异集中在**"分支与循环由谁决定"**——chaining/routing/parallelization 由**代码**决定，orchestrator-workers 与 evaluator-optimizer 由** LLM 决定**，autonomous agent 则由**环境反馈**驱动循环；核心结论是**复杂度的增加必须换来可度量的结果提升**。

### Acknowledgements

- 作者：**Erik S.** 与 **Barry Zhang**。
- 内容来源：在 Anthropic 构建 agent 的经验 + 客户分享的宝贵洞见。

> [!info] 语料缺失声明
> 语料为 1 页 PDF，仅一个 `<<<PAGE 1>>>` 标记；**图片未随文本抽取**（只留下图注如 "The prompt chaining workflow"、"Autonomous agent"），本笔记已在对应小节用 `[!info]` 标注建议复习的图。原文 cookbook 链接、newsletter 订阅框等 UI 元素无可复现正文，未虚构。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Anthropic 观察到的"最成功实现"的共同点是什么？
> 2. 原文顶部 Note 对时效性说了什么？当前做法该看什么？
> 3. Workflows 与 Agents 的架构区分标准是什么（一句话）？
> 4. Agentic systems 的代价是什么（拿什么换什么）？
> 5. 复杂度递增的三层（单次调用 / workflow / agent）各自何时用？
> 6. 原文点名了哪 4 个框架？框架的两个副作用是什么？
> 7. Anthropic 对框架的两条建议是什么？"客户出错的常见来源"是什么？
> 8. Augmented LLM 的三种增强是什么？模型能主动做的三件事？
> 9. 实现 augmentations 时要聚焦哪两件事？用哪个协议可接入第三方工具？
> 10. Prompt chaining 的目标是什么（拿什么换什么）？"gate" 是什么？举两个例子。
> 11. Routing 的价值与适用条件？不做 routing 会怎样？模型分流举例？
> 12. Parallelization 的两种变体分别是什么？各自两个例子？Voting 的可调旋钮是什么？
> 13. 为什么"每个考量单独一次调用"表现更好？
> 14. Orchestrator-workers 与 Parallelization 的**关键区别**是什么？判断口诀？
> 15. Evaluator-optimizer 适配的**两个标志**是什么？类比是什么？
> 16. Agents 依赖 LLM 成熟的哪四项能力？
> 17. Agent 循环中 "ground truth" 指什么从哪来？停止条件举例？
> 18. Agents 的代价与两个风险？对应防护手段？
> 19. Anthropic 自家的两个 agent 例子是什么？
> 20. 实现 agents 的**三条核心原则**（背出来）？
> 21. 附录 1 中 agent 价值最大的**四个条件**是什么？
> 22. 客服场景的 4 条适配原因？usage-based pricing 说明了什么？
> 23. Coding agent 的 4 条适配原因？SWE-bench Verified 成绩？为什么仍需人工评审？
> 24. 为什么写 diff 比重写整个文件对 LLM 更难？为什么 JSON 比 markdown 更难？
> 25. 选择工具格式的**三条建议**？
> 26. ACI 与 HCI 的经验法则怎么说？
> 27. 打造好 ACI 的**四条做法**？
> 28. SWE-bench agent 的相对路径问题怎么修的？修复效果？
> 29. 原文存在哪处时间线矛盾（发布日期 vs 模型型号）？

## 相关笔记

- [[Agent]]
- **Workflow**
- [[LLM]]
- [[Agentic Coding]]
- **Model Context Protocol**
- **Prompt Chaining**
- **Routing**
- **Parallelization**
- **Orchestrator-Workers**
- **Evaluator-Optimizer**
- **ACI**
- **HCI**
- **Poka-yoke**
- **SWE-bench**
- **Guardrails**
- [[上下文工程]]
