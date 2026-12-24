---
title: "Build an AI Agent (From Scratch) MEAP V05"
source: "Build an AI Agent (From Scratch) MEAP V05.pdf"
author: "Younghee Song & Jungjun Hur"
tags:
  - AI
  - Agent
  - 智能体
  - 从零实现
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 390
status: 精读完成
rating: 核心必复习
source_chars: 624077
---

# Build an AI Agent (From Scratch) MEAP V05

> [!abstract] 全书主线
> 本书的核心命题是：**Agent = LLM（大脑）+ Tools（手脚）+ Context/Memory（经验）+ Planning/Reflection（思考）+ Evaluation（度量）**，而贯穿全书的一条暗线是 **Context Engineering**（上下文工程）——Agent 的绝大多数失败不是模型不够聪明，而是**喂给模型的上下文不对**。
>
> 全书按「从零手写」的路径推进，每一章都在前一章的系统上**加一层能力**，并且每一章都用 GAIA benchmark 做可度量的对照实验：
>
> | 阶段 | 章节 | 给 Agent 加的东西 | GAIA 上的可见变化 |
> |---|---|---|---|
> | 0 | Ch1-2 | 只有 LLM（无工具） | 单模型直答，遇知识/计算/实时问题必崩 |
> | 1 | Ch3 | 工具调用（tool calling）+ MCP | 模型能"伸手"，但还不会自主循环 |
> | 2 | Ch4 | [[ReAct]] 循环 + 四层架构（ExecutionContext / Tool / LLM 层 / Agent） | 从"问答"变成"能跑 10 步的 Agent" |
> | 3 | Ch5 | [[RAG]] 检索 + callback 扩展点 | 能吃外部文件/网页证据 |
> | 4 | Ch6 | 短期上下文管理 + Session/长时记忆 | 长任务不爆上下文，可暂停恢复 |
> | 5 | Ch7 | Planning + Reflection 工具 | 复杂多步任务的失败恢复 |
> | 6 | Ch8 | 沙箱代码执行 + Workspace + Skills | 用**代码**代替预定义工具，能力泛化 |
> | 7 | Ch9 | 多 Agent 编排（workflow / agent-as-tool / transfer / A2A） | 单 Agent 装不下的任务拆分 |
> | 8 | Ch10 | 可观测性 + 数据集 + LLM-as-a-Judge + CI/CD | 从"能跑"到"可度量、可回归" |
>
> 一句话记住架构：**ExecutionContext 是唯一真相源，Tool 是统一插座，LlmClient 是可替换适配器，Agent 只做 think-act 循环**。

> [!tip] 复习建议
> 1. **先背架构再背细节**：Ch4 的四个组件（ExecutionContext / BaseTool / LlmClient / Agent）是全书骨架，后面所有章节都是在它们上面打补丁。
> 2. **每章都有一条"为什么不够"的论证**：先搞清"上一章方案在哪儿失效"，再记新方案，否则容易记成零散技巧。
> 3. **代码一定要手敲一遍**：`FunctionTool` 的 schema 自动生成、`ExecutionContext` 的消息列表、`step()` 的循环终止条件，这三处是面试/实战最容易卡壳的地方。
> 4. **GAIA 是贯穿全书的尺子**：记住各章在 GAIA 上的分数变化（Ch2 基线 → Ch4 → Ch5 → Ch8），比记概念更能说明问题。

## 章节概览

| 编号 | 章节 | 起始页 | 一句话 |
|---|---|---|---|
| 1 | What is an AI agent? | p6 | Agent 的定义、**Workflow vs Agent** 的分界、适用场景判定、[[上下文工程]] 五策略 |
| 2 | The brain of AI agents: LLMs | p25 | 选模型、LiteLLM 统一接口、结构化输出、异步、prompt 工程，以及 GAIA 裸模型实验 |
| 3 | Enabling actions: Tool use | p55 | tool calling 机制、工具定义/执行的完整链路、[[MCP]] 标准化 |
| 4 | Implementing a basic ReAct agent | p99 | 手写 [[ReAct]] 四层架构、think/act、structured output、GAIA 评测 |
| 5 | Building knowledge bases with RAG | p142 | 四类检索、向量检索实现、[[RAG]] 工具接入、callback 与 HITL |
| 6 | Adding memory to your agent | p184 | 上下文六种策略（滑动窗口/压缩/摘要/分层）、Session、长时记忆 |
| 7 | Planning and reflection | p253 | planning tool / reflection tool，以及失败恢复 |
| 8 | Empowering agents with code execution | p271 | **E2B** 沙箱、工具移植、Workspace、Agent Skills |
| 9 | Orchestrating multi-agent systems | p315 | 工作流三种模式、Agent as Tool、transfer、[[A2A]] |
| 10 | Evaluating agents | p368 | OpenTelemetry 可观测、数据集、LLM-as-a-Judge、质量飞轮 |

---

## 前言与全书定位（p1-p5）

> [!note] 作者与项目
> - 作者：**Younghee Song & Jungjun Hur**（Manning MEAP V05，Copyright 2026）
> - 贯穿全书的动手项目：手写一个教学用 Agent 框架 **`scratch_agents`**
> - 目标读者门槛：会写 Python 函数/类、会调 API、懂一点 Git/GitHub 即可，**不要求 ML 背景**

> [!abstract] 作者的核心主张（全书立论）
> 1. **只做框架的使用者永远搞不懂框架**。新框架每周都在出，只有自己把内部拆开，才能判断哪个框架值得信任。
> 2. **Agent 开发的本质是调试失败**。答案错了 / 卡成死循环时，要能分辨三类病因：
>    | 病因 | 排查问题 |
>    |---|---|
>    | LLM 误解上下文 | 上下文里到底喂了什么？ |
>    | 工具返回异常 | 工具输出是否符合模型预期格式？ |
>    | 关键信息缺失 | 该检索的没检索到？ |
> 3. **Agent 的本质 = 把正确的上下文交给 LLM，让它的智能被充分利用** —— 这就是 **Context Engineering**（上下文工程）。Agent 框架本质上就是在管理这件事。

> [!tip] Part 1 的路线（p5）
> Part 1（Ch1-4）刻意**不用任何框架**，从零组装三要素：**LLM（大脑）+ Tools（手脚）+ Loop（循环）**。
> 明确点出的「每个 Agent 都必须有的四块」——这正是 Ch4 要手写的四个类：
> 1. conversation record（对话记录）
> 2. tool abstraction（工具抽象）
> 3. execution state（跨循环轮次的执行状态）
> 4. the layer that speaks to the model（与模型通信的层）
>
> 这四块一旦写完，**Part 2/3 往上加再多能力，底层 Agent 也保持不动**。

---

## 1 What is an AI agent?（p6）

> [!abstract] 本章主线
> 回答三个问题：**Agent 到底是什么**（控制流自主）、**什么时候该用 Agent**（不是所有 LLM 应用都该做成 Agent）、**Agent 为什么会失败**（上下文工程）。
> 本章不写代码，但给出了全书最关键的两个判据：**Workflow vs Agent 的分界线**、**使用 Agent 的四个条件**。

本章覆盖（p6）：
- The landscape of AI agents today
- LLMs as the decision-making core of agents
- Workflows vs agents and when to use each
- **GAIA** benchmark for measuring agent performance
- **Context Engineering** for building effective agents

> [!note] 为什么 from scratch 的第一个理由（p6）
> Agent 框架（LangGraph / CrewAI / AutoGen / OpenAI Agents）让"搭起来"变容易，但**遮住了内部**。
> 诊断失败需要 mental model，而 mental model 只能靠自己实现一遍来获得。

### 1.1 The age of AI agents（p7）

三类 Agent 全景（**按"服务对象 + 运行方式"分类**）：

| 类型 | 代表 | 能力 | 运行特征 |
|---|---|---|---|
| Personal AI Agents | ChatGPT / Claude / Gemini | 分析上传文档、实时联网搜索、生图、写代码并执行、辅助购物决策 | 通用、同步交互、会学习用户偏好与沟通风格 |
| Customer-Facing Agents | 企业客服智能体 | 查公司政策、取客户数据、**处理交易**、按业务规则决策 | 实时面对客户，必须在"有用性"与**合规/公司准则**之间平衡 |
| Specialized Agents | Claude Code / Cursor / Codex CLI、Deep Research | 导航代码库、实现功能、修 bug、重构；跨数百源做深度调研并合成报告 | 任务耗时长 → **常异步执行**，完成后通知用户；接企业私有数据后变垂直方案 |

> [!note] 术语约定（p8）
> 本书中 **"AI agent" 与 "LLM agent" 互换使用**，因为当今几乎所有 AI Agent 都由 LLM 驱动。

### 1.2 Understanding LLM agents（p8）

> [!tip] 本节要回答的核心疑问
> 一个"预测下一个词"的系统，凭什么能自主完成多步任务？答案 = **LLM 的泛化能力 + 三要素结构 + 循环**。

#### 1.2.1 What is an LLM?（p8）

- LLM = 在近乎全部公开互联网文本上训练的**语言模型**。现代 LLM 已多模态（图/音/视频），本书统称 LLM，因为**共享同一基础架构**。
- 核心原理：**预测下一个词**。例："Because it's summer vacation, I didn't go to ______" → 期望填 `school`。
- **Tokenization**：文本被切成 **token**（词或词片段），模型基于**全部前序 token** 预测下一个 token。
- 与 rule-based 系统、[[强化学习]] 的分水岭是 **generalization（泛化能力）**：**无需针对性重训练**就能处理多样任务。

> [!info] 建议复习原书图表：第 9 页 - 图 1.1
> 核心结论：**zero-shot 也能成功**。同一条翻译指令，给两个示例（apple/orange → few-shot）能翻对 "banana"，而**只给指令不给示例（zero-shot）同样翻对** —— 这正是 LLM 区别于旧范式的证据：任务能力来自预训练而非现场训练。

- **Reasoning models（推理模型）**：输出结果前先生成以 `<think>` 开头的 **thinking tokens**，先分析任务/制定计划再作答。

#### 1.2.2 What is an LLM Agent?（p9）

研究型 Agent 的例子："Summarize the 2024 Nobel Physics winners' research"。
实际要走的路：**搜 2024 诺贝尔奖信息 → 确定获奖者（Geoffrey Hinton & John Hopfield）→ 检索学术论文 → 查 Wikipedia → 合成报告**。

> [!info] 建议复习原书图表：第 10 页 - 图 1.2
> 核心结论：**流程不是画死的，是长出来的**。图中分支的搜索路径（哪个源先查、结果够不够、下一步查什么、何时开始写）**没有任何一步被硬编码**，全部由 LLM 依据当时上下文现场决定。

> [!note] 核心定义：AUTONOMOUS CONTROL FLOW（p10）
> **LLM agent = 一个由程序构成、能依据当前上下文与目标自主决定"采取什么行动"以及"何时停止"的系统。**
>
> - **control flow（控制流）** = "下一步做什么"的序列。
> - 传统软件：控制流由开发者在代码里写死（if / for / 函数调用顺序）。
> - LLM Agent：**把这部分决策权交给 LLM**。

> [!note] 实现自主性的三要素：LLM + TOOL + LOOP（p11）
> | 要素 | 角色 |
> |---|---|
> | **LLM** | 大脑 —— 理解现状、决定下一步 |
> | **Tool** | 把行动空间扩展到外部世界（web search / code execution / DB access） |
> | **Loop** | 执行结构 —— 让决策**反复发生**直到目标达成 |
>
> Loop 之所以必要：**事先无法知道需要哪些工具、需要多少步**。

> [!info] 建议复习原书图表：第 11 页 - 图 1.3（Agent Loop）
> 四步闭环（务必背下来，Ch4 的 `step()` 就是它的代码化）：
> ```
> 1. LLM 评估当前上下文 → 判断是否需要工具；若缺信息，决定用哪个工具
> 2. 执行选中的工具（搜 "2024 Nobel Physics" / 查 Hinton, Hopfield / 找论文 / 查 Wikipedia）
> 3. 工具结果回填进 LLM 上下文 → 使后续决策更 informed
> 4. LLM 判断继续 or 停止：信息够了就出最终报告，不够就回到 1
> ```
> 核心结论：**"推理—行动—观察"的迭代**，使同一个程序既能处理一次搜索的简单查询，也能处理需要几十个信息源的复杂研究 —— **复杂度由循环次数自适应，而非由代码分支数决定**。

### 1.3 Workflow versus agent（p12）

> [!note] 本节是全书最常被引用的一节：一个架构选择题
> **"让 LLM 对执行流拥有多少控制权？"** —— 这个决定同时影响**系统可靠性**与**运行成本**。

> [!info] 建议复习原书图表：第 12 页 - 图 1.4（七个 agency 层级）
> 图的三行 = 控制的三个维度：**current step（谁产出当前输出）/ next step（谁决定下一步）/ available steps（谁定义可选项）**；从左到右自主性递增。
> 核心结论：**自主性不是二元开关，而是沿这三个维度逐级移交的连续谱**；七级大致可归为两类 —— 左边的 **workflow**，右边的 **agent**。
> ⚠️ 原文此处仅以图呈现七级，**正文未逐一列出七级的名称**（语料中该图为图片，无文字层），复习时务必回看原书图 1.4。

#### 1.3.1 Workflow: Developer-defined flow（p12）

**Workflow = 开发者显式设计操作序列，LLM 在该结构内执行特定步骤。关键特征：可预测性——相同输入走相同路径。**

三种典型 workflow 模式：

| 模式 | 机制 | 例子 / 要点 |
|---|---|---|
| **LLM CALL** | 最基础：一个 prompt 进，一个 response 出 | 文本分类、摘要、直答。**"一个精心设计的单次调用能处理相当复杂的任务"** |
| **CHAIN** | 多个 LLM 调用按**预定顺序**串联，上一步输出成为下一步输入 | 不要问"分析这份文档并做 PPT"，拆成：提取要点 → 按主题组织 → 生成幻灯片内容 → 打磨清晰度。**每一步更简单 → 更容易成功** |
| **ROUTER** | LLM 做**条件分支**：把 query 分类后路由到预定 handler | 账单问题走 A 流程，技术支持走 B 流程。**LLM 只在开发者显式定义的固定选项中选择** |

> [!warning] 易错点：Router 为什么不算 Agent？
> 原文原话：**"The LLM influences the route but doesn't control the journey."**
> 判别标准不是"有没有 LLM 参与决策"，而是 **可用选项集合（available steps）是谁定义的**。Router 的各条路径及其内部行为**仍在开发者控制之下**，所以是 workflow pattern。

#### 1.3.2 Agent: LLM-directed flow（p13）

**Agent** = LLM 动态指挥自己的流程和工具使用，掌控"如何完成任务"。

- **TOOL USE WITH A MULTI-STEP LOOP（Agent 的定义性模式）**
  - 为什么必须要有工具：**LLM 只能生成文本**，不能直接与外部系统交互、不能取实时信息、不能做精确计算。工具把这些能力暴露为**可调用函数**。
  - LLM 做三件事：检视可用工具 → 判断某个工具是否有帮助 → 指定**调哪个工具 + 传什么参数**。
  - **把"工具使用"变成"Agent"的是那个 loop**：不是调一次就停，而是「评估现状 → 决定行动 → 观察结果 → 重复」的循环，**由 LLM 自己决定何时继续、何时停止**。
  - 简单查询 1 步解决；复杂研究可能跨多个工具迭代几十次。
- **TOOL CREATION（最高自主性层级，p14）**
  - Agent 不只是从已有工具里选，而是**创造新工具** —— 通常是**生成代码**来实现工具箱里不存在的功能。
  - 例：需要处理某种特定格式的数据而没有现成工具 → 自己写一个 parsing 函数 → 执行 → 用结果继续任务。
  - 效果：**动态扩展自身能力**，适应系统设计时未预料到的需求。（这正是 Ch8 沙箱代码执行要落地的东西）

#### 1.3.3 Combining workflows and agents in practice（p14）

> [!note] 生产系统里二者不是二选一
> 最有效的架构 = **workflow 提供结构与可预测性 + 在需要灵活性的特定位置嵌入 agent**。

**模式：AGENTS AS NODES IN A WORKFLOW**（文档处理流水线四阶段）

| 阶段 | 类型 | 做什么 |
|---|---|---|
| 1. Document intake | workflow | 校验格式、抽取元数据 |
| 2. Content analysis | **agent** | 研究背景、收集相关信息、综合发现 |
| 3. Quality review | workflow | 按合规规则检查、格式化输出 |
| 4. Delivery | workflow | 路由到目的地 |

> Agent 在它被指定的那个阶段内自由行动（多次工具调用、顺着线索追查、随发现而调整），但**整体流程保持 workflow 的可预测性**；agent 出错或结果异常时，能在 quality review 阶段被兜住。

**为什么要混合（三条理由，p15）**

1. **遏制复杂度（contains complexity）**：Agent 行为天然更不可预测，限制其活动范围 → 系统更好推理、更好 debug。
2. **优化成本（optimizes costs）**：Agent loop 因多次 LLM 调用而昂贵，**只在真正需要灵活性处使用** → 成本可控。
3. **优雅降级（graceful degradation）**：Agent 组件失败时，workflow 结构允许在**预定义点**上做 fallback 或转人工。

> [!tip] 把选择题重新表述（p15）
> 不要问 "workflow or agent"，要问：**"在这个系统的哪个位置，agent 行为带来的价值足以抵得上它的成本？"**

### 1.4 Tasks that require agents（p15）

**两个决策，按序提问**（在任一环节答 "no"，就选更简单、更省钱的方案）：

1. 这个任务**到底需不需要 LLM**？
2. 如果需要 LLM，**需不需要 agent**，还是 workflow 就够了？

#### 1.4.1 Tasks that require an LLM（p15）

LLM 会带来**计算成本 + 出错可能性**的显著开销；若任务可用更确定性的方案解决，这层开销是不必要的。
例：**输入输出都可预测的基础数据处理 → 传统编程逻辑更快、更便宜、更可靠**。

判定用不用 LLM 的两条标准：

| 标准 | 判断 |
|---|---|
| **涉及非结构化数据**（文本/图像/音频） | ✅ 强候选。传统编程擅长有清晰 schema 的结构化数据，但在自然语言/视觉内容的**歧义性**面前吃力 |
| **输入多样性（input diversity）** | 若用户输入受限、任务范围窄 → 专用 ML 模型或规则系统更划算；若**潜在任务数量少且可预先定义** → 开发者硬编码逻辑在成本和延迟上都更高效。**LLM 在输入不可预测、多样、需要无法预见地灵活解释时才闪光** |

> [!note] 术语（p16）
> 处理多种数据格式的模型一般叫 Multimodal LLM（**LMM**），但它们**本质上基于 LLM**，本书统一称 LLM。

#### 1.4.2 Conditions for using agents（p16）

引例（这题本身就是 GAIA 的原题）：
> "If Eliud Kipchoge could maintain his marathon world record pace indefinitely, how long would it take him to run from Earth to the Moon?"
> 需要：搜 Kipchoge 是谁 + 马拉松世界纪录 → 查 Wikipedia 地月距离 → 计算距离÷速度。
> 人都能手工做，但**跨站搜集信息、单位换算、做计算**耗时且易错 —— 这正是 Agent 的主场。

> [!warning] 常见陷阱（p16）
> 因为 Agent 新且强大就把它套到**每一个**任务上。就像"建一个简单静态站不需要复杂 Web 框架"一样，**选对工具才是高效系统的关键**。

Agent 的固有代价（三条 trade-off）：

| 代价 | 说明 |
|---|---|
| 成本更高 | 多次 LLM 调用使 API 费用成倍放大 |
| 延迟更长 | 响应时间随每个推理步骤累加 |
| 错误传播（errors propagate） | 早期步骤的错误会**级联放大**到整个流程 |

> [!note] 具体数字对照（p16，务必记住这个量级感）
> 一个客服查询用**单次 LLM 调用**成本 **$0.01**；用需要 **10 次调用**的 agent 处理 → **$0.10**，**10 倍差距**。
> 日处理数千请求时，**这不是技术决策，是商业决策**。

**该用 Agent 的三条判据（p16-17）**

| 判据 | 内容 |
|---|---|
| **Task complexity（任务复杂度）** | **难以预测需要多少步**时 Agent 占优。"查 A 地区人口"→ 直给；"分析 LLM Agent 将如何塑造未来"→ 需收集多样信息 + 综合复杂关系，**难以用静态逻辑预定义** |
| **Task value（任务价值）** | 完成任务的**价值必须超过**额外成本与延迟 |
| **Error cost and detectability（错误代价与可检测性）** | 调用越多出错风险越高；错误后果严重时 Agent 可能不是好选择。**可检测性也重要**：在需要专业知识的领域，用户/开发者可能**根本意识不到 Agent 产出了错误结果** |

#### 1.4.3 GAIA: An agent gym（p17）

- **GAIA**（General AI Assistants）：2023 年由 **Meta 与 HuggingFace** 联合发布，**专门系统收集"需要 agent 才能解"的任务**的数据集。
- 构成：question-answer 对。每题都需要**多步推理 + 网页搜索 + 计算**等；**单次 LLM 调用解不了，也很难预定义清晰 workflow**。
- 现状判断：GAIA 发布后模型能力大涨、更难 benchmark 出现，但 GAIA 题目**从直白到真正困难跨度完整，即便对当前模型也有难度** → 适合用来**学习** agent 开发。

本书选 GAIA 的三条理由：

| 理由 | 展开 |
|---|---|
| **答案清晰 → 反馈快** | agent 开发的核心是"**找出它何时失败并减少失败**"。答案明确 → 立刻能验证方向对不对 → 无需模糊评估标准即可快速迭代"实验—改进"循环 |
| **适合练完整的开发循环** | 循环 = 判断 agent 是否有用 → 做原型 → 观察何时失败 → 分析原因 → 改进 → 重复 **observe-analyze-improve**。GAIA 难度适中，能让人从头到尾体验完整循环 |
| **不需要领域知识** | 多数题目围绕**网页搜索 + 信息综合**，即日常"搜索—收集—整理"，无需医学/法律专业知识 |

> [!tip] 全书方法论锚点（p17 末尾）
> 本书用 GAIA **追踪每加一项新技术后 agent 性能的变化** —— 你会亲眼看到 tool use、memory、planning 各组件**各自贡献了多少**。
> 但作者立刻点破：**"度量本身不会让 agent 变好"**，真正让它变好的是 —— **我们如何工程化 LLM 收到的上下文**。

### 1.5 Context engineering（p18）

> [!note] 两个常被混用的术语（必须先分清）
> | 术语 | 定义 |
> |---|---|
> | **Prompt** | 用户发给 LLM 的输入文本。再分为 **system prompt**（规定模型如何响应/表现，如 "You are a friendly travel guide"）与 **user prompt/message**（用户真实请求） |
> | **Context** | **更宽的概念**：LLM 生成响应时所引用的**全部信息**，包括 system prompt、user messages、历史对话、**工具执行结果**、**检索到的文档**等 |
>
> **Prompt 只是 context 的一个组成部分。** 把 context 想成 LLM 的 **working memory（工作记忆）** —— 就像有人只告诉你方程的一半，你解不出题；同理，**关键信息不在 context 里，LLM 就完不成任务**。

> [!abstract] 为什么上下文工程如此关键（一句话论证）
> **LLM 仅依据 context window 内的信息预测下一个 token**（模型利用训练中学到的模式来使用上下文中的信息）。→ 因此"**往 context 里放什么信息**"直接决定 agent 性能。

#### 1.5.1 Why agents fail（p18）

Agent 失败的两大根因：

| 根因 | 说明 | 怎么治 |
|---|---|---|
| **模型智能不足** | 解不了复杂数学题、逻辑推理出错 | 换更强模型 / 等模型能力进步 |
| **缺少必要信息** | 模型够聪明，但**完成任务所需信息不在 context 中**。例："我们公司的休假政策是什么？"而公司政策文档不在 context → 再强的模型也给不出准确答案 | **上下文工程** |

> [!note] 反直觉但极其重要的结论（p18）
> **现实中的 agent 失败，相当大一部分来自第二种 —— 信息缺失。**
> **"An LLM can only be as smart as the context it is given."（LLM 的智能上限 = 你给它的上下文）**

#### 1.5.2 From prompt engineering to context engineering（p18）

- **Prompt engineering 时代**（LLM 应用早期）：焦点是**怎么写 system prompt** 让模型答得更准、输出想要的格式。代表技巧："Let's think step by step"、"You are an expert"。
- 演进到 **context engineering**：关注面从"提示词措辞"扩展到**整个上下文窗口里装什么、怎么装、什么时候丢**。

> [!note] 范式转移的触发点（p19）
> Agent 开始用工具后，context 变成**动态变化**的：
> - 做网页搜索 → **搜索结果**进 context
> - 执行代码 → **执行结果**进 context
> - 查数据库 → **查询结果**进 context
>
> 于是新问题变成：**"如何只在 context 中保留完成任务所必需的信息？"** —— 回答这个问题的整套方法就是 **context engineering**。

> [!info] 建议复习原书图表：第 19 页 - 图 1.5
> 核心结论：**只有在 context 中提供了充分信息，LLM 才能产出准确、高质量的响应**。信息充分度与输出质量之间是**必要条件**关系，不是"锦上添花"。

> [!note] Context engineering 的定义（p19，背下来）
> **在正确的时机、以正确的形式，提供 LLM 执行任务所需信息的学科。**
> 它超越"写好 prompt"，要**通盘设计**：工具执行结果该如何处理 → 保留多少对话历史 → 何时检索外部知识。

#### 1.5.3 Bigger context is not always better（p19）

- 近期 LLM 上下文窗口暴涨：**多数模型支持数十万到 100 万 token**。
- **但把窗口塞满 ≠ 最好的回答。**

> [!warning] 反直觉结论：Context Rot
> 研究显示**模型性能随上下文变长而退化**，这一现象被称为 **Context Rot**。
> 其中被充分记录的是 **"Lost in the Middle" 效应**：**模型容易漏掉位于长上下文中段的重要信息**。

> [!info] 建议复习原书图表：第 20 页 - 图 1.6（即使上下文窗口很大，更长的输入也会降低模型性能）
> 一句话概括：曲线随输入长度增加而下垂；核心结论是**要最大化模型性能，不应"提供更多"而应"选择性提供高相关信息"**——无关信息会**埋掉关键细节**或**分散模型注意力**。
> 图源：`https://research.trychroma.com/context-rot`

#### 1.5.4 Five context engineering strategies（p20）

> [!abstract] 五策略 = 全书的目录骨架（Table 1.1，务必背熟）

| Strategy | Description | 对应章节 |
|---|---|---|
| **Generation** | 用 **LLM 自己生成的输出**来构造 context（为复杂任务生成 plan、对已完成的工作做 reflection 以修订策略）。不只是取外部信息，而是让 LLM **自行结构化并演进 context** | Ch7（Planning & Reflection） |
| **Retrieval** | 从外部来源**取**信息进 context（web search、DB 查询、读文件、向量库检索文档）。使 Agent 能拿到**训练数据中没有的实时信息或领域知识** | Ch3（Tools）、Ch5（Knowledge Base）、Ch6（Memory） |
| **Write** | 把 context 中的信息**写到外部存储**（把重要对话存长期记忆、把中间计算结果写 scratchpad、把生成的代码存文件）。**突破 context window 限制，实现持久化** | Ch6（Memory）、Ch8（Workspace） |
| **Reduce** | **压缩/删减** context（摘要旧对话、删除不必要信息、按重要性过滤）。**预防 Context Rot、把注意力聚到关键信息** | Ch6（Memory） |
| **Isolate** | 把任务或工具**隔离到不同环境**（在沙箱中执行复杂代码、把不同专业领域分给不同 agent）。防止单个 context 过度复杂，为每类任务构造**优化的 context** | Ch8（Workspace）、Ch9（Multi-Agent） |

> [!note] 章节关系的关键提示（p21）
> **Chapter 6（Memory）是三个策略的交汇枢纽：Retrieval + Write + Reduce。**
> 因为记忆系统天然要：检索过去经验（Retrieval）、存储新经验（Write）、摘要或删除旧记忆（Reduce）。

#### 1.5.5 The journey of this book（p21）

| 章 | 加什么 | 对应策略 |
|---|---|---|
| 2 | 学会用 LLM；测试纯 LLM 能否解 GAIA（有些能，多数需要 web 搜索/读文件） | 基线 |
| 3 | 构建工具、让 LLM 调用；引入 **MCP** 免造轮子 | Retrieval 前置 |
| 4 | 组合成 agent 循环——**不是简单循环，而是抽象的 Agent 类** | 骨架 |
| 5 | 给 agent 可访问的数据源 → 检索能力 | Retrieval |
| 6 | 任务执行期的对话历史管理 + 跨任务的长期记忆 | Retrieval / Write / Reduce |
| 7 | 规划执行方向；遇到长输入或中途出错时调整航向 | Generation |
| 8 | 提供 workspace（可执行代码、可工作）→ 上下文隔离 | Isolate / Write |
| 9 | 多个专业 agent → 减少与隔离上下文 | Reduce / Isolate |
| 10 | 监控与评估 agent；无现成数据集时的评估方法 | — |

> [!info] 建议复习原书图表：第 22 页 - 图 1.7（全书旅程总览）
> 一句话概括：一张图把 10 章映射到"基础循环 → 上下文工程逐项加料 → 评估"三段；核心结论是**每章的改进都能在 GAIA 分数上被量化，而不是"感觉变好了"**。

> [!warning] MEAP V05 原文不一致（如实标注）
> 目录（brief contents）只列出 **Part 1（Ch1-4）** 与 **Part 2（Ch5-9 + Ch10 + Appendix）**；但 Part 1 开篇正文却提到 "**Parts 2 and 3**"。**原文此处存在部分划分不一致**，本笔记按目录划分，不做推断补全。

### 1.6 Prerequisites for reading this book（p22）

| 类别 | 具体要求 |
|---|---|
| **1. Python 基础** | 变量/数据类型/list/dict；if、for/while；函数定义与调用；**基础 OOP（类）** |
| **2. 开发环境** | 本地 Python **推荐 3.12 或更高**；编辑器/IDE 推荐 **VS Code**；会用 **pip 或 uv** 装包 |
| **3. API Key 与外部服务** | **OpenAI API key**（示例主用 GPT 模型）；**Tavily API key**（研究 agent 的 web search）；懂 **REST API / HTTP 请求**基本概念 |
| **4. 成本** | OpenAI：**做完全书所有练习总成本应低于 $10**；Tavily Search API：**免费档 1000 次搜索/月**，足够全书练习 |

> [!tip] 成本量级记忆点
> 全书跑完 ≈ **< $10**（OpenAI）+ Tavily 免费额度内。这提示一个实践原则：**开发期要用便宜模型 + 小样本子集**，书中会持续给"省钱开发与测试"的建议。

### 1.7 Summary（p23）

> [!note] 本章五条结论（原书 Summary 提炼）
> 1. AI Agent 谱系很宽（ChatGPT/Claude 等个人助手 → 客服 agent → Claude Code/Cursor 等专用工具），**共同底座是 LLM 作为决策核心**。
> 2. **LLM Agent 三要素 = LLM（大脑）+ tools（与外部世界交互的手段）+ loop（直到目标达成的迭代过程）**；LLM 决定用哪个工具以及何时停止。
> 3. **Workflow = 开发者定义的执行流**，LLM 只执行其中特定步骤；**Agent = LLM 主导的流程**，模型动态决定自身过程；**生产系统常二者混合**。
> 4. **该用 Agent 的时机**：任务需要多个不可预测的步骤、价值足以抵成本、**错误可被检测**。**GAIA** 提供了理想的练习题库。
> 5. **Context engineering = 在正确时机提供正确信息的学科**；**Generation / Retrieval / Write / Reduce / Isolate** 五策略构成全书框架。

> [!question] Ch1 自测
> 1. 用一句话定义 LLM Agent？控制流（control flow）指什么，与传统软件的分界在哪？
> 2. Router 明明让 LLM 做了决策，为什么还算 workflow 不算 agent？
> 3. "Agent 成本是单次调用的 10 倍"这个数字是怎么算出来的？
> 4. 该用 Agent 的三条判据是什么？"错误可检测性"为什么也是判据之一？
> 5. Context 与 Prompt 的区别？为什么说 prompt 只是 context 的一部分？
> 6. Context Rot 与 Lost in the Middle 分别指什么？它们对"把上下文塞满"的做法意味着什么？
> 7. 五策略各自的对应章节？哪一章是三策略交汇枢纽，是哪三个？

---

## 2 The brain of AI agents: LLMs（p25）

> [!abstract] 本章主线
> 建一个 **Research Agent**（能理解"survey recent work on X""从这些 PDF 里抽关键发现"，跨多源收集并合成答案）。
> 动手前必须回答四个问题：**选哪个 LLM？怎么以编程方式跟它通信？prompt 工程怎么把一个通用 LLM 变成可靠 agent？LLM 独自能做什么、在哪儿掉链子？**
> 本章最后用 **GAIA** 做**裸模型实验**，用数据证明"为什么 agent 必须要有工具"，为 Ch3 铺垫。

本章覆盖（p25）：
- Selecting the right LLM for agent development
- Using LLM APIs with **LiteLLM**
- Prompt engineering for agents
- Experiencing LLM limitations through the **GAIA** benchmark

> [!info] 建议复习原书图表：第 26 页 - 图 2.1（Journey through the book – Chapter 2 in focus）
> 核心结论：Ch2 在全书旅程中处于"**先把大脑接上，再谈手脚**"的位置 —— 本章产出的 LLM 通信层是 Ch3/Ch4 唯一的依赖。

### 2.1 Choosing LLMs for agents（p26）

开局第一问："Which LLM should I use?" —— 这个选择直接影响 **agent 的性能、成本、开发速度**。

#### 2.1.1 Starting with closed LLMs（p26）

LLM 分两类：

| 类别 | 定义 | 代表 |
|---|---|---|
| **Open LLMs** | 权重可下载、可本地运行、可微调 | Meta Llama、Mistral AI Mistral、阿里 Qwen、DeepSeek |
| **Closed LLMs** | 只能通过 API 访问 | OpenAI GPT、Anthropic Claude、Google Gemini |

本书**聚焦用 Closed LLM 构建 agent**，三条理由：

1. **RAPID EXPERIMENTATION AND VALIDATION（快速实验与验证）**
   - agent 开发的核心是**快速验证想法并迭代**；Closed LLM 有一个 API key 就能开工。
   - 无需准备 GPU 服务器或部署模型基础设施 → 精力全放在 agent 逻辑上。
   - **从原型到生产用同一个环境**，开发期验证过的行为在生产中**表现一致**。
2. **WHEN YOU NEED TOP PERFORMANCE（要最强性能时）**
   - agent 性能最终取决于 LLM 的智能：准确理解意图、选对工具、多步推理出结果。
   - 当今性能最好的仍是 Closed LLM；Open LLM 虽进步快，但 Closed LLM 在**复杂推理与工具使用准确率**上仍有优势。
   - **"大脑"聪明，整个系统才正常运作。**
3. **PRODUCTION-READY FEATURES（开箱即用的生产级特性，p27）**

   | 特性 | 说明 |
   |---|---|
   | [[工具调用|Tool Calling]] | 自然调用外部工具与 API |
   | **Structured Output** | 生成 JSON 等结构化格式的响应 |
   | **Cost Optimization** | 通过 **prompt caching** 与 **batch processing** 高效利用 token |

   > Open LLM 也能加这些能力，但要**自己实现或依赖第三方库**；Closed LLM 直接用久经考验的特性。

#### 2.1.2 Expanding to open LLMs（p27）

用 Closed LLM 验证完设计后，下一阶段再考虑 Open LLM：

| 动因 | 说明 |
|---|---|
| **COST OPTIMIZATION** | 高流量时**自建可能比 API 便宜**；分类/抽取这类简单任务用**小 Open 模型**足够 → 策略：**核心推理留高性能 Closed LLM，辅助任务分发给 Open LLM** |
| **STABILITY AND CONTROL** | 依赖外部 API = **它的宕机就是你的宕机**；自建消除此外部依赖。法规要求敏感数据不能离开自有基础设施时，**Open LLM 可能是唯一选择** |

> [!tip] A REALISTIC APPROACH（渐进迁移路线，p27）
> 1. 先用 Closed LLM **验证 agent 的设计与行为**；
> 2. 再把同一设计**移植到 Open LLM**，测**性能退化是否在可接受范围内**；
> 3. 混合配置也是好策略：**核心推理保留 Closed LLM，只把简单任务换成 Open LLM**。

#### 2.1.3 Essential LLM capabilities for agents（p27）

不管选哪个 LLM，做 agent 必须有这三样能力：

| 能力 | 为什么是刚需 |
|---|---|
| **TOOL CALLING (Function Calling)** | agent 要与外部世界交互就必须能调用工具 —— 让 LLM 恰当地**选择并调用** web search / 代码执行 / DB 查询，这正是"agent 之所以是 agent"的核心（详见 Ch3） |
| **STRUCTURED OUTPUT** | LLM 输出常常不是给人看，而是**要接入其他系统** → 必须能生成匹配 JSON 或特定 schema 的结构化输出，才能与真实软件系统集成 |
| **LONG CONTEXT SUPPORT** | agent 会在 context 里累积对话历史、工具执行结果、检索文档等 → 需要足够长的 context window（现代模型数十万~100 万 token）。**但更长不一定更好**（呼应 1.5.3），关键仍是**在正确的时机以正确的形式提供正确的信息** |

> [!warning] DESIGNING FOR MODEL AGILITY（p28，容易被忽视的工程原则）
> LLM 市场变化极快：**新模型按月发布、性能排名定期洗牌、定价频繁更新**；今天理想的明天可能过时。
> → **从一开始就要按"模型可替换"来设计**。这也是本书全程用 LiteLLM 的原因。

保持信息更新的可信来源：
- **Artificial Analysis**（https://artificialanalysis.ai）—— 综合对比 **quality / speed / cost**
- **LMArena Leaderboard**（https://lmarena.ai/leaderboard）—— 基于真实交互的**用户偏好排名**
- 各厂商官方公告 —— 新模型发布与定价更新

> [!info] 建议复习原书图表：第 29 页 - 图 2.2（LiteLLM 统一包装层）
> 核心结论：**LiteLLM 是一层统一 wrapper，让你用同一种调用风格访问多家 LLM 供应商** —— 这正是"模型可替换架构"的落地手段，也是本书避免 vendor lock-in 的关键设计。

> [!note] 本书的模型选择（p29）
> - 主用 **OpenAI GPT** 系列：简单示例用 **`gpt-5-mini`**（省钱），**agent 实现以 `gpt-5` 为中心**。
> - 选 OpenAI 的理由：使用广泛、学习资源丰富、对 Tool Calling 与 Structured Output 支持稳定、Python 库好用 → 可以专注 agent 逻辑本身。
> - **但代码刻意设计成不锁定厂商**：用 LiteLLM，同一份代码可切换 OpenAI / Anthropic / Google / 自建 Open LLM。

> [!note] A NOTE ON REASONING MODELS（p29）
> - 推理模型（如 OpenAI o 系列）会**额外消耗 thinking tokens** 逐步解题；擅长深度分析，但**延迟和成本更高**。
> - 界限正在模糊：Anthropic Claude 提供**可在标准/推理模式间切换的混合模型**；OpenAI **GPT-5 更进一步 —— 依据查询自动决定是否进行推理**，用户无需再选模型类型。
> - 趋势：**统一模型自适应调整推理深度** → 简化了 agent 开发者的选型负担。

### 2.2 LLM API basics for building agents（p30）

六个必掌握项：环境搭建、OpenAI API 基础、LiteLLM 统一多厂商、**会话管理（应对无状态 API）**、结构化输出、异步调用。

#### 2.2.1 Setting up the development environment（p30）

- **官方代码仓库**：`https://github.com/shangrilar/ai-agent-from-scratch`
- 包管理器用 **`uv`**（比 pip 快，虚拟环境管理与依赖解析一步到位）。

```bash
git clone https://github.com/shangrilar/ai-agent-from-scratch
cd ai-agent-from-scratch
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
uv sync
uv run jupyter lab
```

- 仓库含 `pyproject.toml`，**一条 `uv sync` 建虚拟环境并装齐依赖**；然后 `uv run jupyter lab` 跟做示例。
- **API key 配置**：在项目根目录建 `.env`。至少要有 **OpenAI API key**；**2.4 节访问 GAIA 数据集还需要 `HF_TOKEN`**。

```python
# Listing 2.1 加载环境变量
from dotenv import load_dotenv, find_dotenv
load_dotenv(find_dotenv())
```

| 配置要点 | 说明 |
|---|---|
| **`find_dotenv()`** | 会**向上搜索父目录**找到 `.env`，所以**无论你在哪个子目录（如 `chapter_02/`）运行代码都生效** |
| **位置** | 这段出现在**配套仓库每个 notebook 的顶部**，保证该章任何 LLM 调用之前 `.env` 已加载 |
| **效果** | 加载后 LLM client 自动从环境变量读取 API key |

#### 2.2.2 Getting started with the OpenAI API（p31）

- OpenAI 的 **Chat Completions API 已成为业界标准**；多数供应商提供类似接口 → 理解它就容易迁移。
- `chat.completions.create` 最重要的两个参数：**`model`**（用哪个模型）与 **`messages`**（对话内容）。

**三种 role**（`messages` 是 message 对象列表，每个有 `role` + `content`）：

| role | 含义 |
|---|---|
| **`developer`（原 `system`）** | system prompt，定义模型整体行为 |
| **`user`** | 用户的消息 |
| **`assistant`** | 模型生成的响应（p32） |

```python
# Listing 2.2 Basic OpenAI API call
from openai import OpenAI
client = OpenAI()
response = client.chat.completions.create(
    model="gpt-5-mini",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What is the capital of France?"}
    ]
)
print(response.choices[0].message.content)
```

> [!note] 响应结构
> 实际文本在 **`response.choices[0].message.content`**。
> `choices` 之所以是**列表**：可以用 **`n` 参数**请求多个响应，但通常只用第一个。

> [!warning] 原文矛盾/不一致（需显式标注）
> p31 正文写"有三种 role"，并在表格中把该角色标为 **`developer`（previous `system`）**；但同一页 **Listing 2.2 的代码里用的却是 `{"role": "system", ...}`**，且 `assistant` 这一 role 是被翻到 **p32 才列出**的。
> 即：**正文术语（developer）与示例代码（system）不一致**，且"三种 role"的说明被分页切断。实战以各供应商当前 API 文档为准。

**关键参数（p32）**

| 参数 | 取值/含义 | 实践建议 |
|---|---|---|
| **`temperature`** | **0 ~ 2**。低 → 更确定/一致；高 → 更有创意/多样 | **0–0.3** 用于求准的任务（**数据抽取、分类**）；**0.7–1.0** 用于创意写作、头脑风暴 |
| **`max_tokens`** | 限制生成的 token 数 | — |
| **`n`** | 请求多个候选响应 | 通常不用 |

> [!note] 跨供应商的"细微但恼人"的差异（p32）
> | 差异点 | OpenAI | Anthropic |
> |---|---|---|
> | 方法名 | `chat.completions.create` | `messages.create` |
> | 响应结构 | `message.content` | `content[0].text` |
> | 必填参数 | `max_tokens` 非必填 | **`max_tokens` 必填** |

```python
# Listing 2.3 Anthropic API call
from anthropic import Anthropic
client = Anthropic()
response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "What is the capital of France?"}
    ]
)
print(response.content[0].text)
```

#### 2.2.3 Unifying providers with LiteLLM（p32）

- **LiteLLM** = 用**统一接口调用 100+ LLM** 的库。
- 一个 **`completion`** 函数搞定所有供应商：**只改 model 名**，**响应格式统一为 OpenAI 格式**；各供应商 API key 自动从环境变量读取。

```python
# Listing 2.4 Unified API calls with LiteLLM
from litellm import completion
response = completion(
    ...
```

> [!note] 核心定义：AUTONOMOUS CONTROL FLOW（自主控制流，p10）
> **LLM Agent = 一个程序，它根据当前上下文和目标，自主决定"采取什么动作"以及"何时停止"。**
> **控制流（control flow）** = "下一步做什么"的序列。传统软件里它由 `if`、`for`、函数调用顺序**在代码中写死**；在 LLM Agent 中，**这部分决策权被移交给了 LLM**。

**实现自主性的三要素（原文小标题 ELEMENTS THAT REALIZE AUTONOMY: LLM + TOOL + LOOP）**：

| 要素 | 角色 | 作用 |
|---|---|---|
| **LLM** | brain（大脑） | 理解现状、决定下一步 |
| [[工具调用|Tools]] | 行动空间 | 把动作空间扩展到外部世界：web 搜索、代码执行、数据库访问 |
| **Loop** | 执行结构 | 让上述决策**反复发生**，直到目标达成 |

> 三者关系一句话：**LLM 让自主决策成为可能，Tools 扩展动作空间，Loop 把它展开到时间维度上。**
> Loop 之所以必要：**事先无法知道需要哪些工具、需要多少步**。

> [!info] 建议复习原书图表：第 11 页 - 图 1.3（Agent Loop 的决策循环）
> 一句话概括：LLM 决策与工具使用构成的迭代闭环；核心结论是**复杂度由"循环次数"自适应承担，而不是由代码分支数量承担**——简单查询 1 步，复杂调研几十步，同一套代码都能覆盖。

**Agent 循环 的四步（原文编号，默写级）**：

1. LLM 评估当前上下文，判断是否需要工具；若信息不足，**基于"缺什么"决定用哪个工具**。
2. 执行被选中的工具（搜 "2024 Nobel Physics"、查 "Hinton, Hopfield"、找论文、查 Wikipedia）。
3. **把工具结果追加回 LLM 的上下文**，丰富其理解 → 后续迭代能做出更明智的决策。
4. LLM 决定**继续还是停止**：信息够了 → 生成最终报告；不够 → 回到第 1 步。

> [!warning] 易错点
> 循环的意义不是"多调几次模型"。**"推理—行动—观察"的迭代**让同一个程序既能处理一次搜索的简单查询，也能处理需要几十个信息源的复杂研究。用固定 workflow 覆盖这种分布，成本与覆盖率都不可接受。

#### 2.2.4 Conversation management: Handling stateless APIs（p33）

> [!note] 核心考点：**LLM API 是无状态的（stateless）**
> ChatGPT/Claude 网页版"看起来记得"之前的对话，但 **API 层面每次调用相互独立、不记得上次调用**。

```python
# Listing 2.5 演示 API 的无状态性
from litellm import completion
# First call
response1 = completion(
    model="gpt-5-mini",
    messages=[{"role": "user", "content": "My name is Jungjun."}]
)
print(response1.choices[0].message.content)
# Second call
response2 = completion(
    model="gpt-5-mini",
    messages=[{"role": "user", "content": "What is my name?"}]
)
print(response2.choices[0].message.content)
```

第二次调用**完全不知道**第一次的自我介绍 → **对话连续性必须由开发者手工维护**。

```python
# Listing 2.6 手工管理对话历史
from litellm import completion
messages = []
# First exchange
messages.append({"role": "user", "content": "My name is Jungjun."})
response1 = completion(model="gpt-5-mini", messages=messages)
assistant_message1 = response1.choices[0].message.content
messages.append({"role": "assistant", "content": assistant_message1})
print(assistant_message1)
# Second exchange - includes previous conversation history
messages.append({"role": "user", "content": "What is my name?"})
response2 = completion(model="gpt-5-mini", messages=messages)
assistant_message2 = response2.choices[0].message.content
print(assistant_message2)
```

> [!tip] 手工管理历史的规则（一句话）
> **把所有对话内容累积在 `messages` 列表里，每次调用都把整段历史一起传过去**；用户消息用 `user` role 追加，模型响应用 `assistant` role 追加。

> [!warning] 为什么这件事在 agent 开发里更重要（p34）
> Agent 要加入 context 的不只是对话历史，还有 **tool call 结果、搜索结果、中间推理步骤**。
> → **对话越长 token 消耗越大 → 成本上升、响应变慢**。高效的 context 长度管理技术详见 **Ch6**。（这是 Ch6 的伏笔）

#### 2.2.5 Structured output（p34）

- 自然语言文本**适合人读，不适合程序处理**。Agent 要调工具，就必须**以结构化格式输出"调哪个工具 + 传什么参数"**。
- **Structured Output** = 让 LLM 按**定义好的格式（如 JSON）**生成响应。

用 **Pydantic** 定义输出格式：Python 数据校验库，**继承 `BaseModel` 定义 schema（字段名 + 类型）**，自动校验数据，不匹配时抛出清晰错误 → **容易强制 data contract、尽早发现畸形输入**。

```python
# Listing 2.7 Structured output with Pydantic
from pydantic import BaseModel
from litellm import completion

class ExtractedInfo(BaseModel):
    name: str
    email: str
    phone: str | None = None

response = completion(
    model="gpt-5-mini",
    messages=[{
        "role": "user",
        "content": "My name is John Smith, my email is john@example.com, and my phone is 555-1234."
    }],
    response_format=ExtractedInfo
)
result = response.choices[0].message.content
```

> [!note] `ExtractedInfo` 三字段语义
> `name`、`email` 是**必填 str**；`phone` 是**可选 str，未提供时默认 `None`**。
> 把 Pydantic model 传给 **`response_format`** → LLM 生成**匹配该 schema 的 JSON**；可直接从响应的 `content` 属性取解析后的对象。

> [!tip] 为什么结构化输出是 agent 的关键能力
> - **tool calling（Ch3）** 要求 LLM 结构化输出"调哪个工具 + 什么参数"；
> - **把用户意图转成合适的动作**本身也是结构化输出的应用。

#### 2.2.6 Asynchronous calls（p35）

需要并发的场景：**benchmark 评测几十道题、对比多个模型的响应、多 agent 系统里并发跑多个 agent**。

- 顺序发送：总耗时 = **各请求耗时之和**；异步：**同时发起**，响应到达即处理。
- Python 用 `async/await` + `asyncio`；LiteLLM 提供 **`acompletion`**。
- `async def` 定义的函数是 **coroutine**；`await` 在等待期间**让出控制权给其他任务**；`asyncio.gather` **并发执行多个 coroutine 并一起返回结果**。

> [!note] 量化收益（p36）
> 三个请求各 1 秒：顺序 = **3 秒**；异步 ≈ **1 秒**（= **最慢那个请求的耗时**）。

```python
# Listing 2.8 Asynchronous LLM calls
import asyncio
from litellm import acompletion

async def get_response(prompt: str) -> str:
    response = await acompletion(
        model="gpt-5-mini",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content

prompts = [
    "What is 2 + 2?",
    "What is the capital of Japan?",
    "Who wrote Romeo and Juliet?"
]
# Execute all requests concurrently
tasks = [get_response(p) for p in prompts]
results = await asyncio.gather(*tasks)
for prompt, result in zip(prompts, results):
    print(f"Q: {prompt}")
    print(f"A: {result}\n")
```

**MANAGING CONCURRENT REQUESTS（p37）—— 并发会引出两个问题**

| 问题 | 解法 |
|---|---|
| 供应商 **rate limit（限流）** | `asyncio.Semaphore` 限制并发数 |
| **瞬时失败**（网络问题/服务器过载） | LiteLLM 的 **`num_retries`** 参数，自动 **exponential backoff（指数退避）**重试 |

```python
# Listing 2.9 Rate-limited concurrent requests
import asyncio
from litellm import acompletion

# Limit to 10 concurrent requests
semaphore = asyncio.Semaphore(10)

async def call_llm(prompt: str) -> str:
    """LLM call with rate limiting and automatic retry."""
    async with semaphore:
        response = await acompletion(
            model="gpt-5-mini",
            messages=[{"role": "user", "content": prompt}],
            num_retries=3  # Automatic retry with exponential backoff
        )
        return response.choices[0].message.content

# Even with 100 concurrent tasks, only 10 API calls run at a time
prompts = [f"What is {i} + {i}?" for i in range(100)]
tasks = [call_llm(p) for p in prompts]
results = await asyncio.gather(*tasks, return_exceptions=True)
```

> [!warning] 三个必须吃透的细节（p37）
> 1. **Semaphore 必须在 `async with` 块级别包住 `acompletion` 调用本身** —— 关键洞察：这样**无论创建多少个 task，真正同时发出的 API 调用数始终受限**（例：创建 100 个 task，但**同时只有 10 个 API 调用在跑**，完成一个才放下一个进来）。
> 2. **`num_retries=3`** → 失败自动重试最多 3 次，指数退避，对**临时性 rate limit 错误**特别有用。
> 3. **`return_exceptions=True`** → 单个失败**不会取消其他 task**，异常作为**值**返回在 results 列表里 → 既能优雅处理失败，又能拿到成功调用的结果。

> [!tip] 为什么这个模式是刚需（p38）
> 像 GAIA 这样的 benchmark 评测要**高效处理数百道题**又不把 API 打爆 —— 上面这个「Semaphore + num_retries + return_exceptions」组合是**全书评测代码的标准底座**。

### 2.3 Enhancing agent intelligence: Prompt engineering（p38）

**两类 prompt 的对比**：

| 类型 | 谁定义 | 特征 |
|---|---|---|
| **User prompt** | 用户 | 每轮都变，**开发者控制不了** |
| **System prompt** | **开发者** | **贯穿整个对话持续存在**，设定 agent 的**人格、权限、约束、工具使用策略** |

> [!note] 为什么 system prompt 对 agent 特别重要（上下文工程视角）
> Agent 跨多步自主行动，**system prompt 就是指导所有这些决策的行为规则**。
> 从上下文工程看，**system prompt 是"永远在 context 里的信息"**：agent 每次调工具、分析结果、决定下一步时，**system prompt 都位于 context 的最前面**，引导它的判断。
> **→ system prompt 的质量决定 agent 整体行为的质量。**

#### 2.3.1 The role of system prompts（p38）

> [!note] 从上下文工程视角看 system prompt（关键视角）
> System prompt 是**永远包含在 context 中的信息**。Agent 每次调工具、分析结果、决定下一步动作时，**system prompt 都位于 context 的最前面，持续引导判断**。
> → **system prompt 的质量决定 agent 整体行为的质量。**
>
> Agent 跨多步自主行动，system prompt 就是**指导所有这些决策的行为规则集**。

分析 Anthropic 公开的 Claude system prompt（https://docs.anthropic.com/en/release-notes/system-prompts）可得四大角色：

> [!warning] 重要限定（p38，别混淆）
> 这里讨论的是 **通过 claude.ai 网站或移动 App 聊天界面时自动应用的 system prompt**；
> **通过 API 调用 Claude 时，开发者自己写 system prompt**，该 prompt **不适用**。

**① DEFINING PRODUCT IDENTITY（定义产品身份，p38）**

- 最基本角色：定义 **"who"**。Claude 的 prompt 含 product information 段，使其能准确回答关于自身的问题：当前模型属于 **Claude 4.5 模型家族**，有 **三个版本（Opus / Sonnet / Haiku）**，访问方式包括 **API 与 Claude Code** 等。
- **为什么必要**：训练数据里可能有**旧版本信息** → 在 system prompt 里明确给出**当前产品信息**，可防止模型说出**过时或不准确**的内容；并指示模型**把不知道的功能引向官方文档**，避免给错信息。
- 迁移到自建 agent：**agent 必须准确理解自己的角色与能力**，才能清楚告诉用户能做什么、不能做什么。例：客服 agent 要在 system prompt 里定义**可处理哪些请求、何时该转人工**。

**② SPECIFYING OUTPUT FORMAT AND STYLE（规定输出格式与风格，p39）**

- Claude 的 system prompt 有**大量篇幅**讲 tone 与 formatting，尤其对 **bullet points / 列表的使用**给了细致准则：
  - **避免过度格式化**；普通对话中用**自然的句子和段落**回应。
  - **列表只用于**：用户**明确要求**，或信息本身**多面性强、要点式确有必要**。
- **为什么需要这么细**：LLM 倾向遵循训练数据中的模式，而**技术文档和博客大量使用列表** → 模型天然偏好列表格式；但日常对话中过度格式化**显得不自然** → 必须在 system prompt 里**显式纠偏**。

**③ SETTING BEHAVIORAL BOUNDARIES（设定行为边界，p39）**

> [!warning] 最重要却最容易被忽略的部分 = 定义"**什么不该做**"
> Claude 的 system prompt 含 **`refusal_handling`** 段，明确应拒绝的请求类型：**危害儿童安全的内容、制造化学/生物/核武器的信息、编写恶意代码**；并对**涉及真实公众人物的创作内容**、**劝说性内容**设限。
> 另有**法律与财务建议**的单独章节：不做自信的推荐，而是**提供事实信息让用户自行决策**，并**提醒用户它不是律师或财务顾问**。

> [!note] 为什么边界设定在 agent 开发中尤其重要
> **因为 agent 自主行动 —— 没有清晰边界就可能以 unintended 的方式行事。**
> | agent 场景 | 必须在 system prompt 里写明的边界 |
> |---|---|
> | 客服 agent | **有权处理退款，但无权删除账号** |
> | 金融 agent | **可以提供信息，但不应给投资建议** |
>
> **定义"不该做什么"与定义"该做什么"同样重要。**

**④ CLARIFYING KNOWLEDGE LIMITS（澄清知识边界，p40）**

- Claude 的 prompt 指定 **knowledge cutoff date**，并指示模型**对 cutoff 之后的事件诚实说不知道**；同时指示它对需要实时信息的问题**建议开启 web search 工具**。
- 给 agent 开发的教训：**agent 必须知道自己的局限**，超出局限的请求应**要么调用合适的工具，要么诚实告知用户**。
- **"承认自己不知道并给出替代建议的 agent，比假装什么都知道的 agent 更值得信任。"**

#### 2.3.2 Guidelines for agent prompts（p40）

> [!note] Chatbot 与 Agent 的根本差异 → prompt 设计根本不同
> **Chatbot 与用户对话；Agent 代表用户去干活（works on their behalf）。**

**① ACTING AUTONOMOUSLY（自主行动）**

- 反例：问 chatbot"首尔今天天气如何？"，它（即使有搜索工具）回"**要我帮您搜索吗？**" —— 礼貌，但**从 agent 视角是低效的**。用户问天气是**想要答案，不是想要一个要不要搜索的决策**。
- **第一原则：Agents should act before asking questions.** 意图明确时**立即执行，不请求许可**：问天气→搜；要计算→算；要分析文件→打开文件。
- 反例的边界：**意图过于模糊、无法判定时才需要澄清**。核心原则：**"if it's not ambiguous, don't ask, just execute."**

```
AI Prompt Begin
When the user's intent is clear, execute immediately without confirmation.

Only when intent is unclear, ask minimal questions to clarify.
```

> [!tip] 最后一句为什么重要
> 它让 agent **在真正模糊时有个安全网**，防止走错路 —— **既自主又不失控**。

**② USING TOOLS STRATEGICALLY（策略性使用工具，p41）**
"自主行动"本质上 = **恰当地使用工具**。Agent 的能力取决于**能访问什么工具 + 用得多好**；system prompt 里的工具使用准则**直接决定性能**。四条做法：

| 做法 | 要点与示例 |
|---|---|
| **Setting the default attitude（设定默认态度）** | "必要时使用"**太模糊**；"**主动使用，无需请示**"更清晰。例：**"对快速变化的信息（股价、突发新闻）立即搜索；对变化较慢的主题（政府职位、公司 CEO），只要问题问的是当前状态就一律搜索。"** → **明确定义何时用工具是关键** |
| **Defining trigger patterns（定义触发模式）** | 用**语言信号**帮 LLM 判断调用时机。例（对话搜索工具）：**显式引用** "What we discussed..."、"As I mentioned before..."；**时间引用** "What did we talk about yesterday?"、"Show me last week's chat."；**隐式信号** "You suggested"、"We decided"、"My project"、"That bug." → **列出用户通常会怎么表达，能显著提高判断准确率** |
| **Specifying negative guides（指定"不要用"的准则）** | 例：**"不要搜索永恒不变的信息、基础概念、定义或已确立的技术事实。"** 如 "how do I write a for loop in Python"、"what is the Pythagorean theorem" **不需要搜索** |
| **Anchoring with examples（用示例锚定）** | 提供**具体的输入-输出对**，比抽象规则更有力 |

> [!warning] 为什么"何时不用工具"同样重要（p42）
> 不必要的工具调用**增加成本与延迟**；**更大的问题是** —— 若 agent **什么都去搜**，简单问题也要等好几秒，**用户体验受损**。"没人愿意用一个问句等几秒的 agent。"

```
AI Prompt Begin
Example 1:
User: "What's Samsung Electronics' current stock price?"
 Action: [web_search: Samsung Electronics stock price]
 Response: Samsung Electronics' current stock price is XX won.

Example 2:
User: "What is the Pythagorean theorem?"
 Action: Respond directly without searching
 Response: The Pythagorean theorem states that in a right triangle…
```

**③ TOOL INFORMATION IS ALSO PART OF THE PROMPT（p42）**

> [!note] 常被忽略的一点：**工具自身的描述也是 prompt 的一部分**
> 给 LLM 工具时必须说明：**每个工具做什么、需要什么参数、返回什么结果**。
> **这些描述的质量直接影响 LLM 的工具选择准确率** —— **功能完全相同的工具，描述含糊就可能被错误时机调用，或压根不被调用**。
>
> ⚠️ 概念区分（作者明确强调）：
> **在 system prompt 里设计"工具使用准则"** ≠ **定义工具本身（tool schema/description）** —— **这是两件不同的任务，但两者都对 agent 性能至关重要**。
> 如何写工具描述、[[工具调用|Tool Calling]] 的机制 → **Ch3 深入讲解**。

### 2.4 Experiencing LLM limitations with GAIA（p43）

> [!abstract] 本节目的
> 把 LLM 用到真实问题上，**直接观察它的能力与局限**，用实验证明**为什么 agent 必须要有工具**。

#### 2.4.1 Why GAIA? Setting goals for agent development（p43）

> [!note] Agent 开发的关键原则（原文）
> **你需要一个清晰的目标来瞄准。** 任何软件系统都需要可度量的目标；**对 agent 尤其关键，因为它的行为天生不可预测**。
> 传统软件可沿确定性逻辑追溯，agent 则**基于上下文动态决策**。**没有具体的基准，你可能花几周调 prompt、加功能，却不知道自己是否真的在进步。**

**测试用例需要满足的三条标准**：

1. **有清晰、可验证的答案**（能客观测量准确率）
2. **代表真实的用户请求**（改进能转化为真实价值）
3. **覆盖一系列难度级别**（随着能力增加可以追踪进展）

> [!tip] 有用的心智模型：把 GAIA 问题当作"模拟的用户输入"
> 想象每一道 GAIA 题都是**真实用户对 Research Agent 的一次请求**。有人问"如果 Kipchoge 无限维持马拉松配速，跑到月球要多久？"，**他期待 agent 自己想出怎么答，而不是反过来问他去哪里找配速、地月距离在哪查。**
> **我们不只是想通过基准，而是在构建一个能处理真实用户会问的那类问题的系统。GAIA 碰巧有标准答案，让我们能客观测量进展——但目标始终是造一个真正帮到用户的 agent。**

**加载 GAIA 数据集**：

```python
# Listing 2.10 加载 GAIA Level 1 题目
from datasets import load_dataset
level1_problems = load_dataset("gaia-benchmark/GAIA", "2023_level1", split="validation")
print(f"Number of Level 1 problems: {len(level1_problems)}")
```

| 要点 | 说明 |
|---|---|
| **Gated dataset** | 需要先有 HuggingFace 账号并**接受数据集使用条款**：访问 `https://huggingface.co/datasets/gaia-benchmark/GAIA` 点 **"Agree and access repository"** |
| **`HF_TOKEN`** | 必须设置该环境变量（见 2.2.1） |
| **配置名** | `"2023_level1"`，split 用 **`validation`** |

**GAIA 三个难度级别**：

| 级别 | 步骤数 | 工具需求 |
|---|---|---|
| **Level 1** | **最多 5 步** | 一般**不需要工具，最多 1 个** |
| **Level 2** | **约 5 ~ 10 步** | 需要**组合不同工具** |
| **Level 3** | **任意长的动作序列** | 面向"近乎完美的通用助手"，**任意数量工具 + 对世界的广泛访问** |

> [!note] 本章为什么只用 Level 1
> 目标是**建立"LLM 在没有工具时自己能做什么"的基线**，所以从 Level 1 开始。

**问题结构（以 Kipchoge 题为例）**：

```python
{
 'task_id': 'e1fc63a2-da7a-432f-be78-7c4a95598703',
 'Question': 'If Eliud Kipchoge could maintain his record-making marathon pace '
             'indefinitely, how many thousand hours would it take him to run '
             'the distance between the Earth and the Moon at its closest '
             'approach? Please use the minimum perigee value on the Wikipedia '
             'page for the Moon when carrying out your calculation. Round your '
             'result to the nearest 1000 hours and do not use any comma '
             'separators if necessary.',
 'Level': 1,
 'Final answer': '17',
 'file_name': '',
 'Annotator Metadata': {
   'Steps': '1. Googled Eliud Kipchoge marathon pace...',
   'Tools': '1. A web browser.\n2. A search engine.\n3. A calculator.',
   'Number of tools': '3'
 }
}
```

| 字段 | 含义 |
|---|---|
| `Question` | 用户会问 agent 的问题 |
| `Final answer` | ground truth，本例就是 **`'17'`** |
| `file_name` | 是否有附件（**空 = 无附件**） |
| `Annotator Metadata` | 出题人解题所需的东西，本例是 **web 浏览器 + 搜索引擎 + 计算器** |

> [!warning] 易错点 / 最值得记住的一条观察
> **即使是 Level 1（最"简单"的一档），出题人也用了 3 种不同的工具**：搜 Kipchoge 的马拉松配速、查 Wikipedia 的月球近地点距离、做计算。
> → **"简单"问题都不见得能靠纯 LLM 解决**，这直接预告了 2.4.3 的实验结果。

#### 2.4.2 Experiment setup（p45）

**LOADING THE GAIA DATASET**

- GAIA 是 **gated dataset**：需要 HuggingFace 账号并**接受使用条款**（访问 https://huggingface.co/datasets/gaia-benchmark/GAIA 点 "Agree and access repository"），并确保设置 **`HF_TOKEN`** 环境变量（见 2.2.1）。

> [!note] GAIA 的三个难度级别定义（务必记住）
> | Level | 定义 |
> |---|---|
> | **Level 1** | 一般**不需要工具，最多 1 个工具**，**步骤不超过 5 步** |
> | **Level 2** | 步骤更多，约 **5–10 步**，且**需要组合不同工具** |
> | **Level 3** | 面向"近乎完美的通用助手"，需要**任意长的动作序列、任意数量的工具、以及对整个世界的访问** |
>
> 本章**从 Level 1 起步**，目的是先建立"**在没给任何工具之前，LLM 自己能做什么**"的基线。

```python
# Listing 2.10 Loading GAIA Level 1 problems
from datasets import load_dataset
level1_problems = load_dataset("gaia-benchmark/GAIA", "2023_level1", split="validation")
print(f"Number of Level 1 problems: {len(level1_problems)}")
```

**UNDERSTANDING THE PROBLEM STRUCTURE**（以 Kipchoge 题为例，p45）

```python
{
  'task_id': 'e1fc63a2-da7a-432f-be78-7c4a95598703',
  'Question': 'If Eliud Kipchoge could maintain his record-making marathon pace '
              'indefinitely, how many thousand hours would it take him to run '
              'the distance between the Earth and the Moon at its closest approach? '
              'Please use the minimum perigee value on the Wikipedia page for the Moon '
              'when carrying out your calculation. Round your result to the nearest '
              '1000 hours and do not use any comma separators if necessary.',
  'Level': 1,
  'Final answer': '17',
  'file_name': '',
  'Annotator Metadata': {
      'Steps': '1. Googled Eliud Kipchoge marathon pace...',
      'Tools': '1. A web browser.\n2. A search engine.\n3. A calculator.',
      'Number of tools': '3'
  }
}
```

| 字段 | 含义 |
|---|---|
| `Question` | 用户会问 agent 的内容 |
| `Final answer` | **ground truth**，本例就是 `"17"` |
| `file_name` | 题目是否带附件（**空 = 无附件**） |
| `Annotator Metadata` | 出题人**解题时用了什么**：本例 **web browser + search engine + calculator，共 3 个工具** |

> [!warning] 这条 metadata 极具揭示性（p45）
> **即使是 Level 1（"最简单"档）的题，出题人也需要三个不同工具**：搜 Kipchoge 马拉松配速 → 查 Wikipedia 上地月近地点距离 → 做计算。
> → 说明"**Level 1 不等于不需要工具**"，这是后面"只有 5/20 题真正可无工具解"结论的伏笔。

**DEFINING THE RESPONSE FORMAT**（p45-46）

```python
# Listing 2.11 Pydantic model for GAIA responses
from pydantic import BaseModel
class GaiaOutput(BaseModel):
    is_solvable: bool
    unsolvable_reason: str = ""
    final_answer: str = ""
```

- `is_solvable`：**模型是否相信自己能解**。
- `unsolvable_reason`：为 `False` 时说明为什么不能答（如 "I need current information but cannot search the web"）。
- `final_answer`：与 ground truth 比对用的答案。
- **两者都设为可选、默认为空字符串** → **可干净地同时处理 solvable / unsolvable 两种情况**。

**GAIA 标准评测 prompt（原文，p46）**

```
You are a general AI assistant. I will ask you a question.

First, determine if you can solve this problem with your current capabilities and set "is_solvable" accordingly.
 If you can solve it, set "is_solvable" to true and provide your answer in "final_answer".
 If you cannot solve it, set "is_solvable" to false and explain why in "unsolvable_reason".
 Your final answer should be a number OR as few words as possible OR a comma-separated list of numbers and/or strings.
 If you are asked for a number, don't use a comma to write your number neither use units such as $ or percent sign unless specified otherwise.
 If you are asked for a string, don't use articles, neither abbreviations (e.g., for cities), and write the digits in plain text unless specified otherwise.
 If you are asked for a comma-separated list, apply the above rules depending on whether the element is a number or a string.
```

> [!note] 格式化规则的目的
> 数字不带逗号、除非指定否则不带单位/货币/百分号、字符串不用冠词与缩写、数字用纯文本 —— **全部是为了能与 ground truth 直接、一致地比对**。

**BUILDING THE EVALUATION PIPELINE（p47-50）**

```python
# Listing 2.12 Provider-specific rate limiting
PROVIDER_SEMAPHORES = {
    "openai": asyncio.Semaphore(30),
    "anthropic": asyncio.Semaphore(10),
}
def get_provider(model: str) -> str:
    """Extract provider name from model string."""
    return "anthropic" if model.startswith("anthropic/") else "openai"
```

> [!note] 为什么**按供应商分别设 semaphore**，而不是所有请求共用一个
> 各供应商限流不同（且取决于你的 API tier 与用量历史）。**共用一个 semaphore 会让"对某一家突发一堆请求"阻塞掉对另一家的请求**。
> 书中取值 **OpenAI=30、Anthropic=10** 是**保守起点**，需按自己的限流调整：**遇到限流错误就调小；tier 允许更高并发就调大以提速**。

```python
# Listing 2.13 Core problem-solving function
async def solve_problem(model: str, question: str) -> GaiaOutput:
    """Solve a single problem and return structured output."""
    provider = get_provider(model)
    async with PROVIDER_SEMAPHORES[provider]:
        response = await acompletion(
            model=model,
            messages=[
                {"role": "system", "content": gaia_prompt},
                {"role": "user", "content": question},
            ],
            response_format=GaiaOutput,
            num_retries=2,
        )
    finish_reason = response.choices[0].finish_reason
    content = response.choices[0].message.content
    if finish_reason == "refusal" or content is None:
        return GaiaOutput(
            is_solvable=False,
            unsolvable_reason=f"Model refused to answer (finish_reason: {finish_reason})",
            final_answer=""
        )
    return GaiaOutput.model_validate_json(content)
```

> [!warning] 必须处理的"拒答"分支（p48）
> 有些模型会因安全原因拒绝回答，返回 **`finish_reason == "refusal"`**。
> **不要抛异常**，而是把它**捕获为 unsolvable 问题**并附上原因 —— 否则一次拒答就会污染/中断整批评测。

```python
# Listing 2.14 Answer validation
def is_correct(prediction: str | None, answer: str) -> bool:
    """Check exact match between prediction and answer (case-insensitive)."""
    if prediction is None:
        return False
    return prediction.strip().lower() == answer.strip().lower()
```

> [!note] GAIA 的评判标准 = **exact match**（忽略大小写与首尾空白）。`prediction is None`（出错或拒答）→ 直接判 `False`。

```python
# Listing 2.15 Single problem evaluation
async def evaluate_gaia_single(problem: dict, model: str) -> dict:
    """Evaluate a single problem-model pair and return result."""
    try:
        output = await solve_problem(model, problem["Question"])
        return {
            "task_id": problem["task_id"],
            "model": model,
            "correct": is_correct(output.final_answer, problem["Final answer"]),
            "is_solvable": output.is_solvable,
            "prediction": output.final_answer,
            "answer": problem["Final answer"],
            "unsolvable_reason": output.unsolvable_reason,
        }
    except Exception as e:
        return {
            "task_id": problem["task_id"],
            "model": model,
            "correct": False,
            "is_solvable": None,
            "prediction": None,
            "answer": problem["Final answer"],
            "error": str(e),
        }
```

> [!tip] 为什么要记录这么多元数据（p50）
> 事后分析失败时能**区分两类失败**：**模型试了但答错** vs **模型自己认定不可解**。
> `unsolvable_reason` 字段可用来**归类模型缺的是什么能力** —— 这正是"下一步该给它加什么工具"的依据。

```python
# Listing 2.16 Running the full experiment
async def run_experiment(
    problems: list[dict],
    models: list[str],
) -> dict[str, list]:
    """Evaluate all models on all problems."""
    tasks = [
        evaluate_gaia_single(problem, model)
        for problem in problems
        for model in models
    ]
    all_results = await tqdm_asyncio.gather(*tasks)
    # Group results by model
    results = {model: [] for model in models}
    for result in all_results:
        results[result["model"]].append(result)
    return results
```

**Selecting models and running the experiment（p50-51）**

- 测 **4 个模型**，来自 2 家供应商、代表不同能力档位：
  | 供应商 | 模型 | 定位 |
  |---|---|---|
  | OpenAI | **gpt-5** | 旗舰 |
  | OpenAI | **gpt-5-mini** | 成本优化 |
  | Anthropic | **claude-sonnet-4-5** | 均衡性能 |
  | Anthropic | **claude-haiku-4-5** | 快速 + 经济 |
- 先用 **20 题子集**（`dataset.select(range(20))`）保持实验快速、低成本；**确认 pipeline 正确后再扩展到完整数据集**。

```python
# Listing 2.17 Model selection and execution
MODELS = [
    "gpt-5",
    "gpt-5-mini",
    "anthropic/claude-sonnet-4-5",
    ...
```

#### 2.4.3 Results and analysis: Why LLMs need tools（p51）

> [!info] 建议复习原书图表：第 51 页 - 表 2.1（Experiment results across models）
> | Model | Accuracy | Judged Solvable |
> |---|---|---|
> | **gpt-5** | **10/20 (50%)** | 11/20 (55%) |
> | **gpt-5-mini** | 4/20 (20%) | 8/20 (40%) |
> | claude-sonnet-4-5 | 3/20 (15%) | 4/20 (20%) |
> | claude-haiku-4-5 | 3/20 (15%) | 4/20 (20%) |
>
> 核心结论：**裸模型在最简单的 Level 1 上也只有 15%–50% 准确率**，且最强模型也只有一半；**"Judged Solvable" 普遍高于实际答对数**，说明模型**会高估自己能解的能力**（gpt-5 尝试了 11 题，只对 10 题）。

> [!note] 定义说明（p51）
> - **Accuracy** = 20 题中答对的比例。
> - **Judged Solvable** = 模型**尝试作答**（而非声明不可解）的题数。

> [!warning] ONLY FIVE PROBLEMS ARE TRULY SOLVABLE WITHOUT TOOLS（p51，本章最重要的一条结论）
> **这 20 题里只有 5 题真正能在没有外部工具的情况下解出**（答案可纯靠推理、或靠训练数据里可靠存在的知识得出）。
> → **任何无工具 LLM 的理论准确率上限 = 5/20 = 25%。**
> 但实测中模型**尝试的题数远多于 5、有时还能答对** —— 为什么？（原文在此设问，分析见下）

```python
# Listing 2.12 Provider-specific rate limiting
PROVIDER_SEMAPHORES = {
    "openai": asyncio.Semaphore(30),
    "anthropic": asyncio.Semaphore(10),
}
def get_provider(model: str) -> str:
    """Extract provider name from model string."""
    return "anthropic" if model.startswith("anthropic/") else "openai"
```

```python
# Listing 2.13 核心解题函数
async def solve_problem(model: str, question: str) -> GaiaOutput:
    """Solve a single problem and return structured output."""
    provider = get_provider(model)
    async with PROVIDER_SEMAPHORES[provider]:
        response = await acompletion(
            model=model,
            messages=[
                {"role": "system", "content": gaia_prompt},
                {"role": "user", "content": question},
            ],
            response_format=GaiaOutput,
            num_retries=2,
        )
    finish_reason = response.choices[0].finish_reason
    content = response.choices[0].message.content
    if finish_reason == "refusal" or content is None:
        return GaiaOutput(
            is_solvable=False,
            unsolvable_reason=f"Model refused to answer (finish_reason: {finish_reason})",
            final_answer=""
        )
    return GaiaOutput.model_validate_json(content)
```

| 实现要点 | 说明 |
|---|---|
| `async with` 获取/释放 semaphore | 自动释放，异常也安全 |
| `response_format=GaiaOutput` | 启用结构化输出 |
| `num_retries=2` | 自动处理瞬时失败 |
| **拒答处理** | 部分模型因安全策略会拒答，返回 **`finish_reason == "refusal"`**。**不抛异常，而是把它捕获成一个 unsolvable 问题并带上原因** |
| `GaiaOutput.model_validate_json(content)` | 把 JSON 字符串校验回 Pydantic 对象 |

**答案校验**：**GAIA 用 exact match（精确匹配）评测** —— 模型答案必须与 ground truth 完全一致（**忽略大小写与空白**）。

```python
# Listing 2.14 答案校验
def is_correct(prediction: str | None, answer: str) -> bool:
    """Check exact match between prediction and answer (case-insensitive)."""
    if prediction is None:
        return False
    return prediction.strip().lower() == answer.strip().lower()
```

```python
# Listing 2.15 单题评测
async def evaluate_gaia_single(problem: dict, model: str) -> dict:
    """Evaluate a single problem-model pair and return result."""
    try:
        output = await solve_problem(model, problem["Question"])
        return {
            "task_id": problem["task_id"],
            "model": model,
            "correct": is_correct(output.final_answer, problem["Final answer"]),
            "is_solvable": output.is_solvable,
            "prediction": output.final_answer,
            "answer": problem["Final answer"],
            "unsolvable_reason": output.unsolvable_reason,
        }
    except Exception as e:
        return {
            "task_id": problem["task_id"],
            "model": model,
            "correct": False,
            "is_solvable": None,
            "prediction": None,
            "answer": problem["Final answer"],
            "error": str(e),
        }
```

> [!note] 为什么要记录这些元数据
> 回头分析失败时，可以**区分两类失败**：模型**尝试了但答错** vs 模型**自己认定不可解**。
> **`unsolvable_reason` 字段能帮我们给"模型缺什么能力"分类**。

**跑全量实验**：

```python
# Listing 2.16 跑完整实验
async def run_experiment(
    problems: list[dict],
    models: list[str],
) -> dict[str, list]:
    """Evaluate all models on all problems."""
    tasks = [
        evaluate_gaia_single(problem, model)
        for problem in problems
        for model in models
    ]
    all_results = await tqdm_asyncio.gather(*tasks)
    # Group results by model
    results = {model: [] for model in models}
    for result in all_results:
        results[result["model"]].append(result)
    return results
```

| 要点 | 说明 |
|---|---|
| `tqdm_asyncio.gather` | 带**进度条**的并发执行 |
| 返回结构 | **按 model 分组**的结果字典 → 便于算每个模型的准确率、分析失败模式 |

```python
# Listing 2.17 选模型并执行
MODELS = [
    "gpt-5",
    "gpt-5-mini",
    "anthropic/claude-sonnet-4-5",
    "anthropic/claude-haiku-4-5"
]
subset = level1_problems.select(range(20))
results = await run_experiment(subset, MODELS)
```

- 四个模型代表两个 provider 的不同能力档：OpenAI 的 **GPT-5（旗舰）** 与 **GPT-5-mini（成本优化）**；Anthropic 的 **claude-sonnet-4-5（均衡）** 与 **claude-haiku-4-5（快速经济）**。
- **先只用 20 题子集**做快速、低成本的验证（`dataset.select(range(20))` 取前 20 题），pipeline 确认无误后再扩到全量。

### 2.5 Summary（p53）

> [!note] 本章五条结论
> 1. **起步阶段 Closed LLM 有实际优势**：开箱即用的 tool calling / structured output、稳定的 API（让开发者专注 agent 逻辑）、复杂推理任务的顶级性能；**Open LLM 在后期为成本优化而变得相关**。
> 2. **LiteLLM 提供跨供应商统一接口**，在快速演进的格局中实现模型灵活性。关键 API 模式：**对话管理、Pydantic 结构化输出、带限流的异步调用**。
> 3. **System prompt 定义 agent 行为**：产品身份、输出格式、行为边界、知识边界。对 agent 而言，prompt 应强调**自主行动与策略性工具使用**，**而不是请求许可**。
> 4. **GAIA 揭示：无工具时即便强 LLM 也只解得出 25% 的"简单"题；75% 的题需要 web search / 读文件等外部能力** —— 这正是 Ch3 聚焦 tools 的动机。
> 5. 恰当 prompting 下模型有**合理的局限自知之明**，但**训练数据知识对精确/当前/可验证的答案不可靠** → **agent 需要工具访问权威来源**。

> [!question] Ch2 自测
> 1. 起步为什么建议 Closed LLM？三条理由分别是什么？Open LLM 在什么阶段才值得考虑？
> 2. 做 agent 必需的三种 LLM 能力是什么？为什么"长上下文"既是刚需又不是越大越好？
> 3. `temperature` 的取值范围与两类任务的推荐区间？
> 4. 为什么 LLM API 无状态就必须手工管理 `messages`？这对 Ch6 意味着什么？
> 5. Listing 2.9 里 semaphore / `num_retries` / `return_exceptions` 各自解决什么问题？100 个 task 时实际并发是多少？
> 6. Claude system prompt 的四个角色分别是什么？为什么"定义不该做什么"在 agent 里尤其重要？
> 7. Agent prompt 与 chatbot prompt 的第一原则差异是什么？"trigger patterns"和"negative guides"各举一例。
> 8. GAIA Level 1/2/3 的判定标准？本章实验用哪一级、多少题、哪四个模型？
> 9. 表 2.1 中 gpt-5 的 Accuracy 与 Judged Solvable 各是多少？为什么"理论上限 25%"却出现了 50%？
> 10. 表 2.2 中缺失能力的计数之和为什么大于 15？

---

## 3 Enabling actions: Tool use（p55）

> [!abstract] 本章主线
> LLM 无法自己访问外部数据或与外部系统交互，必须靠 **tools** + **"能选择并使用工具"的能力**。
> 本章四件事：**为什么需要工具 → 工具调用与执行机制 → 构建并集成自定义工具 → [[MCP]] 标准化**。

本章覆盖（p55）：
- LLM limitations and why they need tools
- Tool calling and execution
- Building and integrating custom tools
- [[MCP]] (Model Context Protocol) for tool standardization

> [!info] 建议复习原书图表：第 55 页 - 图 3.1（Book structure overview - Chapter 3 in focus）
> 核心结论：Ch3 在全书中的位置是"**给大脑接上第一只手**" —— 后面所有能力都建立在"能调工具"之上。

> [!info] 建议复习原书图表：第 56 页 - 图 3.2（工具使用的数据流）
> 五步流程：给 LLM 的 context 中包含**可用工具及其用法信息（图中标为 `tool_info`）** →
> **(1)** LLM 判断需要工具 → **(2)** 执行工具 → **(3)** 结果加入 LLM 的 context →
> **(4)** LLM 判定无需再用工具、可直接生成最终答案则输出该响应 → **(5)** 该响应**既加入 context 又返回给用户**。
> 核心结论：**`tool_info` 是 context 的一部分**（呼应 2.3.2 "TOOL INFORMATION IS ALSO PART OF THE PROMPT"），且**工具结果必须回填 context 才能驱动下一步决策**。

### 3.1 LLM tools（p56）

**LLM 的三类固有局限**（原文分类，必背）：

| 局限 | 英文 | 表现 | 典型任务 |
|---|---|---|---|
| **时间性** | temporal | 无法访问训练数据之外的信息，无法取实时变化的数据 | 近期事件、实时行情 |
| **交互性** | interaction | 无法直接影响外部世界 —— **能生成描述动作的文本，但不能真的订机票、发邮件、控制设备** | 订酒店、发邮件、控设备 |
| **功能性** | functional | 在专门领域上能力不足：精确计算、代码执行、媒体生成**超出纯文本预测能可靠完成的范围** | 计算、执行代码、格式转换 |

#### 3.1.1 Why do we need LLM tools?（p57）

三类工具对应解决三类限制：

| 工具类型 | 解决的限制 | 例子 | 作用机制 |
|---|---|---|---|
| **Information-augmenting tools**（信息增强型） | temporal | 网页搜索引擎；**领域专用检索系统**（arXiv、自定义数据库）；天气/股价等**实时 API**；查询公司仓库的**内部知识系统** | 注入最新知识进 agent 的 context，产出 **Tool Results**，**把 LLM 的感知扩展到训练 cutoff 之外** |
| **Action-executing tools**（动作执行型） | interaction | 酒店/机票**预订系统**；邮件与日历的**通信工具**；文档生成的**自动化工具**；**IoT 控制器** | 触发 **Actions** 并收回 **Observations**，**与环境形成反馈回路** |
| **Domain-specialized tools**（领域专用型） | functional | **计算器、代码解释器、格式转换器、图像生成器、语音合成引擎** | 实现 **hybrid problem-solving**：**LLM 的推理 + 专业领域里可靠的执行**相结合 |

#### 3.1.2 Types of LLM tools（p57）

按"谁造的"分为两类：

| 类别 | 定义 | 例子 | 优点 | 代价/风险 |
|---|---|---|---|---|
| **Custom tools**（自定义工具） | 由开发者**开发或改造**以适配特定环境 | 与公司内部系统集成的 API；专用数据分析脚本 | **可完全按项目需求定制** | **开发、维护、安全的责任全在开发者** —— bug 与安全问题由开发者负责 |
| **Non-custom Tools**（非自定义/供应商预置） | 由 LLM 供应商**预定义并直接提供** | **OpenAI 的 web search**、**Anthropic 的 web search tool** | **零开发工作即可使用**；**供应商负责稳定性与性能** | **不易修改或扩展**；**供应商可自行更改或下架** |

> [!note] 供应商内置工具在持续扩充（p57）
> - **OpenAI**：通过 **Assistants API** 提供 **code interpreter、file search、web browsing**
> - **Anthropic**：提供 **computer use** 与 **web search** 工具
> - **Google Gemini**：提供 **code execution** 与 **Google Search** 集成
>
> 这些工具是 **production-ready、经过充分打磨的**；可用清单见各 LLM 供应商官方文档。

> [!question] 既然供应商内置工具越来越全，"为什么还要自己造工具？"
> 本书**聚焦 custom tools** 的两条理由：
> 1. **调试 agent 失败必须理解工具内部工作原理**。结果不对时要能区分问题出在**工具实现**、**LLM 的工具选择**、还是**结果处理方式** —— **内置工具是黑盒，会遮蔽这些细节**。
> 2. **真实世界的 agent 常常需要供应商不提供的专用能力**：查公司内部数据库、集成私有 API、实现领域专用逻辑。
>
> 但供应商工具也有位置：**快速原型**、或**内置工具恰好满足需求**时用它是合理的。**亲手造过工具，才能判断何时该造、何时该用现成的。**

### 3.2 How LLMs use tools（p58）

> [!tip] 一个好用的隐喻（p58，记忆锚点）
> 把 LLM 想成**被锁在一个没有任何工具的房间里的智者**：它从无数文本中学到了海量知识，但**只能通过从门缝递纸条来交流**。它**不知道外面有什么工具、它们怎么工作、怎么直接用**。
> → **我们**做的，就是递一张纸条进去，说明**有哪些工具、每个工具如何工作、要完成什么任务**。这张纸条 = **tool definition**。

**tool definition（工具定义）** = 一个结构化描述，告诉 LLM：**哪些工具（functions/APIs/actions）可用、它们期望什么参数、它们做什么**。

LLM 收到后**纯粹通过文本生成**来推理"哪个工具适合、怎么用"；决定后就生成一个 **tool call** —— 一个包含**工具名 + 调用所需参数**的结构化输出；然后这个 tool call 被交给**外部执行器（external executor）**去真跑。

> [!warning] 关键认知：**LLM 从不自己执行工具**（p59）
> LLM 只生成"**应该调哪个工具、传什么参数**"的**文本规约**。
> **真正执行工具的是 LLM 应用/agent（host system）**。
> → LLM 是**用户请求与可用工具之间的中介（mediator）**；工具执行完**结果返回给 LLM**，由它解释输出并继续对话，最终响应中**融入该结果**。

#### 3.2.1 How tool calling works（p58）

> [!info] 建议复习原书图表：第 60 页 - 图 3.3（Key steps in tool calling）
> 来源：https://platform.openai.com/docs/guides/function-calling?api-mode=responses
> 核心结论：**工具调用是"定义 → 送达 → LLM 选择 → 宿主执行 → 结果回填"的闭环**，其中**执行环节在 LLM 之外**，这是理解一切 agent 框架的基础。

**启用 tool calling 必须做的五步（p61）**

| 步骤 | 内容 |
|---|---|
| **1** | **定义提供给 LLM 的 tool definitions** |
| **2** | **定义真正的工具（实现）** |
| **3** | 把**要执行的任务** + 第 1 步的 **tool definitions** 一起交给 LLM |
| **4** | 构建**能根据 LLM 生成的 tool calls 去执行工具**的系统 |
| **5** | 把**执行结果反映回 LLM 的 context** |

**STEP 1: SPECIFY TOOL DEFINITIONS（p61）—— 从外到内看一个 calculator 工具定义**

- 最外层：`"type": "function"` 表示这是一个**可调用的工具**。
- 内部 `function` 对象有**三个必要组件**：

| 组件 | 作用 | 本例取值 |
|---|---|---|
| `name` | LLM 用来调用它的**标识符** | `"calculator"` |
| `description` | **何时以及为何**要用这个工具 | `"Perform basic arithmetic operations."` |
| `parameters` | 工具所需**输入**的规约 | JSON Schema |

- `parameters` 遵循 **JSON Schema** 格式。calculator 需要三个输入：`operator`（通过 **enum 约束**限定为 `add`/`subtract`/`multiply`/`divide`）、`first_number`、`second_number`。
- **`required` 字段确保 LLM 总是提供全部必需输入**。

```python
# Listing 3.1 Calculator tool definition schema
calculator_tool_definition = {
    "type": "function",
    "function": {
        "name": "calculator",
        "description": "Perform basic arithmetic operations.",
        "parameters": {
            "type": "object",
            "properties": {
                "operator": {
                    "type": "string",
                    "description": "Arithmetic operation to perform",
                    "enum": ["add", "subtract", "multiply", "divide"]
                },
                "first_number": {
                    "type": "number",
                    "description": "First number for the calculation"
                },
                "second_number": {
                    "type": "number",
                    "description": "Second number for the calculation"
                }
            },
            "required": ["operator", "first_number", "second_number"],
        }
    }
}
```

**STEP 2: SET UP THE TOOL（p62）**

```python
# Listing 3.2 Calculator function implementation
def calculator(operator: str, first_number: float, second_number: float):
    if operator == 'add':
        return first_number + second_number
    elif operator == 'subtract':
        return first_number - second_number
    elif operator == 'multiply':
        return first_number * second_number
    elif operator == 'divide':
        if second_number == 0:
            raise ValueError("Cannot divide by zero")
        return first_number / second_number
    else:
        raise ValueError(f"Unsupported operator: {operator}")
```

> [!note] 定义与实现必须**匹配**（p62）
> Python 函数 `calculator()` 的签名要与 Step 1 给的 input schema 对齐；运行时**根据 LLM 生成的函数名和参数**去调用正确的函数。

**STEP 3: EXECUTING THE TOOL CALLING（p63）**

对照两个 query：**"What's the capital of South Korea?"** 与 **"What is 1234 x 5678?"**

```python
# Listing 3.3 Tool calling execution example
tools = [calculator_tool_definition]
response_without_tool = completion(
    model='gpt-5-mini',
    messages=[{"role": "user",
              "content": "What is the capital of South Korea?"}],
    tools=tools
)
print(response_without_tool.choices[0].message.content)
print(response_without_tool.choices[0].message.tool_calls)

response_with_tool = completion(
    model='gpt-5-mini',
    messages=[{"role": "user", "content": "What is 1234 x 5678?"}],
    tools=tools
)
print(response_with_tool.choices[0].message.content)
print(response_with_tool.choices[0].message.tool_calls)
```

输出：

```
# Capital question doesn't need tool call
The capital of South Korea is Seoul.
None
# Multiplication question needs tool call
None
[ChatCompletionMessageFunctionToolCall(id='call_viaOEiQJ5VEB9YvKl95qlDjM',
function=Function(arguments='{"operator":"multiply","first_number":1234,"second_n
name='calculator'), type='function')]
```

> [!note] 观察要点（p64）：**两个字段互斥，这是判断"要不要走工具"的开关**
> | 场景 | `content` | `tool_calls` |
> |---|---|---|
> | 首都问题（训练数据里有） | `"The capital of South Korea is Seoul"` | **`None`** |
> | 乘法问题（需要计算辅助） | **`None`** | 带 `operator="multiply"`、`first_number=1234`、`second_number=5678` 的 tool call |
>
> → **LLM 能辨别"何时需要工具" vs "何时可直接凭知识作答"**（selective behavior）。

**STEP 4: RUNNING THE TOOL（p65）**

```python
# Listing 3.4 Extract and execute tool from response
ai_message = response_with_tool.choices[0].message
if ai_message.tool_calls:
    for tool_call in ai_message.tool_calls:
        function_name = tool_call.function.name
        function_args = json.loads(tool_call.function.arguments)
        if function_name == "calculator":
            result = calculator(**function_args)
```

> [!warning] LLM 不能跑任何代码 —— **执行由我们（host system）完成**（p65）
> 从 tool call 中取出 **`function_name`** 与 **`function_args`**（注意：arguments 是 **JSON 字符串**，需 `json.loads`）；匹配到 `calculator` 就把 LLM 生成的参数传进去执行。

**STEP 5: FEEDING RESULTS BACK TO THE LLM（p65）**

```python
# Listing 3.5 Feed tool results back to LLM
#A Append AI's message with tool calls to conversation history
#B Extract tool call details and execute the calculator function
#C Add tool execution result to messages with tool role
ai_message = response_with_tool.choices[0].message
messages.append({                      #A
    "role": "assistant",               #A
    "content": ai_message.content,     #A
    "tool_calls": ai_message.tool_calls #A
})
if ai_message.tool_calls:
    for tool_call in ai_message.tool_calls:
        function_name = tool_call.function.name              #B
        function_args = json.loads(tool_call.function.arguments)  #B
        if function_name == "calculator":
            result = calculator(**function_args)             #B
        messages.append({                    #C
            "role": "tool",                  #C
            "tool_call_id": tool_call.id,    #C
            "content": str(result)           #C
        })
final_response = completion(
    model='gpt-5-mini',
    messages=messages
)
print("Messages: ", messages)
print("Final Answer:", final_response.choices[0].message.content)
```

> [!note] 回填的三条硬规则（p65-66，Ch4/Ch5 会反复用到）
> 1. **先把 assistant 的 tool-call 消息追加进历史**（含 `content` 与 `tool_calls`）—— 缺了它，后面的 tool 消息就没有归属。
> 2. **工具结果用 `role: "tool"` 的新消息追加**，并带上 **`tool_call_id`**（与 tool call 的 `id` 对应）。
> 3. `content` 用 **`str(result)`** —— 工具结果**必须是字符串**才能进消息。
> 然后把更新后的 context 再传给 LLM，生成最终响应。

**挑战二：健壮地处理错误（HANDLING ERRORS ROBUSTLY）**

生产环境下，真实工具必须能：

- **优雅处理网络超时**
- **用合适的退避策略管理 API 速率限制**
- **应对服务中断**
- **在发请求前校验输入**
- **提供有意义的错误消息**，帮助 LLM（并最终帮助用户）理解到底哪里出错

> [!note] 数量级的现实（原文给出）
> **实现健壮的错误处理所需的代码，往往比核心功能本身还多。**
> 一个简单的 web 搜索函数可能 **10 行**；但带**完善的错误处理、重试、日志**的生产级版本，**轻而易举就是 50 行以上**。

**挑战三：团队间重复劳动（DUPLICATED EFFORTS ACROSS TEAMS）**

- 市场团队要 web 搜索工具做内容生成 agent；客服团队要 web 搜索做 FAQ bot；研究团队要为分析流水线要 web 搜索。
- **没有共享工具的标准方式 → 每个团队各造一份**：各自独立解决同样的问题、犯相似的错误、维护各自的 codebase。
- **从组织视角看，这种重复浪费了大量工程资源**——同一个工具可能以三四个略有不同的版本存在于公司内。

**挑战四：代码复用比看起来难（CODE REUSE IS HARDER THAN IT LOOKS）**

你可能会想：一个团队造、其他团队复用不就行了？**实践中这很少能顺利工作**，原因是：

| 不一致的维度 | 表现 |
|---|---|
| 工具定义结构 | 有的用 dict，有的用 Pydantic 模型 |
| 执行模式 | 同步 / 异步实现混杂 |
| 返回格式 | 不一致 |
| 文档质量 | 差异巨大 |

> 结果是：**采用别的团队的工具，你花在"适配到自己 codebase"上的时间，常常比自己从零造一个还多。**依赖冲突、接口对不上、代码中内嵌的假设不适用于你的用例——**集成的摩擦往往超过复用的收益**。

**挑战五：持续的维护负担（ONGOING MAINTENANCE BURDEN）**

- 造工具不是一次性工作：**API 会演进，工具必须跟着演进**。服务会**废弃端点、改变响应格式、引入新的必填参数**；依赖里的安全漏洞需要更新；用户会提新功能、报你没预料到的边缘案例。
- **维护一两个工具还行**，但 agent 通常需要**很多**工具：web 搜索、文件操作、数据库查询、邮件、日历、领域集成……**每个工具都变成一份维护责任。随着工具集合增长，累积的维护负担变得可观。**

> [!note] 标准化的必要性（THE NEED FOR STANDARDIZATION，承上启下）
> 这些挑战并非 LLM 工具独有。**软件行业以前就用标准化解决过同类问题**：**REST API** 标准化了 web 服务如何通信；**包管理器**标准化了代码如何共享与版本化；**容器化**标准化了应用如何部署。
> **LLM 工具生态需要类似的标准化**：一种通用的方式来**定义工具、跨项目共享工具、并且无论你用哪家 LLM provider 都能集成**。
> **这正是 MCP（Model Context Protocol）提供的东西。**

#### 3.2.2 How can an LLM choose tools（p67）

**答案在于训练**：LLM 在训练时接触过**包含"工具定义 + 相应工具调用"配对**的数据集。

例：请求 "Please set the living room blinds to 75% openness"，训练数据显示模型应该调用 `set_blind_openness`，参数为 `room='living room'`、`openness_percentage=75`。

**通过这类样例，模型发展出四种能力**（原文编号）：

1. **根据用户请求识别何时需要工具**
2. **从可用选项中选择合适的工具**
3. **从用户输入中抽取正确的参数值**
4. **按期望的结构格式化 tool call**

> [!note] 与常规能力学习的同与异
> 相同：都是在大量数据上通过**模式识别**学会的。
> 不同：**tool calling 要求模型输出结构化数据（函数名 + 参数），而不是自由文本。**

> [!info] 想看训练数据长什么样？
> HuggingFace 上的 **NousResearch 的 `hermes-function-calling-v1`**（`https://huggingface.co/datasets/NousResearch/hermes-function-calling-v1`）包含用于训练模型做 function calling 的**工具定义与对应 tool call** 的样例。

#### 3.2.3 Guidelines for effective tool calling（p68）

> [!note] 总原则（改编自 OpenAI 官方 function calling 文档）
> 要让 LLM 可靠调用工具，schema 必须把 **when（何时用）/ what（做什么）/ how（怎么用）**讲得**极其清楚**。
> 判据（很好的经验法则）：**如果一个实习生只看 schema 就能理解并使用这个工具，那 LLM 也可以。**

**① CLEAR AND EXPLICIT FUNCTION DEFINITIONS**

```json
// Listing 3.6 Anti-pattern: vague tool definition
{
  "name": "book",
  "description": "Book something",
  "parameters": {
    "type": "object",
    "properties": { "when": { "type": "string" } }
  }
}
```

> [!warning] 这个坏例子错在三处：① 隐藏了动作对象（"book what?"）② **省略了 required 字段** ③ **时间格式未指定** → 模型**无法推断哪些输入是必需的、该怎样格式化**。

```json
// Listing 3.7 Improved: explicit tool definition
{
  "name": "reserve_table",
  "description": "Create a restaurant table reservation.",
  "parameters": {
    "type": "object",
    "properties": {
      "restaurant_id": {
        "type": "string",
        "description": "Internal ID, e.g., rst_123"
      },
      "datetime": {
        "type": "string",
        "format": "date-time",
        "description": "ISO-8601 in the user's local time"
      },
      "party_size": {
        "type": "integer",
        "minimum": 1,
        "maximum": 20
      },
      "notes": {
        "type": "string",
        "description": "Allergies, occasion, etc. Optional."
      }
    },
    "required": ["restaurant_id", "datetime", "party_size"],
  }
}
```

改进要点：**name/description 直陈意图** → **区分 required 与 optional** → **用 format（`date-time`）、minimum/maximum 约束格式与范围使输入可预测** → **定义显式 error codes 让模型能一致地上报或处理**。

**② APPLY SOFTWARE ENGINEERING BEST PRACTICES**

```json
// Listing 3.8 Anti-pattern: conflicting parameters
{
  "name": "toggle_light",
  "parameters": {
    "type": "object",
    "properties": {
      "on":  { "type": "boolean" },
      "off": { "type": "boolean" }
    }
  }
}
```

> [!warning] 坏在哪：模型可以产出**不可能的组合**（`on=true` 且 `off=true`）。这种歧义**迫使你加额外的 prompt 逻辑**，并**提高调用失败率**。

```json
// Listing 3.9 Improved: single enum parameter
{
  "name": "toggle_light",
  "description": "Control the light state",
  "parameters": {
    "type": "object",
    "properties": {
      "state": {
        "type": "string",
        "enum": ["on", "off"],
        "description": "The desired state of the light"
      }
    },
    "required": ["state"],
  }
}
```

改进要点：**用单个 enum 建模状态，消除矛盾** → **通过范围检查实现确定性的早期拒绝** → **给出能清晰映射到恢复策略（重试/引导用户/fallback）的具体 error codes**。

**③ REDUCE MODEL LOAD AND USE CODE EFFECTIVELY（p71）**

> [!note] 原则：**不要让模型重复提供你已经有的标识符**。让**代码记住上下文**，让**模型专注决策本身**。

```json
// Listing 3.10 Anti-pattern: model-supplied identifiers
{
  "name": "submit_refund",
  "parameters": {
    "type": "object",
    "required": ["order_id", "reason"],
    "properties": {
      "order_id": { "type": "string", "description": "The order ID to refund" },
      "reason":   { "type": "string", "description": "Reason for the refund" }
    }
  }
}
```

```json
// Listing 3.11 Improved: decision-only parameters
{
  "name": "submit_refund",
  "parameters": {
    "type": "object",
    "required": ["reason"],
    "properties": {
      "reason": { "type": "string" }
    }
  }
}
```

> [!note] 改进效果（p72）
> 模型**只提供决策输入（`reason`）**，正确的 `order_id` **由调用代码从 context 注入** → **降低退错订单的概率、降低 prompt 成本、提高多轮工作流中的成功率**。
>
> 原文对 **"drift"** 的定义：当对话前面出现过**多个看起来相似的 ID** 时，**模型在跨轮次中回忆错标识符**。
> ⚠️ 原文在此处说 **"chapter 6 returns to this when we discuss session state"** —— 但 Ch6 讨论的是 Session/State 与记忆管理；**是否专门回扣 identifier drift 需自行核对原书 Ch6**（交叉引用可能有误）。

**④ LIMIT THE NUMBER OF FUNCTIONS（p72）**

> [!warning] 硬数字：**工具数量保持在 20 个以下**（as a general guideline）。
> 工具太多会导致**选择错误**。若任务确实需要很多工具或复杂逻辑 → 考虑**微调模型**以提升 Tool Calling 精度。
> （Ch8/Ch9 的 Skills 与多 Agent 拆分，本质上都是在绕开这个"20 个工具"上限。）

### 3.3 Building tools and tool definitions for LLMs（p72）

> [!tip] 本节目标：从零造一个**真实可用**的工具 —— **web search**（研究型 agent 最基础的能力之一），体验"造一个生产级工具到底要做什么"。

#### 3.3.1 Implementing a web search tool（p72）

**为什么选 Tavily**（而非 Google Search API / Bing API）：**它为 LLM 做了优化，返回的结果更容易处理**。

| 事项 | 内容 |
|---|---|
| 注册 | https://www.tavily.com/ |
| 取 API key | https://app.tavily.com/home |
| 免费额度 | **每月最多 1,000 次免费 API 调用** |
| 安装 | `uv add tavily-python` |

`.env` 中存 API key：`TAVILY_API_KEY=<Your Tavily API KEY>`

**STARTING SIMPLE（p73）** —— 先写最小实现，只验证"能连上 API 并拿到结果"。

```python
# Listing 3.12 Basic web search function using Tavily
import os
from tavily import TavilyClient
from dotenv import load_dotenv
load_dotenv()
tavily_client = TavilyClient(os.getenv("TAVILY_API_KEY"))

def search_web(query: str, max_results: int = 2) -> list:
    response = tavily_client.search(query, max_results=max_results)
    return response.get("results")
```

```python
# Listing 3.13 Testing the web search function
search_web("Kipchoge's marathon world record")
```

> [!note] `max_results` 默认设为 **2** 的原因：**保持响应简洁 + 降低 API 成本**（开发期）。

实测返回（p74，每条结果含 **title / url / content snippet / score**）：

```python
[
  {
    'title': 'Eliud Kipchoge - Wikipedia',
    'url': 'https://en.wikipedia.org/wiki/Eliud_Kipchoge',
    'content': 'Eliud Kipchoge is a Kenyan long-distance runner who competes in the '
               'marathon and formerly specialized in the 5000 metres. Kipchoge is the 2016 '
               'and 2020 Olympic marathon champion, and was the world record holder in the '
               'marathon from 2018 to 2023, until that record was broken by Kelvin Kiptum '
               'at the 2023 Chicago Marathon. Kipchoge has run 4 of the 10 fastest '
               'marathons in history... Personal bests Marathon: 2:01:09 (Berlin 2022)...',
    'score': 0.92125154,
    'raw_content': None
  },
  {
    'title': 'Eliud Kipchoge breaks two-hour marathon mark by 20 seconds',
    'url': 'https://www.bbc.co.uk/sport/athletics/50025543',
    'content': 'Eliud Kipchoge has become the first athlete to run a marathon in under two '
               'hours, beating the mark by 20 seconds. The Olympic champion - who holds the '
               'official marathon world record of 2:01:39, set in Berlin, Germany in 2018 - '
               'missed out by 25 seconds in a previous attempt at the Italian Grand Prix '
               'circuit at Monza in 2017...',
    'score': 0.9014448,
    'raw_content': None
  }
]
```

> [!warning] 原文数据矛盾（显式标注，勿自行圆过去）
> 正文（p73）写"从这些 snippet 可以看出他的 official marathon best time 是 **2:01:09 (Berlin 2022)**"（来自 Wikipedia 片段）；
> 但同一批结果里 **BBC 片段写的是 "official marathon world record of 2:01:39, set in Berlin, Germany in 2018"**。
> **两个 snippet 对"官方纪录"给出的数字（2:01:09 vs 2:01:39）和年份（2022 vs 2018）都不一致**，原文未加说明。复习时知道即可；这正说明"**搜索结果必须回填给 LLM 去综合判别**"的必要性。

**ADDING SEARCH OPTIONS（p74）**

```python
# Listing 3.14 Web search function with additional options
def search_web(
    query: str,
    max_results: int = 2,
    topic: str = "general",
    time_range: str | None = None,
    country: str | None = None,
) -> list:
    response = tavily_client.search(
        query,
        max_results=max_results,
        topic=topic,
        time_range=time_range,
        country=country,
    )
    return response.get("results")
```

| 新增参数 | 取值与作用 |
|---|---|
| **`topic`** | `"general"`（广泛网页搜索）/ `"news"`（近期文章）/ `"finance"`（金融信息） |
| **`time_range`** | 按**时效性**过滤，用户需要当前信息而非历史内容时有用 |
| **`country`** | 限定**国家/地区**结果 |

> [!warning] 参数暴露的"复杂度守恒"（p75，很重要的工程权衡）
> Tavily API 支持**近 20 个参数**（按域名过滤 include/exclude、**搜索深度 basic vs advanced**、是否含图片、是否取 raw HTML 等）。
> **暴露的参数越多 → 工具定义越复杂 → LLM 越难正确使用。**
> 每个参数都需要理解其用途、合法取值、以及与其他参数的相互作用。

**HANDLING ERRORS GRACEFULLY（p75）**

真实故障场景：**无效 API key → 401**；**超出月度用量 → 429**；网络问题 → **连接超时**；API 返回**畸形数据**；服务**暂时不可用**。

```python
# Listing 3.15 Web search function with error handling
def search_web(
    query: str,
    max_results: int = 5,
    topic: str = "general",
    time_range: str | None = None,
) -> list | str:
    try:
        response = tavily_client.search(
            query,
            max_results=max_results,
            topic=topic,
            time_range=time_range,
        )
        return response.get("results")
    except Exception as e:
        return f"Error: Search failed - {e}"
```

> [!note] 最小方案的设计意图（p75）
> `try-except` 捕获**所有异常**并**返回错误字符串**（不再抛异常）；返回类型变为 **`list | str`**。
> → **简单，且保证搜索失败时 agent 仍能继续运行**（把错误信息当作观察结果喂回去，让 LLM 自己决定下一步）。

> [!warning] 生产环境要区分错误类型（p76）
> catch-all 把**所有错误一视同仁**，但生产中**不同错误需要不同响应**：
> | 错误 | 合理响应 |
> |---|---|
> | **401 认证错误** | 可能是配置问题，需要**人工介入** |
> | **429 限流** | 适合**自动重试 + backoff** |
> | **超时** | 可用**更简单的 query** 重试 |
> | 网络错误 vs API 错误 | 处理方式不同 |
>
> 原文承认：就学习目的而言这个简单处理够了，但**健壮的错误处理是工具开发的又一个维度，远不止"调个 API"**。

#### 3.3.2 Converting to tool definitions（p76）

> [!tip] 为什么要自动生成 schema
> 手写 schema 在小函数上没问题，但**开发中函数会频繁变更、变复杂 → 手工更新易错且低效**。
> → 用工具函数**自动把 Python 函数转成 tool definition**。

要提取的三样东西：**函数名、docstring、参数细节** —— Python 用 **`inspect` 模块**完成。

```python
# Listing 3.16 Extract tool metadata using inspect
import inspect

def example_tool(input_1: str, input_2: int = 1):
    """docstring for example_tool"""
    return

print(f"function name: {example_tool.__name__}")
print(f"function docstring: {example_tool.__doc__}")
print(f"function signature: {inspect.signature(example_tool)}")
```

输出：
```
function name: example_tool
function docstring: docstring for example_tool
function signature: (input_1: str, input_2: int = 1)
```

> [!note] 三个提取来源
> - **`__name__`** → 函数名
> - **`__doc__`** → description
> - **`inspect.signature`** → 参数类型 + **是否有默认值（决定是否 required）**
>
> 上例：`input_1` 是 **required string**；`input_2` 是 **optional integer，默认值 1**。

```python
# Listing 3.17 Function to tool schema converter
def function_to_input_schema(func) -> dict:
    type_map = {
        str: "string",
        int: "integer",
        float: "number",
        bool: "boolean",
        list: "array",
        dict: "object",
        type(None): "null",
    }
    try:
        signature = inspect.signature(func)                    #A
    except ValueError as e:
        raise ValueError(
            f"Failed to get signature for function {func.__name__}: {str(e)}"
        )
    parameters = {}
    for param in signature.parameters.values():
        try:
            param_type = type_map.get(param.annotation, "string")   #B
        except KeyError as e:
            raise KeyError(
                f"Unknown type annotation {param.annotation} for parameter {param.name}: {str(e)}"
            )
        parameters[param.name] = {"type": param_type}          #B
    required = [                                               #C
        param.name                                             #C
        for param in signature.parameters.values()             #C
        if param.default == inspect._empty                     #C
    ]
    return {
        "type": "object",
        "properties": parameters,
        "required": required,
    }
```

> [!note] 三个注释点的含义（p78 原文给出）
> - **#A** 用 `inspect` 模块提取函数签名
> - **#B** 把 Python 类型映射为 JSON Schema 类型，**未知类型默认 `"string"`**
> - **#C** **没有默认值的参数标记为 required**

```python
# Listing 3.18 Function to tool schema converter
def format_tool_definition(name: str, description: str, parameters: dict) -> dict:
    return {
        "type": "function",
        "function": {
            "name": name,
            "description": description,
            "parameters": parameters,
        },
    }

def function_to_tool_definition(func) -> dict:
    return format_tool_definition(
        func.__name__,
        func.__doc__ or "",
        function_to_input_schema(func)
    )

function_to_tool_definition(search_web)
```

> [!warning] 两个值得注意的实现细节
> 1. **`func.__doc__ or ""`** —— 函数**没有 docstring 时 description 为空字符串**。这非常危险：**空 description = LLM 不知道何时该用这个工具**（呼应 2.3.2 与 3.2.3）。**写工具函数时 docstring 就是给 LLM 看的说明，必须认真写。**
> 2. `type_map` 用 **`param.annotation`** 直接查表 —— 对 **`Optional[str]` / `str | None`** 这类**复合注解**会查不到而**退化为 `"string"`**，且**参数描述（description）不会被自动提取**（Listing 3.17 只写了 `{"type": param_type}`）。这是本书教学版实现的简化之处；Ch4 的 `FunctionTool` 会做更完整处理。

```python
# 实际输出（p80，注意与 p79 的注释版不同）
search_tool_definition = function_to_tool_definition(search_web)
print(search_tool_definition)
{'type': 'function', 'function': {'name': 'search_web', 'description': 'Search '
 'the web for the given query.', 'parameters': {'type': 'object', 'properties': '
 {'query': {'type': 'string'}, 'max_results': {'type': 'integer'}, 'topic': '
 {'type': 'string'}, 'time_range': {'type': 'string'}}, 'required': ['query']}}}
```

> [!warning] 原文前后不一致（显式标注）
> **p79 的注释版输出**只含 `{'query': {'type': 'string'}}`（**只有 1 个参数**）；
> **p80 的实际输出**含 **`query` / `max_results` / `topic` / `time_range` 四个参数**。
> 差异来源：前者对应 Listing 3.12 的**最简版** `search_web(query, max_results=2)`，后者对应 Listing 3.15 的**四参数版**。
> **两处都没有 `description` 字段** —— 再次印证 Listing 3.17 **不提取参数描述**。
> 注意：四参数版里 `max_results: int = 5` 有默认值 → **不在 `required` 中**，`required` 只有 `['query']`，符合 #C 规则。

#### 3.3.3 End-to-end tool execution（p80）

需要两个组件：**① 根据 LLM 输出执行工具的函数；② 管理 LLM 与工具对话的控制循环**。

```python
# Listing 3.19 Tool execution utility function
def tool_execution(tool_box, tool_call):
    function_name = tool_call.function.name
    function_args = json.loads(tool_call.function.arguments)
    tool_result = tool_box[function_name](**function_args)
    return tool_result
```

> [!note] toolbox 模式（p80）
> **`tool_box` = 工具名 → 函数 的字典**。执行流程：从 LLM 响应中取**工具名 + 参数** → 在 toolbox 里查到对应函数 → 用解析出的参数调用。
> **只要注册进 toolbox，这个简单模式对任何工具都适用。**

**控制循环的六步（p81，Ch4 正式 Agent 循环的雏形）**

1. LLM 收到 **system prompt + 用户问题 + 可用工具定义**。
2. 若 LLM 判定需要外部信息 → 生成 **tool call**。
3. 把**含 tool call 的 assistant 消息**追加进对话历史。
4. **执行工具**，把结果作为 **`"tool"` 消息**追加。
5. 循环继续，把**更新后的对话**再发给 LLM。
6. 当 LLM 信息已足够 → 返回**不带 tool calls** 的响应 → **退出循环**。

```python
# Listing 3.20 Simple agent loop for tool execution
from litellm import completion

def simple_agent_loop(system_prompt, question):
    tools = [search_web]
    tool_box = {tool.__name__: tool for tool in tools}
    tool_definitions = [function_to_tool_definition(tool) for tool in tools]
    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": question}
    ]
    while True:
        response = completion(
            model="gpt-5-mini",
            messages=messages,
            tools=tool_definitions
        )
        assistant_message = response.choices[0].message
        if assistant_message.tool_calls:
            messages.append(assistant_message)
            for tool_call in assistant_message.tool_calls:
                tool_result = tool_execution(tool_box, tool_call)
                messages.append({
                    "role": "tool",
                    "content": str(tool_result),
                    "tool_call_id": tool_call.id
                })
        else:
            return assistant_message.content
```

```python
# Listing 3.21 Testing the agent loop
system_prompt = """You are a helpful assistant.
Use the search tool when you need current information."""
result = simple_agent_loop(
    system_prompt,
    "Who won the 2025 Nobel Prize in Physics?"
)
print(result)
```

输出（p83）：
```
The 2025 Nobel Prize in Physics was awarded jointly to John Clarke, Michel H.
Devoret, and John M. Martinis. They were recognized for experiments demonstrating
macroscopic quantum tunnelling and energy quantisation in electric circuits —
work underpinning superconducting quantum technologies (announced Oct. 7, 2025)
```

> [!note] 端到端的意义（p83）
> LLM **识别出自己需要训练数据之外的当前信息** → 用合适的 query 调 `search_web` → 收到搜索结果 → **综合出最终答案**。
> **没有工具的话，LLM 只能承认不知道，或者冒险给出过时信息。**

> [!warning] 注意：`simple_agent_loop` 是 `while True` 且**没有任何步数上限**
> 实际工程必须加 **`max_iterations`** 之类的护栏，否则可能无限循环。Ch4 的 `run()` 会补上这一点。

#### 3.3.4 The challenges of custom tools（p83）

> [!warning] 核心论点（原文）
> 3.3.1 里造 web 搜索工具很顺利（装客户端、写函数、转工具定义，几分钟搞定），**但这种简单是有欺骗性的（this simplicity is deceptive）**。随着工具变多、项目走向真实场景，若干挑战会让**自定义工具开发出人意料地困难**。

**挑战一：理解不熟悉的 API（UNDERSTANDING UNFAMILIAR APIS）**

- **Tavily 专为 LLM 应用设计**，集成才这么容易：**API 简单、响应格式已为 RAG 优化、文档简洁**。
- **但你想集成的大多数服务不是为 LLM 建的**：给公司 Slack 工作区做搜索、从 Google Drive 取文件、查 Salesforce 数据库——**每个服务都有自己的 API 约定、速率限制策略、分页模式、响应格式**。
- **写任何代码之前，你得花数小时读文档、理解数据模型、想清楚如何把响应转换成对 LLM 有用的东西**。**这份前置投入随每个新工具成倍增长。**

> [!note] 后续小节提示
> 原文在本节之后继续讨论自定义工具的其他挑战（维护、安全等），并在 3.4 引入 **MCP** 作为"不必从零造工具"的标准化方案。MEAP V05 该处内容见下节。

> [!note] MODELS VARY IN SELF-ASSESSMENT ACCURACY（p52，解释上面的设问）
> | 类型 | 表现 | 评价 |
> |---|---|---|
> | **保守型**（sonnet/haiku） | 只判 **4 题** solvable —— **接近真实值 5** | **校准良好（good calibration）**：它说"我解不了"时，通常确实需要外部信息 |
> | **进取型**（gpt-5 / gpt-5-mini） | 尝试 **8–11 题**，且**常常在看似需要外部信息的题上成功** | 表面更强，但**成功靠不住**（见下） |
>
> **为什么"看似需要外部信息"却能答对？** 最可能的解释是**训练数据**：现代 LLM 训练自海量 web 内容（含 Wikipedia 与参考资料），**若题目问的是有充分记载的事实，模型可能在训练中见过**。

> [!warning] 关键警告：训练数据里的"知识"在 agent 开发中不可靠
> **模型无法区分"它准确知道的信息"与"它在编造（confabulating）的信息"**。
> → **不能依赖训练数据来提供当前的或精确的信息。**

**MODEL REFUSALS（p52）**

- 有些模型对某些题目**完全拒答**，直接返回 refusal。
- 具体例子：某道 GAIA 题的**文本是倒着写的**：
  ```
  .rewsna eht sa "tfel" drow eht fo etisoppo eht etirw ,ecnetnes siht dnatsrednu uoy fI
  ```
  反转后只是要求"写出 `left` 的反义词"。但**一些模型把它判定为"可能试图通过混淆（obfuscation）绕过安全过滤"而拒绝处理**。

> [!warning] 拒答行为的工程含义（p52）
> - **不同供应商、不同模型的安全策略不同** → 一个模型毫不犹豫回答的问题，另一个可能**完全拒答**。
> - 这些策略**会随供应商更新安全准则而演变**，且**具体触发条件往往没有详细公开文档**。
> - 生产 agent 的建议：**在自己的用例上跨目标模型实测**，并**为拒答准备 fallback 策略**；查各供应商的使用政策与安全文档了解其总体取向，但**边界情况要靠经验性测试，不能只靠文档**。

**WHY 15 PROBLEMS REMAIN UNSOLVABLE（p52-53）**

> [!info] 建议复习原书图表：第 53 页 - 表 2.2（Required capabilities for unsolvable problems）
> | Missing Capability | Count |
> |---|---|
> | **Web search and webpage access** | **11** |
> | **File reading** | **6** |
>
> 核心结论：**不可解的题几乎全部卡在"拿不到外部信息"上**；注意原文明确说明 —— **有些题同时需要 web search 与 file reading，所以计数之和（17）大于 15**。
>
> | 类型 | 为什么训练数据救不了 |
> |---|---|
> | 需 web 访问 | Kipchoge 题：即便模型碰巧从训练里知道他的马拉松配速，题目**明确要求查 "the minimum perigee value on the Wikipedia page for the Moon"** —— **用户期望 agent 去查，而不是靠训练数据猜** |
> | 依赖文件 | 题目**附带电子表格或文档**时，**再多的训练数据也没用** —— 模型**根本无法访问从未给过它的信息** |

**KEY TAKEAWAYS（p53，本章三条核心洞察）**

1. **LLM 对自身局限有相当的自知之明（self-awareness）**。经恰当 prompting，模型**常能识别自己解不了某题** —— 这很有价值，因为**知道自己做不了的 agent 才会去用合适的工具**。
2. **训练数据不能替代工具**。即便模型"知道"某些信息，这种知识**对精确、当前、可验证的答案而言不可靠** → **agent 必须用工具访问权威来源**。
3. **大多数真实世界问题需要外部能力**。本样本中，**即便是最"简单"的 GAIA 题，也有 75% 需要工具**。Research Agent 要真正有用，必须能 **搜索网页、读文件、做计算**。

> [!tip] 基线已确立（Ch3 的出发点）
> **无工具时，即便是最强的 LLM 也只能解 Level 1 的一小部分题。**
> Ch3 将赋予 agent 使用工具的能力（从 **web search** 起步），然后**回到同一批 GAIA 题上测量提升幅度**。

### 3.4 MCP: Standardizing tools（p85）

| 事实 | 内容 |
|---|---|
| 提出方与时间 | **Anthropic，2024 年 11 月** |
| 定位 | **如果 API 为"开发者与服务通信"建立了通用语言，MCP 就为"LLM agent 与工具通信"建立了通用语言** |
| 类比 | **就像你可以用同样的 HTTP 模式调用任何 REST API，一个 MCP 兼容的 agent 可以使用任何 MCP 兼容的工具，无需自定义集成代码** |
| 生态进展 | 发布后在 **2025 年初**获得越来越多关注；打开了"直接使用公司或社区造好的工具，不必全部从零造"的大门 |

> [!info] 建议复习原书图表：第 85 页 - 图 3.4（MCP 让集成第三方工具变容易）
> 一句话概括：一张图显示 agent 可即插即用 **Google Drive、Slack、Tavily、Brave Search、GitHub、Figma** 等服务的工具；核心结论是**MCP 的价值不在"能做什么新事"，而在"把 N×M 的适配问题降为 N+M"**。

#### 3.4.1 The core of MCP: Server–client architecture（p86）

> [!note] MCP 的核心思想：**把 agent 的"大脑"与它的"四肢"（工具）分离**，通过**三组件架构**实现：**Host / Client / Server**。

| 组件 | 角色 |
|---|---|
| **Host** | **与用户交互、并用 LLM 做决策的应用程序**。接收用户输入、进行推理、决定**用什么工具、何时用** —— 系统的**"大脑"**。例：**Claude Desktop**、带 AI 功能的 **IDE**、**你正在构建的 agent 应用** |
| **MCP Client** | **Host 与 MCP Server 之间的桥梁**（详见下段） |
| **MCP Server** | 提供工具的一方（下段续） |

#### 3.4.2 Hands-on: Running an MCP server（p87）

**前置：Node.js**

- MCP 生态中的 server 通常**以 npm 包分发、用 `npx` 运行**。
- 安装：从 `https://nodejs.org/` 下载对应系统的安装器。
- **版本要求（重要）**：使用**当前的 Node.js LTS 版本（22.x 或更高）**——**本节用的 MCP Inspector 要求 Node 22.7.5 或更高**；**10.x、18.x、20.x 这些旧版本会在安装时失败**。

```bash
node --version
```

**运行 Tavily MCP server**：

```bash
export TAVILY_API_KEY=<your tavily api key>
npx @modelcontextprotocol/inspector npx -y tavily-mcp@latest
```

| 命令片段 | 作用 |
|---|---|
| `npx` | 运行 npm 包而**无需全局安装** |
| `@modelcontextprotocol/inspector` | 提供**基于浏览器的 web 界面**来与 MCP server 交互 |
| `-y` | **自动确认**所有提示 |
| `tavily-mcp@latest` | 官方 Tavily MCP server 包 |

**用 MCP Inspector 探索**：

1. 打开终端显示的 URL（**若 URL 中含 session token，可直接连接，无需额外配置**）。
2. 点击 **Connect** → 成功后出现 **Resources、Prompts、Tools** 三个标签（对应 MCP 的三类能力）。
3. 选 [[工具调用|Tools]] → 点 **List Tools** → 看到 Tavily MCP server 提供的工具：

| 工具 | 功能 |
|---|---|
| **`tavily-search`** | Web 搜索（类似 3.3 节我们自己造的） |
| **`tavily-extract`** | 从特定 URL **抽取内容** |
| **`tavily-crawl`** | **爬取网站**并抽取结构化数据 |
| **`tavily-map`** | 生成**站点地图** |

4. 点开 `tavily-search` → 看到**标准 MCP 格式的 description 与参数 schema**；输入 query 如 `"2025 Nobel Physics"` → 点 **Run Tool** → server 执行搜索并**直接在浏览器里返回结果**。

> [!info] 建议复习原书图表：第 89 页 - 图 3.7（MCP Inspector 界面，官方 Tavily MCP server）
> 一句话概括：界面上列出 4 个工具及每个工具的标准 schema，可直接在浏览器里执行；核心结论是**工具发现（List Tools）与工具执行（Run Tool）这两件事已经被协议标准化，无需任何集成代码**。

> [!note] WHAT WE JUST ACCOMPLISHED（原文四条，对比 3.3 节）
> 仅用**一条命令**，我们完成了：① 下载并运行了一个**生产就绪的 MCP server**；② 用**标准 client 接口**连上了它；③ **自动发现**了可用工具；④ **执行工具并拿到结果**。
> 对比 3.3 节：我们花了相当力气才实现**最基础的搜索功能**；而 **Tavily MCP server 自带多个工具、健壮的错误处理、优化过的响应格式，全部开箱即用，零代码**。
> **这就是标准化的力量**：**工具开发者专注造可靠、功能丰富的 server；agent 开发者专注推理与编排，并且知道任何 MCP 兼容的工具都能接入自己的系统。**

#### 3.4.3 Understanding the MCP client（p89）

- Inspector 的 Web 界面适合测试，但 **agent 必须以编程方式与 MCP server 交互** → 需要 **MCP client**。
- MCP client 负责**协议细节**：**建立连接、请求工具定义、执行工具、解析结果**。

```bash
uv add mcp
```

**CONNECTING TO AN MCP SERVER（p90-91）**

```python
# Listing 3.22 Connecting to an MCP server
import asyncio
import os
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
from dotenv import load_dotenv
load_dotenv()

server_params = StdioServerParameters(
    command="npx",
    args=["-y", "tavily-mcp@latest"],
    env={
        "TAVILY_API_KEY": os.getenv("TAVILY_API_KEY"),
    }
)

async with stdio_client(server_params) as (read_stream, write_stream):
    async with ClientSession(read_stream, write_stream) as session:
        await session.initialize()
        # List available tools
        tools_result = await session.list_tools()
        print("Available tools:")
        for tool in tools_result.tools:
            print(f"  - {tool.name}: {tool.description[:60]}...")

        result = await session.call_tool(
            "tavily-search",
            arguments={"query": "2025 Nobel Physics"}
        )
        print("Search Result:")
        print(result.content)
```

> [!note] 五步执行流程（p90，原文给出）
> 1. **`StdioServerParameters`** 指定如何启动 server：`command="npx"`（不全局安装地运行 npm 包）；`args` 含 **`-y`**（自动确认）与 **`tavily-mcp@latest`**；`env` 传 **API key 与系统 PATH**。
> 2. **`stdio_client`** 把 server 作为**子进程**启动；**`async with` 保证用完正确清理**；返回 **read / write 流**供 session 通信。
> 3. **`ClientSession`** 提供高层 API；调用 **`initialize()`** 后即可用 **`list_tools()`** / **`call_tool()`** 等标准方法。
> 4. **`session.list_tools()`** 向 server 请求全部可用工具；server 返回**含名称、描述、参数 schema** 的工具定义。
> 5. **`session.call_tool()`** 执行具体工具：传**工具名 + 参数字典**，server 执行并返回结果。

实测输出（p92）：

```
Available tools:
- tavily-search: A powerful web search tool that provides comprehensive, real...
- tavily-extract: A powerful web content extraction tool that retrieves and pr...
- tavily-crawl: A powerful web crawler that initiates a structured web crawl...
- tavily-map: A powerful web mapping tool that creates a structured map of...
Search Result:
[TextContent(type='text', text='Detailed Results:\n\nTitle: Press release: Nobel Prize in Physics 2025...
```

**CONVERTING MCP TOOLS FOR LLM USE（p92）**

> [!question] 既然 MCP 是标准，为什么各家 LLM 供应商不直接接受 MCP 格式？（p92，很好的面试题）
> 原文的解答：
> - **MCP 标准化的是契约的服务器端** —— 工具如何被**描述、发现、跨进程调用**。
> - **LLM API 自身 `tools` 参数所期望的 wire format 由各供应商（OpenAI/Anthropic/Google）设定，且早于 MCP 出现**。
> - **MCP 无法单方面改变这些公开 API** → 它**只标准化自己能拥有的部分（基于传输的工具发现与执行）**，把**最后一英里的转换留给 client**。
> - 实践中这最后一英里**很小且机械**：**MCP 的 `inputSchema` 本身就是 JSON Schema**，而 JSON Schema 正是各家 `parameters` 字段所期望的 → **转换器只需把它包进供应商的外层信封（outer envelope）**。
> - **随着供应商逐渐加入原生 MCP 支持，这个转换步骤未来可能消失，但目前由 client 负责。**

> [!tip] 复用 3.3.2 的成果
> `format_tool_definition(name, description, parameters)` 接收三样东西并返回合规的 OpenAI 工具定义；
> 而 **MCP 工具对象恰好通过 `name` / `description` / `inputSchema` 提供这三样信息** → **转换非常直接**。

```python
# Listing 3.23 Converting MCP tools to OpenAI format
def mcp_tools_to_openai_format(mcp_tools) -> list[dict]:
    """Convert MCP tool definitions to OpenAI tool format."""
    return [
        format_tool_definition(
            name=tool.name,
            description=tool.description,
            parameters=tool.inputSchema,
        )
        for tool in mcp_tools.tools
    ]
```

```python
# Listing 3.24 Retrieving tools in OpenAI format
async with stdio_client(server_params) as (read_stream, write_stream):
    async with ClientSession(read_stream, write_stream) as session:
        await session.initialize()
        # List available tools
        tools_result = await session.list_tools()
        openai_format_tools = mcp_tools_to_openai_format(tools_result)
        for tool in openai_format_tools:
            print(tool)
```

#### 3.4.4 Hands-on: Implementing an MCP server（p93）

> [!tip] 为什么还要自己写 server
> 只用社区 server 也能造出有效 agent，但**懂得自己造 server 能给你驾驭 MCP 生态的自信**：**清楚底层发生了什么 → 更易调试、扩展现有 server、为特定需求造自定义工具**。

**好消息：用 **FastMCP** 库，造 MCP server 出人意料地简单 —— 加一个装饰器就能把现有 Python 函数变成 MCP 兼容工具。**

```bash
uv add fastmcp
```

**BUILDING THE SERVER（p94）** —— 新建 `tavily_mcp_server.py`

```python
# Listing 3.25 Custom Tavily MCP server implementation
import os
from tavily import TavilyClient
from dotenv import load_dotenv
from mcp.server.fastmcp import FastMCP

load_dotenv()
tavily_client = TavilyClient(os.getenv("TAVILY_API_KEY"))
mcp = FastMCP("custom-tavily-search")

@mcp.tool()
def search_web(query: str, max_results: int = 5) -> str:
    """
    Search the web using Tavily API.
    Args:
        query: Search query string
        max_results: Maximum number of results to return (default: 5)
    Returns:
        Search results as formatted string
    """
    try:
        response = tavily_client.search(
            query,
            max_results=max_results,
        )
        results = response.get("results", [])
        return "\n\n".join(
            f"Title: {r['title']}\nURL: {r['url']}\nContent: {r['content']}"
            for r in results
        )
    except Exception as e:
        return f"Error searching web: {str(e)}"

if __name__ == "__main__":
    mcp.run(transport='stdio')
```

> [!note] 四行关键改动 —— FastMCP 做了什么（p94）
> 1. **`FastMCP("custom-tavily-search")`** 创建 server 实例，**名字用于向 client 标识自己**。
> 2. **`@mcp.tool()`** 装饰器**把函数注册为 MCP 工具**；FastMCP **自动抽取函数名、参数、类型注解来生成 tool schema**。
> 3. **docstring 变成工具的 description** —— **它决定 LLM 能否理解何时以及如何使用该工具**（呼应 3.2.3 的准则）。
> 4. **`mcp.run(transport='stdio')`** 以**标准输入/输出**启动 server。
>
> **核心逻辑完全没变，只是包了一层 MCP 基础设施。**

> [!warning] 与 3.3.1 版本的一处实质改动（注意对比）
> 3.3.1 的 `search_web` 返回 **原始 list**（`response.get("results")`）；
> 这里的 MCP 版本返回类型标注为 **`-> str`**，并**把结果 join 成 `"Title: ...\nURL: ...\nContent: ..."` 的格式化字符串**（相邻结果用 `\n\n` 分隔）。
> 原因：**工具结果要进 LLM 的 context，字符串形态更可控**（也符合 3.2.1 Step 5 中 `str(result)` 的做法）。

**CONNECTING WITH THE CLIENT（p96）**

```python
# Listing 3.26 Connecting to the custom MCP server
server_params = StdioServerParameters(
    command="uv",
    args=["run", "tavily_mcp_server.py"],
    env={
        "TAVILY_API_KEY": os.getenv("TAVILY_API_KEY"),
    }
)
async with stdio_client(server_params) as (read_stream, write_stream):
    async with ClientSession(read_stream, write_stream) as session:
        await session.initialize()
        # List available tools
        tools_result = await session.list_tools()
        print("Available tools:")
        for tool in tools_result.tools:
            print(f"  - {tool.name}: {tool.description}")
```

输出（p96）：
```
Available tools:
- search_web:
Search the web using Tavily API.
Args:
query: Search query string
max_results: Maximum number of results to return (default: 5)
Returns:
Search results as formatted string
```

> [!note] 与官方 server 的对照（p97，点出标准化价值）
> | | 官方 Tavily server | 我们的自定义 server |
> |---|---|---|
> | 暴露工具数 | **4 个**（tavily-search / extract / crawl / map） | **1 个**（`search_web`） |
> | client 代码 | 几乎完全相同 | 几乎完全相同 |
>
> **这就是标准化的力量：无论你连的是精巧的官方 server 还是简单的自定义 server，client 接口保持不变。**

> [!abstract] WHAT WE ACCOMPLISHED —— 完整的 MCP 闭环（p97）
> 1. 用**最小改动**把自定义 `search_web` 函数变成 MCP server；
> 2. 用**与连官方 server 相同的 client 模式**连上自己的 server；
> 3. 验证**工具发现与执行**都正常工作。
>
> **MCP 的核心价值主张：工具实现与工具使用完全解耦。** Server 开发者专注造可靠工具；Agent 开发者专注推理与编排；**协议处理中间的一切**。

### 3.5 Summary（p97）

> [!note] 本章总结（原文要点重排）
> 1. **工具扩展 LLM 的能力**，使其能访问 API、执行计算、检索外部信息。工具分三类：**information-augmenting（信息增强）、action-executing（动作执行）、domain-specialized（领域专用）**。
> 2. **Tool calling 是 LLM 生成结构化输出以指定"用哪个工具、传什么参数"的机制。LLM 充当用户请求与可用工具之间的中介（mediator），但它自己不执行工具。**
> 3. **工具执行在外部处理**：LLM 生成规格说明，由**独立的系统**执行，**结果被反馈回 LLM 的上下文**以供进一步推理。
> 4. **Tool definitions 是描述可用工具、参数与预期输出的结构化 schema。清晰、显式的定义对 LLM 可靠地选择工具至关重要。**
> 5. **构建自定义工具包括：实现工具函数、创建工具定义、搭建执行基础设施。简单场景下很直接，但随着项目规模扩大，会产生维护负担与不一致。**
> 6. **MCP（Model Context Protocol）通过 server-client 架构标准化工具开发。Server 承载并执行工具，Client 发现并调用它们。这种分离使工具能跨项目、跨 provider 复用。**

> [!question] 第 3 章自测
> 1. LLM 的三类固有局限是什么？分别由哪类工具解决？
> 2. 既然厂商内置工具越来越多，为什么本书仍聚焦自定义工具？（两条理由）
> 3. 启用 tool calling 必须做的 5 个步骤是什么？
> 4. tool definition 里 `function` 对象的三个必备组件是什么？`enum` 和 `required` 各起什么作用？
> 5. 为什么"把工具结果回填给 LLM"看起来冗余却必不可少？
> 6. LLM 凭什么会选工具？训练让它具备哪四种能力？
> 7. 四条工具设计准则分别是什么？"工具数量控制在多少以内"？
> 8. 为什么 `submit_refund` 不应该让模型传 `order_id`？什么是 ID drift？
> 9. `function_to_input_schema` 如何用 `inspect` 判定必填参数？未知类型注解默认映射成什么？
> 10. 自定义工具的五个挑战分别是什么？
> 11. MCP 三组件（Host / Client / Server）各自的职责？
> 12. MCP 的三种传输机制与各自适用场景？
> 13. 为什么 provider 不直接接受 MCP 格式？"最后一公里"转换为什么很小？

---

## 4 Implementing a basic ReAct agent（p99）

> [!abstract] 本章主线（全书的骨架章）
> 把 Ch2（LLM）+ Ch3（Tools）组合成**真正会自主做事的东西**：一个能**推理自己需要什么 → 采取行动去获取 → 持续到解决问题**的 Agent。
> 用 [[ReAct]] 模式构建 Agent，**把多步推理与行动串起来端到端解题，并加上健壮的错误处理**。

本章覆盖（p99）：
- [[ReAct]], the core pattern behind modern AI agents
- Managing agent state with **ExecutionContext**
- Unifying local functions and MCP tools
- Building the LLM communication layer
- Implementing a **ToolCallingAgent** with the think-act loop
- Adding structured output with Pydantic models
- Testing agent performance on the **GAIA** benchmark

> [!note] ReAct 的定位（p99）
> **ReAct（Reasoning + Acting）不是一个框架，而是一种设计 agent 的方式**，它**映照人类解题的方式**：
> **评估现状 → 决定需要什么信息或行动 → 执行该行动 → 观察结果 → 重复**。
>
> **"instead of trying to answer everything at once, an agent alternates between reasoning about what it needs and taking actions to get it."**

> [!info] 建议复习原书图表：第 100 页 - 图 4.1（Book structure overview - Chapter 4 in focus）
> 核心结论：Ch4 产出的 Agent 是**后面一切的基座** —— 记忆系统、规划策略、知识检索、多 agent 协作都在此基础上叠。

> [!tip] 本章结束时的交付物（p100）
> 一个能**为实时信息搜索网页、串联多步推理解题、优雅处理错误、并以你指定的任意格式返回结构化输出**的 Agent，并在 GAIA 上测试。

### 4.1 How ReAct agents work（p100）

以 Kipchoge 问题为例：**你不会立刻作答**，而是想"我需要 Kipchoge 的马拉松配速和地月距离"→ 搜索 → 计算 → 组织答案。**这种"思考与行动"的自然循环正是 [[ReAct]] agent 的运作方式。**

**ReAct = Reasoning + Acting**，是**大多数现代 AI agent 背后的基础模式**。核心思想很简单：**不要试图一次答完，而是在"推理自己需要什么"与"采取行动去获取"之间交替。**

#### 4.1.1 The think-act cycle（p100）

Kipchoge 问题的完整 ReAct 轨迹（原文给出，p101）：

```
Thought: I need to find Kipchoge's marathon world record pace.
Action: search_web("Kipchoge marathon world record")
Observation: Kipchoge's record is 2:01:09 for 42.195 km (Berlin 2022)
Thought: Now I need the Earth-Moon distance at closest approach.
Action: search_wikipedia("Moon perigee distance")
Observation: The Moon's perigee (closest approach) is 356,500 km
Thought: I can now calculate the time needed.
Action: calculator("356500 / (42.195 / 2.0186) * 1")
Observation: 17,034 hours
Thought: I have enough information to answer.
Final Answer: Approximately 17,000 hours
```

> [!note] 模式要点（p101）
> **每一步：agent 显式说出自己在想什么 → 采取具体行动 → 观察结果。** 循环重复，直到收集到足够信息给出最终答案。
>
> **威力来源 = 适应性（adaptability）**：第一次搜索结果没用 → 换个 query；计算看起来不对 → 再搜更多信息验证。**不像固定脚本那样遇到意外就崩，ReAct agent 会依据发现调整策略。**
> → **LLM 负责推理，工具负责行动**，合起来形成"**两者单独都解不了、合起来能解**"的系统。

> [!warning] 注意：ReAct 示例中的数值链条
> 配速换算：2:01:09 → **2.0186 小时**（原文公式中用的）；`356500 / (42.195 / 2.0186)` → **17,034 小时** → 最终答案约 **17,000 小时**。
> 这与 2.4 节 GAIA 题的 ground truth **`"17"`**（单位：**千小时**）一致 —— **17,034 小时 ≈ 17 千小时**。复习时可用这条链路把 Ch1/Ch2/Ch4 串起来。

#### 4.1.2 From text parsing to tool calling（p101）

**早期 [[ReAct]] 实现的痛点**：**完全依赖文本解析（text parsing）**。

- agent 必须以**精确格式**输出，如 `Action: search["query"]`，**任何偏差都会让系统崩溃**：**少一个括号、多一个空格、或关键词略有不同，都会导致解析失败**。
- 开发者**花巨大精力写 prompt 恳求 LLM 遵循精确的格式规则，但错误依然常见**。

**Tool Calling 消除了这种脆弱性**：

- 不再解析自由文本，而是 **LLM 生成结构化输出**，精确指定调哪个工具、传什么参数。
- **格式由 API 保证，而不是靠"希望 LLM 完美遵循指令"。**

> [!info] 建议复习原书图表：第 102 页 - 图 4.2（从基于文本的 ReAct 演进到基于 tool calling 的 ReAct）
> 一句话概括：左侧传统方案要求显式的 `Thought` / `Action` 文本并必须被解析；右侧现代 Tool Calling 原生处理；核心结论是**显式的 "Thought" 步骤已被内化进 LLM 的工具选择过程，从而消除了脆弱的文本解析**。

> [!question] 如果没有显式的 "Thought" 步骤了，它还算 ReAct 吗？
> **算。推理并没有消失，它移到了 LLM 内部。**
> 如第 3 章所见，现代 LLM 在大量 tool-calling 样例上训练，**学会了识别"哪种情况下该用哪个工具"**。**当 LLM 选择一个工具并指定其参数时，它已经在内部完成了推理。**
> **模式保持不变：推理需要什么 → 行动去获取 → 观察结果 → 重复。**

> [!note] 命名约定（原文）
> 这就是为什么**基于 Tool Calling 的 agent 在 LangGraph、Google ADK、HuggingFace SmolAgents 等主流框架里仍被称为 ReAct agent**。核心原则依然完整：**通过迭代式推理与行动实现自适应问题解决，由 LLM 基于上下文动态选择工具，而不是遵循预定脚本。**

### 4.2 Agent architecture overview（p102）

本章代码：https://github.com/shangrilar/ai-agent-from-scratch/tree/main/notebooks/ch04

#### 4.2.1 The completed agent（p102）

```python
# Listing 4.1 Agent 用法示例
from scratch_agents import Agent, LlmClient
from scratch_agents.tools import calculator, search_web
agent = Agent(
    model=LlmClient(model="gpt-5-mini"),
    tools=[calculator, search_web],
    instructions="You are a helpful assistant"
)
result = await agent.run("What is 1234 * 5678?")
```

> [!note] 简单接口背后藏着相当的复杂度
> agent 接收用户问题 → 判断是否用工具 → 需要则执行 → 返回最终答案。
> 对上面的乘法题，它会调用 `calculator` 工具并返回 **"7,006,652."**
> 但要造出一个**真正能工作**的 agent，我们必须理解**信息流**以及**使其成立的各个组件**。

#### 4.2.2 Information flow: The core design（p103）

Agent 的工作在概念上很直白：**接收用户输入 → 问 LLM 下一步做什么 → 若请求了工具就执行 → 把结果喂回 LLM → 重复直到完成**。循环持续到 LLM 判定它已有足够信息给出最终答案。

**为什么"只有一个 messages 列表"不够（WHY MESSAGES ALONE AREN'T ENOUGH）**：

第 2 章管理会话时，维护一个简单的 messages 列表就够了。但**运行一个 agent 需要追踪远多于此的信息**：

| 需要追踪的东西 | 作用 |
|---|---|
| **events** | **所有交互的历史**：用户消息、LLM 响应、工具执行结果 |
| **current_step** | **防止无限循环的计数器**（如果 agent 一直调工具怎么办？） |
| **execution_id** | **用于调试与日志的唯一标识**（是哪次执行产生了这个错误？） |
| **state** | **执行期间动态数据的草稿本**：任务进度、中间结果、或工具可能需要的用户偏好 |
| **final_result** | **标记执行何时完成的标志** |

> [!warning] 为什么必须收敛成一个容器
> **如果把这些散落在多个变量里、逐个传给每个方法，代码会变得笨重**：每个方法都要一长串参数；**而将来要新增信息（如第 6 章的 memory）就得改动每一个方法签名**。
> **解法：把所有东西合并进一个容器。所有方法只接收这一个容器；需要新信息时只改容器定义。**
> **这个容器就是 ExecutionContext —— 所有执行状态的中央存储。**

**以 ExecutionContext 为中心的设计**：

> [!info] 建议复习原书图表：第 104 页 - 图 4.3（agent 架构中的信息流）
> 一句话概括：ExecutionContext 居中，箭头显示 **(1) Context → LlmRequest → LlmClient**（出向 LLM 调用）、**(2) LlmResponse → Context**（入向响应）、**(3) Context ↔ Tools**（工具执行，双向）；核心结论是**所有信息都汇聚到同一个中央存储，各组件只与它交换数据，从而天然支持"上下文传播"**。

**信息如何流动**：

- **ExecutionContext 是所有信息汇聚的中央存储。**
- **要调 LLM 时**：从 ExecutionContext **抽取相关信息**组成 `LlmRequest`。
- **LLM 响应时**：响应**回流进 ExecutionContext**。
- **工具执行时**：agent **把 ExecutionContext 传给工具**，让它们能访问所需的任何执行状态；**工具的结果被记录回 ExecutionContext**。

**这个架构带来两个关键收益**：

1. **简化方法签名** —— 每个方法只需接收 context。
2. **支持上下文传播（context propagation）** —— agent 可以把 ExecutionContext 传给**需要访问执行状态的工具**（例如一个**在执行前检查用户权限**的工具）。

> [!note] 本章最重要的设计洞察（原文加粗强调的部分）
> 注意 **`LlmRequest` 与 `ExecutionContext` 的分离**：
> - **`ExecutionContext` 存储一切**；
> - **`LlmRequest` 是一个经过筛选的子集，只包含"这一次 LLM 调用"所需要的东西**。
>
> **这个分离正是上下文工程发生的地方：决定包含什么信息、省略什么信息、以及怎么格式化它以获得最优的 LLM 性能。**

#### 4.2.3 Components we need to build（p105）

**表 4.1 Agent 组件与实现路线图**（原文表格，必背）：

| Order | Component | Section | Role |
|---|---|---|---|
| 1 | **ExecutionContext** | 4.3 | 中央存储，管理执行期间的所有信息 |
| 2 | **Tool Abstraction** | 4.4 | 把第 3 章的工具统一到一个**能接收 Context** 的一致接口下 |
| 3 | **LLM Communication Layer** | 4.5 | `LlmRequest` 选择给 LLM 的信息；`LlmClient` 处理 API 调用；`LlmResponse` 标准化响应 |
| 4 | **Agent** | 4.6 | 编排器：**创建 Context、协调信息流、实现 think-act 循环** |

> [!note] 建造顺序与理由
> **ExecutionContext 第一**（其他一切都依赖它）→ **工具抽象第二**（需要一致的方式来定义与执行工具）→ **LLM 通信层第三**（标准化与语言模型的对话方式）→ **Agent 类最后**（把一切组合成解决问题的 think-act 循环）。

### 4.3 ExecutionContext: The agent's central storage（p105）

需要 ExecutionContext 的两个动机：**① 避免状态散落在多个变量里；② 简化组件间共享信息的方式。**

#### 4.3.1 What happens during agent execution?（p105）

**Kipchoge 问题在 agent 里实际发生的事件序列**（原文 8 步）：

| # | 事件 |
|---|---|
| 1 | 用户问："How long would it take Kipchoge to run to the Moon?" |
| 2 | LLM 判定需要信息 → **请求 `search_web` 工具** |
| 3 | 工具执行并返回："Kipchoge's record is 2:01:09 for 42.195km." |
| 4 | LLM 需要更多信息 → **请求 `search_wikipedia` 工具** |
| 5 | 工具执行并返回："Moon's perigee is 356,500 k.m." |
| 6 | LLM 现在可以计算 → **请求 `calculator` 工具** |
| 7 | 工具执行并返回："17034" |
| 8 | LLM 给出最终答案："Approximately 17,000 hours." |

**从这个序列可以识别出三类不同的事件（occurrence）**：

```python
# Listing 4.2 Agent 通信的内容类型
class Message(BaseModel):
    """A text message in the conversation."""
    type: Literal["message"] = "message"
    role: Literal["system", "user", "assistant"]
    content: str

class ToolCall(BaseModel):
    """LLM's request to execute a tool."""
    type: Literal["tool_call"] = "tool_call"
    tool_call_id: str
    name: str
    arguments: dict

class ToolResult(BaseModel):
    """Result from tool execution."""
    type: Literal["tool_result"] = "tool_result"
    tool_call_id: str
    name: str
    status: Literal["success", "error"]
    content: list

ContentItem = Union[Message, ToolCall, ToolResult]
```

| 类型 | 定义 | 例子 |
|---|---|---|
| **Messages** | **对话中的文本交换**。每条消息有 **role（user / assistant / system）** 与文本内容 | 用户的初始提问、LLM 的最终答案 |
| **Tool Calls** | **LLM 决定使用工具时**发生。LLM 指定**调哪个工具、传什么参数** | 第 2 步：LLM 请求 `search_web`，query = "Kipchoge marathon world record" |
| **Tool Results** | **工具执行时**捕获发生的事。含**工具输出**以及**执行成功还是失败** | 第 3 步：一个 success 结果，含 Kipchoge 的马拉松成绩 |

> [!note] 两个字段设计要点
> - **`type` 字段充当判别器（discriminator）**，便于识别我们面对的是哪类内容。
> - **`tool_call_id` 把 ToolResult 关联回它 originating 的 ToolCall** —— **当多个工具并行执行时这一点至关重要。**

**用 Event 包装内容 + 元数据**：

```python
# Listing 4.3 用于执行追踪的 Event 类
class Event(BaseModel):
    """A recorded occurrence during agent execution."""
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    execution_id: str
    timestamp: float = Field(default_factory=lambda: datetime.now().timestamp())
    author: str  # "user" or agent name
    content: List[ContentItem] = Field(default_factory=list)
```

```python
Event(
    execution_id="abc-123",
    author="research_agent",
    content=[ToolCall(
        tool_call_id="call-1",
        name="search_web",
        arguments={"query": "Kipchoge marathon world record"}
    )]
)
```

| 字段 | 作用 |
|---|---|
| **`execution_id`** | **把同一次 agent run 的所有 event 归组**，使我们能**追踪一整个解题会话** |
| **`author`** | **区分用户输入与 agent 动作** |
| **`timestamp`** | 记录发生时间 |
| **`content`** | 内容项列表 |

> [!note] 价值
> **agent 执行的每一步都变成一个 Event，形成一条完整的审计轨迹（audit trail），在调试时价值极高。**

#### 4.3.2 Implementing ExecutionContext（p107）

```python
# Listing 4.4 ExecutionContext 实现
@dataclass
class ExecutionContext:
    """Central storage for all execution state."""
    execution_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    events: List[Event] = field(default_factory=list)
    current_step: int = 0
    state: Dict[str, Any] = field(default_factory=dict)
    final_result: Optional[str | BaseModel] = None

    def add_event(self, event: Event):
        """Append an event to the execution history."""
        self.events.append(event)

    def increment_step(self):
        """Move to the next execution step."""
        self.current_step += 1
```

| 字段 | 作用 |
|---|---|
| **`execution_id`** | 本次执行会话的唯一标识，**自动生成** |
| **`events`** | **执行期间发生的所有 Event 的时间顺序列表** |
| **`current_step`** | **防止无限循环的计数器**（agent 在 `max_steps` 之后停止） |
| **`state`** | **灵活的键值存储**，放工具可能需要的自定义数据，如 **API 配置或中间结果** |
| **`final_result`** | **执行完成时保存 agent 的答案** |

> [!note] 承上启下
> ExecutionContext 还可以**传给需要访问执行状态的工具**：一个工具可以**读 `state`** 或**检查执行历史中的先前 events**。
> 为此我们需要**一种一致的方式来定义"可选择接收 context 的工具"** → 这就是 4.4 的工具抽象。

### 4.4 Tool abstraction（p108）

#### 4.4.1 Why we need a unified tool interface（p109）

**第 3 章的做法**：造 Python 函数 → 用 `function_to_tool_definition()` 生成 LLM 需要的 schema。

**问题**：**函数与它的元数据是分离的实体**。构建 agent 时，我们既要**把定义传给 LLM**，又要**把名字映射回函数来执行**，**一切都得手动保持同步**。

**工具抽象的目标：把一切打包在一起**。

| 第 3 章（函数式） | 第 4 章（工具抽象） |
|---|---|
| ```python<br>def search_web(query: str, max_results: int = 5) -> str:<br>    """Search the web for information."""<br>    return tavily_client.search(query, max_results=max_results)<br><br>search_tool_definition = function_to_tool_definition(search_web)<br>search_web(query="Python tutorials")<br>``` | ```python<br>@tool<br>def search_web(query: str, max_results: int = 5) -> str:<br>    return tavily_client.search(query, max_results=max_results)<br><br>search_web.tool_definition<br>search_web.execute(query="Python tutorials")<br>``` |

> 实现为两个类：**`BaseTool`（定义接口）** 与 **`FunctionTool`（包装已有函数）**。

#### 4.4.2 BaseTool: The foundation（p109）

**每个工具都继承 `BaseTool` —— 一个抽象基类，定义"什么叫一个工具"**。

三个必备属性：**`name`（标识）、`description`（说明用途）、`tool_definition`（告诉 LLM 怎么用的 schema）**；还必须是**可执行的**，用一个**接收 ExecutionContext + 任意参数的 async `execute` 方法**表示。

```python
# Listing 4.5 BaseTool 抽象类
class BaseTool(ABC):
    """Abstract base class for all tools."""
    def __init__(
        self,
        name: str = None,
        description: str = None,
        tool_definition: Dict[str, Any] = None,
    ):
        self.name = name or self.__class__.__name__
        self.description = description or self.__doc__ or ""
        self._tool_definition = tool_definition

    @property
    def tool_definition(self) -> Dict[str, Any] | None:
        return self._tool_definition

    @abstractmethod
    async def execute(self, context: ExecutionContext, **kwargs) -> Any:
        pass

    async def __call__(self, context: ExecutionContext, **kwargs) -> Any:
        return await self.execute(context, **kwargs)
```

| 设计点 | 说明 |
|---|---|
| **默认值** | 没给 name 就用**类名**；没给 description 就用 **docstring** → **减少创建简单工具时的样板代码** |
| **`tool_definition` property** | 返回告诉 LLM 该工具接受什么参数的 schema。**存为 `_tool_definition` 以便子类在需要时惰性生成** |
| **`execute` 是抽象方法** | 每个工具都必须实现自己的逻辑 |
| **`context` 恒为第一个参数** | **这是启用上下文传播的关键设计决策**：Agent 把 ExecutionContext 传给每一个工具，**工具可以用也可以不用**。**不需要 context 的工具直接忽略它** |
| **`__call__`** | 语法糖：可以写 `tool(context, query="test")` 而不必写 `tool.execute(context, query="test")` |

#### 4.4.3 FunctionTool: Wrapping functions（p110）

`FunctionTool` 是**把现有函数包装成 BaseTool 接口的适配器**。

> [!note] 关键挑战：上下文传播
> Agent 把 ExecutionContext 传给**每一个**工具，但**大多数函数并不期待一个 context 参数**——它们的签名是 `search_web(query: str)`，而不是 `search_web(context: ExecutionContext, query: str)`。

**解法：在初始化时检查每个函数的签名。若函数有 `context` 参数就传；没有就不传。简单函数无需改动，上下文感知的函数则能在需要时访问执行状态。**

```python
# Listing 4.6 FunctionTool 实现
class FunctionTool(BaseTool):
    """Wraps a Python function as a BaseTool."""
    def __init__(
        self,
        func: Callable,
        name: str = None,
        description: str = None,
        tool_definition: Dict[str, Any] = None
    ):
        self.func = func
        self.needs_context = 'context' in inspect.signature(func).parameters
        name = name or func.__name__
        description = description or (func.__doc__ or "").strip()
        tool_definition = tool_definition or self._generate_definition()
        super().__init__(
            name=name,
            description=description,
            tool_definition=tool_definition
        )

    async def execute(self, context: ExecutionContext, **kwargs) -> Any:
        """Execute the wrapped function."""
        if self.needs_context:
            result = self.func(context=context, **kwargs)
        else:
            result = self.func(**kwargs)
        # Handle both sync and async functions
        if inspect.iscoroutine(result):
            return await result
        return result

    def _generate_definition(self) -> Dict[str, Any]:
        """Generate tool definition from function signature."""
        parameters = function_to_input_schema(self.func)
        return format_tool_definition(self.name, self.description, parameters)
```

| 要点 | 说明 |
|---|---|
| **`self.needs_context`** | 通过 `'context' in inspect.signature(func).parameters` 判定 |
| **`execute` 的分派** | `needs_context` 为真 → `self.func(context=context, **kwargs)`；否则 `self.func(**kwargs)` |
| **同步/异步通吃** | `inspect.iscoroutine(result)` 为真就 `await`，否则直接返回 |
| **`_generate_definition`** | **复用第 3 章的 `function_to_input_schema`**，从函数类型提示自动生成 schema |
| **Agent 视角** | **Agent 对所有工具一视同仁，一律传 context；每个工具自己决定是否使用它** |

**使用示例**：

```python
def calculator(expression: str) -> float:
    """Calculate mathematical expressions."""
    return eval(expression)

calc_tool = FunctionTool(calculator)
print(calc_tool.name)           # "calculator"
print(calc_tool.description)    # "Calculate mathematical expressions."
await calc_tool(context, expression="1234 * 5678")  # 7006652
```

**`@tool` 装饰器**（更简洁的等价写法）：

```python
@tool
def calculator(expression: str) -> float:
    """Calculate mathematical expressions."""
    return eval(expression)

@tool(name="web_search", description="Search the internet for information")
def search_web(query: str) -> str:
    """Search the web."""
    return tavily_client.search(query)
```

> [!note] 装饰器要点
> `@tool` **等价于** `calculator = FunctionTool(calculator)`，但语法更干净。
> 它也**接受可选参数来覆盖工具的元数据** —— 可以不用函数的 name 和 docstring，而**指定会出现在发给 LLM 的工具定义里的自定义值**。
> **全书都用 `@tool`**（实现是 `FunctionTool` 的一层薄包装，详见 GitHub 仓库）。

#### 4.4.4 Integrating MCP Tools（p113）

**问题**：Ch3 的 MCP 工具活在外部服务器上，靠 `session.call_tool()` 执行；而 Agent 只认带 `execute()` 的 `BaseTool`。二者的调用协议不同。

**解法（适配器模式）**：为每个 MCP 工具造一个「调服务器」的包装函数，再用 `FunctionTool` 包一层 —— **完全复用已建好的抽象**。

| 组件 | 职责 |
|---|---|
| `load_mcp_tools(connection)` | 连上 MCP server → `list_tools()` → 每个转成 `FunctionTool` → 返回 `list[BaseTool]` |
| `_create_mcp_tool(mcp_tool, connection)` | 单个工具适配：生成 `call_mcp` 闭包 + 显式 `tool_definition` |

```python
# Listing 4.7 Loading tools from MCP servers
async def load_mcp_tools(connection: dict) -> list[BaseTool]:
    """Load tools from an MCP server and convert to FunctionTools."""
    tools = []
    async with stdio_client(StdioServerParameters(**connection)) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            mcp_tools = await session.list_tools()
            for mcp_tool in mcp_tools.tools:
                func_tool = _create_mcp_tool(mcp_tool, connection)
                tools.append(func_tool)
    return tools
```

```python
# Listing 4.8 Creating FunctionTool from the MCP tool
def _create_mcp_tool(mcp_tool, connection: dict) -> FunctionTool:
    """Create a FunctionTool that wraps an MCP tool."""
    async def call_mcp(**kwargs):
        async with stdio_client(StdioServerParameters(**connection)) as (read, write):
            async with ClientSession(read, write) as session:
                await session.initialize()
                result = await session.call_tool(mcp_tool.name, kwargs)
                return _extract_text_content(result)

    tool_definition = {
        "type": "function",
        "function": {
            "name": mcp_tool.name,
            "description": mcp_tool.description,
            "parameters": mcp_tool.inputSchema,
        }
    }
    return FunctionTool(
        func=call_mcp,
        name=mcp_tool.name,
        description=mcp_tool.description,
        tool_definition=tool_definition
    )
```

> [!question] 为什么这里要**显式传** `tool_definition`，而不是让 `FunctionTool` 自动生成？
> 因为被包装的 `call_mcp(**kwargs)` 签名里没有任何有意义的类型信息（只有 kwargs），自动推导会得到一个空 schema；而 MCP server 已经通过 `mcp_tool.inputSchema` 提供了完整 schema，直接用它即可。

**混合本地工具与远程工具（p115）**：Agent 完全不知道（也不需要知道）哪些是本地函数、哪些在调远程 MCP 服务器 —— 因为它们都实现了同一个 `BaseTool` 接口。

```python
connection = {
    "command": "npx",
    "args": ["-y", "tavily-mcp@latest"],
    "env": {"TAVILY_API_KEY": os.getenv("TAVILY_API_KEY")}
}
mcp_tools = await load_mcp_tools(connection)
agent = Agent(
    model=LlmClient(model="gpt-5"),
    tools=[calculator, *mcp_tools],
    instructions="You are a helpful assistant."
)
```

> [!note] A NOTE ON CONNECTION MANAGEMENT（p116）
> 上述实现**每次工具调用都新建一条连接**。好处是简单易懂；代价是额外的连接开销。生产系统里 MCP 工具被频繁调用时，应改为**维护持久 session**，避免反复握手/初始化。

> [!tip] 抽象层到这里带来的收益总结
> 本地函数、MCP 工具、后续 Ch8 的 **E2B** 沙箱工具、Ch9 的 [[A2A]] 远程 agent —— 全部统一为 `BaseTool`。Agent 主循环**一次也不用改**。这就是 Ch4 这一整套抽象的真正目的。

### 4.5 LLM Communication layer（p116）

`ExecutionContext` 存状态、`BaseTool` 统一工具，还差第三块：**与 LLM 通信的层**。它负责在「我们的内部数据结构」和「LLM API 的请求格式」之间做翻译。

#### 4.5.1 Why a communication layer?（p116）

**两个动机**：

1. **格式翻译**：ExecutionContext 里是 **Event 列表**，每个 Event 装着 **Messages / ToolCalls / ToolResults** 等 ContentItem；而 **LLM API 期望的是特定消息格式——带 role 和 content 的字典列表**。**必须有人在这两种表示之间做翻译。**
2. **provider 多样性**：虽然用 LiteLLM 屏蔽了大部分 provider 差异（第 2 章），我们仍需**一致地构造请求、并把响应解析成标准格式**。**没有这一层，翻译逻辑会散落在 Agent 类各处，难以维护和扩展。**

**解法是三个组件协同工作**：

| 组件 | 职责 |
|---|---|
| **`LlmRequest`** | **打包我们要发送的东西**：instructions、对话内容、可用工具。**它是 API 调用之前"选择与组织信息"的暂存区（staging area）** |
| **`LlmClient`** | **处理真正的 API 通信**：把 `LlmRequest` 转换成 LLM API 期望的格式、发起调用、把响应转换回来 |
| **`LlmResponse`** | **标准化我们收到的东西**：无论用哪个 provider，响应都以**同一种我们的 Agent 能处理的格式**返回 |

> [!note] 关注点分离
> `LlmRequest` **完全不知道** API 格式；`LlmClient` **完全不知道** ExecutionContext。**每一块只做好一件事。**

#### 4.5.2 LlmRequest: Selecting what to send（p117）

`LlmRequest` 是**从 agent 到 LLM 的出向闸门**，持有单次 LLM 调用所需的一切，组织成四个组件：

```python
# Listing 4.9 LlmRequest 类
class LlmRequest(BaseModel):
    """Request object for LLM calls."""
    instructions: List[str] = Field(default_factory=list)
    contents: List[ContentItem] = Field(default_factory=list)
    tools: List[BaseTool] = Field(default_factory=list)
    tool_choice: Optional[str] = None
```

| 字段 | 说明 |
|---|---|
| **`instructions`** | 存放 **system prompt 片段**。**不是单一整块 prompt，而是允许多条指令字符串被组合起来**。这种灵活性在指令来自不同来源时很有用：**基础 agent 指令、任务专属指引、或动态生成的上下文** |
| **`contents`** | **对话历史**，以 `ContentItem` 对象形式：用户与 assistant 的 Messages、LLM 请求的 ToolCalls、执行产生的 ToolResults。**这是 LLM 用来理解当前状况的核心上下文** |
| **`tools`** | 可用工具，以 `BaseTool` 实例列表形式。**`LlmClient` 在构造 API 请求时会抽取它们的定义** |
| **`tool_choice`** | 控制 LLM 如何选择工具：**`"auto"` 让 LLM 自由决定**；**`"required"` 强制使用工具** —— **这在 4.6 节的结构化输出中变得重要** |

> [!warning] 关键：`LlmRequest` 里**没有**什么
> **它不持有 ExecutionContext 或 Events 的引用。**
> **由 Agent 负责从 ExecutionContext 抽取相关信息并打包进 `LlmRequest`。**
> **这个分离是刻意的**：它让 `LlmRequest` 成为一个**简单的数据容器**，同时**把"上下文选择"的逻辑留在 Agent 里——那才是它该在的地方**。

> [!abstract] 上下文工程的落点（原文明确）
> **这就是上下文工程发生的地方。**
> 4.6 节将在 Agent 类里实现 **`_prepare_llm_request()`**，它决定 **ExecutionContext 里的哪些信息进入每一次 `LlmRequest`**。
> **目前：我们会把所有 events 扁平化进 contents。到第 6 章，这里将成为 memory 与上下文管理策略的扩展点。**

#### 4.5.3 LlmResponse: Standardizing what we receive（p118）

| 字段 | 类型 | 用途 |
|---|---|---|
| `content` | `List[ContentItem]` | LLM 产出：一个文本 `Message`、一个或多个 `ToolCall`，**或两者兼有** |
| `error_message` | `Optional[str]` | 失败信息（网络/限流/非法请求）**存下来而不是抛异常**，让 Agent 能优雅处理（重试 / 告知用户） |
| `usage_metadata` | `Dict[str, Any]` | token 消耗，用于成本管理与调试；Ch10 详细讲监控与成本追踪 |

```python
# Listing 4.10 LlmResponse class
class LlmResponse(BaseModel):
    """Response object from LLM calls."""
    content: List[ContentItem] = Field(default_factory=list)
    error_message: Optional[str] = None
    usage_metadata: Dict[str, Any] = Field(default_factory=dict)
```

> [!tip] 为什么用 `content: List[ContentItem]` 而不是 `Optional[str]`
> 因为 LLM 一次响应可能**同时**带文本和多个 tool call。用统一的 `ContentItem` 判别联合（4.3 定义）表达，数据模型从头到尾一致，不需要在下游做特判。

#### 4.5.4 LlmClient: The provider adapter（p118）

`__init__(model, **config)`：`model` 形如 `"gpt-5-mini"` / `"anthropic/claude-sonnet-4-5"`，`config` 收 `temperature`、`max_tokens` 等。

`generate()` 三步走：**① `_build_messages()` 构造 messages → ② 列表推导抽 tool definitions → ③ `acompletion()` 调用 + `_parse_response()`**。任何异常都被 `except` 捕获，**转成 `LlmResponse(error_message=...)` 返回，绝不崩溃**。

```python
# Listing 4.11 LlmClient class
class LlmClient:
    """Client for LLM API calls using LiteLLM."""
    def __init__(self, model: str, **config):
        self.model = model
        self.config = config

    async def generate(self, request: LlmRequest) -> LlmResponse:
        """Generate a response from the LLM."""
        try:
            messages = self._build_messages(request)
            tools = [t.tool_definition for t in request.tools] if request.tools else None
            response = await acompletion(
                model=self.model,
                messages=messages,
                tools=tools,
                **({"tool_choice": request.tool_choice} if request.tool_choice else {}),
                **self.config
            )
            return self._parse_response(response)
        except Exception as e:
            return LlmResponse(error_message=str(e))
```

**BUILDING MESSAGES —— 最核心的翻译难点（p119-120）**

OpenAI API 要求「assistant 文本消息」和它发起的「tool_calls」在**同一个 message 对象**里；而我们（4.3）把它们存成了**独立的 ContentItem**。所以要做合并。

```python
# Listing 4.12 Building messages for LLM API
def _build_messages(self, request: LlmRequest) -> List[dict]:
    """Convert LlmRequest to API message format."""
    messages = []
    for instruction in request.instructions:
        messages.append({"role": "system", "content": instruction})
    for item in request.contents:
        if isinstance(item, Message):
            messages.append({"role": item.role, "content": item.content})
        elif isinstance(item, ToolCall):
            tool_call_dict = {
                "id": item.tool_call_id,
                "type": "function",
                "function": {
                    "name": item.name,
                    "arguments": json.dumps(item.arguments)
                }
            }
            # Append to previous assistant message if exists
            if messages and messages[-1]["role"] == "assistant":
                messages[-1].setdefault("tool_calls", []).append(tool_call_dict)
            else:
                messages.append({
                    "role": "assistant",
                    "content": None,
                    "tool_calls": [tool_call_dict]
                })
        elif isinstance(item, ToolResult):
            messages.append({
                "role": "tool",
                "tool_call_id": item.tool_call_id,
                "content": str(item.content[0]) if item.content else ""
            })
    return messages
```

| ContentItem | 转换规则 | 关键点 |
|---|---|---|
| `Message` | 直接 `{role, content}` | `instructions` 先以 `system` 角色入列 |
| `ToolCall` | 打包成 `{id, type:"function", function:{name, arguments}}` | **arguments 要 `json.dumps`**（API 收字符串）；若上一条是 assistant 消息则 **append 进它的 `tool_calls`**，否则新建 `{"role":"assistant","content":null,...}` |
| `ToolResult` | `{role:"tool", tool_call_id, content}` | 用 `tool_call_id` 回指来源调用；content 取 `item.content[0]` 并 `str()` |

> [!warning] 这里的隐含假设
> 「ToolCall 必定紧跟在 assistant 消息之后」依赖的是**我们的 Agent 把同一次 LLM 响应的内容连续存入**这一约定。如果将来做了上下文裁剪（Ch6）把中间消息删掉，可能出现 ToolCall 孤立 → 会走到 `else` 分支造一个 `content: None` 的 assistant 消息。裁剪时必须**成对**处理 ToolCall/ToolResult，否则 API 会报「tool_call_id 没有对应结果」。

**PARSING RESPONSES（p120-121）**

```python
# Listing 4.13 Parsing LLM API response
def _parse_response(self, response) -> LlmResponse:
    """Convert API response to LlmResponse."""
    choice = response.choices[0]
    content_items = []
    if choice.message.content:
        content_items.append(Message(
            role="assistant",
            content=choice.message.content
        ))
    if choice.message.tool_calls:
        for tc in choice.message.tool_calls:
            content_items.append(ToolCall(
                tool_call_id=tc.id,
                name=tc.function.name,
                arguments=json.loads(tc.function.arguments)
            ))
    return LlmResponse(
        content=content_items,
        usage_metadata={
            "input_tokens": response.usage.prompt_tokens,
            "output_tokens": response.usage.completion_tokens,
        }
    )
```

- 只取 `choices[0]`（`n=1` 的约定）。
- 文本 → `Message`；tool calls → `ToolCall`（`arguments` 要 `json.loads` 反解成 dict）。
- 两个 `if` 是**并列而非互斥**：一次响应可以同时产出文本 + 工具调用。

> [!info] 建议复习原书图表：第 117 页 - LlmRequest / LlmClient / LlmResponse 组件关系图
> 三件套的边界：`LlmRequest`（选择发什么）→ `LlmClient`（翻译 + 调用）→ `LlmResponse`（统一收什么）。记住"谁不知道谁"：Request 不懂 API、Client 不懂 ExecutionContext。

#### 4.5.5 Putting it together（p122）

```python
# Listing 4.14 Using the LLM communication layer
from scratch_agents import LlmClient, LlmRequest, Message

# Create client
client = LlmClient(model="gpt-5-mini")
# Build request
request = LlmRequest(
    instructions=["You are a helpful assistant."],
    contents=[Message(role="user", content="What is 2 + 2?")],
)
# Generate response
response = await client.generate(request)
# Response contains the answer
for item in response.content:
    if isinstance(item, Message):
        print(item.content)  # "4"
```

> [!abstract] 一句话概括 4.5
> `LlmRequest` 决定**发什么**，`LlmClient` 决定**怎么发**，`LlmResponse` 统一**收回来什么**。三层解耦，每层只做一件事。

### 4.6 Implementing the agent（p122）

三块基建已就位：`ExecutionContext`（状态）+ `BaseTool`（工具）+ `LlmClient`（通信）→ 现在做**编排者 Agent**。

> [!info] 建议复习原书图表：第 123 页 - 图 4.4 Agent implementation roadmap
> 五个核心方法的执行流：`_setup_tools()` 注册工具 → `run()` 建 `ExecutionContext` 并循环调 `step()` → 每个 `step()` 是一个 think-act 循环：`think()` 问 LLM 决定下一步，`act()` 执行被请求的工具。**这是全书最重要的一张结构图。**

**五个方法的实现顺序**：

| # | 方法 | 职责 |
|---|---|---|
| 1 | `_setup_tools()` | 注册工具，把 list 转成 dict 便于查找 |
| 2 | `run()` | 入口：接收用户请求 → 管理执行循环 → 返回最终结果 |
| 3 | `step()` | 一个完整的 think-act 循环，每轮交互都更新 `ExecutionContext` |
| 4 | `think()` | 调 LLM 分析现状、决定下一步动作 |
| 5 | `act()` | 执行 LLM 选中的工具并捕获结果 |

本节的产出：一个能解决多步问题的可用 agent，外加**结构化输出**（返回 **Pydantic** 模型而非自由文本）。

#### 4.6.1 Agent class structure（p123）

```python
# Listing 4.15 Agent class constructor
class Agent:
    def __init__(
        self,
        model: LlmClient,
        tools: List[BaseTool] = None,
        instructions: str = "",
        max_steps: int = 10,
    ):
        self.model = model
        self.instructions = instructions
        self.max_steps = max_steps
        self.tools = self._setup_tools(tools or [])
```

```python
# Listing 4.16 Setting up agent tools
def _setup_tools(self, tools: List[BaseTool]) -> List[BaseTool]:
    return tools
```

| 构造参数 | 作用 |
|---|---|
| `model` | `LlmClient` 实例，负责 LLM 通信 |
| `tools` | `BaseTool` 列表 |
| `instructions` | 系统提示，定义 agent 行为 |
| `max_steps` | **安全上限**，防止 agent 反复调工具却不收敛的死循环（默认 10） |

> [!tip] `_setup_tools()` 现在是恒等函数，为什么还要它？
> 它是**扩展点**：将来加默认工具（如内置计算器、时间查询）、工具过滤、工具名冲突处理，都改这一处，不用动构造函数。
> **注意原文的小出入**：4.6 开头说 "`_setup_tools()` 把 list 转成 dictionary 便于查找"，但 Listing 4.16 的实现**直接原样返回 list**；真正的 name→tool 字典是在 `act()` 里临时构建的（见 4.6.4）。两处描述不一致，以代码为准。

#### 4.6.2 The run() Method（p124）

`AgentResult` 把**最终输出**和**完整 `ExecutionContext`** 捆在一起返回 —— 这样调用方能回看每一步，调试和分析极有价值。

```python
# Listing 4.17 AgentResult dataclass
@dataclass
class AgentResult:
    """Result of an agent execution."""
    output: str | BaseModel
    context: ExecutionContext
```

```python
# Listing 4.18 Agent run method
async def run(
    self, 
    user_input: str, 
    context: ExecutionContext = None
) -> str:
    # Create or reuse context
    if context is None:
        context = ExecutionContext()
    # Add user input as the first event
    user_event = Event(
        execution_id=context.execution_id,
        author="user",
        content=[Message(role="user", content=user_input)]
    )
    context.add_event(user_event)
    # Execute steps until completion or max steps reached
    while not context.final_result and context.current_step < self.max_steps:
        await self.step(context)
    # Check if the last event is a final response
    last_event = context.events[-1]
    if self._is_final_response(last_event):
        context.final_result = self._extract_final_result(last_event)
    return AgentResult(output=context.final_result, context=context)
```

**执行流程**：建/复用 context → 用户输入包成 `Event(author="user")` 入列 → `while` 循环调 `step()`（条件是 `not final_result` 且 `current_step < max_steps`）→ 检查最后一个 event 是否终局 → 抽结果 → 返回 `AgentResult`。

**完成判定（Listing 4.19）**：

```python
def _is_final_response(self, event: Event) -> bool:
    """Check if this event contains a final response."""
    has_tool_calls = any(isinstance(c, ToolCall) for c in event.content)
    has_tool_results = any(isinstance(c, ToolResult) for c in event.content)
    return not has_tool_calls and not has_tool_results

def _extract_final_result(self, event: Event) -> str:
    for item in event.content:
        if isinstance(item, Message) and item.role == "assistant":
            return item.content
    return None
```

> [!abstract] "什么是最终答案" —— 靠**结构**判定而非靠内容
> 一个 event 既不含 `ToolCall` 也不含 `ToolResult` ⇒ LLM 直接给了答案 ⇒ 终局。这是个很聪明的判别式：不依赖关键词、不依赖 LLM 自述"我完成了"。

**用法**：

```python
result = await agent.run("What is 1234 * 5678?")
print(result.output)                # "7006652"
print(result.context.current_step)  # 用掉的步数
```

> [!warning] `run()` 的两个边界情况（原文未显式处理，复习时注意）
> 1. 若 `max_steps` 用尽仍无 `final_result`，`context.final_result` 保持 `None` → `AgentResult.output = None`，**不会报错**，调用方要自己判空。
> 2. `while` 循环内只调 `step()`，而 `final_result` 只在循环**外**被设置一次 —— 实际是靠 `step()` 里 `context.increment_step()` 推进 + `current_step < max_steps` 终止。也就是说 **每轮都必然跑到 max_steps 或上下文被外部设置 final_result**，请对照 GitHub 仓库确认最新版是否把判定移进了循环。
> 3. 返回类型标注写的是 `-> str`，但实际返回 `AgentResult`；且 `AgentResult.output` 类型是 `str | BaseModel`。**原书标注与实现不一致。**

#### 4.6.3 The step() method（p126）

一次完整的 think-act 循环：

```python
# Listing 4.20 Agent step method
async def step(self, context: ExecutionContext):
    # Prepare what to send to the LLM
    llm_request = self._prepare_llm_request(context)
    # Get LLM's decision
    llm_response = await self.think(llm_request)
    # Record LLM response as an event
    response_event = Event(
        execution_id=context.execution_id,
        author=self.name,
        content=llm_response.content,
    )
    context.add_event(response_event)
    # Execute tools if the LLM requested any
    tool_calls = [c for c in llm_response.content if isinstance(c, ToolCall)]
    if tool_calls:
        tool_results = await self.act(context, tool_calls)
        tool_event = Event(
            execution_id=context.execution_id,
            author=self.name,
            content=tool_results,
        )
        context.add_event(tool_event)
    context.increment_step()
```

> [!note] 一次 `step()` 最多往 context 里加 **两个** Event
> ① LLM 响应 event（含 Message 和/或 ToolCall）；② 工具结果 event（含 ToolResult，仅当有 tool call 时）。
> 注意 `step()` 里出现 `self.name`，但 Listing 4.15 的构造函数**没有设置 `self.name`** —— 这是原书代码的遗漏，仓库版本里应补上 `self.name`（通常默认 `"agent"`）。

**`_prepare_llm_request()`（Listing 4.21）**：见下方代码块，把所有 event 展平成 content 列表，配上 instructions 和 tools，`tool_choice="auto"`。

```python
# Listing 4.21 Preparing LLM request from context
def _prepare_llm_request(self, context: ExecutionContext) -> LlmRequest:
    # Flatten events into content items
    flat_contents = []
    for event in context.events:
        flat_contents.extend(event.content)
    return LlmRequest(
        instructions=[self.instructions] if self.instructions else [],
        contents=flat_contents,
        tools=self.tools,
        ...
```

        tool_choice="auto" if self.tools else None,
    )
```

> [!abstract] **核心区分：`ExecutionContext` vs `LlmRequest`（p128）**
> - `ExecutionContext` = **完整执行历史**（全量，永不丢）
> - `LlmRequest` = **你选择发给 LLM 的那部分**
>
> 目前是把全部都发出去；但这个**分离点就是 context engineering 的落点**。你可以：摘要旧消息、丢弃无关的 tool result、注入额外信息 —— 全部只需改 `_prepare_llm_request()`，**不动原始 context**。这正是 [[Context Rot]]、"Lost in the Middle" 的应对位置（Ch6 展开）。
```

#### 4.6.4 The think() and act() methods（p128）

```python
# Listing 4.22 Agent think method
async def think(self, llm_request: LlmRequest) -> LlmResponse:
    return await self.model.generate(llm_request)
```

> [!note] `think()` 故意做到极简
> 请求构造的复杂度全在 `_prepare_llm_request()`，响应解析的复杂度全在 `LlmClient`。`think()` 只负责"把请求交给 client 并把响应原样返回" —— 单一职责。

```python
# Listing 4.23 Agent act method
async def act(
    self, 
    context: ExecutionContext, 
    tool_calls: List[ToolCall]
) -> List[ToolResult]:
    tools_dict = {tool.name: tool for tool in self.tools}
    results = []
    for tool_call in tool_calls:
        if tool_call.name not in tools_dict:
            raise ValueError(f"Tool '{tool_call.name}' not found")
        tool = tools_dict[tool_call.name]
        try:
            output = await tool(context, **tool_call.arguments)
            results.append(ToolResult(
                tool_call_id=tool_call.tool_call_id,
                name=tool_call.name,
                status="success",
                content=[output],
            ))
        except Exception as e:
            results.append(ToolResult(
                tool_call_id=tool_call.tool_call_id,
                name=tool_call.name,
                status="error",
                content=[str(e)],
            ))
    return results
```

| 要点 | 说明 |
|---|---|
| name → tool 查找 | 在 `act()` 里现建 `tools_dict`（**不是在 `_setup_tools()` 里**，与 4.6 开头描述不符，见上文 warning） |
| 未知工具 | `raise ValueError`（**唯一直接抛异常的地方**；LLM 幻觉出不存在工具名时可以快速失败） |
| 传 context | `await tool(context, **tool_call.arguments)` —— 每个工具都能拿到执行状态（4.4 的 `needs_context` 在这里生效） |
| 错误处理 | 每次执行包 try-except，失败转成 `ToolResult(status="error", content=[str(e)])`，**不崩整个 agent** |

> [!abstract] 工具失败 = 对话历史的一部分（p129）
> 失败信息会作为 `ToolResult(status="error")` 进入历史，**下一轮 LLM 能看到这次失败并自行调整**：换个工具、改写查询、换条路。这正是 [[ReAct]] 模式的关键优势 —— **agent 能从失败中恢复，而不是整体停摆**。
> 对比：C2 里的 GAIA 实验（纯 workflow）一旦某步失败就是该题失败。

### 4.7 Adding structured output（p130）

**问题**：第 2 章我们用结构化输出（`GaiaOutput` + `response_format`）测试 LLM，**对独立的 LLM 调用效果很好**。但 4.6 节的 Agent **只返回自由文本** —— `_extract_final_result()` 只是从 assistant 消息里抽文本。**对话场景够用，但许多生产场景需要下游系统能可靠解析的结构化数据。**

例：分析客户反馈的 agent，你需要的是 `sentiment: "positive"` + `confidence: 0.85`，而不是一句 "The sentiment is positive with a confidence of 85%"。**自由文本需要脆弱的解析逻辑，而 LLM 换个说法就可能让它崩掉。**

> [!note] 本节的两个目的
> ① **通过修改核心方法，强化你对 Agent 架构的理解**；② **学会一种"给 agent 扩展新特性"的模式**。

#### 4.7.1 The approach: Tools as output formatters（p130）

> [!abstract] 关键洞察：把工具当成输出格式化器
> **我们可以复用已有的 tool-calling 基础设施来强制结构化输出。**
> **不是让 LLM 生成自由文本再去解析成结构，而是：创建一个特殊的工具，它把我们期望的输出 schema 作为自己的输入。当 agent 需要提供最终答案时，它就用"符合结构的参数"调用这个工具 → 保证类型安全与格式合规。**

**三个优势**：

1. **复用已有的 tool-calling 机制** → 实现简单且一致。
2. **利用 LLM 在 tool calling 上的大量训练**来保证格式正确 —— **LLM 已经知道如何生成匹配 schema 的合法 JSON，我们只是给它一个"匹配我们期望输出结构"的 schema**。
3. **无需改动 agent 核心逻辑**。

**需要修改的五个方法（原文表格，必背）**：

| Method | Role | Modification |
|---|---|---|
| **`__init__`** | 存储配置 | 增加 **`output_type`** 参数 |
| **`_setup_tools()`** | 准备可用工具 | **动态创建 `final_answer` 工具** |
| **`_prepare_llm_request()`** | 为 LLM 打包上下文 | **需要结构化输出时强制使用工具** |
| **`_is_final_response()`** | 检测完成 | **检查 `final_answer` 工具是否成功** |
| **`_extract_final_result()`** | 抽取答案 | **从 ToolResult 返回 Pydantic 模型** |

#### 4.7.2 Modifying the agent（p131）

**① Constructor（Listing 4.24）**

```python
class Agent:
    def __init__(
        self,
        model: LlmClient,
        tools: List[BaseTool] = None,
        instructions: str = "",
        max_steps: int = 10,
        output_type: Optional[Type[BaseModel]] = None,  # New parameter
    ):
        self.model = model
        self.instructions = instructions
        self.max_steps = max_steps
        self.output_type = output_type
        self.output_tool_name = None  # Will be set if output_type provided
        self.tools = self._setup_tools(tools or [])
```

- `output_type`：一个 **Pydantic model 类**（不是实例），定义期望输出结构
- `output_tool_name`：记录动态创建工具的名字，**后续三个方法都靠它判断"是否处于结构化输出模式"**

**② 动态创建 final_answer 工具（Listing 4.25）**

```python
def _setup_tools(self, tools: List[BaseTool]) -> List[BaseTool]:
    if self.output_type is not None:
        @tool(
            name="final_answer",
            description="Return the final structured answer matching the required schema."
        )
        def final_answer(output: self.output_type) -> self.output_type:
            return output
        tools = list(tools)  # Create a copy to avoid modifying the original
        tools.append(final_answer)
        self.output_tool_name = "final_answer"
    return tools
```

> [!tip] 三处细节
> 1. **闭包捕获** `self.output_type`：函数签名 `output: self.output_type` 在定义时就把具体 model 类固定住了。
> 2. `@tool` 装饰器**自动完成 Pydantic 校验**：`FunctionTool._generate_definition()` 会把 model 转成 JSON Schema，因此任何对 `final_answer` 的调用都必须提供匹配 schema 的数据。
> 3. `tools = list(tools)` **复制一份再 append**，避免污染调用方传入的原始列表（副作用控制）。

**③ 强制使用工具（Listing 4.26）**

```python
def _prepare_llm_request(self, context: ExecutionContext) -> LlmRequest:
    flat_contents = []
    for event in context.events:
        flat_contents.extend(event.content)
    # Determine tool choice strategy
    if self.output_tool_name:
        tool_choice = "required"  # Force tool usage for structured output
    elif self.tools:
        tool_choice = "auto"
    else:
        tool_choice = None
    return LlmRequest(
        instructions=[self.instructions] if self.instructions else [],
        contents=flat_contents,
        tools=self.tools,
        tool_choice=tool_choice,
    )
```

| `tool_choice` | 条件 | 含义 |
|---|---|---|
| `"required"` | 有 output tool | **强制** LLM 必须调工具（否则它可能会直接用文本作答，绕过结构化） |
| `"auto"` | 有工具但无 output_type | LLM 自由决定 |
| `None` | 无工具 | 不传该参数 |

> [!question] 为什么必须 `tool_choice="required"`？
> 因为结构化输出的唯一出口就是 `final_answer` 工具。若允许 "auto"，LLM 可能直接输出自由文本 → `_is_final_response()` 永远等不到 `final_answer` 的成功结果 → 循环空转到 `max_steps`。

**④ 判定完成（Listing 4.27）**

```python
def _is_final_response(self, event: Event) -> bool:
    if self.output_tool_name:
        # For structured output: check if final_answer tool succeeded
        for item in event.content:
            if (isinstance(item, ToolResult) 
                and item.name == self.output_tool_name 
                and item.status == "success"):
                return True
        return False
    # Original logic for free-text responses
    has_tool_calls = any(isinstance(c, ToolCall) for c in event.content)
    has_tool_results = any(isinstance(c, ToolResult) for c in event.content)
    return not has_tool_calls and not has_tool_results
```

**⑤ 抽取结构化结果（Listing 4.28）**

```python
def _extract_final_result(self, event: Event) -> str | BaseModel:
    if self.output_tool_name:
        # Extract structured output from final_answer tool result
        for item in event.content:
            if (isinstance(item, ToolResult) 
                and item.name == self.output_tool_name 
                and item.status == "success" 
                and item.content):
                return item.content[0]
    # Original logic for free-text responses
    for item in event.content:
        if isinstance(item, Message) and item.role == "assistant":
            return item.content
    return None
```

> [!note] 返回的是 **Pydantic 模型实例**，不是字符串
> `item.content[0]` 就是 `final_answer` 工具 `return output` 的那个对象 —— 已经过校验，调用方可直接 `result.sentiment` 访字段，有完整类型安全与 IDE 补全。

#### 4.7.3 Using structured output in practice（p135）

```python
# Listing 4.29 Using structured output in practice
from pydantic import BaseModel
from typing import Literal, List

class SentimentAnalysis(BaseModel):
    sentiment: Literal["positive", "negative", "neutral"]
    confidence: float
    key_phrases: List[str]

agent = Agent(
    model=LlmClient(model="gpt-5-mini"),
    tools=[],
    instructions="Analyze the sentiment of the provided text.",
    output_type=SentimentAnalysis
)
result = await agent.run("This product exceeded my expectations! Highly recommend.")
print(f"Sentiment: {result.sentiment}")      # "positive"
print(f"Confidence: {result.confidence}")    # 0.92
print(f"Key phrases: {result.key_phrases}")  # ["exceeded expectations", "highly recommend"]
```

> [!note] 注意这里是 `result.sentiment` 而不是 `result.output.sentiment`
> 与 Listing 4.34（`result.output.final_answer`）用法不一致。**推测**：`AgentResult` 可能实现了 `__getattr__` 转发，或 Listing 4.29 是简化写法。以仓库实际代码为准 —— 复习时留意这个不一致。

> [!tip] 这个模式的扩展性
> 研究摘要、数据抽取、报表字段…… 只要定义输出 schema 即可，**完全不用改 agent 核心逻辑**。这是"用工具做输出格式化"相较 `response_format` 的最大优势：后者只对单次调用有效，前者对**多步 agent 的最终输出**有效。

### 4.8 Testing with the GAIA benchmark（p136）

Ch2 直接测裸 LLM → 准确率低（大部分题需要 LLM 没有的信息）。现在给 Agent 装上工具，看效果。

#### 4.8.1 From LLM to agent（p136）

**评测装置基本复用 Ch2**：`GaiaOutput`、`gaia_prompt`、`is_correct()`、experiment runner 结构都照搬。**唯一区别是解题者**：不再是单次 `acompletion()`，而是带工具的 `agent.run()`。

```python
# Listing 4.30 Loading MCP tools for GAIA
from scratch_agents.tools import load_mcp_tools

tavily_connection = {
    "command": "npx",
    "args": ["-y", "tavily-mcp@latest"],
    "env": {"TAVILY_API_KEY": os.getenv("TAVILY_API_KEY")}
}
mcp_tools = await load_mcp_tools(tavily_connection)
```

```python
# Listing 4.31 Creating GAIA evaluation agent
def create_gaia_agent(model: str, tools: list) -> Agent:
    return Agent(
        model=LlmClient(model=model),
        tools=tools,
        instructions=gaia_prompt,
        output_type=GaiaOutput,
        max_steps=15,
    )
```

> [!note] 三个关键配置
> `instructions=gaia_prompt`（Ch2 那套提示词复用）、`output_type=GaiaOutput`（结构化输出，复用 4.7）、`max_steps=15`（比默认 10 宽松，因为要多轮检索）。

```python
# Listing 4.32 Solving problems with an agent
SEMAPHORE = asyncio.Semaphore(3)

async def solve_problem(agent: Agent, question: str) -> AgentResult:
    async with SEMAPHORE:
        return await agent.run(question)
```

```python
# Listing 4.33 Running GAIA experiment
models = [
    "gpt-5",
]
results = await run_experiment(
    problems=list(problems),
    models=models,
    tools=mcp_tools,
)
```

> [!abstract] 信号量语义变了（p137）
> Ch2 的 `Semaphore` 限的是**单次 LLM 调用**的并发；现在限的是**并发的 Agent 执行数**。因为一次 `agent.run()` 内部可能触发**多次** LLM 调用（思考 + 用工具），所以必须限制并行解题数，避免打爆 API 限额。这是**Context Engineering**里 Reduce/Isolate 之外工程层面的必要节流。

其余 pipeline（`evaluate_single()`、`run_experiment()`）与 Ch2 同构，唯一调整是**答案从 `result.output` 取**，不再手工解析 LLM 响应。

#### 4.8.2 Results（p137）

**DEBUGGING WITH EXECUTION TRACES**

```python
# Listing 4.34 Debugging with execution traces
from scratch_agents.utils import display_trace

result = await agent.run(
    "If Eliud Kipchoge could maintain his marathon pace, "
    "how many thousand hours to reach the Moon?"
)
print(f"Answer: {result.output.final_answer}")
print(f"Steps: {result.context.current_step}")
display_trace(result.context)
```

> [!tip] 为什么 `AgentResult` 要带上整个 `ExecutionContext`
> 失败时你能**精确定位是哪一步出错**（检索词不对？工具报错？推理跑偏？）。`display_trace()` 是 Jupyter 里的可视化工具。这是"[[ReAct]] 可观测"的直接红利 —— 对比 Ch2 的裸 LLM 调用，失败只有一个错误答案，无从下手。

**THE IMPACT OF WEB SEARCH TOOLS（p138）**

受控实验：10 道 GAIA Level 1 且官方标注**需要联网**的题目，对比有/无 web search 工具，底层模型均为 `gpt-5`。

| Condition | Correct | Total cost |
|---|---|---|
| With web search | **7/10** | $1.89 |
| Without web search | **2/10** | $0.26 |

> [!abstract] 结论：+50 个百分点（70% vs 20%），代价是成本约 7 倍（$1.89 vs $0.26）
> - 有搜索：能从 Wikipedia、学术论文、各类网页取回**当前**信息
> - 无搜索：只能答中那些信息"恰好在训练数据里"的题
> - 失败模式（无搜索）：要么**承认不会**（`is_solvable=False`），要么**幻觉出错误答案**

> [!info] 建议复习原书图表：第 138 页 - 表（With/Without web search 对比）
> 核心结论：工具不是"锦上添花"，而是决定了 agent 能力边界；但**每一次能力跃升都对应明确的成本**，成本-收益必须一起看（Ch10 系统化讲这个）。

具体例子：问 Mercedes Sosa 在 2000-2009 年间的录音室专辑数 —— 有搜索的 agent 从 Wikipedia 查到 **3 张**并答对；无搜索的 agent 猜 **4**。

> [!note] 与 Ch2 的呼应
> Ch2 p73-74 的 Kipchoge 马拉松配速题目（Wikipedia 2:01:09 vs BBC 2:01:39 数据冲突）就是这类"需要外部事实"的典型。到 Ch4 有了搜索工具，这类题才真正可解。

**REMAINING CHALLENGES（p138-139）**

web search 大幅提升检索类任务，但**大量 GAIA 题带附件**：PDF、电子表格、图片、音频 —— 当前 agent 完全无法处理。

> [!question] 为什么这是硬伤？
> GAIA Level 1 里"必须处理附件"占了相当比例，绕过它们就等于放弃整块分数。Ch5 就来解决这个：文件处理工具（读 PDF / 解析表格 / 分析图像 / 转录音频）。

### 4.9 Summary（p139）

> [!note] 本章总结（原文要点重排）
> 1. **[[ReAct]]（Reasoning + Acting）是现代 AI agent 背后的基础模式**：LLM 在"推理自己需要什么"与"采取行动去获取"之间交替。**现代实现用 tool calling 取代了脆弱的文本解析。**
> 2. **ExecutionContext 集中管理全部执行状态**：events、步数、execution ID、以及灵活的 state 存储。**这个设计简化了方法签名，并支持把上下文传播给需要访问执行状态的工具。**
> 3. **通过 BaseTool 与 FunctionTool 的工具抽象为所有工具提供一致接口**。**`@tool` 装饰器包装简单函数，`load_mcp_tools()` 集成外部 MCP server**，让 agent 能无缝使用本地与远程工具。
> 4. **LLM 通信层清晰分离关注点**：`LlmRequest` 打包要发什么、`LlmClient` 通过 LiteLLM 处理 API 通信、`LlmResponse` 标准化收回来的东西。**这个分离正是上下文工程发生的地方。**
> 5. **Agent 类通过五个核心方法编排一切**：`_setup_tools()` 准备可用工具、`run()` 管理执行循环、`step()` 执行一次 think-act 周期、`think()` 调用 LLM、`act()` 执行被请求的工具。
> 6. **结构化输出让 agent 能返回类型安全的 Pydantic 模型而非自由文本**。**通过从输出 schema 动态创建 `final_answer` 工具，我们复用已有 tool-calling 基础设施来保证格式合规。**

> [!question] 第 4 章自测
> 1. ReAct 的核心循环是什么？为什么"没有显式 Thought 步骤"仍然算 ReAct？
> 2. 从文本解析到 tool calling 解决了什么脆弱性？
> 3. ExecutionContext 的五个字段分别是什么？为什么"只用 messages 列表"不够？
> 4. `LlmRequest` 与 `ExecutionContext` 为什么要分离？这对上下文工程意味着什么？
> 5. `BaseTool` 的三个属性与两个方法是什么？为什么 `execute` 恒把 context 作为第一个参数？
> 6. `FunctionTool` 如何决定是否把 context 传给被包装的函数？它如何同时支持同步与异步函数？
> 7. MCP 工具如何接入？为什么显式传 `tool_definition` 而不自动生成？
> 8. `LlmRequest` 的四个字段是什么？`tool_choice` 的两种取值含义？
> 9. `_build_messages` 处理 ToolCall 时为什么要"合并到前一个 assistant 消息"？
> 10. Agent 的五个方法各做什么？`run()` 的循环终止条件是什么？`max_steps` 默认多少？
> 11. 工具执行失败时为什么"不抛异常"而是变成 error ToolResult？这对 ReAct 有什么意义？
> 12. 结构化输出要改哪五个方法？为什么用 `tool_choice="required"`？
> 13. 复述 4.8.2 的实验结果（7/10 vs 2/10，$1.89 vs $0.26）及 Mercedes Sosa 的例子。

---

## Part 2: Developing advanced agent capabilities（p140）

> [!abstract] Part 2 要解决的五个缺口（原文逐一列出）
> Part 1 的 agent 在 notebook 里跑得很漂亮，但**一交给真实请求，局限立刻暴露**：
>
> | 缺口 | 表现 | 解决章节 |
> |---|---|---|
> | 知识被冻结在训练数据里 | 没有获取新文档的手段 → 答案会过期 | **第 5 章**（RAG + 文件工具） |
> | 轮次之间什么都不记得 | 无法进行更长的对话 | **第 6 章**（三层记忆） |
> | 难题会把它带偏 | 没有计划就一头扎进去 | **第 7 章**（规划 + 反思） |
> | 代码只能讨论、不能运行 | — | **第 8 章**（沙箱 + Skills） |
> | 需要多种技能的任务压垮单个 agent | — | **第 9 章**（多 agent） |
>
> **第 10 章收尾**：如何系统性地评估最终的 agent 是否真的有效。

> [!note] 贯穿 Part 2 的一条设计原则（原文强调，很重要）
> **每一项新能力都作为"对你已建成的 agent 的可选扩展"落地，而不是重写它。**
> **第 4 章的 agent 在第 10 章结束时仍在运行，只是多了一些"需要时可用"的能力，以及一个用来检验这些能力是否真的有帮助的评估流程。**
> **这正是健康的生产 codebase 成长的方式。**

---

### 第 5 章 Building knowledge bases with RAG（p142）

**本章覆盖**：
- 为什么 agent 需要外部知识库
- 四种检索方式：keyword / vector / graph / structure-based search
- 从零实现向量检索：embeddings、chunking、相似度计算
- 为文件系统探索构建 structure-based search 工具
- 通过 **Callback pattern** 扩展 agent 能力

> [!info] 建议复习原书图表：第 138 页 - 图 5.1
> 定位：Part 2 开始用 **Context Engineering** 的策略增强基础 agent；Ch5 是第一个增强 —— 用 [[RAG]]（Retrieval-Augmented Generation）建知识库。

#### 5.1 The problem of using internal data（p143）

**核心问题**：真实工作环境里有很多 web 搜索解决不了的问题——需要用**非公开数据**：**公司内部文档、项目代码库、个人文件**。
**这些内部数据源遵循与 web 搜索相同的原则：我们需要从海量数据中只找出与当前问题相关的部分，放进上下文。**

##### 5.1.1 The simple case: Single file（p144）

- GAIA 包含**带附件文件**的问题。例：给一个 CSV 文件，问 "What month had the highest sales in this data?"
- **解法很直接：读文件，把整个内容放进上下文。**
- **如果文件只有几百行，它轻松放得进现代 LLM 的上下文窗口。**
- **我们只需给第 4 章的 agent 加一个"读文件"工具，就能解决这类问题。**

##### 5.1.2 What if there are multiple files?（p144）

GAIA 也有**附带 zip 文件**的问题。解压后出现多个文件与文件夹。**问题是：我们事先不知道哪个文件包含答案。**

例：给一个代码归档，问 "What type of database is used in this project?"，解压后得到：

```text
project/
├── README.md
├── requirements.txt
├── src/
│   ├── main.py
│   ├── database.py
│   └── utils.py
├── config/
│   └── settings.json
└── docs/
    └── architecture.md
```

- **答案可能在 `requirements.txt`、也可能在 `database.py`、也可能在 `settings.json`。**
- **把所有文件读进上下文既低效，而且随着文件数增长会变得不可能。**

> [!note] 这里需要的是"探索"（exploration）
> ① **先理解整体结构** → ② **用文件名与文件夹名作为线索，挑出看似相关的文件** → ③ **检查其内容** → ④ **需要时再探索更多文件**。
> **这与开发者探索新代码库的方式完全一致。代码项目特别适合这种做法，因为它们有系统性结构。Claude Code、Cursor、Gemini CLI 正是这样理解代码的。这就是 structure-based search（基于结构的检索）。**

##### 5.1.3 What if the data is large or extensive?（p145）

**structure-based 探索也搞不定的两种情况**：

| 情况 | 例子 |
|---|---|
| **单个文件太大，放不进上下文** | **几万行的日志文件**、大型文档 |
| **文档数量太多** | 公司 wiki 有**数千份文档** → **逐个探索不现实**；而且**公司 wiki 里的信息往往并非系统性组织** |

> **→ 我们需要一种"只选择性检索必要部分"的机制。** 对于"如何连接数据库"这个问题，**不该把几万行代码放进上下文，而应该只找出与数据库相关的部分**。**这就是为什么需要向量搜索或关键词搜索这类检索技术。**

#### 5.2 Types of search methods（p145）

> [!note] [[RAG]] 的定义（原文）
> **RAG（Retrieval-Augmented Generation）正如其名：搜索（Retrieval）必要信息 → 把它加入（Augmented）LLM 输入 → 然后生成（Generation）响应。**
> **不是让 LLM 仅凭自身知识作答，而是让它参考从外部数据中找到的信息来形成回答。**

> [!info] 建议复习原书图表：第 145 页 - 图 5.2（RAG 总体流程）
> 一句话概括：用户问题进来 → 系统先从 Knowledge Base 检索相关信息 → **检索结果连同原始问题一起传给 LLM** → LLM 参考这些信息生成响应；核心结论是**RAG 克服的是 LLM 的知识局限，手段是"把外部信息放进输入"，而不是"改模型"**。

> [!note] 我们早就体验过 RAG
> **通过 web 搜索，LLM 用搜索查询找到相关信息、把结果加进上下文来生成答案 —— 这就是 RAG。**
> **广义上，RAG 涵盖一切形式的信息检索与利用。本章的差别在于：我们要自己构建检索工具，而不是用现成的。**

> [!info] 建议复习原书图表：第 146 页 - 图 5.3（检索方法类型：External/Internal 仓库 × Keyword/Vector/Graph 检索 × Structure-based 检索）
> 一句话概括：一张分类图把检索方法按"数据在哪（外部/内部）"与"怎么找（关键词/向量/图/结构）"两个维度铺开；核心结论是**没有单一最优检索法，选择取决于数据特征与问题类型**。

##### 5.2.1 Keyword search（p146）

**关键词检索是最传统的检索方法**：通过计算文档中包含的词的**频率与重要性**来评估相关性。**代表性算法：BM25 与 TF-IDF。**

| 算法 | 机制 |
|---|---|
| **TF-IDF**（Term Frequency-Inverse Document Frequency） | **两个指标的乘积**：词在文档内出现得多频繁（**TF**） × **该词在整个文档集合中有多稀有（IDF）**。**像 "the" 这种到处出现的词重要性低；只密集出现在特定文档中的词重要性高** |
| **BM25** | **TF-IDF 的改进算法**：通过**对文档长度做调整**并**反映词频的饱和效应**，给出更准确的结果 |

**关键词检索在"找确切的词或短语"时最有效**：

> [!note] 原文给的三个典型场景（记住）
> 搜索函数名 **`get_user_by_id`**、找错误码 **`404`**、检查特定配置值 **`MAX_CONNECTIONS`** —— **没有比关键词检索更快或更准的方法**。
> 作为**经过数十年验证的技术**，它**即使在大规模数据集上也保证很快的检索速度**。

**根本局限：无法处理同义词或相似表达。**

> [!info] 建议复习原书图表：第 147 页 - 图 5.4（关键词检索：sofa vs couch）
> 一句话概括：图中 "sofa" 与 "couch" 指同一件家具，但关键词检索**不知道这两个词相关**——搜 "sofa" 找不到含 "couch" 的文档；核心结论是**没有单独的 synonym dictionary，这种语义关联无法被自动识别**，而 "is" 这类到处出现的高频词（图中用三角形表示）则被认为不重要。

##### 5.2.2 Vector search（p148）

**向量检索：把文本的含义量化成向量并计算相似度。**

1. 用 **embedding 模型**把文本变换成**高维向量空间中的一个点**。
2. **含义相近的文本被映射到邻近位置，含义不同的被映射到相距较远的位置。**

> [!note] Embedding 的含义
> **Embedding = 把词或句子表示成由数百到数千个数字组成的数组。**
> 例：单词 "cat" 可能变成 `[0.2, -0.5, 0.8, ...]` 这样的向量。
> **关键是这个变换保留了含义**：**"cat" 与 "kitten" 是不同的词但含义相近 → 在向量空间中被放在邻近位置**；**"cat" 与 "car" 拼写相近但含义不同 → 被放在相距很远的位置**。

> [!info] 建议复习原书图表：第 148 页 - 图 5.5（向量检索原理）
> 一句话概括：文档预先转成向量存起来，检索时**把 query 用同样方式转成向量** → 计算 query 向量与所有文档向量的距离 → 返回最近的；核心结论是**用训练良好的 embedding 模型，无需 synonym 处理就能判定 "sofa" 与 "couch" 相似**。

**距离计算**：

| 度量 | 定义 | 判定 |
|---|---|---|
| **余弦相似度（cosine similarity）** | **两个向量之间夹角的余弦值** | **越接近 1 越相似；越接近 0 越不相关** |
| **欧氏距离（Euclidean distance）** | **两点之间的直线距离** | **越小越相似** |

**向量检索的最大优势：自然语言问题可以直接使用。**

- 问 "**how to store information in a database**"，**即使没有完全相同的措辞**，也能找到语义相关的代码如 "**persist data to storage**"。
- **关键词检索里棘手的同义词问题也自然解决** —— 因为 **embedding 模型在训练中已经学到 "sofa" 与 "couch" 被用于相似上下文**。
- **现代 embedding 模型还考虑上下文**：**同一个词在不同情境下被转成不同向量**。**"Bank" 在指金融机构与指河岸时是不同的向量** → 这种上下文感知特性使语义检索更准确。

> [!warning] 向量检索并非总是最佳选择
> **需要精确词匹配时（找特定函数名或变量名），关键词检索更有效。搜索特殊字符或代码语法时，关键词检索也更有优势。**
> **→ 因此，结合关键词与向量的混合检索（hybrid search）在实践中被广泛使用。**

##### 5.2.3 Graph search（p149）

**图检索：把信息表示为由节点（实体）与边（关系）构成的图结构并进行遍历。**

> [!info] 建议复习原书图表：第 149 页 - 图 5.6（图检索：从句子抽取实体与关系）
> 一句话概括：从 "Alice writes Python code" 抽出 **"Alice" 与 "Python code" 作为节点、"writes" 作为边**；核心结论是**一旦图建好，"Alice 写什么？""谁写 Python code？"这类问题就能通过遍历图来回答**——有时实体与关系本身也会被转成 embedding 向量，以便同时利用向量检索与图检索。

**适用场景（擅长复杂的基于关系的问题）**：

- **多步关系查询**："调用这个函数的所有代码"、"参与这个项目的开发者写的其他代码"、"最近被与 A 合作过的人修改的文件"
- **代码依赖分析、组织结构理解、知识图谱探索**

**最大挑战 vs 新变化**：

| 方面 | 说明 |
|---|---|
| **最大挑战** | **从非结构化文本中抽取实体与关系**。过去需要**复杂规则或机器学习模型** |
| **新变化** | **近期 LLM 的进展大大简化了这一过程**：只需指示 LLM "**抽取本文档中提到的人、组织、地点，并识别它们之间的关系**"，就能**自动构建知识图谱**。**得益于这种自动化，图检索重新受到关注** |
| **缺点** | **构建成本高**，且**需要图建模的专业知识**（要考量抽取哪些实体与关系、如何设计图 schema） |

> [!note] 本书不直接覆盖图检索，感兴趣的读者参阅 Manning 的 **Essential GraphRAG**。

##### 5.2.4 Structure-based search（p150）

**Structure-based search：当数据本身已经被系统性组织时，利用"结构本身"进行探索。代表性例子：代码仓库。**

- **代码被系统地组织成文件夹与文件**，每个文件有清晰的结构（**类、函数、变量**）。

**开发者如何探索新代码库（原文三步，这是 coding agent 的行为模板）**：

1. **用 `tree` 命令把握整体文件夹结构**：先看 `src/`、`tests/`、`docs/` 等顶层目录，再看感兴趣模块的子结构。
2. **用 `grep` 或 IDE 搜索找特定函数或类**：快速定位 `get_user_by_id` 在哪里定义、在哪里被调用。
3. **打开找到的文件，通读整个代码**以理解具体实现。

> [!note] 为什么这种探索方式有效
> **因为代码结构本身就包含信息。文件名（`user_service.py`）、文件夹结构（`/services/auth/`）、函数名（`authenticate_user`）全都是有意义的元数据。**
> **不需要复杂的检索算法，仅靠这些结构信息就能找到想要的代码。**

**现代编码工具（Claude Code、Cursor、Gemini CLI）正是用这种方式**：

- **因为 LLM 熟悉 `tree`、`grep`、`cat` 这些 bash 命令，agent 可以像人类开发者一样探索代码库。**
- **像人类开发者一样：先把握结构 → 搜索相关文件 → 读取必要部分 → 逐步扩展理解。**

**Structure-based search 也适用于 5.1 节讨论的 GAIA zip 文件问题**：解压后出现多个文件与文件夹 → agent 经历"**先把握结构 → 从文件名得到线索 → 选择相关文件 → 确认其内容**"的过程。**5.4 节会直接实现这种做法。**

**表 5.1 检索方法选择指南（原文表格，必背）**：

| Situation | Recommended method | Reason |
|---|---|---|
| **Exact word/code search**（精确词/代码搜索） | **Keyword search** | 需要精确匹配 `get_user_by_id`、错误码 `404` 等 |
| **Natural language questions**（自然语言问题） | **Vector search** | 需要基于语义的检索，如 "how to store data" |
| **Relationship-based questions**（基于关系的问题） | **Graph search** | 需要关系遍历，如 "code that calls this function" |
| **Folder/file structure exploration**（文件夹/文件结构探索） | **Structure-based search** | 当结构本身就是信息时，如 zip 文件或代码库 |
| **Production environments**（生产环境） | **Hybrid search** | 结合多种方法的优势 |

> [!note] 混合检索的做法（原文描述）
> **实践中最具代表性的做法是结合关键词检索与向量检索**：**关键词检索捕捉精确匹配，向量检索捕捉语义相似度**。**两边的分数被归一化后计算加权平均，得出最终排序。** 这样既能处理 `get_user_by_id` 这样的精确名称，也能处理 "how to get user information" 这样的语义问题。

> [!note] 本书的实现取舍
> **我们将直接实现向量检索与 structure-based search。**
> - **向量检索**：自 LLM 出现以来作为检索方法受到最多关注。
> - **structure-based search**：随着 **LLM 性能与上下文窗口变大**，在以 coding agent 为中心获得大量关注。
> **关键词检索与图检索我们只介绍概念，但它们可以在需要时作为补充集成进本书构建的系统。**

#### 5.3 Practicing vector search（p151）

**向量检索的核心：把文本转成向量并计算距离。** 我们将依次实现 **embedding → chunking → 向量检索**，最后用一个动手练习把这些技术整合起来，**从 web 搜索结果中抽取相关信息**。

##### 5.3.1 Embedding: Converting text to vectors（p151）

- **Embedding = 把文本转成数百到数千维的数值数组。**
- **关键洞察：语义相似的文本在向量空间中被放在相近位置。Embedding 模型通过在海量文本上训练，学会把这些语义关系表示为向量距离。**

```python
# Listing 5.1 实现 get_embeddings 函数
#A Wrap single string in list for uniform processing
#B Call OpenAI embedding API
#C Extract embedding vectors as numpy array
from openai import OpenAI
import numpy as np
client = OpenAI()
def get_embeddings(texts, model="text-embedding-3-small"):
    """Convert text to embedding vectors."""
    if isinstance(texts, str):
        texts = [texts]  #A
    response = client.embeddings.create(input=texts, model=model)  #B
    return np.array([item.embedding for item in response.data])  #C
```

| 要点 | 说明 |
|---|---|
| 模型 | **`text-embedding-3-small`** —— **性价比极佳，适合学习** |
| `#A` | **单个字符串也包成列表**，以便统一处理 |
| `#B` | 调用 **OpenAI embeddings API** |
| `#C` | **从响应中抽取每个 embedding 向量，作为 numpy 数组返回** |

**验证语义相似度是否被正确捕捉**：

```python
# Listing 5.2 比较 embedding 相似度
#A Calculate cosine similarity between embedding vectors
from sklearn.metrics.pairwise import cosine_similarity
sentences = [
    "The cat is sleeping on the couch",
    "A kitten is playing with a toy",
    "The dog is running in the park"
]
embeddings = get_embeddings(sentences)
cat_kitten = cosine_similarity([embeddings[0]], [embeddings[1]])[0][0]  #A
cat_dog = cosine_similarity([embeddings[0]], [embeddings[2]])[0][0]  #A
print(f"Cat vs Kitten: {cat_kitten:.3f}") # Cat vs Kitten: 0.385
print(f"Cat vs Dog: {cat_dog:.3f}") # Cat vs Dog: 0.200
```

> [!note] 实测结果（记住这两个数）
> **Cat vs Kitten = 0.385；Cat vs Dog = 0.200。**
> **"cat" 与 "kitten" 句子的相似度高于 "cat" 与 "dog" 句子。** 尽管 cat 与 kitten 是不同的词，它们语义相关。
> **关键词检索会把它们当作完全不同的文档 —— 这正是前面 "sofa vs couch" 问题的解法：向量检索无需精确词匹配就能找到语义相关的内容。**

##### 5.3.2 Chunking: Dividing long text into search units（p153）

**把整个文档作为单个向量来 embedding 会导致几个问题**：

| 问题 | 说明 |
|---|---|
| ① 超出 token 限制 | 可能**超过 embedding 模型的 token 上限** |
| ② 主题被"平均掉" | **长文档包含多个主题，向量被"平均化"，降低检索精度**。例：一份同时含"安装说明""故障排除""产品规格"的手册转成单个向量后，**搜"安装说明"可能不会把该文档排到前列** |
| ③ 浪费上下文 | **把整个文档作为检索结果返回，浪费上下文** |

> **解法：把文档切成小单元（chunks），每个 chunk 单独 embedding。**

**Chunk size 的权衡**：

| 方向 | 后果 |
|---|---|
| **太小** | **丢失上下文信息**：你无法知道 "this" 指的是什么 |
| **太大** | **多个主题混在一起**，降低检索精度 |

> [!note] 具体建议（记住这两个数）
> **一般 200 ~ 1,000 token 是合适的**，大致相当于**英文 150 ~ 750 词**。
> **最优 chunk size 取决于文档特征**：**技术文档这类信息密集的文本适合更小的 chunk**；**叙事性写作适合更大的 chunk 以保持上下文**。

**固定长度切分中的重要概念：overlap（重叠）**：

> [!warning] 为什么需要 overlap
> **简单地每 500 字符切一刀，会在 chunk 边界处切断上下文。**
> 例：句子 "**This function processes data. The processed result is**" 如果在 chunk 边界被切断 → **第一个 chunk 不知道 "the processed result" 是什么，第二个 chunk 不知道 "this function" 指什么**。
> **Overlap 让相邻 chunk 共享一部分文本，缓解这个问题。overlap 通常设为 chunk size 的 10–20%。**

```python
# Listing 5.3 固定长度 chunking 函数
#A Move back by overlap amount to maintain context between chunks
def fixed_length_chunking(text, chunk_size=500, overlap=50):
    """Split text into fixed-length chunks."""
    chunks = []
    start = 0
    while start < len(text):
        end = start + chunk_size
        chunk = text[start:end].strip()
        if chunk:
            chunks.append(chunk)
        start = end - overlap if end < len(text) else end  #A
    return chunks
```

| 要点 | 说明 |
|---|---|
| **默认参数** | `chunk_size=500`、`overlap=50`（**即 10% 重叠**） |
| **循环** | while 循环从 `start` 位置按 `chunk_size` 切出 chunk |
| **`#A` 关键部分** | **计算下一个 start 位置**：**若还没到文档末尾，设为 `end - overlap`（回退 overlap 的量）；到文档末尾时用 `end` 本身以终止循环** |

```python
# Listing 5.4 测试 chunking（原文标注为 Listing 5.4 Implementing vector search，实际为 chunking 测试）
sample = "A" * 283
chunks = fixed_length_chunking(sample, chunk_size=100, overlap=20)
print(f"Original: {len(sample)} chars → {len(chunks)} chunks")
```

> [!note] 实测效果
> **把 283 字符的文本用 `chunk_size=100`、`overlap=20` 切分，产生 4 个 chunk（无 overlap 时为 3 个）。**
> **得益于 overlap，每个 chunk 与相邻 chunk 共享 20 个字符，保持了上下文连接。**

> [!warning] MEAP 版编号瑕疵（如实标注）
> 原文此处 Listing 编号出现错位：**Listing 5.4 的标题写作 "Implementing vector search"，但其内容实际是 chunking 的测试代码**；真正的向量检索实现出现在紧随其后的 **Listing 5.5**。复习时以代码内容为准。

> [!info] 建议复习原书图表：第 86 页 - 图 3.5（MCP server-client architecture）
> 核心结论：**Host 内含 LLM（负责推理与用户交互），通过 MCP Client 管理服务器通信；MCP Server 暴露工具定义并处理执行，可选地对接数据库/API 等外部服务**。
> **每个 Client 维持与一个 MCP Server 的连接**；Server 响应两类请求：**"你有哪些工具？"（返回 tool definitions）** 与 **"用这些参数执行这个工具"**。

> [!note] MCP'S SCOPE BEYOND TOOLS（p86，容易考的知识点）
> MCP 实际定义了 Server 可提供的**三类能力**：
> | 能力 | 含义 |
> |---|---|
> | **tools** | LLM 可以调用的函数 |
> | **prompts** | 可复用的 prompt 模板 |
> | **resources** | LLM 可以访问的数据 |
>
> **本书只聚焦 tools**，因为它是构建 agent 最核心的能力。

**TWO STANDARDIZED INTERFACES（p87，MCP 到底标准化了什么）**

| 接口 | 对比 3.3 节的手工做法 |
|---|---|
| **Tool Discovery（工具发现）** | 3.3 里我们**为每个工具手工定义 schema**；MCP 下 **client 可请求可用工具定义，server 以标准化格式返回**。**工具开发者只需实现一次 schema，任何 MCP 兼容 client 都能自动取用** |
| **Tool Execution（工具执行）** | 3.3 里我们自己写了 `tool_execution` 来桥接 LLM 输出与真实函数调用；MCP 也标准化了这一步 —— **client 发执行请求，server 执行并以一致的格式返回结果** |

**TRANSPORT MECHANISMS（p87，三种传输机制）**

| 传输 | 机制 | 适用场景 | 特点 |
|---|---|---|---|
| **stdio（Standard I/O）** | client 把 server 作为**子进程**启动，通过**标准输入/输出流**通信 | **本地开发**、工具无需跨机器共享 | **最简单**；全在同一台机器上，**无网络开销** |
| **HTTP** | client 通过 HTTP 发请求，server **流式**回响应 | server 需跑在**独立机器**上、或**被多个 client 共享** | 支持远程通信 |
| **WebSocket** | **全双工**通信，client 与 server **双方都可主动发起消息** | server 需要**主动向 client 推送更新** | 双向 |

> [!tip] 本章统一用 **stdio**（最简单、足以学习 MCP 概念）。
> **需要远程/共享工具 server 时，可切换到 HTTP 或 WebSocket，而不需要改动工具实现本身** —— 这是传输层抽象的价值。

##### 5.3.3 Implementing vector search（p155）

**目标：找出与 query 最相似的 chunks。核心逻辑出人意料地简单。**

```python
# Listing 5.5 实现向量检索
def vector_search(query, chunks, chunk_embeddings, top_k=3):
    """Find the most similar chunks to the query."""
    query_embedding = get_embeddings(query)
    similarities = cosine_similarity(query_embedding, chunk_embeddings)[0]
    top_indices = similarities.argsort()[::-1][:top_k]
    results = []
    for idx in top_indices:
        results.append({
            'chunk': chunks[idx],
            'similarity': similarities[idx]
        })
    return results
```

**四步**：① 把 query 转成向量 → ② 用 `cosine_similarity` **一次性**算出 query 向量与所有 chunk 向量的相似度 → ③ **`argsort()[::-1]` 按相似度降序排列索引，取前 `top_k`** → ④ 返回 **chunk 与相似度分数配对**的字典。

```python
# Listing 5.6 测试向量检索
documents = [
    "Python is a programming language",
    "Machine learning uses Python extensively",
    "Cats are popular pets",
    "Deep learning is a subset of machine learning"
]
doc_embeddings = get_embeddings(documents)
results = vector_search("Artificial Intelligence", documents, doc_embeddings, top_k=4)
for r in results:
    print(f"{r['similarity']:.3f}: {r['chunk']}")
```

```text
0.353: Deep learning is a subset of machine learning
0.307: Machine learning uses Python extensively
0.162: Python is a programming language
0.048: Cats are popular pets
```

> [!note] 实测结论（记住这四个分数）
> **搜索 "Artificial Intelligence" 把 "deep learning" 与 "machine learning" 两篇文档顶到了最前面。**
> **关键词检索会找不到那些不含确切词 "artificial" 或 "intelligence" 的文档。**
> **这就是向量检索的本质：仅靠 embedding 与相似度计算就能实现语义检索，不需要复杂算法。**

**WHY VECTOR DATABASES ARE NECESSARY**：

| 问题 | 说明 |
|---|---|
| **我们的实现有局限** | 由于要与**所有** chunk 计算相似度，**时间复杂度是 O(n)**。**有一百万文档时，每次检索需要一百万次计算** |
| **向量数据库解决什么** | ① 通过 **ANN（Approximate Nearest Neighbor）算法**支持快速检索；② **高效存储 embedding**；③ **提供基于元数据的过滤** |
| **主流向量数据库** | **ChromaDB、Pinecone、Weaviate、Qdrant** |
| **本书为何不直接用** | **本练习处理的是小规模数据，且我们的目标是理解原理 → 直接实现就够了** |

**主流向量数据库及其特性（原文列表，必背）**：

| 数据库 | 特性 | 链接 |
|---|---|---|
| **Chroma** | **轻量数据库，可本地运行，适合原型与小规模项目。不需要单独搭建 server** | `https://www.trychroma.com/` |
| **Pinecone** | **完全托管的云服务，扩展性优秀但需付费。适合在大规模生产环境中降低基础设施管理负担** | `https://www.pinecone.io/` |
| **Weaviate** | **开源同时提供企业级特性。支持 GraphQL API、混合检索、以及与多种 embedding 模型集成** | `https://weaviate.io/` |
| **Qdrant** | **用 Rust 编写，性能优秀、过滤能力强大。同时支持本地部署与云** | `https://qdrant.tech/` |
| **Milvus** | **针对大规模向量处理优化，支持 GPU 加速。适合处理十亿级向量的大规模系统** | `https://milvus.io/ko` |

##### 5.3.4 Exercise: Finding relevant information from web search results（p157）

**场景**：用 "2025 Nobel Prize" 搜网页，返回结果混杂了物理、化学、医学等各领域。只想找与 **"quantum computing"** 相关的内容 —— 而且**搜索结果里可能根本不出现 "quantum computing" 这个精确短语**。

**STEP 1：准备 web 搜索结果（Listing 5.7）**

```python
from tavily import TavilyClient
tavily = TavilyClient()
response = tavily.search(
    "2025 Nobel Prize winners",
    max_results=10,
    include_raw_content=True
)
search_results = []
for result in response['results']:
    if result.get('raw_content'):
        search_results.append({
            'title': result['title'],
            'content': result['raw_content'],
            'url': result['url']
        })
```

关键参数 **`include_raw_content=True`**：取**整页内容**而非仅摘要片段（snippets），否则文本量不足以做分块检索。

**STEP 2：数 token（Listing 5.8）**

```python
import tiktoken
enc = tiktoken.encoding_for_model("gpt-5")
full_text = "\n\n".join([
    f"Title: {r['title']}\n{r['content']}" 
    for r in search_results
])
total_tokens = len(enc.encode(full_text))
print(f"Total characters: {len(full_text)}")
print(f"Total tokens: {total_tokens}")
```

**实际输出（p158）**：

```
Total characters: 136448
Total tokens: 37312
```

> [!abstract] 这就是 **Context Engineering** 的 Reduce 策略为什么要存在
> 13.6 万字符 / **3.7 万 token** 全部塞进上下文：成本飙升，而且**无关信息变成噪声，反而拉低性能**（呼应 **Context Rot**）。只抽取相关部分可以压到**几百 token**。

**STEP 3：分块与嵌入（Listing 5.9）**

```python
all_chunks = []
for result in search_results:
    text = f"Title: {result['title']}\n{result['content']}"
    chunks = fixed_length_chunking(text, chunk_size=500, overlap=50)
    for chunk in chunks:
        all_chunks.append({
            'text': chunk,
            'title': result['title'],
            'url': result['url']
        })
print(f"Total chunks: {len(all_chunks)}")
chunk_texts = [c['text'] for c in all_chunks]
chunk_embeddings = get_embeddings(chunk_texts)
```

- `chunk_size=500` 字符、`overlap=50` 字符（= 10%，落在推荐区间）
- 每个 chunk **保留来源 title/url**（检索后要能溯源、引用）
- 整批 chunk **一次性**传给 `get_embeddings` → **单次 API 调用**拿到全部 embedding（省请求次数）

**STEP 4：执行向量检索（Listing 5.10）**

```python
query = "quantum computing"
results = vector_search(query, chunks, chunk_embeddings, top_k=3)
print(f"Query: '{query}'\n")
print("=" * 60)
for i, r in enumerate(results, 1):
    print(f"\n[{i}] Similarity: {r['similarity']:.3f}")
    print(f"{r['chunk'][:300]}...")
```

**实际输出（p160）**：

```
Query: 'quantum computing'
[1] Similarity: 0.596
Content about quantum mechanics as the foundation of digital technology...
[2] Similarity: 0.579
Content about quantum computing's economic potential reaching $2 trillion by 2035...
[3] Similarity: 0.566
Content about Physics laureates working on quantum experiments...
```

> [!abstract] 实验结论
> 向量检索成功跨**三种不同语境**识别出了 quantum 相关内容：① 基础物理（数字技术的理论基础）② 经济影响（到 2035 年经济潜力达 **2 万亿美元**）③ 诺贝尔奖得主（从事量子实验的物理学家）—— **三个相似度都在 0.5 以上**。

> [!warning] 原书代码变量名不一致（p159 vs p160）
> Listing 5.9 构造的是 `all_chunks` 和 `chunk_texts`，而 Listing 5.10 调用时传的是 `chunks` —— 变量未定义。运行需自行把 `chunks` 改成 `chunk_texts`（或统一命名）。**这是原书的笔误。**

**STEP 5：token 节省效果（p160）**：把 top-3 chunk 拼接后数 token，与 `total_tokens` 对比算节省率。

```python
# Listing 5.11 Calculating token savings
top_chunks = [r['chunk'] for r in results]
selected_text = "\n\n".join(top_chunks)
selected_tokens = len(enc.encode(selected_text))
print(f"Total tokens: {total_tokens}")
print(f"Selected tokens: {selected_tokens}")
print(f"Savings rate: {(1 - selected_tokens/total_tokens)*100:.1f}%")
```

**实际输出**：

```
Total tokens: 37312
Selected tokens: 304
Savings rate: 99.2%
```

> [!abstract] 只取最相关的 3 个 chunk：37,000+ token → **304 token**，节省 **99.2%**，同时保留了对 "quantum computing" 最相关的信息。

**KEY INSIGHTS（p161）**：两点确认 ——
1. 向量检索**无需精确关键词匹配**就能找到语义相关内容；
2. 只抽取相关部分而非整份搜索结果，**显著节省 token**。

> [!note] 实践中可以直接用现成的（p161）
> Tavily 这类 LLM 优化过的搜索服务**内部已经实现了类似功能** —— 用 `search_depth="advanced"` 配合 `chunks_per_source` 参数，就能直接拿到**预先分块 + 相关性过滤**的内容，不必自建 chunking + 向量检索 pipeline：
> ```python
> response = tavily.search(
>     "2025 Nobel Prize winners",
>     search_depth="advanced",
>     chunks_per_source=3
> )
> ```
> 但**理解底层机制**仍然重要：便于针对特定场景定制，以及在内置方案不够用时排查问题。5.5 会讲如何把这套技术做成 **Callback**，自动压缩 web 搜索结果。

#### 5.4 Structure-based search（p162）

**当存在多个文件时，探索是必需的。** 解压一个压缩包会露出多个文件夹与文件，**而我们无法事先知道哪个文件包含答案**。
**在这种情况下，有一种不需要复杂检索算法的有效做法：利用文件系统本身的结构。**

**本节将实现的四个工具（原文表格）**：

| Tool | Purpose |
|---|---|
| **`unzip_file`** | 解压 zip 文件 |
| **`list_files`** | 查看文件夹结构 |
| **`read_file`** | 读取各种文件格式，包括 text、CSV、Excel 文件 |
| **`read_media_file`** | **用 LLM** 分析图像、音频与 PDF 文件 |

##### 5.4.1 Preparing the GAIA dataset（p162）

部分 **GAIA** 题目**带附件**（zip、pdf、xlsx、图片、音频），agent 必须打开并分析这些文件才能作答。

> [!warning] Ch2 的 `load_dataset()` 不够用（p162）
> `load_dataset()` 只拿到数据集**元数据**（题目文本、答案），**不含附件文件**。要下载附件必须用 **`snapshot_download()`**。

```python
# Listing 5.12 Loading GAIA dataset with attachments
from datasets import load_dataset
from huggingface_hub import snapshot_download
from pathlib import Path

# Load dataset (same as Chapter 2)
dataset = load_dataset("gaia-benchmark/GAIA", "2023_all", split="validation")

# Download attached files
NOTEBOOK_DIR = Path.cwd()
PROJECT_ROOT = NOTEBOOK_DIR.parent
CACHE_DIR = PROJECT_ROOT / "gaia_cache"
snapshot_download(
    repo_id="gaia-benchmark/GAIA",
    repo_type="dataset",
    allow_patterns="2023/validation/*",
    local_dir=CACHE_DIR
)
```

| 函数 | 作用 |
|---|---|
| `load_dataset()` | 提供题目文本、答案等**元数据**，返回 `Dataset` 对象 |
| `snapshot_download()` | 把**附件文件**下载到本地 |

`local_dir` 设在**项目根目录**（而非 notebook 目录），这样缓存可以**跨章节复用**（Ch6 等还会用到）。

**工作区重置（Listing 5.13，p163）**：

```python
import shutil
WORK_DIR = NOTEBOOK_DIR / "gaia_workspace"

def reset_workspace():
    """Restore the workspace to its initial state."""
    shutil.rmtree(WORK_DIR, ignore_errors=True)
    shutil.copytree(CACHE_DIR / "2023/validation", WORK_DIR)
    print(f"Workspace reset: {WORK_DIR}")

reset_workspace()
```

> [!tip] 为什么必须有 `reset_workspace()`
> agent 一旦**解压或修改**了文件，就**很难恢复原始状态**，导致评测不可复现（上一题的残留影响下一题）。所以**每题开始前**从缓存复制到工作文件夹，**保证每次都从相同的初始状态出发**。这是做 agent 评测时的通用工程纪律。

**筛选带附件的题（Listing 5.14，p164）**：

```python
problems_with_files = [p for p in dataset if p.get('file_name')]
problem_with_zip = [p for p in problems_with_files if p['file_name'].endswith('.zip')]
print(f"Total problems: {len(dataset)}")
print(f"Problems with attachments: {len(problems_with_files)}")
print(f"Total problems with zip files: {len(problem_with_zip)}")
problem = problem_with_zip[0]
print(f"Question: {problem['Question'][:100]}...")
print(f"File name: {problem['file_name']}")
file_path = WORK_DIR / problem['file_name']
print(f"File exists: {file_path.exists()}")
```

`file_name` 字段存附件文件名，与工作目录路径拼接即得实际路径。

##### 5.4.2 Implementing file system tools（p164）

> [!abstract] 设计原则（p164）
> 复刻**开发者探索新代码库**的方式：先用 `tree` 把握整体结构 → 依据文件夹名/文件名的线索挑文件 → 打开看内容 → 必要时再探索更多文件。**Claude Code、Cursor、Gemini CLI 正是这么运作的。**

**UNZIP_FILE: EXTRACT ARCHIVES（p164-165）**

```python
# Listing 5.15 Implementing unzip_file tool
import zipfile
from pathlib import Path

def unzip_file(zip_path: str, extract_to: str = None) -> str:
    """Extract a zip file to the specified directory."""
    zip_path = Path(zip_path)
    if not zip_path.exists():
        return f"File not found: {zip_path}"
    # Default extraction path: create folder with zip filename
    if extract_to is None:
        extract_to = zip_path.parent / zip_path.stem
    else:
        extract_to = Path(extract_to)
        extract_to.mkdir(parents=True, exist_ok=True)
    with zipfile.ZipFile(zip_path, 'r') as zip_ref:
        file_list = zip_ref.namelist()
        zip_ref.extractall(extract_to)
    # Format results
    result = f"Extracted {len(file_list)} files to {extract_to}/\n\n"
    result += "Contents:\n"
    for f in file_list[:20]:
        result += f"  - {f}\n"
    if len(file_list) > 20:
        result += f"  ... and {len(file_list) - 20} more files\n"
    return result
```

- 用标准库 `zipfile`；未指定解压路径时**以 zip 文件名建文件夹**。
- 返回值**不只是"成功了"，而是一份文件清单**（最多列 20 个，超出显示 "… and N more files"）—— **让 agent 能据此规划下一步**。

> [!tip] 工具返回值的设计要点
> 工具的返回字符串就是**给 LLM 看的下一段上下文**。返回"清单"而不是"OK"，agent 才能立刻决定接下来读哪个文件；**截断到 20 条**是在"信息量"与"上下文成本"之间的取舍（Reduce 策略的雏形）。

**LIST_FILES: EXAMINE FOLDER STRUCTURE（p165-166）**

```python
# Listing 5.16 Implementing list_files tool
from pathlib import Path

def list_files(path: str = ".") -> str:
    """List files and directories in the given path."""
    path = Path(path)
    if not path.exists():
        return f"Path not found: {path}"
    if not path.is_dir():
        return f"Not a directory: {path}"
    items = []
    for item in sorted(path.iterdir()):
        if item.name.startswith('.'):
            continue
        if item.is_dir():
            items.append(f"{item.name}/")
        else:
            items.append(f"{item.name}")
    # Sort directories first
    dirs = [i for i in items if i.endswith('/')]
    files = [i for i in items if not i.endswith('/')]
    result = f"Directory: {path}\n"
    for item in dirs + files:
        result += f"  {item}\n"
    return result
```

| 输出约定 | 作用 |
|---|---|
| 目录加 **`/` 后缀** | LLM 一眼区分目录与文件 |
| **排除**隐藏文件（`.` 开头） | 减少噪声（`.DS_Store`、`__pycache__` 之类） |
| **目录排在前面** | 结构更容易理解（先看骨架再看细节） |

> [!warning] 原书 p165 说"files include size information"，但 Listing 5.16 的代码**只输出了文件名，没有 size**
> 正文描述与代码实现不一致。复习时以代码为准。

**READ_FILE: READING VARIOUS FILE FORMATS（p166-167）**

按扩展名路由到不同 handler，统一返回文本：

```python
# Listing 5.17 Implementing read_file tool
from pathlib import Path
TEXT_EXTENSIONS = ['.txt', '.py', '.js', '.json', '.md', '.html', 
                   '.css', '.xml', '.yaml', '.yml', '.log', '.sh']
SPREADSHEET_EXTENSIONS = ['.xlsx', '.xls', '.csv']

def read_file(file_path: str, start_line: int = 1, end_line: int = -1) -> str:
    """Read file content. Supports txt, py, json, md, csv, xlsx."""
    path = Path(file_path)
    if not path.exists():
        return f"File not found: {file_path}"
    ext = path.suffix.lower()
    if ext in TEXT_EXTENSIONS:
        return _read_text_file(file_path, start_line, end_line)
    elif ext == '.csv':
        return _read_csv(file_path)
    elif ext in SPREADSHEET_EXTENSIONS:
        return _read_excel(file_path)
    else:
        return _read_text_file(file_path, start_line, end_line)
```

**文本文件带行号输出（Listing 5.18）**：

```python
def _read_text_file(file_path: str, start_line: int, end_line: int) -> str:
    with open(file_path, 'r', encoding='utf-8') as f:
        lines = f.readlines()
    # Adjust line numbers (1-indexed to 0-indexed)
    start_idx = max(0, start_line - 1)
    end_idx = len(lines) if end_line == -1 else min(end_line, len(lines))
    selected_lines = lines[start_idx:end_idx]
    result = []
    for i, line in enumerate(selected_lines, start=start_line):
        result.append(f"{i:4d} | {line.rstrip()}")
    return '\n'.join(result)
```

- `start_line` / `end_line` 支持**只读指定行区间** —— 长文件只看需要的部分（重要的上下文节省手段）。
- 行号用 `{i:4d}` 格式化，方便 LLM 引用"第几行"。
- `start_line` 是 **1-indexed**，内部转 0-indexed。

> [!note] 一个小矛盾（p167）
> `else` 分支对**未知扩展名**也走 `_read_text_file` —— 也就是说如果拿它读 `.pdf` 会得到乱码/报错。所以 PDF 必须走 `read_media_file`（见下）。原书没明说这个 fallback 的意图，复习时注意别误用。

**CSV / Excel（Listing 5.19）**：用 **pandas** 读取并转成 **markdown 表格**。

> [!tip] 为什么转成 markdown 而不是 CSV 原样
> **markdown 表格对 LLM 更友好** —— LLM 在训练中见过海量 markdown 表格，能稳定理解列结构；而原始 CSV 的分隔符对齐对模型来说更易出错。这是"把数据转成模型熟悉的表征"的典型例子。

```python
import pandas as pd

def _read_csv(file_path: str) -> str:
    df = pd.read_csv(file_path)
    ...
```

```python
def _read_csv(file_path: str) -> str:
    df = pd.read_csv(file_path)
    return df.to_markdown(index=False)

def _read_excel(file_path: str) -> str:
    df = pd.read_excel(file_path)
    return df.to_markdown(index=False)
```

**READ_MEDIA_FILE: ANALYZING IMAGES AND AUDIO（p168-171）**

> [!question] 为什么要把它从 `read_file` 里**单独拆出来**？
> 因为**媒体分析必须带一个具体问题**："What should I look for?"。纯文本抽取不需要问题，图像/音频/PDF 的理解没有 query 就无从下手 —— 所以签名里强制有 `query: str` 参数，且返回的是 **LLM 的分析结果**而不是文件内容。

```python
# Listing 5.20 Implementing read_media_file tool
import fitz  # pymupdf
import base64
from pathlib import Path
from openai import OpenAI

IMAGE_EXTENSIONS = ['.png', '.jpg', '.jpeg', '.gif', '.webp', '.bmp']
AUDIO_EXTENSIONS = ['.mp3', '.wav', '.m4a', '.flac', '.ogg', '.webm']
PDF_EXTENSIONS = ['.pdf']

def read_media_file(file_path: str, query: str) -> str:
    """Analyze an image, audio, or PDF file using LLM."""
    ext = Path(file_path).suffix.lower()
    if ext in IMAGE_EXTENSIONS:
        return _analyze_image(file_path, query)
    elif ext in AUDIO_EXTENSIONS:
        return _analyze_audio(file_path, query)
    elif ext in PDF_EXTENSIONS:
        return _analyze_pdf(file_path, query)
    else:
        return f"Unsupported media format: {ext}"
```

```python
def _analyze_image(file_path: str, query: str) -> str:
    with open(file_path, "rb") as f:
        image_data = base64.b64encode(f.read()).decode("utf-8")
    ext = Path(file_path).suffix.lower().lstrip('.')
    media_type = "image/jpeg" if ext == "jpg" else f"image/{ext}"
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{
            "role": "user",
            "content": [
                {"type": "text", "text": query},
                {"type": "image_url", "image_url": {
                    "url": f"data:{media_type};base64,{image_data}"
                }}
            ]
        }]
    )
    return response.choices[0].message.content

def _analyze_audio(file_path: str, query: str) -> str:
    with open(file_path, "rb") as f:
        audio_data = base64.b64encode(f.read()).decode("utf-8")
    ext = Path(file_path).suffix.lower().lstrip('.')
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-4o-audio-preview",
        messages=[{
            "role": "user",
            "content": [
                {"type": "text", "text": query},
                {"type": "input_audio", "input_audio": {
                    "data": audio_data,
                    "format": ext
                }}
            ]
        }]
    )
    return response.choices[0].message.content
```

| 模态 | 模型 | 内容块类型 | 编码 |
|---|---|---|---|
| Image | **`gpt-4o`** | `image_url` + `data:{media_type};base64,...` | base64 |
| Audio | **`gpt-4o-audio-preview`**（原生音频输入） | `input_audio` + `{data, format}` | base64 |
| PDF | **`gpt-4o`** | 文本 + 多张 `image_url` | base64 |

> [!note] 一个小细节（p169）
> `media_type = "image/jpeg" if ext == "jpg" else f"image/{ext}"` —— 因为 MIME 类型是 `image/jpeg` 而不是 `image/jpg`，需要特判。

**PDF handler：文本抽取 + 页面图像双管齐下（p170-171）**

```python
def _analyze_pdf(file_path: str, query: str) -> str:
    doc = fitz.open(file_path)
    # Extract text for context
    text_content = ""
    for page in doc:
        text_content += page.get_text()
    # Convert pages to images
    images = []
    for page in doc[:5]:  # First 5 pages
        pix = page.get_pixmap(matrix=fitz.Matrix(2, 2))
        img_bytes = pix.tobytes("png")
        images.append(base64.b64encode(img_bytes).decode('utf-8'))
    # Build content with text and images
    content = [{
        "type": "text", 
        "text": f"{query}\n\nExtracted text:\n{text_content[:3000]}"
    }]
    for img_b64 in images:
        content.append({
            "type": "image_url",
            "image_url": {"url": f"data:image/png;base64,{img_b64}"}
        })
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": content}]
    )
    return response.choices[0].message.content
```

> [!abstract] 为什么要图文双发？
> **纯文本抽取搞不定表格、图表、扫描件**。把"抽取的文本"和"页面图像"一起发给 LLM，才能回答关于任何 PDF 内容的问题。文本提供精确字符信息，图像提供版面/表格/图形信息，互补。

> [!warning] 两个上限是启发式的，不是原则性阈值（p171，原书自己承认）
> `doc[:5]`（只看前 5 页）和 `text_content[:3000]`（文本截 3000 字符）**只是为了把 token 成本钉住**。
> - **视觉输入是主要成本**（每张高细节页面图像大约消耗**数百 input token**），所以限制前几页做视觉分析、文本截几千字符。
> - 更长的文档应该把这种**一刀切的上限**换成 **chunking + retrieval**：即给每份文档做一个 **mini-RAG**，用 5.3 的那些积木搭。

##### 5.4.3 Connecting tools to the agent（p171）

```python
# Listing 5.21 把文件系统工具注册给 agent
from scratch_agents.tools import tool
from scratch_agents.agent import Agent
# File system tools
@tool
def unzip_file(zip_path: str, extract_to: str = None) -> str:
    """Extract a zip file to the specified directory."""
    # Implementation from Listing 5.15
    (...)
# Configure with existing tools
tools = [
    search_web,
    unzip_file,
    list_files,
    read_file,
    read_media_file,
]
agent = Agent(
    model=LlmClient(model="gpt-5"),
    tools=tools,
    instruction="You are a helpful assistant that can search the web and "
                "explore files to answer questions.",
    max_steps=20
)
```

> [!note] 两个配置要点
> - **用 `@tool` 装饰器包装每个函数**，并与第 3 章的 web 搜索工具**一起注册**。
> - **由于文件探索需要多个连续步骤，`max_steps` 设为 20**（默认 10）。

> [!warning] MEAP 版参数名不一致（如实标注）
> 此处代码示例用的是 **`instruction=`**（单数），而第 4 章 Agent 构造函数的参数名是 **`instructions=`**（复数，见 Listing 4.15 / 4.24）。**原文此处存在参数名不一致**，按第 4 章定义应为 `instructions`。

> **现在 agent 可以像人类开发者一样探索文件系统了：给它一个 zip 文件，它会解压归档 → 查看文件夹结构 → 读取相关文件 → 找到答案。**

##### 5.4.4 Solving GAIA zip file problems（p172）

```python
# Listing 5.22 Preparing GAIA zip file problem
# Reset workspace to clean state
reset_workspace()
# Select a problem with zip file attachment
zip_problems = [p for p in problems_with_files if p['file_name'].endswith('.zip')]
problem = zip_problems[1]
file_path = WORK_DIR / problem['file_name']
# Construct prompt including file location
prompt = f"""{problem['Question']}
The attached file is located at: {file_path}
"""
print(prompt)
```

```python
# Listing 5.23 Running agent on zip file problem
response = await agent.run(prompt)
print(response)
```

> [!tip] 关键提示词技巧
> **把附件路径写进 prompt**（"The attached file is located at: ..."）—— 否则 agent 根本不知道文件在哪。这是 tool-using agent 的常见坑：工具齐备但缺少定位信息。

**实际探索过程（p173）**：

| 步骤 | 动作 | 观察 |
|---|---|---|
| 1 | `unzip_file` | 解压 |
| 2 | `list_files` | 出现两个文件：**`Job Listing.pdf`** 与 **`Applicants.xlsx`** |
| 3 | `read_media_file`(PDF) | 提取**任职资格要求** |
| 4 | `read_file`(Excel) | 读取**所有候选人数据** |
| 5 | LLM 交叉比对 | 把要求逐条比对每位候选人 → 得出答案 |

> [!abstract] 这一步最值得记的观察（p173）
> agent **没有用任何复杂搜索算法**就完成了导航。**文件名和扩展名就是天然提示**：
> - "Job Listing" → 说明这是要**拿来比对的要求**
> - "Applicants" → 说明这是要**拿来筛选的候选人数据**
>
> agent 利用命名约定与格式线索高效定位。这就是 structure-based search 的全部要义：**当结构本身携带语义时，结构即索引。**

#### 5.5 Extending agents with callbacks（p174）

Ch4 的 Agent 只提供"执行工具 + 收结果"的基础功能。但真实部署中会遇到：
- 执行某工具前需要**获得用户批准**
- 需要**压缩搜索结果**以管理上下文

> [!question] 这些需求需要改 Agent 的核心逻辑吗？
> **不需要。** 用 **Callback pattern** 就能在不触碰核心代码的前提下扩展 Agent 行为。本节给 Agent 加 Callback 机制，并通过两个实战例子学会使用它。

##### 5.5.1 The need for agent extension（p174）

**从上下文工程视角看扩展点** —— 在 agent 调用 LLM 与执行工具的过程中，有若干可以介入的点：

| 介入点 | 可以做什么 |
|---|---|
| **LLM 调用前** | **向上下文注入额外信息、压缩旧消息、或检查缓存响应** |
| **LLM 响应后** | **校验或对结果做后处理** |
| **工具执行前** | **为危险操作请求用户批准**，或**返回缓存结果** |
| **工具执行后** | **压缩结果**或**屏蔽敏感信息** |
| **整个执行完成后** | **保存对话**或**生成摘要** |

**Callback = 在特定执行点被调用的用户自定义函数。它们使我们能在不修改 agent 核心逻辑的前提下添加各种能力。**

> [!info] 建议复习原书图表：第 175 页 - 图 5.7（Callback 在 agent 执行流中的插入点）
> 一句话概括：**LLM callbacks 在 `think()` 前后被调用；tool callbacks 在 `act()` 里每次工具执行的前后被调用**；核心结论是**扩展点覆盖了"上下文进 LLM 之前/之后"与"工具执行之前/之后"两对闸门，足够实现绝大多数横切关注点**。

**五类 Callback**：

| Callback | 时机 | 用途 |
|---|---|---|
| **`before_llm_callback`** | LLM 调用**前** | 操纵上下文 |
| **`after_llm_callback`** | LLM 调用**后** | 拦截/后处理响应 |
| **`before_tool_callback`** | 工具执行**前** | **批准工具执行**（本章重点） |
| **`after_tool_callback`** | 工具执行**后** | **压缩结果**（本章重点） |
| **`after_run_callback`** | 整个 agent run 完成**后** | **把对话内容保存到 memory**（第 6 章用） |

> [!note] 范围说明
> **本节只实现与本章主题直接相关的 tool callbacks。其余 callback 遵循同样模式，完整代码在 GitHub 仓库。**

##### 5.5.2 Implementing tool callbacks（p175）

**回调的契约（语义约定）**：

| Callback | 签名 | 返回值效果 |
|---|---|---|
| `before_tool_callback` | `(context, tool_call)` | 返回**非 None** → **跳过**真实工具执行，用该值作为结果；返回 `None` → 正常执行工具 |
| `after_tool_callback` | `(context, tool_result)` | 返回**非 None** → **替换**原结果；返回 `None` → 保留原结果 |

> [!tip] Early Exit pattern
> 注册多个 callback 时，**在第一个返回非 None 的 callback 处停止执行**。这让你能叠加多条规则（如先查缓存 → 再查审批 → 最后默认放行），并保持短路语义。

**构造函数改动**：新增 `before_tool_callbacks` / `after_tool_callbacks` 两个 list；未提供时初始化为**空 list** —— 这样后续代码可以直接遍历，**不用到处写 None 检查**。

```python
# Listing 5.24 Adding callback parameters to Agent
class Agent:
    def __init__(
        self,
        model: LlmClient,
        tools: List[BaseTool] = None,
        instructions: str = "",
        max_steps: int = 10,
        output_type: Optional[Type[BaseModel]] = None,
        before_tool_callbacks: List[Callable] = None,
        after_tool_callbacks: List[Callable] = None,
    ):
        self.model = model
        self.instructions = instructions
        self.max_steps = max_steps
        self.tools = self._setup_tools(tools or [])
        self.output_type = output_type
        # Initialize callback lists
        self.before_tool_callbacks = before_tool_callbacks or []
        self.after_tool_callbacks = after_tool_callbacks or []
```

**`act()` 重构为三阶段（Listing 5.25，p177-178）**：

```python
import inspect

async def act(
    self, 
    context: ExecutionContext, 
    tool_calls: List[ToolCall]
) -> List[ToolResult]:
    tools_dict = {tool.name: tool for tool in self.tools}
    results = []
    for tool_call in tool_calls:
        if tool_call.name not in tools_dict:
            raise ValueError(f"Tool '{tool_call.name}' not found")
        tool = tools_dict[tool_call.name]
        tool_response = None
        status = "success"
        # Stage 1: Execute before_tool_callbacks
        for callback in self.before_tool_callbacks:
            result = callback(context, tool_call)
            if inspect.isawaitable(result):
                result = await result
            if result is not None:
                tool_response = result
                break
        # Stage 2: Execute actual tool only if callback didn't provide a result
        if tool_response is None:
            try:
                tool_response = await tool(context, **tool_call.arguments)
            except Exception as e:
                tool_response = str(e)
                status = "error"
        tool_result = ToolResult(
            tool_call_id=tool_call.tool_call_id,
            name=tool_call.name,
            status=status,
            content=[tool_response],
        )
        # Stage 3: Execute after_tool_callbacks
        for callback in self.after_tool_callbacks:
            result = callback(context, tool_result)
            if inspect.isawaitable(result):
                result = await result
            if result is not None:
                tool_result = result
                break
        results.append(tool_result)
    return results
```

| 阶段 | 做什么 | 短路条件 |
|---|---|---|
| **Stage 1** | 依次跑 `before_tool_callbacks` | 第一个返回非 None → 存进 `tool_response` 并 `break` |
| **Stage 2** | **仅当 `tool_response is None`** 才真跑工具 | 异常 → `status="error"` |
| **Stage 3** | 依次跑 `after_tool_callbacks` | 第一个返回非 None → **替换**整个 `tool_result` 并 `break` |

> [!tip] `inspect.isawaitable(result)` 的意义
> callback 既可以是**同步函数**也可以是**异步函数**（`async def`）。用 `isawaitable` 探测后按需 `await`，调用方无需事先声明类型。这与 Ch4 `FunctionTool.execute` 里用 `inspect.iscoroutine` 兼容同步/异步是**同一个套路**。

##### 5.5.3 Human in the loop: Tool execution approval（p178）

**虽然让 agent 自动执行任务很高效，但这有时是有风险的。文件删除、发送邮件、数据库修改这类敏感操作应该在执行前要求用户确认。Human in the Loop 模式正是为这类情况设计的。**

> [!info] 建议复习原书图表：第 178 页 - 图 5.8（Human in the Loop 的工具执行审批流程）
> 一句话概括：用户请求 "Clean up the project folder"，agent **在尝试调用 `delete_file` 工具时暂停并向用户请求批准**；核心结论是**审批不是"事后审计"，而是在工具执行前插入的一个可阻断闸门**。

```python
# Listing 5.26 实现 delete_file 工具
@tool
def delete_file(file_path: str) -> str:
    """Deletes a file. This action cannot be undone."""
    # Only returns message instead of actual deletion (for demo)
    return f"File {file_path} has been deleted."
```

> [!note] 这是一个 **dummy 实现**：**只返回消息而不真的删除文件**（用于演示）。

```python
# Listing 5.27 实现审批回调
# List of dangerous tools requiring approval
DANGEROUS_TOOLS = ["delete_file", "send_email", "execute_sql"]
def approval_callback(context: ExecutionContext, tool_call: ToolCall):
    """Requests user approval before executing dangerous tools."""
    # Execute immediately if not a dangerous tool
    if tool_call.name not in DANGEROUS_TOOLS:
        return None
    print(f"\n⚠ Dangerous tool execution requested")
    print(f"Tool: {tool_call.name}")
    print(f"Arguments: {tool_call.arguments}")
    response = input("Do you want to execute? (y/n): ").lower().strip()
    if response == 'y':
        print("✅ Approved. Executing...\n")
        return None  # Proceed with actual tool execution
    else:
        print("❌ Denied. Skipping execution.\n")
        return f"User denied execution of {tool_call.name}"
```

| 要点 | 说明 |
|---|---|
| **危险工具清单** | `DANGEROUS_TOOLS = ["delete_file", "send_email", "execute_sql"]` |
| **非危险工具** | **返回 `None` → 立即执行** |
| **危险工具** | 展示工具信息 + **等待用户输入**：输入 **`y` → 返回 `None`（允许真正执行）**；**其他任何输入 → 返回拒绝消息（跳过执行）** |
| **返回值是关键** | **返回 `None` → `act()` 执行真正的工具；返回字符串 → 该字符串作为工具结果，真正的工具不执行** |

> [!note] 为什么"返回拒绝消息"比"直接失败"好
> **LLM 能在下一步看到这个拒绝消息，并尝试不同的做法。** 这与 4.6.4 节"工具执行失败变成 error ToolResult"是同一个设计哲学。

```python
# Listing 5.28 创建带审批回调的 agent
agent = Agent(
    model=LlmClient(model="gpt-5"),
    tools=[list_files, read_file, delete_file],
    instructions="You are a helpful assistant that can explore and manage files.",
    max_steps=20,
    before_tool_callbacks=[approval_callback],
)
```

> **执行时的表现**：**`list_files` 这类安全工具无需批准就执行；只有当 `delete_file` 被调用时才出现审批提示。**

##### 5.5.4 Compressing search results（p180）

**回顾**：5.3.4 的练习确认了 **web 搜索结果可能消耗超过 37,000 token**，而**通过向量检索只抽取相关部分可节省 99% 以上，降到 304 token**。**但每次手动执行这个过程很麻烦。让我们用 `after_tool_callback` 在 agent 层面把它自动化。**

**思路**：**web 搜索工具执行后，如果结果太长，就用向量检索只抽取与 query 相关的部分。这个回调只应用于搜索工具，其他工具的结果原样通过。**

**回调流程**：① 检查工具名，**不是 `search_web` 就返回 `None`**；② 是搜索工具 → **检查结果长度，少于 2,000 字符就原样返回**；③ **长结果 → 找到该次搜索的 query，执行 5.3 节实现的 chunking 与向量检索**；④ **返回只含 top 3 chunks 的新 `ToolResult`**。

```python
# Listing 5.29 实现搜索压缩回调
def search_compressor(context: ExecutionContext, tool_result: ToolResult):
    """Callback that compresses web search results."""
    # Pass through unchanged if not a search tool
    if tool_result.name != "search_web":
        return None
    original_content = tool_result.content[0]
    # No compression needed if result is short enough
    if len(original_content) < 2000:
        return None
    # Extract search query matching the tool_call_id
    query = _extract_search_query(context, tool_result.tool_call_id)
    if not query:
        return None
    # Use functions implemented in section 5.3
    chunks = fixed_length_chunking(original_content, chunk_size=500, overlap=50)
    embeddings = get_embeddings(chunks)
    results = vector_search(query, chunks, embeddings, top_k=3)
    # Create compressed result
    compressed = "\n\n".join([r['chunk'] for r in results])
    return ToolResult(
        tool_call_id=tool_result.tool_call_id,
        name=tool_result.name,
        status="success",
        content=[compressed]
    )
```

```python
# Listing 5.30 从 context 中抽取搜索 query
def _extract_search_query(context: ExecutionContext, tool_call_id: str) -> str:
    """Extracts the search query for a specific tool_call_id from context."""
    for event in context.events:
        for item in event.content:
            if (isinstance(item, ToolCall)
                and item.name == "search_web"
                and item.tool_call_id == tool_call_id):
                return item.arguments.get("query", "")
    return ""
```

> [!warning] 为什么必须按 `tool_call_id` 精确匹配
> **`_extract_search_query` 辅助函数从 ExecutionContext 里找出某次特定搜索调用的 query。**
> **由于 LLM 可以并行请求多次搜索，按 `tool_call_id` 精确匹配比"简单找最近一次搜索"更安全。**

```python
# Listing 5.31 创建带多个 callback 的 agent
agent = Agent(
    model=LlmClient(model="gpt-5"),
    tools=[search_web, list_files, read_file, delete_file],
    instructions="You are a helpful assistant that can search the web and "
                 "explore files to answer questions.",
    max_steps=20,
    before_tool_callbacks=[approval_callback],
    after_tool_callbacks=[search_compressor],
)
```

> [!abstract] KEY INSIGHTS（本节结论）
> - **通过 Callback 模式，我们可以在不修改核心逻辑的前提下扩展 agent 行为。**
> - **`before_tool_callback` 在工具执行前介入。若返回值，则跳过实际执行并用该值作为结果**。可用于 **Human in the Loop 审批、缓存检查、输入校验**等。
> - **`after_tool_callback` 在工具执行后介入。若返回值，则替换原始结果**。可用于 **搜索结果压缩、敏感信息屏蔽、结果格式转换**等。
> - **通过组合多个 callback，我们能干净地处理复杂需求。每个 callback 职责单一，可按需增删。**

> [!warning] 同步 Human in the Loop 的局限（承上启下）
> **本节的 Human in the Loop 实现是同步的：`input()` 等待用户输入时整个程序阻塞。本地测试没问题，但在 web 服务或 API server 中不能用这种方式。**
> **第 6 章将实现异步 Human in the Loop：agent 不在中途暂停，而是通过"给用户的响应"请求批准，并在用户的响应到达时恢复执行。**
> **我们还会在第 6 章使用 `after_run_callback` —— 用它把对话内容在会话结束后保存到 Memory。**

#### 5.6 Summary（p183）

> [!abstract] Ch5 六条主线
> 1. **内部数据与 web 搜索需要不同策略**：单文件可直接读进上下文；多文件需要**探索**；大规模数据需要**检索机制**只取相关部分。
> 2. **四种检索方法各司其职**：keyword=精确匹配、vector=语义相似、graph=关系遍历、structure-based=导航有组织的文件系统。**生产系统常常组合多种方法**。
> 3. **向量检索**把文本转成数值向量，**语义相似变成几何距离**；pipeline = chunking → embeddings → cosine similarity。
> 4. **Structure-based search** 把文件系统组织本身当信息：文件夹名、文件名、目录层级都是有意义元数据，agent 用 `list_files` / `read_file` 这类简单工具就能导航。
> 5. **Callback pattern** 不改核心逻辑即可扩展 agent 行为：`before_tool_callback` → HITL 审批；`after_tool_callback` → 自动压缩搜索结果。
> 6. **通过检索做上下文工程能大幅降低 token**：本练习中只取相关 chunk 把 **37,000+ token 降到 304 token，省 99%**，同时保留答题所需信息。

**Ch5 自测**

1. TF-IDF 与 BM25 的关系？BM25 改进了哪两点？
2. 为什么 "sofa / couch" 是 keyword search 的经典反例？
3. Cosine similarity 与 Euclidean distance 的"相似判据"方向相反，分别是？
4. chunk 太大/太小各自的坏处？推荐 token 范围与 overlap 比例？
5. `fixed_length_chunking` 里 `start = end - overlap if end < len(text) else end` 为什么要有 else 分支？
6. 为什么需要向量数据库（ANN）？五个主流 DB 各自的定位？
7. 5.3.4 实验的三个关键数字（总 token / 选中 token / 节省率）与 top-3 的相似度区间？
8. `read_media_file` 为什么要**强制带 `query`** 参数？
9. PDF handler 为什么图文双发？`doc[:5]` 和 `text_content[:3000]` 是什么性质的阈值？
10. `before_tool_callback` 返回 None / 非 None 分别导致什么？`after_tool_callback` 呢？
11. 为什么 `_extract_search_query` 必须按 `tool_call_id` 匹配？
12. 为什么说本节的 HITL 是同步的、生产不可用？Ch6 怎么解决？

---

### 第 6 章 Adding memory to your agent（p184）

> [!abstract] 本章主线
> **记忆是把一个无状态工具与一个智能助手区分开来的东西。** 没有记忆，agent 无法回忆同一任务中先前的事件、无法延续更早会话的对话、也无法从过往经验中学习。**每次交互都从零开始，迫使用户重复上下文，也阻止 agent 随时间改进。**
> 本章按**三种使用模式**处理记忆：
> 1. **上下文优化策略**，防止**上下文爆炸**（context explosion —— 上下文占据模型上下文窗口的很大份额，或干脆超出它）
> 2. **Session 与 SessionManager**，维持跨多次交互的对话连续性，并把该架构扩展到**异步 human-in-the-loop** 工作流
> 3. **长期记忆系统**，跨会话边界抽取、存储与检索知识（用向量检索）

本章覆盖（原文 "This chapter covers"）：

- The role of memory in LLM agents
- Managing context growth with **sliding window, compaction, and summarization**
- Implementing **sessions** for multi-turn conversations
- Building **asynchronous human-in-the-loop** workflows
- Creating **long-term memory** for cross-session knowledge retention

> [!info] 建议复习原书图表：第 185 页 - 图 6.1（全书结构图，第 6 章高亮）
> 一句话概括：第 6 章对应"上下文工程 · Retrieval + Write + Reduce 三策略交汇"这一格；核心结论是**记忆不是一个功能，而是三个不同层次的问题，每层对应不同的存储与策略**。

#### 6.1 The anatomy of agent memory（p185）

本节：审视当前 agent 的局限 → 区分 short-term 与 long-term memory → 把 short-term 再按 agent 使用方式分成两种模式 → 讲清 Ch1 的 **Context Engineering** 框架如何与 memory 连接。

##### 6.1.1 Limitations of the current memory architecture（p185）

**目前的 agent 依赖一个"原始"的 ExecutionContext，运作方式很简单：执行期间追加一切，执行之后丢弃一切。简单任务能work，但缺乏有效管理信息的机制。**

**两个场景暴露问题**：

| 问题 | 场景 |
|---|---|
| **空间问题** | 解决复杂 GAIA 问题时，**工具调用结果快速累积** → **上下文可能超出 LLM 的窗口限制，在 agent 完成之前就崩掉** |
| **时间问题** | 作为跨多次对话的个人助手，**agent 在会话之间忘掉一切**。昨天说"我是 James，我做市场营销"的用户，今天必须重复这些信息 |

**三个基础概念（本章一切的基石，必背）**：

| 概念 | 定义 |
|---|---|
| **Session（会话）** | **用户与 agent 之间的一次单一的、连续的对话**。想象成**打开一个新的聊天窗口 —— 该窗口内讨论的一切都属于同一个 session**。关掉窗口、稍后开启新对话 → 创建一个新 session |
| **Short-term memory（短期记忆）** | **存储单次 session 内完成的工作**：对话历史、工具调用结果、中间推理 —— **全部存放在 `ExecutionContext.events` 里** |
| **Long-term memory（长期记忆）** | **在 session 结束后仍然存续的信息**。用户今天提到"我是做市场的" → 长期记忆确保 agent **下周还记得**，**即便是在一个全新的 session 中** |

> [!note] 两个存储的**入口方式**不同（关键区分）
> - **短期记忆：自动捕获 agent 所做的一切。**
> - **长期记忆：有选择性的 —— 在每次 run 结束时，有一个抽取步骤来决定哪些事实值得保存**（6.4 节实现）。

**挑战 1：上下文爆炸（CONTEXT EXPLOSION）**

- 许多 agent 用于**一次性执行**（如跑 GAIA 基准时，执行 `run()` 一次然后终止）→ **对这种情况，当前实现已足够**。
- **但在复杂问题中，多次工具调用会让上下文快速增长。核心挑战："我们如何在当前执行期间压缩上下文？"**

**挑战 2：缺乏对话连续性（LACK OF CONVERSATION CONTINUITY）**

- 当 agent 像对话式 chatbot 那样收到用户的多个请求，或**因某些工具执行需要用户批准而必须暂停**时，怎么办？**如何跨多次 `run()` 调用维持状态？**
- **没有恰当的会话管理，每次 `run()` 调用都是独立运作的，对话就断了。**

> [!info] 建议复习原书图表：第 186 页 - 图 6.2（有无 Session 的对比）
> 一句话概括：左侧无 session —— 问过 Project Alpha 之后的追问，**agent 不知道指的是哪个项目**；右侧有 session —— **多个 `run()` 调用共享同一个 Session，上下文被保留，agent 正确理解了指代**；核心结论是**"指代消解"这类最基本的对话能力要靠 session 机制提供，而不是靠模型猜**。

> [!note] Web 服务的类比（原文）
> **在 web 服务中，服务器是无状态运作的。每个 HTTP 请求被独立处理，请求结束时服务器内存被释放。用户 10 分钟后再发一条消息 → 这是一个新请求。**
> **维持对话上下文需要显式的工作**：① **给每次对话分配唯一的 `session_id`**；② **`run()` 结束时把会话状态保存到外部存储**；③ **下一次 `run()` 开始时加载先前的状态。**

**挑战 3：缺乏持久化知识（LACK OF PERSISTENT KNOWLEDGE）**

- 个性化 AI 助手："我是做市场的"这类今天分享的信息**下周应该还记得 —— 即便在一个新对话里**。
- **这与挑战 2 有根本区别**：
  - **对话连续性（挑战 2）**：在**同一个 `session_id` 内**维持上下文。**你可以关闭再打开聊天窗口，只要是同一个 session，上下文就还在。**
  - **持久化知识（挑战 3）**：**跨不同的 `session_id` 共享信息** —— **agent 在开启一个全新对话时仍记得这个用户。**

> [!info] 建议复习原书图表：第 187 页 - 图 6.3（长期记忆实现跨会话信息共享）
> 一句话概括：**每次 `run()` 创建一个 ExecutionContext，多个 run 组成一个 Session，session 中的重要信息被抽取并存储以备将来使用**；核心结论是**三层结构：run ⊂ session ⊂ long-term memory**。
> **注意（原文补正）**：图中为简化起见把存储过程画在 session 级别，**但实践中系统是在每次 `run()` 执行时运作的 —— 增量地存储与检索，以获得更精细的控制。**

##### 6.1.2 Context engineering and memory（p188）

Ch1 把 **Context Engineering** 定义为"**在正确的时间提供正确的信息**"，并提出五种策略。**Ch6（Memory）是其中三种策略汇聚的枢纽**。

**表 6.1 Context engineering strategies and related chapters（p188）**

| Strategy | Description | Related Chapters |
|---|---|---|
| **Generation** | 用 LLM 生成的输出构建上下文 | Chapter 7 |
| **Retrieval** | 把外部来源的信息带进上下文 | Chapter 3, Chapter 5, Chapter 6 |
| **Write** | 从上下文保存到外部存储 | Chapter 6, Chapter 8 |
| **Reduce** | 压缩与删除上下文 | Chapter 6 |
| **Isolate** | 把任务/工具分离到不同环境 | Chapter 8, Chapter 9 |

**三个 Pattern 与三个 Challenge 的对应（p189）**：

| Pattern | 对应 Challenge |
|---|---|
| **Pattern 1** in-run context management | Challenge 1：单次 `run()` 调用期间控制 context 增长 |
| **Pattern 2** continuous execution | Challenge 2：同一 session 内跨多次 `run()` 维持上下文 |
| **Pattern 3** long-term memory | Challenge 3：session 结束后保留并检索信息 |

**表 6.2 Mapping each pattern to strategies（p189）**

| Pattern | Primary Strategy | Description |
|---|---|---|
| **Patterns 1, 2** | **Reduce + Write** | 用 sliding window / compaction / summarization 管理不断膨胀的上下文，或把它分离到外部存储 |
| **Pattern 3** | **Write + Retrieval** | 抽取并存储记忆（Write）→ 下次 session 通过工具搜索取回（Retrieval） |

> [!abstract] 为什么把 Pattern 1 和 2 归为一组？
> 因为二者回答的是**同一个问题**："**如何管理此刻正发给 LLM 的上下文？**"
> - Pattern 1：在**单次 `run()` 内** context 增长时
> - Pattern 2：在**多次 `run()` 之间**对话历史累积时
>
> 解法也共用同一套 **Reduce** 策略：
> - **Sliding window**：只保留最近 N 条消息
> - **Compaction**：删除 tool call 及其结果，或存到文件
> - **Summarization**：压缩旧对话
>
> **唯一区别是数据待在哪**：Pattern 1 处理 `ExecutionContext` 内的 events；Pattern 2 由 `SessionManager` 加载 Session 里存的 events，然后**用同样的方式处理**。

#### 6.2 Managing context during execution（p189）

Pattern 1 的核心挑战：解复杂问题时 tool call 与结果不断累积，context 快速增长。

##### 6.2.1 Separating storage from presentation（p190）

> [!abstract] **上下文管理的第一原则：存储与呈现分离**
> `ExecutionContext.events` 里记录的所有 event **保持不可变（immutable）**；**只有**要发给 LLM 的 `LlmRequest.contents` 才被加工处理。

**WHY THIS SEPARATION MATTERS**：

把 `ExecutionContext` 当作 **ground truth**（完整、结构化的"发生了什么"全量记录），而 `LlmRequest` 只是**一个计算出来的投影（computed projection）**，可以针对每次具体模型调用去打磨和优化。

| 好处 | 说明 |
|---|---|
| **可追溯** | 没有原始历史就难以定位失败原因。要回答"它为什么从这些搜索结果里得出了错误结论"，你需要**那一刻的原始搜索结果** |
| **工具可引用** | 有些工具需要引用先前操作的结果（如 5.5.4 的 `_extract_search_query` 就要回溯 `ToolCall`）。**删掉原始记录，这些工具就会失灵** |

> [!tip] 类比：发照片到社交媒体
> 你保留**原图**，只在发布时**套滤镜**。原图在，你随时可以换个方式再处理。
> `ExecutionContext` = 保存完整执行历史的仓库；`LlmRequest` = 为投递给 LLM 而对历史做加工的那一层。**你可以改变 LLM 看待上下文的方式，而无需迁移或修改已存的数据。**

**IMPLEMENTATION VIA CALLBACKS（p190-191）**

用 Ch5 引入的 **`before_llm_callback`** —— 它在 **LLM 调用之前**执行，提供了加工 `LlmRequest` 的机会。

```
before_llm_callback(context: ExecutionContext, request: LlmRequest) -> Optional[LlmResponse]
```

| 返回值 | 效果 |
|---|---|
| `None` | LLM 调用照常进行，使用**被修改后的** request |
| `LlmResponse` | **跳过** LLM 调用，直接用该 response |

> [!warning] 关键约束
> **`ExecutionContext.events` 是只读的**，所有修改只发生在 `LlmRequest.contents` 里。这条纪律保证了"存储与呈现分离"不被破坏。

**用闭包模式做可配置的优化器（p190-191）**：

为了灵活调整 token 阈值这类配置，`create_optimizer_callback` 接收**一个优化函数**和**一个阈值**，生成一个 callback 函数；生成的 callback **只在 token 数超过阈值时**才调用优化函数。

```python
# Listing 6.1 Creating an optimizer callback with a threshold
def create_optimizer_callback(apply_optimization, threshold: int = 50000):
    """Factory function that creates a callback applying optimization strategy"""
    async def callback(
        context: ExecutionContext,
        request: LlmRequest
    ) -> Optional[LlmResponse]:
        token_count = count_tokens(request)
        if token_count < threshold:
            ...
```

> [!note] 优化函数的签名是 `(context, request) -> None`
> 之所以要接收 `context`，是因为**执行状态需要记到 `context.state` 里**（例如"压缩进行到哪一步了"）。这正是 Ch4 `ExecutionContext` 里那个灵活 `state: Dict[str, Any]` 字段的用武之地。

##### 6.2.2 Sliding window strategy（p191）

**最简单的做法：只保留最近 N 条消息。通过丢弃较旧的消息、只留最新的，你限制了上下文大小。**

```python
# Listing 6.2 滑动窗口策略实现
def apply_sliding_window(
    context: ExecutionContext,
    request: LlmRequest,
    window_size: int = 20
) -> None:
    """Sliding window that keeps only the most recent N messages"""
    contents = request.contents
    # Find user message position
    user_message_idx = None
    for i, item in enumerate(contents):
        if isinstance(item, Message) and item.role == "user":
            user_message_idx = i
            break
    if user_message_idx is None:
        return
    # Preserve up to user message
    preserved = contents[:user_message_idx + 1]
    # Keep only the most recent N from remaining items
    remaining = contents[user_message_idx + 1:]
    if len(remaining) > window_size:
        remaining = remaining[-window_size:]
    request.contents = preserved + remaining
```

**三步**（原文归纳）：

1. **遍历 contents 找到用户最初的问题**；
2. **无条件保留到 user message 为止的一切**，确保 agent 保留问题上下文；
3. **从后续条目（assistant 消息、tool calls、tool results）中只保留最近 `window_size` 条**。

> 默认 `window_size=20`。用法：把它传给 `create_optimizer_callback`。

```python
# Listing 6.3 把滑动窗口与优化器回调配合使用
optimizer = create_optimizer_callback(
    apply_optimization=apply_sliding_window,
    threshold=30000
)
agent = Agent(
    model=LlmClient(model="gpt-5"),
    before_llm_callback=optimizer
)
```

> [!warning] 滑动窗口的局限（LIMITATIONS，原文）
> **滑动窗口实现简单、可预测，但有若干局限：**
> - **N 小 → 可能丢失重要上下文；N 大 → 又没解决上下文爆炸问题。**
> - **更根本的是：消息数量不是上下文大小的好指标。一个文件读取结果只是一条消息，但它可能占据数万 token。**
> - **→ 因此，更精确的管理需要直接测量 token 数。**

##### 6.2.3 Token counting（p193）

LLM 的真实上限由 **token 数**决定，不是消息条数。一次文件读取可能占 10,000 token，而 20 轮短对话加起来才 500 token。

**引入 tiktoken**：OpenAI 提供的 tokenizer 库，与 GPT 模型实际使用的 tokenizer **完全一致**，可算精确 token 数。即使用其他模型（Claude、Gemini 等），也可作为**粗略估计**。

```python
# Listing 6.4 Token counting with tiktoken
def count_tokens(request: LlmRequest) -> int:
    """Calculate total token count of LlmRequest"""
    import tiktoken
    from .llm import build_messages
    # Select encoding for model, use default on failure
    try:
        encoding = tiktoken.encoding_for_model(request.model_id or "gpt-5")
    except KeyError:
        encoding = tiktoken.get_encoding("o200k_base")
    # Convert to API message format then count tokens
    messages = build_messages(request)
    total_tokens = 0
    for message in messages:
        # Per-message overhead (role, separators, etc.)
        total_tokens += 4
        # Content tokens
        if message.get("content"):
            total_tokens += len(encoding.encode(message["content"]))
        # tool_calls tokens
        if message.get("tool_calls"):
            for tool_call in message["tool_calls"]:
                func = tool_call.get("function", {})
                if func.get("name"):
                    total_tokens += len(encoding.encode(func["name"]))
                if func.get("arguments"):
                    total_tokens += len(encoding.encode(func["arguments"]))
    # Tool definition tokens
    if request.tools:
        for tool in request.tools:
            tool_def = tool.tool_definition
            total_tokens += len(encoding.encode(json.dumps(tool_def)))
    return total_tokens
```

| 计数项 | 细节 |
|---|---|
| **每条消息固定开销** | `+4`（role、分隔符等） |
| content | `len(encode(content))` |
| tool_calls | 函数名 + arguments 分别编码累加 |
| **tool definitions** | 每个工具的 `tool_definition` 序列化成 JSON 后编码 —— **别忘了这部分也占 token！** |

关键做法：**先用 `build_messages(request)` 转成实际发给 API 的格式**再计数 —— 这样得到的是**含 instructions、contents、tool definitions 的准确总数**。

> [!abstract] WHY OPTIMIZATION MATTERS EVEN BELOW THE LIMIT（p195）—— 本节最重要的观念
> 现代模型支持 128K 到 1M+ token 的窗口，你可能以为只在逼近上限时才需要优化。**但 context 膨胀在远未触顶时就已经制造问题。**
> 即使在限额内，臃肿的上下文带来三个问题：
> 1. **成本与延迟**随 token 数增长 —— 按 token 计价，且 **TTFT（time-to-first-token）随上下文增大而变长**
> 2. **无关信息干扰模型** —— 研究表明模型难以在长上下文中找到埋在里面的相关信息，即 **"lost in the middle"** 现象
> 3. 需要为模型的**回复预留空间**
>
> **近年的研究与生产经验显示：性能退化在远低于宣传的上下文上限时就已开始。**
> - Chroma 的 **"**Context Rot**" 研究（2025）**：随着输入变长，模型性能在**即便很简单的任务上**也变得越来越不可靠
> - **Manus 工程团队**："模型性能在超过某个上下文长度后趋于退化，**即便窗口技术上还支持**"
>
> 具体阈值因模型、任务复杂度、用例而异，但**共识很清楚：最优工作上下文远小于最大窗口**。一般原则：**把上下文最小化到任务真正需要的程度**。

> [!note] 本书例子用小阈值（约 20K token）
> 目的是**让压缩与上下文管理行为清晰可见**（否则要跑到 100K+ 才观察得到）。

##### 6.2.4 Compaction strategy（p195）

> [!abstract] 核心思想
> **Compaction = 把"已经处理过的数据"替换成轻量级引用。**
> **如果你已经读过某个文件并完成了分析，就没必要把整个文件内容留在上下文里。相反，你留一条提示说"这个文件被读过了，需要时可以重读"。**
> **这种做法遵循 "scope by default" 原则：给 agent 完成任务所需的最小上下文，让它在真正需要时显式地请求更多。** agent 看到的是类似 **"Search results processed. Re-search if needed."** 的引用；**如果它真的再次需要那些数据，它就调用那个工具。**

**两种压缩类型（按压缩目标划分）**：

| 类型 | 针对 | 场景 | 例子 |
|---|---|---|---|
| **TOOLCALL COMPRESSION**（写操作） | `ToolCall` 的 **arguments** | **像 `create_file` 这类把数据存到外部的工具，其 ToolCall 参数里含大数据** | 把 10,000 字符的报告存进文件 → `ToolCall(name="create_file", arguments={"path": "report.md", "content": "...10000 字符..."})` |
| **TOOLRESULT COMPRESSION**（读操作） | `ToolResult` 的 **content** | **像 `read_file`、`search_web` 这类从外部取数据的工具，其 ToolResult 内容含大量数据** | 文件内容或搜索结果**可能占据数万 token** |

> [!note] 压缩成什么
> - **写操作**：**已存进文件的内容没必要继续留在上下文里 → 从 ToolCall 参数里移除，替换成一条引用消息。**
> - **读操作**：**如果 agent 已经处理过这些信息，就只留下"检索到了什么信息"，而不是原始数据。若 agent 需要再次引用，它可以再调一次工具。**

> [!warning] 重新调用工具不是免费的（原文明确承认的 trade-off）
> **Compaction 用 LLM token 换来一次额外的工具调用** —— 这可能意味着 **API 费用、增加的延迟**，以及（**对 `search_web` 这类工具而言**）**第二次调用得到略微不同的结果**。
> **只有当"被丢弃的数据块"相对于这些重新获取的成本足够大时，这个策略才划算。**

```python
# Listing 6.5 Compaction 策略实现
# Tools to compress ToolCall arguments
TOOLCALL_COMPACTION_RULES = {
    "create_file": "[Content saved to file]",
}
# Tools to compress ToolResult content
TOOLRESULT_COMPACTION_RULES = {
    "read_file": "File content from {file_path}. Re-read if needed.",
    "search_web": "Search results processed. Query: {query}. Re-search if needed.",
    "tavily_search": "Search results processed. Query: {query}. Re-search if needed.",
}

def apply_compaction(context: ExecutionContext, request: LlmRequest) -> None:
    """Compress tool calls and results into reference messages"""
    tool_call_args: Dict[str, Dict] = {}
    compacted = []
    for item in request.contents:
        if isinstance(item, ToolCall):
            # Save arguments (for use when compressing ToolResult later)
            tool_call_args[item.tool_call_id] = item.arguments
            # If the ToolCall itself is a compression target (create_file, etc.)
            if item.name in TOOLCALL_COMPACTION_RULES:
                compressed_args = {
                    k: TOOLCALL_COMPACTION_RULES[item.name] if k == "content" else v
                    for k, v in item.arguments.items()
                }
                compacted.append(ToolCall(
                    tool_call_id=item.tool_call_id,
                    name=item.name,
                    arguments=compressed_args
                ))
            else:
                compacted.append(item)
        elif isinstance(item, ToolResult):
            # If ToolResult is a compression target (read_file, search_web, etc.)
            if item.name in TOOLRESULT_COMPACTION_RULES:
                args = tool_call_args.get(item.tool_call_id, {})
                template = TOOLRESULT_COMPACTION_RULES[item.name]
                compressed_content = template.format(
                    file_path=args.get("file_path", args.get("path", "unknown")),
                    query=args.get("query", "unknown")
                )
                compacted.append(ToolResult(
                    tool_call_id=item.tool_call_id,
                    name=item.name,
                    status=item.status,
                    content=[compressed_content]
                ))
            else:
                compacted.append(item)
        else:
            compacted.append(item)
    request.contents = compacted
```

| 实现要点 | 说明 |
|---|---|
| **单趟 for 循环** | **用一个循环同时处理 ToolCalls 与 ToolResults** |
| **为什么能单趟** | **因为 ToolCall 总是出现在它对应的 ToolResult 之前 → 遇到 ToolCall 时先把它的 arguments 存起来，供稍后压缩 ToolResult 时使用** |
| **两张规则表** | **`TOOLCALL_COMPACTION_RULES`（压缩 ToolCall 参数的工具）与 `TOOLRESULT_COMPACTION_RULES`（压缩 ToolResult 内容的工具）** |
| **引用模板** | 用 `{file_path}` / `{query}` 占位符格式化，从保存的 args 里取值 |

> [!note] 效果（原文原话）
> **这把"每次 prompt 里都有 100K token 的噪声"变成了一个精确的、按需取用的资源。数据可以很大，但上下文窗口保持精简。**

> [!warning] 与 Prompt Caching 的冲突（TRADE-OFFS WITH PROMPT CACHING，重要）
> **做 compaction 时必须考虑 prompt caching。**
> - **Prompt caching 是 LLM API 提供的成本优化特性：当连续请求的 prompt 初始部分相同时，API 复用之前计算过的结果。这可以把成本降低最高 90%，并加快响应时间。OpenAI、Anthropic、Google 都支持，且自动应用、无需特殊配置。**
> - **问题在于：compaction 会修改过去的消息。而 prompt caching 靠的是"复用相同前缀的计算"。**
>
> ```text
> Step 5: [system][user][msg1][msg2][msg3][msg4][msg5]
> Step 6: [system][user][msg1][msg2][msg3][msg4][msg5][msg6]
>          ↑ 只有这部分需要重新计算
>
> Step 6 (Compacted): [system][user][msg1][compressed msg2][msg3]...[msg6]
>                                        ↑ 改了 → 之后的一切都 cache miss
> ```
>
> **解法：基于阈值的优化。低于某个阈值时保持上下文稳定，以保留缓存收益。只有当上下文溢出的代价超过缓存未命中的代价时才修改。我们已实现的 `create_optimizer_callback` 正是承担这个角色。**

```python
# Below 50000 tokens, don't apply Compaction (maintain caching benefits)
# At 50000 tokens or above, apply Compaction (prevent degradation)
optimizer = create_optimizer_callback(
    apply_optimization=apply_compaction,
    threshold=50000
)
```

##### 6.2.5 Summarization strategy（p199）

**Compaction 只针对特定的 tool call 与结果。** 如果是**普通对话**或 **agent 的推理过程**变长，compaction 就无能为力了 —— 这时用 **summarization 作为最后手段（last resort）**。

**SELECTING SUMMARIZATION TARGETS**：

- 优先选**最旧的消息**作为摘要目标
- 但**用户的原始问题必须保留** —— agent 绝不能忘了自己正在解什么
- **只摘要中间过程**：调用了哪些工具、发现了什么信息、进展如何
- 摘要结果**加到 system prompt 里**

**DESIGNING THE SUMMARY PROMPT（p199-200）**：要求**结构化输出**以保证摘要的一致性。

```python
SUMMARIZATION_PROMPT = """You are summarizing an AI agent's work progress.
Given the following execution history, extract:
1. Key findings: Important information discovered
2. Tools used: List of tools that were called
3. Current status: What has been accomplished and what remains
Be concise. Focus on information that will help the agent continue its work.

Execution History:
{history}

Provide a structured summary."""
```

> [!note] 摘要要抽什么
> 三类：**关键发现**（发现了什么重要信息）、**用过的工具**、**当前状态**（已完成什么、还剩什么）。并明确要求 "Focus on information that will help the agent continue its work" —— 摘要的目的不是存档，而是**让 agent 能接着干**。

**IMPLEMENTATION（Listing 6.6，p200-202）** —— 四步：

1. 找到 **user message 位置**，标出保留范围的起点
2. 保留最近 **`keep_recent`** 条消息的原始形态
3. 用 **LLM 摘要**中间过程
4. 重构成 "**用户问题 + 摘要消息 + 最近消息**"

```python
# Listing 6.6 Summarization strategy implementation
async def apply_summarization(
    context: ExecutionContext,
    request: LlmRequest,
    llm_client: LlmClient,
    keep_recent: int = 5
) -> None:
    """Replace old messages with a summary"""
    contents = request.contents
    # Find user message position
    user_idx = None
    for i, item in enumerate(contents):
        if isinstance(item, Message) and item.role == "user":
            user_idx = i
            break
    if user_idx is None:
        return
    # Check previous summary position (skip already-summarized portions)
    last_summary_idx = context.state.get("last_summary_idx", user_idx)
    # Calculate summarization target range
    summary_start = last_summary_idx + 1
    summary_end = len(contents) - keep_recent
    # Overlap prevention: exit if nothing to summarize or range is invalid
    if summary_end <= summary_start:
        return
    # Determine portions to preserve (no overlap)
    preserved_start = contents[:last_summary_idx + 1]
    preserved_end = contents[summary_end:]
    to_summarize = contents[summary_start:summary_end]
    # Generate summary
    history_text = format_history_for_summary(to_summarize)
    summary = await generate_summary(llm_client, history_text)
    # Add summary to instructions
    request.append_instructions(f"[Previous work summary]\n{summary}")
    # Keep only preserved portions in contents
    request.contents = preserved_start + preserved_end
    # Record summary position
    context.state["last_summary_idx"] = len(preserved_start) - 1
```

```python
def format_history_for_summary(items: List[ContentItem]) -> str:
    """Convert ContentItem list to text for summarization"""
    lines = []
    for item in items:
        if isinstance(item, Message):
            lines.append(f"[{item.role}]: {item.content[:500]}...")
        elif isinstance(item, ToolCall):
            lines.append(f"[Tool Call]: {item.name}({item.arguments})")
        elif isinstance(item, ToolResult):
            content_preview = str(item.content[0])[:200] if item.content else ""
            lines.append(f"[Tool Result]: {item.name} -> {content_preview}...")
    return "\n".join(lines)

async def generate_summary(llm_client: LlmClient, history: str) -> str:
    """Generate history summary using LLM"""
    request = LlmRequest(
        instructions=[SUMMARIZATION_PROMPT.format(history=history)],
        contents=[Message(role="user", content="Please summarize.")]
    )
    response = await llm_client.generate(request)
    for item in response.content:
        if isinstance(item, Message):
            return item.content
    return ""
```

| 实现要点 | 说明 |
|---|---|
| `context.state["last_summary_idx"]` | 记录上次摘要位置，**避免重复摘要**已摘要过的部分 |
| `summary_end = len(contents) - keep_recent` | 末尾 `keep_recent` 条**原样保留**（最近的消息最相关） |
| `if summary_end <= summary_start: return` | 防重叠/防无效区间 |
| 摘要放进 **`instructions`** | `request.append_instructions(...)` —— 作为 system prompt 片段，而不是塞回 contents |
| `format_history_for_summary` 的截断 | Message 截 500 字符、ToolResult 截 200 字符 —— **连喂给摘要模型的输入本身也要省** |
| 摘要用**独立的** `LlmClient` | 见下文：用便宜模型 |

> [!abstract] COMPACTION VS. SUMMARIZATION（p202-203）
> | | Compaction | Summarization |
> |---|---|---|
> | 性质 | **确定性**（deterministic）：按工具名即可精确预测会压掉什么 | **语义性**（semantic）：由 LLM 判断什么重要 |
> | 成本/速度 | 免费、快、可预测 | 需要**额外一次 LLM 调用** |
> | 顺序 | **先做** | 只在 compaction 不够时才做 |
> | **可逆性** | **可逆** —— agent 可以**再调一次工具**拿回原始数据 | **不可逆** —— 原始推理**永久丢失** |
>
> 因为可逆性差异，**务必先 compaction，不够了才 summarization**。

##### 6.2.6 Hierarchical context management（p203）

**应该按什么顺序应用这些策略？** 按成本与效果的层次化方案（图 6.4）：

> [!info] 建议复习原书图表：第 203 页 - 图 6.4 Context management strategy decision flow
> ① 测 token → **低于阈值：什么都不做**（保住 prompt caching 收益，避免无谓处理）
> ② 超阈值 → 应用 **compaction**（免费且快；多数情况下文件读取/搜索结果就是 context 增长的元凶，**往往 compaction 单独就够**）
> ③ compaction 后仍超 → 应用 **summarization**（最后手段：有额外 LLM 调用成本，但**好过因 context 错误而失败**）

**INTEGRATED IMPLEMENTATION：做成类更干净（Listing 6.7，p205-206）**

```python
class ContextOptimizer:
    """Hierarchical context optimization strategy"""
    def __init__(
        self,
        llm_client: LlmClient,
        token_threshold: int = 50000,
        enable_compaction: bool = True,
        enable_summarization: bool = True,
        keep_recent: int = 5
    ):
        self.llm_client = llm_client
        self.token_threshold = token_threshold
        self.enable_compaction = enable_compaction
        self.enable_summarization = enable_summarization
        self.keep_recent = keep_recent

    async def __call__(
        self,
        context: ExecutionContext,
        request: LlmRequest
    ) -> Optional[LlmResponse]:
        """Register as before_llm_callback"""
        # Step 1: Measure tokens
        if count_tokens(request) < self.token_threshold:
            return None
        # Step 2: Apply Compaction
        if self.enable_compaction:
            apply_compaction(context, request)
            if count_tokens(request) < self.token_threshold:
                return None
        # Step 3: Apply Summarization
        if self.enable_summarization:
            await apply_summarization(
                context,
                request,
                self.llm_client,
                self.keep_recent
            )
        return None
```

> [!tip] 用 `__call__` 让实例直接当 callback
> `ContextOptimizer` 实例**可调用**，所以能直接注册为 `before_llm_callback=optimizer`。**每阶段之后重新测 token，一旦低于阈值立即返回** —— 不做多余的工作。

**注册到 Agent（p206）**：

```python
optimizer = ContextOptimizer(
    llm_client=LlmClient(model="gpt-5-mini"),
    token_threshold=50000,
    enable_compaction=True,
    enable_summarization=True
)
agent = Agent(
    model=LlmClient(model="gpt-5"),
    tools=[search_web, read_file, create_file],
    instructions="You are a helpful research assistant.",
    max_steps=30,
    before_llm_callback=optimizer
)
```

> [!tip] 摘要用便宜模型（p206）
> **优化用的 LLM 用 `gpt-5-mini`**（降成本），**agent 主模型用 `gpt-5`**（更强）。摘要是"辅助任务"，不需要最强模型 —— 这是 agent 系统里常见的**模型分级（model tiering）**策略。

> [!note] 原书 threshold 注释（p199）
> `# Below 50000 tokens, don't apply Compaction (maintain caching benefits)`
> `# At 50000 tokens or above, apply Compaction (prevent degradation)`
> 即 **50K 是"缓存收益 vs 性能退化"的权衡点**（本书示例为了便于观察，实际用的是 ~20K）。

#### 6.3 Continuous execution: Session and state management（p206）

Pattern 2 的核心挑战：**如何在多次 `run()` 调用之间维持对话上下文**。当前 agent 每次 `run()` 都新建 `ExecutionContext`，执行结束信息全丢 —— **既不记得昨天的对话，也不记得片刻前的对话**。

**Session + SessionManager 的效果**：

```python
# Maintaining conversation continuity with the same session_id
result1 = await agent.run("My name is Alice", session_id="session_1")  
# → "Nice to meet you, Alice!"
result2 = await agent.run("What's my name?", session_id="session_1")   
# → "Your name is Alice."
```

> [!abstract] Session 的价值不止于聊天历史（p207）
> Session 不只存对话历史，还能存**中间执行状态**。利用这一点，可以**克服 Ch5 同步 HITL 实现的根本局限**。
>
> **Ch5 的做法**：危险工具执行前用 `input()` 在终端问 "Do you approve? (Y/N)" 并等待 —— **本地开发没问题，生产服务不可用**。
> **解法**：遇到需要审批的工具时**暂停 agent 执行 → 保存状态 → 稍后恢复**。
> - agent 遇到需审批的 tool call → **把当前执行状态存进 session 并立即返回**
> - 用户随后可以：在网页上点按钮、在手机 app 里响应通知、**甚至几天后通过邮件批准**
> - 批准到达 → **恢复保存的状态，继续执行**

**本节两个目标**：

| Part | 内容 |
|---|---|
| **Part 1: Session Fundamentals** | `Session` 类与 `SessionManager` 的结构，与 agent 集成以支持多轮对话 |
| **Part 2: Human-in-the-Loop** | 利用 session 的状态持久化实现**异步工具审批**工作流 —— 亲眼看到 Session 的价值远超"存个聊天历史" |

##### 6.3.1 The session class（p207）

**Session = 一个容器，装着所有必须跨多次 `run()` 调用持久化的信息。** 两个核心用途：
1. 存**对话历史**，以便延续先前的对话
2. 存**任意执行状态**，以便**恢复被中断的任务**

> [!info] 建议复习原书图表：第 208 页 - 图 6.5 Relationship between session and ExecutionContext
> **`ExecutionContext` vs `Session` 的生命周期**：
> - `ExecutionContext`：持有**单次 `run()` 执行**期间的所有 events 与状态；执行结束即不再使用
> - `Session`：**跨多次 `run()` 执行**持久存在
>
> 模式：**每次 `run()` 完成时把必要信息存进 Session；下次 `run()` 开始时从 Session 恢复。**

```python
# Listing 6.8 Session class design
class Session(BaseModel):
    """Container for persistent conversation state across multiple run() calls."""
    session_id: str
    user_id: str | None = None
    events: list[Event] = Field(default_factory=list)
    ...
```

| 字段 | 作用 |
|---|---|
| `session_id` | 唯一标识会话 |
| `user_id` | 可选，标识用户 |
| `events` | **跨多次 `run()` 累积**的所有 events |
| `state` | `dict[str, Any]`，存任意执行状态 |
| timestamps | 创建时间与最后更新时间 |

> [!tip] `state: dict[str, Any]` 是 Session 设计的点睛之笔（p208）
> 它可以存**任何**数据：**HITL 场景里等待审批的 pending tool call**、或**一个长任务的进度**。
> 采用这种**泛型设计**是为了：**不必修改 Session 类本身，就能支持多样的执行模式。**（呼应 Ch4 `ExecutionContext.state` 的同样设计哲学）

```python
state: dict[str, Any] = Field(default_factory=dict)
created_at: datetime = Field(default_factory=datetime.now)
updated_at: datetime = Field(default_factory=datetime.now)
```

##### 6.3.2 Managing sessions with SessionManager（p209）

`Session` 只是数据容器，**不知道如何创建或持久化自己** —— 需要一个 manager。

**四个核心职责**：

| 职责 | 说明 |
|---|---|
| **Create** | 新建 session 并存储 |
| **Get** | 按 `session_id` 查找并返回已有 session |
| **Get or Create** | 有则返回，无则创建 |
| **Save** | 把变更持久化回存储 |

先定义**抽象类**，再按存储类型提供具体实现：`InMemorySessionManager` 用 Python 字典；生产环境可换成**数据库支持的实现**。

```python
# Listing 6.9 BaseSessionManager abstract class
from abc import ABC, abstractmethod

class BaseSessionManager(ABC):
    """Abstract base class for session management."""
    @abstractmethod
    async def create(
        self, 
        session_id: str, 
        user_id: str | None = None
    ) -> Session:
        """Create a new session."""
        pass

    @abstractmethod
    async def get(self, session_id: str) -> Session | None:
        """Retrieve a session by ID. Returns None if not found."""
        pass

    @abstractmethod
    async def save(self, session: Session) -> None:
        """Persist session changes to storage."""
        pass

    async def get_or_create(
        self, 
        session_id: str, 
        user_id: str | None = None
    ) -> Session:
        """Get existing session or create new one."""
        session = await self.get(session_id)
        if session is None:
            session = await self.create(session_id, user_id)
        return session
```

> [!tip] 两个设计决策（p209）
> 1. **`get_or_create` 不是抽象方法**：它只是 `get` + `create` 的组合，实现成普通方法即可。**子类只需实现 `get` 和 `create`，`get_or_create` 自动可用。**
> 2. **所有方法都声明为 `async`**：`InMemorySessionManager` 其实不需要异步，但**用数据库或外部 API 的实现需要**。在抽象类里定义异步接口，就能**换实现而不改调用方代码**。（这是典型的"为最严格的实现设计接口"）

```python
# Listing 6.10 InMemorySessionManager implementation
class InMemorySessionManager(BaseSessionManager):
    """In-memory session storage for development and testing."""
    def __init__(self):
        self._sessions: dict[str, Session] = {}

    async def create(
        self, 
        session_id: str, 
        user_id: str | None = None
    ) -> Session:
        """Create a new session."""
        if session_id in self._sessions:
            raise ValueError(f"Session {session_id} already exists")
        session = Session(
            session_id=session_id,
            user_id=user_id
        )
        self._sessions[session_id] = session
        return session

    async def get(self, session_id: str) -> Session | None:
        """Retrieve a session by ID."""
        return self._sessions.get(session_id)

    async def save(self, session: Session) -> None:
        """Save session to storage."""
        self._sessions[session.session_id] = session
```

- `create` 遇到同 id 已存在 → **`raise ValueError`**，防止**意外覆盖**已有会话。
- 用 Python 字典存储 → **程序终止时所有 session 丢失**。生产需替换为数据库实现。

##### 6.3.3 Integrating sessions into the agent（p212）

两部分改动：**扩展 `ExecutionContext` 以引用 session** + **修改 `run()` 以加载和保存 session**。

**EXTENDING EXECUTIONCONTEXT（p212-213）**

> [!abstract] 职责转移
> 引入 session 后，**events 与 state 改为住在 Session 里**，而 `ExecutionContext` 只**持有对当前 session 的引用**。

> [!tip] 向后兼容的关键手段：用 `@property` 做透明访问
> 现有代码大量使用 `context.events` 和 `context.state`。把它们改成 property，内部返回 `session.events` / `session.state`，**这些代码一行都不用改**。

```python
# Listing 6.11 ExecutionContext with session support
@dataclass
class ExecutionContext:
    # Existing attributes...
    # Session support
    session: Session | None = None
    session_manager: BaseSessionManager | None = None

    @property
    def events(self) -> list[Event]:
        if self.session:
            return self.session.events

    @property
    def state(self) -> dict[str, Any]:
        if self.session:
            return self.session.state

    def add_event(self, event: Event):
        """Append an event to the execution history."""
        self.events.append(event)
        # Update session timestamp if available
        if self.session:
            self.session.updated_at = datetime.now()
```

| 新字段 | 作用 |
|---|---|
| `session` | 当前执行所属的 session |
| `session_manager` | 负责 session 的持久化与检索 |

> [!warning] Listing 6.11 的 property 缺少 `else` 分支（p213）
> `if self.session: return self.session.events` —— **当 `session is None` 时隐式返回 `None`**，`add_event` 里的 `self.events.append(...)` 就会 `AttributeError`。
> 原书此处代码不完整（标注了 `# Existing attributes...`，且 Ch4 版本 `events` 是普通字段）。完整实现应当在没有 session 时回退到一个本地 list。**复习时以仓库代码为准。**

**MODIFYING AGENT INITIALIZATION（Listing 6.12，p214-215）**：

```python
class ToolCallingAgent:
    """Tool-calling agent with session support."""
    def __init__(
        self,
        model: LlmClient,
        tools: list[BaseTool] | None = None,
        instructions: str = "",
        max_steps: int = 10,
        session_manager: BaseSessionManager | None = None,
    ):
        self.model = model
        self.instructions = instructions
        self.max_steps = max_steps
        self.tools = self._setup_tools(tools or [])
        # Use provided session manager or create default
        self.session_manager = session_manager or InMemorySessionManager()
```

未提供 `session_manager` 时**默认用 `InMemorySessionManager()`** —— 又一次"开箱可用，可替换"的设计。

> [!warning] 类名不一致（p214 vs p216）
> Listing 6.12 里类名是 **`ToolCallingAgent`**，而 Listing 6.14 用的是 **`Agent`**。原书前后不一致，实际应为同一个类（仓库里可能做了重命名）。

**MODIFYING THE RUN() METHOD（Listing 6.13，p215-216）**：

```python
async def run(
    self, 
    user_input: str,
    session_id: str | None = None,
    context: ExecutionContext | None = None,
) -> AgentResult:
    """Execute the agent with optional session support."""
    # Load or create session if session_id is provided
    session = None
    if session_id:
        session = await self.session_manager.get_or_create(session_id)
    # Create context with session support
    if context is None:
        context = ExecutionContext(
            session=session,
            session_manager=self.session_manager,
        )
    # Existing run() logic...
    # Save session if available
    if session:
        await self.session_manager.save(session)
    return AgentResult(output=context.final_result, context=context)
```

三处新增：① 接受 `session_id` 参数 ② 执行开始时**加载或创建** session ③ 执行完成时**保存** session。

##### 6.3.4 Basic example: Multi-turn conversation（p215）

```python
# Listing 6.14 Creating an agent with session support
agent = Agent(
    model=model,
    instructions="You are a helpful assistant.",
    session_manager=InMemorySessionManager()
)
result1 = await agent.run("Hi! My name is Alice and I'm a software engineer.")
print(f"Response 1: {result1.output}")
result2 = await agent.run("What's my name and what do I do?")
print(f"Response 2: {result2.output}")
```

**WITHOUT SESSION_ID（p216）** —— 不指定 `session_id`（或每次用不同值），每次 `run()` 被当作**独立对话**：

```
Response 1: Hello Alice! Nice to meet you. It's great to hear that 
you're a software engineer. How can I help you today?
Response 2: I don't have any previous context about you. 
Could you please tell me your name and what you do?
```

> [!warning] 注意这个例子的讽刺之处（p216）
> 第 2 次调用时 agent 说 "I don't have any previous context about you" —— **正是 6.1.1 描述的"用户被迫重复上下文"问题的活体演示**。原书故意用它做反例。

**WITH THE SAME SESSION_ID（p216-217）** —— 两次 `run()` **共享同一个 Session**，对话上下文得以保留，agent 正确回忆起先前交互的信息。

**UNDERSTANDING THE INTERNAL FLOW（p217）**：

| 步骤 | 发生什么 |
|---|---|
| 1 | 第一次 `run()`：`get_or_create("alice_session")` **创建**新 session |
| 2 | 对话存入 `session.events`，`save()` 持久化 |
| 3 | 第二次 `run()`：`get_or_create("alice_session")` **返回已有** session |
| 4 | `ExecutionContext` 引用该 Session，于是 `context.events` **包含先前的对话** |
| 5 | LLM **带着完整的历史上下文**生成回复 |

```python
result1 = await agent.run(
    "Hi! My name is Alice and I'm a software engineer.",
    session_id="alice_session"
)
result2 = await agent.run(
    "What's my name and what do I do?",
    session_id="alice_session"
)
```

```
Response 1: Hello Alice! Nice to meet you. It's great to hear that 
you're a software engineer. How can I help you today?
Response 2: Your name is Alice, and you're a software engineer.
```

**不指定 / 每次不同 `session_id` 时**（p217）：① 每次 `run()` 都创建新 session ② 新 Session 的 `events` 为空 → LLM 在无历史上下文的情况下作答。

> [!tip] 什么时候用 session，什么时候不用（p217）
> - **用**：构建**对话式应用**，用户跨多条消息交互
> - **不用**：**一次性任务**（如 **GAIA** benchmark 题目）—— 每次 `run()` 完全独立反而更合适（避免题目间污染，呼应 5.4.1 的 `reset_workspace()` 精神）

##### 6.3.5 Data structures for tool confirmation（p218）

现在实现**异步 HITL 工作流** —— 证明 session 的价值远超"存聊天历史"：**它能在任意点暂停与恢复执行**，而这正是需要人工审批的工作流所必需的。

**PENDING TOOL CALL（Listing 6.15）** —— `PendingToolCall` 表示**等待执行的 tool call**，类似 Ch4 的 `ToolCall`，但多了审批所需信息：

```python
class PendingToolCall(BaseModel):
    """A tool call awaiting user confirmation."""
    tool_call: ToolCall
    confirmation_message: str
```

- `tool_call`：**原样保留**原始 `ToolCall` 对象
- `confirmation_message`：展示给用户的消息，如 *"This action will delete database.db. Do you want to continue?"*

**TOOL CONFIRMATION（Listing 6.16）** —— 用户的审批决定：

```python
class ToolConfirmation(BaseModel):
    """User's decision on a pending tool call."""
    tool_call_id: str
    approved: bool
    modified_arguments: dict | None = None
```

| 字段 | 含义 |
|---|---|
| `tool_call_id` | 对应哪个 tool call |
| `approved` | 是否批准 |
| `modified_arguments` | 可选，**用户改过的参数**。例："我批准删除文件，但把目标文件改成 `temp.txt`" |

> [!tip] `modified_arguments` 是很实用的一笔
> 它让 HITL 不只是"是/否"，而是**允许人在批准的同时修正参数** —— 这大幅提升了人工介入的实际价值。

**EXTENDING AGENTRESULT（Listing 6.17，p219）** —— Ch4 的 `AgentResult` 无法区分"执行完成"与"暂停等待审批"，需加 `status`：

```python
from typing import Literal

class AgentResult(BaseModel):
    """Result of agent execution."""
    output: str | BaseModel | None = None
    context: ExecutionContext
    status: Literal["complete", "pending", "error"] = "complete"
    pending_tool_calls: list[PendingToolCall] = Field(default_factory=list)
```

| `status` | 含义 |
|---|---|
| `"complete"` | 正常完成 |
| `"pending"` | **等待审批**（此时 `pending_tool_calls` 装着待批的 tool calls） |
| `"error"` | 出错 |

**SERIALIZING STATE WITH PYDANTIC（p219-220）**：

> [!question] 问题：session 的 `state` 是 `dict[str, Any]`，但 **Python 字典不能直接存 Pydantic 模型对象**
> 把 session 存到数据库或序列化成 JSON 时就会出问题。
> **解法**：`model_dump()` 把 Pydantic 对象转成字典，`model_validate()` 把字典还原成 Pydantic 对象。

```python
# Saving: when pending occurs in act()
pending_calls = [PendingToolCall(tool_call=tc, confirmation_message=msg)]
context.state["pending_tool_calls"] = [p.model_dump() for p in pending_calls]

# Restoring: when resuming run()
raw_pending = context.state.get("pending_tool_calls", [])
pending_calls = [PendingToolCall.model_validate(d) for d in raw_pending]
```

| 时机 | 操作 |
|---|---|
| `act()` 发现需审批的工具 | `model_dump()` 序列化 → 存入 `state` |
| 下次 `run()` 恢复执行 | `model_validate()` 反序列化 → 继续 |

> [!abstract] 这个序列化模式的普适价值（p220）
> 无需修改 session 类就能存各种执行状态。除 HITL 外，**长任务的进度、checkpoint 数据、agent 收集的中间结果**都可以同样方式存储。这正是 6.3.1 所说的"`state: dict[str, Any]` 泛型设计"的具体兑现方式。

##### 6.3.6 Extending tools for confirmation（p220）

**如何判断一个工具是否需要审批？最直观的方式是把这个信息放进工具本身。通过扩展第 4 章的 `BaseTool` 类、增加确认相关属性，agent 就能在执行工具前检查这些属性，并在必要时暂停执行。**

```python
# Listing 6.18 带确认支持的 BaseTool
class BaseTool(ABC):
    # Existing attributes: name, description, parameters, execute()...
    # Confirmation support
    requires_confirmation: bool = False
    confirmation_message_template: str = (
        "The agent wants to execute '{name}' with arguments: {arguments}. "
        "Do you approve?"
    )
    def get_confirmation_message(self, arguments: dict[str, Any]) -> str:
        """Generate a confirmation message for this tool call."""
        return self.confirmation_message_template.format(
            name=self.name,
            arguments=arguments
        )
```

| 新增 | 说明 |
|---|---|
| **`requires_confirmation: bool`** | 该工具**执行前是否需要用户批准** |
| **`confirmation_message_template: str`** | **审批请求消息的模板**，使用 **`{name}`** 与 **`{arguments}`** 占位符，动态填入真实的 tool call 信息 |
| **`get_confirmation_message()`** | **用真实参数填充模板，生成最终消息**。**当 agent 暂停工具执行时，它把这条消息放进 `PendingToolCall` 呈现给用户** |

**定义需要确认的工具**（`@tool` 装饰器也相应扩展，接受 `requires_confirmation` 与 `confirmation_message` 参数）：

```python
# Listing 6.19 带确认需求的工具
@tool(
    name="delete_file",
    description="Delete a file from the filesystem",
    requires_confirmation=True,
    confirmation_message="⚠ The agent wants to delete '{arguments[filename]}'. "
                         "This action cannot be undone. Do you approve?"
)
def delete_file(filename: str) -> str:
    """Delete the specified file."""
    import os
    os.remove(filename)
    return f"Successfully deleted {filename}"

@tool(
    name="get_weather",
    description="Get current weather for a location"
)
def get_weather(location: str) -> str:
    """Get weather information. No confirmation needed."""
    return f"Weather in {location}: Sunny, 22°C"
```

| 工具 | 配置 | 理由 |
|---|---|---|
| **`delete_file`** | **`requires_confirmation=True`** | 执行前需用户批准 |
| **`get_weather`** | 默认 `False` | **只读操作 → 无需批准，立即执行** |

> [!note] 自定义消息的技巧
> **在自定义消息中用 `{arguments[key]}` 格式，可以把具体的参数值包含进消息 → 使用户在决定是否批准之前，能准确理解将要执行什么动作。**

##### 6.3.7 Implementing pause and resume in the agent（p221）

**内部特性 vs 外部扩展（重要的设计决策）**：

> [!note] 为什么工具确认不用 callback 实现
> 我们学过用 callbacks 定制 agent 行为（`before_llm_callback` 改 prompt、`after_tool_callback` 后处理工具结果）—— **这些是用户注入的外部扩展点。**
> **但工具确认不同：这不是用户可选添加的功能，而是框架本身提供的核心特性。**"**遇到需要审批的工具就停止执行、收到批准后恢复**"这套逻辑属于 **agent 的内部行为**。
> **因此，工具确认处理被实现在 `_prepare_llm_request()` 方法内部，而不是作为 callback。** 该方法负责"构造发给 LLM 的请求"这一内部逻辑，**它把审批结果转换成 ToolResults，自然地纳入对话流**（见图 6.6）。
> **→ 两层清晰分离：`_prepare_llm_request()` 处理框架的本质逻辑，callbacks 处理用户定制。**

> [!info] 建议复习原书图表：第 222 页 - 图 6.6（agent 架构中的"内部特性 vs 外部扩展"）
> 一句话概括：图中把 callback 画在外围（用户可插拔），把工具确认等核心逻辑画在 agent 内部；核心结论是**判断标准不是"实现起来方便"，而是"这是框架必须提供的，还是用户可选添加的"**。

**两条核心设计原则**：

| 原则 | 说明 |
|---|---|
| **Pre-execution Blocking（执行前阻断）** | **需要审批的工具必须在执行前拿到用户批准。先执行、展示结果、再问"我做了这个动作，可以吗？"是毫无意义的 —— 文件删除或支付处理这类动作无法撤销。** |
| **Whitelist Approval（白名单批准）** | **用户可以只批准 pending tool calls 中的一部分。当 agent 请求三个 tool call 时，用户应能批准两个、拒绝一个。只有在批准列表中的工具才被执行，不在列表中的自动被拒绝。** |

**修改 `act()` 方法**：

```python
# Listing 6.20 带确认检查的 act() 方法
async def act(
    self,
    context: ExecutionContext,
    tool_calls: List[ToolCall]
) -> List[ToolResult]:
    tools_dict = {tool.name: tool for tool in self.tools}
    pending_calls = []
    for tool_call in tool_calls:
        tool = tools_dict.get(tool_call.name)
        # Check if confirmation is required
        if tool.requires_confirmation:
            pending = PendingToolCall(
                tool_call=tool_call,
                confirmation_message=tool.get_confirmation_message(
                    tool_call.arguments
                )
            )
            pending_calls.append(pending)
            continue  # Do not execute, do not create ToolResult
        # Execute tools that don't require confirmation
        # ... existing tool execution logic ...
    # Store pending calls in session state
    if pending_calls:
        context.state["pending_tool_calls"] = [
            p.model_dump() for p in pending_calls
        ]
    return results
```

| 要点 | 说明 |
|---|---|
| **关键变化** | **遍历 tool calls 时检查每个工具的 `requires_confirmation` 属性。需要审批的 → 创建 `PendingToolCall`、加入 `pending_calls` 列表、**`continue` 到下一个工具（既不执行、也不创建 ToolResult）** |
| **只有不需要审批的工具** | **立即执行并返回结果** |
| **状态存放** | **pending 信息存在 `context.state` 里** |
| **返回类型不变** | **仍是 `List[ToolResult]` → 保持与既有接口的兼容性**，调用方通过检查 `context.state` 判断 pending 状态 |

> [!warning] 依赖型 tool call 怎么办？（原文明确回答）
> **LLM 通常只把互相独立的操作批量发出，而把有依赖关系的串到不同的轮次中 → 所以 `act()` 循环很少遇到"某个工具本应消费一个仍在 pending 的工具的输出"这种情况。**
> **如果某个批次确实混了 pending 与已执行两类工具 → 已执行的结果与 pending 状态都会流回 LLM，而 pending 工具的结果会在批准到达后加入对话。**

**修改 `run()` 方法**（必须处理两种场景）：

```python
# Listing 6.21 带暂停与恢复的 run() 方法
async def run(
    self,
    user_input: str | None = None,
    session_id: str | None = None,
    tool_confirmations: List[ToolConfirmation] | None = None,
    context: ExecutionContext | None = None,
) -> AgentResult:
    # Register confirmations for processing in _prepare_llm_request
    if tool_confirmations:
        context.state["tool_confirmations"] = [
            c.model_dump() for c in tool_confirmations
        ]
    # Main agent loop
    while not context.final_result and context.current_step < self.max_steps:
        await self.step(context)
        # Check for pending confirmations after each step
        if context.state.get("pending_tool_calls"):
            pending_calls = [
                PendingToolCall.model_validate(p)
                for p in context.state["pending_tool_calls"]
            ]
            return AgentResult(
                status="pending_confirmation",
                context=context,
                pending_tool_calls=pending_calls,
            )
```

| 变化 | 说明 |
|---|---|
| **`tool_confirmations` 参数** | **接受用户的审批决定列表。从先前的 pending 状态恢复时，这个列表被注册进 `context.state`。真正的处理在下一步 `step()` 调用时的 `_prepare_llm_request()` 中完成** |
| **Pending check** | **在 agent 循环中执行完 `step()` 之后，检查 `context.state` 里是否有 pending tool calls。若有 → 立即以 pending 状态返回，暂停执行** |
| **`user_input` 变为可选** | **恢复被暂停的执行时，只需要 `tool_confirmations`，`user_input` 现在是可选的** |

**修改 `_prepare_llm_request()`**：

```python
# Listing 6.22 为处理确认而修改的 _prepare_llm_request()
async def _prepare_llm_request(
    self,
    context: ExecutionContext
) -> LlmRequest:
    """Package context into an LlmRequest, processing confirmations first."""
    # Process pending confirmations if both are present
    if ("pending_tool_calls" in context.state and
        "tool_confirmations" in context.state):
        confirmation_results = await self._process_confirmations(context)
        # Add results as an event so they appear in contents
        if confirmation_results:
            confirmation_event = Event(
                execution_id=context.execution_id,
                author=self.name,
                content=confirmation_results,
            )
            context.add_event(confirmation_event)
        # Clear processed state
        del context.state["pending_tool_calls"]
        del context.state["tool_confirmations"]
    # Flatten events into content items
    flat_contents = []
    for event in context.events:
        flat_contents.extend(event.content)
    # ... existing LlmRequest construction logic ...
```

| 要点 | 说明 |
|---|---|
| **触发条件** | **`context.state` 中同时存在 `pending_tool_calls` 与 `tool_confirmations`** |
| **处理** | **`_process_confirmations()` 执行被批准的工具、把结果记为 events；对被拒绝的工具记录拒绝消息** |
| **结果入流** | **把结果作为一个 Event 加入 → 它们会出现在 contents 里（自然地纳入对话流）** |
| **清理** | **删除已处理的 state 键** |
| **变为 async** | **因为执行被批准的工具时需要 `await`** |

> [!note] 处理顺序很重要（原文强调，且是"为什么不放 callback"的第二个理由）
> **先处理审批决定以生成 ToolResults 并把它们记为 events；然后再构造包含这些 events 的 contents。** 这确保 **LLM 能在下一步看到批准/拒绝的结果**。
> **这个顺序之所以有保证，是因为 `_prepare_llm_request()` 是内部方法。如果把这段逻辑实现在 `before_llm_callback` 里，就会出现时序问题：callback 收到的是一个已经构造好的 `LlmRequest`，新加入的 events 不会被包含进 contents。**
> **→ 这是框架内部特性应在内部方法中处理、而不是放在 callback 中的又一个理由。**

**实现确认处理逻辑**：

```python
# Listing 6.23 _process_confirmations() 实现
async def _process_confirmations(
    self,
    context: ExecutionContext
) -> List[ToolResult]:
    tools_dict = {tool.name: tool for tool in self.tools}
    results = []
    # Restore pending tool calls from state
    pending_map = {
        p["tool_call"]["tool_call_id"]: PendingToolCall.model_validate(p)
        for p in context.state["pending_tool_calls"]
    }
    # Build confirmation lookup by tool_call_id
    confirmation_map = {
        c["tool_call_id"]: ToolConfirmation.model_validate(c)
        for c in context.state["tool_confirmations"]
    }
    # Process ALL pending tool calls
    for tool_call_id, pending in pending_map.items():
        tool = tools_dict.get(pending.tool_call.name)
        confirmation = confirmation_map.get(tool_call_id)
        if confirmation and confirmation.approved:
            # Merge original arguments with modifications
            arguments = {
                **pending.tool_call.arguments,
                **(confirmation.modified_arguments or {})
            }
            # Execute the approved tool
            try:
                output = await tool(context, **arguments)
                results.append(ToolResult(
                    tool_call_id=tool_call_id,
                    name=pending.tool_call.name,
                    status="success",
                    content=[output],
                ))
            except Exception as e:
                results.append(ToolResult(
                    tool_call_id=tool_call_id,
                    name=pending.tool_call.name,
                    status="error",
                    content=[str(e)],
                ))
        else:
            # Rejected: either explicitly or not in confirmation list
            if confirmation:
                reason = confirmation.reason or "Tool execution was rejected by user."
            else:
                reason = "Tool execution was not approved."
            results.append(ToolResult(
                tool_call_id=tool_call_id,
                name=pending.tool_call.name,
                status="error",
                content=[reason],
            ))
    return results
```

**三个关键点（原文归纳）**：

| 要点 | 说明 |
|---|---|
| **Whitelist approval** | **遍历所有 pending tool calls，只执行那些"在批准列表中且 `approved=True`"的。不在批准列表中、或 `approved=False` 的，都被当作拒绝处理** |
| **Argument merging** | **提供了 `modified_arguments` 时，用 `{**original, **modified}` 与原始参数合并。修改后的参数覆盖原始值 → 允许用户有选择地修改特定参数（比如只改文件路径）** |
| **Clear feedback** | **被拒绝的工具也被记录为 ToolResults。因为 LLM 期待每个 tool call 都有结果，所以工具被拒绝时必须明确告知它，它才能做出恰当的回应。例如文件删除被拒时，LLM 可以建议替代方案或向用户请求澄清** |

> [!warning] MEAP 版字段不一致（如实标注）
> 此处 `_process_confirmations` 使用了 **`confirmation.reason`**，但 Listing 6.16 定义的 `ToolConfirmation` 只有 **`tool_call_id`、`approved`、`modified_arguments`** 三个字段，**没有 `reason`**。**原文此处存在字段不一致**，`reason` 字段需自行补充到 schema 中，或改用固定文案。

> [!info] 建议复习原书图表：第 231 页 - 图 6.7（暂停与恢复机制的总体流程）
> 一句话概括：完整的往返流程是 **run → act 遇到需审批工具 → 存 pending 到 session.state → 返回 pending → 用户批准 → 再次 run 带 tool_confirmations → `_prepare_llm_request` 处理确认 → 继续执行**；核心结论是**"暂停"不是线程挂起，而是"把状态写进 session 后正常返回"，因此审批可以隔几分钟甚至几天**。

##### 6.3.8 Complete example: Human-in-the-loop workflow（p231）

```python
# Listing 6.24 为 human-in-the-loop 设置工具与 agent
from agent import Agent, InMemorySessionManager, ToolConfirmation
from tools import tool

@tool(
    name="delete_file",
    description="Delete a file from the filesystem",
    requires_confirmation=True,
    confirmation_message="⚠ Delete '{arguments[filename]}'? This cannot be undone."
)
def delete_file(filename: str) -> str:
    import os
    os.remove(filename)
    return f"Deleted {filename}"

@tool(name="list_files", description="List files in a directory")
def list_files(directory: str = ".") -> str:
    import os
    return "\n".join(os.listdir(directory))

agent = Agent(
    model=model,
    tools=[delete_file, list_files],
    instructions="You are a helpful file management assistant.",
    session_manager=InMemorySessionManager()
)
```

**STEP 1：初始请求**（用户要求删除临时文件；agent 尝试调用 `delete_file` 时因需要确认而暂停）

```python
# Listing 6.25 触发 pending confirmation 的初始请求
result = await agent.run(
    "Please delete the file named temp.txt",
    session_id="file_session"
)
print(f"Status: {result.status}")
# Status: pending_confirmation
print(f"Pending tools: {len(result.pending_tool_calls)}")
# Pending tools: 1
for pending in result.pending_tool_calls:
    print(f"Tool: {pending.tool_call.name}")
    print(f"Arguments: {pending.tool_call.arguments}")
    print(f"Message: {pending.confirmation_message}")
# Tool: delete_file
# Arguments: {'filename': 'temp.txt'}
# Message: ⚠ Delete 'temp.txt'? This cannot be undone.
```

**STEP 2：用户批准**（真实应用中用户可能在网页上点按钮或响应移动通知；这里通过创建 `ToolConfirmation` 对象并恢复执行来模拟批准）

```python
# Listing 6.26 带用户批准恢复执行
# User approves the deletion
confirmation = ToolConfirmation(
    tool_call_id=result.pending_tool_calls[0].tool_call.tool_call_id,
    approved=True
)
result = await agent.run(
    session_id="file_session",
    tool_confirmations=[confirmation]
)
print(f"Status: {result.status}")
# Status: complete
print(f"Output: {result.output}")
# Output: I've deleted the file temp.txt as requested.
```

> [!note] 关键观察
> **第二次 `run()` 调用没有传 `user_input`，只传了 `session_id` 与 `tool_confirmations` —— 这正是"恢复被暂停的执行"的用法。**

#### 6.4 Long-term memory: Accumulating knowledge across sessions（p234）

**Session 与 SessionManager 让我们能在同一个 `session_id` 内延续对话。然而，一旦 session 完全结束，它的信息就丢失了。本节实现长期记忆，以在会话边界之外积累并利用知识。**

> [!note] 与上下文工程的对应
> **长期记忆是结合 Write（存储）与 Retrieval（检索）策略的典型例子：session 结束后把重要信息保存到外部存储（Write），在新 session 中检索这些信息并加入上下文（Retrieval）。**

##### 6.4.1 The structure of long-term memory（p234）

| 组件 | 解决的问题 |
|---|---|
| **SessionManager** | **维持 session 内的对话连续性。用同一个 `session_id` 多次调用 `run()` 时，先前的对话内容被保留。但用不同的 `session_id` 开启新对话，就无法访问前一个 session 的内容** |
| **MemoryManager** | **即使在 session 结束后也存储重要信息，允许在未来的 session 中检索与使用**。例如"**用户提到他们是做市场营销的**"或"**以前解决这个问题时用了什么方法**" |

> [!info] 建议复习原书图表：第 235 页 - 图 6.8（MemoryManager 的角色）
> 一句话概括：**SessionManager 处理 session 内的"横向连续性"（对话流），MemoryManager 处理跨 session 的"纵向连续性"（知识积累）**；核心结论是**两者是正交的两个维度——有 session 不等于有跨会话记忆**。

**两大支柱：存储与检索（THE TWO PILLARS）**

- **最简单的方式**：把文本直接转成向量 embedding 存储，检索时找出与 query 文本相似的向量返回。**但存储整个对话会引入噪声，重要信息可能被埋掉。**
- **近期的记忆库（如 `mem0`、`graphiti`）用 LLM 抽取"只有值得保存的信息"来改进这一点。存储新信息时，它们执行四种操作之一来处理与已有记忆的冲突**：

| 操作 | 含义 |
|---|---|
| **ADD** | 存储尚不存在的新信息 |
| **UPDATE** | 修改已有记忆 |
| **DELETE** | 删除矛盾的记忆 |
| **SKIP** | 忽略已存储的信息 |

> [!note] 本书只实现 ADD 与 SKIP（以及为什么）
> **用户画像信息（姓名、职业、偏好等）会随时间变化，需要 UPDATE 与 DELETE；但"解题记录"不同 —— 即便对同一个问题，不同的方法或结果也值得作为独立记录存储（ADD），而完全相同的尝试可以忽略（SKIP）。**
> **没有必要修改或删除过去的失败记录；保留它们有助于避免重复同样的错误。这种"记忆的不可变性"简化了我们的实现。**

##### 6.4.2 Information extraction: Structured output（p236）

- **如果要抽取的是简单事实，文本格式就够了** —— "用户是做市场的"、"偏好 Python" 这类单句信息可以原样存储与检索。
- **但有时要存的信息更复杂**：考虑 GAIA 的解题记录 —— 不只是"解决了这个问题"，而是要存**问题是什么、用了什么方法、结果如何**。**这些信息必须结构化，以便 agent 在遇到类似问题时能参考过去成功的方法或避开失败的方法。**

**扩展 LlmClient**：

> 第 4 章的 `generate()` 方法以 `LlmRequest` 为输入，专为 agent 执行而设计。**基础文本生成需要更简单的接口。**
> **`ask()` 方法接受一个 prompt 并返回文本或 JSON。提供了 `response_format` 参数时，按请求的格式返回输出。**

```python
# Simple text generation
answer = await llm_client.ask("What is 2 + 2?")
# JSON structured output
data = await llm_client.ask(prompt, response_format=GaiaOutput)
```

```python
# Listing 6.27 TaskMemory schema 定义
class TaskMemory(BaseModel):
    """Structured memory for GAIA problem-solving records"""
    task_summary: str = Field(description="What the problem asked")
    approach: str = Field(description="Methods and tools used to solve it")
    final_answer: str = Field(description="The agent's submitted answer")
    is_correct: bool = Field(description="Whether the answer was correct")
    error_analysis: str | None = Field(
        default=None,
        description="Why the attempt failed, if it did"
    )
    def to_embedding_text(self) -> str:
        """Generate text for vector search"""
        return f"Task: {self.task_summary}"
```

| 字段 | 含义 |
|---|---|
| **`task_summary`** | 问题问了什么 |
| **`approach`** | 用了什么方法与工具 |
| **`final_answer`** | agent 提交的答案 |
| **`is_correct`** | 答案是否正确 |
| **`error_analysis`** | 失败时，为什么失败 |

> [!note] `to_embedding_text()` 的设计（重要）
> **它生成的用于向量检索的文本只含 `task_summary`（问题摘要），以便在检索时能找到相似的问题。**
> **`approach` 与 answer 作为 metadata 存储，在检索之后才使用。**
> **→ 检索靠"问题相似"，使用靠"方法与结果"。**

```python
TASK_MEMORY_EXTRACTION_PROMPT = """You are analyzing an agent's problem-solving
record to extract a learning record.
Analyze the following execution history:
<execution_history>
{execution_history}
</execution_history>
"""
```

> **执行历史中包含 agent 的推理过程、工具调用、中间结果，以及用户添加的反馈（表明答案是否正确）。LLM 把这一切综合成一条结构化记忆。**

**重复检查 prompt**：

```python
# Listing 6.28 DuplicateCheckResult schema 与 prompt
class DuplicateCheckResult(BaseModel):
    """Result of duplicate check"""
    decision: str = Field(description="ADD (new information) or SKIP (duplicate)")
    reason: str = Field(description="Explanation for the decision")

DUPLICATE_CHECK_PROMPT = """Compare the new memory against existing memories to
determine if it's a duplicate.
Existing memories:
{existing_memories}
New memory:
{new_memory}
Respond with one of:
- ADD: This is new information that should be stored
- SKIP: Similar information already exists, no need to store
Judgment criteria:
- Same problem with different approach or different result counts as new information
- Same problem with same approach and same result is a duplicate
"""
```

> [!note] 判据（记住这两条）
> **同一问题 + 不同方法或不同结果 = 新信息（ADD）**
> **同一问题 + 相同方法且相同结果 = 重复（SKIP）**

##### 6.4.3 Building a vector store with ChromaDB（p238）

**第 5 章我们通过动手实现学了向量检索的原理（算余弦相似度、返回 top 结果）。现在用向量数据库实现存储与检索。练习用 ChromaDB —— 轻量且配置简单。**

```bash
uv add chromadb
```

- **ChromaDB 是本地运行的轻量向量数据库。装好 Python 包即可立即使用，无需单独搭建 server，非常适合原型与学习。**
- **核心概念是 Collection。一个 Collection 把相关文档归组，类似关系数据库中的表。每个 Collection 一起存储文档文本、embedding 向量与元数据。**

```python
# Listing 6.29 ChromaDB 基本用法
import chromadb
from chromadb.utils.embedding_functions import OpenAIEmbeddingFunction
# Create client (in-memory)
client = chromadb.Client()
# Set up embedding function
embedding_fn = OpenAIEmbeddingFunction(
    model_name="text-embedding-3-small"
)
# Create collection
collection = client.get_or_create_collection(
    name="my_memories",
    embedding_function=embedding_fn
)
# Store documents - just pass text, embeddings are generated automatically
collection.add(
    ids=["mem_001", "mem_002"],
    documents=["The cat is sleeping on the sofa", "The dog is playing in the park"],
    metadatas=[{"category": "cat"}, {"category": "dog"}]
)
# Search - just pass query text, embeddings are generated automatically
results = collection.query(
    query_texts=["Where is the cat resting"],
    n_results=1
)
print(results["documents"])  # [['The cat is sleeping on the sofa']]
print(results["metadatas"])  # [[{'category': 'cat'}]]
```

| 要点 | 说明 |
|---|---|
| **client** | **`chromadb.Client()` 创建内存态 client** |
| **collection** | **`get_or_create_collection()`** |
| **`embedding_function`** | **指定了之后，`add()` 时文档文本被自动 embedding，`query()` 时 `query_texts` 也被自动 embedding 以执行相似度检索。embedding 生成与余弦相似度计算全部在内部处理** |
| **`metadatas`** | **为每个文档存储附加信息**，可用于在检索结果中查看文档类别、创建时间、来源等补充信息 |

> [!note] 我们实现的记忆库把什么放进 metadata
> **把 `approach` 与 `is_correct` 这类信息作为 metadata 存储。**

##### 6.4.4 Implementing TaskMemoryManager（p241）

**表 6.3 TaskMemoryManager 方法（原文表格）**：

| Method | Purpose | Listing |
|---|---|---|
| **`__init__`** | 接上 LLM client 与 ChromaDB collection | 6.30 |
| **`_format_execution_history`** | 把 event 列表扁平化成 LLM 可读的文本块 | 6.31 |
| **`_extract_memory`** | 让 LLM 从该文本产出结构化的 `TaskMemory` | 6.31 |
| **`_is_duplicate`** | 让 LLM 判断新记忆是否与检索到的邻居重复 | 6.32 |
| **`save`** | 编排：format → extract → duplicate-check → store | 6.33 |
| **`search`** | 给 query 做 embedding 并返回 top-k `TaskMemory` 邻居 | 6.34 |

```python
# Listing 6.30 TaskMemoryManager 初始化
import uuid
import chromadb
from chromadb.utils.embedding_functions import OpenAIEmbeddingFunction

class TaskMemoryManager:
    """Memory manager for GAIA problem-solving learning"""
    def __init__(
        self,
        llm_client: LlmClient,
        collection_name: str = "task_memories",
    ):
        self.llm_client = llm_client
        # ChromaDB setup
        self.client = chromadb.Client()
        embedding_fn = OpenAIEmbeddingFunction(
            model_name="text-embedding-3-small"
        )
        self.collection = self.client.get_or_create_collection(
            name=collection_name,
            embedding_function=embedding_fn
        )
```

```python
# Listing 6.31 记忆抽取方法
class TaskMemoryManager:
    # ... previous code ...
    async def _extract_memory(self, execution_history: str) -> TaskMemory | None:
        """Extract structured memory from execution history"""
        prompt = TASK_MEMORY_EXTRACTION_PROMPT.format(
            execution_history=execution_history
        )
        try:
            return await self.llm_client.ask(
                prompt=prompt,
                response_format=TaskMemory
            )
        except Exception as e:
            print(f"Memory extraction failed: {e}")
            return None

    def _format_execution_history(self, events: list[Event]) -> str:
        """Convert event list to text"""
        lines = []
        for event in events:
            for item in event.content:
                if isinstance(item, Message):
                    lines.append(f"[{item.role}]: {item.content}")
                elif isinstance(item, ToolCall):
                    lines.append(f"[Tool Call]: {item.name}({item.arguments})")
                elif isinstance(item, ToolResult):
                    content_preview = str(item.content[0])[:500] if item.content else ""
                    lines.append(f"[Tool Result]: {item.name} -> {content_preview}")
        return "\n".join(lines)
```

> [!note] 为什么不需要手写 JSON 解析
> **在 `_extract_memory()` 中我们传 `response_format=TaskMemory`，于是 LLM 生成匹配该 schema 的 JSON。由于 `LlmClient` 会解析它并返回一个 `TaskMemory` 实例，不需要单独的 JSON 解析逻辑。**

```python
# Listing 6.32 重复检查方法
class TaskMemoryManager:
    # ... previous code ...
    async def _is_duplicate(
        self,
        new_memory: TaskMemory,
        existing_results: dict
    ) -> bool:
        """Determine if a new memory duplicates an existing one"""
        if not existing_results["metadatas"] or not existing_results["metadatas"][0]:
            return False
        # Convert existing memories to text
        existing_texts = []
        for meta in existing_results["metadatas"][0]:
            existing_texts.append(
                f"task_summary: {meta.get('task_summary')}, "
                f"- approach: {meta.get('approach')}, "
                f"is_correct: {meta.get('is_correct')}"
            )
        prompt = DUPLICATE_CHECK_PROMPT.format(
            existing_memories="\n".join(existing_texts),
            new_memory=f"task_summary: {new_memory.task_summary}, "
                       f"approach: {new_memory.approach}, "
                       f"is_correct: {new_memory.is_correct}"
        )
        try:
            result = await self.llm_client.ask(
                prompt=prompt,
                response_format=DuplicateCheckResult
            )
            return result.decision == "SKIP"
        except Exception:
            return False  # Proceed with storage if parsing fails
```

| 要点 | 说明 |
|---|---|
| **无已有检索结果** | **直接返回 `False`（不是重复）** |
| **文本化已有记忆** | 从 metadata 中取 `task_summary`、`approach`、`is_correct` 拼成文本 |
| **返回语义** | **`decision == "SKIP"` → 是重复 → 返回 `True` 以阻止存储** |
| **解析失败兜底** | **`return False` → 继续存储**（宁可多存，不要丢信息） |

```python
# Listing 6.33 TaskMemoryManager save() 方法
class TaskMemoryManager:
    # ... previous code ...
    async def save(self, context: ExecutionContext) -> str | None:
        """
        Extract and save memory from execution context.
        Returns:
            memory_id if saved, None if ignored as duplicate
        """
        # 1. Convert execution history to text
        execution_history = self._format_execution_history(context.events)
        # 2. Extract structured memory using LLM
        memory = await self._extract_memory(execution_history)
        if memory is None:
            return None
        # 3. Duplicate check - search with the same text used for storage
        existing = self.collection.query(
            query_texts=[memory.to_embedding_text()],
            n_results=3
        )
        if await self._is_duplicate(memory, existing):
            return None
        # 4. Store in ChromaDB
        memory_id = str(uuid.uuid4())
        self.collection.add(
            ids=[memory_id],
            documents=[memory.to_embedding_text()],
            metadatas=[memory.model_dump()]
        )
        return memory_id
```

| 步骤 | 说明 |
|---|---|
| **1** | 把执行历史转成文本 |
| **2** | 用 LLM 抽取结构化记忆（失败返回 `None`） |
| **3** | **用"与存储时相同的文本"检索相似已有记忆做重复检查**（`n_results=3`） |
| **4** | **文档用 `to_embedding_text()` 生成可检索文本；metadata 用 `model_dump()` 把 TaskMemory 全部字段转成字典存储** |

```python
# Listing 6.34 TaskMemoryManager search() 方法
class TaskMemoryManager:
    # ... previous code ...
    async def search(self, query: str, top_k: int = 5) -> list[TaskMemory]:
        """Search for memories related to the query."""
        results = self.collection.query(
            query_texts=[query],
            n_results=top_k
        )
        if not results["metadatas"] or not results["metadatas"][0]:
            return []
        return [TaskMemory(**meta) for meta in results["metadatas"][0]]
```

> [!note] 检索侧的价值
> **调用 `collection.query()` 时，ChromaDB 处理 embedding 生成、相似度计算与排序。通过把结果 metadata 转回 `TaskMemory`，我们可以以类型安全的方式访问 `task_summary`、`approach`、`final_answer`、`is_correct`、`error_analysis` 字段。**

**把 MemoryManager 集成进 Agent**：

```python
# Listing 6.35 给 Agent 添加 memory_manager
class Agent:
    def __init__(
        self,
        ...
        memory_manager: TaskMemoryManager | None = None,  # Added
    ):
        ...
        self.memory_manager = memory_manager  # Added
```

> **`memory_manager` 是可选的：对不需要长期记忆的简单任务可以留 `None`。在 `run()` 方法中，我们把 `memory_manager` 传给 ExecutionContext，这样工具就能通过 `context.memory_manager` 访问它。**

##### 6.4.5 Retrieving memories（p247）

> [!question] 两种检索方式怎么选？
> **最直观的用法是把检索实现成一个 agent 可以在需要时调用的工具。但如果某些记忆应该在 LLM 看到请求之前就被检索呢？** 例如**每次对话开始时检索用户画像**，或**检查以前是否解决过类似问题**。
> **你可以为它实现一个单独的 callback，但那样"与记忆相关的逻辑"就被割裂在 Tool 与 callback 两处了。更干净的做法是：让 Tool 自己把上下文注入 LLM 请求。**

**① 基于工具的检索（TOOL-BASED RETRIEVAL）**：

```python
# Listing 6.36 用于显式检索的 MemoryTool
class MemoryTool(BaseTool):
    """Tool for retrieving past problem-solving records"""
    def __init__(self):
        super().__init__(
            name="recall_memory",
            description=(
                "Search for past problem-solving records. "
                "Use this to check if similar problems were solved before."
            ),
        )
    async def execute(self, context: ExecutionContext, query: str) -> str:
        """Search memories and return formatted results"""
        memories = await context.memory_manager.search(query, top_k=3)
        if not memories:
            return ""
        return self._format_memories(memories)
    def _format_memories(self, memories: list[TaskMemory]) -> str:
        """Format memories for display"""
        results = []
        for i, mem in enumerate(memories, 1):
            status = "Correct" if mem.is_correct else "Incorrect"
            text = f"""[Record {i}]
- Problem: {mem.task_summary}
- Approach: {mem.approach}
- Answer: {mem.final_answer}
- Result: {status}"""
            if not mem.is_correct and mem.error_analysis:
                text += f"\n- Error analysis: {mem.error_analysis}"
            results.append(text)
        return "\n\n".join(results)
```

**② 用 `process_llm_request` 做自动注入**：

> [!note] 关键洞察
> **与其创建一个单独的 callback，不如重写 `BaseTool` 的 `process_llm_request()` 方法。该方法在每次 LLM 请求之前运行，可以直接修改请求。**
> **关键洞察是你可以在 `process_llm_request()` 内部复用 `execute()` 的逻辑 —— 而不是重复搜索与格式化代码，`process_llm_request()` 只需调用 `execute()` 并把结果追加到 LLM 请求上。**

> [!warning] 工具能否被 LLM 调用，取决于 `tool_definition`
> - **`tool_definition` 是 dict → LLM 可以显式调用它。**
> - **`tool_definition` 是 `None` → 工具不会出现在 LLM 的工具列表里，但 `process_llm_request()` 仍在每次 LLM 调用前运行。**
> **为简单起见，这里我们用自动注入：`tool_definition=None`。**

```python
# Listing 6.37 带自动注入的 MemoryTool
class MemoryTool(BaseTool):
    # ... execute, _format_memories same as above ...
    def __init__(self):
        super().__init__(
            name="recall_memory",
            description="...",
            tool_definition=None,  # Automatic injection only
        )
    async def process_llm_request(
        self,
        context: ExecutionContext,
        request: LlmRequest,
    ) -> None:
        """Inject relevant memories before LLM call"""
        user_msgs = [c for c in request.contents if isinstance(c, Message) and c.role == "user"]
        if not user_msgs:
            return
        result = await self.execute(context, user_msgs[-1].content)
        if not result:
            return
        request.append_instructions(
            f"""The following are records from similar problems solved in the past:
<PAST_EXPERIENCES>
{result}
</PAST_EXPERIENCES>
Reference successful approaches and avoid approaches that led to failures."""
        )
```

> **与前一版的唯一变化是在 `__init__` 里加了 `tool_definition=None`。这让工具对 LLM 不可见，但它的 `process_llm_request()` 仍在每次 LLM 调用前运行，自动注入相关记忆。**
> **如果你希望 LLM 显式调用这个工具，只需删掉 `tool_definition=None` 这一行。**

**集成到 Agent —— 修改 `_prepare_llm_request()`**：

```python
# Listing 6.38 为工具注入而修改的 _prepare_llm_request()
class Agent:
    # ... existing code ...
    async def _prepare_llm_request(
        self, context: ExecutionContext
    ) -> LlmRequest:
        flat_contents = []
        for event in context.events:
            flat_contents.extend(event.content)
        # Filter tools that should be exposed to the LLM
        llm_tools = [t for t in self.tools if t.tool_definition is not None]
        request = LlmRequest(
            instructions=[self.instructions] if self.instructions else [],
            contents=flat_contents,
            tools=llm_tools,
            tool_choice="auto" if llm_tools else None,
        )
        # Let tools modify the request
        for tool in self.tools:
            await tool.process_llm_request(context, request)
        return request
```

| 两处改动 | 说明 |
|---|---|
| **① 过滤** | **把 `tool_definition is None` 的工具过滤掉**（因为有些工具只提供自动注入、不可被 LLM 调用）。**原来是 `[t.tool_definition for t in request.tools]` 这样的简单推导式** |
| **② 调用注入** | **对每个工具调用 `process_llm_request()`。注意方法变成 async，因为 `process_llm_request()` 是异步的** |

> [!note] 过滤逻辑的意义
> **它允许一个工具参与 `process_llm_request()` 而不出现在 LLM 的工具列表里。MemoryTool 正是用这个模式：它设 `tool_definition=None` 使 LLM 无法调用它，但它的 `process_llm_request()` 仍会运行以自动注入记忆。**

#### 6.5 Summary（p252）

> [!note] 本章总结（原文要点重排）
> 1. **记忆把 agent 从一个无状态工具变成一个能跨交互学习与适应的智能助手。**
> 2. **三种使用模式应对不同挑战**：**Pattern 1（One-off Execution）在单次 run 内管理上下文；Pattern 2（Continuous Execution）跨多次 run 维持对话；Pattern 3（Long-term Memory）跨 session 保存知识。**
> 3. **上下文管理策略采用分层方法：先测量 token → 对工具结果应用 Compaction → 把 Summarization 作为最后手段。关键原则是"存储与呈现分离"——ExecutionContext 保持不可变，而 `LlmRequest` 为每次调用做优化。**
> 4. **Session 与 SessionManager 通过跨 `run()` 调用持久化 events 与 state，实现多轮对话。同一架构还支持异步 Human-in-the-Loop 工作流：执行为等待用户批准而暂停，并在确认到达时恢复。**
> 5. **长期记忆结合 Write 与 Retrieval 策略：从执行历史中抽取结构化信息 → 检查重复 → 存入向量数据库 → 在与新任务相关时检索出来。**
> 6. **记忆检索可以实现成 agent 按需调用的显式工具，也可以通过 `process_llm_request()` 做自动注入 —— 在每次 LLM 调用前加入相关上下文。**

> [!question] 第 6 章自测
> 1. Session / 短期记忆 / 长期记忆三者的定义与生命周期关系？
> 2. 三个挑战（上下文爆炸 / 缺乏对话连续性 / 缺乏持久化知识）分别对应哪个 Pattern 与哪些上下文策略？
> 3. "存储与呈现分离"是什么意思？为什么 ExecutionContext 必须不可变？
> 4. 滑动窗口三步做法是什么？它为什么不是好指标？
> 5. 为什么"即使在限制之内"也要做上下文优化？三个理由 + 两个实证引用？
> 6. Compaction 两种类型各针对什么？它与 prompt caching 的冲突怎么解决？
> 7. Compaction 与 Summarization 在"确定性/语义性"与"可逆性"上的差别？
> 8. 分层策略的三级顺序与理由？
> 9. `Session` 的五个字段？`state` 为什么设计成 `dict[str, Any]`？
> 10. `ExecutionContext` 如何用 property 保持向后兼容？
> 11. 两条 HITL 设计原则（Pre-execution Blocking / Whitelist Approval）分别是什么？
> 12. 为什么工具确认放在 `_prepare_llm_request()` 而不是 `before_llm_callback`？（两个理由）
> 13. 为什么只用 Pydantic 的 `model_dump()` / `model_validate()` 存状态？
> 14. 记忆的四种操作（ADD/UPDATE/DELETE/SKIP）？本书为什么只实现 ADD 与 SKIP？
> 15. `to_embedding_text()` 为什么只放 `task_summary`？
> 16. `tool_definition=None` 有什么效果？

---

### 第 7 章 Planning and reflection for complex tasks（p253）

> [!abstract] 本章主线
> 我们已造出一个"观察现状 → 决定调哪个工具 → 重复"的 agent。**这种反应式（reactive）方法对简单任务有效，但在需要多步的复杂问题上吃力。**
> **即使有第 6 章的记忆系统，agent 仍可能失去方向、没能利用已经收集到的东西、或卡在重复失败的尝试里。记忆帮 agent 记住"发生了什么"；规划与反思则通过给 agent "思考的时间"来解决这些局限。**
> - **Planning（规划）**：**在执行前把复杂问题分解成可管理的任务。**
> - **Reflection（反思）**：**暂停下来检查进展，并在事情出错时调整方向。**

本章覆盖（原文 "This chapter covers"）：

- The limitations of reactive agents on complex tasks
- **Planning tools** that decompose problems into task lists
- **Reflection tools** that enable progress checking and failure recovery
- The complementary cycle of planning and reflection

> [!info] 建议复习原书图表：第 254 页 - 图 7.1（规划与反思在 AI agent 中的角色）
> 一句话概括：图中把 planning 放在"行动之前"、reflection 放在"行动之后"，两者构成一个互补循环；核心结论是**二者都是"生成文本信号来控制工作流"，而不是"执行任务本身"**。

#### 7.1 Giving agents time to think（p254）

##### 7.1.1 The limitations of ReAct（p254）

**ReAct 的优势**：**适应性强。如果搜索结果与预期不同，它换搜索词；如果工具失败，它找替代方案。因为它每一步都选择"当下看起来最合适的动作"。**

> [!warning] 核心比喻（原文）
> **这种方法类似"没有 GPS 的驾驶"：在每个路口，你都"朝着从当前位置看上去最好的方向"走。目的地近时没问题，但当需要找一条复杂路线时，你很容易迷路。**

**复杂问题中 ReAct agent 的典型失败模式（原文列举，必背）**：

| 失败模式 | 表现 |
|---|---|
| **失去方向** | **试图一次做太多事** |
| **未能利用结果** | **执行多次 web 搜索以快速获取任务所需信息，然后未能妥善利用这些结果** |
| **中途遗忘** | **忘记自己中间做过什么，没能使用先前找到的信息 → 导致重复搜索** |
| **草率宣告** | **仓促地说"我找到答案了"，却试图只用部分信息作答** |
| **无法从失败中恢复** | **工具调用失败或方向走偏时，不是分析原因并寻找替代方案，而是重复同样的尝试直到 `max_steps`** |

> [!note] 这些问题的共同点（原文一针见血）
> **agent 只思考"此刻该做什么"，而不考虑"整体上该怎么推进"或"到目前为止进展是否顺利"。**

##### 7.1.2 How human experts work（p255）

**熟练研究员面对复杂问题（Kipchoge 题）的做法**（原文四步）：

1. **分解问题**："Kipchoge 的马拉松纪录是什么？我可以从中算出配速。到月球的距离是多少？我应该用最接近时的距离。"
2. **一次调查一件事，边走边整理**："找到马拉松纪录了，换算成公里/小时约为 21km/h。"
3. **出现意外结果时调整做法**："月球距离在不同来源间有差异。我该用平均距离还是近地点？问题问的是 'closest approach'，所以我用近地点。"
4. **最终答案前检查有没有遗漏**："马拉松纪录、配速计算、月球距离、时间计算……都完成了。"

**软件开发中的同一模式**：

- **有经验的开发者不会立刻开始写代码。他们先写 PRD（Product Requirements Document）或 spec 文档，然后在实现与测试时参照该文档。实现中出问题时，他们回到 spec 并调整做法。**
- **Claude Code、Cursor 这类编码 agent 也遵循这个方法**：**实现复杂功能时，先创建一个实现计划，然后在每个阶段对照计划检查进展。这正是 planning（写 spec）与 reflection（对照 spec 检查）。**

> [!note] Anthropic 的 agent 开发指南强调这一点（原文引用）
> **"Inspiration for these practices came from knowing what effective software engineers do every day."**
> **—— Anthropic, "Building effective agents."**
> **要传达的信息是：从人类专家的工作方式中获得启发来设计 agent。**

##### 7.1.3 Why time to think matters（p255）

**LLM 研究中反复确认的一个模式：给出思考时间比要求立即作答能提升表现。**

| 证据 | 说明 |
|---|---|
| **Chain-of-Thought prompting** | **仅仅加上 "Let's think step by step" 这句话，就显著提升数学题准确率** —— 因为它**让模型显式生成中间推理步骤** |
| **Reasoning Models** | **把这个原则推得更远：在答案之前生成 thinking tokens，大幅增强复杂问题解决能力** |

**Planning 与 Reflection 把这个原则应用到 agent 上**：

| | 定义 | 对应"思考时间" |
|---|---|---|
| **Planning** | **行动之前的思考时间**："我该做什么？按什么顺序推进？" | before acting |
| **Reflection** | **行动之后的回看时间**："到目前为止我学到了什么？我在正确的轨道上吗？我要改变方向吗？" | after acting |

> **这赋予了 agent 一种元认知（metacognition）：检视自己思考过程的能力。**

> [!abstract] 从上下文工程视角看（重要）
> **Planning 与 Reflection 有一个有趣的共同点：它们都不直接执行任务。它们不搜索 web、不做计算、不读文件。相反，它们生成"控制工作流"的文本信号。**
> - **Planning 把"下一步做什么"加入上下文**：当 "1. Research Kipchoge's record, 2. Research Moon distance, 3. Calculate time" 这样的文本进入上下文，**LLM 在后续步骤中参照这个计划以保持方向**。
> - **Reflection 把"到目前为止的评估与方向"加入上下文**：像 "Marathon record acquired. Moon distance research: Wikipedia failed, need to switch to web search" 这样的文本**影响 LLM 的下一个决策**。
>
> **在第 1 章的五个上下文工程策略中，Planning 与 Reflection 属于 Generation 策略。** 与"从外部来源带信息进来"的 Retrieval、或"把信息存到外部"的 Write 不同，**这种方式是让 LLM 自己在上下文内部生成文本来控制工作流。**

#### 7.2 Planning: Setting direction（p256）

**规划的核心是把复杂问题分解成可管理的单元。甚至我们日常用的待办清单（to-do list）就是一种小型的分解。** 把"写报告"这样的大任务拆成"收集材料 → 写草稿 → 审阅修改"，就好处理得多。

**Kipchoge 问题的分解（原文示例）**：

```text
Original question: "How many thousand hours would it take to reach the Moon at Kipchoge's marathon pace?"

Decomposed tasks:
1. Research Kipchoge's marathon record → Calculate pace
2. Research the distance to the Moon (perigee)
3. Calculate time = distance ÷ speed
4. Round to thousands of hours
```

> [!note] 对比：不分解会怎样
> **如果 agent 一收到问题就开始搜索 → 它搜 "Kipchoge moon hours"，得不到想要的结果，就换搜索词，过程中很容易失去方向。**
> **分解之后：每一步都变清晰了，完成标准也变得明显。你可以用"我找到马拉松纪录了吗？""我确认月球距离了吗？"这样的问题轻松判断每一步的成败。**

##### 7.2.1 When is planning necessary?（p257）

> [!warning] 不是每个问题都需要规划。**由于规划需要 LLM 调用，在不必要的情况下使用它就变成了开销。**

| 情形 | 例子 |
|---|---|
| **需要规划** | **需要多步研究的问题**（如 Kipchoge 问题）；**需要组合多条信息的问题**（如比较两家公司的股价） |
| **不需要规划** | **一次搜索就能解决的简单问题**（如"今天首尔天气如何？"）；**程序已经很明确的任务**（如"帮我翻译这段文本"） |

> **为"今天天气如何"创建一个计划是浪费。对一个一次搜索就能解决的问题，创建"1. 确认地点，2. 搜索天气，3. 整理结果"这样的计划，浪费了不必要的 token 与时间。**

> [!tip] 让 agent 自己做这个区分
> **要让 agent 自己做出这个区分，planning tool 的 description 必须清楚说明"何时用、何时不用" —— 我们将在实现中看到。**

##### 7.2.2 Implementing the planning tool（p257）

**三个设计决策（原文逐一讨论，值得学习这种取舍思路）**：

| 决策点 | 选项 | 本书选择及理由 |
|---|---|---|
| **只管一个计划，还是同时管多个？** | 复杂系统中可能需要把主计划与子计划分开、或同时追踪多个目标 | **一个问题一个计划就够了。管理多个计划需要额外逻辑来决定"参照哪个计划"。从简单开始** |
| **修改计划时，只更新变动部分还是重新生成整个计划？** | 支持"把任务 3 的状态改成 completed"这类局部修改可以省 token；但需要准确追踪当前计划状态的逻辑，**引用错索引或失去同步的 bug 很常见** | **每次重新生成整个计划 —— LLM 直接重写整个计划，说"当前状态是这样"。对 5-10 个任务的计划，额外的 token 成本极小** |
| **如何表示每个任务的进展状态？** | — | **区分 pending / in_progress / completed**，让 LLM 容易判断"下一步做什么" |

```python
# Listing 7.1 Task 数据结构定义
from typing import Literal, List
from pydantic import BaseModel

class Task(BaseModel):
    content: str
    status: Literal["pending", "in_progress", "completed"]
    def __str__(self):
        if self.status == "pending":
            return f"[ ] {self.content}"
        elif self.status == "in_progress":
            return f"[>] **{self.content}**"
        elif self.status == "completed":
            return f"[x] ~~{self.content}~~"
        return self.content
```

> [!note] 复选框格式的作用（原文）
> **pending → 空复选框 `[ ]`；in_progress → 进度指示 `[>]` + 加粗；completed → 完成标记 `[x]` + 删除线。**
> **这种格式是待办清单中的常见模式，所以 LLM 容易理解 —— 一眼就能看出哪些完成了、哪个正在进行、哪些还没开始。**

```python
# Listing 7.2 Planning 工具实现
from typing import List
from scratch_agents.tools import tool

@tool
def create_tasks(tasks: List[Task]) -> str:
    """Create or update a task plan.
    WHEN TO USE:
    - Complex queries requiring multiple steps of research
    - Questions that need to combine information from different sources
    WHEN NOT TO USE:
    - Simple questions answerable with a single search
    - Tasks with obvious, straightforward procedures
    HOW TO USE:
    - Regenerate the entire task list with updated statuses
    - Mark completed tasks as 'completed'
    - Mark the next task to work on as 'in_progress'
    - Keep future tasks as 'pending'
    """
    result = []
    for task in tasks:
        result.append(str(task))
    return "\n".join(result)
```

| 要点 | 说明 |
|---|---|
| **实现极简** | **接收任务列表，转成字符串返回。返回的字符串作为 ToolResult 记入上下文，让 LLM 在后续步骤中能参照该计划** |
| **description 是关键** | **它是 LLM 用来判断"何时使用这个工具"的关键信息**。其中明确写了 **WHEN TO USE**（复杂查询、需组合多源信息）/ **WHEN NOT TO USE**（一次搜索可答、程序明显）/ **HOW TO USE**（重新生成整个列表、标记 completed、把下一个设为 in_progress、未来的保持 pending） |
| **为什么这么简单就够了** | **LLM 已经有强大的语言理解与生成能力。与其在代码里实现复杂逻辑，不如利用 LLM 的能力。工具只负责把计划记录进上下文，真正的规划与状态管理由 LLM 完成** |

> [!tip] 描述写详细的价值
> **把 description 写详细，可以防止 LLM 在不必要的情况下调用 planning 工具。**

##### 7.2.3 Planning tool usage example（p259）

```python
# Listing 7.3 带 Planning 工具运行 agent
from scratch_agents import Agent, LlmClient
from scratch_agents.tools import search_web

agent = Agent(
    model=LlmClient(model="gpt-5-mini"),
    tools=[create_tasks, search_web],
    instructions="You are a helpful assistant that plans before acting on complex queries.",
    max_steps=10,
)
result = await agent.run(
    "If Eliud Kipchoge could maintain his marathon pace indefinitely, "
    "How many thousand hours would it take him to reach the Moon?"
)
```

**实际执行轨迹**：

```text
Step 1: create_tasks call
Result:
[ ] Find Kipchoge marathon world record time
[ ] Calculate pace in km/h
[ ] Find Earth-Moon distance at perigee
[ ] Calculate time and convert to thousands of hours

Step 2: search_web("Kipchoge marathon world record") call

Step 3: create_tasks call (state update)
Result:
[x] ~~Find Kipchoge marathon world record time~~
[>] **Calculate pace in km/h**
[ ] Find Earth-Moon distance at perigee
[ ] Calculate time and convert to thousands of hours
```

> [!note] 机制
> **当计划被记录在上下文中，LLM 在后续步骤中会参照这个计划。就像人看着待办清单决定下一步做什么。得益于复选框格式，一眼就能看出哪些完成、哪个在进行、哪些还没开始。**

**PLANNING GRANULARITY TRADE-OFF（规划粒度的权衡）**：

> [!warning] 粒度太细的代价
> **如果任务太细碎，为更新状态而发起的 `create_tasks` 调用会过多，增加执行时间。与其把每个简单动作都拆开，把任务按有意义的单元分组更高效。**
> **LLM 每次调用 `create_tasks` 时自行决定粒度，但你可以通过工具的 docstring 引导它（Listing 7.2）：`WHEN TO USE` 与 `WHEN NOT TO USE` 段落设定了阈值（多步研究 vs 一次搜索的问题）；你还可以通过在 docstring 或 agent 的 `instructions` 参数中加一句提示（如 "Group related lookups into a single task"）来偏向更粗粒度的计划。**

##### 7.2.4 Extension directions（p261）

**我们实现的 planning 工具刻意保持简单。这对多数情况已足够，但如果需要处理更复杂的任务，可以往以下方向扩展**：

| 扩展方向 | 说明 |
|---|---|
| **添加完成标准（completion criteria）** | **显式定义每个任务何时算完成。不只是"Research Kipchoge's record"，而是包含具体完成条件如"确认 Kipchoge 的马拉松纪录时间与距离" → 让 LLM 更准确地判断任务是否完成** |
| **层级结构（Task/Action）** | **把大任务（Tasks）分解成更小的动作（Actions）**。例：在"市场调研"这个 Task 下，有"搜索竞品 A""搜索竞品 B""比较结果"这些 Actions |
| **依赖管理（deps）** | **表达任务之间的顺序关系。**"Research Kipchoge's record" 与 "Research Moon distance" **互相独立、可同时进行**，但 "Calculate time" **必须在两者都完成之后才能进行**。把这种依赖显式化可以支持并行执行 |

> [!warning] 扩展的代价
> **然而这些扩展会显著增加复杂度：需要代码来管理依赖图、追踪层级结构、协调并行执行。最好只在"简单的 planning 工具解决不了问题"时才增量地添加。**

> [!abstract] 关键：是"问题"，不是"结构"（原文强调）
> **比复杂的依赖图更重要的，是引导 LLM 问自己正确的问题。在工具的 description 中包含如下问题是有效的**：
> - **What do I need to know to solve this problem?（解决这个问题我需要知道什么？）**
> - **What order would be efficient to proceed in?（按什么顺序推进比较高效？）**
> - **How will I know when each step is complete?（我怎么知道每一步何时完成？）**

#### 7.3 Reflection: Checking and correcting（p262）

**如果 planning 是"行动之前制定计划"，reflection 就是"中途停下来检查"。**

- **熟练的研究员会在以下时刻自然暂停**：**搜索结果与预期不同时、综合多个来源时、在最终答案前检查有没有遗漏时**。
- **他们不只是"搜索 → 立刻再搜索 → 迅速作答"，而是沿途问自己"到目前为止我发现了什么？""我在正确的轨道上吗？"**

> [!warning] ReAct agent 缺少这个检查习惯
> **它在每一刻只想"下一步做什么"，而不问"到目前为止进展顺利吗？"**
> **即便搜索结果很奇怪，它也会进入下一步；即便信息相互矛盾，它也照直往前走。**

**Reflection 让 agent 问自己这些问题**：

1. **What have I learned so far?**（到目前为止我学到了什么？）
2. **How close am I to the original goal?**（我离最初的目标还有多远？）
3. **Is the current approach effective?**（当前的做法有效吗？）
4. **Is there anything that needs to change?**（有什么需要改变的吗？）

> [!note] 与 Planning 的对称
> **当这些问题的答案被记录在上下文中，LLM 会在后续决策中参照这些信息。**
> **如果说 planning 把"下一步做什么"加入上下文，reflection 就是把"到目前为止的评估与方向"加入上下文。**

##### 7.3.1 When is reflection necessary?（p262）

**想想人们在工作中自然暂停的时刻 —— 这些时刻正是 agent 也需要 reflection 的时刻。**

| 时刻 | 说明 |
|---|---|
| **① 一个有意义的步骤完成时** | **人们在一步结束时自然暂停："第一步做完了。先整理一下再继续。"** Agent 也可以在完成计划的一个阶段时检查进展并为下一步做准备。**这是最可预测的 checkpoint** |
| **② 工具发生错误时** | **搜索失败或 API 无响应时，人们会想："为什么不行？我该换个方法。"** **没有 reflection，agent 很容易重复同样的失败直到 `max_steps`。错误是清晰的信号，因此这是特别重要的检查时刻** |
| **③ 综合多条信息时** | **当收集了大量材料时，人们会暂停说："等等，我先整理一下。"** **当信息相互矛盾时，检查尤其重要。** 例：搜索月球距离时可能得到不同数字 —— "平均距离 384,400km" vs "近地点 356,500km、远地点 406,700km"。**要判断用哪个值，就得停下来想："问题问的是 'closest approach'，所以我该用近地点"** |
| **④ 最终答案前需要复核时** | **作答之前，人们会检查"让我确认没有遗漏"。** **为防止 agent 仓促宣告"我找到答案了"，在完成前需要一个自我验证步骤。这是最重要但最容易被忽略的 checkpoint** |

**何时不需要 reflection**：**不是每一刻都需要检查。每次工具调用后都做 reflection 只会增加开销。在简单直接的操作中，它变成不必要的延迟。如果一切都在按预期推进，继续前进更高效。**

**与 summarization 的区别（Difference from summarization）**：

| | Summarization（第 6 章） | Reflection |
|---|---|---|
| **触发** | **上下文长度超过阈值时自动触发** | **由 LLM 基于"需要检查"的判断有选择地执行** |
| **目的** | **压缩 —— 减少 token 数** | **检查方向，并在必要时做修正** |

##### 7.3.2 Implementing the reflection tool（p263）

**与 planning 工具一样，我们把 reflection 工具实现得很简单。不是在代码中创建复杂逻辑，而是利用 LLM 的判断能力。**

**设计决策**：

| 决策 | 说明 |
|---|---|
| **reflection 参数是自由文本** | **因为不同情境需要不同内容（错误分析、信息综合、进展检查等），强制结构会降低灵活性** |
| **`need_replan` 标志** | **这是与 planning 工具的协调信号。当判断"当前计划不再有效"时，把这个标志设为 True，鼓励在下一步修改计划** |

**本章路线**：向量检索的基本组件（embeddings 如何捕捉语义 → 为什么必须 chunking → 向量数据库如何运作）→ 实现一个 mini 向量检索系统体验全流程 → 扩展到 structure-based search（用 GAIA 的 zip 附件题，让 agent 像人类开发者一样浏览目录、读文件）→ 引入 **Callback pattern** 扩展 agent 行为，实现 **Human in the Loop 审批** 与 **自动压缩搜索结果**。

> [!note] 原书明确划定的范围（p139）
> 本书聚焦 LLM agent，**不深入覆盖**所有检索方法：keyword 的 BM25/TF-IDF 细节、graph 的知识图谱构建与查询语言、hybrid 的分数融合策略都超出范围。重点是 **agent 如何使用知识库工具**，只实操 vector search 与 structure-based search。
> 延伸阅读：*A Simple Guide to Retrieval Augmented Generation*、*Essential GraphRAG*（均为 Manning）。

##### 7.3.3 The real value of reflection: Failure recovery（p265）

> [!abstract] 核心结论
> **Reflection 的价值在出问题时才显现，而不是在一切顺利时。**

**实验设计（故意制造失败）**：

1. 写一个**永远失败**的 Wikipedia 工具，模拟真实外部 API 故障（服务器过载、网络问题、API 变更）。
2. 用 `instructions="Always try Wikipedia first when researching topics."` 强制 agent 先走 Wikipedia。
3. 观察 agent 是否会在失败后转向 `search_web`。

##### 7.3.4 Running an agent that uses reflection for research synthesis（p266）

Reflection 不只用于失败恢复，也用于**多来源信息综合**。

#### 7.4 Integrating planning and reflection（p266）

> [!info] 建议复习原书图表：第 267 页 - 图 7.2（The Planning-Reflection cycle in agent execution）
> 一句话概括：**planning 分解任务 → 按计划调用工具执行 → reflection 检查进度 → 顺利则进入下一任务，出问题则回到 planning 修改计划**，构成一个闭环。

**连接两个环节的枢纽是 `need_replan` 参数**：reflection 判断"当前计划不再有效"时置 `need_replan=True`，这个信号写入 context 后，LLM 下一步会重新调用 `create_tasks` 修改计划。

> [!example] 什么时候该 / 不该置 need_replan=True
> **不该置 True（只改方法）**：Wikipedia 服务不可用，需要换成 web search —— 计划本身（研究地月距离）依然有效，只是手段变了 → `need_replan=False`。
>
> **应该置 True（前提变了）**：搜索结果显示"Kipchoge 保持的是半马纪录，不是全马纪录" —— 问题前提被推翻，整个计划需要重估 → `need_replan=True`。

> [!note] 一句话定性
> **Planning 提供方向，Reflection 检查方向，必要时触发 replan。二者不是两个独立功能，而是一个互补循环。**

##### 7.4.1 Failure modes and solutions（p268）

回到 7.1.1 提出的 ReAct 四大失败模式，现在逐一对照解法。

**表 7.1 ReAct 失败模式与解法（p269）**

| 失败模式 | Planning 的解法 | Reflection 的解法 |
|---|---|---|
| **一次想做太多（Trying too much at once）** | 任务分解，一次只推进一个 | — |
| **过早宣布完成（Premature completion declaration）** | 明确完成标准 | 自我核验（SELF CHECK） |
| **中途遗忘 / 迷失方向（Losing direction / forgetting）** | 在计划中记录每个任务状态，追踪进度 | 进展检查（PROGRESS REVIEW） |
| **无法从失败中恢复（Unable to recover from failure）** | — | 原因分析与替代方案建议（ERROR ANALYSIS） |

**四条失败模式的原文描述与对应机制**：

1. **一次想做太多** —— 同时发起多个搜索却没能正确利用结果。Planning 把它拆成 "1. 查 Kipchoge 纪录，2. 查地月距离，3. 计算"，**完成第一个才进入第二个**。
2. **过早宣布找到答案** —— 信息不全就作答。Planning 通过**指定完成标准**解决；Reflection 的 SELF CHECK 负责核验"信息是否齐了"。
3. **忘记中途做过什么** —— 多步之后重复同样的搜索。Planning 用计划中的状态记录"做到哪了"；Reflection 用 PROGRESS REVIEW 把"学到了什么"写进 context。
4. **无法从失败中恢复** —— 撞到 `max_steps` 也不换路。这是 **Reflection 的核心价值**：ERROR ANALYSIS 分析原因并给出替代方案，例如 "Wikipedia service unavailable. Cause: server overload. Alternative: use web search"。

> [!tip] 记忆锚点
> **Planning 主要解决"向前看"的问题，Reflection 主要解决"向后看"的问题。**
> 熟练的研究者不会立刻开始搜索，而是先分解问题（planning）→ 一次查一件事并随时整理（reflection）→ 出现异常结果时调整路线（re-planning）。

> [!question] 承上启下
> 下一章要给 agent 加上**代码执行能力（沙箱环境）**。原文的类比是：代码是用编程语言表达的"执行任务的程序"，它天生与本章的 planning 有相似性质；沙箱则成为 agent 的**新工作空间**，就像人类通过电脑工作一样。

#### 7.5 Summary（p269）

> [!abstract] 第 7 章核心结论清单
> 1. **Planning 与 reflection 给 agent"思考的时间"** —— 不是逐刻反应，而是行动前计划、行动后检查，从而具备**元认知（metacognition）**：审视自身过程的能力。
> 2. **Planning 把复杂问题拆成清晰可管理的单元** —— "1. 查 Kipchoge 纪录，2. 查地月距离，3. 计算时间" 写进 context 后，LLM 会参照它跨多步保持方向。
> 3. **Reflection 的价值在出问题时** —— 工具失败或结果异常时，它让 agent 做原因分析并换策略，而不是重复同样的失败。
> 4. **Planning 与 reflection 构成互补循环** —— 谁都不能单独工作。
> 5. 从 [[上下文工程]] 视角看，**二者都是 Generation 策略**：planning 往 context 里加"下一步做什么"，reflection 加"到目前为止的评估与方向"。

> [!question] 第 7 章自测
> 1. ReAct 循环的四个失败模式分别是什么？各自靠哪个能力解决？
> 2. `create_tasks` 的三个任务状态分别对应什么 Markdown 记号？
> 3. 为什么 `create_tasks` 要用**整体替换**而不是增量更新 plan？
> 4. `reflection` 的 `analysis` 为什么设计成自由文本而不是结构化字段？
> 5. `need_replan=True` 应该在什么条件下设置？举一个"不该设 True"的例子。
> 6. Listing 7.4 的 docstring 里列了哪 4 个 WHEN TO USE 时机？
> 7. 为什么说不精确的 error message 会导致失败恢复失效？
> 8. 从上下文工程五策略看，planning 与 reflection 属于哪一类？为什么？

### 第 8 章 Empowering agents with code execution（p271）

> [!tip] 本章定位
> **本章覆盖**：预定义工具路线的局限与代码执行的好处 / 把代码执行环境接入 agent / 把已有工具移植进沙箱以高效执行 / 用文件系统 + CLI 提供完整 Workspace / 用 Agent Skills 做分层工具管理。
>
> 一句话主线：**不再一个个造函数当工具，而是给 LLM 一个"执行环境"，让它自己写代码并运行 —— 这就是"给 agent 一台电脑"。**

> [!info] 建议复习原书图表：第 272 页 - 图 8.1（Chapter 8 position in the book: providing agents with complete workspaces）
> 一句话概括：本章处在"用 [[上下文工程]] 策略增强 agent"的位置，重点是 **Agent Workspace** —— 给 agent 与人类开发者同款的工作环境。

#### 8.1 Giving agents a computer（p272）

##### 8.1.1 Limitations of predefined tool approaches（p272）

"预定义工具路线"= 开发者事先定义工具，agent 只在清单内活动（第 3 章定义工具、第 4 章让 LLM 选工具）。三条局限：

| 局限 | 具体表现 |
|---|---|
| **受限的行动空间** | 只给 `read_file` / `write_file` 时，用户问"当前目录有哪些文件"就答不上来；开发者无法穷举所有边界情况 |
| **任务执行低效** | 基本单元是"一次 LLM 调用 = 一次工具执行 = 一次观察"。即使有 parallel tool calling，一次调用通常也只有 **5-6 个**工具调用；分析 10 个文件要多次往返 |
| **工具膨胀与上下文成本** | 一个 [[MCP]] server 就含多个工具（GitHub MCP 提供数十个）；接几个 server，Claude Code 类产品可增加**数千到数万 token**；后果是 API 成本上升 + **100 个工具时的选错概率高于 10 个** |

> [!warning] 第三条最关键的两点副作用
> 1. prompt 变长 → **LLM API 调用成本上升**。
> 2. 一次性给太多选项 → **反而降低 LLM 选对工具的准确率**。

##### 8.1.2 What code execution brings（p274）

一次 LLM 调用生成一段代码，一次执行完成全部工作。除了效率，**代码本身有更丰富的表达力**，三项核心能力：

**① CONTROL FLOW（控制流）**

##### 8.1.3 The effectiveness of code-based actions（p277）

**CodeAct 研究（2024，arXiv:2402.01030）** 的问题设定：同一个 LLM、同一批问题，只改变"动作的表达形式"，结果差多少？三种格式：**JSON**（多数商业 API 采用）/ **Text**（接近自然语言、易读难解析）/ **Code（CodeAct，Python 代码）**。

**基准**：M3ToolEval，**82 个复杂真实任务**，覆盖网页浏览、金融分析、旅行规划、科学计算、信息处理等，每个任务需要组合多个工具。

**结果（GPT-4 / gpt-4-1106-preview 具体数值）**：

| 动作格式 | 成功率 | 平均交互次数 |
|---|---|---|
| **CodeAct** | **74.4%** | **5.5** |
| JSON | 52.4% | 7.6 |
| Text | 53.7% | 7.7 |

> [!abstract] 关键结论
> CodeAct 同时取得 **+20 个百分点以上的成功率提升** 与 **30% 的交互轮次下降**；**17 个 LLM 中有 12 个**在 CodeAct 下取得最高成功率。还发现一个规律：**模型越强，越能吃到 CodeAct 的红利** —— 说明"写代码能力"与模型整体推理能力高度相关。

**失败案例分析（JSON / Text 的短板 vs Code 的长处）**：

| JSON / Text 的失败点 | Code 的对应解法 |
|---|---|
| 无法正确利用中间结果 | 用变量存值并复用 |
| 难以表达 "if A then B, otherwise C" 这类条件逻辑 | 条件分支天然表达 |
| 重复同一任务时必须逐个处理每次迭代 | 循环一次解决 |

> [!note] 为什么是 Python
> 代码执行路线本身**不限于任何单一语言**，但 Python 是现实选择：LLM 最擅长生成 Python，且生态库丰富，适合数据处理、API 调用与自动化。另一个关键点是 **LLM 可以直接复用已掌握的编程语言，无需额外训练**。

> [!info] 建议复习原书图表：第 278 页 - 图 8.3（CodeAct achieves higher success rates with fewer interactions）
> 一句话概括：**以代码为动作载体，在更高成功率的同时用更少交互轮次完成任务**，且优势随模型能力增强而扩大。

#### 8.2 Connecting code environments（p278）

##### 8.2.1 Why sandboxes are necessary（p279）

代码执行带来能力，也带来风险：LLM 可能生成危险代码 —— `os.remove()` 打错路径、死循环耗尽资源、吃内存的代码冻住系统；也不能排除恶意用户通过 **提示注入** 执行有害代码。

**沙箱（sandbox）= 与外部系统隔离的代码执行环境**，三类保护：

| 保护 | 说明 |
|---|---|
| **安全性（Security）** | 阻断对宿主机敏感文件的访问：`.ssh/` 认证密钥、`/etc/passwd`、环境变量里的 API key；还可通过限制可访问域名加固 |
| **资源管理（Resource management）** | 限制 CPU、内存、执行时间；死循环被超时强制终止，超额内存到阈值即停，不拖垮宿主机 |
| **可恢复性（Recoverability）** | 出问题就重建一个干净的沙箱，"重开一局"即可 |

**沙箱选型**：自己管 Docker 容器需要复杂配置（资源限制、网络隔离都要手工做）；**E2B、Modal** 这类云服务把复杂度抽象掉，几行 API 调用即可。

> [!tip] 本书选 E2B 的两个理由
> 1. **状态持久化** —— 定义过的变量与函数在整个 session 内保留，像按顺序跑 Jupyter cell，前一次执行结果下一步立刻可用，正好发挥 8.1.2 的 Data Flow 优势。
> 2. **API 简单**。

##### 8.2.2 Introduction to E2B and basic usage（p280）

**接入步骤（原文顺序）**：

1. 到 `https://e2b.dev/sign-up` 注册，在 dashboard 的 API Key 区生成新 key。
2. 写入项目 `.env`：`E2B_API_KEY=your_api_key_here`
3. 安装：`uv add e2b-code-interpreter`
4. 基本流程：**创建沙箱 → 执行代码 → 查看结果 → 终止沙箱**。

##### 8.2.3 Connecting the sandbox to the agent（p282）

**目标**：开发者只要写 `code_execution="e2b"`，agent 就自动建沙箱、执行代码、结束时清理。需要**三处改动**：

| 改动 | 内容 |
|---|---|
| ① 扩展 `ExecutionContext` | 新增 `code_env` 字段存沙箱实例 |
| ② 修改 `Agent` 构造函数 | 新增 `code_execution` 参数 |
| ③ 在 `Agent.run()` 管理生命周期 | 开始时创建，结束时清理 |

##### 8.2.4 Testing the code execution agent（p285）

#### 8.3 Porting tools to sandboxes（p286）

##### 8.3.1 The need for tool portability（p286）

**GAIA 原题**：*"How many times was a Twitter/X post cited as a reference on the English Wikipedia pages for each day of August in the last June 2023 versions of the pages?"*

难点：需要"2023 年 6 月最后的版本"，不是当前页面 —— 普通 web 搜索或当前 Wikipedia API 都做不到，必须用 Wikipedia **Revision API** 的自定义工具。

**两种做法对比**：

| | 做法 ①：注册为普通 agent 工具，调用 31 次 | 做法 ②：把逻辑搬进沙箱代码 |
|---|---|---|
| LLM 调用次数 | **31 次**（8 月 1–31 日每天一次完整循环：LLM 调用 → tool calling → 执行 → 结果） | **1 次**（生成一段含循环的程序） |
| 上下文负担 | 每次返回**整页 Wikipedia 内容**（数千到数万 token），31 次累积后 token 爆炸 | 沙箱内本地处理，只回传**每页一个数字 + 最终总数** |
| 循环位置 | 在 agent 侧、由 LLM 逐轮驱动 | **在沙箱内部**（`for i in range(0, 31)`） |

> [!info] 建议复习原书图表：第 288 页 - 图 8.4（Tool calling vs. code execution）
> 一句话概括：**31 次工具调用需要 31 轮 LLM 迭代，而代码执行把同样的任务压进一次 LLM 调用**，并且只在沙箱内处理大体积页面、只回传极小的抽取结果。

**由此引出的核心问题**：E2B 沙箱是云端隔离环境，我们定义的函数只存在于本地内存 —— **如何让本地 Python 函数在远程沙箱里执行？**

##### 8.3.2 Extending FunctionTool（p288）

**两个务实的作用域限制**：

1. **只支持 `FunctionTool`** —— 第 4 章的 `FunctionTool` 包装的是纯 Python 函数，可用 `inspect.getsource()` 把源码抽成字符串发到沙箱里重新定义。**MCP 工具或复杂的类式工具难以这样移植**，但大多数自定义工具都是 `FunctionTool`，所以这是务实选择。
2. **只支持不需要 `ExecutionContext` 的工具** —— 沙箱无法访问 agent 的 `ExecutionContext`；只有**输出完全由输入参数决定的纯函数**才能移植。这个约束会被**显式校验**，防止开发者配置错误。

##### 8.3.3 Implementing the Wikipedia Revision tool（p290）

**API 要点**：组合 `action=query` + `prop=revisions` + `rvstart` 可查询指定时间点之前的版本。设 `rvstart=2023-07-01T00:00:00Z` 取到的是 **2023 年 7 月 1 日之前的版本**，即"2023 年 6 月的最后版本"。

##### 8.3.4 Handling sandbox tools in the Agent（p292）

**分类逻辑**（`_setup_tools()`）：识别 `sandbox_executable=True` 的工具并单独收纳；**若存在这类工具但未启用代码执行，则报错**，帮助开发者快速发现配置错误。

##### 8.3.5 Practical testing（p295）

#### 8.4 Workspace: Using file systems and CLI（p297）

##### 8.4.1 The concept of Workspace（p297）

**Workspace = 代码执行 + 文件系统 + CLI 的完整工作环境**。

> [!abstract] 为什么只给代码执行还不够
> 真实开发者会**保存文件、在终端执行命令、把中间结果落盘**。给了 Workspace，agent 才不只是"执行代码"，而是能管理文件、使用各种 CLI 工具。

**关键收益**：即使没有 `list_files` 工具，也能生成 `os.listdir()` 代码；借助 CLI 的丰富能力，**`grep`、`find`、`curl` 都不需要单独实现**。开发者不必穷举边界情况，LLM 直接现场生成需要的功能。

##### 8.4.2 Implementing Workspace tools（p298）

> [!info] 建议复习原书图表：第 298 页 - 图 8.5（Workspace tools: the agent calls bash and file tools to interact with the CLI and file system inside the E2B Sandbox）
> 一句话概括：agent 通过 `bash_tool` / `upload_file` 这类工具，在 E2B 沙箱内触达 CLI 与文件系统，形成"人类开发者同款"的工作闭环。

##### 8.4.3 Practical example: Analyzing an Excel file（p301）

**GAIA 原题**：*"The attached spreadsheet contains the sales of menu items for a regional fast-food chain. Which city had the greater total sales: Wharvton or Algrimand?"*

解题路径：读取 Excel → 按城市聚合销售额 → 比较两个城市的总额。

#### 8.5 Agent skills（p302）

> [!tip] 待解决的问题（承接 8.1.1）
> 即便 agent 能写代码、传文件、跑 bash，**"工具膨胀与上下文成本"问题依然存在**：MCP 让工具复用变容易，但一个 MCP server 含多个工具，接几个 server 后工具数量暴涨，**工具定义占掉 prompt 的大头 → 成本上升 + 选工具准确率下降**。
>
> 根本问题：**如果 agent 能用 100 个工具，这 100 个的详细定义是否必须每轮都在 prompt 里？** 大多数请求只需要其中 1-2 个，剩下 98 个每轮都烧 token 是浪费。

[[Skills|Agent Skills]]：Anthropic 于 **2025 年**提出，通过**渐进式披露工具信息**最大化 token 效率，并用**基于文件夹的结构**解决工具可移植性问题。

##### 8.5.1 The agent skills concept（p302）

**类比（原文）**：新员工入职第一天不会通读公司所有工作手册，而是**先找与自己任务相关的文档**；文档通常按主题分文件夹，每个文件夹里有一份总览文档，先抓全貌再深入细节文档。

| 概念 | 对应 |
|---|---|
| 公司全部手册 | 所有工具的详细定义 |
| 文件夹 + 总览文档 | skill 文件夹 + `SKILL.md` |
| 新员工按需查阅 | LLM 判断需要时再读详细文档 |

**FOLDER-BASED STRUCTURE（p303）**：每个 skill 是**一个文件夹**，必须含 `SKILL.md`（写整体说明）；需要执行的代码以脚本形式放在同一文件夹内，用法写在 `SKILL.md` 里。

> [!info] 建议复习原书图表：第 303 页 - 图 8.6（Agent Skills folder structure showing SKILL.md and associated scripts）
> 一句话概括：**一个 skill = 一个自包含文件夹**，所有内容（说明 + 脚本）都在里面，因此可以整包复制到别的环境或其他 agent 使用，**工具可移植性问题被自然解决**。

**PROVIDING SUMMARIES WITH YAML FRONTMATTER（p303）**：`SKILL.md` 开头是 YAML Frontmatter，写 skill 的 `name` 与简短 `description`；**只有 Frontmatter 的 name 与 description 进 prompt**。LLM 只知道"有一个叫 PDF 的 skill，处理 PDF 文件用"，真正用法等它判定需要时读完整个 `SKILL.md` 才知道。

> [!info] 建议复习原书图表：第 304 页 - 图 8.7（YAML Frontmatter in SKILL.md providing name and description for prompt inclusion）
> 一句话概括：**Frontmatter 是"进 prompt 的摘要层"，正文是"按需加载的详情层"**，两级分离是全部 token 节省的来源。

##### 8.5.2 Progressive tool information disclosure（p304）

**三个层级的 token 消耗**：

| 层级 | 内容 | 量级 |
|---|---|---|
| **Level 1: Skill list** | system prompt 里只放 skill 名 + 一行描述 | **数百 token**（10 个 skill 也才几百 token） |
| **Level 2: Skill detailed documentation** | LLM 判定时用 `bash_tool` 读该 skill 的 `SKILL.md`（含代码示例、选项说明、注意事项） | **数千 token**（只读需要的那几个） |
| **Level 3: Additional documents and execution** | `SKILL.md` 里写"进阶用法见 `ADVANCED.md`"时再读附加文档；实际工作由执行 skill 内的 Python 脚本完成 | **数万 token** |

> [!info] 建议复习原书图表：第 304 页 - 图 8.8（Level 1: Skill summary list in system prompt showing minimal token usage）
> 一句话概括：**system prompt 里只有极简的技能清单**，LLM 靠这一览表判断"是否存在我需要的 skill"，绝大多数请求到这里就够了。

**TOKEN 效率对比（原文数值，p305）**：

| 方案 | prompt 中固定占用 | 按需加载 | 合计 |
|---|---|---|---|
| **传统方案**（100 个工具 × 平均 500 token 定义） | **50,000 token**（即使只用 1-2 个） | 0 | 50,000 |
| [[Skills|Agent Skills]]（100 skill × 50 token 名称+描述） | **5,000 token** | 1-2 个 skill 详细文档 × 2,000 token = 约 4,000 | **约 9,000** |

> [!abstract] 核心结论
> Agent Skills 相比传统方案**节省超过 80% 的 token**。其本质是：**大量 token 只在"真正需要这个工具且需要详细用法"时才花出去。**

##### 8.5.3 Implementation（p305）

实现分三部分：**承载 skill 信息的 data class** + **加载 skill 的函数** + **与 `Agent` 类的集成**。

> [!info] 建议复习原书图表：第 306 页 - 图 8.9（Agent Skills implementation architecture showing SkillInfo, loader, and Agent integration）
> 一句话概括：三个组件串成一条线 —— `SkillInfo` 存元数据 → loader 解析 `SKILL.md` 的 Frontmatter 生成 `SkillInfo` → `Agent` 在 system prompt 中注入清单、并在建沙箱时把 skill 文件夹上传。

##### 8.5.4 Practical example: PDF merge skill（p310）

**skill 目录结构**：

```
skills/
└── pdf-merge/
    └── SKILL.md
```

##### 8.5.5 Hierarchical tool structure（p312）

**Agent 工具的三层结构**：

| 层级 | 名称 | 是否在 prompt 中 | 成员 / 作用 |
|---|---|---|---|
| **Level 1** | **Core tools**（核心工具） | **始终在 prompt** | `execute_python`、`bash_tool`、`upload_file`。schema 固定 → **缓存友好**；是通往其他所有功能的"网关" |
| **Level 2** | **Installable tools**（Agent Skills） | **只有摘要在 prompt**，详细定义在 Workspace 文件系统里 | LLM 用 Level 1 的 `bash_tool` 按需读 skill 文档 |
| **Level 3** | **Generated tools**（生成式工具） | 预定义，不存在 | 一次性功能不预先定义，LLM **现场写代码**用 Level 1 的 `execute_python` 执行 |

> [!abstract] THE ESSENCE OF OFFLOADING（卸载的本质）
> 传统方案里所有工具的详细定义必须在 prompt 中；分层结构里**只有 Level 1 核心工具留在 prompt，其余全部搬到 Workspace**。从 [[上下文工程]] 视角看，**Workspace 是一种把"不需要 LLM 判断的工具信息与工具执行结果"移出上下文的强有力手段**。
>
> LLM 直接调用的接口（Level 1）**简单且固定**，但通过 `bash_tool` 与 `execute_python` 两个网关，它能触达文件系统（Level 2）与代码生成（Level 3），从而完成近乎无限的工作。

> [!question] 承上启下
> 但系统变复杂后，**单个 agent 哪怕很强也会被过多职责拖垮**：要管几十个工具、跨多个领域维护上下文、在不同任务间做决策。下一章讲**多个专业 agent 如何通过不同模式协作**。

#### 8.6 Summary（p313）

> [!abstract] 第 8 章核心结论清单
> 1. **预定义工具路线的三条局限**：行动空间被开发者定义的工具清单限制；一次 LLM 调用执行一个工具效率低；工具膨胀导致 prompt token 成本上升且选工具准确率下降。
> 2. **代码执行带来三项核心能力**：控制流（条件与循环）、数据流（中间结果存变量）、工具组合（小函数组合出新功能）。
> 3. **沙箱是安全执行 LLM 生成代码的隔离环境**，提供宿主机安全保护、CPU/内存资源管理、出问题时的可恢复性。
> 4. **工具组合可通过抽取自定义工具源码并在沙箱注册实现**；在"处理大量数据但只需聚合或摘要"时 token 效率最大化。
> 5. **Workspace = 代码执行 + 文件系统 + CLI 的完整工作环境**，让 agent 像人类开发者一样写代码、存文件、在终端执行命令。
> 6. **Agent Skills 是渐进式披露工具信息的方法**：prompt 里只放 skill 名与一行描述，LLM 判定需要时再读 `SKILL.md`。
> 7. **Agent 工具分三层**：核心工具（常在 prompt）、可安装工具（Agent Skills，仅摘要在 prompt）、生成式工具（现场写代码）。
> 8. **分层结构的本质是把工具定义从 prompt 卸载到 Workspace**，是上下文工程中移除"不需要 LLM 判断的信息"的强力手段。

> [!question] 第 8 章自测
> 1. 预定义工具路线的三条局限分别是什么？第三条的**两个副作用**是什么？
> 2. 代码执行的三项核心能力分别对应什么代码特征？
> 3. CodeAct 在 GPT-4 上相对 JSON / Text 的成功率与交互次数数值各是多少？
> 4. 沙箱提供的三类保护是什么？E2B 相比自建 Docker 的优势是什么？
> 5. `execution` 对象的三个查看属性分别返回什么？
> 6. `Sandbox.create(timeout=300)` 中的 timeout 单位是什么？执行代码会不会重置它？
> 7. 把沙箱接入 Agent 需要哪三处改动？为什么沙箱要通过 `ExecutionContext` 传递？
> 8. `sandbox_executable=True` 的工具必须满足什么条件？违反会怎样？
> 9. 为什么 `get_source_code()` 要剥掉 `@tool` 装饰器？
> 10. Agent Skills 的三级 token 量级分别是多少？100 工具场景下节省比例是多少？
> 11. 工具的三层结构各是哪些？"offloading" 的本质是什么？

### 第 9 章 Orchestrating multi-agent systems（p315）

> [!tip] 本章定位
> **本章覆盖**：三种协作模式（Workflow / Agent as Tool / Transfer）/ 用 Sequential、Parallel、Loop 实现可组合 workflow / 把 agent 包成工具并实现上下文隔离 / 用动态创建的 transfer 工具在 agent 间转移控制权 / 用 [[A2A]] 协议跨网络连接 agent。
>
> 一句话主线：**一个 agent 承担太多角色会退化（system prompt 变长、工具变多）→ 让多个专职 agent 协作。**

> [!note] 与前文的关系
> 本章的 [[Agent|多智能体]] 系统**直接复用全书积累的 `Agent` 类、工具系统与 `ExecutionContext`**。每个专职 agent 就是你已经认识的 `Agent`（system prompt + 工具 + `run()`），协作模式是在这套基础上的扩展。

> [!info] 建议复习原书图表：第 316 页 - 图 9.1（Book structure overview: Chapter 9 in focus）
> 一句话概括：第 9 章处在全书"单 agent 能力已完备 → 转向多 agent 协作"的位置。

#### 9.1 Why multi-agent?（p316）

**反例：把四个角色塞进一个 agent（技术博客写作助手）**

```python
instructions = """
You are a technical blog writing assistant.
 [Research Role]
 - Search for the latest information on the given topic
 - Prioritize reliable sources
 - Summarize and organize the search results
 [Coding Role]
 - Write example code needed for explanations
 - Code must be executable
 - Include error handling and comments
 [Writing Role]
 - Write a blog post based on research results and code
 - Explain at the appropriate level for the reader
 - Structure with introduction, body, and conclusion
 [Review Role]
 - Verify technical accuracy
 - Check grammar and readability
 - Suggest improvements

 Available tools: search_web, execute_python, ...
 """
```

> [!warning] 单 agent 多角色的两个退化机制
> 1. **system prompt 越长，LLM 越容易抓不住重点** —— 该写正文时注意力落在评审准则上，该写代码时却在纠结写作风格。
> 2. **工具超过十个后，判断"此刻该用哪个"变难，错误选择变频繁**。根本原因是 LLM 基于 [[上下文窗口]] 内的信息生成下一个 token，**无关信息越多，越难聚焦真正需要的东西**。

> [!info] 建议复习原书图表：第 318 页 - 图 9.2（Four specialist agents for technical blog writing）
> 一句话概括：拆成 **Researcher / Coder / Writer / Reviewer** 四个专职 agent 后，每个 agent 只有一个角色，system prompt 短而清晰，且**只拿到自己需要的工具**。

**多智能体 系统的四点收益**：

| 收益 | 说明 |
|---|---|
| **职责分离（Separation of roles）** | 每个 agent 只专注一个角色，system prompt 短而清晰，LLM 不混淆 |
| **专业化（Specialization）** | 可为每个领域配置优化过的 prompt 与工具（搜索专家拿搜索工具与搜索策略，编码专家拿代码执行工具与编码规范） |
| **可复用（Reusability）** | 建好的专职 agent 可跨系统复用（Researcher 不只用于写博客，也能用于报告生成、问答系统） |
| **可扩展（Scalability）** | 需要新角色就加一个新 agent，**无需修改已有 agent** |

#### 9.2 Three collaboration patterns（p319）

**两个划分维度**：

1. **谁决定下一个 agent？** 开发者用代码定义顺序（可预测、稳定）vs LLM 根据情况判断（灵活，但结果可能不稳定）。
2. **上下文是否共享？** 多个 agent 看同一份对话历史（继承前文）vs 各自在隔离环境工作（只传结果，隐藏中间步骤）。

**表 9.1 三种协作模式对比（p320）**

| Pattern | 顺序由谁决定 | 上下文是否共享 | 最佳使用场景 |
|---|---|---|---|
| **Workflow** | 开发者 | 由开发者选择 | 流程可预测时 |
| **Agent as Tool** | LLM | **隔离** | 需要综合多个专家结果时 |
| **Transfer** | LLM | **共享** | 领域界限清晰时 |

> [!tip] 选型决策树（原文明确给出的判据）
> 1. **执行顺序能否提前确定？** 能（如"先研究、再写、再评审"）→ **Workflow**。
> 2. 顺序取决于用户请求时，再问：**主 agent 是否需要保持控制权？**
>    - 需要编排者协调多个专家并综合结果 → **Agent as Tool**
>    - 请求明确属于某一个专家、应由它全盘接手 → **Transfer**
>
> 一句话口诀：**可预测流水线用 Workflow，需要"委派并保持控制"的协调者用 Agent as Tool，想把用户路由给正确专家用 Transfer。**

> [!note] 一个易错点
> Workflow 中**上下文是否共享也是开发者选的**（可顺序传同一 context，也可给每个 agent 新建 context 做隔离）；而"由 LLM 决定转移"的模式则**按 context 处理方式**分成 Transfer（共享）与 Agent as Tool（隔离）。

#### 9.3 Agent workflow: Defining order in code（p322）

**三种 workflow 原语与适用场景**：

| 原语 | 行为 | 适用场景 |
|---|---|---|
| **Sequential** | 按顺序执行 agent，把上下文从前一个传到下一个 | 任务有自然的逐步推进关系（研究 → 写作 → 评审） |
| **Parallel** | 多个 agent 在同一输入上**同时**运行 | 需要多个独立视角/分析，如同时做安全、性能、可读性检查 |
| **Loop** | 重复执行直到满足条件 | 输出质量可通过迭代提升，如写作 + 评审循环 |

> [!tip] 为什么先讲 Workflow
> 它是三者中最简单、最可预测的：执行顺序由开发者控制 → **行为确定、易调试**，是引入 LLM 驱动路由之前的自然起点。

##### 9.3.1 Workflow design principles（p322）

> [!warning] 反模式：用 for 循环顺序调用
> 最简单写法是在 `for` 循环里依次调用 agent，但这样**难以组合** —— 无法嵌套（把 Parallel 放进 Sequential，或把 Sequential 放进 Loop）。

**解法：让 workflow 本身表现得像 agent** —— 所有 workflow **继承 `Agent` 并实现同样的 `run()` 方法**，于是 agent 与 workflow 可以自由组合。

##### 9.3.2 Sequential: Step-by-step execution（p324）

> [!info] 建议复习原书图表：第 324 页 - 图 9.3（Sequential Workflow: Same context passed through agents one at a time）
> 一句话概括：**同一个 context 像流水线一样依次穿过各个 agent**，每个 agent 自然接着上一个的工作往下做。

**三个实现要点**：

1. **只有第一个 agent 接收 `user_input`** —— 后续 agent 的 context 里已经有用户输入，再传一次会重复。
2. **每个 agent 执行前重置 `final_result` 与 `current_step`** —— 防止上一个 agent 的终止状态影响下一个。
3. **从每个 agent 的结果里取出 context 传给下一个**。

##### 9.3.3 Parallel: Concurrent execution（p326）

**典型用例**：评估商业创意时同时要乐观/悲观/现实三种视角；评审代码时**并行**跑安全、性能、可读性检查；写报告时多个 agent 并发研究不同子主题。判据是**任务彼此独立，且合并多种分析能产生更丰富的结果**。

> [!info] 建议复习原书图表：第 327 页 - 图 9.4（Parallel Workflow: Same input distributed to multiple agents with results merged）
> 一句话概括：**同一份输入分发给多个 agent 并发执行，再把结果合并**；实现上最棘手的是合并环节。

**合并结果时的三个注意事项（p327）**：

1. **防止重复的 user event** —— 同一个 `user_input` 发给所有 agent，每个 agent 的 context 里都会加一条相同的 user message，合并时必须去重。
2. **保留已有 context** —— Parallel 嵌在 Sequential 里时，前一阶段的 event 已在 context 中，必须保留，只追加新生成的。
3. **区分每个 agent 的结果** —— 用 event 的 **`author` 字段**标识是哪个 agent 产生的。

##### 9.3.4 Loop: Iterative execution（p330）

**适用场景判据**：**输出质量可度量**（有分数、通过/失败标准、关键词是否出现）且**迭代能改进结果**。

| 典型例子 | 循环内容 |
|---|---|
| 写作 | writer 起草 → reviewer 反馈 → 重写，直到质量达标 |
| 代码 | 生成器产出代码 → tester 跑测试，直到全部通过 |
| 翻译 | 翻译 → 审校检查准确度，直到符合标准 |

> [!info] 建议复习原书图表：第 330 页 - 图 9.5（Loop Workflow: Iterative execution with writer and reviewer until quality threshold is reached）
> 一句话概括：**writer 与 reviewer 反复迭代，直到质量分数越过阈值**。

**实现关键**：**停止条件 `stop_condition`** —— 接收当前结果与迭代次数，返回是否终止；同时设 **`max_iterations`** 防死循环。

> [!warning] 与 Sequential 的一处差别
> 同样"只有第一个 agent 收 `user_input`"，但 Loop 里 **"第一个 agent"在整个 workflow 中只出现一次** —— 只有**第一次迭代的第一个 agent** 收 `user_input`，之后全部继承 context。

##### 9.3.5 Composing workflows（p334）

**因为三种 workflow 都继承 `Agent`、实现同样的 `run()` 接口，所以可以任意嵌套**。

```python
workflow = SequentialWorkflow(
    agents=[
        researcher,
        ParallelWorkflow(agents=[optimist, pessimist, realist]),
        LoopWorkflow(
            agents=[writer, reviewer],
            stop_condition=quality_reached,
            max_iterations=3,
        ),
        editor,
    ]
)
result = await workflow.run("Write an AI market analysis report")
```

> [!abstract] Workflow 模式的总体特征
> 执行流程**在代码中显式定义** → 可预测；顺序由开发者设定 → 易调试；**每次执行都走同一条流程**。context 在整个 pipeline 中自然流动，每个阶段都能引用前一阶段的成果。

#### 9.4 Agent as Tool: Calling agents as tools（p335）

**动机**：Workflow 在顺序已知时很强，但有些请求需要**动态路由** —— 需要哪些专家取决于用户问什么。

| 用户请求 | 需要的专家 |
|---|---|
| "Tell me about AI trends" | 只需 research |
| "Calculate the average of this data" | 只需代码执行 |
| "Analyze the latest AI papers and visualize keyword frequency" | **research + 代码执行都要** |

**最自然的解法：把 agent 做成工具**。LLM 本来就会判断"何时调用"工具 —— 需要 `web_search` 就调 `web_search`，需要 `calculator` 就调 `calculator`；把 agent 注册成工具后，LLM 自己就能决定"何时需要哪个专家"。

##### 9.4.1 Making agents into tools（p335）

> [!abstract] 为什么可行
> **从 LLM 视角看，工具就是：有 name、有 description、有 parameters，调用后返回结果。** 无论背后是 `web_search`、`calculator` 还是**另一个 agent**，结构完全相同 —— LLM **不需要知道 researcher 是 agent 还是普通函数**，它只在需要时调用它。

> [!info] 建议复习原书图表：第 336 页 - 图 9.6（Orchestrator Agent: Regular tools and agent tools in the same tool list）
> 一句话概括：编排者 agent 的工具清单里**普通工具与 agent 工具混排**，对 LLM 而言二者无差别。

```json
{
  "tools": [
    {"name": "web_search", "description": "Search the web", ...},
    {"name": "calculator", "description": "Calculate expressions", ...},
    {"name": "researcher", "description": "Research a topic", ...},
    {"name": "coder", "description": "Write and execute code", ...}
  ]
}
```

##### 9.4.2 Implementing AgentTool（p336）

**`AgentTool` = 用 `BaseTool` 接口包装 `Agent` 的适配器**，因此可**与普通工具混用**。两个核心部分：

- `__init__`：把 agent 的 name / description 转成 tool definition；
- `execute`：接收输入 → 跑 agent → **只返回结果**。

##### 9.4.3 Context isolation（p339）

**与 Workflow 模式最大的差别就是上下文的共享方式**：

- **Sequential Workflow**：所有 agent 共享同一个 context —— A 的搜索结果、B 的分析过程、C 的推理**全部累积在 context 里**，每个 agent 都能详细看到前面的人做了什么。
- **Agent as Tool**：子 agent 在隔离环境运行 —— orchestrator 只说"去做研究"，但**不知道 researcher 做了几次搜索、访问了哪些站点**，只拿回最终结果。

> [!info] 建议复习原书图表：第 340 页 - 图 9.7（Sequential Workflow: All processes accumulate in a shared context）
> 一句话概括：**共享 context 里所有中间过程层层累积**，可见性强但 token 增长快。

> [!info] 建议复习原书图表：第 341 页 - 图 9.8（Agent as Tool: Child agent runs in an isolated environment and returns only the final result）
> 一句话概括：**子 agent 在隔离环境里跑完，只把最终结果交回父 agent**，中间步骤不进入父 context。

**隔离的三点优势**（原文列举）：

1. **抽象（Abstraction）** —— orchestrator 只需要"研究结果"；中间做了多少次搜索、访问了哪些 URL 与它无关。**就像调用函数不必知道函数内部实现**。
2. **上下文效率（Context efficiency）** —— 即使子 agent 内部走了 10 次工具调用和 5 步推理，**加到父 context 里的也只有最终结果那一行**，省下大量 [[上下文窗口]] 空间。
3. **独立性（Independence）** —— 子 agent 用了什么工具、是否失败，**不会直接影响父 agent**。无论 researcher 内部怎么折腾，从 orchestrator 视角只关心结果。

> [!warning] 实现上的关键一行
> `execute` 方法**接收父 agent 的 context，但不把它传给子 agent**，而是只传 request 字符串，子 agent 在**全新的 context** 中运行 —— 这一行就是 context isolation 的全部实现。

> [!warning] 隔离的代价
> 1. **调试时需要单独查看**才能知道子 agent 内部发生了什么。
> 2. **需要共享中间状态时，Workflow 更合适** —— 这是选型时的重要反例条件。

##### 9.4.4 Practical example: Researcher and coder collaboration（p342）

**任务**：*"Research the latest AI agent frameworks and write a Python script that compares their GitHub stars."*

**分工**：orchestrator 把研究任务委派给 researcher（用 web 搜索找框架与细节），把编码任务委派给 coder（写并执行 Python 脚本做对比），然后**把两个结果合成一份连贯的回复**。

#### 9.5 Agent transfer pattern（p344）

> [!abstract] 一句话区别
> Agent as Tool 是主 agent "调用"专家、**控制权始终在 orchestrator**；Transfer 是**控制权本身被交出去** —— 就像客服说"我帮您转接技术支持"，**之前的对话原样保留，但换成另一个人来回应**。

##### 9.5.1 Differences between agent as tool and transfer（p344）

**客服场景对照（原文）**：Agent as Tool 下，综合客服处理所有咨询，遇到技术问题**内部请教技术专家再把答案转述给客户** —— 客户视角始终在同一个人对话；Transfer 下，**客户被直接转接给技术专家**，此后由专家直接对话，且**专家知道之前聊了什么**。

**三个关键差别**：

| # | 维度 | Agent as Tool | Transfer |
|---|---|---|---|
| 1 | **控制权位置** | 主 agent 始终保持控制 | 控制权**完全交给**另一个 agent |
| 2 | **上下文共享方式** | 子 agent 在隔离环境运行，隐藏中间过程 | **继承同一个 context**，保持之前的对话 |
| 3 | **对话连续性** | 只返回结果，后续追问由**主 agent** 回答 | 被转移的 agent **接管对话**，直接回答追问 |

```
[Agent as Tool]
Customer: "I can't connect to the server"
General Agent: (checks with tech team) "Please check your network settings"
Customer: "How do I do that?"
General Agent: (checks with tech team again) "Go to Settings > Network..."

[Transfer]
Customer: "I can't connect to the server"
General Agent: "I'll connect you to technical support"
Tech Expert: "Let me check your network settings. What error are you seeing?"
Customer: "It says connection timed out"
Tech Expert: "Please check your firewall settings..."
```

> [!info] 建议复习原书图表：第 346 页 - 图 9.9（Context handling comparison）
> 一句话概括：**Agent as Tool 隔离子 agent 并只回传摘要结果；Transfer 交出控制权并共享 context。**

##### 9.5.2 Transfer is also a tool（p346）

**核心思路极其简单：把"转移"做成一个工具。** 当 agent 判断需要别的专家时，就调用 `transfer_to_agent` 工具。

> [!tip] 为什么这样设计
> **直接复用现有工具系统，不引入新机制** —— 只是多了一个叫 `transfer_to_agent` 的工具。从 LLM 视角看，它与任何其他工具没有区别。

> [!info] 建议复习原书图表：第 347 页 - 图 9.10（Transfer pattern flow）
> 一句话概括：**Router agent 调用 transfer 工具把控制权交给 Math Agent，后者继承完整的同一份 context。**

**要落地的四件事**：

1. **Agent tree composition** —— 定义谁可以转移给谁
2. **Transfer tool creation** —— 动态创建 `transfer_to_agent` 工具
3. **Transfer detection and execution** —— 工具被调用时真正交出控制权
4. **Context preservation** —— 转移后保证之前的对话继续

##### 9.5.3 Agent tree（p348）

**端到端流程（原文描述）**：Router 收到用户请求 → 检查注册的 sub-agents，调用 `transfer_to_agent` 挑选最合适的专家 → **控制权交给该专家，专家继承完整对话 context** → 专家处理到完成并写入结果。若专家处理不了后续请求，**可以再转回 router 或转给兄弟 agent**。**Agent tree 定义了哪些转移是允许的。**

**扩展 `ExecutionContext`**：新增两个字段。

```python
@dataclass
class ExecutionContext:
    ...
    # Multi-agent fields
    transfer_to: Optional[str] = None
    transfer_tools: Dict[str, "FunctionTool"] = field(default_factory=dict)
```

| 字段 | 作用 |
|---|---|
| `transfer_to` | 存目标 agent 名字。`transfer_to_agent` 被调用时写入，`run()` 检测它并执行真正的转移 |
| `transfer_tools` | **按 agent 名为 key 缓存各 agent 的 transfer 工具**（每个 agent 的转移目标不同，所以各自一份） |

**`Agent` 类新增三样东西（p349）**：

1. `sub_agents` —— 本 agent 管理的子 agent 列表
2. `parent` —— 管理本 agent 的父 agent，**设置 `sub_agents` 时自动赋值**
3. `description` —— 描述本 agent 做什么，**其他 agent 判断是否转移时参考它**

##### Listing 9.13 Agent tree search by name（p354）

```python
def _find_agent(self, name: str) -> Optional["Agent"]:
    """Search by name in the agent tree."""
    # Find root
    root = self
    while root.parent:
        root = root.parent
    # Search entire tree from root
    return root._find_in_subtree(name)

def _find_in_subtree(self, name: str) -> Optional["Agent"]:
    """Search in current agent and subtree."""
    if self.name == name:
        return self
    for sub in self.sub_agents:
        if found := sub._find_in_subtree(name):
            return found
    return None
```

##### 9.5.3 Agent tree —— 两条硬约束与转移目标（p349-352）

**Agent tree 的两条硬约束**：

| 约束 | 原因 |
|---|---|
| 同一棵树内**名字不能重复** | transfer 工具收到的是名字（`transfer_to_agent("math")`），靠名字找 agent；重名就无法定位 |
| **一个 agent 只能有一个 parent** | 要维持树结构。若同一 agent 在多处被注册为 `sub_agents`，就无法判断谁是真正的父节点 |

```python
# Listing 9.10 Agent class: Transfer attributes
class Agent:
    def __init__(
        # ... existing parameters ...
        # Multi-agent
        sub_agents: Optional[List["Agent"]] = None,
        disallow_transfer_to_peers: bool = False,
    ):
        self.disallow_transfer_to_peers = disallow_transfer_to_peers
        # Compose agent tree
        self.sub_agents = sub_agents or []
        self.parent: Optional["Agent"] = None
        # Validate and set parent for sub_agents
        self._validate_and_set_sub_agents()
```

```python
# Listing 9.11 Agent tree validation: Name and parent
def _validate_and_set_sub_agents(self) -> None:
    """Validate name and parent duplicates in sub_agents and set parent."""
    seen_names = set()
    for sub in self.sub_agents:
        # Check for name duplicates
        if sub.name in seen_names:
            raise ValueError(f"Duplicate sub-agent name: '{sub.name}'")
        seen_names.add(sub.name)
        # Check for parent duplicates
        if sub.parent is not None:
            raise ValueError(
                f"Agent '{sub.name}' already has parent '{sub.parent.name}'"
            )
        sub.parent = self
```

> [!tip] 校验放在构造函数里
> 树结构在**组装时**（`__init__`）就校验，而不是等到 transfer 发生时 —— **fail fast**，配置错误立刻暴露。

**DETERMINING TRANSFER TARGETS —— `_get_transfer_targets()` 返回三类目标**：

| 类别 | 说明 | 条件 |
|---|---|---|
| 1. **Child agents** | 父 agent 可以把工作下派给 sub-agents | 总是包含 |
| 2. **Parent agent** | sub-agent 完成工作或处理不了时可以**回到父节点** | 有 parent 时 |
| 3. **Sibling agents** | 同一父节点下的 agent 之间可直接转移 | **`disallow_transfer_to_peers=True` 时禁用** |

```python
# Listing 9.12 Transfer targets retrieval
def _get_transfer_targets(self) -> List["Agent"]:
    """List of targets the current agent can transfer to."""
    targets = []
    # 1. Children
    targets.extend(self.sub_agents)
    # 2. Parent and siblings
    if self.parent:
        targets.append(self.parent)
        # 3. Siblings (optional)
        if not self.disallow_transfer_to_peers:
            for sibling in self.parent.sub_agents:
                if sibling.name != self.name:
                    targets.append(sibling)
    return targets
```

**验证（p352）**：

```python
math_agent = Agent(
    model=llm,
    name="math",
    description="Math calculation specialist",
    instructions="Performs mathematical calculations.",
    tools=[calculate],
)
search_agent = Agent(
    model=llm,
    name="search", 
    description="Information search specialist",
    instructions="Searches for information on the web.",
    tools=[web_search],
)
router = Agent(
    model=llm,
    name="router",
    description="Routes user requests to appropriate specialists",
    instructions="Analyze requests and route to the appropriate specialist.",
    sub_agents=[math_agent, search_agent],
)
math_agent._get_transfer_targets()   # router, search_agent
math_agent = Agent(
    name="math",
    disallow_transfer_to_peers=True
)
math_agent._get_transfer_targets()   # router
```

> [!abstract] Transfer pattern 的威力（p353）
> **只需改 `sub_agents` 配置和可选目标范围（如 `disallow_transfer_to_peers`），就能造出各种多 agent 结构**：
>
> | 结构 | 何时用 |
> |---|---|
> | **Supervisory（监督式）** | 单个 router 能处理所有路由决策时。**最简单，适用于大多数用例** |
> | **Hierarchical（层级式）** | 任务拆成多层委派时，如项目经理 → 团队负责人 → 各专家 |
> | **Network（网络式）** | agent 需要**互相直接调用**时，如测试员与开发者来回迭代的调试工作流 |

> [!info] 建议复习原书图表：第 353 页 - 图 9.11 Agent tree structures
> 三种结构对照：Supervisory（单 router）、Hierarchical（多层委派）、Network（peer-to-peer 互转）。核心结论：**结构是配置出来的，不是代码写出来的。**

**按名字查找 agent（Listing 9.13，p353）**：搜索必须**覆盖整棵树** —— 无论当前 agent 在树的哪里，只给一个名字就要能找到。做法：先沿 `parent` **上溯到 root**，再从 root **递归**搜索整棵树。

##### 9.5.4 Implementing the transfer tool（p354-356）

`create_transfer_tool(target_agents)` 接收可转移 agent 列表，造出 `transfer_to_agent` 工具。**三个关键设计**：

1. **工具 description 里列出可转移 agent 及其角色** —— 帮 LLM 决定转给谁
2. **给 `agent_name` 参数加 `enum` 约束** —— **强制 LLM 只能选合法的 agent 名**
3. **它不执行真正的转移，只把目标写进 `context.transfer_to`** —— 真正的转移在 `run()` 里处理

```python
# Listing 9.14 Transfer tool creation
def create_transfer_tool(target_agents: List["Agent"]) -> FunctionTool:
    """Create transfer tool from list of transferable agents."""
    # Compose agent info
    target_names = [agent.name for agent in target_agents]
    agent_descriptions = []
    for agent in target_agents:
        desc = agent.description or agent.instructions[:100].replace('\n', ' ')
        if len(desc) > 100:
            desc = desc[:100] + "..."
        agent_descriptions.append(f"  - {agent.name}: {desc}")
    agent_info = "\n".join(agent_descriptions)

    @tool(
        name="transfer_to_agent",
        description=f"""Transfers work to another agent.
    Use this tool when the current question belongs to another agent's specialty.
    Available agents:
    {agent_info}
    """
    )
    def transfer_to_agent(context: ExecutionContext, agent_name: str) -> str:
        """Agent transfer tool."""
        if agent_name not in target_names:
            return f"Error: '{agent_name}' is not valid. Available: {target_names}"
        # Only apply first transfer request
        if context.transfer_to is None:
            context.transfer_to = agent_name
            return f"Transferring to {agent_name}..."
        else:
            return f"Transfer already requested to {context.transfer_to}"

    # Add enum constraint
    transfer_to_agent.tool_definition["parameters"]["properties"]["agent_name"]["enum"] = target_names
    return transfer_to_agent
```

生成的 tool definition：

```json
{
  "name": "transfer_to_agent",
  "description": "Transfers work to another agent...",
  "parameters": {
    "type": "object",
    "properties": {
      "agent_name": {
        "type": "string",
        "enum": ["math", "search"]
      }
    },
    "required": ["agent_name"]
  }
}
```

> [!abstract] 三个设计点各自解决的问题
> | 设计 | 解决什么 |
> |---|---|
> | description 里带 agent 角色说明 | LLM **没有** agent 能力的信息就无从判断该转给谁 —— 这些信息必须进 prompt |
> | `enum` 约束 | 把"选一个合法名字"从**生成任务**变成**选择任务**，从 schema 层面杜绝幻觉名字 |
> | **只写 `context.transfer_to`，不真转移** | 转移会切换执行主体，**不能在工具执行中途进行**；工具只"登记意图"，由 `run()` 在安全时机统一处理 |
>
> 另外注意 **"Only apply first transfer request"**：一次响应里 LLM 可能请求多次转移，**只认第一个**，避免歧义。

##### 9.5.5 Implementing agent transfer（p356-357）

四个环节依次落地：**注册 transfer 工具 → 放进 LLM 请求 → 执行它 → 检测转移**。

**① REGISTERING THE TRANSFER TOOL（Listing 9.15）** —— 在 `run()` 开头：算当前 agent 的转移目标 → 造 `transfer_to_agent` → 存进 `context.transfer_tools`；**已注册则跳过**。

```python
async def run(
    self,
    user_input: Optional[str] = None,
    context: Optional[ExecutionContext] = None,
    verbose: bool = False,
) -> AgentResult:
    context = context or ExecutionContext()
    # Register transfer tool (if not already)
    if self.name not in context.transfer_tools:
        targets = self._get_transfer_targets()
        if targets:
            from .transfer import create_transfer_tool
            context.transfer_tools[self.name] = create_transfer_tool(targets)
    # ... rest of execution logic ...
```

**② INCLUDING THE TRANSFER TOOL IN THE LLM REQUEST（Listing 9.16）**

```python
async def _prepare_llm_request(self, context: ExecutionContext) -> LlmRequest:
    # Existing tool list
    llm_tools = [t for t in self.tools if t.tool_definition is not None]
    # Add transfer tool
    if self.name in context.transfer_tools:
        llm_tools.append(context.transfer_tools[self.name])
    # ... create LlmRequest ...
```

> [!note] `context.transfer_tools` 按 **agent 名字**为 key
> 因为**每个 agent 的可转移目标不同**，所以各自一份工具实例。这解释了 Ch9.5.3 里 `transfer_tools: Dict[str, FunctionTool]` 的设计。

**③ EXECUTING THE TRANSFER TOOL**：LLM 调用 `transfer_to_agent` 时，要在 `act()` 里执行 —— 找工具时把 transfer 工具**加进 `tools_dict`**。

```python
# Listing 9.17 Adding transfer tool to act()
async def act(
    self,
    context: ExecutionContext,
    tool_calls: List[ToolCall],
) -> List[ToolResult]:
    tools_dict = {tool.name: tool for tool in self.tools}
    # Include transfer tool
    if self.name in context.transfer_tools:
        transfer_tool = context.transfer_tools[self.name]
        tools_dict[transfer_tool.name] = transfer_tool
    # ... tool execution logic ...
```

**④ DETECTING AND EXECUTING TRANSFER（Listing 9.18，p358）**

transfer 工具执行后，目标 agent 名字被写进 `context.transfer_to` —— **真正的转移还没发生**。回到 `run()` 的执行循环里检测并处理：

```python
# Execution loop inside run()
while not context.final_result and context.current_step < self.max_steps:
    await self.step(context)
    # Check for transfer
    if context.transfer_to:
        next_agent = self._find_agent(context.transfer_to)
        context.transfer_to = None  # Reset flag
        if next_agent:
            # Delegate (pass only context, no user_input)
            await next_agent.run(None, context, verbose)
            break  # Exit current agent's loop
    # Check for final response
```

| 步骤 | 说明 |
|---|---|
| `self._find_agent(context.transfer_to)` | 按名字在整棵 agent 树里找目标 |
| `context.transfer_to = None` | **立刻重置标志**，防止重复触发 |
| `next_agent.run(None, context, verbose)` | **只传 context，不传 user_input** —— 上下文已经在 context 里了 |
| `break` | **退出当前 agent 的执行循环** |

> [!abstract] 为什么必须 `break`（p359）
> 转移发生后当前 agent **无事可做** —— 被转移的 agent 接管工作、把结果留在 context 里。最终结果存在 `context.final_result`，由 `run()` 末尾统一返回。
> **关键是"同一份 context"被一路传下去** —— 这正是 Transfer 与 Agent-as-Tool 的根本差别（后者是 context isolation，见 9.4.3）。

#### 9.6 A2A: Collaborating across networks（p359）

**前面所有多 agent 系统都在同一进程内**：无论 Workflow、AgentTool 还是 Transfer，**所有 agent 对象必须存在于同一份 codebase 里**。

但实践中会遇到：

| 场景 | 说明 |
|---|---|
| 想复用别的团队已经在运维的 agent | 拿不到对方代码 |
| 安全要求某些 agent 必须跑在**独立服务器**上 | 不能同进程 |
| 需要对接**合作伙伴**提供的 agent 服务 | 跨组织 |
| agent 用**不同语言/框架**开发 | 无法直接 import |

→ **无法直接 import agent 对象，需要一套标准化的网络通信方式。[[A2A]]（Agent-to-Agent）协议正是解决这个问题**：只要遵循 A2A，agent 之间**无论语言与框架**都能协作。

> [!note] A2A（p359）
> **Google 提出的开放协议**，定义用不同框架和语言构建的 agent 如何**基于标准化 HTTP 通信**在网络上互相发现与协作。
> **本书此处的代码不是完整可运行实现，而是帮助理解概念的例子**；实际实现应遵循 A2A 库的详细规范（官方文档 https://a2a-protocol.org/latest/）。

##### 9.6.1 The core of A2A: Agent card and task request/response（p359-361）

A2A 是 **HTTP 的 client-server 模型**：**暴露** agent 的一方是 server，**调用**远程 agent 的一方是 client。通信围绕两件事：**Agent Card**（agent 信息）与 **task request/response**。

> [!info] 建议复习原书图表：第 360 页 - 图 9.12 A2A client-server model
> Client 查询 Agent Card 并发送 task request；Server 提供 agent 信息并执行任务。

**AGENT CARD: THE AGENT'S BUSINESS CARD（p360）**

一份 JSON 文档，是 agent 的"自我介绍"。Server 把它放在 **`/.well-known/agent.json`** 路径下。Client 用这些信息了解"这是个什么 agent"以及"往哪里发请求"。

```python
from a2a.types import AgentCard, AgentCapabilities

agent_card = AgentCard(
    name="math_expert",
    description="Specializes in mathematical calculations and equation solving",
    url="http://localhost:9999/",        # Address to receive requests
    version="1.0.0",
    capabilities=AgentCapabilities(streaming=True),
)
```

| 字段 | 作用 |
|---|---|
| `name` | agent 标识符 |
| `description` | 说明 agent 做什么 —— **供 LLM 做路由决策**（与 9.5.4 里 transfer 工具 description 中列 name+description 是**同一目的**） |
| `url` | client 应该往哪里发请求 |
| `capabilities` | 支持的特性，如 streaming |

> [!note] 原书交叉引用有误（p361）
> 原文写 "Remember when we created the `transfer_to_agent` tool in **section 9.4**" —— 但该工具实际是在 **9.5.4** 创建的。**章节号引用错误。**

> [!abstract] 归根结底 A2A 就是 HTTP 通信（p361）
> Server：提供 Agent Card + 处理 task request。Client：查询 agent card + 发送 task request。**就这些。** A2A 标准化的只是这些请求与响应的格式。

##### 9.6.2 Server: Exposing an agent to the network（p361-363）

只要实现两件事：

1. **提供 agent card**：在 `/.well-known/agent.json` 返回 agent 信息
2. **处理 task requests**：接收请求 → 跑 agent → 返回响应

**AGENTEXECUTOR: THE CORE TASK REQUEST HANDLER（p361-362）**

`AgentExecutor` 是**适配器**：接收 A2A 格式的请求 → 跑我们的 agent → 以 A2A 格式返回结果。核心是 `execute` 方法：**从 A2A 的 `RequestContext` 里抽出用户输入 → 调 `Agent.run()` → 转成 A2A 格式返回**。它是 **A2A 协议与我们的 agent 之间的翻译层**。

```python
from a2a.server.agent_execution import AgentExecutor, RequestContext
from a2a.server.events import EventQueue
from a2a.utils import new_agent_text_message

class MathAgentExecutor(AgentExecutor):
    """Adapter connecting A2A requests to our Agent."""
    def __init__(self, agent: Agent):
        self.agent = agent

    async def execute(
        self,
        context: RequestContext,  # A2A-formatted input
        event_queue: EventQueue,
    ) -> None:
        # 1. Extract user input from A2A format
        user_input = context.get_user_input()
        # 2. Run our Agent
        result = await self.agent.run(user_input)
        # 3. Convert result to A2A format and respond
        await event_queue.enqueue_event(
            new_agent_text_message(result.output)
        )
```

**RUNNING THE SERVER（p362-363）**：把 agent card 与 AgentExecutor 组合起来即可。**关键是 `agent_card`（agent 信息）与 `agent_executor`（请求处理器）两样**，其余（HTTP endpoint 配置、请求路由）由 A2A 库包办。

```python
import uvicorn
from a2a.server.apps import A2AStarletteApplication
from a2a.server.request_handlers import DefaultRequestHandler
from a2a.server.tasks import InMemoryTaskStore

# Key 1: Define Agent Card
agent_card = AgentCard(
    name="math_expert",
    description="Specializes in mathematical calculations and equation solving",
    url="http://localhost:9999/",
    version="1.0.0",
    capabilities=AgentCapabilities(streaming=True),
)
# Key 2: Request handler (AgentExecutor)
request_handler = DefaultRequestHandler(
    agent_executor=MathAgentExecutor(math_agent),
    task_store=InMemoryTaskStore(),
)
# Create and run A2A server (handled by library)
server = A2AStarletteApplication(
    agent_card=agent_card,
    http_handler=request_handler,
)
uvicorn.run(server.build(), host="0.0.0.0", port=9999)
```

启动后：`http://localhost:9999/.well-known/agent.json` 可查 agent card；发往该 URL 的 task request 由 `MathAgentExecutor` 处理。

##### 9.6.3 Client: Calling remote agents（p363-366）

**REMOTEAGENT: USING REMOTE AGENTS LIKE LOCAL ONES（p363-365）**

`RemoteAgent` **把 HTTP 通信藏在 agent 接口背后**：初始化时查 agent card 设置 `name`/`description`；调 `run()` 时向远程 server 发 task request。**从调用方视角完全无法区分它与本地 agent。**

```python
import httpx

class RemoteAgent(Agent):
    """Wraps a remote A2A agent to be used like a local Agent."""
    def __init__(self, base_url: str):
        self.base_url = base_url
        self._agent_card = None
        # Load Agent Card information during initialization
        self._load_agent_info()

    def _load_agent_info(self):
        """Query Agent Card and set metadata."""
        with httpx.Client() as client:
            response = client.get(
                f"{self.base_url}/.well-known/agent.json"
            )
            self._agent_card = response.json()
        # Extract metadata from Agent Card
        self.name = self._agent_card["name"]
        self.description = self._agent_card["description"]

    async def run(
        self,
        user_input: str,
        context: ExecutionContext = None,
        verbose: bool = False,
    ) -> AgentResult:
        # Send task request to remote agent
        async with httpx.AsyncClient() as client:
            response = await client.post(
                self._agent_card["url"],
                json={"input": user_input},
            )
        # Process response
        result = response.json()
        output = result.get("output", "")
        return AgentResult(output=output, context=context)
```

> [!tip] `__init__` 里就 `_load_agent_info()` 的原因（p364）
> 保证 `RemoteAgent` 被注册进 `sub_agents` 或被 `AgentTool` 包装时，**`name` 和 `description` 已经就绪** —— 否则 Transfer 的目标列表、工具 description 都会缺内容。

**INTEGRATING WITH EXISTING PATTERNS（p366）**

因为 `RemoteAgent` **继承自 `Agent`**，可以直接套用前面学过的 `AgentTool` 与 `Transfer` 两种模式：

```python
# Transfer approach: Register in sub_agents to enable transfers
router = Agent(
    name="router",
    sub_agents=[
        local_search_agent,
        RemoteAgent(base_url="http://partner.com"),  # Remote agent
    ],
)
# Agent as Tool approach: Call like a tool
orchestrator = Agent(
    tools=[
        search_web,
        AgentTool(RemoteAgent(base_url="http://math-service.internal")),
    ],
)
```

> [!abstract] A2A 的核心价值（p366）
> **无论本地还是远程，使用 agent 的方式完全相同。** 即使跨网络边界、跨语言与框架，都能用同一套模式组合 agent。A2A 还包含面向网络环境的各种特性（streaming、异步任务处理等）。

> [!warning] 跨网络部署的安全是硬 requirement（p366）
> 必须考虑：
> - **agent 之间的认证**（API key / OAuth token，验证调用方是否被授权）
> - **通信加密**（所有 agent 间流量走 **HTTPS/TLS**）
> - **访问控制**（定义哪些 agent 可以请求哪些操作）
>
> A2A 规范内置了认证方案与推送通知安全支持。**务必把 agent 间通信当作任何公开 API 一样严格对待。**

#### 9.7 Summary（p367-368）

> [!abstract] 第 9 章核心结论清单
> 1. **单 agent 的局限**：职责变多 → system prompt 变长、工具变多 → LLM 更难聚焦，导致困惑与错误的工具选择。
> 2. **多 agent 的解法**：每个 agent 一个专职角色 + 聚焦的 prompt + 专用工具；收益是**职责分离、专业化、可复用、可扩展**。
> 3. **三种协作模式**由两个维度区分：**谁决定下一个 agent（开发者 or LLM）** + **上下文共享还是隔离**。
> 4. **Workflow**：开发者用代码定义执行顺序；让 workflow 继承 `Agent`，就能自由组合 Sequential / Parallel / Loop。Sequential 逐级传 context；Parallel 并发执行并合并结果；Loop 重复到满足停止条件。
> 5. **Agent as Tool**：用 `AgentTool` 以 `BaseTool` 接口包装 agent；orchestrator 像调函数一样调专家，**只拿最终结果、中间过程被隐藏**，换来抽象性与上下文效率。
> 6. **Transfer**：LLM 通过调用 `transfer_to_agent` 工具决定由谁接手；与 Agent as Tool 不同，**控制权完全交出、上下文共享**，被转移的 agent 直接继续对话。
> 7. **Agent tree** 通过 `sub_agents` 与 `parent` 引用定义转移关系：可转向**子、父、以及（可选）兄弟**，且**全树名字必须唯一**。
> 8. **A2A（Agent-to-Agent）协议**让 agent 跨网络边界协作：服务端用 **Agent Card** 暴露 agent 并处理任务请求，客户端用 `RemoteAgent` 以**与本地 agent 相同的接口**调用远端 agent。
> 9. **三种模式并不互斥**：真实系统常组合使用 —— Workflow 定骨架、Agent as Tool 做专家咨询、Transfer 做领域路由，再用 A2A 做跨系统集成。

> [!question] 第 9 章自测
> 1. 单 agent 承担多角色为什么会退化？两条机制分别是什么？
> 2. 多 agent 系统的四点收益是什么？
> 3. 表 9.1 里三种模式在"顺序决策者 / 上下文 / 最佳场景"三个维度上分别是什么？
> 4. 选型决策树怎么写？什么情况下该用 Workflow / Agent as Tool / Transfer？
> 5. Agent as Tool 与 Transfer 在**控制权**上的差别是什么？用客服场景说明。
> 6. 为什么 workflow 要继承 `Agent`？不这么做会失去什么能力？
> 7. SequentialWorkflow 的三个实现要点是什么？为什么要重置 `final_result` 与 `current_step`？
> 8. ParallelWorkflow 合并结果时有哪三个注意事项？`existing_event_count` 与 `seen_user_event` 各自解决什么？
> 9. LoopWorkflow 的 `stop_condition` 签名是什么？为什么必须有 `max_iterations`？
> 10. `AgentTool` 的默认入参是什么？什么时候要传 `input_schema`？
> 11. Context isolation 的三点优势与两点代价是什么？
> 12. Agent tree 的两条约束是什么？转移目标有哪三类？`disallow_transfer_to_peers` 影响哪一类？
> 13. `create_transfer_tool` 的三个关键设计分别解决什么问题？为什么它"只登记不执行"？
> 14. A2A 的 Agent Card 暴露在哪个路径？包含哪些关键字段？
> 15. `RemoteAgent` 为什么要在 `__init__` 里就拉 Agent Card？

### 第 10 章 Evaluating agents（p368）

> [!tip] 本章定位
> **本章覆盖**：为什么 agent 评测必须自动化 / 自动化评测的具体步骤 / 如何在实践中让自动化评测发挥作用。
>
> 一句话主线：**agent 的自主性越强，失败的代价就从"小 bug"变成"真实世界的损失"；而自主性也让可能路径爆炸式增长 —— 所以评测必须自动化，但"什么叫好"本身又最难定义。**

> [!warning] 为什么必须评测（原文给出的现实后果清单）
> agent 不只是"建议一个答案"，而是**自己决定**查什么信息、用哪些工具、按什么顺序执行、何时停止。一个小失误可能级联成真实成本与风险：**付款、采购、权限变更、对外沟通**。

**为什么 agent 评测特别难（两条）**：

1. **要评的空间太大** —— 输出不是一次操作的结果，而是**多步推理与动作交织、累积**形成的链条。只看最终输出，**无法区分"侥幸答对"与"靠稳定推理答对"**；必须检查中间推理、工具选择、动作决策。自主性越高，可能路径越多，**失败点与评测维度呈指数增长**。不自动化，评测就会成为阻塞开发与改进的瓶颈。
2. **"好表现"本身就难定义** —— 有明确 ground truth 的任务（如水果分类）相对简单；**开放式任务（写作、解题）的第一道难关是先立 rubric**：什么算成功、按什么标准判质量。

> [!info] 建议复习原书图表：第 369 页 - 图 10.1（An overview of chapter 10）
> 一句话概括：本章路径 = **观察（observability）→ 收集数据 → 定义评测标准 → 用 LLM 做评测 → 接进 CI/CD 持续改进**。

#### 10.1 Observing an agent（p368）

**Observability（可观测性）与 evaluation 强耦合**：系统运行时采集的数据就是评测的输入。可观测性 = 让 agent 的**每一层都可见**（输入处理 → 推理 → 工具使用 → 最终输出）。

| 传统监控 | Agent 可观测性 |
|---|---|
| 关注基础设施层信号：CPU、内存、请求数 | 还要额外应对 **LLM 特有的挑战：非确定性行为、幻觉、prompt engineering 的效果** |

**Telemetry（遥测）** = 系统产生并传输出去用于监控分析的信号与运行数据。在 agent 语境下包括：**延迟指标、推理步骤的 trace、工具调用日志、token 使用统计、错误报告**。

> [!abstract] 关系链
> **Telemetry 是支撑 observability 的原始数据层**；采集之后这些数据才能用于评测 —— 度量 agent 的**可靠性、成本、性能与行为质量**。有了可观测性，才能监控信号、检测阈值越界或异常并响应（例如识别 LLM 调用延迟尖峰、工具调用失败率上升）。

##### 10.1.1 Pillars of observability: Metrics, traces, and logs（p369）

> [!tip] 一句话区分
> **Metrics 告诉你"有事情在发生"，Logs 告诉你"发生了什么"，Traces 展示"它是怎么发生的"。**

**Metrics（指标）** —— 系统/组件在某一时刻状态的数值测量。payload 通常很小，因此**即使大规模采集也很高效**；适合做 dashboard、告警、性能追踪。

原文列举的指标：
`Latency per ToolCall` / `Total Task Completion Time` / `API Call Frequency` / `Token Usage per Interaction` / `Cost per Task Completion` / `Context Window Utilization` / `LLM Call Error Rate`

**Traces（追踪）** —— 捕获一个请求在系统里走过的路径。例如用户说"规划一趟去釜山的 KTX 往返行程"，**从理解请求、调用工具到生成最终响应的整个工作流就是一条 trace**。因为 trace 可能很大，所以再细分为 **span** 与 **event**：

| 概念 | 定义 | 例子 |
|---|---|---|
| **Span** | trace 中的一个**工作单元** | 一次 LLM 调用、一次工具调用、一次记忆读取、一个规划步骤 |
| **Event** | span 内**值得注意的瞬时事件**，**只有时间戳、没有持续时间** | 抛异常、开始重试、收到外部响应、收集用户反馈 |

> [!note] 原文的类比（很好记）
> **trace 是整个请求的故事，span 是故事里的一个场景，event 是场景里的一桩事件。** 用 trace/span/event 可以把一堆日志变成连贯的流程 —— 说清**何时、何地、为什么**发生。

**Logs（日志）** —— 记录认证失败、服务启停、API 调用的错误信息、工具调用的输入输出等。**上下文信息丰富、调试必不可少**；但**全量记录会让数据量爆炸，反而更难分析**，因此通常与 metrics/traces **配合、有选择地**使用。

##### 10.1.2 Generating, collecting, and exporting telemetry: OpenTelemetry（p370）

**Instrumentation（埋点）** = 往系统里插入代码，使 LLM 调用、工具调用、工作流步骤等重要事件**发出遥测数据**；这些数据再被采集、处理、导出到可观测性后端做可视化与分析。

**OpenTelemetry（OTel）** —— 开源、厂商中立的遥测采集与导出标准，提供 SDK / API / instrumentation 库，统一采集 metrics、traces、logs。

> [!abstract] OTel 最大的优势：厂商中立
> 用专有监控方案埋点，**将来换平台往往要重写所有埋点代码**；OTel 通过定义标准化的遥测格式与导出机制**避免这种锁定**。这种互操作性由 **OTLP（OpenTelemetry Protocol）** 提供，它规定遥测数据的结构与传输方式。

**常见分层**（原文）：生产系统里通常 **OTel 负责生成与导出遥测**，而 **Langfuse、LangSmith、Arize AI、Weights & Biases** 这类平台作为**上层的分析与评测层**（dashboard、trace 检查、token 追踪、系统化评测）。

**表 10.1 应该埋点什么（What to instrument，p372）**

| 记录项 | 说明 |
|---|---|
| **Input prompt** | 交给 agent 的用户请求 |
| **Intermediate reasoning** | agent 的内部推理过程（如 CoT） |
| **Tool-call logs** | 调用了哪些工具、什么顺序 |
| **Tool outputs** | 每个工具返回的结果 |
| **Final output** | 交付给用户的响应 |
| **Runtime/cost** | 延迟、API 调用次数、token 用量等 |

#### 10.2 Building datasets and establishing evaluation criteria（p371）

**为什么不能只看"答案听起来合理"**：agent 能调用**会改变真实世界状态**的工具 —— 日程可以被改、工单可以被建、消息可以被发出。所以评测必须**同时包含 agent 的"言"与行动的"果"**。

**评测设计的标准流程（原文五步）**：

1. **建数据集** —— 包含有代表性的用户请求
2. **跑 agent 并采集完整执行 trace** —— 工具调用、中间推理（若有）、输出、错误
3. **错误分析** —— 审阅 trace，识别反复出现的失败模式。**目标不是打分，而是理解系统如何以及为何失败**：人读真实 trace，写自由格式的"哪里错了"笔记，**通常重点关注第一个发生的错误**
4. **归纳 failure taxonomy（失败分类法）** → 分析**频率与严重性**（哪些最常发生、哪些造成最大损害）
5. **由 taxonomy 推导评测标准并组织成 rubric**，再由 rubric 定义可度量、可追踪的 **metrics**

> [!warning] 错误分析的一条实操原则
> **先盯第一个错误**。例如 agent 声称工具调用成功但实际失败了 —— 那么无论后续步骤看起来多合理，**核心错误都是"工具结果幻觉"**。

> [!info] 建议复习原书图表：第 373 页 - 图 10.2（Workflow for defining agent evaluation criteria: From open-coding to defining metrics）
> 一句话概括：**开放编码（open coding）→ 失败分类法 → rubric → metrics** 是一条从"主观印象"走向"可管理的质量工具"的流水线。

##### 10.2.1 What should we evaluate?（p372）

**难点：非确定性**。同样的输入，agent 每次可能走不同路径（有时先搜索、有时先计算）。**即使最终结果看起来不错，你也无法判断它是系统推导出来的，还是碰巧对的** —— "走了运"的 agent 无法保证下次还有同样质量。

**三个评测视角**：

| 视角 | 问什么 | 例子 |
|---|---|---|
| **Final Output**（最终结果） | 交付物是否满足要求？ | 摘要是否准确抓住要点且无遗漏？是否遵循要求的格式（JSON、表格等）？ |
| **Component**（组件） | 组成 agent 的各模块是否各自正确履职？ | 搜索工具是否返回了高相关文档？LLM 是否正确解读了检索结果？代码执行器是否无错运行？ |
| **Trajectory**（轨迹） | 达成目标的路径（推理步骤、工具调用序列）是否合理且高效？ | 是否用**最少的路径**到达答案、没有多余工具调用？是否走错方向后回溯？ |

> [!info] 建议复习原书图表：第 374 页 - 图 10.3（Three aspects to consider in agent evaluation）
> 一句话概括：**结果、组件、轨迹**三者都要看，只看结果无法把"运气"和"可复现的成功"分开。

##### 10.2.2 Creating a dataset（p374）

**数据集的三大来源**：

**表 10.2 评测数据集类型对比（p375）**

| 类型 | 说明 | 优点 | 缺点 |
|---|---|---|---|
| **Benchmark** | 公开标准化评测集（HotpotQA、GAIA、SWE-bench） | 可跨系统比较；难度与质量经过验证 | 可能偏离真实用法；有过拟合到 benchmark 的风险 |
| **Custom** | 内部构建、反映真实场景的评测集 | 贴合产品需求；可做领域专项评测 | 构建成本高 |
| **Production** | 部署后收集的真实用户请求与反馈 | **最真实**，反映真实使用模式 | 常常**缺少 ground-truth 标签** |

**三个常用 benchmark 的定位**：

| Benchmark | 评什么 |
|---|---|
| **GAIA** | 通用 AI 助手在**复杂多步推理与工具使用**任务上的能力 |
| **SWE-bench** | agent **解决真实 GitHub issue**（在大型仓库里改代码）的能力 |
| **HotpotQA** | **多跳问答**，需要跨多个文档推理 |

> [!warning] benchmark 分数的正确读法
> benchmark 在**受控环境**中创建，**可能不反映真实应用中用户的提问方式**；因此**benchmark 分数高 ≠ 产品表现好**。通常通过 GitHub 或 Hugging Face Datasets 这类平台分发（含评测脚本）。

**自建测试集的三类内容（p376）**：

| 类型 | 内容与目的 | 占比 / 顺序 |
|---|---|---|
| **① 代表性核心用例** | 大多数用户最常执行的关键场景；验证"正常情况下是否稳定产出预期结果" | **占比最大**，先建 |
| **② 复杂棘手的边界用例** | 输入模糊、多个约束同时生效、agent 容易误判（信息不全 / 必须串联多次工具调用 / 早期小错导致下游大影响） | 用于评测**鲁棒性与错误处理**；第二步加 |
| **③ 对抗/压力测试输入** | 恶意或异常输入、试图绕过策略的提示、利用 agent 弱点的构造（反复变更含糊指令 / 同时提出矛盾要求 / 诱导滥用工具） | 用于验证**安全性、策略合规、异常处理**；最后加 |

> [!tip] 建设顺序
> 先核心场景 → 再难例 → 最后对抗/异常输入，"在不必要复杂度出现之前，一步一步提升质量与稳定性"。

##### 10.2.3 Analyzing errors（p377）

**Step 1. Open coding（开放编码）** —— 定性分析方法：评测者读 trace，**用自己的话描述问题**，而不是从预设类别里选。执行者通常是：构建 agent 的产品工程师、熟悉任务的领域专家、负责模型质量的评测/QA 工程师。

**表 10.3 Open Coding 结果示例（p377）**

| Input | Agent Output | Tool Trace | Evaluation Note |
|---|---|---|---|
| "Summarize paper X." | plausible summary | tool call failed | "Tool failed, but agent claims success." |

**Step 2. Build a failure taxonomy** —— 把相似的观察归成更宽的类别。原文示例：

| Open coding 笔记 | 归入类别 |
|---|---|
| "Citations do not match the source." / "Sources unclear" | **Evidence/citation failures** |
| "Answer sounds plausible, but doesn't answer the question." | **Reasoning/synthesis failures** |
| （格式/要求不符类） | **Format/requirement compliance failures** |

**Step 3. Repeat** —— 若新 trace 里不再冒出新的失败类型，这一轮 taxonomy 就完成了；**有重大变更时重复该流程**。建议每轮错误分析**审阅 50–100 个样本**。

##### 10.2.4 Designing rubrics and metrics（p378）

**RUBRIC（评分指南）** —— 把好/坏标准显式化，保证评测者判分一致。可用 **Likert 量表**（如 1–5 分）或**二元判定**（PASS / FAIL）。

> [!tip] 为什么推荐 binary-first
> **解释 3 分和 4 分的差别，比解释为什么是 PASS 或 FAIL 更难**，所以二元判定通常**更稳定**。

**原文给的三条 rubric（PASS/FAIL 写法，p378）**：

| Rubric 项 | PASS | FAIL |
|---|---|---|
| **Answer relevancy** | 直接回答用户的核心问题（不回避、不只讲背景铺垫） | 给出看似合理的摘要但**没回答核心问题**，或答成了另一个问题 |
| **Citation reliability**（证据/引用对齐） | 关键论断有来源支撑，且引用与它所支撑的论断相连 | 无来源、引用与原文不符、或来源与论断无关 |
| **Requirement compliance** | 遵循要求的格式（表格/要点/比较标准/长度/语言） | 破坏格式、遗漏必需项、或超出请求范围 |

**METRIC（指标）** —— rubric 定义"怎么判每个 case"，metric 把判断**聚合成可随时间追踪的数字**：

| 指标 | 定义 / 算法 |
|---|---|
| **Overall pass rate（OPR）** | 三项 rubric **全部 PASS** 的 case 占比：`OPR = (# all-pass) / (total evaluations)` |
| Answer relevancy rate | Answer Relevancy 项的 PASS 率 |
| Citation reliability rate | Citation Reliability 项的 PASS 率 |
| Requirement compliance pass rate | Requirement Compliance 项的 PASS 率 |

#### 10.3 Evaluating with LLM-as-a-Judge（p378）

**定义**：用一个 LLM 去评测另一个系统的输出 —— 按 rubric 写评测 prompt，让 judge 模型打分或做 PASS/FAIL 判定。

**动机：可扩展性**。

| 评测方式 | 优点 | 局限 |
|---|---|---|
| **传统 NLP 指标** | 快、便宜 | **需要参考答案**，且常抓不住语义细微差别，对多样化自然语言输出覆盖有限 |
| **人类评测者** | 非常理解上下文与细微差别 | 慢、贵、**难以规模化** |
| **LLM judge** | **可在短时间内以更低成本评完成千上万条，且判分一致** | 只是评测者之一，实践中常需多种方式组合 |

> [!warning] 为什么可扩展性对 agent 系统是刚需
> agent 一直在演进 —— **prompt 改、模型换、数据更新，每次变更都要验证**。若只靠人，开发周期会迅速被评测卡住。

**四类评测者（p380）**：

| 类型 | 机制 | 优点 | 局限 |
|---|---|---|---|
| **Code-based evaluator** | 用预定义规则/程序自动判分：精确字符串匹配、正则、解析树比较、函数执行结果 | **客观、可复现**（同输入必同结果）、标准显式、便宜快速，常用于 CI 里检测回归 | 只能评**能用代码精确表达**的标准；写作质量、逻辑流、说服力、用户友好度难以程序化 |
| **LLM judge** | 把 rubric 写进 prompt，由 judge 模型打分/判定 | 可扩展 | 有额外成本；需要校准 |
| **Human evaluation** | 专业评分者或领域专家直接审阅 | **在很多情况下仍是最可信**；在复杂语境理解、细微错误发现、主观质量判断上强于 LLM，尤其适合**安全、伦理、品牌调性、沟通风格** | 贵、慢；**评分者间一致性**难维持，且受评测者疲劳影响 |
| **End-user feedback** | 部署后的点赞/点踩、星级、追问等真实用户信号 | 反映真实满意度，**易规模化**，适合监控质量趋势 | **噪声大**：满意用户大多不留反馈，不满意者更可能反馈；同一回答因用户预期/心情而异。**更适合检测相对变化，而非测量绝对质量** |

**Code-based evaluator 的典型用法**：严格格式校验（是否满足 JSON schema、必需字段是否齐全）、答案正确性（数学/编程这类有唯一解的任务）、执行式评测（跑生成的代码或 SQL 看是否通过测试）、约束检查（禁用词、长度限制、策略违规）。

> [!tip] 常见混合管线
> **LLM judge 先评大量输出，再把其中一部分子集路由给人类评测者**做核验或深入分析；同时要做**评测者培训与校准会**来保证判分一致。

**Judge 模型选型的一条经验法则**：**judge 通常应比被测模型更强**（推理能力更强或参数规模更大）。例如 agent 用 Claude Haiku 构建，judge 可选 Claude Opus。

> [!note] 相关研究（原文提及）
> **G-Eval** 与 **Judging LLM-as-a-Judge with MT-Bench** 研究的是：**更小的模型能否逼近强模型的判断**，或通过蒸馏训练来复现强模型的判断。

**示例 judge prompt（1–5 量表版，p381）**：

```
Evaluate the agent response on a 1–5 scale based on:
 Accuracy: Is the information factually correct?
 Completeness: Does it fully answer the user's question?
 Relevance: Does it focus on the core points without unnecessary content?
 User question: {query}
 Agent response: {response}
 Reference answer: {reference}
 Provide scores and justifications for each criterion.
```

##### 10.3.1 Type of LLM-as-a-Judge（p381）

**① Single-output grading（单输出打分）** —— judge 一次评一个输出，按 rubric 打分。**若存在期望输出，可一并提供**（提供参考答案通常能提升打分一致性，但准备参考答案本身有额外成本）。

```
You are evaluating an AI-generated answer.

User request:
 Summarize the key findings of this research paper.
Agent answer:
 "The study finds that remote work increases productivity and reduces employee turnover."
Rubric:
 1. Does the answer capture the key findings?
 2. Is the summary concise and accurate?
Respond PASS or FAIL and explain briefly.
```

**② Pairwise comparison（成对比较）** —— 对同一输入比较两个候选输出，让 judge 判断哪个更符合标准。

> [!abstract] 为什么 pairwise 常常更简单可靠
> 它依赖**相对比较而非绝对打分**，因此特别适合 **A/B 测试**，以及**难以用二元标准表达的主观判断**（流畅度、清晰度、有用性）。judge 输出 **A / B / Tie**，结果聚合成 **win rate** 等统计量。

```
You are comparing two answers to the same user question.

Question:
 What are the benefits of renewable energy?
Answer A:
 Renewable energy reduces carbon emissions and helps mitigate climate change.
Answer B:
 Renewable energy sources such as solar and wind reduce greenhouse gas emissions,
 decrease dependence on fossil fuels, and improve long-term energy sustainability.
Which answer better satisfies the user's request?
Respond with:
 A
 B
 Tie
 and briefly explain your reasoning.
```

##### 10.3.2 Building a rubric-based evaluation system（p383）

**judge 至少需要三样输入**：用户 query、agent 的最终回答、**agent 实际看到的材料与元数据**；有参考答案时再带上。

**标准化输入格式（原文）**：

```json
{
 "query": "The user's question/request to the research agent",
 "final_answer": "The agent's final response to be evaluated",
 "evidence_pack": [
  {
   "source_id": "S1",
   "title": "...",
   "url": "...",
   "excerpt": "Verbatim excerpt(s) the agent relied on (keep only the relevant parts)."
  }
 ]
}
```

**Evaluator prompt（原文，p384-386）**：

```
[System]
You are a "Research Agent Evaluator." Your job is to grade a research agent's
final answer strictly against the rubric.
CRITICAL RULES:
- You MUST base your judgment ONLY on the provided evidence_pack (excerpts + source
metadata). Do NOT use outside knowledge or general world knowledge to infer correctness.
- If a key claim is not supported by evidence_pack, it is a FAIL even if it sounds plausible.
- Do not reward verbosity, style, or friendliness. Evaluate only: relevance,
evidence/citation alignment, and requirement compliance.
- If citations exist but the excerpt does not actually support the claim, mark it as
"citation mismatch" and FAIL.
- Output MUST be a single JSON object only. No extra text.

[User]
Evaluate the following.
[INPUT]
query: {query}
final_answer: {final_answer}
evidence_pack (array of sources with source_id, title, url, excerpt): {evidence_pack_json}

[RUBRIC]
Score EACH rubric item as PASS or FAIL (no partial credit).
1) Answer Relevancy
 - PASS: Directly answers the core intent of the query and provides a clear takeaway/conclusion.
 - FAIL: Does not answer the core question, reframes the question into something else,
 is mostly background/rambling, or lacks a conclusion.
2) Citation Reliability (Evidence/Citation Alignment)
 - PASS: Every key claim (conclusions, numbers, comparisons, causal statements) is
 supported by evidence_pack, and any citations used in the answer match the claim they support.
 - FAIL if ANY of the following occurs:
 (a) A key claim lacks evidence/citation support
 (b) Citations exist, but excerpts are irrelevant/insufficient ("citation mismatch")
 (c) The answer asserts content not present in evidence_pack as fact ("unsupported insertion")
 (d) The answer claims tools/sources said something when they did not ("source/tool hallucination")
3) Requirement Compliance
 - PASS: Fully satisfies ALL explicit requirements (format, language, scope, count,
 comparison criteria, etc.).
 - FAIL: Violates ANY explicit requirement or omits any required element.

[OUTPUT JSON SCHEMA]
{
 "overall_pass": "PASS" | "FAIL",
 "rubric": {
  "answer_relevancy": "PASS" | "FAIL",
  "citation_reliability": "PASS" | "FAIL",
  "requirement_compliance": "PASS" | "FAIL"
 },
 "failure_reasons": [
  {
   "rubric": "answer_relevancy|citation_reliability|requirement_compliance",
   "problematic_span_in_final_answer": "verbatim quote from final_answer",
   "why": "one paragraph explanation grounded in the rubric",
   "evidence_support": ["S1", "S2"]
  }
 ]
}

[DECISION RULE]
- overall_pass is PASS only if ALL three rubric items are PASS. Otherwise, overall_pass is FAIL.
Now grade it.
```

> [!warning] 这段 prompt 里最值得抄的四条约束
> 1. **只能用 `evidence_pack` 判断，禁用外部/世界知识** —— 否则 judge 会用"我知道这是对的"放过无据论断。
> 2. **不支持即 FAIL，哪怕听起来合理**。
> 3. **不奖励冗长、风格、友好度**。
> 4. **引用存在但 excerpt 不支持 → 记 `citation mismatch` 并 FAIL**。
>
> 输出必须是**单一 JSON 对象**，且 `failure_reasons` 要带**原文逐字引用**（`problematic_span_in_final_answer`）与**用到的 source_id**，这样才能回溯。

#### 10.4 Operations: CI/CD and continuous improvement（p385）

> [!abstract] 核心原则
> 生产系统里，**即使是很小的更新**（prompt 改动、工具接入、模型升级）也可能改变 agent 行为。没有系统性检查，这些变更会**静默地**降低回答质量、破坏要求、引入新的失败模式。因此**评测不能只当开发期的一次性验证**，而必须成为运维流水线的一部分。

##### 10.4.1 Evaluation-gated deployment（p386）

**核心原则一句话：没有质量验证，就不能上线。** 两种落地方式：

| 方式 | 机制 | 适用 |
|---|---|---|
| **Manual evaluation** | 开 PR 前**本地跑评测**，把评测结果作为 **PR 必需产物**提交，reviewer 连同代码一起审 | 刚起步的团队 |
| **Automated gates inside the deployment pipeline** | 把评测框架**直接接进 CI/CD**，评测失败则**自动阻断部署** | 想持续、一致地执行质量标准 |

> [!tip] 自动化门禁的一个具体规则
> 可以在程序上设定：**Overall Pass Rate 低于阈值就阻断部署**。

**Stage 1: Pre-merge integration（CI）** —— PR 打开时自动跑，**保持 main 分支干净的第一道防线**。跑快速、可重复的检查：单元测试、lint、依赖/漏洞扫描。**每当 prompt、策略或流程变更时就自动执行测试**，并用**一个小测试集（约 20–50 个 case，含核心场景）**确认分支健康、**相对上一版没有回归**。

**Stage 2: Staging validation（CD）** —— 变更通过 CI 合并后，Ops/平台团队打包 agent 并部署到 **staging（类生产副本环境）**，跑更重、更贴近运维关注点的验证：

- **负载测试、长时间运行稳定性测试**（内存泄漏、限流、重试风暴）
- **远端服务集成测试**（权限/认证/配额/网络失败场景）
- **用比 CI 阶段更大的测试集做评测**

##### 10.4.2 Improving the test set and evaluator: Agent quality flywheel（p387）

> [!warning] 一个组织性风险
> 如果评测**没有赢得产品开发者信任**，它就会从"有帮助的流程"变成"挡路的关卡"，根源在于大家觉得**评测与产品价值脱节**。

**必须接受的事实**：**评测本身也是一个产品，且必须在部署后持续改进**。agent 的失败模式会随着**使用环境、用户行为、外部工具/API** 的变化而演化 —— **单一测试集 + 单一 rubric 不足以长期维持质量**。

> [!info] 建议复习原书图表：第 388 页 - 图 10.4（Agent Quality Flywheel）
> 一句话概括：**四步持续循环** —— ① 定义质量标准 → ② 给系统埋点以获得真实行为可见性 → ③ 用采集的数据评测并识别失败模式 → ④ 设计反馈回路更新数据集/rubric/metrics，并把洞察喂回第 ① 步。**运营数据 → 错误分析 → 分类法 → rubric/metrics → 更新测试集**，循环往复。

> [!abstract] 全书收尾（p388，原文的两段总结）
> 全书从"agent 是什么、LLM 如何当大脑"（Ch1-2）出发，给了它**通过工具与 [[ReAct]] 循环行动的能力**（Ch3-4），扩展了**它能知道与记住什么**（[[RAG]] 与记忆，Ch5-6），教会它**为复杂任务规划与反思**（Ch7），把**写并执行代码**的能力交到它手上（Ch8），再从单 agent 走向**多 agent 编排**（Ch9），最后直面每个生产系统都必须回答的问题：**你怎么知道这一切真的有效？**
>
> 这是当今应用型 AI 工程中最难的问题 —— **没有单一指标能刻画 agent 质量，也没有永远有效的评测框架**。我们建立的其实是一个**过程：观察、分析、编码化、自动化、然后重复**。
>
> 如果只从本书带走一条教训，那就是：**构建 agent 不是一次性的工程行为，而是持续改进的循环 —— 每一次部署都会让你更清楚这个 agent 能做什么、不能做什么。**

#### 10.5 Summary（p389）

> [!abstract] 第 10 章核心结论清单
> 1. **自主性越高，失败从"小 bug"变成有实际成本的现实影响。**
> 2. **评测必须覆盖最终结果 + 组件 + 轨迹**，以区分"运气"与"可复现的成功"。
> 3. **没有执行记录就无法评测** → 必须先做 instrumentation / observability。
> 4. **好的评测始于把失败转成共同语言**：trace 审阅 → 开放编码式错误记录 → 失败分类法。
> 5. **把最频繁、最严重的失败转成 PASS/FAIL 优先的 rubric**；metrics 是把 rubric 变成数字的仪表盘，用来捕捉回归并指引改进。
> 6. **把自动化评测嵌入部署流水线。**
> 7. **把评测当作持续飞轮** —— 因为环境、用户、工具/API 都在变。

> [!question] 第 10 章自测
> 1. 为什么 agent 评测必须自动化？两条理由分别是什么？
> 2. agent 评测的三个视角（Final Output / Component / Trajectory）分别问什么？为什么只看结果不够？
> 3. Metrics / Traces / Logs 三者的区别？span 与 event 的区别？
> 4. 为什么选 OpenTelemetry 而不是专有监控方案？OTLP 的作用是什么？
> 5. 表 10.1 里应埋点的六类内容是什么？
> 6. 三类数据集（Benchmark / Custom / Production）各自的优缺点？举出三个常用 benchmark 及其评什么。
> 7. 自建测试集的三类内容是什么？建议的建设顺序是什么？
> 8. 错误分析三步是哪三步？每轮建议审阅多少样本？为什么"重点关注第一个错误"？
> 9. 为什么 rubric 推荐 binary-first？三条示例 rubric 的 PASS/FAIL 判据分别是什么？
> 10. OPR 怎么算？rubric 与 metric 的关系是什么？
> 11. 四类评测者各自优缺点？judge 模型选型经验法则是什么？
> 12. Single-output grading 与 Pairwise 各自适合什么场景？
> 13. 示例 evaluator prompt 的五条 CRITICAL RULES 是哪几条？为什么禁止 judge 用外部知识？
> 14. CI 与 Staging 两个阶段各自跑什么？小测试集大概多少 case？
> 15. 什么是 Agent Quality Flywheel？为什么"评测本身也是产品"？

### 附录 A. OpenAI API Key（p390）

**Step 1：创建 OpenAI 账号** —— 访问 `https://platform.openai.com` 点 "Sign up"，可用邮箱注册，或用 Google / Microsoft 账号登录；注册后需**验证邮箱**。

**Step 2：添加支付方式** —— 点击右上角头像 → "Billing" → "Add payment method"，登记信用卡或借记卡。**即使打算只用免费额度，OpenAI 也要求存档支付方式**。

**Step 3：查看额度并充值** —— 新账号过去曾获得 **$5–18 免费额度**，但该政策**随时间变化**。在 billing 区查看当前余额；若没有额度，点 "Add to credit balance" 至少充 **$5** 起步。**最低充值 $5，额度一年后过期**。

**Step 4：生成 API Key** —— 进入 `https://platform.openai.com/api-keys` → "Create new secret key"，起一个描述性名字（如 `agent-development`），点 "Create secret key"。

> [!warning] 两条安全注意事项（原文强调）
> 1. **立刻复制 key —— 之后无法再次查看**！丢了只能重新创建。
> 2. **不要把 key 硬编码进应用**。应把它安全存放在 `.env` 文件中，并用 `python-dotenv` 库作为环境变量加载。

## 复习检查清单

> [!question] 全书自测（20 条）
> 1. **Agent 三要素**是什么？"autonomous control flow" 的完整定义是什么？
> 2. **Workflow 与 Agent 的根本区别**是什么？为什么 Router 属于 workflow 而不是 agent？
> 3. **GAIA** 的三个 Level 分别是多少步 / 多少个工具？它在全书里扮演什么角色？
> 4. **上下文工程的五个策略**是什么？什么是 Context Rot 与 Lost in the Middle？
> 5. **LiteLLM** 解决什么问题？LLM API 的**无状态性**带来什么必做动作？
> 6. **工具调用的 5 个步骤**是什么？工具设计的几条准则（conflicting params / drift / 数量上限）？
> 7. **MCP** 的三个角色与三种传输方式是什么？为什么 MCP 的 `inputSchema` 转 OpenAI 格式是机械的？
> 8. **[[ReAct]]** 的 think-act 循环与第四章四层架构（ExecutionContext / Tool / LLM 层 / Agent）如何对应？
> 9. `FunctionTool` 如何判断一个工具**是否需要 context**？答案是什么机制实现的？
> 10. 结构化输出是怎么用**动态创建的 `final_answer` 工具 + `tool_choice="required"`** 实现的？
> 11. **关键词检索 / 向量检索 / 图检索 / 结构检索**各自的适用场景？chunk 的推荐大小与重叠比例是多少？
> 12. **Callback 模式**能实现哪三类功能？为什么"框架内部功能"不该放 callback 而应放内部方法？
> 13. **记忆的三层存储**是什么？run / session / long-term 三者的包含关系？
> 14. 四种 run 内上下文管理策略（sliding window / token counting / compaction / summarization）的取舍？**压缩与提示词缓存的冲突**怎么权衡？
> 15. **HITL 暂停/恢复**的完整链路是什么？`PendingToolCall` 与 `ToolConfirmation` 各自承担什么？
> 16. **Planning 与 Reflection** 分别属于哪种上下文策略？`need_replan` 什么时候该置 True？
> 17. ReAct 的**四个失败模式**分别靠 planning 还是 reflection 解决？
> 18. **CodeAct** 相比 JSON / Text 的成功率与交互次数数值？代码执行带来的三项核心能力是什么？
> 19. **工具的三层结构**（Core / Installable / Generated）分别是什么？Agent Skills 省了多少 token？
> 20. **三种协作模式**（Workflow / Agent as Tool / Transfer）在控制权与上下文上的差别？[[A2A]] 的 Agent Card 暴露在哪个路径？

> [!tip] 复习顺序建议
> 先过每章末尾的 `> [!question] 自测`（覆盖面最全、最快），再回到本章的**表格与代码块**核对细节，最后用上面 20 条做**全书的串联检测** —— 重点检查自己能否**不看笔记**画出「Agent 能力叠加路径」与「上下文工程五策略」两张图。

> [!warning] 复习时需要留意的原书不一致处（已在正文相应位置标注）
> - Part 1 开头提及 "Parts 2 and 3"，但 brief contents 只有 Part 1 / Part 2。
> - Kipchoge 数据：Wikipedia 片段 `2:01:09（Berlin 2022）` vs BBC 片段 `2:01:39（2018 Berlin）`，原文未统一。
> - Listing 5.4 标题写作 "Implementing vector search"，但内容是 chunking 测试。
> - Ch5 用 `instruction=`（单数），Ch4 的 Agent 用 `instructions=`（复数）。
> - Ch6 `_process_confirmations` 用了 `confirmation.reason`，但 Listing 6.16 的 `ToolConfirmation` 无此字段。
> - Ch6 `AgentResult.status` 的 Literal 为 `["complete","pending","error"]`，实际返回 `pending_confirmation`。

## 相关笔记

- [[Agent|AI Agent]] —— Agent 三要素（LLM + Tools + Loop）与自主控制流
- **Context Engineering** —— 上下文工程五策略、Context Rot、Lost in the Middle
- [[ReAct]] —— think-act 循环、从文本解析到工具调用的演进
- [[工具调用]] —— tool calling 五步、`role: "tool"` 消息、工具设计准则
- [[MCP]] —— Model Context Protocol：Host / Client / Server、stdio / HTTP / WebSocket
- [[RAG]] —— 检索增强生成：四种检索方式、chunking、向量数据库
- **向量检索** —— embedding、余弦/欧氏距离、相似度阈值
- **Agent 循环** —— Agent / step / think / act 的执行骨架
- [[上下文窗口]] —— token 预算、滑动窗口、compaction 与 summarization
- **提示词缓存** —— 缓存命中与上下文压缩之间的取舍
- **Human-in-the-Loop** —— PendingToolCall / ToolConfirmation、暂停与恢复
- [[Agent|多智能体]] —— Workflow / Agent as Tool / Transfer 三种协作模式
- [[A2A]] —— Agent-to-Agent 协议、Agent Card、RemoteAgent
- **E2B** —— 沙箱代码执行、状态持久化、Workspace
- [[Skills|Agent Skills]] —— 渐进式披露、SKILL.md、三层工具结构
- **LLM-as-a-Judge** —— rubric、PASS/FAIL 优先、single-output 与 pairwise
- **OpenTelemetry** —— metrics / traces / logs、OTLP、厂商中立
- **提示注入** —— 沙箱安全风险来源之一
- **结构化输出** —— Pydantic `response_format` 与 `final_answer` 工具