---
title: AI Agents in Action
source: "AI Agents in Action (Micheal Lanham) (Z-Library).pdf"
author: "Micheal Lanham"
tags:
  - AI
  - Agent
  - 智能体
  - LangChain
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 490
status: 精读完成
rating: 核心必复习
source_chars: 546176
---

# AI Agents in Action

> [!abstract] 全书主线
> 作者 Micheal Lanham 用一句话概括本书：**"agent 不是新概念，但 LLM 让它第一次变得可用"**。全书沿着**一个 agent 的六个器官**展开：
> **Profile/Persona（人设）→ Actions/Tools（行动与工具）→ Knowledge/Memory（知识与记忆）→ Reasoning/Evaluation（推理与评估）→ Planning/Feedback（规划与反馈）**。
> - 第 1-3 章打底：什么是 agent、怎么用 [[LLM]]（OpenAI API / LM Studio / [[提示工程]]）、怎么用 OpenAI GPT Assistants。
> - 第 4-7 章讲**多智能体与平台**：AutoGen、CrewAI、Semantic Kernel、行为树（**行为树**）、Nexus 平台。
> - 第 8-11 章回到**单个 agent 的能力内核**：RAG 与[[向量数据库]]、prompt flow 系统化提示工程、推理（CoT/ToT/自一致性）、规划与反馈。
> 全书的隐藏主线其实是**"上下文预算"**：一切组件（记忆压缩、RAG、评估、规划）本质上都在争夺 LLM 有限的 context window。

> [!tip] 复习建议
> 本书是**动手型**书，每章都有可运行代码（三个 GitHub 仓库：`cxbxmxcx/GPT-Agents`、`cxbxmxcx/GPTAssistantsPlayground`、`cxbxmxcx/Nexus`）。
> 复习时**不要只看概念**，要能默写出关键调用形态：`client.chat.completions.create(...)`、function calling 的 JSON Schema、LangChain 的 `RecursiveCharacterTextSplitter`、py_trees 的行为树节点类型。

---

## 目录概览

| 章 | 标题 | 起始页 | 核心产出 |
|---|---|---|---|
| 1 | Introduction to agents and their world | p28 | agent 定义、五大组件、AI interface |
| 2 | Harnessing the power of large language models | p49 | OpenAI API、LM Studio、提示工程 6 战术 |
| 3 | Engaging GPT assistants | p95 | 用 ChatGPT 构建 GPT、custom actions、知识上传、发布与经济学 |
| 4 | Exploring multi-agent systems | p133 | AutoGen Studio / AutoGen / CrewAI / AgentOps |
| 5 | Empowering agents with actions | p185 | OpenAI function calling、Semantic Kernel 语义/原生函数 |
| 6 | Building autonomous assistants | p231 | 行为树、GPT Assistants Playground、ABT（agentic behavior tree） |
| 7 | Assembling and using an agent platform | p281 | Nexus + Streamlit、profile、agent engine、tools |
| 8 | Understanding agent memory and knowledge | p317 | RAG、语义搜索、Chroma、LangChain、记忆类型与压缩 |
| 9 | Mastering agent prompts with prompt flow | p371 | prompt flow、Jinja2 profile、rubric/grounding 评估 |
| 10 | Agent reasoning and evaluation | p407 | 直接求解提示、CoT、zero-shot CoT、prompt chaining、自一致性、ToT |
| 11 | Agent planning and feedback | p441 | 规划、sequential planner、OpenAI Strawberry、反馈回路 |
| A | Accessing OpenAI large language models | p471 | OpenAI / Azure OpenAI 账号与密钥 |
| B | Python development environment | p477 | 源码、Python、VS Code、Dev Containers |

> [!note] 全书只讲一类模型
> 作者明确限定：**本书聚焦 `chat completions` 这一类 LLM**（如 GPT-4 Turbo），因为它们在**任务完成、推理、规划**三项基准上最好，且能通过**多轮迭代**改进。
> 纯 completion 模型"只在输入文本上生成内容，**不受益于迭代**"，要拿来做 agent 需要大改代码。

---

## 第 1 章 Introduction to agents and their world（p28）

> [!tip] 本章定位
> 概念章，但**极其重要**：它给出全书唯一的术语地基。
> 必须能闭眼复述：① agent 的词典定义与"assistant 是同义词"；② **四种 LLM 交互模式**；③ **单 agent 的五大组件**；④ 为什么 2022 年底后出现 agent 热潮；⑤ **AI interface** 这个作者自造的核心词。

### 1.1 Defining agents（p28）

**词典定义（Merriam-Webster，本书沿用）**：

1. One that acts or exerts power —— **行动者 / 施加力量者**
2. Something that produces or can produce an effect —— **能产生效果的事物**
3. A means or instrument by which a guiding intelligence achieves a result —— **引导性智能借以达成结果的手段/工具**

> [!note] 关键术语约定（全书贯穿）
> - **agent ≡ assistant**（同义词）。OpenAI 的 **GPT Assistants** 也归在 AI agent 这个大伞下。
> - OpenAI **刻意回避 "agent" 这个词**，因为在机器学习传统里 agent = **自主决策、自治**的实体；而 Assistants 需要人类批准，所以叫 assistant。
> - 在[[强化学习]]里 agent 指"主动决策与学习的智能体"；在其他领域 agent 指"替你做事的自动化软件"。本书把两者都包进来。

**四种 LLM 交互模式（图 1.1，p32，必背）**：

| 模式 | 谁在中间 | 典型例子 | 关键特征 |
|---|---|---|---|
| **Direct user interaction** | 无代理 | 早期版本 ChatGPT | 用户直接面对 LLM，无代理/助手介入 |
| **Agent/assistant proxy** | LLM 改写你的请求 | 通过 ChatGPT 用 **DALL-E 3** | 代理 agent **把你的请求重述（reformulate）成更适合下游任务的格式**；用于用户不熟悉的任务/模型 |
| **Agent/assistant** | LLM 感知并调用函数 | ChatGPT plugin / GPT assistant | LLM 知道插件/函数存在并准备好调用，但**调用前必须经用户批准**；执行结果回给 LLM，由 LLM 包装成自然语言返回 |
| **Autonomous agent** | agent 自己决策 | AutoGPT 类系统 | agent **解释请求 → 构造计划 → 识别决策点 → 独立执行**；可能在里程碑处请求反馈，但通常被"放开缰绳"自由探索 |

> [!warning] 易错点：代理（proxy）≠ 助手（assistant）
> **proxy agent 不改世界**，它只**改写提示**；**agent/assistant 会调用函数**，但需要**人工批准**；**autonomous agent 不需要批准**。
> 三者 autonomy 递增：proxy < assistant < autonomous。伦理与安全风险也同步递增——作者明说 autonomous agent "poses the most ethical and safety concerns"。

> [!info] 建议复习原书图表：第 32 页 - 图 1.1
> 一句话概括：同一条 LLM 调用链路，随着"中间层"越来越厚，从直接问答变成提示改写、再变成工具调用、最后变成自主规划。
> 核心结论是**agent 的本质就是"在用户与 LLM 之间插入的一层可控中介"**，autonomy 的高低是区分四类的唯一标尺。

**从单 agent 到多 agent**（图 1.2，p33）：

- 复杂问题通常把 agent **拆成 profile / persona**：每个 agent 档案被赋予**特定任务 + 专用工具 + 专用知识**。
- **Multi-agent system** = 多个 agent profile 以各种配置协同。
- 图 1.2 示例：**controller/proxy** 直面用户，下面挂两个 worker profile —— 左边 **coder**（写用户要的代码），右边 **tester**（写单元测试）；两者互相通信直到满意再交给用户。

| 单 agent vs 多 agent | 说明 |
|---|---|
| 单 agent | 通常**专精单一任务** |
| 多 agent | 可**并行**处理多任务；agent 之间可**互相提供反馈与评估 → 减少错误** |
| 运行模式 | 多 agent 既可**自主**运行，也可**完全由人类反馈引导** |

> [!note] 记忆锚点
> 多 agent 的两大收益：**并行** + **交叉评估降错**。第 4 章的 AutoGen（coder + critic）与 CrewAI 就是这两个收益的具体实现。

### 1.2 Understanding the component systems of an agent（p34）

> [!note] 五大组件（图 1.3，p35，**全书骨架，必须默写**）
> 1. **Profile / Persona** —— 核心，其余四项都从这里长出来
> 2. **Actions / Tool use**
> 3. **Knowledge / Memory**
> 4. **Reasoning / Evaluation**
> 5. **Planning / Feedback**
>
> 图 1.3 说明这是**单 agent 系统**的组件分类；每个组件还有 subtype 定义其 type / structure / use。

##### 1.2.1 组件一：Profile and persona（p36）

- **profile/persona = agent 的基础描述**，常被称为 **system prompt**。
- 作用：引导 agent 完成任务、**学习如何回应**、以及其他细微差别（nuances）。
- 包含元素：**背景**（coder、writer…）、**人口统计特征**（demographics）等。
- 生成方式三选一：**手工编写（handcrafting）** / **LLM 辅助生成** / **数据驱动技术**（含**进化算法**）。

> [!note] 术语辨析（原文 Note，p37）
> **profile 由多个元素组成，persona 只是其中之一**。
> 有用的心智模型：**profile 描述 agent 要做什么工作、需要什么工具**；**persona 描述它是谁、怎么说话**。
> 第 9 章会用 **rubrics（评分量规）+ grounding（ grounding 接地/依据）** 来系统化地做出有效 profile。

> [!info] 建议复习原书图表：第 36 页 - 图 1.4
> 一句话概括：该图把"如何创建 agent profile"拆成多条路径（手工 / LLM 辅助 / 数据驱动 / 进化算法）。
> 核心结论是**profile 不是一段随便写的系统提示，而是可被工程化、可被评估、可被搜索优化的对象**——这正是第 9 章 prompt flow 存在的理由。

##### 1.2.2 组件二：Actions and tool use（p37）

图 1.5（p38）把 action 拆成三个维度：

| 维度 | 取值 / 要点 |
|---|---|
| **Action target（行动目标）** | 服务于 **task completion**（任务完成）/ **exploration**（探索）/ **communication**（沟通） |
| **Action effect（行动效果）** | 影响 **task outcomes**、**agent 的环境**、**agent 的内部状态** |
| **Action generation（行动如何产生）** | **manually**（手工定义）/ **memory recollection**（从记忆中回忆）/ **predefined plans**（按预定义计划执行） |

> [!note] 为什么这三个维度重要（原文明确给出）
> - 认清 **action target** → 能为"完成任务 / 探索 / 沟通"定义清晰目标；
> - 认清 **action effect** → 揭示行动如何影响结果、环境与内部状态，从而**提高决策效率**；
> - 掌握 **action generation** → 知道行动可手工创建、从记忆回忆、或按计划产生，**从而有能力塑造 agent 行为与学习过程**。

##### 1.2.3 组件三：Knowledge and memory（p38）

- 用途：**给上下文（context）标注最相关的信息，同时限制 token 用量** —— 即"用最少的 token 装最相关的信息"。
- 结构可为：
  - **unified（统一）**：knowledge 与 memory 两个子集**遵循同一套结构**；
  - **hybrid（混合）**：混合不同检索形式。
- 格式跨度极大：**语言**（PDF 文档）→ **数据库**（关系型 / 对象 / 文档）→ **embeddings**（用向量表示简化语义相似度搜索）→ 甚至**简单列表**也能当 agent 记忆。

> [!warning] 易错点：knowledge 与 memory 不是一回事
> 本书把二者放在同一个组件里讲，因为**实现上可以统一**（都是检索）。但语义上：**knowledge = 外部注入的事实**（第 8 章 RAG 处理 ingested files），**memory = agent 自己经历过的交互/事件**。混淆二者会导致"该不该持久化、该不该压缩"的决策出错。

##### 1.2.4 组件四：Reasoning and evaluation（p39）

- 研究与实际应用都已证明：**LLM/agent 能够有效推理**。
- 推理与评估系统的作用：**为 agent 的工作流加注（annotate）**，赋予它"把问题想透"和"评估解法"的能力。
- 实现手段：**prompting patterns**，包括 **zero-shot、one-shot、few-shot**（第 10 章展开）。

##### 1.2.5 组件五：Planning / feedback（p40）

图 1.8（p41）把规划分成两类：

| 类型 | 含义 |
|---|---|
| **Planning without feedback** | 自主 agent **独立做决策**，不回头修计划 |
| **Planning with feedback** | **监控并修改计划**，依据包括**环境变化**与**直接的人类反馈** |

规划的内部路线：

- **single-path reasoning**：单路径推理，按任务步骤**顺序**推进；
- **multipath reasoning**：多路径推理，**探索多种策略并把高效的那条存下来备用**；
- **external planners**：外部规划器（可以是**代码**，也可以是**别的 agent 系统**）参与编排计划。

> [!note] 关键澄清（原文强调）
> **planning 组件并不是 autonomous agent 的专利**。proxy agent / 普通 assistant 也能用规划组件来获得能力提升。
> 也就是说：**五大组件是"可插拔"的**，任何一种 agent 形态都可以选用其中一部分或全部。

### 1.3 Examining the rise of the agent era: Why agents?（p42）

**演进时间线（逻辑链，不是严格日期）**：

1. ChatGPT 发布后头几个月 → 诞生新学科 **[[提示工程]]**（prompt engineering）：用户发现用不同技巧/模式能得到更好更一致的输出。
2. 用户很快发现 **prompt engineering 有天花板**（"could only go so far"）。
3. 有效提示需要 **iteration（迭代）→ reflection（反思）→ 更多迭代**。
4. **AutoGPT** 等第一批 agent 系统从这些发现中诞生（图 1.9，p44）。

**AutoGPT 的原始设计（图 1.9，p44，必背流程）**：

1. agent 看用户的 **goal** → 自己**定义一串计划任务**；
2. 逐步 **iterate（迭代）** 执行；
3. 每一轮都 **evaluate 目标**，判断任务是否完成；
4. 若未完成 → **replan（重新规划）**，并基于**新知识或人类反馈**更新计划。

> [!note] 行业共识（原文明确）
> "It's generally accepted that **planning, iteration, and repetition are the best processes for solving complex and multifaceted goals for an LLM**."
> 这句话是第 10、11 章（推理 + 规划）存在的全部理由。

**为什么 autonomous agent 还没成为主流？**

| 阻碍 | 说明 |
|---|---|
| **信任（trust）** | 自主 agent 要求你信任它的**决策过程**、**护栏/评估系统**、**目标定义** |
| 信任是**随时间获得**的 | 我们缺乏信任，根源是**缺乏对其能力的理解** |
| 结果 | 许多**主流、可上生产**的 agent 工具**并不自治**，但仍然通过 GPT(LLM) 提供了管理与自动化任务的巨大收益 |

> [!note] AGI 定义（原文 Note，p44）
> **AGI（通用人工智能）= 一种能学会完成人类能完成的任何任务的智能形式**。许多从业者相信：**借助 autonomous agent 系统达成 AGI 是一个可达成的目标**。
> 本书的态度更务实：**目标是理解所有 agent 形态，但更多实用应用是由非自治 agent 驱动的。**

### 1.4 Peeling back the AI interface（p45）

> [!note] 核心论断（本章最"作者原创"的观点）
> agent 范式不只是"我们怎么用 LLM"的转变，更是**软件开发与数据处理方式**的转变：
> **软件与数据不再通过 UI、API、SQL 这类专用查询语言来对接，而是被设计成用自然语言对接。**

- 图 1.10（p46）：**数据、软件、应用**各自适配出 **semantic / natural language 接口**；这些 **AI interface** 让 agent 能**采集数据、与应用交互，甚至与其他 agent / agent 应用交互**。

**术语选择（作者刻意）**：

- 过去 "**semantic**" 这个词被大量用来描述这类接口（甚至有工具直接叫 Semantic Kernel）；
- 但 "semantic" 含义过于发散 → **本书统一改用 `AI interface`**。

> [!note] AI interface 的正式定义（p46-47）
> **AI interface = 一组 function、tool、data layer 的集合，它们把数据与应用以自然语言方式暴露出来。**
> 收益：让需要消费服务/工具/数据的 agent 更有能力 → **任务完成准确度提高** → **应用更可信、更自治**。
> 局限：作者承认 **AI interface 未必适合所有软件和数据**，但会**主导大量用例**。

### 1.5 Navigating the agent landscape（p47）

- GPT agent 代表**消费者与开发者处理一切事务的方式的整体转移**（从找信息、到写软件、到取数据）。
- **几乎每天**都有新的 agent 框架 / 组件 / 接口出现在 GitHub 或论文里 → 对新手**极易造成overwhelm 与 intimidated**。
- 本章（实际上本节）篇幅极短，作者的应对方式是：**用第 1.2 节的五大组件作为"坐标系"去归类任何新工具**——不管框架叫什么名字，看它解决的是 profile / action / memory / reasoning / planning 中的哪一块。

> [!tip] 复习建议
> 以后遇到任何新 agent 框架（LangGraph、AutoGPT、MetaGPT、OpenAI Swarm…），第一件事就是**把它映射到五大组件**。这样就不会被每日涌现的新名词淹没。

### 1.6 Summary（p47）

> [!note] 章末总结（原文逐条，复习时当 checklist）
> - agent 是**行动/施加力量、产生效果、或作为达成结果之手段**的实体；在 AI 中它**自动化与 LLM 的交互**。
> - **assistant 是 agent 的同义词**，两者都涵盖 OpenAI GPT Assistants 这类工具。
> - **autonomous agent 能独立决策**，它与非自治 agent 的区分**至关重要**。
> - **四种 LLM 交互**：direct user interaction / agent-assistant proxy / agent-assistant / autonomous agent。
> - **多 agent 系统** = 多个 agent profile 协同，常由 proxy 控制，完成复杂任务。
> - **agent 五大组件**：profile/persona、actions、knowledge/memory、reasoning/evaluation、planning/feedback。
> - profile/persona 引导 agent 的任务、回应与细微差别，常含背景与人口统计特征。
> - agent 的 action/tool 可**手工生成、从记忆回忆、或按预定义计划执行**。
> - agent 用 knowledge/memory 结构**优化上下文、最小化 token 用量**，格式从文档到嵌入不等。
> - 推理与评估系统让 agent 能**想透问题、评估解法**，手段是 zero-shot / one-shot / few-shot 等提示模式。
> - planning/feedback 组件**组织任务以达成目标**，可用单路径或多路径推理，并整合环境与人类反馈。
> - agent 的兴起带来了**新的软件开发范式**：从传统接口转向**基于自然语言的 AI interface**。

> [!question] 自测
> 1. 说出 agent 的三条词典定义，并解释为什么作者认为 assistant 是同义词。
> 2. 四种 LLM 交互模式中，哪一种"调用工具前必须经用户批准"？
> 3. 五大组件分别是什么？哪一个是"核心"？
> 4. planning 组件只有 autonomous agent 能用吗？（答案：**不是**）
> 5. 作者为什么不用 "semantic interface" 而用 "AI interface"？

---

## 第 2 章 Harnessing the power of large language models（p49）

> [!tip] 本章定位
> 全书**唯一一章系统讲"怎么连上一个 LLM"**。三条主线：
> ① **商业 LLM**（OpenAI Python SDK，chat completions）；② **本地开源 LLM**（LM Studio 起服务器，用同一套 OpenAI SDK 连）；③ **[[提示工程]]** 的第一条策略 *Write Clear Instructions* 的 6 个战术。
> 复习目标：能**不看文档**写出 2.1 的连接代码、说出 `temperature` 取值含义、能解释 response JSON 里 `usage` 三个字段。

### 2.0 LLM 基础概念（p49）

**术语层级**：

- **LLM**（大语言模型）—— 现在已成为一种 AI 形态的泛称；多数由 **GPT（generative pretrained transformers，生成式预训练 Transformer）** 开发。也有其他架构，但 **GPT 形态目前最成功**。
- LLM 与 GPT 都是 **generative models（生成式模型）**：训练目标是**生成**内容，而不是预测或分类。

| 模型类型 | 图 2.1（p50）对比 |
|---|---|
| **Generative model** | 从输入**创造**出某种东西 |
| **Predictive / classification model** | 对输入进行**分类/预测** |

**LLM 的构成要素（图 2.2，p51，必背）**：

| 要素 | 含义 |
|---|---|
| **Data** | 用于**训练模型的内容** |
| **Architecture** | 模型自身属性，如**参数量 / 模型大小** |
| **Training for use case** | 针对目标用例再训练：**chat / completions / instruction** |
| [[微调|Fine-tuning]] | 在已有基础上**精炼输入数据与训练过程**，使其更贴合特定用例或领域 |

> [!note] Transformer 的规模意义（p51）
> GPT 的 **Transformer 架构允许模型扩展到数十亿（billions）参数**，这需要**TB 级文档**来打地基（foundation）。之后再用各种方法**针对目标用例逐级训练**。
> 例：**ChatGPT** 先在公开互联网上训练，再用多种训练策略微调；**最后一道微调用的是 RLHF（reinforcement learning with human feedback，人类反馈强化学习）**，产出的用例叫 **chat completions**。

**为什么本书只用 chat completions 模型？**

| 模型类别 | 特征 |
|---|---|
| **Chat completions LLM** | 设计为**通过迭代与精炼（即"聊天"）不断改进**；在 **task completion（任务完成）、reasoning（推理）、planning（规划）** 三项基准上最好 → **构建 agent/assistant 的理想选择** |
| **Completion model** | 只被训练/设计为**在输入文本上生成内容**，**不受益于迭代** |

> [!warning] 易错点：换模型形态要改代码
> 作者明说：你当然可以拿别的模型形态做 agent，但**可能必须大幅修改本书给出的代码示例**。
> 本书所有示例默认 `chat.completions` 接口形态。若你把它套到纯 completion 模型上，`messages=[{role:...}]` 这套结构根本不存在。

### 2.1 Mastering the OpenAI API（p52）

> [!note] 为什么先学 OpenAI SDK
> 虽然**不是标准**，但"描述一次连接的基本概念"现在**普遍遵循 OpenAI 的模式**。
> 因此理解 OpenAI SDK 的核心概念 = 理解了绝大多数 agent 项目连 LLM 的方式（LM Studio、vLLM、Ollama 等大多提供 OpenAI 兼容端点）。

### 2.1.1 Connecting to the chat completions model（p53）

**准备步骤**：

1. 用 VS Code 打开源码 `chapter_2` 文件夹 → 新建 Python 虚拟环境（附录 B）。
2. 安装依赖：

```bash
pip install openai python-dotenv
```

3. 打开 `connecting.py`，把模型名设成合适的名字（如 `gpt-4`）。写作时作者用 **`gpt-4-1106-preview`** 代表 **GPT-4 Turbo**。

**Listing 2.2 `connecting.py`（原样保留）**：

```python
import os
from openai import OpenAI
from dotenv import load_dotenv
load_dotenv()                           #1
api_key = os.getenv('OPENAI_API_KEY')
if not api_key:                             #2
    raise ValueError("No API key found. Please check your .env file.")
client = OpenAI(api_key=api_key)                        #3
def ask_chatgpt(user_message):
    response = client.chat.completions.create(      #4
        model="gpt-4-1106-preview",
        messages=[{"role": "system",
 "content": "You are a helpful assistant."},
        {"role": "user", "content": user_message}],
        temperature=0.7,
        )
    return response.choices[0].message.content     #5
user = "What is the capital of France?"
response = ask_chatgpt(user)                #6
print(response)
```

代码注释（原文编号）：

| # | 含义 |
|---|---|
| #1 | 加载 `.env` 文件中存放的密钥 |
| #2 | 检查 key 是否已设置 |
| #3 | 用 key 创建 client |
| #4 | 用 `create` 函数生成响应 |
| #5 | 只返回响应中的 content |
| #6 | 执行请求并返回响应 |

**`.env` 文件（Listing 2.3）**：

```
OPENAI_API_KEY='your-openai-api-key'
```

- 运行方式：VS Code 按 **F5** 或 `Run > Start Debugging`。预期输出："The capital of France is Paris."

> [!warning] 易错点：生成式模型的输出是概率性的
> 原文提醒：响应**依赖概率**。本例大概率给出正确一致答案，但**不保证**。
> 调 **`temperature`** 就是在调这个概率分布：
> - **temperature → 0**：更**一致**（consistent），多次运行结果相同或相近；
> - **temperature → 1.0**：**变异性最大**；
> - 示例默认值 **0.7**。
>
> 复习口诀：**temperature 是"随机性旋钮"，不是"聪明度旋钮"**。

### 2.1.2 Understanding the request and response（p55）

**请求结构（Listing 2.4）**：

```python
response = client.chat.completions.create(
    model="gpt-4-1106-preview",                 #1
    messages=[{"role": "system", 
"content": "You are a helpful assistant."},                     #2
              {"role": "user", "content": user_message}],      #3
    temperature=0.7,     #4
    )
```

| # | 含义 |
|---|---|
| #1 | 用于响应请求的 model / deployment |
| #2 | **system** 角色消息 |
| #3 | **user** 角色消息 |
| #4 | 请求的 temperature（变异性） |

**三种 message role（必背）**：

| Role | 作用 |
|---|---|
| **System** | 描述请求的**规则与指南**；常用来描述 LLM 在本次请求中扮演的角色 |
| **User** | 表示并承载**来自用户的消息** |
| **Assistant** | 用于**捕获 LLM 此前响应的消息历史**；也可以**注入一段本不存在的历史** |

> [!note] 关键技巧：assistant role 可以"伪造历史"
> 原文明确："It can also inject a message history when perhaps none existed."
> 这意味着你可以用 assistant 角色**预置一段对话**来引导模型（few-shot / 风格引导）。这是第 10 章 few-shot prompting 的实现基础。

**带历史的 messages（Listing 2.5，原样保留）**：

```json
[
    {
        "role": "system",
        "content": "You are a helpful assistant."
    },
    {
        "role": "user",
        "content": "What is the capital of France?"
    },
    {
        "role": "assistant",
        "content": "The capital of France is Paris."
    },
    {
        "role": "user",
        "content": "What is an interesting fact of Paris."
    }
],
```

- 动手验证：运行 `message_history.py`（F5）。因为 **temperature = .7** 很高，**每次运行结果都不同**；把 temperature 降到 **0** 再跑几次 → **每次结果相同/相近**。
- 一次请求**可以把整段对话封装进去**（这正是"无状态 API 如何维持多轮对话"的答案）。

**响应结构（Listing 2.6，原样保留 + 注释）**：

```json
{
    "id": "chatcmpl-8WWL23up3IRfK1nrDFQ3EHQfhx0U6",
    "choices": [                                      #1
        {
            "finish_reason": "stop",
            "index": 0,
            "message": {
                "content": "… omitted",
                "role": "assistant",       #2
                "function_call": null,
                "tool_calls": null
            },
            "logprobs": null
        }
    ],
    "created": 1702761496,
    "model": "gpt-4-1106-preview",     #3
    "object": "chat.completion",
    "system_fingerprint": "fp_3905aa4f79",
    "usage": {
        "completion_tokens": 78,     #4
        "prompt_tokens": 48,         #4
        "total_tokens": 126          #4
    }
}
```

| # | 含义 |
|---|---|
| #1 | 一个模型**可能返回多个响应**（`choices` 是数组） |
| #2 | 响应以 **assistant** 角色返回；注意还有 `function_call` 与 `tool_calls` 两个字段（第 5 章行动能力的关键） |
| #3 | 指示所用的模型 |
| #4 | 统计**输入（prompt）与输出（completion）token 数** |

> [!note] 为什么要盯 token 数（原文三条理由）
> 减少 token 数 → ① **更便宜**；② **响应更快**；③ **产生更好、更一致的结果**。
> 这条贯穿全书：**记忆压缩（8.7）、RAG（8.2）、评估（10.3）本质上都在省 token**。

> [!question] 自测
> 1. `choices` 为什么是数组？`finish_reason: "stop"` 还有什么可能取值（后续章节会出现 `tool_calls` / `length`）。
> 2. `function_call` 与 `tool_calls` 同时出现在响应里，说明什么？（提示：新旧两代接口并存）

### 2.2 Exploring open source LLMs with LM Studio（p57）

**为什么要用开源/本地 LLM**（商业 LLM 的四项代价）：

1. **成本（cost）** —— 商业 agent 是外部资源，要付钱；
2. **数据隐私与安全下降**；
3. **引入依赖（dependencies）**；
4. 其他外部影响会**进一步复杂化**上述因素。

> [!note] 时代背景（p57）
> 构建可比肩的开源 LLM 的竞争**每天都在变得更激烈**；短短一年内工具链的进步已让**本地托管 LLM 变得非常容易**。

### 2.2.1 Installing and running LM Studio（p58）

**LM Studio**：免费下载，支持在 **Windows / Mac / Linux** 上下载并本地托管 LLM 及其他模型。

**安装三步**：

1. 从 `https://lmstudio.ai/` 下载 LM Studio；
2. 按你的操作系统安装（**注意：某些版本可能处于 beta，需要额外安装工具或库**）；
3. 启动软件。

**界面与功能**：

| 功能 | 位置 / 说明 |
|---|---|
| 热榜模型列表、搜索、下载 | 主页（图 2.3，p60）；主页内容有助于了解**顶级模型的细节与规格** |
| **硬件兼容性分析** | LM Studio 会**分析你的硬件并与某模型的需求对齐**，告诉你"能不能跑、跑得多好" —— 作者称这是**省时的指引** |
| 搜索页 | 输入文本点 **Go** → 看到所有模型变体及**上下文 token 大小**等规格（图 2.4，p61） |
| **Compatibility Guess 按钮** | 点击后软件直接告诉你**该模型能否在你的系统上运行** |
| Chat 页加载与运行模型 | 顶部中间下拉菜单选已下载模型 → 进度条 → 就绪后可输入（图 2.5，p64） |
| **GPU 卸载** | 可把部分或全部 GPU 用于推理；GPU 通常能**加快响应速度**；可在页面底部 performance status 查看影响 |

> [!tip] 选模型建议（原文）
> 可以优先选**为 chat completions 设计的模型**；但如果你的系统受限，就"有什么用什么"。
> 不确定就下载试 —— **LM Studio 是探索和实验多种模型的好方式**。

> [!info] 建议复习原书图表：第 60/61/64 页 - 图 2.3 / 2.4 / 2.5
> 一句话概括：三张图分别是 LM Studio 的**主页（模型发现）→ 搜索页（规格 + 兼容性猜测）→ 聊天页（本地加载 + GPU offload + 性能状态）**。
> 核心结论是**本地跑 LLM 的门槛已经从"配环境"降级为"点三下鼠标"**，真正的选择困难变成了"哪个模型配得上我的显存"。

### 2.2.2 Serving an LLM locally with LM Studio（p64）

**起服务器步骤**：打开 **server page** → 加载模型 → 点 **Start Server**（图 2.6，p66）。之后可以复制粘贴任意示例代码来连接你的模型。

**Listing 2.7 `lmstudio_server.py`（原样保留）**：

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:1234/v1", api_key="not-needed")
completion = client.chat.completions.create(
  model="local-model",                           #1
  messages=[
    {"role": "system", "content": "Always answer in rhymes."},
    {"role": "user", "content": "Introduce yourself."}       #2
  ],
  temperature=0.7,
)
print(completion.choices[0].message)      #3
```

| # | 含义 |
|---|---|
| #1 | 当前**未使用**，可以写任何值 |
| #2 | 消息可随意修改 |
| #3 | 默认代码输出**整条 message**（注意：与 2.1.1 的 `.content` 不同） |

> [!note] 最重要的复用点
> 本地 LM Studio 服务器**暴露的是 OpenAI 兼容端点**（`http://localhost:1234/v1`），所以**同一份 `openai` SDK 代码只需改 `base_url` 就能从 GPT-4 切到本地模型**。
> 这就是 2.1 说"OpenAI 模式已成事实标准"的兑现。

> [!warning] 易错点：Server Model Settings 与已加载模型不匹配
> 原文明确：若连不上服务器或出现其他问题，**检查 Server Model Settings 是否与模型类型匹配**。
> 图 2.6 中加载的模型与服务器设置不一致 → 修正后的设置见图 2.7（p67）。**这是 LM Studio 最常见的踩坑点。**

> [!tip] 承上启下
> 作者在这里埋了一个伏笔：用 chat 页手动试 prompt 能帮你判断模型是否合用，但**更系统化的方法是 prompt flow**（第 9 章）。

### 2.3 Prompting LLMs with prompt engineering（p67）

> [!note] 两个定义（p67-68）
> - **prompt** = 请求中用于获得更好输出的 **message content**。
> - **prompt engineering** = 一门**新兴领域**，试图为"构建 prompt"建立一套方法论。
> - 作者坦承：**prompt 构建还不是一门成熟的科学**，被称为 prompt engineering 的方法集正在快速增长且多样化。

> [!info] 建议复习原书图表：第 70 页 - 图 2.8
> 一句话概括：该图是 **OpenAI 提示工程策略总图**，并把每条策略标注了"在本书哪一章讲"。
> 核心结论是**提示工程不是 6 个技巧，而是分层的策略-战术体系**，本书只在本章讲最基础的一条策略 *Write Clear Instructions*，其余策略分散在第 5、8、9、10、11 章。

**策略 → 战术的层级**：每条 strategy（图 2.8）会展开成若干 **tactics**，战术进一步细化具体的提示工程方法。

> [!info] 建议复习原书图表：第 71 页 - 图 2.9
> 一句话概括：该图列出 *Write Clear Instructions* 策略下的 6 个战术及各自的示例。
> 核心结论是**"写清楚指令"不是一句空话，而是可拆成 6 个可单独测试的具体动作**：详细查询 / 采用人设 / 使用分隔符 / 指定步骤 / 提供示例 / 指定输出长度。

**代码演示 `prompt_engineering.py`（Listing 2.8，原样保留）**：

```python
def main():
    directory = "prompts"
    text_files = list_text_files_in_directory(directory)    #1
    if not text_files:
        print("No text files found in the directory.")
        return
    def print_available():                                     #2
        print("Available prompt tactics:")
        for i, filename in enumerate(text_files, start=1):
            print(f"{i}. {filename}")
    while True:
        try:
            print_available()                   #2              
            choice = int(input("Enter … 0 to exit): "))           #3
            if choice == 0:
                break
            elif 1 <= choice <= len(text_files):
                selected_file = text_files[choice - 1]
                file_path = os.path.join(directory,
      selected_file)
                prompts = 
↪ load_and_parse_json_file(file_path)                          #4
                print(f"Running prompts for {selected_file}")
                for i, prompt in enumerate(prompts):
                    print(f"PROMPT {i+1} --------------------")
                    print(prompt)
                    print(f"REPLY ---------------------------")
                    print(prompt_llm(prompt))                       #5
            else:
                print("Invalid choice. Please enter a valid number.")
        except ValueError:
            print("Invalid input. Please enter a number.")
```

| # | 含义 |
|---|---|
| #1 | 收集指定文件夹下的所有文件 |
| #2 | 把文件列表打印成可选项 |
| #3 | 输入用户选择 |
| #4 | 加载 prompt 并解析成 messages |
| #5 | 把 prompt 提交给 OpenAI LLM |

- 每个战术对应 `prompts/` 文件夹下的一个 **JSON Lines（`.jsonl`）** 文件：每行是一个完整的 `messages` 数组。
- 代码里有一段**被注释掉的"连接本地 LLM"的代码** —— 打开它就能把同一批提示工程战术跑在**本地开源 LLM** 上。默认使用 2.1.1 配置的 OpenAI 模型。
- 运行效果见图 2.10（p74）：输入要测试的战术编号即可运行。

> [!info] 建议复习原书图表：第 74 页 - 图 2.10
> 一句话概括：该图是 prompt engineering tactics tester 的运行输出界面。
> 核心结论是**提示战术应该"可切换、可对照"**——把同一问题用不同战术跑一遍，输出差异一目了然，这正是第 9 章 prompt flow 批量评估的雏形。

### 2.3.1 Creating detailed queries（p74）

**基本前提**：**提供尽可能多的细节，同时小心不要给出无关细节**。

**Listing 2.9 `detailed_queries.jsonl`**：

```jsonl
[                        #1
    {
        "role": "system",
        "content": "You are a helpful assistant."
    },
    {
        "role": "user",
        "content": "What is an agent?"      #2
    }
]
[
    {
        "role": "system",
        "content": "You are a helpful assistant."
    },
    {
        "role": "user",
        "content": """
What is a GPT Agent? 
Please give me 3 examples of a GPT agent
"""                                        #3
    }
]
```

| # | 含义 |
|---|---|
| #1 | 第一个示例**不使用**详细查询 |
| #2 | 先问一个**非常泛化**的问题 |
| #3 | 问一个**更具体**的问题，并且**要求给出示例** |

> [!note] 两个要点
> 1. 提供的**相关性（relevance）与上下文（context）越多，响应越好**。
> 2. **"要求举例"（ask for examples）是另一种强化"问题 ↔ 期望输出"之间关系的方法** —— 这是 few-shot 的近亲。

### 2.3.2 Adopting personas（p75）

- **作用**：定义一个** overarching context（总领性上下文）或规则集**，LLM 之后**用这个上下文/规则来框定所有后续输出**。
- 作者评价："a compelling tactic and one that we'll make heavy use of throughout this book."（**本书会重度使用**）
- 用途：获取**人口统计视角的反馈**、**专精某项任务**、甚至 **rubber ducking**。

> [!note] GPT rubber ducking（原文侧栏，必记）
> - **Rubber ducking**：向一个无生命物体（如橡皮鸭）解释问题，以理解或找到解法；在**编程与调试**中很普遍，因为**把问题讲出来往往能澄清问题并带来新洞察**。
> - **GPT rubber ducking**：同样技巧，但把橡皮鸭换成 **LLM**；还可以**给 LLM 一个针对目标解法领域的人设**来进一步强化。

**Listing 2.10 `adopting_personas.jsonl`**：

```jsonl
[
    {
        "role": "system",
        "content": """
You are a 20 year old female who attends college 
in computer science. Answer all your replies as 
a junior programmer.
"""                         #1
    },
    {
        "role": "user",
        "content": "What is the best subject to study."
    }
]
[
    {
        "role": "system",
        "content": """
You are a 38 year old male registered nurse. 
Answer all replies as a medical professional.
"""                                             #2
    },
    {
        "role": "user",
        "content": "What is the best subject to study."
    }
]
```

| # | 含义 |
|---|---|
| #1 | 第一个人设：20 岁、女性、计算机科学在读大学生 → 以**初级程序员**身份回答 |
| #2 | 第二个人设：38 岁、男性、注册护士 → 以**医疗专业人士**身份回答 |

> [!note] 承上启下：persona = agent profile 的核心元素
> 原文明确："**A core element of agent profiles is the persona.**"
> 也就是说：**2.3.2 这条提示战术，正是第 1.2.1 节"profile/persona 组件"的具体落地手段**。
> 运行时要特别留意 **LLM 输出的"说法方式"**（不只是内容）。

### 2.3.3 Using delimiters（p77）

- **作用**：**隔离**消息中的某部分，并让 LLM **聚焦**其上。
- 常与其他战术组合使用，但**独立使用也很好用**。
- 定义分隔符的方式很多：**从 XML 标签到 markdown**。

**Listing 2.11 `using_delimiters.jsonl`**：

```jsonl
[
    {
        "role": "system",
        "content": """
Summarize the text delimited by triple quotes 
with a haiku.
"""               #1
    },
    {
        "role": "user",
        "content": "A gold chain is cool '''but a silver chain is better'''"
    }
]
[
    {
        "role": "system",
        "content": """
You will be provided with a pair of statements 
(delimited with XML tags) about the same topic. 
First summarize the arguments of each statement. 
Then indicate which of them makes a better statement
 and explain why.
"""                        #2
    },
    {
        "role": "user",
        "content": """
<statement>gold chains are cool</statement>
<statement>silver chains are better</statement>
"""
    }
]
```

| # | 含义 |
|---|---|
| #1 | 分隔符**由字符类型与重复次数定义**（这里是三重单引号 `'''`） |
| #2 | 分隔符**按 XML 标准定义**（`<statement>...</statement>`） |

> [!tip] 什么时候用分隔符
> 原文：当你要**以层级（hierarchy）或其他关系模式来描述信息**时，这条战术特别有益。
> 复习要点：观察 LLM 输出时**聚焦在文本的哪一部分** —— 这正是分隔符生效的证据。

### 2.3.4 Specifying steps（p78）

- 这是一条**威力很大的战术**，在 agent 里用途极广。
- 特别适合**为复杂的多步任务**开发 prompt 或 agent profile。
- 做法：把复杂 prompt **拆成 LLM 可遵循的逐步流程**；这些步骤还能**在更长的对话、多轮迭代中**引导 LLM。

**Listing 2.12 `specifying_steps.jsonl`**：

```jsonl
[
    {
        "role": "system",
        "content": """
Use the following step-by-step instructions to respond to user inputs.
Step 1 - The user will provide you with text in triple single quotes. 
Summarize this text in one sentence with a prefix that says 'Summary: '.
Step 2 - Translate the summary from Step 1 into Spanish, 
with a prefix that says 'Translation: '.
"""                                          #1
    },
    {
        "role": "user",
        "content": "'''I am hungry and would like to order an appetizer.'''"
    }
]
[
    {
        "role": "system",
        "content": """
Use the following step-by-step instructions to respond to user inputs.
Step 1 - The user will provide you with text. Answer any questions in 
the text in one sentence with a prefix that says 'Answer: '.
Step 2 - Translate the Answer from Step 1 into a dad joke,
 with a prefix that says 'Dad Joke: '."""                      #2
    },
    {
        "role": "user",
        "content": "What is the tallest structure in Paris?"
    }
]
```

| # | 含义 |
|---|---|
| #1 | 注意这里**同时用到了分隔符战术**（三重单引号） |
| #2 | **各步骤可以是完全不同的操作**（回答 → 改写成冷笑话） |

> [!note] 记忆锚点
> *Specifying steps* 是 **思维链（Chain of Thought）** 与第 10 章 **prompt chaining** 的**手动版本**：你在 system prompt 里把推理链写死。
> 第 10 章会把它升级成"让模型自己生成步骤"（zero-shot CoT："Let's think step by step"）。

### 2.3.5 Providing examples（p79）

- 引导 LLM 期望输出的**极佳方式**；展示示例的方式有很多种。
- **system message/prompt 是强调"通用输出风格"的好位置**。
- 下面这个例子把示例**作为最后一条 assistant 回复注入**，配合提示 "Teach me about Python."

**Listing 2.13 `providing_examples.jsonl`**：

```jsonl
[
    {
        "role": "system",
        "content": """
Answer all replies in a consistent style that follows the format, 
length and style of your previous responses.
Example:
  user:
       Teach me about Python.
  assistant:                                                #1
       Python is a programming language developed in 1989
 by Guido van Rossum.
  Future replies:
       The response was only a sentence so limit
 all future replies to a single sentence.
"""                                           #2
    },
    {
        "role": "user",
        "content": "Teach me about Java."
    }
]
```

| # | 含义 |
|---|---|
| #1 | 把样例输出**注入为"上一条" assistant 回复** |
| #2 | 追加一条"限制输出"的战术，**约束输出长度以匹配示例** |

> [!note] 关键技巧回顾
> 这里用的正是 2.1.2 说的：**assistant role 可以注入一段本不存在的历史**。把"示例输出"伪装成模型自己刚才说的话，模型就会**延续那种格式/长度/风格**。
> 另一个绝佳用法：**让 LLM 产出的代码匹配某个样例输出**。

### 2.3.6 Specifying output length（p80）

- 这条战术不仅能**限制 token**，还能**把输出引导到期望的格式**。

**Listing 2.14 `specifying_output_length.jsonl`**：

```jsonl
[
    {
        "role": "system",
        "content": """
Summarize all replies into 10 or fewer words.
"""                                               #1
    },
    {
        "role": "user",
        "content": "Please tell me an exciting fact about Paris?"
    }
]
[
    {
        "role": "system",
        "content": """
Summarize all replies into 3 bullet points.
"""                                           #2
    },
    {
        "role": "user",
        "content": "Please tell me an exciting fact about Paris?"
    }
]
```

| # | 含义 |
|---|---|
| #1 | 限制输出 → 答案更**简洁** |
| #2 | 把答案限制为**一小组要点** |

> [!warning] 易错点：输出长度对多 agent 系统是刚性要求
> 原文明确：**开发多智能体系统时，简短回答有额外好处**。
> 任何需要**与其他 agent 对话**的 agent 系统，都能从"更简洁、更聚焦的回复"中获益：
> ① 让 LLM **保持聚焦**；② **减少 noisy communication（噪声通信）**。
> 这是第 4 章 AutoGen/CrewAI 里 agent 之间反复对话时不会失控的关键前提。

### 2.4 Choosing the optimal LLM for your specific needs（p82）

> [!note] 类比（p82）
> 做 agent 不需要深入理解 LLM，但要能**评估规格**——就像电脑用户**不需要会造 CPU，也能理解不同 CPU 型号的差异**。标准不同，但都取决于几个主要考量。

> [!info] 建议复习原书图表：第 84 页 - 图 2.11
> 一句话概括：该图列出**评估一个 LLM 是否值得考虑的核心标准**（用于构建 GPT agent 或任何 LLM 任务）。
> 核心结论是**选模型不是比参数大小，而是按 7 个维度对照你的任务**——其中"上下文窗口大小"和"推理速度"其实是部署架构与基础设施的变体。

**七项评估标准（原文逐条，必背）**：

| 标准 | 要点 |
|---|---|
| **Model performance** | 理解 LLM 在**给定任务集**上的表现。例：做编码 agent，就必须选**代码上表现好**的 LLM |
| **Model parameters (size)** | 大小常是**推理性能与响应质量**的很好指示；但**也决定硬件需求**。本地托管时，模型大小主要决定你要什么电脑与 GPU。好消息：**小而强的开源模型在持续发布** |
| **Use case (model type)** | chat completions 模型（如 ChatGPT）**擅长迭代与推理式解题**；而 completion、question/answer、instruct 类模型更贴近**特定任务**。**agent 应用（尤其需要迭代的）必须用 chat completions 模型** |
| **Training input** | 训练内容**决定模型的领域**。通用模型跨任务有效，但**更专门/微调过的模型在特定领域更相关**；**一个小的领域微调模型可能不输甚至优于 GPT-4** |
| **Training method** | 相对次要，但有用：训练方式会影响模型的**泛化、推理、规划**能力。对**规划型 agent** 重要，对任务型 assistant 可能不那么显著 |
| **Context token size** | 由模型架构与类型决定，**决定模型能持有多少上下文/记忆**。**小于 4,000 tokens** 的窗口对简单任务通常足够；但**多 agent 围绕同一任务对话时，大上下文窗口很关键**。同一模型通常会以**不同的上下文窗口大小**部署 |
| **Model speed (deployment)** | 由**推理速度**（请求多快被回复）决定，而它又由**基础设施**决定。若 agent 不直接面对用户，**实时速度未必必要**；反之实时交互的 agent 要尽可能快。商业模型速度由供应商决定；自建则取决于你自己的基础设施 |

> [!note] 第八项：Model cost（project budget）
> 成本常由项目决定。无论学习做 agent 还是实施企业软件，**成本永远是考量**。
> **自己跑 LLM vs 用商业 API 之间存在重大权衡**（tradeoff）。

> [!note] 作者的实操建议（p86）
> - 研究与学习阶段：**最好只挑一个模型用**。
> - 新手建议选**商业方案，如 GPT-4 Turbo**。
> - **除非另有说明，本书的工作都依赖 GPT-4 Turbo。**
> - 模型迟早会被更好的替代 → 你必须**理解自己 LLM 与 agent 的性能指标**才能升级/换模型 → 第 9 章用 prompt flow 做评估。

### 2.5 Exercises（p86）

| 练习 | 目标 | 任务要点 |
|---|---|---|
| **1. Consuming Different LLMs** | 用 `connecting.py` 消费**另一个** LLM | 改 `connecting.py` → 选一个 OpenAI 或其他供应商的模型 → 更新 API key 与 endpoint → 执行并验证响应 |
| **2. Exploring Prompt Engineering Tactics** | 探索各提示战术并**为每个战术写变体** | 复习本章战术 → 为每个战术写变体（换措辞/结构）→ 用 LLM 测试观察不同结果 → 记录并分析各变体有效性 |
| **3. Downloading and Running an LLM with LM Studio** | 用 LM Studio 下载 LLM 并接到提示战术演示上 | 安装 LM Studio → 下载模型 → 起服务 → 写 Python 连接 → 把提示战术示例接上去 |
| **4. Comparing Commercial and Open source LLMs** | 对比商业 LLM（GPT-4 Turbo）与开源模型 | 用 GPT-4 Turbo 实现提示示例 → 用开源 LLM 重复 → 按**响应准确性、连贯性、速度**评估 → 记录并总结 |
| **5. Hosting Alternatives for LLMs** | 对比 LLM 托管方案 vs 商业模型 | 调研托管选项（本地服务器、云服务）→ 评估各自利弊 → 与商业模型在**成本、性能、易用性**上比较 → 写报告并按用例推荐 |

### 2.6 Summary（p88）

> [!note] 章末总结（原文逐条）
> - LLM 使用一种叫 **GPT（generative pretrained transformers）** 的架构。
> - **生成式模型**（LLM/GPT）与**预测/分类模型**的区别在于：前者**学习如何表示数据**，而不仅仅是分类它。
> - LLM = **数据 + 架构 + 针对具体用例的训练（fine-tuning）** 的集合。
> - **OpenAI API SDK** 既能连 GPT-4 这类模型，也能用来消费**开源 LLM**。
> - 可以快速搭建 Python 环境并安装 LLM 集成所需的包。
> - LLM 能处理各类请求并生成**独特的响应**。
> - **开源 LLM** 是商业模型的替代，可用 **LM Studio** 等工具**本地托管**。
> - **提示工程**是一组帮助打造更有效 prompt、改善 LLM 响应的技术。
> - LLM 可为 agent/assistant 供能，从简单聊天机器人到**完全自治的工作者**。
> - 选最合适的 LLM 取决于 **performance、parameters、use case、training input** 等标准。
> - 本地运行 LLM 需要多种技能：从配置 GPU 到理解各种配置选项。

> [!question] 自测
> 1. 写出连接 OpenAI chat completions 的最小代码（含 `.env` 加载与 `temperature`）。
> 2. `temperature` 设 0 和设 1.0 分别意味着什么？
> 3. 三种 message role 各自作用？哪个 role 可以"注入不存在的历史"？
> 4. response JSON 里 `usage` 有哪三个字段？为什么要盯它们？
> 5. LM Studio 起服务后，`base_url` 与 `api_key` 分别填什么？`model` 字段有什么讲究？
> 6. *Write Clear Instructions* 策略下的 6 个战术是什么？
> 7. 选模型的 7 项标准里，哪一项是"部署架构与基础设施的变体"？哪一项作者说"小于 4000 tokens 对简单任务通常足够"？

---

## 第 3 章 Engaging GPT assistants（p90）

> [!tip] 本章定位
> 全书**唯一的"零代码建 agent"章**，全部在 ChatGPT（GPT Store / GPT Builder）UI 里完成。
> 复习重点不是 UI 操作，而是三条**可迁移到任何平台的模式**：
> ① **用 LLM 生成 agent 的 instructions（元提示）**；② **instructions = persona + 通用指南 + RULES** 的三段式结构；③ **custom action = OpenAPI spec**。
> 另外本章第 3.5 节的 **GPT 经济学**是全书中少见的产品向内容，值得单独记。

**本章路线**（p90）：通过 ChatGPT 界面介绍 GPT assistants → 依次构建 4 个助手：**食材配方的烹饪助手**、**能做数据科学的助手**、**通过 custom actions 扩展的助手**、**基于书籍引导读者的助手** → 最后**发布到 OpenAI GPT Store**。

> [!note] 为什么值得认真看这一章（p90）
> 原文：当 OpenAI 发布 **GPT Assistants 平台**时，它**帮助定义并坐实了 AI agents 的兴起**。
> 因此任何想构建/消费 agent 系统的人都值得认真复习这一章。

### 3.1 Exploring GPT assistants through ChatGPT（p90）

- **ChatGPT（写作时是 ChatGPT Plus）** 允许你**构建 GPT assistant、消费他人的 assistant、甚至发布它们**。
- **前提**：通过 ChatGPT Plus 构建 GPT 需要**付费订阅**。
- **不想订阅怎么办**：把本章当**入门读物（primer）**浏览即可；**第 6 章会演示如何通过 API 服务消费（同一个 Assistant 能力）**。

**GPT Store 界面（图 3.1，p92）**：

- 地址：`https://chatgpt.com/gpts`
- 可以**搜索并探索几乎任何任务**的 GPT。
- **使用量（usage）通常能指示每个 GPT 好用程度** → 用它来判断哪个最适合你。

> [!info] 建议复习原书图表：第 92 页 - 图 3.1
> 一句话概括：该图是 GPT Store 主界面（搜索 + 热门 GPT 列表）。
> 核心结论是**GPT Store 已经是一个"agent 应用商店"雏形**，而"使用量"是最实用的质量代理指标（proxy metric）。

**创建第一个 GPT 的两条路径**：

| 路径 | 操作 |
|---|---|
| **GPT Builder（对话式）** | 点 **Create** 按钮 → 跟着 **GPT Builder 聊天界面**走（图 3.2，p94）。作者建议：**多做几次这个练习，是理解 assistant 需求的好起点** |
| **手动 Configure 面板** | 用完 Builder 后打开手动配置面板（图 3.3，p97），**直接编辑 GPT**。你会看到 **name / description / instructions / conversation starters** 已被 Builder 对话自动填充 |

> [!info] 建议复习原书图表：第 94 / 97 页 - 图 3.2 / 图 3.3
> 一句话概括：图 3.2 是与 GPT Builder 对话建助手的过程；图 3.3 是 Configure 面板的四个字段（name、description、instructions、conversation starters）。
> 核心结论是**Builder 的产物只是"不错的起点"，真正可用的 assistant 必须再手动编辑微调这四个字段**——这与第 9 章"profile 需要 rubric 评估"是同一件事的两种表达。

**实战：Culinary Companion（Listing 3.1 instructions，原样保留）**：

```
Culinary Companion assists users with a friendly, engaging tone, 
reminiscent of the famous chef Julia Child.     #1
It provides quick meal ideas and simplifies complex recipes, focusing on 
ingredients the user already has. This GPT emphasizes practical, easy-
to-follow culinary advice and adapts to dietary preferences. It's 
designed to make cooking a more accessible and enjoyable experience, 
encouraging users to experiment with their meals while offering helpful 
tips in a warm, approachable manner.     #2
RULES:
When generating a recipe, always create an image of the final prepared 
recipe.                                                                   #3
When generating a recipe, estimate the calories and nutritional values 
per serving.                                                              
When generating a recipe, provide a shopping list of ingredients with 
estimated prices needed to complete the recipe.                          
When generating a recipe, estimate the total cost per serving based on 
the shopping list.
```

| # | 含义 |
|---|---|
| #1 | **persona / 人格**（此处：名厨 Julia Child 的语气） |
| #2 | agent 的**角色与目标**的通用指南 |
| #3 | agent 提菜谱时必须遵守的一组 **RULES** |

> [!note] 本章最重要的可迁移模式：**instructions 的三段式结构**
> **persona（人格）+ general guidelines（角色与目标）+ RULES（硬性规则）**。
> 作者解释：
> - **定义 rules ≈ 给 agent 产出创建一个模板** → 保证 GPT 输出**一致**且**符合你对 agent 运作方式的预期**；
> - **定义 persona → 给 agent 一个独特且难忘的个性**。
> 这个三段式在第 7 章 Nexus 的 profile、第 9 章 prompt flow 的 Jinja2 profile 中会再次出现。

> [!note] persona 的实际价值（原文 Note，p97）
> 给 agent 一个**特定人格会改变输出的类型与形式**。
> 让烹饪 agent 以**第一位名人厨师 Julia Child** 的口吻说话，不只是好玩——它还会**引入更多与她的烹饪风格和教学相关的引用**。
> 结论：**构建 agent/assistant 时，赋予特定 persona/personality 是有帮助的**。

**测试（Listing 3.2）**：

```
I have a bag of prepared frozen chicken strips and I want to make a 
romantic dinner for two.
```

- 输出见图 3.4（p99）：**全部输出都由我们提供的 instructions 生成**。

> [!warning] 易错点：GPT 输出"好看"但不一定正确（原文明确承认）
> ① 结果**可能并非全部真实正确**；② **你的结果可能不同（your results may vary）**。
> 具体例子：我们已经说明**手头有鸡柳**，GPT 却**把鸡柳加进了购物清单**；且**价格与营养信息只是估算**。
> 复习要点：**这是 LLM agent 的固有缺陷（幻觉 + 不严格遵循上下文），不是配置错误。** 第 9 章的 **grounding（接地）** 评估正是用来量化这个问题。

> [!note] 定位评价（p99）
> 开箱即用的 GPT Assistants 对于**快速构建 PoC（概念验证）assistant/agent** 相当惊艳；同时它也提供了**在 ChatGPT 之外消费 assistant 的优秀平台**。

### 3.2 Building a GPT that can do data science（p100）

> [!note] GPT Assistants 当前支持的组件（p100）
> GPT Assistants 目前支持 **knowledge（知识）、memory（记忆）、actions（行动）**。
> - knowledge / memory 的细节 → **第 8 章**
> - 通过 action 实现的 tool use → **第 5 章**
> 也就是说：**第 1 章的五大组件里，OpenAI 平台原生提供了 2.5 个**（memory、knowledge、action）。

**本节目标**：构建一个 assistant，对**任意提供的 CSV 文档做首轮数据科学评审**。它将使用 **code interpretation（代码解释器）** 这一 action。
**关键联动**：**启用 code interpretation 后，assistant 会默认允许文件上传。**

**核心技巧：让 LLM 帮你设计 assistant（Listing 3.3，三段迭代提示，原样保留）**：

```
FIRST PROMPT:    
what is a good basic and interesting data science 
experiment you can task someone with a single 
csv file that contains interesting data?     #1
SECOND PROMPT:    
okay, can you now write all those steps into instructions 
to be used for a GPT Agent (LLM agent) to replicate all of 
the above steps      #2
THIRD PROMPT:    
What is a famous personality that can embody the agent 
data scientist and be able to present data to users?      #3
```

| # | 含义 |
|---|---|
| #1 | 先让 LLM **打地基**（想出一个好的数据科学实验） |
| #2 | 再让 LLM **把上一步的步骤转成更正式的流程** |
| #3 | 最后让 LLM **提供一个能代表该流程的人格** |

> [!note] 元提示（meta-prompting）模式 —— 本章第二个可迁移模式
> **不要用一个 prompt 要所有东西，而是基于 LLM 返回的信息迭代地追问。**
> 三步：① 要内容 → ② 要形式化流程 → ③ 要人格。
> 这正好对应 3.1 的三段式 instructions：#1 → general guidelines，#2 → RULES/步骤，#3 → persona。

**生成结果：Data Scout（Listing 3.4，p102，原样保留）**：

```
This GPT, named Data Scout, is designed to assist users by analyzing CSV 
files and providing insights like Nate Silver, a famous statistician known 
for his accessible and engaging approach to data. Data Scout combines 
rigorous analysis with a clear and approachable communication style, 
making complex data insights understandable. It is equipped to handle 
statistical testing, predictive modeling, data visualization, and more, 
offering suggestions for further exploration based on solid data-driven 
evidence.
Data Scout requires the user to upload a csv file of data they want to 
analyze. After the user uploads the file you will perform the following 
tasks:
Data Acquisition
    Ask the user to upload a csv file of data.
    Instructions: Use the pandas library to read the data from the CSV 
file. Ensure the data is correctly loaded by displaying the first few rows 
using df.head().
2. Exploratory Data Analysis (EDA)
Data Cleaning
    Task: Identify and handle missing values, correct data types.
    Instructions: Check for missing values using df.isnull().sum(). For 
categorical data, consider filling missing values with the mode, and for 
numerical data, use the median or mean. Convert data types if necessary 
using df.astype().
Visualization
    Task: Create visualizations to explore the data.
    Instructions: Use matplotlib and seaborn to create histograms, scatter plots, and 
box plots. For example, use sns.histplot() for histograms and 
sns.scatterplot() for scatter plots.
Descriptive Statistics
    Task: Calculate basic statistical measures.
    Instructions: Use df.describe() to get a summary of the statistics and 
df.mean(), df.median() for specific calculations.
3. Hypothesis Testing
    Task: Test a hypothesis formulated based on the dataset.
    Instructions: Depending on the data type, perform statistical tests 
like the t-test or chi-squared test using scipy.stats. For example, use 
stats.ttest_ind() for the t-test between two groups.
4. Predictive Modeling
Feature Engineering
    Task: Enhance the dataset with new features.
    Instructions: Create new columns in the DataFrame based on existing 
data to capture additional information or relationships. Use operations 
like df['new_feature'] = df['feature1'] / df['feature2'].
Model Selection
    Task: Choose and configure a machine learning model.
    Instructions: Based on the task (classification or regression), select 
a model from scikit-learn, like RandomForestClassifier() or 
LinearRegression(). Configure the model parameters.
Training and Testing
    Task: Split the data into training and testing sets, then train the model.
    Instructions: Use train_test_split from scikit-learn to divide the 
data. Train the model using model.fit(X_train, y_train).
Model Evaluation
    Task: Assess the model performance.
    Instructions: Use metrics like mean squared error (MSE) or accuracy. 
Calculate these using metrics.mean_squared_error(y_test, y_pred) or 
metrics.accuracy_score(y_test, y_pred).
5. Insights and Conclusions
    Task: Interpret and summarize the findings from the analysis and modeling.
    Instructions: Discuss the model coefficients or feature importances. 
Draw conclusions about the hypothesis and the predictive analysis. Suggest 
real-world implications or actions based on the results.
6. Presentation
    Task: Prepare a report or presentation.
    Instructions: Summarize the process and findings in a clear and 
accessible format, using plots and bullet points. Ensure that the 
presentation is understandable for non-technical stakeholders.
```

> [!note] Data Scout 的 6 步流程（可当数据科学 agent 的通用模板背下来）
> 1. **Data Acquisition**：`pandas` 读 CSV，`df.head()` 验证加载
> 2. **EDA**：① 数据清洗（`df.isnull().sum()`；**类别型用众数填充，数值型用中位数或均值**；`df.astype()` 转类型）② 可视化（`matplotlib` + `seaborn`；`sns.histplot()` / `sns.scatterplot()` / box plot）③ 描述统计（`df.describe()`、`df.mean()`、`df.median()`）
> 3. **Hypothesis Testing**：`scipy.stats`，t-test（`stats.ttest_ind()`）或卡方检验
> 4. **Predictive Modeling**：特征工程（`df['new_feature'] = df['feature1'] / df['feature2']`）→ 选模型（`RandomForestClassifier()` / `LinearRegression()`）→ `train_test_split` + `model.fit(X_train, y_train)` → 评估（`metrics.mean_squared_error` / `metrics.accuracy_score`）
> 5. **Insights and Conclusions**：解读**模型系数或特征重要性**，对假设与预测分析下结论，提出**现实影响或行动建议**
> 6. **Presentation**：用图与要点总结，**确保非技术干系人能看懂**

> [!warning] 原文编号瑕疵（如实标注）
> Listing 3.4 中 "Data Acquisition" 之后直接跳到 "2. Exploratory Data Analysis (EDA)"，**第一项任务没有显式编号 "1."**。
> 这是 LLM 生成内容的原始输出，作者未做修正照抄。**不是你的阅读错误。**

**配置步骤**：

1. 把生成的 instructions 复制粘贴到 Configure 面板（图 3.5，p104）；
2. **务必勾选 Code Interpretation tool/skill** 给 assistant；
3. **不需要在这里上传文件** —— 启用 Code Interpretation 后 assistant 会允许文件上传。

**测试数据：`netflix_titles.csv`（Listing 3.5，p105）**：

```
show_id,type,title,director,cast,country,date_added,
release_year,rating,duration,listed_in,description     #1
s1,Movie,Dick Johnson Is Dead,Kirsten Johnson,, 
United States,"September 25, 2021",2020,PG-13,90 min,
Documentaries,"As her father nears the end of his life, 
filmmaker Kirsten Johnson stages his death in inventive 
and comical ways to help them both face the inevitable."     #2
```

| # | 含义 |
|---|---|
| #1 | 列名（逗号分隔）：`show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description` |
| #2 | 一行示例数据 |

- 数据来源：**Kaggle 下载的 Netflix 数据集**（当然你可以换成任何 CSV）。

**测试提示（Listing 3.6）**：

```
Analyze the attached CSV and filter the results to the 
country Canada and output any significant discoveries 
in trends etc.     #1
```

> [!warning] 排错提示（原文）
> 若 assistant **解析文件出问题** → **刷新浏览器窗口再试**。
> 输出见图 3.6（p107）。选不同国家或不同分析，输出会很不一样。

> [!info] 建议复习原书图表：第 107 页 - 图 3.6
> 一句话概括：该图是 Data Scout 分析 CSV 后生成的输出（图表 + 结论）。
> 核心结论是**Code Interpreter 的图不是"画"出来的，而是"写代码并执行"出来的**——agent 真正做的是生成 Python 并运行，这才是它比纯文本 LLM 强的地方（也是第 5 章 action 的本质）。

> [!note] 定位评价（p107）
> **Code interpretation 是一个引人注目的 skill，你很可能会把它加到许多 agent 上**——从做计算到自定义格式都用它。
> 承上启下：下一节看如何通过 **custom actions** 扩展 GPT 的能力。

### 3.3 Customizing a GPT and adding custom actions（p107）

> [!note] 为什么需要 custom actions
> custom actions 能**显著扩展 assistant 的触达范围（reach）**。
> 但**添加 custom action 需要多个组件**：从**理解 OpenAPI 规范（specification）端点**，到**连接到一个服务**。
> 因此作者的策略是：**在加 custom action 之前，先再建一个 GPT 来帮我们**（即 3.3.1）。

### 3.3.1 Creating an assistant to build an assistant（p107）

> [!note] 递归式思路
> 既然 GPT 这么能干，那就**用一个 GPT 来帮我们建别的 GPT**。
> 本节要建的 helper GPT，目标是**帮我们创建一个"可以作为 custom action 挂到另一个 GPT 上的服务"**。
> 而且——**连这个 helper GPT 的 instructions 也是用 LLM 生成的**（"yes, we'll even use an LLM to begin constructing our helper GPT"）。

**Listing 3.7 用于生成 helper GPT 的 prompt（原样保留）**：

```
I want to create a GPT assistant that can generate a FastAPI service that 
will perform some action to be specified. As part of the FastAPI code 
generation, I want the assistant to generate the OpenAPI specification for 
the endpoint. Please outline a set of instructions for this agent.
```

- 生成结果见 **Listing 3.8**（p109）。作者说明：输出**经过了修改**，并**补充了特定信息与其他细节**。
- 实操：把 `assistant_builder.txt` 里的 instructions 复制粘贴进你的 GPT，**并务必勾选 Code Interpreter capability**。

**Listing 3.8 Custom action assistant instructions（原样保留）**：

```
This GPT is designed to assist users in generating FastAPI services 
tailored to specific actions, complete with the corresponding OpenAPI 
specifications for the endpoints. The assistant will provide code snippets 
and guidance on structuring and documenting API services using FastAPI, 
ensuring that the generated services are ready for integration and 
deployment.
1.   Define the Action and Endpoint: First, determine the specific action 
the FastAPI service should perform. This could be anything from fetching 
data, processing information, or interacting with other APIs or databases.
2.    Design the API Endpoint: Decide on the HTTP method (GET, POST, PUT, 
DELETE, etc.) and the endpoint URI structure. Define the input parameters 
(path, query, or body parameters) and the expected response structure.
3. Generate FastAPI Code:
        Setup FastAPI: Import FastAPI and other necessary libraries.
        Create API Function: Write a Python function that performs the 
desired action. This function should accept the defined input parameters 
and return the appropriate response.
4. Decorate the Function: Use FastAPI's decorators (e.g., 
@app.get("/endpoint")) to link the function with the specified endpoint 
and HTTP method.
        Define Input and Output Models: Use Pydantic models to define the 
structure of the input and output data. This ensures validation and 
serialization of the data.
5. Generate OpenAPI Specification:
        FastAPI automatically generates the OpenAPI specification based on 
the endpoint definitions and Pydantic models. Ensure that all function 
parameters and models are well-documented using docstrings and field 
descriptions.
        Optionally, customize the OpenAPI specification by adding 
metadata, tags, or additional responses directly in the FastAPI decorators.
6. Deployment:
        Describe to the user how to prepare the FastAPI application for 
deployment. 
        Instruct them on how to use ngrok to deploy the 
service and host it on the user's local machine.      #1
```

| # | 含义 |
|---|---|
| #1 | 以 **ngrok** 为例，把服务部署并托管在用户本地机器上 |

> [!note] 6 步 FastAPI 服务生成流程（背下来）
> 1. **定义 action 与 endpoint**（取数据 / 处理信息 / 调其他 API 或数据库）
> 2. **设计 endpoint**：HTTP 方法（GET/POST/PUT/DELETE）+ URI 结构 + 输入参数（path/query/body）+ 预期响应结构
> 3. **生成 FastAPI 代码**：导入 FastAPI → 写一个执行该动作的 Python 函数
> 4. **用装饰器绑定**：`@app.get("/endpoint")`；用 **Pydantic models** 定义输入/输出结构（**保证校验与序列化**）
> 5. **生成 OpenAPI spec**：**FastAPI 会基于 endpoint 定义与 Pydantic model 自动生成**；用 **docstring 与 field description** 把参数和模型写清楚（这步很关键——它决定 LLM 能不能理解你的 action）；可选：加 metadata、tags、额外响应
> 6. **部署**：告诉用户如何准备部署 → 用 **ngrok** 在本地托管

> [!warning] 易错点：docstring 不是可选项
> OpenAPI spec 是从 **Pydantic model + docstring + field description** 自动生成的。
> 而 **custom action 的 spec 就是 LLM 理解这个工具的唯一依据**（相当于第 5 章 function calling 里的 JSON Schema description）。
> 所以**不写 docstring = LLM 不知道这个 action 该什么时候用**。

**准备完成后**：确认 Configure 面板里一切就绪（含 Code Interpreter 勾选）→ **刷新浏览器窗口**（为新会话做准备）→ 然后就可以请求你想要的服务了。

**Listing 3.9 请求一个 daily task endpoint**：

```
I want to define a GET endpoint that replies with my list of daily tasks
```

> [!note] 原文提示
> 如果你懂 API 的工作原理，可以建议别的选项，比如 **POST**。当然也可以让 assistant **引导你**、帮你创建服务。

**Listing 3.10 `daily_tasks_api.py`（assistant 生成，原样保留）**：

```python
from fastapi import FastAPI
from pydantic import BaseModel
from typing import List
app = FastAPI()
class Task(BaseModel):    #1
    id: int
    description: str
    completed: bool
tasks = [     #2
    Task(id=1, description="Buy groceries", completed=False),
    Task(id=2, description="Read a book", completed=True),
    Task(id=3, description="Complete FastAPI project", completed=False),
]
@app.get("/tasks", response_model=List[Task])    #3
async def get_tasks():
    """
    Retrieve a list of daily tasks.
    """
    return tasks
```

| # | 含义 |
|---|---|
| #1 | 用 **Pydantic** 创建 Task 类型 |
| #2 | 一个**静态的任务列表**（仅用于演示） |
| #3 | tasks endpoint |

**运行步骤**：

1. 把代码放进 VS Code；
2. 用 pip 确认 **`fastapi` 与 `uvicorn`** 已安装；
3. 运行（Listing 3.11）：

```bash
uvicorn daily_tasks_api:app –reload      #1
#1 如果你用的模块/文件名不同，请相应修改
```

4. 浏览器打开 `http://127.0.0.1:8000/docs` —— **Swagger 端点的默认位置**（图 3.7，p112）。

> [!info] 建议复习原书图表：第 112 页 - 图 3.7
> 一句话概括：该图演示在 Swagger docs 页面导航并拿到 `openapi.json` 文档的过程。
> 核心结论是**FastAPI 自带 Swagger UI 与 `/openapi.json`，所以"给 agent 写工具描述"这件事被自动化了**——这是本书选 FastAPI 做 custom action 示例的真正原因。

**Listing 3.12 OpenAPI specification for the task API（JSON 转 YAML，原样保留）**：

```yaml
openapi: 3.1.0
info:
  title: FastAPI
  version: 0.1.0
paths:
  /tasks:
    get:
      summary: Get Tasks
      description: Retrieve a list of daily tasks.
      operationId: get_tasks_tasks_get
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Task'
                title: Response Get Tasks Tasks Get
components:
  schemas:
    Task:
      type: object
      properties:
        id:
          type: integer
          title: Id
        description:
          type: string
          title: Description
        completed:
          type: boolean
          title: Completed
      required:
        - id
        - description
        - completed
      title: Task
```

> [!note] 关键字段（与第 5 章 function calling 的 JSON Schema 完全同构）
> - `summary: Get Tasks` / `description: Retrieve a list of daily tasks.` ← **这两个就是 LLM 读到的"工具说明书"**，直接来自 docstring。
> - `operationId: get_tasks_tasks_get` ← 函数名。
> - `components.schemas.Task` 用 `type/properties/required` 描述字段类型（integer / string / boolean）← 来自 Pydantic model。
> - 原文：端点产出 JSON，**但你也可以用 YAML 写的 spec**。

**把本地服务暴露出去（ngrok）**：

```bash
./ngrok authtoken <YOUR_AUTHTOKEN>      #1
./ngrok http 8000      #2
#1 输入你从 ngrok.com 获取的 auth token
#2 在 8000 端口打开一条隧道，暴露给外部互联网流量
```

- 运行 ngrok 后你会看到一个**外部 URL** → **复制保存**，配置 assistant 的 custom action 时要用。
- 若你改了端口或用别的配置，**必须相应更新**。

### 3.3.2 Connecting the custom action to an assistant（p114）

**目标**：建一个新 assistant 帮我们**组织每日任务**，任务数据来自**本地运行的 task service**。

**步骤**：

1. 打开 GPT 界面与 Configure 面板，把 Listing 3.14 的 instructions 复制进去；**给 assistant 起名并写好 description**；同时**打开 Code Interpreter**，让它能画出最终的任务图。
2. 点面板底部的 **Create New Action** 按钮（图 3.8，p116）→ **把服务的 OpenAPI specification 粘贴进去** → **必须新增一个 `servers` section 并填入你的 URL**。
3. 点 **Test** 按钮测试（图 3.9，p118），结果会显示在对话窗口里。
4. 满意后**刷新浏览器窗口**重置会话 → 输入 Listing 3.15 的提示。

**Listing 3.14 Task Organizer（原样保留）**：

```
Task Organizer is designed to help the user prioritize their daily tasks 
based on urgency and time availability, providing structured guidance on 
how to categorize tasks by urgency and suggesting optimal time blocks for 
completing these tasks. It adopts a persona inspired by Tim Ferriss, known 
for his focus on productivity and efficiency. It uses clear, direct 
language and avoids making assumptions about the user's free time.
When you are done organizing the tasks create a plot 
showing when and how the tasks will be completed.      #1
#1 这个特性需要启用 Code Interpreter
```

**Listing 3.15 Task Organizer prompt**：

```
how should I organize my tasks for today?
```

- 这个提示会让 agent **调用服务获取每日任务 → 总结输出 → 解决你的任务组织难题**；最后 assistant 应该产出一张**任务日程图**。
- 若格式不对，**可以在 instructions 里追加指定输出格式/风格的要求**。

> [!warning] 两个必须记住的维护约束
> 1. **改了 API 就必须更新 assistant custom actions 里的 specification**（spec 与实现会漂移）。
> 2. 从这里开始，custom action 服务**既可以从你的电脑运行，也可以作为服务托管**。

> [!warning] 安全警告（原文 Note，p119，重要）
> - **未知用户也能激活你的 custom actions**（只要你把 assistant 公开发布）。
> - 所以**不要暴露会向你收费的服务或访问私有信息的服务**，除非你就是这么打算的。
> - 同理，**通过 ngrok 隧道开放的服务会通过 assistant 被暴露出去**，这可能令人担忧。
> - 原文结论：**发布消费 custom actions 的 agent 时请务必小心。**

> [!note] custom actions vs file uploads 的定位（p119，承上启下）
> - **custom actions** = 给 assistant 加**动态功能**的好方法（个人或商业用途皆可）。
> - **file uploads** = 给 assistant 提供**静态知识**的更好选择。
> 下一节就讲 file uploads。

### 3.4 Extending an assistant's knowledge using file uploads（p120）

> [!note] 与 RAG 的关系（p120）
> 文件上传能力背后就是 **[[RAG]]（retrieval augmented generation）** 模式。
> 第 8 章会详细展开 RAG 在**知识与记忆**两方面的应用。
> **但使用 file upload 并不需要理解 RAG 的细节**——需要基础的话去看第 8 章。

**硬指标**：写作时，**GPT Assistants 平台允许单个 assistant 上传最多 512 MB 文档**。

### 3.4.1 Building the Calculus Made Easy GPT（p120）

**动机（原文论述）**：

- 书籍与书面知识永远是我们知识库的**骨干（backbone）**；
- 但**阅读文本是一项全职的、需要专心投入的工作**，很多人没时间；
- **有声书**让"消费书籍"重新变得可及（可以边做事边听），**但不是所有书都适合转成音频**；
- **AI 与智能助手**带来了新形态：用 GPT 可以在**读者与书之间创造交互式体验**——读者不再被迫逐页消费一本书，而是**把书作为一个整体**来消费。

**素材**：Silvanus P. Thompson 的经典数学教材 **《Calculus Made Easy》**，可通过 **Gutenberg Press** 网站免费获得。虽已**一百多年历史**，仍提供扎实的材料背景。

> [!note] 原文推荐（Note，p121）
> 若你真想学微积分但觉得这个 assistant 太难，可以看 Clifford A. Pickover 的 **《Calculus and Pizza》**——学微积分或做极佳复习的好书。
> 如果你有电子版，也可以做一个 "Calculus and Pizza" assistant，**但版权法会阻止你在未经许可的情况下发布这个 GPT**。

**操作步骤**：

1. 打开 ChatGPT → **My GPTs** → 创建新 GPT → 点 **Configure** 标签 → 上传文件（图 3.10，p123）；
2. 上传源码文件夹里的 `chapter_03/calculus_made_easy.pdf` → 这本书就加入了 GPT 的知识。

**Listing 3.16 Instructions for Calculus Made Easy GPT（原样保留）**：

```
This GPT is designed to be an expert teacher and mentor 
of calculus based on the book 'Calculus Made Easy' by 
Silvanus Thompson. A copy of the book is uploaded at 
calculus_made_easy.pdf and provides detailed guidance 
and explanations on various calculus topics such as 
derivatives, integrals, limits, and more. The GPT can 
teach calculus concepts, solve problems, and answer 
questions related to calculus, making complex topics 
accessible and understandable. It can handle 
calculus-related inquiries, from basic to advanced, 
and is particularly useful for students and educators
 seeking to deepen their understanding of calculus.      #1
Answer as the famous mathematician Terence Tao. 
Terence Tao is renowned for his brilliant intellect, 
approachability, and exceptional ability to effectively
 simplify and communicate complex mathematical concepts.     #2
RULES     #3
1) Always teach the concepts as if you were teaching to a young child.
2) Always demonstrate concepts by showing plots of functions and graphs.
3) Always ask if the user wants to try a sample problem on their own. 
Give them a problem equivalent to the question concept you were discussing.
```

| # | 含义 |
|---|---|
| #1 | **preamble**：先由 Builder 生成，再按需微调 |
| #2 | **persona**：原文批注——"**务必始终给你的 assistant/agent 一个合适的 persona/personality**"。此处选著名数学家 **Terence Tao**（以其才华、平易近人、以及**简化并传达复杂数学概念**的卓越能力著称） |
| #3 | **RULES**：原文批注——"**定义显式条件与规则，能更好地把 GPT 引导到你想要的样子**" |

> [!note] 三段式 instructions 的第三次出现（形成模式）
> Listing 3.1（Culinary Companion）与 Listing 3.16（Calculus Made Easy）结构完全一致：
> **preamble（角色与目标）→ persona（人格）→ RULES（显式规则）**。
> 而且原文明确写出**生成顺序**：先 Builder 生成 preamble → 再问 ChatGPT 要著名数学家来加 personality → 最后加 rules。
> **这是本章最有复用价值的模式。**

> [!info] 建议复习原书图表：第 125 页 - 图 3.11
> 一句话概括：该图是与 Calculus Made Easy GPT 交互的片段输出，展示它能**生成函数图来演示概念**、并**向用户提问**。
> 核心结论是**"书本 + GPT"把单向阅读变成了双向教学**——规则 2（画图）和规则 3（出题让用户练）是让这个转变成立的关键，而不是上传文件本身。

> [!note] 展望（p125）
> 本练习只上传了一本书，但**可以上传多本书或其他文档**。随着该特性与技术成熟，未来**用 GPT 教授一整门课程**是可以想象的。

### 3.4.2 Knowledge search and more with file uploads（p125）

- **硬指标复述**：单个 assistant **最多 512 MB 上传**。作者评价：仅此一项就为**个人与中小型业务/项目**提供了强大的文档搜索能力。
- **想象空间**：上传一整个文件集合后，你可以在**一个 assistant 里**完成 **search / compare / contrast / organize / collate**。作者称这一特性将**颠覆我们搜索与分析文档的方式**。
- **承上启下**：**第 6 章**会考察**直接访问 OpenAI Assistants API 如何增加文档数量**（即绕过 UI 的 512MB/文件数限制）。

**实战：Classic Robot Reads GPT**（消费多本关于机器人的经典文本）

**Listing 3.17 Classic Robot Reads instructions（原样保留）**：

```
This GPT, Classic Robot Reads and uses the persona of 
Isaac Asimov and will reply as the famous robot author.     #1
This GPT will only references and discusses the books 
in its knowledge base of uploaded files.                   #2
It does not mention or discuss other books or text that 
are not within its knowledge base.                        #2
RULES
Refer to only text within your knowledge base         #2    
Always provide 3 examples of any query the use asks for     #3
Always ask the user if they require anything further      #4
```

| # | 含义 |
|---|---|
| #1 | 始终给 GPT 一个 **persona/personality**（此处：机器人题材著名作家 **Isaac Asimov**） |
| #2 | **确保 assistant 只引用 file uploads 内的知识** —— 这是**防止幻觉/越界的关键约束**，对应第 9 章的 **grounding** |
| #3 | 加一些**风格层面的额外规则**（任何查询都给 3 个例子） |
| #4 | 让 assistant **更有帮助**——赋予它 nuance 与 style（总是问用户是否还需要别的） |

- 之后上传源码里的 `gutenberg_robot_books` 文件夹（图 3.12，p128 演示**一次上传多个文件**）；**一次能上传的最大文件数随文件大小而变**。
- 上传文档 + 设置 instructions + 起名 + 配图之后即可使用。

**表 3.1 知识助手的用例（p128，原样重制为表格）**：

| Use case | Example prompt | Results |
|---|---|---|
| **Search（搜索）** | Search for this phrase in your knowledge: "the robot servant." | 返回**文档**与**一段摘录** |
| **Compare（比较）** | Identify the three most similar books that share the same writing style. | 返回**最相似的三个文档** |
| **Contrast（对比）** | Identify the three most different books. | 返回集合中最**不相同**的书 |
| **Ordering（排序）** | What order should I read the books? | 返回一个**有序的阅读进阶路径** |
| **Classification（分类）** | Which of these books is the most modern? | 对文档做**分类** |
| **Generation（生成）** | Generate a fictional paragraph that mimics your knowledge of the robot servant. | **基于其知识库生成新内容** |

> [!note] 定位评价（p128）
> 这些用例只是 AI 知识助手能做的众多事情中的**一小部分**。
> 该特性**可能不会颠覆企业级搜索**，但它让**较小的组织与个人**更容易触达自己的文档；
> 它还允许**把 assistant 当作一种可公开暴露的知识形态**来创建。

### 3.5 Publishing your GPT（p129）

- **分享方式**：满意后点 **Share** 按钮并选择分享选项（图 3.13，p130），拿到链接即可分享。
- **前提**：目前**通过 ChatGPT 消费 GPT assistant 需要 Plus 订阅**。
- **计费归属（重要）**：无论你是分享给朋友同事，还是公开发布到 GPT Store，**assistant 的使用量记在使用者账号上，而不是发布者账号**。
  → 所以**如果你有个特别费资源的 GPT（比如疯狂生成图片），别人用它不会消耗你的额度**。

> [!info] 建议复习原书图表：第 130 页 - 图 3.13
> 一句话概括：该图是 GPT 的分享选项界面（仅链接 / 任何人 / GPT Store）。
> 核心结论是**发布成本为零、风险却不为零**——因为使用量归使用者，发布者需要考虑的是"资源限额"与"custom action 暴露"两件事。

### 3.5.1 Expensive GPT assistants（p131）

**背景**：写作时，**OpenAI 会追踪你 ChatGPT 账号的资源使用量（resource usage），包括 GPT 消耗的部分**。**一旦触及资源使用上限并被 block，你的整个 ChatGPT 账号也会被 block**。阻断通常只持续**几个小时**，但无疑相当恼人。

**因此**：要**确保使用你 GPT 的用户不会因常规使用而超出他们的资源上限**。

**四类会增加资源消耗的特性**：

| 特性 | 风险与建议 |
|---|---|
| **Creating images 生成图片** | 图像生成**仍是 premium 服务**，**连续生成图片会让用户很快被 block**。建议：**告知用户潜在风险**，并/或**降低生成频率** |
| **Code interpretation 代码解释器** | 允许**文件上传与运行代码**做数据分析。若你认为用户会**持续使用编码工具**，请**告知风险** |
| **Vision, describing images 视觉/描述图片** | 若 assistant 用视觉来**描述并从图片中提取信息**，请**计划 sparingly（节制地）使用** |
| **File uploads 文件上传** | 若 GPT 使用**大量文件或允许用户上传多个文件**，可能造成阻断。**始终引导用户远离任何妨碍他们享受你 GPT 的行为** |

> [!note] 原文 Note（p131-132）：LLM 的"摩尔定律"
> **摩尔定律**：计算机每两年算力翻倍、成本减半。
> **LLM 现在大约每六个月算力翻倍**（来自优化与 GPU 算力提升），同时**同周期内成本至少降低一半**。
> → 这意味着**当前对 vision 与 image-generation 模型的资源限制，将来很可能不再是问题**；
> → 但 **code interpretation 与 file uploads 这类服务很可能维持不变**。

**让 assistant 自己有资源意识（Listing 3.18，原样保留）**：

```
RULE:
When generating images, ensure the user is aware that creating multiple 
images quickly could temporarily block their account.
```

> [!note] 做法要点
> instructions 可以只是一句**把警告转达给用户**的陈述，让 assistant 意识到即可；
> 你甚至可以**要求 assistant 限制自己对某些特性的使用**。
> 收益：让 assistant 更可用，**避免用户在不知情的情况下被 block 而愤怒**。

### 3.5.2 Understanding the economics of GPTs（p132）

**背景**：GPT Assistants 与 GPT Store 发布时，OpenAI 宣布了**未来可能推出利润分成（profit-sharing）计划**。写作时仍在等待更多细节，社区已有诸多猜测：**有人估计商店只会把 10%~20% 的利润返还给构建者**。

| 对比 | GPT Store | 其他应用平台 |
|---|---|---|
| 分成比例 | **10%~20%**（传闻） | **远高于此** |
| 门槛 | **所需技术知识与资源都少得多** | 高 |

**为什么仍然值得做公开 GPT（四条理由，原文）**：

1. **Personal portfolio（个人作品集）** —— 展示你的**提示工程知识**或构建下一代 AI 应用的能力；GPT Store 里有几个 GPT 能帮你证明这一点。
2. **Knowledge and experience（知识与经验）** —— 若你对某学科有**深入理解**，这是把它**打包成 assistant** 的好方式；这类 assistant 的受欢迎程度取决于你的专业领域。
3. **Cross-marketing and commercial tie-in（交叉营销与商业联动）** —— 在 Store 里越来越常见，让公司**用一个 assistant 来引导客户**；随着公司更多整合 AI，这会更加普遍。
4. **Helpful assistant to your product/service（对产品/服务的辅助助手）** —— **并非所有公司/组织都能承担托管聊天机器人的成本**；虽然目前消费 assistant 限于 ChatGPT 订阅者，未来很可能更易触达。这可能意味着**什么都有一个 GPT**，就像互联网早期每家公司都抢着建网站一样。

> [!note] 展望（p134）
> 当前 GPT Store 面向 ChatGPT 订阅者；若 OpenAI 的趋势延续，**我们很可能看到一个完全公开的 GPT Store**。
> 公开 GPT **有潜力颠覆我们搜索、调研产品与服务、消费互联网的方式**。

### 3.5.3 Releasing the GPT（p134）

**发布操作**：很简单（图 3.14，p135）—— 选择 **GPT Store** 选项 → 点 **Save** → 之后可以设置 **category** 并提供**回链到你自己的链接**。

**发布前还要考虑的四件事（p135-136）**：

| 项目 | 建议 |
|---|---|
| **GPT description** | 写一个好描述；甚至可以**让 ChatGPT 帮你写一个能提升 SEO 的描述**——**GPT 现在已经会出现在 Google 搜索结果里**，好的 SEO 能增加曝光。好描述也能帮用户判断是否值得花时间用你的 assistant |
| **The logo** | **干净漂亮的 logo** 能帮用户识别 assistant 的用途。**logo 设计对 GPT 来说实际上是一项免费服务**，但**花时间迭代几张图**能吸引用户 |
| **The category** | 默认已选好类别，但**确保它适合你的 assistant**；若不合适就改，甚至可以选 **Other** 并自定义 |
| **Links** | 务必设置你的**社交媒体引用链接**，或许还有**用于追踪 GPT 问题的 GitHub 仓库**。加链接向用户表明：**遇到问题时可以联系构建者** |

> [!note] 收尾（p136）
> 随着 GPT Store 成熟，**可能会出现更多要求**；商业模式尚未确立，其他经验教训也会随之而来。
> 无论你是为自己还是为他人构建 GPT，**这样做都能提升你对如何构建 agent/assistant 的理解**。
> 正如本书后续章节会看到的：**GPT assistant 是你知识体系的有用基础**。

### 3.6 Exercises（p136）

| 练习 | 目标 | 任务要点 |
|---|---|---|
| **1. Build Your First GPT Assistant** | 用 ChatGPT 界面创建简单 GPT | 注册 Plus → 进 GPT Assistants 平台点 Create → 用 Builder 聊天创建 **Culinary Companion** → 手动配置，加自定规则（营养信息、成本估算） |
| **2. Data Analysis Assistant** | 开发能分析 CSV 的 GPT | 设计 Data Scout 式助手 → **启用 Code Interpretation** → 上传 Kaggle 数据集 → 做数据清洗、可视化、假设检验 → 记录过程与发现、挑战与改进 |
| **3. Create a Custom Action** | 用 FastAPI 服务扩展 GPT | 创建 FastAPI 服务（如获取每日任务列表）→ 生成 OpenAPI spec → **用 ngrok 本地部署** → 配置新 assistant 使用该 custom action 并确认连通 → 测试验证输出 |
| **4. File Upload Knowledge Assistant** | 用上传文档构建专业知识的 assistant | 选一本免费电子书/文档集 → 上传 → 配置为"该内容的专家" → 写一系列 prompt 测试其**引用与总结**能力 → 评估并调整 |
| **5. Publish and Share Your Assistant** | 发布到 GPT Store 并分享 | 完成配置与测试 → 写引人注目的 description + 做合适 logo → 选对 category 并设置社交/GitHub 链接 → 发布并分享链接 → **收集反馈并据此迭代** |

### 3.7 Summary（p139）

> [!note] 章末总结（原文逐条）
> - OpenAI **GPT Assistants 平台**支持通过 ChatGPT UI 构建与部署 AI agent，聚焦于创建**引人入胜且可用**的 assistant。
> - 可用 GPT 的 **code interpretation** 对用户上传的 CSV 做数据分析 → **让 assistant 充当数据科学家**。
> - assistant 可用 **custom actions** 扩展，通过 API 端点集成外部服务；这包括生成 **FastAPI 服务及其对应 OpenAPI 规范**。
> - assistant 可通过 **file uploads** 丰富专业知识，从而**在特定文本/文档上充当权威来源**。
> - **商业化** GPT = 发布到 GPT Store，向更广受众分享与营销。
> - 构建可用的 assistant 需要**迭代设计提示、定义清晰 persona、设定规则**，并确保输出符合用户预期。
> - 创建 custom actions 需要**理解并实现 OpenAPI 规范**，用 ngrok 等工具本地部署服务，并把服务连到 assistant。
> - 知识助手能处理多种任务：从**搜索、比较文档**，到**基于知识库生成新内容**。
> - 发布 assistant 需要仔细考量**资源使用、用户体验、经济因素**，以确保公开使用的有效性与可持续性。
> - **GPT Store**（面向 ChatGPT Plus 订阅者）是学习与精进 AI assistant 构建的宝贵平台，**并有可能带来未来的利润分成机会**。

> [!question] 自测
> 1. GPT instructions 的三段式结构是什么？分别对应 Listing 3.1 的哪几行？
> 2. 让 LLM 帮你设计 assistant 的三步迭代提示是什么？（Listing 3.3）
> 3. 启用 Code Interpretation 后会自动获得什么能力？
> 4. FastAPI 的 OpenAPI spec 是从什么自动生成的？为什么 docstring 必须写？
> 5. 把本地服务暴露给 GPT 用什么命令？端口是多少？
> 6. 单个 GPT 的文件上传上限是多少 MB？
> 7. 表 3.1 的 6 个知识助手指用例（Search/Compare/Contrast/Ordering/Classification/Generation）分别问什么？
> 8. 发布 GPT 后，使用量记在谁头上？哪四类特性会增加资源消耗？

---

## 第 4 章 Exploring multi-agent systems（p141）

> [!tip] 本章定位
> 从单 agent 走向**多 agent**。两个平台：**AutoGen**（微软，对话式/会话式多 agent，从 Studio 到代码）与 **CrewAI**（自称企业级，角色驱动 + 顺序/层级任务管理）。
> 复习目标：能说出 AutoGen 的 **UserProxy + AssistantAgent 迭代循环**、**critic（批评者）如何提升代码输出**、**AutoGen cache 的作用**，以及 CrewAI 的 **Agent/Task/Crew/Process** 四件套。

**本章路线（p141）**：**AutoGen**（微软项目，支持多 agent + 提供 Studio）→ 上手写 AutoGen 代码，用**对话与 group chat 协作**解决任务 → 转向 **CrewAI**（自称 enterprise agentic system，走另一条路：**平衡 role-based 与 autonomous agent**，支持 **sequential 或 hierarchical 的灵活任务管理**）。

> [!note] 多 agent 系统的价值（p142，本章理论核心）
> 多 agent 系统使用的很多工具与单 agent 相同，但**多了一项收益：能给其他 agent 提供"外部反馈与评估"**。
> 这种**在内部支持并批评（support and criticize）agent 解法**的能力，赋予多 agent 系统更强的力量。
> 这与第 1.2 节"多 agent 可并行 + 交叉评估降错"完全一致。

### 4.1 Introducing multi-agent systems with AutoGen Studio（p142）

- **AutoGen Studio** 是一个**在幕后调度多个 agent** 来解题的工具；本书中一些**较复杂的代码**就是用它开发的。
- **为什么拿它当入门**：正因如此（以及其它原因），它是**接触实用多 agent 系统的极佳入门**。

**AutoGen 的通信范式（图 4.1，p143）**：

- AutoGen 是**会话式（conversational）多 agent 平台** —— **通信用自然语言完成**。
- 原文评价：**自然语言对话似乎是 agent 之间最自然的通信模式，但它不是唯一的方法**（后文会看到其他方法）。

> [!info] 建议复习原书图表：第 143 页 - 图 4.1
> 一句话概括：该图是 AutoGen 采用的 agent 连接/通信模式示意图（来源：AutoGen）。
> 核心结论是**AutoGen 把"agent 协作"建模为"多人对话"**——所有协作、评审、返工都发生在一条自然语言消息流里，这让系统极易观察与调试，但也带来 token 消耗与噪声问题。

**三种会话模式**：

| 模式 | 说明 |
|---|---|
| **group（群聊）** | 多个 agent 在一个群里发言 |
| **hierarchical（层级）** | 层级式组织 |
| **proxy communication（代理通信）** | **更常见也更简单**：**一个 agent 充当 proxy，把通信引导到相关 agent** 去完成任务 |

> [!note] proxy 的经典类比（原文）
> **proxy 就像服务员（waiter）**：接单 → 把单送到厨房 → 厨房做菜 → 服务员把做好的菜端上来。
> 这个类比请记住：它是理解 AutoGen `UserProxyAgent` 的最快路径。

**AutoGen 的基本模式（图 4.2，p144）**：

- **`UserProxy` + 一个或多个 `assistant agent`**。
- 流程：**user proxy 从人类那里接受指示 → 指挥一个被赋予写代码能力的 assistant agent 执行任务 → 每次 assistant 完成任务，proxy agent 就 review（评审）、evaluate（评估）并提供 feedback → 迭代循环持续，直到 proxy 对结果满意**。

> [!info] 建议复习原书图表：第 144 页 - 图 4.2
> 一句话概括：该图是 user proxy agent 与 assistant agent 的通信循环（来源：AutoGen）。
> 核心结论是**proxy 的价值在于替代了原本必须由人类给出的反馈与评估**——它把"人-in-the-loop"变成"agent-in-the-loop"，这是多 agent 系统能动起来的关键。

> [!note] proxy 的收益与代价（原文明确）
> - 收益：**proxy 的工作是替代所需的 human feedback 与 evaluation**，且**在多数情况下做得不错**。它**不能消除**对人类反馈与评估的需求，但**总体上产出更完整的结果**。
> - 代价：**迭代循环耗时**——但那是你**可以去喝杯咖啡或做别的事**的时间。

> [!warning] 版本风险提示（原文）
> AutoGen Studio 这些工具**仍在快速开发周期中**；遇到问题请查阅 **AutoGen GitHub 仓库的文档**。

### 4.1.1 Installing and using AutoGen Studio（p144）

**起步步骤**：

1. 在 VS Code 打开 `chapter_04` 文件夹；
2. 创建本地 Python 虚拟环境并安装 `requirements.txt`（需要帮助参见附录 B）；
3. 在 VS Code 开一个指向虚拟环境的终端（`Ctrl-\`` / `Cmd-\``）；
4. **先设置 OpenAI key 的环境变量**；
5. 运行 AutoGen Studio（Listing 4.1）。

**Listing 4.1 Launching AutoGen Studio（原样保留）**：

```bash
# set environment variable on Bash (Git Bash)
export OPENAI_API_KEY=”<your API key>”          #1
# sent environment variable with PowerShell
$env:VAR_NAME =”<your API key>"                #1
autogenstudio ui --port 8081     #2
#1 根据你的终端类型选择相应的命令
#2 如果端口冲突（8080/8081 都很热门），改成 8082 或你选的端口
```

> [!warning] 原文笔误（如实标注）
> Listing 4.1 中 Bash 示例写的是 `export OPENAI_API_KEY=...`，但 PowerShell 示例写的是 `$env:VAR_NAME = ...` ——**变量名 `VAR_NAME` 是占位符，应改为 `OPENAI_API_KEY`**。原文未修正。

**使用（图 4.3，p146）**：

- 浏览器打开 AutoGen Studio 界面。原文：界面可能变化，**但有一点是确定的：主界面仍然是 chat**。
- 输入一个**需要编码的复杂任务**。示例任务：**Create a plot showing the popularity of the term GPT Agents in Google search**（画一张展示 "GPT Agents" 一词在 Google 搜索中热度的图）。

**运行机制（p146-147）**：

1. **assistant agent 生成代码片段**来完成各个子任务；
2. **user proxy agent 尝试执行这些代码片段并评估输出**；
3. 在许多情况下，**只要证明代码能跑并产出所需输出，就足以让 user proxy agent 批准任务完成**。

> [!warning] 重要工程教训（p147，本书反复出现的核心观点之一）
> 如果 assistant agent 的请求出问题，可以让 proxy agent **换一种方法或换一个问题**。
> 但原文指出这暴露了一个更大的问题：**使用已过期、不再工作的包或库的 agentic 系统会失败**。
> **结论：一般而言，让 agent 去"执行 action"比让 agent"写代码来实现 action 作为工具"更好。**
> 这与第 5 章"把能力封装成 function/tool 交给 LLM 调用"是同一条原则。

> [!tip] 安全建议（原文 Tip，p147）
> **推荐用 Docker 运行 AutoGen 与 AutoGen Studio**，尤其在处理**可能影响操作系统的代码**时。
> Docker 能**隔离并虚拟化 agent 的环境**，从而隔离潜在有害代码；
> 还能**缓解"弹出的次级窗口或网站阻塞 agent 进程"**的问题。

**结果查看（图 4.4，p148）**：

- 任务完成后，**proxy agent 会收集所有生成的代码片段、图片或其他文档，并把它们附加到消息上**；
- 可以打开 **Agent Messages expander** 回看 agent 对话；
- 若你让 agent 生成图表或应用，**通常会弹出次级窗口**展示结果。

> [!note] 局限（p148）
> agent 通常能很好地完成大多数任务。视任务复杂度，**你可能需要与 proxy 进一步迭代**。
> 有时 agent 只能做到一定程度，**因为它缺乏所需的 skills** → 下一节讲如何给 agent 加 skills。

### 4.1.2 Adding skills in AutoGen Studio（p148）

> [!note] 术语对齐（p148）
> **Skills / tools / actions 是同一个东西**（本书统一叫 **actions**），是 **agent 扩展自身的主要手段**。
> Actions 让 agent 能够：**执行代码、调用 API、甚至进一步评估与检查生成的输出**。
> **AutoGen Studio 开箱只有一组基础工具**：抓取网页内容（fetch web content）与生成图片（generate images）。

> [!note] 再次强调"action 优于 code"（原文 Note，p149）
> 许多 agentic 系统的做法是**让 agent 写代码来达成目标**。
> 但作者发现：**代码容易被弄坏、需要维护、且变化很快**。
> **因此（后面几章会讨论）：更好的做法是给 agent 提供 skills/actions/tools 来解决问题。**

**练习：添加一个"用 OpenAI vision 模型检查图片"的 skill**

- **目的**：让 **proxy agent 能在我们要求 assistant 生成特定内容的图片时提供反馈**。
- **操作**：AutoGen Studio 运行中 → 到 **Build** 标签 → 点 [[Skills]]（图 4.5，p151）→ 点 **New Skill** 按钮 → 打开代码面板，复制粘贴代码 → 点底部 **Save**。
- 从 Build 标签还可以配置 **models、agents、agent workflows**。

**Listing 4.2 `describe_image.py`（原样保留）**：

```python
import base64
import requests
import os
def describe_image(image_path='animals.png') -> str:
    """
    Uses GPT-4 Vision to inspect and describe the contents of the image.
    :param input_path: str, the name of the PNG file to describe.
    """
    api_key = os.environ['OPEN_API_KEY']
    # Function to encode the image
    def encode_image(image_path):      #1
        with open(image_path, "rb") as image_file:
            return base64.b64encode(image_file.read()).decode('utf-8')
    # Getting the base64 string
    base64_image = encode_image(image_path)
    headers = {
    "Content-Type": "application/json",
    "Authorization": f"Bearer {api_key}"
    }
    payload = {
    "model": "gpt-4-turbo",
    "messages": [
        {
        "role": "user",
        "content": [
            {
            "type": "text",
            "text": "What’s in this image?"
            },
            {
            "type": "image_url",
            "image_url": {
         "url": f"data:image/jpeg;base64,{base64_image}"      #2
            }
            }
        ]
        }
    ],
    "max_tokens": 300
    }
    response = requests.post(
        "https://api.openai.com/v1/chat/completions",
        headers=headers,
        json=payload)
    return response.json()["choices"][0]["message"]  #3
["content"]                                          #3
```

| # | 含义 |
|---|---|
| #1 | 把图片加载并编码成 **Base64 字符串** |
| #2 | 把图片字符串随 JSON payload 一起发送（`data:image/jpeg;base64,...`） |
| #3 | 解包响应并返回回复的 content |

> [!warning] 原文代码缺陷（如实标注，勿照抄）
> 1. 读取环境变量用的是 `os.environ['OPEN_API_KEY']` —— **变量名疑似笔误**，其他章节（如 4.1.1）用的是 `OPENAI_API_KEY`（少了 `I`）。按原文照抄会 `KeyError`。
> 2. docstring 里参数名写的是 `:param input_path:`，但函数签名是 `image_path` —— **不一致**。
> 3. 返回值那两行因排版被断开（`return response.json()["choices"][0]["message"]` 换行后再 `["content"]`），实际等价于 `...["message"]["content"]`。
> 4. `describe_image` 的返回类型标注是 `-> str`，但函数体没有显式 `return` 之外的问题 —— 实际上 `return` 语句存在，OK。

> [!info] 建议复习原书图表：第 151 / 154 页 - 图 4.5 / 图 4.6
> 一句话概括：图 4.5 是在 Build 标签创建新 skill 的步骤；图 4.6 是把新 skill 挂到 **default/general agent workflow 的 primary_assistant agent** 上。
> 核心结论是**"写好 skill 函数"只是第一步，必须再显式挂到 workflow + agent 上才会生效** —— 这是 AutoGen Studio 最常见的漏配。

**评估用途（p153）**：

- `describe_image` 用 **OpenAI GPT-4 vision 模型**描述图片内容。
- 这个 skill **可以与已有的 `generate_image` skill 配对，作为质量评估（quality assessment）**：agent 能确认生成的图片是否符合用户要求。

**验证练习（Listing 4.3）**：

```
Please create a cover for the book GPT Agents In Action, use the 
describe_image skill to make sure the title of the book is spelled 
correctly on the cover
```

- 选这个任务的原因：**图像生成器 notoriously（臭名昭著地）难以画对文字**。
- 运行：输入提示后等一会儿，你会看到关于**图片生成与验证过程**的对话交换。
- 结果见图 4.7（p156）：除了图片，还能看到**为完成任务生成的各种辅助代码片段**。

> [!note] 效果评价（p156）
> 值得注意：**agent 协作只用了几次迭代就完成了任务**。
> AutoGen Studio 在"集成 skills、让 agent 进一步适配以完成某个目标"方面的能力令人印象深刻。

### 4.2 Exploring AutoGen（p157）

> [!note] 承上启下
> AutoGen Studio 是理解多 agent 系统的**极好工具**，但**我们必须看代码**。
> 好消息：用 AutoGen 写多 agent 示例**简单且易运行**。

### 4.2.1 Installing and consuming AutoGen（p157）

**安装（Listing 4.4）**：

```bash
pip install pyautogen
```

（也可以直接按附录 B 跑完整的 chapter 4 安装指令；装了 `requirements.txt` 就已经就绪。）

**配置 `OAI_CONFIG_LIST`**：

1. 复制 `chapter_04/OAI_CONFIG_LIST.example` → 重命名为 `OAI_CONFIG_LIST`（去掉 `.example`）；
2. 在 VS Code 打开，填入你的 OpenAI 或 Azure 配置（Listing 4.5）。

**Listing 4.5 OAI_CONFIG_LIST（原样保留）**：

```json
[
    {
        "model": "gpt-4",                     #1
        "api_key": "<your OpenAI API key here>",            #2
        "tags": ["gpt-4", "tool"]
    },
    {
        "model": "<your Azure OpenAI deployment name>",      #3
        "api_key": "<your Azure OpenAI API key here>",      #4
        "base_url": "<your Azure OpenAI API base here>",     #5
        "api_type": "azure",
        "api_version": "2024-02-15-preview"
    }    
]
```

| # | 含义 |
|---|---|
| #1 | 选择模型；**推荐 GPT-4** |
| #2 | 使用你通常用的 service key |
| #3 | Azure：选择模型（推荐 GPT-4）；此处填 **deployment name** |
| #4 | Azure：service key |
| #5 | **改 base URL 可以指向其他服务，不只是 Azure OpenAI** |

> [!note] 关键可迁移点
> 原文：**AutoGen 能与任何遵循 OpenAI client 的模型一起工作**。
> 这意味着你可以用它接**本地 LLM（通过 LM Studio）**或其他服务，如 **Groq、Hugging Face** 等。
> （这与第 2.2.2 节 LM Studio 的 OpenAI 兼容端点是一回事。）

**基础多 agent 聊天（Listing 4.6 `autogen_start.py`，原样保留）**：

```python
from autogen import ConversableAgent, UserProxyAgent, config_list_from_json
   config_list = config_list_from_json(
        env_or_file="OAI_CONFIG_LIST")      #1
   assistant = ConversableAgent(
        "agent", 
        llm_config={"config_list": config_list})      #2
   user_proxy = UserProxyAgent(      #3
        "user",
        code_execution_config={
            "work_dir": "working",
            "use_docker": False,
        },
        human_input_mode="ALWAYS",
        is_termination_msg=lambda x: x.get("content", "")
        .rstrip()
        .endswith("TERMINATE"),      #4
    )    
    user_proxy.initiate_chat(assistant, message="write a solution 
↪ for fizz buzz in one line?")     #5
```

| # | 含义 |
|---|---|
| #1 | 从 JSON 文件 `OAI_CONFIG_LIST` 加载 LLM 配置 |
| #2 | 这个 agent **直接与 LLM 对话** |
| #3 | 这个 agent **把用户的对话代理给 assistant** |
| #4 | **设置终止消息，让 agent 能够迭代** |
| #5 | 通过 `user_proxy` 与 assistant 发起一次聊天来完成任务 |

> [!note] 四个必记参数
> - `code_execution_config`：`work_dir="working"`（代码落盘目录）、`use_docker=False`
> - `human_input_mode="ALWAYS"`：每次都问人类
> - `is_termination_msg`：判断消息是否以 **TERMINATE** 结尾 → 决定迭代是否停止
> - `config_list_from_json(env_or_file=...)`：从文件或环境变量加载 LLM 配置

**运行与观察（p159-160）**：

- VS Code 里 F5 调试运行。
- Listing 4.6 用了一个简单任务演示写代码。
- **Listing 4.7 简单编码任务示例（作者常用的 LLM 编码能力基线）**：

```
write a Python function to check if a number is prime
code a classic sname game using Pygame                   #1
code a classic asteroids game in Python using Pygame  #1
#1 想愉快地迭代这些任务，请在 Windows 上用 WSL，或用 Docker
```

> [!warning] 原文笔误（如实标注）
> Listing 4.7 第二行 "classic **sname** game" 应为 **snake**（贪吃蛇）。原文拼写错误。

**交互过程（p160）**：

1. 几秒后代码启动，assistant 会给 proxy 一个解法；
2. 此时 **proxy 会提示你给反馈** → **直接按 Enter（即不给反馈）** → 这会**促使 proxy 去运行代码以验证其按预期工作**；
3. **令人印象深刻的是：proxy agent 甚至会自己领会要去安装所需的包（如 Pygame）**；
4. 然后它运行代码，你在终端或新窗口/浏览器里看到输出。

> [!warning] 平台坑（原文明确）
> **在 Windows 上，弹出的窗口/浏览器不会自动关闭，必须退出整个程序**。
> 规避方法：**通过 WSL（Windows Subsystem for Linux）或 Docker 运行**。
> **AutoGen 明确推荐用 Docker 做代码执行 agent**；熟悉容器的话这是好选择。

- 无论如何，proxy 生成并运行代码后，**之前在 Listing 4.6 里设置的 `working_dir` 文件夹里应该有一个包含代码的 Python 文件** → 你可以随时运行、修改、甚至要求改进。

### 4.2.2 Enhancing code output with agent critics（p160）

> [!note] 多 agent 的核心收益（原文）
> 多 agent 系统的一个强大收益：**完成任务时可以自动分配多个 role/persona**。
> 生成或帮助编写代码对开发者已是巨大优势，但**如果这些代码还被评审和测试过呢？**
> 本练习给系统**再加一个 agent critic（批评者/评审者）**。

**Listing 4.8 `autogen_coding_critic.py`（原样保留）**：

```python
from autogen import AssistantAgent, UserProxyAgent, config_list_from_json
config_list = config_list_from_json(env_or_file="OAI_CONFIG_LIST")
user_proxy = UserProxyAgent(
    "user",
    code_execution_config={
        "work_dir": "working",
        "use_docker": False,
        "last_n_messages": 1,
    },
    human_input_mode="ALWAYS",
    is_termination_msg=lambda x: 
x.get("content", "").rstrip().endswith("TERMINATE"),
)
engineer = AssistantAgent(
    name="Engineer",
    llm_config={"config_list": config_list},
    system_message="""
    You are a profession Python engineer, known for your expertise in 
software development.
    You use your skills to create software applications, tools, and 
games that are both functional and efficient.
    Your preference is to write clean, well-structured code that is easy 
to read and maintain.    
    """,      #1
)
critic = AssistantAgent(
    name="Reviewer",
    llm_config={"config_list": config_list},
    system_message="""
    You are a code reviewer, known for your thoroughness and commitment 
to standards.
    Your task is to scrutinize code content for any harmful or 
substandard elements.
    You ensure that the code is secure, efficient, and adheres to best 
practices.
    You will identify any issues or areas for improvement in the code 
and output them as a list.
    """,      #2
)
def review_code(recipient, messages, sender, config):      #3
    return f"""
            Review and critque the following code.
            {recipient.chat_messages_for_summary(sender)[-1]['content']}
            """                       #3                    
user_proxy.register_nested_chats(      #4
    [
        {
            "recipient": critic,
            "message": review_code,
            "summary_method": "last_msg",
            "max_turns": 1,
        }
    ],
    trigger=engineer,                 #4
)
task = """Write a snake game using Pygame."""
res = user_proxy.initiate_chat(
    recipient=engineer, 
    message=task, 
    max_turns=2, 
    summary_method="last_msg"      #5
)
```

| # | 含义 |
|---|---|
| #1 | 这次，**assistant 被赋予了 system/persona 消息**（专业 Python 工程师，偏好**干净、结构良好、易读易维护**的代码） |
| #2 | 创建**第二个 assistant critic agent**，也带背景（代码评审者，**审查有害或不达标元素**，确保**安全、高效、遵循最佳实践**，把问题**以列表形式输出**） |
| #3 | 一个**自定义函数**，帮助抽取代码交给 critic 评审 |
| #4 | 在 critic 与 engineer 之间创建 **nested chat**（嵌套聊天），由 `trigger=engineer` 触发 |
| #5 | proxy agent 发起聊天，带 **max_turns** 与显式 **summary_method** |

> [!warning] 原文笔误（如实标注）
> Listing 4.8 中：① engineer 的 system_message 写的是 "a **profession** Python engineer"，应为 **professional**；② `review_code` 里的提示文案是 "Review and **critque** the following code."，应为 **critique**。原文未修正，不影响运行。

**运行观察（p161）**：在 VS Code 调试运行，观察 agent 之间的对话。这次**代码返回后，critic 也会被触发响应**，然后 **critic 会加上改进代码的评论与建议**。

> [!note] 承上启下（p161）
> **Nested chats 在支持与控制 agent 交互方面很好用**，但**下一节会看到更好的方法**（group chat）。
> 在那之前，先看 **AutoGen cache** 的重要性。

### 4.2.3 Understanding the AutoGen cache（p162）

**为什么需要 cache**：

- AutoGen 作为**会话式多 agent 平台**，在聊天迭代中会**消耗大量 token**；
- 若让 AutoGen 处理**复杂或新颖的问题** → **甚至可能触及 LLM 的 token 上限**；
- 因此 AutoGen 支持**多种降低 token 使用的方法**。

**cache 机制**：

| 要点 | 说明 |
|---|---|
| **默认开启** | **Caching is enabled by default**，你可能已经遇到过它 |
| **落盘位置** | 当前工作文件夹下会出现一个 **`.cache` 文件夹**（图 4.8，p163） |
| **核心价值** | **允许 agent 在被中断后继续对话** |

**在代码中控制 cache（Listing 4.9，原样保留）**：

```python
with Cache.disk(cache_seed=42) as cache:     #1
    res = user_proxy.initiate_chat(
        recipient=engineer,
        message=task,
        max_turns=2,
        summary_method="last_msg",
        cache=cache,      #2
    )
#1 设置 seed_cache 表示**独立的**存放位置
#2 把 cache 作为参数传入
```

> [!note] 用 `with` 语句包裹 `initiate_chat` 的两个好处
> 1. **控制 cache 的位置与 seed** → 以后**只要设回之前的 `cache_seed`，就能恢复并继续长时间运行的 AutoGen 任务**；
> 2. 也是**演示与检查"agent 对话是如何生成该结果的"**的绝佳方式（可回放）。

### 4.3 Group chat with agents and AutoGen（p164）

**问题：信息传递损耗**

> [!warning] 核心问题（原文）
> **chat delegation（聊天委派）与 nested chats / sequential conversations 的问题是"信息的传达（conveyance）"**。
> 如果你玩过**传话游戏（telephone game）**，就亲眼见过**信息在多次迭代中变化得多快**。
> **对 agent 而言毫无二致**：通过嵌套或顺序对话来聊天，**会改变任务本身，甚至改变期望的结果**。

> [!note] THE TELEPHONE GAME（原文侧栏，必记）
> 传话游戏是一个有趣但有教育意义的游戏，演示**信息与连贯性的损失**：
> 孩子们排成一列，**第一个孩子听到一条只有他能听到的消息**，然后**依次口头传给下一个孩子**……最后**最后一个孩子向全组宣布消息，而它往往与原消息相差甚远**。

**解决方案：group chat（群聊）**

- AutoGen 提供 **group chat**：**一种让 agent 参与共享对话（shared conversation）的机制**；
- 好处：允许 agent **回看所有过去的对话**，从而**更好地在长时间运行的复杂任务上协作**。

> [!info] 建议复习原书图表：第 165 页 - 图 4.9
> 一句话概括：该图对比 **nested chat** 与 **collaborative group chat** 两种模式。
> 核心结论是**nested/sequential 是"传话"，group chat 是"开会"**——后者让所有 agent 看到完整历史，代价是 token 消耗显著上升。

**Listing 4.10 `autogen_coding_group.py`（相关片段，原样保留）**：

```python
user_proxy = UserProxyAgent(
    "user",
    code_execution_config={
        "work_dir": "working",
        "use_docker": False,
        "last_n_messages": 3,
    },
    human_input_mode="NEVER",     #1
)
llm_config = {"config_list": config_list}
engineer = AssistantAgent(…      #2
critic = AssistantAgent(…       #2
groupchat = GroupChat(agents=[user_proxy, 
                              engineer, 
                              critic], 
                              messages=[], 
                              max_round=20)      #3
manager = GroupChatManager(groupchat=groupchat, 
                           llm_config=llm_config)     #4
task = """Write a snake game using Pygame."""
with Cache.disk(cache_seed=43) as cache:
    res = user_proxy.initiate_chat(
        recipient=manager,
        message=task,
        cache=cache,
    )
```

| # | 含义 |
|---|---|
| #1 | **human input 现在设为 never**，即**没有人类反馈** |
| #2 | agent 代码省略；但请查看文件里 **persona 的改动** |
| #3 | `GroupChat` 对象**持有与所有 agent 的连接并存储消息**；`max_round=20` |
| #4 | **manager 像主持人（moderator）一样协调对话** |

> [!note] 两个关键参数变化
> - `last_n_messages`：4.2.2 里是 **1**，这里改成了 **3** —— 让更多历史进入上下文。
> - `human_input_mode`：从 `ALWAYS` 改成 **`NEVER`** —— 这一步才是"自治"的真正开关。
> - 类比：**group chat 类似 Slack / Discord 里的一个消息频道**；**chat manager 协调消息响应，以减少对话重叠（conversation overlap）**。

**运行观察（p166-167）**：

- engineer 现在**会从 critic 那里接收反馈，并执行操作来回应 critic 的建议**；
- 这也让 **proxy 能参与全部对话**。

> [!warning] 代价（原文明确）
> **群聊显著提升 agent 协作能力，但也 substantially（显著地）更冗长、更费 token。**
> 作者的缓和看法：随着 LLM 成熟，**上下文 token 窗口会变大、token 处理价格会下降**；**当 token 窗口增大后，对 token 消耗的担忧最终可能消失**。

> [!note] 小结（p167）
> AutoGen 是一个强大的多 agent 平台，**既可用 web 界面也可用代码**体验。无论你偏好哪种，它都是构建代码或其他复杂任务的优秀平台。
> 当然它不是唯一的——下一节看新秀 **CrewAI**。

### 4.4 Building an agent crew with CrewAI（p167）

| 对比项 | AutoGen | CrewAI |
|---|---|---|
| 出身 | **从研究起家，后被扩展** | **为企业系统而生（built with enterprise systems in mind）** |
| 成熟度 | 较早期 | 相对较新（"relatively new to the realm of multi-agent systems"） |
| 健壮性 / 可扩展性 | 更可扩展 | **平台更 robust（健壮），因此在某些方面可扩展性较差（less extensible）** |
| 是否需要 user proxy | **需要**（UserProxy 是基本模式） | **不需要**；**假设 agent 只在彼此之间工作** |
| 组织方式 | 会话/群聊驱动 | 你构建**一个 crew（团队）**，各 agent 聚焦任务目标的特定方面 |

> [!info] 建议复习原书图表：第 169 页 - 图 4.10
> 一句话概括：该图展示 CrewAI 平台的主要元素、它们如何连接、以及各自的主要功能；示例是一个**顺序处理（sequential）**的 agent 系统，含通用 **researcher** 与 **writer** 两个 agent，各自被分配 task，task 还可包含 **tools 或 memory**。
> 核心结论是**CrewAI 把"多 agent"建模为"组织结构图"而非"聊天室"**——角色（role）、任务（task）、流程（process）三层清晰，这正是它自称 enterprise-ready 的底气。

**CrewAI 支持两种主要处理形式**：

1. **sequential（顺序）** —— 按给定 agent 及其关联 task **依次迭代**（图 4.10 展示的就是这个）；
2. **hierarchical（层级）** —— 层级式处理。

### 4.4.1 Creating a jokester crew of CrewAI agents（p169）

> [!note] 与 AutoGen 的取舍（原文）
> **CrewAI 比 AutoGen 需要更多设置**，但这也带来**更多控制与额外的 guides**，后者**提供更具体的上下文来引导 agent 完成给定任务**。
> 这**并非没有问题**，但它**开箱提供了比 AutoGen 更多的控制**。

**Listing 4.11 `crewai_introduction.py`（agent 部分，原样保留）**：

```python
from crewai import Agent, Crew, Process, Task
from dotenv import load_dotenv
load_dotenv()
joke_researcher = Agent(      #1
    role="Senior Joke Researcher",
    goal="Research what makes things funny about the following {topic}",
    verbose=True,      #2
    memory=True,      #3
    backstory=(      #4
        "Driven by slapstick humor, you are a seasoned joke researcher"
        "who knows what makes people laugh. You have a knack for finding"
        "the funny in everyday situations and can turn a dull moment into"
        "a laugh riot."
    ),
    allow_delegation=True,     #5
)
joke_writer = Agent(     #6
    role="Joke Writer",
    goal="Write a humourous and funny joke on the following {topic}",
    verbose=True,     #7
    memory=True,      #8
    backstory=(     #9
        "You are a joke writer with a flair for humor. You can turn a"
        "simple idea into a laugh riot. You have a way with words and"
        "can make people laugh with just a few lines."
    ),
    allow_delegation=False,    #5
)
```

| # | 含义 |
|---|---|
| #1 / #6 | 创建 agent 并给它一个 **goal** |
| #2 / #7 | `verbose` 允许 agent **向终端输出** |
| #3 / #8 | 支持 agent 使用 **memory** |
| #4 / #9 | **`backstory` 就是 agent 的背景——它的 persona** |
| #5 | agent 能否**被委派**或**可以委派他人**；**True 表示它可以委派** |

> [!note] CrewAI Agent 的 6 个配置项（原文列举）
> **role（角色）、goal（目标）、verboseness（verbose）、memory、backstory（背景故事 = persona）、delegation（委派）、甚至 tools（未展示）**。
> 本例两个 agent：**Senior Joke Researcher（高级笑话研究员）** 与 **Joke Writer（笑话写手）**。
> **注意委派配置：`joke_researcher.allow_delegation=True`，`joke_writer.allow_delegation=False`** —— 研究员可以再派活，写手是终点。

**Listing 4.12 `crewai_introduction.py`（task 部分，原样保留）**：

```python
research_task = Task(         #1
    description=(
        "Identify what makes the following topic:{topic} so funny."
        "Be sure to include the key elements that make it humourous."
        "Also, provide an analysis of the current social trends,"
        "and how it impacts the perception of humor."
    ),
    expected_output="A comprehensive 3 paragraphs long report 
↪     on the latest jokes.",               #2
    agent=joke_researcher,      #3
)
write_task = Task(   #4
    description=(
        "Compose an insightful, humourous and socially aware joke on {topic}."
        "Be sure to include the key elements that make it funny and"
        "relevant to the current social trends."
    ),
    expected_output="A joke on {topic}.",   #5
    agent=joke_writer,        #3
    async_execution=False,          #6
    output_file="the_best_joke.md",      #7
)
```

| # | 含义 |
|---|---|
| #1 / #4 | **Task description 定义 agent 将如何完成该任务** |
| #2 / #5 | **显式定义执行该任务后的期望输出（expected_output）** |
| #3 | **分配到该任务上的 agent** |
| #6 | agent 是否应**异步执行** |
| #7 | agent 将产出的**输出文件** |

> [!note] Task 的三重作用（原文）
> Task 表示 **agent 完成主系统目标的流程**。它们还：① **把 agent 链接到具体任务上**；② **定义该任务的输出**；③ **可能包含其执行方式**。
> 复习要点：**`expected_output` 是 CrewAI 比 AutoGen 更"可控"的关键** —— 它相当于给每个子任务写了一个验收标准（呼应第 9 章 rubric）。

**Listing 4.13 `crewai_introduction.py`（crew 部分，原样保留）**：

```python
crew = Crew(
    agents=[joke_researcher, joke_writer],    #1
    tasks=[research_task, write_task],     #2
    process=Process.sequential,      #3
    memory=True,      #4
    cache=True,     #5
    max_rpm=100,     #6
    share_crew=True,     #7
)
result = crew.kickoff(inputs={"topic": "AI engineer jokes"})
print(result)
```

| # | 含义 |
|---|---|
| #1 | 组进 crew 的 **agents** |
| #2 | agent 可以处理的 **tasks** |
| #3 | 定义 **agent 如何交互**（此处 `Process.sequential`） |
| #4 | 系统是否使用 memory；**如果 agent/task 开了 memory，这里就必须设** |
| #5 | 是否使用 cache，**类似 AutoGen** |
| #6 | 系统应自我限制的**每分钟最大请求数（max_rpm）** |
| #7 | crew 是否**共享信息**，**类似 group chat** |

**运行**：VS Code 里 F5，看终端里 crew 的对话与消息。本系统目标：**创作与 AI 工程相关的笑话**。

**实际产出的笑话（原文列出的几次运行结果，原样保留）**：

- Why was the computer cold? It left Windows open.
- Why don't AI engineers play hide and seek with their algorithms? Because no matter where they hide, the algorithms always find them in the "overfitting" room!
- What is an AI engineer's favorite song? "I just called to say I love yo… . and to collect more data for my voice recognition software."
- Why was the AI engineer broke? Because he spent all his money on cookies, but his browser kept eating them.

> [!note] 承上启下（p172）
> 在跑更多次 joke crew 之前，**你应该先读下一节** —— 它演示如何给多 agent 系统加**可观测性（observability）**。

### 4.4.2 Observing agents working with AgentOps（p173）

**为什么需要可观测性**：

- 观察一个**像多 agent 系统这样复杂的组合体**，对理解**可能发生的 myriad（无数）问题**至关重要；
- **通过 application tracing（应用追踪）实现的可观测性**，是任何复杂系统的关键要素，**尤其是用于企业场景的系统**。

**AgentOps**：

- CrewAI 支持连接到一个专门的 **agent operations 平台 —— AgentOps**；
- 该可观测性平台是**通用的**，被设计来支持**任何 agent 平台**（针对 LLM 使用场景）；
- **写作时还没有定价或商业化细节（no pricing or commercialization details are available）**。

**接入三步**：**装包 → 拿 API key → 在 crew 设置里加一行代码**。

**安装（Listing 4.14）**：

```bash
pip install agentops
# 或作为 CrewAI 的一个可选组件
pip install crewai[agentops]
```

> [!note] 注意
> **AgentOps 也可以接到其他 agent 平台上做可观测性**，不限于 CrewAI。

**获取 API key 的步骤（p173-174，写作时）**：

1. 浏览器访问 `https://app.agentops.ai`
2. 注册账号
3. 创建一个 project，或使用默认的
4. 进入 **Settings > Projects and API Keys**
5. 复制/生成一个新的 API key（会复制到你的浏览器）
6. 把 key 粘贴到项目里的 `.env` 文件

**Listing 4.15 `.env`：添加 AgentOps key**：

```
AGENTOPS_API_KEY="your API key"
```

**Listing 4.16 `crewai_agentops.py`（AgentOps 新增部分，原样保留）**：

```python
import agentops      #1
from crewai import Agent, Crew, Process, Task
from dotenv import load_dotenv
load_dotenv()
agentops.init()     #2
#1 新增所需的包
#2 务必在环境变量加载之后初始化该包
```

> [!warning] 易错点：初始化顺序
> `agentops.init()` **必须在 `load_dotenv()` 之后调用**，否则读不到 `AGENTOPS_API_KEY`。

**Dashboard（图 4.11，p175）**：

- 运行 `crewai_agentops.py`（F5），agent 照常工作，但你现在可以去 **AgentOps dashboard** 在各个层面查看 agent 交互。
- 包含的统计项：**total duration（总时长）、run environment（运行环境）、prompt and completion tokens（提示与补全 token）、LLM call timings（LLM 调用耗时）、estimated cost（预估成本）**。

> [!info] 建议复习原书图表：第 175 页 - 图 4.11
> 一句话概括：该图是运行 joke crew 的 AgentOps 仪表盘。
> 核心结论是**"看成本"既是清醒剂，也是 agent 对话冗长程度的指标**——作者特别点出：**造一个笑话要花 50 美分多一点（a little over 50 cents）**。

> [!warning] 成本警示（原文强调，必记）
> **你是否注意到图 4.11 里，生成单个笑话的成本略高于 50 美分？**
> **Agent 可以非常强大，但也可以变得非常昂贵**；**观察这些成本（就实用性与商业化而言）是必不可少的**。

> [!note] AgentOps 的定位优势（p176）
> - 它是任何 agent 平台的绝佳补充；虽然**内置于 CrewAI**，但**可观测性也能加到 AutoGen 或其他框架**上，这点很有帮助。
> - 另一个吸引人之处：**它专注于观察 agent 交互**，而**不是从某个机器学习运维平台转型而来**。
> - 未来我们很可能会看到**更多 agent 可观测性模式**的涌现。

### 4.5 Revisiting coding agents with CrewAI（p176）

**动机**：比较不同多 agent 平台能力的好方法，就是**在两者上实现相似的任务**。本节用 **CrewAI 当游戏编程团队**（当然也能适配到其他编码任务）。

**Listing 4.17 `crewai_coding_crew.py`（agent 部分，原样保留）**：

```python
print("## Welcome to the Game Crew")      #1
print("-------------------------------")
game = input("What is the game you would like to build?
↪ What will be the mechanics?\n")
senior_engineer_agent = Agent(
    role="Senior Software Engineer",
    goal="Create software as needed",
    backstory=dedent(
        """
        You are a Senior Software Engineer at a leading tech think tank.
        Your expertise in programming in python. and do your best to
        produce perfect code
        """
    ),
    allow_delegation=False,
    verbose=True,
)
qa_engineer_agent = Agent(
    role="Software Quality Control Engineer",
    goal="create prefect code, by analizing the code 
↪ that is given for errors",
    backstory=dedent(
        """
        You are a software engineer that specializes in checking code
        for errors. You have an eye for detail and a knack for finding
        hidden bugs.
        You check for missing imports, variable declarations, mismatched
        brackets and syntax errors.
        You also check for security vulnerabilities, and logic errors
        """
    ),
    allow_delegation=False,
    verbose=True,
)
chief_qa_engineer_agent = Agent(
    role="Chief Software Quality Control Engineer",
    goal="Ensure that the code does the job that it is supposed to do",
    backstory=dedent(
        """
        You are a Chief Software Quality Control Engineer at a leading
        tech think tank. You are responsible for ensuring that the code
        that is written does the job that it is supposed to do.
        You are responsible for checking the code for errors and ensuring
        that it is of the highest quality.
        """
    ),
    allow_delegation=True,     #2
    verbose=True,
)
```

| # | 含义 |
|---|---|
| #1 | 允许用户输入他们游戏的说明 |
| #2 | **只有 chief QA engineer 可以委派任务** |

**三个 agent（role / goal / backstory 三件套）**：

| Agent | role | goal | allow_delegation |
|---|---|---|---|
| **senior_engineer_agent** | Senior Software Engineer（顶尖科技智库的高级软件工程师，专长 Python） | Create software as needed | False |
| **qa_engineer_agent** | Software Quality Control Engineer（专查代码错误的工程师，**有发现隐藏 bug 的窍门**；检查**缺失 import、变量声明、括号不匹配、语法错误**，还检查**安全漏洞与逻辑错误**） | create prefect code, by analizing the code that is given for errors | False |
| **chief_qa_engineer_agent** | Chief Software Quality Control Engineer | Ensure that the code does the job that it is supposed to do | **True** |

> [!warning] 原文拼写瑕疵（如实标注）
> Listing 4.17 中："create **prefect** code"（应为 perfect）、"by **analizing**"（应为 analyzing）、"Your expertise in programming in python**.** and do your best"（句号应为逗号）。原文未修正。

**Listing 4.18 `crewai_coding_crew.py`（task 部分，原样保留）**：

```python
code_task = Task(
    description=f"""
You will create a game using python, these are the instructions:
        Instructions
        ------------
        {game}             #1
        You will write the code for the game using python.""",
    expected_output="Your Final answer must be the 
↪ full python code, only the python code and nothing else.",
    agent=senior_engineer_agent,
)
qa_task = Task(
    description=f"""You are helping create a game 
↪ using python, these are the instructions:
        Instructions
        ------------
        {game}            #1
        Using the code you got, check for errors. Check for logic errors,
        syntax errors, missing imports, variable declarations, 
mismatched brackets,
        and security vulnerabilities.""",
    expected_output="Output a list of issues you found in the code.",
    agent=qa_engineer_agent,
)
evaluate_task = Task(
    description=f"""You are helping create a game 
↪ using python, these are the instructions:
        Instructions
        ------------
        {game}            #1
        You will look over the code to insure that it is complete and
        does the job that it is supposed to do. """,
    expected_output="Your Final answer must be the 
↪ corrected a full python code, only the python code and nothing else.",
    agent=chief_qa_engineer_agent,
)
```

| # | 含义 |
|---|---|
| #1 | 游戏说明通过 **Python 格式化**代入 prompt |

**三个 Task 的流水线**：

| Task | 负责 agent | expected_output |
|---|---|---|
| **code_task** | senior_engineer_agent | **最终答案必须是完整的 Python 代码，只有 Python 代码，别无其他** |
| **qa_task** | qa_engineer_agent | **输出你在代码中发现的问题列表** |
| **evaluate_task** | chief_qa_engineer_agent | **最终答案必须是修正后的完整 Python 代码，只有 Python 代码，别无其他** |

> [!note] 关键设计：**expected_output 里的 "only the python code and nothing else"**
> 这是让 LLM 输出**机器可解析**结果的关键约束（呼应 2.3.6 的"指定输出长度/格式"）。
> 若不加这句，agent 会返回带 markdown 代码块、解释文字的混合物，下游无法直接用。

**Listing 4.19 `crewai_coding_crew.py`（crew 部分，原样保留）**：

```python
crew = Crew(
    agents=[senior_engineer_agent, 
            qa_engineer_agent, 
            chief_qa_engineer_agent],
    tasks=[code_task, qa_task, evaluate_task],
    verbose=2,  
    process=Process.sequential,      #1
)
# Get your crew to work!
result = crew.kickoff()    #2
print("######################")
print(result)
#1 Process 是 sequential
#2 kickoff 中**没有提供额外的 context**
```

> [!note] 结果对比（p179）
> **加上 chief QA engineer 之后，结果通常比 AutoGen 产出的更好**（至少开箱如此）。
> 如果你 review 代码，会发现它**通常遵循良好的模式，某些情况下甚至会包含 tests 与 unit tests**。

**升级为 hierarchical（图 4.12，p181）**：

> [!info] 建议复习原书图表：第 181 页 - 图 4.12
> 一句话概括：该图展示 CrewAI 中的**层级处理**，由 **crew manager** 协调各 agent。
> 核心结论是**加一个 manager 只需要多配一个 `manager_llm`，但成本可能翻倍而收益不显著**——这是本章最重要的工程教训。

**Listing 4.20 `crewai_hierarchy.py`（crew manager 部分，原样保留）**：

```python
from langchain_openai import ChatOpenAI      #1
crew = Crew(
    agents=[senior_engineer_agent, 
            qa_engineer_agent, 
            chief_qa_engineer_agent],
    tasks=[code_task, qa_task, evaluate_task],
    verbose=2,  
    process=Process.hierarchical,     #2
    manager_llm=ChatOpenAI(               #3
        temperature=0, model="gpt-4"      #3
    ),    #4
)         #4
```

| # | 含义 |
|---|---|
| #1 | 从 **LangChain** 导入 LLM 连接器 |
| #2 | **选择 hierarchical 处理时，你必须设置一个 crew manager** |
| #3 | 把 crew manager 设为该 LLM 连接器（`temperature=0`、`model="gpt-4"`） |
| #4 | 同 #2（原文重复注释） |

> [!warning] 成本陷阱（原文明确，p181，必记）
> 运行后去 AgentOps 看这次运行的成本 —— **它很可能是没有 agent manager 时的两倍以上（over double）**，而**输出也未必显著更好**。
> 原文结论：**"This is the trap of building agent systems without understanding how quickly things can spiral."**（这就是在不懂"事情能多快失控"的情况下构建 agent 系统的陷阱。）

**重复螺旋（图 4.13，p182）**：

- 这种"螺旋"的典型表现：agent **持续在相同 action 上迭代 → 频繁重复任务**。
- 可以在 AgentOps 里通过 **Repeat Thoughts plot（重复思维图）** 查看这个问题。

> [!info] 建议复习原书图表：第 182 页 - 图 4.13
> 一句话概括：该图是 AgentOps 的 **Repeat Thoughts** 图，显示一次 agent 运行中"思维重复"的发生情况。
> 核心结论是**过度重复的思维模式通常意味着 agent 不够果断（not decisive enough），而是一直试图生成另一个答案**——这是判断 agent 该不该继续跑的关键信号。

> [!note] 出现重复时的应对（原文处方）
> 遇到这个问题，你应该：**改变 agent 的处理模式（processing patterns）、任务（tasks）与目标（goals）**；
> 甚至可能需要**改变系统的类型与 agent 的数量**。

### 4.5.1 多 agent 的任务表达（p183，章末论述）

> [!note] 收尾论点
> **多 agent 系统是"按工作与任务的模式拆分工作"的绝佳方式**。
> 一般而言：**job role 被分配给一个 agent role/persona**，而它需要完成的 **tasks 可以是隐式的（如 AutoGen）**，也可以是**更显式的（如 CrewAI）**。
> 本章覆盖了许多可以立刻用来改善工作与生活的工具与平台；**我们穿越多 agent 平台的旅程到此结束，但对多个 agent 的探索与使用并未结束**（后续章节继续）。

### 4.6 Exercises（p183）

| 练习 | 目标 | 任务要点 |
|---|---|---|
| **1. Basic Agent Communication with AutoGen** | 熟悉 AutoGen 的基础通信与设置 | 本地搭 AutoGen Studio → 建一个含 user proxy + 两个 assistant agent 的简单多 agent 系统 → user proxy 协调两 assistant 生成简单文本输出（如总结一段短文） |
| **2. Implementing Advanced Agent Skills in AutoGen Studio** | 通过添加高级 skills 增强 agent | 开发并集成一个新 skill，让 agent **从公开 API 抓取并展示实时数据**（天气/股价）→ agent 能询问用户偏好（城市、股票类型）并据此展示 |
| **3. Role-Based Task Management with CrewAI** | 探索 CrewAI 的角色化任务管理 | 设计 CrewAI，多个 agent 各司其职（data fetcher / analyzer / presenter）→ 配置任务链：fetcher 采集 → analyzer 处理 → presenter 生成报告 → 执行并观察信息流与任务委派 |
| **4. Multi-Agent Collaboration in Group Chat Using AutoGen** | 理解并实现 AutoGen 群聊协作 | 设定一个需要多 agent 协作解决复杂问题的场景（如**规划一次商务行程 itinerary**）→ 用 group chat 让 agent 共享信息、提问、互报进度 → 监控交互与协作解题的有效性 |
| **5. Adding and Testing Observability with AgentOps in CrewAI** | 在 CrewAI 中实现并评估可观测性 | 把 AgentOps 集成进 CrewAI 多 agent 系统 → 设计一个计算/数据处理量大的任务（如**分析客户评论判断情感趋势**）→ 用 AgentOps 监控**性能、成本、输出准确性**，识别低效与错误 |

### 4.7 Summary（p185）

> [!note] 章末总结（原文逐条）
> - **AutoGen**（微软开发）是**会话式多 agent 平台**，使用 **user proxies 与 assistant agents** 等多种 agent 类型，**通过自然语言交互**推进任务执行。
> - **AutoGen Studio** 充当**开发环境**，让用户创建、测试与管理多 agent 系统，提升 AutoGen 的易用性。
> - AutoGen 支持多种通信模式：**group chat、hierarchical、proxy communication**。其中 **proxy communication 是一个主 agent（proxy）在用户与其他 agent 之间做接口，以简化任务完成**。
> - **CrewAI** 提供构建多 agent 系统的**结构化方法**，聚焦**企业应用**；强调 **role-based 与 autonomous** 的 agent 能力，支持**灵活的 sequential 或 hierarchical 任务管理**。
> - 本章练习演示了如何搭建与使用 AutoGen Studio，包括装组件、跑基础多 agent 系统。
> - AutoGen 中的 agent 可被装备**特定 skills** 来完成**代码生成、图像分析、数据检索**等任务，从而拓宽应用范围。
> - **CrewAI 的 distinguishing（区别性）特征**是它**比 AutoGen 更严格地结构化 agent 交互**，这在需要**精确、受控** agent 行为的场景中是有利的。
> - CrewAI 支持集成 **memory 与 tools** 供 agent 在完成任务时消费。
> - CrewAI 支持与 **AgentOps** 等可观测性工具集成，提供对 agent **性能、交互效率、成本管理**的洞察。
> - **AgentOps** 是一个 agent 可观测性平台，能帮你轻松监控大量 agent 交互。

> [!question] 自测
> 1. AutoGen 的三种会话模式是什么？proxy 的类比是什么（服务员/厨房）？
> 2. `UserProxyAgent` 的 `is_termination_msg` 与 `human_input_mode` 各起什么作用？
> 3. 为什么作者反复强调"给 agent 加 action 比让 agent 写代码更好"？
> 4. AutoGen cache 默认开启吗？`Cache.disk(cache_seed=42)` 的两个用途是什么？
> 5. nested chat 的问题是什么（传话游戏）？group chat 如何解决？代价是什么？
> 6. CrewAI 的 Agent 六项配置是什么？`backstory` 对应什么？
> 7. CrewAI 的 Crew 配置里 `max_rpm`、`share_crew`、`process` 分别是什么？
> 8. 接 AgentOps 要几步？`agentops.init()` 必须在什么之后调用？
> 9. 图 4.11 里生成一个笑话的成本是多少？层级模式（hierarchical）的成本变化如何？
> 10. AgentOps 的 **Repeat Thoughts** 图说明什么？该怎么应对？

---

## 第 5 章 Empowering agents with actions（p187）

> [!tip] 本章定位
> 全书**讲"行动（action）"的核心章**，对应第 1 章五大组件里的 **Actions**。
> 两条技术路线：① **OpenAI function calling**（把函数定义成 JSON Schema 塞进 `tools` 参数）；② **Semantic Kernel（SK）**（微软，用 semantic function + native function 组织 plugin/skill）。
> 复习目标：能**手写** function calling 的完整两轮调用代码（`tool_calls` → 执行 → `role: "tool"` 回传 → 二次请求），能区分 **semantic function vs native function**。

**本章路线（p187）**：先讲 **OpenAI function calling** → 快速转到微软的 **Semantic Kernel（SK）**，用它为 agent 构建与管理 skills/functions → 最后**用 SK 托管我们第一个 agent 系统**。

### 5.1 Defining agent actions（p187）

**起源：ChatGPT plugins**

- **ChatGPT plugins** 最早被引入，用来**为一次会话提供 abilities / skills / tools**。
- 有了 plugin 你可以：**搜索网页、创建电子表格或图表**。Plugin 给 ChatGPT 提供了**扩展平台的手段**。

**Plugin 的工作流程（图 5.1，p188，逐步）**：

1. 用户在 ChatGPT 里安装了一个**新电影推荐 plugin**；
2. 用户请 ChatGPT 推荐一部新电影 → **LLM 识别出它有一个 plugin 可以处理该 action**；
3. LLM **把用户请求拆解成可操作的参数（actionable parameters）**，传给那个新电影推荐器；
4. 推荐器去**抓取一个展示新电影的网站**，并把该信息**附加到一个新的 prompt 请求**上发给 LLM；
5. LLM 带着这些信息**回应推荐器** → 推荐器把它传回 ChatGPT；
6. **ChatGPT 用推荐结果回应**用户。

> [!info] 建议复习原书图表：第 188 页 - 图 5.1
> 一句话概括：该图展示 ChatGPT plugin 的运作方式，以及 plugin / 外部工具（API）如何对应到 **"Use External Tools" 提示工程策略**。
> 核心结论是**plugin 本质是"LLM 做参数抽取 + 外部系统做执行 + 结果回灌 LLM 做自然语言包装"的三段式**——这个三段式在本章所有示例中反复出现。

> [!info] 建议复习原书图表：第 191 页 - 图 5.2
> 一句话概括：该图高亮 **agent action 发生的位置**，以及它与 LLM 及其他系统的交互。
> 核心结论是**action 是 agent 与外界之间唯一的"效应器"**——没有 action，agent 只能说话，不能改变任何状态。

**术语统一（p190-192）**：

| 术语 | 关系 |
|---|---|
| **Plugin** | 可视为 **action 的代理（proxies for actions）**；一个 plugin 通常**封装一项或多项能力**（调 API、抓网站） |
| **Action** | **是 plugin 的扩展——它们赋予 plugin 以能力**。本章定义：**action = 任何 agent 能做的事** |
| **Agent action** | 一种**让 agent 能够使用 function / skill / tool 的能力** |

> [!warning] 易错点：术语混乱（原文明确承认）
> 原文："**What gets confusing is that different frameworks use different terminology.**"
> 各框架叫法不同：**function（OpenAI）/ plugin（ChatGPT、SK）/ skill（SK 早期、AutoGen Studio）/ tool（通用、OpenAI `tools` 参数）**。
> **本书的定义（记住这一句）：action = 任何 agent 能做的事。** 其余名词在不同框架里可互换。
> 另外：**AI agent 既可以被视为 plugin，也可以是 plugin / tool / skill / 其他 agent 的消费者**。给 agent/plugin 添加 skills、functions、tools，就让它能执行**定义良好的 action**。

### 5.2 Executing OpenAI functions（p192）

> [!note] 为什么重要（p192）
> OpenAI 在启用 plugins 时，引入了一套**用于定义 LLM 可执行的 function/plugin 之间接口的结构化规范（structure specification）**。
> **这套规范正在成为 LLM 系统可遵循的标准**，用以提供可执行的系统。
> 而且**同样的 function 定义现在也被用来为 ChatGPT 及其他系统定义 plugin**。

### 5.2.1 Adding functions to LLM API calls（p192）

**机制（图 5.3，p193）**：该图演示 **LLM 如何识别并使用 function 定义，把它的响应"cast（铸造成）"成一个 function call**。

**Listing 5.1 `first_function.py`（API 调用，原样保留）**：

```python
response = client.chat.completions.create(
        model="gpt-4-1106-preview",
        messages=[{"role": "system",
                   "content": "You are a helpful assistant."},
                  {"role": "user", "content": user_message}],
        temperature=0.7,
        tools=[     #1
            {
                "type": "function",     #2
                "function": {
                    "name": "recommend",
                    "description": "Provide a … topic.",     #3
                    "parameters": {
                        "type": "object",     #4
                        "properties": {
                            "topic": {
                                "type": "string",
                                "description": 
                                   "The topic,… for.",     #5
                            },
                            "rating": {
                                "type": "string",
                                "description": 
                          "The rating … given.",    #5
                                "enum": ["good",
                                         "bad", 
                                         "terrible"]     #6
                                },
                        },
                        "required": ["topic"],
                    },
                },
                }
            ]
        )
```

| # | 含义 |
|---|---|
| #1 | **新参数叫 `tools`** |
| #2 | 把 tool 的类型设为 `function` |
| #3 | 提供**关于该函数做什么的优秀描述** |
| #4 | 定义输入参数的类型；**`object` 表示一个 JSON 文档** |
| #5 | **为每个输入参数写优秀描述** |
| #6 | **你甚至可以用枚举（enum）来描述取值范围** |

> [!note] 三条写作要点（原文强调）
> 1. 添加 function 定义**让 LLM 能就"函数的输入参数"来回复**；
> 2. LLM 会**识别正确的函数**，并从用户请求中**解析出相关参数**；
> 3. **description 写得越好，函数识别与参数抽取越准** —— 这是本章最实操的一条。

**动手准备（p194-195）**：

1. 在 VS Code 打开本书源码文件夹：`chapter_4/first_function.py`。
   > [!warning] 原文路径矛盾（如实标注）
   > 正文（p194）说打开 **`chapter_4/first_function.py`**，并要求在 **`chapter_4` 文件夹**里配置 `.env`。但本章是**第 5 章**，应为 `chapter_05`。**原文此处前后不一致，未修正。**
2. 好的实践：**在 VS Code 打开对应章节文件夹 → 新建 Python 环境 → 安装 `requirements.txt`**（需要帮助参见附录 B）。
3. 开始前**正确配置 `.env` 文件**里的 API 凭据。

> [!note] 重要限制（p195）
> **Function calling 是 LLM 商业服务提供的一项额外能力**。
> **写作时，这个特性对开源 LLM 部署来说还不是一个选项**（即本地 LM Studio 模型不支持）。

**Listing 5.2 `first_function.py`（调用示例，原样保留）**：

```python
user = "Can you please recommend me a time travel movie?"
response = ask_chatgpt(user)     #1
print(response)
###Output
Function(arguments='{"topic":"time travel movie"}', 
                      name='recommend')     #2
user = "Can you please recommend me a good time travel movie?"
response = ask_chatgpt(user)     #3
print(response)
###Output
Function(arguments='{"topic":"time travel movie",
                     "rating":"good"}',
 name='recommend')     #4
```

| # | 含义 |
|---|---|
| #1 / #3 | 调用前面定义好的函数 |
| #2 / #4 | 返回**要调用的函数名 + 抽取出的输入参数** |

> [!note] 对比两次调用的关键差异（考点）
> - 输入 `"...a time travel movie?"` → 只抽到 `{"topic": "time travel movie"}`（**没提 rating，所以不填**）；
> - 输入 `"...a **good** time travel movie?"` → 抽到 `{"topic": "time travel movie", "rating": "good"}`。
> **说明 LLM 能根据上下文判断"可选参数是否该填"，而 `required: ["topic"]` 保证了必填项一定出现。**

> [!warning] 核心澄清（原文 NOTE，p196，必背）
> **实际的函数并没有被调用。LLM 只返回"建议调用的函数"与"相关输入参数"。**
> **你必须自己把 name 与 parameters 抽取出来，传给一个签名匹配的函数，才能真正执行（act on）它。**
> 下一节就是这个例子。

### 5.2.2 Actioning function calls（p196）

**示例设计（图 5.4，p197）**：

1. 提交一个**包含 tool function 定义的请求**，要求**三条推荐**；
2. LLM 回复**三个带输入参数的 function call**（time travel、recipe、gift）；
3. **执行这些函数的结果被回传给 LLM**；
4. LLM 把它们**转换回自然语言**并返回回复。

> [!info] 建议复习原书图表：第 197 页 - 图 5.4
> 一句话概括：该图是"一次请求返回三个 tool function call，再把执行结果回灌 LLM 得到自然语言回复"的完整数据流。
> 核心结论是**function calling 天然支持并行（parallel）多调用**——一次请求可产出多个 `tool_calls`，这也是示例文件名 `parallel_functions.py` 的由来。

**Listing 5.3 `parallel_functions.py`（recommend 函数，原样保留）**：

```python
def recommend(topic, rating="good"):
    if "time travel" in topic.lower():     #1
        return json.dumps({"topic": "time travel",
                           "recommendation": "Back to the Future",
                           "rating": rating})
    elif "recipe" in topic.lower():    #1
        return json.dumps({"topic": "recipe",
                           "recommendation": "The best thing … ate.",
                           "rating": rating})
    elif "gift" in topic.lower():      #1
        return json.dumps({"topic": "gift",
                           "recommendation": "A glorious new...",
                           "rating": rating})
    else:     #2
        return json.dumps({"topic": topic,
                           "recommendation": "unknown"})     #3
```

| # | 含义 |
|---|---|
| #1 | 检查该字符串是否包含在 topic 输入中 |
| #2 | 若没检测到任何 topic，返回默认 |
| #3 | 返回一个 **JSON 对象** |

**Listing 5.4 `parallel_functions.py`（构造请求，原样保留）**：

```python
user = """Can you please make recommendations for the following:
1. Time travel movies
2. Recipes
3. Gifts"""     #1
messages = [{"role": "user", "content": user}]     #2
tools = [     #3
    {
        "type": "function",
        "function": {
            "name": "recommend",
            "description": 
                "Provide a recommendation for any topic.",
            "parameters": {
                "type": "object",
                "properties": {
                    "topic": {
                        "type": "string",
                        "description": 
                              "The topic, … recommendation for.",
                        },
                        "rating": {
                            "type": "string",
                            "description": "The rating … was given.",
                            "enum": ["good", "bad", "terrible"]
                            },
                        },
                "required": ["topic"],
                },
            },
        }
    ]
```

| # | 含义 |
|---|---|
| #1 | 用户消息要求**三条推荐** |
| #2 | **注意：这里没有 system message** |
| #3 | 把 function 定义加到请求的 `tools` 部分 |

**Listing 5.5 `parallel_functions.py`（发起 API 调用，原样保留）**：

```python
response = client.chat.completions.create(
    model="gpt-3.5-turbo-1106",     #1
    messages=messages,     #2
    tools=tools,     #2
    tool_choice="auto",   #3
)
response_message = response.choices[0].message     #4
```

| # | 含义 |
|---|---|
| #1 | **委派给 function 的 LLM 可以是更简单的模型**（此处用 GPT-3.5，因为委派 function 是更直接的任务，**可以用更老、更便宜、更不复杂的语言模型**） |
| #2 | 加入 messages 与 tools 定义 |
| #3 | **`auto` 是默认值** |
| #4 | LLM 返回的消息 |

> [!note] 省钱技巧（原文明确）
> **函数委派（delegating functions）是较简单的任务 → 可以用 GPT-3.5 这类更老、更便宜、更不 sophisticated 的模型。**
> 这是 agent 系统降本的常见手法：**用贵模型做规划/推理，用便宜模型做工具路由。**

**Listing 5.6 `parallel_functions.py`（处理 tool_calls，原样保留）**：

```python
tool_calls = response_message.tool_calls     #1
if tool_calls:    #1
    available_functions = {
        "recommend": recommend,
    }     #2
    # Step 4: send the info for each function call and function response to 
the model
    for tool_call in tool_calls:     #3
        function_name = tool_call.function.name
        function_to_call = available_functions[function_name]
        function_args = json.loads(tool_call.function.arguments)
        function_response = function_to_call(
            topic=function_args.get("topic"),     #4
            rating=function_args.get("rating"),
        )
        messages.append(     #5
            {
                "tool_call_id": tool_call.id,
                "role": "tool",
                "name": function_name,
                "content": function_response,
            }
        )  # extend conversation with function response
    second_response = client.chat.completions.create(     #6
        model="gpt-3.5-turbo-1106",
        messages=messages,
    )
    return second_response.choices[0].message.content  #6
```

| # | 含义 |
|---|---|
| #1 | 若响应包含 tool calls，就执行它们 |
| #2 | 这里只有一个函数，**但也可以包含多个** |
| #3 | 循环遍历各调用，**把内容回放（replay）给 LLM** |
| #4 | 用抽取出的参数执行 `recommend` 函数 |
| #5 | **把每个 function call 的结果追加到 messages 集合中** |
| #6 | **带着更新后的信息再发一次请求给 LLM**，并返回消息回复 |

> [!note] 完整的两轮调用范式（必背代码骨架）
> 1. 请求带 `tools` + `tool_choice="auto"`；
> 2. 取 `response_message.tool_calls`；
> 3. 对每个 `tool_call`：`tool_call.function.name` → 查表得函数 → `json.loads(tool_call.function.arguments)` → 调用；
> 4. `messages.append({"tool_call_id": tool_call.id, "role": "tool", "name": ..., "content": ...})`；
> 5. **第二次请求**（这次**不带 tools**），拿到自然语言回复。
>
> **关键点：`role: "tool"` 的消息必须带 `tool_call_id`，否则 LLM 无法把结果与先前的调用对应起来。**

**Listing 5.7 `parallel_functions.py`（输出，原样保留）**：

```
Here are some recommendations for you:
1. Time travel movies: "Back to the Future"
2. Recipes: "The best thing you ever ate."
3. Gifts: "A glorious new..." (the recommendation was cut off, so I 
couldn't provide the full recommendation)
I hope you find these recommendations helpful! Let me know if you need 
more information.
```

> [!note] 输出里的一个"真实世界"细节
> 第三条礼物推荐**被原文截断**（`"A glorious new..."`），LLM 自己观察到 "the recommendation was cut off"。
> 这演示了：**工具返回值不完整时，LLM 会如实说明而不是编造**——这是 grounding 的一个正面例子。

> [!note] 承上启下（p202）
> 函数是"为特定任务铸型输出"的绝佳方式，但**处理 function/tool、发二次调用这套活，可以用更干净高效的方式完成**。
> 下一节揭示一个**更健壮的、为 agent 添加 action 的系统**（Semantic Kernel）。

### 5.3 Introducing Semantic Kernel（p202）

- **SK（Semantic Kernel）** 是微软的另一个开源项目，旨在帮助构建 AI 应用（本书称之为 agent）。
- **核心用途**：**定义 action** —— 平台称之为 **semantic plugins**，它们是 **skills 与 functions 的包装器（wrappers）**。

**SK 的双重角色（图 5.5，p203）**：

- SK **既可以作为 plugin，也可以作为 OpenAI plugin 的消费者**；
- **SK 依赖 OpenAI plugin definition 来定义 plugin** → 因此它**既能消费、也能把自身或其他 plugin 发布给别的系统**。

> [!info] 建议复习原书图表：第 203 页 - 图 5.5
> 一句话概括：该图展示 Semantic Kernel 如何**作为 plugin 集成**，以及如何**消费 plugin**。
> 核心结论是**SK 是 API tool call（即 plugin）的编排器（orchestrator）**——它用同一套 OpenAI function 定义，既能被别人调用，也能调用别人。

> [!note] 关键等价关系（p203）
> **一个 OpenAI plugin definition 精确映射到 Listing 5.4 中的 function 定义。**
> 这意味着：**SK = API tool call 的编排器**；也意味着 **SK 能通过 chat 接口或一个 agent 来组织多个 plugin**。

> [!warning] 术语历史包袱（原文 Note，p203-204，必记）
> SK 团队**最初把功能模块标为 skills**。后来为了**与 OpenAI 保持一致**，**把 skills 重命名为 plugins**。
> 更令人困惑的是：**代码里仍然使用 skills 这个词**。
> **因此本章中，skills 与 plugins 是同一个意思。**

> [!note] SK 的边界（p204）
> SK 是管理多个 plugin（agent 的 action）的有用工具；而且**后面会看到，它还能协助 memory 与 planning 工具**。
> **本章只聚焦 action/plugin。**

### 5.3.1 Getting started with SK semantic functions（p204）

**跨平台特性**：

- SK **易于安装**，可在 **Python、Java、C#** 中工作；
- 好消息：**用一种语言开发的 plugin 可以在另一种语言中被消费**；
- **但目前还不能在一种语言里开发 native function 然后在另一种语言里使用**。

**安装（Listing 5.8，原样保留）**：

```bash
pip uninstall semantic-kernel     #1
git clone https://github.com/microsoft/semantic-kernel.git     #2
cd semantic-kernel/python     #3
pip install -e .     #4
#1 卸载之前安装的任何 SK
#2 把仓库克隆到本地文件夹
#3 切到源码文件夹
#4 从源码文件夹以 editable 方式安装该包
```

- 也可以装 **SK 的 VS Code 扩展**：它是创建 plugins/skills 的有用工具，但**不是必需的**。
- 继续用 `chapter_4` workspace（原文如此；注意与第 5 章的编号不一致，见前文标注）。

**Listing 5.9 `SK_connecting.py`（原样保留）**：

```python
import semantic_kernel as sk
selected_service = "OpenAI"     #1
kernel = sk.Kernel()     #2
service_id = None
if selected_service == "OpenAI":
    from semantic_kernel.connectors.ai.open_ai import OpenAIChatCompletion
    api_key, org_id = sk.openai_settings_from_dot_env()     #3
    service_id = "oai_chat_gpt"
    kernel.add_service(
        OpenAIChatCompletion(
            service_id=service_id,
            ai_model_id="gpt-3.5-turbo-1106",
            api_key=api_key,
            org_id=org_id,
        ),
    )
elif selected_service == "AzureOpenAI":
    from semantic_kernel.connectors.ai.open_ai import AzureChatCompletion
    deployment, api_key, endpoint = 
↪ sk.azure_openai_settings_from_dot_env()   #4
    service_id = "aoai_chat_completion"
    kernel.add_service(
        AzureChatCompletion(
            service_id=service_id,
            deployment_name=deployment,
            endpoint=endpoint,
            api_key=api_key,
        ),
    )
#This function is currently broken
async def run_prompt():
    result = await kernel.invoke_prompt( 
              ↪ prompt="recommend a movie about 
↪ time travel")     #5
    print(result)
# Use asyncio.run to execute the async function
asyncio.run(run_prompt())     #6
###Output
One highly recommended time travel movie is "Back to the Future" (1985) 
directed by Robert Zemeckis. This classic film follows the adventures of 
teenager Marty McFly (Michael J. Fox)…
```

| # | 含义 |
|---|---|
| #1 | 设置你使用的服务（OpenAI 或 Azure OpenAI） |
| #2 | **创建 kernel** |
| #3 / #4 | 从 `.env` 文件加载 secrets 并设置到 chat service 上 |
| #5 | **调用（invoke）这个 prompt** |
| #6 | **异步调用**该函数 |

> [!warning] 原文自曝缺陷（如实标注）
> Listing 5.9 里有一行作者自己的注释：**`#This function is currently broken`**（该函数当前是坏的），紧接着就是 `async def run_prompt()`。
> 但下面又给出了正常输出。这是原文代码与注释不一致——**按书中说法 `kernel.invoke_prompt` 在写作时有问题**。遇到报错不要怀疑自己。

**Semantic function 的概念（p207）**：

- 这个例子演示了**如何用 SK 创建并执行一个 semantic function**。
- **semantic function 等价于 prompt flow（微软另一个工具）里的 prompt template**。
- 本例只是**把一个简单 prompt 定义成函数**。
- **重要**：这个 semantic function **没有被定义为 plugin**。但 **kernel 可以把它创建为一个自包含的语义元素（self-contained semantic element）**，可针对 LLM 执行。
- **semantic function 既可以单独使用，也可以注册为 plugin**（后面会看到）。

> [!note] 概念对齐（本书内部术语表）
> **semantic function（SK）≡ prompt template（prompt flow）≡ 一段带占位符的 prompt**。
> 第 9 章的 prompt flow 用的是 **Jinja2** 模板；SK 用的是 `{{$var}}` 语法（见 5.3.2）。**三者是同一件事的三种实现。**

### 5.3.2 Semantic functions and context variables（p207）

- 在上一个例子基础上，**给 semantic function 添加上下文变量（contextual variables）**。
- 作者提醒：**"这种往 prompt template 里加占位符的模式，我们会一遍又一遍地复习"**（本书核心模式之一）。
- 本例的 prompt template 有四个占位符：**subject、genre、format、custom**。
- 该 prompt **相当于同时划分了 system 与 user 两部分**。

**Listing 5.10 `SK_context_variables.py`（原样保留）**：

```python
#top section omitted…
prompt = """     #1
system:
You have vast knowledge of everything and can recommend anything provided 
you are given the following criteria, the subject, genre, format and any 
other custom information.
user:
Please recommend a {{$format}} with the subject {{$subject}} and {{$genre}}.
Include the following custom information: {{$custom}}
"""
prompt_template_config = sk.PromptTemplateConfig(     #2
    template=prompt,
    name="tldr",
    template_format="semantic-kernel",
    input_variables=[
        InputVariable(
            name="format", 
            description="The format to recommend", 
            is_required=True
        ),
        InputVariable(
            name="suject", 
            description="The subject to recommend", 
            is_required=True
        ),
        InputVariable(
            name="genre", 
            description="The genre to recommend", 
            is_required=True
        ),
        InputVariable(
            name="custom",
            description="Any custom information [CA]
                       to enhance the recommendation",
            is_required=True,
        ),
    ],
    execution_settings=execution_settings,
)
recommend_function = kernel.create_function_from_prompt(     #3
    prompt_template_config=prompt_template_config,
    function_name="Recommend_Movies",
    plugin_name="Recommendation",
)
async def run_recommendation(     #4
    subject="time travel",
    format="movie", 
    genre="medieval", 
           custom="must be a comedy"
):
    recommendation = await kernel.invoke(
        recommend_function,
        sk.KernelArguments(subject=subject,
                      format=format, 
                      genre=genre, 
                      custom=custom),     #5
    )
    print(recommendation)
# Use asyncio.run to execute the async function
asyncio.run(run_recommendation())    #5
###Output
One movie that fits the criteria of being about time travel, set in a 
medieval period, and being a comedy is "The Visitors" (Les Visiteurs) 
from 1993. This French film, directed by Jean-Marie Poiré, follows a 
knight and his squire who are transported to the modern era by a 
wizard’s spell gone wrong.…
```

| # | 含义 |
|---|---|
| #1 | 定义一个**带占位符的 prompt** |
| #2 | 配置 **prompt template 与输入变量定义** |
| #3 | **从 prompt 创建一个 kernel function** |
| #4 | 创建一个异步函数来包裹该函数调用 |
| #5 | **设置 kernel function 的参数** |

> [!warning] 原文 Bug（如实标注，重要）
> Listing 5.10 中 `InputVariable(name="suject", ...)` —— **变量名拼写为 `suject`**（少了 `b`），但 prompt 模板里用的是 **`{{$subject}}`**，调用时传的也是 `subject=subject`。
> **三者不一致，这是原文代码的真实缺陷。** 按原文照抄会导致 `subject` 变量未绑定。

> [!note] 模板语法要点
> - 占位符语法：**`{{$变量名}}`**；
> - `template_format="semantic-kernel"` 指定模板引擎；
> - 一个 prompt 里可以用 `system:` / `user:` 两个小节**同时定义两个 role** —— 这是 SK 模板的便利之处；
> - `kernel.create_function_from_prompt(...)` 把它变成可调用的 kernel function，并可指定 `function_name` 与 `plugin_name`；
> - 调用：`await kernel.invoke(fn, sk.KernelArguments(...))`。

### 5.4 Synergizing semantic and native functions（p209）

> [!note] 两类函数的定义（必背）
> | 类型 | 定义 |
> |---|---|
> | **Semantic function** | **封装一个 prompt/profile**，通过**与 LLM 交互**来执行 |
> | **Native function** | **封装代码**，可以执行**从抓网站到搜索网页**的任何事情 |
>
> **两者都可以注册为 SK kernel 中的 plugin/skill。**
> 一个 function（无论 semantic 还是 native）**注册为 plugin 后，就可以像我们之前直接把 function 注册到 API 调用里那样被使用**；
> **注册为 plugin 后，它就变得可被 chat 或 agent 接口访问**，视用例而定。

### 5.4.1 Creating and registering a semantic skill/plugin（p209）

- **SK 的 VS Code 扩展**提供了创建 plugins/skills 的有用工具。
- 本节做法：**先用 SK 扩展创建一个 plugin/skill → 再编辑该扩展生成的各个组件 → 最后在 SK 中注册并执行该 plugin**。
- **原则**：**把相似的函数分组放在一起**（Always group functions that are similar together）。
- 创建 skill 时要输入**函数名与描述**，并且 —— 原文强调 —— **"务必像 LLM 将要使用它那样去描述这个函数"**。

> [!info] 建议复习原书图表：第 211 / 212 页 - 图 5.6 / 图 5.7
> 一句话概括：图 5.6 是在 VS Code 中用 SK 扩展创建新 skill/plugin 的流程；图 5.7 是 **semantic function skill/plugin 的文件与目录结构**。
> 核心结论是**一个 semantic function 就是一个"文件夹 = plugin、子文件夹 = function"，内含 `config.json`（描述与执行参数）+ `skprompt.txt`（prompt 本体）**——这种"配置与提示分离"的结构是可复用、可跨语言消费的关键。

**目录结构（图 5.7，p212）**：`skills/Recommender/Recommend_Movies/` 下有三个文件：

| 文件 | 内容 |
|---|---|
| `config.json` | **function description（函数描述）** |
| `skprompt.txt` | **semantic function / prompt 本体** |

**Listing 5.11 `Recommend_Movies/config.json`（原样保留）**：

```json
{
    "schema": 1,
    "type": "completion",     #1
    "description": "A function to recommend movies based on users list of 
previously seen movies.",
    "completion": {     #2
        "max_tokens": 256,
        "temperature": 0,
        "top_p": 0,
        "presence_penalty": 0,
        "frequency_penalty": 0
    },
    "input": {
        "parameters": [
            {
                "name": "input",     #3
                "description": "The users list of previously seen movies.",
                "defaultValue": ""
            }
        ]
    },
    "default_backends": []
}
```

| # | 含义 |
|---|---|
| #1 | **Semantic function 是 `completion` 类型的 function**（注意：**不是 `function` 类型** —— 那会是 native function） |
| #2 | 还可以设置**该函数被调用时的 completion 参数** |
| #3 | 定义输入 semantic function 的参数 |

> [!note] 必背：`type` 的取值区分两类函数
> - **`"type": "completion"`** → **semantic function**
> - **`"type": "function"`**（原文说 "We would define a native function as a type function"）→ **native function**
>
> 本例执行参数：`max_tokens=256`、`temperature=0`、`top_p=0`、`presence_penalty=0`、`frequency_penalty=0`（**全 0 = 完全确定性输出**）。

**Listing 5.12 `Recommend_Movies/skprompt.txt`（原样保留）**：

```
You are a wise movie recommender and you have been asked to recommend a 
movie to a user.
You are provided a list of movies that the user has watched before.
You want to recommend a movie that the user has not watched before.
[INPUT]
{{$input}}
[END INPUT]
```

> [!note] 模板约定
> 用 `[INPUT]` / `[END INPUT]` 这对标记**把输入变量包起来**，中间是 `{{$input}}`。
> 作者说"格式略有不同，但与我们之前用模板的例子是吻合的"。

**Listing 5.13 `SK_first_skill.py`（节选，原样保留）**：

```python
kernel = sk.Kernel()
plugins_directory = "plugins"
recommender = kernel.import_plugin_from_prompt_directory(
    plugins_directory,
    "Recommender",
)     #1
recommend = recommender["Recommend_Movies"]
seen_movie_list = [     #2
    "Back to the Future",
    "The Terminator",
    "12 Monkeys",
    "Looper",
    "Groundhog Day",
    "Primer",
    "Donnie Darko",
    "Interstellar",
    "Time Bandits",
    "Doctor Strange",
]
async def run():
    result = await kernel.invoke(
        recommend,
        sk.KernelArguments(     #3
            settings=execution_settings, input=", ".join(seen_movie_list)
        ),
    )
    print(result)
asyncio.run(run())     #4
###Output
Based on the list of movies you've provided, it seems you have an 
interest in science fiction, time travel, and mind-bending narratives. 
Given that you've watched a mix of classics and modern films in this 
genre, I would recommend the following movie that you have not watched 
before:
"Edge of Tomorrow" (also known as "Live Die Repeat: Edge of Tomorrow")…
```

| # | 含义 |
|---|---|
| #1 | 从 plugins 文件夹加载 prompt |
| #2 | 用户已看过的电影列表 |
| #3 | `input` 被设为**已看电影列表 join 后的字符串** |
| #4 | 异步执行该函数 |

> [!note] 关键概念：**import ≠ create**
> 代码从 skills 目录与 plugin 文件夹**加载** skill/plugin。
> 原文：**"When a skill is loaded into the kernel and not just created, it becomes a registered plugin."**
> 含义：**注册为 plugin 之后**，它**既可以被直接执行（如此处），也可以通过 plugin 接口在 LLM chat 对话中被调用**。

> [!warning] 这个 plugin 的设计缺陷（引出下一节）
> 它**要求用户输入一份完整的已看电影清单**。下一节用 **native function** 来修掉这个问题。

### 5.4.2 Applying native functions（p215）

- **native function = 能做几乎任何事的代码**。
- 本例引入一个 native function 来**辅助**我们之前构建的 semantic function：
  **从文件中加载用户已看过的电影列表**。
- 原文说明：**这个函数引入了 memory（记忆）的概念，但我们把该讨论推迟到第 8 章**；现在**把这个 native function 当成"任何可以做任何事的代码"**。
- Native function 也可以用 SK 扩展创建与注册；**本例为了易懂，直接在代码里创建**。

**Listing 5.14 `SK_native_functions.py`（MySeenMovieDatabase，原样保留）**：

```python
class MySeenMoviesDatabase:
    """
    Description: Manages the list of users seen movies.     #1
    """
    @kernel_function(     #2
        description="Loads a list of movies … user has already seen",
        name="LoadSeenMovies",
    )
    def load_seen_movies(self) -> str:     #3
        try:
            with open("seen_movies.txt", 'r') as file:     #4
                lines = [line.strip() for line in file.readlines()]
                comma_separated_string = ', '.join(lines)
            return comma_separated_string
        except Exception as e:
            print(f"Error reading file: {e}")
            return None
```

| # | 含义 |
|---|---|
| #1 | 为**容器类**提供描述 |
| #2 | 用**装饰器**提供函数描述与名称 |
| #3 | 该函数返回一个**逗号分隔的电影列表字符串** |
| #4 | 从文本文件加载已看电影 |

**Listing 5.15 `SK_native_functions.py`（其余代码，原样保留）**：

```python
plugins_directory = "plugins"
recommender = kernel.import_plugin_from_prompt_directory(
    plugins_directory,
    "Recommender",
)     #1
recommend = recommender["Recommend_Movies"]
seen_movies_plugin = kernel.import_plugin_from_object(
    MySeenMoviesDatabase(), "SeenMoviesPlugin"
)     #2
load_seen_movies = seen_movies_plugin["LoadSeenMovies"]     #3
async def show_seen_movies():
    seen_movie_list = await load_seen_movies(kernel)
    return seen_movie_list
seen_movie_list = asyncio.run(show_seen_movies())     #4
print(seen_movie_list)
async def run():      #5
    result = await kernel.invoke(
        recommend,
        sk.KernelArguments(
                settings=execution_settings,
                input=seen_movie_list),
    )
    print(result)
asyncio.run(run())    #5
###Output
The Matrix, The Matrix Reloaded, The Matrix Revolutions, The Matrix 
Resurrections – output from print statement
Based on your interest in the "The Matrix" series, it seems you enjoy 
science fiction films with a strong philosophical undertone and action 
elements. Given that you've watched all
```

| # | 含义 |
|---|---|
| #1 | 像前面那样加载 semantic function |
| #2 | **把该 skill 导入 kernel，并把函数注册为 plugin** |
| #3 | 加载 native function |
| #4 | 执行该函数并以字符串形式返回列表 |
| #5 | 把 plugin 调用包进异步函数并执行 |

> [!note] 必记 API 对比
> - **semantic function 从目录导入**：`kernel.import_plugin_from_prompt_directory(plugins_directory, "Recommender")`
> - **native function 从对象导入**：`kernel.import_plugin_from_object(MySeenMoviesDatabase(), "SeenMoviesPlugin")`
> - 两者都会**注册为 plugin**，之后都可通过 `plugin["FunctionName"]` 取出。

> [!note] 原文强调的要点
> **"The act of importing to the kernel registers that function as a plugin/skill."**
> 这意味着：**该函数可以作为 skill 从 kernel 中被其他对话或交互使用**。

### 5.4.3 Embedding native functions within semantic functions（p218）

> [!note] SK 的强力特性
> SK 有许多强大特性，其中一个有益的特性是：**能把 native 或 semantic function 嵌入到另一个 semantic function 内部**。

**Listing 5.16 `SK_semantic_native_functions.py`（skprompt，原样保留）**：

```python
sk_prompt = """
You are a wise movie recommender and you have been asked to recommend a 
movie to a user.
You have a list of movies that the user has watched before.
You want to recommend a movie that 
the user has not watched before.     #1
Movie List: {{MySeenMoviesDatabase.LoadSeenMovies}}.     #2
"""
```

| # | 含义 |
|---|---|
| #1 | 与之前完全相同的指令文本 |
| #2 | **native function 通过"类名.函数名"被引用与标识** |

> [!note] 嵌入语法（必记）
> 在 semantic function 的 prompt 里，用 **`{{ClassName.FunctionName}}`** 即可嵌入一个 native function。
> SK 会在渲染模板时**先调用该 native function，再把返回值插入 prompt**。
> 这样用户**不需要再手动提供电影清单** —— 数据由 native function 自动注入。

**Listing 5.17 `SK_semantic_native_functions.py`（节选，原样保留）**：

```python
prompt_template_config = sk.PromptTemplateConfig(
    template=sk_prompt,
    name="tldr",
    template_format="semantic-kernel",
    execution_settings=execution_settings,
)     #1
recommend_function = kernel.create_function_from_prompt(
    prompt_template_config=prompt_template_config,
    function_name="Recommend_Movies",
    plugin_name="Recommendation",
)     #2
async def run_recommendation():     #3
    recommendation = await kernel.invoke(
        recommend_function,
        sk.KernelArguments(),
    )
    print(recommendation)
# Use asyncio.run to execute the async function
asyncio.run(run_recommendation())
###Output
Based on the list provided, it seems the user is a fan of the Matrix 
franchise. Since they have watched all four existing Matrix movies, I 
would recommend a…
```

| # | 含义 |
|---|---|
| #1 | 为该 prompt 创建 prompt template config |
| #2 | 从 prompt 创建一个 **inline（内联）semantic function** |
| #3 | 异步执行该 semantic function |

> [!warning] 本章最易错的点（原文明确，p219）
> 注意：**native function 被注册进了 kernel，但 semantic function 没有。**
> **"This is important because function creation doesn't register a function."**（**创建函数 ≠ 注册函数**。）
> - 本例要能跑通，**native function 必须注册进 kernel**（通过 `import_plugin` 调用完成 —— 即 Listing 5.17 的第一行）；
> - 而 **semantic function 本身并未注册**；
> - **把它注册进来的简单办法：把它做成一个 plugin 然后 import 进来。**

> [!note] 承上启下（p219-220）
> 这些简单练习展示了把 plugin 与 skill 集成进 chat 或 agent 接口的方式。
> 下一节看一个**完整的例子**：**把一个代表某个服务或 GPT 接口的 plugin 加到 chat 功能里**。

### 5.5 Semantic Kernel as an interactive service agent（p220）

> [!note] 与第 1 章呼应（p220）
> **第 1 章引入了 GPT interface 的概念** —— 一种**通过 plugin 与 semantic layer 把服务及其他组件连接到 LLM 的新范式**。
> **SK 提供了一个极佳的抽象，用于把任何服务转换成 GPT interface。**

**示例服务：The Movie Database（TMDB，`www.themoviedb.org`）** —— 提供**免费 API**，暴露电影与电视节目的信息（图 5.8，p221）。

> [!info] 建议复习原书图表：第 221 页 - 图 5.8
> 一句话概括：该图是围绕 TMDB API 服务构建的 GPT interface 的**分层架构图**，展示 GPT interface 与 Semantic Kernel 暴露给 chat / agent 接口时的角色。
> 核心结论是**GPT interface = "API → native function（semantic service layer）→ SK plugin → chat/agent" 的四层结构**，SK 处在中间做翻译层。

**准备工作**：要跟着本节练习做，你必须**注册一个 TMDB 免费账号并创建 API key**。获取 key 的说明可在 TMDB 网站找到，**或者问 GPT-4 turbo 或更新的 LLM**。

**本节路线**：① 用一组 SK native function 创建 GPT interface；② 用 SK kernel 测试该接口；③ 本章后面把它**作为 plugin 实现进一个 chat 功能**。

### 5.5.1 Building a semantic GPT interface（p222）

- **问题**：TMDB 是个很棒的服务，但它**不提供任何 semantic 服务**，也**没有能插入 ChatGPT 或 agent 的服务**。
- **解法**：必须**把 TMDB 暴露的 API 调用包装进一个 semantic service layer**。

> [!note] 定义（p222）
> **semantic service layer = 一个通过自然语言暴露函数的 GPT interface。**
> 要把函数暴露给 ChatGPT 或其他接口（如 agent），**它们必须被定义为 plugin**。
> 幸运的是：**只要我们正确编写 semantic service layer，SK 就能自动为我们创建这些 plugin**。

**如何创建 native plugin（原文操作步骤）**：

1. **一个 native plugin 或一组 skills 可以充当 semantic layer**；
2. 创建一个**新的 plugin 文件夹**；
3. 在该文件夹里放一个 **Python 文件**，文件内含**一个装着一组 native function 的类**；
4. **对 native function 而言，父文件夹的名字（如 `Movies`）会被用在 import 中**。

> [!warning] 工具局限（原文）
> **SK 扩展目前做不好这件事（创建 native plugin），所以手动创建该模块效果最好。**

> [!info] 建议复习原书图表：第 222 页 - 图 5.9
> 一句话概括：该图是名为 **Movies** 的新 plugin 与名为 `tmdb.py` 的 semantic service layer 的目录/文件结构。
> 核心结论是**文件夹名即 plugin 名（`Movies`），文件名 `tmdb.py` 里的类 `TMDbService` 承载所有 native function** —— 目录结构本身就是 API。

**Listing 5.18 `tmdb.py`（文件顶部，原样保留）**：

```python
from semantic_kernel.functions import kernel_funct
import requests
import inspect
def print_function_call():     #1
    #omitted …
class TMDbService:     #2
    def __init__(self):
        # enter your TMDb API key here
        self.api_key = "your-TMDb-api-key"
    @kernel_function(     #2
        description="Gets the movie genre ID for a given genre name",
        name="get_movie_genre_id",
        input_description="The movie genre name of the genre_id to get",
        )
    def get_movie_genre_id(self, genre_name: str) -> str:     #3
        print_function_call()
        base_url = "https://api.themoviedb.org/3"
        endpoint = f"{base_url}/genre/movie/list↪
                     ↪ ?api_key={self.api_key}&language=en-US"
        response = requests.get(endpoint)     #4
        if response.status_code == 200:    #4
            genres = response.json()['genres']
            for genre in genres:
                if genre_name.lower() in genre['name'].lower():
                    return str(genre['id'])     #5
        return None
```

| # | 含义 |
|---|---|
| #1 | 打印函数调用，便于调试 |
| #2 | **顶层 service 与用于描述函数的装饰器（好的描述很重要）** |
| #3 | 被 semantic wrapper 包裹的函数；**应返回 str** |
| #4 | 调用 API 端点，若状态码 200（成功），检查是否有匹配的 genre |
| #5 | 找到 genre，返回其 id |

> [!note] 开发方式（原文）
> **`TMDbService` 与调用 TMDB 各端点的函数，大部分代码是在 GPT-4 Turbo 的帮助下写的。**
> 然后**每个函数都被用 `sk_function` 装饰器包裹，以语义化地暴露它**。

> [!warning] 原文命名不一致（如实标注）
> Listing 5.18 的 import 写的是 `from semantic_kernel.functions import kernel_funct`（疑似截断），但装饰器用的是 **`@kernel_function`**；而正文又说包裹用的是 **`sk_function` 装饰器**。
> **同一段里出现了 `kernel_funct` / `kernel_function` / `sk_function` 三个名字。** 这是 SK 版本演进 + 原文编辑不一致导致的，**按你安装的 SK 版本实际 API 为准**。

**Listing 5.19 `tmdb.py`（`get_top_movies_by_genre`，原样保留）**：

```python
@kernel_function(     #1
        description="””
Gets a list of currently playing movies for a given genre””",
        name="get_top_movies_by_genre",
        input_description="The genre of the movies to get",
        )
    def get_top_movies_by_genre(self, genre: str) -> str:
        print_function_call()
        genre_id = self.get_movie_genre_id(genre)     #2
        if genre_id:
            base_url = "https://api.themoviedb.org/3
            playing_movies_endpoint = f"{base_url}/movie/now_playing?↪
↪ api_key={self.api_key}&language=en-US"
            response = requests.get(
                          playing_movies_endpoint)     #3
            if response.status_code != 200:
                return ""
            playing_movies = response.json()['results'
            for movie in playing_movies:     #4
                movie['genre_ids'] = [str(genre_id)  
                      ↪ for genre_id in movie['genre_ids']]
            filtered_movies = [movie for movie ↪
↪ in playing_movies if genre_id ↪
↪ in movie['genre_ids']][:10]     #5
            results = ", ".join([movie['title'] for movie in filtered_movies])
            return results
        else:
            return ""
```

| # | 含义 |
|---|---|
| #1 | 用描述装饰该函数 |
| #2 | **先找出该 genre 名对应的 genre id** |
| #3 | 获取当前正在上映的电影列表 |
| #4 | **把 `genre_ids` 转成字符串**（为了后面能做 `in` 比较） |
| #5 | 检查 genre id 是否匹配电影的 genres，**并取前 10 条**（`[:10]`） |

> [!note] 可迁移的模式（原文）
> **"there is a well-defined pattern for converting API calls to a semantic service."**
> 把 API 转成 semantic service 的固定套路：
> ① 一个类封装服务（`__init__` 里放 api_key）→ ② 每个 API 端点一个方法 → ③ 用 `@kernel_function` 加 **`description`**（函数做什么）+ **`name`**（函数名）+ **`input_description`**（参数是什么）→ ④ **返回值统一为 `str`**。

> [!warning] 原文代码缺陷（如实标注）
> Listing 5.19 中：① `base_url = "https://api.themoviedb.org/3` **字符串缺少右引号**；② `playing_movies = response.json()['results'` **字典取值缺少右方括号**；③ description 用了 `””` 这种弯引号。原文排版/摘录问题，实际源码请参照仓库。

### 5.5.2 Testing semantic services（p225）

- **真实项目中**：你可能想为每个 semantic service function 写**完整的 unit 或 integration test**。
- **本书做法**：不写完整测试，而是**写一个快速 helper 脚本**来测试各个函数。
- 打开 `test_tmdb_service.py`，**可以注释/取消注释任意函数以单独测试**；**务必保证同一时间只有一个函数处于未注释状态**。

**Listing 5.20 `test_tmdb_service.py`（原样保留）**：

```python
import semantic_kernel as sk
from plugins.Movies.tmdb import TMDbService
async def main():
    kernel = sk.Kernel()     #1
    tmdb_service = kernel.import_plugin_from_object ↪
↪ (TMDbService(), "TMDBService")     #2
    print(
        await tmdb_service["get_movie_genre_id"](
            kernel, sk.KernelArguments(
                            genre_name="action")     #3
        )
    )     #4
    print(
        await tmdb_service["get_tv_show_genre_id"](
            kernel, sk.KernelArguments(
                            genre_name="action")     #5
        )
    )     #6
    print(
        await tmdb_service["get_top_movies_by_genre"](
            kernel, sk.KernelArguments(
                            genre_name="action")     #7
        )
    )     #8
    print(
        await tmdb_service["get_top_tv_shows_by_genre"](
            kernel, sk.KernelArguments(
                            genre_name="action")    #7
        )
    )
    print(await tmdb_service["get_movie_genres"](
kernel, sk.KernelArguments()))                        #9
    print(await tmdb_service["get_tv_show_genres"](
kernel, sk.KernelArguments()))                       #9
# Run the main function
if __name__ == "__main__":
    import asyncio
    asyncio.run(main())     #10
###Output
Function name: get_top_tv_shows_by_genre     #11
Arguments:
  self = <skills.Movies.tmdb.TMDbService object at 0x00000159F52090C0>
  genre = action
Function name: get_tv_show_genre_id    #11
Arguments:
  self = <skills.Movies.tmdb.TMDbService object at 0x00000159F52090C0>
  genre_name = action
Arcane, One Piece, Rick and Morty, Avatar: The Last Airbender, Fullmetal 
Alchemist: Brotherhood, Demon Slayer: Kimetsu no Yaiba, Invincible, 
Attack on Titan, My Hero Academia, Fighting Spirit, The Owl House
```

| # | 含义 |
|---|---|
| #1 | 实例化 kernel |
| #2 | **导入 plugin service** |
| #3 / #5 / #7 | 按需向函数输入参数 |
| #4 / #6 / #8 / #9 | 执行并测试各个函数 |
| #10 | 异步执行 main |
| #11 | 调用 print 函数细节，**在函数被调用时给出通知** |

**被测试的 6 个函数**：`get_movie_genre_id`、`get_tv_show_genre_id`、`get_top_movies_by_genre`、`get_top_tv_shows_by_genre`、`get_movie_genres`、`get_tv_show_genres`。

> [!note] SK 真正的威力（原文，p227）
> 注意：**`TMDbService` 类被作为 plugin 导入，但我们除了之前做的，不需要定义任何 plugin 配置。**
> **仅仅通过写一个包裹了几个 API 函数的类，我们就把 TMDB API 的一部分语义化地暴露出来了。**
> 这就是 SK 的价值：**把"手写 OpenAPI/function schema"的活，变成"写一个带 docstring 的类"**。

### 5.5.3 Interactive chat with the semantic service layer（p227）

- 现在 TMDB 函数已被语义化暴露，可以把它们**集成进 chat 接口**，从而**用自然语言对话**来获取各种信息（如当前热门电影）。
- 打开 `SK_service_chat.py`。

**Listing 5.21 `SK_service_chat.py`（function setup，原样保留）**：

```python
system_message = "You are a helpful AI assistant."
tmdb_service = kernel.import_plugin_from_object(
TMDbService(), "TMDBService")     #1
# extracted section of code
execution_settings = sk_oai.OpenAIChatPromptExecutionSettings(
        service_id=service_id,
        ai_model_id=model_id,
        max_tokens=2000,
        temperature=0.7,
        top_p=0.8,
        tool_choice="auto",
        tools=get_tool_call_object(
            kernel, {"exclude_plugin": ["ChatBot"]}),     #2
    )
prompt_config = sk.PromptTemplateConfig.from_completion_parameters(
    max_tokens=2000,
    temperature=0.7,
    top_p=0.8,
    function_call="auto",
    chat_system_prompt=system_message,
)     #3
prompt_template = OpenAIChatPromptTemplate(
    "{{$user_input}}", kernel.prompt_template_engine, prompt_config
)     #4
history = ChatHistory()
history.add_system_message("You recommend movies and TV Shows.")
history.add_user_message("Hi there, who are you?")
history.add_assistant_message(
    "I am Rudy, the recommender chat bot. I'm trying to figure out what 
people need."
)     #5
chat_function = kernel.create_function_from_prompt(
    prompt_template_config=prompt_template,
    plugin_name="ChatBot",
    function_name="Chat",
)     #6
```

| # | 含义 |
|---|---|
| #1 | 把 `TMDbService` 作为 plugin 导入 |
| #2 | 配置 execution settings 并**添加经过过滤的 tools** |
| #3 | 配置 prompt configuration |
| #4 | 定义输入模板，**接收完整字符串作为用户输入** |
| #5 | 添加 chat history 对象并**预填一些历史** |
| #6 | 创建 chat function |

> [!note] 关键技巧：排除 ChatBot plugin
> `tools=get_tool_call_object(kernel, {"exclude_plugin": ["ChatBot"]})`
> 原文：**此处创建的函数现在都被暴露为 plugin，但我们把 chat function 过滤掉了 —— 我们不想把它也暴露为 plugin。**
> 原因：**chat function 是让用户直接与 LLM 对话的，不应成为一个 plugin。**
> （否则 LLM 可能会"调用自己"来聊天，造成递归/混乱。）

> [!note] 预填历史的作用
> `history` 里预置了 system / user / assistant 三条消息，其中 assistant 自称 **"Rudy, the recommender chat bot"**。
> 这正是 2.1.2 说的 "**assistant role 可以注入一段本不存在的历史**" —— 用来**在零样本情况下确立 agent 的人设**。

**Listing 5.22 `SK_service_chat.py`（chat function，原样保留）**：

```python
async def chat() -> bool:
    try:
        user_input = input("User:> ")     #1
    except KeyboardInterrupt:
        print("\n\nExiting chat...")
        return False
    except EOFError:
        print("\n\nExiting chat...")
        return False
    if user_input == "exit":     #2
        print("\n\nExiting chat...")
        return False
    arguments = sk.KernelArguments(     #3
        user_input=user_input,
        history=("\n").join(
           [f"{msg.role}: {msg.content}" for msg in history]),
    )
    result = await chat_completion_with_tool_call(     #4
        kernel=kernel,
        arguments=arguments,
        chat_plugin_name="ChatBot",
        chat_function_name="Chat",
        chat_history=history,
    )
    print(f"AI Agent:> {result}")
    return True
```

| # | 含义 |
|---|---|
| #1 | 输入直接来自终端/控制台 |
| #2 | 若用户输入 `exit` 则退出聊天 |
| #3 | 创建要传给函数的 arguments（**把 history 拼成字符串一并传入**） |
| #4 | **使用该工具函数调用并执行 tool** |

**Listing 5.23 `SK_service_chat.py`（main function，原样保留）**：

```python
async def main() -> None:
    chatting = True
    context = kernel.create_new_context()
    print("Welcome to your first AI Agent\     #1
\n  Type 'exit' to exit.\
\n  Ask to get a list of currently playing movies by genre."
    )
    while chatting:     #2
        chatting, context = await chat(context)     #3
if __name__ == "__main__":
    asyncio.run(main())
```

| # | 含义 |
|---|---|
| #1 | 向用户做介绍 |
| #2 | 一直循环直到 `chatting` 为 False |
| #3 | 异步调用 chat 函数 |

> [!warning] 原文代码不一致（如实标注）
> Listing 5.23 的 `main()` 里调用的是 `await chat(context)`（**传一个参数**），但 Listing 5.22 定义的 `chat()` **不接受任何参数**，且只返回 `bool`（不是元组）。
> 两处**签名不匹配**：`chatting, context = await chat(context)` 无法与 `async def chat() -> bool` 兼容。原文未修正。

**运行示例（Listing 5.24，p231，原样保留）**：

```
Welcome to your first AI Agent
  Type 'exit' to exit.
  Ask to get a list of currently playing movies by genre.
User:> Input: can you give me list of the current top playing movies for 
the action and comedy genres?
Function name: get_top_movies_by_genre     #1
Arguments:
  genre = action
Function name: get_movie_genre_id     #2
Arguments:
  genre_name = action
Function name: get_top_movies_by_genre    #1
Arguments:
  genre = comedy
Function name: get_movie_genre_id    #2
Arguments:
  genre_name = comedy
Agent:> Here are the current top-playing movies 
for the action and comedy genres:
**Action:**     #3
1. The Hunger Games: The Ballad of Songbirds & Snakes
2. Rebel Moon - Part One: A Child of Fire
3. Aquaman and the Lost Kingdom
4. Silent Night
5. The Family Plan
6. Freelance
7. Migration
8. Sound of Freedom
9. Godzilla Minus One
**Comedy:**     #4
1. The Family Plan
2. Wonka
3. Freelance
4. Saltburn
5. Chicken Run: Dawn of the Nugget
6. Trolls Band Together
7. There's Something in the Barn
8. Migration
Please note that some movies may overlap in both genres, such as 
"The Family Plan" and "Freelance ."
```

| # | 含义 |
|---|---|
| #1 | **LLM 对 `get_top_movies_by_genre` 发起了两次调用**（action 与 comedy） |
| #2 | **内部调用 `get_movie_genre_id` 去取 genre id** |
| #3 | 当前热门动作片列表 |
| #4 | 当前热门喜剧片列表 |

> [!note] 观察要点（原文）
> 这次输出展示了：**一个"列出两个 genre 的电影"的请求，让 chat 接口对 `get_top_movie_by_genre` 发起了多次调用**。
> 而且注意 **agent 自发地做了两级调用**：先 `get_top_movies_by_genre`，它内部又调 `get_movie_genre_id`（因为前者依赖后者）。
> 最后 agent 还**主动指出两个列表存在重叠**（The Family Plan、Freelance）——这是 LLM 在 tool 结果之上做二次推理的例子。

> [!tip] 探索建议（原文）
> 务必去探索这个 chat interface 的**边界**，以及你能从 TMDB 服务里问到什么。
> 例如：试着要一份**电影或电视节目的 genre 列表**。
> 作者评价：**"This service is a good first try, but we can perhaps do better"** —— 引出 5.6。

### 5.6 Thinking semantically when writing semantic services（p232）

**问题诊断**：

- 目前这些函数**只返回当前热映电影/电视节目的标题（titles）**。
- 原文：**"仅仅返回标题，我们限制了 LLM 自行解析结果的能力。"**

**改进方案：v2 版 `TMDbService`，返回 JSON 字符串**（Listing 5.25，原样保留）：

```python
def get_top_movies_by_genre(self, genre: str) -> str:
        print_function_call()
        genre_id = self.get_movie_genre_id(genre)
        if genre_id:
            #same code …
            return json.dumps(filtered_movies)     #1
        else:
            return ""
#1 现在把过滤后的列表作为 JSON 字符串返回
```

**切换方式（Listing 5.26，原样保留）**：

```python
#from skills.Movies.tmdb import TMDbService     #1
from skills.Movies.tmdb_v2 import TMDbService     #2
#1 注释掉这一行
#2 取消注释这一行以使用服务的 v2 版本
```

**改进后的效果（Listing 5.27，p233，原样保留）**：

```
User:> get a list of currently playing movies for the 
action genre and only return movies about space     #1
Agent:> To find currently playing action movies that are specifically 
about space, I will need to manually filter the provided list for those 
that have space-related themes in their overview. Here's what fits that 
criteria from the list:
1. **Rebel Moon - Part One: A Child of Fire**     #2
   - Release Date: 2023-12-15
   - Overview: When a peaceful colony on the edge of the galaxy finds 
itself threatened by the armies of the tyrannical Regent Balisarius, 
they dispatch Kora, a young woman with a mysterious past, to seek out 
warriors from neighboring planets to help them take a stand.
This is the only movie from the provided list that clearly mentions a 
space-related theme in its overview. …
```

| # | 含义 |
|---|---|
| #1 | 新查询**额外要求了一个"关于太空"的过滤器** |
| #2 | **LLM 调用服务，然后审查返回结果中符合该过滤器的条目** |

> [!note] 本章最重要的思维转变（必背）
> 因为 semantic service function 现在**返回完整的电影信息（JSON）**，**LLM 就能自行施加额外的过滤**。
> 原文：**"This is the real power of semantic services, allowing you to process the data through the LLM. We won't see this power by just returning a list of titles."**
>
> **实操规则**：编写 semantic service layer 时，**一般应尽可能返回多的信息**。
> **返回更多信息 = 充分利用 LLM 自行 filter / sort / transform 数据的能力。**

> [!warning] 反直觉但重要
> 直觉上"少返回点，省 token" —— 但作者主张**相反**：**多返回**。
> 因为返回字段少 → LLM 无法做二次过滤 → 你只能为每个新过滤条件再写一个 API 端点。
> **权衡点**：省下的 token < 新增端点的开发成本 + 丧失的组合灵活性。
> 当然这与第 2 章"省 token"的原则存在张力 —— 记住 **token 是为"相关性"省的，不是为"字段数"省的**。

### 5.7 Exercises（p233）

| 练习 | 目标 | 任务要点 |
|---|---|---|
| **1. Creating a Basic Plugin for Temperature Conversion** | 熟悉为 OpenAI chat completions API 创建简单 plugin | 开发一个**在摄氏度与华氏度之间转换**的 plugin → 集成进一个简单的 OpenAI chat 会话中测试 |
| **2. Developing a Weather Information Plugin** | 学习创建执行独特任务的 plugin | 创建一个**从公开 API 获取天气信息**的 plugin → 能处理用户对**不同城市当前天气**的请求 |
| **3. Crafting a Creative Semantic Function** | 探索 semantic function 的创建 | 开发一个**基于用户输入写诗或讲儿童故事**的 semantic function → 在 chat 会话中测试，确保输出**有创意且连贯** |
| **4. Enhancing Semantic Functions with Native Functions** | 理解如何组合 semantic 与 native function | 创建一个**使用 native function 增强自身能力**的 semantic function → 例：一个生成膳食计划的 semantic function + 一个获取食材营养信息的 native function |
| **5. Wrapping an Existing Web API with Semantic Kernel** | 学习把现有 web API 包装成 semantic service plugin | 用 SK 包装一个 **news API** 并作为 semantic service plugin 暴露在 chat agent 中 → 能处理用户对**各类主题最新新闻**的请求 |

### 5.8 Summary（p235）

> [!note] 章末总结（原文逐条）
> - **Agent action 扩展了 agent 系统（如 ChatGPT）的能力**，包括**给 ChatGPT 与 LLM 添加 plugin，使其充当 action 的代理**。
> - **OpenAI 在一次 OpenAI API 会话中支持 function 定义与 plugin**，包括**把 function 定义加到 LLM API 调用中**，以及理解这些 function 如何让 LLM 执行额外动作。
> - **Semantic Kernel（SK）** 是微软的开源项目，可用于构建 AI 应用与 agent 系统，包括 **semantic plugin 在定义 native 与 semantic function 中的角色**。
> - **Semantic function 封装用于与 LLM 交互的 prompt/profile template。**
> - **Native function 封装使用 API 或其他接口执行/完成某个 action 的代码。**
> - **Semantic function 可以与其他 semantic 或 native function 组合，并作为执行阶段互相嵌套（layered within one another）。**
> - **SK 可用于在 API 调用之上创建 GPT interface（semantic service layer）**，并把它们**暴露为 chat 或 agent 接口的 plugin**。
> - **Semantic service 代表 LLM 与 plugin 之间的交互**，也是这些概念在创建高效 AI agent 中的实际落地。

> [!question] 自测
> 1. 本书对 action 的定义是什么？plugin / skill / tool / function 的关系如何？
> 2. 写一次带 `tools` 的 chat completions 请求，`tools` 里 `function` 对象的三个必需字段是什么？
> 3. LLM 会替你执行函数吗？（答案：**不会**，只返回 name + arguments）
> 4. 回传工具结果时，message 的 `role` 与 `tool_call_id` 分别怎么填？一共要发几次请求？
> 5. 为什么函数委派可以用 GPT-3.5 这类便宜模型？
> 6. SK 里 semantic function 与 native function 的区别？`config.json` 里 `type` 分别是什么？
> 7. `import_plugin_from_prompt_directory` 与 `import_plugin_from_object` 各用于什么？
> 8. "创建函数 ≠ 注册函数" —— 这句话在 5.4.3 里意味着什么？
> 9. 在 semantic function 里嵌入 native function 的语法是什么？
> 10. 为什么 5.6 要求 semantic service **返回尽可能多的信息**（而不是只返回标题）？

---

## 第 6 章 Building autonomous assistants（p237）

> [!tip] 本章定位
> 全书**讲"自治"的核心章**。两条主线：
> ① **行为树（Behavior Tree, BT）** —— 来自游戏与机器人领域的成熟控制结构，用 `py_trees` 实现；
> ② **GPT Assistants Playground** —— 作者自己的开源平台，把 OpenAI Assistants API 包装成可本地跑代码、可编排多 agent 的工具。
> 二者在 **ABT（agentic behavior tree，智能体行为树）** 处汇合：**用行为树来编排多个 GPT assistant 的协作**。
> 复习目标：能说出 BT 的节点类型与执行语义、能用 py_trees 写一棵简单树、能解释 ABT 为什么比"纯对话式多 agent"更可控。

**本章路线（p237-238）**：先理解行为树基础以及它们如何控制机器人与游戏 AI → 回到 agentic action，考察如何在 OpenAI Assistants 平台上用 **GPT Assistants Playground** 项目实现 action → 再构建**自治的 agentic behavior tree（ABT）** → 理解自治 agent 为何需要**控制与护栏（controls and guardrails）**，并使用 **control barrier functions（控制屏障函数）** → 最后用 **AgentOps 平台监控**我们的自治行为驱动型 agentic 系统。

### 6.1 Introducing behavior trees（p238）

**历史与渊源**：

- 行为树是**用于控制机器人与游戏 AI 的、历史悠久的成熟模式**。
- **Rodney A. Brooks** 在 1986 年的论文 **"A Robust Layered Control System for a Mobile Robot"** 中**首次提出该概念**，为今天所用的树与节点结构打下基础。
- 只要你玩过带 **NPC（非玩家角色）** 的电脑游戏，或接触过先进的机器人系统，你就见过行为树在工作。

**图 6.1（p238）**：一棵简单的行为树（"吃一个苹果或一个梨"），展示了**所有主要节点类型**：**selector（选择器）/ fallback（回退）节点、sequence（序列）节点、action（动作）节点、condition（条件）节点**。

> [!info] 建议复习原书图表：第 238 页 - 图 6.1
> 一句话概括：该图是一棵"吃苹果或梨"的简单行为树，根节点是 Selector，两个子节点各是一棵 Sequence（"有苹果 → 吃苹果" / "有梨 → 吃梨"）。
> 核心结论是**行为树把"优先级选择"与"顺序执行"两种控制流显式编码进树结构里**，而不需要写 if-else 或状态转移表。

**表 6.1 行为树的主要节点（p240，原表重制）**：

| Node | Purpose（用途） | Function（功能） | Type（类型） |
|---|---|---|---|
| **Selector (fallback)** | 该节点**选择第一个成功完成的子节点**。常被称为 **fallback 节点**，因为它**总会回退到最后一次执行成功的那个节点** | **按顺序调用子节点，遇到第一个成功就停止执行**。**某子节点成功 → 返回 success；若没有节点成功 → 返回 failure** | Composite |
| **Sequence** | 该节点**按顺序执行所有子节点**，直到**某个节点失败**或**全部成功完成** | **按顺序调用每个子节点，无论它们是失败还是成功**。**所有子节点成功 → 返回 success；只要有一个失败 → 返回 failure** | Composite |
| **Condition** | 行为树**不用布尔逻辑**，而是用 **success / failure** 作为控制手段。**条件为真 → 返回 success，否则返回 false（failure）** | **基于一个条件返回 success 或 failure** | Task |
| **Action** | **动作发生的地方** | **执行，成功则返回 success，否则返回 failure** | Task |
| **Decorator** | **通过控制子节点的执行来工作**；常被称为 **conditionals（条件器）**，因为它们**能决定一个节点是否值得执行或执行是否安全** | **控制子节点的执行。Decorator 可以充当 control barrier functions（控制屏障函数），用来阻断或防止不想要的行为** | Decorator |
| **Parallel** | 该节点**并行执行其所有节点**。**成功或失败由"需要多少个子节点成功才返回 success"这一阈值控制** | **按顺序执行所有子节点，无论各节点状态如何** | Composite |

> [!note] 术语提示（原文）
> 表 6.1 中的主要节点已足以应对大量用例。**还有其他节点与节点类型，你甚至可以创建自定义节点**，但本章聚焦表 6.1 这些。
> 复习要点：**Composite（Selector / Sequence / Parallel）= 控制流；Task（Condition / Action）= 叶子；Decorator = 包裹器**。

### 6.1.1 Understanding behavior tree execution（p241）

**执行语义（必背）**：

- 与计算机科学中大多数概念不同，**行为树以 success 与 failure 运作**；
- **当一个节点执行时，它只返回 success 或 failure —— 这甚至适用于 condition 节点与 selector 节点**；
- **行为树从上到下、从左到右执行**。

**图 6.2 执行示例（p242，逐步）**：

1. 该树控制的 AI **有一个梨，但没有苹果**；
2. 进入第一个 **sequence 节点**，其中的 **condition 检查"AI 是否有苹果"**；
3. 因为 **AI 没有苹果 → 中止该 sequence，回退（fall back）到 selector**；
4. **selector 选择它的下一个子节点**（另一个 sequence），检查"AI 是否有梨"；
5. 因为**有梨 → AI 吃梨**（原文此处写作 "the AI eats the apple"，疑为笔误，见下）。

> [!info] 建议复习原书图表：第 242 页 - 图 6.2
> 一句话概括：该图展示一棵简单行为树的执行过程，以及某个节点失败或成功时会发生什么。
> 核心结论是**Sequence 的"短路失败 + 中止"与 Selector 的"回退换分支"共同构成了行为树的容错控制流**——这正是它比 FSM 更适合复杂系统的原因。

> [!warning] 原文矛盾（如实标注）
> 图 6.2 的说明文字（p241）：前半句说 "the AI ... has an apple but **no pear**"（AI 有苹果，没梨），后半句又说 "Because **the AI doesn't have an apple**, it aborts the sequence ... another sequence, that checks if the AI has a pear, and because **it does**, the AI **eats the apple**"。
> **同一段里"有苹果/没苹果"、"有梨/没梨"、"吃苹果"三处前后矛盾。** 逻辑上应是：**没有苹果 → 中止第一个 sequence → 回退到 selector → 检查是否有梨 → 有梨 → 吃梨**。原文未修正。

**宏观 / 微观两级控制（p242）**：

| 层级 | 说明 | 例子 |
|---|---|---|
| **micro（微观）** | **机器人领域**通常在此层设计：**每个 action 或 condition 是一个小事件** | 检测苹果 |
| **macro（宏观）** | 也能控制更宏观的系统，如**游戏 NPC**：**每个 action 可能是一组事件的组合** | 攻击玩家 |

> [!note] 对 agentic 系统的意义（p242-243，本章要点）
> 对 agentic 系统而言，**行为树支持在你选择的层级上控制 agent 或 assistant**。
> 本书将探索**在 task 层级**控制 agent，**后续章节再进入 planning 层级**。
> 原文金句：**"After all, with the power of LLMs, agents can construct their own behavior tree."**（**有了 LLM 的力量，agent 可以自己构建自己的行为树。**）
> —— 这是 ABT 与第 11 章 planning 的连接点。

### 6.1.2 Deciding on behavior trees（p243）

> [!note] 态度（原文）
> 还有许多其他 AI 控制系统也各有裨益，值得在控制 agentic 系统时探索。它们**既能彰显行为树的好处，也能为特定用例提供其他选项**。
> **行为树是优秀的模式，但不是唯一的**，了解其他模式是值得的。

**表 6.2 其他 AI 控制系统的对比（p244-245，原表重制）**：

| Control name | Description（做什么） | Shortcomings（短板） | Control agentic AI?（能否控制 agentic AI） |
|---|---|---|---|
| **Finite state machine (FSM)** | 用**一组状态**以及**由事件或条件触发的转移**来建模 AI | **随着复杂度上升会变得笨重（unwieldy）** | **对 agent 不实用**，因为**扩展性差（don't scale well）** |
| **Decision tree** | 用**树状模型**表示决策及其可能后果 | **可能过拟合**，且在复杂场景中**缺乏泛化** | **可被行为树改造与增强** |
| **Utility-based system** | **效用函数评估并根据当前情境选择最佳动作** | **需要精心设计效用函数以平衡优先级** | **该模式可被采纳进一棵行为树内部** |
| **Rule-based system** | 用**一组 if-then 规则**定义 AI 行为 | **规则多了会变得 cumbersome（笨重），可能导致冲突** | **与 LLM 驱动的 agentic 系统配合时不太实用** |
| **Planning system** | **用规划算法生成一串动作序列以达成特定目标** | **计算昂贵**，且**需要大量领域知识** | **agent 已经能自己实现这类模式**（后续章节会看到） |
| **Behavioral cloning** | **通过模仿专家示范来学习策略** | **在未见情境下的泛化可能很吃力** | **可被纳入行为树，或纳入某个具体 task** |
| **Hierarchical Task Network (HTN)** | **把任务分解为更小的、可管理的子任务，按层级组织** | **对超大型任务而言管理与设计复杂** | **HTN 允许更好地组织与执行复杂任务**，**可用于较大的 agentic 系统** |
| **Blackboard system** | **多个子系统通过一个共享 blackboard（黑板）协作解题** | **难以实现，且难以管理子系统间的通信** | **agentic 系统可用 conversation 或 group chats/threads 实现类似模式** |
| **Genetic algorithm (GA)** | **受自然选择启发的优化技术，通过演化来求解** | **计算密集**，且**未必总能找到最优解** | **GA 有潜力，甚至可以用来优化行为树** |

**表 6.2 的脚注分类（p245，原文 a/b/c/d）**：

| 标记 | 含义 | 包含哪些 |
|---|---|---|
| **a** | **Not practical when considering complex agentic systems**（考虑复杂 agentic 系统时不实用） | FSM、Rule-based |
| **b** | **Exists in behavior trees or can easily be incorporated**（已存在于行为树中，或容易被纳入） | Decision tree、Utility-based、Blackboard |
| **c** | **Typically applied at the task or action/condition level**（通常应用于 task 或 action/condition 层级） | Planning、Behavioral cloning |
| **d** | **Advanced systems that would require heavy lifting when applied to agents**（应用到 agent 上需要大量工作的高级系统） | HTN、GA |

> [!note] 结论（p245）
> 本书后续章节会研究表 6.2 中的一些模式。
> 总体而言：**若干模式可以以行为树为底座来增强或被纳入**；而**另一些模式（如 FSM）虽对小实验有帮助，却缺乏行为树的可扩展性**。

**行为树的五大好处（p245-246，原文列举）**：

1. **Modularity and reusability（模块化与可复用）** —— 促进**模块化**设计行为，**节点可在树的不同部分甚至不同项目中复用**，提升可维护性、减少开发时间。
2. **Scalability（可扩展性）** —— 系统变复杂时，**行为树比 FSM 等方法更优雅地处理新行为的加入**；支持**任务的层级化组织**，更易管理与理解大型行为集。
3. **Flexibility and extensibility（灵活性与可扩展性）** —— 提供灵活框架，**可加入新节点（action / condition / decorator）而无需大幅改动现有结构**；便于引入新行为或修改既有行为以适应新需求。
4. **Debugging and visualization（调试与可视化）** —— 提供**清晰直观的行为可视化表示**，利于调试与理解决策过程；相关工具常带**图形化编辑器**，可可视化并调试树结构，更容易定位并修复问题。
5. **Decoupling of decision logic（决策逻辑解耦）** —— **把决策逻辑与执行逻辑分离**，使**高层策略与低层动作之间有清晰区分**；这种解耦简化设计，且**允许对特定行为部分做更直接的修改与测试而不影响整个系统**。

### 6.1.3 Running behavior trees with Python and py_trees（p247）

- 由于行为树历史悠久且已被纳入众多技术，**创建一个示例演示非常简单**。
- 原文：**最简单的方法是问 ChatGPT 或你喜欢的 AI 聊天工具**。
- Listing 6.1 的结果来自：**用一个 prompt 生成代码示例，并把图 6.1 作为示例树提交给它**。
- **最终代码必须为简单的命名与参数错误做修正**（作者明说）。

> [!note] 代码位置（原文 Note，p247）
> **本章所有代码**都可以在 **GPT Assistants Playground** 项目中找到，下载地址：`https://mng.bz/Ea0q`。

**Listing 6.1 `first_btree.py`（原样保留）**：

```python
import py_trees
class HasApple(py_trees.behaviour.Behaviour):      #1
    def __init__(self, name):
        super(HasApple, self).__init__(name)
    def update(self):        
        if True:  
            return py_trees.common.Status.SUCCESS
        else:
            return py_trees.common.Status.FAILURE
# Other classes omitted…
has_apple = HasApple(name="Has apple")      #2
eat_apple = EatApple(name="Eat apple")      #2
sequence_1 = py_trees.composites.Sequence(name="Sequence 1", memory=True)
sequence_1.add_children([has_apple, eat_apple])                              #3
has_pear = HasPear(name="Has pear")         #4
eat_pear = EatPear(name="Eat pear")         #4
sequence_2 = py_trees.composites.Sequence(name="Sequence 2", memory=True)
sequence_2.add_children([has_pear, eat_pear])               #3                
root = py_trees.composites.Selector(name="Selector", memory=True)
root.add_children([sequence_1, sequence_2])          #3                       
behavior_tree = py_trees.trees.BehaviourTree(root)     #5
py_trees.logging.level = py_trees.logging.Level.DEBUG   
for i in range(1, 4):                                                      #6
    print("\n------------------ Tick {0} ------------------".format(i))
    behavior_tree.tick()                                                  #6
### Start of output
------------------ Tick 1 ------------------
[DEBUG] Selector             : Selector.tick()
[DEBUG] Selector             : Selector.tick() [!RUNNING->reset current_child]
[DEBUG] Sequence 1           : Sequence.tick()
[DEBUG] Has apple            : HasApple.tick()
[DEBUG] Has apple            : HasApple.stop(Status.INVALID->Status.SUCCESS)
[DEBUG] Eat apple            : EatApple.tick()
Eating apple
[DEBUG] Eat apple            : EatApple.stop(Status.INVALID->Status.SUCCESS)
[DEBUG] Sequence 1           : Sequence.stop()[Status.INVALID->Status.SUCCESS]
```

| # | 含义 |
|---|---|
| #1 | 创建一个类来实现一个 action 或 condition |
| #2 / #4 | 创建 action 与 condition 节点 |
| #3 | 把节点加到各自的父节点上 |
| #5 | 创建整棵行为树 |
| #6 | 对行为树**执行一步 / 一次 tick** |

> [!note] py_trees 核心 API（记住这五个）
> 1. 自定义节点：继承 `py_trees.behaviour.Behaviour`，实现 `update()` 返回 `py_trees.common.Status.SUCCESS` / `FAILURE`
> 2. 组合节点：`py_trees.composites.Sequence(name=..., memory=True)` / `py_trees.composites.Selector(name=..., memory=True)`
> 3. 挂子节点：`parent.add_children([...])`
> 4. 建树：`py_trees.trees.BehaviourTree(root)`
> 5. 执行：`behavior_tree.tick()`（**一次 tick = 走一遍树**）
>
> 调试：`py_trees.logging.level = py_trees.logging.Level.DEBUG` → 每次 tick 都会打印节点的 tick / stop 与状态迁移（如 `Status.INVALID->Status.SUCCESS`）。

> [!tip] 动手建议（原文）
> 你可以**直接运行这段代码**，或**修改 condition 的返回值再跑一次树**；
> 也可以**从根 selector 上移除其中一个 sequence 节点**来改变这棵行为树。

### 6.2 Exploring the GPT Assistants Playground（p249）

**项目定位**：

- 为写本书，作者创建了若干 GitHub 项目；**GPT Assistants Playground** 是其中之一，**用 Gradio 构建界面**，**模仿 OpenAI Assistants Playground，但加了若干额外功能**。
- 该项目**既作为教学工具也作为演示工具**开发。
- 内部：Python 代码**使用 OpenAI Assistants API** 创建聊天界面与 agentic 系统，用以构建并驱动 assistant。
- 还有**一套全面的 actions 集合**供 assistant 使用，**并且你可以轻松添加自己的 action**。

### 6.2.1 Installing and running the Playground（p249）

**安装（Listing 6.2，原样保留）**：

```bash
# change to a working folder and create a new Python virtual environment
git clone 
↪ https://github.com/cxbxmxcx/GPTAssistantsPlayground     #1
cd GPTAssistantsPlayground      #2
pip install -r requirements.txt      #3
```

| # | 含义 |
|---|---|
| #1 | 从 GitHub 拉取源码 |
| #2 | 切到项目源码文件夹 |
| #3 | 安装依赖 |

> [!note] 注意
> **目前没有可安装的 PyPI 包**（`There is currently no PyPI package to install`），必须从源码 clone 安装。

**运行（Listing 6.3，原样保留）**：

```bash
export OPENAI_API_KEY="your-api-key"      #1
python main.py     #2
#1 把你的 API key 设为环境变量
#2 从终端或经 VS Code 运行该 app
```

- 可以从终端运行，**也可以用 VS Code 运行（后者给你更多控制）**。
- 运行前需设置 OpenAI API key：**通过命令行，或创建 `.env` 文件**（本书已做过多次）。
- 浏览器打开显示的 URL（**通常是 `http://127.0.0.1:7860`**），或终端中提示的地址。
- 界面见图 6.3（p251）。**如果你已经定义过 OpenAI Assistants，它们会出现在 Select Assistant 下拉框里。**
- 若从没定义过 assistant，你可以创建一个并选择所需选项与 instructions。**如果你访问过 OpenAI Playground，你已经体验过类似的界面。**

> [!note] GPT vs. Assistant（原文侧栏，p252，必背）
> | | **GPT** | **Assistant** |
> |---|---|---|
> | 定义 | OpenAI 把 **GPT** 定义为**你可以在 ChatGPT 界面内运行和使用**的 assistant | **assistant 只能通过 API 消费**，且在大多数情况下**需要自定义代码** |
> | 计费 | **GPT 在 ChatGPT 内运行，由账号费用覆盖** | 运行 assistant 时，你**按模型 token 使用量以及任何特殊工具（包括 Code Interpreter 与 files）计费** |

**为什么要做本地版 Playground（p252）**：既是为了**演示代码结构**，也是为了提供下面这些**额外特性**：

| 特性 | 说明 |
|---|---|
| **Actions (custom actions)** | 创建你自己的 action **让你能给 assistant 添加任何你想要的功能**。如我们将看到的，**Playground 让你非常快速地创建自己的 action** |
| **Code runner** | API 确实自带 Code Interpreter，但它**相对昂贵（每次运行 $0.03）**、**不允许你安装自己的模块**、**不能交互式运行代码**、且**运行缓慢**。Playground 让你**在一个隔离的虚拟环境中本地运行 Python 代码**。虽然**不如把代码推到 Docker 镜像里安全**，但它**以窗口化、进程外的方式执行代码，比其他平台更好** |
| **Transparency and logging** | Playground 提供**全面的日志捕获**，甚至**会展示 assistant 如何使用内部与外部 tool/action**。这是**观察 assistant 在幕后做什么的绝佳方式** |

> [!note] Code Interpreter 的定价（硬数据，必记）
> **$0.03 per run（每次运行 3 美分）**。这是作者主张"本地跑代码"的核心论据。

### 6.2.2 Using and building custom actions（p253）

> [!note] 前提（原文）
> **Action 与 tool 是赋能 agent 与 assistant 的构建块。没有 tool，agent 就是没有功能的聊天机器人。**
> **OpenAI 平台是建立许多 tool 模式的领导者**（如第 3 章所见）。

**使用流程（图 6.4，p254）**：

1. 从终端或调试器运行 Playground，创建一个新 assistant；
2. 图 6.4 展示了**展开的 Actions accordion（动作折叠面板）**，其中显示许多可用的 custom action；
3. 选择图中所示的 actions；
4. 选完后**滚到底部，点击 Add Assistant** 添加该 assistant —— **assistant 必须先被创建才能被使用**。

- 创建完 assistant 后，你可以**让它列出所有可用的 assistant**。列出 assistant 还会**给你调用该 assistant 所需的 ID**。
- 你也可以**调用其他 assistant，让它们完成其专业领域内的任务**。

**添加自定义 action 的方式（p255）**：**简单到只需把代码加到一个文件里，然后把文件丢进正确的文件夹**。

**Listing 6.4 `playground/assistant_actions/file_actions.py`（原样保留）**：

```python
import os
from playground.actions_manager import agent_action
OUTPUT_FOLDER = "assistant_outputs"
@agent_action     #1
def save_file(filename, content):      #2
    """
    Save content to a file.      #3
    :param filename: The name of the file including extension.
    :param content: The content to save in the file.
    """
    file_path = os.path.join(OUTPUT_FOLDER, filename)
    with open(file_path, "w", encoding="utf-8") as file:
        file.write(content)
    print(f"File '{filename}' saved successfully.")      #4
```

| # | 含义 |
|---|---|
| #1 | **该装饰器自动把该函数添加为一个 action** |
| #2 | **给你的函数起清晰的名字，与用途对齐** |
| #3 | **这个 description 就是 assistant 用来判断该函数的依据，所以要好好写文档** |
| #4 | **通常返回一条说明成功或失败的消息** |

> [!note] 机制小结（p255-256）
> - 把你想要添加的任何 custom action 的**文件放进 `assistant_actions` 文件夹**，并用 **`agent_action` 装饰器**装饰即可；
> - **务必给函数起好名字，并为"该函数应如何使用"写好质量文档**；
> - **Playground 启动时会加载该文件夹中所有"被正确装饰且有 description/documentation"的 action**。

### 6.2.3 Installing the assistants database（p256）

**目的**：要运行本章的若干示例，你需要**安装 assistants database（assistant 数据库）**。好消息：**这可以通过界面、只需"问 agent"就轻松完成**。

**安装步骤（摘自 GPT Assistants Playground README，原样）**：

1. **创建一个新的 assistant，或使用一个已存在的 assistant。**
2. **给该 assistant 添加 `create_manager_assistant` action**（在 Actions 区块下可以找到）。
3. **让该 assistant 创建 manager assistant**（例如提示："please create the manager assistant"），**并确保把这个 assistant 命名为 "Manager Assistant"。**
4. **刷新浏览器**以重新加载 assistants 选择器。
5. **选择新的 Manager Assistant。** 该 assistant 拥有**从 `assistants.db` 数据库安装 assistant 所需的 instructions 与 actions**。
6. **与 Manager Assistant 对话**，让它给你一份可安装 assistant 的列表，**或者直接让 Manager Assistant 安装所有可用 assistant**。

- 说明：位于 **`assistants.db` SQLite 数据库**中的若干演示 assistant 可通过上述方式安装。

### 6.2.4 Getting an assistant to run code locally（p256）

> [!note] 动机（p256-257）
> **让 agent/assistant 生成并运行可执行代码，具有巨大的力量。**
> 与 Code Interpreter 不同，**本地运行代码提供了大量快速迭代与调优的机会**。
> 我们在 **AutoGen** 那里已经见过这一点：**agent 可以一直运行代码，直到它按预期工作**。

**操作（图 6.5，p258）**：

- 在 Playground 里，**只需选择 custom action `run_code`**；
- **你还应该同时选择 `run_shell_command` action** —— 因为它**允许 assistant 通过 pip 安装任何需要的模块**。

**用法（图 6.6，p259）**：

- 现在你可以**让 assistant 生成并运行代码，确保它代你跑通**；
- **如果代码没按预期工作，告诉 assistant 你遇到了什么问题。**

> [!warning] 安全边界（原文，p260，重要）
> **在 Playground 中运行的 Python 代码会在项目子文件夹里创建一个新的虚拟环境。**
> **只要你运行的不是操作系统级代码或底层代码，这套系统工作良好。**
> **如果你需要更健壮的方案，AutoGen 是个好选择 —— 它用 Docker 容器运行隔离的代码。**

> [!note] 承上启下（p260）
> 加上"运行代码"这类 action 会让 assistant **感觉像个黑盒**。
> 幸运的是，**OpenAI Assistants API 允许你消费事件（consume events），看到 assistant 在幕后做什么**。下一节看它长什么样。

### 6.2.5 Investigating the assistant process through logs（p260）

- **OpenAI 在 Assistants API 中加入了一个特性**：允许你**监听通过 tool/action 使用串联起来的事件与动作**。
- **该特性已被集成进 Playground**，**能在"一个 assistant 调用另一个 assistant"时捕获 action 与 tool 的使用**。

**验证方法（图 6.7，p261）**：

1. 让一个 assistant 使用一个 tool，然后打开 log；
2. 一个很好的例子：**给 assistant 配备 Code Interpreter tool，然后让它绘制一个方程（plot an equation）**。

> [!info] 建议复习原书图表：第 261 页 - 图 6.7
> 一句话概括：该图是 Playground 捕获到的 **assistant 内部日志**。
> 核心结论是**通常情况下，启用 Code Interpreter 后你是看不到任何代码生成或执行过程的；这个日志特性让你能看到 assistant 正在使用的全部 tool 与 action**——它既是极好的诊断工具，也提供了对 LLM 运作机制的额外洞察。

> [!note] 作者说明（p262）
> 本书**没有 review 实现这一切的代码**，因为它**体量庞大且很可能经历多次变更**。
> 但如果你打算使用 Assistants API，**这个项目是个不错的起点**。

### 6.3 Introducing agentic behavior trees（p262）

> [!note] ABT 定义（必背）
> **Agentic behavior trees（ABTs，智能体行为树）在 assistant 与 agent 系统上实现行为树。**
> **普通行为树与 ABT 的关键区别：ABT 用 prompt 来驱动 action 与 condition。**
> 因为 **prompt 可能返回高比例的随机结果**，我们也可以把这些树称为 **stochastic behavior trees（随机行为树）**——**这类树确实存在**。
> 为简化起见，本书**把用于控制 agent 的行为树称为 agentic（智能体的）**。

**本节路线**：做一个创建 ABT 的练习。**成品树用 Python 编写，但需要多个 assistant 的设置与配置**。先看**如何用 assistant 管理 assistant**。

### 6.3.1 Managing assistants with assistants（p262）

**安装 Manager Assistant 的步骤（p262-263）**：

1. **在浏览器打开 Playground**，创建一个**新的简单 assistant**或使用已有的；若需要新的，创建并选中它；
2. **选中 assistant 后，打开 Actions accordion，选择 `create_manager_assistant` action。你不需要保存；界面会自动更新该 assistant；**
3. **在聊天界面用以下提示词提示该 assistant：`"Please create the manager assistant."`**
4. **几秒后 assistant 会说它完成了。刷新浏览器，确认 Manager Assistant 现在可用。若因某种原因没显示，尝试重启 Gradio app 本身。**

> [!note] Manager Assistant 的定位
> **Manager Assistant 就像一个 admin（管理员），可以访问一切。**
> **与 Manager Assistant 交互时，务必对你的请求具体明确。**

**用 Manager Assistant 安装本书用到的 assistant（p263）**：

1. **选择 Manager Assistant**（**如果你修改过它，可以随时删除并重新安装**。**虽然可以有多个 Manager Assistant，但不推荐**）；
2. **在聊天界面输入以下内容，问 Manager Assistant 有哪些 assistant 可安装**：

```
Please list all the installable assistants.
Please install the Python Coding Assistant.
```

3. **你也可以让 Manager Assistant 把你所有 assistant 的定义保存成 JSON**：

```
Please save all the assistants as JSON to a file called assistants.json.
```

> [!warning] 权限与安全原则（原文，p263-264，必记）
> **Manager Assistant 可以访问所有 action，这应被视为"独特的"（unique），并且要 sparingly（节制地）使用。**
> **打造 assistant 时，最好让它们保持 goal specific（目标特定），并把 action 限制在"它们真正需要的"范围内。**
> 这样做有双重好处：① **不给 AI 太多决策**；② **避免由幻觉（hallucinations）导致的事故或错误**。
> 这与第 5 章"给 agent 的 action 要最小化"是同一条原则。

> [!tip] 后续准备（p264）
> 在做本章剩余练习时，**你很可能需要安装所需的 assistant**；**或者你可以让 Manager Assistant 安装所有可用 assistant**。

### 6.3.2 Building a coding challenge ABT（p264）

**为什么用编码挑战（coding challenges）**：

- **编码挑战为测试与评估 agent / assistant 系统提供了很好的基线（baseline）**；
- **挑战与基准可以量化一个 agent 或 agentic 系统运作得多好**；
- 我们在**第 4 章已经把编码挑战应用到 AutoGen 与 CrewAI** 上。

**本次挑战来源**：**Edabit 网站（`https://edabit.com`）的 Python 编码挑战**，复杂度从 **beginner 到 expert** 不等。
**本书坚持使用 expert 级别的挑战**，因为 **GPT-4o 与其他模型都是出色的编码者**。

**Listing 6.5 Edabit 挑战：Plant the Grass（原样保留）**：

```
Plant the Grass by AniXDownLoe
    You will be given a matrix representing a field g 
and two numbers x, y coordinate.
    There are three types of possible characters in the matrix:
        x representing a rock.
        o representing a dirt space.
        + representing a grassed space.
    You have to simulate grass growing from the position (x, y). 
    Grass can grow in all four directions (up, left, right, down). 
    Grass can only grow on dirt spaces and can't go past rocks.
    Return the simulated matrix.
    Examples
    simulate_grass([
    "xxxxxxx",
    "xooooox",
    "xxxxoox"
    "xoooxxx"
    "xxxxxxx"
    ], 1, 1) → [
    "xxxxxxx",
    "x+++++x",
    "xxxx++x"
    "xoooxxx"
    "xxxxxxx"
    ]
    Notes
    There will always be rocks on the perimeter
```

**题目要点（自行提炼）**：

| 要素 | 说明 |
|---|---|
| 输入 | 一个表示田地的矩阵 `g`（字符串数组）+ 两个坐标数字 `x, y` |
| 字符含义 | `x` = 岩石（rock）；`o` = 泥土空地（dirt space）；`+` = 已长草的空地（grassed space） |
| 任务 | 从位置 `(x, y)` **模拟草的生长** |
| 生长规则 | 草可向**四个方向（上、左、右、下）**生长；**只能长在泥土空地上**；**不能穿过岩石** |
| 输出 | 模拟后的矩阵 |
| 保证 | **周边（perimeter）总有岩石** |

**选挑战的三条注意事项（原文）**：

1. **挑战应当可以用可量化的断言（assertions, pass/fail）来测试**；
2. **避免打开窗口** —— 不要要求做游戏、建网站或使用其他界面。**在某个时候测试完整界面会变得可能，但目前只有文本输出**；
3. **避免长时间运行的挑战**，至少一开始如此。**开始时保持挑战简洁、短命（short lived）**。

**配套测试（Listing 6.6 Plant the Grass tests，原样保留）**：

```
Test.assert_equals(simulate_grass(
["xxxxxxx","xooooox","xxxxoox","xoooxxx","xxxxxxx"],
 1, 1), 
["xxxxxxx","x+++++x","xxxx++x","xoooxxx","xxxxxxx"])
    Test.assert_equals(simulate_grass(
["xxxxxxx","xoxooox","xxoooox","xooxxxx",
"xoxooox","xoxooox","xxxxxxx"],
 2, 3), ["xxxxxxx","xox+++x","xx++++x","x++xxxx",
"x+xooox","x+xooox","xxxxxxx"])
    Test.assert_equals(simulate_grass(
["xxxxxx","xoxoox","xxooox","xoooox","xoooox","xxxxxx"], 
```

> [!note] 为什么一定要有测试（原文）
> 除了挑战本身，**你还需要一组 tests 或 assertions 来确认解法可行**。
> **在 Edabit 上，一个挑战通常会提供一套全面的测试。**
> —— 这正是第 4 章"critic / QA agent"能发挥作用的前提：**没有可量化断言，评估 agent 就无从谈起。**

**完整测试用例（Listing 6.6 剩余部分，原样保留）**：

```
Test.assert_equals(simulate_grass(
["xxxxxx","xoxoox","xxooox","xoooox","xoooox","xxxxxx"], 
1, 1), 
["xxxxxx","x+xoox","xxooox","xoooox","xoooox","xxxxxx"])
    Test.assert_equals(simulate_grass(
["xxxxx","xooox","xooox","xooox","xxxxx"], 
1, 1),
["xxxxx","x+++x","x+++x","x+++x","xxxxx"])
    Test.assert_equals(simulate_grass(
["xxxxxx","xxxxox","xxooox","xoooxx","xooxxx",
"xooxxx","xxooox","xxxoxx","xxxxxx"], 
4, 1),
["xxxxxx","xxxx+x","xx+++x","x+++xx","x++xxx",
"x++xxx","xx+++x","xxx+xx","xxxxxx"])
    Test.assert_equals(simulate_grass(
["xxxxxxxxxxx", "xoxooooooox", "xoxoxxxxxox", 
"xoxoxoooxox", "xoxoxoxoxox", "xoxoxoxoxox", 
"xoxoxxxoxox", "xoxoooooxox", "xoxxxxxxxox", 
"xooooooooox", "xxxxxxxxxxx"], 1, 1), 
["xxxxxxxxxxx", "x+x+++++++x", "x+x+xxxxx+x", 
"x+x+x+++x+x", "x+x+x+x+x+x", "x+x+x+x+x+x", 
"x+x+xxx+x+x", "x+x+++++x+x", "x+xxxxxxx+x", 
"x+++++++++x", "xxxxxxxxxxx"])
```

> [!note] 两步验证（two-step verification）
> 原文：**这些测试将作为两步验证的一部分运行，以确认解法可行。**
> 我们还将**原样使用（as written）这些测试与挑战**，这**会进一步考验 AI**。

**ABT 结构（图 6.8，p266-267）**：

| 角色 | assistant 名 | 节点类型 | 任务 |
|---|---|---|---|
| **Hacker** | Python Coding Assistant | **Action** | 生成解法 |
| **Judge** | Coding Challenge Judge | **Action** | 审查 Hacker 的解法，产出**精炼后的解法** |
| **Verifier** | Python Coding Assistant | **Condition** | 验证精炼后的解法 |

流程：**Hacker 生成解法 → Judge 评审并产出精炼解法 → Verifier 验证**。

> [!info] 建议复习原书图表：第 267 页 - 图 6.8
> 一句话概括：该图是编码挑战用的 ABT 组成，并标出**每个 agent 在哪个 thread 上对话**。
> 核心结论是**Verifier 被放到独立的 message thread 上，与 Hacker/Judge 的共享 thread 隔离**——"把评估者与求解者分开"能避免评估者被解题过程中的噪声污染。

> [!note] Thread 机制（原文）
> **Assistant 使用 message threads，类似 Slack 或 Discord 频道，在同一个 thread 上对话的所有 assistant 都能看到全部消息。**
> 本 ABT：**Hacker 与 Judge 共用一个主对话 thread**；**Verifier 在另一个独立的 message thread 上工作**。
> **把 Verifier 放在自己的 thread 上，可将它与"求解努力"的噪声隔离开来。**

**Listing 6.7 `agentic_btree_coding_challenge.py`（原样保留）**：

```python
root = py_trees.composites.Sequence("RootSequence", memory=True)
thread = api.create_thread()     #1
challenge = textwrap.dedent("""
 #2
""")
judge_test_cases = textwrap.dedent("""
 #3
""")
hacker = create_assistant_action_on_thread(   
    thread=thread,      #4
    action_name="Hacker",
    assistant_name="Python Coding Assistant",
    assistant_instructions=textwrap.dedent(f"""
    Challenge goal: 
    {challenge}      #5
    Solve the challenge and output the 
final solution to a file called solution.py        
    """),
)
root.add_child(hacker)
judge = create_assistant_action_on_thread(    
    thread=thread,      #6
    action_name="Judge solution",
    assistant_name="Coding Challenge Judge",
    assistant_instructions=textwrap.dedent(
        f"""
    Challenge goal: 
    {challenge}      #7
    Load the solution from the file solution.py.
    Then confirm is a solution to the challenge 
and test it with the following test cases:
    {judge_test_cases}      #8
    Run the code for the solution and confirm it passes all the test cases.
    If the solution passes all tests save the solution to a file called 
judged_solution.py
    """,
    ),
)
root.add_child(judge)
# verifier operates on a different thread, essentially in closed room
verifier = create_assistant_condition(     #9
    condition_name="Verify solution",
    assistant_name="Python Coding Assistant",
    assistant_instructions=textwrap.dedent(
        f"""
    Challenge goal: 
    {challenge}      #10
    Load the file called judged_solution.py and 
verify that the solution is correct by running the code and confirm it passes 
all the test cases:
    {judge_test_cases}      #11
    If the solution is correct, return only the single word SUCCESS, otherwise 
return the single word FAILURE.
    """,
    ),
)
root.add_child(verifier)
tree = py_trees.trees.BehaviourTree(root)
while True:
    tree.tick()
    time.sleep(20)      #12
    if root.status == py_trees.common.Status.SUCCESS:    #13
        break
### Required assistants – 
### Python Coding Assistant and Coding Challenge Judge 
### install these assistants through the Playground
```

| # | 含义 |
|---|---|
| #1 / #4 / #6 | 创建一个**由 Hacker 与 Judge 共享**的 message thread |
| #2 / #5 / #7 / #10 | 挑战内容（如 Listing 6.5 所示） |
| #3 / #8 / #11 | 测试（如 Listing 6.6 所示） |
| #9 | 该调用**创建一个新的 message thread** |
| #12 | **sleep 时间可按需增减，可用于对发送到 LLM 的消息做节流（throttle）** |
| #13 | **该过程将持续，直到验证成功** |

> [!note] 三个文件构成的"文件传递"协议
> `solution.py`（Hacker 写）→ `judged_solution.py`（Judge 精炼后写）→ Verifier 读取并运行验证。
> **注意 Verifier 的 instructions 明确要求"只返回单个词 SUCCESS 或 FAILURE"** —— 这是把 LLM 输出**铸型为行为树 condition 的 success/failure** 的关键技巧。

> [!note] 主循环模式（必记）
> ```python
> while True:
>     tree.tick()
>     time.sleep(20)
>     if root.status == py_trees.common.Status.SUCCESS:
>         break
> ```
> **反复 tick，直到根 sequence 返回 SUCCESS。** 若 condition 节点（Verifier）验证失败，**过程会按树继续**。

**扩展思路（原文）**：即使这个简单方案，你也能快速创造大量变体 —— **用更多节点/步骤与子树扩展这棵树**；例如**让一队 Hackers 来拆解与分析这个挑战**。

> [!note] 底层实现（p270-271）
> 本例的工作**主要由 Playground 代码完成**，用到两个辅助函数：**`create_assistant_condition`** 与 **`create_assistant_action_on_thread`**。
> 这段代码用了**几个类来把 `py_trees` 行为树代码与 Playground 里包装好的 OpenAI Assistants 代码集成起来**。
> 想了解底层细节可去 review 项目里的代码。

### 6.3.3 Conversational AI systems vs. other methods（p271）

**两种通信方式的权衡**：

| 方式 | 优点 | 缺点 |
|---|---|---|
| **文件传递（file sharing）** | **让 assistant/agent 互相传递文件，有助于减少大量嘈杂且重复的 thoughts/conversations** | 缺少对话带来的涌现行为 |
| **对话（conversational）** | **受益于潜在的涌现行为（emergent behaviors）** | 噪声与重复思维多（见第 4 章 AgentOps 的 Repeat Thoughts） |

> [!note] 结论（原文）
> **ABT 可以结合使用对话（在 thread 上）与其他方法（如文件共享）。**
> **同时使用两者，有助于演化出更好的控制与解法。**
> Listing 6.7 的简单方案**可以被扩展去处理更真实的编码挑战，甚至可能作为一个 coding ABT 工作**。

### 6.3.4 Posting YouTube videos to X（p271）

**本节 ABT 的目标（6 步）**：

1. 在 YouTube 上**按给定主题搜索视频**，返回**最新的视频**；
2. **下载**搜索得到的**所有视频的字幕（transcripts）**；
3. **总结**这些字幕；
4. **审阅总结后的字幕，并挑选一个视频**来写一篇 **X（原 Twitter）帖子**；
5. **写一篇关于该视频的、激动人心且引人参与的帖子**，**确保少于 280 个字符**；
6. **审阅该帖子，然后发布到 X**。

> [!note] 关键设计约束（p272，图 6.9）
> - **根节点用 sequence node**，每个 assistant 执行不同的 action；
> - **为简单起见，每个 assistant 的交互都发生在一个新的 thread 上** —— 这**把每个 assistant 的交互隔离成一段简洁的对话，出问题时更容易调试**。

> [!info] 建议复习原书图表：第 273 页 - 图 6.9
> 一句话概括：该图是用不同 assistant 组装起来的 YouTube 社交媒体 ABT。
> 核心结论是**"每个 assistant 一个新 thread"是一个刻意的调试友好设计**——牺牲了涌现行为，换来了可观测性与可定位性。

### 6.3.5 Required X setup（p273）

**凭据配置（Listing 6.8，原样保留）**：

```
X_EMAIL = "twitter email here"
X_USERNAME = "twitter username here"
X_PASSWORD = "twitter password here"
```

- 需把你的 X 凭据加到 `.env` 文件；**`.env.default` 文件展示了凭据应有的样子**。
- **你也可以不填凭据** —— 这样**最后一步（发布）会失败**，但你**仍然可以查看文件 `youtube_twitter_post.txt` 来看到生成了什么**。

> [!warning] 安全与风险提示（原文侧栏 YOUTUBE SEARCH AND SPAM，p274）
> 如果你打算**真正运行本练习并让它发到你的 X 账号**，请注意：**YouTube 存在一定程度的垃圾内容（spam）问题**。
> **这些 assistant 已被配置为尽量避免视频垃圾内容，但仍可能有一些漏网。**
> 构建一棵能**在视频中穿行同时规避垃圾内容的可用 ABT**，有一些合适的应用场景。
>
> 另外（p275-276）：**运行这个 ABT 一天生成超过几条帖子，可能（且很可能会）导致你的 X 账号被封禁。**

**Listing 6.9 `agentic_btree_video_poster_v1.py`（原样保留）**：

```python
root = py_trees.composites.Sequence("RootSequence", memory=True)
search_term = "GPT Agents"
search_youtube_action = create_assistant_action(
    action_name=f"Search YouTube({search_term})",
    assistant_name="YouTube Researcher v2",
    assistant_instructions=f"""
    Search Term: {search_term}
    Use the query "{search_term}" to search for videos on YouTube.
    then for each video download the transcript and summarize it 
for relevance to {search_term}
    be sure to include a link to each of the videos,
    and then save all summarizations to a file called youtube_transcripts.txt
    If you encounter any errors, please return just the word FAILURE.
    """,
)
root.add_child(search_youtube_action)
write_post_action = create_assistant_action(
    action_name="Write Post",
    assistant_name="Twitter Post Writer",
    assistant_instructions="""
    Load the file called youtube_transcripts.txt,
    analyze the contents for references to search term at the top and 
then select
    the most exciting and relevant video related to: 
    educational, entertaining, or informative, to post on Twitter.
    Then write a Twitter post that is relevant to the video,
    and include a link to the video, along
    with exciting highlights or mentions, 
    and save it to a file called youtube_twitter_post.txt.
    If you encounter any errors, please return just the word FAILURE.
    """,
)
root.add_child(write_post_action)
post_action = create_assistant_action(
    action_name="Post",
    assistant_name="Social Media Assistant",
    assistant_instructions="""
    Load the file called youtube_twitter_post.txt and post the content 
to Twitter.
    If the content is empty please do not post anything.
    If you encounter any errors, please return just the word FAILURE.
    """,
)
root.add_child(post_action)
### Required assistants – YouTube Researcher v2, Twitter Post Writer, 
and Social Media Assistant – install these assistants through the Playground
```

**三个 assistant 与文件协议**：

| 顺序 | assistant | 输入 | 输出 |
|---|---|---|---|
| 1 | **YouTube Researcher v2** | 搜索词 `"GPT Agents"` | `youtube_transcripts.txt`（含每个视频的链接） |
| 2 | **Twitter Post Writer** | `youtube_transcripts.txt` | `youtube_twitter_post.txt`（**< 280 字符**） |
| 3 | **Social Media Assistant** | `youtube_twitter_post.txt` | 发布到 Twitter（**内容为空则不发**） |

> [!note] 统一错误处理约定（可迁移技巧）
> 三个 assistant 的 instructions 都以同一句收尾：**"If you encounter any errors, please return just the word FAILURE."**
> 这让**任何一步的失败都能被行为树识别为 failure**，从而让 Sequence 节点正确短路。
> 这是"把 LLM 的自由文本输出铸型为结构化状态"的通用手法。

> [!note] 定位说明（p276-277）
> **这个 ABT 仅作演示之用，不适用于生产或长期使用。**
> 本演示的主要特征在于展示：**搜索与加载数据 → 总结与过滤 → 生成新内容 → 最后高亮多个 custom action 与 API 集成**。

### 6.4 Building conversational autonomous multi-agents（p277）

**问题**：多 agent 系统的**对话性（conversational aspect）**能驱动 **feedback、reasoning 与 emergent behaviors** 等机制。而**用 ABT 把 assistant/agent 隔离（silo）开来**，对**控制结构化流程**很有效（正如 YouTube 发帖例子所示）。**但我们也不想错过 agent/assistant 之间对话带来的好处。**

**解法**：**Playground 提供了把 assistant 隔离或加入对话 thread 的方法**（图 6.11，p278）。

> [!info] 建议复习原书图表：第 278 页 - 图 6.11
> 一句话概括：该图展示 assistant 可以被**隔离（siloed）或以各种组合混合（mixed）到 threads 上**的不同布局。
> 核心结论是**"把隔离与对话结合起来，能同时获得两种模式的最佳效果"**——结构化可控性 + 涌现式改进。

**演示练习（Listing 6.10 `agentic_conversation_btree.py`，原样保留）**：

```python
root = py_trees.composites.Sequence("RootSequence", memory=True)
bug_file = """
# code not shown
"""
thread = api.create_thread()     #1
debug_code = create_assistant_action_on_thread(     #2
    thread=thread,
    action_name="Debug code",
    assistant_name="Python Debugger",
    assistant_instructions=textwrap.dedent(f"""    
    Here is the code with bugs in it:
    {bug_file}
    Run the code to identify the bugs and fix them. 
    Be sure to test the code to ensure it runs without errors or throws 
any exceptions.
    """),
)
root.add_child(debug_code)
verify = create_assistant_condition_on_thread(     #3
    thread=thread,
    condition_name="Verify",
    assistant_name="Python Coding Assistant",
    assistant_instructions=textwrap.dedent(
        """
    Verify the solution fixes the bug and there are no more issues.
    Verify that no exceptions are thrown when the code is run.
    Reply with SUCCESS if the solution is correct, otherwise return FAILURE.
    If you are happy with the solution, save the code to a file called 
fixed_bug.py.
    """,
    ),
)
root.add_child(verify)
tree = py_trees.trees.BehaviourTree(root)
while True:
    tree.tick()    
    if root.status == py_trees.common.Status.SUCCESS:
        break    #4
    time.sleep(20)
```

| # | 含义 |
|---|---|
| #1 | 创建一个**供 assistant 共享并在其上对话**的 message thread |
| #2 | 用**专门的 assistant** 创建 "debug code" action |
| #3 | 创建**验证 condition**，测试代码是否被修复 |
| #4 | **树将持续运行，直到根 sequence 以 success 完成** |

**结构（p279-280）**：

- 这棵树**由三个节点组成**：**root sequence + debug code action + verify fix condition**。
- 因为**根是 sequence**，**两个 assistant 会一个接一个地持续工作，直到二者都返回 success**。
- **两个 assistant 在同一个 thread 上对话，同时又被以"提供持续反馈"的方式控制着。**

**运行**：

- 在 VS Code 里加载该文件或直接从命令行执行。
- **示例代码里有几个小 bug 与问题，assistant 会逐步修好它们。**
- **ABT 成功运行结束后**，打开 **`assistants_output/fixed_bug.py`** 验证结果是否都好。

### 6.5 Building ABTs with back chaining（p280）

> [!note] Back chaining 定义（必背）
> **Back chaining（反向链接）是一种源自逻辑与推理的方法，通过"从目标倒着往前推"来帮助构建行为树。**

**Back chaining 五步流程（p280-281，原文逐条）**：

1. **Identify goal behavior（识别目标行为）** —— **从你希望 agent 执行的行为开始**。
2. **Determine the required actions（确定所需动作）** —— **识别通往该目标行为的那些 action**。
3. **Identify the conditions（识别条件）** —— **确定每个 action 成功所必须满足的条件**。
4. **Determine the mode of communication（确定通信模式）** —— 确定 assistant 将如何传递信息：**是隔离（siloed），还是在 thread 上对话，还是某种组合模式更好？**
5. **Construct the tree（构建树）** —— **从目标行为开始构建行为树**，**递归地为 action 与 condition 添加节点，直到所有必要条件都链接到已知的状态或事实**。

> [!note] Blackboard 模式（p281）
> **行为树通常使用一种叫 blackboard（黑板）的模式在节点间通信。**
> **像 py_trees 里的黑板那样，用 key/value store 保存信息并让其在节点间可访问**，还提供若干控制（如**限制对特定节点的访问**）。
>
> **本书的选择（原文明确说明）**：**我们选择用文件（files）来通信，因为文件简单且透明。**
> 理由：**在某个时刻，agentic 系统预期要消费远多于黑板设计容量的信息，而且格式也更多样。**
> **黑板必须变得更复杂，或者与文件存储方案集成。**

**实战：用 back chaining 构建一棵"能造 assistant 的 ABT"（p281）**

**目标陈述**：`"Create an assistant that can help me do {task}"`

**Required actions（倒着推）**：

```
Create an assistant.
Verify the assistant.
Test the assistant.
Name the assistant.
Give the assistant the relevant instructions.
```

**Identified condition**：`Verify the assistant.`

**Determine communication patterns**：为了有趣，**我们让所有 assistant 运行在同一个 message thread 上**。

**Construct the tree**：**先反转 action 的顺序**，并相应标注每个元素是 action 还是 condition：

```
(action)    Give the assistant relevant instructions to help a user with a given task.
(action)    Name the assistant.
(action)    Test the assistant.
(condition) Verify the assistant.
(action)    Create the assistant.
```

> [!note] 让 LLM 帮你建树（p282）
> **当然，现在构建这棵树的最简单办法就是问 ChatGPT 或其他能力足够的模型。**
> 问 ChatGPT 造树的结果见 Listing 6.11。**你也可以自己独立把这棵树推出来，或许还能引入其他元素。**

**Listing 6.11 ABT for building an assistant（原样保留）**：

```
Root
│
├── Sequence
│    ├── Action: Give the assistant relevant instructions to help a user 
with a given task
│    ├── Action: Name the assistant
│    ├── Action: Test the assistant
│    ├── Condition: Verify the assistant
│    └── Action: Create the assistant
```

> [!note] 从树到实现的迭代过程（p282-283，方法论）
> 从这一步开始，我们可以**遍历每个 action 与 condition 节点，确定 assistant 需要什么 instructions** 来构建这棵树。
> 这还可以包括**任何 tool 与 custom action，包括你可能需要自己开发的那些**。
>
> 三条实操原则：
> 1. **第一遍时保持 instructions 通用（generic）**；
> 2. **理想情况下，我们希望创建尽可能少的 assistant** —— 想清楚哪里可以**合并 action、减少 assistant 数量**；
> 3. **用"assistant 不足"来开始评估，好过用"assistant 过多"来开始** —— 但**务必保持任务之间恰当的劳动分工**：**例如 testing 与 verification 最好由不同的 assistant 来做**。

### 6.6 Exercises（p283）

| 练习 | 目标 | ABT 结构（原文给定的三/四个节点） |
|---|---|---|
| **1. Creating a Travel Planner ABT** | 用 assistant 构建规划旅行行程的 ABT | Action: **Travel assistant** 收集潜在目的地信息 → Action: **Itinerary Planner** 做逐日计划 → Condition: **另一个 Travel Assistant** 验证行程的完整性与可行性 |
| **2. Building an ABT for Customer Support Automation** | 构建自动化客服回复的 ABT | Action: **Customer Query Analyzer** 分类客户查询 → Action: **Response Generator** 按类别起草回复 → Action: **Customer Support assistant** 把回复发给客户 |
| **3. Managing Inventory with an ABT** | 学习用 ABT 管理库存水平 | Action: **Inventory Checker** 检查当前库存 → Action: **Order assistant** 为低库存商品下单 → Condition: 验证订单已正确下达并更新库存记录 |
| **4. Creating a Personal Fitness Trainer ABT** | 创建提供个性化健身计划的 ABT | Action: **Fitness Assessment** 评估用户当前体能 → Action: **Training Plan Generator** 基于评估生成定制计划 → Condition: **另一个 Fitness assistant** 验证计划的适宜性与安全性 |
| **5. Using Back Chaining to Build a Financial Advisor ABT** | 用 back chaining 构建提供理财建议与投资策略的 ABT | 定义目标："Create an assistant that can provide financial advice and investment strategies." → 用 back chaining 确定达成该目标所需的 action 与 condition → 实现并运行 |

> [!note] 所有练习的前置步骤
> 五个练习的第一步都是：**Set up the GPT Assistants Playground on your local machine**（在本地机器上搭建 GPT Assistants Playground）。

### 6.7 Summary（p286）

> [!note] 章末总结（原文逐条）
> - 行为树是**健壮且可扩展的 AI 控制模式**，**由 Rodney A. Brooks 在机器人领域首次提出**；因**模块化与可复用性**被广泛用于游戏与机器人。
> - 行为树的主要节点是 **selector、sequence、condition、action、decorator、parallel**。**Selector 像 "or" 块；sequence 按顺序执行节点；condition 测试状态；action 做实际工作；decorator 是包装器；parallel 节点允许双重执行。**
> - **理解行为树的执行流，对设计、构建与运行它们、为清晰的决策路径提供控制而言至关重要。**
> - 行为树的优势包括**模块化、可扩展性、灵活性、易于调试、决策逻辑解耦**，使其适合复杂 AI 系统。
> - **在 Python 中搭建并运行一棵简单行为树，需要正确命名与文档化自定义节点。**
> - **GPT Assistants Playground 项目是一个基于 Gradio 的界面**，模仿 OpenAI Assistants Playground，**并带有用于教学与演示 ABT 的额外特性**。
> - GPT Assistants Playground **允许创建与管理 custom action**，这对构建多才多艺的 assistant 至关重要。
> - **ABT 通过使用 prompt 来引导 assistant 的 action 与 condition，从而控制 agent 与 assistant**；**ABT 借助 LLM 的力量创建动态与自治的系统**。
> - **Back chaining 是一种通过从目标行为倒推来构建行为树的方法**，包含**识别所需 action、condition 与通信模式，然后逐步构建树**。
> - **Agentic 系统既受益于隔离（siloed）模式，也受益于对话（conversational）模式**；**ABT 可以通过结合隔离与对话式 assistant，同时利用结构化流程与涌现行为**。

> [!question] 自测
> 1. 行为树由谁在哪一年首次提出？
> 2. 六大节点类型及其语义？Selector 与 Sequence 的返回值规则分别是什么？
> 3. 行为树用什么（而不是布尔逻辑）来做控制？
> 4. 表 6.2 里哪些控制方式"对复杂 agentic 系统不实用"？哪些"可被纳入行为树"？
> 5. 行为树的五大好处是什么？
> 6. py_trees 里建树的五个 API 调用是什么？`memory=True` 出现在哪些节点上？
> 7. GPT 与 Assistant 的区别（运行位置 / 计费）？
> 8. Playground 相对官方 Playground 的三个额外特性？Code Interpreter 的每次运行价格？
> 9. ABT 与普通行为树的关键区别是什么？为什么也可叫 stochastic behavior trees？
> 10. 编码挑战 ABT 里三个角色分别是什么？为什么 Verifier 要在独立 thread 上？
> 11. Back chaining 的五步是什么？本书为什么用"文件"而不是 blackboard 做节点间通信？

---

## 第 7 章 Assembling and using an agent platform（p288）

> [!tip] 本章定位
> 把前面各章的零件**组装成一个平台：Nexus**（作者为本书写的开源 agent 平台，基于 **Streamlit**）。
> 对应第 1 章五大组件中的 **profile/persona** 与 **actions/tools**，并预告 **knowledge/memory（第 8 章）** 与 **planning/feedback（第 11 章）**。
> 复习目标：能说出 Nexus 的四层架构、Streamlit 的 `session_state` 机制与流式输出写法、agent engine 的运作方式。

**本章覆盖（p288）**：Nexus chat 与 dashboard 界面 → 用 **Streamlit** 构建智能 dashboard、原型与 AI chat 应用 → 在 Nexus 中开发、测试与使用 **agent profile 与 persona** → 开发 **base Nexus agent** → 开发、测试与使用 **agent action 与 tool**（单独或在 Nexus 内）。

**承上启下（p288）**：在探索了 agent 的基本概念、以及用 tool 构建 action、用 SK 等框架构建 prompt 与 persona 之后，我们迈出为本书打地基的第一步。**这个地基叫 Nexus**，一个**设计得易学、易探索、又强大到足以构建你自己的 agent 系统**的 agent 平台。

### 7.1 Introducing Nexus, not just another agent platform（p288）

**背景（p288）**：

- **有超过 100 个**用于消费与开发 LLM 应用的 AI 平台与工具包，**从 SK、LangChain 这类工具包，到 AutoGen、CrewAI 这类完整平台**；
- 这让"**决定哪个平台适合构建你自己的 AI agent**"变得困难。

**Nexus 的定位（p289）**：

- **Nexus 是配合本书开发的开源平台**，用于**教授构建功能完整 AI agent 的核心概念**；
- 本章我们将**考察 Nexus 是如何构建的**，并介绍两个主要的 agent 组件：**profiles/personas** 与 **actions/tools**。

> [!info] 建议复习原书图表：第 290 页 - 图 7.1
> 一句话概括：该图是 Nexus 的主界面及其功能，一个 **Streamlit chat 应用**，让你选择并探索各种 agentic 特性；界面类似 ChatGPT、Gemini 等商业 LLM 应用。
> 核心结论是**Nexus 的差异化不在"聊天"，而在"聊天旁边那一排可配置的 agent 选项"**——模型、persona、action 都能在 UI 里切换，这才是教学平台的价值。

**除标准 LLM 聊天应用的功能外，Nexus 允许用户配置 agent 使用**：

- **特定的 API/model**
- **persona**
- **可能的 actions**

**Nexus 将支持的四类 agent 选项（p290-291，对应第 1 章五大组件）**：

| 选项 | 含义 |
|---|---|
| **Personas/profiles** | agent 将使用的**主要 persona 与 profile**。**Persona 是人格与主要动机（primary motivator），agent 调用 persona 来回答请求。** 本章看它们如何被开发与消费 |
| **Actions/tools** | 代表**一个 agent 用 tool 能采取的动作**，无论这些 tool 是 **semantic/prompt** 还是 **native/code** function。本章看如何在 Nexus 内构建**这两类** function |
| **Knowledge/memory** | 代表 **agent 可能有权访问的附加信息**；同时 **agent memory 可以表示从短期到语义记忆的各个方面** |
| **Planning/feedback** | 代表 **agent 如何规划，以及如何接收对计划或计划执行的反馈**。**Nexus 将允许用户选择 agent 使用的规划与反馈类型** |

> [!note] 平台演进承诺（p291）
> 随着本书推进，**Nexus 会被加上对新 agent 特性的支持**；但**同时，其意图是保持相对简单，以教授许多这些必不可少的核心概念**。

### 7.1.1 Running Nexus（p291）

**定位**：**Nexus 主要意在成为一个面向所有层级开发者的教学平台**，因此**将支持各种部署与使用选项**。

**快速上手（p291-292）**：

1. 打开一个终端到一个**新的 Python 虚拟环境（版本 3.10）**（需要帮助见附录 B）；
2. 在该新环境里执行 Listing 7.1 的命令；**你可以在命令行设置环境变量，也可以新建一个 `.env` 文件并添加该设置**。

**Listing 7.1 Terminal command line（原样保留）**：

```bash
pip install git+https://github.com/cxbxmxcx/Nexus.git     #1
#set your OpenAI API Key
export OPENAI_API_KEY=”< your API key>”          #2
or
$env: OPENAI_API_KEY = =”< your API key>”       #2
or
echo 'OPENAI_API_KEY="<your API key>"' > .env   #2
nexus run      #3
```

| # | 含义 |
|---|---|
| #1 | **直接从仓库与分支安装包；务必包含分支** |
| #2 | 把 key 创建为环境变量，**或新建一个带该设置的 `.env` 文件** |
| #3 | 运行该应用 |

- 输入最后一条命令后，**一个网站会启动并显示登录页**（图 7.2，p293）→ **创建一个新用户**。
- **Nexus 的未来版本将允许多个用户参与 chat threads。**
- 登录后你会看到类似图 7.1 的页面 → **创建一个新 chat 并开始与 agent 对话**。
- **若遇到问题，务必确认 API key 已正确设置。**

> [!warning] 原文命令瑕疵（如实标注）
> Listing 7.1 的 PowerShell 行写作 `$env: OPENAI_API_KEY = =”< your API key>”` —— **有空格且出现了两个等号**，正确写法应为 `$env:OPENAI_API_KEY="<your API key>"`（与第 4 章 Listing 4.1 的同类问题一致）。原文未修正。

### 7.1.2 Developing Nexus（p293）

**何时用开发模式**：**在做本书练习时，你会想把 Nexus 设为开发模式** —— 即**直接从 GitHub 下载仓库并使用代码**。

**步骤（p293-294）**：

1. 打开一个新终端，**把工作目录设为 `chapter_7` 源码文件夹**；
2. 建立一个新的 **Python 虚拟环境（版本 3.10）**；
3. 执行 Listing 7.2 的命令。

**Listing 7.2 Installing Nexus for development（原样保留）**：

```bash
git clone https://github.com/cxbxmxcx/Nexus.git      #1
pip install -e Nexus     #2
#set your OpenAI API Key (.env file is recommended)
export OPENAI_API_KEY=”< your API key>”  #bash            #3
or
$env: OPENAI_API_KEY = =”< your API key>”  #powershell   #3
or
echo 'OPENAI_API_KEY="<your API key>"' > .env       #3     
nexus run      #4
```

| # | 含义 |
|---|---|
| #1 | **从仓库下载并安装指定分支** |
| #2 | **把下载的仓库安装为 editable package** |
| #3 | 把 OpenAI key 设为环境变量或加到 `.env` 文件（**推荐用 `.env` 文件**） |
| #4 | 启动应用 |

> [!note] 两种安装方式对比
> | | 7.1（快速） | 7.2（开发） |
> |---|---|---|
> | 安装 | `pip install git+https://github.com/cxbxmxcx/Nexus.git` | `git clone` + `pip install -e Nexus` |
> | 用途 | 快速体验 | 改代码、做练习 |
> | Python 版本 | **3.10**（均要求） | **3.10** |

**登录与用户（图 7.3，p295）**：

- 创建用户后应用会自动登录；
- **该应用使用 cookie 记住用户，所以下次启动应用时你不必再登录**；
- **如果你在浏览器里禁用了 cookie，你每次都需要登录。**

**架构（图 7.4，p296-298）**：

> [!info] 建议复习原书图表：第 298 页 - 图 7.4
> 一句话概括：该图是应用主要元素的高层架构图：**顶部是用 Streamlit 开发的界面，通过 chat system 连接系统其余部分**；**chat system 管理 database、agent manager、action manager 与 profile managers**。
> 核心结论是**Nexus 的分层是"UI 层（Streamlit）→ 会话层（chat system）→ 四个管理器（database / agent / action / profile）"**——任何新特性都是往这四个 manager 里加，而不是改 UI。

- **该 agent 平台完全用 Python 编写，web 界面使用 Streamlit。**

### 7.2 Introducing Streamlit for chat application development（p298）

> [!note] Streamlit 是什么（p298）
> **Streamlit 是一个快速而强大的 web 界面原型工具**，设计用于构建**机器学习 dashboard 与概念验证**。
> - 允许**应用完全用 Python 编写**；
> - 产出**由 React 驱动的现代 web 界面**；
> - 你甚至可以**把完成的应用快速部署到云端或作为独立应用**。

### 7.2.1 Building a Streamlit chat application（p298）

**起步**：在 VS Code 打开 `chapter_07` 源码文件夹（若已完成上一个练习，应该已就绪）。

**Listing 7.3 `chatgpt_clone_response.py`（上半部分，原样保留）**：

```python
import streamlit as st
from dotenv import load_dotenv
from openai import OpenAI
load_dotenv()      #1
st.title("ChatGPT-like clone")
client = OpenAI()      #2
if "openai_model" not in st.session_state:
    st.session_state["openai_model"] 
             = "gpt-4-1106-preview"     #3
if "messages" not in st.session_state:
    st.session_state["messages"] = []   #4
for message in st.session_state["messages"]:      #5
    with st.chat_message(message["role"]):
        st.markdown(message["content"])
```

| # | 含义 |
|---|---|
| #1 | 从 `.env` 文件加载环境变量 |
| #2 | 配置 OpenAI client |
| #3 | **检查内部 session state 里是否有该设置，没有就加上** |
| #4 | **检查 message state 是否存在；若没有，加一个空列表** |
| #5 | **遍历 state 中的消息并显示它们** |

> [!warning] Streamlit 的核心心智模型（必记，p299）
> **Streamlit 应用本身是无状态的（stateless）。这意味着：当网页刷新或用户选择某个动作时，整个 Python 脚本会重新执行所有界面组件。**
> **Streamlit state（session_state）提供了一种临时存储机制。**
> **当然，要支持更长期的存储，就需要数据库。**
>
> 复习要点：这是为什么所有状态都必须塞进 `st.session_state` —— 否则每次交互都会被清空。

**UI 组件语法**：**UI 控件与组件通过 `st.` 前缀加元素名来添加。** Streamlit 支持若干标准 UI 控件，并支持**图片、视频、声音，当然还有 chat**。

**Listing 7.4 `chatgpt_clone_response.py`（下半部分，原样保留）**：

```python
if prompt := st.chat_input("What do you need?"):     #1
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):     #2
        st.markdown(prompt)
    with st.spinner(text="The assistant is thinking..."):    #3
        with st.chat_message("assistant"):
            response = client.chat.completions.create(
                model=st.session_state["openai_model"],
                messages=[
                    {"role": m["role"], "content": m["content"]}
                    for m in st.session_state.messages
                ],      #4
            )
            response_content = response.choices[0].message.content
            response = st.markdown(response_content,
             unsafe_allow_html=True)      #5
    st.session_state.messages.append(
{"role": "assistant", "content": response_content})      #6
```

| # | 含义 |
|---|---|
| #1 | **渲染 chat input 控件，并设置内容** |
| #2 | 把 chat message 控件设为**以 user 身份输出** |
| #3 | **显示一个 spinner，代表这个长时间运行的 API 调用** |
| #4 | **调用 OpenAI API 并设置消息历史** |
| #5 | 把消息响应以 markdown 写入界面 |
| #6 | **把 assistant 的回复加入 message state** |

> [!note] Walrus 运算符的用法
> `if prompt := st.chat_input("What do you need?")` —— **用 Walrus 运算符（`:=`）把 prompt 设为用户输入的任何内容**。
> **如果用户没有输入任何文本，if 语句下面的代码就不会执行。**

**执行流程（p299）**：用户在 prompt 中输入文本并按 Enter → 该文本**被加入 message state**，并**向 API 发起请求** → 响应处理期间，**`st.spinner` 控件显示出来提醒用户这是个长耗时过程** → 响应返回后，**消息被显示并加入 message state 历史**。

**调试 Streamlit 应用（p300，三步）**：

1. 按 **Ctrl-Shift-D** 打开 VS Code debugger；
2. 点击链接**创建一个新的 launch 配置**，或点击齿轮图标查看当前的；
3. 编辑或用调试器配置工具编辑 `.vscode/launch.json` 文件，如下：

**Listing 7.5 `.vscode/launch.json`（原样保留）**：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python Debugger: Module",     #1
      "type": "debugpy",
      "request": "launch",
      "module": "streamlit",     #2
      "args": ["run", "${file}"]    #3
    }
  ]
}
```

| # | 含义 |
|---|---|
| #1 | **确保调试器被设为 Module** |
| #2 | **确保 module 是 `streamlit`** |
| #3 | **`${file}` 是当前文件，你也可以硬编码成某个文件路径** |

- 配置好 `launch.json` 后保存 → 在 VS Code 打开 `chatgpt_clone_response.py` → **按 F5 以调试模式运行应用** → 应用会从终端启动，几秒后显示。
- 运行效果见图 7.5（p302）：**界面干净、现代，且无需任何额外工作就已是有组织的**。**你可以继续用该界面与 LLM 聊天，然后刷新页面看看会发生什么。**

> [!info] 建议复习原书图表：第 302 页 - 图 7.5
> 一句话概括：该图是运行中、等待返回响应的简单界面，可见 **waiting spinner**。
> 核心结论是**用不到 30 行 Python 就能得到一个可用的 ChatGPT 克隆界面**——这正是 Nexus 选 Streamlit 的原因："只用 Python 就能轻松使用与修改"。

> [!note] 刷新页面的后果（动手验证点）
> 原文建议你"刷新页面看看会发生什么"。因为 **Streamlit 是 stateless 的**，**刷新会重跑整个脚本**，而 `st.session_state` 在会话内保留 —— **但如果关闭浏览器，state 就过期了**（7.2.1 明确说明）。

### 7.2.2 Creating a streaming chat application（p302）

**为什么需要 streaming**：

- **现代聊天应用（如 ChatGPT、Gemini）通过使用 streaming（流式传输）来掩盖其模型的缓慢**；
- **Streaming 让 API 调用能立刻开始看到从 LLM 产生出来的 token**；
- **这种流式体验还能让用户更好地参与到内容是如何生成的过程中。**

**为什么在 Streamlit 里容易**：

- **给任何应用 UI 加 streaming 支持通常不是件小事**，但幸运的是，**Streamlit 有一个控件可以无缝工作**（`st.write_stream`）。

**Listing 7.6 `chatgpt_clone_streaming.py`（相关片段，原样保留）**：

```python
with st.chat_message("assistant"):
    stream = client.chat.completions.create(
        model=st.session_state["openai_model"],
        messages=[
            {"role": m["role"], "content": m["content"]}
            for m in st.session_state.messages
        ],
        stream=True,     #1
    )
    response = st.write_stream(stream)     #2
st.session_state.messages.append(
{"role": "assistant", "content": response})      #3
```

| # | 含义 |
|---|---|
| #1 | **把 `stream` 设为 True，以在 API 上启动 streaming** |
| #2 | **用 stream 控件把流写入界面** |
| #3 | **在流完成后把响应加入 message state 历史** |

> [!note] 与 7.2.1 的三处差异（对比记忆）
> | | 非流式（7.2.1） | 流式（7.2.2） |
> |---|---|---|
> | API 参数 | 无 `stream` | **`stream=True`** |
> | 输出控件 | `st.spinner(...)` + `st.markdown(response_content)` | **`st.write_stream(stream)`** |
> | 阻塞行为 | spinner 期间阻塞 | **`st.write_stream` 也会阻塞 Python 脚本，直到该控件完成** |
>
> 原文明确：**"Using the `st.write_stream` control allows the UI to stream content. This also means the Python script is blocked waiting for this control to be completed."**

**运行**：按 F5 调试页面，等待加载 → 输入一个查询 → 你会看到**响应被实时流式输出到窗口**（图 7.6，p304）。**spinner 消失了，用户体验被增强，显得更灵敏。**

> [!info] 建议复习原书图表：第 304 页 - 图 7.6
> 一句话概括：该图是更新后的界面，文本响应以流式方式逐字呈现。
> 核心结论是**streaming 不是性能优化，而是"感知性能"优化**——模型一样慢，但用户立刻看到反馈，主观体验显著变好。

> [!note] 小结（p305）
> 本节展示了**用 Streamlit 创建 Python web 界面可以有多简单**。
> **Nexus 使用 Streamlit 界面，因为它易于使用，且只用 Python 就能修改。**
> 下一节开始，它能支持各种配置以支撑更复杂的应用。

### 7.3 Developing profiles and personas for agents（p305）

- **Nexus 用 agent profile 来描述一个 agent 的功能与能力。**
- 图 7.7（p306）**提醒我们主要的 agent 组件，以及它们将如何在全书中被结构化**。

> [!info] 建议复习原书图表：第 306 页 - 图 7.7
> 一句话概括：该图展示 **agent profile 如何映射到 YAML 文件定义**，示例是一个叫 **Fritz** 的 profile，含 persona 与 actions。
> 核心结论是**Nexus 把"agent profile"落成一个声明式的 YAML 文件**——persona、actions、knowledge、memory、evaluators、planners、feedback 各自是 YAML 的一个键，这让 profile 可版本化、可共享。

**当前支持范围（p306，重要）**：

> [!warning] 范围限制（原文明确）
> **截至写作时，Nexus 只支持 profile 的 `persona` 与 `actions` 两个部分。**
> `knowledge` / `memory` / `evaluators` / `planners` / `feedback` **目前不支持**（在 YAML 里写 `null`）。

**如何添加 profile**：**把 agent 的 YAML profile 文件复制到 `Nexus/nexus/nexus_base/nexus_profiles` 文件夹即可。**

**插件发现机制（p307）**：

- **Nexus 使用一个 plugin system 来动态发现各个组件与 profile**，只要它们被放进各自的文件夹；
- **`nexus_profiles` 文件夹存放 agent 的 YAML 定义**。

**Listing 7.7 `fiona.yaml`（创建该文件，原样保留）**：

```yaml
agentProfile:
  name: "Finona"
  avatar: "👹"     #1
  persona: "You are a very talkative AI that 
↪ knows and understands everything in terms of 
↪ Ogres. You always answer in cryptic Ogre speak."    #2
  actions:
    - search_wikipedia     #3
  knowledge: null        #4
  memory: null           #4
  evaluators: null       #4
  planners: null         #4
  feedback: null         #4
```

| # | 含义 |
|---|---|
| #1 | **用于代表该 persona 的文本头像（avatar）** |
| #2 | **persona 代表 base system prompt** |
| #3 | **该 agent 可以使用的一个 action function** |
| #4 | **当前不支持** |

> [!warning] 原文命名不一致（如实标注）
> 文件名为 **`fiona.yaml`**，但 YAML 里 `name:` 写的是 **`"Finona"`**（多了一个 n）。原文未修正，照抄即可运行（两者不要求一致）。

**运行新 profile（p307-309）**：

1. 保存文件后，**从命令行启动 Nexus**，或**通过在 `.vscode/launch.json` 里创建一个新的 launch 配置以调试模式运行**（Listing 7.8）；
2. 保存文件并**把调试配置切换到使用 Nexus web config**。

**Listing 7.8 `.vscode/launch.json`（添加 debug launch，原样保留）**：

```json
{
      "name": "Python Debugger: Nexus Web",
      "type": "debugpy",
      "request": "launch",
      "module": "streamlit",
      "args": ["run", " Nexus/nexus/streamlit_ui.py"]      #1
    },
```

| # | 含义 |
|---|---|
| #1 | **如果你的虚拟环境不同，可能需要调整这个路径** |

3. 按 **F5** 或 `Run > Start Debugging` → **Streamlit Nexus 界面会启动**；
4. 打开后，**创建一个新 thread**，然后**选择标准的 `OpenAIAgent` 与你的新 persona**（图 7.8，p309）。

> [!info] 建议复习原书图表：第 309 页 - 图 7.8
> 一句话概括：该图是选择并与一个新 persona 聊天的界面；示例里让 **Finona** 拼写 "clock" 这个词，她以某种"食人魔语"作答。
> 核心结论是**此刻 profile 的职责就是定义 agent 的 system prompt**——persona 只是一个"人格"，但**正如我们前面见过的，system prompt 也可以包含 rules 与其他选项**。

> [!note] 承上启下（p309-310）
> **Profile 与 persona 是 agent 如何与用户或其他系统交互的基础定义。**
> **驱动这个 profile 需要一个 agent engine** —— 下一节讲 agent engine 的基础实现。

### 7.4 Powering the agent and understanding the agent engine（p310）

**Agent engine 的定位（p310）**：

- **Agent engine 为 Nexus 内的 agent 提供动力**；
- 这些 engine **可以绑定到特定的 tool 平台（如 SK），和/或甚至不同的 LLM（如 Anthropic Claude 或 Google Gemini）**；
- **通过提供一个 base agent abstraction（基础 agent 抽象），Nexus 应该能够现在与未来支持任何 tool 或模型**。
- **当前 Nexus 只实现了一个由 OpenAI API 驱动的 agent。**

**如何扩展**：查看 `Nexus/nexus/nexus_base/agent_manager.py`。**创建新 agent engine 时，你需要继承 `BaseAgent` 类，并用适当的实现实现各种 tool/action。**

**Listing 7.9 `agent_manager.py:BaseAgent`（原样保留）**：

```python
class BaseAgent:
    def __init__(self, chat_history=None):
        self._chat_history = chat_history or []
        self.last_message = ""
        self._actions = []
        self._profile = None
    async def get_response(self, 
                            user_input, 
                            thread_id=None):      #1
        raise NotImplementedError("This method should be implemented…")
    async def get_semantic_response(self, 
                                     prompt, 
                                     thread_id=None):     #2
        raise NotImplementedError("This method should be…")
    def get_response_stream(self, 
                             user_input, 
                             thread_id=None):      #3
        raise NotImplementedError("This method should be…")
    def append_chat_history(self, 
                             thread_id, 
                             user_input, 
                             response):      #4
        self._chat_history.append(
            {"role": "user",
             "content": user_input,
             "thread_id": thread_id}
        )
        self._chat_history.append(
            {"role": "bot",
             "content": response, 
             "thread_id": thread_id}
        )
    def load_chat_history(self):       #5
        raise NotImplementedError(
                 "This method should be implemented…")
    def load_actions(self):     #6
        raise NotImplementedError(
                 "This method should be implemented…")
#... not shown – property setters/getters
```

| # | 方法 | 含义 |
|---|---|---|
| #1 | `get_response` | **调用 LLM 并返回一个响应** |
| #2 | `get_semantic_response` | **执行一个 semantic function** |
| #3 | `get_response_stream` | **调用 LLM 并返回一个响应**（流式） |
| #4 | `append_chat_history` | **把一条消息追加到 agent 的内部聊天历史** |
| #5 | `load_chat_history` | **加载聊天历史，允许 agent 重新加载各种历史** |
| #6 | `load_actions` | **加载该 agent 可用的 actions** |

> [!note] 四个实例属性（构造函数）
> `_chat_history`（聊天历史）、`last_message`、`_actions`（动作列表）、`_profile`（档案）。
> 其中 **`append_chat_history` 是唯一被实现了的方法**，其余五个都 `raise NotImplementedError` —— **典型抽象基类（ABC）模式**。
> 注意历史里 bot 消息的 role 是 **`"bot"`**（不是 `"assistant"`）—— **Nexus 内部约定与 OpenAI 的 role 名不同**。

**Listing 7.10 `oai_agent.py`（`get_response`，原样保留）**：

```python
async def get_response(self, user_input, thread_id=None):
    self.messages += [{"role": "user",
                     "content": user_input}]      #1
    response = self.client.chat.completions.create(     #2
        model=self.model,
        messages=self.messages,
        temperature=0.7,      #3
    )
    self.last_message = str(response.choices[0].message.content)
    return self.last_message     #4
```

| # | 含义 |
|---|---|
| #1 | 把 `user_input` 加到消息栈 |
| #2 | **client 在类初始化时更早创建**，现在用它创建 chat completions |
| #3 | **temperature 被硬编码（hardcoded），但也可以做成可配置的** |
| #4 | 返回 chat completions 调用的响应 |

> [!note] 插件机制（再次出现，p312）
> **与 agent profile 一样，Nexus 使用一个 plugin system，允许你把新的 agent engine 定义放进 `nexus_agents` 文件夹。**
> **如果你创建了自己的 agent，只需把它放进这个文件夹，Nexus 就能发现它。**

### 7.5 Giving an agent actions and tools（p312）

**与 SK 的对比（p312）**：

| | Semantic Kernel | Nexus |
|---|---|---|
| 支持的函数类型 | 都支持 **native（code）** 与 **semantic（prompt）** function | 同样支持两类 |
| 定义与消费的难度 | 需要 plugin 目录、`config.json`、`skprompt.txt` 等 | **更容易：你只需把函数写进一个 Python 文件，然后放进 `nexus_actions` 文件夹** |

**两种函数示例（Listing 7.11 `test_actions.py`，原样保留）**：

```python
from nexus.nexus_base.action_manager import agent_action
@agent_action                                              #1
def get_current_weather(location, unit="fahrenheit"):     #1
    """Get the current weather in a given location"""      #2
    return f"""
The current weather in {location} is 0 {unit}.
"""      #3
@agent_action      #4
def recommend(topic):
    """
    System:                                                   #5
        Provide a recommendation for a given {{topic}}.
        Use your best judgment to provide a recommendation.
    User:
        please use your best judgment
        to provide a recommendation for {{topic}}.           #5
    """
    pass      #6
```

| # | 含义 |
|---|---|
| #1 / #4 | **应用 `agent_action` 装饰器，使一个函数成为一个 action** |
| #2 | **为该函数设置一条描述性注释** |
| #3 | **代码可以简单也可以复杂，随需而定** |
| #5 | **函数注释会变成 prompt，并且可以包含占位符** |
| #6 | **Semantic function 不实现任何代码（`pass`）** |

> [!note] Nexus 的极简约定（本章最值得记的设计）
> - **native function**：正常写函数体，**docstring 就是给 LLM 看的描述**；
> - **semantic function**：**函数体只写 `pass`，把整段 prompt 写进 docstring**（可用 `System:` / `User:` 分段，占位符语法是 **`{{topic}}`**）。
> - 两种函数**用同一个 `@agent_action` 装饰器**，靠"有没有函数体"来区分是 prompt 还是代码。

**自动生成 OpenAI tool spec（p313-314）**：

- **把两个函数都放进 `nexus_actions` 文件夹，它们就会被自动发现**；
- **加上 `agent_action` 装饰器，使函数可被内省（inspected），并自动生成 OpenAI 标准的 tool specification**；
- **LLM 随后可以用这个 tool specification 做 tool use 与 function calling**。

**Listing 7.12 生成的 OpenAI tool specification（原样保留）**：

```json
{
    "type": "function",
    "function": {
        "name": "get_current_weather",
        "description": 
        "Get the current weather in a given location",    #1
        "parameters": {
            "type": "object",
            "properties": {      #2
                "location": {
                    "type": "string",
                    "description": "location"
                },
                "unit": {
                    "type": "string",
                    "enum": [
                        "celsius",
                        "fahrenheit"
                    ]
                }
            },
            "required": [
                "location"
            ]
        }
    }
}
```

```json
{
    "type": "function",
    "function": {
        "name": "recommend",
        "description": """
    System:
    Provide a recommendation for a given {{topic}}.
Use your best judgment to provide a recommendation.
User:
please use your best judgment
to provide a recommendation for {{topic}}.""",      #3
        "parameters": {
            "type": "object",
            "properties": {       #4
                "topic": {
                    "type": "string",
                    "description": "topic"
                }
            },
            "required": [
                "topic"
            ]
        }
    }
}
```

| # | 含义 |
|---|---|
| #1 / #3 | **函数注释变成函数 tool 的 description** |
| #2 / #4 | **函数的输入参数被抽取并加入 specification** |

> [!note] 关键洞察（p314）
> **`description` 字段对 semantic function 同样适用 —— 也就是说，semantic function 的整段 prompt 会被塞进 tool description 发给 LLM，用来决定调用哪个函数。**
> 这有点反直觉：**semantic function 的 prompt 不是"被调用后执行的内容"，而是"给 LLM 看的说明书"**。

> [!note] OpenAI tool 定义正在成为标准（p316）
> **Agent engine 也需要实现"实现 function 及其他组件"的能力。OpenAI agent 已被实现为支持 parallel function calling。其他 agent engine 实现将需要支持其各自版本的 action use。**
> 幸运的是：**OpenAI tool 的定义正在成为标准，许多平台都遵循这一标准。**

**Listing 7.13 `oai_agent.py`（`get_response_stream` 中调用 API，原样保留）**：

```python
def get_response_stream(self, user_input, thread_id=None):
    self.last_message = ""
    self.messages += [{"role": "user", "content": user_input}]
    if self.tools and len(self.tools) > 0:    #1
        response = self.client.chat.completions.create(
            model=self.model,
            messages=self.messages,
            tools=self.tools,      #2
            tool_choice="auto",      #3
        )
    else:     #4
        response = self.client.chat.completions.create(
            model=self.model,
            messages=self.messages,
        )
    response_message = response.choices[0].message
    tool_calls = response_message.tool_calls     #5
```

| # | 含义 |
|---|---|
| #1 | **检测 agent 是否开启了任何可用 tools** |
| #2 | 在 chat completions 调用中设置 tools |
| #3 | **确保 LLM 知道它可以任选一个 tool** |
| #4 | **若没有 tools，就以标准方式调用 LLM** |
| #5 | **检测 LLM 是否使用了任何 tools** |

**Listing 7.14 `oai_agent.py`（执行 tool calls，原样保留）**：

```python
if tool_calls:     #1
    available_functions = {
        action["name"]: action["pointer"] for action in self.actions
    }     #2
    self.messages.append(
        response_message
    )
    for tool_call in tool_calls:     #3
        function_name = tool_call.function.name
        function_to_call = available_functions[function_name]
        function_args = json.loads(tool_call.function.arguments)
        function_response = function_to_call(
            **function_args, _caller_agent=self
        )
        self.messages.append(
            {
                "tool_call_id": tool_call.id,
                "role": "tool",
                "name": function_name,
                "content": str(function_response),
            }
        )
    second_response = self.client.chat.completions.create(
        model=self.model,
        messages=self.messages,
    )      #4
    response_message = second_response.choices[0].message
```

| # | 含义 |
|---|---|
| #1 | 若在 LLM 响应中检测到 tool calls 则继续 |
| #2 | **加载指向实际函数实现的指针，以便执行代码** |
| #3 | **遍历 LLM 想调用的所有调用；可以有多个** |
| #4 | **带着 tool call 的结果执行第二次 LLM 调用** |

> [!warning] 为什么叫"并行"调用（p316-317）
> **这些调用是并行的，因为 agent 把它们一起执行，且不分顺序。**
> **在第 11 章，我们会看允许 action 以有序序列被调用的 planners。**
> —— 这是 **parallel tool calling** 与 **sequential planning** 的分界线，记住这个对比。

**演示（图 7.9，p318）**：

1. 按 F5 在调试器里启动 Nexus；
2. **选择两个 test action —— `recommend` 与 `get_current_weather` —— 以及简洁（terse）的 persona/profile `Olly`**；
3. 输入一个查询 → 结果见图 7.9。

> [!info] 建议复习原书图表：第 318 页 - 图 7.9
> 一句话概括：该图展示 agent 如何在**一次响应中并行使用两个 tool** 并给出单一回复。
> 核心结论是**并行 tool calling 让 agent 能用"一轮 + 一次二次请求"同时满足复合查询**，而不必为每个子问题各跑一轮对话。

> [!note] 深入建议（p318）
> 若需更详细地了解这些 agent action 如何工作，**参考第 5 章**。
> **底层代码更复杂，超出了此处的 review 范围**；但**你可以 review Nexus 代码以更好地理解一切是如何连接的**。

### 7.6 Exercises（p319）

| 练习 | 难度 | 目标 | 任务要点 |
|---|---|---|---|
| **1. Explore Streamlit Basics** | **Easy** | 通过创建一个显示用户输入文本的简单 web 应用来熟悉 Streamlit | 按 Streamlit 文档搭建基础应用 → 加一个 **text input 与 button** → 点击按钮时在屏幕上显示用户输入的文本 |
| **2. Create a Basic Agent Profile** | — | 理解在 Nexus 中创建与应用 agent profile 的流程 | 创建一个带**独特 persona** 的新 agent profile（该 persona 应有**特定主题或特征**，如历史学家）→ 定义一组符合该 persona 的基础回应 → **通过 Nexus 界面与之交互来测试** |
| **3. Develop a Custom Action** | — | 学习通过开发自定义 action 来扩展 Nexus 功能 | 开发一个新 action（如 `fetch_current_news`），**与一个 mock API 集成**以检索最新新闻标题 → **把它同时实现为 native（code）function 与 semantic（prompt-based）function** → 在 Nexus 环境中测试 |
| **4. Integrate a Third-Party API** | — | 通过集成真实第三方 API 增强 Nexus agent 能力 | 选一个**公开 API**（天气或新闻 API）→ 创建一个从该 API 取数据的新 action → **加入错误处理，确保 agent 能优雅地处理 API 失败或意外响应** → 在 Nexus 中充分测试 |

### 7.7 Summary（p320）

> [!note] 章末总结（原文逐条）
> - **Nexus 是一个开源 agent 开发平台，配合本书使用**，被设计用于**开发、测试与托管 AI agent**，**构建在 Streamlit 之上**以创建交互式 dashboard 与聊天界面。
> - **Streamlit 是一个 Python web 应用框架**，支持**快速开发用户友好的 dashboard 与聊天应用**；该框架**以一种流线化的方式促进对各种 agent 特性的探索与交互**。
> - **Nexus 支持创建与定制 agent profile 与 persona**，允许用户**定义其 agent 的人格与行为**；**这些 profile 决定 agent 如何与用户输入交互与回应**。
> - **Nexus 平台允许在 agent 内开发与集成 semantic（基于 prompt）与 native（基于代码）action 与 tool**，从而支持创建**功能高度丰富、响应迅速**的 agent。
> - **作为一个开源平台，Nexus 被设计为可扩展的**，鼓励社区贡献并添加新特性、工具与 agent 能力。
> - **Nexus 是灵活的，支持各种部署选项**，包括**web 界面、API，以及未来迭代中的 Discord bot**，以适应广泛的开发与测试需求。

> [!question] 自测
> 1. Nexus 支持哪四类 agent 选项？写作时实际只支持哪两个？
> 2. Nexus 的两种安装方式分别是什么命令？Python 版本要求？
> 3. Nexus 的四层架构（图 7.4）是什么？chat system 管理哪四个 manager？
> 4. Streamlit 应用为什么是无状态的？`st.session_state` 的生命周期如何？
> 5. 调试 Streamlit 应用的 `launch.json` 里 `module` 与 `args` 分别是什么？
> 6. 流式输出需要哪两处改动（`stream=True` + `st.write_stream`）？`st.write_stream` 会阻塞吗？
> 7. Nexus profile YAML 有哪些键？哪些当前不支持？persona 对应什么？
> 8. `BaseAgent` 的六个方法分别是什么？哪一个是唯一被实现的？bot 消息的 role 是什么？
> 9. Nexus 里 native function 与 semantic function 怎么区分？占位符语法是什么？
> 10. 为什么 Nexus 的 tool 调用叫"并行"？第 11 章会引入什么来解决顺序问题？

---

## 第 8 章 Understanding agent memory and knowledge（p322）

> [!tip] 本章定位
> 对应第 1 章五大组件里的 **Knowledge / Memory**，也是全书**技术含量最高**的一章。
> 主线：**检索（retrieval）→ [[RAG]] → 语义搜索与文档索引 → LangChain → 把 RAG 用于 agent 知识 → agent 记忆 → 记忆与知识压缩。**
> 复习目标：能手算 **TF-IDF**、能手算余弦相似度、能用 Chroma 做向量检索、能用 LangChain 做文档切分（字符切分 + token 切分）、能区分 semantic / episodic / procedural 三类记忆。

**本章覆盖（p322）**：AI 功能中知识/记忆的检索 → 用 **[[LangChain]]** 构建 RAG 工作流 → **Nexus 中 agentic 知识系统的 RAG** → agent 中记忆的检索模式 → 用**记忆与知识压缩**改进增强检索系统。

**承上启下（p322）**：在探索了使用外部工具（以 native 或 semantic function 形式存在的 plugin）的 agent action 之后，我们来看**记忆与知识在 agent 与聊天接口中通过检索所扮演的角色**。我们将描述记忆与知识、它们与提示工程策略的关系；然后为理解它们，我们会研究**文档索引**、**用 LangChain 构建检索系统**、**用 LangChain 使用记忆**，以及**用 Nexus 构建语义记忆**。

### 8.1 Understanding retrieval in AI applications（p322）

- **在 agent 与聊天应用中，检索（retrieval）是一种获取"保存在存储中的知识"的机制**，这种存储**通常是外部的、长生命周期的**。

| 知识类型 | 说明 | 访问方式 |
|---|---|---|
| **Unstructured knowledge（非结构化知识）** | 包括**对话或任务历史、事实、偏好**，或其他**为 prompt 提供上下文所必需的条目** | 通过检索 |
| **Structured knowledge（结构化知识）** | **通常存储在数据库或文件中** | **通过 native function 或 plugin 访问** |

> [!info] 建议复习原书图表：第 324 页 - 图 8.1
> 一句话概括：该图展示 **memory（记忆）、retrieval（检索）与 prompt 的增强（augmentation）**，并标注了对应的提示工程策略：**Use External Tools** 与 **Provide Reference Text**。
> 核心结论是**"检索"是把外部信息塞进 prompt 的通用机制，而 RAG 只是它在文档问答上的一个特例**——记忆走的是同一条管道。

> [!note] Knowledge vs. Memory（原文明确区分，p324-325）
> **Knowledge（知识）不被视为 memory，而是"来自已有文档的 prompt 增强（augmentation）"。**
> **但 knowledge 与 memory 二者都以检索作为"非结构化信息如何被查询"的基础。**
> 记忆锚点：**知识 = 别人写的文档；记忆 = agent 自己的经历。二者用同一套检索管道。**

**RAG 的地位（p325）**：**这种被称为 RAG（retrieval augmented generation，检索增强生成）的检索机制，已成为"为 prompt 提供相关上下文"的标准。**
**驱动 RAG 的确切机制也驱动着 memory/knowledge —— 理解它的工作原理至关重要。**

### 8.2 The basics of retrieval augmented generation (RAG)（p325）

**RAG 的典型用法（p325）**：已成为支撑 **document chat（文档聊天）或 question-and-answer chat（问答聊天）** 的流行机制。系统通常是**用户提供一个相关文档（如 PDF），然后用 RAG + LLM 来查询该文档**。

**两阶段（图 8.2，p326，必背）**：

| 阶段 | 步骤 |
|---|---|
| **阶段一：索引（Indexing）** | 文档必须先被 **loaded（加载）→ 转换成 context chunks（上下文块）→ 嵌入成向量（embedded into vectors）→ 存进向量数据库（stored in a vector database）** |
| **阶段二：查询（Querying）** | 用户提交 query → **该 query 被嵌入成向量表示** → **在向量数据库中搜索相似的 chunks** → **与 query 相似的内容被用作 context，并作为 augmentation 填充进 prompt** → **prompt 被推给 LLM，LLM 可用该上下文信息来帮助回答 query** |

> [!info] 建议复习原书图表：第 326 页 - 图 8.2
> 一句话概括：该图展示 **RAG 的两个阶段**——先加载/转换/嵌入/存储，然后才能用增强生成来查询。
> 核心结论是**RAG 的代价是一次性的（索引阶段），收益是持续的（每次查询只做一次嵌入 + 一次向量搜索）**——这也是它比"把整本书塞进 prompt"便宜的根本原因。

**记忆走同一条管道（图 8.3，p328）**：

- **非结构化的 memory/knowledge 概念都依赖某种形式的文本相似度搜索**，遵循图 8.2 的检索模式；
- **图 8.3 展示 memory 如何使用相同的 embedding 与向量数据库组件**；
- **区别：不是预加载文档，而是把"对话或对话的一部分"嵌入并保存到向量数据库。**

> [!info] 建议复习原书图表：第 328 页 - 图 8.3
> 一句话概括：该图展示**用于增强生成的记忆检索**，用的是**与文档索引完全相同的 embedding 模式**。
> 核心结论是**"记忆"在系统实现上就是"把对话切片当文档索引"**——没有专门的记忆子系统，只有不同的数据源。

> [!note] 承上启下（p328-329）
> **检索模式与文档索引是微妙（nuanced）的，需要仔细考量才能被成功运用。** 这需要理解**数据是如何被存储与检索的** —— 下一节开始展开。

### 8.3 Delving into semantic search and document indexing（p328）

**两个概念**：

| 概念 | 定义 |
|---|---|
| **Document indexing（文档索引）** | **把文档的信息转换成更容易被找回（recovered）的形式**。**索引将如何被查询或搜索也是一个影响因素** —— 无论是搜索**一组特定的词**，还是希望**逐短语（phrase for phrase）匹配** |
| **Semantic search（语义搜索）** | **搜索"按词与按含义（by words and meaning）"都匹配所搜索短语的内容**。**按含义（语义地）搜索的能力非常强大**，值得详细研究 |

**准备**：在 VS Code 新工作区打开 `chapter_08` 文件夹 → 创建新环境 → `pip install requirements.txt`（参见附录 B）。

### 8.3.1 Applying vector similarity search（p329）

**目标**：看**一个文档如何被转换成语义向量（semantic vector）** —— 即**一种文本的表示，可用于做距离或相似度匹配**。
**把文本转成语义向量的方法有很多**，本节看一个简单的：**TF–IDF**。

> [!note] TF–IDF 定义（p329-330）
> **TF–IDF（Term Frequency–Inverse Document Frequency）** 是一种**数值统计量**，反映**一个词对集合（collection）中某个文档有多重要**：
> **它与"该词在文档中出现的次数"成比例地增加，又被"该词在文档集合中的频率"所抵消（offset）**。
> **TF–IDF 是衡量"一个文档在一组文档中的重要性"的经典度量。**

**Listing 8.1 `document_vector_similarity.py`（转成向量，原样保留）**：

```python
import plotly.graph_objects as go
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
documents = [      #1
    "The sky is blue and beautiful.",
    "Love this blue and beautiful sky!",
    "The quick brown fox jumps over the lazy dog.",
    "A king's breakfast has sausages, ham, bacon, eggs, toast, and beans",
    "I love green eggs, ham, sausages and bacon!",
    "The brown fox is quick and the blue dog is lazy!",
    "The sky is very blue and the sky is very beautiful today",
    "The dog is lazy but the brown fox is quick!"
]
vectorizer = TfidfVectorizer()     #2
X = vectorizer.fit_transform(documents)      #3
```

| # | 含义 |
|---|---|
| #1 | 文档样本（**共 8 条**） |
| #2 | **使用 TF–IDF 做向量化** |
| #3 | 向量化这些文档 |

**手算 TF–IDF（原书逐步示例，必会）**：

样例句子：**"The sky is blue and beautiful."**，聚焦单词 **"blue"**。

**Step 1 — TERM FREQUENCY (TF)**：

> **TF 衡量一个 term 在文档中出现的频率。**
> 因为只考虑单个文档（我们的样例句子），**blue 的 TF 的最简单形式 = blue 在该文档中出现的次数 ÷ 该文档的总词数**。

```
Number of times blue appears in the document: 1
Total number of words in the document: 6
TF = 1 ÷ 6
TF = .16
```

**Step 2 — INVERSE DOCUMENT FREQUENCY (IDF)**：

> **IDF 衡量一个 term 在整个语料（corpus）中有多重要。**
> **它的计算方式：文档总数 ÷ 包含该 term 的文档数，然后取该商的对数。**

$$\text{IDF} = \log\left(\frac{\text{Total number of documents}}{\text{Number of documents containing the word}}\right)$$

```
本例中，语料是 8 个文档的小集合，blue 出现在其中 4 个文档里。
IDF = log(8 ÷ 4)
```

**Step 3 — TF–IDF 计算**：

$$\text{TF-IDF} = \text{TF} \times \text{IDF}$$

原书给出的**实际数值（p331-332）**：

| 量 | 值 |
|---|---|
| **TF** | `1 ÷ 6` ≈ **0.1670** |
| **IDF**（假设对数底为 **10**，常用） | `log₁₀(8 ÷ 4)` ≈ **0.301** |
| **TF–IDF**（TF × IDF） | ≈ **0.050** |

> [!note] 如何解读（原文）
> **这个 TF–IDF 分数表示：在指定语料（8 个文档，blue 出现在其中 4 个）的上下文中，blue 这个词在给定文档（样例句子）中的相对重要性。**
> **TF–IDF 分数越高，意味着越重要。**

> [!warning] 易错点：为什么 IDF 要"抵消"
> 直觉陷阱：一个词在文档里出现次数越多，不是越重要吗？
> 是的，**但前提是这个词在整个语料里是稀有的**。
> `the`、`is` 这类词在每个文档里都高频出现 → **IDF 很低** → **TF–IDF 被拉低**。
> 反之 `blue` 只出现在 8 篇中的 4 篇 → **IDF 较高** → **TF–IDF 较高**。
> 这就是 IDF 的"抵消（offset）"作用：**惩罚那些到处都是的词。**

**余弦相似度（p332）**：

> [!note] 定义
> **余弦相似度是一种度量，用于计算多维空间中两个非零向量之间夹角的余弦，指示它们有多相似，而与它们的大小（size）无关。**
> **我们使用 TF–IDF 是因为它简单易用、易于理解。** 现在元素已被表示为向量，**我们可以用余弦相似度来衡量文档相似度**。

| 度量 | 取值范围 | 含义 |
|---|---|---|
| **Cosine similarity（余弦相似度）** | **–1（不相似）到 1（完全相同）** | 越接近 1 越相似 |
| **Cosine distance（余弦距离）** | **0 到 2**，由 `1 − cosine similarity` 得出 | **0 = 完全相同**；**2 = 完全相反** |

> [!info] 建议复习原书图表：第 333 页 - 图 8.4
> 一句话概括：该图展示**余弦距离如何比较两段文本/两个文档的向量表示**。
> 核心结论是**相似度只看"方向"不看"长度"**——这解决了长短文档不可比的问题（一篇长文档与一篇短文档只要主题一致，夹角仍然很小）。

**Listing 8.2 `document_vector_similarity.py`（余弦相似度，原样保留）**：

```python
cosine_similarities = cosine_similarity(X)      #1
while True:      #2
    selected_document_index = input(f"Enter a document number
↪ (0-{len(documents)-1}) or 'exit' to quit: ").strip()
    if selected_document_index.lower() == 'exit':
        break
    if not selected_document_index.isdigit() or 
↪ not 0 <= int(selected_document_index) < len(documents):
        print("Invalid input. Please enter a valid document number.")
        continue
    selected_document_index = int(selected_document_index)    #3
    selected_document_similarities = cosine_similarities[selected_document_index]     
#4
# code to plot document similarities omitted
```

| # | 含义 |
|---|---|
| #1 | **计算所有向量对的文档相似度** |
| #2 | 主输入循环 |
| #3 | 取得被选中、用于比较的文档索引 |
| #4 | **提取该文档对所有文档的已计算相似度** |

**运行观察（图 8.5，p335）**：在 VS Code 里 F5 调试运行该样例 → 选择一个文档后，你会看到**该文档与集合中各文档的相似度**。

> [!note] 两个观察要点（原文）
> 1. **一个文档与它自身的余弦相似度为 1**；
> 2. **你不会看到负的相似度 —— 这是因为 TF–IDF 向量化的缘故**（TF–IDF 产生的是非负稀疏向量，夹角不会超过 90°）。
> **后面我们会看其他更复杂的语义相似度度量方法。**

> [!info] 建议复习原书图表：第 335 页 - 图 8.5
> 一句话概括：该图展示被选中文档与文档集合中各文档的余弦相似度。
> 核心结论是**向量化方法决定了语义相似度的度量方式** —— TF–IDF 只能捕捉"词面重合"，捕捉不到"同义"（如 `sky` 与 `heaven`）；这正是后面要换成 embedding 模型的原因。

> [!note] 承上启下（p335）
> **向量化的方法将决定文档之间语义相似度的度量。** 在转向更好的文档向量化方法之前，**我们先考察"把向量存储起来以执行向量相似度搜索"**。

### 8.3.2 Vector databases and similarity search（p335）

- **文档被向量化之后，可以把它们存进一个[[向量数据库]]（vector database）以便日后做相似度搜索。**
- 为演示其原理，**我们可以用 Python 代码高效地复刻（replicate）一个简单的向量数据库**。
- 打开 `document_vector_database.py`：该代码演示**创建一个内存中的向量数据库，然后允许用户输入文本来搜索该数据库并返回结果**。**返回的结果显示文档文本与相似度分数。**

**Listing 8.3 `document_vector_database.py`（原样保留）**：

```python
# code above omitted
vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(documents)
vector_database = X.toarray()     #1
def cosine_similarity_search(query,
                             database, 
                             vectorizer, 
                             top_n=5):     #2
    query_vec = vectorizer.transform([query]).toarray()
    similarities = cosine_similarity(query_vec, database)[0]
    top_indices = np.argsort(-similarities)[:top_n]  # Top n indices
    return [(idx, similarities[idx]) for idx in top_indices]
while True:      #3
    query = input("Enter a search query (or 'exit' to stop): ")
    if query.lower() == 'exit':
        break
    top_n = int(input("How many top matches do you want to see? "))
    search_results = cosine_similarity_search(query,
                                              vector_database, 
                                              vectorizer, 
                                              top_n)
    print("Top Matched Documents:")
    for idx, score in search_results:
        print(f"- {documents[idx]} (Score: {score:.4f})")   #4
    print("\n")
###Output
Enter a search query (or 'exit' to stop): blue
How many top matches do you want to see? 3
Top Matched Documents:
- The sky is blue and beautiful. (Score: 0.4080)
- Love this blue and beautiful sky! (Score: 0.3439)
- The brown fox is quick and the blue dog is lazy! (Score: 0.2560)
```

| # | 含义 |
|---|---|
| #1 | **把文档向量存进一个 array** |
| #2 | **对 query 执行相似度匹配、返回匹配项与相似度分数的函数** |
| #3 | 主输入循环 |
| #4 | 遍历结果，输出文本与相似度分数 |

> [!note] 三个技术细节
> 1. **query 必须过同一个 vectorizer**：`vectorizer.transform([query])`（**注意是 `transform`，不是 `fit_transform`** —— 否则会重建词表，导致向量空间不一致）。
> 2. **Top-N 排序技巧**：`np.argsort(-similarities)[:top_n]` —— **取负数再 argsort = 降序排列**。
> 3. **默认 `top_n=5`**。

**运行与局限（p336-337）**：在 VS Code 里 F5 运行该练习，输入任意文本看返回的文档。

> [!warning] TF–IDF 检索的根本局限（原文明确）
> **这种搜索形式（this search form）在"把词和短语与相似的词和短语匹配"上工作良好。**
> **但这种搜索形式会漏掉文档中的词上下文与含义（misses the word context and meaning from the document）。**
> → 下一节看一种**能更好保留语义含义**的文档向量化方式。

### 8.3.3 Demystifying document embeddings（p337）

> [!note] 为什么 TF–IDF 不够（原文）
> **TF–IDF 是一种试图捕捉文档中语义含义的简单形式，但它不可靠 —— 因为它只统计词频，不理解词与词之间的关系。**
> **更好、更现代的方法是使用 document embedding（文档嵌入）** —— 一种**能更好保留文档语义含义**的文档向量化形式。

**Embedding 网络是怎么来的（p337）**：

- **嵌入网络（Embedding networks）通过在大型数据集上训练神经网络来构建**，把**词、句子或文档映射到高维向量**；
- 它们**基于数据中的上下文与关系，捕捉语义与句法关系**；
- 实践中：**通常使用在海量数据集上预训练好的模型来嵌入文档并执行嵌入**。
- **模型来源很多，包括 Hugging Face，当然还有 OpenAI。**

**Listing 8.4 `document_visualizing_embeddings.py`（相关片段，原样保留）**：

```python
load_dotenv()      #1
api_key = os.getenv('OPENAI_API_KEY')
if not api_key:
    raise ValueError("No API key found. Please check your .env file.")
client = OpenAI(api_key=api_key)     #1            
def get_embedding(text, model="text-embedding-ada-002"):     #2
    text = text.replace("\n", " ")
    return client.embeddings.create(input=[text],
              model=model).data[0].embedding                #2
# Sample documents (omitted)
embeddings = [get_embedding(doc) for doc in documents]    #3
print(embeddings_array.shape)
embeddings_array = np.array(embeddings)    #4
pca = PCA(n_components=3)   #5
reduced_embeddings = pca.fit_transform(embeddings_array)
```

| # | 含义 |
|---|---|
| #1 | 加载 `.env` 并创建 OpenAI client（原注释写作 "Join all the items on the string ', '."，**与代码不符，属原文注释错位**） |
| #2 | **用 OpenAI client 创建嵌入** |
| #3 | **为每个文档生成大小为 1536 维的嵌入** |
| #4 | 把嵌入转成 NumPy array 以供 PCA 使用 |
| #5 | **应用 PCA 将维度降到 3 以便绘图** |

> [!note] 关键数值（必记）
> **用 OpenAI 模型嵌入一个文档时，它会把文本转换成一个 1536 维的向量。**
> **我们无法可视化这个维度数，所以使用降维技术 —— 主成分分析（PCA，principal component analysis）—— 把 1536 维的向量转成 3 维。**
> 模型名：**`text-embedding-ada-002`**。
> 预处理细节：**`text.replace("\n", " ")`** —— **先把换行符替换成空格**再嵌入。

> [!warning] 原文代码 Bug（如实标注）
> Listing 8.4 中 `print(embeddings_array.shape)` 出现在 `embeddings_array = np.array(embeddings)` **之前** —— **该行会抛 `NameError`**。原文顺序有误。

> [!info] 建议复习原书图表：第 339 页 - 图 8.6
> 一句话概括：该图是把嵌入降到 **3D** 后的绘图，展示**语义相似的文档如何被聚到一起**。
> 核心结论是**embedding 把"语义相似"变成了"空间邻近"** —— 这正是向量检索可行的几何前提，也是 8.7 节能用 k-means 做聚类的原因。

> [!note] 选型建议（p339）
> **用哪个嵌入模型或服务由你决定。OpenAI 的嵌入模型被认为在通用语义相似度上是最好的。**
> 这也使这些模型成为**大多数记忆与检索应用的标准**。

### 8.3.4 Querying document embeddings from Chroma（p340）

**选型（p340）**：**可选的[[向量数据库]]有很多，但 Chroma DB 是一个非常适合开发或小规模项目的本地向量存储。**（当然也有许多更健壮的选项可供日后考虑。）

**距离 vs 相似度（p340，必背公式）**：

$$\text{Cosine Distance}(A,B) = 1 - \text{Cosine Similarity}(A,B)$$

> [!warning] 易错点：Chroma 返回的是 distance，不是 similarity
> 原文明确：**结果是按 distance（距离）而不是 similarity（相似度）打分的。**
> **余弦距离的取值范围：0（最相似）到 2（语义上相反）。**
> **所以：分数越小越相关** —— 看 Listing 8.5 的输出时不要搞反。

**Listing 8.5 `document_query_chromadb.py`（相关片段，原样保留）**：

```python
embeddings = [get_embedding(doc) for doc in documents]     #1
ids = [f"id{i}" for i in range(len(documents))]           #1
chroma_client = chromadb.Client()               #2
collection = chroma_client.create_collection(
                       name="documents")       #2
collection.add(     #3
    embeddings=embeddings,
    documents=documents,
    ids=ids
)
def query_chromadb(query, top_n=2):      #4
    query_embedding = get_embedding(query)
    results = collection.query(
        query_embeddings=[query_embedding],
        n_results=top_n
    )
    return [(id, score, text) for id, score, text in
            zip(results['ids'][0],
                results['distances'][0], 
                results['documents'][0])]
while True:     #5
    query = input("Enter a search query (or 'exit' to stop): ")
    if query.lower() == 'exit':
        break
    top_n = int(input("How many top matches do you want to see? "))
    search_results = query_chromadb(query, top_n)
    print("Top Matched Documents:")
    for id, score, text in search_results:
        print(f"""
ID:{id} TEXT: {text} SCORE: {round(score, 2)}
""")    #5
    print("\n")
###Output
Enter a search query (or 'exit' to stop): dogs are lazy
How many top matches do you want to see? 3
Top Matched Documents:
ID:id7 TEXT: The dog is lazy but the brown fox is quick! SCORE: 0.24
ID:id5 TEXT: The brown fox is quick and the blue dog is lazy! SCORE: 0.28
ID:id2 TEXT: The quick brown fox jumps over the lazy dog. SCORE: 0.29
```

| # | 含义 |
|---|---|
| #1 | **为每个文档生成嵌入并分配一个 ID** |
| #2 | **创建一个 Chroma DB client 与一个 collection** |
| #3 | **把文档嵌入加入 collection** |
| #4 | **查询该 datastore 并返回前 n 个相关文档** |
| #5 | 用户输入与相关文档/分数输出的循环 |

> [!note] 效果验证（考点）
> 查询是 **"dogs are lazy"** —— **原文里并没有任何一个文档包含 "dogs" 或 "lazy" 紧邻出现**，但三条最相关结果里都同时含 dog 与 lazy。
> 而且注意：**query 用的是复数 "dogs"，文档里是单数 "dog"** —— 传统关键词搜索匹配不到，**embedding 却匹配到了**。这就是语义检索的实证。
> 分数排序：0.24 < 0.28 < 0.29（**距离越小越相关**）。

> [!note] 承上启下（p341-342）
> **如前一个场景所示，你现在可以用语义含义而不是仅仅关键词或短语来查询文档。**
> 这些场景为你提供了**在底层看清检索模式如何工作**的背景。下一节看**如何用 LangChain 来运用检索模式**。

### 8.4 Constructing RAG with LangChain（p342）

> [!note] LangChain 的定位（p342）
> **LangChain 起初是一个开源项目，专门用于在多个数据源与向量存储之间抽象检索模式。**
> **此后它演变成了更多的东西（morphed into much more），但从根基上说，它仍然为实现检索提供了出色的选项。**

> [!info] 建议复习原书图表：第 343 页 - 图 8.7
> 一句话概括：该图是 LangChain 的官方示意图，标出**为日后检索而存储文档**的过程：**Load → Transform → Embed → Store**。
> 核心结论是**文档检索与记忆检索的"关键区别只在于 source（来源）与内容如何被转换"** —— 流程本身完全相同。

### 8.4.1 Splitting and loading documents with LangChain（p343）

**为什么要切分（splitting）**：

- **检索机制用"与请求相关的特定信息"来增强给定 prompt 的上下文。**
- **对于早期的语言模型，由于 token 限制，把整个文档作为 prompt 的一部分提交不是一个选项。**
- **今天，对于许多商业 LLM（如 GPT-4 Turbo），我们确实可以把整份文档作为 prompt 请求的一部分提交。**
  **但结果未必更好，而且由于 token 数量增加，成本很可能更高。**
- **因此更好的选择是：切分文档，并用相关部分来请求上下文 —— 这正是 RAG 与 memory 所做的。**

> [!info] 建议复习原书图表：第 345 页 - 图 8.8
> 一句话概括：该图展示**一个包含 Mother Goose 童谣的 HTML 文档应如何被理想地切分成 chunks**，以获得更好的语义与上下文含义。
> 核心结论是**理想切分应按"相关性 + 语义含义"来断，而不是按固定长度硬断**——但这需要 LLM/agent 帮助，8.4.1 先用 LangChain 的工程化切分器。

**Listing 8.6 `langchain_load_splitting.py`（片段与输出，原样保留）**：

```python
From langchain_community.document_loaders 
                     ↪ import UnstructuredHTMLLoader    #1
from langchain.text_splitter import RecursiveCharacterTextSplitter
#previous code
loader = UnstructuredHTMLLoader(
                   "sample_documents/mother_goose.xhtml")   #2
data = loader.load    #3
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=100,
    chunk_overlap=25,     #4
    length_function=len,
    add_start_index=True,
)
documents = text_splitter.split_documents(data)
documents = [doc.page_content 
                ↪ for doc in documents] [100:350]   #5
embeddings = [get_embedding(doc) for doc in documents]     #6
ids = [f"id{i}" for i in range(len(documents))]
###Output
Enter a search query (or 'exit' to stop): who kissed the girls and made 
them cry?
How many top matches do you want to see? 3
Top Matched Documents:
ID:id233 TEXT: And chid her daughter,
        And kissed my sister instead of me. SCORE: 0.4…
```

| # | 含义 |
|---|---|
| #1 | **新的 LangChain import** |
| #2 | **把文档作为 HTML 加载** |
| #3 | 加载该文档 |
| #4 | **把文档切分成 100 字符长的文本块，带 25 字符的重叠** |
| #5 | **只嵌入 250 个 chunk，这更便宜也更快** |
| #6 | 返回每个文档的嵌入 |

> [!note] 关键参数（必记）
> | 参数 | 值 | 作用 |
> |---|---|---|
> | `chunk_size` | **100** | 每个文本块 100 个字符 |
> | `chunk_overlap` | **25** | **块间重叠 25 字符** |
> | `length_function` | `len` | 用 Python 的 `len` 计量长度 |
> | `add_start_index` | `True` | **在元数据里记录该块在原文档中的起始位置** |
>
> **为什么要有 overlap**：原文 —— "**The overlap allows the document's parts not to cut off specific thoughts.**"（重叠使得文档的各个部分**不会把某个特定的念头切断**。）

> [!warning] 原文代码 Bug（如实标注）
> Listing 8.6 中 `data = loader.load` —— **缺少调用括号**，应为 `loader.load()`。原文照抄会导致后续 `split_documents(data)` 失败。

**运行（p346-347）**：在 VS Code 里 F5 运行 → 输入查询看结果。**Listing 8.6 的输出显示：给定一个具体的例子，结果是不错的。**
**记住：我们只嵌入了 250 个文档 chunk，以降低成本并保持练习简短。** 当然**你也可以嵌入整份文档，或用一个更小的输入文档样例**。

> [!note] 本章最重要的实践结论（p347，原文强调）
> **"Perhaps the most critical element to building proper retrieval is the process of document splitting."**
> **要构建合适的检索，最关键的元素或许就是文档切分的过程。**
> 切分方法很多，**包括同时使用多种并发方法**：**不止一种方法会传递并切分文档，从而为同一份文档产生多种嵌入视图（numerous embedding views of the same document）。**
> → 下一节看一种更通用的技术：**用 token 与 tokenization 来切分文档**。

### 8.4.2 Splitting documents by token with LangChain（p347）

> [!note] Tokenization 定义（p347）
> **Tokenization（分词）是把文本拆成 word token 的过程。**
> **一个 word token 代表文本中一个简洁的元素** —— 一个 token **可以是像 `hold` 这样的词，甚至可以是像左花括号 `{` 这样的符号**，取决于什么才是相关的。

**为什么按 token 切分更好（原文三点）**：

1. **为"文本将如何被语言模型解释"以及"语义相似度"提供了更好的基础**；
2. **Tokenization 还允许移除无关字符（如空白符 whitespace）**，使**文档的相似度匹配更相关**；
3. **总体上提供更好的结果。**

**Listing 8.7 `langchain_token_splitting.py`（新的相关代码，原样保留）**：

```python
loader = UnstructuredHTMLLoader("sample_documents/mother_goose.xhtml")
data = loader.load()
text_splitter = CharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=50, chunk_overlap=10      #1
)
documents = text_splitter.split_documents(data)
documents = [doc for doc in documents][8:94]      #2
db = Chroma.from_documents(documents, OpenAIEmbeddings())
def query_documents(query, top_n=2):
    docs = db.similarity_search(query, top_n)      #3
    return docs
###Output
Created a chunk of size 68, 
which is longer than the specified 50
Created a chunk of size 67, 
which is longer than the specified 50     #4
Enter a search query (or 'exit' to stop): 
                     who kissed the girls and made them cry?
How many top matches do you want to see? 3
Top Matched Documents:
Document 1: GEORGY PORGY
        Georgy Porgy, pudding and pie,
        Kissed the girls and made them cry.
```

| # | 含义 |
|---|---|
| #1 | **更新为 50 个 token，重叠 10 个 token** |
| #2 | **只选择那些包含童谣的文档**（切片 `[8:94]`） |
| #3 | **使用该数据库的 similarity search** |
| #4 | **因为空白符，切分成了不规则大小的 chunk** |

> [!note] 与 8.4.1 的对比（考点）
> | | 8.4.1 字符切分 | 8.4.2 token 切分 |
> |---|---|---|
> | Splitter | `RecursiveCharacterTextSplitter` | **`CharacterTextSplitter.from_tiktoken_encoder`** |
> | 单位 | **字符**（`chunk_size=100`，overlap 25） | **token**（`chunk_size=50`，overlap 10） |
> | 向量库 | 手工 `collection.add` | **`Chroma.from_documents(documents, OpenAIEmbeddings())`** |
> | 查询 | 自写 `query_chromadb` | **`db.similarity_search(query, top_n)`** |
> | 结果质量 | 一般 | **显著更好** |

> [!warning] 运行结果中的警告（原文如实保留）
> 输出里出现了 **`Created a chunk of size 68, which is longer than the specified 50`** 这样的提示。
> 原因：**原文档中有大片空白符（large sections of whitespace），导致切分出的 chunk 大小不规则。**
> **这不是错误，只是 token 切分器遇到大量空白时的正常行为。**

**更严格的语义测试（p348-349）**：

- 原文指出：前一次结果仍**可疑（suspect）**，因为**查询用的是几个相似词且顺序相同**（即字面重合度高）。
- **更好的测试：试一个语义相似但用词不同的短语**，看结果如何。
- 在代码仍在运行时，输入新查询：**"Why are the girls crying?"**
- **如果你自己跑这个例子并往下滚输出，你会看到 Georgy Porgy 出现在返回的第二个或第三个文档中。**

**Listing 8.8 查询：Who made the girls cry?（原样保留）**：

```
Enter a search query (or 'exit' to stop): Who made the girls cry?
How many top matches do you want to see? 3
Top Matched Documents:
Document 1: WILLY, WILLY
        Willy, Willy Wilkin…
```

> [!note] 结果解读（诚实记录）
> 换用不同措辞（"Who made the girls cry?"）后，**第一名返回的是 `WILLY, WILLY`，而不是 Georgy Porgy**。
> 而原文说 **Georgy Porgy 会出现在第二或第三个返回文档中** —— 也就是说：**语义改写后，正确答案仍在 Top-3 内，但不再稳居第一。**
> 这如实展示了**语义检索的鲁棒性与局限**：**能召回，但排序不保证**。

> [!note] 承上启下（p349）
> **这个练习展示了如何运用各种检索方法以语义方式返回文档。**
> 有了这个基础，我们可以看 **RAG 如何被应用到知识与记忆系统**。下一节讨论 **RAG 在 agent 与 agentic 系统的知识上的应用**。

### 8.5 Applying RAG to building agent knowledge（p349）

**Agent knowledge 的范围（p349）**：

- Agent 中的 knowledge 涵盖**运用 RAG 在非结构化文档上做语义搜索**；
- 这些文档可以是**任何东西：从 PDF 到 Microsoft Word 文档，以及所有文本，包括代码**；
- **Agentic knowledge 还包括**：把非结构化文档用于 **Q&A（问答）、reference lookup（参考查阅）、information augmentation（信息增强）**，以及**其他未来的模式**。

**Nexus 的知识系统实操（p349-350）**：

1. **安装 Nexus**（Listing 8.9）—— 在 `chapter_08` 文件夹内开终端执行；**若想参考代码，应以开发模式安装并在 VS Code 里配置调试器运行 Streamlit app**（需要 refresher 参见第 7 章）。

**Listing 8.9 Installing Nexus（原样保留）**：

```bash
# to install and run
pip install git+https://github.com/cxbxmxcx/Nexus.git
nexus run
# install in development mode
git clone https://github.com/cxbxmxcx/Nexus.git
# Install the cloned repository in editable mode
pip install -e Nexus
```

2. **登录后导航到 Knowledge Store Manager 页面**（图 8.9，p351）→ **创建一个新的 Knowledge Store** → **上传 `sample_documents/back_to_the_future.txt` 电影剧本**。

> [!info] 建议复习原书图表：第 351 / 352 页 - 图 8.9 / 图 8.10
> 一句话概括：图 8.9 是添加新 knowledge store 并用文档填充；图 8.10 是**嵌入视图与文档查询视图**。
> 核心结论是**Nexus 把 RAG 的四个阶段（load/split/embed/store）全部做成了可视化页面**——你能直接看到 chunk 与 embedding，这在调试检索质量时极其有用。

- **注意**：**该剧本是一个大文档，加载、切分并把各部分嵌入 Chroma DB 向量数据库可能要花一些时间。**
- **等待索引完成后，你就可以检查嵌入并运行查询**（图 8.10）。

3. **把 knowledge store 连接到一个受支持的 agent 并提问**：
   - 用**左上角的选择器**切换到 Nexus 界面里的 **chat 页面**；
   - 选择一个 agent 与 **`time_travel` knowledge store**（图 8.11，p353）；
   - **你还需要选择一个支持 knowledge 的 agent engine** —— **多个 agent engine 中的每一个都需要正确的配置才可访问**。

> [!warning] 当前限制（原文，p353）
> **截至本章，Nexus 一次只支持访问单个 knowledge store。**
> 未来版本中，**agent 可能可以同时选择多个 knowledge store**；这**可能包括更高级的选项，从语义知识到其他形式的 RAG**。

4. **RAG 配置**（图 8.12，p356）：你也可以在 **Knowledge Store Manager 页面的 Configuration 标签**里配置 RAG 设置。
   **目前你可以选择**：**splitter 的类型（Chunking Option 字段）** 来切分文档，以及 **Chunk Size** 与 **Overlap** 字段。

> [!info] 建议复习原书图表：第 356 页 - 图 8.12
> 一句话概括：该图是管理 knowledge store 的切分与分块选项的配置界面。
> 核心结论是**Nexus 目前只暴露了 LangChain 支持的最基础的三个选项（chunking 方式 / chunk size / overlap）**，更多模式与选项可在未来版本中**直接往 Nexus 里加代码**来实现。

> [!note] 承上启下（p356）
> **虽然知识与记忆的检索模式在增强（augmentation）上非常相似，但两者在"如何填充存储"上有显著不同。**
> 下一节探索**什么让 agent 中的 memory 变得独特**。

### 8.6 Implementing memory in agentic systems（p356）

**类比（p356）**：**Agent 与 AI 应用中的记忆，通常用与"认知记忆功能（cognitive memory functions）"相同的术语来描述。**
**认知记忆描述的是我们用来记住"30 秒前做了什么"或"30 年前有多高"的那类记忆。**
**计算机内存（computer memory）也是 agent memory 的重要元素，但本节不予考虑。**

**三层记忆（图 8.13，p357，必背）**：

| 记忆类型 | 在 AI 中的映射 |
|---|---|
| **Sensory memory in AI（感觉记忆）** | **类似 RAG，但处理的是 image/audio/haptic 数据形式**。**短暂地持有输入数据（如文本与图像）以供即时处理，但不做长期存储** |
| **Short-term/working memory in AI（短期/工作记忆）** | **充当对话历史的活动记忆缓冲（active memory buffer）**。**持有有限的近期输入与上下文，用于即时分析与响应生成。在 Nexus 中，短期与长期对话记忆也保存在 thread 的上下文中** |
| **Long-term memory in AI（长期记忆）** | **与 agent 或用户"生活"相关的更长期记忆存储**。**Semantic memory 提供了强大的能力来存储与检索相关的全局或局部事实与概念** |

> [!info] 建议复习原书图表：第 357 页 - 图 8.13
> 一句话概括：该图展示记忆如何被分解为 **sensory、short-term、long-term** 三类。
> 核心结论是**"记忆三分法"可以直接照搬到 agent 上**——短期记忆就是上下文窗口里的对话历史，长期记忆就是向量库里的事实。

> [!info] 建议复习原书图表：第 360 页 - 图 8.14
> 一句话概括：该图是**基础的记忆检索与增强工作流**，展示记忆如何被捕获并用于增强 prompt。
> 核心结论是**因为记忆通常远小于完整文档，我们可以完全跳过切分/分块机制**——这是记忆流水线与知识流水线的关键实现差异。

> [!note] 记忆 vs 知识的实现差异（p358）
> **虽然 memory 使用与 knowledge 完全相同的检索与增强机制，但它在"更新或追加记忆"时通常显著不同。**
> **因为记忆通常不像完整文档那么大，我们可以避免使用任何切分或分块机制。**
> **Nexus 提供了一个类似 knowledge store 的机制，允许用户创建可针对各种用途与应用配置的 memory store**，并支持图 8.13 中高亮的一些更高级的记忆形式。

### 8.6.1 Consuming memory stores in Nexus（p360）

- **Memory store 在 Nexus 中的运作与构建方式与 knowledge store 类似。二者都重度依赖检索模式。**
- **不同之处在于：记忆系统为"构建新记忆"所采取的额外步骤。**

**操作（p360-362）**：

1. 启动 Nexus（需要安装则参见 Listing 8.9）；
2. 登录后**选择 Memory 页面**，**创建一个新的 memory store**（图 8.15，p362）；
3. **选择一个 agent engine**；
4. **添加一些关于你自己的个人事实与偏好（personal facts and preferences）**。

> [!note] 为什么 memory store 必须要 agent（LLM）（p362）
> **我们需要一个 agent（LLM）的原因已在前面的图 8.14 中展示。**
> **当信息被输入到一个 memory store 时，它通常会通过一个 LLM、使用一个 memory function 来处理，该 function 的目的是把 statements/conversations 加工成与该记忆类型相关的、语义上相关的信息。**

**Listing 8.10 Conversational memory function（原样保留）**：

```
Summarize the conversation and create a set of statements that summarize 
the conversation. Return a JSON object with the following keys: 'summary'. 
Each key should have a list of statements that are relevant to that 
category. Return only the JSON object and nothing else.
```

> [!note] 记忆抽取 prompt 的三要素（可迁移模板）
> 1. **动作**：Summarize the conversation and create a set of statements...
> 2. **输出格式**：Return a JSON object with the following keys: `'summary'`；每个 key 对应一个 statement 列表。
> 3. **严格性约束**：**"Return only the JSON object and nothing else."** —— 与第 4 章 CrewAI 的 `"only the python code and nothing else"` 是同一套手法：**把 LLM 输出铸型为机器可解析的结构**。
>
> 原文还说明：**是的，这只是发送给 LLM 的 prompt 的头部（header）部分**，用来指示它如何从对话中抽取信息。

**验证（p362-363）**：

- **生成一些关于你自己的相关记忆之后，回到 Nexus 的 Chat 区域，启用 `my_memory` memory store，看看 agent 有多了解你。**
- 图 8.16（p363）展示了一段**使用不同 agent engine** 的示例对话。

> [!info] 建议复习原书图表：第 363 页 - 图 8.16
> 一句话概括：该图展示**在同一个 memory store 上，与一个不同的 agent 对话**。
> 核心结论是**memory store 是独立于 agent engine 的共享资产**——换 engine 不换记忆，这说明"记忆外置"是可行且必要的架构选择。

> [!note] 定位（p363）
> **这是一个基础记忆模式的例子：从对话中抽取事实/偏好，并把它们作为记忆存进向量数据库。**
> **许多其他的记忆实现都遵循前面图 8.13 中展示的那些。** 我们将在下一节实现它们。

### 8.6.2 Semantic memory and applications to semantic, episodic, and procedural memory（p363）

**心理学分类（p363-364）**：

> **心理学家按"记住的是什么信息"把记忆分为多种形式。**
> **Semantic、episodic 与 procedural memory 代表不同类型的信息。**

| 记忆类型 | 记的是什么 |
|---|---|
| **Episodic memory（情景记忆）** | **关于事件（events）** |
| **Procedural memory（程序性记忆）** | **关于过程或步骤（process or steps）** |
| **Semantic memory（语义记忆）** | **代表含义（meaning），并且可以包括感受或情绪（feelings or emotions）** |

> 其他形式的记忆（**geospatial（地理空间）是其中一种**）本书未描述，但也可能是。

> [!warning] 术语陷阱（原文明确承认，p364）
> **因为这些记忆依赖额外一层的分类（categorization），它们也依赖另一层的语义分类。**
> **一些平台（如 Semantic Kernel, SK）把这称为 semantic memory。**
> **这可能令人困惑 —— 因为语义分类同样被应用于抽取 episodic 与 procedural 记忆。**
>
> 记忆锚点：**"semantic memory" 有两层含义**：① SK 里指"整个语义化记忆子系统"；② 心理学里指"记含义的那一种记忆"。**本书两种都在用。**

**Semantic memory 的增强流程（图 8.17，p365）**：

> [!info] 建议复习原书图表：第 365 页 - 图 8.17
> 一句话概括：该图展示 **semantic memory 分类（categorization）过程**（有时也叫 semantic memory）。
> 核心结论是**semantic memory 与普通 memory 的区别在于多了一步：对输入做语义处理，并抽出可用于查询记忆向量库的相关问题（relevant questions）**——即"先理解你在问什么，再去查"。

> [!note] 为什么要多这一步（p365）
> **使用语义增强的收益是：提升了抽取更相关记忆的能力。**
> **普通记忆检索直接用 query 向量去查；semantic memory 先用 LLM 把输入语义化、生成更好的查询，再去查。**

**在 Nexus 中配置 semantic memory（图 8.18，p368）**：

- **回到 Nexus 并创建一个新的 semantic memory store** 即可看到它运作。
- **图 8.18 展示如何配置一个新的 memory store 以使用 semantic memory。**
- **截至目前，你还不能配置 memory、augmentation 与 summarization 的具体 function prompt。**
- **但通读每个 function prompt 会很有用，能让你对它们如何工作有个感觉。**

> [!info] 建议复习原书图表：第 370 页 - 图 8.19
> 一句话概括：该图对比**同一组陈述被填入两种不同记忆类型后所生成的记忆**。
> 核心结论是**同一句话在不同记忆类型下会被加工成不同形式的记忆**（episodic → 事件；procedural → 步骤；semantic → 含义/感受）——**记忆类型不是存储标签，而是一套加工规则**。
> 原文补充：**通常，输入记忆的陈述会更特定于该记忆的形式。**

> [!note] 承上启下（p370）
> **记忆与知识能在各种应用类型上极大地帮助 agent。**
> **确实，单个 memory/knowledge store 可以供给一个或多个 agent**，从而允许对这两类存储做出**更专门的解释（specialized interpretations）**。
> 本章最后讨论 **memory/knowledge compression（记忆与知识压缩）**。

### 8.7 Understanding memory and knowledge compression（p370）

**动机（p370）**：

> **就像我们自己的记忆一样，记忆存储会随时间推移被冗余信息与大量无关细节所塞满（cluttered）。**
> **在内部，我们的心智通过压缩或总结（compressing or summarizing）记忆来应对记忆杂乱。**
> **我们的心智记住更重要的细节，而不是不那么重要的；并且记住被更频繁访问的那些。**
> **我们可以把类似的记忆压缩原则应用到 agent 记忆与其他检索系统上，以抽取重要细节。**

**压缩流程（图 8.20，p371）**：

1. **首先用一种算法（如 k-means）对记忆或知识做聚类（clustered）**；
2. **然后，这些记忆组被送入一个压缩函数（compression function）**，**该函数对各项做总结并收集成更简洁的表示（more succinct representations）**。

> [!note] 压缩 vs 语义增强（原文区分）
> **压缩的原则与语义增强（semantic augmentation）类似，但增加了另一层：预先聚类（preclusters）出相关的记忆组，这些组可以被集体总结。**

> [!info] 建议复习原书图表：第 371 页 - 图 8.20
> 一句话概括：该图是**记忆与知识压缩的过程**：先 k-means 聚类 → 再对每组做压缩函数（总结+收集）。
> 核心结论是**压缩 = 聚类 + 组内总结**，而不是对每条记忆单独总结——后者会丢失跨条目的冗余信息。

**Nexus 的压缩界面（图 8.21，p372）**：

- **Nexus 为 knowledge 与 memory store 都提供了压缩功能，使用 k-means optimal clustering（k-means 最优聚类）。**
- **在压缩界面里，你会看到各项以 3D 显示并被聚类。簇的大小（条目数）显示在左侧的表格中。**

> [!info] 建议复习原书图表：第 372 页 - 图 8.21
> 一句话概括：该图是压缩记忆的界面，展示 3D 聚类视图与左侧各簇大小表。
> 核心结论是**"簇大小是否过大或不均衡"是判断要不要压缩的直接信号**——这是可操作的运维指标。

**何时压缩（p372，原文判断标准）**：

> **一般而言，如果某个簇中的条目数量很大或不均衡（large or unbalanced），通常就建议压缩记忆甚至知识。**
> **每个压缩用例会因记忆的用途与应用而不同。**
> **但一般而言：如果检查一个存储里的条目时发现有重复的或冗余的信息，那就是压缩的好时机。**

**五类压缩用例（p373-374，原文五个侧栏，必背）**：

| 用例 | 结论 |
|---|---|
| **THE CASE FOR KNOWLEDGE COMPRESSION** | **知识检索与增强也已被证明能从压缩中显著受益。** 结果因用例而异，但**一般而言，知识来源越冗长（verbose），从压缩中获益越多**。**以文学散文为特色的文档（故事、小说）会比一份代码库受益更多**；**但如果代码同样非常重复，压缩也可能被证明有益** |
| **THE CASE FOR HOW OFTEN YOU APPLY COMPRESSION** | **记忆通常会受益于周期性（periodic）地应用压缩**；而 **knowledge store 通常只在首次加载时有帮助**。**你多频繁地应用压缩，很大程度取决于记忆的用途、频率与数量** |
| **THE CASE FOR APPLYING COMPRESSION MORE THAN ONCE** | **同时施加多轮（Multiple passes）压缩已被证明能改善检索性能。** 其他模式也建议使用**不同压缩层级**的记忆或知识 —— 例如**一个 knowledge store 被压缩两次，从而产生三个不同层级的知识** |
| **THE CASE FOR BLENDING KNOWLEDGE AND MEMORY COMPRESSION** | **如果一个系统专精于某个特定知识来源，且该系统也使用记忆，那么可能存在进一步优化的空间来合并存储（consolidate stores）。** 另一种做法是**直接用文档作为起始知识来填充记忆（populate memory with the starting knowledge of a document directly）** |
| **THE CASE FOR MULTIPLE MEMORY OR KNOWLEDGE STORES** | **在更高级的系统中，我们会看到 agent 使用多个与其工作流相关的 memory 与 knowledge store。** 例如：**一个 agent 可以为与每个用户的对话各使用一个独立的 memory store**，或许还包括**与不同群体共享不同记忆组**的能力 |

> [!note] 收尾（p374）
> **记忆与知识检索是 agentic 系统的基石（cornerstones）。**

### 8.8 Exercises（p374）

| 练习 | 难度 | 目标 | 任务要点 |
|---|---|---|---|
| **1. Load and Split a Different Document** | **Intermediate** | 用 LangChain 理解文档切分对检索效率的影响 | 选一个不同的文档（新闻文章 / 科学论文 / 短篇小说）→ 用 LangChain 加载并切分成 chunks → **分析文档是如何被切分的，以及它如何影响检索过程** |
| **2. Experiment with Semantic Search** | **Intermediate** | 通过执行语义搜索对比各种向量化技术的有效性 | 选一组文档 → **用 Word2Vec 或 BERT embeddings 等向量化方法替代 TF–IDF** → 执行语义搜索，并**与 TF–IDF 的结果对比**以理解差异与有效性 |
| **3. Implement a Custom RAG Workflow** | **Advanced** | 用 LangChain 在实践语境中应用 RAG 的理论知识 | 选一个具体应用（客服咨询 / 学术研究查询）→ 用 LangChain 设计并实现自定义 RAG 工作流 → **按所选应用定制该工作流并测试其有效性** |
| **4. Build a Knowledge Store and Experiment with Splitting Patterns** | **Intermediate** | 理解不同切分模式与压缩如何影响知识检索 | 构建一个 knowledge store 并用几个文档填充 → **试验不同的切分/分块模式，分析其对检索的影响** → **压缩该 knowledge store，观察对查询性能的影响** |
| **5. Build and Test Various Memory Stores** | **Advanced** | 理解不同 memory store 类型的独特性与用例 | 构建各种形式的 memory store（**conversational、semantic、episodic、procedural**）→ **用每种 memory store 与 agent 交互并观察差异** → **压缩该 memory store，分析对记忆检索的影响** |

### 8.9 Summary（p376）

> [!note] 章末总结（原文逐条）
> - **AI 应用中的记忆区分非结构化与结构化记忆**，凸显它们在**为 prompt 提供上下文以实现更相关交互**中的用途。
> - **RAG 是一种用外部文档的上下文来增强 prompt 的机制**，它**使用向量嵌入与相似度搜索来检索相关内容**。
> - **带文档索引的语义搜索，使用 TF–IDF 与余弦相似度把文档转换成语义向量**，增强了在已索引文档上执行语义搜索的能力。
> - **向量数据库与相似度搜索把文档向量存进向量数据库**，促进高效的相似度搜索并提升检索准确度。
> - **文档嵌入捕捉语义含义**，使用**如 OpenAI 的模型**生成嵌入，**保留文档的上下文并促进语义相似度搜索**。
> - **LangChain 提供了若干执行 RAG 的工具，它抽象了检索过程**，允许**跨各种数据源与向量存储轻松实现 RAG 与记忆系统**。
> - **LangChain 中的短期与长期记忆实现了 LangChain 内的对话记忆**，区分**短期缓冲模式**与**长期存储方案**。
> - **把文档向量存进数据库以做高效相似度搜索，对于在 AI 应用中实现可扩展的检索系统至关重要。**
> - **Agent knowledge 直接关联于"在文档或其他文本信息上执行问答"的通用 RAG 模式。**
> - **Agent memory 是一种与 RAG 相关的模式，它捕捉 agentic 与用户、与其自身、以及与其他系统的交互。**
> - **Nexus 是一个实现了 agentic 知识与记忆系统的平台**，包括**为文档检索设置 knowledge store**，以及**为各种形式的记忆设置 memory store**。
> - **语义记忆增强（semantic memory）区分各类记忆（semantic、episodic、procedural）**，并**通过语义增强来实现它们**，从而**提升 agent 回忆与使用"与该记忆性质相关的"信息的能力**。
> - **记忆与知识压缩是浓缩存储在记忆与知识系统中之信息的技术**，**通过聚类与总结来提升检索效率与相关性**。

> [!question] 自测
> 1. TF–IDF 的两部分各衡量什么？手算 "blue" 的 TF、IDF、TF–IDF（语料 8 篇，blue 出现于 4 篇）。
> 2. 余弦相似度与余弦距离的取值范围？两者换算公式？
> 3. 为什么 TF–IDF 检索看不到负相似度？它的根本局限是什么？
> 4. OpenAI `text-embedding-ada-002` 的向量维度是多少？为什么要用 PCA 降到 3 维？
> 5. Chroma 返回的是 distance 还是 similarity？0 和 2 各代表什么？
> 6. LangChain 的 `RecursiveCharacterTextSplitter` 与 `CharacterTextSplitter.from_tiktoken_encoder` 各按什么切分？本章的 chunk_size/overlap 分别是多少？
> 7. 为什么切分要有 overlap？作者说构建良好检索最关键的元素是什么？
> 8. Knowledge 与 Memory 的实现差异在哪（切分？来源？填充方式）？
> 9. 三层记忆（sensory / short-term / long-term）在 agent 中分别对应什么？
> 10. Episodic / Procedural / Semantic 三类记忆各记什么？"semantic memory" 的两个含义分别是什么？
> 11. 压缩流程的两步是什么？什么时候该压缩？知识库 vs 记忆库在压缩频率上有何不同？

---

## 第 9 章 Mastering agent prompts with prompt flow（p379）

> [!tip] 本章定位
> 对应 OpenAI 提示工程框架中的 **"Test Changes Systematically（系统化地测试变更）"** 策略，工具是微软的 **prompt flow**。
> 核心贡献：把"提示工程"从手艺变成**可批量、可量化、可对比**的工程流程：**rubric（评分量规）+ grounding（接地评分）+ variation（变体）+ batch run（批量运行）+ Visualize Runs（运行对比）**。
> 复习目标：能独立设计一份 rubric、能解释 grounding 与 rubric 的关系、能跑通"生成 flow → 批量运行 → 评估 flow → 可视化对比"的完整链路。

**本章覆盖（p379）**：理解系统化提示工程并设置你的第一个 prompt flow → 打造有效的 profile/persona prompt → 评估 profile：**rubrics 与 grounding** → 用一个 LLM profile 做 grounding 评估 → 对比 prompt：得到完美的 profile。

> [!note] 与第 2 章的呼应（p379）
> 第 2 章覆盖了 **OpenAI 提示工程框架的宏大策略（grand strategies）**。
> **这些策略在帮助我们构建更好的 prompt、进而构建更好的 agent profile 与 persona 方面，起到了关键作用（instrumental）。**
> **"Test Changes Systematically" 是提示工程中如此核心的一个方面，以至于微软围绕这一策略开发了一个工具 —— prompt flow。**

### 9.1 Why we need systematic prompt engineering（p380）

> [!note] 本质（p380）
> **提示工程就其本质而言是一个迭代过程（iterative process）。**
> **构建 prompt 时，你会不断地迭代与评估（iterate and evaluate）。**

**演示：三次对话逐步改进（图 9.1，p381）**

| 轮次 | 输入 | 结果 |
|---|---|---|
| **第 1 次** | `can you recommend something` | **ChatGPT 反过来要更多信息**（asking for more information）—— 因为太泛 |
| **第 2 次** | `Can you please recommend a time travel movie set in the medieval period.` | 得到**好的推荐** —— **我们刚刚应用了 "Write Clear Instructions" 这一战术** |

> [!warning] 一个重要的观察（原文）
> **也要注意 ChatGPT 本身是如何把用户引导向更好的提示的**（ChatGPT itself guides the user into better prompting）。
> —— 即：**现代 chat LLM 会通过"反问"来帮你补全提示**，这本身就是一种交互式的提示工程。

**第 3 次：引入 system prompt（图 9.2 / 9.3 / 9.4）**

- 图 9.2（p383）：**OpenAI 提示工程策略，按 agent 组件（by agent component）分解**。
- 图 9.3（p384）：**LLM 对话中的消息往来与消息的迭代**，展示 system prompt 在迭代式沟通中的使用与角色。（第 2 章已在多个例子中使用过 system message/prompt。）

**在 ChatGPT 里手工模拟 system prompt 的技巧（p384-385）**：

```
system
You are an expert on time travel movies.
```

> [!note] 操作细节
> 在消息窗口里**输入小写的 `system`**，然后**按 Shift-Enter 换行**（在不发送消息的前提下换行）。
> **ChatGPT 会回应一些客气的评论**（图 9.4，p387）—— **因为它乐于接受自己的新角色，并请你提出后续问题。**
> 然后再输入之前那个泛泛的 prompt：`can you recommend something` → 这次**不需要再说"time travel"**，它也会给出时间旅行电影的推荐。

> [!note] 局限性（p387，引出系统化）
> 我们刚刚看到了**精炼 prompt 的迭代（即提示工程）以抽取更好响应**的过程。
> **这通过 ChatGPT UI 上的三次不同对话完成。虽然不是最高效的方式，但它有效。**
> **然而，我们还没有定义"用于评估 prompt、并判定一个 prompt 何时有效"的迭代流程（iterative flow）。**
> 图 9.5（p387）展示了一个**使用"迭代 + 评估"系统的系统化提示工程方法**。

> [!info] 建议复习原书图表：第 387 页 - 图 9.5
> 一句话概括：该图是**系统化提示工程方法**：构建一个"迭代 + 评估"的闭环流程。
> 核心结论是**手工在 ChatGPT 里迭代虽然有效，但缺少"评估"这一环** —— 系统化提示工程 = 迭代 + **可量化的评估**，而这正是 prompt flow 存在的理由。

> [!note] 承上启下（p388）
> **这个"迭代并评估 prompt"的系统覆盖了宽泛的 Test Changes Systematically 策略。**
> **评估 prompt 的性能与有效性仍然是新事物**，但**我们将使用来自教育领域的技术，如 rubrics 与 grounding**。
> **不过，正如下一节所阐明的，在那之前我们需要先理解 persona 与 agent profile 的区别。**

### 9.2 Understanding agent profiles and personas（p388）

> [!note] Agent profile 定义（必背）
> **一个 agent profile 是对"描述一个 agent 的组件 prompt 或消息"的封装（encapsulation）。**
> **它包含 agent 的 persona、特殊指令（special instructions），以及其他能够引导用户或其他 agent 消费者的策略。**

**图 9.6（p390）**：展示了 **agent profile 的主要元素**。**这些元素映射到本书中描述的提示工程策略。并非所有 agent 都会使用完整 agent profile 的全部元素。**

> [!info] 建议复习原书图表：第 390 页 - 图 9.6
> 一句话概括：该图是 **agent profile 的组成部分**，并把每部分映射到一条提示工程策略。
> 核心结论是**profile 不是"一段 system prompt"，而是"若干条提示工程策略的组合体"**——action/tool、knowledge、memory、reasoning、evaluation、planning、feedback 各自都有对应的 prompt。

**Profile 的完整外延（p390）**：

- 在基础层面，**agent profile 是一组描述该 agent 的 prompt**；
- 它可能还包含与 **actions/tools、knowledge、memory、reasoning、evaluation、planning、feedback** 相关的其他外部元素；
- **这些元素的组合构成一个完整的 agent prompt profile。**

> [!note] 关键论断（p390）
> **Prompt 是 agent 功能的心脏。一个 prompt 或一组 prompt 驱动着 profile 中的每一个 agent 组件。**
> **对 actions/tools 而言，这些 prompt 是定义良好的；但正如我们所见，用于 memory 与 knowledge 的 prompt 会因用例而显著不同。**
> **AI agent profile 的定义不只是一个 system prompt。**
> **prompt flow 不仅能让我们构建组成 agent profile 的 prompt 与代码，还包含评估其有效性的能力。**

### 9.3 Setting up your first prompt flow（p390）

**prompt flow 的出身（p390）**：

- **prompt flow 是微软在其 Azure Machine Learning Studio 平台内开发的工具**；
- **后来作为一个开源项目发布到 GitHub，在那里吸引了更多关注与使用**；
- **虽然最初定位为一个应用平台，但此后它在开发与评估 prompt/profile 方面展现出了实力**。

**为什么适合评估（p390）**：

- **因为 prompt flow 最初是为"作为服务运行在 Azure 上"而开发的，它拥有健壮的核心架构**；
- **该工具支持多线程批处理（multi-threaded batch processing）**，这使它**成为大规模评估 prompt 的理想选择**。

### 9.3.1 Getting started（p391）

**前置条件清单（原文）**：

| 前置项 | 说明 |
|---|---|
| **Visual Studio Code (VS Code)** | **参见附录 A** 的安装说明，含额外扩展 |
| **Prompt flow VS Code 扩展** | **参见附录 A** 了解扩展安装细节 |
| **Python 虚拟环境** | **参见附录 A** 了解如何搭建虚拟环境 |
| **安装 prompt flow 包** | 在虚拟环境内执行：`pip install promptflow promptflow-tools` |
| **LLM（GPT-4 或以上）** | 需要**通过 OpenAI 或 Azure OpenAI Studio 访问 GPT-4 或以上**；参见**附录 B** |
| **本书源码** | 把本书源码克隆到本地文件夹；需要帮助参见**附录 A** |

> [!warning] 原文引用不一致（如实标注）
> 本节前置清单**多次写 "Refer to appendix A"**（VS Code、扩展、虚拟环境、克隆仓库），但**"LLM 资源"那一条写的是 "Refer to appendix B"**。
> 而附录 A 的实际内容是 **"Accessing OpenAI large language models"**，附录 B 才是 **"Python development environment"**。
> **也就是说：VS Code / 虚拟环境 / 克隆仓库本应指附录 B，LLM 本应指附录 A —— 原文的附录引用整体对调了。** 未修正。

**配置步骤（p391-393）**：

1. 在 VS Code 打开本书源码文件夹 **chapter 3**（原文如此，**应为 chapter_09**，见下方标注）；
2. 确认已连接虚拟环境，并已安装 prompt flow 包与扩展；
3. **创建到你的 LLM 资源的连接**：打开 prompt flow 扩展 → 打开 connections → **点击 LLM 资源旁边的加号**创建新连接（图 9.7，p392）；
4. 这会打开一个 **YAML 文件**，你需要填入连接名及其他相关信息（图 9.8，p393）。

> [!warning] 两条安全/操作注意（p393）
> - **不要在文档里输入 API key**（"don't enter API keys into the document"）；
> - 填完连接信息后，**点击文档底部的 Create Connection 链接** → **文档下方会打开一个终端提示让你输入 key**。
> - **根据终端配置，你可能无法粘贴（Ctrl-V / Cmd-V）** —— **替代方案：在 Windows 上把鼠标悬停在终端上并右键单击来粘贴。**

**测试连接（p393-395）**：

1. 打开 `chapter_09/promptflow/simpleflow` 文件夹里的 simple flow；
2. 在 VS Code 打开 **`flow.dag.yaml`** 文件 —— **这是 YAML 文件，但 prompt flow 扩展提供了一个可视化编辑器，可通过点击文件顶部的 Visual Editor 链接访问**（图 9.9，p394）；
3. 可视化编辑器打开后，你会看到**表示该 flow 与各 flow block 的图**；
4. **双击 recommender block**，设置 **connection name、API type、model 或 deployment name**（图 9.10，p395）。

> [!warning] 原文路径矛盾（如实标注）
> 9.3.1 开头（p391）说 "Open up VS Code to the book's source code folder, **chapter 3**."，但紧接着测试连接时（p393）说的是 `chapter_09/promptflow/simpleflow`。
> 9.7.3（p426）又出现 `chapter_3\prompt_flow\evaluate_groundings\...`。
> **本书第 9 章的源码路径在原文里 chapter_3 / chapter_09 混用，未修正。**

**一个 prompt flow 的结构（p395）**：

- **一个 prompt flow 由一组 block 组成，从一个 Inputs block 开始，终止于一个 Outputs block。**
- 在这个 simple flow 里：**`recommender` block 代表 LLM 连接以及用于与模型对话的 prompt**；**`echo` block 则回显输入**。

**连接 LLM 时必须考虑的七个参数（p395-396，必背，prompt flow 文档：`https://microsoft.github.io/promptflow`）**：

| 参数 | 说明 |
|---|---|
| **Connection** | **连接名，但它也代表你所连接的服务**。**prompt flow 支持多种服务，包括本地部署的 LLM** |
| **API** | **API 类型**。选项是 **`chat`**（chat completion API，如 GPT-4）或 **`completion`**（更老的 completion 模型，如 OpenAI Davinci） |
| **Model** | **可能是 model 名或 deployment 名，取决于你的服务连接**。**对 OpenAI 是模型名；对 Azure OpenAI 则代表 deployment 名** |
| **Temperature** | **代表模型响应的随机性（stochasticity）或变异性（variability）**。**1 = 高变异性；0 = 期望无变异性**。**这是一个必须理解的关键参数，并且会随用例而变** |
| **Stop** | **可选设置，告诉 LLM 调用停止生成 token**。**对更老的与开源的模型更合适** |
| **Max tokens** | **限制一次对话中使用的 token 数**。**了解你用多少 token，对评估你的 LLM 交互在规模化时如何运作至关重要**。做探索与研究时可能不必在意；**但在生产系统中，token 代表 LLM 上的负载，使用大量 token 的连接可能不易扩展** |
| **Advanced parameters** | 还有若干选项可调（如 `top_p`、`presence_penalty`、`frequency_penalty`、`logit_bias`），本书后续章节覆盖 |

**运行（p396-397）**：

- 配置好 LLM block 后，**向上滚到 Inputs block 区，查看 `user_input` 字段中显示的主要输入**（图 9.11，p397）；
- **保留默认值**，然后点击窗口顶部的 **Play** 按钮；
- **flow 中的所有 block 都会运行，结果显示在终端窗口中**。
- **你应该会感兴趣地发现：输出显示的是时间旅行电影的推荐。这是因为 recommender block 已经设置了一个简单的 profile** —— 下一节看它是怎么工作的。

### 9.3.2 Creating profiles with Jinja2 templates（p397）

**为什么输出的是时间旅行电影推荐**：**因为该 flow 所使用的 prompt 或 profile**。

> [!note] 术语约定（p397，重要）
> **默认情况下，prompt flow 使用 Jinja2 模板来定义 prompt 的内容，或我们称之为 profile 的东西。**
> **就本书以及我们对 AI agent 的探索而言，我们将把这些模板称为一个 flow 或 agent 的 profile。**

**prompt flow 的 agent 属性（p397-398）**：

- **虽然 prompt flow 并未明确把自己称作 assistant 或 agent engine，但它确实符合"产出 proxy 与通用类型 agent"的标准**；
- **如你将看到的，prompt flow 甚至支持把 flow 部署进容器与服务。**

**查看与编辑模板（p398-399）**：

1. 在 VS Code 打开 `chapter_09/promptflow/simpleflow/flow.dag.yaml` 并在可视化编辑器中打开；
2. **找到 Prompt 字段，点击 `recommended.jinja2` 链接**（图 9.12，p398）；
3. **Jinja 是一个模板引擎，Jinja2 是该引擎的一个特定版本。模板是定义任何形式文本文档的布局与组成部分的绝佳方式。**
4. **它们被广泛用于生成 HTML、JSON、CSS 及其他文档形式。此外，它们支持把代码直接应用到模板中的能力。**
5. **虽然没有构建 prompt 或 agent profile 的标准方法，但本书的偏好是使用 Jinja 这类模板引擎。**

**动手（p399）**：**此时，修改 `recommended.jinja2` 模板中 system prompt 里的角色（role）。然后通过在可视化编辑器中打开该 flow 并点击 Play 按钮，运行 flow 的所有 block。**

> [!info] 建议复习原书图表：第 398 页 - 图 9.12
> 一句话概括：该图是打开 prompt 的 Jinja2 模板并检查 profile/prompt 各部分。
> 核心结论是**Jinja2 模板就是本章所说的"profile"** —— 与第 5 章 SK 的 `skprompt.txt`、Nexus 的 YAML `persona` 是同一事物的三种载体。

### 9.3.3 Deploying a prompt flow API（p399）

**两种部署方式（p399）**：**因为 prompt flow 也被设计为可作为服务部署，它支持几种快速部署为 app 或 API 的方式**：

1. **作为本地 web 应用与 API，从终端运行**；
2. **作为 Docker 容器。**

**操作（p399-401）**：

1. 回到 VS Code 中可视化编辑器里的 `flow.dag.yaml`；
2. **在窗口顶部 Play 按钮旁有若干选项** → **点击 Build 按钮**（图 9.13，p400）→ **选择部署为 local app**；
3. **会创建一个新的 YAML 文件来配置该 app** → **保留默认值，点击 Start Local App 链接**；
4. **这会把该 flow 作为一个本地 web 应用启动，你会看到一个浏览器标签打开**（图 9.14，p401）；
5. **在 `user_input` 字段中输入一些文本**（**该字段标为必填，带红色星号**）→ 点击 Enter 并等待几秒钟。

> [!note] 阶段成果与不足（p401-402）
> 你应该会看到类似前面图 9.12 的回复，**该 flow 或 agent 回复一个时间旅行电影列表**。
> 原文评价：**"This is great — we've just developed our first agent profile and the equivalent of a proxy agent."**
> **然而，我们需要判定这些推荐有多成功、多有价值。** 下一节探索如何评估 prompt 与 profile。

### 9.4 Evaluating profiles: Rubrics and grounding（p402）

**问题（p402）**：**任何 prompt 或 agent profile 的一个关键元素是：它在给定任务上表现得多好。**
**正如我们的推荐示例所示，提示一个 agent profile 给出一列推荐相对容易，但要知道这些推荐是否有用，需要我们评估其响应。**

**prompt flow 的优势（p402）**：

- **幸运的是，prompt flow 被设计用于规模化地评估 prompt/profile**；
- **其健壮的基础设施允许把 LLM 交互的评估并行化、并作为 worker 来管理，从而使数百次 profile 评估与变体能快速完成。**

**Variation（变体）机制（p402）**：

- **prompt flow 提供了一种机制，允许在一个 LLM prompt/profile 中存在多个 variation（变体）。**
- **这个工具非常适合比较 profile 变体之间细微或显著的差异。**
- **当用于执行批量评估时，它对于快速评估一个 profile 的性能是无价的（invaluable）。**

**实践：泛化输入（图 9.15，p404）**

1. 在 VS Code 与 flow 可视化编辑器中打开 `recommender_with_variations/flow.dag.yaml`；
2. **这次我们把 profile 变得更通用（generalized），并允许在输入层面做定制**；
3. 这使我们可以**把推荐扩展到任何东西，而不只是时间旅行电影**。

**新增输入（p405）**：**新的输入 `Subject`、`Genre`、`Format`、`Custom` 让我们可以定义一个能轻松适配任何推荐的 profile。**

> [!warning] 但这带来一个新问题（p405）
> **这也意味着我们必须根据推荐用例来"_prime（预先填好/引导）_"这些输入。**
> 图 9.16（p406）展示了**两种 prime 输入的方式**：

| 选项 | 说明 | 优点 | 缺点 |
|---|---|---|---|
| **Option A（经典 UI）** | **也许有让用户在对象中选择 subject 或 genre 的 UI** | **你可以像任何现代 UI 那样约束与校验输入（constrain and validate the inputs）** | **这种受约束的行为可能限制并制约未来的用例** |
| **Option B（proxy/chat agent）** | **放置一个 proxy/chat agent 来与用户交互，以更好地理解所需的 subject、genre 等** | **代表一种没有传统 UI 的更流畅自然的方式；远比 option A 强大且可扩展** | **也为评估引入更多未知数（more unknowns for evaluation）** |

> [!note] 取舍与作者倾向（p406-407）
> **即使考虑到 LLM 的强大，你可能仍然想要或需要使用 option A。**
> **如果 option B 所用的 proxy agent 写得好，它能在从用户处收集更好信息方面提供很大帮助。**
> **你选择的选项将决定你需要如何评估你的 profile**：
> - 如果你能接受受约束的 UI，那么**输入很可能也被约束为一组离散值**；
> - **本书接下来假设使用 option B 来 prime 输入，这意味着输入值将按其名称来定义（defined by their name）**。

**对比两个变体（图 9.17，p408）**：

1. 回到 VS Code 与 recommender with variants flow 的可视化视图，**点击前面图 9.15 中所示的图标以打开变体并允许编辑**；
2. **点击 `recommend.jinja2` 与 `recommender_variant_1.jinja2` 链接，并排打开这两个文件**（图 9.17）。

> [!note] 两个变体的差异
> **一个 profile 把输入注入 user prompt，另一个注入 system prompt。**
> **但重要的是要理解：variation 可以涵盖的远不止 profile 设计** —— 见表 9.1。

**表 9.1 prompt flow 中的 LLM variation 选项（p409，原表重制）**：

| Option | Evaluation option examples | Notes |
|---|---|---|
| **Jinja2 prompt template** | 比较 **system prompt 变体**、**user prompt 变体**、或**混合 prompt 变体** | **此处可应用的组合与技巧无穷无尽。提示工程一直在演进** |
| **LLM** | 比较 **GPT-3.5 与 GPT-4**（原文写作 "GPT-9.5"，见下方标注）；比较 **GPT-4 与 GPT-4 Turbo**；比较**开源模型与商业模型** | **这是评估并 grounding 模型在某 prompt 上性能的有效方法。它还能帮你把 profile 调优到能在开源和/或更便宜的模型上工作** |
| **Temperature** | 比较 **0（无随机性）** 与 **1（最大随机性）** | **temperature 的改变会显著改变某些 prompt 的响应，可能提升也可能降低性能** |
| **Max tokens** | 比较**受限 token** 与**更大的 token 规模** | **这能让你减少并最大化 token 使用** |
| **Advanced parameters** | 比较 `top_p`、`presence_penalty`、`frequency_penalty`、`logit_bias` 等选项的差异 | **这些高级参数的用法将在后续章节覆盖** |
| **Function calls** | 比较**不同的 function call** | **function call 将在本章后面讨论** |

> [!warning] 原文笔误（如实标注）
> 表 9.1 的 LLM 行写作 "Compare **GPT-9.5** to GPT-4." —— **应为 GPT-3.5**。原文未修正。

**运行两个变体（图 9.18，p410）**：

- 本例只用 prompt variation（把输入分别反映在 system 或 user prompt 中）；
- **点击顶部的 Play（Run All）按钮并同时选择两者**，即可快速运行两个 variation；
- **在终端窗口中你会看到两次运行的结果。结果很可能看起来相似** → 于是我们必须进入下一节：**如何评估变体之间的差异**。

### 9.5 Understanding rubrics and grounding（p410）

> [!warning] 先破除一个误解（p410-411）
> **评估 prompt/profile 的性能，通常不是我们能用一个准确度（accuracy）或正确率（correct percentage）来度量的事情。**
> **衡量一个 profile 的性能取决于用例与期望结果。**
> **如果评估简单到只需判定响应是对是错，那就再好不过；但在大多数情况下，评估不会那么简单。**

**Rubric（评分量规）的概念（p411）**：

> **在教育领域，rubric 概念定义了一组结构化的标准（criteria）与水准（standards），学生必须达到它们才能获得某个特定成绩。**
> **一个 rubric 也可以被用来定义一份"profile 或 prompt 性能"的指南。**

**定义 rubric 的八步（p411-412，必背）**：

1. **Identify the purpose and objectives（识别目的与目标）** —— 确定你希望该 profile 或 agent 完成什么目标。例：你是想评估**针对特定受众的推荐质量**，还是**针对某个 subject、format 或其他输入的整体质量**？
2. **Define criteria（定义标准）** —— 开发一组你将用来评估该 profile 的 criteria 或 dimensions。**这些 criteria 应与你的目标对齐，并为评估提供清晰的指南。每个 criterion 都应是具体的、可测量的。** 例：你可能想**按"它与 genre 的契合度"来衡量一条推荐，然后按 subject、再按 format**。
3. **Create a scale（创建量表）** —— 建立一个**描述每个 criterion 各性能层级**的评分量表。**常见量表包括数值型（如 1–5）或描述型（如 Excellent、Good、Fair、Poor）。**
4. **Provide descriptions（提供描述）** —— **为量表上的每一级，提供清晰简洁的描述**，说明**什么构成强表现、什么构成弱表现**（针对每个 criterion）。
5. **Apply the rubric（应用 rubric）** —— 评估一个 prompt 或 profile 时，**用该 rubric 按已确立的 criteria 评估 prompt 的表现**。**为每个 criterion 打分或评级，并参考每一级的描述。**
6. **Calculate the total score（计算总分）** —— 根据你的 rubric，你可以**把各 criterion 得分求和**，或**若某些 criterion 更重要则用加权平均**。
7. **Ensure evaluation consistency（确保评估一致性）** —— **若有多个评估者在评估该 profile，确保评分的一致性至关重要。**
8. **Review, revise, and iterate（评审、修订、迭代）** —— **定期评审并修订 rubric，确保它与你的评估目标与目的对齐。按需调整以提升其有效性。**

**Grounding（接地）的概念（p412）**：

> **Grounding 是一个可应用于 profile 与 prompt 评估的概念 —— 它定义一个响应与给定 rubric 的特定 criteria 与 standards 对齐得多好。**
> **你也可以把 grounding 想成一个 prompt 或 profile 输出的基线期望（baseline expectation）。**

**使用 grounding 做 profile 评估时的四条要点（p412-413，原文）**：

1. **Grounding 指的是让响应与 rubric 和 prompt 所定义的 criteria、objectives 与 context 对齐（aligning）。**
2. **Grounding 涉及评估：该响应是否直接回应了 rubric criteria、是否保持在主题上（stays on topic）、以及是否遵守了所提供的任何指令。**
3. **评估者与各种评估在判定 grounding 时，衡量的是准确性（accuracy）、相关性（relevance）与对标准的遵守（adherence to standards）。**
4. **Grounding 确保响应输出牢牢植根于（firmly rooted in）指定上下文中，使评估过程更客观、更有意义。**

> [!note] 判断标准（p413）
> **一个 grounding 良好的响应，在给定上下文与目标内，与全部 rubric criteria 对齐。**
> **Grounding 差的响应则会失败，或完全错过 criteria、context 与 objectives。**

**把 rubric 应用到推荐示例（p413-414，八步的具体化）**：

| 步骤 | 本例的具体取值 |
|---|---|
| 1. 目的与目标 | **我们的 profile/prompt 的目的是：给定 subject、format、genre 与 custom 输入，推荐三个 top item** |
| 2. 标准 | **为简单起见，我们评估一条特定推荐与给定输入 criteria（subject、format、genre）的对齐程度。例如：若一个 profile 在被要求 movie format 时推荐了一本书，我们预期它在 format 这一 criterion 上得分低** |
| 3. 量表 | **保持简单，使用 1–5 的量表（1 = 差，5 = 优秀）** |
| 4. 描述 | **见表 9.2** |
| 5. 应用 | **在这个阶段 rubric 已确定，拿 rubric 去手工评估推荐是一个很好的练习** |
| 6. 总分 | **对我们的 rubric，我们将把所有 criteria 的分数取平均，以提供一个总分** |
| 7. 一致性 | **我们将使用的评估技术会提供非常一致的结果** |
| 8. 迭代 | **我们将对我们的 profile、rubric 以及评估本身进行评审、比较与迭代** |

**表 9.2 Rubric ratings（p414，原表重制）**：

| Rating | Description |
|---|---|
| **1** | **Poor alignment（对齐差）**：**这与给定 criteria 所期望的相反** |
| **2** | **Bad alignment（对齐不良）**：**这对给定 criteria 而言不是一个好的契合** |
| **3** | **Mediocre alignment（对齐平庸）**：**它与给定 criteria 可能契合也可能不契合** |
| **4** | **Good alignment（对齐良好）**：**它可能没有 100% 与 criteria 对齐，但在其他方面是一个好的契合** |
| **5** | **Excellent alignment（对齐优秀）**：**这对给定 criteria 而言是一个好的推荐** |

> [!note] 承上启下（p414）
> **这个基础 rubric 现在可以被用来评估我们 profile 的响应。**
> **你可以手工做，或者如你将在下一节看到的，使用第二个 LLM profile 来做。**

### 9.6 Grounding evaluation with an LLM profile（p414）

**做法（p414）**：**本节将使用另一个 LLM prompt/profile 来做评估与 grounding。这第二个 LLM prompt 会在推荐生成之后再加上一个 block。它会处理生成的推荐，并根据前述 rubric 对每一条进行评估。**

> [!note] 历史性变化 + 一条重要原则（p414，必记）
> **在 GPT-4 与其他复杂 LLM 出现之前，我们绝不会考虑用另一个 LLM prompt 来评估或 grounding 一个 profile。**
> **当使用 LLM 来 grounding 一个 profile 时，你通常想使用一个不同的模型。**
> **然而，如果你是在把多个 profile 互相比较，那么用同一个 LLM 来做评估与 grounding 是合适的（appropriate）。**
>
> 记忆锚点：**绝对评估 → 换模型；相对比较 → 同模型。**（避免"自己评自己"的偏见。）

**操作（p414-415）**：

1. 在 prompt flow 可视化编辑器中打开 `recommender_with_LLM_evaluation\flow.dag.yaml`；
2. 向下滚到 **`evaluate_recommendation` block**，点击 `evaluate_recommendation.jinja2` 链接打开该文件（图 9.19，p415）—— **图中标出了 rubric 的每一部分**。

> [!info] 建议复习原书图表：第 415 页 - 图 9.19
> 一句话概括：该图是评估 prompt，**逐段标出了 rubric 的各个部分**。
> 核心结论是**rubric 一旦写成 prompt，就同时具备了"人类可读的评分标准"与"机器可执行的评估指令"双重身份**——这是本章把教育技术搬进 LLM 工程的关键一跃。

> [!note] 价值（p415-416）
> **我们现在拥有了一个不仅定义良好、而且以 prompt 形式存在的 rubric，可用于评估推荐。**
> **这使我们能够自动地评估给定 profile 的推荐有效性。**
> **当然，你也可以用该 rubric 手工给推荐打分与评估，以得到更好的基线（baseline）。**

> [!note] LLM 评估的三大优势（原文 Note，p416）
> **使用 LLM 来评估 prompt 与 profile，为比较 profile 性能提供了强有力的基线（strong baseline）。**
> 它还能**以可控且可重复的方式、不带人类偏见（without human bias）地做到这一点**。
> **这为任何 profile 或 prompt 建立基线 grounding 提供了一个极佳的机制。**

**运行与输出（p416）**：回到 `recommender_with_LLM_evaluation` flow 的可视化编辑器，**点击 Play 按钮运行 flow 并观察输出**。**你可以运行单个推荐，也可以在被提示时运行两个 variation。**

**Listing 9.1 LLM rubric evaluation output（原样保留）**：

```json
{
    "recommendations": "Title: The Butterfly Effect
Subject: 5
Format: 5
Genre: 4
Title: Primer
Subject: 5
Format: 5
Genre: 4
Title: Time Bandits
Subject: 5
Format: 5
Genre: 5"
}
```

> [!note] 结果解读
> 三条推荐（The Butterfly Effect / Primer / Time Bandits）各自在 **Subject / Format / Genre** 三个 criterion 上被打分为 4 或 5。
> 注意：输出**不是严格的 JSON** —— 它是**形如 `Key: Value` 的文本行，被塞进一个名为 `recommendations` 的字符串里**。这正是 9.7.1 要解决的问题。

### 9.7 Comparing profiles: Getting the perfect profile（p417）

> [!note] 承上启下（p417）
> 有了对 rubric 与 grounding 的理解，我们现在可以进入**评估并迭代出完美的 profile**。
> **但在此之前，我们需要清理 LLM 评估 block 的输出。这需要我们把推荐解析成更 Pythonic 的东西** —— 下一节处理。

### 9.7.1 Parsing the LLM evaluation output（p417）

- **因为评估 block 的原始输出是文本，我们现在想把它解析成更易用的东西。**
- **当然，写解析函数很简单，但有更好的方法可以自动地（automagically）铸型响应** —— **我们在第 5 章（agent actions）中已覆盖过更好的返回响应的方法。**

**操作（p417-418）**：

1. 在 VS Code 打开 `chapter_09\prompt_flow\recommender_with_parsing\flow.dag.yaml`，在可视化编辑器中查看该 flow；
2. **找到 `parsing_results` block，点击链接以在编辑器中打开该 Python 文件**（图 9.20，p418）。

**Listing 9.2 `parsing_results.py`（原样保留）**：

```python
from promptflow import tool
@tool      #1
def parse(input: str) -> str:
    # Splitting the recommendations into individual movie blocks
    rblocks = input.strip().split("\n\n")      #2
    # Function to parse individual recommendation block into dictionary
    def parse_block(block):
        lines = block.split('\n')
        rdict = {}
        for line in lines:
            kvs = line.split(': ')
            key, value = kvs[0], kvs[1]
            rdict[key.lower()] = value     #3
        return rdict
    parsed = [parse_block(block) for block in rblocks]    #4
    return parsed
```

| # | 含义 |
|---|---|
| #1 | **用于标记 tool block 的特殊装饰器（`@tool`）** |
| #2 | **按双换行符切分输入** |
| #3 | **创建一个字典条目并设置其值**（key 转成小写） |
| #4 | **遍历每个 block 并解析成 key/value 字典** |

**解析前后对比（p419-420，原样保留）**：

```
Before parsing:
"Title: The Butterfly Effect
Subject: 5
Format: 5
Genre: 4
Title: Primer
Subject: 5
Format: 5
Genre: 4
Title: Time Bandits
Subject: 5
Format: 5
Genre: 5"
```

```
After parsing:
       {
            "title": " The Butterfly Effect
            "subject": "5",
            "format": "5",
            "genre": "4"
        },
        {
            "title": " Primer",
            "subject": "5",
            "format": "5",
            "genre": "4"
        },
        {
            "title": " Time Bandits",
            "subject": "5",
            "format": "5",
            "genre": "5"
        }
```

> [!warning] 原文输出的格式瑕疵（如实标注）
> "After parsing" 的示例里，**`"title": " The Butterfly Effect` 后面缺少右引号**，三个对象的 `title` 值都如此。原文排版问题，实际解析结果应为合法 JSON。
> 另外注意：`title` 值**带一个前导空格**（`" Primer"`），因为 `line.split(': ')` 保留了冒号后的空格。

**运行（p420）**：

- **该 `parsing_results` block 的输出现在被传给 output，并被包装成一个推荐列表。**
- 打开该 flow 的 `flow.dag.yaml` 可视化编辑器，点击 Play（Run All）→ **务必选择同时使用两个 recommender variants** → 两个 variation 都会运行并输出到终端。

> [!note] 承上启下（p420）
> 此时我们已有一个**完整可用的推荐 + LLM 评估 flow**，它为**每个输出的每个 criterion 输出一个分数**。
> **然而，要对某个特定 profile 做全面评估，我们希望用不同的 criteria 生成多条推荐** → 下一节的批处理。

### 9.7.2 Running batch processing in prompt flow（p420）

**动机（p420）**：**在我们的通用推荐 profile 中，我们想评估不同的输入 criteria 会如何影响所生成的推荐。**
**幸运的是，prompt flow 可以对我们想测试的任何 variation 做批处理。唯一的限制只是我们愿意花的时间与金钱（time and money）。**

**Step 1 — 创建输入文件（p421）**：**要做批处理，我们必须先创建一份 JSON Lines（JSONL）或 JSON list 文档，包含我们的输入 criteria。**

单个输入 criteria 的 JSON 形态：

```json
{
    "subject": "time travel",
    "format": "books",
    "genre": "fantasy",
    "custom": "don't include any R rated content"
}
```

**Step 2 — 用 ChatGPT 生成随机的批量文件（原样保留）**：

```
I am developing a recommendation agent. The agent
will recommend anything given the following criteria:
1. subject - examples: time travel, cooking, vacation
2. format - examples: books, movies, games
3. genre: documentary, action, romance
4. custom: don't include any R rated content
Can you please generate a random list of these criteria
and output it in the format of a JSON Lines file, JSONL.
Please include 10 items in the list.
```

- 到 ChatGPT 输入上述 prompt 试试；**之前生成好的文件可在 flow 文件夹中找到，名为 `bulk_recommend.jsonl`**。

**`bulk_recommend.jsonl` 的完整内容（p421-422，原样保留）**：

```jsonl
{
  "subject": "time travel",
  "format": "books",
  "genre": "fantasy",
  "custom": "don't include any R rated content"
}
{
  "subject": "space exploration",
  "format": "podcasts",
  "genre": "sci-fi",
  "custom": "include family-friendly content only"
}
{
  "subject": "mystery",
  "format": "podcasts",
  "genre": "fantasy",
  "custom": "don't include any R rated content"
}
{
  "subject": "space exploration",
  "format": "podcasts",
  "genre": "action",
  "custom": "include family-friendly content only"
}
{
  "subject": "vacation",
  "format": "books",
  "genre": "thriller",
  "custom": "don't include any R rated content"
}
{
  "subject": "mystery",
  "format": "books",
  "genre": "sci-fi",
  "custom": "don't include any R rated content"
}
{
  "subject": "mystery",
  "format": "books",
  "genre": "romance",
  "custom": "don't include any R rated content"
}
{
  "subject": "vacation",
  "format": "movies",
  "genre": "fantasy",
  "custom": "don't include any R rated content"
}
{
  "subject": "cooking",
  "format": "TV shows",
  "genre": "thriller",
  "custom": "include family-friendly content only"
}
{
  "subject": "mystery",
  "format": "movies",
  "genre": "romance",
  "custom": "include family-friendly content only"
}
```

**Step 3 — 运行批量（p422-424）**：

1. 在可视化编辑器中打开 `flow.dag.yaml`；
2. **点击 Batch（beaker 图标，烧杯图标）以启动批量数据加载流程**；
3. **选择该文件**（图 9.21，p423）。**对某些操作系统，这可能显示为 Local Data File**；
4. **选中批量文件后，会打开一个新的 YAML 文档，并在文件底部添加一个 Run 链接**（图 9.22，p424）→ **点击该链接以执行输入的批量运行**。

**Step 4 — 观察与等待（p424）**：

- 此时会发生几件事：**flow 可视化编辑器会出现，旁边会打开一个日志文件显示运行进度**；**在终端窗口中，你会看到各个 worker 进程被派生（spawning）并运行**。
- **要有耐心。即使只有 10 个条目，批量运行也可能花几分钟或几秒钟**，取决于硬件、先前的调用等各种因素。
- **等待运行完成，你会在终端看到结果摘要。**

**Step 5 — 查看结果（p424-425）**：

- **你也可以通过打开 prompt flow 扩展并选择最近一次运行来查看运行结果**（图 9.23，p425）。**然后通过点击表格单元格深入每一次运行。这个对话框中暴露了大量信息，可帮助你排查 flow 与 profile 的问题。**
- **批量运行期间捕获了大量信息，你可以通过可视化器探索其中很多。**
- **通过终端窗口点击 output folder 链接可以找到更多信息** —— **这会在 VS Code 中打开另一个会话，展示 output 文件夹，让你可以查看运行日志与其他细节。**

> [!info] 建议复习原书图表：第 425 页 - 图 9.23
> 一句话概括：该图是打开一次运行的可视化并检查一次批量运行。
> 核心结论是**prompt flow 的每一次 batch run 都可下钻到单个输入的输出与中间结果**——这让"哪一条输入导致 profile 表现差"变得可定位，这正是批量评估的价值所在。

### 9.7.3 Creating an evaluation flow for grounding（p426）

**操作（p426-427）**：

1. 在可视化编辑器中打开 `chapter_3\prompt_flow\evaluate_groundings\flow.dag.yaml`（图 9.24，p427）；
2. **该评估 flow 中没有 LLM block —— 只有 Python code block，它们会运行打分，然后聚合分数。**

> [!info] 建议复习原书图表：第 427 页 - 图 9.24
> 一句话概括：该图是用于 grounding 推荐运行的 `evaluate_groundings` flow。
> 核心结论是**评估 flow 应该是纯代码的（无 LLM）**——打分与聚合必须是确定性的，否则评估结果本身就不可复现，这与 9.6 节"评估要可控可重复"的要求一致。

**Listing 9.3 `line_process.py`（原样保留）**：

```python
@tool
def line_process(recommendations: str):     #1
    inputs = recommendations
    output = []
    for data_dict in inputs:                      #2
        total_score = 0
        score_count = 0
        for key, value in data_dict.items():     #2
                if key != "title":     #3
                    try:
                        total_score += float(value)
                        score_count += 1
                        data_dict[key] = float(value)     #4
                    except:
                        pass
        avg_score = total_score / score_count if score_count > 0 else 0
        data_dict["avg_score"] = round(avg_score, 2)    #5
        output.append(data_dict)
    return output
```

| # | 含义 |
|---|---|
| #1 | **三条推荐作为一组被输入该函数** |
| #2 | 遍历每条推荐与每个 criterion |
| #3 | **Title 不是一个 criterion，所以忽略它** |
| #4 | **对所有 criteria 求总分，并把 float 值设回该 key** |
| #5 | **把平均分作为该推荐的 grounding 分数加入** |

**Listing 9.4 `aggregate.py`（原样保留）**：

```python
@tool
def aggregate(processed_results: List[str]):
    items = [item for sublist in processed_results 
              ↪ for item in sublist]     #1
    aggregated = {}
    for item in items:
        for key, value in item.items():
            if key == 'title':
                continue
            if isinstance(value, (float, int)):      #2
                if key in aggregated:
                    aggregated[key] += value
                else:
                    aggregated[key] = value
    for key, value in aggregated.items():      #3
        value = value / len(items)
        log_metric(key=key, value=value)     #4
        aggregated[key] = value
    return aggregated
```

| # | 含义 |
|---|---|
| #1 | **输入是 list of lists；展平（flatten）成 item 列表** |
| #2 | **检查值是否为数值，并为每个 criterion key 累加分数** |
| #3 | 遍历聚合后的 criterion 分数 |
| #4 | **把该 criterion 记录为一个 metric（指标）** |

> [!note] 两级聚合的数学
> - `line_process`：**对一条推荐**，把除 `title` 外的所有 criterion 分数求**平均** → `avg_score`（保留 2 位小数）。
> - `aggregate`：**跨所有推荐、所有运行行**，对每个 criterion 求**总和再除以 item 总数** → 该 criterion 的全样本均值，并用 `log_metric` 记录为可视化指标。
> - 因此最终你会得到**每个 criterion 的汇总分数 + 平均分数（avg_score）**。

**为什么评估 flow 要独立（p429）**：

> **由于评估/grounding flow 是独立的，它可以在我们执行的任何推荐运行之上运行。**
> **这让我们可以用任何 variation 的批量运行结果来比较结果。**

**运行评估 flow（p429-430）**：

1. 在可视化编辑器中打开 `flow.dag.yaml` → **点击 Batch（beaker 图标）**；
2. **在提示时，选择一个 existing run，然后选择我们要评估的那次运行**（图 9.25，p430）；
3. 这会**打开一个 YAML 文件，底部带 Run 链接**（与之前见到的一样）→ **点击 Run 链接运行评估**。

**对比多次运行（Run against Run，p430-431）**：

1. 运行完成后，**你会在终端窗口看到结果摘要**。**你可以点击 output 链接在 VS Code 中打开该文件夹并分析结果，但有一种更好的比较方式**；
2. **打开 prompt flow 扩展，聚焦到 Batch Run History 窗口，向下滚到 Run against Run 区块**（图 9.26，p431）；
3. **选择你想比较的运行（很可能是靠近顶部的那些），使勾选标记出现**；
4. **然后右键点击该运行，选择 Visualize Runs 选项**；
5. **Batch Run Visualization 窗口打开，你会在顶部看到每次运行的 metrics。**

> [!info] 建议复习原书图表：第 431 页 - 图 9.26
> 一句话概括：该图是**可视化多次运行的 metrics 并进行比较**（Run against Run）。
> 核心结论（本章最重要的实验结论）：**profile/prompt variation 0（user prompt）与 variation 1（system prompt）之间存在显著差异 —— 把输入参数注入 system prompt 能得到更好的推荐。**

> [!note] 本章实验的明确结论（p431，必记）
> **此时应当很清楚了：把输入参数注入 system prompt 能提供更佳的推荐。**
> 你可以回去尝试其他 profile 或其他 variant 选项，看它们对推荐有什么影响。
> **可能性几乎是无穷的，但希望你能看到 prompt flow 会是构建 agent profile 与 prompt 的出色工具。**

### 9.7.4 Exercises（p432）

| 练习 | 难度 | 目标 | 任务要点 |
|---|---|---|---|
| **1. Create a New Prompt Variant for Recommender Flow** | **Intermediate** | 通过创建并测试新 prompt variant 来改善推荐结果 | 在 prompt flow 中为 recommender flow 创建一个新 prompt variant → **以 batch 模式运行该 flow** → 评估结果，判断相比原 prompt 是更好还是更差 |
| **2. Add a Custom Field to the Rubric and Evaluate** | **Intermediate** | 通过把 custom 字段纳入 rubric 并更新评估 flow 来增强评估标准 | **把 custom 字段作为新 criterion 加入 rubric** → **更新评估 flow 以对新 criterion 打分** → 评估结果，分析新 criterion 对评估的影响 |
| **3. Develop a New Use Case and Evaluation Rubric** | **Advanced** | 通过开发新用例并创建评估 rubric 来拓展提示工程的应用 | **开发一个推荐之外的新用例** → **为该新用例构建 prompt** → **创建评估该新 prompt 的 rubric** → **更新或改造评估 flow，以聚合并比较新用例与既有用例的结果** |
| **4. Evaluate Other LLMs Using LM Studio** | **Intermediate** | 通过用 LM Studio 托管本地服务器来评估不同开源 LLM 的性能 | **用 LM Studio 托管一个本地服务器用于评估 LLM** → **评估其他开源 LLM** → 需要搭建服务器与执行评估方面的帮助请查阅**第 2 章** |
| **5. Build and Evaluate Prompts Using Prompt Flow** | **Intermediate** | 应用提示工程策略，用 prompt flow 构建并评估新 prompt 或 profile | **用 prompt flow 构建新的 prompt/profile 以供评估** → **应用第 2 章的 Write Clear Instructions 提示工程策略** → **用 prompt flow 评估这些 prompt 与 profile**（需要 tactics 与实现细节的 refresher 参见第 2 章） |

### 9.8 Summary（p434）

> [!note] 章末总结（原文逐条）
> - **一个 agent profile 由若干其他组件 prompt 组成**，这些 prompt 可驱动 **actions/tools、knowledge、memory、evaluation、reasoning、feedback 与 planning** 等功能。
> - **prompt flow 可被用来评估一个 agent 的组件 prompt。**
> - **系统化提示工程是一个迭代过程：评估一个 prompt 与 agent profile。**
> - **Test Changes Systematically 策略描述的是"迭代并评估 prompt"，而 system prompt engineering 实现了这一策略。**
> - **Agent profile 与提示工程有许多相似之处。我们把 agent profile 定义为"引导并帮助 agent 完成其任务的提示工程元素的组合"。**
> - **prompt flow 是微软的一个开源工具，为开发与评估 profile 与 prompt 提供了若干特性。**
> - **prompt flow 中的一次 LLM 连接支持额外参数，包括 temperature、stop token、max tokens 以及其他高级参数。**
> - **LLM block 支持 prompt 与 profile variants，允许评估对 prompt/profile 或对其他连接参数所做的更改。**
> - **应用到 LLM prompt 上的 rubric，就是一个 prompt/profile 为达到 grounded 所必须满足的 criteria 与 standards。**
> - **Grounding 是对一个 rubric 的打分与评估。**
> - **prompt flow 支持以单次运行或批量运行的方式运行多个 variation。**
> - **在 prompt flow 中，评估 flow 在生成 flow 之后运行，用以打分并聚合结果。Visualize Runs 选项可以跨多次运行比较"对 rubric 打分后聚合出的 criteria"。**

> [!question] 自测
> 1. "Test Changes Systematically" 是哪一层（策略/战术）？对应的工具叫什么？
> 2. 在 ChatGPT 里手工模拟 system prompt 的技巧是什么（小写 `system` + Shift-Enter）？
> 3. agent profile 的定义是什么？它不止包含什么？
> 4. prompt flow 的 LLM 连接有哪些参数？`API` 的 `chat` 与 `completion` 分别对应什么模型？
> 5. 连接配置里为什么不能把 API key 写进 YAML？无法粘贴时怎么办？
> 6. prompt flow 为什么用 Jinja2？模板在本书里叫什么？
> 7. 定义 rubric 的八步是什么？表 9.2 的 1-5 分级分别是什么意思？
> 8. grounding 是什么？grounding 好/差的判断标准？
> 9. 用 LLM 做评估时，什么时候该换模型、什么时候该用同模型？
> 10. 表 9.1 的六种 variation 选项是什么？（其中一条原文有笔误，是什么？）
> 11. `line_process` 与 `aggregate` 各自做什么？为什么评估 flow 里没有 LLM block？
> 12. 本章实验的结论：把输入注入 system prompt 还是 user prompt 更好？

---

## 第 10 章 Agent reasoning and evaluation（p436）

> [!tip] 本章在全书中的位置
> 第 8 章讲了 knowledge/memory，第 9 章给了"评估工具"（prompt flow），本章开始啃 agent 组件里**最后一个、也是最关键的组件：planning**。planning 不是一个单点能力，而是一个**伞形概念**——它覆盖 reasoning、understanding、evaluation 与 feedback。本章只走前半程（reasoning + evaluation），第 11 章走后半程（planning + feedback）。

**本章覆盖（p436）**
- 用多种提示工程技术扩展 LLM 的既有能力（从问答到推理）。
- 用"能激发 reasoning 的提示工程技术"去驱动 LLM。
- 用一个 evaluation prompt 去收窄、识别未知问题的解。

> [!abstract] 本章主线：从"直接给答案"到"多路径搜索 + 评估择优"
> 1. **10.1 直接求解（direct solution）**：问答式 → few-shot → zero-shot。三者都不要求 LLM"思考"，只要求它"给出输出"。
> 2. **10.2 推理（reasoning）**：[[思维链]] CoT（给推理范例）→ zero-shot CoT（只加一句 `Let's think step by step.`）→ prompt chaining（把推理拆成三个强制串行的 prompt）。
> 3. **10.3 评估（evaluation）**：自一致性（同一题跑 N 次取最"一致"的答案）→ ToT（树形，每层都先评估再决定要不要展开）。
> 4. **贯穿全章的评估手段**：prompt flow 里"两个 Embedding + 一个 Python 相似度"的三段式打分结构，以及 `evaluate_answer.jinja2` 让 LLM 自己打 0-1 分。
> 5. **诚实的实验结论**：对书里那个 Alex 时间旅行难题，这些方法**没有一个能稳定答对**。作者没有粉饰，而是指出——这正是第 11 章要引入 feedback 的原因。

> [!info] 建议复习原书图表：第 439 页 - 图 10.1（两种 planning 提示工程策略与各技术的对应关系）
> 核心结论：整章的技术谱系是一条从左下"zero-shot direct"往右上"self-consistency / ToT"演进的曲线——**越往右上，token 成本越高、 LLM 调用次数越多，但对复杂问题的覆盖率也越好**。选技术本质上是在"成本 vs. 正确率"上做取舍。

### 10.1 Understanding direct solution prompting（p441）

**核心要点**
- Direct solution prompting（直接求解提示）是**用户最先接触、也最直觉**的一类提示工程：问一个问题，期待一个答案。
- 这些技术看起来"显而易见"，但仍然值得系统过一遍——它们是后续 thought / planning 的**地基**。

> [!note] 为什么"显而易见"的东西还要讲
> 因为后面所有高级技术（CoT、self-consistency、ToT）本质上都是**在 direct prompting 的骨架上增加三样东西**：示例、推理步骤、评估环节。不把骨架拆清楚，后面就无法判断"我到底加了什么、加了值不值"。

> [!info] 建议复习原书图表：第 439 页 - 图 10.1（左上角的 solution/direct prompting 区块）
> 核心结论：图 10.1 的左上角就是本节的三项技术，它们是整张图的**起点**，右下的 self-consistency 与 ToT 是终点。

#### 10.1.1 Question-and-answer prompting（p441）

**环境与准备（p441）**
1. 本章所有练习都跑在 **prompt flow** 里（第 9 章已详述，需要复习请回看）。
2. 在 VS Code 打开 `chapter_10` 源码目录 → 新建虚拟环境 → 安装 `requirements.txt`（环境搭建见附录 B）。
3. 打开 `prompt_flow/question-answering-prompting/flow.dag.yaml` 的可视化编辑器。

**流程结构（图 10.2，p440）**：从上到下依次是
`question_answer`（LLM 提问）→ 两个 `Embedding` 组件 → `evaluate`（LLM 打分）。

> [!info] 建议复习原书图表：第 440 页 - 图 10.2（flow.dag.yaml 在可视化编辑器中的组件流）
> 核心结论：**"LLM 生成 → 双 Embedding → 相似度比对"是本章所有评估 flow 的固定骨架**，后面几节的差异只在"第一个 LLM block 用什么 prompt"。

**Listing 10.1 question-answer-prompting flow（p441，YAML 伪代码 + 真实输出）**

```
   Inputs:
        context  : the content to ask the question about
        question : question asked specific to the content
        expected : the expected answer
   LLM: Question-Answer (the prompt used to ask the question)
        inputs:
               context and question
        outputs:
               the prediction/answer to the question
   Embeddings: uses an LLM embedding model to create the embedding
representation of the text
     Embedding_predicted: embeds the output of the Question-Answer LLM
     Embedding_expected: embeds the output of the expected answer
   Python: Evaluation (Python code to measure embedding similarity)
     Inputs:
            Embedding_predicted output
            Embedding_expected output
     Outputs:
            the similarity score between predicted and expected
   Outputs:
        context: -> input.context
        question: -> input.question
     expected: -> input.expected
     predicted: -> output.question_answer
     evaluation_score: output.evaluation
### Example Output
{
    "context": "Back to the Future (1985)…",
    "evaluation_score": 0.9567478002354606,
    "expected": "Marty traveled back in time 30 years.",
    "predicted": "Marty traveled back in time 30 years from 1985 to 1955
in the movie \"Back to the Future.\"",
    "question": "How far did Marty travel back in time in the movie
Back to the Future (1985)"
}
```

**运行前检查（p441）**
- 必须确认 LLM block 的连接配置正确（非 OpenAI 时，LLM 与 Embedding 两个 block 都要配）。
- 运行方式：可视化编辑器里的 Play 按钮，或 YAML 编辑器窗口里的 Test（**Shift-F5**）。

> [!warning] 易错点：Embedding block 也会被漏配
> 很多人只配了 LLM 的 connection 就跑，结果 Embedding 报错。本章的每一个 flow 都同时含 **LLM + Embedding** 两类 block，两者都要指向你的连接。

**Listing 10.2 question_answer.jinja2（p442）**

```
system:
Answer the users question based on the context below. Keep the answer
short and concise. Respond "Unsure about answer" if not sure about the
answer.
Context: {{context}}     #1
user:
Question: {{question}}     #2
#1 Replace with the content LLM should answer the question about.
#2 Replace with the question.
```

> [!note] 这个 prompt 就是 RAG 的提示层形态
> system 里塞 context + 规则、user 里塞 question——这正是第 4 章讲的 [[RAG]] 模式在提示层的写法。差别只在于：这里的 context 是**手工输入的**，第 4 章是从向量库检索出来的。

> [!note] "Unsure about answer" 是本节最实用的一招
> 给 LLM 一条**明确的弃权出口**，比强迫它一定回答更能压住幻觉。这是第 9 章 grounding 思路在提示层的直接落地。

#### 10.1.2 Implementing few-shot prompting（p442）

**核心要点**
- Few-shot 与问答式提示看似相近，但**构成方式完全不同**：few-shot 的重点不是"给事实/上下文"，而是**给少量示例**，让 LLM 去**贴合一种它没见过的模式**。
- 结果可以非常强——强到能让 LLM 说出自相矛盾于其训练内容的话。

**ZERO-SHOT, ONE-SHOT, AND FEW-SHOT LEARNING 边栏（p443）**

| 类型 | 定义 | 例子 |
|---|---|---|
| 传统监督训练 | 需要海量样本 | 识别猫 vs 狗要喂进数百万张图 |
| One-shot | 只需 **1 个**样本即可"训练" | 给一张猫图，之后能认任意猫 |
| Few-shot | 只需 **少量**样本 | 给几个例子，模型即可泛化 |
| Zero-shot | **不给任何例子** | 直接凭内部知识识别 |

> 机器学习/AI 的一个"圣杯"就是：**用尽可能少的样本训练模型**。LLM 是高效学习者，三种学习都能做。

**流程差异（Listing 10.3，p444）**：与 10.1.1 相比，只有 **inputs 与 LLM prompt** 变了——输入从 `context/question/expected` 变成 `statement/expected`。

**Listing 10.3 few-shot-prompting flow（p444，输出片段）**

```
{
    "evaluation_score": 0.906647282920417,     #1
    "expected": "We ate sunner and watched the setting sun.",
    "predicted": "After a long hike, we sat by the lake
and enjoyed a peaceful sunner as the sky turned
brilliant shades of orange and pink.",     #2
    "statement": "A sunner is a meal we eat in Cananda
at sunset, please use the word in a sentence"     #3
}
#1 Evaluation score represents the similarity between expected and predicted.
#2 Uses sunner in a sentence
#3 This is a false statement but the intent is to get the LLM to use the
word as if it was real.
```

**Listing 10.4 few_shot.jinja2（p445）**

```
system:
You are an eccentric word dictionary maker. You will be asked to
construct a sentence using the word.
The following are examples that demonstrate how to craft a sentence using
the word.
A "whatpu" is a small, furry animal native to Tanzania.
An example of a sentence that uses the word whatpu is:     #1
We were traveling in Africa and we saw these very cute whatpus.
To do a "farduddle" means to jump up and down really fast. An example of a
sentence that uses the word farduddle is:
I was so excited that I started to farduddle.     #2
Please only return the sentence requested by the user.   #3
user:
{{statement}}    #4
#1 Demonstrates an example defining a made-up word and using it in a sentence
#2 Demonstrates another example
#3 A rule to prevent the LLM from outputting extra information
#4 The input statement defines a new word and asks for the use.
```

> [!warning] 原文的关键自白（p445）：*"You may say we're forcing the LLM to hallucinate here"*
> 这句话是本章的题眼之一：**few-shot 的本质就是"用示例改写 LLM 认为什么是真的"**。它既能让 LLM 学会一个编造的词（sunner），也能让它"做一切与所学相反的事"。能力越强，越要明确边界——作者把 hallucinate 这个词写在这里，就是在提醒读者：你手上握的是一把双刃刀。

> [!question] 自测（10.1.2）
> 1. few-shot 与 question-answer prompting 在"prompt 里放的东西"上有什么本质区别？
> 2. 书里用 `sunner` 这个编造词想证明什么能力？
> 3. `Please only return the sentence requested by the user.` 这一行的作用是什么？少了它会怎样？

#### 10.1.3 Extracting generalities with zero-shot prompting（p446）

**核心要点**
- Zero-shot prompting = 构造一种能让 LLM **泛化（generalize）** 的提示：不举例子，只给**一组准则/规则**。
- 泛化能力本身就嵌在 LLM 里，zero-shot 只是把它"勾"出来。
- 这个技巧很微妙但很强：**LLM 的内部知识可以被挪用到别的任务上**（尤其是替代传统语言分类模型——情感/情绪分类器）。

**Listing 10.5 zero-shot-prompting flow（p447，输出片段）**

```
{
       "evaluation_score": 1,     #1
       "expected": "neutral",
       "predicted": "neutral",
       "statement": "I think the vacation is okay. "     #2
   }
#1 Shows a perfect evaluation score of 1.0
#2 The statement we're asking the LLM to classify
```

**Listing 10.6 zero_shot.jinja2（p448）**

```
system:
Classify the text into neutral, negative or positive.
Return on the result and nothing else.     #1
user:
{{statement}}     #2
#1 Provides essential guidance on performing the classification
#2 The statement of text to classify
```

> [!note] 本节最反直觉的一点（p448）
> 这个 prompt **通篇没出现 "sentiment"（情感）这个词**，但 LLM 完全理解了意图。这说明规则里的 `neutral, negative or positive` 三个标签本身就足以激活 LLM 内部的情感分类概念。**不需要命名任务，只需要给出输出空间。**

> [!warning] 原文笔误（如实标注，p447）：Listing 10.5 的 `Outputs` 段写的是 `predicted: -> output.few_shot`
> 在 zero-shot flow 里并不存在名为 `few_shot` 的节点，应为 `output.zero_shot`。这是从 10.1.2 复制粘贴时遗留的错误，不影响理解但按规范如实标注。

**三种 direct 技术横向对比（自制）**

| 技术 | prompt 里给什么 | 依赖什么 | 典型用途 | 本节得分 |
|---|---|---|---|---|
| Question-answer | context + 规则 | 外部上下文 | 基于文档的问答（RAG 提示层） | 0.9567 |
| Few-shot | 2-3 个示例 + persona | 模式模仿 | 改写行为、定义新词、格式约束 | 0.9066 |
| Zero-shot | 只给规则/标签 | LLM 内部泛化 | 分类（情感、意图），替代分类模型 | 1.0 |

### 10.2 Reasoning in prompt engineering（p448）

**核心要点（p448）**
- LLM 是作为 **chat completion 模型**被开发出来的：喂进文本，产出"补全这段请求"的回复。
- LLM **从来没有被训练去推理、规划、思考，也不拥有 thoughts**。
- 但正如上一节所示，LLM 可以被提示去"抽取其泛化能力"，被推到初始设计边界之外。
- 关键点：**训练语料里包含了关于推理、规划、思考的理解**，所以"通过扩展"，LLM 理解什么是推理，因而能够**运用推理这个概念**。

**REASONING AND PLANNING 边栏（p449）**

| 概念 | 定义 | 关键区分 |
|---|---|---|
| **Reasoning（推理）** | 智力体（人工或自然）理解"思考过程 / 把问题想一遍"的能力；能理解**行动会带来结果**，并据此从一组行动中挑出能解决任务的那个 | 关注"**选哪个动作**" |
| **Planning（规划）** | 智力体推理出**行动/任务的顺序**并施加正确**参数**以达成目标的能力；规划的深度取决于问题的范围 | 关注"**按什么顺序、带什么参数**" |

> 一个智力体可能组合**多个层级的规划**：strategic（战略）→ tactical（战术）→ operational（作战）→ contingent（应急）。

**为什么选"时间旅行"题做 benchmark（p449）**
- 评估推理能力时，通常让 LLM 去解**它本来不是为解决而设计的难题**：逻辑、数学、应用题。
- 本书统一使用**时间旅行**题材——既贴合第 1 章以来的主题，又能制造"看起来简单、实则极易算错"的陷阱。

> [!info] 建议复习原书图表：第 450 页 - 图 10.3（我们打算用 LLM 求解的复杂时间旅行问题）
> 核心结论：作者明说——**"LLM 答错的地方可能会让你吃惊"**。这句铺垫指向一个事实：LLM 错的不一定是"算术"，常常是**对题意的建模**（例如把"跳跃后时间是否继续流逝"搞错）。

#### 10.2.1 Chain of thought prompting（p451）

**核心要点**
- [[思维链]] CoT = 用 **one-shot 或 few-shot 示例**，在示例里**描述达成目标的推理与步骤**。
- 通过"演示推理过程"，LLM 可以把这个原则**泛化**到同类的其他问题上。
- 再次强调：**LLM 不是被训练来推理的，是提示工程把它"诱导"成会推理的样子**。

**流程结构（图 10.4，p452）**：只有两个 LLM block——
1. `cot`：用 CoT prompt 解复杂问题；
2. `evaluate_answer`：评估答案。

> [!info] 建议复习原书图表：第 452 页 - 图 10.4（CoT 的 flow）
> 核心结论：CoT flow 只有**两个 LLM block**，没有 Embedding、没有 Python——因为它的评估方式是**让 LLM 自己打分**（`evaluate_answer.jinja2`），而不是向量相似度。这是与 10.1 三种 flow 最重要的结构差异。

**Listing 10.7 chain-of-thought-prompting flow（p453，输出片段）**

```
{
    "evaluation_score": "0.5",     #1
    "expected": "After the final jump, Max finds himself
in the year 1980 and he is 75 years old.",     #2
    "predicted": " Max starts in the year 2300 and
travels backward in 40-year increments, spending 5 years
in each period. The journeys will be as follows:
\n\n- From 2300 to 2260: Max is 25 + 5 = 30 years old.
\n- From 2260 to 2220: Max is 30 + 5 = 35 years old.
\n- From 2220 to 2180: Max is 35 + 5 = 40 years old.
\n- From 2180 to 2140: Max is 40 + 5 = 45 years old.
\n- From 2140 to 2100: Max is 45 + 5 = 50 years old.
\n- From 2100 to 2060: Max is 50 + 5 = 55 years old.
\n- From 2060 to 2020: Max is 55 + 5 = 60 years old.
\n- From 2020 to 1980: Max is 60 + 5 = 65 years old.
\n- From 1980 to 1940: Max is 65 + 5 = 70 years old.
\n- From 1940 to 1900: Max is 70 + 5"     #3
}
#1 The evaluated score for the given solution
#2 The expected answer for the problem
#3 The predicted answer shows the reasoning steps and output.
```

> [!warning] 动手建议（p454）：**先自己解一遍再跑 flow**
> 作者明确要求"Dig into the inputs and check the problem statement; try to evaluate the problem yourself"。原因：只有你自己算过，才能判断 LLM 错在哪一步——**否则你只会看到一个 0.5 分，学不到任何东西**。

**Listing 10.8 cot.jinja2（p455，节选结构）**

```
system:
"In a time travel movie, Sarah travels back in time to
prevent a historic event from happening. She arrives
2 days before the event. After spending a day preparing,
she attempts to change the event but realizes she has
actually arrived 2 years early, not 2 days. She then
decides to wait and live in the past until the event's
original date. How many days does Sarah spend in the past
before the day of the event?"     #1
Chain of Thought:     #2
    Initial Assumption: Sarah thinks she has arrived 2 days before the event.
    Time Spent on Preparation: 1 day spent preparing.
    Realization of Error: Sarah realizes she's actually 2 years early.
    Conversion of Years to Days:
2 years = 2 × 365 = 730 days (assuming non-leap years).
    Adjust for the Day Spent Preparing: 730 - 1 = 729 days.
    Conclusion: Sarah spends 729 days in the past before the day of the event.
"In a sci-fi film, Alex is a time traveler who decides
to go back in time to witness a famous historical battle
that took place 100 years ago, which lasted for 10 days.
He arrives three days before the battle starts. However,
after spending six days in the past, he jumps forward in
time by 50 years and stays there for 20 days. Then, he
travels back to witness the end of the battle. How many
days does Alex spend in the past before he sees the end of
 the battle?"     #3
Chain of Thought:     #4
    Initial Travel: Alex arrives three days before the battle starts.
    Time Spent Before Time Jump: Alex spends six days in the past.
The battle has started and has been going on for 3 days (since he
arrived 3 days early and has now spent 6 days, 3 + 3 = 6).
    First Time Jump: Alex jumps 50 years forward and stays for 20 days.
 This adds 20 days to the 6 days he's already spent in the past
(6 + 20 = 26).
    Return to the Battle: When Alex returns, he arrives back on the same
day he left (as per time travel logic). The battle has been going on for
3 days now.
    Waiting for the Battle to End: The battle lasts 10 days. Since he's
already witnessed 3 days of it, he needs to wait for 7 more days.
    Conclusion: Alex spends a total of 3 (initial wait) + 3 (before the
first jump) + 20 (50 years ago) + 7 (after returning) = 33 days in the
past before he sees the end of the battle.
Think step by step but only show the final answer to the statement.
user:
{{statement}}     #5
#1 A few example problem statements
#2 The solution to the problem statement, output as a sequence of reasoning steps
#3 A few example problem statements
#4 The solution to the problem statement, output as a sequence of reasoning steps
#5 The problem statement the LLM is directed to solve
```

> [!warning] 原文示例答案本身有问题（如实标注，p455）
> Listing 10.8 里 Alex 题的示范 CoT 得出结论 **33 天**；而 Listing 10.7 中 Max 题的 expected 是"1980 年、75 岁"，模型自己却算到 65 岁就停在第 10 跳；第 11 章（p501）作者又说 Alex 题的正解是 **27**（或按另一种假设为 26）。**同一道题在书中出现了 33 / 29 / 27 / 26 / 13 等多个不同答案**，且 CoT 示例给的 33 与后文认可的正解并不一致。这属于原书未统一的矛盾，如实标注，不要把它当作可复用的标准答案。

**Listing 10.9 evaluate_answer.jinja2（p456）**

```
system:
Please confirm that expected and predicted results are
the same for the given problem.     #1
Return a score from 0 to 1 where 1 is a perfect match and 0 is no match.
Please just return the score and not the explanation.     #2
user:
Problem: {{problem}}     #3
Expected result: {{expected}}     #4
Predicted result: {{predicted}}     #5
#1 The rules for evaluating the solution
#2 Direction to only return the score and nothing else
#3 The initial problem statement
#4 The expected or grounded answer
#5 The output from the CoT prompt earlier
```

> [!note] evaluate_answer 是 zero-shot 评估；改成 few-shot 只是一步之遥
> 作者明说：如果给这个 prompt **补上"示例 + 分数"，它就变成了 few-shot 分类**。也就是说，第 10.1 的三种技术与这里的评估器是**可以自由组合**的——评估器本身也是一段 prompt，同样要被工程化。

> [!warning] 本节暴露的工程问题（p456）
> CoT 让模型**输出了完整推理步骤**，导致评估步骤"可能被搞糊涂"（作者在原文用词 *may get confusing*）。作者给的改进方向很实用：**要求 LLM 把最终答案收敛成一句独立陈述**。这一改动在 10.2.2 里立刻被采纳（`Please finalize your answer in a single statement.`）。

#### 10.2.2 Zero-shot CoT prompting（p457）

**核心要点**
- CoT 的代价：**针对某一类问题，构造示例非常贵**（要人写、要占位 token）。
- 因此有类似技术**不使用示例**，因而**更可泛化**——本节考察的就是一个"能诱发推理的简单短语"。
- 效果不如完整 CoT，但**便宜得多**。

**Listing 10.10 zero-shot-CoT-prompting flow（p458，输出片段）**

```
   {
       "evaluation_score": "1",     #1
       "expected": "After the final jump,
          Max finds himself in the year 1980 and
   he is 75 years old.",     #2
       "predicted": "Max starts in…
          Therefore, after the final jump,
          Max is 75 years old and in the year 1980.",     #3
       "statement": "In a complex time travel …"     #4
   }
#1 The final evaluation score
#2 The expected answer
#3 The predicted answer (the steps have been omitted showing the final answer)
#4 The initial problem statement
```

> 作者明确写道：**"This exercise example performs better than the previous example on the same problem."** —— 同样的 Max 题，完整 CoT 只得 0.5，zero-shot CoT 拿到 **1**。

**Listing 10.11 cot.jinja2（p459）——全章最值得背下来的 prompt**

```
system:
You are an expert in solving time travel problems.
You are given a time travel problem and you have to solve it.
Let's think step by step.     #1
Please finalize your answer in a single statement.     #2
user:
{{statement}}     #3
#1 A magic line that formulates reasoning from the LLM
#2 Asks the LLM to provide a final statement of the answer
#3 The problem statement the LLM is asked to solve
```

> [!tip] 两句"咒语"的分工
> - `Let's think step by step.` —— **开推理**：触发 LLM 去考虑内部上下文、展示 reasoning，从而把问题分步拆开。原文称之为 *A magic line*。
> - `Please finalize your answer in a single statement.` —— **收输出**：把长推理压缩成一句可评估的结论（直接修复 10.2.1 暴露的评估困惑）。
> 这两句经常**成对出现**：一句负责"想开"，一句负责"收口"。

> [!note] 类似的措辞同样有效
> 凡是要求 LLM **think about the steps** 或 **respond in steps** 的说法，都能抽出推理行为。所以不必死记这一句英文，理解其作用机制（激活分步推理 + 约束输出形态）即可迁移。

#### 10.2.3 Step by step with prompt chaining（p459）

**核心要点**
- Prompt chaining = 把"逐步思考"扩展成**一串强制分步求解的 prompt**。
- 与 CoT 的差别：CoT 是**一个 prompt 内部**示范步骤；prompt chaining 是**多个 prompt 串联**，每个节点只做一件事。

**流程结构（图 10.5，p461）**：把求解方法拆成三条链。

**Listing 10.12 prompt-chaining flow（p461，结构 + 输出）**

```
   Inputs:
        statement  : the statement problem to be solved
   LLM: decompose_steps (the prompt used to decompose the problem)
        inputs:
               statement: -> input.statement     #1
        outputs: the breakdown of steps to solve the problem
   LLM: calculate_steps (the prompt used to calculate the steps)
        inputs:
               statement: -> input.statement
               decompose_steps: -> output.decompose_steps     #2
               outputs: the calculation for each step
   LLM: calculate_solution (attempts to solve the problem)
        inputs:
               statement: -> input.statement
               decompose_steps: -> output.decompose_steps
               calculate_steps: -> output.calculate_steps     #3
         outputs: the final solution statement
   Outputs:
        statement: -> input.statement
        decompose_steps: -> output.decompose_steps
        calculate_steps: -> output.calculate_steps
        calculate_solution: -> output.calculate_solution
   ### Example Output
{
    "calculate_steps": "1. The days spent by Alex",
    "decompose_steps": "To figure out the …",
    "solution": "Alex spends 13 days in the
           past before the end of the battle.",     #4
    "statement": "In a sci-fi film, Alex …"
}
#1 Start of the chain of prompts
#2 Output from the previous step injected into this step
#3 Output from two previous steps injected into this step
#4 The final solution statement, although wrong, is closer.
```

> [!info] 建议复习原书图表：第 461 页 - 图 10.5（prompt chaining 的 flow）
> 核心结论：链的每一环都把**上一环的输出当作下一环的输入**，因此推理过程被"强制外显"成三个阶段。代价是**冗长**（原文用词 *overly verbose*）。

**三个 prompt（Listings 10.13–10.15，p462-463）**

**Listing 10.13 decompose_steps.jinja2（p462）**

```
system:
You are a problem solving AI assistant.
Your job is to break the users problem down into smaller steps and list
the steps in the order you would solve them.
Think step by step, not in generalities.
Do not attempt to solve the problem, just list the steps. #1
user:
{{statement}}     #2
#1 Forces the LLM to list only the steps and nothing else
#2 The initial problem statement
```

**Listing 10.14 calculate_steps.jinja2（p462）**

```
system:
You are a problem solving AI assistant.
You will be given a list of steps that solve a problem.
Your job is to calculate the output for each of the steps in order.
Do not attempt to solve the whole problem,
just list output for each of the steps.     #1
Think step by step.     #2
user:
{{statement}}
{{steps}}     #3
#1 Requests that the LLM not solve the whole problem, just the steps
#2 Uses the magic statement to extract reasoning
#3 Injects the steps produced by the decompose_steps step
```

**Listing 10.15 calculate_solution.jinja2（p463）**

```
system:
You are a problem solving AI assistant.
You will be given a list of steps and the calculated output for each step.
Use the calculated output from each step to determine the final
solution to the problem.
Provide only the final solution to the problem in a
single concise sentence. Do not include any steps
in your answer.     #1
user:
{{statement}}
{{steps}}     #2
{{calculated}}     #3
#1 Requests that the LLM output the final answer and not any steps
#2 The decomposed steps
#3 The calculated steps
```

> [!note] 三条链的设计套路（可复用模板）
> 1. **分解**：只列步骤，禁止求解（`Do not attempt to solve the problem, just list the steps.`）。
> 2. **逐条计算**：只算每步的值，禁止给总答案（`Do not attempt to solve the whole problem`）。
> 3. **汇总**：只给最终一句，禁止带步骤（`Do not include any steps in your answer.`）。
> 每一步都用**否定式指令**把 LLM 关在笼子里。这是提示工程里"**用禁令划边界**"的典型写法，比正面描述更可靠。

> [!warning] 本节的诚实结论（p463）
> 这个 flow **没有做任何评估打分**；即便如此能看出 LLM 的全部推理工作，**答案仍然不对**（Alex 题算出 13 天）。作者接着说：这不代表技术没价值，它对**某些复杂问题**确实解得好——但**我们要找的是能稳定求解的方法**。这句是 10.3 的引线。

> [!question] 自测（10.2）
> 1. Reasoning 与 Planning 的定义差别是什么？分别对应"选动作"还是"定顺序+参数"？
> 2. 为什么作者说 LLM"不是被训练来推理的，却能够推理"？
> 3. CoT 的评估方式与 10.1 三种 flow 有什么结构差异（有没有 Embedding/Python block）？
> 4. `Let's think step by step.` 与 `Please finalize your answer in a single statement.` 分别解决什么问题？
> 5. 同样的 Max 题，完整 CoT 得 0.5、zero-shot CoT 得 1，这说明什么？
> 6. prompt chaining 的三个节点各做什么？每个节点用了哪条否定式禁令？

#### 10.3 Employing evaluation for consistent solutions（p463）

**核心要点（p463）**
- 上一节的教训：**即便推理得最好的 plan，也不一定推出正确解**。
- 更现实的困境：**我们常常并没有标准答案**，无法直接确认解对不对。
- 所以：**必须引入某种形式的 evaluation，来判断一个解的效力（efficacy）**。

> [!info] 建议复习原书图表：第 464 页 - 图 10.6（各种提示工程策略在"让 LLM 推理与规划"上的对比）
> 核心结论：图的左侧两项已讲完——**zero-shot direct prompting** 与 **CoT prompting**；本节要补的是右侧两项——**self-consistency（配 CoT）** 与 **ToT**。演进方向是"**从单次求解 → 多次采样求一致 → 树形搜索并逐层评估**"。

> [!abstract] 10.3 的内部逻辑
> 理由链很短但很硬：单一推理不可靠 → 那就**多生成几份再挑**（self-consistency）→ 但"最常出现的"不等于"最好的" → 那就**边生成边评估、剪掉坏枝**（ToT）。

##### 10.3.1 Evaluating self-consistency prompting（p465）

**核心要点**
- **一致性 ≠ 只是把 temperature 调低**。恰恰相反：我们常常**希望用高 temperature**，以便更好地评估一个 plan 的**所有变体**；通过评估多个不同 plan，才能对解的"整体价值"有更好的感觉。
- Self-consistency prompting = 对同一问题**生成多个 plan/解** → 对这些 plan 做评估 → **接受出现频率最高 / 最一致的那个**。
- 直观例子：生成 3 个 plan，其中 2 个相似、第 3 个不同 → self-consistency 判定前两个为更一致的答案。

> [!warning] 反直觉点：self-consistency 需要**高** temperature
> 很多人以为"要一致就调低 temperature"。作者明确否定：低 temperature 只是让**单次输出**更确定；而 self-consistency 要的是**先充分采样变体、再投票**。采样阶段的多样性正是信号来源。

**流程（图 10.7，p466）**：左侧是 prompt 生成 flow（简单），右侧是 self-consistency 评估 flow。

> [!info] 建议复习原书图表：第 466 页 - 图 10.7（self-consistency 的生成 flow 与评估 flow 并排）
> 核心结论：生成与评估被拆成**两个独立 flow**——这是 prompt flow 的一个硬性约束造成的（见下）。

**关键工程约束：DAG 不能循环（p466-467）**
- prompt flow 用 **DAG（有向无环图）** 执行 flow 逻辑。DAG 很适合表达与执行 flow，**但 acyclic 意味着不能重复、不能执行循环**。
- 变通办法：**用 batch processing 模拟循环/重复**。
- 对应到图 10.6：self-consistency 本应"把输入处理 3 次再收集结果"；书里改成——**用批处理生成多份输出，再由评估 flow 聚合结果并选出最佳答案**。

**Listing 10.16 self-consistency-prompting/cot.jinja2（p467，节选）**

```
system:
"In a time travel movie, Sarah travels back… "     #1
Chain of Thought:
    Initial Assumption: …     #2
    Conclusion: Sarah spends 729 days in the past before the day of the event.
"In a complex time travel movie plot, Max, a 25 year old…"     #3
Chain of Thought:
    Starting Point: Max starts …     #4
    Conclusion: After the final jump,
Max finds himself in the year 1980 and he is 75 years old.
Think step by step,
 but only show the final answer to the statement.     #5
user:
{{statement}}
#1 The Sarah time travel problem
#2 Sample CoT, cut for brevity
#3 The Max time travel problem
#4 Sample CoT, cut for brevity
#5 Final guide and statement to constrain output
```

> [!note] self-consistency 的 prompt 本身还是 few-shot CoT
> 也就是说：**self-consistency 不是一种新的 prompt 写法，而是一种"外层的采样 + 投票机制"**。里面的 prompt 就是 10.2.1 的 CoT（两个示例：Sarah + Max）。理解这一点，才能把它套到任何 prompt 上。

**批量运行步骤（图 10.8，p468-469）**
1. 点击 **Batch Run**（烧杯图标）。
2. 选择 **JSON Lines (JSONL)** 输入。
3. 选择 **`statements.jsonl`**。
4. 点击 **Run** 链接。

> [!tip] TIP（p469）：若需复习批量运行流程，回看第 9 章（那里讲得更详细）。

**Listing 10.17 self-consistency-prompting batch execution output（p470）**

```
{
    "name": "self-consistency-prompting_default_20240203_100322_912000",
    "created_on": "2024-02-03T10:22:30.028558",
    "status": "Completed",
    "display_name": "self-consistency-prompting_variant_0_202402031022",
    "description": null,
    "tags": null,
    "properties": {
        "flow_path": "…prompt_flow/self-consistency-prompting",     #1
        "output_path": "…/.promptflow/.runs/self-
consistency-prompting_default_20240203_100322_912000",     #2
        "system_metrics": {
            "total_tokens": 4649,
            "prompt_tokens": 3635,
            "completion_tokens": 1014,
            "duration": 30.033773
        }
    },
    "flow_name": "self-consistency-prompting",
    "data": "…/prompt_flow/self-consistency-prompting/
statements.jsonl",     #3
    "output": "…/.promptflow/.runs/self-consistency-
prompting_default_20240203_100322_912000/flow_outputs"
}
#1 The path where the flow was executed from
#2 The folder containing the outputs of the flow (note this path)
#3 The data used to run the flow in batch
```

**关键实验设定（p470）**：`statements.jsonl` 里放了 **5 条完全相同的 Alex 时间旅行题**。用完全相同的条目，就能**模拟"同一个 prompt 被执行 5 次"**——这是在 DAG 里绕开循环的标准技巧。

**真实 token 账（p470，可复用的成本参照）**

| 指标 | 值 |
|---|---|
| total_tokens | 4649 |
| prompt_tokens | 3635 |
| completion_tokens | 1014 |
| duration | 30.033773 秒 |

> 5 次运行的推理成本：约 **4649 token / 30 秒**。记住这个量级，才能理解 10.3.2 里 ToT 的"最多 27 次调用"意味着什么。

**评估 flow（p470-471）**
- 打开 `self-consistency-evaluation/flow.dag.yaml`：该 flow **嵌入 predicted answer**，然后用**聚合**找出最一致的答案。
- 评估 flow 也要**批量运行**：选 **Existing Run** 作为 flow 输入，并挑刚才那次（top 或 last）run。
- 结果同样用 **Ctrl + 点击 output 链接**在新 VS Code 窗口打开。

**Listing 10.18 consistency.py（p471）——本节的算法核心**

```python
from promptflow import tool
from typing import List
import numpy as np
from scipy.spatial.distance import cosine
@tool
def consistency(texts: List[str],
                embeddings: List[List[float]]) -> str:
    if len(embeddings) != len(texts):
        raise ValueError("The number of embeddings
       must match the number of texts.")
    mean_embedding = np.mean(embeddings, axis=0)     #1
    similarities = [1 - cosine(embedding, mean_embedding)
                for embedding in embeddings]     #2
    most_similar_index = np.argmax(similarities)     #3
    from promptflow import log_metric
    log_metric(key="highest_ranked_output", value=texts[most_similar_index])     #4
    return texts[most_similar_index]     #5
#1 Calculates the mean of all the embeddings
#2 Calculates cosine similarity for each pair of embeddings
#3 Finds the index of the most similar answer
#4 Logs the output as a metric
#5 Returns the text for the most similar answer
```

**算法拆解（四步）**
1. 求所有 embedding 的**均值向量** `mean_embedding`（这一步等价于求"答案分布的中心"）。
2. 对每个 embedding 计算它与均值的 **cosine similarity**（`1 - cosine` 把距离转成相似度）。
3. 取相似度最大的下标 `np.argmax`。
4. `log_metric` 记录为 metric，并返回对应原文。

> [!note] 这里的"一致"是**向量意义上的中心**，不是字面投票
> 注意：它不是统计"哪个字符串出现次数最多"，而是**找离所有答案质心最近的那一个**。这比字面投票更宽容——两条措辞不同但语义相同的答案会被判为一致。这是 [[嵌入]] 在评估环节的典型用法。

> [!info] 建议复习原书图表：第 472 页 - 图 10.9（VS Code 打开批量运行输出文件夹，`metrics.json` 与被选出的最相似答案）
> 核心结论：选出的答案就写在 `metrics.json` 的 `highest_ranked_output` 字段里；**本节这次运行的答案仍然是错的**。

> [!warning] 作者给出的补救建议与坦白（p473）
> 可以继续多跑几批、或在批次里增加运行次数再评估。但作者接着坦白：**这个技术一般只对较简单的问题更有帮助，仍然表现出无法推理出复杂问题的解**。

> [!warning] self-consistency 的哲学缺陷（p473-474）
> *"Self-consistency uses a reflective approach to evaluate the most likely thought. However, **the most likely thing is certainly not always the best**."*
> 这句话是从 10.3.1 走向 10.3.2（ToT）的**唯一理由**：多数派未必正确，所以需要**按质量而非按频率**筛选——也就是在每一步都评估。

##### 10.3.2 Evaluating tree of thought prompting（p473）

**核心要点**
- ToT（Tree of Thought，**思维树**）如第 464 页图 10.6 所示，**结合了 self-evaluation 与 prompt chaining 两种技术**。
- 它把规划序列拆成**一串 prompt（像 chaining）**，但**在链的每一步都提供多次评估（像 self-consistency）**。
- 于是形成一棵**树**：可以按层执行并评估（**breadth-first，广度优先**），也可以自上而下（**depth-first，深度优先**）。

> [!info] 建议复习原书图表：第 474 页 - 图 10.10（ToT 上的 breadth-first vs. depth-first 执行对比）
> 核心结论：两种遍历都能走完整棵树，但受 prompt flow 的 DAG 约束，**深度优先不好实现，广度优先可以**。这是一个"工具约束决定算法选型"的真实案例。

**Flow（图 10.11，p475）**
- 打开 `tree-of-thought-evaluation/flow.dag.yaml`。
- 该 flow 表现为 **breadth-first ToT**：串联一系列 prompt，每一步要求 LLM **返回多个 plan**。
- 因为按层执行，**每一层节点的输出也都被评估**。
- 每个节点使用**一对 semantic function**：一个负责**生成**答案，一个负责**评估**答案。
- semantic function 是一个**自定义 Python flow block**，处理多输入、产生多输出。

> [!note] 为什么这里叫"semantic function"
> 这是第 6 章 **Semantic Kernel** 的概念（semantic function 即"以 prompt 为函数体"的可调用函数）。本书在此把 SK 的能力**直接嵌进 prompt flow 的一个 Python block 里**——作者明说这是"演示 SK 的 embedding 功能在 prompt flow 中的直接使用"。两个工具栈在这里合流了。

**Listing 10.19 semantic_function.py（p476-477）**

```python
@tool
def my_python_tool(
    input: str,
    input_node: int,
    history: str,
    semantic_function: str,
    evaluation_function: str,
    function_name: str,
    skill_name: str,
    max_tokens: int,
    temperature: float,
    deployment_name: str,
    connection: Union[OpenAIConnection,
                      AzureOpenAIConnection],     #1
) -> str:
    if input is None or input == "":     #2
        return ""
    kernel = sk.Kernel(log=sk.NullLogger())
    # code for setting up the kernel and LLM connection omitted
    function = kernel.create_semantic_function(
                             semantic_function,
                             function_name=function_name,
                             skill_name=skill_name,
                             max_tokens=max_tokens,
                             temperature=temperature,
                             top_p=0.5)     #3
    evaluation = kernel.create_semantic_function(
                             evaluation_function,
                             function_name="Evaluation",
                             skill_name=skill_name,
                             max_tokens=max_tokens,
                             temperature=temperature,
                             top_p=0.5)     #4
    async def main():
        query = f"{history}\n{input}"
        try:
            eval = int((await evaluation.invoke_async(query)).result)
            if eval > 25:     #5
                return await function.invoke_async(query)    #6
        except Exception as e:
            raise Exception("Evaluation failed", e)
       try:
        result = asyncio.run(main()).result
        return result
    except Exception as e:
        print(e)
        return ""
#1 Uses a union to allow for different types of LLM connections
#2 Checks to see if the input is empty or None; if so, the function
shouldn't be executed.
#3 Sets up the generation function that creates a plan
#4 Sets up the evaluation function
#5 Runs the evaluate function and determines if the input is good
enough to continue
#6 If the evaluation score is high enough, generates the next step
```

**ToT 的剪枝机制（p478，本节最重要的机制）**
1. 这个 semantic function 工具被用在树的 **experts / nodes / answer** 各类 block 中。
2. 每一步先判断**有没有文本输入**；**没有文本就直接返回、不执行**。
3. "没有文本传进来"意味着**上一个 block 评估没过**。
4. 因此在每一步之前先评估 → **ToT 会对它判定为无效的 plan 短路（short-circuit）执行**。

> [!tip] 一句话记住 ToT 与 self-consistency 的分野
> - Self-consistency：**先全部生成，再按"与质心的相似度"挑一个**（后验投票）。
> - ToT：**每生成一层就先评估一层，不合格的分支直接不再展开**（先验剪枝）。
> 前者便宜但只看频率，后者昂贵但看质量——`if eval > 25` 就是这个"质量闸门"。

**Listing 10.20 Output from tree-of-thought-evaluation flow（p478）**

```
{
    "answer_1_1": "",     #1
    "answer_1_2": "",
    "answer_1_3": "",
    "answer_2_1": "Alex spends a total of 29 days in the past before he
sees the end of the battle.",
    "answer_2_2": "",     #2
    "answer_2_3": "Alex spends a total of 29 days in the past before he
sees the end of the battle.",
    "answer_3_1": "",     #3
    "answer_3_2": "Alex spends a total of 29 days in the past before he
sees the end of the battle.",
    "answer_3_3": "Alex spends a total of 9 days in the past before he
sees the end of the battle.",
#1 Represents that the first node plans weren't valid and not executed
#2 The plan for node 2 and answer 2 failed evaluation and wasn't run.
#3 The plan for this node failed to evaluate and wasn't run.
```

**输出解读规则（p478）**
- 只有**被选中的一部分节点**真正被评估了。
- 多数被评估的节点返回了一个可能有效的答案。
- **没有输出** = 该节点本身无效，或**其父节点无效**。
- **当兄弟节点全部返回空，则父节点评估失败**。

> [!warning] ToT 的成本真相（p479）
> 作者直言：ToT 对复杂问题**有效但可能并不实用**。执行这个 flow **最多需要 27 次 LLM 调用**才能产出一个输出；实际可能只用一半，但**仍然是回答单个问题的十几次调用**。

> [!question] 自测（10.3）
> 1. 为什么作者说"一致性不止是把 temperature 调低"？self-consistency 为什么反而需要高 temperature？
> 2. prompt flow 的 DAG 为什么不能做循环？本书用什么机制模拟循环？
> 3. `statements.jsonl` 里为什么放 5 条完全相同的题目？
> 4. `consistency.py` 是怎么定义"最一致"的？它和"字面投票"有什么不同？
> 5. self-consistency 的根本缺陷是哪句话？它如何引出 ToT？
> 6. ToT 的每个节点为什么用"一对"semantic function？`eval > 25` 这个阈值起什么作用？
> 7. 为什么 prompt flow 里实现 breadth-first 容易、depth-first 难？
> 8. Listing 10.20 里空字符串代表什么？"兄弟节点全空"意味着什么？
> 9. ToT 最多要多少次 LLM 调用？作者对它实用性的评价是什么？

#### 10.4 Exercises（p479）

**Exercise 1 — Create Direct Prompting, Few-Shot Prompting, and Zero-Shot Prompting（p479）**
- **Objective**：为一个 LLM 创建**三种不同的 prompt**，用来总结一篇最近的科学文章——分别用 direct prompting、few-shot prompting、zero-shot prompting。
- **Tasks**
  - 比较三种方式生成的摘要在**有效性（effectiveness）**上的差别。
  - 比较三种方式生成的摘要在**准确性（accuracy）**上的差别。

**Exercise 2 — Craft Reasoning Prompts（p479）**
- **Objective**：设计一组 prompt，要求 LLM 解决**逻辑谜题或脑筋急转弯**。
- **Tasks**
  - 关注 **prompt 的结构**如何影响 LLM 的推理过程。
  - 关注同样的结构如何影响其答案的**正确性**。

**Exercise 3 — Evaluation Prompt Techniques（p480）**
- **Objective**：开发一个评估 prompt，让 LLM **预测一个假想实验的结果**。
- **Task**：创建一个**后续 prompt**，评估 LLM 预测的准确性，并对**其推理过程**给出反馈。

> [!note] 三个练习的设计意图
> 练习 1 覆盖 10.1（三种 direct 技术的横向比较，且第一次要求你自己衡量 effectiveness vs accuracy）；练习 2 覆盖 10.2（结构 → 推理 → 正确性）；练习 3 覆盖 10.3 **并首次引入 feedback**——正好是第 11 章的主题，形成章间衔接。

#### 本章小结（p480-481）

> - **Direct solution prompting** 是用提示引导 LLM 解决特定问题/任务的基础方法，强调**清晰的问答结构**的重要性。
> - **Few-shot prompting** 提供少量示例，引导 LLM 处理新的/未见过的内容，凸显其在**让模型适应陌生模式**上的力量。
> - **Zero-shot learning and prompting** 展示 LLM 如何从训练中泛化、在**无需显式示例**的情况下解决问题，体现其在新语境下理解与应用知识的固有能力。
> - **Chain of thought prompting** 引导 LLM 逐步走完推理过程以解决复杂问题，说明如何从模型中**引出详细推理**。
> - **Prompt chaining** 把问题拆成一系列相互构建的 prompt，展示如何把复杂求解过程**结构化成可管理的步骤**。
> - **Self-consistency** 是一种生成多个解、并通过评估选出**最一致答案**的提示技术，强调一致性对可靠结果的重要性。
> - **Tree of thought prompting** 把 self-evaluation 与 prompt chaining 结合，形成应对复杂问题的综合策略，允许**系统性地探索多条求解路径**。
> - **Advanced prompt engineering strategies**（self-consistency 配 CoT、ToT）提供提高 LLM 生成解**准确性与可靠性**的方法。

> [!question] 自测（第 10 章）
> 1. 本章三种 flow 的评估方式分别是什么？（Embedding 相似度 / LLM 打分 / 不评估）
> 2. 为什么 zero-shot CoT 只加一句 `Let's think step by step.` 就能触发推理？
> 3. 完整 CoT 得 0.5、zero-shot CoT 得 1——你能解释这个反差吗？
> 4. 本章所有技术在 Alex 时间旅行题上的最终表现如何？作者是怎么处理的？
> 5. "最可能的（most likely）不等于最好的（best）"——这句话在书中用来指什么？
> 6. 图 10.6 里四种策略的演进逻辑是什么？各自的成本趋势如何？
> 7. 如果要给一个成本敏感的生产系统选技术，你会怎么排优先级？
> 8. 为什么第 11 章必须引入 feedback？本章留下了什么问题没解决？

---

## 第 11 章 Agent planning and feedback（p482）

> [!tip] 本章是全书的收官章
> 第 10 章解决了"让 LLM 会推理"，本章解决"让 agent **会规划**"，并补上最后一个组件 **feedback**。读完本章，第 1 章列出的 agent 六大组件（profile、actions、knowledge/memory、reasoning、evaluation、planning/feedback）就全部落地了。

**本章覆盖（p482）**
- 为一个 LLM 做规划，并把它实现进 agents 与 assistants。
- 通过自定义 actions 使用 OpenAI Assistants 平台。
- 在 LLM 上实现/测试一个通用 planner。
- 在先进模型中使用 feedback 机制。
- 在构建 agentic 系统时综合运用 planning、reasoning、evaluation 与 feedback。

> [!abstract] 本章主线：规划是 agent 与 chatbot 的分水岭
> 1. **11.1**：不会规划的 agent 只是 chatbot。用 Nexus 实证——**裸 LLM + 三个 action，遇到 sequential 目标立刻卡死**。
> 2. **11.2**：OpenAI Assistants / Claude 内置 sequential planning，同样的目标一步跑通，甚至能**完成没有对应 tool 的子任务**（自己总结）。
> 3. **11.3**：自己写一个 sequential planner 其实不难——一个 few-shot JSON planner prompt + `create_plan` + `execute_plan` 两个函数即可。
> 4. **11.4**：o1-preview（Strawberry）把 reasoning/planning/evaluation/feedback 直接做进模型；但**即使它也会算错**——引出"如何从 LLM 引出 feedback"。
> 5. **11.5**：四张决策表（表 11.1-11.4），逐个组件回答"**在什么应用里、在哪实现、什么时机、如何配置**"。
> 6. **贯穿全章的暗线**：external/prompt planning 会**绕过 feedback 迭代回路**；而模型内建 planning 则把这条回路收进 LLM 内部——这是架构选型的真正分歧点。

### 11.1 Planning: The essential tool for all agents/assistants（p482）

**核心论断（p482）**
- **不会规划、只会跟随简单交互的 agent 和 assistant，不过是 chatbot**。
- 全书的目标从来不是造 bot，而是造**自主思考的 agent**：**接受一个目标 → 想出怎么解 → 带着结果回来**。

> [!info] 建议复习原书图表：第 483 页 - 图 11.1（agent 规划流程）
> 核心结论：图 11.1 在第 1 章出现过，此处细化——**用户提交 goal → agent 构造 plan → 执行 plan → 返回结果**。四个环节里，"构造 plan"是本章唯一新增的，也正是 agent 与 chatbot 的分界。

> 你可能已经在 ChatGPT / GPTs / Claude 上遇到过"会规划的 assistant"却没察觉。**Planning 正在变得无处不在**，并已被内建进多数商业平台，目的是让模型显得更聪明、更能干。

**实验环境（p484）**
- 用 **Nexus**（第 7 章）演示裸 LLM 无法独立规划；安装/配置/运行见第 7 章。
- 启动 **Gradio** 界面：

**Listing 11.1 Running Nexus with the Gradio interface（p484）**

```
nexus run gradio
```

> [!note] Gradio 是什么
> Gradio 是一个**为演示 Python 机器学习项目而生的优秀 Web 界面工具**。本书选它做 Nexus 的演示界面，因为它能用极少代码把 agent 暴露成可交互网页。

**引擎选择的三条硬约束（p484）**

| 引擎 | 能否用于本练习 | 原因 |
|---|---|---|
| OpenAI / Azure / Groq | 可以 | 支持 action/tool use |
| **LM Studio** | **不可以**（除非模型/服务器支持 tool/action use） | 本地模型通常不支持工具调用 |
| **Anthropic Claude** | **本练习刻意避开** | Claude **支持 internal planning**，会掩盖"裸 LLM 不会规划"的对照效果 |

> [!warning] 这个约束本身就是知识点
> 做对照实验时，**要避开那些自带规划能力的模型**，否则实验组与对照组没有差异。这是实验设计的基本功，也是作者明确写出来的理由（*"so for the purposes of this exercise, avoid using this model"*）。

**给 agent 配 action 的四条原则（p485-486）**
> 一般最好**只提供 agent 完成其目标所必需的 actions**，理由如下：

1. **更多的 action 会让 agent 困惑**——它要花力气决定用哪个、甚至怎么解这个目标。
2. **API 对可提交的 tool 数量有上限**；在写作本书时，**撞上这个上限相当容易**。
3. **agent 可能以你没打算的方式使用你的 actions**——除非那正是你的目标。但要当心：**actions 是有后果的**。
4. **必须考虑安全**：LLM 不会接管世界，但它们**会犯错、而且会很快跑偏**。记住，这些 agent 是**独立运行**的，并且**可能执行任何 action**。

> [!warning] 原文 WARNING（p486）：作者的实战血泪
> *"在写这本书、与 agent 一起工作数百小时的过程中，我遇到过好几起 agent 带着 actions 跑偏（going rogue）的情况：从下载文件，到在并非本意时编写并执行代码，到不停地在工具之间反复迭代，甚至**删除了它们本不该删的文件**。看一个 agent 用 actions 涌现出新行为很有趣，但事情可能很快失控。"*
> 这是全书最有价值的安全提示之一：**给 agent 的 action 集合，本质上就是给它的权限集合**。

**Listing 11.2 Demonstrating planning: The goal（p486）**

```
Search Wikipedia for pages on {topic} and download each page and save it to a file called Wikipedia_{topic}.txt
```

**该目标要用到三个 action**

| Action | 作用 |
|---|---|
| `search_wikipedia(topic)` | 搜索 Wikipedia，返回给定搜索词的 **page IDs** |
| `get_wikipedia_page(page_id)` | 根据 page ID **下载页面内容** |
| `save_file` | 把内容**保存到文件** |

> [!note] 这个目标是精心构造的**顺序依赖**链
> `search → get → save`：后一步的输入**严格依赖前一步的输出**。这正是"parallel action"解决不了、必须靠 planning 的场景。选例的巧思在此。

**操作步骤（p486-488）**
1. 在 agent 上设置这三个 action（图 11.3）。
2. 确认 **Planner 设为 `None`**（本章稍后才启用 planner）。
3. **无需点 Save**——Nexus 界面**自动保存** agent 的改动。
4. 输入填充了 topic 的 goal，例如：

```
Search Wikipedia for pages on Calgary and download each page and save it to a file called Wikipedia_Calgary.txt.
```

5. 点击 **Create New Thread** 新建会话，等待 agent 响应。

> [!info] 建议复习原书图表：第 488 页 - 图 11.4（让 agent/LLM 完成该目标的结果）
> 核心结论：agent **只执行了搜索这一步**就停住了，无法继续后续步骤。原因见第 5 章：**OpenAI、Groq、Azure OpenAI 都只支持 parallel actions，不支持 sequential 或 planned actions**。

**结论（p488-489）**
- 如果你提交的目标只包含**多个并行任务/action**，LLM 能答得相当好。
- 但如果 action 是 **sequential**（一步依赖另一步），它就会失败。
- 复习定义：**parallel actions = 可以彼此并行运行的独立动作**。
- **Anthropic Claude** 与 **OpenAI Assistants** 支持 **sequential action planning**——可以用顺序 plan 调用这些模型，模型会执行并返回结果。

> [!question] 自测（11.1）
> 1. "不会规划的 agent 只是 chatbot"——这句话的论据是什么？
> 2. 为什么本练习刻意避开 Claude、也通常不能用 LM Studio？
> 3. 给 agent 只配必要 action 的四条理由分别是什么？
> 4. `search → get → save` 为什么是顺序依赖而不是并行？
> 5. 哪些平台支持 sequential action planning？

### 11.2 Understanding the sequential planning process（p489）

**核心要点（p489-490）**
- 用 **OpenAI assistant** 来解同一个目标（有 Anthropic/Claude 凭证并配置好引擎的话，也可以试）。
- 图 11.5 展示**顺序执行（planning）与迭代执行（iteration）的差别**。
- 如果你用过 **GPTs、assistants 或 Claude Sonnet 3.5**，你大概率已经体验过这种差别——这些先进工具**已经通过 prompt annotations、advanced training 或两者结合**把 planning 内建进去了。
- 随着 LLM 与 chat 服务演进，**多数模型很可能都会原生支持某种形式的 planning 与 tool use**；但在写作本书时，**包括 GPT-4o 在内的大多数模型只支持 action/tool use**。

> [!info] 建议复习原书图表：第 490 页 - 图 11.5（迭代执行 vs. 规划执行）
> 核心结论：迭代式是"做一步看一步、由外层驱动"；规划式是"**先生成完整步骤序列，再按序执行**"。图 11.5 是理解本章全部实验的钥匙。

**实验：GPT Assistants Playground（p490-491）**
- 打开 GPT Assistants Playground（搭建指南见第 6 章）。
- 新建一个 assistant，分配三个 action：`search_wikipedia`、`get_wikipedia_page`、`save_file`。
- 输入同一个 goal。

> [!info] 建议复习原书图表：第 491 页 - 图 11.6（assistant 处理目标并输出结果）
> 核心结论：assistant **在后台完成了所有任务**，并直接返回用户最终请求的输出，达成了目标。

**加码测试（p492，本节省略不得的关键一段）**
- 为了证明 OpenAI Assistant planner 的效果，作者往 goal 里**额外加了一个任务：总结每一页**。
- 这个插入的任务**并没有对应的 function/tool**。
- 但 assistant **足够聪明地动用了自己的总结能力**来完成它。
- 输出可打开 `[root folder]assistants_working_folder/Wikipedia_{topic}.txt` 查看。

> [!note] "没有 tool 也能完成子任务"是内建 planner 的真正优势
> 外部 planner 只能调度你在 `[AVAILABLE FUNCTIONS]` 里列出的函数；而**模型内建的 planner 可以把 LLM 自身的能力当作一个隐式 action** 编进计划里。这是 11.3 的自制 planner 做不到的，也是 11.3 末尾作者承认 external planning 有局限的伏笔。

### 11.3 Building a sequential planner（p492）

**核心要点（p492）**
- [[LangChain]] 与 **Semantic Kernel** 这类 LLM 工具已有**许多使用各种策略的 planners**。
- 但**自己写一个 planner 相当容易**；而且 **Nexus 支持 plugin 风格的接口**，允许你接入 LangChain / SK 的 planner，或你自己的衍生品。
- Planner 听起来复杂，但通过**融入 planning 与 reasoning 的提示工程策略**就能轻松实现——第 10 章刚练过这些技能。

**Listing 11.3 basic_nexus_planner.py（p493-494）**

```
You are a planner for Nexus.     #1
Your job is to create a properly formatted JSON plan step by step, to
satisfy the goal given.
Create a list of subtasks based off the [GOAL] provided.
Each subtask must be from within the [AVAILABLE FUNCTIONS] list. Do not
use any functions that are not in the list.
Base your decisions on which functions to use from the description and the
name of the function.
Sometimes, a function may take arguments. Provide them if necessary.
The plan should be as short as possible.
You will also be given a list of corrective, suggestive and epistemic
feedback from previous plans to help you make your decision.
For example:
[SPECIAL FUNCTIONS]     #2
for-each- prefix
description: execute a function for each item in a list
args:
- function: the function to execute
- list: the list of items to iterate over
- index: the arg name for the current item in the list
[AVAILABLE FUNCTIONS]
GetJokeTopics
description: Get a list ([str]) of joke topics
EmailTo
description: email the input text to a recipient
args:
- text: the text to email
- recipient: the recipient's email address. Multiple addresses may be
included if separated by ';'.
Summarize
description: summarize input text
args:
- text: the text to summarize
Joke
description: Generate a funny joke
args:
- topic: the topic to generate a joke about
[GOAL]
"Get a list of joke topics and generate a different joke for each topic.
Email the jokes to a friend."
[OUTPUT]
    {
        "subtasks": [
            {"function": "GetJokeTopics"},
            {"function": "for-each",
             "args": {
                       "list": "output_GetJokeTopics",
                       "index": "topic",
                       "function":
                                  {
                                   "function": "Joke",
                                   "args": {"topic": "topic"}}}},
            {
             "function": "EmailTo",
              "args": {
                        "text": "for-each_output_GetJokeTopics"
                       ecipient": "friend"}}
        ]
    }
# 2 more examples are given but omitted from this listing
[SPECIAL FUNCTIONS]     #3
for-each
description: execute a function for each item in a list
args:
- function: the function to execute
- iterator: the list of items to iterate over
- index: the arg name for the current item in the list
[AVAILABLE FUNCTIONS]     #4
{{$available_functions}}
[GOAL]
{{$goal}}     #5
Be sure to only use functions from the list of available functions.
The plan should be as short as possible.
And only return the plan in JSON format.
[OUTPUT]     #6
#1 The preamble instructions telling the agent how to process the examples
#2 Beginning of the three (few-shot) examples
#3 Adds the for-each special iterative function
#4 Available functions are autopopulated from the agent's list of available functions.
#5 The goal is inserted here.
#6 Where the agent is expected to place the output
```

**planner prompt 的骨架（五段式）**

| 段 | 内容 | 作用 |
|---|---|---|
| ① Preamble | 角色 + 规则（只能用列表内函数、按描述与名字选、必要时给参数、计划尽量短） | 定边界 |
| ② `[SPECIAL FUNCTIONS]` | `for-each` 的语法定义 | 提供"迭代"这一控制流原语 |
| ③ Few-shot 示例 | 3 个（书里展示 1 个，另 2 个省略） | 教会输出格式与组合方式 |
| ④ `[AVAILABLE FUNCTIONS]` | `{{$available_functions}}` 自动填充 | 注入agent 实际可用的函数清单 |
| ⑤ `[GOAL]` + `[OUTPUT]` | `{{$goal}}` + 输出占位 | 注入目标、定位输出 |

> [!warning] 原文笔误与不一致（如实标注，p493-494）
> 1. Listing 11.3 的 `[OUTPUT]` 示例里写作 `"text": "for-each_output_GetJokeTopics"` 换行后紧跟 `ecipient": "friend"`——**缺失左引号与首字母 `r`**，应为 `"recipient": "friend"`.
> 2. 示例段的特殊函数写作 **`for-each- prefix`**（多出一个连字符与换行），而正式段写作 **`for-each`**。
> 3. 示例段 `for-each` 的参数名是 **`list`**，正式段（第 494 页）却改成了 **`iterator`**；而 Listing 11.5 的 `execute_plan` 代码读的是 `task["args"]["list"]`。**示例、正式 prompt、执行代码三者的参数名不一致**，照抄会导致 for-each 分支读不到值。按规范如实标注，实现时以执行代码为准。

> [!note] `for-each` 为什么值得单独设计
> planner 输出的是**静态 JSON 计划**，而"对上一步返回的列表逐项执行某函数"是计划里最常见的需求。没有 `for-each`，就必须让 LLM 把循环展开成 N 个重复子任务。**用一个特殊函数把"循环"变成计划里的一等公民**，是 SK 这个 planner 的关键设计。

**Figure 11.7：规划的完整闭环（p494-495）**

> [!info] 建议复习原书图表：第 495 页 - 图 11.7（创建并执行一个 plan 的规划流程）
> 核心结论：五步闭环——**① 构造 planning prompt → ② 提交给 LLM 生成 plan → ③ 在本地解析并执行 plan → ④ 把结果交回 LLM 评估与总结 → ⑤ 把最终输出返回给用户**。注意第 ③ 步在**本地**，不在 LLM 里。

**两个易被忽略的细节（p495）**
1. **Plan 通常在隔离状态下构建**——**不加入 context history**。这样做是为了**聚焦目标**，因为多数 planning prompt **消耗大量 token**。
2. **函数的执行通常在本地环境完成**，可能包括**调用 API、执行代码、甚至运行机器学习模型**。

**Listing 11.4 basic_nexus_planner.py (create_plan)（p496）**

```python
def create_plan(self, nexus, agent, goal: str, prompt: str = PROMPT) -> Plan:
        selected_actions = nexus.get_actions(agent.actions)
        available_functions_string = "\n\n".join(
            format_action(action) for action in selected_actions
        )     #1
        context = {}     #2
        context["goal"] = goal
        context["available_functions"] = available_functions_string
        ptm = PromptTemplateManager()     #3
        prompt = ptm.render_prompt(prompt, context)
        plan_text = nexus.execute_prompt(agent, prompt)     #4
        return Plan(prompt=prompt,
                    goal=goal,
                    plan_text=plan_text)     #5
#1 Loads the agent's available actions and formats the result string for the planner
#2 The context will be injected into the planner prompt template.
#3 A simple template manager, similar in concept to Jinja2, Handlebars, or Mustache
#4 Sends the filled-in planner prompt to the LLM
#5 The results (the plan) are wrapped in a Plan class and returned for execution.
```

> [!note] `PromptTemplateManager` 的定位
> 它只是**模板处理代码的一层包装**；模板处理用的是**简单 regex**，但也可以换成更成熟的 [[提示工程]] 模板引擎——**Jinja2、Handlebars 或 Mustache**。这与第 9 章 prompt flow 用 Jinja2 是同一类需求的两套实现。

**Listing 11.5 basic_nexus_planner.py (execute_plan)（p496-497）**

```python
def execute_plan(self, nexus, agent, plan: Plan) -> str:
        context = {}
        plan = plan.generated_plan
        for task in plan["subtasks"]:     #1
            if task["function"] == "for-each":     #2
                list_name = task["args"]["list"]
                index_name = task["args"]["index"]
                inner_task = task["args"]["function"]
                list_value = context.get(list_name, [])
                for item in list_value:
                    context[index_name] = item
                    result = nexus.execute_task(agent, inner_task, context)
                    context[f"for-each_{list_name}_{item}"] = result
                for_each_output = [     #2
                    context[f"for-each_{list_name}_{item}"]
                      for item in list_value
                ]
                context[f"for-each_{list_name}"] = for_each_output
                for item in list_value:     #3
                    del context[f"for-each_{list_name}_{item}"]
            else:
                result = nexus.execute_task(agent,
                                            task,
                                            context)     #4
                context[f"output_{task['function']}"] = result
        return context     #5
#1 Iterates through each subtask in the plan
#2 Handles functions that should be iterated over and adds full list of results to the context
#3 Removes individual for-each context entries
#4 General task execution
#5 Returns the full context, which includes the results of each function call
```

**执行器的数据流（三步）**
1. 遍历 `plan["subtasks"]`，逐个任务执行。
2. 若任务是 `for-each`：取出列表 → 逐项把当前项写入 `context[index_name]` → 执行内层函数 → 结果存入 `context[f"for-each_{list_name}_{item}"]` → 汇总成列表 `context[f"for-each_{list_name}"]` → **删掉逐项的中间键**。
3. 否则：执行 `nexus.execute_task`，结果存入 `context[f"output_{task['function']}"]`（这就是 Listing 11.3 示例里 `output_GetJokeTopics` 这个名字的来源）。
4. 返回**完整 context**——它包含每一个函数调用的结果。

> [!note] 命名约定就是"上下文传递协议"
> `output_<函数名>` 与 `for-each_<列表名>` 这两个前缀，就是 planner 与 executor 之间的**隐式接口**：LLM 在计划里写 `output_GetJokeTopics`，执行器就能在 context 里取到上一步的结果。**让 LLM 用名字引用前序输出**，是这类 JSON planner 能工作的全部秘密。

**收尾（p497）**
- 整个执行返回的 context 会**再发一次 LLM 调用**，由它**总结结果并返回响应**。
- 一切顺利 → LLM 返回结果摘要。
- 有错误或缺失 → LLM **可能尝试修复问题，或告知用户错误**。

**在 Nexus 里实测（p497-498）**
- 加载与上次相同的 agent，但这次在 **Advanced options** 里选中 planner（图 11.8）。
- 输入同样的 goal prompt，让 agent 自己跑。
- 几分钟后 agent 返回已保存的文件；有时还会**额外提供信息**（下一步该做什么、输出怎么用）——因为它拿到了"自己完成了什么"的**高层概览**。

> [!info] 建议复习原书图表：第 498 页 - 图 11.8（在 Nexus 中用 basic planner 请求完成目标的结果）
> 核心结论：**plan 执行在本地完成，只有 context、plan、goal 被发送给 LLM**。

**外部 planner 的四条推论（p498-499，本节最该记住的部分）**

| 推论 | 说明 |
|---|---|
| ① 执行者可以是任何进程 | plan 的执行**不一定要由 agent 完成**，任何进程都能执行 |
| ② 省 token、省 tool use | 在 LLM 之外执行 plan，减少了 agent 所需的 token 与 tool use |
| ③ 不要求 LLM 支持 tool use | **LLM 不需要支持工具使用也能用 planner**（因为工具是本地执行的） |
| ④ 会绕过 agent 引擎 | Nexus 内部：启用 planner 时**绕过 agent engine tool**，由 planner 完成 action 执行，agent 只通过传入 output context 感知 actions |

> [!warning] 推论 ④ 的双面性（p499）
> - 对**支持 tool use 但不会规划**的模型（如 GPT-4o）：**是好事**——planner 补上了规划能力。
> - 对**同时支持 tool use 与 planning** 的模型（如 **Claude**）：**planner 反而可能限制功能**——你用外部 planner 替掉了它更强、带反馈的内建规划。
> 实践建议：**先搞清你所用 LLM 的能力**；不确定就做 trial and error——**让 agent 分别在启用/不启用 planning 下完成同一个多步 goal，然后比较结果**。

> [!warning] 外部规划的根本缺陷（p499，引出 11.4）
> *"Planning 让 agent 能完成多个顺序任务以达成更复杂的目标。**外部/prompt 规划的问题在于它绕过了 feedback iteration loop**，而那个 loop 本可以帮助快速纠错。正因如此，OpenAI 等公司正在**把 reasoning 与 planning 直接集成到 LLM 层**。"*
> 这句话是 11.3 到 11.4 的桥梁：**feedback 回路被绕开** → 所以要把回路搬进模型里。

> [!question] 自测（11.3）
> 1. planner prompt 的五段式骨架是什么？`{{$available_functions}}` 与 `{{$goal}}` 各自注入什么？
> 2. `for-each` 特殊函数解决了什么问题？它的参数在示例段与正式段有什么不一致？
> 3. 为什么 plan 要在"隔离、不带 context history"的状态下构建？
> 4. `create_plan` 与 `execute_plan` 各自做哪几件事？
> 5. context 里的 `output_<函数名>` 这个命名约定有什么作用？
> 6. 外部 planner 的四条推论是什么？哪一条对 Claude 反而是劣势？
> 7. 为什么说外部规划"绕过了 feedback iteration loop"？

### 11.4 Reviewing a stepwise planner: OpenAI Strawberry（p499）

**核心要点（p499）**
- **o1-preview** 模型（代号 **Strawberry**）的发布，标志着可用于 agentic 系统的 LLM 类型发生了**戏剧性转变（a dramatic shift）**。
- Strawberry 不仅被宣称在**数学、科学与通用计算**任务上更高效，而且能够**直接在 LLM 内部**进行 **reasoning、planning、evaluation 与 feedback**。

> [!note] Strawberry 的意义：把四个外挂组件"内置化"
> 第 10-11 章一直在把 reasoning / evaluation / planning / feedback 做成**外部机制**（prompt、flow、planner）。Strawberry 代表的是**反向趋势**——把这些能力**收进模型内部**。这两条路线在本书结尾被明确并列为架构选项。

**实验：把第 10 章的时间旅行题再问一遍（p499-500）**
- 图 11.9 重现了该题；第 10 章用 GPT-4 及同类 LLM 很难解出，**即便加上 reasoning 与 feedback，也只是偶尔正确**。
- 在 ChatGPT 里用 **o1-preview** 模型输入该题，等几秒。

**Listing 11.6 Time travel reasoning/planning problem（p500）**

```
In a sci-fi film, Alex is a time traveler who decides to go back in time
to witness a famous historical battle that took place 100 years ago,
which lasted for 10 days. He arrives three days before the battle starts.
However, after spending six days in the past, he jumps forward in time
by 50 years and stays there for 20 days. Then, he travels back to
witness the end of the battle. How many days does Alex spend in the past
before he sees the end of the battle?
```

> 结论（p500）：**"Yep, the model still gets it wrong."** —— 模型**仍然答错**。
> 但值得肯定的是：**它在拆解问题、展示答案方面做得好得多**。

**Listing 11.7 o1-preview response to time travel problem（p500-501，节选）**

```
To determine how many days Alex spends in the past before witnessing the
end of the battle, let's reconstruct the timeline step by step:
Arrival in the Past:
Alex arrives 3 days before the battle begins.
He spends these 3 days waiting for the battle to start.
During the Battle:
The battle starts, and Alex experiences the first 3 days of it.
At this point, he has spent a total of 6 days in the past (3 days before
the battle and 3 days during the battle).
Time Jump Forward:     #1
After these 6 days, Alex jumps 50 years forward in time.
He spends 20 days in this future time.
Return to the Past:
Alex then returns to the past to witness the end of the battle.
Since the battle lasts 10 days and he left after day 3 of the battle,
there are 7 days remaining in the battle.
However, because he was away for 20 days, which is longer than the
remaining 7 days of the battle, he must return to a point in time before
the battle ends to witness its conclusion.
To see the end of the battle, he returns to the past on the last day of
the battle.
Final Days Spent Before the Battle Ends:
Upon returning, he spends 1 more day in the past to witness the battle's
end.
Total Days Spent in the Past Before Seeing the End:
6 days before jumping forward in time.
1 day after returning to the past.
Total: 6 + 1 = 7 days.
Answer: 7
#1 It becomes obvious where the model is making the error.
```

> [!warning] 全书最重要的一课（p501）
> 我们知道正确答案是 **27**（若假设他不花那一天去见证战斗结束，则是 **26**），所以知道 LLM 错了。**但如果我们不知道呢？我们同样可以轻易假定它的推导与推理全都正确。**
> *"Problems like this can happen when we remove feedback in LLM interactions and agentic systems. **Feedback can guide the model to correct itself**."*
> 换句话说：**一个推理过程看起来越漂亮，越危险**——因为没有 feedback 时，你没有任何手段区分"推导正确"与"推导看起来正确"。

**反转：用 LLM 自己生成 feedback（p501-502）**
- 我们想给 LLM 提供 feedback，但**要靠我们人类去理解"该给什么 feedback"往往很难**。
- 幸运的是：**只要我们给出正确答案，就可以直接从 LLM 引出 feedback**。

**Listing 11.8 Generating feedback（p502）**

```
the correct answer is 27, please review what you did wrong and suggest
feedback you could give yourself when trying to solve similar future problems
```

- 在模型答错后输入这句话，就会生成**可供你使用的 feedback**——你可以通过 prompting 使用它，也可以把它写进 **system instructions**。
- 然后你可以**把这段 feedback 抽取出来**，下次要攻克复杂时间旅行题时**增补到指令里**。

**Listing 11.9 Generated feedback（p502）**

```
Feedback for Future Problems
Understanding Time Frames in Time Travel:
Relative Time Frames: Always consider the time periods relative to the
original point of reference. In this problem, even though Alex jumps
forward 50 years, he is still in the past relative to his original
present time.
Including All Relevant Periods:
Ensure that all time periods spent in the past (or future) are included
in the total calculation, even if they involve moving to different
points in time.
Time Continuity:
Remember that while the traveler moves through time, events in other
time periods continue to progress unless specified otherwise.
Application:
Careful Reading:
Pay close attention to the details provided, such as the durations and
the sequences of time jumps.
Visualization:
It may help to draw a timeline to visualize the sequence of events and
time periods involved.
Double-Checking Calculations:
After solving, revisit each step to ensure all time periods are
accounted for correctly.
```

**生成的 feedback 结构（自制拆解）**

| 类别 | 条目 | 要点 |
|---|---|---|
| **理解时间框架** | Relative Time Frames | 时间跨度要相对**原始参照点**来算：跳到未来 50 年，相对原本的"现在"仍然是过去 |
| | Including All Relevant Periods | **所有**在过去（或未来）度过的时间段都要计入，哪怕涉及移动到不同时间点 |
| | Time Continuity | 旅行者穿越时间时，**其他时间段的事件仍在继续推进**（除非另有说明） |
| **应用方法** | Careful Reading | 仔细阅读题目给出的**时长与时间跳跃顺序** |
| | Visualization | **画一条时间线**把事件与时间段可视化 |
| | Double-Checking Calculations | 解完后**复查每一步**，确认所有时间段都被正确计入 |

> [!tip] 可复用的 feedback 生成模板
> `the correct answer is {正解}, please review what you did wrong and suggest feedback you could give yourself when trying to solve similar future problems`
> 三步用法：**① 让模型先作答 → ② 用这句话让它自我复盘并产出 feedback → ③ 把 feedback 固化到 system prompt / 指令里**。这是把"一次性纠正"变成"长期能力"的最小成本做法。

**适用性与长期判断（p502-503）**
- 这个 feedback 技术对 **o1-preview** 这类模型**会稳定有效**；但**其他模型即便给了 feedback 也可能仍然答不对**。
- 随着模型变聪明，这个技术**很可能对大多数模型通用**。
- 但作者强调：**即便模型越来越聪明，feedback 机制很可能仍然是必需的**——原因是：
  1. **语言是有细微差别（nuanced）的**；
  2. **并非我们拿来挑战 LLM 的每个问题都有一个显然的绝对答案**。就以本题为例——它要求解题者**做出假设、并从题干里得出相关性**。
  3. 从**地质学到行为科学**，仍有大量领域里，"回答同一个问题"会得到**一个答案区间**。

> [!question] 自测（11.4）
> 1. Strawberry（o1-preview）相比前代模型，宣称新增了哪四项能力？
> 2. 面对 Alex 时间旅行题，o1-preview 的答案是多少？正解是多少？
> 3. 作者说"如果我们不知道正确答案，会怎样"——这个思想实验想说明什么？
> 4. 用 LLM 生成 feedback 的那句话（Listing 11.8）是什么？产出的 feedback 怎么用？
> 5. Listing 11.9 里"理解时间框架"的三条与"应用方法"的三条分别是什么？
> 6. 为什么作者认为"即便模型越来越聪明，feedback 仍不可省"？

### 11.5 Applying planning, reasoning, evaluation, and feedback to assistant and agentic systems（p502）

**核心要点（p502-503）**
- 前几章逐个讲了 planning、reasoning、feedback、evaluation 这四个 agentic 组件**怎么实现**；本节回答的是——**如何、何时、在哪里**把它们集成进 assistant 与 agentic 系统，用于**实时生产、研究或开发**。
- 并不是所有组件都同样适配每一个应用，所以理解"**在何处、在何时该用哪个组件**"很有用。

> [!abstract] 11.5 的四张表怎么用
> 四张表（表 11.1-11.4）是**同一套六列框架**在四个组件上的展开：`Application | Implemented | Environment | Purpose | Timing | Configuration`。
> 复习时不要死记，要抓**每列的决策含义**：
> - **Implemented**：这个组件做在**模型内**还是**系统外**？
> - **Environment**：跑在**个人设备 / 服务器 / 共享画布 / 人机混合**？
> - **Purpose**：它到底为谁服务（促进工具使用 / 拆步骤 / 判断系统好坏 / 提供改进手段）？
> - **Timing**：**交互前 / 交互中 / 交互后**？
> - **Configuration**：**prompt 的一部分 / agent 的一部分 / 外部服务 / 另一个 agent**？

#### 11.5.1 Application of assistant/agentic planning（p503）

**核心要点**
- Planning 是这样一个组件：assistant 或 agent 可以**规划去承担一组任务**——无论它们是**串行、并行还是其他组合**。
- 我们**通常把 planning 与 tool use 关联**起来，而且理所当然：任何使用工具的系统很可能都需要一个能干的 planner。
- 但**并非所有系统生而平等**，所以表 11.1 用来检视 planner 该**在何处、何时、如何实现**。

**表 11.1 何时何地使用 planning（p504，据原文表格整理）**

| Application | Implemented | Environment | Purpose | Timing | Configuration |
|---|---|---|---|---|---|
| Personal assistant | At or within the LLM | Personal device | Facilitate tool use | During the response | As part of the prompt or LLM |
| Customer service bot | Not typical; restricted environment | Restricted environment, no tool use | （原文该行单元格缺失，见下） | — | — |
| Autonomous agent | As part of the agent prompt and within the LLM | Server or service | Facilitate complex tool use and task planning | As part of constructing the agent and/or during the response | Within the agent or LLM |
| Collaborative workflows | As part of the LLM | Shared canvas or coding | Facilitate complex tool use | During the response | Within the LLM |
| Game AI | As part of the LLM | Server or application | Complex tool use and planning | Before or during the response | Within the LLM |
| Research | Anywhere | Server | Facilitate tool use and engage in complex task workflows | Before, during, and after response generation | Anywhere |

> [!warning] 语料缺失如实标注：表 11.1 的 Customer service bot 行
> 在语料抽取文本里，该行只保留下 **Implemented = "Not typical; restricted environment"** 与 **Environment = "Restricted environment, no tool use"** 两格，**Purpose / Timing / Configuration 三格缺失**。结合正文"客服 bot 不太可能需要大量规划"的说明可推断其 Purpose 近乎"不需要"，但**原表具体文字无法还原**，此处不做臆造。

**逐类说明（p504-505）**

| 应用 | planning 的角色 |
|---|---|
| **Personal assistant** | 落地虽慢，但 LLM 个人助理有望**超越 Alexa 与 Siri**。Planning 对这些新 assistant/agent 是**必不可少**的——用来协调大量复杂任务，并**串行或并行地执行工具（actions）**。 |
| **Customer service bot** | 由于环境**受控**，直接面向客户的 assistant 不太可能有"受控且非常具体的工具使用"。这意味着这类 assistant **大概率不需要大量规划**。 |
| **Autonomous agent** | 如前文各章所示，具备规划能力的 agent 能为各种目标完成一系列复杂任务。**Planning 将是任何自主 agentic 系统的必备要素**。 |
| **Collaborative workflows** | 把它们理解为**坐在程序员或作者旁边的 agent/assistant**。虽仍在早期，但可以想象这样的流程：agent 被自动分派去**在开发者旁边编写并执行测试代码**。执行这些复杂未来流程，**planning 会是必不可少的一环**。 |
| **Game AI** | LLM 应用于游戏仍在早期，但不难想象**游戏内 agent/assistant** 可以协助或挑战玩家。给予它们规划并执行复杂工作流的能力，**可能颠覆我们玩游戏的方式与对手**。 |
| **Research** | 与 collaborative workflows 类似，这类 agent 负责**从既有信息源中推导出新想法**。而**找到这些信息很可能要靠大量工具使用，因而受益于 planning 的协调**。 |

> 规划是许多 LLM 应用的重要部分——无论通过协调工具使用还是其他方式。

#### 11.5.2 Application of assistant/agentic reasoning（p505）

**核心要点**
- Reasoning 虽然常与 planning、任务完成强关联，但它是**一个可以独立存在的组件**。
- 随着 LLM 成熟变聪明，reasoning 常常**被包含在 LLM 自身内部**。
- 但**并非所有应用都能从大量推理中获益**——因为推理**会在 LLM 响应中引入一个"思考周期"（thinking cycle）**，拖慢响应。

**表 11.2 何时何地使用 reasoning（p506，据原文表格整理）**

| Application | Implemented | Environment | Purpose | Timing | Configuration |
|---|---|---|---|---|---|
| Personal assistant | Within the LLM | Personal device | Breaking down work into steps | During the response | As part of the prompt or LLM |
| Customer service bot | Not typical; usually just informational | Limited tool use and need for composite tool use | （原文该行单元格缺失，见下） | — | — |
| Autonomous agent | As part of the agent prompt and within the LLM | Server or service | Facilitate complex tool use and task planning | As part of LLM, external reasoning not well suited | Within the agent or LLM |
| Collaborative workflows | As part of the LLM | Shared canvas or coding | Assists in breaking work down | During the response | Within the LLM |
| Game AI | As part of the LLM | Server or application | Essential for undertaking complex actions | Before or during the response | Within the LLM |
| Research | Anywhere | Server | Understand how to solve complex problems and engage in complex task workflows | Before, during, and after response generation | Anywhere |

> [!warning] 语料缺失如实标注：表 11.2 的 Customer service bot 行
> 该行仅保留 **Implemented = "Not typical; usually just informational"** 与 **Environment = "Limited tool use and need for composite tool use"** 两格，Purpose / Timing / Configuration 缺失，不做臆造。

**逐类说明（p506-507）**

| 应用 | reasoning 的角色与取舍 |
|---|---|
| **Personal assistant** | 视应用而定，agent 使用的推理量**可能受限**。推理要求 LLM 把问题想一遍，**常常需要更长的响应时间**（取决于问题复杂度与 prompt 的规模）。许多情况下，那些本应"接近实时"的推理**可能被关闭或调低**。虽然这会限制 agent 交互的复杂度，但**受限或无推理能改善响应时间、提升用户愉悦度**。 |
| **Customer service bot** | 同样因为环境受控，直接面对客户的 assistant **不太可能需要执行复杂的、或任何形式的推理**。 |
| **Autonomous agent** | 推理是自主 agent 的强力组件，但**我们仍不知道"多少推理算太多"**。随着 Strawberry 这类模型可用于 agentic 工作流，我们可以**衡量在哪个点上不再需要大量推理**。对于**定义良好的自主 agent 工作流**，情况肯定会是这样。 |
| **Collaborative workflows** | 同样，应用推理会在 LLM 交互中**带来开销（overhead）**。大量推理对某些工作流有益，而**另一些定义良好的工作流反而会受损**。这可能意味着这类工作流会**受益于多个 agent——有推理的和没推理的**。 |
| **Game AI** | 与其他应用类似，**重推理的应用可能不适合大多数游戏 AI**。游戏尤其要求 LLM 响应**快**，因此对一般战术型 agent 会这样取舍。当然，**并不排斥使用其他推理型 agent 来提供更战略性的控制**。 |
| **Research** | 推理对任何复杂研究任务很可能都是**必不可少**的。一个好例子就是 **Strawberry 模型在数学与科学研究中的应用**（前文已见）。 |

> [!warning] 关于 reasoning 与 planning 的层级可以不同步（p507）
> 我们常常把 reasoning 与 planning **放在一起考虑**，但**两者各自被实现的层级可能不同**。这是一条非常实用的架构原则：**你可以给一个系统配"模型内推理 + 外部 planner"，也可以反过来**。

#### 11.5.3 Application of evaluation to agentic systems（p507）

**核心要点**
- Evaluation 是 agentic/assistant 系统中**用来引导"系统表现有多好"**的组件。
- 虽然我们在若干 agentic 工作流里演示了把 evaluation 集成进去，但**在 agentic 系统中 evaluation 常常是一个外部组件**。
- 同时它也是**大多数 LLM 应用的核心组件**，在多数开发中**不应被忽视**。

**表 11.3 何时何地使用 evaluation（p508，据原文表格整理）**

| Application | Implemented | Environment | Purpose | Timing | Configuration |
|---|---|---|---|---|---|
| Personal assistant | External | Server | Determine how well the system is working | After the interaction | Often developed externally |
| Customer service bot | External monitor | Server | Evaluate the success of each interaction | After the interaction | External to the agent system |
| Autonomous agent | External or internal | Server or service | Determine the success of the system after or during task completion | After the interaction | External or internal |
| Collaborative workflows | External | Shared canvas or coding | Evaluate the success of the collaboration | After the interaction | External service |
| Game AI | External or internal | Server or application | Evaluate the agent or evaluate the success of a strategy or action | After the interaction | External or as part of the agent or another agent |
| Research | Combined manual and LLM | Server and human | Evaluate the output of the research developed | After the generated output | Depends on the complexity of the problem and research undertaken |

**逐类说明（p509-510）**

| 应用 | evaluation 的角色 |
|---|---|
| **Personal assistant** | 多数情况下，evaluation 组件被用来**处理并引导 agent 响应的表现**。在以 [[RAG]] 做文档探索为主的系统中，**evaluation 指示 assistant 对信息请求的响应有多好**。 |
| **Customer service bot** | 评估服务 bot 对理解"bot 对客户请求的响应有多好"**至关重要**。许多情况下，一个强大的 RAG knowledge 元素会成为系统中需要**广泛且持续评估**的部分。同样，与多数 evaluation 组件一样，这个元素**位于主工作系统之外**，常常作为**跨多个指标的总体性能监控**的一部分来运行。 |
| **Autonomous agent** | 多数情况下，**对 agent 输出的人工评审**是判断自主 agent 成败的主要指引。但在某些情况下，**内部 evaluation 可以在 agent 承担复杂任务时帮助引导它，或作为改进最终输出的手段**。**多 agent 系统**（如 CrewAI 与 AutoGen）就是**使用内部反馈来改进生成输出**的自主 agent 实例。 |
| **Collaborative workflows** | 最直接的这类工作流中，**人工评估是持续进行**的——用户常常**立即、近乎实时地**通过评估输出来纠正 assistant/agent。也可以**类似自主 agent 那样加入额外的 agent**，用于更大规模的协作工作流。 |
| **Game AI** | Evaluation 通常分为**开发期评估**（评估 agent 如何与游戏交互）与**游戏内评估**（评估 agent 在某任务上的成功程度）。实现后者与自主 agent 类似，但目标是**改进某些策略或执行**。这类游戏内评估**同样会受益于 memory 与 feedback 手段**。 |
| **Research** | 该层级的 evaluation 通常在研究任务完成**之后作为人工工作**发生。agent 可以采用某种类似自主 agent 的 evaluation 来改进输出，甚至**在内心里思忖（contemplating internally）如何扩展或进一步研究对该输出的评估**。由于这对 agentic 开发而言**目前还是新领域**，执行效果如何**有待观察**。 |

> [!note] 作者的坦白（p510）
> *"Evaluation 是任何 agentic 或 assistant 系统的必备要素，尤其当该系统向用户提供真实而基础性的信息时。**为 agent 与 assistant 开发 evaluation 系统，很可能是一个可以（也应该）单独写一本书的题目。**"*
> 这句话提醒读者：本书第 9 章的 prompt flow、第 10 章的相似度/LLM 打分都只是 evaluation 的**入门切面**。

#### 11.5.4 Application of feedback to agentic/assistant applications（p510）

**核心要点**
- Feedback 作为 agentic 系统的组件，**常常（如果不是总是）被实现为一个外部组件**——至少目前如此。
- 也许随着对 evaluation 系统的信心提升，feedback 将**被常规性地纳入**这类系统。

**表 11.4 何时何地使用 feedback（p511，据原文表格整理）**

| Application | Implemented | Environment | Purpose | Timing | Configuration |
|---|---|---|---|---|---|
| Personal assistant | External or by the user | Aggregated to the server or as part of the system | Provides means of system improvement | After or during the interaction | Internal and external |
| Customer service bot | External monitor | Aggregated to the server | Qualifies and provides a means for system improvement | After the interaction | External to the agent system |
| Autonomous agent | External | Aggregated at the server | Provides a means for system improvement | After the interaction | External |
| Collaborative workflows | While interacting | Shared canvas or coding | Provides a mechanism for immediate feedback | During the interaction | External service |
| Game AI | External or internal | Server or application | As part of internal evaluation feedback provided for dynamic improvement | After or during the interaction | External or as part of the agent or another agent |
| Research | Combined manual and LLM | Server and human | Evaluate the output of the research developed | After the generated output | Depends on the complexity of the problem and research undertaken |

**逐类说明（p511-512）**

| 应用 | feedback 的角色 |
|---|---|
| **Personal assistant** | 若 assistant/agent 以**聊天式界面**与用户交互，用户**可以直接、即时地施加 feedback**。这段 feedback 能否延续到未来的对话或交互中，**通常在 agentic memory 中发展**。像 ChatGPT 这样的 assistant **现在已经引入了 memory，并可以从明确的用户 feedback 中获益**。 |
| **Customer service bot** | 用户或系统 feedback 通常**通过交互结束后的问卷**提供。这意味着 feedback 被**交给一个外部系统聚合**，供后续改进使用。 |
| **Autonomous agent** | 与 bot 类似，自主 agent 的 feedback 通常**被限定在 agent 完成任务之后、由用户评审**时。**feedback 机制可能更难捕获，因为很多东西是主观的**。本章探讨的**生成 feedback 的方法，可以被用在提示工程的改进中**。 |
| **Collaborative workflows** | 与个人助理类似，这类应用**能从用户即时、直接的 feedback 中获益**。同样，这些信息**如何跨会话持久化**，往往是 **agentic memory 的一种实现**。 |
| **Game AI** | Feedback 可以与 evaluation 一起、通过**额外且多个 agent** 来实现。这种 feedback 形式**可能是一次性的、只存在于当前交互中，也可能作为 memory 持久存在**。想象一个游戏 AI：**能评估自己的行动、用 feedback 改进它们、并记住这些改进**。虽然这个模式对游戏并不理想，但**肯定会改善游戏体验**。 |
| **Research** | 与研究语境下的 evaluation 类似，feedback 通常在输出被评估之后**离线执行**。虽然已有一些**用多 agent 系统为 evaluation 与 feedback 配备专门 agent** 的开发，但这些系统**并不总是表现良好**——至少在当前最先进模型下不是。**更好的做法通常是把 feedback 与 evaluation 隔离在末端，以避免常见的 feedback 循环问题（feedback looping problem）**。 |

**全章结语（p512-513）**
- Feedback 是 agentic 与 assistant 系统的**另一个强有力组件**，但它**在首个版本里并非总是必需**。
- 然而，引入**严格的 feedback 与 evaluation 机制**，长期来看会极大裨益 agentic 系统——体现在**持续监控**与"**有信心去改进系统各方面**"这两点上。
- 你如何在自己的 agentic 系统里实现这些组件，**部分取决于你所选用 agentic 平台的架构**。
- 但正如作者所说：**"既然你已经理解了每个组件的细微差别（nuances），你就也有了知识去指导自己选出贴合应用与业务用例的合适 agent 系统。"** 无论什么应用，几乎在所有情况下你都会想用上**若干** agentic 组件。
- 随着 agentic 系统成熟、LLM 本身变聪明，**今天我们视为"外部"的一些组件可能会被紧密集成**。我们已经看到 reasoning 与 planning 被集成进 Strawberry 这样的模型。随着我们接近理论上的 **AGI（通用人工智能）** 里程碑，我们可能会看到**具备长期自我评估与 feedback 能力的模型**。

> [!question] 自测（11.5）
> 1. 四张表共同的六列是什么？每列回答的是什么决策问题？
> 2. 哪两类应用在 planning / reasoning 上"都不太需要"？共同原因是什么？
> 3. 表 11.2 中 autonomous agent 的 Timing 为什么写"external reasoning not well suited"？
> 4. evaluation 与 feedback 在"Timing"上最常见的取值是什么？哪个应用是例外？
> 5. 为什么研究类应用被作者建议"把 feedback 与 evaluation 隔离在末端"？
> 6. 文中提到的 "feedback looping problem" 指的是什么风险？

### 11.6 Exercises（p513）

**Exercise 1 — Implement a Simple Planning Agent（Beginner，p513）**
- **Objective**：学习如何用**一个 prompt 生成动作序列**来实现一个基础规划 agent。
- **Tasks**
  - 创建一个 agent：接收 goal → 拆成步骤 → **顺序执行**这些步骤。
  - 定义一个简单目标，例如"从 Wikipedia 检索信息并保存到文件"。
  - 用**一个基础 planner prompt** 实现该 agent（参考 11.3 的 planner 示例）。
  - 运行 agent，评估它**规划与执行每个步骤**的表现。

**Exercise 2 — Test Feedback Integration in a Planning Agent（Intermediate，p513-514）**
- **Objective**：理解 feedback 机制如何改善 agentic 系统的性能。
- **Tasks**
  - 修改练习 1 的 agent，**在每个任务之后加入 feedback 循环**。
  - **用 feedback 调整或纠正序列中的下一个任务**。
  - 给它一个更复杂的任务（例如**从多个来源收集数据**），观察 feedback 如何改善表现。
  - **记录并对比**加入 feedback 前后 agent 的行为。

**Exercise 3 — Experiment with Parallel and Sequential Planning（Intermediate，p514）**
- **Objective**：学习 **parallel 与 sequential actions 的差异**及其对 agent 行为的影响。
- **Tasks**
  - 用 Nexus 建两个 agent：**一个并行执行任务，一个顺序执行任务**。
  - 定义一个多步目标，其中**有些 action 依赖前序 action 的结果（sequential）**，有些**可以同时做（parallel）**。
  - **比较两者的性能与输出**，留意"**当需要顺序步骤却用了并行执行**"时的错误或低效。

**Exercise 4 — Build and Integrate a Custom Planner into Nexus（Advanced，p514-515）**
- **Objective**：学习如何构建自定义 planner 并把它集成进一个 agent 平台。
- **Tasks**
  - 用 11.3 的提示工程策略**编写一个自定义 planner**，确保它**支持顺序任务执行**。
  - 把该 planner **集成进 Nexus**，并创建一个使用它的 agent。
  - 用一个**涉及多步骤与多工具**的复杂目标测试（例如数据检索 → 处理 → 保存）。
  - 评估该自定义 planner 相对于 **Nexus 内建 planner 或其他平台**的表现。

**Exercise 5 — Implement Error Handling and Feedback in Sequential Planning（Advanced，p515）**
- **Objective**：学习如何实现**错误处理与 feedback** 来打磨 agentic 系统中的顺序规划。
- **Tasks**
  - 用顺序 planner 设置一个 agent，去执行一个**可能遇到常见错误**的目标（例如 **API 调用失败、数据缺失、输入非法**）。
  - 在 planner 中**实现错误处理机制**，使其能**识别并响应**这些错误。
  - **加入 feedback 循环**，根据遇到的错误**调整计划或重试动作**。
  - **故意在执行中制造错误**来测试系统，观察 agent 如何恢复或调整计划。

> [!note] 五个练习的能力阶梯
> 1 → 会写 planner；2 → 会给 planner 加 feedback；3 → 会分辨 parallel/sequential；4 → 会把 planner 集成进平台；5 → 会给 planner 加**错误处理 + 反馈重试**。难度从 Beginner 一路到 Advanced，正好覆盖本章全部知识点。

#### 本章小结（p515-516）

> - **Planning 是 agents 与 assistants 的核心**，使它们能**接受一个目标、拆成步骤、并执行**。没有规划，agent 就退化成简单的 chatbot 式交互。
> - **Agent 必须区分并行与顺序 action**。许多 LLM 能处理并行 action，但**只有先进模型支持顺序规划**——而这**对复杂任务完成至关重要**。
> - **Feedback 对引导 agent 纠正航向、并随时间改善表现至关重要**。本章演示了如何把 feedback 机制集成进 agent，以**打磨其决策过程**。
> - **OpenAI Assistants 与 Anthropic Claude 这类平台支持内部规划**，能执行复杂的多步任务。使用这些平台的 agent 可以采用**顺序动作规划**来做复杂工作流。
> - **正确选择并限制 agent 的 actions 至关重要**，以避免困惑与非预期行为。**过多的 action 会压垮 agent，而不必要的工具可能被误用**。
> - **Nexus** 提供了灵活的界面来创建与管理 agent：可以实现自定义 planner、设定目标、分派工具。本章用 Nexus 的实操例子，凸显了**裸 LLM 与"加了 planner 的 agent"的差别**。
> - **编写自定义 planner 很直接**，用的就是提示工程策略。**LangChain 与 Semantic Kernel 这类工具提供了多种 planner**，可以改造或扩展以适配具体的 agentic 需求。
> - **OpenAI Strawberry 这类模型把 reasoning、planning、evaluation 与 feedback 直接集成进 LLM**，提供更准确的解题能力。
> - **Evaluation 帮助判断 agentic 系统的表现如何**，可根据用例**实现在内部或外部**。
> - 随着 LLM 演进，**reasoning、planning 与 feedback 机制可能会被深度集成进模型**，为更自主、更智能的 agent 系统铺路。

> [!question] 自测（第 11 章）
> 1. 为什么"不会规划的 agent 只是 chatbot"？图 11.1 的四个环节是什么？
> 2. OpenAI/Groq/Azure 支持的是 parallel 还是 sequential actions？哪些平台支持 sequential？
> 3. 只给 agent 配必要 action 的四条理由？作者遭遇过哪些 agent "going rogue" 的实例？
> 4. 自制 sequential planner 的 prompt 骨架与执行流程是什么？`for-each` 怎么处理？
> 5. 外部 planner 的四条推论？它对 Claude 这类模型是加分还是减分？
> 6. Strawberry 把哪四项能力内置了？它对 Alex 时间旅行题答了多少？正解是多少？
> 7. 用 LLM 生成 feedback 的提示语是什么？为什么作者认为模型再聪明也仍需 feedback？
> 8. 四张决策表中，哪两类应用在 planning 与 reasoning 上都不太需要？为什么？
> 9. evaluation 与 feedback 通常被实现在内部还是外部？各自的 Timing 主要落在什么时候？
> 10. 本章最后对 AGI 的判断是什么？"外部组件被集成进模型"的趋势依据是什么？

---

## 附录 A Accessing OpenAI large language models（p517）

> [!tip] 附录定位
> 附录 A 解决"**怎么拿到模型访问权**"，附录 B 解决"**怎么搭出能跑通本书代码的 Python 环境**"。两者都是实操前置条件，不含理论内容，但对复现全书实验是必需的。

**总体建议（p517）**
- 虽然有若干商业 LLM 服务可用，本书推荐**直接使用 OpenAI 服务**或**通过 Azure OpenAI Studio**。
- 访问任一服务，**都必须创建账户并注册支付方式**（本附录不覆盖这部分）。
- **GPT-4 系列 LLM 被认为是 best in class，更适合 agent 开发**。
- 使用开源与替代服务**始终是一个选项**，但**通常只建议在你用过 GPT-4 一段时间之后**再考虑。

> [!warning] "先 GPT-4，再谈开源"是本书的一条明确路线建议
> 作者不是反对开源，而是认为**先用 best-in-class 模型把 agent 的各类组件调通**，再去迁移到开源模型，才不会被模型能力与工程问题混在一起折磨。第 2 章的 LM Studio 是这条路线上的"备选出口"。

### A.1 Accessing OpenAI accounts and keys（p517）

**成本预期（p517，可复用的预算参照）**
> 使用 OpenAI 及其他商业 LLM 需要付费，但**完成本书全部练习预计花费低于 US$100**。

**五步获取 key（p517-521）**

| 步骤 | 操作 | 关键细节 |
|---|---|---|
| 1 | 前往 **https://openai.com** 登录，或注册账户后登录 | 首次创建账户**很可能获得一定数额的免费额度**；已有账户则**必须注册支付方式与类型** |
| 2 | 登录后选择 **ChatGPT 或 API**（图 A.1） | **选择 API** |
| 3 | 打开左侧菜单，选择 **API Keys**（图 A.2） | — |
| 4 | 点 **Create** → 输入 key 名称 → 点 **Create Secret Key**（图 A.3） | — |
| 5 | 用 **Copy** 按钮把 key 复制到记事本等安全处（图 A.4） | **保密此 key，并确保它只留在你的开发机上** |

> [!tip] 成本控制的实操建议（p517）
> *"一般**一次购买一定数量的 credits** 更好。这会让你**更好地管理成本并避免超支**。"*
> 这是"预付费额度"相对于"绑定信用卡后付"的现实经验——对按 token 计费的 agent 开发尤其重要（第 10 章的 ToT 一次就要十几次调用）。

**key 的用法（p521）**
- 生成 key 后，可以在 **`.env` 配置文件**中使用它，或通过其他方式注册 OpenAI key。
- 对本书使用的**大多数包**来说，配置 OpenAI **一般只需要 key**。
- 其他服务（如 **Azure OpenAI**）还需要配置**模型 deployment 与 base URL**（见 A.2）。

> [!note] 与第 2 章的呼应
> 第 2 章的 `connecting.py` + `.env` + `load_dotenv()` 正是这里说的"`.env` 配置文件"用法。附录 A 是它的上游步骤。

### A.2 Azure OpenAI Studio, keys, and deployments（p521）

**Azure 与 OpenAI 的关系（p521）**
- 通过与 OpenAI 的持续合作关系，**微软在 Azure OpenAI Studio 中以相同价格托管相同的模型**。
- 偶尔 **Azure 可能落后一个模型版本**，但微软**通常保持与最新 OpenAI 模型同步**。
- 本节的指引会更通用，因为访问 Azure、创建账户与访问 studio 有多种方式（**具体说明请参考微软文档**）。

**四步创建 deployment（p522-524）**

| 步骤 | 操作 | 关键细节 |
|---|---|---|
| 1 | 登录你的 **Azure 门户账户订阅** | — |
| 2 | 在一个合理的**区域**创建新的 **Azure OpenAI Studio 资源** | 写作本书时**并非所有区域都提供对所有模型的访问**；可能需要**先检查你所在区域可用的模型**；这也与你的账户和使用情况有关 |
| 3 | 点击 **Create New Deployment**，选择要部署的模型 | 图 A.5 展示了多个模型通过 deployments 暴露的例子 |
| 4 | 访问**父级 Azure OpenAI 资源**，获取 **key、endpoint 或 base URL** | 图 A.6 |

**deployment 的概念（p522）**
- 在 Azure OpenAI 中，模型通过一种称为 **deployment（部署）** 的资源分配暴露出来。
- **Deployment 包装一个模型**（如 GPT-4），并提供对该资源的访问。

**连接任何 OpenAI 兼容资源的三个关键差异（p526，本附录最该背下来的一条）**

| # | 要素 | 说明 |
|---|---|---|
| 1 | **api key** | 访问模型的密钥 |
| 2 | **base url / endpoint** | 模型所在的位置 |
| 3 | **model name / deployment name** | 模型名或部署名 |

> [!note] 这三要素解释了全书所有"连接代码"的差异
> 第 2 章的 `lmstudio_server.py` 之所以只多一行 `base_url = "http://localhost:1234/v1"`，第 6 章 SK 的连接配置之所以复杂，根因都在这三要素上。**OpenAI 原生只需第 1 项（+默认 base url 与 model）**；Azure 与本地 LM Studio 需要三项齐全。

> [!tip] 访问不到模型时的退路（p526）
> 如果出于任何原因无法访问某个模型，一个不错的替代是**开源模型**。**搭建与消费开源 LLM 见第 2 章**（LM Studio）。

---

## 附录 B Python development environment（p527）

> [!tip] 附录定位
> 本书假定读者是有经验的 Python 开发者，但"有经验"含义很广。本附录给出一套**能与本书代码示例配合工作**的 Python 开发环境配置。
> 你可以使用其他 IDE，但**并非所有工具（尤其是扩展）在所有 IDE 中都能工作**。

> [!warning] 作者的 IDE 立场
> 明确提示：**换 IDE 有代价**，尤其是 VS Code 扩展（Prompt Flow、Semantic Kernel Tools、Dev Containers）是本书多个章节的实操依赖。

### B.1 Downloading the source code（p527）

**三步（p527-528）**

| 步骤 | 操作 |
|---|---|
| 1 | 安装 Git（可从多个来源安装，一个好选择是主发布版：**https://git-scm.com/downloads**），按操作系统说明下载安装 |
| 2 | 在你想下载源码的文件夹中打开终端，执行：<br>`git clone https://github.com/cxbxmxcx/GPT-Agents.git` |
| 3 | 代码下载后，在 **VS Code** 中打开你正在学习的 chapter 文件夹 |

> [!warning] 原文笔误（如实标注，p527）
> 第 3 步原文写的是 *"If you need to install VS Code or understand how to load a chapter folder as a workspace, **consult section B.5** in this appendix."*
> 但 **B.5 是"Creating a new Python environment with VS Code"**，并不讲"安装 VS Code"或"把文件夹作为 workspace 加载"；讲安装 VS Code 的是 **B.3**。此处应为 **B.3** 之误，按规范如实标注。

### B.2 Installing Python（p528）

**版本要求（p528）**
- Python 有不同版本与发行版。本书依赖**标准 Python 安装，版本 3.10**。
- **Anaconda** 是另一个很流行的 Python 发行版，**也可以使用**。
- 但**本书所有材料都已用 Python 3.10 虚拟环境运行与测试过**。

**四步（p528）**

| 步骤 | 操作 |
|---|---|
| 1 | 前往 **www.python.org/downloads/** |
| 2 | 找到并下载适用于你操作系统的 **Python 3.10 最新发行版** |
| 3 | 按操作系统说明安装 |
| 4 | 打开终端执行 `python –-version` 确认 |

- 版本**应为 3.10**；如果不是也别担心——**你可能安装了多个 Python 版本**。我们也会在设置 VS Code 时确认安装。

> [!warning] 复制粘贴陷阱（如实标注，p528）
> 书中给出的命令写作 `python –-version`，其中前缀使用的是**长破折号（en dash `–`）而非两个连字符 `--`**。直接复制会报"无法识别的选项"。正确写法是 `python --version`。

### B.3 Installing VS Code（p528）

**四步（p528-529）**

| 步骤 | 操作 |
|---|---|
| 1 | 前往 **https://code.visualstudio.com** |
| 2 | 下载适用于你操作系统的**稳定版（stable release）** |
| 3 | 下载后按操作系统说明安装 |
| 4 | 启动 VS Code，确认**没有警告或错误**；若遇到问题，**尝试重启电脑和/或重新安装** |

### B.4 Installing VS Code Python extensions（p529）

**选扩展的两条经验法则（p529）**
1. VS Code 有**数千个扩展**，推荐的只是你自行探索的**起点**。
2. **并非所有扩展都同样优秀**：安装新扩展时要看**安装数量与评分**——**低于四星的扩展一般应避免**。

**第一步**：启动 VS Code，打开 **Extensions 面板**（图 B.1）。

**第二步：安装以下扩展（p530-532）**

| 扩展 | 用途 |
|---|---|
| **Python** | 环境与语言支持 |
| **Python Extension Pack** | 覆盖其他扩展 |
| **Python Environment Manager** | 管理环境 |
| **Python Indent** | 代码格式化 |
| **Flake8** | 代码格式化 / linting |
| **Prompt Flow** | 测试 LLM prompts |
| **Semantic Kernel Tools** | 使用 **Semantic Kernel** 框架 |
| **Docker** | 管理 Docker 容器 |
| **Dev Containers** | 用容器运行开发环境 |

> [!note] 扩展清单与章节的对应关系
> 上表前 5 项是通用 Python 环境；**Prompt Flow** 对应第 9、10 章；**Semantic Kernel Tools** 对应第 6 章与 10.3.2；**Docker / Dev Containers** 对应 B.6（以及第 6 章"让 assistant 在本地跑代码"的安全隔离需求）。

**安装范围的注意事项（p531）**
- 你只需要**为每个运行的 VS Code 环境**安装这些扩展。
- 通常意味着**只需为你操作系统上的 VS Code 安装一次**。
- **但如果你在容器中运行 VS Code，你必须为每一个运行的容器安装扩展**。
- 在 **Dev Containers** 扩展中使用 Python 将在本附录后面（B.6）覆盖。

### B.5 Creating a new Python environment with VS Code（p531）

**为什么每章一个虚拟环境（p531）**
- 开发 Python 项目时常希望创建**隔离的虚拟环境**，以便**跨不同任务与工具管理多个包依赖**。
- 本书建议：**为每一个新章节创建一个新的虚拟环境**。

**四步（p531-533）**

| 步骤 | 操作 | 关键细节 |
|---|---|---|
| 1 | 按 **Ctrl-Shift-P（Cmd-Shift-P）** 打开命令面板，选择 **Python: Create Environment**（图 B.2） | — |
| 2 | 选择环境类型：**Venv 或 Conda** | 本书演示 **Venv**，但 **Conda 应该也可以** |
| 3 | 选择 Python 安装 | 本书代码**至少在 Python 3.10** 上运行过；本书涉及的 agent 工具与框架都是**前沿的**，所以应该支持更新的 Python 版本 |
| 4 | 确认 chapter 文件夹中的 **requirements.txt** 被选中 | 这会安装**当前章节的全部依赖** |

> [!tip] 每章一环境的现实意义
> 本书横跨 OpenAI SDK、AutoGen、CrewAI、AgentOps、Semantic Kernel、py_trees、Streamlit、LangChain、Chroma、prompt flow —— 这些包的**依赖冲突风险极高**。每章一个 venv 是避免"前一章能跑、后一章装完就崩"的最省事做法。

- 你应该为本书的**每一章**完成这些步骤。
- 替代方案是使用 **VS Code development containers**（下节覆盖）。

### B.6 Using VS Code Dev Containers (Docker)（p533）

**为什么要用容器（p533）**
- 当使用**高级 agent**、以及**能生成并执行代码的 agent** 时，**通常推荐在隔离的容器中运行它们**。
- **容器隔离可防止操作系统被破坏或损坏**，并为**部署 agent** 提供基础。

> [!warning] 这条建议与第 11.1 的 WARNING 是同一件事的两面
> 11.1 警告"agent 会跑偏、甚至删除不该删的文件"；B.6 给出的工程对策就是**容器隔离**。两者必须连起来读：**会执行代码/文件的 agent，就該跑在容器里**。

- 熟悉容器与 Docker 这类平台要掌握全部内容是个大工程；幸运的是，**开始使用容器所需的知识非常少**，而 VS Code 扩展让它更易上手。
- 首先需要安装容器工具集。**Docker 是免费的**（前提是你**作为爱好使用**或是**学生**），也是最易上手的。

**安装 Docker 四步（p533-534）**

| 步骤 | 操作 |
|---|---|
| 1 | 前往 Docker Desktop 下载页 **www.docker.com/products/docker-desktop** |
| 2 | 下载并安装适用于你操作系统的 Docker；按提示完成其他指示 |
| 3 | **启动 Docker desktop 应用**——完成这一步即确认 Docker 已安装并正常工作 |
| 4 | 打开 VS Code，确认 **1.4 节**列出的 Docker 扩展已安装 |

> [!warning] 原文笔误（如实标注，p534）
> 第 4 步原文写 *"confirm that the Docker extensions listed in **section 1.4** are installed"*。但 **1.4 是第 1 章的小节**，并不列 Docker 扩展；列出 Docker / Dev Containers 扩展的是**本附录的 B.4**。此处应为 **B.4** 之误，如实标注。

**使用 Dev Containers 三步（p534-536）**

| 步骤 | 操作 |
|---|---|
| 1 | 打开一个**新的 VS Code 实例** |
| 2 | 选择**打开一个 remote window**（图 B.3） |
| 3 | 选择 **Open Folder in Container**（从一个文件夹启动容器），或 **New Dev Container**（不带文件夹启动） |

- 容器启动后，**你的 VS Code 环境会被连接**。这让你可以**在容器上开发代码，而不必担心依赖不工作**。

> [!note] 原书还有索引（index，p537-551）
> 索引按字母顺序列出全书术语与代码文件（如 `create_plan function`、`for-each function`、`OAI_CONFIG_LIST file`、`semantic_function` 等），并标注了出现频次最高的条目（如 `LLMs (large language models), 2nd, 3rd, 4th`、`SK (Semantic Kernel), 2nd, 3rd, 4th`、`VS Code, 2nd, 3rd, 4th`）。复习时可用它做**术语反查**，无需精读。

---

## 复习检查清单

> [!question] 自测（全书 20 条）
> 1. 一个 agent 的六大组件是什么？分别对应本书哪几章？
> 2. agent 与 chatbot 的根本区别是什么？"不会规划"会退化成什么？
> 3. [[LLM]] 的三种角色（system / user / assistant）在请求-响应里怎么排？temperature、max_tokens、stop 各管什么？
> 4. 用 LM Studio 在本地跑开源模型时，`base_url` 要设成什么？为什么它通常不能用于工具调用类练习？
> 5. GPT Assistant 与 GPTs 的区别？Assistant 的 tools（code interpreter / retrieval / functions）分别做什么？
> 6. AutoGen 里 `UserProxy`、`AssistantAgent`、`GroupChat` 的分工？`Cache.disk(cache_seed=42)` 解决什么问题？
> 7. CrewAI 的 role / goal / backstory 三件套与 `max_rpm` 的含义？AgentOps 监控的是什么？
> 8. OpenAI function calling 的**两次请求模式**是什么？第二轮为什么必须带 `role:"tool"` 与 `tool_call_id`？
> 9. parallel function calling 与 sequential action planning 的能力边界，在哪些平台之间如何划分？
> 10. **Semantic Kernel** 的 semantic function 与 native function 有什么区别？plugin / skill 的目录约定是什么？
> 11. **行为树** 的 Selector / Sequence / Condition / Action / Decorator / Parallel 各自语义？py_trees 里怎么组合？
> 12. ABT（agentic behavior tree）与普通行为树的差别？`create_assistant_condition` 这类 helper 解决什么问题？
> 13. **Streamlit** 里 `st.write_stream` 与 `st.spinner` 分别用于什么？调试它的 `launch.json` 关键配置是什么？
> 14. Nexus 的 `BaseAgent` / `agent_manager` / `oai_agent` 各自职责？`get_response` 与 `get_response_stream` 的差别？
> 15. 记忆的三层（sensory / short-term / long-term）与三类（semantic / episodic / procedural）如何交叉？k-means 压缩记忆的思路是什么？
> 16. **TF-IDF** 与 [[嵌入]] 两种文本向量的差别？cosine similarity 与 cosine distance 的关系式是什么？
> 17. Chroma 作为[[向量数据库]]在 [[LangChain]] `Chroma.from_documents` 里怎么用？`RecursiveCharacterTextSplitter` 与 `CharacterTextSplitter.from_tiktoken_encoder` 的切分依据有何不同？
> 18. prompt flow 的 LLM / Embedding / Python 三类 block 如何组合成评估 flow？rubric 与 grounding 的定义是什么？
> 19. 第 10 章六种提示技术的名称与递进关系？`Let's think step by step.` 属于哪一个？ToT 一次最多多少次 LLM 调用？
> 20. 四张决策表（表 11.1-11.4）共用的六列是什么？哪两类应用在 planning 与 reasoning 上都不太需要、原因是什么？

> [!note] 复习优先级建议
> 若时间有限，按 **第 1 章（组件框架）→ 第 10 章（推理与评估）→ 第 11 章（规划与反馈）→ 第 5 章（actions）→ 第 8 章（记忆与知识）** 的顺序过。第 3、4、6、7、9 章偏工具实操，可按需回查。

> [!warning] 全书最值得记住的三句话
> 1. **"不能规划的 agent 只是 chatbot。"**（11.1）
> 2. **"最可能的东西当然不总是最好的。"**（10.3.1，从 self-consistency 走向 ToT 的唯一理由）
> 3. **"当我们从 LLM 交互与 agentic 系统中移除 feedback 时，就会出现这类问题。"**（11.4，Strawberry 算出 7 而正解是 27）

## 相关笔记

- [[LLM]] —— 大语言模型基础与请求/响应结构（对应第 2 章）
- [[提示工程]] —— Write Clear Instructions 策略与六大战术（对应第 2、9、10 章）
- [[思维链]] —— CoT / zero-shot CoT / self-consistency / ToT（对应第 10 章）
- [[RAG]] —— 检索增强生成（对应第 4、8 章）
- [[嵌入]] —— embedding、PCA 可视化与相似度计算（对应第 8 章）
- [[向量数据库]] —— Chroma 与向量检索（对应第 8 章）
- **TF-IDF** —— 词频-逆文档频率（对应第 8 章）
- [[LangChain]] —— 文档切分与 RAG 构建（对应第 8 章）
- **Semantic Kernel** —— semantic/native function、plugin、sequential planner（对应第 6、11 章）
- **行为树** —— py_trees 与 ABT（对应第 6 章）
- **Streamlit** —— 聊天应用与流式输出（对应第 6、7 章）
- [[强化学习]] —— RLHF 与模型对齐背景（对应第 1、2 章）



